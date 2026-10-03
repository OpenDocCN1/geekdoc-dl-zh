
## 离散度

$$ \text{离散度}(\mathbf{x}) = 1 - \frac{f_\mathbf{x}}{T} \text{ 其中 } f_\mathbf{x} = \sum_{t=1}^T \mathbb{1}[\hat{y}_t = c^*], c^* = \arg\max_{c=1,\dots,C}\sum_{t=1}^T \mathbb{1}[\hat{y}_t = c] $$

在他们的实现中，每个时期都计算离散度。如果模型一直将相同的标签分配给相同的样本，则标签离散度低，但如果预测经常变化，则标签离散度高。如图 11 所示，标签离散度与网络不确定性相关。

![](img/4f2288023c70117de2dfa581abf46d4d.png)

图 11\. 标签离散度与网络不确定性相关。在 x 轴上，数据点按照标签离散度得分排序。y 轴是模型在尝试推断这些样本的标签时的预测准确性。（图片来源：[Bengar 等人，2021](https://arxiv.org/abs/2107.14707)）

## 混合

在批量模式下运行主动学习时，控制批次内的多样性非常重要。**建议性注释**（**SA**；[Yang 等人，2017](https://arxiv.org/abs/1706.04737)）是一种两步混合策略，旨在选择既具有高不确定性又高度代表性的标记样本。它利用从在标记数据上训练的模型集成中获得的不确定性和核心集来选择代表性数据样本。

1. 首先，SA 选择具有高不确定性得分的前 $K$ 个图像，形成候选池 $\mathcal{S}_c \subseteq \mathcal{S}_U$。不确定性是通过多个使用自举法训练的模型之间的不一致性来衡量的。
2. 下一步是找到具有最高代表性的子集 $\mathcal{S}_a \subseteq \mathcal{S}_c$。两个输入的特征向量之间的余弦相似度近似了它们的相似程度。$\mathcal{S}_a$ 对于 $\mathcal{S}_U$ 的代表性反映了 $\mathcal{S}_a$ 能多好地代表 $\mathcal{S}_u$ 中的所有样本，定义为：

$$ F(\mathcal{S}_a, \mathcal{S}_u) = \sum_{\mathbf{x}_j \in \mathcal{S}_u} f(\mathcal{S}_a, \mathbf{x}_j) = \sum_{\mathbf{x}_j \in \mathcal{S}_u} \max_{\mathbf{x}_i \in \mathcal{S}_a} \text{sim}(\mathbf{x}_i, \mathbf{x}_j) $$

将 $\mathcal{S}_a \subseteq \mathcal{S}_c$ 与 $k$ 个数据点形成的 $F(\mathcal{S}_a, \mathcal{S}_u)$ 最大化是最大集合覆盖问题的一个泛化版本。这是 NP 难题，其最佳多项式时间近似算法是一个简单的贪心方法。

1. 最初，$\mathcal{S}_a = \emptyset$，$F(\mathcal{S}_a, \mathcal{S}_u) = 0$。
2. 然后，迭代地添加 $\mathbf{x}_i \in \mathcal{S}_c$，使得 $F(\mathcal{S}_a \cup I_i, \mathcal{S}_u)$ 在 $\mathcal{S}_a$ 上最大化，直到 $\mathcal{S}_s$ 包含 $k$ 张图片。

[Zhdanov (2019)](https://arxiv.org/abs/1901.05954) 运行与 SA 类似的过程，但在第 2 步中，它依赖于 $k$-means 而不是核心集，其中候选池的大小相对于批量大小进行配置。给定批量大小 $b$ 和一个常数 $beta$（在 10 和 50 之间），它遵循以下步骤：

1. 在有标签数据上训练分类器；
2. 测量每个未标记示例的信息量（例如使用不确定性度量）；
3. 预过滤前 $\beta b \geq b$ 个最具信息量的示例；
4. 将 $\beta b$ 个示例聚类成 $B$ 个簇；
5. 选择本轮主动学习中距离聚类中心最近的 $b$ 个不同示例。

主动学习可以进一步与[半监督学习](https://lilianweng.github.io/posts/2021-12-05-semi-supervised/)结合以节省预算。**CEAL**（成本效益主动学习；[杨等人 2017](https://arxiv.org/abs/1701.03551)）同时运行两个任务：

1. 通过主动学习选择不确定样本并对其进行标记；
2. 选择具有最自信预测的样本并为其分配[伪标签](https://lilianweng.github.io/posts/2021-12-05-semi-supervised/#pseudo-labeling)。自信预测是通过预测熵是否低于阈值 $\delta$ 来判断的。随着模型的不断改进，阈值 $\delta$ 也会随时间衰减。

![](img/18438dcef12f538d76ddead987a41b7b.png)

图 12。CEAL（成本效益主动学习）的示意图。 (图片来源：[杨等人 2017](https://arxiv.org/abs/1701.03551))

## 引用

被引用为：

> 翁，莉莲。 (2022 年 2 月)。不足数据学习第 2 部分：主动学习。Lil’Log。https://lilianweng.github.io/posts/2022-02-20-active-learning/。

或

```py
@article{weng2022active,
  title   = "Learning with not Enough Data Part 2: Active Learning",
  author  = "Weng, Lilian",
  journal = "lilianweng.github.io",
  year    = "2022",
  month   = "Feb",
  url     = "https://lilianweng.github.io/posts/2022-02-20-active-learning/"
} 
```

## 参考文献

[1] 布尔·塞特尔斯。[主动学习文献综述。](https://burrsettles.com/pub/settles.activelearning.pdf) 威斯康星大学麦迪逊分校，52(55-66):11，2010 年。

[2] [`jacobgil.github.io/deeplearning/activelearning`](https://jacobgil.github.io/deeplearning/activelearning)

[3] 杨等人。[“深度图像分类的成本效益主动学习”](https://arxiv.org/abs/1701.03551) TCSVT 2016。

[4] Yarin Gal 等人。[“Dropout 作为贝叶斯近似：在深度学习中表示模型不确定性。”](https://arxiv.org/abs/1506.02142) ICML 2016。

[5] Blundell 等人。[“神经网络中的权重不确定性（贝叶斯逆向传播）。”](https://arxiv.org/abs/1505.05424) ICML 2015。

[6] 塞特尔斯等人。[“多实例主动学习。”](https://papers.nips.cc/paper/2007/hash/a1519de5b5d44b31a01de013b9b51a80-Abstract.html) NIPS 2007。

[7] 霍尔斯比等人。[用于分类和偏好学习的贝叶斯主动学习。](https://arxiv.org/abs/1112.5745) arXiv 预印本 arXiv:1112.5745 (2020)。

[8] Kirsch et al. [“BatchBALD：深度贝叶斯主动学习的高效和多样化批量获取。”](https://arxiv.org/abs/1906.08158) NeurIPS 2019.

[9] Beluch et al. [“集成在图像分类中的主动学习的力量。”](https://openaccess.thecvf.com/content_cvpr_2018/papers/Beluch_The_Power_of_CVPR_2018_paper.pdf) CVPR 2018.

[10] Sener & Savarese. [“卷积神经网络的主动学习：核心集方法。”](https://arxiv.org/abs/1708.00489) ICLR 2018.

[11] Donggeun Yoo & In So Kweon. [“主动学习的学习损失。”](https://arxiv.org/abs/1905.03677) CVPR 2019.

[12] Margatina et al. [“通过获取对比示例进行主动学习。”](https://arxiv.org/abs/2109.03764) EMNLP 2021.

[13] Sinha et al. [“变分对抗主动学习”](https://arxiv.org/abs/1904.00370) ICCV 2019

[14] Ebrahimiet al. [“Minmax 主动学习”](https://arxiv.org/abs/2012.10467) arXiv 预印本 arXiv:2012.10467 (2021).

[15] Mariya Toneva et al. [“深度神经网络学习过程中的示例遗忘的实证研究。”](https://arxiv.org/abs/1812.05159) ICLR 2019.

[16] Javad Zolfaghari Bengar et al. [“当深度学习者改变主意：主动学习的学习动态。”](https://arxiv.org/abs/2107.14707) CAIP 2021.

[17] Yang et al. [“建议性注释：生物医学图像分割的深度主动学习框架。”](https://arxiv.org/abs/1706.04737) MICCAI 2017.

[18] Fedor Zhdanov. [“多样化小批量主动学习”](https://arxiv.org/abs/1901.05954) arXiv 预印本 arXiv:1901.05954 (2019).
