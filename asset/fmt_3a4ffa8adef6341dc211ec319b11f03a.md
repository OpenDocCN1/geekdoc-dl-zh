
# 布鲁斯·霍普金斯^(1)(1)美国俄勒冈州比佛顿

现在让我们介绍一个新术语：**多模态 AI**。简单来说，生成式 AI 模型可以创建以下 4 种格式之一的内容：

+ 文本
+ 音频
+ 图片
+ 视频

这些格式中的每一个都是一个**模式**。多模态 AI 是使用多个 AI 模型一起生成（或理解）内容的过程，其中输入是一种模式，输出是另一种模式。

以 OpenAI 的 Whisper 模型为例。如果你提供音频，它能够将所说的所有内容转录成文本。同样，这也适用于 DALL⋅E。如果你提供文本提示，它就能够生成你所描述的图像。

在本章中，我们将把多模态人工智能提升到新的水平！作为一名热衷的播客听众，我常常想知道在收听音频格式的非常沉浸式故事时，场景、意象、人物、主题或背景看起来是什么样子。

因此，我们将使用 OpenAI 的多个模型创建一个播客可视化器。涉及几个步骤，但最终结果令人惊叹。在收听关于一个用豆腐烹饪一些令人惊叹的事情的播客（不要尝试之前就贬低它）时，播客可视化器产生了图 4-1 中的图像。

![图 4-1](img/chatgpt-for-java-607613_1_En_4_Fig1_HTML.png)

一张戴着眼镜、手持一碗豆腐的男人的特写照片。

**图 4-1** 使用 GPT-4、Whisper 和 DALL⋅E 模型可视化关于豆腐的播客的 AI 生成结果

为了使播客可视化器的代码易于理解，我们将在以下三个步骤中分别进行操作：

+ Step-1: 选择一个播客节目并使用 Whisper 模型获取转录本。
+ Step-2: 将生成的转录本用于 GTP-4 模型以描述播客节目中讨论内容的视觉方面。
+ Step-3: 将生成的描述用于 DALL⋅E 模型以生成图像。

本章中展示的代码具有许多实际用途，例如：

+ 如果您只是对播客节目中事物可能看起来什么样感到好奇（对我来说总是这样），您可以得到一个简单的代表性视觉图像来关联您正在收听的内容。
+ 对于听力受损的人，您可以轻松地将播客或广播节目转换成图像幻灯片。这大大提高了内容的可访问性。
+ 对于播客制作者来说，现在您可以简单地将视觉/英雄图像添加到每个播客节目中。这很有用，因为播客播放器，如 Apple Podcasts 和 Spotify，允许播客制作者显示单个图像以关联到单个节目。这有助于提高听众的参与度。

## 介绍 OpenAI 的 Whisper 模型

现在让我们介绍另一个新术语：**自动语音识别** (ASR)。由于该技术集成到移动电话（例如，iPhone 的 Siri）和智能扬声器（例如，任何 Alexa 设备）中，普通消费者对此技术非常熟悉。在其核心，ASR 技术将语音转换为文本。

Whisper 是 OpenAI 的语音识别模型，其准确率令人惊讶。列表 4-1 是 DuoLingo 西班牙语播客一集的转录，该播客通过将英语和西班牙语结合在一个编织的故事中，使西班牙语对英语听众来说更容易理解。转录是使用 Whisper 模型生成的。

> ……我是 Martina Castro。每一集我们都会带来引人入胜的真实故事，帮助你提高西班牙语听力并从世界中获得新的视角。讲述者将使用中级西班牙语，而我将用英语提供背景信息。如果你错过了什么，你可以随时回放并再次收听。我们还在 podcast.duolingo.com 提供完整的转录。Linda 在成长过程中对她的祖母 Erlinda 非常着迷。Erlinda 是一位治疗师或 curandera，她为精神、情感、身体或精神疾病提供治疗方法。在危地马拉，这种做法是通过家族内部代代相传的口头传统。许多危地马拉人认为，人类有能力将负面能量传递给他人，因此他们把婴儿带到 Linda 的祖母那里，当他们怀疑有能量失衡时。她的母亲会带他去我们家治疗……

**列表 4-1** Whisper 模型执行语音识别，将音频转换为文本

如果你之前曾经使用过语音识别系统（即使是像 Siri 和 Alexa 这样的复杂技术），你就会知道它存在问题，例如：

+ **语音识别在处理标点符号时存在问题**
  + 你有没有注意到没有人说话时使用标点符号？对于英语来说，我们使用音调或音量的变化来提问或感叹。我们还会使用短停顿和长停顿来表示逗号和句号。
+ **语音识别在处理外来词和口音时存在问题**
  + 根据你问的人，英语中至少有 170k 个单词。然而，在英语口语中，我们总是使用外语，例如：
    + 海啸（日语起源）：由地震引起的大海浪
    + Hors d'oeuvre（法语起源）：开胃菜
    + Lingerie（法语起源）：女性的内衣或睡衣
    + Aficionado（西班牙语起源）：对某个特定活动或主题非常热情的人
    + Piñata（西班牙语起源）：一个色彩鲜艳的糖果盒，孩子们可以不停地敲打
