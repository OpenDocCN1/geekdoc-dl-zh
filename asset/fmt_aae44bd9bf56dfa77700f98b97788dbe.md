
# 参考文献

Xiao Li, Yaoyu Li, John E Seem, and Peng Lei. 使用极值搜索控制MPPT信号检测光伏阵列内阻变化。 *IEEE Transactions on Control Systems Technology*, 24(1):325–333, 2016.

Abderraouf Messai, Adel Mellit, A. Guessoum, and S. A. Kalogirou. 使用GA优化的模糊逻辑控制器实现最大功率点跟踪及其FPGA实现。 *Solar Energy*, 85(2):265–277, 2011.

Alivarani Mohapatra, Byamakesh Nayak, Priti Das, and Kanungo Barada Mohanty. 部分遮挡条件下PV系统MPPT技术综述。 *Renewable and Sustainable Energy Reviews*, 80:854–867, 2017.

P. Moylan and B. Anderson. 非线性调节器理论与逆最优控制问题。 *IEEE Transactions on Automatic Control*, 18(5):460–465, 1973.

Abdollah Noori, Milad Farsi, and Reza Mahboobi Esfanjani. 升降压转换器的鲁棒切换策略。 In *Proceedings of the International Conference on Computer and Knowledge Engineering*, pages 492–496. IEEE, 2014.

Abdollah Noori, Milad Farsi, and Reza Mahboobi Esfanjani. DC-DC转换器鲁棒切换策略的设计与实现。 *IET Power Electronics*, 9(2):316–322, 2016.

Hiren Patel and Vivek Agarwal. 基于MATLAB的建模研究部分遮挡对PV阵列特性的影响。 *IEEE Transactions on Energy Conversion*, 23(1):302–310, 2008.

Raseswari Pradhan and Bidyadhar Subudhi. 光伏系统的双积分滑模MPPT控制。 *IEEE Transactions on Control Systems Technology*, 24(1):285–292, 2016.

J. Prasanth Ram, T. Sudhakar Babu, and N. Rajasekar. 太阳能PV最大功率点跟踪技术全面综述。 *Renewable and Sustainable Energy Reviews*, 67:826–847, 2017.

Miloud Rezkallah, Shailendra Kumar Sharma, Ambrish Chandra, Bhim Singh, and Daniel R. Rousse. 太阳能PV并网系统的Lyapunov函数与滑模控制方法。 *IEEE Transactions on Industrial Electronics*, 64(1):785–795, 2017.

Hamza Sahraoui, Larbi Chrifi, Said Drid, and Pascal Bussy. 基于自适应MPPT的光伏系统DC-DC转换器二阶滑模控制。 *International Journal of Renewable Energy Research*, 6(2), 2016.

P. Sivakumar, Abdullah Abdul Kader, Yogeshraj Kaliavaradhan, and M. Arutchelvi. 非线性负载条件下基于增量电导MPPT技术的PV效率分析与提升。 *Renewable Energy*, 81:543–550, 2015.

Filippo Spertino and Jean Sumaili Akilimali. 制造*I–V*失配和反向电流是大型光伏阵列的关键因素吗？ *IEEE Transactions on Industrial Electronics*, 56(11):4520–4531, 2009.

Kinattingal Sundareswaran, Sankar Peddapati, and Sankaran Palani. 随机搜索方法在部分遮挡光伏系统最大功率点跟踪中的应用。 *IET Renewable Power Generation*, 8(6):670–678, 2014.

Siew-Chong Tan, Y. M. Lai, and K. Tse Chi. 通过双积分滑面实现功率转换器的间接滑模控制。 *IEEE Transactions on Power Electronics*, 23(2):600–611, 2008.

Boutabba Tarek, Drid Said, and M. E. H. Benbouzid. 使用自适应神经模糊“ANFIS”实现光伏系统最大功率点跟踪控制。 In *Proceedings of the International Conference and Exhibition on Ecological Vehicles and Renewable Energies*, pages 1–7, 2013.

Huan-Liang Tsai. 使用Matlab/Simulink建立面向日照的光伏组件模型。 *Solar Energy*, 84(7):1318–1326, 2010.

