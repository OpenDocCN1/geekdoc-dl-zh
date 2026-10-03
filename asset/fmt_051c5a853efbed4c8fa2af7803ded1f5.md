
# 符号与定义

- $\mathbb{R}$：实数集。
- $\mathbb{R}_{\geq 0}$：非负实数集。
- $\mathbb{Z}$：所有整数的集合。
- $\mathbb{Z}_{\geq 0}$：非负整数集。
- $|x|$：实数 $x$ 的绝对值。
- $\mathbb{R}^n$：$n$ 维欧几里得空间。
- $\|x\|$：向量 $x \in \mathbb{R}^n$ 的 2-范数（或欧几里得范数），定义为

$$\|x\| = \sqrt{\sum_{i=1}^n |x_i|^2}.$$

- $A \setminus B$：集合 $A$ 与集合 $B$ 的差集，定义为

$$A \setminus B = \{x \mid x \in A, x \notin B\}.$$

- $\|x\|_A$：点 $x \in \mathbb{R}^n$ 到集合 $A \subseteq \mathbb{R}^n$ 的距离，即

$$\|x\|_A = \inf_{y \in A} \|x - y\|.$$

- $B_r(A)$：由所有与集合 $A \subseteq \mathbb{R}^n$ 的距离小于或等于 $r$ 的点组成的集合，即

$$B_r(A) = \{x : \|x\|_A \leq r\}.$$

如果 $A = \{x\}$，其中 $x \in \mathbb{R}^n$，则 $B_r(A)$ 简化为 $B_r(x)$。如果 $x = 0$，我们简单地记为 $B_r$。

- $\frac{\partial V}{\partial x}$：函数 $V : \mathbb{R}^n \to \mathbb{R}$ 的梯度，定义为 $\frac{\partial V}{\partial x} = \left(\frac{\partial V}{\partial x_1}, \dots, \frac{\partial V}{\partial x_n}\right)$。

- $\frac{\partial \Phi}{\partial x}$：函数 $\Phi : \mathbb{R}^n \to \mathbb{R}^p$ 的雅可比矩阵，定义为

$$\frac{\partial \Phi}{\partial x} = \begin{bmatrix} \frac{\partial \Phi_1}{\partial x} \\ \vdots \\ \frac{\partial \Phi_p}{\partial x} \end{bmatrix} = \begin{bmatrix} \frac{\partial \Phi_1}{\partial x_1} & \cdots & \frac{\partial \Phi_1}{\partial x_n} \\ \vdots & \ddots & \vdots \\ \frac{\partial \Phi_p}{\partial x_1} & \cdots & \frac{\partial \Phi_p}{\partial x_n} \end{bmatrix}.$$

## 1.2 非线性动力系统

我们考虑如下形式的非线性动力系统

$$\dot{x}(t) = f(t, x(t), w(t)), \quad x(t_0) = x_0, \tag{1.1}$$

其中 $x(t) \in \mathbb{R}^n$ 是系统状态，$w(t) \in W \subseteq \mathbb{R}^p$ 是扰动信号，$t_0 \in \mathbb{R}_{\geq 0}$ 是初始时间，$x_0$ 是初始状态。设 $D \subseteq \mathbb{R}^n$ 是一个开集，$J \subseteq \mathbb{R}$ 是一个开区间。我们假设 $f : J \times D \times W \to \mathbb{R}^n$ 满足基本的正则性条件，使得对于任意 $(t_0, x_0) \in J \times D$ 和任意“行为良好”的输入信号 $w : J \to W$，存在某个包含 $t_0$ 的区间 $J_0 \subseteq J$ 和一个唯一的局部解 $x : J_0 \to \mathbb{R}^n$，使得对于所有 $t \in J_0$，(1.1) 成立。

### 1.2.1 关于解的存在性、唯一性和延拓性的注记

**注记 1.1** *(基本正则性假设)* $f$ 对 $t$ 的依赖有时源于从另一个函数 $F(x, u, w)$ 获得 $f$，其中 $u$ 是控制输入，$w$ 是扰动输入。对于输入信号（无论是控制信号还是扰动信号），通常假设它们是分段连续的。在这种设定下，我们假设 $f(t, x, w)$ 关于 $t$ 分段连续，关于 $x$ 和 $w$ 连续，以确保对于给定的分段连续输入 $w(\cdot)$，存在局部解。这被称为*皮亚诺存在定理*。如果我们进一步假设 $f$ 关于 $x$ 是局部利普希茨连续的，即对于每个有界集 $K \subseteq J \times D \times W$，存在常数 $L$，使得

$$\|f(t, x, w) - f(t, y, w)\| \le L \|x - y\|, \quad \forall (t, x, w), (t, y, w) \in K,$$

