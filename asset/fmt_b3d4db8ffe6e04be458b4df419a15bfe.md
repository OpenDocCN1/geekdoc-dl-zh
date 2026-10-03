
### Adagrad优化器

```python
class Optimizer_Adagrad:

    # 初始化优化器 - 设置参数
    def __init__(self, learning_rate=1., decay=0., epsilon=1e-7):
        self.learning_rate = learning_rate
        self.current_learning_rate = learning_rate
        self.decay = decay
        self.iterations = 0
        self.epsilon = epsilon

    # 在任何参数更新前调用一次
    def pre_update_params(self):
        if self.decay:
            self.current_learning_rate = self.learning_rate * \
                (1. / (1. + self.decay * self.iterations))

    # 更新参数
    def update_params(self, layer):

        # 如果层不包含缓存数组，则创建并填充为零
        if not hasattr(layer, 'weight_cache'):
            layer.weight_cache = np.zeros_like(layer.weights)
            layer.bias_cache = np.zeros_like(layer.biases)

        # 使用当前梯度的平方更新缓存
        layer.weight_cache += layer.dweights**2
        layer.bias_cache += layer.dbiases**2

        # 原始SGD参数更新 + 使用平方根缓存进行归一化
        layer.weights += -self.current_learning_rate * \
                         layer.dweights / \
                         (np.sqrt(layer.weight_cache) + self.epsilon)
        layer.biases += -self.current_learning_rate * \
                        layer.dbiases / \
                        (np.sqrt(layer.bias_cache) + self.epsilon)

    # 在任何参数更新后调用一次
    def post_update_params(self):
        self.iterations += 1
```

现在测试这个优化器，将衰减率设置为`1e-4`和`1e-5`，效果比我们之前使用的`1e-3`更好。这个优化器在我们的数据集上，使用较小的衰减率效果更好：

```python
### 创建数据集
X, y = spiral_data(samples=100, classes=3)

### 创建具有2个输入特征和64个输出值的Dense层
dense1 = Layer_Dense(2, 64)

### 创建ReLU激活函数（与Dense层配合使用）：
activation1 = Activation_ReLU()

### 创建第二个Dense层，具有64个输入特征（因为我们在这里接收前一层输出）和3个输出值（输出值）
dense2 = Layer_Dense(64, 3)

### 创建Softmax分类器的组合损失和激活函数
loss_activation = Activation_Softmax_Loss_CategoricalCrossentropy()

### 创建优化器
#optimizer = Optimizer_SGD(decay=8e-8, momentum=0.9)
optimizer = Optimizer_Adagrad(decay=1e-4)

### 训练循环
for epoch in range(10001):

    # 对训练数据执行前向传播
    dense1.forward(X)

    # 通过激活函数执行前向传播
    # 接收第一个Dense层的输出
    activation1.forward(dense1.output)

    # 通过第二个Dense层执行前向传播
    # 接收第一层激活函数的输出作为输入
    dense2.forward(activation1.output)

    # 通过激活/损失函数执行前向传播
    # 接收第二个Dense层的输出并返回损失
    loss = loss_activation.forward(dense2.output, y)

    # 从激活2的输出和目标值计算准确率
    # 沿第一个轴计算值
    predictions = np.argmax(loss_activation.output, axis=1)
    if len(y.shape) == 2:
        y = np.argmax(y, axis=1)
    accuracy = np.mean(predictions==y)

    if not epoch % 100:
        print(f'epoch: {epoch}, ' +
              f'acc: {accuracy:.3f}, ' +
              f'loss: {loss:.3f}, ' +
              f'lr: {optimizer.current_learning_rate}')

    # 反向传播
    loss_activation.backward(loss_activation.output, y)
    dense2.backward(loss_activation.dinputs)
    activation1.backward(dense2.dinputs)
    dense1.backward(activation1.dinputs)

    # 更新权重和偏置
    optimizer.pre_update_params()
    optimizer.update_params(dense1)
    optimizer.update_params(dense2)
    optimizer.post_update_params()
```

```
>>>
epoch: 0, acc: 0.360, loss: 1.099, lr: 1.0
epoch: 100, acc: 0.457, loss: 1.012, lr: 0.9901970492127933
epoch: 200, acc: 0.527, loss: 0.936, lr: 0.9804882831650161
epoch: 300, acc: 0.600, loss: 0.874, lr: 0.9709680551509855
...
epoch: 1200, acc: 0.700, loss: 0.640, lr: 0.892936869363336
...
epoch: 1700, acc: 0.750, loss: 0.579, lr: 0.8547739123001966
...
epoch: 4700, acc: 0.800, loss: 0.464, lr: 0.6803183890060548
...
epoch: 5100, acc: 0.810, loss: 0.454, lr: 0.6622955162593549
...
epoch: 6700, acc: 0.820, loss: 0.426, lr: 0.5988382537876519
...
epoch: 7500, acc: 0.830, loss: 0.412, lr: 0.5714612263557918
...
epoch: 9900, acc: 0.847, loss: 0.381, lr: 0.5025378159706518
epoch: 10000, acc: 0.847, loss: 0.379, lr: 0.5000250012500626
```

