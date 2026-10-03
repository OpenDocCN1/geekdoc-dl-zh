
```
plt.figure()
plt.plot(x_axis, signal_power, color='black')
plt.xlabel('Frequency (kHz)')
plt.ylabel('Signal power (dB)')
plt.show()
```

您可以观察上述代码的输出图形，如下图所示：

![](img/005cf0931d5d016c13cb097d61f0b6db_164_0.png)

## 生成单音音频信号

到目前为止，您看到的两个步骤对于了解信号非常重要。现在，如果您想使用一些预定义参数生成音频信号，此步骤将很有用。请注意，此步骤会将音频信号保存在输出文件中。

### 示例

在以下示例中，我们将使用 Python 生成一个单音信号，并将其存储在文件中。为此，您需要执行以下步骤：

导入必要的包，如下所示：

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.io.wavfile import write
```

提供输出文件的保存路径：

```
output_file = 'audio_signal_generated.wav'
```

现在，指定您选择的参数，如下所示：

```
duration = 4 # in seconds
frequency_sampling = 44100 # in Hz
frequency_tone = 784
min_val = -4 * np.pi
max_val = 4 * np.pi
```

在此步骤中，我们可以生成音频信号，如下所示：

```
t = np.linspace(min_val, max_val, duration * frequency_sampling)
audio_signal = np.sin(2 * np.pi * frequency_tone * t)
```

现在，将音频文件保存到输出文件：

```
write(output_file, frequency_sampling, audio_signal)
```

提取前 100 个值用于绘图，如下所示：

```
audio_signal = audio_signal[:100]
time_axis = 1000 * np.arange(0, len(audio_signal), 1) / float(frequency_sampling)
```

现在，按如下方式可视化生成的音频信号：

```
plt.plot(time_axis, signal, color='blue')
plt.xlabel('时间（毫秒）')
plt.ylabel('振幅')
plt.title('生成的音频信号')
plt.show()
```

你可以观察到如图所示的绘图：

![](img/005cf0931d5d016c13cb097d61f0b6db_166_0.png)

## 语音特征提取

这是构建语音识别器最重要的一步，因为在将语音信号转换到频域后，我们必须将其转换为可用的特征向量形式。为此，我们可以使用不同的特征提取技术，如 MFCC、PLP、PLP-RASTA 等。

### 示例

在以下示例中，我们将使用 Python，通过 MFCC 技术，逐步从信号中提取特征。

导入必要的包，如下所示：

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.io import wavfile
from python_speech_features import mfcc, logfbank
```

现在，读取存储的音频文件。它将返回两个值：采样频率和音频信号。提供音频文件的存储路径：

```
frequency_sampling, audio_signal = wavfile.read("/Users/admin/audio_file.wav")
```

注意，这里我们取前 15000 个样本进行分析：

```
audio_signal = audio_signal[:15000]
```

使用 MFCC 技术并执行以下命令来提取 MFCC 特征：

```
features_mfcc = mfcc(audio_signal, frequency_sampling)
```

现在，打印 MFCC 参数，如下所示：

```
print('\nMFCC:\nNumber of windows =', features_mfcc.shape[0])
print('Length of each feature =', features_mfcc.shape[1])
```

现在，使用以下命令绘制并可视化 MFCC 特征：

```
features_mfcc = features_mfcc.T
plt.matshow(features_mfcc)
plt.title('MFCC')
```

在此步骤中，我们处理滤波器组特征，如下所示：

提取滤波器组特征：

```
filterbank_features = logfbank(audio_signal, frequency_sampling)
```

现在，打印滤波器组参数：

```
print('\nFilter bank:\nNumber of windows =', filterbank_features.shape[0])
print('Length of each feature =', filterbank_features.shape[1])
```

现在，绘制并可视化滤波器组特征：

```
filterbank_features = filterbank_features.T
plt.matshow(filterbank_features)
plt.title('Filter bank')
plt.show()
```

作为上述步骤的结果，你可以观察到以下输出：图 1 为 MFCC，图 2 为滤波器组。

![](img/005cf0931d5d016c13cb097d61f0b6db_169_0.png)

![](img/005cf0931d5d016c13cb097d61f0b6db_169_1.png)

## 语音单词识别

语音识别意味着当人类说话时，机器能够理解。这里我们使用 Python 中的 Google Speech API 来实现这一点。为此，我们需要安装以下包：

- **Pyaudio** – 可以通过 `pip install Pyaudio` 命令安装。
- **SpeechRecognition** – 可以通过 `pip install SpeechRecognition` 安装此包。
- **Google-Speech-API** – 可以通过命令 `pip install google-api-python-client` 安装。

### 示例

观察以下示例以了解语音单词识别：

导入必要的包，如下所示：

```
import speech_recognition as sr
```

创建一个对象，如下所示：

```
recording = sr.Recognizer()
```

