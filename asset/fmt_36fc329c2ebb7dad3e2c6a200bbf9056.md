
$$\begin{aligned} \text{maximize}_{\boldsymbol{\theta}} \quad & \mathbb{E}_{\pi(\boldsymbol{\theta}_k)} \left[ \frac{\pi(A|S; \boldsymbol{\theta})}{\pi(A|S; \boldsymbol{\theta}_k)} a_{\pi(\boldsymbol{\theta}_k)}(S, A) \right] \\ \text{s.t.} \quad & \mathbb{E}_{S \sim \pi(\boldsymbol{\theta}_k)} \left[ d_{\text{KL}}(\pi(\cdot|S; \boldsymbol{\theta}_k) \| \pi(\cdot|S; \boldsymbol{\theta})) \right] \leq \delta. \end{aligned}$$

然而，NPG并没有直接求解它。它考虑了一个近似版本，并找到该规划的最优解，这个解不一定是原规划的最优点。在极端情况下，近似规划中的解甚至可能使原规划变得更差。为了解决这个问题，TRPO将更新过程改为

$$\boldsymbol{\theta}_{k+1} = \boldsymbol{\theta}_k + \alpha^j \sqrt{\frac{2\delta}{[\mathbf{x}(\boldsymbol{\theta}_k)]^\top \mathbf{F}(\boldsymbol{\theta}_k) \mathbf{x}(\boldsymbol{\theta}_k)}} \mathbf{x}(\boldsymbol{\theta}_k),$$

其中$\alpha \in (0, 1)$是一个学习参数，$j$是一个自然数。NPG可以看作是$j = 0$的情况。TRPO使用以下方法来确定$j$的值：我们依次检查$j = 0, 1, 2, \dots$，并找到满足KL散度约束且能改善代理优势的最小整数。由于近似通常很好，大多数情况下会观察到$j = 0$。有些情况会观察到$j = 1$。其他值则很少观察到。尽管大多数$j$为0，但这

### 8.5 基于重要性采样的离策略Actor-Critic

本节介绍**离策略Actor-Critic (OffPAC)**，一种基于重要性采样的离策略AC算法。该算法引入了行为策略 $b(\cdot|\cdot)$，然后梯度从 $\mathrm{E}_{\pi(\boldsymbol{\theta})}\left[\Psi_t \nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right]$ 变为 $\mathrm{E}_b\left[\frac{\pi(A_t|S_t; \boldsymbol{\theta})}{b(A_t|S_t)} \Psi_t \nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right] = \mathrm{E}_b\left[\frac{1}{b(A_t|S_t)} \Psi_t \nabla \pi(A_t|S_t; \boldsymbol{\theta})\right]$。因此，它通过减小 $-\frac{1}{b(A_t|S_t)} \Psi_t \nabla \pi(A_t|S_t; \boldsymbol{\theta})$ 来更新策略参数 $\boldsymbol{\theta}$。算法 8.11 展示了 OffPAC 算法。

### 算法 8.11 OffPAC

**输入：** 环境（无数学模型）。

**输出：** 最优策略估计 $\pi(\theta)$。

**参数：** 优化器（包含学习率 $\alpha^{(\theta)}$ 和 $\alpha^{(w)}$），折扣因子 $\gamma$，以及控制回合数和单回合最大步数的参数。

1. (初始化) 初始化策略参数 $\theta$ 和价值参数 $w$。