Weidong Xiao and William G. Dunford. 一种改进的自适应爬山MPPT方法用于光伏电力系统。 In *Proceedings of the IEEE Power Electronics Specialists Conference*, pages 1957–1963. IEEE, 2004.

# 引言

在 Dulac-Arnold 等人 [2019] 的研究中，强调了强化学习（RL）方法应用的主要挑战。在各类 RL 方法中，基于模型的强化学习（MBRL）技术有时比无模型方法更受青睐，因为它们在从有限数据中学习方面效率更高，并且具有计算上易于处理的特性，允许实时推断策略。相比之下，直接 RL 方法通常需要大量数据和长时间的训练 [Duan et al., 2016]。因此，在本章中，我们将仅讨论那些能在几次尝试中提供学习机会的 MBRL 策略。

已有大量 MBRL 方法应用于飞行器，这些方法利用人类引导的演示来收集数据，并建立一个能为给定动作最佳预测未来状态的模型 [Coates et al., 2009; Bansal et al., 2016]。此外，MBRL 技术在四旋翼无人机上也得到了有效实施，这些无人机假设机载有稳定的低级控制器来学习高级控制 [Liu et al., 2016a; Abdolhosseini et al., 2013; Becker-Ehmck et al., 2020]，但这不在本章的讨论范围内。因此，在本章中，我们感兴趣的是获得一种不需要初始控制器且无需系统参数知识的低级控制。

最近，Lambert 等人 [2019] 的作者提出了一种有趣的方法，通过在真实的微型四旋翼无人机（通常称为 Crazyflie）上运行 MBRL 方法来学习低级控制器。在这种方法中，他们通过收集实验数据来训练一个神经网络，然后利用该网络在图形处理单元（GPU）上运行随机射击模型预测控制（MPC），以建立实时控制器。该方法能在几次尝试内成功达到悬停位置。然而，需要 GPU 来学习低级控制可能被视为其实施的一个限制因素。

在本章中，与 Lambert 等人 [2019] 类似，我们使用沿随机开环轨迹获得的飞行数据来建立初始模型，无需任何专家演示。然而，与 [Lambert et al., 2019] 不同的是，一旦获得初始模型及相应的控制器，我们就切换到闭环学习形式，以优化模型和所达到的性能。为了验证该方法，我们从被视为黑箱的四旋翼无人机非线性模型中获取数据。

对于一个实用的框架，MBRL 方法必须具有数据高效性，同时足够快以实现实时实施。与 [Lambert et al., 2019] 不同，我们的方法不需要大量的计算资源，因为我们通过有限数量的基函数来学习系统，并相应地获得反馈控制规则。因此，它可以作为实施中的轻量级替代方案。此外，在 Lambert 等人 [2019] 的研究中，目标是达到悬停位置，而在本章中，除了姿态控制外，我们还控制位置。这意味着四旋翼无人机同时学习到达并停留在三维空间中的给定点。这也将最大限度地减少四旋翼无人机滑出训练环境的情况。

为了学习目的，我们实现了 Farsi 和 Liu [2020] 提出的 SOL 方法，并采用递归最小二乘（RLS）算法，该算法以其在在线应用中的高效率而闻名。RLS 的成功应用可以在 Liu 等人 [2016b]、Wu 等人 [2015]、Yang 等人 [2013] 和 Schreier [2012] 的研究中找到。在本章中，作为神经网络方法的替代，我们使用了一个由基函数库构成的系统结构。因此，通过采样输入和状态，我们采用 RLS 来更新系统模型。然后，利用模型中假设的结构以及价值函数关于同一组基函数的二次参数化，我们得到一个矩阵微分方程来更新控制器，该控制器可以高效地在线积分。SOL 的一个扩展版本在 Farsi 和 Liu [2021] 中提出，用于跟踪未知系统，该扩展也可以在四旋翼无人机上实施。然而，在本章中，我们将仅关注姿态-位置控制。