现在，`Microphone()` 模块将语音作为输入：

```
with sr.Microphone() as source:
    recording.adjust_for_ambient_noise(source)
    print("Please Say something:")
    audio = recording.listen(source)
```

现在，Google API 将识别语音并给出输出：

```
try:
    print("You said: \n" + recording.recognize_google(audio))
except Exception as e:
    print(e)
```

你可以看到以下输出：

```
Please Say Something:
You said:
```

例如，如果你说了 `google.com`，那么系统会正确识别如下：

```
google.com
```

# Python 人工智能 – 启发式搜索

启发式搜索在人工智能中扮演着关键角色。在本章中，你将详细了解它。

## 人工智能中启发式搜索的概念

启发式是一种经验法则，它引导我们找到可能的解决方案。人工智能中的大多数问题都是指数性质的，并且有许多可能的解决方案。你不知道哪些解决方案是正确的，并且检查所有解决方案将非常昂贵。

因此，使用启发式可以缩小解决方案的搜索范围并排除错误的选项。使用启发式来引导在搜索空间中搜索的方法称为启发式搜索。启发式技术非常有用，因为使用它们可以加速搜索。

## 无信息搜索与有信息搜索的区别

有两种类型的控制策略或搜索技术：无信息搜索和有信息搜索。详细解释如下：

### 无信息搜索

它也称为盲目搜索或盲目控制策略。之所以这样命名，是因为只有关于问题定义的信息，没有其他关于状态的额外信息。这种搜索技术会搜索整个状态空间以获得解决方案。

广度优先搜索（BFS）和深度优先搜索（DFS）是无信息搜索的例子。

### 有信息搜索

它也称为启发式搜索或启发式控制策略。之所以这样命名，是因为有关于状态的额外信息。这些额外信息有助于计算探索和扩展子节点的优先级。每个节点都会关联一个启发式函数。最佳优先搜索（BFS）、A*、均值和分析是有信息搜索的例子。

## 约束满足问题（CSPs）

约束意味着限制或局限。在人工智能中，约束满足问题是指必须在某些约束下解决的问题。重点必须是在解决此类问题时不违反约束。最后，当我们达到最终解决方案时，CSP 必须遵守限制。

## 通过约束满足解决的现实世界问题

前面的部分讨论了创建约束满足问题。现在，让我们将其应用于现实世界的问题。通过约束满足解决的现实世界问题的一些例子如下：

### 求解代数关系

借助约束满足问题，我们可以求解代数关系。在这个例子中，我们将尝试求解一个简单的代数关系 `a*2 = b`。它将在我们定义的范围内返回 `a` 和 `b` 的值。

完成这个 Python 程序后，你将能够理解使用约束满足解决问题的基础知识。

注意，在编写程序之前，我们需要安装一个名为 `python-constraint` 的 Python 包。你可以使用以下命令安装它：

```
pip install python-constraint
```

以下步骤展示了使用约束满足求解代数关系的 Python 程序：

使用以下命令导入 `constraint` 包：

```
from constraint import *
```

现在，创建一个名为 `problem()` 的模块对象，如下所示：

```
problem = Problem()
```

现在，定义变量。注意，这里我们有两个变量 `a` 和 `b`，我们定义 10 作为它们的范围，这意味着我们将在前 10 个数字内找到解决方案。

```
problem.addVariable('a', range(10))
problem.addVariable('b', range(10))
```

接下来，定义我们希望应用于此问题的特定约束。注意，这里我们使用约束 `a*2 = b`。

```
problem.addConstraint(lambda a, b: a * 2 == b)
```

现在，使用以下命令创建 `getSolution()` 模块的对象：

```
solutions = problem.getSolutions()
```

最后，使用以下命令打印输出：

```
print (solutions)
```

你可以观察到上述程序的输出如下：

```
[{'a': 4, 'b': 8}, {'a': 3, 'b': 6}, {'a': 2, 'b': 4}, {'a': 1, 'b': 2}, {'a': 0, 'b': 0}]
```

### 幻方

幻方是将不同的数字（通常是整数）排列在一个方格网格中，其中每一行、每一列以及对角线上的数字都相加得到相同的数字，称为“幻方常数”。

以下是生成幻方的简单 Python 代码的逐步执行：

定义一个名为 `magic_square` 的函数，如下所示：

```
def magic_square(matrix_ms):
    iSize = len(matrix_ms[0])
    sum_list = []
```

以下代码展示了正方形垂直方向的计算逻辑：

```
for col in range(iSize):
    sum_list.append(sum(row[col] for row in matrix_ms))
```

以下代码展示了正方形水平方向的计算逻辑：

```
sum_list.extend([sum(lines) for lines in matrix_ms])
```

以下代码展示了正方形对角线方向的计算逻辑：

