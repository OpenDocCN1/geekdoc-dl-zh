
$$\text{s.t.} \quad v(s) - \gamma \sum_{s' \in \mathcal{S}} p(s'|s, a) v(s') \geq r(s, a), \quad s \in \mathcal{S}, a \in \mathcal{A}(s),$$

其中 $c(s) > 0$ ($s \in \mathcal{S}$)。例如，我们可以设 $c(s) = 1$ ($s \in \mathcal{S}$)。这是**线性规划（LP）**方法最常见的形式。

人们倾向于使用决策变量为状态值的原始规划，而不是决策变量为状态-动作分布的对偶规划。原因如下：首先，最优值是唯一的，但最优策略可能不唯一。其次，我们可以进一步改变原始规划，使其不依赖于初始状态分布，而对偶规划总是需要初始状态分布的知识。

接下来，让我们回顾一个使用线性规划寻找最优值的例子。这个例子将不使用初始状态分布。

*例2.19（饥饿与饱足）* 考虑表2.2中的动态，折扣因子 $\gamma = \frac{4}{5}$。将表2.3和表2.4代入线性规划，并设 $c(s) = 1$ ($s \in \mathcal{S}$)，我们得到

$$\begin{aligned}

\min_{v(\text{hungry}), v(\text{full})} \quad & v(\text{hungry}) + v(\text{full}) \\

\text{s.t.} \quad & v(\text{hungry}) - \frac{4}{5} \left( 1 v(\text{hungry}) + 0 v(\text{full}) \right) \geq -2 \\

& v(\text{hungry}) - \frac{4}{5} \left( \frac{1}{3} v(\text{hungry}) + \frac{2}{3} v(\text{full}) \right) \geq -\frac{1}{3} \\

& v(\text{full}) - \frac{4}{5} \left( \frac{3}{4} v(\text{hungry}) + \frac{1}{4} v(\text{full}) \right) \geq -1 \\

& v(\text{full}) - \frac{4}{5} \left( 0 v(\text{hungry}) + 1 v(\text{full}) \right) \geq +1.

\end{aligned}$$

求解这个线性规划将得到表2.18中的最优状态值。然后我们可以进一步得到表2.19中的最优动作值。

不幸的是，直接应用线性规划寻找最优值可能会遇到以下困难：

- 可能难以获得线性规划的所有参数。获取所有参数需要对动态有完整的理解，这对于现实世界的任务来说可能是不可能的，因为现实世界的任务通常过于复杂，无法精确建模。

- 求解线性规划具有高度复杂性。原始规划有 $|\mathcal{S}|$ 个决策变量和 $|\mathcal{S}||\mathcal{A}|$ 个约束。现实世界的问题通常具有非常大的状态空间，甚至是无限的状态空间，状态空间和动作空间的组合可能更大。在这些情况下，求解这些线性规划在计算上可能是不可行的。因此，人们可能会考虑一些间接方法来寻找最优值，甚至是次优值。

#### 2.4.5 使用最优值寻找最优策略

前面的章节涵盖了最优值的性质以及如何寻找最优值。我们可以从最优策略中找到最优值，反之亦然。我们将学习如何从最优值中找到最优策略。

一个动态可能存在多个最优策略。然而，最优值是唯一的。因此，所有最优策略共享相同的最优值。因此，选择任意一个最优策略是不失一般性的。选择最优策略的一种方法是以下列方式构造一个确定性策略：

$$\pi_*(s) = \arg \max_{a \in \mathcal{A}} q_*(s, a), \quad s \in \mathcal{S}.$$

这里，如果多个不同的动作 $a$ 能达到 $q_*(s, a)$ 的最大值，我们可以选择其中任何一个。

*例2.20（饥饿与饱足）* 对于表2.2中的动态，我们已经找到了如表2.19所示的最优动作值。由于 $q_*(hungry, ignore) < q_*(hungry, feed)$ 且 $q_*(full, ignore) < q_*(full, feed)$，最优策略是 $\pi_*(hungry) = \pi_*(full) = feed$。

上一节告诉我们，最优值仅依赖于环境的动态，而不依赖于初始状态分布。本节告诉我们，最优策略（如果存在）可以从最优值中确定。因此，最优策略（如果存在）仅依赖于环境的动态，而不依赖于初始状态分布。

### 2.5 案例研究：悬崖行走

本节考虑任务`CliffWalking-v0`：如图2.8所示，有一个 $4 \times 12$ 的网格。开始时，智能体位于左下角（图2.8中的状态36）。在每一步中，智能体可以向右、上、左、下四个方向之一移动一步。每次移动将获得 $-1$ 的奖励。此外，移动有以下约束：

- 智能体不能移出网格。如果智能体试图移出网格，它将被保持在原位。然而，这次尝试仍然会获得 $-1$ 的奖励。

- 如果智能体移动到底部行的状态37–46（可视为悬崖），智能体将被放回起始状态（状态36）并获得 $-100$ 的奖励。

![](img/2fd8c6f6a8bc79409a29878da081a142_91_0.png)

**图2.8** 任务`CliffWalking-v0`的网格。状态36是起点。状态37–46是悬崖。状态47是目标。

显然，这个环境的最优策略是：在起始状态向上移动，然后一直向右移动到最右列，在那里智能体应该向下移动。平均回合奖励为 $-13$。

#### 2.5.1 使用环境

本节涵盖环境的使用。事实上，本节的大部分内容已在第1.6节中涵盖，因此读者应该能够独立完成。例如，你能尝试探索观察空间、动作空间是什么，并实现具有最优策略的智能体吗？

代码2.1导入此环境并检查其信息。

### 代码2.1 导入环境`CliffWalking-v0`并检查其信息。

`CliffWalking-v0_Bellman_demo.ipynb`

```python
import gym
import inspect
env = gym.make('CliffWalking-v0')
for key in vars(env):
    logging.info('%s: %s', key, vars(env)[key])
logging.info('type = %s', inspect.getmro(type(env)))
```

此MDP中的状态是状态空间 $\mathcal{S} = \{0, 1, \dots, 46\}$ 中的一个整数值，表示智能体在图2.8中的位置。包括终止状态的状态空间是 $\mathcal{S}^+ = \{0, 1, \dots, 46, 47\}$。动作是动作空间 $\mathcal{A} = \{0, 1, 2, 3\}$ 中的一个整数值。动作0表示向上移动。动作1表示向右移动。动作2表示向下移动。动作3表示向左移动。奖励空间是 $\{-1, -100\}$。当智能体到达悬崖时，奖励为 $-100$，否则为 $-1$。

环境的动态保存在`env.P`中。我们可以使用以下代码检查与状态-动作对相关的动态（例如，状态14，向下移动）：

```python
logging.info('P[14] = %s', env.P[14])
logging.info('P[14][2] = %s', env.P[14][2])
env.P[14][2]
```

它是一个元组，其中每个元素由转移概率 $p(s', r|s, a)$、下一个状态 $s'$、奖励 $r$ 和回合结束指示符 $1_{[s'=s_{\text{end}}]}$ 组成。例如，`env.P[14][2]`是单个元组的列表：$[(1.0, 26, -1, \text{False})]$，意味着

$p(s_{26}, -1|s_{14}, a_2) = 1$。

#### 2.5.2 策略评估

本节考虑策略评估。我们使用贝尔曼期望方程来求解给定策略的状态值和动作值。使用状态值来备份状态值的贝尔曼方程是：$v_{\pi}(s) = \sum_{a \in \mathcal{A}} \pi(a|s) \sum_{s' \in \mathcal{S}^+, r \in \mathcal{R}} p(s', r|s, a) [r + \gamma v_{\pi}(s')], \quad s \in \mathcal{S}$.

这是一个线性方程组，其标准形式为

$v_{\pi}(s) - \gamma \sum_{a \in \mathcal{A}} \pi(a|s) \sum_{s' \in \mathcal{S}^+, r \in \mathcal{R}} p(s', r|s, a) v_{\pi}(s') = \sum_{a \in \mathcal{A}} \pi(a|s) \sum_{s' \in \mathcal{S}^+, r \in \mathcal{R}} r p(s', r|s, a), \quad s \in \mathcal{S}$.

我们可以求解这个标准形式的线性方程组，从而得到状态值。得到状态值后，我们可以利用以下关系来求得动作值。

$q_{\pi}(s, a) = \sum_{s' \in \mathcal{S}^+, r \in \mathcal{R}} p(s', r|s, a) [r + \gamma v_{\pi}(s')], \quad s \in \mathcal{S}, a \in \mathcal{A}$.

代码 2.2 中的函数 `evaluate_bellman()` 实现了上述功能，包括使用函数 `np.linalg.solve()` 求解线性方程组以找到状态值，以及基于状态值找到动作值。

## 代码 2.2 使用贝尔曼期望方程求解状态值和动作值。

`CliffWalking-v0_Bellman_demo.ipynb`

```python
def evaluate_bellman(env, policy, gamma=1., verbose=True):
    if verbose:
        logging.info('policy = %s', policy)
    a, b = np.eye(env.nS), np.zeros((env.nS))
    for state in range(env.nS - 1):
        for action in range(env.nA):
            pi = policy[state][action]
            for p, next_state, reward, terminated in env.P[state][action]:
                a[state, next_state] -= (pi * gamma * p)
                b[state] += (pi * reward * p)
    v = np.linalg.solve(a, b)
    q = np.zeros((env.nS, env.nA))
    for state in range(env.nS - 1):
        for action in range(env.nA):
            for p, next_state, reward, terminated in env.P[state][action]:
                q[state][action] += ((reward + gamma * v[next_state]) * p)
    if verbose:
        logging.info('state values = %s', v)
        logging.info('action values = %s', q)
    return v, q
```

然后我们调用函数 `evaluate_bellman()` 来评估一个策略。在此之前，我们需要定义一个策略。例如，我们可以使用以下代码行来定义一个随机选择动作的策略：

```python
policy = np.ones((env.nS, env.nA)) / env.nA
```

或者我们可以使用以下几行代码来定义最优策略：

```python
actions = np.ones(env.nS, dtype=int)
actions[36] = 0
actions[11::12] = 2
policy = np.eye(env.nA)[actions]
```

或者我们可以使用以下几行代码来随机生成一个策略：

```python
policy = np.random.uniform(size=(env.nS, env.nA))
policy = policy / np.sum(policy, axis=1, keepdims=True)
```

指定策略后，我们使用以下代码来评估指定的策略：

```python
state_values, action_values = evaluate_bellman(env, policy)
```

#### 2.5.3 求解最优值

本节将使用线性规划方法来求解任务的最优值和最优策略。

原始规划问题可以写为：

> $$\min_{v(s):s \in S} \sum_{s \in S} v(s)$$

> $$\text{s.t.} \quad v(s) - \gamma \sum_{s' \in S^*, r \in R} p(s', r | s, a) v(s') \geq \sum_{s' \in S^*, r \in R} r p(s', r | s, a), \quad s \in S, a \in A$$

其中，目标函数中的系数 $c(s)$ ($s \in S$) 固定为 1。你也可以选择其他正数。

代码 2.3 使用函数 `scipy.optimize.linprog()` 来求解线性规划。该函数的第 0 个参数是目标函数的系数。我们这里选择 1。第 1 个和第 2 个参数分别是 $\mathbf{A}$ 和 $\mathbf{b}$ 的值，其中 $\mathbf{A}$ 和 $\mathbf{b}$ 是约束条件 $\mathbf{A} \mathbf{x} \leq \mathbf{b}$ 形式中的系数。这些值在函数 `optimal_bellman()` 的开头计算得出。此外，函数 `scipy.optimize.linprog()` 有一个必需的关键字参数 `bounds`，它表示每个决策变量的边界。在我们的线性规划中，决策变量没有边界，但我们仍然需要填写它。另外，该函数有一个关键字参数 `method`，它表示优化方法。默认方法无法处理不等式约束，因此我们选择内点法，它能够处理不等式约束。

## 代码 2.3 使用线性规划方法求解最优值。

`CliffWalking-v0_Bellman_demo.ipynb`

```python
import scipy.optimize

def optimal_bellman(env, gamma=1., verbose=True):
    p = np.zeros((env.nS, env.nA, env.nS))
    r = np.zeros((env.nS, env.nA))
    for state in range(env.nS - 1):
        for action in range(env.nA):
            for prob, next_state, reward, terminated in env.P[state][action]:
                p[state, action, next_state] += prob
                r[state, action] += (reward * prob)
    c = np.ones(env.nS)
    a_ub = gamma * p.reshape(-1, env.nS) - \
           np.repeat(np.eye(env.nS), env.nA, axis=0)
    b_ub = -r.reshape(-1)
    a_eq = np.zeros((0, env.nS))
    b_eq = np.zeros(0)
    bounds = [(None, None),] * env.nS
    res = scipy.optimize.linprog(c, a_ub, b_ub, bounds=bounds,
                                 method='interior-point')
    v = res.x
    q = r + gamma * np.dot(p, v)
    if verbose:
        logging.info('optimal state values = %s', v)
        logging.info('optimal action values = %s', q)
    return v, q
```

#### 2.5.4 求解最优策略

本节将使用上一节找到的最优值来寻找最优策略。

代码 2.4 提供了从最优动作值中寻找最优策略的代码。它对最优动作值应用 `argmax()` 函数，从而得到一个最优的确定性策略。

## 代码 2.4 从最优动作值中寻找最优确定性策略。

`CliffWalking-v0_Bellman_demo.ipynb`

```python
optimal_actions = optimal_action_values.argmax(axis=1)
logging.info('optimal policy = %s', optimal_actions)
```

### 2.6 总结

- 在马尔可夫决策过程（MDP）中，$\mathcal{S}$ 是状态空间。$\mathcal{S}^+$ 是包含终止状态的状态空间。$\mathcal{A}$ 是动作空间。$\mathcal{R}$ 是奖励空间。
