
```python
def run_multi_agent(query):
    tasks = create_tasks(query)
    crew = Crew(
        agents=[faq_agent, order_agent, escalation_agent],
        tasks=tasks,
        verbose=2,
        process="sequential"  # 目前明确设置为顺序执行
    )
    result = crew.kickoff()
    # 整合最终输出（最后一个任务的结果）
    return result
```

### 步骤 6：测试协调与记忆功能

运行：`python multi_agent_bot.py`

交互示例：

```
欢迎来到书店支持团队！输入 'quit' 退出。
您的问题：书籍的配送需要多长时间？
团队回复：在美国境内需要 3-5 个工作日——您的书正在路上！
您的问题：你能跟踪一下吗？
团队回复：订单 #123 正在配送中——预计 2 天内送达。
您的问题：它迟到了——帮帮忙！
团队回复：已将‘它迟到了——帮帮忙！’升级给书店工作人员——请保持关注！
您的问题：quit
祝您阅读愉快——再见！
```

详细日志：查看转交记录：

```
[常见问题智能体] 非常见问题——正在转交给订单跟踪专家！
[订单智能体] 使用 OrderStatus——订单 #123...
[问题升级智能体] 历史记录显示订单已跟踪，现在情况紧急——正在升级！
```

### 工作原理

- **记忆**：`ConversationBufferMemory` 在智能体之间共享聊天历史。
- **通信**：任务包含转交信息（例如，“正在转交给…”），引导下一个智能体。
- **协调**：CrewAI 顺序运行任务，但智能体利用先前的输出和记忆进行调整。
- **输出**：问题升级智能体通常负责最终处理，进行总结或升级。

### 自定义协调方式

- **并行任务**：在 `Crew` 中设置 `process="parallel"` 以实现并行工作（需要仔细合并输出）。
- **更多上下文**：在任务输出中添加“与团队共享：[信息]”。
- **记忆类型**：对于长时间对话，可切换为 `ConversationSummaryMemory`。

### 故障排除

- **未转交**：检查任务描述——明确指定下一个智能体。
- **记忆缺失**：确保每个智能体的设置中都包含 `memory`。
- **输出混乱**：简化任务或使用 `verbose=1` 以提高清晰度。

### 为何这在 2025 年至关重要

协调一致的多智能体系统是 2025 年的支柱——想象一下支持团队每天处理成千上万的查询。你的书店团队展示了专业化和团队合作如何扩展 AI 的影响力。

### 下一步

第 6.3 节的练习将使用复杂场景测试此系统。

你已经让你的智能体能够对话和协调——共享记忆、转交任务并提供统一的答案。这就是多智能体的魔力，已为应对 2025 年的挑战做好准备。干得漂亮——接下来让我们测试它！

## 6.3 协作式问题解决示例

在第 6.2 节中，你构建了一个多智能体系统，其中常见问题、订单和升级智能体使用 CrewAI 进行协作，共享记忆并协调任务以处理客户查询。现在，是时候通过受现实世界启发的协作式问题解决示例来看看这种团队合作的实际运作了。本节将介绍三个场景——每个场景都展示了你的书店支持团队如何处理复杂的多步骤问题——演示了多智能体系统在 2025 年的强大功能。这些示例突出了智能体如何分工、沟通并共同解决问题，为你自己的实验铺平道路。

### 为何需要协作式问题解决？

单个智能体在处理复杂任务时可能会力不从心——多智能体系统通过以下方式大放异彩：

- **分工**：每个智能体专注于其优势领域（常见问题、订单、升级）。
- **共享上下文**：记忆和转交确保无缝的团队合作。
- **解决复杂性**：协同努力处理单个智能体无法完成的任务。在 2025 年，这种协作将推动 70% 的查询自动化和 30% 的生产力提升——你的系统正是这一趋势的缩影。

### 本节目标

探索三个示例：

1. 一个需要常见问题和订单信息的多部分查询。
2. 一个需要带上下文升级的紧急问题。
3. 一个通过团队合作澄清的模糊请求。你将看到第 6.2 节中的系统如何表现，并学习如何调整它。

### 前提条件

- 来自第 6.2 节的可运行系统（`multi_agent_bot.py`）。
- 已安装 CrewAI 和 LangChain（`pip install crewai langchain langchain-community python-dotenv`）。
- `.env` 文件中的 OpenAI API 密钥。

### 示例 1：多部分查询

**场景**：“你们的退货政策是什么？另外，你能跟踪我的订单吗？”

**过程解析**