那么 (1.1) 的每个解也是唯一的。在利普希茨连续性假设下的存在性和唯一性通常被称为*皮卡存在定理*。

在更一般的情况下，我们有时需要考虑仅关于 $t$ 可测的输入信号。如果我们允许输入信号是可测函数，那么我们需要放宽对 $f$ 关于 $t$ 可测的条件，并允许 $w(\cdot)$ 是局部本质有界的，即一个可测函数，它“几乎”等于一个在每个点的邻域内有界的函数。这里的“几乎”是指几乎处处，即除了一个零测集之外。*卡拉西奥多里存在定理*处理了这种设定下解的存在性和唯一性。

**注记 1.2** *(解的延拓)* (1.1) 的一个局部解可以延拓到其*最大存在区间* $J^* \subseteq J$。可以证明这个区间相对于 $J$ 是开的。考虑 $J = \mathbb{R}$ 和 $D = \mathbb{R}^n$ 的特殊情况。那么最大存在区间是 $\mathbb{R}$，除非解在有限时间内*爆炸*，即当时间趋近于存在区间的边界时，解变得无界。定义在 $\mathbb{R}$ 上的解称为*全局解*。如果一个解定义在 $[t_0, \infty)$ 上，我们称它是*前向完备的*。类似地，如果它定义在 $(-\infty, t_0]$ 上，我们称它是*后向完备的*。因此，证明解的全局存在性和完备性的一个常用方法是证明解在有界区间上保持有界。

关于带输入的常微分方程（ODE）非线性系统基本理论的精确数学处理，我们参考 Sontag [2013] 的附录（另见 [Haddad and Chellaboina, 2011; Khalil, 2002, 2015]）。

## 1.3 稳定性的李雅普诺夫分析

稳定性是系统与控制中的一个核心概念。我们针对 (1.1) 的解相对于一个紧不变集定义稳定性如下。

**定义 1.1** 一个集合 $A \subseteq \mathbb{R}^n$ 被称为系统 (1.1) 的**（前向）不变集**，如果它是非空的，并且对于任何 $x_0 \in A$，所有从 $x(t_0) = x_0$ 出发的 (1.1) 的解在所有 $t \ge t_0$ 时都保持在 $A$ 中。

**定义 1.2** 设 $A \subseteq \mathbb{R}^n$ 是系统 (1.1) 的一个紧致不变集。如果以下两个条件成立，则称 $A$ 对于系统 (1.1) 是**一致渐近稳定的 (UAS)**：

1. （一致稳定性）对于每个 $\epsilon > 0$，存在 $\delta = \delta(\epsilon) > 0$，使得如果 $\|x_0\|_A \le \delta$，那么对于所有 $t \ge t_0$，都有 $\|x(t)\|_A \le \epsilon$，其中 $x(t)$ 是从 $x(t_0) = x_0$ 出发的系统 (1.1) 的任意解。

2. （一致吸引性）存在某个 $\rho > 0$，使得对于任意 $\eta > 0$，存在某个 $T = T(\rho, \eta) \ge 0$，使得只要 $\|x_0\|_A \le \rho$ 且 $t \ge t_0 + T$，就有 $\|x(t)\|_A \le \eta$，其中 $x(t)$ 是从 $x(t_0) = x_0$ 出发的系统 (1.1) 的任意解。

如果上述条件对于满足 $\lim_{\epsilon \to \infty} \delta(\epsilon) = \infty$ 的 $\delta$ 选择以及任意 $\rho > 0$ 都成立，则称 $A$ 对于系统 (1.1) 是**全局一致渐近稳定的 (GUAS)**。

我们还引入渐近稳定性的一个特例如下。

**定义 1.3** 设 $A \subseteq \mathbb{R}^n$ 是系统 (1.1) 的一个紧致不变集。如果存在正常数 $\rho$、$k$ 和 $c$，使得对于所有满足 $\|x_0\|_A \le \rho$ 的解，不等式

$$\|x(t)\|_A \le k\|x_0\|_A e^{-c(t-t_0)}, \quad \forall t \ge t_0, \forall \|x_0\|_A \le \rho,$$

成立，则称 $A$ 对于系统 (1.1) 是**一致指数稳定的 (UES)**。如果上述不等式对于所有 $x_0 \in \mathbb{R}^n$ 都成立，则称其为**全局一致指数稳定的 (GUES)**。

**注 1.3** 注意，当 $A = \{0\}$ 且 $x = 0$ 是系统 (1.1) 的一个平衡点时，即对于所有 $t \ge 0$ 和 $w \in W$，有 $f(t, 0, w) = 0$，上述稳定性概念就简化为平衡点的相应稳定性概念。

