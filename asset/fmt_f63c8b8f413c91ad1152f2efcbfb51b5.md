
第三个句子呢？脚本识别出第三个句子在某种程度上是相关的，很可能是因为它包含了单词*瓶子*，而香水是装在瓶子里出售的。单词*瓶子*与单词*香水*出现在相似的上下文中。因此，这个句子与搜索关键词的相似度分数不够小；此外，第二个和第三个句子的分数差距不够大，无法使第二个句子显得突出。

在实践中，可以处理长文本（如网页文档），但对它们取平均值会降低关键词的重要性。

让我们看看如何识别句子中的关键短语以提高性能。

## 14.9.5 提取关键短语

语义分类对于提取重要的单词短语并将其与搜索关键词进行比较是有效的。我们可以将关键词与名词短语进行比较，而不是与不同的词性进行比较。名词短语是句子的主语、直接宾语和间接宾语，它们传达了句子语义的很大一部分。

例如，在句子*蓝鲸生活在加利福尼亚*中，重点可能放在*蓝鲸*、*鲸鱼*、*加利福尼亚*或*加利福尼亚的鲸鱼*上。

同样，在前面关于*香水*的句子中，重点是挑选出*香水*作为名词。不同的语义任务可能需要其他上下文词（如动词）来决定句子的主题，但对于语义相似度，名词短语传达了重要的权重。

什么是名词短语？名词短语（NP）是由一个名词及其修饰语组成的一组词。修饰语通常是代词、形容词和限定词。以下短语是名词短语：

`spaCy`通过解析依存句法分析器的输出来提取名词短语。它可以使用`doc.noun_chunks`方法识别句子的名词短语：

```
[18] utt7 = nlp( "My beautiful and cute dog jumped over the fence" )
```

```
[19] utt7.noun_chunks
<generator at 0x1be166595a0>
```

```
[20] list(utt7.noun_chunks)
[My beautiful and cute dog, the fence]
```

让我们修改前面的代码片段。这次不是将搜索关键词*香水*与整个句子进行比较，而是只将其与句子的名词短语块进行比较：

```
[21] for utt in utt7.sents:
    nchunks = [nchunk.text for nchunk in utt.noun_chunks]
    nchunk_utt = nlp(" ".join(nchunks))
    print(nchunk_utt.similarity(key))
0.28984869889342174
```

对于前面的代码，执行以下操作：

1. 遍历句子。

2. 为每个句子提取名词短语块并将其存储在`python`列表中。

3. 将列表中的名词短语块连接成一个`python`字符串，并将其转换为`doc`对象。

4. 将这个名词短语块的`doc`对象与搜索关键词*香水*进行比较，以确定语义相似度分数。

如果将这些分数与之前的分数进行比较，可以注意到第一个句子仍然不相关，因此其分数略有下降，但第二个句子的分数显著增加。此外，第二个和第三个句子的分数彼此相距较远，反映出第二个句子是最相关的句子。

## 14.9.6 提取和比较命名实体

在某些情况下，可以专注于提取专有名词而不是每个名词。因此，需要提取命名实体。让我们比较以下段落：

> “谷歌搜索，通常被称为谷歌，是当今最受欢迎的搜索引擎。它每天处理大量的查询。”

“微软必应是另一个受欢迎的搜索引擎。微软以其明星产品微软Windows而闻名，这是一款在全球销售的流行操作系统。”

“死海是世界上最低的湖泊，位于以色列的约旦河谷。它也是世界上最咸的湖泊。”

代码应该能够识别出前两个段落是关于大型科技公司及其产品的，而第三个段落是关于地理位置的。

比较这些句子中的所有名词短语可能没有帮助，因为其中许多（如`volume`）与分类无关。这些段落的主题由其中的短语决定，即*谷歌搜索*、*谷歌*、*微软必应*、*微软*、*Windows*、*死海*、*约旦河谷*和*以色列*。`spaCy`可以识别这些实体：

```
[22] utt8 = nlp( "Google Search, often referred as Google, is the most popular search engine nowadays. It answers a huge volume of queries every day." )
utt9 = nlp( "Microsoft Bing is another popular search engine. Microsoft is known by its star product Microsoft Windows, a popular operating system sold over the world." )
utt10 = nlp( "The Dead Sea is the lowest lake in the world, located in the Jordan Valley of Israel. It is also the saltiest lake in the world." )
```

## 工作坊 4.2 《福尔摩斯探案集》的进一步语义分析

通过提取（1）关键短语；（2）并比较命名实体，已学会进一步改进文档相似性比较的语义分析结果。尝试在《福尔摩斯探案集》中使用这些技术：

1. 从这部小说中提取三段“代表性文本”。

2. 进行关键短语提取，以提高与工作坊 4.1 结果相比的相似度。

3. 提取并比较命名实体，以识别该文学作品中的重要命名实体，从而进一步提高语义分析性能。

4. 记得绘制语义图，以展示这些实体和关键词之间的关系。

