
# 异构图注意力网络实现与评估

## 类型加权损失函数

首先，我们定义一个类型加权损失函数，用于在训练过程中对不同节点类型赋予不同的权重：

```python
def type_weighted_loss(predictions, labels, node_types, type_weights=None):
    # Calculate loss with optional type-specific weighting
    if type_weights is None:
        # Default: inverse frequency weighting
        type_counts = {t: sum(node_types == t) for t in set(node_types)}
        total = sum(type_counts.values())
        type_weights = {t: total / (len(type_counts) * c) for t, c in type_counts.items()}

    loss = 0
    for node_type in set(node_types):
        mask = node_types == node_type
        if not any(mask):
            continue
        type_pred = predictions[mask]
        type_labels = labels[mask]
        type_loss = F.cross_entropy(type_pred, type_labels)
        loss += type_weights[node_type] * type_loss

    return loss
```

## 异构图注意力网络（HGAT）实现

接下来，我们使用`DGL`实现一个完整的异构图注意力网络，它提供了高效的稀疏图操作：

```python
import dgl
import dgl.function as fn
import torch.nn.functional as F

class HGATConv(nn.Module):
    def __init__(self, in_feats, out_feats, rel_names,
                 num_heads=1):
        super(HGATConv, self).__init__()
        self.rel_names = rel_names
        self.in_feats = in_feats
        self.out_feats = out_feats
        self.num_heads = num_heads

        # Create weight and attention parameters for each relation
        self.weight_dict = nn.ModuleDict()
        self.attn_src_dict = nn.ParameterDict()
        self.attn_dst_dict = nn.ParameterDict()

        for rel in rel_names:
            self.weight_dict[rel] = nn.Linear(in_feats,
                                              out_feats * num_heads)
            self.attn_src_dict[rel] = nn.Parameter(
                torch.FloatTensor(1, num_heads, out_feats))
            self.attn_dst_dict[rel] = nn.Parameter(
                torch.FloatTensor(1, num_heads, out_feats))

        self.reset_parameters()

    def reset_parameters(self):
        gain = nn.init.calculate_gain('relu')
        for rel in self.rel_names:
            nn.init.xavier_normal_(self.weight_dict[rel].weight,
                gain=gain)
            nn.init.xavier_normal_(self.attn_src_dict[rel],
                gain=gain)
            nn.init.xavier_normal_(self.attn_dst_dict[rel],
                gain=gain)

    def forward(self, g, feat_dict):
        funcs = {}
        result_dict = {ntype: [] for ntype in g.ntypes}

        # For each relation, compute attention scores and
        # aggregate messages
        for srctype, etype, dsttype in g.canonical_etypes:
            if etype not in self.rel_names:
                continue

            rel = etype

            # Transform features
            h_src = self.weight_dict[rel](feat_dict[srctype])
            h_dst = self.weight_dict[rel](feat_dict[dsttype])

            # Reshape for multi-head attention
            h_src = h_src.view(-1, self.num_heads,
                self.out_feats)
            h_dst = h_dst.view(-1, self.num_heads,
                self.out_feats)

            # Compute attention scores
            a_src = (h_src *
                self.attn_src_dict[rel]).sum(dim=-1).unsqueeze(-1)
            a_dst = (h_dst *
                self.attn_dst_dict[rel]).sum(dim=-1).unsqueeze(-1)

            # Store intermediate results in graph
            g.nodes[srctype].data[f'h_{rel}'] = h_src
            g.nodes[srctype].data[f'a_{rel}'] = a_src
            g.nodes[dsttype].data[f'a_{rel}'] = a_dst

            # Define message and reduce functions
            g.apply_edges(
                fn.u_add_v(f'a_{rel}', f'a_{rel}', f'e_{rel}'),
                etype=(srctype, etype, dsttype)
            )

            g.edges[srctype, etype, dsttype].data[f'e_{rel}'] = F.leaky_relu(
                g.edges[srctype, etype, dsttype].data[f'e_{rel}'], 0.2
            )

            # Compute softmax over destination node's neighbors
            g.group_apply_edges(
                fn.softmax(f'e_{rel}', f'a_{rel}'),
                dsttype, dsttype,
                etype=(srctype, etype, dsttype)
            )

            # Message passing with attention weights
            g.update_all(
                fn.u_mul_e(f'h_{rel}', f'a_{rel}', f'm_{rel}'),
                fn.sum(f'm_{rel}', f'h_{rel}'),
                etype=(srctype, etype, dsttype)
            )

            # Store result for this relation
            if f'h_{rel}' in g.nodes[dsttype].data:
                result_dict[dsttype].append(g.nodes[dsttype].data[f'h_{rel}'])

        # Combine results from different relations
        output_dict = {}
        for ntype, h_list in result_dict.items():
            if h_list:
                # Average over all relations
                output_dict[ntype] = torch.mean(torch.stack(h_list), dim=0)
                # Reshape back from multi-head format
                if self.num_heads > 1:
                    output_dict[ntype] = output_dict[ntype].view(
                        -1, self.num_heads * self.out_feats
                    )
            else:
                # If no messages, keep original features
                output_dict[ntype] = self.weight_dict[self.rel_names[0]](feat_dict[ntype])

        return output_dict
```

