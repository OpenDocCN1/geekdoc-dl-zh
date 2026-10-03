
# ReLU 计算效率高，并有助于缓解梯度消失问题（该问题可能在其他激活函数中出现）。

```
relu = nn.ReLU() # 实例化 ReLU

input_tensor = torch.tensor([-1.0, 0.0, 1.0, 2.0]) # 输入向量

output_tensor = relu(input_tensor) # 运行激活函数。
print("ReLU Output:", output_tensor)
```

- **`nn.Sigmoid`**：`Sigmoid` 函数将输入压缩到 0 到 1 之间的范围：

```
output = 1 / (1 + exp(-input))
```

历史上它很重要，现在主要用于二分类模型的最后一层。

```
sigmoid = nn.Sigmoid()
input_tensor = torch.tensor([-1.0, 0.0, 1.0, 2.0])
output_tensor = sigmoid(input_tensor)
print("Sigmoid Output:", output_tensor)
```

- **`nn.Tanh`**：双曲正切函数将输入压缩到 -1 到 1 之间的范围：

```
output = tanh(input)
```

类似于 `Sigmoid` 函数，但以 0 为中心，`Tanh` 曾经很流行，但现在通常被 `ReLU` 或其变体取代。

```
tanh = nn.Tanh()
input_tensor = torch.tensor([-1.0, 0.0, 1.0, 2.0])
output_tensor = tanh(input_tensor)
print("Tanh Output:", output_tensor)
```

## 专家点评：选择正确的激活函数

激活函数的选择取决于具体任务和数据的特性。`ReLU` 及其变体（例如 `LeakyReLU`、`ELU`）通常是许多任务的良好起点。`Sigmoid` 通常用于二分类模型的最后一层，以产生 0 到 1 之间的概率。`Tanh` 在某些情况下可能有用，但通常首选 `ReLU` 及其变体。最好的方法通常是尝试不同的激活函数，看看哪一个在你的特定任务上表现最好。

## 组合层和激活函数

在大多数神经网络中，线性层和激活函数是组合使用的。线性层的输出通常通过激活函数来引入非线性。这使得网络能够学习数据中更复杂的模式。

以下是如何组合线性层和 `ReLU` 激活函数的示例：

```
import torch
import torch.nn as nn

# 创建一个线性层
linear_layer = nn.Linear(10, 5)

# 创建一个 ReLU 激活函数
relu = nn.ReLU()

# 创建一个示例输入
input_tensor = torch.randn(1, 10)

# 将输入通过线性层和 ReLU 激活函数
output_tensor = relu(linear_layer(input_tensor)) # 先进行线性运算，然后 ReLU

print("Output Size:", output_tensor.shape)
```

**个人见解：** 当我刚开始学习神经网络时，我没有充分认识到激活函数的重要性。我以为线性层就足够了。然而，我很快意识到激活函数对于学习复杂模式至关重要。没有激活函数，神经网络将仅限于学习线性关系。

## 总结：你的层工具箱

`nn.Linear` 层和各种激活函数是在 `PyTorch` 中创建神经网络的基本构建块。通过理解这些层的工作原理以及如何有效地组合它们，你可以设计和构建强大的模型，这些模型能够学习数据中的复杂模式。尝试不同的层和激活函数，为你的特定任务找到最佳组合。

## 4.3 损失函数：MSE，交叉熵

你已经构建了神经网络的结构，并用层和激活函数填充了它。现在是时候引入*损失函数*的概念了，也称为代价函数或目标函数。将损失函数视为评估模型表现如何的裁判。它量化了模型预测值与真实值之间的差异，提供了一个总结模型整体性能的单一数字。训练的目标是*最小化*这个损失函数，引导模型做出更准确的预测。选择正确的损失函数对于成功的训练至关重要。让我们探索两种最常见的损失函数：均方误差（`MSE`）和交叉熵。

## 均方误差（MSE）：用于回归任务

均方误差（`MSE`）是回归任务中常用的损失函数。回归任务涉及预测一个连续值（例如，预测房屋价格，预测明天的温度）。`MSE` 计算预测值与真实值之间平均平方差：

