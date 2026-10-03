
**清单 6.13** TF-IDF 和 BM25：相似度计算（来源：`06_RAG/25_BM25_TFIDF.py`）

前两个文档显示出一些相似性，并且算法正确地将第一个文档返回为最相似的文档。

此时，倒数排名融合来救场了。但在转向那个主题之前，让我们暂停一下，看看全貌：我们的混合 RAG 流水线。

### 混合 RAG 流水线

现在，您可以构建自己的混合 RAG 系统了。图 6.5 展示了混合 RAG 流水线的操作模式。

![混合 RAG：流水线](img/img-f6.5.html)

**图 6.5** 混合 RAG：流水线

与之前图 6.1 中展示的通用、简单的 RAG 图表相比，请注意到目前为止的所有更改都涉及流水线的检索步骤。

用户查询被传递给密集搜索，通常是向量数据库。但与此同时，查询也被传递给稀疏搜索，如 TF-IDF 或 BM25。结果，我们得到两个有序的文档列表：一个来自向量数据库中的相似性搜索，另一个来自关键词搜索（稀疏搜索）算法。我们只需要并且只能处理一个有序的文档列表。因此，我们需要聚合这些列表；此时，排名融合就派上用场了。

这个扩展的 RAG 流水线的其余部分与我们简单的 RAG 系统相同。最相关的文档的有序列表与一组指令一起被增强。然后，增强后的提示被传递给 LLM 以处理信息并给出答案。

还有一个问题需要回答：密集搜索和稀疏搜索的输出是如何组合的？这里使用的算法称为倒数排名融合。

### 倒数排名融合

倒数排名融合是一种用于将多个排序列表合并为单一、统一排序的算法。

其他用于排序融合的算法包括 `CombSUM`、`CombMNZ` 或 `Borda Count`。但倒数排名融合因其简单性、鲁棒性以及处理不完整排序的能力而脱颖而出。让我们来了解它的工作原理。对于不同排序列表中的每个项目，倒数排名融合根据以下公式计算分数：

![内联图片](img/rrfd_1.png)

对于文档集合 `D` 中的每个文档 `d`，会根据其在不同列表中的排名计算分数。`k` 是一个常数，通常设置为 60。因此，公式中唯一的变量部分是 `r(d)`，即文档在给定列表中的排名。然后，对所有列表的分数求和。

让我们看一个实际例子。图 6.6 展示了倒数排名融合如何对四个文档进行操作，并显示了它们在密集搜索和稀疏搜索中产生的排名。

![倒数排名融合：排名计算（左）与融合（右）](img/img-f6.6.html)

**图 6.6** 倒数排名融合：排名计算（左）与融合（右）

左侧显示了两个列表和四个文档的排名。排名被递增显示，相应的倒数排名就是 `1 ÷ 排名` 的结果。在此示例中，文档 `D` 在密集搜索结果中排名第 1，在稀疏搜索结果中排名第 4。

聚合两个结果的方法很简单。将倒数排名相加。以文档 `D` 为例：它从密集搜索获得 `1/1` 的倒数排名，从稀疏搜索获得 `1/4` 的倒数排名。两者相加得到 `1.25`。对所有其他文档应用相同的方法。

随后，文档根据其倒数排名总和按降序排序。因此，文档 `A` 是最相关的文档，其次是文档 `D`，依此类推。

倒数排名算法具有有益的数学特性，即收益递减。分数随着排名的增加而非线性减少。直观地说，这种关系是合理的，因为低排名之间的差异（如 1 和 2，或 2 和 3）比排名 1000 和 1001 之间的差异重要得多。

### 编码：混合搜索

在这个代码练习中，你将设置一个混合搜索，同时应用密集搜索和稀疏搜索。然后，基于排名融合合并两个结果列表。在此过程中，你将发现为什么混合搜索可能优于任何单个搜索引擎。

让我们从加载所有所需功能开始。清单 6.14 显示了所需的包。值得注意的添加包括用于执行 TF-IDF 的 `TfidfVectorizer` 和用于移除可能干扰 TF-IDF 的不必要单词的 `ENGLISH_STOP_WORDS`。

```python
from langchain_openai import OpenAIEmbeddings
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.feature_extraction.text import ENGLISH_STOP_WORDS
from dotenv import load_dotenv, find_dotenv

load_dotenv(find_dotenv(usecwd=True))
```

**清单 6.14** 混合搜索：所需包（来源：`06_RAG/20_hybrid_search.py`）

我们需要一些句子来操作，因此我们将设置一个 `docs` 列表，如清单 6.15 所示。

