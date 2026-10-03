
# 使用第三方模块

Python 的主要优势之一是程序员可以免费共享模块。其中许多模块不在 Python 标准库中，包括我们将依赖的用于文本转语音和语音识别功能的模块。这些外部模块被称为*第三方模块*，可以单独安装。在你这样做之前，你需要检查该模块是否已经安装。

## 检查已安装的模块

Python 标准库中的所有模块在你安装 Python 时都会自动安装到你的机器上。当你下载各种软件或模块时，其他模块也可能被安装。例如，当你在第 14 章安装`pandas`时，大约 23 个其他支持模块也会被安装，因为`pandas`依赖于它们。

你可以在 Spyder 编辑器中使用以下命令检查模块是否已安装在你的计算机上：

```
help("modules")
```

这将为你提供计算机上所有已安装模块的列表。然而，Python 列出所有模块以及你检查它们可能需要很长时间。

> **注意**
>
> *要获取 Python 标准库中所有模块的列表，请访问 https://docs.python.org/3/library/。该列表不断变化，因为随着时间的推移，越来越多的模块被添加到库中。*

或者，你可以通过尝试导入来检查模块是否已安装：

```
import ModuleName
```

要检查`pandas`是否已安装在你的计算机上，运行`import pandas`，如果没有收到错误消息，则该模块已安装。如果输出显示`ModuleNotFoundError`，则需要安装它。让我们看看如何操作。

## 使用 Pip 安装模块

我们将在第 4 章使用的 gTTS 模块不包含在 Python 标准库中，因此我们将使用 pip 安装它。打开 Anaconda 提示符（在 Windows 中）或终端（在 Mac 或 Linux 中），然后输入以下内容：

```
pip install gTTS
```

按照屏幕上的说明一路操作，gTTS 模块将被安装。

## 使用 Conda 安装模块

如果你无法通过`pip install`找到所需的模块，请尝试`conda install`。我们将在 Anaconda 提示符（在 Windows 中）或终端（在 Mac 或 Linux 中）中使用以下命令安装 yt 模块：

```
conda install yt
```

许多人认为`pip install`和`conda install`是相同的，但它们并非如此。Pip 是 Python 打包权威机构推荐的从 Python 包索引安装包的工具。你只能使用`pip install`安装 Python 软件。相比之下，Conda 是一个跨平台的包和环境管理器，它不仅安装 Python 软件，还安装 C 或 C++ 库中的包、R 包或其他软件。随着你在 Python 中构建越来越多的项目，你将安装许多模块。一些模块可能会干扰其他模块，不同的项目可能使用同一模块的不同版本。为了避免模块冲突的问题，我建议你为每个项目构建一个虚拟环境。虚拟环境是一种将项目彼此隔离的方法。

## 创建虚拟环境

要创建虚拟环境，请打开 Anaconda 提示符（在 Windows 中）或终端（在 Mac 或 Linux 中）。我们将本书项目的虚拟环境命名为`chatting`。输入以下命令：

```
conda create -n chatting
```

按下 ENTER 后，按照屏幕上的说明操作，并在提示符询问 y/n 时按 y。在你的机器上创建虚拟环境后，你需要激活它。

### 在 Windows 中激活虚拟环境

在 Anaconda 提示符（在 Windows 中）或终端（在 Mac 或 Linux 中），输入以下内容：

```
conda activate chatting
```

在 Windows 中，你将在 Anaconda 提示符上看到以下内容：

```
(chatting) C:\>
```

你可以看到`(chatting)`提示符，这表明命令行现在处于你刚刚创建的虚拟环境*chatting*中。

在 Mac 上，你应该在终端中看到类似以下的内容（用户名会有所不同）：

```
(chatting) Macs-MacBook-Pro:~ macuser$
```

在 Linux 上，你应该在终端上看到类似以下的内容（用户名会有所不同）：

```
(chatting) mark@mark-OptiPlex-9020:~$
```

> **注意** 如果你使用的是某些版本的 Linux，请使用`activate chatting`而不是`conda activate chatting`来激活虚拟环境。即使虚拟环境已激活，你也可能不会在终端上看到`(chatting)`部分。

### 在 Windows 中的虚拟环境中设置 Spyder

现在我们需要在新的虚拟环境中安装 Spyder。首先确保你已经激活了虚拟环境。然后运行此命令：

```
conda install spyder
```

要启动 Spyder，请在已激活虚拟环境的同一终端中执行以下命令：

```
spyder
```

## 总结

在本章中，你学习了四种变量类型以及如何将一种类型转换为另一种类型。你还学习了函数在 Python 中的工作原理。你学习了将模块导入脚本的三种方法以及每种方法的优缺点。

