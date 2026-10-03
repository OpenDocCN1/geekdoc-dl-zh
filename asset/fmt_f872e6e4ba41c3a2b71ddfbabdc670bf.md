
其中 $Q \in \mathbb{R}^{n \times n}$ 是半正定的，$\gamma \geq 0$ 是折扣因子，$R \in \mathbb{R}^{m \times m}$ 是一个对角矩阵，其元素均为正值，由设计准则给定。

### 7.3 分段学习与控制框架

我们用具有有界不确定性的分段模型来逼近非线性系统(7.1)：

$$\dot{x} = W_{\sigma} \Phi(x) + \sum_{j=1}^{m} W_{j\sigma} \Phi(x) u_j + d_{\sigma}, \quad (7.3)$$

其中 $d_{\sigma} \in \mathbb{R}^n$ 是时变不确定性，$W_{\sigma}$ 和 $W_{j\sigma} \in \mathbb{R}^{n \times p}$ 是系数矩阵，对应于 $\sigma \in \{1, 2, \ldots, n_{\sigma}\}$ 和 $j \in \{1, 2, \ldots, m\}$，具有一组可微基函数 $\Phi(x) = [\phi_1(x) \quad \ldots \quad \phi_p(x)]^T$，$n_{\sigma}$ 表示分段的总数。此外，系统的任何分段都定义在一个凸集上，该凸集由一组线性不等式给出：$\Upsilon_{\sigma} = \{x \in D | Z_{\sigma} x \leq z_{\sigma}\}$，其中 $\sigma \in \{1, \ldots, n_{\sigma}\}$，$Z_{\sigma}$ 和 $z_{\sigma}$ 是适当维度的矩阵和向量。

我们假设集合 $\{\Upsilon_\sigma\}$ 构成域的一个划分，且其元素不共享任何内点，即 $\cup_{\sigma=1}^{n_\sigma} \Upsilon_\sigma = D$ 且对于 $\sigma \neq l$ 和 $\sigma, l \in \{1, 2, \dots, n_\sigma\}$，有 $\text{int}[\Upsilon_\sigma] \cap \text{int}[\Upsilon_l] = \emptyset$。此外，假设分段模型在 $\{\Upsilon_\sigma\}$ 的边界上是连续的，这一点稍后将详细讨论。控制输入和不确定性被假定为有界的，并分别属于集合：$U = \{u \in \mathbb{R}^m \| u_j \| \leq \bar{u}_j, \forall j \in \{1, 2, \dots, m\}\}$ 和 $\Delta_\sigma = \{d_\sigma \in \mathbb{R}^n \| d_{\sigma i} \| \leq \bar{d}_{\sigma i}, \forall i \in \{1, 2, \dots, n\}\}$。不确定性上界 $\bar{d}_\sigma = (\bar{d}_{\sigma 1}, \dots, \bar{d}_{\sigma n})$ 有待确定。

#### 7.3.1 系统辨识

定义了系统的参数化模型后，我们采用系统辨识方法来更新系统参数。对于从系统输入和状态获得的每对样本 $(x^s, u^s)$，我们首先定位包含采样状态 $x^s$ 的划分 $\{\Upsilon_\sigma\}$ 中的元素。然后，我们局部更新该特定分段的系统系数，该分段对应于采样状态所在的区域。权重根据以下公式更新：

$[\hat{W}_\sigma \quad \hat{W}_{1\sigma} \quad \dots \quad \hat{W}_{m\sigma}]_k = \arg \min_{\hat{W}} \| \hat{X}_{k\sigma} - \hat{W} \Theta_{k\sigma} \|_2^2, \quad (7.4)$

其中 $k$ 是时间步长，$\Theta_{k\sigma}$ 包含一个样本矩阵，对于第 $\sigma$ 个划分中的第 $s$ 个样本，有

$\Theta_k^s = [\Phi^T(x^s) \quad \Phi^T(x^s)u_1^s \quad \dots \quad \Phi^T(x^s)u_m^s]_k^T,$

相应地，$\hat{X}_{k\sigma}$ 包含采样的状态导数。虽然原则上可以使用任何辨识技术，例如Brunton等人[2016]和Yuan等人[2019]，但系数的线性关系使我们能够采用最小二乘技术。在本章中，由于旨在在线应用，我们实现了递归最小二乘技术，它提供了一种计算效率更高的参数更新方法。

