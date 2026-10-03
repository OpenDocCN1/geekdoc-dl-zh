
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch_geometric.nn import GCNConv, global_mean_pool

class MolecularGNN(torch.nn.Module):
    def __init__(self, num_node_features, num_edge_features,
                 hidden_channels, num_tasks):
        super(MolecularGNN, self).__init__()
        # 节点嵌入层
        self.node_encoder = nn.Linear(num_node_features,
                                      hidden_channels)
        self.conv1 = GCNConv(hidden_channels, hidden_channels)
        self.conv2 = GCNConv(hidden_channels, hidden_channels)
        self.conv3 = GCNConv(hidden_channels, hidden_channels)

        # 预测头
        self.lin1 = nn.Linear(hidden_channels,
                              hidden_channels//2)
        self.lin2 = nn.Linear(hidden_channels//2, num_tasks)

    def forward(self, data):
        x, edge_index, edge_attr, batch = data.x, \
            data.edge_index, data.edge_attr, data.batch

        # 初始节点特征嵌入
        x = self.node_encoder(x)
        x = F.relu(x)

        # 图卷积层
        x = self.conv1(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, p=0.2, training=self.training)

        x = self.conv2(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, p=0.2, training=self.training)

        x = self.conv3(x, edge_index)

        # 全局池化以获得图级别表示
        x = global_mean_pool(x, batch)  # [batch_size,
                                         hidden_channels]

        # 预测层
        x = self.lin1(x)
        x = F.relu(x)
        x = F.dropout(x, p=0.2, training=self.training)
        x = self.lin2(x)

        return x
```

该模型通过多个图卷积层处理分子图，聚合节点特征以创建分子级别的表示，然后进行性质预测。该架构使模型能够同时捕获局部原子环境和全局分子结构。

药物-靶点相互作用预测是另一个关键应用。在这里，我们不仅需要建模药物分子，还需要建模其与蛋白质靶点的相互作用。这要求将药物表示为分子图，而蛋白质通常表示为序列或结构。

一种典型的方法是将用于药物表示的图神经网络与其他用于蛋白质表示的神经架构相结合：

```python
class DrugTargetInteractionGNN(torch.nn.Module):
    def __init__(self, num_node_features, hidden_channels,
                 protein_embedding_dim):
        super(DrugTargetInteractionGNN, self).__init__()
        # 药物分子处理
        self.drug_gnn = MolecularGNN(num_node_features, 3,
                                     hidden_channels, hidden_channels)

        # 蛋白质处理（简化）
        self.protein_encoder = nn.Linear(protein_embedding_dim,
                                         hidden_channels)

        # 相互作用预测
        self.interaction_predictor = nn.Sequential(
            nn.Linear(hidden_channels * 2, hidden_channels),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(hidden_channels, 1)
        )

    def forward(self, drug_data, protein_embedding):
        # 处理药物分子
        drug_embedding = self.drug_gnn(drug_data)

        # 处理蛋白质
        protein_embedding = self.protein_encoder(protein_embedding)

        # 组合表示
        combined = torch.cat([drug_embedding, protein_embedding],
                             dim=1)

        # 预测相互作用
        interaction = self.interaction_predictor(combined)
        return interaction
```

该模型接收药物的分子图和蛋白质的预计算嵌入，分别处理它们，然后组合它们的表示来预测结合亲和力或相互作用概率。

你是否考虑过分子生成与性质预测有何不同？虽然预测是一个监督学习任务，但生成需要创造性的建模方法。

用于药物设计的分子生成代表了图神经网络最令人兴奋的应用之一。在这里，目标是生成具有所需性质的新分子。变分自编码器和适用于图的生成对抗网络是常见的方法。

以下是用于分子生成的简化变分自编码器实现：

```python
import torch.nn as nn
from torch_geometric.nn import GCNConv, global_add_pool
from torch_geometric.utils import to_dense_adj, dense_to_sparse

class MolecularVAE(nn.Module):
    def __init__(self, num_node_features, hidden_channels,
                 latent_dim, max_nodes=50):
        super(MolecularVAE, self).__init__()
        self.max_nodes = max_nodes

        # 编码器
        self.encoder_conv1 = GCNConv(num_node_features,
                                     hidden_channels)
        self.encoder_conv2 = GCNConv(hidden_channels,
                                     hidden_channels)

        # 潜在空间投影
        self.mu = nn.Linear(hidden_channels, latent_dim)
        self.log_var = nn.Linear(hidden_channels, latent_dim)

        # 解码器
        self.decoder_lin1 = nn.Linear(latent_dim,
                                     hidden_channels)
        self.decoder_lin2 = nn.Linear(hidden_channels, max_nodes
                                      * max_nodes)  # 用于邻接矩阵
        self.decoder_node_lin = nn.Linear(hidden_channels,
                                          max_nodes * num_node_features)  # 用于节点特征
```

## 图神经网络在分子建模中的应用

### 变分自编码器（VAE）用于分子生成

```python
def encode(self, data):
    x, edge_index, batch = data.x, data.edge_index, data.batch

    # 图卷积
    x = F.relu(self.encoder_conv1(x, edge_index))
    x = F.relu(self.encoder_conv2(x, edge_index))

    # 图级池化
    x = global_add_pool(x, batch)

    # 潜在空间
    mu = self.mu(x)
    log_var = self.log_var(x)

    return mu, log_var

def reparameterize(self, mu, log_var):
    std = torch.exp(0.5 * log_var)
    eps = torch.randn_like(std)
    return mu + eps * std

def decode(self, z, batch_size):
    # 从潜在空间重构
    h = F.relu(self.decoder_lin1(z))

    # 重构邻接矩阵
    adj_flat = self.decoder_lin2(h)
    adj = adj_flat.view(batch_size, self.max_nodes, self.max_nodes)
    adj = (adj + adj.transpose(1, 2))/2  # 确保对称性
    adj = torch.sigmoid(adj)

    # 重构节点特征
    node_features_flat = self.decoder_node_lin(h)
    node_features = node_features_flat.view(batch_size, self.max_nodes, -1)

    return adj, node_features

def forward(self, data):
    batch_size = data.batch.max().item() + 1

    # 编码
    mu, log_var = self.encode(data)

    # 采样潜在向量
    z = self.reparameterize(mu, log_var)

    # 解码
    adj, node_features = self.decode(z, batch_size)

    return adj, node_features, mu, log_var
```

该VAE将分子图编码到潜在空间，并将潜在向量解码回分子。该模型可以通过从潜在空间采样来生成新分子。然而，将解码后的邻接矩阵和节点特征转换回有效分子需要额外的约束和后处理。

### ADMET性质预测

ADMET（吸收、分布、代谢、排泄和毒性）性质预测对于评估药物候选物至关重要。这些性质决定了药物在体内的行为。图神经网络可以从分子结构中预测这些性质，帮助研究人员在开发早期筛选出具有不良特性的化合物。

一个多任务图神经网络可以同时预测多种ADMET性质：

```python
class ADMETPredictor(torch.nn.Module):
    def __init__(self, num_node_features, hidden_channels):
        super(ADMETPredictor, self).__init__()
        # 共享的GNN骨干网络
        self.gnn = MolecularGNN(num_node_features, 3,
                                hidden_channels, hidden_channels)

        # 任务特定的预测头
        self.absorption_head = nn.Linear(hidden_channels, 1)
        self.distribution_head = nn.Linear(hidden_channels, 1)
        self.metabolism_head = nn.Linear(hidden_channels, 1)
        self.excretion_head = nn.Linear(hidden_channels, 1)
        self.toxicity_head = nn.Linear(hidden_channels, 1)

    def forward(self, data):
        # 从GNN获取分子嵌入
        molecular_embedding = self.gnn(data)

        # 预测不同的ADMET性质
        absorption = torch.sigmoid(self.absorption_head(molecular_embedding))
        distribution = torch.sigmoid(self.distribution_head(molecular_embedding))
        metabolism = torch.sigmoid(self.metabolism_head(molecular_embedding))
        excretion = torch.sigmoid(self.excretion_head(molecular_embedding))
        toxicity = torch.sigmoid(self.toxicity_head(molecular_embedding))

        return {
            'absorption': absorption,
            'distribution': distribution,
            'metabolism': metabolism,
            'excretion': excretion,
            'toxicity': toxicity
        }
```

该模型共享一个通用的GNN骨干网络来提取分子特征，但为每个ADMET性质设置了独立的预测头。多任务学习可以通过利用相关性质之间的关联来提高性能。

### 蛋白质-配体结合预测

蛋白质-配体结合预测将药物-靶标相互作用扩展到三维结构。当有三维坐标可用时，我们可以使用结合原子间距离信息的空间图神经网络。

以下展示了如何实现用于蛋白质-配体结合的空间图神经网络：
