
# Python 语音交互实战

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_0_0.png)

## 提前获取

### No Starch Press

提前获取计划：

欢迎反馈！

欢迎阅读马克·刘尚未出版的*《让Python开口说话》*的提前获取版！作为一本预出版书籍，本书可能不完整，部分章节可能未经校对。

我们的目标始终是制作尽可能好的书籍，并期待听到您的想法。如果您有任何意见或问题，请通过 `earlyaccess@nostarch.com` 发送邮件给我们。如果您有具体的反馈，请在邮件中注明页码、书名和版本日期，我们一定会认真审阅。感谢您的帮助和支持！

当新章节可用时，我们会通过电子邮件通知您。在此期间，请尽情享受阅读！

## 4

### 让Python开口说话

在本章中，你将学习如何让Python用人类的声音与你对话。你将首先根据你的操作系统安装文本转语音模块，然后教Python大声说出你在电脑上输入的任何内容。你还将加入在第3章学到的语音识别功能，让Python重复你自己的话语。最后，你将构建一个真实世界的应用程序，使用语音输入让Python计算矩形的面积，并用人类的声音告诉你答案。

为了节省空间，你将把所有与文本转语音相关的代码放入一个自制模块中。一旦你知道如何操作，你就可以将该模块导入任何需要文本转语音功能的脚本中。

你还将学习如何让Python朗读一个长文本文件，例如一篇新闻文章。开始之前，请为本章设置文件夹`/mpt/ch04/`。

#### 新技能

- 根据你的操作系统安装与语音相关的模块
- 调整你的文本转语音模块的属性
- 学习如何创建一个跨平台可移植的模块
- 将文本转语音模块与语音识别相结合，使计算机能够重复你所说的话
- 让计算机解决问题并用人类的声音回答你

### 安装文本转语音模块

Python有两个常用的文本转语音模块：`pyttsx3`和`gTTS`。如果你使用Windows，你将安装`pyttsx3`并在整本书中使用它。在Windows操作系统中，`pyttsx3`模块可以离线工作，具有类似人类的声音，并且允许你调整语音属性——即语音输出的速度、音量和性别。

然而，`pyttsx3`模块在Mac和Linux中的工作方式不同。声音听起来像机器人，语音属性也不容易调整。因此，如果你使用Mac或Linux，你将安装`gTTS`。`gTTS`模块需要互联网连接，因为它使用了谷歌翻译文本转语音应用程序编程接口（API）。此外，`gTTS`不会直接播放声音。它将语音保存为音频文件或类似文件的对象。你必须使用自己的音频播放器来听声音。`gTTS`生成的声音非常像人类。

在第2章中，你为语音识别构建了一个名为`chatting`的虚拟环境。你将在同一个虚拟环境中安装`pyttsx3`或`gTTS`模块，这样你的脚本将同时具备语音识别和文本转语音功能。

### 设置

如果你使用Windows，请转到“在Windows中安装pyttsx3”部分，并跳过“在Mac或Linux中安装gTTS”部分。否则，请跳过“在Windows中安装pyttsx3”部分，转到“在Mac或Linux中安装gTTS”部分。

#### 在Windows中安装pyttsx3

`pyttsx3`模块不在Python标准库中，因此你需要通过`pip`安装它。

如果你还没有设置你的`chatting`虚拟环境，请现在返回第2章并按照说明进行操作。然后在Anaconda提示符中执行以下命令激活虚拟环境`chatting`：

```
conda activate chatting
```

激活你的`chatting`虚拟环境后，输入以下内容：

```
pip install pyttsx3
```

按照屏幕上的说明完成安装。

#### 在Mac或Linux中安装gTTS

`gTTS`模块不在Python标准库中，因此你需要通过`pip`安装它。

如果你还没有设置你的`chatting`虚拟环境，请现在返回第2章并按照说明进行操作。然后在终端中执行以下命令激活虚拟环境`chatting`：

```
conda activate chatting
```

在你的终端中激活`chatting`虚拟环境后，输入以下内容：

```
pip install gtts
```

按照屏幕上的说明完成安装。

### 测试你的文本转语音模块

开始之前，你需要检查你的文本转语音模块是否已正确安装并正常工作。根据你的操作系统，跳过不适用的部分。

#### 在Windows中运行示例脚本

激活你的虚拟环境并打开Spyder后，将脚本`test_pyttsx3.py`复制到你的编辑器中，并将其保存在你的章节文件夹中。如果你愿意，可以从书籍资源中下载该文件，网址为`https://www.nostarch.com/makepythontalk/`。

```
import pyttsx3
engine = pyttsx3.init()
engine.say("hello, how are you?")
engine.runAndWait()
```

首先将`pyttsx3`模块导入脚本。然后使用`init()`在`pyttsx3`模块中初始化一个文本转语音引擎，并将其命名为`engine`❶。`pyttsx3`模块中的`say()`函数将文本转换为语音信号，并准备将其发送到扬声器❷。然后，`runAndWait()`函数将实际的语音信号发送到扬声器，以便你可以听到声音。`runAndWait()`函数还保持引擎运行，以便当你稍后在脚本中需要将文本转换为语音时，无需再次初始化引擎。

使用F9键逐行运行`test_pyttsx3.py`，以帮助你理解每一行代码的功能。

> **注意** `pyttsx3`模块中的`say()`函数仅将文本转换为语音信号并准备将其发送到扬声器。它并不执行实际的发声。要听到声音，请使用`runAndWait()`，它将语音信号发送到扬声器。

如果模块安装正确，当你运行完整个脚本后，你应该能听到一个声音说：“Hello, how are you?”。如果没有，请重新检查说明，并确保你电脑上的扬声器工作正常且音量合适。我将在本章后面讨论如何自定义与`pyttsx3`模块相关的速度、音量和语音性别。

#### 在Mac或Linux中运行示例脚本

我们将使用`gtts-cli`工具（cli代表命令行）将文本转换为语音，而不是先将文本转换为音频文件，然后再播放它。`gtts-cli`工具比替代方法更快。一旦你安装了`gTTS`模块，`gtts-cli`工具就可以在你的虚拟环境中的命令行中使用。`gtts-cli`工具将文本转换为类似文件的对象，你必须选择使用哪个音频播放器来播放它。我发现`mpg123`播放器效果很好。

首先，你需要在你的电脑上安装`mpg123`播放器。如果你使用Mac，请在终端中运行以下命令：

```
brew install mpg123
```

如果你使用Linux，请在终端中运行以下两个命令：

```
sudo apt-get update
sudo apt-get install mpg123
```

完成后，在激活虚拟环境的情况下，在终端中运行以下命令：

```
gtts-cli --nocheck "hello, how are you?" | mpg123 -q -
```

如果你正确安装了所有内容，你应该能听到一个声音说：“Hello, how are you?”。如果没有，请重新检查说明，并确保你电脑上的扬声器工作正常且音量合适。此外，由于你已在虚拟环境中安装了`gTTS`模块，你必须在激活虚拟环境的情况下运行前面的命令。否则，它将无法工作。

此命令中的`nocheck`选项用于加速执行。`q`标志指示模块不显示版权和版本信息，即使在交互模式下也是如此。确保不要错过命令末尾的连字符。

接下来，你将使用Python中的`os`模块在子shell中执行命令。

将`test_gtts.py`脚本复制到你的Spyder编辑器中，并将其保存在你的章节文件夹中。该脚本也可通过`https://www.nostarch.com/makepythontalk`从书籍资源中获取。

```
import os

os.system('gtts-cli --nocheck "hello, how are you?" | mpg123 -q -')
```

首先将`os`模块导入脚本。然后使用`system()`在子shell中执行命令，以实现在终端中运行命令的相同效果。结果，`gtts-cli`工具被用于将文本转换为类似文件的对象。之后，`mpg123`播放器播放声音对象，以便你可以听到人类的声音。

> **注意** 你不需要在`test_gtts.py`中显式导入`gTTS`模块，因为你在命令行中使用`gtts-cli`工具，即使使用了`gTTS`模块。

如果你正确完成了所有操作，你应该能听到一个声音说：“Hello, how are you?”。

#### 在Windows中将文本转换为语音

现在让我们练习在Windows中将书面文本输入转换为人类的声音。激活你的虚拟环境并打开Spyder后，将脚本`tts_windows.py`（如清单4-1所示）复制到你的编辑器中，保存并运行它。

```
import pyttsx3

engine = pyttsx3.init()
while True:
    inp = input("What do you want to covert to speech?\n")
    if inp == "done":
        print(f"You just typed in {inp}, goodbye!")
        engine.say(f"You just typed in {inp}, goodbye!")
        engine.runAndWait()
        break
    else:
        print(f"You just typed in {inp}")
        engine.say(f"You just typed in {inp}")
        engine.runAndWait()
        continue
```

清单4-1：在Windows中将文本转换为语音

导入`pyttsx3`模块并初始化文本转语音引擎后，启动一个无限循环来获取用户文本输入❶。在每次迭代中，脚本会在IPython控制台请求文本输入❷。如果你想停止脚本，输入`done`❸，脚本会打印并用语音说出：“You just typed in done; goodbye!”。之后，循环停止，脚本退出运行。

如果文本输入不是`done`，则执行`else`分支❹，脚本会用语音大声朗读你的文本输入。之后，脚本进入下一次迭代，再次获取你的文本输入❺。

以下是脚本的示例输出（用户输入为粗体）：

```
What do you want to covert to speech?
**Python is great!**
You just typed in Python is great!

What do you want to covert to speech?
**Hello, world!**
You just typed in Hello, world!

What do you want to covert to speech?
**done**
You just typed in done; goodbye!
```

#### 在Mac或Linux中将文本转换为语音

现在，我们将在Mac或Linux中练习将书面文本输入转换为语音。激活虚拟环境并打开Spyder后，将脚本`tts_mac_linux.py`（代码清单4-2）复制到你的编辑器中，保存并运行它。

```
import os

while True: ❶
    inp = input("What do you want to covert to speech?\n") ❷
    if inp == "done": ❸
        print(f"You just typed in {inp}, goodbye!")
        os.system(f'gtts-cli --nocheck "You just typed in {inp}, goodbye!" | mpg123 -q -')
        break
    else: ❹
        print(f"You just typed in {inp}")
        os.system(f'gtts-cli --nocheck "You just typed in {inp}" | mpg123 -q -')
        continue ❺
```

代码清单4-2：在Mac和Linux中将文本转换为语音

导入`os`模块以便在子shell中运行命令后，启动一个无限循环来获取用户文本输入❶。在每次迭代中，脚本会在IPython控制台请求文本输入❷。如果你想停止脚本，输入`done`❸，脚本会打印并用语音说出：“You just typed in done; goodbye!”。之后，循环停止，脚本退出运行。

如果文本输入不是`done`，则执行`else`分支❹，脚本会用语音大声朗读你的文本输入。之后，脚本进入下一次迭代，再次获取你的文本输入❺。

以下是脚本的示例输出（用户输入为粗体）：

```
What do you want to covert to speech?
**Python is great!**
You just typed in Python is great!

What do you want to covert to speech?
**Hello, world!**
You just typed in Hello, world!

What do you want to covert to speech?
**done**
You just typed in done; goodbye!
```

### 跟我复述

我们将从一个简单的脚本开始，它能听到你大声说出的话，并用语音复述出来。这个脚本有两个目的。首先，你将了解脚本如何获取你的语音输入，以及哪些词语最容易被脚本理解——一些不常见的词语可能无法被识别。其次，你将学习如何将语音识别和文本转语音功能整合到同一个脚本中，这样你就可以仅通过语音与计算机进行交流。

我们还将使脚本具有跨平台可移植性。如果你使用Windows，脚本会自动选择`pyttsx3`模块；否则，它会使用`gTTS`模块。

创建一个新脚本，命名为`repeat_me.py`，并输入代码清单4-3中的代码。确保将其保存在你的章节文件夹中。你还需要将第3章的`mysr.py`文件复制并粘贴到同一文件夹中，因为我们将需要用到该脚本中的`voice_to_text()`函数。

```
## 确保将 mysr.py 放在此脚本所在的同一文件夹中
from mysr import voice_to_text

import platform ❶
if platform.system() == "Windows":
    import pyttsx3
    engine = pyttsx3.init()
else:
    import os

while True:
    print('Python is listening...')
    inp = voice_to_text() ❷
    if inp == "stop listening": ❸
        print(f'You just said {inp}; goodbye!')
        if platform.system() == "Windows":
            engine.say(f'You just said {inp}, goodbye!')
            engine.runAndWait()
        else:
            os.system(f'gtts-cli --nocheck "You just said {inp}; goodbye!" | mpg123 -q -')
            break

    else:
        print(f'You just said {inp}')
        if platform.system() == "Windows":
            engine.say(f'You just said {inp}')
            engine.runAndWait()
        else:
            os.system(f'gtts-cli --nocheck "You just said {inp}" | mpg123 -q -')
        continue
```

代码清单4-3：大声复述

> **警告** 请务必将`mysr.py`与代码清单4-3放在同一文件夹中。否则，语音识别功能将无法工作！是的，我之前说过，但这一点值得重复强调，直到你牢记为止。

我们首先从`mysr`模块导入`voice_to_text()`函数，将语音命令转换为字符串变量。然后导入`platform`模块，它使脚本能够自动识别你的操作系统并为你选择合适的命令❶。如果你使用Windows，脚本会导入`pyttsx3`模块并初始化文本转语音引擎。否则，脚本会导入`os`模块，以便你可以在子shell中使用`gtts-cli`工具。

然后，我们启动一个无限循环来获取语音输入。脚本获取你的语音命令并将其转换为名为`inp`的字符串变量❷。如果你对着麦克风说“Stop listening”❸，脚本会大声说出：“You just said stop listening; goodbye!”。之后，脚本停止。脚本会根据你的操作系统使用`pyttsx3`模块或`gtts-cli`工具来实现这一点。

如果你对着麦克风说其他任何内容，循环将继续运行。在每次迭代中，脚本会大声复述你所说的话❹。

以下是我依次对着麦克风说“Hello, how are you”和“Stop listening”后脚本的输出：



```
Python is listening...
You just said hello
Python is listening...
You just said how are you
Python is listening...
You just said stop listening; goodbye!
```

> **注意** 如果脚本在待机时你经常停顿，脚本可能会在你没有说话时反复用语音说“You just said”。为避免这种情况，你可以通过移除“You just said”部分（代码清单 4-3 中的 ❹）来修改 `repeat_me.py`。

## 自定义语音

在本节中，你将学习如何自定义文本转语音模块生成的语音。在 Windows 的 `pyttsx3` 模块中，你可以调整语音的速度、音量以及声音的身份。如果你使用 Mac 或 Linux，唯一可以自定义的是 `gTTS` 模块中语音的速度。

跳过以下任何不适用于你操作系统的子章节。

### 在 Windows 的 `pyttsx3` 模块中检索默认设置

首先，你需要查看 Windows 的 `pyttsx3` 模块中速度、音量和声音身份参数的默认值。

此脚本将检索你的语音模块的默认设置。在 Spyder 中，输入代码清单 4-4 中的代码，并将其保存为章节文件夹中的 `pyttsx3_property.py`。

```python
import pyttsx3

engine = pyttsx3.init()
voices = engine.getProperty('voices')
for voice in voices:
    print(voice)
rate = engine.getProperty("rate")
print("the default speed of the speech is", rate)
vol = engine.getProperty("volume")
print("the default volume of the speech is", vol)
```

*代码清单 4-4：检索默认设置*

在 ❶ 处，你使用 `getProperty()` 获取引擎中使用的声音属性。然后遍历列表 `voices` ❷ 中的所有声音对象，并打印出单个声音对象。

你使用 `getProperty()` ❸ 获取速度属性并打印默认速度，然后对默认音量执行相同操作。

如果你在 Windows 中运行此脚本，你将看到语音脚本的默认设置，类似于以下输出：

```
<Voice id=HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech\Voices\Tokens\TTS_MS_EN-US_DAVID_11.0
    name=Microsoft David Desktop - English (United States)
    languages=[]
    gender=None
    age=None>
<Voice id=HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech\Voices\Tokens\TTS_MS_EN-US_ZIRA_11.0
    name=Microsoft Zira Desktop - English (United States)
    languages=[]
    gender=None
    age=None>
the default speed of the speech is 200
the default volume of the speech is 1.0
```

在这里，你可以看到 `pyttsx3` 模块提供的两种语音。第一种语音名为 `David`，是男声；第二种语音名为 `Zira`，是女声。默认语音是 David，因此你在 `test_pyttsx3.py` 中听到的是男声。

默认语速为每分钟 200 个单词。默认音量设置为 1。接下来，你将学习如何在 Windows 系统中调整 `pyttsx3` 模块的语速、音量和语音 ID。

### 在 Windows 系统中调整 `pyttsx3` 模块的语音属性

此脚本将更改默认设置，以便你能听到符合自己偏好的语速、音量和语音 ID。将代码清单 4-5 保存为 `pyttsx3_adjust.py`。

```python
import pyttsx3
engine = pyttsx3.init()
voice_id = 1
voices = engine.getProperty('voices')
engine.setProperty('voice', voices[voice_id].id)
engine.setProperty('rate', 150)
engine.setProperty('volume', 1.2)
engine.say("This is a test of my speech id, speed, and volume.")
engine.runAndWait()
```

*代码清单 4-5：调整部分设置*

我们选择第二个语音 ID，即女声。在 ❶ 处，脚本获取文本转语音引擎中可用的语音对象，并将它们保存在一个名为 `voices` 的列表中。我们通过索引 `[1]` ❷ 选择列表 `voices` 中的第二个对象，该对象具有女声语音。`setProperty()` 函数接受两个参数：要设置的属性和要设置的值。我们将值设置为 `voices[voiceID].id`，以选择 Windows 系统中女声对象的 ID 值，即 `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech\Voices\Tokens\TTS_MS_EN-US_ZIRA_11.0`。如果你想切换到 Windows 系统中的男声，可以使用 `voices[0].id`。

这里我们将语速设置为每分钟 150 个单词 ❸。我们大多数人在日常生活中说话的速度大约是每分钟 125 个单词。要加快语速，请将其设置为大于 125 的数字；要减慢语速，请将其设置为小于 125 的数字。

我们将音量设置为 1.2 ❹，这比默认值 1 更响亮。你可以根据自己的偏好和扬声器情况，将其设置为高于或低于 1 的值。

在 ❺ 处，脚本使用调整后的属性将 `say()` 中的文本转换为语音。尝试使用不同的参数组合多次运行此脚本，直到找到最适合你的组合。你可以随时返回此脚本进行调整。

### 在 Mac 或 Linux 系统中自定义 `gTTS` 模块

根据 `gTTS` 文档（例如，参见 `https://buildmedia.readthedocs.org/media/pdf/gtts/latest/gtts.pdf`），你可以自定义 `gTTS` 模块的语速，但不能自定义音量或语音 ID。然而，`gTTS` 可以将文本转换为包括西班牙语、法语、德语等在内的大多数主要世界语言的语音，这是 `pyttsx3` 模块无法做到的。你将在**第 16 章**中使用 `gTTS` 的这一功能来构建语音翻译器。

此脚本将 `gTTS` 模块的默认语速更改为慢速。在 Spyder 中，输入以下代码并将其保存为章节文件夹中的 `gtts_slow.py`：

```python
import os

os.system('gtts-cli -nocheck --slow "hello, how are you?" | mpg123 -q -')
```

该脚本与你之前创建的 `test_gtts.py` 相同，只是添加了 `--slow` 选项。这会将语音输出变为比正常速度更慢。

如果你在 Mac 或 Linux 系统中运行此脚本，你会听到计算机以缓慢的语速说：“Hello, how are you?”。

由于语速的默认设置是 `slow=False`，而这正是我们想要的，因此我们不会自定义 `gTTS` 模块。

### 构建本地 `mysay` 模块

在**第 3 章**中，你将所有与语音识别相关的命令放入了一个名为 `mysr` 的本地模块中。这里你将做同样的事情，将所有与文本转语音相关的命令放入一个本地模块中。

#### 创建 `mysay`

你将创建一个本地模块 `mysay`，并将其保存在与任何使用文本转语音功能的脚本相同的文件夹中。这样，你可以节省主脚本的空间。如果你使用的是 Windows 系统，此模块已调整了在 `pyttsx3_adjust.py` 中设置的语速、音量和语音性别属性。如果你使用的是 Mac 或 Linux 系统，本地模块 `mysay` 将使用 `gTTS` 模块中的默认属性。你可以根据自己的偏好修改这些参数。

输入代码清单 4-6 中的代码，并将其保存为章节文件夹中的 `mysay.py`。

```python
## Import the platform module to identify your OS
import platform

## If you are using Windows, use pyttsx3 for text to speech
if platform.system() == "Windows":
    import pyttsx3
    try:
        engine = pyttsx3.init()
    except ImportError:
        pass
    except RuntimeError:
        pass
    voices = engine.getProperty('voices')
    engine.setProperty('voice', voices[1].id)
    engine.setProperty('rate', 150)
    engine.setProperty('volume', 1.2)

    def print_say(txt):
        print(txt)
        engine.say(txt)
        engine.runAndWait()

## If you are using Mac or Linux, use gtts for text to speech
if platform.system() == "Darwin" or platform.system() == "Linux":
    import os

    def print_say(texts):
        print(texts)
        texts=texts.replace('"','')
        texts=texts.replace("'","")
        os.system(f'gtts-cli --nocheck "{texts}" | mpg123 -q -')
```

*代码清单 4-6：构建模块*

你首先导入 `platform` 模块以识别你的操作系统 ❶。如果你使用的是 Windows ❷，则导入 `pyttsx3` 模块。在初始化文本转语音引擎时，你使用了异常处理 ❸，这样如果遇到 `ImportError` 或 `RuntimeError`，脚本将继续运行而不是崩溃。然后你定义了 `print_say()` ❹，它打印文本并将文本转换为语音。

如果你使用的是 Mac 或 Linux ❺，则导入 `os` 模块以使用 `gtts-cli` 工具在子 shell 中运行命令。然后你定义了一个不同的 `print_say()` 函数，它打印文本并将文本转换为语音。

> 注意：如果你使用的是 Windows 系统，模块 `mysay` 已调整了语速、音量和语音性别的属性。你可以根据自己的偏好修改这些参数。

#### 导入 `mysay`

准备好 `mysay` 后，你只需将模块导入到脚本中即可使用文本转语音功能。让我们重新审视脚本 `repeat_me.py`，并修改它以使用 `mysay` 模块。将以下内容保存为 `repeat_me1.py`：

```python
## Put mysr.py and mysay.py in the same folder as this script
from mysr import voice_to_text
from mysay import print_say

while True:
    print('Python is listening...')
    inp = voice_to_text()
    if inp == "stop listening":
        print_say(f'You just said {inp}; goodbye!')
        break
    else:
        print_say(f'You just said {inp}')
        continue
```

你首先从 `mysay` 导入 `print_say()` ❶。你还从第 3 章创建的 `mysr` 模块导入了 `voice_to_text()`。你使用 `voice_to_text()` 将你的语音命令转换为变量 `inp` ❷。当你想将文本转换为语音时，你在 ❸ 和 ❹ 处使用 `print_say()`。

运行脚本并对麦克风说话进行测试。我对脚本依次说了“Hello again”、“This one is using a text-to-speech module”和“Stop listening”。以下是输出：

```
Python is listening...
You just said **hello again**
Python is listening...
You just said **this one is using a text-to-speech module**
Python is listening...
You just said **stop listening; goodbye!**
```

> **自己动手试试**

运行 `repeat_me1.py`，并对麦克风说三个短语，让 Python 逐句重复。完成后，使用语音命令“I am done”退出脚本（你需要稍微修改一下脚本）。

### 构建语音控制计算器

你将使用你的文本转语音和语音解析技能来构建一个你可以通过语音命令操作的计算器。该计算器可以计算矩形的面积，并以人声告知你结果。

此脚本从你这里获取矩形的宽度和长度，并语音播报其面积。将代码清单 4-7 保存为章节文件夹中的 `area_hs.py`。

```python
## Put mysr.py and mysay.py in the same folder as this script
from mysr import voice_to_text
from mysay import print_say

## Ask the length of the rectangle
❶ print_say('What is the length of the rectangle?')
## Convert the voice input to a variable inp1
❷ inp1 = voice_to_text()
print_say(f'You just said {inp1}.')
## Ask the width of the rectangle
❸ print_say('What is the width of the rectangle?')
## Save the answer as inp2
❹ inp2 = voice_to_text()
print_say(f'You just said {inp2}.')
## Calculate the area
❺ area=float(inp1)*float(inp2)
## Print and speak the result
❻ print_say(f'The area of the rectangle is {area}.')
```

*代码清单 4-7：计算矩形的面积*

你首先从本地模块导入文本转语音和语音识别功能。脚本会询问矩形的长度①。对着麦克风说出一个数字，脚本随后将你的语音输入转换为文本，并将其保存为变量 `inp1` ②。接着，脚本会询问矩形的宽度③。当你回答时，脚本会将你的语音输入保存在变量 `inp2` ④中。

根据你的输入，脚本通过将你的语音输入转换为浮点数变量并相乘，来计算矩形的面积⑤。

脚本会将结果朗读出来，并将交互过程打印到屏幕上⑥。以下是与脚本的一次交互示例：

```
What is the length of the rectangle?
You just said 5.
What is the width of the rectangle?
You just said 3.
The area of the rectangle is 15.0.
```

一旦我告诉脚本矩形的长度是5，宽度是3，脚本就告诉我面积是15.0。

如果你说的不是数字，脚本将无法工作。最安全的做法是在回答中包含小数点（例如，“five point zero”），这样脚本就不会意外地将你的回答转换为字符串而不是数字类型。

> 自己动手试试

运行 `area_hs.py` 来计算一个长度为5.3、宽度为1.6的矩形的面积。

### 朗读文件

在本节中，你将学习如何将文件读入脚本，以便 Python 可以朗读文本。

清单4-8包含一篇你将使用的简短新闻文章：

```
Storm Dorian likely to strengthen into hurricane

Thomson Reuters
BY BRENDAN O'BRIEN Aug 25th 2019 3:49PM

Tropical Storm Dorian was likely to strengthen into a hurricane during the next two days as it churned westward in the Caribbean Sea, putting Puerto Rico, the Lesser Antilles and the Virgin Islands on alert, forecasters said on Sunday.
```

这场风暴位于巴巴多斯东南偏东方向465英里（750公里）处，以每小时14英里的速度向西移动，风速达到每小时40英里。美国国家飓风中心（NHC）在周日中午的公告中表示，预计它将在周一晚些时候或周二早些时候接近小安的列斯群岛中部。



“目前，它是一场热带风暴，我们预计当它接近时，强度会增强到接近或达到飓风级别，”NHC气象学家迈克尔·布伦南告诉路透社。

NHC表示，预计多里安将于周一转向西北偏西方向，并在周二晚上之前沿该路径继续移动。

截至周日下午，巴巴多斯处于热带风暴警告之下，而圣卢西亚、圣文森特和格林纳丁斯则处于热带风暴观察之下。

布伦南表示，NHC可能会在周日为向风群岛和背风群岛的部分地区发布额外的观察，并指出波多黎各、维尔京群岛和伊斯帕尼奥拉岛应密切关注多里安的进展。

“我们正接近飓风季节的高峰期，因此加勒比海地区以及美国南部、墨西哥湾和东海岸的每个人都需要保持警惕并关注这些系统，”布伦南说。当多里安经过波多黎各南部并接近伊斯帕尼奥拉岛时，其风力可能会减弱。NHC表示，许多加勒比海岛屿可能会迎来2到4英寸（5到10厘米）的降雨，但小安的列斯群岛的部分地区可能会迎来6英寸的降雨。

**清单4-8：文本文件的内容**

将这篇文章原封不动地包含在脚本中显然不方便，因此将其保存为名为`storm.txt`的文本文件（你可以与其他书籍资源一起下载`storm.txt`）。你可以先在章节文件夹中创建一个名为`files`的子文件夹，然后将`storm.txt`保存在该子文件夹中。

将清单4-9保存为`newsfile.py`，让Python朗读这篇新闻文章：

```
## Put mysay.py in the same folder as this script
from mysay import print_say
import pathlib

## Open the file, and read the content of the text file
❶ myfile = pathlib.Path.cwd() / 'files' / 'storm.txt'
with open(myfile,'r') as f:
    ❷ content=f.read()

## Let Python speak the text in the file
print_say(content)
```

**清单4-9：朗读文本文件**

你首先让脚本知道在哪里可以找到新闻文件❶。你使用`open()`从子文件夹`files`中访问`storm.txt`。然后，你使用`read()`将文件内容读入名为`content`的字符串变量❷。最后，脚本以人声朗读文件内容。很简单！

如果你将`storm.txt`保存在与前面脚本相同的文件夹中，则无需指定文件路径。当未指定路径时，Python会自动在脚本所在的文件夹中查找。

> **自己动手试试**

选择一篇在线新闻文章，并将其保存为计算机上的`mynews.txt`。修改`newsfile.py`，使脚本以人声朗读这篇新闻文章。

### 总结

在本章中，你学习了如何安装文本转语音模块以使Python说话。你将关键的文本转语音功能移入模块`mysr`中，以便导入到脚本中。

你还学习了如何让Python重复你所说的话。你将新技能应用于一个实际应用：使用语音输入让Python计算矩形的面积，并以人声告诉你答案。

既然你知道了如何让Python说话和倾听，在第5章中，你将学习如何将这两个功能应用于几个有趣的现实世界应用。

### 章末练习

1. 如果你使用的是Windows，请在`pyttsx3_adjust.py`中按如下方式修改代码：

   A. 声音是男声。

   B. 语速为每分钟160个单词。

   C. 音量为0.8。

2. 修改脚本`area_hs.py`，以便在你说出三角形的高度和底边长度时，计算三角形的面积。

## 5

### 语音应用

既然你知道了如何让Python说话和倾听，我们将创建几个利用这些技能的现实世界应用。

但在此之前，你将创建一个本地包。由于你将在本书的每一章中使用`mysr`和`mysay`本地模块，你将创建一个Python包来包含所有本地模块。这样，你就不需要将这些模块复制粘贴到各个章节的文件夹中。这也有助于保持整本书代码的一致性。你将在此过程中学习Python包的工作原理以及如何自己创建一个。

在第一个应用中，你将构建一个猜数字游戏，它接受语音命令并以人声与你对话。

然后，你将学习如何解析文本以从美国国家公共电台（NPR）提取新闻摘要，并让Python为你朗读。你还将构建一个脚本，根据你的语音查询从维基百科提取信息并朗读答案。

最后，你将学习如何用语音遍历文件夹中的文件，目标是构建你自己的Alexa。你将能够对脚本说：“Python，播放赛琳娜·戈麦斯的歌”，然后你计算机上保存的赛琳娜·戈麦斯的歌曲就会开始播放。

像往常一样，你可以从`https://www.nostarch.com/makepythontalk/`下载所有脚本的代码。在开始之前，请为本章设置文件夹`/mpt/ch05/`。

#### 新技能

- 了解Python包的工作原理

- 创建你自己的本地Python包

- 解析新闻网站的源代码以提取新闻摘要

- 从维基百科提取你查询的答案并将其转换为语音

- 使用`os`模块遍历计算机文件夹中的文件

### 创建你自己的本地Python包

在第3章中，你构建了一个名为`mysr`的本地模块，用于包含所有与语音识别相关的代码。每当你需要使用语音识别功能时，你从该模块导入`voice_to_text()`。类似地，你在第4章中构建了一个名为`mysay`的本地模块，用于包含所有与文本转语音相关的代码。每当你使用文本转语音功能时，你从该模块导入`print_say()`。

你将在本章和本书的其他章节中使用这两个自制的本地模块。为了使这些模块工作，你需要将模块文件（即`mysr.py`和`mysay.py`）放在与使用这两个模块的脚本相同的目录中。这意味着你可能不得不将这些文件复制粘贴到本书几乎每一章的目录中。你可能会想：有没有更有效的方法？

答案是肯定的，这就是Python包的用途。

接下来，你将首先了解什么是Python包以及它的工作原理。然后，你将学习如何创建你自己的本地包。最后，你将使用一个Python脚本来测试和导入你的包。

### 什么是Python包？

许多人认为Python模块和Python包是一样的。它们不是。

Python*模块*是一个带有`.py`扩展名的单个文件。相比之下，Python*包*是包含在单个目录中的Python模块的集合。该目录必须有一个名为`__init__.py`的文件，以区别于恰好包含`.py`扩展名文件的目录。

我将逐步指导你创建本地包的过程。

### 创建你自己的 Python 包

要创建一个本地 Python 包，你需要为其创建一个单独的目录，并将所有相关文件放入其中。在本节中，你将创建一个本地包，用于包含我们的语音识别和文本转语音模块文件——即`mysr.py`和`mysay.py`。

### 创建包目录

首先，你需要为包创建一个目录。

在本书中，你为每一章使用一个单独的目录。例如，本章中所有的 Python 脚本和相关文件都放在目录`/mpt/ch05/`中。由于你正在创建一个用于本书所有章节的包，你将创建一个与所有章节平行的目录。具体来说，你将使用目录`/mpt/mptpkg/`，其中`mptpkg`是包名。图 5-1 中的图表说明了该包相对于本书各章的位置。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_22_0.png)

如你所见，包目录与各章目录是平行的，它们都包含在本书的目录`/mpt`中，就像《Make Python Talk》一样。

### 为你的包创建必要的文件

接下来，你需要在包中创建并放置必要的文件。

首先，将你在第 3 章和第 4 章创建的两个模块`mysr.py`和`mysay.py`复制并粘贴到包目录`/mpt/mptpkg/`中。不要对这两个文件进行任何更改。

然后将以下脚本`__init__.py`保存到包目录`/mpt/mptpkg/`（或者你可以从本书资源中下载）：

```
from .mysr import voice_to_text
from .mysay import print_say
```

这个文件的目的有两个：它导入了`voice_to_text()`和`print_say()`，这样你就可以在包级别使用这些函数；它还告诉 Python 该目录是一个包，而不是一个碰巧包含 Python 脚本的文件夹。

最后，将以下脚本`setup.py`保存到本书目录`/mpt`，即包目录`/mpt/mptpkg/`的上一级。该脚本也可在本书资源中找到。

```
from setuptools import setup
setup(name='mptpkg',
version='0.1',
description='Install local package for Make Python Talk',
url='to be determined',
author='Mark Liu',
author_email='mark.liu@uky.edu',
license='to be determined',
packages=['mptpkg'],
zip_safe=False)
```

该文件提供了关于包的信息，例如包名、作者、版本、描述等。

接下来，你将学习如何在你的计算机上安装这个本地包。

### 安装你的包

由于你将在本书后续部分修改本地包并为其添加更多功能，最好以可编辑模式安装该包。

打开你的 Anaconda 提示符（Windows）或终端（Mac 或 Linux），并激活本书的虚拟环境`chatting`。运行以下命令：

```
pip install -e /path-to-mpt
```

将`path-to-mpt`替换为`/mpt`的实际目录路径。例如，在我运行 Windows 操作系统的办公电脑上，本书目录`/mpt`是`C:\mpt`，因此我使用此命令安装了本地包：

```
pip install -e C:\mpt
```

在我的 Linux 机器上，`/mpt`目录的路径是`/home/mark/Desktop/mpt`，因此我使用此命令安装了本地包：

```
pip install -e /home/mark/Desktop/mpt
```

`-e`选项告诉 Python 以可编辑模式安装包，这样你就可以在需要时随时修改包。

至此，本地包已安装在你的计算机上。

### 测试你的包

既然你已经安装了自制的本地包，你将学习如何导入它。

你将编写一个 Python 脚本来测试你刚刚创建的包。

让我们回顾一下**第 4 章**中的脚本`repeat_me1.py`。在你的 Spyder 编辑器中输入以下代码行，并将其保存为`repeat_me2.py`，放在你的**第 5 章**目录`/mpt/ch05/`中：

```
## Import functions from the local package mptpkg
from mptpkg import voice_to_text
from mptpkg import print_say

while True:
    print('Python is listening...')
    inp = voice_to_text()
    if inp == "stop listening":
        print_say(f'you just said {inp}, Goodbye!')
        break
    else:
        print_say(f'you just said {inp}')
        continue
```

首先，直接从`mptpkg`包导入函数`voice_to_text()`和`print_say()`。回想一下，在脚本`__init__.py`中，你已经将这两个函数从模块`.mysr`和`.mysay`导入到了包中。因此，你可以直接从包中导入这两个函数。

脚本的其余部分与`repeat_me1.py`中的相同。它会重复你所说的话。如果你说“停止监听”，脚本就会停止。

以下是与`repeat_me2.py`的交互，我的语音输入以粗体显示：

```
Python is listening...
you just said **how are you**
Python is listening...
you just said **I am testing a python package**
Python is listening...
you just said **stop listening, Goodbye!**
```

如你所见，脚本运行正常，这意味着你已成功从本地包中导入了函数。

### 关于 Python 包的更多信息

在继续之前，我想提几件关于 Python 包的事情。

首先，你可以在你的包中添加更多模块。在本书的后续部分，你将向我们现有的本地包`mptpkg`中添加更多模块。你将为整本书只使用一个本地包。这将减少目录数量，并帮助我们组织文件。

其次，如果你有一个有趣的包想要与世界其他地方分享，你可以轻松做到。所涉及的原则与你刚才所做的相同。你需要添加一些额外的文件，例如许可证、README 文件等。有关如何分发你的 Python 包的教程，请参阅例如 Python Packaging Authority 网站`https://packaging.python.org/tutorials/packaging-projects/`。

### 交互式猜数字游戏

*猜数字*是一个流行的游戏，其中一个玩家写下一个数字，并要求另一个玩家在有限的尝试次数内猜出它。每次猜测后，第一个玩家会告诉猜测是正确、太高还是太低（在脚本中，我们使用“太高”、“正确”或“太小”，以避免语音识别模块生成的文本输出中的歧义；稍后会详细介绍）。

这个游戏有各种版本，可以在网上和书中找到，我们将看看我们自己的版本，猜一个一到九之间的数字。启动一个新脚本并将其保存为`guess_hs.py`；`hs`代表*hear and say*。

由于脚本相对较长，我将把它分成三个部分并逐一解释。清单 5-1 给出了第一部分。

```
import time
import sys

## Import functions from the local package mptpkg
from mptpkg import voice_to_text
from mptpkg import print_say

## Print and announce the rules of the game in a human voice
print_say('''Think of an integer,
    bigger or equal to 1 but smaller or equal to 9,
    and write it on a piece of paper''')
print_say("You have 5 seconds to write your number down")
## wait for five seconds for you to write down the number
time.sleep(5)
print_say('''Now let's start. I will guess a number and you can say:
    too high, that is right, or too small''')
## the script asks in a human voice whether the number is 5
print_say ("Is it 5?")
## the script is trying get your response and save it as re1
## your response has to be 'too high', 'that is right', or 'too small'
while True:
    re1=voice_to_text()
    print_say (f"You said {re1}")
    if re1 in ("too high", "that is right", "too small"):
        break
## if you say "that is right", game over
if re1=="that is right":
    print_say("Yay, lucky me!")
    sys.exit
--snip--
```

**清单 5-1：猜数字游戏的第一部分**

我们通过导入所需的模块来开始脚本❶。我们导入`time`模块，以便我们可以将脚本暂停一段时间。我们还导入`sys`模块，以便在脚本完成时退出。

如前一节所述，我们从本地包`mptpkg`导入`voice_to_text()`和`print_say()`，以打印并朗读文本消息。

脚本随后会朗读并打印出游戏规则❷。由于说明文字跨越多行，我们将其放在三引号中以提高可读性。

> **注意** *当您有多行文本需要打印或转换为语音时，请使用三引号；例如：*

```python
print(''' Line 1 text,
        line 2 text,
        line 3 text''')
```

脚本会宣布您有五秒钟时间写下数字❸，然后使用`sleep()`暂停五秒❹，以便您有时间写下数字。

脚本随后开始猜测；它会用语音询问数字是否为五❺。在❻处，我们启动一个无限循环来接收您的语音输入。当您对着麦克风说话时，计算机将您的语音输入转换为名为`re1`的文本字符串变量。脚本会将您说的话重复一遍❼。您的回答需要是以下三个短语之一：“太高”、“正确”或“太小”。如果不是，脚本会持续询问您的回答，直到匹配其中一个短语❽。这给了您在脚本进入下一步之前做出正确回答的机会。

如果您的回答是“正确”❾，计算机将说“耶，我真幸运！”❿并退出脚本。接下来我们将处理回答为“太高”的情况。清单5-2展示了`guess_hs.py`程序的中间部分。



## 处理“太高”的回应

```python
--snip--
## 如果你说“太高”，计算机继续猜测
❶ elif re1=="too high":
    # 计算机在第二轮猜测3
    ❷ print_say("Is it 3?")
    # 计算机正在尝试获取您对第二次猜测的回应
    while True:
        ❸ re2=voice_to_text()
        print_say (f"You said {re2}")
        if re2 in ("too high", "that is right", "too small"):
            break
    # 如果第二次猜测正确，游戏结束
    ❹ if re2=="that is right":
        print_say ("Yay, lucky me!")
        sys.exit
    # 如果第二次猜测太小，计算机知道答案是4
    ❺ elif re2=="too small":
        print_say ("Yay, it is 4!")
        sys.exit
    # 如果第二次猜测太高，计算机进行第三次猜测
    ❻ elif re2=="too high":
        # 第三次猜测是1
        ❼ print_say ("Is it 1?")
        # 计算机正在获取您对第三次猜测的回应
        while True:
            ❽ re3=voice_to_text()
            print_say (f"You said {re3}")
            if re3 in ("too high", "that is right", "too small"):
                break
        # 如果第三次猜测太小，计算机知道答案是2
        if re3=="too small":
            print_say ("It is 2!")
            sys.exit
        # 如果第三次猜测正确，游戏结束
        elif re3=="that is right":
            print_say ("Yay, lucky me!")
            sys.exit
```

清单5-2：“太高”的行为

如果您的回答是“太高”❶，计算机将继续猜测，这次猜一个更小的数字。计算机的第二次猜测将是三❷，因为猜三可以减少计算机找出答案所需的尝试次数。脚本将检测并捕获您对第二次猜测的回应❸。

以下是您对第二次猜测的回应选项：如果是“正确”❹，计算机将说“耶，我真幸运！”并退出脚本。如果是“太小”❺，计算机将知道数字是四并说出来。如果是“太高”❻，计算机将进行第三次猜测，猜一❼。

在❽处，计算机捕获您对第三次猜测的回应。如果您的回应是“太小”❾，计算机将知道数字是二。如果您的回应是“正确”❿，计算机将说“耶，我真幸运！”并退出。

现在让我们看看 `guess_hs.py` 处理对第一次猜测回答“太小”的最后一部分。清单5-3展示了代码。

```python
--snip--
## 如果你说“太小”，计算机继续猜测
elif re1=="too small":
    # 计算机在第二轮猜测7
    print_say ("Is it 7?")
    # 计算机正在尝试获取您对第二次猜测的回应
    while True:
        re2=voice_to_text()
        print_say (f"You said {re2}")
        if re2 in ("too high", "that is right", "too small"):
            break
    # 如果第二次猜测正确，游戏结束
    if re2=="that is right":
        print_say ("Yay, lucky me!")
        sys.exit
    # 如果第二次猜测太高，计算机知道答案是6
    elif re2=="too high":
        print_say ("Yay, it is 6!")
        sys.exit
    # 如果第二次猜测太小，计算机进行第三次猜测
    elif re2=="too small":
        # 第三次猜测是8
        print_say ("Is it 8?")
        while True:
            re3=voice_to_text ()
            print_say (f"You said {re3}")
            if re3 in ("too high", "that is right", "too small"):
                break
        # 如果第三次猜测太小，计算机知道答案是9
        if re3=="too small":
            print_say ("It is 9!")
            sys.exit
        # 如果第三次猜测正确，游戏结束
        elif re3=="that is right":
            print_say ("Yay, lucky me!")
            sys.exit
```

清单5-3：“太小”的行为

脚本的最后一部分与中间部分类似。如果您告诉计算机第一次猜测的五是“太小”①，计算机将给您第二次猜测七②。脚本随后将捕获您对第二次猜测的回应③。

如果您回应“正确”④，计算机将说“耶，我真幸运！”并退出脚本。如果您说“太高”⑤，计算机将知道数字是六。如果您的回应是“太小”⑥，计算机将进行第三次猜测，猜八⑦。

然后计算机捕获您对第三次猜测的回应⑧。如果您的回应是“太小”⑨，计算机将知道数字是九。如果您的回应是“正确”⑩，计算机将说“耶，我真幸运！”并退出脚本。

如果您在相当安静的环境中拥有良好的网络连接，您可以与计算机进行近乎完美的通信。网络连接很重要，因为我们使用 Google Web Speech API 将语音输入转换为文本。`SpeechRecognition` 模块有一个名为 `recognize_sphinx()` 的离线方法，但它错误很多，所以我们使用在线方法。

以下是我的数字为8时脚本的文本输出（我的语音输入为粗体）：

```
Please think of an integer,
bigger or equal to 1 but smaller or equal to 9,
and write on a piece of paper
You have 5 seconds to write it down
Now let's start. I will guess a number and you can say:
too high, that is right, or too small
Is it 5?
You said **too small**
Is it 7?
You said **too small**
Is it 8?
You said **that is right**
Yay, lucky me!
```

脚本完美理解了我说的每一个字。当然，这部分是因为我选择了特定的词语以避免歧义（用“太高”而不是“太大”，用“太小”而不是“太低”）。

在构建您自己的项目时，您需要使用避免歧义的特定词语，以使您的语音命令对 Python 脚本更易于理解。由于每个语音命令通常很短，脚本可能难以将您的语音输入置于上下文中并返回正确的词语。例如，当您对着麦克风说“太大”时，脚本可能返回“two large”，这是一个有意义的短语。这就是为什么在 `guess_hs.py` 中使用“太高”而不是“太大”。

同样，当我说“太低”时，脚本有时会返回“tulo”。当我使用“太小”时，就没有歧义了。

当您构建自己的应用程序时，使用独特的语音命令或将词语置于上下文中，可以帮助避免歧义。

> **动手试试**

运行 `guess_hs.py` 并玩几轮。看看 Python 是否能在每次回应中第一次就理解您。

## 语音新闻播报

在这个项目中，我们将抓取 NPR 新闻网站以收集最新的新闻摘要，并让 Python 大声朗读出来。这个项目分为两个脚本：一个用于抓取和整理新闻，另一个用于处理语音识别和文本转语音功能。让我们从网页抓取开始。

### 抓取新闻摘要

首先，我们需要从新闻网站抓取信息，并将其整理成清晰易读的格式。

不同的新闻网站安排新闻的方式不同，因此抓取方法通常略有不同。您可以参考第6章了解网页抓取的基础知识。如果您有兴趣抓取其他新闻网站，您需要根据网站的特点调整此代码。让我们先看看网站和相应的源代码。

我们感兴趣的新闻位于 NPR 新闻网站的首页，如图5-2所示。

该页面的一个便捷功能是简短的新闻摘要。如您所见，首页列出了最新新闻，每篇新闻都有简短的摘要。

您想要提取每篇新闻的标题和导语并打印出来。为此，您需要在 HTML 程序中定位相应的标签。

### 添加文本转语音功能

下一步是让文本转语音模块将新闻摘要转换为语音。将代码清单5-7添加到一个新文件中，并将其保存为`news_hs.py`。

```python
## import needed modules
import requests
import bs4
import sys

## Import functions from the local package mptpkg
from mptpkg import voice_to_text
from mptpkg import print_say

## define the news_teaser() function
def news_teaser():
    --snip--
    print_say(f'News Summary {news_index}')
    h2tag = div_tag.find('h2', class_="title")
    print_say(h2tag.text)
    ptag = div_tag.find('p', class_="teaser")
    print_say(ptag.text)
    --snip--

## print and ask you if you like to hear the news summary
print_say("Would you like to hear the NPR news summary?")
## capture your voice command
inp=voice_to_text().lower()
## if you answer yes, activate the newscast
if inp=="yes":
    news_teaser()
## otherwise, exit the script
else:
    sys.exit
```

代码清单5-7：用于语音激活新闻播报的Python代码

我们首先导入常规模块，并从自制的`mptpkg`包中导入`voice_to_text()`和`print_say()`。然后我们定义一个名为`news_teaser()`的函数，它实现了`news.py`的所有功能。唯一的区别是，它不仅仅是打印出新闻索引、标题和摘要，而是同时打印并朗读它们。接着，我们设置脚本询问：“您想收听NPR新闻摘要吗？”`voice_to_text()`函数会捕获您的语音响应，并将其转换为全小写字母的字符串变量。如果您回答“是”，Python将开始播报新闻。如果您回答“是”以外的任何内容，脚本将退出。

> 试一试

> 运行`news_hs.py`并收听来自NPR的新闻。为了节省时间，您可以修改程序，使其只播报前五条新闻摘要，而不是十条。

## 语音控制的维基百科

在本节中，我们将构建一个会说话的维基百科。与新闻播报器项目一样，我们解析HTML文件以获取所需信息。对于维基百科模块，我们将使用`wikipedia`模块来检索信息。之后，我们将让脚本理解您提出的问题，检索答案，并将其大声朗读出来。

### 访问维基百科

Python 有一个 `wikipedia` 模块，它能完成深入挖掘你感兴趣主题的工作，这样我们就不必自己编写那部分代码了。该模块不在 Python 标准库或 Anaconda 导航器中。你应该使用 pip 来安装它。打开 Anaconda 命令提示符（在 Windows 中）或终端（在 Mac 或 Linux 中），并运行以下命令：

```
pip install wikipedia
```

接下来，将以下脚本作为 `wiki.py` 运行：

```
import wikipedia

❶ my_query=input("What do you want to know?\n")
❷ answer=wikipedia.summary(my_query)
❸ print(answer)
```

脚本运行后，在右下角面板的 IPython 控制台中，输入你想了解的主题名称 ❶。脚本会将你的查询保存为变量 `my_query`。`summary()` 函数将生成你问题的摘要答案 ❷。在 ❸ 处，脚本打印出维基百科的答案。

我输入了 U.S. China trade war 并得到了以下结果：

```
What do you want to know?
U.S. China trade war
China and the United States have been engaged in a trade war through increasing tariffs and other measures since 2018. Hong Kong economics professor Lawrence J. Lau argues that a major cause is the growing battle between China and the U.S. for global economic and technological dominance. He argues, "It is also a reflection of the rise of populism, isolationism, nationalism and protectionism almost everywhere in the world, including in the US."
```

这个答案相对较短。维基百科上的大多数搜索结果会更长。如果你想限制响应的长度，比如前 200 个字符，你可以在第 ❸ 行的 `answer` 后面输入 `[0:200]`。

### 添加语音识别和文本转语音

我们现在将语音识别和文本转语音功能添加到脚本中。将清单 5-8 输入为 `wiki_hs.py`。

```
import wikipedia

## Import functions from the local package mptpkg
from mptpkg import voice_to_text
from mptpkg import print_say

## ask what you want to know
print_say ("What do you want to know?")
## capture your voice input
my_query =voice_to_text()
print_say (f"you said {my_query}")
## obtain answer from Wikipedia
ans=wikipedia.summary(my_query)
## say the answer in a human voice
print_say (ans[0:200])
```

清单 5-8：用于语音控制的维基百科对话 Python 代码

一旦你启动脚本，一个声音会问：“你想知道什么？” ❶。在 ❷ 处，脚本调用 `voice_to_text()` 将你的语音输入转换为文本。在 ❸ 处，脚本从维基百科检索你问题的答案，并将其保存为字符串变量 `ans`，然后将其转换为人类语音 ❹。

运行脚本后，如果你对着麦克风说“US federal reserve bank”，你将得到以下结果：

> What do you want to know?

you said **U.S. federal reserve bank**

The Federal Reserve System (also known as the Federal Reserve or simply the Fed) is the central banking system of the United States of America. It was created on December 23, 1913, with the enactment

我在变量 `ans` 后面添加了 `[0:200]` 字符限制，因此只有结果的前 200 个字符被打印和朗读。

就这样，你就拥有了自己的语音控制维基百科！尽情提问吧！

> **动手试试**

> 运行 `wiki_hs.py`，并向维基百科询问你现在居住的城市（如果城市不在维基百科中，则询问州）。看看输出是什么样的。

## 语音激活音乐播放器

在这里，你将学习如何让 Python 仅通过像“Python, play Selena Gomez”这样的短语请求，就播放特定艺术家或流派的音乐。你将说出你想听的艺术家的名字，脚本会将其作为关键词接收，然后在特定文件夹中搜索这些关键词。为此，你需要能够遍历文件和文件夹。

### 遍历文件夹中的文件

假设你的项目文件夹中有一个子文件夹 `chat`。如果你想列出子文件夹中的所有文件，可以使用这个 `traverse.py` 程序：

```
import os

with os.scandir("./chat") as files:
    for file in files:
        print(file.name)
```

第 ① 行导入 `os` 模块。该模块使脚本能够访问依赖于操作系统的功能，例如访问文件夹中的所有文件。



第 ② 行将子文件夹 `chat` 中的所有文件放入一个名为 `files` 的列表中。第 ③ 行遍历列表中的所有项目，第 ④ 行打印出每个项目的名称。

我在我的计算机上运行前面的脚本后，输出如下：

```
book.xlsx
desk.pdf
storm.txt
graduation.pptx
--snip--
HilaryDuffSparks.mp3
country
classic
lessons.docx
SelenaGomezWolves.mp3
TheHeartWantsWhatItWantsSelenaGomez.mp3
```

如你所见，我们可以遍历文件夹中的所有文件和子文件夹，并打印出它们的名称。文件名包括文件扩展名。子文件夹名称后没有扩展名。例如，我在 `chat` 文件夹中有两个文件夹，`country` 和 `classic`。因此，你在前面的输出中看到了 `country` 和 `classic`。

接下来，你将使用此功能选择要播放的歌曲。

## Python, Play Selena Gomez

以下脚本 `play_selena_gomez.py` 可以根据你告诉它的任何人（例如 Selena Gomez）挑选一首歌曲并播放。要么将你的歌曲保存在子文件夹 `chat` 中，要么将文件路径替换为你计算机上保存音乐的某个位置的路径。代码在清单 5-9 中。

```
## import the required modules
import os
import random
from pygame import mixer

## Import functions from the local package mtpkg
from mtpkg import voice_to_text
from mtpkg import print_say

## start an infinite loop to take your voice commands
while True:
    print_say ("how may I help you?")
    inp=voice_to_text()
    print_say (f"you just said {inp}")
    # stop the script if you say 'stop listening'
    if inp=="stop listening":
        print_say ("Goodbye! ")
        break
    # if 'play' is in voice command, music mode is activated
    elif "play" in inp:
        # remove the word play from voice command
        inp=inp.replace('play ','')
        # separate first and last names
        names=inp.split()
        # extract the first name
        firstname=names[0]
        # extract the last name
        if len(names)>1:
            lastname=names[1]
        # if no last name, use the first name as last name;
        else:
            lastname=firstname
        # create a list to contain songs
        mysongs=[]
        # if either first name or last name in the file name, put in list
        with os.scandir("./chat") as files:
            for file in files:
                if (firstname in file.name or lastname in file.name) \
                and "mp3" in file.name:
                    mysongs.append(file.name)
        # randomly select one from the list and play
        mysong=random.choice(mysongs)
        print_say (f"play the song {mysong} for you")
        mixer.init()
        mixer.music.load(f'./chat/{mysong}')
        mixer.music.play()
        break
```

清单 5-9：用于语音激活计算机上艺术家歌曲的 Python 代码

我们首先导入所需的模块。特别是，我们导入 `os` 模块来遍历文件，导入 `random` 模块来从程序将构建的列表中随机选择一首歌曲。我们使用 `pygame` 模块中的 `mixer()` 来播放音乐文件。

然后我们启动一个无限循环 ❶，使程序进入待机模式以等待你的语音命令 ❷。如果程序在你的语音命令中检测到单词 `play`，则激活音乐模式 ❸。然后我们将单词 `play` 及其后面的空格替换为空字符串 ❹，这样你的命令“Play Selena Gomez”就变成了 Selena Gomez。第 ⑤ 行将名字和姓氏分开。对于仅以名字闻名的艺术家（如 Madonna、Prince 或 Cher），我们将他们的名字作为占位符放在变量 `lastname` 中。

然后我们遍历子文件夹 `chat` 中的所有文件。如果文件具有 `mp3` 扩展名并且包含名字或姓氏 ⑥，它将被添加到列表 `mysongs` 中。我们使用 `random` 模块中的 `choice()` 从列表 `mysongs` 中随机选择一首歌曲 ⑦，并使用 `mixer.music.load()` 加载它 ⑧。之后，我们使用 `mixer.music.play()` 播放它。

因此，一旦你对程序说“Play Selena Gomez”，子文件夹 `chat` 中的两首歌曲之一，`SelenaGomezWolves.mp3` 或 `TheHeartWantsWhatItWantsSelenaGomez.mp3`，就会开始播放。

> 注意 我们在本书中使用 `pygame` 模块来播放音乐文件。根据你使用的操作系统，其他模块也可以在 Python 中播放音乐文件，例如 `playsound` 或 `vlc`。或者，你可以使用 `os.system()` 在计算机的默认音乐播放器中打开音乐文件，如第 4 章所述。

> 动手试试

> 保存几首你最喜欢的艺术家的歌曲，确保文件名包含艺术家的名字和姓氏。然后运行 `play_selena_gomez.py`，这样当你说“Python, play Firstname Lastname”时，其中一首歌曲就会开始播放。

## Python, Play a Country Song

我们现在要做的类似于与程序 `play_selena_gomez.py` 交互，但在这里你将学习如何使用 `os` 模块访问不同的子文件夹，以及播放音乐文件的不同方式。

假设你已按不同流派保存了歌曲。你将所有古典音乐文件放在子文件夹 `classic` 中，所有乡村音乐文件放在文件夹 `country` 中，依此类推。你将这些子文件夹放在你刚刚创建的文件夹 `chat` 中。

我们想编写一个程序，当你对程序说“Python, play a country song”时，程序会从文件夹 `country` 中随机选择一首歌曲并播放。输入清单 5-10 中的代码并将其保存为 `play_genre.py`。

```
## import needed modules
import os
import random
from pygame import mixer

## Import functions from the local package mtpkg
from mtpkg import voice_to_text
from mtpkg import print_say
```

**让Python开口说话（抢先体验版）** © 2021 Mark Liu

```python
while True:
    print_say("how may I help you?")
    inp = voice_to_text().lower()
    print_say(f'you just said {inp}')
    if inp == "stop listening":
        print_say('Goodbye!')
        break
    elif "play a" in inp and "song" in inp:
        # remove 'play a' and 'song' so that only the genre name is left
        ❶ inp = inp.replace('play a', '')
        ❷ inp = inp.replace(' song', '')

        # go to the genre folder and randomly selects a song
        ❸ with os.scandir(f"./chat/{inp}") as entries:
            mysongs = [entry.name for entry in entries]
        # use pygame mixer to play the song
        ❹ mysong = random.choice(mysongs)
        print_say(f"play the song {mysong} for you")
        mixer.init()
        mixer.music.load(f"./chat/{inp}/{mysong}")
        mixer.music.play()
        break
```

代码清单 5-10：通过语音按流派播放歌曲的Python代码

Python会检查语音命令中是否包含 `play a` 和 `song` 这两个词，如果找到，就会激活音乐模式。然后，程序会将 `play a` ❶和 `song` ❷以及它们后面的空格替换为空字符串，只留下流派名称——本例中是 `country`。程序会将这个流派名称用作要查找的文件夹：本例中是 `./chat/country` ❸。最后，程序会从该文件夹中随机选择一首歌曲 ❹ 并播放。

请注意，我们在程序中使用 `voice_to_text()` 后调用了 `lower()`，这样语音命令就全部是小写了。我们这样做是因为程序有时会将语音命令转换为“Play A Country Song”。这样可以避免因大小写不匹配而导致的问题。另一方面，路径和文件名不区分大小写，所以即使你的路径或文件名中有大写字母，也不会出现不匹配的情况。

> 动手试试

将你的音乐整理成不同的类别。在你创建的 `chat` 文件夹下的 `classic` 子文件夹中保存几首歌曲。如果你说“Play a classic song”，看看文件夹中的一首歌曲是否会开始播放。

36 第5章

## 总结

在本章中，你首先学习了如何创建一个Python包来包含本地的文本转语音和语音识别模块。之后，你构建了几个能够理解语音命令、做出反应并说话的实际应用。

你创建了一个语音控制的、会说话的猜数字游戏。在游戏中，你选择一个1到9之间的数字，并与程序互动让它来猜。然后，你学习了如何解析文本以从NPR网站提取新闻摘要，并添加了语音识别和文本转语音功能，制作了一个语音控制的新闻播报程序。

你学习了如何使用 `wikipedia` 模块来获取你查询问题的答案。

你使用 `os` 模块遍历了计算机上一个文件夹中的文件，然后创建了一个当你要求时能播放特定流派或艺术家的程序。

既然你知道了如何让Python说话和倾听，你将在本书的其余部分将这两个功能应用于许多其他有趣的场景，这样你就可以仅通过语音与计算机进行交互。

## 章节练习

1.  修改 `guess_hs.py`，使程序的第三次猜测是2而不是1。

2.  修改 `wiki.py`，使其打印出维基百科结果的前300个字符。

3.  修改 `play_genre.py`，使程序使用 `os` 模块和你计算机上的默认音乐播放器来播放音乐，而不是使用 `pygame` 模块。

4.  假设你计算机上的音乐文件不是MP3格式，而是WAV格式。你如何修改 `play_selena_gomez.py`，使程序仍然能工作？

# 6

## 抓取播客、广播和视频

在本章中，你将在[第5章](https://www.nostarch.com/makepythontalk/)的网络抓取基础知识上继续学习。你将运用这些技能来语音激活不同网站上的播客、直播广播和视频。

你还将学习超文本标记语言（HTML）的工作原理，以及各种类型的HTML标签如何构建网页。你将学习如何使用Python的Beautiful Soup库来解析HTML文件并提取信息。

掌握了所有这些技能后，你将构建三个应用程序来完成以下任务：

-   解析在线播客的源文件，定位MP3文件并播放播客。

-   使用语音控制播放在线直播广播。

-   播放在线视频，例如NBC的*莱斯特·霍尔特晚间新闻*。

在开始之前，请为本章设置文件夹 `/mpt/ch06/`。和往常一样，你可以从[https://www.nostarch.com/makepythontalk/](https://www.nostarch.com/makepythontalk/)下载所有脚本的代码。

**让Python开口说话（抢先体验版）** © 2021 Mark Liu

### 新技能

-   解析HTML文件并从中提取信息

-   使用 `pygame` 模块在音频文件播放时暂停或停止

-   使用 `selenium` 模块控制网站、在线视频和直播电视

-   访问在线广播电台

-   了解各种HTML标签的工作原理

## 网络抓取入门

Beautiful Soup库旨在从网站中提取信息。我们将在本书中经常使用它，就像许多Python程序员在现实世界中所做的那样。

我将首先讨论HTML标记的基础知识，以及不同类型的标签如何构成网站上的各种区块。然后，你将学习如何使用Beautiful Soup库通过解析网站的源代码来提取信息。

## 什么是HTML？

正如本章开头所述，*HTML*代表*超文本标记语言*，这是一种告诉浏览器如何构建和显示网页内容的编程语言。HTML使用各种类型的标签来构建网页的结构。

## HTML标签剖析

表6-1列出了一些常用的标签及其主要功能。

表6-1：常用HTML标签

| 标签名 | 描述 |
| --- | --- |
| `<html>` | HTML文档的根级标签。它封装了所有其他HTML标签。 |
| `<head>` | HTML文档的头部部分，包含关于页面的元数据。 |
| `<title>` | 指定网页的标题，显示在浏览器的标签页上。 |
| `<body>` | 包含HTML文档的主体。所有显示的内容都将位于 `<body>` 标签内。 |
| `<h1>` | 一级标题；例如，新闻文章的标题。 |
| `<p>` | 网页内容中的一个段落。 |
| `<div>` | 用于容纳其他页面元素的容器，将HTML文档划分为不同的部分。 |
| `<a>` | 用于将一个页面链接到另一个页面的超链接。 |
| `<li>` | 定义一个列表项。 |

40 第6章

所有标签都以 `< >` 开始，以 `</ >` 结束，这样浏览器才能识别出独立的标签。例如，段落标签以 `<p>` 开始，以 `</p>` 结束。

> 所有HTML标签及其用途的完整列表可以在 https://html.spec.whatwg.org/multipage/ 找到。

让我们用 `<a>` 来说明HTML标签的组成部分。这是一个使用 `<a>` 标签创建超链接的示例：

```html
<a class="suprablue" href="http://libraries.uky.edu">Libraries</a>
```

这个超链接在开始标签中有可选属性：`<a class="suprablue" href="http://libraries.uky.edu">`。`class` 属性告诉浏览器在层叠样式表（CSS）中使用哪种样式，其中类名 `suprablue` 是预定义的（你将在下一节看到如何定义一个类）。在这个例子中，它告诉 `<a>` 标签按照 `suprablue` 类中指定的方式显示内容，即显示为Supra蓝色。`href` 属性指定了超链接的目标地址，即 `http://libraries.uky.edu`。将在页面上显示的标签内容位于开始标签和结束标签之间：`Libraries`。

## 从HTML标签到网页

为了理解HTML如何使用标签构建网页，让我们看一个极其简化、最基本的示例。输入代码清单6-1中的脚本，并将其保存为项目文件夹中的 `UKYexample.html`，或者你可以从本书的资源页面下载该文件。所有HTML文件都需要扩展名 `.html` 或 `.htm`。



# 一个简单网页的 HTML 代码

```html
<html>
  <head>
    <title>Example: University of Kentucky</title>
    <style>
      .redtext {
        color: red;
      }
      .leftmargin {
        margin-left: 10px;
      }
    </style>
  </head>
  <body>
    <p>Below are some links:</p>
    <p><a class="redtext" href="http://libraries.uky.edu">
      University of Kentucky Libraries</a></p>
    <p><a class="leftmargin" href="http://www.uky.edu/directory/">
      University of Kentucky Directory</a></p>
  </body>
</html>
```

代码清单 6-1：一个简单网页的HTML代码

在解释代码之前，我们先看看实际网页的样子。请前往你的项目文件夹，用你偏好的网页浏览器打开`UKExample.html`。我使用的是 Google Chrome，网页显示效果如图 6-1 所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_45_0.png)

图 6-1：一个简单的网页

现在，我们将 HTML 代码与网页显示对应起来。在❶处，我们开始一个`<html>`开标签，用于包含脚本中的所有代码。在❷处，我们在`<head>`标签内嵌套了一个`<title>`标签。`<head>`标签通常用于包含元数据，例如文档标题或 CSS 样式。`<title>`标签的内容是*Example: University of Kentucky*，这设置了浏览器标签页左上角显示的网页标题，如图 6-1 所示。

`<style>`标签内的内容定义了两个类：`redtext`和`leftmargin`。第一个类告诉 HTML 将内容显示为红色，而第二个类告诉 HTML 留出 10 像素的左边距。你可以在一个类中指定多种样式，例如背景颜色、内边距或外边距。

在❸处，我们开始编写实际显示在页面上的 HTML 主体部分。其中嵌套了三个`<p>`标签。`<p>`标签在 HTML 文档中定义一个独立的段落；添加一个新的`<p>`标签会开始一个新的段落。第一个`<p>`标签包含消息*Below are some links:*。

然后，我们在一个嵌套在`<p>`标签❹中的`<a>`标签里提供了两个超链接。我们将每个`<a>`标签放在单独的`<p>`标签中，这样链接就会显示为两个不同的段落，而不是并排在同一行。如果你点击第一个链接，它会带你到肯塔基大学图书馆❺。如果你点击第二个链接，你会被引导到肯塔基大学目录❻。第一个标签有一个`class`属性为`redtext`，如之前在`<style>`标签中定义的那样，将文本显示为红色。类似地，第二个标签有一个`class`属性为`leftmargin`，因此文本*University of Kentucky Library*前面会有一个 10 像素的边距。

## 使用 Beautiful Soup 提取信息

既然你已经理解了一些基本 HTML 标签的工作原理，你将使用 Beautiful Soup 库来解析 HTML 代码并提取所需信息。我将首先讨论如何解析本地保存的 HTML 文件。然后你将学习如何从实时网页中提取信息。

### 解析本地 HTML 文件

让我们重新审视保存在你的章节文件夹中的简单示例*UKYexample.html*。假设你想从网页中提取一些网址。你可以使用清单 6-2，*parse_local.py*，来完成这个任务。

```python
## Import the Beautiful Soup library
from bs4 import BeautifulSoup
## Open the local HTML file as a text file
textfile = open("UKYexample.html", encoding='utf8')
## Use the findAll() function to locate all <p> tags
soup = BeautifulSoup(textfile, "html.parser")
ptags = soup.findAll("p")
## Print out <p> tags
print(ptags)
## Find the <a> tag nested in the third <p> tag
atag = ptags[2].find('a')
print(atag)
## Print the web address of the hyperlink
print(atag['href'])
## Print the content of the <a> tag
print(atag.text)
```

*清单 6-2：解析本地 HTML 文件*

首先，我们从`bs4`模块（Beautiful Soup 的最新版本）导入`BeautifulSoup()`。在❶处，我们使用内置的 Python 函数`open()`将本地 HTML 文件作为文本文件打开。然后我们使用`findAll()`定位 HTML 文件中的所有`<p>`标签，并将它们放入列表`ptags`❷中。

> **注意** 你需要将文件`UKYexample.html`放在与脚本`parse_local.py`相同的文件夹中。如果不是，你必须在清单 6-2 的第❶行指定`UKYexample.html`的路径。

列表`ptags`中有三个`<p>`标签：

```python
[<p>Below are some links:</p>,
<p><a class="web" href="http://libraries.uky.edu">University of Kentucky Libraries</a></p>,
<p><a class="web" href="http://www.uky.edu/directory/">University of Kentucky Directory</a></p>]
```

让我们以第三个标签为例。在❸处，我们定位嵌套在第三个`<p>`标签中的`<a>`标签。在❹处，我们打印出`<a>`标签的`href`属性，输出如下：

```
http://www.uky.edu/directory/
```

在❺处，我们打印出`<a>`标签的内容，如下所示：

```
University of Kentucky Directory
```

整个脚本的输出如下：

```
[<p>Below are some links:</p>,
<p><a class="web" href="http://libraries.uky.edu">
University of Kentucky Libraries</a></p>,
<p><a class="web" href="http://www.uky.edu/directory/">
University of Kentucky Directory</a></p>]
<a class="web" href="http://www.uky.edu/directory/">
University of Kentucky Directory</a>
http://www.uky.edu/directory/
University of Kentucky Directory
```

### 抓取实时网页

现在让我们来抓取一个实时网页。实时网页的 HTML 标记比我们简单的静态版本要复杂得多，可能长达数千行，因此你需要学会快速定位所需的代码行。

假设你想从肯塔基大学图书馆网站提取联系信息。访问`http://libraries.uky.edu/`。然后滚动到页面底部，你会看到各个区域的联系信息，如图 6-2 所示。

| 流通部： | (859) 218-1881 |
|---|---|
| | lib.circdesk@email.uky.edu |
| 参考咨询部： | (859) 218-2048 |
| | refdesk@uky.edu |
| 馆际互借部： | (859) 218-1880 |
| | ILLBorrowing@uky.edu |
| 所有其他问题与评论： | WebAdmin@lsv.uky.edu |

图 6-2：你想从实时网页中提取的信息

你想提取图 6-2 中显示的三个部门（流通部、参考咨询部和馆际互借部）的部门名称、电话号码和电子邮件地址。首先，你需要在 HTML 文档中定位相应的标签。

在网页上时，按键盘上的`CTRL-U`（或右键单击并选择“查看 ▸ 源代码”）。网页的源代码应该会出现。你可以看到它超过 2000 行。要定位所需的标签，按`CTRL-F`在右上角调出搜索框。输入`Circulation`并单击搜索，跳转到相应的 HTML 代码，如清单 6-3 所示。

```html
--snip--
<div class="sf-middle">
<div class="dashing-li">
<span class="contact_area">Circulation:</span>
<span class="contact_methods">
<div class="contact_phone"><a class="suprablue"
href="tel:8592181881">(859) 218-1881</a></div>
<div class="contact_email"><a class="suprablue"
    href="mailto:lib.circdesk@email.uky.edu">
    lib.circdesk@email.uky.edu</a></div>
</span>
</div>
<div class="dashing-li">
    <span class="contact_area">Reference:</span>
    <span class="contact_methods">
        <div class="contact_phone"><a class="suprablue"
            href="tel:8592182048">(859) 218-2048</a></div>
        <div class="contact_email"><a class="suprablue"
            href="mailto:refdesk@uky.edu">refdesk@uky.edu</a></div>
    </span>
</div>
<div class="dashing-li">
    <span class="contact_area">Interlibrary Loan:</span>
    <span class="contact_methods">
        <div class="contact_phone"><a class="suprablue"
            href="tel:8592181880">(859) 218-1880</div>
        <div class="contact_email"><a class="suprablue"
            href="mailto:ILLBorrowing@uky.edu">
            ILLBorrowing@uky.edu</a></div>
    </span>
</div>
<div class="dashing-li-last">
    <span class="featured_area">All Other Questions & Comments:
    </span>
    <span class="featured_email"><a class="suprablue"
        href="mailto:webadmin@lsv.uky.edu">
        WebAdmin@lsv.uky.edu</a></span>
</div>
</div>
--snip--
```

清单 6-3：实时网页源代码的一部分

请注意，所有信息都封装在一个`class`属性为`sf-middle`的父级`<div>`标签❶中。流通部的信息（名称、电话号码和电子邮件地址）包含在一个`class`属性为`dashing-li`的子级`<div>`标签❷中。其他两个区域（参考咨询部❸和馆际互借部❹）的信息包含在父标签内的另外两个子级`<div>`标签中。在每个子标签内，子标签包含以下每条信息：部门名称、电话号码和电子邮件地址。

在编写 Python 脚本以提取所需信息时，注意这些模式非常重要。接下来，我将解释如何使用这些模式从 HTML 文件中提取信息。

从本书的资源页面下载`scrape_live_web.py`并将其保存在你的项目文件夹中。脚本的第一部分如清单 6-4 所示，它定位了三个区域的`<div>`标签。

```python
from bs4 import BeautifulSoup
import requests
## Provide the web address of the live web
url = 'http://libraries.uky.edu'
```

### 从实时网页获取信息

```python
page = requests.get(url)
## 解析页面以获取父级 div 标签
soup = BeautifulSoup(page.text, "html.parser")
div = soup.find('div', class_="sf-middle")
## 定位三个子级 div 标签
contacts = div.find_all("div", class_="dashing-li")
## 打印出第一个子级 div 标签以进行检查
print(contacts[0])
--snip--
```

代码清单 6-4：用于抓取实时网页的 Python 代码

我们导入`requests`模块❶以从实时网页获取源代码。网页地址在变量`url`❷中定义。在❸处，我们使用`get()`来获取 HTML 代码。在❹处，我们找到`class`值为`sf-middle`的`<div>`标签，并将其用作父标签。

> **警告** 注意不要遗漏`class_="sf-middle"`或`class_="dashing-li"`中的尾随下划线。我们必须使用尾随下划线，因为名称`class`是 Python 关键字，不能用作变量名。有关 Python 规则，请参阅第 1 章。

在❹处，我们定位`class`值为`dashing-li`的三个子级`<div>`标签，并将它们放入列表`contacts`中，因为每个子级`<div>`标签包含一个部门的所有联系信息。列表中的每个元素对应一个部门。例如，第一个元素包含流通部的所有信息，我们在代码清单 6-5 中将其打印出来。

```html
<div class="dashing-li">
<span class="contact_area">Circulation:</span>
<span class="contact_methods">
<div class="contact_phone"><a class="suprablue" href="tel:8592181881">(859) 218-1881</a></div>
<div class="contact_email"><a class="suprablue" href="mailto:lib.circdesk@email.uky.edu">lib.circdesk@email.uky.edu</a></div>
</span>
</div>
```

代码清单 6-5：实时网页上流通部的源代码

`scrape_live_web.py`的第二部分将打印出这三个区域的详细信息。如代码清单 6-6 所示。

```python
--snip--
## 从每个子标签获取信息
for contact in contacts:
    # 获取区域名称
    area = contact.find('span', class_="contact_area")
    print(area.text)
    # 获取电话和电子邮件
    atags = contact.find_all('a', href=True)
    for atag in atags:
        print(atag.text)
```

代码清单 6-6：用于打印抓取信息的 Python 代码

我们遍历列表`contacts`中的每个元素❶。要打印部门名称，我们定位`class`属性为`contact_area`的`<span>`标签❷。该标签的内容就是部门名称。两个`<a>`标签包含每个部门的电话号码和电子邮件地址❸，我们也将其打印出来。输出如下所示：

```
Circulation:
(859) 218-1881
lib.circdesk@email.uky.edu
Reference:
(859) 218-2048
refdesk@uky.edu
Interlibrary Loan:
(859) 218-1880
ILLBorrowing@uky.edu
```

> **注意** Beautiful Soup 库通常提供多种方法来完成同一任务。例如，`findAll()`和`find_all()`功能相同，而`find('span', class_="contact_area")`和`find('span', {"class":"contact_area"})`产生相同的结果。许多 Python 模块或库会随时间推移而有不同的版本，旧函数会被保留到新版本中以保持向后兼容性。

## 语音激活播客



在这个项目中，我们的目标是编写一个脚本，让你可以说“Python，告诉我最新新闻”，然后脚本会播放来自 NPR 新闻播客的简报。你将首先学习如何提取与播客关联的 MP3 文件并播放它，然后为脚本添加语音识别功能，以便你可以语音激活它。由于新闻简报大约五分钟长，你还将学习如何在新闻播放时通过语音控制停止播客。

## 提取并播放播客

首先，找到一个你喜欢的新闻广播网站。为此，我们将使用 *NPR News Now*，因为它是免费的，并且全天候每小时更新一次。网址是 *https://www.npr.org/podcasts/500005/npr-news-now/*。

访问该网站，你应该会看到类似图 6-3 的内容。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_51_0.png)

如你所见，对我来说最新的新闻简报是在 2021 年 2 月 9 日东部时间上午 7 点更新的。在其下方，你还可以看到上午 6 点、上午 5 点等的新闻简报。

要定位包含新闻简报的 MP3 文件，请在页面上任意位置右键单击，然后从菜单中选择 **查看页面源代码** 选项（或按 CTRL-U）。你应该会看到源代码，如图 6-4 所示。

```html
405 <div class="audio-module-controls">
406 <a class="audio-module-listen" href="https://play.podtrac.com/npr-500005/edge1.pod.npr.org/anon.npr-mp3/npr/newscasts/2021/02/09/newscast-090736.mp3?dl=1&amp;siteplayer=true&amp;size=4900000&amp;awCollectionId=500005&amp;awEpisodeId=965747474&amp;dl=1">
407 <span class="audio-module-listen-inner">
408 <b class="audio-module-listen-icon icn-play"></b>
409 <b class="audio-module-listen-text">
410 <span class="sr-only">Listen</span>
411 <b class="audio-module-listen-duration">
412 <span>&middot;</span>
413 <span>5:00</span>
414 </b>
415 </b>
416 </span>
417 </a>
418 <time class="audio-module-duration" datetime="PT5M">
419 <span class="audio-module-duration__initial-value">5:00</span>
420 </time>
421 </div>
```

图 6-4：NPR News Now 的源代码

你会注意到 MP3 文件包含在 `<a>` 标签中。我们需要使用 Beautiful Soup 库提取所有包含 MP3 文件的 `<a>` 标签，然后从第一个标签中提取链接，该链接将包含最新的新闻简报。如果你愿意，你也可以收听以前的新闻简报；例如，在图 6-3 中，第二个和第三个标签包含上午 6 点和上午 5 点的新闻简报。

接下来，我们需要提取链接，删除不需要的组件，并使用 `webbrowser` 模块打开 MP3 文件的 URL，以便播客可以开始播放。以下脚本，代码清单 6-7 中的 *npr_news.py*，展示了如何实现这一点。

```python
## 导入所需模块
import requests
import bs4
import webbrowser

## 定位 NPR 新闻简报的网站
url = 'https://www.npr.org/podcasts/500005/npr-news-now'
## 将源代码转换为 soup 字符串
response = requests.get(url)
soup = bs4.BeautifulSoup(response.text, 'html.parser')
## 定位包含 mp3 文件的标签
casts = soup.findAll('a', {'class': 'audio-module-listen'})
print(casts)
## 获取与最新新闻简报相关的 mp3 文件的网页链接
cast = casts[0]['href']
print(cast)
## 删除链接中不需要的组件
pos = cast.find('?')
print(cast[0:pos])
## 提取 mp3 文件链接，并播放文件
mymp3 = cast[0:pos]
webbrowser.open(mymp3)
```

代码清单 6-7：用于播放在线播客的脚本

我们首先使用 `requests` 模块中的 `get()` 来获取 *NPR News Now* 网站的源代码 ❶，并将其保存在变量 `response` 中。在 ❷ 处，我们使用 Beautiful Soup 库来解析文本，并使用 `html.parser` 选项指定源代码是 HTML 格式。我们在图 6-4 中看到，MP3 文件包含在 `class` 属性为 `audio-module-listen` 的 `<a>` 标签中。因此，第 ❸ 行使用 Beautiful Soup 的 `findAll()` 来获取所有这些标签，并将它们放入列表 `casts` 中。代码清单 6-8 显示了 `casts` 的内容。

```html
[<a class="audio-module-listen"
href="https://play.podtrac.com/500005/edge1.pod.npr.org/anon.npr-mp3/npr/newscasts/2021/02/09/newscast070736.mp3?dl=1&amp;
siteplayer=true&amp;size=4500000&amp;awCollectionId=500005&amp;
awEpisodeId=965747474&amp;dl=1">
<b class="audio-module-listen-inner">
<b class="audio-module-listen-icon icn-play"></b>
<b class="audio-module-listen-text">
<b class="audio-module-cta">Listen</b>
<b class="audio-module-listen-duration">
<span>. </span>
<span>5:00</span>
</b>
</b>
</b>
</a>, <a class="audio-module-listen"
href="https://play.podtrac.com/500005/edge1.pod.npr.org/anon.npr-mp3/npr/newscasts/2021/02/09/newscast060736.mp3?dl=1&amp;
siteplayer=true&amp;size=4500000&amp;awCollectionId=500005&amp;
awEpisodeId=965731320&amp;dl=1">
<b class="audio-module-listen-inner">
<b class="audio-module-listen-icon icn-play"></b>
<b class="audio-module-listen-text">
<b class="audio-module-cta">Listen</b>
<b class="audio-module-listen-duration">
<span>· </span>
<span>5:00</span>
</b>
</b>
</b>
</a>, <a class="audio-module-listen"
href="https://play.podtrac.com/500005/edge1.pod.npr.org/anon.npr-
mp3/npr/newscasts/2021/02/09/newscast050736.mp3?dl=1&amp;
siteplayer=true&amp;size=4500000&amp;awCollectionId=500005&amp;
awEpisodeId=965721223&amp;dl=1">
--snip--
</a>]
```

代码清单 6-8：所有 `class` 属性为 `audio-module-listen` 的 `<a>` 标签

如你所见，多个 `<a>` 标签包含 MP3 文件。第 ❹ 行提取列表中的第一个 `<a>` 标签，并获取该标签的 `href` 属性（指向 MP3 文件的链接），将其保存到 `cast` 中。链接如下：

```
https://play.podtrac.com/500005/edge1.pod.npr.org/anon.npr-
mp3/npr/newscasts/2021/02/09/newscast070736.mp3?dl=1&siteplayer=true&size=450
0000&awCollectionId=500005&awEpisodeId=965747474&dl=1
```

我们修剪链接，使其以 `.mp3` 扩展名结尾。为此，我们利用链接中 `?` 字符紧跟在 `.mp3` 之后这一事实，然后使用字符串方法 `find()` 来定位链接中 `?` 的位置 ❺。然后我们相应地修剪链接并将其打印出来 ❻。修剪后的链接如下：

```
https://play.podtrac.com/500005/edge1.pod.npr.org/anon.npr-
mp3/npr/newscasts/2021/02/09/newscast070736.mp3
```

最后，我们提取在线 MP3 文件的链接，并使用 `webbrowser` 模块中的 `open()` 来打开并播放脚本 ❼。

如果你播放脚本，你应该会在默认的网页浏览器中听到最新的 NPR 新闻简报正在播放。

## 语音激活播客

接下来，我们将为脚本添加语音识别功能，以便你可以语音激活播客。此外，由于播客大约五分钟长，能够用语音停止它非常有用。为了实现这一点，我们需要安装 `pygame` 模块，因为它允许 Python 脚本在音频播放时停止音频文件。`webbrowser` 模块没有此功能。

在 Windows 上安装 `pygame` 非常简单。在激活了虚拟环境的 Anaconda 提示符中执行这行代码：

```
pip install pygame
```

然后按照提示操作。

如果你使用的是 Mac，较新版本的 macOS 需要安装 Pygame 2。要安装它，请在激活了虚拟环境的终端中执行这行代码：

```
pip install pygame==2.0.0
```

然后按照提示操作。

如果你使用的是 Linux，请在激活了虚拟环境的终端中执行以下三行代码：

```
sudo apt-get install python3-pip python3-dev
sudo pip3 install pygame
pip install pygame
```

更多详细信息，请参阅本书末尾的附录 A。如果安装不成功，你可以使用 `vlc` 模块作为替代方案。

清单 6-9 中的脚本 *news_brief_hs.py* 向你展示了如何使用语音控制来激活 *NPR News Now* 播客，并在需要时停止它。

```python
❶ from io import BytesIO

import requests
import bs4
from pygame import mixer

## Import functions from the local package
from mptpkg import voice_to_text, print_say

❷ def news_brief():
    # Locate the website for the NPR news brief
    url = 'https://www.npr.org/podcasts/500005/npr-news-now'
    # Convert the source code to a soup string
    response = requests.get(url)
    soup = bs4.BeautifulSoup(response.text, 'html.parser')
    # Locate the tag that contains the mp3 files
    casts = soup.findAll('a', {'class': 'audio-module-listen'})
    # Obtain the web link for the mp3 file
    cast = casts[0]['href']
    # Remove the unwanted components in the link
    mp3 = cast.find("?")
    mymp3 = cast[0:mp3]
    # Play the mp3 using the pygame module
    ❸ mymp3 = requests.get(mymp3)
    voice = BytesIO()
    voice.write(mymp3.content)
    voice.seek(0)
    ❹ mixer.init()
    mixer.music.load(voice)
    mixer.music.play()
    ❺ while True:
        print_say('Python is listening...')
        ❻ inp = voice_to_text().lower()
        print_say(f'you just said: {inp}')
        if inp == "stop listening":
            print_say('Goodbye!')
            break
        # If "news" in your voice command, play news brief
        ❼ elif "news" in inp:
            news_brief()
            # Python listens in the background
            ❽ while True:
                background = voice_to_text().lower()
                # Stops playing if you say "stop playing"
                ❾ if "stop playing" in background:
                    mixer.music.stop()
                    break
            continue
```

*清单 6-9：用于语音激活 NPR News Now 的 Python 脚本*

我们首先导入所需的模块 ❶。特别是，我们从 `io` 模块导入 `BytesIO()` 来创建一个临时文件来存放新闻简报音频文件。这样做的好处是，当你重新运行脚本时，它不必覆盖文件，从而防止可能的崩溃。

我们定义了 `news_brief()` ❷。这个函数实现了我们在 *npr_news.py* 中所做的工作，但有一些例外。我们下载 MP3 文件并将其保存到临时文件 `voice` ❸。之后，我们使用 `pygame` 模块播放来自 *NPR News Now* 的最新新闻简报 ❹。

在 ❺ 处，我们开始一个无限循环。在每次迭代中，脚本会捕获你的语音 ❻。当你的语音命令中包含 `news` 这个词时 ❼，程序将调用 `news_brief()` 并开始播放最新的 NPR 新闻简报。在新闻播放期间，脚本会在后台持续监听你的语音命令 ❽。当你说“停止播放”时，无论是在新闻播放期间还是之后 ❾，循环将中断。

## 语音激活在线直播电台

我们将为脚本添加语音识别和文本转语音功能，这样你就可以通过语音来激活在线直播电台。清单 6-11 中的脚本 *voice_live_radio.py* 展示了如何实现这一点。



# 语音激活在线直播电台

## 代码实现

将网页驱动程序放在此脚本所在的同一文件夹中，并从`selenium`导入网页驱动函数。

```python
## 将网页驱动程序放在此脚本所在的同一文件夹中
## 从selenium导入网页驱动函数
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

## 从本地包导入函数
from mtpkg import voice_to_text, print_say

def live_radio():
    global button
    chrome_options = Options()
    chrome_options.add_argument("-headless")
    browser = webdriver.Chrome(executable_path='./chromedriver', chrome_options=chrome_options)
    browser.get("https://onlineradiobox.com/us/")
    button = browser.find_element_by_xpath('//*[@id="b_top_play"]')
    button.click()

    while True:
        print_say("how may I help you?")
        inp = voice_to_text().lower()
        print_say(f'you just said {inp}')
        if inp == "stop listening":
            print_say('Goodbye!')
            break
        elif "radio" in inp:
            print_say('OK, play live radio online for you!')
            live_radio()
            while True:
                background = voice_to_text().lower()
                if "stop playing" in background:
                    button.click()
                    break
                else:
                    continue
```

清单6-11：用于语音激活在线直播电台的Python代码

## 代码解析

我们首先导入所有需要的模块。由于我们需要语音识别和文本转语音功能，我们从本地`mysr`模块导入`voice_to_text()`将语音转换为文本。我们还从本地`mysay`模块导入`print_say()`将文本转换为人类语音。

然后我们定义`live_radio()`函数，以实现`play_live_radio.py`的功能，并进行了一些修改❶。当该函数被激活时，脚本将访问在线直播电台并点击播放按钮，从而开始播放直播电台。我们还使用了无头选项，这样你就不会看到浏览器弹出。我们还将变量`button`设为全局变量，以便在脚本后续部分使用该变量。

第2行开始一个无限循环。在每次迭代中，脚本会询问：“我能为你做些什么？”当你对着麦克风说话后，`voice_to_text()`会将你的语音转换为文本，并将其保存为字符串变量`inp`。`lower()`函数将所有字符转换为小写，以避免因字母大小写不匹配而导致的问题3。

当你说“停止收听”时，代码的`if`分支被激活4。脚本打印“再见”，循环中断，脚本结束。当你的语音命令中包含“radio”一词时，代码的`elif`分支被激活5。因此，`live_radio()`被调用，在线直播电台开始播放。当电台播放时，脚本会在后台静默监听你。如果在电台播放时你任何时候说“停止播放”，按钮将再次被点击，电台将从“播放”状态切换到“停止”状态。之后，脚本退出电台模式，返回主菜单。

> **自己试试看**

Magic 106.7 FM是波士顿的一个电台（https://www.radio.com/magic1067/listen）。

编写一个类似于`voice_live_radio.py`的脚本，以语音激活该网站上的直播电台。

## 语音激活视频

你可以将上一节学到的方法应用于语音激活预录制的在线视频，甚至是在线直播电视。

NBC Nightly News with Lester Holt在https://www.nbcnews.com/nightly-news-full-episodes/提供预录制的视频，如图6-7所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_60_0.png)

我们将使用Python与网页浏览器交互，点击播放按钮以激活在线视频。你可以在视频画面上看到一个三角形的播放按钮。按照第XX页“控制网页”中的步骤找到该按钮的XPath。

清单6-12中的脚本`voice_online_video.py`展示了如何语音激活在线音乐视频。

```python
## 从本地包导入函数
from mtpkg import voice_to_text, print_say

## 从selenium导入网页驱动函数
from selenium import webdriver

def online_video():
    browser = webdriver.Chrome(executable_path='./chromedriver')
    browser.get("https://www.nbcnews.com/nightly-news-full-episodes")
    button = browser.find_element_by_xpath(
        '//*[@id="content"]/div/div[5]/div/div/div[3]/div/section[1]'
        '/div/article/div[1]/h2/a[2]/span')
    button.click()
    while True:
        print_say("how may I help you?")
        inp = voice_to_text().lower()
        print_say(f'you just said {inp}')
        if inp == "stop listening":
            print('Goodbye!')
            break
        elif "video" in inp:
            print_say('OK, play online video for you!')
            online_video()
            break
```

清单6-12：用于语音激活在线视频的脚本

其逻辑与处理直播电台时相同。我们首先定义`online_video()`函数，以便稍后调用❶。当该函数被激活时，脚本将访问该网站，定位播放按钮的XPath❷并点击它❸，从而开始播放视频。

第❹行开始一个无限循环。在每次迭代中，脚本会询问：“我能为你做些什么？”当你对着麦克风说话后，`voice_to_text()`会将你的语音转换为文本，并将其保存为全小写的字符串变量`inp`。

当你说“停止收听”时，代码的`if`分支被激活。脚本打印“再见”，循环中断，脚本结束。当你的语音命令中包含“video”一词时，代码的`elif`分支被激活❺。因此，`online_video()`被调用，在线视频开始播放。

> **自己试试看**

Vimeo在https://vimeo.com/160883302提供了一个Katy Perry的音乐视频。

编写一个脚本，以语音激活该在线音乐视频（如果定位有困难，可以尝试XPath `//*[@id="160883302"]/div[7]/div[3]/button`）。

## 总结

在本章中，你学习了网络抓取的基础知识：HTML的工作原理，包括HTML标签的不同类型和用途，以及如何使用Beautiful Soup库解析HTML文件并抓取所需信息。

掌握了这些技术后，你学习了如何解析在线播客`NPR News Now`的源文件并定位其MP3文件。然后你使用了`webbrowser`模块播放在线MP3。你还学习了如何语音激活在线播客，使用`pygame`模块播放音频文件，以便你可以随时通过语音命令停止播放。

接着你学习了语音激活Online Radio Box电台。具体来说，你学习了如何使用Selenium网页驱动程序与网页浏览器交互。你学习了如何指导Python点击播放按钮以激活直播电台广播。你还学习了使用语音控制来完成这些任务。

最后，你将同样的想法应用于在线视频，例如`NBC Nightly News with Lester Holt`。

## 章末练习

1. 修改`parse_local.py`，打印出肯塔基大学图书馆的`<a>`标签的class属性值和网址。

2. 修改`scrape_live_web.py`，打印出如图6-3所示的网站区域“All Other Questions & Comments”的信息。

3. 此URL指向一个由Gwyneth Paltrow和Oprah Winfrey主持的播客：https://goop.com/the-goop-podcast/gwyneth-x-oprah-power-perception-soul-purpose/。编写一个脚本，以语音激活该在线播客。

# 构建虚拟个人助手

在本章和下一章中，你将学习如何创建自己的虚拟个人助手（VPA），类似于亚马逊的Alexa。你将首先概览你的VPA及其功能。然后你将一次性导入所有需要的模块，以便立即开始运行你的VPA。你将创建一个脚本，使你的VPA全天候待命而不打扰你。每当你需要帮助时，你可以说“Hello Python”来唤醒它；当你希望它再次待命时，你可以使用语音命令将其置于待机模式。

之后，你将研究可以添加到VPA的各种功能。前两个是计时器和闹钟。

第三个功能使你的VPA能够讲笑话。当你说“给我讲个笑话”时，脚本将从列表中随机选择一个笑话并大声讲给你听。

第四项功能是发送电子邮件。如果你说“给杰西卡发一封邮件”，脚本将激活邮件功能，从你的收件人列表中检索杰西卡的电子邮件地址，并询问你邮件的主题和内容，你可以在告诉虚拟个人助理发送之前口述这些内容。

在第8章中，你将学习如何让你的VPA能够回答（几乎）任何问题。在开始之前，请为本章设置文件夹`/mpt/ch07/`。一如既往，本章的所有脚本都可在本书的资源页面找到：https://www.nostarch.com/makepythontalk/。

## 新技能

- 创建待机模式，全天候静默等待你的命令
- 使用语音识别模块中的超时选项使其响应更灵敏
- 设置计时器或闹钟
- 语音激活讲笑话功能
- 使用`smtplib`模块让Python发送电子邮件

## VPA概览

在了解VPA的功能之前，让我们先探索它的结构。你将从下载所需文件并安装第三方模块开始。

### 下载VPA文件

让我们下载所需的文件。访问本书的资源网站 https://www.nostarch.com/makepythontalk ，从`/mpt/mptpkg/`目录下载以下文件：`mywakeup.py`、`mytimer.py`、`myalarm.py`、`myjoke.py`和`myemail.py`。将它们放在你计算机上存放自制本地包文件的同一目录中。具体说明请参考第6章。我将在本章后面解释这些文件的用途。

> **注意** 文件`mywakeup.py`、`mytimer.py`等是本地模块文件，应放入本地包`mptpkg`中。因此，它们应放在包文件夹`/mpt/mptpkg/`中，而不是章节文件夹`/mpt/ch07/`中。

接下来，打开你计算机上包目录`/mpt/mptpkg/`中的脚本`__init__.py`。你可能还记得，在第6章中，你已经将以下两行代码放入其中：

```python
from .mysr import voice_to_text
from .mysay import print_say
```

将清单7-1中的五行代码添加到`__init__.py`的末尾。

```python
from .mywakeup import wakeup
from .mytimer import timer
from .myalarm import alarm
from .myjoke import joke
from .myemail import email
```

清单7-1：将函数从本地模块导入本地包

这段代码将五个函数`wakeup()`、`timer()`、`alarm()`、`joke()`和`email()`从五个模块导入到本地包中，以便你稍后可以在包级别导入它们。关于这一点，稍后会详细说明。

接下来，访问本书的资源网站，从章节目录`/mpt/ch07/`下载`vpa.py`。将其保存在你计算机上存放本章Python脚本的位置。`vpa.py`的代码如清单7-2所示。

```python
## 从本地包导入函数
from mptpkg import voice_to_text, print_say, wakeup, timer, alarm, joke, email

## 将脚本置于待机状态
while True:
    # 在待机状态下静默捕获你的语音命令
    wake_up = wakeup()
    # 你可以说“你好，Python”来唤醒VPA
    while wake_up == "Activated":
        print_say("How may I help you?")
        inp=voice_to_text().lower()
        print_say(f'You just said {inp}.')
        if "back" in inp and "stand" in inp:
            print_say('OK, back to standby, let me know if you need help!')
            break
        # 激活计时器
        elif "timer for" in inp and ("hour" in inp or "minute" in inp):
            timer(inp)
            continue
        # 激活闹钟
        elif "alarm for" in inp and ("a.m." in inp or "p.m." in inp):
            alarm(inp)
            continue
        # 激活讲笑话功能
        elif "joke" in inp and "tell" in inp:
            joke()
            continue
        # 激活发送邮件功能
        elif "send" in inp and "email" in inp:
            email()
            continue
        else:
            continue
    # 通过语音输入“停止”来结束脚本
    if wake_up == "ToQuit":
        print_say("OK, exit the script, goodbye!")
        break
```

清单7-2：VPA的Python代码

我们首先从本地包`mptpkg`导入七个函数（`voice_to_text()`、`print_say()`、`wakeup()`等）❶。清单7-1中的代码已经将五个函数（`wakeup()`、`timer()`等）从本地模块导入到`mptpkg`，因此这里我们直接在包级别导入函数。

我们通过创建一个无限循环来启动脚本❷。在每次迭代中，VPA在后台静默监听你的语音命令❸。你可以说“你好，Python”来唤醒VPA❹。唤醒后，VPA会问“我能帮你什么？”并接收你的语音命令❺。你可以激活VPA的四项功能之一❻：设置计时器、设置闹钟、讲笑话或发送电子邮件。

当你完成操作时，可以通过在语音输入中包含“返回”和“待机”将VPA重新置于待机状态。当脚本处于待机状态时，你可以说“停止脚本”或“停止监听”来终止脚本❼。

在运行`vpa.py`之前，你需要安装一个第三方模块。

### 安装arrow模块

我们将首先安装`arrow`模块，用于VPA中计时器和闹钟功能的时间和日期显示。

Python标准库有几个可以显示时间和日期的模块，包括著名的`time`和`datetime`。然而，它们的格式化比较复杂，用户友好性不高。此外，你需要使用Python标准库中的多个模块来实现我们在本章中试图完成的功能。因此，我们将使用第三方模块`arrow`，它提供了更便捷的时间处理方式。

你可以在Anaconda提示符（Windows）或终端（Mac或Linux）中使用以下命令安装`arrow`，前提是已激活虚拟环境`chatting`：

```bash
conda install arrow
```

### 管理待机模式

在这里，你将为VPA设置待机模式。在本节结束时，你将能够通过说“你好，Python”来激活VPA。VPA会回应“我能帮你什么？”

如果你接着说“返回待机”，脚本将返回待机模式并保持静默。在待机状态下，你甚至可以通过在语音命令中包含“停止”来选择结束脚本。

### 创建本地模块mywakeup

首先，你将设置脚本以识别特定命令。在Spyder编辑器中打开你刚刚下载的`mywakeup.py`。这个脚本基于第3章的`mysr.py`，但进行了一些重大修改。清单7-3突出了这些差异。



```python
import speech_recognition as sr

speech = sr.Recognizer()
## 定义一个wakeup()函数来确定VPA的状态
def wakeup():
    wakeup = "StandBy"
    voice_input = ""
    with sr.Microphone() as source:
        speech.adjust_for_ambient_noise(source)
        try:
            audio = speech.listen(source,timeout=3)
            voice_input = speech.recognize_google(audio).lower()
        except sr.UnknownValueError:
            pass
        except sr.RequestError:
            pass
        except sr.WaitTimeoutError:
            pass
    if "hello" in voice_input and "python" in voice_input:
        wakeup = "Activated"
    elif "stop" in voice_input:
        wakeup = "ToQuit"
    return wakeup
```

清单7-3：`mywakeup`模块的Python代码

我们首先导入`speech_recognition`并定义`wakeup()`❶。我们创建一个变量`wakeup`，并将默认值设置为`StandBy`❷。然后我们从麦克风捕获语音输入。

这里我做了一些调整，使脚本响应更灵敏：`listen()`方法中的`timeout=3`选项告诉脚本每三秒超时一次并分析语音输入❸，这意味着它每三秒检查一次语音命令。如果没有这个选项，脚本可能等待太久才响应，你可能需要说好几次“你好，Python”才能引起脚本的注意。

我们将所有文本转换为小写，以避免因大小写不匹配而导致的问题。我们还使用异常处理来防止脚本崩溃。

当捕获到语音命令时，脚本会检查语音输入中是否包含`hello`和`Python`。如果是，变量`wakeup`的值变为`Activated`❹。同样，如果你说“停止监听”或“停止脚本”，变量`wakeup`变为`ToQuit`❺。当函数被调用时，它将返回存储在变量`wakeup`中的任何值❻。

### 设置一些响应

既然你已经了解了`mywakeup`模块的工作原理，让我们来学习如何管理待机模式。

在你的 Spyder 编辑器中运行`vpa.py`。你会注意到，当脚本运行时，什么也不会发生。然而，你的 VPA 正在后台静静地监听。你可以说“Hello Python”来激活 VPA。任务完成后，你可以让它回到待机状态。

以下输出来自与脚本的一次交互，其中我的语音输入以粗体显示：

```
hello Python
How may I help you?
go back to standby
You just said go back to standby.
OK, back to standby; let me know if you need help!
hello Python
How may I help you?
go back to standby
You just said go back to standby.
OK, back to standby; let me know if you need help!
stop listening
OK, exit the script; goodbye!
```

如你所见，我激活了 VPA，然后让它回到了待机状态。我第二次激活了 VPA，然后又让它回到了待机状态。之后，我说了“Stop listening”来结束脚本。

多次运行脚本，确保你可以通过语音激活 VPA、将其置于待机状态并结束脚本。接下来，我们将逐一研究 VPA 的各项功能。

### 让你的 VPA 设置计时器

让我们探索第一个功能：设置计时器。为此，你首先需要学习如何在 Python 中报时。我们将使用`arrow`模块在 Python 中报时，然后创建一个接受文本命令的计时器。最后，我们将在本地模块`mytimer`中创建一个`timer()`函数，并将其导入到 VPA 脚本中，以便我们可以通过语音命令设置计时器。

### 用 Python 报时

让我们先学习如何用 Python 报时。

以下脚本`get_time.py`展示了如何以不同格式检索你所在时区的当前时间。这只是一个让你熟悉`arrow`模块的示例，并非 VPA 脚本的一部分：

```python
import arrow

## Current time in HH:MM:SS format
current_time = arrow.utcnow().format('H:m:s')
print('the current time is', current_time)

current_time12 = arrow.utcnow().format('hh:mm:ss A')
print('the current time is', current_time12)
## We can also print out hour, minute, and second individually
print("the current hour is",arrow.utcnow().format('H'))
print("the current minute is",arrow.utcnow().format('m'))
print("the current second is",arrow.utcnow().format('s'))
```

我们首先导入`arrow`模块。它的`utcnow()`函数会给你当前的日期和时间，但你需要使用`format()`来让脚本知道该信息的格式和详细程度。

表 7-1 列出了一些常用格式以及`arrow`中`format()`函数相关的含义。例如，大写的`HH`和`H`分别以带前导零和不带前导零的 24 小时制生成当前小时值，而`hh`和`h`在 12 小时制中执行相同操作。

> **注意** 要获取`arrow`模块中`format()`相关的所有格式及其含义的完整列表，请访问 https://arrow.readthedocs.io/en/latest/。

在 ❶ 处，我们以 24 小时制的`H:m:s`格式检索当前时间，然后将其打印出来。在 ❷ 处，我们以 12 小时制获取时间，后跟 AM 或 PM，格式为`hh:mm:ss`。最后，我们只打印当前时间的小时值 ❸。你可以对分钟值或秒值执行相同操作。

如果你运行此脚本，你将获得类似以下的输出：

```
the current time is 8:35:46
the current time is 08:35:46,AM
the current hour is 8
the current minute is 35
the current second is 46
```

**表 7-1：** `arrow`模块`format()`方法的一些常用格式

| 格式代码 | 含义 |
|---|---|
| dddd | 完整的星期名称 |
| ddd | 缩写的星期名称 |
| MMM | 缩写的月份名称 |
| MMMM | 完整的月份名称 |
| YYYY | 正常格式的年份（例如，2021） |
| HH | 小时（24 小时制）作为带前导零的十进制数字 |
| hh | 小时（12 小时制）作为带前导零的十进制数字 |
| A | AM 或 PM |
| mm | 分钟作为带前导零的十进制数字 |
| ss | 秒作为带前导零的十进制数字 |

你也可以使用`arrow`模块获取今天的日期和星期信息，如`get_date.py`脚本所示：

```python
import arrow

## Get today's date
today_date = arrow.utcnow()

## Print today's date in different formats
print("today is",today_date.format('MMMM DD, YYYY'))
print("today is",today_date.format('MMM D, YYYY'))
print("today is",today_date.format('MM/DD/YYYY'))
## Print today's weekday in different formats
print("today is", today_date.format('dddd'))
print("today is", today_date.format('ddd'))
```

在 ❶ 处，我们使用`utcnow()`生成当前日期和时间，并将其保存在字符串变量`today_date`中。在 ❷ 处，我们以 January 01, 2021 的格式、月份名称的缩写格式以及 MM/DD/YYYY 的数字格式打印日期。在 ❸ 处，我们打印今天的星期，然后以缩写形式打印。

此脚本生成类似以下的输出：

```
today is March 02, 2021
today is Mar 02, 2021
today is 03/02/2021
today is Monday
today is Mon
```

既然你知道了如何在 Python 中报时，接下来你将学习如何设置计时器。

### 构建计时器

我们将使用新学的`arrow`模块技能以及`time`模块中的`sleep()`函数来构建一个接受文本命令的计时器。你不会在 VPA 脚本中使用它，但它为你构建接受语音命令的计时器提供了所需的技能。

我们将限制输入仅接受小时、仅接受分钟，或小时和分钟（脚本不接受秒）。因此，你可以将计时器设置为 2 小时后响铃，或 1 小时 30 分钟后响铃，或 20 分钟后响铃，但不能设置为 1 小时 30 分钟 20 秒后响铃。

在深入了解脚本细节之前，让我们理解其背后的逻辑。你的文本命令应采用以下形式：`set a timer for 1 hour 20 minutes`、`set a timer for 2 hours`或`set a timer for 25 minutes`。然后，脚本将你的文本命令保存在字符串变量`inp`中。

字符串方法`find()`在你要查找的字符不在字符串中时返回 -1。我们将利用此特性从`inp`中提取小时和分钟值。

有三种情况：

- `inp.find("hour")`的值不是 -1，而`inp.find("minute")`的值是 -1。这意味着变量`inp`中没有`minute`，但有`hour`。你已将计时器设置为`set a timer for 2 hours`的形式。我们提取`timer for`和`hour`之间的小时值，并将分钟值设置为 0。

- `inp.find("hour")`的值是 -1，而`inp.find("minute")`的值不是 -1。这意味着变量`inp`中有`minute`，但没有`hour`。你已将计时器设置为`set a timer for 25 minutes`的形式。我们提取`timer for`和`minute`之间的分钟值，并将小时值设置为 0。

- `inp.find("hour")`和`inp.find("minute")`的值都不是 -1。这意味着变量`inp`中同时有`hour`和`minute`。你已将计时器设置为`set a timer for 1 hour 20 minutes`的形式。我们提取`timer for`和`hour`之间的小时值，以及`hour`和`minute`之间的分钟值。

我们将把这段时间加到当前时间上，以确定计时器何时应该响铃。然后，我们每 0.5 秒检查一次时间，以确保我们不会错过计时器响铃的时间。当时间到达预设时间时，计时器就会响铃。

计时器在清单 7-4 的`timer.py`中设置。

```python
import time
import arrow

## Tell you the format to set the timer
print ('''set your timer; you can set it to the number of hours,
        number of minutes,
        or a combination of both ''')
## Set the timer
❶ inp=input("How long do you want to set your timer for?\n")
## Find the positions of "timer for" and "hour" and "minute"
❷ pos1=inp.find("timer for")
    pos2=inp.find("hour")
    pos3=inp.find("minute")
## Handle the case "set a timer for hours only"
❸ if pos3==-1:
        addhour=inp[pos1+len("timer for"):pos2]
        addminute=0
## Handle the case "set a timer for minutes only"
❹ elif pos2==-1:
        addhour=0
        addminute=inp[pos1+len("timer for"):pos3]
## Handle the case for "set a timer for hours and minutes
❺ else:
        addhour=inp[pos1+len("timer for"):pos2]
        addminute=inp[pos2+len("hour"):pos3]
## Current hour, minute, and second
❻ startHH = arrow.utcnow().format('H')
    startmm = arrow.utcnow().format('m')
```

### 创建 mytimer 模块

现在，我们将创建一个`timer()`函数，它与`timer.py`脚本类似，但我们将使用语音命令而非书面命令。

打开你刚从书籍资源网站下载的`mytimer.py`文件，并在你的 Spyder 编辑器中打开它。该模块将定义你的 VPA 将使用的`timer()`函数，如清单 7-5 所示。

```python
import time

import arrow

from mypkg.mysay import print_say

def timer(v_inp):
    # Find the positions of "timer for" and "hour" and "minute"
    pos1= v_inp.find("timer for")
    pos2= v_inp.find("hour")
--snip--
    print_say("Your timer will go off at "+end_time)
--snip--
        print_say("Your timer has gone off!")
--snip--
```

清单 7-5：本地`mytimer`模块的脚本

### 设置计时器

现在，你将测试你的 VPA 的第一个功能。让我们放大到可以在你的 VPA 脚本中激活计时器的部分：

```python
--snip--
from mptpkg import timer
--snip--
        # Activate the timer
        elif "timer for" in inp and ("hour" in inp or "minute" in inp):
            timer(inp)
            continue
--snip--
```

首先，我们将`timer()`函数导入到脚本中。其次，内部`while`循环中`if`分支和`else`分支之间的`elif`分支就是你可以设置计时器的地方。

如果你运行`vpa.py`，它将进入待机模式。你可以说 "Hello Python" 来唤醒它。然后你可以说 "Set a timer for 1 hour 20 minutes" 或 "Set a timer for 2 hours" 来设置计时器。

以下输出来自与脚本的一次交互，我的语音输入以粗体显示：

```
hello Python
How may I help you?
set a timer for 1 minute
You just said set a timer for 1 minute
Your timer will go off at 21:37:46
Your timer has gone off!
How may I help you?
--snip--
```

如你所见，我首先激活了 VPA，然后设置了一个一分钟的计时器。VPA 告诉我："Your timer will go off at 21:37:46。" 一分钟后，计时器响了。运行脚本并用它为自己设置一个计时器。

### 让你的 VPA 设置闹钟

现在你将学习如何让你的 VPA 设置闹钟。你将首先使用书面命令来设置闹钟。然后你将创建一个`myalarm`模块，在其中定义一个`alarm()`函数。最后，你将把`alarm()`导入到 VPA 脚本中，以使用语音命令设置闹钟。

### 构建闹钟

构建闹钟类似于设置计时器，不同之处在于我们指定闹钟应该响起的时间，而不是从现在开始多久。你可以只指定一个小时值，例如晚上 8 点，或者指定小时和分钟值，例如上午 7:25。

脚本现在将接受书面命令。脚本`alarm_clock.py`如清单 7-6 所示。



# 设置闹钟

## 清单 7-6：设置闹钟的脚本

```python
import time

import arrow

## Tell you the format to set the timer
print('''set your alarm clock\nyou can use the format of:\n\tset an alarm for 7 a.m., or \tset an alarm for 2:15 p.m.''')
## Set the alarm
❶ inp=input("What time would you like to set your alarm for?\n")
## Find the positions of the four indicators
❷ p1=inp.find("alarm for")
p2=inp.find("a.m.")
p3=inp.find("p.m.")
p4=inp.find(":")
## Handle the four different cases
if p2 != -1 and p4 != -1: inp=inp[p1+len("alarm for")+1:p2]+"AM"
elif p3 != -1 and p4 != -1: inp=inp[p1+len("alarm for")+1:p3]+"PM"
elif p2 != -1 and p4 == -1: inp=inp[p1+len("alarm for")+1:p2-1]+":00 AM"
elif p3 != -1 and p4 == -1: inp=inp[p1+len("alarm for")+1:p3-1]+":00 PM"
print(f"OK, your alarm will go off at {inp}!")
while True:
    # Obtain time and change it to "7:25 AM" format
    tm=arrow.utcnow().format('h:mm A')
    time.sleep(5)
    # If the clock reaches alarm time, the alarm clock goes off
    if inp==tm:
        print("Your alarm has gone off!")
        break
```

首先，脚本捕获我们的书面输入并将其保存为字符串变量`inp`❶。然后我们寻找四个指示符的位置：`alarm for`、`a.m.`、`p.m.`和`:`❷。如果你在输入中包含冒号，脚本就知道要检查分钟值。

根据你传入的内容❸，会产生四种情况之一：

- 你输入`a.m.`并指定小时和分钟值。我们提取`set alarm for`和`a.m.`之间的预设时间值，将其转换为字符串，并在末尾添加`AM`。例如，如果你输入`set an alarm for 7:34 a.m.`，返回的字符串值是`7:34 AM`。

- 你输入`p.m.`并指定小时和分钟值。我们提取预设时间值，将其转换为字符串，并在末尾添加`PM`。例如，如果你输入`set an alarm for 2:55 p.m.`，返回的字符串值是`2:55 PM`。

- 你输入`a.m.`但只指定小时值。我们提取预设时间值，将其转换为字符串，并在末尾添加`:00 AM`。例如，如果你输入`set an alarm for 7 a.m.`，返回的字符串值是`7:00 AM`。

- 你输入`p.m.`但只指定小时值。我们提取预设时间值，将其转换为字符串，并在末尾添加`:00 PM`。例如，如果你输入`set an alarm for 3 p.m.`，返回的字符串值是`3:00 PM`。

一旦我们提取了闹钟应该响起的时间，我们就启动一个无限循环❹。在每次迭代中，我们每五秒检查一次当前时间，格式为`7:25 AM`❺。

在❻处，我们检查为闹钟设置的时间是否与当前时间匹配。如果匹配，闹钟响起，脚本打印`Your alarm has gone off!`

运行脚本并用它为自己设置一个闹钟。尝试所有四种情况：带和不带分钟值，以及以`a.m.`或`p.m.`结尾。接下来，我们将基于此脚本创建一个闹钟模块。

## 创建闹钟模块

现在我们将创建`alarm()`函数，该函数将使用`alarm_clock.py`代码。此代码将接受语音输入而非书面输入，并提供语音和文本两种输出。

打开你刚从书籍资源网站下载的`myalarm.py`文件，并在你的 Spyder 编辑器中打开它。该脚本将定义你的 VPA 将使用的`alarm()`函数，如清单 7-7 所示。

```python
import time

import arrow

from mypkg.mysay import print_say

## Define the Alarm() function
def alarm(v_inp):
    # Find the positions of the four indicators
    p1 = v_inp.find("alarm for")
    # ... (snip)
```

清单 7-7：本地`myalarm`模块的脚本

## 设置闹钟

现在你可以让你的 VPA 为你设置闹钟了。让我们仔细看看`vpa.py`中可以设置闹钟的部分：

```python
## ... (snip)
from mptpkg import alarm
## ... (snip)
        # Activate the alarm clock
        elif "alarm for" in inp and ("a.m." in inp or "p.m." in inp):
            alarm(inp)
            continue
## ... (snip)
```

首先，我们将本地`myalarm`模块中的`alarm()`函数导入到自制包`mptpkg`的脚本中。其次，在内部`while`循环中有一个`elif`分支，你可以在语音命令中包含`"alarm for"`以及`"a.m."`或`"p.m."`来激活闹钟。

运行`vpa.py`。你可以在唤醒 VPA 后设置闹钟。以下输出来自与脚本的一次交互，我的语音输入以粗体显示：

```
hello Python
How may I help you?
set an alarm for 8:38 a.m.
You just said set an alarm for 8:38 a.m.
OK, your alarm will go off at 8:38 AM!
Your alarm has gone off!
How may I help you?
## ... (snip)
```

> **动手试试**

运行`vpa.py`，唤醒你的 VPA，并设置一个一分钟后响铃的闹钟。

# 让你的 VPA 讲笑话

在本节中，你将学习如何让你的 VPA 讲笑话。你会找到一个好的笑话列表，然后创建一个笑话模块并将其导入到你的主脚本中，这样你的 VPA 就能用人类的声音给你讲笑话了。

## 创建你的笑话列表

你可以从许多资源创建笑话列表。我使用的是 Quick, Funny Jokes! 网站 (https://www.quickfunnyjokes.com/math.html)。

我选择了 15 个笑话，并将它们保存在计算机上一个名为`jokes.txt`的文件中。你可以使用任意数量的笑话，只要你也像我们这里一样将它们保存在一个单独的文本文件中。以下是我的 15 个笑话：

- 世界上有三种人——会数数的人和不会数数的人。

- 没有几何，生活就毫无意义。

- 写出一个厚底披萨的体积表达式，高度为`"a"`，半径为`"z"`。

- 两个随机变量在酒吧里聊天。它们以为自己是离散的，但我听到了它们连续的闲聊。

- 三分之二的人在分数方面有困难。

- 平行线有如此多的共同点……可惜它们永远不会相交。

- 数学就像爱情；一个简单的想法，但它可能会变得复杂。

- 亲爱的数学，请长大并解决你自己的问题；我厌倦了为你解决它们。

- 亲爱的代数，请停止要求我们找到你的 X。她永远不会回来了，也别问 Y。

- 老数学家从不死亡；他们只是失去了一些函数。

- 我非常不喜欢数学这门学科；然而，我对分数情有独钟。

- 恐惧症是对收敛序列的非理性恐惧。

- 哲学是一个有目标但没有规则的游戏。数学是一个有规则但没有目标的游戏。

- 将数学问题分类为线性和非线性，就像将宇宙分类为香蕉和非香蕉一样。

- 圆只是一个中间有洞的直的圆形线。

接下来，你将详细了解如何创建讲笑话模块。

## 创建笑话模块

在本节中，你将创建一个`joke()`函数。当调用该函数时，它会访问你计算机上的`jokes.txt`文件，获取其内容，将其分解为单个笑话并放入一个列表中。然后，它会从列表中随机选择一个笑话并大声读给你听。

我们将把脚本`myjoke.py`（如清单 7-8 所示）作为本地模块导入到你的 VPA 中。

```python
import random

from mypkg.mysay import print_say

## Define the joke() function
def joke():
    # Read the content from the file jokes.txt
    with open('../mypkg/jokes.txt','r') as f:
        content=f.read()
    # Split the content at double line breaks
    jokelist=content.split('\n\n')
    # Randomly selects a joke from the list
    joke=random.choice(jokelist)
    print_say(joke)
```

清单 7-8：创建笑话模块的脚本

在❶处，我们导入了`random`模块，我们将用它从列表中随机选择一个笑话。在❷处，我们开始定义`joke()`。

然后我们从`jokes.txt`读取内容，并将内容放入字符串变量`content`❸。请注意，由于我们将`jokes.txt`放在与主脚本不同的目录中，我们需要指定文件的路径，`../mypkg/`告诉 Python 该文件位于一个名为`mypkg`的并行文件夹中。

我们知道单个笑话之间用双换行符分隔，所以我们使用`split()`将文件内容分隔成单个字符串，并将它们放入列表`jokelist`❹。然后我们使用`random`模块中的`choice()`随机选择一个笑话❺。最后，脚本打印并大声说出选定的笑话❻。

## 讲笑话

现在你将把刚创建的笑话模块导入到你的 VPA 中，这样它就能用人类的声音给你讲笑话了。让我们仔细看看`vpa.py`中可以讲笑话的部分：

```python
## ... (snip)
from mptpkg import joke
## ... (snip)
## Activate the joke-telling functionality
elif "joke" in inp and "tell" in inp:
    joke()
    continue
## ... (snip)
```

我们首先从本地`mptpkg`模块中导入新创建的`myjoke`模块中的`joke()`函数。在 VPA 代码的内部`while`循环部分有一个`elif`分支，我们在其中告诉 VPA，如果你的语音命令中包含`"tell"`和`"joke"`，则激活讲笑话功能。

以下是与脚本`vpa.py`一次交互的结果，我的输入以粗体显示：

```
hello Python
How may I help you?
tell me a joke
You just said tell me a joke
I strongly dislike the subject of math; however, I am partial to fractions.
How may I help you?
## ... (snip)
```

> **动手试试**

HuffPost 网站有一个励志名言列表：https://www.huffpost.com/entry/100-motivational-quotes_t_b_4505356 创建一个名言模块来为你讲述名言，类似于你创建的笑话模块。

# 发送免提电子邮件

在本节中，我们将研究 100% 免提发送电子邮件的功能。你将首先学习如何使用 Python 中的书面命令发送电子邮件，以便你具备创建接受语音命令的电子邮件模块的技能集。之后，你将把电子邮件模块导入到你的 VPA 中，这样你就可以用语音发送电子邮件了。

## 使用书面命令发送电子邮件

在继续之前，你需要准备一些东西。

首先，你需要一个可以通过 Python 发送电子邮件的电子邮件帐户。此示例使用我的 Gmail 帐户`ukmarkliu@gmail.com`，你应该将其替换为你自己的电子邮件地址。

Gmail 和许多其他电子邮件提供商要求你申请一个单独的应用程序密码，这与你的常规电子邮件密码不同。例如，Google 帐户帮助页面显示了如何设置你的 Gmail 应用程序密码；请参阅`support.google.com/accounts/answer/185833?hl=en`。

在 Python 中发送电子邮件需要几个步骤。你首先需要连接到电子邮件提供商的简单邮件传输协议 (SMTP) 服务器。

SMTP 是用于发送电子邮件的互联网标准。建立连接后，你需要使用电子邮件地址和密码登录。然后，你将提供收件人的电子邮件地址、主题行和电子邮件内容。最后，你将要求 Python 发送实际的电子邮件。

`smtplib`模块位于 Python 标准库中，因此无需安装。你还需要至少一个电子邮件作为收件人的地址。你可以使用你自己的另一个电子邮件地址或向朋友索要。

脚本`emails.py`可以接受你的书面命令并使用 Python 发送电子邮件，如清单 7-9 所示。

```python
import smtplib

## Build a dictionary of names and emails
emails = {'mark':'mark.liu@uky.edu',
          'sarah':'Sarah email address here',
          'chris':'Chris email address here'}
## Different email providers have different domain name and port number
mysmt = smtplib.SMTP('smtp.gmail.com', 587)
mysmt.ehlo()
mysmt.starttls()
## Use your own login info; you may need an app password
mysmt.login('ukmarkliu@gmail.com', '{Your password here}')
## Ask for the name of the recipient
name=input('Who do you want to send the email to?\n')
email=emails[name]
print(f"You just said {name}.")
## Ask for the subject line
subline=input('What is the subject line?\n')
print(f"You just said {subline}.")
## Ask for the email content
content=input('What is the email content?\n')
print(f"You just said {content}.")
## Send the actual email
mysmt.sendmail('ukmarkliu@gmail.com', email,
               f'Subject: {subline}.\nHello, {content}.')
print('Ok, email sent')
mysmt.quit()
```

清单 7-9：创建电子邮件模块的脚本

我们导入`smtplib`模块并创建一个字典`emails`来匹配姓名和电子邮件地址❶。这样，当你输入一个人的名字时，脚本将从字典中检索相应的电子邮件。

在❷处，我们连接到 Gmail SMTP。如果你不使用 Gmail，你需要搜索你的电子邮件提供商的域名和端口号。如果你使用 Gmail，则无需更改。

然后我们开始与你的电子邮件服务器通信并启用传输层安全 (TLS) 加密❸。出于安全原因，脚本需要 TLS 加密。一旦连接建立，你需要使用电子邮件地址和密码登录，因此请确保将`ukmarkliu@gmail.com`替换为你自己的电子邮件地址。我在代码中屏蔽了我的 Gmail 密码。

脚本随后会请求几项信息以发送电子邮件❹。它首先请求收件人的姓名，你必须已经将该姓名存储在字典`emails`中，以便脚本检索❺。有了姓名后，脚本会从字典中检索电子邮件地址。然后它还会询问你电子邮件主题行❻和电子邮件内容❼，你需要在计算机屏幕右下角的 IPython 控制台中输入这些信息。

在❽处，我们使用`sendmail()`发送电子邮件，它接受三个输入：你的电子邮件地址；收件人的电子邮件地址；以及主题行和电子邮件内容，两者之间用换行转义字符`\n`分隔。

完成后，脚本将确认电子邮件已发送❾。自己尝试这个脚本，确保你能使用 Python 发送电子邮件。

接下来，我们将创建使用 Python 发送电子邮件的模块，然后将其添加到你的 VPA 中。

## 创建电子邮件模块

我们首先需要创建脚本`myemail.py`，用作 VPA 中的本地模块。在模块中，我们定义一个`email()`函数。一旦被调用，它将连接到你的电子邮件服务器，并要求你提供语音输入：收件人的姓名、主题行和电子邮件内容，然后才发送实际的电子邮件。



`myemail.py`的内容与`emails.py`类似，但有一些不同：脚本将通过语音和打印消息询问你输入；你需要使用语音输入而不是书面输入。这些差异在清单7-10中突出显示。

```
--snip--
from mptpkg import voice_to_text, print_say

## 定义email()函数
def email():
    # 构建姓名和电子邮件的字典
--snip--
    # 语音输入收件人的姓名
    print_say('你想给谁发送电子邮件？')
    name = voice_to_text().lower()
    email = emails[name]
    print_say(f"你刚才说了 {name}。")
    # 语音输入主题行
    print_say('主题行是什么？')
    subline = voice_to_text()
    print_say(f"你刚才说了 {subline}。")
    # 语音输入电子邮件内容
    print_say('电子邮件内容是什么？')
    content = voice_to_text()
    print_say(f"你刚才说了 {content}。")
    # 发送实际的电子邮件
    mysmt.sendmail('ukmarkliu@gmail.com', email,
```

```
f'Subject: {subline}.\nHello, {content}.'
{}
print_say('好的，电子邮件已发送。')
mysmt.quit()
```

清单7-10：创建本地`myemail`模块的脚本

如你所见，你需要从本地`mptpkg`包导入`voice_to_text()`来捕获你的语音输入，以口述收件人的姓名、电子邮件主题行和内容。你还需要从本地`mptpkg`包导入`print_say()`来打印和朗读消息。

现在模块已准备好导入到VPA脚本中。

#### 添加电子邮件功能

接下来，你需要将`email()`从`myemail.py`导入到你的VPA中，这样你就可以100%免提发送电子邮件。让我们放大`vpa.py`中可以发送电子邮件的部分：

```
--snip--
from mptpkg import email
--snip--
    # 激活发送电子邮件功能
    elif "email" in inp and "send" in inp:
        email()
        continue
--snip--
```

我们从本地`mptpkg`包导入本地`myemail`模块中的`email()`函数。有一个`elif`分支，你可以在其中激活发送电子邮件功能。

以下是与`vpa.py`交互的示例，我的语音输入以粗体显示。所有输出都会打印并朗读出来：

```
hello Python
How may I help you?
send an email
You just said send an email
Who do you want to send the email to?
mark
You just said mark.
What is the subject line?
this is from python
You just said from python.
What is the email content?
this email is sent using the Python programming language
You just said this email is sent using the Python programming language
Ok, email sent
How may I help you?
--snip--
```

首先，你应该唤醒你的VPA。在你说“发送电子邮件”后，电子邮件功能被激活。VPA随后会询问你收件人的姓名——我给出了我自己的姓名，我的肯塔基大学（UKY）电子邮件地址与之匹配。它还询问了主题行和电子邮件内容。一旦信息收集完毕，电子邮件就会发送，脚本退出电子邮件功能。

图7-1显示了我在UKY电子邮件账户中收到的结果。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_84_0.png)

使用Python脚本100%免提发送的电子邮件

> **试一试**

在`myemail.py`中放入你自己的电子邮件账户和密码。然后在字典`emails`中放入一个合法的电子邮件地址。唤醒你的VPA，并要求它向你的一个朋友发送电子邮件。

### 总结

在本章中，你学习了如何创建一个可以设置闹钟和计时器、讲笑话，甚至免提发送电子邮件的VPA！你用“Hello Python”唤醒你的VPA，然后给出指令以激活四个功能之一。本章教你如何创建一个新功能，将其制作成本地模块，并在主脚本中使用它。

在下一章中，你将学习如何使用`WolframAlpha` API来利用该网站上庞大的知识空间，这样你的VPA将能够回答（几乎）任何问题。

### 章末练习

1. 编写一个脚本，打印出一条消息，大声说出今天的日期和时间，格式为“今天是2021年9月8日，现在时间是上午09:03:07。”

2. 修改`wakeup.py`，使得结束脚本`vpa.py`的唯一方式是说“退出脚本。”

## 8

### 全知全能的VPA

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_86_0.png)

我们在第7章创建的VPA可以为你设置计时器或闹钟、讲笑话或发送电子邮件。我们将升级它，这样你就可以询问它几乎任何事情，包括每日新闻和天气、汽油价格和旅行信息，并利用关于科学、数学、历史和社会的几乎无限的知识。

在本章中，你将利用计算引擎`WolframAlpha`中庞大的知识库，并在`WolframAlpha`无法提供时使用维基百科作为备份。如果两个网站都无法回答，你的VPA会告诉你：“我还在学习，目前还不知道答案。”这样，你的VPA就完成了，能够回答几乎任何问题。

在开始之前，为本章设置文件夹`/mpt/ch08/`。一如既往，本章的所有脚本都可在本书的资源页面上找到。

#### 新技能

- 在你的Python代码中使用API

- 探索`WolframAlpha`中的知识领域

- 使用`try`和`except`将一个来源作为另一个来源的备份

- 为你的VPA创建全知全能的功能

### 从WolframAlpha获取答案

*WolframAlpha*是一个计算知识引擎，提供在线事实查询服务，重点是数值和计算能力，特别是在科学和技术领域。在本节中，你将学习如何通过其API从`WolframAlpha`获取答案，然后编写一个Python脚本来检索信息。

### 申请API密钥

第一步是申请API密钥。`WolframAlpha`每月免费提供最多2000次非商业API调用。访问`https://account.wolfram.com/login/create`并完成创建账户的步骤，如图8-1所示。

> 注意：`WolframAlpha`网站可能会更改。你看到的内容以及API申请流程可能与此处的说明略有不同。在这种情况下，请按照网站上的说明操作。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_87_0.png)

点击**创建Wolfram ID**，然后登录。Wolfram ID本身只提供浏览器访问权限，因此我们需要获取AppID以使用Python进行查询访问。在`https://products.wolframalpha.com/api/`申请API，并点击左下角的**获取API访问权限**，如图8-2所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_88_0.png)

图8-2：在`WolframAlpha`申请API。

应该会弹出一个小对话框，如图8-3所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_88_1.png)

图8-3：在`WolframAlpha`获取新AppID窗口。

填写应用程序名称和描述信息，然后点击**获取AppID**。例如，你可以输入**虚拟助手**作为应用程序名称，在描述字段中输入**学习用Python构建我自己的虚拟个人助手**。



之后，你的`AppID`应该会出现在一个弹出窗口中。你需要点击**确定**以激活`AppID`。密钥将是一长串唯一字符，用于区分你和其他用户，类似于`HG********************`。



不要在点击弹出窗口的“确定”按钮之前，简单地复制并在Python中使用你的`AppID`。除非你点击“确定”按钮，否则你的`AppID`不会被激活。

### 检索信息

一旦你获得了`WolframAlpha` API，你就可以使用Python脚本发送查询并从`WolframAlpha`获取答案。你必须首先在你的计算机上安装第三方`wolframalpha`模块。前往你的Anaconda提示符（Windows）或终端（Mac或Linux），并激活虚拟`chatting`环境；然后在命令行运行以下命令：

```
pip install wolframalpha
```

按照说明完成安装。

清单8-1中的`wolfram.py`脚本通过使用文本输入从`WolframAlpha`检索信息。

```
## Import the wolframalpha module
import wolframalpha

## Enter your own WolframAlpha APIkey below
APIkey = "{your WolframAlpha APIkey}"
wolf = wolframalpha.Client(APIkey)
## Enter your query
inp=input("What do you want to know from WolframAlpha?\n")
## Send your query to WolframAlpha and get a response
response = wolf.query(inp)
## Retrieve the text from the response
res = next(response.results).text
## Print out the response
print(res)
```

清单8-1：脚本`wolfram.py`的Python代码

我们首先导入`wolframalpha`模块。将你之前检索到的API密钥作为`APIkey`变量的值输入❶。没有它，脚本将无法工作。

然后你使用你的`AppID`创建客户端❷。在❸处，脚本向用户询问要发送给`WolframAlpha`的查询，用户将在你的Spyder IDE右下角面板的IPython控制台中输入。

在❹处，我们将查询发送给`WolframAlpha`并检索结果对象，将其保存在变量`response`中。结果对象包含一个生成器对象中的结果集合。*生成器函数*是构建迭代器的一种便捷快捷方式，有时用于避免在短期内存（RAM）中保留大量数据。你可以从网络上的权威来源（例如，*https://wiki.python.org/moin/Generators*）了解更多关于生成器的信息。这就是为什么我们使用内置函数`next()`来遍历结果对象中来自`WolframAlpha`的不同答案组，并获取答案的文本部分❺。有关`wolframalpha`模块查询过程如何工作的详细描述，请参见`https://pypi.org/project/wolframalpha/`。最后，提取的文本被打印出来。

以下是与`wolfram.py`的一个简单交互，我的文本输入以粗体显示：

```
What do you want to know from WolframAlpha?
**How many states are in the USA?**
50
```

如你所见，`WolframAlpha`给了我一个正确而简洁的答案。

### 探索不同知识领域

`WolframAlpha`可以为各种领域提供信息，因此在将API添加到你的VPA之前，我们将用一些东西来测试`wolfram.py`，比如天气、常识、科学和数学。

### 实时信息

`WolframAlpha`提供实时信息，例如你所在地区现在的室外温度。以下是与脚本`wolfram.py`的一次交互，我的输入以粗体显示：

```
What do you want to know from WolframAlpha?
**What is the temperature outside right now?**
87 °F
(2 hours 21 minutes ago)
```

脚本告诉你华氏温度以及自信息获取以来经过的时间。`WolframAlpha`通过查看与你的IP地址关联的位置来获取你的本地信息。如果你有一个活跃的虚拟专用网络（VPN），你的本地信息将是VPN提供商所在位置的信息。

你也可以获取特定日期特定地点的天气预报，如下所示：

```
What do you want to know from WolframAlpha?
**What is the weather forecast for Chicago in 2 days?**
between 70 °F and 74 °F
rain (very early morning) | clear (all day)
```

你可以检查其他实时信息，如当地汽油价格或当前的美国通货膨胀率：

```
What do you want to know from WolframAlpha?
**What is the current gas price?**
$2.548/gal (US dollars per gallon) (Monday, February 8, 2021)
```

> 试一试

使用`wolfram.py`找出以下信息：

- 你居住地现在的室外温度

- 你所在州的人口

- 你所在地区的汽油价格

### 一般性问题

你可以询问一般性知识问题，例如一茶匙有多少杯，如何将华氏度转换为摄氏度，地区销售税率或州首府等等：

```
What do you want to know from WolframAlpha?
**How many yards are in a mile?**
1760 yards
```

```
What do you want to know from WolframAlpha?
**What's the capital of West Virginia?**
Charleston, West Virginia, United States
```

```
What do you want to know from WolframAlpha?
**What is the calorie expenditure walking an hour at 5 miles per hour?**
energy expenditure | 366 Cal (dietary calories)
fat burned | 0.1 lb (pounds)
oxygen consumption | 19.3 gallons
metabolic equivalent | 4.8 metabolic equivalents
(estimates based on CDC standards)
```

```
What do you want to know from WolframAlpha?
**What is the speed of light?**
2.998×10^8 m/s (meters per second)
```

`WolframAlpha`从各种来源收集信息，例如CIA的*《世界概况》*和*《美国地质调查局》*，因此它拥有全面的历史事实数据。你可以询问关于历史事件、人物或事实的问题，例如汽车安全气囊是何时发明的：

```
What do you want to know from WolframAlpha?
**When was the airbag invented**
1941
```

你甚至可以使用`define`将`WolframAlpha`用作字典，如下所示：

```
What do you want to know from WolframAlpha?
**Define obliterate**
1 | verb | mark for deletion, rub off, or erase
2 | verb | make undecipherable or imperceptible by obscuring or concealing
3 | verb | remove completely from recognition or memory
4 | verb | do away with completely, without leaving a trace
5 | adjective | reduced to nothingness
(5 meanings)
```

### 试一试

使用`wolfram.py`找出以下信息：

- 一加仑有多少升

- 你所在州的首府

- 单词`diligence`的含义

- 比尔·盖茨的净资产

- 参加第一次世界大战的国家

### 数学计算

`WolframAlpha`可以回答你在数学、科学和技术领域的问题，从小学数学到微积分，再到微分方程。

例如，如果你想将125转换为二进制，你可以按如下方式使用`wolfram.py`：

```
What do you want to know from WolframAlpha?
convert 125 to binary
1111101_2
```

输出末尾的2表示响应是二进制格式。`WolframAlpha`还可以回答你关于个人理财的问题，如抵押贷款支付、信用卡计算和州税。例如，要计算你的每月抵押贷款支付额，你只需要提供三条信息：贷款金额、利率和贷款期限，你就会得到答案：

```
What do you want to know from WolframAlpha?
mortgage $150,000 6.5% 30 years
monthly payment | $948
```

使用关键字`mortgage`，你告诉脚本贷款金额`$150,000`，利率`6.5%`，这是一个30年的抵押贷款。要知道，你查询的格式并不重要——你不需要在数字中使用逗号，你可以以任何顺序提供参数，脚本应该能理解。

### 试一试

使用`wolfram.py`找出以下信息：

- 如果贷款金额为`$350,000`，利率为`3%`，贷款期限为15年，每月的抵押贷款支付额是多少

- 你所在州的销售税率

- 100以下的所有质数

- 元素周期表中最重的金属

### 为你的VPA添加一个“万事通”功能

我们的目标是为你在第7章创建的当前VPA添加一个“万事通”功能。我们将主要依靠`WolframAlpha`来回答你的问题，但也有一些问题是`WolframAlpha`无法回答的。在这种情况下，我们将在`Wikipedia`中搜索。如果`Wikipedia`也无法提供答案，VPA将让你知道它没有答案。

要使用下一个脚本，请确保在激活虚拟环境的情况下安装以下包：

```
pip install wikipedia
```

### WolframAlpha无法回答的问题

尽管`WolframAlpha`拥有庞大的知识库，但它并不知道所有问题的答案。`Wikipedia`在某些领域可以提供比`WolframAlpha`更多的答案，尤其是对于一般性参考问题。例如，如果你在`wolfram.py`中输入**University of Kentucky**作为查询，脚本将引发`StopIteration`异常。这是因为`next()`在任何答案组中都找不到结果。

另一方面，如果你运行第5章的脚本`wiki.py`，并输入**University of Kentucky**作为查询，你将得到以下输出：

> The University of Kentucky (UK) is a public university in Lexington, Kentucky. Founded in 1865 by John Bryan Bowman as the Agricultural and Mechanical College of Kentucky

--snip--

`Wikipedia`也无法回答你所有的问题。例如，如果你在`wiki.py`中输入**how many people live outside the earth**作为查询，API将引发`PageError`异常，导致此版本的脚本以错误状态突然结束。

我们将通过编写一个脚本来改进我们的程序，该脚本首先查询`WolframAlpha`，如果没有找到结果，它将查询`Wikipedia`。如果在那里也得不到答案，脚本将打印出消息“我还在学习。我还没有”。还不知道你问题的答案。我们将通过将这些外部API的调用放在`try`块中，并在`except`块中处理异常来处理它们引发的错误。

前往本书的资源页面，下载`know_all.py`，并将其保存在你的项目文件夹中。此脚本如清单8-2所示。

```python
import wolframalpha
import wikipedia

## You must put your WolframAlpha APIkey below
APIkey = "{your WolframAlpha appID here}"
wolf = wolframalpha.Client(APIkey)

while True:
    # Put your question here
    inp=input("What do you want to know?\n")
    # Stop the loop if you type in "done"
    if inp=="done":
        break
    # Look for answer in Wolfram Alpha
    res = wolf.query(inp)
    # Use try and except to handle errors
    try:
        print(next(res.results).text)
    except:
        # If no answer, try Wikipedia
        try:
            ans=wikipedia.summary(inp)
            print(ans[0:200])
        except:
            # If still no answer
            print('I am still learning. I don\'t know the answer to your question yet')
```

*清单8-2：脚本`know_all.py`的Python代码*

我们首先导入`wolframalpha`和`wikipedia`两个模块。在❶处，你应该在脚本中放入你自己的`WolframAlpha` AppID才能使其工作。然后我们将脚本放入一个无限`while`循环❷中。在每次迭代中，它会将你的文本输入作为查询❸。如果你输入单词`done`❹，`while`循环停止，脚本结束。

脚本首先将查询发送到`WolframAlpha`❺。我们使用`try`和`except`来处理`WolframAlpha`的API可能引发的任何错误❻。如果`WolframAlpha`没有返回答案❼，脚本会将相同的查询发送到`Wikipedia`❽。如果`Wikipedia`也没有找到答案❾，脚本会打印`I am still learning. I don't know the answer to your question yet`。

现在，如果你运行脚本`know_all.py`，并输入**University of Kentucky**和**How many people live outside the earth?**作为两个查询，你将得到以下输出：

```
What do you want to know?
**University of Kentucky**
The University of Kentucky (UK) is a public university in Lexington, Kentucky.
Founded in 1865 by John Bryan Bowman as the Agricultural and Mechanical College of Kentucky, the university is one of the
```

```
What do you want to know?
**How many people live outside the earth?**

I am still learning. I don't know the answer to your question yet
```

```
What do you want to know?
done
```

如你所见，脚本从未崩溃，并为第一个查询提供了结果，但没有为第二个提供。

> **动手试试**

>

> 尝试使用两个脚本`wiki.py`和`wolfram.py`问三个问题：一个在`WolframAlpha`中有答案，一个在`Wikipedia`中有答案但`WolframAlpha`中没有，还有一个在两者中都没有答案。运行脚本`know_all.py`，将这三个问题作为查询输入，看看会发生什么。

### 创建 myknowall 模块

现在我们将创建`know_all()`函数，该函数将使用脚本`myknowall.py`，但这次将接受语音命令而不是书面命令，并且将同时打印和朗读响应，而不仅仅是打印消息。

从本书的资源下载`myknowall.py`并将其保存在你的本地包文件夹`/mpt/mptpkg/`中。由于我们将它用作本地包中的本地模块之一，请确保将其保存在本地包文件夹中，而不是章节文件夹中。该脚本将定义你的VPA将使用的函数`know_all()`，如清单8-3所示的简略格式。



# 使用海龟模块进行图形与动画

接下来几章的目标是构建语音控制的图形游戏，例如井字棋、四子棋和猜单词游戏。你将在`turtle`模块中完成所有这些。

在本章中，你不会涉及语音交互。相反，你将学习`turtle`模块的基本命令，这些命令将让你设置海龟屏幕、绘制形状并创建动画。你将在接下来的几章中运用这些技能来构建语音控制游戏。

开始之前，请为本章设置文件夹`/mpt/ch09/`。一如既往，本章的所有脚本都可在本书的资源页面找到，*https://www.nostarch.com/makepythontalk/*。

## 新技能

- `turtle`模块入门
- 学习前进/后退以及右转/左转等移动操作
- 创建基本形状，如点、三角形、矩形和网格线
- 创建动画效果
- 使用多个海龟

## 基本命令

`turtle`模块允许我们使用一个机器海龟在画布上绘制形状和创建动画。海龟模仿了人们在物理画布上绘画的方式，但我们使用命令来移动海龟并创建绘图。

就其底层图形而言，`turtle`模块使用了`tkinter`模块，这是Python事实上的标准图形用户界面（GUI）包。`turtle`和`tkinter`都在Python标准库中，因此无需安装它们。

海龟图形发明于1960年代，比Python语言早了三十年。`turtle`模块允许Python程序员利用海龟图形的许多特性。首先是其简单性：`turtle`比其他游戏模块如`pygame`或`tkinter`更容易学习。`turtle`模块也很直观，通过操作画布（即屏幕）上的画笔，可以轻松创建图片和形状。

`turtle`模块也更适合语音激活。与其他游戏模块不同，它们通常运行一个游戏循环，速度太快而无法捕获语音命令，`turtle`脚本不需要游戏循环。这使得语音控制游戏成为可能。

## 创建海龟屏幕

要使用`turtle`，你需要创建一个海龟屏幕来包含脚本中的所有对象。以下脚本向你展示了一个简单的海龟屏幕示例。在Spyder中输入以下代码行，并将脚本保存为`set_up_screen.py`：

```python
import turtle as t

t.Screen()
t.setup(600,500,100,200)
t.bgcolor('SpringGreen3')
t.title('Setting Up a Screen with Turtle Graphics')
t.done()
t.bye()
```

我们导入`turtle`模块并给它一个简短的别名`t`。这是简短别名模块名有益的一种情况，因为我们将频繁调用模块中的多个函数。因此，我们只需要在所有函数前使用`t.`而不是`turtle.`。

在❶处，我们使用`Screen()`创建一个屏幕，它不需要参数。然后我们使用`setup()`来指定屏幕的大小和位置❷。四个参数依次是屏幕宽度、屏幕高度、距离计算机屏幕左上角的水平距离和垂直距离。我们的屏幕将是600像素宽、500像素高，距离计算机屏幕左边缘100像素，距离上边缘200像素。

在❸处，我们使用`bgcolor()`为海龟屏幕设置背景色。`turtle`模块提供了广泛的色彩，包括棕色、黑色、灰色、白色、黄色、金色、橙色、红色、紫色、海军蓝、蓝色、浅蓝色、深蓝色、青色、绿松石色、浅绿色、绿色和深绿色。

> **注意** 要获取`turtle`和`tkinter`模块中更全面的颜色列表，请参阅 https://www.tcl.tk/man/tcl8.4/TkCmd/colors.htm。

在❹处，我们为屏幕设置一个标题，你将在顶部海龟图形符号旁边看到它（图9-1）。

`done()`命令❺告诉脚本开始事件，这是屏幕上对象可以被动画化的方式。`bye()`告诉脚本在你点击X符号时退出`turtle`。

屏幕应类似于图9-1。

![图 9-1：设置屏幕的大小、背景色和标题。](img/5c4d6d980b79c0d1c6e3676f3057f7ea_100_0.png)

海龟屏幕使用*笛卡尔*坐标系，中心坐标为(x = 0, y = 0)。x值从左到右增加，y值从下到上增加，就像我们在高中数学中学到的二维平面一样。

> 在`turtle`中，点(x = 0, y = 0)位于屏幕中心。这与大多数其他图形模块如`pygame`或`tkinter`不同，它们的点(x = 0, y = 0)位于左上角。

## 创建移动

在早期，海龟光标实际上是一个在屏幕上移动的海龟图片。现在，你看到一个小箭头作为默认形状代替了海龟。海龟有三个属性：位置、方向和一支画笔。你可以调整画笔的颜色和宽度，并决定是将画笔放在平面上，以便海龟移动时路径被标记，还是将其抬起，以便移动不被跟踪。

在查看模块中的各种移动之前，让我们先看一个实际的绘图。在Spyder编辑器中输入清单9-1所示的代码，并将其保存为`show_turtle.py`到你的章节文件夹中。

```python
import turtle as t

t.Screen()
t.setup(600,500,100,200)
t.bgcolor('SpringGreen')
t.title('Show Turtle')
t.shape('turtle')
t.forward(200)
t.right(90)
t.up()
t.forward(100)
t.done()
t.bye()
```

清单9-1：在`turtle`模块中显示海龟

在❶处，我们将光标的形状改回原始的海龟形状，如图9-2所示。如果你运行脚本，你会看到海龟从位置(x = 0, y = 0)开始，面向右。它向前移动200像素❷，默认画笔位置是放下的，因此这次移动在画布上画了一条线。我们将海龟向右转90度❸，并在向前移动100像素❺之前抬起画笔❹。这次，画布上没有画线，因为画笔没有接触画布。

> 自己试试看

使用F9键在`show_turtle.py`中逐行运行代码。观察屏幕上的变化和移动。

![图 9-2：海龟在画布上移动以进行绘图。](img/5c4d6d980b79c0d1c6e3676f3057f7ea_102_0.png)

现在我们将详细讨论`turtle`模块中一些对我们的项目有用的基本移动。

## `forward()`和`backward()`函数

`forward()`函数告诉海龟在屏幕上向前移动指定的像素数。`backward()`函数则向后做同样的事情。在Spyder编辑器中输入清单9-2所示的代码，并将其保存为`forward_backward.py`到你的章节文件夹中。

```python
import turtle as t

t.Screen()
t.setup(600,500,100,200)
t.bgcolor('blue')
t.title('Movements in Turtle Graphics')
t.forward(200)
t.backward(300)
t.done()
t.bye()
```

清单9-2：`turtle`模块中的基本移动

我们设置了具有不同背景色和标题的屏幕。在❶处，海龟向前移动200像素。海龟的默认起始位置是(x = 0, y = 0)，面向右，因此向前移动200像素使海龟到达点(x = 200, y = 0)。

在❶处，海龟从点(x = 200, y = 0)向后移动300像素，最终到达(x = −100, y = 0)。

> ### 在SPYDER中调整海龟

当你在Spyder中运行`turtle`脚本时，海龟脚本在同一个IPython控制台实例中多次运行后会因Terminator错误而崩溃。这是Spyder中`turtle`脚本的一个已知问题。为了避免崩溃和错误消息，从脚本`left_right.py`开始，我们将在本书的剩余部分使用`try`和`except`。

## `left()`和`right()`函数

`left()`或`right()`函数改变海龟面向的方向。作为参数，我们给出要移动的角度度数。例如，90度使海龟垂直于原始方向。360度使海龟转一整圈，从而回到原始方向。

清单9-3中的脚本`left_right.py`展示了`left()`和`right()`函数的工作原理。

```python
import turtle as t

t.Screen()
t.setup(600,500,100,200)
t.bgcolor('light blue')
t.title('Python Turtle Graphics')
t.pensize(5)
t.right(30)
t.forward(200)
t.left(30)
t.backward(400)
t.left(90)
t.pencolor('red')
t.forward(200)
t.done()
try:
    t.bye()
except Terminator:
    print('exit turtle')
```

清单9-3：`left_right.py`的Python代码

`pensize()`函数指定海龟绘制线条的粗细❶。默认值是1像素。这里我们将画笔大小设置为5像素。在❷处，我们告诉海龟向右转30度。在❸处，我们让海龟向前移动200像素。然后我们将海龟向左转30度❹并向后移动400像素❺。

## `goto()`函数

`goto()`函数用于指示海龟移动到屏幕上的指定点。结合`up()`和`down()`函数，可以绘制直线和虚线。`up()`函数表示海龟笔不接触画布，因此移动时不会绘制。`down()`函数则将笔放在画布上，从而进行绘制。

如果海龟笔处于`down`状态，`goto()`会在当前位置和指定位置之间绘制一条直线。然而，如果海龟笔处于`up`状态，`goto()`不会在屏幕上绘制任何内容，而只是将海龟从当前位置移动到指定位置。通过绘制一系列中间有间隔的短线段，可以创建虚线。

输入清单9-4中的脚本`create_lines.py`。

```python
import turtle as t

t.Screen()
t.setup(600,500,100,200)
t.bgcolor('lightgreen')
t.title('Python Turtle Graphics')
t.pensize(6)
t.goto(200,100)
t.up()
t.pencolor('blue')
for i in range(8):
    t.goto(-200+50*i,-150)
    t.down()
    t.goto(-200+50*i+30,-150)
    t.up()
t.hideturtle()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-4：`create_lines.py`的Python代码

在❶处，我们告诉海龟移动到(x = 200, y = 100)。默认情况下，海龟处于`down`状态，起始位置是(x = 0, y = 0)，因此`goto(200,100)`会在点(0, 0)和(200, 100)之间绘制一条线，如图9-4所示。

在❷处，脚本告诉海龟抬起笔，这样当海龟移动到另一个点时，屏幕上不会绘制线条。然后我们将笔的颜色更改为蓝色❸。在❹处，我们开始一个`for`循环。在每次迭代中，海龟移动到一个点，放下笔，然后向右移动30像素到另一个点。这会留下一个30像素长的短划线，重复八次，中间留有间隔。

`hideturtle()`函数隐藏海龟，这样黑色的箭头光标就不会显示在屏幕上❺。

运行脚本，你应该会看到一个类似于图9-4的屏幕。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_105_0.png)

图9-4：在`turtle`模块中使用`goto()`函数创建线条。

> 动手试试

运行`create_lines.py`，然后在现有八段虚线上方100像素处添加另一条八段虚线。

## 基本形状



`turtle`模块有几个内置形状，包括常用的`dot()`函数，用于创建一个点。你还将学习如何创建基本形状，如三角形、正方形和网格线。

## 使用`dot()`函数

`dot()`函数创建一个具有指定直径和颜色的点。例如，命令`dot(30, 'red')`创建一个直径为30像素的红点。我们将在井字棋和四子棋游戏中使用它来创建游戏棋子。

清单9-5，`dots.py`，展示了`dot()`函数的工作原理。

```python
import turtle as t

t.Screen()
t.setup(600,500,100,200)
t.bgcolor('lightgreen')
t.title('Python Turtle Graphics')
❶ t.up()
❷ t.goto(150,100)
❸ t.dot(120, 'red')
t.goto(-150,100)
t.dot(135, 'yellow')
❹ t.goto(150,-100)
t.dot(125, 'blue')
t.goto(-150,-100)
t.dot(140, 'green')
t.hideturtle()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-5：`dots.py`的Python代码

首先我们抬起笔❶。然后我们移动到点(150, 100)❷。我们告诉海龟在点(150, 100)周围放置一个直径为120像素的红点❸。

接下来，我们将海龟移动到(−150, 100)并绘制一个直径为135像素的黄点。请注意，由于笔已经抬起，你不需要再次使用`up()`。即使笔抬起，海龟仍然可以绘制点。

从❶开始，海龟移动到(150, −100)并绘制一个直径为125像素的蓝点。然后它移动到(−150, −100)并绘制一个直径为140像素的绿点。图9-5展示了结果。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_107_0.png)

图9-5：在`turtle`模块中创建点。

## 绘制你自己的形状

你也可以在`turtle`模块中绘制自己的形状。我们将在这里看一些基本形状。

### 三角形

创建三角形最简单的方法是使用`goto()`。清单9-6，`triangle.py`，绘制了一个顶点在(−50, −50)、(50, −50)和(0, 100)的三角形。

```python
from turtle import *

Screen()
setup(600,500,100,200)
bgcolor('springgreen3')
title('Python Turtle Graphics')
hideturtle()
tracer(False)
❶ pencolor('blue')
pensize(5)
up()
❷ goto(-50,-50)
❸ down()
❹ goto(50,-50)
❺ goto(0,100)
❻ goto(-50,-50)
update()
done()
try:
    bye()
except Terminator:
    pass
```

清单9-6：`triangle.py`的Python代码

`tracer()`函数告诉脚本是否追踪海龟的移动。默认值是`tracer(True)`，这意味着脚本会逐步向你展示海龟的移动。当海龟笔绘制东西时，你会看到绘画过程，一笔接一笔。如果我们使用`tracer(False)`，则会直接打印最终的绘图，但脚本不会显示中间步骤。

我们将笔的颜色更改为蓝色❶，大小设置为5。我们抬起笔并移动到点(-50, -50)❷，然后放下笔❸并移动到点(50, -50)❹。这形成了三角形的第一条边。笔放下后，我们让海龟移动到点(0, 100)❺，形成第二条边。当我们将它送回点(-50, -50)❻以完成三角形时，底边就绘制好了。

请注意，由于我们使用了命令`tracer(False)`来不显示每个渐进的绘图步骤（从而节省时间），我们需要在脚本末尾放置`update()`来显示最终的绘图。图9-6展示了完成的图片。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_108_0.png)

> 动手试试

运行`triangle.py`，并添加另一个三角形，其三个顶点分别为：(−100, −100)、(100, 100)和(0, 150)。

### 矩形

我们可以像绘制三角形一样使用`goto()`来绘制矩形，但也可以使用`forward()`和`left()`。在许多情况下，使用`goto()`函数或`forward()`和`left()`函数可以达到相同的目标。如果你知道目标的坐标，`goto()`更容易；如果你知道两点之间的距离，方向函数更容易。

在这里，我们将使用`forward()`和`left()`。你将在第xx页的“章末练习”中通过使用`goto()`达到相同的结果。

我们将绘制一个顶点为(0, 0)、(200, 0)、(200, 100)和(0, 100)的矩形。输入清单9-7中所示的脚本`rectangle.py`。

```python
import turtle as t

## Set up the screen
t.Screen()
t.setup(600,500,100,200)
t.bgcolor('green')
t.title('Python Turtle Graphics')
t.hideturtle()
t.tracer(False)
t.pensize(6)
## Draw the first side
t.forward(200)
t.left(90)
## Draw the second side
t.forward(100)
t.left(90)
## Draw the third side
t.forward(200)
t.left(90)
## Finish the rectangle
t.forward(100)
t.update()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-7：`rectangle.py`的Python代码

我们首先设置屏幕。在❶处，我们将笔的大小设置为6。我们没有指定笔的颜色，因此将使用默认的黑色。在❷处，海龟从初始位置(0, 0)向前移动200像素，形成矩形的第一条边。

在❸处，海龟向左转90度，使其朝上，然后向前移动100像素❹形成第二条边。然后我们让海龟向左转90度❺，使其朝西，并向前移动200像素绘制第三条边❻。矩形的最后一条边以类似方式形成。

输出如图9-7所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_110_0.png)

图9-7：在`turtle`模块中绘制矩形。

我们将使用这个矩形绘制技巧来为即将到来的游戏创建一个棋盘。

### 绘制网格线

像井字棋和四子棋这样的游戏使用网格。我们可以通过绘制正方形来简单地制作一个网格。在这里，我们将绘制一个有六行七列的游戏板；水平线将比垂直线更细、更浅，以匹配我们在四子棋游戏中将要做的。输入清单9-8中`grid_lines.py`的代码。

```python
import turtle as t

## Set up the screen
t.Screen()
```

### 动画

在本节中，你将学习如何使用`clear()`和`update()`来清除当前图像并替换为下一帧，从而创建动画。

#### 动画的工作原理

`clear()`函数会擦除海龟在屏幕上绘制的所有内容。然后你可以重新绘制对象，并使用`update()`将它们显示在屏幕上。如果你重复执行此操作，图像的快速替换将产生动画效果。

我们将通过制作一个简单的时钟来探索动画，如清单9-9中的`turtle_clock.py`所示。

```python
import turtle as t
import time

import arrow

## Set up the screen.
t.setup(800,600, 10, 70)
t.tracer(False)
t.bgcolor('lightgreen')
t.hideturtle()
## Put the script in an infinite loop
while True:
    # Clear the screen
    t.clear()
    # Obtain the current time
    current_time = arrow.utcnow().format('hh:mm:ss A')
    t.color('blue')
    t.up()
    t.goto(-300,50)
    # Write the first line of text
    t.write('The Current Time Is\n',font=('Arial',50,'normal'))
    t.color('red')
    t.goto(-300,-100)
    # Write what time it is
    t.write(current_time,font=('Arial',80,'normal'))
    time.sleep(1)
    # Put everything on screen
    t.update()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-9：`turtle_clock.py`的Python代码

我们导入模块并设置屏幕。在❶处，我们开始一个无限循环。在每次迭代中，脚本首先使用`clear()`❷擦除屏幕上的所有内容。然后我们使用`arrow`模块获取当前时间，并将值存储在变量`CurrentTime`❸中。

`turtle`模块中的`write()`函数在屏幕上书写文本。它接受要显示的文本作为第一个参数，要使用的字体作为第二个参数。在❹处，我们用蓝色将"The Current Time Is"写到屏幕上。在❺处，脚本用红色书写当前时间。

脚本随后暂停一秒，并使用`update()`❻确保所有新绘制的内容都已更新。如果你运行该脚本，你会注意到时间每秒都在变化（图9-9）。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_113_0.png)

图9-9：在`turtle`模块中创建动画。

我们将经常使用这种方法在各种游戏中创建动画。

> **动手试试**

运行`turtle_clock.py`。然后修改脚本，将"The Current Time Is"替换为从`arrow`模块获取的当前日期，格式为"January 01, 2021"。

### 使用多个海龟

现在我们将看看如何同时使用两个海龟——相当于使用两支笔。在第12章中，当我们创建猜单词游戏时，我们将使用一个海龟在游戏板上创建金币，另一个海龟来计算玩家剩余的次数。每当玩家猜错一个字母时，我们将擦除之前的数字并更改为新数字。如果我们只使用一个海龟，所有内容，包括金币图像，都将被擦除。如果我们使用第二个海龟，我们可以保持其他所有内容在屏幕上，只更改第二个海龟绘制的内容。

在清单9-10`two_turtles.py`中，我们将使用一个海龟绘制一个正方形，另一个在它下方书写内容。

```python
import turtle as t

## Set up the screen
t.setup(810,710, 10, 70)
t.tracer(False)
t.hideturtle()
t.bgcolor('lightgreen')
t.color('blue')
t.pensize(5)
t.up()
t.goto(-200,-100)
t.down()
t.forward(400)
t.left(90)
t.forward(400)
t.left(90)
t.forward(400)
t.left(90)
t.forward(400)
## Create a second turtle
msg = t.Turtle()
msg.hideturtle()
msg.up()
msg.color('red')
msg.goto(-300,-200)
msg.write('this is written by the second turtle',font=('Arial',30,'normal'))
t.update()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-10：`two_turtles.py`的Python代码

我们从`turtle`模块导入所有函数，并设置一个大小为810 x 710像素的屏幕。从❶开始，我们在屏幕中央绘制一个蓝色正方形，类似于我们绘制矩形的方式，但所有边的长度相同。

在❷处，我们使用`Turtle()`创建第二个海龟并将其命名为`msg`。我们告诉脚本隐藏第二个海龟❸。

第二个海龟`msg`抬起画笔❹，将颜色更改为红色❺，移动到(0, -200)，并书写消息"Written by the second turtle"❻。`update()`函数刷新屏幕以绘制两个海龟创建的所有内容，如图9-10所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_115_0.png)

图9-10：使用两个海龟创建的屏幕

> **动手试试**

运行`two_turtles.py`，然后修改它以添加第三个海龟。使用新的海龟在屏幕底部书写一条消息。

## 总结

在本章中，你学习了`turtle`模块的基础知识。你首先学习了如何设置海龟屏幕，然后进行了基本的移动，如前进、后退、左转和右转。你使用内置函数和基本移动命令创建了各种形状。

最后，你学习了如何在`turtle`模块中使用`clear()`和`update()`函数创建动画效果。在接下来的几章中，你将学习如何使用这些技能创建语音控制的图形游戏。

## 章节练习

1. 修改`set_up_screen.py`，使屏幕宽度为500像素，高度为400像素，背景颜色为蓝色，标题为`Modified Screen`。

2. 修改`forward_backward.py`，使海龟先向后移动100像素，然后向前移动250像素。

3. 修改`dots.py`，使其仅在点(-100, -100)和(100, 100)处有两个直径为60的浅绿色圆点。

4. 修改`triangle.py`，使三角形的三条边为红色，粗细为3。

5. 使用`goto()`复制`rectangle.py`中的结果。不允许使用`forward()`、`backward()`、`left()`或`right()`函数。

## 10

### 井字棋

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_118_0.png)

在本章中，你将构建一个语音控制的井字棋游戏，以实践你所有的新技能。你将绘制一个带有蓝色和白色游戏棋子的游戏板，禁止无效移动，并检测玩家是否获胜。然后你将添加语音识别和文本转语音功能，并设置游戏，让你与自己的电脑对战。

像往常一样，本章的所有脚本都可在本书的资源页面www.nostarch.com/makepythontalk/上找到。开始之前，请为本章设置文件夹`/mpt/ch10/`。

#### 新技能

- 在`turtle`模块中使用鼠标点击

- 将坐标转换为游戏板上的单元格编号

- 编写游戏规则

- 使用`tkinter`显示弹出消息框

- 语音控制游戏

### 游戏规则

井字棋可能是世界上最知名的游戏之一，但为了确保，在创建游戏板之前，我将回顾一下规则。在井字棋中，两名玩家轮流在三乘三的网格中标记一个单元格为X或O。第一个在水平、垂直或对角线上连接三个X或O的玩家获胜。如果在所有单元格填满之前没有人连接三个，则游戏平局。我们将使用蓝色和白色的圆点作为游戏棋子，而不是X和O。

### 绘制游戏板

我们将在屏幕上绘制一个三乘三的网格，并为每个单元格分配一个编号，以便我们可以告诉脚本在哪里放置每个游戏棋子。打开你的Spyder编辑器，复制清单10-1中的代码，并将脚本保存为章节文件夹中的`ttt_board.py`。

```python
import turtle as t

## Set up the screen
t.setup(600,600, 10, 70)
t.tracer(False)
t.bgcolor("red")
t.hideturtle()
t.title("Tic-Tac-Toe in Turtle Graphics")
## Draw horizontal lines and vertical lines to form grid
t.pensize(5)
for i in (-100,100):
    t.up()
    t.goto(i, -300)
    t.down()
    t.goto(i, 300)
    t.up()
    t.goto(-300,i)
    t.down()
```

### 绘制井字棋游戏棋盘

我们导入`turtle`模块中的所有函数，并将屏幕设置为600×600像素。由于我们有一个三乘三的网格，每个单元格为200×200像素。我们将背景色设置为红色，并将标题设置为"Turtle Graphics中的井字棋"。



通过命令`for i in (-100, 100)`，我们让变量`i`在-100到100的范围内迭代❶。因此，`for`循环生成两条水平线和两条垂直线。两条水平线分别位于点(-300, -100)与(300, -100)之间，以及点(-300, 100)与(300, 100)之间。两条垂直线分别位于点(-100, -300)与(-100, 300)之间，以及点(100, -300)与(100, 300)之间。这些线将屏幕均匀地划分为九个单元格。

然后，我们创建一个字典`cellcenter`，将每个单元格编号映射到相应单元格中心的x和y坐标❷。例如，左下角的单元格是单元格编号1，其中心坐标为(x = -200, y = -200)。我们在字典中对所有九个单元格执行此操作，使用单元格编号作为键，坐标作为值。

在❸处，我们使用`for`循环遍历九对值，以在单元格中心写入单元格编号。命令`list(cellcenter.items())`生成一个包含`cellcenter`中九个键值对的列表，其形式应如下所示：

```python
[('1', (-200, -200)), ('2', (0, -200)), ('3', (200, -200)), ('4', (-200, 0)),
 ('5', (0, 0)), ('6', (200, 0)), ('7', (-200, 200)), ('8', (0, 200)), ('9',
 (200, 200))]
```

在`for`循环的每次迭代中，海龟移动到单元格的中心❹，并在那里写入单元格编号❺。运行脚本，你应该会看到一个类似于图10-1的屏幕。

![井字棋棋盘](img/5c4d6d980b79c0d1c6e3676f3057f7ea_121_0.png)

图10-1：井字棋棋盘

## 创建游戏棋子

现在，我们将添加代码以在单元格中放置游戏棋子。你将首先学习`turtle`模块中鼠标点击的工作原理，然后使用它们来放置棋子。

### 鼠标点击在turtle中的工作原理

当你在`turtle`屏幕上左键单击时，你点击点的x和y坐标会显示在屏幕上。清单10-2，*mouse_click.py*，处理一个简单的鼠标点击。这仅用于示例目的；我们不会在最终脚本中使用此代码，但会使用相同的原理。

```python
import turtle as t

## 设置屏幕
t.setup(620,620,360,100)
t.title("How Mouse-Clicks Work in Turtle Graphics")
## 定义get_xy()以打印你点击点的坐标
def get_xy(x,y):
    print(f'(x, y) is ({x}, {y})')
## 隐藏海龟，这样你就看不到箭头了
t.hideturtle()
## 将鼠标点击绑定到get_xy()函数
t.onscreenclick(get_xy)
t.listen()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单10-2：鼠标点击在turtle模块中的工作原理

像往常一样，我们导入`turtle`模块并设置屏幕。在❶处，我们定义函数`get_xy()`，它打印出你点击的x和y坐标。我们还隐藏了海龟，这样你就看不到光标在屏幕上移动了。在❷处，我们通过使用`turtle`函数`onscreenclick()`将屏幕上的鼠标点击绑定到`get_xy()`函数，该函数返回点击的x和y坐标。因此，`onscreenclick(get_xy)`将你的鼠标点击的x和y坐标作为两个输入提供给`get_xy()`。在❸处，我们使用`listen()`来检测鼠标点击和键盘按键等事件。

运行*mouse_click.py*，随机点击屏幕几次，你应该会看到类似这样的内容：

```
(x, y) is (-46.0, 109.0)
(x, y) is (14.0, -9.0)
(x, y) is (-185.0, -19.0)
(x, y) is (-95.0, 109.0)
(x, y) is (13.0, -81.0)
```

对于我的每次点击，`onscreenclick()`捕获该点的x和y坐标，并将这两个值提供给`get_xy()`，后者打印出相应的x和y值。

### 将鼠标点击转换为单元格编号

接下来，我们将结合棋盘创建和点击检测脚本，以便当你点击一个单元格时，脚本会打印出单元格编号。在图10-2中，我在游戏棋盘上标记了行号和列号，以及网格线的x和y坐标。

打开*ttt_board.py*，在底部（`t.done()`之上）添加清单10-3中的代码，并将新脚本保存为*cell_number.py*到你的章节文件夹中。此脚本只是一个示例；我们不会在最终代码中使用它，但会使用类似的东西。

```python
--snip--
for cell, center in list(cellcenter.items()):
    t.goto(center)
    t.write(cell,font = ('Arial',20,'normal'))
## 定义一个函数cell_number()来打印单元格编号
❶ def cell_number(x,y):
    ❷ if -300<x<300 and -300<y<300:
        # 根据x值计算列号
        ❸ col = int((x+500)//200)
        print('column number is ', col)
        # 根据y值计算行号
        row = int((y+500)//200)
        print('row number is ', row)
        # 根据列和行计算单元格编号
        cellnumber = col + (row - 1)*3
        print('cell number is ', cellnumber)
    else:
        print('you have clicked outside the game board')
## 隐藏海龟，这样你就看不到箭头了
t.hideturtle()
## 将鼠标点击绑定到cell_number()函数
onscreenclick(cell_number)
t.listen()
--snip--
```

清单10-3：将鼠标点击转换为单元格编号

![将鼠标点击转换为单元格编号](img/5c4d6d980b79c0d1c6e3676f3057f7ea_123_0.png)

在❶处，我们定义`cell_number()`，它将把鼠标点击的x和y坐标转换为单元格编号。在函数内部❷，我们将你点击点的x和y坐标限制在棋盘的范围内。如果你点击的范围之外，脚本将打印出你点击了游戏棋盘之外。

在❸处，我们将点击的x坐标转换为列号。第1列中的点的x坐标在-300到-100之间，第2列中的点的x坐标在-100到100之间，因此我们使用公式`col = int((x+500)//200)`来获取列中完整的像素坐标范围，以便我们可以将x坐标转换为列号。我们使用相同的方法将y坐标转换为行号。

然后，我们使用公式`cellnumber = col+(row-1)*3`计算单元格编号，因为单元格编号从左到右、从下到上递增❹。最后，我们将屏幕点击绑定到`cell_number()`❺。

运行*cell_number.py*。以下是与脚本的一次交互输出：

```
column number is  3
row number is  2
cell number is  6
column number is  1
row number is  3
cell number is  7
column number is  2
row number is  1
cell number is  2
```

每次你点击一个单元格，脚本都会打印出列号、行号和单元格编号。

> **动手试试**
>
> 运行*cell_number.py*并点击每个单元格，确保数字与图10-2中的匹配。

### 放置游戏棋子

接下来，我们将把游戏棋子放在棋盘上。当你第一次点击九个单元格中的任何一个时，一个蓝色的棋子将出现在单元格的中心。当你再次点击时，棋子将变成白色，然后是蓝色，依此类推。

打开*ttt_board.py*，添加清单10-4中的代码，并将新脚本保存为*mark_cell.py*到你的章节文件夹中。确保你没有将此代码片段添加到*cell_number.py*中！

```python
--snip--
for cell, center in list(cellcenter.items()):
    t.goto(center)
    t.write(cell,font = ('Arial',20,'normal'))
## 蓝色玩家先走
❶ turn = "blue"
## 定义一个函数mark_cell()在单元格中放置一个点
❷ def mark_cell(x,y):
    # 将变量turn设为全局变量
```

## 确定有效移动、胜利与平局

接下来，我们将实现这些规则，只允许有效移动并宣布胜利（或平局）。从本书资源中下载 *ttt_click.py* 并将其保存在你的章节文件夹中，或者按照清单 10-5 中高亮显示的差异修改 *mark_cell.py*。

```python
from tkinter import messagebox
--snip--
## 蓝方先手
turn = "blue"
## 记录已进行的轮数
rounds = 1 ❶
## 创建一个有效移动的列表
validinputs = list(cellcenter.keys())
## 创建一个记录每个玩家已走步骤的字典
occupied = {"blue":[],"white":[]}
## 判断玩家是否获胜
def win_game(): ❷
    win = False
    if '1' in occupied[turn] and '2' in occupied[turn] and '3' in occupied[turn]:
        win = True
    if '4' in occupied[turn] and '5' in occupied[turn] and '6' in occupied[turn]:
        win = True
    if '7' in occupied[turn] and '8' in occupied[turn] and '9' in occupied[turn]:
        win = True
    if '1' in occupied[turn] and '4' in occupied[turn] and '7' in occupied[turn]:
        win = True
    if '2' in occupied[turn] and '5' in occupied[turn] and '8' in occupied[turn]:
        win = True
    if '3' in occupied[turn] and '6' in occupied[turn] and '9' in occupied[turn]:
        win = True
    if '1' in occupied[turn] and '5' in occupied[turn] and '9' in occupied[turn]:
        win = True
    if '3' in occupied[turn] and '5' in occupied[turn] and '7' in occupied[turn]:
        win = True
    return win
## 定义一个函数 mark_cell()，用于在单元格中放置一个点
def mark_cell(x,y):
    # 声明全局变量
    global turn, rounds, validinputs ❸
    # 根据 x 和 y 值计算单元格编号
    if -300<x<300 and -300<y<300:
        col = int((x+500)//200)
        row = int((y+500)//200)
        # 单元格编号是一个字符串变量
        cellnumber = str(col + (row - 1)*3)
    else:
        print('you have clicked outside the game board')
    # 检查移动是否有效
    if cellnumber in validinputs: ❹
        # 前往对应的单元格并放置一个玩家颜色的点
        t.up()
        t.goto(cellcenter[cellnumber])
        t.dot(180,turn)
        t.update()
        # 将此移动添加到该玩家的已占列表中
        occupied[turn].append(cellnumber) ❺
        # 在后续轮次中禁止此移动
        validinputs.remove(cellnumber)
        # 检查玩家是否获胜
        if win_game() == True: ❻
            # 如果玩家获胜，使所有移动无效，结束游戏
            validinputs = []
            messagebox.showinfo("End Game",f"Congrats player {turn}, you won!")
        # 如果所有单元格都被占据且没有赢家，则为平局
        elif rounds == 9: ❼
            messagebox.showinfo("Tie Game","Game over, it's a tie!")
        # 计数轮次
        rounds += 1 ❽
        # 将回合交给另一位玩家
        if turn == "blue":
            turn = "white"
        else:
            turn = "blue"
    # 如果移动无效，提醒玩家
    else: ❾
        messagebox.showerror("Error","Sorry, that's an invalid move!")
## 将鼠标点击绑定到 mark_cell() 函数
t.onscreenclick(mark_cell)
--snip--
```

清单 10-5：只允许有效移动并宣布胜利与平局。

我们的第一个更改是从`tkinter`模块导入`messagebox`子模块，它用于显示胜利、平局或无效移动的消息框。

从 ❶ 开始，我们创建了一个变量`rounds`，一个列表`validinputs`，以及一个字典`occupied`。变量`rounds`用于记录已进行的轮数，即已被标记的单元格数量。当轮数达到九且没有玩家获胜时（这在本游戏中很常见），我们将宣布平局。

我们使用`validinputs`来判断移动是否有效。如果一个单元格已被玩家标记，我们就将其从有效移动列表中移除。

字典`occupied`用于记录每个玩家的移动。游戏开始时，键`blue`和`white`的值都是一个空列表。当一个玩家占据一个单元格时，该单元格编号将被添加到该玩家的列表中。例如，如果玩家`blue`占据了单元格 1、5 和 9，玩家`white`占据了单元格 3 和 7，那么`occupied`将变为 `{"blue":["1", "5", "9"], "white":["3", "7"]}`。我们稍后将使用它来判断玩家是否获胜。

在 ❷ 处，我们定义了`win_game()`，它检查玩家是否获胜。玩家有八种获胜方式，我们显式地检查了这八种情况：

- 单元格 1、2 和 3 被同一玩家占据。
- 单元格 4、5 和 6 被同一玩家占据。
- 单元格 7、8 和 9 被同一玩家占据。
- 单元格 1、4 和 7 被同一玩家占据。
- 单元格 2、5 和 8 被同一玩家占据。
- 单元格 3、6 和 9 被同一玩家占据。
- 单元格 1、5 和 9 被同一玩家占据。
- 单元格 3、5 和 7 被同一玩家占据。

`win_game()`创建了变量`win`，并将`False`作为默认值。该函数检查字典`occupied`中当前轮到玩家的已占单元格列表，检查前面列出的所有八种获胜情况。如果其中一种情况匹配，`win`的值将变为`True`。当调用`win_game()`时，它返回存储在变量`win`中的值。

我们对`mark_cell()`进行了重大更改。在 ❸ 处，我们声明了三个全局变量；所有变量都必须声明为全局变量，因为它们将在函数内部被修改。在 ❹ 处，我们检查最近点击的单元格编号是否在列表`validinputs`中；如果是，则在该单元格中放置一个点，并将该单元格编号添加到玩家的已占列表中 ❺。然后，该单元格将从`validinputs`中移除，以便玩家在后续轮次中不能标记同一个单元格。

在 ❻ 处，我们调用`win_game()`并查看当前玩家是否获胜。如果是，我们将`validinputs`更改为空列表，这样就不能再进行任何移动。将弹出一个消息框，显示“恭喜玩家 blue，你赢了！”或“恭喜玩家 white，你赢了！”，使用`messagebox`子模块中的`showinfo()`（图 10-4）。

## 语音控制版本

现在我们准备添加语音控制和语音功能。一个重要的变化是，我们将把你的对手设定为电脑。我们将基于最新的 *ttt_click.py* 文件进行构建。当你作为蓝方玩家走了一步后，电脑将随机选择一步作为白方玩家，直到游戏结束。

> **注意**
>
> *如果你想玩双人语音控制游戏，请前往本书资源页面下载 ttt_hs_2players.py。为节省篇幅，我们在此只讨论单人版本。在第17章的终极语音助手（VPA）中，你将看到该游戏的通用版本，你可以选择与电脑或人类对战，并选择先手或后手。*



# 《让Python开口说话》（早期访问版）© 2021 作者：Mark Liu

从本书资源下载`ttt_hs.py`，或按照清单10-6所示进行修改。

```python
import turtle as t
from random import choice
from tkinter import messagebox

## Import functions from the local package
from mptpkg import voice_to_text, print_say
--snip--
    if '3' in occupied[turn] and '5' in occupied[turn] and '7' in occupied[turn]:
        win = True
        return win
## Start an infinite loop to take voice inputs
❶ while True:
    # Ask for your move
    print_say(f"Player {turn}, what's your move?")
    # Capture your voice input
    ❷ inp = voice_to_text()
    print(f"You said {inp}.")
    inp = inp.replace('number ','')
    inp = inp.replace('one','1')
    inp = inp.replace('two','2')
    inp = inp.replace('three','3')
    inp = inp.replace('four','4')
    inp = inp.replace('five','5')
    inp = inp.replace('six','6')
    inp = inp.replace('seven','7')
    inp = inp.replace('eight','8')
    inp = inp.replace('nine','9')
    ❸ if inp in validinputs:
        # Go to the corresponding cell and place a dot of the player's color
        t.up()
        t.goto(cellcenter[inp])
        t.dot(180,turn)
        t.update()
        # Add the move to the occupied list for the player
        occupied[turn].append(inp)
        # Disallow the move in future rounds
        validinputs.remove(inp)
        # Check if the player has won the game
        ❹ if win_game() == True:
            # If a player wins, invalid all moves, end the game
            validinputs = []
            ❺ print_say(f"Congrats player {turn}, you won!")
            messagebox.showinfo("End Game",f"Congrats player {turn}, you won!")
            break

        # If all cells are occupied and no winner, it's a tie
        ❻ elif rounds == 9:
            print_say("Game over, it's a tie!")
            messagebox.showinfo("Tie Game","Game over, it's a tie!")
            break
```

井字棋 129

```python
## Counting rounds
rounds += 1
## Give the turn to the other player
if turn == "blue":
    turn = "white"
else:
    turn = "blue"

## The computer makes a random move
inp = choice(validinputs)
print_say(f'The computer occupies cell {inp}.')
t.up()
t.goto(cellcenter[inp])
t.dot(180,turn)
t.update()
occupied[turn].append(inp)
validinputs.remove(inp)
if win_game() == True:
    validinputs = []
    print_say(f"Congrats player {turn}, you won!")
    messagebox.showinfo("End Game",f"Congrats player {turn}, you won!")
    break
elif rounds == 9:
    print_say("Game over, it's a tie!")
    messagebox.showinfo("Tie Game","Game over, it's a tie!")
    break
rounds += 1
if turn == "blue":
    turn = "white"
else:
    turn = "blue"

## If the move is not a valid move, remind the player
else:
    print_say("Sorry, that's an invalid move!")
t.done()
--snip--
```

清单10-6：添加语音和语音控制功能

我们导入模块：从`random`模块导入`choice()`函数，让电脑随机选择一步；从自定义包`mptpkg`导入我们的`print_say()`和`voice_to_text()`函数。

在❶处，我们启动一个无限`while`循环。在每次迭代中，脚本会大声询问你的走法。你对着麦克风说出你的走法，脚本会捕获你的语音命令，并将响应存储在变量`inp`❷中。

这里我们做了一些调整，使`voice_to_text()`对你的语音命令更敏感。当你的语音输入只是一个单词时，比如“one”或“two”，软件很难将这个词置于上下文中并做出响应。另一方面，如果你说“number one”或“number two”，软件就很容易识别并响应。脚本只是将语音命令中的“number”部分替换为空字符串，这样`inp`中就只剩下数字了。有时`voice_to_text()`会返回单词形式的数字，如`one`或`two`，而不是数字形式如`1`或`2`。因此，我们也将所有单词形式更改为数字形式。这样，你就可以对麦克风说“number one”或“one”，而`inp`始终会是你想要的形式：`1`。

如果你的选择在`validinputs`中❸，脚本会执行一系列操作来完成这一步：在相应的单元格中放置一个点，将单元格编号添加到你已占用的单元格列表中，并从有效输入列表中移除已占用的单元格编号。

然后脚本会检查你是否赢了或平局❹，并在❺或❻处做出相应的语音回应。

你的回合结束后，电脑会从`validinputs`中随机选择一步来与你对战❼。脚本会检查电脑是否赢了❽或平局。如果你的语音命令不是有效的走法，脚本会发出警告❾。

以下是与游戏的一次交互：

```
Player blue, what’s your move?
You said 7.
The computer occupies cell 3.
Player blue, what’s your move?
You said 8.
The computer occupies cell 1.
Player blue, what’s your move?
You said 9.
Congrats player blue, you won!
```

我只用了五步就赢了！

> **动手试试**
>
> 运行`tt_hs.py`，尝试击败电脑。

## 总结

在本章中，你学习了如何构建一个能用人类声音说话的语音控制图形井字棋游戏。在此过程中，你学到了一些新技能。

你学习了鼠标点击在`turtle`模块中是如何工作的。利用这些知识，我们通过鼠标点击在游戏板上标记单元格。

你学习了如何根据明确的游戏规则判断玩家是否赢得了井字棋。这是游戏创建的核心。你列出了玩家可以赢得游戏的所有情况，然后添加代码来检查所有情况，看看是否有赢家。

你还为游戏添加了语音识别和文本转语音功能，并进行了一些调整，以确保脚本能理解你的输入。掌握了这些综合技能，你将能够创建自己的语音控制游戏。

## 章节练习

1. 修改`ttt_board.py`，使单元格编号以15号字体显示在每个单元格的左下角（距离单元格中心水平和垂直方向各80像素）。

2. 修改`mouse_click.py`，使每次点击屏幕时，脚本打印出附加信息“x + y is”，后跟点击点的x和y坐标的实际值。

3. 修改`cell_number.py`，使每次点击屏幕时，脚本在打印列、行和单元格编号之前，先打印“you clicked the point (x, y)”，其中x和y是实际坐标。例如，如果你点击点 (x = -100, y = 50)，消息应显示“you clicked the point (-100, 50)”。

4. 修改`mark_cell.py`，使白方玩家先走。

5. 修改`ttt_click.py`，使玩家只有通过水平或垂直标记三个单元格才能获胜，而不能通过斜线获胜。

# 11 四子棋

在本章中，你将构建一个语音控制的四子棋游戏。与第10章的井字棋类似，你将首先绘制棋盘，并设置黄色和红色棋子轮流下棋。为了增强视觉吸引力，你将制作一个棋子从列顶部落到最低可用行的动画效果。你将禁止无效移动，检测玩家是否获胜，并检测所有42个格子是否已被占满且无人获胜，即游戏平局。

在第10章中，你学习了如何检查玩家是否赢得了游戏，列出了所有获胜场景，并检查当前棋盘是否匹配其中一个场景。我们将在此应用相同的策略。你还将学习如何使用异常处理来防止检查过程中的崩溃，以及如何防止负索引错误。

《让Python说话》（早期访问版）© 2021 作者：Mark Liu

游戏设置完成后，我们将添加语音识别和文本转语音功能，这样你就可以仅用声音来玩游戏了。

首先，为本章设置文件夹`/mpt/ch11/`。本章的所有脚本均可通过书籍资源页面 https://www.nostarch.com/makepythontalk/ 获取。

## 新技能

- 在`turtle`中创建动画
- 使用异常处理检查获胜情况
- 处理Python中的负索引
- 将列表的列表映射到二维空间中的坐标

## 游戏规则

四子棋是一款著名的棋盘游戏，但我会概述规则，以便阐明后续代码中的逻辑。在四子棋中，两名玩家轮流将棋子从顶部投入七个列中的一个。一名玩家使用红色棋子，另一名使用黄色棋子。这七个列位于一个六行、垂直悬挂的网格上。当棋子投入一列时，它会落到该列中最低的可用空间。棋子不能从一列移动到另一列。

第一个形成一条直线——无论是水平、垂直还是对角线——并拥有四个自己棋子的玩家获胜。如果所有42个格子都被填满且无人获胜，则游戏平局。我们将用红点和黄点来代表棋子。

## 绘制游戏棋盘

我们首先绘制一个六行七列的网格。我们将在屏幕顶部为列编号，以便于游戏。

打开你的Spyder编辑器，输入清单11-1中的代码。将脚本保存为`conn_board.py`，放在你的章节文件夹中。

```python
import turtle as t

## Set up the screen
t.setup(700,600, 10, 70)
t.hideturtle()
t.tracer(False)
t.bgcolor("lightgreen")
t.title("Connect Four in Turtle Graphics")
## Draw six thick vertical lines
t.pensize(5)
for i in range(-250,350,100):
    t.up()
    t.goto(i, -350)
    t.down()
    t.goto(i, 350)
    t.up()
## Draw five thin gray horizontal lines to form grid
t.pensize(1)
t.pencolor("grey")
for i in range(-200,300,100):
    t.up()
    t.goto(-350,i)
    t.down()
    t.goto(350,i)
    t.up()
## Write column numbers on the board
colnum=1
for x in range(-300, 350, 100):
    t.goto(x,270)
    t.write(colnum,font = ('Arial',20,'normal'))
    colnum += 1
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单11-1：绘制四子棋游戏棋盘

我们首先导入`turtle`模块中的所有函数，然后将屏幕设置为700×600像素。这让我们可以将每个格子设为100×100像素，以保持简单。我们将背景色设为浅绿色，标题设为“Turtle Graphics中的四子棋”。

然后我们绘制六条粗垂直线，将屏幕分成七列。我们将画笔宽度设为5像素。命令`for i in range(-250, 350, 100)`告诉变量`i`遍历以下六个值：-250、-150、-50、50、150和250。这些是六条垂直线的x坐标。六条垂直线的两个端点的y坐标都是-350和350。类似地，我们绘制五条细的灰色水平线，将屏幕分成六行，画笔大小为1像素，颜色为灰色，使线条显得细而浅。这一切为我们提供了一个均匀的七列六行网格。

接下来我们为列编号，让玩家知道在哪里放置棋子。我们首先创建一个变量`colnum`并赋值为1。然后我们遍历七列中心的x坐标，并通过将`colnum`的值加1来写入相应的列号。

运行脚本，你应该会看到一个类似图11-1的屏幕。

图11-1：四子棋游戏棋盘

## 鼠标点击版本

现在你有了一个游戏棋盘。让我们往列中投入一些棋子。在本节中，你将学习如何使用鼠标点击将棋子放置在一列中，并让它落到最低的可用格子。之后，你将检测无效移动、获胜和平局。

### 投放棋子

在这里，你将使用鼠标点击将棋子放置在你选择的列中。棋子出现的列号由你点击的位置决定。行号取决于该列中已有的棋子数量。

当你第一次点击一列时，一个红点将被放置在最低的可用格子中。每次点击后颜色会交替。

打开`conn_board.py`并添加清单11-2中的代码。然后将新脚本保存为`show_disc.py`，放在你的章节文件夹中。



# 清单 11-2：在游戏棋盘上投放棋子

```python
## Write column numbers on the board
colnum = 1
for x in range(-300, 350, 100):
    t.goto(x,270)
    t.write(colnum,font = ('Arial',20,'normal'))
    colnum += 1
## The red player moves first
turn = "red"
## The x-coordinates of the center of the 7 columns
xs = [-300,-200,-100,0,100,200,300]
## The y-coordinates of the center of the 6 rows
ys = [-250,-150,-50,50,150,250]
## Keep track of the occupied cells
occupied = [list(),list(),list(),list(),list(),list(),list()]
## Define a function conn() to place a disc in a cell
def conn(x,y):
    # Make the variable turn a global variable
    global turn
    # Calculate the column number based on x- and y-values
    if -350<x<350 and -300<y<300:
        col = int((x+450)//100)
    else:
        print('You have clicked outside the game board!')
    # Calculate the lowest available row number in that column
    row = len(occupied[col-1])+1
    # Go to the cell and place a dot of the player's color
    t.up()
    t.goto(xs[col-1],ys[row-1])
    t.dot(80,turn)
    # Add the move to the occupied list to keep track
    occupied[col-1].append(turn)
    # Give the turn to the other player
    if turn == "red":
        turn = "yellow"
    else:
        turn = "red"
## Bind the mouse click to the conn() function
t.onscreenclick(conn)
t.listen()
t.done()
```

红色玩家先走，因此在绘制游戏棋盘后，我们定义一个变量 `turn` 并赋值为 `red`。从下一节开始，我们定义三个列表。列表 `xs` 包含与七列中点x坐标对应的值。列表 `ys` 有六个值，对应六行中点的y坐标。稍后，我们将使用这些列表来确定所有42个格子中心的x和y坐标。

列表 `occupied` 是一个列表的列表。它开始时是一个包含七个空列表的列表，每个列表代表一列。当你在一列中放置一个棋子时，该棋子将被添加到相应的列表中。这样，`occupied` 将跟踪所有已放置的棋子及其位置。

我们定义 `conn()`，它将棋子放置在你点击的列上。我们将 `turn` 声明为全局变量，以便其值在 `conn()` 内部和外部都能被识别。我们将用户点击的x坐标转换为游戏棋盘上的列号。然后我们确定该列中最低的可用行，这告诉我们应将棋子放置在哪一行。注意 `occupied[col-1]` 是该列中所有当前棋子的列表，我们使用 `col-1` 而不是 `col`，因为Python使用零索引，而我们的列编号从1开始。然后我们获得要放置新棋子的单元格的中心点的 x 和 y 坐标。`turtle` 库会绘制一个直径为 80 像素、颜色值为步骤 ⑦ 中存储值的圆点。我们将该棋子添加到 `occupied` 列表 ⑧ 中对应的列表里，这样下次在同一列放置棋子时，相应的单元格就会被标记为无效。至此，玩家的回合结束，我们将回合交给另一位玩家 ⑨。最后，我们将 `conn()` 函数绑定到鼠标点击事件。

运行脚本，你应该能够点击游戏棋盘，并用红色或黄色圆点标记单元格。持续点击，圆点的颜色将在红色和黄色之间交替（图 11-2）。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_141_0.png)

*图 11-2：在四子棋游戏棋盘上放置棋子。*

## 制作棋子下落动画

在现实世界中玩四子棋时，你会从顶部丢下棋子，它会落入正确的位置。接下来，你将创建棋子下落的动画效果。这是学习如何在 `turtle` 模块中创建动画效果的好机会。

打开 `show_disc.py` 并添加清单 11-3 中的代码。将其另存为 `disc_fall.py`，放在你的章节文件夹中。

```python
import turtle as t
from time import sleep
--snip--
## Keep track of the occupied cells
occupied = [list(),list(),list(),list(),list(),list(),list()]
## Create a second turtle to show disc falling
fall = t.Turtle()
fall.up()
③ fall.hideturtle()
## Define a function conn() to place a disc in a cell
def conn(x,y):
    # Make the variable turn a global variable
    global turn
    # Calculate the column number based on x and y values
    if -350<x<350 and -300<y<300:
        col = int((x+450)//100)
    else:
        print('You have clicked outside the game board!')
    # Calculate the lowest available row number in that column
    row = len(occupied[col-1])+1
    # Show the disc fall from the top
    ④ if row<6:
        ⑤ for i in range(6,row,-1):
            ⑥ fall.goto(xs[col-1],ys[i-1])
            fall.dot(80,turn)
            ⑦ update()
            ⑧ sleep(0.05)
            ⑨ fall.clear()
    # Go to the cell and place a dot of the player's color
    up()
--snip--
```

清单 11-3：展示棋子下落动画效果的脚本

我们导入 `sleep()` 函数，以便可以暂停脚本，让下落的棋子在单元格中停留一小会儿，让用户能看到它的移动 ①。从 ② 开始，我们创建一个名为 `fall` 的第二个海龟对象。我们抬起新海龟的画笔，这样它在移动时就不会留下线条。我们还使用 `hideturtle()` 来隐藏光标 ③。

从 ④ 开始，我们制作棋子下落的动画。我们首先通过检查行号是否小于 6 来判断该列是否已满。如果是，我们将展示动画效果。如果该列的下方行已满，棋子可以直接留在原位（无需展示下落动画）。

在 ⑤ 处，我们遍历 `i`，遍历最低可用单元格上方的所有空单元格。例如，如果最低可用位置是 `row=2`，那么命令 `for i in range(6,row,-1)` 会将 `i` 依次设为 6、5、4 和 3。`-1` 告诉 `range` 函数进行倒序计数。在每次迭代中，`fall` 海龟在空单元格的中心放置一个圆点 ⑥。脚本在屏幕上绘制一个圆点 ⑦，暂停 0.05 秒 ⑧，然后在进入下一次迭代之前擦除该圆点 ⑨。

现在这个脚本是一个完整的游戏了！但是，目前玩家必须自行判断并执行以下规则：

- 如果一列已满，则不能在其中放置棋子。
- 如果一位玩家将四个棋子连成一条直线，则该玩家获胜，游戏应停止。
- 如果所有 42 个单元格都被占据且无人获胜，游戏应停止并宣布平局。

让我们将这些规则编码到游戏中。

> 试一试

运行 `disc_fall.py`，点击几次，然后重新启动它。找个人和你一起玩，注意刚才提到的三条规则。

## 确定有效移动、获胜和平局

接下来，我们将通过阻止无效移动并宣布获胜或平局来改进游戏。打开 `disc_fall.py` 并添加清单 11-4 中的代码。将新脚本另存为 `conn_click.py`。代码更改分为两部分显示，以便在阅读解释时更容易参考代码。

```python
import turtle as t
from time import sleep
from tkinter import messagebox

## Set up the screen
--snip--
## Create a second turtle to show disc falling
fall = t.Turtle()
fall.up()
fall.hideturtle()
## Create a list of valid moves
validinputs = [1,2,3,4,5,6,7]
## Define a horizontal4() function to check connecting 4 horizontally
def horizontal4(x, y, turn):
    win = False
    for dif in (-3, -2, -1, 0):
        try:
            if occupied[x+dif][y] == turn \
            and occupied[x+dif+1][y] == turn \
            and occupied[x+dif+2][y] == turn \
            and occupied[x+dif+3][y] == turn \
            and x+dif >= 0:
                win = True
        except IndexError:
            pass
    return win
## Define a vertical4() function to check connecting 4 vertically
def vertical4(x, y, turn):
    win = False
    try:
        if occupied[x][y] == turn \
        and occupied[x][y-1] == turn \
        and occupied[x][y-2] == turn \
        and occupied[x][y-3] == turn \
        and y-3 >= 0:
            win = True
    except IndexError:
        pass
    return win
## Define a forward4() function to check connecting 4 diagonally in / shape
def forward4(x, y, turn):
    win = False
    for dif in (-3, -2, -1, 0):
        try:
            if occupied[x+dif][y+dif] == turn \
            and occupied[x+dif+1][y+dif+1] == turn \
            and occupied[x+dif+2][y+dif+2] == turn \
            and occupied[x+dif+3][y+dif+3] == turn \
            and x+dif >= 0 and y+dif >= 0:
                win = True
        except IndexError:
            pass
    return win
## Define a back4() function to check connecting 4 diagonally in \ shape
def back4(x, y, turn):
    win = False
    for dif in (-3, -2, -1, 0):
        try:
            if occupied[x+dif][y-dif] == turn \
            and occupied[x+dif+1][y-dif-1] == turn \
            and occupied[x+dif+2][y-dif-2] == turn \
            and occupied[x+dif+3][y-dif-3] == turn \
            and x+dif >= 0 and y-dif-3 >= 0:
                win = True
        except IndexError:
            pass
    return win
## Define a win_game() function to check if someone wins the game
def win_game(col, row, turn):
    win = False
    # Convert column and row numbers to indexes in the list of lists occupied
    x = col-1
    y = row-1
    # Check all winning possibilities
    if vertical4(x, y, turn) == True:
        win = True
    if horizontal4(x, y, turn) == True:
        win = True
    if forward4(x, y, turn) == True:
        win = True
    if back4(x, y, turn) == True:
        win = True
    # Return the value stored in win
    return win
--snip--
```

清单 11-4：禁止无效移动并宣布获胜和平局的脚本前半部分

我们从 `tkinter` 模块导入 `messagebox` 子模块，以便能够显示关于获胜、平局和无效移动的消息。

在 ❶ 处，我们创建列表 `validinputs` 来跟踪有效移动。最初所有七列都是有效的。如果一列包含六个棋子，它将从列表中移除。

玩家可以通过在四种方向之一中将四个棋子连成一行来赢得游戏：水平、垂直、正斜杠方向（/）或反斜杠方向（\）。因此，我们定义四个函数来检查每种获胜方式。

在 ② 处，我们定义 `horizontal4()` 函数，用于检查玩家是否通过成功水平连接四个棋子而赢得游戏。在该函数中，我们创建变量 `win` 并赋默认值 `False` ③。然后函数检查玩家是否水平连接了四个棋子。如果是，`win` 的值变为 `True`。当调用 `horizontal4()` 函数时，它返回存储在变量 `win` 中的值。让我们看看这个函数的细节。

我们将使用 `x=col-1` 和 `y=row-1` 将游戏棋盘上的列号和行号转换为 `occupied` 列表中的索引。列号为 `col`、行号为 `row` 的单元格对应于 `occupied` 中的 `occupied[x][y]`。为简单起见，在本章的其余部分，我们将称此单元格为 `[x][y]`。

玩家可以通过四种方式水平连接四个棋子：

- 单元格 `[x-3][y]`、`[x-2][y]` 和 `[x-1][y]` 都与单元格 `[x][y]` 颜色相同。
- 单元格 `[x-2][y]`、`[x-1][y]` 和 `[x+1][y]` 都与单元格 `[x][y]` 颜色相同。
- 单元格 `[x-1][y]`、`[x+1][y]` 和 `[x+2][y]` 都与单元格 `[x][y]` 颜色相同。
- 单元格 `[x+1][y]`、`[x+2][y]` 和 `[x+3][y]` 都与单元格 `[x][y]` 颜色相同。

因此，我们定义一个变量 `dif` 来遍历四个值（-3, -2, -1, 0）④。对于 `dif` 的每个值，我们检查四个单元格——`[x+dif][y]`、`[x+dif+1][y]`、`[x+dif+2][y]` 和 `[x+dif+3][y]`——是否都具有相同的颜色。如果是，我们将 `win` 的值更改为 `True`。

在此过程中，我们需要对 `IndexError` 进行异常处理 ⑤，因为例如，`x+3` 的值可能是 8，但棋盘只有七列。如果我们不对 `IndexError` 进行异常处理，脚本在检查玩家是否获胜时会崩溃。



此外，我们确保没有索引为负值，因为负索引在 Python 中具有非常特定的含义。在 Python 中，负索引会绕回到列表的开头，而不是在末尾结束。例如，索引`-1`在 Python 中指的是列表中的最后一个元素，`-2`指的是倒数第二个，依此类推。负索引不会引发`IndexOutOfBounds`错误，但其行为也不会如你所料。

让我们看一个具体的例子：对于`x = 1`和`y = 2`，当脚本检查单元格`[x-3][2]`时，它会查看单元格`[-2][2]`，这实际上是单元格`[5][2]`，因为`-2`指的是`x`中的倒数值，即 5（即第六列，因为总共有七列）。因此，我们在函数中放入条件`x+dif>=0`，以确保任何地方都没有负索引。

最后，我们在水平连接四个棋子获胜的四种情况中的每一种都使用了`try`和`except`。相反，如果我们只用一组`try`和`except`来处理所有四种获胜情况，那么每当发生任何`IndexError`时，脚本都会跳过所有剩余情况，直接进入`except`分支。这将导致脚本无法识别许多获胜情况。

类似地，我们定义`vertical4()`来检查通过垂直连接四个棋子是否获胜❻；`forward4()`检查正向对角线获胜，而`back4()`检查反向对角线获胜。

在❼处，我们定义了`win_game()`，它检查13种获胜场景中的任何一种（四个水平方向、一个垂直方向、四个正斜杠对角线方向和四个反斜杠对角线方向）。在`win_game()`中，我们创建变量`win`并赋默认值为`False`。该函数首先将列号和行号`col`和`row`转换为`occupied`列表中的索引`x`和`y`❽。然后，该函数调用刚刚定义的四个函数，以查看玩家是否可能获胜。如果这四个函数中任何一个返回`True`，则`win`的值变为`True`，并且当调用`win_game()`时将返回`True`❾。

现在让我们检查脚本的后半部分（我们将其保存为`conn_click.py`），如清单11-5所示。

```
--snip--
## Count the number of rounds
❶ rounds=1
## Define a function conn() to place a disc in a cell
def conn(x,y):
    # Declare global variables
    ❷ global turn, rounds, validinputs
    # Calculate the column number based on x and y values
    if -350<x<350 and -300<y<300:
        col = int((x+450)//100)
    else:
        print('You have clicked outside the game board!')
    # Check if it's a valid move
    if col in validinputs:
        # Calculate the lowest available row number in that column
        row = len(occupied[col-1])+1
--snip--
        # go to the cell and place a dot of the player's color
        t.up()
        t.goto(xs[col-1],ys[row-1])
        t.dot(80,turn)
        t.update()
        # Add the move to the occupied list to keep track
        occupied[col-1].append(turn)
    # Check if the player has won
    ❸ if win_game(col, row, turn) == True:
        # If a player wins, invalid all moves, end the game
        validinputs = []
        messagebox.showinfo("End Game",f"Congrats player {turn}, you won!")
    # If all cells are occupied and no winner, it's a tie
    ❹ elif rounds == 42:
        messagebox.showinfo("Tie Game","Game over, it's a tie!")
    # Counting rounds
    ❺ rounds += 1
    # Update the list of valid moves
    ❻ if len(occupied[col-1]) == 6:
        validinputs.remove(col)
    # Give the turn to the other player
    if turn == "red":
        turn = "yellow"
    else:
        turn = "red"
    # If col is not a valid move, show error message
    else:
        messagebox.showerror("Error","Sorry, that's an invalid move!")

## Bind the mouse click to the conn() function
t.onscreenclick(conn)
t.listen()
--snip--
```

*清单11-5：脚本的后半部分，用于禁止无效移动并宣布获胜和平局*

在❶处，我们创建变量`rounds`来跟踪已进行的轮数，对应于游戏板上的棋子数量，以便当数量达到42时我们可以宣布平局。

我们修改`conn()`❷以声明三个全局变量，以便它们的值在函数内部和外部都能被识别。在❸处，我们调用`win_game()`来查看是否有人获胜。如果是，我们将`validinputs`更改为空列表，这样就不能再进行任何移动。将弹出一个消息框，显示“恭喜玩家 red，你赢了！”或“恭喜玩家 yellow，你赢了！”

图11-3显示了红方玩家赢得了一局游戏。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_147_0.png)

*图11-3：红方获胜！较深的棋子是红色，较浅的是黄色。*

如果没有人获胜，但轮数达到42❹，脚本将宣布平局（图11-4）。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_148_0.png)

*图11-4：平局*

如果没有玩家获胜或游戏未平局，我们将轮数值加一并将回合交给另一位玩家❺。我们还更新有效移动列表。如果当前列中的棋子数量达到六个，我们将该列号从`validinputs`列表中移除❻。

在游戏中，如果玩家点击了无效单元格❼，消息框将显示“抱歉，这是无效的移动！”（图11-5）。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_148_1.png)

*图11-5：无效移动*

> 试一试

运行`conn_click.py`并与自己玩几局游戏。尝试生成以下三种情况：你进行了一次无效移动，玩家 yellow 赢得了游戏，以及游戏平局。

### 语音控制版本

现在我们准备添加语音控制功能！

首先，我们将把电脑设置为游戏中的对手。作为红方玩家完成一次移动后，电脑将随机选择一次黄色移动，直到游戏结束。一旦你理解了与电脑对战的工作原理，与另一个人对战的语音控制游戏就非常简单了。我将其留作章末练习，脚本可在本书资源网站上获取。

> 注意

为节省空间并专注于创建语音控制的四子连珠，我们只讨论单人版本，其中你总是先移动。在我们第17章的终极VPA中，你将看到该游戏的通用版本，你可以选择与电脑或人类对战，以及你希望先手还是后手。

从本书资源下载`conn_hs.py`并将其保存在你的章节文件夹中。清单11-6重点介绍了`conn_hs.py`与最新脚本`conn_click.py`之间的差异。

```
import turtle as t
from time import sleep
from tkinter import messagebox
from random import choice

## Import functions from the local package
from mptpkg import voice_to_text, print_say

## Set up the screen
--snip--
## Create a list of valid moves
validinputs=['1','2','3','4','5','6','7']
--snip--
## Add a dictionary of words to replace
to_replace = {'number ':"", 'cell ':"",
              'one':'1', 'two':'2', 'three':'3',
              'four':'4', 'for':'4', 'five':'5',
              'six':'6', 'seven':'7'}
## Start an infinite loop to take voice inputs
while True:
    # Ask for your move
    print_say(f"Player {turn}, what's your move?")
    # Capture your voice input
    ② inp=voice_to_text().lower()
    print_say(f"You said {inp}.")
    for x in list(to_replace.keys()):
        inp = inp.replace(x, to_replace[x])
    # If it is not a valid move, try again
    ③ if inp not in validinputs:
        print_say("Sorry, that's an invalid move!")
    # If your voice input is a valid move, play the move
    ④ else:
        col = int(inp)
        # Calculate the lowest available row number in that column
        row=len(occupied[col-1])+1
        # Show the disc fall from the top
        if row<6:
            for i in range(6,row,-1):
                fall.goto(xs[col-1],ys[i-1])
                fall.dot(80,turn)
                t.update()
                sleep(0.05)
                fall.clear()
        # Go to the cell and place a dot of the player's color
        t.up()
        t.goto(xs[col-1],ys[row-1])
        t.dot(80,turn)
        t.update()
        # Add the move to the occupied list to keep track
        occupied[col-1].append(turn)

        # Check if the player has won
        if win_game(col, row, turn)==True:
            # If a player wins, invalid all moves, end the game
            validinputs=[]
            ⑤ print_say(f"Congrats player {turn}, you won!")
            messagebox.showinfo("End Game",f"Congrats player {turn}, you won!")
            break
        # If all cells are occupied and no winner, it's a tie
        elif rounds == 42:
            ⑥ print_say("Game over, it's a tie!")
            messagebox.showinfo("Tie Game","Game over, it's a tie!")
            break
        # Counting rounds
        rounds += 1
        # Update the list of valid moves
        if len(occupied[col-1]) == 6:
            validinputs.remove(str(col))
        # Give the turn to the other player
        if turn == "red":
            turn = "yellow"
        else:
            turn = "red"
    # The computer randomly selects a move
    if len(validinputs)>0:
        col = int(choice(validinputs))
        print_say(f'The computer chooses column {col}.')
        # Calculate the lowest available row number in that column
        row = len(occupied[col-1])+1
        # Show the disc fall from the top
        if row < 6:
            for i in range(6,row,-1):
                fall.goto(xs[col-1],ys[i-1])
                fall.dot(80,turn)
                update()
                sleep(0.05)
                fall.clear()
        # Go to the cell and place a dot of the player's color
        t.up()
        t.goto(xs[col-1],ys[row-1])
        t.dot(80,turn)
        t.update()
        # Add the move to the occupied list to keep track
        occupied[col-1].append(turn)

        # Check if the player has won
        if win_game(col, row, turn) == True:
            # If a player wins, invalid all moves, end the game
            validinputs = []
            print_say(f"Congrats player {turn}, you won!")
            messagebox.showinfo("End Game",f"Congrats player {turn}, you won!")
            break
        # If all cells are occupied and no winner, it's a tie
        elif rounds == 42:
            print_say("Game over, it's a tie!")
            messagebox.showinfo("Tie Game","Game over, it's a tie!")
            break
        # Counting rounds
        rounds += 1
        # Update the list of valid moves
        if len(occupied[col-1])==6:
            validinputs.remove(str(col))
        # Give the turn to the other player
        if turn == "red":
            turn = "yellow"
        else:
            turn = "red"
t.done()
--snip--
```

*清单11-6：语音控制四子连珠游戏的脚本重点*



我们导入了一些额外的模块。来自`random`模块的`choice()`函数让电脑随机选择一步来与你对战。我们还从本地包`mptpkg`导入了本地的`print_say()`和`voice_to_text()`函数来处理语音控制功能。

这一次，我们将使用字符串值而非整数来表示列表`validinputs`中的七个列号，因为语音输入本质上是字符串变量，而且在许多情况下，尝试将语音输入转换为整数会导致脚本崩溃。

在❶处，我们启动一个无限`while`循环。每次迭代时，脚本都会大声询问你的走法。你对着麦克风说出你的走法，脚本会捕获你的语音命令并将其存储在`inp`❷中。

这里我们做了一些调整，使`voice_to_text()`对你的语音命令响应更灵敏，就像我们在第10章中所做的那样（可以回顾一下清单10-6）。此外，脚本总是将“number four”解释为数字`for`，因此我们将`for`替换为4，以获得更好的响应。

如果你的语音命令不在`validinputs`❸中，脚本会大声提醒你：“抱歉，这是无效的走法！”我已经将无效的语音输入部分提前，这样`if`和`else`分支在脚本中靠得很近，便于你理解逻辑。如果两个分支相距很远，很容易在冗长的代码行中迷失方向。

如果你的语音命令是有效走法❹，脚本将按照指示放置棋子，让棋子落到该列中最低的可用空间，将单元格编号添加到你已占用的单元格列表中，从有效输入列表中移除该单元格编号，依此类推。

然后脚本会检查你是否赢得了游戏，如果赢了，会大声祝贺你❺。如果没有，它会检查是否平局并相应宣布❻。

当你的回合结束，如果你没有赢或平局，计算机将从`validinputs`中随机选择一个走法与你对弈❼，执行该走法，并检查计算机是否赢得了游戏❽。它还会检查是否平局❾。

> **警告** 你需要一个稳定的互联网连接才能使脚本正常工作。此外，避免只说一个数字作为语音输入。相反，在前面加上“number”或“column”，这样脚本才能将你的语音命令置于上下文中。

以下是与游戏的一次交互打印出的消息：

```
Player red, what’s your move?
You said number four.
The computer chooses column 2.
Player red, what’s your move?
You said number four.
The computer chooses column 2.
Player red, what’s your move?
You said number four.
The computer chooses column 2.
Player red, what’s your move?
You said number four.
Congrats player red, you won!
```

图11-6展示了我获胜的游戏。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_153_0.png)

图11-6：红方在语音控制版本中获胜

> **动手试试**

运行`conn_hs.py`，与计算机进行一场完整的游戏。看看你是否能让脚本在第一次尝试时就理解你的每一个语音命令。

### 总结

在本章中，你创建了一个语音控制的图形化四子棋游戏，它能以人声与你对话。你像第10章一样设置了游戏板和机制，但这次对走法进行了动画处理。

你学会了如何让Python判断玩家是否赢得了游戏。在此过程中，你学会了列出所有获胜的情况，并使用脚本逐一检查。你还学会了如何正确使用异常处理，并防止负索引导致脚本出错。

你添加了语音识别和文本转语音功能，还进行了一些重构，以确保在添加功能时代码保持可读性。在接下来的几章中，你将创建更多语音控制的图形化游戏，并使它们智能化。

### 章末练习

1.  修改`conn_board.py`，使屏幕右侧显示六个行号，顶行是6，底行是1。将行号的x坐标设为325。

2.  修改`disc_fall.py`，使棋子下落速度加倍。

3.  修改`conn_click.py`，使玩家只能通过水平或对角线连接四个相同颜色的棋子获胜，而不能垂直连接。

4.  目前，当你使用最终的`conn_hs.py`玩四子棋时，如果你想将棋子放在第4列，可以说“number four”或“four”。修改脚本，使你也可以说“column four”来将棋子放在该列。

5.  修改`conn_hs.py`，使你与人对战而不是与计算机对战。

## 12

### 猜词游戏

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_156_0.png)

在本章中，你将构建一个语音控制的图形化猜词游戏。这是一个有趣的挑战，因为在玩猜词游戏时，玩家经常以快速的节奏口头交流信息，因此我们需要微调脚本的听力能力。

像往常一样，我们将回顾游戏规则并绘制游戏板；这个游戏板使用六个硬币代表你的六次猜测机会。你将学习如何将图片加载到Python脚本中，并在屏幕上创建它的多个图像。你还将学习如何让图像逐一消失。

我们将从使用文本输入开始游戏。然后，当它运行良好时，我们将添加语音识别和文本转语音功能。

本章的所有脚本都可在本书的资源页面 https://www.nostarch.com/makepythontalk/ 上找到。首先为本章创建文件夹`/mpt/ch12/`。

#### 新技能

- 将图片文件加载到脚本中并操作它

- 从同一文件创建多个图像

- 在海龟屏幕上绘制消息和形状

- 编写一套新规则

### 游戏规则

我们的猜词游戏大致基于吊人游戏。为了简单起见，我们的游戏将只呈现四个字母的单词，但你应该在熟悉其工作原理后尝试调整它。让我们先回顾一下游戏规则。

与吊人游戏类似，我们的猜词游戏通常涉及两名玩家。第一名玩家想出一个单词，并画出与单词字母数相等的短横线。第一名玩家还在屏幕中间画六个硬币，代表第二名玩家的六次机会。

第二名玩家通过一次猜一个字母来试图找出这个单词。如果建议的字母在单词中，第一名玩家就在正确的位置填入该字母。如果建议的字母不在单词中，第一名玩家就擦掉屏幕中间的一个硬币。如果第二名玩家在六次错误猜测之前完成了单词，他们就赢得了游戏。如果该玩家在用完六次机会之前未能识别出单词，他们就输了。

### 绘制游戏板

我们的游戏板将预加载四条短横线来代表单词。我们还将在屏幕上显示消息“incorrect guesses”。打开你的Spyder编辑器，输入清单12-1中的代码，并将其保存为`guess_word_board.py`。

```python
import turtle as t

## Set up the board
t.setup(600,500)
t.hideturtle()
t.tracer(False)
t.bgcolor("lavender")
t.title("Guess the Word Game in Turtle Graphics")
## Define a variable to count how many guesses left
score = 6
## Create a second turtle to show guesses left
left = t.Turtle()
left.up()
left.hideturtle()
left.goto(-290,200)
left.write(f"guesses left:    {score}",font=('Arial',20,'normal'))
## Put incorrect guesses on top
t.up()
t.goto(-290,150)
t.write("incorrect guesses:",font=('Arial',20,'normal'))
## Put four empty spaces for the four letters at bottom
for x in range(4):
    t.goto(-275+150*x,-200)
    t.down()
    t.goto(-175+150*x,-200)
    t.up()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单12-1：绘制猜词游戏板的Python脚本

我们导入`turtle`模块，并将屏幕设置为600x500像素，背景为薰衣草色❶。标题将显示为“Guess the Word Game in Turtle Graphics”。注意，我们在`setup()`中省略了最后两个参数，因此游戏板将默认出现在计算机屏幕的中心。

在❷处，我们创建一个变量`score`来跟踪玩家剩余的猜测次数。它的初始值为6。在游戏后期，每次玩家猜错一个字母，该值就会减少1。在❸处，我们创建一个名为`left`的新海龟，代表剩余的猜测次数。我们使用这个新海龟来写玩家剩余的次数，擦除之前的内容。通过使用新的海龟，我们限制了需要在屏幕上重绘的对象数量。

然后我们添加文本“incorrect guesses:”❹，它将稍后显示玩家猜错的字母。我们在游戏板底部绘制四条短横线❺，用于容纳单词中的四个字母。运行脚本，你应该会看到一个类似于图12-1的游戏板。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_158_0.png)

图12-1：猜词游戏的游戏板

### 文本版本

在本节中，你将在屏幕上加载六枚硬币，并允许玩家使用键盘输入字母。然后，你将判断玩家是赢了还是输了游戏。这构成了猜词游戏的完整无声版本。

### 加载硬币

你将在屏幕中央放置六枚硬币。在此过程中，你将学习如何将图片加载到脚本中，将其调整为你喜欢的任何形状，以及在`turtle`屏幕上放置任意数量的对象。每枚硬币对应一次错误的猜测。

从本书资源中下载图片文件`cash.png`，并将其放在你的章节文件夹中。打开`guess_word_board.py`，在清单12-2中添加高亮显示的代码，并将新脚本保存为`show_coins.py`，放在包含`cash.png`的同一章节文件夹中。

```
--snip--
from tkinter import PhotoImage
from time import sleep
--snip--
## 在底部为四个字母放置四个空格
for x in range(4):
    t.goto(-275+150*x,-200)
    t.down()
    t.goto(-175+150*x,-200)
    t.up()
## 将硬币图片加载到脚本中
❶ coin = PhotoImage(file="cash.png").subsample(10,10)
t.addshape("coin", t.Shape("image", coin))
## 在屏幕上创建六枚硬币
❷ coins = [0]*6
❸ for i in range(6):
    coins[i] = t.Turtle('coin')
    coins[i].up()
    coins[i].goto(-100+50*i,0)
t.update()
❹ sleep(3)
## 让硬币逐个消失
for i in range(6):
    ❺ coins[-(i+1)].hideturtle()
    t.update()
    sleep(1)
t.done()
--snip--
```

*清单12-2：显示和移除硬币的脚本*

我们从`tkinter`模块导入`PhotoImage()`类，从`time`模块导入`sleep()`函数。然后，我们使用`PhotoImage()`❶加载`cash.png`。我们使用`subsample()`将图像缩放到我们想要的大小。在本例中，我们使用缩放因子(10,10)，这意味着图片的宽度和高度都是原始图片的十分之一。

Make Python Talk (Early Access) © 2021 by Mark Liu

> **注意** 要放大屏幕上图像的大小，你可以使用`tkinter`中`PhotoImage()`类的`zoom()`方法。例如，`zoom(2,3)`将使原始图片的宽度加倍，高度增加两倍。

在❷处，我们使用`[0]*6`创建一个包含六个元素的列表`coins`。如果你打印出这个列表，它将如下所示：

```
[0, 0, 0, 0, 0, 0]
```

我们稍后会更改这些元素；0值只是占位符。

从❸开始，我们在`coins`的每个元素中创建一个新的海龟。然后，我们让硬币海龟移动到屏幕中心并水平排列。为了演示如何加载然后隐藏硬币，我们让它们在屏幕上停留三秒❹，然后使用`turtle`模块中的`hideturtle()`让它们从屏幕上逐个消失，从最后一个开始❺。

图12-2显示了硬币排列时的前三秒屏幕。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_160_0.png)

图12-2：在猜词游戏板上显示硬币

> **动手试试**

运行`show_coins.py`并查看输出屏幕。一旦你确认它工作正常，将脚本中的`tracer(False)`更改为`tracer(True)`并重新运行。你应该能看到六枚硬币逐个放置在屏幕上。之后，在继续下一小节之前，将`tracer(True)`改回`tracer(False)`。

### 猜字母

游戏的下一个版本将使用15个四字母单词，这些单词选自圣母大学Barry Keating教授网站上最常用的四字母单词列表。Keating在商业预测和数据挖掘领域做了大量工作。他也是流行教科书*Forecasting and Predictive Analytics*（McGraw Hill，2018）的合著者。

进行以下修改后，脚本将随机选择一个单词，要求你猜一个字母，然后从IPython控制台接受输入。如果猜对了，该字母将显示在对应于该字母在单词中位置的破折号之一上。在字母在单词中出现两次的罕见情况下，该字母将显示在两个破折号上。如果该字母不在单词中，它将显示在屏幕顶部的错误猜测列表中。为了使代码测试更容易跟踪，我们将跳过在此脚本中放置硬币。

打开`guess_word_board.py`，在清单12-3中添加高亮显示的代码，并将新脚本保存为`guess_letter.py`。

```
import turtle as t
from random import choice
--snip--
## 在底部为四个字母放置四个空格
for x in range(4):
    t.goto(-275+150*x,-200)
    t.down()
    t.goto(-175+150*x,-200)
    t.up()
t.update()
## 将单词放入字典并随机选择一个
❶ words = ['that', 'with', 'have', 'this', 'will', 'your',
           'from', 'they', 'know', 'want', 'been',
           'good', 'much', 'some', 'time']
word = choice(words)
## 创建一个未猜中列表
❷ missed = []
## 开始游戏循环
❸ while True:
    # 获取文本输入
    ❹ inp = input("What's your guess?\n").lower()
    # 如果输入"done"则停止循环
    ❺ if inp == "done":
        break
    # 检查字母是否在单词中
    ❻ elif inp in list(word):
        # 如果是，将其放在正确的位置
        ❼ for w in range(4):
            if inp == list(word)[w]:
                t.goto(-250+150*w,-190)
                t.write(inp,font=('Arial',60,'normal'))
    # 如果字母不在单词中，将其显示在顶部
    ❽ else:
        missed.append(inp)
        t.goto(-290+80*len(missed),60)
        t.write(inp,font=('Arial',60,'normal'))
    # 更新迭代中发生的所有事情
    t.update()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

#### 清单12-3：在游戏板上放置字母的脚本

我们首先从`random`模块导入`choice()`，以便脚本可以从列表中随机选择一个单词。我们将15个单词放入列表`words`❶，并将随机选择的单词分配给`word`。在❷处，我们创建列表`missed`来保存所有错误猜测的字母。然后，我们将脚本置于无限循环❸中，以持续获取你的文本输入❹。如果你想停止循环，可以在Spyder IPython控制台中输入`done`❺。

在❻处，我们检查你猜测的字母是否是`word`中的字母之一。我们使用`list()`，它接受一个字符串变量作为输入，并将其分解为单个字母的列表；例如，命令`list("have")`产生列表`["h", "a", "v", "e"]`。

如果你猜测的字母在`word`中，该函数会检查`word`中的每个字母，看看你的猜测是否与该位置的字母匹配❼。如果是，该函数会在屏幕上相应的位置写下该字母。

如果你的猜测不在`word`中❽，该字母将被添加到`missed`中，并写在屏幕顶部的错误猜测部分。

请注意，我们在此脚本中还删除了`t.done()`这一行。这意味着，一旦你完成猜测并输入`done`，脚本将结束，所有内容将从你的屏幕上消失。

以下是与脚本的一次交互输出，当脚本从15个单词列表中随机选择了单词`have`时，我的文本输入以粗体显示：



# 猜词游戏与智能四子棋

## 猜词游戏

### 游戏交互示例

以下是玩家与游戏交互的示例，玩家依次猜测字母：

```
What's your guess?
a
What's your guess?
b
What's your guess?
v
What's your guess?
v
What's your guess?
b
What's your guess?
h
What's your guess?
e
What's your guess?
f
What's your guess?
g
What's your guess?
h
What's your guess?
u
What's your guess?
done
```

*Make Python Talk (Early Access) © 2021 by Mark Liu*

图12-3显示了结果屏幕。

![图12-3：带有字母的猜词游戏板](img/5c4d6d980b79c0d1c6e3676f3057f7ea_163_0.png)

它工作了，但你可能已经注意到有些地方需要改进。要拥有一个完整的猜词游戏版本，我们需要脚本执行以下操作：

1. 防止我们多次猜测同一个字母。在我之前的交互中，我猜了`b`、`v`和`h`两次，浪费了我的猜测机会。
2. 当玩家完成单词时通知我们。
3. 在玩家完成单词后停止接受输入。
4. 将六枚硬币放在屏幕上，并在玩家每次猜错字母时移除一枚。

### 确定有效猜测、胜利和失败

接下来，我们将禁止重复字母猜测，如果你在猜错少于六个字母的情况下完成单词，则宣布胜利，否则宣布失败。

打开`guess_letter.py`，在清单12-4中添加高亮部分。然后将新脚本保存为`guess_word.py`。`guess_letter.py`中的一段代码被修改并替换为新添加的块，但很明显就能看出来。如果你不确定，请从本书资源页面下载脚本`guess_word.py`。

```python
import turtle as t
from random import choice
from tkinter import messagebox
from tkinter import PhotoImage

--snip--
## 创建一个未猜中列表
```

160 第12章

### 语音控制版本

现在我们将在文字输入版本的基础上，为游戏添加语音功能。下载`guess_word_hs.py`并将其保存在你的章节文件夹中。新代码在代码清单12-5中以高亮显示。

```python
--snip--
## Import functions from the local package
from mptpkg import voice_to_text, print_say
--snip--
## Start the game loop
while True:
    # Ask for your move
    print_say("What's your guess?")
    # Capture your voice input
    inp = voice_to_text().lower()
    print_say(f"you said {inp}")
    inp = inp.replace('letter ','')
    # Say "stop listening" or press CTRL+C to stop the game
    if inp == "stop listening":
        break
    # If the letter is not a valid input, remind
    elif inp not in validinputs:
        print_say("Sorry, that's an invalid input!")
    # Otherwise, go ahead with the game
    else:
        # Check if the letter is in the word
        if inp in list(word):
            # If yes, put it in the right position(s)
            for w in range(4):
                if inp == list(word)[w]:
                    t.goto(-250+150*w,-190)
                    t.write(inp,font = ('Arial',60,'normal'))
                    gotright.append(inp)
            # If got four positions right, the player wins
            if len(gotright) == 4:
                print_say("Great job, you got the word right!")
                messagebox.showinfo("End Game", "Great job, you got the word right!")
                break
        # If the letter is not in the word, show it at the top
        else:
            # Reduce guesses left by 1
            score -= 1
            # Remove a coin
            coins[-(6-score)].hideturtle()
            # Update the number of guesses left on board
            left.clear()
            left.write(f"guesses left: {score}",font = ('Arial',20,'normal'))
            t.update()
            missed.append(inp)
            t.goto(-290+80*len(missed),60)
            t.write(inp,font = ('Arial',60,'normal'))
            if len(missed) == 6:
                # If all six changes are used up, end game
                print_say("Sorry, you used up all your six guesses!")
                messagebox.showinfo("End Game", "Sorry, you used up all your six guesses!")
--snip--
```

代码清单12-5：一个接受语音输入的图形化猜词游戏

我们从本地包`mptpkg`中导入了常用的函数：`voice_to_text()`和`print_say()`。因为我们已经安装了该包（以可编辑模式），所以无需告诉系统去哪里找到它。

我们启动了一个无限`while`循环，在每次迭代中询问你选择的字母❶。你对着麦克风说出你的猜测，脚本会捕获你的语音命令并将其存储在`inp`中❷。我们做了兼容处理，让玩家可以说“letter a”或者只说“a”。如果是前者，我们会将“letter”替换为空字符串，这样变量`inp`中就只剩下“a”。

要停止`while`循环，你可以说“Stop listening”❸。如果你的猜测不在`validinputs`列表中❹，脚本会大声回答：“Sorry, that's an invalid input!”。如果你的猜测在`validinputs`中❺，脚本会检查该字母是否在单词中。这一次，当你在六次机会用完之前拼出单词时，游戏会说：“Great job, you got the word right!”❻。如果你猜错了六次，语音会说：“Sorry, you used up your six guesses!”❼。

以下是与脚本的一次交互，玩家成功猜出了单词`good`，只错过了两个字母：

```
What's your choice?
you said letter a
What's your choice?
you said letter d
What's your choice?
you said letter f
What's your choice?
you said letter o
What's your choice?
you said letter g
Great job, you got the word right!
```

你可以在图12-5中看到屏幕。

![图12-5：赢得语音控制猜词游戏](img/5c4d6d980b79c0d1c6e3676f3057f7ea_168_0.png)

### 试一试

运行`guess_word_hs.py`，尝试用几种不同的方式进行语音输入，看看脚本最能理解哪种方式。

### 总结

在本章中，你创建了一个语音控制的图形化猜词游戏，它能用人类的声音与你对话。

你首先学习了如何绘制游戏面板。然后学习了如何将图片文件上传到脚本，并将其缩放到你想要的大小。你使用该图片在屏幕上创建了六个代表金钱奖励的硬币，并让它们一个接一个地从屏幕上消失。你还学习了如何输入你的猜测并让其显示在屏幕上。你学习了如何禁止猜测同一个字母两次，以及如何判断玩家是赢了还是输了游戏。

接着，你添加了语音识别和文本转语音功能，使游戏能够通过语音控制。在此过程中，你学习了如何通过操作`turtle`中的图片文件来创建图像，以及如何使用多个海龟对象来减少需要在屏幕上重绘的对象数量。

### 章末练习

1. 修改`show_coins.py`，使六个硬币的位置在垂直方向上比当前位置低10像素。保持其他所有元素的位置不变。
2. 修改`show_coins.py`，使最左边的硬币最先从屏幕上消失，最右边的硬币最后消失。
3. 尝试弄清楚以下代码行会产生什么结果。首先写下你的答案，然后在 Spyder 中运行代码进行验证。

```python
list('Hi Python')
```

## 智能游戏：添加智能

在我们的单人版四子棋中，计算机总是随机选择走法。这让我们能够专注于游戏的语音识别和文本转语音方面，而不是其复杂程度。

然而，当你与简单的计算机玩了几局后，你开始想知道是否有办法让我们的四子棋更具挑战性。答案是肯定的，在本章中，你将学习如何创建一个智能的四子棋对手。

在一种方法中，我们将要求脚本像人们玩游戏时那样，提前思考三步：计算机走两步，玩家走一步。

第一步，计算机检查某一步棋是否能立即赢得游戏。如果是，计算机就会走这一步。

在四子棋中提前思考两步意味着计算机试图阻止对手在下一回合获胜。这很复杂，因为有时计算机必须占据一个位置，而有时则必须避免占据某个位置。计算机将区分这两种情况，阻止某些走法并避免其他走法，以防止对手获胜。

通过提前思考三步，计算机将选择最有可能在三步之后为计算机带来胜利的路径。

第二种方法使用了一种可以归类为*机器学习*的方法。你将模拟一百万局双方都随机选择走法的游戏。然后记录结果和中间步骤。利用这些数据，计算机将在每一步进行学习，并选择最有可能带来胜利结果的走法。

我们将评估这两种策略的有效性，并选择更难被击败的那一种。然后，我们将为智能四子棋添加语音识别和文本转语音功能。

在此过程中，我还会在第xx页的“章末练习”中挑战你将同样的方法应用于井字棋游戏。一如既往，所有脚本都可在 https://www.nostarch.com/makepythontalk/ 获取，你应该为本章创建文件夹`/mpt/ch13/`。

### 新技能

- 让你的计算机游戏提前思考一步、两步和三步
- 理解深拷贝和赋值语句之间的区别
- 创建模拟游戏
- 使用基本的机器学习技能创建智能游戏
- 使用`pickle`保存和打开数据文件
- 测试游戏策略的有效性

### 提前三步思考策略

我们将首先使用鼠标点击版的四子棋来加速脚本测试。在我们加入提前三步思考的策略后，我们将重新添加语音功能。

#### 提前思考一步

在四子棋中提前思考一步很简单。计算机检查所有可能的下一步走法，如果其中某一步能立即带来胜利，计算机就会走这一步。

从本书资源中下载`conn_think1.py`并将其保存在你的章节文件夹中。这是基于第11章的`conn_click.py`脚本，但我修改了代码，使你对抗的是一个会提前思考一步的自动化玩家，而不是另一个人类玩家。

在第17章，你将学习如何选择你的对手：一个人类玩家、一个选择随机走法的简单自动化玩家（计算机），或者一个选择智能走法的自动化玩家。

代码清单13-1突出了`conn_think1.py`的关键部分。

```python
--snip--
from random import choice
from copy import deepcopy
--snip--
## 定义一个 horizontal4() 函数来检查水平方向是否连成4个
def horizontal4(x, y, color, board):
    win = False
    for dif in (-3, -2, -1, 0):
        try:
            if board[x+dif][y] == color \
            and board[x+dif+1][y] == color \
            and board[x+dif+2][y] == color \
            and board[x+dif+3][y] == color \
            and  x+dif >= 0:
                win = True
        except IndexError:
            pass
    return win
## 定义一个 vertical4() 函数来检查垂直方向是否连成4个
def vertical4(x, y, color, board):
--snip--
## 定义一个 win_game() 函数来检查是否有人赢得游戏
def win_game(num, color, board):
    win = False
    # 将列号和行号转换为二维列表 board 中的索引
    x = num-1
    y = len(board[x])-1
    # 检查所有获胜的可能性
    if vertical4(x, y, color, board) == True:
        win = True
    if horizontal4(x, y, color, board) == True:
        win = True
    if forward4(x, y, color, board) == True:
        win = True
    if back4(x, y, color, board) == True:
        win = True
    # 返回 win 中存储的值
    return win
--snip--
## 定义 best_move() 函数
def best_move():
    # 第一步走第4列
    if len(occupied[3]) == 0:
        return 4
    # 如果只有一列有空位，就走那一列
    if len(validinputs) == 1:
        return validinputs[0]
    # 否则，假设性地看看下一步会发生什么
    winner = []
    # 遍历所有可能的走法，看看是否有能立即获胜的走法
    for move in validinputs:
        tooccupy = deepcopy(occupied)
        tooccupy[move-1].append('red')
        if win_game(move,'red',tooccupy) == True:
            winner.append(move)
    # 如果有能立即获胜的走法，就走那一步
    if len(winner)>0:
        return winner[0]
def computer_move():
    global turn, rounds, validinputs
    # 选择最佳走法
    col = best_move()
    if col == None:
        col = choice(validinputs)
    # 计算该列中最低的可用行号
    row = 1+len(occupied[col-1])
--snip--
    # 检查玩家是否赢得了游戏
    if win_game(col, turn, occupied) == True:
--snip--
## 计算机先走
computer_move()
## 定义一个函数 conn() 将棋子放入单元格
def conn(x,y):
    # 声明全局变量
    global turn, rounds, validinputs
--snip--
    if win_game(col, turn, occupied) == True:
--snip--
    # 接下来计算机走
    if len(validinputs)>0:
        computer_move()
--snip--
```

代码清单13-1：在四子棋游戏中提前思考一步。

我们导入了所有需要的模块。特别是，我们从`random`模块导入了`choice()`，从`copy`模块导入了`deepcopy()`。`copy`模块是Python标准库的一部分，因此无需安装。



为了寻找最佳策略，我们将向前看一步，并假设性地观察如果采取某些行动会发生什么。我们需要`deepcopy()`来复制一个列表而不改变原始列表。在这个脚本中复制列表时，我们不能简单地使用赋值语句。Python中的赋值语句会创建一个指向原始列表对象的链接。如果我们修改了副本，也就修改了原始列表。修改原始列表并非我们的本意，并且会导致意外行为。

> 警告

Python中的赋值语句不会复制对象。相反，它们在目标和对象之间创建绑定。如果我们使用赋值语句在`conn_think1.py`中创建`occupied`列表的副本并对其进行修改，原始列表也会被修改。

## 提前思考两步

在四子棋中提前思考两步有点复杂。计算机的下一步棋要么会阻挡对手（也就是你），要么会帮助对手在下一回合赢得游戏。

我们将这两种情况分开讨论：如果计算机的走法能阻止对手获胜的机会，脚本就会选择它；如果计算机的走法会增加对手获胜的机会，脚本就会避免它。让我们用例子来演示这两种情况。

### 需要避免的走法

在这个例子中，计算机应该避免某种走法，以免对手在下一回合获胜。

在图13-2的左侧，轮到红方玩家走棋。如果红方玩家选择第6列作为下一步，对手就可以在接下来的回合中获胜，如图右侧所示。因此，红方玩家应该避免这一步。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_176_0.png)

图13-2：在这个例子中，红方玩家应该避免第6列。

这里，红方玩家走了一步让黄方获胜的棋。我们可以通过这个规则来避免那次失败：如果你下一步走`x`，而你的对手在两步之后在同一列`x`放置棋子并赢得游戏，你就应该在下一步避免走`x`。

### 需要阻挡的走法

在下一种情况下，计算机应该阻挡某种走法，以免对手在两步之内获胜。

在图13-3的左侧，轮到红方玩家走棋。如果红方玩家下一步不选择第3列，对手就可以选择第3列并在接下来的回合中获胜。因此，红方玩家应该阻挡这一步。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_176_1.png)

图13-3：红方玩家应该阻挡第3列。

这里，红方玩家走了不同的一步——第6列——然后输掉了游戏。所以规则如下：如果红方走下一步棋`x`，而黄方对手能在两步之内走不同的棋`y`并获胜，红方就应该在下一步阻挡黄方的棋`y`。

### 实现提前思考两步的策略

让我们通过使用刚才讨论的三种技术（一种用于思考一步，两种用于思考两步）来让计算机最多提前思考两步。

打开`conn_think1.py`，用清单13-2中定义的新`best_move()`函数替换其`best_move()`，并将新脚本保存为`conn_think2.py`放在你的章节文件夹中（或者你可以从本书资源中下载它）。

```python
--snip--
## 定义 best_move() 函数
def best_move():
    # 第一步走第4列
    if len(occupied[3]) == 0:
        return 4
    # 如果只有一列有空位，就走那一列
    if len(validinputs) == 1:
        return validinputs[0]
    # 否则，假设性地看看下一步会发生什么
    winner = []
    # 遍历所有可能的走法，看看是否有能获胜的走法
    for move in validinputs:
        tooccupy = deepcopy(occupied)
        tooccupy[move-1].append('red')
        if win_game(move, 'red', tooccupy) == True:
            winner.append(move)
    # 如果有能获胜的走法，就走它
    if len(winner) > 0:
        return winner[0]
    # 如果没有能获胜的走法，就提前看两步
    if len(winner) == 0 and len(validinputs) >= 2:
        loser = []
        # 检查你的对手是否有能获胜的走法
        for m1 in validinputs:
            for m2 in validinputs:
                if m2 != m1:
                    tooccupy = deepcopy(occupied)
                    tooccupy[m1-1].append('red')
                    tooccupy[m2-1].append('yellow')
                    if win_game(m2, 'yellow', tooccupy) == True:
                        winner.append(m2)
                if m2 == m1 and len(occupied[m1-1]) <= 4:
                    tooccupy2 = deepcopy(occupied)
                    tooccupy2[m1-1].append('red')
                    tooccupy2[m2-1].append('yellow')
                    if win_game(m2, 'yellow', tooccupy2) == True:
                        loser.append(m2)
        # 如果你的对手有能获胜的走法，就阻挡它
        if len(winner) > 0:
            return winner[0]
        # 如果你能走一步帮助对手获胜，就避免它
        if len(loser) > 0:
            myvalids = deepcopy(validinputs)
            for i in range(len(loser)):
                myvalids.remove(loser[i])
            if len(myvalids) > 0:
                return choice(myvalids)

--snip--
```

清单13-2：让计算机最多提前思考三步。

在新定义的函数`best_move()`中，脚本根据棋盘上当前的棋子来搜索最佳走法。如果这是游戏的第一步，函数会选择中间的列。如果只剩一步可走，函数会将最佳走法定义为唯一剩下的那一步。

如果还有多于一步可走，函数会检查每一种可能的走法，看看是否有任何走法能立即让红方玩家（计算机）获胜 ❶。如果有，函数会将该走法作为最佳走法返回，并将其存储在`winner`中。如果没有，函数将提前看两步，看看对手是否能在两步之内获胜 ❷。

函数检查两种不同的情况：如果红方玩家的走法`m1`（第一步）和黄方玩家的走法`m2`（第二步）导致黄方玩家在两步之内获胜，我们将走法`m2`添加到列表`winner`中 ❸。如果红方玩家的走法`m1`和黄方玩家的走法`m2=m1`导致黄方玩家在两步之内获胜，我们将走法`m2`添加到列表`loser`中 ❹。

脚本检查`winner`是否为空。如果不为空，计算机将选择对手的获胜走法来阻止对手获胜。否则，计算机将检查列表`loser`是否为空。如果不为空，计算机将避免`loser`中的所有元素，以免帮助对手获胜 ❺。

运行`conn_think2.py`并与计算机对战几次。你会注意到游戏有所改进，因为计算机现在可以提前思考两步，并试图阻止你在下一回合获胜。

> 试一试

运行`conn_think2.py`并尝试自己赢得游戏。注意计算机是否在出现机会时阻止你获胜。

## 提前思考三步

下一节将允许计算机在走棋之前最多提前思考三步。如果计算机在下一步没有获胜的走法，且对手在两步之内也没有获胜的走法，计算机将提前思考三步。

计算机将选择最有可能在三步之内获胜的下一步棋。特别是，如果存在一步能保证计算机在三步之内获胜的走法，计算机将选择那一步作为最佳走法。让我们用一个例子来演示。

### 三步获胜的示例

脚本`conn_think2.py`比`conn_think1.py`更难被击败，但并非不可能。一个精明的玩家会注意到，计算机错过了一些本可以在三步内获胜的走法。

这是一个例子。在图13-4的左侧，轮到计算机（红色玩家）走棋。如果计算机将棋子放入第3列，它就能保证在下一步获胜，因为对手（黄色玩家）只能阻挡第1列或第5列中的一个。然后，计算机可以在第三步占据另一列（第5列或第1列）并赢得游戏。

但相反，计算机选择了第6列，如图13-4右侧所示，错过了一个确保获胜的机会。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_179_0.png)

因此，我们应该对游戏进行进一步改进。你将构建一个能思考三步的策略。

### 实现三步前瞻策略

让我们允许计算机思考最多三步。

打开`conn_think2.py`，将新定义的`validmoves()`函数和代码清单13-3中高亮显示的部分添加到`best_move()`函数中，并将新脚本保存为`conn_think.py`，放在你的章节文件夹中。或者，你也可以从本书的资源中下载它。这是我们前瞻策略的完整脚本。

```
--snip--
## 定义 validmoves() 函数，确保未来的三步走法
## 不会导致任何列中的棋子超过六个
def validmoves(m1,m2,m3,occupied):
    validmove = False
    if m1 == m2 == m3 and len(occupied[m1-1]) <= 3:
        validmove = True
    if m1 == m2 and m2 != m3 and len(occupied[m1-1]) <= 4:
        validmove = True
    if m1 == m3 and m2 != m3 and len(occupied[m1-1]) <= 4:
        validmove = True
    if m3 == m2 and m2 != m1 and len(occupied[m3-1]) <= 4:
        validmove = True
    return validmove
## 定义 best_move() 函数
def best_move():
    # 第一步占据第4列
--snip--
## 否则，向前看三步
    ❶ if len(winner) == 0 and len(loser) == 0:
        # 查看所有可能的三步组合
        ❷ for m1 in validinputs:
            for m2 in validinputs:
                for m3 in validinputs:
                    if validmoves(m1,m2,m3,occupied) == True:
                        tooccupy3 = deepcopy(occupied)
                        tooccupy3[m1-1].append('red')
                        tooccupy3[m2-1].append('yellow')
                        tooccupy3[m3-1].append('red')
                        if win_game(m3, 'red', tooccupy3) == True:
                            ❸ winner.append(m1)
        # 查看是否有一步棋现在就能导致三步后获胜
        if len(winner)>0:
            ❹ cnt = {winner.count(x):x for x in winner}
            ❺ maxcnt = sorted(cnt.keys())[-1]
            ❻ return cnt[maxcnt]
--snip--
```

代码清单13-3：允许计算机思考最多三步。

我们首先定义`validmoves(m1,m2,m3,occupied)`，以确保游戏棋盘（由列表的列表`occupied`表示）上未来的三个假设走法`m1`、`m2`和`m3`不会导致任何列中的棋子超过六个。如果这三个走法导致七列中的任何一列包含超过六个棋子，该函数返回`False`；否则，它返回`True`。

与`conn_think2.py`中一样，计算机首先检查是否可以立即走出一步获胜的棋。如果是，它就会走那一步。如果不是，它会检查对手是否能在两步后走出一步获胜的棋。如果是，计算机会试图阻止它。

如果对手在两步后没有可用的获胜走法，计算机就会向前看三步 ❶。它检查所有三步的组合：计算机的下一步`m1`；对手的第二步`m2`；以及计算机的第三步`m3` ❷。如果某个组合能让玩家获胜，那么下一步`m1`就会被添加到列表`winner` ❸ 中。

然而，仅仅因为一个走法`x`在`winner`中，并不意味着这个走法能保证计算机在三步内获胜，因为它无法保证对手会在第二步选择`m2`。此外，`winner`可能包含多个值。因此，`best_move()`函数会寻找`winner`中出现频率最高的值，因为那是最有可能让计算机在三步内获胜的走法。

与Python中的大多数事情一样，有多种方法可以找到列表中出现频率最高的值。我们利用一种称为*列表推导式*的技巧来创建一个内联字典`cnt`。在这个字典中，键是走法在`winner`中出现的次数，值是该走法 ❶。例如，如果`winner`有六个元素`[7, 6, 6, 5, 5, 5]`，字典`cnt`将是`{1:7, 2:6, 3:5}`。然后我们对`cnt`中的键进行排序，以找到最高频率 ❷，并将其称为`maxcnt`。这里，`maxcnt`的值为3，因为一个值出现的最高次数是三次。最后，我们使用`maxcnt`来检索具有最高频率的字典元素 ❸。这里，走法5在`winner`中出现得最频繁。

如果你运行*conn_think.py*并玩游戏，你会发现计算机几乎不可能被击败。如果你每一步都走对，你可以打成平手。一旦你走错一步，计算机就会抓住机会赢得游戏。

> **动手试试**

> 运行*conn_think.py*五次，并尽力赢得每一场游戏。看看你能赢多少场。

## 机器学习策略

让四子棋变聪明的另一种方法是让计算机从实际的游戏结果中学习。你将生成一百万局双方都使用随机走法的游戏。你将记录每局游戏的中间步骤和结果。计算机将使用游戏结果数据来设计最佳策略。

在每一步，计算机都会查看所有与当前游戏棋盘具有相同游戏历史的游戏。它计算每个可能的下一步走法的平均结果，并选择最有可能带来有利结果的走法。

### 创建模拟游戏数据集

机器学习策略的第一步是生成可供学习的数据。我们将模拟两名玩家选择随机走法，并记录结果以及达到该结果所采取的步骤。尽管双方的走法都是随机的，但我们会重复游戏很多次。所有这些游戏中的随机性会被大数定律所抵消。因此，结果数据对计算机预测走法结果将极其有用。

> 在统计学中，大数定律指出，如果你多次进行相同的实验，平均结果应该接近期望值。参见 https://en.wikipedia.org/wiki/Law_of_large_numbers 上的一个例子。在我们的设定中，如果从大量试验中，走法A的平均结果优于走法B的平均结果，那么就应该选择走法A而不是走法B。

从本书的资源中下载`conn_simulation.py`。我在代码清单13-4中解释这个脚本。



# 四子棋游戏：机器学习策略

## 定义游戏模拟函数

首先，我们定义一个 `simulate()` 函数来生成一局完整的游戏。该函数使用随机选择的方式模拟玩家走棋，并记录每一步的走法。

```python
from random import choice
import pickle

## 定义一个 simulate() 函数来生成一局完整的游戏
def simulate():
    occupied=[list(),list(),list(),list(),list(),list(),list()]
    validinputs=[1,2,3,4,5,6,7]
## 定义一个 horizontal4() 函数来检查水平方向的四子连接
def horizontal4(x, y, turn):
    win = False
    for dif in (-3, -2, -1, 0):
--snip--
def win_game(col, row, turn):
    win=False
--snip--
    # 返回存储在 win 中的值
    return win
    # 红色玩家先走
    turn="red"
    # 记录所有中间走法
    moves=[]
    # 使用 winlose 记录游戏结果，默认值为0（平局）
    winlose=[0]
    # 最多进行42步
    for i in range(42):
        # 玩家随机选择一个走法
        col=choice(validinputs)
        row=len(occupied[col-1])+1
        moves.append(col)
        # 检查玩家是否获胜
        if win_game(col, row, turn)==True:
            if turn=='red':
                winlose[0]=1
            if turn=='yellow':
                winlose[0]=-1
            break
        # 将走法添加到 occupied 列表中以进行跟踪
        occupied[col-1].append(turn)
        # 更新有效走法列表
        if len(occupied[col-1])==6 and col in validinputs:
            validinputs.remove(col)
        # 将回合交给另一位玩家
        if turn=="red":
            turn="yellow"
        else:
```

## 应用数据：设计智能走法

下一步是使用结果数据为计算机设计智能走法。在每一步，计算机都会查询模拟数据，检索所有具有相同历史记录的对局。它会搜索所有可能的下一步走法，找出能带来最有利结果的那一步，并将其作为下一步走法。

下载`conn_ml.py`并将其保存在你的章节文件夹中。该脚本基于`conn_think.py`。清单 13-6 突出了主要区别。

```python
--snip--
## 已进行的走法历史
moves_made=[]
## 获取游戏数据
with open('conn_simulates.pickle', 'rb') as fp:
    gamedata=pickle.load(fp)
## 定义 best_move() 函数
def best_move():
    # 第一步走第4列
    if len(occupied[3])==0:
        return 4
    # 如果只有一列有空位，则使用该列
    if len(validinputs)==1:
        return validinputs[0]
    simu=[]
    for y in gamedata:
        if y[1:len(moves_made)+1]==moves_made:
            simu.append(y)
    # 现在我们查看下一步走法；
    outcomes={x:[] for x in validinputs}
    # 我们收集每种下一步走法的所有结果
    for y in simu:
        outcomes[y[len(moves_made)+1]].append(y[0])
    # 设置 bestoutcome 的初始值
    bestoutcome=-2;
    # 随机选择一个走法作为 best_move
    best_move=validinputs[0]
    # 遍历所有可能的下一步走法
    for move in validinputs:
        if len(outcomes[move])>0:
            outcome=sum(outcomes[move])/len(outcomes[move])
            # 如果平均结果优于当前最佳结果
            if outcome>bestoutcome:
                # 更新最佳结果
                bestoutcome=outcome
                # 更新最佳走法
                best_move=move
    return best_move
## 定义 computer_move() 函数
def computer_move():
    # 声明全局变量
    global turn, rounds, validinputs
    # 获取最佳走法
    col = best_move()
    if col==None:
        col = choice(validinputs)
--snip--
    moves_made.append(col)
--snip--
## 计算机先走
computer_move()
## 定义 conn() 函数，将棋子放入单元格
def conn(x,y):
    # 声明全局变量
    global turn, rounds, validinputs
--snip--
    moves_made.append(col)
--snip--
    # 计算机接下来走
    if len(validinputs)>0:
        computer_move()
--snip--
```

清单 13-6：采用机器学习策略的四子棋游戏程序

我们创建了一个新列表`moves_made` ① 来跟踪游戏中迄今为止的所有走法，以便稍后在`best_move()`中使用。我们打开模拟的四子棋游戏数据，并将其保存在列表`gamedata` ② 中。

在`best_move()`中，我们确保第一步总是将棋子放在第4列，因为这能给计算机带来开局优势 ③。我们检查是否只剩下一步可走，如果是，则直接将其作为下一步最佳走法。否则，我们检查所有与当前游戏具有相同历史记录的模拟对局，看看哪一步走法对红方玩家最有利。我们将该走法指定为最佳走法。我将在`ml_move.py`中使用一个具体例子详细解释我们是如何做到这一点的。

在 ④ 处，我们定义了`computer_move()`。当轮到计算机走棋时，它会调用`best_move()`来生成一步走法。计算机执行该走法，然后我们将该走法添加到列表`moves_made`中以跟踪游戏历史 ⑤。

我们设置计算机先走 ❻。之后，玩家点击进行他们的走法 ❼。人类玩家的走法也会被添加到`moves_made`中 ❽。如果游戏尚未结束，计算机将在你之后走棋 ❾。

运行`conn_ml.py`并玩几次游戏。你可能会惊讶地发现，相对容易获胜。机器学习策略远不如我们的三步法有效。我们将在本章后面探讨原因。

> **动手试试**
>
> 运行`conn_ml.py`并与计算机进行五局游戏。看看你能赢多少局。

## 测试两种策略的有效性

接下来，我们想衡量这两种策略的智能程度。我们将模拟一千局游戏并记录结果。在每一局中，智能计算机版本将与一个选择随机走法的简单计算机玩家对战。我们将看看智能玩家赢或平局多少次。

### 三步前瞻策略

我们将从三步版本开始。清单 13-7 所示的脚本`outcome_conn_think.py`让我们的两个计算机玩家对战一千次，然后打印出获胜、平局和失败的局数。

```python
import pickle
from random import choice
from copy import deepcopy

## 定义 simulate() 函数来玩一整局游戏
❶ def simulate():
    occupied=[list(),list(),list(),list(),list(),list(),list()]
    validinputs=[1,2,3,4,5,6,7]
--snip--
❷ def win_game(num, color, lst):
        win=False
--snip--
❸ def best_move():
        # 第一步走第4列
        if len(occupied[3])==0:
            return 4
--snip--
    # 红方玩家先走
    turn="red"
    # 跟踪所有中间走法
    moves_made=[]
```

### 机器学习策略

现在，我们将以同样的方式测试机器学习策略。下载`outcome_conn_ml.py`并将其保存在你的章节文件夹中。这与`outcome_conn_think.py`类似，因此我将在此仅强调不同之处：

```python
--snip--
    # 获取游戏数据
    with open('conn_simulates.pickle', 'rb') as fp:
        gamedata=pickle.load(fp)
## 基于机器学习策略定义 best_move() 函数
    def best_move():
        # 第一步选择第4列
        if len(occupied[3])==0:
            return 4
--snip--
with open('outcome_conn_ml.pickle', 'wb') as fp:
    pickle.dump(results,fp)
with open('outcome_conn_ml.pickle', 'rb') as fp:
    mylist=pickle.load(fp)
--snip--
```

首先，我们获取从`conn_simulation.py`生成的模拟游戏结果数据。其次，我们将`best_move()`的定义基于机器学习策略，而不是三步策略。

> **警告**
>
> 脚本`outcome_conn_ml.py`可能需要很长时间（最多几个小时）才能运行完成，具体取决于你的计算机速度。如果你不确定计算机的速度，请将游戏数量从 1,000 改为 100，然后先运行脚本。

我们调用`simulate()`一千次并记录结果，像之前一样打印出来。以下是输出示例：

```
the number of winning games is 882
the number of tying games is 0
the number of losing games is 118
```

在所有游戏中，计算机赢了 882 次，从未平局，输了 118 次——这比我们的三步策略输的次数少得多。让我们看看原因。

## 为什么机器学习策略在四子棋中效果不佳？

机器学习策略在我们的游戏中效果较差，主要原因是四子棋游戏中可用的走法太多：最多有 42 种。这意味着，从指数级来看，可能的游戏结果非常多。我们模拟了一百万局游戏，这听起来很多，但当数据分散在众多游戏结果中时，不可避免地有些游戏结果不会出现在模拟数据中。因此，对于许多游戏历史，不可能找到最佳策略。

举个例子，我们将用一个特定的游戏历史来测试机器学习策略。假设红方和黄方玩家都已经走了三步，接下来轮到红方走。此时的游戏棋盘如图 13-5 所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_189_0.png)

图 13-5：一次游戏模拟

我们将在代码中模拟这个游戏设置，看看我们的机器学习策略如何决定下一步走法。输入`ml_move.py`，如清单 13-8 所示。

```python
import pickle
validinputs=[1,2,3,4,5,6,7]
## 一个游戏历史
moves_made=[4,5,4,5,4,5]
## 游戏棋盘
occupied = [list(),list(),list(),
            ['red','red','red'],
            ['yellow','yellow','yellow'],
            list(),list()]

## 获取游戏数据
with open('conn_simulates.pickle', 'rb') as fp:
    gamedata=pickle.load(fp)

simu=[]
for y in gamedata:
    if y[1:len(moves_made)+1]==moves_made:
        simu.append(y)

## 现在我们查看下一步走法
outcomes={x:[] for x in validinputs}
## 我们收集每个下一步走法的所有结果
for y in simu:
    outcomes[y[len(moves_made)+1]].append(y[0])

print(outcomes)

## 设置 bestoutcome 的初始值
bestoutcome=-2;
## 随机选择一个走法作为 best_move
best_move=validinputs[0]
## 遍历所有可能的下一步走法
for move in validinputs:
    if len(outcomes[move])>0:
        outcome=sum(outcomes[move])/len(outcomes[move])
        print(f'when the next move is {move}, the average outcome is {outcome}')
        # 如果该走法的平均结果优于当前最佳走法
        if outcome>bestoutcome:
            # 更新 bestoutcome
            bestoutcome=outcome
            # 更新最佳走法
            best_move=move

print(f'the best next move is {best_move}')
```

清单 13-8：搜索最佳的机器学习策略走法。

我们导入`pickle`，它使我们能够处理以`pickle`格式保存的数据集。我们打开模拟数据文件`conn_simulates.pickle`，该文件是在`conn_simulation.py`中创建的。数据保存在`gamedata`列表中。

此时，红方玩家可以在下一步将棋子放入七列中的任何一列，因此我们在`validinputs` ❶ 中包含了所有七个值。我们将图 13-4 中已经走过的六步 `[4, 5, 4, 5, 4, 5]` 保存在列表`moves_made` ❷ 中。列表的列表`occupied`用于跟踪当前游戏棋盘上的棋子位置 ❸。

我们检查一百万局模拟游戏数据，看看是否有任何游戏与当前游戏的历史记录匹配。如果有，我们将所有匹配的历史游戏放入列表`simu` ❹ 中。然后我们关注所有这些游戏中的第七步。我们查看与七个可能走法（1 到 7）相关的所有游戏的结果（赢、输或平），并将它们放入字典`outcomes`中。

然后我们打印出`outcomes`的内容 ❺：

```
{1: [], 2: [-1, 1], 3: [1], 4: [1], 5: [-1], 6: [-1, -1, 1], 7: [-1]}
```

当你运行`ml_move.py`时，结果会有所不同，因为模拟数据是随机生成的。

如你所见，有九局游戏具有相同的游戏历史：没有一局在下一步将棋子放入第 1 列，两局使用第 2 列，一局使用第 3 列，依此类推。方括号内的值 -1、0 和 1 分别表示红方玩家输、平和赢。

为了帮助我们比较七种走法中哪一种能为红方玩家带来最佳结果，我们计算每种走法的平均结果 ❻。如果一种走法 100% 导致胜利，平均结果为 1；如果一种走法导致 50% 胜利和 50% 失败，平均结果为 0；如果一种走法 100% 导致失败，平均结果为 -1。

我们打印出平均结果 ❼（对于走法 1，我们没有结果，因为`simu`中没有模拟游戏使用此走法）：

```
when the next move is 2, the average outcome is 0.0
when the next move is 3, the average outcome is 1.0
when the next move is 4, the average outcome is 1.0
when the next move is 5, the average outcome is -1.0
when the next move is 6, the average outcome is -0.3333333333333333
when the next move is 7, the average outcome is -1.0
```

走法 3 和 4 都导致平均结果为 1。脚本打印出第一个最佳走法，在这种情况下是 3 ❽：

```
the best next move is 3
```

然而，当我们查看游戏中的这一步（图 13-6）时，可以清楚地看到它并不是我们本可以采取的最佳走法。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_191_0.png)

如你所见，机器学习策略的问题在于，我们没有足够多与游戏历史记录相匹配的模拟对局。



你可能会想，我们是否可以通过增加模拟对局的数量来解决这个问题。答案是肯定的，也是否定的。增加模拟对局的数量会使策略更智能，但也会使数据量增大到足以拖慢机器学习脚本的响应速度，因此玩家将不得不等待很长时间才能让计算机走出一步。这就是使用机器学习时的权衡。

让我们通过将模拟对局的数量增加到一千万来测试一下。生成这些数据需要几个小时。我们使用更大的数据集重新运行`ml_move.py`，得到以下输出：

```
{1: [-1, 1, -1, 1, -1, -1, 1, 1, -1, -1, -1, 1, 1, -1, 1],
2: [1, 1, -1, 1, 1, 1, 1, -1, -1, 1, 1, -1, 1, 1],
3: [-1, -1, -1, -1, -1, 1, -1, -1, -1, -1, -1],
4: [1, 1, 1, 1, 1, 1, 1, 1, 1],
5: [1, 1, 1, 1, 1, 1, -1],
6: [-1, -1, 1, -1, -1, 1, 1, -1, 1, 1, -1, 1, -1],
7: [1, -1, 1, -1, -1, -1, 1, -1, 1, -1, 1]}
when the next move is 1, the average outcome is -0.06666666666666667
when the next move is 2, the average outcome is 0.42857142857142855
when the next move is 3, the average outcome is -0.8181818181818182
when the next move is 4, the average outcome is 1.0
when the next move is 5, the average outcome is 0.7142857142857143
when the next move is 6, the average outcome is -0.07692307692307693
when the next move is 7, the average outcome is -0.2
the best next move is 4
```

我们有了更多数据作为决策依据，机器学习策略正确地推荐了第4列，从而得到了图13-7。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_192_0.png)

图13-7：使用一千万次模拟对局后，策略做出了正确的移动。

> 试一试

在`conn_simulation.py`中将模拟对局的数量改为五百万。使用`conn_ml.py`进行游戏，并比较响应时间和机器学习策略的能力。最后，使用新数据运行`outcome_conn_ml.py`，看看智能玩家获胜的频率。（警告：此过程可能耗时较长。）

### 语音控制的智能四子棋游戏

让我们通过为智能四子棋游戏添加语音识别和文本转语音功能来结束本章。

#### 一个能提前思考的语音控制游戏

我们将把两个脚本`conn_think.py`和`conn_hs.py`合并成`conn_think_hs.py`。从本书资源中下载此文件并将其保存在你的章节文件夹中。主要区别如代码清单13-9所示。

```
--snip--
1 def best_move():
    # 第一步走第4列
    if len(occupied[3])==0:
        return 4
--snip--
## 定义 computer_move() 函数
2 def computer_move():
    global turn, rounds, validinputs
    # 选择最佳移动
    3 col=best_move()
    if col==None:
        col=choice(validinputs)
    print_say(f"计算机选择了第 {col} 列。")
--snip--
    # 检查玩家是否获胜
    if win_game(col, turn, occupied)==True:
        # 如果有玩家获胜，则使所有移动无效，结束游戏
        validinputs=[]
        4 print_say(f"恭喜玩家 {turn}，你赢了！")
        messagebox.showinfo("游戏结束",f"恭喜玩家 {turn}，你赢了！")
    # 如果所有单元格都被占据且没有赢家，则为平局
    if rounds==42:
        print_say("游戏结束，平局！")
        messagebox.showinfo("平局","游戏结束，平局！")
--snip--
## 计算机先走
5 computer_move()
## 添加一个用于替换的单词字典
to_replace = {'number ':"", 'cell ':"", 'column ':"",
              'one':'1', 'two':'2', 'three':'3',
              'four':'4', 'for':'4', 'five':'5',
              'six':'6', 'seven':'7'}
## 开始一个 while 循环来接收语音输入
while len(validinputs)>0:
    # 询问你的移动
    print_say(f"玩家 {turn}，你的下一步是什么？")
    # 捕获你的语音输入
    inp= voice_to_text().lower()
    print_say(f"你说的是 {inp}。")
    for x in list(to_replace.keys()):
        inp = inp.replace(x, to_replace[x])
    try:
        col=int(inp)
    except:
        print_say("抱歉，输入无效！")
        continue
    # 如果 col 不是有效的移动，则重试
    if col not in validinputs:
        print_say("抱歉，这不是有效的移动！")
        continue
    # 如果你的语音输入是有效的列号，则执行该移动
    else:
        # 计算该列中最低的可用行号
        row=len(occupied[col-1])+1
--snip--
        print_say(f"恭喜玩家 {turn}，你赢了！")
--snip--
        print_say("游戏结束，平局！")
--snip--
    if len(validinputs)>0:
        computer_move()
--snip--
```

代码清单13-9：一个使用三步策略的语音控制四子棋游戏

函数`best_move()`与脚本`conn_think.py`中的相同❶。我们定义了`computer_move()`❷，它使用`best_move()`来选择移动，并大声说出所选的列❸。如果计算机的移动赢得或平了游戏，脚本也会宣布❹。

然后计算机走出游戏的第一步❺，并开始一个`while`循环，只要列表`validinputs`不为空，循环就持续运行❻。在每次迭代中，脚本捕获你的语音输入，这应该是你想要放入棋子的列号。你可以说“number five”或“5”。然后它将语音命令转换为整数，以匹配`validinputs`中的格式❼，这样它就可以将你的输入与列表进行比较。如果你说了无法转换为整数的内容，脚本会说：“抱歉，输入无效。”

如果你给出了无效的移动❽，脚本会说：“抱歉，这不是有效的移动。”如果你的移动有效❾，脚本会将棋子放在游戏板上。在此过程中，它会检查你是否赢得了游戏或平局，如果是，会大声宣布。如果游戏尚未结束，计算机会走出一步。

运行脚本并与计算机玩语音控制的游戏。你会注意到游戏更具挑战性，也更有趣。

#### 使用机器学习的语音控制游戏

我们将把之前创建的两个脚本`conn_ml.py`和`conn_hs.py`合并成`conn_ml_hs.py`。从本书资源中下载该文件并将其保存在你的章节文件夹中。代码清单13-10显示了主要区别。

```
--snip-
import pickle
--snip--
## 已进行的移动历史
moves_made=[]
## 获取游戏数据
with open('conn_simulates.pickle', 'rb') as fp:
    gamedata=pickle.load(fp)
## 基于机器学习定义 best_move() 函数
def best_move():
    # 第一步走第4列
    if len(occupied[3])==0:
        return 4
--snip--
## 定义 computer_move() 函数
def computer_move():
    global turn, rounds, validinputs
    # 选择最佳移动
    move=best_move()
    if move==None:
        move=choice(validinputs)
    print_say(f"计算机决定占据单元格 {move}。")
--snip-
    moves_made.append(move)
--snip--
## 计算机先走
computer_move()
## 开始一个无限循环来接收语音输入
while len(validinputs)>0:
    # 询问你的移动
    print_say(f"玩家 {turn}，你的下一步是什么？")
    # 捕获你的语音输入
    inp= voice_to_text().lower()
--snip--
    moves_made.append(inp)
--snip--
        # 计算机移动
        if len(validinputs)>0:
            computer_move()
--snip--
```

代码清单13-10：一个使用机器学习策略的语音控制四子棋游戏

其工作方式与语音控制的三步版本相同。运行脚本并玩一局游戏。你会发现游戏很有趣，但比三步策略更容易击败。

### 总结

在本章中，你通过使用两种方法创建了智能的语音控制图形化四子棋游戏：三步前瞻策略和机器学习策略。这教授了一些重要的推理技能——我们如何让脚本变得智能？——以及一些基本的机器学习技能。

你学会了将这两种策略进行概括，并将其应用于特定的游戏。你可以运用这些技能来创建你自己的智能语音控制游戏。

### 章末练习

- 1. 修改`conn_think1.py`，使人类玩家先走，计算机后走。

- 2. 将`ttt_click.py`和`conn_think1.py`合并，创建一个鼠标点击版本的井字棋游戏，其中计算机能提前思考一步。

- 3. 基于`ttt_click.py`和`conn_think2.py`，创建一个鼠标点击版本的井字棋游戏，其中计算机能提前思考两步。

- 4. 在`conn_think.py`中定义的`best_move()`函数中，如果列表`winner`有八个元素`[7, 7, 4, 5, 6, 6, 6, 6]`，那么`cnt`、`maxcnt`和`cnt[maxcnt]`的值分别是多少？

- 5. 基于`ttt_click.py`和`conn_think.py`，设计一个鼠标点击版本的井字棋游戏，其中计算机能提前思考三步。

- 6. 模拟一百万次井字棋游戏，并将游戏结果和中间步骤保存为`ttt_simulates.pickle`。然后创建一个鼠标点击版本的井字棋游戏，其中计算机使用机器学习策略，类似于我们在`conn_simulation.py`和`conn_ml.py`中所做的。

- 7. 修改`outcome_conn_think.py`和`outcome_conn_ml.py`，以测试三步策略和机器学习策略在你刚刚创建的井字棋游戏中的有效性。

- 8. 运行`conn_simulation.py`后，我们从数据集`conn_simulates.pickle`中打印了10条观察结果，如代码清单13-5所示。第10条观察结果是`[-1, 1, 4, 1, 4, 1, 2, 4, 5, 6, 6, 6, 3]`。谁赢得了第10局游戏？这四个棋子是垂直、水平还是对角线连接的？

## 14

### 金融应用

语音识别和文本转语音技术可以应用于你生活的许多方面，包括金融市场。你在这里学到的技术可以轻松地推广并应用于你感兴趣的任何领域。

在本章中，你将构建三个项目：一个告诉你任何公司最新股价的应用程序；一个构建股价可视化图表的脚本；以及一个使用近期每日股价来计算回报率、运行回归分析并进行详细分析的应用程序。

一如既往，所有脚本都可通过本书资源页面获取，网址为 https://www.nostarch.com/makepythontalk/。首先为本章创建文件夹`/mpt/ch14/`。

#### 新技能

- 获取实时和每日股价信息

- 了解 JSON 数据以及如何将其重新格式化为可读形式并导入 Python

- 自动化根据公司名称获取股票代码的过程

- 使用图表和图形可视化金融数据

- 执行回归分析并解释结果

### Python，Facebook 的股价是多少？

在这个项目中，你将使用`yahoo_fin`包根据股票的代码获取实时价格信息。*代码*是一串字符或代码，用于唯一标识一只股票。大多数人不会知道一家公司对应的代码。

这提供了逆向操作的机会。你将学习如何从网络上抓取数据，根据公司名称获取股票代码。当你在程序中输入公司名称时，Python 会告诉你该公司股票的代码。最后，你将添加文本转语音和语音识别功能。

### 获取最新股价

`yahoo_fin`包允许你从雅虎财经获取最新的股价信息。这个包不在 Python 标准库中，因此你需要先使用 pip 安装它。

打开你的 Anaconda 提示符（在 Windows 中）或终端（在 Mac 或 Linux 中），激活虚拟环境`chatting`，然后运行以下命令（注意包名中间的下划线）：

```
pip install yahoo_fin
```

接下来，打开你的 Spyder 编辑器，将代码清单 14-1 保存为`live_price.py`，放在你的章节文件夹中。要使用此脚本，你需要事先找到你感兴趣的股票的代码。

```
from yahoo_fin import stock_info as si

## Start an infinite loop
while True:
    # Obtain ticker symbol from you
    ticker = input("Which stock (ticker symbol) are you looking for?\n")
    # If you want to stop, type in "done"
    if ticker =="done":
        break
    # Otherwise, type in a stock ticker symbol
    else:
        # Obtain stock price from Yahoo!
        price = si.get_live_price(ticker)
        # Print out the stock price
        print(f"The stock price for {ticker} is {price}.")
```

*代码清单 14-1：获取实时股价*

我们从`yahoo_fin`包中导入`stock_info`模块，并使用别名`si`❶。然后，我们将脚本置于无限循环中❷，以持续获取你输入的股票代码请求❸。每当你想停止脚本时，可以输入`done`❹。否则，脚本会自动继续从雅虎财经获取你请求公司的最新股价信息❺。最后，脚本打印出股价信息。

以下是与脚本交互的输出示例，用户输入以粗体显示：

```
Which stock (ticker symbol) are you looking for?
**MSFT**
The stock price for MSFT is 183.25.

Which stock (ticker symbol) are you looking for?
**AAPL**
The stock price for AAPL is 317.94000244140625.

Which stock (ticker symbol) are you looking for?
**done**
```

如你所见，我输入了微软和苹果的代码（分别是 MSFT 和 AAPL），脚本返回了它们的最新价格。

请注意，苹果股票的价格在小数点后有很多位数字。我们稍后会调整这一点，使所有股价只显示小数点后两位。

> **动手试试**

运行`live_price.py`，查找亚马逊（AMZN）和特斯拉（TSLA）的股价。然后访问网站 https://finance.yahoo.com/，检查价格是否与你的结果接近。

要使脚本工作，你需要公司的股票代码，例如 GS、MSFT 或 AAPL。你可能会想，如果我不知道我感兴趣的股票代码怎么办？如果我只知道公司名称，比如高盛、微软或苹果，Python 能找到它吗？答案是肯定的，这正是你在第 5 章学到的网络抓取技能派上用场的时候。

### 查找股票代码

很多时候，我们只知道公司名称而不知道代码。这个脚本会在你输入公司名称时找到代码。这很重要，因为我们的最终目标是在金融市场中创建语音控制的应用程序。Python 脚本通过语音命令获取代码相对困难，但获取公司名称要容易得多。



我们需要首先找到一个可以可靠提供公司代码的网站。我们将使用雅虎财经，并使用 URL `https://query1.finance.yahoo.com/v1/finance/search?q=` 加上你要查询的公司名称来查询该网站。例如，如果你在末尾输入 *Bank of America*，你将得到一组 Python 友好的数据结果，如图 14-1 所示。

这些数据以 *JSON* 格式格式化，*JSON* 是 *JavaScript Object Notation* 的缩写。这种文件格式用于浏览器-服务器通信，使用人类可读的文本来存储和传输数据对象。JSON 源自 JavaScript，但现在是一种独立于语言的数据格式，被许多编程语言使用，包括 Python。

为了使 JSON 数据更易于阅读，我们将使用在线 JSON 数据格式化器 `https://jsonformatter.curiousconcept.com/`。打开该 URL，你会看到一个类似于图 14-2 的屏幕。

图 14-2：一个格式化 JSON 数据的网站

将图 14-1 中的数据粘贴到指定区域，然后点击 **Process** 按钮。格式化器会将数据转换成更易读的格式，如代码清单 14-2 所示。

```
{
  ❶ "explains":[

  ],
  "count":18,
  ❷ "quotes":[
  ❸ {
    "exchange":"NYQ",
    "shortname":"Bank of America Corporation",
    "quoteType":"EQUITY",
    ❹ "symbol":"BAC",
    "index":"quotes",
    "score":208707.0,
    "typeDisp":"Equity",
    "longname":"Bank of America Corporation",
    "isYahooFinance":true
  },
  {
    "exchange":"NYQ",
    "shortname":"Bank of America Corporation Non",
    "quoteType":"EQUITY",
    "symbol":"BAC-PL",
    "index":"quotes",
    "score":20322.0,
    "typeDisp":"Equity",
    "longname":"Bank of America Corporation",
    "isYahooFinance":true
  },
  {
    "exchange":"NYQ",
    "shortname":"Bank of America Corporation Dep",
    "quoteType":"EQUITY",
    "symbol":"BAC-PC",
    "index":"quotes",
    "score":20183.0,
    "typeDisp":"Equity",
    "longname":"Bank of America Corporation",
    "isYahooFinance":true
  },

--snip--
}
```

代码清单 14-2：股票代码搜索的格式化 JSON 数据

该数据集是一个包含多个元素的大型字典，键值包括 `explains` ❶、`count`、`quotes` ❷ 等。我们需要的股票代码信息隐藏在 `quotes` 键对应的值中，这是一个包含多个字典的列表。第一个字典包含 `exchange`、`shortname`、`quoteType` 等键——以及重要的 `symbol` ❸，其值为 `BAC`，即我们需要的代码 ❹。

接下来，我们使用一个 Python 脚本根据上述模式提取代码。脚本 `get_ticker_symbol.py`（如代码清单 14-3 所示）完成了这项工作。

```
import requests

## Start an infinite loop
❶ while True:
    # Obtain company name from you
    ❷ firm = input("Which company's ticker are you looking for?\n")
    # If you want to stop, type in "done"
    ❸ if firm =="done":
        break
    # Otherwise, type in a company name
    ❹ else:
        ❺ try:
            # Extract the source code from the website
            url = 'https://query1.finance.yahoo.com/v1/finance/search?q='+firm
            response = requests.get(url)
            # Read the JSON data
            response_json = response.json()
            # Obtain the value corresponding to "quotes"
            ❻ quotes = response_json['quotes']
            # Get the ticker symbol
            ❼ ticker = quotes[0]['symbol']
            # Print out the ticker
            print(f"The ticker symbol for {firm} is {ticker}.")
        ❽ except:
            print("Sorry, not a valid entry!")
            continue
```

代码清单 14-3：根据公司名称查找股票代码

我们导入 `requests` 模块，它允许 Python 发送超文本传输协议（HTTP）请求。在 ❶ 处，我们启动一个无限循环，在每次迭代中请求你的书面输入 ❷。要退出循环，请输入 `done` ❸。否则，你输入公司名称 ❹。我们使用异常处理来防止程序崩溃 ❺。

我们进入 JSON 数据，提取与键 `quotes` 对应的列表 ❻。然后我们访问第一个元素，查找与键 `symbol` 对应的值 ❼。脚本在 IPython 控制台中打印出股票代码。如果没有结果，脚本将打印 "Sorry, not a valid entry!" ❽。

多次运行该脚本并搜索几家公司以检查其是否有效。以下是与脚本的一次交互输出：

```
Which company's ticker are you looking for?
**ford motor**
The ticker symbol for ford motor is F.

Which company's ticker are you looking for?
**walt disney company**
The ticker symbol for walt disney company is DIS.

Which company's ticker are you looking for?
**apple**
The ticker symbol for apple is AAPL.

Which company's ticker are you looking for?
**done**
```

如你所见，该脚本适用于单字名称的公司（如 Apple）以及较长的名称（如 Walt Disney Company）。

> **动手试试**

使用 `get_ticker_symbol.py` 查找通用汽车（General Motors）和宝洁公司（Procter & Gamble）的股票代码。

### **通过语音获取股票价格**

现在我们将把脚本 `live_price.py` 和 `get_ticker_symbol.py` 结合起来，并添加语音识别和文本转语音功能。在 Spyder 编辑器中输入清单 14-4，并将其保存为 `live_price_hs.py` 到你的章节文件夹中，或者从本书资源中下载该脚本。

```
import requests
from yahoo_fin import stock_info as si

from mptpkg import voice_to_text, print_say

## Start an infinite loop
while True:
    # Obtain company name from you
    print_say("Which company's stock price do you want to know?")
    firm=voice_to_text()
    print_say(f"You just said {firm}.")
    # If you want to stop, type in "stop listening"
    if firm =="stop listening":
        print_say("OK, goodbye then!")
        break
    # Otherwise, say a company name
    else:
        try:
            # Extract the source code from the website
            url = 'https://query1.finance.yahoo.com/v1/finance/search?q='+firm
            response = requests.get(url)
            # Read the JSON data
            response_json = response.json()
            # Obtain the value corresponding to "quotes"
            quotes = response_json['quotes']
            # Get the ticker symbol
            ticker = quotes[0]['symbol']

            # Obtain live stock price from Yahoo!
            price = round(float(si.get_live_price(ticker)),2)
            # Speak the stock price
            print_say(f"The stock price for {firm} is {price}.")
        # In case the price cannot be found, the program will tell you
        except:
            print_say("Sorry, I cannot find what you are looking for!")
        continue
```

*清单 14-4：使用语音获取实时股票价格*

我们现在从本地 `mptpkg` 包导入 `print_say()` 和 `voice_to_text()`，以添加文本转语音和语音识别功能。

在 ❶ 处，我们启动一个无限循环，请求你的语音输入 ❷。要退出循环，你说 "Stop listening" ❸。否则，你说一个公司名称 ❹，脚本会搜索股票代码。我们在这里使用 `try` 和 `except` 来防止脚本因雅虎财经没有结果而崩溃 ❺。

我们将雅虎财经的股票价格保存在 `price` ❻ 中。请注意，我们使用 `round()` 将股票价格四舍五入到小数点后两位。脚本会说出公司的股票价格 ❼，或者如果没有结果，会说 "Sorry, I cannot find what you are looking for!" ❽。

> **注意** 虽然此脚本中股票代码搜索的结果相对准确，但错误确实会发生。自动股票代码搜索的目的是通过语音命令按公司名称获取股票价格。请确保以足够清晰的方式说出公司名称，以便脚本返回正确的股票代码。例如，使用 "Ford Motor" 而不是 "Ford"。

以下是示例交互：

```
Which company's stock price do you want to know?
You just said **JPMorgan Chase**.
The stock price for JPMorgan Chase is 97.31.

Which company's stock price do you want to know?
You just said **Goldman Sachs**.
The stock price for Goldman Sachs is 196.49.

Which company's stock price do you want to know?
You just said **stop listening**.
OK, goodbye then!
```

> **动手试试**

使用 `live_price_hs.py` 查找强生公司（Johnson & Johnson）和麦当劳（McDonald's）的最新股票价格。

### 语音控制的数据可视化

分析数据（如寻找股票走势中的模式）的一种有效方法是通过数据可视化。*数据可视化*将数据置于可视化上下文中，如图表和图形，使人类大脑易于理解。

你在本章第一个项目中获得的价格是股票的最新价格。也就是说，你为每只股票获得了一个数据点。然而，为了更多地了解股票，最好获取该股票近期价格的记录，以便了解其速度和方向。例如：股票是保持在大致相同的水平，还是在上涨或下跌？如果是，这种变化有多快？

在这个项目中，你将从雅虎财经获取近期的每日股票价格信息。然后你将绘制图表，查看随时间推移的价格变动，以检测模式和趋势。你还将学习创建蜡烛图，以便查看日内股票走势模式。设置好这些后，我们将添加语音识别和文本转语音功能。

### 创建股票价格图表

我们将使用 `pandas_datareader` 模块和 `matplotlib` 来创建过去六个月的股票价格图表。首先你将学习如何提取数据，然后学习如何创建图表。

在开始之前，你需要安装一些第三方模块。转到你的 Anaconda 提示符（在 Windows 中）或终端（在 Mac 或 Linux 中），激活虚拟 `chatting` 环境；然后逐行运行以下代码：

```
conda install pandas
conda install matplotlib
pip install pandas_datareader
```

按照说明完成安装。`pandas_datareader` 模块将来自各种来源的在线数据提取到 `pandas` DataFrame 中。然后在你的 Spyder 编辑器中输入清单 14-5，并将脚本保存为 `price_plot.py` 到你的章节文件夹中。

```
import matplotlib.pyplot as plt
from pandas_datareader import data as pdr
import matplotlib.dates as mdates

## Set the start and end dates
start_date = "2020-09-01"
end_date = "2021-02-28"

## Choose stock ticker symbol
ticker = "TSLA"
## Get stock price
stock = pdr.get_data_yahoo(ticker, start=start_date, end=end_date)
print(stock)
## Obtain dates
stock['Date']=stock.index.map(mdates.date2num)
## Choose figure size
fig = plt.figure(dpi=128, figsize=(10, 6))
## Format date to place on the x-axis
formatter = mdates.DateFormatter('%m/%d/%Y')
plt.gca().xaxis.set_major_formatter(formatter)
## Plot data.
plt.plot(stock['Date'], stock['Adj Close'], c='blue')
## Format plot.
plt.title("The Stock Price of Tesla", fontsize=16)
plt.xlabel('Date', fontsize=10)
fig.autofmt_xdate()
plt.ylabel("Price", fontsize=10)
plt.show()
```

*清单 14-5：创建股票价格图表的脚本*

我们导入模块，然后指定要提取的数据的开始和结束日期 ❶。这些日期目前是硬编码的。我们稍后会使日期动态化。日期应采用 *YYYY-MM-DD* 格式。在这种情况下，我们将使用从 2020 年 9 月 1 日到 2021 年 2 月 28 日的六个月期间。我们还提供了股票的代码符号——在这种情况下，是特斯拉，代码符号为 `TSLA` ❷。

我们使用 `pandas_datareader` 模块中的 `get_data_yahoo()` 提取每日股票价格信息，并将数据保存为名为 `stock` 的 pandas DataFrame ❸。数据集如下所示：

| Date | High | Low | ... | Volume | Adj Close |
|---|---|---|---|---|---|
| 2020-09-01 | 502.489990 | 470.510010 | ... | 90119400 | 475.049988 |



# 股票数据可视化

## 数据概览

| 日期 | 最高价 | 最低价 | ... | 交易量 | 调整后收盘价 |
|------|--------|--------|-----|--------|--------------|
| 2020-09-02 | 479.040009 | 405.119995 | ... | 96176100 | 447.369995 |
| 2020-09-03 | 431.799988 | 402.000000 | ... | 87596100 | 407.000000 |
| 2020-09-04 | 428.000000 | 372.019989 | ... | 110321900 | 418.320007 |
| 2020-09-08 | 368.739990 | 329.880005 | ... | 115465700 | 330.209991 |
| ... | ... | ... | ... | ... | ... |
| 2021-02-22 | 768.500000 | 710.200012 | ... | 37269700 | 714.500000 |
| 2021-02-23 | 713.609985 | 619.000000 | ... | 66606900 | 698.840027 |
| 2021-02-24 | 745.000000 | 694.169983 | ... | 36767000 | 742.020020 |
| 2021-02-25 | 737.210022 | 670.580017 | ... | 39023900 | 682.219971 |
| 2021-02-26 | 706.700012 | 659.510010 | ... | 41011300 | 675.500000 |

[123 行 x 6 列]

该数据集使用日期作为索引。123 行代表这六个月期间的 123 个交易日。六列代表每个交易日的以下信息：最高价、最低价、开盘价、收盘价、交易量和调整后收盘价。

## 绘制股价图

然后我们将数据集的时间戳索引读取为数字，并将其保存为额外的（第七）列 ❹。这一步是必要的，因为数据集不将索引识别为单独的变量，但我们需要日期信息用作图表中的 x 轴。然后我们使用 `matplotlib.pyplot` 中的 `figure()` 函数指定图表的大小和分辨率，并将生成的图形命名为 `fig` ❺。`dpi=128` 参数使输出为每英寸 128 像素。`figure=(10,6)` 参数将图表设置为 10 英寸宽、6 英寸高。

> DPI 代表（打印机）每英寸点数，源自数字时代之前。如今，它实际上代表每英寸像素，所以 DPI 有点用词不当。

我们使用 `matplotlib.dates` 中的 `DateFormatter()` 方法指定我们想要显示的日期格式 ❻。我们通过使用 `plot()` 进行实际绘图 ❼。前两个参数分别是用于 x 轴和 y 轴的变量。我们还使用第三个参数指定颜色。在这种情况下，我们将调整后收盘价与日期进行绘图，并使用蓝色作为颜色。

> 调整后收盘价是经过股票拆分和现金股息调整后的收盘价。它是衡量投资者总回报的更准确指标，因为它包括股息收益率和资本利得。在许多情况下，它与收盘价相同。

从 ❽ 开始，我们在图表上添加标题，并为 x 轴和 y 轴添加标签。我们还使用 `autofmt_xdate()` 将 x 轴上的日期对角显示，以防止文本重叠。

最后，调用 `show()` 来显示实际的绘图 ⑨。图 14-3 展示了输出结果。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_209_0.png)

图 14-3：特斯拉从 2020 年 9 月到 2021 年 2 月的股价图

我们可以看到特斯拉在过去六个月的价格走势模式。2020 年 9 月初，该股价格低于每股 500 美元，但在 12 月底飙升至每股 800 美元以上，随后在 2 月中旬略有下跌。这种可视化方式比之前的股票 DataFrame 输出更易于阅读（且信息更丰富）！

> 注意：如果你找不到生成的图表，图表会显示在 Spyder IDE 的“绘图”窗格中。你可能需要点击“绘图”标签页才能看到它们。

### 动手试试

运行 `price_plot.py`，为 Facebook（股票代码 FB）生成从 2020 年 9 月 1 日到 2021 年 3 月 1 日的股价图。

## 创建 K 线图

股价图非常适合使用每日单个观测值来总结模式。有时你对日内价格变动感兴趣，例如给定日期内的价格波动范围、收盘价是高于还是低于开盘价等等。使用 K 线图，我们可以每天为一只股票可视化四个信息：每日最高价、每日最低价、开盘价和收盘价。

以下脚本生成亚马逊股票在 2021 年 2 月的 K 线图。我不建议使用超过一个月的股价数据，因为图表可能会变得过于拥挤，难以识别模式。

首先，你需要安装第三方 `mplfinance` 模块。打开你的 Anaconda 提示符（在 Windows 中）或终端（在 Mac 或 Linux 中），激活虚拟环境 `chatting`，然后运行以下命令：

```
pip install mplfinance
```

然后打开你的 Spyder 编辑器，将清单 14-6 保存为 `candle_stick.py`，放在你的章节文件夹中。

```
import matplotlib.pyplot as plt
from pandas_datareader import data as pdr
import matplotlib.dates as mdates
from mplfinance.original_flavor import candlestick_ohlc

## Set the start and end date
start_date = "2021-02-01"
end_date = "2021-02-28"
## Choose stock ticker symbol
ticker = "AMZN"
## Get stock price
stock = pdr.get_data_yahoo(ticker, start=start_date, end=end_date)
## Obtain dates
stock['Date']=stock.index.map(mdates.date2num)
## Choose the four daily prices: open, high, low, and close
df_ohlc = stock[['Date','Open', 'High', 'Low', 'Close']]
## Choose figure size
figure, fig = plt.subplots(dpi=128, figsize = (8,4))
## Format dates
formatter = mdates.DateFormatter('%m/%d/%Y')
## Choose x-axis
fig.xaxis.set_major_formatter(formatter)
fig.xaxis_date()
plt.setp(fig.get_xticklabels(), rotation = 10)
## Create the candlestick chart
candlestick_ohlc(fig,
                  df_ohlc.values,
                  width=0.8,
                  colorup='black',
                  colordown='gray')
## Put text in the chart that black color means close > open
plt.figtext(0.3,0.2,'Black: Close > Open')
## Put text in the chart that gray color means close < open
plt.figtext(0.3,0.15,'Gray: Close < Open')
## Put chart title and axis labels
plt.title(f'Candlesticks Chart for {ticker}')
plt.ylabel('Price')
plt.xlabel('Date')
plt.show()
```

清单 14-6：创建 K 线图的脚本

我们导入所有需要的模块和函数，包括用于创建 K 线图的 `mplfinance` 模块中的 `candlestick_ohlc()` 函数。

在 ❶ 处，我们选择要提取并在图表中可视化的四个每日价格：开盘价、收盘价、每日最高价和每日最低价。

`matplotlib` 的 `setp()` 函数用于设置对象属性，我们调用它来旋转 x 轴上的日期。我们传递两个参数（第一个用于获取 x 轴标签，第二个用于设置属性）❷，将 x 轴标签旋转 10 度，以避免文本重叠。在 ❸ 处，我们使用 `candlestick_ohlc()` 生成 K 线图。第一个参数指定图表放置的位置，第二个参数指定要使用的数据。第三个参数是蜡烛体的宽度相对于两个观测值之间距离（两个交易日在 x 轴上的距离）的比例。

K 线图还使用颜色来传达额外的数据。我们使用黑色表示收盘价高于开盘价；否则，使用灰色。这些信息也在图例 ❹ 中传达。最后，我们给图表一个标题并为两个坐标轴添加标签 ❺。

亚马逊股票在 2021 年 2 月的 K 线图如图 14-4 所示。图表中的空白区域是非交易日（周末和节假日）。

每日最高价和每日最低价位于当天细线的末端（看起来像蜡烛的灯芯），而开盘价和收盘价位于宽线的末端（看起来像蜡烛体）。因此得名！

由此，我们可以快速看出，在 2021 年 2 月 1 日，发生了较大的价格波动，表现为较长的细线。它是黑色的，表明当天价格上涨，且蜡烛体较长，意味着涨幅较大。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_211_0.png)

图 14-4：亚马逊 2021 年 2 月每日股价的 K 线图

> 动手试试

运行 `candle_stick.py`，为富国银行（股票代码 WFC）生成从 2021 年 2 月 1 日到 2021 年 2 月 28 日的 K 线图。

## 添加语音控制

让我们添加语音功能。当你说出公司名称时，脚本将搜索该公司股票的代码，检索每日价格信息，并显示图表或图形。我们首先需要创建两个本地模块：一个用于显示股价图，另一个用于显示 K 线图。

### 股价图模块

我们将基于 `price_plot.py` 创建一个股价图模块。在你的 Spyder 编辑器中输入清单 14-7，并将其保存为 `myplot.py`。

```
--snip--
from datetime import date, timedelta

from mptpkg import print_say

● def price_plot(firm):
    ❷ try:
        # Extract the source code from the website
        ❸ url = 'https://query1.finance.yahoo.com/v1/finance/search?q='+firm
        response = requests.get(url)
        # Read the JSON data
        response_json = response.json()
        # Obtain the value corresponding to "quotes"
        quotes = response_json['quotes']
        # Get the ticker symbol
        ticker = quotes[0]['symbol']
        # Set the start and end date
        ❹ end_date = date.today().strftime("%Y-%m-%d")
        ❺ start_date = (date.today() - timedelta(days=180)).strftime("%Y-%m-%d")
        # Get stock price
        stock = pdr.get_data_yahoo(ticker, start=start_date, end=end_date)
        # Obtain dates
        stock['Date']=stock.index.map(mdates.date2num)
        # Choose figure size
        ❻ fig = plt.figure(dpi=128, figsize=(10, 6))
        # Format date to place on the x-axis
        formatter = mdates.DateFormatter('%m/%d/%Y')
        plt.gca().xaxis.set_major_formatter(formatter)
        # Plot data.
        plt.plot(stock['Date'], stock['Adj Close'], c='blue')
        # Format plot.
        plt.title
        (f"The Stock Price of {firm} in the Last Six Months", fontsize=16)
```

```
plt.xlabel('Date', fontsize=10)
fig.autofmt_xdate()
plt.ylabel("Price", fontsize=10)
plt.show()
## Let you know that the plot is ready via voice and print
print_say(f"OK, here is the stock price plot for {firm}.")
except:
    print_say("Sorry, not a valid entry!")
```

清单 14-7：股价图模块的脚本

我们导入模块，包括用于绘制股价和解析 HTML 源文件以查找公司股票代码的模块。我们还从本地 `mptpkg` 包导入 `print_say()` 函数。

在 ❶ 处，我们开始定义 `stock_plot()`，它以公司名称作为参数。我们再次使用 `try` 和 `except` 来防止崩溃 ❷。我们首先找到公司的股票代码 ❸。

这里我们使价格信息动态化 ❹。结束日期是今天的日期，而开始日期是今天之前的六个月 ❺。脚本将生成一个图表 ❻，然后告诉你图表已准备好 ❼。如果找不到股票代码或价格信息，脚本将打印并说：“抱歉，输入无效！”

### K 线图模块

接下来，我们将创建 K 线图模块。打开书籍资源中的 `mychart.py`，如清单 14-8 所示。

```
❶ from mplfinance.original_flavor import candlestick_ohlc
from mptpkg import print_say
from datetime import date, timedelta
--snip--
❷ def candle_stick(firm):

    --snip--
        # Set the start and end date
        start_date = (date.today() - timedelta(days=14)).strftime("%Y-%m-%d")
        end_date = date.today().strftime("%Y-%m-%d")
    --snip--
        # Choose the four daily prices: open, high, low, and close
        ❸ df_ohlc = stock[['Date','Open', 'High', 'Low', 'Close']]
        # Choose figure size
        ❹ figure, fig = plt.subplots(dpi=128, figsize = (8,4))
    --snip--
        plt.show()
        ❺ print_say(f"Here is the candlestick chart for {firm}.")
    --snip--
    except:
        print_say("Sorry, not a valid entry!")
```

清单 14-8：创建 K 线图模块的脚本

我们导入模块，包括来自 `mplfinance` 模块的 `candlestick_ohlc()` 函数 ❶。

我们在 ❷ 处定义了 `candle_stick()` 函数。这里我们使价格信息动态化。结束日期是今天的日期，而开始日期是今天之前的两周。然后我们执行与 `myplot.py` 中相同的操作来搜索股票代码。有了股票代码，我们从雅虎财经检索过去 14 天的每日股票价格信息。为了节省空间，我已剪切了这部分脚本。

用于绘制K线图的数据将是日期加上开盘价和收盘价，以及每日最高价和最低价 ❸。脚本构建K线图 ❹ 并在完成后通知你 ❺。

### 主程序

接下来，我们将这两个模块导入主脚本，以便我们可以通过语音激活股票价格图或K线图。在你的 Spyder 编辑器中输入清单 14-9，并将其保存为 `plot_chart_hs.py` 到你的章节文件夹中。



# 语音控制图表创建

```python
from myplot import price_plot
from mychart import candle_stick
from mptpkg import voice_to_text, printSay

## Start an infinite loop
❶ while True:
    # Obtain voice input from you
    printSay("How may I help you?")
    ❷ inp=voice_to_text()
    printSay(f"You said {inp}.")
    # If you want to stop, say "stop listening"
    ❸ if "stop listening" in inp:
        printSay("Nice talking to you, goodbye!")
        break
    # If "price pattern for" in voice, activate plot functionality
    ❹ elif "price pattern for" in inp:
        pos=inp.find('price pattern for ')
        firm=inp[pos+len('price pattern for '):]
        price_plot(firm)
        continue
    # If "candlestick chart for" in voice, activate chart functionality
    ❺ elif "chart for" in inp:
        pos=inp.find('chart for ')
        firm=inp[pos+len('chart for '):]
        candle_stick(firm)
        continue
    # Otherwise, go to the next iteration
    else:
        continue
```

*清单 14-9：用于语音控制图表创建的脚本*

我们导入模块并添加 `printSay()` 和 `voice_to_text()` 函数。我们还从本地 `myplot` 模块导入 `stock_plot()`，以及从我们刚刚创建的本地 `mychart` 模块导入 `candle_stick()`。

在 ❶ 处，我们启动一个无限循环，该循环会请求你的语音输入 ❷。要退出程序，你说“停止监听” ❸。要查看某家公司（比如高盛）的股票图，你说“高盛的股票模式”。“股票模式”将触发股票绘图功能 ❹。我们使用“股票模式”而不是“股票图”，是因为麦克风更容易捕捉到。然后脚本提取公司名称（本例中是高盛），并将其作为 `price_plot()` 函数的参数。

要查看某家公司（比如通用汽车）的K线图，你说“通用汽车的图表”。语音命令中的“图表”部分将触发K线图功能 ❺。然后脚本提取公司名称，并将其作为 `candle_stick()` 函数的参数。

> **注意** 根据你的操作系统，你可能需要更改脚本中的触发词。例如，如果麦克风无法捕捉到“停止监听”，你可以将其更改为“停止”或“停止运行”。

以下是我的示例输出：

```
How may I help you?
You said **price pattern for Oracle.**
OK, here is the stock price plot for Oracle.

How may I help you?
You said **chart for Intel.**
Here is the candlestick chart for Intel.

How may I help you?
You said **stop listening.**
Nice talking to you, goodbye!
```

“甲骨文的股票模式”短语触发了价格绘图功能，脚本生成了甲骨文的价格图，如图 14-5 所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_215_0.png)

“英特尔的图表”短语提示脚本为英特尔创建K线图，如图 14-6 所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_216_0.png)

图 14-6：语音控制的英特尔K线图

## 语音控制的股票报告

虽然价格图和K线图让我们能够看到近期的价格走势，但它们没有提供股票相对于整体市场的表现信息。很多时候，投资者感兴趣的是股票相对于基准指数的表现如何。他们也对股票的风险感兴趣，这通过股票价格相对于整个市场的波动性来衡量。

为此，我们将对股票的表现和风险进行更详细的分析。你将获取近期的每日股票价格信息，并执行回归分析以确定股票的近期表现和市场风险。你将通过将股票收益率对市场收益率进行回归，来计算股票的异常收益率（*alpha*，即股票相对于整体市场的相对表现）和市场风险（*beta*，衡量股票收益率相对于整体市场的波动性）。

> 关于股票的 alpha 和 beta 的详细解释，请参阅维基百科上的相关文章：https://en.wikipedia.org/wiki/Alpha_(finance) 和 https://en.wikipedia.org/wiki/Beta_(finance)。

### 分析近期股票表现和风险

你将使用我们迄今为止使用过的相同方法，使用 *pandas_datareader* 模块从雅虎财经提取近期的每日股票价格信息。然后你将使用一个新模块 *statsmodels* 来执行统计分析。

首先，我们将安装第三方模块并提取数据。转到你的 Anaconda 提示符（在 Windows 中）或终端（在 Mac 或 Linux 中），激活虚拟 *chatting* 环境；然后运行以下命令：

```
conda install statsmodels
```

在你的 Spyder 编辑器中输入清单 14-10，并将脚本保存为 *alpha_beta.py* 到你的章节文件夹中。

```python
from datetime import date, timedelta

import statsmodels.api as sm
from pandas_datareader import data as pdr

## Set the start and end dates
❶ end_date = date.today().strftime("%Y-%m-%d")
start_date = (date.today() - timedelta(days=180)).strftime("%Y-%m-%d")
❷ market = "^GSPC"
ticker = "MSFT"
## Retrieve prices
❸ sp = pdr.get_data_yahoo(market, start=start_date, end=end_date)
stock = pdr.get_data_yahoo(ticker, start=start_date, end=end_date)
## Calculate returns for sp500 and the stock
❹ sp['ret_sp'] =(sp['Adj Close']/sp['Adj Close'].shift(1))-1
stock['ret_stock'] =(stock['Adj Close']/stock['Adj Close'].shift(1))-1
## Merge the two datasets, keep only returns
❺ df  = sp[['ret_sp']].merge(stock[['ret_stock']],\
        left_index=True, right_index=True)

## Add risk free rate (assume constant for simplicity)
❻ df['rf'] = 0.00001
## We need a constant to run regressions
df['const'] = 1
df['exret_stock'] = df.ret_stock - df.rf
df['exret_sp'] = df.ret_sp - df.rf
## Remove missing values
df.dropna(inplace=True)
## Calculate the stock's alpha and Beta
❼ reg = sm.OLS(endog=df['exret_stock'],\
        exog=df[['const', 'exret_sp']], missing='drop')
results = reg.fit()
print(results.summary())
❽ alpha=round(results.params['const']*100,3)
beta=round(results.params['exret_sp'],2)
## Print the values of alpha and beta
print(f'The alpha of the stock of {ticker} is {alpha} percent.')
print(f'The beta of the stock of {ticker} is {beta}.')
```

*清单 14-10：用于计算股票 alpha 和 beta 的脚本*

我们导入模块，然后指定要提取的数据的开始和结束日期 ❶。我们再次使用最近六个月的时间段。我们还提供了市场指数（代表整体市场的指数，惯例是使用标准普尔 500 指数）和微软公司（本例中作为我们的示例）的股票代码 ❷。我们使用 `pandas_datareader` 模块中的 `get_data_yahoo()` 方法提取市场指数和微软的每日股票价格信息，并将数据保存为两个名为 `sp` 和 `stock` 的 pandas DataFrame ❸。

然后我们计算标准普尔 500 和微软的每日股票收益率 ❹。pandas 中的 `shift()` 方法允许我们将索引移动所需的周期数。我们使用 `shift(1)` 获取前一个交易日的价格信息。这使我们能够看到今天与昨天的比较。比较这两天使我们能够计算收益率。总收益率是当前价值除以前一个交易日的价值，净收益率是总收益率减去一。

为了实际计算 alpha 和 beta，我们首先将两个数据集合并为一个 ❺。为简单起见，我们对无风险利率使用一个小的常数值 ❻。然后我们使用 `statsmodels` 模块中的 `OLS()` 方法运行回归 ❼ 并打印回归结果。我们想要的 alpha 和 beta 分别是常数和市场超额收益的回归系数 ❽。

图 14-7 显示了回归结果。

```
OLS Regression Results
==============================================================================
Dep. Variable:              exret_stock   R-squared:                       0.856
Model:                            OLS   Adj. R-squared:                  0.855
Method:                 Least Squares   F-statistic:                     722.1
Date:                Tue, 09 Jun 2020   Prob (F-statistic):           7.66e-53
Time:                        04:04:05   Log-Likelihood:                 362.37
No. Observations:                 123   AIC:                            -720.7
Df Residuals:                     121   BIC:                            -715.1
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          0.0020      0.001      1.751      0.082      -0.000       0.004
exret_sp       1.1013      0.041     26.873      0.000       1.020       1.182
==============================================================================
Omnibus:                        0.497   Durbin-Watson:                   1.890
Prob(Omnibus):                  0.780   Jarque-Bera (JB):                0.190
Skew:                           0.054   Prob(JB):                        0.909
Kurtosis:                       3.159   Cond. No.                         35.5
==============================================================================

Warnings:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

图 14-7：微软的回归分析结果

最后，我们打印出该公司的 alpha 和 beta 值，如下所示：

```
The alpha of the stock MSFT is 0.202 percent.
The beta of the stock MSFT is 1.1.
```

分析显示，alpha 和 beta 分别为 0.202% 和 1.1。这意味着微软每天的表现优于市场上类似股票 0.202%，并且该公司的市场风险略高于平均水平（beta 为 1），这意味着该股票的收益率比整体市场略具波动性。

### 添加语音控制

让我们添加语音控制功能！你将询问一家公司，脚本会搜索其股票代码，获取每日股票信息，并计算阿尔法和贝塔系数。然后脚本会通过语音告知你这些信息。短语“stock report for”将触发股票报告功能。

在你的Spyder编辑器中输入清单14-11，并将脚本保存为*alpha_beta_hs.py*，存放在你的章节文件夹中。



## 通过语音控制计算股票阿尔法和贝塔系数

```python
from datetime import date, timedelta
import statsmodels.api as sm
from pandas_datareader import data as pdr
import requests

from mptpkg import voice_to_text, printSay

❶ def alpha_beta(firm):
    try:
        # Extract the source code from the website
        url = 'https://query1.finance.yahoo.com/v1/finance/search?q='+firm
        response = requests.get(url)
        # Read the JSON data
        response_json = response.json()
        # Obtain the value corresponding to "quotes"
        quotes = response_json['quotes']
        # Get the ticker symbol
        ❷ ticker = quotes[0]['symbol']
--snip--
        # Speak the values of alpha and beta
        ❸ printSay(f'The alpha of the stock of {firm} is {alpha} percent.')
        printSay(f'The beta of the stock of {firm} is {beta}.')

## Start an infinite loop
❹ while True:
    # Obtain voice input from you
    printSay("How may I help you?")
    ❺ inp=voice_to_text()
    printSay(f"You said {inp}.")
    # If you want to stop, say "stop listening"
    ❻ if inp =="stop listening":
        printSay("Nice talking to you, goodbye!")
        break
    # If keywords in command, go to the stock report functionality
    ❼ elif "stock report for" in inp:
        # Locate the company name
        pos=inp.find('stock report for ')
        ❽ firm=inp[pos+len('stock report for '):]
        alpha_beta(firm)
        continue
    # Otherwise, go to the next iteration
    else:
        continue
```

清单14-11：通过语音控制计算股票阿尔法和贝塔系数

我们导入模块，包括`requests`模块以及`print_say()`和`voice_to_text()`函数。

在❶处，我们开始定义`alpha_beta()`函数，使用公司名称作为其参数。与之前一样，我们使用加号将单词连接起来，作为在雅虎财经上搜索股票代码的搜索词❷。我们使用`try`和`except`来防止程序崩溃，并在输入无效时通知用户。然后脚本计算公司的阿尔法和贝塔系数，其计算方式与`alpha_beta.py`中相同，然后打印并语音播报阿尔法和贝塔系数❸。

在❹处，我们开始一个无限循环，用于获取你的语音输入❺。要退出程序，请说“Stop listening”❻。否则，你说“Stock report for”后跟公司名称，以激活股票报告功能❼。脚本从你的语音命令中提取公司名称，并为你准备报告❽。

以下是我的示例交互：

> How may I help you?

You said **stock report for alibaba.**

The alpha of the stock alibaba is 0.059 percent.

The beta of the stock alibaba is 0.61.

How may I help you?

You said **stop listening.**

Nice talking to you, goodbye!

我请求了“stock report for Alibaba”，脚本为我获取了报告，并语音播报：“The alpha of Alibaba is 0.059%; the beta of the stock Alibaba is 0.61.”

> **动手试试**

使用`alpha_beta_hs.py`获取英国石油公司的股票报告。

### 总结

在本章中，你将语音识别和文本转语音技术应用于金融市场。这些技能——抓取信息、构建可用于URL的搜索词、以及获取实时和近期每日股票价格信息——可以应用于各种各样的网络应用。你还学习了一些数据分析和可视化技能，这些技能在许多应用中也很方便。

在下一章中，你将创建一个图形化的、会说话的应用程序，用于实时监控金融市场，如美国股市或外汇市场。

### 章末练习

1. 修改`price_plot.py`，使起始日期和结束日期分别为2021年3月1日和2021年6月1日，并将绘图颜色设置为红色。

2. 修改`candle_stick.py`，使x轴上的日期格式为01-01-2021（而不是01/01/2021或January 1, 2021），并旋转15度。

## 股票市场监控

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_222_0.png)

在本章中，你将创建一个图形化的、会说话的应用程序，用于实时监控美国股市。当你在交易时间运行脚本时，你将看到主要股票指数和你选择的几只股票的图形显示。该应用还会通过人声告知你指数的数值和股票价格。

为了建立必要的技能，你将首先使用Python `tkinter`包创建一个图形化的比特币监控器，以显示实时价格信息。你可以将这些技术推广到其他金融市场，如世界股市或美国国债市场。

一如既往，所有脚本都可通过本书的资源页面 https://www.nostarch.com/makepythontalk/ 获取，你应该为本章创建文件夹`/mpt/ch15/`。

### 新技能

- 获取实时比特币价格
- 使用和处理JSON数据
- 使用`tkinter`包制作控件和动画
- 将这些技术推广到其他金融市场

### 比特币监控

我们将从比特币开始，因为比特币价格是全天候（24/7）更新的，不像股市只在开盘时提供实时价格更新。在创建比特币监控器的过程中，你将学习在其他金融市场构建市场监控器所需的技能。每当比特币价格发生变化，或价格超出预设的上限或下限时，脚本都会通知你。

你将首先学习如何读取JSON数据以及`tkinter`包的一些基础知识。

#### 如何读取JSON数据

比特币价格可在网上免费获取，并且全天候每分钟左右更新一次。我们将通过Python使用API https://api.coindesk.com/v1/bpi/currentprice.json 来访问比特币价格。用网络浏览器打开该URL，你应该会看到类似图15-1的价格信息。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_223_0.png)

图15-1：关于比特币价格的实时在线信息

这些数据以JSON格式呈现，难以阅读。嵌套的字典太多，很难分辨一个字典从哪里开始、到哪里结束。我们在第14章讨论了如何使用在线JSON数据格式化工具使数据更易于理解。

与你在那一章所做的类似，访问在线JSON数据格式化网站 https://jsonformatter.curiousconcept.com/，将图15-1中的数据粘贴到指定区域，然后点击“Process”按钮。格式化工具会将数据转换成更易读的格式，如清单15-1所示。

```json
{
  ❶ "time":{
    "updated":"Mar 3, 2021 09:58:00 UTC",
    "updatedISO":"2021-03-03T09:58:00+00:00",
    "updateduk":"Mar 3, 2021 at 09:58 GMT"
  },
  ❷ "disclaimer":"This data was produced from the CoinDesk
    Bitcoin Price Index (USD). Non-USD currency data converted
    using hourly conversion rate from openexchangerates.org",
  ❸ "chartName":"Bitcoin",
  ❹ "bpi":{
    ❺ "USD":{
      "code":"USD",
      "symbol":"&#36;",
      "rate":"51,462.6831",
      "description":"United States Dollar",
      "rate_float":51462.6831
    },
    ❻ "GBP":{
      "code":"GBP",
      "symbol":"&pound;",
      "rate":"36,859.0146",
      "description":"British Pound Sterling",
      "rate_float":36859.0146
    },
    ❼ "EUR":{
      "code":"EUR",
      "symbol":"&euro;",
      "rate":"42,617.8433",
      "description":"Euro",
      "rate_float":42617.8433
    }
  }
}
```

清单15-1：格式化后的比特币价格JSON数据

该数据集是一个包含四个元素的大字典，键值为`time`❶、`disclaimer`❷、`chartName`❸和`bpi`❹。`bpi`键的值本身又是一个包含三个键的字典：`USD`❺、`GBP`❻和`EUR`❼。它们分别代表以美元、英镑和欧元计价的比特币价格。

我们希望获取以美元计价的比特币价格。脚本`bitcoin_price.py`（如清单15-2所示）会检索比特币价格并将其打印出来。

```python
import requests

## Specify the url to find the bitcoin price
url = 'https://api.coindesk.com/v1/bpi/currentprice.json'
## Retrieve the live information from bitcoin url
response = requests.get(url)
## Read the JSON data
response_json = response.json()
## Obtain the USD dictionary
usd = response_json['bpi']['USD']
## Get the price
price = usd['rate_float']
print(f"The Bitcoin price is {price} dollars.")
```

清单15-2：检索比特币价格的脚本

我们导入`requests`模块并指定获取实时比特币价格的URL。然后，我们使用`requests`模块中的`get()`方法从API拉取数据❶。`requests`模块中的`json()`方法将信息读取为JSON格式❷。接着，我们提取包含所有美元计价比特币价格信息的`USD`字典❸。我们需要从字典中获取的值是价格，我们使用`rate_float`键来检索它❹。

最后，我们打印出比特币价格❺。输出结果应类似于：

The Bitcoin price is 51462.6831 dollars.

> **动手试试**

运行`bitcoin_price.py`，并将结果与在Google上搜索当前比特币价格的结果进行比较。

#### tkinter包简介

`tkinter`，即*Tk interface*的缩写，是Python用于构建图形用户界面（GUI）的默认标准包。`tkinter`包包含各种*控件*，即按钮、标签、输入框和消息框等不同工具。控件以不同类型的小窗口形式出现在顶层根窗口内，但它们也可以是独立的实体。我们将重点关注标签，因为它们将在市场观察项目中使用。

> **注意**

有关*Tk*和`tkinter`的更多信息，请访问 https://docs.python.org/3/library/tkinter.html。

`tkinter`包位于Python标准库中，无需安装。如果你使用Linux系统，在导入`tkinter`时遇到`ModuleNotFoundError`，请在终端中执行以下命令进行安装：

```
sudo apt-get install python3-tk
```

我将向你介绍`tkinter`的基础知识，包括如何设置屏幕和创建标签控件。脚本`tk_label.py`（如清单15-3所示）设置了一个屏幕并为其添加了一个标签。

```python
import tkinter as tk

## Create the root window
❶ root = tk.Tk()
## Specify the title and size of the root window
❷ root.title("A Label Inside a Root Window")
❸ root.geometry("800x200")
## Create a label inside the root window
❹ label = tk.Label(text="this is a label", fg="Red", font=("Helvetica", 80))
❺ label.pack()
## Run the game loop
root.mainloop()
```

清单15-3：在`tkinter`包中创建标签

我们导入`tkinter`包。我们设置一个根窗口，用于容纳我们将添加到脚本中的所有控件。我们使用`Tk()`命令并将根窗口命名为`root`❶。

标签是一种简单的控件形式，用于显示消息或图像以提供信息。在❷处，我们为根窗口设置标题“A Label Inside a Root Window”，该标题将出现在标题栏中。我们调用`geometry()`方法将根窗口的宽度和高度指定为800乘200像素❸。

我们使用`Label()`来初始化一个标签❹，它接受你想要显示的文本（或图像）。你也可以选择指定颜色和字体。我们使用红色并将字体设置为`("Helvetica", 80)`。

通过`pack()`方法，我们指定将标签放置在哪里❺。默认情况下，控件从根窗口的顶部中心开始排列。最后，`mainloop()`启动游戏循环，使窗口显示并保持在你的计算机屏幕上。

运行脚本，你应该会看到图15-2。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_226_0.png)

图15-2：`tkinter`根窗口内的标签

### 图形化比特币观察器

现在，我们将使用`tkinter`包创建一个图形化的比特币观察器。打开你的Spyder编辑器，并将清单15-4中的代码保存到你的章节文件夹中，命名为`bitcoin_tk.py`。



# 图形化比特币价格观察器

```python
import tkinter as tk
import requests

import arrow

## Specify the url to find the Bitcoin price
url = 'https://api.coindesk.com/v1/bpi/currentprice.json'
## Create a root window hold all widgets
root = tk.Tk()
## Specify the title and size of the root window
root.title("Bitcoin Watch")
root.geometry("1000x400")
## Create a first label using the Label() function
label = tk.Label(text="", fg="Blue", font=("Helvetica", 80))
label.pack()
## Create a second label
label2 = tk.Label(text="", fg="Red", font=("Helvetica", 60))
label2.pack()

## Define the bitcoin_watch() function
def bitcoin_watch():
    # Get the live information from Bitcoin url
    response = requests.get(url)
    response_json = response.json()
    price = response_json['bpi']['USD']['rate_float']
    # Obtain current date and time information
    tdate = arrow.now().format('MMMM DD, YYYY')
    tm = arrow.now().format('hh:mm:ss A')
    # Put the date and time information in the first label
    label.configure(text=tdate + "\n" + tm)
    # Put price info in the second label
    label2.configure(text=f'Bitcoin: {price}', justify=tk.LEFT)
    # Call the bitcoin_watch() function after 1000 milliseconds
    root.after(1000, bitcoin_watch)

## Call the bitcoin_watch() function
bitcoin_watch()

## Run the game loop
root.mainloop()
```

*清单15-4：创建图形化比特币价格观察器*

我们导入必要的函数和模块，包括用于显示当前时间和日期的`arrow`模块❶。然后，我们使用`Tk()`方法创建一个顶层根窗口，并指定标题和大小❷。

我们使用`Label()`创建两个标签❸。我们首先将两个标签中的消息留为空字符串，因为这些信息将从比特币观察器中填充。在❹处，我们定义了`bitcoin_watch()`函数。该函数首先使用`requests`模块从我们提供的URL获取比特币价格信息❺。我们还获取当前日期和时间，并分别将它们保存在变量`tdate`和`tm`中❻。

在❼处，我们将当前日期和时间信息放入第一个标签，使用转义字符`\n`来分隔行。我们将实时比特币价格放入第二个标签。

接下来，我们设置动画效果。我们使用`after()`在指定时间后调用另一个函数。命令`after(1000, bitcoin_watch)`在1000毫秒后调用`bitcoin_watch()`函数❽。在`bitcoin_watch()`函数内部调用该命令会创建一个无限循环，其中`bitcoin_watch()`内的所有命令行将每1000毫秒执行一次。结果是时间不断更新，你可以看到时间值每秒都在变化。如果你保持屏幕足够长的实时状态，你也会看到比特币价格大约每分钟变化一次。

运行时，脚本应类似于图15-3。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_228_0.png)

图15-3：使用`after()`函数创建动画比特币观察器

> **动手试试**

运行`bitcoin_tk.py`并观察大约三分钟，看看价格更新的频率。

## 语音比特币观察器

接下来，我们将添加语音功能。每当价格更新时，脚本会用语音通知你。我们还添加了一个警报系统。当比特币价格超出预设的上下限时，脚本会大声警报。

打开你章节文件夹中的`bitcoin_watch.py`。它与`bitcoin_tk.py`的不同之处在清单15-5中突出显示。

```python
--snip--
from mptpkg import print_say

## Specify the url to find the Bitcoin price
url = 'https://api.coindesk.com/v1/bpi/currentprice.json'
--snip--
## Create a second label
label2 = tk.Label(text="", fg="Red", font=("Helvetica", 60))
label2.pack()
## Set up the price bounds
response = requests.get(url)
response_json = response.json()
❶ oldprice = response_json['bpi']['USD']['rate_float']
❷ maxprice = oldprice * 1.05
minprice = oldprice * 0.95
❸ print_say(f'The Bitcoin price is now {oldprice}!')

## Define the bitcoin_watch() function
def bitcoin_watch():
    ❹ global oldprice
    # Get the live information from Bitcoin url
    response = requests.get(url)
    response_json = response.json()
    price = response_json['bpi']['USD']['rate_float']
    # If there is update in price, announce it
    ❺ if price != oldprice:
        oldprice = price
        print_say(f'The Bitcoin price is now {oldprice}!')
    # If price goes out of bounds, announce it
    ❻ if price > maxprice:
        print_say('The Bitcoin price has gone above the upper bound!')
    ❼ if price < minprice:
        print_say('The Bitcoin price has gone below the lower bound!')
    # Obtain current date and time information
    tdate = arrow.now().format('MMMM DD, YYYY')
    tm = arrow.now().format('hh:mm:ss A')
--snip--
```

*清单15-5：创建语音图形化比特币价格观察器的脚本*

我们导入模块，包括来自本地`mptpkg`包的`print_say()`函数。

我们检索一个比特币价格作为起始价格，并将其保存为`oldprice`❶。我们将上下限设置为`oldprice`值的上下浮动5%，并分别将它们保存为`maxprice`和`minprice`❷。脚本用语音宣布当时的比特币价格❸。

我们声明`oldprice`为全局变量，以便在函数`bitcoin_watch()`内外都能识别它❹。每次`bitcoin_watch()`当函数被调用时，它会获取最新的比特币价格，并将其与存储在`oldprice`中的值进行比较。如果两者不同，则将`oldprice`的值更新为新价格，并宣布更新后的价格⑤。

在⑥处，脚本检查价格是否已超过上限；如果是，则进行宣布。同样，脚本检查价格是否低于下限⑦，如果低于则进行宣布。

以下是运行脚本几分钟后的输出：

```
The Bitcoin price is now 51418.8064!
The Bitcoin price is now 51377.4967!
The Bitcoin price is now 51419.3027!
```

## 一个会说话的股市观察器

现在，我们将运用这些技能来构建一个会说话的、图形化的、实时的美国股市观察器。我们将对比特币版本进行几项重大修改。

首先，我们不再只显示一种资产，而是涵盖市场上的三大主要参与者：苹果、亚马逊和特斯拉。同时，我们还将显示我们主要关注的资产：道琼斯工业平均指数和标准普尔500指数。

其次，我们不再每千毫秒更新一次，而是要求脚本每两分钟更新一次。脚本需要检索五条信息，而不仅仅是一条，更新过于频繁会导致信息过载，可能导致脚本冻结。更重要的是，在交易时段内，市场指数和前三只股票的价格每隔几秒就会更新一次。更新过于频繁意味着宣布会不间断且令人分心。你可以根据自己的喜好调整脚本中的更新频率。

将清单15-6中的脚本保存为`stock_watch.py`到你的章节文件夹中，或从本书的资源页面下载。

```python
import tkinter as tk

import arrow
from yahoo_fin import stock_info as si

from mptpkg import print_say

## 创建一个根窗口来容纳所有部件
❶ root = tk.Tk()
## 指定根窗口的标题和大小
root.title("U.S. Stock Market Watch")
root.geometry("1100x750")
## 使用 Label() 函数创建第一个标签
label = tk.Label(text="", fg="Blue", font=("Helvetica", 80))
label.pack()
## 创建第二个标签
label2 = tk.Label(text="", fg="Red", font=("Helvetica", 60))
label2.pack()
## 设置股票代码和名称
tickers = ['^DJI', '^GSPC', 'AAPL', 'AMZN', 'TSLA']
names = ['DOW JONES', 'S&P500', 'Apple', 'Amazon', 'Tesla']
## 设置 oldprice 值和价格边界
oldprice = []
maxprice = []
minprice = []
for i in range(5):
    p = round(float(si.get_live_price(tickers[i])), 2)
    oldprice.append(p)
    maxprice.append(p * 1.05)
    minprice.append(p * 0.95)
    if i <= 1:
        print_say(f'The latest value for {names[i]} is {p}!')
    else:
        print_say(f'The latest stock price for {names[i]} is {p} dollars!')

## 定义 stock_watch() 函数
def stock_watch():
    # 声明全局变量
    global oldprice, maxprice, minprice
    # 从雅虎获取道琼斯指数的实时信息
    p1 = round(float(si.get_live_price("^DJI")), 2)
    m1 = f'DOW JONES: {p1}'
    # 从雅虎获取标普500指数的实时信息
    p2 = round(float(si.get_live_price("^GSPC")), 2)
    m2 = f'S&P500: {p2}'
    # 从雅虎获取苹果股票的实时价格信息
    p3 = round(float(si.get_live_price("AAPL")), 2)
    m3 = f'Apple: {p3}'
    # 从雅虎获取亚马逊股票的实时价格信息
    p4 = round(float(si.get_live_price("AMZN")), 2)
    m4 = f'Amazon: {p4}'
    # 从雅虎获取特斯拉股票的实时价格信息
    p5 = round(float(si.get_live_price("TSLA")), 2)
    m5 = f'Tesla: {p5}'
    # 将五个价格放入列表 p
    p = [p1, p2, p3, p4, p5]
    # 获取当前日期和时间信息
    tdate = arrow.now().format('MMMM DD, YYYY')
    tm = arrow.now().format('hh:mm:ss A')
    # 将日期和时间信息放入第一个标签
    label.configure(text=tdate + "\n" + tm)
    # 将所有五条股市信息放入第二个标签
    label2.configure(text=m1 + "\n" + m2 + "\n" + m3 + "\n" + m4 + "\n" + m5, justify=tk.LEFT)
    # 如果市场有更新，则宣布
    for i in range(5):
        if p[i] != oldprice[i]:
            oldprice[i] = p[i]
            if i <= 1:
                print_say(f'The latest value for {names[i]} is {p[i]}!')
            else:
                print_say(f'The latest stock price for {names[i]} is {p[i]} dollars!')
    # 如果价格超出边界，则宣布
    ❽ for i in range(5):
        if p[i] > maxprice[i]:
            print_say(f'{names[i]} has moved above the upper bound!')
        if p[i] < minprice[i]:
            print_say(f'{names[i]} has moved below the lower bound!')
    # 调用 stock_watch() 函数
❾ root.after(120000, stock_watch)

## 调用 stock_watch() 函数
stock_watch()
## 运行游戏循环
root.mainloop()
```

清单15-6：创建会说话的图形化实时美国股市观察器的脚本

我们导入模块，包括用于显示时间和日期的`arrow`，以及用于获取股票价格信息的`yahoo_fin`。我们还从本地`mpltpkg`包中导入`print_say()`以进行宣布。

从❶开始，我们创建`tkinter`根窗口并在其中放置两个标签，就像我们在`bitcoin_watch.py`中所做的那样。然后我们创建三个列表：`oldprice`、`maxprice`和`minprice`❷。我们使用`oldprice`来跟踪脚本开始运行时两个指数和三只股票的价格值。列表`maxprice`存储五个上限，即`oldprice`中相应值的105%。类似地，我们在`minprice`中定义五个下限。

脚本随后宣布两个指数的值和三只股票的价格。请注意，我们在三只股票价格后加上了“美元”，但在两个指数值后没有，因为指数值不是以美元衡量的。

我们在❸处定义`stock_watch()`，它将`oldprice`声明为全局变量。每次调用该函数时，它都会检索我们感兴趣的值❹。我们为所有值保留小数点后两位，并将它们保存在列表`p`❺中。

我们获取时间和日期，并将它们放入第一个标签。我们将两个指数和三只股票的值放入第二个标签。在❻处，我们检查五个值中的每一个是否有更新❼，并打印和宣布任何更新。我们还相应地更新存储在`oldprice`中的值。

从❽开始，我们检查五个值中是否有任何一个超出边界。如果是，脚本会进行宣布。最后，我们使用`after()`来创建动画效果❾。`stock_watch()`函数每120,000毫秒（即两分钟）调用自身一次，每两分钟更新一次屏幕。

以下是与脚本交互一次的输出：



```
The latest value for DOW JONES is 31477.02!
The latest value for S&P500 is 3861.02!
The latest stock price for Apple is 124.65 dollars!
The latest stock price for Amazon is 3062.5 dollars!
The latest stock price for Tesla is 692.41 dollars!
The latest value for DOW JONES is 31460.43!
The latest value for S&P500 is 3859.14!
The latest stock price for Apple is 124.49 dollars!
The latest stock price for Amazon is 3062.32 dollars!
The latest stock price for Tesla is 690.8 dollars!
The latest value for DOW JONES is 31434.83!
The latest value for S&P500 is 3853.88!
The latest stock price for Apple is 124.26 dollars!
The latest stock price for Amazon is 3052.31 dollars!
The latest stock price for Tesla is 687.56 dollars!
```

在不到一分钟的时间里，脚本已经将所有五个值更新了三次。图 15-4 显示了最终屏幕。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_233_0.png)

图 15-4：一个图形化的实时美国股市观察器

> **动手试试**

将三只股票更改为微软（股票代码 `MSFT`）、高盛（股票代码 `GS`）和达美航空（股票代码 `DAL`）。更改后运行脚本。

## 将方法应用于其他金融市场

我们可以将这些方法应用于其他金融市场。如果价格信息在雅虎财经上可用，修改量很小：我们只需更改脚本中的股票代码。

如果价格信息在雅虎财经上不可用，请在线搜索提供市场 JSON 数据的网站，然后使用我们用于检索比特币价格的相同方法。

## 动手试试

修改`stock_watch.py`，为国债利率创建一个图形化监控界面。该图表应显示以下四种利率：13周国债利率（代码 `^IRX`）、五年期国债利率（代码 `^FVX`）、十年期国债利率（代码 `^TNX`）、30年期国债利率（代码 `^TYX`）。

## 总结

在本章中，你首先学习了如何从 JSON 数据中提取信息，并利用`tkinter`包创建一个图形化的比特币监控界面。你在线获取了比特币的实时价格，并在`tkinter`中创建了带动画效果的控件。

运用这些技能，你制作了一个带有语音提示的美国股市实时图形化监控界面。该脚本以图形方式显示了两个主要的美国股票指数和你感兴趣的三只股票。当价格变动时，脚本会以人声通知你。如果指数值或股价超出预设范围，脚本也会向你发出警报。

你还学习了如何将此流程应用于其他金融市场，创建可语音播报的图形化市场监控界面。

## 章节练习

1. 修改`bitcoin_price.py`，使其以英镑而非美元获取价格，并将价格作为字符串变量而非浮点数返回。

2. 修改`tk_label.py`，使根窗口大小为 850×160 像素，并将标签中的消息显示为“here is your label”。

3. 修改`bitcoin_tk.py`，使屏幕每 0.8 秒刷新一次。

4. 修改`bitcoin_watch.py`，使上下限设置为脚本启动时价格的上下浮动 3%。
