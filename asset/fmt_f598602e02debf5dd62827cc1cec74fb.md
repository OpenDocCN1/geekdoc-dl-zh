
输入：策略的动作值 $q_{\pi}$。
输出：改进后的策略 $\pi'$。

1. 对于每个状态 $s \in \mathcal{S}$，找到一个使 $q_{\pi}(s, a)$ 最大化的动作 $a$。新策略 $\pi'(s) \leftarrow \arg\max_{a \in \mathcal{A}} q_{\pi}(s, a)$。

**例 2.12（饥饿与饱足）**

考虑表 2.2 中的动态和折扣因子 $\gamma = \frac{4}{5}$。我们已知，对于表 2.6 中的策略，其状态值如表 2.13 所示。由于 $\pi(\text{ignore}|\text{hungry}) > 0$ 且 $q(\text{hungry}, \text{ignore}) < q(\text{hungry}, \text{feed})$（或 $\pi(\text{ignore}|\text{full}) > 0$ 且 $q(\text{full}, \text{ignore}) < q(\text{full}, \text{feed})$），该策略可以改进。至于表 2.7 所示的策略，其状态值如表 2.15 所示，该策略无法进一步改进。

现在我们知道，对于任何策略 $\pi$，如果存在 $s \in \mathcal{S}, a \in \mathcal{A}$ 使得 $q_{\pi}(s, a) > v_{\pi}(s)$，我们总能构造一个更好的策略 $\pi'$。重复这样的构造可以得到更好的策略。当对所有 $s \in \mathcal{S}, a \in \mathcal{A}$ 都满足 $q_{\pi}(s, a) \le v_{\pi}(s)$ 时，这种迭代结束。

得到的策略是这个偏序关系中的最大元素。我们可以证明，这个偏序关系中的任何最大元素 $\pi_*$ 都满足

$$v_{\pi_*}(s) = \max_{a \in \mathcal{A}} q_{\pi_*}(s, a), \quad s \in \mathcal{S}.$$

（证明：第 2.2.2 节告诉我们

$$v_{\pi_*}(s) = \sum_{a \in \mathcal{A}} \pi_*(a|s) q_{\pi_*}(s, a)$$

$$\le \sum_{a \in \mathcal{A}} \pi_*(a|s) \max_{a' \in \mathcal{A}} q_{\pi_*}(s, a')$$

$$= \max_{a' \in \mathcal{A}} q_{\pi_*}(s, a'), \quad s \in \mathcal{S}.$$

因此，在迭代结束时，我们有

$$v_{\pi_*}(s) \le \max_{a \in \mathcal{A}} q_{\pi_*}(s, a) \le \max_{a \in \mathcal{A}} v_{\pi_*}(s) = v_{\pi_*}(s), \quad s \in \mathcal{S}.$$

证明完成。）

### 2.3 访问频率

上一节介绍了价值，这是强化学习中一个非常重要的概念。本节将介绍另一个重要概念，称为折扣访问频率，也称为折扣分布，它是价值的对偶量。基于折扣分布，我们可以进一步定义折扣期望。它们在强化学习研究中都扮演着重要角色。

#### 2.3.1 访问频率的定义

给定一个马尔可夫决策过程的环境和策略，我们可以确定一个状态或一个状态-动作对将被访问多少次。考虑可能的折扣，我们可以定义一个称为**折扣访问频率**的统计量，也称为**折扣分布**。它有两种形式：

- **折扣状态访问频率**（也称为折扣状态分布）

  情景任务：$\eta_{\pi}(s) \stackrel{\text{def}}{=} \sum_{t=1}^{+\infty} \operatorname{Pr}_{\pi}[T=t] \sum_{\tau=0}^{t-1} \gamma^{\tau} \operatorname{Pr}_{\pi}[S_{\tau}=s], \quad s \in \mathcal{S}$,

  持续任务：$\eta_{\pi}(s) \stackrel{\text{def}}{=} \sum_{\tau=1}^{+\infty} \gamma^{\tau} \operatorname{Pr}_{\pi}[S_{\tau}=s], \quad s \in \mathcal{S}$.

- **折扣状态-动作访问频率**（也称为折扣状态-动作分布）

  情景任务：

  $\rho_{\pi}(s, a) \stackrel{\text{def}}{=} \sum_{t=1}^{+\infty} \operatorname{Pr}_{\pi}[T=t] \sum_{\tau=0}^{t-1} \gamma^{\tau} \operatorname{Pr}_{\pi}[S_{\tau}=s, A_{\tau}=a], \quad s \in \mathcal{S}, a \in \mathcal{A}(s)$,

  持续任务：

  $\rho_{\pi}(s, a) \stackrel{\text{def}}{=} \sum_{\tau=1}^{+\infty} \gamma^{\tau} \operatorname{Pr}_{\pi}[S_{\tau}=s, A_{\tau}=a], \quad s \in \mathcal{S}, a \in \mathcal{A}(s)$.

> **注意**

