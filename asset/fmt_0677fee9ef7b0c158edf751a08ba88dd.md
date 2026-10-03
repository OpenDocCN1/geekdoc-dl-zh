
## 代码 6.14 对抗 DQN 智能体（PyTorch 版本）

`MountainCar-v0_DuelDQN_torch.ipynb`

```python
class DuelDQNAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99

        self.replayer = DQNReplayer(10000)

        self.evaluate_net = DuelNet(input_size=env.observation_space.shape[0],
                                   output_size=self.action_n)
        self.optimizer = optim.Adam(self.evaluate_net.parameters(), lr=0.001)
        self.loss = nn.MSELoss()

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []
            self.target_net = copy.deepcopy(self.evaluate_net)

    def step(self, observation, reward, terminated):
        if self.mode == 'train' and np.random.rand() < 0.001:
            # 训练模式下的 epsilon-greedy 策略
            action = np.random.randint(self.action_n)
        else:
            state_tensor = torch.as_tensor(observation,
                    dtype=torch.float).reshape(1, -1)
            q_tensor = self.evaluate_net(state_tensor)
            action_tensor = torch.argmax(q_tensor)
            action = action_tensor.item()
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                state, _, _, act, next_state, reward, terminated, _ = \
                        self.trajectory[-8:]
                self.replayer.store(state, act, reward, next_state, terminated)
            if self.replayer.count >= self.replayer.capacity * 0.95:
                # 为加速跳过前几个回合
                self.learn()
        return action

    def close(self):
        pass

    def learn(self):
        # 经验回放
        states, actions, rewards, next_states, terminateds = \
            self.replayer.sample(1024)
        state_tensor = torch.as_tensor(states, dtype=torch.float)
        action_tensor = torch.as_tensor(actions, dtype=torch.long)
        reward_tensor = torch.as_tensor(rewards, dtype=torch.float)
        next_state_tensor = torch.as_tensor(next_states, dtype=torch.float)
        terminated_tensor = torch.as_tensor(terminateds, dtype=torch.float)

        # 更新价值网络
        next_eval_q_tensor = self.evaluate_net(next_state_tensor)
        next_action_tensor = next_eval_q_tensor.argmax(axis=-1)
        next_q_tensor = self.target_net(next_state_tensor)
        next_max_q_tensor = torch.gather(next_q_tensor, 1,
                next_action_tensor.unsqueeze(1)).squeeze(1)
        target_tensor = reward_tensor + self.gamma * \
                (1. - terminated_tensor) * next_max_q_tensor
        pred_tensor = self.evaluate_net(state_tensor)
        unsqueeze_tensor = action_tensor.unsqueeze(1)
        q_tensor = pred_tensor.gather(1, action_tensor.unsqueeze(1)).squeeze(1)
        loss_tensor = self.loss(target_tensor, q_tensor)
        self.optimizer.zero_grad()
        loss_tensor.backward()
        self.optimizer.step()

agent = DuelDQNAgent(env)
```

我们仍然可以使用代码 5.3 进行训练（可选择性地更改参数），并使用代码 1.4 进行测试。DQN 算法及其变体的结果应逊于 SARSA($\lambda$) 算法。

### 6.5 案例研究：MountainCar

### 6.6 总结

- 函数近似方法使用带参数的函数来近似价值估计（包括状态价值估计和动作价值估计）。
- 函数近似的常见形式包括线性近似和神经网络。
- 表格算法可以视为函数近似的特例。
- 随机梯度下降（SGD）用于没有自举的情况，而半梯度下降用于有自举的情况。半梯度下降只计算价值估计相对于参数的梯度，而不计算 TD 回报相对于参数的梯度。
- 函数近似可以与资格迹一起使用。迹参数与函数参数之间存在一一对应关系。
- 带有自举和函数近似的离策略算法可能不收敛。
- 深度 Q 网络（DQN）是一种离策略深度强化学习算法。DQN 使用经验回放和目标网络。
- 经验回放首先保存经验，然后在学习过程中随机选择经验。经验回放使数据分布稳定。均匀回放以相等概率选择经验，而优先回放以更大的概率选择 TD 误差绝对值较大的经验。
- 目标网络实现了半梯度下降。
- Double DQN 随机选择一个网络作为目标网络来计算 TD 回报，另一个网络用作评估网络。
- 优势定义为：

