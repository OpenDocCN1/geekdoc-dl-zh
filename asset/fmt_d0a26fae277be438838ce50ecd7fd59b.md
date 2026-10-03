
# 图Transformer与交叉注意力机制

## 引言

`def forward(self, x, edge_index, spatial_matrix, edge_attr=None):`

```python
# 应用带有残差连接的注意力
h = x + self.attn(self.norm1(x), edge_index, spatial_matrix, edge_attr)

# 应用带有残差连接的前馈网络
h = h + self.ffn(self.norm2(h))

return h
```

`Graphormer`注意力机制通过空间和边编码引入结构偏置，解决了将`Transformer`适配到图数据时面临的关键挑战之一。

图`Transformer`为图数据带来了强大的注意力机制，使模型能够捕获传统`GNN`可能遗漏的复杂模式和长程依赖关系。通过专门为图结构设计位置编码、注意力机制和`Transformer`模块，这些模型拓展了图表示学习的可能性边界。

在为你的应用实现图`Transformer`时，请权衡计算复杂度和模型表达能力之间的关系。对于较大的图，可能需要采用稀疏或分层注意力方法以保持效率。你是否考虑过哪种结构编码方法最适合你的特定图数据？选择通常取决于图的属性和下游任务。

该领域持续快速发展，新的变体不断解决可扩展性和结构感知注意力等挑战。通过理解图`Transformer`背后的核心原理，你将能更好地利用这些强大的模型并为其发展做出贡献。

## 用于拓扑集成的交叉注意力

交叉注意力机制代表了图神经网络的重要进步，它使得节点特征与图拓扑之间能够进行更复杂的交互。与专注于单一信息类型的标准注意力不同，交叉注意力允许模型通过在图数据的不同方面之间创建有意义的关系来整合它们。这种方法在处理节点属性与结构信息之间的相互作用对准确预测至关重要的复杂图时尤其有价值。交叉注意力还便于集成边特征，并使模型能够关注不同的图视图或抽象层次。如果实现得当，这些机制可以显著提升模型性能，同时为多样化的图应用提供更强的可解释性和灵活性。

图神经网络中的交叉注意力通过在图内不同信息类型之间创建显式关系来运作。传统的图注意力关注节点到节点的关系，而交叉注意力扩展了这一概念，允许在不同特征空间或结构元素之间进行注意力计算。其基本原理涉及计算两组不同实体之间的注意力分数——例如，在节点特征和拓扑结构之间。

考虑一个场景：节点的特征需要通过图的结构属性进行上下文化。我们可以实现一个交叉注意力机制，在更新节点表示时对不同拓扑模式的重要性进行加权：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class CrossAttentionLayer(nn.Module):
    def __init__(self, node_dim, topo_dim, output_dim):
        super(CrossAttentionLayer, self).__init__()
        # 用于查询、键、值的投影
        self.query_proj = nn.Linear(node_dim, output_dim)
        self.key_proj = nn.Linear(topo_dim, output_dim)
        self.value_proj = nn.Linear(topo_dim, output_dim)
        self.sqrt_dim = output_dim ** 0.5

    def forward(self, node_features, topo_features):
        # 将输入投影为查询、键、值
        queries = self.query_proj(node_features)  # 来自节点特征
        keys = self.key_proj(topo_features)       # 来自拓扑特征
        values = self.value_proj(topo_features)   # 来自拓扑特征

        # 计算注意力分数
        attention_scores = torch.matmul(queries, keys.transpose(-2, -1)) / self.sqrt_dim
        attention_weights = F.softmax(attention_scores, dim=-1)

        # 将注意力权重应用于值
        output = torch.matmul(attention_weights, values)
        return output, attention_weights
```

此实现允许节点特征关注拓扑特征。注意力权重指示了哪些拓扑方面对每个节点最为相关。你是否思考过这与在单一特征类型上进行自注意力有何不同？

边特征是许多图应用的另一个关键方面，可以通过交叉注意力集成获益。在现实世界的图中，边通常包含有价值的信息（如关系类型，交互强度或时序数据）应影响节点间的信息流动方式。

让我们创建一个通过交叉注意力整合边特征的机制：

```python
class EdgeAwareAttention(nn.Module):
    def __init__(self, node_dim, edge_dim,
                 output_dim, heads=1):
        super(EdgeAwareAttention, self).__init__()
        self.heads = heads
        self.head_dim = output_dim // heads

        # 节点投影
        self.node_query = nn.Linear(node_dim,
                                   output_dim)
        self.node_key = nn.Linear(node_dim,
                                 output_dim)
        self.node_value = nn.Linear(node_dim,
                                   output_dim)

        # 用于注意力调制的边投影
        self.edge_proj = nn.Linear(edge_dim, heads)
        self.output_proj = nn.Linear(output_dim,
                                    output_dim)

    def forward(self, node_feats, edge_index,
                edge_feats):
        N = node_feats.size(0)  # 节点数量

        # 投影节点特征
        q = self.node_query(node_feats).view(N,
                                            self.heads, self.head_dim)
        k = self.node_key(node_feats).view(N,
                                          self.heads, self.head_dim)
        v = self.node_value(node_feats).view(N, self.heads, self.head_dim)

        # 获取连接的节点对
        src, dst = edge_index

        # 计算连接节点间的基础注意力分数
        q_dst = q[dst]  # 形状: [E, heads, head_dim]
        k_src = k[src]  # 形状: [E, heads, head_dim]

        # 逐元素乘积计算注意力分数
        attention_scores = (q_dst * k_src).sum(dim=-1)  # 形状: [E, heads]

        # 使用边特征调制注意力
        edge_attn = self.edge_proj(edge_feats).view(-1, self.heads)  # 形状: [E, heads]
        attention_scores = attention_scores * edge_attn

        # 转换为稀疏格式并归一化
        # （简化版 - 实际实现会使用稀疏操作）
        output = self._aggregate_neighbors(src, dst, attention_scores, v, N)
        return self.output_proj(output)

    def _aggregate_neighbors(self, src, dst, scores, values, num_nodes):
        # 简化的聚合 - 实际实现会使用scatter操作
        # 这是实际稀疏聚合逻辑的占位符
        pass
