
```python
import networkx as nx
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

class StreamingGraphVisualizer:
    def __init__(self, streaming_graph, update_interval=500):
        self.streaming_graph = streaming_graph
        self.update_interval = update_interval

        # 初始化绘图
        self.fig, self.ax = plt.subplots(figsize=(10, 8))
        self.G = nx.Graph()
        self.pos = {}  # 节点位置

        # 从初始图状态开始
        for node in streaming_graph.nodes:
            self.G.add_node(node)

        for node, neighbors in streaming_graph.edges.items():
            for neighbor in neighbors:
                if node < neighbor:  # 避免重复添加边
                    self.G.add_edge(node, neighbor)

        # 初始布局
        self.pos = nx.spring_layout(self.G)

        # 创建动画
        self.ani = FuncAnimation(
            self.fig, self._update, interval=self.update_interval)

    def _update(self, frame):
        # 与当前图状态同步
        current_nodes = set(self.streaming_graph.nodes)
        current_edges = {(node, neighbor)
                         for node, neighbors in
                         self.streaming_graph.edges.items()
                         for neighbor in neighbors if node <
                         neighbor}

        # 计算差异
        new_nodes = current_nodes - set(self.G.nodes)
        removed_nodes = set(self.G.nodes) - current_nodes

        current_graph_edges = set(self.G.edges)
        new_edges = current_edges - current_graph_edges
        removed_edges = current_graph_edges - current_edges

        # 更新网络
        for node in removed_nodes:
            self.G.remove_node(node)
            self.pos.pop(node, None)

        for node in new_nodes:
            self.G.add_node(node)
            # 将新节点定位在其邻居附近或随机位置
            if not self.pos:
                self.pos[node] = (0, 0)  # 第一个节点在原点
            else:
                neighbors = self.streaming_graph.edges.get(node, [])
                if neighbors:
                    # 定位在邻居的平均位置附近
                    neighbor_pos = [self.pos.get(n, (0, 0)) for n in neighbors if n in self.pos]
                    if neighbor_pos:
                        avg_x = sum(x for x, y in neighbor_pos) / len(neighbor_pos)
                        avg_y = sum(y for x, y in neighbor_pos) / len(neighbor_pos)
                        self.pos[node] = (avg_x + 0.1, avg_y + 0.1)  # 小偏移
                    else:
                        # 没有邻居有位置信息
                        self.pos[node] = (0, 0)
                else:
                    # 没有邻居，随机定位
                    self.pos[node] = (np.random.rand() * 2 - 1, np.random.rand() * 2 - 1)

        for u, v in removed_edges:
            self.G.remove_edge(u, v)

        for u, v in new_edges:
            self.G.add_edge(u, v)

        # 增量优化布局
        self.pos = nx.spring_layout(self.G, pos=self.pos, iterations=5)

        # 清除并重绘
        self.ax.clear()
        nx.draw_networkx(self.G, pos=self.pos, ax=self.ax, node_size=50, font_size=8)
        self.ax.set_title(f"Streaming Graph: {len(self.G.nodes)} nodes, {len(self.G.edges)} edges")

    def show(self):
        plt.tight_layout()
        plt.show()
```

动态网络监控是流式图处理最重要的应用之一。考虑一个使用图分析实时识别可疑模式的网络入侵检测系统：

```python
class NetworkSecurityMonitor:
    def __init__(self, alert_threshold=0.8):
        self.graph = StreamingGraph()
        self.connection_counts = {}  # Track connections per IP
        self.alert_threshold = alert_threshold
        self.alerts = []

    def process_connection(self, source_ip, target_ip, timestamp):
        # Add to graph
        self.graph.add_edge(source_ip, target_ip)

        # Update connection counts
        self.connection_counts[source_ip] = \
            self.connection_counts.get(source_ip, 0) + 1

        # Check for suspicious patterns
        self._check_for_anomalies(source_ip)

    def _check_for_anomalies(self, ip):
        # Simple anomaly: high degree centrality
        G = nx.Graph()
        for node, neighbors in self.graph.edges.items():
            for neighbor in neighbors:
                G.add_edge(node, neighbor)

        if ip in G:
            degree = G.degree[ip]
            centrality = degree / (len(G) - 1)  # Normalized degree centrality

            if centrality > self.alert_threshold:
                self._generate_alert(ip, "High centrality", centrality)

    def _generate_alert(self, ip, reason, score):
        alert = {
            "timestamp": time.time(),
            "ip": ip,
            "reason": reason,
            "score": score
        }
        self.alerts.append(alert)
        print(f"ALERT: {reason} detected for {ip} (score: {score:.2f})")
```

