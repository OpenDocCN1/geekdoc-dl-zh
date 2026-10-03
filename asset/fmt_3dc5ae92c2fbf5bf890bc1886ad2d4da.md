
| 编号 | 动作 | 英文名称 | 奖励 |
|------|------|----------|------|
| 1 | 向上移动 | North | -1 |
| 2 | 向右移动 | East | -1 |
| 3 | 向左移动 | West | -1 |
| 4 | 尝试接乘客 | Pickup | -1 或 -10 |
| 5 | 尝试放下乘客 | Dropoff | +20 或 -10 |

代码 5.1 使用 `gym.make()` 函数实例化环境，其中参数 `render_mode` 被指定为 `"ansi"`，这样 `env.render()` 将使用文本显示环境。然后，它使用 `env.decode()` 获取出租车、乘客和目的地的位置。最后，它使用 `env.render()` 获取表示地图的字符串，并使用 `print()` 函数可视化地图。

### 代码 5.1 初始化并可视化任务

`Taxi-v3_SARSA_demo.ipynb`

```python
import gym
env = gym.make('Taxi-v3', render_mode="ansi")
state, _ = env.reset()
taxirow, taxicol, passloc, destidx = env.unwrapped.decode(state)
logging.info('location of taxi = %s', (taxirow, taxicol))
logging.info('location of passager = %s', env.unwrapped.locs[passloc])
logging.info('location of destination = %s', env.unwrapped.locs[destidx])
print(env.render())
```

现在我们已经知道如何使用这个环境了。

## 5.5.2 On-Policy TD

本节使用 SARSA 算法和期望 SARSA 算法来寻找最优策略。

代码 5.2 中的 `SARSAgent` 类实现了 SARSA 算法。在回合开始时，我们将调用智能体对象 `agent` 的成员函数 `reset()`。`agent.reset()` 有一个参数 `mode`，表示接下来的回合是用于训练还是测试。如果接下来的回合用于训练，则参数设置为 `"train"`。如果接下来的回合用于测试，则参数设置为 `"test"`。智能体在训练回合和测试回合中的行为不同。智能体在训练期间需要更新价值估计或最优策略估计，但在测试期间不需要。智能体在训练期间需要在探索和利用之间进行权衡，但在测试期间只是简单地利用。每次我们调用 `env.step()`，都可以获得一个观察、一个奖励以及一个指示回合是否结束的标志。所有这些信息都将传递给 `agent.step()`。`agent.step()` 的逻辑有两个组成部分：决策和学习，这也是智能体的两个角色。在决策部分，智能体首先检查是否需要考虑探索。如果当前回合用于训练，智能体可以使用 ε-贪心策略进行探索。如果当前回合用于测试，智能体将不会探索。如果智能体使用 ε-贪心策略，它首先在 0 和 1 之间均匀地抽取一个随机数。如果这个随机数小于 ε，智能体通过选择一个随机动作进行探索。否则，智能体通过选择一个最大化动作价值估计的动作进行利用。接下来，智能体进行学习。在核心学习逻辑之前，它首先将观察、奖励、回合结束标志和动作保存到轨迹中。保存它们的原因是，学习过程不仅需要最近的观察、奖励、标志和动作，还需要之前的观察等等。例如，在 SARSA 算法中，每次更新涉及连续两个步骤的状态-动作对。因此，我们需要在训练期间保存轨迹。SARSA 算法可以在收集到两个步骤后更新动作价值估计。成员函数 `learn()` 实现了学习的核心逻辑。它首先从轨迹中获取合适的值，然后计算 TD 回报，并更新动作价值估计。

### 代码 5.2 SARSA 智能体

`Taxi-v3_SARSA_demo.ipynb`

```python
class SARSAgent:
    def __init__(self, env):
        self.gamma = 0.9
        self.learning_rate = 0.2
        self.epsilon = 0.01
        self.action_n = env.action_space.n
        self.q = np.zeros((env.observation_space.n, env.action_space.n))

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []

    def step(self, observation, reward, terminated):
        if self.mode == 'train' and np.random.uniform() < self.epsilon:
            action = np.random.randint(self.action_n)
        else:
            action = self.q[observation].argmax()
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                self.learn()
        return action

    def close(self):
        pass

    def learn(self):
        state, _, _, action, next_state, reward, terminated, next_action = \
            self.trajectory[-8:]
        target = reward + self.gamma * \
            self.q[next_state, next_action] * (1. - terminated)
        td_error = target - self.q[state, action]
        self.q[state, action] += self.learning_rate * td_error

agent = SARSAgent(env)
```

