
`file=open(file_name, "rb")`,

`purpose='fine-tune'`

)

`file_id = upload_response.id`

下一步是创建并保存一个微调模型。有几个不同的 OpenAI 模型可以使用。我们这里使用的 `ada` 是最快且最便宜的，并且在许多分类任务上表现良好：

```python
fine_tune_response = openai.FineTune.create(training_file=file_id, model="ada")

fine_tuned_model = fine_tune_response.fine_tuned_model
```

最后，我们可以用一个新的提示来测试模型：

```python
answer = openai.Completion.create(

    model = fine_tuned_model,

    engine = "ada",

    prompt = " I don't like this movie ",

    max_tokens = 10, # Change amount of tokens for longer completion

    temperature = 0

)

answer['choices'][0]['text']
```

在这个例子中，由于我们只使用了少量的微调话语，结果不会非常好。我们鼓励你尝试使用更大量的训练数据。

### 总结

本章涵盖了当前 NLP 中性能最佳的技术——Transformer 和预训练模型。此外，我们还展示了如何将它们应用于处理你自己的特定于应用的数据，使用本地预训练模型和基于云的模型。

具体来说，你了解了注意力、Transformer 和预训练模型背后的基本概念，然后将 BERT 预训练 Transformer 系统应用于一个分类问题。最后，我们探讨了使用基于云的 GPT-3 系统来生成数据和处理特定于应用的数据。

在*第 12 章*中，我们将转向一个不同的主题——无监督学习。到目前为止，我们所有的模型都是*有监督*的，你可能还记得，这意味着数据已经用正确的处理结果进行了标注。接下来，我们将讨论*无监督*学习的应用。这些应用包括主题建模和聚类。我们还将讨论无监督学习对于探索性应用和最大化稀缺数据的价值。它还将涉及部分监督的类型，包括弱监督和远程监督。

## 12 应用无监督学习方法

在前面的章节中，例如*第5章*，我们讨论了监督学习需要标注数据，即由人工标注员决定**自然语言处理（NLP）**系统应如何分析数据——也就是说，数据已被人工*标注*。例如，对于电影评论数据，人工标注员会查看每条评论，并判断其是正面还是负面。我们还指出，这个标注过程可能既昂贵又耗时。

在本章中，我们将探讨不需要标注数据的技术，从而节省数据准备中这个耗时的步骤。虽然无监督学习并不适用于每一个NLP问题，但了解这一领域的大致情况非常有用，这样你就可以决定如何将其融入你的NLP项目中。

在更深层次上，我们将讨论无监督学习的应用，例如主题建模，包括无监督学习在探索性应用和最大化利用稀缺数据方面的价值。我们还将涵盖无监督分类中的标签生成，并提及一些充分利用有限标注数据的方法，以及部分监督技术。

在本章中，我们将涵盖以下主题：

- 什么是无监督学习？
- 使用聚类技术和标签推导的主题建模
- 通过部分监督充分利用数据

### 什么是无监督学习？

我们在前面章节中处理的应用都是基于由人工标注员手动分类的数据。例如，我们多次使用的电影评论语料库中的每条评论，都由人工标注员阅读，并根据其个人观点分配一个类别，*正面*或*负面*。然后，这些评论-类别对被用来训练模型，使用我们之前学过的机器学习算法来对新的评论进行分类。这个整个过程被称为**监督学习**，因为训练过程实际上是由训练数据*监督*的。由人工标注的训练数据被称为*黄金标准*或*真实标签*。

然而，监督方法有一些缺点。最明显的缺点是开发真实标签数据的成本，因为需要支付人工标注员的费用。另一个考虑因素是，来自不同标注员，甚至是同一标注员在不同时间的手动标注可能存在不一致。如果数据标签本身是主观的或不明确的，也会导致标注不一致，这使得标注员更难就正确的标注达成一致。

对于许多应用来说，监督方法是唯一的选择，但还有其他应用，我们将在本章中探讨，其中**无监督技术**非常有用。

这些无监督应用不需要标注的训练数据，因为我们要从自然语言数据中学习的内容不需要任何人工判断。相反，它可以通过直接检查原始文本来发现，这可以由算法完成。这类应用包括按相似性对文档进行分组以及计算文档的相似性。具体来说，我们将研究**聚类**，这是一个将数据，特别是文档，放入相似组的过程。在开发分类应用的过程中，在文档类别未知之前，找到相似的文档组通常是第一步。一旦识别出聚类，就有额外的技术可以帮助找到人类可读的聚类标签，尽管在某些情况下，通过手动检查聚类很容易确定聚类应如何标记。我们将在本章后面介绍寻找聚类标签的工具。

除了聚类，无监督学习的另一个重要应用是我们在*第11章*中介绍的**大型语言模型（LLMs）**的训练过程。训练LLMs不需要任何监督，因为训练过程只关注词语在其他词语上下文中的关系。然而，我们不会在本书中介绍LLMs的训练过程，因为这是一个计算密集型的过程，需要昂贵的计算资源，而这些资源对绝大多数开发者来说是不可用的。此外，对于大多数实际应用来说，不需要LLM训练，因为已经训练好的现有LLMs已广泛可用。

