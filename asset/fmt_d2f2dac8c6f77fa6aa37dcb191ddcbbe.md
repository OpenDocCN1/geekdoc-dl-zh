
# 使用 Keras 构建前馈网络

使用 Keras 构建前馈网络很容易。我们只需要用层来描述其结构。全连接节点对应于 `Dense` 层，我们将使用 `Sequential` 类来组装它们。为了实现逻辑回归，我们使用一个 `Sequential` 模型，其中包含一个 `Dense()` 层。在 `Dense()` 对象中，我们指定输出维度作为第一个参数，1，表示英语 (0) 或法语 (1)，然后使用命名参数指定激活函数，一个 sigmoid，`activation='sigmoid'`。为了获得可重现的模型，我们还设置了随机种子。创建我们的网络就是这么简单：

```python
import numpy as np
import keras_core as keras

np.random.seed(0)
model = keras.Sequential([
    keras.layers.Dense(1, activation='sigmoid')
])
```

## 设置梯度下降参数

在训练模型之前，我们需要指定损失函数（要最小化的量）和计算权重的算法。我们通过 `compile()` 方法和两个参数来完成：`loss` 和 `optimizer`，其中我们分别使用 `binary_crossentropy` 用于逻辑回归，`sgd` 用于随机梯度下降。拟合过程将报告每个 epoch 的损失。我们还通过 `metrics` 参数告诉它报告准确率。

```python
model.compile(loss='binary_crossentropy',
              optimizer='sgd',
              metrics=['accuracy'])
```

优化器通常对下降结果有很大影响。Keras 支持最常见的算法，如 `RMSprop`、`rmsprop` 或 `Adam`、`adam`，我们在第 7.10 节中描述过。在这里，它们将产生与 `sgd` 相同的结果。

## 训练模型

模型编译后，我们使用 `fit()` 方法训练它，其中我们传入缩放后的数据集、epoch 数和批量大小。对于批量梯度下降，`batch_size` 将设置为数据集的大小。这里我们应用随机下降，并将 `batch_size` 设置为 1。在大多数应用中，我们会使用小批量（第 7.5 节），其中批量大小应具有更高的值，例如 8、16、32 或 64。

```python
history = model.fit(X_scaled, y, epochs=20, batch_size=1)
```

返回的变量 `history.history` 是一个包含两个键的字典：损失和准确率。我们使用以下语句绘制损失：

```python
import matplotlib.pyplot as plt

plt.scatter(range(len(history.history['loss'])),
            history.history['loss'], c='b', marker='x')
plt.title('Loss')
plt.xlabel('Epochs')
plt.ylabel('BCE')
plt.show()
```

我们只需将 `loss` 替换为 `accuracy` 即可绘制准确率（图 8.6）。

我们可以看到，对于如此小的数据集，损失稳步下降，准确率立即达到 1。一个更现实的实验会使用验证数据。我们会在拟合代码中包含它们，使用以下参数：

```python
history = model.fit(X_train, y_train,
                    epochs=20,
                    batch_size=1,
                    validation_data=(X_val, y_val))
```

并且我们会绘制 `val_loss` 和 `val_accuracy`。

## 预测类别

训练完成后，我们可以使用 `predict()` 方法将模型应用于数据集，这里再次应用于训练集。

```python
y_pred_proba = model.predict(X_scaled)
```

它返回类别 1 的概率：

```
array([[0.00461974],
       [0.14686179],
       [0.21391678],
       ...
       [0.98046577],
       [0.5141997 ]], dtype=float32)
```

当概率大于 0.5 的阈值时，我们预测类别为 1，小于时预测为 0：

```python
def predict_class(y_pred_proba):
    y_pred = np.zeros(y_pred_proba.shape[0])
    for i in range(y_pred_proba.shape[0]):
        if y_pred_proba[i][0] >= 0.5:
            y_pred[i] = 1
    return y_pred
```

![](img/39cfff310d50245d61f3d39d37c665c1_234_0.png)

![](img/39cfff310d50245d61f3d39d37c665c1_234_1.png)

图 8.6 训练损失和准确率随 epoch 的变化

在这个小例子中，我们在同一个数据集上训练和应用模型，达到了 100% 的准确率。

```python
predict_class(y_pred_proba)
# array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0., ...
#        ... 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.])
```

我们也可以使用 Keras 的 `evaluate()` 评估模型，并报告二元交叉熵和准确率：

```python
# evaluate the model
scores = model.evaluate(X_scaled, y)
# [0.13300223648548126, 1.0]
```

请记住，如果您在自己的机器上运行此程序，由于初始化是随机的，图形将会不同。

## 模型参数

