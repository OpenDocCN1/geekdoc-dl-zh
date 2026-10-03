
`self.distance_embedding = nn.Embedding(max_distance + 1, feature_dim)`

# 注意力机制

`self.query = nn.Linear(feature_dim, feature_dim)`

`self.key = nn.Linear(feature_dim, feature_dim)`

`self.value = nn.Linear(feature_dim, feature_dim)`

`self.output_proj = nn.Linear(feature_dim, feature_dim)`

`def forward(self, node_feats, adj_matrix):`

# 计算最短路径距离

`G = nx.from_numpy_array(adj_matrix.cpu().numpy())`

`distances = np.zeros_like(adj_matrix.cpu().numpy())`

# 对于每个节点，计算到所有其他节点的距离

```
for i in range(adj_matrix.shape[0]):
    length = nx.single_source_shortest_path_length(G, i)
    for j, dist in length.items():
        distances[i, j] = min(dist, self.max_distance)
```

# 转换为张量并获取嵌入

`distances = torch.tensor(distances, device=node_feats.device)`

`distance_embeddings = self.distance_embedding(distances.long())`

# 计算查询、键、值

`queries = self.query(node_feats).unsqueeze(1)  # [N, 1, D]`

`keys = self.key(node_feats).unsqueeze(0)  # [1, N, D]`

`values = self.value(node_feats).unsqueeze(0)  # [1, N, D]`

# 将距离信息融入键中

```
keys = keys + distance_embeddings

# 计算注意力分数
scale = node_feats.size(-1) ** 0.5
attention_scores = torch.matmul(queries, keys.transpose(-2, -1)) / scale
attention_weights = F.softmax(attention_scores, dim=-1)

# 应用注意力
output = torch.matmul(attention_weights, values).squeeze(1)
return self.output_proj(output), attention_weights
```

此实现将拓扑距离直接融入注意力机制，使模型能够优先关注拓扑上邻近的节点信息，同时仍保留关注远距离但相关节点的灵活性。

在大型图上实现交叉注意力时，计算效率变得至关重要。一种方法是使用稀疏注意力模式，仅计算重要节点对之间的注意力：

```python
class SparseTopologyAttention(nn.Module):

    def __init__(self, feature_dim, k_neighbors=10):

        super(SparseTopologyAttention, self).__init__()

        self.k_neighbors = k_neighbors

        self.query_proj = nn.Linear(feature_dim, feature_dim)

        self.key_proj = nn.Linear(feature_dim, feature_dim)

        self.value_proj = nn.Linear(feature_dim, feature_dim)

        self.output_proj = nn.Linear(feature_dim, feature_dim)

    def forward(self, x, edge_index):

        # 获取节点特征

        queries = self.query_proj(x)

        keys = self.key_proj(x)

        values = self.value_proj(x)

        # 获取每条边的源节点和目标节点

        src, dst = edge_index

        # 对于每个节点，基于特征相似性找到其前k个邻居

        outputs = []

        for i in range(len(x)):

            # 从edge_index获取所有邻居

            neighbors = dst[src == i].unique()

            if len(neighbors) == 0:

                outputs.append(x[i])

                continue

            # 计算与所有邻居的相似性

            query = queries[i].unsqueeze(0)  # [1, D]

            neighbor_keys = keys[neighbors]  # [N_neighbors, D]

            # 计算注意力分数

            scores = (query @ neighbor_keys.T).squeeze(0)  # [N_neighbors]

            # 如果邻居数量超过k，则选择前k个邻居

            if len(neighbors) > self.k_neighbors:

                topk_indices = torch.topk(scores, self.k_neighbors).indices

                selected_neighbors = neighbors[topk_indices]

                selected_scores = scores[topk_indices]

            else:

                selected_neighbors = neighbors

                selected_scores = scores

            # 归一化分数

            attn_weights = F.softmax(selected_scores, dim=0)

            # 加权聚合

            neighbor_values = values[selected_neighbors]  # [N_selected, D]

            context = (attn_weights.unsqueeze(-1) * neighbor_values).sum(dim=0)  # [D]

            outputs.append(context)

        return self.output_proj(torch.stack(outputs))
```

此实现通过仅考虑每个节点最相关的邻居（基于特征相似性）来降低计算复杂度。稀疏模式是动态确定的，将注意力集中在最有用的地方。

可视化注意力权重可以提供关于模型如何利用拓扑信息的宝贵见解。我们可以创建一个函数来可视化交叉注意力模式：

