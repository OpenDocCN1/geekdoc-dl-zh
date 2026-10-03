
需要注意的是，`Whisper`和基础`GPT`模型一样，并非在指令遵循上进行训练。你不能使用提示来要求它做特定的事情，比如 “转录这个音频文件并向一个 5 岁的孩子解释其内容”。你只能用它来为转录提供提示。

## 后处理转录

另一种提高转录准确性的方法是使用更优的补全模型对文本进行后处理。你可以使用像`GPT-3`或`4`这样的模型来纠正转录。

以下是使用`GPT-3`纠正转录的示例：

```bash
cat << EOF > src/post_process.py
# Authenticate
from api import client
import os

# Define the audio file path
audio_file_path = os.path.abspath(
    "src/whisper/audio/cypher.mp3"
)
# Define the model
model = "whisper-1"

# Open the audio file in binary mode
with open(audio_file_path, 'rb') as audio_file:
    # Transcribe the audio
    transcript = client.audio.transcriptions.create(
        model=model,
        file=audio_file
    )

# Post-process the text using GPT-3
system_prompt = """You are a movie specialist.
Your role is to correct the transcription of
the audio file. For example, the word "Cipher"
should be "Cypher"."""
# Define the model
model = "gpt-3.5-turbo"

# Post-process the text
response = client.chat.completions.create(
```

## 使用 OpenAI TTS 模型进行文本转语音

OpenAI 的文本转语音（TTS）模型，即`TTS-1`和`TTS-1-HD`，旨在将书面文本转换为听起来自然的语音音频。

`TTS-1`模型专门针对实时文本转语音应用进行了优化，在性能和速度之间取得了平衡。这使其成为需要即时语音反馈的交互式用例的理想选择。

另一方面，`TTS-1-HD`变体专注于提供更高质量的音频输出。它适用于清晰度、丰富度和整体音频保真度至关重要的用例。这种模型变体对于内容创作、有声读物以及任何语音合成质量显著影响用户体验的应用尤其有益。

这两个模型都利用了 OpenAI 先进的神经网络架构。它们在多样化的人类语音数据集上进行训练，从而能够生成听起来自然、与人类语音模式（细微差别、语调、情感等）高度相似的音频。

让我们首先创建一个文本文件，其中将写入我们想要转换为语音的文本。然后，我们将使用 OpenAI API 将文本转换为语音。

在`src/data/tts`目录中创建一个名为`speech.txt`的新文件，并写入以下文本：

```
# 创建目录
mkdir -p src/data/tts
# 创建文本文件
cat << EOF > src/data/tts/speech.txt
Hello, Neo - Welcome to the Matrix.
EOF
```

让我们看一个如何使用 OpenAI API 将文本转换为语音的示例。

```
cat << EOF > src/tts.py
# 认证
from api import client
import os

# 定义文本文件的路径
text_file_path = os.path.abspath(
    "src/data/tts/speech.txt"
)
# 定义音频文件的路径
audio_file_path = os.path.abspath(
    "src/data/tts/speech.mp3"
)

# 从文件中读取文本
with open(text_file_path, 'r') as file:
    text = file.read()

# 定义语音模型和角色
voice_model = "tts-1"
voice_character = "alloy"

# 将文本转换为语音
response = client.audio.speech.create(
    model=voice_model,
    voice=voice_character,
    input=text
)

# 将音频保存到文件
response.stream_to_file(audio_file_path)
print(f"音频已保存到 {audio_file_path}")
EOF
```

要测试另一个模型变体`TTS-1-HD`，您只需在上面的代码中将`voice_model`变量更改为`'TTS-1-HD'`即可。

TTS 模型还支持以下语音角色：`alloy`、`echo`、`fable`、`onyx`、`nova`和`shimmer`。

您也可以通过更改上面代码中的`voice_character`变量来聆听不同语音角色之间的差异。

```
cat << EOF > src/tts_all.py
# 认证
from api import client
import os

# 定义文本文件的路径
text_file_path = os.path.abspath(
    "src/data/tts/speech.txt"
)


# 从文件中读取文本
with open(text_file_path, 'r') as file:
    text = file.read()

# 定义语音模型和角色
voice_model = "tts-1"
voice_characters = [
    "alloy",
    "echo",
    "fable",
    "onyx",
    "nova",
    "shimmer"
]

for voice_character in voice_characters:
    # 定义音频文件的路径
    audio_file_path = os.path.abspath(
        "src/data/tts/speech_" + voice_character + ".mp3"
    )
    # 将文本转换为语音
    response = client.audio.speech.create(
        model=voice_model,
        voice=voice_character,
        input=text
    )

    # 将音频保存到文件
    response.stream_to_file(audio_file_path)
    print(f"音频已保存到 {audio_file_path}")
EOF
```

TTS 模型支持以下语言：南非荷兰语、阿拉伯语、亚美尼亚语、阿塞拜疆语、白俄罗斯语、波斯尼亚语、保加利亚语、加泰罗尼亚语、中文、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、加利西亚语、德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、日语、卡纳达语、哈萨克语、韩语、拉脱维亚语、立陶宛语、马其顿语、马来语、马拉地语、毛利语、尼泊尔语、挪威语、波斯语、波兰语、葡萄牙语、罗马尼亚语、俄语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、他加禄语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语、越南语和威尔士语。

