
# 图特征工程与嵌入评估

## 特征降维与选择

在完成特征提取后，通常需要对高维特征空间进行降维处理。以下代码展示了如何根据是否有目标属性，选择有监督的特征选择或无监督的 PCA 降维方法：

```python
columns=feature_names)

# 应用降维
if target_attribute:
    # 有监督的特征选择
    target_values = [G.nodes[node].get(target_attribute, 0)
                     for node in G.nodes()]

    selector = SelectKBest(f_classif, k=min(n_components,
                                            len(feature_names)))
    reduced = selector.fit_transform(feature_df,
                                     target_values)
    selected_features = [feature_names[i] for i in
                         selector.get_support(indices=True)]

    # 将选定的特征添加回图中
    for i, node in enumerate(G.nodes()):
        for j, feat in enumerate(selected_features):
            G.nodes[node][f'selected_{j}'] = \
                feature_df[feat].iloc[i]
else:
    # 使用 PCA 进行无监督降维
    pca = PCA(n_components=min(n_components,
                               len(feature_names)))
    reduced = pca.fit_transform(feature_df)

    # 将 PCA 主成分添加回图中
    for i, node in enumerate(G.nodes()):
        for j in range(reduced.shape[1]):
            G.nodes[node][f'pca_{j}'] = reduced[i, j]

return G
```

使用合成目标的示例（在实际应用中，请使用真实的节点标签）：

```python
for i, node in enumerate(G.nodes()):
    G.nodes[node]['target_class'] = i % 3  # 合成类别
    # 0, 1, 2

G = reduce_graph_features(G, target_attribute='target_class',
                          n_components=3)
print(f'节点 0 的 PCA 特征: {G.nodes[0].get("selected_0"):.4f}, '
      f'{G.nodes[0].get("selected_1"):.4f}')
```

## 自动化特征工程

自动化特征工程可以节省时间，并可能发现新的特征。以下是使用多跳聚合统计信息的简单方法：

```python
def automated_graph_features(G, max_hops=2):
    """通过聚合邻域统计信息自动生成特征"""
    # 首先收集基础特征
    base_features = ['degree', 'clustering']

    # 确保基础特征存在
    if 'degree' not in G.nodes[list(G.nodes())[0]]:
        G = add_degree_features(G)
    if 'clustering' not in G.nodes[list(G.nodes())[0]]:
        G = add_clustering_features(G)

    # 对于每个节点，通过聚合邻居特征自动创建特征
    for node in G.nodes():
        # 对于每个跳数距离
        for k in range(1, max_hops + 1):
            # 获取 k 跳邻居
            k_neighbors = set()
            current = {node}
            for _ in range(k):
                next_hop = set()
                for n in current:
                    next_hop.update(G.neighbors(n))
                next_hop -= current  # 移除已访问的节点
                k_neighbors.update(next_hop)
                current = next_hop

            if not k_neighbors:
                continue

            # 对于每个基础特征，创建聚合特征
            for feature in base_features:
                values = [G.nodes[n][feature] for n in
                          k_neighbors if feature in G.nodes[n]]
                if values:
                    # 创建统计聚合
                    G.nodes[node][f'{feature}_hop{k}_mean'] = sum(values) / len(values)
                    G.nodes[node][f'{feature}_hop{k}_max'] = max(values)
                    G.nodes[node][f'{feature}_hop{k}_min'] = min(values)

                    # 如果邻居数量足够，则添加方差
                    if len(values) > 1:
                        mean = sum(values) / len(values)
                        variance = sum((x - mean) ** 2 for x in values) / len(values)
                        G.nodes[node][f'{feature}_hop{k}_var'] = variance

    return G

G = automated_graph_features(G)
print(f"节点 0 的自动化特征: degree_hop1_mean={G.nodes[0].get('degree_hop1_mean', 0):.4f}")
```

结合所有这些特征增强技术，可以创建丰富的图拓扑表示。通过将这些工程化特征与任何现有的节点属性相结合，我们为图神经网络学习复杂模式提供了坚实的基础。这种全面的特征工程方法通常能带来更具可解释性的模型，并在下游任务中取得更好的性能，尤其是在处理稀疏或有限的原始特征时。请记住，特征的选择应由具体任务和领域知识指导，因为不同的应用可能受益于不同的特征集。

## 嵌入评估方法

图嵌入已成为现代网络分析的基础，它为算法处理复杂图结构提供了数值基础。评估这些嵌入至关重要，但往往具有挑战性——我们如何知道嵌入是否有效捕捉了图的基本特征？评估方法范围从直接检查嵌入空间到衡量下游任务的性能。嵌入的质量直接影响后续的建模步骤，因此稳健的评估实践对从业者至关重要。这些方法不仅帮助我们理解嵌入是否有效，还帮助我们理解其有效的原因，为我们提供关于数据结构的见解，并指导我们改进嵌入方法。正确评估嵌入可确保我们是在坚实的基础上构建机器学习流程，而不是基于误导性的表示。

评估图嵌入需要多种互补的方法。内在指标通过检查嵌入的数学性质来直接评估其质量，而不参考特定应用。例如，我们可以衡量嵌入在多大程度上保留了原始图结构中节点之间的距离。一个简单但有效的度量是原始图中成对距离（如最短路径长度）与嵌入空间中距离之间的相关性：

