
# 前向传播

```
def forward(self, inputs, y_true):
    # 输出层的激活函数
    self.activation.forward(inputs)
    # 设置输出
    self.output = self.activation.output
    # 计算并返回损失值
    return self.loss.calculate(self.output, y_true)
```

# 反向传播

```
def backward(self, dvalues, y_true):
    # 样本数量
    samples = len(dvalues)
    # 如果标签是独热编码的，将它们转换为离散值
    if len(y_true.shape) == 2:
        y_true = np.argmax(y_true, axis=1)
    # 复制以便安全修改
    self.dinputs = dvalues.copy()
    # 计算梯度
    self.dinputs[range(samples), y_true] -= 1
    # 归一化梯度
    self.dinputs = self.dinputs / samples
```

## 二元交叉熵损失

```
class Loss_BinaryCrossentropy(Loss):
    # 前向传播
    def forward(self, y_pred, y_true):
        # 裁剪数据以防止除以 0
        # 两侧裁剪以避免将均值拉向任何值
        y_pred_clipped = np.clip(y_pred, 1e-7, 1 - 1e-7)
        # 计算逐样本损失
        sample_losses = -(y_true * np.log(y_pred_clipped) +
                          (1 - y_true) * np.log(1 - y_pred_clipped))
        sample_losses = np.mean(sample_losses, axis=-1)
        # 返回损失
        return sample_losses

    # 反向传播
    def backward(self, dvalues, y_true):
        # 样本数量
        samples = len(dvalues)
        # 每个样本中的输出数量
        # 我们将使用第一个样本来计数
        outputs = len(dvalues[0])
        # 裁剪数据以防止除以 0
        # 两侧裁剪以避免将均值拉向任何值
        clipped_dvalues = np.clip(dvalues, 1e-7, 1 - 1e-7)
        # 计算梯度
        self.dinputs = -(y_true / clipped_dvalues -
                         (1 - y_true) / (1 - clipped_dvalues)) / outputs
        # 归一化梯度
        self.dinputs = self.dinputs / samples
```

## 均方误差损失

```
class Loss_MeanSquaredError(Loss):  # L2 损失
    # 前向传播
    def forward(self, y_pred, y_true):
        # 计算损失
        sample_losses = np.mean((y_true - y_pred)**2, axis=-1)
        # 返回损失
        return sample_losses

    # 反向传播
    def backward(self, dvalues, y_true):
        # 样本数量
        samples = len(dvalues)
        # 每个样本中的输出数量
        # 我们将使用第一个样本来计数
        outputs = len(dvalues[0])
        # 值上的梯度
        self.dinputs = -2 * (y_true - dvalues) / outputs
        # 归一化梯度
        self.dinputs = self.dinputs / samples
```

## 平均绝对误差损失

```
class Loss_MeanAbsoluteError(Loss):  # L1 损失
    def forward(self, y_pred, y_true):
        # 计算损失
        sample_losses = np.mean(np.abs(y_true - y_pred), axis=-1)
        # 返回损失
        return sample_losses
```

## 反向传播

```
def backward(self, dvalues, y_true):
    # 样本数量
    samples = len(dvalues)
    # 每个样本的输出数量
    # 我们将使用第一个样本来计数
    outputs = len(dvalues[0])
    # 计算梯度
    self.dinputs = np.sign(y_true - dvalues) / outputs
    # 归一化梯度
    self.dinputs = self.dinputs / samples
```

## 创建数据集

```
X, y = sine_data()
```

## 创建具有1个输入特征和64个输出值的全连接层

```
dense1 = Layer_Dense(1, 64)
```

## 创建ReLU激活函数（与全连接层配合使用）：

```
activation1 = Activation_ReLU()
```

## 创建第二个全连接层，具有64个输入特征（因为这里我们使用上一层的输出）和64个输出值

```
dense2 = Layer_Dense(64, 64)
```

## 创建ReLU激活函数（与全连接层配合使用）：

```
activation2 = Activation_ReLU()
```

## 创建第三个全连接层，具有64个输入特征（因为这里我们使用上一层的输出）和1个输出值

```
dense3 = Layer_Dense(64, 1)
```

## 创建线性激活函数：

```
activation3 = Activation_Linear()
```

## 创建损失函数

```
loss_function = Loss_MeanSquaredError()
```

## 创建优化器

```
optimizer = Optimizer_Adam(learning_rate=0.005, decay=1e-3)
```

## 用于计算准确率的精度值

对于回归问题，没有真正的准确率因子，但我们可以通过模拟/近似来计算。我们将通过检查有多少值与其真实值的差值小于给定精度来计算。我们将此精度计算为所有真实值标准差的一个分数。

```
accuracy_precision = np.std(y) / 250
```

## 循环训练

