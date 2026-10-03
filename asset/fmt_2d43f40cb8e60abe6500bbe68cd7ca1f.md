
```py
rng = np.random.RandomState(123456)

# --- Instantiate environment ---
env = Toy_env(rng)

# --- Instantiate qnetwork ---
qnetwork = MyQNetwork(
    environment=env,
    random_state=rng)

# --- Instantiate agent ---
agent = NeuralAgent(
    env,
    qnetwork,
    random_state=rng)

# --- Bind controllers to the agent ---
# Before every training epoch, we want to print a summary of the agent's epsilon, discount and
# learning rate as well as the training epoch number.
agent.attach(bc.VerboseController())

# During training epochs, we want to train the agent after every action it takes.
# Plus, we also want to display after each training episode (!= than after every training) the average bellman
# residual and the average of the V values obtained during the last episode.
agent.attach(bc.TrainerController())

# All previous controllers control the agent during the epochs it goes through. However, we want to interleave a
# "test epoch" between each training epoch. We do not want these test epoch to interfere with the training of the
# agent. Therefore, we will disable these controllers for the whole duration of the test epochs interleaved this
# way, using the controllersToDisable argument of the InterleavedTestEpochController. The value of this argument
# is a list of the indexes of all controllers to disable, their index reflecting in which order they were added.
agent.attach(bc.InterleavedTestEpochController(
    epoch_length=500,
    controllers_to_disable=[0, 1]))

# --- Run the experiment ---
agent.run(n_epochs=100, epoch_length=1000) 
```

这里我们实例化了一个环境，创建了 Q-Learning 算法，并创建了使用该算法的代理。接下来，我们使用代理上的`.attach()`函数来调用我们一直在讨论的所有这些`Controller`。他们增加了日志记录，并交错了培训期和测试期。

如果我们想编辑这些，我们只需要重新实现我们感兴趣的部分。太好了！

![](img/e0e37067f640154d14a0e2fad56a2d36.png)

唯一的问题是玩具的例子不工作！🤦我不知道为什么，但这可能是一些愚蠢的事情。训练值看起来有点奇怪，因为测试分数总是 0，训练损失随着时间的推移而增加。可能卡住了。不确定。我敢肯定这是一些愚蠢的事情。

### [车库](https://github.com/rlworkgroup/garage)

![](img/638e1413658def3c7ea9d9cc4ac7e849.png)![](img/0422c477d35525ebdcf844de3ed52065.png)![](img/0fada9983862ad3dda4673b9e258165a.png)![](img/72c93a56fc9ef6b3f7668932263fe425.png)

