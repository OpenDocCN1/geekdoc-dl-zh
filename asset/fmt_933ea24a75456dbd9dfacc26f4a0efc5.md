
# 二元逻辑回归与二元交叉熵损失

## 实现二元逻辑回归与二元交叉熵损失

以下是二元交叉熵的完整代码：

```python
### 二元交叉熵损失
class Loss_BinaryCrossentropy(Loss):

    # 前向传播
    def forward(self, y_pred, y_true):

        # 裁剪数据以防止除以零
        # 两侧裁剪以避免将均值拉向任何特定值
        y_pred_clipped = np.clip(y_pred, 1e-7, 1 - 1e-7)

        # 计算每个样本的损失
        sample_losses = -(y_true * np.log(y_pred_clipped) +
                          (1 - y_true) * np.log(1 - y_pred_clipped))
        sample_losses = np.mean(sample_losses, axis=-1)

        # 返回损失
        return sample_losses

    # 反向传播
    def backward(self, dvalues, y_true):

        # 样本数量
        samples = len(dvalues)
        # 每个样本的输出数量
        # 我们将使用第一个样本来计数
        outputs = len(dvalues[0])

        # 裁剪数据以防止除以零
        # 两侧裁剪以避免将均值拉向任何特定值
        clipped_dvalues = np.clip(dvalues, 1e-7, 1 - 1e-7)

        # 计算梯度
        self.dinputs = -(y_true / clipped_dvalues -
                         (1 - y_true) / (1 - clipped_dvalues)) / outputs
        # 归一化梯度
        self.dinputs = self.dinputs / samples
```

现在我们有了这个新的激活函数和损失计算方法，我们将对现有的softmax分类器进行编辑，以实现二元逻辑回归模型。

有了这些新类，我们的代码更改将体现在实际代码的执行中（而不是修改类本身）。第一个更改是让`spiral_data`对象输出2个类别，而不是3个，如下所示：

```python
### 创建数据集
X, y = spiral_data(samples=100, classes=2)
```

接下来，我们将重塑标签，因为它们不再是稀疏的。它们是二元的，0或1：

```python
### 将标签重塑为列表的列表
### 内部列表包含每个输出神经元的一个输出（0或1）
### 在本例中，输出神经元数量为1
y = y.reshape(-1, 1)
```

考虑一下这里的区别。最初，`spiral_data`函数的y输出看起来像这样：

```python
X, y = spiral_data(samples=100, classes=2)
print(y[:5])
```

```
>>>
[0 0 0 0 0]
```

然后我们在这里为二元逻辑回归重塑它：

```python
y = y.reshape(-1, 1)
print(y[:5])
```

```
>>>
[[0]
 [0]
 [0]
 [0]
 [0]]
```

我们为什么这样做？最初，使用softmax分类器时，`spiral_data`的值可以直接用作目标标签，因为它们以数字形式包含正确的类别标签——正确类别的索引，其中输出层的每个神经元代表一个单独的类别，例如`[0, 1, 1, 0, 1]`。然而，在这种情况下，我们试图表示一些二元输出，其中每个神经元独立地代表2个可能的类别。对于我们当前处理的示例，我们有一个输出神经元，因此我们神经网络的输出应该是一个张量（数组），包含一个值，其目标值为0或1，例如`[[0], [1], [1], [0], [1]]`。`.reshape(-1, 1)`意味着将数据重塑为2维，其中第二维包含一个元素，第一维包含结果将包含的元素数量（-1），遵循其他条件。在NumPy中，你只能在形状中使用一次-1，这允许该维度是可变的。得益于这种能力，我们不必每次都拥有相同数量的样本，NumPy可以为我们处理计算。在上面的例子中，它们都是0，因为`spiral_data`函数一次创建一个类别的数据集，从0开始。我们还需要以同样的方式重塑y测试数据。

让我们创建层并使用适当的激活函数：

