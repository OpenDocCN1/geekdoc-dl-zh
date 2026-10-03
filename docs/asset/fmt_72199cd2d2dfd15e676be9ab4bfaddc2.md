
# 管理对话历史

```python
# Example of managing conversation history
conversation_history = []

def send_message_to_claude(user_input, history):
    # Add user message to history
    history.append({"role": "user", "content": user_input})

    # Implement a context management strategy (e.g., simple truncation)
    # This is a simplified example; real-world truncation needs token counting
    while calculate_token_count(history) > MAX_CONTEXT_TOKENS * 0.8:  # Keep some buffer
        # Remove oldest messages (excluding system prompt if any)
        if len(history) > 1:  # Ensure at least the current user message remains
            history.pop(0)
        else:
            break  # Cannot truncate further

    try:
        message = client.messages.create(
            model="claude-4-opus",
            max_tokens=1024,
            messages=history  # Send the potentially truncated history
        )
        assistant_response = message.content[0].text
        # Add assistant response to history
        history.append({"role": "assistant", "content": assistant_response})
        return assistant_response
    except Exception as e:
        print(f"API error: {e}")
        # Handle error, potentially remove the last user message if it caused the issue
        history.pop()
        return "Sorry, I encountered an error."

# Placeholder for token counting function (requires a tokenization library)
def calculate_token_count(messages):
    # In a real application, use a library like `tiktoken` (for OpenAI models)
    # or an equivalent provided by Anthropic if available, or estimate.
    # This is a simplification.
    total_chars = sum(len(m['content']) for m in messages)
    return total_chars // 4  # Very rough estimation

MAX_CONTEXT_TOKENS = 200000  # Example limit for a large context window model

# Example usage:
# response1 = send_message_to_claude("Hello, what can you do?", conversation_history)
# response2 = send_message_to_claude("Tell me more about that.", conversation_history)
# ... conversation continues, history grows and is managed ...
```

> **深入掌握的关键点：** 精确的令牌计数对于有效的上下文管理至关重要，尤其是在采用截断或摘要策略时。请依赖模型提供商推荐或使用的令牌化方法，以获得精确的令牌计数。

## 深入案例研究：构建文档分析助手

**背景：** 一家咨询公司需要一个内部工具，帮助分析师快速理解并从冗长的客户报告（PDF、文本文件）中提取关键信息。手动阅读每份报告非常耗时。

**问题：** 客户报告通常长达数十或数百页，远远超出了即使是大型语言模型的上下文窗口。分析师需要就报告提出具体问题或获取部分章节的摘要。

**目标：** 构建一个应用程序，允许分析师上传报告，然后利用 Claude 4 的理解能力，使用自然语言查询其内容。

**已实施的解决方案（概念性 RAG 方法）：**

1. **文档处理：**
   - 当报告被上传时，系统会处理它以提取文本内容。
   - 文本被分割成更小的、重叠的块（例如，段落或固定大小的文本块）。
   - 每个块都使用嵌入模型转换为数值向量表示（嵌入）。
   - 这些块及其对应的嵌入被存储在向量数据库或搜索索引中。

2. **查询处理：**
   - 当分析师就报告提出问题时，该问题也会被转换为一个嵌入。
   - 此查询嵌入用于在向量数据库中搜索与原始文档语义最相似的块。

3. **提示构建（RAG）：**
   - 为 Claude 4 构建一个提示。该提示包括：
     - 定义助手角色的系统指令（例如，“你是一个文档分析助手。仅根据提供的文本片段回答问题。”）。
     - 用户的问题。
     - 从文档中检索到的相关文本块。
   - 提示结构可能如下所示：

```
System: You are a document analysis assistant. Answer questions based ONLY on the provided text snippets.

User:

Document Snippets:

[Chunk 1 text]

[Chunk 2 text]

...

Question: [Analyst's question]
```

4. **Claude 4 交互：**
   - 构建好的提示（包含问题和相关上下文）被发送到 Claude 4 API。
   - Claude 4 根据提供的片段生成答案。

5. **响应：**
   - 生成的答案被返回给分析师。

**取得的成果：** RAG 方法使应用程序能够处理远超上下文窗口的文档。通过仅为每次查询提供文档的*相关*部分，Claude 4 能够准确高效地回答具体问题，显著减少了分析师手动搜索信息的时间。

**关键经验：** RAG 是一种强大的模式，用于在处理大型外部知识源时克服上下文窗口的限制。它将负担从试图将所有内容塞入提示，转变为智能地检索并仅提供模型回答特定查询所需的内容。

## 高级 API 功能

除了基本的文本生成，Claude 4 API 还提供了用于更复杂交互的功能。

### 工具使用（函数调用）

Claude 4 可以被提示使用外部工具或函数来执行操作或检索实时信息。这通常通过向模型描述可用工具，并让其输出使用这些工具的结构化请求来实现。然后，你的应用程序拦截这些请求，执行工具，并将结果提供回模型，以便它继续对话或任务。

工具描述示例（概念性）：

