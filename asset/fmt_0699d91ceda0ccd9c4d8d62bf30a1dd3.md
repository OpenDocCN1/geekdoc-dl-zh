
# 27.4 实现 FFT

以下代码翻译自 Jake Vanderplas 的博客文章《Understanding the FFT》中的向量化 NumPy 版本：

```r
# torch翻译自
# http://jakevdp.github.io/blog/2013/08/28/
# understanding-the-fft/#Vectorized-Numpy-Version

fft_vec <- function(x) {
  n_samples <- length(x)
  # 出于性能原因，可以选择更高的值
  n_min <- 2

  # 对所有长度为N_min的子问题
  # 一次性执行O[N^2]的DFT
  n <- torch_arange(0, n_min - 1)$unsqueeze(1)
  k <- torch_arange(0, n_min - 1)$unsqueeze(2)

  # 通过从一个（通过矩阵乘法向量化的）
  # “经典DFT”开始（而不是B_min的分块矩阵），
  # 我们不需要bitrevorder步骤
  mat_k_m <- torch_exp(-1i * 2 * pi / n_min * k * n)
  F <- torch_matmul(
    mat_k_m,
    x$to(dtype = torch_cfloat())$reshape(list(n_min, -1))
  )

  # 一次性构建递归计算的每一层
  while (dim(F)[1] < n_samples) {
    F_first <- F[, 1:(dim(F)[2] / 2)]
    F_second <- F[, (dim(F)[2] / 2 + 1):dim(F)[2]]
    # 只需要w_ks的前半部分
    w_k <- torch_exp(
      -1i * pi *
      torch_arange(0, dim(F)[1] - 1) / dim(F)[1]
    )$unsqueeze(2)
    F <- torch_vstack(list(
      F_first + w_k * F_second,
      F_first - w_k * F_second
    ))
    # w_k * F_second 同时乘以两者（按列）
  }
  F$ravel()
}
```

² http://jakevdp.github.io/blog/2013/08/28/understanding-the-fft/#Vectorized-Numpy-Version

## 27.4.6 与`torch_fft_fft()`进行对比

现在，在比较这五个函数的性能之前，让我们检查它们是否产生与`torch_fft_fft()`相同的结果。我们不期望在大量小数位上完全一致；但了解不同实现在精度上的最终差异将是很好的。

```r
x <- torch_randn(2^13)
atol <- 1e-4

y_ref <- torch_fft_fft(x)

y_dft <- dft(x)
y_dft_vec <- dft_vec(x)
y_fft <- fft(x)
y_fft_vec <- fft_vec(x)
y_fft_matrix <- fft_matrix(x)

torch_allclose(y_dft, y_ref, atol = atol)
torch_allclose(y_dft_vec, y_ref, atol = atol)
torch_allclose(y_fft, y_ref, atol = atol)
torch_allclose(y_fft_vec, y_ref, atol = atol)
torch_allclose(y_fft_matrix, y_ref, atol = atol)

[1] FALSE
[1] FALSE
[1] TRUE
[1] TRUE
[1] TRUE
```

令人放心的是，所有FFT实现似乎都足够精确。

## 27.4.7 性能比较

为了评估相对性能，我们再次使用`bench::mark()`，每个函数进行二十次迭代（图27.1）。

![](img/acf349afbf0b59030abb4ef9b3dd3d93_376_0.png)

**图27.1**

各种FFT和DFT实现的基准测试（见正文）。也包括`torch_fft_fft()`作为参考。

```r
set.seed(777)
torch_manual_seed(777)
library(bench)
library(dplyr)
library(ggplot2)

res <- mark(dft(x),
            dft_vec(x),
            fft(x),
            fft_vec(x),
            fft_matrix(x),
            torch_fft_fft(x),
            iterations = 20,
            check = FALSE
)

res %>%
  mutate(
    expression =
      forcats::fct_reorder(as.character(expression),
                           min,
                           .desc = TRUE
      )
  ) %>%
  as_bench_mark() %>%
  autplot(type = "ridge") + theme_minimal()
```

不出所料，没有一个实现能接近`torch_fft_fft()`。然而，有趣的是，我们看到我们手动实现之间的执行时间存在巨大差异。这里有一个重要的见解。算法特性就像柏拉图的理念：理论上纯粹而高尚，但在日常生活的低地里却常常难以实现。这里，现实的严酷事实涉及所使用软件栈的定义特征，特别是所涉及编程语言的特性。让我详细说明。

在`torch`以及R语言中，向量化操作比迭代（更不用说递归）高效得多。从这个角度来看，我们可以这样理解结果：

- `dft()`和`fft()`，这些直接的实现，是最慢的，因为它们没有使用向量化操作。在这两者中，理论上应该更优的`fft()`，因其依赖于递归而受到严重惩罚，而R中强烈不鼓励使用递归。

