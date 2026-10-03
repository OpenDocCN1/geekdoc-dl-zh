
本节将重要性采样应用于VPG，以获得离策略策略梯度算法。令`b(a|s)`（`s ∈ S`，`a ∈ A(s)`）为行为策略。我们有

```
∑_a π(a|s; θ) γ^t G_t ∇ ln π(a|s; θ) = ∑_a b(a|s) π(a|s; θ) / b(a|s) γ^t G_t ∇ ln π(a|s; θ)
= ∑_a b(a|s) 1 / b(a|s) γ^t G_t ∇ π(a|s; θ)
```

即，

```
E_{π(θ)}[γ^t G_t ∇ ln π(A_t|S_t; θ)] = E_b[1 / b(A_t|S_t) γ^t G_t ∇ ln π(A_t|S_t; θ)]
```

因此，重要性采样离策略算法将策略梯度从`γ^t G_t ∇ π(A_t|S_t; θ)`变为`1 / b(A_t|S_t) γ^t G_t ∇ π(A_t|S_t; θ)`。在更新参数`θ`时，它试图增加`1 / b(A_t|S_t) γ^t G_t ∇ π(A_t|S_t; θ)`。算法7.3展示了该算法。

**算法7.3** 重要性采样策略梯度策略优化。

1. （初始化）初始化策略参数`θ`。

2. （蒙特卡洛更新）对于每个回合：

   2.1. （行为策略）指定行为策略`b`，使得`π(θ) ≪ b`。

   2.2. （决策与采样）使用行为策略`b`生成轨迹`S_0, A_0, R_1, S_1, ..., S_{T-1}, A_{T-1}, R_T, S_T`。

   2.3. （初始化回报）`G ← 0`。

   2.4. （更新）对于`t ← T-1, T-2, ..., 0`：

      2.4.1. （计算回报）`G ← γG + R_{t+1}`。

      2.4.2. （更新策略参数）更新`θ`以减小`-1 / b(A_t|S_t) γ^t G ∇ π(A_t|S_t; θ)`。（例如，`θ ← θ + α 1 / b(A_t|S_t) γ^t G ∇ π(A_t|S_t; θ)`。）

基线可以应用于离策略策略梯度算法以减少方差。

### 7.4 案例研究：CartPole

本节考虑Gym中的一个倒立摆任务（Barto, 1983）。如图7.1所示，一个小车沿轨道移动。一根杆子连接在小车上。小车的初始位置和角度是随机生成的。智能体可以向左或向右推动小车。当满足以下条件之一时，一个回合结束：

- 杆子的倾斜角度超过`12°`；

- 小车的位置超过`±2.4`；

- 步数达到上限。

每一步我们可以获得1个单位的奖励。我们希望让一个回合更长。

![](img/2fd8c6f6a8bc79409a29878da081a142_242_0.png)

**图7.1 倒立摆问题。**

本图改编自（Barto, 1983）。

观测有4个元素，分别代表小车的位置、小车的速度、杆子的角度和杆子的角速度。每个元素的范围如表7.1所示。动作可以是0或1，分别代表向左推和向右推。

Gym中有两个版本的倒立摆问题，即`CartPole-v0`和`CartPole-v1`。这两个任务仅在最大步数和解决任务的奖励阈值上有所不同。任务`CartPole-v0`最多有200步，其奖励阈值为195；而任务`CartPole-v1`最多有500步，其奖励阈值为475。这两个任务的难度相似。

第1.8.2节介绍了该任务的闭式解。代码可在GitHub上获取。

本节重点关注`CartPole-v0`。随机策略的回合奖励大约在9到10之间。

### 表7.1 倒立摆问题中的观测。

| 观测分量索引 | 含义 | 最小值 | 最大值 |
|---|---|---|---|
| 0 | 小车的位置 | -4.8 | +4.8 |
| 1 | 小车的速度 | -∞ | +∞ |
| 2 | 杆子的角度 | ≈ -41.8° | ≈ +41.8° |
| 3 | 杆子的角速度 | -∞ | +∞ |

#### 7.4.1 在策略策略梯度

本节使用在策略策略梯度算法来寻找最优策略。无基线的VPG由代码7.1（TensorFlow版本）或代码7.2（PyTorch版本）实现。最优策略估计由一个单层神经网络近似。训练使用形式`∇gπ(θ) = E_{π(θ)}[∑_{t=0}^{+∞} γ^t G_t ∇ ln π(A_t|S_t; θ)]`来计算梯度下降。代码7.1（TensorFlow版本）使用以回报为权重的加权交叉熵损失，而代码7.2（PyTorch版本）直接实现了计算。在代码7.2中，使用函数`torch.clamp()`来裁剪`torch.log()`的输入，以提高数值稳定性。

