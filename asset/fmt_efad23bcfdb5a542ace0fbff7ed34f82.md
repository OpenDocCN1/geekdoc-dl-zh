
小冰作为工业应用存在于包括微信、腾讯 QQ、微博和 Facebook 在内的 11 个社交媒体平台上。它配备了双向文本转语音功能，可以处理文本、图像、语音和视频片段进行基于消息的对话。此外，其核心聊天功能可以区分通用或特定领域的主题聊天类型，从而可以轻松切换话题并自动为用户提供更深入的领域知识。对话管理器类似于一个带有对话管理的 NLP 通用管道，用于路径对话状态，例如开放或特殊领域的核心聊天内容，以便处理来自不同来源的数据是可追踪的。全局状态跟踪器是小冰响应的向量，用于分析文本字符串中的实体和共情。它是空的，并随着对话轮次逐渐填充。对话策略主要为长期用户设计，基于他们的反馈来增强互动参与度，优化个性，设置两到三个级别的成就。触发机制用于在聊天机器人重复或回答始终有效的信息时，或者当用户的反馈在三个词内平淡无奇时改变话题。一旦用户的输入具有预定义格式，技能选择部分就会被激活以处理不同的输入。例如，图像可以被分类到不同的面向任务的场景中。如果图像是与食物相关的，用户将被带到餐厅展示，就像个人助理在建议天气信息或进行预订等任务完成一样。

小冰在数据层有几个知识图谱，因为其原始数据集来自流行的论坛，如英文的 Instagram 或中文的豆瓣。这些数据集被分类为多个主题，并带有一个小型知识库作为可能的答案。它还遵循通过机器学习更新知识库的规则，当新主题出现时。值得注意的是，并非所有新实体或主题都会被收集，除非该实体在上下文中相关，或者该主题在新闻中具有更高的流行度或新鲜度以进行排名。用户的个人兴趣可以单独调整。

然而，尽管有如此多的功能可以将核心部分“共情计算”作为附加组件，但它并非完整聊天机器人的必备部分，而是一个能与行业竞争的功能性且引人注目的特性。小冰的核心是一个 RNN 语言模型，用于创建开放和特定领域的知识。图 9.37 和 9.38 分别展示了一个基于 RNN 的神经响应生成器，以及小冰问答系统中由 `seq2seq` 模型生成的不一致响应示例。

![](img/533412_1_En_9_Fig37_HTML.png)

图 9.37

基于 RNN 的神经响应生成器

![](img/533412_1_En_9_Fig38_HTML.png)

图 9.38

使用 `seq2seq` 模型生成的不一致响应示例

总的来说，AliMe 中的响应生成使用 `seq2seq` 模型生成自然语言，并为用户的回答进行重排序优化，而小冰也拥有一个候选生成器和候选排序列表。对于生成器，一个是通过成对数据集训练的序列模型，学习对话格式；另一个是查询知识图谱，从知识库中获取相关实体信息。候选排序包括语义计算和小冰人格，通过信息检索、神经模型和知识图谱选择来优化答案。

### 9.4.2.3 TransferTransfo 对话代理

一个由传统和当前主流方法组成的问答系统，上述系统使用 `Seq2Seq` 模型同时负责语言模型和候选响应优化器。由于神经网络是一个数据驱动模型，其性能依赖于海量的大数据。Transformer 是一种模型架构，它摒弃了循环结构，完全依赖注意力机制，基于注意力机制来捕捉输入和输出之间的全局依赖关系。

Open AI GPT-2 迁移学习架构有一个突出的特点，即包含解码器部分层的优势，用于响应生成。在 GPT-2 上实现的掩码自注意力机制可以根据已获取的信息生成下一个词，理解已知文本，预测或利用经验填补空白，使下一个词与整篇文章的含义相匹配。

