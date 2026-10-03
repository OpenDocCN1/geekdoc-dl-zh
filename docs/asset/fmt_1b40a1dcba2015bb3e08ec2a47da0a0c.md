
$$\frac{\text{dError}}{\text{d}W_{11}} = \frac{\text{dError}}{\text{dPredicted}} \cdot \frac{\text{dPredicted}}{\text{dSOP}_9} \cdot \frac{\text{dSOP}_9}{\text{dActiv}_7} \cdot \frac{\text{dActiv}_7}{\text{dSOP}_7} \cdot \frac{\text{dSOP}_7}{\text{dActiv}_1} \cdot \frac{\text{dActiv}_1}{\text{dSOP}_1} \cdot \frac{\text{dSOP}_1}{\text{d}W_{11}}$$

$$\frac{\text{dError}}{\text{d}W_{11}} = \frac{\text{dError}}{\text{dPredicted}} \cdot \frac{\text{dPredicted}}{\text{dSOP}_9} \cdot \frac{\text{dSOP}_9}{\text{dActiv}_8} \cdot \frac{\text{dActiv}_8}{\text{dSOP}_8} \cdot \frac{\text{dSOP}_8}{\text{dActiv}_1} \cdot \frac{\text{dActiv}_1}{\text{dSOP}_1} \cdot \frac{\text{dSOP}_1}{\text{d}W_{11}}$$

前面提到的每条链都会产生一个梯度。因为有3条链，所以有3个梯度来更新同一个权重。这个单一的权重如何用3个梯度来更新呢？

简单来说，权重可以先用第一个梯度更新，得到一个更新后的权重值。这个更新后的权重再次被下一个梯度更新。这个过程一直持续到所有梯度都用于更新权重。让我们看一个例子。

假设`W11`的值为`0.9`，它的3个梯度分别为`-0.1`、`0.2`和`0.3`。如果学习率是`0.1`，那么计算将根据下一个公式进行。

$$W_{11new} = W_{11} - gradient * learning\_rate$$

以下是计算过程：

1. 使用第一个梯度（`-0.1`）更新`W11`的当前值（`0.9`）。结果是`0.9-(-0.1)(0.1) = 0.91`。因此，`W11`的新值将是`0.91`。

2. 使用第二个梯度（`0.2`）更新最新的权重`0.91`。结果是`0.91-(0.2)(0.1) = 0.89`。因此，`W11`的新值是`0.89`。

3. 使用第三个梯度（`0.3`）更新最新的权重`0.89`。结果是`0.89-(0.3)(0.1) = 0.86`。因此，`W11`的新值是`0.86`。

在使用所有梯度更新`W11`之后，其最终值为`0.86`。这是在存在多个梯度时更新权重的一种方式。

另一种方式是将所有梯度求和，然后一次性更新权重。3个梯度的和为`-0.1+0.2+0.3 = 0.4`。使用`0.4`这个值，更新后的权重为`0.9-(0.4)(0.1) = 0.86`。两种方式得到的结果是相同的。因此，两种方式都可以使用。

根据前面的讨论，有3个梯度用于更新连接第一个输入神经元与第一层中第一个神经元的权重`W11`。

同样，还有其他3个梯度用于更新连接该隐藏神经元到第二个输入的权重`W_{21}`。这3个梯度是根据下面方程中给出的3条导数链计算得出的。这3条链中的所有导数都是相同的，除了中间3个导数。

与权重`W_{11}`的导数链相比，除了最后一个导数外，所有导数都是相同的。

\[

\frac{dError}{dW_{21}} = \frac{dError}{dPredicted} \frac{dPredicted}{dSOP_{9}} \frac{\mathbf{dSOP_{9}}}{\mathbf{dActiv_{6}}} \frac{\mathbf{dActiv_{6}}}{\mathbf{dSOP_{6}}} \frac{\mathbf{dSOP_{6}}}{\mathbf{dActiv_{1}}} \frac{dActiv_{1}}{dSOP_{1}} \frac{dSOP_{1}}{dW_{21}}

\]

\[

\frac{dError}{dW_{21}} = \frac{dError}{dPredicted} \frac{dPredicted}{dSOP_{9}} \frac{\mathbf{dSOP_{9}}}{\mathbf{dActiv_{7}}} \frac{\mathbf{dActiv_{7}}}{\mathbf{dSOP_{7}}} \frac{\mathbf{dSOP_{7}}}{\mathbf{dActiv_{1}}} \frac{dActiv_{1}}{dSOP_{1}} \frac{dSOP_{1}}{dW_{21}}

\]

