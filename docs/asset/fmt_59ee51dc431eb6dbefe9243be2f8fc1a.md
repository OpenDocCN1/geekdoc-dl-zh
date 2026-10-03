
训练期间探索的潜在价值与根据智能体可用信息（$Q$-值）采取最佳动作之间的张力被称为探索-利用权衡。智能体是应该利用其当前知识以尽可能表现最佳，还是通过随机行动进行探索？探索可能会在一段时间内导致表现不佳，但它也开启了发现更好状态和行动方式的可能性。另一种表达方式是，如果智能体能够访问最优 $Q$-函数，它应该采取贪婪策略，但在学习 $Q$-函数时，采取贪婪策略可能会阻碍其进步。

管理这种权衡的一种常见方法是从高 $\epsilon$（1.0或接近此值）开始，这样智能体几乎随机行动并快速探索状态-动作空间。由于智能体在训练开始时尚未学到任何东西，因此没有可利用的。随着时间的推移，$\epsilon$ 逐渐衰减，这样经过许多步后，策略有望接近最优策略。随着智能体学习到更好的 $Q$-函数，从而学习到更好的策略，探索的收益减少，智能体应该更贪婪地行动。

在理想情况下，经过一段时间后，智能体将发现最优 $Q$-函数，因此 $\epsilon$ 可以降低到0。在实践中，由于时间有限、连续或高维离散状态空间以及非线性函数近似器，学习到的 $Q$-函数并未完全收敛到最优策略。因此，$\epsilon$ 通常会退火到一个较小的值，例如0.1–0.001，并固定以允许少量的持续探索。

TD学习已被证明对于线性函数近似器会收敛到最优 $Q$-函数 [131, 137]。然而，强化学习的许多近期进展是由引入复杂的非线性函数近似器（如神经网络）推动的，因为它们可以表示更复杂的 $Q$-函数。不幸的是，转向非线性函数近似意味着无法保证TD学习会收敛。对此的完整解释超出了本书的范围；感兴趣的读者应观看Sergey Levine在加州大学伯克利分校CS294课程中关于价值函数学习理论的精彩讲座。$^7$ 幸运的是，实践表明，即使没有这种保证，也可以取得良好的结果 [88, 135]。

### 3.4 SARSA算法

我们现在描述SARSA算法并讨论为什么它是同策略的。

带有 $\epsilon$-贪婪策略的SARSA伪代码在算法3.1中给出。$Q$-函数估计 $\hat{Q}^{\pi}(s, a)$ 由参数为 $\theta$ 的网络参数化，记为 $Q^{\pi_{\theta}}$，因此我们有 $\hat{Q}^{\pi}(s, a) = Q^{\pi_{\theta}}(s, a)$。请注意，$\epsilon$ 的良好起始值和最小值，以及我们衰减 $\epsilon$ 的速率，取决于环境。

```
算法 3.1 SARSA

1: 初始化学习率 $\alpha$
2: 初始化 $\epsilon$
3: 随机初始化网络参数 $\theta$
4: for $m = 1 \dots MAX\_STEPS$ do
5:     使用当前的 $\epsilon$-贪婪策略收集 $N$ 个经验 $(s_i, a_i, r_i, s'_i, a'_i)$
6:     for $i = 1 \dots N$ do
7:         # 计算每个样本的目标 $Q$-值
8:         $y_i = r_i + \delta_{s'_i} \gamma Q^{\pi_{\theta}}(s'_i, a'_i)$，其中如果 $s'_i$ 是终止状态，则 $\delta_{s'_i} = 0$，否则为1
9:     end for
10:    # 计算损失，例如使用MSE
11:    $L(\theta) = \frac{1}{N} \sum_i (y_i - Q^{\pi_{\theta}}(s_i, a_i))^2$
12:    # 更新网络参数
13:    $\theta = \theta - \alpha \nabla_{\theta} L(\theta)$
14:    衰减 $\epsilon$
15: end for
```

#### 3.4.1 同策略算法