```
dlResult = 0
for i in range(0, iSize):
    dlResult += matrix_ms[i][i]
sum_list.append(dlResult)
drResult = 0
for i in range(iSize - 1, -1, -1):
    drResult += matrix_ms[i][i]
sum_list.append(drResult)

if len(set(sum_list)) > 1:
    return False
return True
```

现在，给定矩阵的值并检查输出：

```
print(magic_square([[1, 2, 3], [4, 5, 6], [7, 8, 9]]))
```

你可以观察到输出将是 `False`，因为总和并非相同的数字。

```
print(magic_square([[3, 9, 2], [3, 5, 7], [9, 1, 6]]))
```

你可以观察到输出将是 `True`，因为总和是相同的数字，即这里的 `15`。

# Python 人工智能 – 游戏

游戏是通过策略进行的。每个玩家或团队在开始游戏前都会制定策略，并且必须根据游戏中的当前情况改变或制定新的策略。

## 搜索算法

你也必须以与上述相同的策略来考虑计算机游戏。请注意，搜索算法是那些在计算机游戏中找出策略的算法。

## 工作原理

搜索算法的目标是找到最优的移动集合，以便它们能够到达最终目的地并获胜。这些算法使用每个游戏不同的获胜条件集合来找到最佳移动。

将计算机游戏想象成一棵树。我们知道树有节点。从根节点开始，我们可以通过最优移动到达最终的获胜节点。这就是搜索算法的工作。在这种树中，每个节点代表一个未来状态。搜索算法通过搜索这棵树来在游戏的每一步或每个节点做出决策。

## 组合搜索

使用搜索算法的主要缺点是它们本质上是穷举的，这就是为什么它们会探索整个搜索空间来寻找解决方案，从而导致资源浪费。如果这些算法需要搜索整个搜索空间来寻找最终解决方案，情况会更加繁琐。

为了消除这类问题，我们可以使用组合搜索，它使用启发式方法来探索搜索空间，并通过排除可能的错误移动来减小其大小。因此，这类算法可以节省资源。这里讨论一些使用启发式方法来搜索空间并节省资源的算法：

## 极小极大算法

这是组合搜索使用的策略，它使用启发式方法来加速搜索策略。极小极大策略的概念可以通过两人游戏的例子来理解，其中每个玩家都试图预测对手的下一步移动，并试图最小化该函数。此外，为了获胜，玩家总是试图根据当前情况最大化自己的函数。

启发式方法在像极小极大这样的策略中扮演着重要角色。树的每个节点都会有一个与之关联的启发式函数。基于该启发式方法，它将决定向最有利于他们的节点移动。

## Alpha-Beta 剪枝

极小极大算法的一个主要问题是它可能探索树中那些不相关的部分，导致资源浪费。因此，必须有一种策略来决定树的哪部分是相关的，哪部分是不相关的，并且不探索不相关的部分。Alpha-Beta 剪枝就是这样一种策略。

Alpha-Beta 剪枝算法的主要目标是避免搜索树中那些没有任何解决方案的部分。Alpha-Beta 剪枝的主要概念是使用两个边界，分别命名为 `Alpha`（最大下界）和 `Beta`（最小上界）。这两个参数是限制可能解决方案集合的值。它将当前节点的值与 `alpha` 和 `beta` 参数的值进行比较，以便它可以移动到树中有解决方案的部分，并丢弃其余部分。

## Negamax 算法

该算法与极小极大算法没有区别，但它的实现更加优雅。使用极小极大算法的主要缺点是我们需要定义两个不同的启发式函数。这些启发式函数之间的联系是，一个游戏状态对一个玩家越好，对另一个玩家就越差。在 Negamax 算法中，两个启发式函数的工作由单个启发式函数完成。

## 构建玩游戏的机器人

为了构建在人工智能中玩两人游戏的机器人，我们需要安装 `easyAI` 库。它是一个人工智能框架，提供了构建两人游戏的所有功能。你可以通过以下命令下载它：

```
pip install easyAI
```

## 一个玩“最后硬币站立”的机器人

在这个游戏中，会有一堆硬币。每个玩家必须从那堆硬币中取走一定数量的硬币。游戏的目标是避免取走堆中的最后一枚硬币。我们将使用从 `easyAI` 库的 `TwoPlayersGame` 类继承的 `LastCoinStanding` 类。以下代码展示了这个游戏的 Python 代码：

如图所示导入所需的包：

```
from easyAI import TwoPlayersGame, id_solve, Human_Player, AI_Player
from easyAI.AI import TT
```

现在，从 `TwoPlayerGame` 类继承类以处理游戏的所有操作：

```
class LastCoin_game(TwoPlayersGame):
    def __init__(self, players):
```

现在，定义玩家和将要开始游戏的玩家：

```
        self.players = players
        self.nplayer = 1
```

现在，定义游戏中的硬币数量，这里我们使用 15 枚硬币进行游戏。