5. 讨论并解释可以发现什么。

### 参考文献

Albrecht, J., Ramachandran, S. and Winkler, C. (2020) Blueprints for Text Analytics Using Python: Machine Learning-Based Solutions for Common Real World (NLP) Applications. O’Reilly Media.

Altinok, D. (2021) Mastering spaCy: An end-to-end practical guide to implementing NLP applications using the Python ecosystem. Packt Publishing.

Arumugam, R., & Shanmugamani, R. (2018). Hands-on natural language processing with python. Packt Publishing.

Bird, S., Klein, E., and Loper, E. (2009). Natural language processing with python. O’Reilly.

Doyle, A. C. (2019) The Adventures of Sherlock Holmes (AmazonClassics Edition). AmazonClassics.

FastText (2024) FastText official site. https://fasttext.cc/. Accessed 17 Dec 2024.

Gutenberg (2024) Project Gutenberg official site. https://www.gutenberg.org/. Accessed 17 Dec 2024.

Hardeniya, N., Perkins, J. and Chopra, D. (2016) Natural Language Processing: Python and NLTK. Packt Publishing.

Kedia, A. and Rasu, M. (2020) Hands-On Python Natural Language Processing: Explore tools and techniques to analyze and process text with a view to building real-world NLP applications. Packt Publishing.

NLTK (2024) NLTK official site. https://www.nltk.org/. Accessed 17 Dec 2024.

NLPGitHub (2024) URL: https://github.com/raymondshtlee/NLP/. Accessed 17 Dec 2024.

Perkins, J. (2014). Python 3 text processing with NLTK 3 cookbook. Packt Publishing Ltd.

SpaCy (2024) spaCy official site. https://spacy.io/. Accessed 17 Dec 2024.

Srinivasa-Desikan, B. (2018). Natural language processing and computational linguistics: A practical guide to text analysis with python, gensim, SpaCy, and keras. Packt Publishing, Limited.

Stanford (2024) NLP.stanford.edu Glove official site. https://nlp.stanford.edu/projects/glove/. Accessed 17 Dec 2024.

Synthetic (2024) Synthetic Intelligent Network site on Word2Vec Model. https://developer.syn.co.in/tutorial/bot/oscova/pretrained-vectors.html#word2vec-and-glove-models. Accessed 17 Dec 2024.

TensorFlow (2024) TensorFlow official site. https://projector.tensorflow.org/. Accessed 17 Dec 2024.

Vasiliev, Y. (2020) Natural Language Processing with Python and spaCy: A Practical Introduction. No Starch Press.

## 第 15 章

### 工作坊 #5：情感分析与文本分类（第 9-10 小时）

### 15.1 引言

`NLTK`和`spaCy`是两个主要的`Python`自然语言处理实现工具，用于基础文本处理、N-gram 建模、词性标注和语义分析，这些已在前四个工作坊中介绍。工作坊 5 将探讨如何将这些自然语言处理实现技术定位到两个重要的自然语言处理应用中：文本分类和情感分析。`TensorFlow`和`Kera`是实现`LSTM`的两个关键组件，`LSTM`是机器学习中常用的一种循环神经网络，尤其在自然语言处理应用中。

本工作坊将：

1. 研究自然语言处理中文本分类的概念，以及`spaCy`自然语言处理流水线如何应用于文本分类器训练。

2. 使用电影评论作为问题领域，演示如何使用`spaCy`实现情感分析。

3. 介绍人工神经网络（ANN）概念、`TensorFlow`和`Kera`技术。

4. 介绍使用`LSTM`技术的序列建模方案，以电影评论领域为例，整合这些技术进行文本分类和电影情感分析。

### 15.2 使用 spaCy 和 LSTM 技术进行文本分类

文本分类是情感分析应用中的一个重要组成部分。

*TextCategorizer* 是`spaCy`的一个文本分类器组件，应用于数据集进行情感分析，使用两个关键的`Python`框架（1）`TensorFlow Keras API`和（2）`spaCy`技术执行文本分类。

神经网络基础，使用`LSTM`技术进行序列数据建模，以处理文本用于机器学习任务，使用`Keras`的文本预处理模块，并使用`tf.keras`实现神经网络。

本工作坊将涵盖以下主题：

- 文本分类的基本概念和知识

- `spaCy`文本分类器的模型训练

- 使用`spaCy`进行情感分析

- 使用`LSTM`技术的序列建模

### 15.3 技术要求

请确保在开始工作坊之前安装以下`Python`包：

- `Python`（演示版本 3.11.9）

- `spacy`（演示版本 3.4.4）

- `keras`（演示版本 3.5.0）

- `tensorflow`（演示版本 2.17.0）

- `numPy`（演示版本 1.26.4）

- `pandas`（演示版本 2.2.2）

- `matplotlib`（演示版本 3.9.2）

如果这些包未安装在 PC/笔记本电脑上，请使用`pip install xxx`命令。本工作坊中使用的详细要求列表和`Python`包版本可在`NLP GitHub`仓库（`NLPGitHub` 2024）中的`requirements.txt`文件中找到。

