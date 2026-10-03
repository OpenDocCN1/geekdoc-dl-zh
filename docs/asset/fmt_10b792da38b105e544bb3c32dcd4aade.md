
# 雅达利游戏

雅达利游戏是在 1977 年上市的游戏机 Atari 2600 上运行的一系列游戏。玩家可以将不同的游戏卡插入游戏机以加载不同的游戏，并将游戏机与电视连接以播放视频，使用手柄进行控制。后来 B. Matt 开发了模拟器 Stella，使得雅达利游戏可以在 Windows、macOS 和 Linux 上运行。Stella 进一步被封装和打包。特别是，OpenAI 将这些雅达利游戏集成到了 Gym 中，这样我们就可以使用 Gym API 来访问这些游戏。

子包 `gym[atari]` 提供了雅达利游戏的环境，包括大约 60 款雅达利游戏，如 Breakout 和 Pong（图 12.1）。每个游戏都有自己的屏幕尺寸。大多数游戏的屏幕尺寸是 210 × 160，而其他一些游戏使用 230 × 160 或 250 × 160 的屏幕尺寸。不同的游戏有不同的动作候选。不同的游戏也有不同的回合奖励范围。例如，游戏 Pong 的回合奖励范围是 −21 到 21，而 MontezumaRevenge 的回合奖励是非负的，可以达到数千。

![](img/2fd8c6f6a8bc79409a29878da081a142_406_0.png)

**图 12.1** 一些雅达利游戏。

动画可以在 https://www.gymlibrary.dev/environments/atari/complete_list/ 找到。

一些雅达利游戏对人类更友好，而另一些则对 AI 更友好。例如，游戏 Pong 对 AI 更友好。对于游戏 Pong，一个优秀的 AI 玩家可以达到平均回合奖励 21，而人类玩家只能达到平均回合奖励 14.6。MontezumaRevenge 对人类更友好。人类玩家平均可以达到 4753.3，而大多数 AI 玩家无法获得任何奖励，因此 AI 玩家的平均回合奖励通常为 0。

我们可以使用以下命令安装 `gym[atari]`：

```
pip install --upgrade gym[atari,accept-rom-license,other]
```

## 游戏版本

Gym 为同一款游戏提供了不同的版本。例如，同一款 Pong 有 14 个不同的版本（其中一些已弃用），如表 12.2 所示。

- 不带 ram 的版本与带 ram 的版本之间的区别：不带 ram 的版本的观测是 RGB 图像。观测通常不能完全确定状态。带 ram 的版本的观测是内存中的状态。这两类的观测空间是：

```
Box(low=0, high=255, shape=(length,width,3), dtype=np.uint8)  # 不带 ram
Box(low=0, high=255, shape=(128,), dtype=np.uint8)  # 带 ram
```

- v0、v4 和 v5 之间的区别：在 v0 版本中，智能体有一个额外的约束，即每次智能体选择一个动作时，它在下一步被迫以 25% 的概率使用相同的动作。v5 是最新版本。

- 带 Deterministic 的版本、带 NoFrameskip 的版本以及不带 Deterministic 或 NoFrameskip 的版本之间的区别：它们在每次调用 `env.step()` 时处理多少帧方面有所不同。对于带 Deterministic 的版本，每次调用 `env.step()` 处理 4 帧，获取 4 帧后的观测，并返回 4 帧的奖励总和。对于带 NoFrameskip 的版本，每次调用 `env.step()` 仅处理 1 帧，并获取下一帧的观测。对于既不带 Deterministic 也不带 NoFrameskip 的版本，每次调用 `env.step()` 处理 T 帧，其中 T 是 {2, 3, 4} 中的一个随机数。这可以理解为半马尔可夫决策过程，将在第 15.4 节介绍。如果是 v5 环境，则 T = 4。

**表 12.2** Pong 游戏的不同版本。

| 图像作为观测 | 内存作为观测 |
|---|---|
| Pong-v5 | Pong-ram-v5 |
| Pong-v0 | Pong-ram-v0 |
| Pong-v4 | Pong-ram-v4 |
| PongDeterministic-v0 | Pong-ramDeterministic-v0 |
| PongDeterministic-v4 | Pong-ramDeterministic-v4 |
| PongNoFrameskip-v0 | Pong-ramNoFrameskip-v0 |
| PongNoFrameskip-v4 | Pong-ramNoFrameskip-v4 |

