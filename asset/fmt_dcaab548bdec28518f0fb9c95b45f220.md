
```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(api_key="your-key")
prompt = PromptTemplate(input_variables=["query"], template="Answer this: {query}")
chain = LLMChain(llm=llm, prompt=prompt)
print(chain.run("What’s the weather like?"))
```

这个简单的链是你的机器人的种子——第 4.2 节将把它扩展成一个完整的智能体。

### 为什么这在 2025 年很重要

`LangChain`的兴起反映了对实用 AI 的需求——那些不仅能对话，更能解决问题的智能体。据企业报告，此类系统能带来 30% 的生产力提升，而 `LangChain` 兼具简洁与强大的特性，让你站在技术前沿。这不仅是理论，更是驱动那个在第 10 章就能处理每日数千查询的机器人的工具。

### 下一步

第 4.2 节将深入讲解如何使用 `ReAct` 模式编写你的第一个 `LangChain` 智能体，利用这些组件来回答常见问题。你将在此基础上，逐章增加复杂性。

`LangChain` 是你从原始大语言模型通往功能性 AI 智能体的桥梁，提供了构建客户支持机器人乃至更复杂系统的工具。其直观的设计、强大的功能以及与现实世界的紧密关联，使其成为 2025 年智能体革命的完美起点。有了这个入门介绍，你已准备好编写代码——让我们在下一节将概念转化为行动。

## 4.2 使用 ReAct 模式实现一个简单智能体

现在，是时候使用 `LangChain` 和 `ReAct`（推理+行动）模式构建你的第一个 AI 智能体了——一个客户支持机器人的简化版本。这种方法让智能体能够思考查询并采取行动，例如从预定义的常见问题列表中回答问题，为后续更高级的功能奠定基础。截至 2025 年，`ReAct` 因其在逻辑与实用性之间的平衡，已成为智能体设计的主流方法。借助 `LangChain`，你可以在 `Python` 中轻松实现它。本节将一步步指导你编写代码，最终让你的机器人能够自信地处理基本的客户问题。

### 什么是 ReAct 模式？

`ReAct` 代表推理+行动，是一种智能体方法：

* **推理**：分析输入（例如，“你们的退货政策是什么？”）以确定需要做什么——查找答案、澄清问题或获取数据。

* **行动**：执行决策，例如从知识库中检索“您可以在 30 天内退货”。它根据需要循环执行这些步骤，将大语言模型的推理与可操作的步骤相结合。在 `LangChain` 中，`ReAct` 驱动智能体超越刻板的回应，使其成为机器人首次迭代的完美选择。

### 为什么为机器人使用 ReAct？

对于这个简单的智能体，`ReAct` 保持了事情的简单性：它对客户查询进行推理，并通过从静态常见问题列表中提取答案来行动。这是机器人成长的种子——稍后，你将添加记忆（第 5 章）和工具（第 7 章）——并反映了 2025 年能够自主处理 70% 查询的真实世界机器人。`LangChain` 的 `ReAct` 实现使这变得容易，除了你在第 2 章完成的操作外，无需复杂的设置。

### 前提条件

* `Python 3.12`、虚拟环境以及已安装的 `LangChain`（`pip install langchain langchain-community python-dotenv`）。

* 在 `.env` 文件中设置 `OpenAI` API 密钥（例如，`OPENAI_API_KEY=sk-abc123...`），参见第 2.2 节。

* 基本的 `Python` 技能——变量、导入、函数。

### 分步实现

#### 步骤 1：设置你的环境

1. **激活你的虚拟环境**：

   * `cd ai-agent-dev`（或你在第 2 章使用的文件夹）。

   * Windows：`venv\Scripts\activate`

   * macOS/Linux：`source venv/bin/activate`

   * 在提示符中看到 `(venv)`。

2. **创建文件**：在你的项目文件夹中创建 `simple_agent.py`。

#### 步骤 2：定义常见问题知识库

机器人需要一些东西来进行推理——一个简单的常见问题列表：

* 在 `simple_agent.py` 中，添加：

