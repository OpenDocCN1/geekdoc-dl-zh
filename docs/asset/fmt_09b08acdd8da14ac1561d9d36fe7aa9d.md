
### 代码 10.4 SQL 智能体（PyTorch 版本）

`LunarLander-v2_SQL_torch.ipynb`

```python
class SQLAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99

        self.replayer = DQNReplayer(10000)

        self.alpha = 0.02

        self.evaluate_net = self.build_net(
            input_size=env.observation_space.shape[0],
            hidden_sizes=[256, 256], output_size=self.action_n)
        self.optimizer = optim.Adam(self.evaluate_net.parameters(), lr=3e-4)
        self.loss = nn.MSELoss()

    def build_net(self, input_size, hidden_sizes, output_size):
        layers = []
        for input_size, output_size in zip([input_size,] + hidden_sizes,
                hidden_sizes + [output_size,]):
            layers.append(nn.Linear(input_size, output_size))
            layers.append(nn.ReLU())
        layers = layers[:-1]
        model = nn.Sequential(*layers)
        return model

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []
            self.target_net = copy.deepcopy(self.evaluate_net)

    def step(self, observation, reward, terminated):
        state_tensor = torch.as_tensor(observation,
                dtype=torch.float).squeeze(0)
        q_div_alpha_tensor = self.evaluate_net(state_tensor) / self.alpha
        v_div_alpha_tensor = torch.logsumexp(
                q_div_alpha_tensor, dim=-1, keepdim=True)
        prob_tensor = (q_div_alpha_tensor - v_div_alpha_tensor).exp()
        action_tensor = distributions.Categorical(prob_tensor).sample()
        action = action_tensor.item()
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                state, _, _, act, next_state, reward, terminated, _ = self.trajectory[-8:]
                self.replayer.store(state, act, reward, next_state, terminated)
            if self.replayer.count >= 500:
                self.learn()
        return action

    def close(self):
        pass

    def learn(self):
        # replay
        states, actions, rewards, next_states, terminateds = self.replayer.sample(128)
        state_tensor = torch.as_tensor(states, dtype=torch.float)
        action_tensor = torch.as_tensor(actions, dtype=torch.long)
        reward_tensor = torch.as_tensor(rewards, dtype=torch.float)
        next_state_tensor = torch.as_tensor(next_states, dtype=torch.float)
        terminated_tensor = torch.as_tensor(terminateds, dtype=torch.float)

        # update value net
        next_q_tensor = self.target_net(next_state_tensor)
        next_v_tensor = self.alpha * torch.logsumexp(
            next_q_tensor / self.alpha, dim=-1)
        target_tensor = reward_tensor + self.gamma * (1. - terminated_tensor) * next_v_tensor
        pred_tensor = self.evaluate_net(state_tensor)
        q_tensor = pred_tensor.gather(1, action_tensor.unsqueeze(1)).squeeze(1)
        loss_tensor = self.loss(q_tensor, target_tensor.detach())
        self.optimizer.zero_grad()
        loss_tensor.backward()
        self.optimizer.step()

agent = SQLAgent(env)
```

该智能体与环境的交互使用代码 1.3。我们可以观察学习过程中回合奖励和回合步数的变化。起初，航天器既不能飞行也不能着陆。在这种情况下，回合奖励通常在 -300 到 100 的范围内，每个回合通常有数百步。然后航天器学会了飞行，但仍然无法着陆。在这种情况下，回合步数通常达到上限 1000，但回合奖励仍为负数。最后，航天器既能飞行也能着陆。每个回合的步数再次变为数百步，且回合奖励超过 200。

## 10.4.4 使用 SAC 解决 LunarLander

代码 10.5 和 10.6 实现了 SAC 算法。这些实现将熵的权重 $\alpha^{(\mathrm{H})}$ 固定为 0.02。代码 10.5 是 TensorFlow 版本，它使用 Keras API 构建神经网络。为了使用 Keras API 训练演员网络，定义了函数 `sac_loss()` 并将其作为损失函数传递。函数 `sac_loss()` 有两个参数。第一个参数提供动作值估计 $q\left(S, a; \mathbf{w}^{(0)}\right) (a \in \mathcal{A})$，第二个参数提供最优策略估计 $\pi(a|S; \boldsymbol{\theta}) (a \in \mathcal{A})$。函数 `sac_loss()` 然后计算 $\sum_{a}\left[\alpha^{(\mathrm{H})} \pi(a|S; \boldsymbol{\theta}) \ln \pi(a|S; \boldsymbol{\theta}) - q\left(S, a; \mathbf{w}^{(0)}\right) \pi(a|S; \boldsymbol{\theta})\right]$，这恰好是该样本条目 $-\mathrm{E}_{A^{\prime} \sim \pi(\cdot|S ; \boldsymbol{\theta})}\left[q\left(S, A^{\prime} ; \mathbf{w}^{(0)}\right)-\alpha^{(\mathrm{H})} \ln \pi\left(A^{\prime}|S ; \boldsymbol{\theta}\right)\right]$ 的损失。

## 10.4 案例研究：月球着陆器

### 代码 10.5 SAC 智能体（TensorFlow 版本）

`LunarLander-v2_SACwoA_tf.ipynb`