你还创建了自己的函数。你创建了一个本地模块并将其导入到脚本中，以生成简洁明了的代码。最后，你创建并激活了一个虚拟环境，以便将不同项目中的包分离开来。

在第 3 章中，你将学习如何安装语音识别相关模块，使 Python 理解人类语音。

## 章末练习

1. 假设：

```
name1 = 'Kentucky '
name2 = "Wildcats"
```

以下每个 Python 语句的输出是什么？首先写下答案，然后在 Spyder 中运行命令进行验证。

```
print(type(name1))
print(type(name2))
print(name1 + name2)
print(name2 + name1)
print(name2 + ' @ ' + name1)
print(3 * name2)
```

2. 假设：

```
x = 3.458
y = -2.35
```

以下每个 Python 语句的结果是什么？

```
print(type(x))
print(type(y))
print(round(x, 2))
print(round(y, 1))
print(round(x, 0))
```

3. 以下是一些整数示例：

```
a = 57
b = -3
c = 0
```

以下每个 Python 语句的结果是什么？

```
print(type(b))
print(str(a))
print(float(c))
```

4. 以下每个 Python 语句的输出是什么？

```
print(type(5==9))
print('8<7')
print(5==9)
print(type('8<7'))
print(type('True'))
```

5. 以下每条 Python 语句的输出是什么？

```python
print(int(-23.0))
print(int("56"))
print(str(-23.0))
print(float(8))
```

6. 以下每条 Python 语句的输出是什么？

```python
print(int(True))
print(float(False))
print(str(False))
```

7. 以下每条 Python 语句的输出是什么？

```python
print(bool(0))
print(bool(-23))
print(bool(17.6))
print(bool('Python'))
```

8. 以下变量名是否有效，为什么？

```python
global
2pirnt
print2
_squ
list
```

9. 以下脚本中使用了循环命令`break`。输出应该是什么？先写下答案，然后在 Spyder 中运行命令进行验证。

```python
for letter in ("A", "B", "C"):
    if letter == "B":
        break
    for num in (1, 2):
        print(f"this is {letter}{num}")
```

10. 以下脚本中使用了循环命令`continue`。输出应该是什么？先写下答案，然后在 Spyder 中运行命令进行验证。

```python
for letter in ("A", "B", "C"):
    if letter == "B":
        continue
    for num in (1, 2):
        print(f"this is {letter}{num}")
```

11. 以下脚本中使用了循环命令`pass`。输出应该是什么？先写下答案，然后在 Spyder 中运行命令进行验证。

```python
for letter in ("A", "B", "C"):
    if letter == "B":
        pass
    for num in (1, 2):
        print(f"this is {letter}{num}")
```

12. 以下每条命令的输出是什么？先写下答案，然后在 Spyder 中运行命令进行验证。

a.

```python
for i in range(5):
    print(i)
```

b.

```python
for i in range(10, 15):
    print(i)
```

c.

```python
for i in range(10, 15, 2):
    print(i)
```

13. 根据本章定义的函数，`team_sales(50, 100, 120)`的值是多少？

14. 将脚本`import_local_module.py`中的模块导入方式从`from module import function`方法更改为`import module`方法。将新脚本命名为`import_local_module1.py`，并确保其产生相同的输出。

15. 一个班级八个小组的期中项目成绩列表为`midterm = [95, 78, 77, 86, 90, 88, 81, 66]`。使用 Python 内置函数计算成绩的范围和平均值。

16. 假设`inp = "University of Kentucky"`，确定`inp[5:10]`、`inp[-1]`、`inp[:10]`和`inp[5:]`的值。

17. 如果`email = John.Smith@uky.edu`，那么`email.find("y")`的结果是什么？

18. 假设`llst = [[1,2,3,5],[2,2,6,8],[2,3,5,9],[3,5,4,7],[1,3,5,0]]`。`llst[2]`、`llst[2][2]`和`llst[3][0]`的值分别是多少？

19. 以下每条 Python 语句的输出是什么？

```python
[1, "a", "hello", 2].remove(1)
[1, "a", "hello", 2].append("hi")
```

20. 假设`scores2 = {'blue':[5, 5, 10], 'white':[5, 7, 12]}`。`scores2['blue'][2]`的值是多少？

21. 这是一个元组示例：`tpl = (1, 2, 3, 9, 0)`。`tpl[3:4]`的值是多少？

22. 你有一个列表`lst = [1, "a", "hello", 2]`。创建一个包含四个键值对的字典：键是`lst`中每个元素的位置，值是该位置的元素。

# 第二部分

## 学会说话

# 3

## 语音识别

在本章中，我们将开始通过语音与 Python 交互。我们将首先安装*SpeechRecognition*模块；安装过程可能会令人沮丧，因此需要格外注意。然后，你将创建一个脚本，让 Python 识别你的语音并打印出来，以确保语音识别功能在你的计算机上顺利运行。

