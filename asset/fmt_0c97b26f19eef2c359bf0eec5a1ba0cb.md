
```python
from langchain.memory import ConversationSummaryMemory
memory = ConversationSummaryMemory(llm=llm)
```

清除记忆：使用`memory.clear()`重置（例如，按会话清除）。

### 故障排除

- 无上下文：确保记忆已传递给`initialize_agent`，并且提示词中提到了历史记录。
- 记忆过载：如果对话过长，请切换到窗口记忆或摘要记忆。
- 错误：检查 LangChain 版本（`pip install --upgrade langchain`）。

### 为什么这对机器人很重要

记忆将机器人从一个重置按钮变成了一个对话伙伴。在 2025 年，这是基本要求——具有上下文感知能力的机器人可以节省时间并提升满意度，像专业人士一样处理后续问题。这是迈向生产就绪智能体的第一个重大飞跃。

你已经通过记忆让你的机器人具备了状态，使其能够回忆并利用过去的对话。这不仅仅是一次升级——这是一个改变游戏规则的举措，符合 2025 年对智能智能体的需求。随着 LangChain 记忆功能的加入，你已准备好应对更大的挑战——让我们继续构建！

## 5.2 处理复杂任务和决策

得益于第 5.1 节的记忆功能，你的客户支持机器人现在可以记住对话，但它仍然局限于简单的常见问题解答查找和基本工具使用。在本节中，你将增强它以处理复杂任务并做出更明智的决策——对多步骤查询进行推理，在多个工具之间进行选择，并在需要时升级问题。使用 LangChain 的 ReAct 模式，你将添加逻辑来处理诸如“你能检查我的订单并解释退货政策吗？”之类的细微请求——使机器人更接近于驱动 2025 年自动化革命的复杂智能体。让我们提升它的决策能力。

### 为什么需要处理复杂任务和决策？

现实世界的支持不仅仅是“是/否”的答案——它很复杂：

- 多部分查询：“追踪我的订单并告诉我退货政策。”
- 条件逻辑：“如果延迟，就升级；如果不延迟，就安抚。”
- 工具选择：“使用追踪 API 还是常见问题解答查找？”在 2025 年，处理 70% 查询的智能体需要同时处理这些情况，使 Salesforce 等公司的效率提高 30%。本节将使你的机器人具备这种智能。

### 本节目标

升级机器人以：

- 处理复杂的、多步骤的查询。
- 在工具之间做出决策（例如，常见问题解答、查找或模拟升级）。
- 使用 ReAct 进行推理并采取相应行动。

### 前提条件

- 来自第 5.1 节的可运行机器人（`support_bot.py`），并具有记忆功能。
- 已安装 LangChain（`pip install langchain langchain-community python-dotenv`）。
- 在 `.env` 文件中配置了 OpenAI API 密钥。

### 分步实现

#### 第一步：回顾有状态的智能体

以下是第 5.1 节的基础代码：

```python
from dotenv import load_dotenv
import os
from langchain.llms import OpenAI
from langchain.tools import Tool
from langchain.agents import initialize_agent, AgentType
from langchain.memory import ConversationBufferMemory

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")
llm = OpenAI(api_key=api_key, temperature=0.7)

faqs = {
    "What’s your return policy?": "You can return items within 30 days with a receipt.",
    "How long does shipping take?": "Shipping takes 3-5 business days.",
    "Do you ship internationally?": "Yes, we ship to most countries—check our website."
}

def lookup_info(query):
    mock_db = {
        "What’s your CEO’s name?": "Our CEO is Jane Doe.",
        "What’s today’s special offer?": "Today’s offer is 10% off all electronics."
    }
    return mock_db.get(query, "Sorry, I couldn’t find that info.")

tools = [Tool(name="Lookup", func=lookup_info, description="Use this to find info not in the FAQs.")]

memory = ConversationBufferMemory()

agent = initialize_agent(
    tools=tools,
    llm=llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    memory=memory,
    verbose=True
)

def run_agent(query):
    faq_text = "\n".join([f"Q: {k}\nA: {v}" for k, v in faqs.items()])
    input_text = f"""You’re a friendly customer support bot. Use these FAQs:

{faq_text}

Use the conversation history to provide context-aware answers when relevant.

Query: {query}

If the query matches an FAQ, reply directly and concisely. If not, use the Lookup tool."""
    return agent.run(input_text)

if __name__ == "__main__":
    print("Welcome to the Customer Support Bot! Type 'quit' to exit.")
    while True:
        query = input("Your question: ").strip()
        if query.lower() == "quit":
            print("Goodbye!")
            break
        if not query:
            print("Bot: Please ask something!")
            continue
        print(f"Bot: {run_agent(query)}")
```

#### 第二步：添加更多工具

为复杂任务引入工具：

- 在工具定义之前添加：

```python
def check_order_status(query):
    """模拟订单状态检查器。"""
    if "order" in query.lower():
        return "Your order #123 is in transit, expected delivery in 2 days."
    return "Please provide an order-related query."

def escalate_issue(query):
    """模拟升级工具。"""
    return f"I’ve escalated '{query}' to a human agent—someone will follow up soon."
```

- 更新工具：

