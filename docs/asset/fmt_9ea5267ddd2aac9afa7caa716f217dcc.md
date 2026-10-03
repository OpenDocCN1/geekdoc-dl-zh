
```python
from mptpkg import print_say

lang_abbre = {"english":"en",
              "chinese":"zh",
              "spanish":"es",
              "french":"fr",
              "japanese":"ja",
              "portuguese":"pt",
              "russian":"ru",
              "korean":"ko",
              "german":"de",
              "italian":"it"}

# Import the platform module to identify your OS
import platform

# If you are using Windows, use gtts
if platform.system() == "Windows":
    import random

    from translate import Translator
    from gtts import gTTS
    from pydub import AudioSegment
    from pydub.playback import play

    def voice_translate(inp):
        # Extract the phrase and the language name
        ps1 = inp.find('how to say')
        ps2 = inp.rfind(' in ')
        try:
            eng_phrase = inp[ps1+10:ps2]
            tolang = inp[ps2+4:]
            translator = Translator(from_lang="english",to_lang=tolang)
            translation = translator.translate(eng_phrase)
            tts = gTTS(text=translation, lang=lang_abbr[tolang])
            print_say(f"The {tolang} for {eng_phrase} is")
            print(translation)
            x = random.choice(range(1000000))
            tts.save(f'file{x}.mp3')
            play(AudioSegment.from_mp3(f"file{x}.mp3"))
        except:
            print_say("Sorry, cannot find what you are looking for!")

# If you are not using Windows, use gtts-cli
if platform.system() == "Darwin" or platform.system() == "Linux":
    import os
    from translate import Translator
    from gtts import gTTS

    def voice_translate(inp):
        # Extract the phrase and the language name
        ps1 = inp.find('how to say')
        ps2 = inp.rfind(' in ')
        try:
            eng_phrase = inp[ps1+10:ps2]
            tolang = inp[ps2+4:]
            translator = Translator(from_lang="english",to_lang=tolang)
            translation = translator.translate(eng_phrase)
            print_say(f"The {tolang} for {eng_phrase} is")
            print(translation)
            tr = translation.replace(' ', '')
            ab = lang_abbre[tolang]
            os.system(f'gtts-cli --nocheck "{tr}" --lang {ab} | mpg123 -q -')
        except:
            print_say("sorry, cannot find what you are looking for!")
```

清单 17-9：用于创建语音翻译功能的脚本

我们首先导入所需的模块。特别是，我们导入 *platform* 来识别你的操作系统。在 ❶ 处，我们创建了一个字典 `lang_abbre`，它将几种世界语言映射到它们在 Google 翻译中的语言代码。清单 17-9 包含了 10 种语言，如果你愿意，可以向字典中添加更多语言。

如果你使用的是 Windows，在 ❷ 处，我们开始定义 `voice_translate()` 函数，该函数以你的语音命令作为参数。你的语音命令应包含 *how to say* 和 *in*。例如，你可以问：“Python，*thank you* 用 *日语* 怎么说？”脚本会定位 *how to say* 和 *in* 在你语音中的位置。然后，它提取你想要翻译的英文短语和目标语言，并将它们分别存储在变量 `eng_phrase` 和 `tolang` 中。

> 字符串方法 `find()` 定位子字符串第一次出现的位置，而 `rfind()` 方法返回最后一次出现的位置。我们在这个脚本中使用 `rfind(' in ')`，以防你想要翻译的英文短语中包含单词 *in*，例如“‘the cat in the hat’ 用西班牙语怎么说？”

然后，我们使用 *translate* 模块中的 `Translator()` 类将英文短语翻译成你想要的语言文本。接下来，脚本将翻译转换成语音。它将语音翻译保存为 MP3 文件，并使用 *pydub* 模块播放它。

如果你使用的是 Mac 或 Linux，过程类似，只是你不需要创建和播放音频文件。相反，我们使用命令行方法 `gtts-cli` 直接播放音频文件，而无需保存和检索音频文件，这类似于我们在第 4 章 ❸ 中所做的。由于我们将外语转换为语音，我们需要添加 `--lang` 选项，后跟语言的缩写。

