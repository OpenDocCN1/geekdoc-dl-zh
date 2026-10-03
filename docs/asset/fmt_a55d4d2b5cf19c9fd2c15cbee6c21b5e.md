
# 物理系统中的图表示

## 引言

这段代码创建了一个水分子的简单图表示，其中氧原子和氢原子作为节点，共价键作为边。每个节点和边都包含与物理系统相关的额外属性。

你是否考虑过邻接矩阵如何提供图连通性的紧凑数学表示？邻接矩阵是基于图的计算的基础，特别是在深度学习应用中。对于一个有`n`个节点的图，邻接矩阵`A`是一个`n×n`的矩阵，其中如果存在一条连接节点`i`到节点`j`的边，则`A[i,j] = 1`，否则为`0`。

```python
import numpy as np

##### Generate the adjacency matrix for the water molecule

def create_adjacency_matrix(graph):
    nodes = list(graph.nodes())
    n = len(nodes)
    node_to_idx = {node: i for i, node in enumerate(nodes)}
    adj_matrix = np.zeros((n, n))
    for edge in graph.edges():
        i, j = node_to_idx[edge[0]], node_to_idx[edge[1]]
        adj_matrix[i, j] = 1
        adj_matrix[j, i] = 1  # For undirected graphs
    return adj_matrix, nodes

adj_matrix, node_list = create_adjacency_matrix(water_molecule)
print("Nodes:", node_list)
print("Adjacency Matrix:")
print(adj_matrix)
```

## 图的基本类型

物理系统可以根据相互作用的性质表示为有向图或无向图。在无向图中，边没有方向，意味着对称关系（如共价键）。有向图的边具有特定方向，表示不对称关系，如能量流或力的方向。

加权图通过为边赋值增加了另一个维度，代表相互作用强度、距离或能量值。这些权重对于准确建模相互作用大小很重要的物理系统至关重要。

```python
##### Create a weighted graph for a spring-mass system
spring_system = nx.Graph()

###### Add masses as nodes
spring_system.add_node(1, mass=1.0, position=(0, 0))
spring_system.add_node(2, mass=1.5, position=(1, 0))
spring_system.add_node(3, mass=2.0, position=(2, 0))

###### 添加弹簧作为带权重的边（权重代表弹簧常数）
spring_system.add_edge(1, 2, spring_constant=5.0, rest_length=1.0)
spring_system.add_edge(2, 3, spring_constant=7.0, rest_length=1.0)

###### 提取边权重用于可视化
edge_weights = [spring_system[u][v]['spring_constant'] for u, v in spring_system.edges()]

###### 可视化带权重的图
plt.figure(figsize=(8, 4))
pos = {1: (0, 0), 2: (1, 0), 3: (2, 0)}  # 将节点排成一条线
nx.draw(spring_system, pos, with_labels=True, node_color='lightgreen', node_size=800, font_weight='bold')
labels = nx.get_edge_attributes(spring_system, 'spring_constant')
nx.draw_networkx_edge_labels(spring_system, pos, edge_labels=labels)
plt.title("弹簧-质量系统的加权图")
plt.show()
```

## 从物理数据构建图

从物理数据构建图需要深思熟虑地考虑哪些实体应成为节点，哪些关系应成为边。这个过程通常需要领域知识来识别最相关的组件及其关系。

对于具有几何意义的空间系统，空间图会包含坐标信息。这在材料科学等应用中尤为重要，因为晶体结构会形成规则的晶格：

```python
##### 创建一个二维晶格结构（类似晶体）

def create_lattice_graph(n, m, lattice_constant=1.0):
    """创建一个n×m的晶格图，节点位于网格点上。"""
    lattice = nx.Graph()

    # 添加带有位置的节点
    for i in range(n):
        for j in range(m):
            node_id = i * m + j
            lattice.add_node(node_id, position=(i * lattice_constant, j * lattice_constant))

    # 添加相邻节点之间的边
    for i in range(n):
        for j in range(m):
            node_id = i * m + j
            # 连接到右侧邻居
            if j < m - 1:
                lattice.add_edge(node_id, node_id + 1, bond_length=lattice_constant)
            # 连接到下方邻居
            if i < n - 1:
                lattice.add_edge(node_id, node_id + m, bond_length=lattice_constant)

    return lattice

crystal_lattice = create_lattice_graph(5, 5)
```

```python
positions = nx.get_node_attributes(crystal_lattice, 'position')
plt.figure(figsize=(8, 8))
nx.draw(crystal_lattice, positions, node_size=300,
        node_color='skyblue',
        with_labels=True, font_weight='bold')
plt.title("二维晶体晶格图")
plt.show()
```

## 时序图

你将如何调整这种方法来表示随时间演变的系统？时序图将图的概念扩展到包含时间依赖的相互作用，这对于动态物理系统至关重要。一种方法是在不同时间点创建一系列图快照，或者将时间作为图结构中的一个额外维度。

