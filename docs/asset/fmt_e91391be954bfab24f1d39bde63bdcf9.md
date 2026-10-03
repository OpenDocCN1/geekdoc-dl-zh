
# 代码 8.4 优势 Actor-Critic 智能体（PyTorch 版本）

`Acrobot-v1_AdvantageActorCritic_torch.ipynb`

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

        # 计算 TD 误差
        next_v_tensor = self.critic_net(next_state_tensor)
        target_tensor = reward + (1. - terminated) * self.gamma * next_v_tensor
        v_tensor = self.critic_net(state_tensor)
        td_error_tensor = target_tensor - v_tensor

        # 更新 actor
        pi_tensor = self.actor_net(state_tensor)[0, action]
        logpi_tensor = torch.log(pi_tensor.clamp(1e-6, 1.))
        actor_loss_tensor = -(self.discount * td_error_tensor *
                             logpi_tensor).squeeze()
        self.actor_optimizer.zero_grad()
        actor_loss_tensor.backward(retain_graph=True)
        self.actor_optimizer.step()

        # 更新 critic
        pred_tensor = self.critic_net(state_tensor)
        critic_loss_tensor = self.critic_loss(pred_tensor, target_tensor)
        self.critic_optimizer.zero_grad()
        critic_loss_tensor.backward()
        self.critic_optimizer.step()

agent = AdvantageActorCriticAgent(env)
```

# 代码 8.5 资格迹 Actor-Critic 智能体（TensorFlow 版本）

`Acrobot-v1_EligibilityTraceAC_tf.ipynb`

```python
class AdvantageActorCriticAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99

        self.actor_net = self.build_net(hidden_sizes=[100,],
                                       output_size=self.action_n, output_activation=nn.softmax,
                                       loss=losses.categorical_crossentropy,
                                       learning_rate=0.0001)
        self.critic_net = self.build_net(hidden_sizes=[100,],
                                         learning_rate=0.0002)

    def build_net(self, hidden_sizes, output_size=1,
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
        if self.mode == 'train':
            self.trajectory = []
            self.discount = 1.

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
        v = self.critic_net.predict(states, verbose=0)
        next_v = self.critic_net.predict(next_state[np.newaxis], verbose=0)
        target = reward + (1. - terminated) * self.gamma * next_v
        td_error = target - v

        # 更新 actor
        state_tensor = tf.convert_to_tensor(states, dtype=tf.float32)
        with tf.GradientTape() as tape:
            pi_tensor = self.actor_net(state_tensor)[0, action]
            logpi_tensor = tf.math.log(tf.clip_by_value(pi_tensor, 1e-6, 1.))
            loss_tensor = -self.discount * td_error * logpi_tensor
        grad_tensors = tape.gradient(loss_tensor, self.actor_net.variables)
        self.actor_net.optimizer.apply_gradients(zip(grad_tensors,
                                                    self.actor_net.variables))

        # 更新 critic
        self.critic_net.fit(states, np.array([[target,]]), verbose=0)

agent = AdvantageActorCriticAgent(env)
```

代码 8.5 和 8.6 展示了资格迹 Actor-Critic 智能体。这里的迹是累积迹。在训练回合开始时，智能体类的成员函数`reset()`会将累积折扣因子重置为 1，资格迹参数重置为 0。
