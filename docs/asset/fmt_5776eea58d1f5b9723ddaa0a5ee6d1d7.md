
“国王” - “男人” + “女人” = “女王”

虽然 `Word2Vec` 仅限于向量化简单的词语，但 `Doc2Vec` 更进一步，允许向量化整个文档。将 `Word2Vec` 和 `Doc2Vec` 与文档分类操作结合起来，可以重新启动这种分类，但这次使用的不再是词语本身，而是它们的意义向量。可以通过学习获得这些向量，只需从相关文档开始，就像本章关联代码中所做的那样。然而，还有更有趣的事情：那就是从一开始就使用从明显更多文档中发现的向量，这些向量通常由 GAFAM（如 Google1，一个非常重要的，甚至是不可或缺的自然语言算法制定者）提供的库提供。那么就不再需要学习任何东西，只需检索与词语关联的向量，并将这些向量组合起来，以便同样地向量化文档。使用从先前基于非常重要的数据库进行的大量学习中产生的神经结构的想法，在深度学习社区中已经变得非常流行。无论是在图像处理还是自然语言处理中，都可以看到它的应用，被称为*迁移学习*。

基于这些新的向量，一种最流行的无监督分类算法名为`KMeans`，它能在充满点的向量空间中，发现将这些点划分为若干组（*簇*）的最自然方式，组数同样在算法开始时预先设定。这是一个非常经典的算法，在许多 Python 库中都可用。

## Python 文档分类软件

### 实践应用

### LDA

本章附带的代码处理的是英文文档，但这并不妨碍你进行必要的修改以处理法文文档。它从一组八个句子开始：

```python
documents = [
    ['The sky is blue and beautiful.'],
    ['Love this blue and beautiful sky!'],
    ['The quick brown fox jumps over the lazy dog.'],
    ["A king's breakfast has sausages, ham, bacon, eggs, toast and beans"],
    ['I love green eggs, ham, sausages and bacon!'],
    ['The brown fox is quick and the blue dog is lazy!'],
    ['The sky is very blue and the sky is very beautiful today'],
    ['The dog is lazy but the brown fox is quick!']
]
```

它还接受一组主题。这里，我们将主题数量限制为三个（这个数字必须在算法开始时设定）：

```python
topic_names = ['food', 'weather', 'animals']
```

所有这些文档都需要进行一系列初步处理，这些处理由相应的 Python 库提供，只保留与每个文档相关的最显著单词的词干：

```python
def pre_process_documents(doc):
    wpt = nltk.WordPunctTokenizer()
    stop_words = nltk.corpus.stopwords.words('english')
    for i in range(len(doc)):
        # lower case and remove special characters\whitespaces
        doc[i][0] = re.sub(r'[^a-zA-Z\s]', '', doc[i][0], flags=RegexFlag.IGNORECASE | RegexFlag.A)
        doc[i][0] = doc[i][0].lower()
        doc[i][0] = doc[i][0].strip()
        # tokenize document
        tokens = wpt.tokenize(doc[i][0])
        # filter stopwords out of document
        filtered_tokens = [token for token in tokens if token not in stop_words]
        doc[i] = filtered_tokens
    return filtered_tokens
```

接下来，我们定义算法基础的两个概率分布：

- 首先是主题`topic`对于文档`d`的重要性：

```python
def p_topic_given_document(self, topic, d, alpha=0.1):
    '''
    P(topic|d,Alpha)
    The fraction of words in document d
    that are assigned to topic (plus some smoothing)
    '''
    return ((self.document_topic_counts[d][topic] + alpha) /
            (self.document_lengths[d] + self.K * alpha))
```

- 然后是每个单词`word`对于主题`topic`的重要性：

```python
def p_word_given_topic(self, word, topic, beta=0.1):
    '''
    P(word|topic,Beta)
    The fraction of words assigned to topic
    that equal word (plus some smoothing)
    '''
    return ((self.topic_word_counts[topic][word] + beta) /
            (self.topic_counts[topic] + self.W * beta))
```

`alpha`和`beta`的值与狄利克雷分布的定义相关，该分布既能处理零值，又能调整这些概率分布的平坦程度。这里采用的值是经典的默认值。

算法的核心是一系列迭代，根据上述两个概率分布的乘积，修改文档中特定单词的主题分配。

这里我们计算这个乘积：

```python
def topic_weight(self, d, word, topic):
    '''
    P(topic|word|d,Alpha,Beta) = P(topic|d,Alpha) * P(word|topic,Beta)
    Given a document and a word in that document,
    return the weight of the word for the k-th topic in that document
    '''
    return self.p_word_given_topic(word, topic) * self.p_topic_given_document(topic, d)
```

然后，为文档`d`中的单词`word`选择最佳主题：

```python
def choose_new_topic(self, d, word):
    return self.sample_from_weights([self.topic_weight(d, word, k)
                                     for k in range(self.K)])
```

最后，开始迭代并为每个文档的每个单词重新分配主题：

```python
def gibbs_sample(self, document_topics):
    '''
    Gibbs sampling https://en.wikipedia.org/wiki/Gibbs_sampling.
    '''
    for _ in range(self.max_iteration):
        for d in range(self.D):
            for i, (word, topic) in enumerate(zip(documents[d],
                                                  document_topics[d])):
                # remove this word / topic from the counts
                # so that it doesn't influence the weights
                self.document_topic_counts[d][topic] -= 1
                self.topic_word_counts[topic][word] -= 1
                self.topic_counts[topic] -= 1
                self.document_lengths[d] -= 1

                # choose a new topic based on the weights
                new_topic = self.choose_new_topic(d, word)
                document_topics[d][i] = new_topic

                # and now add it back to the counts
                self.document_topic_counts[d][new_topic] += 1
                self.topic_word_counts[new_topic][word] += 1
                self.topic_counts[new_topic] += 1
                self.document_lengths[d] += 1
```