```json
{
  "name": "get_current_weather",
  "description": "Get the current weather in a given location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "The city and state, e.g. San Francisco, CA"
      }
    },
    "required": ["location"]
  }
}
```

你的应用程序会将此描述提供给 Claude。如果用户问“波士顿的天气怎么样？”，Claude 可能会响应一个结构化输出，表明它想使用`get_current_weather`工具，参数为`{"location": "Boston"}`。你的代码执行天气查询，并将结果发送回 Claude，使其能够制定自然语言响应，例如“波士顿当前的天气是……”。

### 流式响应

对于聊天机器人等交互式应用程序，等待整个响应生成可能会引入明显的延迟。API 支持流式响应，即模型的输出在生成时以块的形式发送回来。这允许应用程序实时向用户显示响应，从而提高感知性能。

客户端库通常提供流式接口：

```python
# Example of streaming response
try:
    with client.messages.stream(
        model="claude-4-opus",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Tell me a story about a brave knight."}]
    ) as stream:
        for text_chunk in stream.text_stream:
            print(text_chunk, end="")  # Print chunks as they arrive
        print()  # Newline at the end
except Exception as e:
    print(f"An error occurred: {e}")
```

### 延迟优化

最小化延迟对于响应式应用至关重要。影响延迟的因素包括：

- **模型选择：** 更大、更强大的模型通常比小型模型具有更高的延迟。请选择满足您需求的最小模型。
- **请求大小：** 更大的提示（更多令牌）通常需要更长的处理时间。有效的上下文管理在此处有所帮助。
- **网络条件：** 您的应用程序与 API 端点之间的延迟。
- **流式传输：** 虽然不减少总生成时间，但流式传输通过增量显示输出来改善感知延迟。

## 错误处理与最佳实践

健壮的应用程序需要适当的错误处理并遵守最佳实践。

### 常见 API 错误

- **身份验证错误 (401)：** 无效或缺失的 API 密钥。
- **速率限制错误 (429)：** 短时间内请求过多。实现带有指数退避的重试逻辑。
- **上下文窗口超出错误 (400)：** 输入提示过长。审查并调整您的上下文管理策略。
- **服务器错误 (5xx)：** API 提供商方面的问题。实现重试逻辑。

### 最佳实践

- **保护 API 密钥：** 使用环境变量或密钥管理。
- **实现重试逻辑：** 针对速率限制或服务器错误等临时性错误。
- **监控使用情况：** 跟踪令牌使用量和成本。
- **验证输入：** 在将用户输入包含在提示中之前，对其进行清理和验证，以防止提示注入攻击。
- **处理模型限制：** 注意 LLM 可能会产生幻觉或有偏见的输出。设计您的应用程序以减轻这些风险，尤其是在敏感用例中。
- **从简单开始：** 从基本的文本生成开始，逐步引入更高级的功能，如工具使用或流式传输。
- **阅读文档：** 官方 API 文档是您获取有关端点、参数和最佳实践最新信息的主要来源。

> **基本说明与直接实际影响：** API 成本通常基于令牌使用量（输入令牌 + 输出令牌）。高效的上下文管理通过减少每次请求中发送的令牌数量直接影响成本。

## 实际应用练习：通过 API 实现长文档摘要

**问题陈述：** 您有一组文本文档，其中一些文档太长，无法放入 Claude 4 的上下文窗口中。您需要创建一个函数，该函数接受文档文本作为输入，并使用 Claude 4 API 返回简洁的摘要。

**目标：** 实现一个摘要函数，通过分块文档并迭代地总结块或使用 map-reduce 方法来处理超过上下文窗口的文档。

### 详细、解释和注释的解决方案

此解决方案将使用简单的分块和迭代摘要方法。对于非常长的文档，map-reduce 方法（总结块，然后总结摘要）可能更有效，但这种迭代方法演示了通过分解来处理大型输入的核心概念。

#### 分步方法

1. **定义块大小：** 确定合适的块大小（以字符或估计令牌为单位），该大小应远低于模型的上下文窗口限制，为提示指令和生成的摘要留出空间。
2. **分割文档：** 根据定义的大小将输入文档文本分割成块。注意不要在句子或段落中间分割；理想情况下，在自然断点（句子末尾、段落）处分割。
3. **迭代摘要：**
   - 初始化一个空字符串或列表以保存不断演变的摘要。
   - 按顺序处理每个块。
   - 对于第一个块，向 Claude 4 发送一个提示，要求其总结该块。
   - 对于后续块，发送一个包含当前生成的摘要*和*新块的提示，要求 Claude 生成一个包含新信息的更新摘要。
   - 或者，您可以独立总结每个块，然后总结摘要集合。下面展示了迭代方法。
4. **构建 API 调用：** 对于每个块，为 API 调用构建 `messages` 列表。提示应清楚地指示 Claude 摘要任务并提供相关文本。
5. **处理 API 响应：** 从 API 响应中提取生成的摘要。
6. **返回最终摘要：** 处理完所有块后，最终生成的摘要即为结果。

#### Python 实现（概念性）
