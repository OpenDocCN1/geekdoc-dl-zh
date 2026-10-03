
作为一个特例，若 $Q > 0$，则 $\bar{Q} > 0$。注意，方程 (2.43) 是著名的 *Lyapunov 方程*。由于 $\bar{A}$ 是 Hurwitz 的，$\bar{P}$ 是 (2.43) 的唯一解且为正定。当然，$Q > 0$ 也显然意味着 $(A, Q)$ 是可观测的，因此，命题 2.7 的相同结论成立。

### 2.3.4 线性二次调节器微分 Riccati 方程的前向传播

在命题 2.6 中，$P(t)$ ($t \leq 0$) 是 DRE (2.28) 在 $P(0) = P_0$ 条件下的后向解。令 $\hat{P}(t) = P(-t)$，其中 $t \geq 0$。则

$$\dot{\hat{P}}(t) = -\dot{P}(-t) = P(-t)A + A^T P(-t) + Q - P(-t)BR^{-1}B^T P(-t)$$

$$= \hat{P}(t)A + A^T \hat{P}(t) + Q - \hat{P}(t)BR^{-1}B^T \hat{P}(t), \quad \hat{P}(0) = P_0.$$

换句话说，$\hat{P}(t)$ 求解前向 DRE：

$$\dot{P}(t) = P(t)A + A^T P(t) + Q - P(t)BR^{-1}B^T P(t), \quad P(0) = P_0. \tag{2.44}$$

在 $(A, B)$ 可镇定且 $(A, Q)$ 可检测的假设下，命题 2.6 保证 (2.44) 在 $[0, \infty)$ 上的唯一解 $P(t)$ 满足

$$\|P(t) - \bar{P}\| \leq c e^{-\sigma t}, \quad \forall t \geq 0. \tag{2.45}$$

当未来动态不一定已知时，DRE 的前向传播更为可取。这将是本书的前提。通过对一个增量学习的动力系统传播一个类 Riccati 微分方程，我们试图基于这个前向 DRE 的解来构造镇定控制器。

对于线性时不变系统的 LQR 控制，通过前向传播 (2.44) 求解的 $P(t)$ 定义了一个如下形式的反馈控制器

$$u(t) = -R^{-1}B^T P(t)x(t), \quad t \geq 0. \tag{2.46}$$

由于当 $t \to \infty$ 时 $P(t) \to \bar{P}$，其中 $\bar{P}$ 是 ARE (2.37) 的唯一镇定解，因此合理推测 (2.46) 也是镇定的。我们在下面的定理中证明这确实是这种情况。

**定理 2.2** *假设 $(A, B)$ 可镇定且 $Q$ 正定。令 $P(t)$ 表示前向 DRE (2.44) 在 $P(0) = P_0 \geq 0$ 下的解。考虑在反馈控制器 (2.46) 下的闭环系统：*

$$\dot{x} = f(t, x) := (A - BR^{-1}B^T P(t))x. \tag{2.47}$$

*则原点对于闭环系统是全局一致指数稳定 (GUES) 的。*

证明：注意 $Q > 0$ 意味着 $(A, Q)$ 是可观测的（因此也是可检测的）。根据命题 2.6，$P(t)$ 收敛到 ARE (2.37) 的唯一镇定解 $\bar{P}$。根据命题 2.7，$\bar{P} > 0$。考虑 Lyapunov 函数

$V(x) = x^T \bar{P} x$。

令 $S = B R^{-1} B^T$。显然，$S$ 是一个常数对称矩阵且 $S \geq 0$。此外，命题 2.4 表明 $P(t)$ 也是对称的。我们有

$\dot{V}(x) = x^T \bar{P} (A - S P(t)) x + x^T \bar{P} (A^T - P(t) S) \bar{P} x$

$= x^T [\bar{P} A + A^T \bar{P} - \bar{P} S P(t) - P(t) S \bar{P}] x$

