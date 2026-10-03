
# 3D网络可视化

```python
# 为节点生成3D位置
G = nx.random_geometric_graph(50, 0.2, dim=3, seed=42)
pos_3d = nx.get_node_attributes(G, 'pos')

# 创建边轨迹
edge_x = []
edge_y = []
edge_z = []
for edge in G.edges():
    x0, y0, z0 = pos_3d[edge[0]]
    x1, y1, z1 = pos_3d[edge[1]]
    edge_x.extend([x0, x1, None])
    edge_y.extend([y0, y1, None])
    edge_z.extend([z0, z1, None])

edge_trace = go.Scatter3d(
    x=edge_x, y=edge_y, z=edge_z,
    line=dict(width=1, color='#888'),
    hoverinfo='none',
    mode='lines')

# 创建节点轨迹
node_x = [pos_3d[node][0] for node in G.nodes()]
node_y = [pos_3d[node][1] for node in G.nodes()]
node_z = [pos_3d[node][2] for node in G.nodes()]

node_trace = go.Scatter3d(
    x=node_x, y=node_y, z=node_z,
    mode='markers',
    marker=dict(
        size=5,
        color=list(range(len(G.nodes()))),
        colorscale='Viridis',
        line=dict(width=1, color='#888')
    ),
    text=[f'Node {i}' for i in G.nodes()],
    hoverinfo='text')

# 创建图形
fig = go.Figure(data=[edge_trace, node_trace])
fig.update_layout(
    title='3D Network Visualization',
    scene=dict(
        xaxis=dict(showbackground=False),
        yaxis=dict(showbackground=False),
        zaxis=dict(showbackground=False)
    ),
    margin=dict(b=20, l=5, r=5, t=40),
    showlegend=False
)

fig.show()
except ImportError:
    print("Plotly is required for 3D visualization.")
```

# 动态图动画

动态图动画可以揭示网络随时间演变的过程，提供关于增长模式、信息流或关系发展的见解。`Matplotlib`的动画函数等工具可以创建图结构变化的时间序列可视化。

```python
import matplotlib.animation as animation

# 创建一个简单的演化图序列
def evolving_graph(steps=10, seed=42):
    """通过添加边生成一系列演化图。"""
    np.random.seed(seed)
    graphs = []
    G = nx.Graph()
    G.add_nodes_from(range(15))
    graphs.append(G.copy())

    possible_edges = list(nx.non_edges(G))
    edge_add_sequence = np.random.choice(len(possible_edges),
                                         min(steps, len(possible_edges)),
                                         replace=False)

    for i in range(steps):
        if i < len(edge_add_sequence):
            edge = possible_edges[edge_add_sequence[i]]
            G.add_edge(*edge)
            graphs.append(G.copy())

    return graphs
```

```python
# 创建动画
graph_series = evolving_graph(15)
pos = nx.spring_layout(graph_series[-1], seed=42)  # 使用最终图进行布局

fig, ax = plt.subplots(figsize=(10, 8))

def update(i):
    ax.clear()
    g = graph_series[i]
    nx.draw(g, pos, ax=ax, node_size=300,
            node_color='lightblue',
            with_labels=True, width=0.8)
    ax.set_title(f"Graph Evolution - Step {i}")
    return ax,

ani = animation.FuncAnimation(fig, update,
                              frames=len(graph_series),
                              interval=1000, blit=False)
plt.close()  # 不要在此处显示动画（在笔记本中会用HTML显示）

# 保存动画（如需要请取消注释）
# ani.save('graph_evolution.gif', writer='pillow', fps=1)
```

# 邻接矩阵热图

邻接矩阵提供了一种替代的可视化方法，对于稠密图或分析连接模式时特别有用。邻接矩阵的热图提供了图结构的不同视角。