### 15.4 文本分类简述

#### 15.4.1 什么是文本分类？

文本分类（Albrecht 等人 2020；Bird 等人 2009；George 2022；Sarkar 2019；Siahaan 和 Sianipar 2022；Srinivasa-Desikan 2018）是将一组预定义标签分配给文本的任务。

它们通过手动标记进行分类，但机器学习技术正逐步应用于使用已知示例或训练样本来训练分类系统，以对未见过的案例进行分类。这是自然语言处理的一项基本任务（Perkins 2014，Sarkar 2019），使用各种机器学习方法，如`LSTM`技术（Arumugam 和 Shanmugamani 2018；Géron 2019；Kedia 和 Rasu 2020）。

文本分类类型包括（Agarwal 2020；George 2022；Pozzi 等人 2016）：

- 语言检测是许多自然语言处理系统的第一步，例如机器翻译。

- 主题生成和检测是摘要的过程，或将一批句子、段落或文本分类到特定感兴趣主题（TOI）或主题标题中，例如客户电子邮件请求退款或投诉产品或服务。

- 情感分析，用于分类或分析用户对特定主题属性的响应、评论和消息，将其归为积极、中立或消极情感。这是电子商务和社交媒体平台中的一项基本任务。

文本分类器可以强调整体文本情感、文本语言检测和单词级别，例如动词。图 15.1 展示了一个客户服务自动化系统的文本分类器。

#### 15.4.2 文本分类作为人工智能应用

文本分类被认为是人工智能中的监督学习（SL）任务，这意味着分类器可以根据样本输入文本-类别标签对来预测文本的类别标签。它必须需要足够的输入（文本）-输出（已分类标签）对数据库用于网络训练、测试和验证。因此，标记数据集是训练文本分类器所需的文本-标签对列表。表 15.1 展示了一个包含五个带情感标签的训练句子的示例数据集。

当分类器遇到训练文本中没有的新文本时，它会根据训练阶段的示例来预测这个未见过文本的类别标签，从而归纳出文本分类器的输出始终是一个类别标签。

文本分类也可以分为（1）二元、（2）多类和（3）多标签类别：

1. 二元文本分类是指将文本分为两类。

2. 多类文本分类是指将文本分为两类以上。每个类别是互斥的，一个文本与一个类别相关联，例如，客户评论的评分由 1-5 星类别单个类别标签表示。

## 15.5 使用 spaCy NLP 管道的文本分类器

表 15.1 示例输入文本及其对应的输出类别标签

| 文本 | 标签 |

|---|---|

| 这台电视给我带来了很多欢乐。 | 正面 |

| 这是我看过最好的足球比赛。 | 正面 |

| 这条裙子太普通了，不值这个昂贵的售价。 | 负面 |

| 妈妈做的晚餐最好吃。 | 正面 |

| 闭嘴，你不能那样跟我说话。 | 负面 |

3. 多标签文本分类系统是将其多类别对应项泛化，为每个示例文本分配，例如，*有毒*、*严重有毒*、*侮辱*、*威胁*、*淫秽*等级别的负面情绪。文本分类中的标签是什么？

标签是输出的类别名称。类别标签可以是分类的（字符串）或数值的（数字）。

文本分类具有以下类别标签：

- 情感分析具有正面和负面类别标签，缩写为`pos`和`neg`，其中`0`代表负面情绪，`1`代表正面情绪。二元类别标签也很常见。

- 相同的数值表示适用于二元分类问题，即使用`0–1`作为类别标签。

- 对于多类别和多标签问题，使用有意义的名称标记类别，例如，电影类型分类器的标签有*动作*、*科幻*、*周末*、*周日电影*等。数字是五类分类问题的标签，即`1–5`。

*TextCategorizer*（*tCategorizer*）是`spaCy`的文本分类器组件（Altinok 2021；SpaCy 2024；Vasiliev 2020）。它需要在`NLP`管道中提供类别标签和示例来执行训练过程，如图 15.2 所示。

*TextCategorizer* 提供用户友好且端到端的方法来训练分类器，因此无需直接处理神经网络架构。

### 15.5.1 TextCategorizer 类

导入`spaCy`并从`"en_core_web_md"`加载`nlp`组件：

```
# 加载并导入 spacy 包
import spacy
# 加载 en_core_web_md 模块
nlp = spacy.load( "en_core_web_md" )
```

| 句子 | 情感 |

|---|---|

| 这台电视给我带来了很多欢乐。 | 正面 |

| 这是我看过最好的足球比赛。 | 正面 |

| 这条裙子太普通了，不值这个昂贵的售价。 | 负面 |

| 妈妈做的晚餐最好吃。 | 正面 |

| 闭嘴，你不能那样跟我说话。 | 负面 |

图 15.2 spaCy NLP 管道中的 *TextCategorizer*

从`spaCy`管道组件导入 *TextCategorizer*：
