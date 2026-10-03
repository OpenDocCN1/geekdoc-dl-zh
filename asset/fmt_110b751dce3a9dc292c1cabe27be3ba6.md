
[^1]: https://archive.ics.uci.edu/ml/index.php

```r
set.seed(777)

library(torch)
torch_manual_seed(777)

library(dplyr)
library(readr)

library(zeallot)

uci <- "https://archive.ics.uci.edu"
ds_path <- "ml/machine-learning-databases/00514"
ds_file <- "Bias_correction_ucl.csv"

# download.file(
#   file.path(uci, ds_path, ds_file),
#   destfile = "resources/matrix-weather.csv"
# )

weather_df <- read_csv("resources/matrix-weather.csv") %>%
  na.omit()
weather_df %>% glimpse()
```

```
Rows: 7,588
Columns: 25
$ station           <dbl> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11,...
$ Date              <date> 2013-06-30, 2013-06-30,...
$ Present_Tmax      <dbl> 28.7, 31.9, 31.6, 32.0, 31.4, 31.9,...
$ Present_Tmin      <dbl> 21.4, 21.6, 23.3, 23.4, 21.9, 23.5,...
$ LDAPS_RHmin       <dbl> 58.25569, 52.26340, 48.69048,...
$ LDAPS_RHmax       <dbl> 91.11636, 90.60472, 83.97359,...
$ LDAPS_Tmax_lapse  <dbl> 28.07410, 29.85069, 30.09129,...
$ LDAPS_Tmin_lapse  <dbl> 23.00694, 24.03501, 24.56563,...
$ LDAPS_WS          <dbl> 6.818887, 5.691890, 6.138224,...
$ LDAPS_LH          <dbl> 69.45181, 51.93745, 20.57305,...
$ LDAPS_CC1         <dbl> 0.2339475, 0.2255082, 0.2093437,...
$ LDAPS_CC2         <dbl> 0.2038957, 0.2517714, 0.2574694,...
$ LDAPS_CC3         <dbl> 0.1616969, 0.1594441, 0.2040915,...
$ LDAPS_CC4         <dbl> 0.1309282, 0.1277273, 0.1421253,...
$ LDAPS_PPT1        <dbl> 0.0000000, 0.0000000, 0.0000000,...
$ LDAPS_PPT2        <dbl> 0.0000000, 0.0000000, 0.0000000,...
$ LDAPS_PPT3        <dbl> 0.0000000, 0.0000000, 0.0000000,...
$ LDAPS_PPT4        <dbl> 0.0000000, 0.0000000, 0.0000000,...
```

## 24 矩阵计算：最小二乘问题

```
$ lat <dbl> 37.6046, 37.6046, 37.5776, 37.6450,...
$ lon <dbl> 126.991, 127.032, 127.058, 127.022,...
$ DEM <dbl> 212.3350, 44.7624, 33.3068, 45.7160,...
$ Slope <dbl> 2.7850, 0.5141, 0.2661, 2.5348,...
$ `Solar radiation` <dbl> 5992.896, 5869.312, 5863.556,...
$ Next_Tmax <dbl> 29.1, 30.5, 31.1, 31.7, 31.2, 31.5,...
$ Next_Tmin <dbl> 21.2, 22.5, 23.9, 24.3, 22.5, 24.0,...
```

我们构建任务的方式是，数据集中的所有变量都作为（或可以作为，如果我们保留它的话——下文会详述）预测变量。作为目标变量，我们将使用`Next_Tmax`，即次日达到的最高温度。这意味着我们需要从预测变量集中移除`Next_Tmin`，因为它会提供过强的线索。对于气象站ID`station`和日期`Date`，我们也将做同样处理。这样，我们剩下二十一个预测变量，包括实际温度测量值（`Present_Tmax`, `Present_Tmin`）、各种变量的模型预报值（`LDAPS_*`）以及辅助信息（`lat`, `lon`和`Solar radiation`等）。

```r
weather_df <- weather_df %>%
  select(-c(station, Next_Tmin, Date)) %>%
  mutate(across(.fns = scale))
```

注意上面我添加了一行代码来标准化预测变量。这就是我之前提到的“技巧”。我们很快会讨论为什么这样做。

对于`torch`，我们将数据拆分为两个张量：一个包含所有预测变量的矩阵`A`，以及一个包含目标变量的向量`b`。

```r
weather <- torch_tensor(weather_df %>% as.matrix())
A <- weather[ , 1:-2]
b <- weather[ , -1]

dim(A)
[1] 7588    21
```

现在，首先让我们确定预期的输出。

## 24.2.1 最小二乘法（I）：用`lm()`设定预期

如果我们有一个“信赖”的最小二乘实现，那无疑是`lm()`。

```r
fit <- lm(Next_Tmax ~ . , data = weather_df)
fit %>% summary()

Call:
lm(formula = Next_Tmax ~ . , data = weather_df)
```