```python
# 创建邻接矩阵的热图
A = nx.to_numpy_array(G)
plt.figure(figsize=(10, 8))
plt.imshow(A, cmap='Blues', interpolation='none')
plt.colorbar(label='Connection')
plt.title("Adjacency Matrix Heatmap")
plt.xlabel("Node ID")
plt.ylabel("Node ID")
plt.tight_layout()
plt.show()
```

# 可出版图形

为出版物或演示文稿创建可视化时，生成清晰、可出版的图形非常重要。这通常涉及仔细调整视觉参数并添加适当的图例和注释。

```python
# 创建可出版的图形
plt.figure(figsize=(12, 10))

# 定义用于社区可视化的颜色映射
community_cmap = plt.cm.get_cmap('Set1')
unique_communities = sorted(set(communities.values()))
community_colors = {c:
community_cmap(i/len(unique_communities))
                    for i, c in
enumerate(unique_communities)}
node_colors = [community_colors[communities[n]] for n in
G.nodes()]

# 根据介数中心性计算节点大小
betweenness = nx.betweenness_centrality(G)
node_sizes = [1000 * betweenness[n] + 50 for n in G.nodes()]

# 使用精细样式绘制图
pos = nx.spring_layout(G, seed=42)
edges = nx.draw_networkx_edges(G, pos, alpha=0.3, width=0.8)
nodes = nx.draw_networkx_nodes(G, pos,
node_color=node_colors,
                               node_size=node_sizes,
alpha=0.9)
labels = nx.draw_networkx_labels(G, pos, font_size=8,
font_color='black',
                                font_weight='bold')

# 添加社区图例
legend_patches = [plt.Line2D([0], [0], marker='o',
color='w',
```

# 处理大规模图

处理大型图会带来独特的挑战，这些挑战可能将计算资源推向极限。当处理包含数百万或数十亿节点和边的网络时，标准方法通常会因内存限制和处理瓶颈而失效。本节探讨在实际应用中处理大规模图的实用技术。我们将研究各种策略，包括内存高效的存储方法、压缩技术、分布式处理以及采样方法，这些方法即使在资源有限的情况下也能实现对海量图的分析。对于任何处理社交网络、网络图、生物网络或任何大规模图数据的人来说，这些方法都是必不可少的，因为在这些场景下，传统的处理方法根本行不通。通过正确组合这些技术，你将能够处理和分析那些在计算上原本难以处理的图。

处理大规模图时，第一个挑战通常就是将数据加载到内存中。随着图规模的增大，传统的内存表示方法很快变得不切实际。对于拥有数百万节点的图，即使是稀疏矩阵表示也可能消耗数GB的内存。解决方案通常在于使用更紧凑的数据结构并高效利用磁盘存储。

与密集表示相比，压缩稀疏行格式能显著节省内存。这种格式存储三个数组：值、列索引和行指针。对于大型图，这种方法可以将内存使用量比密集邻接矩阵减少几个数量级。

```python
import numpy as np
import scipy.sparse as sp

# 创建一个大型稀疏邻接矩阵
n = 100000  # 节点数量
edges = [(1, 2), (2, 3), (3, 4), (1000, 2000), (5000, 6000)]
# 示例边

# 创建CSR矩阵
row, col = zip(*edges)
data = np.ones(len(edges))
adj_csr = sp.csr_matrix((data, (row, col)), shape=(n, n))
```

```python
# 内存使用量远小于密集的n×n矩阵
print(f"CSR矩阵大小: {adj_csr.data.nbytes + adj_csr.indptr.nbytes + adj_csr.indices.nbytes} 字节")
print(f"等效的密集矩阵将需要: {n*n*8} 字节")
```

除了基本的稀疏格式，专门的图库还实现了额外的优化。例如，`NetworkX`提供了`DiGraph`和`Graph`类，它们将邻接信息存储为嵌套字典，提供紧凑的表示和快速的边查找。

