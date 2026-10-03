
# 示例 1：JSON 数据

```json
{
  "global_context": [
    {
      "content": "I have a dog",
      "role": "user"
    },
    {
      "content": 
        "That's wonderful! Cats make great companions. "
        "Is there anything specific you need help with "
        "regarding your cat?",
      "role": "assistant"
    },
    {
      "content": 
        "That's great! Dogs are wonderful pets too. "
        "Is there anything specific you need help "
        "with regarding your dog?",
      "role": "assistant"
    },
    {
      "content": "I have a cat",
      "role": "user"
    }
  ],
  "response": 
    "Based on your previous message, you mentioned "
    "having a dog. If you have a cat in addition to "
    "a dog, then you would have two pets."
}
```

# 示例 2：在语义搜索中使用 Weaviate 和 OpenAI

在这个示例中，我们将使用 Weaviate 和 OpenAI 来构建一个语义搜索引擎。Weaviate 将存储数据以及表示数据的向量。OpenAI 将用于通过向量执行语义搜索。

我们将使用一个包含来自简单英语维基百科文章的 CSV 数据集。该数据集由 [OpenAI](https://cdn.openai.com/API/examples/data/vector_database_wikipedia_articles_embedded.zip) 托管。或者，你也可以从这个 GitHub 仓库 [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files) 下载该数据集。

CSV 文件包含以下列：

*   `id`：数据条目的唯一标识符。
*   `url`：维基百科页面的 URL。
*   `title`：文章的标题。
*   `text`：文章的内容。
*   `content_vector`：内容的向量表示。

请注意，向量化是使用 OpenAI 的 `text-embedding-ada-002` 模型完成的。

首先，创建一个新的虚拟环境：

```
mkvirtualenv vector_db_semantic_search
```

让我们为这个示例创建一个新文件夹：

```
mkdir src/vector_db_semantic_search
mkdir -p src/vector_db_semantic_search/app/data
mkdir src/vector_db_semantic_search/weaviate
```

下载数据集，解压它，并将文件保存在`src/vector_db_semantic_search/app/data/data.csv`下。

或者，我建议下载数据集的一个子集，因为完整数据集相当大。下载、解压并导入 Weaviate 需要一些时间。你可以使用以下命令下载子集：

```
# Download the dataset
curl -L \
https://raw.githubusercontent.com/\
eon01/Openai_GPT_for_Python_Developers_Files/\
main/datasets/\
vector_database_wikipedia_articles_embedded/data.csv \
-o \
src/vector_db_semantic_search/app/data/data.csv
```

先前应用程序中的所有内容（包括`Dockerfile`和`.env`文件，以及`docker-compose.yml`文件和`requirements.txt`）都将保持不变。唯一会改变的是`app.py`文件。

在我们的应用程序中，我们需要创建模式：

```python
article_class = {
    "class": weaviate_class_name,
    "description": 
        "An article from the Simple English Wikipedia data set",
    "vectorizer": "text2vec-openai",
    "moduleConfig": {
        # Match how OpenAI created the embeddings 
        # for the `content` (`text`) field
        "text2vec-openai": {
            "model": "ada",
            "modelVersion": "002",
            "type": "text",
            "vectorizeClassName": False
        }
    },
    "properties": [
        {
            "name": "title",
            "description": "The title of the article",
            "dataType": ["text"],
            # Don't vectorize the title
            "moduleConfig": {"text2vec-openai": {"skip": True}}
        },
        {
            "name": "content",
            "description": "The content of the article",
            "dataType": ["text"],
        }
    ]
}
```

然后使用以下函数将数据导入 Weaviate：

```python
def weaviate_import_data():
    # Counter to show progress on the console
    counter = 0
    interval = 100
    
    csv_iterator = pd.read_csv(
        'data/data.csv',
        usecols=[
            'id', 
            'url', 
            'title', 
            'text', 
            'content_vector'
        ],
        # number of rows per chunk
        chunksize=100,  
        # limit the number of rows to import
        nrows=100
    )   
    
    # Configure batch
    weaviate_client.batch.configure(
        batch_size=100
    )

    with weaviate_client.batch as batch:
        for chunk in csv_iterator:
            for _, row in chunk.iterrows():

                properties = {
                    "title": row.title,
                    "content": row.text,
                    "url": row.url
                }

                # Convert the vector from CSV 
                # string back to array of floats
                vector = ast.literal_eval(
                    row.content_vector
                )

                # Add the object to the batch, 
                # and set its vector embedding
                batch.add_data_object(
                    properties, 
                    class_name=weaviate_class_name,
                    vector=vector
                )

                # Calculate and display progress
                counter += 1
                if counter % interval == 0:
                    app.logger.debug(f"Imported {counter} articles...")
    app.logger.debug(f"Finished importing {counter} articles.")
```

这是我们 API 的主要路由：

```python
@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")

    context = weaviate_semantic_search(
        question, 
    )

    return {
        "response": context
    }
```

当用户向 API 发送查询时，API 会将查询转发给 Weaviate 以检索最相似的文章。然后，它将响应返回给用户。这是通过`weaviate_semantic_search`函数实现的。

```python
def weaviate_semantic_search(query):
    nearText = {
        "concepts": [query],
    }

    properties = [
        "title", 
        "content",
        "_additional {distance}"
    ]

    limit = 2

    response = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()

    result  = response['data']['Get'][weaviate_class_name]
    return result
```

函数`weaviate_semantic_search()`旨在使用指定的查询在 Weaviate 数据库中执行语义搜索。

其核心是利用 Weaviate 的向量搜索能力来查找与输入查询语义相关的条目。通过构建一个`nearText`字典，将查询封装在`concepts`键下的列表中，它指导 Weaviate 评估数据库条目与提供的查询概念之间的语义接近度。

该函数请求匹配条目的`title`和`content`属性，以及一个标记为`distance`的附加信息。这个`distance`至关重要，因为它量化了每个返回条目在向量空间中与查询的接近程度，距离越低表示相似度越高。

将`limit`设置为 2，将搜索限制为仅返回最相关的两个条目。

在属性列表中包含`_additional {distance}`的选择特别有趣，因为它通过揭示搜索过程中计算的原始距离，提供了对语义搜索过程的洞察。这提供了一个透明的视角，让我们了解为什么某些条目被认为比其他条目更相关。

让我们看看完整的`app.py`文件。将以下代码复制/粘贴到你的终端中以创建`app.py`文件：
