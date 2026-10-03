
Weiss, K., Khoshgoftaar, T. M., & Wang, D. (2016). A survey of transfer learning. *Journal of Big data*, 3(1), 1-40.

Yin, W., Kann, K., Yu, M., & Schütze, H. (2017). Comparative study of CNN and RNN for natural language processing. *arXiv preprint* arXiv:1702.01923.

Yu, Y., Si, X., Hu, C., & Zhang, J. (2019). A review of recurrent neural networks: LSTM cells and network architectures. *Neural computation*, 31(7), 1235-1270.

Zhuang, F., Qi, Z., Duan, K., Xi, D., Zhu, Y., Zhu, H., ... & He, Q. (2020). A comprehensive survey on transfer learning. *Proceedings of the IEEE*, 109(1), 43-76.

## 第 9 章

主要自然语言处理应用

## 9.1 引言

本章将研究三个主要的自然语言处理（NLP）应用：（1）*信息检索系统（IR）*，（2）*文本摘要（TS）*，以及（3）*问答聊天机器人系统（QA Chatbot）*。

*信息检索（IR）*是从大规模非结构化数据中获取所需信息的过程，这些数据相对于传统的结构化数据库记录，来源于文本、图像、音频和视频。IR 系统不仅是常见的搜索引擎，还包括电子商务网站的推荐系统、问答系统或交互式系统。

*文本摘要*是通过计算减少一组数据的过程，创建一个子集或摘要来表示相关信息，用于诸如文本分类、问答、法律文本、新闻摘要和标题生成等 NLP 任务。

*问答系统*代表了以人类自然语言为通信媒介的人机交互系统。它是一个面向任务的系统，通过带有情感分析的对话来处理目标或回答特定问题。

## 9.2 信息检索系统

### 9.2.1 信息检索系统简介

自然语言处理采用诸如 *N-gram*、*基于规则的方法* 和 *Word2Vec* 等人工智能技术来检索信息，但在处理大量语料库数据时面临计算限制。挑战包括为特定领域应用定义文本和模型框架、利用 GPU 集群，以及由于标准修改而产生高昂的规则集维护成本。

由于预训练模型的进步，支持*信息检索*的开放、机器可读格式的语料库呈指数级增长。为通用语言设计的*IR*模型将通用术语与特定领域术语相结合；例如，“lease”可以指一个地方或一份租赁合同。根据文档类型，目标可以在大型叙述性组件中按抽象、正式或口语化语言进行组织，以增强检索结果。

在*IR*研究中，文本或文档分类与聚类关注两个关键方面：（1）*文本表示*和（2）*聚类算法*。文本表示涉及将非结构化文本转换为计算机可处理的数据格式。此过程需要提取和挖掘文本信息。语义相似度计算是文本建模与表示之间的桥梁，应用于文本中潜在的信息层。聚类算法用于提取语义信息，促进相似度计算，以实现有效的文本分类和聚类。

### 9.2.2 信息检索中的向量空间模型

*向量空间模型*（Salton 等人，1975）是1960年至1970年间领先的*IR*方法。在此模型中，查询和检索到的文档被表示为向量，其维度与词表大小相关。检索到的文档 $D$ 可以表示为词汇项的向量：$D_i = (d_1, d_2, ..., d_n)$，其中 $d_i$ 是 $D_i$ 中第 $i$ 个词汇项的权重。查询 $Q$ 表示为词汇项向量：$Q = (q_1, q_2, ..., q_n)$，其中 $q_i$ 是查询项中第 $i$ 个词汇项的权重。相关性是通过基于此表示计算检索文档和查询的词汇项向量之间的距离来确定的。尽管它不能证明余弦相关性优于其他相似度方法，但根据搜索引擎评估结果，它取得了令人满意的性能。检索文档与查询之间角度的余弦相似度计算表示为

$$\text{sim}(D_i, Q) = \frac{\overline{d_i} \cdot \overline{q}}{|\overline{d_i}| \times |\overline{q}|} = \frac{\sum_{j=1}^{n} d_{ij} \cdot q_j}{\sqrt{\sum_{j=1}^{n} d_{ij}^2} \cdot \sqrt{\sum_{j=1}^{n} q_j^2}}$$