我们给出关于系统 (1.1) 相对于一个紧致不变集的稳定性分析的标准 Lyapunov 定理。

**定义 1.4** 设 $D \subseteq \mathbb{R}^n$ 是一个开集，$A$ 是包含在 $D$ 中的一个紧致集。如果对于所有 $x \in A$，有 $V(x) = 0$，并且对于所有 $x \in D \setminus A$，有 $V(x) > 0$，则称函数 $V : D \to \mathbb{R}$ 是**关于 $A$ 正定的**。类似地，如果 $-V$ 是关于 $A$ 正定的，则称函数 $V : D \to \mathbb{R}$ 是关于 $A$ 负定的。

**定义 1.5** 如果当 $\|x\| \to \infty$ 时，$W(x) \to \infty$，则称函数 $W : \mathbb{R}^n \to \mathbb{R}$ 是**径向无界的**。

## 参考文献

Xiaoqiang Sun, Houzhong Zhang, Yingfeng Cai, Shaohua Wang, and Long Chen. Hybrid modeling and predictive control of intelligent vehicle longitudinal velocity considering nonlinear tire dynamics. *Nonlinear Dynamics*, 97(2):1051–1066, 2019.

Richard S. Sutton. Integrated architectures for learning, planning, and reacting based on approximating dynamic programming. In *Machine Learning Proceedings 1990*, pages 216-224. Elsevier, 1990.

Richard S. Sutton and Andrew G. Barto. *Reinforcement Learning: An Introduction*. MIT Press, 2018.

Alejandro Toriello and Juan Pablo Vielma. Fitting piecewise linear continuous functions. *European Journal of Operational Research*, 219(1):86–95, 2012.

Kyriakos G. Vamvoudakis, Frank L. Lewis, and Greg R. Hudas. Multi-agent differential graphical games: Online adaptive learning solution for synchronization with optimality. *Automatica*, 48(8):1598–1611, 2012.

Cristina Vlad, Pedro Rodriguez-Ayerbe, Emmanuel Godoy, and Pierre Lefranc. Explicit model predictive control of buck converter. In *Proceedings of the International Power Electronics and Motion Control Conference*, pages DS1e–4. IEEE, 2012.

Fei-Yue Wang, Huaguang Zhang, and Derong Liu. Adaptive dynamic programming: An introduction. *IEEE Computational Intelligence Magazine*, 4(2):39–47, 2009.

Ermo Wei, Drew Wicke, David Freelan, and Sean Luke. Multiagent soft Q-learning. In *2018 AAAI Spring Symposium Series*, 2018.

Avishai Weiss, Ilya Kolmanovsky, and Dennis S. Bernstein. Forward-integration Riccati-based output-feedback control of linear time-varying systems. In *Proceedings of the American Control Conference*, pages 6708–6714. IEEE, 2012.

Marco A. Wiering and Martijn Van Otterlo, editors. *Reinforcement Learning: State-of-the-Art*. Springer, 2012.

Xiong Yang, Derong Liu, Qinglai Wei, and Ding Wang. Guaranteed cost neural tracking control for a class of uncertain nonlinear systems using adaptive dynamic programming. *Neurocomputing*, 198:80–90, 2016.

Ting Yang, Liyuan Zhao, Wei Li, and Albert Y. Zomaya. Reinforcement learning in sustainable energy and electric systems: A survey. *Annual Reviews in Control*, 49:145–163, 2020.

Miao Yu, Chao Lu, and Yongjun Liu. Direct heuristic dynamic programming method for power system stability enhancement. In *2014 American Control Conference*, pages 747–752. IEEE, 2014.

Chao Yu, Jiming Liu, Shamim Nemati, and Guosheng Yin. Reinforcement learning in healthcare: A survey. *ACM Computing Surveys*, 55(1):1–36, 2021.

Zidong Zhang, Dongxia Zhang, and Robert C. Qiu. Deep reinforcement learning for power system applications: An overview. *CSEE Journal of Power and Energy Systems*, 6(1):213–225, 2019.

Kaiqing Zhang, Zhuoran Yang, and Tamer Başar. Multi-agent reinforcement learning: A selective overview of theories and algorithms. In *Handbook of Reinforcement Learning and Control*, pages 321–384, 2021.

Yuanheng Zhu, Dongbin Zhao, and Xiangjun Li. Using reinforcement learning techniques to solve continuous-time non-linear optimal tracking problem without system dynamics. *IET Control Theory and Applications*, 10(12):1339–1347, 2016.

Yuanyuan Zou and Shaoyuan Li. Robust model predictive control for piecewise affine systems. *Circuits, Systems & Signal Processing*, 26(3):393–406, 2007.
