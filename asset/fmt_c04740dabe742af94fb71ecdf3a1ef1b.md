
# 综合项目：检查数据集

`dataset[0].keys()`返回以下键：

```
dict_keys(['plot', 'runtime', 'genres', 'fullplot', 'directors', 'writers', 'countries', 'poster', 'languages', 'cast', 'title', 'num_mflix_comments', 'rated', 'imdb', 'awards', 'type', 'metacritic', 'plot_embedding'])
```

**清单 5.53** 综合项目：检查数据集（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

现在，我们希望将数据集转换为文档对象列表。为此，我们将遍历数据库中的所有电影。对于每部电影，我们将提取要作为元数据添加的属性。在某些情况下，没有可用的属性，此时我们必须确保我们得到的是字符串，而不是`None`值。

另一个特殊情况是`genres`。在本数据集中，类型以字符串列表的形式提供。不幸的是，我们无法将字符串列表存储为元数据，因此我们必须用分号分隔符连接不同的类型，这是一个设计决策。处理此问题的另一种方法是为每部电影和类型的组合添加一个文档。

你在此阶段做出的设计决策将对后续的数据处理产生重大影响。在许多情况下，你可能会在之后意识到需要返回数据处理步骤。

属性`fullplot`在我们的文档中用作`page_content`，并将用于创建嵌入向量。只有当`fullplot`可用时，才会将文档添加到列表中，如代码清单 5.54 所示。

```python
# %% Create List of Documents
docs = []

for doc in dataset:
    title = doc['title'] if doc['title'] is not None else ""
    poster = doc['poster'] if doc['poster'] is not None else ""
    genres = ';'.join(doc['genres']) if doc['genres'] is not None else ""
    imdb_rating = doc['imdb']['rating'] if doc['imdb']['rating'] is not None else ""
    meta = {'title': title, 'poster': poster, 'genres': genres, 'imdb_rating': imdb_rating}

    if doc['fullplot'] is not None:
        docs.append(Document(page_content=doc["fullplot"], metadata=meta))
```

**代码清单 5.54** 综合项目：文档创建（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

现在，我们进入了熟悉的领域：我们有了一个文档列表。如代码清单 5.55 所示，继续进行数据分割。我们将使用已经熟悉的`RecursiveCharacterTextSplitter`，并将其与`all-MiniLM-L6-v2`句子转换器嵌入模型结合使用。因此，我们将相应地选择块大小和块重叠。

```python
# %% Chunking
CHUNK_SIZE = 1000
CHUNK_OVERLAP = 200

docs_chunked = []
splitter = RecursiveCharacterTextSplitter(chunk_size=CHUNK_SIZE,
                                          chunk_overlap=CHUNK_OVERLAP,
                                          separators=["\n\n", "\n", " ", ".", ","])
chunks = splitter.split_documents(docs)
```

**代码清单 5.55** 综合项目：数据分块（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

如果你检查分块的数量，会注意到我们现在有 1,587 个块，这比 1,500 部电影的数量略多。因此，对于某些电影，`fullplot`太长，不得不被分割成两个或更多块。在应用程序的最终输出中，我们必须确保同一部电影不会被多次显示。

我们将设置一个 Chroma 数据库实例，并将所有块嵌入其中。在此过程中，会创建一个名为`db`的子文件夹来保存我们的数据库。我们可以通过首先检查文件夹是否存在，然后仅在文件夹不存在时才添加文档来确保电影不会被重复添加，如代码清单 5.56 所示。

```python
# %% store chunks in Chroma
embedding_function = HuggingFaceEndpointEmbeddings(model="sentence-transformers/all-MiniLM-L6-v2")
script_dir = os.path.dirname(os.path.abspath(__file__))
db_dir = os.path.join(script_dir, "db")

if not os.path.exists(db_dir):
    os.makedirs(db_dir)
    db = Chroma(persist_directory=db_dir, embedding_function=embedding_function, collection_name="movies")
    db.add_documents(chunks)
```

**代码清单 5.56** 综合项目：将块添加到数据库（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

嵌入所有电影需要几分钟时间。

要检查创建过程是否成功，请调用`get`方法以获取数据库中存储数据的完整视图，如下所示：

```python
# %% check the result
db.get()
```

为了准备我们即将进行的应用程序开发，让我们通过遍历数据集来找出有哪些可用的类型，如代码清单 5.57 所示。

