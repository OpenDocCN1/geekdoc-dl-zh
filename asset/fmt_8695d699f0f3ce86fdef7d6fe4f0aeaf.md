
请注意，在 `sigmoid` 函数的实现中，使用 `numpy.exp()` 计算加权和的指数。

```python
def sigmoid(sop):
    return 1.0 / (1 + numpy.exp(-1 * sop))

def error(predicted, target):
    return numpy.power(predicted - target, 2)

def error_predicted_deriv(predicted, target):
    return 2 * (predicted - target)

def activation_sop_deriv(sop):
    return sigmoid(sop) * (1.0 - sigmoid(sop))

def sop_w_deriv(x):
    return x

def update_w(w, grad, learning_rate):
    return w - learning_rate * grad
```

## 准备输入和输出

构建好这 6 个函数后，代码的下一部分准备输入、输出、权重和学习率。输入 `X1` 的值为 `0.1`，`target`（即 `Y`）为 `0.3`。权重 `w` 使用 `numpy.random.rand()` 进行随机初始化，该函数返回一个介于 0 和 1 之间的数字。学习率设置为 `0.01`。

```python
x = 0.1
target = 0.3
learning_rate = 0.01
w = numpy.random.rand()
print("Initial W : ", w)
```

## 正向传播

代码的下一部分通过正向传播，将输入和权重在网络中传播，直至计算出预测输出，然后是误差。

首先，计算输入和权重之间的加权和。然后将加权和传递给 `sigmoid()` 函数。请记住，`sigmoid()` 函数的输出被视为预测输出。

### 前向传播

```python
y = w * x
predicted = sigmoid(y)
err = error(predicted, target)
```

在计算出预测输出后，最后一步是使用 `error()` 函数计算误差。完成此操作后，前向传播就结束了。

### 反向传播

下一个导数，即预测（激活）输出对加权和（SOP）的导数，是使用 `activation_sop_deriv()` 函数计算的。结果存储在变量 `g2` 中。最后，使用 `sop_w_deriv()` 函数计算加权和与权重 `w` 之间的最后一个导数，并将结果存储在变量 `g3` 中。

```python
g1 = error_predicted_deriv(predicted, target)
g2 = activation_sop_deriv(predicted)
g3 = sop_w_deriv(x)

grad = g3 * g2 * g1
print(predicted)

w = update_w(w, grad, learning_rate)
```

在计算链中的所有导数并将其值存储在三个变量 `g1`、`g2` 和 `g3` 中之后，下一步是通过将所有这些导数相乘来计算误差对权重的导数。这返回了用于更新权重值的梯度。权重使用 `update_w()` 函数进行更新，该函数接受三个参数：

- `w`：权重。
- `grad`：权重的梯度。
- `learning_rate`：学习率。

通过调用 `update_w()` 函数，返回权重 `w` 的新值，该值替换旧值。基于 `w` 的新值，应重复前向和反向传播中的计算。

## 训练网络

前面的代码没有使用更新后的权重重新训练网络。神经网络通常通过在多次迭代中更新网络权重来进行训练。这有助于找到更好的权重值，从而减少预测误差。

下面的代码使用一个 `for` 循环来重复前向和反向传播中的计算 80,000 次迭代。你可以改变学习率和迭代次数，直到网络做出良好的预测。

```python
import numpy

def sigmoid(sop):
    return 1.0 / (1 + numpy.exp(-1 * sop))

def error(predicted, target):
    return numpy.power(predicted - target, 2)

def error_predicted_deriv(predicted, target):
    return 2 * (predicted - target)

def activation_sop_deriv(sop):
    return sigmoid(sop) * (1.0 - sigmoid(sop))

def sop_w_deriv(x):
    return x

def update_w(w, grad, learning_rate):
    return w - learning_rate * grad

x = 0.1
target = 0.3
learning_rate = 0.01
w = numpy.random.rand()
print("初始权重 W : ", w)

old_err = 0
for k in range(80000):
    # 前向传播
    y = w * x
    predicted = sigmoid(y)
    err = error(predicted, target)

    # 反向传播
    g1 = error_predicted_deriv(predicted, target)
    g2 = activation_sop_deriv(predicted)
    g3 = sop_w_deriv(x)

    grad = g3 * g2 * g1
    print(predicted)

    w = update_w(w, grad, learning_rate)

    old_err = err
```

代码完成后，图 3.2 展示了网络预测值随迭代次数的变化情况。网络在 50,000 次迭代后达到了期望的输出。请注意，通过改变学习率，你可以用更少的迭代次数达到期望的输出。