```python
# FAQ knowledge base
faqs = {
    "What’s your return policy?": "You can return items within 30 days with a receipt.",
    "How long does shipping take?": "Shipping takes 3-5 business days.",
    "Do you ship internationally?": "Yes, we ship to most countries—check our website for details."
}
```

#### 步骤 3：加载大语言模型和环境

将 `LangChain` 连接到 `OpenAI` 并加载你的 API 密钥：

* 添加：

```python
from dotenv import load_dotenv
import os
from langchain.llms import OpenAI

# Load environment variables
load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")
if not api_key:
    raise ValueError("OpenAI API key not found in .env!")

# Initialize the LLM
llm = OpenAI(api_key=api_key, temperature=0.7)  # Temperature adjusts creativity—0.7 is balanced
```

#### 步骤 4：为 ReAct 创建提示

提示告诉大语言模型如何使用常见问题进行推理和行动：

* 添加：

```python
from langchain.prompts import PromptTemplate

# ReAct prompt template
react_prompt = PromptTemplate(
    input_variables=["query", "faqs"],
    template="""You’re a customer support bot. Use this FAQ list to answer the user’s query. If the query isn’t in the FAQs, say “I’m not sure, but I can look into that for you!”

FAQs: {faqs}

Query: {query}

Step 1: Reason—think about what the query is asking and how it relates to the FAQs.

Step 2: Act—provide the answer or admit you don’t know."""
)
```

#### 步骤 5：构建链

将提示与大语言模型链接成一个链：

* 添加：

```python
from langchain.chains import LLMChain

# Create the chain
chain = LLMChain(llm=llm, prompt=react_prompt)
```

#### 步骤 6：实现智能体逻辑

使用查询和常见问题列表运行链：

* 添加：

```python
def run_agent(query):
    # Convert FAQs to a string for the prompt
    faq_text = "\n".join([f"Q: {k}\nA: {v}" for k, v in faqs.items()])
    # Run the chain
    response = chain.run(query=query, faqs=faq_text)
    return response

# Test the agent
if __name__ == "__main__":
    test_queries = [
        "What’s your return policy?",
        "How long does shipping take?",
        "What’s your CEO’s name?"
    ]
    for query in test_queries:
        print(f"\nQuery: {query}")
        print(f"Response: {run_agent(query)}")
```

#### 步骤 7：运行和测试

执行：`python simple_agent.py`

**预期输出**：

```
Query: What’s your return policy?
Response: You can return items within 30 days with a receipt.

Query: How long does shipping take?
Response: Shipping takes 3-5 business days.

Query: What’s your CEO’s name?
Response: I’m not sure, but I can look into that for you!
```

* 大语言模型进行推理：匹配常见问题查询，对未知问题进行回退处理。

### 工作原理

* **推理**：提示指示大语言模型思考查询的意图并检查常见问题。

* **行动**：它提取匹配的答案或默认回答“我不知道”。

* **LangChain 的作用**：链将提示和大语言模型连接起来，无缝处理输入/输出。

### 自定义智能体

* **添加常见问题**：用更多的问答对扩展 `faqs` 字典。

* **调整提示**：更改语气（例如，“正式回答”）或逻辑（例如，“建议相关常见问题”）。

* **调整温度**：降低到 `0.3` 以获得更严格的答案，提高到 `1.0` 以增加创造性（编辑 `llm`）。

### 故障排除

* **无响应**：检查 `.env` 中的 API 密钥、互联网连接或 `OpenAI` 额度。

* **错误**：确保所有导入都已安装（如果缺少，执行 `pip install langchain-community`）。

* **奇怪的答案**：优化提示——要明确（例如，“不要编造答案”）。

### 为什么这对机器人很重要

这个简单的 `ReAct` 智能体是客户支持机器人的第一个版本——使用知识库处理基本查询，这是 2025 年机器人管理 70% 交互的一项现实技能。它是基础：第 5 章添加记忆，第 7 章引入工具，所有这些都建立在这个核心之上。

### 下一步

第 4.3 节将探讨如何使用更多 `ReAct` 功能来增强它——动态推理，可能还有工具。你将逐章持续扩展它。

