
```python
class TD3Agent:
    def __init__(self, env):
        state_dim = env.observation_space.shape[0]
        self.action_dim = env.action_space.shape[0]
        self.action_low = env.action_space.low
        self.action_high = env.action_space.high
        self.gamma = 0.99

        self.replayer = DQNReplayer(20000)

        self.actor_evaluate_net = self.build_net(
            input_size=state_dim, hidden_sizes=[32, 64],
            output_size=self.action_dim, output_activation=nn.tanh)
        self.actor_target_net = models.clone_model(self.actor_evaluate_net)
        self.actor_target_net.set_weights(
            self.actor_evaluate_net.get_weights())

        self.critic0_evaluate_net = self.build_net(
            input_size=state_dim+self.action_dim, hidden_sizes=[64, 128])
        self.critic0_target_net = models.clone_model(self.critic0_evaluate_net)
        self.critic0_target_net.set_weights(
            self.critic0_evaluate_net.get_weights())

        self.critic1_evaluate_net = self.build_net(
            input_size=state_dim+self.action_dim, hidden_sizes=[64, 128])
        self.critic1_target_net = models.clone_model(self.critic1_evaluate_net)
        self.critic1_target_net.set_weights(
            self.critic1_evaluate_net.get_weights())

    def build_net(self, input_size=None, hidden_sizes=None, output_size=1,
                 activation=nn.relu, output_activation=None,
                 loss=losses.mse, learning_rate=0.001):
        model = keras.Sequential()
        for layer, hidden_size in enumerate(hidden_sizes):
            kwargs = {'input_shape' : (input_size,)} if layer == 0 else {}
            model.add(layers.Dense(units=hidden_size,
                activation=activation, **kwargs))
        model.add(layers.Dense(units=output_size,
            activation=output_activation))
        optimizer = optimizers.Adam(learning_rate)
        model.compile(optimizer=optimizer, loss=loss)
        return model

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []
            self.noise = OrnsteinUhlenbeckProcess(np.zeros((self.action_dim,)))

    def step(self, observation, reward, terminated):
        if self.mode == 'train' and self.replayer.count < 3000:
            action = np.random.uniform(self.action_low, self.action_high)
        else:
            action = self.actor_evaluate_net.predict(observation[np.newaxis],
                verbose=0)[0]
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
        average_weights = [(1. - learning_rate) * t + learning_rate * e for
                t, e in zip(target_net.get_weights(),
                evaluate_net.get_weights())]
        target_net.set_weights(average_weights)

    def learn(self):
        # 经验回放
        states, actions, rewards, next_states, terminateds = \
            self.replayer.sample(64)
        state_tensor = tf.convert_to_tensor(states, dtype=tf.float32)

        # 更新 critic
        next_actions = self.actor_target_net.predict(next_states, verbose=0)
        next_noises = np.random.normal(0, 0.2, size=next_actions.shape)
        next_actions = (next_actions + next_noises).clip(self.action_low,
            self.action_high)
        state_actions = np.hstack([states, actions])
        next_state_actions = np.hstack([next_states, next_actions])
        next_q0s = self.critic0_target_net.predict(next_state_actions,
            verbose=0)[:, 0]
        next_q1s = self.critic1_target_net.predict(next_state_actions,
            verbose=0)[:, 0]
        next_qs = np.minimum(next_q0s, next_q1s)
        targets = rewards + (1. - terminateds) * self.gamma * next_qs
        self.critic0_evaluate_net.fit(state_actions, targets[:, np.newaxis],
            verbose=0)
        self.critic1_evaluate_net.fit(state_actions, targets[:, np.newaxis],
            verbose=0)

        # 更新 actor
        with tf.GradientTape() as tape:
            action_tensor = self.actor_evaluate_net(state_tensor)
            state_action_tensor = tf.concat([state_tensor, action_tensor],
                axis=1)
            q_tensor = self.critic0_evaluate_net(state_action_tensor)
            loss_tensor = -tf.reduce_mean(q_tensor)
        grad_tensors = tape.gradient(loss_tensor,
            self.actor_evaluate_net.variables)
        self.actor_evaluate_net.optimizer.apply_gradients(zip(
            grad_tensors, self.actor_evaluate_net.variables))

        self.update_net(self.critic0_target_net, self.critic0_evaluate_net)
        self.update_net(self.critic1_target_net, self.critic1_evaluate_net)
        self.update_net(self.actor_target_net, self.actor_evaluate_net)


agent = TD3Agent(env)
```

### 代码 9.5 TD3 智能体（PyTorch 版本）

`Pendulum-v1_TD3_torch.ipynb`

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
```

## 9 DPG：确定性策略梯度
