
至此，我们结束了对 SD 以及计算机视觉中更大的变换器主题的介绍。接下来，让我们看看如何微调一个基于变换器的模型。

## 探索微调变换器

在本节中，我们将使用 PyTorch 微调一个预训练的变换器。更具体地说，我们将微调一个 **DistilBERT** 变换器编码器（*DistilBERT, a distilled version of BERT: smaller, faster, cheaper, and lighter*, https://arxiv.org/abs/1910.01108）来分类电影评论是正面还是负面。我们将使用 Rotten Tomatoes 数据集 (https://huggingface.co/datasets/rotten_tomatoes)，该数据集包含约 10,000 条评论，正面和负面各占一半 (https://huggingface.co/datasets/rotten_tomatoes)，根据 Apache 2.0 许可，源自 https://huggingface.co/datasets/rotten_tomatoes/blob/main/rotten_tomatoes.py。我们将借助 Transformers 库的 `Trainer` 类 (https://huggingface.co/docs/transformers/main_classes/trainer) 来实现这个示例，该类实现了基本的训练循环、模型评估、在多个 GPU/TPU 上的分布式训练、混合精度以及其他训练功能。这与我们之前在 PyTorch 示例中从头开始实现训练形成对比。我们还需要 **Datasets** (https://github.com/huggingface/datasets) 和 **Evaluate** (https://github.com/huggingface/evaluate) 包。让我们开始：

1. 加载数据集，该数据集分为 `train`、`validation` 和 `test` 部分：

```
from datasets import load_dataset
dataset = load_dataset('rotten_tomatoes')
```

2. 加载 DistilBERT WordPiece 子词 `tokenizer`：

```
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained('distilbert-base-uncased')
```

3. 使用 `tokenizer` 对数据集进行分词。此外，它会将每个样本填充或截断到模型接受的最大长度。`batched=True` 映射通过将数据分批（而不是单个样本）来加速处理。Tokenizers 库在处理批次时速度更快，因为它并行化了批次中所有示例的分词：

```
tok_dataset = dataset.map(
    lambda x: tokenizer(
        text=x['text'],
        padding='max_length',
        truncation=True),
    batched=True)
```

4. 加载变换器模型：

```
from transformers import AutoModelForSequenceClassification
model = AutoModelForSequenceClassification.from_pretrained(
    'distilbert-base-uncased')
```

`AutoModelForSequenceClassification` 类加载了用于二元分类的 DistilBERT 配置——模型头部包含一个隐藏层和一个具有两个单元的输出层。此配置适用于我们的任务，因为我们需要将电影评论分为两类。

5. 初始化 `Trainer` 实例的 `TrainingArguments`。我们将指定 `output_dir` 作为模型预测和检查点的存储位置。同时，我们将在每个训练周期运行一次评估：

```
from transformers import TrainingArguments
training_args = TrainingArguments(
    output_dir='test_trainer',
    evaluation_strategy='epoch')
```

6. 初始化准确率评估指标：

```
import evaluate
accuracy = evaluate.load('accuracy')
```

7. 使用所有必要的训练和评估组件初始化 `trainer`：

```
from transformers import Trainer
import numpy as np
trainer = Trainer(
    model=model,
    train_dataset=tok_dataset['train'],
    eval_dataset=tok_dataset['test'],
    args=training_args,
    compute_metrics=
        lambda x: accuracy.compute(
            predictions=x[0],
            references=x[1]),
    preprocess_logits_for_metrics=
        lambda x, _: np.argmax(x.cpu(), axis=-1)
)
```

它接受模型、训练集、评估数据集以及 `training_args` 实例。`compute_metrics` 函数将在每个训练周期后计算验证准确率。`preprocess_logits_for_metrics` 会将独热编码的模型输出（`x[0]`）转换为索引标签，以便在 `compute_metrics` 函数中与真实标签（`x[1]`）的格式匹配。

8. 最后，我们可以开始训练：

```
trainer.train()
```

该模型将在三个训练周期内达到约 85% 的准确率。

接下来，让我们看看如何利用 LangChain 框架的强大功能来驾驭 LLMs。

## 利用 LangChain 驾驭 LLMs 的力量

LLMs 是强大的工具，但它们也有一些局限性。其中之一是上下文窗口长度。例如，Llama 2 的最大输入序列长度为 4,096 个令牌，换算成单词则更少。作为参考，本书的大多数章节大约有 10,000 个单词。许多任务无法适应这个长度。LLMs 的另一个局限性是其全部知识都存储在训练时的模型权重中。它没有直接的方式与外部数据源（如数据库或服务 API）进行交互。因此，知识可能过时或不足。**LangChain** 框架可以帮助我们缓解这些问题。它通过以下模块实现：