```python
import numpy as np
from scipy.stats import spearmanr
from sklearn.metrics.pairwise import euclidean_distances
import networkx as nx

def distance_correlation(G, embeddings):
    # 获取与嵌入顺序相同的节点 ID
    nodes = list(G.nodes())

    # 计算图中的最短路径距离
    graph_distances = np.zeros((len(nodes), len(nodes)))
    for i, u in enumerate(nodes):
        for j, v in enumerate(nodes):
            if i == j:
                continue
            try:
                graph_distances[i][j] = nx.shortest_path_length(G, source=u, target=v)
            except nx.NetworkXNoPath:
                graph_distances[i][j] = np.inf

    # 展平距离矩阵（排除自身距离）
    graph_dist_flat = graph_distances[~np.eye(len(nodes), dtype=bool)]

    # 计算嵌入空间中的距离
    embed_distances = euclidean_distances(embeddings)
    embed_dist_flat = embed_distances[~np.eye(len(nodes), dtype=bool)]

    # 移除具有无限图距离的配对
    valid_indices = graph_dist_flat != np.inf
    graph_dist_valid = graph_dist_flat[valid_indices]
    embed_dist_valid = embed_dist_flat[valid_indices]

    # 计算斯皮尔曼相关系数
    correlation, p_value = spearmanr(graph_dist_valid, embed_dist_valid)

    return correlation, p_value
```

该相关性度量表明嵌入在多大程度上保留了图的拓扑结构。高相关性表明嵌入有效地捕获了节点之间的结构关系。

另一种内在方法检查嵌入空间中是否存在与已知图属性相对应的结构。例如，在社交网络中，社区理想情况下应在嵌入空间中形成聚类。我们可以使用聚类质量指标来评估这一点：

```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score, davies_bouldin_score

def clustering_quality(embeddings, n_clusters=None):
    """评估嵌入支持聚类的程度"""
    if n_clusters is None:
        # 使用启发式方法估计聚类数量
        n_clusters = min(int(np.sqrt(len(embeddings))), 10)

    # 应用KMeans聚类
    kmeans = KMeans(n_clusters=n_clusters, random_state=42)
    cluster_labels = kmeans.fit_predict(embeddings)

    # 计算轮廓系数（越高越好）
    silhouette = silhouette_score(embeddings, cluster_labels)

    # 计算戴维森堡丁指数（越低越好）
    davies_bouldin = davies_bouldin_score(embeddings, cluster_labels)

    return {
        "silhouette_score": silhouette,
        "davies_bouldin_score": davies_bouldin
    }
```

虽然内在指标很有价值，但它们并不直接衡量最重要的事情：嵌入在实际任务中的表现如何。这就是外在或下游任务评估变得至关重要的地方。常见的下游任务包括节点分类、链接预测和图分类。

对于节点分类，我们使用嵌入作为特征来训练一个简单的分类器：

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, f1_score

def evaluate_node_classification(embeddings, labels, test_size=0.3):
    """在节点分类任务上评估嵌入"""
    X_train, X_test, y_train, y_test = train_test_split(
        embeddings, labels, test_size=test_size,
        random_state=42, stratify=labels
    )

    # 训练一个简单的分类器
    clf = LogisticRegression(max_iter=1000, random_state=42)
    clf.fit(X_train, y_train)

    # 进行预测
    y_pred = clf.predict(X_test)

    # 计算指标
    accuracy = accuracy_score(y_test, y_pred)
    f1 = f1_score(y_test, y_pred, average='weighted')

    return {
        "accuracy": accuracy,
        "f1_score": f1
    }
```

你是否曾想过，你的嵌入质量是否直接与你的下游任务表现相关？这种关系并不总是直接的，这就是为什么我们需要在多个维度上进行全面评估。

链接预测对于评估图嵌入特别有价值，因为它直接测试嵌入在多大程度上捕获了节点之间的关系：

```python
from sklearn.metrics import roc_auc_score
import random

def evaluate_link_prediction(G, embeddings, test_ratio=0.2):
    """在链接预测任务上评估嵌入"""
    # 获取所有现有边
    all_edges = list(G.edges())

    # 将边分为训练集和测试集
    n_test = int(len(all_edges) * test_ratio)
    random.shuffle(all_edges)
    test_edges = all_edges[:n_test]
    train_edges = all_edges[n_test:]

    # 通过移除测试边创建训练图
    G_train = G.copy()
    G_train.remove_edges_from(test_edges)

    # 生成负样本（不存在的边）
    non_edges = list(nx.non_edges(G))
    random.shuffle(non_edges)
    test_non_edges = non_edges[:len(test_edges)]

    # 基于节点嵌入的边特征
    def edge_features(u, v):
        # 逐元素乘积作为简单的边特征
        return embeddings[u] * embeddings[v]

    # 准备训练数据
    X_train = [edge_features(u, v) for u, v in train_edges]
    y_train = [1] * len(train_edges)

    # 将负样本添加到训练数据
    train_non_edges = non_edges[len(test_edges):len(test_edges)+len(train_edges)]
    X_train.extend([edge_features(u, v) for u, v in train_non_edges])
```
