
以下代码展示了如何使用函数`evaluate_action_monte_carlo()`。它评估确定性策略`policy`，该策略在点数 < 20 时要牌，否则停牌。函数`evaluate_action_monte_carlo()`返回动作价值估计`q`。然后我们使用动作价值估计`q`获得状态价值估计`v`。

```python
policy = np.zeros((22, 11, 2, 2))
policy[20:, :, :, 0] = 1  # stand when >=20
```

```python
policy[:20, :, :, 1] = 1  # 当点数<20时选择要牌
```

```python
q = evaluate_action_monte_carlo(env, policy)  # 动作价值
```

```python
v = (q * policy).sum(axis=-1)  # 状态价值
```

现在我们尝试可视化价值估计。由于`q`是一个4维的`np.array`，而`v`是一个3维的`np.array`，因此`v`比`q`更容易可视化。代码4.3展示了一个`plot()`函数，用于可视化一个可以通过状态索引的3维数组。该函数包含两个子图。左侧子图对应状态最后一个分量为0的情况，右侧子图对应状态最后一个分量为1的情况。对于每个子图，X轴是玩家的总点数，Y轴是庄家的明牌。请注意，我们只显示玩家总点数从12到21的范围，因为这个范围是我们最感兴趣的。如果玩家总点数≤11，玩家总是可以通过再要一张牌来获得更大的总点数，而不用担心爆牌。因此，当玩家总点数≤11时，玩家总是会选择要牌。所以，我们更关心的是玩家总点数在12到21之间的策略。

## 代码4.3 可视化一个可以通过状态索引的3维`np.array`。

`Blackjack-v1_MonteCarlo_demo.ipynb`

```python
def plot(data):
    fig, axes = plt.subplots(1, 2, figsize=(9, 4))
    titles = ['without ace', 'with ace']
    have_aces = [0, 1]
    extent = [12, 22, 1, 11]
    for title, have_ace, axis in zip(titles, have_aces, axes):
        dat = data[extent[0]:extent[1], extent[2]:extent[3], have_ace].T
        axis.imshow(dat, extent=extent, origin='lower')
        axis.set_xlabel('player sum')
        axis.set_ylabel('dealer showing')
        axis.set_title(title)
```

我们可以通过调用`plot()`函数并使用以下代码来绘制状态价值，结果如图4.3所示。由于环境的随机性，你自己的机器上生成的图形可能会有所不同。增加迭代次数可以减少这种差异。

```python
plot(v)
```

#### 4.3.3 在策略策略优化

本节考虑使用在策略蒙特卡洛更新来寻找最优价值和最优策略。

代码4.4展示了带有探索性开始的在策略蒙特卡洛算法。实现探索性开始需要改变初始状态分布，因此需要我们理解环境是如何实现的。环境`Blackjack-v1`的实现可以在以下位置找到：

```
https://github.com/openai/gym/blob/master/gym/envs/toy_text/blackjack.py
```

![](img/2fd8c6f6a8bc79409a29878da081a142_147_0.png)

**图4.3** 通过策略评估算法获得的状态价值估计。颜色越深表示价值越大。

阅读源代码后，我们知道玩家和庄家的牌分别存储在`env.player`和`env.dealer`中，两者都是由两个整数值组成的列表。我们可以通过改变这两个成员来改变初始状态。`for`循环内的前几行代码尝试改变初始状态分布。在上一节中，我们已经知道我们更关心玩家总点数在12到21之间的情况。因此，对于探索性开始，我们只覆盖这个范围。使用生成的状态，我们可以计算玩家的牌和庄家明牌的概率。尽管同一个状态可能对应多种牌的组合，但选择任意一种组合都不会失去一般性，因为具有相同状态的不同组合具有相同的效果。计算出牌后，我们将牌分配给`env.player`和`env.dealer[0]`，覆盖初始状态。因此，回合可以从我们指定的状态开始。

**代码4.4** 带有探索性开始的在策略蒙特卡洛更新。

`Blackjack-v1_MonteCarlo_demo.ipynb`

```python
def monte_carlo_with_exploring_start(env, episode_num=500000):
    policy = np.zeros((22, 11, 2, 2))
    policy[:, :, :, 1] = 1.
    q = np.zeros_like(policy)  # 动作价值
    c = np.zeros_like(policy)  # 计数
    for _ in range(episode_num):
        # 随机选择初始状态
        state = (np.random.randint(12, 22), np.random.randint(1, 11),
                 np.random.randint(2))
        action = np.random.randint(2)
        # 进行一个回合
        env.reset()
        if state[2]:  # 有A
            env.unwrapped.player = [1, state[0] - 11]
        else:  # 没有A
            if state[0] == 21:
                env.unwrapped.player = [10, 9, 2]
            else:
                env.unwrapped.player = [10, state[0] - 10]
        env.unwrapped.dealer[0] = state[1]
        state_actions = []
        while True:
            state_actions.append((state, action))
            observation, reward, terminated, truncated, _ = env.step(action)
            if terminated or truncated:
                break  # 回合结束
            state = ob2state(observation)
            action = np.random.choice(env.action_space.n, p=policy[state])
        g = reward  # 回报
        for state, action in state_actions:
            c[state][action] += 1.
            q[state][action] += (g - q[state][action]) / c[state][action]
            a = q[state].argmax()
            policy[state] = 0.
            policy[state][a] = 1.
    return policy, q
```

