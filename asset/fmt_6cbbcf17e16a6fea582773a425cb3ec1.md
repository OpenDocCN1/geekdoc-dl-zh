
### 不断演变的格局

必须记住，LLM 领域并非一成不变。新模型不断发布，现有模型不断更新，性能基准也频繁变化。今天某个模型独有的特性明天可能就会成为标准。

- **模型更新：** 提供商定期发布其模型的更新版本（例如“Claude 4.1”、“GPT-4.5”、“Gemini Ultra 1.1”）。这些更新通常带来性能改进、更大的上下文窗口或增强的安全功能。
- **新能力：** 多模态曾是一项小众功能，如今正变得越来越普遍。未来的模型可能会整合其他尚未广泛普及的模态或能力。
- **开源进展：** 开源模型正在快速改进，提供了日益激烈的竞争，尤其是在微调和本地部署用例方面。

保持与时俱进需要持续学习，关注领先 AI 实验室的公告，并定期重新评估最适合您需求的工具。

> **深入分析：您知道吗？：** 在标准基准测试中，顶级大型语言模型之间的性能差异通常很小。然而，在特定的现实世界任务中，性能可能因模型训练数据的分布、处理任务特定细微差别的能力以及针对该特定模型的提示工程有效性等因素而有显著差异。基准测试提供了一般性指示，但针对特定任务的测试至关重要。

### 结论

Claude 4 是一个功能强大的大型语言模型，是 GPT-4 和 Gemini 等其他领先模型的有力竞争者。其关键差异化优势通常在于其大上下文窗口能力，以及通过宪法 AI 对安全性和伦理对齐的明确关注。

在 Claude 4 及其同行之间做出选择，需要仔细分析您的具体要求，包括任务的性质、上下文处理的重要性、对安全性和准确性的需求，以及成本和 API 集成等实际考虑因素。虽然 GPT-4 提供了广泛的通用性和强大的编码能力，Gemini 推动了原生多模态的边界，但 Claude 4 提供了高级推理、广泛上下文容量和 AI 安全原则性方法的引人注目的组合，使其成为许多复杂和敏感应用的绝佳选择。

最终，掌握 Claude 4 或任何领先的大型语言模型，不仅需要理解其个体能力，还需要理解其在更广泛 AI 生态系统中的地位，以及如何将其独特优势最好地用于特定的专业、开发、研究或咨询挑战。

---

## 超越基础：高级提示工程技术

提示工程是为像 Claude 4 这样的大型语言模型设计输入以引出期望输出的技艺。虽然基础技术涵盖了清晰的指令、角色扮演和格式化，但要达到专家级的控制，需要深入更复杂的策略。本章探讨高级提示工程技术，这些技术利用 Claude 4 的能力进行复杂推理、迭代过程和细微交互，超越简单的问答，构建复杂的 AI 工作流。

### 掌握上下文和状态性

与 Claude 4 的有效交互，尤其是在多轮对话或复杂任务中，关键在于管理上下文。Claude 4 维护着对话记忆，但明确控制和优化此上下文对于高级应用至关重要。

#### 理解上下文窗口

Claude 4 模型拥有可观的上下文窗口，允许它们在长交互中处理和保留信息。然而，此窗口有限制。随着对话或输入的增长，较旧的信息可能会脱离活跃上下文，导致模型“遗忘”之前的指令或细节。

管理上下文的技术：

1. **摘要：** 定期总结对话或相关文档的关键点，并将摘要注入回提示中。这压缩了信息，将关键细节保留在活跃上下文窗口内。
2. **显式状态跟踪：** 对于结构化任务，维护一个外部状态（例如，一个 JSON 对象，一个事实列表）来跟踪关键信息。在后续提示中包含此状态信息。
3. **任务分段：** 将大型、复杂的任务分解为更小、可管理的子任务。每个子任务可以在更专注的上下文中运行，降低信息丢失的风险。
4. **参考文档：** 不要重复粘贴整个文档，而是在提示中引用特定部分或关键摘录。如果文档足够短，可以放入上下文窗口，请将其放在提示的开头，并清晰界定。

> **获得最佳结果的专家策略：** 处理大量信息时，优先将最关键的细节和指令放在提示的末尾，更靠近 Claude 4 开始处理请求的位置。上下文窗口“末尾”（更靠近用户的最终输入）的信息通常对即时输出有更强的影响。

### 高级推理：思维链及其变体

思维链提示是一项基础的高级技术，鼓励模型在提供最终答案之前，逐步阐述其推理过程。这显著提高了需要多步逻辑、算术或知识检索的复杂任务的准确性。

#### 思维链的核心原则

您不是要求直接答案，而是指示 Claude 4 “逐步思考”或“展示你的工作”。这个成为输出一部分的内部独白，引导模型走向更准确的结论。

