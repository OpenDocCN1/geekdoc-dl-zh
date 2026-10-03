
# 进化策略

> 原文：[`lilianweng.github.io/posts/2019-09-05-evolution-strategies/`](https://lilianweng.github.io/posts/2019-09-05-evolution-strategies/)

随机梯度下降是优化深度学习模型的通用选择。然而，它并不是唯一的选择。通过黑盒优化算法，您可以评估目标函数`$f(x): \mathbb{R}^n \to \mathbb{R}$`，即使您不知道`$f(x)$`的精确解析形式，因此无法计算梯度或 Hessian 矩阵。黑盒优化方法的示例包括[模拟退火](https://en.wikipedia.org/wiki/Simulated_annealing)、[爬山算法](https://en.wikipedia.org/wiki/Hill_climbing)和[Nelder-Mead 方法](https://en.wikipedia.org/wiki/Nelder%E2%80%93Mead_method)。

**进化策略（ES）**是黑盒优化算法的一种类型，诞生于**进化算法（EA）**家族中。在本文中，我将深入探讨一些经典的 ES 方法，并介绍 ES 在深度强化学习中的一些应用。

# 什么是进化策略？

进化策略（ES）属于进化算法的大家族。ES 的优化目标是实数向量，`$x \in \mathbb{R}^n$`。

进化算法是受*自然选择*启发的一类基于群体的优化算法。自然选择认为，具有有利于其生存的特征的个体可以在世代中生存下来，并将良好的特征传递给下一代。进化是通过逐渐的选择过程发生的，群体逐渐适应环境变得更好。

![](img/76acafd0a38025ada2dfd64108faa511.png)

图 1. 自然选择的工作原理。（图片来源：可汗学院：[达尔文、进化和自然选择](https://www.khanacademy.org/science/biology/her/evolution-and-natural-selection/a/darwin-evolution-natural-selection)）

进化算法可以总结为以下[格式](https://ipvs.informatik.uni-stuttgart.de/mlr/marc/teaching/13-Optimization/06-blackBoxOpt.pdf)作为一种通用的优化解决方案：

假设我们想要优化一个函数`$f(x)$`，但无法直接计算梯度。但我们仍然可以评估给定任何`$x$`的`$f(x)$`，结果是确定的。我们对`$x$`上的概率分布作为`$f(x)$`优化的好解决方案的信念是`$p_\theta(x)$`，由`$\theta$`参数化。目标是找到`$\theta$`的最佳配置。

> 在给定固定分布格式（即高斯）的情况下，参数`$\theta$`携带有关最佳解决方案的知识，并在各代之间进行迭代更新。

从初始值`$\theta$`开始，我们可以通过以下三个步骤循环连续更新`$\theta$`：

1. 生成样本群`$D = \{(x_i, f(x_i)\}$`，其中`$x_i \sim p_\theta(x)$`。
2. 评估`$D$`中样本的“适应度”。
3. 选择最佳个体子集并使用它们来更新`$\theta$`，通常基于适应度或排名。

在**遗传算法（GA）**中，另一个流行的 EA 子类，`$x$`是一系列二进制代码，`$x \in \{0, 1\}^n$`。而在 ES 中，`$x$`只是一组实数，`$x \in \mathbb{R}^n$`。

# 简单高斯进化策略

[这里](http://blog.otoro.net/2017/10/29/visual-evolution-strategies/)是进化策略的最基本和经典版本。它将`$p_\theta(x)$`建模为一个`$n$`维各向同性高斯分布，其中`$\theta$`只跟踪均值`$\mu$`和标准差`$\sigma$`。

```
$$ \theta = (\mu, \sigma),\;p_\theta(x) \sim \mathcal{N}(\mathbf{\mu}, \sigma² I) = \mu + \sigma \mathcal{N}(0, I) $$
```

简单高斯 ES 的过程，给定`$x \in \mathcal{R}^n$`：

1. 初始化`$\theta = \theta^{(0)}$`和代数计数器`$t=0$`。
2. 通过从高斯分布中抽样生成大小为`$\Lambda$`的后代种群：

```
$D^{(t+1)}=\{ x^{(t+1)}_i \mid x^{(t+1)}_i = \mu^{(t)} + \sigma^{(t)} y^{(t+1)}_i \text{ where } y^{(t+1)}_i \sim \mathcal{N}(x \vert 0, \mathbf{I}),\;i = 1, \dots, \Lambda\}$
```

3. 选择具有最佳`$f(x_i)$`的`$\lambda$`个样本的顶部子集，这个子集被称为**精英**集。不失一般性，我们可以考虑`$D^{(t+1)}$`中的前`$k$`个样本属于精英组 — 让我们将它们标记为：

```
$$ D^{(t+1)}_\text{elite} = \{x^{(t+1)}_i \mid x^{(t+1)}_i \in D^{(t+1)}, i=1,\dots, \lambda, \lambda\leq \Lambda\} $$
```

4. 然后我们使用精英集估计下一代的新均值和标准差：

```
$$ \begin{aligned} \mu^{(t+1)} &= \text{avg}(D^{(t+1)}_\text{elite}) = \frac{1}{\lambda}\sum_{i=1}^\lambda x_i^{(t+1)} \\ {\sigma^{(t+1)}}² &= \text{var}(D^{(t+1)}_\text{elite}) = \frac{1}{\lambda}\sum_{i=1}^\lambda (x_i^{(t+1)} -\mu^{(t)})² \end{aligned} $$
```

5. 重复步骤(2)-(4)直到结果足够好 ✌️

# 协方差矩阵自适应进化策略（CMA-ES）

标准差`$\sigma$`代表探索的程度：`$\sigma$`越大，我们可以从中抽样后代种群的搜索空间就越大。在简单高斯进化策略中，`$\sigma^{(t+1)}$`与`$\sigma^{(t)}$`高度相关，因此算法无法在需要时（即置信水平变化时）快速调整探索空间。

[**CMA-ES**](https://en.wikipedia.org/wiki/CMA-ES)，简称*“协方差矩阵自适应进化策略”*，通过跟踪分布中样本之间的成对依赖关系，解决了这个问题，使用协方差矩阵`$C$`。新的分布参数变为：

```
$$ \theta = (\mu, \sigma, C),\; p_\theta(x) \sim \mathcal{N}(\mu, \sigma² C) \sim \mu + \sigma \mathcal{N}(0, C) $$
```

其中`$\sigma$`控制分布的整体尺度，通常称为*步长*。

在深入研究 CMA-ES 中参数如何更新之前，最好先回顾一下协方差矩阵在多元高斯分布中的作用。作为一个实对称矩阵，协方差矩阵`$C$`具有以下良好特性（参见[证明](http://s3.amazonaws.com/mitsloan-php/wp-faculty/sites/30/2016/12/15032137/Symmetric-Matrices-and-Eigendecomposition.pdf)和[证明](http://control.ucsd.edu/mauricio/courses/mae280a/lecture11.pdf)）：

+ 总是可对角化的。
+ 总是半正定的。
+ 所有的特征值都是实非负数。
+ 所有的特征向量都是正交的。
+ 有一个`$\mathbb{R}^n$`的标准正交基组成的正交基。

假设矩阵`$C$`有一个*标准正交*的特征向量基`$B = [b_1, \dots, b_n]$`，对应的特征值为`$\lambda_1², \dots, \lambda_n²$`。令`$D=\text{diag}(\lambda_1, \dots, \lambda_n)$`。

```
$$ C = B^\top D² B = \begin{bmatrix} \mid & \mid & & \mid \\ b_1 & b_2 & \dots & b_n\\ \mid & \mid & & \mid \\ \end{bmatrix} \begin{bmatrix} \lambda_1² & 0 & \dots & 0 \\ 0 & \lambda_2² & \dots & 0 \\ \vdots & \dots & \ddots & \vdots \\ 0 & \dots & 0 & \lambda_n² \end{bmatrix} \begin{bmatrix} - & b_1 & - \\ - & b_2 & - \\ & \dots & \\ - & b_n & - \\ \end{bmatrix} $$
```

`$C$`的平方根为：

```
$$ C^{\frac{1}{2}} = B^\top D B $$
```

| 符号 | 含义 |
| --- | --- |
| `$x_i^{(t)} \in \mathbb{R}^n$` | 第(t)代第`$i$`个样本 |
| `$y_i^{(t)} \in \mathbb{R}^n$` | `$x_i^{(t)} = \mu^{(t-1)} + \sigma^{(t-1)} y_i^{(t)}$` |
| `$\mu^{(t)}$` | 第(t)代的均值 |
| `$\sigma^{(t)}$` | 步长 |
| `$C^{(t)}$` | 协方差矩阵 |
| `$B^{(t)}$` | `$C$`的特征向量构成的矩阵，作为行向量 |
| `$D^{(t)}$` | 一个对角线矩阵，对角线上是`$C$`的特征值。 |
| `$p_\sigma^{(t)}$` | 第(t)代`$\sigma$`的评估路径 |
| `$p_c^{(t)}$` | 第(t)代`$C$`的评估路径 |
| `$\alpha_\mu$` | `$\mu$`更新的学习率 |
| `$\alpha_\sigma$` | `$p_\sigma$`的学习率 |
| `$d_\sigma$` | `$\sigma$`更新的阻尼因子 |
| `$\alpha_{cp}$` | `$p_c$`的学习率 |
| `$\alpha_{c\lambda}$` | `$C$`的秩-min(λ, n)更新的学习率 |
| `$\alpha_{c1}$` | `$C$`的秩-1 更新的学习率 |

## 更新均值

```
$$ \mu^{(t+1)} = \mu^{(t)} + \alpha_\mu \frac{1}{\lambda}\sum_{i=1}^\lambda (x_i^{(t+1)} - \mu^{(t)}) $$
```

CMA-ES 有一个学习率`$\alpha_\mu \leq 1$`来控制均值`$\mu$`的更新速度。通常设置为 1，因此方程变为与普通 ES 相同，`$\mu^{(t+1)} = \frac{1}{\lambda}\sum_{i=1}^\lambda (x_i^{(t+1)})$`。

## 控制步长

采样过程可以与均值和标准差分离：

```
$$ x^{(t+1)}_i = \mu^{(t)} + \sigma^{(t)} y^{(t+1)}_i \text{, 其中 } y^{(t+1)}_i = \frac{x_i^{(t+1)} - \mu^{(t)}}{\sigma^{(t)}} \sim \mathcal{N}(0, C) $$
```

参数`$\sigma$`控制分布的整体尺度。它与协方差矩阵分开，以便我们可以比完整协方差更快地改变步骤。较大的步长导致更快的参数更新。为了评估当前步长是否合适，CMA-ES 构建了一个*演化路径*`$p_\sigma$`，通过对一系列移动步骤的连续序列求和，`$\frac{1}{\lambda}\sum_{i}^\lambda y_i^{(j)}, j=1, \dots, t$`。通过将此路径长度与在随机选择下的预期长度（意味着单步不相关）进行比较，我们能够相应地调整`$\sigma$`（见图 2）。

![](img/dcb57da656a4a7959940a9e7593b8327.png)

图 2. 三种不同方式的单步相关性及其对步长更新的影响的场景。（图片来源：[CMA-ES 教程](https://arxiv.org/abs/1604.00772)论文中图 5 的附加注释）

每次更新演化路径时，使用同一代中移动步骤`$y_i$`的平均值。

```
$$ \begin{aligned} &\frac{1}{\lambda}\sum_{i=1}^\lambda y_i^{(t+1)} = \frac{1}{\lambda} \frac{\sum_{i=1}^\lambda x_i^{(t+1)} - \lambda \mu^{(t)}}{\sigma^{(t)}} = \frac{\mu^{(t+1)} - \mu^{(t)}}{\sigma^{(t)}} \\ &\frac{1}{\lambda}\sum_{i=1}^\lambda y_i^{(t+1)} \sim \frac{1}{\lambda}\mathcal{N}(0, \lambda C^{(t)}) \sim \frac{1}{\sqrt{\lambda}}{C^{(t)}}^{\frac{1}{2}}\mathcal{N}(0, I) \\ &\text{因此 } \sqrt{\lambda}\;{C^{(t)}}^{-\frac{1}{2}} \frac{\mu^{(t+1)} - \mu^{(t)}}{\sigma^{(t)}} \sim \mathcal{N}(0, I) \end{aligned} $$
```

> 通过与`$C^{-\frac{1}{2}}$`相乘，演化路径被转换为与其方向无关。术语`${C^{(t)}}^{-\frac{1}{2}} = {B^{(t)}}^\top {D^{(t)}}^{-\frac{1}{2}} {B^{(t)}}$`变换的工作方式如下：
> 1. `${B^{(t)}}$`包含`$C$`的特征向量的行向量。它将原始空间投影到垂直主轴上。
> 2. 然后`${D^{(t)}}^{-\frac{1}{2}} = \text{diag}(\frac{1}{\lambda_1}, \dots, \frac{1}{\lambda_n})$`将主轴的长度缩放为相等。
> 3. `${B^{(t)}}^\top$`将空间转换回原始坐标系。

为了给最近的代分配更高的权重，我们使用 Polyak 平均来使用学习率`$\alpha_\sigma$`更新演化路径。同时，权重是平衡的，使得`$p_\sigma$`在更新前后都是[共轭的](https://en.wikipedia.org/wiki/Conjugate_prior)，`$\sim \mathcal{N}(0, I)$`。

```
$$ \begin{aligned} p_\sigma^{(t+1)} & = (1 - \alpha_\sigma) p_\sigma^{(t)} + \sqrt{1 - (1 - \alpha_\sigma)²}\;\sqrt{\lambda}\; {C^{(t)}}^{-\frac{1}{2}} \frac{\mu^{(t+1)} - \mu^{(t)}}{\sigma^{(t)}} \\ & = (1 - \alpha_\sigma) p_\sigma^{(t)} + \sqrt{c_\sigma (2 - \alpha_\sigma)\lambda}\;{C^{(t)}}^{-\frac{1}{2}} \frac{\mu^{(t+1)} - \mu^{(t)}}{\sigma^{(t)}} \end{aligned} $$
```

在随机选择下，`$p_\sigma$`的期望长度是`$\mathbb{E}|\mathcal{N}(0,I)|$`，即`$\mathcal{N}(0,I)$`随机变量的 L2 范数的期望。根据图 2 中的思想，我们根据`$|p_\sigma^{(t+1)}| / \mathbb{E}|\mathcal{N}(0,I)|$`的比率调整步长大小：

```
$$ \begin{aligned} \ln\sigma^{(t+1)} &= \ln\sigma^{(t)} + \frac{\alpha_\sigma}{d_\sigma} \Big(\frac{\|p_\sigma^{(t+1)}\|}{\mathbb{E}\|\mathcal{N}(0,I)\|} - 1\Big) \\ \sigma^{(t+1)} &= \sigma^{(t)} \exp\Big(\frac{\alpha_\sigma}{d_\sigma} \Big(\frac{\|p_\sigma^{(t+1)}\|}{\mathbb{E}\|\mathcal{N}(0,I)\|} - 1\Big)\Big) \end{aligned} $$
```

其中`$d_\sigma \approx 1$`是一个阻尼参数，用于调整`$\ln\sigma$`的变化速度。

## 调整协方差矩阵

对于协方差矩阵，可以从头开始使用精英样本`$y_i$`进行估计（回想一下`$y_i \sim \mathcal{N}(0, C)$`）：

```
$$ C_\lambda^{(t+1)} = \frac{1}{\lambda}\sum_{i=1}^\lambda y^{(t+1)}_i {y^{(t+1)}_i}^\top = \frac{1}{\lambda {\sigma^{(t)}}²} \sum_{i=1}^\lambda (x_i^{(t+1)} - \mu^{(t)})(x_i^{(t+1)} - \mu^{(t)})^\top $$
```

以上估计仅在选择的样本量足够大时才可靠。然而，我们希望在每一代中使用*小*样本量进行*快速*迭代。这就是为什么 CMA-ES 发明了一种更可靠但也更复杂的更新`$C$`的方法。它涉及两条独立的路径：

+ *秩-最小(λ, n)更新*：使用`$\{C_\lambda\}$`的历史记录，每一代中都从头开始估计。
+ *秩-一更新*：从历史中估计移动步长`$y_i$`和符号信息。