你将使用语音控制来完成多项任务，包括语音听写、打开网页浏览器、打开文件以及在计算机上播放音乐。你将把所有与语音识别相关的代码放入一个自定义的本地模块中，以便最终脚本简洁易读。

在开始之前，请为本章设置文件夹`/mpt/ch03/`。本章的所有脚本均可在本书资源页面 https://www.nostarch.com/make-python-talk/ 获取。

### 新技能

- 安装和自定义语音识别工具
- 使用`try`和`except`处理潜在错误
- 执行语音控制的网络搜索
- 编写跨平台、可移植的代码
- 访问操作系统功能
- 创建自定义 Python 模块

### 安装 SpeechRecognition 模块

安装*SpeechRecognition*模块可能很棘手，甚至令人沮丧。不要惊慌；我们将讨论如何在 Windows、Mac 和 Linux 中安装它。与大多数模块相比，安装*SpeechRecognition*模块需要额外的步骤，因为它依赖于*pyaudio*模块，而我们必须手动安装*pyaudio*模块。*pyaudio*模块为跨平台音频输入/输出库*portaudio*提供了绑定。

你也不能在 Anaconda 提示符中使用`pip install`来安装*pyaudio*模块。相反，你需要使用`conda install`。

> **注意**：尽管我们已尽力在各种硬件和软件平台上测试安装这些模块所需的步骤，但某些内容可能在你的系统上无法正常工作。如果发生这种情况，请务必检查勘误页面以获取更新，在论坛中搜索相关 Python 包，或联系作者。

#### 在 Windows 中

首先，你需要激活第 2 章中的虚拟环境*chatting*。转到你的 Anaconda 提示符并输入以下内容：

```
conda activate chatting
```

你应该会看到一个修改后的提示符：

```
(chatting) c:\>
```

请注意，提示符中的`(chatting)`表示你现在处于虚拟环境*chatting*中。如果命令未生效，请返回第 2 章查看有关如何创建和激活虚拟环境的完整说明。

接下来，在 Anaconda 提示符中输入以下内容：

```
(chatting) c:\> pip install SpeechRecognition
```

然后，如果你尝试导入它并运行脚本，Spyder 会告诉你需要*pyaudio*模块才能使*SpeechRecognition*模块正常运行。在虚拟环境*chatting*激活的情况下，在 Anaconda 提示符中运行以下命令：

```
(chatting) c:\> conda install pyaudio
```

按照说明一直操作。

#### 在 Mac 或 Linux 中

首先，激活虚拟环境*chatting*。打开终端并输入并执行以下命令：

```
conda activate chatting
```

接下来，在终端中执行以下命令：

```
pip install SpeechRecognition
```

现在，如果你尝试导入*SpeechRecognition*并运行脚本，Spyder 会告诉你需要*pyaudio*才能使*SpeechRecognition*正常运行。在虚拟环境*chatting*激活的情况下，在终端中运行以下命令：

```
conda install pyaudio
```

按照说明一直操作。

### 测试和微调 SpeechRecognition

接下来，我们将测试和微调*SpeechRecognition*模块，以便 Python 能够接收你的语音命令。

#### 导入 SpeechRecognition

要在你的 Python 脚本中导入*SpeechRecognition*，请使用以下命令：

```python
import speech_recognition
```

请注意，安装时和导入时的模块名称存在细微差别：一个是*SpeechRecognition*，另一个是*speech_recognition*。导入时请确保不要遗漏模块名称中的下划线。

如果你使用的是台式机，还需要将麦克风插入计算机。大多数笔记本电脑都内置了麦克风，但有时使用外部麦克风会更方便，这样你可以靠近麦克风说话，避免环境噪音。

> **警告**
>
> 如果你的计算机上有多个麦克风设备，请确保你的 Python 脚本使用正确的设备作为输入设备。更好的是，首先通过计算机上的其他应用程序（例如，Windows 中的语音录音机、Mac 中的语音备忘录或 QuickTime Player，或 Linux 中的 Audacity）测试麦克风，以确保其确实正常工作。

#### 测试 SpeechRecognition

接下来，让我们测试硬件和软件。在 Spyder 编辑器中输入清单 3-1 并将其保存为*sr.py*，或者你可以从本书资源中下载该文件。

```python
import speech_recognition as sr
speech = sr.Recognizer()
print('Python is listening...')
with sr.Microphone() as source:
    speech.adjust_for_ambient_noise(source)
    audio = speech.listen(source)
    inp = speech.recognize_google(audio)
print(f'You just said {inp}.')
```

清单 3-1：测试 SpeechRecognition