2. (AC更新) 对于每个回合：

   2.1. (行为策略) 指定一个行为策略 $b$。

   2.2. (初始化累积折扣因子) $\Gamma \leftarrow 1$。

   2.3. (初始化状态-动作对) 选择初始状态 $S$，并使用行为策略 $b(\cdot|S)$ 获取动作 $A$。

   2.4. 循环直到回合结束：

       2.4.1. (采样) 执行动作 $A$，然后观察奖励 $R$、下一个状态 $S'$ 和回合结束指示符 $D'$。

       2.4.2. (决策) 使用 $b(\cdot|S')$ 确定动作 $A'$。（如果 $D' = 1$，动作可以是任意的。）

       2.4.3. (计算TD回报) $U \leftarrow R + \gamma(1 - D')q(S', A'; w)$。

       2.4.4. (更新策略参数) 更新 $\theta$ 以减小 $-\frac{1}{b(A|S)}\Gamma q(S, A; w)\pi(A|S; \theta)$。（例如，$\theta \leftarrow \theta + \alpha^{(\theta)}\frac{1}{b(A|S)}\Gamma q(S, A; w)\pi(A|S; \theta)$）。

       2.4.5. (更新价值参数) 更新 $w$ 以减小 $\frac{\pi(A|S; \theta)}{b(A|S)}[U - q(S, A; w)]^2$。（例如，$w \leftarrow w + \alpha^{(w)}\frac{\pi(A|S; \theta)}{b(A|S)}[U - q(S, A; w)]\nabla q(S, A; w)$。）

       2.4.6. (更新累积折扣因子) $\Gamma \leftarrow \gamma\Gamma$。

       2.4.7. $S \leftarrow S', A \leftarrow A'$。

### 8.6 案例研究：Acrobot

本节考虑Gym中的Acrobot-v1任务 (DeJong, 1994)。如图8.3所示，在一个二维垂直平面中有两根杆。一根杆的一端连接到原点，另一端连接到另一根杆。第二根杆有一个自由端。我们可以在垂直平面中构建一个绝对坐标系 $X'Y'$，其中 $X'$ 轴向下，$Y'$ 轴向右。我们可以根据连接到原点的杆的位置构建另一个坐标系 $X''Y''$：$X''$ 轴向外，$Y''$ 轴垂直于 $X''$ 轴。在任何时间 $t$ ($t = 0, 1, 2, \dots$)，我们可以在绝对坐标系中观察到连接点的位置 $(X'_t, Y'_t) = (\cos \Theta'_t, \sin \Theta'_t)$，以及在相对坐标系中观察到自由端的位置 $(X_t'', Y_t'') = (\cos \Theta_t'', \sin \Theta_t'')$。此外，还有两个角速度 $\dot{\Theta}_t'$ 和 $\dot{\Theta}_t''$（注意字母上方的点代表速度）。我们可以对这两根杆之间的连接点施加一个动作。动作空间为 $\mathcal{A} = \{0, 1, 2\}$。每一步都会受到 $-1$ 的奖励惩罚。当自由端在绝对坐标系中的 $X'$ 位置 $\le -1$（即 $\cos \Theta' + \cos (\Theta' + \Theta'') < -1$），或者回合中的步数达到500时，回合结束。我们希望用最少的步数完成回合。

![img/2fd8c6f6a8bc79409a29878da081a142_277_0.png](img/2fd8c6f6a8bc79409a29878da081a142_277_0.png)

**图 8.3** Acrobot-v1任务。

本图改编自 (Dejong, 1994)。

事实上，在时间 $t$，环境完全由状态 $S_t = (\Theta_t', \Theta_t'', \dot{\Theta}_t', \dot{\Theta}_t'')$ 决定。状态 $S_t = (\Theta_t', \Theta_t'', \dot{\Theta}_t', \dot{\Theta}_t'')$ 可以从观测 $O_t = (\cos \Theta_t', \sin \Theta_t', \cos \Theta_t'', \sin \Theta_t'', \dot{\Theta}_t', \dot{\Theta}_t'')$ 计算得出，因此这个环境是完全可观察的。在状态 $S_t$ 执行动作 $A_t$ 将改变角加速度 $\ddot{\Theta}_t'$ 和 $\ddot{\Theta}_t''$，如下所示：

$$\ddot{\Theta}_t'' = \left(A_t - 1 + \frac{D_t''}{D_t'} \Phi_t' - \frac{1}{2} (\dot{\Theta}_t'')^2 \sin \Theta_t'' - \Phi_t''\right) \left(\frac{5}{4} - \frac{(D_t'')^2}{D_t'}\right)$$

$$\ddot{\Theta}_t' = -\frac{1}{D_t'} (D_t'' \ddot{\Theta}_t'' + \Phi_t'),$$

其中

$$D_t' \stackrel{\text{def}}{=} \cos \Theta_t'' + \frac{7}{2}$$

$$D_t'' \stackrel{\text{def}}{=} \frac{1}{2} \cos \Theta_t'' + \frac{5}{4}$$

$$\Phi_t'' \stackrel{\text{def}}{=} \frac{1}{2} g \sin (\Theta_t' + \Theta_t'')$$

$$\Phi_t'' \stackrel{\text{def}}{=} -\frac{1}{2} (\dot{\Theta}_t'')^2 \sin \Theta_t'' - \dot{\Theta}_t' \dot{\Theta}_t'' \sin \Theta_t'' + \frac{3}{2} g \sin \Theta_t' + \Phi_t''.$$

重力加速度 $g = 9.8$。获得角加速度 $\ddot{\Theta}'_t$ 和 $\ddot{\Theta}''_t$ 后，我们可以对0.2个连续时间单位进行积分，以获得下一个离散时间的状态。在计算过程中，应用了函数 `clip()` 来限制角速度，使得 $\dot{\Theta}'_t \in [-4\pi, 4\pi]$ 且 $\dot{\Theta}''_t \in [-9\pi, 9\pi]$。

> **注意**
>
> 在此环境中，两个离散时间步之间的间隔是0.2个连续时间单位，而不是1个连续时间单位。这再次证明了离散时间索引不需要与连续时间索引中的精确值相匹配。

这个动力学非常复杂。即使我们知道动力学，我们也无法找到最优策略的闭式解。

#### 8.6.1 在策略AC

本节考虑在策略AC策略优化。

代码8.1和8.2展示了动作价值AC的智能体。在智能体类 `QActorCriticAgent` 内部，演员由 `actor_net` 近似，而评论家由 `critic_net` 近似。成员函数 `learn()` 训练这两个网络。演员网络的训练计算 $\ln \pi(A|S; \theta)$。为了提高数值稳定性，在输入对数函数之前，$\pi(A|S; \theta)$ 被裁剪到 $[10^{-6}, 1]$ 范围内。智能体与环境的交互实现如代码1.3所示。智能体分别使用代码5.3和1.4进行训练和测试。

```
代码 8.1  动作价值AC智能体 (TensorFlow版本)。
Acrobot-v1_QActorCritic_tf.ipynb

python
class QActorCriticAgent:
    def __init__(self, env):
        self.action_n = env.action_space.n
        self.gamma = 0.99

        self.actor_net = self.build_net(hidden_sizes=[100,],
                output_size=self.action_n, output_activation=nn.softmax,
                loss=losses.categorical_crossentropy, learning_rate=0.0001)
        self.critic_net = self.build_net(hidden_sizes=[100,],
                output_size=self.action_n, learning_rate=0.0002)

    def build_net(self, hidden_sizes, output_size, input_size=None,
            activation=nn.relu, output_activation=None,
            loss=losses.mse, learning_rate=0.01):
        model = keras.Sequential()
        for hidden_size in hidden_sizes:
            model.add(layers.Dense(units=hidden_size, activation=activation))
        model.add(layers.Dense(units=output_size,
                activation=output_activation))
        optimizer = optimizers.Adam(learning_rate)
        model.compile(optimizer=optimizer, loss=loss)
```

## 代码 8.2 动作价值 Actor-Critic 智能体（PyTorch 版本）。

Acrobot-v1_QActorCritic_torch.ipynb