本章其余部分的组织如下：在第 9.2 节，我们将介绍四旋翼无人机的非线性模型。在第 9.3 节，我们将重点介绍 SOL 框架，以及在四旋翼无人机上实时实施所需的实用考虑因素。第 9.4 节包含仿真结果。

# 9.2 四旋翼无人机模型

四旋翼无人机的非线性动力学可以写成如下形式：

$$
\dot{y} = v,
$$

$$
\dot{v} = \begin{bmatrix} 0 \\ 0 \\ -g \end{bmatrix} + \frac{1}{m} R \begin{bmatrix} 0 \\ 0 \\ T \end{bmatrix},
$$

$$
\dot{R} = RQ(\omega),
$$

$$
\dot{\omega} = J^{-1}(-\omega \times J\omega + \tau),
$$

其中状态包括三维位置 $y$、惯性系中质心的线速度 $v$、旋转矩阵 $R$ 以及相对于惯性系的体坐标系中的角速度 $\omega$。需要注意的是，第三个方程以矩阵形式写出，其中 $R$ 取值于特殊正交群 $SO(3) = \{R \in \mathbb{R}^{3 \times 3} | R^{-1} = R^T, \det(R) = 1\}$。因此，四旋翼无人机的姿态 $\chi = [\phi \ \theta \ \psi]$ 可以在任何时刻从 $R$ 中提取，分别包含滚转角、俯仰角和偏航角。

此外，重力加速度、机体质量和惯性矩阵分别由 $g$、$m$ 和

$$
J = \begin{bmatrix} I_{xx} & -I_{xy} & -I_{xz} \\ -I_{xy} & I_{yy} & -I_{yz} \\ -I_{xz} & -I_{yz} & I_{zz} \end{bmatrix}
$$

给出。

斜对称矩阵 $Q$ 由角速度 $\omega = [p \ q \ r]^T$ 构成，形式如下：

$$
Q(\omega) = \begin{bmatrix} 0 & -r & q \\ r & 0 & -p \\ -q & p & 0 \end{bmatrix}.
$$

该系统的输入由体坐标系中的力矩给出：

$$
\tau = \begin{bmatrix} C_T d(-\bar{\omega}_2^2 - \bar{\omega}_4^2 + \bar{\omega}_1^2 + \bar{\omega}_3^2) \\ C_T d(-\bar{\omega}_1^2 + \bar{\omega}_2^2 + \bar{\omega}_3^2 - \bar{\omega}_4^2) \\ C_D(\bar{\omega}_2^2 + \bar{\omega}_4^2 - \bar{\omega}_1^2 - \bar{\omega}_3^2) \end{bmatrix},
$$

以及由旋翼在体坐标系中产生的推力：

$$
T = C_T(\bar{\omega}_1^2 + \bar{\omega}_2^2 + \bar{\omega}_3^2 + \bar{\omega}_4^2)
$$

其中 $\bar{\omega}_i$、$d$、$C_T$ 和 $C_D$ 分别表示每个旋翼的转速、臂长、升力系数和阻力系数。

该系统通常由四个直流电机驱动，这些电机由脉宽调制（PWM）信号控制。为了将 PWM 值转换为转速 RPM，我们使用：

$$
\bar{\omega}_i = \eta_1 u_i + \eta_2,
$$

其中 $\eta_1$ 和 $\eta_2$ 是为每个电机指定的系数，且 $i \in \{1, 2, 3, 4\}$。因此，在学习过程中，我们将 $u_i$ 视为四旋翼无人机系统的输入。

# 9.3 基于 RLS 标识器的四旋翼无人机结构化在线学习

接下来，我们将详细讨论所提出学习过程的不同阶段。此外，我们还将介绍实施中需要考虑的因素以及所提框架的计算特性。

## 9.3.1 学习过程

学习过程按以下顺序进行：在第一阶段（预运行），我们以开环形式运行四旋翼无人机，每个电机的 PWM 值几乎相等。这些值以随机方式轻微扰动，以提供探测输入信号，从而从系统中收集多样化的样本。此类探测信号的设计和重要性在 MBRL 技术中，尤其是在系统辨识算法中，已有充分研究。例如，可参见 Pierre 等人 [2009] 和 Kamalapurkar 等人 [2018] 的研究。这些数据用于建立初始模型，以启动在线学习。

