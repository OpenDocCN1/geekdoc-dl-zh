
`retrieved_docs = retriever.invoke(query)`

`retrieved_docs_str = ";".join([doc.page_content for doc in retrieved_docs])`

`chain = prompt_template | llm`

`rag_response = chain.invoke({"question": query, "context": retrieved_docs_str})`

**清单 7.3** 智能体 RAG：RAG 设置（来源：`07_AgenticSystems\10_agentic_rag.py`）

清单 7.4 展示了路由器——这个构建块用于检查是否需要互联网搜索工具，或者是否可以直接使用 RAG 的输出。在这个简单的例子中，路由器被实现为一个基本的 if-else 语句。

```
if rag_response.content == "insufficient information":
    print("using search tool")
    final_response = search_tool.invoke({"query": query})
    final_response_str = ";".join([doc['content'] for doc in final_response])
    final_response = chain.invoke({"question": query, 
                                     "context": final_response_str})
else:
    print("using vector store")
    final_response = rag_response.content
final_response
```

相对论，在物理学的语境下，指的是阿尔伯特·爱因斯坦提出的描述空间与时间关系的科学理论。它包含两个主要理论：狭义相对论和广义相对论。狭义相对论于 1905 年提出，基于两个关键假设：物理定律在所有惯性参考系中都是相同的，以及真空中的光速对所有观察者来说都是恒定的，无论他们的运动状态如何。广义相对论于 1915 年发表，将这些概念扩展到包括引力对时空结构的影响。总的来说，这些理论对我们理解宇宙有着深远的影响，并且已经通过无数实验得到了证实。

**清单 7.4** 智能体 RAG：路由器逻辑（来源：`07_AgenticSystems\agentic_rag.py`）

以上就是我们对智能体 RAG 系统的简单实现！

在下一节中，你将学习 ReAct——一种智能体根据先前步骤的结果进行迭代推理和行动的范式。

### 7.3.2 ReAct

ReAct 是一种结合了推理和行动的技术。这种结合使你能够改进大语言模型与信息及其环境的交互方式。

在推理阶段，会生成思考。在行动阶段，会使用工具来执行任务。这种方法对于智能体系统非常有价值，因为模型必须根据给定的上下文决定下一步行动。让我们更详细地分解这两个任务：

*   推理步骤

    模型可以将一个复杂问题分解为更小的步骤，这提高了模型决策的准确性和透明度。例如，如果一个模型需要从数据库中检索信息，它可能首先决定需要什么具体信息，概述为什么需要这些信息，然后采取相应行动。

*   基于推理的行动

    在推理完一个问题后，模型会决定一个行动，例如检索数据、制定答案或更新其计划。因此，ReAct 通过结合规划和行动，为多步骤过程带来了结构和连贯性，这样模型就不会只产生孤立的输出，而是遵循某种逻辑进程。

让我们看看 ReAct 在实践中是如何工作的。你可以在 `07_AgenticSystems\20_react.py` 中找到示例代码。在这个场景中，我们想检查智能体是否能“知道”已经讨论过的事情。此外，智能体将能够选择一个工具来达到某个目标。

如清单 7.5 所示，我们将加载脚本所需的包。这个包列表中的新成员是 `MemorySaver` 和 `create_react_agent`。`MemorySaver` 使智能体能够检索一些记忆，这对于较长的对话很有帮助，这样智能体就可以参考之前的讨论。使用 `create_react_agent`，我们可以轻松地设置一个 ReAct 智能体。有了这些包，我们就可以开始了。

```
#%% packages
from langchain_groq import ChatGroq
from langchain_community.tools.tavily_search import TavilySearchResults
from langchain_core.messages import HumanMessage
from langgraph.checkpoint.memory import MemorySaver
from langgraph.prebuilt import create_react_agent
from dotenv import load_dotenv, find_dotenv
load_dotenv(find_dotenv(usecwd=True))
```

**清单 7.5** ReAct 智能体：所需包（来源：`07_AgenticSystems\20_react.py`）

现在，我们可以设置实际的智能体了。如清单 7.6 所示，我们的智能体将依赖于一个 `model`、一个 `checkpointer` 和一个或多个 `tools`。在这个简单的例子中，我们只提供一个工具。`tools` 以列表形式传递。使用 `TavilySearchResults` 工具，可以在需要时搜索互联网。

