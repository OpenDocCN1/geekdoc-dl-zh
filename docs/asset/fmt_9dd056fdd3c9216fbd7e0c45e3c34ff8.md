
# 项目 3：使用 ChatGPT 回答关于私有数据的问题

这个项目是关于让 ChatGPT 回答关于它在其训练阶段未曾见过的数据的问题，因为这些数据要么是私有的，要么在其 2021 年知识截止日期之前不可用。

在这个示例中，我们使用任天堂为电子游戏《塞尔达传说：荒野之息》（Zelda BOTW）提供的一份指南。ChatGPT 已经拥有大量关于 Zelda BOTW 的知识，所以这个示例仅用于教育目的。你可以将此 PDF 文件替换为你想尝试此项目的数据。

这个项目的目标是构建一个能够根据任天堂指南的内容回答关于 Zelda BOTW 问题的助手。

这个 PDF 文件太大，无法在提示词中发送给 OpenAI 模型，因此必须使用另一种解决方案。有多种方法可以将 ChatGPT 功能与你自己的数据集成。你可以考虑：

- **微调**：在特定数据集上重新训练现有模型。
- **少样本学习**：在发送给模型的提示词中添加示例。

你将在第 4 章详细看到这两种解决方案。这里我们专注于另一种更面向软件的方法。其想法是使用 ChatGPT 或 GPT-4 模型进行信息还原，而不是信息检索：我们不期望 AI 模型知道问题的答案。相反，我们要求它根据我们认为可能与问题匹配的文本摘录，形成一个经过深思熟虑的答案。这正是我们在这个示例中所做的。

这个想法在图 3-5 中有所体现。

![图 3-5。由你自己的数据驱动的类 ChatGPT 解决方案原理](img/e139a42d67cc1deac49105742b54f859_78_0.png)

你需要以下三个组件：

**一个意图服务**

当用户向你的应用提交问题时，意图服务的作用是检测问题的意图。这个问题与你的数据相关吗？也许你有多个数据来源：意图服务应该检测使用哪一个正确的来源。此服务还可以检测用户的问题是否违反 OpenAI 的政策，或者可能包含敏感信息。在这个示例中，此意图服务将基于一个 OpenAI 模型。

**一个信息检索服务**

此服务将接收意图服务的输出，并检索正确的信息。这意味着你的数据将已经为此服务准备好并使其可用。在这个示例中，我们比较你的数据和用户查询之间的嵌入向量（embeddings）。嵌入向量将使用 OpenAI API 生成并存储在向量存储中。

**一个响应服务**

此服务将接收信息检索服务的输出，并根据它生成对用户问题的回答。我们再次使用一个 OpenAI 模型来生成答案。

