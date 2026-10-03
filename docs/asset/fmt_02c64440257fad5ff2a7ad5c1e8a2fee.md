
由于基向量正交，只有两个系数不会为零：分别是$\mathbf{w}^{1n}_N$和$\mathbf{w}^{63n}_N$的系数。它们是通过计算函数与相关基向量的内积获得的，即通过求和$n$得到的。对于$0$到$N-1$之间的每个$n$，我们有一个$\frac{1}{2}$的贡献，使得两个系数的最终和为$32$。例如，对于$\mathbf{w}^{1n}_N$：

$$ \begin{aligned} X_1 &= \langle \mathbf{w}^{1n}_N, \mathbf{x}_n \rangle \\ &= \langle \mathbf{w}^{1n}_N, \frac{1}{2} (\mathbf{w}^{1n}_N + \mathbf{w}^{63n}_N) \rangle \\ &= \frac{1}{2} * 64 \\ &= 32 \end{aligned} $$

对于$X_{63}$也是类似的。

现在，回顾一下`torch_fft_fft()`给我们的结果，我们看到我们能够得到相同的结果。而且我们在过程中学到了一些东西。

只要我们处理由一个或多个基向量组成的信号，我们就可以用这种方法计算DFT。在本章的结尾，我们将开发适用于所有信号的代码，但首先，让我们看看我们是否可以更深入地了解DFT的工作原理。我们将探索三个问题：

+ 如果频率发生变化会怎样呢——比如说，旋律以更高的音调演唱？
+ 那么，关于振幅变化呢——比如说，音乐被播放得声音大了一倍？
+ 那么，关于相位——例如，在作品开始之前有一个偏移量？

在所有情况下，我们只有在自己确定结果后才会调用`torch_fft_fft()`。

最后，我们将看到由不同成分组成的复正弦波，只要它们可以用构成基的频率来表示，仍然可以用这种方法进行分析。

### 26.1.3 频率变化

假设我们将频率增加到四倍，得到一个看起来像这样的信号：

$$ \mathbf{x}_n = cos(\frac{2 \pi}{N}*4*n) $$

按照上述相同的逻辑，我们可以这样表示：

$$ \mathbf{x}_n = \frac{1}{2} (\mathbf{w}^{4n}_N + \mathbf{w}^{60n}_N) $$

我们已经看到，只有频率索引$4$和$60$才会得到非零系数。选择前者，我们得到

$$ \begin{aligned} X_4 &= \langle \mathbf{w}^{4n}_N, \mathbf{x}_n \rangle \\ &= \langle \mathbf{w}^{4n}_N, \frac{1}{2} (\mathbf{w}^{4n}_N + \mathbf{w}^{60n}_N) \rangle \\ &= 32 \end{aligned} $$

对于后者，我们会得到相同的结果。

现在，让我们确保我们的分析是正确的。以下代码片段没有任何新内容；它生成信号，计算DFT，并绘制它们（图26.3）。

```r
x <- torch_cos(frequency(4, N) * sample_positions)

plot_ft <- function(x) {

 df <- data.frame(x = sample_positions, y = as.numeric(x))
 p_signal <- ggplot(df, aes(x = x, y = y)) +
 geom_line() +
 xlab("time") +
 ylab("amplitude") +
 theme_minimal()

 # in the code, I'm using Ft instead of X because not
 # all operating systems treat variables as case-sensitive
 Ft <- torch_fft_fft(x)

 p_real <- create_plot(
 sample_positions,
 Ft$real,
 "real part"
 )
 p_imag <- create_plot(
 sample_positions,
 Ft$imag,
 "imaginary part"
 )
 p_magnitude <- create_plot(
 sample_positions,
 torch_abs(Ft),
 "magnitude"
 )
 p_phase <- create_plot(
 sample_positions,
 phase(Ft),
 "phase"
 )

 (p_signal | plot_spacer()) /
 (p_real | p_imag) /
 (p_magnitude | p_phase)
}

plot_ft(x)
```

*![顶部行：一个余弦函数，通过y=1四次。中间行：左：实部。y=32在x=4和x=60处。右：虚部。所有y=0。底部行：左：幅度。y=32在x=4和x=60处。右：相位。所有y=0。](img/c94460afa30f7e0a33d862cbbe590b9b.png)

图26.3：在采样周期内完成四次旋转的纯余弦波及其DFT。虚部和相位仍然为零。

这确实证实了我们的计算。

当信号频率达到“允许”的最高频率时，即在没有混叠的情况下可检测的频率，会出现一个特殊情况。这将在采样点数的一半处发生。那么，信号将看起来是这样的：

$$ \mathbf{x}_n = \frac{1}{2} (\mathbf{w}^{32n}_N + \mathbf{w}^{32n}_N) $$

因此，我们最终得到一个系数，对应于每样本周期的32次旋转频率，其幅度是原来的两倍（64，因此）。以下是信号及其DFT（图26.4）：

