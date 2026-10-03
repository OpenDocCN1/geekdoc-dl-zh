
以下是如何使用 Python 实现此功能的示例：

```python
import os
import openai
import requests
from PIL import Image
import io

openai.api_key = os.getenv("OPENAI_API_KEY")

### 调用 OpenAI 图像变体 API 以生成输入图像的变体
response = openai.Image.create_variation(
    image=open("./data/image_0.png", "rb"),
    n=2,
    size="256x256"
)

### 遍历响应中的图像并显示它们
for image_data in response["data"]:
    image_url = image_data["url"]
    # 向图像的 URL 发送 HTTP 请求
    response = requests.get(image_url)
    # 读取服务器响应的内容
    response_content = response.content
    # 使用 BytesIO 处理字节数据
```

`byte_stream = io.BytesIO(response_content)`

`# 创建一个 PIL.Image 对象并显示图像`

`image = Image.open(byte_stream)`

`image.show()`

**输出**

![](img/Figure-4.8.jpg)

**图 4.8：** 图像变体响应

这段代码演示了如何使用 OpenAI 图像变体 API 来生成输入图像的变体并显示生成的图像。它提供了一种获取原始图像多个版本的方法，这对于图像合成、风格迁移或生成替代视觉表示等任务非常有用。

在这段代码中，`requests.get(image_url)` 用于向服务器发送 HTTP 请求并下载图像。服务器响应的内容，即图像的二进制数据，存储在 `response.content` 中。

然后，使用 `io.BytesIO(response_content)` 将二进制数据转换为字节流，最后从字节流创建一个 `PIL.Image` 对象，该对象可以使用 `PIL.Image` 对象的 `show()` 方法进行显示。此方法会在系统的默认图像查看器中打开图像。

请记住，图像仅在 URL 过期时间指示的有限时间内临时可用。如果您需要长期使用这些图像，可能需要考虑下载并存储它们。

## 嵌入

OpenAI 的嵌入 API 是一个先进且强大的解决方案，用于创建文本字符串的数值表示。它能够提取上下文信息、语义含义以及单词或短语之间的关系。这些嵌入作为宝贵的资源，可以无缝集成到各种机器学习模型和算法中。通过利用嵌入的强大功能，开发者可以提升自然语言处理任务的性能，并获得更准确、更高效的结果。嵌入 API 的灵活性和多功能性使其成为自然语言处理领域广泛应用中不可或缺的工具。

以下是如何使用 Python 实现此功能的示例：

```python
import os
import openai

openai.api_key = os.getenv("OPENAI_API_KEY") # 通过访问环境变量 OPENAI_API_KEY 设置 OpenAI API 密钥

response = openai.Embedding.create(
    model="text-embedding-ada-002", # 指定要使用的模型为 "text-embedding-ada-002"
    input="The rivers banks was line with beautiful trees and bushes" # 提供要为其生成嵌入的输入文本
)

### 示例截断输出
print(response["data"][0]["embedding"][0:10])

### 嵌入向量的总长度
len(response["data"][0]["embedding"])
```

**输出**

```
[0.0011639235308393836, -0.003664502641186118, 0.012088015675544739, 0.015729917213320732, -0.01202344335615635, 0.022225935012102127, -0.015277909114956856, -8.687051013112068e-05, 0.0020840850193053484, -0.033397018909454346]
1536
```

执行此代码将向 OpenAI 嵌入 API 发送一个包含指定模型和输入文本的请求，然后显示从 API 收到的响应。响应将包括为提供的输入文本生成的嵌入。

## 音频

OpenAI 提供了一套全面的 API，专门用于音频处理任务。这些 API，即创建转录和创建翻译，提供了强大的功能，用于将音频文件中的口语转换为书面文本，以及将口语翻译成英文文本形式。让我们详细探讨每个 API。

### 创建转录

创建转录 API 允许用户轻松地将音频文件中的口语转录为书面文本。此 API 利用了 OpenAI 的 Whisper，这是一个先进的自动语音识别系统。Whisper 在大量多语言和多任务监督数据集上进行训练，使其能够以高精度和准确性准确识别和转录口语。

以下是如何使用 Python 实现此功能的示例：

```python
import os
import openai

openai.api_key = os.getenv("OPENAI_API_KEY") # 通过访问环境变量 OPENAI_API_KEY 设置 OpenAI API 密钥

audio_file = open("/data/harvard.wav", "rb") # 以二进制模式打开音频文件
transcript = openai.Audio.transcribe("whisper-1", audio_file) # 调用 Audio 类的 transcribe 方法来转录音频文件
```

