

IEEE控制系统理论与应用系列
玛丽亚·多梅尼卡·迪·贝内代托，系列编辑

米拉德·法尔西 和 刘军

# 基于模型的强化学习

从数据到连续动作：基于Python的工具箱

![](img/480ea1caf78525c9287e88962cb6abe4_0_0.png)

IEEE出版社
WILEY

# 基于模型的强化学习

# IEEE出版社

霍斯巷445号
皮斯卡塔韦，新泽西州 08854

## IEEE出版社编辑委员会

莎拉·斯珀吉恩，*主编*

- 约恩·阿特利·贝内迪克松
- 安詹·博斯
- 亚当·德罗伯特
- 彼得（勇）连
- 安德烈亚斯·莫利施
- 赛义德·纳哈万迪
- 迪奥米迪斯·斯皮内利斯
- 艾哈迈德·穆拉特·特卡尔普
- 杰弗里·里德
- 托马斯·罗伯塔齐

# 基于模型的强化学习

从数据到连续动作：基于Python的工具箱

米拉德·法尔西 和 刘军
加拿大安大略省滑铁卢大学

IEEE控制系统理论与应用系列
玛丽亚·多梅尼卡·迪·贝内代托，系列编辑

![](img/480ea1caf78525c9287e88962cb6abe4_4_0.png)

版权所有 © 2023 电气与电子工程师协会
保留所有权利。

由约翰·威利父子有限公司出版，新泽西州霍博肯。
同时在加拿大出版。

未经出版商事先书面许可，或未经向版权结算中心（地址：马萨诸塞州丹弗斯市罗斯伍德大道222号，邮编01923，电话：(978) 750-8400，传真：(978) 750-4470，或网站：www.ccopyright.com）支付适当费用获得授权，不得以任何形式或任何方式（电子、机械、影印、录制、扫描或其他方式）复制、存储于检索系统或传播本出版物的任何部分，除非符合1976年美国版权法第107条或第108条的允许。向出版商请求许可应致函：约翰·威利父子有限公司，许可部，河街111号，霍博肯，新泽西州 07030，电话：(201) 748-6011，传真：(201) 748-6008，或在线访问：http://www.wiley.com/go/permission。

商标：Wiley和Wiley标志是约翰·威利父子有限公司和/或其在美国和其他国家的附属公司的商标或注册商标，未经书面许可不得使用。所有其他商标均为其各自所有者的财产。约翰·威利父子有限公司与本书中提及的任何产品或供应商无关。

责任限制/免责声明：尽管出版商和作者在准备本书时已尽最大努力，但他们对本书内容的准确性或完整性不作任何陈述或保证，并特别否认任何关于适销性或特定用途适用性的默示保证。销售代表或书面销售材料不得创建或扩展任何保证。本书所含的建议和策略可能不适用于您的情况。您应在适当情况下咨询专业人士。对于任何利润损失或任何其他商业损害，包括但不限于特殊、附带、后果性或其他损害，出版商和作者均不承担责任。此外，读者应注意，在本书撰写完成至阅读期间，本书中列出的网站可能已更改或消失。对于任何利润损失或任何其他商业损害，包括但不限于特殊、附带、后果性或其他损害，出版商和作者均不承担责任。

有关我们其他产品和服务的一般信息或技术支持，请在美国境内致电我们的客户服务部：(800) 762-2974，在美国境外致电：(317) 572-3993，或传真：(317) 572-4002。

Wiley还以多种电子格式出版其图书。印刷版中出现的部分内容可能无法以电子格式获取。有关Wiley产品的更多信息，请访问我们的网站：www.wiley.com。

*美国国会图书馆编目出版数据已申请：*

精装本 ISBN：9781119808572

封面设计：Wiley
封面图片：© Pobytov/Getty Images; Login/Shutterstock; Sazhnieva Oksana/Shutterstock

由印度钦奈的Straive公司使用STIXTwoText字体，9.5/12.5pt排版

# 目录

关于作者 *xi*
前言 *xiii*
缩略语 *xv*
引言 *xvii*

**1 非线性系统分析** *1*
1.1 符号说明 *1*
1.2 非线性动力系统 *2*
1.2.1 关于解的存在性、唯一性和延拓性的注记 *2*
1.3 李雅普诺夫稳定性分析 *3*
1.4 离散时间动力系统的稳定性分析 *7*
1.5 总结 *10*
参考文献 *10*

**2 最优控制** *11*
2.1 问题表述 *11*
2.2 动态规划 *12*
2.2.1 最优性原理 *12*
2.2.2 哈密顿-雅可比-贝尔曼方程 *14*
2.2.3 最优性的充分条件 *15*
2.2.4 无限时域问题 *16*
2.3 线性二次调节器 *18*
2.3.1 微分黎卡提方程 *18*
2.3.2 代数黎卡提方程 *23*
2.3.3 微分黎卡提方程解的收敛性 *26*
2.3.4 线性二次调节器微分黎卡提方程的前向传播 *28*
2.4 总结 *30*
参考文献 *30*

3 强化学习 33

3.1 具有二次成本的控制仿射系统 33

3.2 精确策略迭代 35

3.2.1 线性二次调节器 39

3.3 具有未知动力学和函数近似的策略迭代 41

3.3.1 具有未知动力学的线性二次调节器 46

3.4 总结 47

参考文献 48

4 动态模型学习 51

4.1 引言 51

4.1.1 自治系统 51

4.1.2 控制系统 51

4.2 模型选择 52

4.2.1 灰箱模型与黑箱模型 52

4.2.2 参数化与非参数化 52

4.3 参数化模型 54

4.3.1 基函数表示的模型 54

4.3.2 数据收集 55

4.3.3 控制系统学习 55

4.4 参数化学习算法 56

4.4.1 最小二乘法 56

4.4.2 递归最小二乘法 57

4.4.3 梯度下降法 59

4.4.4 稀疏回归 60

4.5 持续激励条件 60

4.6 Python工具箱 61

4.6.1 配置 62

4.6.2 模型更新 62

5.3 局部稳定性与最优性分析 81
5.3.1 线性二次调节器 81
5.3.2 SOL控制 82
5.4 SOL算法 83
5.4.1 ODE求解器与控制更新 84
5.4.2 辨识模型更新 85
5.4.3 数据库更新 85
5.4.4 局限性与实现考虑 86
5.4.5 近似动力学下的渐近收敛 87
5.5 仿真结果 87
5.5.1 可用给定基函数集辨识的系统 88
5.5.2 需用给定基函数集近似的系统 91
5.5.3 比较结果 98
5.6 总结 99
参考文献 99

## 6 一种用于未知动力学非线性跟踪的结构化在线学习方法 103

6.1 引言 103
6.2 用于跟踪控制的结构化在线学习 104
6.2.1 线性情况下的稳定性与最优性 108
6.3 基于SOL的跟踪控制 111
6.4 仿真结果 112
6.4.1 摆的跟踪控制 113
6.4.2 混沌洛伦兹系统的同步 114
6.5 总结 115
参考文献 118

## 7 具有稳定性保证的分段学习与控制 121

7.1 引言 121
7.2 问题表述 122
7.3 分段学习与控制框架 122
7.3.1 系统辨识 123
7.3.2 数据库 124
7.3.3 反馈控制 125
7.4 不确定性边界分析 125
7.4.1 用于界定误差的二次规划 126
7.5 分段仿射学习与控制的稳定性验证 129
7.5.1 分段仿射模型 129
7.5.2 基于MIQP的PWA系统稳定性验证 130
7.5.3 ACCPM的收敛性 133
7.6 数值结果 134
7.6.1 摆系统 134
7.6.2 具有侧滑的动态车辆系统 138
7.6.3 运行时间结果比较 140
7.7 总结 142
参考文献 143

## 8 在太阳能光伏系统中的应用 147

8.1 引言 147
8.2 问题陈述 150
8.2.1 光伏阵列模型 151
8.2.2 DC-DC升压转换器 152
8.3 光伏阵列的最优控制 154
8.3.1 最大功率点跟踪控制 156
8.3.2 参考电压跟踪控制 162
8.3.3 分段学习控制 164
8.4 应用考虑 165
8.4.1 偏导数近似过程 165
8.4.2 部分阴影效应 167
8.5 仿真结果 170
8.5.1 模型与控制验证 173
8.5.2 比较结果 174
8.5.3 无模型方法结果 176
8.5.4 分段学习结果 178
8.5.5 部分阴影结果 179
8.6 总结 182
参考文献 182

## 9 在四旋翼飞行器底层控制中的应用 187

9.1 引言 187
9.2 四旋翼模型 189
9.3 在四旋翼上使用RLS辨识器的结构化在线学习 190
9.3.1 学习过程 191
9.3.2 不确定动力学下的渐近收敛 195
9.3.3 计算特性 195
9.4 数值结果 197
9.5 总结 201
参考文献 201

## 10 Python工具箱 205

10.1 概述 205
10.2 用户输入 205

### 10.2.1 流程 206

### 10.2.2 目标 207

### 10.3 SOL 207

#### 10.3.1 模型更新 208

#### 10.3.2 数据库 208

#### 10.3.3 库 210

#### 10.3.4 控制 210

### 10.4 显示与输出 211

#### 10.4.1 图表与打印输出 213

#### 10.4.2 3D 仿真 213

### 10.5 总结 214

## 参考文献 214

## A 附录 215

### A.1 注释 5.4 的补充分析 215

### A.2 注释 5.5 的补充分析 222

## 索引 223

# 关于作者

**Milad Farsi** 于 2010 年获得大不里士大学电气工程（电子）学士学位。他于 2013 年获得萨汉德技术大学电气工程（控制系统）硕士学位。此外，他在 2012 年至 2016 年间积累了作为控制系统工程师的工业经验。后来，他于 2022 年获得加拿大滑铁卢大学应用数学博士学位，目前是该机构的博士后研究员。他的研究兴趣包括控制系统、强化学习及其在机器人和电力电子中的应用。

**Jun Liu** 于 2002 年获得上海交通大学应用数学学士学位，2005 年获得北京大学数学硕士学位，2010 年获得加拿大滑铁卢大学应用数学博士学位。他目前是滑铁卢大学应用数学副教授、加拿大混合系统与控制研究讲席教授，并指导混合系统实验室。2012 年至 2015 年，他是谢菲尔德大学控制与系统工程系的讲师。2011 年至 2012 年，他是加州理工学院控制与动力系统博士后研究员。他的主要研究兴趣是混合系统与控制的理论和应用，包括用于控制设计的严格计算方法，应用于网络物理系统和机器人。

# 前言

强化学习（RL）这一主题通常与通过试错机制进行动物学习的心理学相关联。然而，RL 技术的底层数学原理无疑是**最优控制理论**，例如 1950 年代末贝尔曼的动态规划、庞特里亚金的最大值原理以及卡尔曼的线性二次调节器（LQR）等里程碑式成果。最优控制本身植根于更古老的变分法学科，可追溯至 17 世纪末。庞特里亚金的最大值原理和哈密顿-雅可比-贝尔曼（HJB）方程是最优控制的两大支柱，后者通过最优值函数提供反馈控制策略，而前者则表征开环控制信号。

强化学习由 Barto 和 Sutton 在 1980 年代开发，灵感来源于动物学习和行为心理学。在过去十年中，随着人工智能和机器学习研究的新一波爆发，该主题在学术界和工业界都重新引起了兴趣。RL 最近的一个显著成就是解决了看似难以处理的围棋游戏，并于 2016 年击败了世界冠军。

可以说，RL 技术最初解决的问题大多是离散的。例如，走迷宫和玩电子游戏，其中状态和动作都是离散（有限）的；或者像用脉冲力平衡杆这样的简单控制任务，其中动作（控制）被选择为离散的。最近，研究人员开始研究针对连续状态和动作空间问题的 RL 方法。另一方面，经典的最优控制问题根据定义具有连续的状态和控制变量。似乎很自然地可以将最优控制问题以更一般的方式进行表述，并开发 RL 技术来求解它们。然而，从计算的角度来看，求解此类最优控制问题存在两个主要挑战。首先，大多数技术需要精确或至少近似的模型信息。其次，最优值函数和反馈控制的计算通常受到维数灾难的影响。因此，此类方法通常太慢，无法以在线方式应用。

本书正是受到这一挑战的启发，旨在开发用于连续控制问题反馈控制器在线学习的计算高效方法。本书的主要部分基于第一作者的博士论文，该论文提出了一个**结构化在线学习（SOL）**框架，通过沿状态轨迹前向积分状态相关的微分 Riccati 方程来计算反馈控制器。在线性时不变（LTI）系统的特殊情况下，这简化为在无需先验模型知识的情况下求解著名的 LQR 问题。本书的第一部分（第 1-3 章）提供了一些背景材料，包括 Lyapunov 稳定性分析、最优控制以及用于连续控制问题的 RL。剩余部分（第 4-9 章）详细讨论了 SOL 框架，涵盖了调节和跟踪问题、它们的进一步扩展以及各种案例研究。

第一作者衷心感谢那些在研究过程中鼓励和支持他的人。第二作者感谢在他的整个职业生涯中支持他的导师、学生、同事和合作者。我们衷心感谢加拿大自然科学与工程研究委员会、加拿大研究讲席计划和安大略省早期研究员计划对研究的财政支持。

加拿大安大略省滑铁卢
2022 年 4 月

Milad Farsi 和 Jun Liu

# 缩略语

-   ACCPM：解析中心割平面法
-   ARE：代数 Riccati 方程
-   DNN：深度神经网络
-   DP：动态规划
-   DRE：微分 Riccati 方程
-   FPRE：前向传播 Riccati 方程
-   GD：梯度下降
-   GUAS：全局一致渐近稳定
-   GUES：全局一致指数稳定
-   HJB：哈密顿-雅可比-贝尔曼
-   KDE：核密度估计
-   LMS：最小均方
-   LQR：线性二次调节器
-   LQT：线性二次跟踪
-   LS：最小二乘
-   LTI：线性时不变
-   MBRL：基于模型的强化学习
-   MDP：马尔可夫决策过程
-   MIQP：混合整数二次规划
-   MPC：模型预测控制
-   MPP：最大功率点
-   MPPT：最大功率点跟踪
-   NN：神经网络
-   ODE：常微分方程
-   PDE：偏微分方程
-   PE：持续激励
-   PI：策略迭代
-   PV：光伏
-   PWA：分段仿射
-   PWM：脉宽调制
-   RL：强化学习
-   RLS：递归最小二乘
-   RMSE：均方根误差
-   ROA：吸引域
-   SDRE：状态相关 Riccati 方程
-   SINDy：非线性动力学的稀疏辨识
-   SMC：滑模控制
-   SOL：结构化在线学习
-   SOS：平方和
-   TD：时间差分
-   UAS：一致渐近稳定
-   UES：一致指数稳定
-   VI：值迭代

# 引言

## 1.1 背景与动机

### 1.1.1 缺乏高效的通用非线性最优控制技术

最优控制理论在设计有效的控制系统中起着重要作用。对于线性系统，一类最优控制问题在线性二次调节器（LQR）框架下得到了成功解决。LQR 问题关注于最小化线性系统关于控制输入和状态的二次代价，求解该问题允许我们调节系统的状态和控制输入。在控制系统应用中，这提供了通过调整代价函数中使用的权重系数来专门调节系统行为的机会。然而，当转向非线性动力系统时，对于一般的非线性系统，没有系统的方法来高效地获得最优反馈控制。因此，文献中许多关于线性系统的技术通常不适用。

尽管非线性动力系统很复杂，但近年来它们吸引了研究人员的广泛关注。这主要是因为它们在建立广泛的工程应用方面的实际效益，包括电力电子、飞行控制和机器人等。考虑一般非线性动力系统的控制，最优控制涉及找到一个控制输入，该输入最小化一个依赖于受控状态轨迹和控制输入的代价函数。虽然这种问题表述可以涵盖广泛的应用，但如何高效地求解此类问题仍然是一个活跃的研究课题。

## I.1.2 最优反馈控制的重要性

通常，解决此类最优控制问题存在两种著名方法：极大（或极小）值原理 [Pontryagin, 1987] 和动态规划（DP）方法 [Bellman and Dreyfus, 1962]。要解决涉及动力学的优化问题，极大值原理要求我们求解一个两点边值问题，其解并非反馈形式。

文献中提出了大量求解最优控制问题的数值技术。这类方法通常依赖于系统精确模型的知识。在存在此类模型的情况下，最优控制输入以开环形式获得，即作为时间依赖的信号。因此，在实际问题中实施这些方法通常涉及许多控制界众所周知的复杂情况。这是因为模型失配、噪声和扰动会极大地影响在线解，导致其偏离预先规划的离线解。因此，在此类应用中，通常更倾向于获得最优控制问题的闭环解。

DP 方法解析地给出了线性二次系统的反馈控制。此外，通过使用带有值函数的 Hamilton-Jacobi-Bellman (HJB) 方程，只要值函数能够以高效的方式更新，就可能为某些实际应用推导出最优反馈控制规则。这促使我们考虑能够高效实现在实际问题中的最优反馈控制规则的条件。

## I.1.3 最优反馈控制技术的局限性

考虑一个涉及非二次性能指标的无限时域最优控制问题。利用逆最优控制的思想，只要运行代价以某种方式依赖于一个基础的 Lyapunov 函数（该函数保证了非线性闭环系统的渐近稳定性），代价泛函就可以解析地求得。然后可以得出，该 Lyapunov 函数确实是稳态 HJB 方程的解。尽管这种公式化允许解析地获得最优反馈规则，但选择合适的性能指标可能并非易事。此外，从实际角度来看，由于性能指标中的非线性，可能会导致不可预测的行为。

一种在线求解最优控制问题的成熟方法是采用假设给定策略的值函数。然后，对于任何状态，值函数通过收集从该状态开始并应用策略所产生的代价，来衡量该状态的好坏。如果可以获得这样的值函数，并且系统模型已知，那么最优策略实际上就是使系统在状态空间中朝着值下降最快的方向移动的策略。这类强化学习（RL）技术，被称为基于值的方法，包括值迭代（VI）和策略迭代（PI）算法，已被证明在有限状态和控制空间中是有效的。然而，计算量无法随着状态和控制空间的大小高效地扩展。

### 1.1.4 近似 DP 算法的复杂性

简化值更新计算的一种方法是采用近似方案。这是通过对值函数进行参数化并在训练过程中调整参数来实现的。然后，由值函数给出的最优策略也被相应地参数化和近似。任何值更新的复杂性直接取决于所采用参数的数量，人们可能会试图通过牺牲最优性来限制参数数量。因此，我们倾向于获得更高效的值参数更新规则，而不是限制参数数量。我们通过使用二次参数化的值函数重新表述问题来实现这一点。

此外，经典的 VI 算法在评估策略时并不显式使用系统模型。这对应用有益，因为不再需要完全了解系统动力学。然而，仅使用 VI 进行在线训练可能需要更长的时间才能收敛，因为模型仅通过未来状态隐式参与。因此，通过引入系统模型，学习过程可以潜在地加速。此外，这为运行一个单独的辨识单元创造了机会，其中获得的模型可以离线模拟以完成训练，或者用于学习不同目标的最优策略。

可以证明，线性系统的 VI 算法在策略评估步骤中产生一个 Lyapunov 递推。这种关于系统矩阵的 Lyapunov 方程可以高效求解。然而，对于一般的非线性情况，获得等效方程的方法并不容易高效求解。因此，我们倾向于研究为非线性系统获取高效更新规则的可能性。

## I.1.5 基于学习的跟踪方法的重要性

动态系统控制中最常见的问题之一是跟踪期望的参考轨迹，这在各种实际应用中都能找到。然而，使用传统方法设计高效的跟踪控制器通常需要对模型有透彻的理解，以及针对每个应用的计算和考虑。另一方面，RL 方法提出了一个更灵活的框架，需要较少的系统动力学信息。虽然这可能会带来额外的问题，例如安全性或计算限制，但此类方法在实际应用中已经取得了有效的成果。与调节问题类似，跟踪控制的应用可以从基于模型的强化学习（MBRL）中受益，MBRL 可以更高效地处理参数更新。

## I.1.6 实现实时控制的机会

在近似最优控制技术中，使用有限数量的参数只能产生模型和值函数的局部近似。然而，如果打算在更大的域内进行近似，则可能需要数量相当多的参数。结果，辨识和控制器的复杂性可能过高，无法在实际应用中在线执行。这使我们确信，通过考虑一组局部简单学习器，以分段的方式来规避这一约束。

如前所述，MBRL 已经有一些有趣的实际应用。受此启发，在本专著中，我们的目标是介绍能够替代传统控制器的自动化方法来解决最优控制问题。因此，包含了所提方法的详细应用，并通过数值模拟进行了演示。

## I.1.7 总结

本专著的主要动机可总结如下：

-   最优控制备受青睐，但目前尚无适用于所有非线性系统的通用解析技术。
-   与数值技术相比，反馈控制技术已知更鲁棒且计算效率更高，尤其是在连续空间中。
-   获得闭环形式反馈控制的机会很低，且已知技术仅限于某些特殊类别的系统。
-   近似 DP 提供了一种系统化的方法来获得最优反馈控制，但其复杂性随着参数数量的增加而显著增长。
-   对最优值进行高效的参数化，可能为控制调节和跟踪问题中更复杂的实时应用提供机会。

### 1.1.8 本书大纲

我们总结本书的主要内容如下：

-   第 1 章介绍了非线性系统的 Lyapunov 稳定性分析，后续章节将用于分析反馈控制器的闭环性能。
-   第 2 章阐述了最优控制问题，并介绍了使用 HJB 方程表征最优反馈控制器的基本概念，其中 LQR 作为特例处理。重点是针对具有无限时域性能准则的渐近稳定任务的最优反馈控制器。
-   第 3 章讨论了作为解决连续最优控制问题的突出 RL 技术的 PI。讨论了针对线性和非线性系统、在已知或未知系统模型情况下的 PI 算法。以自包含的方式提供了收敛性证明和稳定性分析。
-   第 4 章介绍了针对连续控制学习动态模型的不同技术，涉及一组基函数，包括最小二乘法、递归最小二乘法、梯度下降法和用于参数更新的稀疏辨识技术。使用数值示例展示了比较结果。
-   第 5 章介绍了用于控制的结构化在线学习（SOL）框架，包括算法以及稳定性和最优性的局部分析。重点是调节问题。
-   第 6 章将 SOL 框架扩展到具有未知动力学的跟踪问题。给出了仿真结果以展示 SOL 方法的有效性。还展示了与替代 RL 方法进行比较的数值结果。
-   第 7 章提出了作为 SOL 方法进一步扩展的分段学习框架，其中我们限于线性基函数，同时允许以分段方式学习模型。相应地，通过基于混合整数二次规划（MIQP）的验证，利用 Lyapunov 分析提供了闭环稳定性保证。

• 第8章和第9章分别介绍了光伏（PV）系统和四旋翼系统的两个案例研究。第10章介绍了与SOL相关的基于Python的工具。

需要注意的是，第5至9章的部分内容此前已以波斯语发表于Farsi和Liu [2020, 2021]、Farsi等人 [2022]、Farsi和Liu [2022b, 2019]，并在获得引用出版商许可后收录于本书。

## I.2 文献综述

### I.2.1 强化学习

强化学习（RL）是一类广为人知的机器学习方法，其核心是通过与环境交互来学习完成特定任务。该任务通常由某种奖励机制定义。智能体需要在不同情境下采取行动，然后利用累积的奖励作为衡量标准，以改进其未来行动，目标是在一定时间内最大化累积奖励。因此，预期智能体的行动在长期会趋近最优行为。强化学习在模拟环境中取得了巨大成功。然而，其缺乏可解释性 [Dulac-Arnold et al., 2019] 和数据效率 [Duan et al., 2016]，使其作为可直接应用于现实世界问题的在线学习技术不太受青睐，除非存在一种方法能安全地将基于模拟学习的经验转移到现实世界。Dulac-Arnold等人 [2019] 讨论了强化学习技术实施中的主要挑战。该领域已有大量研究；相关工作列表可参见例如Sutton和Barto [2018]、Wiering和Van Otterlo [2012]、Kaelbling等人 [1996] 以及Arulkumaran等人 [2017]。强化学习在机器人学 [Kober et al., 2013]、多智能体系统 [Zhang et al., 2021; Da Silva and Costa, 2019; Hernandez-Leal et al., 2019]、电力系统 [Zhang et al., 2019; Yang et al., 2020]、自动驾驶 [Kiran et al., 2021] 和智能交通 [Haydari and Yilmaz, 2020] 以及医疗保健 [Yu et al., 2021] 等领域找到了多种有趣的应用。

### I.2.2 基于模型的强化学习

与学习中的无模型方法相比，基于模型的强化学习（MBRL）技术以更高的数据效率而闻名。直接的无模型方法通常需要海量数据和数小时的训练，即使对于简单应用也是如此 [Duan et al., 2016]，而基于模型的技术可以在有限次数的试验中展现出最优行为。这一特性，加上在改变学习目标和进行进一步安全分析方面的灵活性，使其更适合现实世界的实施，例如机器人学 [Polydoros and Nalpantidis, 2017]。在基于模型的方法中，拥有对转移系统的确定性或概率性描述，可以节省直接方法在单独处理状态-控制空间中任何点时所花费的大量精力。因此，当涉及连续控制而非离散动作的问题时，基于模型技术的作用变得更加重要 [Sutton, 1990; Atkeson and Santamaria, 1997; Powell, 2004]。

在Moerland等人 [2020] 中，作者对一些近期基于马尔可夫决策过程（MDPs）的MBRL方法进行了综述。通常，存在两种近似系统的方法：参数化和非参数化。参数化模型通常优于非参数化模型，因为参数数量与样本数量无关。因此，它们可以在需要大量样本的复杂系统上更高效地实现。另一方面，在非参数化方法中，给定样本的预测是通过将其与一组已存储的、代表模型的样本进行比较而获得的。因此，复杂性随数据集大小的增加而增加。在本书中，由于参数化模型的这一优势，我们专注于参数化技术。

### 1.2.3 最优控制

让我们具体考虑强化学习在控制系统中的实施。尽管强化学习技术不需要动力学模型来解决问题，但它们实际上旨在为最优控制问题找到解决方案。该问题已被控制界广泛研究。对于线性系统，LQR问题已通过Riccati方程 [Kalman, 1960] 得到令人满意的解决，该方程也确保了无限时域问题的系统稳定性。然而，对于非线性系统，获得这样的解并非易事，需要我们解析或数值求解HJB方程，这是一项具有挑战性的任务，尤其是在我们没有系统模型知识的情况下。

模型预测控制（MPC）[Camacho and Alba, 2013; Garcia et al., 1989; Qin and Badgwell, 2003; Grüne and Pannek, 2017; Garcia et al., 1989; Mayne and Michalska, 1988; Morari and Lee, 1999] 常被用作一种最优控制技术，它本质上是基于模型的。此外，它仅在有限的预测时域内处理控制问题。因此，以及问题未以闭环形式考虑的事实，稳定性分析难以建立。出于同样的原因，与可以高效实施的反馈控制规则相比，在线计算复杂性相当高。

前向传播Riccati方程（FPRE）[Weiss et al., 2012; Prach et al., 2015] 是为解决LQR问题而提出的技术之一。通常，微分Riccati方程（DRE）是从最终条件向后求解的。在类似的技术中，可以用某个初始条件向前时间求解。Prach等人 [2015] 给出了这两种方案的比较。采用前向积分方法使其适合解决时变系统 [Weiss et al., 2012; Chen and Kao, 1997] 或强化学习环境 [Lewis et al., 2012] 中的问题，因为不需要未来的动力学，而向后技术则需要从最终条件了解未来的动力学。FPRE已被证明是寻找线性系统次优解的有效技术，而对于非线性系统，假设是系统沿其轨迹线性化。

状态依赖Riccati方程（SDRE）[Çimen, 2008; Erdem and Alleyne, 2004; Cloutier, 1997] 是文献中可用于解决非线性系统最优控制问题的另一种技术。该技术依赖于任何非线性系统都可以写成具有状态依赖矩阵的线性系统形式这一事实。然而，这种转换不是唯一的。因此，预期会得到一个次优解。与MPC类似，它不产生反馈控制规则，因为每个状态下的控制是通过求解依赖于系统轨迹的DRE来计算的。

### 1.2.4 动态规划

文献中还可以找到其他基于模型的方法，主要归类于强化学习的两个组别：值函数方法和策略搜索方法。在基于值函数的方法中，也称为近似/自适应DP技术 [Wang et al., 2009; Lewis and Vrabie, 2009; Balakrishnan et al., 2008]，使用值函数来构建策略。另一方面，策略搜索方法直接改进策略以实现最优性。自适应DP在汽车控制、飞行控制、电力控制等领域找到了不同的应用 [Prokhorov, 2008; Ferrari-Trecate et al., 2003; Prokhorov et al., 1995; Murray et al., 2002; Yu et al., 2014; Han and Balakrishnan, 2002; Lendaris et al., 2000; Liu and Balakrishnan, 2000; Ferrari-Trecate et al., 2003]。近期技术的综述可参见Kalyanakrishnan和Stone [2009]、Busoniu等人 [2017]、Recht [2019]、Polydoros和Nalpantidis [2017] 以及Kamalapurkar等人 [2018]。Q-learning方法使用时序差分（TD）学习一个动作相关的函数以获得最优策略。这本质上是一种离散方法。该技术存在连续扩展，例如 [Millán et al., 2002; Gaskett et al., 1999; Ryu et al., 2019; Wei et al., 2018]。然而，为了高效实施，状态和动作空间应该是有限的，这对于连续问题来说限制很大。

自适应控制器 [Åström and Wittenmark, 2013] 作为一类著名的控制技术，在方法论上可能与强化学习相似，但在问题表述和目标上存在实质性差异。自适应技术以及强化学习，都学习利用实时收集的数据来调节未知系统。事实上，一种强化学习技术可以被视为一种收敛到最优控制的自适应技术 [Lewis and Vrabie, 2009]。然而，与强化学习和最优控制器相反，自适应控制器通常不旨在相对于用户指定的成本函数实现最优。因此，我们将不与此类方法进行直接比较。

强化学习中的值方法通常需要求解著名的HJB方程。然而，求解此类方程的常用技术受到维数灾难的困扰。因此，在近似DP技术中，使用参数化或非参数化模型来近似解。在Lewis和Vrabie [2009] 中，回顾了一些相关方法，这些方法本质上遵循执行者-评论家结构 [Barto et al., 1983]，例如VI和PI算法。

在这些方法中，通过探索状态空间获得的贝尔曼误差，用于在梯度下降或最小二乘循环中改进估计的参数，该循环需要持续激励（PE）条件。由于获得的贝尔曼误差仅沿系统轨迹有效，因此需要在状态空间中进行充分探索以有效估计参数。在Kamalapurkar等人 [2018] 中，作者回顾了为提高探索中数据效率而采用的不同策略。在Vamvoudakis等人 [2012] 和Modares等人 [2014] 中，向控制中添加了探测信号以增强策略的探索特性。在另一种方法 [Modares等人, 2014] 中，记录的探索数据被用作经验回放以提高数据效率。相应地，从辨识获得的模型用于通过在离线例程中进行模拟来获取更多经验，从而减少访问状态空间中任何点的需求。

作为一种替代方法，考虑一个具有已知输入耦合函数的非线性控制仿射系统，Kamalapurkar等人 [2016b] 的工作使用参数化模型来近似值函数。然后，他们采用最小二乘最小化技术根据

### 1.2.5 分段学习

存在多种技术可以有效地将分段模型拟合到数据，例如参见 Toriello 和 Vielma [2012]、Breschi 等人 [2016]、Ferrari-Trecate 等人 [2003]、Amaldi 等人 [2016]、Rebennack 和 Krasko [2020] 以及 Du 等人 [2021]。在 Ferrari-Trecate 等人 [2003] 中，提出了一种通过分段仿射模型识别离散时间混合系统的技术。该算法结合了聚类、线性识别和模式识别方法，以识别仿射子系统及其适用的分区。事实上，全局拟合分段仿射模型的问题被认为在计算上代价高昂。在 Lauer [2015] 中，讨论了全局最优性可以在数据数量上以多项式复杂度达到，而相对于数据维度则是指数级的。在这方面，Breschi 等人 [2016] 的工作提出了一种高效的两步技术：首先，递归聚类回归向量并估计模型参数；其次，计算多面体分区。一些技术的综述可以在 Gambella 等人 [2021] 和 Garulli 等人 [2012] 中找到。

分段仿射（PWA）系统的灵活性使其适用于控制领域的不同方法。因此，分段系统的控制问题在文献中得到了广泛研究；例如参见 Marcucci 和 Tedrake [2019]、Zou 和 Li [2007]、Rodrigues 和 Boyd [2005]、Baotic [2005]、Strijbosch 等人 [2020]、Christophersen 等人 [2005] 以及 Rodrigues 和 How [2003]。此外，PWA 系统有多种应用，包括机器人学 [Andrikopoulos 等人, 2013; Marcucci 等人, 2017]、汽车控制 [Borrelli 等人, 2006; Sun 等人, 2019] 和电力电子 [Geyer 等人, 2008; Vlad 等人, 2012]。在 Zou 和 Li [2007] 中，鲁棒 MPC 策略被扩展到具有多面体不确定性的 PWA 系统，其中为不确定性多面体的不同顶点在不同分区中使用了多个 PWA 二次 Lyapunov 函数。在 Marcucci 和 Tedrake [2019] 的另一项工作中，混合 MPC 被表述为混合整数规划，以解决 PWA 系统的最优控制问题。然而，这些技术仅以开环形式可用，这降低了它们在实时控制中的适用性。

另一方面，深度神经网络（DNN）为闭环控制提供了一种高效的技术。然而，基于 DNN 的控制的一个缺点是稳定性分析的困难。当考虑 PWA 时，这变得更加具有挑战性。Chen 等人 [2020] 的工作提出了一种样本高效的技术，用于为通过 DNN 闭环控制的 PWA 系统综合 Lyapunov 函数。在这种方法中，首先使用解析中心割平面法（ACCPM）[Goffin 和 Vial, 1993; Nesterov, 1995; Boyd 和 Vandenberghe, 2004] 来搜索 Lyapunov 函数。然后，使用 MIQP 在闭环系统上验证该 Lyapunov 函数候选。这种方法依赖于我们对系统精确模型的了解。因此，它不能直接应用于具有不确定性的已识别 PWA 系统。

### 1.2.6 跟踪控制

对于基于学习的跟踪问题，文献中可以找到几种技术，除了 Modares 和 Lewis [2014]、Modares 等人 [2015]、Zhu 等人 [2016]、Yang 等人 [2016] 和 Luo 等人 [2016] 综述的技术的一些扩展。Modares 和 Lewis [2014] 开发了一种基于 PI 算法的线性系统积分 RL 技术，从一个可接受的初始控制器开始。研究表明，最优跟踪控制器收敛到线性二次跟踪（LQT）控制器，且系统部分未知。在 Modares 等人 [2015] 中，采用了一种离策略方法，使用三个神经网络以 actor-critic-disturbance 配置来学习未知非线性系统的 $H_{\infty}$-跟踪控制器。Zhu 等人 [2016] 使用跟踪误差和参考信号构建了一个增广系统。采用神经网络，以 actor-critic 结构来近似值函数并学习最优策略。在另一种基于神经网络的方法 [Yang 等人, 2016] 中，使用单个网络来近似值函数，其中假设了不确定动力学的类别。除了上述方法，文献中还存在其他类似的方法。然而，RL 在跟踪控制中的应用不仅限于基于模型的技术。例如，Luo 等人 [2016] 提出了一种仅使用评论家的 Q 学习方法用于跟踪问题，该方法不需要求解 HJB 方程。

### 1.2.7 应用

如前所述，MBRL 以及最优控制在现实世界问题中有不同的应用 [Prokhorov, 2008; Ferrari-Trecate 等人, 2003; Prokhorov 等人, 1995; Murray 等人, 2002; Yu 等人, 2014; Han 和 Balakrishnan, 2002; Lendaris 等人, 2000; Liu 和 Balakrishnan, 2000; Ferrari-Trecate 等人, 2003]。因此，我们将在后面分别在第 9 章和第 8 章提供每个应用的详细文献综述，包括四旋翼飞行器和太阳能光伏系统。

## 参考文献

- Edoardo Amaldi, Stefano Coniglio, and Leonardo Taccari. Discrete optimization methods to fit piecewise affine models to data points. *Computers & Operations Research*, 75:214–230, 2016.
- George Andrikopoulos, George Nikolakopoulos, Ioannis Arvanitakis, and Stamatis Manesis. Piecewise affine modeling and constrained optimal control for a pneumatic artificial muscle. *IEEE Transactions on Industrial Electronics*, 61(2):904–916, 2013.
- Kai Arulkumaran, Marc Peter Deisenroth, Miles Brundage, and Anil Anthony Bharath. Deep reinforcement learning: A brief survey. *IEEE Signal Processing Magazine*, 34(6):26–38, 2017.
- Karl J. Åström and Björn Wittenmark. *Adaptive Control*. Courier Corporation, 2013.
- Christopher G. Atkeson and Juan Carlos Santamaria. A comparison of direct and model-based reinforcement learning. In *Proceedings of the International Conference on Robotics and Automation*, volume 4, pages 3557–3564. IEEE, 1997.
- S. N. Balakrishnan, Jie Ding, and Frank L. Lewis. Issues on stability of ADP feedback controllers for dynamical systems. *IEEE Transactions on Systems, Man, and Cybernetics, Part B (Cybernetics)*, 38(4):913–917, 2008.
- Mato Baotic. Optimal Control of Piecewise Affine Systems: A Multi-parametric Approach. PhD thesis, ETH Zurich, 2005.
- Andrew G. Barto, Richard S. Sutton, and Charles W. Anderson. Neuronlike adaptive elements that can solve difficult learning control problems. *IEEE Transactions on Systems, Man, and Cybernetics*, SMC-13(5):834–846, 1983.
- Richard E. Bellman and Stuart E. Dreyfus. *Applied Dynamic Programming*. Princeton University Press, 1962.
- Dimitri P. Bertsekas. Value and policy iterations in optimal control and adaptive dynamic programming. *IEEE Transactions on Neural Networks and Learning Systems*, 28(3):500–509, 2017.
- Francesco Borrelli, Alberto Bemporad, Michael Fodor, and Davor Hrovat. An MPC/hybrid system approach to traction control. *IEEE Transactions on Control Systems Technology*, 14(3):541–552, 2006.
- Stephen Boyd and Lieven Vandenberghe. *Convex Optimization*. Cambridge University Press, 2004.
- Valentina Breschi, Dario Piga, and Alberto Bemporad. Piecewise affine regression via recursive multiple least squares and multicategory discrimination. *Automatica*, 73:155–162, 2016.
- Lucian Busoniu, Robert Babuska, Bart De Schutter, and Damien Ernst. *Reinforcement Learning and Dynamic Programming Using Function Approximators*. CRC Press, 2017.
- Eduardo F. Camacho and Carlos Bordons Alba. *Model Predictive Control*. Springer, 2013.
- Min-Shin Chen and Chung-yao Kao. Control of linear time-varying systems using forward Riccati equation. *Journal of Dynamic Systems, Measurement, and Control*, 119(3):536–540, 1997.
- Shaoru Chen, Mahyar Fazlyab, Manfred Morari, George J. Pappas, and Victor M. Preciado. Learning Lyapunov functions for piecewise affine systems with neural network controllers. *arXiv preprint arXiv:2008.06546*, 2020.
- Frank J. Christophersen, Mato Baotić, and Manfred Morari. Optimal control of piecewise affine systems: A dynamic programming approach. In *Control and Observer Design for Nonlinear Finite and Infinite Dimensional Systems*, pages 183–198. Springer, 2005.
- Tayfun Çimen. State-dependent Riccati equation (SDRE) control: A survey. *IFAC Proceedings Volumes*, 41(2):3761–3775, 2008.
- James R. Cloutier. State-dependent Riccati equation techniques: An overview. In *Proceedings of the American Control Conference*, volume 2, pages 932–936. IEEE, 1997.

## 参考文献

Felipe Leno Da Silva 和 Anna Helena Reali Costa. 多智能体强化学习系统的迁移学习综述. *Journal of Artificial Intelligence Research*, 64:645–703, 2019.

Yingwei Du, Fangzhou Liu, Jianbin Qiu, 和 Martin Buss. 使用积分并发学习进行分段仿射系统的在线辨识. *IEEE Transactions on Circuits and Systems I: Regular Papers*, 68(10):4324–4336, 2021.

Yan Duan, Xi Chen, Rein Houthooft, John Schulman, 和 Pieter Abbeel. 连续控制的深度强化学习基准测试. In *International Conference on Machine Learning*, pages 1329–1338, 2016.

Gabriel Dulac-Arnold, Daniel Mankowitz, 和 Todd Hester. 现实世界强化学习的挑战. *arXiv preprint arXiv:1904.12901*, 2019.

Evrin B. Erdem 和 Andrew G. Alleyne. 通过状态依赖黎卡提方程设计一类非线性控制器. *IEEE Transactions on Control Systems Technology*, 12(1):133–137, 2004.

Giancarlo Ferrari-Trecate, Marco Muselli, Diego Liberati, 和 Manfred Morari. 用于辨识分段仿射系统的聚类技术. *Automatica*, 39(2):205–217, 2003.

Claudio Gambella, Bissan Ghaddar, 和 Joe Naoum-Sawaya. 机器学习的优化问题：综述. *European Journal of Operational Research*, 290(3):807–828, 2021.

Carlos E. Garcia, David M. Prett, 和 Manfred Morari. 模型预测控制：理论与实践——综述. *Automatica*, 25(3):335–348, 1989.

Andrea Garulli, Simone Paoletti, 和 Antonio Vicino. 切换与分段仿射系统辨识综述. *IFAC Proceedings Volumes*, 45(16):344–355, 2012.

Chris Gaskett, David Wettergreen, 和 Alexander Zelinsky. 连续状态与动作空间中的Q学习. In *Proceedings of the Australasian Joint Conference on Artificial Intelligence*, pages 417–428. Springer, 1999.

Tobias Geyer, Georgios Papafotiou, 和 Manfred Morari. 降压DC-DC变换器的混合模型预测控制. *IEEE Transactions on Control Systems Technology*, 16(6):1112–1124, 2008.

Jean-Louis Goffin 和 Jean-Philippe Vial. 关于使用投影算法计算加权解析中心与对偶椭球. *Mathematical Programming*, 60(1):81–92, 1993.

Lars Grüne 和 Jürgen Pannek. 非线性模型预测控制. In *Nonlinear Model Predictive Control*, pages 45–69. Springer, 2017.

Dongchen Han 和 S. N. Balakrishnan. 基于自适应评价神经网络的状态约束敏捷导弹控制. *IEEE Transactions on Control Systems Technology*, 10(4):481–489, 2002.

Ammar Haydari 和 Yasin Yilmaz. 智能交通系统的深度强化学习：综述. *IEEE Transactions on Intelligent Transportation Systems*, 2020.

Pablo Hernandez-Leal, Bilal Kartal, 和 Matthew E. Taylor. 多智能体深度强化学习综述与评析. *Autonomous Agents and Multi-Agent Systems*, 33(6):750–797, 2019.

Yu Jiang 和 Zhong-Ping Jiang. 具有完全未知动力学的连续时间线性系统的计算自适应最优控制. *Automatica*, 48(10):2699–2704, 2012.

Yu Jiang 和 Zhong-Ping Jiang. 鲁棒自适应动态规划与非线性系统的反馈镇定. *IEEE Transactions on Neural Networks and Learning Systems*, 25(5):882–893, 2014.

Yu Jiang 和 Zhong-Ping Jiang. *Robust Adaptive Dynamic Programming*. John Wiley & Sons, 2017.

Leslie Pack Kaelbling, Michael L. Littman, 和 Andrew W. Moore. 强化学习：综述. *Journal of Artificial Intelligence Research*, 4:237–285, 1996.

Rudolf E. Kalman. 对最优控制理论的贡献. *Boletin de la Sociedad Matematica Mexicana*, 5(2):102–119, 1960.

Shivaram Kalyanakrishnan 和 Peter Stone. 基于值函数与策略搜索的强化学习实证分析. In *Proceedings of the 8th International Conference on Autonomous Agents and Multiagent Systems - Volume 2*, pages 749–756, 2009.

Rushikesh Kamalapurkar, Joel A. Rosenfeld, 和 Warren E. Dixon. 高效的基于模型的近似在线最优控制强化学习. *Automatica*, 74:247–258, 2016a.

Rushikesh Kamalapurkar, Patrick Walters, 和 Warren E. Dixon. 用于近似最优调节的基于模型的强化学习. *Automatica*, 64(C):94–104, 2016b.

Rushikesh Kamalapurkar, Patrick Walters, Joel Rosenfeld, 和 Warren Dixon. *Reinforcement Learning for Optimal Feedback Control*. Springer, 2018.

B. Ravi Kiran, Ibrahim Sobh, Victor Talpaert, Patrick Mannion, Ahmad A. Al Sallab, Senthil Yogamani, 和 Patrick Pérez. 自动驾驶的深度强化学习：综述. *IEEE Transactions on Intelligent Transportation Systems*, 2021.

Jens Kober, J. Andrew Bagnell, 和 Jan Peters. 机器人领域的强化学习：综述. *The International Journal of Robotics Research*, 32(11):1238–1274, 2013.

Fabien Lauer. 分段仿射系统辨识的复杂性. *Automatica*, 62:148–153, 2015.

George G. Lendaris, Larry Schultz, 和 Thaddeus Shannon. 用于两轴车辆智能转向与速度控制的自适应评价设计. In *Proceedings of the IEEE-INNS-ENNS International Joint Conference on Neural Networks. IJCNN 2000. Neural Computing: New Challenges and Perspectives for the New Millennium*, volume 3, pages 73–78. IEEE, 2000.

Frank L. Lewis 和 Draguna Vrabie. 反馈控制的强化学习与自适应动态规划. *IEEE Circuits and Systems Magazine*, 9(3):32–50, 2009.

Frank L. Lewis, Draguna Vrabie, 和 Kyriakos G. Vamvoudakis. 强化学习与反馈控制：使用自然决策方法设计最优自适应控制器. *IEEE Control Systems Magazine*, 32(6):76–105, 2012.

Xin Liu 和 S. N. Balakrishnan. 基于自适应评价的最优控制收敛性分析. In *Proceedings of the American Control Conference*, volume 3, pages 1929–1933. IEEE, 2000.

Biao Luo, Derong Liu, Tingwen Huang, 和 Ding Wang. 仅通过评价器的Q学习实现无模型最优跟踪控制. *IEEE Transactions on Neural Networks and Learning Systems*, 27(10):2134–2144, 2016.

Tobia Marcucci 和 Russ Tedrake. 分段仿射系统最优控制的混合整数规划. In *Proceedings of the ACM International Conference on Hybrid Systems: Computation and Control*, pages 230–239, 2019.

Tobia Marcucci, Robin Deits, Marco Gabiccini, Antonio Bicchi, 和 Russ Tedrake. 复杂环境中多接触推恢复的近似混合模型预测控制. In *Proceedings of the IEEE-RAS 17th International Conference on Humanoid Robotics*, pages 31–38. IEEE, 2017.

David Q. Mayne 和 Hannah Michalska. 非线性系统的滚动时域控制. In *Proceedings of the IEEE Conference on Decision and Control*, pages 464–465. IEEE, 1988.

José Del R. Millán, Daniele Posenato, 和 Eric Dedieu. 连续动作Q学习. *Machine Learning*, 49(2):247–265, 2002.

Hamidreza Modares 和 Frank L. Lewis. 使用强化学习对部分未知连续时间系统进行线性二次跟踪控制. *IEEE Transactions on Automatic Control*, 59(11):3051–3056, 2014.

Hamidreza Modares, Frank L. Lewis, 和 Mohammad-Bagher Naghibi-Sistani. 用于部分未知约束输入连续时间系统自适应最优控制的积分强化学习与经验回放. *Automatica*, 50(1):193–202, 2014.

Hamidreza Modares, Frank L. Lewis, 和 Zhong-Ping Jiang. 通过离策略强化学习实现完全未知连续时间系统的$H_\infty$跟踪控制. *IEEE Transactions on Neural Networks and Learning Systems*, 26(10):2550–2562, 2015.

Thomas M. Moerland, Joost Broekens, 和 Catharina M. Jonker. 基于模型的强化学习：综述. *arXiv preprint arXiv:2006.16712*, 2020.

Manfred Morari 和 Jay H. Lee. 模型预测控制：过去、现在与未来. *Computers and Chemical Engineering*, 23(4–5):667–682, 1999.

John J. Murray, Chadwick J. Cox, George G. Lendaris, 和 Richard Saeks. 自适应动态规划. *IEEE Transactions on Systems, Man, and Cybernetics, Part C (Applications and Reviews)*, 32(2):140–153, 2002.

Yu Nesterov. 基于解析障碍函数的某些割平面法的复杂性估计. *Mathematical Programming*, 69(1):149–176, 1995.

Athanasios S. Polydoros 和 Lazaros Nalpantidis. 基于模型的强化学习综述：在机器人领域的应用. *Journal of Intelligent and Robotic Systems*, 86(2):153–173, 2017.

Lev Semenovich Pontryagin. *Mathematical Theory of Optimal Processes*. CRC Press, 1987.

Warren Buckler Powell. *Handbook of Learning and Approximate Dynamic Programming*, volume 2. John Wiley & Sons, 2004.

Anna Prach, Ozan Tekinalp, 和 Dennis S. Bernstein. 通过微分黎卡提方程前向传播实现无限时域线性二次控制. *IEEE Control Systems Magazine*, 35(2):78–93, 2015.

Danil Prokhorov. 汽车应用中的神经网络. In *Computational Intelligence in Automotive Applications*, pages 101–123. Springer, 2008.

Danil V. Prokhorov, Roberto A. Santiago, 和 Donald C. Wunsch II. 自适应评价设计：神经控制案例研究. *Neural Networks*, 8(9):1367–1372, 1995.

S. Joe Qin 和 Thomas A. Badgwell. 工业模型预测控制技术综述. *Control Engineering Practice*, 11(7):733–764, 2003.

Steffen Rebennack 和 Vitaliy Krasko. 通过混合整数线性规划进行分段线性函数拟合. *INFORMS Journal on Computing*, 32(2):507–530, 2020.

Benjamin Recht. 强化学习之旅：来自连续控制的视角. *Annual Review of Control, Robotics, and Autonomous Systems*, 2:253–279, 2019.

Luis Rodrigues 和 Stephen Boyd. 使用凸优化实现分段仿射平板系统的分段仿射状态反馈. *Systems & Control Letters*, 54(9):835–853, 2005.

Luis Rodrigues 和 Jonathan P. How. 分段仿射系统的基于观测器的控制. *International Journal of Control*, 76(5):459–477, 2003.

Moonkyung Ryu, Yinlam Chow, Ross Anderson, Christian Tjandraatmadja, 和 Craig Boutilier. CAQL：连续动作Q学习. In *Proceedings of the International Conference on Learning Representations*, 2019.

Nard Strijbosch, Isaac Spiegel, Kira Barton, 和 Tom Oomen. 分段仿射系统的单调收敛迭代学习控制. *IFAC-PapersOnLine*, 53(2):1474–1479, 2020.

# 1 非线性系统分析

本章将对非线性动力系统的分析进行基本的数学介绍，重点讨论李雅普诺夫稳定性分析。

稳定性分析被认为是动力系统研究中的主要挑战之一。系统对扰动的响应可以反映其稳定性质量。考虑系统在平衡点附近的行为，可以预期在扰动下系统轨迹会出现不同的情况。因此，产生了不同的稳定性概念。在这方面，李雅普诺夫分析为分析非线性动力系统的稳定性提供了一个高效的框架。此外，它还有助于设计反馈控制器以及分析闭环系统。本章我们将简要回顾一些稳定性的基本概念，并以自包含的方式讨论几个著名的李雅普诺夫稳定性定理。详细的讨论可参考 Haddad 和 Chellaboina [2011] 以及 Khalil [2002]。

### 1.1 符号说明

我们介绍本书中将使用的一组最小数学符号。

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

### 1.2 非线性动力系统

我们考虑如下形式的非线性动力系统

$$\dot{x}(t) = f(t, x(t), w(t)), \quad x(t_0) = x_0, \tag{1.1}$$

其中 $x(t) \in \mathbb{R}^n$ 是系统状态，$w(t) \in W \subseteq \mathbb{R}^p$ 是扰动信号，$t_0 \in \mathbb{R}_{\geq 0}$ 是初始时间，$x_0$ 是初始状态。设 $D \subseteq \mathbb{R}^n$ 是一个开集，$J \subseteq \mathbb{R}$ 是一个开区间。我们假设 $f : J \times D \times W \to \mathbb{R}^n$ 满足基本的正则性条件，使得对于任意 $(t_0, x_0) \in J \times D$ 和任意“行为良好”的输入信号 $w : J \to W$，存在某个包含 $t_0$ 的区间 $J_0 \subseteq J$ 和一个唯一的局部解 $x : J_0 \to \mathbb{R}^n$，使得对于所有 $t \in J_0$，(1.1) 成立。

#### 1.2.1 关于解的存在性、唯一性和延拓性的注记

**注记 1.1** *(基本正则性假设)* $f$ 对 $t$ 的依赖有时源于从另一个函数 $F(x, u, w)$ 获得 $f$，其中 $u$ 是控制输入，$w$ 是扰动输入。对于输入信号（无论是控制信号还是扰动信号），通常假设它们是分段连续的。在这种设定下，我们假设 $f(t, x, w)$ 关于 $t$ 分段连续，关于 $x$ 和 $w$ 连续，以确保对于给定的分段连续输入 $w(\cdot)$，存在局部解。这被称为*皮亚诺存在定理*。如果我们进一步假设 $f$ 关于 $x$ 是局部利普希茨连续的，即对于每个有界集 $K \subseteq J \times D \times W$，存在常数 $L$，使得

$$\|f(t, x, w) - f(t, y, w)\| \le L \|x - y\|, \quad \forall (t, x, w), (t, y, w) \in K,$$

那么 (1.1) 的每个解也是唯一的。在利普希茨连续性假设下的存在性和唯一性通常被称为*皮卡存在定理*。

在更一般的情况下，我们有时需要考虑仅关于 $t$ 可测的输入信号。如果我们允许输入信号是可测函数，那么我们需要放宽对 $f$ 关于 $t$ 可测的条件，并允许 $w(\cdot)$ 是局部本质有界的，即一个可测函数，它“几乎”等于一个在每个点的邻域内有界的函数。这里的“几乎”是指几乎处处，即除了一个零测集之外。*卡拉西奥多里存在定理*处理了这种设定下解的存在性和唯一性。

**注记 1.2** *(解的延拓)* (1.1) 的一个局部解可以延拓到其*最大存在区间* $J^* \subseteq J$。可以证明这个区间相对于 $J$ 是开的。考虑 $J = \mathbb{R}$ 和 $D = \mathbb{R}^n$ 的特殊情况。那么最大存在区间是 $\mathbb{R}$，除非解在有限时间内*爆炸*，即当时间趋近于存在区间的边界时，解变得无界。定义在 $\mathbb{R}$ 上的解称为*全局解*。如果一个解定义在 $[t_0, \infty)$ 上，我们称它是*前向完备的*。类似地，如果它定义在 $(-\infty, t_0]$ 上，我们称它是*后向完备的*。因此，证明解的全局存在性和完备性的一个常用方法是证明解在有界区间上保持有界。

关于带输入的常微分方程（ODE）非线性系统基本理论的精确数学处理，我们参考 Sontag [2013] 的附录（另见 [Haddad and Chellaboina, 2011; Khalil, 2002, 2015]）。

### 1.3 稳定性的李雅普诺夫分析

稳定性是系统与控制中的一个核心概念。我们针对 (1.1) 的解相对于一个紧不变集定义稳定性如下。

**定义 1.1** 一个集合 $A \subseteq \mathbb{R}^n$ 被称为系统 (1.1) 的**（前向）不变集**，如果它是非空的，并且对于任何 $x_0 \in A$，所有从 $x(t_0) = x_0$ 出发的 (1.1) 的解在所有 $t \ge t_0$ 时都保持在 $A$ 中。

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

定义 1.2 设 $A \subseteq \mathbb{R}^n$ 是系统 (1.1) 的一个紧致不变集。如果以下两个条件成立，则称 $A$ 对于系统 (1.1) 是**一致渐近稳定的 (UAS)**：

1.  （一致稳定性）对于每个 $\epsilon > 0$，存在 $\delta = \delta(\epsilon) > 0$，使得如果 $\|x_0\|_A \le \delta$，那么对于所有 $t \ge t_0$，都有 $\|x(t)\|_A \le \epsilon$，其中 $x(t)$ 是从 $x(t_0) = x_0$ 出发的系统 (1.1) 的任意解。
2.  （一致吸引性）存在某个 $\rho > 0$，使得对于任意 $\eta > 0$，存在某个 $T = T(\rho, \eta) \ge 0$，使得只要 $\|x_0\|_A \le \rho$ 且 $t \ge t_0 + T$，就有 $\|x(t)\|_A \le \eta$，其中 $x(t)$ 是从 $x(t_0) = x_0$ 出发的系统 (1.1) 的任意解。

如果上述条件对于满足 $\lim_{\epsilon \to \infty} \delta(\epsilon) = \infty$ 的 $\delta$ 选择以及任意 $\rho > 0$ 都成立，则称 $A$ 对于系统 (1.1) 是**全局一致渐近稳定的 (GUAS)**。

我们还引入渐近稳定性的一个特例如下。

定义 1.3 设 $A \subseteq \mathbb{R}^n$ 是系统 (1.1) 的一个紧致不变集。如果存在正常数 $\rho$、$k$ 和 $c$，使得对于所有满足 $\|x_0\|_A \le \rho$ 的解，不等式

$$\|x(t)\|_A \le k\|x_0\|_A e^{-c(t-t_0)}, \quad \forall t \ge t_0, \forall \|x_0\|_A \le \rho,$$

成立，则称 $A$ 对于系统 (1.1) 是**一致指数稳定的 (UES)**。如果上述不等式对于所有 $x_0 \in \mathbb{R}^n$ 都成立，则称其为**全局一致指数稳定的 (GUES)**。

注 1.3 注意，当 $A = \{0\}$ 且 $x = 0$ 是系统 (1.1) 的一个平衡点时，即对于所有 $t \ge 0$ 和 $w \in W$，有 $f(t, 0, w) = 0$，上述稳定性概念就简化为平衡点的相应稳定性概念。

我们给出关于系统 (1.1) 相对于一个紧致不变集的稳定性分析的标准 Lyapunov 定理。

定义 1.4 设 $D \subseteq \mathbb{R}^n$ 是一个开集，$A$ 是包含在 $D$ 中的一个紧致集。如果对于所有 $x \in A$，有 $V(x) = 0$，并且对于所有 $x \in D \setminus A$，有 $V(x) > 0$，则称函数 $V : D \to \mathbb{R}$ 是**关于 $A$ 正定的**。类似地，如果 $-V$ 是关于 $A$ 正定的，则称函数 $V : D \to \mathbb{R}$ 是关于 $A$ 负定的。

定义 1.5 如果当 $\|x\| \to \infty$ 时，$W(x) \to \infty$，则称函数 $W : \mathbb{R}^n \to \mathbb{R}$ 是**径向无界的**。

定理 1.1 (**稳定性 Lyapunov 定理**) 设 $A$ 是系统 (1.1) 的一个紧致不变集。设 $D \subseteq \mathbb{R}^n$ 是一个包含 $A$ 的开集，$V : [0, \infty) \times D \to \mathbb{R}$ 是一个连续可微函数。假设存在定义在 $D$ 上且关于 $A$ 正定的连续函数 $W_i$ ($i = 1, 2, 3$)，使得

$$W_1(x) \leq V(t, x) \leq W_2(x), \quad \forall x \in D, \quad \forall t \geq 0, \tag{1.2}$$

以及

$$\frac{dV}{dt} + \frac{dV}{dx} f(t, x, w) \leq -W_3(x), \quad \forall x \in D \setminus A, \quad \forall t \geq 0, \quad \forall w \in W. \tag{1.3}$$

那么 $A$ 对于系统 (1.1) 是 UAS 的。如果上述条件对于 $D = \mathbb{R}^n$ 成立且 $W_1$ 是径向无界的，那么 $A$ 对于系统 (1.1) 是 GUAS 的。

**证明：** (**一致稳定性**) 固定任意 $\epsilon > 0$。不失一般性，假设 $\epsilon$ 足够小，使得 $B_\epsilon(A) \subseteq D$。令 $c < \min_{\{x: \|x\|_A = \epsilon\}} W_1(x)$。那么集合

$$W_1^c := \{x \in B_\epsilon(A) : W_1(x) \leq c\}$$

包含在 $B_\epsilon(A)$ 的内部。定义

$$W_2^c := \{x \in B_\epsilon(A) : W_2(x) \leq c\}.$$

那么 $W_2^c \subseteq W_1^c$。选取 $\delta \in (0, \epsilon)$ 使得 $B_\delta(A) \subseteq W_2^c$。这总是可能的，因为 $W_2(x)$ 在 $D$ 上连续且对于所有 $x \in A$，$W_2(x) = 0$。因此，对于足够小的 $\delta > 0$，对于所有 $x \in B_\delta(A)$，有 $W_2(x) \leq c$，这意味着 $B_\delta(A) \subseteq W_2^c$。我们声称，从任意初始状态 $x_0 \in B_\delta(A)$ 和任意初始时间 $t_0 \geq 0$ 出发的系统 (1.1) 的解，对于所有 $t \geq t_0$ 将保持在 $W_1^c \subseteq B_\epsilon(A)$ 中。这将意味着一致稳定性。

选取任意 $x_0 \in B_\delta(A) \subseteq W_2^c$。令 $x(t)$ 是满足 $x(t_0) = x_0$ 的系统 (1.1) 的任意解。那么

$$V(t_0, x(t_0)) = V(t_0, x_0) \leq W_2(x_0) \leq c.$$

我们有

$$\frac{dV(t, x(t))}{dt} = \frac{\partial V}{\partial t} + \frac{dV}{dx} f(t, x(t), w(t)) \leq -W_3(x(t)) \leq 0 \tag{1.4}$$

对于所有 $t \geq t_0$，只要 $x(t)$ 保持在 $D$ 中。为了逃离 $B_\epsilon(A)$，解需要穿过 $B_\epsilon(A)$ 的边界，在该边界上 $W_1(x) > c$。这意味着对于某个 $t$，有 $V(t, x(t)) \geq W_1(x(t)) > c$。这是不可能的，因为 (1.4) 意味着对于 $x(t) \in D$，$V(t, x(t))$ 是非增的。

**(一致吸引性)** 从一致稳定性的证明中，我们已经证明，对于每个满足 $B_\epsilon(A) \subseteq D$ 的 $\epsilon > 0$，存在某个 $\delta > 0$，使得从 $B_\delta(A)$ 出发的系统 (1.1) 的解对于所有 $t \geq t_0$ 将保持在 $B_\epsilon(A)$ 中。我们固定一些 $\epsilon$ 和 $\delta$ 的选择用于以下论证。令 $\rho = \delta$。固定任意 $\eta \in (0, \epsilon)$（不失一般性）。我们证明存在 $T = T(\eta)$，使得从 $B_{\delta}(A)$ 出发的任何解 $x(t)$ 将在某个有限时间 $T$ 内到达并保持在 $B_{\eta}(A)$ 中。再次利用一致稳定性的论证，存在某个 $\delta' = \delta'(\eta) > 0$，使得从 $B_{\delta'}(A)$ 出发的系统 (1.1) 的解将在所有未来时间保持在 $B_{\eta}(A)$ 中。因此，我们只需要证明从 $B_{\delta}(A)$ 出发的解将在某个有限时间 $T$ 内到达 $B_{\delta'}(A)$。

令 $\lambda = \min_{\{x: \delta' \leq \|x\|_A \leq \varepsilon\}} W_3(x) > 0$。令 $c = \max_{x \in B_{\varepsilon}(A)} W_2(x)$。选择 $T > \frac{c}{\lambda}$。令 $x(t)$ 是从 $x(t_0) = x_0 \in B_{\rho}(A)$ 出发的系统 (1.1) 的任意解。不失一般性，假设 $x_0 \notin B_{\delta'}(A)$。否则，对于所有 $t \geq t_0$，有 $x(t) \in B_{\eta}(A)$。

假设 $x(t)$ 在 $[t_0, t_0 + T]$ 上从未到达 $B_{\delta'}(A)$。也就是说，对于所有 $t \in [t_0, t_0 + T]$，有 $x(t) \in \{x : \delta' \leq \|x\|_A \leq \varepsilon\}$。那么我们有

$$W_1(x(t_0 + T))$$
$$\leq V(t_0 + T, x(t_0 + T))$$
$$= V(t_0, x_0) + \int_{t_0}^{t_0+T} \frac{dV(s, x(s))}{ds} ds$$
$$= V(t_0, x_0) + \int_{t_0}^{t_0+T} \left[ \frac{\partial V}{\partial t}(s, x(s)) + \frac{dV}{dx}(s, x(s))f(s, x(s), u(s)) \right] ds$$
$$\leq V(t_0, x_0) - \int_{t_0}^{t_0+T} W_3(x(s)) ds$$
$$\leq W_2(x_0) - \lambda T \leq c - \lambda T < 0, \quad (1.5)$$

这是一个矛盾，因为 $W_1(x)$ 不可能为负。因此，$x(t)$ 必须在某个 $t \in [t_0, t_0 + T]$ 到达 $B_{\delta'}(A)$。由此可知，对于所有 $t \geq t_0 + T$，有 $x(t) \in B_{\eta}(A)$。

**(全局稳定性)** 当 $D = \mathbb{R}^n$ 且 $W_1(x)$ 径向无界时，我们可以为一致稳定性选取 $\delta = \delta(\varepsilon)$，使得 $\lim_{\varepsilon \to \infty} \delta(\varepsilon) = \infty$。这是因为当 $c \to \infty$ 时，$\varepsilon \to \infty$，并且对于足够大的 $c$，$W_2^c$ 可以包含任何给定的 $B_{\delta}(A)$。$\blacksquare$

下一个定理处理指数稳定性。

**定理 1.2** *(指数稳定性 Lyapunov 定理)* 设 $A$ 是系统 (1.1) 的一个紧致不变集。设 $D \subseteq \mathbb{R}^n$ 是一个包含 $A$ 的开集，$V : [0, \infty) \times D \to \mathbb{R}$ 是一个连续可微函数。假设存在常数 $c_i$ ($i = 1, 2, 3$) 和 $p$，使得

$$c_1 \|x\|_A^p \leq V(t, x) \leq c_2 \|x\|_A^p, \quad \forall x \in D, \quad \forall t \geq 0, \quad (1.6)$$

以及

$$\frac{dV}{dt} + \frac{dV}{dx} f(t, x, w) \leq -c_3 \|x\|_A^p, \quad \forall x \in D \setminus A, \quad \forall t \geq 0, \quad \forall w \in W. \quad (1.7)$$

那么 $A$ 对于系统 (1.1) 是 UES 的。如果上述条件对于 $D = \mathbb{R}^n$ 成立，那么 $A$ 对于系统 (1.1) 是 GUES 的。

## 1.4 离散时间动力系统的稳定性分析

在许多情况下，我们还需要考虑离散时间动力系统。例如，在控制应用中，当我们在离散时间点计算控制输入时，就会产生离散时间动力系统。离散时间动力系统也可以通过对连续时间动力系统进行时间离散化得到。这类模型更适用于序贯决策。

考虑如下形式的离散时间动力系统

$$x(t+1) = f(t, x(t), w(t)), \quad x(t_0) = x_0, \tag{1.8}$$

其中 $x(t) \in \mathbb{R}^n$ 是系统状态，$w(t) \in W \subseteq \mathbb{R}^p$ 是扰动信号，$t_0 \in \mathbb{Z}_{\geq 0}$ 是初始时间，$x_0$ 是初始状态。换句话说，与连续时间动力系统相比，时间 $t$ 现在属于 $\mathbb{Z}$，动力学由差分方程 (1.8) 描述，而非微分方程。给定初始条件 $x(t_0) = x_0$ 和一个序列 $\{w(t)\}_{t=t_0}^\infty$，方程 (1.8) 的一个**解**是满足 (1.8) 的序列 $\{x(t)\}_{t=t_0}^\infty$。为使解对所有 $t \ge t_0$ 有定义，我们假设 $f : \mathbb{R}_{\ge 0} \times D \times W \to D$。

我们给出关于形如 (1.8) 的离散时间动力系统的 Lyapunov 分析的类似结果。其定义与连续时间系统几乎相同。

**定义 1.6** 一个集合 $A \subseteq \mathbb{R}^n$ 被称为系统 (1.8) 的**（前向）不变集**，如果它是非空的，并且对于任意 $x_0 \in A$，所有从 $x(t_0) = x_0$ 出发的 (1.8) 的解在所有 $t \ge t_0$ 时都保持在 $A$ 中。

**定义 1.7** 设 $A \subseteq \mathbb{R}^n$ 是系统 (1.8) 的一个紧致不变集。如果以下两个条件成立，我们称 $A$ 对于系统 (1.8) 是 UAS（一致渐近稳定）的：

1.  （一致稳定性）对于每个 $\epsilon > 0$，存在 $\delta = \delta(\epsilon) > 0$，使得如果 $\|x_0\|_A \le \delta$，那么对于所有 $t \ge t_0$，有 $\|x(t)\|_A \le \epsilon$，其中 $x(t)$ 是从 $x(t_0) = x_0$ 出发的任意解。
2.  （一致吸引性）存在某个 $\rho > 0$，使得对于任意 $\eta > 0$，存在某个 $T = T(\rho, \eta) \ge 0$，使得当 $\|x_0\|_A \le \rho$ 且 $t \ge t_0 + T$ 时，有 $\|x(t)\|_A \le \eta$，其中 $x(t)$ 是从 $x(t_0) = x_0$ 出发的任意解。

如果上述条件对于满足 $\lim_{\epsilon \to \infty} \delta(\epsilon) = \infty$ 的 $\delta$ 选择以及任意 $\rho > 0$ 都成立，则称 $A$ 对于系统 (1.8) 是 GUAS（全局一致渐近稳定）的。

**定义 1.8** 设 $A \subseteq \mathbb{R}^n$ 是系统 (1.8) 的一个紧致不变集。如果存在正常数 $\rho$、$k$ 和 $\lambda \in (0,1)$，使得对于 (1.8) 的所有解，下式成立：

$$\|x(t)\|_A \le k\|x_0\|_A \lambda^{t-t_0}, \quad \forall t \ge t_0, \forall \|x_0\|_A \le \rho,$$

则称 $A$ 对于系统 (1.8) 是 UES（一致指数稳定）的。如果上述条件对所有 $x_0 \in \mathbb{R}^n$ 成立，则称为 GUES（全局一致指数稳定）。

Lyapunov 函数也可用于分析离散时间系统的稳定性。

**定理 1.3** *（稳定性 Lyapunov 定理）* 设 $A$ 是系统 (1.8) 的一个紧致不变集。设 $D \subseteq \mathbb{R}^n$ 是包含 $A$ 的开集，$V : [0, \infty) \times D \to \mathbb{R}$ 是一个连续函数。假设存在定义在 $D$ 上且关于 $A$ 正定的连续函数 $W_i$ ($i = 1,2,3$)，使得

$$W_1(x) \le V(t,x) \le W_2(x), \quad \forall x \in D, \quad \forall t \ge 0, \tag{1.9}$$

且

$$V(t + 1, f(t, x, w)) - V(t, x) \leq -W_3(x), \quad \forall x \in D, \quad \forall t \geq 0, \quad \forall w \in W. \tag{1.10}$$

那么 $A$ 对于系统 (1.8) 是 UAS 的。如果上述条件对于 $D = \mathbb{R}^n$ 成立，并且 $W_1$ 是径向无界的，那么 $A$ 对于系统 (1.8) 是 GUAS 的。

证明：证明过程几乎逐字遵循定理 1.1 的证明，其中 (1.4) 替换为

$$V(t + 1, x(t + 1)) - V(t, x(t)) \leq -W_3(x(t)) \leq 0, \tag{1.11}$$

而 (1.5) 替换为

$$W_1(x(t_0 + T)) \leq V(t_0 + T, x(t_0 + T))$$
$$= V(t_0, x_0) + \sum_{s=t_0}^{t_0+T-1} [V(s + 1, x(s + 1)) - V(s, x(s))]$$
$$\leq V(t_0, x_0) - \sum_{s=t_0}^{t_0+T-1} W_3(x(s))$$
$$\leq W_2(x_0) - \lambda T \leq c - \lambda T < 0. \tag{1.12}$$

结论成立。

下一个定理涉及离散时间动力系统的指数稳定性。

**定理 1.4** *（指数稳定性 Lyapunov 定理）* 设 $A$ 是系统 (1.8) 的一个紧致不变集。设 $D \subseteq \mathbb{R}^n$ 是包含 $A$ 的开集，$V : [0, \infty) \times D \to \mathbb{R}$ 是一个连续函数。假设存在正常数 $c_i (i = 1, 2, 3)$ 和 $p$，其中 $c_3 \in (0, 1)$，使得

$$c_1 \|x\|_A^p \leq V(t, x) \leq c_2 \|x\|_A^p, \quad \forall x \in D, \quad \forall t \geq 0, \tag{1.13}$$

且

$$V(t + 1, f(t, x, w)) \leq c_3 V(t, x), \quad \forall x \in D, \quad \forall t \geq 0, \quad \forall w \in W. \tag{1.14}$$

那么 $A$ 对于系统 (1.8) 是 UES 的。如果上述条件对于 $D = \mathbb{R}^n$ 成立，并且 $W_1$ 是径向无界的，那么 $A$ 对于系统 (1.8) 是 GUES 的。

证明：类似于定理 1.2 的证明，我们可以得到

$$V(t, x(t)) \leq V(t_0, x_0) c_3^{t-t_0}.$$

这意味着

$$\|x(t)\|_A \leq \left[ \frac{V(t, x(t))}{c_1} \right]^{\frac{1}{p}}$$
$$\leq \left[ \frac{V(t_0, x_0) c_3^{t-t_0}}{c_1} \right]^{\frac{1}{p}}$$
$$\leq \left[ \frac{c_2 \|x(t)\|_A^p c_3^{t-t_0}}{c_1} \right]^{\frac{1}{p}} = \left( \frac{c_2}{c_1} \right)^{\frac{1}{p}} \|x_0\|_A \left( c_3^{1/p} \right)^{t-t_0}, \quad t \geq t_0.$$

结论成立。

## 1.5 总结

本章内容是关于非线性系统的标准 Lyapunov 稳定性分析。关于更全面的处理和进一步阅读，读者可参考 Khalil [2002] 和 Haddad 与 Chellaboina [2011]。这里我们给出了关于一个紧致集的稳定性分析，这在系统受到非衰减不确定性扰动时通常是这种情况。我们也讨论了离散时间系统的稳定性分析，这将在后续章节中用于分析学习到的动力学模型的时间离散化。

## 参考文献

- Wassim M. Haddad and VijaySekhar Chellaboina. *Nonlinear Dynamical Systems and Control: A Lyapunov-Based Approach*. Princeton University Press, 2011.
- Hassan K. Khalil. *Nonlinear Systems*. Patience Hall, 2002.
- Hassan K. Khalil. *Nonlinear Control*. Pearson, 2015.
- Eduardo D. Sontag. *Mathematical Control Theory: Deterministic Finite Dimensional Systems*. Springer, 2013.

# 2 最优控制

应用中的控制方法通常涉及一些试错过程，通过这些过程选择设计参数以满足系统所需的性能指标。期望的性能通常根据系统的响应来确定，如峰值超调、调节时间和上升时间。此外，为了达到系统的期望响应，通常需要观察并将控制作用限制在某个区域内。对于复杂系统，这种设计考虑通常无法通过经典控制方法实现。因此，最优控制框架被公认为是此类系统综合的直接方法。在这方面，最优控制理论的目标是获得满足性能指标和物理约束所需的控制输入。

### 2.1 问题表述

首先，要定义一个最优控制问题，我们需要一个控制系统的模型。因此，考虑如下一般非线性系统

$$\dot{x} = f(t, x, u), \quad x(t_0) = x_0, \tag{2.1}$$

其中 $x \in \mathbb{R}^n$ 是状态，$u$ 是取值于 $U \subseteq \mathbb{R}^m$ 的控制输入，$x_0$ 是初始时间 $t_0$ 时的初始状态。解的存在性和唯一性遵循与系统 (1.1) 的注记 1.1 中相同的讨论，只是用 $u$ 替换了那里的输入 $w$。

然后，需要一个代价泛函来为系统的任何轨迹分配一个代价。控制系统的行为由控制信号决定。因此，代价泛函也依赖于控制信号。这还允许使我们能够直接惩罚不期望的控制信号（例如，超过某个幅值的信号）。代价泛函的一般形式可以写成如下形式：

$$J(t_0, x_0, t_1, u) = \int_{t_0}^{t_1} L(t, x(t), u(t))dt + K(t_1, x_1), \quad (2.2)$$

其中 $L$ 和 $K$ 分别是运行代价和终端代价，$x_1 = x(t_1)$ 是终端状态，$t_1$ 是终端时间。给定代价泛函，我们可以将最优控制问题定义为寻找一个控制 $u$，使得系统沿着一条最小化代价泛函的轨迹运行。这个问题在最优控制中被称为 *Bolza 问题*，它形式上包含了 *Lagrange 问题* 作为没有终端代价的特例 [Liberzon, 2011]。此外，通过引入一个目标集作为最终条件，即 $(t_1, x_1) \in S$，其中 $S \subseteq [t_0, \infty) \times \mathbb{R}^n$ 是某个 *目标集*，这个代价泛函可以表示控制中的不同问题。例如，一个自由时间固定端点的最优问题可以通过强制目标集为 $[t_0, \infty) \times \{x_1\}$ 来给出。

## 2.2 动态规划

考虑具有固定终端时间 $t_1$ 的代价泛函 (2.2)，其中端点 $x_1$ 是自由的。*动态规划* (DP) 的基本思想是将我们希望解决的问题——在本例中是上述描述的最优控制问题——嵌入到一个更大的问题类别中，并一次性解决所有问题。为此，DP 建议最小化

$$J(t, x, u) = \int_{t}^{t_1} L(s, x(s), u(s))ds + K(t_1, x(t_1)),$$

其中 $t \in [t_0, t_1]$ 且 $x \in \mathbb{R}^n$。显然，通过考虑 $(t, x) = (t_0, x_0)$，这恢复了原始代价。

令 $U^{[t, t_1]}$ 表示定义在 $[t, t_1]$ 上且取值于 $U$ 的所有 *容许* 控制输入的集合。定义 *值函数* 为

$$V(t, x) = \inf_{u \in U^{[t, t_1]}} J(t, x, u). \quad (2.3)$$

值函数的直观含义是从 $(t, x)$ 出发的最优 *剩余代价*。我们使用下确界而不是最小值，因为我们事先不知道是否存在使剩余代价最优的最优控制。

### 2.2.1 最优性原理

DP 旨在将一个更大的问题分解为更小的子问题。这得益于 Bellman [1957] 提出的最优性原理。

1 由于 $t_1$ 是固定的，我们将 $J(t_0, x_0, t_1, u)$ 写为 $J(t_0, x_0, u)$。

### 命题 2.1 (Bellman 最优性原理)

对于每个 $(t,x) \in [t_0, t_1) \times \mathbb{R}^n$ 和每个满足 $t + \Delta < t_1$ 的 $\Delta > 0$，由 (2.3) 定义的值函数 $V$ 满足

$$V(t,x) = \inf_{u \in U^{[t, t+\Delta)}} \left\{ \int_t^{t+\Delta} L(s, x(s), u(s)) ds + V(t+\Delta, x(t+\Delta)) \right\}, \quad (2.4)$$

其中 $x(\cdot)$ 是在控制 $u \in U^{[t, t+\Delta)}$ 下且 $x(t) = x$ 时，在 $[t, t+\Delta]$ 上求解 (2.1) 得到的解。

最优性原理背后的直觉是，对于一个控制在较大的时间区间上是最优的，它在每个小区间上也应该是最优的，具有相同的运行代价和从小区间的最终时间/状态出发的最优剩余代价作为终端代价。

证明：将 (2.4) 的右边记为 $V_\Delta$。我们首先证明 $V(t,x) \ge V_\Delta$。根据 $V$ 的定义，对于任意 $\epsilon > 0$，存在 $u_\epsilon \in U^{[t, t_1]}$ 使得

$$\int_t^{t_1} L(s, x(s), u_\epsilon(s)) ds + K(t_1, x(t_1)) \le V(t,x) + \epsilon,$$

其中 $x(\cdot)$ 是在控制 $u_\epsilon$ 下且 $x(t) = x$ 的解。由此可得

$$V(t,x) + \epsilon \ge \int_t^{t_1} L(s, x(s), u_\epsilon(s)) ds + K(t_1, x(t_1))$$
$$= \int_t^{t+\Delta} L(s, x(s), u_\epsilon(s)) ds$$
$$+ \int_{t+\Delta}^{t_1} L(s, x(s), u_\epsilon(s)) ds + K(t_1, x(t_1))$$
$$\ge \int_t^{t+\Delta} L(s, x(s), u_\epsilon(s)) ds + V(t+\Delta, x(t+\Delta))$$
$$\ge V_\Delta.$$

由于这对任意 $\epsilon > 0$ 都成立，我们证明了 $V_\Delta \le V(t,x)$。

假设 $V_\Delta < V(t,x)$。那么存在某个 $\hat{u} \in U^{[t, t+\Delta)}$ 使得

$$\int_t^{t+\Delta} L(s, x(s), \hat{u}(s)) ds + V(t+\Delta, x(t+\Delta)) < V(t,x).$$

令

$$\epsilon = V(t,x) - \left( \int_t^{t+\Delta} L(s, x(s), u(s)) ds + V(t+\Delta, x(t+\Delta)) \right).$$

根据 $V(t+\Delta, x(t+\Delta))$ 的定义，存在某个 $u_\epsilon \in U^{[t+\Delta, t_1]}$ 使得

$$J(t+\Delta, x(t+\Delta), u_\epsilon) \le V(t+\Delta, x(t+\Delta)) + \frac{\epsilon}{2}.$$

现在，定义 $u \in U^{[t, t_1]}$ 为

$$u(s) = \begin{cases} \hat{u}(s), & s \in [t, t + \Delta], \\ u_{\varepsilon}(s), & s \in (t + \Delta, t_1]. \end{cases}$$

我们可以验证

$$\begin{aligned} J(t, x, u) &= \int_t^{t_1} L(s, x(s), u(s)) ds + K(t_1, x(t_1)) \\ &= \int_t^{t+\Delta} L(s, x(s), \hat{u}(s)) ds + \int_{t+\Delta}^{t_1} L(s, x(s), u_{\varepsilon}(s)) ds + K(t_1, x(t_1)) \\ &\le \int_t^{t+\Delta} L(s, x(s), \hat{u}(s)) ds + V(t + \Delta, x(t + \Delta)) + \frac{\varepsilon}{2} \\ &= V(t, x) - \varepsilon + \frac{\varepsilon}{2} = V(t, x) - \frac{\varepsilon}{2}. \end{aligned}$$

这与 $V(t, x)$ 的定义相矛盾。因此，我们必须有 $V_{\Delta} = V(t, x)$。 $\blacksquare$

### 2.2.2 Hamilton–Jacobi–Bellman 方程

从最优性原理出发，我们可以推导出值函数著名的 Hamilton–Jacobi–Bellman (HJB) 方程。

由 (2.4)，我们得到

$$0 = \inf_{u \in U^{[t, t+\Delta]}} \left\{ \frac{1}{\Delta} \int_t^{t+\Delta} L(s, x(s), u(s)) ds + \frac{V(t + \Delta, x(t + \Delta)) - V(t, x)}{\Delta} \right\},$$

令 $\Delta \to 0$ 得到

$$0 = \inf_{u \in U} \left\{ L(t, x, u) + \frac{\partial V}{\partial t}(t, x) + \frac{\partial V}{\partial x}(t, x) f(t, x, u) \right\}.$$

由于 $\frac{\partial V}{\partial t}(t, x)$ 不依赖于 $u$，我们可以将其从下确界中提取出来，并将方程写为：

$$-\frac{\partial V}{\partial t}(t, x) = \inf_{u \in U} \left\{ L(t, x, u) + \frac{\partial V}{\partial x}(t, x) f(t, x, u) \right\}. \tag{2.5}$$

这个方程被称为 **HJB 方程**。此外，根据值函数的定义，它还满足边界条件：

$$V(t_1, x) = K(t_1, x). \tag{2.6}$$

假设值函数具有足够的光滑性，上述推导表明值函数必然满足 HJB 方程以及上述边界条件。

### 2.2.3 最优性的充分条件

下一个结果展示了 HJB 方程如何提供最优性的充分条件。

**命题 2.2** *(由 HJB 方程给出的最优性充分条件)*
假设存在一个连续可微函数 $\hat{V} : [t_0, t_1] \times \mathbb{R}^n \to \mathbb{R}$，它满足 HJB 方程 (2.5) 和边界条件 (2.6)。进一步假设存在一个控制 $\hat{u} : [t_0, t_1] \to U$，使得 $\hat{u}$ 和相应的状态轨迹 $\hat{x}$（其中 $x(t_0) = x_0$）满足

$$L(t, \hat{x}(t), \hat{u}(t)) + \frac{\partial \hat{V}}{\partial x}(t, \hat{x}(t))f(t, \hat{x}(t), \hat{u}(t)) = \min_{u \in U} \left\{ L(t, \hat{x}(t), u) + \frac{\partial \hat{V}}{\partial x}(t, \hat{x}(t))f(t, \hat{x}(t), u) \right\}, \quad t \in [t_0, t_1]. \quad (2.7)$$

那么 $\hat{V}(t_0, x_0)$ 是最优代价，即 $\hat{V}(t_0, x_0) = V(t_0, x_0)$，其中 $V$ 是值函数，并且 $\hat{u}$ 是一个最优控制。

*证明：* 根据 $\hat{V}$ 的 HJB 方程 (2.5)，令 $x = \hat{x}(t)$ 并使用 (2.7)，我们有

$$-\frac{\partial \hat{V}}{\partial t}(t, \hat{x}(t)) = \inf_{u \in U} \left\{ L(t, \hat{x}(t), u) + \frac{\partial \hat{V}}{\partial x}(t, \hat{x}(t))f(t, \hat{x}(t), u) \right\}$$
$$= \min_{u \in U} \left\{ L(t, \hat{x}(t), u) + \frac{\partial \hat{V}}{\partial x}(t, \hat{x}(t))f(t, \hat{x}(t), u) \right\}$$
$$= L(t, \hat{x}(t), \hat{u}(t)) + \frac{\partial \hat{V}}{\partial x}(t, \hat{x}(t))f(t, \hat{x}(t), \hat{u}(t)),$$

这意味着

$$0 = L(t, \hat{x}(t), \hat{u}(t)) + \frac{d}{dt} \hat{V}(t, \hat{x}(t)), \quad t \in [t_0, t_1].$$

从 $t_0$ 到 $t_1$ 积分得到

$$0 = \int_{t_0}^{t_1} L(t, \hat{x}(t), \hat{u}(t))dt + \hat{V}(t_1, \hat{x}(t_1)) - \hat{V}(t_0, \hat{x}(t_0))$$
$$= \int_{t_0}^{t_1} L(t, \hat{x}(t), \hat{u}(t))dt + K(\hat{x}(t_1)) - \hat{V}(t_0, x_0),$$

这意味着

$$\hat{V}(t_0, x_0) = \int_{t_0}^{t_1} L(t, \hat{x}(t), \hat{u}(t))dt + K(\hat{x}(t_1)) = J(t_0, x_0, \hat{u}). \quad (2.8)$$

现在，令 $x$ 为对应于某个 $u$ 和初始条件 $x(t_0) = x_0$ 的任意轨迹。将 $x = x(t)$ 代入 $\hat{V}$ 的 HJB 方程 (2.5)，得到

$$-\frac{\partial \hat{V}}{\partial t}(t, x(t)) = \inf_{u \in U} \left\{ L(t, x(t), u) + \frac{\partial V}{\partial x}(t, x(t)) f(t, x(t), u) \right\}$$
$$\leq L(t, x(t), u(t)) + \frac{\partial \hat{V}}{\partial x}(t, x(t)) f(t, x(t), u(t)).$$

重复上述推导，我们得到

$$0 \leq \int_{t_0}^{t_1} L(t, x(t), u(t)) dt + K(x(t_1)) - \hat{V}(t_0, x_0),$$

这意味着

$$\hat{V}(t_0, x_0) \leq J(t_0, x_0, u). \tag{2.9}$$

结合 (2.8) 和 (2.9)，我们得出结论：$\hat{V}(t_0, x_0)$ 是最优代价，且 $\hat{u}$ 是一个最优控制。

### 2.2.4 无限时域问题

到目前为止，我们只考虑了有限时域代价 (2.2)。在本小节中，我们考虑一个无限时域最优控制问题，其受制于

$$\dot{x} = f(x, u), \quad x(0) = x_0, \tag{2.10}$$

以及代价

$$J(x_0, u) = \int_0^\infty L(x, u) dt. \tag{2.11}$$

与 (2.1) 和 (2.2) 相比，这里的右端函数 $f$ 和运行代价 $L$ 被假定为时不变的。在此假设下，代价以及值函数都不依赖于初始时间。这证明了我们选择 0 作为初始时间的合理性。

由于值函数与 $t$ 无关，它具有 $V = V(x)$ 的形式，HJB 方程简化为

$$0 = \inf_{u \in U} \left\{ L(x, u) + \frac{\partial V}{\partial x}(x) f(x, u) \right\}. \tag{2.12}$$

引入 *哈密顿量*

$$H(x, u, p) := -L(x, u) + p^T f(x, u), \tag{2.13}$$

其中 $p \in \mathbb{R}^n$。

以下定理提供了一个充分条件，用于验证一个反馈控制器既是最优的又是渐近稳定的。在某种意义上，它将有限时域最优性的充分条件（命题 2.2）与使用李雅普诺夫函数的稳定性分析（定理 1.1）联系了起来。我们只对稳定的控制器感兴趣。为此，记 $x(t; x_0, u)$ 为在输入 $u(\cdot)$ 下 (2.10) 的解，并定义 (2.10) 相对于一个紧集 $A \subseteq \mathbb{R}^n$ 的稳定控制器集合为

$$\mathcal{K}(x_0) := \{u \in U^{[0,\infty)} : \|x(t; x_0, u)\|_A \to 0 \text{ as } t \to \infty\}.$$

**定理 2.1** (**最优反馈控制**) 设 $A$ 是系统 (2.10) 的一个紧不变集。设 $D \subseteq \mathbb{R}^n$ 是一个包含 $A$ 的开集，$V : D \to \mathbb{R}$ 是一个连续可微函数，$\kappa : D \to U$ 是局部 Lipschitz 的。假设 $V$ 相对于 $A$ 是正定的，并且

$$\frac{dV}{dx}(x)f(x, \kappa(x))$$

相对于 $A$ 是负定的。此外，

$$H\left(x, \kappa(x), -\left(\frac{dV}{dx}\right)^T\right) = 0, \quad \forall x \in D, \tag{2.14}$$

以及

$$H\left(x, u, -\left(\frac{dV}{dx}\right)^T\right) \leq 0, \quad \forall x \in D, \quad \forall u \in U. \tag{2.15}$$

那么，对于由 (2.10) 和 $u(\cdot) = \kappa(x(\cdot))$ 构成的闭环系统，$A$ 是一致渐近稳定（UAS）的。此外，

$$J(x_0, \kappa(x(\cdot))) = V(x_0) = \min_{u(\cdot) \in \mathcal{K}(x_0)} J(x_0, u(\cdot)). \tag{2.16}$$

如果上述条件在 $D = \mathbb{R}^n$ 时成立且 $V$ 是径向无界的，那么对于闭环系统，$A$ 是全局一致渐近稳定（GUAS）的。

**证明：** 在反馈控制器 $u = \kappa(x)$ 下，$A$ 的一致渐近稳定性直接由定理 1.1 得出。

根据 $H$ 的定义，方程 (2.14) 是

$$L(x, \kappa(x)) + \frac{dV}{dx}f(x, \kappa(x)) = 0, \tag{2.17}$$

而不等式 (2.15) 是

$$L(x, u) + \frac{dV}{dx}f(x, u) \geq 0. \tag{2.18}$$

由 (2.17)，我们有

$$J(x_0, \kappa(x(\cdot))) = \int_0^\infty L(x(t), \kappa(x(t)))dt$$
$$= -\int_0^\infty \frac{dV}{dx}(x(t))f(x(t), \kappa(x(t)))dt$$
$$= -\int_0^\infty V(x(t))dt$$
$$= V(x(0)) - \lim_{t \to \infty} V(x(t)) = V(x_0), \tag{2.19}$$

其中 $\lim_{t \to \infty} V(x(t)) = 0$，因为当 $t \to \infty$ 时 $\|x(t)\|_A \to 0$ 且 $V$ 在 $A$ 上为零。

令 $u(\cdot)$ 为任何相对于集合 $A$ 稳定 (2.10) 的控制。由 (2.18) 并类似于上述推导，我们可以得到

$$J(x_0, u(\cdot)) = \int_0^\infty L(x(t), u(t))dt$$
$$\geq - \int_0^\infty \frac{dV}{dx}(x(t))f(x(t), u(t))dt$$
$$= - \int_0^\infty V(x(t))dt$$
$$= V(x(0)) - \lim_{t \to \infty} V(x(t)) = V(x_0). \tag{2.20}$$

我们证明了 (2.16)。

**注 2.1** 我们用哈密顿量的形式写出了 (2.14) 和 (2.15)，以强调

$$0 = H\left(x, \kappa(x), -\left(\frac{dV}{dx}\right)^T\right) \geq H\left(x, u, -\left(\frac{dV}{dx}\right)^T\right), \quad \forall x \in D, \quad \forall u \in U.$$

这个不等式表明最优控制最大化了哈密顿量，这是最优性的一个必要条件，源于著名的 *庞特里亚金最大值原理*。另一方面，如果我们明确写出上述条件，我们得到

$$L(x, \kappa(x)) + \frac{\partial V}{\partial x}(x)f(x, \kappa(x))$$
$$= \min_{u \in U} \left\{ L(x, u) + \frac{\partial V}{\partial x}(x)f(x, u) \right\}, \quad \forall x \in D. \tag{2.21}$$

这类似于命题 2.2（最优性的充分条件）中的条件 (2.7)，但现在是针对反馈控制器陈述的。人们可以很容易地看出，两个证明背后是相同的论证。

## 2.3 线性二次调节器

### 2.3.1 微分 Riccati 方程

通常，求解偏微分 HJB 方程 (2.5) 是一项艰巨的任务。我们现在考虑一类特殊形式的最优控制问题，这类问题可以更高效地求解。

考虑一个线性时不变（LTI）系统，形式如下

$$\dot{x} = Ax + Bu, \quad x(t_0) = x_0, \tag{2.22}$$

其中 $x \in \mathbb{R}^n$ 是状态，$u \in \mathbb{R}^m$ 是控制，以及一个由下式定义的代价泛函

$$J(x_0, u) = \int_{t_0}^{t_1} [x^T(t)Qx(t) + u^T(t)Ru(t)]dt + x^T(t_1)P_1x(t_1), \tag{2.23}$$

其中 $Q \in \mathbb{R}^{n \times n}$ 和 $P_1 \in \mathbb{R}^{n \times n}$ 是对称半正定的（记为 $Q \geq 0$ 和 $P_1 \geq 0$），$R \in \mathbb{R}^{m \times m}$ 是对称正定的（记为 $R > 0$）。这显然是由动力学 (2.1) 和代价 (2.2) 定义的一般最优控制问题的一个特例，其中

$f(t, x, u) = Ax + Bu$, $L(t, x, u) = x^T Qx + u^T Ru$, $K(t, x) = x^T P_1 x$, $U = \mathbb{R}^k$。

这个问题被称为（有限时域）**线性二次调节器（LQR）**问题。对于这个问题，最优值函数的 HJB 方程变为

$$-\frac{\partial V}{\partial t}(t, x) = \inf_{u \in U} \left\{ x^T Qx + u^T Ru + \frac{\partial V}{\partial x}(t, x)(Ax + Bu) \right\}.$$

括号内是 $u$ 的一个二次函数。我们可以（通过计算临界点）发现

$$u = -\frac{1}{2} R^{-1} B^T \left( \frac{\partial V}{\partial x}(t, x) \right)^T \tag{2.24}$$

使括号内的二次函数最小化。由此，HJB 方程简化为

$$-\frac{\partial V}{\partial t}(t, x) = x^T Qx + \frac{\partial V}{\partial x}(t, x)Ax - \frac{1}{4} \frac{\partial V}{\partial x}(t, x)BR^{-1}B^T \left( \frac{\partial V}{\partial x}(t, x) \right)^T, \tag{2.25}$$

边界条件为

$$V(t_1, x) = x^T P_1 x. \tag{2.26}$$

这提示我们“猜测”一个如下形式的值函数

$$V(t, x) = x^T P(t) x, \tag{2.27}$$

其中 $P(t)$ 被假定为一个对称（我们稍后会证明）且连续可微的矩阵函数，满足边界条件 $P(t_1) = P_1$。那么 HJB 方程变为

$$-x^T \dot{P}(t) x = x^T Qx + 2x^T P(t) Ax - x^T P(t) BR^{-1} B^T P(t) x,$$

可以重写如下：

$$x^T (\dot{P}(t) + Q + P(t)A + A^T P(t) - P(t)BR^{-1}B^T P(t)) x = 0.$$

显然，如果 $P(t)$ 是矩阵微分方程

$$\dot{P}(t) = -Q - P(t)A - A^T P(t) + P(t)BR^{-1}B^T P(t), \tag{2.28}$$

在条件 $P(t_1) = P_1$ 下的解，那么上述 HJB 方程及其边界条件在 $V$ 由 (2.27) 定义时得到满足。根据命题 2.2，$V(t, x) = x^T P(t) x$ 确实是值函数，并且由 (2.24)，一个最优控制由下式给出

$$u(t) = -\frac{1}{2} R^{-1} B^T \left( \frac{\partial V}{\partial x}(t, x(t)) \right)^T = -R^{-1} B^T P(t) x(t). \tag{2.29}$$

## 2 | 2 最优控制

为了求得值函数及相应的最优控制，我们只需解矩阵微分方程 (2.28)，即著名的（二次）*微分 Riccati 方程 (DRE)*。

我们还将展示一种替代的、更基础的推导方法，用于求解有限时域 LQR 问题，该方法基于 DRE。该技术本质上是“配方法”，类似于我们最小化定义在 $\mathbb{R}^n$ 上的二次函数时所用的方法。

令 $P(t) \in \mathbb{R}^{n \times m}$ 为一个待确定的可微矩阵函数。假设 $P(t)$ 对所有 $t$ 对称，并满足边界条件 $P(t_1) = P_1$。写出

$$J(x_0, u) = \int_{t_0}^{t_1} [x^T Q x + u^T R u] dt + x^T(t_1) M x(t_1)$$
$$= x_0^T P(t_0) x_0 + x^T(t_1) P(t_1) x(t_1) - x_0^T P(t_0) x_0 + \int_{t_0}^{t_1} [x^T Q x + u^T R u] dt$$
$$= x_0^T P(t_0) x_0 + x^T(t) P(t) x(t) \big|_{t=t_0}^{t=t_1} + \int_{t_0}^{t_1} [x^T Q x + u^T R u] dt$$
$$= x_0^T P(t_0) x_0 + \int_{t_0}^{t_1} \frac{d}{dt} [x(t)^T P(t) x(t)] dt + \int_{t_0}^{t_1} [x^T Q x + u^T R u] dt$$
$$= x_0^T P(t_0) x_0$$
$$\quad + \int_{t_0}^{t_1} [(Ax + Bu)^T P(t) x + x^T P(Ax + Bu) + x^T \dot{P}(t) x + x^T Q x + u^T R u] dt$$
$$= x_0^T P(t_0) x_0$$
$$\quad + \int_{t_0}^{t_1} x(t)^T [A^T P(t) + P(t) A + \dot{P}(t) + Q] x(t) + u^T R u + 2 u^T B^T P(t) x dt$$
$$= x_0^T P(t_0) x_0 + \int_{t_0}^{t_1} x(t)^T [A^T P(t) + P(t) A + \dot{P}(t) + Q] x(t) dt$$
$$\quad + \int_{t_0}^{t_1} (u - Kx)^T R (u - Kx) - (Kx)^T R (Kx)$$
$$= x_0^T P(t_0) x_0$$
$$\quad + \int_{t_0}^{t_1} x(t)^T [A^T P(t) + P(t) A + \dot{P}(t) + Q - P(t) B R^{-1} B^T P(t)] x(t) dt$$
$$\quad + \int_{t_0}^{t_1} (u - Kx)^T R (u - Kx) dt, \tag{2.30}$$

其中 $K(t) = -R^{-1} B^T P(t)$ 是通过配方法得到的

$$u^T R u + 2 u^T B^T P(t) x = (u - Kx)^T R (u - Kx) - (Kx)^T R (Kx),$$

并且我们利用了 $P$ 对称且 $R$ 正定（因此也可逆）的事实。

现在，假设 $P(t)$ 满足 DRE (2.28) 且满足边界条件 $P(t_1) = P_1$。那么上述关于 $J$ 的方程 (2.30) 变为

$$J(x_0, u) = x_0^T P(t_0) x_0 + \int_{t_0}^{t_1} (u - Kx)^T R (u - Kx) dt. \tag{2.31}$$

由于 $R$ 正定，我们有 $(u - Kx)^T R (u - Kx) \geq 0$。显然，如果我们选择

$$u(t) = K(t)x(t) = -R^{-1} B^T P(t) x(t), \tag{2.32}$$

则该代价被最小化。这与我们使用 HJB 方法得到的最优控制 (2.29) 一致。相应的最优代价由 $x_0^T P(t_0) x_0$ 给出。显然，$(t_0, x_0)$ 实际上可以替换为 $(t, x)$，其中 $t < t_1$ 且 $x \in \mathbb{R}^n$，上述论证表明值函数为

$$V(t, x) = x^T P(t) x,$$

这与 (2.27) 一致。

以下结果总结了我们目前推导的内容。

> **命题 2.3** *假设存在一个对称且可微的矩阵函数 $P : [t_0, t_1] \to \mathbb{R}^{n \times n}$ 满足 DRE (2.28) 及边界条件 $P(t_1) = P_1$。那么 LQR 问题 (2.22) 和 (2.23) 的最优代价为 $J^* = x_0^T P(t_0) x_0$，该代价由最优状态反馈控制 $u^*(t) = -R^{-1} B^T P(t) x(t)$ 实现。*

现在一个自然的问题是，如何确保 DRE (2.28) 的解存在，不仅是在包含 $t_1$ 的小区间上存在，而且可以向后延拓以覆盖任何感兴趣的初始时间 $t_0$。显然，矩阵微分方程 (2.28) 可以写成一个 $n^2$ 维的常微分方程 (ODE)。该 ODE 的右端关于其状态变量是二次的；因此，它是连续可微且局部 Lipschitz 的。根据注记 1.1，对于终端条件 $P(t_1) = M$，存在一个定义在形如 $[t_1 - c, t_1 + c], c > 0$ 区间上的唯一局部解 $P(t)$。根据注记 1.2，如果我们能证明 $P(t)$ 在每个形如 $(\alpha, t_1]$ 的有界区间上保持有界，那么就能保证存在一个定义在所有 $t < t_1$ 上的唯一解 $P(t)$ 满足 DRE (2.28)。换句话说，(2.28) 的解总是向后完备的。我们在下一个命题中建立这样的性质。

> **命题 2.4** *令 $P(t)$ 为 DRE (2.28) 的解，满足边界条件 $P(t_1) = P_1$，其中 $P_1$ 对称且半正定，定义在 $(\alpha, t_1]$ 上，其中 $\alpha < t_1$。那么以下成立：*

1.  $P(t)$ 是对称的，即对所有 $t \in (\alpha, t_1]$，$P(t)^T = P(t)$。
2.  对所有 $t \in (\alpha, t_1]$，$P(t) \geq 0$（即半正定）。
3.  $P(t)$ 在 $(\alpha, t_1]$ 上有界。

因此，$P(t)$ 对所有 $t < t_1$ 都有定义。

**证明：**

1.  如果 $P(t)$ 满足 (2.28)，可以很容易验证 $P(t)^T$ 也满足 (2.28)。由于 $P_1$ 对称，它也满足边界条件 $P(t_1) = P_1$。根据 (2.28) 解的唯一性（注记 1.1），我们有对所有 $t$，$P(t)^T = P(t)$。
2.  注意，推导出 (2.30) 和 (2.31) 的过程在将 $t_0$ 替换为任意 $t < t_1$ 时仍然有效，这将导致

$$J(x, u) = \int_t^{t_1} [x^T(s)Qx(s) + u^T(s)Ru(s)]ds + x^T(t_1)P_1x(t_1)$$
$$= x(t)^TP(t)x(t) + \int_t^{t_1} (u(s) - K(s)x(s))^TR(u(s) - K(s)x(s))dt.$$
$$J^* = x(t)^TP(t)x(t) \geq 0.$$
$$J^* = x(t)^TP(t)x(t).$$
$$x(t)^TP(t)x(t) \leq \int_t^{t_1} x^T(s)Qx(s)ds + x^T(t_1)P_1x(t_1),$$

根据 $Q$ 和 $P_1$ 半正定且 $R$ 正定的事实，我们有 $J \geq 0$。固定 $t$，我们可以选择 $u(s) = K(s)x(s)$ 对于 $s \in [t, t_1]$ 以最小化代价。根据定义，最优代价（记为 $J^*$）仍然是非负的。然而，这意味着

由于这对任意 $x(t) \in \mathbb{R}^n$ 都成立，我们必须有 $P(t) \geq 0$。
3.  从任意 $t < t_1$ 开始，我们考虑在 $[t, t_1]$ 上控制 LTI 系统从初始状态 $x(t)$ 出发的代价。上述论证表明最优代价为

特别地，该代价不会大于在 $[t, t_1]$ 上应用零控制的代价，这表明

其中对所有 $s \in [t, t_1]$，$x(s) = e^{A(s-t)}x(t)$。对于任意 $t \in (\alpha, t_1]$，如果我们从一个有界集（例如闭单位欧几里得球）中选择 $x(t)$，那么存在一个一致界 $C$（依赖于 $(\alpha, t_1]$ 以及 $A$ 和 $P_1$）用于上述不等式的右端。在第 (1) 和 (2) 部分，我们已经证明了 $P(t)$ 对称且半正定。矩阵半正定的一个等价条件是其所有主子式非负。为了引出矛盾，假设当 $t \to \alpha^-$ 时 $P(t)$ 变得无界（这是唯一可能，因为 $P(t)$ 在 $(\alpha, t_1]$ 上有定义且连续）。首先，假设当 $t \to \alpha^-$ 时 $P(t)$ 的所有对角线元素有界，但存在一个非对角线项 $P_{ij}(t)$ ($i \neq j$) 无界。注意由于对称性，我们有 $P_{ij}(t) = P_{ji}(t)$。这个主矩阵的行列式

$$\begin{bmatrix} P_{ii}(t) & P_{ij}(t) \\ P_{ij}(t) & P_{jj}(t) \end{bmatrix}$$

当 $t \to \alpha^-$ 时将变为负值，这与 $P(t)$ 半正定矛盾。现在，假设对于某个 $i$，当 $t \to \alpha^-$ 时 $P_{ii}(t)$ 无界。选取 $x(t) = e_i$，这是一个第 $i$ 个分量为 1 其余为 0 的向量。我们得到当 $t \to \alpha^-$ 时，$x(t)^T P(t) x(t) = e_i^T P(t) e_i = P_{ii}(t) \to \infty$。这与 $x(t)^T P(t) x(t)$ 对于从有界集中选取的 $x(t)$ 保持有界矛盾。根据解的延拓性（注记 1.2），我们得出 $P(t)$ 对所有 $t < t_1$ 都有良好定义。

**例 2.1** 条件 $P_1 \geq 0$ 对于确保 $P(t)$ 对所有 $t < t_1$ 有定义至关重要。考虑一个标量例子，其中 $A = 0$，$B = 1$，$Q = 1$，$R = 1$。那么 DRE 是 $\dot{P} = P^2 - 1$。如果 $P(1) = -2$，那么可以直接求解得到 $P(t) = \frac{3e^{2t} + e^2}{e^2 - 3e^{2t}}$。显然，当 $t \to (1 - \ln 3/2)^+$ 时，$P(t)$ 会发散。

### 2.3.2 代数 Riccati 方程

我们现在考虑 LTI 系统 (2.22) 的无限时域 LQR 问题，其代价为

$$J(x_0, u) = \int_0^\infty [x^T(t)Qx(t) + u^T(t)Ru(t)]dt, \tag{2.33}$$

其中 $Q \geq 0$ 且 $R > 0$。

类似于有限时域 LQR，我们展示两种推导最优控制器的不同方法。首先，HJB 方程 (2.12) 变为

$$0 = \inf_{u \in U} \left\{ x^T Qx + u^T Ru + \frac{\partial V}{\partial x}(x)(Ax + Bu) \right\}.$$

注意，由于代价和动力学的选择（参见第 2.2.4 节），$V$ 与 $t$ 无关。我们可以通过选择

$$u = -\frac{1}{2} R^{-1} B^T \left( \frac{\partial V}{\partial x}(x) \right)^T. \tag{2.34}$$

来最小化右端（关于 $u$ 是二次的）。由此，HJB 方程简化为

$$0 = x^T Qx + \frac{\partial V}{\partial x}(x)Ax - \frac{1}{4} \frac{\partial V}{\partial x}(x)BR^{-1}B^T \left( \frac{\partial V}{\partial x}(x) \right)^T. \tag{2.35}$$

如果我们猜测值函数 $V$ 具有形式

$$V(x) = x^T P x, \tag{2.36}$$其中 $P \in \mathbb{R}^{n \times n}$ 是一个对称矩阵，则 HJB 方程变为一个纯粹的代数关系

$$x^T(Q + PA + A^TP - PBR^{-1}B^TP)x = 0.$$

显然，如果 $P$ 满足代数矩阵方程

$$0 = Q + PA + A^TP - PBR^{-1}B^TP. \tag{2.37}$$

则上式成立。

有了 $P$，(2.34) 给出如下形式的反馈控制器

$$u = -R^{-1}B^TPx. \tag{2.38}$$

方程 (2.37) 被称为 *代数 Riccati 方程 (ARE)*。

**最优性与稳定性：** 假设 (2.37) 确实有一个解。为了证明 (2.38) 确实给出了一个最优控制器，我们可以像定理 2.1 那样进行最优性证明。然而，为了使论证成立，我们需要 $V(x(t)) \to 0$ 当 $t \to \infty$（参见方程 (2.19) 和 (2.20)）。另一方面，稳定性是动力系统的基本要求。因此，我们应该强制 $x(t) \to 0$ 当 $t \to \infty$，这反过来意味着 $V(x(t)) \to 0$ 当 $t \to \infty$。具有状态反馈控制器 (2.38) 的闭环系统的渐近稳定性等价于 $A - BR^{-1}B^TP$ 是 Hurwitz 的，即其所有特征值都具有负实部。换句话说，如果存在一个对称矩阵 $P$ 满足 ARE (2.37) 并且使得 $A - BR^{-1}B^TP$ 是 Hurwitz 的，那么闭环系统的稳定性和最优性就得到了保证。

我们将此结果总结为下一个命题，并使用一种基本方法直接证明它。该证明本质上是我们在第 2.3.1 节中为有限时域 LQR 所做的替代证明的无限时域版本。

**命题 2.5** *如果存在一个对称矩阵 $P$ 使得 ARE (2.37) 成立且 $A - BR^{-1}B^TP$ 是 Hurwitz 的，那么状态反馈控制器 (2.38) 使闭环系统渐近稳定，并且在所有稳定化控制器中是最优的。*

*证明：* 考虑任何满足 $\lim_{t \to \infty} x(t) = 0$ 的 $u$。利用 $P$，我们可以写出

$$J(x_0, u) = \int_0^\infty [x^TQx + u^TRu]dt$$
$$= x_0^TPx_0 + 0 - x_0^TPx_0 + \int_0^\infty [x^TQx + u^TRu]dt$$
$$= x_0^TP(t_0)x_0 + x^T(t)Px(t)|_{t=0}^{t=\infty} + \int_0^\infty [x^TQx + u^TRu]dt$$
$$= x_0^TPx_0 + \int_0^\infty \frac{d}{dt}[x(t)^TPx(t)] dt + \int_0^\infty [x^TQx + u^TRu]dt$$
$$= x_0^T P x_0 + \int_0^\infty [(Ax + Bu)^T P x + x^T P (Ax + Bu) + x^T Q x + u^T R u] dt$$
$$= x_0^T P x_0 + \int_0^\infty x(t)^T [A^T P + PA + Q] x(t) + u^T R u + 2u^T B^T P x dt$$
$$= x_0^T P x_0 + \int_0^\infty x(t)^T [A^T P + PA + Q] x(t) dt$$
$$\quad + \int_0^\infty (u - Kx)^T R (u - Kx) - (Kx)^T R (Kx)$$
$$= x_0^T P(t_0) x_0 + \int_0^\infty x(t)^T [A^T P + PA + Q - P B R^{-1} B^T P] x(t) dt$$
$$\quad + \int_0^\infty (u - Kx)^T R (u - Kx) dt$$
$$= x_0^T P(t_0) x_0 + \int_0^\infty (u - Kx)^T R (u - Kx) dt, \quad (2.39)$$

其中 $K = -R^{-1} B^T P$。我们利用了 $P$ 满足 ARE (2.37) 这一事实来得到最后一个等式，并利用 $\lim_{t \to \infty} x(t) = 0$ 来得到第三个等式。其余步骤是代数运算。由于 $R$ 是正定的，设置 $u = Kx = -R^{-1} B^T P$ 将最小化 $J(x_0, u)$，同时 $u = Kx$ 仍然是稳定化的，因为 $A + BK = A - B R^{-1} B^T P$ 是 Hurwitz 的。

ARE 可能有多个解。

**例 2.2** 考虑系统 $\dot{x} = x + u$，其代价泛函定义为 $J(x_0, u) = \int_0^\infty u^2(t) dt$（即 $A = 1$，$B = 1$，$Q = 0$，$R = 1$）。ARE (2.37) 简化为 $2P - P^2 = 0$。解 $P = 0$ 给出 $u = 0$，这不是稳定化的。解 $P = 2$ 给出 $u = -2x$。闭环系统为 $\dot{x} = -x$，得到 $x(t) = e^{-t} x_0$ 和 $u(t) = -2x(t) = -2e^{-t} x_0$。验证代价为 $J(x_0, u) = \int_0^\infty u^2(t) dt = \int_0^\infty 4e^{-2t} |x_0|^2 dt = 2x_0^2$。这与命题 2.5 一致。这个代价在所有稳定化控制器中是最优的。

**注 2.2** (ARE (2.37) 稳定化解的存在性刻画) 关于 ARE (2.37) 解的以下事实陈述如下，不加证明$^2$：

1.  (2.37) 的一个稳定化解（如果存在）是对称的、唯一的，并且是半正定的。
2.  (2.37) 存在一个稳定化解，并且 (2.37) 有唯一的对称半正定解（在这种情况下必然是稳定化解），当且仅当 $(A, B)$ 是可镇定的，即存在一个矩阵 $K$ 使得 $A + BK$ 是 Hurwitz 的，并且 $(A, Q)$ 是可检测的（这等价于 $(A^T, Q^T)$ 是可镇定的）。

$^2$ 读者可参考 Hespanha [2018] 作为这些事实证明的参考文献。

3.  (2.37) 存在一个稳定化解，当且仅当 $(A, B)$ 是可镇定的，并且 *Hamiltonian* 矩阵

$$M = \begin{bmatrix} A & -BR^{-1}B^T \\ -Q & -A^T \end{bmatrix}$$

在虚轴上没有特征值。

### 2.3.3 微分 Riccati 方程解的收敛性

在第 2.3.1 节中，我们已经证明了 DRE 刻画了有限时域 LQR 问题的最优值函数。更具体地说，令 $P(t) = P(t; t_1, P_1)$ 表示具有终端条件 $P(t_1) = P_1$（其中 $P_1 \ge 0$）的 DRE (2.28) 的解。值函数由 $V(t, x) = x^T P(t) x$ 给出。命题 2.4 确立了 $P(t)$ 对所有 $t < t_1$ 都有定义。由此产生的最优反馈控制器由 $u(t) = -R^{-1} B^T P(t) x(t)$ 提供。

相比之下，无限时域 LQR 问题由 ARE (2.37) 求解。根据注 2.2，如果 $(A, B)$ 是可镇定的且 $(A, Q)$ 是可检测的，那么 ARE (2.37) 有一个唯一的对称半正定解，该解也是稳定化的。为了与 DRE (2.28) 的时变解 $P(t)$ 区分，我们将 ARE (2.37) 的唯一稳定化解记为 $\bar{P}$，它给出时不变最优值函数 $V(x) = x^T \bar{P} x$ 和最优反馈控制器 $u = -R^{-1} B^T \bar{P} x$。

一个自然的问题是 $P(t)$ 和 $\bar{P}$ 之间有什么关系？在我们讨论之前，请注意，由于动力学 (2.22) 和代价 (2.23) 是时不变的，我们有 $P(t; t_1, P_1) = P(t - t_1; 0, P_1)$。人们很容易猜想，当 $t \to -\infty$ 或 $t_1 \to \infty$ 时，$P(t; t_1, P_1)$ 的极限会趋近于 $\bar{P}$。

这个猜想通常不成立，即使我们知道 $P(t; t_1, P_1)$ 对所有 $t < t_1$ 都有定义。下面的例子表明，当 $t - t_1 \to -\infty$ 时，$P(t)$ 可能保持振荡。

**例 2.3** 考虑 [Callier and Willems, 1981]

$$A = \begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix}, \quad B = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad R = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad Q = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}, \quad P_1 = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}.$$

那么可以验证

$$P(t; t_1, P_1) = \frac{2}{1 + e^{2(t - t_1)}} \begin{bmatrix} \cos^2(t - t_1) & -\sin(t - t_1) \cos(t - t_1) \\ -\sin(t - t_1) \cos(t - t_1) & \sin^2(t - t_1) \end{bmatrix}.$$

因此，当 $t - t_1 \to -\infty$ 时，$P(t; t_1, P_1)$ 保持振荡。对于这个例子，$(A, B)$ 是可控的（因此也是可镇定的）。也很容易验证注 2.2 中定义的 Hamiltonian 矩阵 $M$ 在虚轴上没有任何特征值。因此，ARE 有一个唯一的稳定化解，由下式给出

$$\bar{P} = \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}.$$

然而，我们可以验证 $(A, Q)$ 不是可检测的。根据注 2.2，这意味着 ARE 有不止一个半正定解。事实上，零矩阵显然是这个问题的 ARE 的解，因为 $Q = 0$。

如果我们假设 $(A, B)$ 是可镇定的且 $(A, Q)$ 是可检测的，那么结果表明，当 $t - t_1 \to \infty$ 时，$P(t; t_1, P_1)$ 确实收敛到 ARE (2.37) 的唯一稳定化解。由于 $P(t; t_1, P_1) = P(t - t_1, 0, P_1)$，不失一般性，我们可以假设 $t_1 = 0$ 并将解记为 $P(t)$。我们感兴趣的是 $P(t)$ 当 $t \to -\infty$ 时的极限。

**命题 2.6** 假设 $(A, B)$ 是可镇定的且 $(A, Q)$ 是可检测的。令 $\bar{P}$ 表示 ARE (2.37) 的唯一稳定化解。令 $P(t)$ 表示 DRE (2.28) 在 $t_1 = 0$ 和 $P(0) = P_0 \ge 0$ 下的解。我们有
$$P(t) = \bar{P} + e^{\bar{A}^T t} \Theta(-t) e^{\bar{A} t}, \quad \forall t \le 0, \tag{2.40}$$
其中 $\bar{A} = A - B R^{-1} B^T \bar{P}$ 是 Hurwitz 的（因为 $\bar{P}$ 是稳定化的），并且
$$\Theta(-t) = (P_0 - \bar{P}) [I + W(-t)(P_0 - \bar{P})]^{-1}, \tag{2.41}$$
对所有 $t \ge 0$ 都有良好定义。在 (2.41) 中，$W(\tau)$ 是闭环可控性 Gramian，定义为
$$W(\tau) = \int_0^{\tau} e^{\bar{A} s} B R^{-1} B^T e^{\bar{A}^T s} ds, \quad \tau \ge 0.$$
因此，$P(t)$ 指数收敛到 $\bar{P}$，即存在某个 $\sigma > 0$ 和某个常数 $c = c(P_0)$ 使得
$$\|P(t) - \bar{P}\| \le c e^{\sigma t}, \quad \forall t \le 0. \tag{2.42}$$

命题 2.6 的证明可以在 Callier et al. [1994] 中找到。当 $(A, B)$ 是可控的且 $(A, Q)$ 是可观测的简化说明，请参见 Prach et al. [2015]。

令 $\bar{P}$ 为稳定化解 (2.37)。令 $\bar{A} = A - B R^{-1} B^T \bar{P}$，$S = B R^{-1} B^T$，以及 $\bar{Q} = \bar{P} S \bar{P} + Q \ge 0$，我们可以将 ARE (2.37) 重写如下：
$$\bar{A}^T \bar{P} + \bar{P} \bar{A} = -\bar{Q} = -\bar{Q}^{\frac{1}{2}} \bar{Q}^{\frac{1}{2}}. \tag{2.43}$$
我们有以下结果。

**命题 2.7** 令 $\bar{P}$ 为稳定化解 (2.37)。如果 $(A, Q)$ 是可观测的，那么 $\bar{P}$ 是正定的。

*证明：* 众所周知，$(A, Q)$ 是可观测的当且仅当 $(A, Q^{1/2})$ 是可观测的。根据 (2.43) 和 Lyapunov 可观测性检验（例如，参见 [Hespanha, 2018, Theorem 15.10]），可以得出 $\bar{P}$ 是正定的。$\blacksquare$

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

定理 3.1 表明，如果我们能得到 HJB 方程 3.5 的解，我们不仅可以找到一个最优控制器，而且还可以证明该控制器在 $V$ 满足某些额外条件时是渐近稳定的。不幸的是，求解 (3.5) 是一项艰巨的任务。我们已经看到，线性动力学和二次代价如何通过将问题简化为求解 Riccati 方程来获得更高效的解。一般来说，求 (3.5) 的精确解似乎是不可能的。这促使人们寻找 (3.5) 的近似解。在这方面，有几个主要的考虑因素：

- 我们不仅对寻找 (3.5) 的近似解感兴趣，而且还希望能够从这些近似值函数中推导出稳定化控制器。
- 我们希望近似值函数收敛到最优值函数，并且推导出的控制器收敛到最优控制器。
- 我们希望在不精确知道或完全不知道系统动力学 (3.1) 的情况下计算这些近似解，除了知道它们具有 (3.1) 中的形式。

实现这些目标将是本章剩余部分的主要任务。

## 3.2 精确策略迭代

策略迭代（PI）起源于马尔可夫决策过程（MDPs）的最优控制 [Bellman, 1957; Howard, 1960]（另见近期的教材和专著 [Bertsekas, 2012, 2019]）。

在本节中，我们为具有代价 (3.2) 的系统 (3.1) 介绍一种基本形式的 PI。该算法可追溯到 Leake 和 Liu [1967]，其收敛性在 Saridis 和 Lee [1979] 中得到证明。它被称为*精确策略迭代*，因为它使用了 (3.1) 中 $f$ 和 $g$ 的精确知识。

精确 PI 算法从一个初始策略 $u = \kappa_0(x)$ 开始，假设它是一个稳定化控制器。对于每个 $i \ge 0$，算法 3.1（精确策略迭代）重复以下两个步骤：

1. **（策略评估）** 通过求解以下方程计算策略 $\kappa_i$ 的值 $V_i(x)$
$$Q(x) + \kappa_i^T(x)R(x)\kappa_i(x) + \frac{\partial V_i}{\partial x}(x)(f(x) + g(x)\kappa_i(x)) = 0 \quad (3.8)$$
并满足对所有 $x \in A$，$V_i(x) = 0$。
2. **（策略改进）** 更新策略
$$\kappa_{i+1}(x) = -\frac{1}{2}R^{-1}g^T(x)\left(\frac{\partial V_i}{\partial x}(x)\right)^T. \quad (3.9)$$

**算法 3.1 精确策略迭代**

**输入：** $f, g, \kappa_0$
1: **重复**
2: &nbsp;&nbsp;&nbsp;&nbsp;计算满足 (3.8) 的 $V_i$
3: &nbsp;&nbsp;&nbsp;&nbsp;根据 (3.9) 更新 $\kappa_{i+1}$
4: &nbsp;&nbsp;&nbsp;&nbsp;$i = i + 1$
5: **直到** $V_i = V_{i-1}$

显然，策略迭代可以看作是对 HJB 方程 (3.5) 和最优控制器 (3.4) 解的逐次逼近。在其一般形式下，算法 3.1 由于几个原因计算价值有限。首先，求解 (3.8) 仍然很困难。事实上，它至少与为非线性系统 (3.6) 寻找 Lyapunov 函数一样困难，因为 $V_i$ 确实是系统 (3.6) 在 $\kappa = \kappa_i$ 时的 Lyapunov 函数。其次，严格来说，一个算法需要终止。由于连续空间的存在，这种逐次逼近不太可能在有限步内收敛。尽管有这些局限性，算法 3.1 具有相当大的理论价值，并且可以证明它渐近收敛到最优值 $V$ 和最优控制 $\kappa$。这总结在下面的定理中。我们需要以下技术性假设。

**假设 3.1** 我们假设以下条件成立：
1. 存在一个关于 $A$ 全局稳定的策略 $\kappa_0$，使得闭环系统
$$\dot{x} = f(x) + g(x)\kappa_0(x), \quad x(0) = x_0,$$
的解满足对所有 $x_0 \in \mathbb{R}^n$，$\|x(t)\|_A \to 0$。我们假设 $\kappa_0$ 是局部 Lipschitz 的。
2. HJB 方程 (3.5) 有一个二次连续可微的解 $V : \mathbb{R}^n \to \mathbb{R}$，该解关于 $A$ 是正定的且径向无界。
3. 算法 3.1（精确策略迭代）返回的函数序列 $\{V_i\}$ 是良定义的，在 $\mathbb{R}^n$ 上二次连续可微，并且额外满足 $\frac{\partial V_i}{\partial x_i}$ 在 $\mathbb{R}^n$ 的每个紧子集上一致收敛。

**注 3.2** 如果不要求 $\kappa$ 的连续可微性（和局部 Lipschitz 连续性），则 $V$ 和 $V_i$ 的二次连续可微性可以替换为连续可微性。给定满足假设 3.1(2) 的 $V$，根据定理 3.1，我们知道由 (3.4) 定义的 $u = \kappa(x)$ 使得闭环系统 (3.6) 的集合 $A$ 是 GUAS 的，并且它在以下意义下也是最优的：
$$J(x_0, \kappa(x(\cdot))) = V(x_0) = \min_{u(\cdot) \in \mathcal{K}(x_0)} J(x_0, u(\cdot)), \quad (3.10)$$
其中 $\mathcal{K}(x_0)$ 是 (3.1) 关于 $A$ 的稳定化控制器类。由此，我们可以立即看出满足假设 3.1(2) 的 $V$ 是唯一的。我们将这对函数记为 $V^*$ 和 $\kappa^*$。

在假设 3.1 下，我们证明算法 3.1 返回的 $\{V_i\}$ 和 $\{\kappa_i\}$ 分别收敛到 $V^*$ 和 $\kappa^*$，当 $i \to \infty$。

**定理 3.2** 假设假设 3.1 成立。那么算法 3.1（精确策略迭代）返回的序列 $\{V_i\}$ 和 $\{\kappa_i\}$ 满足：
1. 每个 $\kappa_i$ 使得集合 $A$ 对于闭环系统
$$\dot{x} = f(x) + g(x)\kappa_i(x)$$
是 GUAS 的。此外，我们有
$$J(x_0, \kappa_i(x(\cdot))) = V_i(x_0), \quad \forall x_0 \in \mathbb{R}^n,$$
这意味着对所有 $x \in \mathbb{R}^n$ 和所有 $i \geq 0$，$V^*(x) \leq V_i(x)$。
2. $V_i$ 是单调递减的，即对所有 $x \in \mathbb{R}^n$ 和 $i \geq 0$，$V_{i+1}(x) \leq V_i(x)$，并且当 $i \to \infty$ 时，对所有 $x \in \mathbb{R}^n$，$V_i(x) \to V^*(x)$ 且 $\kappa_i(x) \to \kappa^*(x)$。收敛在 $\mathbb{R}^n$ 的每个紧集上是一致的。

**证明：**
1. 我们通过归纳法证明这一点。假设 $u = k_i(x)$ 是全局稳定的，即在 $\kappa_i$ 下的闭环解当 $t \to \infty$ 时趋近于 $A$。令 $x(t)$ 表示这样一个解，且 $V_i$ 满足 (3.8)。我们有
$$V_i(x(t)) - V(x_0) = \int_0^t \frac{dV_i}{dx}(x(s))(f(x(s)) + g(x(s))\kappa_i(x(s)))ds$$
$$= - \int_0^t [Q(x(s)) + \kappa_i^T(x(s))R(x(s))\kappa_i(x(s))]ds,$$

令 $t \to \infty$，可得

$V_i(x_0) = J(x_0, \kappa_i)$。 (3.11)

由于 $\kappa_i$ 是全局稳定的，根据式 (3.10) 和 (3.11)，我们有

$V^*(x_0) = \min_{u(\cdot) \in \mathcal{K}(x_0)} J(x_0, u(\cdot)) \le J(x_0, \kappa_i) = V_i(x_0), \quad \forall x_0 \in \mathbb{R}^n$。

由于假设 $V^*$ 是径向无界且正定的，因此 $V_i$ 也具有这些性质。

根据式 (3.8)，我们有

$\frac{\partial V_i}{\partial x}(f(x) + g(x)\kappa_i(x)) = -Q(x) - \kappa_i^T(x)R(x)\kappa_i(x) \le -Q(x)$， (3.12)

该式是负定的。因此，根据定理 1.1，在闭环系统 $u = \kappa_i(x)$ 下，$A$ 是全局渐近稳定的 (GUAS)。

为了完成归纳，我们需要验证 $u = \kappa_{i+1}(x)$ 也是稳定的。

我们通过验证 $V_i$ 也是闭环系统在 $u = \kappa_{i+1}(x)$ 下的 Lyapunov 函数来证明这一点，其中 $u = \kappa_{i+1}(x)$ 由式 (3.9) 给出。考虑到式 (3.12) 以及 $u = \kappa_{i+1}(x)$ 使以下关于 $u$ 的二次函数最小化这一事实：

$\frac{\partial V_i}{\partial x}(f(x) + g(x)u) + Q(x) + u^T R(x)u$

我们有

$\frac{\partial V_i}{\partial x}(f(x) + g(x)\kappa_{i+1}(x))$

$\le \frac{\partial V_i}{\partial x}(f(x) + g(x)\kappa_i(x)) + \kappa_i^T(x)R(x)\kappa_i(x) - \kappa_{i+1}^T(x)R(x)\kappa_{i+1}(x)$

$\le -Q(x) - \kappa_i^T(x)R(x)\kappa_i(x) + \kappa_i^T(x)R(x)\kappa_i(x) - \kappa_{i+1}^T(x)R(x)\kappa_{i+1}(x)$

$\le -Q(x) - \kappa_{i+1}^T(x)R(x)\kappa_{i+1}(x)$ (3.13)

$\le -Q(x)$，

该式是负定的。根据定理 1.1，证明完成。

2. 对于每个 $i \ge 0$，根据式 (3.12) 和 (3.13)，我们有

$\frac{\partial V_i}{\partial x}(f(x) + g(x)\kappa_{i+1}(x)) \le \frac{\partial V_{i+1}}{\partial x}(f(x) + g(x)\kappa_{i+1}(x))$，

将闭环系统在 $u = \kappa_{i+1}(x)$ 下的解 $x(t)$ 代入，并在 $[0, t]$ 上积分，可得

$V_i(x(t)) - V_i(x_0) = \int_0^t \frac{\partial V_i}{\partial x}(x(s))(f(x(s)) + g(x(s))\kappa_{i+1}(x(s))) ds$

$\le \int_0^t \frac{\partial V_{i+1}}{\partial x}(x(s))(f(x(s)) + g(x(s))\kappa_{i+1}(x(s))) ds$

$= V_{i+1}(x(t)) - V_{i+1}(x_0)$。

令 $t \to \infty$，我们得到对于所有 $x_0 \in \mathbb{R}^n$，$V_i(x_0) \ge V_{i+1}(x_0)$。由于 $\{V_i(x)\}$ 单调递减且下界为 $V^*$，它逐点收敛到一个极限函数 $\overline{V}$。根据假设 3.1 以及关于函数序列一致收敛和微分的著名定理（参见 Rudin [1976] 中关于单变量情况的定理 7.17），$\{V_i\}$ 在 $\mathbb{R}^n$ 的任何紧集上一致收敛到 $\overline{V}$。此外，我们有

$$\frac{\partial \overline{V}}{\partial x} = \frac{\partial}{\partial x} \lim_{i \to \infty} V_i = \lim_{i \to \infty} \frac{\partial V_i}{\partial x}.$$

然后由式 (3.8) 和 (3.9) 可知，$\overline{V}$ 满足 HJB 方程 (3.5)。此外，由于 $\overline{V}$ 的下界是 $V^*$，因此它是正定且径向无界的。根据注释 3.2，通过唯一性论证，我们有 $\overline{V} = V^*$。

**注释 3.3** 虽然假设 3.1(3) 似乎不必要，但我们确实需要证明 $V_i$ 极限的梯度确实是 $V_i$ 梯度的极限。仅凭 $V_i$ 收敛（或一致收敛）到一个极限并不能保证这一点（参见 Saridis 和 Lee [1979] 中的分析）。例如，$f_n(x) = \frac{\sin(nx)}{n}$ 一致收敛到 $f = 0$。然而，$f'_n(x) = \cos(nx)$ 并不收敛。甚至可以构造一个具有此性质的单调递减序列，例如 $f_n(x) = \frac{\sin(4^n x) + 2}{4^n}$。通过利用 $V_i$ 是策略 $k_i$ 的值函数这一事实，即式 (3.11)，可以显式地写为：

$$V_i(x_0) = \int_0^\infty [Q(x(s)) + \kappa_i^T(x(s))R(x(s))\kappa_i(x(s))]ds.$$

在积分号下对初始条件 $x_0$ 求导，可能用于证明 $\left\{ \frac{\partial V_i}{\partial x} \right\}$ 在 $\mathbb{R}^n$ 的每个紧子集上一致收敛，或者直接收敛到 $\frac{\partial \overline{V}}{\partial x}$，其中 $\overline{V}$ 是 $\{V_i\}$ 的极限。可能需要对 $Q$ 和 $R$ 施加更强的正则性假设。幸运的是，对于线性系统，如第 3.2.1 节所示，验证假设 3.1 是直接的。

### 3.2.1 线性二次调节器

考虑线性时不变 (LTI) 系统

$$\dot{x} = Ax + Bu, \quad x(t_0) = x_0, \tag{3.14}$$

其代价函数为

$$J(x_0, u) = \int_0^\infty [x^T(t)Qx(t) + u^T(t)Ru(t)]dt, \tag{3.15}$$

其中 $Q \in \mathbb{R}^{n \times n}$ 和 $R \in \mathbb{R}^{m \times m}$ 都是对称正定矩阵。通常，我们将其记为 $Q > 0$ 和 $R > 0$。

精确策略迭代算法简化为以下特殊情况。从一个稳定的增益矩阵 $K_0 \in \mathbb{R}^{n \times m}$ 开始，使得 $A + BK_0$ 是 Hurwitz 的，对于每个 $i \geq 0$，算法执行以下操作：

1. （策略评估）通过求解以下方程计算对称正定矩阵 $P_i$
$$Q + K_i^T R K_i + P_i(A + BK_i) + (A + BK_i)^T P_i = 0. \tag{3.16}$$
2. （策略改进）更新策略
$$K_{i+1} = -R^{-1} B^T P_i. \tag{3.17}$$

我们注意到，式 (3.16) 和 (3.17) 分别直接蕴含了式 (3.8) 和 (3.9)，其中 $V_i(x) = x^T P_i x$。假设 3.1 可以很容易地验证如下：第 (1) 项源于 $K_0$ 是稳定的假设。第 (2) 项简化为代数 Riccati 方程 (ARE) (2.37)（此处回顾如下）具有唯一对称正定解的陈述：

$$Q + PA + A^T P - PBR^{-1} B^T P = 0,$$

根据注释 2.2，当且仅当 $(A, B)$ 可稳定且 $(A, Q)$ 可检测时，该 ARE 具有唯一的稳定解 $\overline{P}$，该解是对称半正定的。此外，根据命题 2.7，如果 $(A, Q)$ 可观测，则 $\overline{P}$ 也是正定的。由于我们假设 $Q > 0$，$(A, Q)$ 显然是可观测的。第 (3) 项源于式 (3.16) 简化为著名的 Lyapunov 方程，由于 $A + BK_i$ 是 Hurwitz 的且 $Q + K_i^T R K_i$ 是正定的，该方程具有唯一的正定解 $P_i$。如果我们能证明 $\{P_i\}$ 收敛，那么假设 3.1(3) 成立。上述算法总结在算法 3.2（LQR 的精确策略迭代）中。定理 3.2 限制在此设置下应保证当 $i \to \infty$ 时，$P_i \to \overline{P}$ 且 $K_i \to -R^{-1} B^T \overline{P}$。

**算法 3.2** LQR 的精确策略迭代

**输入：** $A, B, K_0$
1. **重复**
2. &nbsp;&nbsp;&nbsp;&nbsp;计算满足式 (3.16) 的 $P_i$
3. &nbsp;&nbsp;&nbsp;&nbsp;根据式 (3.17) 更新 $K_{i+1}$
4. &nbsp;&nbsp;&nbsp;&nbsp;$i = i + 1$
5. **直到** $P_i = P_{i-1}$

上述讨论总结为以下结果：

**推论 3.1** 假设 $(A, B)$ 可稳定，$Q > 0$，且 $R > 0$。假设存在 $K_0$ 使得 $A + BK_0$ 是 Hurwitz 的。令 $\{P_i\}$ 和 $\{K_i\}$ 由算法 3.2 返回。我们有
$$\lim_{i \to \infty} P_i = \overline{P}, \quad \lim_{i \to \infty} K_i = -R^{-1} B^T \overline{P},$$
其中 $\overline{P}$ 是 ARE (2.37) 的唯一对称正定解。

证明：这是定理 3.2 的直接推论，注意到 $V_i(x) = x^T P_i x$ 逐点收敛当且仅当 $\{P_i\}$ 收敛。然后验证了假设 3.1，结论由定理 3.2 得出。

## 3.3 具有未知动力学和函数近似的策略迭代

要应用算法 3.1 或 3.2 中的策略迭代，需要知道模型，即函数对 $(f, g)$ 或矩阵对 $(A, B)$。此外，对于非线性系统，我们可能无法精确表示值 $\{V_i\}$ 和控制器 $\{\kappa_i\}$。在本节和第 3.1 节中，我们介绍了 Jiang 和 Jiang [2012, 2014, 2017] 提出的方法，这些方法可以通过测量数据计算近似的值和控制，从而克服这些缺点。

为了避免直接使用动态模型 $(f, g)$，我们依赖于系统的一个初始稳定控制器 $\kappa_0$ 来生成测量数据，这些数据可用于迭代计算值函数 $\{V_i\}$ 和控制器 $\{\kappa_i\}$ 的近似值。我们假设 $\kappa_0$ 是局部 Lipschitz 的，并使闭环系统

$$\dot{x} = f(x) + g(x)\kappa_0(x) \quad (3.18)$$

全局渐近稳定，即满足假设 3.1(1)。为了有效地从数据中学习模型，通常通过以下方式向系统注入人工探索噪声 $\xi$

$$\dot{x} = f(x) + g(x)(\kappa_0(x) + \xi). \quad (3.19)$$

为了通过状态测量进行函数近似，我们应假设探索噪声信号类是有界的，并且存在一个紧集 $\Omega \subseteq \mathbb{R}^n$，该集合对于系统 (3.19) 是前向不变的。

实现无需精确模型和精确函数表示的策略迭代的主要技术假设总结如下：

**假设 3.2** 除了假设 3.1，我们还假设以下条件：

1. 存在一个紧集 $\Omega \subseteq \mathbb{R}^n$，该集合对于系统 (3.19) 在所使用的探索噪声信号类下是前向不变的。
2. 存在基函数的无限序列 $\{\phi_j(x)\}$ 和 $\{\psi_j(x)\}$，使得每个 $V_i(x)$ 和 $\kappa_{i+1}$（对于 $i \ge 0$）可以写成如下形式：
$$V_i(x) = \sum_{j=1}^{\infty} v_{ij} \phi_j(x), \quad \kappa_{i+1}(x) = \sum_{j=1}^{\infty} c_{ij} \psi_j(x), \quad \forall x \in \Omega.$$
我们假设这两个级数在 $\Omega$ 上一致收敛。

近似策略迭代算法可以如下获得：使用初始控制器 $\kappa_0$ 和探索噪声信号 $\xi$，我们可以在形如 $[t_k, t_k + \tau]$（$k = 1, 2, \dots, N$）的区间上收集状态测量值。为了避免直接在策略评估中使用模型信息时，我们将 (3.8) 替换为沿 $[t_k, t_k + \tau]$ 轨迹的积分形式：

$V_i(x(t_k + \tau)) - V_i(x(t_k))$
$= \int_{t_k}^{t_k+\tau} \frac{\partial V_i}{\partial x}(f(x) + g(x)(\kappa_0 + \xi))dt$
$= \int_{t_k}^{t_k+\tau} \frac{\partial V_i}{\partial x}(f(x) + g(x)\kappa_i)dt + \int_{t_k}^{t_k+\tau} \frac{\partial V_i}{\partial x}g(x)(\kappa_0 + \xi - u_i)dt$
$= \int_{t_k}^{t_k+\tau} [-Q(x) - \kappa_i^T(x)R(x)\kappa_i(x)]dt - 2 \int_{t_k}^{t_k+\tau} \kappa_{i+1}^T(x)R(x)\mu_i dt, \quad (3.20)$

其中 $\mu_i = \kappa_0 + \xi - \kappa_i$。在 (3.20) 中，我们在倒数第二个等式中使用了 $V_i$ 满足 (3.8) 的事实，并且根据 (3.9) 有 $\frac{\partial V_i}{\partial x}g(x) = -2\kappa_{i+1}^T R(x)$。这使我们能够消除对模型信息 $(f, g)$ 的依赖。

我们希望使用 (3.20) 来计算 $V_i$ 和 $\kappa_{i+1}$ 的近似值。这可以通过将 $V_i$ 和 $\kappa_{i+1}$ 替换为如下形式的函数近似来实现：

$\hat{V}_i(x) = \sum_{j=1}^p \hat{v}_{i,j} \phi_j(x), \quad \hat{\kappa}_{i+1}(x) = \sum_{j=1}^q \hat{c}_{i,j} \psi_j(x), \quad (3.21)$

其中系数 $\hat{v}_{i,j}$ 和 $\hat{c}_{i,j}$ 将使用 (3.20) 来确定。设 $\hat{\kappa}_i$ 已知。根据 $\hat{V}_i$ 和 $\hat{\kappa}_{i+1}$ 的定义，我们可以将 (3.20) 重写如下：

$\sum_{j=1}^p \hat{v}_{i,j} [\phi_j(x(t_k + \tau)) - \phi_j(x(t_k))]$
$= \int_{t_k}^{t_k+\tau} [-Q(x) - \hat{\kappa}_i^T R(x)\hat{\kappa}_i]dt - \sum_{j=1}^q \hat{c}_{i,j} \int_{t_k}^{t_k+\tau} 2\psi_j^T R(x)\hat{\mu}_i dt, \quad (3.22)$

其中 $\hat{\mu}_i = \kappa_0 + \xi - \hat{\kappa}_i$。这是一个关于未知数 $\{\hat{v}_{i,j}\}$ 和 $\{\hat{c}_{i,j}\}$ 的线性方程。由于在 $[t_k, t_k + \tau]$ 上收集的数据，其中 $k = 1, 2, \dots, N$，我们总共有 $N$ 个这样的方程。它们可以集体地重新表述为以下矩阵形式：

$\hat{W}_i \Phi_i = \Theta_i, \quad (3.23)$

其中

$\hat{W}_i = [\hat{v}_{i,1} \cdots \hat{v}_{i,p} \quad \hat{c}_{i,1} \cdots \hat{c}_{i,q}]$,
$\Phi_i = \begin{bmatrix} \phi_1(x(t_1 + \tau)) - \phi_1(x(t_1)) & \cdots & \phi_1(x(t_N + \tau)) - \phi_1(x(t_N)) \\ \vdots & \vdots & \vdots \\ \phi_p(x(t_1 + \tau)) - \phi_p(x(t_1)) & \cdots & \phi_p(x(t_N + \tau)) - \phi_p(x(t_N)) \\ \int_{t_1}^{t_1+\tau} 2\psi_1^T R(x)\hat{\mu}_i dt & \cdots & \int_{t_N}^{t_N+\tau} 2\psi_1^T R(x)\hat{\mu}_i dt \\ \vdots & \vdots & \vdots \\ \int_{t_1}^{t_1+\tau} 2\psi_q^T R(x)\hat{\mu}_i dt & \cdots & \int_{t_N}^{t_N+\tau} 2\psi_q^T R(x)\hat{\mu}_i dt \end{bmatrix}$

以及

$$\Theta_i = \left[\int_{t_1}^{t_1+\tau}[-Q(x) - \hat{\kappa}_i^T R(x)\hat{\kappa}_i]dt \cdots \int_{t_N}^{t_N+\tau}[-Q(x) - \hat{\kappa}_i^T R(x)\hat{\kappa}_i]dt\right].$$

注意 $W_i \in \mathbb{R}^{1 \times (p+q)}$, $\Phi \in \mathbb{R}^{(p+q) \times N}$, 和 $\Theta \in \mathbb{R}^{1 \times N}$ 的维度。系数 $W_i$ 可以确定为最小化残差误差的最小二乘解：

$$\hat{W}_i = \arg \min_{W \in \mathbb{R}^{1 \times (p+q)}} \|W\Phi_i - \Theta_i\|^2. \tag{3.24}$$

虽然这可能产生多个解，但任何一个解都足以满足我们最小化残差误差欧几里得范数的目的。通常，一个这样的最小化解由 $\hat{W}_i = \Theta_i \Phi_i^+$ 给出，其中 $\Phi_i^+$ 是 Moore-Penrose 伪逆。如果 $\Phi_i$ 具有满行秩 $p+q$，则 $\hat{W}_i$ 可以由 $\hat{W}_i = \Theta_i \Phi_i^T (\Phi_i \Phi_i^T)^{-1}$ 唯一确定，其中 $\Phi_i^T (\Phi_i \Phi_i^T)^{-1}$ 是一个右逆，与 Moore-Penrose 伪逆 $\Phi_i^+$ 一致。以下假设以稍强的形式阐明了这个满行秩假设。

### 假设 3.3
存在某个 $\rho > 0$，使得对于任意 $p \geq 1$, $q \geq 1$, 和 $i \geq 0$，存在一个 $N \geq 1$ 使得
$$\frac{1}{N} \Phi_i \Phi_i^T - \rho I_{p+q} \geq 0.$$

### 定理 3.3
假设假设 3.1、3.2 和 3.3 成立。给定 $\kappa_0$，令 $\{V_i\}_{i=0}^\infty$ 和 $\{\kappa_{i+1}\}_{i=0}^\infty$ 使用 (3.8) 和 (3.9) 获得。对于任意 $i \geq 0$ 和 $\varepsilon > 0$，我们可以选择足够大的 $p \geq 1$ 和 $q \geq 1$ 使得
$$|\hat{V}_i(x) - V_i(x)| \leq \varepsilon, \quad |\hat{\kappa}_{i+1}(x) - \kappa_{i+1}(x)| \leq \varepsilon, \quad \forall x \in \Omega,$$
其中 $\{\hat{V}_i\}$ 和 $\{\hat{\kappa}_{i+1}\}_{i=0}^\infty$ 使用 (3.24) 更新，且 $\hat{\kappa}_0 = \kappa_0$。

**证明：** 我们通过归纳法证明。对于 $i = 0$，我们有 $\hat{\kappa}_0 = \kappa_0$。令
$$V_0(x) = \sum_{j=1}^\infty v_{0,j} \phi_j(x), \quad \kappa_1(x) = \sum_{j=1}^\infty c_{0,j} \psi_j(x), \quad \forall x \in \Omega.$$
对于每个 $k \in \{1, \dots, N\}$，根据 (3.20)，我们有
$$\sum_{j=1}^\infty v_{0,j} [\phi_j(x(t_k + \tau)) - \phi_j(x(t_k))]$$
$$= \int_{t_k}^{t_k+\tau} [-Q(x) - \hat{\kappa}_0^T R(x)\hat{\kappa}_0]dt - \sum_{j=1}^\infty c_{0,j} \int_{t_k}^{t_k+\tau} 2\psi_j^T R(x)\hat{\kappa}_0 dt, \tag{3.25}$$

其中 $\hat{\mu}_0 = \kappa_0 - \hat{\kappa}_0 + \xi = \xi$，可以重写如下：

$$\sum_{j=1}^{p} v_{0,j} [\phi_j(x(t_k + \tau)) - \phi_j(x(t_k))] + \sum_{j=1}^{q} c_{0,j} \int_{t_k}^{t_k+\tau} 2\psi_j^T R(x) \hat{\mu}_0 dt + \int_{t_k}^{t_k+\tau} [Q(x) + \hat{\kappa}_0^T R(x) \hat{\kappa}_0] dt = \sum_{j=p+1}^{\infty} v_{0,j} [\phi_j(x(t_k + \tau)) - \phi_j(x(t_k))] - \sum_{j=q+1}^{\infty} c_{0,j} \int_{t_k}^{t_k+\tau} 2\psi_j^T R(x) \hat{\mu}_0 dt := \delta_{0,k}.$$

用矩阵形式，我们可以写成

$$W_0 \Phi_0 - \Theta_0 = \Delta_0,$$

其中

$$W_0 = [v_{0,1} \cdots v_{0,p} \quad c_{0,1} \cdots c_{0,q}], \quad \Delta_0 = [\delta_{0,1} \cdots \delta_{0,N}].$$

写成

$$\tilde{W}_0 \Phi_0 - \Theta_0 = \Xi_0.$$

由于 $\tilde{W}_0$ 是由 (3.24) 给出的最小二乘解，我们有 $\|\Xi_0\|^2 \leq \|\Delta_0\|^2$。由此可得

$$\|(W_0 - \tilde{W}_0)\Phi_0\|^2 = (W_0 - \tilde{W}_0)\Phi_0 \Phi_0^T (W_0 - \tilde{W}_0)^T = \|\Delta_0 - \Xi_0\|^2 \leq 4\|\Delta_0\|^2,$$

根据假设 3.3，这意味着

$$\|W_0 - \tilde{W}_0\|^2 \leq \frac{4\|\Delta_0\|^2}{N\rho} \leq \frac{4 \max_{1 \leq k \leq N} \delta_{0,k}^2}{\rho}.$$

我们有 $\lim_{p,q \to \infty} \delta_{0,k} = 0$ 在 $k$ 上一致成立，这源于

$$\sum_{j=p+1}^{\infty} v_{0,j} \phi_j(x) \to 0, \quad \sum_{j=q+1}^{\infty} c_{0,j} \psi_j(x) \to 0$$

当 $p, q \to \infty$ 时在 $\Omega$ 上一致成立。由此以及 $\{\phi_j(x)\}$ 在 $\Omega$ 上一致有界的事实，可得

$$|V_0(x) - \hat{V}_0(x)| = \left| \sum_{j=1}^{p} (v_{0,j} - \hat{v}_{0,j}) \phi_j(x) + \sum_{j=p+1}^{\infty} v_{0,j} \phi_j(x) \right| \leq \sum_{j=1}^{p} |v_{0,j} - \hat{v}_{0,j}| |\phi_j(x)| + \left| \sum_{j=p+1}^{\infty} v_{0,j} \phi_j(x) \right| \leq \frac{\epsilon}{2} + \frac{\epsilon}{2} = \epsilon, \quad \forall x \in \Omega,$$

前提是 $p$ 和 $q$ 选择得足够大。类似地，我们得到 $|\kappa_i(x) - \hat{\kappa}_i(x)| \leq \epsilon$。

现在，假设结论对某个 $i - 1 \geq 0$ 成立。类似于 (3.25) 和 (3.26)，我们得到

$$\sum_{j=1}^{\infty} v_{i,j} [\phi_j(x(t_k + \tau)) - \phi_j(x(t_k))]$$
$$= \int_{t_k}^{t_k+\tau} [-Q(x) - \hat{\kappa}_i^T R(x) \hat{\kappa}_i] dt - \sum_{j=1}^{\infty} c_{i+1,j} \int_{t_k}^{t_k+\tau} 2\psi_j^T R(x) \hat{\mu}_i dt$$
$$+ \int_{t_k}^{t_k+\tau} \frac{\partial V_i}{\partial x} g(x)(\hat{\kappa}_i - \kappa_i) dt + \int_{t_k}^{t_k+\tau} [\hat{\kappa}_i^T R(x) \hat{\kappa}_i - \kappa_i^T R(x) \kappa_i] dt, \quad (3.27)$$

其中 $\hat{\mu}_i = \kappa_0 - \hat{\kappa}_i + \xi$，以及

$$\sum_{j=1}^{p} v_{i,j} [\phi_j(x(t_k + \tau)) - \phi_j(x(t_k))]$$
$$+ \sum_{j=1}^{q} c_{i+1,j} \int_{t_k}^{t_k+\tau} 2\psi_j^T R(x) \hat{\mu}_i dt + \int_{t_k}^{t_k+\tau} [Q(x) + \hat{\kappa}_i^T R(x) \hat{\kappa}_i] dt$$
$$= \delta_{i,k} + \gamma_{i,k}. \quad (3.28)$$

其中

$$\delta_{i,k} = \sum_{j=p+1}^{\infty} v_{i,j} [\phi_j(x(t_k + \tau)) - \phi_j(x(t_k))] - \sum_{j=q+1}^{\infty} c_{i+1,j} \int_{t_k}^{t_k+\tau} 2\psi_j^T R(x) \hat{\mu}_i dt,$$

以及

$$\gamma_{i,k} = \int_{t_k}^{t_k+\tau} \frac{\partial V_i}{\partial x} g(x)(\hat{\kappa}_i - \kappa_i) dt + \int_{t_k}^{t_k+\tau} [\hat{\kappa}_i^T R(x) \hat{\kappa}_i - \kappa_i^T R(x) \kappa_i] dt.$$

使用与基础情况相同的论证，我们有

$$\|W_i - \hat{W}_i\|^2 \leq \frac{4\|\Delta_i + \Gamma_i\|^2}{N\rho} \leq \frac{8(\max_{1 \leq k \leq N} \delta_{i,k}^2 + \max_{1 \leq k \leq N} \gamma_{i,k}^2)}{\rho},$$

其中

$$W_i = [v_{i,1} \cdots v_{i,p} \quad c_{i,1} \cdots c_{i,q}], \quad \Delta_i = [\delta_{i,1} \cdots \delta_{i,N}],$$
$$\Gamma_i = [\gamma_{i,1} \cdots \gamma_{i,N}].$$

我们有 $\lim_{p,q \to \infty} \delta_{i,k} = 0$ 在 $k$ 上一致成立，如前所述，并且 $\lim_{p,q \to \infty} \gamma_{i,k} = 0$ 在 $k$ 上一致成立，这源于归纳假设。我们现在可以用同样的方式证明结论对 $i$ 成立。$\blacksquare$

直观地说，上述定理表明，如果我们选择足够多的基函数并获得足够丰富的测量数据，使得假设3.3成立，那么我们就可以以任意精度逼近从精确策略迭代算法3.1中获得的值函数$\{V_i\}$和控制器$\{\kappa_i\}$。

### 3.3.1 未知动力学的线性二次调节器

在本节中，我们讨论针对未知动力学线性系统的近似策略迭代的特殊情况 [Jiang and Jiang, 2012]。我们回顾LTI系统

$\dot{x} = Ax + Bu, \quad x(t_0) = x_0, \qquad (3.29)$

其代价为

$J(x_0, u) = \int_0^\infty [x^T(t)Qx(t) + u^T(t)Ru(t)]dt, \qquad (3.30)$

其中 $Q > 0$ 且 $R > 0$。令 $K_0$ 满足 $A + BK_0$ 是Hurwitz的。

如第3.2.1节所述，在这种情况下，$V_i(x) = x^T P_i x$ 且 $\kappa(x) = K_i x$，其中 $P_i \in \mathbb{R}^{n \times n}$ 是对称正定矩阵，$K_i \in \mathbb{R}^{n \times m}$。策略迭代简化为通过依次求解Lyapunov方程(3.16)来计算 $P_i$，并根据(3.17)更新 $K_i$。

二次函数 $V_i(x) = x^T P_i x$ 可以使用向量化技巧写成基函数的有限线性组合：

$V_i(x) = x^T P_i x = \text{vec}(P_i)^T (x \otimes x), \qquad (3.31)$

其中 $\text{vec}(\cdot)$ 是将矩阵按列堆叠成列向量的*向量化*操作，$\otimes$ 是*Kronecker积*。显然，$\text{vec}(P_i)^T$ 是一个行向量，而 $x \otimes x$ 是一个包含所有系数为1的二次和线性单项式的列向量，这些单项式由 $x$ 的分量构成。类似地，我们可以写出

$x^T K_i^T = \text{vec}(K_i)^T (x \otimes I_m). \qquad (3.32)$

利用(3.31)和(3.32)，(3.22)可以写成如下形式：

$\text{vec}(P_i)^T (x(t_k + \tau) \otimes x(t_k + \tau) - x(t_k) \otimes x(t_k))$
$= \int_{t_k}^{t_k+\tau} x^T [-Q - K_i^T R K_i] x dt - \text{vec}(K_{i+1})^T \int_{t_k}^{t_k+\tau} 2(x \otimes I_m) R \mu_i dt, \qquad (3.33)$

其中 $\mu_i = (K_0 x - K_i x + \xi)$。注意，由于 $P_i$ 和 $K_{i+1}$ 具有有限数量的未知数，我们的目标是精确求解它们，而不是像非线性情况那样进行近似。类似于(3.23)，我们将所有 $N$ 个关于 $\text{vec}(P_i)$ 和 $\text{vec}(K_{i+1})$ 中未知数的方程写成矩阵形式如下：

$[\text{vec}(P_i) \quad \text{vec}(K_{i+1})] \Phi_i = \Theta_i, \qquad (3.34)$

其中

$$\Phi_i = \left[ \begin{array}{ccc} x(t) \otimes x(t)|_{t_1}^{t_1+\tau} & \cdots & x(t) \otimes x(t)|_{t_N}^{t_N+\tau} \\ \int_{t_1}^{t_1+\tau} 2(x \otimes I_m)R\mu_i dt & \cdots & \int_{t_N}^{t_N+\tau} 2(x \otimes I_m)R\mu_i dt \end{array} \right],$$

且

$$\Theta_i = \left[ \int_{t_1}^{t_1+\tau} x^T[-Q - K_i^T R K_i]x dt \quad \cdots \quad \int_{t_k}^{t_k+\tau} x^T[-Q - K_i^T R K_i]x dt \right].$$

注意 $\Phi_i$ 的维度是 $(n^2 + mn) \times N$。显然，如果 $\text{rank}(\Phi) = n^2 + mn$，那么总共包含 $n^2 + mn$ 个未知数的 $\text{vec}(P_i)$ 和 $\text{vec}(K_{i+1})$ 可以被唯一确定。仔细观察方程会发现，由于 $P_i$ 的对称性，实际上只有 $\frac{n(n+1)}{2} + mn$ 个未知数。$\text{vec}(P_i)$ 中重复未知数的位置恰好对应于 $\Phi_i$ 中的重复行。因此，有意义的秩条件是 $\text{rank}(\Phi_i) = \frac{n(n+1)}{2} + mn$。一旦满足此条件，我们就知道(3.34)有唯一的一组解 $(P_i, K_{i+1})$。不可能出现不一致的情况，因为我们知道 $P_i$ 可以从Lyapunov方程(3.16)中唯一求解，而 $K_{i+1}$ 可以从(3.17)中确定。

这总结在以下结果中，它直接由推论3.1得出。

> **推论 3.2** 令 $K_0$ 使得 $A + BK_0$ 是Hurwitz的。假设对于每个 $i \ge 0$，(3.34)中的 $\Phi_i$ 满足 $\text{rank}(\Phi_i) = \frac{n(n+1)}{2} + mn$。那么对于每个 $i \ge 0$，$(P_i, K_{i+1})$ 被唯一确定。此外，

$$\lim_{i \to \infty} P_i = \overline{P}, \quad \lim_{i \to \infty} K_i = -R^{-1}B^T\overline{P},$$

其中 $\overline{P}$ 是ARE (2.37)的唯一对称正定解。

## 3.4 总结

策略迭代是一种流行的强化学习技术。在本章中，我们讨论了用于连续控制问题的策略迭代方法。我们表明，对于控制仿射且具有二次型控制代价的系统，可以利用HJB方程设计策略迭代算法，以迭代方式改进稳定控制器相对于代价泛函的性能。在非线性情况下，非线性HJB方程在策略评估的每次迭代中被简化为一个线性偏微分方程(PDE)。这一结果可追溯至Milshtein [1964]、Vaisbord [1963]、Leake and Liu [1967]以及Saridis and Lee [1979]。Beard [1995]开发了一个计算框架。在线性情况下，HJB方程被简化为一个ARE。ARE的解可以通过迭代求解Lyapunov方程来近似，这些方程依次改进二次值函数。该算法被称为Kleinman算法 [Kleinman, 1968]。第3.3节基于Jiang and Jiang [2012]、Jiang and Jiang [2014]和Jiang and Jiang [2017]的近期工作，其中通过从测量数据中同时确定对 $(V_i, \kappa_{i+1})$ 或 $(P_i, K_{i+1})$，规避了早期算法 [Milshtein, 1964; Vaisbord, 1963; Leake and Liu, 1967; Kleinman, 1968; Saridis and Lee, 1979] 对模型信息的依赖。这扩展了Vrabie and Lewis [2009]和Bhasin et al. [2013]的部分工作，这些工作部分需要模型信息（更具体地说，是 $g$ 和 $B$）。我们不打算提供连续控制问题强化学习的全面概述。读者可以参考Jiang and Jiang [2017]、Kamalapurkar et al. [2018]、Vamvoudakis et al. [2021]、Lewis et al. [2012]、Busoniu et al. [2017]以及Lewis and Liu [2013]及其参考文献。

## 参考文献

Randal Winston Beard. *Improving the Closed-Loop Performance of Nonlinear Systems*. PhD thesis, Rensselaer Polytechnic Institute, 1995.

Richard E. Bellman. *Dynamic Programming*. Princeton University Press, 1957.

Dimitri P. Bertsekas. *Dynamic Programming and Optimal Control: Volume I*, volume 1. Athena Scientific, 2012.

Dimitri P. Bertsekas. *Reinforcement Learning and Optimal Control*. Athena Scientific, 2019.

Shubhendu Bhasin, Rushikesh Kamalapurkar, Marcus Johnson, Kyriakos G. Vamvoudakis, Frank L. Lewis, and Warren E. Dixon. A novel actor-critic-identifier architecture for approximate optimal control of uncertain nonlinear systems. *Automatica*, 49(1):82–92, 2013.

Lucian Busoniu, Robert Babuska, Bart De Schutter, and Damien Ernst. *Reinforcement Learning and Dynamic Programming Using Function Approximators*. CRC Press, 2017.

Ronald A. Howard. *Dynamic Programming and Markov Process*. MIT Press, 1960.

Yu Jiang and Zhong-Ping Jiang. Computational adaptive optimal control for continuous-time linear systems with completely unknown dynamics. *Automatica*, 48(10):2699–2704, 2012.

Yu Jiang and Zhong-Ping Jiang. Robust adaptive dynamic programming and feedback stabilization of nonlinear systems. *IEEE Transactions on Neural Networks and Learning Systems*, 25(5):882–893, 2014.

Yu Jiang and Zhong-Ping Jiang. *Robust Adaptive Dynamic Programming*. John Wiley & Sons, 2017.

Rushikesh Kamalapurkar, Patrick Walters, Joel Rosenfeld, and Warren Dixon. *Reinforcement Learning for Optimal Feedback Control*. Springer, 2018.

David Kleinman. On an iterative technique for Riccati equation computations. *IEEE Transactions on Automatic Control*, 13(1):114–115, 1968.

R. J. Leake and Ruey-Wen Liu. Construction of suboptimal control sequences. *SIAM Journal on Control*, 5(1):54–63, 1967.

Frank L. Lewis and Derong Liu. *Reinforcement Learning and Approximate Dynamic Programming for Feedback Control*. John Wiley & Sons, 2013.

Frank L. Lewis, Draguna Vrabie, and Vassilis L Syrmos. *Optimal Control*. John Wiley & Sons, 2012.

G. N. Milshtein. Successive approximations for solution of one optimal problem. *Automation and Remote Control*, 25(3):298–306, 1964.

Walter Rudin. *Principles of Mathematical Analysis*. McGraw-Hill, 3rd edition, 1976.

George N. Saridis and Chun-Sing G. Lee. An approximation theory of optimal control for trainable manipulators. *IEEE Transactions on Systems, Man, and Cybernetics*, 9(3):152–159, 1979.

Richard S. Sutton and Andrew G. Barto. *Reinforcement Learning: An Introduction*. MIT Press, 2018.

E. M. Vaisbord. Concerning an approximate method for optimum control synthesis. *Avtomatika i Telemekhanika*, 24(12):1626–1632, 1963.

Kyriakos G. Vamvoudakis, Yan Wan, Frank L. Lewis, and Derya Cansever. *Handbook of Reinforcement Learning and Control*. Springer, 2021.

Draguna Vrabie and Frank Lewis. Neural network approach to continuous-time direct adaptive optimal control for partially unknown nonlinear systems. *Neural Networks*, 22(3):237–246, 2009.

# 4 动态模型的学习

我们将在后续章节讨论的基于模型的强化学习技术，依赖于识别系统的动态模型。*系统辨识*可以定义为一组技术，用于根据观测和我们对系统的先验知识，获取动态系统的模型。在实践中，所获得的模型几乎总是只代表真实系统的一个近似。本章将简要介绍此类近似技术。

### 4.1 引言

#### 4.1.1 自治系统

考虑由下式给出的自治系统
$$\dot{x} = f(x), \tag{4.1}$$
其中 $x \in D \subseteq \mathbb{R}^n$ 且 $f : D \to \mathbb{R}^n$。假设在时刻 $\{t_k\}$ 可获得一系列状态测量值（或采样状态）$\{x_k\}$，其中 $k = 0, 1, \ldots, N_s$，$N_s$ 表示采样总数。

#### 4.1.2 控制系统

虽然本章主要介绍自治系统 (4.1) 的学习算法，但类似的技术也可用于辨识控制系统，但需要考虑一些将在第 4.3.3 节更详细讨论的因素。为此，我们考虑一般的控制仿射系统
$$\dot{x} = f(x) + g(x)u, \tag{4.2}$$
其中 $u \in U \subseteq \mathbb{R}^m$，$f : D \rightarrow \mathbb{R}^n$，且 $g : D \rightarrow \mathbb{R}^{n \times m}$。我们假设在不同时刻 $\{t_k\}$ 可获得采样控制量 $\{u_k\}$ 以及状态测量值 $\{x_k\}$。

本章的目标是学习一个能最好拟合训练数据的模型，更重要的是，该模型能用于高效预测系统在未见数据点上的行为。实现这一目标有两个关键要素：数据收集和模型选择。尽管这两个要素的作用及其相互关系可能看似简单，但识别出高效学习现实世界过程所需的属性是一项具有挑战性的任务。应用中的各种约束可能会使选择合适的模型变得复杂。在强化学习环境中，这项任务变得更具挑战性，因为数据需要额外获取，而并非一开始就现成提供。

在第 4.2 节，我们将重点介绍模型选择和数据收集中的主要关注点。此外，我们将讨论并比较文献中存在的主要技术。

### 4.2 模型选择

根据数据可用性和计算资源，选择拟合数据的模型存在不同的选项。本节，我们将对不同的模型进行分类，并讨论它们的优缺点。

#### 4.2.1 灰箱 vs. 黑箱

在白箱方法中，物理定律被用于直接推导定义系统的方程组。辨识技术大致可分为两个不同的类别。一方面，在灰箱辨识中，只有模型的结构是已知的，而存在一些未知或不确定的参数需要通过观测来估计。因此，所假设的结构可能是具有不确定参数的白箱辨识的结果。另一方面，黑箱技术使用一种与系统底层物理定律和关系无关的通用参数化方法 [Keesman, 2011]。

#### 4.2.2 参数化 vs. 非参数化

动态系统的学习采用了各种监督方法。通常，它们可以分为具有根本差异的两大类技术。

在参数化方法中，参数被认为是建立模型最重要的因素。因此，首先需要决定模型如何参数化。然后，提出一种更新参数以最好描述数据的技术。此类技术通常在模型中包含有限数量的参数。因此，它可以被视为实时学习的轻量级候选方案。正因如此，它们是大多数自适应控制技术的首选。线性和非线性回归技术是参数化学习类型的一些例子。

使参数化模型更合适的另一个因素是其可解释性。这是模型简洁性的结果，与非参数化模型相当大的规模形成对比，后者无法被人类直接阅读和解释。这一优势也为基于所学模型开发分析框架提供了机会。

另一方面，非参数化模型直接依赖数据来学习未知过程。要么使用任何单个样本作为模型的基础，要么所使用的参数数量极其庞大以至于无法追踪。一个很好的例子是高斯过程，它使用数据获得贝叶斯推断。此类模型的概率特性有助于更高效的预测，同时也可以获得关于预测置信度的信息。此类方法的另一个优势是，它们允许通过在不同情况下选择各种核函数来融入用户知识。然而，几乎所有的非参数化技术在数据规模增大时都会遇到困难。因此，如果需要考虑大量数据点，此类方法无法很好地扩展。

事实上，如果假设存在一个模型谱系，那么小型参数化模型和大型非参数化模型构成了两个极端情况。在这个范围内，不同的神经网络大多处于中间位置，具体取决于它们的规模。通常，神经网络包含许多权重和偏置，它们在决定计算复杂性方面起主要作用。然而，考虑到它们的复杂性并不随所用样本数量的增加而增加，人们仍然可以将它们视为参数化模型。另一方面，随着它们变得更深更宽，权重和偏置的数量往往会变得极其庞大，以至于从参数角度看待模型不再有任何优势。在这种情况下，可以选择将它们视为非参数化模型。

图 4.1 展示了模型的主要类别及一些示例。此外，我们对这些技术的复杂性进行了总体比较，为了公平比较，还需要考虑数据的规模。

接下来，我们将回顾一些通过观测更新参数化模型的知名技术。

54 | 4 动态模型的学习

![](img/480ea1caf78525c9287e88962cb6abe4_91_0.png)

### 4.3 参数化模型

考虑自治系统 (4.1)。给定测量值 $x_k$，可以通过沿序列的数值微分技术获得 $\tilde{x}_k$ 作为 $\dot{x}_k$ 的近似。为此，文献中存在不同的方法，用于从等间距或不等间距的数据序列中获得精确的导数，例如参见 Li [2005]。

现在我们拥有 $N_s$ 个 $x_k$ 的样本及其对应的 $\tilde{x}_k$，可以选择一个参数化模型来拟合收集到的数据：

$\dot{x} = \hat{f}_w(x) + e, \quad (4.3)$

其中 $w$ 代表待训练的参数集，$\hat{f}_w(x)$ 是 $f(x)$ 的近似，$e$ 是预测误差。

#### 4.3.1 基函数表示的模型

模型的一种流行配置是通过一些可微基函数的线性组合获得。这是因为其对参数的线性依赖性为训练参数提供了灵活性。此外，所获得的模型可以轻松处理，用于进一步的系统设计和分析：

$\dot{x} = w\Phi(x) + e, \quad (4.4)$

其中 $w \in \mathbb{R}^{n \times p}$ 是权重矩阵，$\Phi : D \rightarrow \mathbb{R}^p$ 是基函数向量，$e$ 是预测误差。

### 4.3.2 数据收集

本章讨论的学习技术与常规机器学习技术的一个对比特性在于数据的动态性。因此，如果学习算法需要一批输入-输出样本，那么我们最多只能随着样本随时间可用而逐步增长数据集。

为此，我们保存由采样导数和在状态测量处评估的基函数组成的数据，如下所示：

$$\dot{X} = [\dot{x}_1 \quad \dot{x}_2 \quad \dots \quad \dot{x}_{N_s}]_{n \times N_s},$$
$$\Psi = [\Phi(x_1) \quad \Phi(x_2) \quad \dots \quad \Phi(x_{N_s})]_{p \times N_s}, \tag{4.5}$$
其中每一列对应一个样本，$N_s$ 表示样本总数。

### 4.3.3 控制系统的学习

为了强化学习的目的，我们需要学习一个控制系统，而不是自主系统 (4.1)。因此，基于此开发的参数化模型 (4.4) 和算法不能直接使用。

因此，我们需要在模型更新过程中引入控制量的测量。在参数化模型更新中，这可以通过包含关于控制输入的基函数来实现。假设控制仿射系统 (4.2)，可以选择基向量为

$$\Phi^u(x, u) = \begin{bmatrix} \Phi_0(x) \ \Phi_1(x)u_1 \ \vdots \ \Phi_m(x)u_m \end{bmatrix},$$

其中 $u_j \in \mathbb{R}$ 和 $\Phi_j(x)$ 分别是控制输入和针对 $j = 1, \dots, m$ 选择的关于 $x$ 的某些基向量。然后，假设控制输入也可以像状态一样在任何时间采样，现在可以按以下顺序存储数据：

$$\dot{X}^u = [\dot{x}_1 \quad \dot{x}_2 \quad \dots \quad \dot{x}_{N_s}]_{n \times N_s},$$
$$\Psi^u = [\Phi(x_1, u_1) \quad \Phi(x_2, u_2) \quad \dots \quad \Phi(x_{N_s}, u_{N_s})]_{p \times N_s},$$
其中每一列对应一个样本。

通过在基向量中进行这样的修改，并相应地在数据集 (4.5) 中进行修改，我们可以实现所提出的算法来获得控制系统的估计。然而，在实践中，系统的有效估计还取决于数据的质量，这将在第 4.4 节中讨论。

## 4.4 参数化学习算法

### 4.4.1 最小二乘法

让我们考虑误差的平方，假设以下损失函数：

$$J(w) = \frac{1}{2} \sum_{i=1}^{N_s} e_i^T e_i,$$

其中 $e_i$ 表示每个样本产生的误差。根据 (4.4)，$J$ 是 $w$ 的二次函数。让我们考虑关于误差的每个第 $j$ 个分量的问题。那么，为了最小化损失，我们对参数的第 $j$ 行（记为 $w_j$）取梯度，如下所示：

$$\frac{\partial}{\partial w_j} J(w_j) = \frac{\partial}{\partial w_j} \left( \frac{1}{2} \sum_{i=1}^{N_s} e_{ij}^T e_{ij} \right)$$
$$= \frac{\partial}{\partial w_j} \left( \frac{1}{2} \sum_{i=1}^{N_s} (\dot{x}_{ij} - w_j \Phi(x_i))^T (\dot{x}_{ij} - w_j \Phi(x_i)) \right)$$
$$= \sum_{i=1}^{N_s} (w_j \Phi(x_i) - \dot{x}_{ij}) \Phi(x_i)^T$$
$$= w_j \sum_{i=1}^{N_s} \Phi(x_i) \Phi(x_i)^T - \sum_{i=1}^{N_s} \dot{x}_{ij} \Phi(x_i)^T$$
$$= 0,$$

其中应注意，由于 $e_{ij}$ 对参数的线性依赖性，关于参数矩阵的偏导数以回归向量 $\Phi(x)$ 的形式给出。现在，通过求解参数方程，我们可以获得对应于 (4.4) 中动态 $\dot{x}_j$ 的参数第 $j$ 行的估计，如下所示：

$$\hat{w}_j = \left( \sum_{i=1}^{N_s} \dot{x}_{ij} \Phi(x_i)^T \right) \left( \sum_{i=1}^{N_s} \Phi(x_i) \Phi(x_i)^T \right)^{-1}.$$

现在，如果我们一起考虑所有行 $j = 1, \dots, n$，我们可以写出参数矩阵 $w$ 的估计关系，如下所示：

$$\hat{w} = \left( \sum_{i=1}^{N_s} \dot{x}_i \Phi(x_i)^T \right) \left( \sum_{i=1}^{N_s} \Phi(x_i) \Phi(x_i)^T \right)^{-1}.$$

因此，对于参数的任何更新，都需要处理批量收集的所有数据。或者，如果数据以格式 (4.5) 准备，则所有这些计算都可以以矩阵形式完成。通过这种方式，权重可以通过矩阵乘法和伪逆 $\Psi^\dagger = \Psi^T (\Psi\Psi^T)^{-1}$ 简单地获得，即

$$\hat{w} = \hat{X}\Psi^\dagger.$$

然而，计算复杂度仍然没有改善，因为它由样本数量决定。

### 算法 4.1 最小二乘回归

1: 数据：$\Psi, \hat{X}$
2: 输出：$\hat{w}$
3: $\hat{w} \leftarrow \hat{X}\Psi^T (\Psi\Psi^T)^{-1}$

### 4.4.2 递归最小二乘法

最小二乘 (LS) 回归是一种在数据批量提供时拟合模型的有效技术。然而，在强化学习设置中，这不是一个选项，因为样本是在线方案中一个接一个收集的。或者，人们可以构建一个从第一个样本到第 $N_s$ 个样本的递增样本列表，其中每一步都运行批量 LS 来更新参数。当 $N_s$ 不大时，这种技术可能适用。否则，计算复杂度将随每次观测快速增长，使得计算在实时中不可行。

另一种选择是获得递归参数更新，其中每个样本可以单独处理。通过这种方式，在参数初始化之后，每次进行的观测都可以独立更新参数。因此，对于学习的任何步骤，复杂度将保持不变。稍后，在仿真结果中，比较将展示这些算法的差异。

为了实现递归算法，让我们从批量模式获得的公式 (4.6) 开始。这一次，我们首先不假设样本列表的可用性。相反，我们考虑步骤 $k \in \{1, 2, \dots, N_s\}$ 并获得 (4.6) 的逐步变体，如下所示：

$$\hat{w}_k = \left( \sum_{i=1}^k \dot{x}_i \Phi(x_i)^T \right) \left( \sum_{i=1}^k \Phi(x_i) \Phi(x_i)^T \right)^{-1}. \tag{4.7}$$

然后，通过定义 $R_k$，我们获得 (4.7) 中第二项的递归关系，如下所示：

$$R_k = \sum_{i=1}^k \Phi(x_i) \Phi(x_i)^T$$
$$= \sum_{i=1}^{k-1} \Phi(x_i) \Phi(x_i)^T + \Phi(x_k) \Phi(x_k)^T$$
$$= R_{k-1} + \Phi(x_k) \Phi(x_k)^T. \tag{4.8}$$

因此，我们可以将 (4.7) 中的第一项重写为

$$\sum_{i=1}^{k} \dot{x}_i \Phi(x_i)^T = \sum_{i=1}^{k-1} \dot{x}_i \Phi(x_i)^T + \dot{x}_k \Phi(x_k)^T$$
$$= \hat{w}_{k-1} R_{k-1} + \dot{x}_k \Phi(x_k)^T$$
$$= \hat{w}_{k-1} (R_k - \Phi(x_k) \Phi(x_k)^T) + \dot{x}_k \Phi(x_k)^T$$
$$= \hat{w}_{k-1} R_k + (\dot{x}_k - \hat{w}_{k-1} \Phi(x_k)) \Phi(x_k)^T.$$

代入 (4.7) 得到参数的递归关系，如下所示：

$$\hat{w}_k = \hat{w}_{k-1} + (\dot{x}_k - \hat{w}_{k-1} \Phi(x_k)) \Phi(x_k)^T R_k^{-1}. \tag{4.9}$$

然而，$R_k$ 的计算仍然需要所有样本。考虑到 $R_k$ 可以用其先前值表示，如 (4.8) 所示，可以使用以下引理。

**引理 4.1** *(Sherman–Morrison 公式 [Sherman, 1949; Bartlett, 1951])*

设 $A \in \mathbb{R}^{n \times n}$ 且 $u, v \in \mathbb{R}^n$。此外，我们假设逆 $A^{-1}$ 存在，使得 $1 + v^T A^{-1} u \neq 0$。记 $\bar{A} = A + uv^T$。那么以下成立：

$$\bar{A}^{-1} = A^{-1} - \frac{A^{-1} uv^T A^{-1}}{1 + v^T A^{-1} u}. \tag{4.10}$$

*证明：* 很容易验证

$$\bar{A} \bar{A}^{-1} = (A + uv^T) \left( A^{-1} - \frac{A^{-1} uv^T A^{-1}}{1 + v^T A^{-1} u} \right) = I_n.$$

因此，(4.10) 确实是 $\bar{A}$ 的逆。然而，也可以通过以下方式给出一个相当直接的证明：

$$\bar{A}^{-1} = (A + uv^T)^{-1} = A^{-1}(1 + uv^T A^{-1})^{-1}$$
$$= A^{-1}(1 - uv^T A^{-1} + uv^T A^{-1} uv^T A^{-1} - \dots)$$
$$= A^{-1} - A^{-1} uv^T A^{-1}(1 - v^T A^{-1} u + (v^T A^{-1} u)^2 - \dots)$$
$$= A^{-1} - \frac{A^{-1} uv^T A^{-1}}{1 + v^T A^{-1} u}.$$

现在，使用这个引理和 (4.8)，我们得到

$$R_k^{-1} = R_{k-1}^{-1} - \frac{R_{k-1}^{-1} \Phi(x_k) \Phi(x_k)^T R_{k-1}^{-1}}{1 + \Phi(x_k)^T R_{k-1}^{-1} \Phi(x_k)}. \tag{4.11}$$

定义 $P_k = R_k^{-1}$，这个关系与 (4.9) 一起构成了递归最小二乘 (RLS) 算法。

如果修改损失函数，使得较旧数据的误差相比近期数据具有较低的重要性，则可以得到一个相当不同的结果。这可以通过一个正数常量 $\lambda < 1$ 来调节，即遗忘因子，其值越接近1越不鼓励遗忘，而较小的值则有助于遗忘旧数据 [Ljung and Söderström, 1983]：

$$J(w) = \frac{1}{2} \sum_{i=1}^{k} \lambda^{k-i} e_i^T e_i.$$

在算法 4.2 中，我们总结了递推最小二乘算法。

### 算法 4.2 递推最小二乘

1: 数据：$\Psi, X$ $\triangleright$ 每次迭代 $k$ 仅访问列 $\Phi(x_k)$
2: 输出：$\hat{w}$
3: 初始化：
4: $P_0 \leftarrow \kappa I_{p \times p}$ $\triangleright$ $\kappa \leftarrow$ 一个大的正数值
5: $w_0 \leftarrow 0_{n \times p}$
6: $\lambda \leftarrow 0.99$ $\triangleright$ 推荐 $\lambda \in [0.95, 1)$
7: **for** $k \leftarrow 1$ to $N_s$ **do**
8: $P_k \leftarrow \frac{1}{\lambda} \left( P_{k-1} - \frac{P_{k-1} \Phi(x_k) \Phi(x_k)^T P_{k-1}}{\lambda + \Phi(x_k)^T P_{k-1} \Phi(x_k)} \right)$
9: $\hat{w}_k \leftarrow \hat{w}_{k-1} + (\dot{x}_k - \hat{w}_{k-1} \Phi(x_k)) \Phi(x_k)^T P_k$
10: **end for**

### 4.4.3 梯度下降

梯度下降是一种迭代优化算法，可用于获得模型参数的估计。假设一个可微的目标函数 $J(w)$ 如下所示：

$$J(w) = \frac{1}{2} e^T e. \quad (4.12)$$

那么，通过沿最陡下降方向移动：

$$\hat{w}_k = \hat{w}_{k-1} - \gamma \left( \partial J(w) / \partial w \right) \bigg|_{\hat{w}_{k-1}, \Phi(x_k), \dot{x}_k}$$
$$= \hat{w}_{k-1} - \gamma e \frac{\partial e^T}{\partial w} \bigg|_{\hat{w}_{k-1}, \Phi(x_k), \dot{x}_k}$$
$$= \hat{w}_{k-1} - \gamma (\hat{w}_{k-1} \Phi(x_k) - \dot{x}_k) \Phi(x_k)^T$$

对于足够小的 $\gamma \in \mathbb{R}^+$，我们有 $J(w_{k-1}) \leq J(w_k)$。因此，我们希望由此产生的单调序列能导向一个期望的最小值。考虑到仅使用单个点来估计梯度，这种方法通常表现出较差的收敛结果并伴有随机波动。类似的思想也用于自适应滤波，即众所周知的最小均方技术。该过程在算法 4.3 中给出。

### 算法 4.3 梯度下降

1: 数据：$\Psi, \dot{X}$ $\triangleright$ 每次迭代 $k$ 仅访问列 $\Phi(x_k)$
2: 输出：$\hat{w}$
3: 初始化：
4: $w_0 \leftarrow 0_{n \times p}$
5: $\gamma$ 设置得足够小
6: **for** $k \leftarrow 1$ to $N_s$ **do**
7: $\hat{w}_k \leftarrow \hat{w}_{k-1} - \gamma(\hat{w}_{k-1}\Phi(x_k) - \dot{x}_k)\Phi(x_k)^T$
8: **end for**

### 4.4.4 稀疏回归

在稀疏辨识技术中，除了最小化预测误差外，我们还根据如下定义的损失函数最小化参数的大小：

$$J(w) = \sum_{i=1}^{N_s} e_i^T e_i + \lambda \|w\|_1, \quad (4.13)$$

其中 $\lambda > 0$ 是一个权重因子。这种损失函数的选择鼓励模型的稀疏性。为了解决这样的优化问题，我们采用了一种迭代最小二乘技术，该技术使用用户设定的阈值来消除 $\hat{w}$ 中出现的小值，如 Brunton 等人 [2016] 所提出。该过程在算法 4.4 中提供。

## 4.5 持续激励

让我们再次考虑损失函数 (4.12)。这一次，我们假设该过程可以被连续测量。因此，可以得到一个耦合的微分方程来更新 $\hat{w}$。使用连续的梯度下降更新规则，我们推导出：

$$\dot{\hat{w}} = -\gamma \frac{\partial}{\partial w} J(w) = -\gamma e \Phi(x)^T.$$

令最优参数表示为 $w^*$。那么，给定 $w_e = w^* - \hat{w}$ 作为估计误差，我们有：

$$\dot{w}_e = \dot{\hat{w}} = -\gamma(\dot{x} - \hat{w}\Phi(x))\Phi(x)^T$$
$$= -\gamma(w^*\Phi(x) - \hat{w}\Phi(x))\Phi(x)^T$$
$$= -\gamma w_e \Phi(x)\Phi^T(x).$$

### 算法 4.4 稀疏回归

1: 数据：$\Psi, X, \lambda$ $\triangleright \lambda$：用户设定的阈值
2: 输出：$\hat{v}$
3: 初始化：
4: $\quad \hat{v} \leftarrow X\Psi^{\dagger}$ $\triangleright$ 使用最小二乘回归获得初始参数
5: $\quad k \leftarrow 0$
6: $\quad$ **while** 未收敛 **do**
7: $\quad \quad k++$
8: $\quad \quad I_{small} \leftarrow \text{where}(|\hat{v}| < \lambda)$ $\triangleright$ 找到具有小分量 $\hat{v}$ 的索引
9: $\quad \quad \hat{v}[I_{small}] \leftarrow 0$ $\triangleright$ 将对应的参数设为零
10: $\quad \quad$ **for** $j \leftarrow 1$ to $n$ **do**
11: $\quad \quad \quad I_{big} \leftarrow \neg I_{small}[j, :]$
12: $\quad \quad \quad \hat{v}[j, I_{big}] \leftarrow X[j, :]\Psi[I_{big}, :]^{\dagger}$
13: $\quad \quad$ **end for**
14: $\quad$ **end while**

显然 $\Phi(x)\Phi^T(x)$ 是一个半正定矩阵且 $\gamma > 0$。因此，该方程不能保证指数收敛，因为 $\Phi(x)$ 可能变为零，而收敛尚未完成，即当 $w_e \neq 0$ 时。因此，需要一个额外的条件来确保 $\Phi(x)$ 在一段时间内保持非零，以便估计误差收敛到零。这在自适应控制中被称为持续激励条件（见，例如 Nguyen [2018]）。因此，可以证明如果

> $$\int_{t}^{t+T} \Phi(x)\Phi^T(x) \mathrm{d}\tau \geq \alpha_0 I,$$

对于所有 $t \geq t_0$ 和某个 $\alpha_0 \geq 0$ 成立，那么可以保证渐近收敛到最优参数。

## 4.6 Python 工具箱

在实现了上述讨论的模型更新算法之后，我们开发了一个 Python 工具箱，可在 Farsi and Liu [2022] 访问。

在这个工具箱中，可以选择具有不同设置的各种技术，以便在它们之间进行比较。算法可以在模型精度和计算复杂度方面进行比较。此外，比较结果使用 Seaborn [Waskom, 2021]（一个 Python 数据可视化库）进行可视化。

在第 4.6.1 节中，我们介绍了该工具箱的主要功能。

### 4.6.1 配置

为了设置模拟，我们首先为不同的系统选择不同的配置，包括样本数量、基函数集、学习算法。此外，我们选择不同类型的图表来可视化结果，包括均方根误差、权重、运行时间等。然后，我们遍历系统的不同配置，并记录结果以便稍后进行比较。这通过以下 Python 脚本进行说明：

```python
# 通过设置为1来选择学习算法。
select_ID_algorithm = {'SINDy': 1, 'RLS': 0,
    'Gradient Descent': 0, 'Least Squares':1}
# 通过设置为1来选择不同的图表。
select_output_graphs={'Error':0,'Runtime':0,
    'Weights':0,'Residuals':0,
    'Runtime vs. num of Bases':0,
    'Runtime vs. num of Samples':1}
# 选择要比较的不同基函数集。
List_of_chosen_bases = [['1', 'x', 'x^2', 'x^3'],
    ['1', 'x', 'sinx', 'cosx'],
    ['1', 'x', 'x^2','xx']]
# 选择要比较的不同样本集。
List_of_db_dim = [500,2000,4000]
List_of_systems=[Vehicle,Pendulum,Quadrotor,Lorenz]
# 使用4个嵌套循环遍历所有系统配置。
for db_dim in List_of_db_dim:
  for index,Model in enumerate(List_of_systems):
    for chosen_bases in List_of_chosen_bases:
      for id in [i for i in select_ID_algorithm.keys()
                 if select_ID_algorithm[i]==1]:
          ("...the main body of code...")
```

### 4.6.2 模型更新

为了定义和更新模型的参数，我们开发了三个 Python 类：Library、Database 和 SysID。我们使用 Library 来处理与基函数相关的操作，例如评估基函数向量及其偏导数。然后，在学习算法需要随时间保存数据历史的情况下，可以使用 Database。此外，在 SysID 中，我们实现了第 4.4 节中讨论的模型更新算法。

这些类将在第 10 章中作为结构化在线学习工具箱的一部分进行详细解释。

### 4.6.3 模型验证

为了分析所学模型的准确性，首选方法是使用获得的模型进行预测，并将其与原始系统的输出进行比较。因此，对于给定的样本数量，我们在状态和控制空间的不同点随机采样系统。通常，这些数据的不同部分用于训练和测试模型。这个过程被称为交叉验证，我们只使用训练数据来拟合模型。然后，测试数据用于衡量模型的性能。将数据分为两部分的主要原因是为了捕捉模型在独立数据集上的性能，这些数据在学习模型时未被使用。这模拟了在实践中，我们对新的样本进行预测，而这些样本是我们事先无法获取的。

#### 数据准备

训练和测试数据集生成如下：

```python
# 随机采样状态和控制空间。
X = np.random.uniform(Domain[:2],
                     Domain[1::2], size=(db_dim, n))
U = np.random.uniform(u_lim[:2],
                     u_lim[1::2], size=(db_dim, m))
# 评估动力学。
for i in range(db_dim):
    X_dot[i,:]=Model.dynamics(0,X[i,:],U[i,:])
# 设置训练数据的比例。
# 从数据集中选择。
frac=0.8
# 将数据分为测试集和训练集。
X_dot_train,X_dot_test=X_dot[:int(frac*db_dim),:],
                       X_dot[int(frac*db_dim):,:]
X_train,X_test=X[:int(frac*db_dim),:],
               X[int(frac*db_dim):,:]
U_train,U_test=U[:int(frac*db_dim),:],
               U[int(frac*db_dim):,:]
```

#### RMSE 计算

为计算误差，我们考虑如下定义的 RMSE：

$$E_{\text{RMSE}} = \sqrt{\frac{1}{nN_s} \sum_{i=1}^{N_s} e_i^T e_i}$$

其中，我们同样除以 $n$，以获得误差在动力学所有维度上的均匀平均值。

相应地，我们有以下代码块：

```
for i in range(len(X_train)):
    (...)
    #Update the model with a single training data.
    W,runtime[i,:] = SysID.update(X_train[i, :],
                                  X_dot_train[i, :], U_train[i, :])
    #Compute RMSE for the current model
    for j in range(len(X_test)):
        sum+=np.sum(np.power(X_dot_test[j,:]-
                             SysID.evaluate(X_test[j, :],
                                            U_test[j, :]),2))
    #Keep a record of error to be plotted later on.
    error_hist[i,:]=np.sqrt(sum/(n*len(X_test)))
```

需要注意的是，外层循环遍历所有训练样本。这意味着每当模型被一个新的训练样本更新时，我们都会重新计算 RMSE。通过这种方式，我们可以在学习过程中捕捉误差的变化。

## 4.7 比较结果

接下来，我们回顾由第 4.7 节介绍的工具箱生成的一些基准测试结果。需要注意的是，由于涉及不同的因素，例如所关注系统的特性、可用数据以及所选模型，进行公平的比较并非易事。因此，在此我们仅进行一般性比较，以突出算法的主要特点。然而，使用所提出的工具，可以在不同配置下运行模拟，以获得针对特定情况的更多结果。

在数值结果中，我们分析了算法在两个非线性动力学系统上的性能，包括洛伦兹系统 (5.24) 和车辆系统 (7.25)。这些系统的定义和细节可分别在第 5.5 节和第 7.6.2 节中找到。

在以下章节中，我们通过为不同系统的学习选择各种模型，来比较和分析参数收敛性、误差和运行时间结果。

### 4.7.1 参数收敛性

在本部分模拟中，为研究参数收敛性，我们在第 5.5 节给出的洛伦兹系统 (5.24) 上实现了 GD、RLS、LS 和稀疏辨识非线性动力学 (SINDy) 算法。

我们考虑两种场景来展示为模型选择的基函数的影响，即已知基函数和未知基函数。在第一种情况下，我们假设系统的基函数是已知的。因此，它们可以被包含在模型中。在这种情况下，有可能学习到系统的精确模型。在另一种情况下，我们假设真实的基函数是未知的。因此，我们在模型中包含各种基函数以获得系统的近似。这两种不同场景的参数评估结果如图 4.2 和图 4.3 所示。

![](img/480ea1caf78525c9287e88962cb6abe4_102_0.png)

**图 4.2** 我们假设模型的精确基函数是未知的。因此，所选基函数向量中可能只包含其中一部分。因此，模型通过各种基函数进行近似。图中展示了不同算法在学习过程中的参数演变。

![](img/480ea1caf78525c9287e88962cb6abe4_103_0.png)

**图 4.3** 假设精确的基函数集合已包含在模型中，我们展示了不同算法在学习过程中的参数演变。与图 4.2 相比，收敛质量显著提高。

#### 未知基函数

在图 4.2 中，可以观察到所有算法的参数都趋近于几乎相同的结果。需要注意的是，基函数的选择方式使得无法学习到精确模型。因此，在最佳情况下，我们的目标是获得一个近似模型。因此，参数不是唯一估计的。

在所有技术中，GD 明显表现出最慢的收敛结果。这是预期的，因为学习率被选择得足够小。这样做是出于该技术的稳定性考虑，因为 GD 仅使用单个点来计算梯度，容易受到扰动的影响。这可以通过使用该算法的归一化版本来调整参数更新增益来改进。

此外，值得一提的是，SINDy 可以有效地稀疏化参数，正如预期的那样。可以观察到，随着时间的推移，小值被消除，而其他技术则估计了许多具有小值的参数。

#### 已知基函数

在图 4.3 中，我们展示了基函数已知情况下的参数收敛性。如该场景所示，SINDy 可以通过稀疏化发现精确的动力学。类似的结果是，GD 和 RLS 可以获得几乎准确的模型，但与 SINDy 不同的是，它们包含许多小参数，这阻碍了获得系统的精确解析模型。与图 4.2 中的结果类似，GD 表现出振荡，这阻碍了收敛到更准确的模型。

### 4.7.2 误差分析

#### 未知基函数

对于所有四种算法，我们在图 4.4 中绘制了 RMSE 图，其中这些误差的计算在前面的“RMSE 计算”部分有解释。观察到，除了 GD 之外，其余技术都收敛到相似的误差。然而，GD 由于振荡，在最小化误差方面遇到困难。

此外，我们在图 4.5 中展示了洛伦兹系统在状态和控制方面的残差，其中 $e_i$ 表示第 $i$ 个动力学的残差。可以看出，在第一个维度上，模型被有效地训练了。然而，在第二和第三个维度上，学习到的模型不够准确。考虑到所选基函数不包括洛伦兹动力学的所有项，这是预期的。

![](img/480ea1caf78525c9287e88962cb6abe4_104_0.png)

**图 4.4** 学习过程中不同算法的 RMSE 比较。在此比较中，精确基函数仅部分包含在模型中。

![](img/480ea1caf78525c9287e88962cb6abe4_105_0.png)

**图 4.5** 我们假设仅包含所选基函数中的一部分精确基函数。因此，展示了洛伦兹系统三个维度在状态和控制方面的残差，其中 $e_i$ 表示动力学第 $i$ 个分量的残差。

![](img/480ea1caf78525c9287e88962cb6abe4_106_0.png)

**图 4.6** 我们假设精确基函数是已知的，并且已包含在模型中。学习过程中不同算法的 RMSE 比较。

#### 已知基函数

与第 4.7.2.1 节类似，我们在图 4.6 中绘制了所有四种算法的 RMSE 比较，其中我们假设基函数是已知的。很明显，除了 GD 之外，所有其他技术都能快速识别系统动力学，误差几乎为零。

为了更详细地研究模型，请考虑图 4.7 中显示的残差。可以验证，使用精确的基函数集合，所获得的模型比图 4.5 中未知基函数的情况要准确得多。根据图 4.7，所有三种算法 SINDy、GD 和 RLS 都能够收敛到精确系统，因为残差几乎为零。另一方面，GD 在第一和第二个动力学中需要进一步改进，两者都显示出相当大的方差。此外，模型在第二个动力学中存在偏差。改进模型的一种方法是降低学习率，同时增加用于更新模型的样本数量。

### 4.7.3 运行时间结果

我们在图 4.8 中就所涉及计算的复杂性对所有技术进行了比较。这是通过绘制核密度

![](img/480ea1caf78525c9287e88962cb6abe4_107_0.png)

**图 4.7** 假设精确基函数包含在所选基函数集合中，我们展示了洛伦兹系统三个维度在状态和控制方面的残差，其中 $e_i$ 表示动力学第 $i$ 个分量的残差。

## 4.8 总结

在本章中，我们将数据和模型视为动态系统学习的两个主要组成部分。我们根据从状态和控制中可获得的样本来制定控制系统的学习过程，以更新所选模型。接着，我们提出了不同的模型更新算法，并讨论了它们的特性。

根据我们对系统的先验知识，学习可以采用灰箱或黑箱的方式进行。如果问题的假设允许使用灰箱模型，那么与黑箱情况相比，学习可以更高效地完成。然而，这种选择并不总是可用的。因此，采用黑箱方法是不可避免的。

未知系统可以使用参数化和非参数化模型进行近似。尽管这些技术在应用中提供了更大的灵活性，但应根据模型考虑特定的因素。它们的效率通常取决于模型简单性和准确性之间的权衡。在这方面，参数化模型可以随着样本数量的增加而高效扩展，并能适应不同的非线性特性。因此，我们考虑一类特定的参数化模型，这些模型线性依赖于其参数，用于学习动态系统。

假设可以获得系统的样本，可以找到不同的算法来学习线性参数化模型。我们讨论了LS和SINDy作为两种应用于批处理模式的参数更新方法。这些技术可以有效地学习参数，其中SINDy专门设计用于发现一类系统的潜在动力学。由于这些技术的复杂性随着样本数量的增加而显著增加，它们通常离线实现。然而，对于复杂度较低的系统，通过将样本限制在能够抽象出动力学的短列表中，这些技术可能仍然可以在线应用。根据仿真结果，作为在线技术的RLS和GD的复杂性不依赖于样本数量。与RLS相比，GD在计算上更高效，而RLS则表现出更稳定的结果。

## 参考文献

Maurice S. Bartlett. An inverse matrix adjustment arising in discriminant analysis. *The Annals of Mathematical Statistics*, 22(1):107–111, 1951.

Steven L. Brunton, Joshua L. Proctor, and J. Nathan Kutz. Discovering governing equations from data by sparse identification of nonlinear dynamical systems. *Proceedings of the National Academy of Sciences of the United States of America*, 113(15):3932–3937, 2016.

Milad Farsi and Jun Liu. Python toolbox for structured online learning-based (SOL) control. https://github.com/Miiilad/SOL-Python-toolbox, 2022. [Online; accessed 4-June-2022].

Karel J. Keesman. *System Identification: An Introduction*. Springer, 2011.

Jianping Li. General explicit difference formulas for numerical differentiation. *Journal of Computational and Applied Mathematics*, 183(1):29–52, 2005.

Lennart Ljung and Torsten Söderström. *Theory and Practice of Recursive Identification*. MIT Press, 1983.

Nhan T. Nguyen. Model-reference adaptive control. In *Model-Reference Adaptive Control*, Michael J. Grimble, Michael A. Johnson, and Linda Bushnell (eds.), pages 83–123. Springer, 2018.

Jack Sherman. Adjustment of an inverse matrix corresponding to changes in the elements of a given column or a given row of the original matrix. *Annals of Mathematical Statistics*, 20(4):621, 1949.

Michael L. Waskom. Seaborn: Statistical data visualization. *Journal of Open Source Software*, 6(60):3021, 2021.

# 5

# 基于结构化在线学习的连续时间非线性系统控制

## 5.1 引言

在本章中，我们介绍一种基于模型的强化学习技术，用于控制具有未知动力学的非线性连续时间系统。本章我们重点关注平衡点的稳定化。在第5.2节中，我们基于动力学的特定结构制定了一种最优控制方法，并基于通过微分方程获得的参数矩阵表征了最优反馈控制。第5.4节概述了基于所得结果设计的结构化在线学习算法。在第5.5节中，我们展示了该算法在几个基准示例上实现的数值结果。本章内容发表于Farsi和Liu [2020]。

## 5.2 结构化近似最优控制框架

考虑非线性控制仿射系统

$\dot{x} = F(x, u) = f(x) + g(x)u,$ (5.1)

其中 $x \in D \subseteq \mathbb{R}^n$ 和 $u \in \Omega \subseteq \mathbb{R}^m$ 分别是状态和控制输入。此外，$f : D \to \mathbb{R}^n$ 和 $g : D \to \mathbb{R}^{n \times m}$。

沿轨迹最小化的代价泛函，从初始条件 $x_0 = x(0)$ 开始，考虑以下线性二次型形式：

$J(x_0, u) = \lim_{T \to \infty} \int_0^T e^{-\gamma t} (x^T Q x + u^T R u) dt,$ (5.2)

其中 $Q \in \mathbb{R}^{n \times n}$ 是半正定的，$\gamma \ge 0$ 是折扣因子，$R \in \mathbb{R}^{m \times m}$ 是一个对角矩阵，其对角线元素均为正值，由设计准则给定。当 $\gamma > 0$ 时，这定义了一个折扣最优控制问题，例如在Postoyan等人 [2014] 和Gaitsgory等人 [2015] 中有所讨论。此外，它在强化学习中被广泛用于确定最小化目标所考虑的时间范围[Lewis and Liu, 2013]。

对于闭环系统，假设反馈控制律为 $u = \omega(x(t))$，其中 $t \in [0, \infty)$，最优控制由下式给出

$$\omega^* = \arg \min_{u(\cdot) \in \Gamma(x_0)} J(x_0, u(\cdot)), \tag{5.3}$$

其中 $\Gamma$ 是容许控制的集合。

**假设 5.1** *$f$ 和 $g$ 的每个分量都可以在感兴趣的域内通过某些基函数 $\phi_i \in C^1 : D \to \mathbb{R}$（$i = 1, 2, \dots, p$）的线性组合来识别或有效近似。*

相应地，(5.1) 重写如下：

$$\dot{x} = W\Phi(x) + \sum_{j=1}^m W_j\Phi(x)u_j, \tag{5.4}$$

其中 $W$ 和 $W_j \in \mathbb{R}^{n \times p}$ 是为 $j = 1, 2, \dots, m$ 获得的系数矩阵，$\Phi(x) = [\phi_1(x) \dots \phi_p(x)]^T$。此外，基的选择使得第一个元素包含常数项和线性项，即 $\Phi = [1 \ x_1 \dots x_n \ \phi_{n+2}(x) \dots \phi_p(x)]^T$

下文，在不失一般性的情况下，(5.2) 中定义的代价被转换到基空间 $\Phi(x)$，如下所示：

$$J(x_0, u) = \lim_{T \to \infty} \int_0^T e^{-\gamma t} \left( \Phi(x)^T \bar{Q} \Phi(x) + u^T R u \right) dt, \tag{5.5}$$

其中 $\bar{Q} = \text{diag} \left( 0, Q, \mathbf{0}_{(p-n-1) \times (p-n-1)} \right)$ 是一个块对角矩阵，除了第二个块 $Q$（对应于假设5.1中 $\Phi$ 的线性基 $x$）外，其余全为零。

那么相应的哈密顿-雅可比-贝尔曼方程可以写成如下形式：

$$-\frac{\partial}{\partial t} (e^{-\gamma t} V) = \min_{u(\cdot) \in \Gamma(x_0)} H, \tag{5.6}$$

其中哈密顿量 $H$ 定义如下：

$$H = e^{-\gamma t} \left( \Phi(x)^T \bar{Q} \Phi(x) + u^T R u \right) + e^{-\gamma t} \frac{\partial V}{\partial x} \left( W\Phi(x) + \sum_{j=1}^m W_j\Phi(x)u_j \right). \tag{5.7}$$

通常，不存在可以求解此类偏微分方程并获得最优值函数的解析方法。然而，文献中已经表明，可以通过数值技术计算近似解[Wang et al., 2009; Lewis and Vrabie, 2009; Balakrishnan et al., 2008; Kharroubi et al., 2014; McEneaney, 2007; Kang and Wilcox, 2017]。

我们假设最优值函数具有以下参数化形式：

$$V = \Phi(x)^T P \Phi(x),$$

其中 $P \in \mathbb{R}^{p \times p}$ 是对称矩阵。

**注 5.1** 与文献中其他近似最优方法（如 Zhang 等人 [2011]、Bhasin 等人 [2013] 和 Kamalapurkar 等人 [2016a]）使用基函数的线性组合来参数化值函数不同，我们假设其为二次型。因此，值函数现在定义在乘积空间 $\Lambda := \Phi \times \Phi$ 中。由此，预期所得的二次项能更好地有助于在 $x = 0$ 附近构建一个正值函数。此外，由于基向量 $\Phi$ 本身的函数逼近特性，可以通过在 $\Phi$ 中包含一个常数基 $c$，将其也引入到 $\Lambda$ 中。因此，与其他方法相比，(5.8) 中使用的结构提供了一种更紧凑的问题表述方式，其中仅通过 $\Phi$ 中有限数量的基，我们就能获得更丰富的集合 $\Lambda$ 来参数化值函数。

然后，哈密顿量由下式给出

$$H = e^{-\gamma t} (\Phi(x)^T \bar{Q} \Phi(x) + u^T R u)$$
$$+ e^{-\gamma t} \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} \left( W \Phi(x) + \sum_{j=1}^m W_j \Phi(x) u_j \right)$$
$$+ e^{-\gamma t} \left( \Phi(x)^T W^T + \sum_{j=1}^m u_j \Phi(x)^T W_j^T \right) \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x).$$

此外，基于 $R$ 的结构，$u$ 的二次项根据其分量重写为：

$$H = e^{-\gamma t} \left( \Phi(x)^T \bar{Q} \Phi(x) + \sum_{j=1}^m r_j u_j^2 + \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} W \Phi(x) + \right.$$
$$\left. \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} \left( \sum_{j=1}^m W_j \Phi(x) u_j \right) + \Phi(x)^T W^T \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x) \right.$$
$$\left. + \left( \sum_{j=1}^m u_j \Phi(x)^T W_j^T \right) \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x) \right),$$

其中 $r_j \neq 0$ 是矩阵 $R$ 对角线上的第 $j$ 个分量。为了最小化所得的哈密顿量，我们需要

$$\frac{\partial H}{\partial u_j} = 2 r_j u_j + 2 \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} W_j \Phi(x)$$
$$= 0, \quad j = 1, 2, \ldots, m.$$

因此，第 $j$ 个最优控制输入如下获得：

$$u_j^* = -\Phi(x)^T r_j^{-1} P \frac{\partial \Phi(x)}{\partial x} W_j \Phi(x). \tag{5.11}$$

通过将最优控制和 (5.6) 中的值函数代入，我们得到

$$-e^{-\gamma t} \Phi(x)^T \dot{P} \Phi(x) + \gamma e^{-\gamma t} \Phi(x)^T P \Phi(x)$$
$$= e^{-\gamma t} \left( \Phi(x)^T \bar{Q} \Phi(x) \right.$$
$$\left. + \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} \left( \sum_{j=1}^m W_j \Phi(x) r_j^{-1} \Phi(x)^T W_j^T \right) \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x) \right.$$
$$\left. - 2 \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} \left( \sum_{j=1}^m W_j \Phi(x) r_j^{-1} \Phi(x)^T W_j^T \right) \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x) \right.$$
$$\left. + \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} W \Phi(x) + \Phi(x)^T W^T \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x) \right).$$

这可以重写为：

$$-\Phi^T \dot{P} \Phi(x) + \gamma \Phi(x)^T P \Phi(x) = \Phi(x)^T \bar{Q} \Phi(x)$$
$$- \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} \left( \sum_{j=1}^m W_j \Phi(x) r_j^{-1} \Phi(x)^T W_j^T \right) \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x)$$
$$+ \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} W \Phi(x) + \Phi(x)^T W^T \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x), \tag{5.12}$$

其中，使该方程成立的一个充分条件是

$$-\dot{P} = \bar{Q} + P \frac{\partial \Phi(x)}{\partial x} W + W^T \frac{\partial \Phi(x)^T}{\partial x} P - \gamma P$$
$$- P \frac{\partial \Phi(x)}{\partial x} \left( \sum_{j=1}^m W_j \Phi(x) r_j^{-1} \Phi(x)^T W_j^T \right) \frac{\partial \Phi(x)^T}{\partial x} P. \tag{5.13}$$

该方程必须反向求解，以获得表征最优值函数 (5.8) 和控制 (5.11) 的 $P$ 值。然而，研究表明，只要我们不非常接近初始时间（即处于稳态模式），此类方程的前向积分会收敛到类似的解（Prach 等人 [2015]；另见定理 2.2）。

**注 5.2** 尽管所推导的最优控制与线性二次调节器（LQR）问题之间的相似性不可否认，但存在实质性差异。值得注意的是，矩阵微分方程 (5.13) 是根据 $\Phi$ 推导的，其维度为 $p$，而 LQR 公式仅包含维度为 $n$ 的状态线性项。

**注 5.3** 由于在获得 (5.13) 时考虑了 $\Phi$ 包含状态的任意基函数的一般情况，除了上述提到的线性情况外，似乎无法避免该方程中的状态依赖性。因此，我们需要 (5.13) 沿系统轨迹求解。

## 5.3 局部稳定性与最优性分析

在本节中，我们将介绍该方法的稳定性分析及其与线性系统前向传播 Riccati 方程（FPRE）[Weiss 等人, 2012; Prach 等人, 2015] 的联系，如第 2.3.4 节所述。为此，我们首先为 (5.4) 的线性化模型建立 LQR 问题。然后我们将证明，一旦我们足够接近原点，(5.13) 的积分将主要由线性化系统的前向传播解主导。

在开始之前，我们需要对系统进行一些不失一般性的重新表述。考虑结构化系统 (5.4)。我们将假设原点处有一个平衡点。此外，我们需要使用以下引理重新定义基：

> **引理 5.1** *假设常数基 $\phi_1(x) = 1$ 包含在 $\Phi$ 中，我们总可以重新定义 $\Phi$，使得对于 $i = 2, \dots, p$，有 $\phi_i(0) = 0$。为了保持这些性质，我们重新定义 $\phi_i(x) := \phi_i(x) - \phi_i(0)$，其中 $i = 2, \dots, p$。相应地，我们也设置 $W$ 中对应于基 1 的条目为零。例如，系统 $\dot{x} = 1 - \cos x = [1 \ -1] \begin{bmatrix} 1 \ \cos x \end{bmatrix}$ 可以等价地重写为 $\dot{x} = [0 \ -1] \begin{bmatrix} 1 \ \cos x - 1 \end{bmatrix}$。*

相应地，我们构造基向量为 $\Phi = [1 \ x^T \ \Gamma(x)^T]^T$，其中 $\Gamma$ 包含所有非线性基。然后，根据引理 5.1，系统 (5.4) 使用一些分块结构矩阵表示如下：

$$\dot{x} = [0 \ W_2 \ W_3] \begin{bmatrix} 1 \ x \ \Gamma(x) \end{bmatrix} + [W_{J1} \ W_{J2} \ W_{J3}] \begin{bmatrix} 1 \ x \ \Gamma(x) \end{bmatrix} u. \tag{5.14}$$

### 5.3.1 线性二次调节器

通过定义 $\Gamma_1 = \frac{\partial \Gamma(x)}{\partial x} \big|_{x=0}$，(5.14) 在平衡点处的线性化得到

$$\dot{x} = Ax + \sum_{j=1}^m B_j u_j, \tag{5.15}$$

其中 $A = W_2 + W_3 \Gamma_1$ 且 $B_j = W_{J1}$。

现在，考虑线性化系统 (5.15) 的二次型代价 (5.2) 且 $\gamma = 0$ 的 LQR 问题。那么，最优控制由 $u_j = -r_j^{-1}B_j^T\bar{S}x$ 给出，其中 $\bar{S}$ 是著名的代数 Riccati 方程（ARE）的解：

$$Q + \bar{S}A + A^T\bar{S} - \bar{S}\left(\sum_{j=1}^m B_j r_j^{-1} B_j^T\right)\bar{S} = 0. \tag{5.16}$$

或者，我们考虑以下微分 Riccati 方程（DRE）的前向解，其中我们在任何 $t \in [0, \infty)$ 使用解 $S(t)$ 更新反馈控制器：

$$u_j = -r_j^{-1}B_j^T Sx,$$
$$\dot{S} = Q + SA + A^T S - S\left(\sum_{j=1}^m B_j r_j^{-1} B_j^T\right)^T S. \tag{5.17}$$

代入 $A$ 和 $B$，我们得到

$$u_j = -r_j^{-1}W_{j1}^T Sx, \tag{5.18}$$
$$\dot{S} = Q + S(W_2 + W_3\Gamma_1) + (W_2^T + \Gamma_1^T W_3^T)S$$
$$\quad - S\left(\sum_{j=1}^m W_{j1} r_j^{-1} W_{j1}^T\right)S. \tag{5.19}$$

以下引理是定理 2.2 的重述，它基于 Prach 等人 [2015] 中的定理 1 和 4，但在稍弱的假设下（$(A, B)$ 可镇定而非可控）加强了那里的结论（从渐近收敛到全局一致指数稳定）。

**引理 5.2** 假设 $(A, B)$ 可镇定且 $Q$ 正定。考虑具有控制律 (5.17) 的被控对象 (5.15)，其中对于所有 $t \in [0, \infty)$，$S(t)$ 是 FPRE (5.17) 的半正定解，且 $S(0) \geq 0$。那么，对于闭环系统，原点是全局一致指数稳定（GUES）的。此外，当 $t \to \infty$ 时，$S(t)$ 将收敛到 $\bar{S}$。

### 5.3.2 SOL 控制

基于所提出的最优控制框架，对于已知的结构化非线性系统 (5.14)，最优控制由 (5.11) 给出。此外，值通过 (5.13) 中参数的演化进行更新。相应地，我们对闭环系统的稳定性保证做出以下评论。

## 5.4 SOL 算法

通过考虑如 (5.4) 所示的基于某些基函数的非线性输入仿射系统的一般描述，我们获得了一个结构化的最优控制框架，该框架建议使用状态相关的矩阵微分方程 (5.13) 来获得非线性反馈控制的参数。接下来，我们利用此框架提出 SOL 算法。因此，本节的重点将是 SOL 的算法和实际特性。

学习过程按以下顺序进行：首先，用零矩阵初始化 $P(0)$。然后，在控制循环中：

- 我们在任意时间步 $t_k$ 获取状态样本，并相应地评估基函数集。
- 我们通过系统辨识技术更新结构化的系统模型。
- 使用测量值和更新的模型系数，我们积分 (5.13) 以更新 $P(t_k)$。
- 我们使用 $P(t_k)$ 通过 (5.11) 计算下一步 $t_{k+1}$ 的控制值。
- $k++$。

接下来，我们将更详细地讨论所涉及的步骤，重点关注用于辨识的稀疏非线性动力学辨识 (SINDy) 算法。

### 5.4.1 ODE 求解器与控制更新

在此方法中，我们从某个 $x_0 \in D$ 开始运行系统，然后沿着系统轨迹求解矩阵微分方程 (5.13)。已经开发了不同的求解器，可以有效地积分微分方程。在仿真中，我们使用 Runge-Kutta 求解器来积分系统动力学。在实际应用中，这可以替换为从真实系统状态测量中获得的近似值。尽管求解器可能采用更小的步长，但我们只允许在时间步 $t_k = kh$ 进行测量和控制更新，其中 $h$ 是采样时间，$k = 0, 1, 2, \dots$。为了在连续时间中求解 (5.13)，我们使用具有类似设置的 Runge-Kutta 求解器，其中该方程中的权重和状态分别由系统辨识算法和控制循环每次迭代的测量值 $x_k$ 更新。$P_0$ 的推荐选择是一个分量为零或非常小的值的矩阵。

微分方程 (5.13) 还需要在任何时间步评估 $\partial \Phi / \partial x_k$。由于基函数 $\Phi$ 是预先选择的，偏导数可以解析计算并存储为函数。因此，它们可以以与 $\Phi$ 本身类似的方式对任何 $x_k$ 进行评估。通过求解 (5.13)，我们可以根据 (5.11) 计算任何时间步 $t_k$ 的控制更新。尽管在学习的最初阶段，控制预计不会朝着控制目标迈出有效的步伐，但它可以帮助探索状态空间，并通过学习更多关于动力学的知识而逐步改进。

> **注 5.6** 通过关系式 (5.13) 更新参数的计算复杂度受限于维度为 $p$ 的矩阵乘法的复杂度，即 $\mathcal{O}(p^3)$。此外，应该注意的是，关于参数矩阵 $P$ 的对称性，该方程更新 $L = (p^2 + p)/2$ 个参数，这些参数对应于值函数中使用的基函数数量。因此，就参数数量而言，所提技术的复杂度为 $\mathcal{O}(L^{3/2})$。然而，例如，如果使用相同数量的参数采用递归最小二乘 (RLS) 技术，计算复杂度则受限于 $\mathcal{O}(L^3)$。因此，所提出的参数更新方案可以比类似的基于模型的技术（如 Kamalapurkar 等人 [2016b] 和 Bhasin 等人 [2013]）快得多。在另一项工作中，Kamalapurkar 等人 [2016a] 减少了使用的基函数数量以提高计算效率，但复杂度仍然保持为 $\mathcal{O}(L^3)$。

### 5.4.2 辨识模型更新

我们考虑了如假设 5.1 所示的给定结构化非线性系统。因此，拥有系统的控制和状态样本后，我们需要一个算法来更新系统权重的估计。正如 Brunton 等人 [2016] 和 Kaiser 等人 [2018] 所研究的，SINDy 是一种数据高效的工具，用于提取采样数据的潜在稀疏动力学。因此，我们使用 SINDy 来更新待学习系统的权重。在此方法中，除了辨识之外，还通过最小化以下目标来促进权重的稀疏性：

$[\hat{W} \quad \hat{W}_1 \quad \dots \quad \hat{W}_m]_k = \arg \min_{\hat{W}} \quad \| \dot{X}_k - \hat{W} \Theta_k \|_2^2 + \lambda \| \hat{W} \|_1, \qquad (5.20)$

其中 $k$ 是时间步，$\lambda > 0$，$\Theta_k$ 包含一个样本矩阵，其列为

$\Theta_k^s = [\Phi^T(x^s) \quad \Phi^T(x^s)u_1^s \quad \dots \quad \Phi^T(x^s)u_m^s]_k^T,$

对应于第 $s$ 个样本。同样，$\dot{X}_k$ 保存一个采样状态导数的表格。

基于样本历史更新 $\hat{W}_k$ 可能不被青睐，因为所需的样本数量往往很大。特别是，由于计算引起的延迟，实时实现可能不可行。存在其他技术可以在不同情况下替代使用，例如神经网络、非线性回归以及其他函数逼近和系统辨识方法。对于实时控制应用，考虑到 (5.4) 中对系统权重的线性依赖，可以选择 RLS 更新规则，该规则仅使用系统的最新样本和 $\hat{W}_{k-1}$，这将运行得快得多。

### 5.4.3 数据库更新

为了使用 SINDy 算法，需要一个样本数据库来在每个时间步递归执行回归。这些权重对应于 $\Phi$ 中给出的函数库。系统在时间 $k$ 的任何样本，要存储在数据库中，包括 $\Theta_k^s$ 和由 $\dot{x}_k = (x_k - x_{k-1})/h$ 近似的状态导数。

为了获得更好的结果，可以使用状态导数的高阶近似，这可能还包括状态的未来样本，例如 $x_{k+1}$，$x_{k+2}$。为了在实现中做到这一点，辨识应该滞后于控制器更新几个步骤。滞后几个步骤的影响很小，在长期运行中可以安全地忽略。

我们采用 SINDy 来执行在线学习任务，这意味着数据库必须随着探索和控制而逐步构建。在选择样本和在线构建数据库时可以采用不同的方法。这些技术的比较可以在 Kivinen 等人 [2004] 和 Van Vaerenbergh 与 Santamaria [2014] 中找到。

在本章进行的 SOL 实现中，我们假设数据库的最大大小为 $N_d$，然后我们不断将具有较大预测误差的样本添加到数据库中。因此，在任何步骤，我们将预测误差 $\hat{e}_k = \| \dot{x}_k - \hat{\dot{x}}_k \|$ 与平均值 $\bar{\hat{e}}_k = \sum_{i=1}^k \hat{e}_k / k$ 进行比较。因此，如果条件 $\hat{e}_k > \eta \bar{\hat{e}}_k$ 成立，我们将样本添加到数据库中，其中常数 $\eta > 0$ 调整阈值。选择较小的 $\eta$ 值将增加向数据库添加样本的速率。

此过程在循环中与控制更新一起进行，直到获得平均预测误差的界限，该界限允许控制器将系统调节到给定的参考状态。如果达到数据库中的最大样本数，我们将忘记最旧的样本并用最近的样本替换它。因此，$\eta$ 不应设置得太低，以避免快速遗忘较旧的有用样本。

### 5.4.4 局限性与实现注意事项

在本节中，我们讨论在运行算法之前应考虑的一些事项：

- 应该注意的是，尽管学习方法仅在仿真环境中进行了验证，但 SOL 算法旨在在实际问题中实现。因此，训练旨在实时在真实系统上进行，这要求算法具有计算和数据效率。
- 假定可以在感兴趣的区域内使环境安全，并且如果系统状态达到区域边界，则存在重置机制。这允许在有限数量的回合内进行试错，而不会对系统造成重大损害，直到可以保持稳定性。
- 考虑到控制问题的表述，控制和状态空间以及时间范围不能受到严格约束。然而，它们可以通过使用用户在目标 (5.2) 中指定的参数（包括 $R$、$Q$ 和 $\gamma$）进行调整。
- 根据实现的系统辨识技术，通常存在一些调优参数。拥有系统的初始知识可以极大地帮助设置这些参数，以及选择基函数集。

**注 5.4** 令 $\bar{D}_r = \{x \in D : \| x \| < r\}$。假设从 $P(0) = 0$ 开始的 (5.13) 的解 $P(t)$ 建立了一个控制器，使得闭环系统的解保持（或渐近保持）在 $D_r$ 中。我们可以执行渐近分析以证明 $P(t)$ 将导致非线性闭环系统的稳定控制器。更多细节请参见附录 11.1。然而，似乎通过在线计算 $P(t)$ 来理论上建立这种受控不变性特性具有挑战性。在引理 5.2 的证明中，使用了 FPRE 的显式解。然而，为了分析其在非线性系统上的性能，我们需要分析 FPRE 的扰动版本，这似乎从根本上更具挑战性。这种挑战也是预期的，因为在第 3 章介绍的 RL 方法（主要是策略迭代 (PI) 算法）中，总是假设存在一个初始稳定策略。在这里，我们不假设这样的初始策略。

假设我们可以证明闭环系统在平衡点附近某个区域内的渐近稳定性，我们进一步对控制器的最优性做如下注记。

**注 5.5** 假设注 5.4 的条件成立，并且通过选择足够小的折扣因子 $\gamma \to 0$ 获得了一个局部稳定控制器。那么，反馈控制规则收敛于由 (5.16) 给出的线性化系统的 LQR 控制。因此，所获得控制器的局部最优性是渐近保证的。更多细节请参见附录 11.2。

在第 5.4 节中，我们将基于所提出的最优控制框架建立一个在线学习算法。

### 5.4.5 近似动力学下的渐近收敛

考虑如下结构的系统：

$$\dot{x} = W\Phi + \sum_{j=1}^{m} W_j \Phi \hat{u}_j + \epsilon. \quad (5.21)$$

其中 $\hat{u}_j = -\Phi^T r_j^{-1} \hat{P} \Phi_x \hat{W}_j \Phi$ 是基于系统估计（$\hat{W}, \hat{W}_j$）得到的反馈控制规则。此外，$\epsilon$ 是 $D$ 中的有界近似误差。通过假设 $W = \hat{W} + \tilde{W}$ 和 $W_j = \hat{W}_j + \tilde{W}_j$，上式可重写为：

$$\dot{x} = \hat{W}\Phi + \sum_{j=1}^{m} \hat{W}_j \Phi \hat{u}_j + \Delta(t), \quad (5.22)$$

其中未识别的动力学被合并为 $\Delta(t)$。根据反馈控制 $u_j$ 在 $D$ 中有界的假设，我们有 $\| \Delta(t) \| \le \bar{\Delta}$。为了实现渐近收敛并增强控制器的鲁棒性，应考虑不确定性的影响。因此，我们引入一个辅助向量 $\rho$，得到

$$\dot{x} = \hat{W}\Phi + \sum_{j=1}^{m} \hat{W}_j \Phi \hat{u}_j + \Delta(t) + \rho - \rho$$
$$= \hat{W}_{\rho}\Phi + \sum_{j=1}^{m} \hat{W}_j \Phi \hat{u}_j + \Delta(t) - \rho,$$

其中假设 $\Phi$ 也包含常数基函数，我们调整了系统矩阵中对应的列以得到 $\hat{W}_{\rho}$。在 $\bar{\Delta} = 0$ 的情况下，利用注记 5.4，可以获得控制器 $\hat{u}$，使得闭环系统局部渐近稳定。对于 $\bar{\Delta} > 0$ 的情况，虽然当 $\bar{\Delta}$ 足够小时系统将保持稳定，但它可能不会渐近收敛到零。然后，类似于 Xian 等人 [2004] 和 Qu 与 Xu [2002] 的方法，我们得到如下 $\rho$ 以帮助将系统状态滑动到零：

$$\rho = \int_{0}^{t} [k_1 x(\tau) + k_2 \text{sign}(x(\tau))] d\tau,$$

其中 $k_1$ 和 $k_2$ 是正常数。可以证明，随着时间的推移 $\| \Delta(t) - \rho \| \to 0$，因此系统将渐近收敛到原点。

## 5.5 仿真结果

我们已在四个示例上实现了所提出的方法，这些示例根据假设 5.1 分为两类：(i) 动力学可以精确地用某些基函数的选择来表示，以及 (ii) 动力学包含一些需要在给定基函数空间中进行近似的项。

如前所述，在这些数值示例中，我们利用了 SINDy 算法进行辨识。然而，考虑到 SINDy 作为一种离线辨识算法已在 Brunton 等人 [2016] 和 Kaiser 等人 [2018] 中得到广泛研究，这里仿真的重点显然是所提出控制方案的特性，而非辨识部分。此处采用的 SINDy 算法是获取系统动力学的一个强大工具，具有良好的精度。但这在很大程度上取决于我们近似状态导数的效率。因此，在不同的实现中，可能需要更高的采样率或更高阶的导数近似。出于同样的原因，在所提出的示例中，使用的样本数量和获得的系统可能需要进一步调整，以匹配 Brunton 等人 [2016] 和 Kaiser 等人 [2018] 中报告的质量水平。

仿真在 Python 中进行，我们使用了 Vpython 模块 [Scherer 等人, 2000] 来生成图形。除非明确说明，否则所有示例的采样率均设置为 200 Hz（$h = 5$ ms）。控制输入值每隔一个时间步更新一次，这意味着更新率为 100 Hz。如果轨迹到达 $D$ 的边界或在未满足目标的情况下达到超时，则停止仿真。此外，如果调节目标是到达原点以外的点（$x \equiv 0$），我们通过重新定义 $x := x - x_{\text{ref}}$ 来考虑代价 (5.2)、值 (5.8) 以及获得的值参数微分方程 (5.13)。

### 5.5.1 可用给定基函数集辨识的系统

在以下两个示例中，我们假设构成系统动力学的基函数存在于 $\Phi$ 中。运行所提出的学习算法并获得值函数后辨识出的系统，显然取决于所使用的辨识算法及其调优参数。

在表 5.1 中，我们通过使用精确的 $\dot{x}$ 和导数的一阶近似来实现所提出的 SOL 算法，展示了辨识系统和相应值函数的变化。可以观察到，在摆的示例中，获得的两个方程都与精确系统 (5.23) 具有良好的匹配精度。另一方面，洛伦兹系统是一个更具挑战性的系统。因此，通过使用 $h = 5$ ms 对 $\dot{x}$ 进行一阶近似，只能获得动力学的近似，而如果使用精确的 $\dot{x}$，则可以辨识出精确系统 (5.24)。如图 5.1 和 5.2 所示，尽管使用近似状态变量获得的洛伦兹系统模型与精确动力学不完全匹配，但只要预测误差保持有界，获得的控制器就能成功解决调节问题。

表 5.1 通过所提出方法获得的系统动力学和相应的值函数，其中在不同场景下使用了状态变量的精确导数和近似导数

| 使用精确 $\dot{x}$ 获得 | 使用 $\dot{x} \approx (x_{k+1} - x_k)/h, h = 5$ ms 获得 |
| :--- | :--- |
| **摆 ($\Phi = \{1, x, \sin x\}$)** | |
| $\dot{x}_1 = -1.000x_2$ | $\dot{x}_1 = -1.011x_2$ |
| $\dot{x}_2 = -1.000x_2 - 19.600\sin(x_1) + 40.000u$ | $\dot{x}_2 = -0.995x_2 - 19.665\sin(x_1) + 40.098u$ |
| $V(x) = 1.974x_1^2 - 0.058x_2x_1 + 0.036x_2^2$ | $V(x) = 2.049x_1^2 - 0.058x_2x_1 + 0.036x_2^2$ |
| $-2.2\sin(x_1)x_1 - 0.077\sin(x_1)x_2$ | $-2.371\sin(x_1)x_1 - 0.077\sin(x_1)x_2$ |
| $+1.548\sin^2(x_1)$ | $+1.630\sin^2(x_1)$ |
| **混沌洛伦兹系统 ($\Phi = \{1, x, x^2, x^3, x_ix_j\}$), $i,j \in \{1, \dots, n\}, i \neq j$** | |
| $\dot{x}_1 = -10.000x_1 + 10.000x_2 + 1.000u$ | $\dot{x}_1 = -10.070x_1 + 9.973x_2 + 0.989u$ |
| $\dot{x}_2 = 28.000x_1 - 1.000x_2 - 1.000x_1x_3$ | $\dot{x}_2 = 0.993x_1 - 0.997x_2 + 8.483x_3 - 1.000x_1x_3$ |
| $\dot{x}_3 = -2.667x_3 + 1.000x_1x_2$ | $\dot{x}_3 = -8.483x_1 - 8.483x_2 - 2.666x_3 + 1.000x_1x_2$ |
| $V(x) = 30.377x_1^2 + 48.939x_2x_1 + 25.311x_2^2$ | $V(x) = 11.193x_1^2 + 8.389x_2x_1 + 42.855x_2^2$ |
| $+1.500x_3^2 - 1.873x_1x_2x_3 + 4.719x_1^2x_2^2$ | $-20.950x_3x_1 + 28.441x_3x_2 + 32.045x_3^2$ |
| $-3.291x_1^2x_3 + 1.469x_1x_3^2 - 0.012x_1^2x_2x_3$ | $-1.899x_1^2x_3 - 4.777x_1x_2^2 - 0.456x_1x_2x_3$ |
| | $+5.064x_1^2x_2^2 + 2.953x_1^2x_3^2 - 8.168x_1x_3^2$ |
| | $-2.633x_1^2x_3x_2 + 1.353x_1^2x_3^2$ |

图 5.1 使用表 5.1 中近似状态导数进行学习时洛伦兹系统的响应，其中从一个平衡点开始，我们将系统调节到另一个不稳定平衡点。

![](img/480ea1caf78525c9287e88962cb6abe4_126_0.png)

![](img/480ea1caf78525c9287e88962cb6abe4_127_0.png)

图 5.2 分别对应于图 5.1 的值、$P$ 的分量和预测误差。

#### 示例 1（摆）

系统的状态空间描述如下：

$$\dot{x}_1 = -x_2,$$
$$\dot{x}_2 = -\frac{g}{l} \sin(x_1) - \frac{k}{m} x_2 + \frac{1}{ml^2} u, \quad (5.23)$$

其中 $m = 0.1$ kg，$l = 0.5$ m，$k = 0.1$，$g = 9.8$ m/s$^2$。性能指标由 $Q = \text{diag}([1,1])$，$R = 2$ 的选择定义。

**目标：** 控制系统以稳定原本不稳定的平衡点 $x_{\text{ref}} \equiv 0$。

在表 5.1 中，列出了精确和近似 $\dot{x}$ 下学到的动力学和值函数。

#### 示例 2（混沌洛伦兹系统）

系统动力学定义为

$$\dot{x}_1 = \sigma(x_2 - x_1) + u,$$
$$\dot{x}_2 = -x_2 + x_1(\rho - x_3),$$
$$\dot{x}_3 = x_1 x_2 - \beta x_3, \quad (5.24)$$

其中 $\sigma = 10$，$\rho = 28$，$\beta = 8/3$。此外，我们设定性能指标为 $Q = \text{diag}([160, 160, 12])$，$R = 1$。该系统有两个不稳定的平衡点 $(\pm\sqrt{72}, \pm\sqrt{72}, 27)$，系统的轨迹围绕这些点振荡。

**目标：** 通过随机设置初始状态

$x_0 \in \{x \mid -40 \leq x_i \leq 40, i = 1, 2, 3\}$，

我们将系统稳定在不稳定平衡点 $(-\sqrt{72}, -\sqrt{72}, 27)$ 附近。

### 5.5.2 用给定基函数集近似的系统

接下来，我们将所提出的学习方案应用于另外两个基准示例。与之前的示例不同，这些系统的动力学包含一些无法用某些基函数表示的有理项。然而，可以获得局部近似，如图5.3–5.10所示，这对于成功解决调节问题已足够。

此外，如图5.11所示，包含了以下基准示例的图形仿真视频。

![](img/480ea1caf78525c9287e88962cb6abe4_128_0.png)

92 | 5 基于结构化在线学习的连续时间非线性系统控制

![](img/480ea1caf78525c9287e88962cb6abe4_129_0.png)

图5.4 分别对应于图5.3的值函数、$P$ 的分量和预测误差。

![](img/480ea1caf78525c9287e88962cb6abe4_129_1.png)

图5.5 展示了 $P$ 的分量收敛到通过求解代数Riccati方程得到的LQR解。因此，很明显，通过在线性系统上运行SOL算法，值函数的参数收敛到LQR解。

![](img/480ea1caf78525c9287e88962cb6abe4_130_0.png)

**图5.6** 对于线性系统，我们说明了由所提出的学习算法获得的反馈增益渐近收敛到图5.5中LQR解给出的最优增益。

![](img/480ea1caf78525c9287e88962cb6abe4_130_1.png)

**图5.7** 学习过程中的状态轨迹和控制信号，对应于图5.5和图5.6。

![](img/480ea1caf78525c9287e88962cb6abe4_131_0.png)

图5.8 (a). 展示了悬架系统在采用SOL算法学习控制时的受控和未受控轨迹。(b). 使用Jiang and Jiang [2017] John Wiley & Sons中提出的技术得到的未受控和受控轨迹。通过比较两个学习控制器的性能，可以验证结果是可比的。因此，SOL可以作为近似未知系统最优控制的替代方法。

![](img/480ea1caf78525c9287e88962cb6abe4_132_0.png)

图5.9 使用近似状态导数进行学习时，双倒立摆系统的响应。

![](img/480ea1caf78525c9287e88962cb6abe4_132_1.png)

图5.10 分别对应于图5.9的值函数、$P$ 的分量和预测误差。

96 | 5 基于结构化在线学习的连续时间非线性系统控制

![](img/480ea1caf78525c9287e88962cb6abe4_133_0.png)

图5.11 基准小车-摆杆和双倒立摆示例的图形仿真视图。视频可在以下地址访问：https://youtu.be/-j0vaHE9MZY。

#### 示例3（小车-摆杆起摆）

动力学方程如下：

$$\dot{x}_1 = x_2,$$
$$\dot{x}_2 = \frac{-u \cos(x_1) - mLx_2^2 \sin(x_1) \cos(x_1) + (M + m)g \sin(x_1)}{L(M + m \sin(x_1)^2)},$$
$$\dot{x}_3 = x_4,$$
$$\dot{x}_4 = \frac{u + m \sin(x_1)(Lx_2^2 - g \cos(x_1))}{M + m \sin(x_1)^2},$$
$$(5.25)$$

其中状态向量由摆杆偏离直立位置的角度、角速度以及小车的位置和速度组成，$m = 0.1$ kg，$M = 1$ kg，$L = 0.8$ m，$g = 9.8$ m/s$^2$。此外，我们选择 $Q = \text{diag}([60, 1.5, 180, 45])$，$R = 1$。

**目标：** 从接近摆杆稳定角度（$\pm \pi$）的某个初始角度开始，小车将摆杆起摆，使其达到并保持在给定为 $x_{\text{ref}} \equiv 0$ 的不稳定平衡点附近。

通过运行学习方案，识别出系统的近似如下：

$$\dot{x}_1 = 1.000x_2,$$
$$\dot{x}_2 = 12.934 \sin(x_1) + 0.230 \sin(x_3) - 1.234 \cos(x_1)u,$$
$$\dot{x}_3 = 0.995x_4,$$
$$\dot{x}_4 = 0.926 \sin(x_1) + 0.953u,$$
$$(5.26)$$

其中 $\Phi = \{1, x, x^2, x^3, \sin x, \cos x\}$。此外，考虑所假设的基函数，我们得到最优值函数如下：

$$V(x) = 59.712x_1^2 + 9.855x_2x_1 + 134.855x_2^2 + 9.587x_3x_1$$
$$+ 241.295x_3x_2 + 223.389x_3^2 + 4.418x_4x_1 + 222.022x_4x_2$$
$$+ 226.646x_4x_3 + 100.417x_4^2 - 63.050 \sin(x_1)x_1$$
$$+ 1098.765 \sin(x_1)x_2 + 2294.259\sin^2(x_1))$$
$$+ 984.786 \sin(x_1)x_3 + 909.030 \sin(x_1)x_4 - 1.712 \sin(x_3)x_1$$
$$+ 18.102 \sin(x_3)x_2 + 15.812 \sin(x_3)x_3 + 0.806\sin^2(x_3)$$
$$+ 75.231 \sin(x_3)\sin(x_1) + 15.072 \sin(x_3)x_4. \quad (5.27)$$

#### 示例4（小车上的双倒立摆）

定义 $y := [q \quad \theta_1 \quad \theta_2]^T$ 为小车位置和双摆偏离顶部平衡点的角度向量，系统动力学可以写成以下形式：

$$\dot{x} = \begin{bmatrix} \dot{y} \\ M^{-1}f(y, \dot{y}) \end{bmatrix}, \quad (5.28)$$

其中

$$M = \begin{bmatrix} m + m_1 + m_2 & l_1(m_1 + m_2)\cos(\theta_1) & m_2 l_2 \cos(\theta_2) \\ l_1(m_1 + m_2)\cos(\theta_1) & l_1^2(m_1 + m_2) & l_1 l_2 m_2 \cos(\theta_1 - \theta_2) \\ l_2 m_2 \cos(\theta_2) & l_1 l_2 m_2 \cos(\theta_1 - \theta_2) & l_2^2 m_2 \end{bmatrix},$$

$$f(y, \dot{y}) = \begin{bmatrix} l_1(m_1 + m_2)\dot{\theta}_1^2 \sin(\theta_1) + m_2 l_2 \dot{\theta}_2^2 \sin(\theta_2) - d_1 \dot{q} + u \\ -l_1 l_2 m_2 \dot{\theta}_2^2 \sin(\theta_1 - \theta_2) + g(m_1 + m_2)l_1 \sin(\theta_1) - d_2 \theta_1 \\ l_1 l_2 m_2 \dot{\theta}_1^2 \sin(\theta_1 - \theta_2) + g l_2 m_2 \sin(\theta_2) - d_3 \theta_2 \end{bmatrix},$$

$m = 6 \text{ kg}, m_1 = 3 \text{ kg}, m_2 = 1 \text{ kg}, l_1 = 1 \text{ m}, l_2 = 2 \text{ m}, d_1 = 10, d_2 = 1, \text{ and } d_3 = 0.5.$

**目标：** 我们从摆杆顶部不稳定平衡点 $\theta_1 = 0$ 和 $\theta_2 = 0$ 附近的随机角度开始运行系统，控制器必须学习将系统调节到 $x_{\text{ref}} \equiv 0$。

我们选择基函数为 $\Phi = \{1, x, x^2\}$。此外，性能指标定义为 $Q = \text{diag}([15, 15, 15, 1, 1, 1])$ 和 $R = 1$。获得的近似动力学的一个样本是

$$\dot{x}_1 = 0.998x_4, \quad \dot{x}_2 = 0.997x_5, \quad \dot{x}_3 = 0.996x_6,$$
$$\dot{x}_4 = 0.238x_1 - 4.569x_2 - 1.245x_3 - 1.891x_4 - 0.908x_6$$
$$\quad - 0.105x_2^2 + 5.0131u - 2.824x_2^2u,$$
$$\dot{x}_5 = 16.718x_2 - 2.328x_3 + 1.558x_4 - 0.598x_5 + 0.130x_6$$
$$\quad - 0.114x_2^2 - 4.9911u - 5.777x_2^2u - 0.690x_3^2u,$$
$$\dot{x}_6 = 0.123x_1 - 6.721x_2 + 9.032x_3 + 0.191x_5 - 0.358x_6$$
$$\quad + 0.969x_3^2 + 0.184x_6^2 - 1.898x_2^2u + 1.431x_3^2u. \quad (5.29)$$

应该注意的是，由于随机初始条件和数据库中的不同样本，在任何学习过程中都可能获得不同的系统近似。此外，考虑到系统的维度和识别系统(5.29)中的项数，获得的值函数包含许多多项式项，这是预期的。因此，为简洁起见，省略了获得的最优值函数。

### 5.5.3 比较结果

在本节中，我们将SOL获得的结果与文献中的其他技术进行比较。我们在两个示例上展示比较结果。在第一个示例中，我们考虑一个未知的线性系统。然后，我们将获得的值参数与同一系统的LQR解进行比较。在第二个示例中，我们将学习非线性系统与文献中提出的另一种学习技术进行比较。

#### 示例5（一个线性系统）

考虑以下线性系统：

$$\dot{x} = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ -0.1 & -0.5 & -0.7 \end{bmatrix} x + \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} u, \qquad (5.30)$$

取自Jiang and Jiang [2017]。目标定义为选择 $Q = I_3$ 和 $R = 1$。

通过这个例子，我们研究SOL算法收敛到最优控制。考虑到系统是线性的，可以通过求解ARE来计算最优解。我们将得到的解与SOL获得的值参数 $P$ 进行比较，其中选择的基向量仅包含常数和线性项，即 $\Phi = [1 \quad x^T]$。在图5.5中，可以清楚地观察到(5.13)的解收敛到通过求解ARE获得的最优参数。

此外，在图5.6中，我们将SOL获得的反馈增益与最优反馈增益进行比较。可以验证，由于系统是线性的，反馈控制规则(5.11)转换为具有恒定增益的线性反馈。在图5.6中，我们将此增益与通过求解LQR问题获得的最优增益进行比较，其中收敛到最优增益是明显的。

最后，在图5.7中，状态轨迹和控制信号展示了学习策略下系统的渐近稳定性。

#### 示例6（汽车悬架系统）

在这个例子中，我们将所提出的学习算法与Jiang and Jiang [2017]中采用的RL技术在非线性系统上进行比较。考虑以下非线性悬架系统：

$$\dot{x}_1 = x_2,$$
$$\dot{x}_2 = -\frac{k_s(x_1 - x_3) + k_n(x_1 - x_3)^3 + b_s(x_2 - x_4) - cu}{m_b},$$

$\dot{x}_3 = x_3,$
$\dot{x}_4 = \frac{k_s(x_1 - x_3) + k_n(x_1 - x_3)^3 + b_s(x_2 - x_4) - k_t x_3 - cu}{m_w}$,

其中系数取值为 $k_s = 16\ 000$, $k_n = \frac{k_s}{10}$, $k_t = 190\ 000$, $c = 10\ 000$, $m_b = 300$, $m_w = 60$, 以及 $b_s = 1000$。LQR目标函数定义为 $Q = \text{diag}([100,1,1,1])$, 且 $R = 1$。

为实现SOL算法，我们选择最高三阶的多项式基函数。此外，我们在学习控制中加入了一个小幅度的周期性探索信号 $u_e = 0.01 \sin(50t)$，以使系统辨识器能够收敛。

在Jiang和Jiang [2017]中，作者采用了一种基于平方和（SOS）规划的强化学习方法来学习该非线性系统的最优控制。为了将本文提出的基于模型的强化学习（MBRL）技术与Jiang和Jiang [2017]的方法进行比较，我们在图5.8 b中展示了在相同初始条件下，两种学习控制器作用下的系统轨迹。未受控的悬架系统本身是渐近稳定的。然而，使用控制器可以改善收敛结果。根据图5.8 b，显然两种技术都能有效地学习到相似的改进控制策略。

## 5.6 总结

针对控制调节问题，结构化动力学帮助我们解析地计算出迭代更新规则，以改进最优值函数。在基于模型的学习框架中，我们根据最新辨识的模型更新值函数。我们将所提出的学习算法应用于不同的基准算例。此外，对比结果证明了学习控制能够收敛到最优控制。基于计算复杂度以及在数值和图形仿真中观察到的性能，我们展示了将SOL算法作为一种在线基于模型的学习技术的一些潜在机会。

## 参考文献

S. N. Balakrishnan, Jie Ding, and Frank L. Lewis. Issues on stability of ADP feedback controllers for dynamical systems. *IEEE Transactions on Systems, Man, and Cybernetics, Part B (Cybernetics)*, 38(4):913–917, 2008.

Shubhendu Bhasin, Rushikesh Kamalapurkar, Marcus Johnson, Kyriakos G. Vamvoudakis, Frank L. Lewis, and Warren E. Dixon. A novel actor–critic–identifier architecture for approximate optimal control of uncertain nonlinear systems. *Automatica*, 49(1):82–92, 2013.

Steven L. Brunton, Joshua L. Proctor, and J. Nathan Kutz. Discovering governing equations from data by sparse identification of nonlinear dynamical systems. *Proceedings of the National Academy of Sciences of the United States of America*, 113(15):3932–3937, 2016.

Vladimir Gaitsgory, Lars Grüne, and Neil Thatcher. Stabilization with discounted optimal control. *Systems & Control Letters*, 82:91–98, 2015.

Yu Jiang and Zhong-Ping Jiang. *Robust Adaptive Dynamic Programming*. John Wiley & Sons, 2017.

Eurika Kaiser, J. Nathan Kutz, and Steven L. Brunton. Sparse identification of nonlinear dynamics for model predictive control in the low-data limit. *Proceedings of the Royal Society A*, 474(2219):20180335, 2018.

Rushikesh Kamalapurkar, Joel A. Rosenfeld, and Warren E. Dixon. Efficient model-based reinforcement learning for approximate online optimal control. *Automatica*, 74:247–258, 2016a.

Rushikesh Kamalapurkar, Patrick Walters, and Warren E. Dixon. Model-based reinforcement learning for approximate optimal regulation. *Automatica*, 64(C):94–104, 2016b.

Wei Kang and Lucas C. Wilcox. Mitigating the curse of dimensionality: Sparse grid characteristics method for optimal feedback control and hjb equations. *Computational Optimization and Applications*, 68(2):289–315, 2017.

Idris Kharroubi, Nicolas Langrené, and Huyên Pham. A numerical algorithm for fully nonlinear HJB equations: An approach by control randomization. *Monte Carlo Methods and Applications*, 20(2):145–165, 2014.

Jyrki Kivinen, Alexander J. Smola, and Robert C. Williamson. Online learning with kernels. *IEEE Transactions on Signal Processing*, 52(8):2165–2176, 2004.

Frank L. Lewis and Derong Liu. *Reinforcement Learning and Approximate Dynamic Programming for Feedback Control*. John Wiley & Sons, 2013.

Frank L. Lewis and Draguna Vrabie. Reinforcement learning and adaptive dynamic programming for feedback control. *IEEE Circuits and Systems Magazine*, 9(3):32–50, 2009.

William M. McEneaney. A curse-of-dimensionality-free numerical method for solution of certain HJB PDEs. *SIAM Journal on Control and Optimization*, 46(4):1239–1276, 2007.

Romain Postoyan, L. Buşoniu, D. Nešić, and Jamal Daafouz. Stability of infinite-horizon optimal control with discounted cost. In *53rd IEEE Conference on Decision and Control*, pages 3903–3908. IEEE, 2014.

Zhihua Qu and Jian-Xin Xu. Model-based learning controls and their comparisons using lyapunov direct method. *Asian Journal of Control*, 4(1):99–110, 2002.

David Scherer, Paul Dubois, and Bruce Sherwood. VPython: 3D interactive scientific graphics for students. *Computing in Science & Engineering*, 2(5):56–62, 2000.

Steven Van Vaerenbergh and Ignacio Santamaria. Online regression with kernels. In *Regularization, Optimization, Kernels, and Support Vector Machines*, Johan A.K. Suykens, Marco Signoretto, and Andreas Argyriou (eds.), pages 495–521. CRC Press, 2014.

Fei-Yue Wang, Huaguang Zhang, and Derong Liu. Adaptive dynamic programming: An introduction. *IEEE Computational Intelligence Magazine*, 4(2):39–47, 2009.

Avishai Weiss, Ilya Kolmanovsky, and Dennis S. Bernstein. Forward-integration Riccati-based output-feedback control of linear time-varying systems. In *Proceedings of the American Control Conference*, pages 6708–6714. IEEE, 2012.

Bin Xian, Darren M. Dawson, Marcio S. de Queiroz, and Jian Chen. A continuous asymptotic tracking control strategy for uncertain nonlinear systems. *IEEE Transactions on Automatic Control*, 49(7):1206–1211, 2004.

Huaguang Zhang, Lili Cui, Xin Zhang, and Yanhong Luo. Data-driven robust approximate optimal tracking control for unknown general nonlinear systems using adaptive dynamic programming method. *IEEE Transactions on Neural Networks*, 22(12):2226–2236, 2011.

# 6

## 一种用于未知动力学非线性跟踪的结构化在线学习方法

动力系统控制中最常见的问题之一是跟踪期望的参考轨迹，这在各种实际应用中都能找到。在本章中，我们将结构化在线学习（SOL）框架扩展到具有未知动力学的跟踪问题。与调节问题类似，跟踪控制的应用可以从基于模型的强化学习（MBRL）中受益，后者能更高效地处理参数更新。本章提出的结果发表于Farsi和Liu [2021]。

## 6.1 引言

跟踪期望的参考轨迹是动力系统控制中最经典的目标之一，在许多实际应用中经常遇到。然而，通过传统方法设计有效的跟踪控制器通常需要对模型有充分的了解，并且任何特定应用都涉及大量的计算和考量。另一方面，强化学习（RL）技术提出了一种适应性更强的框架，对系统动力学知识的要求较少。

在本章中，我们将第5章获得的结果扩展到未知连续动力系统的跟踪问题。在第6.2节中，我们提出了一种基于非线性动力学特定结构的近似最优跟踪控制框架，其中假设了线性二次型折扣代价函数。第6.3节提供了将所获框架作为基于学习的方法实现的细节。第6.4节在两个基准算例上报告了两个数值结果，以说明所提出的方法。

## 6.2 用于跟踪控制的结构化在线学习

考虑非线性控制仿射系统

$$\dot{x} = f(x) + g(x)u, \tag{6.1}$$

其中 $x \in D \subseteq \mathbb{R}^n$ 和 $u \in U \subseteq \mathbb{R}^m$ 分别是状态和控制输入。此外，$f : D \rightarrow \mathbb{R}^n$ 和 $g : D \rightarrow \mathbb{R}^{n \times m}$。

**假设 6.1** $f$ 和 $g$ 的每个分量都可以在感兴趣的紧致域内，通过某些基函数 $\phi_i \in C^1 : D \rightarrow \mathbb{R}$（$i = 1, 2, \dots, p$）的线性组合来辨识或有效近似。

因此，(6.1) 可重写如下：

$$\dot{x} = W\Phi(x) + \sum_{j=1}^{m} W_j \Phi(x) u_j, \tag{6.2}$$

其中 $W$ 和 $W_j \in \mathbb{R}^{n \times p}$ 是对于 $j = 1, 2, \dots, m$ 获得的系数矩阵，且

$$\Phi(x) = [x^T \ \phi_{n+1}(x) \ \dots \ \phi_p(x)]^T.$$

**注 6.1** (6.2) 中采用的结构基于这样一个事实：基函数的线性组合提供了获得解析控制方法的机会。同时，我们可以利用各种可用的辨识技术。

**注 6.2** 关于假设6.1，在本章中，我们不会对任何特定的辨识方法进行收敛性分析。相反，我们将专注于控制器设计过程，使得问题表述和设计允许交替使用不同的辨识方法。因此，本节针对给定的 $W$ 和 $W_j$ 介绍控制技术。然而，在实现中，将使用这些权重的估计值，这将在第6.3节中讨论。

**假设 6.2** 给定的参考轨迹 $y_{\text{ref}}(t) : \mathbb{R} \rightarrow \mathbb{R}^d$ 是以下形式动力系统的一个特解

$$\dot{y}_{\text{ref}} = M\Psi(y_{\text{ref}}), \tag{6.3}$$

其中

$$\Psi(y_{\text{ref}}) = [y_{\text{ref}}^T \ \psi_{d+1}(y_{\text{ref}}) \ \dots \ \psi_q(y_{\text{ref}})]^T$$

是一组基函数，$M \in \mathbb{R}^{d \times q}$ 是系数矩阵。该系统可视为虚拟指令生成器，通过选择多样的基函数，它可以支持广泛的信号，从简单的斜坡或正弦信号到更复杂的信号。

在最优跟踪问题中，假设一个代价泛函来衡量性能。从初始条件 $x_0 = x(0)$ 出发，沿轨迹最小化以下折扣线性二次代价：

$$J(x_0, u) = \lim_{T \to \infty} \int_0^T e^{-\gamma t} \left( (Cx - y_{\text{ref}})^T Q (Cx - y_{\text{ref}}) + u^T R u \right) dt, \tag{6.4}$$

其中 $Q \in \mathbb{R}^{d \times d}$ 是半正定矩阵，$\gamma \ge 0$ 是折扣因子，$R \in \mathbb{R}^{m \times m}$ 是一个对角矩阵，其对角线元素均为正值，由设计准则给定。此外，对应于 $y_{\text{ref}}$ 的维度，使用 $C \in \mathbb{R}^{d \times n}$ 选择状态的一个子集，其中对应于被测状态的项为1，其余为零。

对于闭环系统，假设反馈控制律为

$$u = \omega(x(t), y_{\text{ref}}(t))$$

对于 $t \in [0, \infty)$，最优控制由下式给出：

$$\omega^* = \underset{u(\cdot) \in \Gamma(x_0)}{\text{argmin}} J(x_0, u(\cdot)), \tag{6.5}$$

其中 $\Gamma(x_0)$ 是容许控制信号的集合。

**引理 6.1** *通过最小化*

$$J(x_0, u) = \lim_{T \to \infty} \int_0^T e^{-\gamma t} \left( \bar{\Phi}^T \bar{Q} \bar{\Phi} + u^T R u \right) dt, \tag{6.6}$$

*得到的最优跟踪控制，等价于在假设 (6.4) 下求解 (6.5)，其中*

$$\bar{\Phi}(x, y_{\text{ref}}) = \left[ (Cx)^T \ y_{\text{ref}}^T \ \phi_{(d+1)}(x) \ \dots \ \phi_{(p)}(x) \ \psi_{(d+1)}(y_{\text{ref}}) \ \dots \ \psi_{(q)}(y_{\text{ref}}) \right]^T, \tag{6.7}$$

且

$$\bar{Q} = \text{diag} \left( \begin{bmatrix} Q & -Q \\ -Q & Q \end{bmatrix}, \mathbf{0}_{(p+q-2d) \times (p+q-2d)} \right) \tag{6.8}$$

是一个分块对角矩阵，除第一个分块（对应于线性基 $Cx$ 和 $y_{\text{ref}}$）外，其余元素均为零。

*证明：* 将性能指标 (6.4) 用基向量 $[(Cx)^T \ y_{\text{ref}}^T]$ 和一个半正定矩阵（定义为 (6.8) 中的非零分块）重写是直接的。之后，将得到的代价再次变换到基 $\Phi$ 的空间，以得到形式 (6.6)，其中我们假设 (6.8)。

**注 6.3** 在某些特定应用中，在跟踪给定轨迹时，我们可能需要同时惩罚不在被跟踪状态列表 $y_{\text{ref}}$ 中的某些其他状态的增长。这种情况仍然可以通过分块对角矩阵 (6.8) 来处理，即在 (6.8) 的第二个分块的对角线上，为该特定状态分配一个非零值。

现在，考虑系统动力学 (6.2) 和指令生成器 (6.3)。我们将增广系统定义如下：

$$\dot{z} = \begin{bmatrix} \dot{x} \\ \dot{y}_{\text{ref}} \end{bmatrix} = F\Phi + \sum_{j=1}^{m} G_j \Phi u_j, \qquad (6.9)$$

其中系统矩阵 $F$ 和 $G_j$ 是通过根据 $\Phi$ 中条目的顺序重新排列 (6.2) 和 (6.3) 的系数矩阵的分块条目而得到的。

通过定义哈密顿量，(6.6) 对应的哈密顿-雅可比-贝尔曼 (HJB) 方程如下给出：

$$-\frac{\partial}{\partial t}(e^{-\gamma t}V) = \min_{u(\cdot) \in \Gamma(x_0)} \left\{ H = e^{-\gamma t} \left( \Phi^T \bar{Q} \Phi + u^T R u \right) + e^{-\gamma t} \frac{\partial V}{\partial z} \left( F\Phi + \sum_{j=1}^{m} G_j \Phi u_j \right) \right\}. \qquad (6.10)$$

然后，我们采用一种近似方案来估计一个参数化的值函数 $V : D \times [0, \infty) \rightarrow \mathbb{R}$，使其满足上述偏微分方程。

与文献中其他近似最优控制方法（如 Zhang et al. [2011], Bhasin et al. [2013], Kamalapurkar et al. [2016a], and Zhu et al. [2016]）不同，我们使用二次型来参数化值函数，如下所示：

$$V = \Phi^T P \Phi, \qquad (6.11)$$

其中 $P$ 是一个对称矩阵。

正如 Farsi and Liu [2020] 中所建议并在第5章中讨论的，在乘积空间 $\Lambda := \Phi \times \Phi$ 中定义 $V$ 提供了参数化值函数的紧凑形式，并且通过仅在 $\Phi$ 中包含有限数量的基，可以在乘积空间 $\Lambda$ 中生成各种基。需要注意的是，在SOL中以矩阵形式更新参数将大大减少更新参数所需的计算量，其中涉及的矩阵乘法将保持与 $\Phi$ 的维度一样低。另一方面，在其他参数更新方法（如梯度下降）中，涉及维度为集合 $\Lambda$ 中元素数量的矩阵乘法，这是一个比 $\Phi$ 大得多的集合。

假设 (6.11)，哈密顿量写为：

$$H = e^{-\gamma t}(\bar{\Phi}^T \bar{Q} \bar{\Phi} + u^T R u) + e^{-\gamma t} \left( \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi} \right)^T \left( F \bar{\Phi} + \sum_{j=1}^m G_j \bar{\Phi} u_j \right) + e^{-\gamma t} \left( F \bar{\Phi} + \sum_{j=1}^m G_j \bar{\Phi} u_j \right)^T \left( \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi} \right).$$

下面，我们基于其分量重写 $u$ 的二次项，假设 $r_j \neq 0$ 是 $R$ 对角线上的第 $j$ 个分量：

$$H = e^{-\gamma t} \left( \bar{\Phi}^T \bar{Q} \bar{\Phi} + \sum_{j=1}^m r_j u_j^2 + \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} F \bar{\Phi} + \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} \left( \sum_{j=1}^m G_j \bar{\Phi} u_j \right) + \bar{\Phi}^T F^T \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi} + \left( \sum_{j=1}^m u_j \bar{\Phi}^T G_j^T \right) \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi} \right). \quad (6.12)$$

对于第 $j$ 个系统输入，如果满足以下条件，则得到的哈密顿量被最小化：

$$\frac{\partial H}{\partial u_j} = 2 r_j u_j + 2 \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} G_j \bar{\Phi} = 0, \quad j = 1, 2, \dots, m. \quad (6.13)$$

因此，最优控制输入计算如下：

$$u_j^* = -\bar{\Phi}^T r_j^{-1} P \frac{\partial \bar{\Phi}}{\partial z} G_j \bar{\Phi}. \quad (6.14)$$

然后，我们将得到的最优反馈控制律和值函数代入 (6.10)，得到

$$-e^{-\gamma t} \bar{\Phi}^T \dot{P} \bar{\Phi} + \gamma e^{-\gamma t} \bar{\Phi}^T P \bar{\Phi} = e^{-\gamma t} \left( \bar{\Phi}^T \bar{Q} \bar{\Phi} + \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} F \bar{\Phi} + \bar{\Phi}^T F^T \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi} + \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} \left( \sum_{j=1}^m G_j \bar{\Phi} r_j^{-1} \bar{\Phi}^T G_j^T \right) \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi} - 2 \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} \left( \sum_{j=1}^m G_j \bar{\Phi} r_j^{-1} \bar{\Phi}^T G_j^T \right) \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi} \right).$$

经过一些整理，我们得到

$$-\Phi^T P \bar{\Phi} + \gamma \bar{\Phi}^T P \bar{\Phi} = \bar{\Phi}^T \bar{Q} \bar{\Phi}$$
$$- \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} \left( \sum_{j=1}^m G_j \Phi r_j^{-1} \bar{\Phi}^T G_j^T \right) \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi}$$
$$+ \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} F \bar{\Phi} + \bar{\Phi}^T F^T \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi}.$$

最后，满足此方程的一个充分条件如下获得：

$$-\dot{P} = \bar{Q} + P \frac{\partial \bar{\Phi}}{\partial z} F + F^T \frac{\partial \bar{\Phi}^T}{\partial z} P - \gamma P$$
$$- P \frac{\partial \bar{\Phi}}{\partial z} \left( \sum_{j=1}^m G_j \Phi r_j^{-1} \bar{\Phi}^T G_j^T \right) \frac{\partial \bar{\Phi}^T}{\partial z} P. \quad (6.15)$$

求解此类方程的标准方法是向后积分，这需要完全了解系统，包括所有时间范围内的权重 $F$ 和 $G_j$。结果，获得一个 $P$ 值，它实现了最优值函数 (6.11)，并导致最优控制 (6.14)。回顾注 6.2，可以采用所提出的方法来设计已知系统的跟踪控制。然而，在本章中，我们专注于学习问题，其中精确的系统模型可能一开始并不知道。因此，我们将获得的微分方程向前传播。这将提供一个机会，在任何步骤在线更新我们对系统动力学的估计以及控制规则。

### 6.2.1 线性情况下的稳定性和最优性

在本节中，分析所提出的控制框架在一个特殊情况下，其中虚拟目标和跟踪器系统都是线性的。

基于 Riccati 微分方程前向传播的最优控制方法的最优性和稳定性在第5章中已详细讨论。因此，利用引理 5.2，我们可以通过使用微分 Riccati 方程的前向解来保证获得一个稳定控制器，此外，当 $t \to \infty$ 时，预期会收敛到线性二次调节器 (LQR) 控制。

因此，下面以线性系统为例，并与经典 LQR 公式建立联系，我们将证明对于线性系统这一特殊情况，所提出的方法等价于 LQR 框架。这使我们能够为线性情况下的所提出的跟踪控制方法提供保证。

## 6.2 基于SOL的学习型跟踪控制

**命题 6.1** 考虑可控线性系统 $\dot{x} = Ax + Bu_1$ 与线性指令生成器 $\dot{y}_{\text{ref}} = Ay_{\text{ref}} + Bu_{\text{d}}$，其中 $u_{\text{d}}$ 为给定期望输入。此外，跟踪性能指标由式(6.4)给出，其中 $C = I_{n \times n}$。那么，当 $\gamma \to 0$ 时，由式(6.15)的解构造的最优反馈控制(6.14)，以及在选择 $\bar{\Phi} = [x \quad y_{\text{ref}} \quad 1]^T$ 下的最优值(6.11)，将趋近于广义误差系统的LQR反馈控制，其增益为 $k = r_1^{-1}\bar{S}\bar{B}$：

$$
\frac{\mathrm{d}}{\mathrm{d}t} \begin{bmatrix} x \\ e \\ 1 \end{bmatrix} = \tilde{A} \begin{bmatrix} x \\ e \\ 1 \end{bmatrix} + \tilde{B}u_1, \tag{6.16}
$$

其中 $\tilde{A} = \begin{bmatrix} A & 0 & 0 \\ 0 & A & Bu_{\text{d}} \\ 0 & 0 & 0 \end{bmatrix}$，$\tilde{B} = [B \quad -B \quad 0]^T$，$e$ 为跟踪误差，$S$ 在任意 $t \in [0, \infty)$ 由著名的连续时间微分Riccati方程的解给出：

$$
\dot{S} = \tilde{Q} - S\tilde{B}r_1^{-1}\tilde{B}^T S + S\tilde{A} + \tilde{A}^T S. \tag{6.17}
$$

**证明：** 在这种情况下，每个跟踪器和目标动力学的线性基，加上一个常数基1，将足以实现所提出的方法。因此，我们选择 $\bar{\Phi} = [x \quad y_{\text{ref}} \quad 1]^T$ 进行后续推导。请注意，这不会影响一般性，包含额外的基只会在计算中增加更多的零列。然后，增广系统(6.9)变为

$$
\dot{z} = \begin{bmatrix} \dot{x} \\ \dot{y}_{\text{ref}} \end{bmatrix} = \underbrace{\begin{bmatrix} A & 0 & 0 \\ 0 & A & Bu_{\text{d}} \end{bmatrix}}_{F} \bar{\Phi} + \underbrace{\begin{bmatrix} 0 & 0 & B \\ 0 & 0 & 0 \end{bmatrix}}_{G_1} \bar{\Phi} u_1. \tag{6.18}
$$

类似于第6.2节中提出的流程，最优控制应满足HJB方程

$$
\bar{\Phi}^T \dot{P} \bar{\Phi} + \gamma \bar{\Phi}^T P \bar{\Phi} = \bar{\Phi}^T \begin{bmatrix} Q & -Q & 0 \\ -Q & Q & 0 \\ 0 & 0 & 0 \end{bmatrix} \bar{\Phi} + u_1^{*T} r_1 u_1^* + \left( \bar{\Phi}^T P \frac{\partial \bar{\Phi}}{\partial z} \right) \dot{z} + \dot{z}^T \left( \frac{\partial \bar{\Phi}^T}{\partial z} P \bar{\Phi} \right). \tag{6.19}
$$

其中

$$
P = \begin{bmatrix} P_1 & P_2 & P_3 \\ P_2^T & P_4 & P_5 \\ P_3^T & P_5^T & P_6 \end{bmatrix}.
$$

在此步骤中，我们将 $y_{\text{ref}} = x + e$ 代入式(6.19)。相应地，我们重新定义 $z := [x \ e]^T$ 和 $\tilde{\Phi} := [x \ e \ 1]$。因此，增广系统(6.18)可以用新定义重写，其中增广系统矩阵变为

$$
G_1 := \begin{bmatrix} 0 & 0 & B \\ 0 & 0 & -B \end{bmatrix},
$$

而 $F$ 保持不变。

现在，通过代入最优控制(6.14)并考虑变量替换，式(6.19)等价于

$$
\tilde{\Phi}^T S \tilde{\Phi} + \gamma \tilde{\Phi}^T S \tilde{\Phi} = \tilde{\Phi}^T \tilde{Q} \tilde{\Phi} - \tilde{\Phi}^T S \frac{\partial \tilde{\Phi}}{\partial z} G_1 \tilde{r}_1^{-1} \tilde{\Phi}^T G_1^T \frac{\partial \tilde{\Phi}^T}{\partial z} S \tilde{\Phi} + \tilde{\Phi}^T S \frac{\partial \tilde{\Phi}}{\partial z} F \tilde{\Phi} + \tilde{\Phi}^T F^T \frac{\partial \tilde{\Phi}^T}{\partial z} S \tilde{\Phi}, \quad (6.20)
$$

其中 $\tilde{Q} = \text{diag}([0, Q, 0])$。为简洁起见，我们省略了详细计算，但可以通过一些努力使用引理6.1来验证其等价性，并且

$$
S = \begin{bmatrix} P_1 + P_4 + P_2 + P_2^T & P_2 + P_4 & P_3 + P_5 \\ P_2^T + P_4^T & P_4 & P_5 \\ P_3^T + P_5^T & P_5^T & P_6 \end{bmatrix}.
$$

通过代入

$$
\frac{\partial \tilde{\Phi}}{\partial z} = \begin{bmatrix} I & 0 \\ 0 & I \\ 0 & 0 \end{bmatrix},
$$

并定义

$$
\tilde{A} = \frac{\partial \tilde{\Phi}}{\partial z} F = \begin{bmatrix} A & 0 & 0 \\ 0 & A & B u_d \\ 0 & 0 & 0 \end{bmatrix},
$$

$$
\tilde{B} = \frac{\partial \tilde{\Phi}}{\partial z} G_1 \tilde{\Phi} = [B \ -B \ 0]^T
$$

我们可以从式(6.20)得出结论：

$$
\dot{S} = \tilde{Q} - S \tilde{B} \tilde{r}_1^{-1} \tilde{B}^T S + S \tilde{A} + \tilde{A}^T S - \gamma S. \quad (6.21)
$$

当 $\gamma \to 0$ 时，这给出了广义误差系统(6.16)的著名连续时间微分Riccati方程(6.17)。此外，LQR反馈增益 $k = \tilde{r}_1^{-1} \tilde{B}^T S$ 可以通过 $\tilde{B}$ 的定义获得。

对于线性时不变系统，式(6.17)的稳态解实现了保证误差渐近稳定性和解最优性的最优反馈控制。然而，在强化学习设置中，以及在时变系统中，我们只能依赖于系统的当前知识，因此依赖于微分Riccati方程的连续演化。对于这类线性情况，闭环系统的稳定性是有保证的（参见引理5.2，其中通过扩展Prach等人[2015]的结果提供了收敛性分析）。

第6.3节将讨论将非线性最优跟踪控制实现为MBRL方法的细节。

## 6.3 基于SOL的学习型跟踪控制

最初，SOL方法是为解决镇定和调节问题而提出的[Farsi and Liu, 2020]。我们在第5章详细讨论了用于调节问题的SOL方法。在本章的第6.2节中，我们展示了可以通过扩展SOL的基本思想来获得跟踪控制器，这在某种程度上统一了动力学和最优控制目标，从而在解决最优控制问题时获得一些灵活性。因此，我们得到了一个状态相关的矩阵微分方程(6.15)，其解提供了非线性最优跟踪控制的参数，这些参数取决于参考和状态轨迹。接下来，我们将简要回顾基于模型的学习框架。

我们从某个 $x_0 \in D$ 开始运行系统，持续一个长度为 $h$ 的时间步长。然后，通过采样输入、系统状态和参考轨迹，我们评估 $\bar{\Phi}$，它与增广状态导数 $\dot{z}$ 的近似值一起用于更新我们对增广系统的估计，包括系统和指令生成器动力学系数。之后，估计的权重和当前测量的状态用于在某个时间步长内积分式(6.15)。紧接着，通过应用式(6.14)更新控制循环中下一次迭代的控制值。

考虑系统权重更新如下：

$$
[\hat{F} \hat{G}_1 \dots \hat{G}_j]_k = \underset{[F,G_1,G_j]_k}{\text{argmin}} E(\dot{z}_k, [F, G_1, \dots G_j]_k, \Theta(z_k, u_k)),
$$

其中 $k$ 是时间步长，$E(\cdot)$ 是所采用辨识技术中定义的代价函数。此外，我们通过使用在时间 $t_k$ 从系统和参考轨迹获得的测量值来构造

$$
\Theta(z_k, u_k) = [\bar{\Phi}^T(z_k) \ \bar{\Phi}^T(z_k)u_{1k} \ \dots \ \bar{\Phi}^T(z_k)u_{mk}]^T \tag{6.22}
$$

为了解决式(6.22)，可以在各种应用中交替使用不同的方法，例如非线性动力学稀疏辨识（SINDy）[Brunton et al., 2016]、递归最小二乘法、神经网络，每种方法都有其自身的优点和缺点。

**注 6.4** 应当注意，通过式(6.22)估计真实动力学通常并非易事。然而，对于任何特定的估计技术，这在系统辨识文献中都是一个被充分研究的主题。著名的输入信号持续激励是可以通过在控制中添加探索信号来满足的常见要求之一。

**注 6.5** 根据应用，指令生成器动力学(6.3)可能是已知的或未知的。如果动力学是已知的，我们在考虑增广系统时初始化相关的系数。这将加速辨识过程。

在控制更新过程中，初始条件 $P_0$ 的推荐选择是一个适当维度的零方阵。然后，可以使用现成的求解器来有效积分式(6.15)。这还需要在任何时间步长评估 $\partial\Phi/\partial z_k$。由于基 $\Phi$ 是预先选择的，偏导数可以解析计算并存储为函数。因此，它们可以以与 $\Phi$ 本身类似的方式为任何 $z_k$ 进行评估。

## 6.4 仿真结果

为了说明所提出的SOL跟踪方法的有效性，我们在两个基准非线性系统上实现了它。如Farsi和Liu [2020]以及第5章所示，SOL可用于解决具有未知动力学的非线性系统的调节问题，包括基准摆和Lorenz系统示例。接下来，我们借用这两个示例来研究基于SOL框架推导的跟踪控制方法的特性。对于仿真结果，我们使用Runge-Kutta求解器来积分系统动力学。这些数据被视为测量值以替代物理实验。

在这些基准示例中，我们使用SINDy [Brunton et al., 2016]通过最新的测量值更新模型。然而，考虑到该辨识技术已被研究并作为一种数据高效且鲁棒的方法引入[Brunton et al., 2016; Kaiser et al., 2018]，我们将专注于所提出控制方案的特性，而不是仿真中的辨识过程。

此外，观察到所获模型的精度直接取决于状态导数测量的精度，这在实际应用中可能成为噪声源，导致控制器失效。通过这些仿真，我们假设能够完全获取状态信息。随后，我们使用单步后向近似法获得状态导数，该方法可通过考虑更多步骤来潜在改进。

我们在Python中进行了仿真，包括通过Vpython模块生成的3D图形[Scherer et al., 2000]。所有仿真的采样率均为200 Hz（$h = 5$ ms）。相应地，控制输入值以100 Hz的频率计算。在学习过程中，为模拟给定系统的真实行为，我们从感兴趣区域内随机选择的初始条件出发，以足够精度积分微分方程。然而，我们仅允许在符合采样率的时间步进行测量。

此外，在以下示例中，我们使用候选基函数
$$\{1, x, x^2, x^3, \sin x, \cos x, x_i x_j\},$$
其中 $i, j \in \{1, \dots, n\}, i \neq j$，且对向量 $x$ 的运算假定为逐分量进行，并定义了一个基函数子类，例如 $x^2 = \{x_1^2, \dots, x_n^2\}$。因此，假设6.1成立。

### 6.4.1 摆系统的跟踪控制

用于摆系统仿真的状态空间模型由下式给出
$$\dot{x}_1 = -x_2,$$
$$\dot{x}_2 = -\frac{g}{l} \sin(x_1) - \frac{k}{m} x_2 + \frac{1}{ml^2} u, \tag{6.23}$$
其中 $m = 0.1$ kg, $l = 0.5$ m, $k = 0.1$, 且 $g = 9.8$ m/s$^2$。期望性能由矩阵 $Q = \text{diag}([2, 7])$, $R = 1$, $\gamma = 1$ 表征。

该系统的仿真分两种不同场景进行。在第一种场景中，我们假设拥有角度和角速度的完整状态参考轨迹。因此，我们尝试使用正弦和斜坡参考信号，如下所示。
$$(a) : \begin{cases} y_{1_{\text{ref}}} = -\sin(t), \ y_{2_{\text{ref}}} = \cos(t). \end{cases} \quad , \quad (b) : \begin{cases} y_{1_{\text{ref}}} = -t, \ y_{2_{\text{ref}}} = 1, \end{cases} \tag{6.24}$$
其中对应的状态通过在(6.1)中选择 $C = \text{diag}([1, 1])$ 来测量。

图6.1和图6.2分别展示了从随机初始条件出发，系统对正弦和斜坡参考信号的响应。如图所示，尽管学习过程在零先验经验下运行，但它能够通过快速学习动力学和最优跟踪控制器来有效跟踪参考信号。

![img/480ea1caf78525c9287e88962cb6abe4_151_0.png](img/480ea1caf78525c9287e88962cb6abe4_151_0.png)

**图6.1** 从随机选择的初始条件出发，实现的学习方法在一次运行中摆系统的控制和状态，用于跟踪如(6.24a)所示的全状态正弦参考信号。

在第二种场景中，为更好地检验主要结果中提出的跟踪控制方案，我们假设仅提供角位置轨迹作为参考，其中 $C = \text{diag}([1, 0])$ 且 $Q = 2$。因此，控制目标仅基于角位置误差定义。因此，不应期望跟踪结果与前一种情况一样平滑。然而，如图6.3所示，通过完美跟踪角位置实现了目标，此外，另一个状态在可接受程度上仍类似于未给定的目标轨迹。

### 6.4.2 混沌洛伦兹系统的同步

洛伦兹系统以其在不稳定平衡点附近的混沌行为而闻名。作为一个说明性示例（图6.4），我们的目标是同步两个从不同初始条件出发的洛伦兹系统。这是通过测量其中一个系统的状态作为目标系统，然后利用所提出的基于学习的跟踪控制技术控制另一个系统随时间跟踪这些目标状态来实现的。我们假设对系统动力学和参数没有先验知识。因此，目标系统和跟踪器的动力学与跟踪控制器一起在线学习。仿真中使用的系统动力学描述如下：

$$\dot{x}_1 = \sigma(x_2 - x_1) + u,$$
$$\dot{x}_2 = -x_2 + x_1(\rho - x_3),$$
$$\dot{x}_3 = x_1x_2 - \beta x_3,$$

其中 $\sigma = 10$, $\rho = 28$, 且 $\beta = 8/3$。此外，我们将性能标准设置为 $Q = \text{diag}([280, 280, 210])$, $R = 0.05$, 和 $\gamma = 200$，并选择 $C$ 为单位矩阵以匹配目标系统提供的全状态参考。图6.5展示了学习过程中受控系统和目标轨迹的演化以及控制作用。图6.6显示了跟踪值及其参数。显示同步细节的仿真视频已上传至 https://youtu.be/1SnvDyb_7Os。

## 6.5 总结

本章介绍了一种用于未知动力学非线性跟踪的在线学习方法。我们假设非线性控制仿射动力学由一组基函数结构化表示。相应地，我们制定了一个最优跟踪控制，其中目标函数被重新定义以符合结构化系统。该性能度量和以二次形式参数化的值函数通过求解一个导出的矩阵微分方程被近似最小化。因此，该公式使我们能够构建一个基于学习的跟踪控制框架，该框架仅依赖于系统状态和参考轨迹的在线测量。在仿真结果中，所提出的学习方法展示了对完全或部分提供的参考轨迹的满意跟踪。考虑到所获值参数更新规则的计算复杂度有所改善，未来的研究将包括解决实际限制，并相应地获得用于实际应用的端到端平台。

![img/480ea1caf78525c9287e88962cb6abe4_153_0.png](img/480ea1caf78525c9287e88962cb6abe4_153_0.png)

**图6.3** 从随机选择的初始条件出发，实现的学习方法在一次运行中摆系统的控制和状态，其中仅提供角度轨迹作为待跟踪的参考。

![img/480ea1caf78525c9287e88962cb6abe4_153_1.png](img/480ea1caf78525c9287e88962cb6abe4_153_1.png)

**图6.4** 用于同步混沌洛伦兹系统的3D仿真视图。视频可访问：https://youtu.be/1SnvDyb_7Os。

![img/480ea1caf78525c9287e88962cb6abe4_154_0.png](img/480ea1caf78525c9287e88962cb6abe4_154_0.png)

**图6.5** 从随机初始条件出发，学习与给定参考轨迹同步时洛伦兹系统的状态和获得的控制。

![img/480ea1caf78525c9287e88962cb6abe4_154_1.png](img/480ea1caf78525c9287e88962cb6abe4_154_1.png)

**图6.6** 学习洛伦兹系统跟踪控制器时值函数和参数的演化，对应于图6.5。

## 参考文献

- Shubhendu Bhasin, Rushikesh Kamalapurkar, Marcus Johnson, Kyriakos G. Vamvoudakis, Frank L. Lewis, and Warren E. Dixon. A novel actor–critic–identifier architecture for approximate optimal control of uncertain nonlinear systems. *Automatica*, 49(1):82–92, 2013.
- Steven L. Brunton, Joshua L. Proctor, and J. Nathan Kutz. Discovering governing equations from data by sparse identification of nonlinear dynamical systems. *Proceedings of the National Academy of Sciences of the United States of America*, 113(15):3932–3937, 2016.
- Milad Farsi and Jun Liu. Structured online learning-based control of continuous-time nonlinear systems. *IFAC-PapersOnLine*, 53(2):8142–8149, 2020.
- Milad Farsi and Jun Liu. A structured online learning approach to nonlinear tracking with unknown dynamics. In *Proceedings of the American Control Conference*, pages 2205–2211. IEEE, 2021.
- Eurika Kaiser, J. Nathan Kutz, and Steven L. Brunton. Sparse identification of nonlinear dynamics for model predictive control in the low-data limit. *Proceedings of the Royal Society A*, 474(2219):20180335, 2018.
- Rushikesh Kamalapurkar, Joel A. Rosenfeld, and Warren E. Dixon. Efficient model-based reinforcement learning for approximate online optimal control. *Automatica*, 74:247–258, 2016.
- Anna Prach, Ozan Tekinalp, and Dennis S. Bernstein. Infinite-horizon linear-quadratic control by forward propagation of the differential Riccati equation. *IEEE Control Systems Magazine*, 35(2):78–93, 2015.
- David Scherer, Paul Dubois, and Bruce Sherwood. VPython: 3D interactive scientific graphics for students. *Computing in Science & Engineering*, 2(5):56–62, 2000.

黄光、崔丽丽、张鑫和罗艳红。基于自适应动态规划方法的未知一般非线性系统数据驱动鲁棒近似最优跟踪控制。*IEEE神经网络汇刊*，22(12):2226–2236，2011。

朱元恒、赵冬斌和李祥军。使用强化学习技术求解无系统动力学的连续时间非线性最优跟踪问题。*IET控制理论与应用*，10(12):1339–1347，2016。

# 7 具有稳定性保证的分段学习与控制

在本章中，我们扩展了结构化在线学习框架，以允许使用更灵活的分段参数化模型。目标是提高计算复杂度，同时保持学习的灵活性。我们还希望为未知系统提供闭环稳定性分析，并在学习过程中提供稳定性保证。为此，分段学习框架便于使用基于优化的技术进行高效验证。本章介绍的结果首次出现在Farsi等人[2022]的研究中。

### 7.1 引言

在第5章中，我们使用一组基函数来参数化系统模型。为此，已证明一组多项式或三角函数基在紧致域上以任意精度逼近不同函数是有效的。尽管例如一组多项式基已知足以作为通用逼近器，但在给定域上紧密逼近动力学所需的基函数数量可能非常高。事实上，基函数的数量取决于感兴趣的域，较大的域可能表现出需要更大基函数集的非线性特性。这严重阻碍了实现，尤其是在在线学习和控制环境中。

在另一种方法中，我们不是添加许多基函数来覆盖大的感兴趣域，而是将域划分为若干部分，每个部分可以独立处理，并使用有限数量的基函数。采用分段模型将通过保持更新模型所需的在线计算量在可处理范围内，从而极大地改进学习。

尽管计算有所改进，但如果选择大量的分段，学习的数据效率可能会降低。考虑到模型参数的总数与分段数量相关，分段模型可能比基于基函数的学习涉及更多参数。

事实上，数据效率和计算效率之间存在权衡，可以通过所采用的分段数量来控制。

本章其余部分按以下顺序呈现。第7.2节阐述问题。在第7.3节中，我们提出了一种分段学习和控制框架，其中我们首先获得系统的估计，然后以闭环形式求解近似最优控制。在第7.4节中，我们基于观测值提供了所识别分段模型中不确定性的上界。在第7.5节中，获得的不确定性界限被用于为闭环系统综合一个李雅普诺夫函数。在第7.6节中，讨论了两个基准示例，以数值验证该方法。

### 7.2 问题阐述

考虑控制仿射形式的非线性系统

$$\dot{x} = F(x, u) = f(x) + g(x)u = f(x) + \sum_{j=1}^{m} g_j(x)u_j, \quad (7.1)$$

其中 $x \in D \subseteq \mathbb{R}^n$, $u \in U \subseteq \mathbb{R}^m$, $f : D \rightarrow \mathbb{R}^n$, 且 $g : D \rightarrow \mathbb{R}^{n \times m}$。

沿从初始条件 $x(0) = x_0$ 开始的轨迹最小化的代价泛函，考虑为以下线性二次型形式：

$$J(x_0, u) = \lim_{T \rightarrow \infty} \int_{0}^{T} e^{-\gamma t} (x^T Q x + u^T R u) dt, \quad (7.2)$$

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

$$x_{k+1} = \tilde{F}_{\mathrm{d}}(x_k, u_k) = \tilde{A}_{\sigma}x_k + \sum_{j=1}^{m} \tilde{B}_{j\sigma}u_{jk} + \tilde{C}_{\sigma} + \tilde{d}_{\sigma}, \tag{7.13}$$

其中 $\tilde{A}_{\sigma}$、$\tilde{B}_{j\sigma}$ 和 $\tilde{C}_{\sigma}$ 是与 (7.12) 维数相同的离散系统矩阵。此外，我们重新调整不确定性边界为 $\tilde{d}_{\sigma} := h\tilde{d}_{\sigma}$，其中 $h$ 表示时间步长。

我们将带有控制 $u_{jk} = \omega_j(x_k)$ 的不确定闭环系统表示为：

$$x_{k+1} = \tilde{F}_{\mathrm{d,cl}}(x_k). \tag{7.14}$$

对于该系统，令凸集 $\tilde{D} = \{x \in D | Z_{\tilde{D}}x \leq z_{\tilde{D}}\}$ 为用户定义的感兴趣区域，我们希望在该区域内获得一个吸引域 (ROA)。

#### 寻找 Lyapunov 函数

我们总结了一种改进版的技术，用于获取 Lyapunov 函数，该技术最初由 Chen 等人 [2020] 针对带有神经网络控制器的确定性闭环系统提出。因此，我们修改了该算法以允许不确定性与反馈控制 (7.7) 共存。

该过程包括两个阶段，迭代执行，直到获得并验证一个 Lyapunov 函数，或者得出结论：在给定的候选集中不存在 Lyapunov 函数。

在第一阶段，我们假设一组初始 Lyapunov 候选函数，形式为 (7.15)。然后，学习器搜索一个子集，对于该子集，可以保证 Lyapunov 差分相对于从系统收集的一组样本是负定的。如果存在这样的子集，学习器会提议该子集中的一个元素作为 Lyapunov 候选函数。

在第二阶段，提出的 Lyapunov 候选函数在原始系统上进行验证。注意到学习器仅使用有限数量的样本来建议 Lyapunov 候选函数，它可能对不确定系统的所有演化都无效。因此，验证器要么认证该 Lyapunov 候选函数，要么找到一个点作为反例，该候选函数在此点失效。该样本被添加到从系统收集的样本集中。然后，我们使用更新后的样本集再次进入学习器阶段。

该算法在一个循环中运行，我们从学习器中的空样本集开始。然后，我们继续提出一个 Lyapunov 候选函数，并在循环的每次迭代中添加一个反例。随着样本集的增长，Lyapunov 候选集在每次迭代中都会缩小，直到它被验证，或者集合中没有剩余元素，这意味着不存在这样的 Lyapunov 函数。

#### Lyapunov 函数的学习与验证

假设 $u_j = -r_j^{-1} B_{j\sigma}^T P_{3\sigma} x_k$，并定义 $\tilde{A}_{\text{cl},\sigma} = \tilde{A}_{\sigma} - \sum_{j=1}^m r_j^{-1} \tilde{B}_{j\sigma} B_{j\sigma}^T P_{\sigma}$，离散闭环系统变为 $x_{k+1} = \tilde{A}_{\text{cl},\sigma} x_k + \tilde{C}_{\sigma} + d_{\sigma}$。

现在，考虑 Lyapunov 函数：

$$V(x_k, \hat{P}) = \begin{bmatrix} x_k \\ x_{k+1} \end{bmatrix}^T \hat{P} \begin{bmatrix} x_k \\ x_{k+1} \end{bmatrix} \quad (7.15)$$

其特征由 $\hat{P} \in \mathscr{F}$ 描述，其中

$$\mathscr{F} = \{\hat{P} \in \mathbb{R}^{2n \times 2n} | 0 \leq \hat{P} \leq I, V(x_{k+1}, \hat{P}) - V(x_k, \hat{P}) < 0,$$
$$\forall x_k \in \tilde{D} \setminus \{0\}, d_{\sigma} \in \Delta_{\sigma}\}.$$

Lyapunov 函数的结构由 Chen 等人 [2020] 提出，他们采用分段二次函数来参数化 Lyapunov 函数。这种方法结合了非单调 Lyapunov 函数 [Ahmadi and Parrilo, 2008] 和有限步 Lyapunov 函数 [Bobiti and Lazar, 2016, Aeyels and Peuteman, 1998] 技术，通过观察接下来的几步来提供保证。应当注意的是，Lyapunov 函数在任何单一步骤内不一定是递减的，但在所考虑的有限步骤内必须是递减的。

**学习器** 为了实现一个 Lyapunov 函数，需要一种机制在 $\mathscr{F}$ 中寻找合适的 $\hat{P}$ 值。为此，我们通过仅考虑 $(\tilde{D}, \Delta)$ 中的有限数量元素来获得 $\mathscr{F}$ 的过近似。让我们首先将 Lyapunov 函数的增量定义为：

$$\Delta V(x, \hat{P}) = V(\tilde{F}_{\text{d,cl}}(x), \hat{P}) - V(x, \hat{P})$$
$$= \begin{bmatrix} \tilde{F}_{\text{d,cl}}(x) \\ \tilde{F}_{\text{d,cl}}^{(2)}(x) \end{bmatrix}^T \hat{P} \begin{bmatrix} \tilde{F}_{\text{d,cl}}(x) \\ \tilde{F}_{\text{d,cl}}^{(2)}(x) \end{bmatrix} - \begin{bmatrix} x \\ \tilde{F}_{\text{d,cl}}(x) \end{bmatrix}^T \hat{P} \begin{bmatrix} x \\ \tilde{F}_{\text{cl}}(x) \end{bmatrix},$$

其中 $\tilde{F}_{\text{d,cl}}^{(2)}(x) = \tilde{F}_{\text{d,cl}}(\tilde{F}_{\text{d,cl}}(x))$。

---

128 | 7 具有稳定性保证的分段学习与控制

定理 7.2 设假设 7.1–7.4 成立，且 $(r_{x\sigma}^*, r_{u\sigma}^*)$ 由 (7.8) 和 (7.9) 的解给出。那么，对于所有未访问点 $x \in \Upsilon_{\sigma}$ 和 $u \in U$，预测误差的上界可如下获得：

$|F_i(x, u) - \hat{F}_i(x, u)| \leq \bar{d}_{\sigma i} = \varrho_{ui} r_{u\sigma}^* + \varrho_{xi} r_{x\sigma}^* + \bar{d}_{\epsilon i} + \hat{\varrho}_{ui} r_{u\sigma}^* + \hat{\varrho}_{xi} r_{x\sigma}^*.$ (7.10)

证明：根据 Lipschitz 条件，对于任意 $(x, u) \in \Upsilon_{\sigma}$，以下成立：

$|F_i(x, u) - F_i(x^{s*}, u^{s*})|$
$\leq |F_i(x, u) - F_i(x, u^{s*})| + |F_i(x, u^{s*}) - F_i(x^{s*}, u^{s*})|$
$\leq \varrho_{ui} \|u - u^{s*}\| + \varrho_{xi} \|x - x^{s*}\|.$ (7.11)

图 7.3 根据样本间隙获取不确定性边界的方案。黑点表示测量值。

此外，我们有系统的估计 $\hat{F}(x, u)$。那么，差值有界：

$|F_i(x, u) - \hat{F}_i(x, u)|$
$\leq |F_i(x, u) - F_i(x^{s*}, u^{s*})| + |F_i(x^{s*}, u^{s*}) - \hat{F}_i(x, u)|$
$\leq |F_i(x, u) - F_i(x^{s*}, u^{s*})| + |F_i(x^{s*}, u^{s*}) - \hat{F}_i(x^{s*}, u^{s*})|$
$\quad + |\hat{F}_i(x^{s*}, u^{s*}) - \hat{F}_i(x, u)|$
$\leq \varrho_{ui} \|u - u^{s*}\| + \varrho_{xi} \|x - x^{s*}\| + \bar{d}_{e\sigma i} + |\hat{F}_i(x^{s*}, u^{s*}) - \hat{F}_i(x, u)|$
$\leq \varrho_{ui} \|u - u^{s*}\| + \varrho_{xi} \|x - x^{s*}\| + \bar{d}_{e\sigma i} + |\hat{F}_i(x^{s*}, u^{s*}) - \hat{F}_i(x^{s*}, u)|$
$\quad + |\hat{F}_i(x^{s*}, u) - \hat{F}_i(x, u)|$
$\leq \varrho_{ui} \|u - u^{s*}\| + \varrho_{xi} \|x - x^{s*}\| + \bar{d}_{e\sigma i} + \hat{\varrho}_{ui} \|u - u^{s*}\| + \hat{\varrho}_{xi} \|x - x^{s*}\|,$

在最后一步中，我们使用了不等式 (7.11) 和根据样本在定理 7.1 中获得的界。然后，考虑到 $\hat{F}_i(x, u)$ 是已知的，我们可以轻松计算相应的 Lipschitz 常数 $\hat{\varrho}_{ui}$ 和 $\hat{\varrho}_{xi}$。与最近样本 $(x^{s*}, u^{s*})$ 的最大距离发生在由半径 $r_{x\sigma}^*$ 和 $r_{u\sigma}^*$ 给出的样本间隙中。这得出误差的总界如下：

$|F_i(x, u) - \hat{F}_i(x, u)| \leq \varrho_{ui} r_{u\sigma}^* + \varrho_{xi} r_{x\sigma}^* + \bar{d}_{e\sigma i} + \hat{\varrho}_{ui} r_{u\sigma}^* + \hat{\varrho}_{xi} r_{x\sigma}^*$

此外，假设给定 $N_s$ 个样本的集合如下：
$$\mathcal{S} = \{(x, \breve{F}_{\mathrm{d},\mathrm{cl}}(x), \breve{F}_{\mathrm{d},\mathrm{cl}}^{(2)}(x))_1, \ldots, (x, \breve{F}_{\mathrm{d},\mathrm{cl}}(x), \breve{F}_{\mathrm{d},\mathrm{cl}}^{(2)}(x))_{N_s}\}.$$
请注意，$\mathcal{S}$ 隐式地包含了扰动输入和状态的样本。
现在，利用 $\mathcal{S}$，我们得到过近似
$$\tilde{\mathcal{F}} = \{\hat{P} \in \mathbb{R}^{2n \times 2n} | 0 \le \hat{P} \le I, \Delta V(x, \hat{P}) \le 0, \forall x \in \mathcal{S}, d_{\sigma} \in \Delta_{\sigma}\}.$$
为了在 $\tilde{\mathcal{F}}$ 中找到一个元素，存在高效的迭代技术，即众所周知的割平面法。例如，参见 Atkinson 和 Vaidya [1995]、Elzinga 和 Moore [1975] 以及 Boyd 和 Vandenberghe [2007]。在 Chen 等人 [2020] 中，解析中心割平面法 (ACCPM) [Goffin 和 Vial, 1993, Nesterov, 1995, Boyd 和 Vandenberghe, 2004] 被用于一个优化问题：
$$\hat{P}^{(i)} = \arg \min_{\hat{P}} - \sum_{x \in \mathcal{S}_i} \log(-\Delta V(x, \hat{P})) - \log \det (I - \hat{P}) - \log \det (\hat{P}), \quad (7.16)$$
其中 $i$ 是迭代索引。如果可行，第一项中的对数障碍函数保证了解在 $\tilde{\mathcal{F}}$ 内，且满足 Lyapunov 差分的负定性。另外两项确保 $0 \le \hat{P}^{(i)} \le I$。该解给出了一个基于第 $i$ 阶段样本集 $\mathcal{S}_i$ 的 Lyapunov 函数 $V$。另一方面，如果不存在解，则可得出集合 $\tilde{\mathcal{F}}$ 为空。

##### 验证器

由 (7.16) 建议的 Lyapunov 函数候选可能无法保证对所有 $x \in \bar{D}$ 和 $d_{\sigma} \in \Delta_{\sigma}$ 的渐近稳定性，因为只考虑了采样空间。因此，在下一步中，我们需要验证该 Lyapunov 函数候选对于不确定系统的有效性。为此，基于分段仿射 (PWA) 系统的凸包公式求解一个混合整数二次规划 (MIQP)：
$$\max_{x^l, u^l, d^l, \omega} \begin{bmatrix} x^1 \\ x^2 \end{bmatrix}^T \hat{P}^{(i)} \begin{bmatrix} x^1 \\ x^2 \end{bmatrix} - \begin{bmatrix} x^0 \\ x^1 \end{bmatrix}^T \hat{P}^{(i)} \begin{bmatrix} x^0 \\ x^1 \end{bmatrix} \quad (7.17)$$
约束条件为
$$Z_D x^0 \le z_D, \|x^0\|_{\infty} \ge \epsilon \quad (7.18)$$
$$u^l = \omega(x^l) \quad (7.19)$$
$$Z_{\sigma} x_{\sigma}^l \le \mu_{\sigma}^l z_{\sigma}, Z_u u_{\sigma} \le \mu_{\sigma}^l z_u, |d_{\sigma i}^l| \le \mu_{\sigma}^l \bar{d}_{\sigma i}, \quad (7.20)$$
$$(1, x^l, u^l, d^l, x^{l+1}) = \sum_{\sigma=1}^{N_{\sigma}} (\mu_{\sigma}^l, x_{\sigma}^l, u_{\sigma}^l, d_{\sigma}^l, A_{\sigma} x_{\sigma}^l + B_{\sigma} u_{\sigma}^l + \mu_{\sigma}^l c_{\sigma} + d_{\sigma}^l) \quad (7.21)$$
$$\mu_{\sigma} \in \{0, 1\}, \quad \forall \sigma \in \{1, \ldots, N_{\sigma}\}, i \in \{1, \ldots, n\}, j \in \{0, 1\}, \quad (7.22)$$
其中，在 (7.18) 中，原点周围半径为 $\epsilon$ 的球被排除在状态集之外，并且 $\epsilon$ 被选择得足够小。这是由于注 7.1 以及当接近原点时目标函数的数值变得非常小的事实。这使得在原点附近验证目标的负定性变得非常困难。关于算法实现的更多细节，我们请读者参阅 Chen 等人 [2020]。

系统由 (7.21) 和 (7.22) 给出。为了在混合整数问题中定义分段系统，类似于 Chen 等人 [2020]，我们使用了 Marcucci 和 Tedrake [2019] 中提出的分段模型的凸包公式。然而，为了考虑不确定性，我们构建了一个略有不同的系统，其中定义了额外的变量来建模扰动输入。

约束条件 (7.18) 和 (7.20) 分别定义了初始条件集、状态集、控制输入集和扰动输入集。此外，反馈控制由 (7.19) 实现。

为了证明闭环系统是渐近稳定的，要求混合整数二次规划 (MIQP) (7.17) 返回的最优值为负。否则，最优解的参数 $(x^{0*}, x^{1*}, x^{2*})$ 将作为反例添加到样本集 $\mathcal{S}$ 中。

### 7.5.3 ACCPM 的收敛性

ACCPM 搜索二次 Lyapunov 函数的收敛性和复杂性在 Sun 等人 [2002] 和 Chen 等人 [2020] 中进行了讨论，其中获得了算法退出前所需步数的上界。

> **引理 7.1** 设 $\mathcal{F}$ 是 $\mathbb{R}^{n \times n}$ 的一个凸子集。此外，存在 $P_{\text{center}} \in \mathbb{R}^{n \times n}$ 使得 $\{P \in \mathbb{R}^{n \times n} \mid \| P - P_{\text{center}} \|_F \leq \epsilon \} \subseteq \mathcal{F}$，其中使用 Frobenius 范数，且 $\mathcal{F} \subseteq \{P \in \mathbb{R}^{n \times n} | 0 \leq P \leq I\}$。那么，中心割平面算法最多在 $O(n^3 / \epsilon^2)$ 步内结束。

*证明：* 证明参见 Sun 等人 [2002] 和 Chen 等人 [2020]。$\blacksquare$

#### 稳定性分析

结合第 7.4 节中的不确定性界和本节中基于 Lyapunov 的验证结果，我们能够证明闭环系统的以下实际稳定性结果。

> **定理 7.3** 假设 MIQP (7.17) 产生负的最优值。令 $B_\epsilon$ 表示集合 $\{x \in \mathbb{R}^n | \|x\|_\infty \leq \epsilon\}$，即原点周围无穷范数下半径为 $\epsilon$ 的球。那么集合 $B_\epsilon$ 对于闭环系统 (7.14) 是渐近稳定的。$V$ 的最大子水平集，即对于某个 $c$ 的 $\{x \in \mathbb{R}^n | V(x) \leq c\}$，包含在 $\bar{D}$ 中，是真实吸引域 (ROA) 的一个已验证的欠近似。

证明：根据验证器的条件，如果 MIQP (7.17) 返回的最优值为负，我们已有效验证了以下 Lyapunov 条件：

$V(0) = 0, \quad V(x) > 0, \quad \forall x \in \bar{D} \setminus \{0\}, \tag{7.23}$

$V(\bar{F}_{d, cl}(x)) - V(x) < 0, \quad \forall x \in \bar{D} \setminus B_{\epsilon}, d \in \Delta_{\sigma}. \tag{7.24}$

对于不确定的闭环系统 (7.14)。根据集合稳定性的标准 Lyapunov 分析 [Haddad 和 Chellaboina, 2011, Jiang 和 Wang, 2001]，集合 $B_{\epsilon}$（即原点周围无穷范数下半径为 $\epsilon$ 的球）对于系统 (7.14) 是渐近稳定的。此外，$V(x)$ 的任何子水平集，即对于某个 $c$ 的 $\{x \in \mathbb{R}^n \mid V(x) \leq c\}$，只要包含在 $\bar{D}$ 中，就包含在 $B_{\epsilon}$ 的吸引域内。

**注 7.1** 由于存在非零的加性不确定性界，不能期望精确收敛到原点。这个问题通过提供收敛到原点一个小邻域（即 $B_{\epsilon}$）的保证来解决。通过在原点周围收集足够的样本，通过辨识系统的模式 $\sigma = 0$ 获得系统的局部近似，其定义域包含原点，而当 $x_k \to 0$ 时，$d_{\sigma}$ 可以变得任意小。通过这样做，我们可以使定理 7.3 中的 $\epsilon$ 任意小，稳定性结果在实际上等同于原点的渐近稳定性。或者，可以假设存在一个局部稳定控制器，当进入原点的一个小邻域时可以切换到该控制器。在这种情况下，可以实现渐近稳定性。

## 7.6 数值结果

为了验证所提出的分段学习和验证技术，我们在摆系统 (5.23) 和动态车辆系统 [Pepy 等人, 2006] 上实现了该方法。此外，我们将结果与文献中提出的其他技术进行了比较。为了进行公平的比较，我们采用了 Chang 等人 [2019] 中的系统参数。所有仿真均在 2.6 GHz Intel Core i5 CPU 上使用 Python 3.7 完成。

### 7.6.1 摆系统

对于摆系统，我们分三个部分讨论仿真结果。在第一部分，我们将解释辨识具有分段反馈控制的不确定 PWA 模型的过程。在第二部分，我们验证闭环不确定系统并在 $\bar{D}$ 中获得一个吸引域 (ROA)。在第三部分，我们将展示比较结果。

#### 识别与控制

控制目标是将摆稳定在由 $x_{eq} = (0, 0)$ 给出的顶部平衡点。首先，我们从学习一个带有不确定性边界和反馈控制的分段模型开始。为此，我们按照第 7.3.1 节讨论的方式对系统进行采样并更新模型。我们将采样时间设置为 $h = 5$ ms。相应地，值函数和控制规则按照第 7.3.3 节所述进行在线更新。然后，为了验证值在每个模式内递减，只需使用第 7.4 节获得的结果计算不确定性边界。

为了可视化摆系统 (5.23) 中的非线性，我们在图 7.4 中描绘了假设 $u = 0$ 时的第二个动态，其中第一个动态仅为线性的。学习过程通过图 7.5 中的几个阶段进行了说明。在从左数的第一列中，我们仅展示了 $u = 0$ 时第二个动态的估计，以便与图 7.4 进行比较。因此，可以观察到系统辨识器能够用分段模型紧密逼近非线性（图 7.6）。

应当注意，学习从包含原点在其定义域内的模式开始，我们将其标记为 $\sigma = 0$。随着我们在 $\Upsilon_0$ 中收集更多随机样本，我们可以有效降低原点附近模型的不确定性，并获得一个局部控制器。然后，我们逐渐扩展采样区域，以训练 PWA 模型中的其余部分。

> **注 7.2** 值得一提的是，通过继续采样，可以获得的模型和不确定性边界可以进一步改进。在此实现中，我们仅执行采样，直到获得的不确定性边界允许我们验证 PWA 系统每个部分的递减值函数。

![](img/480ea1caf78525c9287e88962cb6abe4_172_0.png)

**图 7.4** 假设 $u = 0$ 时摆系统 (5.23) 第二个动态的视图，即 $f_2(x_1, x_2)$。

![](img/480ea1caf78525c9287e88962cb6abe4_173_0.png)

**图 7.5** PWA 模型学习动态的过程逐步展示，显示了辨识器的收敛性。子图 (a)-(f) 显示了随着样本数量增加，$f_1(x_1, x_2)$ 估计的改进。

![](img/480ea1caf78525c9287e88962cb6abe4_174_0.png)

**图 7.6** 为了更好地说明学习过程，提供了与图 7.5 结果相对应的不确定性边界的逐步结果。显然，误差边界在每一步都得到了改进。

#### 验证

在系统辨识和反馈控制完成后，我们可以应用基于 MIQP 问题的验证算法。如 Chen 等人 [2020] 所做，我们在 CVXpy [Diamond and Boyd, 2016] 中使用 MOSEK [MOSEK ApS, 2020] 求解器实现了学习器，并在 Gurobi 9.1.2 [Gurobi Optimization, 2020] 中实现了验证器。

我们选择 $\bar{D}$ 使得 $x_1$ 和 $x_2 \in [-6, 6]$。为了验证系统，我们运行算法并获得了一个矩阵 $\hat{P}$，该矩阵表征了如 (7.15) 所示的 Lyapunov 函数。

$$
\hat{P} = \begin{bmatrix} 0.69371067 & 0.02892586 & 0.1944487 & 0.05196313 \\ 0.02892586 & 0.26941371 & 0.02718769 & -0.21348358 \\ 0.1944487 & 0.02718769 & 0.69518109 & 0.05041737 \\ 0.05196313 & -0.21348358 & 0.05041737 & 0.33469316 \end{bmatrix}.
$$

相关 Lyapunov 函数在 $\bar{D}$ 中的最大水平集在图 7.8a 中描绘为闭环系统的吸引域。此外，我们展示了受控系统的不同轨迹，通过在原点周围构建吸引域来确认已验证的 Lyapunov 函数。

#### 比较结果

为了突出所提出的分段学习方法的优点，我们比较了文献中不同方法获得的吸引域。Chang 等人 [2019] 提出了一种用于稳定性验证的神经网络 Lyapunov 函数。根据 Chang 等人 [2019]，在摆系统上使用线性二次调节器和平方和进行的比较显示了基于神经网络的 Lyapunov 方法的显著优势。遵循 Chang 等人 [2019] 的比较结果，我们在图 7.8b 中将我们方法获得的吸引域与神经网络、平方和以及线性二次调节器技术进行了比较。显然，如 Chang 等人 [2019] 所示，使用非单调 Lyapunov 函数的分段控制器获得的吸引域明显大于神经网络、平方和以及线性二次调节器算法获得的吸引域。

### 7.6.2 带有侧滑的动态车辆系统

在本节中，为了更好地展示所提出算法的优点，我们在一个更复杂的系统上实现了该方法。车辆系统的运动学模型没有考虑系统在高速下可能发生侧滑的真实行为。因此，Pepy 等人 [2006] 提出了一个更现实的车辆动力学模型，本章实现了该模型（图 7.7）。

根据 Pepy 等人 [2006]，我们介绍了所实现的车辆动力学模型。让我们定义状态 $x$ 和 $y$ 为二维空间中质心的坐标，$\theta$ 为车辆的航向角，$v_y$ 为横向速度，$r$ 为航向角速率。此外，系统的输入由前轮转角 $\delta_f$ 给出。然后，假设纵向速度 $v_x$ 恒定，车辆的动力学模型可以写成如下形式：

$$
\dot{v}_y = -\frac{C_{af} \cos \delta_f + C_{ar}}{mv_x} v_y + \frac{-L_f C_{af} \cos \delta_f + L_r C_{ar}}{I_z v_x} r + \frac{C_{af} \cos \delta_f}{m} \delta_f,
$$

$$
\dot{r} = \left( \frac{-L_f C_{af} \cos \delta_f + L_r C_{ar}}{mv_x} - v_x \right) v_y - \frac{L_f^2 C_{af} \cos \delta_f + L_r^2 C_{ar}}{I_z v_x} r + \frac{L_f C_{af} \cos \delta_f}{I_z} \delta_f,
$$

$$
\dot{x} = v_x \cos \theta - v_y \sin \theta,
$$

$$
\dot{y} = v_x \sin \theta + v_y \cos \theta,
$$

$$
\dot{\theta} = r, \tag{7.25}
$$

其中 $C_{cf}$ 和 $C_{cr}$ 表示前后轮的侧偏刚度系数。此外，质心到前后轮的距离由 $L_f$ 和 $L_r$ 给出（图 7.8）。

![](img/480ea1caf78525c9287e88962cb6abe4_176_0.png)

**图 7.7** 提供了采样过程的逐步结果和获得的样本间隙，这些结果对应于图 7.5 和 7.6 中的结果。显然，通过在不同步骤中获取更多样本并扩展学习区域，样本间隙得到了有效减少。

![](img/480ea1caf78525c9287e88962cb6abe4_177_0.png)

**图 7.8** (a) 对于 $x_1$ 和 $x_2 \in [-6, 6]$，展示了获得的闭环 PWA 系统的吸引域。均匀网格表示 PWA 系统的模式。系统在相图中的多条轨迹被展示，其中颜色图表示向量场中的大小。(b) 对于 $x_1$ 和 $x_2 \in [-6, 6]$，展示了闭环系统吸引域的比较结果，以及系统的轨迹。线性二次调节器、神经网络和平方和的比较结果改编自 Chang 等人 [2019]。

#### 识别与控制

控制目标是使车辆在二维地图中与目标点 $(x,y)_{\text{goal}} = (70, 70)$ 的距离最小化。为了实现该目标，我们让车辆从一些随机的初始位置和航向角值开始运行。然后，通过不同的回合循环执行识别和控制过程。在此系统中，类似于 Pepy 等人 [2006]，假设车辆的纵向速度恒定。因此，为了最小化控制目标给出的代价，车辆会收敛到目标点周围的某个圆形路径，这确实是所定义问题的最优路径。图 7.9 包含了一个学习回合内的仿真结果，包括状态和控制信号、每个状态的预测误差、值函数和模式。

### 7.6.3 运行时结果比较

为了分析所提出技术的计算方面，我们提供了在学习动态和获得控制时的运行时结果，适用于

## 7.7 总结

针对具有不确定动态的非线性系统调节问题，本文提出了一种分段非线性仿射框架，其中每个分段负责在局部区域的学习和控制。随后，在所提框架的一个特定案例中，我们聚焦于以著名的PWA系统形式进行学习，并为此提出了一种基于优化的验证方法，该方法考虑了估计的不确定性边界。我们使用摆系统作为基准算例来展示数值结果。据此，我们获得了由学习到的Lyapunov函数的水平集所形成的吸引域（ROA）。此外，与文献中其他控制方法的比较表明，所提框架在吸引域方面实现了显著的提升。作为另一个例子，我们在一个具有显著更多分段数和维度的动态车辆系统上实现了所提方法。结果表明，该方法能够高效地扩展，因此有望实时应用于更复杂的实际问题。

142 | 7 具有稳定性保证的分段学习与控制

图 7.10 对已实现的算例，分别给出了辨识和控制过程的运行时间结果比较。

所提框架被视为一种在线技术。因此，在实际应用中，实时辨识和控制的计算复杂度变得更为重要。因此，我们在此关注在线学习过程的复杂度，而非可以离线完成的验证技术。图 7.10 包含了辨识单元和控制单元分别的运行时间结果。据此，辨识器和控制器分别最多可在 1 毫秒和 20 毫秒内更新。由此可见，对于更高维度且分段数也更多的系统，考虑到系统的特性，其计算量仍然保持在可处理的范围内，从而允许实时应用。

## 参考文献

- Dirk Aeyels and Joan Peuteman. A new asymptotic stability criterion for nonlinear time-variant differential equations. *IEEE Transactions on Automatic Control*, 43(7):968–971, 1998.
- Amir Ali Ahmadi and Pablo A. Parrilo. Non-monotonic Lyapunov functions for stability of discrete time nonlinear and switched systems. In *Proceedings of the IEEE Conference on Decision and Control*, pages 614–621. IEEE, 2008.
- Edoardo Amaldi, Stefano Coniglio, and Leonardo Taccari. Discrete optimization methods to fit piecewise affine models to data points. *Computers & Operations Research*, 75:214–230, 2016.
- David S. Atkinson and Pravin M. Vaidya. A cutting plane algorithm for convex programming that uses analytic centers. *Mathematical Programming*, 69(1):1–43, 1995.
- Ruxandra Bobiti and Mircea Lazar. A sampling approach to finding lyapunov functions for nonlinear discrete-time systems. In *Proceedings of the European Control Conference*, pages 561–566. IEEE, 2016.
- Stephen Boyd and Lieven Vandenberghe. *Convex Optimization*. Cambridge University Press, 2004.
- Stephen Boyd and Lieven Vandenberghe. Localization and cutting-plane methods. *Stanford EE 364b Lecture Notes*, 2007.
- Valentina Breschi, Dario Piga, and Alberto Bemporad. Piecewise affine regression via recursive multiple least squares and multicategory discrimination. *Automatica*, 73:155–162, 2016.
- Steven L. Brunton, Joshua L. Proctor, and J. Nathan Kutz. Discovering governing equations from data by sparse identification of nonlinear dynamical systems. *Proceedings of the National Academy of Sciences of the United States of America*, 113(15):3932–3937, 2016.
- Ya-Chien Chang, Nima Roohi, and Sicun Gao. Neural Lyapunov control. In *Proceedings of the International Conference on Neural Information Processing Systems*, pages 3245–3254, 2019.
- Shaoru Chen, Mahyar Fazlyab, Manfred Morari, George J. Pappas, and Victor M. Preciado. Learning Lyapunov functions for piecewise affine systems with neural network controllers. *arXiv preprint arXiv:2008.06546*, 2020.
- Steven Diamond and Stephen Boyd. CVXPY: A python-embedded modeling language for convex optimization. *The Journal of Machine Learning Research*, 17(1):2909–2913, 2016.
- Jack Elzinga and Thomas G. Moore. A central cutting plane algorithm for the convex programming problem. *Mathematical Programming*, 8(1):134–145, 1975.
- Milad Farsi, Yinian Li, Ye Yuan, and Jun Liu. A piecewise learning framework for control of nonlinear systems with stability guarantees. In *Proceedings of the Learning for Dynamics and Control Conference*. PMLR, 2022.
- Giancarlo Ferrari-Trecate, Marco Muselli, Diego Liberati, and Manfred Morari. A clustering technique for the identification of piecewise affine systems. *Automatica*, 39(2):205–217, 2003.
- Jean-Louis Goffin and Jean-Philippe Vial. On the computation of weighted analytic centers and dual ellipsoids with the projective algorithm. *Mathematical Programming*, 60(1):81–92, 1993.
- Gurobi Optimization. Gurobi Optimizer Reference Manual, 2020.
- Wassim M. Haddad and VijaySekhar Chellaboina. *Nonlinear Dynamical Systems and Control: A Lyapunov-Based Approach*. Princeton University Press, 2011.
- Zhong-Ping Jiang and Yuan Wang. Input-to-state stability for discrete-time nonlinear systems. *Automatica*, 37(6):857–869, 2001.
- Tobia Marcucci and Russ Tedrake. Mixed-integer formulations for optimal control of piecewise-affine systems. In *Proceedings of the ACM International Conference on Hybrid Systems: Computation and Control*, pages 230–239, 2019.
- MOSEK ApS. The MOSEK optimization toolbox for Python manual, 2020.
- Yu Nesterov. Complexity estimates of some cutting plane methods based on the analytic barrier. *Mathematical Programming*, 69(1):149–176, 1995.
- Romain Pepy, Alain Lambert, and Hugues Mounier. Path planning using a dynamic vehicle model. In *2006 2nd International Conference on Information & Communication Technologies*, volume 1, pages 781–786. IEEE, 2006.
- Steffen Rebennack and Vitaliy Krasko. Piecewise linear function fitting via mixed-integer linear programming. *INFORMS Journal on Computing*, 32(2):507–530, 2020.
- Jie Sun, Kim-Chuan Toh, and Gongyun Zhao. An analytic center cutting plane method for semidefinite feasibility problems. *Mathematics of Operations Research*, 27(2):332–346, 2002.
- Alejandro Toriello and Juan Pablo Vielma. Fitting piecewise linear continuous functions. *European Journal of Operational Research*, 219(1):86–95, 2012.
- Ye Yuan, Xiuchuan Tang, Wei Zhou, Wei Pan, Xiuting Li, Hai-Tao Zhang, Han Ding, and Jorge Goncalves. Data driven discovery of cyber physical systems. *Nature Communications*, 10(1):1–9, 2019.

# 8 在太阳能光伏系统中的应用

在本章中，我们介绍一个关于太阳能光伏（PV）系统最优反馈控制设计的案例研究。本章呈现的结果发表于 Farsi and Liu [2019]。

## 8.1 引言

近年来，太阳能作为一种可再生能源引起了全球范围的关注。关于最大化太阳能累积的讨论主导了该领域的研究，人们在光伏器件的开发及其应用方面做出了许多努力。设计有效的控制算法在开发高效的太阳能光伏系统中扮演着重要角色。为此，电力电子文献中已经提出了各种算法，统称为最大功率点跟踪（MPPT）方法。

在传统的MPPT方法中，扰动观察法（P&O）[Femia et al., 2005]、电导增量法 [Lee et al., 2006, Sivakumar et al., 2015] 和爬山算法（HC）[Xiao and Dunford, 2004] 是最受欢迎的技术。研究表明，其中一些方法在实现复杂度或性能方面优于其他方法。此外，它们都易于应用，因此更适合低成本应用。比较结果可参见 Esram and Chapman [2007]、Mohapatra et al. [2017] 和 Ram et al. [2017]。尽管传统方法简单，但它们对环境温度和太阳辐射功率变化的响应较慢 [Ram et al., 2017]。因此，系统偏离最大功率点（MPP）会导致一定程度的功率损失，该损失与所部署太阳能阵列的规模成正比。因此，对于相对较大的太阳能阵列，在简单性和性能之间的权衡中，我们倾向于优先考虑后者，因为能量

## 8.1 引言

MPPT方法的性能可以通过观察两个阶段的运行点行为来分析：收敛阶段和稳态阶段。在收敛阶段，所实施的控制需要足够快速地响应，以立即将运行点引导至系统的最大功率点。当系统受到周围环境的大幅扰动时，这可以节省相当多的能量。另一方面，在稳态阶段，由于噪声、模型不完善以及控制器电路的结构，运行点会持续受到扰动。因此，需要由高性能控制方案持续监控运行点，使其保持在最大功率点周围的理想范围内。尽管低效控制器引起的振荡通常发生在小范围内，但它们在高功率应用中可能因未能紧密跟踪理想最大功率点以及在非理想开关元件上消耗大量功率而浪费大量能量。

软计算技术，如模糊逻辑控制、人工神经网络和遗传算法，是处理非线性问题的有效工具。因此，作为传统方法中某些固有缺点的补救措施，许多基于软计算的算法已在太阳能光伏系统上实施[Chiu and Ouyang, 2011, Tarek et al., 2013, Messai et al., 2011]。这些方法通常在MPPT控制性能方面显示出改进的结果，但每种算法都有其自身的约束。例如，尽管模糊逻辑易于实现并能提供灵活的设计，但人们普遍认为，设计满足特定性能指标的模糊规则通常需要大量的知识和训练；否则，使用不充分数量的隶属函数会鼓励在最大功率点周围产生振荡[Ram et al., 2017]。

从控制系统的角度来看，太阳能光伏系统可以建模为一个动态系统，与传统MPPT方法相比，可以利用更复杂和高效的控制技术。这为太阳能光伏系统的设计和分析提供了许多优势，因为已经存在大量的控制系统文献可以用来开发更高效的技术（例如，参见[Li et al., 2016, Bianconi et al., 2013, Chu and Chen, 2009]）。

在Rezkallah等人[2017]的研究中，提出了一种带有饱和函数的滑模控制方法，该方法保证了系统最大功率点的稳定性。在这种方法中，通过尝试不同的值并观察收敛和稳态结果来选择定义滑动层的设计系数，以找到最佳值。尽管它在标称条件下展示了系统性能的改进结果，但抖振问题仍然是一个主要缺点，因为通过试错选择的饱和函数和控制器增益无法广泛保证太阳能光伏系统和周围环境各种设置下的性能。

跟踪误差项的双重积分可用于构建滑动面，以消除稳态误差并提供针对不确定性的鲁棒控制响应[Tan et al., 2008]。虽然这有助于提高控制器的性能，但它会导致系统中的瞬态响应变慢。因此，为了跟踪光伏系统的最大功率点，Pradhan和Subudhi[2016]开发了一种改进的双重积分滑模控制，以加快收敛阶段并减轻抖振效应。有理由认为，作为一种替代方法，二阶滑模控制在处理非线性系统方面优于经典滑模控制方法。这证明了在Sahraoui等人[2016]中采用所谓的“超螺旋算法”来实施二阶滑模控制是合理的。该方法在Kchaou等人[2017]中得到了进一步发展，以进一步缓解抖振效应，其区别在于，与Sahraoui等人[2016]相比，Kchaou等人[2017]中仅使用了单环控制。Kchaou等人[2017]中提出的仿真结果表明，几乎在整个控制信号范围内都显示出改进的响应。然而，在输出功率信号中仍然可以轻易观察到抖振效应。

尽管文献中提出了各种方法来提高跟踪最大功率点的控制性能，但所实施控制器的配置与所获得性能之间仍然没有明确的联系。因此，性能分析和在最优控制框架下定义最大化光伏系统输出功率的问题仍然是一个具有挑战性的问题。为了保持系统性能的统一质量，需要保证一个性能指标。

在本章中，我们制定并解决了一个太阳能光伏系统的最优反馈控制问题，该问题在应用中可能带来许多益处。为了获得最优反馈控制律，我们考虑了一个非线性仿射模型，其性能指标包含一个交叉加权项。因此，与以前的方法相比，性能分析还通过满足最优性条件来完成，这些条件是基于电导增量法为一组平衡点而调整的。所获得的反馈控制器由于其在最大功率点周围的合适响应，显著减少了不期望的振荡。考虑到太阳能光伏系统的性能受不断变化的天气条件影响，我们在变化的环境温度和太阳辐射功率下展示了所提控制器的优点。

本章的其余部分组织如下：在第8.2节中，我们将研究本章中考虑的太阳能光伏系统和升压转换器的模型细节和参数。此外，我们将看到它们如何配对在一起，以便控制方案能够根据需要调节系统的运行点。第8.3节和第8.4节介绍了本章的主要结果。在第8.3节中，我们首先介绍了一个最优控制问题，以最小化系统偏离最大功率点的偏差。然后，我们证明了相对于定义的代价泛函，最优控制律是存在的。此外，通过修改制定的最优控制问题，我们推导出了太阳能光伏系统的最优电压控制。第8.4节讨论了控制实际太阳能光伏系统的两个主要挑战。在第8.4.1节中，我们提出了一种算法，无需完全了解系统参数，仅通过从光伏系统输出电压和电流获得的样本来实现所获得的控制律。在第8.4.2节中，我们讨论了在非均匀光照条件下实施该方法的注意事项。在第8.5节中，提供了基于模型和无模型方法在均匀和非均匀光照条件下的仿真结果。

所使用的参数列表见表8.1。

### 表8.1 术语表

| 符号 | 描述 |
| :--- | :--- |
| $I_{ph}$ | 光生电流 |
| $I_s$ | 反向饱和电流 |
| $n$ | 光伏电池的理想因子 |
| $V_T$ | 热电压 |
| $N_p, N_s$ | 光伏组件中的并联和串联支路 |
| $R_{sh}, R_s$ | 光伏组件的并联和串联电阻 |
| $V_{oc}, I_{sc}$ | 开路电压和短路电流 |
| $L, C$ | DC-DC转换器的电感和电容 |
| $R_L$ | 电感的寄生电阻 |
| $R_0$ | 施加的电阻负载 |
| $P_a, V_a, i_a$ | 太阳能阵列的功率、电压和电流 |
| $v_C$ | DC-DC转换器的输出电压 |
| $V_o$ | DC-DC转换器的期望输出电压 |
| $k_{PID}$ | PID参数向量 |

## 8.2 问题陈述

本节制定了控制系统，并提供了模型的详细信息，以便在后续的控制器设计过程中使用。如图8.1所示，在

## 8.2 问题陈述

为了控制系统的运行点，可以使用DC-DC升压转换器将光伏阵列与负载耦合。以下两个小节分别介绍了描述光伏阵列和升压转换器的模型。

### 8.2.1 光伏阵列模型

太阳能光伏阵列包含多个光伏组件。假设阵列中使用的所有光伏组件具有相同的电气特性。同样，假设影响太阳能电池板的周围环境，如环境温度、太阳辐射的功率密度和风速，在不同组件之间没有显著变化。

图8.2展示了用于建模由$N_p$个并联支路组成的光伏组件阵列的等效电路，其中每个支路包含$N_s$个串联的组件。在顶部节点应用基尔霍夫电流定律可得：

$$i_a = N_p I_{ph} - N_p I_s \left( \exp \left( \frac{R_s \frac{i_a}{N_p} + \frac{V_a}{N_s}}{n V_T} \right) - 1 \right) - I_{sh},$$

其中$I_{ph}$、$I_s$、$n$和$V_T$分别是光伏组件的光生电流、反向饱和电流、理想因子和热电压。此外，考虑电路中光伏组件的等效并联电阻$R_{sh}$和串联电阻$R_s$，我们可以将流过并联电阻的电流表示如下：

$$I_{sh} = \frac{R_s i_a + \frac{N_s}{N_p} V_a}{R_{sh}}.$$
(8.2)

因此，光伏阵列的输出电压$V_a$可以根据输出电流$i_a$计算如下：

$$V_a = N_s n V_T \ln \left( \frac{N_p I_{\text{ph}} + N_p I_s - i_a - I_{\text{sh}}}{N_p I_s} \right) - \frac{N_s}{N_p} R_s i_a. \tag{8.3}$$

然后，光伏阵列电压对输出电流的一阶和二阶导数可以计算如下：

$$\frac{\partial V_a}{\partial i_a} = \frac{-N_s n V_T}{N_p I_{\text{ph}} + N_p I_s - i_a - I_{\text{sh}}} - \frac{N_s}{N_p} R_s, \tag{8.4}$$
$$\frac{\partial^2 V_a}{\partial i_a^2} = \frac{-N_s n V_T}{(N_p I_{\text{ph}} + N_p I_s - i_a - I_{\text{sh}})^2}.$$

请注意，由于光伏阵列的输出功率对$R_{\text{sh}}$的变化不太敏感，为了简化(8.4)中导数的计算，忽略了$I_{\text{sh}}$对$V_a$的依赖性。关于光伏阵列模型的更多细节，请参见Tsai [2010]。

### 8.2.2 DC-DC升压转换器

具有有限数量子系统的动态系统通常被称为切换系统。在这类系统中，切换策略协调这些子系统之间的切换动作，以确保稳定性和性能。切换仿射系统引入了一类重要的切换系统，其具有恒定输入，为设计和应用带来了极大的便利。

考虑以下切换系统模型：

$$\dot{\mathbf{x}} = A_{\sigma} \mathbf{x} + B_{\sigma} V_a, \tag{8.5}$$
$$\mathbf{y} = C_{\sigma} \mathbf{x},$$

其中$A_{\sigma} \in \mathbb{R}^{n \times n}$、$B_{\sigma} \in \mathbb{R}^n$和$C_{\sigma}^T \in \mathbb{R}^n$表示系统矩阵。活动子系统由分段常数信号$\sigma : [0, \infty) \to \{0, 1\}$给出。通过选择电感电流$i_L$和电容电压$v_C$作为系统的状态，状态向量变为$\mathbf{x} = [i_L \ v_C]^T$。输入$V_a$在系统(8.5)中扮演电源的角色。从光伏阵列模型(8.3)可以看出，该输入取决于状态，因为对于耦合的DC-DC转换器和太阳能光伏阵列，$i_a$等于$i_L$。此外，考虑到(8.3)中$V_T$与温度相关，$V_a$受到光生电流$I_{\text{ph}}$和工作温度$T$变化的影响。然而，由于输入辐照度和温度是与流过电感的切换电流相比变化缓慢的参数，$V_a$仅被视为状态的函数。此后，我们将$V_a : D \to \Xi$视为关注的定义域，其中$D \subseteq \mathbb{R}_+^2$和$\Xi \subseteq \mathbb{R}_+$，$\mathbb{R}_+^n$表示$n$维正实空间。

在本章中，使用升压转换器来构建问题，而类似的方法可以应用于不同配置的转换器。关于DC-DC转换器的设计和切换系统模型的详细信息，请参见Noori等人[2016]、Deaecto等人[2010]和Noori等人[2014]。对于典型的升压转换器，切换仿射模型可以通过以下系统矩阵构建：

$$A_0 = \begin{bmatrix} -R_L/L & 0 \\ 0 & -1/R_0C \end{bmatrix}, \quad A_1 = \begin{bmatrix} -R_L/L & -1/L \\ 1/C & -1/R_0C \end{bmatrix},$$
$$B_1 = B_0 = \begin{bmatrix} 1/L \\ 0 \end{bmatrix}, \quad C_1 = C_0 = \begin{bmatrix} 1 & 1 \end{bmatrix}.$$

施加到系统的负载由$R_0 \in \Omega \subseteq \mathbb{R}_+$表示。此外，$L$和$C$是正常数，分别表示电感和电容的值。在此模型中，假设电感是非理想的，考虑了其串联的寄生电阻$R_L$。同样，输出电容的漏电流可以建模为与输出负载并联的电阻；然而，在此模型中忽略了它，因为系统矩阵的结构不受其影响。

为了获得系统的脉宽调制（PWM）控制模型，切换仿射系统被子系统的凸包过近似：

$$\dot{\mathbf{x}} = (1 - u(t))(A_0\mathbf{x} + B_0V_a) + u(t)(A_1\mathbf{x} + B_1V_a),$$

其中$u(t) : [0, \infty) \to [0, 1]$给出占空比值。这导致系统的平均模型如下：

$$\dot{\mathbf{x}} = u(t)g(\mathbf{x}) + f(\mathbf{x}, V_a, R_0), \tag{8.6}$$

其中$\mathbf{x} = [i_L \ v_C]^T$，且

$$g(\mathbf{x}) = \begin{bmatrix} -\frac{1}{L}v_C \\ \frac{1}{C}i_L \end{bmatrix}, \quad f(\mathbf{x}, V_a, R_0) = \begin{bmatrix} -\frac{R_L}{L}i_L + \frac{1}{L}V_a \\ -\frac{1}{R_0C}v_C \end{bmatrix},$$

其中$\mathbf{x} := \mathbf{x}(t) \in D \subseteq \mathbb{R}^2_+$，对于$t \in [0, \infty)$，且$\mathbf{x}(0) = x_0$。此外，$f : D \times \Xi \times \Omega \to \mathbb{R}^2$和$g : D \to \mathbb{R}^2$是向量值函数。需要注意的是，该问题是为反相PWM发生器构建的，例如，在第$k$个时间步采样控制$u(t^k) = 0$将使晶体管在$t \in [t^k, t^{k+1})$内保持导通模式，其中$k \in \mathbb{N}$。这可以通过再次反转由所得控制信号生成的占空比值，简单地适用于非反相PWM设备。

此外，通过以下替换：

$$u(t) = \frac{V_a - R_L i_L}{v_C} + \omega_c(t), \tag{8.7}$$

系统动力学可以重写如下：

$$\frac{d}{dt} \begin{bmatrix} i_L \\ v_C \end{bmatrix} = \omega_c(t) \underbrace{\begin{bmatrix} -\frac{1}{L} v_C \\ \frac{1}{C} i_L \end{bmatrix}}_{g(\mathbf{x})} + \underbrace{\begin{bmatrix} 0 \\ \frac{V_a i_L - R_L i_L^2}{v_C C} - \frac{v_C}{R_0 C} \end{bmatrix}}_{f(\mathbf{x}, V_a, R_0)}, \quad (8.8)$$

其中控制$\omega_c(t) \in W \subseteq \mathbb{R}$，对于$t \in [0, \infty)$，从所有容许控制集合$\Gamma$中选择。控制(8.7)的第一部分可以看作是等效控制，它要求(8.6)中$\frac{di_L}{dt} = 0$。此外，(8.8)中$\frac{di_L}{dt}$对控制输入$\omega_c(t)$的简单线性依赖性有助于后续主要结果中进行的稳定性分析。

在使用非线性仿射系统对切换系统建模之后，下一步，我们利用逆最优控制方法（例如，参见[Moylan and Anderson, 1973, Bernstein, 1993, Haddad and Chellaboina, 2011, Haddad and L'Afflitto, 2016]）来构建并解决跟踪太阳能光伏系统最大功率点（MPP）的最优控制问题。

## 8.3 光伏阵列的最优控制

在本节中，我们考虑一种特定形式的代价泛函来调节太阳能光伏系统的性能。我们首先给出(8.8)相对于一组平衡点和给定性能度量的最优性和稳定性所需的条件。通过构建一个最优MPPT问题，我们随后确认所获得的控制律确实满足所获得的稳定性和最优性条件。

**引理 8.1** *考虑系统(8.8)及其代价泛函*
$$J(x_0, \omega_c(\cdot)) = \lim_{T \to \infty} \int_0^T \mathbf{L} \left( \xi \left( \mathbf{x}, V_a(\mathbf{x}) \right), \omega_c(t) \right) \mathrm{d}t, \quad (8.9)$$
*其中$\mathbf{x}$是从$x_0 \in D$出发的解，$\mathbf{L} : \mathbb{R} \times W \to \mathbb{R}$是运行代价。此外，$\xi : D \times \Xi \to \mathbb{R}$定义平衡集如下：*
$$E = \{x \in D : \xi(x, V_a(x)) = 0\}. \quad (8.10)$$
*假设存在一个$C^1$函数$V : D \times \Xi \to \mathbb{R}$和一个控制律$\omega_c^* = \phi(x, V_a(x))$，其中$\phi : D \to W$，使得*
$$V(x, V_a(x)) = 0 \quad \text{对于} \quad x \in E, \quad (8.11)$$
$$V(x, V_a(x)) > 0 \quad \text{对于} \quad x \in D, x \notin E, \quad (8.12)$$

对于 $x \in E$，有 $\phi(x, V_a(x)) = 0$，(8.13)

对于 $x \in D$，$x \notin E$，$R_0 \in \Omega$，有 $\mathbf{V}_x^T[\phi(x, V_a(x))g(x) + f(x, V_a(x), R_0)] < 0$，(8.14)

对于 $x \in D$，$R_0 \in \Omega$，有 $H(x, V_a(x), \phi(x, V_a(x))) = 0$，(8.15)

对于 $x \in D$，$\omega_c \in W$，$R_0 \in \Omega$，有 $H(x, V_a(x), \omega_c) \geq 0$，(8.16)

其中 $V_x$ 和 $H$ 分别表示关于状态的偏导数，如下所示：

$\mathbf{V}_x := \frac{\partial \mathbf{V}}{\partial x} + \frac{\partial \mathbf{V}}{\partial V_a} \frac{\partial V_a}{\partial x}$，

以及由下式定义的哈密顿量：

$H(x, v, \omega) = \mathbf{L}(\xi(x, v), \omega) + \mathbf{V}_x^T(\omega g(x) + f(x, v, R_0))$。

那么，根据反馈控制规则，(8.8) 的解收敛到集合 $E$。此外，反馈控制规则在以下意义上最小化了性能泛函：

$J(x_0, \omega_c^*(\cdot)) = \min_{\omega_c \in \Gamma} J(x_0, \omega_c(\cdot))$，(8.17)

其中

$J(x_0, \omega_c^*(\cdot)) = \mathbf{V}(x_0, V_a(x_0))$。(8.18)

证明：条件 (8.11) 至 (8.14) 保证了集合 $E$ 的吸引性，因为 $\mathbf{V}$ 是系统 (8.8) 的一个李雅普诺夫函数。

李雅普诺夫函数的导数由下式给出：

$\dot{\mathbf{V}}(\mathbf{x}, V_a(\mathbf{x})) = \mathbf{V}_x^T(\omega_c g(\mathbf{x}) + f(\mathbf{x}, V_a(\mathbf{x}), R_0))$，(8.19)

然后，我们在 (8.19) 两边加上运行代价，得到

$\mathbf{L}(\xi(\mathbf{x}, V_a(\mathbf{x})), \omega_c(t)) = \mathbf{L}(\xi(\mathbf{x}, V_a(\mathbf{x})), \omega_c(t)) - \dot{\mathbf{V}}(\mathbf{x}, V_a(\mathbf{x})) + \mathbf{V}_x^T(\omega_c(t)g(\mathbf{x}) + f(\mathbf{x}, V_a(\mathbf{x}), R_0))$。(8.20)

通过对两边从 0 到 $T$ 积分，并令 $T \to \infty$，我们得到

$J(x_0, \omega_c(\cdot)) = \lim_{T \to \infty} \int_0^T [\mathbf{L}(\xi(\mathbf{x}, V_a(\mathbf{x})), \omega_c(t)) - \dot{\mathbf{V}}(\mathbf{x}, V_a(\mathbf{x})) + \mathbf{V}_x^T(\omega_c(t)g(\mathbf{x}) + f(\mathbf{x}, V_a(\mathbf{x}), R_0))]dt = \lim_{T \to \infty} \int_0^T [-\dot{\mathbf{V}}(\mathbf{x}, V_a(\mathbf{x})) + H(\mathbf{x}, V_a(\mathbf{x}), \omega_c(t))]dt$

$= \mathbf{V}(x_0, V_a(x_0)) - \lim_{T \to \infty} \mathbf{V}(x_T, V_a(x_T)) + \lim_{T \to \infty} \int_0^T H(\mathbf{x}, V_a(\mathbf{x}), \omega_c(t)) dt \geq \mathbf{V}(x_0, V_a(x_0)), \tag{8.21}$

其中，通过定义哈密顿量并利用 (8.16) 和 (8.18)，这便得出了 (8.17)。

### 8.3.1 最大功率点跟踪控制

MPPT 技术的目标是最大化光伏阵列的输出功率，其测量方式如下：

$P_a = V_a i_a$。

输出功率显然是开关系统的状态和状态相关输入的函数。观察 (8.3)，输入 $V_a$ 仅与第一个状态相关，其中考虑平均模型，我们有 $i_a = i_L$。因此，根据电导增量法 [Lee et al., 2006, Sivakumar et al., 2015]，输出功率相对于电感电流的驻点，即满足以下条件的点：

$\frac{\partial P_a}{\partial i_L} = \frac{\partial V_a}{\partial i_L} i_L + V_a = 0, \tag{8.22}$

定义了一组平衡点，这些点解决了太阳能阵列的 MPP 问题。根据这一知识，可以观察到选择 (8.9) 的以下形式：

$J(x_0, \omega_c(\cdot)) = \lim_{T \to \infty} \int_0^T [\mathbf{L}_1(\xi) + \omega_c(t)\mathbf{L}_2(\xi) + S\omega_c(t)^2] dt, \tag{8.23}$

以及函数 $\mathbf{L}_1, \mathbf{L}_2 : \mathbb{R} \to \mathbb{R}$ 的适当选择，惩罚了光伏阵列工作点偏离 $\xi = \frac{\partial P_a^*}{\partial i_L} = 0$ 的程度，这保证了 MPP，同时调节了控制输入。在 (8.23) 中，$\mathbf{L}_1$ 和 $\mathbf{L}_2$ 可以利用 (8.22) 用 $x$ 和 $V_a$ 表示，而 $S$ 是一个由设计考虑给出的正常数。

正如 Haddad 和 Chellaboina [2011] 所声明的，显然，引入交叉加权项（其中 $\mathbf{L}_2 \neq 0$）不仅为设计带来了额外的灵活性，而且在峰值超调方面展示了比 $\mathbf{L}_2 = 0$ 情况更好的瞬态性能。

**注 8.1** 均匀辐照度仅在功率-电压（$P$–$V$）特性曲线中产生一个最大值点，该点可以通过最小化定义的代价泛函来定位，并且已知它是系统的全局 MPP。然而，在非均匀辐照度下，仅保证达到一个局部 MPP。为了克服由此产生的非凸性，需要采取更多措施，这些将在第 8.4 节中详细讨论。

定义了代价泛函后，我们需要求解最小化问题 (8.17) 以获得控制律，该控制律最优地将系统的工作点引导至 MPP。

**定理 8.1** 考虑非线性仿射动力系统 (8.8) 和性能度量 (8.23)，其中函数 $\mathbf{L}_1, \mathbf{L}_2 : \mathbb{R} \rightarrow \mathbb{R}$ 分别选择如下：

$$\mathbf{L}_1(\xi) = \frac{p^2}{4S}(\bar{\xi} - 1)^2\xi^2, \quad \mathbf{L}_2(\xi) = p\xi, \quad p > 0, \tag{8.24}$$

其中

$$\xi = \frac{\partial P_a}{\partial i_L}, \quad \bar{\xi} = \left(\frac{\partial^2 V_a}{\partial i_L^2}i_L + 2\frac{\partial V_a}{\partial i_L}\right)\left(\frac{v_C}{L}\right). \tag{8.25}$$

那么，通过选择电感 $L$，满足 $0 < R_L < \lim_{i_L \rightarrow 0} \left\{ \left| \frac{\partial V_a}{\partial i_L} \right| \right\}$，以及由下式构造的反馈控制规则 (8.7)：

$$\omega_c^* = \frac{1}{2S}p\xi(\bar{\xi} - 1), \tag{8.26}$$

系统 (8.8) 的解收敛到由 (8.10) 和 (8.25) 定义的集合 $E$，并且对于给定的正常数 $S$，性能度量 (8.23) 被最小化。

*证明：* 如前所述，MPP 由输出功率相对于状态 $i_L$ 的驻点给出，如 (8.22) 所示。因此，为了跟踪 MPP，我们需要保证通过选择 $\xi = \frac{\partial P_a}{\partial i_L}$ 定义的集合 $E$ 是吸引的。因此，关于运行代价的结构，最优值函数应具有以下形式：

$$\mathbf{V} = \frac{1}{2}p\left(\frac{\partial P_a}{\partial i_L}\right)^2 = \frac{1}{2}p\left(\frac{\partial V_a}{\partial i_L}i_L + V_a\right)^2. \tag{8.27}$$

根据 HJB 方程并使用 (8.27) 中定义的最优值函数，

$$0 = \inf_{\omega_c(\cdot) \in \Gamma} \{H(x, V_a, \omega_c) \tag{8.28}$$
$$= \mathbf{L}(\xi, \omega_c) + \mathbf{V}_x^T(\omega_c g(x) + f(x, V_a, R_0))\},$$

在由从所有容许控制集 $\Gamma$ 中选择的最优控制律给出的最优路径上成立，其中 $L(\xi, \omega_c)$ 是如 (8.23) 所选的运行代价。

关于 (8.8) 和 (8.27)，最优值函数与 $v_C$ 无关。此外，$v_C$ 未出现在 (8.3) 和 (8.5) 中。因此，$\mathbf{V}$ 仅沿 $i_L$ 变化，即

$$\mathbf{V}_\mathbf{x} = \begin{bmatrix} \frac{\partial \mathbf{V}}{\partial i_L} \\ \frac{\partial \mathbf{V}}{\partial v_C} \end{bmatrix} = \begin{bmatrix} \frac{\partial \mathbf{V}}{\partial i_L} + \frac{\partial \mathbf{V}}{\partial V_a} \frac{\partial V_a}{\partial i_L} + \frac{\partial \mathbf{V}}{\partial \left( \frac{\partial V_a}{\partial i_L} \right)} \frac{\partial}{\partial i_L} \left( \frac{\partial V_a}{\partial i_L} \right) \\ 0 \end{bmatrix} \quad (8.29)$$
$$= \begin{bmatrix} p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \\ 0 \end{bmatrix}.$$

现在，通过代入最优值和运行代价，哈密顿量获得如下：

$$H(x, V_a, \omega_c) = \mathbf{L}_1(\xi) + \omega_c \mathbf{L}_2(\xi) + S\omega_c^2 \quad (8.30)$$
$$\quad + \mathbf{V}_\mathbf{x}^T (w_c g(x) + f(x, V_a, R_0))$$
$$\quad = \mathbf{L}_1(\xi) + \omega_c \mathbf{L}_2(\xi) + S\omega_c^2 + \frac{\partial V}{\partial i_L} \left( \frac{-v_C \omega_c}{L} \right)$$
$$\quad + \frac{\partial V}{\partial v_C} \left( \frac{1}{C} i_L \omega_c + \frac{V_a i_L - R_L i_L^2}{v_C C} - \frac{v_C}{R_0 C} \right)$$
$$\quad = \mathbf{L}_1(\xi) + \omega_c \mathbf{L}_2(\xi) + S\omega_c^2$$
$$\quad + p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C \omega_c}{L} \right).$$

然后，通过求解以下方程，获得最小化给定哈密顿量的最优控制律：

$$\frac{\partial H(x, V_a, \omega_c)}{\partial \omega_c} = \mathbf{L}_2(\xi) + 2\omega_c S$$
$$\quad + p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C}{L} \right) = 0.$$

因此，最优控制律由下式给出：

$$\omega_c^* = \frac{-1}{2S} \left[ \mathbf{L}_2(\xi) \quad (8.31)$$
$$\quad + p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C}{L} \right) \right].$$

为了简化计算，定义了一个中间函数 $\bar{\xi}$，如 (8.25) 所示，由此方程 (8.31) 和 (8.31) 变为

$$H(x, V_a, \omega_c) = \mathbf{L}_1(\xi) + \omega_c (\mathbf{L}_2(\xi) - p\xi\bar{\xi}) + S\omega_c^2,$$
$$\omega_c^* = \frac{-1}{2S} (\mathbf{L}_2(\xi) - p\xi\bar{\xi}), \quad (8.32)$$

分别。此外，将 $\omega_c^*$ 代入 Hamilton–Jacobi–Bellman (HJB) 方程可得

$$\inf_{\omega_c(\cdot) \in \Gamma} \{H(x, V_a, \omega_c)\} = H(x, V_a, \omega_c^*) \quad (8.33)$$
$$= \mathbf{L}_1(\xi) - \frac{1}{2S}(\mathbf{L}_2(\xi) - p\xi\bar{\xi})^2 + \frac{1}{4S}(\mathbf{L}_2(\xi) - p\xi\bar{\xi})^2$$
$$= \mathbf{L}_1(\xi) - \frac{1}{4S}(\mathbf{L}_2(\xi) - p\xi\bar{\xi})^2.$$

为了确定最优控制输入，只需选择 $\mathbf{L}_1$ 和 $\mathbf{L}_2$ 函数，使其满足引理 8.1 所要求的最优性和稳定性条件。关于 (8.27) 中值函数的结构，条件 (8.11) 和 (8.12) 成立。此外，为保证渐近稳定性，我们需要验证所获得的反馈控制满足 (8.14)。利用 (8.8) 和 (8.29)，$\dot{V}$ 可表示为：

$$\dot{V} = \mathbf{V}_x^T(w_c g(x) + f(x, V_a, R_0))$$
$$= \left[ p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \right]^T$$
$$\left( \omega_c \begin{bmatrix} -\frac{1}{L} v_C \\ \frac{1}{C} i_L \end{bmatrix} + \begin{bmatrix} 0 \\ \frac{V_a i_L - R_L i_L^2}{v_C C} - \frac{v_C}{R_0 C} \end{bmatrix} \right)$$
$$= p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C \omega_c}{L} \right). \quad (8.34)$$

利用 (8.25) 中定义的 $\bar{\xi}$ 和最优控制律 (8.32)，可得

$$\dot{V}|_{\omega_c^*} = -p\xi\bar{\xi} \left( \frac{-1}{2S}(\mathbf{L}_2(\xi) - p\xi\bar{\xi}) \right)$$
$$= \frac{1}{2S} p\xi\bar{\xi} \mathbf{L}_2(\xi) - \frac{1}{2S} (p\xi\bar{\xi})^2, \quad (8.35)$$

其中 $p$ 和 $S$ 为正常数。此外，根据 (8.25)，$\bar{\xi}$ 的符号取决于 $\frac{\partial V_a}{\partial i_L}$ 和 $\frac{\partial^2 V_a}{\partial i_L^2}$，考虑到太阳能光伏电池的电气特性，已知两者均为负值。例如，参见图 8.3 和 8.4 中太阳能电池阵列的电流-电压特性曲线，其中电压相对于电流严格递减且向下凹。因此，$\bar{\xi}$ 仅取负值。在 (8.35) 中，第二项显然是负定的；然而，要确定 $\dot{V}$ 的符号，我们仍需考察

160 | 8 太阳能光伏系统的应用

![](img/480ea1caf78525c9287e88962cb6abe4_197_0.png)

图 8.3 通过将辐照功率从 400 改变到 1000 W/m² 模拟的太阳能电池阵列的输出结果，其中实线代表使用所提出的 NOC 方法获得的 MPP 轨迹。

![](img/480ea1caf78525c9287e88962cb6abe4_197_1.png)

图 8.4 通过将环境温度从 5 改变到 65 °C 模拟的太阳能电池阵列的输出结果，其中实线代表使用所提出的 NOC 获得的 MPP 轨迹。

$\xi$ 和 $\mathbf{L}_2$ 可以取任意正或负的实数值。为处理这种不确定情况，令 $\mathbf{L}_2$ 如 (8.24) 所示，则

$$\dot{V}|_{\omega_c^*} = \frac{1}{2S}(p\bar{\xi})^2\bar{\xi} - \frac{1}{2S}(p\bar{\xi}\bar{\xi})^2 < 0$$

当 $\bar{\xi} < 0$ 且 $x \notin E$ 时，该式显然是负定的，并满足 (8.14)。此外，这通过 (8.26) 完成了最优控制输入，同时也验证了 (8.13) 对于 (8.10) 中定义的集合 $E$ 成立。

现在，我们选择 $\mathbf{L}_1$ 如 (8.24) 所示以满足 HJB 方程。代入 $\mathbf{L}_1$ 和 $\mathbf{L}_2$，由 (8.33) 可得

$$H(x, V_a, \omega_c^*) = \frac{p^2}{4S} \xi^2 (\bar{\xi} - 1)^2 + \frac{1}{2S} p \xi (\bar{\xi} - 1) (p \xi - p \xi \bar{\xi}) + S \left( \frac{1}{2S} p \xi (\bar{\xi} - 1) \right)^2$$
$$= \frac{p^2}{4S} \xi^2 (\bar{\xi} - 1)^2 - \frac{p^2}{2S} \xi^2 (\bar{\xi} - 1)^2 + \frac{p^2}{4S} \xi^2 (\bar{\xi} - 1)^2$$
$$= 0. \tag{8.36}$$

因此，HJB 最优性条件如 (8.15) 所示成立。最后一步，我们需要检查由 (8.32) 给出的哈密顿量，以确保其对所有容许控制 $\omega_c \in W$ 均为正，如 (8.16) 所要求，

$$H(x, V_a, \omega_c) = \mathbf{L}_1(\xi) + \omega_c (\mathbf{L}_2(\xi) - p \xi \bar{\xi}) + S \omega_c^2$$
$$= \frac{p^2}{4S} \xi^2 (\bar{\xi} - 1)^2 + \omega_c (p \xi - p \xi \bar{\xi}) + S \omega_c^2$$
$$= \left( \frac{p}{2\sqrt{S}} \xi (\bar{\xi} - 1) \right)^2 - \omega_c p \xi (\bar{\xi} - 1) + (\sqrt{S} \omega_c)^2$$
$$= \left( \frac{p}{2\sqrt{S}} \xi (\bar{\xi} - 1) - \sqrt{S} \omega_c \right)^2 \geq 0. \tag{8.37}$$

这完成了引理 8.1 中需要验证的条件。因此，所获得的反馈控制也满足最优性条件，并以 (8.23) 给出的性能度量调节 MPPT 控制器的性能。

此外，闭环系统 (8.8) 在控制律 (8.26) 下的平衡电流，可以利用系统 (8.8) 的第一个状态方程求得：

$$i_L^{eq} = \begin{cases} -V_a \bigg/ \dfrac{\partial V_a}{\partial i_L}, \\ \left( \dfrac{L}{v_C} - 2 \dfrac{\partial V_a}{\partial i_L} \right) \left( 1 \bigg/ \dfrac{\partial^2 V_a}{\partial i_L^2} \right), \end{cases} \tag{8.38}$$

其中后者由于偏导数为负，显然为负且不在 $D$ 内。因此，只有第一个平衡电流属于 $D$。将有效的平衡电流代入系统 (8.8) 的第二个状态方程，可得电容器平衡电压的关系如下：

$$v_C^{eq} = \pm \frac{\sqrt{-R_0 \left(R_L + \frac{\partial V_a}{\partial i_L}\right)}}{\frac{\partial V_a}{\partial i_L}} V_a. \tag{8.39}$$

类似地，其中一个平衡电压关系始终为负且不在 $D$ 内。因此，对于固定的 $R_0$，系统的运行点收敛到唯一有效的平衡点

$$(i_L^{eq}, v_C^{eq}) = \left( -V_a \bigg/ \frac{\partial V_a}{\partial i_L}, -\frac{\sqrt{-R_0 \left(R_L + \frac{\partial V_a}{\partial i_L}\right)}}{\frac{\partial V_a}{\partial i_L}} V_a \right), \tag{8.40}$$

对于不同的 $R_0 \in \Omega$，该点取值于 $E$ 中。

相应地，为获得正的实平衡电压，我们还需要电感的设计规格满足 $0 < R_L < \left| \frac{\partial V_a}{\partial i_L} \right|$，对于任意 $x \in D$。因此，$R_L$ 上限的一个实用且安全的选择是 $\inf_{x \in D} \left\{ \left| \frac{\partial V_a}{\partial i_L} \right| \right\} = \lim_{i_L \to 0} \left\{ \left| \frac{\partial V_a}{\partial i_L} \right| \right\}$，这可以从太阳能光伏阵列在开路状态附近的电压-电流特性曲线或实验结果中估算。

**注 8.2** 考虑关系式 (8.40)，平衡电流不直接依赖于输出负载。因此，所提出的控制律可以独立地跟踪 MPP，无论施加的负载如何，而平衡电压则可以通过仅调节 $R_0$ 来选择。在连接到交流电网的太阳能光伏阵列中，负载通常由单独的 PI 控制器控制，以将输出电压 $v_C$ 调节在固定水平，这对于向电网正确注入功率至关重要。此外，为确保升压转换器的有效运行，我们需要 $v_C > V_a$。这表明施加负载的下限如下：

$$R_0 > -\left(\frac{\partial V_a}{\partial i_L}\right)^2 \bigg/ \left(R_L + \frac{\partial V_a}{\partial i_L}\right), \tag{8.41}$$

对于任意 $x \in D$，这可用于估算 $\Omega$。

### 8.3.2 参考电压跟踪控制

在第 8.3.1 节中，我们提出了一个框架来最优控制太阳能光伏阵列以获得最大功率。作为所提框架的第二个应用，我们设计了一个最优反馈控制规则，将太阳能光伏阵列的输出电压调节到参考值。

#### 推论 8.1

考虑非线性仿射动态系统 (8.8) 和性能指标 (8.23)，其中 $\mathbf{L}_1$ 和 $\mathbf{L}_2$ 分别选取为 (8.24)，其中

$$\xi = V_a - V_{\text{ref}}, \quad \bar{\xi} = \frac{\partial V_a}{\partial i_L} \frac{v_C}{L}. \tag{8.42}$$

那么，通过由 (8.42) 构建的反馈控制规则 (8.26)，系统 (8.8) 的解将收敛到由 (8.10) 定义的集合 $E$，并且性能指标 (8.23) 被最小化。

**证明：** 考虑到运行代价的结构，最优值函数被假设具有如下二次形式：

$$\mathbf{V} = \frac{1}{2} p (V_a - V_{\text{ref}})^2. \tag{8.43}$$

通过求导，我们得到

$$\dot{\mathbf{V}} = \mathbf{V}_{\mathbf{x}}^T (w_c g(x) + f(x, V_a, R_0))$$
$$= \begin{bmatrix} p(V_a - V_{\text{ref}}) \left( \frac{\partial V_a}{\partial i_L} \right) \\ 0 \end{bmatrix}^T \left( \omega_c \begin{bmatrix} -\frac{1}{L} v_C \\ \frac{1}{C} i_L \end{bmatrix} + \begin{bmatrix} 0 \\ V_a i_L - R_L i_L^2 - \frac{v_C}{R_0 C} \end{bmatrix} \right)$$
$$= p(V_a - V_{\text{ref}}) \left( \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C \omega_c}{L} \right). \tag{8.44}$$

对于闭环系统，通过代入由 (8.42) 构建的控制规则 (8.26)，可以得出以下结论

$$\dot{\mathbf{V}} = \frac{p^2}{2S} (V_a - V_{\text{ref}})^2 \left( \frac{-\partial V_a}{\partial i_L} \frac{v_C}{L} \right) \left( \frac{\partial V_a}{\partial i_L} \frac{v_C}{L} - 1 \right) < 0.$$

这是基于以下事实得出的：第一个偏导数始终为负，这也使得最后一项为负，而其他相乘的项均为正。因此，通过选择 $\xi$ 如 (8.42) 所定义的集合 $E$ 是吸引的。其余部分的证明类似于定理 8.1 的证明，通过将哈密顿量定义为 (8.30)，并选择 $\xi$ 和 $\bar{\xi}$ 如 (8.42) 所示，此外，这满足了引理 8.1 的条件 (8.15) 和 (8.16)。

虽然获得的控制规则可用于在各种应用中调节太阳能光伏阵列的输出电压，但在第 8.4 节以及后续的仿真结果中，我们将看到它在局部阴影条件下特别有用。

#### 注 8.3

需要注意的是，控制目标是控制光伏阵列的输出电压，这与上一小节中获得的 MPPT 控制器的目标不同。因此，参数 $p$ 和 $S$ 可以针对每种情况独立调整。

> **注 8.4** 与 Kchaou 等人 [2017] 和 Rezkallah 等人 [2017] 类似，所提出的方法可以被视为一种基于模型的控制方法，因为控制规则中出现的偏导数依赖于模型参数，如 (8.4) 所示。在下一节中，我们根据所获得的最优方案，介绍一种通过近似偏导数来开发无模型控制的程序。此外，我们结合定理 8.1 和推论 8.1 的结果，将局部阴影现象作为现实世界光伏阵列运行中一个众所周知的缺陷来处理。

### 8.3.3 分段学习控制

考虑以下系统，

$$\frac{d}{dt} \begin{bmatrix} i_L \\ v_C \\ \xi \end{bmatrix} = \begin{bmatrix} -\frac{1}{L} v_C u(t) - \frac{R_L}{L} i_L + \frac{1}{L} V_a \\ \frac{1}{C} i_L u(t) - \frac{1}{R_0 C} v_C \\ \frac{d}{dt} \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \end{bmatrix}, \quad (8.45)$$

该系统由太阳能光伏系统的平均模型 (8.6) 构建，并将 $\xi$ 作为第三个状态进行增广。需要注意的是，状态 $i_L$ 和 $v_C$ 可以直接测量。此外，由于我们可以测量 $V_a$，因此 $\xi$ 可以被近似。唯一的问题是获取偏导数项，这也可以通过测量获得。这将在下一节中详细讨论。

现在，这个非线性系统包含了 DC-DC 转换器的动力学、通过函数 $V_a$ 表示的光伏阵列模型，以及可用于达到最大功率点的 $\xi$。让我们假设我们无法访问该系统的参数，这在现实世界的应用中确实是一个常见的情况。因此，我们需要仅通过观察 $[i_L \ v_C \ \xi]^T$ 来近似这样的系统。所提出的问题最适合第 7 章中介绍的分段学习框架。因此，我们使用以下模型来近似这个未知系统：

$$\dot{x} = W_{\sigma} \Phi(x) + \sum_{j=1}^{m} W_{j\sigma} \Phi(x) u_j + d_{\sigma}, \quad (8.46)$$

其中 $W_{\sigma}$ 和 $W_{j\sigma} \in \mathbb{R}^{n \times p}$ 是系数矩阵，对应于 $\sigma \in \{1, 2, \dots, n_{\sigma}\}$ 和 $j \in \{1, 2, \dots, m\}$，具有一组可微基函数 $\Phi(x) = [\phi_1(x) \dots \phi_p(x)]^T$，$n_{\sigma}$ 表示总分段数。

考虑到最大功率点由 $\xi = 0$ 给出，为了建立一个学习型 MPPT 控制器，只需在控制目标 (5.2) 中选择 $Q$，使得状态的第三个分量受到惩罚。

## 8.4 应用注意事项

在本节中，我们讨论在现实世界应用中建立 MPPT 控制的两个主要挑战。

### 8.4.1 偏导数近似过程

在第 8.4 节提出的最优方法中，假设在任何 $t \in \mathbb{R}_+$ 时，由 (8.4) 给出的偏导数的精确值都是可用的。然而，在光伏阵列的实际实现中，存在许多影响光伏阵列输出功率特性的参数，这些参数无法直接测量或估计。在文献中，已经做出了一些努力来在线识别太阳能光伏阵列的参数，而通常更倾向于使用仅基于光伏阵列输出电压和电流测量的 MPPT 方法。这是因为它们简单且鲁棒，无需使用有关周围环境和太阳能电池电气特性的额外知识，这也使得它们在应用中成本更低。

为了建立所提出的最优控制方法，我们只需要 (8.4) 中的偏导数，这可以通过使用光伏阵列的采样输出电压和输出电流来近似获得。考虑输出电流 $i_a$、光生电流 $I_{\text{ph}}$ 和环境温度 $T$ 作为影响光伏阵列输出电压的三个主要参数，如 (8.3) 所示。与输出电流相比，太阳辐照度和环境温度变化缓慢。因此，假设 $|di_a| \gg |dI_{\text{ph}}|$ 且 $|di_a| \gg |dT|$。那么，对于足够小的 $|dt|$，光伏阵列输出电压的变化率近似如下：

$$\frac{dV_a}{dt} \simeq \frac{\partial V_a}{\partial i_a} \frac{di_a}{dt},$$

这给出了偏导数的估计如下：

$$\frac{\partial V_a}{\partial i_a} \simeq \frac{dV_a}{dt} \bigg/ \frac{di_a}{dt}. \qquad (8.47)$$

**注 8.5** 这可以被视为应用于问题的一个强假设，当太阳辐照度和环境温度的变化率相对较高时，可能会对系统性能产生不利影响。

然而，由于在实际天气条件下，辐照度和温度输入最终会达到一个变化率可容忍的稳定状态，控制器也将能够承受突然的扰动，并在短时间内恢复对最大功率点的跟踪。

此外，二阶导数可以类似地写成如下形式：

$$\frac{d^2V_a}{dt^2} = \frac{d}{dt} \left( \frac{dV_a}{dt} \right)$$
$$\simeq \frac{\partial}{\partial i_a} \left( \frac{\partial V_a}{\partial i_a} \frac{di_a}{dt} \right) \frac{di_a}{dt}$$
$$= \left( \frac{\partial^2 V_a}{\partial i_a^2} \frac{di_a}{dt} + \frac{\partial V_a}{\partial i_a} \frac{\partial}{\partial i_a} \left( \frac{di_a}{dt} \right) \right) \frac{di_a}{dt}$$
$$= \frac{\partial^2 V_a}{\partial i_a^2} \left( \frac{di_a}{dt} \right)^2. \quad (8.48)$$

这是根据系统 (8.6) 的第一个状态方程，利用输出电流的导数独立于输出电流这一事实得出的。那么二阶偏导数变为

$$\frac{\partial^2 V_a}{\partial i_a^2} \simeq \frac{d^2V_a}{dt^2} / \left( \frac{di_a}{dt} \right)^2, \quad (8.49)$$

当 $dt \to 0$ 时。为了实现所提出的方法，需要在每个时间采样点计算 (8.47) 和 (8.49) 给出的值。因此，对于足够小的采样时间 $\tau = t^k - t^{k-1}$，(8.47) 和 (8.49) 可以在 $t = t^k$ 时分别测量如下：

$$\left. \frac{\partial V_a}{\partial i_a} \right|_{t=t^k} \simeq \left( \frac{V_a^k - V_a^{k-1}}{\tau} \right) / \left( \frac{i_a^k - i_a^{k-1}}{\tau} \right) = \frac{\Delta V_a^k}{\Delta i_a^k},$$
$$\left. \frac{\partial^2 V_a}{\partial i_a^2} \right|_{t=t^k} \simeq \left( \frac{\Delta^2 V_a^k}{\tau^2} \right) / \left( \frac{\Delta i_a^k}{\tau} \right)^2 = \frac{\Delta V_a^k - \Delta V_a^{k-1}}{(\Delta i_a^k)^2}, \quad (8.50)$$

其中

$$\Delta i_a^k = i_a^k - i_a^{k-1},$$
$$\Delta V_a^k = V_a^k - V_a^{k-1},$$
$$\Delta V_a^k - \Delta V_a^{k-1} = V_a^k - 2V_a^{k-1} + V_a^{k-2}. \quad (8.51)$$

因此，只要 $\Delta i_a$ 的除法是允许的，(8.50) 中的关系就近似了构建反馈控制所需的偏导数。值得注意的是，在应用中，(8.51) 中获得的信号可能容易受到高频噪声的影响。然而，考虑到 (8.4) 的平滑特性，只要低通滤波器不会引起缓慢的响应，我们就可以安全地使用它们。

在收敛阶段，由于电感电流在一段时间内严格地向其稳态值递增或递减，满足 $\Delta i_a \rightarrow 0$ 的概率非常低。因此，关系式 (8.50) 中所做的近似预计在达到稳态之前都是有效的。换句话说，由这些近似提供的反馈控制器将能够收敛到最大功率点（MPP）。

此外，控制器的性能也高度依赖于稳态响应，其中 $i_L$ 围绕其稳态值的振荡会导致 $i_L$ 的一些驻点，使得分母 $\Delta i_a \rightarrow 0$。设 $\kappa > 0$ 为允许进行除法的最小值，该值由设计考虑选定。那么，基于 (8.51) 中的二阶导数，$|\Delta i_a|$ 至少需要取 $\sqrt{\kappa}$ 才能进行有效的除法。因此，只要 $\Delta i_a$ 大于 $\sqrt{\kappa}$，就使用关系式 (8.50)。否则，样本将通过 $\Sigma_{\Delta i}$、$\Sigma_{\Delta V}$ 和 $\Sigma_{\Delta^2 V}$ 进行累积，而不更新近似值。之后，一旦满足条件 $|\Sigma_{\Delta i}| > \sqrt{\kappa}$，就进行除法运算，并使用累积的样本更新近似值。

如前所述，用于近似偏导数的技术依赖于 $i_L$ 变化的幅度。如果控制器选择让该电流静止一段时间，那么近似值也将不再更新。因此，这给了工作点尽可能远离 MPP 的机会。换句话说，始终需要在 $i_L$ 上施加最小扰动，以执行有效的近似并尽快决定合适的控制输入。因此，当 $i_L$ 的变化幅度不满足条件 $|\Delta i_a| > \sqrt{\kappa}$ 时，会根据 $i_L$ 变化的符号，向控制输入添加一个恒定的正值或负值，以鼓励扰动。该过程在算法 8.1 中进行了说明，其中近似值仅在满足条件时才更新；否则，样本将被累积以供将来使用，并且在每次迭代中持续向 PWM 值添加一个小扰动。

在仿真结果中，所提出的算法将被实现以控制在均匀和非均匀光照条件下的一个示例太阳能光伏阵列。

### 8.4.2 部分遮挡效应

部分遮挡现象在文献中被广泛研究，被认为是导致光伏组件之间电流-电压特性曲线失配的因素之一。尽管由部分遮挡光伏组件引起的非均匀光照被认为是最可能的情况，但还存在其他可能的缺陷，例如生产公差、积尘和老化 [Patel and Agarwal, 2008, Spertino and Akilimali, 2009]，这些也可能加剧失配效应。

#### 算法 8.1 用于近似偏导数的算法。

```
1: **procedure** 偏导数的近似
    **输入:**
2: 从 $i_a$ 和 $V_a$ 获得的样本;
    **输出:**
3: $\frac{\partial V_a}{\partial i_a}\bigg|_{i^k}$, $\frac{\partial^2 V_a}{\partial i_a^2}\bigg|_{i^k}$;
    **初始化:**
4: 选择 $\varepsilon$, $\kappa > 0$;
5: 设置 $\Sigma_{\Delta i}$, $\Sigma_{\Delta V}$, $\Sigma_{\Delta^2 V} = 0$;
6: **while** (true) **do**
7:     读取样本 $i_a^k$, $V_a^k$;
8:     根据 (8.51) 更新 $\Delta i_a^k$, $\Delta V_a^k$ 和 $\Delta^2 V_a^k$;
9:     **if** $|\Delta i_a| > \sqrt{\kappa}$ **then**
10:        使用 (8.50) 更新 $\frac{\partial V_a}{\partial i_a}\bigg|_{i^k}$, $\frac{\partial^2 V_a}{\partial i_a^2}\bigg|_{i^k}$;
11:    **else**
12:        $\Sigma_{\Delta i} := \Sigma_{\Delta i} + \Delta i_a^k$;
13:        $\Sigma_{\Delta V} := \Sigma_{\Delta V} + \Delta V_a^k$;
14:        $\Sigma_{\Delta^2 V} := \Sigma_{\Delta^2 V} + \Delta^2 V_a^k$;
15:        **if** $|\Sigma_{\Delta i}| > \sqrt{\kappa}$ **then**
16:            更新:
17:            $\frac{\partial V_a}{\partial i_a}\bigg|_{i^k} \simeq \frac{\Sigma_{\Delta V}}{\Sigma_{\Delta i}}$;
18:            $\frac{\partial^2 V_a}{\partial i_a^2}\bigg|_{i^k} \simeq \frac{\Sigma_{\Delta^2 V}}{(\Sigma_{\Delta i})^2}$;
19:            重置 $\Sigma_{\Delta i}$, $\Sigma_{\Delta V}$, $\Sigma_{\Delta^2 V} = 0$;
20:        **else**
21:            添加扰动:
22:            $\omega_c := \omega_c + \varepsilon \text{Sign}(\Sigma_{\Delta i})$;
23:        **end if**
24:    **end if**
25: **end while**
26: **end procedure**
```

**图 8.5** 部分遮挡事件前后系统工作点在 *I*–*V* 曲线上的演变，其中控制器由 (8.52) 定义。

如图 8.5 和 8.6 所示，由部分遮挡效应引起的电流-电压 (*I*–*V*) 曲线失配导致太阳能阵列的 *P*–*V* 特性曲线出现一些局部最大值。因此，传统的 MPPT 方法，如扰动观察法（P&O）、电导增量法和爬山法（HC）算法，以及控制系统方法，如滑模控制（SMC）、二阶滑模控制和双积分器控制，可能无法跟踪全局最大值，因为它们通过遵循增加输出功率的方向进行局部搜索。因此，需要更高级别的控制来系统地 [Bidram et al., 2012] 或随机地 [Sundareswaran et al., 2014] 在局部区域之间切换，以搜索太阳能阵列的最大 MPP。在这方面，文献中已经提出了一些方法，例如功率增量技术 [Koutroulis and Blaabjerg, 2012]、负载线 MPPT [Kobayashi et al., 2003, Ji et al., 2011] 和瞬时工作功率优化方法 [Carannante et al., 2009]，这些方法在某个阶段利用传统方法之一来识别与当前感兴趣区域对应的局部 MPP（更多细节请参见 [Bidram et al., 2012]）。因此，为了提升这些算法的性能，定理 8.1 建议的控制规则可以作为传统方法和先前提出的控制系统方法的替代方案来实现。

所提出的最优控制框架可以与文献中提出的算法相结合，以解决非均匀光照中出现的失配效应。在本章中，我们利用负载线技术以及推论 8.1 中获得的最优电压控制，在部分遮挡事件后重新定位工作点。与 [Ji et al., 2011] 相比，要实现 [Kobayashi et al., 2003]，需要额外的电路来在线测量 $V_{\text{oc}}$ 和 $I_{\text{sc}}$。因此，我们通过以下控制规则组成主控制器：

控制器一：(8.7) 结合 (8.26)，使用 (8.25)，
控制器二：(8.7) 结合 (8.26)，使用 (8.42), (8.52)

其中控制器的选择由算法 8.2 控制，该算法利用了 Ji et al. [2011] 中的负载线技术。该方法的图形表示以及仿真结果将在第 8.5 节中提供。

## 8.5 仿真结果

为了在现实条件下评估所提出的方法，加拿大太阳能 CS6X-335M-FG 组件 [Canadian Solar, 2022] 已在 MATLAB/Simulink® 中进行了仿真，并使用获得的控制规则在不同天气条件下产生最大功率。该组件包含 72 个太阳能电池，其电气特性列于表 8.2 中。在本次仿真中，光伏阵列由 12 个组件组成，放置在 6 个并联支路中，每个支路中有 2 个组件串联。如图 8.1 所示，一个 DC-DC 升压

## 8.5 仿真结果

表 8.2 CS6X-335M-FG 组件的电气数据 [Canadian Solar, 2022]。

| 标准测试条件 (1000 W/m² 和 25 °C) | 数值 |
| :--- | :--- |
| 标称最大功率 (P_max) | 335 W |
| 开路电压 (V_oc) | 46.1 V |
| 短路电流 (I_sc) | 9.41 A |
| 温度系数 (P_max) | -0.41%/°C |
| 温度系数 (V_oc) | -0.31%/°C |
| 温度系数 (I_sc) | 0.053%/°C |
| 标称组件工作温度 (NMOT) | 43 ± 2 °C |

使用转换器来调节施加到光伏阵列的负载，从而实现对太阳能阵列工作点的控制。控制输入 (8.7) 由 (8.26) 中获得的最优控制律构建。根据由 (8.24) 定义的代价泛函 (8.23)，增大 S 会惩罚控制努力。此外，观察 (8.26) 可以发现，控制规则中仅出现了 S 和 p 的比例。因此，通过任意固定缩放值函数的 p，并相对改变 S，可以获得对应于期望性能的控制参数。关于注 8.3，对于控制器 (8.52) 中的每一个，参数分别选择为 [S, p] = [5.88, 1 × 10⁻⁵] 和 [S, p] = [1, 1 × 10⁻²]。

由于考虑了转换器的平均模型，控制律给出的连续值需要转换回符合子系统数量的量化信号。因此，u(t) ∈ [0,1] 给出的任何值都被视为占空比，用于在特定时间段内持续生成脉冲信号以驱动开关，该时间段取决于为 PWM 选择的频率。此外，输出负载由 PI 控制器控制，以将输出电压 v_C 调节到固定的直流电压电平 V_o。对于连接到交流电网的光伏阵列，这可以由 DC-AC 逆变器替代。系统的示意图如图 8.7 所示。

在本次仿真中，升压转换器的参数设置为以下值：L = 0.2 mH，R_L = 1 Ω，C = 2500 μF。同时，开关组件的选择如下：对于二极管，V_On = 0.6 V，导通电阻 = 0.3 Ω，关断电导 = 10⁻⁸ Ω⁻¹；对于开关，导通电阻 = 10⁻² Ω，关断电导 = 10⁻⁶ Ω⁻¹。PWM 频率设置为 65 kHz，占空比值由控制器每 0.1 ms 更新一次。此外，我们设置 k_PID = [6, 10, 0]。除非另有明确说明，仿真中任何部分的期望输出电压电平均假设为 V_o = 120 V。

图 8.7 在 Matlab Simulink 中模拟的太阳能光伏系统及其所提控制方法的示意图。

### 算法 8.2 部分遮挡条件下的控制方案算法。

```
1: procedure 部分遮挡条件下的控制方案
2:     输入：从 i_a 和 V_a 获得的采样值；
3:     输出：从 (8.52) 中选择的子控制器。
4:     初始化：
5:         选择 ς > 0；
6:         定义 V_ref = 0，Controller = Controller_One；
7:         while (true) do
8:             读取采样值 i_a^k, V_a^k；
9:             if (partial_shading_condition) then
10:                V_ref = (N_s V_oc / N_p I_sc) * i_a^k；
11:                Controller = Controller_Two；
12:                while (|V_a^k - V_ref| > ς) do
13:                    读取采样值 V_a^k；
14:                end while
15:                Controller = Controller_One；
16:            end if
17:        end while
18: end procedure
```

### 8.5.1 模型与控制验证

由于太阳能光伏系统的功能主要受输入辐照度和温度变化的影响，因此通过改变这些参数来研究所提出的非线性最优控制 (NOC) 方法的性能。图 8.3 显示了通过将辐照功率从 400 改变到 1000 W/m² 所得到的模拟太阳能阵列的输出结果。类似地，图 8.4 中的下一组图表是通过将环境温度从 5 改变到 65 °C 获得的。在这两个图中，系统从静止状态启动，即 x = 0。然后，工作点在由输入辐照度和温度确定的 I-V 和 P-V 特性曲线上持续移动，直到达到其最大功率点 (MPP)。当输入不改变时，系统在 MPP 附近运行。一旦输入开始以斜坡方式移动到下一个值，控制器也会将工作点调节到系统的相应 MPP。因此，在这些图中可以明显看出，所提出的控制器能够在温度和辐照度受到扰动的情况下，成功地将工作点引导至 MPP 并对其进行跟踪。

### 8.5.2 对比结果

在系统的对比结果中，将获得的控制律与两种针对生成控制信号性能改进的最新方法进行了比较：SMC [Rezkallah et al., 2017] 和二阶 SMC [Kchaou et al., 2017]。为了公平比较，所有模拟方法均选择相同的升压转换器和太阳能光伏系统。

作为第一个场景，我们生成了一个随机快速变化的信号作为系统的输入辐照度，同时工作温度固定在 25 °C。该信号如图 8.8d 所示。通过使用这些输入运行仿真，在图 8.9 中捕获了最优控制和其他两种方法的输出功率。在第二个场景中，通过将输入辐照度固定在 800 W/m² 并施加变化的温度来完成相同的操作，如图 8.10d 所示。

通过图 8.9 和图 8.11 中的输出功率对比结果，我们可以观察到 SMC 控制比其他方法更快地达到 MPP，但几乎在所有地方都显示出恒定的抖振效应。二阶 SMC 在抖振效应方面显示出改进的结果；然而，它未能在仿真中展示出鲁棒的性能。例如，参见图 8.9a 和图 8.11b，其中二阶 SMC 成功地有效减少了抖振效应，而在图 8.9c 和图 8.11c 中，MPP 附近的振荡幅度几乎与 SMC 控制一样大。此外，二阶 SMC 在输入快速变化时（即在收敛阶段）表现出缓慢的响应，因此在快速变化的天气条件下失去了对 MPP 的跟踪。例如，分别参见图 8.9a 和图 8.11a。与二阶 SMC 控制相比，具有保证成本的所获得控制能够在不同天气条件下保持恒定的性能。此外，从图 8.9 和图 8.11 给出的对比误差结果可以清楚地看出，所提出的控制律优于其他两种方法，其中任何控制方法的误差图都是通过在任何时间点 t ∈ [0, 1] 上，其相应输出功率与所有三种方法中最大值的绝对差值获得的。这在图 8.8 和图 8.10 中给出的相应控制信号中也很明显，最优控制信号显示出最平滑的响应，几乎没有抖振效应。

图 8.10 在 (d) 所示的环境温度变化下，所获得的控制信号 (NOC) 与 SMC 和二阶 SMC 的比较。(a) SMC 控制信号。(b) 二阶 SMC 控制信号。(c) 所提出的 NOC 控制信号。(d) 温度 (°C)。

### 8.5.3 无模型方法结果

为了验证使用所提出的近似过程的无模型控制器，算法 8.1 以变化的辐照度作为输入进行了实现。如前所述，κ 是一个足够小的值，可以产生有效的除法。此

### 8.5.4 分段学习结果

在本节中，我们在一个示例光伏系统上实现分段学习控制器。为此，我们将光伏系统视为一个黑箱，其特性 $P-V$ 和 $I-V$ 曲线与最大功率点（MPP）一同在图 8.13 中给出。针对系统 (8.45)，我们选择观测向量为 $[i_L \ v_c \ \xi]$。为了开始学习，我们需要定义分段模型的划分。因此，我们使用向量 $[11, 11, 11]$ 对状态空间进行均匀网格划分，该向量对应于状态向量。我们仅选择线性和常数基函数，从而得到一个线性分段仿射（PWA）模型。关于近似偏导数以及分段模型学习器收敛性的讨论，系统需要通过某些输入信号进行持续激励。因此，在控制信号上叠加了一个幅值为 0.03、频率为 76 Hz 的正弦探测信号。此外，我们定义了目标函数，其中 $Q = \text{diag}([0, 0, 10^2])$ 且 $R = [10^2]$。

根据定义的目标，预计在经过足够的学习时间后，控制器将驱动 $\xi$ 趋于零。根据 MPP 的定义，这保证了系统在 MPP 处运行。从图 8.14 可以观察到，经过大约 0.4 秒的训练后，$\xi$ 确实收敛到零。因此，学习控制能够实现 MPPT 目标。光伏阵列电压 $V_a$ 也能跟踪图 8.13 给出的 MPP 电压，这也证明了这一点。

### 8.5.5 局部遮阴结果

考虑如图 8.15 所示的局部遮阴效应，我们在均匀和非均匀辐照条件下对光伏阵列进行了仿真。为此，我们实现了算法 8.2，其中 $\varsigma = 1$，直流母线电压设置为 $V_o = 160$。此外，我们使用算法 8.1 来估计偏导数。

工作点在 $I$-$V$ 和 $P$-$V$ 曲线上的演化过程分别在图 8.5 和图 8.6 中给出。系统从零初始状态开始运行，假设为均匀辐照。如图 8.6 系统的 $P$-$V$ 曲线所示，控制器一 (8.52) 用于达到系统的 MPP。一旦系统暴露于非均匀辐照，$P$-$V$ 曲线中会出现一些局部极大值。因此，算法检测到局部遮阴条件，并计算参考电压为 $V_{\text{ref}} = 49.5$ V。控制器二 (8.52) 跟踪该电压，直到 $V_a$ 与参考电压的 $\varsigma$-接近，其中 $\varsigma$ 可以根据光伏阵列的开路电压来选择，以确保保持在全局 MPP 的邻域内。一旦输出电压到达计算出的 $V_{\text{ref}}$ 的邻域，控制器一 (8.52) 再次被激活，以跟踪该局部区域（预期为全局 MPP）的 MPP。图 8.16 展示了与图 8.5 和图 8.6 对应的输出功率、电压和电流。此外，图 8.16 还标示了控制信号以及由 (8.52) 给出的子控制器之间的切换。

**图 8.16** 太阳能光伏阵列的输出电压和电流信号以及控制信号，其中对应于图 9 和图 10 的遮阴事件在 0.2 秒时被检测到。

## 8.6 总结

针对文献中缺乏太阳能光伏系统性能分析的问题，我们开发了一种最优反馈控制方法，以改善系统的收敛性和稳态响应。作为性能度量的非线性非二次代价函数引入了交叉加权项，在稳定性和最优性分析中增加了一个自由度。然后，通过最小化相应的哈密顿函数，我们得到了一个非线性最优反馈控制器。该思想被用于建立两个控制器，分别用于跟踪 MPP 和给定的参考电压，并根据处理局部遮阴条件的算法分别激活。此外，所得的最优控制规则涉及太阳能光伏阵列输出电压相对于电感电流的偏导数。因此，所提方案的精确实现依赖于太阳能光伏模型的细节。这促使我们获得一种基于无模型的控制方案。此外，我们提出了一种基于分段学习的控制方法，放宽了对精确动力学模型的需求。通过在真实的太阳能光伏模型上实现所提算法获得的仿真结果，证明了该方法在均匀和非均匀辐照条件下的适用性。此外，在比较结果中，非线性最优控制（NOC）展示了合适的收敛响应，并在 MPP 附近具有最小的振荡。与二阶滑模控制（SMC）相比，采用最优方法进一步减少了 SMC 中出现的抖振现象，并保证了性能度量。

## 参考文献

Dennis S. Bernstein. Nonquadratic cost and nonlinear feedback control. *International Journal of Robust and Nonlinear Control*, 3(3):211–229, 1993.

Enrico Bianconi, Javier Calvente, Roberto Giral, Emilio Mamarelis, Giovanni Petrone, Carlos Andrés Ramos-Paja, Giovanni Spagnuolo, and Massimo Vitelli. A fast current-based MPPT technique employing sliding mode control. *IEEE Transactions on Industrial Electronics*, 60(3):1168–1178, 2013.

Ali Bidram, Ali Davoudi, and Robert S. Balog. Control and circuit techniques to mitigate partial shading effects in photovoltaic arrays. *IEEE Journal of Photovoltaics*, 2(4):532–546, 2012.

Canadian Solar. Datasheet for Dymond CS6X-M-FG module, 2022. URL https://si-datastore.s3.us-west-2.amazonaws.com/documents/ooSrMSYUtK69SKhxerIcly4u3wNETGXc6IupV1Tv.pdf.

Giuseppe Carannante, Ciro Fraddanno, Mario Pagano, and Luigi Piegari. Experimental performance of MPPT algorithm for photovoltaic sources subject to

# 9 应用于四旋翼飞行器的底层控制

本章以基于结构化在线学习（SOL）的四旋翼飞行器控制为例进行案例研究。本章呈现的结果发表于 Farsi 和 Liu [2022]。

### 9.1 引言

四旋翼飞行器因其在各种应用中的高效性而备受关注。如今，四旋翼飞行器以合理的成本和多种尺寸生产，这证明了其在新环境中日益普及的合理性。其应用范围可从工业到日常生活，并且能够到达和操作那些人类进入可能昂贵或危险的环境。为满足高需求，研究人员在过去十年中开发了广泛的方法来控制四旋翼飞行器执行复杂任务和高精度特技。

为了实现四旋翼飞行器的有效飞行，涉及两个层级的控制：维持悬停位置稳定性所需的底层控制，以及提供一系列设定点作为指令以实现特定目标的高层控制。尽管已经为各种目标在四旋翼飞行器上实现了有效的控制器，但此类控制器的设计和调参过程仍然需要大量关于主导动力学的专家知识和实验来确定精确的系统参数。考虑到四旋翼飞行器欠驱动和快速的动力学特性，这变得更加具有挑战性。因此，拥有成功的学习方法极为理想，因为它可以在最少了解动力学的情况下，自动化并加速达到飞行状态的过程。

Chian-Song Chiu 和 Ya-Lun Ouyang. 不确定光伏系统的鲁棒最大功率跟踪控制：一种统一的TS模糊模型方法。 *IEEE Transactions on Control Systems Technology*, 19(6):1516–1526, 2011.

Chen-Chi Chu 和 Chieh-Li Chen. 光伏电池的鲁棒最大功率点跟踪方法：一种滑模控制方法。 *Solar Energy*, 83(8):1370–1378, 2009.

G. Silva Deaecto, José Cláudio Geromel, F. S. Garcia, and J. A. Pomilio. 开关仿射系统控制设计及其在DC-DC转换器中的应用。 *IET Control Theory and Applications*, 4(7):1201–1210, 2010.

Trishan Esram and Patrick L. Chapman. 光伏阵列最大功率点跟踪技术比较。 *IEEE Transactions on Energy Conversion*, 22(2):439–449, 2007.

Milad Farsi and Jun Liu. 太阳能光伏系统的非线性最优反馈控制与稳定性分析。 *IEEE Transactions on Control Systems Technology*, 28(6):2104–2119, 2019.

Nicola Femia, Giovanni Petrone, Giovanni Spagnuolo, and Massimo Vitelli. 扰动观察最大功率点跟踪方法的优化。 *IEEE Transactions on Power Electronics*, 20(4):963–973, 2005.

Wassim M. Haddad and VijaySekhar Chellaboina. *非线性动力系统与控制：基于Lyapunov的方法*. Princeton University Press, 2011.

Wassim M. Haddad and Andrea L'Afflitto. 有限时间稳定与最优反馈控制。 *IEEE Transactions on Automatic Control*, 61(4):1069–1074, 2016.

Young-Hyok Ji, Doo-Yong Jung, Jun-Gu Kim, Jae-Hyung Kim, Tae-Won Lee, and Chung-Yuen Won. 部分遮挡条件下PV阵列失配补偿的实时最大功率点跟踪方法。 *IEEE Transactions on Power Electronics*, 26(4):1001–1009, 2011.

A. Kchaou, A. Naamane, Y. Koubaa, and N. M'sirdi. 基于二阶滑模的光伏应用MPPT控制。 *Solar Energy*, 155:758–769, 2017.

Kenji Kobayashi, Ichiro Takano, and Yoshio Sawada. 部分遮挡日照条件下光伏系统两级最大功率点跟踪控制研究。 In *Proceedings of the IEEE Power Engineering Society General Meeting*, volume 4, pages 2612–2617. IEEE, 2003.

Eftichios Koutroulis and Frede Blaabjerg. 一种在部分遮挡条件下跟踪光伏阵列全局最大功率点的新技术。 *IEEE Journal of Photovoltaics*, 2(2):184–190, 2012.

Jae Ho Lee, HyunSu Bae, and Bo Hyung Cho. 具有可变步长的改进型电导增量MPPT算法。 In *Proceedings of the International Power Electronics and Motion Control Conference*, pages 603–607. IEEE, 2006.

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

在 Dulac-Arnold 等人 [2019] 的研究中，强调了强化学习（RL）方法应用的主要挑战。在各类 RL 方法中，基于模型的强化学习（MBRL）技术有时比无模型方法更受青睐，因为它们在从有限数据中学习方面效率更高，并且具有计算上易于处理的特性，允许实时推断策略。相比之下，直接 RL 方法通常需要大量数据和长时间的训练 [Duan et al., 2016]。因此，在本章中，我们将仅讨论那些能在几次尝试中提供学习机会的 MBRL 策略。

已有大量 MBRL 方法应用于飞行器，这些方法利用人类引导的演示来收集数据，并建立一个能为给定动作最佳预测未来状态的模型 [Coates et al., 2009; Bansal et al., 2016]。此外，MBRL 技术在四旋翼无人机上也得到了有效实施，这些无人机假设机载有稳定的低级控制器来学习高级控制 [Liu et al., 2016a; Abdolhosseini et al., 2013; Becker-Ehmck et al., 2020]，但这不在本章的讨论范围内。因此，在本章中，我们感兴趣的是获得一种不需要初始控制器且无需系统参数知识的低级控制。

最近，Lambert 等人 [2019] 的作者提出了一种有趣的方法，通过在真实的微型四旋翼无人机（通常称为 Crazyflie）上运行 MBRL 方法来学习低级控制器。在这种方法中，他们通过收集实验数据来训练一个神经网络，然后利用该网络在图形处理单元（GPU）上运行随机射击模型预测控制（MPC），以建立实时控制器。该方法能在几次尝试内成功达到悬停位置。然而，需要 GPU 来学习低级控制可能被视为其实施的一个限制因素。

在本章中，与 Lambert 等人 [2019] 类似，我们使用沿随机开环轨迹获得的飞行数据来建立初始模型，无需任何专家演示。然而，与 [Lambert et al., 2019] 不同的是，一旦获得初始模型及相应的控制器，我们就切换到闭环学习形式，以优化模型和所达到的性能。为了验证该方法，我们从被视为黑箱的四旋翼无人机非线性模型中获取数据。

对于一个实用的框架，MBRL 方法必须具有数据高效性，同时足够快以实现实时实施。与 [Lambert et al., 2019] 不同，我们的方法不需要大量的计算资源，因为我们通过有限数量的基函数来学习系统，并相应地获得反馈控制规则。因此，它可以作为实施中的轻量级替代方案。此外，在 Lambert 等人 [2019] 的研究中，目标是达到悬停位置，而在本章中，除了姿态控制外，我们还控制位置。这意味着四旋翼无人机同时学习到达并停留在三维空间中的给定点。这也将最大限度地减少四旋翼无人机滑出训练环境的情况。

为了学习目的，我们实现了 Farsi 和 Liu [2020] 提出的 SOL 方法，并采用递归最小二乘（RLS）算法，该算法以其在在线应用中的高效率而闻名。RLS 的成功应用可以在 Liu 等人 [2016b]、Wu 等人 [2015]、Yang 等人 [2013] 和 Schreier [2012] 的研究中找到。在本章中，作为神经网络方法的替代，我们使用了一个由基函数库构成的系统结构。因此，通过采样输入和状态，我们采用 RLS 来更新系统模型。然后，利用模型中假设的结构以及价值函数关于同一组基函数的二次参数化，我们得到一个矩阵微分方程来更新控制器，该控制器可以高效地在线积分。SOL 的一个扩展版本在 Farsi 和 Liu [2021] 中提出，用于跟踪未知系统，该扩展也可以在四旋翼无人机上实施。然而，在本章中，我们将仅关注姿态-位置控制。

本章其余部分的组织如下：在第 9.2 节，我们将介绍四旋翼无人机的非线性模型。在第 9.3 节，我们将重点介绍 SOL 框架，以及在四旋翼无人机上实时实施所需的实用考虑因素。第 9.4 节包含仿真结果。

## 9.2 四旋翼无人机模型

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

## 9.3 基于 RLS 标识器的四旋翼无人机结构化在线学习

接下来，我们将详细讨论所提出学习过程的不同阶段。此外，我们还将介绍实施中需要考虑的因素以及所提框架的计算特性。

### 9.3.1 学习过程

学习过程按以下顺序进行：在第一阶段（预运行），我们以开环形式运行四旋翼无人机，每个电机的 PWM 值几乎相等。这些值以随机方式轻微扰动，以提供探测输入信号，从而从系统中收集多样化的样本。此类探测信号的设计和重要性在 MBRL 技术中，尤其是在系统辨识算法中，已有充分研究。例如，可参见 Pierre 等人 [2009] 和 Kamalapurkar 等人 [2018] 的研究。这些数据用于建立初始模型，以启动在线学习。

在第二阶段，我们利用预运行中获得的初始模型，以闭环形式实施学习。在控制回路中，在任何时间步 $t_k$，获取状态样本并相应地评估一组基函数。接下来，使用 RLS 算法更新系统模型。然后，利用测量值和最新的模型系数来更新价值函数，该函数用于计算下一步 $t_{k+1}$ 的控制值。

> **注 9.1** 考虑到我们假设对系统系数一无所知，初始学习是通过几次不安全的尝试完成的，类似于 Lambert 等人 [2019] 的研究。因此，系统的最初运行可能表现出较差的控制性能或不稳定性，这需要一个安全的训练环境和/或一个允许安全碰撞的重置机制。

两个模块负责在循环中进行控制和模型更新，接下来将进行讨论。

#### 控制更新

考虑四旋翼无人机模型（9.1），我们使用位置、速度、姿态和角速度构成状态向量：

$x := [y \ v \ \chi \ \omega]$

其中 $x \in D \subseteq \mathbb{R}^n$，$u \in U \subseteq \mathbb{R}^m$，$n = 12$，$m = 4$。如前所述，角度 $\chi$ 可以通过状态 $R$ 获得。

沿从初始条件 $x_0 = x(0)$ 开始的轨迹最小化的代价泛函采用以下线性二次型形式：

$J(x_0, u) = \lim_{T \to \infty} \int_0^T e^{-\gamma t} (x^T Q_0 x + u^T R_0 u) \, dt, \quad (9.2)$

其中 $Q_0 \in \mathbb{R}^{n \times n}$ 是半正定矩阵，$\gamma \ge 0$ 是折扣因子，$R_0 \in \mathbb{R}^{m \times m}$ 是一个对角矩阵，其元素均为正值，由设计准则给出。

## 9 应用于四旋翼的低级控制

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

通常，不存在解析方法可以求解此类偏微分方程并获得最优值函数。然而，文献表明，可以通过数值技术计算近似解。

假设最优值函数具有以下形式：

$$V = \Phi(x)^T P \Phi(x), \tag{9.7}$$

其中 $P$ 是对称矩阵。则哈密顿量为

$$H = e^{-\gamma t}(\Phi(x)^T \bar{Q}_0 \Phi(x) + u^T R_0 u) + e^{-\gamma t} \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} \left( W\Phi(x) + \sum_{j=1}^{m} W_j\Phi(x)u_j \right)$$
$$+ e^{-\gamma t} \left( \Phi(x)^T W^T + \sum_{j=1}^{m} u_j^T \Phi(x)^T W_j^T \right) \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x).$$

此外，基于 $R_0$ 的对角结构，$u$ 的二次项可以根据其分量重写，其中 $r_{0j} \neq 0$ 是矩阵 $R_0$ 对角线上的第 $j$ 个分量。为了最小化所得的哈密顿量，我们需要

$$\frac{\partial H}{\partial u_j} = 2r_{0j} u_j + 2\Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} W_j \Phi(x) \quad (9.8)$$
$$= 0, \quad j = 1, 2, \dots, m.$$

因此，第 $j$ 个最优控制输入如下获得：

$$u_j^* = -\Phi(x)^T r_{0j}^{-1} P \frac{\partial \Phi(x)}{\partial x} W_j \Phi(x). \quad (9.9)$$

基于 Farsi 和 Liu [2020] 的研究，将最优控制代入哈密顿量，可以得到以下更新规则。

$$-\dot{P} = \bar{Q}_0 + P \frac{\partial \Phi(x)}{\partial x} W + W^T \frac{\partial \Phi(x)^T}{\partial x} P - \gamma P$$
$$- P \frac{\partial \Phi(x)}{\partial x} \left( \sum_{j=1}^{m} W_j \Phi(x) r_{0j}^{-1} \Phi(x)^T W_j^T \right) \frac{\partial \Phi(x)^T}{\partial x} P. \quad (9.10)$$

在标准的最优控制方法中，这个方程必须在时间上反向求解，这假设了对系统有完全的了解，即在整个时间范围内已知 $W$ 和 $W_j$。然而，在本章中，我们感兴趣的是学习问题，其中系统模型最初可能未知。因此，我们将所得的微分方程沿正向传播。这将提供一个机会，在任何步骤中，随着控制更新，在线更新我们对系统动力学的估计。

在这种方法中，我们从某个 $x_0 \in D$ 开始运行系统，然后沿着系统轨迹求解矩阵微分方程 (9.10)。已经开发了不同的求解器，可以有效地积分微分方程。尽管求解器可能采用较小的步长，但我们只允许在时间步 $t_k = kh$ 进行测量和控制更新，其中 $h$ 是采样时间，$k = 0, 1, 2, \dots$。为了在连续时间中求解 (9.10)，我们使用 LSODA 求解器 [Hindmarsh and Petzold, 2005]，其中该方程中的权重和状态分别通过系统辨识算法和控制循环每次迭代的测量值 $x_k$ 进行更新。$P_0$ 的推荐选择是一个分量为零或非常小的值的矩阵。

微分方程 (9.10) 还需要在任何时间步评估 $\partial \Phi / \partial x_k$。由于基函数 $\Phi$ 是预先选择的，偏导数可以解析计算并存储为函数。因此，它们可以以与 $\Phi$ 本身类似的方式对任何 $x_k$ 进行评估。通过求解 (9.10)，我们可以根据 (9.9) 在任何时间步 $t_k$ 计算控制更新。尽管在学习的最初步骤中，控制预计不会朝着控制目标迈出有效的步伐，但它可以帮助探索状态空间，并通过学习更多关于动力学的知识而逐步改进。

#### 模型更新

在上一步中，我们考虑了一个给定的结构化非线性系统，如 (9.4) 所示。因此，有了系统的控制和状态样本，我们需要一个算法来更新系统权重的估计。如 Brunton 等人 [2016] 和 Kaiser 等人 [2018] 所研究的，SINDy 是一种数据高效的工具，用于提取采样数据的潜在稀疏动力学。在这种方法中，除了辨识之外，还通过最小化以下目标来促进权重的稀疏性：

$$[\hat{W} \quad \hat{W}_1 \dots \hat{W}_m]_k = \arg \min_{\tilde{W}} \quad \|\dot{X}_k - \tilde{W}\Theta_k\|_2^2 + \lambda \cdot \|\tilde{W}\|_1, \qquad (9.11)$$

其中 $k$ 是时间步，$\lambda > 0$，$\Theta_k$ 包含一个样本矩阵，其列为

$$\Theta_k^s = [\Phi^T(x^s) \quad \Phi^T(x^s)u_1^s \quad \dots \quad \Phi^T(x^s)u_m^s]_k^T,$$

对应于第 $s$ 个样本。同样地，$\dot{X}$ 保存了采样状态导数的表格。

基于样本历史更新 $\hat{W}_k$ 可能不被青睐，因为所需的样本数量往往很大。特别是，由于计算引起的延迟，实时实现可能不可行。存在其他技术可以在不同情况下替代使用，例如神经网络、非线性回归或任何其他函数近似，以及系统辨识方法。对于实时控制应用，考虑到 (9.4) 中对系统权重的线性依赖，可以选择 RLS 算法，该算法仅使用系统的最新样本和 $\hat{W}_{k-1}$，因此运行速度会快得多。

因此，在四旋翼上的 SOL 应用中，我们采用 RLS 算法。此外，为了提高辨识的运行时间，我们只选择线性和常数基函数。考虑到四旋翼通常在悬停状态附近运行，这样的近似仍然能够保持系统所需的特性。然而，为了获得更好的结果，可以如 Farsi 和 Liu [2020] 所示，在库中添加更高阶的多项式。

在本章进行的 SOL 实现中，我们将预测误差 $\hat{e}_k = \|\dot{x}_k - \hat{\dot{x}}_k\|$ 与平均值 $\bar{\hat{e}}_k = \sum_{i=1}^k \hat{e}_k/k$ 进行比较。因此，如果条件 $\hat{e}_k > \eta \bar{\hat{e}}_k$ 成立，我们使用该样本来更新模型，其中常数 $0 < \eta < 1$ 调整阈值。选择较小的 $\eta$ 值将增加将样本添加到数据库的速率。

### 9.3.2 具有不确定动力学的渐近收敛

安排好辨识器和控制器后，我们只需考虑模型不确定性对渐近收敛到平衡点的影响。假设系统结构如下：

$$\dot{x} = W\Phi + \sum_{j=1}^{m} W_j \Phi \hat{u}_j + \epsilon, \quad (9.12)$$

其中 $\hat{u}_j = -\Phi^T R^{-1} \hat{P}_x \hat{W}_j \Phi$ 是基于系统估计（$\hat{W}, \hat{W}_j$）获得的反馈控制规则。此外，$\epsilon$ 是 $D$ 中的有界近似误差。假设 $W = \hat{W} + \tilde{W}$ 和 $W_j = \hat{W}_j + \tilde{W}_j$，这可以改写为：

$$\dot{x} = \hat{W}\Phi + \sum_{j=1}^{m} \hat{W}_j \Phi \hat{u}_j + \Delta(t), \quad (9.13)$$

其中未辨识的动力学被归并为 $\Delta(t)$。假设反馈控制 $u_j$ 在 $D$ 中有界，我们有 $\|\Delta(t)\| \le \bar{\Delta}$。为了渐近收敛，同时也为了增强控制器的鲁棒性，应该考虑不确定性的影响。因此，我们使用一个辅助向量 $\rho$ 来得到

$$\dot{x} = \hat{W}\Phi + \sum_{j=1}^{m} \hat{W}_j \Phi \hat{u}_j + \Delta(t) + \rho - \rho$$
$$= \hat{W}_{\rho}\Phi + \sum_{j=1}^{m} \hat{W}_j \Phi \hat{u}_j + \Delta(t) - \rho,$$

其中假设 $\Phi$ 也包含常数基，我们调整了系统矩阵中相应的列以得到 $\hat{W}_{\rho}$。在 $\bar{\Delta} = 0$ 的情况下，可以获得控制器 $\hat{u}$，使得闭环系统是局部渐近稳定的。对于 $\bar{\Delta} > 0$ 的情况，尽管当 $\bar{\Delta}$ 足够小时系统将保持稳定，但它可能不会渐近收敛到零。然后，类似于 Xian 等人 [2004] 和 Qu 与 Xu [2002] 的研究，我们如下获得 $\rho$ 以帮助将系统状态滑动到零：

$$\rho = \int_{0}^{t} [k_1 x(\tau) + k_2 \text{sign}(x(\tau))] d\tau,$$

其中 $k_1$ 和 $k_2$ 是正标量。可以证明，随着时间的推移 $\|\Delta(t) - \rho\| \to 0$，因此系统将渐近收敛到原点。

### 9.3.3 计算特性

通过关系式 (9.10) 更新参数的计算复杂度受限于维度为 $p$ 的矩阵乘法的复杂度，即$\mathcal{O}(p^3)$。此外，需要注意的是，关于参数矩阵 $P$ 的对称性，该方程更新了 $L = (p^2 + p)/2$ 个参数，这些参数对应于价值函数中使用的基函数数量。因此，就参数数量而言，其复杂度为 $\mathcal{O}(L^{3/2})$。Farsi 和 Liu [2020] 讨论了这可以比类似的 MBRL 技术（如 Kamalapurkar 等人 [2016b]、Bhasin 等人 [2013] 和 Kamalapurkar 等人 [2016a]）快得多地完成。如果仅选择线性和常数基函数，我们将需要进行维度为 13 的矩阵乘法来更新四旋翼的控制器。图 9.1 中报告的四旋翼运行时间结果表明，计算控制的最大处理时间为 8 毫秒。

此外，如前所述，RLS 已在许多在线辨识技术中实现 [Liu 等人, 2016b; Wu 等人, 2015; Yang 等人, 2013; Schreier, 2012]。同样，图 9.1 中的运行时间结果证实，RLS 更新可以在 2 毫秒内高效完成。

因此，控制回路中计算所增加的总延迟最多约为 10 毫秒。因此，100 Hz 的控制频率是可实现的，这足以控制各种四旋翼飞行器。

![](img/480ea1caf78525c9287e88962cb6abe4_233_0.png)

**图 9.1** 辨识和控制算法的运行时间直方图。

表 9.1 仿真用 Crazyflie 的系数。

| $m$ | $0.33$ (Kg) | $d$ | $39.73 \times 10^{-3}$ (m) |
| :--- | :--- | :--- | :--- |
| $I_{xx}$ | $1.395 \times 10^{-5}$ (Kg×m$^2$) | $C_T$ | $0.2025$ |
| $I_{yy}$ | $1.436 \times 10^{-5}$ (Kg×m$^2$) | $C_D$ | $0.11$ |
| $I_{zz}$ | $2.173 \times 10^{-5}$ (Kg×m$^2$) | $g$ | $0.98$ (m/s$^2$) |

## 9.4 数值结果

在仿真中，我们考虑了 Crazyflie 的非线性模型 (9.1)，其中参数取自 Luis 和 Ny [2016]，如表 9.1 所列。该模型被视为黑箱以模拟现实世界的实现。该模型使用 Runge-Kutta 求解器进行积分。

通过这些仿真，我们假设可以完全访问状态。然后，我们使用一步后向近似获得状态导数。

我们在一台 2.6 GHz Intel Core i5 的计算机上使用 Python 进行了仿真，包括通过 Vpython 模块 [Scherer 等人, 2000] 生成的 3D 图形，如图 9.2 所示。所有仿真的采样率为 66.6 Hz ($h = 15$ ms)。因此，控制输入值以相同的速率计算。在学习过程中，为了模拟 Crazyflie 的精确行为，我们以足够高的精度积分连续微分方程。但是，我们只允许在符合采样率的时间步长进行测量。此外，初始位置是随机选择的，而其余状态设置为零。

![](img/480ea1caf78525c9287e88962cb6abe4_234_0.png)

198 | 9 四旋翼飞行器底层控制的应用

![](img/480ea1caf78525c9287e88962cb6abe4_235_0.png)

控制器算法在以下设置下运行，这些设置定义了目标函数和基函数：

```
$Q_0 = \text{diag}([20, 20, 20, 0.8, 0.8, 0.8, 0, 0, 0, 0.4, 0.4, 0.04])$,
$R_0 = 3.5 \times 10^{-7}I_{4\times4}$, $\Phi = \{1, x\}$, $\gamma = 0.4$.
```

我们选择 $x_{\text{ref}} = [0, 0, 3]\,\text{m}$ 和 $\psi_{\text{ref}} = 30^\circ$。在图 9.3 和 9.4 中，展示了四旋翼在不同运行中相对于参考的姿态和位置误差，其中我们在开始闭环学习之前进行了三次预运行。训练的仿真视频也已上传至 https://youtu.be/QO8Ql83qKFM。尽管四旋翼在最初的运行中表现出不稳定行为（如注 9.1 所预期），但它很快就能达到并保持稳定的悬停模式。图 9.5 显示了使用 RLS 辨识的模型系数。此外，在飞行 68 秒内收集了 634 个样本后，它在运行 #2 结束时成功到达目标点（图 9.6 和 9.7）。

9.4 数值结果 | 199

![](img/480ea1caf78525c9287e88962cb6abe4_236_0.png)

图 9.4 学习过程中的位置控制结果，展示了从随机初始位置开始的不同运行。

![](img/480ea1caf78525c9287e88962cb6abe4_236_1.png)

图 9.5 由 RLS 辨识的模型系数，在系统的一次运行中显示。

200 | 9 四旋翼飞行器底层控制的应用

![](img/480ea1caf78525c9287e88962cb6abe4_237_0.png)

图 9.6 由学习到的控制生成的四旋翼 PWM 输入。

![](img/480ea1caf78525c9287e88962cb6abe4_237_1.png)

图 9.7 价值函数的参数在一次样本运行中的变化，以及学习到的模型的预测误差。

## 9.5 总结

在本章中，我们以 Crazyflie 为重点，实现了 SOL 学习算法，以学习四旋翼飞行器的底层控制，使其能够飞行并保持在目标位置点的悬停状态。为了提高学习的运行时间性能，我们实现了结合 RLS 算法的 SOL，该算法更适合在线应用。仿真结果展示了快速高效的学习过程，其中初始模型通过随机预运行获得，然后在闭环形式的不同运行中得到改进。基于飞行数据和运行时间结果，该方法可用于四旋翼飞行器的自动化控制。在未来的工作中，我们将利用所得结果以及 SOL 的跟踪扩展，结合更高层次的方法，以在动力学未知的情况下实现更复杂的目标。

## 参考文献

Mahyar Abdolhosseini, Youmin Zhang, and Camille Alain Rabbath. An efficient model predictive control scheme for an unmanned quadrotor helicopter. *Journal of Intelligent and Robotic Systems*, 70(1–4):27–38, 2013.

Sormil Bansal, Anayo K. Akametalu, Frank J. Jiang, Forrest Laine, and Claire J. Tomlin. Learning quadrotor dynamics using neural network for flight control. In *Proceedings of the IEEE Conference on Decision and Control*, pages 4653–4660. IEEE, 2016.

Philip Becker-Ehmck, Maximilian Karl, Jan Peters, and Patrick van der Smagt. Learning to fly via deep model-based reinforcement learning. *arXiv preprint arXiv:2003.08876*, 2020.

Shubhendu Bhasin, Rushikesh Kamalapurkar, Marcus Johnson, Kyriakos G. Vamvoudakis, Frank L. Lewis, and Warren E. Dixon. A novel actor–critic–identifier architecture for approximate optimal control of uncertain nonlinear systems. *Automatica*, 49(1):82–92, 2013.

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

### 10.1 概述

我们分三节介绍工具箱的细节。工具箱的总体视图如图10.1所示，包括所开发工具的这三个部分。根据图10.1，目标和过程在左侧给出，提供了定义问题所需的元素。在中间，我们展示了工具箱的核心，包括用于处理通过与系统交互进行模型学习和控制的类。在右侧，显示了输出类。如图所示，圆形块按不同颜色分类，每种颜色代表一个Python类。在接下来的章节中，我们将详细回顾这些类中可用的方法。此外，通过一个示例，我们介绍了每个块所需的定义和初始化。

### 10.2 用户输入

在本节中，我们介绍定义学习问题所需的类，包括过程和控制目标。

![](img/480ea1caf78525c9287e88962cb6abe4_243_0.png)

**图10.1** 展示了结构化在线学习工具箱的视图。每个彩色圆圈代表一个具有特定功能的类。

#### 10.2.1 过程

非线性系统以状态空间形式定义。该系统被视为一个黑箱过程，只能在特定时间步长输入控制输入并测量状态。模型和输入的维度以及定义域的范围都存储在此类中。图10.2说明了涉及的函数以及该类的输入和输出。

以下是该类可用的方法：

- `__init__()`：我们定义系统状态、输入和输出维度。此外，设置系统系数。仿真的定义域通过使用区间数组来选择。
- `dynamics()`：定义动力学，输入控制和状态，返回表示$\dot{x}$的$n$维数组。
- `integrate()`：我们设置积分器。因此，系统从上一个状态开始，按照给定的时间步长$h$进行积分。用户可以设置求解器及其设置，以获得足够的精度和性能。
- `read_sensor()`：一旦动力学被积分，此方法为之前定义的过程生成适当的状态测量值。此外，可以设置噪声测量以模拟现实测量。

![](img/480ea1caf78525c9287e88962cb6abe4_244_0.png)

**图10.2** 展示了Process类及其可用方法。初始状态、控制和时间步长作为输入给出。然后可以在每个时间间隔结束时测量状态。

- `in_domain()`：根据定义的定义域，此方法返回真值。否则，它报告超出定义域边界的维度。

#### 10.2.2 目标

将非线性系统定义为未知过程后，需要设定学习目标。根据问题表述，我们使用线性二次调节器成本来定义目标。如图10.3所示，使用以下方法：

- `__init__()`：使用Q和R矩阵以及系统维度进行初始化。
- `stage_cost()`。给定每个时间步的状态和控制，我们计算运行成本。

### 10.3 SOL

在本节中，介绍工具箱的核心部分，包括模型更新和控制计算过程。

![](img/480ea1caf78525c9287e88962cb6abe4_245_0.png)

**图10.3** 基于LQR成本定义的目标类。

#### 10.3.1 模型更新

如图10.4所示，涉及两个类用于更新模型。我们首先简要讨论模型更新的功能。然后，介绍`Database`和`Library`类。

- `__init__()`：我们使用系统维度和基函数列表初始化权重$W$。
- `update()`：我们使用系统辨识技术之一更新$W$。根据选择的学习算法，可能使用`Database`提供的样本历史或仅使用当前样本。
- `evaluate()`：使用$W$以及基函数和梯度的评估进行预测。基函数和梯度由`Library`提供，针对后面将解释的对$(x,u)$。

接下来，介绍`Database`和`Library`类。

#### 10.3.2 数据库

当选择最小二乘法或非线性动力学稀疏辨识作为模型学习器时，我们需要准备一批输入输出数据。数据集包括采样近似状态导数$\dot{x}$和基于$x$和$u$的基函数集$\Theta$的配对。我们使用`Database`类来生成和保存数据集，如图10.5所示。

![](img/480ea1caf78525c9287e88962cb6abe4_246_0.png)

**图10.4** 展示了模型更新过程的视图。`Database`和`Library`中的样本用作更新模型的输入。然后更新后的模型可用于进行预测。

![](img/480ea1caf78525c9287e88962cb6abe4_246_1.png)

**图10.5** 展示了`Database`类，给定系统的样本，生成并保存批量模式下更新模型所需的数据集。

此类包含以下方法：

- `__init__()`：我们根据用户设置的最大样本数初始化数据集。如果目录中已存在保存的数据，则会加载它们。
- `read()`：此方法切片并仅返回包含存储样本的数据集部分。

![](img/480ea1caf78525c9287e88962cb6abe4_247_0.png)

**图10.6** 使用系统的样本和用户选择的基函数集，所示的`Library`类构建基函数向量、梯度向量以及用于打印目的的相应标签。

- `add()`：向数据集`x_dot`和`db_Theta`各写入一列，对应于由$x, \dot{x}, u$给出的当前样本。如果发生溢出，则在数据集中重写最旧的样本。
- `DB_save()`：使用此方法，我们将数据集以"npy"格式保存到目录中，以便在需要时可以在下次运行中加载。

#### 10.3.3 库

我们使用此类处理涉及基函数及其偏导数的操作。这些包括构建基函数集以及评估这些基函数及其梯度，如图10.6所示。

- `__init__()`：初始化基函数和梯度列表。
- `_Phi()`：使用此方法，我们根据系统维度和为基函数选择的键，构建并评估$x$的基函数数组。
- `_pPhi()`：我们制作并评估对应于由`_Phi()`生成的基函数列表的梯度矩阵。
- `build_lbl()`：构建一个标签列表，对应于由`_Phi()`生成的基函数数组。这是为打印目的生成的，供后面将解释的`SimResults`使用。

#### 10.3.4 控制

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

在本章中，我们介绍了一个工具箱，它可以通过提供学习、分析和可视化工具，作为基于所提出的基于模型的强化学习（MBRL）技术进行开发的起点。首先，我们定义了系统和目标。其次，我们讨论了如何设置学习过程。第三，我们回顾了通过打印和可视化观察结果的可用选项。

## 参考文献

Milad Farsi and Jun Liu. Python toolbox for structured online learning-based (SOL) control. https://github.com/Miiilad/SOL-Python-toolbox, 2022. [Online; accessed 4-June-2022].

David Scherer, Paul Dubois, and Bruce Sherwood. VPython: 3D interactive scientific graphics for students. *Computing in Science & Engineering*, 2(5):56–62, 2000.

# 附录

### A.1 注记5.4的补充分析

考虑一个以原点为中心、半径为 $r$ 的球，记为 $D_r$。我们将证明，对于某个小的 $r$，方程 (5.13) 解的主导部分等价于方程 (5.19)。为此，我们首先考虑方程 (5.14) 中基函数及其偏导数的泰勒展开：

$$\Phi(x) = \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}, \quad \frac{\partial \Phi(x)}{\partial x} = \begin{bmatrix} 0 \\ \mathbf{I} \\ \Gamma_1 + O(x) \end{bmatrix}, \tag{A.1}$$

其中 $O(x^\alpha)$ 表示高阶项 $x_1^{\alpha_1} x_2^{\alpha_2} \dots x_n^{\alpha_n}$，其中 $\alpha = \sum_{i=1}^n \alpha_i$，且 $\alpha_i$ 为非负整数。应注意的是，根据注记5.1，受控非线性基函数的展开不包含任何常数项。此外，$\bar{Q}$ 和 $P$ 是结构化矩阵，包含适当维度的矩形块，如下所示：

$$\bar{Q} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & Q & 0 \\ 0 & 0 & 0 \end{bmatrix}, \quad P = \begin{bmatrix} P_1 & P_2 & P_3 \\ P_2^T & P_4 & P_5 \\ P_3^T & P_5^T & P_6 \end{bmatrix}.$$

将 $\bar{Q}, P$ 代入方程 (5.13)，很容易研究得出，从初始条件 $P(0) = 0$ 开始，$\dot{P}_1$、$\dot{P}_2$ 和 $\dot{P}_3$ 方程中的任何项都将依赖于 $P_1$、$P_2$ 或 $P_3$，如下所示：

$$\dot{P}_1 = -P_2 K_1 K_1^T P_2^T - P_3 \Gamma_1 K_1 K_1^T P_2^T - P_2 K_1 K_1^T P_3^T - P_3 \Gamma_1 K_1 K_1^T P_3^T,$$

$$\dot{P}_2 = P_3 W_2 + P_3 \Gamma_1 W_2 - P_2 K_1 K_1^T P_4 - P_3 \Gamma_1 K_1 K_1^T P_4 - P_2 K_1 K_1^T P_5^T - P_3 \Gamma_1 K_1 K_1^T P_5^T,$$

$$\dot{P}_3 = P_2 W_3 + P_3 \Gamma_1 W_3 - P_2 K_1 K_1^T P_5 - P_3 \Gamma_1 K_1 K_1^T P_5 - P_2 K_1 K_1^T P_6 - P_3 \Gamma_1 K_1 K_1^T P_6,$$

其中 $K_1 = W_{J1} + W_{J2}x + W_{J3}\Gamma_1x$。因此，解 $P_1$、$P_2$ 和 $P_3$ 将始终为零，矩阵 $P$ 只会在块 $\begin{bmatrix} P_4 & P_5 \\ P_5^T & P_6 \end{bmatrix}$ 上增长。因此，为简洁起见，只要此简化不会引起歧义，我们将仅针对此块进行计算。现在，让我们退一步，从以下开始：

$$\Phi(x)^T \dot{P} \Phi(x) = \Phi(x)^T \bar{Q} \Phi(x) + \Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} W \Phi(x) + \Phi(x)^T W^T \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x) - \Phi(x)^T P \Phi_x W_j \Phi(x) r_j^{-1} \Phi(x)^T W_j^T \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x) - \gamma \Phi(x)^T P \Phi(x), \quad (A.2)$$

如方程 (5.12) 所示。对于 $P_4$、$P_5$ 和 $P_6$ 的非零块及其对应的基函数，左侧可以重写如下：

$$\begin{bmatrix} 1 \\ x \\ \Gamma_1x + O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & \dot{P}_4 & \dot{P}_5 \\ 0 & \dot{P}_5^T & \dot{P}_6 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1x + O(x^2) \end{bmatrix} = \begin{bmatrix} 1 \\ x \\ O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & \dot{P}_4 + \Gamma_1^T \dot{P}_5^T + \dot{P}_5 \Gamma_1 + \Gamma_1^T \dot{P}_6 \Gamma_1 & \dot{P}_5 + \Gamma_1^T \dot{P}_6 \\ 0 & \dot{P}_5^T + \dot{P}_6 \Gamma_1 & \dot{P}_6 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ O(x^2) \end{bmatrix}, \quad (A.3)$$

其中我们将基函数第三项中的线性项移到了第二项。在下一步中，我们将考虑在整个矩阵微分方程中进行以下变量替换：

$$Z_1 = P_4 + \Gamma_1^T P_5^T + P_5 \Gamma_1 + \Gamma_1^T P_6 \Gamma_1,$$
$$Z_2 = P_5 + \Gamma_1^T P_6,$$
$$Z_3 = P_6. \quad (A.4)$$

因此，我们对右侧 (A.2) 中的所有项应用相同的基函数修改。此修改不会影响第一项，因为 $\bar{Q}$ 除了在对应于第二个基函数的块中为零外，其他地方均为零，而该块保持不变。然后，右侧的第二项变为$\Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} W \Phi(x)$

$$
= \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & P_4 & P_5 \\ 0 & P_5^T & P_6 \end{bmatrix} \begin{bmatrix} 0 \\ \mathbf{I} \\ \Gamma_1 + O(x) \end{bmatrix} \begin{bmatrix} 0 & W_2 & W_3 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}
$$

$$
= \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & \Upsilon_1 & \Upsilon_2 \\ 0 & \Upsilon_3 & \Upsilon_4 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}
$$

$$
= \begin{bmatrix} 1 \\ x \\ O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & \bar{\Upsilon}_1 & \bar{\Upsilon}_2 \\ 0 & \bar{\Upsilon}_3 & \bar{\Upsilon}_4 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ O(x^2) \end{bmatrix}, \tag{A.5}
$$

其中

$$
\begin{aligned}
\Upsilon_1 &= P_4 W_2 + P_5 \Gamma_1 W_2 + P_5 O(x) W_2, \\
\Upsilon_2 &= P_4 W_3 + P_5 \Gamma_1 W_3 + P_5 O(x) W_3, \\
\Upsilon_3 &= P_5^T W_2 + P_6 \Gamma_1 W_2 + P_6 O(x) W_2, \\
\Upsilon_4 &= P_5^T W_3 + P_6 \Gamma_1 W_3 + P_6 O(x) W_3, \\
\bar{\Upsilon}_1 &= Z_1 (W_2 + W_3 \Gamma_1) + Z_2 O(x) (W_2 + W_3 \Gamma_1), \\
\bar{\Upsilon}_2 &= Z_1 W_3 + Z_2 O(x) W_3, \\
\bar{\Upsilon}_3 &= Z_2^T (W_2 + W_3 \Gamma_1) + Z_3 O(x) (W_2 + W_3 \Gamma_1), \\
\bar{\Upsilon}_4 &= Z_2^T W_3 + Z_3 O(x) W_3,
\end{aligned}
$$

并且我们使用了 (A.4) 来得到

$$
\begin{aligned}
&P_4 W_2 + P_5 \Gamma_1 W_2 + P_4 W_3 \Gamma_1 + P_5 \Gamma_1 W_3 \Gamma_1 \\
&\quad + \Gamma_1^T P_5^T W_2 + \Gamma_1^T P_6 \Gamma_1 W_2 + \Gamma_1^T P_5^T W_3 \Gamma_1 + \Gamma_1^T P_6 \Gamma_1 W_3 \Gamma_1 \\
&= (P_4 + \Gamma_1^T P_5^T + P_5 \Gamma_1 + \Gamma_1^T P_6 \Gamma_1) (W_2 + W_3 \Gamma_1) \\
&= Z_1 (W_2 + W_3 \Gamma_1), \\
&P_5 O(x) W_2 + P_6 O(x) W_3 \Gamma_1 + \Gamma_1^T P_6 O(x) W_2 + \Gamma_1^T P_6 O(x) W_3 \Gamma_1 \\
&= Z_2 O(x) (W_2 + W_3 \Gamma_1), \\
&P_4 W_3 + P_5 \Gamma_1 W_3 + P_5 O(x) W_3 + \Gamma_1^T P_5^T W_3 \\
&\quad + \Gamma_1^T P_6 \Gamma_1 W_3 + \Gamma_1^T P_6 O(x) W_3 \\
&= (P_4 + P_5\Gamma_1 + \Gamma_1^T P_5^T)W_3 + (P_5 + \Gamma_1^T P_6)O(x)W_3 + \Gamma_1^T P_6 \Gamma_1 W_3 \\
&= (Z_1 - \Gamma_1^T Z_3 \Gamma_1)W_3 + Z_2 O(x)W_3 + \Gamma_1^T Z_3 \Gamma_1 W_3 \\
&= Z_1 W_3 + Z_2 O(x)W_3, \\
&P_5^T W_2 + P_6 \Gamma_1 W_2 + P_6 O(x)W_2 + P_5^T W_3 \Gamma_1 + P_6 \Gamma_1 W_3 \Gamma_1 + P_6 O(x)W_3 \Gamma_1 \\
&= (P_5^T + P_6 \Gamma_1)(W_2 + W_3 \Gamma_1) + P_6 O(x)(W_2 + W_3 \Gamma_1) \\
&= Z_2^T (W_2 + W_3 \Gamma_1) + Z_3 O(x)(W_2 + W_3 \Gamma_1), \\
&P_5^T W_3 + P_6 \Gamma_1 W_3 + P_6 O(x)W_3 \\
&= Z_2^T W_3 + Z_3 O(x)W_3.
\end{aligned}
$$

此外，对于 (A.2) 右侧的最后一项，以下等式成立：

$$
\begin{aligned}
&\Phi(x)^T P \frac{\partial \Phi(x)}{\partial x} \sum_{j=1}^m (W_j \Phi(x) r_j^{-1} \Phi(x)^T W_j^T) \frac{\partial \Phi(x)^T}{\partial x} P \Phi(x) \\
&= \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & P_4 & P_5 \\ 0 & P_5^T & P_6 \end{bmatrix} \begin{bmatrix} 0 \\ \mathbf{I} \\ \Gamma_1 + O(x) \end{bmatrix} \\
&\quad \times \sum_{j=1}^m \left( \begin{bmatrix} W_{j1} & W_{j2} & W_{j3} \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix} r_j^{-1} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T \begin{bmatrix} W_{j1} \\ W_{j2} \\ W_{j3} \end{bmatrix} \right) \\
&\quad \times \begin{bmatrix} 0 \\ \mathbf{I} \\ \Gamma_1 + O(x) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & P_4 & P_5 \\ 0 & P_5^T & P_6 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix} \\
&= \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & P_4 & P_5 \\ 0 & P_5^T & P_6 \end{bmatrix} \begin{bmatrix} 0 \\ \mathbf{I} \\ \Gamma_1 + O(x) \end{bmatrix} \Omega_2 \\
&\quad \times \begin{bmatrix} 0 \\ \mathbf{I} \\ \Gamma_1 + O(x) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & P_4 & P_5 \\ 0 & P_5^T & P_6 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix} \\
&= \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T \left( \begin{bmatrix} 0 \\ P_4 + P_5 \Gamma_1 \\ P_5^T + P_6 \Gamma_1 \end{bmatrix} + \begin{bmatrix} 0 \\ P_5 O(x) \\ P_6 O(x) \end{bmatrix} \right) \Omega_2 \\
&\quad \times \left( \begin{bmatrix} 0 \\ P_4 + P_5 \Gamma_1 \\ P_5^T + P_6 \Gamma_1 \end{bmatrix} + \begin{bmatrix} 0 \\ P_5 O(x) \\ P_6 O(x) \end{bmatrix} \right)^T \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix} \\
&= \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & \Omega_3 & \Omega_4 \\ 0 & \Omega_4^T & \Omega_5 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix} + \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & \Omega_6 & \Omega_7 \\ 0 & \Omega_7^T & \Omega_8 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix} \\
&= \begin{bmatrix} 1 \\ x \\ O(x^2) \end{bmatrix}^T \begin{bmatrix} 0 & 0 & 0 \\ 0 & \bar{\Omega}_3 & \bar{\Omega}_4 \\ 0 & \bar{\Omega}_4^T & \bar{\Omega}_5 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ O(x^2) \end{bmatrix} + \begin{bmatrix} 1 \\ x \\ O(x^2) \end{bmatrix}^T \times \begin{bmatrix} 0 & 0 & 0 \\ 0 & \bar{\Omega}_6 & \bar{\Omega}_7 \\ 0 & \bar{\Omega}_7^T & \bar{\Omega}_8 \end{bmatrix} \begin{bmatrix} 1 \\ x \\ O(x^2) \end{bmatrix}, \quad \text{(A.6)}
\end{aligned}
$$

其中 $\Omega_2$ 到 $\Omega_8$ 的定义如下：

$$
\Omega_2 = \sum_{j=1}^m r_j^{-1} \begin{bmatrix} W_{j1} & W_{j2} & W_{j3} \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x \end{bmatrix}^T \begin{bmatrix} W_{j1} \\ W_{j2} \\ W_{j3} \end{bmatrix}^T
$$

$$
= \sum_{j=1}^m r_j^{-1} \begin{bmatrix} W_{j1} & W_{j2} & W_{j3} \end{bmatrix} \begin{bmatrix} 1 & x^T & x^T \Gamma_1^T \\ x & xx^T & xx^T \Gamma_1^T \\ \Gamma_1 x & \Gamma_1 xx^T & \Gamma_1 xx^T \Gamma_1^T \end{bmatrix} \begin{bmatrix} W_{j1} \\ W_{j2} \\ W_{j3} \end{bmatrix}^T
$$

$$
= \sum_{j=1}^m \left( W_{j1} W_{j1}^T + W_{j2} x W_{j1}^T + W_{j3} \Gamma_1 x W_{j1}^T + W_{j1} x^T W_{j2}^T + W_{j2} xx^T W_{j2}^T + W_{j3} \Gamma_1 xx^T W_{j2}^T + W_{j1} x^T \Gamma_1^T W_{j3}^T + W_{j2} xx^T \Gamma_1^T W_{j3}^T + W_{j3} \Gamma_1 xx^T \Gamma_1^T W_{j3}^T \right) r_j^{-1},
$$

$$
\Omega_3 = (P_4 + P_5 \Gamma_1) \Omega_2 (P_4 + \Gamma_1^T P_5^T),
$$

$$
\Omega_4 = (P_4 + P_5 \Gamma_1) \Omega_2 (P_5 + \Gamma_1^T P_6),
$$

$$
\Omega_5 = (P_5^T + P_6 \Gamma_1) \Omega_2 (P_5 + \Gamma_1^T P_6),
$$

$$
\Omega_6 = (P_4 + P_5 \Gamma_1) \Omega_2 O(x) P_5^T + P_5 O(x) \Omega_2 (P_4 + \Gamma_1^T P_5^T) + P_5 O(x^2) P_5^T,
$$

$$
\Omega_7 = (P_4 + P_5 \Gamma_1) \Omega_2 O(x) P_6 + P_5 O(x) \Omega_2 (P_5 + \Gamma_1^T P_6) + P_5 O(x^2) P_6,
$$

$$
\Omega_8 = (P_5^T + P_6 \Gamma_1) \Omega_2 O(x) P_6 + P_6 O(x) \Omega_2 (P_5 + \Gamma_1^T P_6) + P_6 O(x^2) P_6.
$$

220 | 附录

此外，$\tilde{\Omega}_3$ 到 $\tilde{\Omega}_8$ 是修改基底后的类似分块，它们也可以用 (A.4) 中定义的新变量重写如下：

$$
\begin{aligned}
\tilde{\Omega}_3 &= (P_4 + \Gamma_1^T P_5^T + P_5 \Gamma_1 + \Gamma_1^T P_6 \Gamma_1) \Omega_2 \\
&\quad (P_4 + \Gamma_1^T P_5^T + P_5 \Gamma_1 + \Gamma_1^T P_6 \Gamma_1)^T \\
&= Z_1 W_{j_1} W_{j_1}^T Z_1^T,
\end{aligned}
$$

$$
\begin{aligned}
\tilde{\Omega}_4 &= (P_4^T + P_5 \Gamma_1 + \Gamma_1^T P_5^T + \Gamma_1^T P_6 \Gamma_1) \Omega_2 (P_5 + \Gamma_1^T P_6) \\
&= Z_1 W_{j_1} W_{j_1}^T Z_2,
\end{aligned}
$$

$$
\tilde{\Omega}_5 = \Omega_5 = Z_2^T W_{j_1} W_{j_1}^T Z_2,
$$

$$
\begin{aligned}
\tilde{\Omega}_6 &= \Omega_6 + \Gamma_1^T \Omega_7^T + \Omega_7 \Gamma_1 + \Gamma_1^T \Omega_8 \Gamma_1 \\
&= (P_4 + P_5 \Gamma_1 + \Gamma_1^T P_5^T + \Gamma_1^T P_6 \Gamma_1) \Omega_2 O(x) P_5^T \\
&\quad + (P_5 + \Gamma_1^T P_6) O(x) \Omega_2 (P_4 + \Gamma_1^T P_5^T) \\
&\quad + (P_4 + P_5 \Gamma_1 + \Gamma_1^T P_5^T + \Gamma_1^T P_6 \Gamma_1) \Omega_2 O(x) P_6 \Gamma_1 \\
&\quad + (P_5 + \Gamma_1^T P_6) O(x) \Omega_2 (P_5 + \Gamma_1^T P_6) \Gamma_1 \\
&\quad + (P_5 + \Gamma_1^T P_6) O(x^2) P_5^T + (P_5 + \Gamma_1^T P_6) O(x^2) P_6 \Gamma_1 \\
&= (P_4 + P_5 \Gamma_1 + \Gamma_1^T P_5^T + \Gamma_1^T P_6 \Gamma_1) \Omega_2 O(x) (P_5^T + P_6 \Gamma_1) \\
&\quad + (P_5 + \Gamma_1^T P_6) O(x) \Omega_2 (P_4 + \Gamma_1^T P_5^T + P_5 \Gamma_1 + \Gamma_1^T P_6 \Gamma_1) \\
&\quad + (P_5 + \Gamma_1^T P_6) O(x^2) (P_5^T + P_6 \Gamma_1) \\
&= Z_1 \Omega_2 O(x) Z_2^T + Z_2 O(x) \Omega_2 Z_1^T + Z_2 O(x^2) Z_2^T,
\end{aligned}
$$

$$
\begin{aligned}
\tilde{\Omega}_7 &= \Omega_7 + \Gamma_1^T \Omega_8 = Z_1 \Omega_2 O(x) Z_3 + Z_2 O(x) \Omega_2 Z_2 \\
&\quad + Z_2 O(x^2) Z_3,
\end{aligned}
$$

$$
\tilde{\Omega}_8 = \Omega_8 = Z_2^T \Omega_2 O(x) Z_3 + Z_3 O(x) \Omega_2 Z_2 + Z_3 O(x^2) Z_3,
$$

其中我们还使用了当 $x \to 0$ 时，常数项将在 $\Omega_2$ 中占主导地位的事实。因此，我们得到 $\Omega_2 \to \sum_{j=1}^m r_j^{-1} W_{j_1} W_{j_1}^T$。

通过将 (A.3)、(A.5) 和 (A.6) 代入 (A.2)，可以得到

$$
\begin{aligned}
\dot{Z}_1 &= Q + Z_1 (W_2 + W_3 \Gamma_1) + (W_2^T + \Gamma_1^T W_3^T) Z_1^T \\
&\quad - Z_1 \left( \sum_{j=1}^m W_{j_1} r_j^{-1} W_{j_1}^T \right) Z_1^T + Z_2 O(x) (W_2 + W_3 \Gamma_1) \\
&\quad - \gamma Z_1 + (W_2 + W_3 \Gamma_1)^T O(x) Z_2^T - Z_1 \Omega_2 O(x) Z_2^T \\
&\quad - Z_2 O(x) \Omega_2 Z_1^T - Z_2 O(x^2) Z_2^T \\
&= Q + Z_1 \left( W_2 + W_3 \Gamma_1 - \frac{\gamma}{2} I \right) + \left( W_2^T + \Gamma_1^T W_3^T - \frac{\gamma}{2} I \right) Z_1^T \\
&\quad - Z_1 \left( \sum_{j=1}^m W_{j_1} r_j^{-1} W_{j_1}^T \right) Z_1^T + O(x).
\end{aligned}
$$

## A.1 注记 5.4 的补充分析

$\dot{Z}_2 = Z_1 W_3 + (W_2 + W_3 \Gamma_1)^T Z_2 - Z_1 \left( \sum_{j=1}^m W_{j1} r_j^{-1} W_{j1}^T \right) Z_2 - \gamma Z_2 + Z_2 O(x) W_3 + (W_2 + W_3 \Gamma_1)^T O(x) Z_3^T - Z_1 \Omega_2 O(x) Z_3 - Z_2 O(x) \Omega_2 Z_2 - Z_2 O(x^2) Z_3, \quad \text{(A.8)}$

$\dot{Z}_3 = Z_2^T W_3 + W_3^T Z_2 - Z_2 \left( \sum_{j=1}^m W_{j1} r_j^{-1} W_{j1}^T \right) Z_2 - \gamma Z_3 + Z_3 O(x) W_3 + W_3^T O(x) Z_3^T - Z_2^T \Omega_2 O(x) Z_3 - Z_3 O(x) \Omega_2 Z_2 - Z_3 O(x^2) Z_3. \quad \text{(A.9)}$

此外，对于最优控制，(5.11) 具有以下形式：

$u_j^* = - \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T r_j^{-1} \begin{bmatrix} 0 & 0 & 0 \\ 0 & P_4 & P_5 \\ 0 & P_5^T & P_6 \end{bmatrix} \begin{bmatrix} 0 \\ \mathbf{I} \\ \Gamma_1 + O(x) \end{bmatrix} \begin{bmatrix} W_{j1} & W_{j2} & W_{j3} \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}$

$= - \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}^T r_j^{-1} \begin{bmatrix} 0 \\ P_4 + P_5 \Gamma_1 \\ P_5^T + P_6 \Gamma_1 \end{bmatrix} \begin{bmatrix} W_{j1} & W_{j2} & W_{j3} \end{bmatrix} \begin{bmatrix} 1 \\ x \\ \Gamma_1 x + O(x^2) \end{bmatrix}$

$= -r_j^{-1} x^T (P_4 + P_5 \Gamma_1 + \Gamma_1^T P_5^T + \Gamma_1^T P_6 \Gamma_1) (W_{j1} + W_{j2} x + W_{j1} \Gamma_1 x)$

$= -r_j^{-1} x^T (P_4 + P_5 \Gamma_1 + \Gamma_1^T P_5^T + \Gamma_1^T P_6 \Gamma_1) W_{j1}$

$\quad -r_j^{-1} x^T (P_4 + P_5 \Gamma_1 + \Gamma_1^T P_5^T + \Gamma_1^T P_6 \Gamma_1) (W_{j2} x + W_{j1} \Gamma_1 x)$

$= -r_j^{-1} x^T Z_1 W_{j1} + O(x^2)$,

其中，当 $x \in \bar{D}_r$ 且 $r$ 足够小时，线性项将占主导地位。因此，控制规则将采取 (5.18) 的形式。

相应地，在 (A.7) 到 (A.8) 的解中，只有 $Z_1(t)$ 参与控制。因此，为保证闭环系统的稳定性，$Z_1(t)$ 在 $t \to \infty$ 时应是稳定的。事实上，通过观察 (A.7)，不难验证它是线性化系统 (5.15) 的一个微分 Riccati 方程，并带有一个在 $x \to 0$ 时消失的附加项。因此，我们可以使用引理 5.2 的一个变体来得出结论：只要 $Q + O(x) > 0$，(A.7) 的积分将导致一个稳定的控制器，这可以通过假设 $x \in \bar{D}_r$ 且 $r$ 足够小来保证。

此外，尽管 $Z_2(t)$ 和 $Z_3(t)$ 不出现在控制中，我们要求它们保持有界。(A.8) 和 (A.9) 可以改写如下：

$\dot{Z}_2 = (A_{cl} - \gamma I)Z_2 + G_1(Z_1) + O(x)$,

$\dot{Z}_3 = (-\gamma I)Z_3 + G_2(Z_2) + O(x)$,

其中 $A_{cl} = W_2 + W_3\Gamma_1 - r_j^{-1}Z_1W_{j1}W_{j1}^T$，函数 $G_1(Z_1)$ 和 $G_2(Z_2)$ 可以被视为这些微分方程的输入。事实上，$A_{cl}$ 是 (5.15) 的闭环系统矩阵，因此是 Hurwitz 的。相应地，此外，考虑到 $\gamma > 0$，两个自治动力学系统都具有 Hurwitz 系统矩阵 $A_{cl} - \gamma I$ 和 $-\gamma I$，因此是渐近稳定的。这保证了对于有界解 $Z_1(t)$，$Z_2(t)$ 将保持有界。类似地，由 $Z_2(t)$ 的有界性可以得出 $Z_3(t)$ 的有界性。

### A.2 注记 5.5 的补充分析

假设闭环系统是渐近稳定的，我们有 $x \to 0$。此外，当 $\gamma \to 0$ 时，(A.7) 的右侧将收敛到 (5.19) 的右侧。通过引理 5.2 的一个变体，我们可以证明 $P(t)$ 将收敛到代数 Riccati 方程 (ARE) (5.16) 的解。

# 索引

**a**

- ACCPM-解析中心割平面法  xxvi, 132–133
- 动作  xiii, xxi, xxii, xxiv, xxvii, 1, 4–5, 8, 11, 30, 33, 48, 51, 77, 99, 103, 121, 130, 143, 147, 152, 157, 187–188, 205, 215
- 自适应控制  xxiv, 63
- 容许控制  12
- 近似  xx, 36, 41–43, 45, 51, 54, 65, 84–85, 87–88, 91, 95, 97, 106, 111, 113, 124–125, 130, 132–134, 165, 167–168, 172, 176–177, 194–195, 197
- ARE-代数 Riccati 方程  23–30, 40, 47, 82, 92, 98

**b**

- 基函数  41, 46, 81
- Bellman 方程  14

**c**

- Cartpole  96–97
- 比较  xxi, xxiii, xxiv, 29, 53, 57, 61, 64–74, 98–99, 134, 138, 140, 142–143, 148, 175, 177
- 连续时间  xxv, 33, 48, 77–78, 80, 82, 84, 86, 88, 90, 92, 94, 96, 98, 110, 118
- 控制器  xiv, xvii, xx, xxi, xxiv, xxv, 1, 16–18, 23–26, 28, 30, 34–37, 41, 46–47, 82–83, 86–88, 94, 99, 103–104, 108, 111, 113, 115, 117, 130, 134–135, 138, 142, 148–150, 161–162, 164–167, 169–174, 176–181, 187–189, 195–196, 198, 211, 221
- 控制更新  84, 191
- 收敛性  xxv, 26, 30, 36–37, 39, 41, 59, 61, 65–67, 82, 87, 92, 98–99, 104, 108, 111, 133–134, 136, 148–149, 167, 178, 195
- 凸  122, 130, 132–133, 143, 153, 157
- 代价函数  xvii, xviii, 11–12, 25, 47, 154

**d**

- 离散时间  xxv, xxvi, 143, 172
- 扰动  xvii, xxvii, 2, 7, 132–133, 148, 166, 174
- DP-动态规划  xviii, xxiv, xx, xxii, xxiv, 12–13, 15, 17, 33, 35, 99, 172
- DRE-微分 Riccati 方程  xxiii, xxiv, 18, 20–21, 23, 26–28, 30, 82, 108

**e**

- 环境  xxii, 86, 148–149, 151, 165, 187, 189, 191, 213–214
- 实验  112, 162, 187–188
- 探索  xxv, 41, 84, 86, 99, 194

**f**

- 反馈  xiii, xiv, xvii, xviii, xx, xxi, xxiii, xxiv, 1, 16–18, 21, 24, 26, 28, 30, 48, 77–78, 82–83, 87, 93, 98–99, 105, 107, 109–111, 125, 130, 133–135, 138, 147, 149, 155, 157, 159, 161, 163, 166–167, 182, 188, 192, 195, 210
- 滤波器  60, 166
- FPRE-前向传播 Riccati 方程  xxiii, 81–83
- 函数近似  41, 43, 45

**g**

- GD-梯度下降  xxi, 59–60, 62, 65–71, 74, 209
- GUAS-全局一致渐近稳定  4–5, 8–9, 17, 34, 37–38
- GUES-全局一致指数稳定  4, 6–9, 28, 30, 82

**h**

- Hamiltonian  16, 18, 26, 78–79, 106–107, 155–156, 158, 161, 163, 192–193
- HJB-Hamilton Jacobi Bellman  xiii, xviii, xxi, xxiii, xxv, xxvii, 14–16, 18–19, 21, 23–24, 30, 33–37, 39, 47, 78, 106, 109, 157, 159, 161, 192

**i**

- 实现  xxii, xxiii, xxiv, 85–86, 103–104, 113, 121, 133, 138, 147–148, 165–166, 188–189, 194, 196

**k**

- KDE-核密度估计  69, 71

**l**

- 线性化  81
- 线性系统  xvii, xviii, 1–4, 6, 8, 10, 77–78, 80–84, 86, 88, 90, 92–93, 96, 98, 108–109, 149, 194, 206–207
- LMS-最小均方  60
- Lorenz 系统  64, 65, 68, 88, 90, 114, 117
- LQR-线性二次调节器  xiii, xiv, xvii, xxi, xxiii, 18–21, 23–30, 34, 39–40, 46, 80–83, 92, 98–99, 108–110, 138, 140, 207–208
- LS-最小二乘  xxi, 56–57, 59–62, 65–73, 84–85, 142, 189–191, 193–199, 201, 208–209
- LTI-线性时不变  xiv, 18, 22–23, 28, 30, 39, 46
- Lyapunov  xiv, xviii, xvii, xxi, xxvi, 1, 3–6, 8–10, 16, 27–30, 35–36, 38, 40, 46–47, 122, 130–134, 138, 143, 155

**m**

- 机器学习  55, 201
- MBRL-基于模型的强化学习  xx, xxii, xxvii, 51, 77, 99, 103, 111, 187–188, 191, 196, 205, 214–215
- MDP-马尔可夫决策过程  xxii, 33, 35
- 测量  41, 46, 48, 52, 54, 55, 84, 111–113, 118, 125, 129, 164–165, 193, 197, 206
- MIQP-混合整数二次规划  xxi, xxvi, 130, 132–134, 138
- 模型更新  55, 63, 65, 85, 194, 208–209
- MPC-模型预测控制  xxiii, xxiv, xxvi, 188
- MPP-最大功率点  147–150, 154, 156–157, 160–167, 169, 173–175, 178, 182
- MPPT-最大功率点跟踪  147–148, 154, 156, 161, 163–165, 169, 172, 178

**n**

- NN-神经网络  xxvi, 53–54, 130, 138, 140, 188
- 噪声  xviii, 41, 113, 125, 148, 166
- 非线性系统  xvii, 1–4, 6, 8, 10, 77–78, 80, 82–84, 86, 88, 90, 92, 96, 98, 149, 194, 206–207

**o**

- 观测  51–53, 122, 164
- ODE-常微分方程  3, 21, 84, 211
- 在线学习  xiv, 77–78, 80, 82, 84, 86, 88, 90, 92, 96, 98, 103–110, 112, 114–116, 118, 121, 190–191, 193, 195, 206
- 最优控制  xiv, xvii, xviii, xx, xxiii, 11–12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 33, 35–36, 77, 79, 94, 108, 111, 149–150, 154–155, 157, 159, 161–164, 172, 173
- 最优性  xxiv, xxi, xxiv, xxvi, 12–16, 18, 24, 33, 81, 83, 108, 149, 154, 159, 161–162, 182

**p**

- 参数化  125, 189
- PDE-偏微分方程  47
- 摆  62, 88–90, 95, 112–116, 134–135, 138, 142–143, 205
- PE-持续激励  xxv, 60–61
- PI-策略迭代  xxiv, xxi, xxv, xxvii, 35–37, 39–41, 43, 45, 47, 83, 150, 162, 171–173
- 策略  xviii, xiv, xxiv, xxv, xxvii, 35–37, 39–43, 45–47, 83, 98–99, 188
- 正定  4, 8, 21–22, 28, 38–40
- 半正定  21–22, 26, 77, 105, 122, 191
- PV-光伏  xxi, xxvii, 147–152, 154–165, 167, 170–181, 212–213
- PWA-分段仿射  xxvi, 130, 132, 134–136, 138, 140, 143, 178
- PWM-脉宽调制  153, 167, 171, 172, 177, 190–191, 200

**q**

- Q-learning  xxiv
- 四旋翼  xxi, xxvii, 62, 187–196, 198, 200–201

**r**

- 径向无界  17, 38–39
- 调节器  xiii, xvii, 18–19, 21, 23, 25, 27–29, 39, 46, 80–81, 108, 138, 207
- RL-强化学习  xiii, xiv, xxiv, xx, xxi, xxii, xxiii, xxiv, xxvii, 33–34, 36, 38, 40, 42, 44, 46–48, 51–52, 55, 57, 62, 65–71, 74, 77–78, 83–85, 98–99, 103, 111, 142, 150, 152–154, 157–159, 162–164, 171, 187–191, 193–199, 201, 205, 209, 214
- RLS-递归最小二乘  xxi, 57–59, 62, 65–71, 74, 84–85, 142, 189–191, 193–199, 201, 209

*基于模型的强化学习：从数据到连续动作（基于 Python 的工具箱），第一版。Milad Farsi 和 Jun Liu。*
*© 2023 电气与电子工程师学会。由 John Wiley & Sons, Inc. 于 2023 年出版。*

## IEEE控制系统理论与应用系列丛书

**丛书编辑：** Maria Domenica Di Benedetto，意大利拉奎拉大学

本系列丛书出版专著、编辑文集和教科书，面向控制领域的科学家和工程师，以及从事应用数学各领域（如优化、博弈论和运筹学）工作的人员。

1.  *自主道路车辆路径规划与跟踪控制*
    Levent Güvenç, Bilin Aksun-Güvenç, Sheng Zhu, Sükrü Yaren Gelbal

2.  *移动机器人应用的嵌入式控制*
    Leena Vachhani, Pranjal Vyas, and Arunkumar G. K.

3.  *电力系统中优化与控制的融合：分布式频率控制中的物理与网络限制及更多*
    Feng Liu, Zhaojian Wang, Changhong Zhao, and Peng Yang

4.  *基于模型的强化学习：从数据到连续动作的Python工具箱*
    Milad Farsi and Jun Liu.

## WILEY最终用户许可协议

访问 www.wiley.com/go/eula 获取Wiley电子书最终用户许可协议。

# 索引

RMSE-均方根误差 62, 64, 67–68

ROA-吸引域 130, 133–134, 138, 140, 143

鲁棒性 xx, xxvi, 30, 48, 87, 112, 149, 165, 175, 195

传感器 206–207

仿真 xx, xxi, xxii, xxv, 57, 62, 65, 71, 74, 86–91, 93, 97, 112–113, 115–116, 118, 134, 140, 149–150, 163, 167, 170–181, 189, 197–198, 201, 206, 211–214

Simulink 170, 172

SINDy-非线性动力学稀疏辨识 62, 65–73, 84–86, 88, 112, 194, 208–209

SMC-滑模控制 148–149, 169, 174–177

太阳能光伏 147–148, 150, 154, 162, 174, 178–181

SOL-结构化在线学习 xiv, xxi, 65, 77–78, 80, 82–86, 88, 90, 92–96, 98–99, 103–112, 114, 116, 118, 121, 138, 187, 189–191, 193–195, 201, 206–207, 209, 214

SOS-平方和 99, 138, 140

稳定性 xiv, xviii, xxi, xxiii, xxvi, 1, 3–10, 16–17, 24, 29–30, 35, 66, 81–83, 86, 98–99, 108, 111, 121–122, 124, 126, 128–134, 138, 140, 142–143, 148, 152, 154, 159, 182, 187, 191, 221

悬架系统 94, 98

同步 114

跟踪 xiv, xxiv, xx, xxi, xxvii, 103–118, 147, 149, 154, 156–157, 162, 169, 182, 189, 201

调参 86, 88, 187

UAS-一致渐近稳定 4–5, 8–9, 17, 34, 37–38

UES-一致指数稳定 4, 6–9, 28, 30, 82

不确定性 xxvi, 10, 48, 52, 87, 99, 118, 122–127, 129–135, 137–138, 142–143, 149, 195, 201

未知基 65, 67–68

未知系统 94

值函数 xiii, xviii, xiv, xxiv, xxv, 12–14, 20, 26, 39, 41, 78–79, 89, 118, 125, 138, 141, 157, 192, 200

车辆 62, 64, 71–74, 134, 138–143, 188

速度 91, 96, 113–116, 135–137, 139–141, 189–191, 198–199

VI-值迭代 xiv

Vpython 88, 113, 118, 197, 213–214