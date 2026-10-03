
Steven L. Brunton, Joshua L. Proctor, and J. Nathan Kutz. Discovering governing equations from data by sparse identification of nonlinear dynamical systems. *Proceedings of the National Academy of Sciences of the United States of America*, 113(15):3932–3937, 2016.

Adam Coates, Pieter Abbeel, and Andrew Y. Ng. Apprenticeship learning for helicopter control. *Communications of the ACM*, 52(7):97–105, 2009.

Yan Duan, Xi Chen, Rein Houthooft, John Schulman, and Pieter Abbeel. Benchmarking deep reinforcement learning for continuous control. In *International Conference on Machine Learning*, pages 1329–1338, 2016.

9 四旋翼飞行器底层控制的应用

Gabriel Dulac-Arnold, Daniel Mankowitz, and Todd Hester. Challenges of real-world reinforcement learning. *arXiv preprint arXiv:1904.12901*, 2019.

Milad Farsi and Jun Liu. Structured online learning-based control of continuous-time nonlinear systems. *IFAC-PapersOnLine*, 53(2):8142–8149, 2020.

Milad Farsi and Jun Liu. A structured online learning approach to nonlinear tracking with unknown dynamics. In *Proceedings of the American Control Conference*, pages 2205–2211. IEEE, 2021.

Milad Farsi and Jun Liu. Structured online learning for low-level control of quadrotors. In *Proceedings of the American Control Conference*. IEEE, 2022.

A. C. Hindmarsh and L. R. Petzold. LSODA, ordinary differential equation solver for stiff or non-stiff system, 2005.

Eurika Kaiser, J. Nathan Kutz, and Steven L. Brunton. Sparse identification of nonlinear dynamics for model predictive control in the low-data limit. *Proceedings of the Royal Society A*, 474(2219):20180335, 2018.

Rushikesh Kamalapurkar, Joel A. Rosenfeld, and Warren E. Dixon. Efficient model-based reinforcement learning for approximate online optimal control. *Automatica*, 74:247–258, 2016a.

Rushikesh Kamalapurkar, Patrick Walters, and Warren E. Dixon. Model-based reinforcement learning for approximate optimal regulation. *Automatica*, 64(C):94–104, 2016b.

Rushikesh Kamalapurkar, Patrick Walters, Joel Rosenfeld, and Warren Dixon. *Reinforcement Learning for Optimal Feedback Control*. Springer, 2018.

Nathan O. Lambert, Daniel S. Drew, Joseph Yaconelli, Sergey Levine, Roberto Calandra, and Kristofer S J Pister. Low-level control of a quadrotor with deep model-based reinforcement learning. *IEEE Robotics and Automation Letters*, 4(4):4224–4230, 2019.

Hao Liu, Danjun Li, Jianxiang Xi, and Yisheng Zhong. Robust attitude controller design for miniature quadrotors. *International Journal of Robust and Nonlinear Control*, 26(4):681–696, 2016a.

X. Y. Liu, Stefano Alfi, and Stefano Bruni. An efficient recursive least square-based condition monitoring approach for a rail vehicle suspension system. *Vehicle System Dynamics*, 54(6):814–830, 2016b.

Carlos Luis and Jérôme Le Ny. Design of a trajectory tracking controller for a nanoquadcopter. *arXiv preprint arXiv:1608.05786*, 2016.

John W. Pierre, Ning Zhou, Francis K. Tuffner, John F. Hauer, Daniel J. Trudnowski, and William A Mittelstadt. Probing signal design for power system identification. *IEEE Transactions on Power Systems*, 25(2):835–843, 2009.

Zhihua Qu and Jian-Xin Xu. Model-based learning controls and their comparisons using lyapunov direct method. *Asian Journal of Control*, 4(1):99–110, 2002.

David Scherer, Paul Dubois, and Bruce Sherwood. VPython: 3D interactive scientific graphics for students. *Computing in Science & Engineering*, 2(5):56–62, 2000.

Matthias Schreier. 四旋翼飞行器的建模与自适应控制。载于*IEEE机电一体化与自动化国际会议论文集*，第383–390页。IEEE，2012年。

Lifu Wu, Xiaojun Qiu, Ian S. Burnett, and Yecai Guo. 用于混合噪声主动控制的递归最小二乘算法。*Journal of Sound and Vibration*，339:1–10，2015年。

Bin Xian, Darren M. Dawson, Marcio S. de Queiroz, and Jian Chen. 一种用于不确定非线性系统的连续渐近跟踪控制策略。*IEEE Transactions on Automatic Control*，49(7):1206–1211，2004年。