```python
# %% get all genres
genres = set()
for doc in dataset:
    if doc['genres'] is not None:
        genres.update(doc['genres'])

{'Action', 'Adventure', 'Animation', 'Biography', 'Comedy', 'Crime', 'Documentary', 'Drama', 'Family', 'Fantasy', 'Film-Noir', 'History', 'Horror', 'Music', 'Musical', 'Mystery', 'Romance', 'Sci-Fi', 'Short', 'Sport', 'Thriller', 'War', 'Western'}
```

**代码清单 5.57** 综合项目：类型预处理（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

## 练习：从向量数据库中获取所有类型

在继续进行应用程序开发之前，让我们做一个简短的练习，以测试你对向量数据库操作的知识。

### 任务

在上一节中，我们向你展示了如何从数据集中提取类型。但现在，我们希望你假设你无法访问原始数据集，只能访问向量数据库。尝试从 Chroma 向量数据库中提取所有类型。

### 解决方案

存在多种解决方案（一如既往）。我们的解决方案基于获取所有文档，这代表了数据库的完整转储。然后，我们创建一个空的类型集合。在遍历所有文档的元数据时，提取每个类型条目。由于我们决定将类型存储为以分号分隔的字符串，因此我们必须反转此步骤，分割类型并更新集合，如代码清单 5.58 所示。

```python
# %% Exercise: Get all genres from the database
documents = db.get()
genres = set()

for metadata in documents['metadatas']:
    genre = metadata.get('genres')
    genres_list = genre.split(';')
    genres.update(genres_list)
```

**代码清单 5.58** 综合项目：提取可用类型（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

令人惊讶的是，我们已经准备好数据库，并准备采取下一步行动，将向量数据库集成到应用程序中。

## 应用程序开发

现在，让我们将注意力转向应用程序的开发。为此，我们将使用一个名为 Streamlit 的框架。这个用于创建 Web 应用程序的开源框架基于 Python。开发 Streamlit 应用程序不需要前端开发经验，但 Streamlit 不应被视为创建"完整"应用程序的工具，例如，具有身份验证和多个同时用户的场景。但对于快速原型设计，Streamlit 极其有用且方便。

完整的应用程序代码可以在`05_VectorDatabases/90_CapstoneProject/app.py`中找到。

一如既往，我们将通过导入所有必要的包来开始脚本。有许多熟悉的包和类可用于与我们的向量数据库（`Chroma`）交互或使用嵌入模型（`HuggingFaceEndpointEmbeddings`）。但主要的包是 Streamlit，我们根据其典型别名`st`导入它，以便我们可以更快地访问其方法，如下所示：

```python
# %% packages
import streamlit as st
from langchain_chroma import Chroma
from langchain_huggingface import HuggingFaceEndpointEmbeddings
```

在我们逐步构建 Web 界面之前，先来连接我们的向量数据库。我们将使用与第 5.8.3 节数据准备阶段相同的句子转换器。创建一个`Chroma`实例，利用`db`文件夹来存放数据库，以及我们之前定义的`movies`集合，如代码清单 5.59 所示。

```python
# %% load the vector database
embedding_function = HuggingFaceEndpointEmbeddings(model="sentence-transformers/all-MiniLM-L6-v2")
db = Chroma(persist_directory="db", collection_name="movies", embedding_function=embedding_function)
```

**代码清单 5.59** 综合项目：嵌入与数据库实例创建（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

应用程序是从上到下开发的。我们首先创建一个静态标题。所有 Streamlit 组件都可以通过`st`访问；对于标题，我们只需调用`st.title`并传递一个应用标题即可，如下所示：

```python
# %% develop the app
st.title("Movie Finder")
```

实际上，此时你已经可以运行该应用了。只需打开命令行并运行以下命令：

```
streamlit run app.py
```

此命令将打开你的默认 Web 浏览器并显示应用：虽然功能还不多，但我们现在知道应用可以运行了。每当你保存应用文件时，服务器会识别到更改。如图 5.19 所示，在右上角，你会收到源文件已更改的通知，并可以选择重新运行渲染后的应用程序。我们建议你选择"始终重新运行"，这样每次你对应用程序进行更改并保存文件时，网站都会重新加载。通过这种方式，你可以交互式地开发应用程序，并直接看到代码更改的影响。

