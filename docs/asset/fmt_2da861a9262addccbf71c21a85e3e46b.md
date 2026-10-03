
# 图神经网络（GNN）模型构建与训练

## 基础 GNN 模型

以下代码定义了一个基础的图神经网络（GNN）模型，使用 PyTorch Geometric 库实现：

```python
class GNN(torch.nn.Module):
    def __init__(self):
        super(GNN, self).__init__()
        self.conv1 = GCNConv(1, 16)
        self.conv2 = GCNConv(16, 2)

    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        x = self.conv1(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, training=self.training)
        x = self.conv2(x, edge_index)
        return F.log_softmax(x, dim=1)
```

### 训练模型

创建模型实例，定义损失函数和优化器，并训练模型：

```python
model = GNN()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
loss_criterion = torch.nn.NLLLoss()

for epoch in range(200):
    model.train()
    optimizer.zero_grad()
    out = model(graph_data)
    loss = loss_criterion(out, graph_data.y.long())
    loss.backward()
    optimizer.step()
```

### 评估模型

在相同的数据上评估模型的性能（在实践中，你会使用单独的验证集）：

```python
model.eval()
out = model(graph_data)
_, pred = out.max(dim=1)
correct = float(pred.eq(graph_data.y.long()).sum().item())
accuracy = correct / graph_data.num_nodes
print('Accuracy: {:.4f}'.format(accuracy))
```

上面的代码将打印模型在训练数据上的准确性。在实践中，你会进一步将数据分为训练集、验证集和测试集，并遵循更严格的评估程序。

## 向 GNN 添加卷积层

在理解图结构数据中存在的空间关系时，图神经网络（GNN）的卷积层起着关键作用。我们可以通过向网络添加更多的卷积层来扩展 GNN 节点的感受野。这使节点能够从图中提取更复杂和层次化的特征。

以下是如何通过添加额外的卷积层并采用更复杂的架构来扩展先前创建的 GNN 模型：

### 导入必要的库

如上一节所示，确保导入必要的模块和库。

### 扩展 GNN 模型

以下代码通过添加更多的图卷积网络（GCN）层来扩展原始 GNN 模型：

```python
class ExtendedGNN(torch.nn.Module):
    def __init__(self):
        super(ExtendedGNN, self).__init__()
        self.conv1 = GCNConv(1, 16)
        self.conv2 = GCNConv(16, 32)
        self.conv3 = GCNConv(32, 64)
        self.conv4 = GCNConv(64, 128)
        self.fc1 = torch.nn.Linear(128, 64)
        self.fc2 = torch.nn.Linear(64, 2)

    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        x = self.conv1(x, edge_index)
        x = F.relu(x)
        x = self.conv2(x, edge_index)
        x = F.relu(x)
        x = self.conv3(x, edge_index)
        x = F.relu(x)
        x = self.conv4(x, edge_index)
        x = F.relu(x)
        x = self.fc1(x)
        x = F.relu(x)
        x = F.dropout(x, training=self.training)
        x = self.fc2(x)
        return F.log_softmax(x, dim=1)
```

在上面的代码片段中，我们添加了三个额外的卷积层，并且特征数量随着每一层的增加而增加。在卷积层之后，我们添加了两个全连接（FC）层，将高维特征映射到最终的输出空间。

### 训练扩展模型

你可以按照上一节描述的相同训练过程来训练这个扩展模型。实例化新模型，定义损失函数和优化器，并继续训练循环：

```python
model = ExtendedGNN()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
loss_criterion = torch.nn.NLLLoss()

for epoch in range(200):
    model.train()
    optimizer.zero_grad()
    out = model(graph_data)
    loss = loss_criterion(out, graph_data.y.long())
    loss.backward()
    optimizer.step()
```

### 评估扩展模型

在你的验证或测试数据上评估扩展模型：

