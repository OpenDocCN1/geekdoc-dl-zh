
## 有向图上的消息传递

在有向图上进行消息传递需要特别考虑，因为信息只沿一个方向流动：

```python
def directed_message_passing(graph, node_features):
    # 初始化输出特征
    output_features = torch.zeros_like(node_features)

    for node in graph.nodes():
        # 在有向图中只从入邻居聚合
        in_neighbors = graph.get_in_neighbors(node)
        messages = [message_function(node_features[nbr]) for nbr in in_neighbors]

        if messages:  # 检查节点是否有任何入邻居
            aggregated = sum_aggregation(torch.stack(messages))
            output_features[node] = update_function(node_features[node], aggregated)
        else:
            # 没有传入消息，仅用自身特征更新
            output_features[node] = node_features[node]

    return output_features
```

在有向图与无向图上应用消息传递时，你预期节点表示会有什么不同？

## 时序消息传递

时序消息传递将框架扩展到随时间变化的动态图：

```python
def temporal_message_passing(graph_sequence, initial_features):
    # 初始化节点状态
    node_states = initial_features

    # 处理时序序列中的每个图
    for graph in graph_sequence:
        # 在当前图上进行标准消息传递
        messages = compute_messages(graph, node_states)
        aggregated = aggregate_messages(graph, messages)
        # 更新包含时序方面
        node_states = temporal_update(node_states, aggregated)

    return node_states
```

## 边条件消息传递

边条件消息传递允许模型在计算消息时考虑边属性：

```python
class EdgeConditionedConv(torch.nn.Module):
    def __init__(self, in_channels, out_channels, edge_attr_size):
        super(EdgeConditionedConv, self).__init__()
        # 生成特定边权重矩阵的网络
        self.edge_network = MLP(edge_attr_size, in_channels * out_channels)
        self.in_channels = in_channels
        self.out_channels = out_channels

    def forward(self, x, edge_index, edge_attr):
        # 获取源节点和目标节点索引
        row, col = edge_index

        # 从边属性生成权重矩阵
        edge_weights = self.edge_network(edge_attr)
        edge_weights = edge_weights.view(-1, self.in_channels, self.out_channels)

        # 计算消息
        messages = torch.bmm(x[row].unsqueeze(1), edge_weights).squeeze(1)

        # 在目标节点聚合消息
        out = scatter_add(messages, col, dim=0, dim_size=x.size(0))

        return out
```

## 全局上下文消息传递

通过包含一个连接到所有其他节点的虚拟节点，可以将全局上下文集成到消息传递中：

```python
def global_context_message_passing(graph, node_features):
    # 通过平均所有节点特征创建全局上下文
    global_context = torch.mean(node_features, dim=0)

    # 初始化输出特征
    output_features = torch.zeros_like(node_features)

    for node in graph.nodes():
        # 获取局部邻域消息
        neighbors = graph.get_neighbors(node)
        local_messages = [message_function(node_features[nbr])
                          for nbr in neighbors]

        # 添加全局上下文作为额外消息
        global_message = message_function(global_context)
        all_messages = local_messages + [global_message]

        # 聚合所有消息（包括全局上下文）
        aggregated = sum_aggregation(torch.stack(all_messages))
        output_features[node] = update_function(node_features[node], aggregated)

    return output_features
```

## PyTorch Geometric 实现

在PyTorch Geometric（PyG）中实现消息传递因其内置的消息传递神经网络（MPNN）接口而变得简化：

```python
import torch
from torch_geometric.nn import MessagePassing
from torch.nn import Linear

class CustomGNN(MessagePassing):
    def __init__(self, in_channels, out_channels):
        # 'add' 指定聚合方法（求和）
        super(CustomGNN, self).__init__(aggr='add')

        # 节点特征变换
        self.lin = Linear(in_channels, out_channels)

        # 边特征变换
        self.edge_lin = Linear(2, out_channels)

    def forward(self, x, edge_index, edge_attr):
        # 变换节点特征
        x = self.lin(x)

        # 开始消息传递
        return self.propagate(edge_index, x=x,
                              edge_attr=edge_attr)

    def message(self, x_j, edge_attr):
        # 消息函数变换源节点特征
        # 和边特征（edge_attr）
        edge_features = self.edge_lin(edge_attr)
        # 组合节点和边特征
        return x_j + edge_features

    def update(self, aggr_out, x):
        # 更新函数将节点特征与聚合的消息组合
        return aggr_out + x
```

这个PyG实现自动处理消息传递的复杂簿记工作。它高效地管理索引选择、消息计算和聚合，使研究人员能够专注于设计消息、聚合和更新函数。

