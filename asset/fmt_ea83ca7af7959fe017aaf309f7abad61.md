
```python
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
        # noisy action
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
    # replay
    states, actions, rewards, next_states, terminateds = \
        self.replayer.sample(64)
    state_tensor = torch.as_tensor(states, dtype=torch.float)
    action_tensor = torch.as_tensor(actions, dtype=torch.long)
    reward_tensor = torch.as_tensor(rewards, dtype=torch.float)
    next_state_tensor = torch.as_tensor(next_states, dtype=torch.float)
    terminated_tensor = torch.as_tensor(terminateds, dtype=torch.float)

    # update critic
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

    # update actor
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

该智能体与环境的交互再次使用代码1.3。

## 9.6 总结

- 在连续动作空间任务中，最优确定性策略可以通过 $\pi(s; \theta) (s \in \mathcal{S})$ 来近似。

- 连续动作空间的确定性策略梯度定理为

$$\nabla g_{\pi(\theta)} = \mathbb{E}_{S \sim \eta_{\pi(\theta)}} \left[ \nabla \pi(S; \theta) \left[ \nabla_a q_{\pi(\theta)}(S, a) \right]_{a=\pi(S; \theta)} \right].$$

- 原始的同策略和异策略确定性Actor-Critic算法试图更新策略参数 $\theta$ 以最大化 $\gamma^t q(S_t, \pi(S_t; \theta); \mathbf{w})$。

- 将行为策略和重要性采样与DPG结合可以得到异策略DPG。DDPG算法进一步使用了经验回放和目标网络技术。

- 连续动作空间中的DPG算法可以使用人工噪声进行探索。这些噪声可以是独立同分布的高斯噪声、OU过程等。

## 9.7 练习

### 9.7.1 多项选择题

**9.1** 关于确定性策略梯度定理，选择正确的选项：( )

A. 确定性策略梯度定理考虑的是状态空间连续的任务。

B. 确定性策略梯度定理考虑的是动作空间连续的任务。

C. 确定性策略梯度定理考虑的是奖励空间连续的任务。

**9.2** 将Ornstein Uhlenbeck过程引入动作序列可以：( )

A. 使不同时刻的噪声正相关。

B. 使不同时刻的噪声不相关。

C. 使不同时刻的噪声负相关。

**9.3** 关于DDPG算法，选择正确的选项：( )

A. DDPG算法是一种基于价值的算法。

B. DDPG算法是一种基于策略的算法。

C. DDPG算法是一种Actor-Critic算法。

### 9.7.2 编程题

**9.4** 使用DDPG算法解决任务 `MountainCarContinuous-v0`。

### 9.7.3 模拟面试题

**9.5** 证明确定性策略梯度定理。

**9.6** 当使用确定性策略梯度解决连续动作空间任务时，其优点和缺点是什么？

# 第10章

最大熵强化学习

本章涵盖

- 最大熵强化学习

- 软价值函数及其性质，包括软贝尔曼方程

- 软策略梯度定理

- 软Q学习算法

- 软Actor-Critic算法

- 自动熵调整

本章介绍最大熵强化学习，它利用信息论中的熵概念来鼓励探索。

## 10.1 最大熵强化学习与软强化学习

### 10.1.1 奖励工程与带熵的奖励

在强化学习中，**奖励工程**是一种修改原始环境奖励定义的技巧，并在修改后的环境中进行训练，以便训练好的智能体能在原始环境中表现良好。

本章将考虑最大熵强化学习算法。这些算法使用带熵的奖励来修改原始环境中的奖励，并使用带熵的奖励来训练强化学习任务，以解决原始的强化学习任务。

探索与利用的权衡是强化学习中的一个关键问题。给定一个状态，如果我们想更多地鼓励探索，我们会让动作的选择更具随机性；如果我们想更多地鼓励利用，我们会让动作更具确定性。动作的随机性可以用信息论中的熵来表征。

> **跨学科参考 10.1**
>
> **信息论：熵**
>
> 假设一个随机变量 $X$ 服从概率分布 $p$。随机变量分布的熵（记为 $H[X]$），或概率分布的熵（记为 $H[p]$），定义为
>
> $$H[p] = H[X] \stackrel{\text{def}}{=} \mathbb{E}_{X \sim p}[-\ln p(X)] = -\sum_{x} p(x) \ln p(x).$$
>
> 随机性越大的随机变量具有越大的熵。因此，熵可以被视为随机性的一个度量。

*例 10.1* 对于均匀分布的随机变量 $X \sim \text{uniform}(a, b)$，其熵为 $H[X] = \ln(b - a)$。

*例 10.2* 对于 $n$ 维高斯分布的随机变量 $\mathbf{X} \sim \text{normal}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$，其熵为 $H[\mathbf{X}] = \frac{1}{2}(n \ln 2\pi e + \ln \det \boldsymbol{\Sigma})$。

由于较大的熵表示更多的探索，我们可以尝试最大化熵以鼓励探索。同时，我们仍然需要最大化回合奖励。因此，我们可以将这两个目标结合起来，并定义带熵的奖励为 (Harnoja, 2017)

$$R_{t+1}^{(\text{H})} \stackrel{\text{def}}{=} R_{t+1} + \alpha^{(\text{H})} \text{H}[\pi(\cdot | S_t)],$$

其中 $\alpha^{(\text{H})}$ 是一个参数（$\alpha^{(\text{H})} > 0$），用于权衡探索与利用。较大的 $\alpha^{(\text{H})}$ 意味着熵很重要，我们关注探索；而较小的 $\alpha^{(\text{H})}$ 意味着熵不那么重要，我们关注利用。

基于带熵的奖励的定义，我们可以进一步定义带熵的回报为

$$G_t^{(\text{H})} \stackrel{\text{def}}{=} \sum_{\tau=0}^{+\infty} \gamma^{\tau} R_{t+\tau+1}^{(\text{H})}.$$

最大熵强化学习试图找到一个策略，使其最大化带熵回报的期望，即

$$\pi_*^{(\text{H})} = \arg \max_{\pi} \mathbb{E}_{\pi}\left[G_0^{(\text{H})}\right].$$

在目标 $\mathrm{E}_{\pi}\left[G_{0}^{(\mathrm{H})}\right]$ 中，策略 $\pi$ 不仅影响期望所基于的分布，还影响期望所取的值。

类似地，我们可以定义带熵的值函数：

$$v_{\pi}^{(\mathrm{H})}(s) \stackrel{\text { def }}{=} \mathrm{E}_{\pi}\left[G_{t}^{(\mathrm{H})} \mid S_{t}=s\right], \quad s \in \mathcal{S}$$

$$q_{\pi}^{(\mathrm{H})}(s, a) \stackrel{\text { def }}{=} \mathrm{E}_{\pi}\left[G_{t}^{(\mathrm{H})} \mid S_{t}=s, A_{t}=a\right], \quad s \in \mathcal{S}, a \in \mathcal{A}(s).$$

带熵的值函数之间的关系包括：

$$v_{\pi}^{(\mathrm{H})}(s)=\sum_{a} \pi(a \mid s) q_{\pi}^{(\mathrm{H})}(s, a), \quad s \in \mathcal{S}$$

$$q_{\pi}^{(\mathrm{H})}(s, a)=r^{(\mathrm{H})}(s, a)+\gamma \sum_{s^{\prime}} p\left(s^{\prime} \mid s, a\right) v_{\pi}^{(\mathrm{H})}\left(s^{\prime}\right), \quad s \in \mathcal{S}, a \in \mathcal{A}(s),$$

其中
