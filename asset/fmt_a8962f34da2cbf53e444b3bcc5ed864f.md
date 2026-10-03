
# 二阶导数的使用

二阶导数的使用超出了本文的范围，所以我们将简要地看看它是什么。

## 二阶导数检验和二阶优化

如果函数是一条线，仅仅梯度就足以告诉我们它的曲率（即，如果`slope < 0`那么函数下降；如果`slope > 0`那么它上升；而`slope = 0`表示一条平线，如前所述）。否则，我们可以使用二阶导数。比如对于一个二次函数，导数是一条线，那么我们可以取导数的导数，用上面的类比。

这对于评估临界点`f'(x) = 0`特别有用。这里，如果二阶导数`f''(x) > 0`，那么当我们向右移动时，`f'(x)`随着我们向左移动而增大和减小。这意味着我们处于局部最小值。同样，当`f''(x) < 0`时，我们处于局部最大值。然而很遗憾的是，在`f''(x) = 0`的时候，是鞍点还是平面没有定论。但是在多维度上，实际上在某些情况下是可以找到鞍点的正证据的。这被称为**二阶导数测试**。

在多维或多元函数的情况下，我们有[海森矩阵](https://en.wikipedia.org/wiki/Hessian_matrix)。这些就像雅可比，但是有二阶导数。同样，黑森是梯度的雅可比。

现在，如果你注意到，有了关于函数曲率的信息，我们实际上可以为参数更新确定一个正确的步长，它不会超过函数值。我们可以通过在优化中包含 Hessian 矩阵来做到这一点。一种最简单的方法叫做[牛顿法](https://en.wikipedia.org/wiki/Newton%27s_method_in_optimization):

```
x' = x - H⁻¹∇f
```

这属于使用海森矩阵的整个算法家族——**二阶优化**算法。另一方面，使用梯度的算法被称为**一阶优化**算法。

## 为什么不对神经网络使用二阶优化算法？

它们在速度和内存方面非常昂贵。为了构造 hessian 矩阵，我们需要所有变量和梯度组合的导数，也就是 O(n)。

此外，实现二阶导数非常困难。[这里列出了二阶优化算法的其他问题](https://stats.stackexchange.com/questions/394083/why-second-order-sgd-convergence-methods-are-unpopular-for-deep-learning)，这使得它们不适用于神经网络。

# 计算梯度

我们可以用两种方法做到这一点：有限差分公式和使用微积分。

## 使用有限差分

对于所有的偏导数，我们可以直接应用前面看到的公式。但是，建议使用修改后的版本：

```
f'(x) = (f(x + h) − f(x − h)) / 2h
```

这部电影探索了问题的两面。要计算梯度：

```
enumerate all parameters with i
    backup = x[i]

    x[i] = backup - h
    fxminush = f(x)

    x[i] = backup + h
    fxplush = f(x)

    x[i] = backup

    gradient[i] = (fxplush - fxminush) / 2h
```

这种方法的明显缺点是它是近似的。此外，上述循环将在每次更新时运行。所以基本上，如果我们有一百万个参数和一千个步骤，这将运行`1000 * 1000000`次迭代。这非常昂贵，仅用于[梯度检查](https://cs231n.github.io/neural-networks-3/#gradcheck)健全性测试。

## 使用微积分

我们可以用函数导数的直接公式来代替近似公式。之后，我们可以使用这个导数获得梯度，它可以直接用于更新步骤。

> 然而，这并不是现代机器学习库的确切工作方式——相反，它们使用[自动微分](https://en.wikipedia.org/wiki/Automatic_differentiation)。其思想是，我们所做的所有运算最终都是初等算术（加、减、乘、除）运算和初等函数（sin、cos、log 等）的序列或组合。因此人们可以记录执行的顺序并应用[链规则](https://www.khanacademy.org/math/ap-calculus-ab/ab-differentiation-2-new/ab-3-1a/v/chain-rule-introduction)。

# 履行

最后，让我们尝试为 TensorFlow 实现一个优化器。关于在 TensorFlow 中实现自定义优化器的更多信息，[参见此](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers/Optimizer#creating_a_custom_optimizer_2)。

来源：作者代码

为了测试这一点，我首先针对[内置的 SGD 优化器](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers/SGD)训练了一个用于[简单 MNIST 分类](https://www.tensorflow.org/tutorials/keras/classification)的模型，然后是这个模型，并比较了结果：

![](img/70721e1ff8ef88f9f7e5062b117bf0bc.png)

训练 MNIST 分类：**左：**内置 SGD，**右：**我们的优化器。来源：图片由作者提供

我们可以看到它运行良好。

# 结论

在这篇相当详尽的文章中，

1. 我们讨论了优化的必要性。然后，我们看到了一些优化策略，并介绍了基于梯度的优化算法。
2. 我们讲了梯度下降算法，回答了几个为什么，什么是 w.r.t 梯度下降。我们还推导了参数更新的表达式。
3. 然后，我们简要地谈到了雅可比、黑森和二阶优化算法的思想。
4. 我们看到了如何计算任意给定函数的梯度，并比较了两种方法。
5. 最后，我们为张量流实现了一个简单的梯度下降优化器。

# 参考

[## 深度学习

### 深度学习教材是一个资源，旨在帮助学生和从业人员进入机器领域…

www.deeplearningbook.org](https://www.deeplearningbook.org/)

[## 用于视觉识别的 CS231n 卷积神经网络

### 目录：在上一节中，我们介绍了图像分类环境中的两个关键组件…

cs231n.github.io](https://cs231n.github.io/optimization-1/)

[## 为什么需要梯度下降？

### 感谢您为交叉验证提供答案！请务必回答问题。提供详细信息并分享…

stats.stackexchange.com](https://stats.stackexchange.com/questions/212619/why-is-gradient-descent-required)

为什么梯度是最陡上升的方向：[https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/gradient-and-directional-derivatives/v/why-the-gradient-is-the-direction-of-steepest-ascent](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives/gradient-and-directional-derivatives/v/why-the-gradient-is-the-direction-of-steepest-ascent)

[## 为什么二阶 SGD 收敛方法在深度学习中不受欢迎？

### 似乎，特别是对于深度学习，有一些非常简单的方法可以优化 SGD…

stats.stackexchange.com](https://stats.stackexchange.com/questions/394083/why-second-order-sgd-convergence-methods-are-unpopular-for-deep-learning)

[## 基本分类：对服装图像进行分类 | TensorFlow 核心

### 本指南训练一个神经网络模型来分类服装图像，如运动鞋和衬衫。没关系，如果你…

www.tensorflow.org](https://www.tensorflow.org/tutorials/keras/classification)

[## TF.keras.optimizers.Optimizer | TensorFlow v2.10.0

### Keras 优化器的基类。

www.tensorflow.org](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers/Optimizer#creating_a_custom_optimizer_2)
