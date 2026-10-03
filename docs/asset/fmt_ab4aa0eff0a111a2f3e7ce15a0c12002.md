
英伟达也使用卷积神经网络作为其自动驾驶汽车的主要算法。但与特斯拉不同的是，它使用 3 个摄像头，一边一个，前面一个。见下图。

该网络能够在没有车道标志的道路上运行，包括停车场。它还可以学习检测有用道路特征所必需的特征和表示。

与问题的显式分解（如车道标志检测、路径规划和控制）相比，这种端到端系统同时优化了所有处理步骤。

更好的性能是内部组件自我优化以最大化整体系统性能的结果，而不是优化人工选择的中间标准，如车道检测。可以理解的是，选择这样的标准是为了便于人工解释，这并不能自动保证最大的系统性能。较小的网络是可能的，因为系统学习用最少的处理步骤来解决问题。

## 用于自动驾驶汽车的强化学习

[强化学习](/web/20221201175445/https://neptune.ai/blog/best-reinforcement-learning-tutorials-examples-projects-and-courses)（RL）是一种机器学习的类型，其中代理通过探索和与环境交互来学习。在这种情况下，自动驾驶汽车是一个**代理**。

我们之前讨论了神经网络如何根据感知数据预测一些动作。但是，选择适当的行动需要深度强化学习（DRL）。在 DRL 的核心，我们有三个重要变量：

1. **状态**描述给定时间内的当前情况。在这种情况下，它将是道路上的一个位置。
2. **动作**描述了汽车可能做出的所有动作。
3. **奖励**是每当汽车采取某个动作时收到的反馈。

通常，代理不会被告知要做什么或采取什么行动。到目前为止，我们已经看到，在监督学习中，算法将输入映射到输出。在 DRL，算法通过探索环境来学习，每次互动都会产生一定的回报。回报可以是正面的，也可以是负面的。DRL 的目标是最大化累积回报。

在自动驾驶汽车中，遵循相同的程序：网络根据感知数据进行训练，学习应该做出什么决定。因为 CNN 非常擅长从输入中提取表征的特征，所以 DRL 算法可以在这些表征上进行训练。在这些表示上训练 DRL 算法可以产生好的结果，因为这些提取的表示是高维流形到更简单的低维流形的转换。对较低表示的训练产生推理所需的效率。

需要记住的一个关键点是，自动驾驶汽车不能在现实世界的场景或道路中进行训练，因为它们将极其危险。相反，无人驾驶汽车在完全没有风险的模拟器上接受训练。

一些开源模拟器有：

1. [卡拉](https://web.archive.org/web/20221201175445/https://carla.org/)
2. [峰会](https://web.archive.org/web/20221201175445/https://github.com/AdaCompNUS/summit)
3. [AirSim](https://web.archive.org/web/20221201175445/https://microsoft.github.io/AirSim/)
4. [DeepDrive](https://web.archive.org/web/20221201175445/https://deepdrive.io/index.html)
5. [流量](https://web.archive.org/web/20221201175445/https://flow-project.github.io/)

![Self driving car simulator - deepdrive](img/ff556179a1e5e7299dec0f232871532d.png)

*A snapshot from Voyage Deepdrive | [Source](https://web.archive.org/web/20221201175445/https://news.voyage.auto/introducing-voyage-deepdrive-69b3cf0f0be6)*

![Voyage Deepdrive](img/9c610b0eeb6d04886cf9014cbd6cdb2c.png)

*A snapshot from Voyage Deepdrive | [Source](https://web.archive.org/web/20221201175445/https://news.voyage.auto/introducing-voyage-deepdrive-69b3cf0f0be6)*

这些汽车（代理）在部署到现实世界之前，经过了数千次高难度模拟训练。

在训练过程中，智能体（汽车）通过在特定状态下采取特定动作来学习。基于这个**状态-动作**对，它接收一个**奖励**。这个过程反复发生。每次代理更新它的奖励记忆时。这就是所谓的 T4 政策。

策略被描述为代理如何做出决策。这是一个决策规则。该策略定义了代理在给定时间的行为。

代理人每做出一个否定的决定，政策就会改变。所以为了避免负面的回报，代理人会检查某个动作的质量。这是由**状态值函数测量的。**状态值可以用**贝尔曼期望方程来度量。**

贝尔曼期望方程，连同马尔可夫决策过程（MDP），构成了 DRL 的两个核心概念。但是当谈到自动驾驶汽车时，我们必须记住**来自感知数据的观察应该与适当的动作**相映射，而不仅仅是将底层状态映射到动作。这就是需要部分观察的决策过程或**部分可观察马尔可夫决策过程（POMDP）**的地方，它可以根据观察做出决策。

## 用于自动驾驶汽车的部分可观测马尔可夫决策过程

[马尔可夫决策过程](https://web.archive.org/web/20221201175445/https://neptune.ai/blog/markov-decision-process-in-reinforcement-learning)给了我们一种将决策顺序化的方法。当代理与环境交互时，它会随时间顺序进行。每次代理与环境交互时，它都会给出环境状态的某种表示。给定状态的表示，代理选择要采取的动作，如下图所示。

所采取的动作被转换到某个新的状态，并且代理被给予奖励。这个评估状态、采取行动、改变状态、奖励的过程不断重复。在整个过程中，代理人的目标是最大化奖励总额。

让我们对整个过程有一个更有建设性的想法：

1. 在给定时间 t，环境的状态为 `St`
2. 代理观察当前状态 `St`，并在
3. 然后，环境转换到新的状态 `St+1`，同时代理被奖励 `Rt`

在**部分可观察马尔可夫决策过程**（POMDP）中，代理通过从感知数据接收的观察来感知环境状态，并采取特定的行动，然后接收奖励。

POMDP 有六个分量，可以表示为 POMDP `M := (I, S, A, R, P, γ)`，其中：

- `I`：意见
- `S`：状态的有限集合
- `A`：有限的一组动作
- `R`：奖励函数
- `P`：转移概率函数
- `γ`——未来奖励的折现系数。

DRL 的目标是找到期望的政策，在每个给定的时间步最大化回报，或者换句话说，找到一个最优的价值-行动函数（Q 函数）。

### 用于自动驾驶汽车的 Q-learning

[Q-learning](https://web.archive.org/web/20221201175445/https://towardsdatascience.com/simple-reinforcement-learning-q-learning-fcddc4b6fe56) 是自动驾驶汽车最常用的 DRL 算法之一。它属于**无模型学习**的范畴。在无模型学习中，代理将试图逼近最优状态-动作对。**策略**仍然决定哪些动作值对或 Q 值被访问和更新（见下面的等式）。目标是通过与环境交互找到最佳策略，同时在代理出错时修改环境。

有了足够的样本或观测数据，Q-learning 会学习到最优的状态-动作值对。在实践中，Q-learning 已经被证明以概率 1 收敛到 MDP 的最佳状态-动作值，假设所有状态中的所有动作是无限可用的。

Q-learning 可以用下面的等式来描述：

```
Q(s, a) ← Q(s, a) + α [r + γ max_a' Q(s', a') - Q(s, a)]
```

其中：

`α ∈ [0, 1]`是学习率。它控制给定 t 下 Q 值的更新程度。

重要的是要记住，代理将通过反复试验发现好的和坏的行为。

## 结论

自动驾驶汽车旨在通过提高安全性和效率来彻底改变汽车旅行。在本文中，我们概述了一些关键组件，如激光雷达、雷达、相机，以及最重要的是——使无人驾驶汽车成为可能的算法。

虽然很有希望，但仍有很大的改进空间。例如，目前的自动驾驶汽车处于第五级发展中的第二级，这意味着在必要时仍然需要有人随时干预。

需要注意的事情很少：

1. 所使用的算法还没有优化到足以感知道路和车道，因为一些道路缺乏标记和其他标志。
2. 用于定位、绘图和感知的最佳感测模态仍然缺乏准确性和效率。
3. 车对车通信仍然是一个梦想，但这方面的工作也正在进行。
4. 人机交互领域的探索还不够，有很多开放的、未解决的问题。

尽管如此，我们迄今为止开发的技术仍然令人惊叹。通过协调一致的努力，我们可以确保自动驾驶系统是安全、稳健和革命性的。

### 延伸阅读：

1. [自动驾驶深度学习技术综述](https://web.archive.org/web/20221201175445/https://arxiv.org/pdf/1910.07738.pdf)
2. [自动驾驶调查：常见实践和新兴技术](https://web.archive.org/web/20221201175445/https://arxiv.org/pdf/1906.05113.pdf)
3. [考虑周围车辆相互作用和不确定预测的自动驾驶决策](https://web.archive.org/web/20221201175445/https://ieeexplore.ieee.org/document/7995949)
4. [使用 CNN 深度学习算法的自动驾驶汽车](https://web.archive.org/web/20221201175445/https://iopscience.iop.org/article/10.1088/1742-6596/1869/1/012071/pdf)
5. [自动驾驶的深度强化学习：综述](https://web.archive.org/web/20221201175445/https://arxiv.org/pdf/2002.00444.pdf)
6. [自动驾驶汽车的有线指南](https://web.archive.org/web/20221201175445/https://www.wired.com/story/guide-self-driving-cars/)
7. [自动驾驶汽车的深度学习](https://web.archive.org/web/20221201175445/https://towardsdatascience.com/deep-learning-for-self-driving-cars-7f198ef4cfa2)
8. [利用强化学习训练自动驾驶汽车](https://web.archive.org/web/20221201175445/https://towardsdatascience.com/reinforcement-learning-towards-general-ai-1bd68256c72d)
9. [一（长）窥强化学习](https://web.archive.org/web/20221201175445/https://lilianweng.github.io/lil-log/2018/02/19/a-long-peek-into-reinforcement-learning.html)
