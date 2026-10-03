
在上一章中，我们介绍了神经网络的各种组件，例如多层感知机网络的准确率和损失函数。虽然我们目前编写的代码可以正常工作，但问题在于我们的网络没有学到任何东西。我们的准确率没有提高，损失也完全没有降低。因此，在本节中，我们将专注于减少损失并提高准确率。

让我们编写完整的代码并随机更新权重。你会看到在某些随机迭代中，我们的损失会降低到一定程度。我们希望在一定的随机性下实现损失的降低和准确率的提高：

```python
import numpy as np
from sklearn.datasets import make_classification

### 交叉熵损失
class Loss_CategoricalCrossentropy:
    # 前向传播
    def forward(self, y_pred, y_true):
        # 批次中的样本数量
        samples = len(y_pred)
        # 裁剪数据以防止除以零
        y_pred_clipped = np.clip(y_pred, 1e-7, 1 - 1e-7)
        # 目标值的概率
        if len(y_true.shape) == 1:
            correct_confidences = y_pred_clipped[range(samples),
            y_true]
        # 独热编码标签的掩码值
        elif len(y_true.shape) == 2:
            correct_confidences = np.sum(y_pred_clipped * y_true,
            axis=1)
        # 损失
        negative_log_likelihoods = -np.log(correct_confidences)
        return negative_log_likelihoods

### ReLU 激活函数
class Activation_ReLU:
    def forward(self, inputs):
        self.output = np.maximum(0, inputs)
        return self.output

#### Softmax 激活函数
class Activation_Softmax:
    def forward(self, inputs):
        exp_values = np.exp(inputs - np.max(inputs, axis=1,
        keepdims=True))
        probabilities = exp_values / np.sum(exp_values, axis=1,
        keepdims=True)
        self.output = probabilities
        return self.output

### 全连接层
class Layer_Dense:
    def __init__(self, n_inputs, n_neurons):
        self.weights = 0.01 * np.random.randn(n_inputs, n_neurons)
        self.biases = np.zeros((1, n_neurons))
    def forward(self, inputs):
        self.output = np.dot(inputs, self.weights) + self.biases
        return self.output

#### 生成数据集
X, y = make_classification(n_samples=1000, n_features=2,
n_informative=2,
    n_redundant=0, n_clusters_per_class=1, class_sep=0.8,
    random_state=42)

### 模型构建
dense1 = Layer_Dense(2, 3)
relu_activation = Activation_ReLU()
dense2 = Layer_Dense(3, 3)
softmax_activation = Activation_Softmax()

### 创建损失实例
loss = Loss_CategoricalCrossentropy()
lowest_loss = 999
best_dense1_wt = dense1.weights.copy()
best_dense1_b = dense1.biases.copy()
best_dense2_wt = dense2.weights.copy()
best_dense2_b = dense2.biases.copy()
for iteration in range(10000):
```

```
dense1.weights += 0.05*np.random.randn(2,3)
dense1.biases += 0.05*np.random.randn(1,3)
dense2.weights += 0.05*np.random.randn(3,3)
dense2.weights += 0.05*np.random.randn(1,3)
dense1.forward(X)
relu_activation.forward(dense1.output)
dense2.forward(relu_activation.output)
softmax_activation.forward(dense2.output)
loss_iteration = np.mean(loss.forward(softmax_activation.output, y))
predictions = np.argmax(softmax_activation.output, axis=1)
accuracy = np.mean(predictions == y)
if loss_iteration < lowest_loss:
    print('New set of weights found, iteration:', iteration,
    'loss:', loss_iteration, 'acc:', accuracy)
    best_dense1_wt = dense1.weights.copy()
    best_dense1_b = dense1.biases.copy()
    best_dense2_wt = dense2.weights.copy()
    best_dense2_b = dense2.biases.copy()
    lowest_loss = loss_iteration
```

### 找到一组新的权重，迭代次数：4 损失：1.0989542339208993 准确率：0.559

### 找到一组新的权重，迭代次数：56 损失：1.0854732062933512 准确率：0.366

### 找到一组新的权重，迭代次数：57 损失：1.0730188743817546 准确率：0.355

### 找到一组新的权重，迭代次数：61 损失：1.0065003834858366 准确率：0.331

### 找到一组新的权重，迭代次数：62 损失：1.003041528442615 准确率：0.324

### 找到一组新的权重，迭代次数：67 损失：0.9765760773254446 准确率：0.483

### 找到一组新的权重，迭代次数：75 损失：0.9662196849212262 准确率：0.462

