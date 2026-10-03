
# Milvus 中的 Knowhere 架构

Milvus 中的计算主要涉及向量和标量运算。`Knowhere` 只处理 Milvus 中向量的运算。上图展示了 Milvus 中的 `Knowhere` 架构。最底层是系统硬件。第三方索引库位于硬件之上。然后 `Knowhere` 通过 `CGO` 与顶层的索引节点和查询节点进行交互。`Knowhere` 不仅进一步扩展了 `Faiss` 的功能，还优化了性能，并具有几个优点，包括支持 `BitsetView`、支持更多类似的指标、支持 `AVX512` 指令集、自动 `SIMD` 指令选择和其他性能优化。详情可以在[这里](https://milvus.io/blog/deep-dive-8-knowhere.md)找到。

## Milvus 架构

下图展示了 [Milvus](https://milvus.io/) 平台的整体架构。Milvus 将数据流与控制流分开，分为四层，在可伸缩性和灾难恢复方面相互独立。

![](img/7251bb827f72333976807b111736a65f.png)

Milvus 架构；来源：[Milvus 概述](https://milvus.io/blog/deep-dive-1-milvus-architecture-overview.md)

- **接入层**：接入层由一组无状态代理组成，作为系统的前端层和用户的端点。
- **协调器服务**：协调器服务负责集群拓扑节点管理、负载平衡、时间戳生成、数据声明和数据管理。
- **工作者节点**：工作者或执行节点执行由协调器服务发出的指令和由代理发起的数据操作语言（`DML`）命令。Milvus 中的一个 `worker` 节点类似于 [Hadoop](https://hadoop.apache.org/) 中的一个 `data` 节点，或者 `HBase` 中的一个区域服务器。
- **存储**：这是 Milvus 的基石，负责数据持久化。存储层由**元存储**、**日志代理**和**对象存储**组成。

请点击查看更多关于架构的细节！

# 使用 Milvus 执行视觉图像搜索——一个用例蓝图

像 Milvus 这样的开源矢量数据库使得任何企业都可以用最少的步骤创建自己的视觉图像搜索系统。开发人员可以使用预训练的人工智能模型将他们自己的图像数据集转换为向量，然后利用 Milvus 通过图像搜索类似的产品。让我们看看下面这个如何设计和构建这样一个系统的蓝图。

![](img/ffb461a1e7122ab201a02799511f118a.png)

视觉图像搜索的工作流程；来源：[反向图片搜索](https://github.com/milvus-io/bootcamp/tree/master/solutions/reverse_image_search/quick_deploy)

在这个工作流程中，我们可以使用像 [Towhee](https://github.com/towhee-io/towhee) 这样的开源框架来利用像 `ResNet-50` 这样的预训练模型，并从图像中提取矢量，在 Milvus 中轻松存储和索引这些矢量，还可以在 `MySQL` 数据库中存储图像 `id` 到实际图片的映射。一旦数据被编入索引，我们就可以轻松上传任何新图像，并使用 Milvus 进行大规模图像搜索。下图显示了一个视觉图像搜索示例。

![](img/02b911dcce570ee9bba6e035a059b15d.png)

示例视觉搜索示例；来源：[反向图片搜索](https://github.com/milvus-io/bootcamp/tree/master/solutions/reverse_image_search/quick_deploy)

> [感谢 Milvus，一定要看看 GitHub 上开源的详细教程。](https://github.com/milvus-io/bootcamp/tree/master/solutions/reverse_image_search/quick_deploy)

# 结论

在这篇文章中，我们已经讨论了相当多的内容。我们从使用 Milvus（一个开源矢量数据库）来大规模表示非结构化数据、利用矢量和矢量相似性搜索的挑战开始。我们讨论了 Milvus 如何构建的细节和为其提供动力的关键组件，以及如何解决现实世界问题的蓝图，即使用 Milvus 进行视觉图像搜索。一定要试一试，开始用 [Milvus](https://milvus.io/) 解决你自己的现实世界问题！

本文内容改编自我在 Milvus 博客上的[文章](https://milvus.io/blog/scalable-and-blazing-fast-similarity-search-with-milvus-vector-database.md)。

> 喜欢这篇文章吗？请[联系我](https://www.linkedin.com/in/dipanzan/)讨论更多信息或给出反馈！

[## Dipanjan Sarkar - 首席数据科学家 - SIT 学院 | LinkedIn

### 应大众的要求，我最近重新开放了数据科学和职业的（付费）咨询和指导会议…

www.linkedin.com](https://www.linkedin.com/in/dipanzan/)
