
```python
# First Hidden Neuron
g3 = sop_w_deriv(w6_5_old[0])
g4 = sigmoid_sop_deriv(sop1)
g5 = sop_w_deriv(x)

grad_hidden1_input = g5 * g4 * g3 * g2 * g1

w1_3 = update_w(w1_3, grad_hidden1_input, learning_rate)
```

计算完链中的所有导数后，下一步是计算用于更新连接3个输入神经元和第一个隐藏神经元的3个权重的梯度。这是通过将变量`g1`、`g2`、`g3`、`g4`和`g5`相乘来完成的。结果保存在`grad_hidden1_input`变量中。最后，使用`update_w()`函数更新这3个权重。

处理其他隐藏神经元与之前的代码非常相似。从之前的5行代码中，只需要更改前两行。

关于第二个隐藏神经元，以下是更改：

1. 通过向`w6_5_old`数组传递索引1来返回`g3`的值。
2. 为了计算`g4`，使用`sop2`而不是`sop1`。

以下代码负责更新第二个隐藏神经元的权重。

```python
# Second Hidden Neuron
g3 = sop_w_deriv(w6_5_old[1])
g4 = sigmoid_sop_deriv(sop2)
g5 = sop_w_deriv(x)

grad_hidden2_input = g5 * g4 * g3 * g2 * g1
w2_3 = update_w(w2_3, grad_hidden2_input, learning_rate)
```

对于处理第三个隐藏神经元，更改如下：

1. `g3`通过使用`w6_5_old`数组的索引2计算。
2. `g4`使用`sop3`计算。

```python
# Third Hidden Neuron
g3 = sop_w_deriv(w6_5_old[2])
g4 = sigmoid_sop_deriv(sop3)
g5 = sop_w_deriv(x)
grad_hidden3_input = g5 * g4 * g3 * g2 * g1
w3_3 = update_w(w3_3, grad_hidden3_input, learning_rate)
```

对于第四个隐藏神经元，更改如下：

1. `g3`通过使用`w6_5_old`数组的索引3计算。
2. `g4`使用`sop4`计算。

```python
# Fourth Hidden Neuron
g3 = sop_w_deriv(w6_5_old[3])
g4 = sigmoid_sop_deriv(sop4)
g5 = sop_w_deriv(x)
grad_hidden4_input = g5 * g4 * g3 * g2 * g1
w4_3 = update_w(w4_3, grad_hidden4_input, learning_rate)
```

对于第五个隐藏神经元，更改如下：

1. `g3`通过使用`w6_5_old`数组的索引4计算。
2. `g4`使用`sop5`计算。

```python
# Fifth Hidden Neuron
g3 = sop_w_deriv(w6_5_old[4])
g4 = sigmoid_sop_deriv(sop5)
g5 = sop_w_deriv(x)
grad_hidden5_input = g5 * g4 * g3 * g2 * g1
w5_3 = update_w(w5_3, grad_hidden5_input, learning_rate)
```

此时，所有网络权重的梯度都已计算完毕，并且权重也已更新。只需记住在代码末尾将`w6_5_old`变量设置为新的`w6_5`。

```python
w6_5_old = w6_5
print(predicted)
```

根据接下来的两行，准备输入及其输出是这段代码中完成的第一件事。因为输入层有3个输入，所以创建一个包含3个值的NumPy数组。目标被指定为单个值。

```python
x = numpy.array([0.1, 0.4, 4.1])
target = numpy.array([0.2])
```

接下来是根据接下来的6行准备网络权重。每个隐藏神经元的权重存储在单独的变量中。第一个隐藏神经元的权重存储在`w1_3`变量中，第二个隐藏神经元的权重存储在`w2_3`变量中，依此类推。

变量`w6_5`保存连接5个隐藏神经元和输出神经元的5个权重。

```python
w1_3 = numpy.random.rand(3)
w2_3 = numpy.random.rand(3)
w3_3 = numpy.random.rand(3)
w4_3 = numpy.random.rand(3)
w5_3 = numpy.random.rand(3)

w6_5 = numpy.random.rand(5)
```

变量`w6_5_old`保存`w6_5`变量中的权重，作为在计算SOP6对`Activ1`-`Activ5`的导数时使用的备份。

```python
w6_5_old = w6_5
```

准备好输入、输出和权重后，接下来是开始前向传播。

## 更多迭代

在实现了图6.1中的网络架构后，使用一个`for`循环来训练网络一定次数的迭代。这在下一段代码中实现。

## 114 Python™ 深度学习与神经网络导论