```python
#%%
docs = [
    "The weather tomorrow will be sunny with a slight chance of rain.",
    "Dogs are known to be loyal and friendly companions to humans.",
    "The climate in tropical regions is warm and humid, often with frequent rain.",
    "Python is a powerful programming language used for machine learning.",
    "The temperature in deserts can vary widely between day and night.",
    "Cats are independent animals, often more solitary than dogs.",
    "Artificial intelligence and machine learning are rapidly evolving fields.",
    "Hiking in the mountains is an exhilarating experience, but it can be unpredictable due to weather changes.",
    "Winter sports like skiing and snowboarding require specific types of weather conditions.",
    "Programming languages like Python and JavaScript are popular choices for web development."
]
```

**清单 6.15** 混合搜索：示例文档（来源：`06_RAG/20_hybrid_search.py`）

我们从基于 TF-IDF 的稀疏相似度分析开始。对于这个算法，请注意它可能会被停用词干扰。停用词是常见的单词，通常在自然语言处理（NLP）任务的文本预处理过程中被过滤掉。这些单词通常是语言中最常见的单词，对文本的含义或情感贡献不大。

在英语中，常见的停用词包括冠词（例如 `a`, `an`, `the`）；介词（`in`, `on`, `at`, `with`, `by`）；代词（`I`, `you`）；连词（`and`, `but`, `or`）；以及动词（`is`, `am`, `are`, `was`, `were`）。根据算法的不同，移除这些停用词可能是减少噪音、提高效率并专注于含义的重要步骤。在实践中，停用词移除如下所示：

*   原始文本：“The car is sitting on the mat”
*   移除停用词后：“car sitting mat”

对象 `docs_without_stopwords` 可以基于列表推导式创建。在此过程中，字符串中的每个单词通过 `doc.split()` 在每个空格处分割来分离。然后，所有单词转换为小写，并且仅当单词不属于 `ENGLISH_STOP_WORDS` 时才保留。最后，使用 `join()` 将结果列表转换为字符串，如下所示：

```python
docs_without_stopwords = [
    ' '.join([word for word in doc.split() if word.lower() not in ENGLISH_STOP_WORDS])
    for doc in docs
]
```

我们将设置一个稀疏搜索和一个密集搜索，从基于 TF-IDF 的稀疏搜索开始。在创建 `tfidf_matrix` 之前，我们将实例化一个 `TfidfVectorizer`，如下所示：

```python
vectorizer = TfidfVectorizer()
tfidf_matrix = vectorizer.fit_transform(docs_without_stopwords)
```

在我们可以基于 `cosine_similarity` 计算相似度之前，我们需要一个使用 `vectorizer.transform` 嵌入的 `user_query`，如下所示：

```python
user_query = "Which weather is good for outdoor activities?"
query_sparse_vec = vectorizer.transform([user_query])
sparse_similarities = cosine_similarity(query_sparse_vec, tfidf_matrix).flatten()
```

对象 `sparse_similarities` 是数组类型，对于 10 个示例句子，它有 10 个与我们的用户查询对应的相似度值。在下一步中，我们想要获取最相似文档的索引。为此，我们将创建一个函数 `getFilteredDocsIndices`。此函数消耗相似度值，并额外接受一个 `threshold` 参数，该参数排除所有低于该值的文档。

有多种方法可以实现这一点。如清单 6.16 所示，我们可以对相似度进行排序，如果它们低于阈值则进行过滤，最后仅返回过滤后的文档索引列表。

```python
def getFilteredDocsIndices(similarities, threshold = 0.0):
    filt_docs_indices = sorted(
        [(i, sim) for i, sim in enumerate(similarities) if sim > threshold],
        key=lambda x: x[1],
        reverse=True
    )
    return [i for i, sim in filt_docs_indices]
```

**清单 6.16** 混合搜索：获取过滤索引的函数（来源：`06_RAG/20_hybrid_search.py`）

让我们用稀疏相似度来测试这个函数，如代码清单 6.17 所示。

```python
#%% filter documents below threshold and get indices
filtered_docs_indices_sparse = getFilteredDocsIndices(similarities=sparse_similarities, threshold=0.2)
filtered_docs_indices_sparse
[0, 7, 8]
```

**代码清单 6.17** 混合搜索：过滤稀疏文档（来源：`06_RAG/20_hybrid_search.py`）

在这种情况下，最相似的文档是索引为 0 的文档，其次是索引 7，然后是索引 8。

