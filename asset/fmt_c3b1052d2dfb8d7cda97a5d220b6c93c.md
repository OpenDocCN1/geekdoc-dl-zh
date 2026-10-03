
**清单 5.22** 自定义分割器：提取书名（来源：`05_VectorDatabases/20_Chunking/40_custom_splitter.py`）

我们快完成了。现在，`books` 是一个文档列表，每个文档的元数据中都包含正确的书名，如下所示：

```
[Document(metadata={'title': 'A SCANDAL IN BOHEMIA', …,
 Document(metadata={'title': 'THE RED-HEADED LEAGUE', …,
…] 
```

接下来的步骤我们之前已经介绍过。我们将应用递归字符文本分割器，以创建具有预定义最大块大小和预定义块重叠的文本块，如清单 5.23 所示。

```
# %% 应用递归字符文本分割器
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    length_function=len,
    is_separator_regex=False,
)
chunks = text_splitter.split_documents(books) 
```

**清单 5.23** 自定义分割器：应用递归字符文本分割器（来源：`05_VectorDatabases/20_Chunking/40_custom_splitter.py`）

至此，我们关于数据分割的部分就结束了；接下来我们将进入数据摄入流程的下一阶段——嵌入。

## 5.5 嵌入

让我们可视化一下当前所处的流程阶段。我们已经加载了一个或多个文档。我们已将它们分解成小的、易于管理的部分。但到目前为止，我们处理的都是文本——人类可读的文本。我们需要将这些文本转换成机器可理解的文本表示，这个过程称为嵌入。如图 5.10 所示，文本块被转换为数值向量。

![嵌入过程](img/img-f5.10.html)

**图 5.10** 嵌入过程

在第 5.4 节中，你已经了解了什么是嵌入向量。简要回顾一下：嵌入是一个数值向量，它表示一个词、一个完整句子或一个段落的含义。这个向量并非我们数学课上学到的二维或三维向量，而是可以有数百甚至数千个维度。这种扩展性对于理解文本的完整含义是必要的。

在本节中，你将学习嵌入是如何创建的，并看到相似的词在二维表示中如何彼此更接近。在本节结束时，你将了解以下内容：

* 关于嵌入的类型
* 嵌入是如何创建的
* 你可以使用哪些嵌入模型

首先，有哪些类型的嵌入？

### 5.5.1 概述

在本书中，我们将主要嵌入完整的句子，但嵌入的概念并不局限于文本。其他数据模态也可以被嵌入：

* 图像嵌入

  你可以嵌入完整的图像。

* 音频嵌入

  声音（如语音或音乐）可以被嵌入到数值表示中。

* 视频嵌入

  视频只是音频信号和图像序列的组合，因此视频嵌入是可能的，这并不令人意外。

* 图嵌入

  机器学习（ML）中一个著名的概念是图。图由节点、边和特征组成。对于特定数据，图是首选的数据表示类型。图也可以被嵌入。

* 多模态嵌入

  不同的数据模态，如文本数据和图像数据，可以被嵌入到一个共享的、统一的向量空间中。一个例子是 OpenAI 的 CLIP 模型，它允许同时嵌入图像及其对应的文本。

知道你可以嵌入这些不同的数据类型很好，但为什么要这样做呢？嵌入在现实世界中的应用是什么？我们怎么强调嵌入对生成式 AI 的重要性都不为过。嵌入是大型语言模型（LLM）的核心，一切都建立在 LLM 之上。但它们的影响甚至更深远：

* 自然语言处理（NLP）模型使用文本嵌入。
* 在计算机视觉中，嵌入用于建模图像的含义。
* 检索增强生成（RAG）应用建立在语义搜索之上。两者都依赖于嵌入来高效地检索相关块。
* 产品及其特性被嵌入，因此嵌入模型被应用于推荐引擎。

#### 最先进的嵌入模型