模型参数包括矩阵权重（这里是一个列向量）和偏置，我们通过 `model.get_weights()` 获得。由于输入有两个参数，字母数量和 A 的数量，我们的向量有两个坐标。偏置只有一个坐标：

```
>>> model.get_weights()

[array([[-0.7931856],
       [ 1.1318369]], dtype=float32),
 array([0.00644173], dtype=float32)]
```

## 添加隐藏层

到目前为止，我们只使用了一层。如果我们想添加隐藏层，例如插入一个包含五个节点的层，我们只需在传递给 `Sequential` 类的列表中声明它们。如第 8.2.2 节所述，中间层应使用 `relu` 激活函数。我们不需要指定中间层的输入大小；Keras 会自动推断：

```python
model = keras.Sequential([
    layers.Dense(5, activation='relu'),
    layers.Dense(1, activation='sigmoid')
])
```

训练和运行这个新网络也将导致 100% 的准确率。

最后一个例子展示了如何构建多层前馈网络。然而，考虑到数据集的大小，这种架构在这里并不现实：相对于大小的高节点数肯定会造成过拟合。

# 8.5.3 PyTorch

在 scikit-learn 和 Keras 之后，PyTorch 是第三个机器学习库。与 Keras 一样，它旨在用于深度学习应用，但它们的应用程序编程接口（API）差异显著。使用 PyTorch 时，程序员需要处理更底层的细节，这使其更具灵活性，但也增加了编程难度。

PyTorch 不使用 NumPy 数组，而是采用名为张量（tensors）的等效数据结构——我们在第 5 章《Python 数值计算》中已见过。由于两者并非完全相同，我们需要将数据集转换为该格式。此外，由于 PyTorch 中二元交叉熵损失输出格式的要求，`y` 向量必须是列向量：

```python
import numpy as np
import torch

Y = y.reshape((-1, 1))

X_scaled = torch.from_numpy(X_scaled).float()
Y = torch.from_numpy(Y).float()
```

## 使用 Sequential 构建网络

与 Keras 类似，PyTorch 提供了 `Sequential` 类用于声明处理流程。我们最简单的模型——逻辑回归，仅包含一个具有两个输入参数和一个输出的层：

```python
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(2, 1)
)
```

`Linear` 是全连接层，参数为输入和输出维度。`Linear` 对象包含表示 `W` 矩阵和 `b` 偏置的参数。在 5.8 节中，我们已知该矩阵应用于输入 `X` 对应于：`XW^T + b`。后续的拟合过程将确定 `W` 和 `b` 的参数。

## 设置梯度下降参数

定义模型架构后，我们需要指定梯度下降参数：待优化的损失函数和优化算法。与 Keras 相同，这里使用二元交叉熵和随机梯度下降。

首先通过以下语句创建损失函数：

```python
loss_fn = nn.BCEWithLogitsLoss()  # 二元交叉熵损失
```

该函数集成了逻辑函数，这解释了其较长的名称：`BCEWithLogitsLoss()`。此损失函数以 `model` 线性层的输出作为输入，该输出称为 logit（逻辑函数的逆运算）。虽然术语略显复杂，但这是该领域的标准表述。类比而言，我们可以将正弦函数的输入称为反正弦而非角度。

真正的二元交叉熵损失（如 7.9.1 节定义）在 PyTorch 中也存在，名为 `BCELoss()`，但不推荐使用。原因是直接计算逻辑函数 `1/(1+e^(-x))` 即使在 `-1000` 这样的较小数值下也不稳定（`math.exp(1000)` 会抛出溢出错误）。而 logits 交叉熵采用 log-sum-exp 技巧，通过分解项使计算成为可能。

接着选择优化器（此处为随机梯度下降），指定待优化参数 `model.parameters()`（对应 `W` 和 `b`）和学习率 `lr`：

```python
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
```

## 编译模型

在 2.0 版本中，PyTorch 引入了可选的模型代码编译功能，理论上可加速执行。若要编译模型，只需在训练前添加一条语句：

```python
model = torch.compile(model)
```

但需注意，加速效果取决于底层执行平台，且该功能仍处于不稳定阶段。

## 训练模型

现在我们已具备模型、损失函数和优化器，可以拟合参数了。与 scikit-learn 和 Keras 不同，我们需要显式编写循环来迭代梯度下降的轮次。对于批量下降，流程如下：

```python
model.train()                    # 将PyTorch设置为训练模式
bce_loss = []
for epoch in range(30):
    Y_pred = model(X_scaled)
    loss = loss_fn(Y_pred, Y)
    bce_loss += [loss.item()]
    optimizer.zero_grad()    # 重置梯度
    loss.backward()          # 梯度反向传播
    optimizer.step()         # 权重更新
```

