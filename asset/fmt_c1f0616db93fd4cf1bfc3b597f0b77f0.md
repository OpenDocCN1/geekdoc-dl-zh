
# 与文档聊天

```python
st.title("Chat With Document")

for message in st.session_state["langchain_messages"]:
    role = "user" if message.type == "human" else "assistant"
    with st.chat_message(role):
        st.markdown(message.content)
```

作为最后一步，更改应用程序收到问题时调用的链，并为 `session_id` 添加 `config` 参数：

```python
if question:
    with st.chat_message("user"):
        st.markdown(question)
    response = conversational_rag_chain.stream(
        {"input": question}, config={"configurable": {"session_id": "any"}}
    )
    with st.chat_message("assistant"):
        st.write(response["answer"])
```

好的。现在我们有了一个漂亮的界面来与文档交互，并且 AI 能够感知聊天历史。

## 流式传输答案

到目前为止，我们仍然使用 `invoke()` 方法来运行链。让我们尝试流式传输 AI 的答案：

```python
with st.chat_message("user"):
    st.markdown(question)

response = conversational_rag_chain.stream(
    {"input": question}, config={"configurable": {"session_id": "any"}}
)

with st.chat_message("assistant"):
    st.write_stream(response)
```

如果你运行应用程序并向大语言模型传递一个问题，你会注意到响应是一个包含四个键的字典：`input`、`chat_history`、`context` 和 `answer`。

![11 stream response](img/image_rsrc1ZP.jpg)

图 46. 来自 RAG 链的流式响应

如果你决定只对 `answer` 键使用 `write_stream()`，你会从 Python 得到一个 `'generator' object is not subscriptable` 的 `TypeError`：

```python
st.write_stream(response["answer"]) # TypeError
```

要只向用户流式传输答案，你需要调用 `pick()` 方法并传入 `answer` 键，如下所示：

```python
answer_chain = conversational_rag_chain.pick("answer")

response = answer_chain.stream(
    {"input": question}, config={"configurable": {"session_id": "any"}}
)
```

`pick()` 方法过滤返回的输出，只返回你作为参数传递的键的内容。

这样，响应对象现在是一个只返回答案的流：

![11 chat output](img/image_rsrc1ZR.jpg)

图 47. 使用 `pick()` 控制 RAG 链响应

## 切换大语言模型

如果你想更改此应用程序使用的大语言模型，你还需要更改用于向量生成的嵌入模型。

对于 Google Gemini，你可以如下导入 `GoogleGenerativeAIEmbeddings` 模型：

```python
from langchain_google_genai import ChatGoogleGenerativeAI, GoogleGenerativeAIEmbeddings

### llm
GOOGLE_GEMINI_KEY = config("GOOGLE_GEMINI_KEY")
llm = ChatGoogleGenerativeAI(
    model="gemini-1.5-pro-latest", google_api_key=GOOGLE_GEMINI_KEY
)

### embeddings
embeddings = GoogleGenerativeAIEmbeddings(
    google_api_key=GOOGLE_GEMINI_KEY, model="models/embedding-001"
)
```

对于 Ollama，你可以使用社区开发的 `OllamaEmbeddings` 类，如下所示：

```python
from langchain_community.chat_models import ChatOllama
from langchain_community.embeddings import OllamaEmbeddings

### llm
llm = ChatOllama(model="mistral")

### embeddings
embeddings = OllamaEmbeddings(model="mistral")
```

确保在实例化 `ChatOllama` 和 `OllamaEmbeddings` 类时使用相同的模型。

## 总结

本章的代码可在书籍源代码的 `11_Chat_With_Document` 文件夹中找到。

在本章中，你学习了如何使用 LangChain 创建一个与文档聊天的应用程序。

使用 RAG 技术，LangChain 可以用于从文档中检索信息，然后将信息传递给大语言模型。

你需要做的第一件事是处理文档并将其转换为块，然后可以使用嵌入模型将其转换为向量。

# 第 12 章：上传不同类型的文档

既然我们已经可以在 LangChain 中加载和交互 `.txt` 文档了，让我们来改进应用程序，使其也能加载其他文档类型或格式，例如 `.docx` 和 `.pdf`。

要加载不同的文档类型，你需要在 Streamlit 中创建一个文件上传器界面。

在 Streamlit 标题下方，添加如下新代码：

```python
st.title("Ask the Document")

uploaded_file = st.file_uploader("Upload your document: ", type=["pdf", "docx", "txt"])

add_file = st.button("Submit File", on_click=clear_history)

if uploaded_file and add_file:
    process_file(uploaded_file)
```

`st.file_uploader()` 方法创建一个文件上传器输入框，然后我们添加一个按钮来提交文件。

当点击提交按钮时，`clear_history()` 方法将被执行，因此你需要接下来定义这个方法：

```python
def clear_history():
    if "langchain_messages" in st.session_state:
        del st.session_state["langchain_messages"]
```

在 `clear_history()` 函数上方，创建一个名为 `process_file()` 的新函数来处理上传的文件。

这个函数需要检查文档的扩展名以使用正确的加载器：

```python
def process_file(file):
    with st.spinner("File is in process..."):
        data = file.read()
        file_name = os.path.join("./", file.name)
        with open(file_name, "wb") as f:
            f.write(data)
        name, extension = os.path.splitext(file_name)
        if extension == ".pdf":
            from langchain_community.document_loaders import PyPDFLoader
            loader = PyPDFLoader(file_name)
        elif extension == ".docx":
            from langchain_community.document_loaders import Docx2txtLoader
            loader = Docx2txtLoader(file_name)
        elif extension == ".txt":
            from langchain_community.document_loaders import TextLoader
            loader = TextLoader(file_name)
        else:
            st.error("This format is not supported!")
```

