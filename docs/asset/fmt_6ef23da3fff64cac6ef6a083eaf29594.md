
$l_c(\boldsymbol{\theta} | \boldsymbol{\theta}_k) \stackrel{\text{def}}{=} l(\boldsymbol{\theta} | \boldsymbol{\theta}_k) - c \max_s d_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta}))$

可以被视为 $g_{\pi}(\boldsymbol{\theta})$ 的一个下界。由于 $d_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta}))$ 在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的值和梯度都为零，这个下界仍然是 $g_{\pi}(\boldsymbol{\theta})$ 的一个近似，但它小于 $g_{\pi}(\boldsymbol{\theta})$。$g_{\pi}(\boldsymbol{\theta})$、$l(\boldsymbol{\theta} | \boldsymbol{\theta}_k)$ 和 $l_c(\boldsymbol{\theta} | \boldsymbol{\theta}_k)$ 之间的关系如图 8.2 所示。

在实践中，很难准确估计 $\max_s d_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta}))$。因此，我们可以使用期望

$\bar{d}_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta})) \stackrel{\text{def}}{=} \mathrm{E}_{S \sim \pi(\boldsymbol{\theta}_k)}\left[d_{\mathrm{KL}}(\pi(\cdot | S; \boldsymbol{\theta}_k) \| \pi(\cdot | S; \boldsymbol{\theta}))\right]$

## 8.4.3 NPG：自然策略梯度

**自然策略梯度 (NPG)** 算法由 (Kakade, 2002: NPG) 提出，是一种使用代理优势函数和信赖域的迭代算法。该算法的直觉是在最大化代理优势函数的同时，将策略参数约束在信赖域内。从数学上讲，它考虑以下优化问题：

$$\begin{aligned} \text{maximize}_{\theta} \quad & \mathbb{E}_{\pi(\theta_k)} \left[ \frac{\pi(A|S; \theta)}{\pi(A|S; \theta_k)} a_{\pi(\theta_k)}(S, A) \right] \\ \text{s.t.} \quad & \mathbb{E}_{S \sim \pi(\theta_k)} [d_{\text{KL}}(\pi(\cdot|S; \theta_k) \| \pi(\cdot|S; \theta))] \leq \delta, \end{aligned}$$

其中 $\delta$ 是一个超参数。该优化的目标函数和约束都很复杂，需要进一步简化。

一种简化方法是在 $\theta = \theta_k$ 处对目标函数进行泰勒展开，并使用前两项：

$$\mathbb{E}_{\pi(\theta_k)} \left[ \frac{\pi(A|S; \theta)}{\pi(A|S; \theta_k)} a_{\pi(\theta_k)}(S, A) \right] \approx 0 + [\mathbf{g}(\theta_k)]^\top (\theta - \theta_k).$$

此外，我们对约束使用二阶近似。这样，我们得到一个简化的优化问题：

$$\begin{aligned} \text{maximize}_{\boldsymbol{\theta}} \quad & [\mathbf{g}(\boldsymbol{\theta}_k)]^\top (\boldsymbol{\theta} - \boldsymbol{\theta}_k) \\ \text{s.t.} \quad & \frac{1}{2} (\boldsymbol{\theta} - \boldsymbol{\theta}_k)^\top \mathbf{F}^{-1}(\boldsymbol{\theta}_k) \mathbf{g}(\boldsymbol{\theta}_k) \leq \delta. \end{aligned}$$

这个简化的优化问题有一个闭式解：

$$\boldsymbol{\theta}_{k+1} = \boldsymbol{\theta}_k + \sqrt{\frac{2\delta}{[\mathbf{g}(\boldsymbol{\theta}_k)]^\top \mathbf{F}^{-1}(\boldsymbol{\theta}_k) \mathbf{g}(\boldsymbol{\theta}_k)}} \mathbf{F}^{-1}(\boldsymbol{\theta}_k) \mathbf{g}(\boldsymbol{\theta}_k).$$

这里，$\sqrt{\frac{2\delta}{[\mathbf{g}(\boldsymbol{\theta}_k)]^\top \mathbf{F}^{-1}(\boldsymbol{\theta}_k) \mathbf{g}(\boldsymbol{\theta}_k)}} \mathbf{F}^{-1}(\boldsymbol{\theta}_k) \mathbf{g}(\boldsymbol{\theta}_k)$ 被称为**自然梯度** (Amari, 1998)。上述公式展示了自然策略梯度下降的更新方式。我们可以通过控制参数 $\delta$ 来控制此更新的学习率。学习率大致与 $\sqrt{\delta}$ 成正比。算法 8.7 展示了 NPG 算法。

### 算法 8.7 原始 NPG

**输入：** 环境（无数学模型）。**输出：** 最优策略估计 $\pi(\boldsymbol{\theta})$。**参数：** KL 散度上界 $\delta$，控制轨迹生成的参数，以及估计优势函数的参数（如折扣因子 $\gamma$）。

