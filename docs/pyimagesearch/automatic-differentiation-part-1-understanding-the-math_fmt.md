
# 自动微分第 1 部分：理解数学

> 原文：<https://pyimagesearch.com/2022/12/05/automatic-differentiation-part-1-understanding-the-math/>

---

## 目录

---

## 自动微分第一部分：理解数学

在本教程中，你将学习**反向传播**所需的自动微分背后的数学。

本课是关于 **Autodiff 101 - 从头开始了解自动区分的两部分系列的第一部分**：

1. [***自动微分第一部分：理解数学***](https://pyimg.co/pyxml)（今日教程）
2. *自动微分第 2 部分：使用微克实现*

**要了解自动微分，** ***只需继续阅读。***

---

## 自动微分第一部分：理解数学

想象你正徒步下山。天很黑，有很多颠簸和转弯。你无法知道如何到达中心。现在想象一下，你每前进一次，都要暂停一下，拿出山丘的拓扑图，计算下一组你的方向和速度。听起来很无趣，对吧？

如果你读过我们的教程，你会知道这个类比指的是什么。小山是你的损失景观，拓扑图是多元微积分的规则集，你是神经网络的参数。目标是达到全局最小值。

这就引出了一个疑问：

> *为什么我们今天使用深度学习框架？*

脑海里首先闪现的是**自动微分**。我们写向前传球，就是这样；不用担心后传。每个操作符都是自动微分的，并等待在优化算法中使用（如随机梯度下降）。

今天在本教程中，我们将走过自动微分的山谷。

---

### 简介

在本节中，我们将为理解 `autodiff` 奠定必要的基础。

---

#### 雅可比

让我们考虑一个函数 `F: R^n → R`。`F` 是一个多元函数，同时依赖于多个变量。这里的多个变量可以是 `x = {x₁, x₂, …, xₙ}`。函数的输出是一个**标量值**。这可以被视为一个神经网络，它接收一张图像并输出图像中存在狗的概率。

**注意**：让我们回忆一下，在神经网络中，我们计算的是关于参数（权重和偏差）而不是输入（图像）的梯度。因此，函数的域是参数而不是输入，这有助于保持梯度计算的可访问性。我们现在需要从使**简单**和**有效**的角度考虑我们在本教程中所做的一切，以获得关于权重和偏差（*参数*）的梯度。**图 1** 对此进行了说明。

神经网络由许多子层组成。所以让我们考虑一下我们的函数 `F(x)` 作为多个函数（原始操作）的组合：

`F(x) = D ∘ C ∘ B ∘ A`

该功能 `F(x)` 由四个原始函数组成，即 `D, C, B, 和 A`。对于不熟悉组合的人来说，我们可以称 `F(x)` 为一个函数，其中 `D(C(B(A(x))))` 等于 `F(x)`。

下一步是找到 `F(x)` 的梯度。然而，在深入函数的梯度之前，让我们重新审视雅可比矩阵。事实证明，多元函数的导数是一个雅可比矩阵，由函数相对于其依赖的所有变量的偏导数组成。

考虑两个多元函数 `u` 和 `v`，它们依赖于变量 `x` 和 `y`。雅可比矩阵如下所示：

```
∂(u, v)/∂(x, y) = [[∂u/∂x, ∂u/∂y],
                   [∂v/∂x, ∂v/∂y]]
```

现在让我们计算函数 `F(x)` 的雅可比矩阵。我们需要注意到，该函数依赖于 `n` 个变量 `x = {x₁, x₂, …, xₙ}`，并输出一个标量值。这意味着雅可比矩阵将是一个行向量。

```
F'(x) = ∂y/∂x = [∂y/∂x₁, …, ∂y/∂xₙ]
```

---

#### 链式法则

还记得我们的函数 `F(x)` 是由许多原始函数组成的吗？这种复合函数的导数需要借助链式法则来计算。为了帮助我们理解链式法则，让我们先写下组合过程，然后定义中间值。

`F(x) = D(C(B(A(x))))` 由以下部分组成：

- `y = D(c)`
- `c = C(b)`
- `b = B(a)`
- `a = A(x)`

现在组合已经拼出来了，我们先来求中间值的导数。

- `D'(c) = ∂y/∂c`
- `C'(b) = ∂c/∂b`
- `B'(a) = ∂b/∂a`
- `A'(x) = ∂a/∂x`

现在借助链式法则，我们推导出函数 `F(x)` 的导数：

```
F'(x) = ∂y/∂c * ∂c/∂b * ∂b/∂a * ∂a/∂x
```

---

#### 混合了雅可比和链式法则

在了解了雅可比矩阵和链式法则之后，让我们一起将两者形象化。如**图二**所示。

```
F'(x) = ∂y/∂x = [∂y/∂x₁, …, ∂y/∂xₙ]
F'(x) = ∂y/∂c * ∂c/∂b * ∂b/∂a * ∂a/∂x
```

我们函数 `F(x)` 的导数就是中间项的雅可比矩阵的矩阵乘法。

现在，这就是我们要问的问题：

> 我们做矩阵乘法的顺序有关系吗？

---

#### 正向和反向累加

在本节中，我们试图理解雅可比矩阵乘法排序问题的答案。

在两种极端情况下，我们可以对乘法进行排序：正向累加和反向累加。

---

#### 正向累加

如果我们按照与函数 `F(x)` 相同的顺序从右到左排列乘法，这个过程称为正向累加。思考排序的最佳方式是在等式中放置括号，如**图 3** 所示。



![F^\prime(x) \ = \ \displaystyle\frac{\partial{y}}{\partial{c}} \left(\frac{\partial{c}}{\partial{b}} \left(\frac{\partial{b}}{\partial{a}} \displaystyle\frac{\partial{a}}{\partial{x}}\right)\right)](img/e52dd5d55959dbfcc3bae1f8637478e8.png "F^\prime(x) \ = \ \displaystyle\frac{\partial{y}}{\partial{c}} \left(\frac{\partial{c}}{\partial{b}} \left(\frac{\partial{b}}{\partial{a}} \displaystyle\frac{\partial{a}}{\partial{x}}\right)\right)")

使用功能![F : \mathbb{R}^{n} \to \mathbb{R}](img/24cb24ffa7b6280665db6f9f7cab3ca1.png "F : \mathbb{R}^{n} \to \mathbb{R}")，前向累加过程在所有步骤中都是矩阵乘法。这涉及更多的 [FLOPs](https://stackoverflow.com/a/60275432/19623137)。

**注意：** 向前累加在我们想要得到一个函数的导数的时候是很有好处的![F: \mathbb{R} \to \mathbb{R}^{n}](img/ceebc0f8f5f4450a6df2815dcf1e0952.png "F: \mathbb{R} \to \mathbb{R}^{n}")。

理解转发累加的另一种方式是考虑雅可比矢量积（JVP）。考虑一个雅各比派![F^\prime(x)](img/afb70686ec8aacbd739feea64397aaac.png "F^\prime(x)")和一个向量![v](img/5cf5c733f94b1c39da6382d8e46f92a3.png "v")。雅可比-矢量积（Jacobian-Vector Product）看起来是![F^\prime(x)v](img/0152e3550aaf75c6cf76f8da35637e05.png "F^\prime(x)v")：

![F^\prime(x)v \ = \ \displaystyle\frac{\partial{y}}{\partial{c}} \left(\displaystyle\frac{\partial{c}}{\partial{b}} \left(\displaystyle\frac{\partial{b}}{\partial{a}} \left(\displaystyle\frac{\partial{a}}{\partial{x}} v\right)\right)\right)](img/a2b96dbc8d299f394b5ce42d1e9fc73e.png "F^\prime(x)v \ = \ \displaystyle\frac{\partial{y}}{\partial{c}} \left(\displaystyle\frac{\partial{c}}{\partial{b}} \left(\displaystyle\frac{\partial{b}}{\partial{a}} \left(\displaystyle\frac{\partial{a}}{\partial{x}} v\right)\right)\right)")

这样做是为了让我们在所有阶段都有矩阵向量乘法（这使得过程更有效）。

➤ **问题：** 如果我们有一个雅可比矢量积，我们如何从中获得雅可比？

➤ **回答：** 我们传递一个热点向量，一次得到雅可比矩阵的每一列。

因此，我们可以将前向累加视为一个过程，在此过程中，我们构建每列的雅可比矩阵。

---

#### [**反向积累**](#TOC)

假设我们从左到右对乘法进行排序，方向与函数求值的方向相反。在这种情况下，这个过程叫做反向积累。该过程的示意图如**图 4** 所示。

![F^\prime(x) \ = \ \left(\left(\displaystyle\frac{\partial{y}}{\partial{c}} \displaystyle\frac{\partial{c}}{\partial{b}}\right) \displaystyle\frac{\partial{b}}{\partial{a}} \right)\displaystyle\frac{\partial{a}}{\partial{x}}](img/e987958081400bc34847500a086deb59.png "F^\prime(x) \ = \ \left(\left(\displaystyle\frac{\partial{y}}{\partial{c}} \displaystyle\frac{\partial{c}}{\partial{b}}\right) \displaystyle\frac{\partial{b}}{\partial{a}} \right)\displaystyle\frac{\partial{a}}{\partial{x}}")

事实证明，用反向累加来推导一个函数的导数![F : \mathbb{R}^{n} \to \mathbb{R}](img/24cb24ffa7b6280665db6f9f7cab3ca1.png "F : \mathbb{R}^{n} \to \mathbb{R}")在所有步骤中都是向量到矩阵的乘法。这意味着对于特定的函数，反向累加比前向累加具有更少的 FLOPs。

理解前向累加的另一种方法是考虑一个矢量雅可比乘积（VJP）。考虑一个雅各比派![F^\prime(x)](img/afb70686ec8aacbd739feea64397aaac.png "F^\prime(x)")和一个向量![v](img/5cf5c733f94b1c39da6382d8e46f92a3.png "v")。矢量-雅可比乘积（Vector-Jacobian Product）看起来是![v^{T}F^\prime(x)](img/55c7a586fe5ce78e8823802e46773ed6.png "v^{T}F^\prime(x)")：

![v^{T}F^\prime(x) \ = \ \left(\left(\left(v^{T} \displaystyle\frac{\partial{y}}{\partial{c}}\right) \displaystyle\frac{\partial{c}}{\partial{b}}\right) \displaystyle\frac{\partial{b}}{\partial{a}}\right)\displaystyle\frac{\partial{a}}{\partial{x}}](img/2770acaf3556ef64c754af0f05436ac3.png "v^{T}F^\prime(x) \ = \ \left(\left(\left(v^{T} \displaystyle\frac{\partial{y}}{\partial{c}}\right) \displaystyle\frac{\partial{c}}{\partial{b}}\right) \displaystyle\frac{\partial{b}}{\partial{a}}\right)\displaystyle\frac{\partial{a}}{\partial{x}}")

这允许我们在所有阶段进行向量矩阵乘法（这使得过程更有效）。

➤ **问题：** 如果我们有一个向量雅可比乘积，我们如何从中获得雅可比？

➤ **回答：** 我们传递一个独热向量，一次得到雅可比矩阵的每一行。

所以我们可以把逆向累加看作是一个建立每行雅可比矩阵的过程。

现在，如果我们考虑我们之前提到的函数![F(x)](img/08d1b56e1e49db8d9464fb1e6f6c73bf.png "F(x)")，我们知道雅可比![F^\prime(x)](img/afb70686ec8aacbd739feea64397aaac.png "F^\prime(x)")是一个行向量。因此，如果我们应用反向累加过程，即矢量-雅可比乘积，我们可以一次性获得行向量。另一方面，如果我们应用前向累加过程，即雅可比-矢量乘积，我们将获得一个单元素作为列，并且需要迭代才能构建整个行。

这就是为什么反向累加在神经网络文献中更常用的原因。

---

---

## [**汇总**](#TOC)

在本教程中，我们学习了自动微分的数学，以及如何将其应用于神经网络的参数。下一篇教程将对此进行扩展，看看我们如何使用 python 包实现自动微分。该实现将涉及创建 python 包并使用它来训练神经网络的逐步演练。

你喜欢关于自动微分基础的数学教程吗？让我们知道。

**推特：** [@PyImageSearch](https://twitter.com/pyimagesearch)

---

### [**参考文献**](#TOC)

*   [自动微分—VideoLectures.NET](http://videolectures.net/deeplearning2017_johnson_automatic_differentiation/)

---

### [**引用信息**](#TOC)

A. R. Gosthipaty 和 R. Raha。“自动微分第一部分：理解数学”， *PyImageSearch* ，P. Chugh、S. Huot、K. Kidriavsteva 和 A. Thanki 编辑。，2022 年，[https://pyimg.co/pyxml](https://pyimg.co/pyxml)

```py
@incollection{ARG-RR_2022_autodiff1,
  author = {Aritra Roy Gosthipaty and Ritwik Raha},
  title = {Automatic Differentiation Part 1: Understanding the Math},
  booktitle = {PyImageSearch},
  editor = {Puneet Chugh and Susan Huot and Kseniia Kidriavsteva and Abhishek Thanki},
  year = {2022},
  note = {https://pyimg.co/pyxml},
}
```

---
---