你已经使用 `LangChain` 和 `ReAct` 构建了一个可工作的 AI 智能体——对查询进行推理并采取行动给出答案。它虽小但强大，让你初步体验到将机器人扩展为成熟支持系统的未来。掌握了这些，你不再只是在理论探讨——你正在编写能工作的智能体。让我们继续前进！

## 4.3 定义行动和工具

### LangChain 中的动作与工具

你在第 4.2 节创建的简单 `ReAct` 代理可以回答基于常见问题解答的查询，但要让它真正有用——就像一个真正的客户支持机器人——它需要超越仅仅“说话”的能力。在 `LangChain` 中，动作和工具扩展了代理的能力，使其能够通过获取数据、执行任务或触发流程来与外部世界交互。本节将在你的 `ReAct` 基础上，添加一个自定义工具，以便在常见问题解答列表不足时查找答案。最终，你的机器人将能够对查询进行推理，在可能时使用常见问题解答答案，并使用工具处理未知情况——为第 7 章更高级的集成奠定基础。

### 什么是 LangChain 中的动作和工具？

* **动作**：代理在推理后采取的步骤——例如用常见问题解答进行响应或获取外部信息。在 `ReAct` 中，动作遵循“行动”阶段。

* **工具**：代理调用以执行动作的外部函数或服务——例如查询数据库、搜索网络或发送消息。工具赋予了大语言模型本身缺乏的能力。

* **它们为何重要**：没有工具，机器人仅限于其常见问题解答列表。有了工具，它就能适应变化——这对于 2025 年能够自主处理 70% 查询的动态支持系统至关重要。

### 本节目标

增强机器人，使其能够：

* 在知道答案时，从常见问题解答中回答。

* 对未知查询使用模拟的“查找”工具（例如，“CEO 的名字是什么？”）。

* 为真实工具（例如，第 7 章中的 API）奠定基础。

### 前提条件

* 来自第 4.2 节的可运行代理（`simple_agent.py`）。

* 已安装带有附加组件的 `LangChain`：`pip install langchain langchain-community python-dotenv`。

* `.env` 文件中的 `OpenAI` API 密钥。

### 分步实现

#### 步骤 1：回顾基础代理

你当前的代理使用一个包含提示和常见问题解答列表的链。让我们修改它以包含工具：

* 原始 `simple_agent.py`：

```python
from dotenv import load_dotenv
import os
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")
llm = OpenAI(api_key=api_key, temperature=0.7)

faqs = {
    "What’s your return policy?": "You can return items within 30 days with a receipt.",
    "How long does shipping take?": "Shipping takes 3-5 business days.",
    "Do you ship internationally?": "Yes, we ship to most countries—check our website."
}

react_prompt = PromptTemplate(
    input_variables=["query", "faqs"],
    template="""You’re a customer support bot. Use this FAQ list to answer the user’s query. If the query isn’t in the FAQs, say “I’m not sure, but I can look into that for you!”

FAQs: {faqs}

Query: {query}

Step 1: Reason—think about what the query is asking and how it relates to the FAQs.

Step 2: Act—provide the answer or admit you don’t know."""
)

chain = LLMChain(llm=llm, prompt=react_prompt)

def run_agent(query):
    faq_text = "\n".join([f"Q: {k}\nA: {v}" for k, v in faqs.items()])
    response = chain.run(query=query, faqs=faq_text)
    return response

if __name__ == "__main__":
    queries = ["What’s your return policy?", "What’s your CEO’s name?"]
    for q in queries:
        print(f"\nQuery: {q}\nResponse: {run_agent(q)}")
```

#### 步骤 2：定义自定义工具

创建一个模拟查找工具来模拟获取答案：

* 在提示之前添加此代码：

```python
from langchain.tools import Tool

# 模拟查找工具
def lookup_info(query):
    """模拟查找不在常见问题解答中的信息。"""
    mock_db = {
        "What’s your CEO’s name?": "Our CEO is Jane Doe.",
        "What’s today’s special offer?": "Today’s offer is 10% off all electronics."
    }
    return mock_db.get(query, "Sorry, I couldn’t find that info.")
```

#### 步骤 3：将工具与代理集成

`LangChain` 的 `ReAct` 代理显式使用工具。从链切换到代理：

* 用以下代码替换链设置：
