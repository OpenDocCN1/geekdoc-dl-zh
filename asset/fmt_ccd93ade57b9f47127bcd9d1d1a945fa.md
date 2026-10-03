
# 归纳模型评估与邻域采样

## 归纳模型的评估

```python
# 归纳模型的评估
model.eval()
with torch.no_grad():
    # 为未见过的节点创建测试加载器
    test_loader = NeighborLoader(
        data,
        num_neighbors=[10, 10],
        batch_size=64,
        input_nodes=data.test_mask,
    )

    total_correct = 0
    total_examples = 0

    for batch in test_loader:
        out = model(batch.x, batch.edge_index)
        pred = out[:batch.batch_size].argmax(dim=1)
        total_correct += (pred == batch.y[:batch.batch_size]).sum().item()
        total_examples += batch.batch_size

    test_acc = total_correct / total_examples
    print(f"Test accuracy on unseen nodes: {test_acc:.4f}")
```

交叉验证方法也有所不同。在转导设置中，我们通常使用随机节点划分，确保所有节点都保持在同一个图中。对于归纳学习，我们可以采用更多样化的验证策略，例如在全新的图上进行测试，或模拟随时间推移添加新节点。

对于时变图，我们可以实现时间验证：

```python
# 归纳模型的时间验证
def temporal_validation(model, data, timestamps, num_splits=5):
    # 按时间戳对节点排序
    sorted_indices = torch.argsort(timestamps)
    split_size = len(sorted_indices) // num_splits

    results = []

    for i in range(1, num_splits):
        # 在较早的节点上训练，在较晚的节点上测试
        train_idx = sorted_indices[:i * split_size]
        test_idx = sorted_indices[i * split_size:(i+1) * split_size]

        # 在较早的节点上训练模型
        train_loader = NeighborLoader(
            data, num_neighbors=[10, 10], batch_size=64,
            input_nodes=train_idx
        )
        # 在此处训练模型...

        # 在较晚的节点上评估
        test_loader = NeighborLoader(
            data, num_neighbors=[10, 10], batch_size=64,
            input_nodes=test_idx
        )
        # 在此处评估模型...

        results.append(test_acc)

    return results
```

在实现这些模型时，会出现几个实际差异。归纳模型通常需要仔细的邻域采样策略，以平衡计算效率和模型性能。它们也受益于能够有效总结邻域信息的高级聚合函数。

部署考虑因素也存在显著差异。转导模型在图结构发生变化时需要重新训练，这限制了它们在动态环境中的适用性。归纳模型可以作为独立的推理引擎部署，根据新节点的特征和局部邻域对其进行处理。

对于大规模应用，归纳学习成为唯一可行的方法。考虑一个拥有数百万产品和用户、每小时都在变化的推荐系统。归纳模型可以处理新产品和用户而无需重新训练，而转导模型则需要不断更新。

弥合这些范式的一种方法涉及迁移学习。我们可以在一个大型图上使用归纳学习预训练模型，然后在特定目标图上对其进行微调：

```python
# 从预训练的归纳模型进行迁移学习
pretrained_model = InductiveGraphSAGE(in_channels,
    hidden_channels, embedding_dim)
# 加载预训练权重
pretrained_model.load_state_dict(torch.load('pretrained_sage.pth'))

# 创建新的任务特定头
class TransferModel(torch.nn.Module):
    def __init__(self, pretrained_model, embedding_dim,
                 out_channels):
        super().__init__()
        self.pretrained = pretrained_model
        # 冻结预训练权重
        for param in self.pretrained.parameters():
            param.requires_grad = False
        self.classifier = torch.nn.Linear(embedding_dim, out_channels)

    def forward(self, x, edge_index):
        embeddings = self.pretrained(x, edge_index)
        return self.classifier(embeddings)

# 初始化迁移模型
transfer_model = TransferModel(pretrained_model, embedding_dim, dataset.num_classes)
# 在目标任务上微调
```

最终，选择归纳学习还是转导学习取决于你的具体应用需求。如果你处理的是一个所有节点都已知的静态图，转导学习可能更简单、更有效。然而，对于大多数图随时间演变的现实世界应用，归纳学习提供了实际部署所需的灵活性和可扩展性。

## 邻域采样算法

邻域采样算法构成了可扩展图神经网络的基石，使这些强大的模型能够处理包含数十亿节点和边的海量图。没有有效的采样技术，GNN 在大多数现实世界应用中将面临计算不可行的问题。这些算法在聚合阶段有策略地选择邻居子集，在保持模型性能的同时显著降低了计算开销。你选择的采样方法直接影响训练速度、内存使用和模型准确性。在本节中，我们将探讨各种邻域采样技术，从基本的均匀随机采样到复杂的基于重要性的策略，审视它们的实现、权衡以及针对不同图场景的最佳实践。

