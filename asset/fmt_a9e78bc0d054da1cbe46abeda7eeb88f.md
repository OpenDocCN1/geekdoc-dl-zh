
```py
{
   "acoustic_model": "assemblyai_default",
   "audio_duration": 150.766167800454,
   "audio_url": "https://app.assemblyai.com/static/media/phone_demo_clip_1.wav",
   "confidence": 0.922175805047867,
   "dual_channel": true,
   "format_text": true,
   "id": "5552830-d8b1-4e60-a2b4-bdfefb3130b3",
   "language_model": "assemblyai_default",
   "punctuate": true,
   "status": "completed",
   "text": "Hi, I'm joy. Hi, I'm sharon. Do you have kids in school. ...",
   # the "utterances" key below is a list of the turn-by-turn utterances found in the audio
   "utterances": [
       {
           # speakers will be marked as "A" through "Z"
           "speaker": "A",
           "confidence": 0.97,
           "end": 1380,
           "start": 0,
           # the text for the entire speaker "turn"
           "text": "Hi, I'm joy.",
           # the individual words from the speaker "turn"
           "words": [
               {
                   "speaker": "A",
                   "confidence": 1.0,
                   "end": 320,
                   "start": 0,
                   "text": "Hi,"
               },
               ...
           ]
       },
       # the next "turn" by speaker "B" - for example
       {
           "speaker": "B",
           "confidence": 0.94,
           "end": 3260,
           "start": 0,
           "text": "Hi, I'm sharon.",
           "words": [
               {
                   "speaker": "B",
                   "confidence": 1.0,
                   "end": 480,
                   "start": 0,
                   "text": "Hi,"
               },
               ...
           ]
       },
       {
           "speaker": "A",
           "confidence": 0.94,
           "end": 5420,
           "start": 2820,
           "text": "Do you have kids in school.",
           "words": [
               {
                   "speaker": "A",
                   "confidence": 1.0,
                   "end": 4300,
                   "start": 2820,
                   "text": "Do"
               },
               ...
           ]
       },
   ],
   # all of the words found in the audio across all speakers
   "words": [
       {
           "speaker": "A",
           "confidence": 1.0,
           "end": 320,
           "start": 0,
           "text": "Hi,"
       },
       {
           "speaker": "A",
           "confidence": 1.0,
           "end": 720,
           "start": 320,
           "text": "do"
       },
       ...
   ]
}
```

## 从 AssemblyAI 的语音识别 API 获取段落

在您完成转录并传入您需要的任何参数（如自定义词汇或说话者分音）后，如果您还想在几乎没有额外工作的情况下将转录本进一步处理成段落，那么还有一个额外的端点可以使用。你所要做的就是向你的成绩单 `id` + `/paragraphs` 的成绩单端点发送一个 `GET` 请求，如下所示。

```py
paragraphs_endpoint = "https://api.assemblyai.com/v2/transcript/" + _id + "/paragraphs"
paragraphs_response = requests.get(paragraphs_endpoint, headers=headers)
pprint.pprint(paragraphs_response.json())
```

您从段落端点得到的响应应该类似于下面的 JSON。

```py
{
   "paragraphs":[
       {
           "text":"Hello. I'm Sunny Williams. I'm up here on the International Space Station. So this is No two. This is a really cool module.",
           "start":770,
           "end":10710,
           "confidence":0.97,
           "words":[
           {"text": "Hello.", "start": 100, "end": 1000, "confidence": 0.99},
           "..."
           ]
       },
       ...
       ],
   "id": "3otc28umy-25ae-4446-b133-70e244be5208",
   "confidence": 0.951530612244907,
   "audio_duration": 521.352
}
```

## Python 中的实时语音识别

最后，我还会提到一件事，AssemblyAI 的语音转文本 API 能够进行[实时流语音识别](https://www.assemblyai.com/blog/real-time-speech-recognition-with-python/)。实时语音识别需要升级您的帐户，因此它不是免费语音转文本 API 的一部分。

## 2021 年 Python 语音识别现状综述

在这篇文章中，我回顾了 Python 用户语音识别技术的现状，从三个流行的开源库 `wav2letter`、`speech recognition` 和 `DeepSpeech`，到像 AssemblyAI 的语音识别 API 这样的云解决方案。`Wav2letter` 是一个开源库，在其模型中使用纯 CNN 架构，最初由脸书创建。`SpeechRecognition` 主要是围绕一些云 API 的包装库和一个基于 CMUSphinx 的模型，CMUSphinx 是卡内基梅隆大学完成的研究。`DeepSpeech` 最初是由百度的科学家概念化的，他们发表了一篇关于它的论文；开源库由 Mozilla 维护，它是我提到的唯一一个在设备上运行的库。

我在这里介绍的唯一云提供商是 AssemblyAI 的自动语音识别 API。AssemblyAI 的语音转文本 API 使用起来快速、准确、简单。还提供了大量的功能，如说话者二进制化、自定义词汇和段落提取，实现起来就像发送 HTTP 请求一样简单。想了解更多关于 AssemblyAI 的信息，请在 Twitter 上关注我们 [@assemblyai](http://twitter.com/assemblyai?undefined) ，想了解更多 Python 信息或编程迷因，请关注作者[@于坚 _ 唐](http://twitter.com/yujian_tang?undefined)。
