
# NLP 密码 | 12.06.20

> 原文：<https://pub.towardsai.net/the-nlp-cypher-12-06-20-875970ac64e8?source=collection_archive---------1----------------------->

![](img/c679655dc9dc57f3ae6b4f3d4c4fbfd9.png)

沼泽景观(Bril)

## 自然语言处理每周时事通讯

## 猎户星座

嘿，欢迎回来！随着 NeurIPS 今天发布，本周将有大量 NLP 要讨论。在过去的几天里，通常的嫌疑人打开了研究论文的消防水管。看一看👇

[](https://blog.ml.cmu.edu/2020/12/04/carnegie-mellon-university-at-neurips-2020/) [## 卡内基梅隆大学 NeurIPS 2020
### 卡内基梅隆大学自豪地在第 34 届神经信息处理会议上提交 88 篇论文…
blog.ml.cmu.edu](https://blog.ml.cmu.edu/2020/12/04/carnegie-mellon-university-at-neurips-2020/)

[](https://openai.com/neurips-2020/) [## NeurIPS 2020 上的 OpenAI
### 在我们的虚拟展台进行现场演示和讨论。
openai.com](https://openai.com/neurips-2020/)

[](https://www.microsoft.com/en-us/research/event/neurips-2020/?ocid=msr_event_evpg_neurips_tw) [## 微软在 NeurIPS 2020 -微软研究院
### 微软很高兴赞助并参加第 34 届神经信息处理系统年会…
www.microsoft.com](https://www.microsoft.com/en-us/research/event/neurips-2020/?ocid=msr_event_evpg_neurips_tw)

[## NeurIPS 2020 的 Salesforce 研究
### 今年标志着第 34 届神经信息处理系统(NeurIPS)年会的第一次…
博客.爱因斯坦. ai](https://blog.einstein.ai/salesforce-research-at-neurips-2020/)

**超级骗子 NLP 回购✌**

我们最近为[超级骗子 NLP 回购](https://notebooks.quantumstat.com/)做出了惊人的贡献，增加了 47 台笔记本电脑，使我们的总数达到 313 台！增加了一个不错的笔记本选择，包括适配器、NEMO 库、GEDI·GPT-2 和用于语义解析的 PERIN。我要感谢 Abhilash Majumder & Eyal Gruss 做出的巨大贡献！😎

哦，EMNLP 还没有消失，Eric Wallace 等人发布了他在 NLP 模型预测的可解释性会议上的幻灯片。

## 总有机碳

> (1)可解释性概述
> (2)输入的哪些部分导致了预测？
> (3)什么样的决策规则导致了预测？
> (4)哪些训练实例导致了一个预测？
> (5)实施解释
> (6)开放性问题

解密的

# Jraph | DeepMind 的 GNN 图书馆

虽然 DeepMind 没有解决蛋白质折叠方面的老问题，但他们刚刚发布了一个 GNN 库(在 jax 中)。它可能在每个人的雷达下飞过…

以下是处理图形元组的基本脚本:

[](https://github.com/deepmind/jraph/blob/master/jraph/examples/basic.py) [## deepmind/jraph
### Permalink GitHub 是 5000 多万开发人员的家园，他们一起工作来托管和审查代码、管理项目以及…
github.com](https://github.com/deepmind/jraph/blob/master/jraph/examples/basic.py)

**El GitHub**

[](https://github.com/deepmind/jraph) [## deepmind/jraph
### Jraph(发音为 giraffe)是一个轻量级库，用于在 jax 中使用图形神经网络。它提供了一个数据…
github.com](https://github.com/deepmind/jraph)

# Kaggle 数据科学和 ML 2020 调查

大家最喜欢的数据科学调查出炉了:

**TL；博士**

> 最受欢迎的学习资源。
> 许多数据科学家在小公司(少于 50 名员工)工作。
> 哇，Jupyter 是数据科学领域的首选 IDE😬)。
> 只有 15%的人认为变压器是最常用的模型架构。
> AWS 领先云计算，但谷歌排在第二位，(这是一个惊喜，我会猜到 Azure)。
> 冲浪板比我想象的更受欢迎。

**调查**

[## 2020 年数据科学和机器学习的现状
### 下载我们的执行摘要，了解当今工作数据科学家及其工具的概况
www.kaggle.com](https://www.kaggle.com/kaggle-survey-2020)

# 数据流

来自 Google Cloud 的博客(包含代码片段)讨论了如何为您的 ML 模型创建数据管道。它着重于批处理、单例模型模式，以及处理线程/处理。对于在企业中部署的人员来说，这是一本很有帮助的读物。

[](https://cloud.google.com/blog/products/data-analytics/ml-inference-in-dataflow-pipelines) [## 数据流管道中的 ML 推理
### 在这篇博客中，我们讨论了运行远程/本地推理调用的一些模式，包括；配料……
cloud.google.com](https://cloud.google.com/blog/products/data-analytics/ml-inference-in-dataflow-pipelines)

# MSFP |用于高效推断的数据类型

微软发明了一种新的数据类型，用于数据表示，重点是改善模型推理过程中的延迟，称为… MSFP。

> [MSFP]使点积运算(矩阵-矩阵和矩阵-向量乘法运算符的核心，对 DNN 推理至关重要)的执行效率几乎与整数数据类型相同，但精确度与浮点相当。

显然，微软在脑波项目中使用了 MSFP，他们在云中实时生产规模的 DNN 推理。随着模型变得越来越大，大技术在如何处理生产中的规模和推理方面变得越来越聪明。

[](https://www.microsoft.com/en-us/research/blog/a-microsoft-custom-data-type-for-efficient-inference/) [## 用于高效推理的 Microsoft 自定义数据类型- Microsoft Research
### 人工智能在许多微软产品中扮演着越来越重要的角色，如必应和 Office 365。在某些情况下…
www.microsoft.com](https://www.microsoft.com/en-us/research/blog/a-microsoft-custom-data-type-for-efficient-inference/)

# 推荐者更新

几个简讯前，当我们第一次谈到 TensorFlow 的推荐库时，我真的很兴奋，但 TF 通过建立深度学习推荐模型“可以在毫秒内从数百万人中检索出最佳候选人”，加大了赌注。👀

它使用谷歌今年夏天发布的 ScaNN 库，你可以在这里查看回购：<https://github.com/google-research/google-research/tree/master/scann>

他们更新的第二部分是他们对 DCN(深度交叉网络)模型的利用。

![](img/d68b97295e064b1fccd3aaea45ce6eec.png)

[](https://blog.tensorflow.org/2020/11/tensorflow-recommenders-scalable-retrieval-feature-interaction-modelling.html) [## TensorFlow 推荐器:可扩展检索和特征交互建模
### 2020 年 11 月 30 日——由王若希、菲尔·孙、拉凯什·希瓦娜和马切伊·库拉(谷歌)于 9 月发布，我们…
blog.tensorflow.org](https://blog.tensorflow.org/2020/11/tensorflow-recommenders-scalable-retrieval-feature-interaction-modelling.html)

# 回购密码👨‍💻

## 引起我们兴趣的一系列报道/论文👁

## DframCy

> DframCy 提供了干净的 API 来将 spaCy 的语言注释、匹配器和短语匹配器信息转换成 Pandas dataframe。

[](https://github.com/yash1994/dframcy) [## yash1994/dframcy
### DframCy 是一个轻量级的实用模块，用于将 Pandas 数据框架集成到 spaCy 的语言注释和训练…
github.com](https://github.com/yash1994/dframcy)

## Wolfram 的模型仓库

Wolfram 有自己的深度学习模型中枢。本周早些时候，当我看到 Wolfram 的一条推文时，偶然发现了这条。🙈

[## Wolfram 神经网络知识库
### Wolfram 神经网络库是一个公共资源，它包含了越来越多的经过培训和未经培训的…
resources.wolframcloud.com](https://resources.wolframcloud.com/NeuralNetRepository/)

## 小说 2 图

> 该算法接收一本书，并发现主要人物和人物之间的主要关系。

老掉牙但很好。

[](https://github.com/IDSIA/novel2graph) [## IDSIA/novel2graph
### 该算法接收一本书，它发现主要人物，人物之间的主要关系和更强大的…
github.com](https://github.com/IDSIA/novel2graph)

## 埃奇伯特

关于内存和延迟改进的新研究论文 w/r/t BERT 推断利用了压缩和模型体系结构中的多种技术。作者宣称“在不到 1% pt 的情况下，分别实现了高达 2.4 倍和 13.4 倍的推理延迟和内存节省。准确性下降。”👀

**论文**：<https://arxiv.org/pdf/2011.14203.pdf>

## OCR 和深度学习

几周前，我在 LinkedIn 上发布了一个关于当前 OCR 技术的问题，引起了我的朋友们的热烈讨论。本周，我发现了这个👇。赢了！

**论文**：<https://arxiv.org/pdf/2011.13534.pdf>

# 基于 BERT 的长文本分类

希望对每个文档超过 250 个单词的文本文档进行分类？

**笔记本**(🔥)

[](https://github.com/ArmandDS/bert_for_long_text/blob/master/final_bert_long_docs.ipynb) [## 阿曼德斯/伯特 _for_long_text
### Permalink GitHub 是 5000 多万开发人员的家园，他们一起工作来托管和审查代码、管理项目以及…
github.com](https://github.com/ArmandDS/bert_for_long_text/blob/master/final_bert_long_docs.ipynb)

**博客**

[](https://medium.com/@armandj.olivares/using-bert-for-classifying-documents-with-long-texts-5c3e7b04573d) [## 使用 BERT 对长文本文档进行分类
### 如何针对超过几个单词或句子的输入微调 Bert
medium.com](https://medium.com/@armandj.olivares/using-bert-for-classifying-documents-with-long-texts-5c3e7b04573d)

# 本周数据集:XED

# 这是什么？

一个多语言数据集，由 OPUS 中带有情感注释的电影字幕组成，用于情感分析。该任务被公式化为多标签分类。

# 它在哪里？

[](https://github.com/Helsinki-NLP/XED) [## 赫尔辛基-NLP/XED
### 这是 XED 数据集。该数据集由 OPUS 中带有情感注释的电影字幕组成。我们使用 Plutchik 的 8 核…
github.com](https://github.com/Helsinki-NLP/XED)

> 每周日，我们都会对来自世界各地研究人员的 NLP 新闻和代码进行一次每周综述。
> 如需完整报道，请关注我们的 Twitter: [@Quantum_Stat](http://twitter.com/Quantum_Stat)

![](img/57b723ac2e55f809c5d41ff2bf260783.png)

[量子统计](https://quantumstat.com)