\[

\frac{dError}{dW_{21}} = \frac{dError}{dPredicted} \frac{dPredicted}{dSOP_{9}} \frac{\mathbf{dSOP_{9}}}{\mathbf{dActiv_{8}}} \frac{\mathbf{dActiv_{8}}}{\mathbf{dSOP_{8}}} \frac{\mathbf{dSOP_{8}}}{\mathbf{dActiv_{1}}} \frac{dActiv_{1}}{dSOP_{1}} \frac{dSOP_{1}}{dW_{21}}

\]

与计算用于权重`W_{11}`和`W_{21}`的导数链类似，权重`W_{31}`也有3条导数链，如下一个方程所示。通常，只有中间的3个导数在一条链与另一条链之间发生变化。请注意，除了最后一个导数外，这些导数链与`W_{11}`和`W_{21}`的导数链相同。

\[

\frac{dError}{dW_{31}} = \frac{dError}{dPredicted} \frac{dPredicted}{dSOP_{9}} \frac{\mathbf{dSOP_{9}}}{\mathbf{dActiv_{6}}} \frac{\mathbf{dActiv_{6}}}{\mathbf{dSOP_{6}}} \frac{\mathbf{dSOP_{6}}}{\mathbf{dActiv_{1}}} \frac{dActiv_{1}}{dSOP_{1}} \frac{dSOP_{1}}{dW_{31}}

\]

\[

\frac{dError}{dW_{31}} = \frac{dError}{dPredicted} \frac{dPredicted}{dSOP_{9}} \frac{\mathbf{dSOP_{9}}}{\mathbf{dActiv_{7}}} \frac{\mathbf{dActiv_{7}}}{\mathbf{dSOP_{7}}} \frac{\mathbf{dSOP_{7}}}{\mathbf{dActiv_{1}}} \frac{dActiv_{1}}{dSOP_{1}} \frac{dSOP_{1}}{dW_{31}}

\]

\[

\frac{dError}{dW_{31}} = \frac{dError}{dPredicted} \frac{dPredicted}{dSOP_{9}} \frac{\mathbf{dSOP_{9}}}{\mathbf{dActiv_{8}}} \frac{\mathbf{dActiv_{8}}}{\mathbf{dSOP_{8}}} \frac{\mathbf{dSOP_{8}}}{\mathbf{dActiv_{1}}} \frac{dActiv_{1}}{dSOP_{1}} \frac{dSOP_{1}}{dW_{31}}

\]

在理解了如何计算连接输入神经元到第一个隐藏神经元的所有3个权重的导数链和梯度之后，接下来就是扩展反向传播代码，以计算输入层和第一个隐藏层之间所有权重的梯度。

对于每个权重，导数链的数量等于第二个隐藏层中的神经元数量。因为该层有3个神经元，所以链的总数是3，其中每条链返回一个梯度。通常，给定层中每个权重的导数链（即梯度）总数等于该层之后所有层的神经元数量的乘积。

根据图7.1中的网络架构，更新第一个隐藏层中权重所需的导数链数量等于其后所有层的神经元数量的乘积。该层之后有2层：

1. 一个包含3个神经元的第二隐藏层。
2. 一个包含1个神经元的输出层。

上述2层的神经元数量的乘积是`3*1 = 3`。因此，用于更新第一个隐藏层权重的导数链数量为3。

如果输出层有4个神经元，那么导数链的总数将是`3*4 = 12`。换句话说，需要计算12个梯度来更新连接到第一个隐藏层中单个神经元的权重。

回到Python实现，第二隐藏层有3个神经元。这3个神经元连接到第一隐藏层的所有5个神经元。为了更新第一隐藏层的所有权重，可以使用如下代码所示的两个循环。一个循环遍历第二隐藏层中的3个神经元，另一个循环遍历第一隐藏层中的5个神经元。在这些循环内，根据导数链计算梯度并更新权重。

```python
layer_idx = layer_idx - 1  # =1-1=0
for neuron_idx1 in numpy.arange(g3.shape[0]):
    g5 = sop_w_deriv(w_old[layer_idx + 1][neuron_idx1])
    for neuron_idx in numpy.arange(g5.shape[0]):
        grad_hidden_input = g7 * g6[neuron_idx] * g5[neuron_idx] * g4[neuron_idx1] * g3[neuron_idx1] * g2 * g1
        w[layer_idx][neuron_idx1] = update_w(w[layer_idx][neuron_idx1], grad_hidden_input, learning_rate)
```

此时，整个网络的所有权重已成功更新，以下是构建图7.1中示例的完整代码。