![](img/885d87e9cbb51164026920c589da7cf5_294_0.png)

**图 10.20：** 使用AdaGrad优化器进行模型训练。

癫痫警告（快速闪烁的颜色）

![](img/885d87e9cbb51164026920c589da7cf5_294_1.png)

**动画 10.20：** [https://nnfs.io/bop](https://nnfs.io/bop)

AdaGrad在这里效果相当不错，但不如带动量的SGD好，我们可以看到损失在整个训练过程中持续下降。有趣的是，AdaGrad最初需要更多的训练轮次才能达到与带动量的随机梯度下降相似的结果。

## RMSProp

继续介绍随机梯度下降的变体，我们来看**RMSProp**，即**均方根传播**的缩写。与AdaGrad类似，RMSProp为每个参数计算自适应学习率；只是计算方式与AdaGrad不同。

AdaGrad计算缓存的方式是：

```python
cache += gradient ** 2
```

RMSProp计算缓存的方式是：

```python
cache = rho * cache + (1 - rho) * gradient ** 2
```

请注意，这与SGD优化器中的动量以及AdaGrad中的缓存都有相似之处。RMSProp添加了类似动量的机制，但也增加了每个参数的自适应学习率，因此学习率的变化更加平滑。这有助于保留变化的全局方向，并减缓方向的变化。它不是像Adagrad那样持续将梯度的平方添加到缓存中，而是使用缓存的移动平均。每次更新缓存时，都会保留一部分旧缓存，并用一小部分新的、平方后的梯度进行更新。通过这种方式，缓存内容随时间“移动”，学习不会停滞。对于这个优化器，每个参数的学习率可以上升或下降，具体取决于最近的更新和当前的梯度。RMSProp应用缓存的方式与AdaGrad相同。

这里新的超参数是`rho`。`Rho`是缓存记忆衰减率。因为这个优化器在默认值下，携带了如此多的梯度动量和自适应学习率更新，即使很小的梯度更新也足以使其继续运行；因此，默认学习率`1`太大了，会导致模型立即不稳定。一个能再次稳定并提供足够快更新的学习率大约是`0.001`（这也是知名机器学习框架中此优化器的默认值）。从现在开始，我们也将使用这个作为默认值。以下是RMSProp优化器类的完整代码：

```python
### RMSprop优化器
class Optimizer_RMSprop:

    # 初始化优化器 - 设置参数
    def __init__(self, learning_rate=0.001, decay=0., epsilon=1e-7,
                 rho=0.9):
        self.learning_rate = learning_rate
        self.current_learning_rate = learning_rate
        self.decay = decay
        self.iterations = 0
        self.epsilon = epsilon
        self.rho = rho

    # 在任何参数更新前调用一次
    def pre_update_params(self):
        if self.decay:
            self.current_learning_rate = self.learning_rate * \
                (1. / (1. + self.decay * self.iterations))

    # 更新参数
    def update_params(self, layer):

        # 如果层不包含缓存数组，则创建并填充为零
        if not hasattr(layer, 'weight_cache'):
            layer.weight_cache = np.zeros_like(layer.weights)
            layer.bias_cache = np.zeros_like(layer.biases)

        # 使用当前梯度的平方更新缓存
        layer.weight_cache = self.rho * layer.weight_cache + \
            (1 - self.rho) * layer.dweights**2
        layer.bias_cache = self.rho * layer.bias_cache + \
            (1 - self.rho) * layer.dbiases**2

        # 原始SGD参数更新 + 使用平方根缓存进行归一化
        layer.weights += -self.current_learning_rate * \
                         layer.dweights / \
                         (np.sqrt(layer.weight_cache) + self.epsilon)
        layer.biases += -self.current_learning_rate * \
                        layer.dbiases / \
                        (np.sqrt(layer.bias_cache) + self.epsilon)

    # 在任何参数更新后调用一次
    def post_update_params(self):
        self.iterations += 1
```

在我们的主要神经网络测试代码中更改优化器：

```python
optimizer = Optimizer_RMSprop(decay=1e-4)
```

运行此代码得到：

```
>>>
epoch: 0, acc: 0.360, loss: 1.099, lr: 0.001
epoch: 100, acc: 0.417, loss: 1.077, lr: 0.0009901970492127933
epoch: 200, acc: 0.457, loss: 1.072, lr: 0.0009804882831650162
epoch: 300, acc: 0.480, loss: 1.062, lr: 0.0009709680551509856
...
epoch: 1000, acc: 0.597, loss: 0.961, lr: 0.0009091735612328393
...
epoch: 4800, acc: 0.703, loss: 0.767, lr: 0.0006757213325224677
...
epoch: 5800, acc: 0.713, loss: 0.744, lr: 0.0006329514526235838
...
epoch: 7100, acc: 0.720, loss: 0.718, lr: 0.0005848295221942804
...
epoch: 10000, acc: 0.730, loss: 0.668, lr: 0.0005000250012500625
```

![](img/885d87e9cbb51164026920c589da7cf5_298_0.png)

![](img/885d87e9cbb51164026920c589da7cf5_298_1.png)