公式9.1是查询匹配文档中所有词项的点积或内积的权重。向量空间模型有许多词项权重方法。大多数加权方法基于*词频（TF）*的变体。*逆文档频率（IDF）*（Aizawa 2003）表示检索文档中词项的出现次数，并揭示了词汇项在整个文档数据集中的重要性。一个词汇项如果在多个检索文档中出现频率很高，则其重要性较低。

除了向量空间模型，还有其他文本表示方法，例如短语或概念表示。虽然短语表示可以改善语义内容，但特征向量的统计质量降低，变得稀疏，并且难以提取统计特性以应用机器学习算法。图9.1和9.2展示了由句子转换器（Reimers 和 Gurevych 2019）编码的文本，以演示和计算嵌入之间的余弦相似度。它使用预训练模型对两个句子进行编码，并优于其他预训练模型，如BERT（Vaswani 等人，2017）。

识别具有最高余弦相似度分数的组合是自然而然的。为此，使用如图9.3所示的密集排序方案来识别具有次级复杂性的最高分对。然而，对于长句子列表，它可能不适用。

分块概念将语料库划分为更小的部分，如图9.4和9.5所示。例如，一次解析1000个句子以搜索语料库的其余部分（所有其他句子），或者搜索一个包含20k个句子的列表，将其划分为20 × 1000个句子。每个查询首先与0-10k个句子进行比较，然后与10k-20k个句子进行比较，以减少内存存储。这两个值的增加会加剧速度和内存存储问题，然后识别具有最高相似度的对，为每个查询提取top-K分数，而不是提取和排序所有 $n^2$ 对的分数。

由于样本较少，这种方法比暴力方法更快。在实际的工业场景中，更关注预训练模型、编码方法和数据检索的速度。例如，*双塔模型*（Yang 等人，2020）、*宽深模型*（Cheng 等人，2016）等，如图9.6和9.7所示。

![](img/88d4660cb765070eb78d07634d6263a6_218_0.png)

![](img/88d4660cb765070eb78d07634d6263a6_219_0.png)

图 9.2 BERT 框架

```python
from sentence_transformers import SentenceTransformer, util
model = SentenceTransformer('all-MiniLM-L6-v2')

# Two lists of sentences
sentences1 = ['The cat sits outside',
              'A man is playing guitar',
              'The new movie is awesome']

sentences2 = ['The dog plays in the garden',
              'A woman watches TV',
              'The new movie is so great']

#Compute embedding for both lists
embeddings1 = model.encode(sentences1, convert_to_tensor=True)
embeddings2 = model.encode(sentences2, convert_to_tensor=True)

#Compute cosine-similarits
cosine_scores = util.cos_sim(embeddings1, embeddings2)

#Output the pairs with their score
for i in range(len(sentences1)):
    print("{} \t\t {} \t\t Score: {:.4f}".format(sentences1[i], sentences2[i], cosine_scores[i][i]))
```

Batches: 100% 1/1 [00:00<00:00, 20.90it/s]

Batches: 100% 1/1 [00:00<00:00, 21.67it/s]

The cat sits outside The dog plays in the garden Score: 0.2838

A man is playing guitar A woman watches TV Score: -0.8327

The new movie is awesome The new movie is so great Score: 0.8939

图 9.3 向量空间模型的歌手示例

### 9.2.3 信息检索中的词项分布模型

概率排序原则（PRP）模型最初由Croft和Harper于1979年提出（Croft and Harper 1979），用于计算查询相关度和检索。PRP将*IR*视为统计推断过程，其中*IR*系统根据检索文档预测查询相关度，并按预测相关度分数降序排序。这种方法类似于贝叶斯模型机器学习。PRP模型将相关反馈信息与*IDF*相结合，并估计每个项的概率，以优化搜索引擎检索性能。然而，它是

