
# 8.6 案例研究：倒立摆

以下代码展示了优势AC智能体的实现。该智能体包含一个Actor网络（用于选择动作）和一个Critic网络（用于估计状态价值），并通过优势函数（TD误差）来更新策略。

```python
class AdvantageActorCriticAgent:
    def __init__(self, env):
        self.gamma = 0.99

        self.actor_net = self.build_net(
            input_size=env.observation_space.shape[0], hidden_sizes=[100,],
            output_size=env.action_space.n, output_activator=nn.Softmax(1))
        self.actor_optimizer = optim.Adam(self.actor_net.parameters(), 0.0001)
        self.critic_net = self.build_net(
            input_size=env.observation_space.shape[0], hidden_sizes=[100,])
        self.critic_optimizer = optim.Adam(self.critic_net.parameters(),
                                          0.0002)
        self.critic_loss = nn.MSELoss()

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
            self.discount = 1.

    def step(self, observation, reward, terminated):
        state_tensor = torch.as_tensor(observation,
                                       dtype=torch.float).reshape(1, -1)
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

    def learn(self):
        state, _, _, action, next_state, reward, terminated, next_action = \
            self.trajectory[-8:]
        state_tensor = torch.as_tensor(state, dtype=torch.float).unsqueeze(0)
        next_state_tensor = torch.as_tensor(next_state,
                                           dtype=torch.float).unsqueeze(0)
```

在`learn()`方法中，首先计算TD误差，然后分别更新Actor和Critic网络：

```python
# 计算TD误差
next_v_tensor = self.critic_net(next_state_tensor)
target_tensor = reward + (1. - terminated) * self.gamma * next_v_tensor
v_tensor = self.critic_net(state_tensor)
td_error_tensor = target_tensor - v_tensor

# 更新actor
pi_tensor = self.actor_net(state_tensor)[0, action]
logpi_tensor = torch.log(pi_tensor.clamp(1e-6, 1.))
actor_loss_tensor = -(self.discount * td_error_tensor *
                     logpi_tensor).squeeze()
self.actor_optimizer.zero_grad()
actor_loss_tensor.backward(retain_graph=True)
self.actor_optimizer.step()

# 更新critic
pred_tensor = self.critic_net(state_tensor)
critic_loss_tensor = self.critic_loss(pred_tensor, target_tensor)
self.critic_optimizer.zero_grad()
critic_loss_tensor.backward()
self.critic_optimizer.step()
```

创建智能体实例：

```python
agent = AdvantageActorCriticAgent(env)
```

代码8.5和8.6展示了资格迹AC智能体。该迹是累积迹。在训练回合开始时，智能体类的成员函数`reset()`将累积折扣因子重置为1，资格迹参数重置为0。

### 代码8.5 资格迹AC智能体（TensorFlow版本）

`Acrobot-v1_EligibilityTraceAC_tf.ipynb`

```python
class EligibilityTraceActorCriticAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99
        self.actor_lambda = 0.9
        self.critic_lambda = 0.9

        self.actor_net = self.build_net(
            input_size=env.observation_space.shape[0], hidden_sizes=[100,],
            output_size=self.action_n, output_activation=nn.softmax,
            loss=losses.categorical_crossentropy, learning_rate=0.0001)
        self.critic_net = self.build_net(
            input_size=env.observation_space.shape[0],
            hidden_sizes=[100,], learning_rate=0.0002)

    def build_net(self, input_size, hidden_sizes, output_size=1,
                 activation=nn.relu, output_activation=None,
                 loss=losses.mse, learning_rate=0.001):
        model = keras.Sequential()
        for layer, hidden_size in enumerate(hidden_sizes):
            kwargs = {'input_shape': (input_size,)} if layer == 0 else {}
            model.add(layers.Dense(units=hidden_size, activation=activation,
                                  **kwargs))
        model.add(layers.Dense(units=output_size,
                               activation=output_activation))
        optimizer = optimizers.Adam(learning_rate)
        model.compile(optimizer=optimizer, loss=loss)
        return model

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []
            self.discount = 1.
            self.actor_trace_tensors = [0. * weight for weight in
                self.actor_net.get_weights()]
            self.critic_trace_tensors = [0. * weight for weight in
                self.critic_net.get_weights()]

    def step(self, observation, reward, terminated):
        probs = self.actor_net.predict(observation[np.newaxis], verbose=0)[0]
        action = np.random.choice(self.action_n, p=probs)
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                self.learn()
            self.discount *= self.gamma
        return action

    def close(self):
        pass

    def learn(self):
        state, _, _, action, next_state, reward, terminated, _ = \
            self.trajectory[-8:]
        states = state[np.newaxis]
        q = self.critic_net.predict(states, verbose=0)[0, 0]
        next_v = self.critic_net.predict(next_state[np.newaxis],
            verbose=0)[0, 0]
        target = reward + (1. - terminated) * self.gamma * next_v
        td_error = target - q

        # 更新actor
        state_tensor = tf.convert_to_tensor(states, dtype=tf.float32)
        with tf.GradientTape() as tape:
            pi_tensor = self.actor_net(state_tensor)[0, action]
            logpi_tensor = tf.math.log(tf.clip_by_value(pi_tensor, 1e-6, 1.))
        grad_tensors = tape.gradient(logpi_tensor, self.actor_net.variables)
        self.actor_trace_tensors = [self.gamma * self.actor_lambda * trace +
            self.discount * grad for trace, grad in
            zip(self.actor_trace_tensors, grad_tensors)]
        actor_grads = [-td_error * trace for trace in self.actor_trace_tensors]
        actor_grads_and_vars = tuple(zip(actor_grads,
            self.actor_net.variables))
        self.actor_net.optimizer.apply_gradients(actor_grads_and_vars)

        # 更新critic
        with tf.GradientTape() as tape:
            v_tensor = self.critic_net(state_tensor)[0, 0]
        grad_tensors = tape.gradient(v_tensor, self.critic_net.variables)
        self.critic_trace_tensors = [self.gamma * self.critic_lambda * trace +
            grad for trace, grad in
            zip(self.critic_trace_tensors, grad_tensors)]
        critic_grads = [-td_error * trace for trace in
            self.critic_trace_tensors]
        critic_grads_and_vars = tuple(zip(critic_grads,
            self.critic_net.variables))
        self.critic_net.optimizer.apply_gradients(critic_grads_and_vars)


agent = EligibilityTraceActorCriticAgent(env)
```

### 代码8.6 资格迹AC智能体（PyTorch版本）

`Acrobot-v1_EligibilityTraceAC_torch.ipynb`