以下代码使用`monte_carlo_with_exploring_start()`函数来获取最优策略估计和最优价值估计，并使用`plot()`函数将它们分别可视化为图4.4和图4.5。

```python
policy, q = monte_carlo_with_exploring_start(env)
v = q.max(axis=-1)
plot(policy.argmax(-1))
plot(v)
```

![](img/2fd8c6f6a8bc79409a29878da081a142_148_0.png)

**图4.4 最优策略估计。** 黑色表示要牌，白色表示停牌。

代码4.5实现了带有软策略的在策略蒙特卡洛更新，以寻找最优策略和最优价值。函数`monte_carlo_with_soft()`使用一个参数`epsilon`来指定$\varepsilon$-软策略中的$\varepsilon$。在初始化步骤，我们将策略初始化为$\pi(a|s) = 0.5$（$s \in \mathcal{S}$，$a \in \mathcal{A}$），以确保迭代前的策略是$\varepsilon$-软策略。

![](img/2fd8c6f6a8bc79409a29878da081a142_149_0.png)

**图4.5 最优状态价值估计。**

颜色越深表示价值越大。

## 代码4.5 带有软策略的蒙特卡洛更新。

`Blackjack-v1_MonteCarlo_demo.ipynb`

```python
def monte_carlo_with_soft(env, episode_num=500000, epsilon=0.1):
    policy = np.ones((22, 11, 2, 2)) * 0.5  # 软策略
    q = np.zeros_like(policy)  # 动作价值
    c = np.zeros_like(policy)  # 计数
    for _ in range(episode_num):
        # 进行一个回合
        state_actions = []
        observation, _ = env.reset()
        while True:
            state = ob2state(observation)
            action = np.random.choice(env.action_space.n, p=policy[state])
            state_actions.append((state, action))
            observation, reward, terminated, truncated, _ = env.step(action)
            if terminated or truncated:
                break  # 回合结束
        g = reward  # 回报
        for state, action in state_actions:
            c[state][action] += 1.
            q[state][action] += (g - q[state][action]) / c[state][action]
            # 软更新
            a = q[state].argmax()
            policy[state] = epsilon / 2.
            policy[state][a] += (1. - epsilon)
    return policy, q
```

以下代码使用`monte_carlo_with_soft()`函数来获取最优策略估计和最优价值估计，并将它们分别可视化为图4.4和图4.5。

```python
policy, q = monte_carlo_with_soft(env)
v = q.max(axis=-1)
plot(policy.argmax(-1))
plot(v)
```

#### 4.3.4 离策略策略评估

本节实现了基于重要性采样的离策略算法。代码4.6实现了离策略策略评估，用于估计动作价值。函数`evaluate_monte_carlo_importance_sample()`的参数不仅包括目标策略`policy`，还包括行为策略`behavior_policy`。在一个回合内，我们以逆序更新重要性采样比率，以使更新更高效。

## 代码4.6 基于重要性采样的策略评估。

`Blackjack-v1_MonteCarlo_demo.ipynb`

```python
def evaluate_monte_carlo_importance_sample(env, policy, behavior_policy,
    episode_num=500000):
    q = np.zeros_like(policy)  # 动作价值
    c = np.zeros_like(policy)  # 计数
    for _ in range(episode_num):
        # 使用行为策略进行回合
        state_actions = []
        observation, _ = env.reset()
        while True:
            state = ob2state(observation)
            action = np.random.choice(env.action_space.n,
                p=behavior_policy[state])
            state_actions.append((state, action))
            observation, reward, terminated, truncated, _ = env.step(action)
            if terminated or truncated:
                break  # 结束回合
        g = reward  # 回报
        rho = 1.  # 重要性采样比率
        for state, action in reversed(state_actions):
            c[state][action] += rho
            q[state][action] += (rho / c[state][action] * (g -
                q[state][action]))
            rho *= (policy[state][action] / behavior_policy[state][action])
            if rho == 0:
                break  # 提前停止
    return q
```

以下代码使用行为函数$\pi(a|s) = 0.5$（$s \in \mathcal{S}$，$a \in \mathcal{A}$）调用`evaluate_monte_carlo_importance_sample()`函数。结果与在策略算法的结果相同（图4.3）。

```python
policy = np.zeros((22, 11, 2, 2))
policy[20:, :, :, 0] = 1  # 当点数>=20时选择停牌
policy[:20, :, :, 1] = 1  # 当点数<20时选择要牌
behavior_policy = np.ones_like(policy) * 0.5
q = evaluate_monte_carlo_importance_sample(env, policy, behavior_policy)
v = (q * policy).sum(axis=-1)
```

#### 4.3.5 离策略策略优化

最后，让我们实现离策略蒙特卡洛更新来寻找最优策略。代码4.7展示了如何使用重要性采样来寻找最优策略。再次，软策略$\pi(a|s) = 0.5$（$s \in \mathcal{S}$，$a \in \mathcal{A}$）被用作行为策略。并且使用逆序来更有效地更新重要性采样比率。

## 代码 4.7 使用软策略的重要性采样策略优化。

`Blackjack-v1_MonteCarlo_demo.ipynb`
