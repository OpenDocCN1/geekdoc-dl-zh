
现在，让我们基于之前在**第 5.3.2 节**加载的数据继续构建。我们需要的功能叫做`RecursiveCharacterTextSplitter`，它也是子模块`langchain.text_splitter`的一部分，如下所示：

```python
# ...
#%% Recursive Chunking
# Packages (1)
from langchain.text_splitter import RecursiveCharacterTextSplitter
```

现在，创建一个`RecursiveCharacterTextSplitter`类的实例。在实例化过程中，向分割器传递相关参数，特别是`chunk_size`（一个块中的字符数）和`chunk_overlap`（两个连续块之间共享的文本）。一个至关重要的参数是`separators`。分隔符是用于创建断点的字符。它们按从大到小的顺序排列——我们从章节分隔符开始，然后是段落分隔符，依此类推。如果第一次分割不足以将块大小限制在块大小限制内，则会寻找另一个分隔符进行进一步分割。此过程重复进行，直到块大小在预定义的限制范围内，如下所示：

```python
# %% Set up the splitter (2)
splitter = RecursiveCharacterTextSplitter(chunk_size=256,
                                          chunk_overlap=50,
                                          separators=["\n\n", "\n"," ", ".", ","])
```

实例对象`splitter`有一个方法`split_documents`，我们将把文档列表传递给它。结果，我们收到一个文档列表，但文档数量显著增加。

```python
# %% Create the chunks (3)
docs_chunks = splitter.split_documents(docs)
# %%
len(docs_chunks)
```

通过可视化检查块大小分布，如**清单 5.14**所示。

```python
# %% Visualize the chunk size (4)
import seaborn as sns
import matplotlib.pyplot as plt
# get number of characters in each chunk
chunk_lengths = [len(chunk.page_content) for chunk in docs_chunks]

sns.histplot(chunk_lengths, bins=50, binrange=(0, 300))
# add title
plt.title("Distribution of chunk lengths (RecursiveCharacterTextSplitter)")
# add x-axis label
plt.xlabel("Number of characters")
# add y-axis label
plt.ylabel("Number of chunks")
```

**清单 5.14** 块大小可视化（来源：`05_VectorDatabases\20_Chunking\20_structure_based_chunking.py`）

图 5.8 显示，与固定大小分割相比，块大小现在分布得更加均匀。

![递归字符分割的块长度分布](img/img-f5.8.html)

**图 5.8** 递归字符分割的块长度分布

请注意，覆盖了广泛的块大小范围，从接近零到 250 个字符。如果由于这种分割方法导致某个块太小，也可以将块聚合成合适的大小。为简单起见，我们不会涵盖这些步骤。但实现很简单——你可以遍历完整的块列表，如果一个块太小，就将其与相邻块聚合，并且如果聚合后仍在允许的块大小内，则允许与相邻块聚合。

### 5.4.3 编码：语义分块

到目前为止，分块是基于块大小（固定大小分块）进行的，并且在一定程度上考虑了文本的结构（基于结构的分块）。但完全没有考虑实际文本，而这正是语义分块的执行方式。

在这种方法中，我们想要分割的文本首先被分割成单个句子。然后，对句子进行嵌入。别担心，我们很快会在**第 5.5 节**中介绍这个主题。现在，只需理解，之后，句子被转换成数值向量，可以进行某些计算。例如，可以计算连续句子之间的相似度。其思想是在自然断点处分割——当句子在含义上差异太大时。为此任务，创建并分析距离矩阵。如果你以前使用过距离矩阵，你知道计算距离有多种方法。随后，计算定义何时应进行分割的断点也有多种方式。语义分块的这一总体思想如**图 5.9**所示。

![语义分块](img/img-f5.9.html)

**图 5.9** 语义分块

这种方法保留了句子的语义含义，并将相关概念保持在一起。它改进了信息检索过程和搜索的准确性。此外，语义分块具有适应性，它根据文本调整块大小，从而产生更自然、更易于人类阅读和理解的块。

但缺点也存在。首先，语义分块增加了一些计算开销，并且速度较慢。还要注意，嵌入要求你本地运行神经网络，或者你需要应用一个嵌入模型，比如来自 OpenAI 的模型。因此，创建嵌入会产生一些成本，尽管嵌入模型相对便宜。延迟和更高的系统复杂性也是可能发挥重要作用的因素。

