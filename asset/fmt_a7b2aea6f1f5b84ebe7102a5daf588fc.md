
$$\nabla g_{\pi(\theta)} = \mathrm{E}_{\pi(\theta)}\left[\sum_{t=0}^{+\infty} \gamma^{t} G_{t} \nabla \ln \pi(A_{t}|S_{t}; \theta)\right].$$

我们也可以直接证明这两种形式的等价性。即，

$$\mathrm{E}_{\pi(\theta)}\left[\sum_{t=0}^{T-1} G_{0} \nabla \ln \pi(A_{t}|S_{t}; \theta)\right] = \mathrm{E}_{\pi(\theta)}\left[\sum_{t=0}^{T-1} \gamma^{t} G_{t} \nabla \ln \pi(A_{t}|S_{t}; \theta)\right].$$

为了证明这个等式，我们引入基线的概念。一个**基线**函数 $B(s)$ ($s \in \mathcal{S}$) 可以是任意确定性函数或随机函数，其值可以依赖于状态 $s$，但不能依赖于动作 $a$。满足此条件后，基线函数将满足

$$\mathrm{E}_{\pi(\theta)}\left[\gamma^{t}(G_{t} - B(S_{t})) \nabla \ln \pi(A_{t}|S_{t}; \theta)\right] = \mathrm{E}_{\pi(\theta)}\left[\gamma^{t} G_{t} \nabla \ln \pi(A_{t}|S_{t}; \theta)\right].$$

（证明：由于 $B$ 不依赖于动作 $a$，

$$\sum_{a} B(S_{t}) \nabla \pi(a|S_{t}; \theta) = B(S_{t}) \nabla \sum_{a} \pi(a|S_{t}; \theta) = B(S_{t}) \nabla 1 = 0.$$

因此，

$$\mathrm{E}_{\pi(\theta)}\left[\gamma^{t}(G_{t} - B(S_{t})) \nabla \ln \pi(a|S_{t}; \theta)\right]$$

$$= \sum_{a} \gamma^{t}(G_{t} - B(S_{t})) \nabla \pi(a|S_{t}; \theta)$$

$$= \sum_{a} \gamma^t G_t \nabla \pi(a|S_t; \theta)$$

$$= \mathbb{E}_{\pi(\theta)} \left[ \gamma^t G_t \nabla \ln \pi(a|S_t; \theta) \right]$$

证明完成。）选择基线函数为随机函数 $B(S_t) = -\sum_{\tau=0}^{t-1} \gamma^{t-\tau} R_{\tau+1}$，我们将有 $\gamma^t(G_t - B(S_t)) = G_0$。因此，我们证明了这两种形式的等价性。

在本节末尾，让我们考虑策略梯度定理的另一种形式：本节的第二种证明已经证明

$$\nabla g_{\pi(\theta)} = \mathbb{E}_{\pi(\theta)} \left[ \sum_{t=0}^{+\infty} \gamma^t q_{\pi(\theta)}(S_t, A_t) \nabla \ln \pi(A_t|S_t; \theta) \right].$$

因此，我们可以用折扣期望将其表示为

$$\nabla g_{\pi(\theta)} = \mathbb{E}_{(S,A) \sim \rho_{\pi(\theta)}} \left[ q_{\pi(\theta)}(S, A) \nabla \ln \pi(A|S; \theta) \right]$$

你可以尝试自己证明这一点。

#### 7.1.3 策略梯度与最大似然估计的关系

策略梯度方法中的更新试图最大化 $\mathbb{E}_{\pi(\theta)} \left[ \Psi_t \ln \pi(A_t|S_t; \theta) \right]$，其中 $\Psi_t$ 可以是 $G_0$、$\gamma^t G_t$ 或其他值。我们可以将此过程与监督学习中的以下最大似然估计进行比较：假设我们想用参数化函数 $\pi(\theta)$ 来近似一个策略 $\pi$。我们可以使用最大似然估计来估计 $\theta$。具体来说，我们使用策略 $\pi$ 生成大量样本，这些样本相对于策略 $\pi(\theta)$ 的对数似然与 $\mathbb{E}_{\pi(\theta)} \left[ \ln \pi(A_t|S_t; \theta) \right]$ 成正比。最大似然估计试图调整参数 $\theta$ 以增加 $\mathbb{E}_{\pi(\theta)} \left[ \ln \pi(A_t|S_t; \theta) \right]$。这里，我们注意到通过选择 $\Psi_t = 1$，$\mathbb{E}_{\pi(\theta)} \left[ \ln \pi(A_t|S_t; \theta) \right]$ 恰好等于 $\mathbb{E}_{\pi(\theta)} \left[ \Psi_t \ln \pi(A_t|S_t; \theta) \right]$。因此，策略梯度和最大似然估计之间存在一些相似之处。

