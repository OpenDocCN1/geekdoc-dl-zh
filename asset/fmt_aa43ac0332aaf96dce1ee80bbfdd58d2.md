
# LangChain 应用示例

## 示例 1：使用向量存储检索相关案例

以下代码片段包含一个名为 `retrieve_relevant_cases` 的函数，旨在获取合适的案例。首先，我们定义了嵌入模型、索引名称，并初始化了 Pinecone 客户端。接着，我们创建了一个 `docsearch` 对象用于执行相似性搜索。最后，我们从返回文档的元数据中提取案件名称。

```python
from LangChain.vectorstores import Pinecone
from LangChain.embeddings import OpenAIEmbeddings
from LangChain.embeddings.openai import OpenAIEmbeddings
import pinecone
import os

def retrieve_relevant_cases(query):
    embeddings_model = OpenAIEmbeddings()
    index_name = "legal-documents-search"
    pinecone.init(
        api_key=os.environ["PINECONE_API_KEY"], environment=os.environ["PINECONE_ENV"]
    )
    docsearch = Pinecone.from_existing_index(index_name, embeddings_model)
    docs = docsearch.similarity_search(query)
    sources = [doc.metadata["source"] for doc in docs]
    return sources

if __name__ == "__main__":
    print(retrieve_relevant_cases("Cases about financial loss"))
```

## 示例 2：自动化专家的内部知识问答 - 针对特定控制器手册的聊天

在企业环境中利用大语言模型的一个常见场景，是从各种类型的文本文档（如产品规格、使用文档、网页、演示文稿和内部文档）中提取数据。这些情况下的主要挑战在于处理海量数据，以及不同术语指代同一事物时的不一致性。简单的关键词搜索往往不够用，理解用户问题的语义变得至关重要。为了解决这个问题，LangChain 提供了一系列组件和有效策略来应对语义搜索。

为了说明 LangChain 的能力，让我们考虑一个例子：我们为自动化专家开发一个工具，以加快文档搜索过程。该工具将作为一个聊天机制，允许专家就特定控制器提问。提醒一下，控制器是一种管理过程以实现并维持所需参数的设备。例如，在巧克力制造工厂，可编程逻辑控制器（PLC）充当控制器，通过监控和控制各种设备和流程来维持特定的生产参数（如温度、压力和速度），确保最佳运行和产品质量。此类控制器的文档可能非常庞大，包含大量内容。

目标是为自动化专家提供一个聊天界面，使他们能够快速获取设计和编程所需的信息。

### 将手册分块并加载到 Pinecone 向量存储

让我们探讨使用 LangChain 进行实现的技术细节。控制器手册是一份 40 页的 PDF 文档，因此我们的首要任务是加载文档。由于整个文档太长，无法输入到我们的提示中，我们必须设计一个策略将文档分成可管理的部分。首先，让我们考虑一些有用的导入：

```python
from LangChain.text_splitter import RecursiveCharacterTextSplitter
from LangChain.vectorstores import Pinecone
from LangChain.embeddings import OpenAIEmbeddings
from LangChain.document_loaders import PyPDFLoader
import pinecone
import os
```

加载手册是我们的下一步。为此，我们可以利用 `PyPDFLoader` 类，它现成可用，允许我们轻松加载文档并将其保存为 `Document` 对象：

```python
def embed_and_store_documents():
    loader = PyPDFLoader("Manual_MT655333.pdf")
    manual = loader.load_and_split()
```

现在我们已经加载了 PDF 文件，需要将其分成更小的部分。在 LangChain 中，有一个名为 `RecursiveCharacterTextSplitter` 的文本分割器类可以帮助我们完成这项任务。该分割器根据特定字符分割文本，这些字符如下：`["\n", "\r", " ", ""]`。这种方法背后的原理是尽可能长时间地保持整个段落在一起。这增加了获得语义上紧密相关的文本块的机会。