### 激活语音翻译器

接下来，你将把刚刚创建的语音翻译模块添加到最终的语音助手中，如下所示：

```python
--snip--
from mptpkg import voice_translate
--snip--
    # Activate the voice translator
    elif "how to say" in inp and " in " in inp:
        voice_translate(inp)
        continue
--snip--
```

我们导入你刚刚创建的 `voice_translate()` 函数，并监听激活短语。一旦翻译功能被激活，就会调用 `voice_translate()`，并将你的语音输入作为参数。该函数会用语音告诉你翻译结果。

以下是与该功能的一次交互，我的语音输入以粗体显示：

```
--snip--
how may I help you?
you just said how to say good afternoon in japanese
the japanese for good afternoon is
こんにちは
--snip--
```

> 试一试

运行 `vpa_final.py`，并询问它“thank you”用你懂的外语怎么说；然后检查翻译是否正确。如果该外语不在脚本 `mytranslate.py` 中，请将其添加到脚本中。

## 总结

在本章中，你将本书前面创建的几个项目添加到了你的语音助手中。在此过程中，你学习了如何修改现有项目、将其模块化，以及如何在你的语音助手中使用它们的功能。你学习了如何使用语音控制来激活某个功能，从而实现 100% 的免提操作，以及如何在功能完成后返回主菜单。你还通过让脚本在游戏开始前问你几个问题，高效地将六个版本的井字棋或四连棋游戏包含在一个模块中。掌握了这些技能，你将能够创建自己的功能并将其添加到你的语音助手中。

# 附录 A

## 安装用于播放音频文件的模块

在本附录中，我将讨论 Python 中用于播放音频文件的各种模块。虽然无法找到一种可行的方法来涵盖硬件和操作系统组合的所有差异，但我已在各种硬件和软件平台上测试了本书中的说明。在此过程中，我遇到了各种问题，我想帮助你避免这些问题。

在播放音频文件方面，有两种类型的模块。第一种类型（我们可以称之为 *阻塞式*）会接管脚本的控制权，并且在音频文件播放完成之前不会让你的执行移动到下一行代码。我们将讨论此类别中的两个模块：*playsound* 和 *pydub*。对于本书，你只需要让其中一个工作即可。第二种类型不会接管脚本的控制权；它只是在音频文件开始播放后立即移动到下一行代码（我们可以称之为 *非阻塞式*）。我们将查看此类别中的两个模块：*vlc* 和 *pygame*。同样，对于本书，你只需要让其中一个工作即可。

本书中使用了这两种模块类型。阻塞式模块最为常见，我们用它在脚本中播放大多数音频文件。非阻塞式模块则适用于音频文件较长，且需要在播放过程中暂停或停止的场景。我们在第6章的脚本*news_brief_hs.py*以及第17章终极语音助手脚本*vpa_final.py*的音乐播放功能中使用了这种模块。

接下来，我们将讨论如何在不同操作系统中安装这四个模块。

### 安装 playsound 模块

*playsound* 模块易于使用，所需代码行数极少。然而，在 Mac 或 Linux 系统上安装可能较为困难，尽管我已成功在所有三种操作系统上完成安装。

#### Windows

要在 Windows 上安装 *playsound*，请在激活 *chatting* 虚拟环境的 Anaconda 提示符中执行以下命令：

```
pip install playsound
```

按照提示操作即可。

#### Mac

要在 Mac 上安装 *playsound*，请在激活 *chatting* 虚拟环境的终端中依次执行以下两条命令：

```
pip install playsound
conda install -c conda-forge pygobject
```

按照提示操作即可。

#### Linux

要在 Linux 上安装 *playsound*，请在激活 *chatting* 虚拟环境的终端中依次执行以下三条命令：

```
pip install playsound
conda install -c conda-forge pygobject
conda install gstreamer
```

按照提示操作即可。

### 安装 pydub 模块