##### 所辨识模型的连续性

考虑到假设了可微基函数，所辨识的模型在 $\Upsilon_\sigma$ 的内部对于 $\sigma \in \{1, 2, \dots, n_\sigma\}$ 是可微的。然而，模型的各分段可能在 $\Upsilon_\sigma$ 的边界处不连续，其中对于任何 $\sigma \neq l$ 和 $\sigma, l \in \{1, 2, \dots, n_\sigma\}$，有 $x \in \Upsilon_\sigma \cap \Upsilon_l$。

基于我们对从中收集样本的系统(7.1)的了解，原始系统是连续的。因此，理论上，如果选择足够多的分段并收集足够的样本，分段的边缘将收敛在一起，从而产生一个连续的模型。然而，任意选择过小的分段是不切实际的。

存在不同的技术来有效地选择 $D$ 上的划分并最佳拟合连续分段模型，例如，参见Toriello和Vielma [2012]，Breschi

### 7.3.2 数据库

尽管我们使用在线技术沿轨迹更新分段模型，但仍需为系统的每个分段收集大量样本。记录的样本集将用于后续估计系统每个模式的不确定性边界。为此，我们随时间推移，手动挑选并保存最能描述分段系统任何模式动态特性的样本。

需要注意的是，数据库将离线处理以提取不确定性边界。因此，它不会影响在线学习过程及其计算成本。任何要存储在数据库中的系统样本都包含 $(\Theta_k^s, \hat{x}_k)$，其中状态导数近似为 $\hat{x}_k = (x_k - x_{k-1})/h$，以及 $\hat{e}_k$。为了获得更好的结果，可以使用状态导数的高阶近似。

可以采用不同的技术来获取所收集样本的摘要。我们假设数据库的最大容量为 $N_d$。然后，对于分段模型的任何模式，我们持续将具有较大预测误差的样本添加到数据库中。因此，在任何步骤中，我们将预测误差 $\dot{e}_k = \|x_k - \hat{x}_k\|$ 与当前分段最近获得的平均误差 $\bar{e}_{k\sigma}$ 进行比较。因此，如果条件 $\dot{e}_k > \eta \bar{e}_{k\sigma}$ 成立，我们就将该样本添加到数据库中，其中常数 $\eta > 0$ 用于调整阈值。如果数据库中的样本数量达到最大值，我们将用新样本替换最旧的样本。

### 7.3.3 反馈控制

在第5章中，我们提出了一种基于基函数的二次参数化的矩阵微分方程，以获得反馈控制。这里，我们采用类似的学习框架，但考虑一族 $n_\sigma$ 个微分方程，每个方程对应于分段模型中系统的一个特定模式。我们沿正向时间积分以下状态相关的 Riccati 微分方程：

$$-\dot{P}_\sigma = \bar{Q} + P_\sigma \frac{\partial \Phi(x)}{\partial x} W_\sigma + W_\sigma^T \frac{\partial \Phi(x)^T}{\partial x} P_\sigma - \gamma P_\sigma - P_\sigma \frac{\partial \Phi(x)}{\partial x} \left( \sum_{j=1}^m W_{j\sigma} \Phi(x) r_j^{-1} \Phi(x)^T W_{j\sigma}^T \right) \frac{\partial \Phi(x)^T}{\partial x} P_\sigma. \quad (7.5)$$

微分方程 (7.5) 的解表征了由下式定义的值函数：

$$V_\sigma = \Phi^T P_\sigma \Phi, \quad (7.6),$$

基于此，我们得到分段控制：

$$u_j = -r_j^{-1} \frac{\partial V_\sigma^T}{\partial x} g_j(x) = -\Phi(x)^T r_j^{-1} P_\sigma \frac{\partial \Phi(x)}{\partial x} W_{j\sigma} \Phi(x). \quad (7.7)$$

## 7.4 不确定性边界分析

我们利用分段系统 (7.3) 中的不确定性来捕捉辨识中的近似误差。在本节中，我们分析最坏情况边界，为所提出的框架提供保证。