Jinpeng Yang, Zhihao Cai, Qing Lin, and Yingxun Wang. 基于自适应极点配置控制的四旋翼无人机自整定PID控制设计。载于*中国自动化大会论文集*，第233–237页。IEEE，2013年。

# 10 Python工具箱

为实现第5章的学习框架，我们开发了一个Python工具箱。本章将重点介绍该工具箱的主要功能。在此工具箱中，我们以摆系统为例来演示框架的不同功能。然而，它也可以应用于其他具有不同二次目标的动力学系统。该Python工具箱的代码可在Farsi和Liu [2022]处获取。

## 10.1 概述

我们分三节介绍工具箱的细节。工具箱的总体视图如图10.1所示，包括所开发工具的这三个部分。根据图10.1，目标和过程在左侧给出，提供了定义问题所需的元素。在中间，我们展示了工具箱的核心，包括用于处理通过与系统交互进行模型学习和控制的类。在右侧，显示了输出类。如图所示，圆形块按不同颜色分类，每种颜色代表一个Python类。在接下来的章节中，我们将详细回顾这些类中可用的方法。此外，通过一个示例，我们介绍了每个块所需的定义和初始化。

## 10.2 用户输入

在本节中，我们介绍定义学习问题所需的类，包括过程和控制目标。

![](img/480ea1caf78525c9287e88962cb6abe4_243_0.png)

**图10.1** 展示了结构化在线学习工具箱的视图。每个彩色圆圈代表一个具有特定功能的类。

### 10.2.1 过程

非线性系统以状态空间形式定义。该系统被视为一个黑箱过程，只能在特定时间步长输入控制输入并测量状态。模型和输入的维度以及定义域的范围都存储在此类中。图10.2说明了涉及的函数以及该类的输入和输出。

以下是该类可用的方法：

- `__init__()`：我们定义系统状态、输入和输出维度。此外，设置系统系数。仿真的定义域通过使用区间数组来选择。

- `dynamics()`：定义动力学，输入控制和状态，返回表示`$\dot{x}$`的`$n$`维数组。

- `integrate()`：我们设置积分器。因此，系统从上一个状态开始，按照给定的时间步长`$h$`进行积分。用户可以设置求解器及其设置，以获得足够的精度和性能。

- `read_sensor()`：一旦动力学被积分，此方法为之前定义的过程生成适当的状态测量值。此外，可以设置噪声测量以模拟现实测量。

![](img/480ea1caf78525c9287e88962cb6abe4_244_0.png)

**图10.2** 展示了`Process`类及其可用方法。初始状态、控制和时间步长作为输入给出。然后可以在每个时间间隔结束时测量状态。

- `in_domain()`：根据定义的定义域，此方法返回真值。否则，它报告超出定义域边界的维度。

### 10.2.2 目标

将非线性系统定义为未知过程后，需要设定学习目标。根据问题表述，我们使用线性二次调节器成本来定义目标。如图10.3所示，使用以下方法：

- `__init__()`：使用`Q`和`R`矩阵以及系统维度进行初始化。

- `stage_cost()`。给定每个时间步的状态和控制，我们计算运行成本。

## 10.3 SOL

在本节中，介绍工具箱的核心部分，包括模型更新和控制计算过程。

![](img/480ea1caf78525c9287e88962cb6abe4_245_0.png)

**图10.3** 基于LQR成本定义的目标类。

### 10.3.1 模型更新

如图10.4所示，涉及两个类用于更新模型。我们首先简要讨论模型更新的功能。然后，介绍`Database`和`Library`类。

- `__init__()`：我们使用系统维度和基函数列表初始化权重`$W$`。

- `update()`：我们使用系统辨识技术之一更新`$W$`。根据选择的学习算法，可能使用`Database`提供的样本历史或仅使用当前样本。

- `evaluate()`：使用`$W$`以及基函数和梯度的评估进行预测。基函数和梯度由`Library`提供，针对后面将解释的对`$(x,u)$`。

接下来，介绍`Database`和`Library`类。

### 10.3.2 数据库

当选择最小二乘法或非线性动力学稀疏辨识作为模型学习器时，我们需要准备一批输入输出数据。数据集包括采样近似状态导数`$\dot{x}$`和基于`$x$`和`$u$`的基函数集`$\Theta$`的配对。我们使用`Database`类来生成和保存数据集，如图10.5所示。

![](img/480ea1caf78525c9287e88962cb6abe4_246_0.png)

**图10.4** 展示了模型更新过程的视图。`Database`和`Library`中的样本用作更新模型的输入。然后更新后的模型可用于进行预测。

