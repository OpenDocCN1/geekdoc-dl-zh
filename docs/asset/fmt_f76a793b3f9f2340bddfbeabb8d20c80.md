
# 图数据结构与表示

## 边列表表示

```python
# 无向图的边列表表示
# 格式：(源节点，目标节点，[权重])
edge_list = [
    (0, 1, 2.5), (0, 3, 1.2), (0, 4, 3.7),
    (1, 2, 4.1),
    (2, 3, 2.8), (2, 4, 1.9),
    (3, 4, 3.3)
]
```

```python
# 我们可以在需要时将边列表转换为邻接矩阵
def edge_list_to_adj_matrix(edge_list, num_nodes, directed=False):
    adj = np.zeros((num_nodes, num_nodes))
    for edge in edge_list:
        i, j = edge[0], edge[1]
        weight = edge[2] if len(edge) > 2 else 1
        adj[i, j] = weight
        if not directed:
            adj[j, i] = weight  # 为无向图添加反向边
    return adj
```

边列表的优势在于对于稀疏图来说空间效率极高，只需要`O(|E|)`的空间，其中`|E|`是边的数量。它们还使得添加边属性或元数据变得容易。

```python
# 带有额外属性（权重、类型、时间戳）的边列表
edge_list_with_attributes = [
    (0, 1, {"weight": 2.5, "type": "friend", "timestamp": 1623452789}),
    (0, 3, {"weight": 1.2, "type": "colleague", "timestamp": 1623452800}),
    (0, 4, {"weight": 3.7, "type": "family", "timestamp": 1623452900}),
    # 更多边...
]
```

```python
# 我们可以在需要时提取特定属性
def get_edge_attribute(edge_list, source, target, attribute):
    for edge in edge_list:
        if edge[0] == source and edge[1] == target:
            return edge[2].get(attribute)
    return None
```

为了进行高效的边查找操作，边列表可以用额外的数据结构进行增强。一种常见的方法是使用字典或哈希映射来实现常数时间的边查找。

```python
# 创建边查找字典
edge_dict = {}
for edge in edge_list:
    source, target = edge[0], edge[1]
    weight = edge[2] if len(edge) > 2 else 1

    # 对于无向图，存储两个方向
    if source not in edge_dict:
        edge_dict[source] = {}
    edge_dict[source][target] = weight

    # 为无向图添加反向边
    if target not in edge_dict:
        edge_dict[target] = {}
    edge_dict[target][source] = weight

# 现在我们可以在 O(1) 时间内检查一条边是否存在
def has_edge(source, target):
    return source in edge_dict and target in edge_dict[source]

# 并在 O(1) 时间内获取权重
def get_weight(source, target):
    if has_edge(source, target):
        return edge_dict[source][target]
    return None
```

## 邻接矩阵与图运算

理解图表示是图学习的基础。正确的表示可以显著减少计算时间和内存使用，特别是对于大规模图应用程序。随着图的规模和复杂性增长，请考虑从邻接矩阵等简单表示过渡到更复杂的稀疏格式或专门的图库。

在实践中，你通常会根据特定操作的需要在不同表示之间进行转换。对于大型图，你可能需要结合多种策略：使用稀疏表示以提高存储效率，使用采样技术来减小图的大小，以及使用分布式计算来处理超出单机能力的任务。

实现图神经网络时，表示的选择变得更加关键，因为它不仅影响内存使用，还影响构成`GNN`计算核心的消息传递操作的效率。通过为你的特定图结构和任务需求选择合适的表示，你可以构建更高效、可扩展的基于图的应用程序。

```python
import torch
from torch_geometric.data import Data

# 从边列表创建PyTorch Geometric图
def create_pytorch_geometric_graph(edge_list,
                                   node_features=None):
    """将边列表转换为PyTorch Geometric Data对象"""
    # 提取唯一节点
    nodes = set()
    for u, v in edge_list:
        nodes.add(u)
        nodes.add(v)
    n_nodes = len(nodes)

    # 创建边索引张量 (2 x num_edges)
    edge_index = torch.tensor([[u, v] for u, v in
                               edge_list], dtype=torch.long).t()

    # 如果未提供节点特征，则创建随机节点特征
    if node_features is None:
        node_features = torch.randn(n_nodes, 10)  # 每个节点10个随机特征

    # 创建PyG Data对象
    data = Data(x=node_features, edge_index=edge_index)
    return data
```