- **模型 I/O：** 该框架区分了经典 LLMs 和聊天模型。在第一种情况下，我们可以用单个提示词来提示模型，它会生成响应。第二种情况更具交互性——它假设人类和模型之间以聊天形式进行来回交流。在内部，两者都是 LLMs；区别在于使用了不同的 API。无论模型类型如何，令牌序列都是向其输入数据的唯一方式。I/O 模块为不同的用例提供了辅助提示模板。例如，聊天模板维护了一个所有消息的显式列表，而不是将它们连接成单个序列。我们还有一个少样本模板，它提供了一个接口，可以在输入查询中包含一个或多个指导性的输入/输出示例。

该模块还可以解析模型输出（将令牌序列转换为单词）。例如，如果输出是 JSON 字符串，JSON 解析器可以将其转换为实际的 JSON 对象。

- **检索：** 这会检索外部数据并将其馈送到模型输入序列中。其最基本的功能是解析 CSV 和 JSON 等文件格式。如果文档太大而无法放入上下文窗口大小，它还可以将较大的文档分割成块。

> **向量数据库**

LLMs 和其他神经网络（在任何特定任务头部之前）的主要输出是嵌入向量，我们将其用于下游任务，如分类或文本生成。这种数据格式的通用性导致了向量专用数据库（或存储）的创建。顾名思义，这些存储仅处理向量并支持快速向量操作，例如在整个数据库上进行不同的相似度度量。我们可以用输入嵌入向量查询所有其他数据库向量，并找到最相似的向量。这个概念类似于 **Q/K/V** 注意力机制，但以一种外部数据库的形式，这使其能够处理比内存注意力更大的数据集。

这个检索模块与多个向量数据库集成了。这样，我们可以使用 LLMs 生成和存储文档嵌入（文档作为输入序列）。之后，我们可以查询 LLMs 为给定查询生成新的嵌入，并将此查询与数据库进行比较以找到最接近的匹配项。在这种情况下，LLMs 的作用仅限于生成向量嵌入。

- **链：** 这些是将多个 LangChain 组件组合成单个应用程序的机制。例如，我们可以创建一个链，它接受用户输入，使用特殊的提示模板进行格式化，将其馈送到 LLMs，并将 LLMs 输出解析为 JSON。我们可以分支链或组合多个链。

- **记忆：** 这在整个步骤链或模型与外部世界的交互过程中维护输入令牌序列，可以动态地修改和扩展序列。它还可以利用新兴的 LLMs 能力为当前历史序列创建一个缩短的摘要。缩短的版本在输入令牌序列中替换原始版本，用于未来的输入。这种压缩使我们能够更有效地使用上下文窗口并存储更多信息。

- **代理：** 代理是一个可以采取与环境交互的行动的实体。在当前上下文中，LLMs 充当代理的推理引擎，以确定代理应采取哪些行动以及按什么顺序采取。为了帮助完成此任务，代理/LLMs 可以使用称为**工具**的特殊函数。这些可以是通用实用程序（例如，API 调用）、其他链，甚至是代理。

- **回调：** 我们可以使用回调插入到 LLMs 应用程序的各个点，这对于日志记录、监控或流式传输非常有用。

接下来，让我们通过一个例子来巩固我们对 LangChain 的理解。

### 在实践中使用 LangChain