```
#%% Create the agent
memory = MemorySaver()
model = ChatGroq(model_name="llama-3.1-70b-versatile")
search = TavilySearchResults(max_results=2)
tools = [search]
```

**清单 7.6** ReAct 智能体：智能体辅助工具（来源：`07_AgenticSystems\20_react.py`）

现在，我们将基于 `model`、`tools` 和 `checkpointer` 设置一个 `create_react_agent` 实例，如下所示：

```
agent_executor = create_react_agent(model=model, 
                                    tools=tools, 
                                    checkpointer=memory)
```

很好！当我们调用智能体时，必须传递一个包含 `thread_id` 的 `configuration`。这一步允许我们管理多个对话，如下所示：

```
#%% Set up the configuration
config = {"configurable": {"thread_id": "abc123"}}
```

准备好看看智能体的实际运行了吗？如清单 7.7 所示，调用 `agent_executor` 并传递一条用户消息。

```
#%% Invoke the agent
agent_executor.invoke(
    {"messages": [("user", "My name is Bert Gollnick, I am a trainer and data scientist. I live in Hamburg")]}, config
)
{'messages': [     HumanMessage(content='My name is Bert Gollnick, I am …',
                          AIMessage(content='', …),
                   ToolMessage(content=…),
…]}
```

**清单 7.7** ReAct 智能体：智能体执行（来源：`07_AgenticSystems\20_react.py`）

消息堆栈被打印到屏幕上。注意，在我们的消息之后返回了一条 AI 消息，并且调用了一个工具来获取关于作者的更多信息。

这些消息最终会进入 `memory`。为了稍后提取这些消息，你必须通过编写一个新函数来路由 `memory` 对象，如清单 7.8 所示。

```
#%% function for extracting the last message from the memory
def get_last_message(memory, config):
    return memory.get_tuple(config=config).checkpoint['channel_values']['messages'][-1].model_dump()['content']
```

**清单 7.8** ReAct 智能体：获取消息的函数（来源：`07_AgenticSystems\20_react.py`）

现在，我们通过询问智能体关于作者的姓名和居住地来检验它是否能记住信息，如代码清单 7.9 所示。虽然这个测试听起来微不足道，但到目前为止我们设置的所有系统都无法记住之前的交互。

```
#%% check whether the model can remember me
agent_executor.invoke(
    {"messages": ("user", "What is my name and in which country do I live?")}, config
)
get_last_message(memory, config)
Your name is Bert Gollnick, and based on the information provided earlier, you live in Hamburg, Germany.
```

**代码清单 7.9** ReAct 智能体：调用 (来源：`07_AgenticSystems\20_react.py`)

太棒了！我们的智能体现在有了记忆，可以回忆起之前交互中的信息。但接下来才是真正的精彩之处。让我们问问模型，它能在互联网上找到关于作者的哪些信息。智能体需要做什么来完成这个任务？它需要回忆作者的全名，然后思考是否有可用的工具有助于解决这个任务。幸运的是，我们的智能体可以使用我们提供的网络搜索工具。它将使用该工具，分析结果，并希望能展示出它可以找到关于作者的信息，如代码清单 7.10 所示。

```
#%% check if it is possible to find me on the internet
agent_executor.invoke(
    {"messages": ("user", "What can you find about me on the internet")},
    config
)
get_last_message(memory, config)
'Based on the search results, it appears that you, Bert Gollnick, are a data scientist with expertise in renewable energies, particularly wind energy. You have worked for a leading wind turbine manufacturer and have applied data science to this field. You also have a background in Aeronautics and Economics. Additionally, you are a Udemy instructor and have courses available for enrollment on the platform.'
```

**代码清单 7.10** ReAct 智能体：调用 (来源：`07_AgenticSystems\20_react.py`)

我们也可以通过调用 `memory.list()` 来查看存储在记忆中的所有信息，如代码清单 7.11 所示。

```
# %% get the complete list of messages
list(memory.list(config=config))
[CheckpointTuple(config={'…'}),
 CheckpointTuple(config={'…'}),
 …
]
```