![综合项目：Streamlit 应用重新运行选项](img/img-f5.19.html)

**图 5.19** 综合项目：Streamlit 应用重新运行选项

接下来我们要实现的组件是一个用于选择最低 IMDB 电影评分的滑块，如图 5.20 所示。

![综合项目：用于"最低 IMDB 评分"的 Streamlit 滑块](img/img-f5.20.html)

**图 5.20** 综合项目：用于"最低 IMDB 评分"的 Streamlit 滑块

如果你曾使用 HTML、JavaScript 和 CSS 进行过经典的网站开发，你就知道开发此类组件可能有多繁琐。但使用 Streamlit 则不然。许多组件都是样板代码，你只需一行代码就能实现——就像本例一样。

你需要应用`st.slider`并传递一些参数（如标签、最小值和最大值）；初始选定值；以及步长。在本例中，我们希望获取用户输入，这可以通过将函数调用的返回值赋给变量`min_rating`来轻松实现。稍后，我们将回到这个值，并在向量数据库查询中基于此过滤器进行筛选。

```python
# Add a slider for minimum IMDB rating
min_rating = st.slider("Minimum IMDB Rating", min_value=0.0, max_value=10.0, value=7.0, step=0.1)
```

下一个过滤器是类型过滤器，其示例如图 5.21 所示。此过滤器根据所选电影类型缩小查询结果范围。

在第 5.8.4 节末尾，我们从数据集中提取了所有可用的类型。我们可以将它们定义在一个列表中，并将此列表作为参数传递给`st.selectbox`。函数调用返回所选类型，你可以将其存储在变量`selected_genre`中以供后续使用，如代码清单 5.60 所示。

```python
# Add a single-select input for genres
genres = ['Action', 'Adventure', 'Animation', 'Biography', 'Comedy', 'Crime',
          'Documentary', 'Drama', 'Family', 'Fantasy', 'Film-Noir', 'History',
          'Horror', 'Music', 'Musical', 'Mystery', 'Romance', 'Sci-Fi', 'Short',
          'Sport', 'Thriller', 'War', 'Western']

selected_genre = st.selectbox("Select a genre", genres)
```

**代码清单 5.60** 综合项目：类型下拉菜单实现（来源：`05_VectorDatabases/90_CapstoneProject/10_data_prep.py`）

![综合项目：用于类型过滤的 Streamlit 下拉框](img/img-f5.21.html)

**图 5.21** 综合项目：用于类型过滤的 Streamlit 下拉框

在下一步中，我们将定义用户输入，如图 5.22 所示，这是最终将传递给向量数据库查询调用的聊天输入查询。聊天输入也是一个具有特定外观和感觉的预配置组件。

![综合项目：Streamlit 聊天输入字段](img/img-f5.22.html)

**图 5.22** 综合项目：Streamlit 聊天输入字段

你猜对了：你只需一行代码就能获取该组件及其返回值：

```python
user_query = st.chat_input("What happens in the movie?")
```

应用程序的反应方式是：当用户按下（回车键）或点击发送按钮时，会搜索最相似的电影。这两种操作都会将聊天输入存储在变量`user_query`中。我们可以通过将其放在`if user_query`代码块中来确保该代码块尚未运行。然后，我们可以根据用户选择及其对应的变量`min_rating`定义`imdb_rating`的元数据。

现在，此元数据通过`similarity_search_with_score`函数与`user_query`变量一起应用于向量数据库。返回的电影数量设置为 10。最后，我们将展示前 3 部最相似的电影，但我们不知道需要移除多少重复项。因此，任意选择 10 是为了确保有足够的结果可用。在创建数据块的过程中，当完整的剧情描述对于模型上下文窗口来说太长时，会出现重复条目。因此，一部电影的描述可能会被分割成多个`Document`，而我们只想在应用中显示一部唯一的电影。查询结果存储在`similar_movies`中。

我们还没有完成数据处理；必须处理类型过滤器。此任务在代码清单 5.61 中通过列表推导式完成，其中我们仅在所选类型是电影类型元数据的一部分时才保留该电影。

```python
if user_query:
    # Retrieve the most similar movies
    with st.spinner("Searching for similar movies..."):
        metadata_filter = {"imdb_rating": {"$gte": min_rating}}
```