![](img/7cb7430374f31195cd5213ade532fcf7_51_0.png)

**图 3.2** 学习率为 0.01 时的网络预测值与迭代次数关系图。

![](img/7cb7430374f31195cd5213ade532fcf7_51_1.png)

**图 3.3** 学习率为 0.5 时的网络预测值与迭代次数关系图。

![](img/7cb7430374f31195cd5213ade532fcf7_52_0.png)

**图 3.4** 网络误差与迭代次数关系图。

当学习率为 0.5 时，图 3.3 显示了预测输出如何随迭代次数变化。网络仅在 10,000 次迭代后就达到了期望的输出。

图 3.4 显示了学习率为 0.5 时网络误差随迭代次数的变化情况。

# 结论

本章讨论了仅具有 1 个输入和 1 个输出的神经网络的工作数学原理。这是最基础的网络架构类型。没有使用隐藏层，训练时也只使用了单个样本。在讨论了神经网络在前向和反向传播中的工作原理之后，本章详细讨论了如何在 Python 中实现该示例。

第 4 章在此基础上，探讨了两种架构。第一种有 2 个输入，而不是 1 个。这与本章讨论的情况相差不远。第二种架构将输入数量增加到 10 个。为了避免在输入数量变化时修改代码，第 4 章构建了一个适用于任意数量输入的 Python 实现。

## 第 4 章

## 处理任意数量的输入

### 本章大纲

- **具有 2 个输入和 1 个输出的神经网络** 47
  - 数学示例 48
  - **Python™ 实现** 50
    - 代码修改 52
    - 训练神经网络 53
- **具有 10 个输入和 1 个输出的神经网络** 56
  - 训练神经网络 62
- **具有任意数量输入的神经网络** 66
  - 输入赋值 66
  - 权重初始化 67
  - 计算加权和（SOP） 67
  - 计算加权和对权重的导数 68
  - 计算权重梯度 68
  - 更新权重 69
  - 结论 74

### 摘要

第 3 章实现了一个仅具有 1 个输入和 1 个输出的基础神经网络，并使用单个样本进行训练。本章扩展了之前的实现，直到构建出能够处理任意数量输入的网络。

本章讨论的第一种架构有 2 个输入和 1 个输出。第二种架构在输入层有 10 个神经元，而不是 2 个。通过这些示例，归纳出了一些用于实现能够处理任意数量输入的网络的通用规则。

### 具有 2 个输入和 1 个输出的神经网络

