
我们可以选择隐式维护策略，因为贪婪策略可以从动作值计算出来。具体来说，给定状态 $S_t$ 下的动作值 $q(S_t, \cdot)$，我们选择动作 $\arg\max_a q(S_t, a)$ 作为 $A_t$。算法 4.6 展示了隐式维护策略的版本。隐式维护策略可以节省空间。

## 算法 4.6 带有探索起点的 MC 更新（隐式维护策略）

1. （初始化）初始化动作值估计 $q(s, a) \leftarrow$ 任意值（$s \in \mathcal{S}, a \in \mathcal{A}$）。如果使用增量实现，初始化计数器 $c(s, a) \leftarrow 0$（$s \in \mathcal{S}, a \in \mathcal{A}$）。

2. （MC 更新）对于每个回合：

   2.1. （初始化回合起点）选择起始状态-动作对 $S_0 \in \mathcal{S}$, $A_0 \in \mathcal{A}$，使得所有状态-动作对都可以被选为起始状态-动作对。

   2.2. （采样轨迹）从 $(S_0, A_0)$ 开始，使用从动作值 $q$ 导出的策略生成轨迹 $S_0, A_0, R_1, S_1, \ldots, S_{T-1}, A_{T-1}, R_T, S_T$。（即，选择最大化动作值的动作。）

   2.3. （对于首次访问版本，找出状态-动作对首次被访问的时间）初始化 $f(s, a) \leftarrow -1$（$s \in \mathcal{S}, a \in \mathcal{A}$）。然后对于每个 $t \leftarrow 0, 1, \ldots, T-1$，如果 $f(S_t, A_t) < 0$，则设置 $f(S_t, A_t) \leftarrow t$。

   2.4. （初始化回报）$G \leftarrow 0$。

   2.5. （更新）对于 $t \leftarrow T-1, T-2, \ldots, 0$：

      2.5.1. （计算回报）$G \leftarrow \gamma G + R_{t+1}$。

      2.5.2. （更新动作值估计）更新 $q(S_t, A_t)$ 以减小 $[G - q(S_t, A_t)]^2$。（对于增量实现，设置 $c(S_t, A_t) \leftarrow c(S_t, A_t) + 1$，$q(S_t, A_t) \leftarrow q(S_t, A_t) + \frac{1}{c(S_t, A_t)}[G - q(S_t, A_t)]$。）对于首次访问版本，仅在 $f(S_t, A_t) = t$ 时更新计数器和动作估计。

## 4.1.3 软策略上的 MC 学习

本节考虑带有软策略的 MC 更新。它可以在没有探索起点的情况下进行探索。

首先，让我们看看什么是软策略。一个策略 $\pi$ 是**软策略**，当且仅当对于每个 $s \in \mathcal{S}$, $a \in \mathcal{A}$，$\pi(a|s) > 0$ 成立。软策略可以选择所有可能的动作。因此，从状态 $s$ 开始，它可以到达我们从状态 $s$ 可以到达的所有可能的状态-动作对。从这个意义上说，使用软策略可以帮助探索更多的状态或状态-动作对。

一个策略 $\pi$ 被称为 $\varepsilon$-软策略，当且仅当存在一个 $\varepsilon > 0$，使得对于所有 $s \in \mathcal{S}$, $a \in \mathcal{A}$，$\pi(a|s) > \varepsilon/|\mathcal{A}(s)|$ 成立。

$\varepsilon$-软策略都是软策略。有限 MDP 中的所有软策略都是 $\varepsilon$-软策略。

给定一个环境和一个确定性策略，最接近该确定性策略的 $\varepsilon$-软策略被称为该确定性策略的 $\varepsilon$-**贪婪策略**。具体来说，确定性策略

$$\pi(a|s) = \begin{cases} 1, & s \in \mathcal{S}, a = a^* \\ 0, & s \in \mathcal{S}, a \neq a^* \end{cases}$$

的 $\varepsilon$-软策略是

$$\pi(a|s) = \begin{cases} 1 - \varepsilon + \frac{\varepsilon}{|\mathcal{A}(s)|}, & s \in \mathcal{S}, a = a^* \\ \frac{\varepsilon}{|\mathcal{A}(s)|}, & s \in \mathcal{S}, a \neq a^*. \end{cases}$$

