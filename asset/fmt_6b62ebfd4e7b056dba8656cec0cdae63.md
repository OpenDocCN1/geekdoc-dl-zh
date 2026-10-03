
我们已成功将书籍更新插入到 Pinecone 中，就像之前对 Chroma 数据库所做的那样。在下一节中，我们将探讨如何从数据库中检索数据。

## 5.7 检索数据

在本节中，您将学习如何从向量数据库中检索数据。要详细理解此主题，您需要了解什么是相似性、如何计算相似性以及如何在数据检索中使用它们。让我们开始吧！

### 5.7.1 相似性计算

在从数据库检索数据之前，您必须了解数据库如何查找相关文档。相关文档不一定意味着找到完全匹配。传统结构化数据库总是搜索完全匹配，而向量数据库搜索最相关的文档而非完美匹配。有多种方法可用于查找这些文档。我们将介绍其中两种最重要的方法：

- 余弦相似性
- 最大边际相关性（MMR）

#### 余弦相似性

让我们从余弦相似性开始。请记住：当角度接近零时，余弦值最大。在二维坐标系中，两个指向相同方向的向量内角接近零，因此被认为是相似的。如果两个向量指向完全相反的方向，则被认为是最大不相似。余弦相似性始终是介于 -1 和 +1 之间的值。

如您所知，嵌入空间远大于二维，但相同的概念仍然成立。图 5.16 显示了与用户查询对应的向量（红色）——简化为二维。角度 alpha 衡量查询向量与嵌入 S1 的偏差。类似地，角度 beta 衡量查询向量与嵌入 S5 的偏差。嵌入 S2、S3 和 S5 的角度未显示。

![余弦相似性计算与检索原理](img/img-f5.16.html)

**图 5.16** 余弦相似性计算与检索原理

查找最相关文档的检索过程遵循以下步骤：

1. 计算查询向量与所有嵌入向量之间的角度（及其对应的余弦值）
2. 按降序对嵌入向量进行排序
3. 返回前 k 个结果

在我们的示例中，我们定义了阈值 `top_k = 2`，这意味着只返回两个最接近的文档。

余弦相似性有助于找到最相关的文档，但在某些情况下可能不够。在这些情况下，MMR 可以提供帮助。

#### 最大边际相关性

MMR 旨在最大化文档的相关性和多样性。在哪些情况下多样性很重要？让我们考虑一个使用 MMR 的示例，如图 5.17 所示。

![最大边际相关性示例](img/img-f5.17.html)

**图 5.17** 最大边际相关性示例

假设我们有一个关于纽约市景点的向量数据库。您定义用户查询“纽约市的主要景点有哪些？”并检索最相关的文档。作为相似性度量，您选择余弦相似性，最终得到前 3 个结果，其中两个是摩天大楼。这个结果可能代表最相似的结果，但您不想参观两个摩天大楼。纽约有如此多样化的景点。因此，我们需要一种基于相似性和多样性提供结果的度量。MMR 来拯救！基于 MMR，您检索到一个地标，还有一个公园和一个文化区。

这种计算如何工作？在 MMR 中，您可以访问一个超参数 λ，这是一个介于 0 和 1 之间的权重参数。值 0 仅返回相关结果，1 返回最多样化的结果。作为起点，您可以选择 λ = 0.5 以在相关性和多样性之间取得良好平衡。

### 5.7.2 编码：从 Chroma 数据库检索数据

让我们扩展上一节创建的数据库。您可以运行此文件中的代码：`05_VectorDatabases/50_RetrieveData/10_chromadb_retrieval.py`。

此脚本需要加载的相关包是 `Chroma` 作为向量存储和 `HuggingFaceEndpointEmbeddings` 用于嵌入，如代码清单 5.44 所示。

#### 包

```python
#%%
packages
from langchain.vectorstores import Chroma
import os
from pprint import pprint
from langchain_huggingface import HuggingFaceEndpointEmbeddings
```

**清单 5.44** 从 Chroma 数据库中检索数据：包（来源：`05_VectorDatabases/50_RetrieveData/10_chromadb_retrieval.py`）

在父目录中，我们创建了存储向量数据库的文件夹 `db`。用户查询需要被嵌入。为此功能，我们创建一个嵌入函数的实例，如清单 5.45 所示。一个关键步骤是使用与创建书籍嵌入时相同的嵌入模型。创建一个向量数据库的实例，该实例链接到持久化存储和嵌入模型。

#### 连接设置

```python
# %% 设置数据库连接
# 获取当前工作目录
file_path = os.path.abspath(__file__)
current_dir = os.path.dirname(file_path)
parent_dir = os.path.dirname(current_dir)
chroma_dir = os.path.join(parent_dir, "db")
# 向上一级目录
parent_dir = os.path.dirname(current_dir)
# 设置嵌入函数
embedding_function = HuggingFaceEndpointEmbeddings(
    model="sentence-transformers/all-MiniLM-L6-v2")
# 连接到数据库
db = Chroma(persist_directory=chroma_dir,
            embedding_function=embedding_function)
```