```python
### 创建数据集
X, y = spiral_data(100, 2)

### 将标签重塑为列表的列表
### 内部列表包含每个输出神经元的一个输出（0或1）
### 在本例中，输出神经元数量为1
y = y.reshape(-1, 1)

### 创建具有2个输入特征和64个输出值的全连接层
dense1 = Layer_Dense(2, 64, weight_regularizer_l2=5e-4,
                    bias_regularizer_l2=5e-4)

### 创建ReLU激活函数（与全连接层一起使用）：
activation1 = Activation_ReLU()

### 创建第二个全连接层，具有64个输入特征（因为我们这里取前一层的输出）
### 和1个输出值
dense2 = Layer_Dense(64, 1)

### 创建Sigmoid激活函数：
activation2 = Activation_Sigmoid()
```

注意，我们仍然为隐藏层使用修正线性激活函数。即使我们实际上正在构建不同类型的分类器，隐藏层激活函数也不一定需要更改。你还应该注意到，因为现在这是一个二元分类器，`dense2`对象只有1个输出。它的输出恰好代表映射到一个神经元的2个类别（0或1）。我们现在可以选择损失函数和优化器。对于**Adam**优化器设置，我们将使用默认学习率和5e-7的衰减率：

```python
### 创建损失函数
loss_function = Loss_BinaryCrossentropy()

### 创建优化器
optimizer = Optimizer_Adam(decay=5e-7)
```

虽然我们需要不同的损失计算（因为我们为输出层使用了不同的激活函数），但我们仍然可以使用与softmax分类器相同的优化器。另一个小改变是我们如何衡量预测。对于概率分布，我们使用`argmax`并确定哪个索引与最大值相关联，该值成为分类结果。对于二元分类器，我们确定输出更接近0还是1。为此，我们将输出简化为：

```python
predictions = (activation2.output > 0.5) * 1
```

这导致对所有值输出是否大于0.5的语句进行*True/False*评估。*True*和*False*作为数字处理时，分别为1和0。例如，如果我们执行：`int(True)`，结果将是1，而`int(False)`将是0。如果我们想将*True/False*布尔值列表转换为数字，我们不能简单地将列表包装在`int()`中。但是，我们可以直接对布尔值数组执行数学运算并返回算术答案。例如，我们可以运行：

```python
import numpy as np
a = np.array([True, False, True])
print(a)
```

```
>>>
[ True False  True]
```

然后：

```python
b = a*1
print(b)
```

```
>>>
[1 0 1]
```

因此，为了评估预测准确性，我们可以在代码中执行以下操作：

```python
predictions = (activation2.output > 0.5) * 1
accuracy = np.mean(predictions==y_test)
```

`* 1`乘法将布尔*True/False*值数组分别转换为数值1/0。我们还需要为验证数据实现此准确性计算。

## 到目前为止的完整代码

```python
import numpy as np
import nnfs
from nnfs.datasets import spiral_data

nnfs.init()

### 全连接层
class Layer_Dense:

    # 层初始化
    def __init__(self, n_inputs, n_neurons,
                 weight_regularizer_l1=0, weight_regularizer_l2=0,
                 bias_regularizer_l1=0, bias_regularizer_l2=0):
        # 初始化权重和偏置
        self.weights = 0.01 * np.random.randn(n_inputs, n_neurons)
        self.biases = np.zeros((1, n_neurons))
        # 设置正则化强度
        self.weight_regularizer_l1 = weight_regularizer_l1
        self.weight_regularizer_l2 = weight_regularizer_l2
        self.bias_regularizer_l1 = bias_regularizer_l1
        self.bias_regularizer_l2 = bias_regularizer_l2

    # 前向传播
    def forward(self, inputs):
        # 记住输入值
        self.inputs = inputs
        # 根据输入、权重和偏置计算输出值
        self.output = np.dot(inputs, self.weights) + self.biases

    # 反向传播
    def backward(self, dvalues):
        # 参数上的梯度
        self.dweights = np.dot(self.inputs.T, dvalues)
        self.dbiases = np.sum(dvalues, axis=0, keepdims=True)
```

