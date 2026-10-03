
```python
class IQNAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99
        self.epsilon = 1.

        self.replayer = DQNReplayer(capacity=100000)

        self.sample_count = 8
        self.evaluate_net = Net(action_n=self.action_n,
                               sample_count=self.sample_count)
        self.target_net = copy.deepcopy(self.evaluate_net)
        self.optimizer = optim.Adam(self.evaluate_net.parameters(), lr=0.0001)
        self.loss = nn.SmoothL1Loss(reduction="none")

    def reset(self, mode=None):
        self.mode = mode
        if mode == 'train':
            self.trajectory = []

    def step(self, observation, reward, terminated):
        state_tensor = torch.as_tensor(observation,
                                       dtype=torch.float).unsqueeze(0)
        cumprod_tensor = torch.rand(1, self.sample_count, 1)
        q_component_tensor = self.evaluate_net(state_tensor, cumprod_tensor)
        q_tensor = q_component_tensor.mean(2)
        action_tensor = q_tensor.argmax(dim=1)
        actions = action_tensor.detach().numpy()
        action = actions[0]
        if self.mode == 'train':
            if np.random.rand() < self.epsilon:
                action = np.random.randint(0, self.action_n)

        self.trajectory += [observation, reward, terminated, action]
        if len(self.trajectory) >= 8:
            state, _, _, act, next_state, reward, terminated, _ = \
                    self.trajectory[-8:]
            self.replayer.store(state, act, reward, next_state, terminated)
        if self.replayer.count >= 1024 and self.replayer.count % 10 == 0:
            self.learn()
        return action

    def close(self):
        pass

    def update_net(self, target_net, evaluate_net, learning_rate=0.005):
        for target_param, evaluate_param in zip(
                target_net.parameters(), evaluate_net.parameters()):
            target_param.data.copy_(learning_rate * evaluate_param.data
                    + (1 - learning_rate) * target_param.data)

    def learn(self):
        # replay
        batch_size = 32
        states, actions, rewards, next_states, terminateds = \
                self.replayer.sample(batch_size)
        state_tensor = torch.as_tensor(states, dtype=torch.float)
        reward_tensor = torch.as_tensor(rewards, dtype=torch.float)
        terminated_tensor = torch.as_tensor(terminateds, dtype=torch.float)
        next_state_tensor = torch.as_tensor(next_states, dtype=torch.float)

        # calculate target
        next_cumprob_tensor = torch.rand(batch_size, self.sample_count, 1)
        next_q_component_tensor = self.evaluate_net(next_state_tensor,
                next_cumprob_tensor)
        next_q_tensor = next_q_component_tensor.mean(2)
        next_action_tensor = next_q_tensor.argmax(dim=1)
        next_actions = next_action_tensor.detach().numpy()
        next_cumprob_tensor = torch.rand(batch_size, self.sample_count, 1)
        all_next_q_quantile_tensor = self.target_net(next_state_tensor,
                next_cumprob_tensor)
        next_q_quantile_tensor = all_next_q_quantile_tensor[
                range(batch_size), next_actions, :]
        target_quantile_tensor = reward_tensor.reshape(batch_size, 1) \
                + self.gamma * next_q_quantile_tensor \
                * (1. - terminated_tensor).reshape(-1, 1)

        cumprob_tensor = torch.rand(batch_size, self.sample_count, 1)
        all_q_quantile_tensor = self.evaluate_net(state_tensor, cumprob_tensor)
        q_quantile_tensor = all_q_quantile_tensor[range(batch_size), actions,
                :]
        target_quantile_tensor = target_quantile_tensor.unsqueeze(1)
        q_quantile_tensor = q_quantile_tensor.unsqueeze(2)
        hubor_loss_tensor = self.loss(target_quantile_tensor,
                q_quantile_tensor)
        comparison_tensor = (target_quantile_tensor <
                q_quantile_tensor).detach().float()
        quantile_regression_tensor = (cumprob_tensor - comparison_tensor).abs()
        quantile_hubor_loss_tensor = (hubor_loss_tensor *
                quantile_regression_tensor).sum(-1).mean(1)
        loss_tensor = quantile_hubor_loss_tensor.mean()
        self.optimizer.zero_grad()
        loss_tensor.backward()
        self.optimizer.step()
```