`MSE = (1/n) * Σ(y_pred - y_true)^2`

其中 `n` 是数据点的数量，`y_pred` 是预测值，`y_true` 是真实值。平方使所有值为正，并将惩罚集中在较大的误差上。

以下是如何在 `PyTorch` 中使用 `nn.MSELoss`：

```
import torch
import torch.nn as nn

# 创建一个 MSE 损失函数
mse_loss = nn.MSELoss()

# 创建一些示例数据
y_pred = torch.tensor([[1.5], [2.0], [3.5]]) # 模型预测
y_true = torch.tensor([[1.0], [2.5], [3.0]]) # 真实值。

# 计算 MSE 损失
loss = mse_loss(y_pred, y_true)

print("MSE Loss:", loss)
```

`nn.MSELoss()` 函数计算预测值 `y_pred` 和真实值 `y_true` 之间的 `MSE` 损失。请注意，`y_pred` 和 `y_true` 都必须是张量，并且大小相同。

当你想要最小化预测值与真实值之间的平均平方差时，`MSE` 是一个不错的选择。它对异常值（大误差）敏感，因此在数据中适当处理异常值很重要。

## 交叉熵损失：用于分类任务

交叉熵损失是分类任务中常用的损失函数。分类任务涉及预测一个类别或类（例如，将图像分类为猫或狗，将文本分类为垃圾邮件或非垃圾邮件）。交叉熵损失衡量两个概率分布之间的差异：预测概率分布和真实概率分布。

交叉熵损失有几个变体。最常见的是用于多类分类，即有超过两个可能的输出类别。

以下是如何在 `PyTorch` 中使用 `nn.CrossEntropyLoss`：

```
import torch
import torch.nn as nn

# 创建一个交叉熵损失函数
cross_entropy = nn.CrossEntropyLoss() # 此函数不需要 Softmax

# 创建一些示例数据
y_pred = torch.tensor([[0.8, 0.2], [0.1, 0.9], [0.6, 0.4]]) # 模型预测（概率分布）
y_true = torch.tensor([0, 1, 0]) # 真实值（类别索引）

# 计算交叉熵损失
loss = cross_entropy(y_pred, y_true) # 此函数不需要 Softmax

print("Cross Entropy Loss:", loss)
```

`nn.CrossEntropyLoss()` 函数计算预测概率分布 `y_pred` 和真实类别标签 `y_true` 之间的交叉熵损失。需要记住的重要事项：

- 对于交叉熵，输入是模型中每个可能类别的概率。在最终层的输出上运行此函数很有用，这样结果就可以映射到有效的类别。

- 模型预测（`y_pred`）必须是形状为 `(batch_size, num_classes)` 的张量，其中 `batch_size` 是批次中的数据点数量，`num_classes` 是类别数量。

- 真实标签（`y_true`）必须是一个形状为 `(batch_size)` 的张量，其中每个元素是正确类别的索引（从 0 开始）。

`CrossEntropyLoss` 函数*结合*了 `Softmax` 函数与交叉熵损失计算。因此，对于这个特定的损失函数，模型的最后一层特别不需要 `Softmax` 函数。

## 专家点评：理解损失景观

将损失函数想象成一个景观，模型参数就是该景观上的坐标。训练的目标是找到该景观中的最低点，这对应于使损失最小化的参数值。损失景观的形状取决于损失函数的选择、模型架构和数据。有些损失景观平滑且易于导航，而另一些则崎岖不平，存在许多局部最小值。选择合适的损失函数有助于创建更平滑的损失景观，使模型更容易学习。此外，不同的损失函数具有不同的“敏感度”，意味着它们对某些类型错误的惩罚比其他错误更重。

## 其他常见损失函数

虽然 `MSE` 和交叉熵极其常见，但还存在其他有用的损失函数：

- **二元交叉熵（`BCE`）**：适用于二元分类问题。类似于 `CrossEntropyLoss`，但用于 2 个结果。它需要在最后一层使用 `Sigmoid` 或类似函数，以便输出属于正确类别的概率。

