
```python
class EligibilityTraceActorCriticAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99
        self.actor_lambda = 0.9
        self.critic_lambda = 0.9

        self.actor_net = self.build_net(
            input_size=env.observation_space.shape[0],
            hidden_sizes=[100,],
            output_size=env.action_space.n, output_activator=nn.Softmax(1))
        self.actor_optimizer = optim.Adam(self.actor_net.parameters(), 0.0001)
        self.actor_trace = copy.deepcopy(self.actor_net)

        self.critic_net = self.build_net(
            input_size=env.observation_space.shape[0],
            hidden_sizes=[100,], output_size=self.action_n)
        self.critic_optimizer = optim.Adam(self.critic_net.parameters(),
            0.0002)
        self.critic_loss = nn.MSELoss()
        self.critic_trace = copy.deepcopy(self.critic_net)

    def build_net(self, input_size, hidden_sizes, output_size,
            output_activator=None):
        layers = []
        for input_size, output_size in zip(
                [input_size,] + hidden_sizes, hidden_sizes + [output_size,]):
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
            self.discount = 1.

            def weights_init(m):
                if isinstance(m, nn.Linear):
                    init.zeros_(m.weight)
                    init.zeros_(m.bias)
            self.actor_trace.apply(weights_init)
            self.critic_trace.apply(weights_init)

    def step(self, observation, reward, terminated):
        state_tensor = torch.as_tensor(observation,
                dtype=torch.float).unsqueeze(0)
        prob_tensor = self.actor_net(state_tensor)
        action_tensor = distributions.Categorical(prob_tensor).sample()
        action = action_tensor.numpy()[0]
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                self.learn()
            self.discount *= self.gamma
        return action

    def close(self):
        pass

    def update_net(self, target_net, evaluate_net, target_weight,
                   evaluate_weight):
        for target_param, evaluate_param in zip(
                target_net.parameters(), evaluate_net.parameters()):
            target_param.data.copy_(evaluate_weight * evaluate_param.data
                                    + target_weight * target_param.data)

    def learn(self):
        state, _, _, action, next_state, reward, terminated, next_action = \
            self.trajectory[-8:]
        state_tensor = torch.as_tensor(state,
                                       dtype=torch.float).unsqueeze(0)
        next_state_tensor = torch.as_tensor(next_state,
                                            dtype=torch.float).unsqueeze(0)

        pred_tensor = self.critic_net(state_tensor)
        pred = pred_tensor.detach().numpy()[0, 0]
        next_v_tensor = self.critic_net(next_state_tensor)
        next_v = next_v_tensor.detach().numpy()[0, 0]
        target = reward + (1. - terminated) * self.gamma * next_v
        td_error = target - pred

        # 更新 actor
        pi_tensor = self.actor_net(state_tensor)[0, action]
        logpi_tensor = torch.log(torch.clamp(pi_tensor, 1e-6, 1.))
        self.actor_optimizer.zero_grad()
        logpi_tensor.backward(retain_graph=True)
        for param, trace in zip(self.actor_net.parameters(),
                                self.actor_trace.parameters()):
            trace.data.copy_(self.gamma * self.actor_lambda * trace.data +
                             self.discount * param.grad)
            param.grad.copy_(-td_error * trace)
        self.actor_optimizer.step()

        # 更新 critic
        v_tensor = self.critic_net(state_tensor)[0, 0]
        self.critic_optimizer.zero_grad()
        v_tensor.backward()
        for param, trace in zip(self.critic_net.parameters(),
                                self.critic_trace.parameters()):
            trace.data.copy_(self.gamma * self.critic_lambda * trace.data +
                             param.grad)
            param.grad.copy_(-td_error * trace)
        self.critic_optimizer.step()

agent = EligibilityTraceActorCriticAgent(env)
```

## 8.6.2 基于替代目标的在策略 Actor-Critic

本节讨论 PPO 算法。首先，让我们考虑带有在策略经验回放的截断 PPO。代码 8.7 是 PPO 的回放器。由于 PPO 是一种在策略算法，`PPOReplayer` 对象中的所有经验都由相同的策略生成。如果策略后续得到改进，我们需要构建一个新的 `PPOReplayer` 对象。

## 代码 8.7 PPO 的回放器。

`Acrobot-v1_PPO_tf.ipynb`

```python
class PPOReplayer:
    def __init__(self):
        self.fields = ['state', 'action', 'prob', 'advantage', 'return']
        self.memory = pd.DataFrame(columns=self.fields)

    def store(self, df):
        self.memory = pd.concat([self.memory, df[self.fields]],
                                ignore_index=True)

    def sample(self, size):
        indices = np.random.choice(self.memory.shape[0], size=size)
        return (np.stack(self.memory.loc[indices, field]) for field in
                self.fields)
```

代码 8.8 和 8.9 展示了 PPO 智能体。成员函数 `save_trajectory_to_replayer()` 估计优势函数和回报，并保存经验。它在估计优势函数时选择参数 λ = 1。成员函数 `close()` 多次调用成员函数 `learn()`，因此相同的经验可以被多次回放和重用，从而充分利用收集到的经验。成员函数 `learn()` 采样一批经验，并使用该批数据更新 actor 网络和 critic 网络。在更新 actor 网络时，它使用参数 ε = 0.1 来截断训练目标。代码 5.3 训练智能体，代码 1.4 测试智能体。

## 代码 8.8 PPO 智能体（TensorFlow 版本）。

`Acrobot-v1_PPO_tf.ipynb`