影响辨识模型精度的不确定性有两个来源。第一个是辨识模型与所做观测之间的不匹配。后者也可能受到测量噪声的影响。第二个是由于定义域中未采样的区域。我们可以通过结合这两个边界来估计模型任何分段的不确定性边界。接下来，我们将更详细地讨论获取这些边界的过程。

**假设 7.1** 对于任意给定的 $(x^s, u^s)$，令 $F_i(x^s, u^s)$ 为 $F(x^s, u^s)$ 的第 $i$ 个元素。我们假设 $F_i(x^s, u^s)$ 可以以一定的容差测量为 $\tilde{F}_i(x^s, u^s)$，其中对于所有 $i \in \{1, \dots, n\}$，满足 $|\tilde{F}_i(x^s, u^s) - F_i(x^s, u^s)| \leq \varrho_e |\tilde{F}_i(x^s, u^s)|$，且 $0 \leq \varrho_e < 1$。

我们使用辨识模型对任何样本的状态导数进行预测 $\hat{F}_i(x^s, u^s)$。因此，我们可以轻松计算预测值与使用为任何分段收集的样本对系统进行的近似评估之间的距离。这给出了损失 $|\hat{F}_i(x^s, u^s) - \tilde{F}_i(x^s, u^s)|$。

**定理 7.1** 设假设 7.1 成立，$S_{Y_\sigma}$ 表示满足 $x^s \in Y_\sigma$ 的样本对 $(x^s, u^s)$ 的索引集。那么，对于任何样本 $(x^s, u^s)$，其中 $s \in \{1, \dots, N_s\}$，预测误差的上界由下式给出：

$$|\hat{F}_i(x^s, u^s) - F_i(x^s, u^s)| \leq \bar{d}_{e\sigma i} := \max_{s \in S_{Y_\sigma}} (|\hat{F}_i(x^s, u^s) - \tilde{F}_i(x^s, u^s)| + \varrho_e |\tilde{F}_i(x^s, u^s)|),$$

其中 $\sigma \in \{1, \dots, n_\sigma\}$，且 $i \in \{1, \dots, n\}$。

*证明：* 根据假设 7.1，可以很容易地证明，对于任何 $\sigma$，可以使用分区 $\sigma$ 中的样本将预测误差界定如下：

$$|\hat{F}_i(x^s, u^s) - F_i(x^s, u^s)| \leq |\hat{F}_i(x^s, u^s) - \tilde{F}_i(x^s, u^s)| + |\tilde{F}_i(x^s, u^s) - F_i(x^s, u^s)|$$

$$\leq |\hat{F}_i(x^s, u^s) - \tilde{F}_i(x^s, u^s)| + \varrho_e |\tilde{F}_i(x^s, u^s)|$$

$$\leq \max_{s \in S_{Y_\sigma}} (|\hat{F}_i(x^s, u^s) - \tilde{F}_i(x^s, u^s)| + \varrho_e |\tilde{F}_i(x^s, u^s)|)$$

$$= \bar{d}_{e\sigma i}.$$

$\blacksquare$

### 7.4.1 用于界定误差的二次规划

样本可能并非均匀地从定义域中获取。根据动态特性的平滑程度，系统在样本间隙中可能存在不可预测的行为。因此，辨识模型在尚未访问的区域所做的预测可能具有误导性。考虑到这一点，我们假设系统给定一个 Lipschitz 常数。更具体地说，我们令 $\varrho_x \in \mathbb{R}^n_+$ 和 $\varrho_u \in \mathbb{R}^n_+$ 分别表示 $F(x, u)$ 在 $D \times U$ 上关于 $x$ 和 $u$ 的 Lipschitz 常数。我们用它来界定未采样区域的不确定性。

我们需要计算任何分段内预测误差的最坏情况，即 $|\hat{F}_i(x, u) - F_i(x, u)|$，其中 $\hat{F}(\cdot, \cdot)$ 表示辨识模型的评估。然而，根据假设 7.1，我们无法访问原始系统来精确评估 $F(\cdot, \cdot)$。因此，我们转而使用近似值来获得边界。

**假设 7.2** 对于系统 (7.1)，$\exists \varrho_x \in \mathbb{R}^n_+$ 使得对于任何 $x_0, y_0 \in D$ 和 $u \in U$，我们有

$$|F_i(x_0, u) - F_i(y_0, u)| \le \varrho_{xi} \|x_0 - y_0\|,$$

