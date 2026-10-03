
# 认证

```python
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
```

TTS 模型支持以下语言：南非荷兰语、阿拉伯语、亚美尼亚语、阿塞拜疆语、白俄罗斯语、波斯尼亚语、保加利亚语、加泰罗尼亚语、中文、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、加利西亚语、德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、日语、卡纳达语、哈萨克语、韩语、拉脱维亚语、立陶宛语、马其顿语、马来语、马拉地语、毛利语、尼泊尔语、挪威语、波斯语、波兰语、葡萄牙语、罗马尼亚语、俄罗斯语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、他加禄语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语、越南语和威尔士语。

根据 OpenAI 的规定，您拥有生成音频的版权，并可将其用于任何目的。但是，您必须告知最终用户该音频是由 AI 生成的，而非真人。

# 使用 OpenAI、Weaviate 和 AI 化身的自主 AI 对 AI 讨论

## 生成音频文件

本章是对前面章节的回顾，我们学习了以下主题：

*   OpenAI 的 GPT 模型。
*   OpenAI 的 TTS 模型。
*   使用 OpenAI API 将上下文和知识集成到向量数据库中。

这里的目标是使用 OpenAI 的模型和 Weaviate 构建一个自主的 AI 对 AI 讨论系统。我们在前面章节中使用的代码片段将保持不变，除了 API（Flask `app.py`文件）。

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

```python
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
# 对话长度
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

```python
schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": "聊天消息",
            "vectorizer": "text2vec-openai",
            "moduleConfig": {
                # 匹配 OpenAI 为 `content` (`text`) 字段创建嵌入向量的方式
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
                    "dataType": ["string"],
                    # 不对角色进行向量化
                    "moduleConfig": {
                        "text2vec-openai": {
                            "skip": True
                        }
                    }
                },                
                {
                    "name": "content",
                    "description": "内容",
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
                    "description": "索引",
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

在上面的模式中，我们定义了`text2vec-openai`和`generative-openai`模块。`text2vec-openai`模块用于向量化`content`字段，而`generative-openai`模块用于生成响应。我们将消息的角色（“user”或“assistant”）存储在`role`字段中，消息的内容存储在`content`字段中，消息的索引（计数器）存储在`index`字段中。

OpenAI GPT 负责生成用户和助手的响应。

最终用户不会看到消息来自“user”或“assistant”，因为我们将定义两个与用户和助手完全不同的角色。我们还将为用户和助手定义两种不同的个性。所有内容都在提示中定义。

当助手响应初始提示时，我们将响应和上下文（由 Weaviate 生成）都包含在发送给用户的提示中。同一消息的音频文件保存在“static”目录中。消息也存储在 Weaviate 中。用户收到包含助手消息和 Weaviate 上下文的提示。然后用户用消息响应。此过程重复进行，直到对话结束。

以下是主路由的代码：

## 路由与核心逻辑