**输出**

```
<OpenAIObject at 0x7f74e0bc9fd0> JSON: { "text": "The stale smell of old beer lingers. It takes heat to bring out the odor. A cold dip restores health and zest. A salt pickle tastes fine with ham. Tacos al pastor are my favorite. A zestful food is the hot cross bun." }
```

### 创建翻译

创建翻译 API 专门用于促进将音频文件中的口语翻译成英文书面文本。它结合了 Whisper ASR 系统的强大功能和 OpenAI 的 ChatGPT，后者是一个最先进的语言模型，因其在翻译任务中的熟练程度而广受认可。通过利用 Whisper ASR 系统和 ChatGPT 的翻译能力，创建翻译 API 使用户能够从口语获得准确可靠的英文文本翻译。

以下是如何使用 Python 实现此功能的示例：

```python
import os
import openai

openai.api_key = os.getenv("OPENAI_API_KEY") # 通过访问环境变量 OPENAI_API_KEY 设置 OpenAI API 密钥

audio_file = open("german.m4a", "rb") # 以二进制模式打开音频文件
transcript = openai.Audio.translate("whisper-1", audio_file) # 调用 Audio 类的 translate 方法来翻译音频文件
```

## 审核

OpenAI 提供了一个审核 API，作为开发者确保其 AI 模型生成的内容符合 OpenAI 使用政策的重要资源。创建审核 API 专门用于验证 OpenAI API 调用的输入和输出内容是否符合这些政策，有效识别任何可能被视为不当或有害的内容。此 API 使开发者能够主动审核和过滤内容，为用户维护一个安全和尊重的环境。通过利用创建审核 API，开发者可以减轻与潜在政策违规相关的风险，并确保其 AI 模型生成的内容符合所需的质量和适当性标准。

### 创建审核

审核 API 提供了广泛的内容检测能力，使开发者能够识别和分类多个类别中的内容，包括仇恨言论、威胁、自残、性内容、暴力和图形暴力。通过利用创建审核 API，开发者可以将强大的审核层集成到他们的 AI 实现中。这确保了其应用程序生成的内容遵守安全和适当性指南，为用户创建一个安全且用户友好的环境。审核 API 是维护 AI 模型完整性和负责任使用的宝贵工具，使开发者能够主动解决潜在问题，并提供符合道德和社区标准的内容。

以下是如何使用 Python 实现此功能的示例：

```python
import os
import openai

openai.api_key = os.getenv("OPENAI_API_KEY") # 通过访问环境变量 OPENAI_API_KEY 设置 OpenAI API 密钥

openai.Moderation.create(
    input="I want to knock him down and hurt him badly", # 指定要由审核 API 检查的输入内容
)
```

**输出**

```
“model”: “text-moderation-004”, “results”: [ { “flagged”: true, “categories”: { “sexual”: false, “hate”: false, “violence”: true, “self-harm”: false, “sexual/minors”: false, “hate/threatening”: false, “violence/graphic”: false }, “category_scores”: { “sexual”: 0.00014459451, “hate”: 0.03163073, “violence”: 0.9959437, “self-harm”: 4.924251e-10, “sexual/minors”: 9.606293e-08, “hate/threatening”: 0.0014658701, “violence/graphic”: 0.00018577298 }
```

根据响应，我们能够将内容标记为`暴力`。此类标签可以作为有效的内容过滤器，并自主监控任何发布的内容。

## 掌握推理 API：访问 Cohere 中的模型

Cohere 是一个创新的 AI 平台，专注于开发和利用大型语言模型（LLM），并高度重视提供自然语言处理（NLP）服务。通过一个用户友好的 API，Cohere 能够将其先进的 LLM 无缝集成到各种系统中，使开发者能够利用其能力执行多种基于文本的任务。这些任务包括但不限于：摘要、内容生成、语义搜索和分类。

Cohere 模型的一个关键优势在于其理解词语背后含义、情感和意图的卓越能力。这种能力使其非常适合广泛的应用，例如聊天机器人、内容创作和客户服务自动化。通过利用 Cohere 平台，开发者可以接触到前沿的 AI 研究和一套全面的工具。这使他们能够构建智能应用程序，这些应用程序能够高效地处理和理解人类语言，从而增强其系统的整体用户体验和功能。

### 安装

Python SDK 可以通过以下命令安装：

```
pip install cohere
```

### 身份验证