![](img/480ea1caf78525c9287e88962cb6abe4_246_1.png)

**图10.5** 展示了`Database`类，给定系统的样本，生成并保存批量模式下更新模型所需的数据集。

此类包含以下方法：

- `__init__()`：我们根据用户设置的最大样本数初始化数据集。如果目录中已存在保存的数据，则会加载它们。

- `read()`：此方法切片并仅返回包含存储样本的数据集部分。

![](img/480ea1caf78525c9287e88962cb6abe4_247_0.png)

**图10.6** 使用系统的样本和用户选择的基函数集，所示的`Library`类构建基函数向量、梯度向量以及用于打印目的的相应标签。

- `add()`：向数据集`x_dot`和`db_Theta`各写入一列，对应于由`$x, \dot{x}, u$`给出的当前样本。如果发生溢出，则在数据集中重写最旧的样本。

- `DB_save()`：使用此方法，我们将数据集以"npy"格式保存到目录中，以便在需要时可以在下次运行中加载。

### 10.3.3 库

我们使用此类处理涉及基函数及其偏导数的操作。这些包括构建基函数集以及评估这些基函数及其梯度，如图10.6所示。

- `__init__()`：初始化基函数和梯度列表。

- `_Phi()`：使用此方法，我们根据系统维度和为基函数选择的键，构建并评估`$x$`的基函数数组。

- `_pPhi()`：我们制作并评估对应于由`_Phi()`生成的基函数列表的梯度矩阵。

- `build_lbl()`：构建一个标签列表，对应于由`_Phi()`生成的基函数数组。这是为打印目的生成的，供后面将解释的`SimResults`使用。

### 10.3.4 控制

一旦模型参数更新，我们相应地计算反馈控制。为此，我们将更新后的模型参数输入到`Control`类。根据控制算法，我们需要设置一个常微分方程

## 10.4 显示与输出

在每次迭代中更新模型和控制器之后，剩下的工作就是记录结果，以便在每个学习阶段结束时进行检查和可视化。相应地，可以打印出学习到的解析模型以供检查。此外，可以选择生成不同的图表。另外，轨迹可用于图形化仿真。在本节中，我们提供了可用于生成理想结果输出的工具（图10.8和图10.9）。

图10.8 所示的类用于记录和可视化仿真结果。输出包括打印结果以及模型、价值参数、预测误差和系统响应的图表。

图10.9 三维图形仿真由所示对象处理。

### 10.4.1 图表与打印输出

以下将回顾用于打印和可视化结果的方法。为此，在类初始化之后，我们记录任何需要绘图的变量，然后在每个阶段结束时，生成并保存所有图表。

- `__init__()`。利用仿真时间长度，我们定义合适维度的数组，以记录变量的演变过程用于绘图。

- `record()`。我们将变量的当前值写入数组中与当前步索引对应的位置。

- `graph_states()`。此方法绘制所有状态和控制信号。分配两个图例和颜色列表以区分它们。

- `graph_PVE()`。说明价值参数、价值函数和预测误差的演变过程。

- `graph_pre_err()`：绘制预测误差的演变过程。

- `graph_value()`：我们绘制价值函数的演变过程。

- `printout()`。打印出学习到的解析状态空间模型和价值函数。模型以状态空间形式的基函数形式打印。同样，价值函数也以基函数形式打印。此外，还提供了每个阶段的报告，包括样本数量。

### 10.4.2 三维仿真

接下来，我们解释一个典型的仿真类，该类使用VPython [Scherer et al., 2000] 在三维环境中运行。然而，根据应用的不同，可能会使用也可能不会使用三维仿真。

- `__init__()`：我们使用 `display_instructions()` 在输出页面上打印说明和信息。然后，使用 `build_environment()` 构建并初始化三维环境。

- `update_realtime()`。如果用户选择了在线仿真，此方法会根据积分动力学在每个时间步更新对象的位置和旋转。如果仿真不是在线进行（即与学习过程同时进行），则记录数据以便在阶段结束时离线播放。这有助于解决因计算导致的视频卡顿问题。

- `run()`：如果仿真为离线模式，则在每个阶段结束时使用此方法播放仿真。

- `rotate()`。给定当前步与前一步之间的角度差，此方法更新三维对象的旋转。

- `move()`：给定当前步与前一步之间的角度差，此方法旋转并更新三维对象的旋转。

- `reset()`。在每个阶段结束时，删除某些对象，以便在下一个阶段开始时以初始状态重新构建它们。

- `collision_check()`：可以定义仿真环境中的物理约束，以触发碰撞报告。这可用于停止仿真。

## 10.5 总结
