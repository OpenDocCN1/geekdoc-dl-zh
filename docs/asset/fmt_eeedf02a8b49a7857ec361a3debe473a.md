
# 分析书籍描述与回答时事问题

## 40. 分析书籍描述

在本教程中，我们将重新审视在教程 39 中构建的书籍向量数据库。我们的重点是查看不同书籍描述嵌入向量之间的空间关系。通过这个练习，我们旨在揭示数据集中固有的结构和关系，这可能会为我们提供关于它们所处语义空间的深刻线索。利用 SK Learn 和 Seaborn 等库，我们将进行系统分析，以可视化和解释嵌入向量之间的距离。本教程包含以下步骤：

1. 导入模块
2. 加载 Annoy 数据库（100 本书）
3. 创建每本书之间距离的矩阵（100x100）
4. 绘制每本书平均距离的直方图
5. 找出平均距离最大的三本书
6. 打印出这三本书的标题

### 步骤 1，导入模块

在进行分析之前，确保我们拥有所有必要的库和模块至关重要。相关代码如下：

```
"""
! pip install matplotlib
! pip install seaborn
"""
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import random
import datasets
from sklearn.manifold import TSNE
from pandas.plotting import parallel_coordinates
from annoy import AnnoyIndex
```

注释提醒我们应安装 Seaborn 和 Matplotlib。这些是除*配方 39*中使用的包之外的额外依赖。Python 代码导入了用于聚类和绘图的必要模块。

### 步骤 2，加载 Annoy 数据库（100 本书）

在准备好必要的模块后，我们重新加载包含 100 本书描述嵌入向量的 Annoy 数据库。此步骤重新建立了与嵌入向量的连接，使我们能够进行进一步分析：

```
DIM = 1536  # 参见配方 39
u = AnnoyIndex(DIMENSION, 'angular')
u.load('data/books.ann')
```

在此阶段，包含 100 本书嵌入向量的数据库已加载并准备好进行分析。Annoy 能够高效处理大型向量空间，从而快速访问书籍描述的嵌入向量。然而，令人烦恼的是，`Annoy`本身并不在其索引文件中存储元数据，例如向量的维度（`DIM`）。这里，我们利用了在上方*配方 40*中对数据生成代码的了解，来确定向量长度为 1536。

### 步骤 3，创建距离矩阵

接下来，我们计算每本书嵌入向量之间的成对距离。此过程生成一个*100x100*的距离矩阵，其中每个元素代表向量空间中两本书之间的距离。距离矩阵有助于量化书籍基于其向量表示的相似或相异程度。在以下代码片段中，我们通过迭代调用 Annoy 的`get_item_vector()`和`get_distance()`方法来执行这些计算：

```
dist_matrix = np.ndarray(shape=(BATCH_SIZE,BATCH_SIZE))
features = pd.DataFrame(columns=range(DIMENSION))
for i in range(BATCH_SIZE):
    features.loc[i] = u.get_item_vector(i)
    for j in range(BATCH_SIZE):
        dist_matrix[i,j] = u.get_distance(i,j)
dist_df = pd.DataFrame(dist_matrix)
dist_df.shape
```

创建了形状为`(100,100)`的距离矩阵，其中每个条目代表两本书之间的距离。此矩阵对于理解书籍在内容方面的关系至关重要。书籍之间的平均距离将在下一步中计算。

### 步骤 4，绘制直方图

距离矩阵准备就绪后，我们使用直方图可视化每本书的平均距离分布：

```
mean_dist = dist_df.mask(dist_df==0).mean()
mean_dist.hist()
```

此步骤使我们能够观察书籍描述在向量空间中的分散或聚集程度。通过绘制直方图，我们可以轻松识别距离范围并发现潜在的异常值。

*图 7.1* 可视化了每本书的平均距离分布。它展示了这些距离的分布情况，让我们对数据库`data/books.ann`中书籍的多样性或相似性有了概念。

![图 7.1：距离矩阵直方图](img/056cfd40d338ab2d7367a8ae8e2388fc_267_0.png)

### 步骤 5，找出异常值

进一步观察，我们现在确定平均而言与其他书籍距离最远的三本书。这些异常值可能代表我们藏书中独特或不同的主题。

使用`mean_dist[mean_dist > 0.75]`我们得到：

```
35    0.763399
68    0.779656
95    0.782725
dtype: float64
```