+ **语音识别在处理人名时存在问题**
  + 有些人名、公司名和网站名往往拼写困难，难以理解
+ **语音识别在处理同音异义词时存在问题**
  + 你还记得那些发音相同但拼写和意义不同的单词吗？这本书的神奇编辑者知道所有这些！
    + Would / Wood
    + Flour / Flower
    + Two / Too / To
    + They're / There / Their
    + Pair / Pare / Pear
    + Break / Brake
    + Allowed / Aloud

如你所见，从列表 4-1 中可以看出，Whisper 能够理解音频中的所有标点符号，识别所有外语（其中有很多），并且理解 URL 中的名字以及公司名称（"duolingo"）！当然，如果你注意到了，它也能理解"wood"和"would"之间的区别。

## Whisper 模型的功能和限制

Whisper 模型能够将以下语言的口语音频转换为文本：

+ 阿非利堪斯语
+ 阿拉伯语
+ 亚美尼亚语
+ 阿塞拜疆语
+ 白俄罗斯语
+ 波斯尼亚语
+ 保加利亚语
+ 加泰罗尼亚语
+ 中文
+ 克罗地亚语
+ 捷克语
+ 丹麦语
+ 荷兰语
+ **英语**（当然！）
+ 爱沙尼亚语
+ 芬兰语
+ 法语
+ 加利西亚语
+ 德语
+ 希腊语
+ 希伯来语
+ 印地语
+ 匈牙利语
+ 冰岛语
+ 印度尼西亚语
+ 意大利语
+ 日语
+ 卡纳达语
+ 哈萨克语
+ 韩语
+ 拉脱维亚语
+ 立陶宛语
+ 马其顿语
+ 马来语
+ 马拉地语
+ 毛利语
+ 尼泊尔语
+ 挪威语
+ 波斯语
+ 波兰语
+ 葡萄牙语
+ 罗马尼亚语
+ 俄语
+ 塞尔维亚语
+ 斯洛伐克语
+ 斯洛文尼亚语
+ 西班牙语
+ 斯瓦希里语
+ 瑞典语
+ 菲律宾语
+ 泰米尔语
+ 泰语
+ 土耳其语
+ 乌克兰语
+ 乌尔都语
+ 越南语
+ 威尔士语

所以，最终，它将能够理解你自己说的音频，以及可能你朋友和同事说的任何语言。

开发者被限制每分钟向端点发送不超过 50 个请求，因此如果你想要转录大量音频，需要考虑这个限制。

Whisper 支持以下格式的音频：`flac`、`mp3`、`mp4`、`mpeg`、`mpga`、`m4a`、`ogg`、`wav` 或 `webm`。无论你使用哪种格式，发送到端点的最大文件大小为 25MB。

现在，如果你没有大量处理音频文件，请注意，某些格式会创建非常大的文件（例如，`wav` 格式），而其他格式会创建非常小的文件（例如，`m4a` 格式）。因此，将你的文件转换为不同的格式可以帮助你克服 25MB 的限制。然而，在本章的后面，我们将看到如何使用一个工具将单个大音频文件分割成多个较小的文件。

## 转写端点

转写端点是一个 REST 服务，它将音频转换为文本，并且仅与 Whisper 模型兼容。

### 创建请求

表 4-1 列出了调用转写端点所需的全部 HTTP 参数。

**表 4-1** 转写端点的 HTTP 参数