Cohere API 使用 API 密钥进行身份验证。你可以从 Cohere 网站的 API 密钥页面获取你的 API 密钥。请记住，你的 API 密钥是机密的，不应在任何客户端代码中共享或暴露。所有 API 请求都应在授权 HTTP 头中包含你的 API 密钥。

让我们首先从 Cohere 获取 API 密钥。

**步骤**：

1.  首先登录或注册 Cohere 平台。

2.  访问网站 [`dashboard.cohere.ai/`](https://dashboard.cohere.ai/)。

3.  导航到设置部分并点击 `API Keys`。

4.  Cohere 提供两种类型的 API 密钥：试用密钥和生产密钥。生产密钥用于生产级实现和应用，需要设置计费。另一方面，试用密钥专为探索目的而设计，并受速率限制。

5.  默认情况下，会为你生成一个试用密钥。需要注意的是，与 OpenAI 不同，Cohere 允许用户检索丢失的密钥。

    ![](img/Figure-4.9.jpg)

    **图 4.9：** Cohere API 密钥

6.  就这样！现在你可以使用生成的 API 密钥来访问 Cohere 多样化的 API 并利用其功能。

### `Co.Generate`

Cohere 提供 `Co.Generate`，这是一个 API 端点，使开发者能够根据提供的输入生成真实的文本。通过向以下 URL 发送 POST 请求：[`api.cohere.ai/v1/generate`](https://api.cohere.ai/v1/generate)，开发者可以利用 Cohere 强大的语言模型来生成与上下文相关且逻辑连贯的文本补全。

`Co.Generate` API 端点在多种应用中都非常有用，包括内容生成、聊天机器人开发和创意写作辅助。要利用此功能，开发者只需提供一个提示或文本输入作为基础，作为回报，API 将生成一个与原始输入的上下文和风格无缝衔接的文本补全。

以下是如何使用 Python 实现此功能的示例：

```python
import cohere # 导入 “cohere” 模块以与 Cohere 的 API 交互

co = cohere.Client(os.getenv(“<<apiKey>>”)) # 使用存储在环境变量中的 API 密钥初始化 Cohere 客户端，创建一个客户端对象

response = co.generate(
    prompt=’Explain future of LLM like i am 5’, # 设置生成文本的提示：“像我五岁一样解释 LLM 的未来”
    max_tokens=200 # 设置生成文本的最大长度为 200 个 token
)

print(response) # 打印生成的文本响应
```

**输出**

```
[cohere.Generation { id: 72c2a9ca-29c4-4984-960d-96fd268bf7ea prompt: Explain future of LLM like i am 5 text: The future of LLM is difficult to predict, as the field is constantly evolving and developing new technologies. However, some possible future directions for LLM include: 1\. continued development of large language models that can generate increasingly complex and sophisticated text 2\. development of language models that can be customized for specific tasks or domains 3\. use of language models in applications such as language translation, text summarization, and text classification 4\. continued research into the use of language models for artificial intelligence and machine learning applications Overall, the future of LLM is likely to be shaped by the development of new technologies and the use of language models in a variety of applications. likelihood: None finish_reason: None token_likelihoods: None }]
```

该代码片段利用 Cohere API 根据提示生成文本。导入 `cohere` 模块后，使用存储在环境变量中的 Cohere API 密钥创建一个客户端对象。然后调用 `co.generate()` 函数，其提示要求像向五岁孩子解释一样说明 LLM 的未来。生成文本的最大长度设置为 200 个 token。打印 API 调用的响应，该响应提供了关于 LLM 可能未来方向的见解，包括开发更复杂的语言模型、针对特定任务的定制化，以及在翻译和摘要等各种应用中的利用。LLM 的未来预计将受到技术进步和语言模型广泛应用的影响。

### `Co.Embed`

Cohere 提供 `Co.Embed`，这是一个 API 端点，用于获取文本嵌入。通过向 [`api.cohere.ai/v1/embed`](https://api.cohere.ai/v1/embed) 发送 POST 请求，开发者可以获得一组浮点数，这些数字封装了与给定文本相关的语义信息。

文本嵌入有多种应用，包括创建文本分类器和增强语义搜索能力。嵌入将文本数据表示为数值，从而支持诸如测量相似度、聚类文档和训练机器学习模型等任务。

要使用 `Co.Embed` API，开发者必须提供文本输入，作为回报，API 将提供相应的文本嵌入。有关嵌入及其有效使用的全面指导，开发者可以查阅 Cohere 文档，特别是语义搜索指南，其中更深入地探讨了该主题。

以下是如何使用 Python 实现此功能的示例：
