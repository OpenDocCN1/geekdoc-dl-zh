
# 图嵌入的预训练与迁移学习

## 加载预训练嵌入

以下代码展示了如何从文件中加载预训练嵌入：

```python
if len(first_line) == 2:  # Header with dimensions
    f.seek(0)  # Reset file pointer if no header

for line in f:
    values = line.strip().split()
    node_id = values[0]
    embedding = np.array(values[1:], dtype=np.float32)

    # Map node IDs if mapping is provided
    if node_mapping and node_id in node_mapping:
        node_id = node_mapping[node_id]

    embeddings[node_id] = embedding

return embeddings
```

```python
# Example usage
pretrained_embeddings = load_pretrained_embeddings("pretrained_node2vec.txt")
```

一旦我们有了预训练嵌入，就需要将它们与我们的目标图对齐。这个对齐过程确保来自源域和目标域的节点被适当映射。映射可以基于节点特征、标识符或结构属性。

## 领域适应

当在具有分布偏移的图之间迁移知识时，领域适应至关重要。一个常见场景涉及来自相关但不同环境的图，例如来自不同国家的社交网络或来自不同物种的蛋白质相互作用网络。我们如何将一个蛋白质相互作用网络上训练的模型有效地适应到另一个具有不同属性的网络上？

让我们为图嵌入实现一个简单的领域适应技术：

```python
import torch.nn.functional as F

class DomainAdaptationGNN(torch.nn.Module):
    def __init__(self, source_model, input_dim, hidden_dim, output_dim):
        super(DomainAdaptationGNN, self).__init__()
        # Freeze source model parameters
        self.source_model = source_model
        for param in self.source_model.parameters():
            param.requires_grad = False

        # Domain adaptation layers
        self.domain_adapter = torch.nn.Sequential(
            torch.nn.Linear(input_dim, hidden_dim),
            torch.nn.ReLU(),
            torch.nn.Linear(hidden_dim, input_dim)
        )

        # Task-specific layers for target domain
        self.task_classifier = torch.nn.Linear(input_dim, output_dim)

    def forward(self, x, edge_index):
        # Apply domain adaptation to input features
        adapted_x = self.domain_adapter(x)

        # Get embeddings from frozen source model
        with torch.no_grad():
            source_embeddings = self.source_model.get_embeddings(adapted_x, edge_index)

        # Apply task-specific classifier
        output = self.task_classifier(source_embeddings)
        return output, source_embeddings
```

## 微调策略

微调策略允许我们在保留有用知识的同时，将预训练的图模型适应到新任务。最简单的方法是解冻并更新所有模型参数，但这可能导致灾难性遗忘。更复杂的方法包括渐进式解冻，即我们逐步允许更新更深层，或使用差异学习率。

以下是为GNN模型实现渐进式解冻的示例：

```python
def progressive_unfreeze(model, num_epochs_per_layer=5, optimizer_cls=torch.optim.Adam):
    # Ensure all layers are initially frozen
    for param in model.parameters():
        param.requires_grad = False

    # Get list of parameter groups, from last to first
    parameter_groups = list(model.children())
    parameter_groups.reverse()

    optimizers = []
    schedules = []

    # Progressively unfreeze layers
    for epoch in range(len(parameter_groups) * num_epochs_per_layer):
        # Determine which layers should be unfrozen
        layer_idx = epoch // num_epochs_per_layer

        # Unfreeze current layer if it's time
        if epoch % num_epochs_per_layer == 0 and layer_idx < len(parameter_groups):
            for param in parameter_groups[layer_idx].parameters():
                param.requires_grad = True

            # Create optimizer for currently unfrozen parameters
            optimizer = optimizer_cls([p for p in model.parameters() if p.requires_grad])
            optimizers.append(optimizer)

            # Create learning rate schedule
            scheduler = torch.optim.lr_scheduler.ReduceLROnPlateau(optimizer)
            schedules.append(scheduler)

    return optimizers, schedules
```

## 跨域迁移学习

当我们在一个域中有大量标记数据，而在另一个域中数据有限时，跨域迁移学习变得特别有价值。例如，从引用网络迁移到社交网络可以帮助提高节点分类或链接预测等任务的性能。

让我们实现一个跨域迁移学习框架：

```python
def cross_domain_transfer(source_graph, target_graph, source_embeddings, gnn_model, num_epochs=100):
    # Create source data
    source_data = Data(
        x=torch.tensor(source_graph.node_features, dtype=torch.float),
        edge_index=torch.tensor(source_graph.edge_list,
                                dtype=torch.long).t().contiguous(),
        y=torch.tensor(source_graph.labels, dtype=torch.long)
    )

    # Create target data
    target_data = Data(
        x=torch.tensor(target_graph.node_features,
                       dtype=torch.float),
        edge_index=torch.tensor(target_graph.edge_list,
                                dtype=torch.long).t().contiguous(),
        y=torch.tensor(target_graph.labels, dtype=torch.long)
    )

    # Pre-train on source domain
    optimizer = torch.optim.Adam(gnn_model.parameters(),
                                 lr=0.01)

    # Pre-training phase
    gnn_model.train()
    for epoch in range(num_epochs // 2):
        optimizer.zero_grad()
        out = gnn_model(source_data.x, source_data.edge_index)
        loss = F.cross_entropy(out[source_data.train_mask],
                               source_data.y[source_data.train_mask])
        loss.backward()
        optimizer.step()

    # Fine-tuning phase
    # Unfreeze only the last layer for initial adaptation
    for name, param in gnn_model.named_parameters():
        if 'last_layer' not in name:
            param.requires_grad = False

    optimizer = torch.optim.Adam(filter(lambda p:
                                        p.requires_grad, gnn_model.parameters()), lr=0.001)

    for epoch in range(num_epochs // 2):
        optimizer.zero_grad()
        out = gnn_model(target_data.x, target_data.edge_index)
        loss = F.cross_entropy(out[target_data.train_mask],
                               target_data.y[target_data.train_mask])
        loss.backward()
        optimizer.step()

    # Evaluate on target domain
    gnn_model.eval()
    with torch.no_grad():
        out = gnn_model(target_data.x, target_data.edge_index)
        pred = out.argmax(dim=1)
        acc = (pred[target_data.test_mask] ==
               target_data.y[target_data.test_mask]).sum().item() / \
              target_data.test_mask.sum().item()

    return gnn_model, acc
```

## 多任务学习

多任务学习提供了另一种强大的方法，我们同时在多个相关任务上训练模型。通过在任务间共享嵌入，模型可以学习到更通用和鲁棒的表示。当任务共享底层图结构但具体目标不同时，这种方法尤其有效。

你是否考虑过多任务学习如何可能使你的特定图分析问题受益？你的任务之间存在哪些可以利用的共享结构？

这是一个多任务GNN的实现：

```python
class MultiTaskGNN(torch.nn.Module):
    def __init__(self, input_dim, hidden_dim, task_dims):
        super(MultiTaskGNN, self).__init__()
        # Shared layers
        self.conv1 = GCN(input_dim, hidden_dim)
        self.conv2 = GCN(hidden_dim, hidden_dim)

        # Task-specific layers
        self.task_heads = torch.nn.ModuleDict({
            task_name: torch.nn.Linear(hidden_dim, task_dim)
            for task_name, task_dim in task_dims.items()
        })

    def forward(self, x, edge_index):
        # Shared embedding
        h = F.relu(self.conv1(x, edge_index))
        h = F.dropout(h, p=0.5, training=self.training)
        h = self.conv2(h, edge_index)
```