LangChain 加载器只是使用 Python 包来加载相应的文档。

你需要安装加载器使用的 PyPDF 和 Docx2txt 包：

```bash
pip install pypdf == 4.2.0 docx2txt == 0.8
```

一旦加载器创建完成，你就可以加载文档并将其分割成块，将块转换为向量，并像之前一样创建链：

```python
docs = loader.load()
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000, chunk_overlap=200
)
chunks = text_splitter.split_documents(docs)
embeddings = OpenAIEmbeddings(openai_api_key=OPENAI_KEY)
vector_store = Chroma.from_documents(chunks, embeddings)
retriever = vector_store.as_retriever()
history_aware_retriever = create_history_aware_retriever(
    llm, retriever, contextualize_prompt
)
rag_chain = create_retrieval_chain(
    history_aware_retriever, question_answer_chain
)
conversational_rag_chain = RunnableWithMessageHistory(
    rag_chain,
    lambda session_id: history,
    input_messages_key="input",
    history_messages_key="chat_history",
    output_messages_key="answer",
)
```

为了使 `conversational_rag_chain` 在函数外部可用，我们需要通过将其保存在 Streamlit 会话状态中来持久化该对象。

我们还显示一条消息，说明文件已成功上传和嵌入：

```python
st.session_state.crc = conversational_rag_chain
st.success("File uploaded and embedded successfully")
```

当用户提出问题时，你可以检查 `st.session_state` 中是否有 `crc` 可用并使用它。

另外，不要忘记调用 `crc` 链的 `pick()` 方法来流式传输答案：

```python
if question:
    with st.chat_message("user"):
        st.markdown(question)
    if "crc" in st.session_state:
        crc = st.session_state["crc"]
        answer_chain = crc.pick("answer")
        response = answer_chain.stream(
            {"input": question}, config={"configurable": {"session_id": "any"}}
        )
        with st.chat_message("assistant"):
            st.write_stream(response)
    else:
        st.error("No document is uploaded. Upload your document first")
```

这里，我们还添加了一个 `else` 语句，以便在尚未上传文档时通知用户。

就是这样。现在你可以上传 `.txt`、`.docx` 或 `.pdf` 文档，并就文档内容提出相关问题。

如果你上传其他类型的文档，Python 将显示“不支持的文档格式”错误。干得好！

## 总结

本章的代码可在书籍源代码的 `12_Uploading_Different_Document_Types` 文件夹中找到。

在本章中，你通过创建一个文件上传界面进一步改进了“与文档聊天”应用程序，然后根据文档类型使用不同的加载器加载文档。

在下一章中，我将向你展示如何与 YouTube 视频聊天。到时见！

# 第 13 章：与 YouTube 视频聊天

既然你已经学会了如何让 AI 与文档交互，让我们继续创建一个“与 YouTube 聊天”的应用程序。

要创建此应用程序，你可以复制第 12 章的完成应用程序，并进行本章所示的更改。

让我们开始吧！

## 添加 YouTube 加载器

“与 YouTube 聊天”应用程序使用 RAG 技术，利用视频的转录数据来增强 LLM。

要获取 YouTube 视频的转录，你需要使用 pip 安装 `youtube-transcript-api` 包，如下所示：

```bash
pip install youtube-transcript-api==0.6.2
```

LangChain 的 YouTube 加载器使用此 API 来获取视频的转录。

在文件顶部，像这样从 LangChain 导入 `YoutubeLoader` 类：

```python
from langchain_community.document_loaders import YoutubeLoader
```

在 Streamlit 标题下方，创建一个 Streamlit 文本输入来替换文件上传器，如下所示：

```python
youtube_url = st.text_input("Input YouTube URL")
if youtube_url:
    process_youtube_url(youtube_url)
```

接下来，创建 `process_youtube_url()` 函数，它将替换 `process_file()` 函数。

你不需要导入不同的加载器来加载文档，而是可以使用 `YoutubeLoader` 从 YouTube URL 创建文档，如下所示：

```python
def process_youtube_url(url):
    with st.spinner("Processing YouTube video..."):
        loader = YoutubeLoader.from_youtube_url(url)
        docs = loader.load()
        text_splitter = RecursiveCharacterTextSplitter(
            chunk_size=1000, chunk_overlap=200
        )
        #... 函数的其余部分
        #...
        st.success("Video processed. Ask your questions")
```

`YoutubeLoader.from_youtube_url()` 方法将获取 YouTube 视频的转录作为文档，然后你可以使用 `text_splitter` 对象将其分割成块。

函数的其余代码相同，只是当 `rag_chain` 创建时，我们显示“视频已处理”的成功消息。

现在使用 `streamlit run` 运行应用程序，传递 URL，并就 YouTube 视频内容提出相关问题。

例如，我传递了我视频的 URL [`youtu.be/Sr4KeW078P4`](https://youtu.be/Sr4KeW078P4)，该视频解释了 JavaScript Promise 语法：

![13 ask youtube result](img/image_rsrc1ZS.jpg)

图 48. 询问 YouTube 应用程序结果

你可以传递 YouTube 短链接或完整链接。它将如上所示工作。

## 处理转录不存在错误

因为 YouTube 音乐视频没有转录，所以当你给应用程序一个这样的视频时，你会得到一个错误：

```
ValueError: Expected IDs to be a non-empty list, got []
```

此错误发生是因为 `YoutubeLoader` 加载了一个空的文档列表，因此该空列表被传递给了 `Chroma.from_documents()` 方法。
