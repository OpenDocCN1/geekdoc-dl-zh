
## 自洽性 CoT

使用此技术，创建多个响应，并从中选择最一致的答案以提高可靠性。

## 自我反馈

自我反馈允许模型批评和修订其自身的输出，促进自我纠正和迭代改进。

每种技术在塑造输出方面都具有独特的优势，从增强逻辑连贯性到培养响应的一致性。

本章强调，掌握提示工程不仅在于设计有效的输入，还在于通过创造性的实验和迭代来理解模型行为的细微差别。

# 5 向量数据库

“你能开那玩意儿吗？” “还不能”

——《黑客帝国》中的崔妮蒂和尼奥

也许你记得这个场景——它给许多人留下了持久的印象。在科幻电影《黑客帝国》的主角尼奥和崔妮蒂对话之后，关于驾驶直升机的知识被加载到她的大脑中。在电影中，这是可能的，因为他们处于一个计算机模拟的世界中。如果我们能在现实生活中做到这一点，岂不是很酷？

实际上，我们可以，但不是（目前）加载到人脑中——而是加载到计算机中，正如你将在本章中学到的那样。这种技术被称为向量数据库，它使你能够在几秒钟内教会计算机海量的知识，例如整本书。

在本章中，你将逐步学习如何使用向量数据库，包括执行以下任务：

- 解释什么是向量数据库
- 从多种来源加载数据
- 理解如何将数据分割成更小的块
- 将人类可读的文本转换为计算机可读的向量
- 将数据存储在向量数据库中
- 从向量数据库中提取数据

首先，在深入探讨地面的细节之前，让我们先从“直升机”上获得全貌。

## 5.1 引言

让我们从什么是向量数据库以及为什么你可能首先需要它开始。也许你了解像 SQL 或 PostgreSQL 这样的数据库。为什么我们不能直接使用这些数据库？这些数据库在存储和检索结构化数据方面非常强大，例如具有明确定义列和行的表格。但这并不能反映你在互联网上可能遇到的各种格式，如图 5.1 所示。你会发现文本数据，还有图像、音频文件或视频。所有这些不同的格式都应该以类似的方式处理，并在同一个数据库中处理。

因此，现有数据库无法高效地处理所有这些不同类型的数据。需要一些新的东西来处理各种信息。这种新范式被称为向量数据库。

![非结构化和结构化数据](img/img-f5.1.html)

**图 5.1** 非结构化和结构化数据

为什么这种新的数据库类型被称为向量数据库？嗯，因为所有数据类型都可以表示为向量。回想一下数学课：向量只是你画在坐标系中的一条带箭头的线。那时，你必须画这些线，它们可以用两个数字来表示。

图 5.2 中显示了一个简单的例子。这个虚构的图表显示了生物，以及它们在二维图表中的位置，该图表代表了腿的数量和体型。通过以这种方式表示信息，我们了解了世界和词语的语义含义，例如，猫和狗在这两个属性上非常相似。

![示例向量空间](img/img-f5.2.html)

**图 5.2** 示例向量空间

作为人类，我们可以想象二维空间中的一个点，就像本示例中展示的那样，或者三维空间。只需想象我们在该图中添加第三个维度，比如智能。但我们无法想象 1536 维或 3072 维的空间。计算机可以，这很有帮助，因为词语、图像、声音或任何其他类型信息的语义含义都可以在高维空间中表示。在此背景下，关键方面是相似的概念比差异很大的概念在空间中位置更接近。在我们的示例中，请注意，根据我们选择的属性，猫和狗，或者蛇和蜗牛是可比较的。随着每个额外维度的增加，计算机算法能更好地理解词语的含义。

我们使用英语或德语等语言来交流和阐明概念。计算机不直接使用我们的语言，而是使用其数值等价物，即所谓的嵌入向量。

在我们的示例中，对于计算机算法，狗由`[4, 1]`定义，猫由`[4, 0.5]`定义，人类由`[4, 2]`定义。一个映射示例如表 5.1 所示。

| 人类概念 | 计算机等价物/嵌入向量 |
| --- | --- |
| 狗 | `[4, 1]` |
| 猫 | `[4, 0.5]` |
| 人类 | `[4, 2]` |
| 大象 | `[4, 3]` |
| 蛇 | `[0, 0.5]` |
| 蜗牛 | `[0, 0.1]` |

**表 5.1** 人类概念及其计算机等价物

将人类文本转换为向量的过程称为嵌入，这是一个数据摄入步骤。我们将在接下来的内容中更详细地介绍数据摄入过程。

## 5.2 数据摄入过程

让我们从数据如何摄入向量数据库的高层概述开始。每当您想向向量数据库添加数据时，都会遇到这些步骤：

- 数据加载
- 数据分块
- 嵌入
- 存储