GPT-2 在 40G 纯文本上进行微调，以学习自然语言的语义、语法，并针对特定的 NLP 任务进行目标使用和合适的数据集可扩展性。TransferTransfo (Wolf et al. 2018) 是一个 GPT-2 的变体，使用 `persona-chat` 数据集对原始模型进行微调，其生成的语句从长文本变为对话格式。TransferTransfo 原型是一个在文档级连续序列和段落上预训练的模型，包含广泛的信息。之后，通过微调加强输入表示，并使用多任务学习方案进行调整。在输入表示期间，每个输入标记都包含词嵌入和位置嵌入。

关于迁移学习系统的对话示例如图 9.39 所示，现实世界中的个人聊天数据集可以在交流过程中定义用户的背景和兴趣作为话题。其中包含的上下文是有意义的对话，可以揭示在判别性语言理解任务上的经验性改进。因此，Transformer 是一个模仿人类行为并促进神经网络模型发展的进化系统。

![](img/533412_1_En_9_Fig39_HTML.png)

图 9.39

来自 PERSONA-CHAT 数据集的对话示例

## 练习

1.  **9.1.** 自然语言处理中的信息检索是什么？阐述并解释为什么信息检索对于 NLP 应用的实现至关重要。给出两个 NLP 应用来说明。
2.  **9.2.** 就信息检索系统的实现技术而言，传统和最新的 IR 系统之间主要区别是什么？给出一个 IR 系统实现的例子来支持你的答案。
3.  **9.3.** 什么是话语分割？阐述并解释为什么话语分割对于信息检索系统的实现至关重要。
4.  **9.4.** 自然语言处理中的文本摘要是什幺？阐述并解释 TS 系统与 IR（信息检索）系统之间的关系和区别。
5.  **9.5.** 文本摘要的两种基本方法是什么？给出 TS 系统的实际例子，讨论它们如何使用这两种方法工作。
6.  **9.6.** 单文档与多文档摘要系统之间主要区别是什么？简要阐述并解释这些 TS 系统中使用的相关技术。
7.  **9.7.** 与上个世纪的传统 TS 系统相比，当代文本摘要系统的主要特征是什么？给出实际例子来支持你的答案。
8.  **9.8.** 自然语言处理中的问答系统是什么？阐述并解释为什么问答系统对 NLP 至关重要。给出两个实际例子来支持你的答案。
9.  **9.9.** 选择任意两个工业上使用的问答系统，并从功能和系统性能方面比较它们的优缺点。
10. **9.10.** 什么是 Transformer 技术？阐述并解释它如何用于问答系统的实现。使用一个实际例子来支持你的答案。

# 第二部分 14 小时 Python 实现自然语言处理工作坊