本节扩展了 [第 3 章](https://example.com) 中的神经网络实现，使其能够处理具有 2 个输入而非仅 1 个输入的输入层。该神经网络的示意图见图 4.1。

每个输入都有不同的权重。对于第一个输入 `X1`，有一个权重 `W1`。对于第二个输入 `X2`，其权重是 `W2`。在前向和反向传播中如何处理这 2 个参数？

关于前向传播，情况很简单。我们需要做的就是根据这些输入计算加权和。对于 2 个输入，加权和将根据以下等式计算。

$$SOP = W_1X_1 + W_2X_2$$

Python™ 深度学习与神经网络入门

![](img/7cb7430374f31195cd5213ade532fcf7_54_0.png)

**图 4.1** 具有 2 个输入和 1 个输出的神经网络架构。

计算出加权和后，将结果应用于激活函数以返回预测输出。

$$\text{sigmoid}(\text{sop}) = \frac{1}{1+e^{-\text{SOP}}}$$

最后，像往常一样计算误差。

$$\text{error} = (\text{predicted} - \text{target})^2$$

因此，在前向传播中处理多个输入所需做的是正确计算加权和，即每个输入乘以其对应的权重并将乘积求和。

关于反向传播，需要做的工作更多。为了简化问题，以下方程式列出了误差相对于两个权重 `W1` 和 `W2` 的导数链。这两个链之间有什么区别？

$$\frac{d\text{Error}}{dW_1} = \frac{d\text{Error}}{d\text{Predicted}} \cdot \frac{d\text{Predicted}}{d\text{SOP}} \cdot \frac{d\text{SOP}}{dW_1}$$

$$\frac{d\text{Error}}{dW_2} = \frac{d\text{Error}}{d\text{Predicted}} \cdot \frac{d\text{Predicted}}{d\text{SOP}} \cdot \frac{d\text{SOP}}{dW_2}$$

区别在于如何计算加权和与权重之间的最后一个导数。前两个导数对于所有权重都是相同的。

下一节将通过一个简单的数学示例应用这些理论。

### 数学示例

用于训练神经网络的样本以及初始权重见表 4.1。两个输入 `X1` 和 `X2` 的值分别为 2 和 3。输出 `Y` 为 1。两个权重 `W1` 和 `W2` 的初始值分别为 0.7 和 0.2。根据输入及其权重，加权和根据以下等式计算。其值为 2。

| $X_1$ (输入) | $X_2$ (输入) | $Y$ (输出) | $W_1$ (初始值) | $W_2$ (初始值) |
|---|---|---|---|---|
| 2 | 3 | 1 | 0.7 | 0.2 |

$SOP = W_1X_1 + W_2X_2 = 0.7(2) + 0.2(3) = 2$

然后，根据下一个公式，将 `SOP` 应用于 `sigmoid` 函数。结果是 $0.881$。请注意，`SOP` 被视为预测输出。

$\text{sigmoid}(sop) = \frac{1}{1 + e^{-SOP}} = \frac{1}{1 + e^{-2}} = 0.881$

基于预测输出和目标输出，下一个公式计算误差，其值等于 $0.0142$。

$error = (\text{predicted} - \text{target})^2 = (0.881 - 1.0)^2 = 0.0142$

前向传播以计算误差结束，反向传播开始。在反向传播中，从误差到 2 个权重的链式结构中有 3 个导数。对于第一个权重 $W1$，其导数链如下。

$\frac{dError}{dW_1} = \frac{dError}{d\text{Predicted}} \frac{d\text{Predicted}}{d\text{SOP}} \frac{d\text{SOP}}{dW_1}$

从左到右开始，误差相对于预测输出的导数根据下一个公式计算。其值为 $-0.238$。

$\frac{dError}{d\text{Predicted}} = 2(\text{predicted} - \text{target}) = 2(0.881 - 1.0) = -0.238$

下一个公式计算预测输出相对于 `SOP` 的导数。结果是 $0.105$。

$\frac{d\text{Predicted}}{d\text{SOP}} = \left( \frac{1}{1 + e^{-SOP}} \right) \left( 1 - \frac{1}{1 + e^{-SOP}} \right) = \left( \frac{1}{1 + e^{-2}} \right) \left( 1 - \frac{1}{1 + e^{-2}} \right) = 0.207$

下一个公式计算 `SOP` 相对于权重 $W1$ 的导数。

$\frac{d\text{SOP}}{dW1} = X_1 = 2$

在计算了误差和 $W1$ 之间链中的所有导数之后，将这些导数相乘，得到用于更新 $W1$ 的梯度。

$$\frac{d\text{Error}}{dW_1} = \frac{d\text{Error}}{d\text{Predicted}} \frac{d\text{Predicted}}{d\text{SOP}} \frac{d\text{SOP}}{dW_1} = -0.238(0.207)(2) = -0.099$$

根据 `W1` 的梯度，其新值为 0.725，假设学习率为 0.5。

$$W_1\text{new} = W_1\text{old} - learning\_rate * grad = 0.7 - 0.5(-0.098) = 0.749$$

对于第二个权重 `W2`，其导数链在下一个公式中给出。

$$\frac{d\text{Error}}{dW_2} = \frac{d\text{Error}}{d\text{Predicted}} \frac{d\text{Predicted}}{d\text{SOP}} \frac{d\text{SOP}}{dW_2}$$

在计算 `W1` 的梯度时，误差和 `W2` 之间链中的前 2 个导数已经计算过，其值分别为 -0.238 和 0.207。剩下的 `SOP` 相对于 `W2` 的导数在下一个公式中计算。其值为 3。

$$\frac{d\text{SOP}}{dW2} = X_2 = 3$$

基于误差和 `W2` 之间链中的 3 个导数，`W2` 的梯度在下一个公式中计算。梯度为 -0.148。

$$\frac{d\text{Error}}{dW_2} = \frac{d\text{Error}}{d\text{Predicted}} \frac{d\text{Predicted}}{d\text{SOP}} \frac{d\text{SOP}}{dW_2} = (-0.238)(0.207)(3) = -0.148$$

`W2` 的新值根据下一个公式计算，假设学习率为 0.5，其结果为 0.274。

$$W_2\text{new} = W_2\text{old} - learning\_rate * grad = 0.2 - 0.5(-0.148) = 0.274$$

此时，2 个权重 `W1` 和 `W2` 的新值分别为 0.749 和 0.274。

在讨论了前向和反向传播中的计算之后，下一节将构建该网络的 Python 实现。

## Python™ 实现

以下代码给出了 Python 实现，它在前向和反向传播中构建了一个 ANN，用于处理 2 个输入和 1 个输出。

与第 3 章中开发的代码相比，本代码中的变化将在下一小节中讨论。