您总是从数据源开始。我们已经提到了许多数据类型选项——通常，任何基于文本的源都可以使用，如 Markdown 文件、Word 文档或原始文本文件。但您也可以使用更特定的数据类型，例如您想从中提取转录文本的 YouTube 视频，或维基百科文章。选项几乎是无穷无尽的。幸运的是，贡献特定数据处理程序的用户社区也很庞大，因此只需一行代码就可以开箱即用地使用数百种不同的源。因此，您始终拥有一致的数据加载方法。这种一致性很重要，因为存在许多不同的数据源，而您希望以一致的方式导入数据。结果，您将获得导入为长字符串的数据。

这个长文本字符串必须被分割成更小的部分，因为最终，我们想在干草堆中找到针。基于一些用户输入，我们希望访问与用户输入最相关的特定信息片段，而不是完整的信息干草堆。因此，您必须将文本分割成更小、更易于管理的部分，这个过程称为分块。此时，我们得到了一个文本文档列表。

如前所述，这些文本文档对人类来说是可理解的，但对计算机则不然。您必须将此信息转换为计算机可理解的格式，这个过程称为嵌入。对于每个文本，您将有一个对应的向量来表示该文本的语义含义。

我们已经到达数据摄入的最后阶段，现在可以将这些向量（文本/数字对）存储到我们的向量数据库中。完整的数据摄入管道如图 5.3 所示。

![数据摄入管道](img/img-f5.3.html)

**图 5.3** 数据摄入管道

## 5.3 加载文档

摄入管道的第一部分始终是从各种不同的数据源加载文档。这些源可以代表基于文本的输入，如 Markdown 文档、Microsoft Word 文档、JavaScript 对象表示法（JSON）对象或原始文本文件。但数据源可以更加多样化，如 WhatsApp 聊天记录、天气数据、新闻文章等等。

