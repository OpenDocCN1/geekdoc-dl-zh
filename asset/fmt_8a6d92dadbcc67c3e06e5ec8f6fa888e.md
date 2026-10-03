
$$
\nabla \mathcal{J}(\theta) = \mathbb{E}_{\pi_\theta} [\nabla \ln \pi(a \vert s, \theta) Q_\pi(s, a)]
$$

### 强化

强化，也称为蒙特卡洛策略梯度，依赖于 $Q_\pi(s, a)$，通过使用回合样本的 MC 方法估计回报，来更新策略参数 $\theta$。

强化的一个常用变体是从回报 $G_t$ 中减去一个基线值，以减少梯度估计的方差，同时保持偏差不变。例如，一个常见的基线是状态值，如果应用，我们将在梯度上升更新中使用 $A(s, a) = Q(s, a) - V(s)$。

1. 随机初始化 $\theta$
2. 生成一个回合 $S_1, A_1, R_2, S_2, A_2, \dots, S_T$
3. 对于 $t=1, 2, \dots, T$：
   - 估计从时间步 $t$ 开始的回报 $G_t$。
   - $\theta \leftarrow \theta + \alpha \gamma^t G_t \nabla \ln \pi(A_t \vert S_t, \theta)$。

### 演员-评论家

如果值函数除了策略外也被学习，我们将得到演员-评论家算法。

- **评论家**：更新值函数参数 $w$，根据算法的不同，可能是动作值 $Q(a \vert s; w)$ 或状态值 $V(s; w)$。
- **演员**：根据评论家建议的方向更新策略参数 $\theta$，$\pi(a \vert s; \theta)$。

让我们看看它是如何在一个动作值演员-评论家算法中起作用的。

1. 随机初始化 $s, \theta, w$；采样 $a \sim \pi(a \vert s; \theta)$。
2. 对于 $t = 1 \dots T$：
   - 采样奖励 $r_t \sim R(s, a)$ 和下一个状态 $s' \sim P(s' \vert s, a)$。
   - 然后采样下一个动作 $a' \sim \pi(s', a'; \theta)$。
   - 更新策略参数：$\theta \leftarrow \theta + \alpha_\theta Q(s, a; w) \nabla_\theta \ln \pi(a \vert s; \theta)$。
   - 计算时间步 $t$ 的动作值的修正：
     $G_{t:t+1} = r_t + \gamma Q(s', a'; w) - Q(s, a; w)$
     并用它来更新值函数参数：
     $w \leftarrow w + \alpha_w G_{t:t+1} \nabla_w Q(s, a; w)$。
   - 更新 $a \leftarrow a'$ 和 $s \leftarrow s'$。

$\alpha_\theta$ 和 $\alpha_w$ 是用于更新策略和值函数参数的两个学习率。

### A3C

**异步优势演员-评论家**（Mnih 等人，2016），简称 A3C，是一种经典的策略梯度方法，特别关注并行训练。

在 A3C 中，评论家学习状态值函数 $V(s; w)$，而多个执行者并行训练，并不时与全局参数同步。因此，A3C 默认适用于并行训练，即在具有多核 CPU 的一台机器上。

状态值的损失函数是最小化均方误差，$\mathcal{J}_v (w) = (G_t - V(s; w))^2$，我们使用梯度下降找到最优的 $w$。这个状态值函数被用作策略梯度更新中的基准。

这里是算法概述：