流式图处理将静态图分析转变为一个动态、响应迅速的系统，能够处理实时数据流。通过实现增量更新、滑动窗口和近似算法，我们可以构建在尊重内存和计算约束的同时保持最新图模型的系统。与流处理框架的集成进一步增强了这些能力，使得在广泛领域内对不断演变的图结构进行监控和分析的真正可扩展解决方案成为可能。

### 近似图算法

当处理包含数百万或数十亿节点和边的海量图时，由于计算和内存限制，精确计算通常变得不切实际甚至不可能。近似图算法通过牺牲完美精度来换取显著的效率提升，提供了一种务实的解决方案。这些技术在保持合理结果质量的同时降低了计算复杂度，使得分析原本难以处理的图问题成为可能。与其将近似视为妥协，不如将其视为数据科学家工具箱中的必备工具，它们使我们能够从精确方法会完全失效的海量网络中提取有意义的见解。在本节中，我们将探讨图处理的实用近似技术、其理论基础以及平衡精度与计算效率的实现策略。

图近似始于理解特定应用所需的精度水平。在社交网络分析中，检测社区可能比金融欺诈检测系统更能容忍近似。关键在于量化近似误差，并确保它们在特定用例的可接受范围内。

采样提供了最简单但最强大的图近似方法之一。我们不是处理整个图，而是处理一个具有代表性的子集。节点采样随机选择一部分节点及其连接的边：

```python
import networkx as nx
import numpy as np

def node_sampling(G, sampling_ratio=0.1):
    """Sample nodes from graph G with given sampling ratio"""
    nodes = list(G.nodes())
    sample_size = int(len(nodes) * sampling_ratio)
    sampled_nodes = np.random.choice(nodes, size=sample_size, replace=False)
    return G.subgraph(sampled_nodes)
```

边采样提供了一种替代方法，在减少图大小的同时保留连接模式：

```python
def edge_sampling(G, sampling_ratio=0.1):
    """Sample edges from graph G with given sampling ratio"""
    edges = list(G.edges())
    sample_size = int(len(edges) * sampling_ratio)
    sampled_edges = np.random.choice(edges, size=sample_size, replace=False)

    # Create a new graph with sampled edges
    H = nx.Graph()
    H.add_edges_from(sampled_edges)
    return H
```

更复杂的技术，如森林火灾采样和雪球采样，能更好地保留图属性。森林火灾采样模拟信息在网络中的传播方式：

```python
def forest_fire_sampling(G, start_node, p_forward=0.3, max_nodes=1000):
    """
    Forest-fire sampling starting from a seed node
    p_forward: probability of following an edge
    """
    sampled_nodes = set([start_node])
    queue = [start_node]

    while queue and len(sampled_nodes) < max_nodes:
        current = queue.pop(0)
        neighbors = list(G.neighbors(current))
        np.random.shuffle(neighbors)

        # Determine number of neighbors to "burn"
        # Geometric distribution with mean p_forward/(1-p_forward)
        to_burn = np.random.geometric(1-p_forward) if neighbors else 0
        to_burn = min(to_burn, len(neighbors))

        for i in range(to_burn):
            if neighbors[i] not in sampled_nodes:
                sampled_nodes.add(neighbors[i])
                queue.append(neighbors[i])

    return G.subgraph(sampled_nodes)
```

你是否考虑过采样可能如何以不同方式影响不同的图指标？虽然像度分布这样的基本属性可能通过简单采样得到合理保留，但更复杂的属性，如社区结构，可能需要专门的采样方法。

图草图则采用不同的方法，创建图属性的紧凑摘要。例如，最小哈希草图可以快速估计节点邻域之间的Jaccard相似度：

```python
def minhash_sketch(G, num_hashes=100):
    """
    Create MinHash sketches of node neighborhoods for quick
    similarity estimation
    """
    import mmh3  # MurmurHash3 for efficient hashing

    max_val = 2**32 - 1
    sketches = {}

    for node in G.nodes():
        # Get node's neighbors as a set
        neighbors = set(G.neighbors(node))

        # Create minhash signature
        signature = []
        for i in range(num_hashes):
            min_hash = max_val
            for neighbor in neighbors:
                # Hash the neighbor ID with the hash function index
                hash_val = mmh3.hash(f"{neighbor}:{i}", signed=False)
                min_hash = min(min_hash, hash_val)
            signature.append(min_hash)

        sketches[node] = signature

    return sketches
```

这些草图可以快速估计邻域相似度。
