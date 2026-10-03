
# DeepSpeech 实时语音识别教程

## VADAudio 类实现

```py
def __init__(self, callback=None, device=None, input_rate=RATE_PROCESS, file=None, aggressiveness=3):
    def proxy_callback(in_data, frame_count, time_info, status):
        if self.chunk is not None:
            in_data = self.wf.readframes(self.chunk)
        callback(in_data)
        return (None, pyaudio.paContinue)
    if callback is None: callback = lambda in_data: self.buffer_queue.put(in_data)
    self.buffer_queue = queue.Queue()
    self.device = device
    self.input_rate = input_rate
    self.sample_rate = self.RATE_PROCESS
    self.block_size = int(self.RATE_PROCESS / float(self.BLOCKS_PER_SECOND))
    self.block_size_input = int(self.input_rate / float(self.BLOCKS_PER_SECOND))
    self.pa = pyaudio.PyAudio()
    self.vad = webrtcvad.Vad(aggressiveness)

    kwargs = {
        'format': self.FORMAT,
        'channels': self.CHANNELS,
        'rate': self.input_rate,
        'input': True,
        'frames_per_buffer': self.block_size_input,
        'stream_callback': proxy_callback,
    }

    self.chunk = None
    # if not default device
    if self.device:
        kwargs['input_device_index'] = self.device
    elif file is not None:
        self.chunk = 320
        self.wf = wave.open(file, 'rb')

    self.stream = self.pa.open(**kwargs)
    self.stream.start_stream()
```

我们的`VADAudio`类将有 6 个函数：重采样、`read_resampled`、`read`、`write_wav`、一个帧生成器，和一个声音活动检测段收集器。让我们从创建重采样函数开始。由于技术的限制，并不是所有的麦克风都支持 DeepSpeech 的原生处理采样率。该函数接收音频数据和输入采样速率，并返回一串重采样为 16 kHz 的数据。

```py
def resample(self, data, input_rate):
    """
    Microphone may not support our native processing sampling rate, so
    resample from input_rate to RATE_PROCESS here for webrtcvad and
    deepspeech

    Args:
        data (binary): Input audio stream
        input_rate (int): Input audio rate to resample from
    """
    data16 = np.fromstring(string=data, dtype=np.int16)
    resample_size = int(len(data16) / self.input_rate * self.RATE_PROCESS)
    resample = signal.resample(data16, resample_size)
    resample16 = np.array(resample, dtype=np.int16)
    return resample16.tostring()
```

接下来，我们将把`read`和`read_resampled`函数放在一起，因为它们基本上做同样的事情。`read`功能“读取”音频数据，而`read_resampled`功能将读取重新采样的音频数据。`read_resampled`功能将用于读取最初没有以正确的采样率采样的音频。

```py
def read_resampled(self):
    """Return a block of audio data resampled to 16000hz, blocking if necessary."""
    return self.resample(data=self.buffer_queue.get(),
                         input_rate=self.input_rate)

def read(self):
    """Return a block of audio data, blocking if necessary."""
    return self.buffer_queue.get()
```

`write_wav`函数接受一个文件名和数据。它打开一个文件名为的文件，允许写入采样宽度为 2、帧速率等于实例采样速率的字节，并在关闭 wave 文件之前将数据作为帧写入。

```py
def write_wav(self, filename, data):
    logging.info("write wav %s", filename)
    wf = wave.open(filename, 'wb')
    wf.setnchannels(self.CHANNELS)
    # wf.setsampwidth(self.pa.get_sample_size(FORMAT))
    assert self.FORMAT == pyaudio.paInt16
    wf.setsampwidth(2)
    wf.setframerate(self.sample_rate)
    wf.writeframes(data)
    wf.close()
```

在创建我们的帧生成器之前，我们将使用实例的块大小和采样率来设置一个以毫秒为单位的帧持续时间属性。

```py
frame_duration_ms = property(lambda self: 1000 * self.block_size // self.sample_rate)
```

现在，让我们创建我们的帧生成器。帧生成器将从麦克风/文件中产生原始数据，或者使用 Audio 类中的`read`和`read_resampled`函数产生重新采样的数据。如果输入速率等于默认速率，那么它将简单地读入原始数据，否则它将返回重新采样的数据。

```py
def frame_generator(self):
    """Generator that yields all audio frames from microphone."""
    if self.input_rate == self.RATE_PROCESS:
        while True:
            yield self.read()
    else:
        while True:
            yield self.read_resampled()
```

我们在`VADAudio`中需要的最后一个函数是收集音频帧的方法。这个函数接受一个以毫秒为单位的填充，一个控制函数何时“触发”的比率（类似于上面基本异步示例中的比率），以及一组默认为 None 的帧。

`padding_ms`的默认值为 300，比率的默认值为 0.75。填充是为了填充音频段，这里的比率 0.75 意味着如果缓冲区中 75%的音频是语音，我们将进入触发状态。如果没有传入帧，我们将调用之前创建的帧生成器函数。我们将把填充帧的数量定义为以毫秒为单位的填充除以我们之前导出的以毫秒为单位的帧持续时间。