在第二阶段，我们利用预运行中获得的初始模型，以闭环形式实施学习。在控制回路中，在任何时间步 $t_k$，获取状态样本并相应地评估一组基函数。接下来，使用 RLS 算法更新系统模型。然后，利用测量值和最新的模型系数来更新价值函数，该函数用于计算下一步 $t_{k+1}$ 的控制值。

> **注 9.1** 考虑到我们假设对系统系数一无所知，初始学习是通过几次不安全的尝试完成的，类似于 Lambert 等人 [2019] 的研究。因此，系统的最初运行可能表现出较差的控制性能或不稳定性，这需要一个安全的训练环境和/或一个允许安全碰撞的重置机制。

两个模块负责在循环中进行控制和模型更新，接下来将进行讨论。

## 控制更新

考虑四旋翼无人机模型（9.1），我们使用位置、速度、姿态和角速度构成状态向量：

$x := [y \ v \ \chi \ \omega]$

其中 $x \in D \subseteq \mathbb{R}^n$，$u \in U \subseteq \mathbb{R}^m$，$n = 12$，$m = 4$。如前所述，角度 $\chi$ 可以通过状态 $R$ 获得。

沿从初始条件 $x_0 = x(0)$ 开始的轨迹最小化的代价泛函采用以下线性二次型形式：

$J(x_0, u) = \lim_{T \to \infty} \int_0^T e^{-\gamma t} (x^T Q_0 x + u^T R_0 u) \, dt, \quad (9.2)$

其中 $Q_0 \in \mathbb{R}^{n \times n}$ 是半正定矩阵，$\gamma \ge 0$ 是折扣因子，$R_0 \in \mathbb{R}^{m \times m}$ 是一个对角矩阵，其元素均为正值，由设计准则给出。

# 9 应用于四旋翼的低级控制

对于闭环系统，假设反馈控制律为 $u = v(x(t))$，其中 $t \in [0, \infty)$，则最优控制由下式给出：

$$v^* = \arg \min_{u(\cdot) \in \Gamma(x_0)} J(x_0, u(\cdot)), \tag{9.3}$$

其中 $\Gamma$ 是容许控制的集合。

目前，我们假设可以用某些可微基函数（如多项式和三角函数）来近似 (9.1) 的动力学，系统辨识方法将在后面讨论。因此，(9.1) 可改写为：

$$\dot{x} = W\Phi(x) + \sum_{j=1}^{m} W_j\Phi(x)u_j, \tag{9.4}$$

其中 $W$ 和 $W_j \in \mathbb{R}^{n \times p}$ 是对 $j = 1, 2, \dots, m$ 得到的系数矩阵，$\Phi(x) = [\phi_1(x) \dots \phi_p(x)]^T$ 是所选基函数的集合。

接下来，不失一般性，将 (9.2) 中定义的代价函数转换到基函数 $\Phi(x)$ 的空间，即

$$J(x_0, u) = \lim_{T \to \infty} \int_0^T e^{-\gamma t} \left( \Phi(x)^T \bar{Q}_0 \Phi(x) + u^T R_0 u \right) dt, \tag{9.5}$$

其中 $\bar{Q}_0 = \text{diag}([Q_0], [\mathbf{0}_{(p-n) \times (p-n)}])$ 是一个分块对角矩阵，除第一个对应于线性基 $x$ 的块 $Q_0$ 外，其余均为零。

然后，相应的 HJB 方程可以由如下定义的哈密顿量写出：

$$-\frac{\partial}{\partial t}(e^{-\gamma t}V) = \min_{u(\cdot) \in \Gamma(x_0)} \left\{ H = e^{-\gamma t} \left( \Phi(x)^T \bar{Q}_0 \Phi(x) + u^T R_0 u \right) + e^{-\gamma t} \frac{\partial V}{\partial x} \left( W\Phi(x) + \sum_{j=1}^{m} W_j\Phi(x)u_j \right) \right\}. \tag{9.6}$$