> 尽管折扣访问也被称为折扣分布，但它可能不是一个概率分布。我们可以验证，

情景任务：$\sum_{s \in \mathcal{S}} \eta_{\pi}(s) = \sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \rho_{\pi}(s, a) = \mathrm{E}_{\pi}\left[\frac{1-\gamma^{T}}{1-\gamma}\right]$,

持续任务：$\sum_{s \in \mathcal{S}} \eta_{\pi}(s) = \sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \rho_{\pi}(s, a) = \frac{1}{1-\gamma}$.

情景任务的证明：

$$\sum_{s \in \mathcal{S}} \eta_{\pi}(s) = \sum_{s \in \mathcal{S}} \sum_{t=1}^{+\infty} \operatorname{Pr}_{\pi}[T=t] \sum_{\tau=0}^{t-1} \gamma^{\tau} \operatorname{Pr}_{\pi}[S_{\tau}=s]$$

$$= \sum_{t=1}^{+\infty} \operatorname{Pr}_{\pi}[T=t] \sum_{\tau=0}^{t-1} \gamma^{\tau} \sum_{s \in \mathcal{S}} \operatorname{Pr}_{\pi}[S_{\tau}=s]$$

$$= \sum_{t=1}^{+\infty} \operatorname{Pr}_{\pi}[T=t] \sum_{\tau=0}^{t-1} \gamma^{\tau}$$

$$= \sum_{t=1}^{+\infty} \operatorname{Pr}_{\pi}[T=t] \frac{1-\gamma^{t}}{1-\gamma}$$

$$= \mathrm{E}_{\pi}\left[\frac{1-\gamma^{T}}{1-\gamma}\right].$$

显然，这个期望并不总是等于 1。因此，折扣分布并不总是一个分布。

**例 2.13（饥饿与饱足）**

对于表 2.2 和 2.6 中的例子，我们有

$$\eta_{\pi}(\text{hungry}) = \sum_{\tau=0}^{+\infty} \gamma^{\tau} \operatorname{Pr}_{\pi}\left[S_{\tau}=\text{hungry}\right]$$

$$\eta_{\pi}(\text{full}) = \sum_{\tau=0}^{+\infty} \gamma^{\tau} \operatorname{Pr}_{\pi}\left[S_{\tau}=\text{full}\right]$$

$$\rho_{\pi}(\text{hungry}, \text{ignore}) = \sum_{\tau=0}^{+\infty} \gamma^{\tau} \operatorname{Pr}_{\pi}\left[S_{\tau}=\text{hungry}, A_{\tau}=\text{ignore}\right]$$

$$\rho_{\pi}(\text{hungry}, \text{feed}) = \sum_{\tau=0}^{+\infty} \gamma^{\tau} \operatorname{Pr}_{\pi}\left[S_{\tau}=\text{hungry}, A_{\tau}=\text{feed}\right]$$

$$\rho_{\pi}(\text{full}, \text{ignore}) = \sum_{\tau=0}^{+\infty} \gamma^{\tau} \operatorname{Pr}_{\pi}\left[S_{\tau}=\text{full}, A_{\tau}=\text{ignore}\right]$$

$$\rho_{\pi}(\text{full}, \text{feed}) = \sum_{\tau=0}^{+\infty} \gamma^{\tau} \operatorname{Pr}_{\pi}\left[S_{\tau}=\text{full}, A_{\tau}=\text{feed}\right].$$

奖励并未出现在折扣访问频率的定义中。因此，折扣访问频率并不直接依赖于奖励。

### 2.3.2 访问频率的性质

折扣状态访问频率与折扣状态-动作访问频率具有以下关系。

- **使用折扣状态-动作访问频率来反推折扣状态访问频率**

$$\eta_{\pi}(s) = \sum_{a \in \mathcal{A}(s)} \rho_{\pi}(s, a), \quad s \in \mathcal{S}.$$

（证明：对于序列任务，

$$\begin{aligned} \eta_{\pi}(s) &= \sum_{t=0}^{+\infty} \gamma^t \Pr_{\pi}[S_t = s] \\ &= \sum_{t=0}^{+\infty} \gamma^t \sum_{a \in \mathcal{A}(s)} \Pr_{\pi}[S_t = s, A_t = a] \\ &= \sum_{a \in \mathcal{A}(s)} \sum_{t=0}^{+\infty} \gamma^t \Pr_{\pi}[S_t = s, A_t = a] \\ &= \sum_{a \in \mathcal{A}(s)} \rho_{\pi}(s, a). \end{aligned}$$

我们可以用类似的方式证明序列任务。）该方程可以用向量形式表示如下：

$$\boldsymbol{\eta}_{\pi} = \mathbf{I}_{\mathcal{S}|\mathcal{S}, \mathcal{A}} \boldsymbol{\rho}_{\pi},$$

