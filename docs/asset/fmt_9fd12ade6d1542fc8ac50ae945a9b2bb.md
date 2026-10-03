
以下是该函数功能的总结：

1. 该函数持续循环，等待从作为参数传递的`result_queue`中获取结果。
2. 当收到结果时，它被用作语言模型（Davinci）的输入以生成响应。你可以自由使用任何其他可用的模型。调用`openai.Completion.create()`方法时使用以下参数：
   - `model`：要使用的语言模型的 ID。
   - `prompt`：用于生成响应的输入文本。
   - `temperature`：控制生成响应随机性程度的超参数。这里设置为 0，意味着响应将是确定性的。
   - `max_tokens`：生成响应中的最大令牌数（单词和标点符号）。这里设置为 150。
3. 语言模型生成的响应从`openai.Completion.create()`方法返回的`data`对象中提取。它被存储在`answer`变量中。
4. gTTS（Google 文本转语音）模块用于将生成的文本响应转换为音频文件。调用 gTTS 方法时使用以下参数：
   - `text`：生成的响应文本。
   - `lang`：生成响应的语言。这里设置为英语。
   - `slow`：一个布尔标志，决定语音是慢速还是正常速度。这里设置为 False，意味着语音将以正常速度播放。
5. 音频文件被保存到磁盘，文件名为`reply.mp3`。
6. 使用`AudioSegment.from_mp3()`方法将`reply.mp3`文件加载到`AudioSegment`对象中。
7. 使用`pydub.playback`模块中的`play()`方法将音频文件回放给用户。
8. 使用`os.remove()`方法删除`reply.mp3`文件。

## 主函数

让我们编写主函数，该函数在单独的线程中调用这 3 个函数：

```python
# read from arguments

@click.command()

@click.option("--model", default="base", help="Model to use", type=click.Choice(["tiny", "base", "small", "medium", "large"]))

@click.option("--english", default=False, help="Whether to use English model", is_flag=True, type=bool)

@click.option("--energy", default=300, help="Energy level for mic to detect", type=int)

@click.option("--pause", default=0.8, help="Pause time before entry ends", type=float)

@click.option("--dynamic_energy", default=False, is_flag=True, help="Flag to enable dynamic energy", type=bool)

@click.option("--wake_word", default="hey computer", help="Wake word to listen for", type=str)

@click.option("--verbose", default=False, help="Whether to print verbose output", is_flag=True, type=bool)

def main(model, english, energy, pause, dynamic_energy, wake_word, verbose):

    # there are no english models for large

    if model != "large" and english:

        model = model + ".en"

    audio_model = whisper.load_model(model)

    audio_queue = queue.Queue()

    result_queue = queue.Queue()

    threading.Thread(target=record_audio, args=(audio_queue, energy, pause, dynamic_energy,)).start()

    threading.Thread(target=transcribe_forever, args=(audio_queue, result_queue, audio_model, english, wake_word, verbose,)).start()

    threading.Thread(target=reply, args=(result_queue,)).start()

    while True:

        print(result_queue.get())
```

主函数使用 click 库定义了一个 CLI 函数，该函数接受多个选项（如`model`、`english`、`energy`、`wake_word`等）作为命令行参数。

然后，它使用指定的选项加载一个合适的语音识别模型，创建一个队列来保存音频数据，并启动三个线程来并发运行`record_audio`、`transcribe_forever`和`reply`函数。最后，它无限期地将从`result_queue`获取的响应文本打印到控制台。

## 整合所有内容

最后，让我们将所有内容整合在一起：