- 两个向量化实现`dft_vec()`和`fft_vec()`的表现明显优于它们的非向量化对应物。其中，`fft_vec()`比`dft_vec()`快得多，这正是我们希望看到的。

- 鉴于其概念和美学上的吸引力，`fft_matrix()`的结果有点令人失望。

受一厢情愿的想法启发，我们能做些什么吗？

## 27.4.8 利用即时编译

我们可以尝试。在`torch`中，一个名为即时编译的功能允许我们*追踪*一个函数或模型，以获得高度优化的图表示。这种能力在许多方面都很有用：显然可以减少执行时间；但也例如，如果你想将一个（在R中训练的）模型部署到没有安装R的环境中。如果你感兴趣，请参阅小册子³以及专门的博客文章⁴。在这里，我们将直接把JIT编译付诸实践。

我们要做的就是用一个虚拟张量调用一个函数`jit_trace()`，该张量的形状必须与未来预期输入的形状相匹配。我们想对两个最有前途的FFT实现`fft_vec()`和`fft_matrix()`，以及`torch`自身的`torch_fft_fft()`执行此操作。需要注意的一点是，如果我们认为改进值得，我们将需要为所有我们感兴趣的输入形状追踪该函数。（考虑到我们的实现要求输入大小为2的幂，这不会是太大的问题。）

³ https://github.com/mlverse/torch/blob/main/vignettes/torchscript.Rmd

⁴ https://blogs.rstudio.com/ai/posts/2021-08-10-jit-trace-module/

上面我们用于基准测试的输入大小是 2^13，因此我们也将使用这个大小进行追踪。首先，我们对 `fft_vec()` 和 `torch_fft_fft()` 运行 `jit_trace()`：

```r
x_trace <- torch_randn(2^13)

fft_vec_jit <- jit_trace(fft_vec, x_trace)
fft_fft_jit <- jit_trace(torch_fft_fft, x_trace)
```

不过，`fft_matrix()` 的情况有点特殊：在其内部，我们调用了 `bitreversorder()` 函数，而这个函数不应该成为 torch 计算图的一部分。不过，一个快速的解决方法很快被找到了：只需将那部分逻辑移到函数外部——反正它对执行时间的贡献微乎其微。重新定义的函数现在看起来像这样：

```r
fft_matrix_for_jit <- function(x) {
  x <- x$to(dtype = torch_cfloat())

  n_samples <- length(x)

  # smallest butterfly matrix, needed for all valid inputs
  B2 <- torch_tensor(
    c(1, 1, 1, -1),
    dtype = torch_cfloat()
  )$view(c(2, 2))
  B2_block <- torch_block_diag(
    B2$`repeat`(c(n_samples / 2, 1))$split(2)
  )
  acc <- torch_matmul(B2_block, x)

  # iterative implementation then starts with B4
  n <- 4

  while (n <= n_samples) {

    # build up current butterfly matrix
    I <- torch_eye(n / 2)
    O <- torch_diag(
      torch_exp(
        -1i * 2 * pi *
          torch_arange(0, n / 2 - 1) / (n / 2 * 2)
      )
    )
    B <- torch_cat(list(
      torch_cat(list(I, O), dim = 2),
      torch_cat(list(I, -O), dim = 2)
    ), dim = 1)

    # in the final multiplication,
    # B directly matches input length
    if (n == n_samples) {
      return(torch_matmul(B, acc))
    }

    # create block-diagonal matrix from butterflies
    # at each iteration,
    # we need to replicate B {n_samples/rank(B) times}
    # this is achieved by first repeating B row-wise,
    # then splitting up into rank(n) parts)
    B_block <- torch_block_diag(
      B$`repeat`(c(n_samples / n, 1))$split(n)
    )
    acc <- torch_matmul(B_block, acc)
    n <- n * 2
  }
  acc
}
```

我们使用预排序的输入对其进行追踪：

```r
fft_matrix_jit <- jit_trace(
  fft_matrix_for_jit,
  torch_tensor(
    bitrevorder(as.numeric(x_trace)),
    dtype = torch_cfloat()
  )
)
```

在基准测试中，我们也使用预排序的张量调用 `fft_matrix_jit()`。那么，下面是 `fft_vec()`、`fft_matrix()`、`torch_fft_fft()` 及其各自优化版本的比较（图 27.2）：

```r
x_rev <- torch_tensor(
  bitrevorder(
    as.numeric(x_trace)
  ),
  dtype = torch_cfloat()
)

res <- mark(fft_vec(x),
  fft_matrix(x),
  torch_fft_fft(x),
  fft_vec_jit(x),
  fft_matrix_jit(x_rev),
  fft_fft_jit(x),
  iterations = 20,
  check = FALSE
)

res %>%
  mutate(
    expression = forcats::fct_reorder(
      as.character(expression),
      min,
      .desc = TRUE
    )
  ) %>%
  as_bench_mark() %>%
  autoplot(type = "ridge") + theme_minimal()
```