```python
%time
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer('all-MiniLM-L6-v2')

# Single list of sentences
sentences = ['The cat sits outside',
             'A man is playing guitar',
             'I love pasta',
             'The new movie is awesome',
             'The cat plays in the garden',
             'A woman watches TV',
             'The new movie is so great',
             'Do you like pizza?']

#Compute embeddings
embeddings = model.encode(sentences, convert_to_tensor=True)

#Compute cosine-similarities for each sentence with each other sentence
cosine_scores = util.cos_sim(embeddings, embeddings)

#Find the pairs with the highest cosine similarity scores
pairs = []
for i in range(len(cosine_scores)-1):
    for j in range(i+1, len(cosine_scores)):
        pairs.append({'index': [i, j], 'score': cosine_scores[i][j]})

#Sort scores in decreasing order
pairs = sorted(pairs, key=lambda x: x['score'], reverse=True)

for pair in pairs[0:10]:
    i, j = pair['index']
    print("{} \t\t {} \t\t Score: {:.4f}".format(sentences[i], sentences[j], pair['score']))
```

CPU times: user 3 µs

```python
%time
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer('all-MiniLM-L6-v2')

# Single list of sentences - Possible tens of thousands of sentences
sentences = ['The cat sits outside',
             'A man is playing guitar',
             'I love pasta',
             'The new movie is awesome',
             'The cat plays in the garden',
             'A woman watches TV',
             'The new movie is so great',
             'Do you like pizza?']

paraphrases = util.paraphrase_mining(model, sentences)

for paraphrase in paraphrases[0:10]:
    score, i, j = paraphrase
    print("{} \t\t {} \t\t Score: {:.4f}".format(sentences[i], sentences[j], score))
```

CPU times: user 3 µs, sys: 0 ns, total: 3 µs

Wall time: 7.15 µs

The new movie is awesome                The new movie is so great                Score: 0.8939

The cat sits outside                    The cat plays in the garden               Score: 0.6788

I love pasta                            Do you like pizza?                        Score: 0.5096

I love pasta                            The new movie is so great                 Score: 0.2560

I love pasta                            The new movie is awesome                  Score: 0.2440

A man is playing guitar                 The cat plays in the garden               Score: 0.2105

The new movie is awesome                Do you like pizza?                        Score: 0.1969

The new movie is so great               Do you like pizza?                        Score: 0.1692

The cat sits outside                    A woman watches TV                        Score: 0.1310

The cat plays in the garden             Do you like pizza?                        Score: 0.0900

图 9.5 向量空间模型的分块多个示例

![](img/88d4660cb765070eb78d07634d6263a6_221_0.png)

图 9.6 双塔模型（Yang 等人，2020）

### 9.2.4 信息检索中的潜在语义索引

信息检索中的*术语分布模型*是一种快速有效的模型。它使用主题来表达文档的隐含语义作为索引，以基于两个假设用可靠的指标替代不完整、不可靠的搜索词：

- 1. 词语在文档中具有共同的主题。
- 2. 不在文档中的词语相关性较低。

主题通过文档中的关键词过滤出来。因此，引入了 $P = (\omega/\text{Doc})$ 概率分布表：文档中词频（频率）的统计，即大数定律。

$P(w|\text{Topic}_D) \approx P(w|D) = tf(w,D) / \text{len}(D)$ (9.3)

*主题*被视为一个语言模型，而 $P = (\omega/\text{Doc})$ 是该语言模型中词语生成的概率，因此词语不仅出现在主题中，而且具有生成的概率。

当给定查询 $Q$ 时，根据统计语言模型有两种排序方法，分别是 (1) *查询似然* 和 (2) *文档似然* 方法。

#### 9.2.4.1 查询似然

确定每个文档对应的 $M_D$，用户的查询表示为 $Q = (q_1, q_2, ..., q_n)$。在每个文档的*语言模型*下生成的查询概率可以计算如下 (Zhuang and Zuccon 2021)：

$$P(q_1 \dots q_k | M_D) = \prod_{i=1}^{k} P(q_i | M_D) \quad (9.4)$$

通过对所有计算结果进行排序来获得搜索结果。然而，这种方法独立于其他文档计算每个文档的概率，没有利用相关文档的信息。

#### 9.2.4.2 文档似然

确定每个查询对应的 $M_Q$。计算任何给定文档在查询的*语言模型*下生成的概率 (Zhuang and Zuccon 2021)：