```python
def run(self, documents):
    # How many times each topic is assigned to each document.
    self.document_topic_counts = [Counter() for _ in documents]
    # How many times each word is assigned to each topic.
    self.topic_word_counts = [Counter() for _ in range(self.K)]
    # The total number of words assigned to each topic.
    self.topic_counts = [0 for _ in range(self.K)]
    # The total number of words contained in each document.
    self.document_lengths = [len(d) for d in documents]
    self.distinct_words = set(word for document in documents
                              for word in document)
    # The number of distinct words
    self.W = len(self.distinct_words)
    # The number of documents
    self.D = len(documents)
    # document_topics is a Collection that assign a topic (number
    # between 0 and K-1) to each word in each document.
    # For example :
    #document_topic[3][4]->[4 document][id of topic assigned to 5 word]
    # This collection defines each document's distribution over topics,
    # and implicitly defines each topic's distribution over words.
    document_topics = [[random.randrange(self.K) for word in document]
                       for document in documents]
    for d in range(self.D):
        for word, topic in zip(documents[d], document_topics[d]):
            self.document_topic_counts[d][topic] += 1
            self.topic_word_counts[topic][word] += 1
            self.topic_counts[topic] += 1
    self.gibbs_sample(document_topics)
    return(self.topic_word_counts, self.document_topic_counts)
```

一种展示结果和可视化所发现主题的方式（这远非唯一方式）是显示与主题数量相同的词云，展示每个单词对于相关主题的重要性（图 9-4）。

![所发现主题的词云](img/index-150_1.png)

**图 9-4** 所发现主题的词云

### 用“语义”向量表示文档

从与之前相同的句子出发，特别是表征它们的单词向量，这次可以尝试通过`Word2Vec`（将单词向量化）和`Doc2Vec`（将句子本身向量化）库来捕捉更深层次的语义。

因此，在代码中，单词的向量化通过以下方式获得：

```python
model = Word2Vec(sentences, min_count=1)
```

`min_count`会忽略出现次数低于其设定值的单词。

我们可以清楚地看到，词语已经被向量化了，因为可以进行以下操作：

`print(model.wv.similarity('dog', 'lazy'))`

该命令计算这两个词之间的向量距离，或者：

`print(model.wv.most_similar(positive=['lazy'], negative=[], topn=2))` 该命令给出与 `'lazy'` 最相似的两个词。

八个句子的向量化过程如下：

```python
tagged_data = [TaggedDocument(d, [i])
               for i, d in enumerate(sentences)]

model = Doc2Vec(tagged_data, vector_size=20, window=2,
                min_count=1, epochs=100)
```

随后，可以执行经典的向量聚类算法（*clustering*）（注意事先将向量降至二维以可视化结果）。我们使用主成分分析（*PCA*），这是一种经典的基础方法，此处不作详细说明。

```python
print("Cluster id labels for inputted data")
print(labels)
```

![](img/index-151_1.png)

## 帮助整理新闻或客户评论

仅将八个句子分为三类，我们得到了与 LDA 相同的结果：

`[1 1 2 2 2 0 1 2]`，每个数字表示该句子所属的组别。在图 9-5 中，我们可以看到代表句子的八个点，根据构成它们的词语的深层含义相对地聚集在一起。

**图 9-5** 用“语义”向量表示句子

![](img/index-153_1.png)

## 10 如何区分狗和猫

**图 10-1** 为您提供的 Python 软件截图，用于在照片中识别狗或猫。

### 原理 – 算法选择

如何在眼前展示的一张照片中区分狗和猫？当照片中的动物模糊不清，且虽然明显是这两种动物之一，但多人可能会认错时，这种区分就更加微妙了。事实上，存在包含这两种动物照片的数据库，这些照片被随机展示给普通人，平均有 15%的照片被错误识别，因为实验对象混淆了这两种动物。然而，近年来，所谓的深度学习神经网络在处理同一组照片时，其表现已经优于人类平均水平，例如，错误率仅为 5%。在过去的十五年里，这类图像识别技术取得了巨大进步。

在人工智能的早期，识别照片中的主体似乎根本算不上一种值得高度关注的认知任务。原因在于，这种心理过程对人类（即使是极年幼的儿童）甚至许多动物来说似乎都不构成太大困难，而下棋、解决数学定理或总结文本……难道在照片中区分狗和猫就那么智能吗？在人工智能的传奇故事中，据说该领域最著名的先驱之一马文·明斯基在 20 世纪 60 年代，曾将解决计算机视觉问题作为一项小型毕业设计任务交给他的一个学生。近六十年后，同样的视觉问题仍然是人工智能的绊脚石之一，深度神经网络的巨大成功就证明了这一点，它们在区分大量照片中的狗和猫方面取得了显著进步。

虽然在区分狗和猫方面做得比人类平均水平更好，似乎并未引发重大的概念革命，但我们可以理解，提高人类表现在其他情况下可能更为敏感，例如在 X 光片上正确识别肿瘤的恶性或严重程度、判断冠状病毒患者的肺部状况、在森林中准确识别敌方坦克或在机场识别潜在恐怖分子。在这些情况下，即使识别率提高 1%也会带来天壤之别。如果神经网络在诊断肿瘤严重程度方面仅比肿瘤学家好 1%，我们就知道该信任谁了。

同样，这项技术还能用于让照片变老或变年轻，有时有助于寻找失踪人员。
