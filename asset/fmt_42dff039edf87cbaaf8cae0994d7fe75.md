
要理解这一成就，你必须回到 2012 年，那一年 Alex Krizhevsky 通过使用卷积神经网络将分类错误率从 26% 降低到 15%，赢得了 ImageNet 竞赛。

你应该知道，始于 2010 年的 ImageNet 大规模视觉识别挑战赛（ILSVRC）是一项年度竞赛，研究团队在提供的数据集上评估他们的算法，并努力在各种视觉识别任务上获得更高的准确率。

在沉寂了很长一段时间后，神经网络在这一时期开始重新流行起来。许多人称之为“神经网络的第三次浪潮”。前两次浪潮分别是 1940 年代至 1960 年代，以及 1970 年代至 1980 年代。

你知道你将使用的前馈网络受到了人类视觉皮层的启发，但这到底意味着什么？

这张来自 Wikimedia 的图片解释了这一点：

![卷积神经网络](img/image00195.jpeg)

该图展示了如何将图像输入神经网络，然后通过多个卷积层、子采样层和全连接层进行处理，最终产生输出。

但所有这些概念到底是什么？

每个神经元通过计算其权重与其连接的输入体积中一个小感受野之间的点积，来确定连接到输入中有限区域或感受野的神经元的输出。每次计算后，都会从输入图像中提取一个特征图。换句话说，想象一个图像表示为一个 5x5 的值矩阵。然后，图像将一个 3x3 矩阵作为窗口或核在图像上滑动。在矩阵的每个位置，你将 3x3 窗口的值与窗口当前遮挡的图像部分相乘。结果，你会得到一个数字，它总结了图像窗口中的所有数据。这一层用于过滤，当窗口在图像上移动时，你寻找模式。卷积产生的值与过滤器相乘，这就是它的工作原理。

## 子采样与池化

子采样的目标是通过降低维度来获得输入表示，这有助于减少过拟合。最大池化是子采样方法之一。使用此方法，你根据尺寸选择区域中最高的像素值。换句话说，最大池化从内核当前覆盖的图像窗口中选择最大的值。例如，一个 2x2 的最大池化层将选择像素强度值最高的区域。你说得对，池化层的功能类似于卷积层。主要区别在于应用于内核和图像窗口的函数不是线性的。你也可以取一个内核或窗口，并将其在图像上移动。

![最大池化](img/image00196.jpeg)

全连接层的目标是压缩由卷积层组合和训练的高级特征。它将展平后的输出发送到输出层，在那里你可以应用 sigmoid 或 softmax 分类器来预测输入类别标签。

### 技术

你必须在本地安装 Python 3 才能运行本章的代码。实际实现使用 TensorFlow 2.0 进行。我们已经学习了如何安装和使用 TensorFlow 2.0。

此外，你必须根据你的偏好设置 Atari Gym 或 OpenAI Gym。你可以通过运行以下行来设置它：

### 如何在 Windows 上安装 OpenAI Gym

OpenAI Gym 是一个出色的平台，它使专业和业余的计算机科学家能够测试各种强化学习算法，甚至可能创建自己的算法。

OpenAI Gym 是一个 Python 包，包含各种强化学习环境，从简单的“玩具”环境到更困难的环境，如 Atari 视频游戏环境或模拟机器人环境。它的创建目标是成为强化学习研究的标准化环境和基准。

该包的唯一缺点是 OpenAI Gym 仅支持 Linux 和 macOS，尽管全球超过 80% 的台式机和笔记本电脑运行在 Windows 操作系统上。

但仅仅因为 OpenAI Gym 不支持 Windows 并不意味着你不能让 Windows 计算机运行 OpenAI Gym。在本文中，我将概述我在 Windows 10 计算机上设置 OpenAI Gym 所采取的步骤。

我决定最好在单独的 Python 环境中设置 OpenAI Gym，因为该软件不支持 Windows 环境。这样做是为了防止可能对我的主要 Python 安装造成损害。

可以在终端或 Anaconda 提示符下使用以下 Conda 命令来完成此操作：

```
conda create -n gym python=3 pip
```

借助此命令，创建了一个名为“gym”的 Conda 环境，该环境运行 Python 3。

在 Conda 上下文中，如果你尝试安装任何没有 pip 的包，它们将被全局安装到你的基础 Python 环境中，而不是仅在该环境内本地安装。这是因为你的本地环境不会有 pip 的副本。