在本章中，我们将详细说明一个实际的NLP问题，在这个问题中无监督学习可以非常有用——*主题建模*。在主题建模中，我们从一组文本项目开始，例如文档或聊天机器人应用中的用户输入，但我们没有预先确定的类别集合。相反，我们使用文本本身的词语来发现文本之间的语义相似性，使我们能够将它们分组为类别或主题。

我们将首先回顾一些关于语义分组相似文本的一般性考虑。

### 使用聚类技术和标签推导的主题建模

我们将通过查看一些关于语义分组相似文档的一般性考虑来开始探索主题建模，然后我们将看一个具体的例子。

### 语义分组相似文档

与我们到目前为止讨论的大多数机器学习问题一样，整体任务通常分解为两个子问题：表示数据和基于表示执行任务。接下来我们将探讨这两个子问题。

### 表示数据

我们到目前为止查看的数据表示在*第7章*中进行了回顾。这些方法包括简单的**词袋（BoW）**变体、**词频-逆文档频率（TF-IDF）**以及更新的方法，包括**Word2Vec**。Word2Vec基于词向量，这些向量孤立地表示词语，而不考虑它们出现的上下文。一种更新的表示方法，用于我们在上一章讨论的**BERT**系统，考虑了词语在句子或文档中的上下文，以创建数字词语表示或*嵌入*。我们将在本章中使用BERT嵌入来揭示文档之间的相似性。

### 处理数据表示

本节将讨论处理嵌入的两个方面。首先，我们将讨论将相似文本分组为聚类，然后我们将讨论可视化聚类。

### 聚类——分组相似项目

**聚类**是我们在本章中将要讨论的主要NLP任务。聚类是各种算法的总称，这些算法试图根据数据表示中的相似性将数据项目分组在一起。聚类可以用于任何数据集，无论数据项目是否基于文本，只要存在一种数值方式来表示它们的相似性。在本章中，我们将回顾一组实用的工具来执行聚类，但你应该知道还有许多其他选择，并且毫无疑问，随着技术的发展，会出现许多新的选择。两种常见的聚类方法是k-means和HDBSCAN：

- **k-means**：我们在*第6章*中回顾的k-means算法是一种非常常见的聚类方法，其中数据点最初被随机分配到k个聚类之一，计算聚类的均值，并通过迭代过程最小化数据点到聚类中心的距离。k的值，或聚类的数量，是一个由开发者选择的超参数。它可以被认为是该应用最有*用*的聚类数量。k-means算法经常被使用，因为它高效且易于实现，但其他聚类算法——特别是HDBSCAN——可以产生更好的结果。
- **HDBSCAN**：HDBSCAN是另一种流行的聚类算法，代表**基于密度的噪声应用空间聚类层次结构**。HDBSCAN考虑了聚类内数据点的密度。因此，它能够找到形状奇特和大小不同的聚类。它还可以检测异常值或不适合放入聚类的项目，而k-means则强制每个项目进入一个聚类。

### 可视化聚类

**可视化**在无监督方法（如聚类）中非常重要，因为它允许我们看到相似数据项目的组是什么样子，并帮助我们判断分组结果是否有用。虽然相似项目的聚类可以在任意维度中表示，但我们最多只能有效地可视化三维聚类。因此，在实践中，需要降维来减少维度数量。我们将使用一种叫做**均匀流形近似与投影（UMAP）**的工具进行降维。

在下一节中，我们将使用聚类和可视化来说明一个称为主题建模的无监督学习的具体应用。使用主题建模可以解决的一般问题是将文档分类到不同的主题中。这种技术的独特之处在于，与我们在前面章节中看到的分类示例不同，我们一开始并不知道主题是什么。主题建模可以帮助我们识别相似文档的组，即使我们不知道最终的类别是什么。

在这个例子中，我们将使用BERT transformer嵌入来表示文档，并使用HDBSCAN进行聚类。具体来说，我们将使用位于`https://maartengr.github.io/BERTopic/index.html`的BERTopic Python库。BERTopic库是可定制的，但在我们的示例中，我们将主要坚持使用默认设置。

我们将查看的数据是一个名为`20 newsgroups`的著名数据集，它是来自20个不同互联网新闻组的20,000篇新闻组文档的集合。这是一个流行的数据集，经常用于文本处理。数据是长度不一的电子邮件消息，发布到新闻组。以下是此数据集中一条短消息的示例，已删除电子邮件头：

```
I searched the U Mich archives fairly thoroughly for 3D graphics packages,

I always thought it to be a mirror of sumex-aim.stanford.edu... I was wrong.

I'll look into GrafSys... it does sound interesting!
```

感谢 Cheinan。
BobC

`20 newsgroups`数据集可以从 scikit-learn 数据集导入，也可以从以下网站下载：`http://qwone.com/~jason/20Newsgroups/`。