- **基本思维链提示结构：**

```
[任务描述]

让我们逐步思考。
```

#### 思维链的变体

1. **零样本思维链：** 仅在提示后附加“让我们逐步思考。”，而不提供逐步推理的示例。由于其先进的训练，Claude 4 通常能够执行零样本思维链。
2. **少样本思维链：** 在提示中提供几个示例，其中同时展示了输入、逐步推理和最终输出。这对于期望的推理格式特定或复杂的任务特别有效。
3. **手动思维链：** 用户在提示中手动构建推理过程的初始步骤，并要求 Claude 4 继续或完成它。对于引导模型沿着特定逻辑路径很有用。
4. **思维树：** 一种扩展，模型同时探索多条推理路径或“想法”，评估它们朝向目标的进展，并可能回溯或选择最有希望的路径。这通常通过多次提示调用或仔细构建提示以鼓励分支推理来实现。
5. **思维图：** 一种进一步的泛化，推理步骤可以形成一个图，允许比简单树结构更复杂的想法之间的依赖和交互。

#### 实际应用练习：使用少样本思维链进行复杂计算

**问题陈述：**

您需要 Claude 4 根据几个变量计算项目的总成本，并展示其工作过程。该项目涉及工时、材料成本和固定的间接费用百分比。

- 人工：45 小时，每小时 75 美元
- 材料：1250 美元
- 间接费用：人工和材料成本总和的 15%。

提供一个少样本示例，指导 Claude 4 逐步计算总成本。

##### 详细、解释和注释的解决方案（完全使用英语（美国））：

目标是通过示例演示所需的计算步骤，使 Claude 4 能够将相同的逻辑应用于新问题。

**步骤 1：设计少样本示例。**

创建一个或两个简单的示例来说明计算过程：

- 计算人工成本（小时*费率）。
- 计算小计（人工成本 + 材料成本）。
- 计算间接费用成本（间接费用百分比*小计）。
- 计算总成本（小计 + 间接费用成本）。

示例 1：

输入：

人工：10 小时，每小时 50 美元

材料：200 美元

间接费用：10%

推理：

1. 计算人工成本：10 小时 * 50 美元/小时 = 500 美元

### 递归提示与迭代优化

有些复杂任务无法在单次提示-响应轮次中解决。递归提示涉及将一个提示的输出作为后续提示的输入，从而创建一个交互链或循环。迭代优化是这种形式的一种特定形式，其中模型的输出会被批评或评估，然后模型会根据反馈被提示修改其输出。

#### 用于多步骤工作流的递归提示

此技术对于以下任务非常有用：

- 生成计划，然后执行计划的每个步骤。
- 逐节总结长文档。
- 逐模块开发复杂的代码片段。

**分步流程：实现递归摘要工作流**

目标：通过分块处理来总结超出上下文窗口的超长文档。

**步骤 1：划分文档。**

将源文档分割成适合 `Claude 4` 上下文窗口的段落，同时为指令和不断增长的摘要留出空间。

**步骤 2：针对第一段的初始提示。**

提示 `Claude 4` 总结第一段。包括关于所需摘要格式和长度的说明。

```
Please summarize the following document segment. Focus on the main ideas and key details.

[Document Segment 1]

Summary:
```

**步骤 3：针对剩余段落的后续提示。**

对于每个后续段落，提示 `Claude 4` 总结*新*段落并将其与*先前*段落生成的摘要*整合*。这需要在提示中包含先前的摘要。

```
Here is a summary of the document segments processed so far:

[Summary from previous step(s)]

Now, please read the next segment and update the summary to include the key information from this new segment, while maintaining conciseness and focusing on the overall main points of the document.

[Document Segment N]

Updated Summary:
```

**步骤 4：最终提示（可选）。**

处理完所有段落后，你可以将最终的累积摘要发回给 `Claude 4`，并附上最终润色的说明，以确保整个文档的流畅性和连贯性。

```
Here is the complete summary compiled from all document segments. Please review it for flow, coherence, and conciseness, making any necessary edits to ensure it reads as a single, unified summary of the entire document.

[Final Cumulative Summary]

Polished Final Summary:
```

**原理说明：**

这种递归方法允许处理由于上下文窗口限制而原本不可能处理的信息。通过增量构建摘要并将部分摘要反馈到提示中，`Claude 4` 在处理每个新片段时，能够保持对文档内容的连贯理解。

#### 用于质量提升的迭代优化

迭代优化涉及一个反馈循环，你使用 `Claude 4` 来批评其自身的输出或根据特定标准进行优化。

**分步流程：优化创意写作片段**

目标：根据特定反馈，改进由 `Claude 4` 生成的短篇故事草稿。