© 作者，经 Springer Nature Singapore Pte Ltd.独家许可，2024R. S. T. Lee 自然语言处理[`doi.org/10.1007/978-981-99-1999-4_10`](https://doi.org/10.1007/978-981-99-1999-4_10)

# 10. 工作坊#1 自然语言工具包基础（第 1-2 小时）

Raymond S. T. Lee^(1  )(1)北京师范大学-香港浸会大学联合国际学院，中国珠海

## 10.1 引言

本书第二部分将提供七个 Python 编程工作坊，介绍每个 NLP 核心组件如何运作，以及如何与基于 Python 的 NLP 工具（包括 NLTK、spaCy、BERT 和 Transformer 技术）集成，以构建一个问答聊天机器人。

工作坊 1 将探讨 NLP 基础知识，包括：

1.  概念和安装过程
2.  使用 NLTK 进行文本处理功能示例
3.  Python 中的文本分析词汇离散图
4.  文本分析中的分词
5.  文本分析的统计工具

## 10.2 什么是自然语言工具包（NLTK）？

NLTK（自然语言工具包 2022）是最早的基于 Python 的 NLP 开发工具之一，由宾夕法尼亚大学计算机与信息科学系的 Steven Bird 教授和 Edward Loper 博士发明，他们于 2009 年出版了经典著作《Python 自然语言处理》（O'Reilly Media Inc.）(Bird et al. 2009)。迄今为止，美国有超过 30 所大学和 25 个国家使用 NLTK 进行 NLP 相关课程教学。这本书被认为是任何希望学习和使用 Python 实现 NLP 应用的人的圣经。

NLTK 提供了面向用户的接口，包含超过 50 个语料库和词汇资源，例如 WordNet，一个大型的英语词汇数据库。名词、动词、形容词和副词被分组为认知同义词集（synsets）；每个同义词集表达一个独特的概念，这是自 1980 年以来由普林斯顿大学开发的重要 NLP 词汇数据库。

其他词汇数据库和语料库包括宾夕法尼亚树库语料库、开放多语言 WordNet、问题报告语料库和林氏依存词典。

NLTK 包含基于统计的文本处理库，涵盖五项基础自然语言处理使能技术以及基本语义推理工具，具体包括（Albrecht 等人 2020；Antic 2021；Arumugam 和 Shanmugamani 2018；Hardeniya 等人 2016；Kedia 和 Rasu 2020；Perkins 2014）：

*   词元切分
*   词干提取
*   词性标注
*   文本分类
*   语义分析

## 10.3 使用 NLTK 进行简单文本分词示例

让我们通过 Jupyter Notebook（Jupyter 2022；Wintjen 和 Vlahutin 2020）来查看 NLTK 文本分词，如下所示：

| In[1] | ![](img/533412_1_En_10_Figa_HTML.gif) | `# Import NLTK package`<br>`import nltk` |
| --- | --- | --- |
| In[2] | ![](img/533412_1_En_10_Figb_HTML.gif) | `# Create a sample utterance 1 (utt1)`<br>`utt1 = "At every weekend, early in the morning. I drive my car to the car center for car washing. Like clock-work."` |
| In[3] | ![](img/533412_1_En_10_Figc_HTML.gif) | `# Display utt1`<br>`utt1` |
| Out[3] | `'At every weekend, early in the morning. I drive my car to the car center for car washing. Like clock-work.'` |
| In[4] | ![](img/533412_1_En_10_Figd_HTML.gif) | `# Create utterance tokens (utokens)`<br>`utokens = nltk.word_tokenize(utt1)` |
| In[5] | ![](img/533412_1_En_10_Fige_HTML.gif) | `# Display utokens`<br>`utokens` |
| Out[5] | `['At', 'every', 'weekend', ',', 'early', 'in', 'the', 'morning', '.', 'I', 'drive', 'my', 'car', 'to', 'the', 'car', 'center', 'for', 'car', 'washing', '.', 'Like', 'clock-work', '']` |

## 10.4 如何安装 NLTK？

**步骤 1 安装 Python 3.X**

**步骤 2 安装 NLTK**

2.1 启动 CMD 或其他命令行工具

2.2 输入 `pip install nltk`

图 10.1 展示了 NLTK 安装过程的截图。

![](img/533412_1_En_10_Fig1_HTML.png)

图 10.1 NLTK 安装过程截图

**步骤 3 安装 NLTK 数据**

NLTK 安装到 Python 后，下载 NLTK 数据。

3.1 运行 Python

3.2 输入以下命令以启动 NLTK 下载器

```python
import nltk
nltk.download()
```

注意：`nltk.downloader()` 将自动调用 NLTK 下载器，这是一个独立的基于窗口的下载模块，供用户将四个 NLP 数据库下载到他们的 Python 机器中。它们包括 (1) 集合库，(2) 语料库，(3) 模块，以及 (4) 其他 NLP 包。图 10.2、10.3 和 10.4 展示了用于集合、语料库和 NLTK 模型安装的 NTLK 下载器截图。

![](img/533412_1_En_10_Fig2_HTML.png)

图 10.2 NTLK 集合库下载器截图

![](img/533412_1_En_10_Fig3_HTML.png)

图 10.3 NTLK 语料库下载器截图

![](img/533412_1_En_10_Fig4_HTML.png)

图 10.4 NTLK 模型下载器截图

## 10.5 为什么使用 Python 进行 NLP？

自 2000 年以来，Python 工具包和库在数据科学、人工智能和 NLP 软件开发领域超越了 C、C++ 和 Java（Albrecht 等人 2020；Kedia 和 Rasu 2020）。推动这一变化有几个原因：

*   它是一种通用语言，不像 Java 和 JavaScript 等其他语言专门针对 Web 应用程序和网站开发。
*   与 C 和 C++ 相比，它更易于学习且用户友好，尤其适合非计算机科学专业的学生和科学家。
*   其列表和列表处理数据类型为 NLP 建模和文本分析提供了理想的环境。

一个执行分词任务以处理文本的 Python 程序如下所示：

| In[6] | ![](img/533412_1_En_10_Figf_HTML.gif) | `# Define utterance 2 (utt2)`<br>`utt2 = "Hello world. How are you?"` |
| --- | --- | --- |
| In[7] | ![](img/533412_1_En_10_Figg_HTML.gif) | `# Using split() method to split it into word tokens`<br>`utt2.split()` |
| Out[7] | `['Hello', 'world.', 'How', 'are', 'you?']` |
| In[8] | ![](img/533412_1_En_10_Figh_HTML.gif) | `# Check the no of word tokens`<br>`nwords = len(utt2.split())`<br>`print("'Hello world. How are you?' contains ", nwords, " words.")` |
| Out[8] | `'Hello world. How are you?' contains 5 words.` |

Python 代码对刘易斯·卡罗尔（1832–1889）的文学作品《*爱丽丝梦游仙境*》进行词数统计，如下所示：

| In[9] | ![](img/533412_1_En_10_Figi_HTML.gif) | `# Define method to count the number of word tokens in text file (cwords)`<br>`def cwords(literature):`<br>`    try:`<br>`        with open(literature, encoding='utf-8') as f_lit:`<br>`            c_lit = f_lit.read()`<br>`    except FileNotFoundError:`<br>`        err = "Sorry, the literature " + literature + " does not exist."`<br>`        print(err)`<br>`    else:`<br>`        w_lit = c_lit.split()`<br>`        nwords = len(w_lit)`<br>`        print("The literature " + literature + " contains " + str(nwords) + " words.")`<br>`literature = 'alice.txt'`<br>`cwords(literature)` |
| --- | --- | --- |
| Out[9] | `The literature alice.txt contains 29465 words` |

| ![](img/533412_1_En_10_Figj_HTML.gif) | 本研讨会从古登堡计划（2022）中提取了四部著名文学作品：<br>1. 刘易斯·卡罗尔（1832–1889）的《*爱丽丝梦游仙境*》（`alice.txt`）<br>2. 路易莎·梅·奥尔科特（1832–1888）的《*小妇人*》（`little_women.txt`）<br>3. 赫尔曼·梅尔维尔（1819–1891）的《*白鲸记*》（`moby_dick.txt`）<br>4. 阿瑟·柯南·道尔爵士（1859–1930）的《*福尔摩斯探案集*》（`Adventures_Holmes.txt`） |
| --- | --- |
| In[10] | ![](img/533412_1_En_10_Figk_HTML.gif) | `cwords('Adventures_Holmes.txt')` |
| Out[10] | `The literature Adventures_Holmes.txt contains 107411 words.` |

## 10.6 NLTK 与 NLP 中的基础文本处理

NLTK 是用于学习和实践 NLP 基础文本处理的 Python 工具和方法。它们包括：

*   将文本处理为单词列表
*   文本处理统计
*   简单文本分析

NLTK 提供了 9 种不同类型的文本文档，来自经典文学、圣经文本、著名公开演讲、新闻以及带有个人语料库的文章，用于文本处理。让我们开始加载这些文本文档。