让我们回到编码，看看这是如何工作的。我们将开发的脚本可以在`05_VectorDatabases\20_Chunking\30_semantic_chunking.py`中找到。

语义分块器尚未提升到`langchain`主包，而是在`langchain_experimental`中。要加载维基百科文章，你可以应用`WikipediaLoader`。要创建嵌入，请使用 OpenAI 的`langchain_openai`包。你需要一个 OpenAI 帐户来使用 OpenAI 服务，以及一个名为`.env`的文件中的应用程序编程接口（API）密钥，该文件与脚本存储在同一文件夹中。最后，通过`load_dotenv`加载脚本，如**清单 5.15**所示。

### 5.4.3 语义分块

```python
# %% Packages (1)
from langchain_experimental.text_splitter import SemanticChunker
from langchain.document_loaders import WikipediaLoader
from langchain_openai.embeddings import OpenAIEmbeddings
from pprint import pprint
from dotenv import load_dotenv, find_dotenv
load_dotenv(find_dotenv(usecwd=True))
```

**清单 5.15** 语义分块：所需包（来源：`05_VectorDatabases\20_Chunking\30_semantic_chunking.py`）

现在，我们可以加载文章了。在这一步，我们将设置一个`WikipediaLoader`实例，并将几个参数（如文章标题）传递给`query`参数。我们不想加载提到的其他文章，因此将使用`load_max_docs`参数进行限制。此外，出于演示目的，我们还将使用`doc_content_chars_max`参数限制字符数，如**清单 5.16**所示。

```python
# %% Load the article (2)
ai_article_title = "Artificial_intelligence"
loader = WikipediaLoader(query=ai_article_title,
                             load_all_available_meta=True,
                             doc_content_chars_max=1000,
                             load_max_docs=1)
doc = loader.load()
```

**清单 5.16** 语义分块：数据加载（来源：`05_VectorDatabases\20_Chunking\30_semantic_chunking.py`）

加载后，让我们检查一切是否正常。我们有一个`doc`对象，它是一个只包含一个`Document`的列表。因此，我们需要访问`doc[0].page_content`来检索该文章的内容，如下所示：

```python
# %% check the content (3)
pprint(doc[0].page_content)
```

现在，我们来到了一个有趣的领域。我们将设置我们的`SemanticChunker`实例，如**清单 5.17**所示。语义分块器可以与任何嵌入模型一起工作，在我们的例子中是`OpenAIEmbeddings`。存在不同的方法来计算文本之间的相似度，我们将应用余弦相似度，并设置 0.5 的阈值来分割我们的文本。我们将在**第 5.7.1 节**中更详细地介绍相似度计算。此时，只需知道我们需要分析相邻句子的语义含义，这是基于相似度进行的。

```python
# %% Create splitter instance (4)
splitter = SemanticChunker(embeddings=OpenAIEmbeddings(),
                           breakpoint_threshold_type="cosine",
                           breakpoint_threshold=0.5)
```

**清单 5.17** 语义分块：分块（来源：`05_VectorDatabases\20_Chunking\30_semantic_chunking.py`）

语义分割器对文章进行操作，我们将生成的分割文本存储在一个名为`chunks`的对象中，如下所示：

```python
# %% Apply semantic chunking (5)
chunks = splitter.split_documents(doc)
```

最后，我们可以比较第一个块和第二个块的内容，看看分割是在哪个位置进行的（参见**清单 5.18**）。

```python
# %% check the results (6)
chunks
# %%
pprint(chunks[0].page_content)
# %%
pprint(chunks[1].page_content)
```

**清单 5.18** 语义分块：文档检查（来源：`05_VectorDatabases\20_Chunking\30_semantic_chunking.py`）

### 5.4.4 编码：自定义分块

到目前为止，我们介绍的文本分割器提供了很大的灵活性，但有时仍然不够。你可能需要定义一个自定义分割器以满足你的特定需求。

在这个例子中，我们将使用另一个夏洛克·福尔摩斯的书籍文件，但这本书文件包含 12 本书。当然，我们可以直接分割文本，但我们想提取某些信息，比如书名，并将其与块一起存储。这些特定信息在以后的某个时候会非常有用。当我们与书籍交互并提问时，例如，我们可能想知道夏洛克·福尔摩斯是如何解决“波西米亚丑闻”案的。然后，我们可以先过滤感兴趣的书籍，然后获取我们感兴趣的信息。你将在**第 5.7 节**学习如何检索数据时看到这个功能的实际应用。