1. **常见问题智能体**：
   - **输入**：“你们的退货政策是什么？另外，你能跟踪我的订单吗？”
   - **推理**：识别出“退货政策”是常见问题，但“跟踪我的订单”不是。
   - **操作**：回答常见问题部分——“30 天内可退货，需保持未读状态。”——然后说，“正在转交给订单跟踪专家进行跟踪！”

2. **订单智能体**：
   - **输入**：查询 + 常见问题智能体的输出。
   - **推理**：看到“跟踪”并使用 `OrderStatus` 工具。
   - **操作**：“订单 #123 正在配送中——预计 2 天内送达。”

3. **问题升级智能体**：
   - **输入**：查询 + 先前输出。
   - **推理**：没有紧急或复杂情况——团队合作已解决。
   - **操作**：整合：“30 天内可退货，需保持未读状态。订单 #123 正在配送中——预计 2 天内送达。”

**输出**

```
团队回复：30 天内可退货，需保持未读状态。订单 #123 正在配送中——预计 2 天内送达。
```

### 示例 2：带上下文的紧急问题

**场景**：用户先问，“配送需要多长时间？”，然后说，“它迟到了——现在就帮帮忙！”

**过程解析**

1. **第一个查询**：“配送需要多长时间？”
   - **常见问题智能体**：“在美国境内需要 3-5 个工作日——您的书正在路上！”
   - **订单智能体**：无需操作——转交。
   - **问题升级智能体**：确认已解决——“一切就绪！”
   - **输出**：“在美国境内需要 3-5 个工作日——您的书正在路上！”
   - **记忆**：存储此对话。

2. **第二个查询**：“它迟到了——现在就帮帮忙！”
   - **常见问题智能体**：无常见问题匹配——“正在转交给问题升级专家！”
   - **订单智能体**：检查记忆——“配送时间是 3-5 天”——但无需更新状态，转交。
   - **问题升级智能体**：看到紧急情况和先前的配送对话——“已将‘它迟到了——现在就帮帮忙！’升级给书店工作人员——请保持关注！”

**输出**

首次响应：在美国境内 3-5 个工作日——您的书籍已在路上！

第二次响应：已将“书迟到了——现在需要帮助！”升级给书店工作人员——请保持关注！

### 示例 3：澄清模糊请求

**场景**：“我需要帮助处理我的购买。”

### 流程解析

1. **FAQ 智能体**：
   - **推理**：请求过于模糊——没有匹配的常见问题解答。
   - **操作**：“转交给订单跟踪专员，检查是否与订单相关！”

2. **订单智能体**：
   - **推理**：“购买”可能指订单，但需要具体信息——尝试使用 `OrderStatus` 工具。
   - **操作**：“询问关于书籍订单的情况！”——转交给升级处理智能体。

3. **升级处理智能体**：
   - **推理**：仍然不清楚，团队在没有更多信息的情况下无法解决。
   - **操作**：“您能告诉我们更多关于您购买的信息吗？是订单问题还是其他事情？”

### 输出结果

**团队响应**：您能告诉我们更多关于您购买的信息吗？是订单问题还是其他事情？

### 与您的代码如何协同工作

您在 6.2 节创建的 `multi_agent_bot.py` 支持此功能：

- **记忆**：`ConversationBufferMemory` 跟踪历史记录（例如，从配送到延迟）。
- **任务**：顺序流程——FAQ 智能体尝试处理，如需要则移交，订单或升级处理智能体介入。
- **协调**：任务描述和智能体角色指导交接。
- **输出**：CrewAI 整合结果——最后一个智能体通常负责最终输出。

### 测试这些示例

1. **运行**：`python multi_agent_bot.py`
2. **尝试**：
   - “你们的退货政策是什么？能帮我追踪订单吗？”
   - “配送需要多长时间？” 然后 “书迟到了——现在需要帮助！”
   - “我需要帮助处理我的购买。”
3. **查看日志**：`verbose=2` 会显示每个智能体的推理过程和交接情况。

### 增强协作

- **动态交接**：添加任务依赖关系——例如，订单智能体等待 FAQ 智能体的输出。

```python
order_task.context = [faq_task]  # 在 create_tasks 函数中
```

- **更好的整合**：让升级处理智能体明确总结所有输出：

```python
escalation_task.description += " 如果没有升级需求，请总结团队的工作。"
```

- **记忆调整**：使用 `ConversationSummaryMemory` 提高效率：

```python
from langchain.memory import ConversationSummaryMemory
memory = ConversationSummaryMemory(llm=llm)
```

### 故障排除

- **丢失上下文**：确保任务描述中包含“历史记录”。
- **无协作**：检查交接短语——例如，“转交给...”必须与智能体角色匹配。
- **输出混乱**：调整 Crew 以明确返回 `tasks[-1].output`。

### 为何这在 2025 年很重要

这些示例展示了多智能体系统如何解决实际问题——多部分查询、紧急升级和模糊请求——就像顶级公司的支持团队一样。您的书店团队是 2025 年 AI 潜力的实践演示。

### 下一步

6.4 节的练习将让您构建并测试自己的多智能体场景。

您已经看到您的智能体如何协作——分工、共享上下文并作为一个团队解决问题。这就是 2025 年级别的 AI——智能、协调并准备好应对现实世界。接下来，让我们测试它！

## 6.4 练习：创建一个多智能体系统并演示协作

这个练习是您展示第 6 章所有内容的机会——设计、实现和协调一个多智能体系统。您将使用 CrewAI 构建一个书店支持团队，智能体们协作处理客户查询，利用共享记忆和任务交接。最后，您将通过测试场景演示他们的团队合作，证明您能够构建一个能够协作解决复杂问题的、面向 2025 年的系统。这是您多智能体掌握能力的实践证明——让我们开始吧！

#### 目标

- 创建一个具有不同角色（FAQ、订单、升级处理）的多智能体系统。
- 实现共享记忆和任务协调。
- 通过静态和实时测试用例演示协作。
- 反思性能和潜在的改进。

### 前提条件

- Python 3.12、虚拟环境，并已安装依赖项（`pip install crewai langchain langchain-community python-dotenv`）。
- `.env` 文件中有 OpenAI API 密钥（例如，`OPENAI_API_KEY=sk-abc123...`）。
- 熟悉 6.1-6.3 节的内容。

### 分步说明

#### 第 1 部分：设置您的环境

1. **激活虚拟环境**：
   - `cd ai-agent-dev`（或您的文件夹）。
   - Windows: `venv\Scripts\activate`
   - macOS/Linux: `source venv/bin/activate`
   - 在提示符中看到 `(venv)`。

2. **创建文件**：创建 `bookstore_team.py`。

#### 第 2 部分：构建多智能体系统

1. **导入和设置**：
   - 添加：

```python
from dotenv import load_dotenv
import os
from crewai import Agent, Crew, Task
from langchain.llms import OpenAI
from langchain.tools import Tool
from langchain.memory import ConversationBufferMemory

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")
if not api_key:
    raise ValueError("OpenAI API key not found!")
llm = OpenAI(api_key=api_key, temperature=0.7)
memory = ConversationBufferMemory()
```

2. **定义工具**：
   - 添加：

```python
def lookup_book_info(query):
    mock_db = {
        "What’s in stock?": "‘The Cosmic Library’ and ‘Python Tales’ are ready to read!",
        "Any book deals today?": "Buy 2 books, get 10% off—stock up!"
    }
    return mock_db.get(query, "No info—ask something bookish!")

def check_order_status(query):
    if "order" in query.lower():
        return "Order #123 is shipping—due in 2 days."
    return "Got an order number? I’ll check!"

def escalate_issue(query):
    return f"Escalated '{query}' to our book experts—help’s on the way!"

tools = [
    Tool(name="BookLookup", func=lookup_book_info, description="Find bookstore details."),
    Tool(name="OrderStatus", func=check_order_status, description="Track book orders."),
    Tool(name="Escalate", func=escalate_issue, description="Escalate tricky issues.")
]
```

3. **创建智能体**：
   - 添加：

```python
faq_agent = Agent(
    role="Bookstore FAQ Guru",
    goal="Answer FAQs with a bookish smile.",
    backstory="You live for books and quick answers.",
    llm=llm,
    tools=[tools[0]],
    memory=memory,
    verbose=True
)

order_agent = Agent(
    role="Order Tracker",
    goal="Keep customers updated on their book orders.",
    backstory="You’re the shipping whisperer of the bookstore.",
    llm=llm,
    tools=[tools[1]],
    memory=memory,
    verbose=True
)

escalation_agent = Agent(
    role="Escalation Hero",
    goal="Solve tough problems by escalating with context.",
    backstory="You’re the team’s safety net for tricky cases.",
    llm=llm,
    tools=[tools[2]],
    memory=memory,
    verbose=True
)
```

4. **定义任务**：
   - 添加：
