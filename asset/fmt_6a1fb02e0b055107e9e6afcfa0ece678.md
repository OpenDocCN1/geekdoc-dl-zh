
💡在视频上做精致的预训练视频表示。3 个要点：高屏蔽率是最好的，这种技术即使在小数据集上也能很好地工作，当涉及到自我监督的视频分割时，质量 > 数量。

**3️⃣** [**质而不量：论数据集设计与剪辑鲁棒性的互动**](https://search.zeta-alpha.com/?doc_ids=02ca48e294d29ad5f7cd9e82839690836d39646c)

[🔗OpenReview](https://openreview.net/forum?id=LTCBavFWp5C) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/53131) | [🔎更多这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3579884)

💡CLIP 预处理数据源之间相互作用的系统研究。令人惊讶（？）混合多个数据源并不一定会产生更好的模型，这一点被我们对玩具模型的理论分析所佐证。

**4️⃣**

[🔗OpenReview](https://openreview.net/forum?id=ekQ_xrVWwQp) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/53295) | [🔎更多像这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3743298)

💡数据扩充（DA）及其如何影响模型参数的分析研究。例如，给定手边的损失，普通 DAs 需要数万个样本来正确估计损失并使模型训练收敛。

**5️⃣** [**变压器内存作为可微分搜索索引**](https://search.zeta-alpha.com/?doc_ids=34f9d0628d7cfb575ad92a7850452cd905a318ac)

[🔗OpenReview](https://openreview.net/forum?id=Vu-B0clPfq) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/53008) | [🔎更多这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3683868)

💡给定一个查询作为提示，单个转换器被训练成直接输出文档标识符自回归。NeurIPS 上还展示了后续工作，例如[一个用于文档检索的神经语料库索引器](https://search.zeta-alpha.com/documents/f68b1f9b5cf23fb1911762125c8daf3a2179ba08_0)。

# 4. 图形神经网络

![](img/835294789b7ec9f8e3875e738708fbfd.png)

来源：[https://openreview.net/pdf?id=H_xAgRM7I5N](https://openreview.net/pdf?id=H_xAgRM7I5N)

等方差、3D 分子生成、偏微分方程……图形神经网络（GNNs）已经存在了一段时间，虽然它们没有像变形金刚或扩散模型那样获得名人级的知名度，但在过去几年中，它们的规模稳步增长，扩展到了药物设计、微分方程求解或推理等应用领域。

这种异构的景观是有意义的，因为正如[几何深度学习](https://arxiv.org/abs/2104.13478)蓝图中所概述的那样，在某种程度上，GNNs 是对 NNs 的一种新的抽象，以从关于如何将任意问题投射到正确架构的第一原则中解锁思维，通过利用对称性和不变性来逃离维度的诅咒。例如，这是找到计算解决偏微分方程的正确表示或预测有机分子形状以更有效地设计新药的关键。👇

**1️⃣** [**零拍摄 3D 药物设计草图生成**](https://search.zeta-alpha.com/documents/ce00493ea260f7ddd643678a6d086d7cf98fed44_0) **（沙漠）**

[🔗OpenReview](https://openreview.net/forum?id=H_xAgRM7I5N) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/54457) | [🔎更多这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3745720)

💡由预训练技术驱动的零剂量药物设计方法。现有的基于深度学习的药物设计方法通常依赖于稀缺的实验数据或缓慢的对接模拟。DESERT 将设计过程分为草图绘制和生成阶段，在保持高精度的同时加快了生成速度。

**2️⃣** [**扭转扩散为分子构象体生成**](https://search.zeta-alpha.com/?doc_ids=c4bb0f1e42375f849cb0905057c342197989a773)

[🔗OpenReview](https://openreview.net/forum?id=w6fj2r62r_H) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/54153) | [🔎更多这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3578513)

💡经由扭转角上的扩散过程的药物样分子构象异构体生成经由 hypertorus 上的扩散建模和外部到内部评分模型的快速和准确的构象异构体生成，同时比先前的基于扩散的方法快几个数量级。

**3️⃣** [**磁铁：网格不可知神经 PDE 求解器**](https://search.zeta-alpha.com/?doc_ids=ef4848383e458fb93fb7b1853c318d3114d5897c)

[🔗OpenReview](https://openreview.net/forum?id=bx2roi8hca8) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/52976) | [🔎更多这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3663448)

💡一种新的网格不可知的架构，预测在 PDE 域的任何空间连续点的 PDE 解，并在不同的网格和分辨率上推广。

**4️⃣**

[🔗OpenReview](https://openreview.net/forum?id=YPpSngE-ZU) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/53926) | [🔎更多像这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3719265)

💡消息传递神经网络是模拟原子间势的一种强有力的方法，但它们效率很低。MACE 以高度并行的方式引入了高阶消息传递，在各种基准测试中实现了 SOTA。

**5️⃣** [**通过连接子图预处理的少量关系推理**](https://search.zeta-alpha.com/?doc_ids=8e0c3ef9a1216c43e02e9a332aafabc2152229a8) **（CSR）**

[🔗OpenReview](https://openreview.net/forum?id=LvW71lgly25) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/53677) | [🔎更多像这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3633326)

💡CSR 可以通过对知识图的自我监督预训练，直接对目标少发任务做出预测。

# 5. 强化学习

![](img/b9e53d248a34dc8e8cc889ca4a086595.png)

来源：[https://openreview.net/pdf?id=rc8o_j8I8PX](https://openreview.net/pdf?id=rc8o_j8I8PX)

让代理成为更高效的学习者是 RL 研究人员仍在努力解决的一个关键问题，今年的 NeurIPS 包含了许多关于如何实现这一目标的建议。例如，使用离线学习和大规模模仿学习来克服最初的低效探索阶段，改进信用分配技术以更好地导航稀疏奖励景观，或者使用预训练的语言模型来引导具有人类先验的策略。其他感兴趣的点通常围绕鲁棒性和再现性，这与挑战性开放式设置的效率密切相关。

最后，RL 还看到了在芯片设计等领域的成功应用，并有相当多的论文涉及该主题（说真的，查看“更像这样！”）。

**1️⃣** [**利用自然语言和程序抽象向机器灌输人类的归纳偏见**](https://search.zeta-alpha.com/documents/fc8198793bea470be977ebbbfffd7ea147cecf84_0)

[🔗OpenReview](https://openreview.net/forum?id=buXZ7nIqiwE) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/54789) | [🔎更多这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3467249)

💡元学习代理可以通过与来自语言描述和程序归纳的表示进行共同训练来学习人类的归纳偏差。

**2️⃣** [**MineDojo：用互联网规模的知识构建开放式的具身代理**](https://search.zeta-alpha.com/documents/33f0f74cfbd52c9366cd4bc87a843eb3a84a6996_0)

[🔗OpenReview](https://openreview.net/forum?id=rc8o_j8I8PX) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/55737) | [🔎更多这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3691961)

💡利用大型预训练模型自动标记带有动作的视频，以创建用于离线学习的大规模数据集，仅使用来自《我的世界》的视频数据。

**3️⃣**

[🔗OpenReview](https://openreview.net/forum?id=T2DBbSh6_uY) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/54344) | [🔎更多像这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3745441)

💡RL 代理比人类更善于在硅片设计上分配组件。

**4️⃣** [**明智地花费思考时间：用虚拟资料片**](https://search.zeta-alpha.com/?doc_ids=025d02f27edc18bbb2c34ad8b47c27f1b760562f) **加速 MCTS**

[🔗OpenReview](https://openreview.net/forum?id=B_LdLljS842) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/54920) | [🔎更多像这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3648133)

💡MCTS 通过在更困难的州分配更高的计算预算来提高效率。

**5️⃣** [**轨迹平衡：改进了 GFlowNets**](https://search.zeta-alpha.com/?doc_ids=29f61e51cac4adb13d57d6651e5f425670c6d40b) **中的信用分配**

[🔗OpenReview](https://openreview.net/forum?id=5btWTw1vcw1) | [🖥虚拟海报](https://neurips.cc/virtual/2022/poster/53114) | [🔎更多这样的论文](https://search.zeta-alpha.com/?retrieval_method=keyword&retrieval_unit=document&d=c&sort_by=relevance&with_code=false&doc_sources=Advances+in+Neural+Information+Processing+Systems&dr=2022-01-01T00%3A00%3A00%2C2022-12-31T23%3A59%3A59&similar_to=CO_3584161)