Garage 是 rllab 的后续产品，目标相同，但只是社区，而不是个人支持。[文档](https://rlgarage.readthedocs.io/en/latest/index.html)有点稀疏。例如，它没有强调它实现了[大量的算法](https://github.com/rlworkgroup/garage/tree/master/src/garage/tf/algos)。还有[数量庞大的保单](https://github.com/rlworkgroup/garage/tree/master/src/garage/tf/policies)。事实上，在这个[安静的小目录](https://github.com/rlworkgroup/garage/tree/master/src/garage/tf)中有你可能需要的几乎所有东西。

但是它与张量流紧密耦合，如果这对你有问题的话。

这里有如此多的功能，但它是完全隐藏的。代码被合理地很好地记录，但是它没有被公开。你必须挖掘它才能找到它。

同样没有 pip 安装程序。只是一些定制的 conda 安装和一些`apt-get`依赖。

因此，我可以看到算法实现有巨大的价值，但这次我将跳过入门部分。

### [超现实](https://github.com/SurrealAI/surreal)

![](img/2c40f027c0898e9fa0dd541877205622.png)![](img/e016ac009ddc90f2b0b70944167ccde7.png)![](img/bece8bf71e1ce3aa2c0ab9f7a31a6076.png)![](img/445f9657822b39fd1bcbf42b42b2b63c.png)

超现实是一套应用程序。首先，它是一个 RL 框架。但为了确保他们不只是建立另一个框架，他们还提供了一个新的机器人模拟器，一个协调器，一个云基础设施供应器和一个分布式计算协议。它来自斯坦福，因此在方法和用例上是学术性的，因此默认使用 PyTorch。

我完全支持框架和模拟器，但如果他们只是使用 orchestrator (Kubernetes)、infrastructure (Terraform)和 protocol (Kafka/Nats/etc/etc)的标准工业组件，事情会更容易。这些问题已经解决了。(更正哈哈。当我深入了解入门指南时，我发现他们正在使用 Kubernetes 和 Terraform。伟大的选择！😂)

机器人模拟器是一组模拟机器人的集合。所以这是对环境列表的一个很好的补充(尽管有 MuJoCo 的许可条款)。

RL 框架需要大量的哄骗。这是 apt-get 和 conda 安装的另一种组合。

哦哇。我刚刚注意到他们禁用了 Github 问题跟踪器。并且有一个明确的版权声明属于每个作者。好吧，这甚至都不是开源的。

但是机器人是麻省理工许可的？

很奇怪。由于缺少问题和 werid 许可，此处停止。

### [RLgraph](https://github.com/rlgraph/rlgraph)

![](img/68da0b982a3d9e839a8d454f2b25794b.png)![](img/c50dc20de248c63ffca111972da0ebcf.png)![](img/87e539de061303ef177091f76e383696.png)![](img/da8cb3f45e9ad405ad6ff44467070d5f.png)

所以让我们先说 RLgraph 有大量的提交。他们以每年 4000 次提交的速度运行。相比之下，OpenAI 健身房只有 221 英镑。有人需要告诉这五个人去度假。而且才一岁。我只能想象它被全职使用。

但无论如何？像其他框架一样，他们关注可伸缩性。但有趣的是，它们直接映射到 Tensorflow 和 Pytorch。他们没有使用 Keras。所以这本身肯定是一个巨大的挑战。看起来他们使用了[射线项目](#rllib-https-ray-readthedocs-io-en-latest-rllib-html-via-ray-project-https-github-com-ray-project-ray)来分配工作，就像 [SLM-Lab](http://localhost:1313/a-comparison-of-reinforcement-learning-frameworks/#slm-lab-https-github-com-kengz-slm-lab) 一样。

但是万岁！他们有一个 pip 安装程序。代理的配置是通过 JSON 控制的。但仅仅是配置。不是建筑。

我刚刚读到作者[也在 Tensorforce](https://rlgraph.github.io/rlgraph/2019/01/04/introducing-rlgraph.html) 上工作，这解释了我一直感觉到的一些 de ja voux。我喜欢我在 Tensorforce 中的抱怨，关于底层 DL 框架如何经常泄漏到 RL 实现代码中，已经在 RLgraph 中得到解决。我觉得他们一直在听我对我无聊的妻子咆哮。

> 从逻辑组合中分离张量空间使我们能够重用组件，而不必再次手动处理不兼容的形状。请注意，上面的代码不包含任何特定于框架的概念，而只定义了一组空间的输入数据流。

只是想要我一直想要的。这是通过[输入和输出的抽象](https://rlgraph.readthedocs.io/en/latest/spaces.html)实现的。除此之外，API 是熟悉的。一个 [`Environment`](https://rlgraph.readthedocs.io/en/latest/environments.html) 和一个 [`Agent`](https://github.com/rlgraph/rlgraph/blob/master/rlgraph/agents/agent.py#L42) 。有一个非常酷的 [`Component`](https://rlgraph.readthedocs.io/en/latest/components.html) 类，它抽象了 DL 构件。

然而，这里缺少一些抽象。没有政策抽象。没有探索抽象。基本上所有好的抽象都来自蔻驰的 Nervana 系统公司。

但我还是很感动。

#### 入门指南

我稍微修改了一下 cartpole 入门示例，使用 SingleThreadedWorker 并在环境上启用渲染以获得视频输出。除此之外，一切看起来都很熟悉。

```py
import numpy as np
from rlgraph.agents import DQNAgent
from rlgraph.environments import OpenAIGymEnv
from rlgraph.execution import SingleThreadedWorker

environment = OpenAIGymEnv('CartPole-v0', monitor=".", monitor_video=1, visualize=True)

# Create from .json file or dict, see agent API for all
# possible configuration parameters.
agent = DQNAgent.from_file(
  "configs/dqn_cartpole.json",
  state_space=environment.state_space,
  action_space=environment.action_space
)

episode_returns = []

def episode_finished_callback(episode_return, duration, timesteps, **kwargs):
  episode_returns.append(episode_return)
  if len(episode_returns) % 10 == 0:
    print("Episode {} finished: reward={:.2f}, average reward={:.2f}.".format(
      len(episode_returns), episode_return, np.mean(episode_returns[-10:])
    ))

worker = SingleThreadedWorker(env_spec=lambda: environment, agent=agent, render=True, worker_executes_preprocessing=False,
                              episode_finish_callback=episode_finished_callback)
print("Starting workload, this will take some time for the agents to build.")

# Use exploration is true for training, false for evaluation.
worker.execute_timesteps(1000, use_exploration=True) 
```

[https://winder.ai/a-comparison-of-reinforcement-learning-frameworks-dopamine-rllib-keras-rl-coach-trfl-tensorforce-coach-and-more/rlgraph.mp4](https://winder.ai/a-comparison-of-reinforcement-learning-frameworks-dopamine-rllib-keras-rl-coach-trfl-tensorforce-coach-and-more/rlgraph.mp4)

### [简单 RL](https://github.com/david-abel/simple_rl)

![](img/5e1569f6846f80691df8f23070bc8a8c.png)![](img/241d3fbc6e5fa62d6881817900b7c66f.png)![](img/babe2f42d22f884d1b03ea8810e57e0a.png)![](img/8ca8bce5011d086d7998aa7cb0019bff.png)

最后，简单 _rl。所有其他框架都声明它们的目标是性能/可伸缩性或模块化或可重复性。没有一个是简单的。这就是 simple_rl 介入的地方。从头开始建造，尽可能简单。它只有两个依赖项，`numpy`和`matplotlib`。而且这只是在你想画出结果的时候。基本上它只是`numpy`。它有 [pip 安装程序](https://github.com/david-abel/simple_rl#installation)。[文档是不存在的](https://david-abel.github.io/simple_rl/docs/index.html)但是没关系，谁需要文档？；-)

它呈现了一个熟悉的抽象集合:一个 [`agent`](https://github.com/david-abel/simple_rl/blob/master/simple_rl/agents/AgentClass.py) ，一个 [`experiment`](https://github.com/david-abel/simple_rl/blob/master/simple_rl/experiments/ExperimentClass.py) ，一个被称为 [`mdp`](https://github.com/david-abel/simple_rl/blob/master/simple_rl/mdp/MDPClass.py) 的环境。该框架还抽象了模型的其他部分，如动作、特征、状态。以及实现下一步行动策略的规划类。它仍然是非常模块化的，但是一些命名约定应该被改变以匹配其他框架(标准化)。

所以很明显，“简单”并不一定意味着容易理解。一般来说，越抽象越难理解。简单来说就是“易用性”。我认为那是一种耻辱。我真的希望在理解方面简单一些。但看起来它的目标是与一些更复杂的框架竞争；【PyTorch 的深度 RL 支持正在开发中。

对于非常简单、可理解的 RL 框架，框架市场仍然存在缺口。我也不确定为什么这个框架和其他框架相比星星这么少。大概是因为它不像许多其他框架那样依赖于其他 DL 框架的流行。

#### 入门指南

本来应该很简单。但是在代码深处，有几行代码强制`Matplotlib`使用`TkAgg`后端。我试图让`TkAgg`在笔记本上工作，但是做不到。它是为图形桌面使用而设计的，所以你可以想象它并不简单。我在这里制造了一个[问题](https://github.com/david-abel/simple_rl/issues/40)。这应该是一个简单的修复。

如果/当它起作用时，应该像下面这样简单:
