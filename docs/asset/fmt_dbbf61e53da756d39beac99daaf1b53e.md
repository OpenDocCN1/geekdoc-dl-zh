
| medium | 769 M | medium.en | medium | ~5 GB | ~2x |

| large | 1550 M | N/A | large | ~10 GB | 1x |

Whisper 的性能因语言、模型大小、音频质量和模型版本的不同而有很大差异。

下图基于词错误率（WER）和字符错误率（CER，以斜体突出显示），对 `large-v3` 和 `large-v2` 模型在不同语言上的性能进行了比较分析。此评估使用 Common Voice 15<sup>76</sup> 和 Fleurs<sup>77</sup> 数据集的数据进行。

<sup>76</sup>https://commonvoice.mozilla.org/en/datasets

<sup>77</sup>https://huggingface.co/datasets/google/fleurs

![](img/61c34b937f082147447e76b0105de253_279_0.png)

![](img/61c34b937f082147447e76b0105de253_279_1.png)

`large-v3` 和 `large-v2` 模型在不同语言上的性能比较分析

### 如何开始？

你需要安装 Python ≥ 3.8。激活你的开发环境：

```
mkvirtualenv -p python3.9 whisper-learning
```

然后，使用以下命令安装 Whisper：

```
pip install -U openai-whisper==20231117
```

你还需要在系统上安装 `ffmpeg`：

在 Ubuntu 或 Debian 上：

```
apt update
apt install ffmpeg
```

在 Arch Linux 上：

```
pacman -S ffmpeg
```

在 MacOS 上使用 Homebrew：

```
brew install ffmpeg
```

在 Windows 上使用 Chocolatey：

```
choco install ffmpeg
```

在 Windows 上使用 Scoop：

```
scoop install ffmpeg
```

安装 `setuptools-rust`：

```
pip install setuptools-rust==1.8.1
```

让我们下载一个包含演讲的音频文件进行测试。你可以在 [Wikipedia](https://commons.wikimedia.org/wiki/Category:Audio_files_of_speeches) 上找到许多文件。

```
# 创建一个文件夹
mkdir -p src/whisper/audio
# 下载音频文件
wget https://upload.wikimedia.org/wikipedia/commons/7/75/Winston_Churchill_-_Be_Ye_Men_of_Valour.ogg -O src/whisper/audio/Winston_Church.ogg
```

然后使用 `base` 模型执行 Whisper 命令。该模型会将演讲转录为文本。

```
whisper src/whisper/audio/Winston_Church.ogg --model base
```

你可以选择另一个模型。模型越好，所需的 CPU 和磁盘空间就越多。

例如：

```
# 使用 medium 模型
whisper src/whisper/audio/Winston_Church.ogg --model medium

# 使用 large 模型
whisper src/whisper/audio/Winston_Church.ogg --model large
```

在所有情况下，你都应该能看到演讲的文本：

```
[00:00.000 --> 00:07.680]  I speak to you for the first time as Prime Minister [..]
[00:08.320 --> 00:14.880]  of our empire, of our allies, and above all of the [..]
[00:16.640 --> 00:20.240]  A tremendous battle is raging in France and flanders [..]
[00:21.920 --> 00:27.920]  The Germans by a remarkable combination of air bombing [...]
[.....]
[.....]
[.....]
[03:16.400 --> 03:22.000]  of the specialized and mechanized forces of the enemy [..]
[03:22.640 --> 03:26.560]  and we know that very heavy losses have been inflicted [...]
[.....]
[.....]
```

### 转录与翻译

该模型还可以翻译语音。音频被转录为文本，然后翻译成英语。

例如，让我们考虑这段俄语演讲：

```
wget https://upload.wikimedia.org/wikipedia/commons/1/1a/Lenin_-_What_Is_Soviet_Power.ogg -O src/whisper/audio/Lenin.ogg
```

然后执行：

```
whisper src/whisper/audio/Lenin.ogg --language Russian --task translate
```

你应该能够逐行查看翻译。

```
[00:00.000 --> 00:02.000]  What is Soviet power?
[00:02.000 --> 00:06.000]  What is the essence of this new power,
[00:06.000 --> 00:11.000]  which cannot be understood in most countries?
[00:11.000 --> 00:15.000]  The essence of it is attracting workers.
[00:15.000 --> 00:19.000]  In each country, more and more people stand up
[00:19.000 --> 00:22.000]  to the Prime Minister of the State,
[00:22.000 --> 00:25.000]  such as other rich or capitalists,
[00:25.000 --> 00:29.000]  and now for the first time control the state.
```

你可以调整一些参数来增强转录和翻译效果。例如，我们可以增加温度和采样时的候选数量以获得不同的结果。

这是一个例子：

```
whisper src/whisper/audio/Lenin.ogg --language Russian --task translate --best_of 20
```

让我们检查一下输出。注意这次翻译与第一次翻译之间的差异。

```
[00:00.000 --> 00:06.200]  what Soviet power is, what is the integrity of these new authorities,
[00:06.280 --> 00:11.140]  which cannot, or do not, successfully resolve in a government?
[00:11.540 --> 00:15.540]  The integrity of it attracts its workers,
[00:15.660 --> 00:19.260]  the Garze country is getting more and more,
[00:19.320 --> 00:25.580]  with the greater state control than other rich or capitalists.
[00:25.680 --> 00:29.020]  This is the first time the ..
```

默认情况下，温度设置为 0。候选数量仅在温度不为 0 时起作用，默认值为 5。

使用以下命令查看 CLI 的其他选项：

```
whisper -h
```

请注意，可以使用命令行界面（CLI）（如我们之前所做的）、Python SDK 或 REST API 来使用 Whisper。

### 在 Python 中使用 Whisper SDK

让我们在 Python 脚本中使用 Whisper。

```
cat << EOF > src/whisper/whisper_test.py
import whisper

# 根据需要调整模型大小
# （例如 "tiny"、"small"、"medium"、"large"）
model_name = "base"

try:
    # 加载模型
    model = whisper.load_model(model_name)
```

## 使用 OpenAI 语音转文本 API

OpenAI 还为 Whisper 提供了 REST API。你可以使用两个端点：

-   一个用于转录：你可以用它将音频文件转录成多种语言的文本。

-   一个用于翻译：你可以用它将音频文件翻译并转录成英语。

OpenAI 将上传大小限制为 25MB，但未来可能会改变。你的音频文件应为以下格式之一：`mp3`、`mp4`、`mpeg`、`mpga`、`m4a`、`wav` 或 `webm`。

## 转录 API

首先，激活你安装了 `openai` SDK 的虚拟环境：

```bash
workon openaigptforpythondevelopers
```

我们在前面的章节中已经创建了 `src/api.py` 文件。我们将用它来向 API 进行身份验证。以下是文件内容：

```python
import os
from openai import OpenAI

with open("src/.env") as env:
    for line in env:
        key, value = line.strip().split("=")
        os.environ[key] = value

client = OpenAI(
    api_key=os.environ['API_KEY'],
    organization=os.environ['ORG_ID']
)
```

`.env` 文件应包含以下内容：

```
API_KEY=sk-...
ORG_ID=org-...
```

以下是使用转录 API 的示例：

```bash
cat << EOF > src/transcribe.py
# Authenticate
from api import client
import os

# Define the audio file path
audio_file_path = os.path.abspath(
    "src/whisper/audio/Lenin.ogg"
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

print(transcript.text)
EOF
```

然后执行脚本：

```bash
python src/transcribe.py
```

你应该能够查看到语音的文本。

由于文件大小限制为 25MB，你可能需要将音频文件分成更小的部分并分别转录。建议不要在句子中间切割音频文件，因为这可能会影响转录质量。

## 翻译 API

翻译 API 的使用方式与转录 API 类似。以下是使用示例：

```bash
cat << EOF > src/translate.py
# Authenticate
from api import client
import os

# Define the audio file path
audio_file_path = os.path.abspath(
    "src/whisper/audio/Lenin.ogg"
)
# Define the model
model = "whisper-1"

# Open the audio file in binary mode
with open(audio_file_path, 'rb') as audio_file:
    # Transcribe the audio
    transcript = client.audio.translations.create(
        model=model,
        file=audio_file
    )

print(transcript.text)
EOF
```

然后执行脚本：

```bash
python src/translate.py
```

你应该会看到从俄语翻译成英语的语音文本。

## 改进 Whisper 转录

使用 Whisper 的挑战之一是它可能并不总是能准确转录音频。当音频质量较差时尤其如此。它也可能难以处理不常见的单词、技术术语和专业词汇。

接下来，我们将探讨一些提高转录准确性的技术。

## 清理音频

提高转录准确性你可以做的第一件事是清理音频。这包括去除任何可能干扰语音的背景噪音、回声和其他声音。

你可以使用像 Audacity 这样的工具来清理音频。Audacity 是一款免费、开源、跨平台的音频软件，允许你录制和编辑音频文件。其他选择包括 `noisereduce`<sup>79</sup>、`librosa`<sup>80</sup>、`PyDub`<sup>81</sup>、`audiomentations`<sup>82</sup> 等等。

## 使用提示参数

一个可以提高转录准确性的有用功能是提供提示的能力。为了提高使用 Whisper 转录不常见单词或首字母缩略词的准确性，你可以使用 `prompt` 参数传递一个包含专业术语正确拼写的字典。这种方法通过提供上下文或提示，帮助 Whisper 识别并准确转录困难或不寻常的单词。

Whisper 只会处理提示的前 244 个令牌。特定术语或首字母缩略词（例如，产品 SKU、技术术语）的列表必须相对较短，以适应此限制。

让我们看看如何使用 `prompt` 参数的示例。下载这段来自《黑客帝国》电影的音频引语：

```bash
# Create a folder
mkdir -p src/whisper/audio

# Download the audio file
wget \
https://github.com/neon01/Openai_GPT_for_Python_Developers_Files/raw/main/audio/cypher.mp3 \
-O src/whisper/audio/cypher.mp3
```

音频文件的内容是：

<sup>79</sup>https://github.com/timsainb/noisereduce

<sup>80</sup>https://github.com/librosa/librosa

<sup>81</sup>https://github.com/jiaaro/pydub

<sup>82</sup>https://github.com/iver56/audiomentations

我们需要一个出口。你离 Cypher 不远了。Cypher？

虽然正确的转录应该是 `Cypher`，但 Whisper 可能会将其转录为 `Cipher`。

我们需要一个出口。你离 Cipher 不远了。Cipher？

要解决这个问题，你可以使用 `prompt` 参数提供正确拼写的提示。

然后，执行以下脚本：

```bash
cat << EOF > src/transcribe_with_prompt.py
# Authenticate
from api import client
import os

# Define the audio file path
audio_file_path = os.path.abspath(
    "src/whisper/audio/cypher.mp3"
)
# Define the model
model = "whisper-1"

# Define the prompt
prompt = "Cypher"
# Open the audio file in binary mode
with open(audio_file_path, 'rb') as audio_file:
    # Transcribe the audio
    transcript = client.audio.transcriptions.create(
        model=model,
        file=audio_file,
        prompt=prompt
    )

print(transcript.text)
EOF
```

这应该会返回正确的转录：

我们需要一个出口。你离 Cypher 不远了。Cypher？

当移除提示时，转录将是：

我们需要一个出口。你离 Cipher 不远了。Cipher？