$= x^T [\bar{P} A + A^T \bar{P} + Q - \bar{P} S \bar{P} - Q + \bar{P} S \bar{P} - \bar{P} S P(t) - P(t) S \bar{P}] x$

$= x^T [-Q - \bar{P} S \bar{P} + 2 \bar{P} S \bar{P} - \bar{P} S P(t) - P(t) S \bar{P}] x$

$\leq -x^T (Q - E(t)) x$,

其中 $E(t) = 2 \bar{P} S \bar{P} - \bar{P} S P(t) - P(t) S \bar{P}$，我们利用了 $\bar{P}$ 满足的 ARE (2.37) 得到最后一个等式，并利用 $\bar{P} S \bar{P} \geq 0$ 得到不等式。由于当 $t \to \infty$ 时 $P(t) \to \bar{P}$，我们有当 $t \to \infty$ 时 $E(t) \to 0$。这可以通过在 $E(t) = \bar{P} S (\bar{P} - P(t)) + (\bar{P} - P(t)) S \bar{P}$ 中取 $t \to \infty$ 的极限看出。存在某个 $T > 0$ 和一个正常数 $\mu$ 使得 $Q - E(t) - \mu I \geq 0$。由此可得

$\dot{V}(x) \leq -\mu \|x\|^2$, $\forall t \geq T$, $\forall x \in \mathbb{R}^n$. (2.48)

遵循与指数稳定性 Lyapunov 定理证明（见定理 1.2）类似的论证，我们可以证明存在某个 $k > 0$ 和 $c > 0$ 使得

$\|x(t)\| \leq k \|x(T)\| e^{-c(t-T)}$, $t \geq T$. (2.49)

由连续性及当 $t \to \infty$ 时 $P(t) \to \bar{P}$ 的事实，$P(t)$ 在 $[0, \infty)$ 上有界。由 (2.47) 可知，存在常数 $C > 0$ 和 $M > 0$ 使得

$\|x(t)\| \leq M \|x_0\| e^{Ct}$, $t \geq 0$, (2.50)

其中 $x_0 = x(0)$。实际上，一个简单的比较论证足以证明这一点。我们有

$\frac{d}{dt} [\|x(t)\|^2] = 2 x^T(t) (A - B R^{-1} B^T P(t)) x(t) \leq 2C \|x(t)\|^2$,

其中这样的常数 $C > 0$ 存在，因为 $P(t)$ 在 $[0, \infty)$ 上有界，这意味着 (2.50) 成立且 $M = 1$。在区间 $[0, T]$ 上，我们可以将 (2.50) 重写如下：

$\|x(t)\| \leq M e^{(C+c)t} \|x_0\| e^{-ct} \leq M e^{(C+c)T} \|x_0\| e^{-ct}$, $\forall t \in [0, T]$. (2.51)

对于 $t \geq T$，将 (2.49) 重写如下：

$\|x(t)\| \leq k e^{cT} \|x(T)\| e^{-ct} \leq k M e^{(C+c)T} \|x_0\| e^{-ct}$, $\forall t \geq T$, (2.52)

其中我们使用了来自 (2.50) 的 $x(T) \leq M \|x_0\| e^{CT}$。结合 (2.51) 和 (2.52) 得到

$\|x(t)\| \leq K \|x_0\| e^{-ct}, \quad \forall t \geq 0, \qquad (2.53)$

其中 $K = kMe^{(C+c)T}$（注意，为使 (2.49) 成立，$k \geq 1$）。这验证了原点对于闭环系统 (2.47) 是 GUES 的。

## 2.4 总结

本章简要介绍了最优控制理论及其与闭环稳定性分析的联系。这里的重点是使用 HJB 方法推导最优反馈控制。对于无限时域问题，使用 Lyapunov 分析来研究最优反馈控制下闭环系统的渐近稳定性。对于线性时不变系统，我们简要介绍了经典的 LQR 理论，强调了当控制时域趋于无穷时 DRE 和 ARE 之间的联系。