代码 5.3 显示了训练 SARSA 智能体的代码。它重复调用第 1.6.3 节代码 1.3 中的 `play_episode()` 函数与环境交互。代码 5.3 以以下方式控制训练的结束：如果最近 200 个回合的平均回合奖励超过奖励阈值，则结束训练。这里的回合数和阈值可以根据不同的环境和智能体进行调整。

### 代码 5.3 训练智能体

`Taxi-v3_SARSA_demo.ipynb`

```python
episode_rewards = []
for episode in itertools.count():
    episode_reward, elapsed_steps = play_episode(env, agent, seed=episode,
        mode='train')
    episode_rewards.append(episode_reward)
    logging.info('train episode %d: reward = %.2f, steps = %d',
        episode, episode_reward, elapsed_steps)
    if np.mean(episode_rewards[-200:]) > env.spec.reward_threshold:
        break
plt.plot(episode_rewards)
```

第 1.6.3 节中的代码 1.4 测试训练好的智能体。它计算 100 个连续回合的平均回合奖励。如果平均回合奖励超过阈值（对于任务 `Taxi-v3` 是 8），则智能体解决了该任务。

我们可以使用以下代码来显示最优动作价值估计：

```python
pd.DataFrame(agent.q)
```

我们可以使用以下代码来显示最优策略估计：

```python
policy = np.eye(agent.action_n)[agent.q.argmax(axis=-1)]
pd.DataFrame(policy)
```

接下来，我们考虑期望 SARSA 算法。代码 5.4 中的 `ExpectedSARSAAgent` 类实现了期望 SARSA 智能体。这个类与代码 5.3 中的 `SARSAAgent` 类的唯一区别在于 `learn()` 函数。

### 代码 5.4 期望 SARSA 智能体

`Taxi-v3_ExpectedSARSA.ipynb`

```python
class ExpectedSARSAAgent:
    def __init__(self, env):
        self.gamma = 0.99
        self.learning_rate = 0.2
        self.epsilon = 0.01
        self.action_n = env.action_space.n
        self.q = np.zeros((env.observation_space.n, env.action_space.n))

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []

    def step(self, observation, reward, terminated):
        if self.mode == 'train' and np.random.uniform() < self.epsilon:
            action = np.random.randint(self.action_n)
        else:
            action = self.q[observation].argmax()
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                self.learn()
        return action

    def close(self):
        pass

    def learn(self):
        state, _, _, action, next_state, reward, terminated, _ = \
                self.trajectory[-8:]
        v = (self.q[next_state].mean() * self.epsilon + \
                self.q[next_state].max() * (1. - self.epsilon))
        target = reward + self.gamma * v * (1. - terminated)
        td_error = target - self.q[state, action]
        self.q[state, action] += self.learning_rate * td_error

agent = ExpectedSARSAAgent(env)
```

## 5.5.3 离策略时序差分

本节实现 Q 学习算法和双重 Q 学习算法。首先，让我们考虑 Q 学习算法（如代码 5.5 所示）。`QLearningAgent` 类与 `ExpectedSARSAgent` 类的区别在于 `learn()` 中的自举逻辑。该智能体仍然使用代码 5.3 进行训练，并使用代码 1.4 进行测试。

### 代码 5.5 Q 学习智能体

`Taxi-v3_QLearning.ipynb`

```python
class QLearningAgent:
    def __init__(self, env):
        self.gamma = 0.99
        self.learning_rate = 0.2
        self.epsilon = 0.01
        self.action_n = env.action_space.n
        self.q = np.zeros((env.observation_space.n, env.action_space.n))

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []

    def step(self, observation, reward, terminated):
        if self.mode == 'train' and np.random.uniform() < self.epsilon:
            action = np.random.randint(self.action_n)
        else:
            action = self.q[observation].argmax()
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                self.learn()
        return action

    def close(self):
        pass

    def learn(self):
        state, _, _, action, next_state, reward, terminated, _ = \
            self.trajectory[-8:]

        v = reward + self.gamma * self.q[next_state].max() * (1. - terminated)
        target = reward + self.gamma * v * (1. - terminated)
        td_error = target - self.q[state, action]
        self.q[state, action] += self.learning_rate * td_error

agent = QLearningAgent(env)
```

代码 5.6 中的 `DoubleQLearningAgent` 类实现了双重 Q 学习智能体。由于双重 Q 学习涉及两组动作价值估计，`DoubleQLearningAgent` 类与 `QLearningAgent` 类具有不同的构造函数和 `learn()` 函数。在学习过程中，双重 Q 学习智能体以 0.5 的概率交换两个动作价值估计。该智能体仍然分别由代码 5.3 和 1.4 进行训练和测试。由于在此任务中最大化偏差不显著，双重 Q 学习相比普通 Q 学习算法没有显示出优势。

### 代码 5.6 双重 Q 学习智能体

`Taxi-v3_DoubleQLearning.ipynb`