- **`L1` 损失（平均绝对误差）**：衡量预测值与真实值之间的平均绝对差异。与 `MSE` 相比，对异常值的敏感度较低。

**个人见解：** 我曾经花了很多时间尝试使用 `MSE` 损失来训练一个分类模型。模型表现不佳，我无法找出原因。在切换到交叉熵损失后，模型的性能显著提高。这次经历让我明白了为手头任务选择正确损失函数的重要性。我意识到错误在于试图在分类问题（交叉熵）上使用回归损失（`MSE`），而切换到正确的损失函数释放了我的模型潜力。

## 总结：你的性能评估器

损失函数是指引你的模型走向更好性能的指南针。通过理解不同损失函数的工作原理以及如何为你的任务选择合适的损失函数，你可以确保模型有效学习并达到最佳结果。

## 4.4 优化器：SGD、Adam、RMSprop

你已经定义了神经网络，选择了损失函数，并准备好开始训练。但你实际上如何*更新*网络参数以最小化损失呢？这就是*优化器*的用武之地。将优化器想象成引导你的模型穿越损失景观的导航员，仔细调整参数以找到最低点（最小损失）。选择合适的优化器会显著影响训练过程，影响收敛速度、稳定性和整体性能。让我们探索三种最受欢迎的优化器：随机梯度下降（`SGD`）、`Adam` 和 `RMSprop`。

### 随机梯度下降（SGD）：经典方法

随机梯度下降（`SGD`）是优化算法的鼻祖。它是一种简单但强大的技术，沿着损失函数负梯度的方向更新模型参数。`SGD` 的更新规则是：

```
parameter = parameter - learning_rate * gradient
```

其中 `parameter` 是模型参数（例如，权重或偏置），`learning_rate` 控制更新步长的大小，`gradient` 是损失函数相对于该参数的梯度。

以下是如何在 `PyTorch` 中使用 `torch.optim.SGD`：

```python
import torch
import torch.optim as optim
import torch.nn as nn

# 创建一个简单的线性模型
model = nn.Linear(10, 2) # SimpleNN
# 定义优化器
optimizer = optim.SGD(model.parameters(), lr=0.01) # 随机梯度下降

# 示例训练
num_epochs = 10 # 要完成的训练循环次数

# 示例训练数据
X = torch.randn(100,10)
y = torch.randint(0, 2, (100,))

criterion = nn.CrossEntropyLoss()

for epoch in range(num_epochs):
    # 1. 前向传播
    outputs = model(X) # 运行模型
    loss = criterion(outputs, y) # 计算损失
    # 2. 反向传播，优化
    optimizer.zero_grad() # 重置梯度
    loss.backward() # 计算梯度
    optimizer.step() # 使用新的梯度进行一步更新（调整网络权重）

    if (epoch + 1) % 2 == 0:
        print (f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')
```

传递给 `optim.SGD` 的第一个参数是模型参数的可迭代对象（`model.parameters()`），它告诉优化器要更新哪些参数。`lr` 参数指定了学习率。`SGD` 的另一个关键超参数是动量。动量平滑了更新步骤，有助于加速收敛并克服局部最小值：

### Adam：自适应学习率

`Adam`（自适应矩估计）是一种流行的优化算法，它根据梯度的一阶矩和二阶矩的估计为每个参数自适应地调整学习率。这使得 `Adam` 在许多情况下能够比 `SGD` 更快地收敛并达到更好的性能。

以下是如何在 `PyTorch` 中使用 `torch.optim.Adam`：