邻域采样作为一种关键技术应运而生，旨在克服 GNN 中的“邻域爆炸”问题。考虑一个拥有 100 个一阶邻居的节点，每个邻居又有 100 个自己的邻居。当聚合 2 跳信息时，我们需要处理 100 × 100 = 10,000 个节点！这种指数级增长使得在大型图上对深度 GNN 进行全邻域处理变得不切实际。通过在每一层采样固定数量的邻居，我们创建了一个计算预算，无论图的密度或大小如何，该预算都保持一致。

### 均匀随机采样

邻域采样最简单的方法是均匀随机采样。在这种方法中，我们为每个节点随机选择固定数量的邻居，而不考虑任何节点属性。这种技术实现简单且计算高效。让我们看看如何在 PyTorch Geometric 中实现均匀采样：

```python
def uniform_sample_neighbors(edge_index, num_samples):
    """
    为每个节点均匀采样固定数量的邻居。

    Args:
        edge_index: 形状为 [2, num_edges] 的张量，包含边列表
        num_samples: 每个节点要采样的邻居数量

    Returns:
        采样后的 edge_index
    """
    device = edge_index.device
    num_nodes = edge_index[0].max().item() + 1

    # 为每个节点创建邻居列表
    row, col = edge_index
    node_neighbors = [[] for _ in range(num_nodes)]
    for i in range(len(row)):
        node_neighbors[row[i].item()].append(col[i].item())

    # 采样邻居
    sampled_row, sampled_col = [], []
    for node, neighbors in enumerate(node_neighbors):
        if len(neighbors) == 0:
            continue

        # 如果邻居数量少于 num_samples，则进行有放回采样
        if len(neighbors) < num_samples:
            sampled_neighbors = random.choices(neighbors,
                                               k=num_samples)
        else:
            # 否则进行无放回采样
            sampled_neighbors = random.sample(neighbors,
                                              num_samples)

        sampled_row.extend([node] * len(sampled_neighbors))
        sampled_col.extend(sampled_neighbors)

    sampled_edge_index = torch.tensor([sampled_row, sampled_col],
                                      device=device)
    return sampled_edge_index
```

### 基于重要性的采样

虽然均匀采样很简单，但它平等对待所有邻居，这并不总是最优的。如果对于某个任务，某些邻居比其他邻居更重要呢？这就是基于重要性的采样发挥作用的地方。重要性采样根据某些标准为邻居分配权重，并按这些权重的比例进行采样。

一个常见的标准是边权重。在许多现实世界的图中，边具有表示关系强度的关联权重。我们可以按与这些权重成比例的概率采样邻居：

```python
def importance_sample_neighbors(edge_index, edge_weight,
                               num_samples):
    """
    基于边权重采样邻居。

    Args:
        edge_index: 形状为 [2, num_edges] 的张量，包含边列表
        edge_weight: 形状为 [num_edges] 的张量，包含边权重
        num_samples: 每个节点要采样的邻居数量

    Returns:
        采样后的 edge_index
    """
    device = edge_index.device
    num_nodes = edge_index[0].max().item() + 1

    # 为每个节点创建邻居和权重字典
    row, col = edge_index
    node_neighbors = [[] for _ in range(num_nodes)]
    node_weights = [[] for _ in range(num_nodes)]

    for i in range(len(row)):
        source = row[i].item()
        target = col[i].item()
        weight = edge_weight[i].item()

        node_neighbors[source].append(target)
        node_weights[source].append(weight)

    # 基于权重采样邻居
    sampled_row, sampled_col = [], []
    for node, (neighbors, weights) in enumerate(zip(node_neighbors, node_weights)):
        if len(neighbors) == 0:
            continue

        # 将权重归一化为概率
        total_weight = sum(weights)
        if total_weight > 0:
            probs = [w/total_weight for w in weights]
        else:
            probs = None  # 如果所有权重为零，则使用均匀采样

        # 采样邻居
        if len(neighbors) <= num_samples:
            # 如果邻居数量少于 num_samples，则全部采用
            sampled_neighbors = neighbors
        else:
            # 基于归一化权重进行采样
            sampled_neighbors = random.choices(neighbors, weights=probs, k=num_samples)

        sampled_row.extend([node] * len(sampled_neighbors))
        sampled_col.extend(sampled_neighbors)

    sampled_edge_index = torch.tensor([sampled_row, sampled_col], device=device)
    return sampled_edge_index
```

### 基于度的采样

你是否考虑过网络拓扑本身如何能为更好的采样策略提供信息？基于度的采样根据邻居的度（连接数）来选择它们。这种方法在无标度网络中尤其有效，因为高度节点通常携带更多信息。

我们可以通过首先计算节点度，然后将其用作采样权重来实现基于度的采样：
