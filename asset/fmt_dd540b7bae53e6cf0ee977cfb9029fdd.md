
```json
"prompts": [
    "System: You are an AI chatbot having a conversation with a human. Use the following context to understand the human question. Do not include emojis in your answer. \nHuman: When was the last FIFA World Cup held?\nAI: The last FIFA World Cup was held in 2022. \n\nHuman: Multiply the year by 2"
]
```

如你所见，`RunnableWithMessageHistory` 将历史记录注入到了你在提示中放置 `MessagesPlaceholder()` 的位置。

### 显示聊天历史

要显示聊天历史，你需要在 `st.write()` 方法下方添加一个 `for` 循环：

```python
st.write(response.content)

for message in st.session_state["langchain_messages"]:
    if message.type == "human":
        st.write("Question: " + message.content)
    else:
        st.write("Answer: " + message.content)
```

上面的 `for` 循环遍历 `st.session_state["langchain_messages"]` 列表。

我们还检查消息的类型，以便在消息内容前添加“Question”和“Answer”字符串。

现在你应该会看到如下所示的聊天历史：

![9 聊天历史](img/image_rsrc1ZD.jpg)

图 37. 显示的聊天历史

到目前为止做得很好！

### 使用 Streamlit 聊天输入克隆 ChatGPT

既然我们已经为应用程序添加了聊天历史，我们就可以借助 Streamlit 创建一个类似 ChatGPT 的界面。

你需要使用 `chat_input` 而不是 `text_input` 作为文本框，如下所示：

```python
question = st.chat_input("Your Question")
```

接下来，使用 `with st.chat_message()` 方法并传递角色 `'user'` 来写下问题：

```python
question = st.chat_input("Your Question")

if question:
    with st.chat_message("user"):
        st.markdown(question)
```

然后将 `invoke()` 调用替换为 `stream()`，如下所示：

```python
if question:
    with st.chat_message("user"):
        st.markdown(question)
    response = chain_with_history.stream(
        {"input": question}, config={"configurable": {"session_id": "any"}}
    )
```

在写入响应时，你需要使用 `with st.chat_message()` 并将 `'assistant'` 角色传递给该方法：

```python
response = chain_with_history.stream(
        {"input": question}, config={"configurable": {"session_id": "any"}}
    )
    with st.chat_message("assistant"):
        st.write_stream(response)
```

最后，你需要在页面标题下方显示聊天历史，如下所示：

```python
st.title("Q & A With AI")

for message in st.session_state["langchain_messages"]:
    role = "user" if message.type == "human" else "assistant"
    with st.chat_message(role):
        st.markdown(message.content)
```

你可以通过检查 `message.type` 的值来确定消息的角色。

再次运行应用程序，你将看到如下所示的输出：

![9 chatgpt 克隆](img/image_rsrc1ZE.jpg)

图 38. 一个更简单的 ChatGPT 克隆

现在你有了一个看起来就像 ChatGPT 的合适 AI 聊天应用程序。太棒了！

### 总结

本章的代码可在书籍源代码的 `09_Chat_History` 文件夹中找到。

在本章中，你学习了如何使用 LangChain 的 `RunnableWithMessageHistory` 类将聊天历史注入到提示中。

添加聊天历史使 AI 能够根据之前的消息将你的问题置于上下文中。

将聊天历史与 Streamlit 用户界面相结合，你可以轻松创建一个类似于 ChatGPT 的应用程序。

第 10 章：AI 代理与工具

AI 智能体是一种能够通过一系列操作来解决任务的思考型软件。它使用大语言模型作为推理引擎来规划和执行操作。

你需要做的就是给智能体一个具体的任务。智能体将处理该任务，确定解决它所需的操作，然后执行这些操作。

智能体还可以使用工具在现实世界中采取行动，例如在互联网上搜索特定信息。

以下是一张帮助你理解智能体概念的示意图：

![10 llm agents](img/image_rsrc1ZF.jpg)

图 39. 大语言模型智能体示意图

并非所有大语言模型都能创建智能体，因此需要像 GPT-4、Gemini 1.5 Pro 或 Mistral 这样的高级模型。

接下来，我将向你展示如何使用 LangChain 创建一个智能体。

## 创建 AI 智能体

创建一个名为 `react_agent.py` 的新 Python 文件，并导入以下模块：

```python
from decouple import config
from langchain import hub
from langchain.agents import create_react_agent, AgentExecutor
from langchain_community.agent_toolkits.load_tools import load_tools
from langchain_google_genai import ChatGoogleGenerativeAI
```

`config` 和 `ChatGoogleGenerativeAI` 之前已经使用过，但其余的是用于创建 AI 智能体的新模块。

