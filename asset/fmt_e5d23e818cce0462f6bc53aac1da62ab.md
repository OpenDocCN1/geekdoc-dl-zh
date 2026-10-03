
# 导入与交互

注意，我们需要先导入`Gym`，然后导入`PyBullet`。导入`PyBullet`时，我们应该导入`pybullet_envs`而不是`pybullet`。后续代码不会显式使用`pybullet_envs`，但导入语句会将环境注册到`Gym`中。因此，导入后，我们可以使用`gym.make()`来获取`PyBullet`中的环境，例如：

```
env = gym.make('HumanoidBulletEnv-v0')
```

如果我们没有导入`pybullet_envs`，上述语句将会失败。只有在导入`pybullet_envs`后才能使用。

你可能想知道为什么我们不使用`import pybullet`来导入`PyBullet`。实际上，这条语句可以执行，但用法不同。`PyBullet`为用户提供了许多API，用于自定义方式的控制和渲染。如果我们只使用类似`Gym`的API进行强化学习训练，则没有必要导入`pybullet`。如果我们需要演示与`PyBullet`环境的交互，则需要导入`pybullet`。如果我们导入`pybullet`，通常会为其指定一个别名`p`：

```
import pybullet as p
```

接下来，我们演示如何与`PyBullet`交互并可视化交互过程。一般来说，一方面，`PyBullet`环境支持类似`Gym`的API，因此我们可以使用`env.reset()`、`env.step()`和`env.close()`与环境交互；另一方面，`PyBullet`提供了一套不同的渲染API，以给予更大的渲染控制自由度，但使用起来更复杂。

现在我们展示如何与任务`HumanoidBulletEnv-v0`交互并渲染交互过程。

任务`HumanoidBulletEnv-v0`包含一个人形机器人，我们希望这个人形机器人能够向前移动。使用经典方法，我们可以知道其观测空间是`Box(-inf, inf, (44,))`，动作空间是`Box(-1, 1, (17, ))`。每个回合的最大步数为1000。没有预定义的回合奖励阈值。渲染模式可以是`"human"`或`"rgb_array"`。

我们使用`"human"`模式进行渲染。与`Gym`的经典用法不同，我们需要在调用`env.reset()`初始化渲染资源之前调用`env.render(mode="human")`，此时会弹出一个新窗口来显示动态画面。我们也可以使用代码16.1来调整相机。代码16.1使用`part_name, robot_name = p.getBodyInfo(body_id)`获取每个部件，然后找到躯干的ID，接着获取躯干的位置。然后我们调整相机，使其与物体的距离为2，偏航角为0（即正对物体），俯仰角为20，意味着它略微向下看物体。

### 代码16.1 调整相机

`HumanoidBulletEnv-v0_ClosedForm_demo.ipynb`

```
def adjust_camera():
    distance, yaw, pitch = 2, 0, -20
    num_bodies = p.getNumBodies()
    torse_ids = [body_id for body_id in range(num_bodies) if
                 p.getBodyInfo(body_id)[0].decode("ascii") == "torso"]
    torse_id = torse_ids[0]
    position, orientation = p.getBasePositionAndOrientation(torse_id)
    p.resetDebugVisualizerCamera(distance, yaw, pitch, position)
```

### 跨学科参考16.3

**旋转运动学：主轴与欧拉角**

在旋转运动学中，运动物体或观测者可以使用其朝向来确定主轴。对于行走或奔跑的人、汽车或飞机等运动物体，我们可以将该物体替换为一个面向运动方向的人。对于相机等观测者，我们可以将观测者替换为一个面向运动方向的人。经过这样的替换，我们可以将前后轴定义为纵轴，左右轴定义为横轴，上下轴定义为垂直轴，如图16.5所示。相应地，我们可以进一步定义一组欧拉角来确定旋转位置。一组欧拉角包括偏航角、俯仰角和滚转角。

代码16.2展示了一个交互和可视化的例子。为了像动画一样可视化，在每次交互后添加了0.02秒的暂停。本书的`GitHub`也提供了一个智能体，该智能体维护一个全连接神经网络，其输入是观测，输出是动作。这个智能体表现良好：平均回合奖励约为3000，人形机器人可以有效地行走。