撰写本章的主要参考文献包括：最优控制理论参考 [Liberzon, 2003]，最优反馈控制的 Lyapunov 分析参考 Bernstein [1993]，DRE 收敛性参考 Callier 和 Willems [1981]、Callier 等 [1994] 以及 Prach 等 [2015]。定理 2.1 重新表述了 [Bernstein, 1993, Theorem 3.1] 关于集合稳定性的内容。定理 2.2 在稍弱的条件下（$(A, B)$ 的可镇定性代替可控性）加强了 [Prach et al., 2015, Theorem 3] 的结论（从渐近收敛到全局一致指数稳定性）。证明也有所不同，选择了更简单的时不变 Lyapunov 函数（尽管 [Prach et al., 2015, Theorem 3] 中的时变函数也适用）。前向传播 DRE 的思想将在后续章节中重新讨论，用于基于从采样数据中辨识的系统模型来计算在线最优控制器。

## 参考文献

- Richard E. Bellman. *Dynamic Programming*. Princeton University Press, 1957.

- Dennis S. Bernstein. Nonquadratic cost and nonlinear feedback control. *International Journal of Robust and Nonlinear Control*, 3(3):211–229, 1993.

- Frank M. Callier and Jacques L. Willems. Criterion for the convergence of the solution of the Riccati differential equation. *IEEE Transactions on Automatic Control*, 26(6):1232–1242, 1981.

- Frank M. Callier, Joseph Winkin, and Jacques L. Willems. Convergence of the time-invariant Riccati differential equation and LQ-problem: Mechanisms of attraction. *International Journal of Control*, 59(4):983–1000, 1994.

- Joao P. Hespanha. *Linear Systems Theory*. Princeton University Press, 2018.

- Daniel Liberzon. *Switching in Systems and Control*. Springer, 2003.

- Daniel Liberzon. *Calculus of Variations and Optimal Control Theory*. Princeton University Press, 2011.

- Anna Prach, Ozan Tekinalp, and Dennis S. Bernstein. Infinite-horizon linear-quadratic control by forward propagation of the differential Riccati equation. *IEEE Control Systems Magazine*, 35(2):78–93, 2015.

# 3 强化学习

在本章中，我们介绍一种求解最优控制问题的流行计算框架。虽然它被称为 *强化学习* (RL) [Sutton and Barto, 2018]，但其背后的基本原理是动态规划、最优性原理以及著名的 Hamilton–Jacobi–Bellman (HJB) 方程。事实上，传统的 RL 领域现在已与 Markov 决策过程 (MDP) 的最优控制文献紧密相连，后者由 Richard Bellman 在 1950 年代开创 [Bellman, 1957]。然而，我们感兴趣的连续控制问题是由微分方程建模的。本章的目的是介绍解决这类问题的标准 RL 技术的一个子集。我们的重点是连续时间控制系统，并旨在为所有技术结果提供自包含的证明。

## 3.1 具有二次代价的控制仿射系统

考虑一类具有如下形式 *控制仿射* 动态的最优控制问题

$$\dot{x} = f(x) + g(x)u, \tag{3.1}$$

其中 $f : \mathbb{R}^n \to \mathbb{R}^n$ 和 $g : \mathbb{R}^n \to \mathbb{R}^{n \times m}$，$x \in \mathbb{R}^n$ 是状态，$u$ 是控制输入。相关的代价函数在控制上是二次的，定义如下：

$$J(x_0, u) = \int_0^\infty [Q(x(t)) + u^T(t)R(x(t))u(t)]dt, \tag{3.2}$$其中 $Q : \mathbb{R}^n \to \mathbb{R}$ 是关于紧集 $A \subseteq \mathbb{R}^n$ 的正定函数，$R : \mathbb{R}^n \to \mathbb{R}$ 关于 $A$ 对称且正定。我们假设当 $u = 0$ 时，$A$ 对于系统 (3.1) 是前向不变的。

令 $V : \mathbb{R}^n \to \mathbb{R}$ 表示值函数，即