本例的环形缓冲区将使用最大长度为填充帧数的出列。我们将以非触发状态开始。我们将循环遍历每一帧，如果遇到长度小于 640 的帧，则返回。只要帧的长度超过 640，我们就检查音频是否包含语音。

现在，我们执行与上述基本示例相同的算法，以收集包含语音的音频帧。当没有被触发时，我们将语音帧附加到环形缓冲区，如果语音帧占总帧的数量高于我们之前传递的阈值或比率，则触发该状态。

一旦被触发，我们就让出缓冲区中的每一帧并清空缓冲区。在触发状态下，我们立即让出该帧，然后将该帧附加到环形缓冲区。然后，我们检查环形缓冲区中非语音帧与语音帧的比率，如果该比率超过了我们预定义的比率，我们将取消触发，产生一个 None 帧，然后清除缓冲区。

```py
def vad_collector(self, padding_ms=300, ratio=0.75, frames=None):
    """Generator that yields series of consecutive audio frames comprising each utterence, separated by yielding a single None.
        Determines voice activity by ratio of frames in padding_ms. Uses a buffer to include padding_ms prior to being triggered.
        Example: (frame, ..., frame, None, frame, ..., frame, None, ...)
                  |---utterence---|        |---utterence---|
    """
    if frames is None: frames = self.frame_generator()
    num_padding_frames = padding_ms // self.frame_duration_ms
    ring_buffer = collections.deque(maxlen=num_padding_frames)
    triggered = False

    for frame in frames:
        if len(frame) < 640:
            return

        is_speech = self.vad.is_speech(frame, self.sample_rate)

        if not triggered:
            ring_buffer.append((frame, is_speech))
            num_voiced = len([f for f, speech in ring_buffer if speech])
            if num_voiced > ratio * ring_buffer.maxlen:
                triggered = True
                for f, s in ring_buffer:
                    yield f
                ring_buffer.clear()

        else:
            yield frame
            ring_buffer.append((frame, is_speech))
            num_unvoiced = len([f for f, speech in ring_buffer if not speech])
            if num_unvoiced > ratio * ring_buffer.maxlen:
                triggered = False
                yield None
                ring_buffer.clear()
```

好了——我们已经完成了为音频类创建的所有函数，我们将使用这些函数流式传输到我们的 DeepSpeech 模型，并获得实时语音到文本的转录。现在是时候创建一个 main 函数了，我们将运行它来实际执行我们的流转录。

首先，我们将为我们的主函数提供模型和计分器的位置。然后，我们将创建一个传入了积极性、设备、速率和文件的`VADAudio`对象。

使用我们之前创建的`vad_collector`函数，我们获得帧并设置微调器/指示器。我们使用从通过参数传递的模型创建的 DeepSpeech 模型来创建流。在初始化一个名为`wav_data`的空字节数组后，我们遍历每一帧。

对于每一帧，如果该帧不是 None，我们显示一个旋转器旋转，然后将音频内容输入到我们的流中。如果我们发送了保存为 .wav 文件的参数，那么该文件也会被扩展。如果帧是一个 None 对象，那么我们结束“话语”并保存 .wav 文件创建，如果我们创建了一个，并清除字节数组。然后我们关闭流，并打开一个新的。

```py
def main():
    # Load DeepSpeech model
    model = 'models/v0.9.3/deepspeech-0.9.3-models.pbmm'
    scorer = 'models/v0.9.3/deepspeech-0.9.3-models.scorer'

    print('Initializing model...')
    print("model: %s", model)
    model = deepspeech.Model(model)
    if scorer:
        print("scorer: %s", scorer)
        model.enableExternalScorer(scorer)

    # Start audio with VAD
    vad_audio = VADAudio(aggressiveness=3,
                         device=None,
                         input_rate=DEFAULT_SAMPLE_RATE,
                         file=None)
    print("Listening (ctrl-C to exit)...")
    frames = vad_audio.vad_collector()

    # Stream from microphone to DeepSpeech using VAD
    spinner = Halo(spinner='line')
    stream_context = model.createStream()
    wav_data = bytearray()
    for frame in frames:
        if frame is not None:
            if spinner: spinner.start()
            stream_context.feedAudioContent(np.frombuffer(frame, np.int16))
        else:
            if spinner: spinner.stop()
            print("end utterence")
            text = stream_context.finishStream()
            print("Recognized: %s" % text)
            stream_context = model.createStream()

if __name__ == '__main__':
    DEFAULT_SAMPLE_RATE = 16000
    main()
```

就像异步语音到文本转录一样，实时转录需要大量代码来进行实时语音识别。如果你不想管理所有这些代码，你可以查看我们的指南[如何使用 AssemblyAI 语音转文本 API 用更少的代码在 Python](https://www.assemblyai.com/blog/real-time-speech-recognition-with-python/) 中进行实时语音识别。

## 结论

我们的 DeepSpeech 概述和教程的第一部分到此结束。在本教程中，我们复习了如何在 .wav 文件上进行基本的语音识别，以及如何使用 DeepSpeech 进行实时语音识别。第二部分将是关于用 DeepSpeech 训练你自己的模型，以及它的表现有多准确。它很快就要来了——所以要保持警惕！