运行以下行以激活你的新环境。

```
activate gym
```

然后你可以使用以下命令安装 gym：

```
pip install gym
```

之后，你必须为 toytext 环境安装 pystan。使用以下代码：

```
conda install pystan
```

接下来，你需要一个 Atari 环境。要运行它，你必须安装 git。使用以下行：

```
conda install git
pip install git+https://github.com/Kojoley/atari-py.git
```

你需要安装的最后一个环境是 Box2D 环境。为此，运行以下行：

```
conda install swig
pip install Box2D
```

最后，使用此行安装剩余的依赖项：

```
pip install gym[all]
```

在此阶段会显示一些错误消息，但你可以忽略它们并继续。

```
pip install pyglet==1.2.4
pip install gym[box2d]
```

在执行所有这些命令后，在你的 Conda 设置中安装任何你想要的其他 Python 包。

### 安装 Xming

在你的计算机上安装 Xming，可从其官方页面免费下载。安装后，每次你想使用 OpenAI Gym 时，都必须在启动 Python IDE 之前，在 Windows 命令提示符下输入以下命令来启动 xming 应用程序：

```
set DISPLAY=:0
```

运行以下 Python 代码来测试你新安装的 OpenAI Gym 环境：

```python
import gym

env = gym.make('CartPole-v0')

env.reset()

for _ in range(1000):

    env.render()

    env.step(env.action_space.sample())

env.close()
```

如果一切设置正确，应该会出现一个窗口，显示在 Cart Pole 环境中 1000 次随机选择动作的结果。

要测试它，请将代码第 3 行中的`"CartPole-v0"`更改为你想要测试的环境的名称。例如，`"LunarLander-v2"`、`"Taxi-v2"`和`"SpaceInvaders-v0"`。

## 回到我们的 CNN

### 环境

在本节中，我们使用`BreakoutDeterministic-v4`基础环境。这个游戏是一款经典的 Atari 2600 游戏。实际上，观察结果是屏幕的 RGB 图像，它是一组形状（210, 160, 3）。每个动作重复 k 帧，其中 k 从{2, 3, 4}中均匀采样。

### 代码

按照 Python 实现的惯例，我们首先导入适当的模块和库：

```python
import numpy as np

import random

from collections import deque

import matplotlib.pyplot as plt

from PIL import Image

import imageio

import os

import gym

from tqdm import tqdm

from tensorflow.keras import Model, Sequential

from tensorflow.keras.layers import Dense, Conv2D, Flatten, Input

from tensorflow.keras.optimizers import Adam

from tensorflow.keras.losses import Huber
```

我们导入了一些广泛使用的库，包括用于经验回放内存的`deque`、用于生成随机值的`random`和用于计算的`NumPy`。我们在导入的第二部分介绍了用于图像处理的模块。Tensorflow 模块在最后一部分介绍。请注意，我们导入了用于`Conv2D`和`Flatten`卷积计算的层。除此之外，请注意我们导入的`Huber`损失。

对于这些项目，`Huber`损失或`Huber`函数效果很好。现在让我们初始化并加载环境：

```python
GAME_NAME = "BreakoutDeterministic-v4"

NUMBER_OF_FRAMES = 5

enviroment = gym.make(GAME_NAME).env
```

我们使用`ImageProcessor`类来简化图像操作。该类具有以下目的：

- 绘制来自环境的帧的图像，其尺寸为 210x160x3。调整大小和灰度化

- 为了提高卷积神经网络的性能，我们希望使其更简单。

- 使用此函数，我们将调整图像大小并将其转换为灰度，将其尺寸转换为 84x84x2。

- 处理环境状态 - 此函数执行与前一个函数相同的任务，但它还将图像转换为`nparray`。

- 将环境的当前状态保存到指定位置。

- 你可以从存储在特定位置的照片创建 gif 文件。

`ImageProcessor`类允许我们研究环境。为了说明它在原始中的样子，我们可以先绘制一些环境状态：

```python
environment.reset()

frames = []

for _ in range(FRAMES):

    environment.step(environment.action_space.sample())

    frames.append(environment.ale.getScreenRGB())

img_processor.plot_frames(frames)
```

输出如下所示：

![](img/image00197.jpeg)

