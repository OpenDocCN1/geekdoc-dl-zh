
# OpenAI 模型定价

| 模型 | 价格 |
|------|------|
| DALL·E 3 (标准, 大分辨率) | $0.080 / 图像 |
| DALL·E 3 (高清, 1024x1024) | $0.080 / 图像 |
| DALL·E 3 (高清, 大分辨率) | $0.120 / 图像 |
| DALL·E 2 (1024x1024) | $0.020 / 图像 |
| DALL·E 2 (512x512) | $0.018 / 图像 |
| DALL·E 2 (256x256) | $0.016 / 图像 |
| Whisper | $0.006 / 分钟 |
| TTS | $0.015 / 1K 字符 |
| TTS HD | $0.030 / 1K 字符 |
| ada v2 | $0.0001 / 1K tokens |

旧模型的定价可在[已弃用模型部分](https://platform.openai.com/docs/deprecations/)³⁴中找到。

定价模型清晰易懂。此外，当你注册 OpenAI 时，你会获得 18 美元的免费额度，可在前 3 个月内使用。对于大多数用例来说，这足以让你入门。

## 下一步是什么？

OpenAI 定期添加新模型并弃用旧模型，这可能会让人感到困惑。生成式 AI 是一个快速发展的领域，因此模型在不断改进。跟上最新模型的最佳方式是关注[官方博客](https://openai.com/blog/)³⁵。

截至目前，用于文本生成、推理和复杂任务以及编程代码生成的最准确和最新的模型是 GPT-3.5 和 GPT-4。它们是最强大的模型，并将在未来得到维护和改进。许多其他模型可能仍会存在一段时间，但它们要么会被关闭，要么会被更新的模型取代。

³³https://openai.com/api/pricing/

³⁴https://platform.openai.com/docs/deprecations/

³⁵https://openai.com/blog/

GPT-4 比 GPT-3.5 更昂贵，但功能更强大，能执行更复杂的任务。如果你正在构建一个生产就绪的应用程序，你应该使用 GPT-4。如果你正在构建一个原型或概念验证，你可以使用 GPT-3.5，因为它更便宜。

随着我们深入研究这些模型，你将更好地理解如何使用 API 来创建、生成和编辑文本与图像，无论是使用基础模型还是你自己的微调模型。通过实践更多示例，你将更好地理解 token 和定价。最终，你将能够使用 OpenAI 生态系统创建生产就绪的智能应用程序。

## 使用 GPT 聊天补全

OpenAI 模型是作为补全式模型进行训练的，这意味着它们被设计用来预测文本序列中的下一个词。这是自然语言处理中的一项常见任务，也是许多其他任务的基础，例如翻译、问答、文本分析等。

要使用聊天补全，你需要一个 OpenAI API 密钥。你可以在你的 OpenAI 控制面板[^36]中生成它。然后，你需要使用 API 端点向 API 发送请求并获取响应。

OpenAI 提供了多种模型。然而，如果你刚开始，可以在 GPT-3.5-Turbo 或 GPT-4 之间选择。

## 一个入门示例

让我们用 GPT-3.5 发起一次聊天：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
messages = [
    {
        "role": "system",
        "content":
            "You are a smart and creative person."
    },
    {
        "role": "user",
        "content": "Hi there!"
    }
]

response = client.chat.completions.create(
    model=model,
    messages=messages
)
print(response)
EOF
```

现在执行 Python 脚本：

```bash
python src/app.py
```

API 应该返回一个类似于以下内容的输出（为了可读性进行了美化）：

```python
ChatCompletion(
    id='chatcmpl-8jvdNPNv79231cVHtn3zjNt3GqkAY',
    choices=[
        Choice(
            finish_reason='stop',
            index=0,
            logprobs=None,
            message=ChatCompletionMessage(
                content='Hello! How can I help you today?',
                role='assistant',
                function_call=None,
                tool_calls=None
            )
        )
    ],
    created=1705956997,
    model='gpt-3.5-turbo-0613',
    object='chat.completion',
    system_fingerprint=None,
    usage=CompletionUsage(
        completion_tokens=9,
        prompt_tokens=22,
        total_tokens=31
    )
)
```

响应是一个 `ChatCompletion` 对象。该对象包含以下键：

- `id`：这是补全的 ID。你可以使用此 ID 稍后检索补全。

- `created`：这是补全创建的时间戳。

- `model`：这是用于生成补全的模型。

- `object`：这是对象的类型。在这种情况下，它是一个聊天补全。

- `system_fingerprint`：一个用于识别 OpenAI 模型后端配置的参数，有助于跟踪此配置的更改是否会影响输出的确定性。

- `usage`：这是一个对象，包含提示中使用的 token 数量、模型生成的 token 数量以及总 token 数量（提示 + 生成）。

- 最后，响应包含一个 `choices` 列表。每个 choice 包含以下键：

  - `finish_reason`：这是补全停止的原因。它可以是 `stop`、`length`、`function_call`、`content_filter` 或 `null`。`stop` 表示补全停止是因为它达到了停止序列。`length` 表示补全停止是因为它达到了最大 token 数。`function_call` 表示补全停止是因为它达到了函数调用。`content_filter` 表示内容被内容过滤器标记。`null` 表示 API 仍有更多 token 要生成。

  - `index`：这是 choice 在 `choices` 列表中的索引。

  - `logprobs`：这是补全中每个 token 的对数概率列表。如果你想知道补全中每个 token 的概率，这很有用。

  - `message`：这是模型生成的消息。它包含以下键：

    - `content`：这是消息的内容。

    - `role`：这是消息的角色。它可以是 `user` 或 `assistant`。

    - `function_call`：这是用于生成消息的函数调用。如果你想知道消息是如何生成的，这很有用。

    - `tool_calls`：这是用于生成消息的工具调用列表。如果你想知道消息是如何生成的，这很有用。

如果你想获取消息的内容，可以使用以下代码：

```python
print(response.choices[0].message.content)
```

这是完整的代码：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"

messages = [
    {
        "role": "system",
        "content":
            "You are a smart and creative person."
    },
    {
        "role": "user",
        "content": "Hi there!"
    }
]

response = client.chat.completions.create(
    model=model,
    messages=messages
)

print(response.choices[0].message.content)
EOF
```

现在执行 Python 脚本：

```bash
python src/app.py
```

## 系统、用户和助手角色

当我们向 API 发送请求时，我们使用了 `messages` 参数。此参数是一个字典列表。每个字典包含消息的 `role` 和 `content`。有三种可能的角色：

- `system`：这是用于设置助手上下文和行为的初始提示。

- `user`：此角色代表用户，用于向模型发送消息。

- `assistant`：此角色代表助手（AI 模型），用于向用户发送消息。

## 系统角色

`messages` 列表应至少包含一条具有 `system` 角色的消息。这是一个示例：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"

messages = [
    {
        "role": "system",
        "content": "You are a smart and creative person."
    }
]

response = client.chat.completions.create(
    model=model,
    messages=messages
)

print(response.choices[0].message.content)
EOF
```

上面使用了具有系统角色的消息内容来定义助手的行为。在这种情况下，模型被设计为以智能和创造性的方式响应用户。它还可以建立对话的上下文。例如，如果你想讨论电影，你可以使用以下消息设置上下文：

```python
{
    "role": "system",
    "content": "You are a movie expert."
}
```

## 用户角色

消息列表可以包含一条或多条具有用户角色的消息。这是一个示例：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"

messages = [
    {
        "role": "system",
        "content": "You are a smart assistant."
    },
    {
        "role": "user",
        "content": "Hi there."
    },
    {
        "role": "user",
        "content": "How is everything going?"
    }
]

response = client.chat.completions.create(
    model=model,
    messages=messages
)

print(response.choices[0].message.content)
EOF
```

具有用户角色的消息内容用于定义模型的指令。在上面的示例中，没有明确的指令，但模型在所有情况下都会发起对话。

## 助手角色

助手角色的使用是可选的，但在某些情况下可能很有用。例如，如果你想训练模型以特定方式响应用户，你可以使用助手角色来向模型展示如何响应。本指南后面会展示一些示例。

## 使用聊天补全进行少样本学习

少样本学习是一种技术，允许你在小数据集上训练模型以执行特定任务。当你不需要或无法在大数据集上训练时，这很有用。

少样本学习是一种提示工程技术，它允许你根据提示从模型获得特定的输出。

这是一个我们训练模型将任何句子转换为《芝加哥手册》标题大小写的示例。这意味着每个单词的首字母大写，但冠词、连词和介词除外。以下是一些示例：

- 正确示例：“the quick brown fox jumps over the lazy dog” -> “The Quick Brown Fox Jumps Over the Lazy Dog”

- 错误示例：“the quick brown fox jumps over the lazy dog” -> “The Quick Brown Fox Jumps Over **The** Lazy Dog”

以下是展示如何使用API和少样本学习技术的基本示例代码：

```python
cat > src/app.py << EOF
from api import client

# We are using GPT-4 here
model = "gpt-4"

messages = [
    {
        "role": "user",
        "content":
            "electrons dance the tango of uncertainty,"
            "entangling bits in a choreography that outpaces"
            "the swiftest supercomputers."
    },
    {
        "role": "assistant",
        "content":
            "Electrons Dance the Tango of Uncertainty, "
            "Entangling Bits in a Choreography That Outpaces "
            "the Swiftest Supercomputers."
    },
    {
        "role": "user",
        "content":
            "cloud architectures whisper across the sky, "
            "weaving a tapestry of data that blankets the digital "
            "landscape in a seamless symphony of bytes."
    },
    {
        "role": "assistant",
        "content":
            "Cloud Architectures Whisper Across the Sky, "
            "Weaving a Tapestry of Data That Blankets the Digital "
            "Landscape in a Seamless Symphony of Bytes."
    },
    {
        "role": "user",
        "content":
            "artificial Intelligence, the alchemist of the digital "
            "age, transmutes raw data into a golden labyrinth of "
            "insights, charting new territories in the realm of "
            "human thought."
    },
    {
        "role": "assistant",
        "content":
            "Artificial Intelligence, the Alchemist of the Digital "
            "Age, Transmutes Raw Data Into a Golden Labyrinth of "
            "Insights, Charting New Territories in the Realm of "
            "Human Thought."
    },
    {
        "role": "user",
        "content":
            "the internet of things is a vast ocean of data, "
            "a sea of information that ebbs and flows "
            "with the tides of time."
    }
]

response = client.chat.completions.create(
  model=model,
  messages=messages,
  temperature=1.2,
)

print(response.choices[0].message.content)
EOF
```

执行Python脚本：

```bash
python src/app.py
```

API应返回以下输出：

```
The Internet of Things Is a Vast Ocean of Data, a Sea of Information That Ebbs and Flows With the Tides of Time.
```

## 格式化输出

在本指南的这一部分，我们将了解如何指示模型返回特定的输出。
