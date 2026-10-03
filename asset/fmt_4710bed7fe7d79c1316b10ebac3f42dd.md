
# 使用 LangChain 构建对话 AI 的顺序链与并行链

## 引言

在构建对话 AI 应用时，LangChain 提供了一种强大的方式来组织和执行复杂的处理流程。本文将介绍如何使用 LangChain 的表达式语言（LCEL）创建顺序链和并行链，以处理对话数据、进行意图分类和路由请求。

## 核心概念：Runnable 与 LCEL

在 LangChain 中，**Runnable** 是一个核心抽象，代表一个可执行单元。所有组件（如提示模板、模型、输出解析器）都实现了 Runnable 接口，并设计成可以串联在一起，这是 LCEL 的核心概念。

**{language}** 占位符将被目标语言替换。

以下代码使用 `|` 运算符创建了一个 Runnable 链：

```py
runnable = prompt | ChatOpenAI() | StrOutputParser()
```

这个 Runnable 是一个由三个组件组成的链：

- **prompt**: 这个组件将聊天提示模板应用于输入数据
- **ChatOpenAI**: 这是将提示文本发送到 ChatOpenAI 聊天模型的模型
- **StrOutputParser**: 这个模型将 ChatOpenAI 聊天模型的输出解析为字符串，便于轻松集成到各种应用中

你可能会遇到 `LLMChain` 类实例化的链。这是本例中我们 Runnable 的等效物：

```py
llm_chain = LLMChain(llm=llm,
    prompt=PromptTemplate.from_template(prompt_template))
```

`LLMChain` 现在是一个遗留类，因此最佳实践是使用 LCEL。

## 创建一个顺序链来调查对话数据

让我们先看看一个简单的顺序链。顺序链依次运行一系列链，当您有预期的输入和输出以执行下游处理时，效果很好。

对于这个例子，假设我们有一个名为 GreenRide 的电动汽车订阅公司，它使用实时聊天来处理其网站上的客户查询。它有兴趣创建一个聊天机器人来自动化一些客户对话。它有很多未分类的聊天转录本。它希望将这些聊天转录本分类为**常见问题**（FAQs）和交易查询，以便它可以了解哪些查询是复杂的，哪些是简单的。它对使用基于意图的**自然语言理解**（NLU）平台来处理交易查询和一个 LLM 来处理 FAQs 感兴趣。对于交易查询，它希望按意图聚类对话，以便它可以更详细地查看每个用例，并查看哪些团队需要参与。

您的任务是查看这些转录本数据并执行这些任务。因此，让我们将其分解：

1. 对每个对话进行分类并将其拆分为两个列表：FAQ 和交易对话。
2. 查看交易对话列表并按意图进行聚类。

为了实现这一点，我们将使用 LangChain 通过一系列操作处理聊天转录本。以下图表中突出了这些过程：

![图 5.1 – 调查对话数据的顺序链过程](img/chatgpt-for-conversational-ai-and-chatbots-B21100_05_1.jpg)

图 5.1 – 调查对话数据的顺序链过程

您需要两个链来完成分类和聚类。第一个链使用一个 LLM 和一个提示，将接收转录本列表并返回两个对话列表。第二个链也将由一个 LLM 和一个提示组成，并将接收交易对话列表并按意图类型对这些对话进行聚类。

在本例中，我们将使用 LCEL 并将一个链的结果传递给另一个链以进行进一步处理：

1. 首先从 `langchain` 导入必要的模块，并使用温度 `0` 初始化我们的 `ChatOpenAI` 模型，因为这不是一个创意任务：

```py
import json
from langchain.output_parsers import (
    ResponseSchema, StructuredOutputParser)
from langchain.prompts import (
    SystemMessagePromptTemplate,
    HumanMessagePromptTemplate, ChatPromptTemplate)
from langchain.chat_models import ChatOpenAI

chat_model = ChatOpenAI(
    temperature=0, model="gpt-3.5-turbo-1106")
```

2. 聊天转录本从 JSON 文件中加载，这将是处理的数据源：

```py
with open('transcripts.json', 'r') as file:
    transcripts = json.load(file)
```

3. 设置我们的输出模式以将两个对话分类为 `transactional_transcripts` 和 `faq`：

```py
response_schemas = [
    ResponseSchema(name="transactional_transcripts", description="Format the output as JSON list of conversations with the same JSON format as the input, add a category key to each conversation", type="list"),
    ResponseSchema(name="faq", description="Format the output as JSON list of conversations with the same JSON format as the input, add a category key to each conversation ", type="list"),
]
```

您会注意到，尽管您为您的两个分类列表的转录本有响应模式，但您将只使用一个，即 `transactional_transcripts`，来完成这个处理任务。

4. 设置用于分类转录本的提示模板，包括动态内容的占位符：

```py
transcript_template = "Look at the following chat transcripts {transcripts} and categorize them into FAQ and transactional in the following format {format_instructions}"
```

5. 配置输出解析器以结构化语言模型的输出，并为分类任务设置一个 `ChatPromptTemplate`：

```py
output_parser = StructuredOutputParser.from_response_schemas(
    response_schemas)
format_instructions = output_parser.get_format_instructions()

prompt = ChatPromptTemplate(
    messages=[transactional_categorization_prompt_template],
    input_variables=["transcripts"],
    partial_variables={"format_instructions": 
        format_instructions},
)
```

6. 创建你的交易分类处理链，结合提示、ChatGPT 模型和输出解析器来对转录本进行分类。这是使用 LangChain 的链机制组成的，其中每个组件都通过管道运算符（`|`）连接：

```py
chain_one = prompt | chat_model | output_parser
```

这是第一个完成的链，所以现在你可以继续创建下一个链。

