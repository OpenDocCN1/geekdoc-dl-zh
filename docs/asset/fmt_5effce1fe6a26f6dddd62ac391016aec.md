
`embeddings = OpenAIEmbeddings(openai_api_key=OPENAI_KEY)`

`vector_store = Chroma.from_documents(chunks, embeddings)`

`retriever = vector_store.as_retriever()`

`history_aware_retriever = create_history_aware_retriever(llm, retriever, contextualize_prompt)`

`rag_chain = create_retrieval_chain(history_aware_retriever, question_answer_chain)`

`conversational_rag_chain = RunnableWithMessageHistory(rag_chain, lambda session_id: history, input_messages_key="input", history_messages_key="chat_history", output_messages_key="answer")`

要使 `conversational_rag_chain` 可在外部函数中使用，我们需要通过将其保存在 Streamlit 会话状态中来实现持久化。

我们还显示一条消息，说明文件已成功上传并嵌入：

`st.session_state.crc = conversational_rag_chain`

`st.success("文件上传并嵌入成功")`

当用户提出问题，你可以检查 `crc` 是否在 `st.session_state` 中，并使用它。

同时，别忘了调用 `crc` 链的 `pick()` 方法来流式传输答案：

```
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
        st.error("未上传文档。请先上传文档")
```

在这里，我们还添加了一个 `else` 语句，以通知用户尚未上传文档。

就这样。现在你可以上传一个 `.txt`、`.docx` 或 `.pdf` 文档，并就文档内容提出相关问题。

如果你上传其他类型的文档，Python 将显示“不支持的文档格式”错误。做得好！

## 摘要

本章的代码可在书籍源代码的 `12_Uploading_Different_Document_Types` 文件夹中找到。

在本章中，你通过创建一个上传文件的界面进一步改进了 Chat With Document 应用程序，然后根据文档类型使用不同的加载器加载文档。

在下一章中，我将向你展示如何与 YouTube 视频聊天。那里见！

# 第十三章：与 YouTube 视频聊天

现在你已经学会了如何让 AI 与文档交互，让我们继续创建一个 Chat with YouTube 应用程序。

要创建此应用程序，你可以从第十二章复制完成的程序，并根据本章所示进行更改。

让我们开始吧！

## 添加 YouTube 加载器

Chat With YouTube 应用程序使用 RAG 技术通过视频的文本数据增强 LLM。

要获取 YouTube 视频的文本，你需要使用 `pip` 安装 `youtube-transcript-api` 包，如下所示：

`pip install youtube-transcript-api==0.6.2`

此 API 由 LangChain 的 YouTube 加载器用于获取视频的文本。

在文件顶部，从 LangChain 导入 `YoutubeLoader` 类，如下所示：

`from langchain_community.document_loaders import YoutubeLoader`

在 Streamlit 标题下方，创建一个 Streamlit 文本输入来替换文件上传器，如下所示：

`youtube_url = st.text_input("输入 YouTube URL")`

```
if youtube_url:
    process_youtube_url(youtube_url)
```

接下来，创建 `process_youtube_url()` 函数，该函数替换 `process_file()` 函数。

而不是导入不同的加载器来加载文档，你可以使用 `YoutubeLoader` 从 YouTube URL 创建文档，如下所示：

```
def process_youtube_url(url):
    with st.spinner("处理 YouTube 视频..."):
        loader = YoutubeLoader.from_youtube_url(url)
        docs = loader.load()
        text_splitter = RecursiveCharacterTextSplitter(
            chunk_size=1000, chunk_overlap=200
        )
        #... 函数其余部分
        #...
        st.success("视频处理完成。提出您的问题")
```

`YoutubeLoader.from_youtube_url()` 方法将获取 YouTube 视频的文本记录作为文档，然后您可以使用 `text_splitter` 对象将其拆分为块。

函数的其余代码与之前相同，只是在创建 `rag_chain` 时，我们显示了“视频处理”成功消息。

现在运行应用程序，使用 `streamlit run`，传递 URL，并询问与 YouTube 视频内容相关的相关问题。