块大小是指每个部分的最大大小，由长度函数衡量。重叠表示每个相邻部分之间将共享多少个令牌。长度函数决定了如何计算部分的长度。默认情况下，它计算字符数，但通常使用令牌计数器代替。`add_start_index` 参数决定是否将每个部分在原始文档中的起始位置包含在元数据中。

```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=30,
    length_function=len,
    add_start_index=True,
)
```

为了将文档分成更小的部分，我们可以利用 `text_splitter` 对象及其 `split_documents` 方法：

```python
documents = text_splitter.split_documents(documents=manual)
```

完成此步骤后，我们继续嵌入这些块并将其发送到 Pinecone 向量存储：

```python
embeddings_model = OpenAIEmbeddings()
pinecone.init(
    api_key=os.environ['PINECONE_API_KEY'], environment=os.environ['PINECONE_ENV']
)
index_name = 'mt655333-manual'
Pinecone.from_documents(documents, embeddings_model, index_name=index_name)
```

以下是分块、嵌入和将向量推送到 Pinecone 的完整代码：

```python
from LangChain.text_splitter import RecursiveCharacterTextSplitter
from LangChain.vectorstores import Pinecone
from LangChain.embeddings import OpenAIEmbeddings
from LangChain.document_loaders import PyPDFLoader
import pinecone
import os

def embed_and_store_documents():
    loader = PyPDFLoader("Manual_MT655333.pdf")
    manual = loader.load_and_split()
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=500,
        chunk_overlap=30,
        length_function=len,
        add_start_index=True,
    )
    documents = text_splitter.split_documents(documents=manual)
    embeddings_model = OpenAIEmbeddings()
    pinecone.init(
        api_key=os.environ['PINECONE_API_KEY'], environment=os.environ['PINECONE_ENV']
    )
    index_name = 'mt655333-manual'
    Pinecone.from_documents(documents, embeddings_model, index_name=index_name)

if __name__ == '__main__':
    embed_and_store_documents()
```

前面的代码片段使用 `PyPDFLoader` 加载控制器手册。之后，它利用 `RecursiveCharacterTextSplitter` 将文档分割成更小的块。随后，它嵌入这些块并使用 Pinecone 客户端将它们放入向量存储。这使我们能够准备好文档，以便进行下一步，即对手册执行相似性搜索。

### 针对手册的聊天 - 用于相似性搜索的对话检索链

现在让我们探讨聊天机制的实现，该机制允许自动化专家询问有关控制器的信息。为了确保对话流畅，我们必须解决后续查询可能与先前查询相关的问题。为此，我们需要有效地管理对话的记忆。为了检索相关的数据块并有效处理聊天历史记录，我们将使用 `ConversationalRetrievalQAchain`。通过这个类，我们将处理先前的交互并将其整合到当前的聊天中。

```python
from LangChain.embeddings.openai import OpenAIEmbeddings
from LangChain.llms import OpenAI
from LangChain.chat_models import ChatOpenAI
from LangChain.chains import ConversationalRetrievalChain
```

#### 内存处理

最后一步是测试链。需要注意的是，在这种情况下，我们必须在聊天会话期间管理内存。在每个会话开始时，我们将内存设置为空列表。当每个查询发送给聊天助手时，我们将包含查询及其对应答案的元组添加到聊天历史列表中：

```python
if __name__ == "__main__":
    chat_history = []
    query = "Does MT65533 support autotuning?"
    result = retrieve_controllers_info(query, chat_history)
    print(result["answer"])
    print(result["source_documents"])
    chat_history.append((query, result["answer"]))
    query = "Which methods exactly?"
    result = retrieve_controllers_info(query, chat_history)
    print(result["answer"])
    print(result["source_documents"])
```

以下对话是上述后端应用程序的结果。此外，根据设计，可能需要添加由 `docsearch` 对象返回的手册相关片段。

*自动化专家：MT65533 支持自动调谐吗？*

*AI：是的，MT65533 控制器支持自动调谐技术，以自动确定最佳控制参数。*

*自动化专家：具体是哪些方法？*

*AI：MT65533 控制器支持的自动调谐方法包括继电器反馈、Ziegler-Nichols 前馈控制、自适应控制和模糊逻辑控制。*