```

该模型允许边特征直接影响节点间的注意力机制。边特征调制了基于节点特征计算的基础注意力分数，从而创建了一个更丰富、具有上下文感知能力的消息传递方案。

当处理同一图的不同视图时，交叉注意力变得尤为强大。不同视图可能代表图在不同粒度级别上的表示，或捕捉关系的不同方面。例如，一个分子可以被视为原子图，也可以被视为官能团图。

考虑以下跨视图注意力的实现：

```python
class CrossViewAttention(nn.Module):
    def __init__(self, view1_dim, view2_dim,
                 output_dim):
        super(CrossViewAttention, self).__init__()
        self.view1_proj = nn.Linear(view1_dim,
                                    output_dim)
        self.view2_proj = nn.Linear(view2_dim,
                                    output_dim)
        self.attention = nn.Sequential(
            nn.Linear(output_dim * 2, output_dim),
            nn.ReLU(),
            nn.Linear(output_dim, 1)
        )

    def forward(self, view1_feats, view2_feats, view_mapping):
        """
        view1_feats: 来自第一个图视图的特征
        view2_feats: 来自第二个图视图的特征
        view_mapping: 视图1和视图2中实体之间的映射
        """
        # 投影两个视图的特征
        view1_proj = self.view1_proj(view1_feats)
        view2_proj = self.view2_proj(view2_feats)

        # 对于视图1中的每个实体，从视图2中收集相关实体
        src, dst = view_mapping  # src: 视图1中的索引, dst: 视图2中的索引
        outputs = []

        for i in range(len(view1_feats)):
            # 在视图2中找到所有相关实体
            related_indices = dst[src == i]
            if len(related_indices) == 0:
                outputs.append(view1_proj[i])
                continue

            # 获取相关实体的特征
            related_feats = view2_proj[related_indices]

            # 与当前实体特征拼接以进行注意力计算
            entity_feats = view1_proj[i].expand(len(related_indices), -1)
            concat_feats = torch.cat([entity_feats, related_feats], dim=1)

            # 计算注意力分数
            attention_scores = self.attention(concat_feats).squeeze(-1)
            attention_weights = F.softmax(attention_scores, dim=0)

            # 视图2特征的加权和
            context = (related_feats *
                       attention_weights.unsqueeze(-1)).sum(dim=0)

            # 与原始特征结合
            outputs.append(view1_proj[i] + context)

        return torch.stack(outputs)
```

该机制允许一个视图中的实体关注另一个视图中的相关实体，从而创建一个整合了两个视角信息的表示。这种方法如何帮助解决那些需要多层抽象的问题？

多模态注意力将交叉注意力扩展到整合与图结构完全不同的数据类型。例如，将节点的文本描述与其在引用网络中的结构位置相结合：

```python
class MultiModalGraphAttention(nn.Module):
    def __init__(self, graph_dim, text_dim,
                 hidden_dim):
        super(MultiModalGraphAttention,
              self).__init__()
        # 图和文本特征的投影
        self.graph_proj = nn.Linear(graph_dim, hidden_dim)
        self.text_proj = nn.Linear(text_dim, hidden_dim)

        # 跨模态注意力
        self.cross_attention = nn.MultiheadAttention(
            embed_dim=hidden_dim,
            num_heads=4,
            batch_first=True
        )
        self.output_layer = nn.Linear(hidden_dim * 2, hidden_dim)

    def forward(self, graph_feats, text_feats):
        # 将特征投影到公共空间
        graph_h = self.graph_proj(graph_feats)
        text_h = self.text_proj(text_feats)

        # 交叉注意力：图特征关注文本特征
        attn_output, attn_weights = self.cross_attention(
            query=graph_h,
            key=text_h,
            value=text_h
        )

        # 将原始图特征与注意力输出拼接
        combined = torch.cat([graph_h, attn_output], dim=-1)

        # 最终投影
        output = self.output_layer(combined)
        return output, attn_weights
```

该模型允许图特征关注文本特征，从而创建融合了结构和语义信息的表示。这种方法对于知识图谱、带有用户资料的社交网络或带有论文摘要的引用网络等应用特别有价值。

拓扑感知注意力权重通过将图结构显式地融入注意力机制，将交叉注意力更进一步。让我们实现一个基于节点特征和节点间拓扑距离计算注意力的模型：

```python
import networkx as nx
import numpy as np

class TopologyAwareAttention(nn.Module):
    def __init__(self, feature_dim, max_distance=5):
        super(TopologyAwareAttention, self).__init__()
        self.max_distance = max_distance

        # 距离嵌入
```
