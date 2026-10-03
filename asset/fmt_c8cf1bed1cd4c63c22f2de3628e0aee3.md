
# 代码 12.10 IQN 智能体（PyTorch 版本）

`PongNoFrameskip-v4_IQN_torch.ipynb`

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
```

## 12.6 案例研究：雅达利游戏《Pong》