要了解可用的不同格式，请参阅 LangChain 文档页面：[`python.langchain.com/api_reference/community/document_loaders.html`](https://python.langchain.com/api_reference/community/document_loaders.html)。

在本节中，我们将从数据加载的高层概述开始。然后，您将实现加载单个文本文件以及多个文本文件。您还将有机会在一些练习中实践和应用您的知识，首先加载多个维基百科文章，然后从古腾堡计划加载一本完整的书。

### 5.3.1 高层概述

在此过程的开始，您将有一个或多个文件。这些文件由`DataLoader`类处理。对于许多不同的文件类型，都有可用的`DataLoader`。`DataLoader`通过简化流程来提供帮助，因为任何`DataLoader`的输出都是相同的。您将获得一个 Python 列表，其中包含 LangChain `Document`对象。此过程如图 5.4 所示。

![LangChain DataLoader 过程](img/img-f5.4.html)

**图 5.4** LangChain DataLoader 过程

LangChain `Document`对象是文本数据及其相关元数据的容器。`Document`对象有两个主要属性，如下所示：

- `page_content`包含实际的文本数据。
- `metadata`是一个字典，可以存储有关文档的附加信息，例如来源、作者、创建日期等。

### 5.3.2 编码：加载单个文本文件

在第一个示例中，我们将使用古腾堡计划提供的一本福尔摩斯书。您可以在子文件夹`05_VectorDatabases/data`中找到此文件。我们将处理以`.txt`文件形式提供的书籍。像福尔摩斯一样，我们将在信息干草堆中寻找针。

首先加载单个文件，如下所示：

1. 在导入数据之前，我们需要加载一些包。为了处理文件位置和操作系统，我们必须导入`os`包。为了导入我们的文本，我们将使用存储在子模块`langchain.document_loaders`中的`TextLoader`类。
2. 我们必须定义要导入的书籍文件的文件路径链接。该文件位于文件夹`05_VectorDatabases`的顶级目录中。我们可以通过提取当前工作目录`current_dir`来获取父目录`parent_dir`，从而创建此链接。现在，文件路径通过将父目录与目录`data`和我们要导入的书籍文件堆叠在一起来连接。
3. 现在，我们可以开始将文件加载到一个可供进一步操作的对象中。首先，创建一个 `TextLoader` 的实例。在实例化过程中，需要传递 `file_path` 参数。这个参数至关重要。要导入数据，还必须定义文本编码。文本编码是将人类可读的字符转换为计算机可以存储、传输和理解的特定格式的过程，使用像 ASCII 或 UTF-8 这样的标准化系统将文本表示为二进制数据。在这个例子中，我们选择 `encoding` 为 `utf-8`。对象 `text_loader` 有一个 `load()` 方法，我们随后调用它。此时，数据加载就完成了。
4. 导入完成，让我们退一步看看我们实际做了什么。对象 `doc` 代表一个 `Document` 类型的列表。我们只导入了一个文件，所以只有一个索引为 0 的元素。这个元素有两个属性：`metadata` 和 `page_content`。元数据指的是来源，在我们的例子中，就是文件路径。页面内容指的是我们导入的文档的实际文本。

完整的脚本 `05_VectorDatabases\10_DataLoader\10_single_text_file.py` 展示了从单个文件加载数据的过程，如 代码清单 5.1 所示。

```python
#%% (1) Packages
import os
from langchain.document_loaders import TextLoader

#%% (2) File Handling
# Get the current working directory
file_path = os.path.abspath(__file__)
current_dir = os.path.dirname(file_path)

# Go up one directory level
parent_dir = os.path.dirname(current_dir)

file_path = os.path.join(parent_dir, "data","HoundOfBaskerville.txt")
file_path

#%% (3) Load a single document
text_loader = TextLoader(file_path=file_path, encoding="utf-8")
doc = text_loader.load()

#%% (4) Understand the document
# Metadata
doc[0].metadata

# %% Page content
doc[0].page_content 
```

**代码清单 5.1** 数据加载：单个文件（来源：`05_VectorDatabases\10_DataLoader\10_single_text_file.py`）

太棒了！我们已经成功地将单个文件加载到 Python 中，并且是以 LangChain 特定的格式，这将为后续步骤做好准备。不过，在进入下一步之前，让我们看看如何加载多个文本文件。

### 5.3.3 编码：加载多个文本文件

通常，你处理的不会是单个文件，而是许多相同文件类型的文件。理想情况下，你可以在一个过程中导入所有这些文件。在我们的例子中，我们想要导入存储在文件夹 `05_VectorDatabases/data` 中的所有文本文件。

我们必须导入 `DirectoryLoader`，它允许我们遍历文件夹中的文件，如下所示：

```python
#%% (1) Packages
import os
from langchain.document_loaders import TextLoader, DirectoryLoader
from pprint import pprint 
```

包含文件的文件夹路径是通过相对文件位置定义的。如果你按照 代码清单 5.2 所示进行设置，你将具有灵活性，因为 `current_directory` 是从文件路径中提取的。

```python
#%% (2) Path Handling
# Get the current working directory
file_path = os.path.abspath(__file__)
current_dir = os.path.dirname(file_path)

# Go up one directory level
parent_dir = os.path.dirname(current_dir)
text_files_path = os.path.join(parent_dir, "data") 
```

**代码清单 5.2** 路径处理（来源：`05_VectorDatabases\10_DataLoader\20_multiple_text_files.py`）

文件夹中的所有文件都在一个过程中加载。应用 `DirectoryLoader` 并消耗指向文件的 `path`。使用 `glob` 参数确保只选择特定的文件。在我们的例子中，只考虑文本文件。`loader_cls` 定义了应用于文件的加载器。我们使用 `TextLoader`，如 第 5.3.2 节 中所定义。最后，我们需要定义 `encoding`。我们之前在 `TextLoader` 类中定义了编码，但希望在这里也这样做。我们可以将其作为 `loader_kwargs` 传递。

Kwargs（“keyword arguments”的缩写）是 Python 中向函数传递可变数量命名参数的惯例。这些参数必须以字典形式传递。

代码清单 5.3 展示了如何设置一个 `DirectoryLoader`，以遍历文件夹中的所有文件。

```python
#%% (3) load all files in a directory
dir_loader = DirectoryLoader(path=text_files_path,
                             glob="**/*.txt", 
                             loader_cls=TextLoader, 
                             loader_kwargs={'encoding': 'utf-8'} )
docs = dir_loader.load()
docs

[Document(metadata={'source': '…', page_content='…'},
 Document(metadata={'source': '…', page_content='…'},
 Document(metadata={'source': '…', page_content='…'}] 
```

**代码清单 5.3** 目录加载器（来源：`05_VectorDatabases\10_DataLoader\20_multiple_text_files.py`）

### 5.3.4 练习：加载多篇维基百科文章

现在，让我们开始实践。如 代码清单 5.4 所示，我们有多篇关于人工智能、通用人工智能（AGI）和超级人工智能（ASI）的文章 URL。最终，你希望得到一个与这些 URL 对应的 LangChain `Documents` 列表。

```python
#%% (1) Packages

#%% Articles to load
articles = [
    {'title': 'Artificial Intelligence',
     'query': 'https://en.wikipedia.org/wiki/Artificial_intelligence'},
    {'title': 'Artificial General Intelligence',
     'query': 'https://en.wikipedia.org/wiki/Artificial_general_intelligence'},
    {'title': 'Superintelligence',
        'url': 'https://en.wikipedia.org/wiki/Superintelligence'},
]

# %% (2) Load articles 
```

**代码清单 5.4** 数据加载练习：多篇维基百科文章（来源：`05_VectorDatabases\10_DataLoader\30_wikipedia_exercise.py437`）

#### 任务 1：包加载

一个关键能力是处理在线文档。你的第一个任务是找出是否存在用于维基百科文章的 `DocumentLoader`（提示：确实存在！），以及如何加载该包和类。

#### 任务 2：文章导入

接下来，你必须编写一个循环来遍历所有文章。你可以使用 `05_VectorDatabases\10_DataLoader\30_wikipedia_exercise.py` 中提供的入门脚本。代码清单 5.5 展示了入门脚本的内容。

```python
#%% (1) Packages

#%% Articles to load
articles = [
    {'title': 'Artificial Intelligence'},
    {'title': 'Artificial General Intelligence'},
    {'title': 'Superintelligence'},
]
# %% (2) Load all articles 
```