1. 我们有全局参数 $\theta$ 和 $w$；类似的线程特定参数 $\theta'$ 和 $w'$。
2. 初始化时间步 $t = 1$。
3. 当 $T \le T_{\text{MAX}}$ 时：
   - 重置梯度：$d\theta = 0$，$dw = 0$。
   - 将线程特定参数与全局参数同步：$\theta' = \theta$，$w' = w$。
   - $t_{\text{start}} = t$ 并获取 $s_t$。
   - 当（$s_t \neq \text{TERMINAL}$）且（$t - t_{\text{start}} \le t_{\text{max}}$）时：
     - 选择动作 $a_t \sim \pi(a_t \vert s_t; \theta')$ 并接收新的奖励 $r_t$ 和新状态 $s_{t+1}$。
     - 更新 $t = t + 1$ 和 $T = T + 1$。
   - 初始化保存回报估计的变量 $R = \begin{cases} 0 & \text{if } s_t \text{ is TERMINAL} \\ V(s_t; w') & \text{otherwise} \end{cases}$。
   - 对于 $i = t-1, \dots, t_{\text{start}}$：
     - $R \leftarrow r_i + \gamma R$；这里 $R$ 是 $G_i$ 的 MC 度量。
     - 累积关于 $\theta'$ 的梯度：$d\theta \leftarrow d\theta + \nabla_{\theta'} \log \pi(a_i \vert s_i; \theta')(R - V(s_i; w'))$；
       累积关于 $w'$ 的梯度：$dw \leftarrow dw + \nabla_{w'} (R - V(s_i; w'))^2$。
   - 同步更新 $\theta$ 使用 $d\theta$，$w$ 使用 $dw$。

A3C 实现了多个代理训练中的并行性。梯度累积步骤（6.2）可以被视为基于小批量的随机梯度更新的改进：$w$ 或 $\theta$ 的值在每个训练线程的独立方向上稍微修正。

## 进化策略

[进化策略](https://en.wikipedia.org/wiki/Evolution_strategy)（ES）是一种模型无关的优化方法。它通过模仿达尔文的物种进化理论中的自然选择来学习最优解。应用 ES 的两个前提条件：（1）我们的解决方案可以自由与环境互动，看看它们是否能解决问题；（2）我们能够计算每个解决方案的**适应度**分数。我们不必了解环境配置来解决问题。

假设我们从一群随机解决方案开始。它们都能够与环境互动，只有具有高适应度分数的候选者才能存活（*在有限资源的竞争中，只有最适者才能生存*）。然后通过重新组合高适应度幸存者的设置（*基因突变*）创建新一代。这个过程重复进行，直到新解决方案足够好。

与我们上面介绍的流行的基于 MDP 的方法非常不同，ES 旨在学习策略参数 $\theta$ 而无需值近似。假设参数 $\theta$ 上的分布是均值为 $\mu$，固定协方差 $\sigma^2 I$ 的[各向同性](https://math.stackexchange.com/questions/1991961/gaussian-distribution-is-isotropic)多元高斯分布。计算 $F(\theta)$ 的梯度：

$$
\begin{aligned}
& \nabla_\theta \mathbb{E}_{\theta \sim N(\mu, \sigma^2)} F(\theta) \\
=& \nabla_\theta \int_\theta F(\theta) \Pr(\theta) && \text{Pr(.)是高斯密度函数。} \\
=& \int_\theta F(\theta) \Pr(\theta) \frac{\nabla_\theta \Pr(\theta)}{\Pr(\theta)} \\
=& \int_\theta F(\theta) \Pr(\theta) \nabla_\theta \log \Pr(\theta) \\
=& \mathbb{E}_{\theta \sim N(\mu, \sigma^2)} [F(\theta) \nabla_\theta \log \Pr(\theta)] && \text{类似于我们进行策略梯度更新的方式。} \\
=& \mathbb{E}_{\theta \sim N(\mu, \sigma^2)} \Big[ F(\theta) \nabla_\theta \log \Big( \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(\theta - \mu)^2}{2 \sigma^2 }} \Big) \Big] \\
=& \mathbb{E}_{\theta \sim N(\mu, \sigma^2)} \Big[ F(\theta) \nabla_\theta \Big( -\log \sqrt{2\pi\sigma^2} - \frac{(\theta - \mu)^2}{2 \sigma^2} \Big) \Big] \\
=& \mathbb{E}_{\theta \sim N(\mu, \sigma^2)} \Big[ F(\theta) \frac{\theta - \mu}{\sigma^2} \Big]
\end{aligned}
$$

我们可以用一个“均值”参数 $\theta$（与上面的 $\theta$ 不同；这个 $\theta$ 是进一步突变的基因），$\epsilon \sim N(0, I)$，因此 $\theta + \epsilon \sigma \sim N(\theta, \sigma^2)$。$\epsilon$ 控制应添加多少高斯噪声以创建突变：

$$
\nabla_\theta \mathbb{E}_{\epsilon \sim N(0, I)} F(\theta + \sigma \epsilon) = \frac{1}{\sigma} \mathbb{E}_{\epsilon \sim N(0, I)} [F(\theta + \sigma \epsilon) \epsilon]
$$

![](img/5f9ce9e6a32c8362b0b11c9ebf5870df.png)

图 9. 一个简单的基于并行进化策略的 RL 算法。并行工作者共享随机种子，以便他们可以用极小的通信带宽重建高斯噪声。（图片来源：Salimans 等人，2017 年。）

ES 作为一个黑盒优化算法，是解决 RL 问题的另一种方法（*在我的原始写作中，我使用了“一个不错的替代方案”这个短语；[Seita](https://danieltakeshi.github.io/)指引我到这个[讨论](https://www.reddit.com/r/MachineLearning/comments/6gke6a/d_requesting_openai_to_justify_the_grandiose/dir9wde/)，因此我更新了我的措辞。*）。它具有一些良好的特性（Salimans 等人，2017 年），使其快速且易于训练：

- ES 不需要值函数近似；
- ES 不执行梯度反向传播；
- ES 对延迟或长期奖励不变；
- ES 高度可并行化，数据通信量很小。

# 已知问题

## 探索-利用困境

探索与利用之间的困境问题已在我之前的[文章](https://lilianweng.github.io/posts/2018-01-23-multi-armed-bandit/#exploitation-vs-exploration)中讨论过。当强化学习问题面对未知环境时，这个问题尤其关键，以找到一个好的解决方案：没有足够的探索，我们无法充分了解环境；没有足够的利用，我们无法完成奖励优化任务。

不同的强化学习算法以不同的方式在探索和利用之间取得平衡。在 MC 方法中，Q-learning 或许多离线策略算法中，探索通常通过[ε-greedy](https://lilianweng.github.io/posts/2018-01-23-multi-armed-bandit/#%CE%B5-greedy-algorithm)算法实现；在 ES 中，探索通过策略参数扰动来捕捉。在开发新的强化学习算法时，请考虑这一点。

## 致命三连问题

我们确实寻求涉及自举的 TD 方法的效率和灵活性。然而，当离线策略、非线性函数逼近和自举结合在一个强化学习算法中时，训练可能会不稳定且难以收敛。这个问题被称为**致命三连**（Sutton & Barto, 2017）。许多使用深度学习模型的架构被提出来解决这个问题，包括使用经验重放和偶尔冻结目标网络来稳定训练的 DQN。

# 案例研究：AlphaGo Zero

围棋游戏 [Go](https://en.wikipedia.org/wiki/Go_(game)) 在人工智能领域几十年来一直是一个极其困难的问题，直到最近几年。AlphaGo 和 AlphaGo Zero 是 DeepMind 团队开发的两个程序。两者都涉及深度卷积神经网络（[CNN](https://lilianweng.github.io/posts/2017-12-15-object-recognition-part-2/#cnn-for-image-classification)）和蒙特卡洛树搜索（MCTS），并且都已被证实达到了职业人类围棋选手的水平。与依赖于专家人类棋步的监督学习的 AlphaGo 不同，AlphaGo Zero 仅使用强化学习和自我对弈，没有超出基本规则的人类知识。

![](img/2089e35ae2e3d4ccaa055d4f1b6285be.png)

图 10. 围棋棋盘。两名玩家在一个 19 x 19 线的棋盘的空交叉点上交替放置黑白棋子。一组棋子必须至少有一个开放点（一个交叉点，称为“气”），才能留在棋盘上，并且必须有至少两个或更多封闭的气（称为“眼”）才能保持“活着”。没有棋子可以重复之前的位置。

通过以上所有强化学习的知识，让我们看看 AlphaGo Zero 是如何工作的。主要组件是一个深度 [CNN](https://lilianweng.github.io/posts/2017-12-15-object-recognition-part-2/#cnn-for-image-classification)，用于游戏棋盘配置（准确地说，是一个带有批量归一化和 ReLU 的 [ResNet](https://lilianweng.github.io/posts/2017-12-15-object-recognition-part-2/#resnet-he-et-al-2015)）。该网络输出两个值：

$$
(p, v) = f_\theta(s)
$$

- $s$: 游戏棋盘配置，19 x 19 x 17 叠加特征平面；每个位置有 17 个特征，当前玩家的 8 个过去配置（包括当前配置）+ 对手的 8 个过去配置 + 1 个指示颜色的特征（1=黑色，0=白色）。我们需要专门编码颜色，因为网络是自己与自己对弈，当前玩家和对手的颜色在步骤之间切换。
- $p$: 在 $19^2 + 1$ 个候选项中选择移动的概率（棋盘上的 $19^2$ 个位置，另外还有过关选项）。
- $v$: 给定当前设置的获胜概率。

在自我对弈过程中，MCTS 进一步改进了动作概率分布 $\pi \sim p(.)$，然后动作 $a_t$ 是从这个改进的策略中抽样得到的。奖励 $z_t$ 是一个二进制值，指示当前玩家*最终*是否赢得了比赛。每一步都生成一个情节元组 $(s_t, \pi_t, z_t)$，并将其保存到重放记忆中。由于篇幅限制，本文跳过了有关 MCTS 的详细信息；如果您感兴趣，请阅读原始[论文](https://www.dropbox.com/s/yva172qos2u15hf/2017-silver.pdf?dl=0)。

![](img/30d5f310b0311db4a52600901ac66f06.png)

图 11. AlphaGo Zero 通过自我对弈进行训练，而 MCTS 在每一步进一步改进输出策略。（图片来源：Silver 等人，2017 年的图 1a）。

该网络通过重放记忆中的样本进行训练，以最小化损失：

$$
\mathcal{L} = (z - v)^2 - \pi^\top \log p + c \| \theta \|^2
$$

其中 $c$ 是一个超参数，控制 L2 惩罚的强度，以避免过拟合。

AlphaGo Zero 通过删除监督学习并将分开的策略和价值网络合并为一个简化了 AlphaGo。结果表明，AlphaGo Zero 在更短的训练时间内取得了大幅提高的性能！我强烈建议一边阅读这两篇[论文](https://pdfs.semanticscholar.org/1740/eb993cc8ca81f1e46ddaadce1f917e8000b5.pdf)一边比较差异，非常有趣。

我知道这是一篇长文，但希望是值得的。*如果您注意到本文中的错误，请随时通过 [lilian dot wengweng at gmail dot com] 与我联系。* 下一篇文章见！ :)

---

引用为：

```py
@article{weng2018bandit,
  title   = "A (Long) Peek into Reinforcement Learning",
  author  = "Weng, Lilian",
  journal = "lilianweng.github.io",
  year    = "2018",
  url     = "https://lilianweng.github.io/posts/2018-02-19-rl-overview/"
}
```

# 参考文献

[1] Yuxi Li. [深度强化学习：概述。](https://arxiv.org/pdf/1701.07274.pdf) arXiv 预印本 arXiv:1701.07274. 2017。

[2] Richard S. Sutton 和 Andrew G. Barto 的 [强化学习：介绍；第二版](http://incompleteideas.net/book/bookdraft2017nov5.pdf)。2017 年。

[3] Volodymyr Mnih 等人的 [深度强化学习的异步方法。](http://proceedings.mlr.press/v48/mniha16.pdf) ICML. 2016 年。

[4] Tim Salimans 等人的 [进化策略作为强化学习的可扩展替代方案。](https://arxiv.org/pdf/1703.03864.pdf) arXiv 预印本 arXiv:1703.03864 (2017)。