| HTTP 参数 | 描述 |
| --- | --- |
| 端点 URL | [`api.openai.com/v1/audio/transcriptions`](https://api.openai.com/v1/audio/transcriptions) |
| 方法 | POST |
| 头部 | 授权：Bearer **$OPENAI_API_KEY** |
| 内容类型 | multipart/form-data |

> **备注**
>
> 请密切注意前面表格中的内容类型！与发送所有 HTTP 请求参数作为 JSON 对象的 Chat 端点不同，转写端点仅接受作为**表单数据元素**的参数。如果你尝试发送格式良好的（甚至格式糟糕的）JSON 对象，转写端点将返回一个非常模糊的错误。

### 请求体（多部分表单数据）

**表 4-2** Whisper 请求体

| 字段 | 类型 | 是否必需 | 描述 |
| --- | --- | --- | --- |
| 文件 | 文件 | 必需 | 您想要转录的整个音频文件。接受的格式是 flac、mp3、mp4、mpeg、mpga、m4a、ogg、wav、webm |
| 模型 | 字符串 | 必需 | 您想要用于转录的模型的 ID。兼容的模型包括 whisper-1 |
| 提示 | 字符串 | 可选 | 这可以是提供给模型以改变转录风格或从之前的音频片段提供更多上下文的任何文本。请确保提示与音频语言相同，以获得最佳结果。此外，此字段可用于更改 Whisper 不熟悉的任何单词的拼写或大小写。 |
| 响应格式 | 字符串 默认值：json | 可选 | 这是转录输出的格式。接受的格式是 json、text、srt、verbose_json、vtt |
| 温度 | 数字 默认值：0 | 可选 | 这是采样温度，范围从 0 到 1。更高的值会增加输出的随机性，而较低的值确保输出更加确定。 |
| 语言 | 字符串 | 可选 | 这是输入音频的语言。这是可选的，但提供此值可以提高转录的准确性和延迟。 |

## 创建分割音频文件的实用应用程序：AudioSplitter.java

因此，我们几乎到了能够使用转录端点程序调用 Whisper 模型的地步。然而，Whisper 模型对每个文件的限制是 25MB。

现在，如果您正在收听，例如，德克萨斯大学奥斯汀分校的 StarDate 播客，这不会成为问题。这个播客在约 2 分钟的音频中为您提供了关于夜空中要寻找什么的绝佳视角。然而，对于其他音频节目，它们通常持续长达一小时（甚至更长）。在这种情况下，您肯定会超过 25MB 的文件限制。

因此，让我们与 ChatGPT 进行配对编程，并利用我们的人类智慧来创建我们自己的实用程序，该实用程序将单个音频文件分割成多个更小的文件。

> **注意**
>
> 在本节中，我将展示如何将大型音频文件分割成更小片段的多种可能性之一。例如，您可以使用流行的音频编辑应用程序（如开源工具 Audacity 或授权工具 Adobe Audition）手动将大文件切割成更小的文件。

列表 4-2 是我发送给 ChatGPT 以获取分割音频文件的基本应用程序的提示。

**系统**：您是一位 Java 开发者

**用户**：编写一个应用程序，它接受单个 MP3 文件作为输入，并将文件分割成不超过 10 分钟的连续片段。文件名为"AudioSplitter.java"

**列表 4-2** PROMPT. 使用 ChatGPT 创建 AudioSplitter.java 应用程序

经过一番尝试，我能够创建（如列表 4-3 所示）包含我对 ChatGPT 生成的代码编辑的 AudioSplitter.Java 应用程序！

![开放 AI 的标志](img/chatgpt-for-java-607613_1_En_4_Figa_HTML.gif)

```
import org.bytedeco.javacv.FFmpegFrameGrabber;
import org.bytedeco.javacv.FFmpegFrameRecorder;
import java.io.IOException;

public class AudioSplitter {
    public static void main(String[] args) {
        String inputFilePath = "path/to/file/sample.mp3";
        String outputDirectory = "path/to/folder/";
        int segmentDurationInSeconds = 600; // 10 minutes in seconds

        try (FFmpegFrameGrabber grabber = new FFmpegFrameGrabber(inputFilePath)) {
            grabber.start();
            long totalDurationInSeconds = (long) grabber.getLengthInTime() / 1000000; // Convert microseconds to seconds
            double frameRate = grabber.getFrameRate();
            long segmentStartTime = 0;
            long segmentEndTime;
            int segmentNumber = 1;

            while (segmentStartTime < totalDurationInSeconds) {
                String outputFilePath = outputDirectory + "segment_" + segmentNumber + ".mp3";
                try (FFmpegFrameRecorder recorder = new FFmpegFrameRecorder(outputFilePath, 0)) {
                    recorder.setAudioChannels(2);
                    recorder.setAudioCodecName("libmp3lame"); // Set the audio codec to MP3
                    recorder.setAudioBitrate(192000); // Adjust bitrate as needed
                    recorder.setSampleRate(44100); // Adjust sample rate as needed
                    recorder.setFrameRate(frameRate);
                    recorder.setFormat("mp3"); // Set the output format to MP3
                    recorder.start();

                    segmentEndTime = Math.min(segmentStartTime + segmentDurationInSeconds, totalDurationInSeconds);
                    grabber.setTimestamp(segmentStartTime * 1000000); // Set the grabber's timestamp to the start time in microseconds

                    while (grabber.getTimestamp() / 1000000 < segmentEndTime) {
                        recorder.record(grabber.grabSamples());
                    }
                }
                segmentStartTime = segmentEndTime;
                segmentNumber++;
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

**列表 4-3** RESPONSE. AudioSplitter.java

由于标准的 Java 库对各种媒体格式的支持不够广泛，我们正在使用 FFmpeg 库和 JavaCV（两者都是免费和开源的）的组合。

目标很简单：使用 Java 语言将 MP3 文件分割成连续的段，每段不超过 10 分钟。在这个简单的应用程序中，我们执行以下步骤：

+ 首先，我们指定输入文件路径、输出目录和所需的段持续时间（以秒为单位，10 分钟）。
+ 接下来，我们使用 `FFmpegFrameGrabber` 打开输入 MP3 文件，并收集有关它的信息，例如帧率、音频编解码器、采样率等。
+ 之后，我们遍历输入 MP3 文件，将其分割成指定持续时间（10 分钟或更短）的小部分。对于每个部分，我们创建一个新的 `FFmpegFrameRecorder`，设置其参数，并在段持续时间内记录帧。
+ 最后，我们增加每个段的起始时间和段号，直到我们处理完整个输入 MP3 文件。

为了使这可行，你需要正确安装和配置 JavaCV 和 FFmpeg 库在你的项目中。

> **注意**