> **数据集引用**
> Ken Lang, *Newsweder: Learning to filter netnews*, 1995, *Proceedings of the Twelfth International Conference on Machine Learning*, 331–339

在接下来的章节中，我们将使用 `20 newsgroups`数据集和 BERTopic 包详细探讨主题建模。我们将创建嵌入向量，构建模型，为生成的主题生成建议标签，并可视化最终的聚类结果。最后一步将展示如何使用我们的模型为新文档查找主题。

### 将 BERTopic 应用于 20 newsgroups

此应用的第一步是在 Jupyter notebook 中安装 BERTopic 并导入必要的库，如下所示：

```
!pip install bertopic

from sklearn.datasets import fetch_20newsgroups

from sklearn.feature_extraction.text import CountVectorizer

from sentence_transformers import SentenceTransformer

from bertopic import BERTopic

from umap import UMAP

from hdbscan import HDBSCAN

# install data

docs = fetch_20newsgroups(subset='all', remove=('headers', 'footers', 'quotes'))['data']
```

### 嵌入向量

下一步是准备数据表示，即嵌入向量，如下代码块所示。由于这是一个缓慢的过程，将 `show_progress_bar()` 设置为 True 很有用，这样即使耗时很长，我们也能确保进程在推进：

```
# Prepare embeddings

docs = fetch_20newsgroups(subset='all', remove=('headers', 'footers', 'quotes'))['data']

#The model is a Hugging Face transformer model

embedding_model = SentenceTransformer("all-MiniLM-L6-v2")

corpus_embeddings = embedding_model.encode(docs, show_progress_bar = True)
```

```
Batches: 100%|############################################| 589/589 [21:48<00:00, 2.22s/it]
```

在本练习中，我们将不使用*第 11 章*中讨论过的早期 BERT 词嵌入，而是使用 **Sentence Bert (SBERT)** 进行句子嵌入。

SBERT 为每个句子生成一个嵌入向量。我们将使用 Hugging Face 提供的名为 SentenceTransformers 的包，以及 BERTopic 推荐的 `all-MiniLM-L6-v2` 模型。然而，也可以使用许多其他 Transformer 模型。例如，包括 `en_core_web_trf` spaCy 模型，或 `distilbert-base-cased` Hugging Face 模型。BERTopic 提供了一个指南，列出了您可以使用的多种其他模型，地址为 `https://maartengr.github.io/BERTopic/getting_started/embeddings/embeddings.html`。

我们可以通过以下输出查看实际的嵌入向量是什么样子：

```
corpus_embeddings.view()

array([[ 0.002078 ,  0.02345043,  0.02480883, ...,  0.00143592,

         0.0151075 ,  0.05287581],

       [ 0.05006033,  0.02698092, -0.00886482, ..., -0.00887168,

        -0.06737082,  0.05656359],

       [ 0.01640477,  0.08100049, -0.04953594, ..., -0.04184629,

        -0.07800221, -0.03130952],

       ...,

       [-0.00509084,  0.01817271,  0.04388074, ...,  0.01331367,

        -0.05997065, -0.05430664],

       [ 0.03508159, -0.05842971, -0.03385153, ..., -0.02824297,

        -0.05223113,  0.03760364],

       [-0.06498063, -0.01133722,  0.03949645, ..., -0.03573753,

         0.07217913,  0.02192113]], dtype=float32)
```

使用此处显示的 `corpus_embeddings.view()` 方法，我们可以看到嵌入向量的摘要，它们是一个浮点数数组的数组。直接查看嵌入向量本身可能不是特别有用，但它能让你对实际数据的样子有所了解。

### 构建 BERTopic 模型

一旦计算出嵌入向量，我们就可以构建 BERTopic 模型。BERTopic 模型可以接受大量参数，因此我们不会全部展示。我们将展示一些有用的参数，但还有更多，您可以查阅 BERTopic 文档以获取更多想法。BERTopic 模型可以非常简单地构建，只需将文档和嵌入向量作为参数，如下所示：

```
model = BERTopic().fit(docs, corpus_embeddings)
```

这个简单模型的参数使用了默认值，通常会得到合理的结果。然而，为了说明 BERTopic 的一些灵活性，接下来我们将展示如何使用更丰富的参数集来构建模型，代码如下：

```
from sklearn.feature_extraction.text import CountVectorizer

vectorizer_model = CountVectorizer(stop_words = "english", max_df = .95, min_df = .01)

# setting parameters for HDBSCAN (clustering) and UMAP (dimensionality reduction)

hdbscan_model = HDBSCAN(min_cluster_size = 30, metric = 'euclidean', prediction_data = True)

umap_model = UMAP(n_neighbors = 15, n_components = 10, metric = 'cosine', low_memory = False)

# Train BERTopic

model = BERTopic(

    vectorizer_model = vectorizer_model,

    nr_topics = 'auto',

    top_n_words = 10,

    umap_model = umap_model,

    hdbscan_model = hdbscan_model,

    min_topic_size = 30,
```