SARSA的一个重要特征是它是一个*同策略*算法。回顾第2章，如果用于改进当前策略的信息依赖于用于收集数据的策略，则该算法是同策略的。这可以通过两种方式发生。

首先，用于训练 $Q$-函数的目标值可以依赖于用于生成经验的策略。SARSA就是一个例子，如算法3.1（第7行）所示。目标值 $y_i$ 依赖于在下一个状态 $s'$ 中采取的实际动作 $a'$。实际采取的动作依赖于生成经验的策略——即当前的 $\epsilon$-贪婪策略。

算法可以是同策略的第二种方式是策略正在被直接学习。学习策略涉及改变它，使好的动作更可能发生，差的动作更不可能发生。为了进行这种改进，有必要访问当前策略分配给所采取动作的概率。REINFORCE（第2章）是一个同策略算法的例子，其中策略被直接学习。

SARSA是同策略算法这一事实对可以用于训练 $Q$-函数近似器的经验类型随时间推移具有影响。在每次训练迭代中，只能使用使用当前策略收集的经验。一旦函数近似器的参数更新一次，所有经验都必须丢弃，经验收集过程必须重新开始。即使参数更新很小（在训练神经网络时，单次参数更新通常如此），因为这改变了策略，也是如此。算法3.1明确说明了这一点，因为每个训练迭代 $m$ 都会收集新经验。

为什么在每次迭代中只使用当前策略收集的经验来更新 $Q$-函数很重要？让我们重新审视公式3.14中的SARSA TD更新。

$Q^{\pi_1}(s, a) \approx r + \gamma Q^{\pi_1}(s', a'_1)$

更新的第二项 $\gamma Q^{\pi_1}(s', a'_1)$ 假设 $a'$ 是使用策略 $\pi_1$ 选择的。这源于 $Q$-函数的定义，即假设智能体根据策略 $\pi_1$ 行动时，$(s, a)$ 的预期未来价值。没有使用不同策略生成的经验的空间。

假设我们有一个使用不同策略 $\pi_2$ 生成的样本 $(s, a, r, s', a'_2)$，例如来自训练早期迭代中具有不同 $\theta$ 值（$Q$-函数近似器的参数）的样本。$a'_2$ 不一定与 $a'_1$ 相同。$\pi_2$ 在 $s'$ 中采取的动作可能与当前策略 $\pi_1$ 采取的动作不同。如果是这种情况，那么 $Q^{\pi_1}(s, a)$ 将不会反映在 $\pi_1$ 下在状态 $s$ 采取动作 $a$ 的预期累积未来折扣奖励。

$Q^{\pi_1}_{\text{tar}}(s, a) = r + \gamma Q^{\pi_1}(s', a'_1) \neq r + \gamma Q^{\pi_1}(s', a'_2)$

公式3.15表明，如果使用 $(s, a, r, s', a'_2)$ 而不是 $(s, a, r, s', a'_1)$，那么 $Q^{\pi_1}(s, a)$ 将被错误地更新。这是因为使用了从与当前策略将采取的行动不同的行动路线得出的 $Q$-值估计。

---

*脚注:*

6. 发音为“epsilon-greedy”。

7. 该视频可在 https://youtu.be/k1vNh4rNYec [76] 公开获取。

### 3.5 实现SARSA

本节将引导你完成SARSA算法的实现。首先，我们来看`epsilon_greedy`代码。它决定了SARSA智能体在环境中如何行动。接下来，我们回顾计算目标$Q$值的方法。本节最后介绍网络训练循环，并讨论用于SARSA的`Memory`类。

#### 3.5.1 动作函数：$\varepsilon$-贪婪

动作函数返回智能体在状态$s$下应执行的动作$a$。每个动作函数接收一个`state`（状态）、一个`algorithm`（算法，通过它可以访问神经网络函数近似器）以及智能体的`body`（主体，存储探索变量（如$\varepsilon$）和动作空间的信息）。动作函数返回智能体选择的动作以及该动作被采样的概率分布。对于SARSA，该分布是退化的。所有概率质量都分配给了使$Q$值最大化的动作。

