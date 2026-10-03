
```python
class TD3Agent:
    def __init__(self, env):
        state_dim = env.observation_space.shape[0]
        self.action_dim = env.action_space.shape[0]
        self.action_low = env.action_space.low[0]
        self.action_high = env.action_space.high[0]

        self.gamma = 0.99

        self.replayer = DQNReplayer(20000)

        self.actor_evaluate_net = self.build_net(
            input_size=state_dim, hidden_sizes=[32, 64],
            output_size=self.action_dim)
        self.actor_optimizer = optim.Adam(self.actor_evaluate_net.parameters(),
                                          lr=0.001)
        self.actor_target_net = copy.deepcopy(self.actor_evaluate_net)

        self.critic0_evaluate_net = self.build_net(
            input_size=state_dim+self.action_dim, hidden_sizes=[64, 128])
        self.critic0_optimizer = optim.Adam(
            self.critic0_evaluate_net.parameters(), lr=0.001)
        self.critic0_loss = nn.MSELoss()
        self.critic0_target_net = copy.deepcopy(self.critic0_evaluate_net)

        self.critic1_evaluate_net = self.build_net(
            input_size=state_dim+self.action_dim, hidden_sizes=[64, 128])
        self.critic1_optimizer = optim.Adam(
            self.critic1_evaluate_net.parameters(), lr=0.001)
        self.critic1_loss = nn.MSELoss()
        self.critic1_target_net = copy.deepcopy(self.critic1_evaluate_net)

    def build_net(self, input_size, hidden_sizes, output_size=1,
                  output_activator=None):
        layers = []
        for input_size, output_size in zip([input_size,] + hidden_sizes,
                                           hidden_sizes + [output_size,]):
            layers.append(nn.Linear(input_size, output_size))
            layers.append(nn.ReLU())
        layers = layers[:-1]
        if output_activator:
            layers.append(output_activator)
        net = nn.Sequential(*layers)
        return net

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []
            self.noise = OrnsteinUhlenbeckProcess(np.zeros((self.action_dim,)))

    def step(self, observation, reward, terminated):
        state_tensor = torch.as_tensor(observation,
                                       dtype=torch.float).unsqueeze(0)
        action_tensor = self.actor_evaluate_net(state_tensor)
        action = action_tensor.detach().numpy()[0]

        if self.mode == 'train':
            # 带噪声的动作
            noise = self.noise(sigma=0.1)
            action = (action + noise).clip(self.action_low, self.action_high)

            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                state, _, _, act, next_state, reward, terminated, _ = \
                    self.trajectory[-8:]
                self.replayer.store(state, act, reward, next_state, terminated)

        if self.replayer.count >= 3000:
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
        # 经验回放
        states, actions, rewards, next_states, terminateds = \
            self.replayer.sample(64)
        state_tensor = torch.as_tensor(states, dtype=torch.float)
        action_tensor = torch.as_tensor(actions, dtype=torch.long)
        reward_tensor = torch.as_tensor(rewards, dtype=torch.float)
        next_state_tensor = torch.as_tensor(next_states, dtype=torch.float)
        terminated_tensor = torch.as_tensor(terminateds, dtype=torch.float)

        # 更新评论家网络
        next_action_tensor = self.actor_target_net(next_state_tensor)
        noise_tensor = (0.2 * torch.randn_like(action_tensor,
                                               dtype=torch.float))
        noisy_next_action_tensor = (next_action_tensor + noise_tensor
                ).clamp(self.action_low, self.action_high)
        next_state_action_tensor = torch.cat([next_state_tensor,
                noisy_next_action_tensor], 1)
        next_q0_tensor = self.critic0_target_net(next_state_action_tensor
                ).squeeze(1)
        next_q1_tensor = self.critic1_target_net(next_state_action_tensor
                ).squeeze(1)
        next_q_tensor = torch.min(next_q0_tensor, next_q1_tensor)
        critic_target_tensor = reward_tensor + (1. - terminated_tensor) * \
                self.gamma * next_q_tensor
        critic_target_tensor = critic_target_tensor.detach()

        state_action_tensor = torch.cat([state_tensor, action_tensor], 1)
        critic_pred0_tensor = self.critic0_evaluate_net(
                state_action_tensor).squeeze(1)
        critic0_loss_tensor = self.critic0_loss(critic_pred0_tensor,
                critic_target_tensor)
        self.critic0_optimizer.zero_grad()
        critic0_loss_tensor.backward()
        self.critic0_optimizer.step()

        critic_pred1_tensor = self.critic1_evaluate_net(
                state_action_tensor).squeeze(1)
        critic1_loss_tensor = self.critic1_loss(critic_pred1_tensor,
                critic_target_tensor)
        self.critic1_optimizer.zero_grad()
        critic1_loss_tensor.backward()
        self.critic1_optimizer.step()

        # 更新演员网络
        pred_action_tensor = self.actor_evaluate_net(state_tensor)
        pred_action_tensor = pred_action_tensor.clamp(self.action_low,
                self.action_high)
        pred_state_action_tensor = torch.cat([state_tensor,
                pred_action_tensor], 1)
        critic_pred_tensor = self.critic0_evaluate_net(
                pred_state_action_tensor)
        actor_loss_tensor = -critic_pred_tensor.mean()
        self.actor_optimizer.zero_grad()
        actor_loss_tensor.backward()
        self.actor_optimizer.step()

        self.update_net(self.critic0_target_net, self.critic0_evaluate_net)
        self.update_net(self.critic1_target_net, self.critic1_evaluate_net)
        self.update_net(self.actor_target_net, self.actor_evaluate_net)


agent = TD3Agent(env)
```

