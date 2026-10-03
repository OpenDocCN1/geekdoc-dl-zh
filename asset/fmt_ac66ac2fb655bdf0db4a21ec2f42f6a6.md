

# 一些神经切向核背后的数学知识

> 原文：[`lilianweng.github.io/posts/2022-09-08-ntk/`](https://lilianweng.github.io/posts/2022-09-08-ntk/)

众所周知，神经网络是过度参数化的，通常可以轻松拟合具有接近零训练损失的数据，并在测试数据集上具有良好的泛化性能。尽管所有这些参数都是随机初始化的，但优化过程可以始终导致类似的良好结果。即使模型参数的数量超过训练数据点的数量，这也是正确的。

**神经切向核（NTK）**（[Jacot et al. 2018](https://arxiv.org/abs/1806.07572)）是一个核，用于通过梯度下降解释神经网络在训练过程中的演变。它深入探讨了为什么具有足够宽度的神经网络在被训练以最小化经验损失时可以始终收敛到全局最小值。在本文中，我们将深入探讨 NTK 的动机和定义，以及在不同初始化条件下对具有无限宽度的神经网络的确定性收敛的证明，通过在这种设置中对 NTK 进行表征。

> 🤓 与我之前的文章不同，这篇主要关注少量核心论文，而不是广泛涵盖该领域的文献综述。NTK 之后有许多有趣的工作，对理解神经网络学习动态进行了修改或扩展，但它们不会在这里涵盖。目标是以清晰易懂的格式展示 NTK 背后的所有数学知识，因此本文具有相当高的数学密度。如果您发现任何错误，请告诉我，我将很乐意快速更正。提前感谢！

# 基础知识

本节包含对几个非常基本概念的回顾，这些概念是理解神经切向核的核心。随意跳过。

## 向量对向量的导数

给定输入向量 $\mathbf{x} \in \mathbb{R}^n$（作为列向量）和函数 $f: \mathbb{R}^n \to \mathbb{R}^m$，关于 $\mathbf{x}$ 的导数是一个 $m\times n$ 矩阵，也称为[*雅可比矩阵*](https://en.wikipedia.org/wiki/Jacobian_matrix_and_determinant)：

$$ J = \frac{\partial f}{\partial \mathbf{x}} = \begin{bmatrix} \frac{\partial f_1}{\partial x_1} & \dots &\frac{\partial f_1}{\partial x_n} \\ \vdots & & \\ \frac{\partial f_m}{\partial x_1} & \dots &\frac{\partial f_m}{\partial x_n} \\ \end{bmatrix} \in \mathbb{R}^{m \times n} $$

在本文中，我使用整数下标来指代向量或矩阵值中的单个条目；即 $x_i$ 表示向量 $\mathbf{x}$ 中的第 $i$ 个值，$f_i(.)$ 是函数输出中的第 $i$ 个条目。

对于向量关于向量的梯度定义为 $\nabla_\mathbf{x} f = J^\top \in \mathbb{R}^{n \times m}$，当 $m=1$（即，标量输出）时，这种形式也是有效的。

## 微分方程

微分方程描述一个或多个函数及其导数之间的关系。有两种主要类型的微分方程。

+ (1) *ODE（常微分方程）*只包含一个未知函数的一个随机变量。ODEs 是本文中使用的微分方程的主要形式。ODE 的一般形式如$(x, y, \frac{dy}{dx}, \dots, \frac{d^ny}{dx^n}) = 0$。

+ (2) *PDE（偏微分方程）*包含未知的多变量函数及其偏导数。

让我们回顾一下微分方程及其解的最简单情况。*变量分离*（傅立叶方法）可用于当所有包含一个变量的项都移到一边时，而其他项都移到另一边。例如，

$$ \begin{aligned} \text{给定}a\text{是一个常数标量：}\quad\frac{dy}{dx} &= ay \\ \text{将相同变量移到同一侧：}\quad\frac{dy}{y} &= adx \\ \text{两侧加上积分：}\quad\int \frac{dy}{y} &= \int adx \\ \ln (y) &= ax + C' \\ \text{最终}\quad y &= e^{ax + C'} = C e^{ax} \end{aligned} $$

## 中心极限定理

给定一组独立同分布的随机变量，$x_1, \dots, x_N$，均值为$\mu$，方差为$\sigma²$，*中心极限定理（CTL）*表明当$N$变得非常大时，期望值将呈高斯分布。

$$ \bar{x} = \frac{1}{N}\sum_{i=1}^N x_i \sim \mathcal{N}(\mu, \frac{\sigma²}{n})\quad\text{当}N \to \infty $$

CTL 也可以应用于多维向量，然后我们需要计算随机变量$\Sigma$的协方差矩阵，而不是单一尺度$\sigma²$。

## 泰勒展开

[*泰勒展开*](https://en.wikipedia.org/wiki/Taylor_series)是将一个函数表示为无限项的组成部分之和，每个部分都用该函数的导数表示。函数$f(x)$在$x=a$处的泰勒展开可以写成：$$ f(x) = f(a) + \sum_{k=1}^\infty \frac{1}{k!} (x - a)^k\nabla^k_xf(x)\vert_{x=a} $$其中$\nabla^k$表示第$k$阶导数。

第一阶泰勒展开通常用作函数值的线性近似：

$$ f(x) \approx f(a) + (x - a)\nabla_x f(x)\vert_{x=a} $$

## 核函数和核方法

一个[*核函数*](https://en.wikipedia.org/wiki/Kernel_method)本质上是两个数据点之间的相似性函数，$K: \mathcal{X} \times \mathcal{X} \to \mathbb{R}$。它描述了对一个数据样本的预测对另一个数据样本的预测的敏感程度；或者换句话说，两个数据点有多相似。核函数应该是对称的，$K(x, x’) = K(x’, x)$。

根据问题结构，一些核函数可以分解为两个特征映射，一个对应一个数据点，核值是这两个特征的内积：$K(x, x’) = \langle \varphi(x), \varphi(x’) \rangle$。

*核方法*是一种非参数、基于实例的机器学习算法。假设我们已知所有训练样本$\{x^{(i)}, y^{(i)}\}$的标签，那么新输入$x$的标签通过加权和$\sum_{i} K(x^{(i)}, x)y^{(i)}$来预测。

## 高斯过程

*高斯过程（GP）*是一种通过对一组随机变量建模多元高斯概率分布的非参数方法。GP 假设函数的先验，然后根据观察到的数据点更新函数的后验。

给定数据点集合$\{x^{(1)}, \dots, x^{(N)}\}$，高斯过程假设它们遵循一个联合多元高斯分布，由均值$\mu(x)$和协方差矩阵$\Sigma(x)$定义。协方差矩阵$\Sigma(x)$中位置$(i,j)$处的每个条目由一个核$\Sigma_{i,j} = K(x^{(i)}, x^{(j)})$定义，也称为*协方差函数*。核心思想是 - 如果两个数据点被核视为相似，那么函数输出也应该接近。使用高斯过程对未知数据点进行预测等同于从该分布中抽取样本，通过给定观察到的数据点的未知数据点的条件分布。

查看[这篇文章](https://distill.pub/2019/visual-exploration-gaussian-processes/)，了解高质量且高度可视化的关于高斯过程的教程。

# 符号

让我们考虑一个具有参数$\theta$的全连接神经网络，$f(.;\theta): \mathbb{R}^{n_0} \to \mathbb{R}^{n_L}$。层从 0（输入）到$L$（输出）进行索引，每一层包含$n_0, \dots, n_L$个神经元，包括大小为$n_0$的输入和大小为$n_L$的输出。总共有$P = \sum_{l=0}^{L-1} (n_l + 1) n_{l+1}$个参数，因此我们有$\theta \in \mathbb{R}^P$。

训练数据集包含$N$个数据点，$\mathcal{D}=\{\mathbf{x}^{(i)}, y^{(i)}\}_{i=1}^N$。所有输入被表示为$\mathcal{X}=\{\mathbf{x}^{(i)}\}_{i=1}^N$，所有标签被表示为$\mathcal{Y}=\{y^{(i)}\}_{i=1}^N$。

现在让我们详细看一下每一层中的前向传播计算。对于$l=0, \dots, L-1$，每一层$l$定义一个带有权重矩阵$\mathbf{w}^{(l)} \in \mathbb{R}^{n_{l} \times n_{l+1}}$和偏置项$\mathbf{b}^{(l)} \in \mathbb{R}^{n_{l+1}}$的仿射变换$A^{(l)}$，以及一个逐点非线性函数$\sigma(.)$，它是[Lipschitz 连续的](https://en.wikipedia.org/wiki/Lipschitz_continuity)。

$$ \begin{aligned} A^{(0)} &= \mathbf{x} \\ \tilde{A}^{(l+1)}(\mathbf{x}) &= \frac{1}{\sqrt{n_l}} {\mathbf{w}^{(l)}}^\top A^{(l)} + \beta\mathbf{b}^{(l)}\quad\in\mathbb{R}^{n_{l+1}} & \text{; 预激活}\\ A^{(l+1)}(\mathbf{x}) &= \sigma(\tilde{A}^{(l+1)}(\mathbf{x}))\quad\in\mathbb{R}^{n_{l+1}} & \text{; 后激活} \end{aligned} $$

注意，*NTK 参数化* 在转换上应用了一个重新缩放权重 $1/\sqrt{n_l}$，以避免与无限宽度网络的发散。常数标量 $\beta \geq 0$ 控制偏置项的影响程度。

所有网络参数在以下分析中都初始化为独立同分布的高斯分布 $\mathcal{N}(0, 1)$。

# 神经切向核

**神经切向核 (NTK)** ([Jacot 等人，2018](https://arxiv.org/abs/1806.07572)) 是通过梯度下降理解神经网络训练的重要概念。在其核心，它解释了更新模型参数对一个数据样本的预测如何影响其他样本。

让我们逐步了解 NTK 背后的直觉。

要在训练期间最小化的经验损失函数 $\mathcal{L}: \mathbb{R}^P \to \mathbb{R}_+$ 定义如下，使用每个样本的成本函数 $\ell: \mathbb{R}^{n_0} \times \mathbb{R}^{n_L} \to \mathbb{R}_+$：

$$ \mathcal{L}(\theta) =\frac{1}{N} \sum_{i=1}^N \ell(f(\mathbf{x}^{(i)}; \theta), y^{(i)}) $$

根据链式法则，损失的梯度是：

$$ \nabla_\theta \mathcal{L}(\theta)= \frac{1}{N} \sum_{i=1}^N \underbrace{\nabla_\theta f(\mathbf{x}^{(i)}; \theta)}_{\text{大小为 }P \times n_L} \underbrace{\nabla_f \ell(f, y^{(i)})}_{\text{大小为 } n_L \times 1} $$

当跟踪网络参数 $\theta$ 在时间上的演变时，每次梯度下降更新都引入了一个微小步长的微小增量变化。由于更新步长足够小，可以近似看作是时间维度上的导数：

$$ \frac{d\theta}{d t} = - \nabla_\theta\mathcal{L}(\theta) = -\frac{1}{N} \sum_{i=1}^N \nabla_\theta f(\mathbf{x}^{(i)}; \theta) \nabla_f \ell(f, y^{(i)}) $$

再次，根据链式法则，网络输出根据导数的演变如下：

$$ \frac{df(\mathbf{x};\theta)}{dt} = \frac{df(\mathbf{x};\theta)}{d\theta}\frac{d\theta}{dt} = -\frac{1}{N} \sum_{i=1}^N \color{blue}{\underbrace{\nabla_\theta f(\mathbf{x};\theta)^\top \nabla_\theta f(\mathbf{x}^{(i)}; \theta)}_\text{神经切向核}} \color{black}{\nabla_f \ell(f, y^{(i)})} $$

在这里，我们找到了上述公式中蓝色部分定义的 **神经切向核 (NTK)**，$K: \mathbb{R}^{n_0}\times\mathbb{R}^{n_0} \to \mathbb{R}^{n_L \times n_L}$：

$$ K(\mathbf{x}, \mathbf{x}'; \theta) = \nabla_\theta f(\mathbf{x};\theta)^\top \nabla_\theta f(\mathbf{x}'; \theta) $$

输出矩阵中每个位置 $(m, n), 1 \leq m, n \leq n_L$ 的每个条目是：

$$ K_{m,n}(\mathbf{x}, \mathbf{x}'; \theta) = \sum_{p=1}^P \frac{\partial f_m(\mathbf{x};\theta)}{\partial \theta_p} \frac{\partial f_n(\mathbf{x}';\theta)}{\partial \theta_p} $$

一个输入 $\mathbf{x}$ 的“特征映射”形式是 $\varphi(\mathbf{x}) = \nabla_\theta f(\mathbf{x};\theta)$。

# 无限宽度网络

要理解为什么一个梯度下降的效果对于网络参数的不同初始化如此相似，一些开创性的理论工作从无限宽度的网络开始。我们将通过使用 NTK 来详细证明，无限宽度的网络在训练以最小化经验损失时可以收敛到全局最小值。

## 与高斯过程的连接

深度神经网络与高斯过程有深刻的联系（[Neal 1994](https://www.cs.toronto.edu/~radford/ftp/pin.pdf)）。$L$ 层网络的输出函数 $f_i(\mathbf{x}; \theta)$ 对于 $i=1, \dots, n_L$，是具有协方差 $\Sigma^{(L)}$ 的独立同分布的中心化高斯过程，递归定义如下：

$$ \begin{aligned} \Sigma^{(1)}(\mathbf{x}, \mathbf{x}') &= \frac{1}{n_0}\mathbf{x}^\top{\mathbf{x}'} + \beta² \\ \lambda^{(l+1)}(\mathbf{x}, \mathbf{x}') &= \begin{bmatrix} \Sigma^{(l)}(\mathbf{x}, \mathbf{x}) & \Sigma^{(l)}(\mathbf{x}, \mathbf{x}') \\ \Sigma^{(l)}(\mathbf{x}', \mathbf{x}) & \Sigma^{(l)}(\mathbf{x}', \mathbf{x}') \end{bmatrix} \\ \Sigma^{(l+1)}(\mathbf{x}, \mathbf{x}') &= \mathbb{E}_{f \sim \mathcal{N}(0, \lambda^{(l)})}[\sigma(f(\mathbf{x})) \sigma(f(\mathbf{x}'))] + \beta² \end{aligned} $$

[Lee & Bahri 等人 (2018)](https://arxiv.org/abs/1711.00165) 通过数学归纳法展示了一个证明：

(1) 让我们从 $L=1$ 开始，当没有非线性函数且输入仅通过简单的仿射变换处理时：

$$ \begin{aligned} f(\mathbf{x};\theta) = \tilde{A}^{(1)}(\mathbf{x}) &= \frac{1}{\sqrt{n_0}}{\mathbf{w}^{(0)}}^\top\mathbf{x} + \beta\mathbf{b}^{(0)} \\ \text{其中 }\tilde{A}_m^{(1)}(\mathbf{x}) &= \frac{1}{\sqrt{n_0}}\sum_{i=1}^{n_0} w^{(0)}_{im}x_i + \beta b^{(0)}_m\quad \text{对于 }1 \leq m \leq n_1 \end{aligned} $$

由于权重和偏置是独立同分布初始化的，这个网络的所有输出维度 ${\tilde{A}^{(1)}_1(\mathbf{x}), \dots, \tilde{A}^{(1)}_{n_1}(\mathbf{x})}$ 也是独立同分布的。给定不同的输入，第 $m$ 个网络输出 $\tilde{A}^{(1)}_m(.)$ 具有联合多元高斯分布，相当于具有协方差函数的高斯过程（我们知道均值 $\mu_w=\mu_b=0$ 和方差 $\sigma²_w = \sigma²_b=1$）