现在，让我们为 AI 代理准备这个。输入此代码：

```python
frames = []

for _ in range(FRAMES):

    enviroment.step(environment.action_space.sample())

    frame = img_processor.resize_and_grayscale(environment.ale.getScreenRGB())

    frames.append(frame)

img_processor.plot_frames(frames, gray=True)
```

这将使图像变为灰度。

现在，让我们创建代理：

```python
class Agent(object):

    def __init__(self, environment, optimizer, image_shape):

        # 属性

        self._action_size = environment.action_space.n
```

# 深度 Q 学习实现

这个实现与我们之前完成的深度 Q 学习实现非常相似。但其中包含大量代码。让我们将其分解，并研究一些关键组件。构造函数初始化整个流程：

```python
def __init__(self, environment, optimizer, image_shape):
    # atributes
    self._action_size = environment.action_space.n
    self._optimizer = optimizer
    self._image_shape = image_shape
    self.environment = environment
    self.expirience_replay = deque(maxlen=100000)

    # discount and exploration rate
    self.gamma = 0.6
    self.epsilon = 0.1

    # Building networks
    self.q_network = self._build_compile_model()
    self.target_network = self._build_compile_model()
    self.align_target_model()
```

与之前的实现相比，唯一的区别是经验回放缓冲区的容量更大。其他所有内容基本相同。基于提供给此智能体的环境对象，我们首先确定状态空间和动作空间的大小。我们还设置了经验回放缓冲区和优化器。然后，使用 `_build_compile_model` 方法，我们创建 Q 网络和目标网络，并使用 `_align_target_model` 方法对齐它们的权重。由于包含了实现的核心，`_build_compile_model` 方法可能是这段代码中最引人注目的部分。这次我们构建的是卷积神经网络：

```python
def _build_compile_model(self):
    model = Sequential()
    model.add(Conv2D(32, 8, strides=(4, 4), padding="valid", activation="relu",
                     input_shape=self._image_shape))
    model.add(Conv2D(64, 4, strides=(2, 2), padding="valid", activation="relu",
                     input_shape=self._image_shape))
    model.add(Conv2D(64, 3, strides=(1, 1), padding="valid", activation="relu",
                     input_shape=self._image_shape))
    model.add(Flatten())
    model.add(Dense(512, activation="relu"))
    model.add(Dense(self._action_size))

    huber = Huber()
    model.compile(loss=huber,
                  optimizer=self._optimizer,
                  metrics=["accuracy"])
    return model
```

没什么革命性的，对吧？只是一些 `Conv2D` 层，然后是多个 `Flatten` 和 `Dense` 层。`act` 函数实现了我们在上一章讨论的整个利用-探索概念。我们根据 epsilon 值，要么使用 Q 网络生成预测，要么选择一个随机动作。

```python
def act(self, frame):
    if np.random.rand() <= self.epsilon:
        return self.environment.action_space.sample()

    frame = np.expand_dims(np.asarray(frame).astype(np.float64), axis=0)
    q_values = self.q_network.predict(frame)
    return np.argmax(q_values[0])
```

让我们看看 `retrain` 函数。通过这个函数，我们使用从经验回放缓冲区中随机抽取的样本来训练 Q 网络。

```python
def retrain(self, batch_size):
    minibatch = random.sample(self.expirience_replay, batch_size)
    for state, action, reward, next_state, terminated in minibatch:
        state = np.expand_dims(np.asarray(state).astype(np.float64), axis=0)
        next_state = np.expand_dims(np.asarray(next_state).astype(np.float64), axis=0)

        target = self.q_network.predict(state)
        if terminated:
            target[0][action] = reward
        else:
            t = self.target_network.predict(next_state)
            target[0][action] = reward + self.gamma * np.amax(t)

        self.q_network.fit(state, target, epochs=1, verbose=0)
```

现在几乎所有东西都准备好了，在训练之前，让我们为智能体创建一个对象并初始化所有内容：

```python
optimizer = Adam(learning_rate=0.01)
state = environment.reset()
agent = Agent(environment, optimizer, state.shape)

batch_size = 32
num_of_episodes = 1000
timesteps_per_episode = 1000

agent.q_network.summary()
```

以下是输出结果：

![](img/image00198.jpeg)

现在，我们可以用以下代码训练我们的 AI 智能体：