```python
import numpy

def sigmoid(sop):
    return 1.0 / (1 + numpy.exp(-1 * sop))
def error(predicted, target):
    return numpy.power(predicted - target, 2)

def error_predicted_deriv(predicted, target):
    return 2 * (predicted - target)

def sigmoid_sop_deriv(sop):
    return sigmoid(sop) * (1.0 - sigmoid(sop))

def sop_w_deriv(x):
    return x

def update_w(w, grad, learning_rate):
    return w - learning_rate * grad

x = numpy.array([0.1, 0.4, 4.1])
target = numpy.array([0.2])

learning_rate = 0.001

# 输入数量，每个隐藏层的神经元数量，输出神经元数量
network_architecture = numpy.array([x.shape[0], 5, 3, 1])

# 初始化整个网络的权重
w = []
w_temp = []
for layer_counter in numpy.arange(network_architecture.shape[0] - 1):
    for neuron_counter in numpy.arange(network_architecture[layer_counter + 1]):
        w_temp.append(numpy.random.rand(network_architecture[layer_counter]))
    w.append(numpy.array(w_temp))
    w_temp = []
w = numpy.array(w)
w[-1] = w[-1][0]
w_old = w

layer_idx = 0
### 前向传播
# 第一隐藏层计算
sop_hidden1 = numpy.matmul(w[layer_idx], x)

sig_hidden1 = sigmoid(sop_hidden1)

# 第二隐藏层计算
layer_idx = layer_idx + 1  # =0+1=1
sop_hidden2 = numpy.matmul(w[layer_idx], sig_hidden1)

sig_hidden2 = sigmoid(sop_hidden2)

# 输出层计算
layer_idx = layer_idx + 1  # =1+1=2
sop_output = numpy.sum(w[layer_idx] * sig_hidden2)

predicted = sigmoid(sop_output)
err = error(predicted, target)

### 反向传播
g1 = error_predicted_deriv(predicted, target)  # shape=(1 Value)

### 处理第二隐藏层和输出层之间的权重
g2 = sigmoid_sop_deriv(sop_output)  # shape=(1 Value)
g3 = sop_w_deriv(sig_hidden2)

grad_hidden_output = g3 * g2 * g1

w[layer_idx] = update_w(w[layer_idx], grad_hidden_output, learning_rate)

### 处理第一隐藏层和第二隐藏层之间的权重
g3 = sop_w_deriv(w_old[layer_idx])
g4 = sigmoid_sop_deriv(sop_hidden2)
g5 = sop_w_deriv(sig_hidden1)

layer_idx = layer_idx - 1  # =2-1=1
for neuron_idx in numpy.arange(g3.shape[0]):
    grad_hidden_input = g5 * g4[neuron_idx] * g3[neuron_idx] * g2 * g1
    w[layer_idx][neuron_idx] = update_w(w[layer_idx][neuron_idx],
                                        grad_hidden_input, learning_rate)

### 处理第一隐藏层和输入层之间的权重
g6 = sigmoid_sop_deriv(sop_hidden1)
g7 = sop_w_deriv(x)

layer_idx = layer_idx - 1  # =1-1=0
for neuron_idx1 in numpy.arange(g3.shape[0]):
    g5 = sop_w_deriv(w_old[layer_idx + 1][neuron_idx1])
    for neuron_idx in numpy.arange(g5.shape[0]):
        grad_hidden_input = g7 * g6[neuron_idx] * g5[neuron_idx] * \
        g4[neuron_idx1] * g3[neuron_idx1] * g2 * g1
        w[layer_idx][neuron_idx1] = update_w(w[layer_idx][neuron_idx1],
                                            grad_hidden_input, learning_rate)

w_old = w
print(predicted)
```

上述代码只适用于单次迭代。使用循环，可以像下面的代码一样对权重进行多次迭代更新。请记住，在每次迭代后更新`w_old`变量。

```python
import numpy

def sigmoid(sop):
    return 1.0 / (1 + numpy.exp(-1 * sop))

def error(predicted, target):
    return numpy.power(predicted - target, 2)

def error_predicted_deriv(predicted, target):
    return 2 * (predicted - target)

def sigmoid_sop_deriv(sop):
    return sigmoid(sop) * (1.0 - sigmoid(sop))

def sop_w_deriv(x):
    return x

def update_w(w, grad, learning_rate):
    return w - learning_rate * grad

x = numpy.array([0.1, 0.4, 4.1])
target = numpy.array([0.2])
learning_rate = 0.001

# 输入数量、每个隐藏层的神经元数量、输出层神经元数量
network_architecture = numpy.array([x.shape[0], 5, 3, 1])

# 初始化整个网络的权重
w = []
w_temp = []

for layer_counter in numpy.arange(network_architecture.shape[0] - 1):
    for neuron_counter in numpy.arange(network_architecture[layer_counter + 1]):
        w_temp.append(numpy.random.rand(network_architecture[layer_counter]))
    w.append(numpy.array(w_temp))
    w_temp = []
```