$$V(x) = \inf_{u \in (\mathbb{R}^n)^{[0, \infty)}} J(x, u). \tag{3.3}$$

我们假设值函数是连续可微的。对于此问题，HJB 方程 (2.12) 变为

$$0 = \inf_{u \in \mathbb{R}^m} \left\{ Q(x) + u^T R(x) u + \frac{\partial V}{\partial x}(x)(f(x) + g(x)u) \right\}.$$

我们可以通过选择

$$u = \kappa(x) = -\frac{1}{2} R^{-1} g^T(x) \left( \frac{\partial V}{\partial x}(x) \right)^T. \tag{3.4}$$

来最小化右端项（关于 $u$ 是二次的）。

由此，HJB 方程简化为

$$0 = Q(x) + \frac{\partial V}{\partial x}(x)f(x) - \frac{1}{4} \frac{\partial V}{\partial x}(x)g(x)R^{-1}(x)g^T(x) \left( \frac{\partial V}{\partial x}(x) \right)^T. \tag{3.5}$$

注意，这个推导过程与 LQR 的推导几乎相同，区别仅在于 $Q, R, f$ 和 $g$ 对 $x$ 的非线性依赖，但这并不增加推导的难度，因为关键在于代价函数是二次的且动力学关于 $u$ 是线性的。

我们将定理 2.1 针对此问题重新表述如下，以提供 (3.1) 的最优控制和稳定化的充分条件。

**定理 3.1** *假设存在一个二次连续可微函数 $V : \mathbb{R}^n \to \mathbb{R}$ 满足 (3.5)。令 $u = \kappa(x)$ 由 (3.4) 给出。假设 $V$ 关于 $A$ 是正定的。那么，对于闭环系统：*

$$\dot{x} = f(x) + g(x)\kappa(x), \tag{3.6}$$

*集合 $A$ 是一致渐近稳定（UAS）的，并且 $\kappa$ 在以下意义下是最优的：*

$$J(x_0, \kappa(x(\cdot))) = V(x_0) = \min_{u(\cdot) \in \mathcal{K}(x_0)} J(x_0, u(\cdot)), \tag{3.7}$$

*其中 $\mathcal{K}(x_0)$ 是 (3.1) 关于 $A$ 的稳定化控制器类。此外，如果 $V$ 是径向无界的，那么 $A$ 对于 (3.6) 是全局一致渐近稳定（GUAS）的。*

虽然大多数文献关注以原点为目标集的最优控制和稳定化，但根据定理 2.1，处理紧目标集 $A$ 并不会增加太多难度。当然，当 $A = \{0\}$ 时，这简化为通常的情况。

证明：这是定理 2.1 的直接推论。事实上，(2.14) 就是 HJB 方程 (3.5)，而 (2.15) 可由下式得出

$$H\left(x, \kappa, -\left(\frac{dV}{dx}\right)^{T}\right)-H\left(x, u, -\left(\frac{dV}{dx}\right)^{T}\right)=-(u-\kappa(x))^{T} R(u-\kappa(x)) \leq 0.$$

通过注意到 $V$ 是正定的，并且

$$\frac{\partial V}{\partial x}(f(x)+g(x) \kappa(x))=-Q(x)-\frac{1}{4} \frac{\partial V}{\partial x}(x) g(x) R^{-1}(x) g^{T}(x)\left(\frac{\partial V}{\partial x}(x)\right)^{T}$$

是负定的（因为 $Q(x)$ 是正定的），所有这些都关于 $A$ 成立，从而验证了 Lyapunov 条件。$\blacksquare$

**注 3.1** 我们要求 $V$ 是二次连续可微的，以确保 $\kappa$ 是局部 Lipschitz 的，这与我们对系统右端项所作的正则性假设一致。如果 $V$ 仅仅是连续可微的，我们只能保证 $\kappa$ 的连续性。在这种情况下，解的唯一性不再有保证，但使用 Lyapunov 函数进行稳定性分析仍然适用。
