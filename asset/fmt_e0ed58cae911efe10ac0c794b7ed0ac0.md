
```python
156             expert_state_action_tensor)
157         novel_score_tensor = self.discriminator_net(novel_state_action_tensor)
158         expert_loss_tensor = self.discriminator_loss(
159             expert_score_tensor, torch.zeros_like(expert_score_tensor))
160         novel_loss_tensor = self.discriminator_loss(
161             novel_score_tensor, torch.ones_like(novel_score_tensor))
162         discriminator_loss_tensor = expert_loss_tensor + novel_loss_tensor
163         self.discriminator_optimizer.zero_grad()
164         discriminator_loss_tensor.backward()
165         self.discriminator_optimizer.step()
166 
167         # 更新 actor
168         ln_pi_tensor = self.get_ln_prob_tensor(state_tensor, action_tensor)
169         surrogate_advantage_tensor = torch.exp(ln_pi_tensor - \
170             ln_old_prob_tensor) * advantage_tensor
171         clip_times_advantage_tensor = 0.1 * surrogate_advantage_tensor
172         max_surrogate_advantage_tensor = advantage_tensor + \
173             torch.where(advantage_tensor > 0.,
174             clip_times_advantage_tensor, -clip_times_advantage_tensor)
175         clipped_surrogate_advantage_tensor = torch.min(
176             surrogate_advantage_tensor, max_surrogate_advantage_tensor)
177         actor_loss_tensor = -clipped_surrogate_advantage_tensor.mean()
178         self.actor_optimizer.zero_grad()
179         actor_loss_tensor.backward()
180         self.actor_optimizer.step()
181 
182         # 更新 critic
183         pred_tensor = self.critic_net(state_tensor)
184         critic_loss_tensor = self.critic_loss(pred_tensor, return_tensor)
185         self.critic_optimizer.zero_grad()
186         critic_loss_tensor.backward()
187         self.critic_optimizer.step()
188 
189 
190 agent = GAILPPOAgent(env, expert_agent)
```

该智能体与环境的交互再次使用代码 1.3。

## 16.5 总结

- 逆强化学习（IRL）学习奖励模型（RM）。
- 基于偏好的强化学习（PbRL）从偏好数据中学习。
- 基于人类反馈的强化学习（RLHF）从人类提供的数据中学习。
- 模仿学习（IL）没有直接的奖励信号。IL 从专家策略与环境之间的交互中学习。
- 行为克隆（BC）算法试图最大化专家策略数据集的似然度。它本质上最小化专家策略与模仿策略之间的 KL 散度。
- 对抗性模仿学习更有可能减少复合误差。
- 生成对抗模仿学习（GAIL）算法使用生成对抗网络（GAN）中的判别网络。它本质上优化专家策略与模仿策略之间的 JS 散度。
- 生成式预训练 Transformer（GPT）使用 BC、RLHF、PbRL 和 IRL 进行训练。

## 16.6 练习

### 16.6.1 多项选择题

16.1 关于 IL，选择正确的选项：（ ）
A. 在 IL 任务中，智能体无法直接从环境中获得奖励。
B. 在 IL 任务中，智能体无法直接从环境中获得观测。
C. 在 IL 任务中，智能体无法直接从环境中获得状态。

16.2 关于 IL，选择正确的选项：（ ）
A. BC 算法试图最小化模仿策略与专家策略之间的总变差距离。对抗性 IL 试图最小化从模仿策略到专家策略的 JS 散度。
B. BC 算法试图最小化从模仿策略到专家策略的 JS 散度。对抗性 IL 试图最小化从模仿策略到专家策略的 KL 散度。
C. BC 算法试图最小化从模仿策略到专家策略的 KL 散度。对抗性 IL 试图最小化从模仿策略到专家策略的 JS 散度。

16.3 关于 BC，选择正确的选项：（ ）
A. BC 算法需要环境的数学模型作为输入。
B. BC 算法需要专家策略的数学模型作为输入。
C. BC 算法需要能够获取专家策略与环境之间的交互经验。

16.4 关于 GAIL，选择正确的选项：（ ）
A. GAIL 引入了 GAN 中的生成网络。
B. GAIL 引入了 GAN 中的判别网络。
C. GAIL 引入了 GAN 中的生成网络和判别网络。

16.5 关于 GPT 的训练过程，选择正确的选项：（ ）
A. 它使用 RLHF，其中反馈是偏好数据。
B. 它使用人类提供的奖励信号来训练奖励模型，因此它是一种 IRL 算法。
C. 它使用行为克隆算法，这是一种 RL 算法。

16.6 关于 GPT 的训练过程，选择正确的选项：（ ）
A. RLHF 用于学习价值。
B. RLHF 用于学习策略。
C. RLHF 用于学习奖励。

### 16.6.2 编程题

**16.7** 使用本章的方法解决 PyBullet 任务 `Walker2DBulletEnv-v0`。由于 IL 算法无法直接从环境中获得奖励信号，因此不要求你的智能体超过预定义的奖励阈值。可以在 GitHub 上找到专家策略。

### 16.6.3 模拟面试

**16.8** 什么是 RLHF？RLHF 中可以使用哪些形式的反馈？

**16.9** 你能简要介绍一下 GPT 是如何训练的吗？

**16.10** 什么是模仿学习？IL 可以用于哪些应用？你能给出一个 IL 的用例示例吗？

**16.11** 什么是 GAIL？GAIL 和 GAN 之间是什么关系？