**图 27.2**

探索即时编译（JIT）对 `fft_vec()`、`fft_matrix()` 和 `torch_fft_fft()` 性能的影响。

关于这个结果，我认为有两点值得注意。首先，这三种实现中的每一种都从 JIT 编译中受益，甚至包括 `torch_fft_fft()`。

其次，有一个实现的收益*非常大*：那就是 `fft_vec()`。在其编译版本中，它几乎和 `torch_fft_fft()` 一样快——请记住，后者的计算都是在高度优化的 C++ 代码中完成的。这再次强调了“语言契合度”对最终性能结果的巨大影响。

到现在为止，我们已经学到了很多关于离散傅里叶变换的知识，包括如何高效地实现它。掌握了所有这些知识，我们应该可以放心地直接使用 `torch_fft_fft()` 了。这正是我们将在下一章——也是最后一章——要做的事情：我们将用其更年轻的对应物*小波*来补充经典的傅里叶分析。

# 28 小波

我们以使用 `torch` 进行*小波分析*的实际应用来结束本书。

对于傅里叶变换，重点在于理解概念，这样我们才能自信地使用 `torch_fft_fft()`。这一次，没有现成的函数可用；但我们会看到，自己计算小波变换并不那么难。（而且，是的，`torch_fft_fft()` 在这里也会扮演重要角色。）

什么是小波？像傅里叶基函数一样，它们是函数；但它们不会无限延伸。相反，它们在时间上是局部化的：远离中心后，它们会迅速衰减到零。除了一个*位置*参数外，它们还有一个*尺度*：在不同的尺度下，它们看起来被压缩或拉伸。被压缩时，它们能更好地检测高频；反之，当它们在时间上被拉伸时，则适用于低频。

小波变换涉及的基本运算是卷积——让（翻转后的）小波在数据上滑动，计算一系列点积。通过这种方式，小波基本上是在寻找*相似性*。

至于小波函数本身，有很多种。在实际应用中，我们会尝试并选择最适合给定数据的那一个。与 DFT 和频谱图相比，小波分析往往需要更多的实验。

在其他方面，小波的主题也与傅里叶变换大不相同。值得注意的是，在术语、符号使用和实际操作方面，标准化程度要低得多。因此，我将避免像在 DFT 章节中那样进行系统性的、通用的介绍。相反，我将大量借鉴 Arnt Vistnes 关于波的精彩著作（Vistnes 2018）中的特定阐述。换句话说，术语和示例都将反映该书中的选择。

Vistnes 做出的一个选择是重深度而非广度，并专注于一种特定的小波。

## 28.1 介绍 Morlet 小波

Morlet 小波，也称为 Gabor¹ 小波，定义如下：

$$\Psi_{\omega_a, K, t_k}(t_n) = (e^{-i\omega_a(t_n - t_k)} - e^{-K^2}) e^{-\omega_a^2(t_n - t_k)^2 / (2K)^2}$$

这个公式适用于离散化数据，也就是我们实践中处理的数据类型。因此，$t_k$ 和 $t_n$ 表示时间点，或者等价地，表示单个时间序列样本。

这个方程乍一看令人生畏，但我们可以通过分析其结构并指出主要参与者来“驯服”它。不过，为了具体起见，我们首先看一个示例小波。

我们从实现公式 28.1 开始：

```r
library(torch)
library(ggplot2)
library(patchwork)
library(tidyr)
library(zeallot)

morlet <- function(omega, K, t_k, t) {
  (torch_exp(-1i * omega * (t - t_k)) -
    torch_exp(-torch_square(K))) *
    torch_exp(-torch_square(omega) * torch_square(t - t_k) /
      torch_square(2 * K))
}
```

比较代码和数学公式，我们注意到一个差异。函数本身接受一个参数 $t_n$；而其实现有四个参数（`omega`、`K`、`t_k` 和 `t`）。这是因为 `torch` 代码是向量化的：一方面，`omega`、`K` 和 `t_k` 在公式 28.1 中对应 $\omega_a$、$K$ 和 $t_k$，是标量。（在公式中，它们被假定为固定的。）另一方面，`t` 是一个向量；它将保存待分析序列的测量时间。

我们为 `omega`、`K` 和 `t_k` 选择示例值，以及一个用于评估小波的时间范围，并绘制其值（图 28.1）：

```r
omega <- 6 * pi
K <- 6
t_k <- 5

sample_time <- torch_arange(3, 7, 0.0001)
```

> ¹以 Dennis Gabor 命名，他提出了使用高斯窗复指数进行时频分解的想法；以及 Jean Morlet，他对由此产生的变换进行了阐述和形式化。

**图 28.1**

一个 Morlet 小波。