```python
import torch
import torch.optim as optim
import torch.nn as nn

# 创建一个简单的线性模型
model = nn.Linear(10, 2) # SimpleNN

# 定义优化器
optimizer = optim.Adam(model.parameters(), lr=0.001) # 自适应学习率

# 示例训练
num_epochs = 10 # 要完成的训练循环次数

# 示例训练数据
X = torch.randn(100,10)
y = torch.randint(0, 2, (100,))

criterion = nn.CrossEntropyLoss()

for epoch in range(num_epochs):
    # 1. 前向传播
    outputs = model(X) # 运行模型
    loss = criterion(outputs, y) # 计算损失
    # 2. 反向传播，优化
    optimizer.zero_grad() # 重置梯度
    loss.backward() # 计算梯度
    optimizer.step() # 使用新的梯度进行一步更新（调整网络权重）

    if (epoch + 1) % 2 == 0:
        print (f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')
```

`Adam` 通常比 `SGD` 需要更少的调优，使其成为许多任务的良好选择。`Adam` 的主要超参数是学习率（`lr`）、`beta` 参数（`betas`）和 `epsilon`（`eps`）。

### RMSprop：另一种自适应方法

`RMSprop`（均方根传播）是另一种自适应优化算法，它根据近期梯度的大小为每个参数自适应地调整学习率。它与 `Adam` 类似，但使用了略有不同的更新规则。

以下是如何在 `PyTorch` 中使用 `torch.optim.RMSprop`：

```python
import torch
import torch.optim as optim
import torch.nn as nn

# 创建一个简单的线性模型
model = nn.Linear(10, 2) # SimpleNN

# 定义优化器
optimizer = optim.RMSprop(model.parameters(), lr=0.001) # 自适应学习率

# 示例训练
num_epochs = 10 # 要完成的训练循环次数

# 示例训练数据
X = torch.randn(100,10)
y = torch.randint(0, 2, (100,))

criterion = nn.CrossEntropyLoss()

for epoch in range(num_epochs):
    # 1. 前向传播
    outputs = model(X) # 运行模型
    loss = criterion(outputs, y) # 计算损失
    # 2. 反向传播，优化
    optimizer.zero_grad() # 重置梯度
    loss.backward() # 计算梯度
    optimizer.step() # 使用新的梯度进行一步更新（调整网络权重）

    if (epoch + 1) % 2 == 0:
        print (f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')
```

`RMSprop` 通常是 `Adam` 的一个很好的替代方案。`RMSprop` 的主要超参数是学习率（`lr`）、动量（`momentum`）和 `alpha`（`alpha`）。

### 专家点评：选择合适的优化器

那么，你应该选择哪个优化器呢？答案取决于具体任务和数据的特性。

- **`SGD`**：对于简单任务或当你对损失景观有很好的理解时，是一个不错的选择。它需要仔细调整学习率和动量。

- **`Adam`**：对于许多任务来说，通常是一个很好的起点。它通常比 `SGD` 需要更少的调优，并且可以更快地收敛。

## 学习率调度：微调你的导航

许多高级技术会在训练过程中调整学习率，以提升性能和收敛速度。这些技术被称为学习率调度。`PyTorch` 提供了丰富的选项，例如：

- `torch.optim.lr_scheduler.StepLR`：每隔几个周期衰减一次学习率。

- `torch.optim.lr_scheduler.CosineAnnealingLR`：以余弦函数的方式调整学习率。

- `torch.optim.lr_scheduler.ReduceLROnPlateau`：当某个指标停止改善时，降低学习率。

## 总结

优化器是引导你的模型走向损失函数最小值的导航员。通过理解 `SGD`、`Adam` 和 `RMSprop` 的工作原理，以及如何为你的任务选择合适的优化器，你可以显著改善训练过程并取得更好的结果。尝试不同的优化器和学习率调度，为你的特定问题找到最佳组合。

## 4.5 训练循环：前向传播、反向传播与优化

你已经设计好了神经网络，选择了损失函数，并选定了优化器。现在是时候将一切整合起来，开启训练之旅了！*训练循环*是学习过程的核心，它迭代地向模型输入数据、计算损失、调整参数，并优化模型做出准确预测的能力。可以将其视为你深度学习交响乐中的节奏部分，那持续的节拍推动着学习过程向前发展。让我们分解训练循环的关键步骤，并看看如何在 `PyTorch` 中实现它。

## 训练循环的基本步骤

训练循环通常包含以下步骤：