**清单 5.45** 从 Chroma 数据库中检索数据：连接设置（来源：`05_VectorDatabases/50_RetrieveData/10_chromadb_retrieval.py`）

清单 5.46 展示了如何找到最相关的文本块，现在这变得难以置信地简单。你只需要创建一个检索器，它是提供 `invoke` 方法的端点，你稍后将使用该方法。

#### 检索

```python
retriever = db.as_retriever()
# %% 查找信息
# query = "Who is the sidekick of Sherlock Holmes in the book?"

# # 主题搜索
# query = "Find passages that describe the moor or its atmosphere."

# # 情感
# query = "Which chapters or passages convey a sense of fear or suspense?"

# # 对话分析
# query = "Identify all conversations between Sherlock Holmes and Dr. Watson."
```

**清单 5.46** 从 Chroma 数据库中检索数据：检索（来源：`05_VectorDatabases/50_RetrieveData/10_chromadb_retrieval.py`）

我们可以将用户查询传递给这个 `invoke` 方法。在代码块中，你可以找到多个查询。你可以取消注释你想运行的查询。如清单 5.47 所示，我们想询问关于猎犬的信息，并将返回的文档存储在 `most_similar_docs` 中，这又是一个 `Document` 对象的列表。

#### 最相似文档

```python
# 角色
query = "How does the hound look like?"
most_similar_docs = retriever.invoke(query)
# %%
pprint(most_similar_docs[0].page_content)
```

**清单 5.47** 从 Chroma 数据库中检索数据：最相似文档（来源：`05_VectorDatabases/50_RetrieveData/10_chromadb_retrieval.py`）

这个实现很快，我们使用了搜索类型（默认：“similarity”）和返回文档数量（默认：4）的默认值运行了它。但是相似度是如何计算的呢？我们接下来将探讨这个主题。

### 5.7.3 编码：从 Pinecone 检索数据

我们将扩展第 5.6.3 节中描述的示例，并从我们的 Pinecone 索引中检索数据。如果你没有运行该部分的代码，请先按照那些步骤操作。你可以在 `05_VectorDatabases/50_RetrieveData/20_pinecone_retrieval.py` 中找到脚本。

我们将导入相关包，并确保我们的工作文件夹中有包含 `PINECONE_API_KEY` 的环境文件 `.env`，如清单 5.48 所示。

#### 所需包

```python
#%%
packages
from pinecone import Pinecone
from dotenv import load_dotenv
load_dotenv(".env")
from langchain_huggingface import HuggingFaceEndpointEmbeddings
import os
```

**清单 5.48** Pinecone 检索：所需包（来源：`05_VectorDatabases/50_RetrieveData/20_pinecone_retrieval.py`）

创建一个 Pinecone 实例，一个索引实例指向我们之前创建的“sherlock”索引，如下所示：

#### 连接到 Pinecone 实例

```python
#%%
连接到 Pinecone 实例
pc = Pinecone(api_key=os.getenv("PINECONE_API_KEY"))
index_name = "sherlock"
index = pc.Index(name=index_name)
```

我们需要嵌入 `user_query`，因为在查询过程中，我们将传递嵌入向量。确保你使用与数据存储过程中相同的嵌入模型。让我们找出数据库对问题“猎犬长什么样？”的回应，如清单 5.49 所示。

#### 嵌入

```python
#%%
嵌入模型
embedding_model = HuggingFaceEndpointEmbeddings(model="sentence-transformers/all-MiniLM-L6-v2")
#%%
嵌入用户查询
user_query = "What does the hound look like?"
query_embedding = embedding_model.embed_query(user_query)
```

**清单 5.49** Pinecone 检索：嵌入（来源：`05_VectorDatabases/50_RetrieveData/20_pinecone_retrieval.py`）

对象 `query_embedding` 是一个包含 384 个元素的数值向量。

我们可以通过调用 `index.query()` 方法来搜索最相似的文档。作为参数，传递嵌入向量。此外，我们希望通过将参数 `top_k` 设置为 2 来将结果限制为前 2 个最相关的文档。由于文本存储在元数据中，我们必须将参数 `include_metadata` 设置为 true，如下所示：

#### 搜索相似文档

```python
#%%
搜索相似文档
res = index.query(vector=query_embedding, top_k=2, include_metadata=True)
```

结果对象 `res` 包含键 `"matches"`：

```python
res["matches"]
```

这个对象是一个字典列表，包含键 `id`、`metadata`、`score` 和 `values`。我们感兴趣的是元数据，特别是存储在元数据中的文本。使用以下代码，我们可以打印所有文本：

