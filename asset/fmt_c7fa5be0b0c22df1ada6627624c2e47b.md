
让我们假设我们必须对我们的环境进行以下更改：

1. 我们必须将像素观测值归一化`255`。
2. 我们必须在`0`和`1`之间削减奖励。
3. 我们必须防止滑块向左移动（动作`3`）。

```py
import random 

class ObservationWrapper(gym.ObservationWrapper):
    def __init__(self, env):
        super().__init__(env)

    def observation(self, obs):
        # Normalise observation by 255
        return obs / 255.0

class RewardWrapper(gym.RewardWrapper):
    def __init__(self, env):
        super().__init__(env)

    def reward(self, reward):
        # Clip reward between 0 to 1
        return np.clip(reward, 0, 1)

class ActionWrapper(gym.ActionWrapper):
    def __init__(self, env):
        super().__init__(env)

    def action(self, action):
        if action == 3:
            return random.choice([0,1,2])
        else:
            return action 
```

现在，我们在一行代码中将所有这些包装器应用到我们的环境中，以获得修改后的环境。然后，我们验证所有预期的更改都已应用到环境中。

```py
env = gym.make("BreakoutNoFrameskip-v4")
wrapped_env = ObservationWrapper(RewardWrapper(ActionWrapper(env)))

obs = wrapped_env.reset()

for step in range(500):
    action = wrapped_env.action_space.sample()
    obs, reward, done, info = wrapped_env.step(action)

    # Raise a flag if values have not been vectorised properly
    if (obs > 1.0).any() or (obs < 0.0).any():
        print("Max and min value of observations out of range")

    # Raise a flag if reward has not been clipped.
    if reward < 0.0 or reward > 1.0:
        assert False, "Reward out of bounds"

    # Check the rendering if the slider moves to the left.
    wrapped_env.render()

    time.sleep(0.001)

wrapped_env.close()

print("All checks passed")
```

```py
OUTPUT: All checks passed
```

如果您想在应用包装器后恢复原来的`Env`，您可以使用`Env`类的`unwrapped`属性。虽然`Wrapper`类可能看起来像是`Env`的子类，但它确实维护了一个应用于基类`Env`的包装器列表。

```py
print("Wrapped Env:", wrapped_env)
print("Unwrapped Env", wrapped_env.unwrapped)
print("Getting the meaning of actions", wrapped_env.unwrapped.get_action_meanings())
```

```py
OUTPUT:
Wrapped Env :<ObservationWrapper<RewardWrapper<ActionWrapper<TimeLimit<AtariEnv<BreakoutNoFrameskip-v4>>>>>>
Unwrapped Env <AtariEnv<BreakoutNoFrameskip-v4>>
Getting the mean of actions ['NOOP', 'FIRE', 'RIGHT', 'LEFT']
```

# 矢量化环境

许多深度 RL 算法（如异步 Actor Critic 方法）使用并行线程，其中每个线程运行环境的一个实例，以加快训练过程并提高效率。

现在我们将使用另一个库，也是由 OpenAI 开发的，名为`baselines`。这个库为我们提供了许多标准深度 RL 算法的高性能实现，以便与任何新算法进行比较。除了这些实现，`baselines`还为我们提供了许多其他功能，使我们能够按照 OpenAI 实验中使用的方式来准备我们的环境。

其中一个特性包括包装器，它允许您使用一个函数调用并行运行多个环境。在开始之前，我们首先通过在终端中运行以下命令来安装基线。

```py
!git clone https://github.com/openai/baselines
!cd baselines
!pip install . 
```

您可能需要重新启动 Jupyter 笔记本，以使已安装的软件包可用。

这里感兴趣的包装器称为`SubProcEnv`，它将以异步方式运行所有环境。我们首先创建一个返回我们正在运行的环境的函数调用列表。在代码中，我使用了一个`lambda`函数来创建一个返回体育馆环境的匿名函数。

```py
# get the neccasary stuff 
import gym
from baselines.common.vec_env.subproc_vec_env import SubprocVecEnv

# list of envs 
num_envs = 3
envs = [lambda: gym.make("BreakoutNoFrameskip-v4") for i in range(num_envs)]

# Vec Env 
envs = SubprocVecEnv(envs)
```

这个`envs`现在作为一个单一的环境，在这里我们可以调用`reset`和`step`函数。然而，这些函数现在返回一组观察/动作，而不是单个观察/动作。

```py
# Get initial state
init_obs = envs.reset()

# We get a list of observations corresponding to parallel environments 
print("Number of Envs:", len(init_obs))

# Check out of the obs 
one_obs = init_obs[0]
print("Shape of one Env:", one_obs.shape)

# prepare a list of actions and apply them to environment 
actions = [0, 1, 2]
obs = envs.step(actions)
```

```py
OUTPUT:
Number of Envs: 3
Shape of one Env: (210, 160, 3)
```

在矢量化的`envs`上调用`render`函数以平铺方式显示游戏的屏幕截图。

```py
# render the envs
import time 

# list of envs 
num_envs = 3
envs = [lambda: gym.make("BreakoutNoFrameskip-v4") for i in range(num_envs)]

# Vec Env 
envs = SubprocVecEnv(envs)

init_obs = envs.reset()

for i in range(1000):
    actions = [envs.action_space.sample() for i in range(num_envs)]
    envs.step(actions)
    envs.render()
    time.sleep(0.001)

envs.close() 
```

下面的屏幕显示出来。

![](img/701c1a5ba0dbd78ccf5117a47afac64e.png)

`render` for the `SubProcEnv` environment.

你可以在这里找到更多关于矢量化环境的信息。

## 结论

第 1 部分到此为止。考虑到我们在这一部分所涉及的内容，你应该能够在 OpenAI Gym 提供的环境中开始训练你的强化学习代理。但是，如果您想要培训代理的环境在任何地方都不可用，该怎么办？如果是这样的话，你很幸运，原因有几个！

首先，OpenAI Gym 为您提供了实现自定义环境的灵活性。第二，这正是本系列的第二部分要做的事情。在那之前，享受使用开放式人工智能健身房探索强化学习的进取世界吧！别忘了查看完整代码，并从 [ML Showcase](https://ml-showcase.paperspace.com/projects/reinforcement-learning) 中免费运行。

## 进一步阅读

1. [打开 AI 健身房文档](https://gym.openai.com/docs/)
2. [基线 GitHub 页面](https://github.com/openai/baselines)
