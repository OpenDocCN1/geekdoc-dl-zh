
### 要求一份抄本

`request_transcript()`函数将一个音频文件提交给 AssemblyAI 进行转录。该函数简单地执行一个 POST 请求，将音频上传 URL 发送到我们在文件开头指定的`transcript_endpoint`，然后返回响应。

```py
def request_transcript(upload_url, header):
    transcript_request = {
        'audio_url': upload_url['upload_url']
    }
    transcript_response = requests.post(
        transcript_endpoint,
        json=transcript_request,
        headers=header
    )
    return transcript_response.json()
```

### 等待转录完成

既然音频文件已经提交用于转录，我们需要一种方法来定期检查它以查看它是否完整。为了执行这个检查，我们需要利用轮询端点来完成这个特定的转录。轮询端点为我们提供每个 [GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/GET) 请求的当前转录状态，返回`queued`、`processing`、`completed`或`error`。我们用`make_polling_endpoint()`来定义这个端点。

```py
def make_polling_endpoint(transcript_response):
    polling_endpoint = "https://api.assemblyai.com/v2/transcript/"
    polling_endpoint += transcript_response['id']
    return polling_endpoint
```

在我们创建轮询端点之后，我们需要使用它来定期检查转录是否已经完成。为此，我们使用了`wait_for_completion()`函数，它每隔 5 秒用一个 GET 请求检查一次转录的状态，直到它是`completed`。

```py
def wait_for_completion(polling_endpoint, header):
    while True:
        polling_response = requests.get(polling_endpoint, headers=header)
        polling_response = polling_response.json()

        if polling_response['status'] == 'completed':
            break

        time.sleep(5)
```

### 归还抄本段落

AssemblyAI API 可以返回许多信息，包括[音频智能](https://docs.assemblyai.com/audio-intelligence)洞察您的音频，如[情感分析](https://www.assemblyai.com/blog/best-apis-for-sentiment-analysis/)和[扬声器二进制化](https://www.assemblyai.com/blog/top-speaker-diarization-libraries-and-apis-in-2022/)。即使只是简单的转录，API 仍然返回许多有用的额外信息，比如每段的开始和结束时间，以及转录的置信度。

我们使用`get_paragraphs()`函数来隔离*和*转录的段落，并将它们存储在一个列表中。该函数执行一个 GET 请求，然后只隔离响应中的段落文本。

```py
def get_paragraphs(polling_endpoint, header):
    paragraphs_response = requests.get(polling_endpoint + "/paragraphs", headers=header)
    paragraphs_response = paragraphs_response.json()

    paragraphs = []
    for para in paragraphs_response['paragraphs']:
        paragraphs.append(para)

    return paragraphs
```

在返回段落之后，我们可以打印它们，在它们之间插入空行，以实现音频文件的高可读性转录。

![](img/561b85e609588cddc64bafa8ae125e03.png)

## 最后的话

用 AssemblyAI 转录一个音频文件就这么简单！要了解如何使用 AssemblyAI API 的更多高级特性，请查看[文档](https://docs.assemblyai.com/)。如果你对更多的机器学习内容感兴趣，可以考虑看看我们的[博客](https://www.assemblyai.com/blog/)的其余部分，并关注我们的时事通讯。如果你喜欢视觉内容，看看我们的 [YouTube](https://www.youtube.com/c/AssemblyAI) 频道。

[Follow the AssemblyAI Newsletter](https://assemblyai.us17.list-manage.com/subscribe?u=cb9db7b18b274c2d402a56c5f&id=2116bf7c68)