### 找到一组新的权重，迭代次数：82 损失：0.9512302053632272 准确率：0.484

### 找到一组新的权重，迭代次数：103 损失：0.94220636792505 准确率：0.394

### 找到一组新的权重，迭代次数：149 损失：0.8938921395678174 准确率：0.5

### 找到一组新的权重，迭代次数：150 损失：0.8711507416623178 准确率：0.5

### 找到一组新的权重，迭代次数：153 损失：0.8584587223100946 准确率：0.495

### 找到一组新的权重，迭代次数：155 损失：0.816362827555145 准确率：0.533

### 找到一组新的权重，迭代次数：156 损失：0.8118560067782634 准确率：0.563

### 找到一组新的权重，迭代次数：4503 损失：0.8064469416139644 准确率：0.629

### 找到一组新的权重，迭代次数：4506 损失：0.7532695225933412 准确率：0.633

### 找到一组新的权重，迭代次数：4512 损失：0.7423221321738089 准确率：0.642

### 找到一组新的权重，迭代次数：4531 损失：0.7149267325758331 准确率：0.61

### 找到一组新的权重，迭代次数：4534 损失：0.7086429871378375 准确率：0.607

### 找到一组新的权重，迭代次数：4536 损失：0.695993496159264 准确率：0.613

### 找到一组新的权重，迭代次数：4541 损失：0.6907492939463712 准确率：0.621

### 找到一组新的权重，迭代次数：4909 损失：0.6902437508407053 准确率：0.653

### 找到一组新的权重，迭代次数：5045 损失：0.60933738954957 准确率：0.717

### 找到一组新的权重，迭代次数：5047 损失：0.5880086956924404 准确率：0.72

### 找到一组新的权重，迭代次数：5382 损失：0.5404574448921126 准确率：0.767

在前面的输出中，我们看到准确率达到了0.72以上。然而，由于权重更新的随机性，当前的代码不能完全信赖。我们希望利用导数的概念来确定我们希望改变权重的程度。

## 导数

在神经网络的背景下，导数的概念对于在训练过程中优化模型参数至关重要。让我们来分解一下。

导数衡量的是函数相对于其输入的变化率。在神经网络的背景下，我们使用导数来确定损失函数（衡量模型性能的指标）相对于网络参数（权重和偏置）的变化情况。通过计算导数，我们可以更新参数以最小化损失函数，从而提高模型的性能。

神经网络中最常用的优化算法称为随机梯度下降（SGD）。它依赖于损失函数相对于模型参数的导数（或梯度）。梯度指向最陡峭的上升方向，因此为了最小化损失，我们沿着梯度的反方向移动。通过使用梯度迭代地更新参数，我们逐渐收敛到使损失函数最小化的最优值。

我们可以将损失想象成N维空间中的一个曲面，我们的目标是找到该N维曲面中的最低点。以下示例展示了如何利用导数思想找到最低点：

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

### 定义复杂函数
def complex_function(x, y):
    return np.sin(x) + np.cos(y)

### 定义复杂函数的偏导数
def partial_derivative_x(x, y):
    return np.cos(x)

def partial_derivative_y(x, y):
    return -np.sin(y)

### 定义x和y值的范围
x = np.linspace(-5, 5, 100)
y = np.linspace(-5, 5, 100)

### 创建x和y值的网格
X, Y = np.meshgrid(x, y)

### 使用复杂函数计算相应的z值
Z = complex_function(X, Y)

### 使用偏导数找到最低点
lowest_point_indices = np.unravel_index(np.argmin(Z), Z.shape)
lowest_point_x = X[lowest_point_indices]
lowest_point_y = Y[lowest_point_indices]
lowest_point_z = Z[lowest_point_indices]

