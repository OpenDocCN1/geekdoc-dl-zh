
# 处理源文档并索引

对于我们的知识库，我们将使用带有一些运行信息的`source.text`文本文档源.text。请随意使用您自己的主题领域——我只是喜欢跑步！我们遵循前面章节中概述的标准工作流程来创建一个简单的基于简单文本语料库的 LangChain RAG 以进行评估——文档分块、嵌入创建以及使用 OpenAI 嵌入和内存中的 Chroma DB 作为向量存储的检索器创建：

```py
loader = TextLoader('source.txt')
documents = loader.load()
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=20,
    length_function=len,
    is_separator_regex=False,)
split_documents = text_splitter.split_documents(documents)
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
chroma_document_store = Chroma.from_documents(
    split_documents, embeddings)
retriever = chroma_document_store.as_retriever(
    search_kwargs={"k": 4})
```

# 创建一个简单的 LangChain RAG 以进行评估

在以下代码中，我们创建了一个标准的 RAG 管道来与我们的 Chroma 检索器交互。现在，您应该已经熟悉我们的管道设置。初始化`ChatOpenAI`类的一个实例，并从模板字符串创建一个`ChatPromptTemplate`实例，其中包含问题和上下文的占位符，这些将在 RAG 管道执行期间填充。接下来，使用 LangChain 表达式语言（LCEL）将所有内容组合在一起来创建我们的链，您可以调用它来检查一切是否正常工作：

```py
model = ChatOpenAI(model="gpt-3.5-turbo-0125")
template = """You are a helpful documentation Q&A assistant, trained to answer questions about ultra marathon running.
Use the following pieces of retrieved context to answer the question.
If you don't know the answer, just say that you don't know.
Use two sentences maximum and keep the answer concise.
Question: {question}
Context: {context}
Answer:
"""
prompt = ChatPromptTemplate.from_template(template)
# Setup RAG pipeline
rag_chain = (
    {"context": retriever,  "question": RunnablePassthrough()}
    | prompt
    | model
    | StrOutputParser()
)
chain.invoke("do i need to do any long runs in my training")
```

# 安装 LangSmith 并初始化您的客户端

确保您已通过运行`pip install -U langsmith`安装了 LangSmith。然后，设置您的环境以使用 LangSmith，然后创建您的 LangSmith 客户端：

```py
from langsmith import Client, evaluate
from langsmith.schemas import Run, Example
# Initialize the LangSmith client
client = Client()
```

# 创建并填充数据集

对于 QA 正确性评估，创建一个特别包含关于您特定知识库问题的数据集。每个示例应包括一个问题及其正确答案。我们可以通过从 CSV 导入或编程方式完成此操作：我们创建一个名称和描述，然后调用`client.create_dataset()`来创建数据集，然后使用`create_examples()`添加我们的示例。我们还可以直接使用 LangSmith UI 添加这些示例：

```py
dataset_name = "Ultra Marathon QA Dataset"
description = "Dataset for evaluating QA correctness of an ultra marathon chatbot."
dataset = client.create_dataset(dataset_name, 
    description=description)
client.create_examples(
    inputs=[
        {"question": "How do...", "context": "..."},
        {"question": "will i...", "context": "..."}
    ],
    outputs=[
        {"answer": "Training..."},
        {"answer": "Consider buying..."}
    ],
    dataset_id=dataset.id,
)
```

添加示例到数据集的另一个简单选项是从 LangChain 的现有运行中。只需转到**运行详情**页面，然后点击**添加到数据集**按钮。

# 定义评估方法

创建一个函数来调用我们要评估的东西，在我们的例子中是 RAG 链，但这可以是您管道中的任何可运行元素：

```py
def predict(inputs: dict):
    return rag_chain.invoke({"question": inputs["question"]})
```

# 为评估器定义输入格式化器

定义一个函数来格式化评估器的输入。此步骤确保评估器函数以一致格式接收必要的数据：

```py
def format_evaluator_inputs(run: Run, example: Example):
    return {
        "input": example.inputs["question"],
        "prediction": next(iter(run.outputs.values())),
        "reference": example.outputs["answer"],
    }
```