策略梯度可以看作是对数似然样本 $\ln \pi(A_t|S_t; \theta)$ 的加权平均，其中权重 $\Psi_t$ 可以是正数、负数或零。特别是，如果 $\Psi_t$ 在整个情节中是常数（例如 $\Psi_t = g_0$），则该情节中的策略梯度，即 $\mathbb{E}_{\pi(\theta)} \left[ g_0 \ln \pi(A_t|S_t; \theta) \right] = g_0 \mathbb{E}_{\pi(\theta)} \left[ \ln \pi(A_t|S_t; \theta) \right]$，是情节对数似然的加权值。如果一个情节有好的回报，即 $g_0$ 是一个大的正值，那么该情节的 $\mathbb{E}_{\pi(\theta)} \left[ \ln \pi(A_t|S_t; \theta) \right]$ 的似然值将被一个大的正权重加权，并且类似的情节倾向于在未来再次出现。如果一个情节有差的回报，即 $g_0$ 是一个绝对值很大的负回报，那么似然将被一个负权重加权，因此类似的情节不太可能再次出现。这解释了为什么策略梯度可以使策略变得更好。

### 7.2 在策略策略梯度

策略梯度定理告诉我们，沿着 $\nabla g_{\pi(\theta)} = \mathbb{E}_{\pi(\theta)} \left[ \sum_{t=0}^{+\infty} \gamma^t G_t \nabla \ln \pi(A_t | S_t; \theta) \right]$ 的方向改变策略参数 $\theta$ 可能会提高回报期望。据此，我们可以设计策略梯度算法。本节考虑在策略策略梯度算法。

#### 7.2.1 VPG：原始策略梯度

策略梯度最简单的形式是**原始策略梯度 (VPG)** 算法。VPG 使用以下形式更新参数 $\theta$

$$\theta \leftarrow \theta + \alpha \gamma^t G_t \nabla \ln \pi(A_t | S_t; \theta)$$

针对轨迹中的每个状态-动作对 $(S_t, A_t)$ 进行更新。(Williams, 1992) 将此算法命名为“奖励增量 = 非负因子 $\times$ 偏移强化 $\times$ 特征资格” (REINFORCE)，意味着增量 $\alpha \gamma^t G_t \nabla \ln \pi(A_t | S_t; \theta)$ 是三个要素的乘积。使用轨迹中所有状态-动作对进行更新等价于

$$\theta \leftarrow \theta + \alpha \sum_{t=0}^{+\infty} \gamma^t G_t \nabla \ln \pi(A_t | S_t; \theta).$$

当我们使用 TensorFlow 或 PyTorch 等软件包时，我们可以将单步损失定义为 $-\gamma^t G_t \ln \pi(A_t | S_t; \theta)$，并尝试最小化整个轨迹上的平均损失。总的来说，我们沿着 $\sum_{t=0}^{+\infty} \gamma^t G_t \nabla \pi(A_t | S_t; \theta)$ 的方向改变 $\theta$。

VPG 算法如算法 7.1 所示。关于步骤 1 中的初始化，如果策略是神经网络的形式，则初始化应遵循深度学习中的实践。本书中的所有初始化都应以此方式理解。

### 算法 7.1 VPG 策略优化。

**输入：** 环境（无数学模型）。

**输出：** 最优策略估计 $\pi(\theta)$。

**参数：** 优化器（包含学习率 $\alpha$）、折扣因子 $\gamma$，以及控制轨迹数量和轨迹中最大步数的参数。

1.  (初始化) 初始化策略参数 $\theta$。

2.  (蒙特卡洛更新) 对于每个轨迹：

    2.1. (决策与采样) 使用策略 $\pi(\theta)$ 生成轨迹 $S_0, A_0, R_1, S_1, \cdots, S_{T-1}, A_{T-1}, R_T, S_T$。

    2.2. (初始化回报) $G \leftarrow 0$。

    2.3. (更新) 对于 $t \leftarrow T - 1, T - 2, \ldots, 0$：

        2.3.1. (计算回报) $G \leftarrow \gamma G + R_{t+1}$。

        2.3.2. (更新策略参数) 更新 $\boldsymbol{\theta}$ 以减少 $-\gamma^t G \ln \pi(A_t | S_t; \boldsymbol{\theta})$。（例如，$\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha \gamma^t G \nabla \ln \pi(A_t | S_t; \boldsymbol{\theta})$。）

VPG 算法最突出的缺点是其方差通常非常大。

#### 7.2.2 带基线的策略梯度

VPG 算法通常具有非常大的方差。本节使用基线函数来减少这种方差。

第 7.1.2 节已经介绍了基线函数 $B(s)$（$s \in \mathcal{S}$）的概念，它是一个依赖于状态 $s$ 但不依赖于动作 $a$ 的随机或确定性函数。基线函数具有以下性质：

$\mathrm{E}_{\pi(\boldsymbol{\theta})}\left[\gamma^t\left(G_t-B\left(S_t\right)\right) \nabla \ln \pi\left(A_t \mid S_t ; \boldsymbol{\theta}\right)\right]=\mathrm{E}_{\pi(\boldsymbol{\theta})}\left[\gamma^t G_t \nabla \ln \pi\left(A_t \mid S_t ; \boldsymbol{\theta}\right)\right]$。

我们可以任意选择基线函数。一些例子包括：