### 在3D中绘制复杂函数和最低点
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ax.plot_surface(X, Y, Z, cmap='viridis')
ax.scatter(lowest_point_x, lowest_point_y, lowest_point_z, color='red', s=50, label='最低点')
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
ax.set_title('复杂函数与最低点')
ax.legend()
plt.show()
```

## 复杂函数与最低点

![](img/a74c502d637ffa0739af34172e89dd9f_229_0.png)

**图 7.1：** *在复杂三维曲面中寻找最低点*

上述示例展示了导数在寻找全局最小值方面的应用。然而，由于神经网络形成的N维决策边界不是连续的图形，因此直接将导数应用于神经网络并不直接。为了解决这个问题，我们采用近似导数。在考虑神经网络中的导数时，我们会遇到**链式法则**的概念。让我们深入探讨链式法则的工作原理。

考虑一个具有两层的简单神经网络，其输出是两个函数的复合，即 **f(g(x))**。我们希望计算输出相对于输入 x 的导数：

$$x \rightarrow g(x) \rightarrow f(g(x)) \rightarrow 输出$$

根据链式法则，复合函数 **f(g(x))** 相对于 x 的导数可以计算为两个导数的乘积：

$$\frac{d(f(g(x)))}{dx} = \frac{d(f(g(x)))}{dg} * \frac{d(g(x))}{dx}$$

这里，**d(f(g(x)))/dg** 表示 **f** 相对于 **g** 的导数，而 **dg(x)/dx** 表示 **g** 相对于 **x** 的导数。

为了获得 **f(g(x))** 相对于 **g** 的导数，我们将 **f(g)** 对 **g** 求导，将 **g** 视为自变量。类似地，我们对 **g(x)** 求导以找到 **g(x)** 相对于 **x** 的导数。

使用链式法则，即使在具有多层和非线性激活函数的复杂神经网络中，我们也可以计算输出相对于输入 **x** 的导数。

总而言之，链式法则允许我们通过将复杂函数分解为更小的组件并依次应用导数规则，来近似神经网络中的导数。这有助于在训练过程中优化神经网络参数，使模型能够学习并适应给定的任务。

让我们看一些如何将链式法则应用于实际例子的示例。考虑以下复合函数：

$$f(x) = (2x^2 + 3x)^3 = g(x)^3$$

**步骤 1：** 识别内部函数及其导数。

这里的内部函数是 **g(x) = 2x² + 3x**。让我们找到它相对于 **x** 的导数：**g’(x) = d/dx (2x² + 3x) = 4x + 3**

**步骤 2：** 识别外层函数及其对自变量的导数。

外层函数是 **f(g) = g³**。我们来求它对 **g** 的导数：**f’(g) = d/dg (g³) = 3g²**

**步骤 3：** 应用链式法则求复合函数的导数。

运用链式法则，我们将步骤 1 和步骤 2 中得到的导数相乘：**df(g(x)) / dx = f’(g) * g’(x) = 3(2x² + 3x)² * (4x + 3)**

进一步化简，我们得到最终的导数：**df(g(x)) / dx = 12x(2x² + 3x)² + 9(2x² + 3x)²**

遵循上述步骤，你就可以应用链式法则对复合函数进行微分。它涉及识别内层和外层函数，分别求出它们的导数，然后将它们相乘以得到复合函数的导数。在处理微积分和神经网络中更复杂的函数时，这个法则变得尤其有用。

## 偏导数

偏导数与神经网络密切相关，尤其是在训练和优化的背景下。让我们探讨一下偏导数在神经网络中是如何使用的。

正如我们已经知道的，神经网络由相互连接的人工神经元层组成，这些神经元处理和转换输入数据以产生所需的输出。网络的性能由其参数（如权重和偏置）决定，这些参数在训练过程中必须进行优化。偏导数在这种优化中起着至关重要的作用。

训练神经网络的目标是找到一组最优参数，使损失函数最小化，该损失函数量化了网络预测输出与真实输出之间的差异。这个优化过程涉及迭代地更新参数以减少损失。

偏导数在计算损失函数相对于参数的梯度时发挥作用。梯度是一个偏导数向量，表示损失函数相对于每个参数的变化率。它提供了关于调整参数如何影响损失的信息。

使用梯度，特别是负梯度（最陡上升方向的反方向），更新参数以最小化损失。这个过程通常使用优化算法，如 SGD 或其变体。

在训练过程的每次迭代中，使用反向传播等技术计算损失函数相对于参数的偏导数。反向传播涉及将误差通过网络向后传播，并逐层计算导数。这些导数指导参数的更新，有效地调整网络的权重和偏置。

神经网络通过基于偏导数迭代地更新参数，逐渐收敛到使损失函数最小化的最优解。这使得网络能够学习数据中的模式和关系，并做出准确的预测。

总之，偏导数在优化神经网络中起着至关重要的作用。它们用于计算损失函数相对于网络参数的梯度，从而实现高效的更新，并通过训练提高网络的性能。偏导数帮助神经网络从数据中学习、进行调整，并最终实现更好的预测和泛化能力。

让我们用一个简单的例子来理解偏导数：

$$f(x,y) = x^2 + 2xy + y^2$$

为了求对 **x** 的偏导数，我们将 **y** 视为常数，并对函数关于 **x** 求导：
