
`df_arithmetic['x'][2] - df_arithmetic['x'][0]`,

`df_arithmetic['y'][2] - df_arithmetic['y'][0]`,

`head_width=0.01, head_length=0.01, fc='r', ec='r'`)

`plt.arrow(df_arithmetic['x'][3], df_arithmetic['y'][3]`,

`df_arithmetic['x'][1] - df_arithmetic['x'][3]`,

`df_arithmetic['y'][1] - df_arithmetic['y'][3]`,

`head_width=0.01, head_length=0.01, fc='r', ec='r'`)

`plt.arrow(df_arithmetic['x'][4], df_arithmetic['y'][4]`,

`df_arithmetic['x'][5] - df_arithmetic['x'][4]`,

`df_arithmetic['y'][5] - df_arithmetic['y'][4]`,

`head_width=0.01, head_length=0.01, fc='r', ec='r'`)

# 为单词添加标签

```
for i, txt in enumerate(df_arithmetic['word']):
    plt.annotate(txt, (df_arithmetic['x'][i], df_arithmetic['y'][i]))
```

**代码清单 5.29**     Word2vec 嵌入与向量表示（来源：`05_VectorDatabases\30_Embedding\10_word2vec_similarity.py`）

我们对首都和国家进行向量嵌入的输出结果如图 5.13 所示。

![首都和国家的 Word2vec PCA 表示](img/img-f5.13.html)

**图 5.13**     首都和国家的 Word2vec PCA 表示

这些向量总是具有相似的方向。你可以利用这些关系并处理这些向量，如代码清单 5.30 所示。例如，考虑以下等式：

`Paris – France + Germany = ???`

```
#  Paris - France + Germany = Berlin
word_vectors.most_similar(positive = ["paris", "germany"], 
                          negative= ["france"], topn=1)
```

**代码清单 5.30**     Word2vec 代数计算（来源：`05_VectorDatabases\30_Embedding\10_word2vec_similarity.py`）

该等式的结果应为 `Berlin`。

至此，我们可以嵌入单个单词，这很棒，但当我们尝试处理完整句子时，一些问题就出现了。看看这两个句子。它们都包含单词“bank”，但这两个实例的含义完全不同：

*   句子 1：“I need to go to the bank to deposit this check.”（我需要去银行存这张支票。）
*   句子 2："We had a picnic on the bank of the river.”（我们在河岸上野餐。）

因此我们可以得出结论，一个单词的含义取决于它所使用的上下文。为单词“bank”提供单一的嵌入是没有意义的。因此，我们需要找到一种处理完整句子的方法。

### 5.5.3    编码：句子嵌入

句子嵌入模型与单词嵌入模型非常相似。然而，它现在不是处理一个单词并提供其嵌入向量，而是可以将一个完整的句子传递给模型，并获得一个代表整个句子的嵌入向量。之前，我们提到过 BERT 是最具影响力的单词嵌入模型之一。不要被 BERT 存在可以处理句子和完整段落的变体这一事实所迷惑。一个典型的 BERT 序列如图 5.14 所示。

![使用 BERT 进行示例句子分词](img/img-f5.14.html)

**图 5.14**     使用 BERT 进行示例句子分词

我们写一个句子，将其传递给分词器（还不是嵌入模型），然后得到一个分词结果。我们句子中的每个单词都被分词了。此外，句号也被单独分词。但你还可以观察到两个新的标记：`[CLS]` 和 `[SEP]`。`[SEP]` 标记用于分隔每个句子。更有趣的是 `[CLS]` 标记，它是“classification token”（分类标记）或有时是“class token”（类别标记）的缩写。这个特殊标记用于基于 Transformer 的模型，尤其是在 BERT 中。它的目的是聚合来自整个输入序列的信息。`[CLS]` 通常位于输入序列的第一个位置，在实际内容标记之前。这个标记学习编码句子级或段落级的信息。在原始的 BERT 论文中，作者建议使用 `[CLS]` 标记的最终隐藏状态作为句子嵌入。也存在其他方法，但我们只是想让你了解模型如何处理句子的含义。

句子嵌入模型的实际使用相当简单，你很快就会看到。我们将嵌入几个句子，然后检查它们之间的相关性。对应的代码文件是 `05_VectorDatabases\30_Embedding\20_sentence_similarity.py`。

本示例中使用了一个新的包 `sentence_transformers`，如代码清单 5.31 所示。通过这个包，你可以访问许多专注于嵌入完整句子的不同模型。

```
#%% (1) 包
from sentence_transformers import SentenceTransformer
import numpy as np
import seaborn as sns
```

**代码清单 5.31**     句子嵌入：所需包（来源：`05_VectorDatabases\30_Embedding\20_sentence_similarity.py`）

我们将使用一个可以处理多种语言的嵌入模型，并创建该模型的一个实例。所选模型的嵌入大小为 512，因此每个句子都被转换为一个 512 维的向量，如下所示：

```
#%% (2) 加载模型
MODEL = 'sentence-transformers/distiluse-base-multilingual-cased-v1'
model = SentenceTransformer(MODEL)
```

选择了八个示例句子，如代码清单 5.32 所示。你可以自由定义自己的句子。前三个句子彼此非常相似。它们使用不同的词语描述相似的情况，因此含义相似。最后三个句子也是如此。它们实际上是从英语翻译成法语和德语的句子。其他句子则非常不同。

```
# %% (3) 定义句子
sentences = [
    'The cat lounged lazily on the warm windowsill.',
    'A feline relaxed comfortably on the sun-soaked ledge.',
    'The kitty reclined peacefully on the heated window perch.',
    'Quantum mechanics challenges our understanding of reality.',
    'The chef expertly julienned the carrots for the salad.',
    'The vibrant flowers bloomed in the garden.',
    'Las flores vibrantes florecieron en el jardín. ',
    'Die lebhaften Blumen blühten im Garten.'
]
```