## 注意力权重可视化

可视化注意力权重对于理解异构图模型正在学习什么至关重要。我们可以创建可视化来突出显示不同节点类型之间注意力的不同模式：

```python
import matplotlib.pyplot as plt
import networkx as nx

def visualize_heterogeneous_attention(g, attention_weights,
    node_types, k=5):
    """Visualize top-k attention weights for each node type"""
    plt.figure(figsize=(15, 10))

    # Create subgraph with top attention edges
    sub_edges = []
    for (src, dst), weight in attention_weights.items():
        if weight >= sorted(attention_weights.values())[-k]:
            sub_edges.append((src, dst, weight))

    # Create networkx graph
    G = nx.DiGraph()
    for src, dst, weight in sub_edges:
        G.add_edge(src, dst, weight=weight)

    # Node colors based on type
    type_colors = {'author': 'red', 'paper': 'blue', 'venue': 'green'}
    node_colors = [type_colors[node_types[n]] for n in G.nodes()]

    # Calculate edge widths based on attention
    edge_widths = [G[u][v]['weight'] * 10 for u, v in G.edges()]

    # Draw graph
    pos = nx.spring_layout(G, seed=42)
    nx.draw_networkx_nodes(G, pos, node_color=node_colors,
        node_size=500)
    nx.draw_networkx_edges(G, pos, width=edge_widths, alpha=0.7,
        edge_color='gray', arrows=True)
    nx.draw_networkx_labels(G, pos)

    # Add legend
    for node_type, color in type_colors.items():
        plt.scatter([], [], c=color, label=node_type)

    plt.legend()

    plt.title("Heterogeneous Graph Attention Visualization")
    plt.axis('off')
    plt.tight_layout()
    plt.show()
```

## 模型性能评估

异构图注意力模型的性能评估需要仔细考虑不同节点类型的指标。例如，在包含作者、论文和会议的引用网络中，会议的分类准确性可能比论文更重要：

```python
def evaluate_heterogeneous_model(model, graph, features, labels,
    node_types, metrics=None):
    """Evaluate model with type-specific metrics"""
    if metrics is None:
        metrics = {
            'accuracy': lambda y_true, y_pred: (y_pred.argmax(1)
                == y_true).float().mean(),
            'f1_score': lambda y_true, y_pred: f1_score(
                y_true.cpu().numpy(),
                y_pred.argmax(1).cpu().numpy(),
                average='macro'
            )
        }

    model.eval()
    with torch.no_grad():
        logits = model(graph, features)

    results = {}
    for node_type in set(node_types):
        type_mask = node_types == node_type
        if not any(type_mask):
            continue

        type_logits = logits[type_mask]
        type_labels = labels[type_mask]

        type_results = {}
        for metric_name, metric_fn in metrics.items():
            type_results[metric_name] = metric_fn(type_labels,
                type_logits)

        results[node_type] = type_results

    # 计算整体结果
    results['overall'] = {}
    for metric_name in metrics:
        weighted_sum = sum(
            results[t][metric_name] * sum(node_types == t)
            for t in results if t != 'overall'
        )
        total = sum(1 for t in node_types if t in results)
        results['overall'][metric_name] = weighted_sum / total

    return results
```

在上述评估函数中，我们为每种节点类型分别计算指标，并通过加权平均得到整体性能。这种评估方式能够更准确地反映模型在不同类型节点上的表现差异。
