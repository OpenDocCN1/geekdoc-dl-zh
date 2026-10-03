
# 实体与关系抽取

## 实体抽取函数

```py
def extract_entities(sents):

   enti_one = ""
   enti_two = ""

   dep_prev_token = "" 

   txt_prev_token = "" 

   prefix = ""
   modifier = ""

   for tokn in nlp(sents):

       if tokn.dep_ != "punct":

           if tokn.dep_ == "compound":
               prefix = tokn.text

               if dep_prev_token == "compound":
                   prefix = txt_prev_token + " "+ tokn.text

           if tokn.dep_.endswith("mod") == True:
               modifier = tokn.text

               if dep_prev_token == "compound":
                   modifier = txt_prev_token + " "+ tokn.text

           if tokn.dep_.find("subj") == True:
               enti_one = modifier +" "+ prefix + " "+ tokn.text
               prefix = ""
               modifier = ""
               dep_prev_token = ""
               txt_prev_token = ""

           if tokn.dep_.find("obj") == True:
               enti_two = modifier +" "+ prefix +" "+ tokn.text

           dep_prev_token = tokn.dep_
           txt_prev_token = tokn.text

   return [enti_one.strip(), enti_two.strip()]
```

```py
extract_entities("The AbC-19 rapid antibody test is an immunological test for COVID-19 exposure developed by the UK Rapid Test")
```

```py
['AbC-19 rapid antibody test', 'COVID-19 UK Rapid Test']
```

现在让我们使用函数来提取 800 个句子的实体对。

```py
pairs_of_entities = []
for i in tqdm(data['text'][:800]):
   pairs_of_entities.append(extract_entities(i))
```

句子中的主语和宾语对：

```py
pairs_of_entities[36:42]
```

输出：

```py
[['where aluminium powder', 'such explosives manufacturing'],
 ['310  people', 'Cancer Research UK'],
 ['Structural External links', '2 PDBe KB'],
 ['which', '1 Medical Subject Headings'],
 ['Structural External links', '2 PDBe KB'],
 ['users', 'permanently  taste']]
```

## 关系抽取

有了实体提取，一半的工作就完成了。为了构建知识图，我们需要连接节点（实体）。这些边是节点对之间的关系。下面的函数能够从这些句子中捕获这样的谓词。我用的是 `spaCy` 的基于规则的匹配。函数中定义的模式试图找到**词根**或句子中的主要动词。

```py
def obtain_relation(sent):

   doc = nlp(sent)

   matcher = Matcher(nlp.vocab)

   pattern = [{'DEP':'ROOT'},
           {'DEP':'prep','OP':"?"},
           {'DEP':'agent','OP':"?"},
           {'POS':'ADJ','OP':"?"}]

   matcher.add("matching_1", None, pattern)

   matcher = matcher(doc)
   h = len(matcher) - 1

   span = doc[matcher[h][1]:matcher[h][2]]

   return (span.text
```

上面写的模式试图在句子中找到词根。一旦它被识别出来，它就会检查它后面是否跟有介词或代理词。如果答案是肯定的，那么它将被添加到词根中。

```py
relations = [obtain_relation(j) for j in tqdm(data['text'][:800])]
```

提取的最常见关系：

```py
pd.Series(relations).value_counts()[:50]
```

# 让我们建立一个知识图表

现在我们终于可以从提取的实体中创建一个知识图了。