# 配置评估器

在这一步，我们将设置`LangChainStringEvaluator`评估者。这涉及到配置它以根据预定义的标准和归一化因素评估聊天机器人的响应的正确性。这个评估者将处理字符串比较，允许对答案准确性进行精确测量：

```py
from langsmith.evaluation import LangChainStringEvaluator
correctness_evaluator = LangChainStringEvaluator(
    "labeled_score_string",
    config={"criteria": "correctness", "normalize_by": 10},
    prepare_data=format_evaluator_inputs)
```

让我们来看看创建评估者的详细情况：

- **标签**：`"labeled_score_string"`指定了在评估结果中输出的评分标签。
- **配置**：配置包括以下内容：
  - `"标准"`：`"正确性"`，它定义了评估应该衡量什么——在这里，是响应的准确性。
  - `"normalize_by"`：`10`，这调整分数到 0 到 10 的刻度，使其更容易解释结果。
- **准备数据**：`format_evaluator_inputs`是一个函数，它以评估者可以有效地处理的方式格式化输入、预测和参考。

# 使用配置的评估者运行评估

评估者配置完成后，下一步是执行评估。这涉及到在数据集上运行预测函数，并使用评估者评估每个响应。

注意我们使用的是`evaluate()`而不是`run_on_dataset()`，后者正在被弃用但仍然会返回评估结果：

```py
results = evaluate(
    predict,
    data=dataset_name,
    experiment_prefix="Chat Single Turn",
    evaluators=[correctness_evaluator],
    metadata={"model": "gpt-3.5-turbo"},
)
```

让我们来看看`evaluate()`调用中的不同元素：

- **预测**：预测函数（`predict`）是聊天机器人用来从输入生成答案的。
- **数据**：指定用于评估的哪个数据集。这个数据集包含问题和正确答案。
- **实验前缀**：这个字符串有助于对系统内的评估结果进行分类和识别。
- **评估者**：列表包括在之前步骤中设置的`LangChainStringEvaluator`评估者。您也可以创建自己的自定义评估者并将其包含在这里；您可以使用多个评估者。
- **元数据**：包含有关所使用模型版本的信息，便于进一步分析和追溯。

请记住，LangSmith 还会创建在您从 UI 中选择创建实验时运行的评估代码。这也提供了不同预构建评估链的示例，允许您评估以下内容：

- 正确性
- 简洁性
- 相关性
- 一致性
- 损害性
- 恶意
- 有用性
- 争议性
- 仇视女性
- 犯罪性
- 无感觉

在撰写本文时，代码示例使用`run_on_dataset()`，但将其迁移到`evaluate()`应该是相当直接的。当您运行`evaluate()`时，这应该在 LangSmith 中创建一个实验，您应该看到以下输出：

在以下位置查看实验"Chat Single Turn-46c45783"的评估结果：

```py
https://smith.langchain.com/...
```

该链接应带您进入 LangSmith 中的实验链接，您可以在以下屏幕截图中看到每个实验的详细信息：

![图 9.2 – 在 LangSmith 实验视图中显示的评估输出](img/chatgpt-for-conversational-ai-and-chatbots-B21100_09_2.jpg)

图 9.2 – 在 LangSmith 实验视图中显示的评估输出

点击**成功**或**失败**按钮将显示数据集中每个输入和输出的测试详情。从此视图，您还可以深入了解每次运行，查看发生了什么，以及通过其他信息，如每次运行的令牌成本。评估的令牌成本可能会根据您的数据集大小迅速上升。

让我们尝试测试我们用来阻止 LLM 使用其他数据并反馈给用户（如果它无法回答）的提示。在 LangSmith 中向您的数据集中添加另一个问题-答案对，但这次，让我们添加一个它不应该能够回答的问题。在我的例子中，这是关于训练师的一些具体信息，我知道我的知识库中没有提到：

```py
Input: {"question": "Do I have to use carbon inserts in my trainers"}
```

输出：{"answer": "提供的文档中不包含关于在超长跑训练师中使用碳插片的信息。"}