```python
import numpy

def sigmoid(sop):
    return 1.0/(1+numpy.exp(-1*sop))

def error(predicted, target):
    return numpy.power(predicted-target, 2)

def error_predicted_deriv(predicted, target):
    return 2*(predicted-target)

def sigmoid_sop_deriv(sop):
    return sigmoid(sop)*(1.0-sigmoid(sop))

def sop_w_deriv(x):
    return x

def update_w(w, grad, learning_rate):
    return w - learning_rate*grad

x = numpy.array([0.1, 0.4, 4.1])
target = numpy.array([0.2])

learning_rate = 0.001

w1_3 = numpy.random.rand(3)
w2_3 = numpy.random.rand(3)
w3_3 = numpy.random.rand(3)
w4_3 = numpy.random.rand(3)
w5_3 = numpy.random.rand(3)
w6_5 = numpy.random.rand(5)
w6_5_old = w6_5
print("Initial W : ", w1_3, w2_3, w3_3, w4_3, w5_3, w6_5)

for k in range(80000):
    # Forward Pass
    # Hidden Layer Calculations
    sop1 = numpy.sum(w1_3*x)
    sop2 = numpy.sum(w2_3*x)
    sop3 = numpy.sum(w3_3*x)
    sop4 = numpy.sum(w4_3*x)
    sop5 = numpy.sum(w5_3*x)

    sig1 = sigmoid(sop1)
    sig2 = sigmoid(sop2)
    sig3 = sigmoid(sop3)
    sig4 = sigmoid(sop4)
    sig5 = sigmoid(sop5)

    # Output Layer Calculations
    sop_output = numpy.sum(w6_5*numpy.array([sig1, sig2, sig3, sig4, sig5]))

    predicted = sigmoid(sop_output)
    err = error(predicted, target)

    # Backward Pass
    g1 = error_predicted_deriv(predicted, target)

    ### Working with weights between hidden and output layer
    g2 = sigmoid_sop_deriv(sop_output)

    g3 = numpy.zeros(w6_5.shape[0])
    g3[0] = sop_w_deriv(sig1)
    g3[1] = sop_w_deriv(sig2)
    g3[2] = sop_w_deriv(sig3)
    g3[3] = sop_w_deriv(sig4)
    g3[4] = sop_w_deriv(sig5)

    grad_hidden_output = g3*g2*g1

    w6_5 = update_w(w6_5, grad_hidden_output, learning_rate)

    ### Working with weights between input and hidden layer
    # First Hidden Neuron
    g3 = sop_w_deriv(w6_5_old[0])
    g4 = sigmoid_sop_deriv(sop1)
    g5 = sop_w_deriv(x)
    grad_hidden1_input = g5*g4*g3*g2*g1
    w1_3 = update_w(w1_3, grad_hidden1_input, learning_rate)

    # Second Hidden Neuron
    g3 = sop_w_deriv(w6_5_old[1])
    g4 = sigmoid_sop_deriv(sop2)
    g5 = sop_w_deriv(x)
    grad_hidden2_input = g5*g4*g3*g2*g1
    w2_3 = update_w(w2_3, grad_hidden2_input, learning_rate)

    # Third Hidden Neuron
    g3 = sop_w_deriv(w6_5_old[2])
    g4 = sigmoid_sop_deriv(sop3)
    g5 = sop_w_deriv(x)
    grad_hidden3_input = g5*g4*g3*g2*g1
    w3_3 = update_w(w3_3, grad_hidden3_input, learning_rate)

    # Fourth Hidden Neuron
    g3 = sop_w_deriv(w6_5_old[3])
    g4 = sigmoid_sop_deriv(sop4)
    g5 = sop_w_deriv(x)
    grad_hidden4_input = g5*g4*g3*g2*g1
    w4_3 = update_w(w4_3, grad_hidden4_input, learning_rate)

    # Fifth Hidden Neuron
    g3 = sop_w_deriv(w6_5_old[4])
    g4 = sigmoid_sop_deriv(sop5)
    g5 = sop_w_deriv(x)
    grad_hidden5_input = g5*g4*g3*g2*g1
    w5_3 = update_w(w5_3, grad_hidden5_input, learning_rate)

    w6_5_old = w6_5
    print(predicted)
```

![img/7cb7430374f31195cd5213ade532fcf7_122_0.png](img/7cb7430374f31195cd5213ade532fcf7_122_0.png)

**图 6.3** 图 6.1 中网络的预测值与迭代次数关系图。

图 6.3 展示了预测输出与每次迭代之间的关系图，证明了该人工神经网络能够做出正确的预测。误差与迭代次数之间的关系则在图 6.4 中给出。此时，该人工神经网络仅能在单隐层中使用特定数量的神经元。为了寻求实现的通用化，下一节将继续编辑前述代码，使其能在单隐层中使用任意数量的神经元。

![img/7cb7430374f31195cd5213ade532fcf7_123_0.png](img/7cb7430374f31195cd5213ade532fcf7_123_0.png)

**图 6.4** 图 6.1 中网络的误差与迭代次数关系图。

## 单隐层中的任意数量隐藏神经元

根据前面的实现，有一些代码行是重复的。为了避免重复这些代码行，代码被优化为使用`for`循环。新的代码在下一个代码清单中给出。此代码的修改摘要如下：

1. 在名为`network_architecture`的变量中定义网络架构。
2. 使用`for`循环初始化网络权重，该循环无论网络架构如何都能工作。
3. 借助`numpy.matmul()`函数，使用单行代码完成前向传播计算。
4. 在反向传播中，无论隐藏神经元的数量如何，都能更新所有隐藏神经元的权重。

本节将讨论上述更改。

## 118 Python™ 深度学习与神经网络导论