生成式 AI 领域的进展是巨大的，因此本书中列出的模型清单很快就会过时。相反，我们希望向你推荐提供最先进排名的资源。Hugging Face 上的[大规模文本嵌入基准（MTEB）排行榜](https://huggingface.co/spaces/mteb/leaderboard)是一个空间，它根据不同的参数对多个嵌入模型进行排名。MTEB 基于 8 个嵌入任务和 112 种语言的 58 个数据集。

在选择嵌入模型时，需要考虑哪些重要指标？一个非常重要的方面是模型的性能。在 MTEB 排行榜上，你可以选择多种不同的性能指标，例如 56 个数据集的平均性能。对于比较特定任务（如分类或聚类）的性能，也有相应的性能指标。

当自托管模型时，需要考虑的相关信息包括模型大小和内存使用情况。

根据你处理的文本，你需要定义合适的块大小。然后，你必须确保块大小低于模型的最大令牌限制。

另一个需要考虑的重要方面是价格。许多公司通过 API 提供对其模型的访问。虽然许多嵌入模型是开源且免费使用的，但在公司内部资源上运行它们可能成本高昂。服务器必须 24/7 运行，最好配备良好的 GPU 以进行快速推理，并且必须消耗能源。因此，这种方法涉及固定成本和可变成本。你还必须维护一个额外的系统。然而，另一方面，你不会有任何数据隐私方面的担忧，因为公司的数据不会离开你自己的网络。

### 5.5.2 编码：词嵌入

永远记住，嵌入的主要目的是捕捉词语的语义含义。你甚至可以可视化含义，并看到相似的词比随机的词更接近。这是如何实现的？

突破性的想法是一种称为 skip-gram 算法的算法。如图 5.11 所示，回想起来，主要思想很简单。使用实际的文本（如一本书）作为训练数据。焦点始终在几个词上，假设是五个词。我们从最初的五个词开始，然后焦点向后移动一个词，变为第 1 到第 6 个词，然后是第 2 到第 7 个词，依此类推。

在当前关注的五个词中，中心词是目标特征，其左右相邻的两个词是神经网络模型中的独立特征。这些独立特征用于预测目标特征。例如，如果当前关注的五个词是“It was a bright cold …”，那么中心词“a”被视为目标，其他词则用于预测该词。这种方法背后的直觉是，一个词由其使用的上下文来描述。

![Skip-Gram 示例](img/img-f5.11.html)

**图 5.11** Skip-Gram 示例

相应的算法被称为 `Word2vec`，它是一种早期的词嵌入模型。信息框涵盖了一些其他流行的模型。

#### [+] 词嵌入模型的历史

`Word2vec` 由 Google 于 2013 年开发，引发了人们对词嵌入的极大兴趣。

2014 年，斯坦福大学的研究人员创建了 `GloVe`，它代表全局词表示向量。其性能与 `Word2vec` 相当。

Facebook 在 2016 年加入了这场竞赛，当时它发布了 `FastText`。这个 `Word2vec` 的扩展甚至可以处理词汇表外的单词，因此对于拥有大量单词的语言非常有用。

最有影响力的模型是 `BERT`（来自 Transformer 的双向编码器表示）。该模型由 Google 研究人员于 2018 年开发，基于 Transformer 架构。`BERT` 至今仍是最受欢迎的词嵌入模型之一。

我们将下载所有嵌入词的模型嵌入，并直观地展示相似的词如何比随机的词更接近。让我们来开发一个图表。代码文件是 `05_VectorDatabases/30_Embedding/10_word2vec_similarity.py`。

我们将使用 `gensim` 来获取 `Word2vec` 嵌入，如 清单 5.24 所示。`Seaborn` 用于创建可视化。为了绘制数据，我们必须将维度降低到二维，并使用 `sklearn` 中的 `PCA` 来完成此任务。

```python
#%% (1) Packages
import gensim.downloader as api  # Package for downloading word vectors
import random  # Package for generating random numbers
import seaborn.objects as so # Package for visualizing the embeddings
from sklearn.decomposition import PCA # import PCA
import numpy as np
import pandas as pd 
```

**清单 5.24** 词嵌入：所需包（来源：`05_VectorDatabases/30_Embedding/10_word2vec_similarity.py`）

接下来，我们将加载 `Word2vec` 嵌入。此步骤可能需要一些时间，因为 `word2vec-google-news-300` 模型大小为 1.5 GB。

```python
# %% (2) import GloVe word vectors
word_vectors = api.load("word2vec-google-news-300") 
```

在我们的示例中，我们将研究单词“mathematics”，但你可以自由尝试并选择自己的单词。检查 `shape` 属性，我们可以确认嵌入具有 300 个维度，如下所示：

```python
# %% (3) get the size of the word vector 
studied_word = 'mathematics'
word_vectors[studied_word].shape 
```

为了对嵌入有一些直观感受，让我们看看它们。我们得到的是一个包含 300 个双精度数字的向量，如下所示：

```python
# %% (4) get the word vector for the word 'intelligence'
word_vectors[studied_word] 
```

你可以使用 `most_similar` 方法来获取与所研究单词最相似的单词。（我们还没有介绍如何计算这种相似性，我们将在 第 5.7.1 节 中详细讨论。）

```python
# %% (5) get similar words to 'intelligence'
word_vectors.most_similar(studied_word) 
```

最后，我们将示例限制在五个最相似的单词，如下所示：

```python
# %% (6) get a list of strings that are similar to 'intelligence'
words_similar = [w[0] for w in word_vectors.most_similar(studied_word)][:5] 
```

现在，我们将从嵌入模型中的随机位置选取 20 个单词，如 清单 5.25 所示。

```python
# %% (7) get random words from word vectors
num_random_words = 20
all_words = list(word_vectors.key_to_index.keys())
# set the seed for reproducibility
random.seed(42)
random_words = random.sample(all_words, num_random_words)

# Print the random words
print("Random words extracted:")
for word in random_words:
    print(word) 
```

**清单 5.25** 词嵌入：获取随机单词（来源：`05_VectorDatabases/30_Embedding/10_word2vec_similarity.py`）

我们有 20 个随机单词，以及 5 个像“mathematics”这样的单词。对于这 25 个单词，我们提取嵌入并将其存储在一个维度为 (25, 300) 的 `NumPy` 数组中，如 清单 5.26 所示。

```python
# %% (8) get the embeddings for random words and similar words
words_to_plot = random_words + words_similar
embeddings = np.array([])
for word in words_to_plot:
    embeddings = np.vstack([embeddings, word_vectors[word]]) if embeddings.size else word_vectors[word] 
```

**清单 5.26** 词嵌入：获取嵌入（来源：`05_VectorDatabases/30_Embedding/10_word2vec_similarity.py`）

通常，图表是二维的，所以我们也将坚持这一点。由于我们无法可视化 300 维的向量，我们必须将维度降低到可管理的大小，如 清单 5.27 所示，使用主成分分析（`PCA`）。有几种降维技术可用，其中最流行的是 `PCA`，它将为我们完成这项工作。

```python
# %% (9) create 2D representation via PCA
pca = PCA(n_components=2)
embeddings_2d = pca.fit_transform(embeddings)

df = pd.DataFrame(embeddings_2d, columns=["x", "y"])
df["word"] = words_to_plot
# red for random words, blue for similar words
df["color"] = ["random"] * num_random_words + ["similar"] * len(words_similar) 
```

**清单 5.27** 词嵌入：主成分分析（来源：`05_VectorDatabases/30_Embedding/10_word2vec_similarity.py`）

最后，我们使用 `seaborn` 绘制单词，如 清单 5.28 所示。如果你还没有使用过 `Seaborn` 的新图形语法方法，请参考 [`seaborn.pydata.org/tutorial/objects_interface.html`](https://seaborn.pydata.org/tutorial/objects_interface.html)。这种方法很新颖，我们推荐它而不是经典的图形设置，因为图形语法方法将意义层叠在一起，因此与神经网络有一些相似之处。

```python
# %% (10) visualize the embeddings using seaborn
(so.Plot(df, x="x", y="y", text="word", color="color")
 .add(so.Text())
 .add(so.Dots())
) 
```

**清单 5.28** 词嵌入：可视化（来源：`05_VectorDatabases/30_Embedding/10_word2vec_similarity.py`）

我们在词嵌入方面的工作以及在二维中绘制相似单词的结果如 图 5.12 所示。

像“mathematics”这样的单词用一种颜色显示，而随机单词则用另一种颜色显示。相似的单词彼此之间比随机单词要接近得多。这个结果正是我们想要的，因为它意味着单词的语义含义由嵌入表示。

![用于随机单词和与“mathematics”相似单词的 Word2vec](img/img-f5.12.html)

**图 5.12** 用于随机单词和与“mathematics”相似单词的 `Word2vec`

既然我们有了数值表示，我们就可以处理它们并可视化关系。在 清单 5.29 所示的示例中，我们可以创建首都及其对应国家之间的关系。我们将获取 `Berlin`、`Paris`、`Madrid` 以及国家 `Germany`、`France` 和 `Spain` 的嵌入。然后，我们将再次通过 `PCA` 降低嵌入的维度，并将首都和国家之间的连接绘制为向量。

```python
# %% 通过线条进行可视化
df_arithmetic = pd.DataFrame({'word': ['paris', 'germany', 'france', 'berlin', 'madrid', 'spain']})

# 添加嵌入向量，并为 PCA 添加 x 和 y 坐标
pca = PCA(n_components=2)
embeddings_arithmetic = np.array([])
for word in df_arithmetic['word']:
    embeddings_arithmetic = np.vstack([embeddings_arithmetic, word_vectors[word]]) if embeddings_arithmetic.size else word_vectors[word]

# 应用 PCA
embeddings_arithmetic_2d = pca.fit_transform(embeddings_arithmetic)
df_arithmetic['x'] = embeddings_arithmetic_2d[:, 0]
df_arithmetic['y'] = embeddings_arithmetic_2d[:, 1]

#%% 通过 matplotlib 用线条进行可视化
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 10))
plt.scatter(df_arithmetic['x'], df_arithmetic['y'], marker='o')

# 添加从 paris 到 france，以及从 berlin 到 germany 的向量箭头
plt.arrow(df_arithmetic['x'][0], df_arithmetic['y'][0],
```