```python
95         self.update_net(self.target_net, self.evaluate_net)
96 
97         self.epsilon = max(self.epsilon - 1e-5, 0.05)
98 
99 
100 agent = IQNAgent(env)
```

该智能体与环境的交互再次使用代码1.3。

### 12.7 总结

- 分布式强化学习考虑价值的分布，特别是动作价值。

- 分布式强化学习可以最大化效用，包括冯·诺依曼-摩根斯坦（VNM）效用和Yarri效用。VNM效用函数 $u$ 应用于动作价值，而Yarri效用的扭曲函数 $\beta : [0, 1] \rightarrow [0, 1]$ 应用于累积概率值。

- 分类DQN使用神经网络输出分类分布的概率质量函数，以近似概率质量函数或概率分布函数。分类DQN的训练试图最小化交叉熵损失。

- 分位数回归深度Q网络（QR-DQN）和隐式分位数网络（IQN）使用神经网络近似动作价值的分位数函数。它们的训练试图最小化QR Huber损失。QR-DQN在区间 $[0, 1]$ 内均匀预定义一些累积概率值，而IQN算法在区间 $[0, 1]$ 内随机采样。

- 我们可以堆叠多张图像以跟踪图像的运动。当观测是图像时，我们可以使用CNN提取特征。

### 12.8 练习

#### 12.8.1 多项选择题

**12.1** 以下哪种类型的强化学习算法与分布式强化学习算法最为一致：( )

A. 最优价值强化学习算法。

B. 策略梯度强化学习算法。

C. 演员-评论家强化学习算法。

**12.2** 考虑一个连续随机变量 $X$。其概率密度函数为 $p$，分位数函数为 $\phi$。则其期望满足：( )

A. $\mathrm{E}[X] = \mathrm{E}[p(X)]$。

B. $E[X] = E_{\Omega \sim \text{uniform}[0,1]}[\phi(\Omega)]$。

C. $E[X] = E[p(X)]$ 且 $E[X] = E_{\Omega \sim \text{uniform}[0,1]}[\phi(\Omega)]$。

**12.3** 考虑一个连续随机变量 $X$。其分位数函数为 $\phi$。给定Yarri扭曲函数 $\beta: [0, 1] \to [0, 1]$，$X$ 的扭曲期望可以表示为：( )

A. $E^{\langle \beta \rangle}[X] = \int_0^1 \phi(\omega)\beta(\omega) \, d\omega$。

B. $E^{\langle \beta \rangle}[X] = \int_0^1 \phi(\omega) \, d\beta(\omega)$。

C. $E^{\langle \beta \rangle}[X] = \int_0^1 \phi(\omega)\beta^{-1}(\omega) \, d\omega$。

**12.4** 关于分布式强化学习算法，选择正确的选项：( )

A. 分类DQN和QR-DQN试图最小化QR Huber损失。

B. 分类DQN和IQN试图最小化QR Huber损失。

C. QR-DQN和IQN试图最小化QR Huber损失。

**12.5** 关于分布式强化学习算法，选择正确的选项：( )

A. 分类DQN随机采样多个累积概率值进行决策。

B. QR-DQN随机采样多个累积概率值进行决策。

C. IQN随机采样多个累积概率值进行决策。

**12.6** 关于分类DQN，当分类分布的支撑集形式为 $q^{(i)} = q^{(0)} + i\Delta q \ (i \in \bar{I})$ 时，从 $u^{(j)} = r + \gamma q^{(j)} \ (j \in \bar{I})$ 到 $q^{(i)} \ (i \in \bar{I})$ 的投影比例是：( )

A. $\text{clip}\left(\frac{u^{(j)} - u^{(i)}}{\Delta q}, 0, 1\right)$

B. $1 - \text{clip}\left(\frac{u^{(j)} - u^{(i)}}{\Delta q}, 0, 1\right)$