```
for epoch in range(10001):
    # 对训练数据执行前向传播
    dense1.forward(X)
    # 通过激活函数执行前向传播
    # 这里接收第一个全连接层的输出
    activation1.forward(dense1.output)
    # 通过第二个全连接层执行前向传播
    # 接收第一层激活函数的输出作为输入
    dense2.forward(activation1.output)
    # 通过激活函数执行前向传播
    # 这里接收第二个全连接层的输出
    activation2.forward(dense2.output)
    # 通过第三个全连接层执行前向传播
    # 接收第二层激活函数的输出作为输入
    dense3.forward(activation2.output)
    # 通过激活函数执行前向传播
    # 这里接收第三个全连接层的输出
    activation3.forward(dense3.output)
    # 计算数据损失
    data_loss = loss_function.calculate(activation3.output, y)
    # 计算正则化惩罚
    regularization_loss = \
        loss_function.regularization_loss(dense1) + \
        loss_function.regularization_loss(dense2) + \
        loss_function.regularization_loss(dense3)
    # 计算总损失
    loss = data_loss + regularization_loss
    # 根据激活函数2的输出和目标值计算准确率
    # 为了计算它，我们取预测值和真实值之间的绝对差值，
    # 并比较差值是否小于给定的精度值
    predictions = activation3.output
    accuracy = np.mean(np.absolute(predictions - y) <
                       accuracy_precision)
    if not epoch % 100:
        print(f'epoch: {epoch}, ' +
              f'acc: {accuracy:.3f}, ' +
              f'loss: {loss:.3f} (' +
              f'data_loss: {data_loss:.3f}, ' +
              f'reg_loss: {regularization_loss:.3f}), ' +
              f'lr: {optimizer.current_learning_rate}')
    # 反向传播
    loss_function.backward(activation3.output, y)
    activation3.backward(loss_function.dinputs)
    dense3.backward(activation3.dinputs)
    activation2.backward(dense3.dinputs)
    dense2.backward(activation2.dinputs)
    activation1.backward(dense2.dinputs)
    dense1.backward(activation1.dinputs)
    # 更新权重和偏置
    optimizer.pre_update_params()
    optimizer.update_params(dense1)
    optimizer.update_params(dense2)
    optimizer.update_params(dense3)
    optimizer.post_update_params()
```

```
import matplotlib.pyplot as plt

X_test, y_test = sine_data()
dense1.forward(X_test)
activation1.forward(dense1.output)
dense2.forward(activation1.output)
activation2.forward(dense2.output)
dense3.forward(activation2.output)
activation3.forward(dense3.output)
plt.plot(X_test, y_test)
plt.plot(X_test, activation3.output)
plt.show()
```

![](img/885d87e9cbb51164026920c589da7cf5_471_0.png)

**补充材料：** [https://nnfs.io/ch17](https://nnfs.io/ch17)

本章代码、更多资源和勘误表

# 第18章

## 模型对象

我们构建了一个可以执行前向传播、反向传播和辅助任务（如测量准确率）的模型。我们通过编写相当多的代码并在一些规模不小的代码块中进行修改来构建了所有这些。将我们的模型本身作为一个对象开始变得更有意义，特别是因为我们希望能够保存和加载这个对象以用于未来的预测任务。我们还将使用这个对象来减少一些更常见的代码行，使我们更容易使用当前的代码库并构建新的模型。为了进行这种模型对象转换，我们将使用我们之前处理的最后一个模型，即带有正弦数据的回归模型：

```python
from nnfs.datasets import sine_data
X, y = sine_data()
```

一旦我们有了数据，模型类的第一步就是添加我们想要的各种层。因此，我们可以通过以下方式开始我们的模型类：

```python
### 模型类
class Model:

    def __init__(self):
        # 创建网络对象列表
        self.layers = []

    # 向模型添加对象
    def add(self, layer):
        self.layers.append(layer)
```

这允许我们使用模型对象的`add`方法来添加层。仅此一点就能大大提高代码的可读性。让我们添加一些层：

```python
### 实例化模型
model = Model()

### 添加层
model.add(Layer_Dense(1, 64))
model.add(Activation_ReLU())
model.add(Layer_Dense(64, 64))
model.add(Activation_ReLU())
model.add(Layer_Dense(64, 1))
model.add(Activation_Linear())
```

我们现在也可以查询这个模型：

```python
print(model.layers)
```

```
>>>
[<__main__.Layer_Dense object at 0x0000015E9D504BC8>,
<__main__.Activation_ReLU object at 0x0000015E9D504C48>,
<__main__.Layer_Dense object at 0x0000015E9D504C88>,
<__main__.Activation_ReLU object at 0x0000015E9D504CC8>,
<__main__.Layer_Dense object at 0x0000015E9D504D08>,
<__main__.Activation_Linear object at 0x0000015E9D504D88>]
```

除了添加层，我们还想为模型设置损失函数和优化器。为此，我们将创建一个名为`set`的方法：

```python
### 设置损失和优化器
def set(self, *, loss, optimizer):
    self.loss = loss
    self.optimizer = optimizer
```

在参数定义中使用星号表示后续参数（本例中为`loss`和`optimizer`）是关键字参数。由于它们没有分配默认值，因此它们是必需的关键字参数，这意味着它们必须通过名称和值传递，使代码更具可读性。

现在我们可以将此方法的调用添加到我们新创建的模型对象中，并传递损失和优化器对象：

```python
### 创建数据集
X, y = sine_data()

### 实例化模型
model = Model()

### 添加层
model.add(Layer_Dense(1, 64))
model.add(Activation_ReLU())
model.add(Layer_Dense(64, 64))
model.add(Activation_ReLU())
model.add(Layer_Dense(64, 1))
model.add(Activation_Linear())

### 设置损失和优化器对象
model.set(
    loss=Loss_MeanSquaredError(),
    optimizer=Optimizer_Adam(learning_rate=0.005, decay=1e-3),
)
```

在我们设置了模型的层、损失函数和优化器之后，下一步是训练，因此我们将添加一个训练方法。目前，我们将它作为一个占位符，并很快填充它：

```python
### 训练模型
def train(self, X, y, *, epochs=1, print_every=1):

    # 主训练循环
    for epoch in range(1, epochs+1):

        # 临时
        pass
```