## 24.2 用于天气预测的回归

残差：

    最小值     1/4分位数   中位数     3/4分位数   最大值

-1.94439 -0.27097  0.01407  0.28931  2.04015

系数：

            估计值    标准误     t值      Pr(>|t|)

(Intercept) 2.605e-15 5.390e-03  0.000 1.000000

Present_Tmax 1.456e-01 9.049e-03 16.089 < 2e-16 ***

Present_Tmin 4.029e-03 9.587e-03  0.420 0.674312

LDAPS_RHmin 1.166e-01 1.364e-02  8.547 < 2e-16 ***

LDAPS_RHmax -8.872e-03 8.045e-03 -1.103 0.270154

LDAPS_Tmax_lapse 5.908e-01 1.480e-02 39.905 < 2e-16 ***

LDAPS_Tmin_lapse 8.376e-02 1.463e-02  5.726 1.07e-08 ***

LDAPS_WS -1.018e-01 6.046e-03 -16.836 < 2e-16 ***

LDAPS_LH 8.010e-02 6.651e-03 12.043 < 2e-16 ***

LDAPS_CC1 -9.478e-02 1.009e-02 -9.397 < 2e-16 ***

LDAPS_CC2 -5.988e-02 1.230e-02 -4.868 1.15e-06 ***

LDAPS_CC3 -6.079e-02 1.237e-02 -4.913 9.15e-07 ***

LDAPS_CC4 -9.948e-02 9.329e-03 -10.663 < 2e-16 ***

LDAPS_PPT1 -3.970e-03 6.412e-03 -0.619 0.535766

LDAPS_PPT2 7.534e-02 6.513e-03 11.568 < 2e-16 ***

LDAPS_PPT3 -1.131e-02 6.058e-03 -1.866 0.062056 .

LDAPS_PPT4 -1.361e-03 6.073e-03 -0.224 0.822706

lat -2.181e-02 5.875e-03 -3.713 0.000207 ***

lon -4.688e-02 5.825e-03 -8.048 9.74e-16 ***

DEM -9.480e-02 9.153e-03 -10.357 < 2e-16 ***

Slope 9.402e-02 9.100e-03 10.331 < 2e-16 ***

`Solar radiation` 1.145e-02 5.986e-03  1.913 0.055746 .

---

显著性代码： 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

残差标准误：0.4695，自由度为7566

多元R方：0.7802，调整后R方：0.7796

F统计量：1279，自由度为21和7566，p值：< 2.2e-16

解释方差达到78%，预测效果相当不错。这是我们希望用来检验所有其他方法的基准。为此，我们将存储各自的预测值和预测误差（后者以均方根误差RMSE来衡量）。目前，我们只有`lm()`的条目：

```r
rmse <- function(y_true, y_pred) {
  (y_true - y_pred)^2 %>%
    sum() %>%
    sqrt()
}
```

```r
all_preds <- data.frame(
  b = weather_df$Next_Tmax,
  lm = fit$fitted.values
)
all_errs <- data.frame(lm = rmse(all_preds$b, all_preds$lm))
all_errs

    lm
1 40.8369
```

## 24.2.2 最小二乘法（II）：使用`linalg_lstsq()`

现在，假设我们不是为了探索不同的方法，而是为了快速得到一个结果。在`torch`中，我们有`linalg_lstsq()`，这是一个专门用于解决最小二乘问题的函数。（这就是我上面引用其文档的那个函数。）就像我们使用`lm()`一样，我们可能直接调用它，使用默认设置：

```r
x_lstsq <- linalg_lstsq(A, b)$solution

all_preds$lstsq <- as.matrix(A$matmul(x_lstsq))
all_errs$lstsq <- rmse(all_preds$b, all_preds$lstsq)

tail(all_preds)

          b        lm     lstsq
7583 -1.1380931 -1.3544620 -1.3544616
7584 -0.8488721 -0.9040997 -0.9040993
7585 -0.7203294 -0.9675286 -0.9675281
7586 -0.6239224 -0.9044044 -0.9044040
7587 -0.5275154 -0.8738639 -0.8738635
7588 -0.7846007 -0.8725795 -0.8725792
```

预测结果与`lm()`的非常接近——事实上，如此接近，以至于我们可能会猜测那些微小的差异只是由于各自调用栈深处产生的数值误差。因此，RMSE也应该相等：

```r
all_errs

    lm  lstsq
1 40.8369 40.8369
```

确实如此，这是一个令人满意的结果。然而，这完全归功于那个“技巧”：归一化。当然，当我说“技巧”时，我并不是真的指它。标准化数据是一个常见的操作，尤其是在神经网络中，它经常被例行使用以加速训练。我想指出的是：像`torch`这样的高性能计算框架，通常会要求用户具备更多领域知识或进行更多前期分析。

我来解释一下。

