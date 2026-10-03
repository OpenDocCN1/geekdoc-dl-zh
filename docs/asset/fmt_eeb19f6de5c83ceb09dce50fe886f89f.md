
```python
class SACAgent:
    def __init__(self, env):
        state_dim = env.observation_space.shape[0]
        self.action_dim = env.action_space.shape[0]
        self.action_low = env.action_space.low
        self.action_high = env.action_space.high
        self.gamma = 0.99

        self.replayer = DQNReplayer(100000)

        # 创建 alpha
        self.target_entropy = -self.action_dim
        self.ln_alpha_tensor = torch.zeros(1, requires_grad=True)
        self.alpha_optimizer = optim.Adam([self.ln_alpha_tensor,], lr=0.0003)

        # 创建演员
        self.actor_net = self.build_net(input_size=state_dim,
                                       hidden_sizes=[256, 256], output_size=self.action_dim*2,
                                       output_activator=nn.Tanh())
        self.actor_optimizer = optim.Adam(self.actor_net.parameters(),
                                         lr=0.0003)

        # 创建 V 评论家
        self.v_evaluate_net = self.build_net(input_size=state_dim,
                                            hidden_sizes=[256, 256])
        self.v_target_net = copy.deepcopy(self.v_evaluate_net)
        self.v_loss = nn.MSELoss()
        self.v_optimizer = optim.Adam(self.v_evaluate_net.parameters(),
                                     lr=0.0003)

        # 创建 Q 评论家
        self.q0_net = self.build_net(input_size=state_dim+self.action_dim,
                                    hidden_sizes=[256, 256])
        self.q1_net = self.build_net(input_size=state_dim+self.action_dim,
                                    hidden_sizes=[256, 256])
        self.q0_loss = nn.MSELoss()
        self.q1_loss = nn.MSELoss()
        self.q0_optimizer = optim.Adam(self.q0_net.parameters(), lr=0.0003)
        self.q1_optimizer = optim.Adam(self.q1_net.parameters(), lr=0.0003)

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

    def get_action_ln_prob_tensors(self, state_tensor):
        mean_ln_std_tensor = self.actor_net(state_tensor)
        mean_tensor, ln_std_tensor = torch.split(mean_ln_std_tensor,
                                                self.action_dim, dim=-1)
        if self.mode == 'train':
            std_tensor = torch.exp(ln_std_tensor)
            normal_dist = distributions.Normal(mean_tensor, std_tensor)
            rsample_tensor = normal_dist.rsample()
            action_tensor = torch.tanh(rsample_tensor)
            ln_prob_tensor = normal_dist.log_prob(rsample_tensor) - \
                    torch.log(1e-6 - action_tensor.pow(2))
            ln_prob_tensor = ln_prob_tensor.sum(-1, keepdim=True)
        else:
            action_tensor = torch.tanh(mean_tensor)
            ln_prob_tensor = torch.ones_like(action_tensor)
        return action_tensor, ln_prob_tensor

    def reset(self, mode):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []

    def step(self, observation, reward, terminated):
        if self.mode == 'train' and self.replayer.count < 5000:
            action = np.random.uniform(self.action_low, self.action_high)
        else:
            state_tensor = torch.as_tensor(observation,
                    dtype=torch.float).unsqueeze(0)
            action_tensor, _ = self.get_action_ln_prob_tensors(state_tensor)
            action = action_tensor[0].detach().numpy()
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                state, _, _, act, next_state, reward, terminated, _ = \
                        self.trajectory[-8:]
                self.replayer.store(state, act, reward, next_state, terminated)
        if self.replayer.count >= 128:
            self.learn()
        return action

    def close(self):
        pass

    def update_net(self, target_net, evaluate_net, learning_rate=0.005):
        for target_param, evaluate_param in zip(target_net.parameters(),
                evaluate_net.parameters()):
            target_param.data.copy_(learning_rate * evaluate_param.data +
                    (1 - learning_rate) * target_param.data)

    def learn(self):
        states, actions, rewards, next_states, terminateds = \
                self.replayer.sample(128)
        state_tensor = torch.as_tensor(states, dtype=torch.float)
        action_tensor = torch.as_tensor(actions, dtype=torch.float)
        reward_tensor = torch.as_tensor(rewards, dtype=torch.float)
        next_state_tensor = torch.as_tensor(next_states, dtype=torch.float)
        terminated_tensor = torch.as_tensor(terminateds, dtype=torch.float)

        # 更新 alpha
        act_tensor, ln_prob_tensor = \
                self.get_action_ln_prob_tensors(state_tensor)
        alpha_loss_tensor = (-self.ln_alpha_tensor * (ln_prob_tensor +
                self.target_entropy).detach()).mean()

        self.alpha_optimizer.zero_grad()
        alpha_loss_tensor.backward()
        self.alpha_optimizer.step()

        # 更新 Q 评论家
        states_action_tensor = torch.cat((state_tensor, action_tensor), dim=-1)
        q0_tensor = self.q0_net(states_action_tensor)
        q1_tensor = self.q1_net(states_action_tensor)
        next_v_tensor = self.v_target_net(next_state_tensor)
        q_target = reward_tensor.unsqueeze(1) + self.gamma * \
```