$$a(s, a) \stackrel{\text{def}}{=} q(s, a) - v(s), \quad s \in \mathcal{S}, a \in \mathcal{A}.$$

- 对抗 DQN 将动作价值网络划分为状态价值网络和优势网络的总和。

### 6.7 练习

#### 6.7.1 多项选择题

**6.1** 关于自举，选择正确的选项：( )

A. 随机梯度下降不使用自举。

B. 半梯度下降不使用自举。

C. 带资格迹的半梯度下降不使用自举。

**6.2** 关于收敛性，选择正确的一项：( )

- A. 使用线性函数逼近和合适学习率序列的 Q 学习算法必定收敛。
- B. 使用非线性函数逼近和合适学习率序列的 Q 学习算法必定收敛。
- C. 使用非线性函数逼近和合适学习率序列的 SARSA 算法必定收敛。

**6.3** 关于 DQN，选择正确的一项：( )

- A. DQN 使用神经网络来提高样本效率。
- B. DQN 使用经验回放来提高样本效率。
- C. DQN 使用目标网络来提高样本效率。

**6.4** 关于优势函数的定义，选择正确的一项：( )

- A. $a(s, a) = v(s) \div q(s, a)$。
- B. $a(s, a) = q(s, a) \div v(s)$。
- C. $a(s, a) = q(s, a) - v(s)$。

#### 6.7.2 编程

**6.5** 使用 DQN 算法解决 CartPole-v1 任务。

#### 6.7.3 模拟面试

**6.6** 经验回放有哪些优点和缺点？

**6.7** 为什么 DQN 要使用目标网络？

## 第7章

PG：策略梯度

本章涵盖

- 策略的函数逼近
- 策略梯度（PG）定理
- PG 与最大似然估计之间的关系
- 原始策略梯度（VPG）算法
- 基线
- 带重要性采样的 VPG

第 2-6 章中的策略优化算法使用最优值估计来寻找最优策略，因此这些算法被称为**最优值算法**。然而，策略优化并不一定需要估计最优值。本章介绍一种不需要估计最优值的策略优化方法。该方法使用参数化函数来逼近最优策略，然后调整策略参数以最大化回合回报。由于更新策略参数依赖于计算回报相对于策略参数的梯度，因此这种方法被称为**策略梯度（PG）**方法。

### 7.1 PG 理论

策略梯度方法的直觉包括：

- 使用参数化函数逼近最优策略。
- 计算策略梯度并用它来更新策略参数。

我们将在本节学习这些直觉。

#### 7.1.1 策略的函数逼近

直观上，我们可以使用参数化函数 $\pi(a|s; \theta)$ 来逼近最优策略 $\pi_*(a|s)$。

在前一章中，我们使用参数化函数来逼近值函数。与值函数的函数逼近相比，策略的函数逼近有额外的考虑。具体来说，每个策略 $\pi$ 都应满足：

- 对于所有 $s \in \mathcal{S}, a \in \mathcal{A}(s)$，$\pi(a|s) \geq 0$ 成立。
- 对于所有 $s \in \mathcal{S}$，$\sum_a \pi(a|s) = 1$ 成立。

我们也希望逼近的策略 $\pi(a|s; \theta)$ 满足这两个约束。

对于具有离散动作空间的任务，通常引入一个**动作偏好函数** $h(s, a; \theta)$（$s \in \mathcal{S}, a \in \mathcal{A}(s)$），其 softmax 即为 $\pi(a|s; \theta)$，即

$$\pi(a|s; \theta) = \frac{\exp h(s, a; \theta)}{\sum_{a'} \exp h(s, a'; \theta)}, \quad s \in \mathcal{S}, a \in \mathcal{A}(s).$$

由此产生的逼近策略将满足这两个约束。

值得注意的是，不同的动作偏好可能映射到相同的策略。特别是，动作偏好 $h(s, a; \theta) + f(s; \theta)$（$s \in \mathcal{S}, a \in \mathcal{A}(s)$）和 $h(s, a; \theta)$（$s \in \mathcal{S}, a \in \mathcal{A}(s)$）映射到相同的策略，其中 $f(\cdot; \theta)$ 是任意确定性函数。