1. （初始化）初始化策略参数 $\boldsymbol{\theta}$ 和价值参数 $\mathbf{w}$。
2. （AC 更新）对于每个回合：
   2.1. （决策与采样）使用策略 $\pi(\boldsymbol{\theta})$ 生成一条轨迹。
   2.2. （计算自然梯度）使用生成的轨迹计算参数 $\boldsymbol{\theta}$ 处的策略梯度 $\mathbf{g}$ 和 Fisher 信息矩阵 $\mathbf{F}$。计算自然梯度 $\sqrt{\frac{2\delta}{\mathbf{g}^\top \mathbf{F}^{-1} \mathbf{g}}} \mathbf{F}^{-1} \mathbf{g}$。
   2.3. （更新策略参数）$\boldsymbol{\theta} \leftarrow \boldsymbol{\theta} + \sqrt{\frac{2\delta}{\mathbf{g}^\top \mathbf{F}^{-1} \mathbf{g}}} \mathbf{F}^{-1} \mathbf{g}$。
   2.4. （更新价值参数）更新 $\mathbf{w}$ 以减少价值估计的误差。

NPG 算法最大的弱点是计算 FIM 及其逆矩阵非常耗费计算资源。具体来说，NPG 需要计算 $\mathbf{F}^{-1} \mathbf{g}$，这包括 FIM 的逆矩阵 $\mathbf{F}^{-1}$。计算矩阵逆的复杂度是行数（或列数）的立方。行数等于参数 $\boldsymbol{\theta}$ 中元素的数量。$\boldsymbol{\theta}$ 中的元素数量可能非常大，尤其是在使用神经网络时。

一种在一定程度上缓解计算 FIM 逆矩阵负担的方法是共轭梯度 (CG) 方法。CG 可以直接计算 $\mathbf{F}^{-1}\mathbf{g}$，而无需计算 $\mathbf{F}^{-1}$。

### 跨学科参考 8.6

数值线性代数：共轭梯度

**共轭梯度 (CG)** 算法是一种求解线性方程组 $\mathbf{F}\mathbf{x} = \mathbf{g}$ 的算法，其中系数矩阵 $\mathbf{F}$ 是一个实对称正定矩阵。

**共轭**的定义如下：对于两个向量 $\mathbf{p}_i$ 和 $\mathbf{p}_j$，它们关于矩阵 $\mathbf{F}$ 共轭，当且仅当 $\mathbf{p}_i^\top \mathbf{F} \mathbf{p}_j = 0$。

CG 算法的直觉如下：线性方程组 $\mathbf{F}\mathbf{x} = \mathbf{g}$ 的解是二次函数 $\frac{1}{2}\mathbf{x}^\top \mathbf{F}\mathbf{x} - \mathbf{g}^\top \mathbf{x}$ 的极小点，因此我们可以将求解 $\mathbf{F}\mathbf{x} = \mathbf{g}$ 的问题转化为一个优化问题。这个问题可以通过迭代来解决。也就是说，从 $\mathbf{x}_0$ 开始，在每次迭代中，我们沿着某个方向以某个步长改变 $\mathbf{x}$ 的值。以前我们总是使用梯度下降法来寻找极小点，其中方向总是与梯度相反，学习率是预先设定的。这个过程只使用了一阶梯度。事实上，在最小化 $\frac{1}{2}\mathbf{x}^\top \mathbf{F}\mathbf{x} - \mathbf{g}^\top \mathbf{x}$ 时，我们可以做得更聪明一些，因为我们完全知道矩阵 $\mathbf{F}$。CG 算法做得更聪明：它选择与所有先前使用过的梯度都共轭的梯度，并直接使用最合适的步长。这样，CG 算法可以在更少的迭代次数内达到最优点。具体来说，在第 $k$ 次迭代（$k = 0, 1, 2, \dots$）中，令 $\mathbf{x}_k$ 表示迭代前 $\mathbf{x}$ 的值。此时，$\frac{1}{2}\mathbf{x}^\top \mathbf{F}\mathbf{x} - \mathbf{g}^\top \mathbf{x}$ 的负梯度恰好是我们需要求解的线性方程组的残差，即 $\mathbf{r}_k \overset{\text{def}}{=} \mathbf{g} - \mathbf{F}\mathbf{x}_k$。接下来，我们需要找到一个与所有 $\mathbf{p}_0, \mathbf{p}_1, \dots, \mathbf{p}_{k-1}$ 都共轭的方向。为了找到这样的方向，我们首先假设该方向为

$$\mathbf{p}_k = \mathbf{r}_k - \sum_{\kappa=0}^{k-1} \beta_{k,\kappa} \mathbf{p}_{\kappa},$$

利用 $\mathbf{p}_k^\top \mathbf{F} \mathbf{p}_{\kappa} = 0$ ($0 \le \kappa < k$) 可得

$$\beta_{k,\kappa} = \frac{\mathbf{p}_{\kappa}^\top \mathbf{F} \mathbf{r}_{\kappa}}{\mathbf{p}_{\kappa}^\top \mathbf{F} \mathbf{p}_{\kappa}}, \quad 0 \le \kappa < k.$$

