
### 2.3.2 （决策）

对于策略评估，使用策略 $\pi(\cdot|S')$ 确定动作 $A'$。对于策略优化，使用从当前最优动作值估计 $q(S', \cdot; \mathbf{w})$ 导出的策略（例如，$\epsilon$-贪心策略）来确定动作 $A'$。（如果 $D' = 1$，则可以任意选择动作。）

### 2.3.3 （计算TD回报）

$U \leftarrow R + \gamma(1 - D')q(S', A'; \mathbf{w})$。

### 2.3.4 （更新资格迹）

$\mathbf{z} \leftarrow \gamma\lambda\mathbf{z} + \nabla q(S, A; \mathbf{w})$。

### 2.3.5 （更新动作值参数）

$\mathbf{w} \leftarrow \mathbf{w} + \alpha[U - q(S, A; \mathbf{w})]\mathbf{z}$。

### 2.3.6

$S \leftarrow S', A \leftarrow A'$。

## 算法 6.6 用于状态值的TD($\lambda$)策略评估，或期望SARSA，或Q学习

1. （初始化参数）$\mathbf{w} \leftarrow$ 任意值。

2. 对于每个回合：

   2.1. （初始化资格迹）$\mathbf{z} \leftarrow \mathbf{0}$。

   2.2. （初始化状态）选择初始状态 $S$。

   2.3. 循环直到回合结束：

      2.3.1. （决策）对于策略评估，使用策略 $\pi(\cdot|S)$ 确定动作 $A$。对于策略优化，使用从当前最优动作值估计 $q(S, \cdot; \mathbf{w})$ 导出的策略（例如，$\epsilon$-贪心策略）来确定动作 $A$。

      2.3.2. （采样）执行动作 $A$，然后观察奖励 $R$、下一个状态 $S'$ 和回合结束指示符 $D'$。

      2.3.3. （计算TD回报）对于状态值的策略评估，设 $U \leftarrow R + \gamma(1 - D')v(S'; \mathbf{w})$。对于期望SARSA，设 $U \leftarrow R + \gamma(1 - D') \sum_a \pi(a|S'; \mathbf{w})q(S', a; \mathbf{w})$，其中 $\pi(\cdot|S'; \mathbf{w})$ 是由 $q(S', \cdot; \mathbf{w})$ 导出的策略（例如，$\epsilon$-贪心策略）。对于Q学习，设 $U \leftarrow R + \gamma(1 - D')\max_a q(S', a; \mathbf{w})$。

      2.3.4. （更新资格迹）$\mathbf{z} \leftarrow \gamma \lambda \mathbf{z} + \nabla q(S, A; \mathbf{w})$。

      2.3.5. （更新价值参数）对于估计状态值的策略评估，设 $\mathbf{w} \leftarrow \mathbf{w} + \alpha[U - v(S; \mathbf{w})]\mathbf{z}$。对于期望SARSA或Q学习，设 $\mathbf{w} \leftarrow \mathbf{w} + \alpha[U - q(S, A; \mathbf{w})]\mathbf{z}$。

      2.3.6. $S \leftarrow S'$。

## 6.3 函数逼近的收敛性

本节讨论强化学习算法的收敛性。

### 6.3.1 收敛条件

表6.1和表6.2分别总结了策略评估算法和策略优化算法的收敛性。在这两个表格中，表格算法指的是第4-5章中不使用函数逼近的算法。这些表格算法通常可以收敛到真实值或最优值。然而，对于函数逼近方法，使用蒙特卡洛学习的随机梯度下降可以保证收敛，但使用时序差分学习的半梯度下降则不能保证收敛。

**表6.1** 策略评估算法的收敛性。

| 算法 | 表格型 | 线性逼近 | 非线性逼近 |
| :--- | :--- | :--- | :--- |
| 同策略MC | 收敛 | 收敛 | 收敛 |
| 同策略TD | 收敛 | 收敛 | 不一定收敛 |
| 异策略MC | 收敛 | 收敛 | 收敛 |
| 异策略TD | 收敛 | 不一定收敛 | 不一定收敛 |

线性逼近在所有函数逼近形式中结构简单，因此比一般情况有额外的收敛机会。

**表6.2** 策略优化算法的收敛性。

| 算法 | 表格型 | 线性逼近 | 非线性逼近 |
| :--- | :--- | :--- | :--- |
| MC | 收敛 | 收敛或在最优解附近振荡 | 不一定收敛 |
| SARSA | 收敛 | 收敛或在最优解附近振荡 | 不一定收敛 |
| Q学习 | 收敛 | 不一定收敛 | 不一定收敛 |

当然，表中所有的收敛性都仅在学习率满足Robbins-Monro算法条件时才得到保证。对于那些收敛的情况，其收敛性通常是通过验证Robbins-Monro算法条件来证明的。

### 6.3.2 Baird反例

值得注意的是，对于异策略Q学习，即使函数逼近使用线性模型，也不能保证收敛。研究人员注意到，我们无法保证同时满足以下三个条件的算法收敛：（1）异策略，（2）自举，（3）函数逼近。Baird反例就是证明这一点的著名例子。

Baird反例考虑以下马尔可夫决策过程（Baird, 1995）：如图6.1所示，状态空间为 $\mathcal{S} = \left\{s^{(0)}, s^{(1)}, \ldots, s^{(5)}\right\}$，动作空间为 $\mathcal{A} = \left\{a^{(0)}, a^{(1)}\right\}$。初始状态分布是状态空间中所有状态的均匀分布。在时间 $t$（$t = 0, 1, \ldots$），无论智能体处于什么状态，动作 $a^{(0)}$ 都会导致下一个状态 $s^{(0)}$ 并获得奖励0，而动作 $a^{(1)}$ 会导致下一个状态从 $\mathcal{S} \setminus \left\{s^{(0)}\right\}$ 中均匀随机选择，奖励也为0。折扣因子 $\gamma$ 非常接近1（例如0.99）。显然，任意策略的状态值和动作值都是0，因此最优状态值和最优动作值也都是0。每个策略都是最优的。

为了证明同时具有异策略、自举和函数逼近的算法可能不收敛，我们将指定一个策略，并尝试使用带有函数逼近的异策略时序差分学习算法来评估其状态值。我们将证明学习过程会发散。

- 要评估的策略是确定性策略 $\pi(a|s) = \begin{cases} 1, & s \in \mathcal{S}, a = a^{(0)} \\ 0, & s \in \mathcal{S}, a = a^{(1)}. \end{cases}$ 它总是选择动作 $a^{(0)}$，其下一个状态总是 $s^{(0)}$。该策略的状态值为 $v_{\pi}(s) = 0$（$s \in \mathcal{S}$）。

- 函数逼近：我们指定以下线性逼近：$v\left(s^{(i)}; \mathbf{w}\right) = \left(\mathbf{g}^{(i)}\right)^{\top} \mathbf{w}$（$i = 0, 1, \ldots, |\mathcal{S}| - 1$），其中 $\mathbf{w} = \left(w^{(0)}, \ldots, w^{(|\mathcal{S}|)}\right)^{\top}$ 是待学习的参数，$\mathbf{g}^{(i)}$ 是

![](img/2fd8c6f6a8bc79409a29878da081a142_203_0.png)

图6.1 Baird反例中的马尔可夫决策过程。

$$\begin{bmatrix} \left(\mathbf{g}^{(0)}\right)^{\top} \\ \left(\mathbf{g}^{(1)}\right)^{\top} \\ \left(\mathbf{g}^{(2)}\right)^{\top} \\ \vdots \\ \left(\mathbf{g}^{(|S|-1)}\right)^{\top} \end{bmatrix} = \begin{bmatrix} 2 & 0 & 0 & \cdots & 1 \\ 1 & 2 & 0 & \cdots & 0 \\ 1 & 0 & 2 & \cdots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & 0 & 2 & \cdots & 0 \end{bmatrix}.$$

显然，逼近函数关于参数 $\mathbf{w}$ 的梯度是 $\nabla v\left(s^{(i)}, \mathbf{w}\right)=\mathbf{g}^{(i)}(i=0,1,\ldots,|S|-1)$。

- 自举：我们使用一步时序差分回报：对于时间 $t$，如果下一个状态是 $S_{t+1}=s^{(i)}$，则时序差分回报为 $U_t=\gamma v\left(S_{t+1} ; \mathbf{w}\right)$，时序差分误差为 $\delta_t=U_t-v\left(S_t ; \mathbf{w}\right)=\gamma v\left(S_{t+1} ; \mathbf{w}\right)-v\left(S_t ; \mathbf{w}\right)$。

- 异策略：我们使用行为策略 $b(a|s)=\left\{\begin{array}{ll}1 /|S|, & s \in \mathcal{S}, a=a^{(0)} \\ 1-1 /|S|, & s \in \mathcal{S}, a=a^{(1)} .\end{array}\right.$

在时间 $t$，如果我们选择动作 $A_t=a^{(0)}$，相对于目标策略的重要性采样比为 $\rho_t=\frac{\pi\left(a^{(0)} \mid S_t\right)}{b\left(a^{(0)} \mid S_t\right)}=\frac{1}{1 /|S|}=|S|$，下一个状态将是 $s^{(0)}$。如果我们选择动作 $A_t=a^{(1)}$，相对于目标策略的重要性采样比为 $\rho_t=\frac{\pi\left(a^{(1)} \mid S_t\right)}{b\left(a^{(1)} \mid S_t\right)}=\frac{0}{1 /|S|}=0$，下一个状态将从 $\mathcal{S} \setminus\left\{s^{(0)}\right\}$ 中等概率选择。我们可以验证，使用这个行为策略，任何时间的状态在状态空间 $\mathcal{S}$ 中都是均匀分布的。

学习过程使用以下公式更新参数：

$$\mathbf{w}_{t+1} \leftarrow \mathbf{w}_t + \alpha \rho_t \delta_t \nabla v(S_t; \mathbf{w}),$$

其中学习率 $\alpha$ 是一个小的正数（例如 $\alpha = 0.01$）。值得注意的是，如果行为策略在时间 $t$ 选择动作 $A_t = a^{(1)}$，由于 $\rho_t = 0$，更新简化为 $\mathbf{w}_{t+1} \leftarrow \mathbf{w}_t$，这意味着参数没有变化。如果行为策略选择动作 $A_t = a^{(0)}$，重要性采样比为 $\rho_t = |\mathcal{S}|$。

我们可以证明，如果初始参数 $\mathbf{w}_0$ 不全为零（例如，初始参数为 $\mathbf{w}_0 = (1, 0, \ldots, 0)^\top$），上述学习过程会发散。事实上，参数中的元素将增加到无穷大，其比例近似为 $5 : 2 : \cdots : 2 : 10(\gamma - 1)$。如图6.2所示，$w^{(0)}$ 以最快的速度增加到正无穷，$\left\{w^{(i)} : i = 1, 2, \ldots, 5\right\}$ 也将增加到正无穷，$w^{(6)}$ 将缓慢减少到负无穷。这种趋势将永远持续下去，因此学习不会收敛到某个值。

![](img/2fd8c6f6a8bc79409a29878da081a142_204_0.png)

**图6.2** 参数随迭代次数的变化趋势。

我们可以用数学归纳法粗略地验证这个趋势。假设在某次迭代中，$\mathbf{w}_t$ 的元素近似为 $(5\chi, 2\chi, \ldots, 2\chi, 10(\gamma - 1)\chi)$。现在我们将讨论 $\mathbf{w}_t$ 的值之后如何变化。之前的分析告诉我们，参数只能在 $A_t = a^{(0)}$ 时改变。我们可以考虑以下情况。

- 如果 $S_t = s^{(0)}$ 且 $A_t = a^{(0)}$，我们有

$$\delta_t = \gamma \left(\mathbf{g}^{(0)}\right)^\top \mathbf{w}_t - \left(\mathbf{g}^{(0)}\right)^\top \mathbf{w}_t$$

$$= (\gamma - 1)\left(2w_t^{(0)} + w_t^{(6)}\right)$$

$$= (\gamma - 1)\left(2 \cdot 5\chi + 10(\gamma - 1)\chi\right)$$

$$\approx 10(\gamma - 1)\chi.$$

由于 $\mathbf{g}^{(0)} = (2, 0, \ldots, 0, 1)^\top$，参数 $w^{(0)}$ 和 $w^{(6)}$ 将分别增加 $\alpha \rho_t$ 倍的 $20(\gamma - 1)\chi$ 和 $10(\gamma - 1)\chi$。

- 如果 $S_t = s^{(i)}$ ($i > 0$) 且 $A_t = a^{(0)}$，我们有

$$

\begin{aligned}

\delta_t &= \gamma \left(\mathbf{g}^{(0)}\right)^\top \mathbf{w}_t - \left(\mathbf{g}^{(0)}\right)^\top \mathbf{w}_t \\

&= \gamma \left(2w_t^{(0)} + w_t^{(6)}\right) - \left(w_t^{(0)} + 2w_t^{(i)}\right) \\

&= \gamma \left(2 \cdot 5\chi + 10(\gamma - 1)\chi\right) - \left(5\chi + 2 \cdot 2\chi\right) \\

&= \left(10\gamma^2 - 9\right)\chi \\

&\approx \chi.

\end{aligned}

$$

考虑 $\mathbf{g}^{(i)}$ 的表达式，参数 $w^{(0)}$ 和 $w^{(i)}$ 将分别增加 $\alpha \rho_t$ 倍的 $\chi$ 和 $2\chi$。

由于状态在状态空间上均匀分布，参数中各元素的增加量为：

$$

\begin{aligned}

w^{(0)} &: \quad 20(\gamma - 1)\chi + 5\chi \approx 5\chi \\

w^{(i)} \ (i = 1, \ldots, 5) &: \quad 2\chi \\

w^{(6)} &: \quad 10(\gamma - 1)\chi.

\end{aligned}

$$

这些增量的比例大约为 $5 : 2 : \cdots : 2 : 10(\gamma - 1)$。验证完成。

## 6.4 DQN：深度Q网络

本节介绍一个非常热门的函数逼近策略优化算法：**深度Q网络（DQN）**。DQN 的主要直觉是使用人工神经网络来近似动作值。由于人工神经网络具有很强的表达能力，并且能够自动发现特征，因此它们比经典的特征工程方法具有更大的潜力。

第 6.3.2 节表明，我们无法保证同时使用离策略、自举和函数逼近的算法的收敛性。训练可能非常不稳定且困难。因此，研究人员提出了一些技巧，包括：

- **经验回放**：存储转换经验（包括历史轨迹中的状态、动作、奖励），然后根据某些规则从存储中进行采样。

- **目标网络**：改变网络更新的方式，使得我们不立即使用刚刚学习到的参数进行自举。

### 6.4.1 经验回放

经验回放的关键思想是存储经验，以便可以重复使用（Lin, 1993）。经验回放包括两个步骤：存储和回放。

- 存储：将经验（轨迹的一部分，例如 $(S_t, A_t, R_{t+1}, S_{t+1}, D_{t+1})$）存储在存储器中。

- 回放：根据某些选择规则，从存储器中随机选择一些经验。

经验回放具有以下优点：

- 同一经验可以被多次使用，因此提高了样本效率。当获取数据困难或昂贵时，这尤其有用。

- 它重新排列了经验，从而最小化了相邻经验之间的关系。因此，数据分布更加稳定，这使得神经网络的训练更容易。

经验回放的缺点包括：

- 存储经验需要占用一些空间。

- 经验的长度是有限的，因此当回合具有无限步长时，它不能用于 MC 更新。经验回放通常用于 TD 更新。对于单步 TD 学习，经验可以采用 $(S_t, A_t, R_{t+1}, S_{t+1}, D_{t+1})$ 的形式。对于 $n$ 步 TD 学习，经验可以采用 $(S_t, A_t, R_{t+1}, S_{t+1}, D_{t+1}, \dots, S_{t+n}, D_{t+n})$ 的形式。