让我们使用 [networkX](https://web.archive.org/web/20221206032313/https://networkx.org/documentation/stable/tutorial.html) 库来绘制网络。我们将创建一个节点大小与度中心性成比例的有向多图网络。换句话说，任何连接的节点对之间的关系都不是双向的。它们只是从一个节点到另一个节点。

```py
source = [j[0] for j in pairs_of_entities]

target = [k[1] for k in pairs_of_entities]

data_kgf = pd.DataFrame({'source':source, 'target':target, 'edge':relations})
```

- 我们使用 `networkx` 库从数据帧创建一个网络。
- 这里，节点将被表示为实体，而边表示节点之间的关系。

```py
graph = ntx.from_pandas_edgelist(data_kgf, "source", "target",
                         edge_attr=True, create_using=ntx.MultiDiGraph())
```

```py
plot.figure(figsize=(14, 14))
posn = ntx.spring_layout(graph)
ntx.draw(graph, with_labels=True, node_color='green', edge_cmap=plot.cm.Blues, pos = posn)
plot.show()
```

- 从上面的图表中，不清楚在图表中捕捉到了什么关系。
- 让我们用一些关系来形象化图表。我在这里选择：

```py
graph = ntx.from_pandas_edgelist(data_kgf[data_kgf['edge']=="Information from"], "source", "target",
                         edge_attr=True, create_using=ntx.MultiDiGraph())

plot.figure(figsize=(14,14))
pos = ntx.spring_layout(graph, k = 0.5) 
ntx.draw(graph, with_labels=True, node_color='green', node_size=1400, edge_cmap=plot.cm.Blues, pos = posn)
plot.show()
```

- 另一个用关系名“链接”过滤的图可以在这里找到[。](https://web.archive.org/web/20221206032313/https://app.neptune.ai/aravindcr/KnowledgeGraphs/e/KNOW-9/all?path=graphs&attribute=filtered_relations2)

## 记录元数据

我已经把上面的 `networkx` 图登录到[海王星](https://web.archive.org/web/20221206032313/https://docs.neptune.ai/you-should-know/logging-metadata)了。你可以找到那个特定的[路径](https://web.archive.org/web/20221206032313/https://app.neptune.ai/aravindcr/KnowledgeGraphs/e/KNOW-9/all?path=graphs)。根据获得的输出，将您的图像记录到不同的路径。

```py
run['graphs/all_in_graph'].upload('graph.png')
run['graphs/filtered_relations'].upload('info.png')
run['graphs/filtered_relations2'].upload('links.png')
```

所有的图表都可以在这里找到[。](https://web.archive.org/web/20221206032313/https://app.neptune.ai/aravindcr/KnowledgeGraphs/e/KNOW-9/all?path=graphs)

# 共指消解

要获得更精确的图形，还可以使用共指解析。

共指消解是内视感知的 NLP 等价物，用于信息检索系统、对话代理和虚拟助手，如 `Alexa`。这是一项对文本中提及相同潜在实体的内容进行聚类的任务。

**【我】【我的】**，和**【她】**属于同一个集群，和**【乔】**和**【他】**属于同一个集群。

解决共同引用的算法通常寻找与引用表达式兼容的最近的前面提及。也可以训练神经网络，而不是使用基于规则的依存解析树，神经网络将单词嵌入和提及之间的距离作为特征来考虑。

通过规范化文本、删除冗余和指定实体代词，这显著改进了实体对提取。

如果您的用例是特定于领域的，那么训练一个[定制实体识别模型](https://web.archive.org/web/20221206032313/https://spacy.io/usage/training#ner)是值得的。

知识图表可以自动构建并探索，以揭示关于该领域的新见解。

笔记本上传到[海王星](https://web.archive.org/web/20221206032313/https://app.neptune.ai/aravindcr/KnowledgeGraphs/n/00f8da9b-76d9-4740-a06f-30b8356eea32/35fe83d7-323b-4f6e-bfe3-eb994d9f8ca2)。

[GitHub](https://web.archive.org/web/20221206032313/https://github.com/AravindR7/Web_Scraping_Knowledge_Graphs/blob/main/Web_Scraping_Knowledge_Graphs_ML.ipynb) 上的笔记本。

# 大规模知识图表

为了有效地将 1749 页的整个语料库用于我们的主题，使用在 `wiki_scrape` 函数中创建的列来为每个节点添加属性。然后你可以跟踪每个节点的页面和类别。您可以使用多重和并行处理来减少执行时间。

`kg` 的一些使用案例包括：

# 未来的挑战

## 实体歧义消除和身份管理

在其最简单的形式中，挑战是为一个实体的发言或提及分配一个唯一的规范化身份和类型。

自动提取的很多实体都有非常相似的表面形态，比如同名或相近的人，或者同名或相近的电影、歌曲、书籍。两个名称相似的产品可能指的是不同的列表。没有正确的链接和歧义消除，实体将与错误的事实不正确地关联，并导致下游不正确的推理。

## 类型成员和解析

今天，大多数知识图系统允许每个实体有多种类型，不同的环境有不同的类型。古巴可以是一个国家，也可以指古巴政府。在某些情况下，知识图系统将类型分配推迟到运行时。每个实体描述其属性，应用程序根据用户任务使用特定的类型和属性集合。

## 管理不断变化的知识

一个有效的实体链接系统需要基于其不断变化的输入数据有机地增长。例如，公司可能会合并或拆分，新的科学发现可能会将单个现有实体拆分为多个实体。

当一家公司收购另一家公司时，收购公司是否会改变身份？身份是随着姓名权的获得而产生的吗？例如，在医疗保健行业构建的 `kg` 的情况下，患者数据会随着时间的推移而改变。

## 从多个结构化和非结构化来源中提取知识

结构化知识（包括实体、它们的类型、属性和关系）的提取仍然是一个全面的挑战。大规模增长的图表需要手动方法以及从开放领域的非结构化数据中进行无监督和半监督的知识提取。

## 管理大规模运营

管理规模是直接影响与性能和工作负载相关的几项运营的根本挑战。它还会影响其他操作，例如管理大规模知识图的快速增量更新，从而间接证明自己。

*注：有关不同科技巨头如何在其产品和相关挑战中实施[行业规模知识图的更多细节，请查看本文](https://web.archive.org/web/20221206032313/https://queue.acm.org/detail.cfm?id=3332266)。*

# 自然语言处理

自然语言处理（Natural Language Processing）是计算机科学的一个分支，旨在让计算机能够处理和理解人类语言。从技术上来说，NLP 的主要**任务将是给计算机编程，以分析和处理大量的自然语言数据**。

各种学科都学习语言。每个学科都有自己的问题和解决问题的方法。

## 语言中的歧义

**NLP 中使用的歧义**可以指的是以一种以上的方式被理解的**能力**。自然语言是模糊的。NLP 有以下模糊之处：

- **词汇歧义**是单个单词的歧义。例如，单词 `well` 可以是副词、名词或动词。

- **句法歧义**是在一个句子或单词序列中存在两种或两种以上可能的意思。例如“鸡肉可以食用了”。这句话要么表示鸡已经熟了，现在可以吃了，要么表示鸡已经可以喂了。

- **回指歧义**是指在文本中向后指称（或另一个语境中的实体）。一个短语或单词指的是前面提到的东西，但是有不止一种可能性。例如，“玛格丽特邀请苏珊来访，她给了她一顿美餐。”（她=玛格丽特；她=苏珊）。“玛格丽特邀请苏珊来访，但她告诉她她必须去工作”（她=苏珊；她=玛格丽特。）

- **语用歧义**可以定义为有多种解释的词语。当一个句子中的词语意义不明确时，就会产生语用歧义；它以不同的意义结束。

## 自然语言处理中的文本相似性度量

文本相似性用于确定两个文本文档在上下文或含义方面有多相似。有各种相似性度量，例如：

- **余弦相似度，**
- **欧几里德距离，**
- **Jaccard 相似度。**

所有这些指标都有自己的规格来衡量两个查询之间的相似性。

### 余弦相似性

[余弦相似度](https://web.archive.org/web/20221206032313/https://en.wikipedia.org/wiki/Cosine_similarity)是在 NLP 中测量两个文档之间的文本相似度的度量，不管它们的大小如何。**一个词用向量的形式来表示。文本文档用 n 维向量空间表示。**

余弦相似性度量两个 n 维向量在多维空间中投影的夹角余弦。两个文档的余弦相似度将从 **0 到 1** 的范围**变化**。如果余弦相似性得分是 1，这意味着 2 个向量具有相同的方向。越接近 0 的值表示 2 个文档的相似度越低。

两个非零向量的余弦相似度的数学方程为：

余弦相似度是比 [欧几里德距离](https://web.archive.org/web/20221206032313/https://en.wikipedia.org/wiki/Euclidean_distance#:~:text=In%20mathematics%2C%20the%20Euclidean%20distance,being%20called%20the%20Pythagorean%20distance.) 更好的度量，因为如果两个文本文档相距欧几里德距离很远，它们在上下文方面仍然有可能彼此接近。

### 雅克卡相似性

Jaccard 相似性也称为 Jaccard 指数和 Union 上的交集。

[Jaccard 相似度](https://web.archive.org/web/20221206032313/https://en.wikipedia.org/wiki/Jaccard_index)用于确定两个文本文档之间的相似度，即**所有单词中存在多少个常用单词。**

Jaccard 相似性被定义为两个文档的交集除以两个文档的并集，这两个文档是指总单词数中的共同单词数。

Jaccard 相似性的数学表示为：

Jaccard 相似性得分在 **0 到 1** 的**范围**内。如果两个文档相同，Jaccard 相似度为 1。如果两个文档之间没有共同的单词，则 Jaccard 相似性得分为零。

### Python 代码查找 Jaccard 相似性