在本节中，我们将使用 LangChain、LangChain Experimental (https://github.com/langchain-ai/langchain/tree/master/libs/experimental) 和 OpenAI 的 `gpt-3.5-turbo` 模型来回答这个问题：*地球上海洋最深部分和陆地最高峰的海拔总和是多少？仅使用公制单位。* 为了让事情更有趣，我们不会让 LLMs 一个词一个词地生成输出。相反，我们会要求它将解决方案分解为步骤，并使用数据查找和计算来找到正确答案。

> **注意**

此示例部分基于 https://python.langchain.com/docs/modules/agents/agent_types/plan_and_execute。它需要访问 OpenAI API (https://platform.openai.com/) 和 SerpAPI (https://serpapi.com/)。

让我们开始：

1. 初始化 LangChain 的 `gpt-3.5-turbo` 模型 API 包装器。`temperature` 参数（在 `[0,1]` 范围内）决定了模型如何选择下一个令牌。例如，如果 `temperature=0`，它将始终输出概率最高的令牌。`temperature` 越接近 1，模型选择概率较低的令牌的可能性就越大：

```
from langchain.chat_models import ChatOpenAI
model = ChatOpenAI(temperature=0)
```

2. 定义将帮助我们解决此任务的工具。首先是搜索工具，它使用 SerpAPI 执行 Google 搜索。这允许 LLMs 查询 Google 以获取我们问题中海洋最深部分和最高山峰的海拔：

```
#### 工具
from langchain.agents.tools import Tool
#### 搜索工具
from langchain import SerpAPIWrapper
search = Tool(
    name='Search',
    func=SerpAPIWrapper().run,
    description='Google search tool')
```

3. 接下来是计算器工具，它将允许 LLMs 计算海拔总和。此工具使用特殊的少样本学习 LangChain `PromptTemplate` 来查询 LLMs 以计算数学方程式：

```
from langchain import LLMMathChain
llm_math_chain = LLMMathChain.from_llm(
    llm=model,
    verbose=True)
calculator = Tool(
    name='Calculator',
    func=llm_math_chain.run,
    description='Calculator tool')
```

4. 初始化一个特殊的 `PlanAndExecute` 代理。它接受 LLMs、我们刚刚定义的工具以及规划器和执行器代理作为参数：

```
from langchain_experimental.plan_and_execute import
PlanAndExecute, load_agent_executor, load_chat_planner
agent = PlanAndExecute(
    planner=load_chat_planner(
        llm=model),
    executor=load_agent_executor(
        llm=model,
        tools=[search, calculator],
        verbose=True),
    verbose=True)
```

规划器使用一个特殊的 LangChain 文本提示模板，该模板查询 LLMs 模型以将任务解决方案分解为子任务（步骤）。模型生成一个适合列表的格式化字符串，规划器解析它并将其作为步骤列表返回，由执行器（本身是一个代理）执行。

5. 最后，我们可以运行智能体：

```python
agent.run('What is the sum of the elevations of the deepest section of the ocean and the highest peak on Earth? Use metric units only.')
```

最终答案是：海洋最深部分的深度（以公制单位计）为 19,783 米。尽管文本描述不够准确，但计算似乎是正确的。

让我们分析规划器和执行器为得出结果所采取的部分步骤。首先，规划器接收我们的初始查询，并要求大语言模型将其分解为以下步骤列表：

1. '以公制单位找出海洋最深部分的深度。'

2. '以公制单位找出地球最高峰的海拔。'

3. '将海洋最深部分的深度与地球最高峰的海拔相加。'

4. '将总和四舍五入到适当的小数位数。'

5. '根据上述已采取的步骤，回答用户的原始问题。\n'

接下来，智能体遍历每个步骤，并指示执行器执行该操作。执行器内部有一个大语言模型规划器，它也可以将当前步骤分解为子任务。除了步骤描述外，执行器还使用一个特殊的文本提示，指导其大语言模型识别可用于每个步骤的工具列表（工具有一个名称）。例如，对于第一个步骤的增强版本，执行器返回以下结果作为输出：

```python
'Action: {
    "action": "Search",
    "action_input": "depth of the deepest section of the ocean in metric units"
}'
```

搜索智能体的行动代表了一个在当前步骤之后需要执行的新中间步骤。它将使用搜索工具，以 `action_input` 作为查询向 Google 发起搜索。从这个意义上说，这个链是动态的，因为一个步骤的输出可能导致链中添加额外的步骤。我们将每个步骤的结果添加到未来步骤的输入序列中，而大语言模型通过不同的提示模板，最终决定下一步的行动。

至此，我们对 LangChain 的介绍就结束了——这只是对大语言模型可能性的一个窥探。

## 总结

在本章中，我们讨论了各种主题。我们从计算机视觉领域的大语言模型开始：用于图像分类的 ViT、用于目标检测的 DetR，以及用于文本到图像生成的 SD。接下来，我们学习了如何使用 Transformers 库微调大语言模型。最后，我们使用 LangChain 实现了一个新颖的大语言模型驱动的应用程序。

在下一章中，我们将脱离传统主题，深入探讨 MLOps 的实践领域。

# 第四部分：开发和部署深度神经网络

在这个单章部分，我们将讨论一些有助于我们开发和部署神经网络模型的技术和工具。

本部分包含以下章节：

- 第 10 章，机器学习运维（MLOps）

## 10. 机器学习运维（MLOps）

到目前为止，在本书中，我们一直专注于**神经网络（NNs）**的理论、各种 NN 架构以及我们可以用它们解决的任务。本章略有不同，因为我们将关注 NN 开发的一些实际方面。我们将深入探讨这个主题，因为机器学习模型（尤其是神经网络）的开发和生产部署面临一些独特的挑战。我们可以将这个过程分为三个步骤：

1. **训练数据集创建**：数据收集、清理、存储、转换和特征工程。

2. **模型开发**：尝试不同的模型和训练算法，并对其进行评估。

3. **部署**：在生产环境中部署训练好的模型，并监控其在计算和准确性方面的性能。

这个多步骤的复杂流程预示了解决机器学习任务时的一些挑战：

- **多样化的软件工具包**：每个步骤都有多种相互竞争的工具。

- **模型开发困难**：每个训练实例都有大量的变量。这些可能是 NN 架构的修改、训练超参数（如学习率或动量）的变化，或者不同的训练数据分布。除此之外，神经网络还存在随机性来源，例如权重初始化或数据增强。因此，如果我们无法重现之前的结果，将很难确定原因。即使代码中存在错误，它也可能不会导致易于检测的运行时异常。相反，它可能只是稍微降低了模型的准确性。为了不迷失在所有实验中，我们需要一个健壮的跟踪和监控系统。

- **复杂的部署和监控**：神经网络需要 GPU 和批处理组织的数据以获得最佳性能。这些要求可能与流式或逐样本处理数据的现实世界要求相冲突。此外，用户数据的性质可能随时间而变化，这可能导致**模型漂移**。

在本章中，我们将涵盖以下主要主题：

- 理解模型开发

- 探索模型部署

## 技术要求