*pydub* 模块在 Mac 或 Linux 系统上易于安装。然而，在 Windows 系统上安装可能较为困难，尽管我已成功在所有三种操作系统上完成安装。要安装 *pydub*，请在激活 *chatting* 虚拟环境的 Anaconda 提示符（Windows）或终端（Mac 和 Linux）中执行以下命令：

```
conda install -c conda-forge pydub
conda install -c conda-forge ffmpeg
```

### 安装 pygame 模块

由于软件持续更新，安装说明可能会发生变化。如果遇到困难，建议您参考 Pygame 官方网站 *https://www.pygame.org/wiki/GettingStarted/* 获取最新安装指引。

#### Windows

在激活 *chatting* 虚拟环境的 Anaconda 提示符中执行此命令：

```
pip install pygame
```

按照提示操作即可。

#### Mac

最新版本的 macOS 需要安装 Pygame 2。要进行安装，请在激活 *chatting* 虚拟环境的终端中执行此命令：

```
pip install pygame==2.0.0
```

然后按照提示操作即可。

#### Linux

在 Linux 系统中，请在激活 *chatting* 虚拟环境的终端中依次执行以下三条命令：

```
sudo apt-get install python3-pip python3-dev
sudo pip3 install pygame
pip install pygame
```

### 安装 vlc 模块

对于 *vlc* 模块，无论使用哪种操作系统，都需要在计算机上安装 VLC 媒体播放器。请访问 VLC 网站 *https://www.videolan.org/index.html* 下载并安装该软件。

在 Linux 系统中，您可以通过在终端运行以下命令来安装该应用程序：

```
sudo apt-get install vlc
```

在激活 *chatting* 虚拟环境的 Anaconda 提示符（Windows）或终端（Mac 或 Linux）中，运行以下命令安装 Python *vlc* 模块：

```
pip install python-vlc
```

### 测试四个模块的示例脚本

本节为每个模块提供了一个示例脚本，用于测试模块是否能成功运行。再次说明，对于本书，您只需安装 *playsound* 和 *pydub* 中的一个，以及 *vlc* 和 *pygame* 中的一个。

请前往本书资源目录下载文件 *hello.mp3* 用于测试。请务必将该文件放置在与接下来创建的测试脚本相同的文件夹中。

#### vlc 模块

在您的 Spyder 编辑器中输入以下代码行。将脚本保存为 *test_vlc.py*。

### 第5章

1. 将

```python
elif re2 == "too high":
    print_say("Is it 1?")
    while True:
        re3 = voice_to_text()
        print_say(f"You said {re3}.")
        if re3 in ("too high", "that is right", "too small"):
            break
    if re3 == "too small":
        print_say("It is 2!")
        sys.exit
    elif re3 == "that is right":
        print_say("Yay, lucky me!")
        sys.exit
```

改为

```python
elif re2 == "too high":
    print_say("Is it 2?")
    while True:
        re3 = voice_to_text()
        print_say(f"You said {re3}.")
        if re3 in ("too high", "that is right", "too small"):
            break
    if re3 == "too high":
        print_say("It is 1!")
        sys.exit
    elif re3 == "that is right":
        print_say("Yay, lucky me!")
        sys.exit
```

2. 将

```python
print(answer)
```

改为

```python
print(answer[0:300])
```

3. 将

```python
from pygame import mixer
```

改为

```python
import platform
```

并将

```python
mixer.init()
mixer.music.load(f"./chat/{mysong}")
mixer.music.play()
```

改为

```python
if platform.system() == "Windows":
    os.system(f"explorer ./chat/{mysong}")
elif platform.system() == "Darwin":
    os.system(f"open ./chat/{mysong}")
else:
    os.system(f"xdg-open ./chat/{mysong}")
```

4. 将

```python
and "mp3" in file.name
```

改为

```python
and "wav" in file.name
```

### 第6章

1. 参见 *parse_local2.py*，如下所示：

```python
from bs4 import BeautifulSoup
textfile = open("UKYexample.html", encoding='utf8')
soup = BeautifulSoup(textfile, "html.parser")
ptags = soup.findAll("p")
atag = ptags[1].find("a")
print(atag['class'])
print(atag['href'])
```