```python
tools = [
    Tool(name="Lookup", func=lookup_info, description="Find info not in FAQs."),
    Tool(name="OrderStatus", func=check_order_status, description="Check order status for order-related queries."),
    Tool(name="Escalate", func=escalate_issue, description="Escalate complex or urgent issues to a human.")
]
```

#### 第三步：优化提示词以支持决策

更新提示词以处理复杂性：

### 5.2 复杂任务处理与决策制定

### 修改 `run_agent`

```python
def run_agent(query):
    faq_text = "\n".join([f"Q: {k}\nA: {v}" for k, v in faqs.items()])
    input_text = f"""You’re a friendly customer support bot. Use these FAQs:
{faq_text}
Use conversation history for context. Query: {query}
Reason through the query step-by-step:
1. If it matches an FAQ, answer directly.
2. If it’s about an order (e.g., ‘track’, ‘status’), use OrderStatus tool.
3. If it’s complex, urgent, or unclear (e.g., ‘help now’, ‘broken’), use Escalate tool.
4. For anything else, use Lookup tool.
Keep answers short, helpful, and context-aware."""
    return agent.run(input_text)
```

### 步骤 4：测试复杂查询

运行：`python support_bot.py`

交互示例：

```
Welcome to the Customer Support Bot! Type 'quit' to exit.
Your question: What’s your return policy?
Bot: You can return items within 30 days with a receipt.
Your question: Can you track my order?
Bot: Your order #123 is in transit, expected delivery in 2 days.
Your question: My package is broken—help now!
Bot: I’ve escalated 'My package is broken—help now!' to a human agent—someone will follow up soon.
Your question: What’s today’s special offer?
Bot: Today’s offer is 10% off all electronics.
Your question: Can you check my order and explain returns?
Bot: Your order #123 is in transit, expected in 2 days. Returns are allowed within 30 days with a receipt.
Your question: quit
Goodbye!
```

详细输出示例：

```
[Thought] Query has ‘order’ and ‘returns’—multi-step.
[Action] Use OrderStatus, then FAQ.
```

### 工作原理

- **工具**：三个选项——FAQ 查询、订单状态、升级处理——赋予智能体灵活性。
- **推理**：提示词引导 LLM 分析查询（例如，“多部分”或“紧急”）并选择工具。
- **行动**：ReAct 循环处理决策——先尝试 FAQ，然后根据需要使用工具。
- **记忆**：来自先前查询的上下文（例如，提到“订单”）为响应提供信息。
- **LangChain**：无缝协调工具、记忆和 LLM。

### 自定义决策逻辑

- **更多工具**：为未知问题添加`search_web`工具（为第 7 章做准备）。
- **逻辑**：调整提示词——例如，“如果‘紧急’或超过 20 个词，则升级处理”。
- **后备方案**：如果没有工具适用，添加“请我澄清”选项。

### 故障排除

- **使用错误工具**：优化提示词——明确说明（例如，“对‘跟踪’使用`OrderStatus`”）。
- **无操作**：检查工具描述——模糊的描述会混淆 LLM。
- **记忆冲突**：如果测试破坏了上下文，使用`memory.clear()`清除。

### 为什么这对机器人很重要

复杂的任务和决策使机器人成为一个问题解决者，而不仅仅是一个对话者——这对于 2025 年 30% 的生产力提升至关重要。它现在能够处理多步骤查询和升级，模仿真正的支持代理。

### 下一步

第 5.3 节将为特定领域定制它——你的智能机器人将获得个性。

你已经通过复杂任务处理和决策制定增强了你的机器人——多工具推理、来自记忆的上下文以及 ReAct 逻辑。这是高级智能体领域，为现实世界的挑战做好了准备。干得好——接下来让我们定制它！

## 5.3 自定义智能体行为

你的客户支持机器人现在是有状态的，并且擅长处理复杂任务，这得益于第 5.1 和 5.2 节的记忆和增强决策能力。但要让它真正发光，它需要个性和目的——针对特定需求定制的行为，比如书店的支持机器人与通用机器人的区别。在本节中，你将使用 LangChain 自定义机器人的语气、范围和逻辑，将其塑造成适合独特领域的专用智能体。到最后，你的机器人将感觉是量身定制的——友好、专注且经过微调——反映了 2025 年自动化领域中蓬勃发展的定制 AI 系统。

### 为什么要自定义行为？

通用机器人很有用，但自定义使其具有相关性：

- **语气**：零售业友好，金融业正式。
- **范围**：专注于书籍，而不是电子产品，适用于书店。
- **逻辑**：优先处理特定商店的查询，而不是通用查询。在 2025 年，定制的智能体推动用户满意度和效率——想象一个深入了解你业务的机器人，将生产力提高 30%。LangChain 的灵活性让你可以将机器人塑造成任何利基市场。

### 本节目标

自定义机器人以：

- 作为一个书店支持代理，具有友好、书卷气的语气。
- 使用书店特定的 FAQ 和工具。
- 调整推理以优先处理与书籍相关的查询。

### 先决条件

- 来自第 5.2 节的可用机器人（`support_bot.py`），具有记忆和工具。
- 已安装 LangChain（`pip install langchain langchain-community python-dotenv`）。
- `.env` 文件中的 OpenAI API 密钥。

### 分步实现

#### 步骤 1：回顾当前智能体

以下是第 5.2 节的基础代码：