当我重新运行评估时，我们可以看到测试通过，我们的代理正在按预期响应。您可以在以下屏幕截图中看到输出：

![图 9.3 – 在 LangSmith 中显示的评估输出，测试了幻觉](img/chatgpt-for-conversational-ai-and-chatbots-B21100_09_3.jpg)

图 9.3 – 在 LangSmith 中显示的评估输出，测试了幻觉

尝试查看其他类型的现成评估器，看看您是否可以评估其他标准。

评估不同由 LLM 驱动的系统没有一种通用的方法。不同类型的对话式 AI 代理将需要不同类型的评估方法和不同的数据集。在 LangSmith 网站上查找不同类型代理测试的示例。

任何评估系统的目标都是提供一个健壮的框架来评估您的代理。LangSmith 使运行评估和提供关于单个和集成组件性能的详细洞察变得容易。使用 LangSmith，您可以更好地为 ChatGPT 应用的生产环境需求做好准备，确保它提供高质量、可靠的响应。

记住——成功开发 AI 的关键是持续测试和改进。评估不是一次性的任务，而是开发周期中的常规部分。在下一节中，我们将考虑应用监控。

## 使用 LangSmith 在生产中的应用监控

监控任何基于 LLM 的应用程序都很困难，直到 LangSmith 的发布，很难全面了解 LangChain 应用程序底层的运行情况。对应用程序的详细监控对于保持运行顺畅至关重要，LangSmith 提供了许多功能来实现这一点。

# LangSmith 的高级监控功能

LangSmith 的监控系统通过允许开发者配置和管理跟踪，使生产应用程序的监督变得有效。该系统的关键特性是针对优化生产过程中数据的收集和使用而定制。

## 跟踪和数据管理

LangSmith 的跟踪和管理能力通过采样提供选择性数据点记录，通过元数据改进数据组织，并通过反馈集成提供关键见解：

- **采样**：在生产中至关重要，此功能允许仅记录数据点的子集，以有效地管理数量和相关性
- **元数据**：将元数据附加到运行中增强了过滤和分组数据的能力，从而促进了更有针对性的分析
- **反馈**：整合用户反馈有助于突出显示重要的数据点，将注意力集中在最需要的地方

## 监控工具

LangSmith 提供了一套全面的监控工具，旨在帮助您监控应用程序。以下是关键功能：

- **过滤功能**：用户可以使用高级过滤选项深入了解特定的运行，这些选项包括按名称、元数据、反馈和全文搜索进行过滤。
- **监控图表**：**项目**仪表板上的**监控**选项卡提供了各种指标的视觉表示，例如**跟踪延迟**、**每秒令牌数**和**成本**。这些图表支持时间序列分析，并可以深入到特定数据点以进行详细的跟踪表，有助于调试。
- **元数据分组**：这允许在同一图表中并排比较不同的应用程序版本，这对于 A/B 测试变化特别有用。

## 高级监控功能

LangSmith 提供其他高级功能，帮助您理解复杂的对话并自动化一些任务。

- **线程**：对于跟踪是同一对话一部分的应用程序，LangSmith 通过元数据键提供线程化，以便方便地分组相关跟踪。
- **自动化**：为了减少人工监督，LangSmith 的自动化可以配置为处理重复性任务。设置过滤器后，开发者可以自动化将数据发送到数据集、注释队列或进行在线评估等操作。

在 LangChain 领域，缺乏一个功能齐全的监控工具，LangSmith 填补了这一空白。

它作为确保你的 LLM 应用程序稳健性能的必备工具而脱颖而出。通过提供详细的指标和实时数据可视化，LangSmith 应该允许你保持高性能、可靠性和用户满意度的标准，在你的对话式 AI 解决方案中。

# ChatGPT 和 LangChain 的替代方案

自 ChatGPT 早期以来，不仅 LLM 技术取得了巨大进步，服务提供的选择和可用性也得到了提升。在本节中，我们将探讨出现的各种服务提供，探索 ChatGPT 和 LangChain 之外的可行替代方案。

## ChatGPT 和 OpenAI LLMs 的替代方案