消息传递框架的灵活性允许针对特定图类型和任务进行众多变体。通过自定义消息函数、聚合策略和更新函数，从业者可以设计出能够有效学习各种图结构的图神经网络——从稀疏的生物网络到密集的社交图，从具有多种边类型的知识图谱到随时间演变的时序图。

在实践中，实现有效的消息传递需要在模型表达能力和计算效率之间取得平衡。具有复杂消息函数的深层图神经网络架构可以捕获复杂的图模式，但也面临诸如过平滑（节点表示随深度增加而变得越来越相似）和计算开销等挑战。跳过连接、残差连接和层归一化等技术

## 节点、边与图级别任务

图神经网络（GNNs）通过在三个不同层级——节点、边和整个图——上进行操作，擅长处理相互连接的数据结构。本节探讨GNNs如何应对这些层级上的多样化预测任务——从对网络中单个节点进行分类，到预测完整图结构的属性。我们将审视每种任务类型的问题表述、评估方法和实现考量，为将GNNs应用于现实场景提供实用指导。理解这些任务类别对于在从社交网络分析到分子属性预测等应用中有效部署GNNs至关重要，因为每种任务都需要特定的架构选择和评估策略以实现最佳性能。

处理图结构数据为机器学习从业者带来了独特的挑战和机遇。传统的机器学习方法侧重于独立的数据点，而基于图的方法则利用关系信息来增强预测能力。GNNs主要在三个层级上运作：节点级任务预测单个顶点的属性，边级任务关注节点对之间的关系，图级任务则对整个图结构进行预测。

节点分类是GNNs最常见的应用之一。在此任务中，我们的目标是根据节点的特征及其在图结构中的位置为其分配标签。例如，在引文网络中，我们可能将研究论文分类到不同的主题领域。节点分类通常遵循半监督学习范式，其中只有一小部分节点具有已知标签。

半监督节点分类在训练过程中同时利用标记和未标记数据。模型通过消息传递从标记和未标记的邻居聚合信息来学习节点表示。当标记数据稀缺时，这种方法尤其强大，因为它能有效地通过图结构传播标签信息。

考虑一个使用PyTorch Geometric实现半监督节点分类的简单示例：

```python
import torch
import torch.nn.functional as F
from torch_geometric.nn import GCNConv
from torch_geometric.datasets import Cora

# Load the Cora dataset
dataset = Cora(root='/tmp/Cora')
data = dataset[0]

# Define a simple GCN model
class GCN(torch.nn.Module):
    def __init__(self, in_channels, hidden_channels,
                 out_channels):
        super(GCN, self).__init__()
        self.conv1 = GCNConv(in_channels, hidden_channels)
        self.conv2 = GCNConv(hidden_channels, out_channels)

    def forward(self, x, edge_index):
        # First message passing layer
        x = self.conv1(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, p=0.5, training=self.training)

        # Second message passing layer
        x = self.conv2(x, edge_index)

        return x

# Initialize model
model = GCN(in_channels=dataset.num_features,
            hidden_channels=16,
            out_channels=dataset.num_classes)

# Define optimizer
optimizer = torch.optim.Adam(model.parameters(), lr=0.01,
                             weight_decay=5e-4)

# Training loop
def train():
    model.train()
    optimizer.zero_grad()
    # Forward pass - only using training nodes
    out = model(data.x, data.edge_index)
    # Compute loss only on training nodes
    loss = F.cross_entropy(out[data.train_mask],
                           data.y[data.train_mask])
    loss.backward()
    optimizer.step()
    return loss
```

在此示例中，我们使用图卷积网络（GCN）架构对Cora引文网络中的节点进行分类。该模型处理节点特征和图结构以进行预测。重要的是，损失函数仅考虑训练掩码中的节点，但消息传递则在整个图上进行。

节点回归任务遵循类似的结构，但预测的是连续值而非离散类别。例如，在交通网络中，我们可能预测不同交叉路口的预期拥堵水平。模型架构基本保持不变，主要区别在于损失函数（通常是均方误差）以及最后一层没有softmax激活函数。

你是否考虑过图结构可能如何影响节点级任务的性能？在聚合过程中，拥有许多连接的节点会接收更多信息，与连接较少的节点相比，这可能导致更好的表示。

链接预测任务将我们的焦点从节点转移到边。在此，我们旨在预测两个节点之间是否存在或将会形成边。这具有广泛的应用，从推荐系统（“谁可能成为朋友？”）到药物发现（“哪些蛋白质可能相互作用？”）。

链接预测的标准方法涉及学习节点嵌入，然后使用一个函数基于这些嵌入对潜在边进行评分。常见的评分函数包括点积、余弦相似度或作为神经网络实现的更复杂函数。

这是一个典型的链接预测实现：