这个 $\varepsilon$-贪婪策略将概率 $\varepsilon$ 平均分配给所有动作，并将剩余的 $(1 - \varepsilon)$ 概率分配给动作 $a^*$。

$\varepsilon$-贪婪策略都是 $\varepsilon$-软策略。此外，它们都是软策略。

带有软策略的 MC 更新在迭代过程中使用 $\varepsilon$-软策略。特别是，策略改进将旧的 $\varepsilon$-软策略更新为新的 $\varepsilon$-贪婪策略，这也可以用策略改进定理来解释。（证明：考虑从一个 $\varepsilon$-软策略 $\pi$ 更新到以下 $\varepsilon$-贪婪策略

$$\pi'(a|s) = \begin{cases} 1 - \varepsilon + \frac{\varepsilon}{|\mathcal{A}(s)|}, & a = \arg\max_{a'} q_{\pi}(s, a') \\ \frac{\varepsilon}{|\mathcal{A}(s)|}, & a \neq \arg\max_{a'} q_{\pi}(s, a'). \end{cases}$$

根据策略改进定理，如果

$$\sum_a \pi'(a|s) q_{\pi}(s, a) \geq v_{\pi}(s), \quad s \in \mathcal{S}.$$

则 $\pi \preccurlyeq \pi'$。

现在我们验证上述不等式。考虑

$$\sum_a \pi'(a|s) q_{\pi}(s, a) = \frac{\varepsilon}{|\mathcal{A}(s)|} \sum_a q_{\pi}(s, a) + (1 - \varepsilon) \max_a q_{\pi}(s, a),$$并且注意到 $1 - \varepsilon > 0$，以及

$$1 - \varepsilon = \sum_{a} \left( \pi(a|s) - \frac{\varepsilon}{|\mathcal{A}(s)|} \right),$$

我们有

$$(1 - \varepsilon) \max_{a} q_{\pi}(s, a) = \sum_{a} \left( \pi(a|s) - \frac{\varepsilon}{|\mathcal{A}(s)|} \right) \max_{a} q_{\pi}(s, a)$$

$$\geq \sum_{a} \left( \pi(a|s) - \frac{\varepsilon}{|\mathcal{A}(s)|} \right) q_{\pi}(s, a)$$

$$= \sum_{a} \pi(a|s) q_{\pi}(s, a) - \frac{\varepsilon}{|\mathcal{A}(s)|} \sum_{a} q_{\pi}(s, a).$$

因此，

$$\sum_{a} \pi'(a|s) q_{\pi}(s, a)$$

$$= \frac{\varepsilon}{|\mathcal{A}(s)|} \sum_{a} q_{\pi}(s, a) + (1 - \varepsilon) \max_{a} q_{\pi}(s, a)$$

$$\geq \frac{\varepsilon}{|\mathcal{A}(s)|} \sum_{a} q_{\pi}(s, a) + \sum_{a} \pi(a|s) q_{\pi}(s, a) - \frac{\varepsilon}{|\mathcal{A}(s)|} \sum_{a} q_{\pi}(s, a)$$

$$= \sum_{a} \pi(a|s) q_{\pi}(s, a)$$

$$= v_{\pi}(s).$$

所以策略改进定理的条件得到了验证。）

算法 4.7 展示了使用软策略的 MC 更新算法。该算法也有每次访问版本和首次访问版本，它们在步骤 2.2 和步骤 2.4.2 上有所不同。步骤 1 不仅初始化了动作值，还将策略初始化为一个 $\varepsilon$-软策略。为了确保策略改进定理的条件始终得到满足，我们需要确保策略始终是一个 $\varepsilon$-软策略。因此，步骤 1 需要将策略初始化为 $\varepsilon$-软策略，而步骤 2 应始终将策略更新为 $\varepsilon$-软策略。由于我们使用 $\varepsilon$-软策略来生成轨迹，所有可达的状态或状态-动作对都将被访问。因此，我们可以更彻底地进行探索，并且更有可能找到全局最优的 $\varepsilon$-软策略。

## 算法 4.7 使用软策略的 MC 更新（显式维护策略）

1. （初始化）初始化动作值估计 $q(s, a) \leftarrow$ 任意值（$s \in \mathcal{S}, a \in \mathcal{A}$）。如果使用增量实现，初始化计数器 $c(s, a) \leftarrow 0$（$s \in \mathcal{S}, a \in \mathcal{A}$）。将策略 $\pi(\cdot|\cdot)$ 初始化为任意 $\varepsilon$-软策略。

2. （MC 更新）对于每个回合：

   2.1. （采样轨迹）使用策略 $\pi$ 生成轨迹 $S_0, A_0, R_1, S_1, \ldots, S_{T-1}, A_{T-1}, R_T, S_T$。

   2.2. （对于首次访问版本，找出状态-动作对首次被访问的时间）初始化 $f(s, a) \leftarrow -1$（$s \in \mathcal{S}, a \in \mathcal{A}$）。然后对于每个 $t \leftarrow 0, 1, \ldots, T-1$，如果 $f(S_t, A_t) < 0$，则设置 $f(S_t, A_t) \leftarrow t$。

   2.3. （初始化回报）$G \leftarrow 0$。

   2.4. （更新）对于 $t \leftarrow T-1, T-2, \ldots, 0$：

      2.4.1. （计算回报）$G \leftarrow \gamma G + R_{t+1}$。

      2.4.2. （更新动作值估计）更新 $q(S_t, A_t)$ 以减小 $[G - q(S_t, A_t)]^2$。（对于增量实现，设置 $c(S_t, A_t) \leftarrow c(S_t, A_t) + 1$，$q(S_t, A_t) \leftarrow q(S_t, A_t) + \frac{1}{c(S_t, A_t)}[G - q(S_t, A_t)]$。）对于首次访问版本，仅在 $f(S_t, A_t) = t$ 时更新计数器和动作估计。

      2.4.3. （改进策略）$A^* \leftarrow \arg\max_a q(S_t, a)$。（如果有多个动作 $a$ 能最大化 $q(S_t, a)$，则选择任意一个动作。）将 $\pi(\cdot|S_t)$ 更新为确定性策略 $\pi(a|S_t) = 0$（$a \neq A^*$）的 $\varepsilon$-贪心策略（例如，$\pi(a|S_t) \leftarrow \frac{\varepsilon}{|\mathcal{A}(s)|}$（$a \in \mathcal{A}(s)$），$\pi(A^*|S_t) \leftarrow \pi(A^*|S_t) + (1 - \varepsilon)$。）

我们也可以隐式地维护策略，因为 $\varepsilon$-贪心策略可以从动作值计算得出。具体来说，给定状态 $S_t$ 下的动作值 $q(S_t, \cdot)$，我们可以使用从 $q(S_t, \cdot)$ 导出的 $\varepsilon$-贪心策略来确定一个动作，方法如下：首先从 $[0, 1]$ 的均匀分布中抽取一个随机数 $X$。如果 $X < \varepsilon$，我们进行探索，并在 $\mathcal{A}(s)$ 中选择一个动作作为 $A_t$。否则，选择最优动作 $\arg\max_a q(S_t, a)$ 作为 $A_t$。这样，我们就不需要显式地存储和维护策略 $\pi$。

## 算法 4.8 使用软策略的 MC 更新（隐式维护策略）

1. （初始化）初始化动作值估计 $q(s, a) \leftarrow$ 任意值（$s \in \mathcal{S}, a \in \mathcal{A}$）。如果使用增量实现，初始化计数器 $c(s, a) \leftarrow 0$（$s \in \mathcal{S}, a \in \mathcal{A}$）。

2. （MC 更新）对于每个回合：

   2.1. （采样轨迹）使用从 $q$ 导出的 $\varepsilon$-贪心策略生成轨迹 $S_0, A_0, R_1, S_1, \ldots, S_{T-1}, A_{T-1}, R_T, S_T$。

   2.2. （对于首次访问版本，找出状态-动作对首次被访问的时间）初始化 $f(s, a) \leftarrow -1$（$s \in \mathcal{S}, a \in \mathcal{A}$）。然后对于每个 $t \leftarrow 0, 1, \ldots, T-1$，如果 $f(S_t, A_t) < 0$，则设置 $f(S_t, A_t) \leftarrow t$。

   2.3. （初始化回报）$G \leftarrow 0$。

   2.4. （更新）对于 $t \leftarrow T - 1, T - 2, \ldots, 0$：

      2.4.1. （计算回报）$G \leftarrow \gamma G + R_{t+1}$。

      2.4.2. （更新动作值估计）更新 $q(S_t, A_t)$ 以减小 $[G - q(S_t, A_t)]^2$。（对于增量实现，设置 $c(S_t, A_t) \leftarrow c(S_t, A_t) + 1$，$q(S_t, A_t) \leftarrow q(S_t, A_t) + \frac{1}{c(S_t, A_t)}[G - q(S_t, A_t)]$。）对于首次访问版本，仅在 $f(S_t, A_t) = t$ 时更新计数器和动作估计。

此外，在每次值估计更新后立即改进策略并非强制性的。在回合的步数远多于状态数的情况下，我们也可以在回合结束后更新策略以减少计算量。

## 4.2 离策略 MC 学习

本节考虑离策略 MC 学习。在离策略算法中，被更新的策略和生成样本的策略可以不同。本节将利用一种称为重要性采样的蒙特卡洛方法技术，并将其应用于 MC 学习，用于评估策略和寻找最优策略。

### 4.2.1 重要性采样

本节考虑基于重要性采样的离策略强化学习。重要性采样也能促进探索。例如，给定一个策略，我们可能需要估计某个特定状态的状态值。不幸的是，如果我们使用该策略生成轨迹，该特定状态被访问的可能性非常小。因此，可用于估计该状态值的样本很少，导致状态值估计的方差可能很大。重要性采样考虑使用另一个策略来生成样本，以便更频繁地访问该特定状态，从而更有效地利用样本。

> **跨学科参考 4.3**
>
> **统计学：重要性采样**
>
> **重要性采样**是一种降低 MC 算法方差的技术。它改变了采样概率分布，使采样更高效。新概率与旧概率的比值称为重要性采样比。

示例 4.2 本示例重新审视了在 $x \in [0, 1]$ 范围内寻找 $\frac{1-e^x}{\cos x}$ 和 $x$ 之间面积的问题（图 4.1）。之前，我们从 $[0, 1] \times [0, 1]$ 中采样，其面积为 1。但这效率不高，因为大多数样本不满足目标关系 $\frac{1-e^x}{\cos x} \leq y < x$。在这种情况下，我们可以使用重要性采样来提高样本效率。由于对于所有 $x \in [0, 1]$，$\frac{1-e^x}{\cos x} > x - 0.06$，我们可以从区域 $\{(x, y) : x \in [0, 1], y \in [x - 0.06, x]\}$ 中均匀采样，其面积为 0.06，并计算满足 $\frac{1-e^x}{\cos x} \leq y < x$ 的样本百分比。然后面积估计值就是该百分比乘以 0.06。显然，新样本满足目标关系的概率是旧样本概率的 $\frac{1}{0.06}$ 倍。因此，我们可以用少得多的新样本来估计面积。其收益可以通过重要性采样比 $\frac{1}{0.06}$ 来量化。

本节考虑使用重要性采样的离策略强化学习。我们将要更新的策略称为**目标策略**（记为 $\pi$），将生成样本的策略称为**行为策略**（记为 $b$）。对于同策略算法，这两个策略是相同的。但对于基于重要性采样的离策略算法，这两个策略是不同的。也就是说，我们使用不同的行为策略来生成样本，然后使用生成的样本来更新关于目标策略的统计量。

给定时间 $t$ 的状态 $S_t$，我们可以使用策略 $\pi$ 或策略 $b$ 生成轨迹 $S_t, A_t, R_{t+1}, S_{t+1}, A_{t+1}, \ldots, S_{T-1}, A_{T-1}, R_T, S_T$。该轨迹由策略 $\pi$ 和策略 $b$ 生成的概率分别为

$$\begin{aligned}

\mathrm{Pr}_{\pi}[A_t, R_{t+1}, S_{t+1}, A_{t+1}, \ldots, S_{T-1}, A_{T-1}, R_T, S_T | S_t] 