### 步骤 6，打印出异常值的书名

最后，我们重新加载书籍数据集，并检索被识别为异常值的三本书的书名。了解这些书的不同之处，可以作为进一步分析或与数据集中其他书籍进行比较的起点：

```
dataset = datasets.load_dataset(
    'Skelebor/book_titles_and_descriptions_en_clean',
    split=f'train[0:{BATCH_SIZE}]'
)
for i in mean_dist[mean_dist > 0.75].index:
    t = dataset[i]['title']
    print(i,t)
```

打印出三本异常值的书名，让我们深入了解在内容或风格上与其他书籍截然不同的特定书籍。这些书名可能反映了独特的主题或话题，导致它们在向量空间中占据独特的位置。

**35 Victorian Exterior Decoration: How to Paint Your Nineteenth-Century American House Historically**

**68 DIY Rustic Modern Metal Crafts: 35 Creative Upcycling Ideas for Galvanized Metal**

**95 Those Colossal Cats**

### 总结

通过分析书籍描述之间的语义距离，我们深入了解了数据集中书籍的相似性或多样性。此练习帮助我们识别了异常值——那些在主题或叙事风格上独特的书籍。理解嵌入向量之间的关系，可以成为探索大型数据集隐藏动态的宝贵工具，使我们能够发现数据中的独特内容和趋势。计算距离和可视化结果的能力，为分析各种应用中的向量表示提供了一个强大的框架。

## 41. 回答时事问题

在本配方中，我们解决 GPT 模型的一个常见局限性：由于知识截止日期而无法提供实时答案。

在撰写本文时，ChatGPT 的训练知识更新至 2023 年 10 月，但通过网络访问，它可以实时检索最新信息来补充这一点。

2024 年诺贝尔文学奖由瑞典学院于 2024 年 10 月 10 日公布，并于 2024 年 12 月 10 日颁奖。由于这发生在训练截止日期之后，ChatGPT 无法直接从其训练数据中回答*谁获得了 2024 年诺贝尔文学奖？*。但是，如果启用了网络访问，它可以查找该信息。

本配方将使用 Python 代码模拟 ChatGPT 的网络查找。我们将提供一个相关的外部语料库，并设置它，以便我们可以使用 OpenAI API 来回答问题。

本配方的关键步骤是：

- 请求被拒绝，因为它被认为是高风险的

```
)
    return df
df = get_nobel(cat="phy")
df.head()[['year', 'name']]
```

该 API 返回一个包含 1900 年至 2024 年诺贝尔物理学奖得主信息的数据集，包括他们的姓名和获奖年份。数据集被加载到一个`DataFrame`中以进行进一步处理。`df`的一个示例切片如*表 7.1*所示：

| 年份 | 姓名 |
|---|---|
| 1901 | 威廉·康拉德·伦琴 |
| 1902 | 亨德里克·A·洛伦兹 |
| 1902 | 彼得·塞曼 |
| 1903 | 亨利·贝克勒尔 |
| 1903 | 皮埃尔·居里 |

**表 7.1**：*诺贝尔物理学奖得主*

此数据集将用于上下文查询和向量嵌入。

### 步骤 3，分词

此步骤中的代码通过分词和清理诺贝尔奖获奖理由的描述来准备文本数据。它采用移除停用词和词形还原等技术来标准化文本，以便进行嵌入。

```
'''
!pip install nltk
'''

from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
from nltk.stem import WordNetLemmatizer
from nltk import download as nltk_download
nltk_download('punkt_tab')
def tokenize(text):
    lemmatizer = WordNetLemmatizer()
    tokens = [
        lemmatizer.lemmatize(t) # 对单词进行词形还原
        for t in word_tokenize(text.lower()) # 创建分词
        if t not in stopwords.words('english')
        and t.isalpha() # 移除数字
    ]
    return tokens
```

`df["keywords"] = df.motivation.apply(tokenize)`

分词为每个获奖理由描述生成一个清理后的关键词列表。这种标准化格式确保了嵌入能够准确地表示获奖理由的语义内容。

创建了一个`DataFrame`列`keywords`，其中包含来自诺贝尔奖获奖理由的分词和清理后的文本。一个示例字段是：

**['recognition', 'extraordinary', 'service', 'rendered', 'discovery', 'remarkable' ....]**

### 步骤 4，向量化