这个示例的完整代码可在 [GitHub](https://github.com) 上获取。你只会在接下来的章节中看到最重要的代码片段。

## Redis

[Redis](https://redis.io/) 是一个开源的数据结构存储，通常用作内存中的键值数据库或消息代理。此示例使用了两个内置功能：向量存储能力和向量相似性搜索解决方案。文档可在[参考页面](https://redis.io/docs/)上找到。

我们首先使用 Docker 启动一个 Redis 实例。你可以在 GitHub 仓库中找到一个基本的 `redis.conf` 文件和一个 `docker-compose.yml` 文件作为示例。

### 信息检索服务

我们首先初始化一个 Redis 客户端：

```
class DataService():
    def __init__(self):
        # Connect to Redis
        self.redis_client = redis.Redis(
            host=REDIS_HOST,
            port=REDIS_PORT,
            password=REDIS_PASSWORD
        )
```

接下来，我们初始化一个函数，用于从 PDF 创建嵌入向量。PDF 文件使用 `PdfReader` 库读取，通过 `from pypdf import PdfReader` 导入。

以下函数读取 PDF 的所有页面，将其分割成预定义长度的文本块，然后调用 OpenAI 嵌入端点，如**第 2 章**所述：

```
def pdf_to_embeddings(self, pdf_path: str, chunk_length: int = 1000):
    # Read data from pdf file and split it into chunks
    reader = PdfReader(pdf_path)
    chunks = []
    for page in reader.pages:
        text_page = page.extract_text()
        chunks.extend([text_page[i:i+chunk_length]
            for i in range(0, len(text_page), chunk_length)])
    # Create embeddings
    response = openai.Embedding.create(model='text-embedding-ada-002',
        input=chunks)
    return [{'id': value['index'],
        'vector':value['embedding'],
        'text':chunks[value['index']]} for value]
```

![](img/e139a42d67cc1deac49105742b54f859_79_0.png)

> 在第 5 章中，你将看到使用插件或 LangChain 框架读取 PDF 的另一种方法。

此方法返回一个对象列表，每个对象具有 `id`、`vector` 和 `text` 属性。`id` 属性是文本块的编号，`text` 属性是原始文本块本身，`vector` 属性是由 OpenAI 服务生成的嵌入向量。

现在我们需要将其存储到 Redis 中。`vector` 属性将在后续用于搜索。为此，我们创建一个 `load_data_to_redis` 函数来执行实际的数据加载：

```
def load_data_to_redis(self, embeddings):
    for embedding in embeddings:
        key = f"{PREFIX}:{str(embedding['id'])}"
        embedding["vector"] = np.array(
            embedding["vector"], dtype=np.float32).tobytes()
        self.redis_client.hset(key, mapping=embedding)
```

这只是一个代码片段。在将数据加载到 Redis 之前，你需要初始化一个 Redis Index 和 RediSearch 字段。详细信息可在本书的 GitHub 仓库中找到。

我们的数据服务现在需要一个方法，基于用户输入创建一个嵌入向量并用其查询 Redis：

```
def search_redis(self,user_query: str):
    # Creates embedding vector from user query
    embedded_query = openai.Embedding.create(
        input=user_query,
        model="text-embedding-ada-002")["data"][0]['embedding']
```

然后使用 Redis 语法准备查询（完整代码请参见 GitHub 仓库），并执行向量搜索：

```
# Perform vector search
results = self.redis_client.ft(index_name).search(query, params_dict)
return [doc['text'] for doc in results.docs]
```

向量搜索返回我们上一步插入的文档。我们返回一个文本结果列表，因为后续步骤不需要向量格式。

总而言之，`DataService` 的结构如下：

```
DataService
    __init__
    pdf_to_embeddings
    load_data_to_redis
    search_redis
```

通过更智能地存储数据，你可以显著提升应用的性能。这里我们基于固定字符数进行了基本分块，但你也可以按段落或句子分块，或者找到一种将段落标题与其内容关联起来的方法。

### 意图服务

在一个面向真实用户的应用中，你可以将过滤用户问题的所有逻辑放入意图服务代码中：例如，你可以检测问题是否与你的数据集相关（如果不相关，则返回一个通用的拒绝消息），或者添加机制来检测恶意意图。然而，在这个示例中，我们的意图服务非常简单——它使用 ChatGPT 模型从用户的问题中提取关键词：

```
class IntentService():
    def __init__(self):
        pass
    def get_intent(self, user_question: str):
        # Call the openai ChatCompletion endpoint
        response = openai.ChatCompletion.create(
            model="gpt-3.5-turbo",
            messages=[
                {"role": "user",
                 "content": f"""Extract the keywords from the following question: {user_question}."""
                }
            ]
        )
        # Extract the response
        return (response['choices'][0]['message']['content'])
```

> 在意图服务示例中，我们使用了一个基本的提示词：`Extract the keywords from the following question: {user_question}. Do not answer anything else, only the keywords.`（从以下问题中提取关键词：`{user_question}`。不要回答其他任何内容，只提供关键词。）。我们鼓励你尝试多种提示词，看看哪种最适合你，并在这里添加对你应用滥用的检测。

### 响应服务

响应服务很简单。我们使用一个提示词来要求 ChatGPT 模型基于数据服务找到的文本来回答问题：

```
class ResponseService():
    def __init__(self):
        pass
    def generate_response(self, facts, user_question):
        # Call the openai ChatCompletion endpoint
        response = openai.ChatCompletion.create(
            model="gpt-3.5-turbo",
            messages=[
                {"role": "user",
                 "content": f"""Based on the FACTS, answer the QUESTION. QUESTION: {user_question}. FACTS: {facts}"""
                }
            ]
        )
        # Extract the response
        return (response['choices'][0]['message']['content'])
```

这里的关键是提示词 `Based on the FACTS, answer the QUESTION. QUESTION: {user_question}. FACTS: {facts}`（基于事实回答问题。问题：`{user_question}`。事实：`{facts}`），这是一个精确的指令，已显示出良好的效果。

### 整合起来

初始化数据：

```
def run(question: str, file: str='ExplorersGuide.pdf'):
    data_service = DataService()
    data = data_service.pdf_to_embeddings(file)
    data_service.load_data_to_redis(data)
```

然后获取意图：

```
intent_service = IntentService()
intents = intent_service.get_intent(question)
```

获取事实：

```
facts = service.search_redis(intents)
```

并获取答案：

```
return response_service.generate_response(facts, question)
```

为了尝试一下，我们提出了这个问题：`Where to find treasure chests?`（在哪里可以找到宝箱？）。

我们得到了以下答案：

> You can find treasure chests scattered around Hyrule, in enemy bases, underwater, in secret corners of shrines, and even hidden in unusual places. Look out for towers and climb to their tops to activate them as travel gates and acquire regional map information. Use your Magnesis Rune to fish out chests in water and move platforms. Keep an eye out for lively Koroks who reward you with treasure chests.

> （你可以在海拉鲁各地找到散落的宝箱，它们位于敌人基地、水下、神庙的秘密角落，甚至藏在不寻常的地方。留意高塔，爬上塔顶激活它们作为传送点，并获取区域地图信息。使用你的磁力符文从水中钓出宝箱并移动平台。留意活泼的克洛格，他们会用宝箱奖励你。）

![](img/e139a42d67cc1deac49105742b54f859_82_0.png)

再次强调，在第 5 章中，你可以找到使用 LangChain 或插件构建类似项目的其他方法。

在这个项目中，我们最终得到了一个看似学会了我们自己数据的 ChatGPT 模型，而实际上并未将完整数据发送给 OpenAI 或重新训练模型。你可以更进一步，以更智能的方式构建嵌入向量，使其更适合你的文档，例如将文本按段落而不是固定长度分块进行分割，或者在 Redis 向量数据库中将段落标题作为对象的一个属性包含进来。毫无疑问，这个项目在使用大语言模型方面是最令人印象深刻的项目之一。然而，请记住，第 5 章介绍的 LangChain 方法可能更适合大规模项目。

# 项目 4：语音控制

在这个示例中，你将看到如何构建一个基于 ChatGPT 的个人助手，它可以回答问题并根据你的语音输入执行操作。其理念是利用大语言模型的能力提供一个语音界面，让用户可以请求任何东西，而不是一个只有按钮或文本框的受限界面。

请记住，这个示例适用于这样的项目：你希望用户能够使用自然语言与你的应用交互，但可能执行的操作数量有限。如果你想构建一个更复杂的解决方案，我们建议你直接跳到第 4 章和第 5 章。

该项目使用 OpenAI 提供的 Whisper 库实现语音转文本功能，如第 2 章所述。出于演示目的，用户界面使用 Gradio 完成，这是一个创新的工具，可以快速将你的机器学习模型转变为一个易于访问的 Web 界面。

## 使用 Whisper 进行语音转文本

代码相当简单。首先运行以下命令：

```
pip install openai-whisper
```

我们可以加载一个模型并创建一个方法，该方法接收音频文件路径作为输入，并返回转录的文本：

```
import whisper
model = whisper.load_model("base")
def transcribe(file):
    print(file)
    transcription = model.transcribe(file)
    return transcription["text"]
```

## 使用 GPT-3.5 Turbo 的助手

这个助手的原理是，OpenAI 的 API 将被用于处理用户输入，而模型的输出将被用作开发者的指示或用户的输出，如图 3-6 所示。

![](img/e139a42d67cc1deac49105742b54f859_83_0.png)

让我们一步一步地分析图 3-6。首先，ChatGPT 检测到用户输入是一个需要回答的问题：步骤 1 是 QUESTION（问题）。既然我们知道用户输入是一个问题，我们就要求 ChatGPT 回答它。步骤 2 将是给出结果传递给用户。这个过程的目标是让我们的系统理解用户的意图并做出相应的行为。如果意图是执行某个特定操作，我们就能检测到并确实执行它。

可以看到，这是一个状态机。*状态机*用于表示一个系统在有限数量的状态之间切换。状态之间的转换基于特定的输入或条件。

例如，如果我们希望助手能够回答问题，我们可以定义四个状态：

**QUESTION（问题）**

我们检测到用户提出了一个问题。

**ANSWER（回答）**

我们准备好回答这个问题。

**MORE（更多信息）**

我们需要更多信息。

**OTHER（其他）**