7. 对于第二个意图聚类阶段，你创建新的响应模式和意图聚类提示模板：

```py
intent_response_schemas = [
    ResponseSchema(name="transactional_intents", description="Format the output as JSON list of conversations, add an intent key to each conversation", type="list"),
]

intent_transcript_template = "Look at the following chat transcripts {transactional_transcripts} Cluster these conversations by intent {intent_format_instructions}"
```

8. 首先设置第二个处理链进行意图聚类，通过创建新的提示和意图输出解析器。我们可以使用与第一个链相同的聊天模型，尽管根据你的任务，这些可能不同。LangChain 的美丽之处在于所有组件都是可互换的。

```py
intent_clustering_prompt_template = \
    HumanMessagePromptTemplate.from_template(
        intent_transcript_template)

intent_output_parser = \
    StructuredOutputParser.from_response_schemas(
        intent_response_schemas)

intent_format_instructions = \
    intent_output_parser.get_format_instructions()

prompt_two = ChatPromptTemplate(
    messages=[intent_clustering_prompt_template],
    input_variables=["transactional_transcripts"],
    partial_variables={
        "intent_format_instructions": 
            intent_format_instructions},
)
```

9. 代码的最后部分帮助你创建第二个链，使用你创建的元素。`chain_one` 的转录本输出被传递进来：

```py
chain2 = (
    {"transactional_transcripts": chain_one}
    | prompt_two
    | chat_model
    | intent_output_parser
)

chain_two_result = chain2.invoke({"transcripts": transcripts})
```

输出应该是一个包含转录本列表和意图及类别属性的字典。你可以如下访问第一个：

```py
print(chain_two_result.get('transactional_intents')[0])
```

这里还有其他你可以尝试的改进。如果你将要处理大量的转录本，循环处理数据块可能是个好主意，这样你就不太可能遇到标记问题。

你也可以通过添加另一个链元素来进一步处理，例如，为意图创建话语或为特定部门对意图进行分类。

## 利用 LangChain 中的并行链进行高效的多源信息收集

可能会有一些情况，你希望作为序列的一部分并行运行链。例如，想象一个场景，我们想要同时查询多个信息源。这种能力在用户提出需要从不同类型的内容中提取数据（如新闻文章、科学论文和一般网络信息）的复杂问题时特别有用。以下图表概述了并行链中涉及的过程：

![图 5.2 – 在序列中使用并行链](img/chatgpt-for-conversational-ai-and-chatbots-B21100_05_2.jpg)

图 5.2 – 在序列中使用并行链

以下代码示例说明了如何实现这种方法：

1. 创建我们的模型，然后创建三个我们将要在链中使用单独的提示（`news_chain`、`academic_chain` 和 `web_info_chain`），每个都使用模板来查询特定类型的内容（新闻、学术论文和一般网络信息）关于给定主题：

```py
model = ChatOpenAI(model="gpt-4-1106-preview")

news_prompt = ChatPromptTemplate.from_template(
    "summarize recent news articles about {topic}")
academic_prompt = ChatPromptTemplate.from_template(
    "summarize recent scientific papers about {topic}")
web_info_prompt = ChatPromptTemplate.from_template(
    "provide a general overview of {topic} from web sources")
```

2. 使用 `RunnableParallel` 类创建我们的可运行并行链，因为它用于并行运行这些链：

```py
parallel = RunnableParallel(
    news = news_prompt | model,
    academic = academic_prompt | model,
    web_info = web_info_prompt | model
)
```

3. 使用主题（例如，`"人工智能"`）调用并行链，每个链将根据其配置检索相关信息：

```py
results = parallel.invoke({"topic": "artificial intelligence"})
```

这将实现你所期望的结果。所有链并行运行，并返回一个**字典**，你可以按以下方式访问：`results['web_info']`。

创建所有三个结果的总结可能更有用，以回答用户的问题。为了实现这一点，你需要运行并行链，然后将其作为顺序链的一部分使用。

4. 创建总结提示：

```py
summarise_prompt = ChatPromptTemplate.from_template("""
summarize the following information from these different sources:
News source: {news}
Academic: {academic}
Web: {web_info}
Summary:
""")
```

5. 创建我们的 `RunnableSequence` 并使用 `invoke()` 调用我们的链：

```py
summarise_chain = parallel | summarise_prompt | model
summarise_output = summarise_chain.invoke(
    {"topic": "artificial intelligence"})
```

总结来说，`RunnableParallel` 输出一个包含每个并行链结果的字典。

我们可以使用我们为并行链提供的键（例如，新闻、学术和网页信息）来访问这些结果。

我们将整个输出字典传递给 `RunnableSequence`。

我们的 `summarise_prompt` 提示可以通过键访问那些结果来填充其模板。因此，这允许将并行过程的输出平滑地管道化到顺序链中。

## 路由链以有效回答问题

当创建一个由 LLM（大型语言模型）驱动的应用程序时，你可能需要根据需要提供的问题或信息类型调用不同的链。`RunnableBranch` 允许你这样做。

以此类例，让我们回到我们的汽车订阅公司：GreenRide。我们有一个需要处理的不同类型查询的想法，这些查询可以分为三类：维护、车辆信息和账户。然而，我们需要用不同的链来回答这些问题。让我们看看这是如何实现的：

1. 首先，我们从 `langchain` 库导入必要的类，然后初始化我们的模型：

```py
from langchain.chat_models import ChatOpenAI
llm = ChatOpenAI(temperature=0, model="gpt-4-1106-preview")
```

2. 接下来，我们需要为每个部门创建提示。我们为不同类型的查询（维护、车辆信息和账户）创建模板。每个模板都旨在引导语言模型在特定上下文中回答。