其中 $i \in \{1, \dots, n\}$。

**假设 7.3** 对于系统 (7.1)，$\exists \varrho_u \in \mathbb{R}^n_+$ 使得对于任何 $x \in D$ 和 $u_0, w_0 \in U$，我们有

$$|F_i(x, u_0) - F_i(x, w_0)| \le \varrho_{ui} \|u_0 - w_0\|,$$

其中 $i \in \{1, \dots, n\}$。

**假设 7.4** 已知 $\varrho_e$ 以及 Lipschitz 常数 $\varrho_{xi}$ 和 $\varrho_{ui}$ 的初始估计。

以下结果和边界将直接取决于 $\varrho_x$ 和 $\varrho_u$ 的选择。然而，这是我们能够进行计算的最低假设。此外，在实践中做出这样的假设并不具有限制性，因为我们通常对应用有大致的了解。而且，学习过程可以首先从连续性常数的初始猜测开始。之后，如果收集到的样本推翻了所做的假设，我们可以更新这些值。

为了计算任何分段的不确定性边界，我们首先寻找每个分段内样本之间存在的最大间隙。该过程从搜索状态和控制空间中不包含任何样本的最大间隙开始，如图 7.2 所示。令 $(x^{s*}, u^{s*})$ 为 $S_{\Upsilon_\sigma}$ 中索引的、最接近样本间隙（视为欧几里得球）中心点 $(c_{x\sigma}^*, c_{u\sigma}^*)$ 的样本，该间隙的半径为 $(r_{x\sigma}^*, r_{u\sigma}^*)$（图 7.3）。为此，我们为每个分段求解一个二次规划（QP）问题。以下 QP 的解返回中心 $c_{x\sigma}^*$，在该中心处可以在第 $\sigma$ 个分段中找到一个半径为 $r_{x\sigma}^*$ 的最大 $n$ 维球，使得该球不包含任何样本 $x^s$：

$$\begin{aligned}

\arg \max_{c_{x\sigma}, r_{x\sigma}} \quad & r_{x\sigma} \\

\text{subject to} \quad & c_{x\sigma} \in \Upsilon_\sigma \\

& \text{for } s \in S_{\Upsilon_\sigma} : \quad \|x^s - c_{x\sigma}\| \ge r_{x\sigma}.

\end{aligned}$$

(7.8)

类似地，我们可以通过求解以下问题来获得中心 $c_{u\sigma}^*$ 和半径 $r_{u\sigma}^*$，以将样本间隙表示为控制空间中的 $m$ 维球：

$$\begin{aligned}

\arg \max_{c_{u\sigma}, r_{u\sigma}} \quad & r_{u\sigma} \\

\text{subject to} \quad & c_{u\sigma} \in U \\

& \text{for } s \in S_{\Upsilon_\sigma} : \quad \|u^s - c_{u\sigma}\| \ge r_{u\sigma}.

\end{aligned}$$

(7.9)

## 7.5 分段仿射学习与控制的稳定性验证

### 7.5.1 分段仿射模型

当选择 $\Phi(x) = [1 \ x^T]$ 时，系统 (7.3) 可以得到一个特例。我们考虑系统系数的形式为 $W_{\sigma} = [C_{\sigma} \ A_{\sigma}]$ 和 $W_{j\sigma} = [B_{j\sigma} \ 0]$。

显然，$A_{\sigma}$、$B_{j\sigma}$ 和 $C_{\sigma}$ 可用于将分段仿射 (PWA) 系统改写为标准形式：

$$\dot{x} = A_{\sigma}x + \sum_{j=1}^{m} B_{j\sigma}u_j + C_{\sigma} + d_{\sigma}. \tag{7.12}$$

### 7.5.2 基于MIQP的PWA系统稳定性验证

在本节中，我们采用一种基于混合整数二次规划 (MIQP) 的验证技术，该技术基于 Chen 等人 [2020] 提出的方法。在此框架中，通过考虑未来若干步，我们验证 Lyapunov 函数是递减的。然而，它不一定是单调的，这意味着它可能在某些步骤中增加，然后在其他步骤中大幅减少以进行补偿。鉴于该方法本质上是一种离散技术，我们需要考虑 (7.12) 的离散化。通过欧拉近似，我们得到：