首先通过 `model.train()` 将模型设为训练模式，然后 `model()` 对输入执行前向传播，`loss_fn()` 计算预测值与真实值之间的损失。接下来的两条语句执行梯度反向传播（如 8.3 节所述）。默认情况下 PyTorch 会累积梯度，`zero_grad()` 将其重置为零。最后 `step()` 更新权重（如 7.5 节所述）。我们记录损失变化以便绘制如图 8.6 所示的曲线。

## 预测类别

训练完成后，可将模型应用于输入（此处为训练集 `X_scaled`）进行类别预测，这称为推理或评估模式。开始预测前，需通过 `model.eval()` 告知 PyTorch 当前处于该模式，这将跳过训练阶段的部分操作。接着计算矩阵乘积并输出 logits：

```python
model.eval()
y_pred_logits = model(X_scaled) # 应用模型
```

然后需应用逻辑函数获取概率并预测类别：

```python
y_pred_proba = torch.sigmoid(y_pred_logits)
```

推理过程中通常禁用梯度计算（因无需反向传播），我们使用 `torch.no_grad()` 的 `with` 块实现。完整评估代码如下：

```python
model.eval()
with torch.no_grad():    # 禁用梯度计算
    y_pred_logits = model(X_scaled)
    y_pred_proba = torch.sigmoid(y_pred_logits)
y_pred_proba
```

与 Keras 相同，这将返回属于类别 1 的概率张量：

```
tensor([[0.2562],
        [0.4444],
        ...
        [0.7542],
        [0.5508]])
```

我们应用 0.5 的阈值获得最终类别向量。

## 模型参数

该模型结构与 Keras 几乎相同。可通过以下方式获取：

```python
>>> list(model.parameters())
```

```
[Parameter containing:
tensor([[-0.6147,  0.1383]], requires_grad=True),
Parameter containing:
tensor([0.2068], requires_grad=True)]
```

这将输出生成器。也可将参数打印为有序字典（键有序的字典）：

```python
>>> model.state_dict()
```

```
OrderedDict([('0.weight', tensor([[-0.6147,  0.1383]])),
            ('0.bias', tensor([0.2068]))])
```

## 添加隐藏层

添加隐藏层的方式与 Keras 类似，但需在序列中指定完整的矩阵尺寸和激活函数（此处为 `ReLU()`）：

```python
model = nn.Sequential(
    nn.Linear(2, 5),
    nn.ReLU(),
    nn.Linear(5, 1)
)
```

我们可能希望为上述网络中的层命名，可使用以下语句：

```python
from collections import OrderedDict

model = nn.Sequential(OrderedDict([
    ('W1', nn.Linear(2, 5)),  # W1x + b1
    ('reLU', nn.ReLU()),      # reLU(W1x + b1)
    ('W2', nn.Linear(5, 1))   # W2reLU(W1x + b1) + b2
]))
```

在 5.8 节中，我们已知将此网络应用于 `X` 数据集对应于矩阵乘法：

`reLU(XW^(1T) + b^(1))W^(2T) + b^(2)`。

与首个 PyTorch 模型相同，我们省略最后的逻辑激活函数并返回 logits。训练循环和预测过程与首个模型完全相同。

## PyTorch 数据加载器

我们使用循环迭代批量下降的轮次。若要应用随机下降或使用小批量，需编写如下内层循环（以批量大小 4 为例）。内层循环的语句序列相同：

```python
BATCH_SIZE = 4
model.train()
for epoch in range(50):
    for i in range(0, X_scaled.size(dim=0), BATCH_SIZE):
        Y_batch_pred = model(X_scaled[i:i + BATCH_SIZE])
        loss = loss_fn(Y_batch_pred, Y[i:i + BATCH_SIZE])
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

但经验表明，打乱 `X` 和 `y` 的顺序能使收敛更稳定。为此可使用两个 PyTorch 工具类：`Dataset` 和 `DataLoader`。两者的组合使我们能够管理大量数据并进行迭代。此处将介绍其最基础的功能。

`TensorDataset` 是 `Dataset` 的一个子类，它完美地模拟了我们已有的数据结构。我们以 `X` 和 `y` 张量作为输入来创建一个数据集对象。`DataLoader` 从该数据集创建一个可迭代对象。这个对象随后将为训练内循环提供打乱的小批量数据：

```python
from torch.utils.data import TensorDataset, DataLoader

dataset = TensorDataset(X_scaled, Y)
dataloader = DataLoader(dataset,
                       batch_size=BATCH_SIZE,
                       shuffle=True)
```

现在，应用小批量梯度下降的内循环更容易编写了：