```python
model.eval()
out = model(graph_data)
_, pred = out.max(dim=1)
correct = float(pred.eq(graph_data.y.long()).sum().item())
accuracy = correct / graph_data.num_nodes
print('Accuracy: {:.4f}'.format(accuracy))
```

具有额外卷积层的扩展模型提供了更复杂的模型架构，可以捕捉图中的复杂关系。通过调整层数和每层的特征数量，你可以调整模型的容量以匹配任务的复杂性。

## 添加注意力层

GNN 中注意力的基本思想是在聚合邻域信息时为不同的节点分配不同的权重。注意力分数通常取决于节点的特征和/或边属性。从数学上讲，它可以表示为：

![image](img/image-0-2.jpg)

在这种情况下，`f` 是一个根据节点特征和边属性计算注意力分数的函数。

### 图注意力网络（GAT）层

PyTorch Geometric（PyG）提供了一个现成的图注意力网络（GAT）层。GAT 层利用自注意力机制来衡量节点的邻居。

### 修改现有模型

我们将修改现有模型以包含 GAT 层。以下是实现更新模型的代码：

```python
from torch_geometric.nn import GATConv

class GNNWithAttention(torch.nn.Module):
    def __init__(self):
        super(GNNWithAttention, self).__init__()
        self.conv1 = GATConv(1, 16, heads=2) # 2 个注意力头
        self.conv2 = GATConv(16*2, 32, heads=2) # 2 个注意力头
        self.conv3 = GATConv(32*2, 64, heads=2) # 2 个注意力头
        self.conv4 = GCNConv(64*2, 128)
        self.fc1 = torch.nn.Linear(128, 64)
        self.fc2 = torch.nn.Linear(64, 2)

    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        x = self.conv1(x, edge_index)
        x = F.elu(x)
        x = self.conv2(x, edge_index)
        x = F.elu(x)
        x = self.conv3(x, edge_index)
        x = F.elu(x)
        x = self.conv4(x, edge_index)
        x = F.elu(x)
        x = self.fc1(x)
        x = F.relu(x)
        x = F.dropout(x, training=self.training)
        x = self.fc2(x)
        return F.log_softmax(x, dim=1)
```

我们现在使用 GAT 层（`GATConv`）代替标准的 GCN 层作为前三个卷积层。这些层采用多头注意力。在这个示例演示中，我们选择了 2 个注意力头。多头注意力帮助模型同时捕捉不同类型的关系。并且，我们使用了指数线性单元（ELU）激活函数，这可以帮助模型学习更复杂的表示。

### 训练和评估带有注意力的模型

训练带有注意力层的模型遵循与前面示例相同的方法。实例化新模型，定义损失函数和优化器，并遵循相同的训练循环。

```python
model = GNNWithAttention()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
loss_criterion = torch.nn.NLLLoss()

# 训练循环（与之前相同）
```

类似地，在验证或测试数据上的评估与前面的示例保持一致。

采用注意力机制后，模型可以决定关注图的哪些部分，从而增强其检测数据中基本模式和依赖关系的能力。这种方法还使模型更具可解释性。你可以分析注意力权重，以了解模型关注哪些关系，从而深入了解模型为何做出特定预测。

## 应用节点回归

在称为“节点回归”的过程中，我们对图中每个节点相关的连续值进行预测。它可以用于多种目的，包括预测时间图中的未来值、预测节点的重要性分数以及预测与节点相关的属性。

在此技术中，你将扩展我们之前构建的带有注意力层的模型以执行节点回归。

### 修改模型以进行回归

由于我们现在处理的是回归而不是分类，我们需要修改模型的输出层以预测连续值。让我们将模型的最后一层更改为产生回归所需的输出形状：