以下是完整的参考代码：

```python
from LangChain.embeddings.openai import OpenAIEmbeddings
from LangChain.llms import OpenAI
from LangChain.chat_models import ChatOpenAI
from LangChain.chains import ConversationalRetrievalChain
from LangChain.vectorstores import Pinecone
import pinecone
import os

pinecone.init(
    api_key=os.environ["PINECONE_API_KEY"], environment=os.environ["PINECONE_ENV"]
)

def retrieve_controllers_info(query, chat_history):
    embeddings_model = OpenAIEmbeddings()
    index_name = "mt655333-manual"
    docsearch = Pinecone.from_existing_index(index_name, embeddings_model)
    qa = ConversationalRetrievalChain.from_llm(
        OpenAI(temperature=0),
        docsearch.as_retriever(),
        return_source_documents=True,
        condense_question_llm=ChatOpenAI(temperature=0, model="gpt-3.5-turbo"),
    )
    return qa({"question": query, "chat_history": chat_history})

if __name__ == "__main__":
    chat_history = []
    query = "Does MT65533 support autotuning?"
    result = retrieve_controllers_info(query, chat_history)
    print(result["answer"])
    print(result["source_documents"])
    chat_history.append((query, result["answer"]))
    query = "Which methods exactly?"
    result = retrieve_controllers_info(query, chat_history)
    print(result["answer"])
    print(result["source_documents"])
```

此代码片段首先初始化 Pinecone 客户端，然后定义 `retrieve_controllers_info` 函数。该函数接受 `query` 和 `chat_history` 作为输入参数，并利用 `ConversationalRetrievalChain` 在向量存储上执行相似性搜索并生成答案。在主函数中，通过将 `query` 和 `chat_history` 传递给 `retrieve_controllers_info` 函数来测试解决方案。对话内存的管理由开发者自行决定。

## 示例 3：使用 LangChain Agent 进行市场研究

以下示例说明了如何利用 LangChain 的代理来执行市场研究。此过程包括理解任务、制定执行策略以及实施具体操作。

在此示例中，我们将使用 LangChain 的代理组件。我们将赋予代理使用 SERP API 作为搜索引擎的能力。SERP API 本质上是一个开发者可以用来访问和提取搜索引擎结果页面数据的工具。代理将利用 Open AI 模型来规划所有必要的步骤。它将识别要搜索的相关数据，验证 API 输出的准确性，并汇编结果以向用户提供答案。

由于 LangChain 提供了所有必要的工具，此功能的实现将简单明了。让我们从导入必要的模块和库开始：

```python
from LangChain.agents import load_tools
from LangChain.agents import initialize_agent
from LangChain.agents import AgentType
from LangChain.llms import OpenAI
import os
```

为了使用 SERP API，我们需要注册并获取 `serp_api_key`：

```python
serpapi_api_key = os.environ['SERPAPI_API_KEY']
llm = OpenAI(temperature=0)
```

我们正在为代理配备 SERP API 和一个 LLM。这些工具使代理能够生成准确而全面的答案：

```python
tools = load_tools(["serpapi"], llm=llm)
```

现在我们已经准备好了工具列表，让我们使用 `zero-shot-react-agent`。这种类型的代理使用 *ReAct* [13] 范式，根据工具的描述来确定最合适的工具。*ReAct* 的名称来源于 *推理* 和 *行动* 两个词的组合。该框架使用推理组件来识别需要执行的任务并评估观察结果。然后它利用行动组件来执行任务。*ReAct* 是一种通用范式，用于将推理和行动与语言模型相结合，以解决各种语言推理和决策任务。

```python
agent = initialize_agent(tools, llm, agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION, verbose=True)
```

要开始，我们首先需要初始化代理。我们通过提供一组可用的工具、推理 LLM 并指定 *ReAct* 代理类型来完成此操作。此外，我们可以设置 `verbose` 参数来确定代理是否应提供其操作的逐步描述。一旦代理初始化完成，我们就可以请求它解决问题。