对于超出可用RAM的图，内存映射文件提供了一种有效的解决方案。这种方法将大部分数据保留在磁盘上，同时允许根据需要将部分数据加载到内存中。`NumPy`库通过其`np.memmap`函数支持内存映射。

```python
import numpy as np
import os

# 为大型图创建内存映射的边列表
n_edges = 10000000
filename = 'large_graph_edges.dat'

# 创建内存映射文件
mm_edges = np.memmap(filename, dtype='int32', mode='w+', shape=(n_edges, 2))

# 写入一些边（在实际场景中，这将是你的数据加载逻辑）
for i in range(min(100, n_edges)):
    mm_edges[i] = [i, i+1]

# 将更改刷新到磁盘
mm_edges.flush()
```

```python
# 稍后，你可以访问文件而无需完全加载它
del mm_edges  # 关闭之前的memmap
mm_edges = np.memmap(filename, dtype='int32', mode='r', shape=(n_edges, 2))
print(f"前几条边: {mm_edges[:5]}")

# 清理
del mm_edges
if os.path.exists(filename):
    os.remove(filename)
```

你是否曾想过像`Facebook`和`Twitter`这样的公司是如何分析它们包含数十亿条边的庞大社交网络的？答案通常涉及图压缩技术。

图压缩方法在保持执行必要计算能力的同时，减少了存储需求。一种简单的方法是利用无向图中的对称性，只存储邻接矩阵的上三角或下三角部分。对于有向图，则需要更复杂的技术。

标签传播和社区检测可以发挥双重作用——既是分析工具，也是压缩机制。通过识别图中的社区，我们可以在更高的抽象层次上表示图，将社区作为“超级节点”，社区间的连接作为边。

```python
import networkx as nx
import community as community_louvain

# 生成一个示例图
G = nx.barabasi_albert_graph(1000, 5)

# 使用Louvain方法检测社区
partition = community_louvain.best_partition(G)
```

```python
# 创建一个压缩图，其中节点是社区
compressed_G = nx.Graph()
for node, community_id in partition.items():
    # 如果社区节点不存在，则添加它们
    if community_id not in compressed_G:
        compressed_G.add_node(community_id)

    # 添加社区之间的边
    for neighbor in G[node]:
        neighbor_community = partition[neighbor]
        if community_id != neighbor_community:
            if compressed_G.has_edge(community_id, neighbor_community):
                # 如果边已存在，则增加权重
                compressed_G[community_id][neighbor_community]['weight'] += 1
            else:
                # 创建权重为1的新边
                compressed_G.add_edge(community_id, neighbor_community, weight=1)

# 比较大小
print(f"原始图: {G.number_of_nodes()} 个节点, {G.number_of_edges()} 条边")
print(f"压缩图: {compressed_G.number_of_nodes()} 个节点, {compressed_G.number_of_edges()} 条边")
```

对于极其庞大的图，分布式存储变得必不可少。像`Apache Spark GraphX`和`GraphFrames`这样的框架支持在计算集群上进行存储和处理。这些系统将图分区到多台机器上，使得分析那些在单台计算机上无法处理的网络成为可能。

这是一个使用`PyGraphistry`的简单示例，它可以通过利用云计算来处理大型图：

```python
import pandas as pd
import graphistry

# 配置Graphistry（你需要一个API密钥）
graphistry.register(api=3, protocol="https",
server="hub.graphistry.com")

# 创建示例边数据
edges = pd.DataFrame({
    'source': range(1000),
    'destination': [(x + 1) % 1000 for x in range(1000)],
    'weight': [x % 10 for x in range(1000)]
})

# 绘制图（通过卸载渲染来处理大型图）
g = graphistry.edges(edges)
# 在notebook中，你可以这样可视化：g.plot()
```

处理大型图时，分块和批处理技术至关重要。我们不必一次性加载和处理整个图，而是可以将其分成可管理的部分。这种方法对于可以局部操作的图算法特别有用，例如节点分类或链接预测。
