
# A2C

[[论文](https://arxiv.org/abs/1602.01783)|[代码](https://github.com/openai/baselines/blob/master/baselines/a2c/a2c.py)]

**A2C** 是 A3C 的同步、确定性版本；这就是为什么它被命名为“A2C”，第一个“A”（“异步”）被移除。在 A3C 中，每个代理独立与全局参数交流，因此有时线程特定代理可能会使用不同版本的策略，因此聚合更新可能不是最优的。为了解决不一致性，A2C 中的协调员会等待所有并行执行者完成工作，然后在下一次迭代中，所有并行执行者从相同的策略开始。同步的梯度更新使训练更加连贯，可能使收敛速度更快。

已经显示 A2C 能够更有效地利用 GPU，并且在使用大批量大小时能够达到与 A3C 相同或更好的性能。

![](img/3ee668004dd949c7fbc4b03b52fd316c.png)

图 2. A3C 与 A2C 的架构对比。

## DPG

[[论文](https://hal.inria.fr/file/index/docid/938992/filename/dpg-icml2014.pdf)|[代码](https://github.com/openai/baselines/blob/master/baselines/a2c/a2c.py)]

在上述描述的方法中，策略函数 $\pi(. \vert s)$ 总是被建模为在当前状态下给定动作 $\mathcal{A}$ 的概率分布，因此它是*随机的*。**确定性策略梯度（DPG）** 相反将策略建模为确定性决策：$a = \mu(s)$。这可能看起来很奇怪 — 当输出单个动作时，你如何计算动作概率的梯度呢？让我们一步一步来看。

刷新一下一些符号以便讨论：

+   $\rho_0(s)$：初始状态分布
+   $\rho^\mu(s \to s’, k)$：从状态 s 开始，经过策略 $\mu$ 移动 k 步后到达状态 s’ 的访问概率密度。
+   $\rho^\mu(s’)$：折扣状态分布，定义为 $\rho^\mu(s’) = \int_\mathcal{S} \sum_{k=1}^\infty \gamma^{k-1} \rho_0(s) \rho^\mu(s \to s’, k) ds$。

要优化的目标函数列如下：

$$ J(\theta) = \int_\mathcal{S} \rho^\mu(s) Q(s, \mu_\theta(s)) ds $$

**确定性策略梯度定理**：现在是计算梯度的时候了！根据链式法则，我们首先对 Q 关于动作 a 求梯度，然后对确定性策略函数 $\mu$ 关于 $\theta$ 求梯度：

$$ \begin{aligned} \nabla_\theta J(\theta) &= \int_\mathcal{S} \rho^\mu(s) \nabla_a Q^\mu(s, a) \nabla_\theta \mu_\theta(s) \rvert_{a=\mu_\theta(s)} ds \\ &= \mathbb{E}_{s \sim \rho^\mu} [\nabla_a Q^\mu(s, a) \nabla_\theta \mu_\theta(s) \rvert_{a=\mu_\theta(s)}] \end{aligned} $$

我们可以将确定性策略视为随机策略的*特殊情况*，当概率分布仅包含一个极端非零值的动作时。实际上，在 DPG [论文](https://hal.inria.fr/file/index/docid/938992/filename/dpg-icml2014.pdf) 中，作者已经表明，如果将随机策略 $\pi_{\mu_\theta, \sigma}$ 重新参数化为确定性策略 $\mu_\theta$ 和变化变量 $\sigma$，当 $\sigma=0$ 时，随机策略最终等效于确定性情况。与确定性策略相比，我们期望随机策略需要更多样本，因为它整合了整个状态和动作空间的数据。

确定性策略梯度定理可以嵌入常见的策略梯度框架中。

让我们考虑一个基于策略的演员-评论家算法的示例来展示该过程。在每次策略的演员-评论家迭代中，两个动作被确定性地采取 $a = \mu_\theta(s)$，并且对策略参数的 [SARSA](https://lilianweng.github.io/posts/2018-02-19-rl-overview/#sarsa-on-policy-td-control) 更新依赖于我们刚刚计算的新梯度：

$$ \begin{aligned} \delta_t &= R_t + \gamma Q_w(s_{t+1}, a_{t+1}) - Q_w(s_t, a_t) & \small{\text{; SARSA 中的 TD 误差}}\\ w_{t+1} &= w_t + \alpha_w \delta_t \nabla_w Q_w(s_t, a_t) & \\ \theta_{t+1} &= \theta_t + \alpha_\theta \color{red}{\nabla_a Q_w(s_t, a_t) \nabla_\theta \mu_\theta(s) \rvert_{a=\mu_\theta(s)}} & \small{\text{; 确定性策略梯度定理}} \end{aligned} $$

然而，除非环境中有足够的噪音，由于策略的确定性，很难保证足够的 [探索](https://lilianweng.github.io/posts/2018-02-19-rl-overview/#exploration-exploitation-dilemma)。我们可以将噪音添加到策略中（具有讽刺意味的是，这使其变得非确定性！）或者通过遵循不同的随机行为策略进行离策略学习来收集样本。

换句话说，在离策略方法中，训练轨迹由随机策略 $\beta(a \vert s)$ 生成，因此状态分布遵循相应的折扣状态密度 $\rho^\beta$：

$$ \begin{aligned} J_\beta(\theta) &= \int_\mathcal{S} \rho^\beta Q^\mu(s, \mu_\theta(s)) ds \\ \nabla_\theta J_\beta(\theta) &= \mathbb{E}_{s \sim \rho^\beta} [\nabla_a Q^\mu(s, a) \nabla_\theta \mu_\theta(s) \rvert_{a=\mu_\theta(s)} ] \end{aligned} $$

请注意，由于策略是确定性的，我们只需要 $Q^\mu(s, \mu_\theta(s))$ 而不是 $\sum_a \pi(a \vert s) Q^\pi(s, a)$ 作为给定状态 s 的估计奖励。在具有随机策略的离策略方法中，通常使用重要性采样来纠正行为和目标策略之间的不匹配，就像我们在上文中描述的那样。然而，由于确定性策略梯度消除了对动作的积分，我们可以避免重要性采样。

## DDPG

[[论文](https://arxiv.org/pdf/1509.02971.pdf)|[代码](https://github.com/openai/baselines/tree/master/baselines/ddpg)]

**DDPG**（[Lillicrap 等人，2015](https://arxiv.org/pdf/1509.02971.pdf)），简称 **Deep Deterministic Policy Gradient**，是一种无模型的离策略 actor-critic 算法，将 DPG 与 [DQN](https://lilianweng.github.io/posts/2018-02-19-rl-overview/#deep-q-network) 结合起来。回想一下，DQN（Deep Q-Network）通过经验重放和冻结目标网络稳定了 Q 函数的学习。原始的 DQN 在离散空间中工作，而 DDPG 通过 actor-critic 框架将其扩展到连续空间，同时学习确定性策略。

为了更好地进行探索，通过添加噪音 $\mathcal{N}$ 构建了一个探索策略 $\mu’$：

$$ \mu'(s) = \mu_\theta(s) + \mathcal{N} $$

另外，DDPG 对 actor 和 critic 的参数进行软更新（“保守策略迭代”），其中 $\tau \ll 1$：$\theta’ \leftarrow \tau \theta + (1 - \tau) \theta’$。这样，目标网络的值被限制为缓慢变化，与 DQN 设计不同，DQN 中目标网络在一段时间内保持冻结。

论文中一个特别有用的细节是如何规范低维特征的不同物理单位。例如，设计一个模型来学习以机器人的位置和速度作为输入的策略；这些物理统计数据本质上是不同的，即使是相同类型的统计数据在多个机器人之间也可能有很大差异。[批归一化](http://proceedings.mlr.press/v37/ioffe15.pdf)被应用来通过在一个小批量样本中规范化每个维度来修复这个问题。

![](img/d7e957ea93bf40f96411e9800ec6b613.png)

图 3. DDPG 算法（图片来源：[Lillicrap 等人，2015](https://arxiv.org/pdf/1509.02971.pdf)）

## D4PG

[[论文](https://openreview.net/forum?id=SyZipzbCb)|代码（搜索“github d4pg”就会看到一些。）]

**分布式分布式 DDPG（D4PG）** 对 DDPG 进行了一系列改进，使其以分布方式运行。

(1) **分布式评论家**：评论家将期望的 Q 值估计为一个由 $w$ 参数化的分布 $Z_w$ 的随机变量，因此 $Q_w(s, a) = \mathbb{E} Z_w(x, a)$。学习分布参数的损失是最小化两个分布之间的距离的某种度量 — 分布式 TD 误差：$L(w) = \mathbb{E}[d(\mathcal{T}_{\mu_\theta}, Z_{w’}(s, a), Z_w(s, a)]$，其中 $\mathcal{T}_{\mu_\theta}$ 是 Bellman 算子。

确定性策略梯度更新如下：

$$ \begin{aligned} \nabla_\theta J(\theta) &\approx \mathbb{E}_{\rho^\mu} [\nabla_a Q_w(s, a) \nabla_\theta \mu_\theta(s) \rvert_{a=\mu_\theta(s)}] & \scriptstyle{\text{; DPG 中的梯度更新}} \\ &= \mathbb{E}_{\rho^\mu} [\mathbb{E}[\nabla_a Z_w(s, a)] \nabla_\theta \mu_\theta(s) \rvert_{a=\mu_\theta(s)}] & \scriptstyle{\text{; Q 值分布的期望。}} \end{aligned} $$

(2) **$N$ 步回报**：在计算 TD 误差时，D4PG 计算 $N$ 步 TD 目标，而不是一步，以纳入更多未来步骤的奖励。因此，新的 TD 目标是：

$$ r(s_0, a_0) + \mathbb{E}[\sum_{n=1}^{N-1} r(s_n, a_n) + \gamma^N Q(s_N, \mu_\theta(s_N)) \vert s_0, a_0 ] $$

(3) **多分布式并行执行者**：D4PG 利用 $K$ 个独立执行者并行收集经验，并将数据输入相同的重播缓冲区。

(4) **优先经验重播（[PER](https://arxiv.org/abs/1511.05952)）**：最后一项修改是从大小为 $R$ 的重播缓冲区中以非均匀概率 $p_i$ 进行抽样。这样，样本 $i$ 被选中的概率为 $(Rp_i)^{-1}$，因此重要性权重为 $(Rp_i)^{-1}$。

![](img/71a5150ac141cde2038e55c8255ddf62.png)

图 4. D4PG 算法（图片来源：[Barth-Maron 等人，2018](https://openreview.net/forum?id=SyZipzbCb)）；请注意，在原始论文中，变量字母的选择与帖子中略有不同；即我使用 $\mu(.)$ 来表示确定性策略，而不是 $\pi(.)$。

## MADDPG

[[论文](https://arxiv.org/pdf/1706.02275.pdf)|[代码](https://github.com/openai/maddpg)]

**多智能体 DDPG**（**MADDPG**）（[Lowe 等人，2017](https://arxiv.org/pdf/1706.02275.pdf)）将 DDPG 扩展到一个环境中，多个代理协调完成任务，只有局部信息。从一个代理的角度来看，环境是非静态的，因为其他代理的策略很快就会升级并保持未知。MADDPG 是一个演员-评论家模型，专门重新设计用于处理这种不断变化的环境和代理之间的交互。

问题可以在多智能体版本的 MDP 中形式化，也称为 *马尔可夫博弈*。MADDPG 被提出用于部分可观察的马尔可夫博弈。假设总共有 N 个代理，具有一组状态 $\mathcal{S}$。每个代理拥有一组可能的动作，$\mathcal{A}_1, \dots, \mathcal{A}_N$，以及一组观察，$\mathcal{O}_1, \dots, \mathcal{O}_N$。状态转移函数涉及所有状态、动作和观察空间 $\mathcal{T}: \mathcal{S} \times \mathcal{A}_1 \times \dots \mathcal{A}_N \mapsto \mathcal{S}$。每个代理的随机策略只涉及自己的状态和动作：$\pi_{\theta_i}: \mathcal{O}_i \times \mathcal{A}_i \mapsto [0, 1]$，给定自己的观察，动作的概率分布，或确定性策略：$\mu_{\theta_i}: \mathcal{O}_i \mapsto \mathcal{A}_i$。

让 $\vec{o} = {o_1, \dots, o_N}$，$\vec{\mu} = {\mu_1, \dots, \mu_N}$，策略由 $\vec{\theta} = {\theta_1, \dots, \theta_N}$ 参数化。

MADDPG 中的评论家学习一个集中的动作值函数 $Q^\vec{\mu}_i(\vec{o}, a_1, \dots, a_N)$，其中 $a_1 \in \mathcal{A}_1, \dots, a_N \in \mathcal{A}_N$ 是所有代理的动作。每个 $Q^\vec{\mu}_i$ 都是独立学习的，因此多个代理可以具有任意的奖励结构，包括在竞争环境中的冲突奖励。同时，多个演员，每个代理一个，正在探索并独立升级策略参数 $\theta_i$。

**演员更新**：

$$ \nabla_{\theta_i} J(\theta_i) = \mathbb{E}_{\vec{o}, a \sim \mathcal{D}} [\nabla_{a_i} Q^{\vec{\mu}}_i (\vec{o}, a_1, \dots, a_N) \nabla_{\theta_i} \mu_{\theta_i}(o_i) \rvert_{a_i=\mu_{\theta_i}(o_i)} ] $$

其中 $\mathcal{D}$ 是用于经验重放的内存缓冲区，包含多个剧集样本 $(\vec{o}, a_1, \dots, a_N, r_1, \dots, r_N, \vec{o}’)$ — 给定当前观察 $\vec{o}$，代理执行动作 $a_1, \dots, a_N$ 并获得奖励 $r_1, \dots, r_N$，导致新观察 $\vec{o}’$。

**评论家更新**：

$$ \begin{aligned} \mathcal{L}(\theta_i) &= \mathbb{E}_{\vec{o}, a_1, \dots, a_N, r_1, \dots, r_N, \vec{o}'}[ (Q^{\vec{\mu}}_i(\vec{o}, a_1, \dots, a_N) - y)² ] & \\ \text{其中 } y &= r_i + \gamma Q^{\vec{\mu}'}_i (\vec{o}', a'_1, \dots, a'_N) \rvert_{a'_j = \mu'_{\theta_j}} & \scriptstyle{\text{; TD 目标！}} \end{aligned} $$

其中 $\vec{\mu}’$ 是具有延迟软更新参数的目标策略。

如果在评论家更新期间策略 $\vec{\mu}$ 是未知的，我们可以要求每个代理学习和演变其它代理的近似策略。使用近似策略，MADDPG 仍然可以高效学习，尽管推断的策略可能不准确。

为了减少环境中竞争或合作代理之间互动引起的高方差，MADDPG 提出了一个额外的元素 - *策略集合*：

1.  为一个代理训练 K 个策略；
2.  为剧集展开选择一个随机策略；
3.  采用这 K 个策略的集合进行梯度更新。

总之，MADDPG 在 DDPG 的基础上增加了三个额外的要素，使其适应多智能体环境：

+   中心化评论家 + 分散化演员；
+   演员可以使用其他代理的估计策略进行学习；
+   策略集合对于减少方差是有益的。

![](img/8c1a156d8eae7445d87906d636c23bf6.png)

图 5. MADDPG 的架构设计。（图片来源：[Lowe 等，2017](https://arxiv.org/pdf/1706.02275.pdf)）

## TRPO

[[论文](https://arxiv.org/pdf/1502.05477.pdf)|[代码](https://github.com/openai/baselines/tree/master/baselines/trpo_mpi)]