你可以在`05_VectorDatabases\20_Chunking\40_custom_splitter.py`中找到这段代码。标题为“夏洛克·福尔摩斯探案集”的书本身包含十二个关于夏洛克·福尔摩斯的不同故事，我们想从文件中提取所有标题。

一如既往，我们从加载包开始。在这种情况下，LangChain 社区很有帮助，因为有一个符合我们目的的`loader`类，如**清单 5.19**所示。

```python
# %% Packages
import re
from langchain.text_splitter import CharacterTextSplitter, RecursiveCharacterTextSplitter
from langchain_community.document_loaders import GutenbergLoader
```

**清单 5.19** 自定义分块：所需包（来源：`05_VectorDatabases\20_Chunking\40_custom_splitter.py`）

**清单 5.20** 展示了如何通过`GutenbergLoader`类直接加载数据。

```python
# %% The book details
book_details = {
    "title": "The Adventures of Sherlock Holmes",
    "author": "Arthur Conan Doyle",
    "year": 1892,
    "language": "English",
    "genre": "Detective Fiction",
    "url": "https://www.gutenberg.org/cache/epub/1661/pg1661.txt"
}
loader = GutenbergLoader(book_details.get("url"))
data = loader.load()
```

**清单 5.20** 自定义分割器：数据加载（来源：`05_VectorDatabases\20_Chunking\40_custom_splitter.py`）

结果是一个文档列表，其中我们只有一个`Document`对象，如下所示：

```python
[Document(metadata={'title': 'The Adventures of Sherlock Holmes', 'author':…}
```

我们希望保留所有元数据，并用我们的字典扩展`Document`对象的现有元数据，如下所示：

```python
# %% Add metadata from book_details
data[0].metadata = book_details
```

通过检查文件，我们可以看到每个书名都遵循类似的结构。例如，对于第二本书，第一段文本如下所示：

```python
('II. THE RED-HEADED LEAGUE\r\n'
 '\n'
 '\n'
 '\r\n'
```

了解文本片段的内部结构很重要，因为你可以通过设置匹配所有标题的模式来利用这些结构。这种模式匹配背后的逻辑称为正则表达式，这是一个很大的主题，你可以将其添加到你已经很长的待办事项列表中，或者你可以像我们一样：复制文本并要求一个大型语言模型（LLM）创建相应的正则表达式，以便在检测到标题时分割文本。这种方法在**清单 5.21**中通过`custom_splitter`函数展示。之后，我们将用我们自己的`custom_splitter`方法覆盖`text_splitter`对象的`split_text`方法。

```python
# %% Custom splitter
def custom_splitter(text):
    # This pattern looks for Roman numerals followed by a title
    pattern = r'\n(?=[IVX]+\.\s[A-Z])'
    return re.split(pattern, text)

text_splitter = CharacterTextSplitter(
    separator="\n",
    chunk_size=1000,
    chunk_overlap=200,
    length_function=len,
    is_separator_regex=False,
)
# Override the default split method
text_splitter.split_text = custom_splitter
```

**清单 5.21** 自定义分割器：函数（来源：`05_VectorDatabases\20_Chunking\40_custom_splitter.py`）

太好了！让我们通过调用`split_documents`方法来实践一下，该方法本身继承自`split_text`方法。我们将为`books`创建一个对象，如下所示：

```python
# 假设你已将全文存储在名为 'full_text' 的变量中
books = text_splitter.split_documents(data) 
```

这个对象包含 13 个文档。第一个文档并不涉及任何福尔摩斯书籍，因此我们使用以下代码将其忽略：

```python
# %% 移除第一个元素，因为它只包含元数据，而非真正的书籍内容
books = books[1: ] 
```

接下来，如**清单 5.22**所示，对于`books`中的每一本书，我们希望提取正确的书名。我们将再次使用正则表达式：每当文本中匹配到该模式时，书名就会被提取并添加到元数据中。

```python
#%% 从页面内容开头提取书名
for i in range(len(books)):
    print(i)
    # 提取书名
    pattern = r'\b[IVXLCDM]+\.\s+([A-Z\s\-]+)\r\n'
    match = re.match(pattern, books[i].page_content)
    if match:
        title = match.group(1).replace("\r", "").replace("\n", "")
        print(title)
    # 将书名添加到元数据
    books[i].metadata["title"] = title
    print(title) 
```