-   选择基线函数为由部分轨迹确定的随机函数 $B(S_t) = -\sum_{\tau=t}^{t-1} \gamma^{\tau-t} R_{\tau+1}$，那么 $\gamma^t(G_t - B(S_t)) = G_0$。在这种情况下，策略梯度为 $\mathrm{E}_{\pi(\boldsymbol{\theta})}\left[G_0 \nabla \ln \pi\left(A_t \mid S_t ; \boldsymbol{\theta}\right)\right]$。

-   选择基线函数为 $B(S_t) = \gamma^t v_*(S_t)$。在这种情况下，策略梯度为 $\mathrm{E}_{\pi(\boldsymbol{\theta})}\left[\gamma^t\left(G_t - v_*\left(S_t\right)\right) \nabla \ln \pi\left(A_t \mid S_t ; \boldsymbol{\theta}\right)\right]$。

在选择基线函数时，我们需要遵循以下准则：

-   基线函数应能减少方差。通常很难从理论上判断一个基线函数是否能减少方差。我们通常从实践中得知这一点。

-   基线函数需要是可获得的。例如，实际的最优值是我们永远无法知道的，因此我们不能将其用作基线。然而，我们可以估计它们，因此估计值可以用作基线。最优值估计也可以通过迭代进行更新。

状态值估计是一种可以有效减少方差的基线。算法 7.2 展示了使用状态值估计作为基线的算法。该算法有两组参数 $\boldsymbol{\theta}$ 和 $\mathbf{w}$，它们分别是最优策略估计和最优状态值估计的参数。步骤 2.3.2 和 2.3.3 更新这两个参数。这两个参数可以使用不同的优化器以不同的速度进行训练。通常，我们为策略参数的优化器分配较小的学习率，为值参数的优化器分配较大的学习率。此外，两个参数的更新都使用 $G - v(S_t; \mathbf{w})$，因此我们可以将这两个计算合并为一个。

### 算法 7.2 带基线的 VPG 策略优化。

**输入：** 环境（无数学模型）。

**输出：** 最优策略估计 $\pi(\boldsymbol{\theta})$。

**参数：** 优化器（包含学习率 $\alpha^{(\boldsymbol{\theta})}$ 和 $\alpha^{(\mathbf{w})}$）、折扣因子 $\gamma$，以及控制轨迹数量和轨迹中最大步数的参数。

1.  (初始化) 初始化策略参数 $\boldsymbol{\theta}$ 和值参数 $\mathbf{w}$。

2.  (蒙特卡洛更新) 对于每个轨迹：

    2.1. (决策与采样) 使用策略 $\pi(\boldsymbol{\theta})$ 生成轨迹 $S_0, A_0, R_1, S_1, \cdots, S_{T-1}, A_{T-1}, R_T, S_T$。

    2.2. (初始化回报) $G \leftarrow 0$。

    2.3. (更新) 对于 $t \leftarrow T-1, T-2, \ldots, 0$：

        2.3.1. (计算回报) $G \leftarrow \gamma G + R_{t+1}$。

        2.3.2. (更新值参数) 更新 $\mathbf{w}$ 以减少 $[G - v(S_t; \mathbf{w})]^2$。（例如，$\mathbf{w} \leftarrow \mathbf{w} + \alpha^{(\mathbf{w})}[G - v(S_t; \mathbf{w})]\nabla v(S_t; \mathbf{w})$。）

        2.3.3. (更新策略参数) 更新 $\boldsymbol{\theta}$ 以减少 $-\gamma^t G \ln \pi(A_t|S_t; \boldsymbol{\theta})$。（例如，$\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \alpha^{(\boldsymbol{\theta})} \gamma^t [G - v(S_t; \mathbf{w})] \nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})$。）

在带基线的策略梯度中，策略参数和值参数都需要更新。对于这种情况，需要使用双时间尺度 Robbins-Monro 算法来分析收敛性。

在本节最后，让我们分析为什么基线函数可以最小化方差。$\mathrm{E}\left[\gamma^t(G_t - B(S_t))\nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right]$ 的方差为

$\mathrm{E}\left[\gamma^t(G_t - B(S_t))\nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right]^2 - \left[\mathrm{E}\left[\gamma^t(G_t - B(S_t))\nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right]\right]^2$。

其对 $B(S_t)$ 的偏导数为

$\mathrm{E}_{\pi(\boldsymbol{\theta})}\left[-2\gamma^{2t}(G_t - B(S_t))\left[\nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right]^2\right]$

因为 $\frac{\partial}{\partial B(S_t)} \mathrm{E}_{\pi(\boldsymbol{\theta})}\left[\gamma^t(G_t - B(S_t))\left[\nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right]^2\right] = 0$。将此偏导数设为 0，并假设

$\mathrm{E}_{\pi(\boldsymbol{\theta})}\left[B(S_t)\left[\nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right]^2\right] = \mathrm{E}_{\pi(\boldsymbol{\theta})}\left[B(S_t)\right]\mathrm{E}_{\pi(\boldsymbol{\theta})}\left[\left[\nabla \ln \pi(A_t|S_t; \boldsymbol{\theta})\right]^2\right]$

我们得到

### 7.3 离策略策略梯度