```r
x <- torch_cos(frequency(32, N) * sample_positions)
plot_ft(x)
```

*![顶部行：一个余弦函数，通过y=1 32次。中间行：左：实部。y=64在x=32处。右：虚部。所有y=0。底部行：左：幅度。y=64在x=32处。右：相位。所有y=0。](img/bf9b43de4b303ca7000370cc6b476b47.png)

图26.4：在采样周期内完成32次旋转的纯余弦波及其DFT。这是在给定64个样本点的情况下，不会发生混叠的最高频率。虚部和相位仍然为零。

### 26.1.4 改变幅度

现在，让我们思考一下当我们改变幅度时会发生什么。例如，假设信号变得响亮了两倍。现在，将有一个2的乘数可以移出内积。因此，唯一改变的是系数的幅度。

让我们验证这一点。这次修改基于我们之前最后一个例子，即在采样周期内完成四次旋转的例子（图26.5）。

```r
x <- 2 * torch_cos(frequency(4, N) * sample_positions)
plot_ft(x)
```

*![顶部行：一个余弦函数，通过y=1四次。中间行：左：实部。y=64在x=4和x=60处。右：虚部。所有y=0。底部行：左：幅度。y=64在x=4和x=60处。右：相位。所有y=0。](img/8ab5b34f1243ef27cfaa5b35f7b2e451.png)

图26.5：在采样周期内完成四次旋转的纯余弦波，幅度加倍。虚部和相位仍然为零。

到目前为止，我们一次也没有看到虚部非零的系数。为了改变这一点，我们添加了*相位*。

### 26.1.5 添加相位

改变信号的相位意味着在时间上移动它。我们的示例信号是一个余弦波，其值在$t=0$时为1。（这也是信号——任意选择的——起始点。）

现在假设我们将信号向前平移$\frac{\pi}{2}$。那么我们之前在零处看到的峰值将移动到$\frac{\pi}{2}$；如果我们仍然从零开始“记录”，我们必须在那里找到一个值为零。描述这一点的方程如下。为了方便起见，我们假设采样周期为$2 \pi$和$k=1$，这样示例就是一个简单的余弦波：

$$ f(x) = cos(x - \phi) $$

负号一开始可能看起来不太直观。但它确实是有意义的：我们现在希望在$x=\frac{\pi}{2}$处获得值为1，因此$x - \phi$应该评估为零。（或者任何$\pi$的倍数。）总结来说，时间上的延迟将表现为负相移。

现在，我们将计算我们示例信号的平移版本的正交快速傅里叶变换（DFT）。但如果你愿意，现在可以先看看时域图象的相移版本。你会发现，延迟$\frac{\pi}{2}$的余弦波实际上是从0开始的正弦波。

为了计算DFT，我们遵循现在熟悉的策略。信号现在看起来是这样的：

$$ \mathbf{x}_n = cos(\frac{2 \pi}{N}*4*x - \frac{\pi}{2}) $$

首先，我们用基向量表示它：

$$ \begin{aligned} \mathbf{x}_n &= cos(\frac{2 \pi}{64} 4 n - \frac{\pi}{2}) \\ &= \frac{1}{2} (e^{i\frac{2 \pi}{64} 4n - \frac{pi}{2}} + e^{i\frac{2 \pi}{64} 60n - \frac{pi}{2}}) \\ &= \frac{1}{2} (e^{i\frac{2 \pi}{64} 4n} e^{-i \frac{\pi}{2}} + e^{i\frac{2 \pi}{64} 60n} e^{i\frac{pi}{2}}) \\ &= \frac{1}{2} (e^{-i \frac{\pi}{2}} \mathbf{w}^{4n}_N + e^{i \frac{\pi}{2}} \mathbf{w}^{60n}_N) \end{aligned} $$

再次，我们只有对于频率$4$和$60$有非零系数。但现在它们是复数，并且两个系数不再相同。相反，一个是另一个的复共轭。首先，$X_4$:

$$ \begin{aligned} X_4 &= \langle \mathbf{w}^{4n}_N, \mathbf{x}_n \rangle \\ &=\langle \mathbf{w}^{4n}_N, \frac{1}{2} (e^{-i \frac{\pi}{2}} \mathbf{w}^{4n}_N + e^{i \frac{\pi}{2}} \mathbf{w}^{60n}_N) \rangle\\ &= 32 *e^{-i \frac{\pi}{2}} \\ &= -32i \end{aligned} $$

这里是$X_{60}$:

$$ \begin{aligned} X_{60} &= \langle \mathbf{w}^{60n}_N, \mathbf{x}_N \rangle \\ &= 32 *e^{i \frac{\pi}{2}} \\ &= 32i \end{aligned} $$

如同往常，我们使用`torch_fft_fft()`函数（图26.6）来检查我们的计算。

```r
x <- torch_cos(frequency(4, N) * sample_positions - pi / 2)

plot_ft(x)
```