```python
class GNNWithAttentionRegression(torch.nn.Module):
    def __init__(self):
        super(GNNWithAttentionRegression, self).__init__()
        self.conv1 = GATConv(1, 16, heads=2)
        self.conv2 = GATConv(16*2, 32, heads=2)
        self.conv3 = GATConv(32*2, 64, heads=2)
        self.conv4 = GCNConv(64*2, 128)
        self.fc1 = torch.nn.Linear(128, 64)
        self.fc2 = torch.nn.Linear(64, 1) # 回归只有一个输出

    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        # 卷积层
        x = self.conv1(x, edge_index)
        x = F.elu(x)
        x = self.conv2(x, edge_index)
        x = F.elu(x)
        x = self.conv3(x, edge_index)
        x = F.elu(x)
        x = self.conv4(x, edge_index)
        x = F.elu(x)
        # 全连接层
        x = self.fc1(x)
        x = F.relu(x)
        x = self.fc2(x)
        return x
```

请注意，输出层现在只有一个单元，对应于每个节点的回归输出。此外，没有 softmax 激活，因为我们处理的是连续值。

### 回归的损失函数和指标

对于回归，我们通常使用均方误差（MSE）损失。我们可以使用 PyTorch 定义它：

```python
loss_criterion = torch.nn.MSELoss()
```

### 节点回归的训练循环

训练回归模型遵循与之前相同的结构，但对处理连续标签进行了轻微修改：

```python
model = GNNWithAttentionRegression()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)

for epoch in range(100):
    model.train()
    optimizer.zero_grad()
    # 前向传播
    out = model(data)
    # 计算损失
    loss = loss_criterion(out[data.train_mask], data.y[data.train_mask])
    # 反向传播
    loss.backward()
    optimizer.step()
    # 你可以在这里添加代码来跟踪训练进度
```

在上面的代码片段中，`data.y` 包含节点的连续标签。确保在你的图数据对象中准备此属性。

### 评估

对于评估回归模型，你可能需要使用平均绝对误差（MAE）或 R2 分数等指标。你可以在验证或测试集上进行预测后，利用 `scikit-learn` 等库来计算这些指标。

节点回归为理解图数据开辟了许多可能性。根据连续值代表什么，你可以预测从重要性分数到物理属性或财务预测的任何内容。通过整合注意力机制，模型还可以提供关于哪些关系和特征在做出这些预测时最为关键的见解。

## 处理节点分类

根据节点的结构位置及其拥有的特征为图的节点分配标签的任务在图分析领域中很常见，称为“节点分类”。基于前面节点回归的示例，我们能够修改模型以处理节点分类。

### 修改模型以进行分类

在分类的背景下，我们将预测节点的离散标签。因此，我们需要更改模型的最后一层以匹配类别的数量。例如，如果我们有三个类别，最后一层将如下所示：

```python
self.fc2 = torch.nn.Linear(64, 3) # 三个类别对应三个输出
```

整个模型可以定义为：

```python
class GNNWithAttentionClassification(torch.nn.Module):
    def __init__(self):
        super(GNNWithAttentionClassification, self).__init__()
        self.conv1 = GATConv(1, 16, heads=2)
        self.conv2 = GATConv(16*2, 32, heads=2)
        self.conv3 = GATConv(32*2, 64, heads=2)
        self.conv4 = GCNConv(64*2, 128)
        self.fc1 = torch.nn.Linear(128, 64)
        self.fc2 = torch.nn.Linear(64, 3) # 三个类别对应三个输出

    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        # 卷积层
        x = self.conv1(x, edge_index)
        x = F.elu(x)
        x = self.conv2(x, edge_index)
        x = F.elu(x)
        x = self.conv3(x, edge_index)
        x = F.elu(x)
        x = self.conv4(x, edge_index)
        x = F.elu(x)
        # 全连接层
        x = self.fc1(x)
        x = F.relu(x)
        x = self.fc2(x)
        return F.log_softmax(x, dim=1) # 应用 log-softmax 进行分类
```

### 分类的损失函数和指标

对于分类，你将使用交叉熵损失函数：

```python
loss_criterion = torch.nn.CrossEntropyLoss()
```

### 节点分类的训练循环

训练分类模型类似于回归模型，但对处理分类标签进行了更改：