如果你检查用户查询和示例句子，你会发现效果并不理想。我们问的是“哪种天气适合户外活动？”，而 TF-IDF 搜索返回的结果是，最相似的文档是“明天天气晴朗，有轻微降雨可能。”这个回答并不正确。搜索确实找到了合适的文档，如“在山中徒步是一种令人振奋的体验，但由于天气变化，情况可能难以预测”和“滑雪和单板滑雪等冬季运动需要特定的天气条件”，但排序是错误的。模型过于关注“天气”这个词，因此错误地返回了关于天气预报的文档。

接下来，我们继续评估密集搜索的性能。在这一步，我们需要嵌入我们的示例文档。我们将使用 OpenAI 来实现，如下所示：

```python
embeddings = OpenAIEmbeddings()
embedded_docs = [embeddings.embed_query(doc) for doc in docs]
```

然后，我们必须嵌入 `user_query`：

```python
query_dense_vec = embeddings.embed_query(user_query)
```

最后，基于余弦相似度，我们得到每个文档的相似度分数列表，如代码清单 6.18 所示。

```python
dense_similarities = cosine_similarity([query_dense_vec], embedded_docs)
dense_similarities
array([[0.81677377, 0.74636589, 0.78294997, 0.71723575, 0.783497  ,
        0.71934968, 0.71673343, 0.84183792, 0.84227999, 0.73753417]])
```

**代码清单 6.18** 混合搜索：获取密集相似度（来源：`06_RAG/20_hybrid_search.py`）

到目前为止，一切顺利。但我们真正想要的是最相似文档的列表。之前，我们创建了一个用于过滤和返回文档索引的函数，现在我们将重用这个函数。为了得到一个较小的结果文档列表，我们将传递一个 0.8 的阈值参数，如代码清单 6.19 所示。

```python
filtered_docs_indices_dense = getFilteredDocsIndices(similarities=dense_similarities[0], threshold=0.8)
filtered_docs_indices_dense
[8, 7, 0]
```

**代码清单 6.19** 混合搜索：过滤密集文档（来源：`06_RAG/20_hybrid_search.py`）

这个列表看起来更好。它找到了关于户外活动的文档（索引 8 和索引 7），并将它们的排名置于关于天气预报的文档（索引 0）之上。

现在，我们有两个相似度列表，需要将它们聚合成一个最终列表。此时，倒数排名融合就派上用场了，如代码清单 6.20 所示。

```python
def reciprocal_rank_fusion(filtered_docs_indices_sparse, filtered_docs_indices_dense, alpha=0.2):
    # Create a dictionary to store the ranks
    rank_dict = {}

    # Assign ranks for sparse indices
    for rank, doc_index in enumerate(filtered_docs_indices_sparse, start=1):
        if doc_index not in rank_dict:
            rank_dict[doc_index] = 0
        rank_dict[doc_index] += (1 / (rank + 60)) * alpha

    # Assign ranks for dense indices
    for rank, doc_index in enumerate(filtered_docs_indices_dense, start=1):
        if doc_index not in rank_dict:
            rank_dict[doc_index] = 0
        rank_dict[doc_index] += (1 / (rank + 60)) * (1 - alpha)

    # Sort the documents by their reciprocal rank fusion score
    sorted_docs = sorted(rank_dict.items(), key=lambda item: item[1], reverse=True)

    # Return the sorted document indices
    return [doc_index for doc_index, _ in sorted_docs]
```

**代码清单 6.20** 混合搜索：倒数排名融合函数（来源：`06_RAG/20_hybrid_search.py`）

代码清单 6.20 展示了实现：该函数接收两个索引列表——一个来自稀疏搜索，另一个来自密集搜索。此外，我们可以添加一个权重参数 `alpha`，它为不同的搜索分配不同的权重。

结果 `rank_dict` 被初始化为空列表。有两个循环，每个索引列表一个。每次迭代都会遍历这些列表中的所有文档。对于文档索引，根据公式 `(1 / (rank + 60)) * alpha`（用于稀疏搜索）和 `(1 / (rank +60)) * (1 - alpha)`（用于密集搜索）添加排名值。

因此，我们得到一个按降序排列的聚合文档索引列表。第一个列表元素代表基于倒数排名融合的最相似文档。

此时，我们可以将此函数应用于我们的数据。当 `alpha` 值为 0.2 时，我们在最终结果中给予稀疏搜索 20% 的权重，密集搜索获得 80% 的权重，如下所示：

```python
reciprocal_rank_fusion(filtered_docs_indices_sparse, filtered_docs_indices_dense, alpha=0.2)
[8, 7, 0]
```
