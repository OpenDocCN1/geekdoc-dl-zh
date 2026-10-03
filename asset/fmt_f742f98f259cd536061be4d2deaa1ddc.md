
# 基于度数的邻居采样

```python
def degree_based_sampling(edge_index, num_samples,
                        high_degree_preference=True):
    """
    Sample neighbors based on node degrees.
    
    Args:
        edge_index: Tensor of shape [2, num_edges] containing the
                    edge list
        num_samples: Number of neighbors to sample per node
        high_degree_preference: If True, sample high-degree nodes
                                with higher probability
                                If False, sample low-degree nodes
                                with higher probability
    
    Returns:
        Sampled edge_index
    """
    device = edge_index.device
    
    # Compute node degrees
    node_degrees = torch.bincount(edge_index[1])
    
    # Create neighbors list for each node
    row, col = edge_index
    max_node_idx = max(edge_index[0].max().item(),
                       edge_index[1].max().item())
    node_neighbors = [[] for _ in range(max_node_idx + 1)]
    
    for i in range(edge_index.shape[1]):
        source = row[i].item()
        target = col[i].item()
        node_neighbors[source].append(target)
    
    # Sample neighbors based on degrees
    sampled_row, sampled_col = [], []
    for node, neighbors in enumerate(node_neighbors):
        if len(neighbors) == 0:
            continue
        
        # Get degree-based weights for neighbors
        neighbor_degrees = [node_degrees[n].item() if n < len(node_degrees) else 0 for n in neighbors]

        if not high_degree_preference:
            # Invert weights to prefer low-degree nodes
            max_degree = max(neighbor_degrees) if neighbor_degrees else 1
            neighbor_degrees = [max_degree - d + 1 for d in neighbor_degrees]  # +1 to avoid zero weights

        # Sample neighbors
        if len(neighbors) <= num_samples:
            sampled_neighbors = neighbors
        else:
            sampled_neighbors = random.choices(neighbors, weights=neighbor_degrees, k=num_samples)

        sampled_row.extend([node] * len(sampled_neighbors))
        sampled_col.extend(sampled_neighbors)

    sampled_edge_index = torch.tensor([sampled_row, sampled_col], device=device)
    return sampled_edge_index
```

# 时间采样

在随时间演变的动态图中，我们可能希望优先考虑最近的交互。时间采样为较新的边赋予更高的采样概率。这在推荐系统、社交网络以及其他最近交互可能更相关的应用中特别有用：

```python
def temporal_sampling(edge_index, edge_timestamps, num_samples, time_decay=0.1):
    """
    Sample neighbors with preference for more recent interactions.

    Args:
        edge_index: Tensor of shape [2, num_edges] containing the edge list
        edge_timestamps: Tensor of shape [num_edges] with timestamps for each edge
        num_samples: Number of neighbors to sample per node
        time_decay: Decay factor for older edges (higher means stronger recency bias)

    Returns:
        Sampled edge_index
    """
    device = edge_index.device
    num_nodes = edge_index[0].max().item() + 1

    # Normalize timestamps to [0, 1] range
    if edge_timestamps.min() != edge_timestamps.max():
        norm_timestamps = (edge_timestamps - edge_timestamps.min()) / (edge_timestamps.max() - edge_timestamps.min())
    else:
        norm_timestamps = torch.zeros_like(edge_timestamps)

    # Calculate recency weights: newer edges get higher weights
    recency_weights = torch.exp(time_decay * norm_timestamps)

    # Group edges by source node
    row, col = edge_index
    node_neighbors = [[] for _ in range(num_nodes)]
    node_weights = [[] for _ in range(num_nodes)]

    for i in range(len(row)):
        source = row[i].item()
        target = col[i].item()
        weight = recency_weights[i].item()
        
        node_neighbors[source].append(target)
        node_weights[source].append(weight)

    # Sample neighbors based on recency weights
    sampled_row, sampled_col = [], []
    for node, (neighbors, weights) in enumerate(zip(node_neighbors, node_weights)):
        if len(neighbors) == 0:
            continue
        
        # Sample neighbors
        if len(neighbors) <= num_samples:
            sampled_neighbors = neighbors
        else:
            sampled_neighbors = random.choices(neighbors, weights=weights, k=num_samples)
        
        sampled_row.extend([node] * len(sampled_neighbors))
        sampled_col.extend(sampled_neighbors)

    sampled_edge_index = torch.tensor([sampled_row, sampled_col],
                                    device=device)
    return sampled_edge_index
```

# 逐层采样

在实现具有多层的图神经网络时，我们需要考虑多跳邻域采样。朴素的方法是在每一层独立采样邻居，但这可能导致不连通的子图。逐层采样确保我们通过计算图保持连通的路径：

```python
def layer_wise_sampling(edge_index, num_samples_per_layer,
                        num_layers):
    """
    Perform layer-wise neighborhood sampling for multi-layer GNNs.
    
    Args:
        edge_index: Tensor of shape [2, num_edges] containing the
                    edge list
        num_samples_per_layer: List containing number of samples
                               for each layer
        num_layers: Number of GNN layers
    
    Returns:
        List of sampled edge_indices for each layer
    """
    device = edge_index.device
    sampled_edge_indices = []
    
    # Create adjacency list representation for efficient neighbor
    # access
    adj_list = {}
    row, col = edge_index
    for i in range(edge_index.shape[1]):
        source = row[i].item()
        target = col[i].item()
        if source not in adj_list:
            adj_list[source] = []
        adj_list[source].append(target)
    
    # Get all nodes in the final layer (typically target nodes for
    # the task)
    # For this example, we'll just use all unique nodes
    target_nodes = torch.unique(edge_index[0]).tolist()
    
    # Work backwards from the target nodes
    current_nodes = set(target_nodes)
```

## 邻居采样算法

```python
for layer in range(num_layers, 0, -1):
    layer_sources = []
    layer_targets = []

    # Number of neighbors to sample at this layer
    num_samples = num_samples_per_layer[layer-1]

    # For each node in the current frontier
    for node in current_nodes:
        # Get its neighbors
        if node not in adj_list:
            continue

        neighbors = adj_list[node]

        # Sample neighbors
        if len(neighbors) <= num_samples:
            sampled_neighbors = neighbors
        else:
            sampled_neighbors = random.sample(neighbors, num_samples)

        # Add sampled edges
        layer_sources.extend([node] * len(sampled_neighbors))
        layer_targets.extend(sampled_neighbors)

    # Create edge index for this layer
    layer_edge_index = torch.tensor([layer_sources, layer_targets], device=device)
    sampled_edge_indices.insert(0, layer_edge_index)  # Insert at front to maintain layer order

    # Update frontier for next layer
    current_nodes = set(layer_targets)

return sampled_edge_indices
```

# 有放回与无放回采样

邻居采样中的一个重要考虑是采用有放回还是无放回采样。有放回采样可能导致邻居重复，这可能会浪费计算资源，但能确保邻域大小固定。无放回采样避免了重复，但对于连接较少的节点，可能导致邻域较小。

## 处理不同大小的邻域

我们如何处理具有不同邻域大小的节点？一种方法是设置最大邻域大小，并用虚拟节点或自环填充较小的邻域。另一种方法是根据实际邻居数量对聚合输出进行归一化。