## 24.2.3 插曲：如果我们没有标准化数据会怎样？

为了快速比较，让我们创建一个替代的预测变量矩阵：这次*不*对数据进行归一化。

```r
weather_df_alt <-
  read_csv("resources/matrix-weather.csv") %>%
  na.omit() %>%
  select(-c(station, Next_Tmin, Date))

weather_alt <- torch_tensor(weather_df_alt %>% as.matrix())
A_alt <- weather_alt[ , 1:-2]
b_alt <- weather_alt[ , -1]
```

为了设定预期，我们再次调用`lm()`：

```r
fit_alt <- lm(Next_Tmax ~ ., data = weather_df_alt)
all_preds_alt <- data.frame(
  b = weather_df_alt$Next_Tmax,
  lm = fit_alt$fitted.values
)

all_errs_alt <- data.frame(
  lm = rmse(
    all_preds_alt$b,
    all_preds_alt$lm
  )
)

all_errs_alt
          lm
1 127.0765
```

现在，我们调用`linalg_lstsq()`，使用默认参数，就像之前一样。

```r
x_lstsq_alt <- linalg_lstsq(A_alt, b_alt)$solution

all_preds_alt$lstsq <- as.matrix(A_alt$matmul(x_lstsq_alt))
all_errs_alt$lstsq <- rmse(
  all_preds_alt$b, all_preds_alt$lstsq
)
```

```r
all_errs_alt

    lm      lstsq
1 127.0765 177.9128
```

哇——这里发生了什么？回想一下我引用的那段文档，也许这次默认参数的效果并不好。让我们找出原因。

### 24.2.3.1 调查“问题”

为了高效地解决线性最小二乘问题，`torch`调用了 LAPACK，这是一组 Fortran 例程，旨在高效且可扩展地处理线性代数中最常见的任务：求解线性方程组、计算特征向量和特征值以及确定奇异值。

`linalg_lstsq()`中允许的`drivers`对应于不同的 LAPACK 过程²，这些过程都应用不同的算法来解决问题——类似于我们下面将要自己做的。

因此，在调查发生了什么时，第一步是确定使用了哪种方法以及为什么；分析（如果可能）为什么结果不令人满意；确定我们希望使用的 LAPACK 例程，并检查如果我们确实使用它会发生什么。（当然，考虑到涉及的工作量不大，我们可能会尝试所有方法。）

这里涉及的主要概念是矩阵的*秩*。

### 24.2.3.2 概念（I）：矩阵的秩

“但是等等！”你可能会想——从上面引用的文档来看，我们首先应该检查的似乎不是秩，而是*条件数*：矩阵是否“良态”。是的，条件数当然很重要，我们很快会回到它。然而，这里有一个更根本的东西在起作用，一个并不真正“引人注目”的东西。

核心信息在`linalg_lstsq()`引用给我们的 LAPACK 文档中。在四个例程 GELS、GELSY、GELSD 和 GELSS 之间，差异不仅限于实现。优化的*目标*也不同。其基本原理如下。在整个过程中，我们假设处理的是一个行数多于列数的矩阵（在最常见的情况下，即观测值多于特征）：

> ²上面引用的`driver`文档基本上摘自 LAPACK³ 中的相应文档，我们可以轻松验证，因为该页面在`linalg_lstsq()`的文档中已方便地链接。

³https://www.netlib.org/lapack/lug/node27.html

## 24.2 用于天气预测的回归

- 如果矩阵是满秩的——也就是说，它的列是线性独立的——那么就不存在“完美”解。这个问题是超定的。我们能做的就是找到最佳近似解。这是通过最小化预测误差来实现的——我们将在讨论正规方程时回到这一点。最小化预测误差正是 GELS 例程所做的，当我们有一个满秩的预测变量矩阵时，我们应该使用 GELS。

- 如果矩阵不是满秩的，问题就是欠定的；存在无限多个解。其余的所有例程——GELSY、GELSD 和 GELSS——都适用于这种情况。虽然它们的处理方式不同，但它们都追求与 GELS 不同的策略：除了预测误差，它们*还*最小化系数向量。这被称为寻找最小范数最小二乘解。

总之，GELS（用于满秩矩阵）和 GELSY、GELSD、GELSS 这三个例程（用于秩亏矩阵）有意遵循不同的优化标准。

现在，根据`linalg_lstsq()`的文档，当没有显式传递`driver`参数时，会调用 GELSY。如果我们的矩阵是秩亏的，这应该没问题——但它是吗？

```
linalg_matrix_rank(A_alt)
torch_tensor
21
[ CPULongType{} ]
```

该矩阵有二十一列；所以如果它的秩是二十一，那么它肯定是满秩的。我们肯定应该调用 GELS 例程。

### 24.2.3.3 正确调用 linalg_lstsq()

现在我们知道该为`driver`传递什么了，以下是修改后的调用：