```python
##### 模拟一个具有随时间演变边的动态系统

def create_temporal_graph(timesteps, nodes):
    """创建一个表示系统演化的图集合。"""
    temporal_graphs = []
    for t in range(timesteps):
        G = nx.Graph()
        # 添加所有节点
        for i in range(nodes):
            G.add_node(i, time=t)
        # 添加时间依赖的边（简化的模型，其中连通性随时间变化）
        for i in range(nodes):
            for j in range(i+1, nodes):
                # 简单规则：如果(i+j+t)是偶数，则连接节点
                if (i + j + t) % 2 == 0:
                    G.add_edge(i, j,
                               weight=np.sin(t*0.1 + i*j*0.05))
        temporal_graphs.append(G)
    return temporal_graphs

###### 创建并可视化一个简单的时序图
dynamic_system = create_temporal_graph(timesteps=5, nodes=6)

###### 绘制前三个时间步
fig, axes = plt.subplots(1, 3, figsize=(15, 5))
for t in range(3):
    G = dynamic_system[t]
    pos = nx.circular_layout(G)
    ax = axes[t]
    # 获取边权重用于设置宽度
    edge_weights = [abs(G[u][v]['weight'])*3 for u, v in G.edges()]
    nx.draw(G, pos, ax=ax, with_labels=True,
            node_color='lightcoral',
            node_size=500, font_weight='bold',
            width=edge_weights)
    ax.set_title(f"时间步 {t}")
plt.tight_layout()
plt.show()
```

## 多层图与多类型图

更复杂的物理系统可能需要多层图或多类型图。多层图包含相同节点之间的多种类型关系，而多类型图则包含不同类型的节点和边。这些高级结构可以表示具有多样化相互作用类型或多尺度物理的系统。

```python
##### 为具有不同相互作用类型的物理系统创建一个多层图

def create_multilayer_physical_graph(n_nodes):
    """创建一个具有不同物理相互作用的多层图。"""
    # 创建不同层的图
    electronic_layer = nx.Graph()
    mechanical_layer = nx.Graph()
    thermal_layer = nx.Graph()

    # 向所有层添加节点
    for i in range(n_nodes):
        electronic_layer.add_node(i)
        mechanical_layer.add_node(i)
        thermal_layer.add_node(i)

    # 在每一层添加具有不同物理特性的边
    # 电子相互作用（简化为随机连接）
    for i in range(n_nodes):
        for j in range(i+1, n_nodes):
            if np.random.random() < 0.3:
                electronic_layer.add_edge(i, j,
                                          conductivity=np.random.random())

    # 力学相互作用（最近邻）
    for i in range(n_nodes-1):
        mechanical_layer.add_edge(i, i+1,
                                  spring_constant=5.0 + np.random.random())

    # 热相互作用（基于距离权重的密集连接）
    for i in range(n_nodes):
        for j in range(i+1, n_nodes):
            distance = abs(i - j)
            thermal_layer.add_edge(i, j,
                                   thermal_conductivity=1.0/distance)

    return {
        'electronic': electronic_layer,
        'mechanical': mechanical_layer,
        'thermal': thermal_layer
    }

###### 创建并可视化一个多层物理图
physical_layers = create_multilayer_physical_graph(8)

###### 绘制每一层
fig, axes = plt.subplots(1, 3, figsize=(18, 6))
for i, (layer_name, G) in enumerate(physical_layers.items()):
    pos = nx.circular_layout(G)
    ax = axes[i]
    if layer_name == 'electronic':
        edge_attr = 'conductivity'
        color = 'blue'
    elif layer_name == 'mechanical':
        edge_attr = 'spring_constant'
        color = 'green'
    else:
        edge_attr = 'thermal_conductivity'
        color = 'red'

    # 获取边属性用于设置宽度
    if G.edges:
        edge_weights = [G[u][v][edge_attr]*2 for u, v in G.edges()]
    else:
        edge_weights = []

    nx.draw(G, pos, ax=ax, with_labels=True,
            node_color=f'light{color}',
            edge_color=color, node_size=500,
            font_weight='bold', width=edge_weights)
    ax.set_title(f"{layer_name.capitalize()} 层")
plt.tight_layout()
plt.show()
```

## 预处理与可视化

在将机器学习算法应用于图结构数据之前，预处理和归一化是必不可少的。常见的预处理步骤包括归一化节点特征、缩放边权重以及处理缺失连接。这些步骤确保了数值稳定性并改善了模型收敛性。

图可视化是理解和调试图表示的重要工具。虽然简单的图可以使用`NetworkX`和`Matplotlib`等库进行可视化，但复杂的物理系统可能需要专门的可视化技术：

```python
##### 使用plotly对三维分子图进行高级可视化

import plotly.graph_objects as go
import numpy as np

def visualize_3d_molecular_graph(G):
    # 提取三维位置
    pos = nx.get_node_attributes(G, 'position')

    # 节点轨迹
    node_x = []
    node_y = []
    node_z = []
    node_text = []
    node_size = []
    node_color = []

    for node, position in pos.items():
        node_x.append(position[0])
        node_y.append(position[1])
        node_z.append(position[2])
        element = G.nodes[node]['element']
        node_text.append(f"{node}: {element}")

        # 根据元素设置大小和颜色
        if element == 'Hydrogen':
            node_size.append(15)
            node_color.append('white')
        elif element == 'Oxygen':
            node_size.append(25)
            node_color.append('red')
        elif element == 'Carbon':
            node_size.append(20)
            node_color.append('black')
        else:
            node_size.append(18)
            node_color.append('green')

    # 边轨迹
    edge_x = []
    edge_y = []
    edge_z = []
    for edge in G.edges():
        x0, y0, z0 = pos[edge[0]]
```