例如，我传递了视频的 URL 到 [`youtu.be/Sr4KeW078P4`](https://youtu.be/Sr4KeW078P4)，该 URL 解释了 JavaScript Promise 语法：

![13 询问 YouTube 结果](img/langchain-programming-for-beginners-image_rsrc1ZS.jpg)

图 48. 询问 YouTube 应用程序结果

您可以传递 YouTube 短链接或完整链接。它将按上述方式工作。

## 处理不存在文本记录错误

由于 YouTube 音乐视频没有文本记录，当您将其提供给应用程序时，您会得到一个错误：

`ValueError: 预期 ID 列表非空，但得到 []`

这个错误发生是因为 `YoutubeLoader` 加载了一个空的文档列表，因此这个空列表被传递到 `Chroma.from_documents()` 方法中。

为了防止此错误，在运行进一步处理之前，您需要检查 `docs` 变量是否不为空：

```
if docs:
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=1000, chunk_overlap=200
    )
    chunks = text_splitter.split_documents(docs)
    # ...
    st.session_state.crc = conversational_rag_chain
    st.success("视频处理完成。提出您的问题")
else:
    st.error("视频没有文本记录。请尝试另一个视频")
```

这样，当视频没有文本记录时，会显示错误消息，而 ChromaDB 不会抛出错误：

![13 无文本记录](img/langchain-programming-for-beginners-image_rsrc1ZT.jpg)

图 49. 未检测到文本记录

没有文本记录，我们无法生成向量数据。

## 摘要

本章的代码可在书籍源代码的 `13_Chat_With_Youtube` 文件夹中找到。

在本章中，你学习了如何创建一个使用 URL 获取 YouTube 视频文本记录的 Chat With YouTube 应用程序，然后将文本记录转换为向量，这些向量可以用来增强 LLM 的知识。

通过使用 AI，您可以在不观看视频的情况下请求长视频的关键点或摘要。

# 第十四章：使用多模态消息与图像交互

现在我们能够加载不同类型的文档，让我们继续制作让 AI 理解图像。

## 理解多模态消息

多模态消息是使用多种通信模式进行交流的消息。

人类已知的信息交流模式有：

| 文本 |
| --- |
| 视频 |
| 音频 |
| 图像 |

高级模型如 GPT-4 和 Gemini Pro 已经具备视觉能力，这意味着模型可以“看到”图像并回答有关它们的问题。

通过发送多模态消息，我们可以使用 AI 与图像交互，例如询问图像中有多少人或图像中的主导颜色是什么。

让我们学习如何使用 LangChain 创建这样的应用程序。

## 在 LangChain 中发送多模态消息

要在 LangChain 中发送多模态消息，您只需调整提示模板，并将人类消息传递为一个列表而不是一个字符串。

首先，创建一个名为 `handle_image.py` 的新文件，导入所需的包，并定义要使用的 LLM，如下所示：

```
from decouple import config
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
import base64

OPENAI_KEY = config("OPENAI_KEY")
llm = ChatOpenAI(model="gpt-4o", api_key=OPENAI_KEY)
```

将使用 `base64` 模块以 base 64 格式编码图片。

在 `llm` 变量下方编写编码图片的函数：

```
def encode_image(image_path):
    with open(image_path, "rb") as image_file:
        return base64.b64encode(image_file.read()).decode("utf-8")

image = encode_image("./image-1.jpg")
```

您可以将您电脑上的任何图片传递给 `encode_image()` 函数。只需确保图片中不包含任何敏感数据。

编码后的图片可以按如下方式传递到聊天提示模板中：

```
prompt = ChatPromptTemplate.from_messages(
    [
        ("system", "您是一个能够详细描述图片的有用助手。"),
        (
            "human",
            [
                {"type": "text", "text": "{input}"},
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:image/jpeg;base64,{image}",
                        "detail": "low",
                    },
                },
            ],
        ),
    ]
)
```

在上面的模板中，您可以看到有两个消息作为人类消息传递：问题的 `"text"` 和图片的 `"image_url"`。

我们可以传递一个公开的图片 URL，例如 `'https://'`，但在这里我们使用 `data:image` URI，因为我们是从电脑上传图片。

在幕后，LangChain 自动将消息转换为多模态消息。

从提示和 `llm` 创建链，并请求用户输入：

```
chain = prompt | llm
response = chain.invoke({"input": "在这张图片上您看到了什么？"})
print(response.content)
```

LLM 将处理图片，然后给出适当的答案。

## 添加 UI 和聊天历史

现在您可以使用语言模型对图片提出问题，让我们通过添加网页界面和聊天历史来改进应用程序。

如往常一样，首先导入添加网页界面和历史的所需包：

```
from decouple import config
from langchain_openai import ChatOpenAI
import streamlit as st

# 添加来自 langchain_core.prompts 的历史记录
from langchain_community.chat_message_histories import StreamlitChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory
import os, base64
```

接下来，您需要实例化 Streamlit 聊天历史并升级链以包括聊天历史，类似于第九章。

您还需要创建一个 `process_image()` 函数，该函数将编码图片并将其存储在会话状态中：

```
history = StreamlitChatMessageHistory()
chain = prompt | llm
chain_with_history = RunnableWithMessageHistory(
    chain,
    lambda session_id: history,
    input_messages_key="input",
    history_messages_key="chat_history",
)

def process_image(file):
    with st.spinner("处理图像..."):
        data = file.read()
        file_name = os.path.join("./", file.name)
        with open(file_name, "wb") as f:
            f.write(data)
        image = encode_image(file_name)
        st.session_state.encoded_image = image
        st.success("图像已编码。提出你的问题")
```

下一步是创建一个清除聊天历史的函数，然后使用 Streamlit 创建一个文件上传器。

当上传图像时，使用 `process_image()` 函数处理该图像：

```
def clear_history():
    if "langchain_messages" in st.session_state:
        del st.session_state["langchain_messages"]

st.title("与图像聊天")
uploaded_file = st.file_uploader("上传你的图像: ", type=["jpg", "png"])
add_file = st.button("提交图像", on_click=clear_history)

if uploaded_file and add_file:
    process_image(uploaded_file)
```

在将图像编码并保存在会话状态后，你只需要显示聊天历史，创建聊天输入，并运行 `chain_with_history.stream()` 方法以流式传输答案。

这部分与之前的应用类似：

```
for message in st.session_state["langchain_messages"]:
    role = "user" if message.type == "human" else "assistant"
    with st.chat_message(role):
        st.markdown(message.content)

question = st.chat_input("你的问题")
if question:
    with st.chat_message("user"):
        st.markdown(question)
    if "encoded_image" in st.session_state:
        image = st.session_state["encoded_image"]
        response = chain_with_history.stream(
            {"input": question, "image": image},
            config={"configurable": {"session_id": "any"}},
        )
        with st.chat_message("assistant"):
            st.write_stream(response)
    else:
        st.error("未上传图像。请先上传图像。")
```

当没有图像时，显示错误消息“未上传图像。请先上传图像。”

现在运行应用程序，使用 `streamlit run` 命令，你可以询问关于你上传的图像的问题。

我在下面的示例中使用了一个来自 [`g.codewithnathan.com/lc-image`](https://g.codewithnathan.com/lc-image) 的图像：

![14 聊天图像](img/langchain-programming-for-beginners-image_rsrc1ZU.jpg)

图 50. 与图像聊天结果

尝试询问一些特定细节，例如图像中可以看到多少人，或者图像中哪种颜色占主导地位。

## Ollama 多模态消息

如果你想向 Ollama 发送多模态消息，你需要下载一个支持该消息格式的模型，例如 `bakllava` 和 `llava`。

你可以运行命令 `ollama pull bakllava` 将模型下载到你的机器上。请注意，这两个模型都需要 8GB 的 RAM 才能正常运行，没有任何问题。

要向 Ollama 发送多模态消息，你需要确保 `image_url` 键包含以下字符串值：

```
{
    "type": "image_url",
    "image_url": f"data:image/jpeg;base64,""{image}"",
},
```

但再次强调，LangChain 端存在一个错误，将 `image_url` 键转换为字典，并在该字典中添加一个 `url` 键。
