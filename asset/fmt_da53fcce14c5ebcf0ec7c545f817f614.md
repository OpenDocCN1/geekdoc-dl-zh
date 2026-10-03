
```
for orig, recon in zip(original_graphs,
                       reconstructed_graphs):
    # 节点重建（假设节点集相同）
    correct_nodes = sum(1 for n in orig.nodes() if n in
                        recon.nodes())
    node_acc += correct_nodes / orig.number_of_nodes() if
                orig.number_of_nodes() > 0 else 1
    # 边重建
    orig_edges = set(orig.edges())
    recon_edges = set(recon.edges())
    true_pos = len(orig_edges.intersection(recon_edges))
    precision = true_pos / len(recon_edges) if recon_edges
                else 1
    recall = true_pos / len(orig_edges) if orig_edges else
             1
    if precision + recall > 0:
        edge_acc += 2 * (precision * recall) / (precision
                                               + recall)  # F1 分数
    else:
        edge_acc += 0
return node_acc / len(original_graphs), edge_acc /
       len(original_graphs)
```

在实际评估生成模型时，计算效率变得很重要。我们应该同时衡量生成所需的时间以及随图规模变化的扩展行为：

```python
import time

def measure_generation_efficiency(model, num_samples,
                                graph_sizes):
    """
    测量不同图规模下的生成时间。
    """
    results = {}
    for size in graph_sizes:
        start_time = time.time()
        # 生成指定规模的图
        generated = model.generate(num_samples=num_samples,
                                  graph_size=size)
        end_time = time.time()
        avg_time = (end_time - start_time) / num_samples
        results[size] = avg_time
    return results
```

为了进行全面评估，我们通常将多个度量组合成一个评估流程：

```python
def evaluate_generative_model(model, training_data,
                             num_samples=1000):
    """
    对图生成模型进行综合评估。
    """
    # 生成样本
    generated_graphs = model.generate(num_samples=num_samples)
    # 结构相似性
    degree_dist_similarity = \
        compare_degree_distributions(training_data, generated_graphs)
    # 统计特性
    real_stats = [compute_graph_statistics(g) for g in
                  training_data]
```

## 动态与时间图网络

### 时间图表示

时间图通过捕捉关系和属性随时间演变的过程，为传统图结构增加了一个关键维度。与仅提供连接单一快照的静态图不同，时间图跟踪交互发生的时间、持续时长以及网络结构如何随时间变化。这一时间维度对于从金融欺诈检测（可疑交易模式随时间浮现）到社交网络分析（关系动态揭示重要行为洞察）等应用都至关重要。时间图使我们能够建模信息扩散、影响力传播和时间依赖性等动态过程，而这些是静态表示根本无法捕捉的。在本节中，我们将探讨使用`Python`处理时间图数据的基本概念、表示方法和实用技术，为你提供有效建模现实世界动态网络系统的工具。

时间为图带来了根本性改变我们表示、处理和分析网络数据方式的关键维度。时间图主要有两种类型：离散型和连续型。离散时间图在特定时间间隔表示网络变化，而连续时间图则实时跟踪变化的发生。这两种方法的选择取决于数据的性质和分析目标。

在离散时间图建模中，我们将时间划分为不同的快照，每个快照代表图在特定时刻的状态。当变化以固定间隔发生，或者我们关注的是特定时间点的网络状态而非每次变化的确切时间时，这种方法非常适用。例如，分析每日社交媒体互动时，可以为每一天创建一个快照。

```python
import networkx as nx
import matplotlib.pyplot as plt

# Create a series of graph snapshots
G_t1 = nx.Graph()
G_t1.add_edges_from([(1, 2), (2, 3)])
G_t2 = nx.Graph()
G_t2.add_edges_from([(1, 2), (2, 3), (3, 4)])
G_t3 = nx.Graph()
G_t3.add_edges_from([(1, 2), (2, 3), (3, 4), (4, 1)])

# Store snapshots in a list
temporal_snapshots = [G_t1, G_t2, G_t3]

# Access a specific snapshot
snapshot_at_t2 = temporal_snapshots[1]  # Second snapshot
```

这种基于快照的表示方法简单直接，但如果需要大量快照，可能会消耗大量内存。同时，它也难以捕捉发生在快照之间的事件。你是否考虑过快照间隔的选择会如何影响你的分析结果？

另一方面，连续时间图建模则记录每次变化的精确时间戳。当时间点很重要时，例如在通信网络或金融交易系统中，这种方法特别有用。我们通常不存储完整的图快照，而是维护一个带时间戳的事件或交互列表。

```python
# Edge list with timestamps: (source, target, timestamp)
temporal_edges = [
    (1, 2, "2023-01-01 08:30:00"),
    (2, 3, "2023-01-01 09:15:00"),
    (3, 4, "2023-01-01 10:45:00"),
    (4, 1, "2023-01-01 14:20:00"),
    (2, 4, "2023-01-01 16:05:00")
]

# Convert timestamps to datetime objects for easier processing
from datetime import datetime
temporal_edges_processed = [
    (src, dst, datetime.strptime(time, "%Y-%m-%d %H:%M:%S"))
    for src, dst, time in temporal_edges
]
```

这种基于事件的表示方法在时间信息上更紧凑、更精确，但在任意时间点构建完整的图快照需要额外的处理。

