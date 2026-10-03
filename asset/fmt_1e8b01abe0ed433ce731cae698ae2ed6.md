
### Rasa Core

- 提出可能的下一步操作及其置信度。

![](img/Figure-1.6.jpg)

**图 1.6：** Rasa 库组件

上图取自 [`geekflare.com/chatbot-development-frameworks/`](https://geekflare.com/chatbot-development-frameworks/)

### 实际应用案例

#### 智能聊天机器人

- 对于给定的范围，我们需要在聊天机器人中调整一定数量的意图。
- 不幸的是，不同的人表达其意图的方式各不相同；幸运的是，在 AI/ML 的帮助下，我们可以大致识别自由文本背后的意图。
- 一旦我们将意图与预先配置的意图映射起来，我们就可以很好地执行其背后配置的操作。

### 仇恨言论检测

不同社会对“仇恨言论”的定义各不相同，请参阅以下两个流行的定义：

- “仇恨言论是基于种族、宗教、民族出身、国籍、性别、残疾、性取向或性别认同等属性攻击个人或群体的言论。”→ 摘自《美国宪法百科全书》。
- “我们将仇恨言论定义为基于我们所谓的受保护特征——种族、民族、国籍、宗教信仰、性取向、种姓、性别、性别认同以及严重疾病或残疾——对个人的直接攻击。我们还为移民身份提供一些保护。我们将攻击定义为暴力或非人化的言论、贬低性的陈述，或呼吁排斥或隔离的言论。”→ Facebook。

更多详情，请参考以下链接：

- **仇恨言论检测：** 挑战与解决方案
- 仇恨言论识别

实际应用案例：

- 通过社交媒体进行竞选活动：已在讽刺检测简介中讨论过。

### 信息抽取

信息抽取是从非结构化或半结构化文本中自动提取有用信息的概念，这些信息可以表示为某种结构化模式。

它通常包括三个步骤：

- 命名实体识别（NER）
- 命名实体链接（NEL）
- 关系抽取

**信息抽取与信息检索：**

- 信息抽取（IE）从结构化或半结构化数据中提取结构化信息。
  - 例如，从文本产品描述中提取产品品牌、型号、价格、车身类型、保修期限等详细信息。
- 信息检索（IR）检索信息（通常是文档）以满足信息需求。信息需求以查询的形式表达。例如：
  - 如果你想了解纳伦德拉·莫迪，这就是你需要的信息。
  - 你形成一个查询，比如“关于纳伦德拉·莫迪的详细信息（比如）”，并在 Google 上发起搜索。
  - Google 检索与纳伦德拉·莫迪相关的文档。这种文档检索被称为信息检索。

它与问答系统相同吗？

| **信息抽取** | **问答系统** |
| --- | --- |
| 它只能提取实体 | 它是 IE 的进一步发展，可以回答复杂查询。 |
| 非结构化 ---> 结构化 | 具有特定答案的智能搜索引擎 |

**表 1.3：** 问答系统与聊天机器人

**命名实体识别**（**NER**）是用于 IE 的技术之一。

### 命名实体识别（NER）

命名实体识别是关于从非结构化文本中定位和提取字段。

这些字段可以是，例如，人名、地点、组织名称等；文本中的其他定量属性，如持续时间、时间、时间戳，以及许多领域相关的自定义标签，如特定工具的 ID（银行领域）、电路（电信领域）、锦标赛（游戏领域）等等。

此外，这些字段可以是一个词或多个词的组合。例如，如果我们使用简单的分词器（使用空格作为分隔符对句子进行分词），`'2020-02-20 22:00:22'` 就是两个词的组合。

文本“I am currently associated with Orange Business Services, which is a France-based telecom company. It has its presence in more than 200 countries; however, it just has a total of 7 to 8 MSEs across the globe which are imperative for Orange operations. In Asia, it has branches in Gurgaon and Mumbai, and Gurgaon office is the largest MSE across the world.”的 NER 数据标注如下所示：

**注意：以下图片取自 explosion.ai 提供的演示工具。**

![](img/Figure-1.7.jpg)

**图 1.7：** 通过 explosion.ai 的预训练模型进行 NER 标注

另一个例子是“The Indian military attacked the check post on 2020-02-20 at sharp 22 hours, which proved to be imperative for successful colonization of the enemy territory.”。

**注意：以下图片取自 explosion.ai 提供的演示工具。**

![](img/Figure-1.8.jpg)

**图 1.8：** 通过 explosion.ai 的预训练模型进行 NER 标注

另一个例子是“When Amandeep thought to buy a new smartphone online; he first started exploring Amazon during Great India Sale. Later, he realized that Flipkart has a plethora of brands such as Samsung, Apple, and Nokia. Additionally, Groupon has plenty of discount coupons for Flipkart. Finally, he bought his Samsung S20 smartphone from Flipkart with a discount of 35% on the market price”。

**注意：以下图片取自 explosion.ai 提供的演示工具。**

![](img/Figure-1.9.jpg)

**图 1.9：** 通过 explosion.ai 的预训练模型进行 NER 标注

### 问答系统

问答系统是信息检索在自然语言处理领域的一个应用，它能够自动回答人类提出的问题。

它与聊天机器人相同吗？

| **问答系统** | **聊天机器人** |
| --- | --- |
| 它可能是无状态的，只能作为在大型知识库语料库中搜索的接口。 | 对话上下文至关重要。 |
| 其目的是轻松、准确地自动澄清疑问或增强用户的知识。 | 其目的是通过基于规则或基于意图的系统自动解决客户的问题。 |
| 例如，HR 政策的内部搜索引擎。 | 面向客户的聊天机器人，以便快速澄清常见查询或疑问。 |

**表 1.4：** 问答系统与聊天机器人

问题类型：

- 事实型问题 [什么、哪个、何时、谁]
- 列表型问题 [多少]
- 确认型问题 [是或否]
- 因果型问题 [为什么或如何]
- 假设型问题 [如果...会发生什么]
- 复杂问题（需要参考多个文档）

### 聊天机器人

聊天机器人是一种软件应用程序，旨在模拟与人类用户的对话，尤其是在互联网或内联网上。它将成为“人机”交互的未来，利用各种 NLP 概念来实现不同的应用范围。聊天机器人有广泛的应用；以下是其中一些：

![](img/Figure-1.10.jpg)

**图 1.10：** 聊天机器人的应用

### 关系抽取

它是寻找实体之间关系的任务。

**例如，在句子中：**

“Amandeep and Rahul are both software engineers and both are working in 'Orange Business Services' and 'Royal Bank of Scotland' respectively.”

**在上面的句子中：**

- 实体“Person→ Amandeep”与实体“Organization →'Orange Business Services'”相关联。
- 实体“Person→ Rahul”与实体“Organisation→'Royal Bank of Scotland'”相关联。

实现关系抽取的一种方法如下一页所示：

**实际应用案例：**

#### 自动根本原因分析

它可适用于任何拥有工单系统的领域；不过，我将特别讨论网络公司的情况，即客户使用公司的网络/设备时，会针对任何问题提交工单。

假设这是一个复杂问题，另一位现场工程师开始处理此工单，而前一位工程师已经下班并添加了一些评论。他会添加另一组评论，其中包含可能的根本原因以及已排除的某些问题方向。

最终，问题得到了解决，但我们现在想了解特定问题的接触点。在这种情况下，我们需要不同的实体及其关系，以便我们能够识别问题的来源，并最终主动着手修复该问题。通过这种方式，我们或许还能构建一个“智能故障排除器”模型。

![](img/Figure-1.11.jpg)

**图 1.11：** 关系抽取

### 实体链接

实体链接是为特定文本中的每个实体分配某种标识的概念。

换句话说，它是将实体与知识库中相应实体链接起来的任务。

实体链接有许多别名，例如命名实体链接、命名实体消歧（`NED`）、命名实体识别与消歧（`NERD`）以及命名实体归一化（`NEN`）。

在文本“Ireland Baldwin is an American fashion model and actress”中，单词“Ireland”并非指国家名称，而是一位美国知名人士的名字。

通常，专家建议采用论文《Entity Linking with a Knowledge Base: Issues, Techniques, & Solutions》中提出的三步法：

![](img/Figure-1.12.jpg)

**图 1.12：** 实体链接步骤

**实际用例：**

#### 语义网丰富器

- “语义网”是蒂姆创造的一个术语，代表一个密集的数据网络，可被机器利用以提供任何有意义的见解。
- 我们可以利用`NEL`通过定位和链接实体来自动丰富现有的语义网存储，以帮助读者预先理解每个术语。

### 文本摘要

这是指在保留关键信息和内容隐含意义的同时，为相对较大的文本创建简洁且有意义的摘要的概念。文本摘要有两种方法：

![](img/Figure-1.13.jpg)

**图 1.13：** 文本摘要方法

#### 抽取式摘要

- 在这种方法中，我们只需识别重要的单词或句子，并将其作为摘要展示。
- 例如，尝试使用谷歌搜索引擎并分析任何查询的结果：

![](img/Figure-1.14.jpg)

**图 1.14：** 抽取式摘要

#### 生成式摘要

- 生成式摘要是相当有趣的方法，因为输出的句子可能不存在于输入文本中。
- 因此，这将在深度学习中实现，以获得流畅的摘要。
- 例如，微软会议摘要器

![](img/Figure-1.15.jpg)

**图 1.15：** 生成式摘要

### 形态学分析

形态学是语言学（对语言及其结构的科学研究，包括语法、句法和语音学的研究）的一个子领域，研究单词的内部结构，即单词是如何创造的、它们的起源等。它包括将单词分割成更小的单位（称为语素），例如 activated → activate + ed（过去式）

语素是具有语义意义的原子语言单位。例如，“bring”、“s”、“less”、“ly”、“de”、“activate”、“un”、“important”等。

**形态学类型：**

| **屈折形态学** | **派生形态学** |
| --- | --- |
| 修改单词以适应不同的语法上下文 | 形成在句法或语义上不同的新词 |
| 修改主要通过语法标记完成，例如 's'、'er'、'est'、'ed'、'ing'、'en' 等 | 词缀的例子有 'less'、'ness'、'hood'、'ian' 等 |
| 创建新形式 | 创建新词 |

**表 1.5：** 形态学分析类型

**形态学分析方法：**

| **方法** | **用途** | **单词？** | **词干？** | **语素？** |
| --- | --- | --- | --- | --- |
| 基于音节 | 单词的音节结构 | ✓ | ❌ | ✓ |
| 词根与词型 | 用词根构成词干 | ❌ | ✓ | ✓ |
| 基于词位 | 项目与过程方法 | ❌ | ✓ | ❌ |
| 基于语素 | 项目与排列方法 | ✓ | ❌ | ✓ |
| 基于单词 | 用现有单词构成新词 | ✓ | ❌ | ✓ |
| 基于词干 | 使用词汇知识数据库 | ✓ | ✓ | ✓ |

**表 1.6：** 形态学分析方法

### 语义文本相似度

**语义文本相似度**（`STS`）通过文本所承载的底层语义信息来评估两段文本的相似程度。

对于人类来说，执行此任务相当简单；然而，让机器取得成功则相当复杂。这种评估以分数的形式呈现，分数可能因算法而异。

**不同方法：**

#### 统计/基于语料库的相似度

它利用统计学概念从给定数据中构建模型以进行相似度估计。例如：

- 潜在语义分析
- 广义潜在语义分析
- 显式语义分析
- 点互信息
- 归一化谷歌距离
- 超空间类比语言（`HAL`）

#### 基于字符串的相似度度量

##### 基于字符的相似度度量

**最长公共子序列（`LCS`）：**

![](img/ent1.jpg) 它是一种提取最长匹配子串并基于此测量相似度的算法。

![](img/eq-1.jpg)

**Damerau-Levenshtein：**

![](img/ent1.jpg) 它是使用插入、删除、替换或转置（相邻字符）操作将一个字符串转换为另一个字符串的编辑距离。

**Jaro：**

![](img/ent1.jpg) 它也是两个字符串之间的编辑距离，其值范围从 0 到 1。

![](img/ent1.jpg) **以下公式取自维基百科，其中：**

![](img/ent2.jpg) `|si|` 是字符串 `si` 的长度

![](img/ent2.jpg) `m` 是匹配字符的数量。

![](img/ent2.jpg) `t` 是转置次数的一半。

![](img/eq-2.jpg)

**Jaro-Winkler：**

![](img/ent1.jpg) 它是 Jaro 相似度的一个变体，以下是取自维基百科的公式，其中：

![](img/ent2.jpg) `simj` 是 Jaro 相似度

![](img/ent2.jpg) `l` 是公共前缀的长度

![](img/ent2.jpg) `p` 是常数缩放因子。

`sim[w] = sim[j] + lp < 1 - sim[j]>`

![](img/ent2.jpg) 更多信息可在维基百科上找到。

**Needleman-Wunsch：**

![](img/ent1.jpg) 它是生物信息学中用于比对蛋白质或核苷酸序列的相似度度量。

![](img/ent1.jpg) 为了计算它，我们需要像在动态规划算法中那样绘制一个计算表。

![](img/ent1.jpg) 更多信息可在维基百科上找到。

**Smith-Waterman：**

![](img/ent1.jpg) 它是 Needleman-Wunsch 的一个变体，执行局部序列比对，而不是查看整个序列。

![](img/ent1.jpg) 更多信息可在维基百科上找到。

**n-gram：**

![](img/ent1.jpg) 它是预测任何序列中下一个单词的统计方法：

![](img/ent1.jpg) 例如，Aman 的字符二元组为`Am`、`ma`、`an`。

#### 句法 n-gram

![](img/ent1.jpg) 这是 n-gram 的高级版本，侧重于句法结构（如依存关系），而非线性结构。

![](img/ent1.jpg) 以句子“India is also suffering from Corona.”为例说明句法 n-gram：

![](img/ent2.jpg) `India suffering`。

![](img/ent2.jpg) `Suffering from Corona`。

#### 基于术语的相似度度量

**街区距离：**

它有多种名称：

![](img/ent2.jpg) 城市街区距离

![](img/ent2.jpg) 蛇形距离

![](img/ent2.jpg) 曼哈顿距离

![](img/ent2.jpg) 曼哈顿长度

![](img/ent2.jpg) L1 距离