## 正则化的梯度

### 权重的L1正则化

```python
if self.weight_regularizer_l1 > 0:
    dL1 = np.ones_like(self.weights)
    dL1[self.weights < 0] = -1
    self.dweights += self.weight_regularizer_l1 * dL1
```

### 权重的L2正则化

```python
if self.weight_regularizer_l2 > 0:
    self.dweights += 2 * self.weight_regularizer_l2 * \
                     self.weights
```

### 偏置的L1正则化

```python
if self.bias_regularizer_l1 > 0:
    dL1 = np.ones_like(self.biases)
    dL1[self.biases < 0] = -1
    self.dbiases += self.bias_regularizer_l1 * dL1
```

### 偏置的L2正则化

```python
if self.bias_regularizer_l2 > 0:
    self.dbiases += 2 * self.bias_regularizer_l2 * \
                    self.biases
```

### 值的梯度

```python
self.dinputs = np.dot(dvalues, self.weights.T)
```

### Dropout层

```python
class Layer_Dropout:

    # 初始化
    def __init__(self, rate):
        # 存储丢弃率，我们将其反转，例如对于0.1的丢弃率
        # 我们需要0.9的成功率
        self.rate = 1 - rate

    # 前向传播
    def forward(self, inputs):
        # 保存输入值
        self.inputs = inputs
        # 生成并保存缩放后的掩码
        self.binary_mask = np.random.binomial(1, self.rate,
                                             size=inputs.shape) / self.rate
        # 将掩码应用于输出值
        self.output = inputs * self.binary_mask

    # 反向传播
    def backward(self, dvalues):
        # 值的梯度
        self.dinputs = dvalues * self.binary_mask
```

### ReLU激活函数

```python
class Activation_ReLU:

    # 前向传播
    def forward(self, inputs):
        # 记住输入值
        self.inputs = inputs
        # 根据输入值计算输出值
        self.output = np.maximum(0, inputs)

    # 反向传播
    def backward(self, dvalues):
        # 由于我们需要修改原始变量，
        # 让我们先复制一份值
        self.dinputs = dvalues.copy()
        # 将输入值为负数处的梯度置零
        self.dinputs[self.inputs <= 0] = 0
```

### Softmax激活函数

```python
class Activation_Softmax:

    # 前向传播
    def forward(self, inputs):
        # 记住输入值
        self.inputs = inputs
        # 获取未归一化的概率
        exp_values = np.exp(inputs - np.max(inputs, axis=1,
                                            keepdims=True))
        # 对每个样本进行归一化
        probabilities = exp_values / np.sum(exp_values, axis=1,
                                            keepdims=True)
        self.output = probabilities

    # 反向传播
    def backward(self, dvalues):
        # 创建未初始化的数组
        self.dinputs = np.empty_like(dvalues)
        # 枚举输出和梯度
        for index, (single_output, single_dvalues) in \
                enumerate(zip(self.output, dvalues)):
            # 展平输出数组
            single_output = single_output.reshape(-1, 1)
            # 计算输出的雅可比矩阵
            jacobian_matrix = np.diagflat(single_output) - \
                np.dot(single_output, single_output.T)
            # 计算样本级梯度
            # 并将其添加到样本梯度数组中
            self.dinputs[index] = np.dot(jacobian_matrix,
                            single_dvalues)
```

### Sigmoid激活函数

```python
class Activation_Sigmoid:

    # 前向传播
    def forward(self, inputs):
        # 保存输入并计算/保存sigmoid函数的输出
        self.inputs = inputs
        self.output = 1 / (1 + np.exp(-inputs))

    # 反向传播
    def backward(self, dvalues):
        # 导数 - 根据sigmoid函数的输出计算
        self.dinputs = dvalues * (1 - self.output) * self.output
```

### SGD优化器

```python
class Optimizer_SGD:
```
