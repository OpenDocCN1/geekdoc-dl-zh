
# 事件驱动图处理器

```python
class EventDrivenGraphProcessor:
    def __init__(self, graph, threshold=10):
        self.graph = graph
        self.node_activity = {}  # Tracks activity per node
        self.threshold = threshold
        self.handlers = []  # Event handlers

    def record_activity(self, node_id, activity_score=1):
        if node_id not in self.node_activity:
            self.node_activity[node_id] = 0
        
        self.node_activity[node_id] += activity_score
        
        # Check if threshold exceeded
        if self.node_activity[node_id] >= self.threshold:
            self._trigger_high_activity_event(node_id)

    def _trigger_high_activity_event(self, node_id):
        # Reset counter
        self.node_activity[node_id] = 0
        
        # Notify all handlers
        for handler in self.handlers:
            handler(node_id, self.graph)

    def add_event_handler(self, handler_function):
        self.handlers.append(handler_function)
```

处理大规模流式图时，精确计算指标变得极其昂贵。近似流式算法提供了一种实用的折衷方案，以牺牲完美准确性为代价换取效率的显著提升。这些算法通常提供误差范围的理论保证。

例如，考虑近似计算图中的三角形数量，这是衡量聚类的常用指标：

```python
import random

class TriangleCounter:
    def __init__(self, sampling_rate=0.1):
        self.edges = set()
        self.sampling_rate = sampling_rate
        self.triangle_estimate = 0

    def add_edge(self, u, v):
        edge = tuple(sorted([u, v]))
        if edge in self.edges:
            return  # Edge already exists

        self.edges.add(edge)

        # Use reservoir sampling to estimate triangles
        if random.random() <= self.sampling_rate:
            # Find common neighbors
            u_neighbors = {w for (a, w) in self.edges if a == u}
            v_neighbors = {w for (a, w) in self.edges if a == v}
            common_neighbors = u_neighbors.intersection(v_neighbors)

            # Update the estimate
            triangles_formed = len(common_neighbors)
            self.triangle_estimate += triangles_formed / self.sampling_rate
```

在流式上下文中，内存管理变得至关重要，因为图理论上可能无限增长。内存有界流式算法确保资源使用保持在预定义限制内，无论输入流大小如何。

一种常见的方法是使用草图数据结构，以有界内存维护近似计数或属性。例如，`CountMinSketch` 可以用固定内存跟踪节点度：

```python
import numpy as np

class CountMinSketch:
    def __init__(self, width=1000, depth=5):
        self.width = width
        self.depth = depth
        self.sketch = np.zeros((depth, width), dtype=int)
        self.hash_functions = [
            lambda x: hash(f"{i}:{x}") % width for i in range(depth)
        ]

    def increment(self, item, count=1):
        for i, hash_func in enumerate(self.hash_functions):
```

## 低延迟与高吞吐量处理

在实时应用中，延迟——从更新到达其效果反映在结果中的时间——通常是关键因素。优化低延迟需要仔细的系统设计：

```python
import time
from threading import Thread
from queue import Queue

class LowLatencyGraphProcessor:
    def __init__(self, graph, max_batch_size=100, max_wait_ms=50):
        self.graph = graph
        self.update_queue = Queue()
        self.max_batch_size = max_batch_size
        self.max_wait_ms = max_wait_ms
        self.running = True

        # 启动处理线程
        self.worker = Thread(target=self._process_updates)
        self.worker.daemon = True
        self.worker.start()

    def add_update(self, update_type, data):
        """将更新加入队列以供处理"""
        self.update_queue.put((update_type, data))

    def _process_updates(self):
        """以小批量处理更新以最小化延迟"""
        while self.running:
            batch = []
            start_time = time.time()

            # 收集更新，直到达到批量大小或超时
            while (len(batch) < self.max_batch_size and
                   (time.time() - start_time) * 1000 <
                   self.max_wait_ms):
                try:
                    update = self.update_queue.get(timeout=self.max_wait_ms/1000)
                    batch.append(update)
                except:
                    break

            # 处理该批次
            if batch:
                self._apply_batch_updates(batch)

    def _apply_batch_updates(self, updates):
        """将一批更新应用到图上"""
        for update_type, data in updates:
            if update_type == "add_edge":
                source, target = data
                self.graph.add_edge(source, target)
            elif update_type == "remove_edge":
                source, target = data
                self.graph.remove_edge(source, target)
            # 处理其他更新类型
```

虽然低延迟关注单个更新的处理时间，但吞吐量最大化则关注单位时间内处理的更新总数。对于高吞吐量场景，并行处理变得至关重要：

```python
import concurrent.futures

class HighThroughputProcessor:
    def __init__(self, num_workers=4):
        self.num_workers = num_workers
        self.executor = concurrent.futures.ThreadPoolExecutor(max_workers=num_workers)
        self.partitioned_graphs = [StreamingGraph() for _ in range(num_workers)]

    def add_edge(self, source, target):
        # 确定此边属于哪个分区
        partition = hash(source + target) % self.num_workers

        # 将更新提交给相应的工作线程
        self.executor.submit(self.partitioned_graphs[partition].add_edge, source, target)

    def query_neighborhood(self, node_id, radius=1):
        """查询节点在所有分区中的邻域"""
        futures = []
        for graph in self.partitioned_graphs:
            futures.append(self.executor.submit(self._get_neighborhood, graph, node_id, radius))

        # 合并结果
        neighborhood = set()
        for future in concurrent.futures.as_completed(futures):
            neighborhood.update(future.result())

        return neighborhood

    def _get_neighborhood(self, graph, node_id, radius):
        # 邻域计算的实现（为清晰起见已简化）
        if node_id not in graph.nodes:
            return set()

        if radius == 0:
            return {node_id}

        result = {node_id}
        current_frontier = {node_id}

        for _ in range(radius):
            next_frontier = set()
            for node in current_frontier:
                if node in graph.edges:
                    next_frontier.update(graph.edges[node])
            result.update(next_frontier)
            current_frontier = next_frontier

        return result
```

## 与流处理框架集成

你可以与哪些现有的流处理框架集成来构建你的流式图应用？像 `Apache Kafka`、`Apache Flink` 和 `Apache Spark Streaming` 这样的流行框架为流处理提供了坚实的基础。让我们看看如何与 `Kafka` 集成：

```python
from kafka import KafkaConsumer
import json
import threading

class KafkaGraphStreamer:
    def __init__(self, bootstrap_servers, topic, graph):
        self.consumer = KafkaConsumer(
            topic,
            bootstrap_servers=bootstrap_servers,
            value_deserializer=lambda m: json.loads(m.decode('utf-8'))
        )
        self.graph = graph
        self.running = True

        # 在后台线程中启动处理
        self.thread = threading.Thread(target=self._process_stream)
        self.thread.daemon = True
        self.thread.start()

    def _process_stream(self):
        for message in self.consumer:
            if not self.running:
                break
            
            event = message.value
            if event['type'] == 'add_node':
                self.graph.add_node(event['node_id'],
                    event.get('features'))
            elif event['type'] == 'add_edge':
                self.graph.add_edge(event['source'],
                    event['target'])
            elif event['type'] == 'remove_edge':
                self.graph.remove_edge(event['source'],
                    event['target'])

    def stop(self):
        self.running = False
        self.consumer.close()
```

## 流式图的实时可视化

流式图的实时可视化带来了独特的挑战。我们如何在图演化时高效地更新视觉表示？一种方法是使用增量布局算法来保留图的“心智地图”。
