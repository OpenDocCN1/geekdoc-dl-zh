

O'REILLY®

修订版

# 使用Transformer进行自然语言处理

基于Hugging Face构建语言应用

![](img/5a3afccbac19a77dd92544d26c81e0e9_0_0.png)

刘易斯·滕斯特尔、
莱安德罗·冯·韦拉
和托马斯·沃尔夫

# 使用Transformer进行自然语言处理

自2017年问世以来，Transformer架构迅速成为在各种自然语言处理任务中取得最先进成果的主流架构。如果你是数据科学家或程序员，这本现已全面修订为彩色版的实用书籍将向你展示如何使用基于Python的深度学习库Hugging Face Transformers来训练和扩展这些大型模型。

Transformer已被用于撰写逼真的新闻报道、改进Google搜索查询，甚至创建会讲冷笑话的聊天机器人。在这本指南中，作者刘易斯·滕斯特尔、莱安德罗·冯·韦拉和托马斯·沃尔夫（他们也是Hugging Face Transformers的创建者之一）采用实践方法，教你Transformer的工作原理以及如何将其集成到你的应用中。你将快速了解它们能帮助你解决的各种任务。

- 为核心NLP任务（如文本分类、命名实体识别和问答）构建、调试和优化Transformer模型
- 学习如何将Transformer用于跨语言迁移学习
- 在标注数据稀缺的真实场景中应用Transformer
- 使用蒸馏、剪枝和量化等技术使Transformer模型高效部署
- 从头开始训练Transformer，并学习如何扩展到多GPU和分布式环境

> “这本关于卓越Transformer库的杰出著作——清晰度的典范！”
—杰瑞米·霍华德
fast.ai联合创始人，昆士兰大学教授

> “对现代NLP最核心库的一份精彩、清晰而深刻的指南。强烈推荐！”
—克里斯托弗·曼宁
斯坦福大学Thomas M. Siebel机器学习教授

刘易斯·滕斯特尔是Hugging Face的机器学习工程师。他目前的工作重点是为NLP社区开发工具并教授人们如何有效使用它们。

莱安德罗·冯·韦拉是Hugging Face开源团队的机器学习工程师，主要负责代码生成模型和社区推广工作。

托马斯·沃尔夫是Hugging Face的首席科学官兼联合创始人。他的团队致力于推动和普及AI研究。

## 对*《使用Transformer进行自然语言处理》*的赞誉

预训练Transformer语言模型席卷了NLP领域，而🤗 Transformers等库则使其使用起来更加便捷。还有谁比该库的创建者更能教你如何利用NLP的最新突破呢？*《使用Transformer进行自然语言处理》*是一部力作，反映了其作者在工程和研究方面的深厚专业知识。这是一本罕见的书，既提供了实质性的广度和深度见解，又巧妙地将研究进展与现实世界的应用以易于理解的方式融合在一起。本书对当前NLP中最重要的方法和应用进行了深入的介绍，涵盖从多语言到高效模型，从问答到文本生成。每一章都提供了基于丰富代码示例的细致概述，突出了最佳实践以及实际考量，使你能够将专注于研究的模型应用于有影响力的现实世界。无论你是NLP新手还是资深人士，这本书都将加深你的理解，并加速你开发和部署最先进模型的过程。

> —塞巴斯蒂安·鲁德，Google DeepMind

Transformer改变了我们进行NLP的方式，而Hugging Face则开创了我们在产品和研究中使用Transformer的方法。来自Hugging Face的刘易斯·滕斯特尔、莱安德罗·冯·韦拉和托马斯·沃尔夫合著了这本及时的著作，为这一关键主题提供了便捷且实践性的介绍。本书为Transformer机制提供了坚实的概念基础，介绍了Transformer的多样性、Transformer的应用以及训练和将Transformer投入生产的实际问题。阅读了本书的部分章节后，凭借其内容的深度和清晰的呈现，我确信这将是任何有兴趣学习Transformer（特别是自然语言处理）的人的首选资源。

> —德利普·拉奥，《使用PyTorch进行自然语言处理和深度学习》作者

> 化繁为简。这是一本关于NLP、Transformer及其不断发展的生态系统（Hugging Face）的罕见而珍贵的书。无论这些对你来说仍然是流行语，还是你已经对其有了扎实的掌握，作者都将引导你，以幽默、科学的严谨性和大量的代码示例，深入探索这项最酷技术的最深层秘密。从“现成的预训练”到“从头定制”的模型，从性能到缺失标签问题，作者几乎涵盖了机器学习工程师在现实生活中遇到的每一个难题，并提供了最先进的解决方案，使这本书注定在未来几年内成为该领域的标准。

—卢卡·佩罗齐博士，数据科学与机器学习
埃森哲副经理

修订版

# 使用Transformer进行自然语言处理

基于Hugging Face构建语言应用

刘易斯·滕斯特尔、莱安德罗·冯·韦拉和托马斯·沃尔夫

奥雷利安·热龙作序

北京 • 波士顿 • 法纳姆 • 塞瓦斯托波尔 • 东京

![](img/5a3afccbac19a77dd92544d26c81e0e9_4_0.png)

# 使用Transformer进行自然语言处理

作者：刘易斯·滕斯特尔、莱安德罗·冯·韦拉和托马斯·沃尔夫

版权所有 © 2022 刘易斯·滕斯特尔、莱安德罗·冯·韦拉和托马斯·沃尔夫。保留所有权利。

印刷于美国。

由O'Reilly Media, Inc.出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O'Reilly书籍可用于教育、商业或销售推广用途。大多数图书也提供在线版本（[http://oreilly.com](http://oreilly.com)）。欲了解更多信息，请联系我们的企业/机构销售部门：800-998-9938或*corporate@oreilly.com*。

**策划编辑：** 丽贝卡·诺瓦克
**开发编辑：** 梅丽莎·波特
**制作编辑：** 凯瑟琳·托泽
**文字编辑：** 雷切尔·黑德
**校对：** 金·科弗

**索引编制：** Potomac Indexing, LLC
**内页设计：** 大卫·富塔托
**封面设计：** 凯伦·蒙哥马利
**插图：** 克里斯塔·兰茨

2022年2月：第一版
2022年5月：修订彩色版

## 修订版修订历史

2022-05-27：首次发布

发布详情请参见 [http://oreilly.com/catalog/errata.csp?isbn=9781098136796](http://oreilly.com/catalog/errata.csp?isbn=9781098136796)。

O'Reilly标志是O'Reilly Media, Inc.的注册商标。*《使用Transformer进行自然语言处理》*、封面图片及相关商业外观是O'Reilly Media, Inc.的商标。

本书所表达的观点为作者个人观点，不代表出版商的观点。虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏不承担任何责任，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权的约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-13679-6

[LSI]

## 目录

- 前言.......................................................... xi
- 序言............................................................. xv
- 1. 你好，Transformer................................................ 1
    - 编码器-解码器框架.................................... 2
    - 注意力机制.............................................. 4
    - NLP中的迁移学习.......................................... 6
    - Hugging Face Transformers：弥合鸿沟....................... 9
    - Transformer应用概览................................ 10
        - 文本分类........................................... 10
        - 命名实体识别...................................... 11
        - 问答............................................. 12
        - 摘要生成.................................................. 13
        - 翻译.................................................... 13
        - 文本生成................................................ 14
    - Hugging Face生态系统........................................ 15
        - Hugging Face Hub........................................... 16
        - Hugging Face Tokenizers........................................ 17
        - Hugging Face Datasets.......................................... 18
        - Hugging Face Accelerate........................................ 18
    - Transformer的主要挑战.................................. 19
    - 总结........................................................ 20
- 2. 文本分类............................................... 21
    - 数据集........................................................ 22
        - 初识Hugging Face Datasets.......................... 23
        - 从数据集到数据框.................................... 26

## 2. 文本分类

- 查看类别分布 27
- 我们的推文有多长？ 28
- 从文本到词元 29
- 字符词元化 29
- 词词元化 31
- 子词词元化 33
- 对整个数据集进行词元化 35
- 训练文本分类器 36
- 将Transformer用作特征提取器 38
- 微调Transformer 45
- 结论 54

## 3. Transformer剖析

- Transformer架构 57
- 编码器 60
- 自注意力 61
- 前馈层 70
- 添加层归一化 71
- 位置嵌入 73
- 添加分类头 75
- 解码器 76
- 认识Transformer 78
- Transformer生命之树 78
- 编码器分支 79
- 解码器分支 82
- 编码器-解码器分支 83
- 结论 84

## 4. 多语言命名实体识别

- 数据集 88
- 多语言Transformer 92
- 深入了解词元化 93
- 词元化器流水线 94
- SentencePiece词元化器 95
- 用于命名实体识别的Transformer 96
- Transformer模型类剖析 98
- 主体与头部 98
- 为词元分类创建自定义模型 99
- 加载自定义模型 101
- 为NER词元化文本 103
- 性能度量 105
- 微调XLM-RoBERTa 106
- 错误分析 108
- 跨语言迁移 115
- 何时零样本迁移有意义？ 116
- 同时在多种语言上微调 118
- 与模型小部件交互 121
- 结论 121

## 5. 文本生成

- 生成连贯文本的挑战 125
- 贪心搜索解码 127
- 束搜索解码 130
- 采样方法 134
- Top-k和核采样 136
- 哪种解码方法最好？ 140
- 结论 140

## 6. 摘要

- CNN/DailyMail数据集 141
- 文本摘要流水线 143
- 摘要基线 143
- GPT-2 144
- T5 144
- BART 145
- PEGASUS 145
- 比较不同摘要 146
- 衡量生成文本的质量 148
- BLEU 148
- ROUGE 152
- 在CNN/DailyMail数据集上评估PEGASUS 154
- 训练摘要模型 157
- 在SAMSum上评估PEGASUS 158
- 微调PEGASUS 158
- 生成对话摘要 162
- 结论 163

## 7. 问答

- 构建基于评论的问答系统 166
- 数据集 167
- 从文本中提取答案 173
- 使用Haystack构建问答流水线 181
- 改进我们的问答流水线 189
- 评估检索器 189
- 评估阅读器 196
- 领域适应 199
- 评估整个问答流水线 203
- 超越抽取式问答 205
- 结论 207

## 8. 让Transformer在生产环境中高效运行 209

- 以意图检测为例 210
- 创建性能基准 212
- 通过知识蒸馏使模型更小 217
- 用于微调的知识蒸馏 217
- 用于预训练的知识蒸馏 220
- 创建知识蒸馏训练器 220
- 选择良好的学生初始化 222
- 使用Optuna寻找良好的超参数 226
- 对我们的蒸馏模型进行基准测试 229
- 通过量化使模型更快 230
- 对我们的量化模型进行基准测试 236
- 使用ONNX和ONNX Runtime优化推理 237
- 通过权重剪枝使模型更稀疏 243
- 深度神经网络中的稀疏性 244
- 权重剪枝方法 244
- 结论 248

## 9. 处理少量或无标签数据 249

- 构建GitHub问题标签器 251
- 获取数据 252
- 准备数据 253
- 创建训练集 257
- 创建训练切片 259
- 实现朴素基线 260
- 处理无标签数据 263
- 处理少量标签 271
- 数据增强 271
- 使用嵌入作为查找表 275
- 微调普通Transformer 284
- 使用提示进行上下文学习和少样本学习 288
- 利用无标签数据 289
- 微调语言模型 289
- 微调分类器 293
- 高级方法 295
- 结论 297

## 10. 从头训练Transformer

- 大型数据集及其获取途径
- 构建大规模语料库的挑战
- 构建自定义代码数据集
- 处理大型数据集
- 将数据集添加到Hugging Face Hub
- 构建词元化器
- 词元化器模型
- 衡量词元化器性能
- 用于Python的词元化器
- 训练词元化器
- 在Hub上保存自定义词元化器
- 从头训练模型
- 预训练目标的故事
- 初始化模型
- 实现数据加载器
- 定义训练循环
- 训练运行
- 结果与分析
- 结论

## 11. 未来方向

- 扩展Transformer
- 扩展定律
- 扩展的挑战
- 请注意！
- 稀疏注意力
- 线性化注意力
- 超越文本
- 视觉
- 表格
- 多模态Transformer
- 语音转文本
- 视觉与文本
- 未来何去何从？

## 索引

## 前言

当你阅读这些文字时，一个奇迹正在发生：页面上的这些弯弯曲曲的符号正在穿越你的大脑皮层，转化为词语、概念和情感。我于2021年11月写下的想法，此刻已成功侵入你的大脑。如果它们能抓住你的注意力，并在这个严酷且竞争激烈的环境中存活足够长的时间，那么当你与他人分享这些想法时，它们或许有机会再次繁衍。多亏了语言，思想变成了空中传播的、极具传染性的脑部病菌——而且没有疫苗可用。

幸运的是，大多数脑部病菌是无害的，¹ 而少数则非常有用。事实上，人类的脑部病菌构成了我们最宝贵的两种财富：知识和文化。正如没有健康的肠道细菌我们就无法正常消化一样，没有健康的脑部病菌我们也无法正常思考。你的大部分想法实际上并不属于你：它们在感染你之前，已经在许多其他大脑中产生、发展和演化。因此，如果我们想构建智能机器，就需要找到一种方法来感染它们。

好消息是，过去几年里另一个奇迹正在展开：深度学习的几项突破催生了强大的语言模型。既然你在读这本书，你可能已经见过这些语言模型的一些惊人演示，比如GPT-3，只需给它一个简短的提示，如“一只青蛙遇到一只鳄鱼”，它就能写出一个完整的故事。虽然它还远非莎士比亚，但有时很难相信这些文本是由人工神经网络写出来的。事实上，GitHub的Copilot系统正在帮助我写下这些文字：你永远无法知道我真正写了多少。

这场革命远不止于文本生成。它涵盖了自然语言处理（NLP）的整个领域，从文本分类到摘要、翻译、问答、聊天机器人、自然语言理解（NLU）等等。只要有语言、语音或文本的地方，就有NLP的应用。你已经可以向手机询问明天的天气，或者与虚拟帮助台助手聊天以解决问题，或者从搜索引擎中获得似乎真正理解你查询的有意义结果。但这项技术如此新颖，最好的可能尚未到来。

像大多数科学进步一样，NLP领域的这场近期革命建立在数百位无名英雄的辛勤工作之上。但其成功的三个关键要素确实脱颖而出：

- *Transformer*是一种神经网络架构，于2017年在一篇名为“Attention Is All You Need”的开创性论文中提出，由谷歌研究人员团队发表。短短几年内，它席卷了整个领域，击败了通常基于循环神经网络（RNN）的先前架构。Transformer架构非常擅长捕捉长序列数据中的模式并处理海量数据集——以至于它的应用现在已远远超出NLP领域，例如扩展到图像处理任务。
- 在大多数项目中，你无法获得一个巨大的数据集来从头训练模型。幸运的是，通常可以下载一个在通用数据集上*预训练*过的模型：然后你只需要在自己的（小得多的）数据集上对其进行微调。预训练自2010年代初以来一直是图像处理的主流，但在NLP中，它仅限于无上下文的词嵌入（即单个词的密集向量表示）。例如，“bear”这个词在“teddy bear”和“to bear”中具有相同的预训练嵌入。然后，在2018年，几篇论文提出了完整的语言模型，可以进行预训练并针对各种NLP任务进行微调；这彻底改变了游戏规则。
- 像Hugging Face这样的*模型中心*也改变了游戏规则。在早期，预训练模型只是随意发布，因此不容易找到你需要的东西。墨菲定律保证了PyTorch用户只会找到TensorFlow模型，反之亦然。而当你确实找到一个模型时，弄清楚如何微调它也并非总是容易。这就是Hugging Face的Transformers库的用武之地：它是开源的，同时支持TensorFlow和PyTorch，并且可以轻松地从Hugging Face Hub下载最先进的预训练模型，为你的任务进行配置，在你的数据集上进行微调，并进行评估。该库的使用正在快速增长：2021年第四季度，有超过五千个组织使用它，并且每月通过pip安装超过四百万次。此外，该库及其生态系统正在超越NLP领域：图像处理模型也可用。你还可以从Hub下载大量数据集来训练或评估你的模型。

那么，你还能要求什么呢？嗯，就是这本书！它由Hugging Face的开源开发者撰写——包括Transformers库的创建者！——并且它本书内容之广博与深入，令人叹为观止。它涵盖了从Transformer架构本身，到Transformers库及其整个生态系统的所有内容。我尤其欣赏其注重实践的方法：你可以跟随Jupyter笔记本进行操作，所有代码示例都直截了当、易于理解。作者们在训练超大型Transformer模型方面拥有丰富经验，并提供了大量确保一切高效运行的技巧与窍门。最后但同样重要的是，他们的写作风格直接而生动：读起来就像小说一样引人入胜。

总之，我非常享受阅读这本书，我相信你也会如此。任何对构建具备最先进语言处理功能产品感兴趣的人，都需要阅读它。书中充满了所有正确的思想萌芽！

— Aurélien Géron
2021年11月，新西兰奥克兰

## 前言

自2017年问世以来，Transformer已成为学术界和工业界处理各种自然语言处理（NLP）任务的事实标准。你可能在不知不觉中，今天就已经与Transformer交互过了：谷歌现在使用BERT来更好地理解用户的搜索查询，从而增强其搜索引擎。同样，OpenAI的GPT系列模型因其生成类人文本和图像的能力，也屡次成为主流媒体的头条新闻。¹ 这些Transformer现在为GitHub Copilot等应用提供支持，如图P-1所示，它可以将注释转换为源代码，自动为你创建一个神经网络！

那么，Transformer究竟是什么，能在几乎一夜之间改变了这个领域？与许多伟大的科学突破一样，它是当时研究界酝酿的几个想法的综合，比如*注意力*、*迁移学习*和*扩大神经网络规模*。

但无论多么有用，任何花哨的新方法要在工业界获得广泛采用，都需要工具使其易于使用。🤗 Transformers库及其周边生态系统应运而生，它使从业者能够轻松地使用、训练和共享模型。这极大地加速了Transformer的采用，目前已有超过五千个组织使用该库。在本书中，我们将指导你如何为实际应用训练和优化这些模型。

1 NLP研究人员倾向于用《芝麻街》中的角色来命名他们的创造物。我们将在第1章解释所有这些缩写词的含义。

```python
# Create a convolutional neural network to classify MNIST images in PyTorch.
class ConvNet(nn.Module):
    def __init__(self):
        super(ConvNet, self).__init__()
        self.conv1 = nn.Conv2d(1, 10, kernel_size=5)
        self.conv2 = nn.Conv2d(10, 20, kernel_size=5)
        self.conv2_drop = nn.Dropout2d()
        self.fc1 = nn.Linear(320, 50)
        self.fc2 = nn.Linear(50, 10)

    def forward(self, x):
        x = F.relu(F.max_pool2d(self.conv1(x), 2))
        x = F.relu(F.max_pool2d(self.conv2_drop(self.conv2(x)), 2))
        x = x.view(-1, 320)
        x = F.relu(self.fc1(x))
        x = F.dropout(x, training=self.training)
        x = self.fc2(x)
        return F.log_softmax(x, dim=1)
```

图P-1. GitHub Copilot的一个示例，其中，给定任务的简要描述，应用程序为整个类提供了建议（`class`之后的所有内容都是自动生成的）

## 本书适合谁阅读？

本书面向数据科学家和机器学习工程师，他们可能听说过涉及Transformer的最新突破，但缺乏深入的指南来帮助他们将这些模型应用于自己的用例。本书并非机器学习入门读物，我们假设你熟悉Python编程，并对PyTorch和TensorFlow等深度学习框架有基本了解。我们还假设你有一些在GPU上训练模型的实践经验。尽管本书侧重于🤗 Transformers的PyTorch API，但第2章会向你展示如何将所有示例转换为TensorFlow。

以下资源为本书涵盖的主题提供了良好的基础。我们假设你的技术水平大致与它们相当：

- *Hands-On Machine Learning with Scikit-Learn and TensorFlow*，作者：Aurélien Géron（O’Reilly）
- *Deep Learning for Coders with fastai and PyTorch*，作者：Jeremy Howard和Sylvain Gugger（O’Reilly）
- *Natural Language Processing with PyTorch*，作者：Delip Rao和Brian McMahan（O’Reilly）
- *The Hugging Face Course*，由Hugging Face开源团队提供

## 你将学到什么

本书的目标是让你能够构建自己的语言应用。为此，它侧重于实际用例，并仅在必要时深入探讨理论。本书的风格是实践性的，我们强烈建议你通过亲自运行代码示例来进行实验。

本书涵盖了Transformer在NLP中的所有主要应用，每一章（少数例外）都专注于一项任务，并结合一个实际用例和数据集。每一章还介绍了一些额外的概念。以下是我们将涵盖的任务和主题的高层概述：

- 第1章，*你好，Transformer*，介绍Transformer并将其置于背景中。它还提供了Hugging Face生态系统的介绍。
- 第2章，*文本分类*，专注于情感分析任务（一个常见的文本分类问题），并介绍Trainer API。
- 第3章，*Transformer剖析*，更深入地探讨Transformer架构，为你学习后续章节做好准备。
- 第4章，*多语言命名实体识别*，专注于在多种语言的文本中识别实体的任务（一个标记分类问题）。
- 第5章，*文本生成*，探索Transformer模型生成文本的能力，并介绍解码策略和评估指标。
- 第6章，*摘要生成*，深入探讨文本摘要这一复杂的序列到序列任务，并探索用于此任务的评估指标。
- 第7章，*问答系统*，专注于构建基于评论的问答系统，并介绍使用Haystack进行检索。
- 第8章，*让Transformer在生产环境中高效运行*，专注于模型性能。我们将研究意图检测任务（一种序列分类问题），并探索知识蒸馏、量化和剪枝等技术。
- 第9章，*处理少量或无标签数据*，探讨在缺乏大量标注数据的情况下提高模型性能的方法。我们将构建一个GitHub问题标签器，并探索零样本分类和数据增强等技术。
- 第10章，*从头训练Transformer*，向你展示如何从头构建和训练一个用于自动补全Python源代码的模型。我们将研究数据集流式处理和大规模训练，并构建我们自己的分词器。
- 第11章，*未来方向*，探讨Transformer面临的挑战以及该领域研究的一些令人兴奋的新方向。

🤗 Transformers为使用和训练Transformer模型提供了多个抽象层次。我们将从易于使用的管道开始，这些管道允许我们只需几行代码就能将文本示例传递给模型并检查预测结果。然后我们将转向分词器、模型类和Trainer API，这些工具允许我们为自己的用例训练模型。之后，我们将向你展示如何用🤗 Accelerate库替换Trainer，该库让我们完全控制训练循环，并允许我们完全从头开始训练大规模Transformer！尽管每一章基本上是独立的，但后面章节的任务难度会增加。因此，我们建议从第1章和第2章开始，然后再深入你最感兴趣的主题。

除了🤗 Transformers和🤗 Accelerate，我们还将广泛使用🤗 Datasets，它与其他库无缝集成。🤗 Datasets提供了与Pandas类似的数据处理功能，但它是从头开始设计用于处理大型数据集和机器学习的。

有了这些工具，你就有了一切所需，可以应对几乎任何NLP挑战！

## 软件和硬件要求

由于本书的实践性，我们强烈建议你在阅读每一章时运行代码示例。由于我们处理的是Transformer，你需要一台配备NVIDIA GPU的计算机来训练这些模型。幸运的是，有几个免费的在线选项可供使用，包括：

- Google Colaboratory
- Kaggle Notebooks
- Paperspace Gradient Notebooks

要运行示例，你需要遵循我们在本书GitHub仓库中提供的安装指南。你可以在 https://github.com/nlp-with-transformers/notebooks 找到该指南和代码示例。

![](img/5a3afccbac19a77dd92544d26c81e0e9_19_0.png)

我们使用NVIDIA Tesla P100 GPU（具有16GB内存）开发了大部分章节。一些免费平台提供的GPU内存较少，因此在训练模型时你可能需要减小批量大小。

## 本书中使用的约定

本书使用以下排版约定：

*斜体*
表示新术语、URL、电子邮件地址、文件名和文件扩展名。

等宽字体
用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**等宽粗体**
显示用户应按原样输入的命令或其他文本。

*等宽斜体*
显示应替换为用户提供的值或由上下文确定的值的文本。

![](img/5a3afccbac19a77dd92544d26c81e0e9_20_0.png)

此元素表示提示或建议。

![](img/5a3afccbac19a77dd92544d26c81e0e9_20_1.png)

此元素表示一般说明。

![](img/5a3afccbac19a77dd92544d26c81e0e9_20_2.png)

此元素表示警告或注意事项。

## 使用代码示例

补充材料（代码示例、练习等）可从 https://github.com/nlp-with-transformers/notebooks 下载。

如果您对代码示例有技术问题或遇到问题，请发送电子邮件至 bookquestions@oreilly.com。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制代码的大部分，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O'Reilly 书籍中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量的示例代码纳入您的产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*Natural Language Processing with Transformers* by Lewis Tunstall, Leandro von Werra, and Thomas Wolf (O’Reilly). Copyright 2022 Lewis Tunstall, Leandro von Werra, and Thomas Wolf, 978-1-098-13679-6.”

如果您觉得您对代码示例的使用超出了合理使用或上述许可的范围，请随时通过 [permissions@oreilly.com](mailto:permissions@oreilly.com) 联系我们。

## O'Reilly 在线学习

![](img/5a3afccbac19a77dd92544d26c81e0e9_21_0.png)

40 多年来，*O'Reilly Media* 一直提供技术和商业培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O'Reilly 的在线学习平台为您提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频。更多信息，请访问 [http://oreilly.com](http://oreilly.com)。

## 如何联系我们

请将有关本书的评论和问题寄给出版商：

O’Reilly Media, Inc.
1005 Gravenstein Highway North
Sebastopol, CA 95472
800-998-9938 (in the United States or Canada)
707-829-0515 (international or local)
707-829-0104 (fax)

我们为本书设有一个网页，其中列出了勘误、示例和任何其他信息。您可以通过 [https://oreil.ly/nlp-with-transformers](https://oreil.ly/nlp-with-transformers) 访问此页面。

发送电子邮件至 *bookquestions@oreilly.com* 评论或提出有关本书的技术问题。

有关我们书籍和课程的新闻和信息，请访问 *http://oreilly.com*。

在 Facebook 上找到我们：*http://facebook.com/oreilly*

在 Twitter 上关注我们：*http://twitter.com/oreillymedia*

在 YouTube 上观看我们：*http://youtube.com/oreillymedia*

## 致谢

撰写一本关于机器学习领域发展最快的主题之一的书籍，离不开许多人的帮助。我们感谢出色的 O'Reilly 团队，特别是 Melissa Potter、Rebecca Novack 和 Katherine Tozer 的支持和建议。本书还受益于出色的审稿人，他们花费了无数小时为我们提供了宝贵的反馈。我们特别感谢 Luca Perozzi、Hamel Husain、Shabie Iqbal、Umberto Lupo、Malte Pietsch、Timo Möller 和 Aurélien Géron 的详细审阅。我们感谢 *deepset* 的 Branden Chan 帮助扩展 Haystack 库以支持*第 7 章*中的用例。本书中精美的插图归功于出色的 *Christa Lanz*——感谢您让这本书格外特别。我们也很幸运得到了整个 Hugging Face 团队的支持。非常感谢 Quentin Lhoest 回答了关于 🤗 Datasets 的无数问题，感谢 Lysandre Debut 在 Hugging Face Hub 相关的一切事务上提供的帮助，感谢 Sylvain Gugger 在 🤗 Accelerate 方面的帮助，以及感谢 Joe Davison 在*第 9 章*关于零样本学习方面的启发。我们还感谢 Sidd Karamcheti 和整个 *Mistral 团队*为 GPT-2 添加了稳定性调整，使*第 10 章*成为可能。本书完全在 Jupyter Notebooks 中编写，我们感谢 Jeremy Howard 和 Sylvain Gugger 创建了像 *fastdoc* 这样令人愉悦的工具，使这成为可能。

## Lewis

致 Sofia，感谢您一直以来的支持和鼓励——没有这两者，这本书就不会存在。经过长时间的写作，我们终于可以再次享受周末了！

## Leandro

感谢 Janine，在这一年漫长的深夜和忙碌的周末里，感谢您的耐心和鼓励的支持。

## Thomas

我首先要感谢 Lewis 和 Leandro 提出了这本书的想法，并大力推动以如此美观易懂的形式制作它。我还要感谢整个 Hugging Face 团队相信 AI 作为社区努力的使命，以及整个 NLP/AI 社区与我们共同构建和使用本书中描述的库和研究。

比我们所构建的更重要的是我们所走的旅程，我们很荣幸能与成千上万的社区成员和像您这样的读者一起走这条路。我们衷心感谢大家。

# 第 1 章
你好，Transformer

2017 年，谷歌的研究人员发表了一篇论文，提出了一种用于序列建模的新型神经网络架构。¹ 这种被称为 *Transformer* 的架构在机器翻译任务上超越了循环神经网络（RNN），无论是在翻译质量还是训练成本方面。

与此同时，一种名为 ULMFiT 的有效迁移学习方法表明，在非常大且多样化的语料库上训练长短期记忆（LSTM）网络，可以用很少的标注数据产生最先进的文本分类器。²

这些进步是当今两个最著名的 Transformer 的催化剂：生成式预训练 Transformer（GPT）³ 和来自 Transformer 的双向编码器表示（BERT）。⁴ 通过将 Transformer 架构与无监督学习相结合，这些模型消除了从头开始训练特定任务架构的需要，并在几乎所有 NLP 基准测试中以显著优势打破了记录。自 GPT 和 BERT 发布以来，涌现出了大量的 Transformer 模型；图 1-1 显示了最突出条目的时间线。

1 A. Vaswani et al., "Attention Is All You Need", (2017). 这个标题如此吸引人，以至于不少于 50 篇后续论文的标题中都包含了“all you need”！
2 J. Howard and S. Ruder, "Universal Language Model Fine-Tuning for Text Classification", (2018).
3 A. Radford et al., "Improving Language Understanding by Generative Pre-Training", (2018).
4 J. Devlin et al., "BERT: Pre-Training of Deep Bidirectional Transformers for Language Understanding", (2018).

![](img/5a3afccbac19a77dd92544d26c81e0e9_25_0.png)

图 1-1. Transformer 时间线

但我们有点超前了。要理解 Transformer 的新颖之处，我们首先需要解释：

- 编码器-解码器框架
- 注意力机制
- 迁移学习

在本章中，我们将介绍 Transformer 普及背后的核心概念，浏览一些它们擅长的任务，并以 Hugging Face 工具和库生态系统作为结束。

让我们从探索编码器-解码器框架和 Transformer 崛起之前的架构开始。

## 编码器-解码器框架

在 Transformer 之前，循环架构（如 LSTM）是 NLP 的最先进水平。这些架构在网络连接中包含一个反馈循环，允许信息从一个步骤传播到另一个步骤，使其非常适合建模像文本这样的序列数据。如图 1-2 左侧所示，RNN 接收一些输入（可以是一个单词或字符），将其输入网络，并输出一个称为隐藏状态的向量。同时，模型通过反馈循环将一些信息反馈给自己，然后可以在下一步使用。如果我们“展开”循环，如图 1-2 右侧所示，这一点可以更清楚地看到：RNN 在每一步将其状态信息传递给序列中的下一个操作。这使得 RNN 能够跟踪来自先前步骤的信息，并将其用于输出预测。

## 注意力机制

注意力背后的核心思想是，编码器不再为整个输入序列生成单一的隐藏状态，而是在每一步都输出一个解码器可以访问的隐藏状态。然而，同时使用所有状态会给解码器带来巨大的输入负担，因此需要某种机制来确定哪些状态应被优先使用。这正是注意力机制的作用所在：它允许解码器在每个解码时间步，为编码器的每个状态分配不同的权重或“注意力”。这一过程如图1-4所示，图中展示了在预测输出序列的第三个词元时，注意力所扮演的角色。

> 6 D. Bahdanau, K. Cho, and Y. Bengio, "Neural Machine Translation by Jointly Learning to Align and Translate", (2014).

通过关注每个时间步最相关的输入词元，这些基于注意力的模型能够学习生成的翻译与源句子中词语之间的非平凡对齐关系。例如，图1-5可视化了一个英法翻译模型的注意力权重，其中每个像素代表一个权重。该图展示了解码器如何正确地将两种语言中顺序不同的词语“zone”和“Area”对齐起来。

尽管注意力机制显著提升了翻译质量，但使用循环模型作为编码器和解码器仍存在一个主要缺陷：其计算本质上是顺序进行的，无法在输入序列上并行化。

Transformer引入了一种新的建模范式：完全摒弃循环结构，转而完全依赖一种特殊形式的注意力，称为*自注意力*。我们将在第3章更详细地介绍自注意力，但其基本思想是允许注意力在神经网络的*同一层*内的所有状态上操作。如图1-6所示，编码器和解码器各自拥有自己的自注意力机制，其输出被馈送到前馈神经网络（FF NN）中。这种架构的训练速度远快于循环模型，并为近年来自然语言处理领域的许多突破铺平了道路。

在最初的Transformer论文中，翻译模型是在一个包含多种语言句子对的大型语料库上从头开始训练的。然而，在自然语言处理的许多实际应用中，我们无法获得大量带标签的文本数据来训练模型。要让Transformer革命真正启动，还缺少最后一块拼图：迁移学习。

## 自然语言处理中的迁移学习

如今，在计算机视觉领域，使用迁移学习来训练卷积神经网络（如ResNet）在一个任务上，然后将其适配或*微调*到新任务上，已成为一种常见做法。这使得网络能够利用从原始任务中学到的知识。在架构上，这涉及将模型分为*主体*和*头部*，其中头部是特定任务的网络。在训练过程中，主体的权重学习源域的广泛特征，这些权重被用于为新任务初始化一个新模型。⁷ 与传统的监督学习相比，这种方法通常能产生高质量的模型，可以在各种下游任务上更高效地训练，并且所需标注数据少得多。两种方法的比较如图1-7所示。

⁷ 权重是神经网络的可学习参数。

在计算机视觉中，模型首先在大规模数据集（如包含数百万张图像的ImageNet）上进行训练。这个过程称为*预训练*，其主要目的是教会模型图像的基本特征，如边缘或颜色。然后，这些预训练模型可以在下游任务（如使用相对较少的标注样本（通常每个类别几百个）对花卉品种进行分类）上进行微调。微调后的模型通常比在相同数量标注数据上从头训练的监督模型达到更高的准确率。

尽管迁移学习已成为计算机视觉的标准方法，但多年来，人们并不清楚自然语言处理中类似的预训练过程是什么。因此，自然语言处理应用通常需要大量标注数据才能达到高性能。即便如此，其性能也无法与视觉领域取得的成就相提并论。

在2017年和2018年，几个研究小组提出了新的方法，最终使迁移学习在自然语言处理中得以实现。这始于OpenAI研究人员的一个洞察：他们通过使用从无监督预训练中提取的特征，在情感分类任务上获得了强大的性能。⁸ 随后是ULMFiT，它引入了一个通用框架，用于将预训练的LSTM模型适配到各种任务。⁹

如图1-8所示，ULMFiT涉及三个主要步骤：

- *预训练*
初始训练目标相当简单：根据前面的词预测下一个词。这项任务被称为*语言建模*。这种方法的精妙之处在于不需要标注数据，并且可以利用来自维基百科等来源的丰富文本。¹⁰

- *领域适配*
一旦语言模型在大规模语料库上完成预训练，下一步就是将其适配到目标领域语料库（例如，从维基百科到图1-8中的IMDb电影评论语料库）。这个阶段仍然使用语言建模，但现在模型需要预测目标语料库中的下一个词。

- *微调*
在这一步，语言模型通过为目标任务添加一个分类层进行微调（例如，图1-8中对电影评论情感进行分类）。

通过为自然语言处理中的预训练和迁移学习引入一个可行的框架，ULMFiT提供了让Transformer起飞所缺失的关键部分。2018年，两个结合了自注意力与迁移学习的Transformer模型被发布：

8 A. Radford, R. Jozefowicz, and I. Sutskever, "Learning to Generate Reviews and Discovering Sentiment", (2017).
9 此时的一项相关工作是ELMo（来自语言模型的嵌入），它展示了如何通过预训练LSTM为下游任务生成高质量的词嵌入。
10 这对于英语比世界上大多数语言更为真实，因为获取大型数字化文本语料库可能很困难。寻找弥合这一差距的方法是自然语言处理研究和行动主义的一个活跃领域。

## GPT

仅使用Transformer架构的解码器部分，并采用与ULMFiT相同的语言建模方法。GPT在BookCorpus¹¹上进行了预训练，该语料库包含7,000本未出版的书籍，涵盖冒险、奇幻和浪漫等多种类型。

#### BERT

使用Transformer架构的编码器部分，以及一种称为*掩码语言建模*的特殊语言建模形式。掩码语言建模的目标是预测文本中被随机掩码的词语。例如，给定一个句子如“我看了看我的[MASK]，发现[MASK]迟到了。”，模型需要预测由[MASK]表示的被掩码词语最可能的候选词。BERT在BookCorpus和英文维基百科上进行了预训练。

GPT和BERT在各种NLP基准测试中设立了新的技术标杆，并开启了Transformer的时代。

然而，由于不同的研究实验室以不兼容的框架（PyTorch或TensorFlow）发布其模型，NLP从业者并不总是能轻松地将这些模型移植到自己的应用中。随着🤗 Transformers的发布，一个统一的API逐渐构建起来，覆盖了超过50种架构。这个库催化了Transformer研究的爆发，并迅速惠及NLP从业者，使得如今将这些模型集成到许多实际应用中变得轻而易举。让我们一起来看看！

## Hugging Face Transformers：弥合鸿沟

将一种新颖的机器学习架构应用于新任务可能是一项复杂的工程，通常涉及以下步骤：

1.  用代码实现模型架构，通常基于PyTorch或TensorFlow。
2.  从服务器加载预训练权重（如果可用）。
3.  预处理输入，将其传入模型，并应用一些特定于任务的后处理。
4.  实现数据加载器，并定义损失函数和优化器来训练模型。

> 11 Y. Zhu et al., “Aligning Books and Movies: Towards Story-Like Visual Explanations by Watching Movies and Reading Books”, (2015).

这些步骤中的每一步都需要针对每个模型和任务进行定制逻辑。传统上（但并非总是如此！），当研究小组发表新论文时，他们也会随模型权重一起发布代码。然而，这些代码很少标准化，通常需要数天的工程工作来适应新的用例。

这就是🤗 Transformers拯救NLP从业者的地方！它为广泛的Transformer模型提供了标准化的接口，以及将这些模型适应新用例的代码和工具。该库目前支持三大深度学习框架（PyTorch、TensorFlow和JAX），并允许您轻松地在它们之间切换。此外，它还提供了特定于任务的头部，使您可以轻松地在下游任务（如文本分类、命名实体识别和问答）上微调Transformer。这将从业者训练和测试少数模型所需的时间从一周缩短到一个下午！

您将在下一节中亲眼看到这一点，我们将展示仅用几行代码，🤗 Transformers就可以应用于解决您在实际中可能遇到的一些最常见的NLP应用。

## Transformer应用之旅

每个NLP任务都始于一段文本，比如下面这段关于某个在线订单的虚构客户反馈：

```
text = """Dear Amazon, last week I ordered an Optimus Prime action figure from your online store in Germany. Unfortunately, when I opened the package, I discovered to my horror that I had been sent an action figure of Megatron instead! As a lifelong enemy of the Decepticons, I hope you can understand my dilemma. To resolve the issue, I demand an exchange of Megatron for the Optimus Prime figure I ordered. Enclosed are copies of my records concerning this purchase. I expect to hear from you soon. Sincerely, Bumblebee."""
```

根据您的应用，您处理的文本可能是一份法律合同、一份产品描述，或者其他完全不同的东西。对于客户反馈，您可能想知道反馈是积极的还是消极的。这项任务称为*情感分析*，是更广泛的*文本分类*主题的一部分，我们将在第2章中探讨。现在，让我们看看使用🤗 Transformers从我们的文本中提取情感需要什么。

## 文本分类

正如我们将在后续章节中看到的，🤗 Transformers具有分层API，允许您在不同的抽象级别与库进行交互。在本章中，我们将从*pipeline*开始，它抽象了将原始文本转换为来自微调模型的预测集所需的所有步骤。

在🤗 Transformers中，我们通过调用`pipeline()`函数并提供我们感兴趣的任务名称来实例化一个pipeline：

```
from transformers import pipeline

classifier = pipeline("text-classification")
```

第一次运行此代码时，您会看到几个进度条出现，因为pipeline会自动从Hugging Face Hub下载模型权重。第二次实例化pipeline时，库会注意到您已经下载了权重，并将使用缓存版本。默认情况下，文本分类pipeline使用专为情感分析设计的模型，但它也支持多类和多标签分类。

现在我们有了pipeline，让我们生成一些预测！每个pipeline接受一个文本字符串（或字符串列表）作为输入，并返回一个预测列表。每个预测是一个Python字典，因此我们可以使用Pandas将其漂亮地显示为DataFrame：

```
import pandas as pd

outputs = classifier(text)
pd.DataFrame(outputs)
```

| | label | score |
|---|---|---|
| 0 | NEGATIVE | 0.901546 |

在这种情况下，模型非常确信文本具有负面情绪，考虑到我们处理的是一位愤怒客户的投诉，这是合理的！请注意，对于情感分析任务，pipeline只返回POSITIVE或NEGATIVE标签之一，因为另一个可以通过计算1-score来推断。

现在让我们看看另一个常见任务：识别文本中的命名实体。

## 命名实体识别

预测客户反馈的情感是良好的第一步，但您通常想知道反馈是否关于特定的物品或服务。在NLP中，现实世界中的对象（如产品、地点和人）称为*命名实体*，从文本中提取它们称为*命名实体识别*（NER）。我们可以通过加载相应的pipeline并将我们的客户评论输入其中来应用NER：

```
ner_tagger = pipeline("ner", aggregation_strategy="simple")
outputs = ner_tagger(text)
pd.DataFrame(outputs)
```

| | entity_group | score | word | start | end |
|---|---|---|---|---|---|
| 0 | ORG | 0.879010 | Amazon | 5 | 11 |
| 1 | MISC | 0.990859 | Optimus Prime | 36 | 49 |
| 2 | LOC | 0.999755 | Germany | 90 | 97 |
| 3 | MISC | 0.556569 | Mega | 208 | 212 |
| 4 | PER | 0.590256 | ##tron | 212 | 216 |
| 5 | ORG | 0.669692 | Decept | 253 | 259 |
| 6 | MISC | 0.498350 | ##icons | 259 | 264 |
| 7 | MISC | 0.775361 | Megatron | 350 | 358 |
| 8 | MISC | 0.987854 | Optimus Prime | 367 | 380 |
| 9 | PER | 0.812096 | Bumblebee | 502 | 511 |

您可以看到，pipeline检测到了所有实体，并为每个实体分配了一个类别，如ORG（组织）、LOC（地点）或PER（人）。这里我们使用了aggregation_strategy参数，根据模型的预测对词语进行分组。例如，实体“Optimus Prime”由两个词组成，但被分配了一个单一的类别：MISC（杂项）。分数告诉我们模型对其识别的实体有多自信。我们可以看到，它对“Decepticons”和第一次出现的“Megatron”最不自信，它未能将这两者都归为一个单一的实体。

![](img/5a3afccbac19a77dd92544d26c81e0e9_35_0.png)

看到上表中word列里那些奇怪的井号（#）了吗？这些是由模型的分词器产生的，它将词语分割成称为标记的原子单元。您将在第2章中全面了解分词。

提取文本中所有的命名实体很好，但有时我们希望提出更有针对性的问题。这就是我们可以使用问答的地方。

## 问答

在问答中，我们向模型提供一段称为上下文的文本，以及一个我们希望提取答案的问题。然后模型返回与答案对应的文本片段。让我们看看当我们针对客户反馈提出一个具体问题时会得到什么：

```
reader = pipeline("question-answering")
question = "What does the customer want?"
outputs = reader(question=question, context=text)
pd.DataFrame([outputs])
```

| | score | start | end | answer |
|---|---|---|---|---|
| 0 | 0.631291 | 335 | 358 | an exchange of Megatron |

我们可以看到，除了答案之外，管道还返回了对应于答案片段在文本中起始和结束位置的整数索引（就像命名实体识别标注一样）。问答任务有多种类型，我们将在第7章中探讨，但这种特定类型被称为*抽取式问答*，因为答案是直接从文本中抽取出来的。

通过这种方法，你可以快速阅读并提取客户反馈中的相关信息。但如果你收到一大堆冗长的投诉，却没有时间全部阅读怎么办？让我们看看摘要模型是否能帮上忙！

## 摘要

文本摘要的目标是将长文本作为输入，并生成包含所有相关事实的简短版本。这比之前的任务要复杂得多，因为它要求模型*生成*连贯的文本。按照现在应该已经熟悉的模式，我们可以如下实例化一个摘要管道：

```
summarizer = pipeline("summarization")
outputs = summarizer(text, max_length=45, clean_up_tokenization_spaces=True)
print(outputs[0]['summary_text'])
```

> 大黄蜂从你们德国的在线商店订购了一个擎天柱动作人偶。不幸的是，当我打开包裹时，我惊恐地发现收到的竟然是一个威震天的动作人偶。

这个摘要还不错！虽然复制了原文的部分内容，但模型能够抓住问题的本质，并正确识别出出现在末尾的“大黄蜂”是投诉的作者。在这个例子中，你还可以看到我们向管道传递了一些关键字参数，如`max_length`和`clean_up_tokenization_spaces`；这些参数允许我们在运行时调整输出。

但当你收到一种你不懂的语言的反馈时，该怎么办？你可以使用谷歌翻译，或者使用你自己的transformer模型来为你翻译！

## 翻译

与摘要类似，翻译也是一项输出由生成文本组成的任务。让我们使用翻译管道将英文文本翻译成德文：

```
translator = pipeline("translation_en_to_de",
                     model="Helsinki-NLP/opus-mt-en-de")
outputs = translator(text, clean_up_tokenization_spaces=True, min_length=100)
print(outputs[0]['translation_text'])
```

> 尊敬的亚马逊，上周我从你们德国的在线商店订购了一个擎天柱动作人偶。不幸的是，当我打开包裹时，我惊恐地发现收到的竟然是一个威震天的动作人偶！作为霸天虎的终身敌人，我希望你们能理解我的困境。为了解决这个问题，我要求将威震天换成我订购的擎天柱人偶。随信附上我此次购买的记录副本。期待尽快收到你们的回复。此致敬礼，大黄蜂。

同样，模型生成了非常好的翻译，正确使用了德语的正式代词，如“Ihrem”和“Sie”。这里我们也展示了如何覆盖管道中的默认模型，以选择最适合你应用的模型——你可以在Hugging Face Hub上找到数千种语言对的模型。在我们退后一步，审视整个Hugging Face生态系统之前，让我们先看最后一个应用。

## 文本生成

假设你希望通过自动完成功能，能够更快地回复客户反馈。使用文本生成模型，你可以这样做：

```
generator = pipeline("text-generation")
response = "Dear Bumblebee, I am sorry to hear that your order was mixed up."
prompt = text + "\n\nCustomer service response:\n" + response
outputs = generator(prompt, max_length=200)
print(outputs[0]['generated_text'])
```

亲爱的亚马逊，上周我从你们德国的在线商店订购了一个擎天柱动作人偶。不幸的是，当我打开包裹时，我惊恐地发现收到的竟然是一个威震天的动作人偶！作为霸天虎的终身敌人，我希望你们能理解我的困境。为了解决这个问题，我要求将威震天换成我订购的擎天柱人偶。随信附上我此次购买的记录副本。期待尽快收到你们的回复。此致敬礼，大黄蜂。

客户服务回复：
亲爱的大黄蜂，很抱歉听到你的订单被搞混了。订单标签完全贴错了，这在我们在线商店很常见，但我能理解，因为根据我们网站和前一天的客服信息，我们意识到你的订单在我们这边没有处理正确，我们正在解决这个问题。我们可以向你保证，你的订单

好吧，也许我们不会想用这个回复来安抚大黄蜂，但你大概明白了意思。

现在你已经看到了transformer模型的一些酷炫应用，你可能想知道训练是在哪里进行的。本章中我们使用的所有模型都是公开可用的，并且已经针对手头的任务进行了微调。然而，通常情况下，你会希望在自己的数据上微调模型，在接下来的章节中，你将学习如何做到这一点。

但训练模型只是任何NLP项目的一小部分——能够高效地处理数据、与同事分享结果以及使你的工作可复现也是关键组成部分。幸运的是，🤗 Transformers周围有一个庞大的有用工具生态系统，支持现代机器学习工作流程的大部分内容。让我们来看看。

## Hugging Face生态系统

从🤗 Transformers开始，它已经迅速发展成一个完整的生态系统，包含许多库和工具，以加速你的NLP和机器学习项目。Hugging Face生态系统主要由两部分组成：一系列库和Hub，如图1-9所示。库提供代码，而Hub提供预训练模型权重、数据集、评估指标脚本等。在本节中，我们将简要介绍各个组成部分。我们将跳过🤗 Transformers，因为我们已经讨论过它，并且在本书的后续内容中会看到更多。

![](img/5a3afccbac19a77dd92544d26c81e0e9_38_0.png)

图1-9. Hugging Face生态系统概览

## Hugging Face Hub

如前所述，迁移学习是推动transformer成功的关键因素之一，因为它使得为新任务重用预训练模型成为可能。因此，能够快速加载预训练模型并用其进行实验至关重要。

Hugging Face Hub托管了超过20,000个免费可用的模型。如图1-10所示，有针对任务、框架、数据集等的过滤器，旨在帮助你浏览Hub并快速找到有希望的候选模型。正如我们在管道中看到的，在代码中加载一个有希望的模型实际上只需要一行代码。这使得尝试各种模型变得简单，并让你能够专注于项目的特定领域部分。

![](img/5a3afccbac19a77dd92544d26c81e0e9_39_0.png)

图1-10. Hugging Face Hub的模型页面，左侧显示过滤器，右侧显示模型列表

除了模型权重，Hub还托管数据集和用于计算指标的脚本，这些可以让你复现已发表的结果或为你的应用利用额外数据。

Hub还提供*模型卡*和*数据集卡*，以记录模型和数据集的内容，并帮助你做出明智的决定，判断它们是否适合你。Hub最酷的功能之一是你可以通过各种特定任务的交互式小部件直接试用任何模型，如图1-11所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_40_0.png)

图1-11. Hugging Face Hub上的一个示例模型卡：右侧显示了推理小部件，允许你与模型交互

让我们继续我们的之旅，看看🤗 Tokenizers。

![](img/5a3afccbac19a77dd92544d26c81e0e9_40_1.png)

PyTorch和TensorFlow也提供自己的Hub，如果特定模型或数据集在Hugging Face Hub上不可用，值得去看看。

## Hugging Face Tokenizers

本章中我们看到的每个管道示例背后都有一个分词步骤，它将原始文本分割成称为标记的更小片段。我们将在第2章中详细讨论这是如何工作的，但现在只需理解标记可以是单词、单词的一部分，或者只是像标点符号这样的字符。Transformer模型是在这些标记的数值表示上训练的，因此正确完成这一步对于整个NLP项目非常重要！

🤗 Tokenizers提供了多种分词策略，并且由于其Rust后端，分词速度极快。12 它还负责所有预处理和后处理步骤，例如规范化输入和将模型输出转换为所需格式。使用🤗 Tokenizers，我们可以像使用🤗 Transformers加载预训练模型权重一样加载分词器。

12 Rust是一种高性能编程语言。

我们需要数据集和指标来训练和评估模型，因此让我们来看看🤗 Datasets，它负责这一方面。

## Hugging Face Datasets

加载、处理和存储数据集可能是一个繁琐的过程，尤其是当数据集变得太大而无法放入笔记本电脑的内存时。此外，你通常需要实现各种脚本来下载数据并将其转换为标准格式。

🤗 Datasets 通过为 Hub 上的数千个数据集提供标准接口来简化此过程。它还提供智能缓存（这样你就不必每次运行代码时都重新进行预处理），并利用一种称为*内存映射*的特殊机制来避免内存限制，该机制将文件内容存储在虚拟内存中，并使多个进程能够更高效地修改文件。该库还与 Pandas 和 NumPy 等流行框架互操作，因此你无需离开你最喜欢的数据处理工具。

然而，拥有一个良好的数据集和强大的模型，如果无法可靠地衡量性能，也是毫无价值的。不幸的是，经典的 NLP 指标有许多不同的实现，这些实现可能略有不同，从而导致具有欺骗性的结果。通过提供许多指标的脚本，🤗 Datasets 有助于使实验更具可重复性，结果更值得信赖。

有了🤗 Transformers、🤗 Tokenizers 和🤗 Datasets 库，我们就拥有了训练我们自己的 Transformer 模型所需的一切！然而，正如我们将在第 10 章看到的，有些情况下我们需要对训练循环进行细粒度的控制。这就是生态系统中最后一个库发挥作用的地方：🤗 Accelerate。

## Hugging Face Accelerate

如果你曾经不得不在 PyTorch 中编写自己的训练脚本，那么当你试图将代码从在笔记本电脑上运行移植到在组织的集群上运行时，你可能遇到过一些令人头疼的问题。🤗 Accelerate 为你的正常训练循环添加了一个抽象层，负责处理训练基础设施所需的所有自定义逻辑。这通过在必要时简化基础设施的更改，实际上加速了你的工作流程。

以上总结了 Hugging Face 开源生态系统的核心组件。但在结束本章之前，让我们看看在现实世界中部署 Transformer 时面临的一些常见挑战。

## Transformer 的主要挑战

在本章中，我们已经了解了 Transformer 模型可以解决的广泛 NLP 任务。阅读媒体头条新闻，有时听起来它们的能力是无限的。然而，尽管它们很有用，但 Transformer 远非万能药。以下是与它们相关的一些挑战，我们将在本书中进行探讨：

- **语言**：NLP 研究以英语为主。有其他语言的模型，但很难找到针对稀有或低资源语言的预训练模型。在第 4 章，我们将探讨多语言 Transformer 及其执行零样本跨语言迁移的能力。
- **数据可用性**：虽然我们可以使用迁移学习来大幅减少模型所需的标记训练数据量，但与人类执行任务所需的数据量相比，这仍然很多。处理标记数据很少或没有标记数据的场景是第 9 章的主题。
- **处理长文档**：自注意力机制在段落长度的文本上效果非常好，但当我们处理更长的文本（如整个文档）时，它变得非常昂贵。第 11 章讨论了缓解此问题的方法。
- **不透明性**：与其他深度学习模型一样，Transformer 在很大程度上是不透明的。很难或不可能解开模型做出某个预测的“原因”。当这些模型被部署用于做出关键决策时，这是一个特别困难的挑战。我们将在第 2 章和第 4 章探讨一些探测 Transformer 模型错误的方法。
- **偏见**：Transformer 模型主要在来自互联网的文本数据上进行预训练。这将数据中存在的所有偏见都印在了模型上。确保这些模型既不是种族主义、性别歧视，也不是更糟的情况，是一项具有挑战性的任务。我们将在第 10 章更详细地讨论其中一些问题。

尽管令人生畏，但许多这些挑战是可以克服的。除了在提到的特定章节中，我们几乎在接下来的每一章中都会涉及这些主题。

## 结论

希望到现在为止，你已经对如何开始训练并将这些多功能模型集成到自己的应用程序中感到兴奋！你在本章中看到，只需几行代码，你就可以使用最先进的模型进行分类、命名实体识别、问答、翻译和摘要，但这真的只是“冰山一角”。

在接下来的章节中，你将学习如何将 Transformer 适应各种用例，例如构建文本分类器、用于生产的轻量级模型，甚至从头开始训练语言模型。我们将采用实践方法，这意味着对于涵盖的每个概念，都会有相应的代码，你可以在 Google Colab 或自己的 GPU 机器上运行。

现在我们已经掌握了 Transformer 背后的基本概念，是时候动手实践我们的第一个应用了：文本分类。这是下一章的主题！

# 第 2 章
## 文本分类

文本分类是 NLP 中最常见的任务之一；它可用于广泛的应用，例如将客户反馈标记为类别或根据其语言路由支持工单。你的电子邮件程序的垃圾邮件过滤器很可能正在使用文本分类来保护你的收件箱免受大量不需要的垃圾邮件的侵扰！

另一种常见的文本分类类型是情感分析，它（正如我们在第 1 章看到的）旨在识别给定文本的极性。例如，像特斯拉这样的公司可能会分析 Twitter 帖子（如图 2-1 所示），以确定人们是否喜欢其新的汽车车顶。

![](img/5a3afccbac19a77dd92544d26c81e0e9_44_0.png)

*图 2-1. 分析 Twitter 内容可以从客户那里获得有用的反馈（由 Aditya Veluri 提供）*

现在想象你是一名数据科学家，需要构建一个系统，该系统可以自动识别人们在 Twitter 上表达的关于你公司产品的情绪状态，如“愤怒”或“喜悦”。在本章中，我们将使用 BERT 的一个变体 DistilBERT 来解决这个任务。¹ 这个模型的主要优势在于，它在性能上与 BERT 相当，同时体积更小、效率更高。这使我们能够在几分钟内训练一个分类器，如果你想训练一个更大的 BERT 模型，只需更改预训练模型的检查点即可。*检查点*对应于加载到给定 Transformer 架构中的一组权重。

这也将是我们第一次接触 Hugging Face 生态系统中的三个核心库：🤗 Datasets、🤗 Tokenizers 和🤗 Transformers。如图 2-2 所示，这些库将使我们能够快速从原始文本到微调模型，该模型可用于对新推文进行推理。因此，本着擎天柱的精神，让我们深入进去，“变形，出发！”²

![](img/5a3afccbac19a77dd92544d26c81e0e9_45_0.png)

*图 2-2. 使用🤗 Datasets、🤗 Tokenizers 和🤗 Transformers 库训练 Transformer 模型的典型流程*

#### 数据集

为了构建我们的情绪检测器，我们将使用一篇探讨情绪如何在英语 Twitter 消息中表示的文章中的一个很棒的数据集。³ 与大多数仅涉及“正面”和“负面”极性的情感分析数据集不同，该数据集包含六种基本情绪：愤怒、厌恶、恐惧、喜悦、悲伤和惊讶。给定一条推文，我们的任务将是训练一个模型，将其分类为这些情绪之一。

¹ V. Sanh 等人，“DistilBERT, a Distilled Version of BERT: Smaller, Faster, Cheaper and Lighter”，(2019)。
² 擎天柱是儿童（以及那些心态年轻的人！）流行的变形金刚系列中一个机器人种族的领袖。
³ E. Saravia 等人，“CARER: Contextualized Affect Representations for Emotion Recognition”，*Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing* (Oct–Nov 2018): 3687–3697, http://dx.doi.org/10.18653/v1/D18-1404。

### 初识 Hugging Face 数据集

我们将使用 🤗 Datasets 从 [Hugging Face Hub](https://huggingface.co/) 下载数据。我们可以使用 `list_datasets()` 函数来查看 Hub 上有哪些可用的数据集：

```python
from datasets import list_datasets

all_datasets = list_datasets()
print(f"There are {len(all_datasets)} datasets currently available on the Hub")
print(f"The first 10 are: {all_datasets[:10]}")
```

There are 1753 datasets currently available on the Hub
The first 10 are: ['acronym_identification', 'ade_corpus_v2', 'adversarial_qa', 'aeslc', 'afrikaans_ner_corpus', 'ag_news', 'ai2_arc', 'air_dialogue', 'ajgt_twitter_ar', 'allegro_reviews']

我们看到每个数据集都有一个名称，所以让我们用 `load_dataset()` 函数加载 emotion 数据集：

```python
from datasets import load_dataset

emotions = load_dataset("emotion")
```

如果我们查看 emotions 对象的内部结构：

```python
emotions
DatasetDict({
    train: Dataset({
        features: ['text', 'label'],
        num_rows: 16000
    })
    validation: Dataset({
        features: ['text', 'label'],
        num_rows: 2000
    })
    test: Dataset({
        features: ['text', 'label'],
        num_rows: 2000
    })
})
```

我们会发现它类似于一个 Python 字典，每个键对应一个不同的数据划分。我们可以使用常规的字典语法来访问单个划分：

```python
train_ds = emotions["train"]
train_ds
Dataset({
    features: ['text', 'label'],
    num_rows: 16000
})
```

这将返回一个 Dataset 类的实例。Dataset 对象是 🤗 Datasets 中的核心数据结构之一，我们将在本书中探索它的许多特性。首先，它的行为类似于普通的 Python 数组或列表，因此我们可以查询其长度：

```python
len(train_ds)
16000
```

或者通过索引访问单个样本：

```python
train_ds[0]
{'label': 0, 'text': 'i didnt feel humiliated'}
```

这里我们看到，单行数据表示为一个字典，其中键对应列名：

```python
train_ds.column_names
['text', 'label']
```

而值则是推文和情感标签。这反映了 🤗 Datasets 基于 *Apache Arrow* 的事实，它定义了一种类型化的列式格式，比原生 Python 更节省内存。我们可以通过访问 Dataset 对象的 features 属性来查看底层使用了哪些数据类型：

```python
print(train_ds.features)
{'text': Value(dtype='string', id=None), 'label': ClassLabel(num_classes=6,
names=['sadness', 'joy', 'love', 'anger', 'fear', 'surprise'], names_file=None,
id=None)}
```

在这个例子中，text 列的数据类型是字符串，而 label 列是一个特殊的 ClassLabel 对象，它包含了关于类别名称及其与整数映射的信息。我们也可以通过切片访问多行数据：

```python
print(train_ds[:5])
{'text': ['i didnt feel humiliated', 'i can go from feeling so hopeless to so
damned hopeful just from being around someone who cares and is awake', 'im
grabbing a minute to post i feel greedy wrong', 'i am ever feeling nostalgic
about the fireplace i will know that it is still on the property', 'i am feeling
grouchy'], 'label': [0, 0, 3, 2, 3]}
```

注意，在这种情况下，字典的值现在是列表而不是单个元素。我们也可以通过名称获取整列数据：

```python
print(train_ds["text"][:5])
['i didnt feel humiliated', 'i can go from feeling so hopeless to so damned
hopeful just from being around someone who cares and is awake', 'im grabbing a
minute to post i feel greedy wrong', 'i am ever feeling nostalgic about the
fireplace i will know that it is still on the property', 'i am feeling grouchy']
```

现在我们已经了解了如何使用 🤗 Datasets 加载和检查数据，让我们对推文内容做一些检查。

### 如果我的数据集不在 Hub 上怎么办？

本书中的大多数示例将使用 Hugging Face Hub 来下载数据集。但在许多情况下，你会发现你正在处理的数据要么存储在你的笔记本电脑上，要么存储在你组织的远程服务器上。🤗 Datasets 提供了多个加载脚本来处理本地和远程数据集。表 2-1 展示了最常见数据格式的示例。

表 2-1. 如何加载各种格式的数据集

| 数据格式 | 加载脚本 | 示例 |
|---|---|---|
| CSV | csv | load_dataset("csv", data_files="my_file.csv") |
| Text | text | load_dataset("text", data_files="my_file.txt") |
| JSON | json | load_dataset("json", data_files="my_file.jsonl") |

如你所见，对于每种数据格式，我们只需要将相关的加载脚本传递给 `load_dataset()` 函数，以及一个指定一个或多个文件路径或 URL 的 `data_files` 参数。例如，emotion 数据集的源文件实际上托管在 Dropbox 上，因此加载数据集的另一种方法是首先下载其中一个划分：

```python
dataset_url = "https://www.dropbox.com/s/1pzkadvfffbqw6o/train.txt"
!wget {dataset_url}
```

如果你想知道为什么前面的 shell 命令中有一个 `!` 字符，那是因为我们正在 Jupyter notebook 中运行命令。如果你想在终端中下载和解压数据集，只需移除该前缀即可。现在，如果我们查看 *train.txt* 文件的第一行：

```python
!head -n 1 train.txt
i didnt feel humiliated;sadness
```

我们可以看到这里没有列标题，每条推文和情感标签用分号分隔。尽管如此，这与 CSV 文件非常相似，因此我们可以使用 csv 脚本并指向 *train.txt* 文件来本地加载数据集：

```python
emotions_local = load_dataset("csv", data_files="train.txt", sep=";",
                            names=["text", "label"])
```

这里我们还指定了分隔符类型和列名。一个更简单的方法是直接将 `data_files` 参数指向 URL 本身：

```python
dataset_url = "https://www.dropbox.com/s/1pzkadrvffbqw6o/train.txt?dl=1"
emotions_remote = load_dataset("csv", data_files=dataset_url, sep=";",
                                names=["text", "label"])
```

这将自动为你下载并缓存数据集。如你所见，load_dataset() 函数非常通用。我们建议查阅 🤗 Datasets 文档以获得完整的概述。

### 从数据集到数据框

尽管 🤗 Datasets 提供了许多底层功能来切片和处理我们的数据，但将 Dataset 对象转换为 Pandas DataFrame 通常更方便，这样我们就可以使用高级 API 进行数据可视化。为了实现这种转换，🤗 Datasets 提供了一个 set_format() 方法，允许我们更改 Dataset 的输出格式。请注意，这不会改变底层数据格式（它是一个 Arrow 表），并且你可以在需要时切换到另一种格式：

```python
import pandas as pd

emotions.set_format(type="pandas")
df = emotions["train"][:]
df.head()
```

| | text | label |
|---|---|---|
| 0 | i didnt feel humiliated | 0 |
| 1 | i can go from feeling so hopeless to so damned... | 0 |
| 2 | im grabbing a minute to post i feel greedy wrong | 3 |
| 3 | i am ever feeling nostalgic about the fireplac... | 2 |
| 4 | i am feeling grouchy | 3 |

如你所见，列标题已被保留，并且前几行与我们之前查看的数据一致。然而，标签表示为整数，因此让我们使用标签特征的 int2str() 方法在我们的 DataFrame 中创建一个包含相应标签名称的新列：

```python
def label_int2str(row):
    return emotions["train"].features["label"].int2str(row)

df["label_name"] = df["label"].apply(label_int2str)
df.head()
```

| | text | label | label_name |
|---|---|---|---|
| 0 | i didnt feel humiliated | 0 | sadness |
| 1 | i can go from feeling so hopeless to so damned... | 0 | sadness |
| 2 | im grabbing a minute to post i feel greedy wrong | 3 | anger |
| 3 | i am ever feeling nostalgic about the fireplac... | 2 | love |
| 4 | i am feeling grouchy | 3 | anger |

在深入构建分类器之前，让我们更仔细地看看数据集。正如 Andrej Karpathy 在他著名的博客文章 "A Recipe for Training Neural Networks" 中指出的那样，变得“与数据融为一体”是训练优秀模型的关键步骤！

### 查看类别分布

在处理文本分类问题时，检查样本在各类别中的分布是一个好习惯。类别分布不平衡的数据集可能需要在训练损失和评估指标方面进行与平衡数据集不同的处理。

使用 Pandas 和 Matplotlib，我们可以快速可视化类别分布，如下所示：

```python
import matplotlib.pyplot as plt

df["label_name"].value_counts(ascending=True).plot.barh()
plt.title("Frequency of Classes")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_50_0.png)

在这个例子中，我们可以看到数据集严重不平衡；joy 和 sadness 类别出现频繁，而 love 和 surprise 则稀少约 5-10 倍。处理不平衡数据有多种方法，包括：

### 我们的推文有多长？

Transformer 模型有一个最大输入序列长度，称为*最大上下文大小*。对于使用 DistilBERT 的应用，最大上下文大小为 512 个 token，这相当于几段文本。正如我们将在下一节看到的，token 是文本的原子单位；目前，我们将 token 视为单个单词。我们可以通过查看每条推文的单词分布来粗略估计每种情绪的推文长度：

```
df["Words Per Tweet"] = df["text"].str.split().apply(len)
df.boxplot("Words Per Tweet", by="label_name", grid=False,
           showfliers=False, color="black")
plt.suptitle("")
plt.xlabel("")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_51_0.png)

从图中我们可以看到，对于每种情绪，大多数推文长度在 15 个单词左右，最长的推文也远低于 DistilBERT 的最大上下文大小。比模型上下文大小更长的文本需要被截断，如果被截断的文本包含关键信息，这可能导致性能下降；在这种情况下，看起来这不会成为问题。

现在让我们弄清楚如何将这些原始文本转换为适合 🤗 Transformers 的格式！同时，让我们也重置数据集的输出格式，因为我们不再需要 DataFrame 格式了：

```
emotions.reset_format()
```

### 从文本到 Token

像 DistilBERT 这样的 Transformer 模型不能接收原始字符串作为输入；相反，它们假设文本已经过*分词*和*编码*为数值向量。分词是将字符串分解为模型中使用的原子单位的步骤。可以采用多种分词策略，而将单词最优地拆分为子单元通常是从语料库中学习得到的。在查看用于 DistilBERT 的分词器之前，让我们考虑两种极端情况：*字符*分词和*单词*分词。

### 字符分词

最简单的分词方案是将每个字符单独输入模型。在 Python 中，`str` 对象实际上是数组，这使我们只需一行代码就能快速实现字符级分词：

```
text = "Tokenizing text is a core task of NLP."
tokenized_text = list(text)
print(tokenized_text)

['T', 'o', 'k', 'e', 'n', 'i', 'z', 'i', 'n', 'g', ' ', 't', 'e', 'x', 't', ' ',
 'i', 's', ' ', 'a', ' ', 'c', 'o', 'r', 'e', ' ', 't', 'a', 's', 'k', ' ', 'o',
 'f', ' ', 'N', 'L', 'P', '.']
```

这是一个好的开始，但我们还没有完成。我们的模型期望将每个字符转换为整数，这个过程有时称为*数值化*。一个简单的方法是为每个唯一的 token（在这种情况下是字符）分配一个唯一的整数：

```
token2idx = {ch: idx for idx, ch in enumerate(sorted(set(tokenized_text)))}
print(token2idx)

{' ': 0, '.': 1, 'L': 2, 'N': 3, 'P': 4, 'T': 5, 'a': 6, 'c': 7, 'e': 8, 'f': 9,
 'g': 10, 'i': 11, 'k': 12, 'n': 13, 'o': 14, 'r': 15, 's': 16, 't': 17, 'x': 18,
 'z': 19}
```

这为我们提供了从词汇表中每个字符到唯一整数的映射。我们现在可以使用 `token2idx` 将分词后的文本转换为整数列表：

```
input_ids = [token2idx[token] for token in tokenized_text]
print(input_ids)
```

[5, 14, 12, 8, 13, 11, 19, 11, 13, 10, 0, 17, 8, 18, 17, 0, 11, 16, 0, 6, 0, 7, 14, 15, 8, 0, 17, 6, 16, 12, 0, 14, 9, 0, 3, 2, 4, 1]

每个 token 现在都映射到一个唯一的数字标识符（因此得名 input_ids）。最后一步是将 input_ids 转换为 one-hot 向量的二维张量。One-hot 向量在机器学习中经常用于编码分类数据，这些数据可以是有序的或名义的。例如，假设我们想编码《变形金刚》电视剧中角色的名字。一种方法是将每个名字映射到一个唯一的 ID，如下所示：

```
categorical_df = pd.DataFrame(
    {"Name": ["Bumblebee", "Optimus Prime", "Megatron"], "Label ID": [0,1,2]})
categorical_df
```

| | Name | Label ID |
|---|---|---|
| 0 | Bumblebee | 0 |
| 1 | Optimus Prime | 1 |
| 2 | Megatron | 2 |

这种方法的问题在于它在名字之间创建了虚构的顺序，而神经网络非常擅长学习这类关系。因此，我们可以为每个类别创建一个新列，并在该类别为真时分配 1，否则分配 0。在 Pandas 中，可以使用 get_dummies() 函数实现如下：

```
pd.get_dummies(categorical_df["Name"])
```

| | Bumblebee | Megatron | Optimus Prime |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 2 | 0 | 1 | 0 |

这个 DataFrame 的行就是 one-hot 向量，其中有一个“热”条目为 1，其他位置为 0。现在，看看我们的 input_ids，我们有一个类似的问题：元素创建了一个有序尺度。这意味着对两个 ID 进行加法或减法是没有意义的操作，因为结果是一个代表另一个随机 token 的新 ID。

另一方面，两个 one-hot 编码相加的结果很容易解释：两个“热”条目表示相应的 token 共同出现。我们可以通过将 input_ids 转换为张量并应用 one_hot() 函数在 PyTorch 中创建 one-hot 编码，如下所示：

```
import torch
import torch.nn.functional as F

input_ids = torch.tensor(input_ids)
one_hot_encodings = F.one_hot(input_ids, num_classes=len(token2idx))
one_hot_encodings.shape

torch.Size([38, 20])
```

对于 38 个输入 token 中的每一个，我们现在都有一个 20 维的 one-hot 向量，因为我们的词汇表由 20 个唯一字符组成。

> 始终在 one_hot() 函数中设置 num_classes 很重要，否则 one-hot 向量可能最终比词汇表长度短（并且需要手动用零填充）。在 TensorFlow 中，等效函数是 tf.one_hot()，其中 depth 参数扮演 num_classes 的角色。

通过检查第一个向量，我们可以验证 1 出现在 input_ids[0] 指示的位置：

```
print(f"Token: {tokenized_text[0]}")
print(f"Tensor index: {input_ids[0]}")
print(f"One-hot: {one_hot_encodings[0]}")

Token: T
Tensor index: 5
One-hot: tensor([0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
```

从我们的简单示例中，我们可以看到字符级分词忽略了文本中的任何结构，并将整个字符串视为字符流。虽然这有助于处理拼写错误和罕见词，但主要缺点是像单词这样的语言结构需要从数据中*学习*。这需要大量的计算、内存和数据。因此，字符分词在实践中很少使用。相反，在分词步骤中保留了文本的一些结构。*单词分词*是实现这一点的直接方法，所以让我们看看它是如何工作的。

### 单词分词

我们可以将文本拆分为单词，而不是拆分为字符，并将每个单词映射到一个整数。从一开始就使用单词使模型能够跳过从字符学习单词的步骤，从而降低训练过程的复杂性。

一类简单的单词分词器使用空格来分词文本。我们可以通过直接对原始文本应用 Python 的 split() 函数来实现这一点（就像我们测量推文长度时所做的那样）：

```
tokenized_text = text.split()
print(tokenized_text)
['Tokenizing', 'text', 'is', 'a', 'core', 'task', 'of', 'NLP.']
```

从这里我们可以采取与字符分词器相同的步骤，将每个单词映射到一个 ID。然而，我们已经可以看到这种分词方案的一个潜在问题：标点符号没有被考虑在内，因此 NLP. 被视为一个 token。考虑到单词可能包含词形变化、动词变位或拼写错误，词汇表的大小很容易增长到数百万！

![](img/5a3afccbac19a77dd92544d26c81e0e9_55_0.png)

一些单词分词器有额外的标点符号规则。也可以应用词干提取或词形还原，这会将单词规范化为其词干（例如，“great”、“greater”和“greatest”都变成“great”），但代价是丢失文本中的一些信息。

拥有庞大的词汇表是一个问题，因为它要求神经网络具有大量的参数。为了说明这一点，假设我们有 100 万个唯一单词，并希望在神经网络的第一层将 100 万维的输入向量压缩到 1000 维向量。这是大多数 NLP 架构中的标准步骤，这个第一层的权重矩阵将包含 100 万 × 1000 = 10 亿个权重。这已经与最大的 GPT-2 模型⁴ 相当，该模型总共有大约 15 亿个参数！

自然，我们希望避免如此浪费模型参数，因为模型训练成本高昂，而且更大的模型更难维护。一种常见的方法是限制词汇表并丢弃罕见词，例如，考虑语料库中最常见的 100,000 个单词。不属于词汇表的单词被分类为“未知”并映射到一个共享的 UNK token。这意味着我们在单词分词过程中丢失了一些潜在的重要信息，因为模型没有与 UNK 相关的单词信息。

如果有一种在字符分词和单词分词之间的折中方案，既能保留所有输入信息*又能*保留一些输入结构，那不是很好吗？有：*子词分词*。

4 GPT-2 是 GPT 的后继者，它以其生成逼真文本的惊人能力吸引了公众的注意。我们将在第 6 章详细探讨 GPT-2。

### 子词分词

子词分词背后的基本思想是结合字符分词和单词分词的优点。一方面，我们希望将罕见的单词拆分成更小的单元，以便模型能够处理复杂的单词和拼写错误。另一方面，我们希望将常见的单词保留为独立的实体，以便将输入长度控制在可管理的范围内。子词分词（以及单词分词）的主要区别特征在于，它是通过统计规则和算法的混合，从预训练语料库中*学习*得到的。

NLP 中有几种常用的子词分词算法，但让我们从 WordPiece² 开始，BERT 和 DistilBERT 的分词器就使用了它。理解 WordPiece 工作原理最简单的方法是看它的实际应用。🤗 Transformers 提供了一个方便的 `AutoTokenizer` 类，允许你快速加载与预训练模型关联的分词器——我们只需调用其 `from_pretrained()` 方法，并提供 Hub 上的模型 ID 或本地文件路径。让我们从加载 DistilBERT 的分词器开始：

```python
from transformers import AutoTokenizer

model_ckpt = "distilbert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
```

`AutoTokenizer` 类属于更大的“auto”类集合，其任务是从检查点的名称自动检索模型的配置、预训练权重或词汇表。这允许你快速切换模型，但如果你希望手动加载特定类，也可以这样做。例如，我们可以如下加载 DistilBERT 分词器：

```python
from transformers import DistilBertTokenizer

distilbert_tokenizer = DistilBertTokenizer.from_pretrained(model_ckpt)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_56_0.png)

当你第一次运行 `AutoTokenizer.from_pretrained()` 方法时，你会看到一个进度条，显示预训练分词器的哪些参数是从 Hugging Face Hub 加载的。当你第二次运行代码时，它会从缓存中加载分词器，通常位于 `~/.cache/huggingface`。

让我们通过向分词器输入我们简单的“Tokenizing text is a core task of NLP.”示例文本来检查这个分词器的工作原理：

> 5 M. Schuster and K. Nakajima, “Japanese and Korean Voice Search,” *2012 IEEE International Conference on Acoustics, Speech and Signal Processing* (2012): 5149–5152, https://doi.org/10.1109/ICASSP.2012.6289079.

```python
encoded_text = tokenizer(text)
print(encoded_text)
{'input_ids': [101, 19204, 6026, 3793, 2003, 1037, 4563, 4708, 1997, 17953,
2361, 1012, 102], 'attention_mask': [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]}
```

就像字符分词一样，我们可以看到单词已被映射到 `input_ids` 字段中的唯一整数。我们将在下一节讨论 `attention_mask` 字段的作用。现在我们有了 `input_ids`，可以使用分词器的 `convert_ids_to_tokens()` 方法将它们转换回标记：

```python
tokens = tokenizer.convert_ids_to_tokens(encoded_text.input_ids)
print(tokens)
['[CLS]', 'token', '##izing', 'text', 'is', 'a', 'core', 'task', 'of', 'nl',
'##p', '.', '[SEP]']
```

我们可以观察到三件事。首先，一些特殊的 `[CLS]` 和 `[SEP]` 标记已被添加到序列的开头和结尾。这些标记因模型而异，但它们的主要作用是指示序列的开始和结束。其次，标记已被转换为小写，这是此特定检查点的特征。最后，我们可以看到“tokenizing”和“NLP”已被拆分为两个标记，这是合理的，因为它们不是常见单词。`##izing` 和 `##p` 中的 `##` 前缀表示前面的字符串不是空格；任何带有此前缀的标记在将标记转换回字符串时都应与前一个标记合并。`AutoTokenizer` 类有一个 `convert_tokens_to_string()` 方法可以做到这一点，所以让我们将其应用于我们的标记：

```python
print(tokenizer.convert_tokens_to_string(tokens))
[CLS] tokenizing text is a core task of nlp. [SEP]
```

`AutoTokenizer` 类还有几个提供分词器信息的属性。例如，我们可以检查词汇表大小：

```python
tokenizer.vocab_size
30522
```

以及相应模型的最大上下文大小：

```python
tokenizer.model_max_length
512
```

另一个有趣的属性是模型在前向传播中期望的字段名称：

```python
tokenizer.model_input_names
['input_ids', 'attention_mask']
```

现在我们对单个字符串的分词过程有了基本的了解，让我们看看如何对整个数据集进行分词！

![](img/5a3afccbac19a77dd92544d26c81e0e9_58_0.png)

使用预训练模型时，确保使用与模型训练时相同的分词器*真的*很重要。从模型的角度来看，切换分词器就像打乱词汇表。如果你周围的人都开始随机交换像“house”这样的词为“cat”，你也会很难理解发生了什么！

### 对整个数据集进行分词

要对整个语料库进行分词，我们将使用 `DatasetDict` 对象的 `map()` 方法。我们将在本书中多次遇到这个方法，因为它提供了一种方便的方式将处理函数应用于数据集中的每个元素。正如我们很快将看到的，`map()` 方法也可用于创建新的行和列。

首先，我们需要一个处理函数来对我们的示例进行分词：

```python
def tokenize(batch):
    return tokenizer(batch["text"], padding=True, truncation=True)
```

此函数将分词器应用于一批示例；`padding=True` 将用零填充示例，使其大小与批次中最长的示例相同，`truncation=True` 将截断示例以适应模型的最大上下文大小。为了查看 `tokenize()` 的实际应用，让我们传递训练集中的两个示例批次：

```python
print(tokenize(emotions["train"][:2]))
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_59_0.png)

一旦我们定义了处理函数，我们就可以在一行代码中将其应用于语料库中的所有分割：

```python
emotions_encoded = emotions.map(tokenize, batched=True, batch_size=None)
```

默认情况下，`map()` 方法会单独处理语料库中的每个示例，因此设置 `batched=True` 将对推文进行批量编码。由于我们设置了 `batch_size=None`，我们的 `tokenize()` 函数将作为单个批次应用于整个数据集。这确保了输入张量和注意力掩码在全局上具有相同的形状，我们可以看到此操作已向数据集添加了新的 `input_ids` 和 `attention_mask` 列：

```python
print(emotions_encoded["train"].column_names)
['attention_mask', 'input_ids', 'label', 'text']
```

在后面的章节中，我们将看到*数据整理器*如何用于动态填充每个批次中的张量。全局填充将在下一节中派上用场，我们将从整个语料库中提取特征矩阵。

### 训练文本分类器

如第 1 章所述，像 DistilBERT 这样的模型被预训练以预测文本序列中的掩码词。然而，我们不能直接将这些语言模型用于文本分类；我们需要对它们进行轻微的修改。为了理解需要进行哪些修改，让我们看看像 DistilBERT 这样的基于编码器的模型的架构，如图 2-4 所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_60_0.png)

图 2-4. 用于基于编码器的 transformer 进行序列分类的架构；它由模型的预训练主体和自定义分类头组成

首先，文本被分词并表示为称为*标记编码*的 one-hot 向量。分词器词汇表的大小决定了标记编码的维度，它通常由 20k-200k 个唯一标记组成。接下来，这些标记编码被转换为*标记嵌入*，这是存在于低维空间中的向量。然后，标记嵌入通过编码器块层，为每个输入标记生成一个*隐藏状态*。对于语言建模的预训练目标⁶，每个隐藏状态被馈送到一个预测掩码输入标记的层。对于分类任务，我们用分类层替换语言建模层。

> 在实践中，PyTorch 跳过了为标记编码创建 one-hot 向量的步骤，因为将矩阵与 one-hot 向量相乘等同于从矩阵中选择一列。这可以通过直接从矩阵中获取标记 ID 对应的列来完成。我们将在第 3 章使用 `nn.Embedding` 类时看到这一点。

我们有两个选择在 Twitter 数据集上训练这样的模型：

- *特征提取*：我们使用隐藏状态作为特征，只在其上训练分类器，而不修改预训练模型。

⁶ 在 DistilBERT 的情况下，它是在猜测掩码标记。

微调
我们端到端地训练整个模型，这也更新了预训练模型的参数。

在接下来的章节中，我们将探讨 DistilBERT 的两种选择，并分析它们的权衡。

### Transformers 作为特征提取器

使用 Transformer 作为特征提取器相当简单。如图 2-5 所示，我们在训练期间冻结模型主体的权重，并使用隐藏状态作为分类器的特征。这种方法的优势在于我们可以快速训练一个小型或浅层模型。这样的模型可以是一个神经分类层，或者一种不依赖梯度的方法，例如随机森林。如果 GPU 不可用，这种方法尤其方便，因为隐藏状态只需要预先计算一次。

![](img/5a3afccbac19a77dd92544d26c81e0e9_61_0.png)

### 使用预训练模型

我们将使用 🤗 Transformers 中另一个方便的自动类，称为 AutoModel。与 AutoTokenizer 类似，AutoModel 有一个 `from_pretrained()` 方法来加载预训练模型的权重。让我们使用这个方法来加载 DistilBERT 检查点：

```
from transformers import AutoModel

model_ckpt = "distilbert-base-uncased"
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model = AutoModel.from_pretrained(model_ckpt).to(device)
```

这里我们使用 PyTorch 来检查是否有 GPU 可用，然后将 PyTorch 的 `nn.Module.to()` 方法链接到模型加载器。这确保了如果我们有 GPU，模型将在 GPU 上运行。如果没有，模型将在 CPU 上运行，这可能会慢得多。

AutoModel 类将标记编码转换为嵌入，然后将它们通过编码器堆栈以返回隐藏状态。让我们看看如何从我们的语料库中提取这些状态。

### 框架间的互操作性

尽管本书中的代码主要用 PyTorch 编写，但 🤗 Transformers 与 TensorFlow 和 JAX 提供了紧密的互操作性。这意味着你只需要更改几行代码，就可以在你喜欢的深度学习框架中加载预训练模型！例如，我们可以使用 TFAutoModel 类在 TensorFlow 中加载 DistilBERT，如下所示：

```
from transformers import TFAutoModel

tf_model = TFAutoModel.from_pretrained(model_ckpt)
```

当模型仅在一个框架中发布，但你想在另一个框架中使用时，这种互操作性尤其有用。例如，我们将在第 4 章遇到的 XLM-RoBERTa 模型只有 PyTorch 权重，所以如果你尝试像之前那样在 TensorFlow 中加载它：

```
tf_xlmr = TFAutoModel.from_pretrained("xlm-roberta-base")
```

你会得到一个错误。在这些情况下，你可以向 TFAutoModel.from_pretrained() 函数指定一个 from_pt=True 参数，库将自动为你下载并转换 PyTorch 权重：

```
tf_xlmr = TFAutoModel.from_pretrained("xlm-roberta-base", from_pt=True)
```

如你所见，在 🤗 Transformers 中切换框架非常简单！在大多数情况下，你只需在类名前添加“TF”前缀，就可以获得等效的 TensorFlow 2.0 类。当我们使用“pt”字符串（例如，在下一节中），它是 PyTorch 的缩写，只需将其替换为“tf”，即 TensorFlow 的缩写。

### 提取最后的隐藏状态

作为热身，让我们检索单个字符串的最后隐藏状态。我们需要做的第一件事是编码字符串并将标记转换为 PyTorch 张量。这可以通过向分词器提供 return_tensors="pt" 参数来完成，如下所示：

```
text = "this is a test"
inputs = tokenizer(text, return_tensors="pt")
print(f"Input tensor shape: {inputs['input_ids'].size()}")

Input tensor shape: torch.Size([1, 6])
```

如我们所见，生成的张量形状为 [batch_size, n_tokens]。现在我们有了编码的张量，最后一步是将它们放置在与模型相同的设备上，并传递输入，如下所示：

```
inputs = {k:v.to(device) for k,v in inputs.items()}
with torch.no_grad():
    outputs = model(**inputs)
print(outputs)
```

```
BaseModelOutput(last_hidden_state=tensor([[[-0.1565, -0.1862, 0.0528, ...,
-0.1188, 0.0662, 0.5470],
[-0.3575, -0.6484, -0.0618, ..., -0.3040, 0.3508, 0.5221],
[-0.2772, -0.4459, 0.1818, ..., -0.0948, -0.0076, 0.9958],
[-0.2841, -0.3917, 0.3753, ..., -0.2151, -0.1173, 1.0526],
[ 0.2661, -0.5094, -0.3180, ..., -0.4203, 0.0144, -0.2149],
[ 0.9441, 0.0112, -0.4714, ..., 0.1439, -0.7288, -0.1619]]],
device='cuda:0'), hidden_states=None, attentions=None)
```

这里我们使用了 torch.no_grad() 上下文管理器来禁用梯度的自动计算。这对于推理很有用，因为它减少了计算的内存占用。根据模型配置，输出可以包含多个对象，例如隐藏状态、损失或注意力，排列在类似于 Python 中 namedtuple 的类中。在我们的示例中，模型输出是 BaseModelOutput 的一个实例，我们可以通过名称简单地访问其属性。当前模型只返回一个属性，即最后的隐藏状态，所以让我们检查它的形状：

```
outputs.last_hidden_state.size()
torch.Size([1, 6, 768])
```

查看隐藏状态张量，我们看到它的形状是 [batch_size, n_tokens, hidden_dim]。换句话说，为每个 6 个输入标记返回一个 768 维的向量。对于分类任务，通常的做法是只使用与 [CLS] 标记相关的隐藏状态作为输入特征。由于此标记出现在每个序列的开头，我们可以通过简单地索引 outputs.last_hidden_state 来提取它，如下所示：

```
outputs.last_hidden_state[:,0].size()
torch.Size([1, 768])
```

现在我们知道如何获取单个字符串的最后隐藏状态；让我们为整个数据集做同样的事情，创建一个新的 hidden_state 列来存储所有这些向量。就像我们使用分词器一样，我们将使用 DatasetDict 的 map() 方法一次性提取所有隐藏状态。我们需要做的第一件事是将前面的步骤包装在一个处理函数中：

```
def extract_hidden_states(batch):
    # 将模型输入放置在 GPU 上
    inputs = {k:v.to(device) for k,v in batch.items()
              if k in tokenizer.model_input_names}
    # 提取最后的隐藏状态
    with torch.no_grad():
        last_hidden_state = model(**inputs).last_hidden_state
    # 返回 [CLS] 标记的向量
    return {"hidden_state": last_hidden_state[:,0].cpu().numpy()}
```

此函数与我们之前逻辑的唯一区别是最后一步，我们将最终的隐藏状态作为 NumPy 数组放回 CPU。当我们使用批量输入时，map() 方法要求处理函数返回 Python 或 NumPy 对象。

由于我们的模型期望张量作为输入，接下来要做的是将 input_ids 和 attention_mask 列转换为“torch”格式，如下所示：

```
emotions_encoded.set_format("torch",
                        columns=["input_ids", "attention_mask", "label"])
```

然后我们可以一次性提取所有分割的隐藏状态：

```
emotions_hidden = emotions_encoded.map(extract_hidden_states, batched=True)
```

注意，在这种情况下我们没有设置 batch_size=None，这意味着使用默认的 batch_size=1000。正如预期的那样，应用 extract_hidden_states() 函数已向我们的数据集添加了一个新的 hidden_state 列：

```
emotions_hidden["train"].column_names
['attention_mask', 'hidden_state', 'input_ids', 'label', 'text']
```

现在我们有了与每条推文相关的隐藏状态，下一步是在其上训练一个分类器。为此，我们需要一个特征矩阵——让我们来看看。

### 创建特征矩阵

预处理后的数据集现在包含了我们训练分类器所需的所有信息。我们将使用隐藏状态作为输入特征，标签作为目标。我们可以轻松地在著名的 Scikit-learn 格式中创建相应的数组，如下所示：

```
import numpy as np

X_train = np.array(emotions_hidden["train"]["hidden_state"])
X_valid = np.array(emotions_hidden["validation"]["hidden_state"])
y_train = np.array(emotions_hidden["train"]["label"])
y_valid = np.array(emotions_hidden["validation"]["label"])
X_train.shape, X_valid.shape
((16000, 768), (2000, 768))
```

在我们对隐藏状态训练模型之前，最好进行快速检查，以确保它们提供了我们想要的情感的有用表示。

### 可视化训练集

由于将768维的隐藏状态可视化至少可以说是相当棘手的，我们将使用强大的UMAP算法将向量投影到二维空间。⁷ 由于UMAP在特征被缩放到[0,1]区间时效果最佳，我们将首先应用MinMaxScaler，然后使用umap-learn库中的UMAP实现来降维隐藏状态：

```python
from umap import UMAP
from sklearn.preprocessing import MinMaxScaler

# Scale features to [0,1] range
X_scaled = MinMaxScaler().fit_transform(X_train)
# Initialize and fit UMAP
mapper = UMAP(n_components=2, metric="cosine").fit(X_scaled)
# Create a DataFrame of 2D embeddings
df_emb = pd.DataFrame(mapper.embedding_, columns=["X", "Y"])
df_emb["label"] = y_train
df_emb.head()
```

| | X | Y | label |
|---|---|---|---|
| 0 | 4.358075 | 6.140816 | 0 |
| 1 | -3.134567 | 5.329446 | 0 |
| 2 | 5.152230 | 2.732643 | 3 |
| 3 | -2.519018 | 3.067250 | 2 |
| 4 | -3.364520 | 3.356613 | 3 |

结果是一个与训练样本数量相同，但只有2个特征的数组，而不是我们最初的768个！让我们进一步研究压缩后的数据，并分别绘制每个类别的点密度图：

```python
fig, axes = plt.subplots(2, 3, figsize=(7,5))
axes = axes.flatten()
cmaps = ["Greys", "Blues", "Oranges", "Reds", "Purples", "Greens"]
labels = emotions["train"].features["label"].names

for i, (label, cmap) in enumerate(zip(labels, cmaps)):
    df_emb_sub = df_emb.query(f"label == {i}")
    axes[i].hexbin(df_emb_sub["X"], df_emb_sub["Y"], cmap=cmap,
                   gridsize=20, linewidths=(0,))
    axes[i].set_title(label)
    axes[i].set_xticks([]), axes[i].set_yticks([])

plt.tight_layout()
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_66_0.png)

> 7 L. McInnes, J. Healy, and J. Melville, "UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction", (2018).

> 这些只是投影到低维空间的结果。仅仅因为某些类别重叠，并不意味着它们在原始空间中不可分。相反，如果它们在投影空间中可分，那么在原始空间中也将是可分的。

从这个图中，我们可以看到一些清晰的模式：诸如悲伤、愤怒和恐惧等负面情绪都占据着相似的区域，只是分布略有不同。另一方面，快乐和爱与负面情绪明显分离，同时也共享一个相似的空间。最后，惊讶则分散在各处。尽管我们可能希望看到一些分离，但这并不能保证，因为模型在训练时并未被要求区分这些情绪。它只是通过猜测文本中的掩码词来隐式地学习它们。

既然我们已经对数据集的特征有了一些了解，让我们最终在上面训练一个模型吧！

### 训练一个简单的分类器

我们已经看到，不同情绪之间的隐藏状态有些不同，尽管对于其中几种情绪来说，没有明显的边界。让我们使用这些隐藏状态，用Scikit-learn训练一个逻辑回归模型。训练这样一个简单的模型很快，而且不需要GPU：

```python
from sklearn.linear_model import LogisticRegression

# We increase `max_iter` to guarantee convergence
lr_clf = LogisticRegression(max_iter=3000)
lr_clf.fit(X_train, y_train)
lr_clf.score(X_valid, y_valid)

0.633
```

看准确率，我们的模型可能看起来只比随机猜测好一点——但由于我们处理的是一个不平衡的多类数据集，它实际上已经显著更好了。我们可以通过与一个简单的基线进行比较来检验我们的模型是否足够好。在Scikit-learn中，有一个DummyClassifier，可以用来构建一个使用简单启发式方法的分类器，例如总是选择多数类或总是随机选择一个类。在这种情况下，表现最好的启发式方法是总是选择最频繁的类别，其准确率约为35%：

```python
from sklearn.dummy import DummyClassifier

dummy_clf = DummyClassifier(strategy="most_frequent")
dummy_clf.fit(X_train, y_train)
dummy_clf.score(X_valid, y_valid)

0.352
```

因此，我们使用DistilBERT嵌入的简单分类器显著优于我们的基线。我们可以通过查看分类器的混淆矩阵来进一步研究模型的性能，混淆矩阵告诉我们真实标签和预测标签之间的关系：

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix

def plot_confusion_matrix(y_preds, y_true, labels):
    cm = confusion_matrix(y_true, y_preds, normalize="true")
    fig, ax = plt.subplots(figsize=(6, 6))
    disp = ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=labels)
    disp.plot(cmap="Blues", values_format=".2f", ax=ax, colorbar=False)
    plt.title("Normalized confusion matrix")
    plt.show()

y_preds = lr_clf.predict(X_valid)
plot_confusion_matrix(y_preds, y_valid, labels)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_68_0.png)

我们可以看到，愤怒和恐惧最常与悲伤混淆，这与我们可视化嵌入时的观察一致。此外，爱和惊讶也经常被误认为是快乐。

在下一节中，我们将探索微调方法，这种方法能带来更优的分类性能。然而，重要的是要注意，这样做需要更多的计算资源，例如GPU，而这些资源在你的组织中可能并不总是可用。在这种情况下，基于特征的方法可以成为传统机器学习和深度学习之间的一个良好折中方案。

### 微调Transformer

现在让我们探索端到端微调一个Transformer需要什么。在微调方法中，我们不使用隐藏状态作为固定特征，而是如图2-6所示对它们进行训练。这要求分类头是可微的，这就是为什么这种方法通常使用神经网络进行分类。

![](img/5a3afccbac19a77dd92544d26c81e0e9_69_0.png)

图2-6. 使用微调方法时，整个DistilBERT模型与分类头一起被训练

训练作为分类模型输入的隐藏状态，将帮助我们避免处理可能不太适合分类任务的数据的问题。相反，初始隐藏状态在训练过程中会进行调整，以减少模型损失，从而提高其性能。

我们将使用🤗 Transformers中的Trainer API来简化训练循环。让我们看看设置它所需的要素！

### 加载预训练模型

我们需要的第一样东西是一个预训练的DistilBERT模型，就像我们在基于特征的方法中使用的那个一样。唯一的轻微修改是，我们使用AutoModelForSequenceClassification模型而不是AutoModel。区别在于，AutoModelForSequenceClassification模型在预训练模型输出之上有一个分类头，可以很容易地与基础模型一起训练。我们只需要指定模型需要预测多少个标签（在我们的例子中是六个），因为这决定了分类头的输出数量：

```python
from transformers import AutoModelForSequenceClassification

num_labels = 6
model = (AutoModelForSequenceClassification
         .from_pretrained(model_ckpt, num_labels=num_labels)
         .to(device))
```

你会看到一个警告，说模型的某些部分是随机初始化的。这是正常的，因为分类头尚未被训练。下一步是定义我们将用于评估模型在微调期间性能的指标。

### 定义性能指标

为了在训练期间监控指标，我们需要为`Trainer`定义一个`compute_metrics()`函数。这个函数接收一个`EvalPrediction`对象（这是一个包含`predictions`和`label_ids`属性的命名元组），并需要返回一个将每个指标名称映射到其值的字典。对于我们的应用，我们将计算模型的$F_1$分数和准确率，如下所示：

```python
from sklearn.metrics import accuracy_score, f1_score

def compute_metrics(pred):
    labels = pred.label_ids
    preds = pred.predictions.argmax(-1)
    f1 = f1_score(labels, preds, average="weighted")
    acc = accuracy_score(labels, preds)
    return {"accuracy": acc, "f1": f1}
```

数据集和指标都准备好了，在定义`Trainer`类之前，我们只需要处理最后两件事：

1. 登录我们在Hugging Face Hub上的账户。这将允许我们将微调后的模型推送到我们在Hub上的账户，并与社区分享。
2. 定义训练运行的所有超参数。

我们将在下一节中处理这些步骤。

### 训练模型

如果你在Jupyter notebook中运行此代码，可以使用以下辅助函数登录Hub：

```python
from huggingface_hub import notebook_login

notebook_login()
```

这将显示一个小部件，你可以在其中输入你的用户名和密码，或者一个具有写权限的访问令牌。你可以在[Hub文档](https://huggingface.co/docs/hub/security-tokens)中找到有关如何创建访问令牌的详细信息。如果你在终端中工作，可以通过运行以下命令登录：

```bash
$ huggingface-cli login
```

要定义训练参数，我们使用`TrainingArguments`类。这个类存储了大量信息，并让你对训练和评估进行细粒度控制。需要指定的最重要的参数是`output_dir`，这是存储所有训练产物的地方。以下是`TrainingArguments`的一个完整示例：

from transformers import Trainer, TrainingArguments

batch_size = 64
logging_steps = len(emotions_encoded["train"]) // batch_size
model_name = f"{model_ckpt}-finetuned-emotion"
training_args = TrainingArguments(output_dir=model_name,
                                  num_train_epochs=2,
                                  learning_rate=2e-5,
                                  per_device_train_batch_size=batch_size,
                                  per_device_eval_batch_size=batch_size,
                                  weight_decay=0.01,
                                  evaluation_strategy="epoch",
                                  disable_tqdm=False,
                                  logging_steps=logging_steps,
                                  push_to_hub=True,
                                  log_level="error")

这里我们还设置了批处理大小、学习率和训练轮数，并指定在训练结束时加载最佳模型。有了这最后的要素，我们就可以用Trainer来实例化和微调我们的模型了：

```python
from transformers import Trainer

trainer = Trainer(model=model, args=training_args,
                  compute_metrics=compute_metrics,
                  train_dataset=emotions_encoded["train"],
                  eval_dataset=emotions_encoded["validation"],
                  tokenizer=tokenizer)
trainer.train();
```

| 轮次 | 训练损失 | 验证损失 | 准确率 | F1分数 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 0.840900 | 0.327445 | 0.896500 | 0.892285 |
| 2 | 0.255000 | 0.220472 | 0.922500 | 0.922550 |

查看日志，我们可以看到我们的模型在验证集上的$F_1$分数约为92%——这比基于特征的方法有了显著的提升！

我们可以通过计算混淆矩阵来更详细地查看训练指标。为了可视化混淆矩阵，我们首先需要获得验证集上的预测结果。Trainer类的predict()方法返回几个有用的对象，我们可以用它们来进行评估：

```python
preds_output = trainer.predict(emotions_encoded["validation"])
```

predict()方法的输出是一个PredictionOutput对象，它包含预测数组和label_ids数组，以及我们传递给trainer的指标。例如，可以按如下方式访问验证集上的指标：

```python
preds_output.metrics
```

```python
{'test_loss': 0.22047173976898193,
 'test_accuracy': 0.9225,
 'test_f1': 0.9225500751072866,
 'test_runtime': 1.6357,
 'test_samples_per_second': 1222.725,
 'test_steps_per_second': 19.564}
```

它还包含每个类别的原始预测。我们可以使用np.argmax()来贪心地解码预测结果。这会得到预测标签，其格式与基于特征的方法中Scikit-learn模型返回的标签相同：

```python
y_preds = np.argmax(preds_output.predictions, axis=1)
```

有了预测结果，我们可以再次绘制混淆矩阵：

```python
plot_confusion_matrix(y_preds, y_valid, labels)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_72_0.png)

这更接近理想的对角线混淆矩阵。爱这个类别仍然经常与快乐混淆，这似乎很自然。惊讶也经常被误认为快乐，或者与恐惧混淆。总的来说，模型的性能看起来相当不错，但在我们结束之前，让我们更深入地研究一下模型可能犯的错误类型。

### 使用Keras进行微调

如果你使用的是TensorFlow，也可以使用Keras API来微调你的模型。与PyTorch API的主要区别在于没有Trainer类，因为Keras模型已经提供了内置的fit()方法。为了了解这是如何工作的，让我们首先将DistilBERT加载为TensorFlow模型：

```python
from transformers import TFAutoModelForSequenceClassification

tf_model = (TFAutoModelForSequenceClassification
            .from_pretrained(model_ckpt, num_labels=num_labels))
```

接下来，我们将把我们的数据集转换为tf.data.Dataset格式。因为我们已经对分词后的输入进行了填充，所以可以通过对emotions_encoded应用to_tf_dataset()方法轻松完成此转换：

```python
# 要转换为TensorFlow张量的列名
tokenizer_columns = tokenizer.model_input_names

tf_train_dataset = emotions_encoded["train"].to_tf_dataset(
    columns=tokenizer_columns, label_cols=["label"], shuffle=True,
    batch_size=batch_size)
tf_eval_dataset = emotions_encoded["validation"].to_tf_dataset(
    columns=tokenizer_columns, label_cols=["label"], shuffle=False,
    batch_size=batch_size)
```

这里我们还打乱了训练集，并定义了它和验证集的批处理大小。最后要做的是编译和训练模型：

```python
import tensorflow as tf

tf_model.compile(
    optimizer=tf.keras.optimizers.Adam(learning_rate=5e-5),
    loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
    metrics=tf.metrics.SparseCategoricalAccuracy())

tf_model.fit(tf_train_dataset, validation_data=tf_eval_dataset, epochs=2)
```

### 错误分析

在继续之前，我们应该更深入地研究一下模型的预测。一种简单而强大的技术是按模型损失对验证样本进行排序。当我们在前向传播过程中传递标签时，损失会自动计算并返回。这是一个返回损失和预测标签的函数：

```python
from torch.nn.functional import cross_entropy

def forward_pass_with_label(batch):
    # 将所有输入张量放在与模型相同的设备上
    inputs = {k:v.to(device) for k,v in batch.items()
              if k in tokenizer.model_input_names}

    with torch.no_grad():
        output = model(**inputs)
        pred_label = torch.argmax(output.logits, axis=-1)
        loss = cross_entropy(output.logits, batch["label"].to(device),
                            reduction="none")
    # 将输出放在CPU上以与其他数据集列兼容
    return {"loss": loss.cpu().numpy(),
            "predicted_label": pred_label.cpu().numpy()}
```

再次使用`map()`方法，我们可以应用此函数来获取所有样本的损失：

```python
# 将我们的数据集转换回PyTorch张量
emotions_encoded.set_format("torch",
                          columns=["input_ids", "attention_mask", "label"])

# 计算损失值
emotions_encoded["validation"] = emotions_encoded["validation"].map(
    forward_pass_with_label, batched=True, batch_size=16)
```

最后，我们创建一个包含文本、损失和预测/真实标签的DataFrame：

```python
emotions_encoded.set_format("pandas")
cols = ["text", "label", "predicted_label", "loss"]
df_test = emotions_encoded["validation"][:][cols]
df_test["label"] = df_test["label"].apply(label_int2str)
df_test["predicted_label"] = (df_test["predicted_label"]
                              .apply(label_int2str))
```

我们现在可以轻松地按损失升序或降序对`emotions_encoded`进行排序。此练习的目标是检测以下情况之一：

错误的标签
任何为数据添加标签的过程都可能存在缺陷。标注者可能会犯错或意见不一，而从其他特征推断出的标签也可能是错误的。如果自动标注数据很容易，那么我们就不需要模型来做了。因此，存在一些错误标注的样本是正常的。通过这种方法，我们可以快速找到并纠正它们。

数据集的怪癖
现实世界中的数据集总是有点混乱。在处理文本时，输入中的特殊字符或字符串可能对模型的预测产生很大影响。检查模型最弱的预测可以帮助识别此类特征，清理数据或注入类似的样本可以使模型更加健壮。

让我们首先看看损失最高的数据样本：

```python
df_test.sort_values("loss", ascending=False).head(10)
```

| 文本 | 标签 | 预测标签 | 损失 |
| :--- | :--- | :--- | :--- |
| i feel that he was being overshadowed by the supporting characters | love | sadness | 5.704531 |
| i called myself pro life and voted for perry without knowing this information i would feel betrayed but moreover i would feel that i had betrayed god by supporting a man who mandated a barely year old vaccine for little girls putting them in danger to financially support people close to him | joy | sadness | 5.484461 |
| i guess i feel betrayed because i admired him so much and for someone to do this to his wife and kids just goes beyond the pale | joy | sadness | 5.434768 |
| i feel badly about reneging on my commitment to bring donuts to the faithful at holy family catholic church in columbus ohio | love | sadness | 5.257482 |
| i as representative of everything thats wrong with corporate america and feel that sending him to washington is a ludicrous idea | surprise | sadness | 4.827708 |
| i guess this is a memoir so it feels like that should be fine too except i dont know something about such a deep amount of self absorption made me feel uncomfortable | joy | fear | 4.713047 |
| i am going to several holiday parties and i can t wait to feel super awkward i am going to several holiday parties and i can t wait to feel super awkward a href http badplaydate | joy | sadness | 4.704955 |
| i felt ashamed of these feelings and was scared because i knew that something wrong with me and thought i might be gay | fear | sadness | 4.656096 |
| i guess we would naturally feel a sense of loneliness even the people who said unkind things to you might be missed | anger | sadness | 4.593202 |
| im lazy my characters fall into categories of smug and or blas people and their foils people who feel inconvenienced by smug and or blas people | joy | fear | 4.311287 |

我们可以清楚地看到，模型错误地预测了一些标签。另一方面，似乎有很多样本没有明确的类别，这些样本可能被错误标注，或者需要一个新的类别。特别是，快乐似乎被错误标注了多次。有了这些信息，我们可以改进数据集，这通常可以带来与拥有更多数据或更大模型一样大的性能提升（甚至更多）！

当查看损失最低的样本时，我们观察到模型在预测悲伤类似乎最有信心。深度学习模型非常擅长寻找和利用捷径来做出预测。因此，也值得花时间研究模型最有信心的样本，以便我们确信模型没有不当地利用文本的某些特征。所以，让我们也看看损失最小的预测：

```python
df_test.sort_values("loss", ascending=True).head(10)
```

| 文本 | 标签 | 预测标签 | 损失 |
| --- | --- | --- | --- |
| 我感觉有人试图告诉我，我不知感恩，告诉我基本上是世界上最差的女儿和姐妹 | 悲伤 | 悲伤 | 0.017331 |
| 我有点如释重负，但同时又感到灰心 | 悲伤 | 悲伤 | 0.017392 |
| 我对此感到相当不知感恩，但我期待着夏天、温暖和明亮的夜晚 | 悲伤 | 悲伤 | 0.017400 |
| 我记得有一天我们学习一首诗，逐节逐段地剖析它时，我感到灰心 | 悲伤 | 悲伤 | 0.017461 |
| 我觉得自己是个不知感恩的混蛋 | 悲伤 | 悲伤 | 0.017485 |
| 我离开会议时感到相当灰心 | 悲伤 | 悲伤 | 0.017670 |
| 我感到有点灰心 | 悲伤 | 悲伤 | 0.017685 |
| 以我如此挥霍的样子，我觉得我活该破产 | 悲伤 | 悲伤 | 0.017888 |
| 我怀着纯粹的意图开始这个博客，我必须承认，最近开始感到有点灰心，因为似乎没有人阅读它 | 悲伤 | 悲伤 | 0.017899 |
| 我现在如此不知感恩地希望这次怀孕快点结束 | 悲伤 | 悲伤 | 0.017913 |

我们现在知道，快乐有时被错误标记了，并且模型对预测悲伤标签最有信心。有了这些信息，我们可以对数据集进行有针对性的改进，同时也要关注模型似乎非常有信心的那个类别。

在部署训练好的模型之前的最后一步是将其保存以备后用。🤗 Transformers 允许我们通过几个步骤完成此操作，我们将在下一节中向您展示。

### 保存和分享模型

NLP 社区从共享预训练和微调模型中受益匪浅，每个人都可以通过 Hugging Face Hub 与他人分享他们的模型。任何社区生成的模型都可以从 Hub 下载，就像我们下载 DistilBERT 模型一样。使用 `Trainer` API，保存和分享模型非常简单：

```
trainer.push_to_hub(commit_message="Training completed!")
```

我们也可以使用微调后的模型对新的推文进行预测。由于我们已经将模型推送到 Hub，我们现在可以像第 1 章那样使用 `pipeline()` 函数来使用它。首先，让我们加载 pipeline：

```
from transformers import pipeline

# Change `transformersbook` to your Hub username
model_id = "transformersbook/distilbert-base-uncased-finetuned-emotion"
classifier = pipeline("text-classification", model=model_id)
```

然后让我们用一个示例推文测试 pipeline：

```
custom_tweet = "I saw a movie today and it was really good."
preds = classifier(custom_tweet, return_all_scores=True)
```

最后，我们可以在条形图中绘制每个类别的概率。显然，模型估计最可能的类别是快乐，考虑到这条推文，这似乎是合理的：

```
preds_df = pd.DataFrame(preds[0])
plt.bar(labels, 100 * preds_df["score"], color='C0')
plt.title(f'"{custom_tweet}"')
plt.ylabel("Class probability (%)")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_77_0.png)

## 结论

恭喜，您现在知道如何训练一个 Transformer 模型来对推文中的情感进行分类了！我们已经看到了两种互补的方法，一种基于特征，一种基于微调，并研究了它们的优缺点。

然而，这只是使用 Transformer 模型构建实际应用程序的第一步，我们还有很长的路要走。以下是您在 NLP 之旅中可能遇到的一些挑战：

> 我的老板昨天就要我的模型投入生产！
在大多数应用中，您的模型不会只是放在某个地方积灰——您希望确保它正在提供预测！当模型被推送到 Hub 时，会自动创建一个推理端点，可以通过 HTTP 请求调用。如果您想了解更多，我们建议查看 [Inference API 文档](https://huggingface.co/docs/api-inference/)。

*我的用户想要更快的预测！*
我们已经看到了解决这个问题的一种方法：使用 DistilBERT。在[第 8 章](#)中，我们将深入探讨知识蒸馏（DistilBERT 的创建过程），以及加速 Transformer 模型的其他技巧。

*你的模型也能做 X 吗？*
正如我们在本章中所暗示的，Transformer 极其通用。在本书的其余部分，我们将探索一系列任务，如问答和命名实体识别，所有这些都使用相同的基本架构。

*我的文本都不是英文的！*
事实证明，Transformer 也有多种语言版本，我们将在[第 4 章](#)中使用它们来同时处理多种语言。

*我没有任何标签！*
如果可用的标记数据非常少，微调可能不是一个选择。在[第 9 章](#)中，我们将探讨一些处理这种情况的技术。

既然我们已经了解了训练和分享 Transformer 所涉及的内容，在下一章中，我们将探索从头开始实现我们自己的 Transformer 模型。

# 第 3 章
Transformer 解剖

在第 2 章中，我们了解了微调和评估 Transformer 所需的内容。现在让我们看看它们是如何在底层工作的。在本章中，我们将探索 Transformer 模型的主要构建块以及如何使用 PyTorch 实现它们。我们还将提供如何在 TensorFlow 中执行相同操作的指导。我们将首先专注于构建注意力机制，然后添加使 Transformer 编码器工作所需的各个部分。我们还将简要了解编码器和解码器模块之间的架构差异。在本章结束时，您将能够自己实现一个简单的 Transformer 模型！

虽然深入理解 Transformer 架构通常对于使用 🤗 Transformers 和为您的用例微调模型并非必需，但它对于理解和驾驭 Transformer 的局限性以及在新领域中使用它们可能有所帮助。

本章还介绍了 Transformer 的分类法，以帮助您理解近年来出现的模型动物园。在深入代码之前，让我们先概述一下引发 Transformer 革命的原始架构。

## Transformer 架构

正如我们在第 1 章中看到的，原始 Transformer 基于*编码器-解码器*架构，该架构广泛用于机器翻译等任务，其中一串单词从一种语言翻译成另一种语言。该架构由两个组件组成：

- *编码器*
将输入的标记序列转换为嵌入向量序列，通常称为*隐藏状态*或*上下文*

- *解码器*
使用编码器的隐藏状态迭代生成输出标记序列，一次生成一个标记

如图 3-1 所示，编码器和解码器本身由几个构建块组成。

![](img/5a3afccbac19a77dd92544d26c81e0e9_81_0.png)

我们很快将详细研究每个组件，但我们已经可以在图 3-1 中看到一些表征 Transformer 架构的特点：

- 输入文本被分词，并使用我们在第 2 章中遇到的技术转换为*标记嵌入*。由于注意力机制不知道标记的相对位置，我们需要一种方法将有关标记位置的一些信息注入到输入中，以建模文本的序列性质。因此，标记嵌入与包含每个标记位置信息的*位置嵌入*相结合。
- 编码器由一堆*编码器层*或“块”组成，类似于计算机视觉中堆叠卷积层。解码器也是如此，它有自己的*解码器层*堆栈。
- 编码器的输出被馈送到每个解码器层，然后解码器为序列中最可能的下一个标记生成预测。此步骤的输出随后被反馈回解码器以生成下一个标记，依此类推，直到达到特殊的序列结束（EOS）标记。在图 3-1 的示例中，假设解码器已经预测了“Die”和“Zeit”。现在它它同样接收这两个输入以及所有编码器的输出，以预测下一个词元“fliegt”。在下一步中，解码器将“fliegt”作为额外输入。我们重复此过程，直到解码器预测出EOS词元或达到最大长度。

Transformer架构最初是为序列到序列任务（如机器翻译）设计的，但编码器和解码器模块很快就被改编为独立模型。尽管存在数百种不同的Transformer模型，但大多数都属于以下三种类型之一：

### 仅编码器

这些模型将输入的文本序列转换为丰富的数值表示，非常适合文本分类或命名实体识别等任务。BERT及其变体（如RoBERTa和DistilBERT）属于这类架构。在此架构中，为给定词元计算的表示同时依赖于左侧（词元之前）和右侧（词元之后）的上下文。这通常被称为*双向注意力*。

### 仅解码器

给定一个文本提示，如“Thanks for lunch, I had a...”，这些模型将通过迭代预测最可能的下一个词来自动补全序列。GPT模型家族属于此类。在此架构中，为给定词元计算的表示仅依赖于左侧上下文。这通常被称为*因果*或*自回归注意力*。

### 编码器-解码器

这些模型用于建模从一个文本序列到另一个文本序列的复杂映射；它们适用于机器翻译和摘要任务。除了我们已经看到的结合了编码器和解码器的Transformer架构外，BART和T5模型也属于此类。

![](img/5a3afccbac19a77dd92544d26c81e0e9_82_0.png)

实际上，仅解码器与仅编码器架构的应用之间的区别有点模糊。例如，像GPT家族中的模型这样的仅解码器模型，可以被用于传统上被认为是序列到序列任务的翻译任务。同样，像BERT这样的仅编码器模型也可以应用于通常与编码器-解码器或仅解码器模型相关的摘要任务。¹

既然你已经对Transformer架构有了高层次的理解，让我们更深入地了解编码器的内部工作原理。

> 1 Y. Liu and M. Lapata, “Text Summarization with Pretrained Encoder”, (2019).

### 编码器

正如我们之前看到的，Transformer的编码器由许多堆叠在一起的编码器层组成。如图3-2所示，每个编码器层接收一系列嵌入向量，并将其通过以下子层：

- 一个多头自注意力层
- 一个应用于每个输入嵌入的全连接前馈层

每个编码器层的输出嵌入与输入具有相同的大小，我们很快会看到，编码器堆栈的主要作用是“更新”输入嵌入，以产生编码了序列中某些上下文信息的表示。例如，如果“keynote”或“phone”等词靠近“apple”，那么“apple”这个词将被更新得更“像公司”而更不像“水果”。

![](img/5a3afccbac19a77dd92544d26c81e0e9_83_0.png)

每个子层还使用了残差连接和层归一化，这是有效训练深度神经网络的标准技巧。但要真正理解Transformer的工作原理，我们需要更深入。让我们从最重要的构建模块开始：自注意力层。

#### 自注意力

正如我们在第1章讨论的，注意力是一种允许神经网络为序列中的每个元素分配不同权重或“注意力”的机制。对于文本序列，元素是词元嵌入，就像我们在第2章遇到的那样，每个词元被映射到一个固定维度的向量。例如，在BERT中，每个词元被表示为一个768维的向量。自注意力中的“自”部分指的是这些权重是为同一组中的所有隐藏状态计算的——例如，编码器的所有隐藏状态。相比之下，与循环模型相关的注意力机制涉及计算每个编码器隐藏状态与给定解码时间步的解码器隐藏状态的相关性。

自注意力背后的主要思想是，我们不是为每个词元使用固定的嵌入，而是可以使用整个序列来计算每个嵌入的加权平均值。另一种表述方式是：给定一个词元嵌入序列 $x_1, ..., x_n$，自注意力产生一个新的嵌入序列 $x'_1, ..., x'_n$，其中每个 $x'_i$ 是所有 $x_j$ 的线性组合：

$$x'_i = \sum_{j=1}^{n} w_{ji} x_j$$

系数 $w_{ji}$ 被称为注意力权重，并经过归一化使得 $\sum_j w_{ji} = 1$。要理解为什么对词元嵌入取平均可能是个好主意，请考虑当你看到“flies”这个词时会想到什么。你可能会想到烦人的昆虫，但如果你得到更多上下文，比如“time flies like an arrow”，那么你会意识到“flies”指的是动词。同样，我们可以通过以不同比例组合所有词元嵌入来为“flies”创建一个包含此上下文的表示，也许通过为“time”和“arrow”的词元嵌入分配更大的权重 $w_{ji}$。以这种方式生成的嵌入被称为上下文化嵌入，它早于Transformer的发明，在像ELMo这样的语言模型中就已出现。² 图3-3展示了该过程的示意图，我们说明了如何根据上下文，通过自注意力为“flies”生成两种不同的表示。

² M.E. Peters et al., “Deep Contextualized Word Representations”, (2017).

![](img/5a3afccbac19a77dd92544d26c81e0e9_85_0.png)

图3-3. 示意图展示了自注意力如何将原始词元嵌入（上）更新为上下文化嵌入（下），以创建包含整个序列信息的表示

现在让我们看看如何计算注意力权重。

#### 缩放点积注意力

实现自注意力层有几种方法，但最常见的是*缩放点积注意力*，它来自介绍Transformer架构的论文。³ 实现此机制需要四个主要步骤：

1. 将每个词元嵌入投影到三个向量，称为*查询*、*键*和*值*。
2. 计算注意力分数。我们使用*相似度函数*来确定查询向量和键向量之间的相关程度。顾名思义，缩放点积注意力的相似度函数是点积，通过嵌入的矩阵乘法高效计算。相似的查询和键将具有较大的点积，而那些共同点不多的则几乎没有重叠。此步骤的输出称为*注意力分数*，对于一个有 *n* 个输入词元的序列，有一个对应的 *n × n* 注意力分数矩阵。

³ A. Vaswani et al., “Attention Is All You Need”, (2017).

3. 计算注意力权重。点积通常可能产生任意大的数字，这可能会使训练过程不稳定。为了解决这个问题，注意力分数首先乘以一个缩放因子以归一化其方差，然后通过softmax进行归一化，以确保所有列值之和为1。得到的 $n \times n$ 矩阵现在包含了所有的注意力权重 $w_{ji}$。
4. 更新词元嵌入。一旦计算出注意力权重，我们将它们与值向量 $v_1, ..., v_n$ 相乘，以获得更新后的表示 $x'_i = \sum_j w_{ji} v_j$。

我们可以使用一个名为*BertViz for Jupyter*的巧妙库来可视化注意力权重的计算方式。该库提供了多个函数，可用于可视化Transformer模型中注意力的不同方面。为了可视化注意力权重，我们可以使用neuron_view模块，它会追踪权重的计算过程，以显示查询和键向量如何组合以产生最终权重。由于BertViz需要访问模型的注意力层，我们将使用BertViz中的模型类实例化我们的BERT检查点，然后使用show()函数为特定的编码器层和注意力头生成交互式可视化。请注意，你需要点击左侧的“+”来激活注意力可视化：

```python
from transformers import AutoTokenizer
from bertviz.transformers_neuron_view import BertModel
from bertviz.neuron_view import show

model_ckpt = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = BertModel.from_pretrained(model_ckpt)
text = "time flies like an arrow"
show(model, "bert", tokenizer, text, display_mode="light", layer=0, head=8)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_86_0.png)

从可视化中，我们可以看到查询和键向量的值表示为垂直条带，每个条带的强度对应于其大小。连接线根据词元之间的注意力进行加权，我们可以看到“flies”的查询向量与“arrow”的键向量具有最强的重叠。

#### 揭秘查询、键与值

初次接触查询、键和值向量的概念时，可能会觉得有些晦涩。它们的命名灵感来源于信息检索系统，但我们可以通过一个简单的类比来理解其含义。想象一下，你正在超市购买晚餐所需的所有食材。你手握菜谱，每种所需食材都可以看作一个查询。当你扫描货架时，你会查看标签（键），并检查它们是否与你清单上的食材匹配（相似度函数）。如果匹配，你就从货架上取下该物品（值）。

在这个类比中，每个匹配食材的标签只能让你获得一件商品。自注意力机制是这个过程更抽象、更“平滑”的版本：超市里的*每个*标签都会根据每个键与查询的匹配程度来匹配食材。因此，如果你的清单上包括一打鸡蛋，你最终可能会拿到10个鸡蛋、一份煎蛋卷和一个鸡翅。

让我们通过实现计算缩放点积注意力的操作图（如图3-4所示）来更详细地了解这个过程。

![](img/5a3afccbac19a77dd92544d26c81e0e9_87_0.png)

本章我们将使用PyTorch来实现Transformer架构，但TensorFlow中的步骤是类似的。我们在表3-1中提供了两个框架中最重要的函数之间的映射。

表3-1. 本章使用的PyTorch和TensorFlow (Keras)类与方法

| PyTorch | TensorFlow (Keras) | 创建/实现 |
| :--- | :--- | :--- |
| nn.Linear | keras.layers.Dense | 一个密集神经网络层 |
| nn.Module | keras.layers.Layer | 模型的构建块 |
| nn.Dropout | keras.layers.Dropout | 一个dropout层 |
| nn.LayerNorm | keras.layers.LayerNormalization | 层归一化 |
| nn.Embedding | keras.layers.Embedding | 一个嵌入层 |
| nn.GELU | keras.activations.gelu | 高斯误差线性单元激活函数 |
| nn.bmm | tf.matmul | 批量矩阵乘法 |
| model.forward | model.call | 模型的前向传播 |

我们需要做的第一件事是对文本进行分词，所以让我们使用分词器来提取输入ID：

```
inputs = tokenizer(text, return_tensors="pt", add_special_tokens=False)
inputs.input_ids

tensor([[ 2051, 10029,  2066,  2019,  8612]])
```

正如我们在第2章所看到的，句子中的每个标记都已映射到分词器词汇表中的唯一ID。为了简化，我们还通过设置`add_special_tokens=False`排除了[CLS]和[SEP]标记。接下来，我们需要创建一些密集嵌入。这里的*密集*意味着嵌入中的每个条目都包含一个非零值。相比之下，我们在第2章看到的独热编码是*稀疏*的，因为除一个条目外所有条目都为零。在PyTorch中，我们可以通过使用`torch.nn.Embedding`层来实现，该层充当每个输入ID的查找表：

```
from torch import nn
from transformers import AutoConfig

config = AutoConfig.from_pretrained(model_ckpt)
token_emb = nn.Embedding(config.vocab_size, config.hidden_size)
token_emb

Embedding(30522, 768)
```

这里我们使用了`AutoConfig`类来加载与bert-base-uncased检查点关联的`config.json`文件。在🤗 Transformers中，每个检查点都分配有一个配置文件，该文件指定了各种超参数，如`vocab_size`和`hidden_size`，在我们的示例中，这表明每个输入ID将映射到存储在`nn.Embedding`中的30,522个嵌入向量之一，每个向量的大小为768。`AutoConfig`类还存储额外的元数据，例如标签名称，这些用于格式化模型的预测。

请注意，此时的标记嵌入与其上下文无关。这意味着同音词（拼写相同但意义不同的词），如前一个示例中的“flies”，具有相同的表示。后续注意力层的作用将是混合这些标记嵌入，以消除歧义并利用其上下文内容来丰富每个标记的表示。

现在我们有了查找表，可以通过输入ID来生成嵌入：

```
inputs_embeds = token_emb(inputs.input_ids)
inputs_embeds.size()

torch.Size([1, 5, 768])
```

这给了我们一个形状为`[batch_size, seq_len, hidden_dim]`的张量，正如我们在第2章所看到的。我们将推迟位置编码，因此下一步是创建查询、键和值向量，并使用点积作为相似度函数计算注意力分数：

```
import torch
from math import sqrt

query = key = value = inputs_embeds
dim_k = key.size(-1)
scores = torch.bmm(query, key.transpose(1,2)) / sqrt(dim_k)
scores.size()

torch.Size([1, 5, 5])
```

这为批次中的每个样本创建了一个5 × 5的注意力分数矩阵。我们稍后会看到，查询、键和值向量是通过对嵌入应用独立的权重矩阵$W_{Q,K,V}$生成的，但为了简单起见，我们暂时让它们相等。在缩放点积注意力中，点积会根据嵌入向量的大小进行缩放，这样在训练过程中就不会出现太多大数字，从而避免接下来要应用的softmax饱和。

![](img/5a3afccbac19a77dd92544d26c81e0e9_89_0.png)

`torch.bmm()`函数执行*批量矩阵乘法*，简化了查询和键向量形状为[batch_size, seq_len, hidden_dim]时的注意力分数计算。如果我们忽略批次维度，我们可以通过简单地将键张量转置为形状[hidden_dim, seq_len]，然后使用矩阵乘法将所有点积收集到一个[seq_len, seq_len]矩阵中，来计算每个查询和键向量之间的点积。由于我们希望独立地对批次中的所有序列执行此操作，因此我们使用`torch.bmm()`，它接受两个批次的矩阵，并将第一个批次中的每个矩阵与第二个批次中的对应矩阵相乘。

现在让我们应用softmax：

```
import torch.nn.functional as F

weights = F.softmax(scores, dim=-1)
weights.sum(dim=-1)

tensor([[1., 1., 1., 1., 1.]], grad_fn=<SumBackward1>)
```

最后一步是将注意力权重乘以值：

```
attn_outputs = torch.bmm(weights, value)
attn_outputs.shape

torch.Size([1, 5, 768])
```

就这样——我们已经完成了实现简化形式自注意力的所有步骤！请注意，整个过程只是两次矩阵乘法和一个softmax，所以你可以将“自注意力”视为一种花哨的平均形式。

让我们将这些步骤包装成一个函数，以便以后使用：

```
def scaled_dot_product_attention(query, key, value):
    dim_k = query.size(-1)
    scores = torch.bmm(query, key.transpose(1, 2)) / sqrt(dim_k)
    weights = F.softmax(scores, dim=-1)
    return torch.bmm(weights, value)
```

我们使用相等查询和键向量的注意力机制会为上下文中的相同单词分配非常大的分数，特别是对于当前单词本身：查询与自身的点积始终为1。但在实践中，一个单词的含义会更好地由上下文中的互补单词来补充，而不是由相同的单词来补充——例如，“flies”的含义通过整合“time”和“arrow”的信息来定义，比再次提及“flies”要好。我们如何促进这种行为呢？

让我们允许模型通过使用三个不同的线性投影将初始标记向量投影到三个不同的空间中，为标记的查询、键和值创建不同的向量集。

#### 多头注意力

在我们的简单示例中，我们只是“原样”使用嵌入来计算注意力分数和权重，但这远非全部。在实践中，自注意力层对每个嵌入应用三个独立的线性变换来生成查询、键和值向量。这些变换投影嵌入，并且每个投影都拥有自己的一组可学习参数，这使得自注意力层能够关注序列的不同语义方面。

事实证明，拥有*多个*线性投影集也是有益的，每个投影集代表一个所谓的*注意力头*。由此产生的*多头注意力层*如图3-5所示。但为什么我们需要多个注意力头呢？原因是一个头的softmax往往主要关注相似性的一个方面。拥有多个头可以让模型同时关注多个方面。例如，一个头可以关注主谓互动，而另一个头则寻找附近的形容词。显然，我们不是将这些关系手工设计到模型中，而是完全从数据中学习。如果你熟悉计算机视觉模型，你可能会看到它与卷积神经网络中滤波器的相似之处，其中一个滤波器可能负责检测人脸，而另一个则在图像中寻找汽车的轮子。

#### 多头注意力

让我们首先通过编写一个单头注意力来实现这一层：

```python
class AttentionHead(nn.Module):
    def __init__(self, embed_dim, head_dim):
        super().__init__()
        self.q = nn.Linear(embed_dim, head_dim)
        self.k = nn.Linear(embed_dim, head_dim)
        self.v = nn.Linear(embed_dim, head_dim)

    def forward(self, hidden_state):
        attn_outputs = scaled_dot_product_attention(
            self.q(hidden_state), self.k(hidden_state), self.v(hidden_state))
        return attn_outputs
```

这里我们初始化了三个独立的线性层，它们对嵌入向量应用矩阵乘法，生成形状为 [batch_size, seq_len, head_dim] 的张量，其中 `head_dim` 是我们投影到的维度数。虽然 `head_dim` 不必小于词元的嵌入维度数（`embed_dim`），但在实践中，它通常被选为 `embed_dim` 的倍数，以便每个头的计算量保持恒定。例如，BERT 有 12 个注意力头，因此每个头的维度是 768/12 = 64。

现在我们有了一个单头注意力，我们可以将每个头的输出拼接起来，以实现完整的多头注意力层：

```python
class MultiHeadAttention(nn.Module):
    def __init__(self, config):
        super().__init__()
        embed_dim = config.hidden_size
        num_heads = config.num_attention_heads
        head_dim = embed_dim // num_heads
        self.heads = nn.ModuleList(
            [AttentionHead(embed_dim, head_dim) for _ in range(num_heads)]
        )
        self.output_linear = nn.Linear(embed_dim, embed_dim)

    def forward(self, hidden_state):
        x = torch.cat([h(hidden_state) for h in self.heads], dim=-1)
        x = self.output_linear(x)
        return x
```

请注意，来自注意力头的拼接输出还会通过一个最终的线性层，以产生一个形状为 [batch_size, seq_len, hidden_dim] 的输出张量，该张量适用于下游的前馈网络。为了确认，让我们看看多头注意力层是否产生了我们输入的预期形状。我们在初始化 `MultiHeadAttention` 模块时，传递了我们之前从预训练 BERT 模型加载的配置。这确保了我们使用与 BERT 相同的设置：

```python
multihead_attn = MultiHeadAttention(config)
attn_output = multihead_attn(inputs_embeds)
attn_output.size()

torch.Size([1, 5, 768])
```

它成功了！为了结束关于注意力的这一节，让我们再次使用 BertViz 来可视化单词 "flies" 在两种不同用法下的注意力。这里我们可以使用 BertViz 的 `head_view()` 函数，通过计算预训练检查点的注意力并指出句子边界的位置来实现：

```python
from bertviz import head_view
from transformers import AutoModel

model = AutoModel.from_pretrained(model_ckpt, output_attentions=True)

sentence_a = "time flies like an arrow"
sentence_b = "fruit flies like a banana"

viz_inputs = tokenizer(sentence_a, sentence_b, return_tensors='pt')
attention = model(**viz_inputs).attentions
sentence_b_start = (viz_inputs.token_type_ids == 0).sum(dim=1)
tokens = tokenizer.convert_ids_to_tokens(viz_inputs.input_ids[0])

head_view(attention, tokens, sentence_b_start, heads=[8])
```

此可视化将注意力权重显示为连接正在更新其嵌入的词元（左侧）与每个被关注的词（右侧）的线条。线条的强度表示注意力权重的强度，深色线条代表接近 1 的值，浅色线条代表接近 0 的值。

在这个例子中，输入包含两个句子，而 [CLS] 和 [SEP] 是我们在第 2 章遇到的 BERT 分词器中的特殊词元。从可视化中我们可以看到的一点是，属于同一句子的词之间的注意力权重最强，这表明 BERT 能够识别出它应该关注同一句子中的词。然而，对于单词 "flies"，我们可以看到 BERT 在第一个句子中识别出 "arrow" 是重要的，在第二个句子中识别出 "fruit" 和 "banana" 是重要的。这些注意力权重使模型能够根据 "flies" 出现的上下文，区分它是用作动词还是名词！

现在我们已经介绍了注意力，让我们来看看实现编码器层中缺失的部分：逐位置前馈网络。

#### 前馈层

编码器和解码器中的前馈子层只是一个简单的两层全连接神经网络，但有一个特点：它不是将整个嵌入序列作为一个向量来处理，而是*独立地*处理每个嵌入。因此，这一层通常被称为*逐位置前馈层*。你可能也会看到它被称为核大小为一的一维卷积，这通常是有计算机视觉背景的人的说法（例如，OpenAI GPT 代码库就使用了这种命名法）。文献中的一个经验法则是，第一层的隐藏大小是嵌入大小的四倍，并且最常使用 GELU 激活函数。据推测，这是大部分容量和记忆发生的地方，并且在扩展模型时，这部分通常是最常被缩放的。我们可以将其作为一个简单的 `nn.Module` 实现如下：

```python
class FeedForward(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.linear_1 = nn.Linear(config.hidden_size, config.intermediate_size)
        self.linear_2 = nn.Linear(config.intermediate_size, config.hidden_size)
        self.gelu = nn.GELU()
        self.dropout = nn.Dropout(config.hidden_dropout_prob)

    def forward(self, x):
        x = self.linear_1(x)
        x = self.gelu(x)
        x = self.linear_2(x)
        x = self.dropout(x)
        return x
```

请注意，像 `nn.Linear` 这样的前馈层通常应用于形状为 (batch_size, input_dim) 的张量，它独立地作用于批处理维度的每个元素。实际上，除了最后一个维度之外的任何维度都是如此，因此当我们传递一个形状为 (batch_size, seq_len, hidden_dim) 的张量时，该层会独立地应用于批处理和序列中的所有词元嵌入，这正是我们想要的。让我们通过传递注意力输出来测试一下：

```python
feed_forward = FeedForward(config)
ff_outputs = feed_forward(attn_outputs)
ff_outputs.size()

torch.Size([1, 5, 768])
```

我们现在拥有了创建一个功能齐全的 Transformer 编码器层的所有要素！唯一需要决定的是在哪里放置跳跃连接和层归一化。让我们看看这如何影响模型架构。

#### 添加层归一化

如前所述，Transformer 架构使用了*层归一化*和*跳跃连接*。前者将批处理中的每个输入归一化为零均值和单位方差。跳跃连接将张量传递到模型的下一层而不进行处理，并将其添加到已处理的张量中。在将层归一化放置在 Transformer 的编码器或解码器层中时，文献中主要有两种选择：

- *后层归一化*：这是 Transformer 论文中使用的安排；它将层归一化放置在跳跃连接之间。这种安排从头开始训练很棘手，因为梯度可能会发散。因此，你经常会看到一个称为*学习率预热*的概念，即在训练期间将学习率从一个小值逐渐增加到某个最大值。

- *前层归一化*：这是文献中最常见的安排；它将层归一化放置在跳跃连接的范围内。这在训练期间往往更加稳定，并且通常不需要任何学习率预热。

这两种安排的区别如图 3-6 所示。

#### Transformer编码器层

![](img/5a3afccbac19a77dd92544d26c81e0e9_95_0.png)

图3-6. Transformer编码器层中层归一化的不同排列方式

我们将使用第二种排列方式，因此可以简单地将我们的构建模块组合如下：

```python
class TransformerEncoderLayer(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.layer_norm_1 = nn.LayerNorm(config.hidden_size)
        self.layer_norm_2 = nn.LayerNorm(config.hidden_size)
        self.attention = MultiHeadAttention(config)
        self.feed_forward = FeedForward(config)

    def forward(self, x):
        # Apply layer normalization and then copy input into query, key, value
        hidden_state = self.layer_norm_1(x)
        # Apply attention with a skip connection
        x = x + self.attention(hidden_state)
        # Apply feed-forward layer with a skip connection
        x = x + self.feed_forward(self.layer_norm_2(x))
        return x
```

现在让我们用输入嵌入来测试一下：

```python
encoder_layer = TransformerEncoderLayer(config)
inputs_embeds.shape, encoder_layer(inputs_embeds).size()

(torch.Size([1, 5, 768]), torch.Size([1, 5, 768]))
```

我们现在已经从零开始实现了第一个Transformer编码器层！然而，我们设置编码器层的方式有一个注意事项：它们对令牌的位置完全不变。由于多头注意力层本质上是一个花哨的加权和，令牌位置的信息就丢失了。⁴

幸运的是，有一个简单的技巧可以使用位置嵌入来融入位置信息。让我们来看看。

#### 位置嵌入

位置嵌入基于一个简单但非常有效的想法：用一个依赖于位置的值模式（排列成一个向量）来增强令牌嵌入。如果这个模式对每个位置都是特征性的，那么每个堆栈中的注意力头和前馈层就可以学习将位置信息融入到它们的变换中。

有几种方法可以实现这一点，最受欢迎的方法之一是使用可学习的模式，尤其是在预训练数据集足够大的时候。这与令牌嵌入的工作方式完全相同，只是使用位置索引而不是令牌ID作为输入。通过这种方法，在预训练期间可以学习到一种高效编码令牌位置的方式。

让我们创建一个自定义的`Embeddings`模块，它将一个将`input_ids`投影到密集隐藏状态的令牌嵌入层，与一个对`position_ids`执行相同操作的位置嵌入层结合起来。得到的嵌入就是这两个嵌入的简单相加：

```python
class Embeddings(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.token_embeddings = nn.Embedding(config.vocab_size,
                                            config.hidden_size)
        self.position_embeddings = nn.Embedding(config.max_position_embeddings,
                                                config.hidden_size)
        self.layer_norm = nn.LayerNorm(config.hidden_size, eps=1e-12)
        self.dropout = nn.Dropout()

    def forward(self, input_ids):
        # Create position IDs for input sequence
        seq_length = input_ids.size(1)
        position_ids = torch.arange(seq_length, dtype=torch.long).unsqueeze(0)
        # Create token and position embeddings
        token_embeddings = self.token_embeddings(input_ids)
        position_embeddings = self.position_embeddings(position_ids)
        # Combine token and position embeddings
        embeddings = token_embeddings + position_embeddings
        embeddings = self.layer_norm(embeddings)
        embeddings = self.dropout(embeddings)
        return embeddings
```

> 4 用更专业的术语来说，自注意力层和前馈层被称为*置换等变*——如果输入被置换，那么层的相应输出也会以完全相同的方式被置换。

```python
embedding_layer = Embeddings(config)
embedding_layer(inputs.input_ids).size()

torch.Size([1, 5, 768])
```

我们看到，嵌入层现在为每个令牌创建了一个单一的、密集的嵌入。

虽然可学习的位置嵌入易于实现且被广泛使用，但也有一些替代方案：

*绝对位置表示*
Transformer模型可以使用由调制的正弦和余弦信号组成的静态模式来编码令牌的位置。当没有大量可用数据时，这种方法尤其有效。

*相对位置表示*
虽然绝对位置很重要，但有人可能会认为，在计算嵌入时，周围的令牌是最重要的。相对位置表示遵循这一直觉，并编码令牌之间的相对位置。这不能仅仅通过在开始时引入一个新的相对嵌入层来实现，因为相对嵌入会根据我们从序列的哪个位置关注该令牌而对每个令牌发生变化。相反，注意力机制本身被修改，加入了考虑令牌之间相对位置的额外项。像DeBERTa这样的模型就使用了这种表示。⁵

现在让我们将所有这些结合起来，构建一个完整的Transformer编码器，将嵌入与编码器层组合在一起：

```python
class TransformerEncoder(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.embeddings = Embeddings(config)
        self.layers = nn.ModuleList([TransformerEncoderLayer(config)
                                    for _ in range(config.num_hidden_layers)])

    def forward(self, x):
        x = self.embeddings(x)
        for layer in self.layers:
            x = layer(x)
        return x
```

让我们检查一下编码器的输出形状：

> 5 通过结合绝对位置表示和相对位置表示的思想，旋转位置嵌入在许多任务上取得了出色的结果。GPT-Neo就是一个使用旋转位置嵌入的模型示例。

```python
encoder = TransformerEncoder(config)
encoder(inputs.input_ids).size()

torch.Size([1, 5, 768])
```

我们可以看到，我们为批次中的每个令牌都得到了一个隐藏状态。这种输出格式使得该架构非常灵活，我们可以轻松地将其应用于各种任务，例如在掩码语言建模中预测缺失的令牌，或在问答中预测答案的起始和结束位置。在下一节中，我们将看到如何构建一个像第2章中使用的分类器。

#### 添加分类头

Transformer模型通常分为与任务无关的主体和与任务特定的头部。我们将在第4章中再次遇到这种模式，届时我们将探讨🤗 Transformers的设计模式。我们到目前为止构建的是主体，因此如果我们希望构建一个文本分类器，就需要在该主体上附加一个分类头。我们有每个令牌的隐藏状态，但只需要进行一次预测。有几种方法可以解决这个问题。传统上，此类模型中的第一个令牌用于预测，我们可以附加一个dropout层和一个线性层来进行分类预测。以下类扩展了现有的编码器用于序列分类：

```python
class TransformerForSequenceClassification(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.encoder = TransformerEncoder(config)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)
        self.classifier = nn.Linear(config.hidden_size, config.num_labels)

    def forward(self, x):
        x = self.encoder(x)[:, 0, :] # select hidden state of [CLS] token
        x = self.dropout(x)
        x = self.classifier(x)
        return x
```

在初始化模型之前，我们需要定义我们想要预测的类别数量：

```python
config.num_labels = 3
encoder_classifier = TransformerForSequenceClassification(config)
encoder_classifier(inputs.input_ids).size()

torch.Size([1, 3])
```

这正是我们一直在寻找的。对于批次中的每个示例，我们在输出中得到每个类别的未归一化对数几率。这对应于我们在第2章中用于检测推文中情绪的BERT模型。

至此，我们完成了对编码器的分析，以及如何将其与特定任务的头部相结合。现在，让我们将注意力（双关语！）转向解码器。

### 解码器

如图3-7所示，解码器与编码器的主要区别在于解码器有*两个*注意力子层：

- *带掩码的多头自注意力层*
    确保我们在每个时间步生成的令牌仅基于过去的输出和当前正在预测的令牌。如果没有这个，解码器在训练时可能会通过简单地复制目标翻译来作弊；对输入进行掩码确保了任务不会变得微不足道。

- *编码器-解码器注意力层*
    对编码器堆栈的输出键和值向量执行多头注意力，其中解码器的中间表示充当查询。⁶ 这样，编码器-解码器注意力层学会了如何关联来自两个不同序列的令牌，例如两种不同的语言。解码器在每个块中都可以访问编码器的键和值。

让我们看看需要对自注意力层进行哪些修改以包含掩码，并将编码器-解码器注意力层的实现留作作业问题。带掩码自注意力的技巧是引入一个*掩码矩阵*，其下对角线为1，上方为0：

```
seq_len = inputs.input_ids.size(-1)
mask = torch.tril(torch.ones(seq_len, seq_len)).unsqueeze(0)
mask[0]

tensor([[1., 0., 0., 0., 0.],
        [1., 1., 0., 0., 0.],
        [1., 1., 1., 0., 0.],
        [1., 1., 1., 1., 0.],
        [1., 1., 1., 1., 1.]])
```

这里我们使用了PyTorch的`tril()`函数来创建下三角矩阵。一旦我们有了这个掩码矩阵，我们就可以通过使用`Tensor.masked_fill()`将所有零替换为负无穷大，来防止每个注意力头窥视未来的令牌：

```
scores.masked_fill(mask == 0, -float("inf"))
```

> 6 注意，与自注意力层不同，编码器-解码器注意力中的键和查询向量可以具有不同的长度。这是因为编码器和解码器输入通常涉及不同长度的序列。因此，该层中的注意力分数矩阵是矩形的，而不是方形的。

```
tensor([[[26.8082, -inf, -inf, -inf, -inf],
         [-0.6981, 26.9043, -inf, -inf, -inf],
         [-2.3190, 1.2928, 27.8710, -inf, -inf],
         [-0.5897, 0.3497, -0.3807, 27.5488, -inf],
         [ 0.5275, 2.0493, -0.4869, 1.6100, 29.0893]]],
grad_fn=<MaskedFillBackward0>)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_100_0.png)

通过将上三角值设置为负无穷大，我们保证了在对分数进行softmax后，所有注意力权重都为零，因为 $e^{-\infty} = 0$（回想一下softmax计算的是归一化指数）。我们可以通过对本章前面实现的缩放点积注意力函数进行微小修改，轻松地包含这种掩码行为：

```
def scaled_dot_product_attention(query, key, value, mask=None):
    dim_k = query.size(-1)
    scores = torch.bmm(query, key.transpose(1, 2)) / sqrt(dim_k)
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float("-inf"))
    weights = F.softmax(scores, dim=-1)
    return weights.bmm(value)
```

从这里开始，构建解码器层就很简单了；我们建议读者参考Andrej Karpathy优秀的minGPT实现以获取详细信息。

我们在这里给了你很多技术信息，但现在你应该对Transformer架构的每个部分如何工作有了很好的理解。在我们继续构建比文本分类更高级的任务模型之前，让我们通过稍微退后一步，看看不同Transformer模型的全景以及它们之间的关系来结束本章。

> ### 揭秘编码器-解码器注意力

让我们看看是否能揭开编码器-解码器注意力的神秘面纱。想象一下，你（解码器）正在教室里参加考试。你的任务是根据之前的单词（解码器输入）预测下一个单词，这听起来很简单，但实际上极其困难（你自己试试，预测本书中一段话的下一个单词）。幸运的是，你的邻居（编码器）有完整的文本。不幸的是，他们是一名外国交换生，文本是他们的母语。作为狡猾的学生，你想出了一个作弊的方法。你画了一个小卡通图，说明你已有的文本（查询），并把它交给你的邻居。他们试图找出哪段文字与该描述匹配（键），画一个卡通图描述该段文字之后的单词（值），然后传回给你。有了这个系统，你就能在考试中取得优异成绩。

### 认识Transformer

正如你在本章所看到的，Transformer模型有三种主要架构：编码器、解码器和编码器-解码器。早期Transformer模型的初步成功引发了模型开发的寒武纪大爆发，研究人员在各种不同规模和性质的数据集上构建模型，使用新的预训练目标，并调整架构以进一步提高性能。尽管模型动物园仍在快速增长，但它们仍然可以分为这三类。

在本节中，我们将简要概述每个类别中最重要的Transformer模型。让我们首先看看Transformer的家族树。

### Transformer生命之树

随着时间的推移，三种主要架构中的每一种都经历了自身的演变。如图3-8所示，该图展示了一些最突出的模型及其后代。

![](img/5a3afccbac19a77dd92544d26c81e0e9_102_0.png)

图3-8. 一些最突出的Transformer架构概览

🤗 Transformers中包含了超过50种不同的架构，这棵家族树绝没有提供所有现有架构的完整概述：它只是突出了一些架构里程碑。我们在本章中已经深入介绍了原始的Transformer架构，所以让我们仔细看看一些关键的后代，从编码器分支开始。

### 编码器分支

第一个基于Transformer架构的纯编码器模型是BERT。在它发布时，它在流行的GLUE基准测试⁷上超越了所有最先进的模型，该基准测试衡量了跨多个不同难度任务的自然语言理解（NLU）。随后，BERT的预训练目标和架构被调整以进一步提高性能。纯编码器模型在NLU任务（如文本分类、命名实体识别和问答）的研究和工业中仍然占据主导地位。让我们简要看看BERT模型及其变体：

> 7 A. Wang et al., “GLUE: A Multi-Task Benchmark and Analysis Platform for Natural Language Understanding”, (2018).

#### BERT

BERT通过两个目标进行预训练：预测文本中的掩码令牌，以及确定一个文本段落是否可能跟随另一个。⁸ 前者任务称为*掩码语言建模*（MLM），后者称为*下一句预测*（NSP）。

#### DistilBERT

尽管BERT取得了很好的结果，但其规模可能使其在需要低延迟的环境中部署变得棘手。通过在预训练期间使用一种称为知识蒸馏的技术，DistilBERT在使用更少40%内存和快60%的情况下，达到了BERT性能的97%。⁹ 你可以在第8章中找到更多关于知识蒸馏的细节。

#### RoBERTa

BERT发布后的一项研究表明，通过修改预训练方案可以进一步提高其性能。RoBERTa训练时间更长，使用更大的批次和更多的训练数据，并且它放弃了NSP任务。¹⁰ 总的来说，这些变化与原始BERT模型相比显著提高了其性能。

#### XLM

在跨语言语言模型（XLM）¹¹的工作中，探索了几种构建多语言模型的预训练目标，包括来自GPT类模型的自回归语言建模和来自BERT的MLM。此外，XLM预训练论文的作者引入了*翻译语言建模*（TLM），这是MLM扩展到多语言输入。通过实验这些预训练任务，他们在几个多语言NLU基准测试以及翻译任务上取得了最先进的结果。

#### XLM-RoBERTa

在XLM和RoBERTa的工作之后，XLM-RoBERTa或XLM-R模型通过大规模扩展训练数据，将多语言预训练更进一步。¹² 使用Common Crawl语料库，其开发者创建了一个包含2.5太字节文本的数据集；然后他们在这个数据集上使用MLM训练了一个编码器。

8 J. Devlin et al., “BERT: Pre-Training of Deep Bidirectional Transformers for Language Understanding”, (2018).
9 V. Sanh et al., “DistilBERT, a Distilled Version of BERT: Smaller, Faster, Cheaper and Lighter”, (2019).
10 Y. Liu et al., “RoBERTa: A Robustly Optimized BERT Pretraining Approach”, (2019).
11 G. Lample, and A. Conneau, “Cross-Lingual Language Model Pretraining”, (2019).
12 A. Conneau et al., “Unsupervised Cross-Lingual Representation Learning at Scale”, (2019).

#### ALBERT

ALBERT模型引入了三项改进，使编码器架构更加高效。13 首先，它将词嵌入维度与隐藏维度解耦，从而允许嵌入维度较小，节省参数量，尤其是在词汇表规模较大时。其次，所有层共享相同参数，进一步减少了有效参数数量。最后，NSP（下一句预测）目标被替换为句子顺序预测：模型需要预测两个连续句子的顺序是否被调换，而不是预测它们是否属于同一对。这些改进使得训练更大规模但参数更少的模型成为可能，并在自然语言理解任务上达到更优性能。

#### ELECTRA

标准MLM（掩码语言模型）预训练目标的一个局限性是，在每个训练步骤中，只有被掩码的词元的表示会被更新，而其他输入词元则不会。为解决此问题，ELECTRA采用双模型方法：14 第一个模型（通常较小）作为标准掩码语言模型工作，预测被掩码的词元。第二个模型，称为*判别器*，则负责预测第一个模型输出中哪些词元最初被掩码。因此，判别器需要对每个词元进行二元分类，这使得训练效率提高了30倍。对于下游任务，判别器像标准BERT模型一样进行微调。

#### DeBERTa

DeBERTa模型引入了两项架构改进。15 首先，每个词元被表示为两个向量：一个用于内容，另一个用于相对位置。通过将词元的内容与其相对位置解耦，自注意力层可以更好地建模附近词元对之间的依赖关系。另一方面，词的绝对位置也很重要，尤其是在解码时。因此，在词元解码头的softmax层之前添加了绝对位置嵌入。DeBERTa是首个（作为集成模型）在SuperGLUE基准测试16上超越人类基线的模型，该基准测试是GLUE的更难版本，包含多个用于衡量自然语言理解性能的子任务。

既然我们已经重点介绍了一些主要的仅编码器架构，让我们来看看仅解码器模型。

### 解码器分支

Transformer解码器模型的进展在很大程度上由OpenAI引领。这些模型在预测序列中的下一个词方面表现卓越，因此主要用于文本生成任务（更多详情见第5章）。它们的进展得益于使用更大的数据集以及将语言模型扩展到越来越大的规模。让我们来看看这些迷人的生成模型的演变：

*GPT*
GPT的引入结合了自然语言处理中的两个关键思想：17 新颖高效的Transformer解码器架构，以及迁移学习。在这种设置下，模型通过基于前面的词预测下一个词来进行预训练。该模型在BookCorpus上训练，并在分类等下游任务上取得了优异成果。

*GPT-2*
受这种简单且可扩展的预训练方法成功的启发，原始模型和训练集被扩展以产生GPT-2。18 该模型能够生成长序列的连贯文本。由于担心可能被滥用，该模型以分阶段方式发布，先发布较小模型，后发布完整模型。

*CTRL*
像GPT-2这样的模型可以延续输入序列（也称为*提示*）。然而，用户对生成序列的风格控制有限。条件Transformer语言（CTRL）模型通过在序列开头添加“控制词元”来解决此问题。19 这些控制词元允许控制生成文本的风格，从而实现多样化的生成。

#### GPT-3

继将GPT扩展到GPT-2的成功之后，对不同规模语言模型行为的深入分析揭示，存在简单的幂律来支配计算量、数据集大小、模型大小与语言模型性能之间的关系。20 受这些见解的启发，GPT-2被扩展了100倍，产生了GPT-3，21 拥有1750亿参数。除了能够生成令人印象深刻的逼真文本段落外，该模型还展现出小样本学习能力：通过提供少量新任务的示例（如将文本翻译为代码），模型能够在新样本上完成该任务。OpenAI尚未开源此模型，但通过OpenAI API提供接口。

#### GPT-Neo/GPT-J-6B

GPT-Neo和GPT-J-6B是类似GPT的模型，由EleutherAI训练，这是一个旨在重新创建和发布GPT-3规模模型的研究者集体。22 当前模型是完整1750亿参数模型的较小变体，参数量分别为13亿、27亿和60亿，与OpenAI提供的较小GPT-3模型具有竞争力。

Transformer生命之树的最后一个分支是编码器-解码器模型。让我们来看看。

### 编码器-解码器分支

尽管使用单个编码器或解码器堆栈构建模型已成为常态，但Transformer架构有几种编码器-解码器变体，在自然语言理解和自然语言生成领域都有新颖的应用：

#### T5

T5模型通过将所有自然语言理解和自然语言生成任务转换为文本到文本任务来统一它们。23 所有任务都被构建为序列到序列任务，采用编码器-解码器架构是自然的。例如，对于文本分类问题，这意味着文本用作编码器输入，解码器必须生成标签作为普通文本，而不是类别。我们将在第6章更详细地探讨这一点。T5架构使用原始的Transformer架构。使用大型爬取的C4数据集，模型通过掩码语言建模以及SuperGLUE任务进行预训练，将所有任务都转换为文本到文本任务。拥有110亿参数的最大模型在多个基准测试上取得了最先进的结果。

#### BART

BART在编码器-解码器架构中结合了BERT和GPT的预训练过程。24 输入序列经历多种可能的转换之一，从简单的掩码到句子排列、词元删除和文档旋转。这些修改后的输入通过编码器传递，解码器必须重建原始文本。这使得模型更加灵活，因为它可以用于自然语言理解和自然语言生成任务，并且在两者上都达到了最先进的性能。

#### M2M-100

传统上，翻译模型是为一对语言和一个翻译方向构建的。自然，这无法扩展到多种语言，此外，语言对之间可能存在共享知识，可用于稀有语言之间的翻译。M2M-100是首个可以在100种语言之间进行翻译的模型。25 这允许在稀有和代表性不足的语言之间进行高质量翻译。该模型使用前缀词元（类似于特殊的[CLS]词元）来指示源语言和目标语言。

#### BigBird

Transformer模型的一个主要限制是最大上下文大小，这是由于注意力机制的二次内存需求。BigBird通过使用线性扩展的稀疏注意力形式来解决此问题。26 这允许将上下文从大多数BERT模型中的512个词元大幅扩展到BigBird中的4096个。这在需要保留长距离依赖关系的情况下特别有用，例如文本摘要。

本节中我们看到的所有模型的预训练检查点都可在Hugging Face Hub上获取，并可以使用🤗 Transformers针对您的用例进行微调，如前一章所述。

## 结论

在本章中，我们从Transformer架构的核心开始，深入探讨了自注意力机制，随后添加了构建一个

---

**参考文献**

13 Z. Lan 等人，《ALBERT: A Lite BERT for Self-Supervised Learning of Language Representations》，(2019)。
14 K. Clark 等人，《ELECTRA: Pre-Training Text Encoders as Discriminators Rather Than Generators》，(2020)。
15 P. He 等人，《DeBERTa: Decoding-Enhanced BERT with Disentangled Attention》，(2020)。
16 A. Wang 等人，《SuperGLUE: A Stickier Benchmark for General-Purpose Language Understanding Systems》，(2019)。
17 A. Radford 等人，《Improving Language Understanding by Generative Pre-Training》，OpenAI (2018)。
18 A. Radford 等人，《Language Models Are Unsupervised Multitask Learners》，OpenAI (2019)。
19 N.S. Keskar 等人，《CTRL: A Conditional Transformer Language Model for Controllable Generation》，(2019)。
20 J. Kaplan 等人，《Scaling Laws for Neural Language Models》，(2020)。
21 T. Brown 等人，《Language Models Are Few-Shot Learners》，(2020)。
22 S. Black 等人，《GPT-Neo: Large Scale Autoregressive Language Modeling with Mesh-TensorFlow》，(2021)；B. Wang 和 A. Komatsuzaki，《GPT-J-6B: A 6 Billion Parameter Autoregressive Language Model》，(2021)。
23 C. Raffel 等人，《Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer》，(2019)。
24 M. Lewis 等人，《BART: Denoising Sequence-to-Sequence Pre-Training for Natural Language Generation, Translation, and Comprehension》，(2019)。
25 A. Fan 等人，《Beyond English-Centric Multilingual Machine Translation》，(2020)。
26 M. Zaheer 等人，《Big Bird: Transformers for Longer Sequences》，(2020)。

## 第四章
多语言命名实体识别

到目前为止，本书中我们一直应用Transformer来处理英语语料库上的NLP任务——但当你的文档是用希腊语、斯瓦希里语或克林贡语写成时，该怎么办呢？一种方法是在Hugging Face Hub上搜索合适的预训练语言模型，并在当前任务上对其进行微调。然而，这些预训练模型往往只存在于“高资源”语言中，如德语、俄语或普通话，因为这些语言有大量网络文本可用于预训练。另一个常见的挑战出现在你的语料库是多语言的时候：在生产环境中维护多个单语模型，对你或你的工程团队来说都不会是一件轻松的事。

幸运的是，有一类多语言Transformer模型可以解救我们。与BERT类似，这些模型使用掩码语言建模作为预训练目标，但它们是在超过一百种语言的文本上联合训练的。通过在涵盖多种语言的大型语料库上进行预训练，这些多语言Transformer模型能够实现*零样本跨语言迁移*。这意味着，在一个语言上微调过的模型，无需任何额外训练，就可以应用于其他语言！这也使得这些模型非常适合处理“语码转换”，即说话者在单次对话中交替使用两种或多种语言或方言的情况。

在本章中，我们将探索如何微调一个名为XLM-RoBERTa（在第三章中介绍过）¹的单一Transformer模型，以执行跨多种语言的命名实体识别（NER）。正如我们在第一章中看到的，NER是一项常见的NLP任务，用于识别文本中的人名、组织或地点等实体。这些实体可用于各种应用，例如从公司文档中获取洞察、提升搜索引擎质量，或仅仅是为语料库构建结构化数据库。

> 1 A. Conneau 等人，“Unsupervised Cross-Lingual Representation Learning at Scale”，(2019)。

在本章中，假设我们想为一家位于瑞士的客户执行NER任务，瑞士有四种官方语言（英语通常作为它们之间的桥梁）。让我们首先为这个问题获取一个合适的多语言语料库。

> 零样本迁移或零样本学习通常指的是在一个标签集上训练模型，然后在另一个不同的标签集上评估它的任务。在Transformer的语境下，零样本学习也可能指像GPT-3这样的语言模型在未经过微调的下游任务上进行评估的情况。

#### 数据集

在本章中，我们将使用跨语言多编码器迁移评估基准（XTREME）的一个子集，称为WikiANN或PAN-X。²该数据集包含多种语言的维基百科文章，包括瑞士最常用的四种语言：德语（62.9%）、法语（22.9%）、意大利语（8.4%）和英语（5.9%）。每篇文章都使用“内部-外部-开始”（IOB2）格式标注了LOC（地点）、PER（人物）和ORG（组织）标签。在这种格式中，B-前缀表示实体的开始，属于同一实体的连续词元被赋予I-前缀。O标签表示该词元不属于任何实体。例如，以下句子：

Jeff Dean is a computer scientist at Google in California

在IOB2格式下的标注如表4-1所示。

表4-1. 一个带命名实体标注的序列示例

| 词元 | Jeff | Dean | is | a | computer | scientist | at | Google | in | California |
|---|---|---|---|---|---|---|---|---|---|---|
| 标签 | B-PER | I-PER | O | O | O | O | O | B-ORG | O | B-LOC |

要加载XTREME中的PAN-X子集之一，我们需要知道将哪个*数据集配置*传递给`load_dataset()`函数。每当处理具有多个领域的数据集时，可以使用`get_dataset_config_names()`函数来查找可用的子集：

2 J. Hu 等人，“XTREME: A Massively Multilingual Multi-Task Benchmark for Evaluating Cross-Lingual Generalization”，(2020)；X. Pan 等人，“Cross-Lingual Name Tagging and Linking for 282 Languages”，*Proceedings of the 55th Annual Meeting of the Association for Computational Linguistics* 1 (July 2017): 1946–1958, http://dx.doi.org/10.18653/v1/P17-1178.

```python
from datasets import get_dataset_config_names

xtreme_subsets = get_dataset_config_names("xtreme")
print(f"XTREME has {len(xtreme_subsets)} configurations")
XTREME has 183 configurations
```

哇，配置真多！让我们缩小搜索范围，只查找以“PAN”开头的配置：

```python
panx_subsets = [s for s in xtreme_subsets if s.startswith("PAN")]
panx_subsets[:3]
['PAN-X.af', 'PAN-X.ar', 'PAN-X.bg']
```

好的，看来我们已经确定了PAN-X子集的命名规则：每个子集都有一个双字母后缀，看起来是ISO 639-1语言代码。这意味着要加载德语语料库，我们需要将`de`代码传递给`load_dataset()`的`name`参数，如下所示：

```python
from datasets import load_dataset

load_dataset("xtreme", name="PAN-X.de")
```

为了创建一个真实的瑞士语料库，我们将根据各语言的使用比例，从PAN-X中抽取德语（de）、法语（fr）、意大利语（it）和英语（en）语料库。这将造成一种在现实世界数据集中非常常见的语言不平衡现象，即获取少数语言的标注样本可能成本高昂，因为缺乏精通该语言的领域专家。这个不平衡的数据集将模拟在开发多语言应用时常见的场景，我们将看到如何构建一个适用于所有语言的模型。

为了跟踪每种语言，让我们创建一个Python的`defaultdict`，将语言代码作为键，类型为`DatasetDict`的PAN-X语料库作为值：

```python
from collections import defaultdict
from datasets import DatasetDict

langs = ["de", "fr", "it", "en"]
fracs = [0.629, 0.229, 0.084, 0.059]
# 如果键不存在，则返回一个DatasetDict
panx_ch = defaultdict(DatasetDict)

for lang, frac in zip(langs, fracs):
    # 加载单语语料库
    ds = load_dataset("xtreme", name=f"PAN-X.{lang}")
    # 根据使用比例对每个划分进行打乱和降采样
    for split in ds:
        panx_ch[lang][split] = (
            ds[split]
            .shuffle(seed=0)
            .select(range(int(frac * ds[split].num_rows))))
```

这里我们使用了`shuffle()`方法来确保不会无意中对数据集划分产生偏差，而`select()`允许我们根据`fracs`中的值对每个语料库进行降采样。让我们通过访问`Dataset.num_rows`属性，查看训练集中每种语言有多少样本：

```python
import pandas as pd

pd.DataFrame({lang: [panx_ch[lang]["train"].num_rows] for lang in langs},
             index=["Number of training examples"])
```

| | de | fr | it | en |
|---|---|---|---|---|
| 训练样本数量 | 12580 | 4580 | 1680 | 1180 |

根据设计，德语的样本数量比其他所有语言的总和还要多，因此我们将以它为起点，执行零样本跨语言迁移到法语、意大利语和英语。让我们检查德语语料库中的一个样本：

```python
element = panx_ch["de"]["train"][0]
for key, value in element.items():
    print(f"{key}: {value}")

langs: ['de', 'de', 'de', 'de', 'de', 'de', 'de', 'de', 'de', 'de', 'de', 'de']
ner_tags: [0, 0, 0, 0, 5, 6, 0, 0, 5, 5, 6, 0]
tokens: ['2.000', 'Einwohnern', 'an', 'der', 'Danziger', 'Bucht', 'in', 'der', 'polnischen', 'Woiwodschaft', 'Pommern', '.']
```

与我们之前遇到的`Dataset`对象一样，示例的键对应于Arrow表的列名，而值表示每列中的条目。特别是，我们看到`ner_tags`列对应于每个实体到类别ID的映射。这对人类来说有点难以理解，因此让我们创建一个包含熟悉的LOC、PER和ORG标签的新列。为此，首先要注意的是我们的`Dataset`对象有一个`features`属性，它指定了与每列关联的底层数据类型：

```python
for key, value in panx_ch["de"]["train"].features.items():
    print(f"{key}: {value}")

tokens: Sequence(feature=Value(dtype='string', id=None), length=-1, id=None)
ner_tags: Sequence(feature=ClassLabel(num_classes=7, names=['O', 'B-PER', 'I-PER', 'B-ORG', 'I-ORG', 'B-LOC', 'I-LOC'], names_file=None, id=None), length=-1, id=None)
langs: Sequence(feature=Value(dtype='string', id=None), length=-1, id=None)
```

`Sequence`类指定该字段包含一个特征列表，在`ner_tags`的情况下，对应于一个`ClassLabel`特征列表。让我们从训练集中提取这个特征，如下所示：

### 多语言Transformer模型

多语言Transformer模型涉及与单语言模型相似的架构和训练流程，不同之处在于用于预训练的语料库包含多种语言的文档。这种方法的一个显著特点是，尽管模型没有接收到明确的语言区分信息，但其生成的语言表征能够在多种下游任务中很好地泛化到*跨*语言场景。在某些情况下，这种跨语言迁移能力产生的结果可以与单语言模型相媲美，从而避免了为每种语言单独训练模型的需要！

为了衡量命名实体识别任务中跨语言迁移的进展，CoNLL-2002和CoNLL-2003数据集常被用作英语、荷兰语、西班牙语和德语的基准。该基准由新闻文章组成，标注了与PAN-X相同的LOC（地点）、PER（人物）和ORG（组织）类别，但额外包含一个MISC（杂项）标签，用于不属于前三类的实体。多语言Transformer模型通常通过三种不同方式进行评估：

- **en**
  在英语训练数据上微调，然后在每种语言的测试集上评估。
- **each**
  在单语言测试数据上微调和评估，以衡量每种语言的性能。
- **all**
  在所有训练数据上微调，然后在每种语言的测试集上评估。

我们将为我们的命名实体识别任务采用类似的评估策略，但首先我们需要选择一个模型进行评估。最早的多语言Transformer模型之一是mBERT，它使用与BERT相同的架构和预训练目标，但在预训练语料库中加入了来自多种语言的维基百科文章。此后，mBERT已被XLM-RoBERTa（简称XLM-R）所取代，因此本章我们将重点讨论这个模型。

正如我们在第3章所看到的，XLM-R仅使用MLM（掩码语言模型）作为100种语言的预训练目标，但其显著特点在于预训练语料库的规模远超其前身：包含每种语言的维基百科转储数据和2.5TB的网络Common Crawl数据。这个语料库比早期模型使用的数据大了几个数量级，为缅甸语和斯瓦希里语等低资源语言提供了显著的信号增强，这些语言只有少量的维基百科文章。

模型名称中的RoBERTa部分指的是其预训练方法与单语言RoBERTa模型相同。RoBERTa的开发者改进了BERT的几个方面，特别是完全移除了下一句预测任务。³ XLM-R也放弃了XLM中使用的语言嵌入，并使用SentencePiece直接对原始文本进行分词。⁴ 除了多语言特性外，XLM-R与RoBERTa之间的一个显著区别是各自词汇表的大小：250,000个标记 vs 55,000个！

XLM-R是多语言自然语言理解任务的绝佳选择。在下一节中，我们将探讨它如何高效地对多种语言进行分词。

### 深入了解分词

XLM-R没有使用WordPiece分词器，而是使用了一种名为SentencePiece的分词器，该分词器在所有一百种语言的原始文本上进行训练。为了了解SentencePiece与WordPiece的比较，让我们使用🤗 Transformers库以通常方式加载BERT和XLM-R分词器：

```python
from transformers import AutoTokenizer

bert_model_name = "bert-base-cased"
xlmr_model_name = "xlm-roberta-base"
bert_tokenizer = AutoTokenizer.from_pretrained(bert_model_name)
xlmr_tokenizer = AutoTokenizer.from_pretrained(xlmr_model_name)
```

通过对一小段文本进行编码，我们也可以检索每个模型在预训练期间使用的特殊标记：

```python
text = "Jack Sparrow loves New York!"
bert_tokens = bert_tokenizer(text).tokens()
xlmr_tokens = xlmr_tokenizer(text).tokens()
```

| BERT | [CLS] | Jack | Spa | ##rrow | loves | New | York | ! | [SEP] | None |
|---|---|---|---|---|---|---|---|---|---|---|

> 3 Y. Liu et al., "RoBERTa: A Robustly Optimized BERT Pretraining Approach", (2019).
> 4 T. Kudo and J. Richardson, "SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing", (2018).

这里我们看到，BERT用于句子分类任务的[CLS]和[SEP]标记，在XLM-R中被<s>和</s>取代，用于表示序列的开始和结束。这些标记是在分词的最后阶段添加的，我们接下来会看到。

#### 分词器流程

到目前为止，我们将分词视为一个将字符串转换为可以输入模型的整数的单一操作。这并不完全准确，如果我们仔细观察，会发现它实际上是一个完整的处理流程，通常由四个步骤组成，如图4-1所示。

图4-1. 分词流程中的步骤

让我们更仔细地观察每个处理步骤，并以例句“Jack Sparrow loves New York!”来说明它们的效果：

*规范化*
这一步对应于应用于原始字符串以使其“更干净”的一系列操作。常见操作包括去除空白字符和重音字符。Unicode规范化是许多分词器应用的另一个常见规范化操作，用于处理同一个字符通常存在多种书写方式的情况。这可能导致两个版本的“相同”字符串（即具有相同的抽象字符序列）看起来不同；Unicode规范化方案（如NFC、NFD、NFKC和NFKD）将同一个字符的各种书写方式替换为标准形式。规范化的另一个例子是小写化。如果模型预期只接受和使用小写字符，可以使用此技术来减少其所需的词汇表大小。规范化后，我们的示例字符串将变为“jack sparrow loves new york!”。

*预分词*
这一步将文本分割成更小的对象，这些对象为最终训练结束时的标记设定了上限。可以这样理解：预分词器会将你的文本分割成“单词”，而你最终的标记将是这些单词的一部分。对于允许这样做的语言（英语、德语和许多印欧语言），字符串通常可以根据空白字符和标点符号分割成单词。例如，这一步可能会将我们的字符串转换为["jack", "sparrow", "loves", "new", "york", "!"]。然后这些单词更容易被进一步分割成在流水线的下一步中，使用字节对编码（BPE）或Unigram算法将文本分割为子词。然而，将文本分割成“词”并非总是简单且确定的操作，甚至可能不是有意义的操作。例如，在中文、日文或韩文等语言中，将符号组合成类似印欧语系词汇的语义单元，可能是一个非确定性操作，存在多种同样有效的分组方式。在这种情况下，最好不对文本进行预分词，而是使用特定语言的库进行预分词。

#### 分词器模型

一旦输入文本被规范化和预分词，分词器就会对词应用子词分割模型。这是流水线中需要在你的语料库上进行训练的部分（如果你使用预训练分词器，则该部分已经训练完成）。模型的作用是将词分割成子词，以减少词汇表大小，并尽量减少词表外标记的数量。存在多种子词分词算法，包括BPE、Unigram和WordPiece。例如，我们的示例在应用分词器模型后可能看起来像 [jack, spa, rrow, loves, new, york, !]。请注意，此时我们不再拥有字符串列表，而是整数列表（输入ID）；为了保持示例的说明性，我们保留了单词但去掉了引号以表示这种转换。

#### 后处理

这是分词流水线的最后一步，可以对标记列表应用一些额外的转换——例如，在标记索引的输入序列的开头或末尾添加特殊标记。例如，BERT风格的分词器会添加分类和分隔符标记：[CLS, jack, spa, rrow, loves, new, york, !, SEP]。这个序列（请记住，这将是一个整数序列，而不是你在这里看到的标记）随后可以被输入到模型中。

回到我们对XLM-R和BERT的比较，我们现在理解了SentencePiece在后处理步骤中添加<s>和</s>，而不是[CLS]和[SEP]（按照惯例，我们将在图示中继续使用[CLS]和[SEP]）。让我们回到SentencePiece分词器，看看它的特别之处。

#### SentencePiece分词器

SentencePiece分词器基于一种称为Unigram的子词分割类型，并将每个输入文本编码为Unicode字符序列。这最后一个特性对于多语言语料库特别有用，因为它允许SentencePiece对重音、标点符号以及许多语言（如日文）没有空格字符的事实保持无关。SentencePiece的另一个特殊之处是，空格被分配了Unicode符号U+2581，或称为▁字符，也称为下四分之一块字符。这使得SentencePiece能够在没有歧义且不依赖特定语言预分词器的情况下对序列进行反分词。例如，在我们上一节的示例中，我们可以看到WordPiece丢失了“York”和“!”之间没有空格的信息。相比之下，SentencePiece在分词文本中保留了空格，因此我们可以毫无歧义地转换回原始文本：

```
"".join(xlmr_tokens).replace(u"\u2581", " ")
'<s> Jack Sparrow loves New York!</s>'
```

现在我们了解了SentencePiece的工作原理，让我们看看如何将我们的简单示例编码成适合命名实体识别（NER）的形式。首先要做的是加载带有标记分类头的预训练模型。但我们将不直接从🤗 Transformers加载这个头，而是自己构建它！通过更深入地了解🤗 Transformers API，我们只需几个步骤就能做到这一点。

### 用于命名实体识别的Transformers

在第2章中，我们看到对于文本分类，BERT使用特殊的[CLS]标记来表示整个文本序列。然后，这个表示通过一个全连接或密集层，输出所有离散标签值的分布，如图4-2所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_119_0.png)

BERT和其他仅编码器的Transformer在NER上采用类似的方法，不同之处在于每个输入标记的表示被输入到同一个全连接层，以输出该标记的实体。因此，NER通常被定义为一个*标记分类*任务。该过程看起来类似于图4-3中的图表。

![](img/5a3afccbac19a77dd92544d26c81e0e9_120_0.png)

到目前为止一切顺利，但在标记分类任务中，我们应该如何处理子词呢？例如，图4-3中的名字“Christa”被分词为子词“Chr”和“##ista”，那么应该将B-PER标签分配给哪一个（或哪些）呢？

在BERT论文中，⁵作者将此标签分配给第一个子词（在我们的示例中是“Chr”），并忽略后续的子词（“##ista”）。这是我们将在此采用的惯例，我们将用IGN表示被忽略的子词。我们稍后可以在后处理步骤中轻松地将第一个子词的预测标签传播到后续子词。我们也可以选择包含“##ista”子词的表示，通过为其分配B-LOC标签的副本，但这违反了IOB2格式。

幸运的是，我们在BERT中看到的所有架构方面都适用于XLM-R，因为它的架构基于RoBERTa，而RoBERTa与BERT完全相同！接下来，我们将看到🤗 Transformers如何通过微小的修改支持许多其他任务。

5 J. Devlin et al., “BERT: Pre-Training of Deep Bidirectional Transformers for Language Understanding”, (2018).

### Transformers模型类的剖析

🤗 Transformers围绕每个架构和任务的专用类进行组织。与不同任务相关的模型类根据`<Model Name>For<Task>`约定命名，或者在使用`AutoModel`类时使用`AutoModelFor<Task>`。

然而，这种方法有其局限性，为了激励更深入地了解🤗 Transformers API，请考虑以下场景。假设你有一个绝妙的想法，想用Transformer模型解决一个你思考已久的NLP问题。于是你与老板安排了一次会议，并通过精心制作的PowerPoint演示文稿，提出如果你能最终解决这个问题，就能增加部门的收入。老板对你丰富多彩的演示和关于利润的谈话印象深刻，慷慨地同意给你一周时间来构建一个概念验证。对结果感到满意后，你立即开始工作。你启动GPU并打开一个笔记本。你执行`from transformers import BertForTaskXY`（注意`TaskXY`是你想要解决的想象任务），然后脸色一变，可怕的红色充满了你的屏幕：`ImportError: cannot import name 'BertForTaskXY'`。哦不，没有适合你用例的BERT模型！如果你必须自己实现整个模型，你怎么能在一周内完成项目？！你甚至应该从哪里开始？

*不要惊慌！* 🤗 Transformers旨在让你能够轻松地为你的特定用例扩展现有模型。你可以加载预训练模型的权重，并且可以访问特定任务的辅助函数。这让你能够以非常小的开销为特定目标构建自定义模型。在本节中，我们将看到如何实现我们自己的自定义模型。

#### 主体和头部

使🤗 Transformers如此通用的主要概念是将架构分为*主体*和*头部*（正如我们在第1章中看到的）。我们已经看到，当我们从预训练任务切换到下游任务时，我们需要将模型的最后一层替换为适合该任务的层。这最后一层被称为模型头部；它是*特定于任务*的部分。模型的其余部分称为主体；它包括*与任务无关*的标记嵌入和Transformer层。这种结构也反映在🤗 Transformers代码中：模型的主体在诸如`BertModel`或`GPT2Model`之类的类中实现，该类返回最后一层的隐藏状态。特定于任务的模型，如`BertForMaskedLM`或`BertForSequenceClassification`，使用基础模型并在隐藏状态之上添加必要的头部，如图4-4所示。

#### 为标记分类创建自定义模型

让我们通过构建一个用于XLM-R的自定义标记分类头的练习来学习。由于XLM-R使用与RoBERTa相同的模型架构，我们将使用RoBERTa作为基础模型，但会添加针对XLM-R的特定设置。请注意，这是一个教学练习，旨在向你展示如何为自己的任务构建自定义模型。对于标记分类任务，🤗 Transformers库中已经存在一个`XLMRobertaForTokenClassification`类，你可以直接导入使用。如果你愿意，可以跳到下一节直接使用该类。

首先，我们需要一个数据结构来表示我们的XLM-R NER标注器。初步猜测，我们需要一个配置对象来初始化模型，以及一个`forward()`函数来生成输出。让我们开始构建用于标记分类的XLM-R类：

```python
import torch.nn as nn
from transformers import XLMRobertaConfig
from transformers.modeling_outputs import TokenClassifierOutput
from transformers.models.roberta.modeling_roberta import RobertaModel
from transformers.models.roberta.modeling_roberta import RobertaPreTrainedModel

class XLMRobertaForTokenClassification(RobertaPreTrainedModel):
    config_class = XLMRobertaConfig

    def __init__(self, config):
        super().__init__(config)
        self.num_labels = config.num_labels
        # Load model body
        self.roberta = RobertaModel(config, add_pooling_layer=False)
        # Set up token classification head
        self.dropout = nn.Dropout(config.hidden_dropout_prob)
        self.classifier = nn.Linear(config.hidden_size, config.num_labels)
        # Load and initialize weights
        self.init_weights()

    def forward(self, input_ids=None, attention_mask=None, token_type_ids=None,
                labels=None, **kwargs):
        # Use model body to get encoder representations
        outputs = self.roberta(input_ids, attention_mask=attention_mask,
                              token_type_ids=token_type_ids, **kwargs)
        # Apply classifier to encoder representation
        sequence_output = self.dropout(outputs[0])
        logits = self.classifier(sequence_output)
        # Calculate losses
        loss = None
        if labels is not None:
            loss_fct = nn.CrossEntropyLoss()
            loss = loss_fct(logits.view(-1, self.num_labels), labels.view(-1))
        # Return model output object
        return TokenClassifierOutput(loss=loss, logits=logits,
                                     hidden_states=outputs.hidden_states,
                                     attentions=outputs.attentions)
```

`config_class`确保在初始化新模型时使用标准的XLM-R设置。如果你想更改默认参数，可以通过覆盖配置中的默认设置来实现。通过`super()`方法，我们调用了`RobertaPreTrainedModel`类的初始化函数。这个抽象类处理预训练权重的初始化或加载。然后我们加载模型主体`RobertaModel`，并用我们自己的分类头（由一个dropout层和一个标准的前馈层组成）对其进行扩展。请注意，我们设置了`add_pooling_layer=False`，以确保返回所有隐藏状态，而不仅仅是与`[CLS]`标记相关的那个。最后，我们通过调用从`RobertaPreTrainedModel`继承的`init_weights()`方法来初始化所有权重，该方法将加载模型主体的预训练权重，并随机初始化我们的标记分类头的权重。

剩下的唯一工作就是定义模型在前向传播中应该做什么，即实现`forward()`方法。在前向传播过程中，数据首先通过模型主体。有许多输入变量，但目前我们只需要`input_ids`和`attention_mask`。模型主体输出的一部分——隐藏状态，然后通过dropout层和分类层。如果我们在前向传播中还提供了标签，我们可以直接计算损失。如果有注意力掩码，我们需要做更多的工作，以确保只计算未被掩码的标记的损失。最后，我们将所有输出包装在一个`TokenClassifierOutput`对象中，该对象允许我们像前几章中熟悉的命名元组一样访问其中的元素。

通过仅仅实现一个简单类的两个函数，我们就可以构建自己的自定义Transformer模型。而且由于我们继承自`PreTrainedModel`，我们立即获得了所有有用的🤗 Transformers实用工具，例如`from_pretrained()`！让我们看看如何将预训练权重加载到我们的自定义模型中。

#### 加载自定义模型

现在我们准备好加载我们的标记分类模型了。除了模型名称外，我们还需要提供一些额外信息，包括我们将用于标记每个实体的标签，以及每个标签到ID的映射及其反向映射。所有这些信息都可以从我们的`tags`变量中推导出来，`tags`是一个`ClassLabel`对象，它有一个`names`属性，我们可以用它来推导映射关系：

```python
index2tag = {idx: tag for idx, tag in enumerate(tags.names)}
tag2index = {tag: idx for idx, tag in enumerate(tags.names)}
```

我们将这些映射和`tags.num_classes`属性存储在我们在第3章中遇到的`AutoConfig`对象中。将关键字参数传递给`from_pretrained()`方法会覆盖默认值：

```python
from transformers import AutoConfig

xlmr_config = AutoConfig.from_pretrained(xlmr_model_name,
                                        num_labels=tags.num_classes,
                                        id2label=index2tag, label2id=tag2index)
```

`AutoConfig`类包含模型架构的蓝图。当我们使用`AutoModel.from_pretrained(model_ckpt)`加载模型时，与该模型关联的配置文件会自动下载。但是，如果我们想修改诸如类别数量或标签名称之类的内容，那么我们可以先使用我们想要自定义的参数加载配置。

现在，我们可以像往常一样使用`from_pretrained()`函数加载模型权重，并附带额外的`config`参数。请注意，我们在自定义模型类中没有实现加载预训练权重；我们通过继承`RobertaPreTrainedModel`免费获得了这个功能：

```python
import torch

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
xlmr_model = (XLMRobertaForTokenClassification
              .from_pretrained(xlmr_model_name, config=xlmr_config)
              .to(device))
```

为了快速检查我们是否正确初始化了分词器和模型，让我们在一个已知实体的小序列上测试预测：

```python
input_ids = xlmr_tokenizer.encode(text, return_tensors="pt")
pd.DataFrame([xlmr_tokens, input_ids[0].numpy()], index=["Tokens", "Input IDs"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokens | <s> | _Jack | _Spar | row | _love | s | _New | _York | ! | </s> |
| Input IDs | 0 | 21763 | 37456 | 15555 | 5161 | 7 | 2356 | 5753 | 38 | 2 |

如你所见，起始标记`<s>`和结束标记`</s>`分别被赋予了ID 0和2。

最后，我们需要将输入传递给模型，并通过取`argmax`来提取预测结果，以获得每个标记最可能的类别：

```python
outputs = xlmr_model(input_ids.to(device)).logits
predictions = torch.argmax(outputs, dim=-1)
print(f"Number of tokens in sequence: {len(xlmr_tokens)}")
print(f"Shape of outputs: {outputs.shape}")

Number of tokens in sequence: 10
Shape of outputs: torch.Size([1, 10, 7])
```

这里我们看到，logits的形状是`[batch_size, num_tokens, num_tags]`，每个标记在七个可能的NER标签中都有一个logit值。通过遍历序列，我们可以快速查看预训练模型的预测结果：

```python
preds = [tags.names[p] for p in predictions[0].cpu().numpy()]
pd.DataFrame([xlmr_tokens, preds], index=["Tokens", "Tags"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Tokens | <s> | _Jack | _Spar | row | _love | s | _New | _York | ! | </s> |
| Tags | 0 | I-LOC | B-LOC | B-LOC | 0 | I-LOC | 0 | 0 | I-LOC | B-LOC |

毫不奇怪，我们随机初始化的标记分类层效果不尽如人意；让我们在一些标注数据上进行微调以使其更好！在这样做之前，让我们将前面的步骤包装成一个辅助函数以备后用：

```python
def tag_text(text, tags, model, tokenizer):
    # Get tokens with special characters
    tokens = tokenizer(text).tokens()
    # Encode the sequence into IDs
    input_ids = xlmr_tokenizer(text, return_tensors="pt").input_ids.to(device)
    # Get predictions as distribution over 7 possible classes
    outputs = model(input_ids)[0]
    # Take argmax to get most likely class per token
    predictions = torch.argmax(outputs, dim=2)
    # Convert to DataFrame
    preds = [tags.names[p] for p in predictions[0].cpu().numpy()]
    return pd.DataFrame([tokens, preds], index=["Tokens", "Tags"])
```

在我们能够训练模型之前，我们还需要对输入进行分词并准备标签。我们接下来将进行这一步。

#### 为命名实体识别进行文本分词

既然我们已经确定分词器和模型能够编码单个样本，下一步就是对整个数据集进行分词，以便将其传递给 XLM-R 模型进行微调。正如我们在第 2 章中看到的，🤗 Datasets 提供了一种使用 `map()` 操作快速对 Dataset 对象进行分词的方法。为此，回想一下我们首先需要定义一个具有最小签名的函数：

```
function(examples: Dict[str, List]) -> Dict[str, List]
```

其中 `examples` 相当于 Dataset 的一个切片，例如 `panx_de['train'][:10]`。由于 XLM-R 分词器返回模型输入的输入 ID，我们只需要用注意力掩码和标签 ID 来增强这些信息，标签 ID 编码了哪个 token 与每个 NER 标签相关联的信息。

遵循 🤗 Transformers 文档中的方法，让我们看看如何通过首先将单词和标签收集为普通列表来处理我们的单个德语示例：

```
words, labels = de_example["tokens"], de_example["ner_tags"]
```

接下来，我们对每个单词进行分词，并使用 `is_split_into_words` 参数告诉分词器我们的输入序列已经被分割成单词：

```
tokenized_input = xlmr_tokenizer(de_example["tokens"], is_split_into_words=True)
tokens = xlmr_tokenizer.convert_ids_to_tokens(tokenized_input["input_ids"])
pd.DataFrame([tokens], index=["Tokens"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | ... | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tokens | <s> | _2.000 | _Einwohner | n | _an | _der | _Dan | ... | schaft | _Po | mmer | n | _ | . | </s> |

在这个例子中，我们可以看到分词器将 “Einwohnern” 分成了两个子词，“_Einwohner” 和 “n”。由于我们遵循只有 “_Einwohner” 应该与 B-LOC 标签相关联的惯例，我们需要一种方法来屏蔽第一个子词之后的子词表示。幸运的是，`tokenized_input` 是一个包含 `word_ids()` 函数的类，可以帮助我们实现这一点：

```
word_ids = tokenized_input.word_ids()
pd.DataFrame([tokens, word_ids], index=["Tokens", "Word IDs"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | ... | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tokens | <s> | _2.000 | _Einwohner | n | _an | _der | _Dan | ... | schaft | _Po | mmer | n | _ | . | </s> |
| Word IDs | None | 0 | 1 | 1 | 2 | 3 | 4 | ... | 9 | 10 | 10 | 10 | 11 | 11 | None |

在这里我们可以看到，`word_ids` 将每个子词映射到单词序列中的相应索引，因此第一个子词 “__2.000” 被分配了索引 0，而 “__Einwohner” 和 “n” 被分配了索引 1（因为 “Einwohnern” 是 `words` 中的第二个单词）。我们还可以看到，像 `<s>` 和 `</s>` 这样的特殊 token 被映射到 `None`。让我们为这些特殊 token 和我们希望在训练期间屏蔽的子词设置 -100 作为标签：

```
previous_word_idx = None
label_ids = []

for word_idx in word_ids:
    if word_idx is None or word_idx == previous_word_idx:
        label_ids.append(-100)
    elif word_idx != previous_word_idx:
        label_ids.append(labels[word_idx])
    previous_word_idx = word_idx

labels = [index2tag[l] if l != -100 else "IGN" for l in label_ids]
index = ["Tokens", "Word IDs", "Label IDs", "Labels"]

pd.DataFrame([tokens, word_ids, label_ids, labels], index=index)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | ... | 19 | 20 | 21 | 22 | 23 | 24 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tokens | <s> | __2.000 | __Einwohner | n | __an | __der | ... | __Po | mmer | n | _ | . | </s> |
| Word IDs | None | 0 | 1 | 1 | 2 | 3 | ... | 10 | 10 | 10 | 11 | 11 | None |
| Label IDs | -100 | 0 | 0 | -100 | 0 | 0 | ... | 6 | -100 | -100 | 0 | -100 | -100 |
| Labels | IGN | 0 | 0 | IGN | 0 | 0 | ... | I-LOC | IGN | IGN | 0 | IGN | IGN |

![](img/5a3afccbac19a77dd92544d26c81e0e9_127_0.png)

为什么我们选择 -100 作为屏蔽子词表示的 ID？原因是在 PyTorch 中，交叉熵损失类 `torch.nn.CrossEntropyLoss` 有一个名为 `ignore_index` 的属性，其值为 -100。这个索引在训练期间会被忽略，因此我们可以用它来忽略与连续子词相关的 token。

就是这样！我们可以清楚地看到标签 ID 是如何与 token 对齐的，所以让我们通过定义一个包含所有逻辑的函数来将其扩展到整个数据集：

```
def tokenize_and_align_labels(examples):
    tokenized_inputs = xlmr_tokenizer(examples["tokens"], truncation=True,
                                       is_split_into_words=True)
    labels = []
    for idx, label in enumerate(examples["ner_tags"]):
        word_ids = tokenized_inputs.word_ids(batch_index=idx)
        previous_word_idx = None
        label_ids = []
        for word_idx in word_ids:
            if word_idx is None or word_idx == previous_word_idx:
                label_ids.append(-100)
            else:
                label_ids.append(label[word_idx])
            previous_word_idx = word_idx
        labels.append(label_ids)
    tokenized_inputs["labels"] = labels
    return tokenized_inputs
```

我们现在拥有了编码每个分割所需的所有要素，所以让我们编写一个可以迭代的函数：

```
def encode_panx_dataset(corpus):
    return corpus.map(tokenize_and_align_labels, batched=True,
                      remove_columns=['langs', 'ner_tags', 'tokens'])
```

通过将此函数应用于 DatasetDict 对象，我们为每个分割获得一个编码后的 Dataset 对象。让我们用它来编码我们的德语语料库：

```
panx_de_encoded = encode_panx_dataset(panx_ch["de"])
```

现在我们有了模型和数据集，我们需要定义一个性能指标。

### 性能度量

评估 NER 模型类似于评估文本分类模型，通常报告精确率、召回率和 F1 分数的结果。唯一的微妙之处在于，*所有*实体的单词都需要被正确预测，预测才能被计为正确。幸运的是，有一个名为 *seqeval* 的巧妙库，专为这类任务设计。例如，给定一些占位符 NER 标签和模型预测，我们可以通过 seqeval 的 `classification_report()` 函数计算指标：

```
from seqeval.metrics import classification_report

y_true = [["O", "O", "O", "B-MISC", "I-MISC", "I-MISC", "O"],
          ["B-PER", "I-PER", "O"]]
y_pred = [["O", "O", "B-MISC", "I-MISC", "I-MISC", "I-MISC", "O"],
          ["B-PER", "I-PER", "O"]]
print(classification_report(y_true, y_pred))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| MISC | 0.00 | 0.00 | 0.00 | 1 |
| PER | 1.00 | 1.00 | 1.00 | 1 |
| micro avg | 0.50 | 0.50 | 0.50 | 2 |
| macro avg | 0.50 | 0.50 | 0.50 | 2 |
| weighted avg | 0.50 | 0.50 | 0.50 | 2 |

正如我们所见，*seqeval* 期望预测和标签是列表的列表，每个列表对应于验证集或测试集中的单个示例。为了在训练期间集成这些指标，我们需要一个函数，该函数可以获取模型的输出并将其转换为 *seqeval* 期望的列表。以下方法通过确保我们忽略与后续子词相关的标签 ID 来实现这一点：

```
import numpy as np

def align_predictions(predictions, label_ids):
    preds = np.argmax(predictions, axis=2)
    batch_size, seq_len = preds.shape
    labels_list, preds_list = [], []

    for batch_idx in range(batch_size):
        example_labels, example_preds = [], []
        for seq_idx in range(seq_len):
            # Ignore label IDs = -100
            if label_ids[batch_idx, seq_idx] != -100:
                example_labels.append(index2tag[label_ids[batch_idx][seq_idx]])
                example_preds.append(index2tag[preds[batch_idx][seq_idx]])

        labels_list.append(example_labels)
        preds_list.append(example_preds)

    return preds_list, labels_list
```

有了性能指标，我们可以继续实际训练模型。

### 微调 XLM-RoBERTa

我们现在拥有了微调模型的所有要素！我们的第一个策略是在 PAN-X 的德语子集上微调我们的基础模型，然后评估其在法语、意大利语和英语上的零样本跨语言性能。像往常一样，我们将使用 🤗 Transformers Trainer 来处理训练循环，因此首先我们需要使用 TrainingArguments 类定义训练属性：

```
from transformers import TrainingArguments

num_epochs = 3
batch_size = 24
logging_steps = len(panx_de_encoded["train"]) // batch_size
model_name = f"{xlmr_model_name}-finetuned-panx-de"
training_args = TrainingArguments(
    output_dir=model_name, log_level="error", num_train_epochs=num_epochs,
    per_device_train_batch_size=batch_size,
    per_device_eval_batch_size=batch_size, evaluation_strategy="epoch",
    save_steps=1e6, weight_decay=0.01, disable_tqdm=False,
    logging_steps=logging_steps, push_to_hub=True)
```

这里我们在每个 epoch 结束时评估模型在验证集上的预测，调整权重衰减，并将 `save_steps` 设置为一个较大的数字以禁用检查点保存，从而加快训练速度。

这也是确保我们已登录到 Hugging Face Hub 的好时机（如果你在终端中工作，可以执行命令 `huggingface-cli login`）：

```python
from huggingface_hub import notebook_login

notebook_login()
```

我们还需要告诉 Trainer 如何在验证集上计算指标，因此这里可以使用我们之前定义的 `align_predictions()` 函数，以 `seqeval` 计算 F1 分数所需的格式提取预测和标签：

```python
from seqeval.metrics import f1_score

def compute_metrics(eval_pred):
    y_pred, y_true = align_predictions(eval_pred.predictions,
                                      eval_pred.label_ids)
    return {"f1": f1_score(y_true, y_pred)}
```

最后一步是定义一个*数据整理器*，以便我们可以将每个输入序列填充到批次中的最大序列长度。🤗 Transformers 提供了一个专门用于标记分类的数据整理器，它会将标签与输入一起填充：

```python
from transformers import DataCollatorForTokenClassification

data_collator = DataCollatorForTokenClassification(xlmr_tokenizer)
```

填充标签是必要的，因为与文本分类任务不同，标签也是序列。这里一个重要的细节是，标签序列是用值 -100 填充的，正如我们所见，PyTorch 的损失函数会忽略这个值。

我们将在本章中训练多个模型，因此我们将通过创建一个 `model_init()` 方法来避免为每个 Trainer 初始化一个新模型。此方法加载一个未训练的模型，并在 `train()` 调用开始时被调用：

```python
def model_init():
    return (XLMRobertaForTokenClassification
            .from_pretrained(xlmr_model_name, config=xlmr_config)
            .to(device))
```

我们现在可以将所有这些信息连同编码后的数据集一起传递给 Trainer：

```python
from transformers import Trainer

trainer = Trainer(model_init=model_init, args=training_args,
                  data_collator=data_collator, compute_metrics=compute_metrics,
                  train_dataset=panx_de_encoded["train"],
                  eval_dataset=panx_de_encoded["validation"],
                  tokenizer=xlmr_tokenizer)
```

然后按如下方式运行训练循环，并将最终模型推送到 Hub：

```python
trainer.train()
trainer.push_to_hub(commit_message="Training completed!")
```

| Epoch | Training Loss | Validation Loss | F1 |
|---|---|---|---|
| 1 | 0.2652 | 0.160244 | 0.822974 |
| 2 | 0.1314 | 0.137195 | 0.852747 |
| 3 | 0.0806 | 0.138774 | 0.864591 |

这些 F1 分数对于一个 NER 模型来说相当不错。为了确认我们的模型按预期工作，让我们在我们的简单示例的德语翻译上进行测试：

```python
text_de = "Jeff Dean ist ein Informatiker bei Google in Kalifornien"
tag_text(text_de, tags, trainer.model, xlmr_tokenizer)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | ... | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tokens | <s> | _Jeff | _De | an | _ist | _ein | ... | _bei | _Google | _in | _Kaliforni | en | </s> |
| Tags | 0 | B-PER | I-PER | I-PER | 0 | 0 | ... | 0 | B-ORG | 0 | B-LOC | I-LOC | 0 |

它工作了！但我们绝不应该仅凭一个例子就对性能过于自信。相反，我们应该对模型的错误进行适当而彻底的调查。在下一节中，我们将探讨如何为 NER 任务执行此操作。

### 错误分析

在我们深入探讨 XLM-R 的多语言方面之前，让我们花一点时间来研究我们模型的错误。正如我们在第 2 章中看到的，对模型进行彻底的错误分析是训练和调试 Transformer（以及一般的机器学习模型）时最重要的方面之一。有几种失败模式可能看起来模型表现良好，但实际上存在一些严重的缺陷。训练可能失败的例子包括：

- 我们可能意外地掩盖了太多令牌，同时也掩盖了我们的一些标签，从而得到一个看起来非常有希望的损失下降。
- compute_metrics() 函数可能存在一个错误，高估了真实性能。
- 我们可能在 NER 中将零类或 0 实体作为一个正常类别包含进来，这将严重扭曲准确率和 $F_1$ 分数，因为它是占绝对多数的类别。

当模型表现比预期差得多时，查看错误可以提供有用的见解，并揭示仅通过查看代码很难发现的错误。即使模型表现良好且代码中没有错误，错误分析仍然是理解模型优势和劣势的有用工具。这些方面在我们将模型部署到生产环境中时始终需要牢记。

对于我们的分析，我们将再次使用我们可用的最强大的工具之一，即查看具有最高损失的验证示例。我们可以重用我们在第 2 章中构建的用于分析序列分类模型的大部分函数，但我们现在将计算样本序列中每个令牌的损失。

让我们定义一个可以应用于验证集的方法：

```python
from torch.nn.functional import cross_entropy

def forward_pass_with_label(batch):
    # Convert dict of lists to list of dicts suitable for data collator
    features = [dict(zip(batch, t)) for t in zip(*batch.values())]
    # Pad inputs and labels and put all tensors on device
    batch = data_collator(features)
    input_ids = batch["input_ids"].to(device)
    attention_mask = batch["attention_mask"].to(device)
    labels = batch["labels"].to(device)
    with torch.no_grad():
        # Pass data through model
        output = trainer.model(input_ids, attention_mask)
        # logit.size: [batch_size, sequence_length, classes]
        # Predict class with largest logit value on classes axis
        predicted_label = torch.argmax(output.logits, axis=-1).cpu().numpy()
    # Calculate loss per token after flattening batch dimension with view
    loss = cross_entropy(output.logits.view(-1, 7),
                         labels.view(-1), reduction="none")
    # Unflatten batch dimension and convert to numpy array
    loss = loss.view(len(input_ids), -1).cpu().numpy()

    return {"loss":loss, "predicted_label": predicted_label}
```

我们现在可以使用 map() 将此函数应用于整个验证集，并将所有数据加载到 DataFrame 中以进行进一步分析：

```python
valid_set = panx_de_encoded["validation"]
valid_set = valid_set.map(forward_pass_with_label, batched=True, batch_size=32)
df = valid_set.to_pandas()
```

令牌和标签仍然用它们的 ID 编码，因此让我们将令牌和标签映射回字符串，以便更容易阅读结果。对于标签为 -100 的填充令牌，我们分配一个特殊标签 IGN，以便我们稍后可以过滤它们。我们还通过将损失和 predicted_label 字段截断到输入的长度来去除其中的所有填充：

```python
index2tag[-100] = "IGN"
df["input_tokens"] = df["input_ids"].apply(
    lambda x: xlmr_tokenizer.convert_ids_to_tokens(x))
df["predicted_label"] = df["predicted_label"].apply(
    lambda x: [index2tag[i] for i in x])
df["labels"] = df["labels"].apply(
    lambda x: [index2tag[i] for i in x])
df['loss'] = df.apply(
    lambda x: x['loss'][:len(x['input_ids'])], axis=1)
df['predicted_label'] = df.apply(
    lambda x: x['predicted_label'][:len(x['input_ids'])], axis=1)
df.head(1)
```

| | attention_mask | input_ids | labels | loss | predicted_label | input_tokens |
|---|---|---|---|---|---|---|
| 0 | [1, 1, 1, 1, 1, 1, 1] | [0, 10699, 11, 15, 16104, 1388, 2] | [IGN, B-ORG, IGN, I-ORG, I-ORG, I-ORG, IGN] | [0.0, 0.014679872, 0.0, 0.009469474, 0.010393422, 0.01293836, 0.0] | [I-ORG, B-ORG, I-ORG, I-ORG, I-ORG, I-ORG, I-ORG] | [<s>, _Ham, a, _, (_Unternehmen, _), </s>] |

每一列都包含每个样本的令牌列表、标签列表、预测标签列表等。让我们通过解包这些列表来单独查看令牌。pandas.Series.explode() 函数允许我们通过为原始行列表中的每个元素创建一行来做到这一点。由于一行中的所有列表长度相同，我们可以对所有列并行执行此操作。我们还删除了我们命名为 IGN 的填充令牌，因为它们的损失无论如何都是零。最后，我们将仍然是 numpy.Array 对象的损失转换为标准浮点数：

```python
df_tokens = df.apply(pd.Series.explode)
df_tokens = df_tokens.query("labels != 'IGN'")
df_tokens["loss"] = df_tokens["loss"].astype(float).round(2)
df_tokens.head(7)
```

| attention_mask | input_ids | labels | loss | predicted_label | input_tokens |
|---|---|---|---|---|---|
| 1 | 10699 | B-ORG | 0.01 | B-ORG | _Ham |
| 1 | 15 | I-ORG | 0.01 | I-ORG | _(_ |
| 1 | 16104 | I-ORG | 0.01 | I-ORG | _Unternehmen |
| 1 | 1388 | I-ORG | 0.01 | I-ORG | _) |
| 1 | 56530 | 0 | 0.00 | 0 | _WE |
| 1 | 83982 | B-ORG | 0.34 | B-ORG | _Luz |
| 1 | 10 | I-ORG | 0.45 | I-ORG | _a |

数据整理成这种形状后，我们现在可以按输入令牌对其进行分组，并使用计数、平均值和总和来聚合每个令牌的损失。最后，我们按损失总和对聚合数据进行排序，看看哪些令牌在验证集中累积了最多的损失：

```python
(
    df_tokens.groupby("input_tokens")[["loss"]]
    .agg(["count", "mean", "sum"])
    .droplevel(level=0, axis=1)  # Get rid of multi-level columns
)
```

#### 分析模型错误

我们可以观察到这个列表中的几个模式：

- 空白符的总损失最高，这并不奇怪，因为它也是列表中最常见的标记。然而，它的平均损失远低于列表中的其他标记。这意味着模型在分类它时并不困难。
- 像“in”、“von”、“der”和“und”这样的词出现频率相对较高。它们经常与命名实体一起出现，有时是命名实体的一部分，这解释了为什么模型可能会混淆它们。
- 括号、斜杠和单词开头的首字母大写虽然较少见，但平均损失相对较高。我们将进一步研究它们。

我们还可以按标签ID分组，查看每个类别的损失：

```python
(
    df_tokens.groupby("labels")["loss"]
    .agg(["count", "mean", "sum"])
    .droplevel(level=0, axis=1)
    .sort_values(by="mean", ascending=False)
    .reset_index()
    .round(2)
    .T
)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| labels | B-ORG | I-LOC | I-ORG | B-LOC | B-PER | I-PER | 0 |
| count | 2683 | 1462 | 3820 | 3172 | 2893 | 4139 | 43648 |
| mean | 0.66 | 0.64 | 0.48 | 0.35 | 0.26 | 0.18 | 0.03 |
| sum | 1769.47 | 930.94 | 1850.39 | 1111.03 | 760.56 | 750.91 | 1354.46 |

我们看到B-ORG的平均损失最高，这意味着确定一个组织的开头对我们的模型来说是一个挑战。

我们可以进一步通过绘制标记分类的混淆矩阵来分解这一点，从中我们看到组织的开头经常与后续的I-ORG标记混淆：

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix

def plot_confusion_matrix(y_preds, y_true, labels):
    cm = confusion_matrix(y_true, y_preds, normalize="true")
    fig, ax = plt.subplots(figsize=(6, 6))
    disp = ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=labels)
    disp.plot(cmap="Blues", values_format=".2f", ax=ax, colorbar=False)
    plt.title("Normalized confusion matrix")
    plt.show()

plot_confusion_matrix(df_tokens["labels"], df_tokens["predicted_label"],
                      tags.names)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_135_0.png)

从图中我们可以看到，我们的模型最容易混淆B-ORG和I-ORG实体。除此之外，它在分类其余实体方面表现相当不错，这从混淆矩阵接近对角线的性质可以清楚地看出。

现在我们已经检查了标记级别的错误，让我们继续查看具有高损失的序列。对于这个计算，我们将重新审视我们的“未展开”数据框，并通过对每个标记的损失求和来计算总损失。为此，让我们首先编写一个函数来帮助我们显示带有标签和损失的标记序列：

```python
def get_samples(df):
    for _, row in df.iterrows():
        labels, preds, tokens, losses = [], [], [], []
        for i, mask in enumerate(row["attention_mask"]):
            if i not in {0, len(row["attention_mask"])}:
                labels.append(row["labels"][i])
                preds.append(row["predicted_label"][i])
                tokens.append(row["input_tokens"][i])
                losses.append(f"{row['loss'][i]:.2f}")
        df_tmp = pd.DataFrame({"tokens": tokens, "labels": labels,
                               "preds": preds, "losses": losses}).T
        yield df_tmp

df["total_loss"] = df["loss"].apply(sum)
df_tmp = df.sort_values(by="total_loss", ascending=False).head(3)

for sample in get_samples(df_tmp):
    display(sample)
```

| | 0 | 1 | 2 | 3 | 4 | ... | 13 | 14 | 15 | 16 | 17 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tokens | _ | 8 | . | _Juli | _ | ... | n | ischen | _Gar | de | </s> |
| labels | B-ORG | IGN | IGN | I-ORG | I-ORG | ... | IGN | IGN | I-ORG | IGN | IGN |
| preds | 0 | 0 | 0 | 0 | 0 | ... | I-ORG | I-ORG | I-ORG | I-ORG | 0 |
| losses | 7.89 | 0.00 | 0.00 | 6.88 | 8.05 | ... | 0.00 | 0.00 | 0.01 | 0.00 | 0.00 |

| | 0 | 1 | 2 | 3 | 4 | ... | 14 | 15 | 16 | 17 | 18 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tokens | _ | _ | _T | K | _ | ... | k | _ | _ | ala | </s> |
| labels | 0 | 0 | 0 | IGN | 0 | ... | IGN | I-LOC | I-LOC | IGN | IGN |
| preds | 0 | 0 | B-ORG | 0 | 0 | ... | 0 | 0 | 0 | 0 | 0 |
| losses | 0.00 | 0.00 | 3.59 | 0.00 | 0.00 | ... | 0.00 | 7.66 | 7.78 | 0.00 | 0.00 |

| | 0 | 1 | 2 | 3 | 4 | ... | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| tokens | _United | _Nations | _Multi | dimensional | _Integra | ... | _the | _Central | _African | _Republic | </s> |
| labels | B-PER | I-PER | I-PER | IGN | I-PER | ... | I-PER | I-PER | I-PER | I-PER | IGN |
| preds | B-ORG | I-ORG | I-ORG | I-ORG | I-ORG | ... | I-ORG | I-ORG | I-ORG | I-ORG | I-ORG |
| losses | 6.46 | 5.59 | 5.51 | 0.00 | 5.11 | ... | 4.77 | 5.32 | 5.10 | 4.87 | 0.00 |

很明显，这些样本的标签有问题；例如，联合国和中非共和国都被标记为一个人！与此同时，第一个例子中的“8. Juli”被标记为一个组织。事实证明，PAN-X数据集的注释是通过自动化过程生成的。这样的注释通常被称为“银标准”（与人类生成的“金标准”相对），毫不奇怪，存在自动化方法未能产生合理标签的情况。事实上，这种失败模式并非自动方法独有；即使人类仔细标注数据，当标注者的注意力减弱或他们只是误解句子时，也可能发生错误。

我们之前注意到的另一件事是括号和斜杠的损失相对较高。让我们看几个包含左括号的序列示例：

```python
df_tmp = df.loc[df["input_tokens"].apply(lambda x: u"\u2581(" in x)].head(2)
for sample in get_samples(df_tmp):
    display(sample)
```

| | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| tokens | _Ham | a | _(_ | _Unternehmen | _) | </s> |
| labels | B-ORG | IGN | I-ORG | I-ORG | I-ORG | IGN |
| preds | B-ORG | I-ORG | I-ORG | I-ORG | I-ORG | I-ORG |
| losses | 0.01 | 0.00 | 0.01 | 0.01 | 0.01 | 0.00 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| tokens | _Kesk | ül | a | _(_ | _Mart | na | _) | </s> |
| labels | B-LOC | IGN | IGN | I-LOC | I-LOC | IGN | I-LOC | IGN |
| preds | B-LOC | I-LOC | I-LOC | I-LOC | I-LOC | I-LOC | I-LOC | I-LOC |
| losses | 0.02 | 0.00 | 0.00 | 0.01 | 0.01 | 0.00 | 0.01 | 0.00 |

通常我们不会将括号及其内容作为命名实体的一部分，但这似乎是自动提取注释文档的方式。在其他例子中，括号包含地理说明。虽然这确实也是一个位置，但我们可能希望在注释中将其与原始位置断开连接。这个数据集由不同语言的维基百科文章组成，文章标题通常包含括号中的某种解释。例如，在第一个例子中，括号中的文本表明Hama是一家“Unternehmen”，即英文中的公司。当我们部署模型时，这些是重要的细节，因为它们可能对模型所属的整个管道的下游性能产生影响。

通过相对简单的分析，我们已经识别出模型和数据集的一些弱点。在实际用例中，我们会迭代这一步，清理数据……数据集、重新训练模型并分析新的错误，直到我们对性能感到满意为止。

这里我们分析了单一语言上的错误，但我们也对跨语言的性能感兴趣。在下一节中，我们将进行一些实验，看看XLM-R中的跨语言迁移效果如何。

### 跨语言迁移

既然我们已经在德语上微调了XLM-R，我们可以通过`Trainer`的`predict()`方法来评估其迁移到其他语言的能力。由于我们计划评估多种语言，让我们创建一个简单的函数来完成这项工作：

```python
def get_f1_score(trainer, dataset):
    return trainer.predict(dataset).metrics["test_f1"]
```

我们可以使用这个函数来检查测试集上的性能，并在一个字典中跟踪我们的分数：

```python
f1_scores = defaultdict(dict)
f1_scores["de"]["de"] = get_f1_score(trainer, panx_de_encoded["test"])
print(f"F1-score of [de] model on [de] dataset: {f1_scores['de']['de']:.3f}")

F1-score of [de] model on [de] dataset: 0.868
```

对于NER任务来说，这些结果相当不错。我们的指标在85%左右，我们可以看到模型似乎在ORG实体上表现最差，可能是因为这些实体在训练数据中最不常见，而且许多组织名称在XLM-R的词汇表中很少见。其他语言呢？作为热身，让我们看看在德语上微调的模型在法语上的表现：

```python
text_fr = "Jeff Dean est informaticien chez Google en Californie"
tag_text(text_fr, tags, trainer.model, xlmr_tokenizer)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tokens | <s> | _Jeff | _De | an | _est | _informati | c | _chez | _Google | _en | _Cali | for | nie | </s> |
| Tags | 0 | B-PER | I-PER | I-PER | 0 | 0 | 0 | 0 | B-ORG | 0 | B-LOC | I-LOC | I-LOC | 0 |

还不错！虽然名称和组织在两种语言中是相同的，但模型确实正确地标注了“Kalifornien”的法语翻译。接下来，让我们通过编写一个简单的函数来量化我们的德语模型在整个法语测试集上的表现，该函数对数据集进行编码并生成分类报告：

```python
def evaluate_lang_performance(lang, trainer):
    panx_ds = encode_panx_dataset(panx_ch[lang])
    return get_f1_score(trainer, panx_ds["test"])
```

```python
f1_scores["de"]["fr"] = evaluate_lang_performance("fr", trainer)
print(f"F1-score of [de] model on [fr] dataset: {f1_scores['de']['fr']:.3f}")

F1-score of [de] model on [fr] dataset: 0.714
```

尽管我们看到微平均指标下降了大约15个百分点，但请记住，我们的模型没有见过一个标注的法语样本！一般来说，性能下降的幅度与语言之间的“距离”有关。虽然德语和法语被归类为印欧语系，但它们技术上属于不同的语族：分别是日耳曼语族和罗曼语族。

接下来，让我们评估在意大利语上的性能。由于意大利语也是一种罗曼语，我们期望得到与法语相似的结果：

```python
f1_scores["de"]["it"] = evaluate_lang_performance("it", trainer)
print(f"F1-score of [de] model on [it] dataset: {f1_scores['de']['it']:.3f}")

F1-score of [de] model on [it] dataset: 0.692
```

确实，我们的预期得到了$F_1$分数的证实。最后，让我们检查在英语上的性能，英语属于日耳曼语族：

```python
f1_scores["de"]["en"] = evaluate_lang_performance("en", trainer)
print(f"F1-score of [de] model on [en] dataset: {f1_scores['de']['en']:.3f}")

F1-score of [de] model on [en] dataset: 0.589
```

令人惊讶的是，我们的模型在英语上表现*最差*，尽管我们可能直觉上认为德语比法语更接近英语。在德语上微调并执行零样本迁移到法语和英语之后，接下来让我们探讨何时直接在目标语言上微调是有意义的。

#### 零样本迁移何时有意义？

到目前为止，我们已经看到在德语语料库上微调XLM-R可以得到大约85%的$F_1$分数，并且在*没有任何额外训练*的情况下，模型能够在我们语料库中的其他语言上取得适度的性能。问题是，这些结果有多好，它们与在单语语料库上微调的XLM-R模型相比如何？

在本节中，我们将通过在不断增大的训练集上微调XLM-R来探索法语语料库的这个问题。通过这种方式跟踪性能，我们可以确定零样本跨语言迁移在何时具有优势，这在实践中可以用于指导是否收集更多标注数据的决策。

为简单起见，我们将保持与在德语语料库上微调运行相同的超参数，但我们会调整`TrainingArguments`的`logging_steps`参数以适应不断变化的训练集大小。我们可以将所有这些包装在一个简单的函数中，该函数接受一个对应于单语语料库的`DatasetDict`对象，通过`num_samples`对其进行下采样，并在该样本上微调XLM-R，返回最佳epoch的指标：

```python
def train_on_subset(dataset, num_samples):
    train_ds = dataset["train"].shuffle(seed=42).select(range(num_samples))
    valid_ds = dataset["validation"]
    test_ds = dataset["test"]
    training_args.logging_steps = len(train_ds) // batch_size

    trainer = Trainer(model_init=model_init, args=training_args,
        data_collator=data_collator, compute_metrics=compute_metrics,
        train_dataset=train_ds, eval_dataset=valid_ds, tokenizer=xlmr_tokenizer)
    trainer.train()
    if training_args.push_to_hub:
        trainer.push_to_hub(commit_message="Training completed!")

    f1_score = get_f1_score(trainer, test_ds)
    return pd.DataFrame.from_dict(
        {"num_samples": [len(train_ds)], "f1_score": [f1_score]})
```

就像我们在德语语料库上微调时所做的那样，我们还需要将法语语料库编码为输入ID、注意力掩码和标签ID：

```python
panx_fr_encoded = encode_panx_dataset(panx_ch["fr"])
```

接下来，让我们通过在一个包含250个样本的小训练集上运行它来检查我们的函数是否有效：

```python
training_args.push_to_hub = False
metrics_df = train_on_subset(panx_fr_encoded, 250)
metrics_df
```

| num_samples | f1_score |
|---|---|
| 250 | 0.137329 |

我们可以看到，仅使用250个样本，在法语上微调的性能远低于从德语的零样本迁移。现在让我们将训练集大小增加到500、1,000、2,000和4,000个样本，以了解性能如何提升：

```python
for num_samples in [500, 1000, 2000, 4000]:
    metrics_df = metrics_df.append(
        train_on_subset(panx_fr_encoded, num_samples), ignore_index=True)
```

我们可以通过绘制测试集上的F1分数随训练集大小增加而变化的曲线，来比较在法语样本上微调与从德语的零样本跨语言迁移的效果：

```python
fig, ax = plt.subplots()
ax.axhline(f1_scores["de"]["fr"], ls="--", color="r")
metrics_df.set_index("num_samples").plot(ax=ax)
```

```python
plt.legend(["Zero-shot from de", "Fine-tuned on fr"], loc="lower right")
plt.ylim((0, 1))
plt.xlabel("Number of Training Samples")
plt.ylabel("F1 Score")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_141_0.png)

从图中我们可以看到，零样本迁移在大约750个训练样本之前仍然具有竞争力，之后在法语上微调达到了与我们在德语上微调时相似的性能水平。尽管如此，这个结果不容小觑！根据我们的经验，让领域专家标注数百个文档可能成本很高，尤其是对于NER，标注过程是细粒度且耗时的。

最后，我们可以尝试一种技术来评估多语言学习：同时在多种语言上微调！让我们看看如何做到这一点。

#### 同时在多种语言上微调

到目前为止，我们已经看到从德语到法语或意大利语的零样本跨语言迁移会导致性能下降约15个百分点。缓解这种情况的一种方法是同时在多种语言上微调。为了看看我们能获得什么样的收益，让我们首先使用🤗 Datasets中的`concatenate_datasets()`函数将德语和法语语料库连接在一起：

```python
from datasets import concatenate_datasets

def concatenate_splits(corpora):
    multi_corpus = DatasetDict()
    for split in corpora[0].keys():
        multi_corpus[split] = concatenate_datasets(
```

### 与模型组件交互

在本章中，我们已经将相当多的微调模型推送到了 Hub。虽然我们可以使用 `pipeline()` 函数在本地机器上与它们交互，但 Hub 提供的 *组件* 非常适合这类工作流程。图 4-5 展示了我们的 `transformersbook/xlm-roberta-base-finetuned-panx-all` 检查点的一个示例，如你所见，它在识别德语文本中的所有实体方面表现出色。

![](img/5a3afccbac19a77dd92544d26c81e0e9_144_0.png)

图 4-5. Hugging Face Hub 上的组件示例

## 结论

在本章中，我们了解了如何使用一个在 100 种语言上预训练的单一 Transformer 模型 XLM-R 来处理多语言语料库上的 NLP 任务。尽管我们能够证明，当只有少量标注样本可用于微调时，从德语到法语的跨语言迁移具有竞争力，但如果目标语言与基础模型微调所用的语言差异显著，或者该语言不属于预训练时使用的 100 种语言之一，这种良好的性能通常不会出现。最近提出的 MAD-X 等方案正是为这些低资源场景设计的，并且由于 MAD-X 构建于 🤗 Transformers 之上，你可以轻松地调整本章的代码来使用它！⁶

到目前为止，我们已经探讨了两个任务：序列分类和标记分类。这两者都属于自然语言理解领域，其中文本被综合处理以生成预测。在下一章中，我们将首次接触文本生成，其中不仅输入是文本，模型的输出也是文本。

6 J. Pfeiffer 等人，《MAD-X：一个基于适配器的多任务跨语言迁移框架》，(2020)。

# 第五章
文本生成

基于 Transformer 的语言模型最令人惊叹的特征之一，是其生成几乎与人类所写文本无法区分的文本的能力。一个著名的例子是 OpenAI 的 GPT-2，当给定以下提示时：¹

> 在一项令人震惊的发现中，科学家们在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

它能够生成一篇关于会说话的独角兽的引人入胜的新闻报道：

> 科学家们根据其独特的角，将这个种群命名为“奥维德的独角兽”。这些长着四只角、银白色的独角兽此前不为科学界所知。现在，近两个世纪后，引发这一奇特现象的谜团终于被解开了。来自拉巴斯大学的进化生物学家豪尔赫·佩雷斯博士和几位同伴在探索安第斯山脉时，发现了一个没有其他动物或人类的小山谷。佩雷斯注意到山谷中似乎有一个天然喷泉，被两座岩石和银雪覆盖的山峰环绕。佩雷斯和其他人随后冒险深入山谷。“当我们到达其中一座山顶时，水看起来是蓝色的，上面有一些晶体，”佩雷斯说。佩雷斯和他的朋友们惊讶地看到了独角兽群。从空中就能看到这些生物，无需移动太多就能看到它们——它们近得可以触摸到它们的角。在检查这些奇异生物时，科学家们发现这些生物也能说一些相当规范的英语……

1 这个例子来自 OpenAI 关于 GPT-2 的博客文章。

这个例子之所以如此引人注目，是因为它是在没有任何显式监督的情况下生成的！GPT-2及其更强大的后代（如GPT-3）仅仅通过学习预测数百万网页文本中的下一个词，就能获得广泛的技能和模式识别能力，这些能力可以通过不同类型的输入提示来激活。图5-1展示了语言模型在预训练期间有时会接触到任务序列，它们需要仅根据上下文预测后续的标记，例如加法、单词重排和翻译。这使得它们能够在微调期间或（如果模型足够大）在推理时有效地转移这些知识。这些任务并非预先选定，而是在用于训练数十亿参数语言模型的海量语料库中自然出现。

![](img/5a3afccbac19a77dd92544d26c81e0e9_147_0.png)

Transformer生成逼真文本的能力催生了多种多样的应用，例如InferKit、Write With Transformer、AI Dungeon，以及像Google的Meena这样的对话代理，它甚至能讲冷笑话，如图5-2所示！²

² 然而，正如Delip Rao指出的，Meena是否*有意*讲冷笑话是一个微妙的问题。

![](img/5a3afccbac19a77dd92544d26c81e0e9_148_0.png)

图5-2. 左边的Meena正在给右边的人类讲一个冷笑话（由Daniel Adiwardana和Thang Luong提供）

在本章中，我们将使用GPT-2来说明语言模型的文本生成工作原理，并探讨不同的解码策略如何影响生成的文本。

## 生成连贯文本的挑战

到目前为止，本书主要关注通过预训练和监督微调相结合的方式来解决NLP任务。正如我们所看到的，对于序列分类或标记分类等特定任务的头部，生成预测相当直接；模型产生一些logits，我们要么取最大值得到预测类别，要么应用softmax函数获得每个类别的预测概率。相比之下，将模型的概率输出转换为文本需要一种*解码方法*，这引入了文本生成所特有的一些挑战：

- 解码是*迭代*进行的，因此涉及的计算量远大于简单地将输入通过模型的前向传播一次。
- 生成文本的*质量*和*多样性*取决于解码方法的选择及相关超参数。

为了理解这个解码过程是如何工作的，让我们首先研究GPT-2是如何预训练的，以及随后如何应用于生成文本。

与其他*自回归*或*因果语言模型*一样，GPT-2的预训练目标是估计给定某个初始提示或上下文序列 $\mathbf{x} = x_1, x_2, ...x_k$ 时，文本中出现一系列标记 $\mathbf{y} = y_1, y_2, ...y_t$ 的概率 $P(\mathbf{y}|\mathbf{x})$。由于直接获取足够的训练数据来估计 $P(\mathbf{y}|\mathbf{x})$ 是不切实际的，因此通常使用概率的链式法则将其分解为*条件*概率的乘积：

$$P(y_1, ..., y_t|\mathbf{x}) = \prod_{t=1}^{N} P(y_t|y_{<t}, \mathbf{x})$$

其中 $y_{<t}$ 是序列 $y_1, ..., y_{t-1}$ 的简写。正是从这些条件概率中，我们获得了自回归语言建模等同于给定句子中前面的词来预测每个词的直觉；这正是上述等式右边概率所描述的内容。请注意，这个预训练目标与BERT的非常不同，BERT利用*过去*和*未来*上下文来预测一个*被遮蔽*的标记。

现在你可能已经猜到我们如何将这个下一个标记预测任务调整为生成任意长度的文本序列。如图5-3所示，我们从一个提示开始，比如“Transformers are the”，然后使用模型预测下一个标记。一旦我们确定了下一个标记，就将其附加到提示后面，然后使用新的输入序列生成另一个标记。我们重复这个过程，直到达到一个特殊的序列结束标记或预定义的最大长度。

![](img/5a3afccbac19a77dd92544d26c81e0e9_149_0.png)

> 由于输出序列是*基于*输入提示的选择而*条件生成*的，这种类型的文本生成通常被称为*条件文本生成*。

这个过程的核心是一种解码方法，它决定了在每个时间步选择哪个标记。由于语言模型头部在每一步为词汇表中的每个标记产生一个logit $z_{t,i}$，我们可以通过取softmax来获得下一个可能标记 $w_i$ 的概率分布：

$P(y_t = w_i | y_{<t}, \mathbf{x}) = \text{softmax}(z_{t,i})$

大多数解码方法的目标是通过选择一个 $\hat{\mathbf{y}}$ 来搜索最可能的整体序列，使得：

$\hat{\mathbf{y}} = \underset{\mathbf{y}}{\text{argmax}} P(\mathbf{y} | \mathbf{x})$

直接找到 $\hat{\mathbf{y}}$ 将涉及用语言模型评估每一个可能的序列。由于不存在一种算法能在合理的时间内完成这项工作，我们转而依赖近似方法。在本章中，我们将探讨其中一些近似方法，并逐步构建更智能、更复杂的算法，用于生成高质量的文本。

### 贪婪搜索解码

从模型的连续输出中获取离散标记的最简单解码方法是在每个时间步贪婪地选择概率最高的标记：

$\hat{y}_t = \underset{y_t}{\text{argmax}} P(y_t | y_{<t}, \mathbf{x})$

为了了解贪婪搜索的工作原理，让我们首先加载带有语言建模头部的15亿参数版本的GPT-2：³

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

device = "cuda" if torch.cuda.is_available() else "cpu"
model_name = "gpt2-xl"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name).to(device)
```

现在让我们生成一些文本！虽然🤗 Transformers为GPT-2等自回归模型提供了`generate()`函数，但我们将自己实现这种解码方法，以了解其内部工作原理。作为热身，我们将采用图5-3所示的相同迭代方法：使用“Transformers are the”作为输入提示，并运行八个时间步的解码。在每个时间步，我们提取提示中最后一个标记的模型logits，并用softmax包装它们以获得概率分布。然后我们选择概率最高的下一个标记，将其添加到输入序列中，并再次运行该过程。以下代码完成了这项工作，并在每个时间步存储了五个最可能的标记，以便我们可以可视化备选项：

```python
import pandas as pd

input_txt = "Transformers are the"
input_ids = tokenizer(input_txt, return_tensors="pt")["input_ids"].to(device)
iterations = []
n_steps = 8
choices_per_step = 5

with torch.no_grad():
    for _ in range(n_steps):
        iteration = dict()
        iteration["Input"] = tokenizer.decode(input_ids[0])
        output = model(input_ids=input_ids)
        # Select logits of the first batch and the last token and apply softmax
        next_token_logits = output.logits[0, -1, :]
        next_token_probs = torch.softmax(next_token_logits, dim=-1)
        sorted_ids = torch.argsort(next_token_probs, dim=-1, descending=True)
        # Store tokens with highest probabilities
        for choice_idx in range(choices_per_step):
            token_id = sorted_ids[choice_idx]
            token_prob = next_token_probs[token_id].cpu().numpy()
            token_choice = (
                f"{tokenizer.decode(token_id)} ({100 * token_prob:.2f}%)"
            )
            iteration[f"Choice {choice_idx+1}"] = token_choice
        # Append predicted next token to input
        input_ids = torch.cat([input_ids, sorted_ids[None, 0, None]], dim=-1)
        iterations.append(iteration)

pd.DataFrame(iterations)
```

| | Input | Choice 1 | Choice 2 | Choice 3 | Choice 4 | Choice 5 |
|---|---|---|---|---|---|---|
| 0 | Transformers are the | most (8.53%) | only (4.96%) | best (4.65%) | Transformers (4.37%) | ultimate (2.16%) |
| 1 | Transformers are the most | popular (16.78%) | powerful (5.37%) | common (4.96%) | famous (3.72%) | successful (3.20%) |
| 2 | Transformers are the most popular | toy (10.63%) | toys (7.23%) | Transformers (6.60%) | of (5.46%) | and (3.76%) |
| 3 | Transformers are the most popular toy | line (34.38%) | in (18.20%) | of (11.71%) | brand (6.10%) | line (2.69%) |

³ 如果你的机器内存不足，可以通过将 `model_name = "gpt-xl"` 替换为 `model_name = "gpt"` 来加载更小的GPT-2版本。

| | 输入 | 选项 1 | 选项 2 | 选项 3 | 选项 4 | 选项 5 |
|---|---|---|---|---|---|---|
| 4 | Transformers are the most popular toy line | in (46.28%) | of (15.09%) | , (4.94%) | on (4.40%) | ever (2.72%) |
| 5 | Transformers are the most popular toy line in | the (65.99%) | history (12.42%) | America (6.91%) | Japan (2.44%) | North (1.40%) |
| 6 | Transformers are the most popular toy line in the | world (69.26%) | United (4.55%) | history (4.29%) | US (4.23%) | U (2.30%) |
| 7 | Transformers are the most popular toy line in the world | , (39.73%) | . (30.64%) | and (9.87%) | with (2.32%) | today (1.74%) |

通过这个简单的方法，我们能够生成句子“Transformers are the most popular toy line in the world”。有趣的是，这表明 GPT-2 已经内化了关于《变形金刚》媒体特许经营权的一些知识，该特许经营权由两家玩具公司（孩之宝和多美）创立。我们还可以看到每一步的其他可能延续，这展示了文本生成的迭代性质。与序列分类等只需单次前向传播即可生成预测的任务不同，文本生成需要逐个解码输出 token。

实现贪心搜索并不太难，但我们将使用 🤗 Transformers 内置的 `generate()` 函数来探索更复杂的解码方法。为了重现我们的简单示例，请确保采样已关闭（默认情况下是关闭的，除非您加载检查点的模型特定配置另有说明），并指定 `max_new_tokens` 作为新生成 token 的数量：

```
input_ids = tokenizer(input_txt, return_tensors="pt")["input_ids"].to(device)
output = model.generate(input_ids, max_new_tokens=n_steps, do_sample=False)
print(tokenizer.decode(output[0]))
```

Transformers are the most popular toy line in the world,

现在让我们尝试一些更有趣的事情：我们能重现 OpenAI 的独角兽故事吗？像之前一样，我们将用分词器编码提示，并指定更大的 `max_length` 值以生成更长的文本序列：

```
max_length = 128
input_txt = """In a shocking finding, scientist discovered \na herd of unicorns living in a remote, previously unexplored \nvalley, in the Andes Mountains. Even more surprising to the \nresearchers was the fact that the unicorns spoke perfect English.\n\n"""
input_ids = tokenizer(input_txt, return_tensors="pt")["input_ids"].to(device)
output_greedy = model.generate(input_ids, max_length=max_length,
                               do_sample=False)
print(tokenizer.decode(output_greedy[0]))
```

In a shocking finding, scientist discovered a herd of unicorns living in a remote, previously unexplored valley, in the Andes Mountains. Even more surprising to the researchers was the fact that the unicorns spoke perfect English.

The researchers, from the University of California, Davis, and the University of Colorado, Boulder, were conducting a study on the Andean cloud forest, which is home to the rare species of cloud forest trees.

The researchers were surprised to find that the unicorns were able to communicate with each other, and even with humans.

The researchers were surprised to find that the unicorns were able

嗯，前几句话与 OpenAI 的例子大不相同，并且有趣地涉及了不同的大学被归功于这一发现！我们还可以看到贪心搜索解码的一个主要缺点：它倾向于产生重复的输出序列，这在新闻文章中肯定是不可取的。这是贪心搜索算法的一个常见问题，它们可能无法给你最优解；在解码的背景下，它们可能会错过整体概率更高的词序列，仅仅因为高概率词前面恰好是低概率词。

幸运的是，我们可以做得更好——让我们研究一种称为 *束搜索解码* 的流行方法。

![](img/5a3afccbac19a77dd92544d26c81e0e9_153_0.png)

虽然贪心搜索解码很少用于需要多样性的文本生成任务，但它对于生成像算术这样需要确定性和事实正确输出的短序列可能很有用。⁴ 对于这些任务，你可以通过提供几个以换行符分隔的示例（格式为 "5 + 8 => 13 \n 7 + 2 => 9 \n 1 + 0 =>"）作为输入提示来调整 GPT-2。

### 束搜索解码

束搜索不是在每一步解码概率最高的 token，而是跟踪概率最高的前 *b* 个下一个 token，其中 *b* 被称为 *束* 或 *部分假设* 的数量。下一组束是通过考虑现有集合所有可能的下一个 token 扩展，并选择最可能的 *b* 个扩展来选择的。这个过程重复进行，直到我们达到最大长度或 EOS token，然后通过对 $b$ 个束按其对数概率排序来选择最可能的序列。图 5-4 展示了一个束搜索的例子。

![](img/5a3afccbac19a77dd92544d26c81e0e9_154_0.png)

图 5-4. 两个束的束搜索

为什么我们使用对数概率而不是概率本身来对序列评分？计算序列 $P(y_1, y_2, ..., y_t | \mathbf{x})$ 的整体概率涉及计算条件概率 $P(y_t | y_{<t}, \mathbf{x})$ 的 *乘积*，这是一个原因。由于每个条件概率通常是 [0, 1] 范围内的一个小数字，取它们的乘积可能导致整体概率很容易下溢。这意味着计算机无法再精确表示计算结果。例如，假设我们有一个 $t = 1024$ 个 token 的序列，并且慷慨地假设每个 token 的概率为 0.5。这个序列的整体概率是一个极小的数字：

```
0.5 ** 1024
5.562684646268003e-309
```

这会导致数值不稳定，因为我们遇到了下溢。我们可以通过计算一个相关项——对数概率来避免这个问题。如果我们对联合概率和条件概率应用对数，那么借助对数的乘积法则，我们得到：

$$\log P(y_1, ..., y_t | \mathbf{x}) = \sum_{t=1}^{N} \log P(y_t | y_{<t}, \mathbf{x})$$

换句话说，我们之前看到的概率乘积变成了对数概率的和，这不太可能导致数值不稳定。例如，计算与之前相同示例的对数概率得到：

```
import numpy as np

sum([np.log(0.5)] * 1024)
-709.7827128933695
```

这是一个我们可以轻松处理的数字，这种方法对于更小的数字仍然有效。由于我们只想比较相对概率，我们可以直接使用对数概率进行比较。

让我们计算并比较贪心搜索和束搜索生成的文本的对数概率，看看束搜索是否能提高整体概率。由于 🤗 Transformers 模型返回给定输入 token 的下一个 token 的未归一化 logits，我们首先需要归一化 logits，为序列中的每个 token 创建整个词汇表上的概率分布。然后，我们需要只选择序列中存在的 token 概率。以下函数实现了这些步骤：

```
import torch.nn.functional as F

def log_probs_from_logits(logits, labels):
    logp = F.log_softmax(logits, dim=-1)
    logp_label = torch.gather(logp, 2, labels.unsqueeze(2)).squeeze(-1)
    return logp_label
```

这给了我们单个 token 的对数概率，所以要获得序列的总对数概率，我们只需要对每个 token 的对数概率求和：

```
def sequence_logprob(model, labels, input_len=0):
    with torch.no_grad():
        output = model(labels)
        log_probs = log_probs_from_logits(
            output.logits[:, :-1, :], labels[:, 1:])
        seq_log_prob = torch.sum(log_probs[:, input_len:])
    return seq_log_prob.cpu().numpy()
```

请注意，我们忽略了输入序列的对数概率，因为它们不是由模型生成的。我们还可以看到，对齐 logits 和标签很重要；由于模型预测下一个 token，我们不会得到第一个标签的 logits，并且我们不需要最后一个 logits，因为我们没有它的 ground truth token。

让我们使用这些函数首先计算贪心解码器在 OpenAI 提示上的序列对数概率：

```
logp = sequence_logprob(model, output_greedy, input_len=len(input_ids[0]))
print(tokenizer.decode(output_greedy[0]))
print(f"\nlog-prob: {logp:.2f}")
```

In a shocking finding, scientist discovered a herd of unicorns living in a remote, previously unexplored valley, in the Andes Mountains. Even more surprising to the researchers was the fact that the unicorns spoke perfect English.

⁴ N.S. Keskar et al., "CTRL: A Conditional Transformer Language Model for Controllable Generation", (2019).

来自加州大学戴维斯分校和科罗拉多大学博尔德分校的研究人员，当时正在对安第斯云雾林进行研究，那里是珍稀云雾林树种的家园。

研究人员惊讶地发现，这些独角兽能够彼此交流，甚至能与人类沟通。

研究人员惊讶地发现，这些独角兽能够

log-prob: -87.43

现在，让我们将其与使用束搜索生成的序列进行比较。要使用`generate()`函数激活束搜索，我们只需通过`num_beams`参数指定束的数量。我们选择的束越多，结果可能越好；然而，生成过程会变得慢得多，因为我们为每个束并行生成序列：

```
output_beam = model.generate(input_ids, max_length=max_length, num_beams=5,
                            do_sample=False)
logp = sequence_logprob(model, output_beam, input_len=len(input_ids[0]))
print(tokenizer.decode(output_beam[0]))
print(f"\nlog-prob: {logp:.2f}")
```

一项令人震惊的发现是，科学家在安第斯山脉一个偏远、此前未被探索的山谷中，发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

这一发现是由加州大学圣克鲁兹分校和国家地理学会的一个科学家团队做出的。

科学家们当时正在对安第斯山脉进行研究，就在那时他们发现了一群独角兽生活在一个偏远、此前未被探索的山谷中。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

log-prob: -55.23

我们可以看到，与简单的贪心解码相比，束搜索得到了更好的对数概率（越高越好）。然而，我们也可以看到，束搜索也存在文本重复的问题。解决这个问题的一种方法是使用`no_repeat_ngram_size`参数施加一个*n*-gram惩罚，该参数会跟踪已出现的*n*-gram，并在下一个词元可能产生之前见过的*n*-gram时，将其概率设为零：

```
output_beam = model.generate(input_ids, max_length=max_length, num_beams=5,
                            do_sample=False, no_repeat_ngram_size=2)
logp = sequence_logprob(model, output_beam, input_len=len(input_ids[0]))
print(tokenizer.decode(output_beam[0]))
print(f"\nlog-prob: {logp:.2f}")
```

一项令人震惊的发现是，科学家在安第斯山脉一个偏远、此前未被探索的山谷中，发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

这一发现是由加州大学圣克鲁兹分校和国家地理学会的一个科学家团队做出的。

根据一份新闻稿，科学家们当时正在对该地区进行调查，就在那时他们遇到了这群独角兽。他们惊讶地发现，尽管以前从未亲眼见过独角兽，但他们能够用英语与这些动物交谈。研究人员

log-prob: -93.12

这还不错！我们成功地阻止了重复，并且可以看到，尽管得分较低，文本仍然保持连贯。使用*n*-gram惩罚的束搜索是在专注于高概率词元（通过束搜索）和减少重复（通过*n*-gram惩罚）之间找到平衡的好方法，它通常用于摘要或机器翻译等事实正确性很重要的应用中。当事实正确性不如生成输出的多样性重要时，例如在开放域闲聊或故事生成中，另一种在减少重复的同时提高多样性的替代方法是使用采样。让我们通过考察几种最常见的采样方法来完成对文本生成的探索。

### 采样方法

最简单的采样方法是在每个时间步，从模型输出在整个词汇表上的概率分布中随机采样：

$$P(y_t = w_i | y_{<t}, \mathbf{x}) = \text{softmax}(z_{t,i}) = \frac{\exp(z_{t,i})}{\sum_{j=1}^{|V|} \exp(z_{t,j})}$$

其中$|V|$表示词汇表的基数。我们可以通过添加一个温度参数$T$来轻松控制输出的多样性，该参数在计算softmax之前对logits进行重新缩放：

$P(y_t = w_i | y_{<t}, \mathbf{x}) = \frac{\exp(z_{t,i}/T)}{\sum_{j=1}^{|V|} \exp(z_{t,j}/T)}$

通过调整$T$，我们可以控制概率分布的形状。⁵ 当$T \ll 1$时，分布会在原点附近变得尖锐，稀有词元被抑制。另一方面，当$T \gg 1$时，分布会变得平坦，每个词元变得同等可能。温度对词元概率的影响如图5-5所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_158_0.png)

为了了解我们如何使用温度来影响生成的文本，让我们通过在`generate()`函数中设置温度参数来使用$T = 2$进行采样（我们将在下一节解释`top_k`参数的含义）：

```
output_temp = model.generate(input_ids, max_length=max_length, do_sample=True,
                           temperature=2.0, top_k=0)
print(tokenizer.decode(output_temp[0]))
```

一项令人震惊的发现是，科学家在安第斯山脉一个偏远、此前未被探索的山谷中，发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

虽然车站不是主角接收彭加拉怀旧小食

⁵ 如果你了解一些物理学，你可能会认出它与玻尔兹曼分布有惊人的相似之处。

Jenny loclonju AgreementCON irrational ◆rite Continent seaf A jer Turner
Dorbecue WILL Pumpkin mere Thatvernuildagain YoAniamond disse *
Runewitingkusstemprop});b zo coachinginventorymodules deflation press
Vaticanpres Wrestling chargesThingsctureddong Ty physician PET KimBi66 graz Oz
at aff da temporou MD6 radi iter

我们可以清楚地看到，高温度产生了大部分是胡言乱语的文本；通过强调稀有词元，我们导致模型创造了奇怪的语法和相当多的生造词！让我们看看如果降低温度会发生什么：

```
output_temp = model.generate(input_ids, max_length=max_length, do_sample=True,
                           temperature=0.5, top_k=0)
print(tokenizer.decode(output_temp[0]))
```

一项令人震惊的发现是，科学家在安第斯山脉一个偏远、此前未被探索的山谷中，发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

科学家们当时正在寻找神秘声音的来源，那声音让动物们又哭又笑。

这些独角兽生活在安第斯山脉一个偏远的山谷里

> “当我们第一次听到动物的叫声时，我们以为是狮子或老虎，”阿根廷布宜诺斯艾利斯大学的研究人员路易斯·古兹曼说。

“但是当

这明显更加连贯，甚至还包含了另一所大学被归功于这一发现的引言！我们可以从温度中得出的主要教训是，它允许我们控制样本的质量，但在连贯性（低温度）和多样性（高温度）之间总是存在权衡，需要根据具体用例进行调整。

另一种调整连贯性和多样性之间权衡的方法是截断词汇表的分布。这允许我们使用温度自由地调整多样性，但在一个更有限的范围内，排除那些在上下文中过于奇怪的词（即低概率词）。主要有两种方法可以做到这一点：top-k和核（或top-p）采样。让我们来看看。

### Top-k和核采样

Top-k和核（top-p）采样是使用温度的两种流行替代或扩展方法。在这两种情况下，基本思想都是限制我们在每个时间步可以采样的可能词元的数量。为了了解这是如何工作的，让我们首先可视化模型在 $T = 1$ 时输出的累积概率分布，如图 5-6 所示。

让我们来仔细分析这些图表，因为它们包含大量信息。在上方的图中，我们可以看到 token 概率的直方图。它在 $10^{-8}$ 附近有一个峰值，在 $10^{-4}$ 附近有第二个较小的峰值，随后急剧下降，只有极少数 token 的概率介于 $10^{-2}$ 和 $10^{-1}$ 之间。观察此图，我们可以看到选择概率最高的 token（位于 $10^{-1}$ 处的孤立条形）的概率是十分之一。

![](img/5a3afccbac19a77dd92544d26c81e0e9_160_0.png)

图 5-6. 下一个 token 预测的概率分布（上）和按概率降序排列的 token 累积分布（下）

在下方的图中，我们按概率降序排列了 token，并计算了前 10,000 个 token 的累积和（GPT-2 的词汇表中总共有 50,257 个 token）。曲线表示选择前面任意一个 token 的概率。例如，选择概率最高的前 1,000 个 token 中任意一个的概率大约是 96%。我们看到概率迅速上升到 90% 以上，但只有在几千个 token 之后才饱和到接近 100%。该图显示，选择不在前 2,000 名之内的 token 的概率是百分之一。

尽管这些数字乍看之下可能很小，但它们变得重要是因为我们在生成文本时每个 token 都要采样一次。因此，即使只有百分之一或千分之一的概率，如果我们采样数百次，那么在某个时刻选中一个不太可能的 token 的概率就相当大——而在采样时选中这样的 token 会严重影响生成文本的质量。因此，我们通常希望避免这些非常不可能的 token。这就是 top-k 和 top-p 采样发挥作用的地方。

top-k 采样背后的思想是通过只从概率最高的 k 个 token 中进行采样来避免低概率的选择。这在分布的长尾上设置了一个固定的截断，并确保我们只从可能的选择中进行采样。回到图 5-6，top-k 采样相当于定义一条垂直线，并从左侧的 token 中进行采样。同样，`generate()` 函数提供了一种简单的方法来实现这一点，使用 `top_k` 参数：

```
output_topk = model.generate(input_ids, max_length=max_length, do_sample=True,
                           top_k=50)
print(tokenizer.decode(output_topk[0]))
```

在一个令人震惊的发现中，科学家在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

野生独角兽在卡哈马卡地区的安第斯山脉漫游，该地区与阿根廷接壤（图片：Alamy/Ecole Nationale Supérieure d'Histoire Naturelle）

研究人员在山谷中遇到了大约 50 只这样的动物。它们在那个位置如此偏远和孤立的地方生活了近一千年，以至于

这可以说是我们迄今为止生成的最像人类的文本。但我们如何选择 k 呢？k 的值是手动选择的，并且对于序列中的每个选择都是相同的，与实际的输出分布无关。我们可以通过查看一些文本质量指标来找到一个好的 k 值，我们将在下一章中探讨——但这种固定的截断可能并不令人满意。

另一种方法是使用动态截断。在 nucleus 或 top-p 采样中，我们不是选择一个固定的截断值，而是设置一个何时截断的条件。这个条件是当选择中达到某个概率质量时。假设我们将该值设置为 95%。然后我们按概率降序排列所有 token，并从列表顶部开始逐个添加 token，直到所选 token 的概率之和达到 95%。回到图 5-6，p 的值在累积概率和图上定义了一条水平线，我们只从该线以下的 token 中进行采样。根据输出分布，这可能只是一个（非常可能的）token 或一百个（更均等可能的）token。此时，您可能不会惊讶于 `generate()` 函数也提供了一个参数来激活 top-p 采样。让我们试试：

```
output_topp = model.generate(input_ids, max_length=max_length, do_sample=True,
                           top_p=0.90)
print(tokenizer.decode(output_topp[0]))
```

在一个令人震惊的发现中，科学家在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

科学家研究了这些动物的 DNA，并得出结论，这群独角兽是大约 5 万年前生活在阿根廷的一个史前种群的后裔。

根据科学分析，第一批迁移到南美洲的人类是在最后一个冰河时代结束后，从南非和澳大利亚迁移到安第斯山脉的。

自从它们迁徙以来，这些动物一直在适应

Top-p 采样也产生了一个连贯的故事，这次是关于从澳大利亚到南美洲的迁徙的新情节。您甚至可以结合两种采样方法，取两者之长。设置 `top_k=50` 和 `top_p=0.9` 对应于从最多 50 个 token 的池中选择概率质量为 90% 的 token 的规则。

![](img/5a3afccbac19a77dd92544d26c81e0e9_162_0.png)

我们也可以在使用采样时应用束搜索。我们不是贪婪地选择下一批候选 token，而是可以对它们进行采样，并以同样的方式构建束。

### 哪种解码方法最好？

不幸的是，没有普遍“最好”的解码方法。哪种方法最好将取决于您生成文本的任务性质。如果希望模型执行精确任务，如算术或回答特定问题，那么您应该降低温度或使用确定性方法，如贪婪搜索结合束搜索，以保证获得最可能的答案。如果希望模型生成更长的文本甚至有点创意，那么您应该切换到采样方法，提高温度或使用 top-k 和 nucleus 采样的混合。

## 结论

在本章中，我们探讨了文本生成，这与我们之前遇到的 NLU 任务非常不同。生成文本至少需要每个生成的 token 进行一次前向传播，如果使用束搜索则需要更多。这使得文本生成在计算上要求很高，并且需要合适的基础设施来大规模运行文本生成模型。此外，一个良好的解码策略，将模型的输出概率转换为离散的 token，可以提高文本质量。找到最佳的解码策略需要一些实验和对生成文本的主观评估。

然而，在实践中，我们不想仅凭直觉做出这些决定！与其他 NLP 任务一样，我们应该选择一个反映我们想要解决的问题的模型性能指标。毫不奇怪，有多种选择，我们将在下一章中遇到最常见的几种，届时我们将了解如何训练和评估一个用于文本摘要的模型。或者，如果您等不及想学习如何从头开始训练一个 GPT 类型的模型，您可以直接跳到第 10 章，我们在那里收集一个大型代码数据集，然后在其上训练一个自回归语言模型。

# 第 6 章
## 摘要

在某个时候，您可能需要总结一份文档，无论是研究文章、财务收益报告还是一系列电子邮件。仔细想想，这需要一系列能力，例如理解长段落、推理内容以及生成包含原始文档主要主题的流畅文本。此外，准确总结一篇新闻文章与总结一份法律合同非常不同，因此能够做到这一点需要高度的领域泛化能力。由于这些原因，文本摘要对于神经语言模型（包括 Transformer）来说是一项艰巨的任务。尽管存在这些挑战，文本摘要为领域专家提供了显著加快其工作流程的前景，并被企业用于精炼内部知识、总结合同、自动生成社交媒体发布内容等。

为了帮助您理解其中的挑战，本章将探讨如何利用预训练的 Transformer 来总结文档。摘要是经典的序列到序列（seq2seq）任务，具有输入文本和目标文本。正如我们在第 1 章中看到的，这是编码器-解码器 Transformer 的优势所在。

在本章中，我们将构建自己的编码器-解码器模型，将多人之间的对话精炼成简洁的摘要。但在我们开始之前，让我们先看看一个经典的摘要数据集：CNN/DailyMail 语料库。

### CNN/DailyMail 数据集

CNN/DailyMail 数据集由大约 30 万对新闻文章及其对应的摘要组成，摘自 CNN 和 DailyMail 附加在其文章上的要点。该数据集的一个重要方面是摘要具有*抽象性*而非*提取性*，这意味着它们由新句子组成，而非简单的摘录。该数据集可在Hub上获取；我们将使用3.0.0版本，这是一个为摘要任务设置的非匿名版本。我们可以像第4章中看到的那样，使用`version`关键字来选择版本。那么让我们深入了解一下：

```python
from datasets import load_dataset

dataset = load_dataset("cnn_dailymail", version="3.0.0")
print(f"Features: {dataset['train'].column_names}")
Features: ['article', 'highlights', 'id']
```

该数据集有三列：`article`包含新闻文章，`highlights`包含摘要，`id`用于唯一标识每篇文章。让我们看一篇节选文章：

```python
sample = dataset["train"][1]
print(f"""
Article (excerpt of 500 characters, total length: {len(sample["article"])}):
""")
print(sample["article"][:500])
print(f'\nSummary (length: {len(sample["highlights"])}):')
print(sample["highlights"])

Article (excerpt of 500 characters, total length: 3192):

(CNN) -- Usain Bolt rounded off the world championships Sunday by claiming his third gold in Moscow as he anchored Jamaica to victory in the men's 4x100m relay. The fastest man in the world charged clear of United States rival Justin Gatlin as the Jamaican quartet of Nesta Carter, Kemar Bailey-Cole, Nickel Ashmeade and Bolt won in 37.36 seconds. The U.S finished second in 37.56 seconds with Canada taking the bronze after Britain were disqualified for a faulty handover. The 26-year-old Bolt has n

Summary (length: 180):
Usain Bolt wins third gold of world championship .
Anchors Jamaica to 4x100m relay victory .
Eighth gold at the championships for Bolt .
Jamaica double up in women's 4x100m relay .
```

我们看到，与目标摘要相比，文章可能非常长；在这个特定案例中，长度差异达17倍。长文章对大多数Transformer模型构成了挑战，因为上下文大小通常限制在1000个token左右，相当于几段文本。处理摘要任务的标准但粗糙的方法是简单地截断超出模型上下文大小的文本。显然，文本末尾可能包含对摘要重要的信息，但目前我们需要接受模型架构的这一限制。

### 文本摘要流水线

让我们首先定性地查看前面示例的输出，看看一些最受欢迎的Transformer摘要模型的表现如何。尽管我们将探索的模型架构具有不同的最大输入大小，但我们将输入文本限制在2000个字符，以便所有模型具有相同的输入，从而使输出更具可比性：

```python
sample_text = dataset["train"][1]["article"][:2000]
# We'll collect the generated summaries of each model in a dictionary
summaries = {}
```

摘要的一个惯例是用换行符分隔摘要句子。我们可以在每个句号后添加换行符，但这种简单的启发式方法对于像“U.S.”或“U.N.”这样的字符串会失败。自然语言工具包（NLTK）包包含一个更复杂的算法，可以区分句子结尾和缩写中出现的标点符号：

```python
import nltk
from nltk.tokenize import sent_tokenize

nltk.download("punkt")

string = "The U.S. are a country. The U.N. is an organization."
sent_tokenize(string)

['The U.S. are a country.', 'The U.N. is an organization.']
```

在接下来的几节中，我们将加载几个大型模型。如果内存不足，你可以用较小的检查点（例如“gpt”、“t5-small”）替换大型模型，或者跳过本节，直接跳转到第154页的“在CNN/DailyMail数据集上评估PEGASUS”。

### 摘要基线

摘要新闻文章的一个常见基线是简单地取文章的前三句话。使用NLTK的句子分词器，我们可以轻松实现这样的基线：

```python
def three_sentence_summary(text):
    return "\n".join(sent_tokenize(text)[:3])

summaries["baseline"] = three_sentence_summary(sample_text)
```

#### GPT-2

我们在第5章中已经看到GPT-2如何在给定提示的情况下生成文本。该模型的一个令人惊讶的特性是，我们也可以通过简单地在输入文本末尾附加“TL;DR”来使用它生成摘要。表达式“TL;DR”（太长；没读）经常在Reddit等平台上使用，表示长帖子的简短版本。我们将通过使用🤗 Transformers的`pipeline()`函数重新创建原始论文的程序来开始我们的摘要实验。我们创建一个文本生成流水线并加载大型GPT-2模型：

```python
from transformers import pipeline, set_seed

set_seed(42)
pipe = pipeline("text-generation", model="gpt2-xl")
gpt2_query = sample_text + "\nTL;DR:\n"
pipe_out = pipe(gpt2_query, max_length=512, clean_up_tokenization_spaces=True)
summaries["gpt2"] = "\n".join(
    sent_tokenize(pipe_out[0]["generated_text"][len(gpt2_query) :]))
```

这里我们只是通过切片去掉输入查询来存储生成文本的摘要，并将结果保存在Python字典中以供后续比较。

#### T5

接下来让我们尝试T5 Transformer。正如我们在第3章中看到的，该模型的开发者对NLP中的迁移学习进行了全面研究，发现他们可以通过将所有任务表述为文本到文本任务来创建通用的Transformer架构。T5检查点是在无监督数据（用于重构掩码词）和多个任务（包括摘要）的监督数据的混合上训练的。因此，这些检查点可以直接用于执行摘要，而无需微调，只需使用预训练期间使用的相同提示。在这个框架中，模型用于摘要文档的输入格式是“summarize: <ARTICLE>”，对于翻译则是“translate English to German: <TEXT>”。如图6-1所示，这使得T5极其通用，允许你使用单个模型解决许多任务。

我们可以直接使用`pipeline()`函数加载T5进行摘要，该函数还负责将输入格式化为文本到文本格式，因此我们不需要在它们前面加上“summarize”：

```python
pipe = pipeline("summarization", model="t5-large")
pipe_out = pipe(sample_text)
summaries["t5"] = "\n".join(sent_tokenize(pipe_out[0]["summary_text"]))
```

1 A. Radford et al., "Language Models Are Unsupervised Multitask Learners", OpenAI (2019).

图6-1. T5的文本到文本框架示意图（由Colin Raffel提供）；除了翻译和摘要，还显示了CoLA（语言可接受性）和STSB（语义相似性）任务

#### BART

BART也使用编码器-解码器架构，并被训练来重构损坏的输入。它结合了BERT和GPT-2的预训练方案。我们将使用`facebook/bart-large-cnn`检查点，该检查点专门在CNN/DailyMail数据集上进行了微调：

```python
pipe = pipeline("summarization", model="facebook/bart-large-cnn")
pipe_out = pipe(sample_text)
summaries["bart"] = "\n".join(sent_tokenize(pipe_out[0]["summary_text"]))
```

#### PEGASUS

与BART类似，PEGASUS是一个编码器-解码器Transformer。如图6-2所示，其预训练目标是预测多句子文本中的掩码句子。作者认为，预训练目标越接近下游任务，效果就越好。为了找到比通用语言建模更接近摘要的预训练目标，他们在一个非常大的语料库中自动识别出包含其周围段落大部分内容的句子（使用摘要评估指标作为内容重叠的启发式方法），并预训练PEGASUS模型来重构这些句子，从而获得了用于文本摘要的最先进模型。

> 2 M. Lewis et al., "BART: Denoising Sequence-to-Sequence Pre-training for Natural Language Generation, Translation, and Comprehension", (2019).
> 3 J. Zhang et al., "PEGASUS: Pre-Training with Extracted Gap-Sentences for Abstractive Summarization", (2019).

### 比较不同的摘要

既然我们已经用四种不同的模型生成了摘要，现在来比较一下结果。请记住，有一个模型完全没有在该数据集上训练过（GPT-2），一个模型在包括此任务在内的多个任务上进行了微调（T5），而另外两个模型则专门在此任务上进行了微调（BART 和 PEGASUS）。让我们看看这些模型生成的摘要：

```python
print("GROUND TRUTH")
print(dataset["train"][1]["highlights"])
print("")

for model_name in summaries:
    print(model_name.upper())
    print(summaries[model_name])
    print("")
```

```
GROUND TRUTH
Usain Bolt wins third gold of world championship .
Anchors Jamaica to 4x100m relay victory .
Eighth gold at the championships for Bolt .
Jamaica double up in women's 4x100m relay .

BASELINE
(CNN) -- Usain Bolt rounded off the world championships Sunday by claiming his third gold in Moscow as he anchored Jamaica to victory in the men's 4x100m relay.
The fastest man in the world charged clear of United States rival Justin Gatlin as the Jamaican quartet of Nesta Carter, Kemar Bailey-Cole, Nickel Ashmeade and Bolt won in 37.36 seconds.
The U.S finished second in 37.56 seconds with Canada taking the bronze after Britain were disqualified for a faulty handover.

GPT2
Nesta, the fastest man in the world.
Gatlin, the most successful Olympian ever.
Kemar, a Jamaican legend.
Shelly-Ann, the fastest woman ever.
Bolt, the world's greatest athlete.
The team sport of pole vaulting

T5
usain bolt wins his third gold medal of the world championships in the men's 4x100m relay .
the 26-year-old anchored Jamaica to victory in the event in the Russian capital
.
he has now collected eight gold medals at the championships, equaling the record
.

BART
Usain Bolt wins his third gold of the world championships in Moscow.
Bolt anchors Jamaica to victory in the men's 4x100 relay.
The 26-year-old has now won eight gold medals at world championships.
Jamaica's women also win gold in the relay, beating France in the process.

PEGASUS
Usain Bolt wins third gold of world championships.
Anchors Jamaica to victory in men's 4x100m relay.
Eighth gold at the championships for Bolt.
Jamaica also win women's 4x100m relay .
```

观察模型输出，我们首先注意到 GPT-2 生成的摘要与其他模型截然不同。它没有对文本进行摘要，而是对人物进行了总结。由于 GPT-2 模型并非专门训练来生成真实摘要，因此它经常“产生幻觉”或捏造事实。例如，在撰写本文时，内斯塔并非世界上跑得最快的人，而是排名第九。将其他三个模型的摘要与标准答案进行比较，我们发现它们有显著的重叠，其中 PEGASUS 的输出与标准答案最为相似。

既然我们已经检查了几个模型，让我们试着决定在生产环境中会使用哪一个。所有四个模型似乎都提供了质量上合理的结果，我们可以生成更多样本来帮助我们决定。然而，这不是确定最佳模型的系统性方法！理想情况下，我们应该定义一个度量标准，在某个基准数据集上对所有模型进行测量，并选择性能最好的那个。但是，如何为文本生成定义一个度量标准呢？我们见过的标准度量指标，如准确率、召回率和精确率，并不适用于这项任务。对于每一篇由人类编写的“黄金标准”摘要，其他几十篇使用同义词、释义或稍有不同的方式来表达事实的摘要可能同样可以接受。

在下一节中，我们将探讨一些为衡量生成文本质量而开发的常用度量指标。

### 衡量生成文本的质量

良好的评估指标很重要，因为我们在训练模型时以及之后在生产环境中都使用它们来衡量模型的性能。如果我们使用了糟糕的指标，我们可能无法察觉模型性能的下降；如果这些指标与业务目标不一致，我们可能无法创造任何价值。

衡量文本生成任务的性能不像情感分析或命名实体识别等标准分类任务那样简单。以翻译为例；给定一个像“I love dogs!”这样的英文句子并将其翻译成西班牙语，可能存在多种有效的可能性，比如“¡Me encantan los perros!”或“¡Me gustan los perros!”。简单地检查与参考翻译的完全匹配并不是最优的；即使是人类在这样的指标上表现也会很差，因为我们每个人写文本的方式都略有不同（甚至同一个人在一天中的不同时间或一年中的不同时间写出来的也会不同！）。幸运的是，有替代方案。

用于评估生成文本的两个最常用的指标是 BLEU 和 ROUGE。让我们看看它们是如何定义的。

#### BLEU

BLEU 的思想很简单：⁴ 我们不是看生成文本中有多少个词元与参考文本词元完美对齐，而是看单词或 *n*-gram。BLEU 是一个基于精确率的指标，这意味着当我们比较两个文本时，我们计算生成文本中出现在参考文本中的单词数量，并将其除以生成文本的长度。

然而，这种原始的精确率存在问题。假设生成文本只是不断重复同一个词，而这个词也出现在参考文本中。如果它重复的次数与参考文本的长度相同，那么我们将获得完美的精确率！因此，BLEU 论文的作者引入了一个小的修改：一个词只被计算它在参考文本中出现的次数。为了说明这一点，假设我们有参考文本“the cat is on the mat”和生成文本“the the the the the the”。

从这个简单的例子中，我们可以计算出精确率值如下：

$p_{vanilla} = \frac{6}{6}$

$p_{mod} = \frac{2}{6}$

我们可以看到，这个简单的修正产生了一个合理得多的值。现在让我们扩展一下，不仅看单个词，还要看 $n$-gram。假设我们有一个生成的句子 $snt$，我们想将其与参考句子 $snt'$ 进行比较。我们提取所有可能的 $n$-gram（度数为 $n$），并进行计算以获得精确率 $p_n$：

$p_n = \frac{\sum_{n\text{-}gram \in snt'} Count_{clip}(n\text{-}gram)}{\sum_{n\text{-}gram \in snt} Count(n\text{-}gram)}$

为了避免奖励重复的生成，分子中的计数被截断了。这意味着一个 $n$-gram 的出现次数被限制在它在参考句子中出现的次数。还要注意，在这个等式中，句子的定义不是很严格，如果你有一个跨越多个句子的生成文本，你会将其视为一个句子。

通常，我们有不止一个测试样本需要评估，因此我们需要通过求和语料库 C 中的所有样本来稍微扩展一下等式：

$p_n = \frac{\sum_{snt \in C} \sum_{n\text{-}gram \in snt'} Count_{clip}(n\text{-}gram)}{\sum_{snt' \in C} \sum_{n\text{-}gram \in snt} Count(n\text{-}gram)}$

我们快完成了。由于我们不考虑召回率，所有短小但精确的生成序列都比更长的句子更有优势。因此，精确率分数偏向于较短的生成。为了补偿这一点，BLEU 的作者引入了一个额外的项，即 *简短性惩罚*：

$BR = \min\left(1, e^{1 - \ell_{ref}/\ell_{gen}}\right)$

---
⁴ K. Papineni et al., “BLEU: A Method for Automatic Evaluation of Machine Translation,” *Proceedings of the 40th Annual Meeting of the Association for Computational Linguistics* (July 2002): 311–318, http://dx.doi.org/10.3115/1073083.1073135.

通过取最小值，我们确保这个惩罚项永远不会超过1，并且当生成文本的长度 $l_{gen}$ 小于参考文本的长度 $l_{ref}$ 时，指数项会呈指数级减小。此时你可能会问，为什么我们不直接使用类似 $F_1$-分数 的指标来同时考虑召回率呢？答案是，在翻译数据集中，通常有多个参考句子，而不仅仅是一个。因此，如果我们同时衡量召回率，就会鼓励使用所有参考句子中所有词汇的翻译。所以，更可取的做法是追求翻译的高精确率，并确保翻译和参考文本的长度相似。

最后，我们可以将所有部分组合起来，得到 BLEU 分数的计算公式：

$$BLEU\text{-}N = BR \times \left( \prod_{n=1}^{N} p_n \right)^{1/N}$$

最后一项是直到 $n$-gram $N$ 的修正精确率的几何平均值。在实践中，通常报告 BLEU-4 分数。然而，你可能已经看出这个指标有许多局限性；例如，它没有考虑同义词，并且推导过程中的许多步骤看起来像是临时且相当脆弱的启发式方法。你可以在 Rachel Tatman 的博文 "Evaluating Text Output in NLP: BLEU at Your Own Risk" 中找到关于 BLEU 缺陷的精彩阐述。

总的来说，文本生成领域仍在寻找更好的评估指标，而克服像 BLEU 这样指标的局限性是一个活跃的研究领域。BLEU 指标的另一个弱点是它期望文本已经被分词。如果未使用完全相同的文本分词方法，这可能导致结果不一致。SacreBLEU 指标通过将分词步骤内置来解决这个问题；因此，它是基准测试的首选指标。

我们已经讲解了一些理论，但我们真正想做的是为一些生成的文本计算分数。这是否意味着我们需要在 Python 中实现所有这些逻辑？别担心，🤗 Datasets 也提供了指标！加载指标就像加载数据集一样简单：

```python
from datasets import load_metric

bleu_metric = load_metric("sacrebleu")
```

`bleu_metric` 对象是 `Metric` 类的一个实例，其工作方式类似于聚合器：你可以使用 `add()` 添加单个实例，或通过 `add_batch()` 添加整个批次。一旦添加了所有需要评估的样本，你就可以调用 `compute()` 来计算指标。这将返回一个包含多个值的字典，例如每个 $n$-gram 的精确率、长度惩罚以及最终的 BLEU 分数。让我们看看之前的例子：

```python
import pandas as pd
import numpy as np

bleu_metric.add(
    prediction="the the the the the the", reference=["the cat is on the mat"])
results = bleu_metric.compute(smooth_method="floor", smooth_value=0)
results["precisions"] = [np.round(p, 2) for p in results["precisions"]]
pd.DataFrame.from_dict(results, orient="index", columns=["Value"])
```

| | Value |
|---|---|
| score | 0.0 |
| counts | [2, 0, 0, 0] |
| totals | [6, 5, 4, 3] |
| precisions | [33.33, 0.0, 0.0, 0.0] |
| bp | 1.0 |
| sys_len | 6 |
| ref_len | 6 |

BLEU 分数也适用于有多个参考翻译的情况。这就是为什么 `reference` 以列表形式传递。为了使指标在 n-gram 计数为零时更平滑，BLEU 集成了修改精确率计算的方法。一种方法是在分子上添加一个常数。这样，缺失的 n-gram 不会导致分数自动变为零。为了说明各个值的含义，我们通过设置 `smooth_value=0` 将其关闭。

我们可以看到 1-gram 的精确率确实是 2/6，而 2/3/4-gram 的精确率都是 0。（有关各个指标（如 counts 和 bp）的更多信息，请参阅 SacreBLEU 仓库。）这意味着几何平均值为零，因此 BLEU 分数也为零。让我们看另一个预测几乎正确的例子：

```python
bleu_metric.add(
    prediction="the cat is on mat", reference=["the cat is on the mat"])
results = bleu_metric.compute(smooth_method="floor", smooth_value=0)
results["precisions"] = [np.round(p, 2) for p in results["precisions"]]
pd.DataFrame.from_dict(results, orient="index", columns=["Value"])
```

| | Value |
|---|---|
| score | 57.893007 |
| counts | [5, 3, 2, 1] |
| totals | [5, 4, 3, 2] |
| precisions | [100.0, 75.0, 66.67, 50.0] |
| bp | 0.818731 |
| sys_len | 5 |
| ref_len | 6 |

我们观察到精确率分数要好得多。预测中的 1-gram 全部匹配，只有在精确率分数中我们才看出有些不对劲。对于 4-gram，只有两个候选，["the", "cat", "is", "on"] 和 ["cat", "is", "on", "mat"]，其中最后一个不匹配，因此精确率为 0.5。

BLEU 分数广泛用于评估文本，尤其是在机器翻译中，因为精确的翻译通常比包含所有可能且适当词汇的翻译更受青睐。

还有其他应用，例如摘要生成，情况有所不同。在那里，我们希望生成的文本包含所有重要信息，因此我们偏好高召回率。这就是 ROUGE 分数通常被使用的地方。

#### ROUGE

ROUGE 分数是专门为摘要生成等应用开发的，在这些应用中，高召回率比单纯的精确率更重要。⁵ 其方法与 BLEU 分数非常相似，我们查看不同的 $n$-gram 并比较它们在生成文本和参考文本中的出现情况。不同之处在于，对于 ROUGE，我们检查参考文本中有多少 $n$-gram 也出现在生成文本中。对于 BLEU，我们查看生成文本中有多少 $n$-gram 出现在参考文本中，因此我们可以重用精确率公式，只需稍作修改，即在分母中计算参考 $n$-gram 在生成文本中的（未裁剪的）出现次数：

$$\text{ROUGE-N} = \frac{\sum_{\text{snt}' \in C} \sum_{n\text{-gram} \in \text{snt}'} \text{Count}_{\text{match}}(n\text{-gram})}{\sum_{\text{snt}' \in C} \sum_{n\text{-gram} \in \text{snt}'} \text{Count}(n\text{-gram})}$$

这是 ROUGE 的原始提案。随后，研究人员发现完全移除精确率可能会产生强烈的负面影响。回到没有裁剪计数的 BLEU 公式，我们也可以衡量精确率，然后我们可以将精确率和召回率的 ROUGE 分数结合在调和平均中，得到一个 $F_1$-分数。这个分数是如今通常报告的 ROUGE 指标。

> 5 C-Y. Lin, "ROUGE: A Package for Automatic Evaluation of Summaries," *Text Summarization Branches Out* (July 2004), https://aclanthology.org/W04-1013.pdf.

ROUGE 中有一个单独的分数来衡量最长公共子串（LCS），称为 ROUGE-L。LCS 可以计算任何一对字符串。例如，“abab”和“abc”的 LCS 是“ab”，其长度为 2。如果我们想比较两个样本之间的这个值，我们需要以某种方式对其进行归一化，否则较长的文本会占优势。为此，ROUGE 的发明者提出了一个类似 F-score 的方案，其中 LCS 用参考文本和生成文本的长度进行归一化，然后将两个归一化分数混合在一起：

$$R_{LCS} = \frac{LCS(X, Y)}{m}$$

$$P_{LCS} = \frac{LCS(X, Y)}{n}$$

$$F_{LCS} = \frac{(1 + \beta^2)R_{LCS}P_{LCS}}{R_{LCS} + \beta P_{LCS}}, \text{where } \beta = P_{LCS}/R_{LCS}$$

这样，LCS 分数就得到了适当的归一化，可以在不同样本之间进行比较。在 🤗 Datasets 的实现中，计算了两种 ROUGE 变体：一种计算每个句子的分数并取摘要的平均值（ROUGE-L），另一种直接在整个摘要上计算（ROUGE-Lsum）。

我们可以如下加载指标：

```python
rouge_metric = load_metric("rouge")
```

我们已经用 GPT-2 和其他模型生成了一组摘要，现在我们有了一个指标来系统地比较这些摘要。让我们将 ROUGE 分数应用于模型生成的所有摘要：

```python
reference = dataset["train"][1]["highlights"]
records = []
rouge_names = ["rouge1", "rouge2", "rougeL", "rougeLsum"]

for model_name in summaries:
    rouge_metric.add(prediction=summaries[model_name], reference=reference)
    score = rouge_metric.compute()
    rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
    records.append(rouge_dict)
pd.DataFrame.from_records(records, index=summaries.keys())
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| **baseline** | 0.303571 | 0.090909 | 0.214286 | 0.232143 |
| **gpt2** | 0.187500 | 0.000000 | 0.125000 | 0.187500 |

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| t5 | 0.486486 | 0.222222 | 0.378378 | 0.486486 |
| bart | 0.582278 | 0.207792 | 0.455696 | 0.506329 |
| pegasus | 0.866667 | 0.655172 | 0.800000 | 0.833333 |

![](img/5a3afccbac19a77dd92544d26c81e0e9_177_0.png)

🤗 Datasets 库中的 ROUGE 指标也会计算置信区间（默认是第5和第95百分位数）。平均值存储在 `mid` 属性中，区间可以通过 `low` 和 `high` 获取。

这些结果显然不太可靠，因为我们只查看了一个样本，但我们可以比较那一个示例的摘要质量。表格证实了我们的观察：在我们考虑的模型中，GPT-2 表现最差。这并不奇怪，因为它是该组中唯一没有经过明确摘要训练的模型。然而，令人惊讶的是，简单的前三句基线与拥有约十亿参数的 Transformer 模型相比，表现并不差！PEGASUS 和 BART 总体上是最好的模型（ROUGE 分数越高越好），但 T5 在 ROUGE-1 和 LCS 分数上略胜一筹。这些结果将 T5 和 PEGASUS 列为最佳模型，但同样，这些结果应谨慎对待，因为我们只在一个示例上评估了模型。查看 PEGASUS 论文中的结果，我们预计 PEGASUS 在 CNN/DailyMail 数据集上会优于 T5。

让我们看看是否能用 PEGASUS 复现这些结果。

### 在 CNN/DailyMail 数据集上评估 PEGASUS

我们现在已具备正确评估模型的所有要素：我们有一个来自 CNN/DailyMail 的测试集数据集，一个带有 ROUGE 的指标，以及一个摘要模型。我们只需要将这些要素组合起来。让我们首先评估三句基线的性能：

```python
def evaluate_summaries_baseline(dataset, metric,
                                column_text="article",
                                column_summary="highlights"):
    summaries = [three_sentence_summary(text) for text in dataset[column_text]]
    metric.add_batch(predictions=summaries,
                     references=dataset[column_summary])
    score = metric.compute()
    return score
```

现在我们将把这个函数应用于数据的一个子集。由于 CNN/DailyMail 数据集的测试部分大约包含 10,000 个样本，为所有这些文章生成摘要需要大量时间。回顾第5章，每个生成的 token 都需要模型进行一次前向传播；为每个样本生成仅 100 个 token 就需要 100 万次前向传播，如果我们使用束搜索，这个数字还会乘以束的数量。为了保持计算相对快速，我们将对测试集进行子采样，改为在 1,000 个样本上运行评估。这应该能给我们一个更稳定的分数估计，同时在单个 GPU 上运行 PEGASUS 模型时能在一小时内完成：

```python
test_sampled = dataset["test"].shuffle(seed=42).select(range(1000))

score = evaluate_summaries_baseline(test_sampled, rouge_metric)
rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
pd.DataFrame.from_dict(rouge_dict, orient="index", columns=["baseline"]).T
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| baseline | 0.396061 | 0.173995 | 0.245815 | 0.361158 |

分数大多比之前的示例差，但仍然优于 GPT-2 取得的分数！现在让我们为评估 PEGASUS 模型实现相同的评估函数：

```python
from tqdm import tqdm
import torch

device = "cuda" if torch.cuda.is_available() else "cpu"

def chunks(list_of_elements, batch_size):
    """Yield successive batch-sized chunks from list_of_elements."""
    for i in range(0, len(list_of_elements), batch_size):
        yield list_of_elements[i : i + batch_size]

def evaluate_summaries_pegasus(dataset, metric, model, tokenizer,
                               batch_size=16, device=device,
                               column_text="article",
                               column_summary="highlights"):
    article_batches = list(chunks(dataset[column_text], batch_size))
    target_batches = list(chunks(dataset[column_summary], batch_size))

    for article_batch, target_batch in tqdm(
        zip(article_batches, target_batches), total=len(article_batches)):

        inputs = tokenizer(article_batch, max_length=1024,  truncation=True,
                           padding="max_length", return_tensors="pt")

        summaries = model.generate(input_ids=inputs["input_ids"].to(device),
                                   attention_mask=inputs["attention_mask"].to(device),
                                   length_penalty=0.8, num_beams=8, max_length=128)

        decoded_summaries = [tokenizer.decode(s, skip_special_tokens=True,
                                              clean_up_tokenization_spaces=True)
                             for s in summaries]
        decoded_summaries = [d.replace("<n>", " ") for d in decoded_summaries]
        metric.add_batch(predictions=decoded_summaries, references=target_batch)

    score = metric.compute()
    return score
```

让我们稍微解析一下这段评估代码。首先，我们将数据集分成更小的批次，以便同时处理。然后，对于每个批次，我们对输入文章进行分词，并将它们馈送到 `generate()` 函数中，使用束搜索生成摘要。我们使用论文中提出的相同生成参数。新的 `length_penalty` 参数确保模型不会生成过长的序列。最后，我们解码生成的文本，替换 `<n>` token，并将解码后的文本与参考文本一起添加到指标中。最后，我们计算并返回 ROUGE 分数。现在让我们再次使用用于序列到序列生成任务的 `AutoModelForSeq2SeqLM` 类加载模型，并进行评估：

```python
from transformers import AutoModelForSeq2SeqLM, AutoTokenizer

model_ckpt = "google/pegasus-cnn_dailymail"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = AutoModelForSeq2SeqLM.from_pretrained(model_ckpt).to(device)
score = evaluate_summaries_pegasus(test_sampled, rouge_metric,
                                   model, tokenizer, batch_size=8)
rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
pd.DataFrame(rouge_dict, index=["pegasus"])
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| pegasus | 0.434381 | 0.210883 | 0.307195 | 0.373231 |

这些数字与已发表的结果非常接近。这里需要注意的一点是，损失和每 token 准确率在某种程度上与 ROUGE 分数是解耦的。损失独立于解码策略，而 ROUGE 分数则与之紧密相关。

由于 ROUGE 和 BLEU 与人类判断的相关性优于损失或准确率，我们在构建文本生成模型时应专注于它们，并仔细探索和选择解码策略。然而，这些指标远非完美，我们也应始终考虑人类判断。

既然我们已经掌握了评估函数，是时候训练我们自己的摘要模型了。

### 训练摘要模型

我们已经详细讨论了文本摘要和评估的许多细节，那么让我们利用这些知识来训练一个自定义的文本摘要模型！对于我们的应用，我们将使用三星开发的 SAMSum 数据集，该数据集包含一系列对话及其简要摘要。在企业环境中，这些对话可能代表客户与支持中心之间的互动，因此生成准确的摘要有助于改善客户服务并检测客户请求中的常见模式。让我们加载它并查看一个示例：

```python
dataset_samsum = load_dataset("samsum")
split_lengths = [len(dataset_samsum[split])for split in dataset_samsum]

print(f"Split lengths: {split_lengths}")
print(f"Features: {dataset_samsum['train'].column_names}")
print("\nDialogue:")
print(dataset_samsum["test"][0]["dialogue"])
print("\nSummary:")
print(dataset_samsum["test"][0]["summary"])

Split lengths: [14732, 819, 818]
Features: ['id', 'dialogue', 'summary']

Dialogue:
Hannah: Hey, do you have Betty's number?
Amanda: Lemme check
Hannah: <file_gif>
Amanda: Sorry, can't find it.
Amanda: Ask Larry
Amanda: He called her last time we were at the park together
Hannah: I don't know him well
Hannah: <file_gif>
Amanda: Don't be shy, he's very nice
Hannah: If you say so..
Hannah: I'd rather you texted him
Amanda: Just text him 😊
Hannah: Urgh.. Alright
Hannah: Bye
Amanda: Bye bye

Summary:
Hannah needs Betty's number but Amanda doesn't have it. She needs to contact Larry.
```

这些对话看起来就像你通过短信或 WhatsApp 进行的聊天，包括表情符号和 GIF 占位符。对话字段包含完整文本，摘要字段是对话的摘要。一个在 CNN/DailyMail 数据集上微调过的模型能处理这个吗？让我们看看！

### 在SAMSum数据集上评估PEGASUS

首先，我们将使用PEGASUS运行相同的摘要生成流程，以查看输出效果。我们可以复用之前用于CNN/DailyMail摘要生成的代码：

```python
pipe_out = pipe(dataset_samsum["test"][0]["dialogue"])
print("Summary:")
print(pipe_out[0]["summary_text"].replace(" .<>", ".\n"))
```

摘要：
Amanda: 问一下Larry。Amanda: 我们上次在公园时他给她打过电话。
Hannah: 我宁愿你给他发短信。
Amanda: 就给他发短信吧。

我们可以看到，模型主要尝试通过从对话中提取关键句子来进行摘要。这在CNN/DailyMail数据集上可能效果相对较好，但SAMSum中的摘要更为抽象。让我们通过对测试集运行完整的ROUGE评估来确认这一点：

```python
score = evaluate_summaries_pegasus(dataset_samsum["test"], rouge_metric, model,
                                tokenizer, column_text="dialogue",
                                column_summary="summary", batch_size=8)

rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
pd.DataFrame(rouge_dict, index=["pegasus"])
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| pegasus | 0.296168 | 0.087803 | 0.229604 | 0.229514 |

嗯，结果并不理想，但这并不意外，因为我们已经相当偏离了CNN/DailyMail的数据分布。尽管如此，在训练前建立评估流程有两个优势：我们可以直接用指标衡量训练的成功与否，并且我们有了一个良好的基线。在我们的数据集上微调模型应该会立即提升ROUGE指标，如果情况并非如此，我们就知道训练循环出了问题。

### 微调PEGASUS

在处理训练数据之前，让我们快速查看一下输入和输出的长度分布：

```python
d_len = [len(tokenizer.encode(s)) for s in dataset_samsum["train"]["dialogue"]]
s_len = [len(tokenizer.encode(s)) for s in dataset_samsum["train"]["summary"]]

fig, axes = plt.subplots(1, 2, figsize=(10, 3.5), sharey=True)
axes[0].hist(d_len, bins=20, color="C0", edgecolor="C0")
axes[0].set_title("Dialogue Token Length")
axes[0].set_xlabel("Length")
axes[0].set_ylabel("Count")
axes[1].hist(s_len, bins=20, color="C0", edgecolor="C0")
axes[1].set_title("Summary Token Length")
axes[1].set_xlabel("Length")
plt.tight_layout()
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_182_0.png)

![](img/5a3afccbac19a77dd92544d26c81e0e9_182_1.png)

我们看到，大多数对话比CNN/DailyMail文章短得多，每个对话大约100-200个token。同样，摘要也短得多，大约20-40个token（一条推文的平均长度）。

让我们在为Trainer构建数据整理器时记住这些观察结果。首先，我们需要对数据集进行分词。目前，我们将对话和摘要的最大长度分别设置为1024和128：

```python
def convert_examples_to_features(example_batch):
    input_encodings = tokenizer(example_batch["dialogue"], max_length=1024,
                                truncation=True)
    with tokenizer.as_target_tokenizer():
        target_encodings = tokenizer(example_batch["summary"], max_length=128,
                                    truncation=True)

    return {"input_ids": input_encodings["input_ids"],
            "attention_mask": input_encodings["attention_mask"],
            "labels": target_encodings["input_ids"]}

dataset_samsum_pt = dataset_samsum.map(convert_examples_to_features,
                                      batched=True)
columns = ["input_ids", "labels", "attention_mask"]
dataset_samsum_pt.set_format(type="torch", columns=columns)
```

在使用分词步骤时，一个新东西是`tokenizer.as_target_tokenizer()`上下文。一些模型在解码器输入中需要特殊token，因此区分编码器和解码器输入的分词很重要。在`with`语句（称为上下文管理器）中，分词器知道它正在为解码器分词，并可以相应地处理序列。

现在，我们需要创建数据整理器。这个函数在Trainer中被调用，就在批次数据被送入模型之前。在大多数情况下，我们可以使用默认的整理器，它收集批次中的所有张量并简单地堆叠它们。对于摘要任务，我们不仅需要堆叠输入，还需要在解码器端准备目标。PEGASUS是一个编码器-解码器Transformer，因此具有经典的seq2seq架构。在seq2seq设置中，一个常见的方法是在解码器中应用“教师强制”。采用这种策略，解码器接收输入token（类似于仅解码器模型如GPT-2），这些token由标签向右移动一位加上编码器输出组成；因此，在预测下一个token时，解码器获得向右移动一位的真实标签作为输入，如下表所示：

| 步骤 | 解码器输入 | 标签 |
|---|---|---|
| 1 | [PAD] | Transformers |
| 2 | [PAD, Transformers] | are |
| 3 | [PAD, Transformers, are] | awesome |
| 4 | [PAD, Transformers, are, awesome] | for |
| 5 | [PAD, Transformers, are, awesome, for] | text |
| 6 | [PAD, Transformers, are, awesome, for, text] | summarization |

我们将其向右移动一位，这样解码器只看到之前的真实标签，而不是当前或未来的标签。仅移动就足够了，因为解码器具有掩码自注意力，它会掩蔽所有当前和未来的输入。

因此，当我们准备批次数据时，我们通过将标签向右移动一位来设置解码器输入。之后，我们通过将填充token设置为-100来确保损失函数忽略它们。实际上，我们不必手动执行此操作，因为`DataCollatorForSeq2Seq`会来拯救我们，并为我们处理所有这些步骤：

```python
from transformers import DataCollatorForSeq2Seq

seq2seq_data_collator = DataCollatorForSeq2Seq(tokenizer, model=model)
```

然后，像往常一样，我们为训练设置`TrainingArguments`：

```python
from transformers import TrainingArguments, Trainer

training_args = TrainingArguments(
    output_dir='pegasus-samsum', num_train_epochs=1, warmup_steps=500,
    per_device_train_batch_size=1, per_device_eval_batch_size=1,
    weight_decay=0.01, logging_steps=10, push_to_hub=True,
    evaluation_strategy='steps', eval_steps=500, save_steps=1e6,
    gradient_accumulation_steps=16)
```

与之前设置不同的一点是新参数`gradient_accumulation_steps`。由于模型相当大，我们不得不将批次大小设置为1。然而，批次大小太小可能会影响收敛。为了解决这个问题，我们可以使用一种叫做*梯度累积*的巧妙技术。顾名思义，我们不是一次性计算整个批次的梯度，而是创建更小的批次并累积梯度。当我们累积了足够的梯度后，我们运行优化步骤。自然，这比一次性完成要慢一些，但它为我们节省了大量的GPU内存。

现在，让我们确保我们已登录到Hugging Face，以便在训练后可以将模型推送到Hub：

```python
from huggingface_hub import notebook_login

notebook_login()
```

我们现在拥有了初始化Trainer所需的一切，包括模型、分词器、训练参数和数据整理器，以及训练集和评估集：

```python
trainer = Trainer(model=model, args=training_args,
                  tokenizer=tokenizer, data_collator=seq2seq_data_collator,
                  train_dataset=dataset_samsum_pt["train"],
                  eval_dataset=dataset_samsum_pt["validation"])
```

我们准备好进行训练了。训练完成后，我们可以直接在测试集上运行评估函数，以查看模型的表现如何：

```python
trainer.train()
score = evaluate_summaries_pegasus(
    dataset_samsum["test"], rouge_metric, trainer.model, tokenizer,
    batch_size=2, column_text="dialogue", column_summary="summary")
```

rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
pd.DataFrame(rouge_dict, index=[f"pegasus"])

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| pegasus | 0.427614 | 0.200571 | 0.340648 | 0.340738 |

我们看到，与未经微调的模型相比，ROUGE 分数有了显著提升。因此，尽管之前的模型也是为摘要任务训练的，但它并未很好地适应新领域。现在，让我们将模型推送到 Hub：

```
trainer.push_to_hub("Training complete!")
```

在下一节中，我们将使用该模型为我们生成一些摘要。

![](img/5a3afccbac19a77dd92544d26c81e0e9_185_0.png)

你也可以在训练循环中评估生成结果：使用 `TrainingArguments` 的扩展 `Seq2SeqTrainingArguments`，并指定 `predict_with_generate=True`。将其传递给专用的 `Trainer`，即 `Seq2SeqTrainer`，后者将使用 `generate()` 函数而非模型的前向传播来创建用于评估的预测。试试看吧！

### 生成对话摘要

观察损失值和 ROUGE 分数，该模型似乎比仅在 CNN/DailyMail 上训练的原始模型有了显著改进。让我们看看在测试集样本上生成的摘要是什么样子：

```
gen_kwargs = {"length_penalty": 0.8, "num_beams":8, "max_length": 128}
sample_text = dataset_samsum["test"][0]["dialogue"]
reference = dataset_samsum["test"][0]["summary"]
pipe = pipeline("summarization", model="transformersbook/pegasus-samsum")

print("Dialogue:")
print(sample_text)
print("\nReference Summary:")
print(reference)
print("\nModel Summary:")
print(pipe(sample_text, **gen_kwargs)[0]["summary_text"])

Dialogue:
Hannah: Hey, do you have Betty's number?
Amanda: Lemme check
Hannah: <file_gif>
Amanda: Sorry, can't find it.
Amanda: Ask Larry
Amanda: He called her last time we were at the park together
Hannah: I don't know him well
Hannah: <file_gif>
Amanda: Don't be shy, he's very nice
Hannah: If you say so..
Hannah: I'd rather you texted him
Amanda: Just text him 😊
Hannah: Urgh.. Alright
Hannah: Bye
Amanda: Bye bye

Reference Summary:
Hannah needs Betty's number but Amanda doesn't have it. She needs to contact Larry.

Model Summary:
Amanda can't find Betty's number. Larry called Betty last time they were at the park together. Hannah wants Amanda to text Larry instead of calling Betty.
```

这看起来更像参考摘要了。模型似乎学会了将对话综合成摘要，而不仅仅是提取段落。现在，最终测试：模型在自定义输入上的表现如何？

```
custom_dialogue = """\nThom: Hi guys, have you heard of transformers?
Lewis: Yes, I used them recently!
Leandro: Indeed, there is a great library by Hugging Face.
Thom: I know, I helped build it ;)
Lewis: Cool, maybe we should write a book about it. What do you think?
Leandro: Great idea, how hard can it be?!
Thom: I am in!
Lewis: Awesome, let's do it together!
"""
print(pipe(custom_dialogue, **gen_kwargs)[0]["summary_text"])
```

Thom、Lewis 和 Leandro 将合著一本关于 transformers 的书。Thom 曾帮助构建了 Hugging Face 的一个库。他们将一起完成这项工作。

自定义对话的生成摘要很有意义。它很好地总结了讨论中的所有人都想一起写这本书，而不仅仅是提取单个句子。例如，它将第三行和第四行综合成了一个逻辑组合。

## 结论

与其他可以归类为分类任务（如情感分析、命名实体识别或问答）的任务相比，文本摘要带来了一些独特的挑战。传统的指标（如准确率）无法反映生成文本的质量。正如我们所看到的，BLEU 和 ROUGE 指标可以更好地评估生成文本；然而，人类判断仍然是最佳的衡量标准。

在使用摘要模型时，一个常见的问题是：当文档文本长度超过模型的上下文长度时，我们该如何进行摘要？遗憾的是，目前还没有单一的策略来解决这个问题，这仍然是一个开放且活跃的研究课题。例如，OpenAI 最近的工作展示了如何通过递归地将摘要应用于长文档并结合人类反馈来扩展摘要能力。⁶

在下一章中，我们将探讨问答，即根据文本段落为问题提供答案的任务。与摘要相比，对于处理长文档或大量文档，问答任务存在良好的策略，我们将向你展示如何将问答扩展到数千个文档。

6 J. Wu et al., “Recursively Summarizing Books with Human Feedback”, (2021).

# 第 7 章
## 问答

无论你是研究人员、分析师还是数据科学家，很可能在某个时刻，你需要在浩如烟海的文档中跋涉，以找到所需的信息。更糟糕的是，Google 和 Bing 不断提醒你，存在更好的搜索方式！例如，如果我们在 Google 上搜索“Marie Curie 何时获得她的第一个诺贝尔奖？”，我们会立即得到正确答案“1903”，如图 7-1 所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_188_0.png)

在这个例子中，Google 首先检索了大约 319,000 个与查询相关的文档，然后执行了额外的处理步骤，以提取包含相应段落和网页的答案片段。不难看出这些答案片段为何有用。例如，如果我们搜索一个更棘手的问题，比如“哪种吉他调弦最好？”，Google 不会提供答案，我们不得不点击搜索引擎返回的某个网页自行查找。¹

这项技术背后的一般方法称为*问答*（QA）。QA 有许多类型，但最常见的是*抽取式* QA，它涉及的问题其答案可以在文档中被识别为一段文本，而文档可以是网页、法律合同或新闻文章。首先检索相关文档，然后从中提取答案的两阶段过程，也是许多现代 QA 系统的基础，包括语义搜索引擎、智能助手和自动化信息提取器。在本章中，我们将应用这一过程来解决电子商务网站面临的一个常见问题：帮助消费者回答特定查询以评估产品。我们将看到，客户评论可以作为 QA 丰富且具有挑战性的信息来源，在此过程中，我们将学习 transformers 如何作为强大的*阅读理解*模型从文本中提取意义。让我们首先详细阐述这个用例。

![](img/5a3afccbac19a77dd92544d26c81e0e9_189_0.png)

本章重点介绍抽取式 QA，但其他形式的 QA 可能更适合你的用例。例如，*社区 QA* 涉及收集用户在 [Stack Overflow](https://stackoverflow.com/) 等论坛上生成的问答对，然后使用语义相似性搜索来找到与新问题最匹配的答案。还有*长文本 QA*，旨在为开放式问题（如“天空为什么是蓝色的？”）生成复杂的段落长度答案。值得注意的是，也可以对表格进行 QA，像 [TAPAS](https://github.com/google-research/tapas) 这样的 transformer 模型甚至可以执行聚合操作来产生最终答案！

### 构建基于评论的 QA 系统

如果你曾经在网上购买过产品，你很可能依赖客户评论来帮助你做出决定。这些评论通常可以帮助回答一些具体问题，比如“这把吉他附带背带吗？”或“我可以在晚上使用这个相机吗？”，这些问题可能仅从产品描述中很难回答。然而，热门产品可能有数百到数千条评论，因此找到一条相关的评论可能非常耗时。一个替代方案是在社区 QA 上发布你的问题

¹ 尽管在这个特定情况下，大家都认为 Drop C 是最好的吉他调弦。

#### 数据集

为了构建我们的问答系统，我们将使用 SubjQA 数据集，² 该数据集包含超过 10,000 条关于六个领域（TripAdvisor、餐厅、电影、书籍、电子产品和杂货）产品和服务的英文客户评论。如图 7-2 所示，每条评论都关联一个问题，该问题可以使用评论中的一个或多个句子来回答。³

![](img/5a3afccbac19a77dd92544d26c81e0e9_190_0.png)

该数据集有趣之处在于，大多数问题和答案都是*主观的*；也就是说，它们取决于用户的个人经验。图 7-2 中的示例说明了为什么这一特性使得该任务可能比寻找事实性问题（如“英国的货币是什么？”）的答案更困难。首先，查询是关于“质量差”的，这是主观的，取决于用户对质量的定义。其次，查询的重要部分根本没有出现在评论中，这意味着无法通过关键词搜索或改写输入问题等捷径来回答。这些特性使得 SubjQA 成为一个现实的数据集，可用于评估我们基于评论的问答模型，因为如图 7-2 所示的用户生成内容类似于我们在实际场景中可能遇到的情况。

![](img/5a3afccbac19a77dd92544d26c81e0e9_191_0.png)

问答系统通常根据其响应查询时可访问数据的*领域*进行分类。*封闭领域*问答处理关于狭窄主题（例如，单个产品类别）的问题，而*开放领域*问答处理关于几乎所有内容（例如，亚马逊的整个产品目录）的问题。通常，封闭领域问答涉及搜索的文档比开放领域情况要少。

首先，让我们从 [Hugging Face Hub](https://huggingface.co/) 下载数据集。就像我们在第 4 章所做的那样，我们可以使用 `get_dataset_config_names()` 函数来找出哪些子集可用：

```python
from datasets import get_dataset_config_names

domains = get_dataset_config_names("subjqa")
domains
```

```
['books', 'electronics', 'grocery', 'movies', 'restaurants', 'tripadvisor']
```

对于我们的用例，我们将专注于为电子产品领域构建问答系统。要下载电子产品子集，我们只需将此值传递给 `load_dataset()` 函数的 `name` 参数：

```python
from datasets import load_dataset

subjqa = load_dataset("subjqa", name="electronics")
```

与 Hub 上的其他问答数据集一样，SubjQA 将每个问题的答案存储为嵌套字典。例如，如果我们检查 `answers` 列中的一行：

```python
print(subjqa["train"]["answers"][1])
```

```
{'text': ['Bass is weak as expected', 'Bass is weak as expected, even with EQ adjusted up'], 'answer_start': [1302, 1302], 'answer_subj_level': [1, 1], 'ans_subj_score': [0.5083333253860474, 0.5083333253860474], 'is_ans_subjective': [True, True]}
```

我们可以看到答案存储在 `text` 字段中，而起始字符索引则在 `answer_start` 中提供。为了更轻松地探索数据集，我们将使用 `flatten()` 方法展平这些嵌套列，并将每个分割转换为 Pandas DataFrame，如下所示：

```python
import pandas as pd

dfs = {split: dset.to_pandas() for split, dset in subjqa.flatten().items()}

for split, df in dfs.items():
    print(f"Number of questions in {split}: {df['id'].nunique()}")
```

```
Number of questions in train: 1295
Number of questions in test: 358
Number of questions in validation: 255
```

请注意，该数据集相对较小，总共只有 1,908 个样本。这模拟了现实世界的场景，因为让领域专家标注抽取式问答数据集既费力又昂贵。例如，用于法律合同抽取式问答的 CUAD 数据集，考虑到标注其 13,000 个样本所需的法律专业知识，估计价值 200 万美元！⁴

SubjQA 数据集中有相当多的列，但构建我们的问答系统最有趣的列如表 7-1 所示。

表 7-1. SubjQA 数据集中的列名及其描述

| 列名 | 描述 |
|---|---|
| title | 与每个产品关联的亚马逊标准识别号（ASIN） |
| question | 问题 |
| answers.answer_text | 标注者标记的评论中的文本片段 |
| answers.answer_start | 答案片段的起始字符索引 |
| context | 客户评论 |

让我们专注于这些列，并查看一些训练样本。我们可以使用 `sample()` 方法选择一个随机样本：

```python
qa_cols = ["title", "question", "answers.text",
           "answers.answer_start", "context"]
sample_df = dfs["train"][qa_cols].sample(2, random_state=7)
sample_df
```

| title | question | answers.text | answers.answer_start | context |
|---|---|---|---|---|
| B005DKZTMG | Does the keyboard lightweight? | [this keyboard is compact] | [215] | I really like this keyboard. I give it 4 stars because it doesn't have a CAPS LOCK key so I never know if my caps are on. But for the price, it really suffices as a wireless keyboard. I have very large hands and this keyboard is compact, but I have no complaints. |
| B00AAIPT76 | How is the battery? | [] | [] | I bought this after the first spare gopro battery I bought wouldn't hold a charge. I have very realistic expectations of this sort of product, I am skeptical of amazing stories of charge time and battery life but I do expect the batteries to hold a charge for a couple of weeks at least and for the charger to work like a charger. In this I was not disappointed. I am a river rafter and found that the gopro burns through power in a hurry so this purchase solved that issue. the batteries held a charge, on shorter trips the extra two batteries were enough and on longer trips I could use my friends JOOS Orange to recharge them. I just bought a newrent xtreme powerpak and expect to be able to charge these with that so I will not run out of power again. |

从这些例子中我们可以得出几点观察。首先，问题在语法上并不正确，这在电子商务网站的常见问题解答部分相当常见。其次，空的 `answers.text` 条目表示“无法回答”的问题，其答案无法在评论中找到。最后，我们可以使用答案片段的起始索引和长度来切出评论中对应答案的文本片段：

```python
start_idx = sample_df["answers.answer_start"].iloc[0][0]
end_idx = start_idx + len(sample_df["answers.text"].iloc[0][0])
sample_df["context"].iloc[0][start_idx:end_idx]
```

```
'this keyboard is compact'
```

接下来，让我们通过统计以几个常见起始词开头的问题，来了解训练集中有哪些类型的问题：

```python
counts = {}
question_types = ["What", "How", "Is", "Does", "Do", "Was", "Where", "Why"]

for q in question_types:
    counts[q] = dfs["train"]["question"].str.startswith(q).value_counts()[True]

pd.Series(counts).sort_values().plot.barh()
plt.title("Frequency of Question Types")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_194_0.png)

我们可以看到，以“How”、“What”和“Is”开头的问题是最常见的，所以让我们看一些例子：

```python
for question_type in ["How", "What", "Is"]:
    for question in (
        dfs["train"][dfs["train"].question.str.startswith(question_type)]
        .sample(n=3, random_state=42)['question']):
        print(question)
```

```
How is the camera?
How do you like the control?
How fast is the charger?
What is direction?
What is the quality of the construction of the bag?
What is your impression of the product?
Is this how zoom works?
Is sound clear?
Is it a wireless keyboard?
```

> 斯坦福问答数据集
> SubjQA 的（问题，评论，[答案句子]）格式在抽取式问答数据集中很常用，最早由斯坦福问答数据集（SQuAD）开创。这是一个著名的数据集，经常用于测试机器阅读一段文本并回答相关问题的能力。该数据集是通过从维基百科中抽取数百篇英文文章，将每篇文章划分为段落，然后让众包工作者生成一组问题而创建的。

² J. Bjerva 等人，“SubjQA: A Dataset for Subjectivity and Review Comprehension”，(2020)。
³ 正如我们很快将看到的，还有一些*无法回答*的问题，旨在产生更健壮的模型。
⁴ D. Hendrycks 等人，“CUAD: An Expert-Annotated NLP Dataset for Legal Contract Review”，(2021)。

以及每个段落的答案。在SQuAD的第一版中，每个问题的答案都保证存在于对应的段落中。但不久之后，序列模型在提取包含答案的正确文本片段方面开始超越人类。为了增加任务难度，SQuAD 2.0通过在SQuAD 1.1的基础上增加一组与给定段落相关但无法仅从文本中回答的对抗性问题而创建。⁶ 截至本书撰写时的最新技术如图7-3所示，自2019年以来的大多数模型都超越了人类表现。

![](img/5a3afccbac19a77dd92544d26c81e0e9_195_0.png)

图7-3. SQuAD 2.0基准测试的进展（图片来自Papers with Code）

然而，这种超人表现似乎并未反映真正的阅读理解能力，因为对“无法回答”问题的答案通常可以通过段落中的模式（如反义词）来识别。为了解决这些问题，谷歌发布了自然问题（NQ）数据集，⁷ 其中包含从谷歌搜索用户那里获取的事实性问题。NQ中的答案比SQuAD中的长得多，并提出了更具挑战性的基准。

既然我们已经对数据集进行了一些探索，让我们深入了解transformers如何从文本中提取答案。

> 6 P. Rajpurkar, R. Jia, and P. Liang, "Know What You Don't Know: Unanswerable Questions for SQuAD", (2018).

7 T. Kwiatkowski et al., "Natural Questions: A Benchmark for Question Answering Research," *Transactions of the Association for Computational Linguistics* 7 (March 2019): 452–466, http://dx.doi.org/10.1162/tacl_a_00276.

#### 从文本中提取答案

我们的问答系统首先需要找到一种方法，将潜在答案识别为客户评论中的文本片段。例如，如果我们有一个问题“它防水吗？”，而评论段落是“这款手表在30米深度下防水”，那么模型应该输出“在30米深度下防水”。为此，我们需要理解如何：

- 构建监督学习问题。
- 为问答任务对文本进行分词和编码。
- 处理超过模型最大上下文长度的长段落。

让我们首先看看如何构建这个问题。

#### 片段分类

从文本中提取答案最常见的方法是将问题构建为*片段分类*任务，其中答案片段的起始和结束标记作为模型需要预测的标签。这个过程如图7-4所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_196_0.png)

由于我们的训练集相对较小，只有1,295个样本，一个好的策略是从已经在大规模问答数据集（如SQuAD）上微调过的语言模型开始。通常，这些模型具有强大的阅读理解能力，可以作为构建更精确系统的良好基线。这与前面章节中采用的方法有些不同，我们通常从预训练模型开始，然后自己微调特定任务的头部。例如，在第2章中，我们必须微调分类头部，因为类别数量与手头的数据集相关。对于抽取式问答，我们实际上可以从一个微调过的模型开始，因为标签的结构在不同数据集之间保持不变。

您可以通过导航到Hugging Face Hub并在Models选项卡中搜索“squad”来找到抽取式问答模型的列表（图7-5）。

![](img/5a3afccbac19a77dd92544d26c81e0e9_197_0.png)

图7-5. Hugging Face Hub上的一些抽取式问答模型

如您所见，在撰写本文时，有超过350个问答模型可供选择——那么您应该选择哪一个呢？通常，答案取决于各种因素，例如您的语料库是单语还是多语言，以及在生产环境中运行模型的约束条件。表7-2列出了一些提供良好基础的模型。

表7-2. 在SQuAD 2.0上微调的基线transformer模型

| Transformer | 描述 | 参数数量 | SQuAD 2.0上的F1分数 |
| :--- | :--- | :--- | :--- |
| MiniLM | BERT-base的蒸馏版本，保留99%的性能，同时速度快一倍 | 66M | 79.5 |
| RoBERTa-base | RoBERTa模型比其BERT对应模型性能更好，可以使用单个GPU在大多数问答数据集上进行微调 | 125M | 83.0 |
| ALBERT-XXL | 在SQuAD 2.0上达到最先进的性能，但计算密集且难以部署 | 235M | 88.1 |
| XLM-RoBERTa-large | 支持100种语言的多语言模型，具有强大的零样本性能 | 570M | 83.8 |

出于本章的目的，我们将使用一个微调过的MiniLM模型，因为它训练速度快，可以让我们快速迭代我们将要探索的技术。⁸ 与往常一样，我们需要的第一件事是一个分词器来编码我们的文本，所以让我们看看这在问答任务中是如何工作的。

#### 为问答任务对文本进行分词

为了编码我们的文本，我们将像往常一样从[Hugging Face Hub](https://huggingface.co/)加载MiniLM模型检查点：

```python
from transformers import AutoTokenizer

model_ckpt = "deepset/minilm-uncased-squad2"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
```

为了查看模型的实际效果，让我们首先尝试从一段简短的文本中提取答案。在抽取式问答任务中，输入以（问题，上下文）对的形式提供，因此我们将它们都传递给分词器，如下所示：

```python
question = "How much music can this hold?"
context = """An MP3 is about 1 MB/minute, so about 6000 hours depending on \nfile size."""
inputs = tokenizer(question, context, return_tensors="pt")
```

这里我们返回了PyTorch Tensor对象，因为我们需要它们来运行模型的前向传播。如果我们查看分词后的输入作为表格：

| input_ids | 101 | 2129 | 2172 | 2189 | 2064 | 2023 | ... | 5834 | 2006 | 5371 | 2946 | 1012 | 102 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| token_type_ids | 0 | 0 | 0 | 0 | 0 | 0 | ... | 1 | 1 | 1 | 1 | 1 | 1 |
| attention_mask | 1 | 1 | 1 | 1 | 1 | 1 | ... | 1 | 1 | 1 | 1 | 1 | 1 |

我们可以看到熟悉的`input_ids`和`attention_mask`张量，而`token_type_ids`张量指示输入的哪部分对应于问题和上下文（0表示问题标记，1表示上下文标记）。⁹

为了理解分词器如何为问答任务格式化输入，让我们解码`input_ids`张量：

```python
print(tokenizer.decode(inputs["input_ids"][0]))
```

8 W. Wang et al., "MINILM: Deep Self-Attention Distillation for Task-Agnostic Compression of Pre-Trained Transformers", (2020).

9 请注意，并非所有transformer模型都存在`token_type_ids`。在像MiniLM这样的BERT类模型中，`token_type_ids`在预训练期间也用于包含下一句预测任务。

[CLS] how much music can this hold? [SEP] an mp3 is about 1 mb / minute, so about 6000 hours depending on file size. [SEP]

我们看到，对于每个问答示例，输入采用以下格式：

[CLS] 问题标记 [SEP] 上下文标记 [SEP]

其中第一个[SEP]标记的位置由token_type_ids确定。现在我们的文本已经分词，我们只需要实例化一个带有问答头部的模型，并将输入通过前向传播：

```python
import torch
from transformers import AutoModelForQuestionAnswering

model = AutoModelForQuestionAnswering.from_pretrained(model_ckpt)

with torch.no_grad():
    outputs = model(**inputs)
print(outputs)
```

```
QuestionAnsweringModelOutput(loss=None, start_logits=tensor([[-0.9862, -4.7750,
        -5.4025, -5.2378, -5.2863, -5.5117, -4.9819, -6.1880,
        -0.9862,  0.2596, -0.2144, -1.7136,  3.7806,  4.8561, -1.0546, -3.9097,
        -1.7374, -4.5944, -1.4278,  3.9949,  5.0390, -0.2018, -3.0193, -4.8549,
        -2.3107, -3.5110, -3.5713, -0.9862]]), end_logits=tensor([[-0.9623,
        -5.4733, -5.0326, -5.1639, -5.4278, -5.5151, -5.1749, -4.6233,
        -0.9623, -3.7855, -0.8715, -3.7745, -3.0161, -1.1780,  0.1758, -2.7365,
         4.8934,  0.3046, -3.1761, -3.2762,  0.8937,  5.6606, -0.3623, -4.9554,
        -3.2531, -0.0914,  1.6211, -0.9623]]), hidden_states=None,
attentions=None)
```

这里我们可以看到，我们得到了一个QuestionAnsweringModelOutput对象作为问答头部的输出。如图7-4所示，问答头部对应于一个线性层，它接收编码器的隐藏状态并计算起始和结束片段的logits。¹⁰ 这意味着我们将问答视为一种标记分类形式，类似于我们在第4章中遇到的命名实体识别。要将输出转换为答案片段，我们首先需要获取起始和结束标记的logits：

```python
start_logits = outputs.start_logits
end_logits = outputs.end_logits
```

如果我们比较这些logits与输入ID的形状：

```python
print(f"Input IDs shape: {inputs.input_ids.size()}")
print(f"Start logits shape: {start_logits.size()}")
print(f"End logits shape: {end_logits.size()}")
```

10 有关如何提取这些隐藏状态的详细信息，请参见第2章。

输入ID形状：torch.Size([1, 28])
起始logits形状：torch.Size([1, 28])
结束logits形状：torch.Size([1, 28])

我们看到每个输入token都关联着两个logits（一个起始，一个结束）。如图7-6所示，更大、更正的logits对应着更可能的起始和结束token候选。在这个例子中，我们可以看到模型将最高的起始token logits分配给了数字“1”和“6000”，这很合理，因为我们的问题是关于一个数量的。同样，我们看到具有最高logits的结束token是“minute”和“hours”。

![](img/5a3afccbac19a77dd92544d26c81e0e9_200_0.png)

图7-6. 起始和结束token的预测logits；得分最高的token以橙色显示

为了得到最终答案，我们可以计算起始和结束token logits的argmax，然后从输入中切片出对应的文本片段。以下代码执行这些步骤并解码结果，以便我们可以打印出结果文本：

```python
import torch

start_idx = torch.argmax(start_logits)
end_idx = torch.argmax(end_logits) + 1
answer_span = inputs["input_ids"][0][start_idx:end_idx]
answer = tokenizer.decode(answer_span)
print(f"Question: {question}")
print(f"Answer: {answer}")
```

Question: How much music can this hold?
Answer: 6000 hours

太好了，成功了！在🤗 Transformers中，所有这些预处理和后处理步骤都方便地封装在一个专用的pipeline中。我们可以通过传递我们的tokenizer和微调后的模型来实例化该pipeline，如下所示：

```python
from transformers import pipeline

pipe = pipeline("question-answering", model=model, tokenizer=tokenizer)
pipe(question=question, context=context, topk=3)
```

```python
[{'score': 0.26516005396842957,
  'start': 38,
  'end': 48,
  'answer': '6000 hours'},
 {'score': 0.2208300083875656,
  'start': 16,
  'end': 48,
  'answer': '1 MB/minute, so about 6000 hours'},
 {'score': 0.10253632068634033,
  'start': 16,
  'end': 27,
  'answer': '1 MB/minute'}]
```

除了答案，pipeline还在score字段中返回模型的概率估计（通过对logits进行softmax计算得出）。当我们想在单个上下文中比较多个答案时，这非常方便。我们还展示了可以通过指定topk参数让模型预测多个答案。有时，可能存在无法回答的问题，例如SubjQA中的空answers.answer_start示例。在这些情况下，模型会为[CLS] token分配较高的起始和结束分数，而pipeline会将此输出映射为空字符串：

```python
pipe(question="Why is there no data?", context=context,
     handle_impossible_answer=True)
```

```python
{'score': 0.9068416357040405, 'start': 0, 'end': 0, 'answer': ''}
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_201_0.png)

在我们的简单示例中，我们通过取相应logits的argmax来获得起始和结束索引。然而，这种启发式方法可能会选择属于问题而非上下文的token，从而产生超出范围的答案。在实践中，pipeline会计算起始和结束索引的最佳组合，同时考虑各种约束条件，例如必须在范围内、起始索引必须在结束索引之前等等。

#### 处理长段落

阅读理解模型面临的一个微妙之处在于，上下文通常包含的token数量超过了模型的最大序列长度（通常最多几百个token）。如图7-7所示，SubjQA训练集中有相当一部分问题-上下文对无法放入MiniLM的512个token上下文窗口中。

![](img/5a3afccbac19a77dd92544d26c81e0e9_202_0.png)

图7-7. SubjQA训练集中每个问题-上下文对的token分布

对于其他任务，如文本分类，我们只需截断长文本，假设[CLS] token的嵌入中包含了足够的信息来生成准确的预测。然而，对于问答任务，这种策略是有问题的，因为问题的答案可能位于上下文的末尾，因此会被截断移除。如图7-8所示，处理此问题的标准方法是在输入上应用滑动窗口，其中每个窗口包含一段适合模型上下文的token序列。

![](img/5a3afccbac19a77dd92544d26c81e0e9_203_0.png)

图7-8. 滑动窗口如何为长文档创建多个问题-上下文对——第一个条对应问题，第二个条是每个窗口捕获的上下文

在🤗 Transformers中，我们可以在tokenizer中设置`return_overflowing_tokens=True`来启用滑动窗口。滑动窗口的大小由`max_seq_length`参数控制，步幅的大小由`doc_stride`控制。让我们从训练集中获取第一个示例，并定义一个小窗口来说明其工作原理：

```python
example = dfs["train"].iloc[0][["question", "context"]]
tokenized_example = tokenizer(example["question"], example["context"],
                              return_overflowing_tokens=True, max_length=100,
                              stride=25)
```

在这种情况下，我们现在得到一个`input_ids`列表，每个窗口一个。让我们检查每个窗口中的token数量：

```python
for idx, window in enumerate(tokenized_example["input_ids"]):
    print(f"Window #{idx} has {len(window)} tokens")
```

```
Window #0 has 100 tokens
Window #1 has 88 tokens
```

最后，我们可以通过解码输入来查看两个窗口重叠的位置：

```python
for window in tokenized_example["input_ids"]:
    print(f"{tokenizer.decode(window)} \n")
```

[CLS] how is the bass? [SEP] i have had koss headphones in the past, pro 4aa and qz - 99. the koss portapro is portable and has great bass response. the work great with my android phone and can be " rolled up " to be carried in my motorcycle jacket or computer bag without getting crunched. they are very light and don't feel heavy or bear down on your ears even after listening to music with them on all day. the sound is [SEP]

[CLS] how is the bass? [SEP] and don't feel heavy or bear down on your ears even after listening to music with them on all day. the sound is night and day better than any ear - bud could be and are almost as good as the pro 4aa. they are " open air " headphones so you cannot match the bass to the sealed types, but it comes close. for $ 32, you cannot go wrong. [SEP]

现在我们对问答模型如何从文本中提取答案有了一些直观的理解，让我们来看看构建端到端问答管道所需的其他组件。

### 使用Haystack构建问答管道

在我们简单的答案提取示例中，我们同时向模型提供了问题和上下文。然而，在现实中，我们系统的用户只会提供关于产品的问题，因此我们需要某种方法从语料库的所有评论中选择相关的段落。一种方法是将给定产品的所有评论连接起来，作为一个长上下文输入给模型。虽然简单，但这种方法的缺点是上下文可能变得非常长，从而为用户的查询引入不可接受的延迟。例如，假设平均每个产品有30条评论，每条评论处理需要100毫秒。如果我们需要处理所有评论才能得到答案，这将导致每个用户查询平均延迟3秒——对于电子商务网站来说太长了！

为了解决这个问题，现代问答系统通常基于*检索器-阅读器*架构，它有两个主要组件：

*检索器*
负责为给定查询检索相关文档。检索器通常分为*稀疏*或*密集*两类。稀疏检索器使用词频将每个文档和查询表示为稀疏向量。¹¹ 然后通过计算向量的内积来确定查询和文档的相关性。另一方面，密集检索器使用像transformers这样的编码器将查询和文档表示为上下文化嵌入（即密集向量）。这些嵌入编码了语义意义，允许密集检索器通过理解查询内容来提高搜索准确性。

*阅读器*
负责从检索器提供的文档中提取答案。阅读器通常是一个阅读理解模型，尽管在本章末尾我们将看到能够生成自由形式答案的模型示例。

¹¹ 如果一个向量的大部分元素为零，则该向量是稀疏的。

如图7-9所示，还可以有其他组件对检索器获取的文档或阅读器提取的答案进行后处理。例如，检索到的文档可能需要重新排序，以消除可能混淆阅读器的噪声或无关内容。同样，当正确答案来自长文档中的多个段落时，通常也需要对阅读器的答案进行后处理。

![](img/5a3afccbac19a77dd92544d26c81e0e9_205_0.png)

为了构建我们的问答系统，我们将使用由专注于自然语言处理的德国公司deepset开发的Haystack库。Haystack基于检索器-阅读器架构，抽象了构建这些系统所涉及的大部分复杂性，并与🤗 Transformers紧密集成。

除了检索器和阅读器之外，使用Haystack构建问答管道时还涉及另外两个组件：

- **文档存储**
  一个面向文档的数据库，用于存储文档和元数据，这些文档和元数据在查询时提供给检索器
- **管道**
  将问答系统的所有组件组合在一起，以实现自定义查询流程、合并来自多个检索器的文档等

在本节中，我们将探讨如何使用这些组件快速构建一个原型问答管道。稍后，我们将研究如何改进其性能。

![](img/5a3afccbac19a77dd92544d26c81e0e9_206_0.png)

本章是使用Haystack库的0.9.0版本编写的。在0.10.0版本中，管道和评估API经过重新设计，以便更容易检查检索器或阅读器是否影响了性能。要查看本章代码在新API下的样子，请查看GitHub仓库。

#### 初始化文档存储

在Haystack中，有多种文档存储可供选择，每种存储都可以与一组专用的检索器配对。表7-3展示了这一点，其中显示了每种可用文档存储与稀疏（TF-IDF、BM25）和密集（Embedding、DPR）检索器的兼容性。我们将在本章后面解释所有这些缩写词的含义。

表7-3. Haystack检索器与文档存储的兼容性

| | 内存中 | Elasticsearch | FAISS | Milvus |
|---|---|---|---|---|
| TF-IDF | 是 | 是 | 否 | 否 |
| BM25 | 否 | 是 | 否 | 否 |
| Embedding | 是 | 是 | 是 | 是 |
| DPR | 是 | 是 | 是 | 是 |

由于我们将在本章中同时探索稀疏和密集检索器，我们将使用与两种检索器类型都兼容的ElasticsearchDocumentStore。Elasticsearch是一个搜索引擎，能够处理多种数据类型，包括文本、数值、地理空间、结构化和非结构化数据。它存储海量数据并通过全文搜索功能快速过滤数据的能力，使其特别适合开发问答系统。它还有一个优势，即作为基础设施分析的行业标准，因此您的公司很可能已经有一个可以使用的集群。

要初始化文档存储，我们首先需要下载并安装Elasticsearch。按照Elasticsearch的指南¹²，我们可以使用wget获取适用于Linux的最新版本，并使用tar shell命令解压：

```
url = """https://artifacts.elastic.co/downloads/elasticsearch/\nelasticsearch-7.9.2-linux-x86_64.tar.gz"""
!wget -nc -q {url}
!tar -xzf elasticsearch-7.9.2-linux-x86_64.tar.gz
```

接下来，我们需要启动Elasticsearch服务器。由于我们将在本书的所有代码都在Jupyter notebooks中运行，因此我们需要使用Python的Popen()函数来生成一个新进程。同时，让我们也使用chown shell命令在后台运行子进程：

```
import os
from subprocess import Popen, PIPE, STDOUT

# Run Elasticsearch as a background process
!chown -R daemon:daemon elasticsearch-7.9.2
es_server = Popen(args=['elasticsearch-7.9.2/bin/elasticsearch'],
                  stdout=PIPE, stderr=STDOUT, preexec_fn=lambda: os.setuid(1))
# Wait until Elasticsearch has started
!sleep 30
```

在Popen()函数中，args指定了我们希望执行的程序，而stdout=PIPE为标准输出创建了一个新管道，stderr=STDOUT将错误收集到同一个管道中。preexec_fn参数指定了我们希望使用的子进程的ID。默认情况下，Elasticsearch在本地端口9200上运行，因此我们可以通过向localhost发送HTTP请求来测试连接：

```
!curl -X GET "localhost:9200/?pretty"
{
  "name" : "96938eeee37cd",
  "cluster_name" : "docker-cluster",
  "cluster_uuid" : "ABGDdvbbRWmMb9Umz79HbA",
  "version" : {
    "number" : "7.9.2",
    "build_flavor" : "default",
    "build_type" : "docker",
    "build_hash" : "d34da0ea4a966c4e49417f2da2f244e3e97b4e6e",
    "build_date" : "2020-09-23T00:45:33.626720Z",
    "build_snapshot" : false,
    "lucene_version" : "8.6.2",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

现在我们的Elasticsearch服务器已经启动并运行，接下来要做的是实例化文档存储：

```
from haystack.document_store.elasticsearch import ElasticsearchDocumentStore

# Return the document embedding for later use with dense retriever
document_store = ElasticsearchDocumentStore(return_embedding=True)
```

默认情况下，ElasticsearchDocumentStore在Elasticsearch上创建两个索引：一个名为document，用于（您猜对了）存储文档；另一个名为label，用于存储标注的答案片段。目前，我们将只用SubjQA评论填充document索引，Haystack的文档存储期望一个包含text和meta键的字典列表，如下所示：

```
{
    "text": "<the-context>",
    "meta": {
        "field_01": "<additional-metadata>",
        "field_02": "<additional-metadata>",
        ...
    }
}
```

meta中的字段可用于在检索期间应用过滤器。就我们的目的而言，我们将包含SubjQA的item_id和q_review_id列，以便我们可以按产品和问题ID进行过滤，以及相应的训练集划分。然后，我们可以遍历每个DataFrame中的示例，并使用write_documents()方法将它们添加到索引中，如下所示：

```
for split, df in dfs.items():
    # Exclude duplicate reviews
    docs = [{"text": row["context"],
             "meta":{"item_id": row["title"], "question_id": row["id"],
                     "split": split}}
            for _,row in df.drop_duplicates(subset="context").iterrows()]
    document_store.write_documents(docs, index="document")

print(f"Loaded {document_store.get_document_count()} documents")
Loaded 1615 documents
```

太好了，我们已经将所有评论加载到索引中了！要搜索索引，我们需要一个检索器，所以让我们看看如何为Elasticsearch初始化一个检索器。

#### 初始化检索器

Elasticsearch文档存储可以与任何Haystack检索器配对，因此让我们从使用基于BM25（"Best Match 25"的缩写）的稀疏检索器开始。BM25是经典词频-逆文档频率（TF-IDF）算法的改进版本，它将问题和上下文表示为稀疏向量，可以在Elasticsearch上高效搜索。BM25分数衡量匹配文本与搜索查询的相关程度，并通过快速饱和TF值并归一化文档长度来改进TF-IDF，从而更倾向于短文档而非长文档。¹³

¹³ 有关使用TF-IDF和BM25进行文档评分的深入解释，请参阅D. Jurafsky和J.H. Martin的《语音与语言处理》第3版（Prentice Hall）第23章。

在Haystack中，BM25检索器默认在ElasticsearchRetriever中使用，因此让我们通过指定我们希望搜索的文档存储来初始化这个类：

```
from haystack.retriever.sparse import ElasticsearchRetriever

es_retriever = ElasticsearchRetriever(document_store=document_store)
```

接下来，让我们看看训练集中一个简单电子产品的查询。对于像我们这样的基于评论的问答系统，将查询限制在单个产品上很重要，否则检索器会检索与用户查询无关的产品评论。例如，询问“相机质量好吗？”而没有产品过滤器可能会返回关于手机的评论，而用户可能是在询问特定的笔记本电脑摄像头。我们数据集中的ASIN值本身有点晦涩，但我们可以使用在线工具如*amazon ASIN*或简单地将`item_id`的值附加到`www.amazon.com/dp/` URL来破译它们。以下项目ID对应于亚马逊的Fire平板电脑之一，因此让我们使用检索器的`retrieve()`方法来询问它是否适合阅读：

```
item_id = "B0074BW614"
query = "Is it good for reading?"
retrieved_docs = es_retriever.retrieve(
    query=query, top_k=3, filters={"item_id":[item_id], "split":["train"]})
```

这里我们通过`top_k`参数指定了要返回的文档数量，并对我们文档meta字段中包含的`item_id`和`split`键应用了过滤器。`retrieved_docs`的每个元素都是一个Haystack Document对象，用于表示文档，并包含检索器的查询分数以及其他元数据。让我们看看其中一个检索到的文档：

```
print(retrieved_docs[0])
{'text': 'This is a gift to myself.  I have been a kindle user for 4 years and this is my third one.  I never thought I would want a fire for I mainly use it for book reading.  I decided to try the fire for when I travel I take my laptop, my phone and my iPod classic.  I love my iPod but watching movies on the plane with it can be challenging because it is so small. Laptops battery life is not as good as the Kindle.  So the Fire combines for me what I needed all three to do. So far so good.', 'score': 6.243799, 'probability': 0.6857824513476455, 'question': None, 'meta': {'item_id': 'B0074BW614', 'question_id': '868e311275e26dbafe5af70774a300f3', 'split': 'train'}, 'embedding': None, 'id': '252e83e25d52df7311d597dc89eef9f6'}
```

除了文档的文本，我们还可以看到Elasticsearch计算的其与查询的相关性分数（分数越高表示匹配度越好）。在底层，Elasticsearch依赖*Lucene*进行索引和搜索，因此默认情况下它使用Lucene的*实用评分函数*。您可以在*Elasticsearch文档*中找到评分函数背后的详细信息，但简而言之，它首先通过应用布尔测试（文档是否匹配查询？）来过滤候选文档，然后应用一个基于将文档和查询都表示为向量的相似度度量。

既然我们有了检索相关文档的方法，接下来需要的是从这些文档中提取答案的方法。这就是阅读器的作用，所以让我们看看如何在 Haystack 中加载我们的 MiniLM 模型。

#### 初始化阅读器

在 Haystack 中，有两种类型的阅读器可用于从给定上下文中提取答案：

- **FARMReader**：基于 deepset 的 *FARM 框架*，用于微调和部署 Transformer 模型。兼容使用 🤗 Transformers 训练的模型，并且可以直接从 Hugging Face Hub 加载模型。
- **TransformersReader**：基于 🤗 Transformers 的 QA 管道。仅适用于运行推理。

尽管两种阅读器处理模型权重的方式相同，但在将预测转换为答案的方式上存在一些差异：

- 在 🤗 Transformers 中，QA 管道在每个段落内使用 softmax 对起始和结束逻辑值进行归一化。这意味着只有比较从同一段落中提取的答案分数才有意义，因为概率总和为 1。例如，一个段落中 0.9 的答案分数不一定比另一个段落中 0.8 的分数更好。在 FARM 中，逻辑值未归一化，因此更容易比较跨段落的答案。
- TransformersReader 有时会预测相同的答案两次，但分数不同。如果答案跨越两个重叠的窗口，这在长上下文中可能发生。在 FARM 中，这些重复项会被移除。

由于我们将在本章后面微调阅读器，我们将使用 FARMReader。与 🤗 Transformers 一样，要加载模型，我们只需在 Hugging Face Hub 上指定 MiniLM 检查点以及一些 QA 特定的参数：

```python
from haystack.reader.farm import FARMReader

model_ckpt = "deepset/minilm-uncased-squad2"
max_seq_length, doc_stride = 384, 128
reader = FARMReader(model_name_or_path=model_ckpt, progress_bar=False,
                    max_seq_len=max_seq_length, doc_stride=doc_stride,
                    return_no_answer=True)
```

也可以直接在 🤗 Transformers 中微调阅读理解模型，然后将其加载到 Transformers Reader 中运行推理。有关如何执行微调步骤的详细信息，请参阅 [库的文档](https://huggingface.co/transformers/) 中的问答教程。

在 FARMReader 中，滑动窗口的行为由与分词器相同的 `max_seq_length` 和 `doc_stride` 参数控制。这里我们使用了 MiniLM 论文中的值。为了确认，让我们现在用之前的简单示例测试阅读器：

```python
print(reader.predict_on_texts(question=question, texts=[context], top_k=1))
{'query': 'How much music can this hold?', 'no_ans_gap': 12.648084878921509, 'answers': [{'answer': '6000 hours', 'score': 10.69961929321289, 'probability': 0.3988136053085327, 'context': 'An MP3 is about 1 MB/minute, so about 6000 hours depending on file size.', 'offset_start': 38, 'offset_end': 48, 'offset_start_in_doc': 38, 'offset_end_in_doc': 48, 'document_id': 'e344757014e804eff50faa3ecf1c9c75'}]}
```

很好，阅读器似乎按预期工作——所以接下来，让我们使用 Haystack 的管道之一将所有组件整合在一起。

#### 整合所有组件

Haystack 提供了一个管道抽象，允许我们将检索器、阅读器和其他组件组合成一个图，可以轻松地为每个用例进行定制。还有类似于 🤗 Transformers 中的预定义管道，但专门用于 QA 系统。在我们的案例中，我们感兴趣的是提取答案，因此我们将使用 ExtractiveQAPipeline，它接受单个检索器-阅读器对作为其参数：

```python
from haystack.pipeline import ExtractiveQAPipeline

pipe = ExtractiveQAPipeline(reader, es_retriever)
```

每个管道都有一个 `run()` 方法，用于指定查询流应如何执行。对于 ExtractiveQAPipeline，我们只需要传递查询、使用 `top_k_retriever` 检索的文档数量，以及使用 `top_k_reader` 从这些文档中提取的答案数量。在我们的案例中，我们还需要指定一个对项目 ID 的过滤器，这可以使用 `filters` 参数来完成，就像我们之前对检索器所做的那样。让我们再次使用关于 Amazon Fire 平板电脑的问题运行一个简单的示例，但这次返回提取的答案：

```python
n_answers = 3
preds = pipe.run(query=query, top_k_retriever=3, top_k_reader=n_answers,
                  filters={"item_id": [item_id], "split":["train"]})

print(f"Question: {preds['query']} \n")
for idx in range(n_answers):
    print(f"Answer {idx+1}: {preds['answers'][idx]['answer']}")
    print(f"Review snippet: ...{preds['answers'][idx]['context']}...")
    print("\n\n")
```

问题：它适合阅读吗？

答案 1：我主要用它来阅读书籍
评论片段：... 这是我的第三个。我从未想过我会想要一个 Fire，因为我主要用它来阅读书籍。我决定尝试 Fire，因为当我旅行时，我会带上我的 la...

答案 2：与 Kindle 相比，更大的屏幕使阅读更容易
评论片段：... 足够轻，我可以拿着它阅读，但与 Kindle 相比，更大的屏幕使阅读更容易。我喜欢它的颜色，这是我从未想过的...

答案 3：在没有光线时，它非常适合阅读书籍
评论片段：... 对她的上瘾了！我们的儿子非常喜欢它，在没有光线时，它非常适合阅读书籍。音效惊人，但我建议使用好的耳机...

很好，我们现在有了一个针对 Amazon 产品评论的端到端 QA 系统！这是一个好的开始，但请注意，第二个和第三个答案更接近问题实际所问的内容。为了做得更好，我们需要一些指标来量化检索器和阅读器的性能。接下来我们将看看这一点。

### 改进我们的 QA 管道

尽管最近关于 QA 的大部分研究都集中在改进阅读理解模型上，但在实践中，如果检索器一开始找不到相关文档，那么你的阅读器有多好都无关紧要！特别是，检索器为整个 QA 系统的性能设定了上限，因此确保它做得很好很重要。考虑到这一点，让我们首先介绍一些常见的指标来评估检索器，以便我们可以比较稀疏和密集表示的性能。

#### 评估检索器

评估检索器的一个常见指标是 *召回率*，它衡量检索到的所有相关文档的比例。在此上下文中，“相关”仅指答案是否存在于文本段落中，因此给定一组问题，我们可以通过计算答案出现在检索器返回的前 *k* 个文档中的次数来计算召回率。

在 Haystack 中，有两种评估检索器的方法：

- 使用检索器内置的 eval() 方法。这可以用于开放域和封闭域 QA，但不适用于像 SubjQA 这样的数据集，其中每个文档与单个产品配对，并且我们需要为每个查询按产品 ID 进行过滤。
- 构建一个自定义管道，将检索器与 EvalRetriever 类组合在一起。这可以实现自定义指标和查询流。

与召回率互补的一个指标是 *平均精度均值* (mAP)，它奖励能够将正确答案在文档排名中放置得更高的检索器。

由于我们需要评估每个产品的召回率，然后跨所有产品进行聚合，我们将选择第二种方法。管道图中的每个节点代表一个类，该类通过 run() 方法接受一些输入并产生一些输出：

```python
class PipelineNode:
    def __init__(self):
        self.outgoing_edges = 1

    def run(self, **kwargs):
        ...
        return (outputs, "outgoing_edge_name")
```

这里 kwargs 对应于图中前一个节点的输出，在 run() 方法内进行操作，返回一个包含下一个节点输出的元组，以及传出边的名称。唯一其他的要求是包含一个 outgoing_edges 属性，该属性指示节点的输出数量（在大多数情况下 outgoing_edges=1，除非你的管道中有根据某些标准路由输入的分支）。

在我们的案例中，我们需要一个节点来评估检索器，因此我们将使用 EvalRetriever 类，其 run() 方法跟踪哪些文档包含与真实答案匹配的答案。使用这个类，我们可以通过在代表检索器本身的节点之后添加评估节点来构建管道图：

```python
from haystack.pipeline import Pipeline
from haystack.eval import EvalDocuments

class EvalRetrieverPipeline:
    def __init__(self, retriever):
        self.retriever = retriever
        self.eval_retriever = EvalDocuments()
        pipe = Pipeline()
        pipe.add_node(component=self.retriever, name="ESRetriever",
```

#### 密集段落检索

我们已经看到，当稀疏检索器返回 $k = 10$ 个文档时，我们几乎能获得完美的召回率，但我们能否在更小的 $k$ 值下做得更好？这样做的好处在于，我们可以向阅读器传递更少的文档，从而降低问答管道的整体延迟。像 BM25 这样的稀疏检索器的一个众所周知的局限性是，如果用户查询包含与评论不完全匹配的术语，它们可能无法捕获相关文档。一个有前景的替代方案是使用密集嵌入来表示问题和文档，而当前最先进的架构被称为 *密集段落检索* (DPR)。<sup>14</sup> DPR 背后的主要思想是使用两个 BERT 模型作为问题和段落的编码器。如图 7-10 所示，这些编码器将输入文本映射到 [CLS] 标记的 $d$ 维向量表示。

> 14 V. Karpukhin 等人，《用于开放域问答的密集段落检索》，(2020)。

![](img/5a3afccbac19a77dd92544d26c81e0e9_218_0.png)

图 7-10. DPR 的双编码器架构，用于计算文档和查询的相关性

在 Haystack 中，我们可以用类似于 BM25 的方式初始化一个 DPR 检索器。除了指定文档存储外，我们还需要为问题和段落选择 BERT 编码器。这些编码器通过向其提供带有相关（正）段落和不相关（负）段落的问题进行训练，其目标是学习到相关的问题-段落对具有更高的相似度。对于我们的用例，我们将使用在 NQ 语料库上以这种方式微调过的编码器：

```python
from haystack.retriever.dense import DensePassageRetriever

dpr_retriever = DensePassageRetriever(document_store=document_store,
    query_embedding_model="facebook/dpr-question_encoder-single-nq-base",
    passage_embedding_model="facebook/dpr-ctx_encoder-single-nq-base",
    embed_title=False)
```

这里我们还设置了 embed_title=False，因为连接文档的标题（即 item_id）不会提供任何额外信息，因为我们是按产品进行过滤的。一旦我们初始化了密集检索器，下一步就是遍历 Elasticsearch 索引中的所有已索引文档，并应用编码器来更新嵌入表示。这可以按如下方式完成：

```python
document_store.update_embeddings(retriever=dpr_retriever)
```

inputs=["Query"])
pipe.add_node(component=self.eval_retriever, name="EvalRetriever",
              inputs=["ESRetriever"])
self.pipeline = pipe
```

```python
pipe = EvalRetrieverPipeline(es_retriever)
```

请注意，每个节点都被赋予一个名称和一个输入列表。在大多数情况下，每个节点只有一个出边，所以我们只需要在 inputs 中包含前一个节点的名称。

现在我们有了评估管道，我们需要传递一些查询及其相应的答案。为此，我们将答案添加到文档存储上的一个专用标签索引中。Haystack 提供了一个 Label 对象，它以标准化的方式表示答案跨度及其元数据。为了填充标签索引，我们将首先通过遍历测试集中的每个问题并提取匹配的答案和额外的元数据来创建一个 Label 对象列表：

```python
from haystack import Label

labels = []
for i, row in dfs["test"].iterrows():
    # 用于检索器中过滤的元数据
    meta = {"item_id": row["title"], "question_id": row["id"]}
    # 为有答案的问题填充标签
    if len(row["answers.text"]):
        for answer in row["answers.text"]:
            label = Label(
                question=row["question"], answer=answer, id=i, origin=row["id"],
                meta=meta, is_correct_answer=True, is_correct_document=True,
                no_answer=False)
            labels.append(label)
    # 为没有答案的问题填充标签
    else:
        label = Label(
            question=row["question"], answer="", id=i, origin=row["id"],
            meta=meta, is_correct_answer=True, is_correct_document=True,
            no_answer=True)
        labels.append(label)
```

如果我们查看其中一个标签：

```python
print(labels[0])
```

```
{'id': 'e28f5e62-85e8-41b2-8a34-fbff63b7a466', 'created_at': None, 'updated_at': None, 'question': 'What is the tonal balance of these headphones?', 'answer': 'I have been a headphone fanatic for thirty years', 'is_correct_answer': True, 'is_correct_document': True, 'origin': 'd0781d13200014aa25860e44da9d5ea7', 'document_id': None, 'offset_start_in_doc': None, 'no_answer': False, 'model_id': None, 'meta': {'item_id': 'B00001WRSJ', 'question_id': 'd0781d13200014aa25860e44da9d5ea7'}}
```

我们可以看到问题-答案对，以及一个包含唯一问题 ID 的 origin 字段，这样我们就可以按问题过滤文档存储。我们还将产品 ID 添加到了 meta 字段中，以便我们可以按产品过滤标签。现在我们有了标签，我们可以按如下方式将它们写入 Elasticsearch 上的标签索引：

```python
document_store.write_labels(labels, index="label")
print(f"""Loaded {document_store.get_label_count(index="label")} \nquestion-answer pairs""")

Loaded 358 question-answer pairs
```

接下来，我们需要建立问题 ID 和相应答案之间的映射，以便传递给管道。要获取所有标签，我们可以使用文档存储的 get_all_labels_aggregated() 方法，该方法将聚合与唯一 ID 关联的所有问题-答案对。此方法返回一个 MultiLabel 对象列表，但在我们的例子中，由于我们按问题 ID 过滤，我们只得到一个元素。我们可以按如下方式构建聚合标签列表：

```python
labels_agg = document_store.get_all_labels_aggregated(
    index="label",
    open_domain=True,
    aggregate_by_meta=["item_id"]
)
print(len(labels_agg))

330
```

通过查看其中一个标签，我们可以看到与给定问题相关的所有答案都聚合在一个 multiple_answers 字段中：

```python
print(labels_agg[109])

{'question': 'How does the fan work?', 'multiple_answers': ['the fan is really really good', "the fan itself isn't super loud. There is an adjustable dial to change fan speed"], 'is_correct_answer': True, 'is_correct_document': True, 'origin': '5a9b7616541f700f103d21f8ad41bc4b', 'multiple_document_ids': [None, None], 'multiple_offset_start_in_docs': [None, None], 'no_answer': False, 'model_id': None, 'meta': {'item_id': 'B002MU1ZRS'}}
```

我们现在拥有了评估检索器的所有要素，因此让我们定义一个函数，将每个产品关联的每个问题-答案对馈送到评估管道中，并在我们的 pipe 对象中跟踪正确的检索：

```python
def run_pipeline(pipeline, top_k_retriever=10, top_k_reader=4):
    for l in labels_agg:
        _ = pipeline.pipeline.run(
            query=l.question,
            top_k_retriever=top_k_retriever,
            top_k_reader=top_k_reader,
            top_k_eval_documents=top_k_retriever,
            labels=l,
            filters={"item_id": [l.meta["item_id"]], "split": ["test"]})
```

```python
run_pipeline(pipe, top_k_retriever=3)
print(f"Recall@3: {pipe.eval_retriever.recall:.2f}")
Recall@3: 0.95
```

太好了，它有效！请注意，我们为 top_k_retriever 选择了一个特定的值来指定要检索的文档数量。通常，增加此参数将提高召回率，但代价是向阅读器提供更多文档并减慢端到端管道的速度。为了指导我们选择哪个值，我们将创建一个函数，循环遍历多个 k 值，并计算整个测试集上每个 k 的召回率：

```python
def evaluate_retriever(retriever, topk_values = [1,3,5,10,20]):
    topk_results = {}

    for topk in topk_values:
        # 创建管道
        p = EvalRetrieverPipeline(retriever)
        # 遍历测试集中的每个问题-答案对
        run_pipeline(p, top_k_retriever=topk)
        # 获取指标
        topk_results[topk] = {"recall": p.eval_retriever.recall}

    return pd.DataFrame.from_dict(topk_results, orient="index")
```

```python
es_topk_df = evaluate_retriever(es_retriever)
```

如果我们绘制结果，我们可以看到随着 k 的增加，召回率如何提高：

```python
def plot_retriever_eval(dfs, retriever_names):
    fig, ax = plt.subplots()
    for df, retriever_name in zip(dfs, retriever_names):
        df.plot(y="recall", ax=ax, label=retriever_name)
    plt.xticks(df.index)
    plt.ylabel("Top-k Recall")
    plt.xlabel("k")
    plt.show()
```

```python
plot_retriever_eval([es_topk_df], ["BM25"])
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_217_0.png)

从图中我们可以看到，在 $k = 5$ 附近有一个拐点，并且从 $k = 10$ 开始我们几乎获得了完美的召回率。现在让我们看看使用密集向量技术检索文档。

我们现在可以开始了！我们可以用与评估BM25相同的方式来评估稠密检索器，并比较其top-k召回率：

```python
dpr_topk_df = evaluate_retriever(dpr_retriever)
plot_retriever_eval([es_topk_df, dpr_topk_df], ["BM25", "DPR"])
```

![image](img/5a3afccbac19a77dd92544d26c81e0e9_219_0.png)

从这里我们可以看到，DPR并没有比BM25提供更高的召回率提升，并且在$k = 3$左右达到饱和。

![image](img/5a3afccbac19a77dd92544d26c81e0e9_219_1.png)

使用Facebook的FAISS库作为文档存储可以加速嵌入向量的相似性搜索。同样，通过在目标领域上进行微调，可以提高DPR检索器的性能。如果你想学习如何微调DPR，请查看Haystack教程。

既然我们已经探讨了检索器的评估，接下来让我们转向评估阅读器。

#### 评估阅读器

在抽取式问答中，评估阅读器主要使用两个指标：

*精确匹配（EM）*
一个二元指标，如果预测答案和真实答案的字符完全匹配，则EM = 1，否则EM = 0。如果期望没有答案，而模型预测了任何文本，则模型得分为EM = 0。

*$F_1$分数*
衡量精确率和召回率的调和平均值。

让我们通过从FARM导入一些辅助函数并将其应用于一个简单示例，来看看这些指标是如何工作的：

```python
from farm.evaluation.squad_evaluation import compute_f1, compute_exact

pred = "about 6000 hours"
label = "6000 hours"
print(f"EM: {compute_exact(label, pred)}")
print(f"F1: {compute_f1(label, pred)}")

# EM: 0
# F1: 0.8
```

在底层，这些函数首先通过移除标点符号、修正空格和转换为小写来规范化预测和标签。然后将规范化后的字符串作为词袋进行分词，最后在词元级别计算指标。从这个简单的例子我们可以看到，EM比$F_1$分数是一个严格得多的指标：在预测中添加一个词元就会导致EM为零。另一方面，$F_1$分数可能无法捕捉到真正错误的答案。例如，如果我们的预测答案片段是“about 6000 dollars”，那么我们得到：

```python
pred = "about 6000 dollars"
print(f"EM: {compute_exact(label, pred)}")
print(f"F1: {compute_f1(label, pred)}")

# EM: 0
# F1: 0.4
```

因此，仅依赖$F_1$分数具有误导性，同时跟踪这两个指标是平衡低估（EM）和高估（$F_1$分数）模型性能之间权衡的好策略。

通常，每个问题有多个有效答案，因此这些指标是针对评估集中的每个问题-答案对计算的，并从所有可能的答案中选择最佳分数。模型的整体EM和$F_1$分数是通过对每个问题-答案对的单独分数取平均值获得的。

为了评估阅读器，我们将创建一个包含两个节点的新管道：一个阅读器节点和一个用于评估阅读器的节点。我们将使用EvalReader类，它接收阅读器的预测并计算相应的EM和$F_1$分数。为了与SQuAD评估进行比较，我们将使用存储在EvalAnswers中的top_1_em和top_1_f1指标来获取每个查询的最佳答案：

```python
from haystack.eval import EvalAnswers

def evaluate_reader(reader):
    score_keys = ['top_1_em', 'top_1_f1']
    eval_reader = EvalAnswers(skip_incorrect_retrieval=False)
    pipe = Pipeline()
    pipe.add_node(component=reader, name="QAReader", inputs=["Query"])
    pipe.add_node(component=eval_reader, name="EvalReader", inputs=["QAReader"])

    for l in labels_agg:
        doc = document_store.query(l.question,
                                  filters={"question_id":[l.origin]})
        _ = pipe.run(query=l.question, documents=doc, labels=l)

    return {k:v for k,v in eval_reader.__dict__.items() if k in score_keys}

reader_eval = {}
reader_eval["Fine-tune on SQuAD"] = evaluate_reader(reader)
```

注意我们指定了skip_incorrect_retrieval=False。这是为了确保检索器始终将上下文传递给阅读器（如SQuAD评估中那样）。现在我们已经让每个问题都通过了阅读器，让我们打印分数：

```python
def plot_reader_eval(reader_eval):
    fig, ax = plt.subplots()
    df = pd.DataFrame.from_dict(reader_eval)
    df.plot(kind="bar", ylabel="Score", rot=0, ax=ax)
    ax.set_xticklabels(["EM", "F1"])
    plt.legend(loc='upper left')
    plt.show()

plot_reader_eval(reader_eval)
```

![image](img/5a3afccbac19a77dd92544d26c81e0e9_222_0.png)

好的，看起来微调后的模型在SubjQA上的表现明显比在SQuAD 2.0上差，在SQuAD 2.0上MiniLM的EM和$F_1$分数分别为76.1和79.5。性能下降的一个原因是客户评论与生成SQuAD 2.0数据集的维基百科文章有很大不同，而且他们使用的语言通常是非正式的。另一个因素可能是我们数据集固有的主观性，其中问题和答案都与维基百科中包含的事实信息不同。让我们看看如何通过领域适应在数据集上微调模型以获得更好的结果。

### 领域适应

尽管在SQuAD上微调的模型通常能很好地泛化到其他领域，但我们已经看到，对于SubjQA，我们模型的EM和$F_1$分数比SQuAD差很多。这种泛化失败也在其他抽取式QA数据集中被观察到，并被理解为transformer模型特别容易过拟合到SQuAD的证据。$^{15}$ 改进阅读器最直接的方法是在SubjQA训练集上进一步微调我们的MiniLM模型。FARMReader有一个为此目的设计的`train()`方法，并期望数据采用SQuAD JSON格式，其中所有问题-答案对按项目分组，如图7-11所示。

> 15 D. Yogatama et al., "Learning and Evaluating General Linguistic Intelligence", (2019).

![image](img/5a3afccbac19a77dd92544d26c81e0e9_223_0.png)

图7-11. SQuAD JSON格式的可视化

这是一个相当复杂的数据格式，因此我们需要一些函数和一些Pandas技巧来帮助我们进行转换。我们需要做的第一件事是实现一个函数，该函数可以为每个产品ID创建相关的段落数组。该数组中的每个元素包含一个上下文（即评论）和一个包含问题-答案对的qas数组。以下是构建段落数组的函数：

```python
def create_paragraphs(df):
    paragraphs = []
    id2context = dict(zip(df["review_id"], df["context"]))
    for review_id, review in id2context.items():
        qas = []
        # Filter for all question-answer pairs about a specific context
        review_df = df.query(f"review_id == '{review_id}'")
        id2question = dict(zip(review_df["id"], review_df["question"]))
        # Build up the qas array
        for qid, question in id2question.items():
            # Filter for a single question ID
            question_df = df.query(f"id == '{qid}'").to_dict(orient="list")
            ans_start_idxs = question_df["answers.answer_start"][0].tolist()
            ans_text = question_df["answers.text"][0].tolist()
            # Fill answerable questions
            if len(ans_start_idxs):
                answers = [
                    {"text": text, "answer_start": answer_start}
                    for text, answer_start in zip(ans_text, ans_start_idxs)
                ]
                is_impossible = False
            else:
                answers = []
                is_impossible = True
            # Add question-answer pairs to qas
            qas.append({"question": question, "id": qid,
                        "is_impossible": is_impossible, "answers": answers})
        # Add context and question-answer pairs to paragraphs
        paragraphs.append({"qas": qas, "context": review})
    return paragraphs
```

现在，当我们将其应用于与单个产品ID关联的DataFrame的行时，我们得到SQuAD格式：

```python
product = dfs["train"].query("title == 'B00001P4ZH'")
create_paragraphs(product)
# [{'qas': [{'question': 'How is the bass?',
#     'id': '2543d296da9766d8d17d040ecc781699',
#     'is_impossible': True,
#     'answers': []}],
#   'context': 'I have had Koss headphones ...',
#   'id': 'd476830bf9282e2b9033e2bb44bbb995',
#   'is_impossible': False,
#   'answers': [{'text': 'Bass is weak as expected', 'answer_start': 1302},
#     {'text': 'Bass is weak as expected, even with EQ adjusted up',
#     'answer_start': 1302}]}],
#   'context': 'To anyone who hasn\'t tried all ...'},
#  {'qas': [{'question': 'How is the bass?',
#     'id': '455575557886d6dfeea5aa19577e5de4',
#     'is_impossible': False,
#     'answers': [{'text': 'The only fault in the sound is the bass',
#     'answer_start': 650}]}],
#   'context': "I have had many sub-$100 headphones ..."}]
```

最后一步是将此函数应用于每个分割的DataFrame中的每个产品ID。以下`convert_to_squad()`函数完成了这个技巧，并将结果存储在*electronics-{split}.json*文件中：

```python
import json

def convert_to_squad(dfs):
    for split, df in dfs.items():
```

subjqa_data = {}
# 为每个产品ID创建`paragraphs`
groups = (df.groupby("title").apply(create_paragraphs)
    .to_frame(name="paragraphs").reset_index())
subjqa_data["data"] = groups.to_dict(orient="records")
# 将结果保存到磁盘
with open(f"electronics-{split}.json", "w+", encoding="utf-8") as f:
    json.dump(subjqa_data, f)

convert_to_squad(dfs)

现在我们已经将数据集划分成了正确的格式，接下来通过指定训练集和验证集的位置，以及微调模型的保存位置，来微调我们的阅读器：

train_filename = "electronics-train.json"
dev_filename = "electronics-validation.json"

reader.train(data_dir=".", use_gpu=True, n_epochs=1, batch_size=16,
              train_filename=train_filename, dev_filename=dev_filename)

阅读器微调完成后，让我们将其在测试集上的性能与基线模型进行比较：

reader_eval["Fine-tune on SQuAD + SubjQA"] = evaluate_reader(reader)
plot_reader_eval(reader_eval)

![](img/5a3afccbac19a77dd92544d26c81e0e9_225_0.png)

哇，领域自适应使我们的EM分数提高了六倍，F1分数更是翻了一倍多！此时，你可能会想，为什么我们不直接在SubjQA训练集上微调一个预训练语言模型呢？一个原因是SubjQA只有1,295个训练样本，而SQuAD有超过100,000个，因此我们可能会遇到过拟合的问题。尽管如此，让我们看看朴素微调会产生什么结果。为了公平比较，我们将使用与在SQuAD上微调基线模型相同的语言模型。和之前一样，我们将使用FARMReader加载模型：

minilm_ckpt = "microsoft/MiniLM-L12-H384-uncased"
minilm_reader = FARMReader(model_name_or_path=minilm_ckpt, progress_bar=False,
                           max_seq_len=max_seq_length, doc_stride=doc_stride,
                           return_no_answer=True)

接下来，我们进行一个epoch的微调：

minilm_reader.train(data_dir=".", use_gpu=True, n_epochs=1, batch_size=16,
                    train_filename=train_filename, dev_filename=dev_filename)

并在测试集上进行评估：

reader_eval["Fine-tune on SubjQA"] = evaluate_reader(minilm_reader)
plot_reader_eval(reader_eval)

![](img/5a3afccbac19a77dd92544d26c81e0e9_226_0.png)

我们可以看到，直接在SubjQA上微调语言模型的性能，远不如在SQuAD和SubjQA上微调的效果。

> ![Scorpion icon](icon.png) 在处理小数据集时，评估Transformer模型的最佳实践是使用交叉验证，因为它们容易过拟合。你可以在FARM仓库中找到如何对SQuAD格式的数据集进行交叉验证的示例。

### 评估整个问答管道

既然我们已经了解了如何单独评估阅读器和检索器组件，现在让我们将它们结合起来，衡量整个管道的整体性能。为此，我们需要为阅读器及其评估添加节点来增强我们的检索器管道。我们看到在 $k = 10$ 时几乎达到了完美的召回率，因此我们可以固定这个值，并评估这对阅读器性能的影响（因为与SQuAD风格的评估相比，它现在每个查询会接收多个上下文）：

# 初始化检索器管道
pipe = EvalRetrieverPipeline(es_retriever)
# 为阅读器添加节点
eval_reader = EvalAnswers()
pipe.pipeline.add_node(component=reader, name="QAReader",
                      inputs=["EvalRetriever"])
pipe.pipeline.add_node(component=eval_reader, name="EvalReader",
                      inputs=["QAReader"])
# 评估！
run_pipeline(pipe)
# 从阅读器中提取指标
reader_eval["QA Pipeline (top-1)"] = {
    k:v for k,v in eval_reader.__dict__.items()
    if k in ["top_1_em", "top_1_f1"]}

然后，我们可以比较模型在检索器返回的文档中预测答案的top-1 EM和 $F_1$ 分数，如图7-12所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_227_0.png)

图7-12. 阅读器与整个问答管道的EM和 $F_1$ 分数比较

从这个图中，我们可以看到检索器对整体性能的影响。特别是，与SQuAD风格评估中匹配问题-上下文对相比，整体性能有所下降。这可以通过增加阅读器允许预测的可能答案数量来规避。

到目前为止，我们只从上下文中提取答案片段，但通常情况下，答案的零散部分可能分散在整个文档中，我们希望我们的模型能将这些片段综合成一个连贯的答案。让我们看看如何使用生成式问答来完成这项任务。

### 超越抽取式问答

除了从文档中提取文本片段作为答案外，一个有趣的替代方案是使用预训练语言模型生成答案。这种方法通常被称为*抽象式*或*生成式*问答，它有可能产生措辞更好的答案，综合多个段落的证据。尽管不如抽取式问答成熟，但这是一个快速发展的研究领域，因此当你读到这篇文章时，这些方法很可能已经在工业界被广泛采用！在本节中，我们将简要介绍当前最先进的技术：*检索增强生成（RAG）*。¹⁶

RAG扩展了我们在本章中看到的经典检索器-阅读器架构，将阅读器替换为*生成器*，并使用DPR作为检索器。生成器是一个预训练的序列到序列Transformer模型，如T5或BART，它接收来自DPR的文档潜在向量，然后根据查询和这些文档迭代地生成答案。由于DPR和生成器都是可微分的，整个过程可以端到端地进行微调，如图7-13所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_228_0.png)

为了展示RAG的实际应用，我们将使用之前的DPRetriever，因此我们只需要实例化一个生成器。有两种类型的RAG模型可供选择：

#### RAG-Sequence

使用相同的检索文档来生成完整的答案。具体来说，检索器返回的top *k*个文档被输入生成器，生成器为每个文档生成一个输出序列，然后对结果进行边缘化以获得最佳答案。

¹⁶ P. Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks", (2020).

#### RAG-Token

可以使用不同的文档来生成答案中的每个token。这允许生成器综合多个文档的证据。

由于RAG-Token模型往往比RAG-Sequence模型表现更好，我们将使用在NQ上微调过的token模型作为我们的生成器。在Haystack中实例化生成器与实例化阅读器类似，但不是指定用于上下文滑动窗口的`max_seq_length`和`doc_stride`参数，而是指定控制文本生成的超参数：

from haystack.generator.transformers import RAGenerator

generator = RAGenerator(model_name_or_path="facebook/rag-token-nq",
                      embed_title=False, num_beams=5)

这里`num_beams`指定了束搜索中使用的束数量（文本生成在第5章中有详细介绍）。与DPR检索器一样，我们不嵌入文档标题，因为我们的语料库总是按产品ID进行过滤。

接下来要做的是使用Haystack的`GenerativeQAPipeline`将检索器和生成器连接起来：

from haystack.pipeline import GenerativeQAPipeline

pipe = GenerativeQAPipeline(generator=generator, retriever=dpr_retriever)

![](img/5a3afccbac19a77dd92544d26c81e0e9_229_0.png)

在RAG中，查询编码器和生成器是端到端训练的，而上下文编码器是冻结的。在Haystack中，`GenerativeQAPipeline`使用来自`RAGenerator`的查询编码器和来自`DensePassageRetriever`的上下文编码器。

现在，让我们通过输入一些关于之前提到的亚马逊Fire平板电脑的查询来试用RAG。为了简化查询，我们将编写一个简单的函数，接受查询并打印出top答案：

def generate_answers(query, top_k_generator=3):
    preds = pipe.run(query=query, top_k_generator=top_k_generator,
                     top_k_retriever=5, filters={"item_id":["B0074BW614"]})
    print(f"Question: {preds['query']} \n")
    for idx in range(top_k_generator):
        print(f"Answer {idx+1}: {preds['answers'][idx]['answer']}")

好的，现在我们准备好进行测试了：

generate_answers(query)

Question: Is it good for reading?

Answer 1: the screen is absolutely beautiful

## 结论

好了，以上就是对问答系统的快速概览，你可能还有更多问题想要解答（双关语，意指“问答”）！在本章中，我们讨论了两种问答方法（抽取式和生成式），并研究了两种不同的检索算法（BM25和DPR）。在此过程中，我们看到领域适应可以作为一种简单技术，显著提升问答系统的性能，并且我们还了解了一些最常用于评估此类系统的指标。尽管我们专注于封闭域问答（即电子产品单一领域），但本章的技术可以轻松推广到开放域场景；我们推荐阅读Cloudera出色的Fast Forward QA系列，以了解其中涉及的内容。

在实际环境中部署问答系统可能是一项棘手的任务，我们的经验是，其价值的很大一部分首先来自于为终端用户提供有用的搜索功能，其次是抽取式组件。在这方面，阅读器可以以新颖的方式使用，而不仅仅用于回答用户的按需查询。例如，Grid Dynamics的研究人员能够使用他们的阅读器自动提取客户目录中每个产品的优缺点。他们还展示了阅读器可以以零样本方式提取命名实体，方法是创建诸如“什么类型的相机？”之类的查询。鉴于其尚处于起步阶段且存在微妙的故障模式，我们建议在穷尽其他两种方法之后再探索生成式问答。图7-14展示了处理问答问题的这种“需求层次结构”。

![](img/5a3afccbac19a77dd92544d26c81e0e9_231_0.png)

图7-14. 问答需求层次结构

展望未来，一个令人兴奋的研究领域是*多模态问答*，它涉及对文本、表格和图像等多种模态的问答。正如MultiModalQA基准测试¹⁷所描述的，此类系统可以使用户能够回答整合了不同模态信息的复杂问题，例如“那幅著名的手指相触的画作是何时完成的？”。另一个具有实际商业应用价值的领域是*知识图谱*问答，其中图的节点对应于现实世界中的实体，它们的关系由边定义。通过将事实编码为（*主语*，*谓语*，*宾语*）三元组，可以使用图来回答关于缺失元素的问题。关于结合Transformer和知识图谱的示例，请参阅[Haystack教程](https://haystack.deepset.ai/)。另一个有前景的方向是*自动问题生成*，作为一种利用未标记数据或数据增强进行某种形式的无监督/弱监督训练的方法。最近的两个例子包括关于可能已回答问题（PAQ）基准测试的论文，以及跨语言设置中的合成数据增强。¹⁸

在本章中，我们已经看到，为了成功地将问答模型应用于现实世界的用例，我们需要应用一些技巧，例如实现快速检索管道以进行近实时预测。尽管如此，在生产硬件上将问答模型应用于少量预选文档可能需要几秒钟。虽然这听起来可能不算什么，但想象一下，如果你必须等待几秒钟才能获得Google搜索的结果，你的体验会有多么不同——几秒钟的等待时间可能决定你基于Transformer的应用程序的命运。在下一章中，我们将探讨一些进一步加速模型预测的方法。

¹⁷ A. Talmor et al., “MultiModalQA: Complex Question Answering over Text, Tables and Images”, (2021).
¹⁸ P. Lewis et al., “PAQ: 65 Million Probably-Asked Questions and What You Can Do with Them”, (2021); A. Riabi et al., “Synthetic Data Augmentation for Zero-Shot Cross-Lingual Question Answering”, (2020).

# 第8章
## 在生产环境中高效使用Transformer

在前面的章节中，你已经了解了如何微调Transformer，以在广泛的任务上取得出色的结果。然而，在许多情况下，准确性（或你正在优化的任何指标）是不够的；如果你的最先进模型太慢或太大，无法满足应用程序的业务需求，那么它就不是很有用。一个显而易见的替代方案是训练一个更快、更紧凑的模型，但模型容量的减少通常伴随着性能的下降。那么，当你需要一个快速、紧凑且高度准确的模型时，你能做什么呢？

在本章中，我们将探讨四种互补的技术，可用于加速预测并减少Transformer模型的内存占用：*知识蒸馏*、*量化*、*剪枝*以及使用开放神经网络交换（ONNX）格式和ONNX Runtime（ORT）进行*图优化*。我们还将看到如何将其中一些技术结合起来，以产生显著的性能提升。例如，Roblox工程团队在其文章“[How We Scaled Bert to Serve 1+ Billion Daily Requests on CPUs](https://www.roblox.com)”中就采用了这种方法，如图8-1所示，他们发现结合知识蒸馏和量化使他们的BERT分类器的延迟和吞吐量提高了30倍以上！

![](img/5a3afccbac19a77dd92544d26c81e0e9_233_0.png)

图8-1. Roblox如何通过知识蒸馏、动态填充和权重量化来扩展BERT（照片由Roblox员工Quoc N. Le和Kip Kaehler提供）

为了说明每种技术的优点和权衡，我们将以意图检测作为案例研究；这是基于文本的助手的重要组成部分，其中低延迟对于实时维持对话至关重要。在此过程中，你将学习如何创建自定义训练器、执行高效的超参数搜索，并了解使用🤗 Transformers实现前沿研究需要什么。让我们开始吧！

### 以意图检测为例

假设我们正在为公司的呼叫中心构建一个基于文本的助手，以便客户可以请求账户余额或进行预订，而无需与人工代理交谈。为了理解客户的目标，我们的助手需要能够将各种自然语言文本分类到一组预定义的操作或*意图*中。例如，客户可能会发送一条关于即将到来的旅行的消息，如下所示：

> 嘿，我想从11月1日到11月15日在巴黎租一辆车，我需要一辆15座的面包车

我们的意图分类器可以自动将其归类为*汽车租赁*意图，然后触发相应的操作和响应。为了在生产环境中保持稳健，我们的分类器还需要能够处理*超出范围*的查询，即客户提出不属于任何预定义意图的查询，系统应给出一个后备响应。例如，在图8-2所示的第二种情况中，客户询问了一个关于体育的问题（这超出了范围），而文本助手错误地将其分类为已知的范围内意图之一，并返回了发薪日响应。在第三种情况下，文本助手经过训练可以检测超出范围的查询（通常标记为单独的类别），并告知客户它可以回答哪些主题的问题。

![](img/5a3afccbac19a77dd92544d26c81e0e9_234_0.png)

作为基线，我们微调了一个BERT-base模型，在CLINC150数据集¹上达到了约94%的准确率。该数据集包括150个意图和10个领域（如银行和旅行）中的22,500个范围内查询，还包括1,200个属于oos意图类别的超出范围查询。在实践中，我们也会收集自己的内部数据集，但使用公共数据是快速迭代和生成初步结果的好方法。

首先，让我们从Hugging Face Hub下载我们微调好的模型，并将其包装在用于文本分类的管道中：

```python
from transformers import pipeline

bert_ckpt = "transformersbook/bert-base-uncased-finetuned-clinc"
pipe = pipeline("text-classification", model=bert_ckpt)
```

现在我们有了一个管道，我们可以传递一个查询，从模型中获取预测的意图和置信度分数：

¹ S. Larson et al., "An Evaluation Dataset for Intent Classification and Out-of-Scope Prediction", (2019).

### 创建性能基准

与其他机器学习模型一样，在生产环境中部署Transformer模型需要在多个约束条件之间进行权衡，其中最常见的有：²

**模型性能**
我们的模型在反映生产数据的精心构建的测试集上表现如何？当错误成本很高（最好通过人工介入来缓解），或者我们需要对数百万个样本进行推理且模型指标的微小改进能带来整体收益的大幅提升时，这一点尤为重要。

**延迟**
我们的模型能多快地给出预测结果？我们通常在处理大量流量的实时环境中关注延迟，例如Stack Overflow需要一个分类器来快速[检测网站上的不当评论](https://stackoverflow.com/questions/57656181/how-to-detect-unwelcome-comments-on-website)。

**内存**
我们如何部署像GPT-2或T5这样需要数GB磁盘存储和RAM的数十亿参数模型？内存在移动设备或边缘设备中扮演着特别重要的角色，因为模型必须在没有强大云服务器支持的情况下生成预测。

未能解决这些约束可能会对应用程序的用户体验产生负面影响。更常见的是，它可能导致运行昂贵的云服务器的成本激增，而这些服务器可能只需要处理少量请求。为了探索如何通过各种压缩技术优化每个约束，让我们首先创建一个简单的基准测试，用于测量给定管道和测试集的每个指标。我们需要的框架由以下类给出：

```python
class PerformanceBenchmark:
    def __init__(self, pipeline, dataset, optim_type="BERT baseline"):
        self.pipeline = pipeline
        self.dataset = dataset
        self.optim_type = optim_type

    def compute_accuracy(self):
        # We'll define this later
        pass

    def compute_size(self):
        # We'll define this later
        pass

    def time_pipeline(self):
        # We'll define this later
        pass

    def run_benchmark(self):
        metrics = {}
        metrics[self.optim_type] = self.compute_size()
        metrics[self.optim_type].update(self.time_pipeline())
        metrics[self.optim_type].update(self.compute_accuracy())
        return metrics
```

> ² 正如Emmanuel Ameisen在《构建机器学习驱动的应用》（O'Reilly）中所述，业务或产品指标是*最*需要考虑的指标。毕竟，如果模型不能解决业务关心的问题，那么它有多准确都无关紧要。在本章中，我们将假设您已经定义了对应用程序重要的指标，并专注于优化模型指标。

我们定义了一个`optim_type`参数来跟踪本章将涵盖的不同优化技术。我们将使用`run_benchmark()`方法将所有指标收集到一个字典中，键由`optim_type`给出。

现在，让我们通过计算模型在测试集上的准确率来充实这个类。首先，我们需要一些测试数据，因此让我们下载用于微调基线模型的CLINC150数据集。我们可以使用🤗 Datasets从Hub获取数据集，如下所示：

```python
from datasets import load_dataset

clinc = load_dataset("clinc_oos", "plus")
```

这里，`plus`配置指的是包含超出范围训练示例的子集。CLINC150数据集中的每个示例由`text`列中的查询及其对应的意图组成。我们将使用测试集来基准测试我们的模型，因此让我们查看数据集的一个示例：

```python
sample = clinc["test"][42]
sample

{'intent': 133, 'text': 'transfer $100 from my checking to saving account'}
```

意图以ID形式提供，但我们可以通过访问数据集的`features`属性轻松获取到字符串的映射（反之亦然）：

```python
intents = clinc["test"].features["intent"]
intents.int2str(sample["intent"])

'transfer'
```

现在我们对CLINC150数据集的内容有了基本了解，让我们实现`PerformanceBenchmark`的`compute_accuracy()`方法。由于数据集在各个意图类别上是平衡的，我们将使用准确率作为指标。我们可以使用🤗 Datasets加载此指标，如下所示：

```python
from datasets import load_metric

accuracy_score = load_metric("accuracy")
```

准确率指标期望预测值和参考值（即真实标签）为整数。我们可以使用管道从`text`字段中提取预测值，然后使用`intents`对象的`str2int()`方法将每个预测映射到其对应的ID。以下代码将所有预测和标签收集到列表中，然后返回数据集上的准确率。让我们也将其添加到我们的`PerformanceBenchmark`类中：

```python
def compute_accuracy(self):
    """This overrides the PerformanceBenchmark.compute_accuracy() method"""
    preds, labels = [], []
    for example in self.dataset:
        pred = self.pipeline(example["text"])[0]["label"]
        label = example["intent"]
        preds.append(intents.str2int(pred))
        labels.append(label)
    accuracy = accuracy_score.compute(predictions=preds, references=labels)
    print(f"Accuracy on test set - {accuracy['accuracy']:.3f}")
    return accuracy

PerformanceBenchmark.compute_accuracy = compute_accuracy
```

接下来，让我们使用PyTorch的`torch.save()`函数将模型序列化到磁盘，从而计算模型的大小。在底层，`torch.save()`使用Python的pickle模块，可用于保存从模型到张量再到普通Python对象的任何内容。在PyTorch中，保存模型的推荐方法是使用其`state_dict`，这是一个Python字典，将模型中的每一层映射到其可学习参数（即权重和偏置）。让我们看看基线模型的`state_dict`中存储了什么：

```python
list(pipe.model.state_dict().items())[42]

('bert.encoder.layer.2.attention.self.value.weight',
 tensor([[-1.0526e-02, -3.2215e-02,  2.2097e-02,  ..., -6.0953e-03,
           4.6521e-03,  2.9844e-02],
         [-1.4964e-02, -1.0915e-02,  5.2396e-04,  ...,  3.2047e-05,
          -2.6890e-02, -2.1943e-02],
         [-2.9640e-02, -3.7842e-03, -1.2582e-02,  ..., -1.0917e-02,
           3.1152e-02, -9.7786e-03],
         ...,
         [-1.5116e-02, -3.3226e-02,  4.2063e-02,  ..., -5.2652e-03,
           1.1093e-02,  2.9703e-03],
         [-3.6809e-02,  5.6848e-02, -2.6544e-02,  ..., -4.0114e-02,
           6.7487e-03,  1.0511e-03],
         [-2.4961e-02,  1.4747e-03, -5.4271e-02,  ...,  2.0004e-02,
           2.3981e-02, -4.2880e-02]]))
```

我们可以清楚地看到，每个键/值对对应于BERT中的特定层和张量。因此，如果我们使用以下命令保存模型：

```python
torch.save(pipe.model.state_dict(), "model.pt")
```

然后我们可以使用Python `pathlib`模块中的`Path.stat()`函数获取有关底层文件的信息。特别是，`Path("model.pt").stat().st_size`将给我们模型的大小（以字节为单位）。让我们将所有这些整合到`compute_size()`函数中，并将其添加到`PerformanceBenchmark`：

```python
import torch
from pathlib import Path

def compute_size(self):
    """This overrides the PerformanceBenchmark.compute_size() method"""
    state_dict = self.pipeline.model.state_dict()
    tmp_path = Path("model.pt")
    torch.save(state_dict, tmp_path)
    # Calculate size in megabytes
    size_mb = Path(tmp_path).stat().st_size / (1024 * 1024)
    # Delete temporary file
    tmp_path.unlink()
    print(f"Model size (MB) - {size_mb:.2f}")
    return {"size_mb": size_mb}

PerformanceBenchmark.compute_size = compute_size
```

最后，让我们实现`time_pipeline()`函数，以便我们可以测量每个查询的平均延迟。对于此应用程序，延迟指的是将文本查询输入管道并从模型返回预测意图所需的时间。在底层，管道还会对文本进行分词，但这比生成预测快约一千倍，因此对整体延迟的贡献可以忽略不计。测量代码片段执行时间的一种简单方法是使用Python `time`模块中的`perf_counter()`函数。此函数比`time.time()`函数具有更好的时间分辨率，非常适合获得精确结果。

我们可以通过传递测试查询并计算开始和结束之间的时间差（以毫秒为单位）来使用`perf_counter()`对管道进行计时：

```python
from time import perf_counter

for _ in range(3):
    start_time = perf_counter()
    _ = pipe(query)
```

latency = perf_counter() - start_time
print(f"Latency (ms) - {1000 * latency:.3f}")
```

Latency (ms) - 85.367
Latency (ms) - 85.241
Latency (ms) - 87.275

这些结果显示延迟存在相当大的波动，表明每次运行代码时，对单次流水线执行进行计时可能会得到差异很大的结果。因此，我们将收集多次运行的延迟数据，然后利用得到的分布来计算均值和标准差，从而了解数值的离散程度。以下代码实现了我们的需求，并包含一个在执行实际计时运行前预热CPU的阶段：

```python
import numpy as np

def time_pipeline(self, query="What is the pin number for my account?"):
    """This overrides the PerformanceBenchmark.time_pipeline() method"""
    latencies = []
    # Warmup
    for _ in range(10):
        _ = self.pipeline(query)
    # Timed run
    for _ in range(100):
        start_time = perf_counter()
        _ = self.pipeline(query)
        latency = perf_counter() - start_time
        latencies.append(latency)
    # Compute run statistics
    time_avg_ms = 1000 * np.mean(latencies)
    time_std_ms = 1000 * np.std(latencies)
    print(f"Average latency (ms) - {time_avg_ms:.2f} +/- {time_std_ms:.2f}")
    return {"time_avg_ms": time_avg_ms, "time_std_ms": time_std_ms}

PerformanceBenchmark.time_pipeline = time_pipeline
```

为简化起见，我们将使用相同的查询值对所有模型进行基准测试。通常，延迟取决于查询长度，一个良好的实践是使用模型在生产环境中可能遇到的查询来对模型进行基准测试。

现在我们的`PerformanceBenchmark`类已经完成，让我们来试用一下！首先，我们将对我们的BERT基线模型进行基准测试。对于基线模型，我们只需传入流水线和希望执行基准测试的数据集。我们将把结果收集到`perf_metrics`字典中，以跟踪每个模型的性能：

```python
pb = PerformanceBenchmark(pipe, clinc["test"])
perf_metrics = pb.run_benchmark()
```

Model size (MB) - 418.16
Average latency (ms) - 54.20 +/- 1.91
Accuracy on test set - 0.867

既然我们有了一个参考点，让我们来看看我们的第一种压缩技术：知识蒸馏。

![](img/5a3afccbac19a77dd92544d26c81e0e9_240_0.png)

平均延迟值会因您运行的硬件类型而异。例如，通常在GPU上运行推理可以获得更好的性能，因为它支持批处理。就本章而言，重要的是模型之间延迟的相对差异。一旦我们确定了性能最佳的模型，我们就可以探索不同的后端来降低绝对延迟（如果需要的话）。

### 通过知识蒸馏使模型变小

知识蒸馏是一种通用方法，用于训练一个更小的*学生*模型来模仿一个更慢、更大但性能更好的*教师*模型的行为。该方法最初于2006年在集成模型的背景下提出，^3 后来在2015年一篇著名的论文中得到推广，该论文将该方法推广到深度神经网络，并应用于图像分类和自动语音识别。^4

鉴于使用参数数量不断增加的语言模型进行预训练的趋势（截至撰写本文时，最大的模型拥有超过一万亿个参数），^5 知识蒸馏也已成为压缩这些巨大模型并使其更适合构建实际应用的流行策略。

#### 用于微调的知识蒸馏

那么，在训练过程中，知识实际上是如何从教师“蒸馏”或转移给学生的呢？对于像微调这样的监督任务，主要思想是用教师提供的“软概率”分布来增强真实标签，这些软概率为学生提供了互补的学习信息。例如，如果我们的BERT-base分类器为多个意图分配了高概率，那么这可能表明这些意图在特征空间中彼此接近。通过训练学生模仿这些概率，目标是蒸馏出教师学到的一些“暗知识”^6——即仅从标签中无法获得的知识。

^3 C. Buciluă et al., “Model Compression,” *Proceedings of the 12th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (August 2006): 535–541, [https://doi.org/10.1145/1150402.1150464](https://doi.org/10.1145/1150402.1150464).
^4 G. Hinton, O. Vinyals, and J. Dean, “Distilling the Knowledge in a Neural Network”, (2015).
^5 W. Fedus, B. Zoph, and N. Shazeer, “Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity”, (2021).
^6 Geoff Hinton在一次演讲中创造了这个术语，指的是软化概率揭示了教师的隐藏知识这一观察结果。

从数学上讲，其工作原理如下。假设我们将输入序列$x$输入给教师，生成一个logits向量$\mathbf{z}(x) = [z_1(x), ..., z_N(x)]$。我们可以通过应用softmax函数将这些logits转换为概率：

$$\frac{\exp(z_i(x))}{\sum_j \exp(z_j(x))}$$

但这并不完全是我们想要的，因为在许多情况下，教师会为一个类别分配高概率，而所有其他类别的概率都接近于零。当这种情况发生时，教师除了真实标签外没有提供太多额外信息，因此我们通过在应用softmax之前使用温度超参数$T$缩放logits来“软化”概率：7

$$p_i(x) = \frac{\exp(z_i(x)/T)}{\sum_j \exp(z_j(x)/T)}$$

如图8-3所示，较高的$T$值会产生更平滑的类别概率分布，并揭示出教师为每个训练样本学到的决策边界的更多信息。当$T = 1$时，我们恢复原始的softmax分布。

![](img/5a3afccbac19a77dd92544d26c81e0e9_241_0.png)

由于学生也会产生自己的软化概率$q_i(x)$，我们可以使用Kullback–Leibler (KL) 散度来衡量两个概率分布之间的差异：

$$D_{KL}(p, q) = \sum_i p_i(x) \log \frac{p_i(x)}{q_i(x)}$$

7 我们在第5章文本生成的上下文中也遇到了温度。

通过KL散度，我们可以计算用学生近似教师的概率分布时损失了多少信息。这使我们能够定义一个知识蒸馏损失：

$$L_{KD} = T^2 D_{KL}$$

其中$T^2$是一个归一化因子，用于解释软标签产生的梯度大小按$1/T^2$缩放的事实。对于分类任务，学生的损失是蒸馏损失与通常的真实标签交叉熵损失$L_{CE}$的加权平均：

$$L_{student} = \alpha L_{CE} + (1 - \alpha) L_{KD}$$

其中$\alpha$是一个控制每个损失相对强度的超参数。整个过程的示意图如图8-4所示；在推理时将温度设置为1以恢复标准的softmax概率。

![](img/5a3afccbac19a77dd92544d26c81e0e9_242_0.png)

#### 用于预训练的知识蒸馏

知识蒸馏也可以在预训练期间使用，以创建一个通用的学生模型，该模型随后可以在下游任务上进行微调。在这种情况下，教师是一个像BERT这样的预训练语言模型，它将其关于掩码语言建模的知识转移给学生。例如，在DistilBERT论文中，^8 掩码语言建模损失$L_{mlm}$被知识蒸馏项和一个余弦嵌入损失$L_{cos} = 1 - \cos(h_s, h_t)$所增强，以对齐教师和学生隐藏状态向量的方向：

$$L_{\text{DistilBERT}} = \alpha L_{mlm} + \beta L_{KD} + \gamma L_{cos}$$

既然我们已经有了一个微调过的BERT-base模型，让我们看看如何使用知识蒸馏来微调一个更小、更快的模型。为此，我们需要一种方法来用$L_{KD}$项增强交叉熵损失。幸运的是，我们可以通过创建自己的训练器来实现这一点！

#### 创建知识蒸馏训练器

要实现知识蒸馏，我们需要向`Trainer`基类添加一些内容：

- 新的超参数$\alpha$和$T$，它们控制蒸馏损失的相对权重以及标签概率分布应该被平滑的程度
- 微调过的教师模型，在我们的例子中是BERT-base
- 一个新的损失函数，将交叉熵损失与知识蒸馏损失结合起来

添加新的超参数非常简单，因为我们只需要继承`TrainingArguments`并将其作为新属性包含进来：

```python
from transformers import TrainingArguments

class DistillationTrainingArguments(TrainingArguments):
    def __init__(self, *args, alpha=0.5, temperature=2.0, **kwargs):
        super().__init__(*args, **kwargs)
        self.alpha = alpha
        self.temperature = temperature
```

对于训练器本身，我们需要一个新的损失函数。实现这一点的方法是通过继承Trainer类并重写`compute_loss()`方法，以包含知识蒸馏损失项$L_{KD}$。

```python
import torch.nn as nn
import torch.nn.functional as F
from transformers import Trainer

class DistillationTrainer(Trainer):
    def __init__(self, *args, teacher_model=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.teacher_model = teacher_model

    def compute_loss(self, model, inputs, return_outputs=False):
        outputs_stu = model(**inputs)
        # Extract cross-entropy loss and logits from student
        loss_ce = outputs_stu.loss
        logits_stu = outputs_stu.logits
        # Extract logits from teacher
        with torch.no_grad():
            outputs_tea = self.teacher_model(**inputs)
            logits_tea = outputs_tea.logits
        # Soften probabilities and compute distillation loss
        loss_fct = nn.KLDivLoss(reduction="batchmean")
        loss_kd = self.args.temperature ** 2 * loss_fct(
            F.log_softmax(logits_stu / self.args.temperature, dim=-1),
            F.softmax(logits_tea / self.args.temperature, dim=-1))
        # Return weighted student loss
        loss = self.args.alpha * loss_ce + (1. - self.args.alpha) * loss_kd
        return (loss, outputs_stu) if return_outputs else loss
```

让我们稍微解析一下这段代码。当我们实例化`DistillationTrainer`时，我们传入一个`teacher_model`参数，该参数是一个已经在我们任务上微调过的教师模型。接下来，在`compute_loss()`方法中，我们从学生和教师模型中提取logits，按温度进行缩放，然后用softmax进行归一化，最后传递给PyTorch的`nn.KLDivLoss()`函数来计算KL散度。`nn.KLDivLoss()`的一个特点是，它期望输入是log概率形式，而标签是普通概率形式。这就是为什么我们使用`F.log_softmax()`函数来归一化学生的logits，而教师的logits则通过标准softmax转换为概率。`nn.KLDivLoss()`中的`reduction=batchmean`参数指定了我们按批次维度对损失取平均值。

你也可以使用🤗 Transformers库的Keras API来执行知识蒸馏。为此，你需要实现一个自定义的`Distiller`类，该类重写`tf.keras.Model()`的`train_step()`、`test_step()`和`compile()`方法。具体实现示例请参阅Keras文档。

#### 选择一个好的学生模型初始化

现在我们有了自定义的训练器，你可能遇到的第一个问题是：我们应该为学生选择哪个预训练语言模型？通常，我们应该为学生选择一个更小的模型，以减少延迟和内存占用。文献中一个很好的经验法则是，当教师和学生属于相同的*模型类型*时，知识蒸馏效果最佳。$^9$ 一个可能的原因是，不同的模型类型（例如BERT和RoBERTa）可能具有不同的输出嵌入空间，这阻碍了学生模仿教师的能力。在我们的案例研究中，教师是BERT，因此DistilBERT是初始化学生的自然候选者，因为它减少了40%的参数，并且已被证明在下游任务上能取得强劲的结果。

首先，我们需要对查询进行分词和编码，因此让我们从DistilBERT实例化分词器，并创建一个简单的`tokenize_text()`函数来处理预处理：

```python
from transformers import AutoTokenizer

student_ckpt = "distilbert-base-uncased"
student_tokenizer = AutoTokenizer.from_pretrained(student_ckpt)

def tokenize_text(batch):
    return student_tokenizer(batch["text"], truncation=True)

clinc_enc = clinc.map(tokenize_text, batched=True, remove_columns=["text"])
clinc_enc = clinc_enc.rename_column("intent", "labels")
```

这里我们移除了text列，因为不再需要它，并且还将intent列重命名为labels，以便训练器可以自动检测。$^{10}$

现在我们已经处理了文本，接下来需要为我们的`DistillationTrainer`定义超参数和`compute_metrics()`函数。我们还将把所有模型推送到Hugging Face Hub，因此让我们先登录账户：

```python
from huggingface_hub import notebook_login

notebook_login()
```

> 9 Y. Kim and H. Awadalla, "FastFormers: Highly Efficient Transformer Models for Natural Language Understanding", (2020).

> 10 默认情况下，Trainer在分类任务上微调时会查找名为labels的列。你也可以通过指定TrainingArguments的label_names参数来覆盖此行为。

接下来，我们将定义训练期间要跟踪的指标。正如我们在性能基准测试中所做的那样，我们将使用准确率作为主要指标。这意味着我们可以在`DistillationTrainer`的`compute_metrics()`函数中重用我们的`accuracy_score()`函数：

```python
def compute_metrics(pred):
    predictions, labels = pred
    predictions = np.argmax(predictions, axis=1)
    return accuracy_score.compute(predictions=predictions, references=labels)
```

在这个函数中，来自序列建模头的预测以logits形式给出，因此我们使用`np.argmax()`函数找到最置信的类别预测，并将其与真实标签进行比较。

接下来我们需要定义训练参数。为了热身，我们将设置α = 1，看看DistilBERT在没有任何教师信号的情况下表现如何。$^{11}$ 然后我们将把微调后的模型推送到一个名为`distilbert-base-uncased-finetuned-clinc`的新仓库，因此我们只需在`DistillationTrainingArguments`的`output_dir`参数中指定即可：

```python
batch_size = 48

finetuned_ckpt = "distilbert-base-uncased-finetuned-clinc"
student_training_args = DistillationTrainingArguments(
    output_dir=finetuned_ckpt, evaluation_strategy = "epoch",
    num_train_epochs=5, learning_rate=2e-5,
    per_device_train_batch_size=batch_size,
    per_device_eval_batch_size=batch_size, alpha=1, weight_decay=0.01,
    push_to_hub=True)
```

我们还调整了一些默认超参数值，如训练轮数、权重衰减和学习率。接下来要做的是初始化学生模型。由于我们将使用训练器进行多次运行，我们将创建一个`student_init()`函数，以便在每次新运行时初始化模型。当我们将此函数传递给`DistillationTrainer`时，这将确保每次调用`train()`方法时都初始化一个新模型。

我们需要做的另一件事是为学生模型提供每个意图和标签ID之间的映射。这些映射可以从我们下载的BERT-base模型中获取：

```python
id2label = pipe.model.config.id2label
label2id = pipe.model.config.label2id
```

> 11 这种微调通用蒸馏语言模型的方法有时被称为“任务无关”蒸馏。

有了这些映射，我们现在可以使用我们在第3章和第4章中遇到的`AutoConfig`类创建一个自定义模型配置。让我们用它来为我们的学生创建一个包含标签映射信息的配置：

```python
from transformers import AutoConfig

num_labels = intents.num_classes
student_config = (AutoConfig
                  .from_pretrained(student_ckpt, num_labels=num_labels,
                                   id2label=id2label, label2id=label2id))
```

这里我们还指定了模型应该预期的类别数量。然后我们可以将此配置提供给`AutoModelForSequenceClassification`类的`from_pretrained()`函数，如下所示：

```python
import torch
from transformers import AutoModelForSequenceClassification

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

def student_init():
    return (AutoModelForSequenceClassification
            .from_pretrained(student_ckpt, config=student_config).to(device))
```

我们现在拥有了蒸馏训练器所需的所有要素，因此让我们加载教师模型并进行微调：

```python
teacher_ckpt = "transformersbook/bert-base-uncased-finetuned-clinc"
teacher_model = (AutoModelForSequenceClassification
                 .from_pretrained(teacher_ckpt, num_labels=num_labels)
                 .to(device))

distilbert_trainer = DistillationTrainer(model_init=student_init,
    teacher_model=teacher_model, args=student_training_args,
    train_dataset=clinc_enc['train'], eval_dataset=clinc_enc['validation'],
    compute_metrics=compute_metrics, tokenizer=student_tokenizer)

distilbert_trainer.train()
```

| Epoch | Training Loss | Validation Loss | Accuracy |
| :--- | :--- | :--- | :--- |
| 1 | 4.2923 | 3.289337 | 0.742258 |
| 2 | 2.6307 | 1.883680 | 0.828065 |
| 3 | 1.5483 | 1.158315 | 0.896774 |
| 4 | 1.0153 | 0.861815 | 0.909355 |
| 5 | 0.7958 | 0.777289 | 0.917419 |

验证集上92%的准确率与BERT-base教师达到的94%相比看起来相当不错。现在我们已经微调了DistilBERT，让我们将模型推送到Hub，以便以后可以重用：

#### 使用 Optuna 寻找优质超参数

为了找到 $\alpha$ 和 $T$ 的良好取值，我们可以在二维参数空间上进行网格搜索。但一个好得多的替代方案是使用 *Optuna*，<sup>12</sup> 它是一个专为这类任务设计的优化框架。Optuna 将搜索问题表述为一个目标函数，该函数通过多次 *试验* 进行优化。例如，假设我们希望最小化 Rosenbrock 的“香蕉函数”：

$$f(x, y) = (1 - x)^2 + 100(y - x^2)^2$$

这是优化框架的一个著名测试用例。如图 8-5 所示，该函数因其弯曲的等高线而得名，并在 $(x, y) = (1, 1)$ 处有一个全局最小值。找到这个山谷是一个简单的优化问题，但收敛到全局最小值则不然。

<sup>12</sup> T. Akiba 等人，“Optuna：下一代超参数优化框架”，(2019)。

![](img/5a3afccbac19a77dd92544d26c81e0e9_250_0.png)

图 8-5. 二元 Rosenbrock 函数图

在 Optuna 中，我们可以通过定义一个返回 $f(x, y)$ 值的 objective() 函数来找到 $f(x, y)$ 的最小值：

```python
def objective(trial):
    x = trial.suggest_float("x", -2, 2)
    y = trial.suggest_float("y", -2, 2)
    return (1 - x) ** 2 + 100 * (y - x ** 2) ** 2
```

trial.suggest_float 对象指定了要从中均匀采样的参数范围；Optuna 还提供了 suggest_int 和 suggest_categorical，分别用于整数和分类参数。Optuna 将多次试验收集为一个 study，因此要创建一个 study，我们只需将 objective() 函数传递给 study.optimize()，如下所示：

```python
import optuna

study = optuna.create_study()
study.optimize(objective, n_trials=1000)
```

study 完成后，我们可以如下找到最佳参数：

```python
study.best_params

{'x': 1.003024865971437, 'y': 1.00315167589307}
```

我们看到，经过一千次试验，Optuna 成功找到了与全局最小值相当接近的 $x$ 和 $y$ 值。要在 🤗 Transformers 中使用 Optuna，我们使用类似的逻辑，首先定义要优化的超参数空间。除了 $\alpha$ 和 $T$，我们还将包括训练轮数，如下所示：

```python
def hp_space(trial):
    return {"num_train_epochs": trial.suggest_int("num_train_epochs", 5, 10),
            "alpha": trial.suggest_float("alpha", 0, 1),
            "temperature": trial.suggest_int("temperature", 2, 20)}
```

使用 Trainer 运行超参数搜索非常简单；我们只需要指定要运行的试验次数和优化方向。因为我们希望获得最佳准确率，所以在 trainer 的 hyperparameter_search() 方法中指定 direction="maximize"，并传递超参数搜索空间，如下所示：

```python
best_run = distilbert_trainer.hyperparameter_search(
    n_trials=20, direction="maximize", hp_space=hp_space)
```

hyperparameter_search() 方法返回一个 BestRun 对象，其中包含被最大化的目标值（默认情况下是所有指标的总和）以及该次运行使用的超参数：

```python
print(best_run)
BestRun(run_id='1', objective=0.927741935483871,
hyperparameters={'num_train_epochs': 10, 'alpha': 0.12468168730193585,
'temperature': 7})
```

这个 α 值告诉我们，大部分训练信号来自知识蒸馏项。让我们用这些值更新训练参数，并运行最终的训练：

```python
for k,v in best_run.hyperparameters.items():
    setattr(student_training_args, k, v)

# 定义一个新的仓库来存储我们的蒸馏模型
distilled_ckpt = "distilbert-base-uncased-distilled-clinc"
student_training_args.output_dir = distilled_ckpt

# 使用最优参数创建一个新的 Trainer
distil_trainer = DistillationTrainer(model_init=student_init,
    teacher_model=teacher_model, args=student_training_args,
    train_dataset=clinc_enc['train'], eval_dataset=clinc_enc['validation'],
    compute_metrics=compute_metrics, tokenizer=student_tokenizer)

distil_trainer.train();
```

| 轮次 | 训练损失 | 验证损失 | 准确率 |
| :--- | :--- | :--- | :--- |
| 1 | 0.9031 | 0.574540 | 0.736452 |
| 2 | 0.4481 | 0.285621 | 0.874839 |
| 3 | 0.2528 | 0.179766 | 0.918710 |
| 4 | 0.1760 | 0.139828 | 0.929355 |
| 5 | 0.1416 | 0.121053 | 0.934839 |
| 6 | 0.1243 | 0.111640 | 0.934839 |
| 7 | 0.1133 | 0.106174 | 0.937742 |
| 8 | 0.1075 | 0.103526 | 0.938710 |
| 9 | 0.1039 | 0.101432 | 0.938065 |
| 10 | 0.1018 | 0.100493 | 0.939355 |

值得注意的是，尽管学生模型的参数数量几乎只有教师模型的一半，我们仍然成功地将其训练到与教师模型相当的准确率！让我们将模型推送到 Hub 以供将来使用：

```python
distil_trainer.push_to_hub("Training complete")
```

#### 对我们的蒸馏模型进行基准测试

现在我们有了一个准确的学生模型，让我们创建一个 pipeline 并重新进行基准测试，看看我们在测试集上的表现如何：

```python
distilled_ckpt = "transformersbook/distilbert-base-uncased-distilled-clinc"
pipe = pipeline("text-classification", model=distilled_ckpt)
optim_type = "Distillation"
pb = PerformanceBenchmark(pipe, clinc["test"], optim_type=optim_type)
perf_metrics.update(pb.run_benchmark())
```

模型大小 (MB) - 255.89
平均延迟 (ms) - 25.96 +/- 1.63
测试集准确率 - 0.868

为了将这些结果置于背景中，让我们也用 plot_metrics() 函数将它们可视化：

```python
plot_metrics(perf_metrics, optim_type)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_253_0.png)

正如预期的那样，与 DistilBERT 基准相比，模型大小和延迟基本保持不变，但准确率有所提高，甚至超过了教师模型的性能！解释这个惊人结果的一种方式是，教师模型可能没有像学生模型那样系统地进行微调。这很好，但我们实际上可以使用一种称为量化的技术进一步压缩我们的蒸馏模型。这就是下一节的主题。

### 使用量化使模型更快

我们现在看到，通过知识蒸馏，我们可以通过将信息从教师模型转移到更小的学生模型来降低运行推理的计算和内存成本。量化采用了一种不同的方法；它不是减少计算次数，而是通过使用低精度数据类型（如 8 位整数 (INT8) 而不是通常的 32 位浮点数 (FP32)）来表示权重和激活，从而使计算效率大大提高。减少位数意味着生成的模型需要更少的内存存储，并且像矩阵乘法这样的操作可以使用整数运算更快地执行。值得注意的是，这些性能提升可以在几乎没有准确率损失的情况下实现！

#### 浮点数与定点数入门

如今大多数Transformer模型都使用浮点数（通常是FP32或FP16与FP32的混合）进行预训练和微调，因为它们提供了所需的精度，以适应权重、激活值和梯度之间差异巨大的数值范围。像FP32这样的浮点数表示一个32位的序列，这些位按*符号*、*指数*和*尾数*进行分组。符号决定数字是正还是负，而尾数对应于有效数字的数量，这些数字使用某个固定基数（二进制通常为2，十进制通常为10）的指数进行缩放。

例如，数字137.035可以通过以下算术表示为十进制浮点数：

$$137.035 = (-1)^0 \times 1.37035 \times 10^2$$

其中1.37035是尾数，2是基数为10的指数。通过指数，我们可以表示非常广泛的实数范围，并且小数点可以相对于有效数字放置在任何位置（因此得名“浮点数”）。

然而，一旦模型训练完成，我们只需要前向传播来运行推理，因此我们可以在不影响太多精度的情况下降低数据类型的精度。对于神经网络，通常使用*定点格式*作为低精度数据类型，其中实数表示为*B*位整数，这些整数通过一个对所有相同类型变量都通用的因子进行缩放。例如，137.035可以表示为整数137,035，缩放因子为1/1,000。我们可以通过调整缩放因子来控制定点数的范围和精度。

量化背后的基本思想是，我们可以通过将每个张量中的浮点值$f$的范围$[f_{\max}, f_{\min}]$映射到一个更小的定点数$q$的范围$[q_{\max}, q_{\min}]$，并线性分布其间的所有值，从而“离散化”这些浮点值。从数学上讲，这种映射由以下方程描述：

$$f = \left( \frac{f_{\max} - f_{\min}}{q_{\max} - q_{\min}} \right) (q - Z) = S(q - Z)$$

其中缩放因子$S$是一个正浮点数，常数$Z$与$q$具有相同的类型，被称为*零点*，因为它对应于浮点值$f = 0$的量化值。请注意，该映射需要是*仿射*的，这样当我们反量化定点数时，才能得到浮点数。¹³ 转换的示意图如图8-6所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_255_0.png)

现在，Transformer（以及更广泛的深度神经网络）是量化主要候选对象的主要原因之一是，权重和激活值往往取值在相对较小的范围内。这意味着我们不必将整个可能的FP32数字范围压缩到，例如，由INT8表示的2⁸ = 256个数字中。为了理解这一点，让我们从我们的蒸馏模型中挑选一个注意力权重矩阵，并绘制其值的频率分布：

```python
import matplotlib.pyplot as plt

state_dict = pipe.model.state_dict()
weights = state_dict["distilbert.transformer.layer.0.attention.out_lin.weight"]
plt.hist(weights.flatten().numpy(), bins=250, range=(-0.3,0.3), edgecolor="C0")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_255_1.png)

> ¹³ 仿射映射只是你熟悉的神经网络线性层中 y = Ax + b 映射的一个花哨名称。

如我们所见，权重的值分布在零附近的小范围$[-0.1, 0.1]$内。现在，假设我们想将这个张量量化为有符号的8位整数。在这种情况下，我们整数的可能值范围是$[q_{\max}, q_{\min}] = [-128, 127]$。零点与FP32的零点重合，缩放因子根据前面的方程计算：

```python
zero_point = 0
scale = (weights.max() - weights.min()) / (127 - (-128))
```

要获得量化后的张量，我们只需要反转映射$q = f/S + Z$，将值限制在范围内，四舍五入到最接近的整数，并使用`Tensor.char()`函数将结果表示为`torch.int8`数据类型：

```python
(weights / scale + zero_point).clamp(-128, 127).round().char()
```

```
tensor([[ -5,  -8,   0,  ...,  -6,  -4,   8],
        [  8,   3,   1,  ...,  -4,   7,   0],
        [ -9,  -6,   5,  ...,   1,   5,  -3],
        ...,
        [  6,   0,  12,  ...,   0,   6,  -1],
        [  0,  -2, -12,  ...,  12,  -7, -13],
        [-13,  -1, -10,  ...,   8,   2,  -2]], dtype=torch.int8)
```

太好了，我们刚刚量化了第一个张量！在PyTorch中，我们可以使用`quantize_per_tensor()`函数以及针对整数算术运算优化的量化数据类型`torch.qint`来简化转换：

```python
from torch import quantize_per_tensor

dtype = torch.qint8
quantized_weights = quantize_per_tensor(weights, scale, zero_point, dtype)
quantized_weights.int_repr()
```

```
tensor([[ -5,  -8,   0,  ...,  -6,  -4,   8],
        [  8,   3,   1,  ...,  -4,   7,   0],
        [ -9,  -6,   5,  ...,   1,   5,  -3],
        ...,
        [  6,   0,  12,  ...,   0,   6,  -1],
        [  0,  -2, -12,  ...,  12,  -7, -13],
        [-13,  -1, -10,  ...,   8,   2,  -2]], dtype=torch.int8)
```

图8-7中的图表非常清楚地显示了仅精确映射部分权重值并对其余值进行四舍五入所引起的离散化。

![](img/5a3afccbac19a77dd92544d26c81e0e9_257_0.png)

图8-7. 量化对Transformer权重的影响

为了完善我们的小分析，让我们比较一下使用FP32和INT8值计算两个权重张量乘法所需的时间。对于FP32张量，我们可以使用PyTorch方便的@运算符进行乘法：

```python
%%timeit
weights @ weights
```

```
393 µs ± 3.84 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

对于量化后的张量，我们需要QFunctional包装器类，以便我们可以使用特殊的torch.qint8数据类型执行操作：

```python
from torch.nn.quantized import QFunctional

q_fn = QFunctional()
```

这个类支持各种基本操作，比如加法，在我们的例子中，我们可以这样计时量化张量的乘法：

```python
%%timeit
q_fn.mul(quantized_weights, quantized_weights)
```

```
23.3 µs ± 298 ns per loop (mean ± std. dev. of 7 runs, 10000 loops each)
```

与我们的FP32计算相比，使用INT8张量几乎快了100倍！通过使用专用后端来高效运行量化操作，可以获得更大的收益。截至本书撰写时，PyTorch支持：

- 支持AVX2或更高版本的x86 CPU
- ARM CPU（通常在移动/嵌入式设备中发现）

由于INT8数字的位数比FP32数字少四倍，量化还将内存存储需求减少了最多四倍。在我们的简单示例中，我们可以通过使用`Tensor.storage()`函数和Python `sys`模块的`getsizeof()`函数比较权重张量及其量化版本的底层存储大小来验证这一点：

```python
import sys

sys.getsizeof(weights.storage()) / sys.getsizeof(quantized_weights.storage())
```

```
3.999633833760527
```

对于全规模的Transformer，实际压缩率取决于哪些层被量化（正如我们将在下一节看到的，通常只有线性层会被量化）。

那么量化有什么缺点呢？改变模型中所有计算的精度会在模型计算图的每个点引入微小的扰动，这些扰动可能会累积并影响模型的性能。有几种量化模型的方法，每种方法都有其优缺点。对于深度神经网络，通常有三种主要的量化方法：

*动态量化*
使用动态量化时，训练期间不做任何更改，调整仅在推理时进行。与我们将要讨论的所有量化方法一样，模型的权重在推理前被转换为INT8。除了权重，模型的激活值也会被量化。这种方法是动态的，因为量化是即时发生的。这意味着所有矩阵乘法都可以使用高度优化的INT8函数来计算。在本文讨论的所有量化方法中，动态量化是最简单的。然而，使用动态量化时，激活值以浮点格式写入和读取内存。这种整数和浮点数之间的转换可能成为性能瓶颈。

*静态量化*
我们可以通过预先计算量化方案来避免转换为浮点数，而不是即时计算激活值的量化。静态量化通过在推理前观察代表性数据样本上的激活模式来实现这一点。计算出理想的量化方案并保存。这使我们能够跳过INT8和FP32值之间的转换，从而加快计算速度。然而，它需要访问良好的数据样本，并在流程中引入了一个额外的步骤，因为现在我们需要在执行推理之前训练并确定量化方案。还有一个方面是静态量化没有解决的：训练和推理期间精度的差异，这导致模型指标（例如准确率）的性能下降。

#### 量化感知训练

通过在训练期间对FP32值进行“伪”量化，可以有效模拟量化的效果。训练时不使用INT8值，而是将FP32值进行舍入以模拟量化效果。这一过程在前向和反向传播中均会执行，并且相比静态和动态量化，能在模型指标方面提升性能。

运行Transformer模型推理的主要瓶颈在于这些模型中海量权重所带来的计算量和内存带宽需求。因此，动态量化目前是NLP领域基于Transformer模型的最佳方案。在较小的计算机视觉模型中，限制因素是激活值的内存带宽，这就是为什么通常使用静态量化（或者在性能下降过于显著时使用量化感知训练）。

在PyTorch中实现动态量化非常简单，只需一行代码即可完成：

```python
from torch.quantization import quantize_dynamic

model_ckpt = "transformersbook/distilbert-base-uncased-distilled-clinc"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = (AutoModelForSequenceClassification
         .from_pretrained(model_ckpt).to("cpu"))

model_quantized = quantize_dynamic(model, {nn.Linear}, dtype=torch.qint8)
```

这里我们将全精度模型传递给`quantize_dynamic()`，并指定模型中需要量化的PyTorch层类集合。`dtype`参数指定目标精度，可以是`fp16`或`qint8`。一个良好的实践是选择在评估指标方面你能容忍的最低精度。在本章中，我们将使用INT8，正如我们很快将看到的，这对模型的准确性影响很小。

#### 基准测试我们的量化模型

模型量化完成后，让我们将其通过基准测试并可视化结果：

```python
pipe = pipeline("text-classification", model=model_quantized,
                tokenizer=tokenizer)
optim_type = "Distillation + quantization"
pb = PerformanceBenchmark(pipe, clinc["test"], optim_type=optim_type)
perf_metrics.update(pb.run_benchmark())

Model size (MB) - 132.40
Average latency (ms) - 12.54 +/- 0.73
Accuracy on test set - 0.876
```

```python
plot_metrics(perf_metrics, optim_type)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_260_0.png)

很好，量化模型的大小几乎只有我们蒸馏模型的一半，甚至准确性还略有提升！让我们看看是否能通过一个名为ONNX Runtime的强大框架将优化推向极限。

### 使用ONNX和ONNX Runtime优化推理

ONNX是一个开放标准，它定义了一组通用的算子和一种通用的文件格式，用于在包括PyTorch和TensorFlow在内的多种框架中表示深度学习模型。¹⁴ 当模型导出为ONNX格式时，这些算子被用来构建一个计算图（通常称为*中间表示*），该图表示数据在神经网络中的流动。**图8-8**展示了BERT-base模型的这样一个图示例，其中每个节点接收一些输入，执行如Add或Squeeze等操作，然后将输出传递给下一组节点。

¹⁴ 有一个单独的标准称为ONNX-ML，专为随机森林和Scikit-learn等传统机器学习模型及框架设计。

![](img/5a3afccbac19a77dd92544d26c81e0e9_261_0.png)

图8-8. 在Netron中可视化的BERT-base模型ONNX图的一部分

通过暴露具有标准化算子和数据类型的图，ONNX使得在不同框架之间切换变得容易。例如，在PyTorch中训练的模型可以导出为ONNX格式，然后导入到TensorFlow中（反之亦然）。

ONNX真正大放异彩的地方在于它与专用加速器（如ONNX Runtime，简称ORT）结合使用时。¹⁵ ORT提供了通过算子融合和常量折叠等技术优化ONNX图的工具，¹⁶ 并定义了一个*执行提供者*接口，允许你在不同类型的硬件上运行模型。这是一个强大的抽象。图8-9展示了ONNX和ORT生态系统的高层架构。

¹⁵ 其他流行的加速器包括NVIDIA的TensorRT和Apache TVM。

¹⁶ 融合操作涉及将一个算子（通常是激活函数）合并到另一个算子中，以便它们可以一起执行。例如，假设我们想对矩阵乘积*A × B*应用一个激活函数*f*。通常，乘积的结果需要在计算激活函数之前写回GPU内存。算子融合允许我们在单个步骤中计算*f(A × B)*。常量折叠指的是在编译时（而非运行时）计算常量表达式的过程。

238 | 第8章：让Transformer在生产环境中高效运行

![](img/5a3afccbac19a77dd92544d26c81e0e9_262_0.png)

图8-9. ONNX和ONNX Runtime生态系统架构（由ONNX Runtime团队提供）

要查看ORT的实际应用，我们首先需要将蒸馏模型转换为ONNX格式。🤗 Transformers库有一个内置函数`convert_graph_to_onnx.convert()`，它通过以下步骤简化了该过程：

1. 将模型初始化为Pipeline。
2. 通过pipeline运行占位符输入，以便ONNX可以记录计算图。
3. 定义动态轴以处理动态序列长度。
4. 保存带有网络参数的图。

要使用此函数，我们首先需要为ONNX设置一些OpenMP环境变量：

```python
import os
from psutil import cpu_count

os.environ["OMP_NUM_THREADS"] = f"{cpu_count()}"
os.environ["OMP_WAIT_POLICY"] = "ACTIVE"
```

OpenMP是一个为开发高度并行化应用程序而设计的API。`OMP_NUM_THREADS`环境变量设置ONNX Runtime中并行计算使用的线程数，而`OMP_WAIT_POLICY=ACTIVE`指定等待线程应处于活动状态（即使用CPU处理器周期）。

接下来，让我们将蒸馏模型转换为ONNX格式。这里我们需要指定参数`pipeline_name="text-classification"`，因为`convert()`在转换过程中会将模型包装在🤗 Transformers的`pipeline()`函数中。除了`model_ckpt`，我们还需要传递分词器来初始化pipeline：

```python
from transformers.convert_graph_to_onnx import convert

model_ckpt = "transformersbook/distilbert-base-uncased-distilled-clinc"
onnx_model_path = Path("onnx/model.onnx")
convert(framework="pt", model=model_ckpt, tokenizer=tokenizer,
        output=onnx_model_path, opset=12, pipeline_name="text-classification")
```

ONNX使用*算子集*将不可变的算子规范分组在一起，因此`opset=12`对应于特定版本的ONNX库。

现在模型已保存，我们需要创建一个`InferenceSession`实例来向模型输入数据：

```python
from onnxruntime import (GraphOptimizationLevel, InferenceSession,
                         SessionOptions)

def create_model_for_provider(model_path, provider="CPUExecutionProvider"):
    options = SessionOptions()
    options.intra_op_num_threads = 1
    options.graph_optimization_level = GraphOptimizationLevel.ORT_ENABLE_ALL
    session = InferenceSession(str(model_path), options, providers=[provider])
    session.disable_fallback()
    return session

onnx_model = create_model_for_provider(onnx_model_path)
```

现在当我们调用`onnx_model.run()`时，可以从ONNX模型获取类别logits。让我们用测试集中的一个例子来测试一下。由于`convert()`的输出告诉我们ONNX只期望`input_ids`和`attention_mask`作为输入，我们需要从样本中删除标签列：

```python
inputs = clinc_enc["test"][:1]
del inputs["labels"]
logits_onnx = onnx_model.run(None, inputs)[0]
logits_onnx.shape

(1, 151)
```

一旦我们有了logits，就可以通过取argmax轻松获得预测标签：

```python
np.argmax(logits_onnx)

61
```

这确实与真实标签一致：

```python
clinc_enc["test"][0]["labels"]

61
```

ONNX模型与`text-classification`管道不兼容，因此我们将创建自己的类来模拟其核心行为：

from scipy.special import softmax

class OnnxPipeline:
    def __init__(self, model, tokenizer):
        self.model = model
        self.tokenizer = tokenizer

    def __call__(self, query):
        model_inputs = self.tokenizer(query, return_tensors="pt")
        inputs_onnx = {k: v.cpu().detach().numpy()
                       for k, v in model_inputs.items()}
        logits = self.model.run(None, inputs_onnx)[0][0, :]
        probs = softmax(logits)
        pred_idx = np.argmax(probs).item()
        return [{"label": intents.int2str(pred_idx), "score": probs[pred_idx]}]

然后我们可以在一个简单的查询上测试这个管道，看看是否能恢复 `car_rental` 意图：

```
pipe = OnnxPipeline(onnx_model, tokenizer)
pipe(query)
[{'label': 'car_rental', 'score': 0.7848334}]
```

很好，我们的管道按预期工作。下一步是为 ONNX 模型创建一个性能基准。在这里，我们可以基于之前使用 `PerformanceBenchmark` 类所做的工作，只需重写 `compute_size()` 方法，而保持 `compute_accuracy()` 和 `time_pipeline()` 方法不变。我们需要重写 `compute_size()` 方法的原因是，我们不能依赖 `state_dict` 和 `torch.save()` 来测量模型大小，因为 `onnx_model` 从技术上讲是一个 ONNX InferenceSession 对象，无法访问 PyTorch 的 `nn.Module` 的属性。无论如何，最终的逻辑很简单，可以如下实现：

```
class OnnxPerformanceBenchmark(PerformanceBenchmark):
    def __init__(self, *args, model_path, **kwargs):
        super().__init__(*args, **kwargs)
        self.model_path = model_path

    def compute_size(self):
        size_mb = Path(self.model_path).stat().st_size / (1024 * 1024)
        print(f"Model size (MB) - {size_mb:.2f}")
        return {"size_mb": size_mb}
```

使用我们的新基准，让我们看看蒸馏模型转换为 ONNX 格式后的表现：

```
optim_type = "Distillation + ORT"
pb = OnnxPerformanceBenchmark(pipe, clinc["test"], optim_type,
                              model_path="onnx/model.onnx")
perf_metrics.update(pb.run_benchmark())
```

```
Model size (MB) - 255.88
Average latency (ms) - 21.02 +/- 0.55
Accuracy on test set - 0.868

plot_metrics(perf_metrics, optim_type)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_265_0.png)

值得注意的是，转换为 ONNX 格式并使用 ONNX Runtime 已经提升了我们蒸馏模型（即图中的“Distillation”圆圈）的延迟性能！让我们看看是否能通过添加量化来进一步提升性能。

与 PyTorch 类似，ORT 提供了三种量化模型的方法：动态量化、静态量化和量化感知训练。就像我们对 PyTorch 所做的那样，我们将对蒸馏模型应用动态量化。在 ORT 中，量化通过 `quantize_dynamic()` 函数实现，该函数需要一个待量化的 ONNX 模型路径、一个保存量化模型的目标路径，以及要将权重降低到的数据类型：

```
from onnxruntime.quantization import quantize_dynamic, QuantType

model_input = "onnx/model.onnx"
model_output = "onnx/model.quant.onnx"
quantize_dynamic(model_input, model_output, weight_type=QuantType.QInt8)
```

现在模型已经量化，让我们通过基准测试来运行它：

```
onnx_quantized_model = create_model_for_provider(model_output)
pipe = OnnxPipeline(onnx_quantized_model, tokenizer)
optim_type = "Distillation + ORT (quantized)"
pb = OnnxPerformanceBenchmark(pipe, clinc["test"], optim_type,
                               model_path=model_output)
perf_metrics.update(pb.run_benchmark())
```

```
Model size (MB) - 64.20
Average latency (ms) - 9.24 +/- 0.29
Accuracy on test set - 0.877

plot_metrics(perf_metrics, optim_type)
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_266_0.png)

与从 PyTorch 量化获得的模型（蒸馏 + 量化点）相比，ORT 量化将模型大小和延迟都降低了约 30%。其中一个原因是 PyTorch 只优化了 `nn.Linear` 模块，而 ONNX 也量化了嵌入层。从图中我们还可以看到，对我们的蒸馏模型应用 ORT 量化，与我们的 BERT 基线相比，获得了近三倍的性能提升！

这结束了我们对加速 Transformer 推理技术的分析。我们已经看到，诸如量化之类的方法通过降低表示的精度来减小模型大小。另一种减小大小的策略是完全移除一些权重。这种技术被称为*权重剪枝*，它是下一节的重点。

### 使用权重剪枝使模型更稀疏

到目前为止，我们已经看到知识蒸馏和权重量化在为推理生成更快模型方面非常有效，但在某些情况下，你可能还对模型的内存占用有很强的约束。例如，如果我们的产品经理突然决定我们的文本助手需要部署在移动设备上，那么我们需要我们的意图分类器占用尽可能小的存储空间。为了全面介绍压缩方法，让我们看看如何通过识别和移除网络中不重要的权重来减少模型中的参数数量。

#### 深度神经网络中的稀疏性

如图 8-10 所示，剪枝背后的主要思想是在训练过程中逐渐移除权重连接（以及可能的神经元），使模型逐渐变得更稀疏。由此产生的剪枝模型具有更少的非零参数，然后可以存储在紧凑的稀疏矩阵格式中。剪枝也可以与量化结合以获得进一步的压缩。

![](img/5a3afccbac19a77dd92544d26c81e0e9_267_0.png)

#### 权重剪枝方法

从数学上讲，大多数权重剪枝方法的工作方式是计算一个*重要性分数*矩阵 **S**，然后根据重要性选择前 *k* 百分比的权重：

$$\text{Top}_k(\mathbf{S})_{ij} = \begin{cases} 1 & \text{if } S_{ij} \text{ in top } k\% \\ 0 & \text{otherwise} \end{cases}$$

实际上，*k* 作为一个新的超参数来控制模型中的稀疏度——即值为零的权重的比例。较低的 *k* 值对应于更稀疏的矩阵。然后，我们可以根据这些分数定义一个*掩码矩阵* **M**，该矩阵在前向传播过程中用某个输入 $x_i$ 掩盖权重 $W_{ij}$，并有效地创建一个激活 $a_i$ 的稀疏网络：

$$a_i = \sum_k W_{ik} M_{ik} x_k$$

正如在半开玩笑的“Optimal Brain Surgeon”论文中所讨论的，$^{17}$ 每种剪枝方法的核心是一组需要考虑的问题：

- 应该消除哪些权重？
- 应该如何调整剩余的权重以获得最佳性能？
- 如何以计算高效的方式进行这种网络剪枝？

这些问题的答案决定了分数矩阵 $\mathbf{S}$ 的计算方式，因此让我们首先看看最早也是最受欢迎的剪枝方法之一：幅度剪枝。

#### 幅度剪枝

顾名思义，幅度剪枝根据权重的幅度计算分数 $\mathbf{S} = \left( \left| W_{ij} \right| \right)_{1 \leq i, j \leq n}$，然后从 $\mathbf{M} = \text{Top}_k(\mathbf{S})$ 推导出掩码。在文献中，通常以迭代方式应用幅度剪枝，首先训练模型以学习哪些连接是重要的，并剪枝最不重要的权重。$^{18}$ 然后重新训练稀疏模型，并重复该过程，直到达到所需的稀疏度。

这种方法的一个缺点是计算量大：在剪枝的每一步，我们都需要将模型训练到收敛。因此，通常最好在若干步 $N$ 之后，将初始稀疏度 $s_i$（通常为零）逐渐增加到最终值 $s_f$：$^{19}$

$$s_t = s_f + (s_i - s_f) \left( 1 - \frac{t - t_0}{N \Delta t} \right)^3 \quad \text{for } t \in \{t_0, t_0 + \Delta t, ..., t_0 + N \Delta t\}$$

这里的想法是每 $\Delta t$ 步更新一次二进制掩码 $\mathbf{M}$，以允许被掩盖的权重在训练期间重新激活，并从剪枝过程可能引起的任何精度损失中恢复。如图 8-11 所示，立方因子意味着权重剪枝的速率在早期阶段（当冗余权重数量较多时）最高，并逐渐减慢。

$^{17}$ B. Hassibi and D. Stork, “Second Order Derivatives for Network Pruning: Optimal Brain Surgeon,” *Proceedings of the 5th International Conference on Neural Information Processing Systems* (November 1992): 164–171, https://papers.nips.cc/paper/1992/hash/303ed4c69846ab36c2904d3ba8573050-Abstract.html.
$^{18}$ S. Han et al., “Learning Both Weights and Connections for Efficient Neural Networks”, (2015).
$^{19}$ M. Zhu and S. Gupta, “To Prune, or Not to Prune: Exploring the Efficacy of Pruning for Model Compression”, (2017).

#### 运动剪枝

运动剪枝背后的基本思想是在微调过程中*逐步*移除权重，使模型变得*逐渐稀疏*。其关键创新在于，权重和分数都在微调过程中学习。因此，运动剪枝中的分数并非直接从权重推导而来（如幅度剪枝那样），而是任意的，并像任何其他神经网络参数一样通过梯度下降学习。这意味着在反向传播过程中，我们还需要追踪损失 $L$ 关于分数 $S_{ij}$ 的梯度。

一旦分数学习完成，使用 $\mathbf{M} = \text{Top}_k(\mathbf{S})$ 生成二进制掩码就变得简单直接了。²¹

运动剪枝背后的直觉是，那些从零开始“移动”幅度最大的权重是最重要的，需要保留。换句话说，正权重在微调过程中增加（负权重则相反），这等同于说分数随着权重远离零而增加。如图 8-12 所示，这种行为与幅度剪枝不同，后者选择*离零最远*的权重作为最重要的权重。

![](img/5a3afccbac19a77dd92544d26c81e0e9_270_0.png)

图 8-12. 幅度剪枝（左）和运动剪枝（右）移除权重的比较

这两种剪枝方法之间的差异在剩余权重的分布中也很明显。如图 8-13 所示，幅度剪枝产生两个权重簇，而运动剪枝产生更平滑的分布。

截至本书撰写时，🤗 Transformers 尚未直接支持剪枝方法。幸运的是，有一个名为 *Neural Networks Block Movement Pruning* 的巧妙库实现了其中许多想法，如果内存限制是一个问题，我们建议查看它。

![](img/5a3afccbac19a77dd92544d26c81e0e9_271_0.png)

图 8-13. 幅度剪枝 (MaP) 和运动剪枝 (MvP) 剩余权重的分布

## 结论

我们已经看到，优化 Transformer 以部署到生产环境涉及两个维度的压缩：延迟和内存占用。从微调模型开始，我们应用了蒸馏、量化以及通过 ORT 进行的优化，显著降低了这两者。特别是，我们发现通过 ORT 进行量化和转换以最小的努力带来了最大的收益。

尽管剪枝是减少 Transformer 模型存储大小的有效策略，但当前硬件并未针对稀疏矩阵运算进行优化，这限制了该技术的实用性。然而，这是一个活跃的研究领域，等到本书上架时，其中许多限制可能已经解决。

那么，接下来该怎么做？本章中的所有技术都可以应用于其他任务，例如问答、命名实体识别或语言建模。如果你发现自己难以满足延迟要求，或者你的模型消耗了所有计算预算，我们建议尝试其中一种技术。

在下一章中，我们将从性能优化转向探讨每位数据科学家最头疼的问题：处理极少甚至没有标签的数据。

# 第 9 章

## 处理极少甚至没有标签的数据

有一个问题深深植根于每位数据科学家的脑海中，通常是他们在新项目开始时首先问的问题：有标注数据吗？答案往往是“没有”或“有一点点”，随后客户期望你团队的高级机器学习模型仍然表现良好。由于在非常小的数据集上训练模型通常不会产生好的结果，一个显而易见的解决方案是标注更多数据。然而，这需要时间，而且可能非常昂贵，特别是如果每次标注都需要领域专业知识来验证。

幸运的是，有几种方法非常适合处理极少甚至没有标签的数据！你可能已经熟悉其中一些，例如*零样本*或*少样本学习*，正如 GPT-3 仅用几十个示例就能执行各种任务的惊人能力所证明的那样。

通常，性能最佳的方法取决于任务、可用数据量以及其中已标注数据的比例。[图 9-1](Figure 9-1) 中的决策树可以帮助我们选择最合适的方法。

![](img/5a3afccbac19a77dd92544d26c81e0e9_273_0.png)

图 9-1. 在缺乏大量标注数据时可用于提高模型性能的几种技术

让我们逐步浏览这个决策树：

1.  *你有标注数据吗？*
    即使只有少量标注样本，也会影响哪种方法最有效。如果你完全没有标注数据，可以从零样本学习方法开始，这通常能建立一个强大的基线。

2.  *有多少标签？*
    如果有标注数据可用，决定因素是数量多少。如果你有大量训练数据可用，可以使用第 2 章讨论的标准微调方法。

3.  *你有未标注数据吗？*
    如果你只有少量标注样本，但能访问大量未标注数据，这将大有帮助。如果你能访问未标注数据，可以在训练分类器之前使用它来微调语言模型，或者使用更复杂的方法，如无监督数据增强 (UDA) 或不确定性感知自训练 (UST)。¹ 如果你没有任何未标注数据可用，你就没有标注更多数据的选择。在这种情况下，你可以使用少样本学习，或者使用预训练语言模型的嵌入进行最近邻搜索查找。

¹ Q. Xie et al., “Unsupervised Data Augmentation for Consistency Training”, (2019); S. Mukherjee and A.H. Awadallah, “Uncertainty-Aware Self-Training for Few-Shot Text Classification”, (2020).

在本章中，我们将通过解决许多支持团队（使用 Jira 或 GitHub 等问题跟踪器协助用户）面临的常见问题来逐步完成这个决策树：根据问题描述为问题添加元数据标签。这些标签可能定义问题类型、导致问题的产品，或负责处理报告问题的团队。自动化此过程可以对生产力产生重大影响，并使支持团队能够专注于帮助用户。作为贯穿全章的示例，我们将使用与一个流行的开源项目相关的 GitHub 问题：🤗 Transformers！现在让我们看看这些问题包含哪些信息，如何定义任务，以及如何获取数据。

![](img/5a3afccbac19a77dd92544d26c81e0e9_274_0.png)

本章介绍的方法对于文本分类效果很好，但对于处理更复杂的任务，如命名实体识别、问答或摘要，可能需要其他技术，例如数据增强。

### 构建 GitHub 问题标签器

如果你导航到 🤗 Transformers 仓库的 Issues 标签页，你会看到如图 9-2 所示的问题，其中包含标题、描述以及一组描述问题的标签或标记。这表明了一种定义监督学习任务的自然方式：给定问题的标题和描述，预测一个或多个标签。由于每个问题可以分配可变数量的标签，这意味着我们正在处理一个*多标签文本分类*问题。这通常比我们在第 2 章遇到的多类问题更具挑战性，后者中每条推文只被分配一种情绪。

#### 获取数据

为了获取所有仓库的议题，我们将使用 [GitHub REST API](https://docs.github.com/en/rest) 来轮询 [Issues 端点](https://docs.github.com/en/rest/issues/issues)。该端点返回一个 JSON 对象列表，每个对象包含大量关于当前议题的字段，包括其状态（开放或关闭）、谁创建了议题，以及我们在图 9-2 中看到的标题、正文和标签。

由于获取所有议题需要一些时间，我们在这本书的 [GitHub 仓库](https://github.com/huggingface/notebooks) 中提供了一个 `github-issues-transformers.jsonl` 文件，以及一个 `fetch_issues()` 函数，你可以用它来自己下载数据。

GitHub REST API 将拉取请求视为议题，因此我们的数据集包含两者的混合。为了简单起见，我们将为这两种类型的议题开发我们的分类器，尽管在实践中，你可能考虑构建两个独立的分类器，以便对模型性能进行更细粒度的控制。

现在我们知道了如何获取数据，让我们来看看如何清理它。

#### 准备数据

一旦我们下载了所有议题，我们就可以使用 Pandas 加载它们：

```python
import pandas as pd

dataset_url = "https://git.io/nlp-with-transformers"
df_issues = pd.read_json(dataset_url, lines=True)
print(f"DataFrame shape: {df_issues.shape}")
DataFrame shape: (9930, 26)
```

我们的数据集中有近 10,000 个议题，通过查看单行数据，我们可以看到从 GitHub API 检索到的信息包含许多字段，如 URL、ID、日期、用户、标题、正文以及标签：

```python
cols = ["url", "id", "title", "user", "labels", "state", "created_at", "body"]
df_issues.loc[2, cols].to_frame()
```

| | 2 |
|---|---|
| url | https://api.github.com/repos/huggingface/trans... |
| id | 849529761 |
| title | [DeepSpeed] ZeRO stage 3 integration: getting ... |
| user | {'login': 'stas00', 'id': 10676103, 'node_id':... |
| labels | [{'id': 2659267025, 'node_id': 'MDU6TGFiZWwyNj... |
| state | open |
| created_at | 2021-04-02 23:40:42 |
| body | **[This is not yet alive, preparing for the re... |

我们感兴趣的是标签列，每一行包含一个 JSON 对象列表，其中包含每个标签的元数据：

```json
[
  {
    "id": 2659267025,
    "node_id": "MDU6TGFiZWwyNjU5MjY3MDI1",
    "url": "https://api.github.com/repos/huggingface...",
    "name": "DeepSpeed",
    "color": "4D34F7",
    "default": false,
    "description": ""
  }
]
```

出于我们的目的，我们只对每个标签对象的 name 字段感兴趣，因此让我们用仅包含标签名称的内容覆盖 labels 列：

```python
df_issues["labels"] = (df_issues["labels"]
                        .apply(lambda x: [meta["name"] for meta in x]))
df_issues[["labels"]].head()
```

| | labels |
|---|---|
| 0 | [] |
| 1 | [] |
| 2 | [DeepSpeed] |
| 3 | [] |
| 4 | [] |

现在 labels 列中的每一行都是一个 GitHub 标签列表，因此我们可以计算每一行的长度，以找出每个议题的标签数量：

```python
df_issues["labels"].apply(lambda x : len(x)).value_counts().to_frame().T
```

| | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| labels | 6440 | 3057 | 305 | 100 | 25 | 3 |

这表明大多数议题有零个或一个标签，拥有多个标签的议题要少得多。接下来，让我们看看数据集中出现频率最高的前 10 个标签。在 Pandas 中，我们可以通过“展开” labels 列来实现这一点，这样列表中的每个标签都成为一行，然后简单地计算每个标签的出现次数：

```python
df_counts = df_issues["labels"].explode().value_counts()
print(f"Number of labels: {len(df_counts)}")
# Display the top-8 label categories
df_counts.to_frame().head(8).T
```

Number of labels: 65

| | wontfix | model card | Core: Tokenization | New model | Core: Modeling | Help wanted | Good First Issue | Usage |
|---|---|---|---|---|---|---|---|---|
| labels | 2284 | 649 | 106 | 98 | 64 | 52 | 50 | 46 |

我们可以看到数据集中有 65 个唯一的标签，并且类别非常不平衡，wontfix 和 model card 是最常见的标签。为了使分类问题更易于处理，我们将专注于为标签子集构建一个标注器。例如，一些标签，如 Good First Issue 或 Help Wanted，可能很难从议题描述中预测出来，而其他标签，如 model card，可以通过一个简单的规则来分类，该规则检测何时在 Hugging Face Hub 上添加了模型卡片。

以下代码过滤了我们将要处理的标签子集，并对名称进行了标准化，使其更易于阅读：

```python
label_map = {"Core: Tokenization": "tokenization",
             "New model": "new model",
             "Core: Modeling": "model training",
             "Usage": "usage",
             "Core: Pipeline": "pipeline",
             "TensorFlow": "tensorflow or tf",
             "PyTorch": "pytorch",
             "Examples": "examples",
             "Documentation": "documentation"}

def filter_labels(x):
    return [label_map[label] for label in x if label in label_map]

df_issues["labels"] = df_issues["labels"].apply(filter_labels)
all_labels = list(label_map.values())
```

现在让我们看看新标签的分布：

```python
df_counts = df_issues["labels"].explode().value_counts()
df_counts.to_frame().T
```

| | tokenization | new model | model training | usage | pipeline | tensorflow or tf | pytorch | documentation | examples |
|---|---|---|---|---|---|---|---|---|---|
| labels | 106 | 98 | 64 | 46 | 42 | 41 | 37 | 28 | 24 |

在本章后面，我们会发现将未标记的议题作为一个单独的训练集很有用，因此让我们创建一个新列来指示议题是否未标记：

```python
df_issues["split"] = "unlabeled"
mask = df_issues["labels"].apply(lambda x: len(x)) > 0
df_issues.loc[mask, "split"] = "labeled"
df_issues["split"].value_counts().to_frame()
```

| | split |
|---|---|
| unlabeled | 9489 |
| labeled | 441 |

现在让我们看一个例子：

```python
for column in ["title", "body", "labels"]:
    print(f"{column}: {df_issues[column].iloc[26][:500]}\n")
```

title: Add new CANINE model

body: # ⭐ New model addition

## Model description

Google recently proposed a new **C**haracter **A**rchitecture with **N**o tokenization **I**n **N**eural **E**ncoders architecture (CANINE). Not only the title is exciting:

Pipelined NLP systems have largely been superseded by end-to-end neural modeling, yet nearly all commonly-used models still require an explicit tokenization step. While recent tokenization approaches based on data-derived subword lexicons are less brittle than manually en

labels: ['new model']

在这个例子中，提出了一个新的模型架构，因此 new model 标签是合理的。我们还可以看到标题包含对我们的分类器有用的信息，因此让我们将其与正文字段中的议题描述连接起来：

```python
df_issues["text"] = (df_issues
                    .apply(lambda x: x["title"] + "\n\n" + x["body"], axis=1))
```

在查看其余数据之前，让我们检查数据中是否有任何重复项，并使用 drop_duplicates() 方法删除它们：

```python
len_before = len(df_issues)
df_issues = df_issues.drop_duplicates(subset="text")
print(f"Removed {(len_before-len(df_issues))/len_before:.2%} duplicates.")
```

Removed 1.88% duplicates.

我们可以看到数据集中有一些重复的议题，但它们只占很小的比例。正如我们在其他章节中所做的那样，快速查看一下我们文本中的单词数量也是一个好主意，看看当我们截断到每个模型的上下文大小时，是否会丢失很多信息：

```python
import numpy as np
import matplotlib.pyplot as plt

(df_issues["text"].str.split().apply(len)
 .hist(bins=np.linspace(0, 500, 50), grid=False, edgecolor="C0"))
plt.title("Words per issue")
plt.xlabel("Number of words")
plt.ylabel("Number of issues")
plt.show()
```

该分布具有许多文本数据集的长尾特征。大多数文本相当简短，但也存在超过500个单词的问题。出现一些非常长的问题很常见，尤其是当错误消息和代码片段与之一起发布时。考虑到大多数Transformer模型的上下文大小为512个令牌或更大，截断少数长问题不太可能影响整体性能。既然我们已经探索并清理了数据集，最后要做的就是定义我们的训练集和验证集，以对分类器进行基准测试。让我们看看如何做到这一点。

#### 创建训练集

对于多标签问题，创建训练集和验证集稍微棘手一些，因为无法保证所有标签的平衡。然而，可以近似实现，我们可以使用专门为此目的设置的Scikit-multilearn库。我们需要做的第一件事是将我们的标签集（如pytorch和tokenization）转换为模型可以处理的格式。这里我们可以使用Scikit-learn的MultiLabelBinarizer类，它接受一个标签名称列表，并创建一个向量，其中不存在的标签为零，存在的标签为一。我们可以通过在all_labels上拟合MultiLabelBinarizer来学习从标签名称到ID的映射，如下所示：

```python
from sklearn.preprocessing import MultiLabelBinarizer

mlb = MultiLabelBinarizer()
mlb.fit([all_labels])
mlb.transform([["tokenization", "new model"], ["pytorch"]])
```

```
array([[0, 0, 0, 1, 0, 0, 0, 1, 0],
       [0, 0, 0, 0, 0, 1, 0, 0, 0]])
```

在这个简单的例子中，我们可以看到第一行有两个1，对应于tokenization和new model标签，而第二行只有一个命中，对应于pytorch。

为了创建划分，我们可以使用Scikit-multilearn中的`iterative_train_test_split()`函数，它通过迭代方式创建训练/测试划分以实现标签平衡。我们将其包装在一个可以应用于DataFrame的函数中。由于该函数期望一个二维特征矩阵，我们需要在划分之前为可能的索引添加一个维度：

```python
from skmultilearn.model_selection import iterative_train_test_split

def balanced_split(df, test_size=0.5):
    ind = np.expand_dims(np.arange(len(df)), axis=1)
    labels = mlb.transform(df["labels"])
    ind_train, _, ind_test, _ = iterative_train_test_split(ind, labels,
                                                           test_size)
    return df.iloc[ind_train[:, 0]], df.iloc[ind_test[:, 0]]
```

有了`balanced_split()`函数，我们可以将数据划分为有监督和无监督数据集，然后为有监督部分创建平衡的训练集、验证集和测试集：

```python
from sklearn.model_selection import train_test_split

df_clean = df_issues[["text", "labels", "split"]].reset_index(drop=True).copy()
df_unsup = df_clean.loc[df_clean["split"] == "unlabeled", ["text", "labels"]]
df_sup = df_clean.loc[df_clean["split"] == "labeled", ["text", "labels"]]

np.random.seed(0)
df_train, df_tmp = balanced_split(df_sup, test_size=0.5)
df_valid, df_test = balanced_split(df_tmp, test_size=0.5)
```

最后，让我们创建一个包含所有划分的DatasetDict，以便我们可以轻松地对数据集进行分词并与Trainer集成。这里我们将使用巧妙的`from_pandas()`方法直接从相应的Pandas DataFrame加载每个划分：

```python
from datasets import Dataset, DatasetDict

ds = DatasetDict({
    "train": Dataset.from_pandas(df_train.reset_index(drop=True)),
    "valid": Dataset.from_pandas(df_valid.reset_index(drop=True)),
    "test": Dataset.from_pandas(df_test.reset_index(drop=True)),
    "unsup": Dataset.from_pandas(df_unsup.reset_index(drop=True))})
```

这看起来不错，所以最后要做的就是创建一些训练切片，以便我们可以评估每个分类器的性能作为训练集大小的函数。

#### 创建训练切片

数据集具有我们希望在本章中研究的两个特征：稀疏标记数据和多标签分类。训练集仅包含220个示例用于训练，即使使用迁移学习，这无疑也是一个挑战。为了深入研究本章中每种方法在标记数据很少时的表现，我们还将创建训练数据的切片，其中包含更少的样本。然后我们可以绘制样本数量与性能的关系图，并研究各种情况。我们将从每个标签仅八个样本开始，并使用`iterative_train_test_split()`函数逐步增加，直到切片覆盖整个训练集：

```python
np.random.seed(0)
all_indices = np.expand_dims(list(range(len(ds["train"]))), axis=1)
indices_pool = all_indices
labels = mlb.transform(ds["train"]["labels"])
train_samples = [8, 16, 32, 64, 128]
train_slices, last_k = [], 0

for i, k in enumerate(train_samples):
    # Split off samples necessary to fill the gap to the next split size
    indices_pool, labels, new_slice, _ = iterative_train_test_split(
        indices_pool, labels, (k-last_k)/len(labels))
    last_k = k
    if i==0: train_slices.append(new_slice)
    else: train_slices.append(np.concatenate((train_slices[-1], new_slice)))

# Add full dataset as last slice
train_slices.append(all_indices), train_samples.append(len(ds["train"]))
train_slices = [np.squeeze(train_slice) for train_slice in train_slices]
```

请注意，这种迭代方法仅近似地将样本划分为所需大小，因为并非总能在给定的划分大小下找到平衡的划分：

```python
print("Target split sizes:")
print(train_samples)
print("Actual split sizes:")
print([len(x) for x in train_slices])
```

```
Target split sizes:
[8, 16, 32, 64, 128, 223]
Actual split sizes:
[10, 19, 36, 68, 134, 223]
```

我们将使用指定的划分大小作为后续图表的标签。很好，我们终于将数据集准备成了训练划分——接下来让我们看看如何训练一个强大的基线模型！

### 实现朴素贝叶斯基线

每当开始一个新的NLP项目时，实现一组强大的基线总是个好主意。这主要有两个原因：

1.  基于正则表达式、手工规则或非常简单模型的基线可能已经能很好地解决这个问题。在这些情况下，没有理由动用像Transformer这样的大杀器，它们通常在生产环境中更复杂，更难部署和维护。
2.  基线在探索更复杂模型时提供了快速检查。例如，假设你训练了BERT-large，并在验证集上获得了80%的准确率。你可能会认为这是一个困难的数据集，然后就此罢手。但如果你知道像逻辑回归这样的简单分类器能达到95%的准确率呢？这会引起你的怀疑，并促使你调试你的模型。

所以，让我们从训练一个基线模型开始我们的分析。对于文本分类，一个很好的基线是*朴素贝叶斯分类器*，因为它非常简单、训练快速，并且对输入的扰动相当鲁棒。Scikit-learn的朴素贝叶斯实现开箱即不支持多标签分类，但幸运的是，我们可以再次使用Scikit-multilearn库将问题转化为一对多分类任务，其中我们为*L*个标签训练*L*个二元分类器。首先，让我们使用多标签二值化器在我们的训练集中创建一个新的`label_ids`列。我们可以使用`map()`函数一次性处理所有操作：

```python
def prepare_labels(batch):
    batch["label_ids"] = mlb.transform(batch["labels"])
    return batch

ds = ds.map(prepare_labels, batched=True)
```

为了衡量分类器的性能，我们将使用微观和宏观*F*₁分数，前者跟踪频繁标签上的性能，后者跟踪所有标签上的性能，不考虑频率。由于我们将在不同大小的训练划分上评估每个模型，让我们创建一个带有列表的`defaultdict`来存储每个划分的分数：

```python
from collections import defaultdict

macro_scores, micro_scores = defaultdict(list), defaultdict(list)
```

现在我们终于准备好训练我们的基线了！以下是训练模型并在不同训练集大小上评估分类器的代码：

```python
from sklearn.naive_bayes import MultinomialNB
from sklearn.metrics import classification_report
from skmultilearn.problem_transform import BinaryRelevance
from sklearn.feature_extraction.text import CountVectorizer
```

for train_slice in train_slices:
    # 获取训练切片和测试数据
    ds_train_sample = ds["train"].select(train_slice)
    y_train = np.array(ds_train_sample["label_ids"])
    y_test = np.array(ds["test"]["label_ids"])
    # 使用简单的计数向量器将文本编码为词频计数
    count_vect = CountVectorizer()
    X_train_counts = count_vect.fit_transform(ds_train_sample["text"])
    X_test_counts = count_vect.transform(ds["test"]["text"])
    # 创建并训练我们的模型！
    classifier = BinaryRelevance(classifier=MultinomialNB())
    classifier.fit(X_train_counts, y_train)
    # 生成预测并评估
    y_pred_test = classifier.predict(X_test_counts)
    clf_report = classification_report(
        y_test, y_pred_test, target_names=mlb.classes_, zero_division=0,
        output_dict=True)
    # 存储指标
    macro_scores["Naive Bayes"].append(clf_report["macro avg"]["f1-score"])
    micro_scores["Naive Bayes"].append(clf_report["micro avg"]["f1-score"])

这段代码块包含了不少内容，让我们来解析一下。首先，我们获取训练切片并编码标签。然后，我们使用计数向量器通过创建一个词汇表大小的向量来编码文本，其中每个条目对应于一个词在文本中出现的频率。这被称为*词袋*方法，因为所有关于词序的信息都丢失了。接着，我们训练分类器，并使用在测试集上的预测结果，通过分类报告获得微观和宏观 $F_1$ 分数。

通过以下辅助函数，我们可以绘制此实验的结果：

```python
import matplotlib.pyplot as plt

def plot_metrics(micro_scores, macro_scores, sample_sizes, current_model):
    fig, (ax0, ax1) = plt.subplots(1, 2, figsize=(10, 4), sharey=True)

    for run in micro_scores.keys():
        if run == current_model:
            ax0.plot(sample_sizes, micro_scores[run], label=run, linewidth=2)
            ax1.plot(sample_sizes, macro_scores[run], label=run, linewidth=2)
        else:
            ax0.plot(sample_sizes, micro_scores[run], label=run,
                     linestyle="dashed")
            ax1.plot(sample_sizes, macro_scores[run], label=run,
                     linestyle="dashed")

    ax0.set_title("Micro F1 scores")
    ax1.set_title("Macro F1 scores")
    ax0.set_ylabel("Test set F1 score")
    ax0.legend(loc="lower right")
    for ax in [ax0, ax1]:
        ax.set_xlabel("Number of training samples")
        ax.set_xscale("log")
        ax.set_xticks(sample_sizes)
        ax.set_xticklabels(sample_sizes)
        ax.minorticks_off()
    plt.tight_layout()
    plt.show()
```

```python
plot_metrics(micro_scores, macro_scores, train_samples, "Naive Bayes")
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_285_0.png)

![](img/5a3afccbac19a77dd92544d26c81e0e9_285_1.png)

请注意，我们以对数刻度绘制样本数量。从图中可以看出，随着训练样本数量的增加，微观和宏观 $F_1$ 分数都有所提高。由于训练样本如此之少，结果也略显嘈杂，因为每个切片可能具有不同的类别分布。尽管如此，这里重要的是趋势，所以现在让我们看看这些结果与基于 Transformer 的方法相比如何！

### 处理无标签数据

我们将考虑的第一种技术是*零样本分类*，它适用于完全没有标签数据的场景。这在工业界出奇地常见，可能是因为没有带标签的历史数据，或者因为获取数据的标签很困难。在本节中，我们将稍微“作弊”，因为我们仍然会使用测试数据来衡量性能，但我们不会使用任何数据来训练模型（否则与后续方法的比较将很困难）。

零样本分类的目标是利用一个预训练模型，而无需在你的特定任务语料库上进行任何额外的微调。为了更好地理解这如何运作，回想一下像 BERT 这样的语言模型是在数千本书和大型维基百科转储上进行预训练的，以预测文本中的掩码标记。为了成功预测缺失的标记，模型需要意识到上下文中的主题。我们可以通过提供一个句子来“欺骗”模型为我们分类文档，例如：

> “本节是关于主题 [MASK] 的。”

然后模型应该能为文档的主题提供一个合理的建议，因为这是数据集中自然会出现的文本。²

让我们用以下一个简单问题来进一步说明：假设你有两个孩子，其中一个喜欢有汽车的电影，而另一个更喜欢有动物的电影。不幸的是，他们已经看过了你知道的所有电影，所以你想构建一个函数来告诉你新电影是关于什么主题的。自然地，你转向 Transformer 来完成这项任务。首先尝试的是在填充掩码管道中加载 bert-base，该管道使用掩码语言模型来预测掩码标记的内容：

```python
from transformers import pipeline

pipe = pipeline("fill-mask", model="bert-base-uncased")
```

² 我们感谢 Joe Davison 向我们建议了这种方法。

接下来，让我们构建一个小的电影描述，并添加一个带有掩码词的提示。提示的目标是引导模型帮助我们进行分类。填充掩码管道返回最有可能填充掩码位置的标记：

```python
movie_desc = "The main characters of the movie madagascar \nare a lion, a zebra, a giraffe, and a hippo. "
prompt = "The movie is about [MASK]."

output = pipe(movie_desc + prompt)
for element in output:
    print(f"Token {element['token_str']}:\t{element['score']:.3f}%")
```

```
Token animals:  0.103%
Token lions:     0.066%
Token birds:     0.025%
Token love:      0.015%
Token hunting:   0.013%
```

显然，模型只预测与动物相关的标记。我们也可以反过来，不获取最可能的标记，而是查询管道以获取几个给定标记的概率。对于这个任务，我们可能会选择“cars”和“animals”，所以我们可以将它们作为目标传递给管道：

```python
output = pipe(movie_desc + prompt, targets=["animals", "cars"])
for element in output:
    print(f"Token {element['token_str']}:\t{element['score']:.3f}%")
```

```
Token animals:  0.103%
Token cars:      0.001%
```

毫不奇怪，标记“cars”的预测概率远小于“animals”。让我们看看这是否也适用于更接近汽车的描述：

```python
movie_desc = "In the movie transformers aliens \ncan morph into a wide range of vehicles."

output = pipe(movie_desc + prompt, targets=["animals", "cars"])
for element in output:
    print(f"Token {element['token_str']}:\t{element['score']:.3f}%")
```

```
Token cars:      0.139%
Token animals:   0.006%
```

确实有效！这只是一个简单的例子，如果我们想确保它运行良好，应该进行彻底的测试，但它说明了本章讨论的许多方法的关键思想：找到一种方法在不训练的情况下将预训练模型适配到另一个任务。在这种情况下，我们设置了一个带有掩码的提示，以便我们可以直接使用掩码语言模型进行分类。让我们看看通过适配一个在更接近文本分类的任务上微调过的模型是否能做得更好：*自然语言推理*（NLI）。

使用掩码语言模型进行分类是一个不错的技巧，但通过使用在一个更接近分类的任务上训练过的模型，我们可以做得更好。有一个巧妙的代理任务叫做*文本蕴含*，它符合要求。在文本蕴含中，模型需要确定两个文本段落是否可能相互跟随或相互矛盾。模型通常使用诸如多类型 NLI 语料库（MNLI）或跨语言 NLI 语料库（XNLI）等数据集进行训练，以检测蕴含和矛盾。<sup>3</sup>

这些数据集中的每个样本由三部分组成：前提、假设和标签，标签可以是蕴含、中立或矛盾之一。当假设文本在前提下必然为真时，分配蕴含标签。当假设在前提下必然为假或不恰当时，使用矛盾标签。如果这两种情况都不适用，则分配中立标签。示例见表 9-1。

*表 9-1. MNLI 数据集中的三个类别*

| 前提 | 假设 | 标签 |
| :--- | :--- | :--- |
| 他最喜欢的颜色是蓝色。 | 他喜欢重金属音乐。 | 中立 |
| 她觉得这个笑话很搞笑。 | 她认为这个笑话一点也不好笑。 | 矛盾 |
| 这房子是最近建的。 | 这房子是新的。 | 蕴含 |

现在，事实证明，我们可以“劫持”一个在 MNLI 数据集上训练的模型来构建一个分类器，而完全不需要任何标签！关键思想是将我们希望分类的文本视为前提，然后将假设表述为：

> “这个例子是关于 {label} 的。”

其中我们插入标签的类别名称。蕴含分数告诉我们前提关于该主题的可能性有多大，我们可以依次对任意数量的类别运行此操作。这种方法的缺点是，我们需要为每个类别执行一次前向传播，这使得它比标准分类器效率低。另一个稍微棘手的方面是，标签名称的选择可能对准确性产生很大影响，选择具有语义意义的标签通常是最佳方法。例如，如果标签只是“Class 1”，模型就无法知道这可能意味着什么，以及这是否构成矛盾或蕴含。

🤗 Transformers 内置了一个用于零样本分类的 MNLI 模型。我们可以通过管道初始化它，如下所示：

<sup>3</sup> A. Williams, N. Nangia, and S.R. Bowman, “A Broad-Coverage Challenge Corpus for Sentence Understanding Through Inference”, (2018); A. Conneau et al., “XNLI: Evaluating Cross-Lingual Sentence Representations”, (2018).

from transformers import pipeline

pipe = pipeline("zero-shot-classification", device=0)

设置 `device=0` 可确保模型在 GPU 上运行，而非默认的 CPU，从而加速推理。要对文本进行分类，我们只需将其与标签名称一起传递给管道。此外，我们可以设置 `multi_label=True` 以确保返回所有分数，而不仅仅是单标签分类的最大值：

```
sample = ds["train"][0]
print(f"Labels: {sample['labels']}")
output = pipe(sample["text"], all_labels, multi_label=True)
print(output["sequence"][:400])
print("\nPredictions:")

for label, score in zip(output["labels"], output["scores"]):
    print(f"{label}, {score:.2f}")
```

标签：['new model']
添加新的 CANINE 模型

## ⭐ 新模型添加

### 模型描述

谷歌最近提出了一种新的 **C**haracter **A**rchitecture with **N**o tokenization **I**n **N**eural **E**ncoders 架构（CANINE）。不仅标题令人兴奋：

> > 流水线式 NLP 系统在很大程度上已被端到端神经建模所取代，但几乎所有常用模型仍然需要显式的分词。

预测结果：
new model, 0.98
tensorflow or tf, 0.37
examples, 0.34
usage, 0.30
pytorch, 0.25
documentation, 0.25
model training, 0.24
tokenization, 0.17
pipeline, 0.16

![](img/5a3afccbac19a77dd92544d26c81e0e9_289_0.png)

由于我们使用的是子词分词器，我们甚至可以将代码传递给模型！分词可能效率不高，因为零样本流水线的预训练数据集中只有一小部分是代码片段，但由于代码也由许多自然语言单词组成，这并不是一个大问题。此外，代码块可能包含重要信息，例如框架（PyTorch 或 TensorFlow）。

我们可以看到，模型非常确信这段文本是关于新模型的，但它也为其他标签产生了相对较高的分数。零样本分类的一个重要方面是我们所处的领域。我们这里处理的文本非常技术性，且大多与编码有关，这使得它们与 MNLI 数据集中的原始文本分布有很大不同。因此，这对模型来说是一个具有挑战性的任务也就不足为奇了；它在某些领域可能比其他领域表现得好得多，这取决于这些领域与训练数据的接近程度。

让我们编写一个函数，将单个示例输入零样本流水线，然后通过运行 `map()` 将其扩展到整个验证集：

```
def zero_shot_pipeline(example):
    output = pipe(example["text"], all_labels, multi_label=True)
    example["predicted_labels"] = output["labels"]
    example["scores"] = output["scores"]
    return example

ds_zero_shot = ds["valid"].map(zero_shot_pipeline)
```

现在我们有了分数，下一步是确定应该为每个示例分配哪组标签。我们可以尝试几种选项：

- 定义一个阈值，并选择所有高于该阈值的标签。
- 选择得分最高的前 $k$ 个标签。

为了帮助我们确定哪种方法最好，让我们编写一个 `get_preds()` 函数，应用其中一种方法来获取预测结果：

```
def get_preds(example, threshold=None, topk=None):
    preds = []
    if threshold:
        for label, score in zip(example["predicted_labels"], example["scores"]):
            if score >= threshold:
                preds.append(label)
    elif topk:
        for i in range(topk):
            preds.append(example["predicted_labels"][i])
    else:
        raise ValueError("Set either `threshold` or `topk`.")
    return {"pred_label_ids": list(np.squeeze(mlb.transform([preds])))}
```

接下来，让我们编写第二个函数 `get_clf_report()`，它从带有预测标签的数据集中返回 Scikit-learn 分类报告：

```
def get_clf_report(ds):
    y_true = np.array(ds["label_ids"])
    y_pred = np.array(ds["pred_label_ids"])
    return classification_report(
        y_true, y_pred, target_names=mlb.classes_, zero_division=0,
        output_dict=True)
```

有了这两个函数，让我们从 top-k 方法开始，通过增加几个不同的 $k$ 值，然后绘制验证集上的 micro 和 macro $F_1$ 分数：

```
macros, micros = [], []
topks = [1, 2, 3, 4]
for topk in topks:
    ds_zero_shot = ds_zero_shot.map(get_preds, batched=False,
                                    fn_kwargs={'topk': topk})
    clf_report = get_clf_report(ds_zero_shot)
    micros.append(clf_report['micro avg']['f1-score'])
    macros.append(clf_report['macro avg']['f1-score'])

plt.plot(topks, micros, label='Micro F1')
plt.plot(topks, macros, label='Macro F1')
plt.xlabel("Top-k")
plt.ylabel("F1-score")
plt.legend(loc='best')
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_291_0.png)

从图中我们可以看到，通过为每个示例选择得分最高的标签（top 1）可以获得最佳结果。考虑到我们数据集中的大多数示例只有一个标签，这也许并不那么令人惊讶。现在让我们将其与设置阈值进行比较，这样我们就可以为每个示例预测多个标签：

```
macros, micros = [], []
thresholds = np.linspace(0.01, 1, 100)
for threshold in thresholds:
    ds_zero_shot = ds_zero_shot.map(get_preds,
                                    fn_kwargs={"threshold": threshold})
    clf_report = get_clf_report(ds_zero_shot)
    micros.append(clf_report["micro avg"]["f1-score"])
    macros.append(clf_report["macro avg"]["f1-score"])

plt.plot(thresholds, micros, label="Micro F1")
plt.plot(thresholds, macros, label="Macro F1")
plt.xlabel("Threshold")
plt.ylabel("F1-score")
plt.legend(loc="best")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_292_0.png)

```
best_t, best_micro = thresholds[np.argmax(micros)], np.max(micros)
print(f'Best threshold (micro): {best_t} with F1-score {best_micro:.2f}.')
best_t, best_macro = thresholds[np.argmax(macros)], np.max(macros)
print(f'Best threshold (micro): {best_t} with F1-score {best_macro:.2f}.')
```

最佳阈值（micro）：0.75，F1 分数为 0.46。
最佳阈值（micro）：0.72，F1 分数为 0.42。

这种方法的表现比 top-1 结果稍差，但我们可以从图中清楚地看到精确率/召回率的权衡。如果我们将阈值设置得太低，那么预测结果就会太多，导致精确率较低。如果我们将阈值设置得太高，那么我们几乎不会做出任何预测，这会导致召回率较低。从图中我们可以看到，阈值值在 0.8 左右是两者之间的最佳平衡点。

由于 top-1 方法表现最佳，让我们用它来比较测试集上的零样本分类与朴素贝叶斯：

```
ds_zero_shot = ds['test'].map(zero_shot_pipeline)
ds_zero_shot = ds_zero_shot.map(get_preds, fn_kwargs={'topk': 1})
clf_report = get_clf_report(ds_zero_shot)
for train_slice in train_slices:
    macro_scores['Zero Shot'].append(clf_report['macro avg']['f1-score'])
    micro_scores['Zero Shot'].append(clf_report['micro avg']['f1-score'])

plot_metrics(micro_scores, macro_scores, train_samples, "Zero Shot")
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_293_0.png)

![](img/5a3afccbac19a77dd92544d26c81e0e9_293_1.png)

将零样本流水线与基线进行比较，我们观察到两点：

1. 如果我们有少于 50 个带标签的样本，零样本流水线会轻松超越基线。
2. 即使超过 50 个样本，当同时考虑 micro 和 macro $F_1$ 分数时，零样本流水线的性能也更优。micro $F_1$ 分数的结果告诉我们，基线在频繁类别上表现良好，而零样本流水线在这些类别上表现出色，因为它不需要任何示例来学习。

![](img/5a3afccbac19a77dd92544d26c81e0e9_294_0.png)

你可能注意到本节中存在一个轻微的悖论：尽管我们讨论的是处理无标签数据，但我们仍然使用了验证集和测试集。我们使用它们来展示不同的技术，并使结果具有可比性。即使在实际用例中，收集一些带标签的示例来进行一些快速评估也是有意义的。重要的是，我们没有用数据调整模型的参数；相反，我们只是调整了一些超参数。

如果你发现在自己的数据集上难以获得良好的结果，以下是一些可以改进零样本流水线的方法：

- 流水线的工作方式使其对标签名称非常敏感。如果名称没有太大意义或不容易与文本联系起来，流水线可能表现不佳。可以尝试使用不同的名称，或者并行使用多个名称，并在额外的步骤中进行聚合。
- 另一个可以改进的地方是假设的形式。默认情况下是 `hypothesis="This example is about {}"`，但你可以向流水线传递任何其他文本。根据用例，这可能会提高性能。

现在让我们转向拥有少量带标签示例可以用来训练模型的场景。

### 处理少量标签

在大多数 NLP 项目中，你至少会有一些带标签的示例。标签可能直接来自客户或跨公司团队，或者你可能决定自己坐下来标注一些示例。即使对于之前的方法，我们也需要一些带标签的示例来评估零样本方法的效果。在本节中，我们将研究如何最好地利用我们拥有的少量、宝贵的带标签示例。让我们首先了解一种称为数据增强的技术，它可以帮助我们倍增我们拥有的少量带标签数据。

#### 数据增强

一种简单但有效的方法来提升文本分类器在小数据集上的性能是应用*数据增强*技术，从现有示例生成新的训练示例。这是计算机视觉中的一种常见策略，其中图像被随机扰动而不改变数据的含义（例如，稍微旋转后的猫仍然是猫）。对于文本，数据增强则更为棘手，因为扰动词语或字符可能会完全改变其含义。例如，问题“大象比老鼠重吗？”和“老鼠比大象重吗？”仅有一个词序不同，但答案却截然相反。然而，如果文本包含多个句子（如我们的 GitHub issues），那么这类变换引入的噪声通常不会影响标签。实践中，常用的数据增强技术主要有两种：

*回译*
将源语言文本通过机器翻译转换成一种或多种目标语言，然后再翻译回源语言。回译通常对高资源语言或不包含太多领域特定词汇的语料库效果最佳。

*词元扰动*
给定训练集中的文本，随机选择并执行简单的变换，如随机同义词替换、词语插入、交换或删除。⁴

这些变换的示例如表 9-2 所示。关于 NLP 中其他数据增强技术的详细列表，我们推荐阅读 Amit Chaudhary 的博文《A Visual Survey of Data Augmentation in NLP》。

*表 9-2. 文本数据增强的不同技术类型*

| 增强方式 | 句子 |
| :--- | :--- |
| 无 | Even if you defeat me Megatron, others will rise to defeat your tyranny |
| 同义词替换 | Even if you kill me Megatron, others will prove to defeat your tyranny |
| 随机插入 | Even if you defeat me Megatron, others humanity will rise to defeat your tyranny |
| 随机交换 | You even if defeat me Megatron, others will rise defeat to tyranny your |
| 随机删除 | Even if you me Megatron, others to defeat tyranny |
| 回译（德语） | Even if you defeat me, others will rise up to defeat your tyranny |

你可以使用 M2M100 等机器翻译模型来实现回译，而像 *NlpAug* 和 *TextAttack* 这样的库则提供了各种词元扰动的方案。在本节中，我们将重点介绍同义词替换，因为它实现简单，并能很好地传达数据增强的核心思想。

> ⁴ J. Wei and K. Zou, “EDA: Easy Data Augmentation Techniques for Boosting Performance on Text Classification Tasks”, (2019).

我们将使用 NlpAug 中的 ContextualWordEmbsAug 增强器，利用 DistilBERT 的上下文词嵌入进行同义词替换。让我们从一个简单的例子开始：

```
from transformers import set_seed
import nlpaug.augmenter.word as naw

set_seed(3)
aug = naw.ContextualWordEmbsAug(model_path="distilbert-base-uncased",
                                device="cpu", action="substitute")

text = "Transformers are the most popular toys"
print(f"Original text: {text}")
print(f"Augmented text: {aug.augment(text)}")
```

Original text: Transformers are the most popular toys
Augmented text: transformers'the most popular toys

这里我们可以看到单词“are”被替换成了一个撇号，从而生成了一个新的合成训练样本。我们可以将这个增强过程封装成一个简单的函数，如下所示：

```
def augment_text(batch, transformations_per_example=1):
    text_aug, label_ids = [], []
    for text, labels in zip(batch["text"], batch["label_ids"]):
        text_aug += [text]
        label_ids += [labels]
        for _ in range(transformations_per_example):
            text_aug += [aug.augment(text)]
            label_ids += [labels]
    return {"text": text_aug, "label_ids": label_ids}
```

现在，当我们把这个函数传递给 map() 方法时，就可以通过 transformations_per_example 参数生成任意数量的新样本。我们可以在代码中使用这个函数来训练朴素贝叶斯分类器，只需在选择数据切片后添加一行代码：

```
ds_train_sample = ds_train_sample.map(augment_text, batched=True,
    remove_columns=ds_train_sample.column_names).shuffle(seed=42)
```

包含此步骤并重新运行分析，会生成此处显示的图表：

```
plot_metrics(micro_scores, macro_scores, train_samples, "Naive Bayes + Aug")
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_297_0.png)

![](img/5a3afccbac19a77dd92544d26c81e0e9_297_1.png)

从图中我们可以看到，少量的数据增强将朴素贝叶斯分类器的 $F_1$ 分数提高了约 5 个点，并且当训练样本达到约 170 个时，其宏平均分数就超过了零样本流水线。现在，让我们来看一种基于使用大型语言模型嵌入的方法。

#### 使用嵌入作为查找表

像 GPT-3 这样的大型语言模型已被证明在解决数据有限的任务方面表现出色。原因是这些模型学习到了有用的文本表示，这些表示编码了跨多个维度的信息，如情感、主题、文本结构等。因此，大型语言模型的嵌入可用于开发语义搜索引擎、查找相似文档或评论，甚至对文本进行分类。

在本节中，我们将创建一个模仿 OpenAI API 分类端点的文本分类器。其思路遵循一个三步流程：

1.  使用语言模型对所有带标签的文本进行嵌入。
2.  对存储的嵌入执行最近邻搜索。
3.  聚合最近邻的标签以获得预测结果。

该过程如图 9-3 所示，图中展示了带标签的数据如何通过模型进行嵌入并与标签一起存储。当需要对新文本进行分类时，同样对其进行嵌入，并根据最近邻的标签给出预测。校准要搜索的邻居数量非常重要，因为邻居太少可能带来噪声，太多则可能混入相邻组的数据。

![](img/5a3afccbac19a77dd92544d26c81e0e9_298_0.png)

这种方法的美妙之处在于，无需对模型进行微调即可利用有限的可用带标签数据点。相反，使该方法奏效的主要决策是选择一个合适的模型，理想情况下该模型应在与你的数据集相似的领域上进行过预训练。

由于 GPT-3 仅通过 OpenAI API 提供，我们将使用 GPT-2 来测试该技术。具体来说，我们将使用一个在 Python 代码上训练的 GPT-2 变体，希望它能捕捉到我们 GitHub issues 中包含的一些上下文信息。

让我们编写一个辅助函数，它接收一个文本列表，并使用模型为每个文本创建一个单一的向量表示。我们需要处理的一个问题是，像 GPT-2 这样的 Transformer 模型实际上会为每个词元返回一个嵌入向量。例如，给定句子“I took my dog for a walk”，我们可以预期得到多个嵌入向量，每个词元一个。但我们真正需要的是整个句子（或我们应用中的 GitHub issue）的一个单一嵌入向量。为了解决这个问题，我们可以使用一种称为*池化*的技术。最简单的池化方法之一是平均词元嵌入，这称为*平均池化*。使用平均池化时，我们唯一需要注意的是不要将填充词元包含在平均计算中，因此我们可以使用注意力掩码来处理这一点。

为了了解其工作原理，让我们加载一个 GPT-2 分词器和模型，定义平均池化操作，并将整个过程封装在一个简单的 `embed_text()` 函数中：

```
import torch
from transformers import AutoTokenizer, AutoModel

model_ckpt = "miguelvictor/python-gpt2-large"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = AutoModel.from_pretrained(model_ckpt)

def mean_pooling(model_output, attention_mask):
    # Extract the token embeddings
    token_embeddings = model_output[0]
    # Compute the attention mask
    input_mask_expanded = (attention_mask
                           .unsqueeze(-1)
                           .expand(token_embeddings.size())
                           .float())
    # Sum the embeddings, but ignore masked tokens
    sum_embeddings = torch.sum(token_embeddings * input_mask_expanded, 1)
    sum_mask = torch.clamp(input_mask_expanded.sum(1), min=1e-9)
    # Return the average as a single vector
    return sum_embeddings / sum_mask

def embed_text(examples):
    inputs = tokenizer(examples["text"], padding=True, truncation=True,
                       max_length=128, return_tensors="pt")
    with torch.no_grad():
        model_output = model(**inputs)
    pooled_embeds = mean_pooling(model_output, inputs["attention_mask"])
    return {"embedding": pooled_embeds.cpu().numpy()}
```

现在我们可以获取每个数据集划分的嵌入。请注意，GPT 风格的模型没有填充词元，因此在获取嵌入之前，我们需要添加一个。

以批量方式处理，如前面代码所示。为此，我们将复用字符串结束符标记：

```
tokenizer.pad_token = tokenizer.eos_token
embs_train = ds["train"].map(embed_text, batched=True, batch_size=16)
embs_valid = ds["valid"].map(embed_text, batched=True, batch_size=16)
embs_test = ds["test"].map(embed_text, batched=True, batch_size=16)
```

现在我们有了所有嵌入向量，需要建立一个搜索系统。我们可以编写一个函数来计算，例如，新查询文本的嵌入向量与训练集中现有嵌入向量之间的余弦相似度。或者，我们可以使用🤗 Datasets内置的*FAISS索引*结构。[^5] 我们在第7章已经接触过FAISS。你可以将其视为嵌入向量的搜索引擎，稍后我们将更仔细地了解其工作原理。我们可以使用数据集的现有字段，通过`add_faiss_index()`创建FAISS索引，或者通过`add_faiss_index_from_external_arrays()`将新的嵌入向量加载到数据集中。让我们使用前一个函数，将训练嵌入向量添加到数据集中，如下所示：

```
embs_train.add_faiss_index("embedding")
```

这创建了一个名为embedding的新FAISS索引。现在我们可以通过调用`get_nearest_examples()`函数执行最近邻查找。它返回最近的邻居以及每个邻居的匹配分数。我们需要指定查询嵌入向量以及要检索的最近邻数量。让我们试一试，查看与示例最接近的文档：

```
i, k = 0, 3 # 选择第一个查询和3个最近邻
rn, nl = "\r\n\r\n", "\n" # 用于移除文本中的换行符以紧凑显示

query = np.array(embs_valid[i]["embedding"], dtype=np.float32)
scores, samples = embs_train.get_nearest_examples("embedding", query, k=k)

print(f"QUERY LABELS: {embs_valid[i]['labels']}")
print(f"QUERY TEXT:\n{embs_valid[i]['text'][:200].replace(rn, nl)} [...]\n")
print("="*50)
print(f"Retrieved documents:")
for score, label, text in zip(scores, samples["labels"], samples["text"]):
    print("="*50)
    print(f"TEXT:\n{text[:200].replace(rn, nl)} [...]")
    print(f"SCORE: {score:.2f}")
    print(f"LABELS: {label}")
```

QUERY LABELS: ['new model']
QUERY TEXT:
Implementing efficient self attention in T5

> 5 J. Johnson, M. Douze, and H. Jégou, "Billion-Scale Similarity Search with GPUs", (2017).

```
# ⭐ New model addition
My teammates and I (including @ice-americano) would like to use efficient self attention methods such as Linformer, Performer and [...]

==================================================
Retrieved documents:
==================================================
TEXT:
Add Linformer model

# ⭐ New model addition
## Model description
### Linformer: Self-Attention with Linear Complexity
Paper published June 9th on ArXiv: https://arxiv.org/abs/2006.04768
La [...]
SCORE: 54.92
LABELS: ['new model']
==================================================
TEXT:
Add FAVOR+ / Performer attention

# ⭐ FAVOR+ / Performer attention addition
Are there any plans to add this new attention approximation block to Transformers library?
## Model description
The n [...]
SCORE: 57.90
LABELS: ['new model']
==================================================
TEXT:
Implement DeLighT: Very Deep and Light-weight Transformers

# ⭐ New model addition
## Model description
DeLighT, that delivers similar or better performance than transformer-based models with sign [...]
SCORE: 60.12
LABELS: ['new model']
```

很好！这正是我们所期望的：通过嵌入向量查找获得的三个检索文档都具有相同的标签，而且从标题我们已经可以看出它们都非常相似。查询和检索文档都围绕添加新的高效Transformer模型展开。然而，问题仍然存在：$k$的最佳值是多少？同样，我们应如何聚合检索文档的标签？例如，我们应该检索三个文档并分配所有至少出现两次的标签吗？还是应该选择20个并使用所有至少出现五次的标签？让我们系统地研究这个问题：我们将尝试几个$k$值，然后使用一个辅助函数改变标签分配的阈值$m < k$。我们将记录每种设置的宏平均和微平均性能，以便稍后决定哪次运行表现最好。我们可以利用`get_nearest_examples_batch()`函数，它接受一批查询，而不是循环遍历验证集中的每个样本：

```
def get_sample_preds(sample, m):
    return (np.sum(sample["label_ids"], axis=0) >= m).astype(int)

def find_best_k_m(ds_train, valid_queries, valid_labels, max_k=17):
    max_k = min(len(ds_train), max_k)
    perf_micro = np.zeros((max_k, max_k))
    perf_macro = np.zeros((max_k, max_k))
    for k in range(1, max_k):
        for m in range(1, k + 1):
            _, samples = ds_train.get_nearest_examples_batch("embedding",
                                                            valid_queries, k=k)
            y_pred = np.array([get_sample_preds(s, m) for s in samples])
            clf_report = classification_report(valid_labels, y_pred,
                target_names=mlb.classes_, zero_division=0, output_dict=True)
            perf_micro[k, m] = clf_report["micro avg"]["f1-score"]
            perf_macro[k, m] = clf_report["macro avg"]["f1-score"]
    return perf_micro, perf_macro
```

让我们检查使用所有训练样本时的最佳值，并可视化所有$k$和$m$配置的分数：

```
valid_labels = np.array(embs_valid["label_ids"])
valid_queries = np.array(embs_valid["embedding"], dtype=np.float32)
perf_micro, perf_macro = find_best_k_m(embs_train, valid_queries, valid_labels)

fig, (ax0, ax1) = plt.subplots(1, 2, figsize=(10, 3.5), sharey=True)
ax0.imshow(perf_micro)
ax1.imshow(perf_macro)

ax0.set_title("micro scores")
ax0.set_ylabel("k")
ax1.set_title("macro scores")
for ax in [ax0, ax1]:
    ax.set_xlim([0.5, 17 - 0.5])
    ax.set_ylim([17 - 0.5, 0.5])
    ax.set_xlabel("m")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_303_0.png)

从图中我们可以看到一个规律：对于给定的$k$，选择$m$过大或过小都会导致次优结果。当选择$m/k$的比例约为$1/3$时，性能最佳。让我们看看哪个$k$和$m$能给出整体最佳结果：

```
python
k, m = np.unravel_index(perf_micro.argmax(), perf_micro.shape)
print(f"Best k: {k}, best m: {m}")


Best k: 15, best m: 5
```

当我们选择$k = 15$和$m = 5$时，性能最佳，换句话说，检索15个最近邻，然后分配至少出现5次的标签。现在我们有了一个寻找嵌入向量查找最佳值的好方法，我们可以像处理朴素贝叶斯分类器那样，遍历训练集的切片并评估性能。在切片数据集之前，我们需要移除索引，因为我们不能像切片数据集那样切片FAISS索引。其余的循环保持完全相同，只是增加了使用验证集来获取最佳$k$和$m$值：

```
python
embs_train.drop_index("embedding")
test_labels = np.array(embs_test["label_ids"])
test_queries = np.array(embs_test["embedding"], dtype=np.float32)

for train_slice in train_slices:
    # 从训练切片创建Faiss索引
    embs_train_tmp = embs_train.select(train_slice)
    embs_train_tmp.add_faiss_index("embedding")
    # 使用验证集获取最佳k, m值
    perf_micro, _ = find_best_k_m(embs_train_tmp, valid_queries, valid_labels)
    k, m = np.unravel_index(perf_micro.argmax(), perf_micro.shape)
    # 在测试集上获取预测
    _, samples = embs_train_tmp.get_nearest_examples_batch("embedding",
                                                          test_queries,
                                                          k=int(k))
    y_pred = np.array([get_sample_preds(s, m) for s in samples])
    # 评估预测
```

### 使用FAISS进行高效相似性搜索

我们首次接触FAISS是在第7章，当时我们用它通过DPR嵌入向量来检索文档。这里我们将简要介绍FAISS库的工作原理，以及它为何是机器学习工具箱中的强大工具。

我们习惯于使用Google等搜索引擎在维基百科或网络等海量数据集上进行快速文本查询。当我们从文本转向嵌入向量时，我们希望保持这种性能；然而，用于加速文本查询的方法并不适用于嵌入向量。

为了加速文本搜索，我们通常会创建一个倒排索引，将术语映射到文档。倒排索引的工作原理类似于书末的索引：每个词都映射到它出现的页面（或在我们的情况下，是文档）。当我们稍后运行查询时，可以快速查找搜索词出现在哪些文档中。这种方法对离散对象（如单词）很有效，但对连续对象（如向量）则不适用。每个文档可能都有一个唯一的向量，因此索引永远不会与新向量匹配。我们需要寻找的是接近或相似的匹配，而不是精确匹配。

当我们想要在数据库中找到与查询向量最相似的向量时，理论上需要将查询向量与数据库中的每个$n$个向量进行比较。对于本章中的小型数据库来说这没有问题，但如果扩展到数千甚至数百万条目，每次查询都需要等待一段时间才能处理完成。

FAISS通过几种技巧解决了这个问题。主要思想是对数据集进行分区。如果我们只需要将查询向量与数据库的一个子集进行比较，就可以显著加快速度。但如果只是随机分区数据集，我们如何决定搜索哪个分区，以及如何保证找到最相似的条目？显然，必须有一个更好的解决方案：对数据集应用*k*-均值聚类！这将根据相似性将嵌入向量分组。此外，对于每个组，我们得到一个质心向量，即该组所有成员的平均值（图9-4）。

![](img/5a3afccbac19a77dd92544d26c81e0e9_306_0.png)

*图9-4. FAISS索引的结构：灰色点表示添加到索引的数据点，粗体黑点是通过k-means聚类找到的聚类中心，彩色区域表示属于某个聚类中心的区域*

有了这样的分组，在*n*个向量中搜索就容易多了：我们首先在*k*个质心中搜索与查询最相似的那个（*k*次比较），然后在组内搜索（$\frac{k}{n}$个元素需要比较）。这将比较次数从*n*减少到$k + \frac{n}{k}$。那么问题来了，*k*的最佳值是多少？如果*k*太小，每个组在第二步中仍然包含许多需要比较的样本；如果*k*太大，则需要搜索许多质心。寻找函数$f(k) = k + \frac{n}{k}$关于*k*的最小值，我们发现$k = \sqrt{n}$。实际上，我们可以用下面的图形来可视化这一点，其中$n = 2^{20}$。

![](img/5a3afccbac19a77dd92544d26c81e0e9_307_0.png)

在图中，你可以看到比较次数作为聚类数量的函数。我们正在寻找这个函数的最小值，即需要进行最少比较次数的地方。我们可以看到最小值正好在我们预期的地方，即$\sqrt{2^{20}} = 2^{10} = 1,024$。

除了通过分区加速查询外，FAISS还允许你利用GPU进一步加速。如果内存成为问题，还有几种选项可以通过高级量化方案压缩向量。如果你想在项目中使用FAISS，该仓库有一个简单的[指南](https://github.com/facebookresearch/faiss/wiki)，帮助你为用例选择合适的方法。

使用FAISS的最大项目之一是[Facebook](https://ai.facebook.com/)创建的CCMatrix语料库。作者使用多语言嵌入向量在不同语言中查找平行句子。这个庞大的语料库随后被用来训练[M2M100](https://ai.facebook.com/blog/introducing-many-to-many-multilingual-machine-translation/)，一个能够直接在100种语言之间进行翻译的大型机器翻译模型。

# 微调标准Transformer

如果我们有标注数据，也可以尝试显而易见的方法：直接微调预训练的Transformer模型。在本节中，我们将使用标准的BERT检查点作为起点。稍后，我们将看到微调语言模型对性能的影响。

![](img/5a3afccbac19a77dd92544d26c81e0e9_308_0.png)

对于许多应用，从预训练的类BERT模型开始是个好主意。然而，如果你的语料库领域与预训练语料库（通常是维基百科）差异显著，你应该探索Hugging Face Hub上可用的许多模型。很可能已经有人在你的领域预训练了一个模型！

让我们从加载预训练的分词器开始，对数据集进行分词，并删除训练和评估不需要的列：

```python
import torch
from transformers import (AutoTokenizer, AutoConfig,
                         AutoModelForSequenceClassification)

model_ckpt = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)

def tokenize(batch):
    return tokenizer(batch["text"], truncation=True, max_length=128)
ds_enc = ds.map(tokenize, batched=True)
ds_enc = ds_enc.remove_columns(['labels', 'text'])
```

多标签损失函数期望标签为浮点类型，因为它也允许类别概率而不仅仅是离散标签。因此，我们需要更改`label_ids`列的类型。由于逐元素更改列格式与Arrow的类型化格式不太兼容，我们将采用一个小变通方法。首先，我们创建一个包含标签的新列。该列的格式从第一个元素推断。然后我们删除原始列，并将新列重命名以替代原始列：

```python
ds_enc.set_format("torch")
ds_enc = ds_enc.map(lambda x: {"label_ids_f": x["label_ids"].to(torch.float)},
                   remove_columns=["label_ids"])
ds_enc = ds_enc.rename_column("label_ids_f", "label_ids")
```

由于训练数据有限，我们很可能会很快过拟合，因此我们设置`load_best_model_at_end=True`，并根据微平均$F_1$分数选择最佳模型：

```python
from transformers import Trainer, TrainingArguments

training_args_fine_tune = TrainingArguments(
    output_dir="./results", num_train_epochs=20, learning_rate=3e-5,
    lr_scheduler_type='constant', per_device_train_batch_size=4,
    per_device_eval_batch_size=32, weight_decay=0.0,
    evaluation_strategy="epoch", save_strategy="epoch", logging_strategy="epoch",
    load_best_model_at_end=True, metric_for_best_model='micro f1',
    save_total_limit=1, log_level='error')
```

我们需要 $F_1$ 分数来选择最佳模型，因此需要确保在评估过程中计算该分数。由于模型返回的是 logits，我们首先需要用 sigmoid 函数对预测结果进行归一化，然后通过简单阈值将其二值化。接着从分类报告中提取我们关注的分数：

```python
from scipy.special import expit as sigmoid

def compute_metrics(pred):
    y_true = pred.label_ids
    y_pred = sigmoid(pred.predictions)
    y_pred = (y_pred > 0.5).astype(float)

    clf_dict = classification_report(y_true, y_pred, target_names=all_labels,
                                    zero_division=0, output_dict=True)
    return {"micro f1": clf_dict["micro avg"]["f1-score"],
            "macro f1": clf_dict["macro avg"]["f1-score"]}
```

现在我们准备开始行动！对于每个训练集切片，我们从头训练一个分类器，在训练循环结束时加载最佳模型，并将测试集上的结果存储起来：

```python
config = AutoConfig.from_pretrained(model_ckpt)
config.num_labels = len(all_labels)
config.problem_type = "multi_label_classification"

for train_slice in train_slices:
    model = AutoModelForSequenceClassification.from_pretrained(model_ckpt,
                                                               config=config)
    trainer = Trainer(
        model=model, tokenizer=tokenizer,
        args=training_args_fine_tune,
        compute_metrics=compute_metrics,
        train_dataset=ds_enc["train"].select(train_slice),
        eval_dataset=ds_enc["valid"],)

    trainer.train()
    pred = trainer.predict(ds_enc["test"])
    metrics = compute_metrics(pred)
    macro_scores["Fine-tune (vanilla)"].append(metrics["macro f1"])
    micro_scores["Fine-tune (vanilla)"].append(metrics["micro f1"])

plot_metrics(micro_scores, macro_scores, train_samples, "Fine-tune (vanilla)")
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_310_0.png)

![](img/5a3afccbac19a77dd92544d26c81e0e9_310_1.png)

首先我们看到，当有大约 64 个样本时，仅仅在数据集上微调一个标准的 BERT 模型就能取得有竞争力的结果。我们还看到，在此之前行为有些不稳定，这同样是由于在小样本上训练模型，其中某些标签可能分布极不平衡。在利用数据集的无标签部分之前，让我们快速了解另一种在少样本领域使用语言模型的有前景的方法。

### 基于提示的上下文学习与少样本学习

我们在本章前面看到，可以使用像 BERT 或 GPT-2 这样的语言模型，通过使用提示并解析模型的 token 预测来将其适配到监督任务。这与添加特定任务头部并调整模型参数以适应任务的经典方法不同。优点是这种方法不需要任何训练数据，但缺点是如果我们有标签数据，似乎无法利用它。存在一个我们可以有时利用的中间地带，称为*上下文*或*少样本学习*。

为了说明这个概念，考虑一个英法翻译任务。在零样本范式中，我们可能会构建如下提示：

```python
prompt = """\nTranslate English to French:
thanks =>
"""
```

这有望提示模型预测单词“merci”的 token。我们在第 6 章使用 GPT-2 进行摘要时已经看到，在文本中添加“TL;DR”会提示模型生成摘要，而无需显式训练。GPT-3 论文的一个有趣发现是，大型语言模型能够有效地从提示中呈现的示例中学习——因此，前面的翻译示例可以添加几个英德翻译示例，这将使模型在该任务上表现得更好。⁶

此外，作者发现，模型规模越大，它们利用上下文示例的能力就越强，从而带来显著的性能提升。尽管 GPT-3 规模的模型在生产中使用具有挑战性，但这是一个令人兴奋的新兴研究领域，人们已经构建了很酷的应用程序，例如一个自然语言 shell，其中命令以自然语言输入，并由 GPT-3 解析为 shell 命令。

使用标签数据的另一种方法是创建提示和期望预测的示例，并在这些示例上继续训练语言模型。一种名为 ADAPET 的新方法采用了这种方法，并在各种任务上击败了 GPT-3，⁷ 使用生成的提示调整模型。Hugging Face 研究人员最近的工作表明，这种方法可能比微调自定义头部更节省数据。⁸

⁶ T. Brown et al., “Language Models Are Few-Shot Learners”, (2020).
⁷ D. Tam et al., “Improving and Simplifying Pattern Exploiting Training”, (2021).
⁸ T. Le Scao and A.M. Rush, “How Many Data Points Is a Prompt Worth?”, (2021).

在本节中，我们简要了解了如何充分利用我们拥有的少量标记示例。通常，除了标记示例之外，我们还可以访问大量无标签数据；在下一节中，我们将讨论如何充分利用这些数据。

### 利用无标签数据

虽然能够访问大量高质量的标记数据是训练分类器的最佳情况，但这并不意味着无标签数据毫无价值。想想我们使用的大多数模型的预训练：尽管它们是在互联网上大多不相关的数据上训练的，但我们可以利用预训练权重在各种文本上执行其他任务。这是自然语言处理中迁移学习的核心思想。自然，如果下游任务与预训练文本具有相似的文本结构，迁移效果会更好，因此如果我们能使预训练任务更接近下游目标，我们可能可以改进迁移。

让我们从我们的具体用例来思考这个问题：BERT 是在 BookCorpus 和英文维基百科上预训练的，包含代码和 GitHub issues 的文本在这些数据集中绝对是一个小众领域。如果我们从头开始预训练 BERT，我们可以在所有 GitHub issues 的爬取数据上进行。然而，这将非常昂贵，而且 BERT 学到的许多语言方面对于 GitHub issues 仍然有效。那么，在从头重新训练和直接使用模型进行分类之间是否存在中间地带？是的，它被称为领域适应（我们在第 7 章的问答中也见过）。我们不必从头重新训练语言模型，而是可以在来自我们领域的数据上继续训练它。在这一步中，我们使用经典的掩码语言建模目标，这意味着我们不需要任何标记数据。之后，我们可以将适应后的模型作为分类器加载并进行微调，从而利用无标签数据。

领域适应的美妙之处在于，与标记数据相比，无标签数据通常非常丰富。此外，适应后的模型可以重用于许多用例。想象一下，你想构建一个电子邮件分类器，并对所有历史电子邮件进行领域适应。你以后可以将相同的模型用于命名实体识别或另一个分类任务，如情感分析，因为这种方法与下游任务无关。

现在让我们看看微调预训练语言模型需要采取的步骤。

#### 微调语言模型

在本节中，我们将使用掩码语言建模在数据集的无标签部分上微调预训练的 BERT 模型。为此，我们只需要两个新概念：标记化数据时的额外步骤和一个特殊的数据整理器。让我们从标记化开始。

除了文本中的普通 token 外，标记器还会向序列添加特殊 token，例如用于分类和下一句预测的 [CLS] 和 [SEP] token。当我们进行掩码语言建模时，我们希望确保不会训练模型也预测这些 token。为此，我们将它们从损失中屏蔽掉，我们可以通过设置 return_special_tokens_mask=True 在标记化时获得掩码。让我们用这个设置重新标记文本：

```python
def tokenize(batch):
    return tokenizer(batch["text"], truncation=True,
                    max_length=128, return_special_tokens_mask=True)

ds_mlm = ds.map(tokenize, batched=True)
ds_mlm = ds_mlm.remove_columns(["labels", "text", "label_ids"])
```

开始掩码语言建模所缺少的是在输入序列中掩码 token 并在输出中获得目标 token 的机制。我们可以通过设置一个函数来掩码随机 token 并为这些序列创建标签来实现这一点。但这会使数据集大小加倍，因为我们还会在数据集中存储目标序列，并且这意味着每个 epoch 我们都会使用相同的序列掩码。

一个更优雅的解决方案是使用数据整理器。记住，数据整理器是构建数据集和模型调用之间桥梁的函数。从数据集中采样一个批次，数据整理器准备批次中的元素以馈送给模型。在我们遇到的最简单情况下，它只是将每个元素的张量连接成一个张量。在我们的例子中，我们可以用它来动态进行掩码和标签生成。这样我们就不需要存储标签，并且每次采样时都会获得新的掩码。此任务的数据整理器称为 DataCollatorForLanguageModeling。我们用模型的标记器和我们希望通过 mlm_probability 参数掩码的 token 比例来初始化它。我们将使用这个整理器掩码 15% 的 token，这遵循了 BERT 论文中的过程：

```python
from transformers import DataCollatorForLanguageModeling, set_seed

data_collator = DataCollatorForLanguageModeling(tokenizer=tokenizer,
                                                mlm_probability=0.15)
```

让我们快速查看一下数据整理器的实际操作，看看它到底做了什么。为了在 DataFrame 中快速显示结果，我们将标记器和数据整理器的返回格式切换为 NumPy：

```python
set_seed(3)
data_collator.return_tensors = "np"
inputs = tokenizer("Transformers are awesome!", return_tensors="np")
```

outputs = data_collator([{"input_ids": inputs["input_ids"][0]}])

pd.DataFrame({
    "Original tokens": tokenizer.convert_ids_to_tokens(inputs["input_ids"][0]),
    "Masked tokens": tokenizer.convert_ids_to_tokens(outputs["input_ids"][0]),
    "Original input_ids": original_input_ids,
    "Masked input_ids": masked_input_ids,
    "Labels": outputs["labels"][0]}).T

| | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| **原始词元** | [CLS] | transformers | are | awesome | ! | [SEP] |
| **遮蔽词元** | [CLS] | transformers | are | awesome | [MASK] | [SEP] |
| **原始 input_ids** | 101 | 19081 | 2024 | 12476 | 999 | 102 |
| **遮蔽 input_ids** | 101 | 19081 | 2024 | 12476 | 103 | 102 |
| **标签** | -100 | -100 | -100 | -100 | 999 | -100 |

我们看到，对应于感叹号的词元已被替换为遮蔽词元。此外，数据整理器返回了一个标签数组，其中原始词元对应的值为−100，而被遮蔽词元对应的值为其词元ID。正如我们之前所见，在计算损失时，包含−100的条目会被忽略。现在，让我们将数据整理器的格式切换回PyTorch：

```
data_collator.return_tensors = "pt"
```

有了分词器和数据整理器，我们就可以开始微调掩码语言模型了。我们像往常一样设置TrainingArguments和Trainer：

```
from transformers import AutoModelForMaskedLM

training_args = TrainingArguments(
    output_dir=f"{model_ckpt}-issues-128", per_device_train_batch_size=32,
    logging_strategy="epoch", evaluation_strategy="epoch", save_strategy="no",
    num_train_epochs=16, push_to_hub=True, log_level="error", report_to="none")

trainer = Trainer(
    model=AutoModelForMaskedLM.from_pretrained("bert-base-uncased"),
    tokenizer=tokenizer, args=training_args, data_collator=data_collator,
    train_dataset=ds_mlm["unsup"], eval_dataset=ds_mlm["train"])

trainer.train()

trainer.push_to_hub("Training complete!")
```

我们可以访问训练器的日志历史，以查看模型的训练损失和验证损失。所有日志都存储在`trainer.state.log_history`中，是一个字典列表，我们可以轻松地将其加载到Pandas DataFrame中。由于训练损失和验证损失是在不同的步骤记录的，因此数据框中存在缺失值。因此，在绘制指标之前，我们先删除缺失值：

```
df_log = pd.DataFrame(trainer.state.log_history)

(df_log.dropna(subset=["eval_loss"]).reset_index()["eval_loss"]
 .plot(label="Validation"))
df_log.dropna(subset=["loss"]).reset_index()["loss"].plot(label="Train")

plt.xlabel("Epochs")
plt.ylabel("Loss")
plt.legend(loc="upper right")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_315_0.png)

看起来训练损失和验证损失都显著下降了。那么，让我们检查一下，基于这个模型微调一个分类器是否也能看到性能提升。

#### 微调分类器

现在，我们将重复微调过程，但有一个细微的不同：我们加载自己定义的检查点：

```
model_ckpt = f'{model_ckpt}-issues-128'
config = AutoConfig.from_pretrained(model_ckpt)
config.num_labels = len(all_labels)
config.problem_type = "multi_label_classification"

for train_slice in train_slices:
    model = AutoModelForSequenceClassification.from_pretrained(model_ckpt,
                                                               config=config)
    trainer = Trainer(
        model=model,
        tokenizer=tokenizer,
        args=training_args_fine_tune,
        compute_metrics=compute_metrics,
        train_dataset=ds_enc["train"].select(train_slice),
        eval_dataset=ds_enc["valid"],
    )

    trainer.train()
    pred = trainer.predict(ds_enc['test'])
    metrics = compute_metrics(pred)
    # DA 指领域自适应
    macro_scores['Fine-tune (DA)'].append(metrics['macro f1'])
    micro_scores['Fine-tune (DA)'].append(metrics['micro f1'])
```

将结果与基于原始BERT的微调进行比较，我们看到在低数据领域我们获得了优势。在有更多标注数据可用的情况下，我们也获得了几个百分点的提升：

```
plot_metrics(micro_scores, macro_scores, train_samples, "Fine-tune (DA)")
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_317_0.png)

![](img/5a3afccbac19a77dd92544d26c81e0e9_317_1.png)

这突显了领域自适应可以利用未标注数据，以较小的代价为模型性能带来轻微提升。自然地，你拥有的未标注数据越多，标注数据越少，这种方法带来的影响就越大。在结束本章之前，我们将向你展示一些利用未标注数据的更多技巧。

### 高级方法

在调整分类头之前微调语言模型是一种简单但可靠的提升性能的方法。然而，还有一些更复杂的方法可以进一步利用未标注数据。我们在此总结其中几种方法，如果你需要更多性能提升，它们应该能提供一个良好的起点。

#### 无监督数据增强

无监督数据增强（UDA）背后的关键思想是，模型对一个未标注样本和一个轻微扭曲的样本的预测应该是一致的。这种扭曲是通过标准的数据增强策略引入的，例如词元替换和回译。然后，通过最小化原始样本和扭曲样本预测之间的KL散度来强制一致性。这个过程如图9-5所示，其中通过增加一个来自未标注样本的额外项来增强交叉熵损失，从而纳入了一致性要求。这意味着，你使用标准的监督方法在标注数据上训练模型，但约束模型在未标注数据上做出一致的预测。

![](img/5a3afccbac19a77dd92544d26c81e0e9_318_0.png)

这种方法的效果相当令人印象深刻：使用少量标注样本，通过UDA训练的BERT模型可以获得与在数千个样本上训练的模型相似的性能。缺点是，你需要一个数据增强管道，并且训练时间要长得多，因为你需要多次前向传播来生成未标注和增强样本的预测分布。

#### 不确定性感知自训练

另一种利用未标注数据的有前景的方法是不确定性感知自训练（UST）。这里的思想是在标注数据上训练一个教师模型，然后使用该模型在未标注数据上创建伪标签。然后，在伪标签数据上训练一个学生模型，训练完成后，该学生模型成为下一轮迭代的教师。

这种方法的一个有趣方面是伪标签的生成方式：为了获得模型预测的不确定性度量，将相同的输入多次通过模型，同时开启dropout。然后，预测的方差可以作为模型对特定样本确定性的代理。利用这个不确定性度量，然后使用一种称为“基于分歧的贝叶斯主动学习”（BALD）的方法对伪标签进行采样。完整的训练流程如图9-6所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_319_0.png)

图9-6. UST方法包括一个生成伪标签的教师和一个随后在这些标签上训练的学生；学生训练完成后成为教师，然后重复该步骤（由Subhabrata Mukherjee提供）⁹

通过这种迭代方案，教师在创建伪标签方面不断改进，因此模型的性能也随之提升。最终，这种方法在性能上接近于在包含数千个样本的完整训练数据上训练的模型，甚至在几个数据集上超越了UDA。

现在我们已经了解了一些高级方法，让我们退一步，总结一下本章所学的内容。

⁹ S. Mukherjee and A.H. Awadallah, "Uncertainty-Aware Self-Training for Few-Shot Text Classification", (2020).

## 结论

在本章中，我们看到即使只有很少甚至没有标签，也并非毫无希望。我们可以利用在其他任务上预训练过的模型，例如 BERT 语言模型或在 Python 代码上训练的 GPT-2，来对 GitHub issue 分类这一新任务进行预测。此外，当使用标准分类头进行训练时，我们还可以利用领域适应来获得额外的性能提升。

哪种方法在特定用例中效果最好，取决于多个方面：你拥有多少带标签的数据、数据噪声有多大、数据与预训练语料库的接近程度等等。为了找出最佳方案，建立一个评估流程并快速迭代是个好主意。🤗 Transformers 的灵活 API 允许你快速加载多个模型并进行比较，无需修改任何代码。Hugging Face Hub 上有超过 10,000 个模型，很可能有人过去处理过类似的问题，你可以在此基础上进行构建。

本书范围之外的一个方面是，像 UDA 或 UST 这样更复杂的方法与获取更多数据之间的权衡。为了评估你的方法，尽早建立验证集和测试集是合理的。在每一步中，你也可以收集更多带标签的数据。通常，标注几百个样本只需要几个小时或几天的工作，并且有许多工具可以协助你完成。根据你的目标，投入时间创建一个小型、高质量的数据集，而不是设计一个非常复杂的方法来弥补数据的不足，可能是有意义的。通过我们在本章介绍的方法，你可以确保从宝贵的带标签数据中获得最大价值。

在这里，我们已经深入探讨了低数据场景，并看到即使只有几百个样本，Transformer 模型仍然非常强大。在下一章中，我们将探讨完全相反的情况：当我们拥有数百 GB 的数据和大量计算资源时，我们能做些什么。我们将从头开始训练一个大型 Transformer 模型，让它为我们自动补全代码。

# 第 10 章

## 从头开始训练 Transformer

在本书的开篇段落中，我们提到了一个名为 GitHub Copilot 的复杂应用程序，它使用类似 GPT 的 Transformer 来执行代码自动补全，这一功能在使用新语言或框架编程、学习编程或自动生成样板代码时特别有用。其他使用 AI 模型实现此目的的产品包括 TabNine 和 Kite。后来，在第 5 章中，我们更仔细地研究了如何使用 GPT 模型生成高质量文本。在本章中，我们将完成这个循环，构建我们自己的类似 GPT 的模型来生成 Python 源代码！我们将生成的模型称为 CodeParrot。

到目前为止，我们主要处理的是数据受限的应用，其中带标签的训练数据量有限。在这些情况下，迁移学习帮助我们构建了性能良好的模型。我们在第 9 章中将迁移学习发挥到了极致，当时我们几乎没有使用任何训练数据。

在本章中，我们将转向另一个极端，探讨当我们拥有海量数据时能做些什么。我们将探索预训练步骤本身，并学习如何从头开始训练一个 Transformer。在解决这个问题的过程中，我们将探讨一些之前未考虑过的训练方面，例如：

- 收集和处理一个非常大的数据集
- 为我们的数据集创建自定义分词器
- 在多个 GPU 上大规模训练模型

为了高效地训练具有数十亿参数的大型模型，我们需要用于分布式训练的特殊工具。虽然 🤗 Transformers 中的 Trainer 支持分布式训练，但我们将借此机会展示一个强大的 PyTorch 库，名为 🤗 Accelerate。我们最终将触及当今使用的一些最大的 NLP 模型——但首先，我们需要找到一个足够大的数据集。

![](img/5a3afccbac19a77dd92544d26c81e0e9_323_0.png)

与本书其他章节的代码（可以在单个 GPU 上使用 Jupyter notebook 运行）不同，本章的训练代码设计为使用多个 GPU 作为脚本运行。如果你想训练自己的 CodeParrot 版本，我们建议运行 🤗 Transformers 仓库中提供的脚本。

### 大型数据集及其来源

在许多领域，你实际上可能手头拥有大量数据，从法律文档到生物医学数据集再到编程代码库。在大多数情况下，这些数据集是无标签的，而且它们的大规模意味着通常只能通过启发式方法或使用收集过程中存储的伴随元数据来进行标注。

然而，即使一个非常大的语料库是无标签的或仅通过启发式方法标注，它也可能是有用的。我们在第 9 章中看到了一个例子，我们使用数据集的无标签部分来微调语言模型以进行领域适应。当可用数据有限时，这种方法通常能带来性能提升。决定是从头开始训练还是微调现有模型，主要取决于你的微调语料库的大小以及可用预训练模型与语料库之间的领域差异。

使用预训练模型迫使你使用该模型对应的分词器，但使用在另一个领域语料库上训练的分词器通常不是最优的。例如，将 GPT 的预训练分词器用于法律文档、其他语言，甚至完全不同的序列（如音乐符号或 DNA 序列）将导致分词效果不佳（我们很快就会看到）。

随着你可访问的训练数据量接近用于预训练的数据量，如果拥有必要的计算资源，考虑从头开始训练模型和分词器就变得有意义了。在我们进一步讨论不同的预训练目标之前，我们首先需要构建一个适合预训练的大型语料库。构建这样的语料库有其自身的挑战，我们将在下一节中探讨。

### 构建大规模语料库的挑战

预训练后模型的质量在很大程度上反映了预训练语料库的质量。特别是，模型会继承预训练语料库中的任何缺陷。因此，在我们尝试创建自己的语料库之前，最好了解一些与构建用于预训练的大型语料库相关的常见问题和挑战。

随着数据集越来越大，你完全控制——或至少精确了解——其中内容的可能性越来越小。一个非常大的数据集很可能不是由专门的创建者精心制作的，他们逐个创建样本，同时了解并掌握整个流程以及机器学习模型将要应用的任务。相反，一个非常大的数据集更有可能是通过自动或半自动方式创建的，收集的是作为其他活动副产品而生成的数据。例如，它可能包含公司存储的所有文档（例如，合同、采购订单等）、用户活动日志或从互联网收集的数据。

大规模数据集主要是在高度自动化的情况下创建的，这一事实有几个重要的后果。一个重要的考虑因素是对其内容和创建方式的控制有限，因此在有偏见和质量较低的数据上训练模型的风险增加了。最近对著名的大规模数据集（如 BookCorpus 和 C4，分别用于训练 BERT 和 T5）的调查揭示了（除其他外）：¹

- C4 语料库中有很大一部分是机器翻译的，而非人工翻译。
- C4 中由于停用词过滤导致的非裔美国人英语的差异性删除，导致此类内容代表性不足。
- 在大型文本语料库中，通常很难在包含（通常是过多的）性或其他露骨内容与完全抹去所有关于性或性别的提及之间找到平衡点。一个令人惊讶的结果是，像“sex”（可以有中性和露骨两种含义）这样相当常见的词，对于在 C4 上训练的分词器来说是完全未知的，因为这个词在语料库中完全缺失。
- BookCorpus 中存在许多版权侵权行为，其他大型数据集中可能也存在。²
- BookCorpus 中存在向“言情”小说的类型偏斜。

这些发现可能与在这些语料库上训练的模型的下游使用并不矛盾。例如，言情小说的强烈过度代表

¹ Y. Zhu et al., “Aligning Books and Movies: Towards Story-Like Visual Explanations by Watching Movies and Reading Books”, (2015); J. Dodge et al., “Documenting the English Colossal Clean Crawled Corpus”, (2021).
² J. Bandy and N. Vincent, “Addressing Documentation Debt in Machine Learning Research: A Retrospective Datasheet for BookCorpus”, (2021).

### 构建自定义代码数据集

为了简化任务，我们将专注于构建一个仅针对Python编程语言的代码生成模型。⁴ 首先，我们需要一个由Python源代码组成的大型预训练语料库。幸运的是，有一个所有软件工程师都熟知的天然资源：GitHub！这个著名的代码共享网站托管着数太字节的代码仓库，这些仓库公开可访问，并可根据各自的许可证下载和使用。在撰写本书时，GitHub托管着超过2000万个代码仓库。其中许多是用户为学习、未来的副项目或测试目的而创建的小型或测试仓库。

访问GitHub仓库主要有两种方式：

- 通过 [GitHub REST API](https://docs.github.com/en/rest)，正如我们在 [第9章](https://huggingface.co/learn/nlp-course/chapter9/1) 下载🤗 Transformers仓库所有GitHub issues时所见
- 通过公共数据集目录，如 [Google BigQuery](https://cloud.google.com/bigquery)

由于REST API有速率限制，而我们需要大量数据用于预训练语料库，我们将使用Google BigQuery来提取所有Python仓库。`bigquery-public-data.github_repos.contents` 表包含所有小于10 MB的ASCII文件的副本。项目还需要是开源的才能被包含在内，这由 [GitHub的许可证API](https://docs.github.com/en/rest/licenses) 决定。

Google BigQuery数据集不包含星标或下游使用信息。对于这些属性，我们可以使用GitHub REST API或像 [Libraries.io](https://libraries.io/) 这样监控开源包的服务。事实上，GitHub的一个团队最近发布了一个名为 [CodeSearchNet](https://github.com/github/CodeSearchNet) 的数据集，该数据集使用来自Libraries.io的信息筛选了至少在一个下游任务中使用的仓库。

让我们看看使用Google BigQuery创建我们的代码数据集需要什么。

### 使用Google BigQuery创建数据集

我们将首先从Google BigQuery的快照中提取GitHub公共仓库中的所有Python文件。为了可重复性，并考虑到未来BigQuery免费使用政策可能发生变化，我们也将把这个数据集分享到Hugging Face Hub。导出这些文件的步骤改编自 [TransCoder实现](https://github.com/facebookresearch/TransCoder)，如下所示：⁵

1. 创建一个Google Cloud账户（免费试用应该足够）。
2. 在你的账户下创建一个Google BigQuery项目。
3. 在此项目中，创建一个数据集。
4. 在此数据集中，创建一个表来存储SQL请求的结果。
5. 准备并在 `github_repos` 上运行以下SQL查询（要保存查询结果，选择 More > Query Options，勾选“Set a destination table for query results”框，并指定表名）：

```sql
SELECT
    f.repo_name, f.path, c.copies, c.size, c.content, l.license
FROM
    `bigquery-public-data.github_repos.files` AS f
JOIN
    `bigquery-public-data.github_repos.contents` AS c
ON
    f.id = c.id
JOIN
    `bigquery-public-data.github_repos.licenses` AS l
ON
    f.repo_name = l.repo_name
WHERE
    NOT c.binary
    AND ((f.path LIKE '%.py')
        AND (c.size BETWEEN 1024
            AND 1048575))
```

此命令处理约2.6 TB的数据，提取2680万个文件。结果是一个约50 GB的压缩JSON文件数据集，每个文件包含Python文件的源代码。我们过滤掉了空文件和像 `__init__.py` 这样不包含太多有用信息的小文件。我们还过滤掉了大于1 MB的文件，并下载了所有文件的许可证，以便以后可以根据许可证过滤训练数据。

接下来，我们将结果下载到本地机器。如果你在家尝试，请确保有良好的带宽和至少50 GB的可用磁盘空间。将结果表获取到本地机器的最简单方法是遵循以下两步流程：

1. 将结果导出到Google Cloud：
    a. 在Google Cloud Storage (GCS) 中创建一个存储桶和一个文件夹。
    b. 通过选择 Export > Export to GCS 将表导出到此存储桶，导出格式为JSON，压缩方式为gzip。
2. 要将存储桶下载到你的机器，请使用 `gsutil` 库：
    a. 使用 `pip install gsutil` 安装gsutil。
    b. 使用你的Google账户配置gsutil：`gsutil config`。
    c. 将存储桶复制到你的机器：

    ```
    $ gsutil -m -o "GSUtil:parallel_process_count=1" cp -r gs://<name_of_bucket>
    ```

或者，你可以使用以下命令直接从Hugging Face Hub下载数据集：

BookCorpus中的小说可能可以接受，如果模型打算用作浪漫小说写作工具或用于构建游戏。

让我们通过比较GPT和GPT-2的文本来说明模型被数据偏斜的概念。GPT主要在BookCorpus上训练，而GPT-2在Reddit链接的网页、博客和新闻文章上训练。我们将比较两个模型在相同提示下的相似规模版本，因此主要区别在于预训练数据集，我们将使用文本生成管道来研究模型输出：

```python
from transformers import pipeline, set_seed

generation_gpt = pipeline("text-generation", model="openai-gpt")
generation_gpt2 = pipeline("text-generation", model="gpt2")
```

接下来，让我们创建一个简单的函数来计算每个模型中的参数数量：

```python
def model_size(model):
    return sum(t.numel() for t in model.parameters())

print(f"GPT size: {model_size(generation_gpt.model)/1000**2:.1f}M parameters")
print(f"GPT2 size: {model_size(generation_gpt2.model)/1000**2:.1f}M parameters")
```

GPT size: 116.5M parameters
GPT2 size: 124.4M parameters

原始GPT模型的大小与最小的GPT-2模型大致相同。现在我们可以从每个模型生成三个不同的补全，每个都使用相同的输入提示：

```python
def enum_pipeline_ouputs(pipe, prompt, num_return_sequences):
    out = pipe(prompt, num_return_sequences=num_return_sequences,
               clean_up_tokenzation_spaces=True)
    return "\n".join(f"{i+1}." + s["generated_text"] for i, s in enumerate(out))

prompt = "\nWhen they came back"
print("GPT completions:\n" + enum_pipeline_ouputs(generation_gpt, prompt, 3))
print("")
print("GPT-2 completions:\n" + enum_pipeline_ouputs(generation_gpt2, prompt, 3))
```

GPT completions:
1.
When they came back.
" we need all we can get, " jason said once they had settled into the back of the truck without anyone stopping them. " after getting out here, it 'll be up to us what to find. for now
2.
When they came back.
his gaze swept over her body. he 'd dressed her, too, in the borrowed clothes that she 'd worn for the journey.
" i thought it would be easier to just leave you there. " a woman like
3.
When they came back to the house and she was sitting there with the little boy.
" don't be afraid, " he told her. she nodded slowly, her eyes wide. she was so lost in whatever she discovered that tom knew her mistake

GPT-2 completions:
1. When they came back we had a big dinner and the other guys went to see what their opinion was on her. I did an hour and they were happy with it.
2. When they came back to this island there had been another massacre, but he could not help but feel pity for the helpless victim who had been left to die, and that they had failed that day. And so was very, very grateful indeed.
3. When they came back to our house after the morning, I asked if she was sure. She said, "Nope." The two kids were gone that morning. I thought they were back to being a good friend.

When Dost

仅仅从两个模型中采样少量输出，我们就可以看到GPT生成中明显的“浪漫”偏向，它通常会想象一个女人和一个男人之间浪漫互动的对话。另一方面，GPT-2在Reddit文章链接的网页文本上训练，其生成大多采用中性的“they”，包含“博客式”或冒险相关的元素。

通常，任何在数据集上训练的模型都会反映其训练数据中语言的偏见以及人群和事件的过度或代表性不足。在考虑与模型交互的目标受众时，这些模型行为中的偏见非常重要；关于一些有用的指南，我们向您推荐Google的一篇论文，该论文提供了一个数据集开发的框架。³

这个简要介绍应该让您了解创建大型文本语料库时面临的艰巨挑战。考虑到这些，现在让我们看看如何创建我们自己的数据集！

---

³ B. Hutchinson et al., “Towards Accountability for Machine Learning Datasets: Practices from Software Engineering and Infrastructure”, (2020).
⁴ 相比之下，GitHub Copilot支持十几种编程语言。
⁵ M.-A. Lachaux et al., “Unsupervised Translation of Programming Languages”, (2020).

### 是否过滤噪声？

任何人都可以创建 GitHub 仓库，因此项目的质量参差不齐。关于如何让系统在真实场景中运行，我们需要做出一些有意识的选择。在训练数据集中保留一些噪声，会使我们的系统在推理时对噪声输入更具鲁棒性，但也会使其预测结果更具随机性。根据预期用途和整个系统的集成方式，你可能会选择或多或少的噪声数据，并添加预过滤和后过滤操作。

出于本章的教学目的，并为了保持数据准备代码的简洁，我们将不根据星标数或使用情况进行过滤，而是直接获取 GitHub BigQuery 数据集中的所有 Python 文件。然而，数据准备是一个至关重要的步骤，你应该确保尽可能地清理数据集。在我们的案例中，需要考虑的事项包括：是否平衡数据集中的编程语言；过滤低质量数据（例如，通过 GitHub 星标数或其他仓库的引用）；移除重复的代码样本；考虑版权信息；调查文档、注释或文档字符串中使用的语言；以及移除个人身份信息，如密码或密钥。

处理 50 GB 的数据集可能颇具挑战；它需要足够的磁盘空间，并且必须小心不要耗尽内存。在下一节中，我们将看看 🤗 Datasets 如何帮助解决在小型机器上处理大型数据集的这些限制。

### 处理大型数据集

加载非常大的数据集通常是一项具有挑战性的任务，特别是当数据大于机器的内存时。对于大规模预训练数据集，这是一种非常常见的情况。在我们的示例中，我们有 50 GB 的压缩数据和大约 200 GB 的未压缩数据，这对于标准尺寸的笔记本电脑或台式计算机来说，很难解压并加载到内存中。

值得庆幸的是，🤗 Datasets 从设计之初就旨在通过两个特定功能来克服这个问题，让你摆脱内存和硬盘空间的限制：内存映射和流式处理。

#### 内存映射

为了克服内存限制，🤗 Datasets 使用了一种默认启用的零拷贝和零开销内存映射机制。基本上，每个数据集都缓存在驱动器上的一个文件中，该文件是内存中内容的直接映射。🤗 Datasets 不是将数据集加载到内存中，而是打开一个指向该文件的只读指针，并将其用作内存的替代品，基本上是将硬盘驱动器用作内存的直接扩展。

到目前为止，我们主要使用 🤗 Datasets 来访问 Hugging Face Hub 上的远程数据集。在这里，我们将直接加载存储在本地 codeparrot 仓库中的 50 GB 压缩 JSON 文件。由于 JSON 文件是压缩的，我们首先需要解压它们，而 🤗 Datasets 会为我们处理。请注意，这需要大约 180 GB 的可用磁盘空间！然而，它几乎不会使用任何内存。通过在数据集的下载配置中设置 `delete_extracted=True`，我们可以确保尽快删除所有不再需要的文件：

```python
from datasets import load_dataset, DownloadConfig

download_config = DownloadConfig(delete_extracted=True)
dataset = load_dataset("./codeparrot", split="train",
                       download_config=download_config)
```

在底层，🤗 Datasets 通过将它们加载到一个优化的缓存文件中来提取和读取所有压缩的 JSON 文件。让我们看看加载后的数据集有多大：

```python
import psutil

print(f"Number of python files code in dataset : {len(dataset)}")
ds_size = sum(os.stat(f["filename"]).st_size for f in dataset.cache_files)
# os.stat.st_size is expressed in bytes, so we convert to GB
print(f"Dataset size (cache file) : {ds_size / 2**30:.2f} GB")
# Process.memory_info is expressed in bytes, so we convert to MB
print(f"RAM used: {psutil.Process(os.getpid()).memory_info().rss >> 20} MB")
```

```
Number of python files code in dataset : 18695559
Dataset size (cache file) : 183.68 GB
RAM memory used: 4924 MB
```

正如我们所看到的，数据集比我们典型的内存大得多，但我们仍然可以加载和访问它，而且我们实际上只使用了非常有限的内存。

你可能想知道这是否会使我们的训练成为 I/O 密集型。实际上，与模型处理计算相比，NLP 数据通常加载起来非常轻量级，因此这很少成为问题。此外，零拷贝/零开销格式在底层使用 Apache Arrow，这使得访问任何元素都非常高效。根据硬盘驱动器的速度和批处理大小，迭代数据集通常可以以每秒十分之几 GB 到几 GB 的速率进行。这很棒，但如果你无法释放足够的磁盘空间来在本地存储完整数据集怎么办？每个人都知道当收到磁盘已满警告时，需要痛苦地尝试通过查找要删除的隐藏文件来回收几个 GB 的那种无助感。幸运的是，如果你使用 🤗 Datasets 的流式处理功能，你就不需要在本地存储完整数据集！

#### 流式处理

一些数据集（达到 1 TB 或更多）即使放在标准硬盘驱动器上也难以容纳。在这种情况下，除了升级你正在使用的服务器之外，另一种选择是*流式传输*数据集。对于许多可以逐行读取的压缩或未压缩文件格式（如 JSON Lines、CSV 或文本（原始或 zip、gzip 或 zstandard 压缩）），使用 🤗 Datasets 也可以实现这一点。让我们直接从压缩的 JSON 文件加载数据集，而不是从中创建缓存文件：

```python
streamed_dataset = load_dataset('./codeparrot', split="train", streaming=True)
```

正如你将看到的，加载数据集是即时的！在流式处理模式下，压缩的 JSON 文件将被动态打开和读取。我们的数据集现在是一个 Iterable Dataset 对象。这意味着我们不能像 `streamed_dataset[1264]` 那样访问它的随机元素，而是需要按顺序读取它，例如使用 `next(iter(streamed_dataset))`。仍然可以使用像 `shuffle()` 这样的方法，但这些方法将通过获取一个示例缓冲区并在该缓冲区内进行洗牌来操作（缓冲区的大小是可调的）。当多个文件作为原始文件提供时（如我们这里的 184 个文件），`shuffle()` 还会随机化迭代的文件顺序。

流式数据集的样本与非流式数据集的样本是相同的，正如我们所看到的：

```python
iterator = iter(streamed_dataset)

print(dataset[0] == next(iterator))
print(dataset[1] == next(iterator))
```

```
True
True
```

使用流式数据集的主要好处在于，加载此数据集不会在驱动器上创建缓存文件，也不需要任何（显著的）内存。原始文件在请求新的示例批次时被动态提取和读取，并且只有该批次被加载到内存中。这将我们数据集的内存占用从 180 GB 减少到 50 GB。但我们可以更进一步——不是指向本地数据集，我们可以引用 Hub 上的数据集，然后直接下载样本，而无需在本地下载原始文件：

```python
remote_dataset = load_dataset('transformersbook/codeparrot', split="train",
                            streaming=True)
```

此数据集的行为与前一个完全相同，但在幕后动态下载示例。通过这样的设置，我们可以在（几乎）任意小的服务器上使用任意大的数据集。让我们将带有训练集和验证集划分的数据集推送到 Hugging Face Hub，并通过流式处理访问它。

### 将数据集添加到 Hugging Face Hub

将我们的数据集推送到 Hugging Face Hub 将使我们能够：

- 轻松地从我们的训练服务器访问它。
- 查看流式数据集如何与 Hub 上的数据集无缝协作。
- 与社区分享它，包括你，亲爱的读者！

要上传数据集，我们首先需要通过在终端中运行以下命令并提供相关凭据来登录我们的 Hugging Face 账户：

```bash
$ huggingface-cli login
```

这等同于我们在前面章节中使用的 `notebook_login()` 辅助函数。完成后，我们可以直接在 Hub 上创建一个新数据集并上传压缩的 JSON 文件。为简化起见，我们将创建两个仓库：一个用于训练集划分，一个用于验证集划分。我们可以通过运行 CLI 的 `repo create` 命令来实现，如下所示：

```bash
$ huggingface-cli repo create --type dataset --organization transformersbook \
    codeparrot-train
$ huggingface-cli repo create --type dataset --organization transformersbook \
    codeparrot-valid
```

这里我们指定了仓库应该是数据集（与用于存储权重的模型仓库相反），以及我们希望存储仓库的组织。如果你在个人账户下运行此代码，可以省略 `--organization` 标志。接下来，我们需要将这些空仓库克隆到本地机器，将 JSON 文件复制到其中，并将更改推送到 Hub。我们将从我们拥有的 184 个压缩 JSON 文件中取出最后一个作为验证文件（即大约占我们数据集的 0.5%）。执行以下命令将仓库从 Hub 克隆到你的本地机器：

```bash
$ git clone https://huggingface.co/datasets/transformersbook/codeparrot-train
$ git clone https://huggingface.co/datasets/transformersbook/codeparrot-valid
```

接下来，复制除最后一个 GitHub 文件外的所有文件作为训练集：

```bash
$ cd codeparrot-train
$ cp ../codeparrot/*.json.gz .
$ rm ./file-000000000183.json.gz
```

然后提交文件并将其推送到 Hub：

```bash
$ git add .
$ git commit -m "Adding dataset files"
$ git push
```

现在，对验证集重复此过程：

### 构建分词器

既然我们已经收集并加载了大型数据集，接下来让我们看看如何高效地处理数据以供模型使用。在前面的章节中，我们使用了与所用模型配套的分词器。这是合理的，因为这些模型是使用通过分词器中定义的特定预处理流程处理的数据进行预训练的。在使用预训练模型时，重要的是坚持使用为预训练选择的相同预处理设计选择。否则，模型可能会接收到分布外模式或未知词元。

然而，当我们训练新模型时，使用为另一个数据集准备的分词器可能不是最优的。以下是使用现有分词器时可能遇到的几类问题示例：

- T5分词器是在我们之前遇到的C4语料库上训练的，但创建它时使用了广泛的停用词过滤步骤。因此，T5分词器从未见过像“sex”这样的常见英语单词。
- CamemBERT分词器也是在非常大的文本语料库上训练的，但仅包含法语文本（OSCAR语料库的法语子集）。因此，它不知道像“being”这样的常见英语单词。

我们可以在实践中轻松测试每个分词器的这些特性：

```python
from transformers import AutoTokenizer

def tok_list(tokenizer, string):
    input_ids = tokenizer(string, add_special_tokens=False)["input_ids"]
    return [tokenizer.decode(tok) for tok in input_ids]

tokenizer_T5 = AutoTokenizer.from_pretrained("t5-base")
tokenizer_camembert = AutoTokenizer.from_pretrained("camembert-base")

print(f'T5 tokens for "sex": {tok_list(tokenizer_T5,"sex")}')
print(f'CamemBERT tokens for "being": {tok_list(tokenizer_camembert,"being")}')

T5 tokens for "sex": ['', 's', 'ex']
CamemBERT tokens for "being": ['be', 'ing']
```

在许多情况下，将如此短且常见的单词拆分为子部分将是低效的，因为这会增加模型的输入序列长度（其上下文有限）。因此，重要的是要了解用于训练分词器的数据集的领域和预处理。分词器和模型可能会从数据集中编码偏差，这会影响模型的下游行为。因此，为了为我们的数据集创建一个最优的分词器，我们需要自己训练一个。让我们看看如何做到这一点。

训练模型涉及从一组给定的权重开始，并使用来自设计目标上误差信号的反向传播来最小化模型的损失，并找到一组最优权重以使模型执行由训练目标定义的任务。另一方面，训练分词器*不*涉及反向传播或权重。它是一种创建从文本字符串到整数列表的最优映射的方法，该整数列表可以被模型摄取。在当今的分词器中，最优的字符串到整数转换涉及一个词汇表，该词汇表由一个原子字符串列表和一个关联的方法组成，用于转换、规范化、切割或映射文本字符串到使用此词汇表的索引列表。然后，这个索引列表就是我们神经网络的输入。

#### 分词器模型

正如你在第4章中看到的，分词器是一个由四个步骤组成的处理流程：规范化、预分词、分词器模型和后处理。分词器流程中可以在数据上训练的部分是分词器模型。正如我们在第2章中讨论的，有几种子词分词算法可以使用，例如BPE、WordPiece和Unigram。

BPE从一组基本单元（单个字符）开始，通过一个逐步创建新词元的过程来创建词汇表，这些新词元由合并最频繁共同出现的基本单元形成，并将它们添加到词汇表中。这个过程会重复进行，直到达到预定义的词汇表大小。

Unigram从另一端开始，通过用语料库中的所有单词和潜在子词来初始化其基础词汇表。然后，它逐步移除或分割不太有用的词元，以获得越来越小的词汇表，直到达到目标词汇表大小。WordPiece是Unigram的前身，其官方实现从未被Google开源。

这些不同算法对下游性能的影响因任务而异，总体上很难确定一种算法是否明显优于其他算法。BPE和Unigram在大多数情况下都有合理的性能，但让我们看看评估时需要考虑的一些方面。

#### 衡量分词器性能

分词器的最优性和性能在实践中很难衡量。一些可能的指标包括：

- *子词生育率*，计算每个分词单词产生的平均子词数
- *连续单词比例*，指语料库中被分割成至少两个子词元的分词单词的比例
- *覆盖指标*，如分词语料库中未知单词或很少使用的词元的比例

此外，通常还会估计对拼写错误或噪声的鲁棒性，以及模型在此类域外样本上的性能，因为这在很大程度上取决于分词过程。

这些度量提供了关于分词器性能的不同视角，但它们往往忽略了分词器与模型的交互。例如，通过将所有可能的单词包含在词汇表中可以最小化子词生育率，但这将为模型产生一个非常大的词汇表。

最终，各种分词方法的性能通常最好通过使用模型的下游性能作为最终指标来估计。例如，早期BPE方法的良好性能通过展示使用这些分词器和词汇表训练的模型在机器翻译任务上的性能优于基于字符或单词的分词而得到证明。

让我们看看如何构建我们自己的针对Python代码优化的分词器。

#### 用于Python的分词器

我们需要一个针对我们用例的自定义分词器：对Python代码进行分词。对于编程语言，预分词的问题值得讨论。如果我们在空格处分割并移除它们，我们将失去所有缩进信息，这在Python中对于程序的语义很重要（想想while循环或if-then-else语句）。另一方面，换行符没有意义，可以添加或移除而不影响语义。类似地，在标点符号（如下划线）处分割，下划线用于将几个子部分组合成一个变量名，可能不如在自然语言中那么有意义。因此，使用自然语言预分词器来分词代码可能不是最优的。

让我们看看Hub上提供的集合中是否有任何分词器可能对我们有用。我们想要一个保留空格的分词器，因此一个好的候选者可能是像GPT-2那样的字节级分词器。让我们加载这个分词器并探索其分词特性：

```python
from transformers import AutoTokenizer

python_code = r"""def say_hello():
    print("Hello, World!")

# Print it
say_hello()
"""
tokenizer = AutoTokenizer.from_pretrained("gpt2")
print(tokenizer(python_code).tokens())

['def', 'Ġsay', '_', 'hello', '():', 'Ċ', 'Ġ', 'Ġ', 'Ġ', 'Ġprint', '(', '"', 'Hello', ',', 'ĠWorld', '!', '"', ')', 'Ċ', '#', 'ĠPrint', 'Ġit', 'Ċ', 'say', '_', 'hello', '()', 'Ċ']
```

Python 有一个内置的 `tokenize` 模块，可以将 Python 代码字符串分割成有意义的单元（代码操作、注释、缩进和去缩进等）。使用这种方法的一个问题是，这个预分词器是基于 Python 的，因此通常相当慢，并且受限于 Python 全局解释器锁（GIL）。另一方面，🤗 Transformers 库中的大多数分词器由 🤗 Tokenizers 库提供，并使用 Rust 编码。Rust 分词器在训练和使用上快了几个数量级，因此考虑到我们语料库的规模，我们很可能希望使用它们。

这是一个相当奇怪的输出，所以让我们通过运行分词器管道的各个子模块来尝试理解这里发生了什么。首先，让我们看看这个分词器应用了什么归一化：

```python
print(tokenizer.backend_tokenizer.normalizer)
```

None

正如我们所见，GPT-2 分词器不使用任何归一化。它直接处理原始 Unicode 输入，没有任何归一化步骤。现在让我们看看预分词化：

```python
print(tokenizer.backend_tokenizer.pre_tokenizer.pre_tokenize_str(python_code))
```

```python
[('def', (0, 3)), ('Ġsay', (3, 7)), ('_', (7, 8)), ('hello', (8, 13)), ('():', (13, 16)), ('ĠĠĠĠ', (16, 20)), ('Ġprint', (20, 26)), ('("', (26, 28)), ('Hello', (28, 33)), (',', (33, 34)), ('ĠWorld', (34, 40)), ('!")', (40, 43)), ('Ġ#', (43, 45)), ('ĠPrint', (45, 51)), ('Ġit', (51, 54)), ('ĠC', (54, 55)), ('ĠC', (55, 56)), ('say', (56, 59)), ('_', (59, 60)), ('hello', (60, 65)), ('()', (65, 67)), ('C', (67, 68))]
```

所有这些 Ġ 符号是什么，伴随标记的数字又是什么？让我们解释一下这两者，看看我们是否能更好地理解这个分词器的工作原理。

让我们从数字开始。🤗 Tokenizers 有一个非常有用的功能，用于在字符串和标记之间切换，称为*偏移跟踪*。输入字符串上的所有操作都会被跟踪，因此可以确切知道分词后每个标记对应输入字符串的哪个部分。这些数字只是指示每个标记来自原始字符串的哪个位置；例如，第一行中的单词 'hello' 对应于原始字符串中的字符 8 到 13。如果在归一化步骤中删除了某些字符，我们仍然可以将每个标记与原始字符串中的相应部分关联起来。

分词文本的另一个奇特特征是奇怪的字符，如 Ċ 和 Ġ。*字节级*意味着这个分词器处理的是字节而不是 Unicode 字符。每个 Unicode 字符由 1 到 4 个字节组成，具体取决于字符。字节的好处在于，虽然 Unicode 字母表中有 143,859 个 Unicode 字符，但字节字母表中只有 256 个元素，你可以将每个 Unicode 字符表示为这些字节的序列。如果我们处理字节，我们就可以将所有由 UTF-8 世界组成的字符串表示为这个 256 个值的字母表中的更长字符串。也就是说，我们可以有一个仅使用 256 个单词字母表的模型，并且能够处理任何 Unicode 字符串。让我们看看一些字符的字节表示是什么样子的：

```python
a, e = u"a", u"€"
byte = ord(a.encode("utf-8"))
print(f'`{a}` is encoded as `{a.encode("utf-8")}` with a single byte: {byte}')
byte = [ord(chr(i)) for i in e.encode("utf-8")]
print(f'`{e}` is encoded as `{e.encode("utf-8")}` with three bytes: {byte}')

`a` is encoded as `b'a'` with a single byte: 97
`€` is encoded as `b'\xe2\x82\xac'` with three bytes: [226, 130, 172]
```

此时你可能会想：为什么要在字节级别上工作？回想一下我们在第 2 章关于字符和单词标记之间权衡的讨论。我们可以决定从 143,859 个 Unicode 字符构建我们的词汇表，但我们也希望将单词——即 Unicode 字符的组合——包含在我们的词汇表中，因此这个（已经非常大的）大小只是词汇表总大小的下限。这将使我们模型的嵌入层非常大，因为它包含每个词汇表标记的一个向量。

另一方面，如果我们只使用 256 个字节值作为我们的词汇表，输入序列将被分割成许多小片段（每个字节构成 Unicode 字符），因此我们的模型将不得不处理长输入，并花费大量计算能力从单独的字节重建 Unicode 字符，然后从这些字符重建单词。有关此开销的详细研究，请参阅 ByT5 模型发布附带的论文。⁶

一个折中方案是通过扩展 256 个单词的词汇表，添加最常见的字节组合，来构建一个中等大小的词汇表。这是 BPE 算法采用的方法。其思想是通过迭代合并词汇表中最频繁共现的标记对，逐步构建一个预定义大小的词汇表。例如，如果 t 和 h 经常一起出现，就像在英语中一样，我们将添加一个标记 th 到词汇表中来建模这对标记，而不是将它们分开。t 和 h 标记保留在词汇表中，用于标记它们不一起出现的情况。从基本单元的基本词汇表开始，我们就可以有效地建模任何字符串。

6 L. Xue et al., "ByT5: Towards a Token-Free Future with Pre-Trained Byte-to-Byte Models", (2021).

注意不要将“字节对编码”中的“字节”与“字节级”中的“字节”混淆。字节对编码这个名称来自 Philip Gage 在 1994 年提出的一种数据压缩技术，最初是在字节上操作的。⁷ 与这个名字可能暗示的不同，NLP 中的标准 BPE 算法通常在 Unicode 字符串上操作，而不是字节（尽管有一种新型的 BPE 专门在字节上操作，称为*字节级 BPE*）。如果我们以字节形式读取 Unicode 字符串，我们就可以重用一个简单的 BPE 子词分割算法。

在 NLP 中使用典型的 BPE 算法时，只有一个问题。这些算法设计用于处理干净的 Unicode 字符串作为输入，而不是字节，并且期望输入中是常规的 ASCII 字符，没有空格或控制字符。但在对应于前 256 个字节的 Unicode 字符中，有许多控制字符（换行符、制表符、转义符、换行符和其他不可打印字符）。为了克服这个问题，GPT-2 分词器首先将所有 256 个输入字节映射到标准 BPE 算法可以轻松处理的 Unicode 字符串——也就是说，我们将我们的 256 个基本值映射到所有对应于标准可打印 Unicode 字符的 Unicode 字符串。

这些 Unicode 字符是每个编码为 1 个字节还是更多并不重要；重要的是我们最终有 256 个单个值，构成我们的基础词汇表，并且这 256 个值能被我们的 BPE 算法正确处理。让我们看看 GPT-2 分词器的一些映射示例。我们可以按如下方式访问整个映射：

```python
from transformers.models.gpt2.tokenization_gpt2 import bytes_to_unicode

byte_to_unicode_map = bytes_to_unicode()
unicode_to_byte_map = dict((v, k) for k, v in byte_to_unicode_map.items())
base_vocab = list(unicode_to_byte_map.keys())

print(f'Size of our base vocabulary: {len(base_vocab)}')
print(f'First element: `{base_vocab[0]}`, last element: `{base_vocab[-1]}`')

Size of our base vocabulary: 256
First element: `!`, last element: `Ñ`
```

我们可以在表 10-1 中查看一些常见的字节值和相关的映射 Unicode 字符。

> 7 P. Gage, “A New Algorithm for Data Compression,” *The C Users Journal* 12, no. 2 (1994): 23–38, https://dx.doi.org/10.14569/IJACSA.2012.030803.

表 10-1. BPE 中字符映射示例

| 描述 | 字符 | 字节 | 映射后的字节 |
| :--- | :--- | :--- | :--- |
| 常规字符 | `a` 和 `?` | 97 和 63 | `a` 和 `?` |
| 一个不可打印的控制字符（回车符） | `U+000D` | 13 | `Ç` |
| 一个空格 | ` ` | 32 | `Ġ` |
| 一个不间断空格 | `\xa0` | 160 | `į` |
| 一个换行符 | `\n` | 10 | `Ċ` |

我们本可以使用更明确的转换，比如将换行符映射到 NEWLINE 字符串，但 BPE 算法通常设计用于处理字符。因此，为每个字节字符保留一个 Unicode 字符更容易与开箱即用的 BPE 算法一起处理。现在我们已经介绍了 Unicode 编码的黑魔法，我们可以更好地理解我们的分词转换了：

```python
print(tokenizer.backend_tokenizer.pre_tokenizer.pre_tokenize_str(python_code))
[('def', (0, 3)), ('Ġsay', (3, 7)), ('_', (7, 8)), ('hello', (8, 13)), ('():', (13, 16)), ('ĠĊĊĊ', (16, 20)), ('Ġprint', (20, 26)), ('("', (26, 28)), ('Hello', (28, 33)), (',', (33, 34)), ('ĠWorld', (34, 40)), ('!")', (40, 43)), ('Ġ#', (43, 45)), ('ĠPrint', (45, 51)), ('ĠGit', (51, 54)), ('Ċ', (54, 55)), ('Ċ', (55, 56)), ('say', (56, 59)), ('_', (59, 60)), ('hello', (60, 65)), ('()', (65, 67)), ('Ċ', (67, 68))]
```

我们可以识别出换行符，正如我们现在知道的，它们被映射到 Ċ，以及空格，映射到 Ġ。我们还看到：

- 空格，特别是连续的空格，被保留（例如，'ĠĊĊĊ' 中的三个空格）。
- 连续的空格被视为一个单词。
- 每个单词前的空格都附着在并被视为后续单词的一部分（例如，在 'Ġsay' 中）。

现在让我们尝试使用 BPE 模型。正如我们提到的，它负责将单词分割成子单元，直到所有子单元都属于预定义的词汇表。

我们的 GPT-2 分词器的词汇表包含 50,257 个单词：

- 包含 256 个字节值的基础词汇表
- 通过反复合并最常共现的标记创建的 50,000 个额外标记
- 添加到词汇表中以表示文档边界的特殊字符

我们可以通过查看分词器的 length 属性轻松检查这一点：

```python
print(f"Size of the vocabulary: {len(tokenizer)}")
```

词汇表大小：50257

在我们的输入代码上运行完整流程后，得到以下输出：

```
print(tokenizer(python_code).tokens())
['def', 'Ġsay', '_', 'hello', '():', 'Ġ', 'Ġ', 'Ġ', 'Ġ', 'Ġprint', '("',
'Hello', ',', 'ĠWorld', '!"', ')', '#', 'Ġprint', 'Ġit', 'Ġ', 'Ġ', 'say', '_',
'hello', '()', 'Ġ']
```

如我们所见，BPE分词器保留了大部分单词，但会将我们缩进中的多个空格拆分为几个连续的空格。发生这种情况是因为该分词器并非专门针对代码进行训练，而是主要针对连续空格很少出现的文本。因此，BPE模型在词汇表中没有包含用于缩进的特定标记。这是分词器模型不适合数据集领域的一个案例。正如我们之前讨论的，解决方案是在目标语料库上重新训练分词器。那么，让我们开始吧！

#### 训练分词器

让我们在我们的语料库的一个片段上重新训练我们的字节级BPE分词器，以获得一个更适合Python代码的词汇表。重新训练🤗 Transformers提供的分词器很简单。我们只需要：

-   指定我们的目标词汇表大小。
-   准备一个迭代器，向其提供要处理的输入字符串列表，以训练分词器的模型。
-   调用 `train_new_from_iterator()` 方法。

与通常需要记忆训练语料库中大量特定细节的深度学习模型不同，分词器实际上只是被训练来提取主要的统计数据。简而言之，分词器只是被训练来了解哪些字母组合在我们的语料库中最常见。

因此，你不一定需要在非常大的语料库上训练你的分词器；语料库只需要能代表你的领域，并且足够大，以便分词器能够提取具有统计意义的度量。但根据词汇表大小和语料库中的确切文本，分词器最终可能会存储一些意想不到的单词。例如，当我们查看GPT-2分词器词汇表中最长的单词时，我们可以看到这一点：

```
tokens = sorted(tokenizer.vocab.items())
```

```
'................................................................................',
'AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA',
'
------------------------------------------------------------------------
',
'================================================================================',
'________________________________________________________________________________' ]
```

这些标记看起来像是分隔线，可能在论坛上使用。这是有道理的，因为GPT-2是在以Reddit为中心的语料库上训练的。现在让我们看看最后添加到词汇表中的单词，也就是最不常见的单词：

```
tokens = sorted(tokenizer.vocab.items(), key=lambda x: x[1], reverse=True)
print([f'{tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[:12]]);
```

```
['<|endoftext|>', ' gazed', ' informants', ' Collider', ' regress', 'ominated',
 ' amplification', ' Compar', '..."', ' (/', 'Commission', ' Hitman']
```

第一个标记 `<|endoftext|>` 是用于指定文本序列结束的特殊标记，是在BPE词汇表构建之后添加的。对于这些标记中的每一个，我们的模型都必须学习一个相关的词嵌入，我们可能不希望嵌入矩阵包含太多噪声词。还要注意，一些非常具有时间和空间特定性的世界知识（例如，像Hitman和Commission这样的专有名词）是如何通过这些词在词汇表中被赋予单独的标记和相关向量，从而嵌入到我们建模方法的非常底层的。BPE分词器创建此类特定标记也可能表明目标词汇表太大或语料库包含特殊的标记。

让我们在我们的语料库上训练一个新的分词器，并检查它学习到的词汇表。由于我们只需要一个能合理代表我们数据集统计信息的语料库，让我们从我们的语料库中选择大约1-2 GB的数据，或者大约100,000个文档：

```
from tqdm.auto import tqdm

length = 100000
dataset_name = 'transformersbook/codeparrot-train'
dataset = load_dataset(dataset_name, split="train", streaming=True)
iter_dataset = iter(dataset)

def batch_iterator(batch_size=10):
    for _ in tqdm(range(0, length, batch_size)):
        yield [next(iter_dataset)['content'] for _ in range(batch_size)]

new_tokenizer = tokenizer.train_new_from_iterator(batch_iterator(),
                                                  vocab_size=12500,
                                                  initial_alphabet=base_vocab)
```

让我们研究一下我们的BPE算法创建的第一个和最后一个单词，以了解我们的词汇表有多相关。我们跳过256个字节标记，查看之后添加的第一个标记：

```
tokens = sorted(new_tokenizer.vocab.items(), key=lambda x: x[1], reverse=False)
print([f'{tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[257:280]]);
[' ', ' ', ' ', ' ', ' ', 'se', 'in', ' ', 're', 'on', 'te', '\n', '\n', 'or', 'st', 'de', '\n', 'th', 'le', '=', 'lf', 'self', 'me', 'al']
```

在这里，我们可以看到各种标准级别的缩进和空白标记，以及像 `self`、`or` 和 `in` 这样的常见Python短关键字。这是一个好迹象，表明我们的BPE算法正在按预期工作。现在让我们检查一下最后的单词：

```
print([f'{new_tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[-12:]]);
[' capt', ' embedded', ' regarding', ' Bundle', ' 355', ' recv', ' dmp', ' vault', ' Mongo', ' possibly', ' implementation', ' Matches']
```

这里仍然有一些相对常见的单词，比如 `recv`，以及一些可能来自注释的更嘈杂的单词。

我们也可以对我们简单的Python代码示例进行分词，以查看我们的分词器在简单示例上的表现：

```
print(new_tokenizer(python_code).tokens())
['def', 'Gs', 'ay', '_', 'hello', '():', 'GGGG', 'Gprint', '(', "'", 'Hello', ',', 'GWor', 'ld', '!")', 'G#', 'GPrint', 'Git', 'C', 'C', 's', 'ay', '_', 'hello', '()', 'C']
```

尽管它们不是代码关键字，但看到像 `World` 或 `say` 这样的常见英语单词被我们的分词器拆分，还是有点烦人，因为我们期望它们在语料库中相当频繁地出现。让我们检查一下所有Python保留关键字是否都在词汇表中：

```
import keyword

print(f'There are in total {len(keyword.kwlist)} Python keywords.')
for keyw in keyword.kwlist:
    if keyw not in new_tokenizer.vocab:
        print(f'No, keyword `{keyw}` is not in the vocabulary')

There are in total 35 Python keywords.
No, keyword `await` is not in the vocabulary
No, keyword `finally` is not in the vocabulary
No, keyword `nonlocal` is not in the vocabulary
```

看来有几个相当频繁的关键字，比如 `finally`，也不在词汇表中。让我们尝试使用我们数据集的更大样本来构建一个更大的词汇表。例如，我们可以构建一个包含32,768个单词的词汇表（8的倍数对于某些高效的GPU/TPU计算更好），并在我们语料库的两倍大的片段上训练分词器：

```
length = 200000
new_tokenizer_larger = tokenizer.train_new_from_iterator(batch_iterator(),
    vocab_size=32768, initial_alphabet=base_vocab)
```

我们不期望在添加更多文档时最频繁的标记会发生太大变化，但让我们看看最后的标记：

```
tokens = sorted(new_tokenizer_larger.vocab.items(), key=lambda x: x[1],
                reverse=False)
print([f'{tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[-12:]]);
```

```
['lineEdit', 'spik', ' BC', ' pective', 'OTA', ' theus', ' FLUSH', ' excutils',
'00000002', ' DIVISION', 'CursorPosition', ' InfoBar']
```

简要检查没有发现任何常规的编程关键字，这是有希望的。让我们尝试用新的更大的分词器对我们的示例代码进行分词：

```
print(new_tokenizer_larger(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'ĠĠĠĠ', 'Ġprint', '(', 'Hello', ',',
'ĠWorld', '!')', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 'say', '_', 'hello', '()',
'Ġ']
```

在这里，缩进也方便地保留在词汇表中，我们看到像 `Hello`、`World` 和 `say` 这样的常见英语单词也作为单个标记包含在内。这似乎更符合我们对模型在下游任务中可能看到的数据的期望。让我们像之前一样研究一下常见的Python关键字：

```
for keyw in keyword.kwlist:
    if keyw not in new_tokenizer_larger.vocab:
        print(f'No, keyword `{keyw}` is not in the vocabulary')
```

```
No, keyword `nonlocal` is not in the vocabulary
```

我们仍然缺少 `nonlocal` 关键字，但它在实践中也很少使用，因为它使语法更复杂。将其排除在词汇表之外似乎是合理的。经过这次手动检查，我们更大的分词器似乎很适合我们的任务——但正如我们之前提到的，在没有衡量模型性能的情况下，客观评估分词器的性能是一项具有挑战性的任务。我们将继续使用这个分词器并训练一个模型，看看它在实践中效果如何。

![](img/5a3afccbac19a77dd92544d26c81e0e9_344_0.png)

通过比较分词后代码示例的序列长度，你可以轻松验证新的分词器比标准的GPT-2分词器效率大约高一倍。我们的分词器编码文本所使用的标记大约是现有分词器的一半，这为我们免费提供了两倍的有效模型上下文。当我们使用新的分词器在大小为1,024的上下文窗口上训练一个新模型时，它相当于使用旧分词器在大小为2,048的上下文窗口上训练相同的模型，其优势在于速度更快且内存效率更高。

#### 在 Hub 上保存自定义分词器

既然我们的分词器已经训练完成，就该保存它了。保存它并能从任何地方访问它的最简单方法是将其推送到 Hugging Face Hub。这在后续使用独立的训练服务器时将特别有用。

要创建一个私有模型仓库并将我们的分词器作为第一个文件保存其中，我们可以直接使用分词器的 `push_to_hub()` 方法。由于我们已经通过 `huggingface-cli login` 完成了账户认证，我们可以简单地按如下方式推送分词器：

```python
model_ckpt = "codeparrot"
org = "transformersbook"
new_tokenizer_larger.push_to_hub(model_ckpt, organization=org)
```

如果你不想推送到一个组织，可以简单地省略 `organization` 参数。这将在你的命名空间下创建一个名为 `codeparrot` 的仓库，然后任何人都可以通过运行以下代码来加载它：

```python
reloaded_tokenizer = AutoTokenizer.from_pretrained(org + "/" + model_ckpt)
print(reloaded_tokenizer(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'ĠĠĠĠ', 'Ġprint', '("', 'Hello', ',', 'ĠWorld', '!"', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 'say', '_', 'hello', '()', 'Ġ']
```

从 Hub 加载的分词器的行为与我们刚才看到的完全一致。我们也可以在 Hub 上查看其文件和保存的词汇表。为了可复现性，让我们也保存我们较小的分词器：

```python
new_tokenizer.push_to_hub(model_ckpt + "-small-vocabulary", organization=org)
```

以上是深入构建特定用例分词器的过程。接下来，我们将最终创建一个新模型并从头开始训练它。

### 从头训练模型

这可能是你一直在等待的部分：模型训练。在本节中，我们将决定哪种架构最适合该任务，初始化一个没有预训练权重的新模型，设置一个自定义的数据加载类，并创建一个可扩展的训练循环。在最后的高潮部分，我们将分别训练具有 1.11 亿和 15 亿参数的小型和大型 GPT-2 模型！但让我们不要操之过急。首先，我们需要决定哪种架构最适合代码自动补全。

![](img/5a3afccbac19a77dd92544d26c81e0e9_346_0.png)

在本节中，我们将实现一个比通常更长的脚本，以在分布式基础设施上训练模型。因此，你不应该独立运行每个代码片段，而应该下载 🤗 Transformers 仓库中提供的脚本。请按照随附的说明，在你的硬件上使用 🤗 Accelerate 执行该脚本。

#### 预训练目标的故事

既然我们有了大规模的预训练语料库和一个高效的分词器，我们就可以开始思考如何预训练一个 Transformer 模型。面对如此庞大的代码库，其中包含如图 10-1 所示的代码片段，我们可以处理多项任务。我们选择哪一项任务将影响我们对预训练目标的选择。让我们看看三个常见的任务。

![](img/5a3afccbac19a77dd92544d26c81e0e9_346_1.png)

##### 因果语言建模

文本数据的一个自然任务是向模型提供代码样本的开头，并要求它生成可能的补全。这是一个自监督训练目标，我们可以使用没有标注的数据集。这应该听起来很熟悉：它就是我们在第 5 章遇到的*因果语言建模*任务。一个直接相关的下游任务是代码自动补全，因此我们肯定会将此模型列入候选名单。如图 10-2 所示，仅解码器架构（如 GPT 系列模型）通常最适合此任务。

![](img/5a3afccbac19a77dd92544d26c81e0e9_347_0.png)

图 10-2. 在因果语言建模中，未来的 token 被遮蔽，模型需要预测它们；通常为此类任务使用解码器模型，如 GPT

##### 掩码语言建模

一个相关但略有不同的任务是向模型提供一个带噪声的代码样本，例如将一条代码指令替换为随机或遮蔽的词，并要求它重建原始的干净样本，如图 10-3 所示。这也是一个自监督训练目标，通常被称为掩码语言建模或去噪目标。很难想到一个与去噪直接相关的下游任务，但去噪通常是一个很好的预训练任务，可以学习通用表示，以便用于后续的下游任务。我们在前面章节中使用的许多模型（如 BERT 和 XLM-RoBERTa）都是以这种方式预训练的。因此，在大规模语料库上训练掩码语言模型，可以与在具有有限标注样本的下游任务上微调模型相结合。

![](img/5a3afccbac19a77dd92544d26c81e0e9_347_1.png)

图 10-3. 在掩码语言建模中，部分输入 token 被遮蔽或替换，模型的任务是预测原始 token；这是 Transformer 模型编码器分支的基础架构

##### 序列到序列训练

一个替代任务是使用启发式方法（如正则表达式）将注释或文档字符串与代码分离，并构建一个大规模的（代码，注释）对数据集，该数据集可用作标注数据集。然后，训练任务是一个监督训练目标，其中一类（代码或注释）用作模型的输入，另一类（注释或代码）用作标签。这是一个使用（输入，标签）对的监督学习案例，如图 10-4 所示。有了大规模、干净且多样化的数据集以及具有足够容量的模型，我们可以尝试训练一个模型，使其学会将注释转录为代码，反之亦然。与此监督训练任务直接相关的下游任务是根据代码生成文档，或根据文档生成代码，具体取决于我们如何设置输入/输出。在这种设置下，一个序列被翻译成另一个序列，这正是编码器-解码器架构（如 T5、BART 和 PEGASUS）大放异彩的地方。

![](img/5a3afccbac19a77dd92544d26c81e0e9_348_0.png)

图 10-4. 使用编码器-解码器架构处理序列到序列任务，其中输入使用启发式方法分割为注释/代码对：模型接收一个元素作为输入，并需要生成另一个元素

由于我们想要构建一个代码自动补全模型，我们将选择第一个目标，并为此任务选择 GPT 架构。那么，让我们初始化一个新的 GPT-2 模型吧！

#### 初始化模型

这是本书中我们第一次不使用 `from_pretrained()` 方法加载模型，而是初始化新模型。然而，我们将加载 `gpt2-xl` 的配置，以便使用相同的超参数，仅为新的分词器调整词汇表大小。然后，我们使用 `from_config()` 方法用此配置初始化一个新模型：

```python
from transformers import AutoConfig, AutoModelForCausalLM, AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
config = AutoConfig.from_pretrained("gpt2-xl", vocab_size=len(tokenizer))
model = AutoModelForCausalLM.from_config(config)
```

让我们检查一下模型实际有多大：

```python
print(f'GPT-2 (xl) size: {model_size(model)/1000**2:.1f}M parameters')
```

```
GPT-2 (xl) size: 1529.6M parameters
```

这是一个 15 亿参数的模型！容量非常大，但我们也有一个大型数据集。通常，只要数据集足够大，大型语言模型的训练效率会更高。让我们将新初始化的模型保存到 *models/* 文件夹中，并将其推送到 Hub：

```python
model.save_pretrained("models/" + model_ckpt, push_to_hub=True,
                     organization=org)
```

考虑到检查点的大小（> 5 GB），将模型推送到 Hub 可能需要几分钟。由于这个模型相当大，我们还将创建一个较小的版本，在扩大规模之前先训练它以确保一切正常。我们将以标准 GPT-2 大小为基础：

```python
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
config_small = AutoConfig.from_pretrained("gpt2", vocab_size=len(tokenizer))
model_small = AutoModelForCausalLM.from_config(config_small)

print(f'GPT-2 size: {model_size(model_small)/1000**2:.1f}M parameters')
```

```
GPT-2 size: 111.0M parameters
```

让我们也将它保存到 Hub，以便于共享和重用：

```python
model_small.save_pretrained("models/" + model_ckpt + "-small", push_to_hub=True,
                           organization=org)
```

现在我们有了两个可以训练的模型，我们需要确保在训练期间能够高效地向它们输入数据。

#### 实现数据加载器

为了能够以最大效率进行训练，我们希望向模型提供填满其上下文的序列。例如，如果模型的上下文长度为 1,024 个 token，我们总是希望在训练期间提供 1,024 个 token 的序列。但我们的一些代码示例可能短于或长于 1,024 个 token。为了向模型提供完整 `sequence_length` 的批次，我们应该要么丢弃最后一个不完整的序列，要么对其进行填充。然而，这将使我们的训练效率略有降低，并迫使我们处理填充和遮蔽填充 token 标签的问题。我们更受计算能力而非数据量的限制，因此我们将在这里采取简单高效的方法。我们可以使用一个小技巧来确保我们不会丢失太多尾部片段：我们可以对多个示例进行分词，然后将它们连接起来，用特殊的序列结束 token 分隔，以获得一个非常长的序列。最后，我们将这个序列分成大小相等的块，如图 10-5 所示。通过这种方法，我们最多只会在末尾丢失一小部分数据。

#### 定义训练循环

我们现在已具备编写训练循环的所有要素。训练我们自己的语言模型有一个明显的限制，即我们所使用的GPU的内存限制。即使在现代显卡上，你也无法在合理时间内训练出GPT-2规模的模型。在本教程中，我们将实现*数据并行*，这将帮助我们利用多个GPU进行训练。幸运的是，我们可以使用🤗 Accelerate来使我们的代码具备可扩展性。🤗 Accelerate库旨在使分布式训练——以及更换底层训练硬件——变得简单。我们也可以使用Trainer进行分布式训练，但🤗 Accelerate让我们能完全控制训练循环，这正是我们这里想要探索的。

🤗 Accelerate提供了一个简单的API，使训练脚本能够以混合精度在任何类型的分布式设置（单GPU、多GPU和TPU）中运行。相同的代码随后可以无缝地在你的本地机器上运行以进行调试，或在你强大的训练集群上运行以进行最终训练。你只需要对原生的PyTorch训练循环进行少量更改：

```python
import torch
import torch.nn.functional as F
from datasets import load_dataset
from accelerate import Accelerator

accelerator = Accelerator()

model = torch.nn.Transformer()
optimizer = torch.optim.Adam(model.parameters())
dataset = load_dataset('my_dataset')
data = torch.utils.data.DataLoader(dataset, shuffle=True)
model, optimizer, data = accelerator.prepare(model, optimizer, data)

model.train()
for epoch in range(10):
    for source, targets in data:
        optimizer.zero_grad()
        output = model(source)
        loss = F.cross_entropy(output, targets)
        accelerator.backward(loss)
        optimizer.step()
```

更改的核心部分是调用`prepare()`，它确保模型、优化器和数据加载器都已准备好并分布在基础设施上。对PyTorch训练循环的这些微小更改使你能够轻松地在不同基础设施上扩展训练。考虑到这一点，让我们开始构建训练脚本并定义一些辅助函数。首先，我们设置训练的超参数，并将它们包装在一个Namespace中以便于访问：

```python
from argparse import Namespace

# 注释掉的参数对应于小模型
config = {"train_batch_size": 2, # 12
          "valid_batch_size": 2, # 12
          "weight_decay": 0.1,
          "shuffle_buffer": 1000,
          "learning_rate": 2e-4, # 5e-4
          "lr_scheduler_type": "cosine",
          "num_warmup_steps": 750, # 2000
          "gradient_accumulation_steps": 16, # 1
          "max_train_steps": 50000, # 150000
          "max_eval_steps": -1,
          "seq_length": 1024,
          "seed": 1,
          "save_checkpoint_steps": 50000} # 15000

args = Namespace(**config)
```

接下来，我们设置训练日志。由于我们是从头开始训练模型，训练过程将花费一段时间并需要昂贵的基础设施。因此，我们希望确保所有相关信息都被存储且易于访问。`setup_logging()`方法设置了三个级别的日志记录：使用标准Python Logger、TensorBoard和Weights & Biases。根据你的偏好和用例，你可以在此处添加或移除日志框架：

```python
from torch.utils.tensorboard import SummaryWriter
import logging
import wandb

def setup_logging(project_name):
    logger = logging.getLogger(__name__)
    logging.basicConfig(
        format="%(asctime)s - %(levelname)s - %(name)s - %(message)s",
        datefmt="%m/%d/%Y %H:%M:%S", level=logging.INFO, handlers=[
        logging.FileHandler(f"log/debug_{accelerator.process_index}.log"),
        logging.StreamHandler()])
    if accelerator.is_main_process: # 我们只想设置一次日志
        wandb.init(project=project_name, config=args)
        run_name = wandb.run.name
        tb_writer = SummaryWriter()
        tb_writer.add_hparams(vars(args), {'0': 0})
        logger.setLevel(logging.INFO)
        datasets.utils.logging.set_verbosity_debug()
        transformers.utils.logging.set_verbosity_info()
    else:
        tb_writer = None
        run_name = ''
        logger.setLevel(logging.ERROR)
```

例如，我们可以通过定义输入字符串的字符长度来确保我们的分词示例中大约有一百个完整的序列：

```
input_characters = number_of_sequences * sequence_length * characters_per_token
```

其中：

- `input_characters` 是输入到我们分词器的字符串中的字符数。
- `number_of_sequences` 是我们希望从分词器获得的（截断的）序列数量（例如，100）。
- `sequence_length` 是分词器返回的每个序列的token数量（例如，1,024）。
- `characters_per_token` 是每个输出token的平均字符数，我们需要首先估算这个值。

如果我们输入一个包含`input_characters`个字符的字符串，那么平均我们将得到`number_of_sequences`个输出序列，并且我们可以轻松计算出通过丢弃最后一个序列我们损失了多少输入数据。如果`number_of_sequences`=100，这意味着我们堆叠了大约100个序列，最多损失最后一个元素，该元素可能太短或太长。这对应于最多损失我们数据集的1%。同时，这种方法确保我们不会因为截断大多数文件结尾而引入偏差。

让我们首先估算我们数据集中每个token的平均字符长度：

```python
examples, total_characters, total_tokens = 500, 0, 0
dataset = load_dataset('transformersbook/codeparrot-train', split='train',
                      streaming=True)

for _, example in tqdm(zip(range(examples), iter(dataset)), total=examples):
    total_characters += len(example['content'])
    total_tokens += len(tokenizer(example['content']).tokens())

characters_per_token = total_characters / total_tokens
print(characters_per_token)
3.6233025034779565
```

有了这个，我们就拥有了创建自己的`IterableDataset`（这是PyTorch提供的一个辅助类）所需的一切，以为模型准备恒定长度的输入。我们只需要继承`IterableDataset`并设置`__iter__()`函数，该函数使用我们刚刚讨论过的逻辑来生成下一个元素：

```python
import torch
from torch.utils.data import IterableDataset

class ConstantLengthDataset(IterableDataset):
    def __init__(self, tokenizer, dataset, seq_length=1024,
                 num_of_sequences=1024, chars_per_token=3.6):
        self.tokenizer = tokenizer
        self.concat_token_id = tokenizer.eos_token_id
        self.dataset = dataset
        self.seq_length = seq_length
        self.input_characters = seq_length * chars_per_token * num_of_sequences

    def __iter__(self):
        iterator = iter(self.dataset)
        more_examples = True
        while more_examples:
            buffer, buffer_len = [], 0
            while True:
                if buffer_len >= self.input_characters:
                    m=f"Buffer full: {buffer_len}>={self.input_characters:.0f}"
                    print(m)
                    break
                try:
                    m=f"Fill buffer: {buffer_len}<{self.input_characters:.0f}"
                    print(m)
                    buffer.append(next(iterator)["content"])
                    buffer_len += len(buffer[-1])
                except StopIteration:
                    iterator = iter(self.dataset)

            all_token_ids = []
            tokenized_inputs = self.tokenizer(buffer, truncation=False)
            for tokenized_input in tokenized_inputs["input_ids"]:
                all_token_ids.extend(tokenized_input + [self.concat_token_id])

            for i in range(0, len(all_token_ids), self.seq_length):
                input_ids = all_token_ids[i : i + self.seq_length]
                if len(input_ids) == self.seq_length:
                    yield torch.tensor(input_ids)
```

`__iter__()`函数会构建一个字符串缓冲区，直到它包含足够的字符。缓冲区中的所有元素都被分词并与EOS token连接，然后`all_token_ids`中的长序列被分割成`seq_length`大小的块。通常，我们需要注意力掩码来堆叠不同长度的填充序列，并确保在训练期间忽略填充。我们通过只提供相同（最大）长度的序列来处理这个问题，因此我们这里不需要掩码，只返回`input_ids`。让我们测试我们的可迭代数据集：

```python
shuffled_dataset = dataset.shuffle(buffer_size=100)
constant_length_dataset = ConstantLengthDataset(tokenizer, shuffled_dataset,
                                                num_of_sequences=10)
dataset_iterator = iter(constant_length_dataset)

lengths = [len(b) for _, b in zip(range(5), dataset_iterator)]
print(f"Lengths of the sequences: {lengths}")
```

```
Fill buffer: 0<36864
Fill buffer: 3311<36864
Fill buffer: 9590<36864
Fill buffer: 22177<36864
Fill buffer: 25530<36864
Fill buffer: 31098<36864
Fill buffer: 32232<36864
Fill buffer: 33867<36864
Buffer full: 41172>=36864
Lengths of the sequences: [1024, 1024, 1024, 1024, 1024]
```

很好，这按预期工作，我们得到了模型的恒定长度输入。现在我们有了模型的可靠数据源，是时候构建实际的训练循环了。

请注意，我们在创建`ConstantLengthDataset`之前打乱了原始数据集。由于这是一个可迭代数据集，我们不能在开始时就打乱整个数据集。相反，我们设置一个大小为`buffer_size`的缓冲区，并在从数据集获取元素之前打乱该缓冲区中的元素。

datasets.utils.logging.set_verbosity_error()
transformers.utils.logging.set_verbosity_error()
return logger, tb_writer, run_name

每个工作进程都会获得一个唯一的 `accelerator.process_index`，我们将其与文件处理器结合使用，将每个工作进程的日志写入单独的文件。我们还使用了 `accelerator.is_main_process` 属性，该属性仅对主工作进程为真。我们确保不会多次初始化 TensorBoard 和 Weights & Biases 日志记录器，并降低其他工作进程的日志级别。我们返回自动生成的、唯一的 `wandb.run.name`，稍后将用它来在 Hub 上命名我们的实验分支。

我们还将定义一个函数，用于通过 TensorBoard 和 Weights & Biases 记录指标。我们再次使用 `accelerator.is_main_process` 来确保只记录一次指标，而不是为每个工作进程都记录：

```python
def log_metrics(step, metrics):
    logger.info(f"Step {step}: {metrics}")
    if accelerator.is_main_process:
        wandb.log(metrics)
        [tb_writer.add_scalar(k, v, step) for k, v in metrics.items()]
```

接下来，让我们编写一个函数，使用我们全新的 `ConstantLengthDataset` 类为训练集和验证集创建数据加载器：

```python
from torch.utils.data.dataloader import DataLoader

def create_dataloaders(dataset_name):
    train_data = load_dataset(dataset_name+'-train', split="train",
                              streaming=True)
    train_data = train_data.shuffle(buffer_size=args.shuffle_buffer,
                                    seed=args.seed)
    valid_data = load_dataset(dataset_name+'-valid', split="validation",
                              streaming=True)

    train_dataset = ConstantLengthDataset(tokenizer, train_data,
                                          seq_length=args.seq_length)
    valid_dataset = ConstantLengthDataset(tokenizer, valid_data,
                                          seq_length=args.seq_length)

    train_dataloader=DataLoader(train_dataset, batch_size=args.train_batch_size)
    eval_dataloader=DataLoader(valid_dataset, batch_size=args.valid_batch_size)
    return train_dataloader, eval_dataloader
```

最后，我们将数据集包装在 `DataLoader` 中，它也负责处理批处理。🤗 Accelerate 将负责将批次分发给每个工作进程。

我们需要实现的另一个方面是优化。我们将在主循环中设置优化器和学习率调度器，但这里我们定义一个辅助函数来区分应该应用权重衰减的参数。通常，偏置和 LayerNorm 权重不应用权重衰减：

```python
def get_grouped_params(model, no_decay=["bias", "LayerNorm.weight"]):
    params_with_wd, params_without_wd = [], []
    for n, p in model.named_parameters():
        if any(nd in n for nd in no_decay):
            params_without_wd.append(p)
        else:
            params_with_wd.append(p)
    return [{'params': params_with_wd, 'weight_decay': args.weight_decay},
            {'params': params_without_wd, 'weight_decay': 0.0}]
```

最后，我们希望不时地在验证集上评估模型，因此让我们添加一个评估函数，可以调用它来计算评估集上的损失和困惑度：

```python
def evaluate():
    model.eval()
    losses = []
    for step, batch in enumerate(eval_dataloader):
        with torch.no_grad():
            outputs = model(batch, labels=batch)
            loss = outputs.loss.repeat(args.valid_batch_size)
            losses.append(accelerator.gather(loss))
            if args.max_eval_steps > 0 and step >= args.max_eval_steps: break
    loss = torch.mean(torch.cat(losses))
    try:
        perplexity = torch.exp(loss)
    except OverflowError:
        perplexity = torch.tensor(float("inf"))
    return loss.item(), perplexity.item()
```

困惑度衡量模型输出概率分布预测目标词元的效果。因此，较低的困惑度对应更好的性能。请注意，我们可以通过对模型输出得到的交叉熵损失进行指数运算来计算困惑度。特别是在训练开始时，当损失仍然很高时，计算困惑度时可能会出现数值溢出。我们捕获此错误，并在这些情况下将困惑度设置为无穷大。

在我们将其全部整合到训练脚本之前，还有一个额外的函数我们将使用。正如你现在所知，Hugging Face Hub 在底层使用 Git 来存储和版本化模型和数据集。通过 *huggingface_hub* 库中的 `Repository` 类，你可以以编程方式访问仓库，并进行拉取、分支、提交或推送。我们将在脚本中使用它，在训练期间持续将模型检查点推送到 Hub。

现在我们已经准备好了所有这些辅助函数，我们准备好编写训练脚本的核心部分了：

```python
set_seed(args.seed)

# Accelerator
accelerator = Accelerator()
samples_per_step = accelerator.state.num_processes * args.train_batch_size

# Logging
logger, tb_writer, run_name = setup_logging(project_name.split("/")[1])
logger.info(accelerator.state)

# Load model and tokenizer
if accelerator.is_main_process:
    hf_repo = Repository("./", clone_from=project_name, revision=run_name)
model = AutoModelForCausalLM.from_pretrained("./", gradient_checkpointing=True)
tokenizer = AutoTokenizer.from_pretrained("./")

# Load dataset and dataloader
train_dataloader, eval_dataloader = create_dataloaders(dataset_name)

# Prepare the optimizer and learning rate scheduler
optimizer = AdamW(get_grouped_params(model), lr=args.learning_rate)
lr_scheduler = get_scheduler(name=args.lr_scheduler_type, optimizer=optimizer,
                            num_warmup_steps=args.num_warmup_steps,
                            num_training_steps=args.max_train_steps,)
def get_lr():
    return optimizer.param_groups[0]['lr']

# Prepare everything with our `accelerator` (order of args is not important)
model, optimizer, train_dataloader, eval_dataloader = accelerator.prepare(
    model, optimizer, train_dataloader, eval_dataloader)

# Train model
model.train()
completed_steps = 0
for step, batch in enumerate(train_dataloader, start=1):
    loss = model(batch, labels=batch).loss
    log_metrics(step, {'lr': get_lr(), 'samples': step*samples_per_step,
                       'steps': completed_steps, 'loss/train': loss.item()})
    loss = loss / args.gradient_accumulation_steps
    accelerator.backward(loss)
    if step % args.gradient_accumulation_steps == 0:
        optimizer.step()
        lr_scheduler.step()
        optimizer.zero_grad()
        completed_steps += 1
    if step % args.save_checkpoint_steps == 0:
        logger.info('Evaluating and saving model checkpoint')
        eval_loss, perplexity = evaluate()
        log_metrics(step, {'loss/eval': eval_loss, 'perplexity': perplexity})
        accelerator.wait_for_everyone()
        unwrapped_model = accelerator.unwrap_model(model)
        if accelerator.is_main_process:
            unwrapped_model.save_pretrained("./")
            hf_repo.push_to_hub(commit_message=f'step {step}')
        model.train()
    if completed_steps >= args.max_train_steps:
        break

# Evaluate and save the last checkpoint
logger.info('Evaluating and saving model after training')
eval_loss, perplexity = evaluate()
log_metrics(step, {'loss/eval': eval_loss, 'perplexity': perplexity})
accelerator.wait_for_everyone()
unwrapped_model = accelerator.unwrap_model(model)
if accelerator.is_main_process:
    unwrapped_model.save_pretrained("./")
    hf_repo.push_to_hub(commit_message=f'final model')
```

这是一个相当大的代码块，但请记住，这就是在分布式基础设施上训练一个精巧的大型语言模型所需的全部代码。让我们稍微分解一下这个脚本，并突出最重要的部分：

#### 模型保存

我们从模型仓库内部运行脚本，并在开始时检出一个以我们从 Weights & Biases 获得的 `run_name` 命名的新分支。之后，我们在每个检查点提交模型并将其推送到 Hub。通过这种设置，每个实验都在一个新分支上，每次提交代表一个模型检查点。请注意，我们需要调用 `wait_for_everyone()` 和 `unwrap_model()` 来确保在存储模型时模型已正确同步。

#### 优化

对于模型优化，我们使用 AdamW 优化器，并在经过线性预热期后采用余弦学习率调度。对于超参数，我们严格遵循 GPT-3 论文中描述的类似规模模型的参数。⁸

#### 评估

我们每次保存时都会在评估集上评估模型——即每 `save_checkpoint_steps` 次以及训练结束后。除了验证损失，我们还记录验证困惑度。

#### 梯度累积和检查点

所需的批处理大小即使在最新的 GPU 上运行也无法完全放入 GPU 内存。因此，我们实现了梯度累积，它在多次反向传播中收集梯度，并在积累足够梯度后进行一次优化。在第 6 章中，我们看到了如何使用 Trainer 来实现这一点。对于大型模型，即使单个批次也无法完全放入单个 GPU。使用一种称为梯度检查点的方法，我们可以用一些内存占用来换取

> 8 T. Brown et al., "Language Models Are Few-Shot Learners", (2020).

这会导致大约20%的训练速度下降。⁹ 这使我们能够将大型模型也放入单个GPU中。

可能仍有些模糊的一个方面是，在多个GPU上训练模型意味着什么。根据模型大小和数据量，有几种分布式训练模型的方法。🤗 Accelerate 使用的方法称为**数据并行分布式训练（DataDistributedParallelism, DDP）**。这种方法的主要优势在于，它允许你使用更大的批处理大小来更快地训练模型，而这些批处理大小无法放入任何单个GPU中。该过程如**图10-6**所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_359_0.png)

*图10-6. 使用四个GPU进行DDP处理步骤的示意图*

让我们逐步了解这个流程：

1.  每个工作节点由一个GPU组成。在 🤗 Accelerate 中，主进程上运行一个数据加载器，它准备数据批次并将其发送到所有工作节点。
2.  每个GPU接收一批数据，并使用模型的本地副本，通过前向和反向传播计算损失和相应的累积梯度。
3.  每个节点的梯度通过*归约*模式进行平均，然后将平均梯度发送回每个工作节点。
4.  梯度在每个节点上单独使用优化器进行更新。虽然这看起来像是冗余工作，但它避免了在节点之间传输大型模型的副本。我们至少需要更新一次模型，如果不采用这种方法，其他节点将需要等待接收到更新后的版本。
5.  一旦所有模型都更新完毕，我们重新开始，由主工作节点准备新的批次。

这种简单的模式使我们能够通过扩展到可用GPU的数量来极快地训练大型模型，而无需太多额外的逻辑。然而，有时这还不够。例如，如果模型无法放入单个GPU，你可能需要更复杂的并行策略。现在我们已经具备了训练所需的所有组件，是时候启动任务了！正如你将在下一节中看到的，这非常简单。

#### 训练运行

我们将训练脚本保存在一个名为 `codeparrot_training.py` 的文件中，以便在我们的训练服务器上执行它。为了让生活更轻松，我们会将其与包含所有必需Python依赖项的 `requirements.txt` 文件一起添加到Hub上的模型仓库中。请记住，Hub上的模型本质上是Git仓库，因此我们可以克隆仓库，添加任何我们想要的文件，然后将它们推回Hub。在训练服务器上，我们可以通过以下几个简单的命令启动训练：

```
$ git clone https://huggingface.co/transformersbook/codeparrot
$ cd codeparrot
$ pip install -r requirements.txt
$ wandb login
$ accelerate config
$ accelerate launch codeparrot_training.py
```

就这样——我们的模型现在开始训练了！请注意，`wandb login` 会提示你使用 Weights & Biases 进行身份验证以进行日志记录。`accelerate config` 命令将指导你完成基础设施的设置；你可以在表10-2中看到本实验使用的设置。我们所有实验都使用 `a2-megagpu-16g` 实例，这是一个配备16个A100 GPU（每个40GB内存）的工作站。

表10-2. 用于训练CodeParrot模型的配置

| 设置 | 值 |
|---|---|
| 计算环境？ | 多GPU |
| 机器数量？ | 1 |
| DeepSpeed？ | 否 |
| 进程数量？ | 16 |
| 使用FP16？ | 是 |

在该基础设施上使用这些设置运行训练脚本，小型和大型模型分别需要大约24小时和7天。如果你训练自己的自定义模型，请确保你的代码在较小的基础设施上运行顺畅，以确保昂贵的长时间运行也能顺利进行。在完整的训练运行成功完成后，你可以使用以下命令将Hub上的实验分支合并回主分支：

```
$ git checkout main
$ git merge <RUN_NAME>
$ git push
```

当然，*RUN_NAME* 应该是你想要合并的Hub上的实验分支的名称。现在我们有了一个训练好的模型，让我们看看如何研究其性能。

#### 结果与分析

在焦虑地监控了一周的日志后，你可能会看到如图10-7所示的损失和困惑度曲线。训练损失和验证困惑度持续下降，并且在双对数尺度上损失曲线看起来几乎是线性的。我们还看到，就处理的token数量而言，大型模型收敛得更快，尽管整体训练时间更长。

![](img/5a3afccbac19a77dd92544d26c81e0e9_362_0.png)

图10-7. 小型和大型CodeParrot模型的训练损失和验证困惑度随处理token数量的变化

那么，我们可以用这个刚从GPU烤箱中出炉的新鲜语言模型做什么呢？嗯，我们可以用它来为我们编写一些代码。我们可以进行两种类型的分析：定性和定量。在前者中，我们查看具体的例子，并试图更好地理解模型在哪些情况下成功，在哪些情况下失败。在后者中，我们在大量测试用例上统计评估模型的性能。在本节中，我们将探讨如何使用我们的模型。首先，我们将看几个例子，然后我们将简要讨论如何系统且更稳健地评估模型。首先，让我们将小型模型包装在一个管道中，并用它来续写一些代码输入：

```python
from transformers import pipeline, set_seed

model_ckpt = 'transformersbook/codeparrot-small'
generation = pipeline('text-generation', model=model_ckpt, device=0)
```

现在我们可以使用生成管道从给定的提示生成候选补全。默认情况下，管道会生成代码直到预定义的最大长度，输出可能包含多个函数或类。因此，为了保持输出简洁，我们将实现一个 `first_block()` 函数，该函数使用正则表达式提取第一个出现的函数或类。下面的 `complete_code()` 函数应用此逻辑来打印CodeParrot生成的补全：

```python
import re
from transformers import set_seed

def first_block(string):
    return re.split('\nclass|\ndef|\n#|\n@|\nprint|\nif', string)[0].rstrip()

def complete_code(pipe, prompt, max_length=64, num_completions=4, seed=1):
    set_seed(seed)
    gen_kwargs = {"temperature":0.4, "top_p":0.95, "top_k":0, "num_beams":1,
                  "do_sample":True,}
    code_gens = generation(prompt, num_return_sequences=num_completions,
                           max_length=max_length, **gen_kwargs)
    code_strings = []
    for code_gen in code_gens:
        generated_code = first_block(code_gen['generated_text'][len(prompt):])
        code_strings.append(generated_code)
    print(('\n'+'='*80 + '\n').join(code_strings))
```

让我们从一个简单的例子开始，让模型为我们编写一个计算矩形面积的函数：

```python
prompt = '''def area_of_rectangle(a: float, b: float):
    """Return the area of the rectangle."""'''
complete_code(generation, prompt)
```

```
return math.sqrt(a * b)
========================================================================

return a * b / 2.0
========================================================================

return a * b
========================================================================

return a * b / a
```

看起来相当不错！虽然并非所有生成都是正确的，但正确的解决方案就在其中。那么，模型能否解决更复杂的任务，比如从HTML字符串中提取URL呢？让我们看看：

```python
prompt = '''def get_urls_from_html(html):
    """Get all embedded URLs in a HTML string."""'''
complete_code(generation, prompt)
```

```
if not html:
    return []
return [url for url in re.findall(r'<a href="(/[^"]+?)">', html)]
========================================================================
return [url for url in re.findall(r'<a href="(.*?)"', html)
        if url]
========================================================================
return [url for url in re.findall(r'<a href="(/.*)",', html)]
========================================================================
return re.findall(r'<a href="(.*?)" class="url"[^>]*>', html)
```

虽然第二次尝试没有完全正确，但其他三个生成是正确的。我们可以在Hugging Face主页上测试该函数：

```python
import requests

def get_urls_from_html(html):
    return [url for url in re.findall(r'<a href="(.*?)"', html) if url]

print(" | ".join(get_urls_from_html(requests.get('https://hf.co/').text)))
```

```
https://github.com/huggingface/transformers | /allenai | /facebook | /asteroid-team | /google | /amazon | /speechbrain | /microsoft | /grammarly | /models | /inference-api | /distilbert-base-uncased | /dbmdz/bert-large-cased-finetuned-conll03-english | https://huggingface.co/transformers | https://arxiv.org/abs/1811.06031 | https://arxiv.org/abs/1803.10631 | https://transformer.huggingface.co/ | /coref | https://medium.com/huggingface/distilbert-8cf3380435b5
```

我们可以看到，所有以https开头的URL都是外部页面，而其他URL是主网站的子页面。这正是我们想要的。最后，让我们加载大型模型，看看是否可以用它将一个函数从纯Python翻译成NumPy：

```python
model_ckpt = 'transformersbook/codeparrot'
generation = pipeline('text-generation', model=model_ckpt, device=0)

prompt = '''# a function in native python:
def mean(a):
    return sum(a)/len(a)

# the same function using numpy:
import numpy as np
def mean(a):'''
complete_code(generation, prompt, max_length=64)
```

## 结论

让我们稍作回顾，思考一下本章所取得的成果。我们着手为Python创建一个代码自动补全功能。首先，我们构建了一个适合用于预训练大型语言模型的自定义大规模数据集。接着，我们创建了一个自定义分词器，能够利用该数据集高效地编码Python代码。最后，在🤗 Accelerate的帮助下，我们将所有部分整合在一起，并编写了一个训练脚本，在多GPU基础设施上，用不到两百行代码从头开始训练了GPT-2模型的小型和大型版本。通过分析模型输出，我们看到它能够生成合理的代码续写，并讨论了如何系统地评估该模型。

你现在不仅知道如何微调Hub上的众多预训练模型，还知道当拥有足够的数据和计算资源时，如何从头开始预训练一个自定义模型。你现在已准备好使用transformers来应对几乎任何NLP用例。那么问题是：下一步该往哪里走？在下一章，也是最后一章，我们将探讨该领域当前的发展方向，以及transformer模型在NLP之外能够应对的哪些令人兴奋的新应用和新领域。

> ¹⁰ M. Chen et al., "Evaluating Large Language Models Trained on Code", (2021).

# 第11章
## 未来方向

在本书中，我们探索了transformers在广泛NLP任务中的强大能力。在最后一章，我们将转换视角，审视这些模型当前面临的一些挑战以及试图克服这些挑战的研究趋势。第一部分，我们将探讨扩展transformers的主题，包括模型规模和语料库规模。然后，我们将注意力转向为提高自注意力机制效率而提出的各种技术。最后，我们将探索*多模态transformers*这一新兴且令人兴奋的领域，它可以对跨多个领域（如文本、图像和音频）的输入进行建模。

### 扩展Transformers

2019年，研究员Richard Sutton写了一篇题为“苦涩的教训”的挑衅性文章，他在文中论证道：

> 从70年人工智能研究中可以读到的最大教训是，利用计算的通用方法最终是最有效的，而且优势巨大……为了寻求短期内能产生差异的改进，研究人员试图利用他们对领域的知识，但从长远来看，唯一重要的是对计算的利用。这两者不必相互对立，但在实践中它们往往如此……而基于人类知识的方法倾向于以使方法更不适合利用通用计算方法的方式来使方法复杂化。

这篇文章提供了几个历史例子，比如下棋或围棋，在这些例子中，在AI系统中编码人类知识的方法最终被增加的计算能力所超越。Sutton称这是AI研究领域的“苦涩的教训”：

我们必须吸取苦涩的教训，即从长远来看，将我们自认为的思考方式内置其中是行不通的……从苦涩的教训中应该学到的一点是通用方法的巨大威力，即那些即使可用计算变得非常巨大，也能随着计算增加而持续扩展的方法。似乎能以这种方式任意扩展的两种方法是*搜索*和*学习*。

现在有迹象表明，类似的教训正在transformers领域上演；尽管许多早期的BERT和GPT衍生模型专注于调整架构或预训练目标，但2021年中期表现最好的模型，如GPT-3，本质上是原始模型的扩展版本，没有太多架构修改。在图11-1中，你可以看到自2017年原始Transformer架构发布以来最大模型发展的时间线，这表明模型规模在短短几年内增长了四个数量级以上！

![](img/5a3afccbac19a77dd92544d26c81e0e9_369_0.png)

*图11-1. 主要Transformer架构的参数数量随时间变化*

这种急剧增长的动力来自于经验证据，表明大型语言模型在下游任务上表现更好，并且在100亿到1000亿参数范围内出现了零样本和少样本学习等有趣的能力。然而，参数数量并不是影响模型性能的唯一因素；计算量和训练数据量也必须同步扩展以训练这些庞然大物。考虑到像GPT-3这样的大型语言模型估计需要花费460万美元来训练，显然希望能够提前估算模型的性能。有些令人惊讶的是，语言模型的性能似乎遵循一种*幂律关系*，这种关系与模型大小和其他因素相关，并被编码在一组缩放定律中。¹ 让我们来看看这个令人兴奋的研究领域。

#### 缩放定律

缩放定律允许人们通过研究语言模型在不同计算预算$C$、数据集大小$D$和模型大小$N$下的行为，来经验性地量化“越大越好”的范式。² 基本思想是绘制交叉熵损失$L$对这三个因素的依赖关系，并确定是否存在某种关系。对于像GPT系列中的自回归模型，得到的损失曲线如图11-2所示，其中每条蓝色曲线代表单个模型的训练过程。

![](img/5a3afccbac19a77dd92544d26c81e0e9_370_0.png)

从这些损失曲线中，我们可以得出几个结论：

*性能与规模的关系*

尽管许多NLP研究人员专注于架构调整或超参数优化（如调整层数或注意力头数）以在固定数据集上提高性能，但缩放定律的含义是，通向更好模型的更有效途径是专注于同步增加$N$、$C$和$D$。

*平滑的幂律关系*

测试损失$L$与$N$、$C$和$D$中的每一个在多个数量级上都存在幂律关系（幂律关系在双对数尺度上是线性的）。对于$X = N, C, D$，我们可以将这些幂律关系表示为$L(X) \sim 1/X^\alpha$，其中$\alpha$是一个缩放指数，由对所示损失曲线的拟合确定。

1 J. Kaplan et al., "Scaling Laws for Neural Language Models", (2020).

2 数据集大小以令牌数量衡量，而模型大小不包括嵌入层的参数。

#### 扩展的挑战

虽然扩展在理论上听起来很简单（“只需增加更多层！”），但在实践中存在许多困难。以下是扩展语言模型时可能遇到的一些最大挑战：

- **基础设施**
  配置和管理可能跨越数百或数千个节点（每个节点配备相应数量GPU）的基础设施，这绝非易事。所需数量的节点是否可用？节点间的通信是否成为瓶颈？解决这些问题所需的技术组合与大多数数据科学团队所掌握的技能大相径庭，通常需要熟悉运行大规模分布式实验的专业工程师。

- **成本**
  大多数机器学习从业者都经历过半夜惊醒、冷汗涔涔，想起忘记关闭云端那台昂贵GPU的时刻。运行大规模实验时，这种焦虑感会加剧，而且大多数公司无法负担在最大规模上训练模型所需的团队和资源。训练一个GPT-3规模的模型可能耗资数百万美元，这并非许多公司手头闲置的零钱。⁴

- **数据集整理**
  模型的质量取决于其训练数据。训练大型模型需要大规模、高质量的数据集。当使用太字节级的文本数据时，确保数据集包含高质量文本变得更加困难，甚至预处理也充满挑战。此外，需要确保有方法控制这些语言模型在大规模网络文本语料库训练时可能习得的性别歧视和种族主义等偏见。另一类考量涉及训练数据的许可问题以及可能嵌入大型文本数据集中的个人信息。

- **模型评估**
  模型训练完成后，挑战并未结束。在下游任务上评估模型同样需要时间和资源。此外，即使确信创建了干净的数据集，也需要探测模型是否存在偏见和有毒内容生成。这些步骤耗时且需要彻底执行，以最小化后续产生不良影响的风险。

⁴ 然而，最近提出了一种分布式深度学习框架，使较小的团队能够汇集计算资源，以协作方式预训练模型。参见 M. Diskin 等人，《开放协作中的分布式深度学习》(2021)。

#### 部署

最后，提供大型语言模型服务也构成了重大挑战。在第8章中，我们探讨了几种方法，如蒸馏、剪枝和量化，以帮助解决这些问题。然而，如果起始模型大小达到数百GB，这些方法可能不够。托管服务（如OpenAI API或Hugging Face的加速推理API）旨在帮助那些无法或不愿处理这些部署挑战的公司。

这绝非详尽无遗的列表，但它应能让您了解将语言模型扩展到更大规模时所涉及的考量和挑战。虽然这些努力大多集中在少数拥有资源和专业知识来突破边界的机构，但目前有两个社区主导的项目，旨在开放环境中创建和探测大型语言模型：

#### BigScience

这是一个从2021年持续到2022年的为期一年的研究研讨会，专注于大型语言模型。研讨会旨在促进围绕这些模型的研究问题（能力、局限性、潜在改进、偏见、伦理、环境影响、在通用AI/认知研究领域中的角色）以及创建和共享此类模型和数据集用于研究目的和研究社区所面临挑战的讨论与反思。协作任务包括创建、共享和评估一个大型多语言数据集和一个大型语言模型。为这些协作任务分配了异常庞大的计算预算（在数千个GPU上运行数百万GPU小时）。如果成功，该研讨会未来将再次举行，重点是纳入更新或不同的协作任务集。如果您想加入这项工作，可以在项目网站上找到更多信息。

#### EleutherAI

这是一个由志愿者研究人员、工程师和开发者组成的去中心化集体，专注于AI对齐、扩展和开源AI研究。其目标之一是训练并开源一个GPT-3规模的模型，该团队已经发布了一些令人印象深刻的模型，如GPT-Neo和GPT-J（一个60亿参数模型，目前在零样本性能方面是表现最佳的公开可用Transformer）。您可以在EleutherAI的网站上找到更多信息。

既然我们已经探讨了如何在计算、模型大小和数据集大小上扩展Transformer，让我们审视另一个活跃的研究领域：提高自注意力机制的效率。

#### 请注意！

我们在本书中已经看到，自注意力机制在Transformer架构中扮演着核心角色；毕竟，最初的Transformer论文题为“注意力就是你所需要的一切”！然而，自注意力存在一个关键挑战：由于权重是通过序列中所有token的成对比较生成的，当处理长文档或将Transformer应用于语音处理或计算机视觉等领域时，这一层会成为计算瓶颈。就时间和内存复杂度而言，Transformer架构的自注意力层朴素地按$\mathcal{O}(n^2)$缩放，其中$n$是序列长度。⁵

因此，最近许多关于Transformer的研究都集中在提高自注意力效率上。研究方向大致如图11-4所示。

⁵ 尽管标准自注意力实现具有$O(n^2)$的时间和内存复杂度，但谷歌研究人员最近的一篇论文表明，通过简单的操作重排序，可以将内存复杂度降低到$O(\log n)$。

⁶ Yi Tay 等人，《高效Transformer：综述》(2020)。

一种常见模式是通过引入稀疏性到注意力机制或对注意力矩阵应用核函数来提高注意力效率。让我们快速了解一些提高自注意力效率的最流行方法，从稀疏性开始。

### 稀疏注意力

减少自注意力层中执行计算数量的一种方法是根据某种预定义模式限制生成的查询-键对的数量。文献中已经探索了许多稀疏模式，但大多数可以分解为图11-5所示的少数几种“原子”模式。

我们可以将这些模式描述如下：⁷

- **全局注意力**
  定义序列中几个特殊token，允许它们关注所有其他token

- **带状注意力**
  在对角带区域上计算注意力

- **扩张注意力**
  使用带间隔的扩张窗口跳过一些查询-键对

- **随机注意力**
  为每个查询随机采样几个键来计算注意力分数

⁷ T. Lin 等人，《Transformer综述》(2021)。

#### 块局部注意力

将序列划分为块，并将注意力限制在这些块内。

在实践中，大多数使用稀疏注意力的Transformer模型会混合使用图11-5所示的原子稀疏模式来生成最终的注意力矩阵。如图11-6所示，像Longformer这样的模型混合使用了全局注意力和带状注意力，而BigBird则在此基础上增加了随机注意力。在注意力矩阵中引入稀疏性使得这些模型能够处理更长的序列；以Longformer和BigBird为例，其最大序列长度为4,096个token，是BERT的8倍！

![](img/5a3afccbac19a77dd92544d26c81e0e9_376_0.png)

也可以通过数据驱动的方式学习稀疏模式。这类方法背后的基本思想是将token聚类成块。例如，Reformer使用哈希函数将相似的token聚类在一起。

既然我们已经了解了稀疏性如何降低自注意力的复杂性，让我们来看看另一种基于直接改变操作的流行方法。

#### 线性化注意力

使自注意力更高效的另一种方法是改变计算注意力分数所涉及的操作顺序。回想一下，为了计算查询和键的自注意力分数，我们需要一个相似度函数，对于Transformer来说，这只是一个简单的点积。然而，对于一般的相似度函数 sim(q_i, k_j)，我们可以将注意力输出表示为以下等式：

$$y_i = \sum_j \frac{\text{sim}(Q_i, K_j)}{\sum_k \text{sim}(Q_i, K_k)} V_j$$

线性化注意力机制背后的技巧是将相似度函数表示为一个*核函数*，将操作分解为两部分：

$$\text{sim}(Q_i, K_j) = \varphi(Q_i)^T \varphi(K_j)$$

其中 $\varphi$ 通常是一个高维特征映射。由于 $\varphi(Q_i)$ 独立于 $j$ 和 $k$，我们可以将其移到求和符号内，从而将注意力输出写为：

$$y_i = \frac{\varphi(Q_i)^T \sum_j \varphi(K_j) V_j^T}{\varphi(Q_i)^T \sum_k \varphi(K_k)}$$

通过首先计算 $\sum_j \varphi(K_j) V_j^T$ 和 $\sum_k \varphi(K_k)$，我们可以有效地线性化自注意力的空间和时间复杂度！两种方法的比较如图11-7所示。实现线性化自注意力的流行模型包括Linear Transformer和Performer。⁸

![](img/5a3afccbac19a77dd92544d26c81e0e9_377_0.png)

在本节中，我们已经了解了Transformer架构，特别是注意力机制，如何被扩展以在广泛的任务上实现更好的性能。在下一节中，我们将探讨Transformer如何从自然语言处理扩展到其他领域，如音频和计算机视觉。

### 超越文本

使用文本训练语言模型，结合迁移学习，一直是Transformer语言模型成功的驱动力。一方面，文本资源丰富，能够实现大型模型的自监督训练。另一方面，分类和问答等文本任务很常见，为这些任务开发有效的策略使我们能够解决广泛的现实世界问题。

然而，这种方法存在局限性，包括：

- *人类报告偏差*：文本中事件的频率可能不代表其真实频率。⁹ 仅在互联网文本上训练的模型可能对世界有非常扭曲的认识。
- *常识*：常识是人类推理的基本品质，但很少被记录下来。因此，在文本上训练的语言模型可能知道许多关于世界的事实，但缺乏基本的常识推理能力。
- *事实*：概率语言模型无法以可靠的方式存储事实，并且可能生成事实错误的文本。同样，这类模型可以检测命名实体，但没有直接的方法访问关于它们的信息。
- *模态*：语言模型无法连接到其他可能解决上述问题的模态，例如音频或视觉信号或表格数据。

因此，如果我们能够解决模态限制，我们可能也能解决其他一些问题。最近，在将Transformer推向新模态，甚至构建多模态模型方面取得了很大进展。在本节中，我们将重点介绍其中的一些进展。

#### 视觉

自卷积神经网络（CNN）开启深度学习革命以来，视觉一直是其优势领域。最近，Transformer开始应用于该领域，并实现了与CNN相当或更好的效率。让我们看几个例子。

##### iGPT

受GPT系列模型在文本上成功的启发，iGPT（图像GPT的简称）将相同的方法应用于图像。¹⁰ 通过将图像视为像素序列，iGPT使用GPT架构和自回归预训练目标来预测下一个像素值。在大型图像数据集上进行预训练使iGPT能够“自动补全”部分图像，如图11-8所示。当在模型上添加分类头时，它在分类任务上也取得了优异的结果。

![](img/5a3afccbac19a77dd92544d26c81e0e9_379_0.png)

##### ViT

我们看到iGPT紧密遵循GPT风格的架构和预训练流程。视觉Transformer（ViT）<sup>11</sup>是Transformer在视觉领域的BERT风格应用，如图11-9所示。首先，图像被分割成更小的块，每个块通过线性投影进行嵌入。结果与BERT中的token嵌入非常相似，后续过程几乎相同。块嵌入与位置嵌入结合，然后通过一个普通的Transformer编码器。在预训练期间，一些块被遮盖或扭曲，目标是预测被遮盖块的平均颜色。

![](img/5a3afccbac19a77dd92544d26c81e0e9_380_0.png)

图11-9. ViT架构（由Alexey Dosovitskiy等人提供）

尽管这种方法在标准ImageNet数据集上预训练时没有产生更好的结果，但在更大的数据集上，它的扩展性明显优于CNN。

ViT已集成在🤗 Transformers中，使用它与我们在本书中使用的NLP流程非常相似。让我们从加载一张相当著名的狗的图像开始：

```python
from PIL import Image
import matplotlib.pyplot as plt

image = Image.open("images/doge.jpg")
plt.imshow(image)
plt.axis("off")
plt.show()
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_381_0.png)

要加载ViT模型，我们只需指定图像分类流程，然后输入图像以提取预测的类别：

```python
import pandas as pd
from transformers import pipeline

image_classifier = pipeline("image-classification")
preds = image_classifier(image)
preds_df = pd.DataFrame(preds)
preds_df
```

| | score | label |
|---|---|---|
| 0 | 0.643599 | Eskimo dog, husky |
| 1 | 0.207407 | Siberian husky |
| 2 | 0.060160 | dingo, warrigal, warragal, Canis dingo |
| 3 | 0.035359 | Norwegian elkhound, elkhound |
| 4 | 0.012927 | malamute, malemute, Alaskan malamute |

很好，预测的类别似乎与图像匹配！

图像模型的一个自然扩展是视频模型。除了空间维度，视频还具有时间维度。这使得任务更具挑战性，因为数据量变得大得多，并且需要处理额外的维度。像TimeSformer这样的模型引入了时空注意力机制来同时考虑两者。¹² 未来，这类模型可以帮助构建用于广泛任务的工具，例如视频序列的分类或标注。

---
⁸ A. Katharopoulos et al., "Transformers Are RNNs: Fast Autoregressive Transformers with Linear Attention", (2020); K. Choromanski et al., "Rethinking Attention with Performers", (2020).
⁹ J. Gordon and B. Van Durme, “Reporting Bias and Knowledge Extraction”, (2013).
¹⁰ M. Chen et al., “Generative Pretraining from Pixels,” *Proceedings of the 37th International Conference on Machine Learning* 119 (2020):1691–1703, https://proceedings.mlr.press/v119/chen20s.html.
¹¹ A. Dosovitskiy et al., “An Image Is Worth 16x16 Words: Transformers for Image Recognition at Scale”, (2020).
¹² G. Bertasius, H. Wang, and L. Torresani, "Is Space-Time Attention All You Need for Video Understanding?", (2021).

#### 表格

许多数据，例如公司内部的客户数据，存储在结构化数据库中，而非原始文本。我们在第7章中看到，通过问答模型，我们可以用自然语言文本对文本进行查询。如果能对表格进行同样的操作，岂不是很好？如图11-10所示。

| 排名 | 姓名 | 冠军次数 | 累计天数 |
| :--- | :--- | :--- | :--- |
| 1 | 卢·塞兹 | 3 | 3,749 |
| 2 | 里克·弗莱尔 | 8 | 3,103 |
| 3 | 哈利·雷斯 | 7 | 1,799 |
| 4 | 多里·芬克二世 | 1 | 1,563 |
| 5 | 丹·塞文 | 2 | 1,559 |
| 6 | 吉恩·基尼斯基 | 1 | 1,131 |

| # | 问题 | 答案 | 示例类型 |
| :--- | :--- | :--- | :--- |
| 1 | 哪位摔跤手冠军次数最多？ | 里克·弗莱尔 | 单元格选择 |
| 2 | 前两名摔跤手的平均冠军时长？ | AVG(3749,3103)=3426 | 标量答案 |
| 3 | 有多少位世界冠军只获得过一次冠军？ | COUNT(Dory Funk Jr., Gene Kiniski)=2 | 模糊答案 |
| 4 | 哈利·雷斯的冠军次数是多少？ | 7 | 模糊答案 |
| 5 | 以下哪些摔跤手排名在后三位？ | {多里·芬克二世, 丹·塞文, 吉恩·基尼斯基} | 单元格选择 |
| | 其中，谁获得过不止一次冠军？ | 丹·塞文 | 单元格选择 |

图11-10. 表格问答（由Jonathan Herzig提供）

TAPAS（表格解析器的缩写）¹³ 来救场了！该模型将Transformer架构应用于表格，通过将表格信息与查询相结合，如图11-11所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_382_0.png)

图11-11. TAPAS架构（由Jonathan Herzig提供）

让我们看一个TAPAS实际工作的例子。我们创建了一个虚构的本书目录版本。它包含章节号、章节名称以及章节的起始和结束页码：

```python
book_data = [
    {"chapter": 0, "name": "Introduction", "start_page": 1, "end_page": 11},
    {"chapter": 1, "name": "Text classification", "start_page": 12,
     "end_page": 48},
    {"chapter": 2, "name": "Named Entity Recognition", "start_page": 49,
     "end_page": 73},
    {"chapter": 3, "name": "Question Answering", "start_page": 74,
     "end_page": 120},
    {"chapter": 4, "name": "Summarization", "start_page": 121,
     "end_page": 140},
    {"chapter": 5, "name": "Conclusion", "start_page": 141,
     "end_page": 144}
]
```

> 13 J. Herzig et al., “TAPAS: Weakly Supervised Table Parsing via Pre-Training”, (2020).

我们也可以利用现有字段轻松添加每章的页数。为了与TAPAS模型良好配合，我们需要确保所有列都是字符串类型：

```python
table = pd.DataFrame(book_data)
table['number_of_pages'] = table['end_page']-table['start_page']
table = table.astype(str)
table
```

| | chapter | name | start_page | end_page | number_of_pages |
|---|---|---|---|---|---|
| 0 | 0 | Introduction | 1 | 11 | 10 |
| 1 | 1 | Text classification | 12 | 48 | 36 |
| 2 | 2 | Named Entity Recognition | 49 | 73 | 24 |
| 3 | 3 | Question Answering | 74 | 120 | 46 |
| 4 | 4 | Summarization | 121 | 140 | 19 |
| 5 | 5 | Conclusion | 141 | 144 | 3 |

现在你应该知道流程了。我们首先加载表格问答管道：

```python
table_qa = pipeline("table-question-answering")
```

然后传入一些查询来提取答案：

```python
table_qa = pipeline("table-question-answering")
queries = ["What's the topic in chapter 4?",
           "What is the total number of pages?",
           "On which page does the chapter about question-answering start?",
           "How many chapters have more than 20 pages?"]
preds = table_qa(table, queries)
```

这些预测结果将表格操作类型存储在聚合器字段中，连同答案一起。让我们看看TAPAS在我们的问题上表现如何：

```python
for query, pred in zip(queries, preds):
    print(query)
    if pred["aggregator"] == "NONE":
        print("Predicted answer: " + pred["answer"])
    else:
        print("Predicted answer: " + pred["answer"])
    print('='*50)
```

```
What's the topic in chapter 4?
Predicted answer: Summarization
========================================
What is the total number of pages?
Predicted answer: SUM > 10, 36, 24, 46, 19, 3
========================================
On which page does the chapter about question-answering start?
Predicted answer: AVERAGE > 74
========================================
How many chapters have more than 20 pages?
Predicted answer: COUNT > 1, 2, 3
========================================
```

对于第一个问题，模型预测了一个单元格，没有聚合。查看表格，我们发现答案实际上是正确的。在下一个例子中，模型预测了所有包含页数的单元格，并结合了求和聚合器，这再次是计算总页数的正确方式。第三个问题的答案也是正确的；虽然在这种情况下平均聚合并非必要，但并无影响。最后，我们有一个稍微复杂一点的问题。要确定有多少章节超过20页，我们首先需要找出哪些章节满足该条件，然后进行计数。看来TAPAS再次答对了，正确地确定了第1、2、3章超过20页，并为这些单元格添加了计数聚合器。

我们提出的问题类型也可以用一些简单的Pandas命令来解决；然而，能够用自然语言而不是Python代码提问，使得更广泛的受众能够查询数据以回答特定问题。想象一下，这些工具掌握在业务分析师或经理手中，他们能够验证自己关于数据的假设！

#### 多模态Transformer

到目前为止，我们已经探讨了将Transformer扩展到单一新模态。TAPAS可以说是多模态的，因为它结合了文本和表格，但表格也被视为文本。在本节中，我们研究同时结合两种模态的Transformer：音频加文本，以及视觉加文本。

#### 语音转文本

虽然能够使用文本与计算机交互是一个巨大的进步，但使用口语对我们来说是一种更自然的交流方式。你可以在行业中看到这种趋势，Siri和Alexa等应用程序正在兴起并变得越来越有用。此外，对于很大一部分人群来说，读写比说话更具挑战性。因此，能够处理和理解音频不仅方便，还能帮助许多人获取更多信息。该领域的一个常见任务是*自动语音识别*（ASR），它将口语转换为文本，并使Siri等语音技术能够回答诸如“今天天气怎么样？”之类的问题。

wav2vec 2.0系列模型是ASR领域最新的发展之一：它们将Transformer层与CNN相结合，如图11-12所示。¹⁴ 通过在预训练期间利用无标签数据，这些模型仅使用几分钟的有标签数据就能取得有竞争力的结果。

![](img/5a3afccbac19a77dd92544d26c81e0e9_385_0.png)

图11-12. wav2vec 2.0架构（由Alexei Baevski提供）

wav2vec 2.0模型已集成到🤗 Transformers中，你不会惊讶地发现，加载和使用它们遵循我们在本书中见过的熟悉步骤。让我们加载一个在960小时语音音频上训练的预训练模型：

```python
asr = pipeline("automatic-speech-recognition")
```

要将此模型应用于一些音频文件，我们将使用SUPERB数据集的ASR子集，该模型正是在此数据集上预训练的。由于数据集相当大，为了演示目的，我们只加载一个样本：

```python
from datasets import load_dataset

ds = load_dataset("superb", "asr", split="validation[:1]")
print(ds[0])
```

```
{'chapter_id': 128104, 'speaker_id': 1272, 'file': '~/.cache/huggingface/datasets/downloads/extracted/e4e70a454363bec1c1a8ce336139866a39442114d86a433
```

¹⁴ A. Baevski et al., “wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations”, (2020).

这里我们可以看到，文件列中的音频以FLAC编码格式存储，而预期的转录文本则由文本列给出。要将音频转换为浮点数数组，我们可以使用SoundFile库通过map()读取数据集中的每个文件：

```python
import soundfile as sf

def map_to_array(batch):
    speech, _ = sf.read(batch["file"])
    batch["speech"] = speech
    return batch

ds = ds.map(map_to_array)
```

如果你使用的是Jupyter notebook，可以通过以下IPython小部件轻松播放音频文件：

```python
from IPython.display import Audio

display(Audio(ds[0]['speech'], rate=16000))
```

最后，我们可以将输入传递给管道并检查预测结果：

```python
pred = asr(ds[0]["speech"])
print(pred)

{'text': 'MISTER QUILTER IS THE APOSTLE OF THE MIDDLE CLASSES AND WE ARE GLAD TO WELCOME HIS GOSPEL'}
```

这个转录看起来是正确的。我们可以看到缺少一些标点符号，但这仅从音频中很难获取，可以在后处理步骤中添加。只需几行代码，我们就能构建一个最先进的语音转文本应用！

为新语言构建模型仍然需要最少数量的标注数据，这对于低资源语言来说可能难以获取。在wav2vec 2.0发布后不久，一篇描述名为wav2vec-U方法的论文发表了。¹⁵ 在这项工作中，通过巧妙的聚类和GAN训练相结合，仅使用独立的无标签语音和无标签文本数据来构建语音转文本模型。该过程在图11-13中有详细可视化。完全不需要对齐的语音和文本数据，这使得为更广泛的语言训练高性能语音转文本模型成为可能。

> ¹⁵ A. Baevski et al., “Unsupervised Speech Recognition”, (2021).

![图11-13. wav2vec-U的训练方案（由Alexsei Baevski提供）](img/5a3afccbac19a77dd92544d26c81e0e9_387_0.png)

很好，那么Transformer现在可以“阅读”文本和“听”音频——它们也能“看见”吗？答案是肯定的，这是当前该领域的热门研究前沿之一。

#### 视觉与文本

视觉和文本是另一种自然的模态组合，因为我们经常使用语言来交流和推理图像和视频的内容。除了视觉Transformer之外，在结合视觉和文本信息的方向上也取得了一些进展。在本节中，我们将探讨四个结合视觉和文本的模型示例：VisualQA、LayoutLM、DALL·E和CLIP。

##### VQA

在第7章中，我们探讨了如何使用Transformer模型从基于文本的问题中提取答案。这可以临时从文本中提取信息，也可以离线进行，其中问答模型用于从一组文档中提取结构化信息。已经有多项努力将这种方法扩展到视觉领域，例如VQA数据集¹⁶，如图11-14所示。

¹⁶ Y. Goyal et al., “Making the V in VQA Matter: Elevating the Role of Image Understanding in Visual Question Answering”, (2016).

![图11-14. VQA数据集中的视觉问答任务示例（由Yash Goyal提供）](img/5a3afccbac19a77dd92544d26c81e0e9_388_0.png)

像LXMERT和VisualBERT这样的模型使用ResNets等视觉模型从图像中提取特征，然后使用Transformer编码器将它们与自然问题结合并预测答案。¹⁷

##### LayoutLM

分析扫描的商业文档（如收据、发票或报告）是另一个领域，其中提取视觉和布局信息可以成为识别感兴趣文本字段的有用方法。目前，LayoutLM系列模型是该领域的最先进方法。它们使用增强的Transformer架构，接收三种模态作为输入：文本、图像和布局。因此，如图11-15所示，有与每种模态相关的嵌入层、空间感知的自注意力机制，以及图像和文本/图像预训练目标的混合，以对齐不同的模态。通过在数百万扫描文档上进行预训练，LayoutLM模型能够以类似于BERT在NLP中的方式迁移到各种下游任务。

¹⁷ H. Tan and M. Bansal, “LXMERT: Learning Cross-Modality Encoder Representations from Transformers”, (2019); L.H. Li et al., “VisualBERT: A Simple and Performant Baseline for Vision and Language”, (2019).

![图11-15. LayoutLM架构](img/5a3afccbac19a77dd92544d26c81e0e9_389_0.png)

##### DALL·E

一个结合视觉和文本用于*生成*任务的模型是DALL·E。¹⁸ 它使用GPT架构和自回归建模从文本生成图像。受iGPT启发，它将单词和像素视为一个token序列，因此能够从文本提示继续生成图像，如图11-16所示。

¹⁸ A. Ramesh et al., “Zero-Shot Text-to-Image Generation”, (2021).

![图11-16. DALL·E的生成示例（由Aditya Ramesh提供）](img/5a3afccbac19a77dd92544d26c81e0e9_390_0.png)

##### CLIP

最后，让我们看看CLIP，¹⁹ 它也结合了文本和视觉，但设计用于监督任务。其创建者构建了一个包含4亿图像/标题对的数据集，并使用对比学习来预训练模型。CLIP架构由一个文本编码器和一个图像编码器（都是Transformer）组成，它们创建标题和图像的嵌入。采样一批带有标题的图像，对比目标是最大化对应对的嵌入相似性（通过点积衡量），同时最小化其余对的相似性，如图11-17所示。

为了将预训练模型用于分类，可能的类别使用文本编码器进行嵌入，类似于我们使用零样本管道的方式。然后，将所有类别的嵌入与我们想要分类的图像嵌入进行比较，并选择相似性最高的类别。

![图11-17. CLIP架构](img/5a3afccbac19a77dd92544d26c81e0e9_391_0.png)

CLIP的零样本图像分类性能非常出色，与完全监督训练的视觉模型具有竞争力，同时在新类别方面更加灵活。CLIP也完全集成在🤗 Transformers中，因此我们可以尝试一下。对于图像到文本任务，我们实例化一个*处理器*，它由一个*特征提取器*和一个*分词器*组成。特征提取器的作用是将图像转换为适合模型的形式，而分词器负责将模型的预测解码为文本：

```python
from transformers import CLIPProcessor, CLIPModel

clip_ckpt = "openai/clip-vit-base-patch32"
model = CLIPModel.from_pretrained(clip_ckpt)
processor = CLIPProcessor.from_pretrained(clip_ckpt)
```

然后我们需要一张合适的图片来尝试。还有什么比擎天柱的照片更合适的呢？

```python
image = Image.open("images/optimusprime.jpg")
plt.imshow(image)
plt.axis("off")
plt.show()
```

![擎天柱](img/5a3afccbac19a77dd92544d26c81e0e9_392_0.png)

接下来，我们设置要与图像进行比较的文本，并将其传递给模型：

```python
import torch

texts = ["a photo of a transformer", "a photo of a robot", "a photo of agi"]
inputs = processor(text=texts, images=image, return_tensors="pt", padding=True)
with torch.no_grad():
    outputs = model(**inputs)
logits_per_image = outputs.logits_per_image
probs = logits_per_image.softmax(dim=1)
probs

tensor([[0.9557, 0.0413, 0.0031]])
```

嗯，它几乎得到了正确答案（当然是AGI的照片）。玩笑归玩笑，CLIP通过允许我们通过文本定义类别，而不是将类别硬编码在模型架构中，使图像分类变得非常灵活。这结束了我们对多模态Transformer模型的探索，但我们希望这已经激发了你的兴趣。

### 接下来该往何处去？

好了，这段旅程到此结束；感谢你与我们一同探索transformers的广阔天地！在本书中，我们探讨了transformers如何应对各种任务并取得最先进的成果。在本章中，我们看到了当前一代模型如何通过扩展被推向极限，以及它们如何拓展到新的领域和模态。

如果你想巩固在本书中学到的概念和技能，这里有一些关于接下来可以做什么的建议：

- *加入Hugging Face社区活动*
  Hugging Face举办专注于改进生态系统中库的短期冲刺活动，这些活动是结识社区并体验开源软件开发的绝佳方式。迄今为止，已经举办了向🤗 Datasets添加600多个数据集、微调300多种不同语言的ASR模型，以及在JAX/Flax中实现数百个项目的冲刺活动。

- *构建你自己的项目*
  检验你在机器学习中知识的一个非常有效的方法是构建一个项目来解决你感兴趣的问题。你可以重新实现一篇transformer论文，或者将transformers应用于一个新颖的领域。

- *为🤗 Transformers贡献一个模型*
  如果你正在寻找更具挑战性的事情，那么向🤗 Transformers贡献一个新发布的架构是深入了解该库内部运作的绝佳方式。🤗 Transformers文档中有一份详细的指南可以帮助你入门。

- *撰写博客分享你所学*
  将你所学的知识教授给他人是对你自身知识的有力检验，从某种意义上说，这也是我们撰写本书的驱动力之一！有很多优秀的工具可以帮助你开始技术博客写作；我们推荐*fastpages*，因为它可以让你轻松地使用Jupyter笔记本完成所有事情。

## 索引

- 绝对位置表示，74
- 抽取式问答，205
- 抽取式摘要，141
- Accelerate库
    - 关于，18
    - 作为Hugging Face生态系统的一部分，15
    - 对训练循环的更改，330
    - 与Trainer的比较，330
    - 基础设施配置，337
    - 启动训练任务，337
- Accelerator
    - is_main_process，332
    - prepare()，330
    - process_index，332
- 准确率指标，47，163，214
- ADAPET方法，288
- AI Dungeon，124
- ALBERT模型，81，174
- Amazon ASIN，186
- Ameisen, Emmanuel，212
- 分析，预训练运行，338-343
- Apache Arrow，24，307
- argmax，102，127，177，178，240
- ASR（自动语音识别），362
- 注意力
    - 块局部，353
    - 因果，59
    - 膨胀，352
    - 编码器-解码器，76
    - 全局，352
    - 线性化，353
    - 掩码多头自注意力，76
    - 多头，67
    - 缩放点积，62
    - 自注意力，6，351
    - 稀疏，352
- "Attention Is All You Need"，xii
- 注意力头，67
- 注意力机制，4
- 注意力分数，62
- 注意力权重，61
- 自动类，38
- AutoConfig
    - 定义，65
    - from_pretrained()，224
    - 覆盖默认值，101，224，325
- AutoModel
    - 关于，38
    - from_pretrained()，38
    - output_attentions，69
    - TensorFlow类，39
- AutoModelForCausalLM
    - from_config()，325
    - from_pretrained()，127，325
    - gradient_checkpointing，333
- AutoModelForMaskedLM，291
- AutoModelForQuestionAnswering，176
- AutoModelForSeq2SeqLM，156
- AutoModelForSequenceClassification
    - 关于，46
    - from_pretrained()，46
    - TensorFlow类，50
- 自回归注意力，59
- 自回归语言模型，126
- AutoTokenizer
    - add_special_tokens，311
    - as_target_tokenizer()，159
    - backend_tokenizer.normalizer，314
    - backend_tokenizer.pre_tokenizer，314
    - convert_ids_to_tokens()，290
    - convert_tokens_to_string()，34
    - decode()，105，127，175
    - from_pretrained()，33
    - 从缓存加载，33
    - padding，35，161
    - push_to_hub()，322
    - return_special_tokens_mask，290
    - return_tensors，154
    - truncation，35
    - vocab_size，34
- 分类器，微调，47，293
- ClassLabel
    - 关于，24
    - int2str()，26，91
    - names，101
    - str2int()，214
- CLINC150数据集，213
- CLIP模型，367
- 封闭域问答，168
- [CLS]标记
    - 关于，34
    - 从分词器中排除，65
    - 在问答中的作用，179
    - 在文本分类中的作用，37
    - 特殊标记ID，35
- CNN（卷积神经网络），355
- CNN/DailyMail数据集，141，154
- CodeParrot模型，299，337，342
- CodeSearchNet数据集，304
- Colab笔记本，xviii，20
- Common Crawl语料库，80，93
- 常识局限性，文本与，355
- 社区问答，166
- compile()方法，221
- compute()函数，150
- compute_accuracy()方法，214，241
- compute_loss()方法，221
- compute_metrics()函数，47，108，222
- compute_size()函数，215，241
- concatenate_datasets()函数，118
- 条件文本生成，126
- CoNLL数据集，92
- 常量折叠，238
- 上下文，12
- 上下文管理器，160
- 上下文大小，28，34，84，321
- 上下文化嵌入，61
- convert_graph_to_onnx.convert()函数，239
- convert_ids_to_tokens()方法，34
- convert_tokens_to_string()方法，34
- 语料库，9，80，92，284，300-303，310
- 成本，作为扩展的挑战，349
- 覆盖率指标，312
- 交叉熵损失，104，219，295，347
- 跨语言迁移
    - 关于，115
    - 同时微调多种语言，118-120
    - 零样本迁移，116
- CSV数据集，25
- CTRL模型，82
- CUAD数据集，169
- 自定义数据集，25
- 自定义模型，99-102，101
- 截断，138

## B

- 回译，272
- balanced_split()函数，258
- BALD（基于分歧的贝叶斯主动学习），296
- 带状注意力，352
- BART模型，84，145
- 基线摘要，143
- 束搜索解码，130-134
- 束，130
- BERT模型，1，9，79，211，217，220，224，237，260，263
- BertViz库，63
- 偏差，19，301
- 双向注意力，59
- BigBird模型，84，353
- BigQuery，306
- BigScience，350
- BLEU分数，148-152
- 主体（神经网络），98
- 玻尔兹曼分布，135
- BookCorpus数据集，9，80，301
- BPE（字节对编码），94，312，316
    - 字节级，314

## C

- C4数据集，83，301，310
- CamemBERT分词器，310
- 因果注意力，59
- 因果语言建模，126，323
- CCMatrix语料库，284
- 字符分词，29
- Chaudhary, Amit，272
- 类别分布，27
- 分类头，75

## D

- DALL-E模型，366
- 数据
    - 增强，271
    - 可用性，作为transformers的挑战，19
    - 领域，168
    - 切换格式，26
- 数据整理器，36，107，160，289
- 数据并行，330
- DataFrame，数据集对象来自，26，109，258
- Dataloader，实现，326-329
- 数据集（对象）
    - 更改输出格式，26，29，40
    - 创建FAISS索引，277
    - DataFrame转换为，26，109，258
    - 特征，23
    - flatten()，168
    - 使用map()函数处理数据，35，51，103-105
    - select()，90
    - shuffle()，90
- 数据集卡片，16，310
- 数据集
    - 添加到Hugging Face Hub，309
    - add_faiss_index()函数，277
    - add_faiss_index_from_external_arrays()函数，277
    - BookCorpus，9，80，301
    - 构建自定义代码，303-306
    - C4，83，301，310
    - CLINC150，213
    - CNN/DailyMail，141，154
    - CodeParrot，299，337，342
    - CodeSearchNet，304
    - CommonCrawl，80
    - CoNLL，92
    - 使用Google BigQuery创建，304
    - CSV，25
    - CUAD，169
    - 策展，作为扩展的挑战，349
    - 自定义，25
    - Emotion，23
    - 用于构建基于评论的问答系统，167-172
    - 用于多语言命名实体识别，88-92
    - GitHub，252-257
    - GLUE，23
    - ImageNet，7
    - JSON，25
    - 大型，300-310
    - 以各种格式加载，25
    - MNLI，265
    - NQ，172
    - OSCAR，310
    - PAN-X，88
    - 特性，51
    - SAMSum，157
    - SQUAD，23，171
    - SubjQA，167-172
    - SUPERB，362
    - SuperGLUE，81，83
    - 文本，25
    - 整个数据集的分词，35
    - VQA，364
    - WikiANN，88
    - Wikipedia，80
    - XTREME，88
- Datasets库
    - 关于，18
    - 作为Hugging Face生态系统的一部分，16
    - 检查所有数据集配置，88
    - 检查元数据，23
    - 列出Hub上的数据集，23
    - 从Hub加载数据集，23
    - 加载本地数据集，25
    - 从Hub加载指标，150，153，214
    - 加载远程数据集，25
- Davison, Joe，263
- DDP（数据分布式并行），336
- DeBERTa模型，81
- 解码器，58，76
- 解码器分支，82
- 解码器层，58
- 仅解码器模型，59
- 解码
    - 束搜索解码，130-134
    - 贪心搜索，127-130
- 解码方法，125，140

深度神经网络，244
deepset，xxi，182，187
部署，作为扩展的挑战，350
对话（会话），141，157
对话摘要，生成，162
膨胀注意力，352
判别器，81
DistilBERT模型，22，28，33，36，80
文档长度，作为Transformer的挑战，19
文档存储
    与Haystack检索器的兼容性，182
    定义，182
    使用Elasticsearch初始化，183
    加载文档，185
    加载标签，191
领域
    适应，8，199-203，289
    数据，168
领域适应，8，199-203，289
点积，62-67，77，353，367
下采样，90，116
DPR（密集段落检索），194
动态量化，235

## E

效率，209-247
    关于，209
    基准测试量化模型，236
    创建性能基准，212-217
    意图检测，210
    知识蒸馏，217-230
    使用ONNX/ONNX Runtime优化推理，237-243
    量化，230-236
    权重剪枝，243-247
Elasticsearch，183，186
ElasticsearchRetriever.eval()方法，190
ELECTRA模型，81
EleutherAI，83，350
ELMO模型，8，61
EM（精确匹配）分数，196
嵌入
    上下文化的，61
    密集的，65
    distilBERT，37
    位置的，73
    词元的，57，58
    用作查找表，275-282
    词，xii，8
Emotion数据集，23
编码器
    关于，60
    添加分类头，75
    添加层归一化，71
    定义，57
    前馈层，70
    位置嵌入，73
    自注意力，61-70
编码器分支，79-82
编码器层，58
编码器-解码器注意力，76
编码器-解码器分支，83
编码器-解码器模型，2，59
仅编码器模型，59
端到端，37，45，181，189，193，205
英文维基百科数据集，80
EOS（序列结束）词元，58
错误分析，50-53，108-115
指数，231
提取
    从文本中提取答案，173-181
    最后隐藏状态，39
抽取式问答，13，166
抽取式摘要，141

## F

F.log_softmax()函数，221
F1分数，48，105，120，150，196，260，285
事实局限性，文本与，355
FAISS
    文档存储，183，196
    高效相似性搜索，282
    索引，添加到Dataset对象，277
    库，196，282
族谱，Transformer的，78
FARM库
    问答阅读器，187
    使用FARM训练模型，199-203
FARMReader
    关于，187
    与pipeline()函数的比较，187
    加载模型，187
    predict_on_texts()，188
    train()，199，202
Fast Forward QA系列，207
fastdoc库，xxi
fastpages，370
特征提取器，38-45，368
特征矩阵，创建，41
前馈层，70
少样本学习，288
前馈神经网络（FF NNs），6
过滤噪声，306
微调
    作为ULMFiT过程的一步，8
    分类器，47，293
    用于微调的知识蒸馏，217
    语言模型，289-292
    同时微调多种语言，118-120
    PEGASUS，158-162
    Transformer，45-54
    原始Transformer，284
    使用Keras微调，50
    XLM-RoBERTa，106-115
fit()方法，50
定点数，231
flatten()方法，168
浮点数，231
forward()函数，99，100
框架，框架间的互操作性，39
from_config()方法，325
from_pandas()方法，258
from_pretrained()方法，33，38，101，224，325
融合操作，238
全局注意力，352
GLUE数据集，23，79
Google Colaboratory (Colab)，xviii，20
Google搜索，166
Google的Meena，124
GPT模型，1，9，82，302
GPT-2模型，82，123，129，144，146，276，302，313，321，330
GPT-3模型，83，276，346
GPT-J模型，83，350
GPT-Neo模型，83，350
梯度累积，161，335
梯度检查点，335
贪心搜索编码，127-130
Grid Dynamics，207
真实值，132，147，160，190，196，214，217，223，240
Gugger, Sylvain，xvi

## G

generate()函数，127，133，135，138，156
生成式问答，205
生成式任务，366
Geron, Aurelien，xvi
getsizeof()函数，235
get_all_labels_aggregated()方法，192
get_dataset_config_names()函数，88，168
get_dummies()函数，30
get_nearest_examples()函数，277
get_nearest_examples_batch()函数，278
get_preds()函数，267
GitHub
    构建Issues标签器，251-259
    许可证API，304
    仓库，252，300
    网站，251
GitHub Copilot，299，303
GitHub REST API，252，304

## H

硬件要求，xviii
井号（#），12
Haystack库
    使用Haystack构建问答管道，181-189
    评估阅读器，196
    评估检索器，189-196
    评估整个管道，203
    初始化文档存储，183
    初始化管道，188
    初始化阅读器，187
    初始化检索器，185
    检索器-阅读器架构，181
    教程，196，208
    网站，182
（神经网络的）头，98
head_view()函数，69
隐藏状态，2，37
Hinton, Geoff，217
"How We Scaled Bert to Serve 1+ Billion Daily Requests on CPUs"，209
Howard, Jeremy，xvi
Hub（参见Hugging Face Hub）
Hugging Face
    Accelerate库，18
    社区活动，370
    Datasets库，18
    生态系统，15
    Tokenizers库，17
Hugging Face Datasets，23

## Hugging Face Hub

- 关于，16
- 向Hub添加数据集，309
- 在Hub上选择问答模型，168
- 在Hub上列出数据集，23
- 登录Hub，47
- 在Hub上保存自定义分词器，322
- 在Hub上保存模型，53
- 小部件，121

Hugging Face Transformers，发布，9
（另见transformers）

The Hugging Face Course，xvi

人类报告偏差局限性，文本与，355

超参数，使用Optuna寻找，226

hyperparameter_search()方法，228

## I

iGPT模型，355

ImageNet数据集，7

Imbalanced-learn库，28

IMDb，8

上下文学习，288

推理API，54，350

推理小部件，16

InferKit，124

信息瓶颈，4

基础设施，作为扩展的挑战，349

初始化

- 文档存储，183
- 模型，325
- 阅读器，187
- 检索器，185

init_weights()方法，100

int2str()方法，26

意图检测，210

中间表示，237

互操作性，框架间的，39

ISO 639-1语言代码，89

Issues标签页，251

Issues标签器，构建，251-259

iter()函数，328

iterative_train_test_split()函数，258，259

## J

JAX库，10

Jira，251

JSON数据集，25

Jupyter Notebook，47，300，363

## K

Kaggle Notebooks，xviii

Karpathy, Andrej，3，27，77

Keras库，50，221

核函数，354

键，62

键/值对，215

Kite，299

KL（Kullback-Leibler）散度，218

知识蒸馏
    关于，217
    基准测试模型，229
    选择学生初始化，222-226
    创建训练器，220
    使用Optuna寻找超参数，226
    用于微调，217
    用于预训练，220

## L

标签，249-296
    关于，249
    构建GitHub Issues标签器，251-259
    不正确的，51
    利用未标记数据，289-296
    处理少量标签，271-289
    处理无标签数据，263-271

语言模型，微调，289-292

语言，作为Transformer的挑战，19

最后隐藏状态，3，39

延迟，作为性能基准，212

层归一化，71

LayoutLM模型，365

LCS（最长公共子串），153

学习率预热，71

Libraries.io，304

线性化注意力，353

list_datasets()函数，23

加载
    自定义数据集，25
    自定义模型，101
    预训练模型，46
    分词器，33

load_dataset()函数
    下载配置，306
    加载单个配置，88，168
    加载特定版本，141
    流式传输，308

对数概率，131

logits，75，102，125，127，131，134，176-178，187，218，221，240，286

长文本问答，166

Longformer模型，353

查找表，将嵌入用作查找表，275-282

LSTM（长短期记忆）网络，1

Lucene，186

LXMERT模型，365

## M

M2M100模型，84，272，284

MAD-X库，121

幅度剪枝，245

尾数，231

mAP（平均精度均值），190

map()方法，35，40，51，103，260，267，273

掩码矩阵，76，244

掩码多头自注意力，76

矩阵，66，232，244

最大内容大小，28

平均池化，276

Meena（Google），124

内存映射，18，306

内存，作为性能基准，212

指标
    准确率，47，163，214
    add()函数，150
    add_batch()函数，150
    BLEU，148-152
    compute()，150
    精确匹配，196
    F1分数，48，105，120，150，197，260，285
    对数概率，130
    平均精度均值，189
    困惑度，333
    精确率，105，148
    召回率，105，150，152，189
    ROUGE，152
    SacreBLEU，150

minGPT模型，77

MiniLM模型，174

MLM（掩码语言建模），9，80，324

MNLI数据集，265

模态局限性，文本与，355

模型卡片，16

Model Hub，xii

模型权重，16

模型小部件，与模型小部件交互，121

模型
    ALBERT，81，174
    BART，84，145
    BERT，1，9，79，211，217，220，224，237，260，263
    BigBird，84，353
    CamemBERT，310
    CLIP，367
    CodeParrot，299，337，342
    CTRL，82
    DALL-E，366
    DeBERTa，81
    DistilBERT，22，28，33，36，80
    DPR，194
    ELECTRA，81
    ELMO，8，61
    模型评估，作为扩展的挑战，349
    GPT，1，9，82，302
    GPT-2，82，276，302，313，321，330
    GPT-3，83，276，346
    GPT-J，83，350
    GPT-Neo，83，350
    iGPT，355
    初始化，325
    LayoutLM，365
    Longformer，353
    LSTM，1
    LXMERT，365
    M2M100，84，272，284
    Meena，124
    minGPT，77
    miniLM，174
    朴素贝叶斯，260-263
    PEGASUS，145，154，158，158-162
    模型性能，作为性能基准，212
    RAG，205
    Reformer，353
    ResNet，6，365
    RNN，2
    RoBERTa，80，174
    保存，53
    分享，53
    T5，83，144，310
    TAPAS，166，359
    训练，47
    类型，221
    ULMFiT，1，8
    VisualBERT，365
    ViT，356

## N

- n-gram 惩罚，133
- n-gram，152
- 朴素基线，实现，260-263
- 朴素贝叶斯分类器，260
- 命名实体，11
- NER（命名实体识别）
    - 对齐预测，105
    - 作为 Transformer 的应用，11
        - （另见多语言命名实体识别）
    - 任务，92，108，115
    - 为 NER 进行文本分词，103-105
    - 用于 NER 的 Transformer，96
- 神经网络架构，xii，1，4

## O

- objective() 函数，227
- 偏移量跟踪，314
- 独热编码，30，65
- 独热向量，30，37
- one_hot() 函数，30
- ONNX-ML，237
- ONNX/ONNX Runtime，使用其优化推理，237-243
- 不透明性，作为 Transformer 的一个挑战，19
- 开源，251，304，312，350，370
- 开放域问答，168
- OpenAI，8，82，123，129，276，350
- OpenMP，239
- 算子集，240
- "Optimal Brain Surgeon" 论文，245
- Optuna，使用其寻找超参数，226
- ORT（ONNX Runtime），242
- OSCAR 语料库，310
- 超出范围的查询，210

## P

- PAN-X 数据集，88，114
- pandas.Series.explode() 函数，110
- Paperspace Gradient Notebooks，xviii
- 部分假设，130
- Path.stat() 函数，215
- PEGASUS 模型
    - 关于，145
    - 在 CNN/DailyMail 数据集上评估，154
    - 在 SAMSum 上评估，158
    - 微调，158-162
- 性能
    - 创建基准测试，212-217
    - 定义指标，47
    - 度量，105
    - 与规模的关系，347
- perf_counter() 函数，215
- 置换等变性，72
- pip，xii
- 流水线
    - 使用 Haystack 构建，181-189
    - 分词器，94，312
    - Transformers 库，10
- pipeline() 函数
    - aggregation_strategy，10
    - 定义，10
    - 命名实体识别，10
    - 问答，12
    - 摘要，13
    - 文本分类，11
    - 文本生成，14
    - 翻译，13
    - 使用 Hub 上的模型，13
- plot_metrics() 函数，229
- 池化，276
- Popen() 函数，183
- 逐位置前馈层，70
- 位置嵌入，58，73
- 后层归一化，71
- 后处理，95
- 前层归一化，71
- predict() 方法，48，115
- prepare() 函数，330
- 预分词，94
- 预训练模型，38，46
- 预训练
    - 关于，7
    - 作为 ULMFiT 过程中的一个步骤，8
    - 用于预训练的知识蒸馏，220
    - 预训练目标，323
- 提示，288
- 比例，持续词的比例，312
- 伪标签，296
- push_to_hub() 方法，53，322
- Python，其分词器，313-318
- PyTorch 库
    - 关于，10
    - 类和方法，64
    - hub，17
    - 与其互操作，39
    - tril() 函数，76
    - 网站，xvi

## Q

- QA（问答），165-207
    - 关于，165
    - 抽取式，205
    - 作为 Transformer 的应用，12
    - 使用 Haystack 构建流水线，181-189
    - 构建基于评论的系统，166-189
    - 封闭域，168
    - 社区，166
    - 数据集，167-172
    - 领域适应，199-203
    - 评估阅读器，196-199
    - 评估检索器，189-196
    - 评估整个流水线，203
    - 从文本中提取答案，173-181
    - 抽取式，13，166
    - 生成式，205
    - 改进流水线，189-199
    - 长段落，179
    - 长文本，166
    - 开放域，168
    - RAG（检索增强生成），205
    - 区间分类任务，173
    - SQuAD 数据集，171
    - 表格问答，359
    - 为 QA 进行文本分词，175-178
- 质量，生成文本的质量，148-154
- 量化
    - 关于，230-235
    - 基准测试模型，236
    - 动态量化，235
    - 量化感知训练，236
    - 静态量化，235
    - 量化策略，235
- quantize_dynamic() 函数，236，242
- quantize_per_tensor() 函数，233
- 查询，62
- 问答对，166，191，197，199
- 问题-上下文对，179

## R

- 基数点，231
- RAG（检索增强生成），205
- RAG-Sequence 模型，205
- RAG-Token 模型，206
- 随机注意力，352
- 阅读器
    - 作为检索器-阅读器架构的一个组件，181
    - 评估，196-199
    - 初始化，187
- 阅读理解模型，166
- README 卡片，310
- 召回率，189
- recv 关键字，320
- Reformer 模型，353
- 相对位置表示，74
- ResNet 模型，6，365
- retrieve() 方法，186
- 检索器
    - 作为检索器-阅读器架构的一个组件，181
    - 评估，189-196
    - 初始化，185
- 检索器-阅读器架构，181
- 基于评论的问答系统，构建，166-189
- RNN（循环神经网络），2
- RoBERTa 模型，80，174
- ROUGE 分数，152
- run() 方法，188，190
- run_benchmark() 方法，213
- Rust 编程语言，17，314

## S

- SacreBLEU，150
- 样本效率，348
- sample() 方法，169
- 采样方法，134-139
- SAMSum 数据集，157
- 三星，157
- 保存
    - 在 Hugging Face Hub 上保存自定义分词器，322
    - 模型，53
- 缩放点积注意力，62-67
- 缩放定律，347
- 扩展 Transformer
    - 关于，345
    - 面临的挑战，349
    - 线性化注意力，353
    - 缩放定律，347
    - 自注意力机制，351
    - 稀疏注意力，352
- Scikit-learn 格式，41
- Scikit-multilearn 库，257
- select() 方法，90
- 自注意力，6，351
- 自注意力层
    - 关于，61
    - 多头注意力，67-70
    - 缩放点积注意力，62-67
- SentencePiece 分词器，93，95
- 情感分析，10
- sent_tokenize() 函数，146
- [SEP] 标记，34，35，65，70，94，95，176，180，290
- seq2seq（序列到序列），3，324
- seqeval 库，105
- Sequence 类，90
- setup_logging() 方法，331
- set_format() 方法，26
- 共享模型，53
- shuffle() 方法，90，308
- 符号，231
- 尾数，231
- 银标准，114
- 相似度函数，62
- 跳跃连接，71
- 平滑幂律，347
- softmax，62，66，77，81，125，127，134，178，187，218，221
- 软件要求，xviii
- SoundFile 库，363
- 区间分类任务，173
- 稀疏注意力，扩展与，352
- 语音转文本，361-364
- 加速，284
- split() 函数，31
- SQuAD（斯坦福问答数据集），23，171，198，202
- Stack Overflow，166，212
- 最先进，209
- 静态量化，235
- str2int() 方法，214
- 流式数据集，308
- 主观性，167
- SubjQA 数据集，167-172
- 子层，60，70，76
- 子词繁殖率，312
- 子词分词，33
- 摘要，141-163
    - 关于，141
    - 抽取式摘要，141
    - 作为 Transformer 的应用，13
    - 基线，143
    - CNN/DailyMail 数据集，141
    - 比较摘要，146
    - 在 CNN/DailyMail 数据集上评估 PEGASUS，154
    - 抽取式摘要，141
    - 生成对话摘要，162
    - 衡量生成文本的质量，148-154
    - 文本摘要流水线，143-146
    - 训练摘要模型，157-163
- SUPERB 数据集，362
- SuperGLUE 数据集，81，83
- Sutton, Richard，345

## T

- T5 模型，83，144，310
- 表格问答，359
- TabNine，299
- TAPAS 模型，166，359
- 任务无关蒸馏，223
- Tensor.masked_fill() 函数，76
- Tensor.storage() 函数，235
- TensorBoard，331
- TensorFlow
    - 关于，10
    - 类和方法，64
    - 使用 Keras API 微调模型，50
    - hub，17
    - 网站，xvi
- 张量
    - 批量矩阵乘积，66
    - 转换为 TensorFlow，50
    - 创建独热编码，30
    - 用掩码填充元素，76
    - 整数表示，233
    - 量化，231
    - 在分词器中返回，39
    - 存储大小，235
- test_step() 方法，221
- 文本
    - 从文本中提取答案，173-181
    - 超越文本，354-370
    - 为 QA 进行分词，175-178
    - 视觉与文本，364-370
- 文本分类，21-55
    - 关于，21
    - 作为 Transformer 的应用，10
    - 字符分词，29
    - 类别分布，27
    - DataFrames，26
    - 数据集，22-25
    - Datasets 库，22-25
    - 微调 Transformer，45-54
    - 推文长度，28
    - 子词分词，33
    - 对整个数据集进行分词，35
    - 训练文本分类器，36-45
    - Transformer 作为特征提取器，38-45
    - 词分词，31
- 文本数据集，25
- 文本蕴含，265
- 文本生成，123-140
    - 关于，123
    - 作为 Transformer 的应用，14
    - 束搜索解码，130-134
    - 面临的挑战，125
    - 选择解码方法，140
    - 贪心搜索编码，127
    - 采样方法，134-139
- 文本摘要流水线，143-146
- TextAttack 库，272
- TF-IDF（词频-逆文档频率）算法，185
- TimeSformer 模型，358
- 时间步，4，61，76，127，130，134
- time_pipeline() 函数，215
- TLM（翻译语言建模），80
- 标记分类，为其创建自定义模型，99-102
- 标记嵌入，58，61
- 标记扰动，272
- 分词
    - 关于，29，93
    - 字符分词，29
    - 对整个数据集进行分词，35
    - 子词分词，33
    - 为 QA 进行文本分词，175-178
    - 为 NER 进行文本分词，103-105
    - 词分词，31
- 分词器模型，95，312
- 分词器流水线，94
- 分词器
    - 关于，12
    - 构建，310-321
    - 用于 Python 的分词器，313-318
    - 衡量性能，312
    - 在 Hugging Face Hub 上保存，322
    - 训练，318-321

## U

- Wav2Vec2，362
- XLM，80
- XLM-RoBERTa，39，80，93，106-115，174
    - model_init() 方法，107
- 运动剪枝，246
- 多头注意力，67
- 多标签文本分类问题，251
- 多语言命名实体识别，87-121
    - 关于，87
    - Transformers Model 类的剖析，98
    - 主体，98
    - 为标记分类创建自定义模型，99-102
    - 跨语言迁移，115-120
    - 数据集，88-92
    - 错误分析，108-115
    - 同时在多种语言上微调，118-120
    - 微调 XLM-RoBERTa，106-115
    - 头部，98
    - 与模型小部件交互，121
    - 加载自定义模型，101-102
    - 多语言 Transformer，92
    - 性能度量，105
    - SentencePiece 分词器，95
    - 分词，93-96
    - 分词器流水线，94
    - 为 NER 进行文本分词，103-105
    - 用于多语言 NER 的 Transformer，96
    - XLM-RoBERTa，93
    - 零样本迁移，116
- 多语言 Transformer，92
- 多模态 Transformer，361-364
- Neural Networks Block Movement Pruning 库，247
- 下一个标记概率，133
- NLI（自然语言推理），265-271
- NLP（自然语言处理），迁移学习在 NLP 中，6-10
- NlpAug 库，272
- NLU（自然语言理解），79
- 噪声，过滤，306
- nonlocal 关键字，321
- 归一化，71，94
- notebook_login() 函数，309
- NQ 数据集，172
- NSP（下一句预测），80
- 核采样，136-139
- 数值化，29

## Tokenizers 库
- 关于，17
- 作为 Hugging Face 生态系统的一部分，15
- 自动类，38
- 从 Hub 加载分词器，38
- 对文本进行分词，38

top-k 采样，136-139
top-p 采样，136-139
torch.bmm() 函数，66
torch.save() 函数，214，241
torch.tril() 函数，76
to_tf_dataset() 方法，50
train() 方法，199，223

## Trainer
- 关于，xviii
- 计算自定义损失，221
- 创建自定义 Trainer，221
- 定义指标，47，107，223，286
- 微调模型，48
- 生成预测，48
- hyperparameter_search()，228
- 知识蒸馏，220
- 记录历史，291
- model_init()，107
- push_to_hub()，53
- 使用数据整理器，107，160，290

## 训练
- 模型，47
- 摘要模型，157-163
- 文本分类器，36
- 分词器，318-321

训练循环，定义，330-337
训练运行，337
训练集，42，257
训练切片，创建，259

## 从头训练 Transformer，299-343
- 关于，299
- 将数据集添加到 Hugging Face Hub，309
- 构建自定义代码数据集，303-306
- 构建分词器，310-321
- 构建大规模语料库的挑战，300-303
- 定义训练循环，330-337
- 实现 Dataloader，326-329
- 初始化模型，325
- 大型数据集，300-310
- 衡量分词器性能，312
- 预训练目标，323
- 结果与分析，338-343

- 在 Hugging Face Hub 上保存自定义分词器，322
Python 分词器，313-318
分词器模型，312
训练运行，337
训练分词器，318-321

## TrainingArguments
- 关于，47
- 创建自定义 TrainingArguments，220
- 梯度累积，161
- label_names，222
- save_steps，106

train_new_from_iterator() 方法，318
train_on_subset() 函数，119
train_step() 方法，221
TransCoder 模型，304

## 迁移学习
- 与监督学习的比较，6
- 在计算机视觉中，6
- 在自然语言处理中，6-10
- 权重剪枝与，243

## Transformer 应用
- 关于，10
- 命名实体识别，11
- 问答，12
- 摘要，13
- 文本分类，10
- 文本生成，14
- 翻译，13

## Transformer 架构，57-84
- 关于，1，57-59
- 添加分类头，75
- 添加层归一化，71
- 解码器，76
- 解码器分支，82
- 编码器，60-75
- 编码器分支，79-82
- 编码器-解码器注意力，76
- 编码器-解码器分支，83
- 家族树，78
- 前馈层，70
- 位置嵌入，73
- 自注意力，61-70

## Transformer 模型
- 关于，xii
- 作为特征提取器，38-45
- BERT，9
- 效率，209-247
- 在 SQuAD 上微调，173
- 微调，45-54
- 用于命名实体识别，96
- GPT，9
- 主要挑战，19
- 多语言，92
- 扩展（参见扩展 Transformer）
- 训练（参见训练 Transformer）

## Transformers 库
- 关于，9
- 作为 Hugging Face 生态系统的一部分，15
- 自动类，33
- 使用其微调模型，45-50
- 从 Hub 加载模型，38
- 从 Hub 加载分词器，33
- 管道，10-15
- 在 Hub 上保存模型，53

TransformersReader，187
翻译，作为 Transformer 应用，13

# U
- UDA（无监督数据增强），250，295
- ULMFiT（通用语言模型微调），1，8
- UMAP 算法，42
- Unicode 归一化，94，314
- Unigram，312
- 利用无标签数据，289-296
- 上采样，82
- UST（不确定性感知自训练），250，295

# V
- 值，62
- 原始 Transformer，微调，284
- 视觉，355-358，364-370
- VisualBERT 模型，365
- 可视化训练集，42
- ViT 模型，356
- VQA 数据集，364

# W
- Wav2Vec2 模型，362
- 网络文本，87，303，349
- 权重剪枝
  - 关于，243
  - 方法，244-247
  - 深度神经网络中的稀疏性，244
- 加权平均，61
- Weights & Biases，331
- WikiANN 数据集，88
- 词分词，31
- WordPiece，33，93，312
- word_ids() 函数，103
- Write With Transformer，124
- write_documents() 方法，185

# X
- XLM 模型，80
- XLM-RoBERTa 模型，39，80，93，106-115，174
- XTREME 基准测试，88

# Z
- 零点，231
- 零样本分类，263-271
- 零样本跨语言迁移，87
- 零样本学习，88
- 零样本迁移，88，116

# 关于作者

**刘易斯·滕斯特尔** 是 Hugging Face 的机器学习工程师。他曾在自然语言处理、拓扑数据分析和时间序列领域为初创公司和企业构建机器学习应用。刘易斯拥有理论物理学博士学位，并在澳大利亚、美国和瑞士担任过研究职位。他目前的工作重点是为自然语言处理社区开发工具并教授人们如何有效使用它们。

**莱安德罗·冯·韦拉** 是 Hugging Face 开源团队的机器学习工程师。他拥有多年行业经验，通过在整个机器学习技术栈上工作将自然语言处理项目投入生产，并且是一个名为 TRL 的流行 Python 库的创建者，该库将 Transformer 与强化学习相结合。

**托马斯·沃尔夫** 是 Hugging Face 的首席科学官兼联合创始人。他的团队致力于催化和普及自然语言处理研究。在联合创立 Hugging Face 之前，托马斯获得了物理学博士学位，后来又获得了法学学位。他曾担任物理学研究员和欧洲专利律师。

# 版权页

*使用 Transformer 进行自然语言处理* 封面上的鸟是椰子吸蜜鹦鹉（*Trichoglossus haematodus*），是长尾鹦鹉和鹦鹉的近亲。它也被称为绿颈吸蜜鹦鹉，原产于大洋洲。

椰子吸蜜鹦鹉的羽毛与其色彩斑斓的热带和亚热带环境融为一体；它们绿色的颈背在深蓝色的头部下方连接着黄色的项圈，末端是橙红色的喙。它们的眼睛是橙色的，胸部羽毛是红色的。椰子吸蜜鹦鹉拥有七种吸蜜鹦鹉中最长、最尖的尾巴之一，尾巴上方是绿色，下方是黄色。这些鸟的体长为 10 到 12 英寸，体重为 3.8 到 4.8 盎司。

椰子吸蜜鹦鹉有一个一夫一妻制的伴侣，一次产下两枚哑光白色的蛋。它们在桉树上建造超过 80 英尺高的巢穴，在野外生活 15 到 20 年。该物种遭受栖息地丧失和为宠物贸易而捕捉的困扰。O'Reilly 封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由 Karen Montgomery 制作，基于 *English Cyclopedia* 中的一幅黑白版画。封面字体是 Gilroy Semibold 和 Guardian Sans。正文字体是 Adobe Minion Pro；标题字体是 Adobe Myriad Condensed；代码字体是 Dalton Maag 的 Ubuntu Mono。

# O'REILLY®

# 向专家学习。
成为专家。

书籍 | 在线直播课程
即时答案 | 虚拟活动
视频 | 互动学习

在 oreilly.com 开始学习。