`hub` 模块用于从 LangChain 社区中心检索提示词。你可以访问该中心：[`smith.langchain.com/hub`](https://smith.langchain.com/hub)

LangChain 社区中心是一个开放的提示词集合，你可以在项目中免费使用。

`create_react_agent` 模块创建一个使用 ReAct 提示词的智能体，而 `AgentExecutor` 管理智能体的执行，例如处理输入、生成响应和更新智能体的状态。

`load_tools` 模块用于加载 LangChain 中可用的工具。

接下来，初始化 `llm` 并从中心获取提示词，如下所示：

```python
OPENAI_KEY = config("OPENAI_KEY")
llm = ChatOpenAI(model="gpt-4o", api_key=OPENAI_KEY)
prompt = hub.pull("hwchase17/react")
```

`hub.pull()` 方法从 LangChain 中心的仓库中检索提示词。这里，我们使用用户 `"hwchase17"` 创建的 `"react"` 提示词。

如果你想查看该提示词，可以访问 [`smith.langchain.com/hub/hwchase17/react`](https://smith.langchain.com/hub/hwchase17/react)

接下来，加载我们想提供给大语言模型的工具，然后创建智能体执行器对象，如下所示：

```python
tools = load_tools(["wikipedia", "ddg-search", "llm-math"], llm)
agent = create_react_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)
```

我们为智能体提供了三个工具：

1. `wikipedia` 用于访问和总结维基百科文章
2. `ddg-search` 用于使用 DuckDuckGo 搜索引擎搜索互联网
3. `llm-math` 用于计算数学方程式

要正确运行这些工具，你需要使用 `pip` 安装相应的包：

```bash
pip install wikipedia==1.4.0 duckduckgo-search==6.1.2 numexpr==2.10.0
```

`numexpr` 包是 `llm-math` 在后台使用的。

安装完成后，通过添加输入提示并调用 `invoke()` 方法来完成智能体：

```python
question = input("Give me a task: ")
agent_executor.invoke({"input": question})
```

AI 智能体现在就完成了。

你可以使用 Python 运行该智能体，如下所示：

```bash
python react_agent.py
```

现在给智能体一个任务来完成，例如“美国的第一任总统是谁？”

由于在 `AgentExecutor` 中将 `verbose` 参数设置为 `True`，你将看到大语言模型进行的推理过程：

![10 agent running](img/image_rsrc1ZG.jpg)

图 40. 大语言模型智能体推理与执行操作

智能体在得出最终答案之前会执行多个操作：

![10 agent finish](img/image_rsrc1ZH.jpg)

图 41. 大语言模型智能体完成任务

现在显示这些输出是因为我们使用了 `verbose` 参数。

你可以通过调用 `stream()` 方法而不是 `invoke()` 来显示智能体采取的步骤，然后检查返回响应中的特定键：

```python
### 关闭 verbose 以避免污染命令行
agent_executor = AgentExecutor(agent=agent, tools=tools)

question = input("Give me a task: ")

### 调用 stream() 而不是 invoke()
response = agent_executor.stream({"input": question})

### 智能体操作
if "actions" in response:
    for action in response["actions"]:
        print(f"Calling Tool: `{action.tool}` with input `{action.tool_input}`")

### 观察结果
elif "steps" in response:
    for step in response["steps"]:
        print(f"Tool Result: `{step.observation}`")

### 最终结果
elif "output" in response:
    print(f'Final Output: {response["output"]}')
else:
    raise ValueError()

print("---")
```

现在，如果你再次运行智能体，将只显示操作、步骤和最终输出。为简洁起见，下面省略了摘要：

```
Give me a task: Who was the first president of America?

Calling Tool: `wikipedia` with input `first president of the United States`
---
Tool Result: `Page: George Washington
Summary: ...
Page: President of the United States
Summary: ...
---
Calling Tool: `wikipedia` with input `first president of the United States`
---
Tool Result: `Page: George Washington
Summary: ...
Page: President of the United States
Summary: ...
---
Final Output: George Washington was the first president of the United States.
---
```

如果你使用另一个模型，如 GPT-4o，你可能会直接得到最终输出：

```
Give me a task: Who was the first president of America?

Final Output: The first president of America was George Washington.
---
```

这是因为大语言模型在其训练数据中已经有了答案，所以它决定直接回答。

### 为智能体添加 Streamlit UI

既然智能体已经运行，你可以添加 Streamlit UI 来改善用户体验。

你只需要添加一个 `chat_input` 来接受任务，然后按如下方式编写问题和答案：

```python
import streamlit as st

### ... 其他代码

agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

st.title("AI Agent")

question = st.chat_input("Give me a task: ")

if question:
    with st.chat_message("user"):
        st.markdown(question)
    with st.chat_message("assistant"):
        for response in agent_executor.stream({"input": question}):
            # 智能体操作
            if "actions" in response:
                for action in response["actions"]:
                    st.write(f"Calling Tool: `{action.tool}` with input `{action.tool_input}`")
            # 观察结果
            elif "steps" in response:
                for step in response["steps"]:
                    st.write(f"Tool Result: `{step.observation}`")
            # 最终结果
            elif "output" in response:
                st.write(f'Final Output: {response["output"]}')
            else:
                raise ValueError()
            st.write("---")
```

因为输出是写在 Streamlit UI 上的，所以在开发过程中打开 `AgentExecutor` 中的 `verbose` 参数是可以的。

使用 Streamlit 运行应用程序：

```bash
streamlit run app.py
```

你现在可以问各种各样的问题，看看大语言模型是否能使用可用的工具。

如果你问“今天伦敦的天气怎么样？”，大语言模型应该使用 DuckDuckGo 搜索来获取伦敦最新的天气信息：

![10 agent search](img/image_rsrc1ZJ.jpg)

图 42. 大语言模型智能体进行搜索

如果你问一个数学问题，比如“5 的 2 次方，然后乘以 6 加 3 的和”，智能体应该使用 `llm-math` 工具：

![10 agent math](img/image_rsrc1ZK.jpg)

图 43. 大语言模型智能体进行数学计算

此外，AI 智能体还可以使用多种工具来完成一项任务。

如果你问“《哈利·波特》首次出版是什么时候？将年份加 2”，那么智能体将执行以下步骤：