对于更复杂的时间关系，边本身可能具有时间属性。一条边可能只在特定时间段内存在，或者其属性可能随时间变化。我们可以使用时间区间或多个带时间戳的边来表示这种情况。

```python
# Edges with time intervals: (source, target, start_time, end_time)
interval_edges = [
    (1, 2, "2023-01-01", "2023-01-15"),  # Connection active for 15 days
    (2, 3, "2023-01-05", "2023-01-20"),
    (3, 4, "2023-01-10", "2023-01-25")
]

# Edges with changing weights over time: (source, target, timestamp, weight)
weighted_temporal_edges = [
    (1, 2, "2023-01-01", 0.5),
    (1, 2, "2023-01-02", 0.7),
    (1, 2, "2023-01-03", 0.3)
]
```

时间图中的节点也可以具有随时间变化的属性。例如，用户在社交网络中的活动水平或物联网网络中传感器的读数会随时间变化。跟踪这些变化为理解网络动态提供了宝贵的上下文信息。

```python
# Node features evolving over time: (node_id, timestamp, feature_dict)
temporal_node_features = [
    (1, "2023-01-01", {"activity": 0.3, "status": "online"}),
    (1, "2023-01-02", {"activity": 0.7, "status": "online"}),
    (1, "2023-01-03", {"activity": 0.1, "status": "offline"}),
    (2, "2023-01-01", {"activity": 0.5, "status": "online"}),
    (2, "2023-01-02", {"activity": 0.2, "status": "offline"})
]
```

对于你特定的图生成任务，哪些类型的基准数据集最为合适？标准基准数据集对于比较不同研究工作的模型性能至关重要。对于分子生成，`QM9`、`ZINC`和`ChEMBL`等数据集被广泛使用。对于社交网络，`Cora`、`Citeseer`以及各种斯坦福网络分析项目（`SNAP`）数据集提供了真实的测试环境。

在比较不同的生成模型时，标准化的评估协议有助于确保公平的评估：

```python
def compare_models(models, training_data, test_data):
    """
    Compare multiple generative models using standardized metrics.
    """
    results = {}
    for model_name, model in models.items():
        print(f"Evaluating {model_name}...")
        # Train model if needed
        if hasattr(model, 'train'):
            model.train(training_data)
        # Run comprehensive evaluation
        model_results = evaluate_generative_model(model, test_data)
        results[model_name] = model_results
    # Create comparison visualizations
    visualize_model_comparison(results)
    return results

def visualize_model_comparison(results):
    """
    Visualize comparison between models on key metrics.
    """
    import matplotlib.pyplot as plt
    metrics = ['degree_distribution_similarity', 'validity_rate', 'diversity', 'novelty']
    model_names = list(results.keys())
    fig, axes = plt.subplots(len(metrics), 1, figsize=(10, 3*len(metrics)))
    for i, metric in enumerate(metrics):
        values = [results[model][metric] if isinstance(results[model][metric], (int, float)) else np.mean(list(results[model][metric].values())) for model in model_names]
        axes[i].bar(model_names, values)
        axes[i].set_title(f'Comparison on {metric.replace("_", " ").title()}')
        axes[i].set_ylabel('Score')
    plt.tight_layout()
    plt.show()
```

生成模型评估的最佳实践包括使用多个互补指标、在多样化的数据集上进行测试，以及通过固定随机种子和标准化评估程序确保可重复性。同样重要的是，在报告均值时，要同时报告置信区间或标准差，尤其是在处理随机生成过程时。

总之，评估图生成模型需要一种多维度的方法，以应对图结构数据的独特挑战。通过结合结构相似性、有效性、多样性、新颖性和计算效率等指标，从业者可以全面了解模型性能。评估框架应根据具体应用领域量身定制，同时保持与其他研究的可比性。随着图生成模型的不断进步，稳健的评估方法对于衡量进展和指导这一快速发展领域的进一步开发仍然至关重要。

```python
gen_stats = [compute_graph_statistics(g) for g in generated_graphs]

# Validity (domain-specific)
if hasattr(model, 'is_molecular'):
    validity_rate, valid_mols = assess_molecular_validity(generated_graphs)
else:
    validity_rate = 1.0  # Non-molecular graphs are always "valid"

# Diversity
diversity = graph_diversity(generated_graphs[:100], graph_edit_distance)  # Sample for efficiency

# Novelty
novelty_scores = [novelty_score(g, training_data, graph_edit_distance)
                  for g in generated_graphs[:50]]  # Sample for efficiency
avg_novelty = sum(novelty_scores) / len(novelty_scores)

# Efficiency
generation_time = measure_generation_efficiency(
    model, 10, [10, 50, 100])  # Test with different graph sizes

return {
    'degree_distribution_similarity': degree_dist_similarity,
    'real_stats_mean': {k: np.mean([s[k] for s in real_stats if k in s]) for k in real_stats[0]},
    'gen_stats_mean': {k: np.mean([s[k] for s in gen_stats if k in s]) for k in gen_stats[0]},
    'validity_rate': validity_rate,
    'diversity': diversity,
    'novelty': avg_novelty,
    'generation_efficiency': generation_time
}
```

处理时序图时，专用数据结构有助于管理额外的复杂性。`DyNetx`库扩展了`NetworkX`以支持动态网络，而`PyTorch Geometric Temporal`和`Deep Graph Library`（`DGL`）则为时序图神经网络提供支持。

```python
# 使用DyNetx处理动态图
```