根据 OpenAI 的规定，您拥有生成音频的版权，并可将其用于任何目的。但是，您必须告知最终用户该音频是由 AI 生成的，而非真人。

## 使用 OpenAI、Weaviate 和 AI 虚拟形象的自主 AI 对 AI 讨论

### 生成音频文件

本章是对前面章节的回顾，我们学习了以下主题：

- OpenAI 的 GPT 模型。

- OpenAI 的 TTS 模型。

- 使用 OpenAI API 将上下文和知识集成到向量数据库中。

这里的目标是使用 OpenAI 的模型和 Weaviate 构建一个自主的 AI 对 AI 讨论系统。我们在前面章节中使用的代码片段将保持不变，除了 API（Flask 的`app.py`文件）。

以下是项目的文件树结构：

```
.
├── app
│   ├── app.py
│   ├── Dockerfile.app
│   ├── .env
│   ├── requirements.txt
│   └── static
├── docker-compose.yaml
└── weaviate
    ├── Dockerfile.weaviate
    └── .env
```

Weaviate 的`.env`文件应启用`text2vec-openai`和`generative-openai`模块：

```
OPENAI_APIKEY=$OPENAI_APIKEY
QUERY_DEFAULTS_LIMIT=25
AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
PERSISTENCE_DATA_PATH=/var/lib/weaviate
DEFAULT_VECTORIZER_MODULE=text2vec-openai
ENABLE_MODULES=text2vec-openai,generative-openai
CLUSTER_HOSTNAME=node1
```

在`app.py`文件中，我们将首先定义一些变量来存储 API 密钥和其他配置：

```
import weaviate, os
from flask import Flask, session, request
from openai import OpenAI

app = Flask(__name__)
# 将密钥设置为一些随机字节。
# 请务必保密！
app.secret_key = 'CHANGE_THIS_SECRET_KEY'
# OpenAI API 密钥
openai_api_key = os.getenv("OPENAI_API_KEY")
# 用于嵌入的 OpenAI 模型
embedding_model = "text-embedding-3-small"
# Weaviate 中的类名
weaviate_class_name = "Chat"
# 用于跟踪对话长度的计数器
counter = 0
# 对话的长度
conversation_length = 3
# 定义对话的主要主题
topic = "Joe Biden"
# 用户对助手的初始消息
initial_prompt = f"让我们讨论一下这个主题 {topic}。"
# 用户和助手的 TTS 语音
user_voice = "alloy"
assistant_voice = "echo"

openai_client = OpenAI(
    api_key=openai_api_key
)

weaviate_client = weaviate.Client(
    url="http://weaviate:8080",
    auth_client_secret={
        "X-OpenAI-Api-Key": openai_api_key
    }
)
```

由于两个 OpenAI 模型实例之间的对话应由用户发起，我们将第一个提示（包括主要主题）定义为用户对助手的初始消息。`user_voice`和`assistant_voice`变量用于定义用户和助手的 TTS 语音。

对话应在一定轮次后结束。我们定义了`conversation_length`变量来控制对话的长度。`counter`变量用于跟踪对话的长度。

接下来，我们将定义 Weaviate 类的模式：

```
schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": "聊天消息",
            "vectorizer": "text2vec-openai",
            "moduleConfig": {
                # 匹配 OpenAI 为 `content` (`text`) 字段创建嵌入的方式
                "text2vec-openai": {
                    "model": embedding_model,
                    "type": "text",
                    "vectorizeClassName": False,
                    "VectorizePropertyName": False
                },
                "generative-openai": {
                    "model": "gpt-4",
                    "temperatureProperty": 1.2,
                    "maxTokensProperty": 100,
                    "frequencyPenaltyProperty": 2.0,
                    "presencePenaltyProperty": 2.0,
                }
            },
            "properties": [
                {
                    "name": "role",
                    "description": "角色",
```

## 代码示例

```python
{
    "dataType": ["string"],
    # Don't vectorize the role
    "moduleConfig": {
        "text2vec-openai": {
            "skip": True
        }
    }
},
{
    "name": "content",
    "description": "The content",
    "dataType": ["text"],
    "moduleConfig": {
        "text2vec-openai": {
            "skip": False,
        }
    },
},
{
    "name": "index",
    "dataType": ["int"],
    "description": "The index",
    "moduleConfig": {
        "text2vec-openai": {
            "skip": True
        }
    }
}
],
}
]
}
```

在上面的模式中，我们定义了`text2vec-openai`和`generative-openai`模块。`text2vec-openai`模块用于将`content`字段向量化，而`generative-openai`模块用于生成响应。我们将消息的角色（`user`或`assistant`）存储在`role`字段中，消息内容存储在`content`字段中，消息的索引（计数器）存储在`index`字段中。

OpenAI GPT 负责生成用户和助手的响应。

最终用户不会看到消息来自`user`或`assistant`，因为我们将定义两个与用户和助手完全不同的角色。我们还将为用户和助手定义两种不同的个性。所有内容都在提示中定义。

当助手响应初始提示时，我们将响应和上下文（由 Weaviate 生成）都包含在发送给用户的提示中。相同消息的音频文件保存在`static`目录中。消息也存储在 Weaviate 中。用户收到包含助手消息和来自 Weaviate 上下文的提示。然后用户用一条消息进行响应。此过程重复进行，直到对话结束。

以下是主路由的代码：