### 代码16.2 可视化与环境的交互

`HumanoidBulletEnv-v0_ClosedForm_demo.ipynb`

```
def play_episode(env, agent, seed=None, mode=None, render=False):
    if render:
        env.render(mode="human")
    observation, _ = env.reset(seed=seed)
    reward, terminated, truncated = 0., False, False
    agent.reset(mode=mode)
    episode_reward, elapsed_steps = 0., 0
    while True:
        if render:
            adjust_camera()
            env.render(mode="human")
            time.sleep(0.02)
        action = agent.step(observation, reward, terminated)
        if terminated or truncated:
            break

        observation, reward, terminated, truncated, _ = env.step(action)
        episode_reward += reward
        elapsed_steps += 1
    agent.close()
    return episode_reward, elapsed_steps
```

#### 16.4.2 使用 BC 进行模仿学习

本节实现`BC`算法。由于任务的动作空间是连续的，我们可以将`BC`算法转化为一个常规的回归问题。在回归中，特征是状态，而目标是动作。训练的目标是最小化均方误差。

代码16.3中的`SAReplayer`类存储了回归所需的状态-动作对，因此它是`BC`的经验回放器。

**代码16.3 用于状态-动作对的经验回放器**

`HumanoidBulletEnv-v0_BC_tf.ipynb`

```python
class SAReplayer:
    def __init__(self):
        self.fields = ['state', 'action']
        self.data = {field: [] for field in self.fields}
        self.memory = pd.DataFrame()

    def store(self, *args):
        for field, arg in zip(self.fields, args):
            self.data[field].append(arg)

    def sample(self, size=None):
        if len(self.memory) < len(self.data[self.fields[0]]):
            self.memory = pd.DataFrame(self.data, columns=self.fields)
        if size is None:
            indices = self.memory.index
        else:
            indices = np.random.choice(self.memory.index, size=size)
        return (np.stack(self.memory.loc[indices, field]) for field in
                self.fields)
```

代码16.4和16.5实现了`BC`智能体。智能体的构造函数不仅接受一个环境对象`env`，还接受一个专家策略智能体`expert_agent`。本书的`GitHub`仓库中提供了专家策略的实现。调用带参数`mode='expert'`的成员函数`reset()`可以进入专家模式。在专家模式下，成员函数`step()`使用`expert_agent`来决策，并将输入的状态和输出的动作保存到回放器中。在回合结束时，保存的状态-动作对被用来训练神经网络。

**代码16.4 BC智能体（TensorFlow版本）**

`HumanoidBulletEnv-v0_BC_tf.ipynb`

```python
class BCAgent:
    def __init__(self, env, expert_agent):
        self.expert_agent = expert_agent

        state_dim = env.observation_space.shape[0]
        action_dim = env.action_space.shape[0]

        self.net = self.build_net(input_size=state_dim,
                hidden_sizes=[256, 128], output_size=action_dim)

    def build_net(self, input_size=None, hidden_sizes=None, output_size=1,
            activation=nn.relu, output_activation=None,
            loss=losses.mse, learning_rate=0.001):
        model = keras.Sequential()
        for hidden_size in hidden_sizes:
            model.add(layers.Dense(units=hidden_size,
                                   activation=activation))
        model.add(layers.Dense(units=output_size,
                               activation=output_activation))
        optimizer = optimizers.Adam(learning_rate)
        model.compile(optimizer=optimizer, loss=loss)
        return model

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'expert':
            self.expert_agent.reset(mode)
            self.expert_replayer = SAReplayer()

    def step(self, observation, reward, terminated):
        if self.mode == 'expert':
            action = expert_agent.step(observation, reward, terminated)
            self.expert_replayer.store(observation, action)
        else:
            action = self.net(observation[np.newaxis])[0]
        return action

    def close(self):
        if self.mode == 'expert':
            self.expert_agent.close()
            for _ in range(10):
                self.learn()

    def learn(self):
        states, actions = self.expert_replayer.sample(1024)
        self.net.fit(states, actions, verbose=0)

agent = BCAgent(env, expert_agent)
```

**代码16.5 BC智能体（PyTorch版本）**

`HumanoidBulletEnv-v0_BC_torch.ipynb`