**代码清单 5.32**     句子嵌入：示例句子（来源：`05_VectorDatabases\30_Embedding\20_sentence_similarity.py`）

我们通过调用模型的 `encode` 方法并传递我们的句子列表来创建嵌入。检查数据结构总是有帮助的。我们有 8 个句子，之前我们已经知道模型的嵌入大小。因此，我们的嵌入形状为 (8, 512)，如下所示：

```
# %% (4) 获取嵌入
sentence_embeddings = model.encode(sentences)
```

假设我们想要可视化句子之间的相关性。为此，我们将首先计算八个不同句子之间的相关系数，如代码清单 5.33 所示。

```
# %% (5) 计算嵌入向量的线性相关矩阵
sentence_embeddings_corr = np.corrcoef(sentence_embeddings)
import seaborn as sns
# 显示带一位小数的注释
sns.heatmap(sentence_embeddings_corr, annot=True,
            fmt=".1f",
            xticklabels=sentences, 
            yticklabels=sentences)
```

**清单 5.33**     句子嵌入：相关性与可视化（来源：`05_VectorDatabases\30_Embedding\20_sentence_similarity.py`）

我们的结果如图 5.15 所示，是一个 8 × 8 的矩阵，你可以用 Seaborn 进行可视化。

注意图表左上角的高相关系数。这些高值反映了前三个句子的相似性。同样，你可以在图表右下角观察到高相关系数。这三个句子具有完全相同的含义；它们只是用三种不同的语言表述。由于我们应用了一个在不同语言数据集上训练的嵌入模型，它能够理解多种语言。我们可以得出结论：多语言模型不关心语言，只关心含义。其他句子只是为了比较而添加的。它们表明，差异很大的句子的相关系数接近于零。

![句子嵌入相关性（来源：05_VectorDatabases/30_Embedding/20_sentence_similarity.py）](img/img-f5.15.html)

**图 5.15**     句子嵌入相关性（来源：`05_VectorDatabases/30_Embedding/20_sentence_similarity.py`）

### 5.5.4    编码：使用 LangChain 创建嵌入

在第 5.3.4 节中，我们加载了一篇来自维基百科关于人工智能的文章。我们将继续这个示例，并从我们的 `Document` 对象列表中提取文本，以便对每个文本进行嵌入。我们将从扩展 `05_VectorDatabases/30_Embedding/30_wikipedia_embeddings.py` 中一些可用的样板代码开始。

在这段代码中，我们将加载一个额外的类以启用 OpenAI 嵌入的使用。代码的其余部分现在你应该已经熟悉了。加载了关于人工智能的维基百科文章，然后进行分割。

我们将使用 OpenAI 嵌入，为此你需要一个存储在 `.env` 文件中的 OpenAI API 密钥。该文件通过 `load_dotenv()` 加载，如清单 5.34 所示。

```
#%% Packages
from langchain.document_loaders import WikipediaLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.embeddings import OpenAIEmbeddings
from pprint import pprint
from dotenv import load_dotenv, find_dotenv
load_dotenv(find_dotenv(usecwd=True))
```

**清单 5.34**     所需包（来源：`05_VectorDatabases/30_Embedding/30_wikipedia_embeddings.py`）

我们将从维基百科加载一篇关于“人工智能”的文章，如清单 5.35 所示。

```
# %% Load the article
ai_article_title = "Artificial_intelligence"
loader = WikipediaLoader(query=ai_article_title, 
                             load_all_available_meta=True, 
                             doc_content_chars_max=10000, 
                             load_max_docs=1)
doc = loader.load()
```

**清单 5.35**     加载文章（来源：`05_VectorDatabases/30_Embedding/30_wikipedia_embeddings.py`）

`Document` 对象被分割成块，如清单 5.36 所示。你现在应该已经知道这一步了。

```
# %% Create splitter instance
splitter = RecursiveCharacterTextSplitter(chunk_size=1000,
                                            chunk_overlap=200,
                                            separators=["\n\n", "\n"," ", ".", ","])
# %% Apply semantic chunking
chunks = splitter.split_documents(doc)
# %% Number of Chunks
len(chunks)
16
```

**清单 5.36**     创建文本块（来源：`05_VectorDatabases/30_Embedding/30_wikipedia_embeddings.py`）

结果是，我们有 16 个块需要进行嵌入。但首先，我们必须创建一个嵌入类的实例。在这一步，我们可以应用 OpenAI 嵌入模型 `text-embedding-3-small`。虽然“small”这个词不太准确；这个嵌入模型有 1,536 个维度。你也可以使用它的“大哥” `text-embedding-3-large`，它有 3,072 个维度。

```
# %% Create instance of embedding model
embeddings_model = OpenAIEmbeddings(model="text-embedding-3-small")
```

我们不能简单地将文档列表传递给模型。我们将使用 `embed_documents` 方法，它有一个必需参数 `text`。该参数预期是一个字符串列表。因此，你必须从每个块中提取 `page_content` 并将此内容存储在对象 `texts` 中。此对象作为参数传递给嵌入模型以创建嵌入，如下所示：

```
# %% extract the texts from "page_content" attribute of each chunk
texts = [chunk.page_content for chunk in chunks]
# %% create embeddings
embeddings = embeddings_model.embed_documents(texts=texts)
```

太棒了！你可以检查这个对象的长度（16）是否与我们传递给嵌入模型的文本字符串数量相对应，如清单 5.37 所示。因此，对于每个文本，都创建了一个具有 1,536 个维度的嵌入向量。

```
# %% get number of embeddings
len(embeddings)
16
# %% check the dimension of the embeddings
len(embeddings[0])
1536
```