```python
from pydub import AudioSegment

from pydub.playback import play

import speech_recognition as sr

import whisper

import queue

import os

import threading

import torch

import numpy as np

import re

from gtts import gTTS

import openai

import click

def init_api():

    with open(".env") as env:

        for line in env:

            key, value = line.strip().split("=")

            os.environ[key] = value

    openai.api_key = os.environ.get("API_KEY")

    openai.organization = os.environ.get("ORG_ID")

# read from arguments

@click.command()

@click.option("--model", default="base", help="Model to use", type=click.Choice(["tiny", "base", "small", "medium", "large"]))

@click.option("--english", default=False, help="Whether to use English model", is_flag=True, type=bool)

@click.option("--energy", default=300, help="Energy level for mic to detect", type=int)

@click.option("--pause", default=0.8, help="Pause time before entry ends", type=float)

@click.option("--dynamic_energy", default=False, is_flag=True, help="Flag to enable dynamic energy", type=bool)

@click.option("--wake_word", default="hey computer", help="Wake word to listen for", type=str)

@click.option("--verbose", default=False, help="Whether to print verbose output", is_flag=True, type=bool)

def main(model, english, energy, pause, dynamic_energy, wake_word, verbose):

    # there are no english models for large

    if model != "large" and english:

        model = model + ".en"

    audio_model = whisper.load_model(model)

    audio_queue = queue.Queue()

    result_queue = queue.Queue()

    threading.Thread(target=record_audio, args=(audio_queue, energy, pause, dynamic_energy,)).start()

    threading.Thread(target=transcribe_forever, args=(audio_queue, result_queue, audio_model, english, wake_word, verbose,)).start()

    threading.Thread(target=reply, args=(result_queue,)).start()

    while True:

        print(result_queue.get())

# record audio

def record_audio(audio_queue, energy, pause, dynamic_energy):

    # load the speech recognizer and set the initial energy threshold and pause threshold

    r = sr.Recognizer()

    r.energy_threshold = energy

    r.pause_threshold = pause

    r.dynamic_energy_threshold = dynamic_energy

    with sr.Microphone(sample_rate=16000) as source:

        print("Listening...")

        i = 0

        while True:

            #get and save audio to wav file

            audio = r.listen(source)

            # Whisper expects a torch tensor of floats.

            # https://github.com/openai/whisper/blob/9f70a352f9f8630ab3aa0d06af5cb9532bd8c21d/whisper/audio.py#L49

            # https://github.com/openai/whisper/blob/9f70a352f9f8630ab3aa0d06af5cb9532bd8c21d/whisper/audio.py#L112

            torch_audio = torch.from_numpy(np.frombuffer(audio.get_raw_data(), np.int16).flatten().astype(np.float32) / 32768.0)

            audio_data = torch_audio

            audio_queue.put_nowait(audio_data)

            i += 1

# Transcribe audio

def transcribe_forever(audio_queue, result_queue, audio_model, english, wake_word, verbose):

    while True:

        audio_data = audio_queue.get()

        if english:

            result = audio_model.transcribe(audio_data, language='english')

        else:

            result = audio_model.transcribe(audio_data)

        predicted_text = result["text"]

        if predicted_text.strip().lower().startswith(wake_word.strip().lower()):

            pattern = re.compile(re.escape(wake_word), re.IGNORECASE)

            predicted_text = pattern.sub("", predicted_text).strip()

            punc = '''!()-[]{};:'"\,<>./?@#$%^&*_~'''

            predicted_text.translate({ord(i): None for i in punc})

            if verbose:

                print("You said the wake word.. Processing {}...".format(predicted_text))
```

## 生成更优答案

上述代码在大多数情况下都能正常工作，但在某些情况下，它会返回与问题无关的随机答案。为了提高答案质量，我们将使用以下方法：

```python
# Reply to the user

def reply(result_queue, verbose):

    while True:

        question = result_queue.get()

        # We use the following format for the prompt: "Q: <question>?\nA:"

        prompt = "Q: {}?\nA:".format(question)

        data = openai.Completion.create(

            model="text-davinci-002",

            prompt=prompt,

            temperature=0.5,

            max_tokens=100,

            n = 1,

            stop=["\n"]

        )

        # We catch the exception in case there is no answer

        try:

            answer = data["choices"][0]["text"]

            mp3_obj = gTTS(text=answer, lang="en", slow=False)

        except Exception as e:

            choices = ["I'm sorry, I don't know the answer to that", "I'm not sure I understand", "I'm not sure I can answer that", "Please repeat the question in a different way"]

            mp3_obj = gTTS(text=choices[np.random.randint(0, len(choices))], lang="en", slow=False)

            if verbose:

                print(e)

        # In both cases, we play the audio

        mp3_obj.save("reply.mp3")

        reply_audio = AudioSegment.from_mp3("reply.mp3")

        play(reply_audio)
```
