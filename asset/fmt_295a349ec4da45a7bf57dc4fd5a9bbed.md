
```python
class SACAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99

        self.replayer = DQNReplayer(100000)

        self.alpha = 0.02

        # 创建 actor
        def sac_loss(y_true, y_pred):
            """
            y_true 是 Q(*, action_n),
            y_pred 是 pi(*, action_n)
            """
            qs = self.alpha * tf.math.xlogy(y_pred, y_pred) - y_pred * y_true
            return tf.reduce_sum(qs, axis=-1)
        self.actor_net = self.build_net(hidden_sizes=[256, 256],
                                       output_size=self.action_n, output_activation=nn.softmax,
                                       loss=sac_loss)

        # 创建 Q 评论家
        self.q0_net = self.build_net(hidden_sizes=[256, 256],
                                     output_size=self.action_n)
        self.q1_net = self.build_net(hidden_sizes=[256, 256],
                                     output_size=self.action_n)

        # 创建 V 评论家
        self.v_evaluate_net = self.build_net(hidden_sizes=[256, 256])
        self.v_target_net = models.clone_model(self.v_evaluate_net)

    def build_net(self, hidden_sizes, output_size=1, activation=nn.relu,
                  output_activation=None, loss=losses.mse, learning_rate=0.0003):
        model = keras.Sequential()
        for hidden_size in hidden_sizes:
            model.add(layers.Dense(units=hidden_size, activation=activation))
        model.add(layers.Dense(units=output_size,
                               activation=output_activation))
        optimizer = optimizers.Adam(learning_rate)
        model.compile(optimizer=optimizer, loss=loss)
        return model

    def reset(self, mode=None):
        self.mode = mode
        if self.mode == 'train':
            self.trajectory = []

    def step(self, observation, reward, terminated):
        probs = self.actor_net.predict(observation[np.newaxis], verbose=0)[0]
        action = np.random.choice(self.action_n, p=probs)
        if self.mode == 'train':
            self.trajectory += [observation, reward, terminated, action]
            if len(self.trajectory) >= 8:
                state, _, _, action, next_state, reward, terminated, _ = \
                    self.trajectory[-8:]
                self.replayer.store(state, action, reward, next_state,
                                   terminated)
            if self.replayer.count >= 500:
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
        states, actions, rewards, next_states, terminateds = \
            self.replayer.sample(128)

        # 更新 actor
        q0s = self.q0_net.predict(states, verbose=0)
        q1s = self.q1_net.predict(states, verbose=0)
        self.actor_net.fit(states, q0s, verbose=0)

        # 更新 V 评论家
        q01s = np.minimum(q0s, q1s)
        pis = self.actor_net.predict(states, verbose=0)
        entropic_q01s = pis * q01s - self.alpha * scipy.special.xlogy(pis, pis)
        v_targets = entropic_q01s.sum(axis=-1)
        self.v_evaluate_net.fit(states, v_targets, verbose=0)

        # 更新 Q 评论家
        next_vs = self.v_target_net.predict(next_states, verbose=0)
        q_targets = rewards[:, np.newaxis] + self.gamma * (1. -
                terminateds[:, np.newaxis]) * next_vs
        np.put_along_axis(q0s, actions.reshape(-1, 1), q_targets, -1)
        np.put_along_axis(q1s, actions.reshape(-1, 1), q_targets, -1)
        self.q0_net.fit(states, q0s, verbose=0)
        self.q1_net.fit(states, q1s, verbose=0)

        # 更新 v 网络
        self.update_net(self.v_target_net, self.v_evaluate_net)

agent = SACAgent(env)
```

### 代码 10.6 SAC 智能体（PyTorch 版本）

`LunarLander-v2_SACwoA_torch.ipynb`