我们如何利用这些表示来高效处理不同类型的图操作？邻接矩阵上的矩阵运算能够实现强大的图算法。例如，对邻接矩阵进行幂运算可以揭示节点之间的路径数量。

```python
# A^k 中的 (i,j) 项给出了从节点 i 到 j 的长度为 k 的路径数量
# A^2 显示了 2 跳连接
paths_of_length_2 = np.matmul(adj_matrix, adj_matrix)
print("节点间 2 跳路径的数量：")
print(paths_of_length_2)

# A^3 显示了 3 跳连接
paths_of_length_3 = np.matmul(paths_of_length_2, adj_matrix)
print("\n节点间 3 跳路径的数量：")
print(paths_of_length_3)
```

邻接矩阵的特征值分解提供了对图结构的洞察，是谱图理论和许多图神经网络模型的基础。

```python
# 邻接矩阵的特征值分解
eigenvalues, eigenvectors = np.linalg.eig(adj_matrix)

# 对特征值和对应的特征向量进行排序
idx = eigenvalues.argsort()[::-1]
eigenvalues = eigenvalues[idx]
eigenvectors = eigenvectors[:, idx]

print("邻接矩阵的特征值：", eigenvalues)
```

拉普拉斯矩阵是从邻接矩阵导出的另一个重要矩阵。它定义为`L = D - A`，其中`D`是度矩阵（一个对角矩阵，其中`D[i,i]`是节点`i`的度），`A`是邻接矩阵。

```python
# 计算度矩阵
degrees = np.sum(adj_matrix, axis=1)
degree_matrix = np.diag(degrees)

# 计算拉普拉斯矩阵
laplacian_matrix = degree_matrix - adj_matrix

# 归一化拉普拉斯矩阵：L_norm = D^(-1/2) L D^(-1/2)
# 首先，计算 D^(-1/2)
degree_matrix_inv_sqrt = np.diag(1.0 / np.sqrt(degrees + 1e-10))  # 添加一个小值以避免除以零

# 然后计算归一化拉普拉斯矩阵
normalized_laplacian = degree_matrix_inv_sqrt @ laplacian_matrix @ degree_matrix_inv_sqrt

print("拉普拉斯矩阵：")
print(laplacian_matrix)
print("\n归一化拉普拉斯矩阵：")
print(normalized_laplacian)
```

归一化邻接矩阵在图神经网络中经常使用，特别是在`GCN`（图卷积网络）等模型中。归一化有助于防止数值不稳定和梯度爆炸/消失问题。

```python
# 计算归一化邻接矩阵：Ã = D^(-1/2) A D^(-1/2)
normalized_adj = degree_matrix_inv_sqrt @ adj_matrix @ degree_matrix_inv_sqrt

# 在 GCN 中，通常会添加自环：Ã = D^(-1/2) (A + I) D^(-1/2)
adj_with_self_loops = adj_matrix + np.eye(adj_matrix.shape[0])
degrees_with_self_loops = np.sum(adj_with_self_loops, axis=1)
degree_matrix_sl_inv_sqrt = np.diag(1.0 / np.sqrt(degrees_with_self_loops))
normalized_adj_with_self_loops = degree_matrix_sl_inv_sqrt @ adj_with_self_loops @ degree_matrix_sl_inv_sqrt

print("归一化邻接矩阵：")
print(normalized_adj)
print("\n带自环的归一化邻接矩阵：")
print(normalized_adj_with_self_loops)
```

## 表示方法的选择

在选择表示方法时，针对不同图规模和密度的实际考虑至关重要。让我们看看何时使用每种方法：