该智能体与环境的交互再次使用代码 1.3。

### 9.6 总结

- 在连续动作空间任务中，最优确定性策略可以用 $\pi(s; \theta) (s \in \mathcal{S})$ 来近似。

- 连续动作空间下的 DPG 定理为：

$$\nabla g_{\pi(\theta)} = \mathbb{E}_{S \sim \eta_{\pi}(\theta)} \left[ \nabla \pi(S; \theta) \left[ \nabla_a q_{\pi(\theta)}(S, a) \right]_{a=\pi(S; \theta)} \right].$$

- 原始的同策略和异策略确定性演员-评论家算法试图更新策略参数 $\theta$ 以最大化 $\gamma^t q(S_t, \pi(S_t; \theta); \mathbf{w})$。

- 将行为策略和重要性采样与 DPG 结合可以得到异策略 DPG。DDPG 算法进一步使用了经验回放和目标网络技术。

- 连续动作空间中的 DPG 算法可以使用人工噪声进行探索。这些噪声可以是独立同分布的高斯噪声、OU 过程等。

### 9.7 练习

#### 9.7.1 多项选择题

**9.1** 关于确定性策略梯度定理，选择正确的选项：( )

A. 确定性策略梯度定理考虑的是状态空间连续的任务。

B. 确定性策略梯度定理考虑的是动作空间连续的任务。

C. 确定性策略梯度定理考虑的是奖励空间连续的任务。

**9.2** 将 Ornstein Uhlenbeck 过程引入动作序列可以：( )

A. 使不同时刻的噪声正相关。

B. 使不同时刻的噪声不相关。

C. 使不同时刻的噪声负相关。

**9.3** 关于 DDPG 算法，选择正确的选项：( )

A. DDPG 算法是一种基于价值的算法。

B. DDPG 算法是一种基于策略的算法。

C. DDPG 算法是一种演员-评论家算法。

#### 9.7.2 编程题

**9.4** 使用 DDPG 算法解决任务 `MountainCarContinuous-v0`。

#### 9.7.3 模拟面试题

**9.5** 证明确定性策略梯度定理。

## 9.6 确定性策略梯度在解决连续动作空间任务时有哪些优缺点？

## 第10章

最大熵强化学习

本章涵盖

- 最大熵强化学习

- 软值及其性质，包括软贝尔曼方程

- 软策略梯度定理

- 软Q学习算法

- 软演员-评论家算法

- 自动熵调整

本章介绍最大熵强化学习，它利用信息论中的熵概念来鼓励探索。

### 10.1 最大熵强化学习与软强化学习

#### 10.1.1 奖励工程与带熵的奖励

在强化学习中，**奖励工程**是一种修改原始环境奖励定义的技巧，并在修改后的环境中进行训练，以使训练好的智能体能在原始环境中表现良好。

本章将讨论最大熵强化学习算法。这些算法使用带熵的奖励来修改原始环境中的奖励，并使用带熵的奖励进行强化学习任务训练，以解决原始的强化学习任务。

探索与利用的权衡是强化学习中的一个关键问题。给定一个状态，如果我们想更多地鼓励探索，我们会让动作的选择更具随机性；如果我们想更多地鼓励利用，我们会让动作更具确定性。动作的随机性可以用信息论中的熵来表征。

> **跨学科参考 10.1**

> **信息论：熵**

>

> 假设一个随机变量 $X$ 服从概率分布 $p$。随机变量分布的熵（记为 $H[X]$），或概率分布的熵（记为 $H[p]$），定义为

>

> $$H[p] = H[X] \stackrel{\text{def}}{=} \mathbb{E}_{X \sim p}[-\ln p(X)] = -\sum_{x} p(x) \ln p(x).$$

>

> 随机性越大的随机变量具有越大的熵。因此，熵可以被视为随机性的一个度量。