*![顶部行：一个正弦函数，通过y=1四次。中间行：左：实部。所有y=0。右：虚部。y=-32在x=4，y=32在x=60。底部行：左：幅度。y=32在x=4。右：相位。y=pi/2在x=4和x=60。](img/de6e76a53ea243729c0f0d872e58904a.png)

图26.6：将纯余弦波延迟$\pi/2$得到纯正弦波。现在所有系数的实部都是零；相反，出现非零的虚数值。在这些位置上的相移是$\pi/2$。

对于一个纯正弦波，非零傅里叶系数是虚数。系数中的相移，报告为$\frac{\pi}{2}$，反映了我们对信号应用的时间延迟。

最后——在我们编写代码之前——让我们将所有内容整合起来，看看一个具有多个正弦分量的波形。

### 26.1.6 正弦波的叠加

我们构建的信号仍然可以用基向量表示，但它不再是纯正弦波。相反，它是由这样的线性组合：

$$ \begin{aligned} \mathbf{x}_n &= 3 \sin\left(\frac{2 \pi}{64} \cdot 4n\right) + 6 \cos\left(\frac{2 \pi}{64} \cdot 2n\right) + 2 \cos\left(\frac{2 \pi}{64} \cdot 8n\right) \end{aligned} $$

我不会详细讲解计算过程，但它与之前的计算没有区别。您为每个三个分量计算DFT，并将结果组装起来。然而，不进行任何计算，我们也可以说很多：

+ 由于信号由两个纯余弦和一个纯正弦组成，将会有四个非零实部系数，以及两个非零虚部系数。后者将是彼此的复共轭。
+ 从信号写法来看，很容易找到相应的频率：所有实系数将对应于频率索引2、8、56和62；所有虚系数将对应于索引4和60。
+ 最后，幅度将通过将单个正弦波获得的缩放因子乘以$\frac{64}{2}$来得到。

让我们检查 (图26.7)：

```r
x <- 3 * torch_sin(frequency(4, N) * sample_positions) +
 6 * torch_cos(frequency(2, N) * sample_positions) +
 2 * torch_cos(frequency(8, N) * sample_positions)

plot_ft(x)
```

*![顶部行：由正弦波组成的函数。中间行：左：实部。在2、8、56和62处非零。右：虚部。在4和60处非零。底部行：左：幅度。在2、4、8、56、60和62处非零。右：相位。在4和60处非零。](img/0b0b19165c539963ff91cd71e3987af9.png)

图26.7：纯正弦波的叠加及其DFT。

现在，我们如何计算不便于处理的信号的DFT？

## 26.2 编码DFT

幸运的是，我们已经知道该做什么。我们想要将信号投影到每个基向量上。换句话说，我们将计算一系列内积。从逻辑上讲，没有什么变化：唯一的区别是，通常，我们无法像之前那样只用几个基向量来表示信号。因此，实际上必须计算所有投影。但自动化繁琐的任务不是我们使用计算机的原因之一吗？

让我们首先说明要实现的算法的输入、输出和核心逻辑。正如本章所述，我们保持在一个维度内。因此，输入是一个一维张量，编码一个信号。输出是一个与输入长度相同的一维傅里叶系数向量，每个系数都包含有关一个频率的信息。核心思想是：为了获得一个系数，将信号投影到相应的基向量上。

为了实现这个想法，我们需要创建基向量，并对每个基向量计算其与信号的点积。这可以通过循环完成。令人惊讶的是，完成这个目标所需的代码非常少：

```r
dft <- function(x) {
 n_samples <- length(x)

 n <- torch_arange(0, n_samples - 1)$unsqueeze(1)

 Ft <- torch_complex(
 torch_zeros(n_samples), torch_zeros(n_samples)
 )

 for (k in 0:(n_samples - 1)) {
 w_k <- torch_exp(-1i * 2 * pi / n_samples * k * n)
 dot <- torch_matmul(w_k, x$to(dtype = torch_cfloat()))
 Ft[k + 1] <- dot
 }
 Ft
}
```

*为了测试实现，我们可以取我们最后分析的信号，并与`torch_fft_fft()`的输出进行比较。

```r
Ft <- dft(x)
torch_round(Ft$real) %>% as.numeric()
torch_round(Ft$imag) %>% as.numeric()
```

```r
[1]  0 0 192 0 0 0 0 0 64 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
[29] 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
[57] 64 0 0 0 0 0 192 0

[1]  0 0 0 0 -96 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
[29] 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
[57] 0 0 0 0 96 0 0 0
```

令人放心的是——如果你回顾一下——结果是一样的。

上文，我说“少量代码”吗？事实上，甚至不需要循环。我们不是逐个处理基向量，而是可以将它们堆叠成一个矩阵。然后每一行将持有基向量的共轭，将有$N$个。列对应于位置$0$到$N-1$；也会有$N$个。例如，这是$N=4$时矩阵的形状：