```python
def recommend_representation(num_nodes, num_edges):
    max_edges = num_nodes * (num_nodes - 1) / 2  # 对于无向图
    density = num_edges / max_edges

    if num_nodes < 1000:
        if density > 0.1:
            return "稠密邻接矩阵"
        else:
            return "稀疏邻接矩阵（CSR 格式）"
    elif num_nodes < 10000:
        if density > 0.01:
            return "稀疏邻接矩阵（CSR 格式）"
        else:
            return "带查找字典的边列表"
    else:
        if density > 0.001:
            return "带分块的稀疏邻接矩阵（CSR 格式）"
        else:
            return "带专用索引结构的边列表"

# 示例
print(f"对于一个有 500 个节点和 5000 条边的社交网络：{recommend_representation(500, 5000)}")
print(f"对于一个有 100,000 个节点和 1,000,000 条边的网络图：{recommend_representation(100000, 1000000)}")
```

对于实际应用，我们通常使用经过优化的成熟库来处理这些表示。让我们看看如何使用流行的图操作库`NetworkX`来处理邻接矩阵和边列表：

```python
import networkx as nx

# 从我们的邻接矩阵创建一个图
G = nx.from_numpy_array(weighted_adj_matrix)

# 我们也可以从边列表创建它
G_from_edges = nx.Graph()
for edge in edge_list:
    if len(edge) > 2:
        G_from_edges.add_edge(edge[0], edge[1], weight=edge[2])
    else:
        G_from_edges.add_edge(edge[0], edge[1])

# 在表示之间转换
adj_matrix_from_networkx = nx.to_numpy_array(G)
edge_list_from_networkx = list(G.edges(data=True))

# 检查一些图属性
print(f"节点数量：{G.number_of_nodes()}")
print(f"边数量：{G.number_of_edges()}")
print(f"平均聚类系数：{nx.average_clustering(G)}")
print(f"图密度：{nx.density(G)}")
```

在图神经网络的背景下，表示的选择会影响消息传递的效率。由于其内存效率以及大多数现实世界图的稀疏性，稀疏表示几乎总是首选。

```python
import torch
import torch_geometric as pyg

# 将我们的邻接矩阵转换为 PyTorch Geometric 格式
def adj_to_edge_index(adj_matrix):
    # 获取非零元素的索引
    edge_indices = np.nonzero(adj_matrix)
    # 将它们堆叠以创建 edge_index 张量
    edge_index = torch.tensor(np.vstack(edge_indices), dtype=torch.long)
    # 获取值（对于加权图）
    edge_attr = torch.tensor(adj_matrix[edge_indices], dtype=torch.float)
    return edge_index, edge_attr

edge_index, edge_attr = adj_to_edge_index(weighted_adj_matrix)

# 创建一个 PyG Data 对象
x = torch.randn((weighted_adj_matrix.shape[0], 10))  # 随机节点特征
data = pyg.data.Data(x=x, edge_index=edge_index, edge_attr=edge_attr)

print(f"PyG Data 对象：{data}")
print(f"节点数量：{data.num_nodes}")
print(f"边数量：{data.num_edges}")
print(f"节点特征维度：{data.num_node_features}")
print(f"边特征维度：{data.num_edge_features}")
```

当处理无法放入内存的大型图时，你可能需要更高级的技术。这可以包括对图进行分块、使用核外处理或分布式计算框架。

邻接矩阵和边列表表示构成了图数据结构的基础。理解它们的属性、优势和局限性，能够让你在实现图算法和神经网络时做出明智的决策。通过选择适当的表示并针对你的特定用例优化操作，你可以构建高效、可扩展的图应用程序，有效处理现实世界的数据。

## 图属性与度量

图度量和属性提供了对网络结构的关键洞察，帮助我们理解图数据中的潜在模式、关系和行为。通过分析这些属性，我们可以识别重要节点、检测社区、衡量网络韧性并发现隐藏的结构模式。这种分析构成了有效图神经网络应用的基础，因为我们的模型架构和参数通常取决于我们所处理图数据的内在属性。理解度分布、中心性和聚类等度量有助于从业者设计更有针对性和更高效的基于图的解决方案，无论是用于社交网络分析、分子预测、推荐系统还是交通预测。正确的分析工具可以将不透明的网络结构转化为丰富的可操作见解。

网络分析始于理解度分布——节点间连接的频率。这一基本属性揭示了图的整体连接模式。在许多现实世界的网络中，我们观察到幂律分布，即大多数节点具有很少的连接，而少数枢纽节点具有很多连接。

让我们使用`NetworkX`实现基本的度分布分析：

```python
# 网络分析基础
```