这样，我们就确定了第 $k$ 次迭代的方向。然后我们尝试确定学习率 $\alpha_k$。学习率的选择需要使更新后的值 $\mathbf{x}_{k+1} = \mathbf{x}_k + \alpha_k \mathbf{p}_k$ 处的目标函数 $\frac{1}{2}\mathbf{x}^\top \mathbf{F}\mathbf{x} - \mathbf{g}^\top \mathbf{x}$ 尽可能小。由于

$$\frac{\partial}{\partial \alpha_k} \left( \frac{1}{2} (\mathbf{x}_k + \alpha_k \mathbf{p}_k)^\top \mathbf{F} (\mathbf{x}_k + \alpha_k \mathbf{p}_k) - \mathbf{g}^\top (\mathbf{x}_k + \alpha_k \mathbf{p}_k) \right) = \alpha_k \mathbf{p}_k^\top \mathbf{F} \mathbf{p}_k + \mathbf{p}_k^\top (\mathbf{F} \mathbf{x}_k - \mathbf{g}).$$

令其为 0 可得

$$\alpha_k = \frac{\mathbf{p}_k^\top (\mathbf{g} - \mathbf{F}\mathbf{x}_k)}{\mathbf{p}_k^\top \mathbf{F}\mathbf{p}_k}.$$

通过这种方式，我们确定了共轭梯度法的更新方式。

在实践中，计算可以进一步简化。定义 $\rho_k \stackrel{\text{def}}{=} \mathbf{r}_k^\top \mathbf{r}_k$，$\mathbf{z}_k \stackrel{\text{def}}{=} \mathbf{F}\mathbf{p}_k$（$k = 0, 1, 2 \dots$），我们有

$$\alpha_k = \frac{\rho_k}{\mathbf{p}_k^\top \mathbf{z}_k}$$

$$\mathbf{r}_{k+1} = \mathbf{r}_k - \alpha_k \mathbf{z}_k$$

$$\mathbf{p}_{k+1} = \mathbf{r}_{k+1} + \frac{\rho_{k+1}}{\rho_k} \mathbf{p}_k.$$

（证明因其复杂性而省略。）

相应地，共轭梯度算法如算法 8.8 所示。步骤 2.2 还引入了一个小的正数 $\varepsilon_{\text{CG}}$（例如，$\varepsilon_{\text{CG}} = 10^{-8}$）以提高数值稳定性。

## 算法 8.8 共轭梯度法

**输入：** 矩阵 $\mathbf{F}$ 和向量 $\mathbf{g}$。

**输出：** $\mathbf{x}$（线性方程组 $\mathbf{F}\mathbf{x} = \mathbf{g}$ 的解）。

**参数：** 控制迭代的参数（例如，最大迭代次数 $n_{\text{CG}}$ 或容差 $\rho_{\text{tol}}$），以及用于数值稳定性的参数 $\varepsilon_{\text{CG}} > 0$。

1. （初始化）设置起始点 $\mathbf{x} \leftarrow$ 任意值，残差 $\mathbf{r} \leftarrow \mathbf{g} - \mathbf{F}\mathbf{x}$，基向量 $\mathbf{p} \leftarrow \mathbf{r}$，以及 $\rho \leftarrow \mathbf{r}^\top \mathbf{r}$。
2. （迭代）对于 $k = 1, \dots, n_{\text{CG}}$：
   2.1. $\mathbf{z} \leftarrow \mathbf{F}\mathbf{p}$。
   2.2. （计算学习率）$\alpha \leftarrow \frac{\rho}{\mathbf{p}^\top \mathbf{z} + \varepsilon_{\text{CG}}}$。
   2.3. （更新值）$\mathbf{x} \leftarrow \mathbf{x} + \alpha \mathbf{p}$。
   2.4. （更新残差）$\mathbf{r} \leftarrow \mathbf{r} - \alpha \mathbf{z}$。
   2.5. （更新基向量）$\rho_{\text{new}} \leftarrow \mathbf{r}^\top \mathbf{r}$，$\mathbf{p} \leftarrow \mathbf{r} + \frac{\rho_{\text{new}}}{\rho} \mathbf{p}$。
   2.6. $\rho \leftarrow \rho_{\text{new}}$。（如果设置了容差 $\rho_{\text{tol}}$ 且 $\rho < \rho_{\text{tol}}$，则跳出循环。）

算法 8.9 展示了使用共轭梯度的自然策略梯度算法。

## 算法 8.9 使用共轭梯度的自然策略梯度

**输入：** 环境（无数学模型）。

**输出：** 最优策略估计 $\pi(\boldsymbol{\theta})$。

**参数：** 共轭梯度法的参数（例如，$n_{\text{CG}}$、$\rho_{\text{tol}}$ 和 $\varepsilon_{\text{CG}}$），KL 散度的上界 $\delta$，控制轨迹生成的参数，以及用于估计优势函数的参数（如折扣因子 $\gamma$）。

1. （初始化）初始化策略参数 $\boldsymbol{\theta}$ 和价值参数 $\mathbf{w}$。
2. （演员-评论家更新）对于每个回合：
   2.1. （决策与采样）使用策略 $\pi(\boldsymbol{\theta})$ 生成一条轨迹。