在此步骤中，使用 OpenAI 的嵌入模型（`text-embedding-ada-002`）将清理后的文本数据进行嵌入。这些嵌入被存储起来，以便后续用于构建向量数据库进行相似性比较。

```
from annoy import AnnoyIndex
import openai
from ipython_secrets import get_secret
openai.api_key = get_secret('OPENAI_API_KEY')

response = openai.embeddings.create(
    input=list(df.keywords.str.join(' ')),
    model='text-embedding-ada-002'
)
dim = len(response.data[0].embedding)
u = AnnoyIndex(dim, 'angular')
for i,v in enumerate(response.data):
    u.add_item(i, v.embedding)
u.build(10) # 10棵树
```

这些嵌入捕获了文本的语义含义。这些数据被存储在向量数据库中，以便于后续步骤。

### 步骤 5，获取测试数据

此步骤中的代码查询由嵌入构建的向量数据库，以找到与 2024 年诺贝尔物理学奖最相似的获奖理由。它利用 Annoy 库进行高效的最近邻搜索。

```
for i,row in df.query('year == 2024').iterrows():
    nn = t.get_nns_by_item(i, 10)
    break
df.iloc[nn][['name','year']]
```

Annoy 数据库返回与 2024 年诺贝尔物理学奖最相似的前 10 个项目。最接近的结果提供了对具有相似获奖理由或成就的先前奖项的见解。数据集的一个子集显示在*表 7.2*中，展示了与 2024 年首位获奖者约翰·霍普菲尔德最相似的诺贝尔奖得主的姓名和年份。请注意，第一个是项目本身，第二个是 2024 年的联合获奖者。

| 姓名 | 年份 |
|---|---|
| 约翰·J·霍普菲尔德 | 2024 |
| 杰弗里·辛顿 | 2024 |
| 伯顿·里克特 | 1976 |
| 丁肇中 | 1976 |
| 弗朗索瓦·恩格勒 | 2013 |
| 彼得·希格斯 | 2013 |
| 里卡多·贾科尼 | 2002 |
| 小柴昌俊 | 2002 |
| 费利克斯·布洛赫 | 1952 |
| 雷蒙德·戴维斯 | 2002 |

**表 7.2**：2024 年诺贝尔物理学奖得主的最近邻

### 步骤 6，基于上下文回答问题

此步骤展示了一种替代分析方法，即为 GPT 提供上下文。它根据从 API 调用分词数据得出的历史背景来构建对用户查询的回答。

```
df['sentence'] = df.name + " " + df.category + " " + df.year.astype(str) + " " + df.keywords.str.join(' ')
context = "\n".join(df.query("year > 2000").sentence)
# 向OpenAI API发送请求（> v1.0.0）
response = openai.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system", "content": f"仅基于此上下文回答问题：{context}"},
        {"role": "user", "content": "哪个之前的诺贝尔物理学奖与2024年获奖者最相似？"},
    ]
)
answer = response.choices[0].message.content
display(Markdown(f'> {answer}'))
```

系统通过结合基于嵌入的上下文和 GPT 生成的语言建模来生成对用户查询的响应。这种混合方法确保了答案基于最新数据，同时保持了 GPT 的对话连贯性。提供了一个自然语言响应，其中引用了具体的诺贝尔奖数据：

> 与 2024 年约翰·J·霍普菲尔德和杰弗里·辛顿因实现机器学习人工神经网络的基础性发现和发明而获奖最相似的之前的诺贝尔物理学奖，可能是 2012 年由塞尔日·阿罗什和大卫·J·温兰德因实现测量和操控单个量子系统的实验方法而共享的奖项。这两个奖项都认可了在实验方法及其在理解复杂系统（无论是量子领域还是人工智能和机器学习领域）应用方面的开创性进展。

生成的答案将数据集的洞察与 GPT 的语言能力相结合。

### 总结

我们创建了一个用于回答关于诺贝尔奖得主查询的流程。它展示了预训练模型和自定义数据库如何协同工作，以提供上下文丰富且基于数据的响应。然而，从实验中得出几个关键观察：

基于 Annoy 的向量搜索对于相同的查询始终返回相同的结果。这种行为强调了基于嵌入的相似性搜索的可靠性和确定性。通过利用预计算的嵌入，系统确保了结果可重现、基于数据语料库，并且不受随机过程的影响。