代码3.1中的`epsilon_greedy`包含三个要素：

- 智能体决定是随机行动还是贪婪行动（第5行）。这取决于$\varepsilon$的当前值（第4行）。

- 如果随机行动，则调用`random`动作函数（第6行）。该函数通过在动作上进行均匀随机采样，从动作空间中返回一个动作。

- 如果贪婪行动，则估计`state`中每个动作的$Q$值。选择对应最大$Q$值的动作。这通过调用`default`动作函数来处理（第11-14行）。

关于$Q$函数近似器的一个重要实现细节是，它同时输出特定状态的所有$Q$值。以这种方式构建神经网络来近似$Q$函数，比采用状态和动作作为输入并输出单个值的替代方案更高效。它只需要一次网络前向传播，而不是`action_dim`次。有关构建和初始化不同类型网络的更多细节，请参见第12章。

```python
# sim_lab/agent/algorithm/policy_util.py

def epsilon_greedy(state, algorithm, body):
    epsilon = body.explore_var
    if epsilon > np.random.rand():
        return random(state, algorithm, body)
    else:
        # 返回具有最大Q值的动作
        return default(state, algorithm, body)
```

```python
def default(state, algorithm, body):
    pdparam = calc_pdparam(state, algorithm, body)
    action = sample_action(body.ActionPD, pdparam)
    return action
```

#### 3.5.2 计算Q损失

SARSA算法的下一步是计算$Q$损失。该值用于更新$Q$函数近似器的参数。

在代码3.2中，首先，对于批次中的每个经验，计算智能体在当前状态$s$下所采取动作$a$的$\hat{Q}^{\pi}(s, a)$。这涉及通过价值网络进行一次前向传播，以获取所有$(s, a)$对的$Q$值估计（第11行）。回顾一下，在SARSA版本的贝尔曼方程中，我们使用智能体在下一个状态实际采取的动作来计算$Q_{\text{tar}}^{\pi}(s, a)$。

> $\hat{Q}^{\pi}(s, a) = r + \gamma \hat{Q}^{\pi}(s', a') = Q_{\text{tar}}^{\pi}(s, a)$

因此，我们对下一个状态重复相同的步骤，而不是当前状态（第12-13行）。请注意，我们将目标$Q$值视为固定值，因此我们不计算此步骤的梯度。因此，前向传播是在`torch.no_grad()`上下文中调用的，以防止PyTorch跟踪梯度。

接下来，我们提取两种情况下实际所采取动作的$Q$值估计（第15-16行）。据此，我们可以使用`act_next_q_preds`来估计$Q_{\text{tar}}^{\pi}(s, a)$（第17行）。需要注意处理终止状态，对于终止状态，$Q_{\text{tar}}^{\pi}(s, a)$就是接收到的奖励。这是通过将$\hat{Q}^{\pi}(s', a')$（`act_next_q_preds`）乘以一个独热向量$1 - \text{batch}['\text{dones}']$来实现的，如果状态是终止状态，则该向量为0，否则为1。一旦我们有了当前和目标$Q$值估计（分别是`q_preds`和`act_q_targets`），计算损失就很简单了（第18行）。

需要注意的一个重要元素是，对于每个经验，智能体只接收关于实际所采取动作的信息。因此，它只能学习关于这个动作的知识，而不是其他可用的动作。这就是为什么损失仅使用对应于在当前和下一个状态中所采取动作的值来计算。

##### 代码3.2 SARSA实现：计算$Q$目标和相应的损失

```python
# slm_lab/agent/algorithms/sarsa.py

class SARSA(Algorithm):
    ...

    def calc_q_loss(self, batch):
        '''使用来自适当网络的预测和目标Q值计算Q值损失'''
        states = batch['states']
        next_states = batch['next_states']
        ...
        q_preds = self.net(states)
        with torch.no_grad():
            next_q_preds = self.net(next_states)
        ...
        act_q_preds = q_preds.gather(-1,
            batch['actions'].long().unsqueeze(-1)).squeeze(-1)
        act_next_q_preds = next_q_preds.gather(-1,
            batch['next_actions'].long().unsqueeze(-1)).squeeze(-1)
        act_q_targets = batch['rewards'] + self.gamma * (1 - batch['dones']) *
            act_next_q_preds
        q_loss = self.net.loss_fn(act_q_preds, act_q_targets)
        return q_loss
```