## 10.5 总结

- 奖励工程通过修改原始任务中的奖励定义，并在修改后的任务上进行训练，以解决原始问题。
- 最大熵强化学习试图最大化回报与熵的线性组合。
- 软动作值与软状态值之间的关系为

$$v_{\pi}^{(\text{soft})}(s) = \alpha^{(\text{H})} \log \sum_{a} \exp \left( \frac{1}{\alpha^{(\text{H})}} q_{\pi}^{(\text{soft})}(s, a) \right), \quad s \in \mathcal{S}.$$

- 软策略梯度定理使用以下方式构建新策略

$$\tilde{\pi}(a|s) = \exp \left( \frac{1}{\alpha^{(\text{H})}} a_{\pi}^{(\text{soft})}(s, a) \right), \quad s \in \mathcal{S}, a \in \mathcal{A}.$$

- 软策略梯度定理

$$\nabla \mathrm{E}_{\pi(\theta)}\left[G_{0}^{(\mathrm{H})}\right]=\mathrm{E}_{\pi(\theta)}\left[\sum_{t=0}^{T-1} \gamma^{t}\left(G_{t}^{(\mathrm{H})}-\alpha^{(\mathrm{H})} \ln \pi\left(A_{t} \mid S_{t} ; \theta\right)\right) \nabla \ln \pi\left(A_{t} \mid S_{t} ; \theta\right)\right]$$

- 自动熵调整试图减小

$$\ln \alpha^{(\mathrm{H})}\left(\mathrm{E}_{S}\left[\mathrm{H}\left[\pi(\cdot \mid S)\right]\right]-\bar{h}\right)$$

- Gym 库包含 Box2d 和 Atari 等子包。我们可以安装 Gym 的完整版本。

## 10.6 练习

### 10.6.1 选择题

**10.1** 关于带有熵的奖励 $R_{t+1}^{(\mathrm{H})}=R_{t+1}+\alpha^{(\mathrm{H})} \mathrm{H}\left[\pi\left(\cdot \mid S_{t}\right)\right]$，选择正确的选项：( )

- A. 减小 $\alpha^{(\mathrm{H})}$ 可以增加探索。
- B. 增大 $\alpha^{(\mathrm{H})}$ 可以增加探索。
- C. 无论减小还是增大 $\alpha^{(\mathrm{H})}$ 都不能增加探索。

**10.2** 关于软值，选择正确的选项：( )

- A. $v_{\pi}^{(\text {soft })}(s)=\mathrm{E}_{\pi}\left[q_{\pi}^{(\text {soft })}(s, a)\right](s \in \mathcal{S})$。
- B. $v_{\pi}^{(\text {soft })}(s)=\max _{a \in \mathscr{A}(s)} q_{\pi}^{(\text {soft })}(s, a)(s \in \mathcal{S})$。
- C. $\frac{v_{\pi}^{(\text {soft })}(s)}{\alpha^{(\mathrm{H})}}=\text { logsumexp }_{a \in \mathscr{A}(s)} \frac{q_{\pi}^{(\text {soft })}(s, a)}{\alpha^{(\mathrm{H})}}(s \in \mathcal{S})$。

### 10.6.2 编程题

**10.3** 使用 SAC 算法解决 Acrobat-v1 任务。

### 10.6.3 模拟面试

**10.4** 什么是奖励工程？

**10.5** 为什么最大熵强化学习考虑带有熵的奖励？

**10.6** 最大熵强化学习能否找到原始问题的最优策略？为什么？

## 第11章

基于策略的无梯度算法

本章涵盖

- 进化策略（ES）算法
- 增强随机搜索（ARS）算法
- 无梯度算法与策略梯度算法的比较

到目前为止，我们一直使用参数化函数 `π(θ)` 来近似最优策略，并试图找到合适的策略参数 `θ` 以最大化回报期望。参数寻找过程通常根据梯度的指导来改变策略参数，梯度可以通过策略梯度定理或性能差异引理来确定。相比之下，本章介绍了一种不使用梯度来寻找合适策略参数的方法。这类算法被称为**无梯度算法**。

## 11.1 无梯度算法

本节将介绍两种无梯度算法。

### 11.1.1 ES：进化策略

本小节介绍**进化策略（ES）**算法（Salimans, 2017）。