**代码清单 7.11** ReAct 智能体：记忆 (来源：`07_AgenticSystems\20_react.py`)

在本节中，你了解了一个在整个对话过程中记忆信息的重要功能。这个功能（以及其他功能）在特定的智能体框架中可用。我们将从 LangChain 的创建者开发的一个框架开始：LangGraph。

## 7.4 智能体框架：LangGraph

LangGraph ([`langchain-ai.github.io/langgraph/`](https://langchain-ai.github.io/langgraph/)) 是一个动态框架，旨在简化 AI 驱动应用程序中复杂工作流的创建、可视化和管理。其核心是，LangGraph 为开发人员和研究人员提供了简化任务编排的工具，使他们能够为语言模型和其他生成式 AI 组件构建模块化、高效且可解释的管道。

LangGraph 使用有向无环图（DAG）来构建和执行工作流。LangGraph 工作流中的每个节点代表一个任务，例如提示语言模型、运行计算或调用外部 API。节点之间的边定义了依赖关系和数据流，确保任务按正确的顺序执行。使用 LangGraph，你可以对工作流保持高度控制，这使得该框架相当稳定可靠。

这种基于图的方法提供了几个优势，例如：

*   模块化：每个节点封装特定的功能或任务，使工作流易于构建、调试和重用。

*   透明性：工作流的可视化表示阐明了数据和任务如何相互连接，提供了对整个过程的洞察。

*   可扩展性：LangGraph 支持分支和并行，能够开发可高效扩展的复杂系统。

你可以通过 `pip` 或 `uv` 使用以下命令安装 LangGraph：

*   `pip install langgraph`

*   `uv add langgraph`

在我们的示例中，我们将从设置一个简单图的基础知识开始。然后，逐步添加更多相关功能。在本章结束时，我们将开发一个综合项目，整合我们所有的新知识。

让我们从最简单的图开始。

### 7.4.1 简单图：助手

图 7.4 展示了我们将首先开发的图。在第 3 章中，你学习了如何使用 LLM 实例以及如何调用它们。使用 LangGraph，我们设置一个 DAG，这基本上是一个具有明确开始和结束节点的图。每个图由节点和边组成。节点代表我们使用的 LLM，但它也可以是 LLM 可以调用的函数或工具。节点通过边连接。边定义了节点之间的连接方式。

![LangGraph：一个简单的图](img/img-f7.4.html)

**图 7.4** LangGraph：一个简单的图

在这个最简单的图中，我们有一个起始节点，它连接到一个名为 `assistant` 的节点。然后 `assistant` 节点链接到一个结束节点。这个图将作为一个 LLM 助手工作：它可以被调用并回答用户问题。相应的代码可以在 `07_AgenticSystems\langgraph\10_langgraph_simple_assistant.py` 中找到。

代码清单 7.12 展示了此脚本所需的所有包。在这种情况下，我们需要一些用于加载环境变量的包（`dotenv`）、用于与 LLM 交互的 `langchain_groq`，以及来自 `langgraph` 的若干功能。

```
#%% packages
from dotenv import load_dotenv, find_dotenv
load_dotenv(find_dotenv(usecwd=True))
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langchain_groq import ChatGroq
from IPython.display import Image, display
```

**代码清单 7.12** LangGraph：简单图：包 (来源：`07_AgenticSystems\langgraph\ 10_langgraph_simple_assistant.py`)

让我们讨论这些新功能。我们将创建一个继承自 `TypedDict` 的 `StateGraph`。在 `StateGraph` 中，将分配一个带有消息的状态。每个图都需要一个 `START` 和 `END` 节点。

LangGraph 图需要一个状态，因为状态作为共享上下文和数据容器，在图执行过程中流经整个图。这个状态提供了一个单一、一致的位置来存储和更新数据，这些数据由图中的不同节点处理。每个节点都可以从状态读取和写入状态。这种方法实现了协调执行，而无需节点之间进行复杂的直接通信。状态是节点交换信息的唯一方式。

代码清单 7.13 展示了状态的设置方式。

```
# %% define the state
class State(TypedDict):
    messages: Annotated[list, add_messages]
```