```python
import matplotlib.pyplot as plt

import networkx as nx

def visualize_cross_attention(G, attention_weights, node_positions=None):

    """

    可视化图上的交叉注意力权重

    参数:

        G: NetworkX图

        attention_weights: 形状为

                           [num_nodes, num_nodes]的张量

        node_positions: 可选的节点位置字典

    """

    plt.figure(figsize=(10, 10))

    # 如果未提供位置，则使用弹簧布局

    if node_positions is None:

        node_positions = nx.spring_layout(G)

    # 获取最大注意力权重用于归一化

    max_weight = attention_weights.max().item()

    # 绘制节点

    nx.draw_networkx_nodes(G, node_positions, node_size=300, alpha=0.8)

    # 绘制边，宽度与注意力权重成比例

    edges = list(G.edges())

    weights = []

    for u, v in edges:

        weight = attention_weights[u, v].item() / max_weight

        weights.append(weight * 5)  # 缩放以提高可见性

    nx.draw_networkx_edges(G, node_positions, edgelist=edges, width=weights, alpha=0.5, edge_color='m', style='solid')

    # 添加节点标签

    nx.draw_networkx_labels(G, node_positions, font_size=12)

    plt.axis('off')

    plt.tight_layout()

    plt.show()
```

此可视化有助于识别模型认为哪些连接是重要的，揭示了仅从拓扑结构可能不明显的模式。对于社交网络与分子图，你期望在注意力权重中看到什么样的模式？

当将交叉注意力机制集成到现有架构中时，我们需要考虑它们如何与其他组件互补。以下是将交叉注意力添加到标准GNN的一种方法：

```python
class CrossAttentionGNN(nn.Module):

    def __init__(self, input_dim, hidden_dim, output_dim, num_layers=2):

        super(CrossAttentionGNN, self).__init__()

        self.node_embedding = nn.Linear(input_dim, hidden_dim)

        # 标准GNN层

        self.conv_layers = nn.ModuleList([

            GCNConv(hidden_dim, hidden_dim) for _ in range(num_layers)

        ])

        # 节点特征与拓扑之间的交叉注意力层

        self.cross_attention = CrossAttentionLayer(

            node_dim=hidden_dim,

            topo_dim=hidden_dim,

            output_dim=hidden_dim

        )

        self.output_layer = nn.Linear(hidden_dim, output_dim)

    def forward(self, x, edge_index):

        # 初始节点嵌入

        h = F.relu(self.node_embedding(x))

        # GNN层

        for conv in self.conv_layers:

            h = F.relu(conv(h, edge_index))

        # 计算拓扑特征（例如，使用节点度、中心性）

        topo_feats = self._compute_topology_features(edge_index, h.size(0))

        # 节点特征与拓扑之间的交叉注意力

        enhanced_h, _ = self.cross_attention(h, topo_feats)

        # 最终预测

        output = self.output_layer(enhanced_h)

        return output

    def _compute_topology_features(self, edge_index, num_nodes):

        # 简单示例：节点度的独热编码

        src, dst = edge_index

        degrees = torch.bincount(dst, minlength=num_nodes)

        max_degree = max(degrees.max().item(), 10)  # 限制在合理值

        # 创建度嵌入

        degree_embeddings = F.one_hot(degrees.clamp(max=max_degree).long(), num_classes=max_degree+1).float()

        # 投影到与节点特征相同的维度

        topo_feats = nn.Linear(max_degree+1, h.size(1))(degree_embeddings)

        return topo_feats
```

此架构将传统的GNN层与显式集成拓扑特征的交叉注意力机制相结合，增强了模型捕捉复杂关系的能力。

对于具有多种节点和边类型的异构图，交叉注意力变得更有价值，因为它允许模型选择性地整合不同实体类型的信息：

```python
class HeteroGraphCrossAttention(nn.Module):

    def __init__(self, node_types, feature_dims, hidden_dim):

        super(HeteroGraphCrossAttention, self).__init__()

        # 每种节点类型的嵌入

        self.node_embeddings = nn.ModuleDict({

            ntype: nn.Linear(dim, hidden_dim)

            for ntype, dim in feature_dims.items()

        })

        # 节点类型之间的交叉注意力

        self.cross_attentions = nn.ModuleDict()

        for src_type in node_types:

            self.cross_attentions[src_type] = \

                nn.ModuleDict({

                    dst_type: \

                        CrossAttentionLayer(hidden_dim, hidden_dim, hidden_dim)

                    for dst_type in node_types if

                    dst_type != src_type

                })

        self.output_layers = nn.ModuleDict({

            ntype: nn.Linear(hidden_dim, hidden_dim)

            for ntype in node_types

        })
```