#### 3.5.3 SARSA训练循环

代码3.3中的训练循环如下进行：

1. 在每个时间步，调用`train`，智能体检查是否准备好训练（第10行）。`self.to_train`标志由下一节讨论的内存类设置。

2. 如果到了训练时间，则智能体通过调用`self.sample()`从内存中采样数据（第11行）。对于SARSA算法，一个批次是自上次智能体训练以来收集的所有经验。

3. 计算批次的Q损失（第13行）。

4. 使用Q损失对价值网络参数进行一次更新（第14行）。定义了损失后，PyTorch可以方便地使用自动微分来处理参数更新。

5. 将`self.to_train`重置为0，以确保在智能体再次准备好之前不会被训练（第16行）——也就是说，它已经收集了足够数量的新经验。

6. 使用选定的策略（如线性衰减）更新ε（`explore_var`）（第23行）。

##### 代码3.3 SARSA实现：训练循环

```python
# slm_lab/agent/algorithm/sarsa.py

class SARSA(Algorithm):
    ...
    @lab_api
    def train(self):
        ...
        clock = self.body.env.clock
        if self.to_train == 1:
            batch = self.sample()
            ...
            loss = self.calc_q_loss(batch)
            self.net.train_step(loss, self.optim, self.lr_scheduler,
                                clock=clock, global_net=self.global_net)
            # 重置
            self.to_train = 0
            return loss.item()
        else:
            return np.nan

    @lab_api
    def update(self):
        self.body.explore_var = self.explore_var_scheduler.update(self,
                                self.body.env.clock)
        return self.body.explore_var
```

**总结** 从高层次来看，SARSA的实现有三个主要组成部分。

1. `epsilon_greedy`：定义一种使用当前策略在环境中行动的方法。

2. `calc_q_loss`：使用收集的经验计算Q目标和相应的损失。

3. `train`：使用Q损失对价值网络参数进行一次更新。更新任何相关变量，如`explore_var`（ε）。

#### 3.5.4 在策略批量回放内存

上一节的代码假设当需要训练智能体时，一组包含相关经验的样本对智能体是可用的。我们在SARSA算法类的`train()`函数中通过`self.sample()`看到了这一点。本节将引导你了解如何存储经验，并在智能体需要训练时提供给它们。

存储和检索经验——(s, a, r, s', a')元组——的机制被抽象为第2章介绍的`Memory`类。可用于训练函数近似器的经验类型是所有在策略算法共享的。这些是使用当前策略收集的经验。回顾一下，每个内存类必须实现一个`update`函数，用于将智能体的经验添加到内存中；一个`sample`函数，用于返回一批用于训练的数据；以及一个`reset`函数，用于清空内存。

SARSA是一种时序差分学习算法，因此只需等待下一个时间步，即可使用单个$(s, a, r, s', a')$元组更新算法参数。这使得SARSA可以成为一个*在线*算法。然而，每次更新仅使用一个样本可能噪声很大，因此通常会等待多个时间步，并使用多个经验计算的平均损失来更新算法参数。这被称为批量训练。另一种策略是收集一个或多个完整回合的经验，并一次性使用所有这些数据更新算法参数。这被称为回合制训练。

不同的选择反映了速度与方差之间的权衡。来自多个回合的数据通常方差最小，但算法学习可能更慢，因为参数更新不频繁。使用单个经验进行更新方差最高，但可能导致快速学习。每次更新使用多少经验取决于环境和算法。某些环境可能导致方差极高的数据，此时可能需要大量经验来充分降低方差，以便智能体学习。其他环境可能导致低方差数据；在这种情况下，每次更新的样本数量可以相当少，从而提高潜在的学习速度。