这些环境的使用方法与 Gym 中的其他环境几乎相同。我们可以使用 `reset()` 开始一个新的回合，使用 `step()` 进行下一步。我们还可以使用 `env.spec.max_episode_steps` 检查最大步数。此外，使用雅达利环境时还有一些额外的惯例，将在后续小节中介绍。

### 游戏 Pong

本节介绍 Pong（图 12.1(d)），它是所有雅达利游戏中最简单的游戏。

这个游戏有一个左球拍和一个右球拍，其中左球拍由游戏的一些内置逻辑控制，而右球拍由玩家控制。我们的强化学习智能体将控制右球拍。中间还有一个球，在每一轮的前几帧中可能不会显示。几帧之后，球将从屏幕中心开始移动。当球碰到它会遇到一个球拍。如果球移动到屏幕左侧或右侧边界之外，该回合结束。屏幕上方还有两个数字，显示双方在本局中赢得的回合数。

在这个游戏中，每一局包含多个回合。对于每个回合，如果玩家获胜则获得+1的奖励，如果失败则获得-1的奖励。一个回合结束后，下一个回合开始，直到玩家赢得或输掉21个回合，或者达到该局的最大步数。因此，每一局的奖励范围在-21到21之间。一个智能体可以获得平均约21的局奖励。

不使用RAM的游戏观察空间是 `Box(0, 255, (210, 160, 3), uint8)`。动作空间是 `Discrete(6)`。动作候选为 {0, 1, 2, 3, 4, 5}，其中动作 0 和 1 表示不执行任何操作，动作 2 和 4 尝试将挡板向上移动（减小 X 值），动作 3 和 5 尝试将挡板向下移动（增大 X 值）。

代码 12.1 展示了 PongNoFrameskip-v4 环境的闭式解。该解首先通过比较颜色来确定右侧球拍和球的 X 轴（即水平轴）。右侧球拍的 RGB 颜色是 (92, 186, 92)，而球的 RGB 颜色是 (236, 236, 236)。获取颜色后，比较右侧球拍和球的 X 值。如果右侧球拍的 X 值小于球的 X 值，智能体使用动作 3 来增大右侧球拍的 X 值。如果右侧球拍的 X 值大于球的 X 值，智能体使用动作 4 来减小右侧球拍的 X 值。

**代码 12.1** PongNoFrameskip-v4 的闭式解。

PongNoFrameskip-v4_ClosedForm.ipynb

```
class ClosedFormAgent:
    def __init__(self, _):
        pass

    def reset(self, mode=None):
        pass

    def step(self, observation, reward, terminated):
        racket = np.where((observation[34:193, :, 0] == 92).any(
            axis=1))[0].mean()
        ball = np.where((observation[34:193, :, 0] == 236).any(
            axis=1))[0].mean()
        return 2 + int(racket < ball)

    def close(self):
        pass

agent = ClosedFormAgent(env)
```

### Atari 环境的包装器类

包装器类 `AtariPreprocessing` 和包装器类 `FrameStack` 是专门为 Atari 游戏实现的包装器类。它们的功能包括：

- 随机选择初始动作：在环境的前 30 步中随机选择动作。这是因为许多 Atari 游戏，如 Pong，在开始时并没有真正开始游戏。这也防止智能体在局开始时记住某些特定模式。
- 每步覆盖 4 帧：这限制了智能体改变动作的频率，以便与人类进行公平比较。
- 缩放屏幕：调整屏幕大小以减少计算量，并移除不重要的部分。此步骤后，屏幕大小变为 (84, 84)。
- 灰度化：将彩色图像转换为灰度图像。

> **在线内容**
>
> 高级读者可以在本书的 GitHub 仓库中查看 `gym.wrapper.AtariPreprocessing` 类和 `gym.wrapper.FrameStack` 类的解释。

代码 12.2 展示了如何使用这两个包装器类获取环境对象。

**代码 12.2** 包装后的环境类。

PongNoFrameskip-v4_CategoricalDQN_tf.ipynb

```
env = gym.make('PongNoFrameskip-v4')
env = FrameStack(AtariPreprocessing(env), num_stack=4)
for key in vars(env):
    logging.info('%s: %s', key, vars(env)[key])
for key in vars(env.spec):
    logging.info('%s: %s', key, vars(env.spec)[key])
```

### 使用 Categorical DQN 解决 Pong

本节实现了 Categorical DQN。代码 12.3 和 12.4 分别展示了使用 TensorFlow 和 PyTorch 的代码。

**代码 12.3** Categorical DQN 智能体（TensorFlow 版本）。

PongNoFrameskip-v4_CategoricalDQN_tf.ipynb