**步骤 1：生成初始草稿。**

提示 `Claude 4` 根据你的要求撰写初始草稿。

```
Write a short story about a lone explorer discovering an ancient artifact on a distant planet. The tone should be mysterious and slightly melancholic.
```

**步骤 2：提供具体反馈。**

审查输出并确定需要改进的地方。清晰地组织你的反馈。

```
Here is the draft short story you wrote:

[Initial Draft]

Please revise this story based on the following feedback:

1. Enhance the description of the ancient artifact to make it feel more alien and powerful.
2. Deepen the explorer's emotional reaction to the discovery – emphasize the melancholic tone.
3. Improve the pacing of the discovery scene to build more suspense.

Revised Story:
```

**步骤 3：根据需要进行迭代。**

审查修改后的输出。如果需要进一步改进，请根据新草稿提供另一轮具体反馈。重复此过程直到满意。

```
Here is the revised story:

[Revised Draft]

Thank you. Now, please make these further adjustments:

1. Ensure the ending provides a stronger sense of closure for the explorer's journey.
2. Check for any repetitive phrasing and vary the sentence structure.

Final Revised Story:
```

**原理说明：**

这个迭代过程允许对输出进行微调，以满足可能难以在单个初始提示中捕捉的精确要求。通过提供有针对性的反馈，你可以引导 `Claude 4` 达到预期的结果，利用其理解和执行纠正指令的能力。

> **关键警告：必须避免的陷阱：** 使用迭代优化时，请确保你的反馈是具体的、可操作的和建设性的。像“让它更好”这样的模糊指令，不如“加强文物纹理的描述”这样的精确请求有效。同时，要注意上下文窗口；如果对话变得太长，模型可能会忘记早期的指令或初始草稿。

### 提示链与工作流自动化

提示链是通过编程方式执行一系列提示，其中一个提示的输出作为下一个提示的输入。这是通过其 API 使用 `Claude 4` 自动化复杂工作流的核心技术。

#### 设计提示链

提示链可以是线性的（`A -> B -> C`），也可以涉及基于某个步骤输出的分支逻辑。

#### 示例工作流：分析客户反馈

目标：处理原始客户反馈，对其进行分类，提取关键问题，并总结情感倾向。

##### 步骤 1：数据清洗与格式化

提示 1：获取原始反馈文本并将其格式统一（例如，移除特殊字符，在可能的情况下确保句子完整）。

##### 步骤 2：分类

提示 2：获取清洗后的反馈并对其进行分类（例如，“功能请求”、“错误报告”、“可用性问题”、“一般评论”）。此提示将包含一个预定义的类别列表。

##### 步骤 3：关键问题提取

提示 3：从已分类的反馈中，提取所报告的具体问题或所请求的具体功能。

##### 步骤 4：情感分析

提示 4：分析原始反馈的情感（例如，“积极”、“消极”、“中立”）。

##### 步骤 5：汇总与报告（可选但常见）

后续步骤可能涉及将提取的数据汇总成报告格式，或许使用另一个提示来总结多个反馈条目的发现。

#### 通过 API 实现提示链

这需要编写代码（例如，使用 Python）与 Claude 4 API 进行交互。

##### 分步过程：基本提示链实现

目标：实现一个简单的链：总结文本，然后从摘要中提取关键词。

##### 步骤 1：设置 API 访问

确保你拥有 API 密钥并安装了必要的库（例如，`anthropic`）。

##### 步骤 2：定义第一个提示（摘要）

为第一个 API 调用创建一个函数或代码块。

```python
import anthropic

client = anthropic.Anthropic(api_key="YOUR_API_KEY")

def summarize_text(text):
    prompt = f"""
    Please summarize the following text concisely:
    {text}
    Summary:
    """
    message = client.messages.create(
        model="claude-3-opus-20240229", # Or your chosen Claude 4 model
        max_tokens=300,
        temperature=0.5,
        messages=[
            {"role": "user", "content": prompt}
        ]
    )
    return message.content[0].text.strip()
```

##### 步骤 3：定义第二个提示（关键词提取）

为第二个 API 调用创建一个函数或代码块，设计为接收第一步的输出作为输入。

```python
def extract_keywords(summary):
    prompt = f"""
    From the following summary, extract the most important keywords or phrases. List them separated by commas.
    Summary:
    {summary}
    Keywords:
    """
    message = client.messages.create(
        model="claude-3-opus-20240229", # Or your chosen Claude 4 model
        max_tokens=100,
        temperature=0.3,
        messages=[
            {"role": "user", "content": prompt}
        ]
    )
    return message.content[0].text.strip()
```

##### 步骤 4：链接调用

编写代码以顺序执行函数，将 `summarize_text` 的输出传递给 `extract_keywords`。