其中列向量 $\boldsymbol{\eta}_{\pi} = (\eta_{\pi}(s) : s \in \mathcal{S})^{\top}$ 有 $|\mathcal{S}|$ 个元素，列向量 $\boldsymbol{\rho}_{\pi} = (\rho_{\pi}(s, a) : (s, a) \in \mathcal{S} \times \mathcal{A})^{\top}$ 有 $|\mathcal{S}||\mathcal{A}|$ 个元素，矩阵 $\mathbf{I}_{\mathcal{S}|\mathcal{S}, \mathcal{A}}$ 有 $|\mathcal{S}| \times |\mathcal{S}||\mathcal{A}|$ 个元素。

- **使用折扣状态访问频率和策略来反推折扣状态-动作访问频率**

$$\rho_{\pi}(s, a) = \eta_{\pi}(s) \pi(a|s), \quad s \in \mathcal{S}, a \in \mathcal{A}(s).$$

（证明：以序列任务为例，

$$\begin{aligned} \rho_{\pi}(s, a) &= \sum_{t=0}^{+\infty} \gamma^t \Pr_{\pi}[S_t = s, A_t = a] \\ &= \sum_{t=0}^{+\infty} \gamma^t \Pr_{\pi}[S_t = s] \pi(a|s) \\ &= \eta_{\pi}(s) \pi(a|s). \end{aligned}$$

我们可以用类似的方式证明情节任务。）

- **使用折扣状态-动作访问频率和动力学来反推折扣状态访问频率**

$$\eta_{\pi}(s') = p_{S_0}(s') + \gamma \sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} p(s'|s, a) \rho_{\pi}(s, a), \quad s' \in \mathcal{S}.$$

（证明：对于序列任务，以 $\rho_{\pi}(s, a)$ 的定义为例，我们有

$$\sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \gamma p(s'|s, a) \rho_{\pi}(s, a)$$

$$= \sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \gamma p(s'|s, a) \sum_{t=0}^{+\infty} \gamma^t \text{Pr}_{\pi}[S_t = s, A_t = a]$$

$$= \sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \gamma p(s'|s, a) \sum_{s_0 \in \mathcal{S}} p_{S_0}(s_0) \sum_{t=0}^{+\infty} \gamma^t \text{Pr}_{\pi}[S_t = s, A_t = a | S_0 = s_0]$$

$$= \sum_{s_0 \in \mathcal{S}} p_{S_0}(s_0) \sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \gamma^{t+1} \sum_{t=0}^{+\infty} p(s'|s, a) \text{Pr}_{\pi}[S_t = s, A_t = a | S_0 = s_0]$$

$$= \sum_{s_0 \in \mathcal{S}} p_{S_0}(s_0) \sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \gamma^{t+1} \sum_{t=0}^{+\infty} \text{Pr}_{\pi}[S_{t+1} = s', S_t = s, A_t = a | S_0 = s_0]$$

$$= \sum_{s_0 \in \mathcal{S}} p_{S_0}(s_0) \sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \gamma^{t+1} \sum_{t=0}^{+\infty} \text{Pr}_{\pi}[S_{t+1} = s' | S_0 = s_0].$$

令 $1_{[\cdot]}$ 为指示函数。我们有

$$\sum_{t=0}^{+\infty} \gamma^t \text{Pr}_{\pi}[S_t = s' | S_0 = s_0]$$

$$= \text{Pr}_{\pi}[S_0 = s' | S_0 = s_0] + \sum_{t=1}^{+\infty} \gamma^t \text{Pr}_{\pi}[S_t = s' | S_0 = s_0]$$

$$= 1_{[s'=s_0]} + \sum_{t=0}^{+\infty} \gamma^{t+1} \text{Pr}_{\pi}[S_{t+1} = s' | S_0 = s_0].$$

所以

$$\sum_{t=0}^{+\infty} \gamma^{t+1} \text{Pr}_{\pi}[S_{t+1} = s' | S_0 = s_0] = \left( \sum_{t=0}^{+\infty} \gamma^t \text{Pr}_{\pi}[S_t = s' | S_0 = s_0] \right) - 1_{[s'=s_0]}.$$

将上述方程代入证明开头的方程，我们有

$$\sum_{s \in \mathcal{S}, a \in \mathcal{A}(s)} \gamma p(s'|s, a) \rho_{\pi}(s, a)$$

$$= \sum_{s_0 \in \mathcal{S}} p_{S_0}(s_0) \left( \sum_{t=0}^{+\infty} \gamma^t \Pr_{\pi} [S_t = s' | S_0 = s_0] - 1_{[s'=s_0]} \right)$$

$$= \sum_{s_0 \in \mathcal{S}} p_{S_0}(s_0) \sum_{t=0}^{+\infty} \gamma^t \Pr_{\pi} [S_t = s' | S_0 = s_0] - p_{S_0}(s')$$

$$= \eta_{\pi}(s') - p_{S_0}(s').$$

证明完成。）其向量形式为

$$\boldsymbol{\eta}_{\pi} = \mathbf{p}_{S_0} + \gamma \mathbf{P}_{S_{t+1}|S_t, A_t} \boldsymbol{\rho}_{\pi},$$