C. $1 - \text{clip}\left(\frac{\text{clip}(u^{(j)}, q^{(0)}, q^{(|\bar{I}|-1)}) - u^{(i)}}{\Delta q}, 0, 1\right)$

#### 12.8.2 编程题

**12.7** 使用本章中的一个算法来玩Atari游戏BreakoutNoFrameskip-v4。

#### 12.8.3 模拟面试

**12.8** 在分布式强化学习算法中引入概率分布有哪些优势？

**12.9** 哪些强化学习算法可以最大化效用或最小化统计风险？为什么这些算法能做到这一点？

## 第13章

最小化遗憾

![](img/2fd8c6f6a8bc79409a29878da081a142_426_0.png)

本章涵盖

- 在线强化学习

- 遗憾

- 多臂老虎机（MAB）

- ε-贪心算法

- 上置信界（UCB）算法

- UCB1算法

- 贝叶斯UCB算法

- 汤普森采样算法

- 上置信界值迭代（UCBVI）算法

- 探索与利用之间的权衡

- 自定义Gym环境

### 13.1 遗憾

强化学习借鉴了通用在线机器学习中的遗憾概念。首先，让我们回顾一下通用机器学习中的这个概念。

### 跨学科参考 13.1

机器学习：在线学习与遗憾

遗憾通常是在线机器学习任务中最重要的性能指标，包括分类任务、回归任务和强化学习任务。

朴素的机器学习任务在开始时就能访问所有数据。这类任务也可以称为离线任务。离线任务最重要的性能指标通常称为损失。对于分类任务，损失可以是准确率。对于回归任务，损失可以是均方误差。对于强化学习任务，损失可以是平均回合成本，或者等价地是平均回合奖励的负值。我们可以利用所有这些数据来最小化损失。设 $\ell_{\min}$ 为可能的最小损失。此外，我们还考虑诸如收敛速度和样本复杂度等指标。大的收敛速度和小的样本复杂度意味着我们可以更快地达到最优损失。然而，即使一个算法具有大的收敛速度和小的样本复杂度，训练过程中的损失也可能非常大。特别是，一个算法可能只有在收敛到最优时损失才小，但在收敛到最优之前，其损失可能一直很大。

与离线任务相反，在线任务可以随着时间的推移获得更多数据。我们可以用一个正整数 $k$ 表示新数据可用的时间。时间 $k$ 的新数据可以表示为 $\mathcal{D}^{(k)}$。在开始时，$k=0$，没有数据可用。在时间 $k$ 之前，可用的数据是 $\bigcup_{\kappa=1}^{k-1} \mathcal{D}^{(\kappa)}$。在时间 $k$ 之后，可用的数据是 $\bigcup_{\kappa=1}^{k} \mathcal{D}^{(\kappa)}$。

在线学习通常与多任务学习共存，其中任务随时间变化。由于任务在变化，每个任务持续的时间有限。因此，我们希望任务在整个训练过程中表现良好。另一个典型场景是预训练任务和在线任务的结合：首先有一个预训练任务，使用预训练数据进行训练，我们不关心预训练期间的损失。然而，训练结果将迁移到现实世界的使用场景，这与预训练环境并不相同。我们可能关心现实使用场景中的损失。例如，我们可以在模拟器中预训练一个强化学习智能体，在模拟器中的失败代价很低。然后将预训练的智能体应用于现实世界的任务，在现实世界中的代价可能很高。后一个任务也是一个在线学习任务。

引入遗憾的概念是为了量化训练过程中的性能。机器学习算法的遗憾定义如下：当第一批 $\kappa$ 个数据可用时，算法可以得到一个分类器、回归器或强化学习策略，这导致损失 $\ell_{\kappa}$。相应地，我们可以将前 $k$ 个数据（$k=1,2,3,\dots$）的遗憾定义为

$$\text{regret}_{\leq k} \stackrel{\text{def}}{=} \sum_{\kappa=1}^{k} (\ell_{\kappa} - \ell_{\min}).$$

遗憾的直观含义是，如果我们已经知道了最优的分类器、回归器或策略，我们还有多少改进的空间。

> 我们希望最小化遗憾。