### 代码7.1 在策略VPG智能体（TensorFlow版本）。

`CartPole-v0_VPG_tf.ipynb`

```python
class VPGAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99

        self.policy_net = self.build_net(hidden_sizes=[],
            output_size=self.action_n, output_activation=nn.softmax,
            loss=losses.categorical_crossentropy)

    def build_net(self, hidden_sizes, output_size,
        activation=nn.relu, output_activation=None,
        use_bias=False, loss=losses.mse, learning_rate=0.005):
        model = keras.Sequential()
        for hidden_size in hidden_sizes:
            model.add(layers.Dense(units=hidden_size,
                activation=activation, use_bias=use_bias))
        model.add(layers.Dense(units=output_size,
            activation=output_activation, use_bias=use_bias))
        optimizer = optimizers.Adam(learning_rate)
        model.compile(optimizer=optimizer, loss=loss)
        return model

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []

    def step(self, observation, reward, terminated):
        probs = self.policy_net.predict(observation[np.newaxis], verbose=0)[0]
        action = np.random.choice(self.action_n, p=probs)
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
        return action

    def close(self):
        if self.mode == 'train':
            self.learn()

    def learn(self):
        df = pd.DataFrame(
            np.array(self.trajectory, dtype=object).reshape(-1, 4),
            columns=['state', 'reward', 'terminated', 'action'])
        df['discount'] = self.gamma ** df.index.to_series()
        df['discounted_reward'] = df['discount'] * df['reward']
        df['discounted_return'] = df['discounted_reward'][::-1].cumsum()
        states = np.stack(df['state'])
        actions = np.eye(self.action_n)[df['action'].astype(int)]
        sample_weight = df[['discounted_return',]].values.astype(float)
        self.policy_net.fit(states, actions, sample_weight=sample_weight,
                            verbose=0)

agent = VPGAgent(env)
```

### 代码7.2 在策略VPG智能体（PyTorch版本）。

`CartPole-v0_VPG_torch.ipynb`

```python
class VPGAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99

        self.policy_net = self.build_net(
            input_size=env.observation_space.shape[0], hidden_sizes=[],
            output_size=self.action_n, output_activator=nn.Softmax(1))
        self.optimizer = optim.Adam(self.policy_net.parameters(), lr=0.005)

    def build_net(self, input_size, hidden_sizes, output_size,
                  output_activator=None, use_bias=False):
        layers = []
        for input_size, output_size in zip(
                [input_size,] + hidden_sizes, hidden_sizes + [output_size,]):
            layers.append(nn.Linear(input_size, output_size, bias=use_bias))
            layers.append(nn.ReLU())
        layers = layers[:-1]
        if output_activator:
            layers.append(output_activator)
        model = nn.Sequential(*layers)
        return model

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []
```

### 7.4 案例研究：CartPole

```python
def step(self, observation, reward, terminated):
    state_tensor = torch.as_tensor(observation,
        dtype=torch.float).unsqueeze(0)
    prob_tensor = self.policy_net(state_tensor)
    action_tensor = distributions.Categorical(prob_tensor).sample()
    action = action_tensor.numpy()[0]
    if self.mode == 'train':
        self.trajectory += [observation, reward, terminated, action]
    return action

def close(self):
    if self.mode == 'train':
        self.learn()

def learn(self):
    state_tensor = torch.as_tensor(self.trajectory[0::4],
        dtype=torch.float)
    reward_tensor = torch.as_tensor(self.trajectory[1::4],
        dtype=torch.float)
    action_tensor = torch.as_tensor(self.trajectory[3::4],
        dtype=torch.long)
    arange_tensor = torch.arange(state_tensor.shape[0], dtype=torch.float)
    discount_tensor = self.gamma ** arange_tensor
    discounted_reward_tensor = discount_tensor * reward_tensor
    discounted_return_tensor = \
        discounted_reward_tensor.flip(0).cumsum(0).flip(0)
    all_pi_tensor = self.policy_net(state_tensor)
    pi_tensor = torch.gather(all_pi_tensor, 1,
        action_tensor.unsqueeze(1)).squeeze(1)
    log_pi_tensor = torch.log(torch.clamp(pi_tensor, 1e-6, 1.))
    loss_tensor = -(discounted_return_tensor * log_pi_tensor).mean()
    self.optimizer.zero_grad()
    loss_tensor.backward()
    self.optimizer.step()

agent = VPGAgent(env)
```

带有基线的VPG由代码7.3（TensorFlow版本）和代码7.4（PyTorch版本）实现。它们使用的基线函数是通过神经网络近似的状态价值估计。

### 代码7.3 带有基线的同策略VPG智能体（TensorFlow版本）。

`CartPole-v0_VPGwBaseline_tf.ipynb`