```python
for match in res['matches']:
    print(match['metadata']['text'])
    print("---------------")
```

数据库根据用户查询返回最相关的文档，如清单 5.50 所示。

## 5.8 综合项目

在本节中，我们将整合本章所学的所有知识，并将其融入一个大型项目。首先，我们将向你展示我们将要开发的内容。

图 5.18 展示了我们最终应用的界面，其中你可以看到用户查询 3、结果 2 和筛选器 1 的独立区域。在这个应用中，你可以描述一部电影的情节，并获得以良好格式输出的最相似电影。然而，在开发任何应用之前，一个重要的步骤是思考你想要包含的需求和功能。

![我们电影应用的示例输出](img/img-f5.18.html)

**图 5.18** 我们电影应用的示例输出

我们将逐步构建它，首先讨论我们应用的功能。然后，我们将对将要使用的数据集有所了解。接下来是数据预处理和向量数据库的准备工作。最后，我们将基于业务逻辑开发应用前端。让我们从讨论功能开始。

### 5.8.1 功能

即使是最复杂的应用也遵循基本的输入-处理-输出模型。因此，功能可以结构化为不同的组，例如“输入组件”、“输出组件”和“数据处理”，如下所示：

- 输入组件
  - 用户可以在输入字段中添加电影描述，该字段随后会在向量数据库中搜索最能代表该描述的电影。此外，数据会根据一些筛选器进行缩减。
  - 一个筛选器根据 IMDB 评分排除“差”电影。使用滑块来定义最低评分。
  - 此外，可以在下拉菜单中选择电影的类型。结果影片应根据所选类型进行筛选。
- 数据处理
  - 电影数据被处理并存储在向量数据库中。
  - 具体来说，标题、海报、类型和 IMDB 评分作为元数据存储。
  - 情节被嵌入并与文本一起存储在数据库中。
  - 根据用户查询和筛选器获取最相似的电影。
  - 如果找到多个相同的电影，则应只返回唯一的集合。
- 输出组件
  - 应展示三部最相似的电影。
  - 电影标题应以粗体显示。
  - 如果有海报 URL，应在屏幕上显示海报。
  - 类型、IMDB 评分和相似度分数显示在海报下方。

通常，一个好的方法是在创建应用之前先处理数据。我们将遵循这个建议，接下来准备我们的数据库。

### 5.8.2 数据集

我们的工作将基于来自 Hugging Face 的数据集：`MongoDB/embedded_movies`（[`huggingface.co/datasets/MongoDB/embedded_movies`](https://huggingface.co/datasets/MongoDB/embedded_movies)）。该数据集根据 Apache 2.0 许可证授权（[`huggingface.co/datasets/choosealicense/licenses/blob/main/markdown/apache-2.0.md`](https://huggingface.co/datasets/choosealicense/licenses/blob/main/markdown/apache-2.0.md)）。

此数据集包含电影的详细信息，包括其类型。数据集包含情节、最能描述电影的类型以及许多其他特征的信息。我们将使用几个属性，方式如下：

- `fullplot`（将作为“文档”；用作嵌入）
- `title`（元数据；作为结果显示）
- `genres`（元数据；用于筛选）
- `imdb_rating`（元数据；用于筛选）
- `poster`（元数据；作为结果显示）

此时，我们已经了解了关于数据集所需的一切，可以继续进行数据库的准备工作。

### 5.8.3 准备向量数据库

好的，让我们开始编码。你可以在 `05_VectorDatabases/90_CapstoneProject/10_data_prep.py` 中找到完整的脚本。

像之前一样，我们将加载相关的包。为了使用 Hugging Face 数据集，我们将使用 `datasets` 包和 `load_dataset` 函数，如清单 5.51 所示。

```python
#%% packages

import os

from datasets import load_dataset

from langchain.text_splitter import RecursiveCharacterTextSplitter

from langchain_huggingface import HuggingFaceEndpointEmbeddings 

from langchain_chroma import Chroma

from langchain.schema import Document 
```

**清单 5.51** 综合项目：所需包（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

让我们将数据集加载到 Python 中。我们只需要用数据集名称调用 `load_dataset`，如清单 5.52 所示。

```python
#%% load dataset

dataset = load_dataset("MongoDB/embedded_movies", split="train")

# license: https://huggingface.co/datasets/choosealicense/licenses/blob/main/markdown/apache-2.0.md 
```

**清单 5.52** 综合项目：数据加载（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

让我们熟悉一下数据集，并确定数据集中包含多少部电影，如下所示：

```python
#%% number of films in the dataset

len(dataset)

1500 
```

我们有相当多的电影可供使用，但现在我们需要找出哪些键是可用的，如清单 5.53 所示。
