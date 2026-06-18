

计算智能研究 1198

伯恩哈德·艾德尔 编辑

## GPT 在计算材料科学与力学中的 Python 编程应用

从提示工程到实例详解解决方案

![](img/2c3862d08f86317d19b10d042ed1853d_0_0.png)

## 计算智能研究

第 1198 卷

**丛书主编**
雅努什·卡普日克，波兰科学院，华沙，波兰

**编委会**
马尔科·多里戈，布鲁塞尔自由大学，布鲁塞尔，比利时
安德里斯·恩格尔布雷赫特，斯泰伦博斯大学，斯泰伦博斯，南非
弗拉迪克·克雷诺维奇，德克萨斯大学埃尔帕索分校，埃尔帕索，德克萨斯州，美国
弗朗切斯卡·卡洛·莫拉比托，雷焦卡拉布里亚地中海大学，雷焦卡拉布里亚，意大利
罗曼·斯沃文斯基，波兹南理工大学，波兹南，波兰
王英旭，舒立克工程学院，卡尔加里，艾伯塔省，加拿大
金耀初，西湖大学，杭州，中国

“计算智能研究”（SCI）丛书旨在快速、高质量地出版计算智能各领域的新发展与新进展。其目标是涵盖计算智能的理论、应用与设计方法，这些内容融入工程、计算机科学、物理与生命科学等领域，以及其背后的方法论。丛书包含计算智能领域的专著、讲义和论文集，涵盖神经网络、连接主义系统、遗传算法、进化计算、人工智能、元胞自动机、自组织系统、软计算、模糊系统和混合智能系统等领域。对贡献者和读者都特别有价值的是其短暂的出版周期和全球发行，这使得研究成果能够广泛而迅速地传播。

被 SCOPUS、DBLP、WTI AG（瑞士）、zbMATH、SCImago 收录。

本丛书出版的所有书籍均提交 Web of Science 进行评审。

伯恩哈德·艾德尔
编辑

## GPT 在计算材料科学与力学中的 Python 编程应用

从提示工程到实例详解解决方案

![](img/2c3862d08f86317d19b10d042ed1853d_3_0.png)

编辑
伯恩哈德·艾德尔
弗莱贝格工业大学
弗莱贝格，德国

ISSN 1860-949X
ISSN 1860-9503（电子版）
计算智能研究
ISBN 978-3-031-85469-9
ISBN 978-3-031-85470-5（电子书）
https://doi.org/10.1007/978-3-031-85470-5

© 编辑（如适用）和作者，根据与 Springer Nature Switzerland AG 的独家许可协议，2025 年

本作品受版权保护。所有权利均由出版商独家许可，无论涉及材料的全部还是部分，特别是翻译、转载、插图重用、朗诵、广播、在微缩胶片或任何其他物理方式上复制，以及信息存储和检索、电子改编、计算机软件，或通过目前已知或未来开发的类似或不同方法进行传输的权利。
在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也并不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。
出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。无论是出版商还是作者或编辑，都不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本 Springer 印刷版由注册公司 Springer Nature Switzerland AG 出版
注册公司地址为：Gewerbestrasse 11, 6330 Cham, Switzerland

如果处置本产品，请回收纸张。

## 前言

在人工智能与人类能力之间的界限日益模糊的时代，GPT-4 等先进模型的出现证明了技术可能性的不断扩展。本书致力于探索人工智能（特别是 GPT-4 的能力）与计算材料科学和计算力学之间迷人的交叉点——这些领域对于塑造工程的未来至关重要。这里的重点不仅是揭示 GPT-4 在生成复杂 Python 编程任务方面的潜力，更是加深对现代工程问题中计算技术的理解和应用。

**释放 GPT-4 在计算科学中的潜力。** 本书的第一个目标是精选一系列来自计算材料科学和计算力学的有趣问题。这些问题经过精心挑选，因其与当前研究和工业应用的相关性，以及适合展示 GPT-4 在代码生成方面的高级能力。从预测材料在各种条件下的行为到模拟复杂的力学相互作用，这些问题如同画布，GPT-4 在其上描绘解决方案，不仅展示了准确性，还展示了解决问题的创造性。

**提示工程：有效提问背后的科学与艺术。** 有效利用 GPT-4 的核心在于“提示工程”——一种结构化和方法论的方法，用于构建查询，以从模型中引出最连贯和全面的答案。本书将重点放在这一艺术上，指导读者掌握构建清晰、精确并针对特定结果量身定制的提示的细微差别。通过掌握这项技能，工程师和研究人员可以充分利用 GPT-4 等 AI 工具，将模糊的想法转化为精确的算法操作和可靠的解决方案。

**严格的代码验证：确保 AI 生成输出的可靠性。** 对 AI 生成代码的信任需要严格的验证。本书解决了对健壮测试框架以验证 GPT-4 生成代码的关键需求。通过详细讲解测试策略和验证协议，读者将学习如何确保 AI 提供的解决方案不仅在理论上有效，而且在实际应用中也能完美运行。这部分不仅增强了 AI 作为工具的可靠性，也增强了用户的信心。

**为何本书不可或缺。** 对于学生、研究生工程师和经验丰富的研究人员来说，本书是一个重要的资源，展示了 AI 在其工作中的实际应用。它揭开了与迄今为止最复杂的 AI 模型之一交互过程的神秘面纱，使尖端技术变得易于理解和应用。对于教育工作者，本书提供了一个使用 AI 教授计算概念的蓝图，丰富了课程内容，并为学生做好准备，迎接 AI 成为解决问题无处不在的一部分的未来。

**激励下一代。** 通过将传统工程问题与现代 AI 技术相结合，本书不仅提升了当前的教育和专业格局，还旨在激励下一代工程师和开发者。它推动了人类智慧与人工智能结合所能实现的边界，为工程领域的创新和卓越树立了新的标准。

本书不仅仅是一本教科书或参考手册；它是通往工程未来的门户，一个赋予读者在技术前沿构建能力的工具。它鼓励他们探索、实验并在各自的领域中脱颖而出，掌握知识和工具，不仅将 AI 作为辅助，更将其作为计算科学中的变革性力量。

本书项目源于我于 2023 年夏季学期在弗莱贝格工业大学（TUBAF）计算材料科学（CMS）硕士课程中引入的一个模块，随后在 2024 年夏季学期继续进行。本卷的合著者是 TUBAF CMS 项目的学生，他们参与了该课程，并作为课程要求的一部分开发了各自的项目。

弗莱贝格，德国
2024 年 7 月

伯恩哈德·艾德尔

# 目录

计算材料科学主题

原子尺度单晶的生成 ........................ 3
Pradeep Periyasamy 与 Bernhard Eidel

惰性气体的分子动力学模拟 ........................ 33
Aagashram Neelakandan, Vishal Vijendra Badami 与 Bernhard Eidel

晶粒生长的相场建模 ........................ 55
Rahul Narkhede 与 Bernhard Eidel

使用元胞自动机建模腐蚀 ........................ 83
Mehdi Bakhshi Zadeh 与 Bernhard Eidel

具有任意圆形孔洞的矩形域上的非定常热传导 ........................ 109
Aagashram Neelakandan 与 Bernhard Eidel

基于深度学习的材料科学主题

基于显微组织图像的合金分类迁移学习 ........................ 125
Aditya Deshmukh 与 Bernhard Eidel

显微组织图像分割的迁移学习 ........................ 145
Rahul Narkhede 与 Bernhard Eidel

波与流体力学计算分析主题

弹性波传播 ........................ 181
Muhammad Saad Qureshi 与 Bernhard Eidel

电介质中的电磁波传播 ........................ 201
Tejas Viresh Anvekar 与 Bernhard Eidel

# 使用格子玻尔兹曼方法模拟障碍物绕流

Fenil Lathiya 与 Bernhard Eidel

# 结论

## 经验教训与建议

Bernhard Eidel, Rahul Narkhede 与 Aagashram Neelakandan

## 索引

# 贡献者

**Tejas Viresh Anvekar** M5, IMFD, TUBAF, Freiberg, Germany
**Vishal Vijendra Badami** M5, IMFD, TUBAF, Freiberg, Germany
**Mehdi Bakhshi Zadeh** M5, IMFD, TUBAF, Freiberg, Germany
**Aditya Deshmukh** M5, IMFD, TUBAF, Freiberg, Germany
**Bernhard Eidel** M5, IMFD, TUBAF, Freiberg, Germany
**Fenil Lathiya** M5, IMFD, TUBAF, Freiberg, Germany
**Rahul Narkhede** M5, IMFD, TUBAF, Freiberg, Germany
**Aagashram Neelakandan** M5, IMFD, TUBAF, Freiberg, Germany
**Pradeep Periyasamy** M5, IMFD, TUBAF, Freiberg, Germany
**Muhammad Saad Qureshi** M5, IMFD, TUBAF, Freiberg, Germany

# 缩略语

- AI: 人工智能
- ANN: 人工神经网络
- BC: 边界条件
- BCC: 体心立方
- BCE: 二元交叉熵
- BGK: Bhatnagar-Gross-Krook
- BVP: 边值问题
- CA: 元胞自动机
- CFD: 计算流体动力学
- CFL: Courant-Friedrichs-Lewy 条件
- CLAHE: 对比度受限自适应直方图均衡化
- CNN: 卷积神经网络
- CPU: 中央处理器
- CS: 坐标系
- D2Q9: 二维九方向
- DFT: 密度泛函理论
- DL: 深度学习
- erf: 误差函数
- FCC: 面心立方
- FD: 有限差分
- FDM: 有限差分法
- FDTD: 时域有限差分法
- FEM: 有限元法
- FSL: 菲克第二定律
- FTCS: 前向时间中心空间
- FVM: 有限体积法
- GIF: 图形交换格式
- GPT: 生成式预训练Transformer
- GPU: 图形处理器
- HCP: 六方密排
- HEA: 高熵合金
- **IC**: 初始条件
- **IDE**: 集成开发环境
- **IoU**: 交并比
- **IVP**: 初值问题
- **LBM**: 格子玻尔兹曼方法
- **LLM**: 大语言模型
- **MD**: 分子动力学
- **MLP**: 多层感知机
- **MSE**: 均方误差
- **NLP**: 自然语言处理
- **NN**: 神经网络
- **OpenCV**: 开源计算机视觉库
- **PDE**: 偏微分方程
- **PF**: 相场
- **PML**: 完美匹配层
- **RK**: 反应动力学
- **TE**: 横电波
- **TL**: 迁移学习
- **TM**: 横磁波
- **ZSL**: 零样本学习

# 原子尺度单晶的生成

Pradeep Periyasamy 与 Bernhard Eidel

**摘要** 本章研究了GPT-4在生成原子尺度上相对于欧几里得参考系具有任意取向的完美单晶（面心立方（FCC）、体心立方（BCC）和六方密排（HCP））结构的编码能力。此外，该代码还能将刃型位错和螺型位错插入FCC完美晶体中。生成的原子分辨率晶体可用于分子动力学（MD）或分子静力学（MS）模拟。对生成的代码进行了正确性检查和分析，以更深入地了解GPT-4的行为。此外，还通过在评估过程中对生成的代码提供修正，检验了GPT-4整合人类反馈的能力。

## 1 引言

当固体的原子以精确且一致的周期性排列时，它就被认为是晶体。这种组织是通过一种称为*晶格*的东西实现的，它可以分为两类：布拉维格子和非布拉维格子。

在布拉维格子中，格子中的所有点都是相同的，这意味着原子在整个晶体中均匀排列。另一方面，非布拉维格子具有不同的点，表明原子并非处处相同。因此，非布拉维格子被称为*带基矢的格子*。

图1a (a) 展示了晶体的整体结构，我们可以将其视为两者的组合：格子（点的有序排列）和基矢（这些点上原子的具体排列）。所以，简单来说：

**晶体结构 = 格子 + 基矢**

P. Periyasamy (✉) · B. Eidel
M³, IMFD, TUBAF, Freiberg, Germany
e-mail: Pradeep.Periyasamy@student.tu-freiberg.de

B. Eidel
e-mail: bernhard.eidel@imfd.tu-freiberg.de

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2025
B. Eidel (ed.), *GPT for Python-Coding in Computational Materials Science and Mechanics*, Studies in Computational Intelligence 1198,
https://doi.org/10.1007/978-3-031-85470-5_1

这个等式帮助我们理解构成晶体中原子排列方式的基本要素。

图1c–e描绘了在多种金属中观察到的常见晶胞排列。对于立方晶系，如FCC或BCC，晶格参数通常用‘a’表示，代表立方晶胞每条边上相邻格点之间的距离。在其他晶系中，如六方晶系，可能有多个晶格参数来定义不同晶体学轴向的尺寸。在图1c、d中，参数‘a’，以及在图1e中，参数‘a’和‘c’，都被称为晶格参数或晶格常数。

金属试样由多个以某种模式重复的晶胞组成。然而，试样的整体取向与其包含的单个晶体之间的对齐不一定一致。描述晶体相对于试样取向的一种有效方法是定义两个不同的坐标系（CS）：一个晶体坐标系和一个全局坐标系，如图1b所示。全局（试样）坐标系通常用于实验中，根据试样的几何形状描述其取向，而晶体学中的晶体坐标系则与晶格对齐。旋转矩阵**R**通过将向量从一个坐标系变换到另一个坐标系来促进这些坐标系之间的关联。通过将**R**应用于全局坐标系中的向量，可以将它们转换到晶体坐标系。

从全局到局部的向量旋转根据(1)进行，反之根据(2)进行

$$x' = Rx,$$ (1)
$$x = R^Tx',$$ (2)
其中 $x$ 和 $x'$ 分别是全局坐标系和晶体坐标系中的向量。

然而，具有高度有序重复原子模式的完美晶体不会发生塑性变形，因此相对而言不太有趣。相反，现实世界的材料主要受缺陷支配，这些缺陷可以分为不同的维度：零维（点）缺陷（如空位、间隙原子和置换原子）、一维（线）缺陷（如位错）、二维（面）缺陷（如晶界、界面和自由表面）以及三维（体）缺陷（如孔隙和空洞）。

在本节中，我们的重点仅放在研究源于位错的缺陷上。位错代表晶体格子中的线性或一维不规则性，其中原子的排列偏离了正常排列。位错大致分为两类：刃型位错和螺型位错。如图1f所示，刃型位错的特点是插入了一个额外的原子平面部分，其边缘终止于晶体内部。这个边缘被称为位错线，缩写为 $\xi$；对于刃型位错，伯格斯矢量 $b$ 垂直于 $\xi$。在位错线周围的区域存在一些局部的晶格畸变。图1f中位错线上方的原子受到压缩，下方的原子受到拉伸。

![](img/2c3862d08f86317d19b10d042ed1853d_14_0.png)

![](img/2c3862d08f86317d19b10d042ed1853d_14_1.png)

![](img/2c3862d08f86317d19b10d042ed1853d_14_2.png)

图 1 通过草图定义：(a) 晶体结构，(b) 坐标系，(c)–(e) 代表基本晶体结构的晶胞，以及 (f) 刃型位错和 (g) 螺型位错在晶格中的表示

![](img/2c3862d08f86317d19b10d042ed1853d_15_0.png)

螺型位错可以看作是由产生图 1g 所示畸变的剪切应力形成的。这里，晶体的上部前沿区域相对于下部向右移动了一个原子距离。在螺型位错中，伯格斯矢量 $\boldsymbol{b}$ 平行于 $\boldsymbol{\xi}$ 方向。虽然晶体材料中的大多数位错可能同时具有刃型和螺型位错的特征，称为混合位错，但为了方便起见，我们这里仍然关注纯形式。关于晶体缺陷的更深入探讨，可参阅 [2]，特别是关于位错的内容，可参阅 [1, 4]。

通常，位错是使用位错理论中预测的位移引入的。如果对于螺型位错，$\boldsymbol{\xi}$ 平行于 Z 轴，如图 2a 所示，那么每个原子沿位错线（$\boldsymbol{\xi}$）（即 Z 方向）移动距离 $u_z$，并且根据 [3]，该距离与伯格斯矢量的模 $b := |\boldsymbol{b}|$ 成正比：

$$u_z = \left( \frac{b}{2\pi} \right) \arctan \left( \frac{y}{x} \right),$$

这里，$x$ 和 $y$ 代表垂直于 $\boldsymbol{\xi}$ 的平面内原子的位置。

类似地，对于刃型位错，$\boldsymbol{\xi}$ 平行于 Z 轴，如图 2b 所示，施加在原子上的位移（$u_x$ 和 $u_y$）包含在垂直于 $\boldsymbol{\xi}$ 的平面内，根据：

$$u_x = \frac{b}{2\pi} \left[ \arctan \left( \frac{y}{x} \right) + \frac{xy}{2(1-\nu)(x^2 + y^2)} \right],$$
$$u_y = -\frac{b}{2\pi} \left[ \frac{(1-2\nu) \ln(x^2 + y^2)}{4(1-\nu)} + \frac{x^2 - y^2}{4(1-\nu)(x^2 + y^2)} \right].$$

这里，$\nu$ 是材料的泊松比。如果 $\boldsymbol{\xi}$ 的位置平行于 $X$ 轴或 $Y$ 轴，则 (3) 和 (4) 中的原子位置必须相应地调整，参见 [3]。

在本章的后续部分，生成的提示词将评估 GPT-4 在创建单晶方面的 Python 编程熟练程度，特别关注任意取向下的 FCC、BCC 和 HCP 结构。此外，从原始或无缺陷的 FCC 晶体开始，我们将引入刃型和螺型位错。生成结果的可视化将通过 OVITO [8] 实现，这是一款在计算材料科学与工程领域广泛用于可视化和分析分子及材料模拟数据的著名科学软件。

## 2 提示词

用户可以灵活地输入各种问题以获取答案。然而，关键在于培养以人工智能（AI）引擎能够理解的方式提出问题的能力，从而产生高质量和可靠的结果。图 4 展示了一个通过提示词工程实现的此类良好构建的提示词示例。

该提示词提供了 Python 程序目标的全面路线图，详细说明了为 FCC、BCC 和 HCP 系统生成晶体结构的具体指令，重点是准确确定和保存原子坐标。明确了清晰的函数要求，例如函数名称和用户输入。为每种晶体类型明确定义了原始矢量和基矢量，以确保原子位置的精确计算。指定了所需的输出文件名，并确定了与 OVITO 等可视化工具兼容的 XYZ 文件格式。还描述了用户界面方面，包括晶体类型、晶格常数、具有每个方向周期性的盒子长度和取向的提示。此外，提供了验证用户输入（特别是晶格常数和晶体类型）的错误处理措施建议。为确保可重复性，强调了两个关键因素：清晰的提示词定义了 for 循环中的关键循环调整，以及提醒在生成原子位置之前必须旋转原始矢量和基矢量。该程序有意不指定计算周期性长度的函数。此外，提供了另一个提示词图 3 来单独计算它。做出此决定是为了减轻 GPT-4 行为中固有的随机性，确保代码至少在几次迭代后保持可重复性。这些主题将在后面详细讨论。

### 目标：

- 开发一个完整的 Python 脚本，通过以下周期性公式计算 FCC、BCC 和 HCP 晶体的周期性。

**函数名称：generate_crystal_structure**

### 所需输入：

- 晶体类型：必须是 'FCC'、'BCC' 或 'HCP' 之一。
- 晶格常数 $a$：所有晶体类型的基础。
- 附加晶格常数 $c$：仅 HCP 需要，条件为 $c > a$。
- 晶胞数量 $(x, y, z)$：模拟盒子中每个方向的晶胞数量。

### 原始矢量和基矢量：

- FCC：原始矢量 [[0.5*a, 0.5*a, 0], [0.5*a, 0, 0.5*a], [0, 0.5*a, 0.5*a]]，基矢量 [0, 0, 0]。
- BCC：原始矢量 [[-0.5*a, 0.5*a, 0.5*a], [0.5*a, -0.5*a, 0.5*a], [0.5*a, 0.5*a, -0.5*a]]，基矢量 [0, 0, 0]。
- HCP：原始矢量 [[0.5*a, -0.5*(3**(1/2))*a, 0], [0.5*a, 0.5*(3**(1/2))*a, 0], [0, 0, c]]，基矢量 [[0.5*a, 0.5*(3**(-1/2))*a, 0.25*c], [0.5*a, -0.5*(3**(-1/2))*a, 0.75*c]]。

### 计算周期性长度的公式：

- 对于 FCC 和 BCC：
  - 周期性长度 = 晶胞数量 × 晶格常数 'a' × 原始矢量的模
- 对于 HCP 的 $x$ 和 $y$ 方向：
  - 周期性长度 = 晶胞数量 × 晶格常数 'a' × 原始矢量的模
- 对于 HCP 的 $z$ 方向：
  - 周期性长度 = 晶胞数量 × 晶格常数 'c' × 原始矢量的模
- 对输出结果向下取整并提供整数
- 创建适当的用户提示和错误处理技术。

图 3 用于计算周期性的提示词

## 3 用户输入提示和周期性计算结果

### 3.1 周期性计算的提示词

图 3 中显示的用户提示词展示了用于周期性计算的输入提示词。此外，GPT-4 生成的 Python 代码以及相应的用户输入和代码输出分别在代码清单 1.1 和表 1 和表 2 中详细说明。

表 1 向用户请求的参数及相应输入

| 请求的参数 | 用户输入 |
| :--- | :--- |
| 输入晶体类型 (FCC, BCC, HCP): | FCC | BCC | HCP |
| 输入晶格常数 'a' (Å): | 3.51 | 3.3 | 3.21 |
| 输入晶格常数 'c' (Å): | – | – | 5.21 |
| 输入模拟盒子中每个方向的晶胞数量 (x, y, z): | 5, 5, 5 | 5, 5, 5 | 5, 5, 5 |

表 2 考虑周期性的盒子长度表示

| 描述 | 代码输出 |
| :--- | :--- |
| 周期性长度 (x, y, z): | 43, 43, 43 | 38, 38, 38 | 51, 51, 135 |

### 3.2 周期性计算的代码清单

```python
import numpy as np

def generate_crystal_structure(crystal_type, a, c,
    number_of_unit_cells):
    # Validate crystal type
    if crystal_type not in ['FCC', 'BCC', 'HCP']:
        raise ValueError("Crystal type must be 'FCC', 'BCC',
        or 'HCP'.")
    
    # Validate lattice constants
    if not a > 0 or (crystal_type == 'HCP' and not c > a):
        raise ValueError("Invalid lattice constants. Ensure
        'a' > 0 and for HCP, 'c' > 'a'.")
    
    # Define primitive vectors
    if crystal_type in ['FCC', 'BCC']:
        primitive_vectors = np.array([[0.5*a, 0.5*a, 0],
        [0.5*a, 0, 0.5*a], [0, 0.5*a, 0.5*a]])
    elif crystal_type == 'HCP':
        primitive_vectors = np.array([[0.5*a, -0.5*np.sqrt
        (3)*a, 0], [0.5*a, 0.5*np.sqrt(3)*a, 0], [0, 0, c]])
    
    # Calculate periodicity
    norm_primitive = np.linalg.norm(primitive_vectors, axis
    =1)
    if crystal_type in ['FCC', 'BCC']:
        periodicity_length = (np.array(number_of_unit_cells)
        * a * norm_primitive).astype(int)
    elif crystal_type == 'HCP':
```

periodicity_length_xy = (np.array(
    number_of_unit_cells[:2]) * a * norm_primitive[:2]).astype(int)
periodicity_length_z = (number_of_unit_cells[2]) * c * norm_primitive[2]).astype(int)
periodicity_length = np.concatenate([
    periodicity_length_xy, [periodicity_length_z]])

return periodicity_length

def get_user_inputs():
    while True:
        crystal_type = input("输入晶体类型 (FCC, BCC, HCP): ").upper()
        if crystal_type in ['FCC', 'BCC', 'HCP']:
            break
        print("晶体类型无效。请从 'FCC'、'BCC' 或 'HCP' 中选择。")

    a = float(input("输入晶格常数 'a': "))

    if crystal_type == 'HCP':
        c = float(input("输入附加晶格常数 'c' (必须大于 'a'): "))
    else:
        c = None  # FCC 和 BCC 不需要

    number_of_unit_cells = input("输入模拟盒子在每个方向上的晶胞数量 (x,y,z): ")
    number_of_unit_cells = tuple(map(int, number_of_unit_cells.split(',')))

    return crystal_type, a, c, number_of_unit_cells

if __name__ == "__main__":
    try:
        crystal_type, a, c, number_of_unit_cells = get_user_inputs()
        periodicity_length = generate_crystal_structure(crystal_type, a, c, number_of_unit_cells)
        print("周期性长度 (x, y, z):", periodicity_length)
    except ValueError as e:
        print("错误:", e)

代码清单 1.1 由 GPT-4 生成的用于周期性计算的代码

## 4 任意取向结构生成的用户提示与结果

### 4.1 结构生成的提示

在执行周期性计算代码后，图 4 所示的用户输入被提供给 GPT-4，以生成具有任意取向的晶体结构。

### 目标：

开发一个完整的 Python 脚本，用于计算和输出面心立方 (FCC)、体心立方 (BCC) 和密排六方 (HCP) 系统的任意取向晶体结构，重点是精确的原子位置坐标生成和保存。

**函数名称：generate crystal structure**

**所需用户输入：**

- 晶体类型：必须是 'FCC'、'BCC' 或 'HCP' 之一。
- 晶格常数 'a'：所有晶体类型的基本参数。
- 附加晶格常数 'c'：仅 HCP 需要，条件为 $c > a$。
- 周期性长度 (x,y,z)：模拟盒子在每个方向上的周期性盒子长度。
- 取向：由一个包含三个元组的元组定义，每个元组分别对应 x、y 和 z 方向的米勒指数。给出一个用户应如何输入的示例。

### 初基矢量和基矢量：

这些矢量定义了晶胞内原子的初始布局，并应根据给定的取向进行旋转。

- FCC：初基矢量 [[0.5*a, 0.5*a, 0], [0.5*a, 0, 0.5*a], [0, 0.5*a, 0.5*a]]，基矢量 [0, 0, 0]。
- BCC：初基矢量 [[-0.5*a, 0.5*a, 0.5*a], [0.5*a, -0.5*a, 0.5*a], [0.5*a, 0.5*a, -0.5*a]]，基矢量 [0, 0, 0]。
- HCP：初基矢量 [[0.5*a, -0.5*(3**(1/2))*a, 0], [0.5*a, 0.5*(3**(1/2))*a, 0], [0, 0, c]]，基矢量 [[0.5*a, 0.5*(3**(-1/2))*a, 0.25*c], [0.5*a, -0.5*(3**(-1/2))*a, 0.75*c]]。

### 旋转矩阵生成：

**函数：** `rotation_matrix_from_miller_indices(hkl_x, hkl_y, hkl_z)`

- 根据米勒指数构建旋转矩阵，这对于定向晶体结构至关重要。
- 初基矢量和基矢量应在原子位置生成之前进行旋转。

### 原子位置生成：

- 重要：所有位置必须在定义的盒子长度内，并检查其有效性。

图 4 晶体结构生成的提示

> **关键调整 - 原子位置生成的循环范围：**
> * 对于 FCC 和 BCC，for 循环必须在 (-Periodicity_length, Periodicity_length+1, 1) 范围内，对于 HCP 则需调整范围，以确保完全覆盖模拟盒子。

**位置检查：**
* 确保位置 0 ≤ atom_position < Periodicity_length + 1。

**输出规范：**
* 文件格式：XYZ，命名为 Crystal_structure.xyz，列出所有计算出的原子位置。

**用户界面：**
* 提示输入晶体类型、晶格常数、晶胞数量和取向，确保输入验证和错误处理，特别是取向矢量的正交性和晶格常数的有效性。

**错误处理：**
* 包括对输入有效性的检查，例如晶体类型、晶格常数和取向矢量的正交性。

图 4（续）

### 4.2 晶体结构生成的代码清单

在代码清单 1.2 中，Python 代码展示了由 GPT-4 制作的最终代码片段，以及表 3 中概述的相应用户输入。代码执行的结果在图 5 中进行了可视化展示。

```python
#!/usr/bin/env python
#### coding: utf-8

#### In[18]:

import numpy as np

#### 从米勒指数计算旋转矩阵
def rotation_matrix_from_miller_indices(hkl_x, hkl_y, hkl_z):
    # 归一化输入矢量
    x = np.array(hkl_x) / np.linalg.norm(hkl_x)
    y = np.array(hkl_y) / np.linalg.norm(hkl_y)
    z = np.array(hkl_z) / np.linalg.norm(hkl_z)

    # 确保正交性并计算旋转矩阵
    if np.dot(x, y) == 0 and np.dot(x, z) == 0 and np.dot(y, z) == 0:
        return np.array([x, y, z]).T
    else:
        raise ValueError("输入的米勒指数不正交。")

#### 生成晶体结构
def generate_crystal_structure(crystal_type, a, c, periodicity_length, orientation):
    rot_matrix = rotation_matrix_from_miller_indices(*orientation)
    positions = []

    if crystal_type == 'FCC':
        primitive_vectors = np.array([[0.5*a, 0.5*a, 0], [0.5*a, 0, 0.5*a], [0, 0.5*a, 0.5*a]])
        basis_vectors = np.array([[0, 0, 0]])
    elif crystal_type == 'BCC':
        primitive_vectors = np.array([[-0.5*a, 0.5*a, 0.5*a], [0.5*a, -0.5*a, 0.5*a], [0.5*a, 0.5*a, -0.5*a]])
        basis_vectors = np.array([[0, 0, 0]])
    elif crystal_type == 'HCP':
        primitive_vectors = np.array([[0.5*a, -0.5*(3**(1/2))*a, 0], [0.5*a, 0.5*(3**(1/2))*a, 0], [0, 0, c]])
        basis_vectors = np.array([[0.5*a, 0.5*(3**(-1/2))*a, 0.25*c], [0.5*a, -0.5*(3**(-1/2))*a, 0.75*c]])
    else:
        raise ValueError("晶体类型无效。")

    # 对初基矢量和基矢量应用旋转
    primitive_vectors = np.dot(primitive_vectors, rot_matrix)
    basis_vectors = np.dot(basis_vectors, rot_matrix)

    # 生成原子位置
    for i in range(-periodicity_length[0], periodicity_length[0] + 1):
        for j in range(-periodicity_length[1], periodicity_length[1] + 1):
            for k in range(-periodicity_length[2], periodicity_length[2] + 1):
                cell_origin = i * primitive_vectors[0] + j * primitive_vectors[1] + k * primitive_vectors[2]
                for basis in basis_vectors:
                    pos = cell_origin + basis
                    if all(0 <= pos[n] <= (periodicity_length[n] + 1) for n in range(3)):
                        positions.append(pos)

    return positions

#### 将位置保存到 XYZ 文件
def save_to_xyz_file(atom_positions):
    with open("Crystal_structure.xyz", "w") as file:
        file.write(f"{len(atom_positions)}\n\n")
        for pos in atom_positions:
            file.write(f"Atom {pos[0]} {pos[1]} {pos[2]}\n")

#### 用户界面
def main():
    crystal_type, a, c, periodicity_length, orientation = get_user_input()
    positions = generate_crystal_structure(crystal_type, a, c, periodicity_length, orientation)
    save_to_xyz_file(positions)
    print("晶体结构已生成并保存到 Crystal_structure.xyz。")

def get_user_input():
    # 收集并验证晶体类型
    crystal_type = input("输入晶体类型 (FCC, BCC, HCP): ").strip().upper()
    while crystal_type not in ['FCC', 'BCC', 'HCP']:
        print("晶体类型无效。请输入 FCC、BCC 或 HCP。")
        crystal_type = input("输入晶体类型 (FCC, BCC, HCP): ").strip().upper()

    # 收集并验证晶格常数 'a'
    a = float(input("输入晶格常数 'a': "))

    # 为 HCP 初始化 'c' 并在需要时验证
    c = 0
    if crystal_type == 'HCP':
        c = float(input("输入附加晶格常数 'c' (必须 > a): "))
        while c <= a:
            print("'c' 值无效。它必须大于 'a'。")
            c = float(input("输入附加晶格常数 'c': "))

    # 收集并验证周期性长度 (x, y, z)
    periodicity_length_str = input("输入周期性长度 (x,y,z): ")
    x, y, z = map(int, periodicity_length_str.split(','))

    # 收集并验证取向
    print("以米勒指数 (h,k,l) 输入 x、y、z 方向的取向：")
    hkl_x = tuple(map(int, input("x 方向的取向：").split(',')))
    hkl_y = tuple(map(int, input("y 方向的取向：").split(',')))
    hkl_z = tuple(map(int, input("z 方向的取向：").split(',')))

    # 确保取向矢量正交
    # 注意：这是一个简化的检查，可能需要根据具体要求进行完善
```

## 4.3 结构生成结果

在表3（表4）所列对应输入参数的驱动下，生成FCC、BCC和HCP单晶（采用其本征取向）的结果如图5a–c所示。

表3 本征取向晶体结构生成的用户输入与输出

| 请求的输入参数： | FCC | BCC | HCP |
| :--- | :--- | :--- | :--- |
| 晶体类型 (FCC, BCC, HCP)： | FCC | BCC | HCP |
| 晶格常数 'a'： | 3.51 | 3.3 | 3.21 |
| HCP晶格常数 'c' (其中 c>a)： | – | – | 5.21 |
| 周期长度 (x, y, z)： | 43, 43, 43 | 38, 38, 38 | 51, 51, 135 |
| 以米勒指数 (h, k, l) 表示的取向 | | | |
| x方向： | 1, 0, 0 | 1, 0, 0 | 1, 0, 0 |
| y方向： | 0, 1, 0 | 0, 1, 0 | 0, 1, 0 |
| z方向： | 0, 0, 1 | 0, 0, 1 | 0, 0, 1 |
| 输出： | 晶体结构已生成并保存至 Crystal_structure.xyz | | |

表4 非本征取向结构生成的用户输入

| 请求的输入参数： | FCC | BCC | HCP |
| :--- | :--- | :--- | :--- |
| 晶体类型 (FCC, BCC, HCP)： | FCC | BCC | HCP |
| 晶格常数 'a'： | 3.51 | 3.3 | 3.21 |
| HCP晶格常数 'c' (其中 c>a)： | – | – | 5.21 |
| 周期长度 (x, y, z)： | 43, 43, 43 | 38, 38, 38 | 51, 51, 135 |
| 以米勒指数 (h, k, l) 表示的取向 | | | |
| x方向： | 1, −1, 2 | 1, −1, 2 | 1, −1, 2 |
| y方向： | −1, 1, 1 | −1, 1, 1 | −1, 1, 1 |
| z方向： | 1, 1, 0 | 1, 1, 0 | 1, 1, 0 |
| 输出： | 晶体结构已生成并保存至 Crystal_structure.xyz | | |

图5 本征取向（棱边与 < 100 > 方向对齐）单晶的生成及OVITO可视化

图6 非本征取向单晶的生成及OVITO可视化

## 5 将位错引入完美晶体的用户提示与结果

### 5.1 位错插入提示

在晶体生成过程之后，再次使用图7所示的用户提示，将螺型位错和刃型位错引入FCC完美样品中。

> **目标**
> 请编写一个Python脚本，模拟将位错插入晶体结构的效果，并相应地修改原子位置。该脚本应包含计算晶体点阵中刃型位错和螺型位错所引起位移的函数，并将这些位移应用于原子位置列表。它应支持沿X、Y或Z任意方向插入位错。
>
> x1,x2应通过位错线(ξ)位置与原子位置(x,y,z)之间的位置差来计算。若ξ=Z，则x为沿X方向的位置，y为沿Y方向的位置；若ξ=Y，则z为沿Z方向的位置，x为沿X方向的位置；若ξ=X，则y为沿Y方向的位置，z为沿Z方向的位置。
>
> **刃型位移函数：**
>
> * 定义一个名为calculate_edge_displacement的函数，用于计算由刃型位错引起的原子位移。
> * 它应接受坐标x1、x2、伯格斯矢量大小b和泊松比nu作为输入，并返回位移分量u1和u2。

图7 将位错引入晶体的提示

#### 螺型位移函数：

- 定义一个名为calculate_screw_displacement的函数，用于计算由螺型位错引起的位移。
- 它接受坐标x1、x2和伯格斯矢量大小b作为输入，返回位移分量u3。

#### 应用位移的函数：

- 创建一个名为apply_displacement的函数，根据用户定义的位错类型（刃型或螺型）和位错线方向（X、Y或Z），将计算出的位移应用于每个原子的位置。
- 该函数应检查位错类型和位错方向，然后将相应的位移应用于正确的原子位置。

#### 将位错插入晶体的函数：

- 实现一个名为insert_dislocation的函数，该函数从.xyz格式的输入文件中读取原子位置，应用位移以模拟位错，并将修改后的原子位置写入xyz格式的输出文件。
- 此函数应处理用户输入，以指定输入/输出文件名、晶格常数、位错方向、位错类型、泊松比（如果是刃型位错）和位错位置。

#### 处理用户输入：

- 在脚本末尾，包含提示用户输入必要信息的代码行，例如输入和输出文件名、晶格常数、泊松比、位错线方向和位错类型。
- 根据用户提供的位错线方向（X或Y或Z），从用户处分别获取位错线(ξ)的位置，以确定另外两个坐标（若ξ || X，则为y,z；若ξ || Y，则为x,z；若ξ || Z，则为x,y）。伯格斯矢量必须在代码内部计算。

### 错误处理：

- 确保对用户输入进行适当的错误处理。

### 5.2 引入位错的代码清单

在代码清单1.3中，Python代码展示了由GPT-4生成的最终代码片段，以及表5和表6中列出的相应用户输入。代码执行的结果在图8和图9中进行了可视化展示。

```python
import numpy as np

def calculate_edge_displacement(x1, x2, b, nu):
    theta = np.arctan2(x2, x1)
    r2 = x1**2 + x2**2  # Square of the radial distance r
    u1 = (b / (2 * np.pi)) * (theta + (x1 * x2) / (2 * (1 - nu) * r2))
    u2 = (-b / (2 * np.pi)) * ((1 - 2 * nu) * np.log(r2) / (4 * (1 - nu)) + (x1**2 - x2**2) / (4 * (1 - nu) * r2))
    return u1, u2

def calculate_screw_displacement(x1, x2, b):
    theta = np.arctan2(x2, x1)
    u3 = b * theta / (2 * np.pi)
    return u3

def apply_displacement(atom_positions, dislocation_position, b, nu, direction, dislocation_type):
    modified_atoms = []
    for atom in atom_positions:
        element, x, y, z = atom
        if direction == 'z':
            dx, dy = x - dislocation_position[0], y - dislocation_position[1]
        elif direction == 'x':
            dy, dz = y - dislocation_position[0], z - dislocation_position[1]
        elif direction == 'y':
            dx, dz = x - dislocation_position[0], z - dislocation_position[1]

        if dislocation_type == 'edge':
            if direction == 'z':
                u1, u2 = calculate_edge_displacement(dx, dy, b, nu)
                modified_atoms.append([element, x + u1, y + u2, z])
            elif direction == 'x':
                u1, u2 = calculate_edge_displacement(dy, dz, b, nu)
                modified_atoms.append([element, x, y + u1, z + u2])
            elif direction == 'y':
                u1, u2 = calculate_edge_displacement(dx, dz, b, nu)
                modified_atoms.append([element, x + u1, y, z + u2])
        elif dislocation_type == 'screw':
            u3 = calculate_screw_displacement(dx, dy, b)
            if direction == 'z':
                modified_atoms.append([element, x, y, z + u3])
            elif direction == 'x':
                modified_atoms.append([element, x + u3, y, z])
            elif direction == 'y':
                modified_atoms.append([element, x, y + u3, z])
    return modified_atoms

def insert_dislocation(input_file_name, output_file_name,
                       lattice_constant, dislocation_position, direction,
                       dislocation_type, nu):
    with open(input_file_name, 'r') as file:
        lines = file.readlines()

    atoms = [[line.split()[0], float(line.split()[1]), float(line.split()[2]), float(line.split()[3])] for line in lines[2:]]

    b = np.sqrt(2) * lattice_constant / 2  # Burgers vector for FCC

    modified_atoms = apply_displacement(atoms,
                                        dislocation_position, b, nu, direction,
                                        dislocation_type)

    with open(output_file_name, 'w') as file:
        file.write(f"{len(modified_atoms)}\n")
        file.write(f"Atoms with {dislocation_type} dislocation\n")
        for atom in modified_atoms:
            file.write(" ".join(map(str, atom)) + "\n")

#### User input handling
input_file_name = input("Enter the name of the input .xyz file: ")
output_file_name = input("Enter the name of the output .xyz file: ")
lattice_constant = float(input("Enter the lattice constant: "))
nu = float(input("Enter the Poisson's ratio: "))
direction = input("Enter the direction of the dislocation line (x, y, or z): ").lower()
dislocation_type = input("Enter the type of dislocation (screw or edge): ").lower()

#### Request additional coordinates based on the direction of the dislocation line
if direction == 'x':
    dislocation_y = float(input("Enter the y-coordinate of the dislocation line: "))
```

## 5.3 位错插入结果

将螺位错和刃位错插入晶体的代码运行结果如图8所示。请注意，对于螺位错，位错线方向ξ与伯氏矢量对齐。

![](img/2c3862d08f86317d19b10d042ed1853d_31_0.png)

将刃位错或螺位错插入晶体的代码运行结果如图9所示。请注意，对于刃位错，位错线方向ξ与伯氏矢量垂直。

![](img/2c3862d08f86317d19b10d042ed1853d_32_0.png)

图9 不同取向的FCC晶体中的刃位错。绿色箭头表示伯氏矢量方向，蓝色箭头表示位错线方向。使用OVITO渲染

## 6 验证测试

### 6.1 主要问题

在初始提示词中，问题目标被清晰地阐述，如图10所示。GPT-4根据此初始提示词，展示了其生成所有三种晶体结构（FCC、BCC和HCP）表示的能力。然而，在模拟盒子描绘过程中，出现了一个显著观察结果：原子并未完全占据指定空间，如图11所示。尽管用户提示词中明确指定了此条件，但这种差异仍然存在。这种不一致性引发了关于生成过程中是否准确遵循指定条件的重大关切。

为在后续迭代中解决此问题，向语言模型提出了一个更通用的提示词，如图12所示。

#### 6.1.1 模型中的随机性

如后续迭代所示，引入更通用的提示词导致GPT-4出现不可预测的行为。值得注意的是，模型开始偏离最初提供的用户输入，改变了原胞矢量和基矢量。因此，模型生成的所有三种晶体结构都与预期配置显著偏离，导致在OVITO中无法检测到任何有效的晶体结构，如图13所示。这一结果凸显了在与大型语言模型交互时，精确制定提示词的重要性，因为在缺乏具体和明确指令的情况下，它们可能表现出更随机的行为。

编写一个Python程序，为FCC（面心立方）、BCC（体心立方）和HCP（六方密排）系统生成晶体结构。该程序应包含一个名为'generate_crystal_structure'的函数，用于生成原子位置的坐标。应提示用户输入晶体类型（FCC/BCC/HCP）、FCC和BCC的晶格常数'a'，以及HCP的'a'和'c'（其中c > a），以及晶胞数量。

接下来，应使用原胞矢量和基矢量计算原子位置。此外，原胞矢量和基矢量定义了晶体结构中原子的排列方式，并取决于晶体类型和晶格常数。每种晶体的原胞矢量和基矢量如下所示：

**对于FCC晶体结构：**

- 原胞矢量：[[(1/2) · a, (1/2) · a, 0], [(1/2) · a, 0, (1/2) · a], [0, (1/2) · a, (1/2) · a]]
- 基矢量：[0, 0, 0]

**对于BCC晶体结构：**

- 原胞矢量：[[-(1/2) · a, (1/2) · a, (1/2) · a], [(1/2) · a, -(1/2) · a, (1/2) · a], [(1/2) · a, (1/2) · a, -(1/2) · a]]
- 基矢量：[0, 0, 0]

**对于HCP晶体结构：**

- 原胞矢量：[[(1/2) · a, -(1/2) · (3^1/2) · a, 0], [(1/2) · a, (1/2) · (3^1/2) · a, 0], [0, 0, c]]
- 基矢量：[[(1/2) · a, (1/2) · (3^-1/2) · a, (1/4) · c], [(1/2) · a, -(1/2) · (3^-1/2) · a, (3/4) · c]]

**明确指令：**

- 模拟盒子应完全被原子填满。
- 此外，代码应确保生成的原子位置在盒子尺寸范围内，最终值应保存为XYZ文件格式，以便在OVITO中进行可视化。

图10 初始提示词

![](img/2c3862d08f86317d19b10d042ed1853d_34_0.png)

图11 包含部分占据原子的模拟盒子

> > **模拟盒子未被原子完全填满**

图12 迭代2以解决部分占据问题

![](img/2c3862d08f86317d19b10d042ed1853d_34_1.png)

图13 通用提示词的后果：无法检测到所有有效的晶体结构

#### 6.1.2 短期记忆

在后续迭代中，通过提供更精确的信息来抑制模型的随机行为。为了从初始提示词中检索原胞矢量和基矢量的方程，特别指示GPT-4使用初始输入中的原胞矢量。然而，由于其有限的短期记忆，模型在回忆图10所示初始提示词中的所有必要信息时遇到了困难。因此，原胞矢量和基矢量作为输入提示词被重新引入以确保准确性。值得注意的是，在GPT-3.5中观察到的挑战在GPT-4中依然存在，这凸显了持续需要仔细和明确的指令来克服模型记忆限制并提升整体性能。

#### 6.1.3 代码可复现性

在后续迭代中，模型成功生成了能够以任意取向生成所有三种晶体结构的精确代码。认识到提示词工程对LLM性能的重大影响，GPT-4被专门要求生成一个能够持续产生精确代码的提示词。尽管整合了一个全面的提示词（如图14所示），其中包含了精确重新生成代码所需的所有必要信息，但模型在重现相同结果时遇到了挑战。

由于领域知识有限和思考能力受限，模型在区分晶胞数量的概念与考虑周期性的盒子长度计算方面遇到了困难。具体来说，它在与周期性计算相关的提示词上遇到了困难，特别是在HCP结构生成方面，因为HCP在z方向上具有独特的晶格常数。尽管多次尝试生成提示词，模型在产生准确代码方面仍不一致。这种不一致可归因于模型理解的固有局限性以及其倾向于忽略输入提示词特定方面的倾向。

此外，模型的性能受到所提供大量输入的阻碍，这可能使其注意力超载并导致混淆。当面对过量信息时，模型可能难以优先处理和理解生成准确代码所需的关键组件。因此，将提示词分成两个不同的部分——一个用于计算具有周期性的盒子长度（图3），另一个用于生成具有任意取向的晶体结构（图4）——被认为是必要的，以提高代码可复现性。这种方法旨在简化输入过程，减轻模型忽略关键细节的倾向，最终提高生成代码的可靠性。

在将整个代码拆分为更小、更易于管理的提示词后，模型响应中的随机性变得可控。这使得模型能够更准确地生成计算周期性的代码，但仍然需要几次迭代来优化输出并获得用于结构生成的精确代码。总体而言，这种方法被证明远优于使用单个提示词生成整个代码。

### 目标：

- 开发一个完整的 Python 脚本，用于计算并输出面心立方（FCC）、体心立方（BCC）和密排六方（HCP）体系的晶体结构，重点在于精确生成原子位置坐标并保存。

### 核心功能：

函数名称：generate_crystal_structure

所需输入：

- 晶体类型：必须是 'FCC'、'BCC' 或 'HCP' 之一。
- 晶格常数 'a'：对所有晶体类型都是基础。
- 附加晶格常数 'c'：仅 HCP 需要，且需满足条件 $c > a$。
- 单位胞数量 (x,y,z)：模拟盒子中每个方向的单位胞数量。
- 取向：由一个包含三个元组的元组定义，每个元组分别对应 x、y 和 z 方向的米勒指数。

### 初基矢量和基矢量：

这些矢量定义了单位胞内原子的初始布局，并应根据给定的取向进行旋转。

- FCC：初基矢量 [[0.5*a, 0.5*a, 0], [0.5*a, 0, 0.5*a], [0, 0.5*a, 0.5*a]]，基矢量 [0, 0, 0]。
- BCC：初基矢量 [[-0.5*a, 0.5*a, 0.5*a], [0.5*a, -0.5*a, 0.5*a], [0.5*a, 0.5*a, -0.5*a]]，基矢量 [0, 0, 0]。
- HCP：初基矢量 [[0.5*a, -0.5*(3**(1/2))*a, 0], [0.5*a, 0.5*(3**(1/2))*a, 0], [0, 0, c]]，基矢量 [[0.5*a, 0.5*(3**(-1/2))*a, 0.25*c], [0.5*a, -0.5*(3**(-1/2))*a, 0.75*c]]。

### 旋转矩阵生成：

函数：rotation_matrix_from_miller_indices(hkl_x, hkl_y, hkl_z)

- 根据米勒指数构建旋转矩阵，这对于确定晶体结构的取向至关重要。

### 计算周期长度的公式：

- 对于 FCC 和 BCC：
  - 周期长度 = 单位胞数量 × 晶格常数 'a' × 初基矢量的范数
- 对于 HCP 的 x 和 y 方向：
  - 周期长度 = 单位胞数量 × 晶格常数 'a' × 初基矢量的范数
- 对于 HCP 的 z 方向：
  - 周期长度 = 单位胞数量 × 晶格常数 'c' × 初基矢量的范数
- 对输出结果向下取整并提供整数值。

### 注意事项：

- 初基矢量和基矢量应在原子位置生成之前进行旋转。

### 原子位置生成：

- 重要：所有位置必须在定义的盒子长度内，并检查其有效性。
- 用于计算原子位置的循环范围：对于 FCC 和 BCC，for 循环的范围应在 (-周期长度, 周期长度, 1) 之间，对于 HCP 则需调整范围，以确保完全覆盖模拟盒子。位置检查：确保位置 > 0 且在 (周期长度 + 1) 范围内（对于 FCC/BCC），对于 HCP 则需进行类似调整。

### 输出规范：

- 文件格式：XYZ，命名为 Crystal_structure.xyz，列出所有计算出的原子位置。

### 用户界面：

- 提示输入晶体类型、晶格常数、单位胞数量和取向，确保输入验证和错误处理，特别是取向矢量的正交性和晶格常数的有效性。

### 错误处理：

- 包含对输入有效性的检查，例如晶体类型、晶格常数和取向矢量的正交性。

### 表 7：常见错误及后续提示列表

| 常见错误 | 后续提示 |
| :--- | :--- |
| 原子位置验证 | 代码中用于检查原子位置的条件未被精确遵循。 |
| for 循环范围 | 循环范围条件需要严格按照输入提示中指定的范围执行。 |
| 旋转 | 初基矢量和基矢量必须在初始阶段进行旋转。 |
| 相对距离计算 | x1 和 x2 应计算为位错线与原子位置之间的相对距离。 |
| 位错位置 | 位错位置应根据用户提供的位错方向作为输入。 |

## 7 次要错误

模型生成的代码可能需要一些调整，因为在开发过程中存在一些常见错误。表 7 列出了已识别的常见问题以及为纠正这些问题提供的额外指导。这些错误经常遇到，但提供的后续提示提供了有效纠正它们的解决方案。实施这些修改后，可以以最少的问题复制该过程，尽管可能存在一些与周期性相关的次要问题。

## 8 讨论

利用 GPT-4 评估其作为一系列原子模拟任务的自动化编程辅助工具的潜力，总体上取得了令人满意的结果。然而，随着任务复杂性的增加，模型行为与用户提示的偏差变得更加明显。在此，我们提供了一个全面的讨论，概述了关于 GPT-4 处理复杂任务性能的观察结果。

- **处理复杂任务的局限性：** 模型在没有精确用户输入的情况下，难以准确生成所有三种基本晶体结构。在正确填充模拟盒子和验证原子位置方面遇到了挑战，特别是在没有明确指令（例如使用 for 循环和验证位置）的情况下。HCP 晶体结构由于其复杂性（涉及不同的晶格参数（'a' 和 'c'）以及额外的基矢量，与 FCC 和 BCC 相比）构成了重大障碍。这凸显了模型在处理复杂结构方面的局限性。此外，当引入任意旋转时，尽管模型可以生成旋转矩阵，但它难以准确地将其应用于初基矢量和基矢量。因此，即使有清晰简洁的提示，人类反馈仍然至关重要，这突显了在此类场景中持续需要人为干预。尽管收到了反馈，但最终输出（如图 5 和图 6 所示）中关于表面原子周期性的问题仍然存在。

- **数学计算中的自主决策：** 然而，值得注意的是，模型处理与位错插入相关任务的能力超过了其生成具有任意旋转的单晶的能力。在这种情况下，即使没有明确的用户提示，它也自主地推导出了用于计算位移的精确方程（如公式 (3) 和 (4) 所示）。此外，它选择使用 NumPy 中的 `np.arctan2(y, x)` 函数，而不是 `np.arctan(y/x)`，因为前者能更好地考虑象限区分，而后者无法区分象限。这些决定是在没有用户具体指示的情况下做出的，突显了模型在计算中自主做出明智选择的能力。这些能力表明 GPT-4 具有高级的数学理解和问题解决技能。然而，需要注意的是，虽然模型生成的代码在许多领域表现出能力，但在特定方向插入位错时仍可能出现小问题。尽管如此，它始终展示了在几次迭代内生成整个代码段的能力，与单晶生成相比，这是一项显著的成就。

- **对用户提示的敏感性和内存限制：** 此外，模型的响应对输入提示的微小变化高度敏感，导致输出不一致。此外，观察到 GPT-4 有时难以在扩展的对话上下文中保持连贯性和一致性 [7]。理解 Chat-GPT plus 的记忆机制对于优化与 AI 的交互至关重要。基于 GPT-4 架构的 Chat-GPT plus，其短期记忆容量受限于 8,000 个 token 的约束 [6]。当达到此限制时，AI 开始忘记对话的最早部分，无法回忆超出其即时上下文窗口的细节。相反，它依赖于在大量互联网文本训练期间获得的模式和知识来生成相关响应。认识到这一限制对于生成有效的提示并与 GPT-4 实现更有意义的互动至关重要 [5]。当然，现有的成熟分子动力学（MD）模拟软件系统内置了原子结构生成功能，例如 LAMMPS [9] 或 Atomsk [3]。在功能上，它们显然远超本章介绍的代码；从简单的晶体结构到更复杂的设计，如纳米线和非周期性结构。

## 9 结论

总之，本研究旨在评估 GPT-4 生成独立代码以构建具有任意取向（包括位错插入）的单晶的能力。评估涉及检查由

## 稀有气体的分子动力学模拟

Aagashram Neelakandan, Vishal Vijendra Badami, and Bernhard Eidel

**摘要** 本章详细探讨了由ChatGPT-4生成的用于稀有气体（特别是氩气）二维分子动力学模拟的Python代码。章节讨论了用于积分牛顿第二定律的速度Verlet算法的实现，以及用于模拟氩原子间相互作用的Lennard-Jones (12–6) 对势的应用。代码通过一系列测试进行了严格验证，重点是在NVE系综中的能量守恒。分析了简单双原子系统和周期性边界条件下更复杂的多原子模拟，展示了该代码在模拟稀有气体分子动力学方面的准确性和可靠性。

## 1 引言

分子动力学（MD）模拟涉及物理学的许多方面，是将理论模型与实验结果进行比较的宝贵资源。MD利用计算机模拟与统计力学来计算经典多体系统的静态和动态性质[1–4]。与在0 K温度下进行模拟的分子静力学（MS）不同，MD模拟在高于0 K的温度下进行。经典的MD方法通过数值求解相互作用的多粒子在对势下的牛顿运动方程来实现。在此，我们将原子视为经典的牛顿粒子，并可以计算任何原子的加速度。原子间的力仍然通过原子间势，即对势函数的梯度来确定。在本项目中，我们使用Lennard-Jones势（LJ势），也称为12–6势。

这对于像氩气（Ar）这样的化学惰性气体是有效的势能。氩气是一种稀有气体。它是元素周期表第18族中的元素之一，该族还包括其他稀有气体，如氦、氖、氪、氙和氡。这些气体的特点是由于具有完整的价电子层而缺乏反应性，使其非常稳定，在正常条件下不太可能形成化学键。氩气是继氦气和氖气之后的第三种稀有气体。

与MS模拟相比，温度和时间在MD模拟中起着作用。MD中有许多系综，包括NVE（微正则）系综、NVT（正则）系综和NPT系综。其中变量为：$N$是粒子数，$V$是模拟盒子的体积，$E$是模拟盒子的总能量，$T$是模拟盒子的温度，$P$是模拟盒子中的压力。在NVE系综中，变量$N$、$V$和$E$保持恒定，这一规则适用于上述所有系综。对于NVT和NPT系综，将分别使用额外的耦合，如恒温器和恒压器。

### 1.1 原子间势

MD模拟的核心是单个分子之间的相互作用。这些相互作用可以分为两类：键合相互作用和非键合相互作用。键合相互作用发生在分子内部，即以某种方式连接的原子之间。键合相互作用可能包括改变化学键长度或键角的项。原子之间的所有其他相互作用都归类为非键合相互作用。本模拟完全由氩原子组成，因此只需考虑非键合相互作用。这些可以用LJ势来建模。

LJ势 $V(r)$ 由下式给出：

$$V(r) = 4\epsilon \left[ \left( \frac{\sigma}{r} \right)^{12} - \left( \frac{\sigma}{r} \right)^{6} \right],$$

其中 $V(r)$ 是势能，是两个粒子间距离 $r$ 的函数，$\epsilon$ 是势阱深度，代表吸引力的强度，此处值为 $1.65 \times 10^{-21}$ J，$\sigma$ 是粒子间势为零的有限距离，也称为碰撞直径，此处值为 $3.4 \times 10^{-10}$ m。

LJ势包含一个短程排斥项和一个（相对）长程吸引项。$r^{-6}$ 吸引项来自伦敦色散力，这是范德华力（最弱）的一部分。范德华力是原子之间微弱的吸引力，不会导致化学键的形成。通常称为诱导偶极-偶极相互作用。短程排斥项通过阻止粒子靠得太近来模拟泡利不相容原理。$r^{-12}$ 指数没有严格的物理依据。它在计算上是高效的，因为它只是另一个 $r^{-6}$ 项的平方。

**在建模稀有气体中的应用依据** 像氩气这样的稀有气体的特点是其闭壳层电子构型，这意味着它们没有永久偶极矩且化学惰性。稀有气体原子之间的相互作用主要是由于微弱的范德华力。Lennard-Jones势特别适合建模这些相互作用，原因如下：

- **范德华力主导**：对于稀有气体，相互作用主要由色散力引起，Lennard-Jones势通过其 $(\sigma/r)^6$ 项有效地捕捉了这一点。
- **简单性和计算效率**：Lennard-Jones势在计算上简单且高效，使其成为稀有气体大规模模拟的理想选择，因为更复杂的势能可能不必要或不切实际。
- **与实验数据的经验拟合**：参数 $\epsilon$ 和 $\sigma$ 可以拟合到实验数据，使Lennard-Jones势能够准确再现稀有气体的性质，如其相行为（液-气共存曲线）、传输性质（粘度、扩散）和热力学性质（状态方程）。
- **历史成功**：Lennard-Jones势在模拟稀有气体方面有着长期的成功应用历史。它最初是基于氩气的实验观察开发的，并通过其再现稀有气体实验观察行为的能力得到了广泛验证。

**局限性和考虑因素** 虽然Lennard-Jones势对稀有气体非常有效，但应简要提及局限性。它（i）缺乏方向性，因为LJ势没有考虑成键中的任何方向依赖性，这对稀有气体不重要，但对于涉及方向性键（例如，分子中的共价键）的系统将是一个限制。此外，（ii）通过 $r^{-12}$ 项近似排斥力是一种近似，主要出于计算方便而选择。虽然它对稀有气体效果很好，但对于其他系统可能需要更复杂的排斥项。作为另一个缺点，（iii）温度和压力依赖性；LJ势不能在所有温度和压力下普遍准确，因为参数 $\epsilon$ 和 $\sigma$ 通常针对特定条件进行拟合。

### 1.2 牛顿第二运动定律与时间积分

牛顿第二运动定律由线性动量 $p = mv$ 和力 $F$ 的时间导数给出，即

GPT-4根据用户定义的提示使用可视化软件OVITO进行响应。研究结果表明，在大量人类反馈下，生成的结果通常令人满意地满足了用户要求。像GPT-4这样的大型语言模型（LLM）已成为各行各业的关键资产。然而，它们的有效性在很大程度上依赖于精心设计的提示作为用户输入，这突显了提示工程的重要性。制作有效的提示需要人类干预和相关领域的专业知识，以驾驭和利用这些模型固有的随机性。没有深入的领域理解，生成精确和具体的提示变得具有挑战性。因此，虽然复杂的LLM提供了巨大的潜力，但人类知识仍然优越，特别是在处理复杂任务时。然而，一种名为提示工程的新兴编程语言有望在未来发挥关键作用，帮助人类在其各自的领域。

## 参考文献

1. Anderson, P.M., Hirth, J.P., and Lothe, J. Theory of Dislocations, 2017, Cambridge University Press.
2. Callister, W., Rethwisch, D. Materials Science and Engineering: an Introduction. (John Wiley & Sons, New York, 2007).
3. Hirel, P. Atomsk: A tool for manipulating and converting atomic data files, pp. 212-219 (2015) https://www.sciencedirect.com/science/article/pii/S0010465515002817.
4. Hull, D., and Bacon, D.J. Introduction to dislocations. Vol. 37. Elsevier, 2011.
5. OpenAI ChatGPT memory span. (https://www.4fsh.com/), [Online; accessed Feb-2024]
6. Chat GPT-4 Plus Memory Limit – Community.Openai.Com, n.d. [Online; accessed Feb-2024].
7. Ray, P. ChatGPT: A comprehensive review on background, applications, key challenges, bias, ethics, limitations and future scope. *Internet Of Things And Cyber-Physical Systems*. 3 pp. 121-154 (2023), https://www.sciencedirect.com/science/article/pii/S266734522300024X
8. Stukowski, A. Visualization and analysis of atomistic simulation data with OVITO-the Open Visualization Tool. *Modelling And Simulation in Materials Science And Engineering* (2010).
9. Thompson, A.P., Aktulga, H.M., Berger, R., et al. LAMMPS - a flexible simulation tool for particle-based materials modeling at the atomic, meso, and continuum scales, pp.108171 (2022), https://www.sciencedirect.com/science/article/pii/S0010465521002836.

$$F = \frac{dp}{dt}$$

对于质量恒定的情况，即 $\dot{m} = 0$，上式可简化为

$$F = ma,$$

其中 $m$ 是粒子的质量，$a$ 是其加速度。

粒子的位置和速度通过 Velocity Verlet 积分方法进行评估。在该方法中，时间 $t + \Delta t$ 时的预测位置 $x$、预测速度 $v$ 和预测加速度 $a$，是根据当前时间 $t$ 的相同已知量，通过以下方式获得的：

$$x(t + \Delta t) = x(t) + v(t)\Delta t + \frac{1}{2}a(t)\Delta t^2,$$
$$v(t + \Delta t) = v(t) + \frac{a(t) + a(t + \Delta t)}{2} \Delta t,$$

其中 $\Delta t$ 是执行积分以获得预测量的时间步长。采用 Velocity Verlet 时间积分方法是因为它速度快、内存占用少，并且易于用于长时间步长。

在本研究中，边界条件（BC）是周期性的。它们模拟了样品周围无限大块体的行为。通过这种方式，表面效应被消除。还应注意的是，如果粒子穿过模拟盒子的边界，它们将出现在盒子的另一侧。

我们将展示一个氩气粒子的分子动力学（MD）模拟，该气体被认为以图 1 所示的麦克斯韦-玻尔兹曼分布给出的速度运动。麦克斯韦-玻尔兹曼分布描述了理想气体中处于热力学平衡状态的粒子的速度，其中粒子通过短暂的碰撞交换能量，其速度基于动能遵循麦克斯韦-玻尔兹曼统计。在 MD 模拟中，我们首先指定粒子的初始位置和动量，后者指的是麦克斯韦-玻尔兹曼分布。

### 1.3 统计系综

统计系综定义了原子模拟进行的条件，规定了哪些热力学变量是守恒的或受控的。不同的系综对应于在模拟过程中保持恒定的不同热力学变量集。下面是对最常见的系综——微正则系综 NVE、正则系综 NVT 和等温等压系综 NPT 的描述，其中缩写反映了所涉及的变量：粒子数 $N$、粒子体积 $V$、能量 $E$、温度 $T$ 和压力 $P$。

**图 1** 在 298 K 温度下，氦、氖、氩和氙等惰性气体速度的麦克斯韦-玻尔兹曼分布概率密度函数

这里我们使用 NVE 系综，它保持 $N$、$V$ 和内能 $E$ 恒定，后者源于系统具有孤立的特性。它满足当前模拟与周围环境无热交换系统的目标要求，类似于热力学中的孤立系统。它提供了一种在没有外部影响的情况下观察系统动力学演化的自然方式，常用于研究系统的内在性质。

## 2 提示

与模拟相关的参数和常数在表 1 中给出。
图 2 显示了模拟中粒子的初始位置。然后我们根据牛顿第二运动定律演化系统，为此我们让粒子通过 LJ 势相互作用，并使用 NVE 系综。最后，我们测量作为粒子位置和动量函数的物理量。

表 1 问题 1：多粒子系统 MD 模拟的设置

| 参数 | 值/类型 | 单位 |
| :--- | :--- | :--- |
| 玻尔兹曼常数 $k_B$ | $1.380649 \times 10^{-23}$ | J/K |
| 原子质量 (Ar) | $6.63 \times 10^{-26}$ | kg |
| 原子间势 (Ar) | LJ 势 | |
| 其中 $\epsilon$ | $1.65 \times 10^{-21}$ | J |
| 且 $\sigma$ | $3.4 \times 10^{-10}$ | m |
| 系综类型 | NVE (微正则) | |
| 温度 $T$ | 300 | K |
| 模拟盒子 | 2D | |
| 尺寸 | $10 \times 10$ | nm |
| BC | 周期性 | |
| 粒子数 | 100 | |
| 时间积分器 | Velocity Verlet | |
| 时间步长 $\Delta t$ | $2 \times 10^{-15}$ | s |
| 时间步数 | 5000 | |
| 输出 | 粒子分布动画 | |

图 2 氩气 2D MD 模拟中的初始粒子位置

2D MD 模拟的算法以伪代码形式在算法框 1 中给出

```
算法 1：2D 系统的分子动力学模拟

输入：粒子数 $N$，初始位置 $x_i(0)$，初始速度 $v_i(0)$，时间步长 $\Delta t$，时间步数 $N_p$，力场参数
输出：粒子轨迹 $x_i(t)$，速度 $v_i(t)$，并绘制动能 $E_{\text{kin}}(t)$、势能 $E_{\text{pot}}(t)$ 和总能量 $E_{\text{tot}}(t)$ 随时间步 $\Delta t$ 的变化

1 初始化：
2 初始化粒子的速度，使其遵循对应于 300 K 温度的麦克斯韦-玻尔兹曼分布。通过调整速度确保系统具有零净动量；
3 为所有粒子 $i = 1, \dots, N$ 设置初始位置 $x_i(0)$ 和速度 $v_i(0)$；
4 使用原子间势计算每个粒子上的初始力 $F_i(0)$；
5 for $t = 0$ to $T$ with step $\Delta t$ do
6     Velocity Verlet 积分：
7     foreach 粒子 $i$ do
8         更新位置：
            $$x_i(t + \Delta t) = x_i(t) + v_i(t)\Delta t + \frac{F_i(t)}{m_i} \frac{\Delta t^2}{2}$$
9         计算中间速度：
            $$v_i(t + \frac{\Delta t}{2}) = v_i(t) + \frac{F_i(t)}{m_i} \frac{\Delta t}{2}$$
10    end
11    力计算：
12    使用原子间势重新计算由于相互作用导致的每个粒子上的力 $F_i(t + \Delta t)$；
13    foreach 粒子 $i$ do
14        更新速度：
            $$v_i(t + \Delta t) = v_i(t + \frac{\Delta t}{2}) + \frac{F_i(t + \Delta t)}{m_i} \frac{\Delta t}{2}$$
15    end
16    应用边界条件：
17    对更新后的位置和速度应用边界条件（例如，周期性边界、反射壁）。此处应用周期性边界条件；
18    计算系统属性：
19    计算动能 $E_{\text{kin}}(t)$、势能 $E_{\text{pot}}(t)$ 和总能量 $E_{\text{tot}}(t)$；
20 end
21 输出：
22 返回粒子轨迹 $x_i(t)$、速度 $v_i(t)$，并绘制 $E_{\text{kin}}(t)$、$E_{\text{pot}}(t)$ 和 $E_{\text{tot}}(t)$ 随时间步 $\Delta t$ 的变化；
```

最终有效的提示如图 3 所示。它用于生成代码清单 2.1，内容如下：

生成一个用于在 2D 矩形域中模拟氩气的分子动力学模拟的 Python 代码。模拟盒子尺寸为 10 纳米乘以 10 纳米。考虑面心立方（FCC）晶格，并确保将原子的初始位置设置在 FCC 晶格本身中，以避免原子重叠。

初始化：在模拟盒子内随机初始化 100 个粒子的位置，确保没有两个粒子重叠。初始化粒子的速度，使其遵循对应于 300 开尔文温度的麦克斯韦-玻尔兹曼分布。通过调整速度确保系统具有零净动量。

积分方法：使用稳健的 Velocity Verlet 积分方法，根据作用在粒子上的力更新粒子的位置和速度。

周期性边界条件：在更新位置后直接应用周期性边界条件，以将粒子保持在模拟盒子内。

原子间势：使用 Lennard-Jones 势计算原子间力，并采用适当的小 epsilon 值以避免分母中的奇点。

模拟参数：将模拟的时间步长设置为 2 飞秒，并模拟 5000 个时间步。

系综与守恒：使用 NVE（微正则）系综。当原子相互作用时，存储的势能转化为动能，并且请记住，由于是 NVE 系综，系统的总能量应保持不变。

输出：绘制动能、势能和总能量随时间步数（而非时间）的变化图。
在模拟结束时打印动能、势能和总能量的值。
创建一个快照图像以可视化粒子，并将生成的快照输出保存在用户的桌面路径。

为以下内容创建单独的函数：初始化粒子的位置和速度

图 3 用于生成氩气 2D MD 代码的 Python 提示

粒子。
计算力和势能。
速度韦尔莱积分。
主模拟循环。
使用以下代码片段创建系统中粒子的初始和最终散点图，并保存快照。请确保粒子不应位于盒子尺寸的边缘。

```python
def get_desktop_path():
    home = os.path.expanduser("~")  # 获取主目录
    desktop = os.path.join(home, 'Desktop')  # 将桌面路径附加到主目录路径
    return desktop
```

确保所有变量都正确定义，并避免代码中的拼写错误。对所有物理量使用精确和准确的缩放因子和转换因子。确保时间数组和能量数组的长度正确。

此外，需要进行两项验证测试：
测试1：周期性测试。考虑一个原子，它飞过模拟框。检查当它穿过右侧边界框后，是否从左侧重新进入模拟框。输出应使用Pillowwriter以类似动画的GIF文件形式呈现，并保存在用户的桌面文件夹中，两个坐标轴上都有适当的标签。
测试2：能量守恒的定量测试。在模拟框中只有两个原子，它们以相同的速度在同一条线上相向飞行，进行一次完美的弹性碰撞——然后完全反向飞回。在这种情况下，你可以轻松计算出原子的动能。（通过这样做，你可以验证模拟得到的值。）绘制动能随时间变化的图表，在碰撞时，当两个原子的速度都为零时，动能会降至零——而势能达到最大值。当然，这需要对模拟的初始条件进行调整。输出应使用Pillowwriter以类似动画的GIF文件形式呈现，并保存在用户的桌面文件夹中，两个坐标轴上都有适当的标签。

避免以下错误：
操作数无法与形状 (64,2) (100,2) 一起广播。
操作数无法与形状 (25,2) (100,2) 一起广播。
操作数无法与形状 (50,2) (100,2) 一起广播。
未定义的变量。
索引 50 超出了轴 0 的大小 50 的范围。
平方运算中遇到溢出。
除以零以及由 Lennard-Jones 势计算产生的无效值。
确保妥善处理以避免除以零错误，并确保不会遇到无效值。
当原子相互作用时，存储的势能会转化为动能。请记住，由于这是一个NVE系综，系统的总能量应保持不变。

图 3（续）

## 3 代码清单

代码清单 2.1 展示了由 ChatGPT-4o 根据图 3 中给出的提示生成的 Python 代码。

```python
import os
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from matplotlib.animation import PillowWriter

def get_desktop_path():
    home = os.path.expanduser("~")  # 获取主目录
    desktop = os.path.join(home, 'Desktop')  # 将桌面路径附加到主目录路径
    return desktop

#### 常量
kB = 1.38064852e-23  # 玻尔兹曼常数 (J/K)
epsilon = 1.65e-21  # Lennard-Jones 势阱深度 (J)
sigma = 3.4e-10  # Lennard-Jones 势距离参数 (m)
mass = 6.63e-26  # 氩原子质量 (kg)
T = 300  # 温度 (K)
L = 10e-9  # 模拟框长度 (m)
num_particles = 100  # 粒子数量
dt = 2e-15  # 时间步长 (s)
num_steps = 5000  # 模拟步数

def initialize_positions(num_particles, L):
    """在FCC晶格中初始化粒子位置"""
    positions = np.zeros((num_particles, 2))
    num_cells_per_side = int(np.ceil(np.sqrt(num_particles)))
    cell_size = L / num_cells_per_side
    particle_idx = 0

    for i in range(num_cells_per_side):
        for j in range(num_cells_per_side):
            if particle_idx >= num_particles:
                break
            positions[particle_idx] = np.array([i * cell_size, j * cell_size])
            particle_idx += 1

    # 确保粒子不在盒子边缘
    positions += cell_size / 2
    return positions

def initialize_velocities(num_particles, T, mass):
    """初始化粒子速度以遵循麦克斯韦-玻尔兹曼分布"""
    velocities = np.random.normal(0, np.sqrt(kB * T / mass), (num_particles, 2))
    velocities -= np.mean(velocities, axis=0)  # 确保净动量为零
    return velocities

def compute_forces(positions):
    """使用Lennard-Jones势计算力和势能"""
    forces = np.zeros_like(positions)
    potential_energy = 0.0

    for i in range(len(positions)):
        for j in range(i + 1, len(positions)):
            r_ij = positions[i] - positions[j]
            r_ij -= L * np.round(r_ij / L)  # 应用周期性边界条件
            r2 = np.dot(r_ij, r_ij)
            if r2 < (3 * sigma) ** 2:  # 应用截断以节省计算
                r2_inv = sigma ** 2 / r2
                r6_inv = r2_inv ** 3
                r12_inv = r6_inv ** 2
                force_magnitude = 24 * epsilon * (2 * r12_inv - r6_inv) / r2
                forces[i] += force_magnitude * r_ij
                forces[j] -= force_magnitude * r_ij
                potential_energy += 4 * epsilon * (r12_inv - r6_inv)

    return forces, potential_energy

def velocity_verlet(positions, velocities, forces, dt):
    """执行速度韦尔莱积分的单步"""
    positions += velocities * dt + 0.5 * forces * dt ** 2 / mass
    positions = positions % L  # 应用周期性边界条件
    new_forces, potential_energy = compute_forces(positions)
    velocities += 0.5 * (forces + new_forces) * dt / mass
    return positions, velocities, new_forces, potential_energy

def run_simulation(num_particles, L, T, mass, dt, num_steps):
    positions = initialize_positions(num_particles, L)
    velocities = initialize_velocities(num_particles, T, mass)
    forces, potential_energy = compute_forces(positions)
    kinetic_energy = 0.5 * mass * np.sum(velocities ** 2)

    kinetic_energies = []
    potential_energies = []
    total_energies = []

    for step in range(num_steps):
        positions, velocities, forces, potential_energy = velocity_verlet(positions, velocities, forces, dt)
        kinetic_energy = 0.5 * mass * np.sum(velocities ** 2)
        total_energy = kinetic_energy + potential_energy

        kinetic_energies.append(kinetic_energy)
        potential_energies.append(potential_energy)
        total_energies.append(total_energy)

    return positions, kinetic_energies, potential_energies, total_energies

def plot_energies(kinetic_energies, potential_energies, total_energies, filename):
    plt.figure()
    plt.plot(kinetic_energies, label='动能')
    plt.plot(potential_energies, label='势能')
    plt.plot(total_energies, label='总能量')
    plt.xlabel('时间步')
    plt.ylabel('能量 (J)')
    plt.legend()
    plt.savefig(filename)
    plt.show()

def save_snapshot(positions, filename):
    plt.figure()
    plt.scatter(positions[:, 0], positions[:, 1])
    plt.xlim(0, L)
    plt.ylim(0, L)
    plt.xlabel('X 位置 (m)')
    plt.ylabel('Y 位置 (m)')
    plt.title('粒子位置')
    plt.savefig(filename)
    plt.show()

#### 测试1：周期性测试与动画
def test_periodicity(L):
    """通过检查单个原子是否重新进入盒子来测试周期性，并生成动画"""
    positions = np.array([[0, L/2]])  # 将粒子起始位置设在左边缘
    velocities = np.array([[1e4, 0]])  # 增加速度以加快移动
    fig, ax = plt.subplots()
    ax.set_xlim(0, L)
    ax.set_ylim(0, L)
    ax.set_xlabel('X 位置 (m)')
    ax.set_ylabel('Y 位置 (m)')
    particle, = ax.plot([], [], 'ro', markersize=12)

    def init():
        particle.set_data([], [])
        return particle,

    def update(frame):
        nonlocal positions, velocities
        forces = np.zeros_like(positions)  # 没有其他粒子，所以没有力
        positions, velocities, _, _ = velocity_verlet(positions, velocities, forces, dt)
        particle.set_data([positions[0, 0]], [positions[0, 1]])  # 以列表形式传递
        return particle,

    num_frames = int(L / (velocities[0, 0] * dt)) + 1  # 确保有足够的帧覆盖整个路径
    ani = animation.FuncAnimation(fig, update, frames=num_frames, init_func=init, blit=True)
    gif_path = os.path.join(get_desktop_path(), 'periodicity_test.gif')
    ani.save(gif_path, writer=PillowWriter(fps=30))
    plt.close(fig)
    print(f"周期性测试动画已保存为 {gif_path}")

#### 测试2：能量守恒测试与动画
def test_energy_conservation():
    """测试两个原子进行弹性碰撞的能量守恒，并生成动画"""
    v_initial = 1e5  # 原子的初始速度 (m/s)

    # 初始条件
    x1 = L / 4  # 原子1的初始位置 (m)
    x2 = 3 * L / 4  # 原子2的初始位置 (m)
    v1 = v_initial  # 原子1的初始速度 (m/s)
    v2 = -v_initial  # 原子2的初始速度 (m/s)

    # 用于存储位置和能量的列表
    positions1 = []
    positions2 = []
```

kinetic_energies = []

#### 模拟循环
for step in range(num_steps):
    # 更新位置
    x1 += v1 * dt
    x2 += v2 * dt

    # 检查碰撞并更新速度
    if x1 >= x2:
        v1, v2 = v2, v1

    # 保存位置和能量
    positions1.append(x1)
    positions2.append(x2)
    kinetic_energy = 0.5 * mass * (v1**2 + v2**2)
    kinetic_energies.append(kinetic_energy)

    # 在边界处反射原子（与墙壁的弹性碰撞）
    if x1 < 0 or x1 > L:
        v1 = -v1
    if x2 < 0 or x2 > L:
        v2 = -v2

#### 创建动画
fig, ax = plt.subplots()
ax.set_xlim(0, L)
ax.set_ylim(0, L)
ax.set_xlabel('X 位置 (m)')
ax.set_ylabel('Y 位置 (m)')

line1, = ax.plot([], [], 'ro', label='原子 1')
line2, = ax.plot([], [], 'bo', label='原子 2')

def init():
    line1.set_data([], [])
    line2.set_data([], [])
    return line1, line2

def update(frame):
    # 使用序列而非单个值进行更新
    line1.set_data([positions1[frame]], [L / 2])
    line2.set_data([positions2[frame]], [L / 2])
    return line1, line2

ani = animation.FuncAnimation(fig, update, frames=num_steps, init_func=init, blit=True)

#### 使用 PillowWriter 将动画保存为 GIF
desktop_path = os.path.join(os.path.expanduser("~"), "Desktop")
gif_path = os.path.join(desktop_path, "atomic_collision_simulation.gif")
ani.save(gif_path, writer='pillow', fps=60)

plt.show()

print(f"模拟完成。GIF 已保存至：{gif_path}")

#### 主模拟循环
positions = initialize_positions(num_particles, L)
velocities = initialize_velocities(num_particles, T, mass)
forces, potential_energy = compute_forces(positions)

#### 保存初始快照
save_snapshot(positions, os.path.join(get_desktop_path(), 'initial_snapshot.png'))

kinetic_energies = []
potential_energies = []
total_energies = []

for step in range(num_steps):
    positions, velocities, forces, potential_energy = velocity_verlet(positions, velocities, forces, dt)
    kinetic_energy = 0.5 * mass * np.sum(velocities ** 2)
    total_energy = kinetic_energy + potential_energy

    kinetic_energies.append(kinetic_energy)
    potential_energies.append(potential_energy)
    total_energies.append(total_energy)

#### 绘制能量图
plot_energies(kinetic_energies, potential_energies, total_energies, os.path.join(get_desktop_path(), 'energy_plot.png'))

#### 保存最终快照
save_snapshot(positions, os.path.join(get_desktop_path(), 'final_snapshot.png'))

#### 打印最终能量
print(f"最终动能：{kinetic_energies[-1]}")
print(f"最终势能：{potential_energies[-1]}")
print(f"最终总能量：{total_energies[-1]}")

#### 运行带有动画的额外测试
test_periodicity(L)
test_energy_conservation()

代码清单 2.1 由 ChatGPT-4o 生成的用于求解氩气二维分子动力学模拟的代码

ChatGPT-4o 的输出并不能保证生成的代码能毫无缺陷地运行。因此，彻底的测试是必不可少的。

## 4 验证测试

接下来，将进行两个相当基础的测试。它们基于一个单原子系统来检查周期性边界条件，以及一个双原子系统来定量检查能量守恒。

### 4.1 周期性边界条件测试

图 4 显示了一个原子从左向右移动的轨迹（在恒定时间增量 Δt 下的快照）；一旦它通过右侧边缘的周期性边界离开该模拟盒，它会同时重新进入模拟盒，如第二个窗口所示。图 4 底部的图显示了整个过程对应的动能；在整个长度为盒子尺寸两倍的轨迹上，动能值保持恒定，这验证了（动能）守恒，并隐含地验证了速度恒定。

总之，该测试验证了周期性边界条件在分子动力学模拟中的正常功能。

![](img/2c3862d08f86317d19b10d042ed1853d_56_0.png)

图 4 分子动力学模拟的周期性边界条件测试显示，当原子从左向右穿过周期性边界时，动能保持恒定

### 4.2 双原子碰撞——势能与动能的相互作用

图 5 显示了能量守恒测试的设置。在尺寸为 $L = 10$ nm 的模拟盒中，只有两个原子（在 $t_0 = 0$ 时的初始位置：$x_1(t_0) = L/6$，$x_2(t_0) = 5L/6$，且 $|x_2(t_0) - x_1(t_0)| \geq r_{\text{cutoff}}$），它们以相同的速度在同一直线上相向飞行，因此速度矢量符号相反（初始速度 $\mathbf{v}_1(t_0) = -\mathbf{v}_2(t_0)$，$|\mathbf{v}_1(t_0)| = 10^4$ m/s）。在图 5 的左图和右图中，动能将达到最大值，因为两个粒子由于它们之间的吸引力和排斥力而以一定的速度运动。而在图 5 的中间图中，势能达到最大值。然而，为了使

![](img/2c3862d08f86317d19b10d042ed1853d_57_0.png)

这种效应在 $\Delta t = 2 \times 10^{-15}$ s 的兼容范围内发生，LJ 势中的参数 $\sigma$ 已比表 1 中列出的氩值增加了一个数量级，达到 $3.4 \times 10^{-9}$。

对于此设置，我们还测试了初始能量的正确计算；对于 $|\boldsymbol{x}_2(t_0) - \boldsymbol{x}_1(t_0)| \geq r_{\text{cutoff}}$，$t_0$ 时的势能为零，$E_{\text{pot}}(t_0) = 0$。初始动能根据 $v_0 = |\boldsymbol{v}_1(t_0)| = |\boldsymbol{v}_2(t_0)| = 10^4$ m/s 和氩原子的质量（见表 1）计算如下：

$$E_{\text{kin}}^{\text{calc}}(t_0) = 2 \cdot \frac{1}{2} m v_0^2 = 6.629999999999994 \times 10^{-18}\text{J} = E_{\text{tot}}(t_0). \qquad (6)$$

手动计算的 $E_{\text{kin}}^{\text{calc}}(t_0)$ 值与代码计算的值 $E_{\text{kin}}(t_0) = 6.630605061255307 \times 10^{-18}\text{J}$ 存在微小偏差。

### 4.3 多原子系统中的能量守恒

图 6 显示了 100 原子系统在前 5000 个时间步长内的能量。虽然动能和势能之和显示出一些散射，但它们加起来是一个恒定的总能量（$4.0592186387714405 \times 10^{-19}$ J），表明能量守恒。

请注意，系统从一个规则的几何设置开始，其中原子位于如图 2 所示的具有正方形单元的网格节点上。正是模拟开始时的非均匀速度分布，驱动系统在 5000 个时间步长后演变成如图 7 所示的非均匀原子分布。

## 5 讨论

在处理提示和生成代码时观察到的一些重要方面包括：

- **程序的完整性：** 通常，聊天机器人（ChatGPT-4 和 ChatGPT-4o）会考虑提示中提供的所有细节。但有时它会忽略提示的某些部分。通常，代码中的一些变量最初未定义。解决这个问题的方法是，用粗体字符提及提示的这些部分，并坚持要求聊天机器人不要忘记该部分。
- **短期记忆能力：** 通常，像 ChatGPT-4o 这样的最新聊天机器人倾向于具有长期记忆，因为它们在很长一段时间内都能按预期生成代码输出。但在某个点之后，聊天机器人往往会遗漏代码的某些部分，并生成甚至未在提示中提及的输出。因此，我们必须编写非常具体的提示，说明要使用的方程、常数、初始变量、时间积分方法和输出绘图。

![](img/2c3862d08f86317d19b10d042ed1853d_59_0.png)

**图 6** 100 原子系统的能量与时间步长数的关系表明总能量守恒，而动能和势能显示出波动

- **可重复性：** 如果我们将报告中的相同提示插入聊天机器人，输出代码可能与本报告中给出的相似，但不会完全相同。因为聊天机器人的结果不一致。代码的基本算法将相同，但会有一些微小的变化。像 ChatGPT-4o 这样的最新版本聊天机器人将生成与本报告中给出的非常相似的代码。
- **可靠性：** 聊天机器人生成的最终代码只有在优化提示后，其结果才是可靠的。与旧版本（如 ChatGPT-4）相比，像 GPT-4o 这样的最新版本生成的代码将更可靠。
- **幻觉：** 聊天机器人中的幻觉指的是聊天机器人生成事实不正确、毫无意义或完全捏造的响应的情况，尽管这些响应是以明显的自信传递的。在某些情况下，我们遇到了一些轻微的幻觉，这些幻觉可以很容易地纠正。因此，我们可以说聊天机器人中会发生轻微或低级别的幻觉。
- **经验教训：** 我们学到的主要教训是，如果我们需要与研究文章匹配的精确且一致的结果，提示应该非常优化。因此，即使是微小的信息也必须添加到提示中，以便它能够完美运行而没有任何不合逻辑的错误。输出的质量和正确性主要取决于提示。因此，提示应该是具体的、精炼的和优化的。

![](img/2c3862d08f86317d19b10d042ed1853d_60_0.png)

图 7 氩气分子动力学模拟中，时间步长为5000后的异质原子分布

## 6 结论

本章的主要目标是为ChatGPT-4o构建一个提示词，以生成用于模拟氩气等惰性气体二维分子动力学的Python代码。为提供背景，文中介绍了分子动力学模拟的构建模块，包括牛顿运动方程、Lennard-Jones (12-6) 对势、统计系综以及用于积分牛顿第二定律的速度Verlet算法。代码结构通过描述性伪代码进行了说明。生成的Python代码通过一系列测试成功评估；验证了周期性边界条件的功能，并观察到两个原子碰撞时的能量守恒及其向动能和势能的动态分解。总之，在少量人工干预下，ChatGPT-4o展示了其生成准确可靠的惰性气体分子动力学模拟代码的能力。

## 参考文献

1. D. Frenkel, B. Smit, “Understanding molecular simulation: from algorithms to applications”, Elsevier, 2023. https://doi.org/10.1016/B978-0-12-267351-1.X5000-7.
2. E.B. Tadmor, R.E. Miller, “Modeling materials: continuum, atomistic and multiscale techniques”, Cambridge University Press, 2011. https://doi.org/10.1017/CBO978113903582.
3. J.M. Haile, “Molecular dynamics simulation: elementary methods”, John Wiley & Sons, Inc., 1992. https://doi.org/10.1016/0166-1280(93)87060-q.
4. R. LeSar, “Introduction to computational materials science: fundamentals to applications”, Cambridge University Press, 2013. https://doi.org/10.1017/cbo9781139033398.

# 晶粒生长的相场建模

Rahul Narkhede 和 Bernhard Eidel

**摘要** 在本章中，为GPT-4（ChatGPT Plus）布置的任务是生成一个用于通过相场法模拟晶粒生长的Python代码。具体而言，使用有限差分法和显式欧拉前向时间步进方案，在二维中求解具有合适自由能泛函的非守恒Allen-Cahn方程。通过为GPT-4设计特定的提示词，生成的Python代码能够求解任意广义初始化下的相场方程。为此，考虑了两种初始晶粒结构变体：(i) 嵌入在较大晶粒中的球形晶粒，以及 (ii) 基于Voronoi镶嵌的初始结构。讨论了提示词设计、代码验证和结果测试等关键方面。

## 1 引言

多晶固体的晶粒是影响大多数物理性质（如耐腐蚀性、热导率和电导率，以及主要是机械性能，如强度、延展性和韧性）的基本因素。通常，机械性能取决于平均晶粒尺寸和晶粒尺寸分布。因此，研究晶粒演化成为计算材料科学的关键部分。

晶粒界面（即晶界）处的局部能量高于晶粒内部的相应能量。界面处的这种额外能量证明了移动晶界以最小化总自由能的热力学驱动力。晶界的这种运动导致晶粒生长，这意味着其他晶粒的收缩。

在介观尺度上，已应用了不同的计算模型，如蒙特卡洛Potts模型[1]、Surface Evolver[2]、前沿追踪法[3]和元胞自动机[4]。随着晶粒数量的增加，由于需要追踪单个晶界并对其演化应用特定的本构关系，计算成本变得相当高。因此，相场（PF）建模是一种通过将界面描述为连续而非尖锐来降低计算成本的潜在方法。已提出了几种用于晶粒生长动力学的PF模型。这里我们基于文献[5]中的例子，介绍PF建模在晶粒生长模拟中的应用。

在本研究中，我们采用了Fan和Chen[6]的晶粒生长模型。在该模型中，每个晶粒由一个序参量$\eta_i$描述，对于指定的晶粒其值为1，对于所有其他晶粒其值为0。序参量的演化由非守恒Allen-Cahn方程描述，形式为

$$\frac{\partial \eta_i}{\partial t} = -L_i \frac{\delta F}{\delta \eta_i} \qquad (1)$$

对于$i = 1, 2, \ldots, N$个晶粒，其中$L_i$是迁移率系数，$\delta$是变分符号，$F$是自由能泛函，由下式给出

$$F = \int_V \left[ f(\eta_1, \eta_2, \ldots \eta_N) + \sum_{i} \frac{\kappa_i}{2} |\nabla \eta_i|^2 \right] dv, \qquad (2)$$

其中$f$是局部自由能密度，$\kappa_i$是梯度能系数。Fan和Chen模型[6]中给出的与取向无关的$f$的具体形式为，

$$f(\eta_1, \eta_2, \ldots \eta_N) = \sum_{i} \left( -\frac{A}{2} \eta_i^2 + \frac{B}{4} \eta_i^4 \right) + \sum_{i} \sum_{i \neq j} \eta_i^2 \eta_j^2, \qquad (3)$$

其中$A$和$B$是正常数。控制数值实现的演化方程为

$$\frac{\partial \eta_i}{\partial t} = -L_i \left( -A\eta_i + B\eta_i^3 + 2\eta_i \sum_{i \neq j} \eta_j^2 - \kappa_i \nabla^2 \eta_i \right). \qquad (4)$$

方程(4)中的拉普拉斯算子使用有限差分（FD）方法的五点模板近似，由下式给出，

$$(\nabla^2 \eta)_{i,j} = \frac{\eta_{i+1,j} + \eta_{i-1,j} + \eta_{i,j+1} + \eta_{i,j-1} - 4\eta_{i,j}}{h^2} \qquad (5)$$

对于网格间距$h = h_x = h_y$。时间积分使用显式欧拉时间步进方案进行，因此我们得到以下离散化表达式

晶粒生长的相场建模

57

> $$\frac{\partial \eta_i}{\partial t} = \frac{\eta_i^{n+1} - \eta_i^n}{\Delta t} = -L\left( -A\eta_i^n + B(\eta_i^n)^3 + 2\eta_i^n \sum_{i \neq j}^N (\eta_j^n)^2 - \kappa_i \nabla^2 \eta_i^n \right)$$ (6)

对于$i = 1, 2, ..., N$个晶粒，其中$\eta_i^{n+1} = \eta_i(t_{n+1})$，$\eta_i^n = \eta_i(t_n)$，且$\Delta t = t_{n+1} - t_n$。
在描述模型的方程中，$\eta$是无量纲的，$L$的量纲为$[L^2T^{-1}]$，$\kappa_i$的量纲为$[ML^2T^{-2}]$，$F$具有能量量纲$[ML^2T^{-2}]$，$f$具有能量密度量纲$[ML^{-1}T^{-2}]$。模型的所有变量在模拟中均以无量纲形式处理。

## 2 提示词

基于上述方程的PF方法的数值实现是使用GPT-4在GPT Plus上生成的Python代码完成的（为方便起见，下文简称GPT-4）。通过将问题分解为具有明确指令和参数的子任务，应用了提示词工程实践。整体提示词分为四个主要步骤：

- 系统
- 上下文
- 数值实现的具体指令
- 初始化案例
  - 案例 I：理想晶粒生长
  - 案例 II：基于Voronoi镶嵌的初始化

### 2.1 系统

系统提示词的主要目的是让聊天机器人采用一个对广泛领域具有上下文理解并保持所有响应一致性的角色。此外，系统提示词也可用于获得特定的编程风格。我们还通过提供这样的系统提示词来强制聊天机器人提供无错误的代码。
针对图1所示的提示词，ChatGPT 4提到了PF方法的应用。它进一步阐述了PF方法的一些数学方面，例如其对微分方程的依赖性、常用的数值方法、随机晶粒结构的初始化、Matplotlib的使用以及评估结果的可能方法。它还给出了一个通用示例任务，并简要解释了所涉及的步骤。这个响应表明，大型语言模型认可了该角色，并且理解了PF方法。

### 2.2 *上下文*

我们问题设置的模型描述在上下文提示中提供。它包含了引言中提到的具体方程。观察发现，以$\mathrm{L}\mathrm{T}_{\mathrm{E}}\mathrm{X}$格式提供PF模型的方程(1)、(2)和(3)，确保了代码实现中的数学正确性。
ChatGPT 4在对图2中提示的响应中，清晰地理解了方程的各项。它首先提到了Allen-Cahn方程的一些应用。然后解释了各项，即序参量$\eta_i$、迁移率系数$L_i$、自由能$F$、梯度能系数$\kappa_i$和局部自由能密度$f$。它复现了提供的方程，然后简要介绍了模拟方法，并给出了数值方法的建议及其可能的局限性。

### 2.3 *数值实现的具体说明*

现在，在图3所示的简洁提示中提供了具体说明。为了获得可用于任何类型初始化域的Python代码，我们首先考虑一个矩形域，其中包含随机位置、半径在指定范围内的圆形晶粒。其动机是将此生成的相场方法代码用于其他修改后的初始化，例如Voronoi镶嵌。

#### 提示 2

我们将使用PF建模进行晶粒生长演化。首先理解以下模型。
模型描述：我们有一个基于PF方法的晶粒生长模型。序参量的演化由Allen-Cahn方程给出：

$$\frac{\partial \eta_i}{\partial t} = -L_i \frac{\delta F}{\delta \eta_i}$$

其中，$\eta_i$是第$i$个晶粒的序参量，$L_i = 5.0$是迁移率系数，$F$是自由能。'Fan and Chen'自由能函数：

$$F = \int_V \left[ f(\eta_1, \eta_2, \dots \eta_N) + \sum_i \frac{\kappa_i}{2} |\nabla \eta_i|^2 \right] dv$$

其中，$\kappa_i = 0.1$是晶粒的梯度能系数，$f$是局部自由能密度。$f$的具体形式为：

$$f(\eta_1, \eta_2, \dots \eta_N) = \sum_i \left( -\frac{A}{2} \eta_i^2 + \frac{B}{4} \eta_i^4 \right) + \sum_i \sum_{i \neq j} \eta_i^2 \eta_j^2$$

，其中$A = B = 1$。

**图 2** 上下文提示，提供了问题中使用的PF模型的详细信息，具体方程以$\LaTeX$格式书写

已注意使说明清晰准确，以限制ChatGPT 4自行做出任何假设。说明中强调了所需输出的维度。例如，初始化的序参量应存储在维度为$(Nx, Ny, ngrains)$的数组中，其中$(Nx, Ny)$指定网格大小，$ngrains$是晶粒数量。时间步进的离散化方程(4)也以$\LaTeX$格式提供，以确保其代码实现的数学正确性（图3）。

#### 提示 3

你已经理解了前一个提示中提供的晶粒生长PF模型。现在你可以按照以下说明进行数值实现。

1) **初始化**：大小为Nx = Ny = 64的矩形网格，网格间距dx = dy = 0.5。用圆形晶粒初始化域。每个晶粒以域内的随机点为中心，半径在[14, 24]之间。考虑3个晶粒。每个晶粒的序参量由形状为(Nx, Ny, ngrains)的数组初始化，其中ngrains是晶粒数量。每个形状为(Nx, Ny)的第i个二维子数组指定了第i个晶粒在所有网格点上的序参量。所有落在第i个晶粒内的网格点的序参量为1.0。该晶粒外的所有点的序参量为0.0。

2) **数值实现**：考虑周期性边界条件。对域的右边缘应用Neumann边界条件，以阻碍晶粒生长。时间积分使用显式欧拉前向时间步进方案进行。因此我们得到以下离散化表达式。

$$\frac{\partial \eta_i}{\partial t} = \frac{\eta_i^{n+1} - \eta_i^n}{\Delta t} = -L \left( -A \eta_i^n + B(\eta_i^n)^3 + 2\eta_i^n \sum_{i \neq j}^N (\eta_j^n)^2 - \kappa_i \nabla^2 \eta_i^n \right)$$

对于$i = 1, 2, ..., N$个晶粒。使用有限差分法的五点模板近似拉普拉斯算子。精确计算能量的导数。使用时间步长dt = 0.005，步数nsteps = 100。确保序参量不超过范围[0.0001, 0.999]。在每个时间步迭代中，计算每个晶粒的体积分数。要计算晶粒的体积分数，对网格上的所有序参量求和，然后将总和除以域的面积。存储所有晶粒随时间变化的体积分数。如果一个晶粒的体积分数小于阈值0.001，则认为其已消亡，并在后续时间迭代中跳过。检查每个晶粒的此条件，并通过一个由0和1组成的列表跟踪其状态，其中1表示该晶粒仍然存在。将此数值实现封装在函数'phase_field_evolve'中，该函数输出一个长度等于nsteps的列表'eta_hist'。'eta_hist'的每个第k个元素是一个形状为(Nx, Ny, ngrains)的数组，指定了在第k个时间点所有ngrains个晶粒在所有网格点上的序参量。函数'phase_field_evolve'还输出随时间存储的体积分数和晶粒状态列表。

3) **计算面积分数**：对于'eta_hist'中形状为(Nx, Ny, ngrains)的第k个元素，遍历对应于第i个晶粒的每个(Nx, Ny)二维子数组。在每个二维子数组中，检查所有网格点的eta值是否大于阈值0.5。计算eta值大于此阈值的网格点数量。将此计数除以网格面积'Nx*Ny'。这就是第i个晶粒的面积分数。存储每个第i个晶粒在所有时间步的此面积分数值。稍后使用此数据绘制晶粒的面积分数图。

4) **可视化：** 我们希望在一个图中绘制所有晶粒在每个对应时间点的生长情况。通过以下步骤实现。对于'eta_hist'中形状为(Nx, Ny, ngrains)的第k个元素，将所有形状为(Nx, Ny)的二维子数组相加。对所有时间步执行此操作，并将结果缩放后的二维数组存储在列表中。我们使用此二维数组列表，为所有时间点（这些时间点是用户输入的整数'nprint'的倍数）绘制使用'viridis'颜色映射的热图。创建一个函数来制作动画，以可视化随时间变化的晶粒生长。在动画中包含颜色条。

5) **验证：** 绘制步骤3中计算的面积分数随时间变化的图，针对所有晶粒。

**图 3** 包含数值实现具体说明的提示，作为一个一次性提示提供

**用于晶粒生长模拟伪代码生成的提示**
基于前一个提示中提供的说明和步骤，并使用模型描述中的方程，提供晶粒生长模拟的算法，并使用algorithm环境将其输出为LaTeX代码。

**图 4** 基于提供的具体说明生成晶粒生长模拟伪代码的提示

ChatGPT 4处理响应的时间相对较长，并表明它正在分析其代码。完成后，它生成面积分数随时间步变化的图作为验证输出。这表明GPT 4在响应之前分析其生成的代码，并在其响应中添加了生成的代码输出图。生成的Python代码如代码清单3.1所示。

序参量的更新，即随时间步的晶粒生长，是通过图4所示提示生成的算法2中提到的操作进行的。

### 算法 2：使用相场法和欧拉前向法进行晶粒生长模拟

**数据：** 初始相场 $\eta_i(x, y, t = 0), i = 1, \dots, N$；
参数：$A = 1, B = 1, \kappa_i$，其中 $i = 1, \dots, N$；
网格尺寸 $Nx, Ny$；网格间距 $\Delta x, \Delta y$；
时间步长 $\Delta t$；总模拟时间 $T = nsteps \times \Delta t$；
晶粒数量 $ngrains = 3$。
**结果：** 相场演化 $\eta_i(x, y, t)$，其中 $t \in [0, T]$，体积分数随时间变化，晶粒状态。

```
1 初始化：设置 $t \leftarrow 0$；
2 创建尺寸为 $Nx \times Ny$、间距为 $\Delta x$ 和 $\Delta y$ 的网格；
3 初始化 $ngrains$，并对每个晶粒 $i$，在晶粒内部设置序参量 $\eta_i(x, y) = 1.0$，外部设置为 $0.0$；
4 当 $t < T$ 时执行
5 | 对每个网格点 $(x, y)$ 执行
6 | | 对每个晶粒 $i = 1, \dots, N$ 执行
7 | | | 使用有限差分计算拉普拉斯算子 $\nabla^2 \eta_i$：
8 | | | $$\nabla^2 \eta_i = \frac{1}{\Delta x^2} \left( \eta_i(x + \Delta x, y) + \eta_i(x - \Delta x, y) + \eta_i(x, y + \Delta y) + \eta_i(x, y - \Delta y) - 4\eta_i(x, y) \right)$$
9 | | | 使用显式欧拉方法更新序参量：
| | | $$\eta_i^{n+1} = \eta_i^n + \Delta t L \left( -A\eta_i^n + B(\eta_i^n)^3 + 2\eta_i^n \sum_{j \neq i}^N (\eta_j^n)^2 - \kappa_i \nabla^2 \eta_i^n \right)$$
10 | | | 对 $\eta_i^{n+1}$ 施加边界约束，使其保持在 $[0.0001, 0.999]$ 范围内；
11 | | 结束
12 | 结束
13 对每个晶粒 $i = 1, \dots, N$ 执行
14 | 计算体积分数，即所有网格点上 $\eta_i^{n+1}$ 的总和除以面积 $Nx \times Ny$；
15 | 如果体积分数 $< 0.001$ 则
16 | | 在 grain_status 列表中将晶粒 $i$ 标记为消亡；
17 | 结束
18 结束
19 将所有晶粒的 $\eta_i^{n+1}$ 存储到 eta_hist 中；
20 应用边界条件；
21 更新时间：$t \leftarrow t + \Delta t$；
22 结束
23 后处理：分析最终的相场分布 $\eta_i(x, y, t = T)$；
24 输出：$\eta_{hist}$，体积分数随时间变化，晶粒状态。
```

### 2.4 初始化案例

到目前为止从提示中获得的 Python 代码与两种不同的初始化方式一起使用。第一种理想晶粒生长案例用于验证相场法的 Python 代码。第二种案例基于 Voronoi 镶嵌作为初始域，代表了材料科学中的一种通用应用。

#### 2.4.1 案例 I：理想晶粒生长

理想晶粒生长是正常晶粒生长的一个特例，其中晶界运动仅由晶界的局部曲率驱动。这里考虑一个嵌入在大晶粒中的球形晶粒（图 5）。

#### 2.4.2 案例 II：Voronoi 镶嵌

为了更通用地应用生成的相场法代码，域通过 Voronoi 镶嵌进行初始化。首先，生成一个基于随机种子的通用 Voronoi 镶嵌并初始化序参量。接下来，对其进行修改，以获得具有单元尺寸梯度的 Voronoi 镶嵌。提供了具体的说明来初始化序参量，以消除任何差异。

> **提示 4**
> 根据以下说明提供一个 Python 函数。使用以下说明初始化序参量 etas。尺寸为 Nx = Ny = 64 的矩形网格，网格间距 dx = dy = 0.5。我们希望初始化一个嵌入在另一个大晶粒（尺寸为矩形网格）中的圆形晶粒。半径为 14dx 的圆形晶粒位于网格中心。晶粒 1 是较大的晶粒，晶粒 2 是嵌入的圆形晶粒。每个晶粒的序参量通过形状为 (Nx, Ny, ngrains) 的数组初始化，其中 ngrains = 2 是晶粒数量。每个第 i 个形状为 (Nx, Ny) 的二维子数组指定了第 i 个晶粒在所有网格点上的序参量。
> **晶粒 1 的初始化：** 晶粒 1 在矩形网格上的序参量初始化为 1。但所有落在嵌入圆形晶粒半径内的点的序参量为 0。
> **晶粒 2 的初始化：** 晶粒 0 在矩形网格上的序参量初始化为 0。但所有落在嵌入圆形晶粒半径内的点的序参量为 1。

图 5 理想晶粒生长初始化的提示

提示 5
在尺寸为 32x32 的域中创建 Voronoi 镶嵌。考虑 25 个晶粒。确保周期性边界条件。将任何靠近域边界的 Voronoi 单元扩展到域边界，使得域完全被 Voronoi 单元填充。绘制 Voronoi 镶嵌。
创建此 Voronoi 镶嵌后，在位于修剪后的 Voronoi 镶嵌域内的晶粒中初始化相场法的序参量。遵循以下步骤。

- 1. 输入：来自生成的 Voronoi 镶嵌的 Voronoi 镶嵌及其数据。创建尺寸为 64 x 64、网格间距为 0.5 的矩形网格。
- 2. 初始化序参量：创建一个数组来存储每个晶粒在每个网格点上的序参量值。创建一个维度为 (64, 64, ngrains) 的数组，其中 'ngrains' 是晶粒数量，即 Voronoi 单元的数量。
- 3. 对于每个晶粒，遍历所有网格点。对于 64x64 网格中的每个网格点 (i, j)，使用镶嵌确定对应的 Voronoi 单元。
- 4. 如果点在 Voronoi 单元内，则将该点的序参量设置为 1.0。如果网格点在 Voronoi 单元外，则将该点的序参量设置为 0.0。
- 5. 对 Voronoi 镶嵌中的所有晶粒重复此操作。提供维度为 (64, 64, ngrains) 的最终序参数组。

提示 6
使用强烈递减的泊松点过程修改先前的 Voronoi 镶嵌和序参量初始化。晶粒尺寸的梯度应易于察觉。确保最终的 etas 数组具有与输入相同数量的晶粒。

图 6 基于 Voronoi 镶嵌初始化的提示

## 3 生成的代码清单和结果

本节提供了响应第 2 节中提到的提示而生成的 Python 代码及其输出图，显示了晶粒生长演化。

### 3.1 具有随机分布圆形晶粒的矩形域

提示 3 后生成的代码显示在代码清单 3.1 中。其中，步数已手动调整以适应晶粒演化的目标时间段。

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation

#### Parameters
Nx, Ny = 64, 64  # Grid size
dx, dy = 0.5, 0.5  # Grid spacing
ngrains = 3  # Number of grains
L = 5.0  # Mobility coefficient
A = B = 1  # Free energy parameters
kappa = 0.1  # Gradient energy coefficient
dt = 0.005  # Time step
nsteps = 1000  # Number of steps
threshold = 0.5  # Threshold for area fraction
radius_range = (7, 14)  # Range of radii for the grains
volume_fraction_threshold = 0.001  # Threshold for grain existence

#### Initialize the domain with circular grains
def initialize_grains(Nx, Ny, ngrains, radius_range):
    eta = np.zeros((Nx, Ny, ngrains))
    centers = np.random.rand(ngrains, 2) * np.array([Nx, Ny])
    radii = np.random.randint(radius_range[0], radius_range[1], ngrains)
    
    for i in range(ngrains):
        for x in range(Nx):
            for y in range(Ny):
                if (x - centers[i, 0])**2 + (y - centers[i, 1])**2 <= radii[i]**2:
                    eta[x, y, i] = 1.0
    return eta

#### Function to approximate Laplacian using a five-point stencil
def laplacian(eta, dx, dy):
    laplace_eta = (np.roll(eta, -1, axis=0) + np.roll(eta, 1, axis=0) - 2 * eta) / dx**2 + \
                  (np.roll(eta, -1, axis=1) + np.roll(eta, 1, axis=1) - 2 * eta) / dy**2
    return laplace_eta

#### Phase field model evolution function
def phase_field_evolve(Nx, Ny, ngrains, dt, nsteps, eta_initial):
    eta_hist = [eta_initial]
    volume_fractions = np.zeros((nsteps, ngrains))
    grain_status = np.ones((nsteps, ngrains))

    for step in range(nsteps):
        eta_next = eta_hist[-1].copy()
        for i in range(ngrains):
            if grain_status[step-1, i] == 0:  # Skip extinct grains
                continue
            eta_i = eta_hist[-1][:, :, i]
            sum_eta_squared = sum([eta_hist[-1][:, :, j]**2 for j in range(ngrains) if j != i])
            laplace_eta_i = laplacian(eta_i, dx, dy)

            # Discretized Allen-Cahn equation
            d_eta_dt = -L * (-A * eta_i + B * eta_i**3 + 2 * eta_i * sum_eta_squared - kappa * laplace_eta_i)
            eta_next[:, :, i] += d_eta_dt * dt

            # Enforce bounds on order parameters
            eta_next[:, :, i] = np.clip(eta_next[:, :, i], 0.0001, 0.999)

            # Calculate volume fraction
            volume_fraction = np.sum(eta_next[:, :, i]) / (Nx * Ny)
            volume_fractions[step, i] = volume_fraction
            if volume_fraction < volume_fraction_threshold:
                grain_status[step, i] = 0  # Mark grain as extinct

        eta_hist.append(eta_next)

    return eta_hist, volume_fractions, grain_status

#### Function to compute area fraction for each grain at each time step
def compute_area_fraction(eta_hist, Nx, Ny, threshold):
    area_fractions = np.zeros((len(eta_hist), ngrains))

    for step, eta in enumerate(eta_hist):
        for i in range(ngrains):
            eta_i = eta[:, :, i]
            area_fraction = np.sum(eta_i > threshold) / (Nx * Ny)
            area_fractions[step, i] = area_fraction

    return area_fractions

#### Initialize grains
eta_initial = initialize_grains(Nx, Ny, ngrains, radius_range)

#### Run the phase field evolution
```

晶粒生长的相场建模

67

```python
eta_hist, volume_fractions, grain_status = phase_field_evolve(Nx, Ny, ngrains, dt, nsteps, eta_initial)

#### 计算面积分数
area_fractions = compute_area_fraction(eta_hist, Nx, Ny, threshold)

#### 绘制每个晶粒的面积分数随时间变化的图
plt.figure(figsize=(10, 6))
for i in range(ngrains):
    plt.plot(np.arange(nsteps + 1), area_fractions[:, i], label=f'Grain {i+1}')
plt.xlabel('Time step')
plt.ylabel('Area fraction')
plt.title('Area fraction vs. Time for each grain')
plt.legend()
plt.show()

#### 创建动画函数是在单独的提示响应中生成的，仅做了微小修改。
from matplotlib.colors import Normalize

import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from matplotlib.colors import Normalize

def create_animation_with_colorbar(eta_hist, interval=100, nprint=10):
    """
    创建一个动画，可视化随时间变化的晶粒生长，并带有颜色条，
    使用eta值的平方和，并确保安全的归一化。

    参数:
    - eta_hist: 一个numpy数组列表，每个数组表示系统在给定时间步的状态。
    - interval: 帧之间的时间间隔（毫秒）。
    - nprint: 更新动画的时间步间隔。

    返回:
    - anim: Matplotlib动画对象。
    """
    fig, ax = plt.subplots()
    ax.set_title('Grain Growth Over Time')

    # 计算初始帧的eta值平方和并归一化
    data = np.sum(eta_hist[0]**2, axis=2)
    max_val = np.max(data) if np.max(data) != 0 else 1  # 避免除以零
    data_normalized = data / max_val
    im = ax.imshow(data_normalized, animated=True, cmap='viridis', norm=Normalize(vmin=0, vmax=1))

    # 创建颜色条
    fig.colorbar(im, ax=ax)

    def update(frame):
        """
        更新动画的绘图，对每帧数据进行归一化。
        """
        new_data = np.sum(eta_hist[frame]**2, axis=2)
        max_val = np.max(new_data) if np.max(new_data) != 0 else 1  # 避免除以零
        new_data_normalized = new_data / max_val
        im.set_array(new_data_normalized)
        return (im,)

    anim = animation.FuncAnimation(fig, update, frames=range(0, len(eta_hist), nprint), interval=interval, blit=True)

    return anim

#### 此函数已准备好按照代码片段底部的注释使用。
#### 使用示例（假设eta_hist已计算）：
anim = create_animation_with_colorbar(eta_hist, interval=50, nprint=10)
#### 在Jupyter Notebook中显示：
from IPython.display import HTML
HTML(anim.to_html5_video())

#### 将动画保存为文件（取消注释并在本地环境中使用）：
#### anim.save('grain_growth_with_colorbar.mp4', writer='ffmpeg', dpi=300)
```

**代码清单 3.1** 由ChatGPT 4在提示3后生成的代码。该代码包括根据提示3中指定的步骤进行的域初始化和数值实现。

代码的输出创建了所有晶粒的面积分数随时间变化的图以及晶粒生长的动画。创建动画的函数经过微小修改，以生成更清晰的动画并添加颜色条。该代码还生成了一个维度为 ($Nx, Ny, ngrains$) 的数组列表，用于存储所有时间点上所有晶粒在网格上的序参量。此外，跟踪的晶粒状态、面积分数和体积分数也作为输出获得。这里，晶粒生长演化的初始状态（$t = 0$）、中间状态（$t = nsteps/2 \cdot dt$）和最终状态（$t = nsteps \cdot dt$）如图7所示。这里的最终状态指的是模拟所考虑的时间间隔的结束。

![](img/2c3862d08f86317d19b10d042ed1853d_76_0.png)

### 3.2 理想晶粒生长

使用提示4生成了具有理想晶粒生长初始化的案例I。生成的初始化序参量被用于代码清单3.1中列出的相场方法代码。

```python
import numpy as np
import matplotlib.pyplot as plt

def initialize_ideal_grain_growth(Nx, Ny, dx, dy,
    radius_factor, ngrains=2):
    """
    初始化理想晶粒生长的序参量，
    其中一个圆形晶粒嵌入在一个较大的晶粒中。
    参数:
    - Nx, Ny: 矩形网格的大小。
    - dx, dy: 网格间距。
    - radius_factor: 确定圆形晶粒半径的因子。
    - ngrains: 晶粒数量，默认为2。
    返回:
    - eta: 每个晶粒的初始化序参量，形式为形状
        (Nx, Ny, ngrains) 的数组。
    """
    # 初始化序参量数组
    eta = np.zeros((Nx, Ny, ngrains))
    # 计算网格中心
    center_x, center_y = Nx / 2, Ny / 2
    # 计算圆形晶粒的半径
    radius = radius_factor * dx

    for x in range(Nx):
        for y in range(Ny):
            # 计算每个点到中心的距离
            distance = np.sqrt((x - center_x)**2 + (y - center_y)**2)
            # 初始化晶粒1（较大的晶粒）
            if distance <= radius:
                eta[x, y, 0] = 0  # 在圆形晶粒内部，将晶粒1设为0
                eta[x, y, 1] = 1  # 将晶粒2设为1
            else:
                eta[x, y, 0] = 1  # 在圆形晶粒外部，将晶粒1设为1
    return eta

#### 初始化参数
Nx, Ny = 64, 64  # 网格大小
dx, dy = 0.5, 0.5  # 网格间距
radius_factor = 28  # 基于dx的半径乘数

#### 初始化序参量
eta_ideal_gg = initialize_ideal_grain_growth(Nx, Ny, dx, dy, radius_factor)

#### 可视化
fig, axes = plt.subplots(1, 2, figsize=(12, 6))
titles = ['Grain 1 (Large Grain)', 'Grain 2 (Embedded Circular Grain)']
for i in range(2):
    im = axes[i].imshow(eta_ideal_gg[:, :, i], cmap='viridis', origin='lower')
    axes[i].set_title(titles[i])
    axes[i].axis('off')
    plt.colorbar(im, ax=axes[i])
plt.tight_layout()
plt.show()
```

**代码清单 3.2** 由ChatGPT 4在提示4后生成的代码，用于基于理想晶粒生长案例的初始化。域被初始化为一个球形晶粒嵌入在一个较大的晶粒中。该代码生成了基于此初始化的序参数数组。

生成的相场代码的输出是一个动画。这里，我们展示了理想晶粒生长案例的初始状态（$t = 0$）、中间状态（$t = nsteps/2 \cdot dt$）和最终状态（$t = nsteps \cdot dt$），如图8所示。

![](img/2c3862d08f86317d19b10d042ed1853d_78_0.png)

图 8 根据提示4的理想晶粒生长初始化的晶粒生长演化，其中球形晶粒嵌入在较大的晶胞中。初始、中间（第2500步）和最终状态的演化显示了球形晶胞的收缩。总模拟进行了5000个时间步，时间步长为0.005。域大小为64 × 64，网格间距为0.5。

### 3.3 基于Voronoi镶嵌的初始化

考虑了两种类型的Voronoi镶嵌进行初始化。第一种是遵循均匀分布的随机分布种子。第二种是种子呈递减梯度，显示沿垂直轴的晶粒尺寸变化。相应的生成代码在代码清单3.3和代码清单3.4中提供。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial import Voronoi, voronoi_plot_2d

def generate_voronoi(domain_size, ngrains):
    """
    为给定的域大小和晶粒数量生成Voronoi镶嵌。

    参数:
    - domain_size: 域的大小。
    - ngrains: 要生成的晶粒数量。

    返回:
    - Voronoi镶嵌对象。
    """
    # 在域内生成随机点
    points = np.random.rand(ngrains, 2) * domain_size
    # 创建Voronoi镶嵌
    vor = Voronoi(points)
    return vor

def plot_voronoi(vor, domain_size):
    """
    绘制Voronoi镶嵌，将单元格扩展到域边界。
```

参数：
- vor：Voronoi 镶嵌对象。
- domain_size：定义域的大小。
"""
fig, ax = plt.subplots()
voronoi_plot_2d(vor, ax=ax, show_vertices=False,
                show_points=False)
ax.set_xlim(0, domain_size)
ax.set_ylim(0, domain_size)
ax.set_title('Voronoi Tessellation with Extended Cells')
plt.show()
```

```
def initialize_order_parameters(vor, grid_size, dx, ngrains):
    """
    基于 Voronoi 镶嵌为相场方法初始化序参量。

    参数：
    - vor：Voronoi 镶嵌对象。
    - grid_size：网格的大小。
    - dx：网格间距。
    - ngrains：晶粒的数量。

    返回：
    - 初始化的序参量数组。
    """
    eta = np.zeros((grid_size, grid_size, ngrains))
    for i in range(grid_size):
        for j in range(grid_size):
            # 为每个网格点找到最近的 Voronoi 单元
            x, y = (i + 0.5) * dx, (j + 0.5) * dx
            distances = np.sqrt((vor.points[:, 0] - x)**2 +
                                (vor.points[:, 1] - y)**2)
            closest = np.argmin(distances)
            eta[i, j, closest] = 1.0
    return eta
```

```
#### 参数
domain_size = 32
ngrains = 25
grid_size = 64
dx = 0.5

#### 生成并绘制 Voronoi 镶嵌
vor = generate_voronoi(domain_size, ngrains)
plot_voronoi(vor, domain_size)

#### 基于 Voronoi 镶嵌初始化序参量
eta = initialize_order_parameters(vor, grid_size, dx, ngrains)
```

#### eta 包含维度为 (64, 64, 25) 的序参量数组

**代码清单 3.3** 由 ChatGPT 4 在提示 5 之后生成的通用 Voronoi 镶嵌初始化代码。该代码生成基于此初始化的序参量数组以及 Voronoi 镶嵌图。

```
import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial import Voronoi, voronoi_plot_2d

def generate_strongly_decreasing_points(domain_size, ngrains):
    """
    生成具有强递减密度的泊松 Voronoi 镶嵌点，
    确保定义域内晶粒尺寸存在显著梯度。
    """
    points = []
    while len(points) < ngrains:
        x = np.random.uniform(0, domain_size)
        y = np.random.uniform(0, domain_size)
        # 使用非线性递减函数控制点密度
        probability = (domain_size - x)**2 / domain_size**2  # 二次递减概率
        if np.random.rand() < probability:
            points.append([x, y])
        if len(points) > ngrains:  # 若生成过多则重置
            points = []

    return np.array(points[:ngrains])

def initialize_order_parameters_exactly(grid_size, dx, points, ngrains):
    """
    初始化相场方法的序参量，确保指定数量的晶粒。
    """
    eta = np.zeros((grid_size, grid_size, ngrains))

    for i in range(grid_size):
        for j in range(grid_size):
            pos = np.array([i * dx, j * dy])
            distances = np.linalg.norm(points - pos, axis=1)
            closest_point_index = np.argmin(distances)
            eta[i, j, closest_point_index] = 1.0

    # 确保 eta 数组恰好反映 'ngrains' 个晶粒
    assert eta.shape[2] == ngrains, "eta 中的晶粒数量与 ngrains 不匹配。"

    return eta

#### 参数与前一个示例保持不变
```

```
domain_size = 32
ngrains = 25
grid_size = 64
dx = dy = 0.5

#### 生成具有强递减过程的点
points_strong_gradient = generate_strongly_decreasing_points(domain_size, ngrains)

#### 创建 Voronoi 镶嵌
voronoi_strong_gradient = Voronoi(points_strong_gradient)

#### 初始化序参量
eta_strong_gradient = initialize_order_parameters_exactly(grid_size, dx, points_strong_gradient, ngrains)

#### 绘制具有强梯度的 Voronoi 镶嵌
fig, ax = plt.subplots()
voronoi_plot_2d(voronoi_strong_gradient, ax=ax, show_vertices=False)
ax.set_xlim(0, domain_size)
ax.set_ylim(0, domain_size)
ax.set_title("Poisson Voronoi Tessellation with Strong Gradient")
plt.show()
```

**代码清单 3.4** 由 ChatGPT 4 在提示 6 之后生成的具有递减梯度的 Voronoi 镶嵌初始化代码。该代码生成基于此初始化的序参量数组以及 Voronoi 镶嵌图。ChatGPT 4 假设了一个合适的非线性函数来控制 Voronoi 镶嵌种子点的密度。

两种情况下基于 Voronoi 镶嵌的晶粒生长的初始状态（$t = 0$）、中间状态（$t = nsteps/2 \cdot dt$）和最终状态（$t = nsteps \cdot dt$）分别如图 9 和图 12 所示。

![](img/2c3862d08f86317d19b10d042ed1853d_81_0.png)

**图 9** 基于提示 5 中描述的通用 Voronoi 镶嵌初始化的晶粒生长演化。图中展示了初始、中间（第 500 步）和最终状态的演化。总模拟进行了 1000 个时间步，时间步长为 0.005。定义域大小为 64 × 64，网格间距为 0.5。

## 4 验证测试

在当前问题设置中，导致代码无法运行的错误主要源于索引错误和数组维度错误。然而，使用 ChatGPT 4 并遵循提示工程实践，观察到从提示生成的代码运行时没有此类错误。但是，数值实现的逻辑和数学正确性需要彻底验证。我们分三个阶段讨论这些验证方面：

- 初始化
- 数值实现
- 与预期物理观测的验证

绘图和可视化细节中的小错误可以通过在后续提示中指导聊天机器人轻松修正。例如，创建动画的函数 `create_animation_with_colorbar` 经过微小修改，生成了更清晰的动画并添加了颜色条。

### 4.1 初始化

首先检查考虑的两种初始化情况。首先，检查初始化序参量的输出数组的维度。这些应为 $(Nx, Ny, ngrains)$，其中 $(Nx, Ny)$ 表示定义域的网格大小，$ngrains$ 是晶粒数量，两者均作为输入提供。接下来，绘制一些初始化晶粒的单独热图并进行视觉验证。图 10 显示了根据第 2.4.1 节提示的理想晶粒生长的初始化情况。

### 4.2 数值实现

尽管代码运行无误，但在数值实现方面仍可能存在逻辑和数学错误。通过以下步骤进行检查：

- 验证用于存储更新变量的初始化数组是否具有正确的维度。
- 检查用于近似拉普拉斯算子的五点模板是否正确实现。在某些试验中，观察到生成的代码中缺少除以步长平方的操作。
- 检查离散化时间步进方程 (4) 的数学正确实现。具体来说，需要检查每个项前面的符号，并确保交互项中的求和，即 $\sum_{i \neq j}^N (\eta_i^n)^2$，已被正确计算。存在求和运算符中的条件 $i \neq j$ 未被严格遵守的情况，而是计算了所有 $\eta_j^2$ 的总和。通过在提示中以 $\LaTeX$ 格式提供离散化时间步进方程，克服了此类问题。
- 检查体积分数是否正确计算，以及晶粒消失的条件是否被遵循。
- 检查是否强制执行了序参量的边界约束。
- 检查是否施加了任何指定的边界条件。令人惊讶的是，ChatGPT 4 在提示 3 的指令 2 中省略了在定义域右边缘施加诺伊曼边界条件的行（参考图 4）。然而，这可以通过在后续提示中指导 ChatGPT 4 轻松修正。
- 检查面积分数的计算。
- 验证在运行代码的特定函数之前，提示中提到的参数是否已正确分配。

### 4.3 与预期物理观测的验证

使用 ChatGPT 4 生成的代码进行的理想晶粒生长可用于与物理观测进行验证。对于嵌入在大晶粒中的收缩球形晶粒，已知收缩晶粒的半径变化可近似为：

$$D^2 - D_0^2 = kt \qquad (7)$$

![](img/2c3862d08f86317d19b10d042ed1853d_83_0.png)

图 10 通过绘制初始化序参量数组中单个晶粒的热图来验证理想晶粒生长情况的初始化。热图显示了嵌入在较大晶粒 1 中的球形晶粒 2 的期望初始化。

## 5 讨论

在代码生成的背景下，ChatGPT 4 表现出色，错误极少。然而，随着任务复杂度的增加，遇到错误（特别是逻辑错误）的可能性也随之增加。在这种情况下，大语言模型（LLM）会产生*幻觉*，即输出与提示意图不符的内容。为了驱动LLM针对复杂任务生成期望的输出，必须创建一个精心设计的提示。在这方面，合适的提示设计至关重要。在此，我们讨论在当前问题背景下，提示工程策略的关键意义。提示设计中采用了以下提示工程策略：

- **编写清晰的指令**：清晰的指令为LLM自行假设留下的空间有限，最坏情况下可避免产生幻觉。然而，包含过多不必要的细节并不合适。当在详细的提示中提及Voronoi细分算法的细节和具体的编程步骤以创建基于Voronoi细分的初始化时，就注意到了这一点。这些细节导致了与索引和广播相关的编程错误。当仅给出有限的指令并附带某些限制条件（如周期性边界条件和完全填充的域）时，如图6中的提示5所示，LLM生成了无错误且具有期望输出的代码。这表明提示应包含建立在解决问题逻辑基础上的具体指令。但无需包含将指令编程为代码的具体细节。
- **将复杂任务分解为更简单的子任务**：将复杂任务分解为子步骤是向LLM提供解决问题严谨逻辑的好方法。除了顺序提示外，也可以像图3所示的提示3那样，将所有步骤简洁地串联起来。在一个聊天中，针对先前提示生成的现有函数可以针对不同情况进行修改，例如提示6修改了图6所示提示5生成的函数。然而，在长聊天中，从初始阶段的提示响应中回忆代码或信息可能会因模型有限的短期记忆而导致错误。这可以通过在新的提示中重述先前响应中的代码或信息来补救。这也有助于在进行顺序子任务时保持代码变量和函数的一致性。
- **要求模型采用特定角色**：观察发现，提供如图1所示的系统提示，可以提高生成相关响应的质量，并保持代码生成风格的一致性。此外，如果需要，也可以在系统提示中添加获取特定响应风格的特定指令。
- **提供必要的方程**：通过所需的方程提供所考虑问题的背景非常重要。这使LLM能够理解待解决的问题，并提高响应与问题的相关性。在我们的案例中，我们在图2所示的提示2中提供了模型描述的所有方程，因为如(2)式定义的自由能函数并非像传热中的拉普拉斯方程或流体动力学中的伯格斯方程那样是标准的、众所周知的微分方程。在我们的案例中，如果不在模型描述中指定方程，ChatGPT 4 会假设一些与描述PF模型的方程不完全相似的方程。

ChatGPT 4 还能执行相对复杂的数学运算，如对自由能函数(2)和局部自由能密度(3)进行微分，并将其用于非守恒的Allen-Cahn方程(1)。此外，它还实现了指定的数值方法，以获得用于序参量时间步进的离散化方程(4)。尽管数学运算正确，但有时在代码生成过程中维持数学正确性时会出现错误，如第4.2节数值实现验证中所述。同样重要的是要注意，以\text{\LaTeX}格式提供方程确保了LLM对其的正确解释和数学理解。

- **做还是不做？：** 观察发现，包含“不要做什么”陈述的提示，与避免此类陈述的提示相比，会产生更多错误响应。当前问题中使用的提示也遵循了这一原则。例如，在图6所示的提示5中，没有提及“不要让域的任何位置为空”，而是以特定方式陈述并提供了解决方案：“将靠近域边界的任何Voronoi单元扩展至域边界，以使域完全被Voronoi单元填充。”

设计一个符合这些策略的提示是一个迭代过程，可能需要一些尝试。通常，对于同一提示的多个变体，继续使用同一个聊天是不明智的。此外，对于次优提示生成的错误，在错误较少的情况下进行修正可能有所帮助。然而，如果生成的代码包含多个语法、语义或逻辑错误，则建议重新起草一个更好的提示并在新的聊天中使用。这种提示设计的迭代过程也凸显了在使用ChatGPT 4进行代码生成时人工干预的重要性。

## 6 结论

ChatGPT 4 已被用于生成用于晶粒生长演化的PF代码。应用了Fan和Chen [6]模型，并使用显式欧拉前向方法以及有限差分法的五点模板近似拉普拉斯算子，对描述该模型的方程进行了数值求解。这个复杂的问题被分解为指导ChatGPT 4生成代码的步骤。为此，采用了特定的提示工程策略来设计提示，以生成可应用于序参量广义初始化的PF方法代码。通过开发两个初始化案例展示了该代码的具体应用：（1）在较大晶粒中嵌入球形晶粒的理想晶粒生长，以及（2）Voronoi细分。初始化也通过ChatGPT 4使用合适的提示生成的代码完成。ChatGPT 4生成的最终代码在语法、语义和逻辑错误方面是无错误的。通过对生成的代码进行严格检查，确保了数值实现的数学正确性。最终结果已根据晶粒生长演化中的一般物理观察预期结果进行了验证。解释了在提示设计中应用的提示工程策略的细节。

在此工作的基础上，可以使用更新的提示工程方法，如零样本思维链提示[8]，它允许大语言模型自行生成解决问题的推理过程。该推理过程可作为设计合适提示的起点。解决复杂代码生成任务的另一种方法是，以带有注释的代码模板形式提供解决任务的步骤。其目的是为大语言模型提供解决问题的方向以及构建代码的模板，并允许其基于此有限方向，开发出包含代码的详细解决方案。对于复杂的初始化情况，例如特定的晶粒微观结构，可以将其图像作为输入提供在提示中，附带所需条件，并要求ChatGPT 4生成一个能提供类似初始化微观结构的代码。随着ChatGPT 4等大语言模型的出现及其持续发展，基于提示工程的代码生成将成为计算材料科学家解决复杂问题不可或缺的方法。

## 参考文献

1.  P. Blikstein and A. P. Tschiptschin. Monte Carlo simulation of grain growth. *Materials Research*, 2:133–137, 1999.
2.  F. Wakai, N. Enomoto, and H. Ogawa. Three-dimensional microstructural evolution in ideal grain growth-general statistics. *Acta Materialia*, 48(6):1297–1311, 2000.
3.  H. J. Frost and C. V. Thompson. Computer simulation of grain growth. *Current Opinion in Solid State and Materials Science*, 1(3):361–368, 1996.
4.  Y. Liu, T. Baudin, and R. Penelle. Simulation of normal grain growth by cellular automata. *Scripta materialia*, 34(11), 1996.
5.  S. Biner. Solving Phase-Field Models with Finite Difference Algorithms. *Programming Phase-Field Modeling*. pp. 17-97 (2017),
6.  D. Fan and L.-Q. Chen. Computer simulation of grain growth using a continuum field model. *Acta Materialia*, 45(2):611–622, 1997.
7.  D. Weygand, Y. Brechet, and J. Lepinoux. A vertex dynamics simulation of grain growth in two dimensions. *Philosophical Magazine B*, 78(4):329–352, 1998.
8.  T. Kojima, S. S. Gu, M. Reid, Y. Matsuo, and Y. Iwasawa. Large language models are zero-shot reasoners, 2023.

## 使用元胞自动机建模腐蚀

Mehdi Bakhshi Zadeh 和 Bernhard Eidel

**摘要** 本研究开发了一个二维元胞自动机模型，利用菲克第二扩散定律和反应动力学来模拟腐蚀过程。该模型能够准确预测各种环境条件下的腐蚀起始和扩展，为设计有效的腐蚀防护策略提供了有价值的见解。验证过程证实了理论原理的准确实施，而模拟结果则突出了腐蚀的进展以及保护层和不同金属腐蚀速率的影响。此外，该模型强调了人工智能辅助工具在推进研究方法方面的潜力。持续的优化和专家监督对于提高这些工具的可靠性至关重要。这项工作展示了元胞自动机在理解复杂腐蚀机制方面的重要作用，并强调了持续改进模拟技术的必要性。通过整合理论和实践方面，本研究为未来的腐蚀管理研究和应用提供了一个稳健的框架。

## 1 引言

腐蚀是一个自然、不可避免的过程，它导致材料（尤其是金属）通过与环境的化学或电化学反应而逐渐劣化。这种现象是由材料回归其更稳定、更低能量状态的趋势所驱动的，通常会导致氧化物或其他化合物的形成。腐蚀的后果是严重的，影响着基础设施、机械和工业部件的结构完整性、安全性和使用寿命。在缺乏有效管理策略的情况下，腐蚀可能导致灾难性故障，造成经济损失和安全隐患。

腐蚀可以均匀地发生在材料表面，也可以以局部形式发生，例如点蚀和缝隙腐蚀，这些会导致特定区域的集中损伤。特别是点蚀，是一种危险的形式，因为它可能导致材料在整体质量损失极小的情况下被快速穿透。理解各种腐蚀类型背后的机制对于制定有效的预防和缓解策略至关重要，这些策略可以显著降低结构失效的风险。

计算建模的最新进展，如元胞自动机，为模拟和理解腐蚀过程的复杂动态特性提供了强大的工具。CA提供了一个离散建模框架，能够模拟从腐蚀坑的萌生到材料表面粗糙度演变的各种尺度的腐蚀。本研究重点在于应用CA模型，特别是通过菲克第二定律和反应动力学，在二维环境中模拟和预测腐蚀过程。

研究表明，CA模型在捕捉包括低碳钢[4]在内的各种材料中局部腐蚀（如点蚀）的随机性方面是有效的。此外，CA已被用于模拟钢的氧化机制，准确模拟了高温环境中氧气的扩散和氧化层的形成[5]。这些应用突显了CA作为一种工具的多功能性，可用于研究不同材料和环境条件下的各种腐蚀场景。

### 1.1 理论基础

元胞自动机是利用离散网格系统来模拟复杂系统随时间演变的计算模型。网格中的每个单元格可以处于有限数量的状态，并根据预定义的规则与其相邻单元格进行交互。腐蚀过程中单元格的分类如图1所示。该图展示了每个单元格在腐蚀过程中的状态转换，突出了对模拟模型至关重要的不同状态和交互作用。该图有助于可视化元胞自动机框架，并强调了准确的状态分类在预测腐蚀进展中的重要性。CA的关键要素包括网格结构、状态集、邻域和转换规则。这种方法在模拟局部交互和涌现的全局行为方面特别有效，使其适用于模拟局部交互可能导致显著材料降解的腐蚀过程。这种方法在腐蚀管理中的效用已有充分记录。例如，Wang等人（2019）证明了CA模型在模拟镍基合金在氯化物熔盐中的高温腐蚀方面的有效性，展示了这些模型如何预测腐蚀层的生长和不同条件下元素的迁移[1]。

从电化学角度来看，腐蚀涉及阳极反应（金属原子失去电子形成金属离子，例如 $Fe \rightarrow Fe^{2+} + 2e^-$）和阴极反应（电子被消耗，通常是通过还原过程，例如 $O_2 + 4H^+ + 4e^- \rightarrow 2H_2O$）。电解质的存在至关重要，因为它促进了离子和电子的移动，而这些反应产生的电化学电池通过其产生的电位差驱动腐蚀过程。该方法进一步强调了CA模型捕捉电化学反应、材料特性和环境因素之间复杂相互作用的能力，为腐蚀机制提供了有价值的见解，并有助于制定预测性维护策略[2]。此外，CA模型允许纳入随机元素，这对于捕捉腐蚀过程固有的随机性和复杂性至关重要。这使得CA成为研究人员和工程师开发预测模型和设计有效腐蚀防护措施的宝贵工具。

进一步的研究强调了CA模型在模拟不同类型腐蚀现象中的应用。例如，Chen和Wen[7]利用CA模型模拟了暴露于酸雨中的钢结构的均匀腐蚀损伤演变，展示了不同浓度的腐蚀剂如何影响随时间变化的腐蚀深度。类似地，Xiao等人[8]应用CA模型模拟了镍基合金中的点蚀，显示了氯离子浓度和溶液pH值对蚀坑演变的影响。这些研究强调了CA在捕捉均匀和局部腐蚀过程方面的多功能性，提供了对预测各种环境中材料降解至关重要的详细见解。

本研究中实施的模型采用了两个关键的理论组成部分：菲克第二扩散定律和反应动力学。菲克第二定律描述了由于扩散导致的物质浓度随时间的变化，这是模拟材料中腐蚀性物质传输的基础。该方程为：

$$\frac{\partial C}{\partial t} = D\nabla^2 C$$

其中 $C$ 是浓度，$t$ 是时间，$D$ 是扩散系数。该方程被离散化并应用于CA框架内，以模拟腐蚀剂的扩散。菲克第二定律在CA中的实现涉及将空间域被划分为网格，其中每个单元格代表扩散物质的浓度，并根据扩散系数和浓度梯度更新浓度。这种方法能够详细表现场浓度的时空演变，捕捉扩散对腐蚀过程的影响。

反应动力学（RK）被纳入以模拟材料表面发生的化学反应，这些反应是腐蚀过程的一部分。这些反应的速率受温度、反应物浓度和催化剂存在等因素控制。在我们的元胞自动机模型中，这些反应通过单元格的状态转换来表示，其中转换的概率取决于反应物种的局部浓度。例如，扩散的氧与金属原子相互作用形成氧化物的过程可以被建模为一个概率性状态转换[3]。这种概率方法确保了模型能够捕捉腐蚀反应固有的变异性和随机性。

在高温腐蚀的背景下，氧气和氯离子通过熔盐层的扩散及其与金属表面的反应至关重要。Wang等人[1]提供了一个详细的框架来模拟这些相互作用，表明使用元胞自动机可以有效地模拟保护层的形成和金属基底的降解。这个详细的框架对于理解不同环境条件和材料属性如何影响腐蚀过程至关重要，从而能够制定有针对性的腐蚀缓解策略。

## 1.2 问题陈述

本研究旨在通过利用二维元胞自动机模型，解决工业应用中预测和管理腐蚀的挑战。具体问题涉及使用FSL和反应动力学模拟腐蚀性物质的扩散及由此产生的化学反应。腐蚀模拟中使用的参数总结在表1中。

下文提供了用于通过ChatGPT-4生成腐蚀建模算法的提示。此提示专门用于指导AI在二维元胞自动机框架内，基于扩散的FSL和反应动力学创建一个算法。

该算法以$\text{\LaTeX}$伪代码形式呈现，由图2中的提示生成，见算法框3。

使用元胞自动机建模腐蚀

87

表1 腐蚀模拟研究中使用的参数

| 参数 | 值/类型 | 量纲 |
| :--- | :--- | :--- |
| 域大小 ($N_x$, $N_y$) | 200 | $[L]$ |
| 保护层厚度 | 2 | $[L]$ |
| 初始损伤（裂纹）索引 | 元组列表 | $[L] \times [L]$ |
| 扩散系数（顶部，$D_{\text{top}}$） | 0.1 | $[L^2T^{-1}]$ |
| 扩散系数（底部，$D_{\text{bottom}}$） | 0.05 | $[L^2T^{-1}]$ |
| 时间步长 ($\Delta t$) | 0.01 | $[T]$ |
| 空间步长 ($\Delta x$, $\Delta y$) | 1 | $[L]$ |
| 随机因子 (random_factor) | 均匀分布 | $[1]$ |
| 输出 | 腐蚀动画 | – |

> **提示：**
你是一位精通基于菲克扩散第二定律和反应动力学（包括阳极和阴极部分）的腐蚀模拟专家。对于此模拟，使用元胞自动机在二维中建模腐蚀过程。请使用`algorithm2e`包生成此算法的LaTeX代码。
该算法应：
- 接受输入参数，包括网格大小、时间步数、时间步长、网格间距、扩散系数、初始浓度、反应速率和阈值电位。
- 初始化网格和浓度场，以及腐蚀状态。
- 使用菲克第二定律执行扩散步骤，使用中心有限差分方案计算每个网格点的浓度。
- 根据阳极和阴极反应的腐蚀反应动力学更新浓度。
- 使用元胞自动机更新腐蚀状态，基于局部浓度和相邻状态激活腐蚀。
- 对浓度和腐蚀状态场应用边界条件。
- 最后，输出随时间变化的浓度场和腐蚀状态。

请使用LaTeX中的`algorithm2e`包将其格式化为结构化算法。

图2 用于生成基于CA的腐蚀模拟算法LaTeX伪代码的提示

### 算法3：使用菲克第二定律和元胞自动机的二维腐蚀建模

**输入：** 网格大小 ($Nx, Ny$)，时间步数 $T$，时间步长 $\Delta t$，网格间距 $\Delta x, \Delta y$，扩散系数 $D$，初始浓度 $C(x, 0)$，反应速率 $k_a, k_c$，阈值电位 $V_{th}$
**输出：** 随时间变化的浓度场 $C(x, t)$ 和腐蚀状态

```
1 初始化：
2 设置大小为 ($Nx, Ny$) 的网格；
3 初始化浓度场 $C(x, 0)$；
4 初始化腐蚀状态 $S(x, 0)$（1表示活性腐蚀点，0表示其他）；
5 设置扩散系数 $D$ 和反应速率 $k_a, k_c$；
6 for $t = 0$ to $T$ with step $\Delta t$ do
7     扩散步骤（使用菲克第二定律）：
8         foreach 网格点 ($i, j$) do
9             使用中心有限差分方案计算下一时间步的浓度 $C(i, j)^{n+1}$：
$$C(i, j)^{n+1} = C(i, j)^n + D\Delta t \left( \frac{C(i+1, j)^n - 2C(i, j)^n + C(i-1, j)^n}{\Delta x^2} + \frac{C(i, j+1)^n - 2C(i, j)^n + C(i, j-1)^n}{\Delta y^2} \right)$$
10        end
11    腐蚀反应动力学：
12        foreach 网格点 ($i, j$) do
13            根据浓度 $C(i, j)^n$ 和其他因素（例如，电解质、材料属性）计算局部电位 $V(i, j)^n$；
14            if $V(i, j)^n > V_{th}$ and $S(i, j)^n = 1$ then
15                由于阳极反应更新浓度：
$$C(i, j)^{n+1} = C(i, j)^{n+1} - k_a \Delta t$$
16            end
17            else if $V(i, j)^n < V_{th}$ and $S(i, j)^n = 1$ then
18                由于阴极反应更新浓度：
$$C(i, j)^{n+1} = C(i, j)^{n+1} + k_c \Delta t$$
19            end
20        end
21    元胞自动机更新：
22        foreach 网格点 ($i, j$) do
23            根据局部浓度 $C(i, j)^{n+1}$ 和相邻状态更新腐蚀状态 $S(i, j)^{n+1}$；
24            if $C(i, j)^{n+1} > C_{crit}$ or 相邻点 $S(i+1, j)$, $S(i-1, j)$, $S(i, j+1)$, $S(i, j-1)$ 已腐蚀 then
25                $S(i, j)^{n+1} = 1$；
                // 如果浓度超过阈值或相邻点已腐蚀，则激活腐蚀
26            end
27        end
28    应用边界条件：
29        对浓度和腐蚀状态场应用适当的边界条件（例如，狄利克雷、诺伊曼）；
30 end
31 输出：
32 返回随时间变化的浓度场 $C(x, t)$ 和腐蚀状态 $S(x, t)$；
```

## 2 提示

下文介绍并解释图3中模拟域的示意图及其特征。坐标系标有$x$和$y$轴，相交于原点(0, 0)，定义了模拟的框架。该域由一个尺寸为$N_x \times N_y$、网格间距为$\Delta x$和$\Delta y$的二维矩形网格组成。初始损伤点以红色突出显示在顶部和底部，表示腐蚀性物质的入口点。网格周围，蓝色虚线代表指定厚度的保护层。网格的上半部分称为顶部金属，以浅灰色阴影表示，而下半部分称为底部金属，以深灰色阴影表示。绿色箭头说明了腐蚀性物质通过网格的扩散。橙色斑块和箭头描绘了单元格从未腐蚀状态到腐蚀状态的状态转换。此外，“时间步循环”注释说明了模拟的迭代更新过程。

生成代码的初始提示见图4。

![](img/2c3862d08f86317d19b10d042ed1853d_95_0.png)

**图3** 详细示意图，说明了使用元胞自动机在金属表面上进行二维腐蚀模拟的过程，突出了关键部分、扩散路径和状态转换

### 定义计算域：

创建一个表示金属表面的二维网格，尺寸为 $Nx \times Ny$，网格间距为 $\Delta x$ 和 $\Delta y$。使用初始浓度场 $C(\boldsymbol{x}, 0)$ 和腐蚀状态 $S(\boldsymbol{x}, 0)$（1 表示活性腐蚀位点，0 表示其他）初始化网格。设置适当的边界条件。

### 实现菲克第二定律：

使用中心有限差分格式模拟腐蚀性物质的扩散：

$$C^{n+1}[i, j] = C^n[i, j] + D \cdot \Delta t \left( \frac{C^n[i+1, j] - 2 \cdot C^n[i, j] + C^n[i-1, j]}{\Delta x^2} + \frac{C^n[i, j+1] - 2 \cdot C^n[i, j] + C^n[i, j-1]}{\Delta y^2} \right), \quad (4.2)$$

### 引入反应动力学：

对于每个网格点，根据浓度 $C(i, j)^n$ 计算局部电位 $V(i, j)^n$。实现反应动力学：

- 如果 $V(i, j)^n > V_{th}$ 且 $S(i, j)^n = 1$，则更新因阳极反应导致的浓度变化：
  $$C(i, j)^{n+1} = C(i, j)^{n+1} - k_a \Delta t$$
- 如果 $V(i, j)^n < V_{th}$ 且 $S(i, j)^n = 1$，则更新因阴极反应导致的浓度变化：
  $$C(i, j)^{n+1} = C(i, j)^{n+1} + k_c \Delta t$$

### 元胞自动机更新：

根据局部浓度 $C(i, j)^{n+1}$ 和邻域状态更新腐蚀状态 $S(i, j)^{n+1}$。如果 $C(i, j)^{n+1} > C_{crit}$ 或任何邻域位点已腐蚀，则激活该位点的腐蚀。

### 应用边界条件：

为浓度场 $C(\boldsymbol{x}, t)$ 和腐蚀状态 $S(\boldsymbol{x}, t)$ 实施适当的边界条件（例如，狄利克雷或诺伊曼边界条件）。

### 模拟循环：

创建一个时间步进循环，以更新浓度和腐蚀状态场，应用扩散、反应动力学和元胞自动机更新。

图 4 使用元胞自动机模拟金属腐蚀的提示

使用元胞自动机建模腐蚀

> **输出：**
> 生成一个动画图，显示腐蚀随时间推移的进展。
> 可选地，将动画保存为 GIF 文件。

**示例用法：**
`simulate_corrosion(Nx, Ny, D, initial_concentration, time_steps, Δt, Δx, Δy, k_a, k_c, V_th)`

**预期输出：**
一个腐蚀演化的动画图，并可选择保存为 GIF 文件。

图 4（续）

## 3 代码清单

```python
#### 为了获得更好的动画效果，请使用保存的 gif 文件
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
import matplotlib
from matplotlib.colors import ListedColormap
#### 设置后端为 'TkAgg' 以进行交互式绘图
#### -> Tkinter
matplotlib.use('TkAgg')
#### 定义计算域并初始化参数，包含特定的
#### -> 初始损伤和腐蚀单元格
def initialize_domain(N_x, N_y, protection_layer_thickness):
    C = np.zeros((N_x, N_y))
    # 为顶部裂纹设置初始损伤单元格
    top_crack_indices = [(slice(0, 2), slice(95, 105)),
                         (slice(3, 5), slice(96, 104)),
                         (slice(6, 8), slice(97, 103)),
                         (slice(9, 11), slice(99, 101)),
                         (slice(12, 14), slice(95, 101)),
                         (slice(15, 17), slice(94, 100)),]
    # 为底部裂纹设置初始损伤单元格
    bottom_crack_indices = [(slice(198, 200), slice(95, 105)),
                            (slice(195, 197), slice(96, 104)),
                            (slice(192, 194), slice(97, 103)),
                            (slice(189, 191), slice(96, 102)),
                            (slice(186, 188), slice(95, 101)),
                            (slice(183, 185), slice(94, 100)),]
    for idx in top_crack_indices + bottom_crack_indices:
        C[idx] = -0.75  # 初始损伤（黑色）
    # 添加保护层
    C[:protection_layer_thickness, :] = -1
    C[-protection_layer_thickness:, :] = -1
    C[:, :protection_layer_thickness] = -1
    C[:, -protection_layer_thickness:] = -1
    return C
#### 实现菲克第二定律进行扩散，对每种金属使用不同的
#### 扩散系数
def diffuse(C, D_top, D_bottom, delta_t, delta_x, delta_y):
    C_new = C.copy()
    random_factor = np.random.uniform(0.9, 1.1, size=C.shape)
    # 根据金属类型应用不同的扩散系数
    for i in range(1, C.shape[0] - 1):
        for j in range(1, C.shape[1] - 1):
            if C[i, j] != -1 and C[i, j] != -0.75:  # 跳过
            # 保护层和初始损伤
                if i < C.shape[0] // 2:
                    D = D_top
                else:
                    D = D_bottom
                C_new[i, j] += D * delta_t * ((C[i+1, j] - 2 * C[
                i, j] + C[i-1, j]) / delta_x ** 2 + (C[i, j+1] - 2 * C[i,
                j] + C[i, j-1]) / delta_y ** 2) * random_factor[i, j]
    return C_new
#### 引入反应动力学，对不同金属使用不同的腐蚀速率
def apply_reaction_kinetics(C, state, reaction_threshold,
    corrosion_probability_top, corrosion_probability_low, step
    ):
    new_state = state.copy()
    if step < 50:
        return new_state  # 在第 50 步之前不发生腐蚀

    corroded = (C >= reaction_threshold) & (state == 0)
    # 确定每个单元格的金属类型
    is_top_metal = np.arange(state.shape[0]).reshape(-1, 1) <
    state.shape[0] // 2
    is_low_metal = ~is_top_metal
    # 应用腐蚀概率
    corrosion_probability = np.where(is_top_metal,
    corrosion_probability_top, corrosion_probability_low)
    probabilistic_corrosion = np.random.rand(*C.shape) <
    corrosion_probability
    # 仅当至少一个邻居已腐蚀时才进行腐蚀
    for i in range(1, state.shape[0] - 1):
        for j in range(1, state.shape[1] - 1):
            if corroded[i, j] and np.any(state[i-1:i+2, j-1:j+2]
            == 1):
                if probabilistic_corrosion[i, j]:
                    new_state[i, j] = 1  # 新单元格以指定概率
                    # 变为腐蚀状态
    return new_state
#### 模拟函数
def simulate_corrosion(N_x, N_y, D_top, D_bottom, time_steps,
    delta_x, delta_y, delta_t, protection_layer_thickness,
    reaction_threshold,
    corrosion_probability_top, corrosion_probability_low,
    filename):
    C = initialize_domain(N_x, N_y, protection_layer_thickness)
    state = np.zeros_like(C)
    # 在状态数组中设置初始腐蚀单元格
    initial_corroded_indices = [(3, N_y // 2),(N_x - 4, N_y // 2)
    ]
    for idx in initial_corroded_indices:
        state[idx] = 1  # 初始腐蚀单元格
    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(8, 10))  # 保持
    # 图形尺寸不变
    corroded_counts = []
    top_metal_counts = []
    bottom_metal_counts = []
    protective_layer_counts = []
    def update(t):
        nonlocal C, state
        if t >= 50:
            C = diffuse(C, D_top, D_bottom, delta_t, delta_x,
            delta_y)
        state = apply_reaction_kinetics(C, state,
        reaction_threshold, corrosion_probability_top,
        corrosion_probability_low, t)
        # 显示状态：腐蚀单元格标记为 1，
        # 初始损伤为 -0.75，保护层为 -1，
        # 不同金属用不同颜色表示
        display_state = np.zeros_like(state, dtype=float)
        display_state[(state == 0) & (np.arange(state.shape[0]).
        reshape(-1, 1) < state.shape[0] // 2)] = -0.75  # 上层
        # 金属
        display_state[(state == 0) & (np.arange(state.shape[0]).
        reshape(-1, 1) >= state.shape[0] // 2)] = -0.25  # 下层
        # 金属
        display_state[C == -1] = -1  # 保护层
        display_state[C == -0.75] = 0.75  # 初始损伤
        display_state[state == 1] = 1  # 腐蚀单元格
        ax1.clear()
        im = ax1.imshow(display_state, animated=True, cmap=
        'inferno', vmin=-1, vmax=1)
        ax1.set_title(f'时间步: {t + 1}')
        ax1.set_xlabel('X 坐标')
        ax1.set_ylabel('Y 坐标')
        # 自定义图例
        colors = ['yellow', 'gold', 'midnightblue', 'darkviolet',
        'black']
```

## 4 验证

本节验证了腐蚀模拟代码中FSL（菲克第二定律）的实现。由于初边值问题（IBVP）的数值求解是通过显式有限差分（FD）方法进行的，因此验证意味着对FD格式的测试，以及针对其显式特性对稳定性条件的检查，并进行单元测试。

- **有限差分格式验证。** 二维菲克第二定律，如公式(2)所示：
$$\frac{\partial C(x, y, t)}{\partial t} = D \left( \frac{\partial^2 C(x, y, t)}{\partial x^2} + \frac{\partial^2 C(x, y, t)}{\partial y^2} \right) \quad (2)$$
在模拟代码中使用中心有限差分格式进行近似，如公式(2)所示。

在此格式中，$C^n[i, j]$表示在时间$t_n$网格点$(i, j)$处的浓度，$C^{n+1}[i, j]$表示在时间$t_{n+1}$的浓度。项$C[i + 1, j]$、$C[i - 1, j]$、$C[i, j + 1]$和$C[i, j - 1]$对应于相邻网格点的浓度。此外，$\Delta x$和$\Delta y$分别是$x$和$y$方向的网格间距，$\Delta t$是时间步长，$D$是扩散系数。

- **稳定性条件。** 二维显式有限差分方法的稳定性条件为：
$$\Delta t \leq \frac{\Delta x^2}{2D} \quad (3)$$

给定参数$\Delta x = \Delta y = 1$以及扩散系数$D_{\text{top}} = 1.4$和$D_{\text{bottom}} = 1.35$，在$x$和$y$方向上分别得到稳定性极限为$\Delta t \le \frac{1^2}{2 \cdot 1.4} \approx 0.357$和$\Delta t \le \frac{1^2}{2 \cdot 1.35} \approx 0.370$。在模拟中将$\Delta t$设置为0.2，满足了稳定性条件。

**基于特定扩散函数的单元测试：** 验证代码（如代码清单4.2所示）是基于算法框4中概述的算法，使用ChatGPT-4o生成的。在这些测试中，为了清晰起见，使用了扩散函数的简化版本，排除了随机因素。

### 算法4：用于验证模拟的扩散计算

- **1 输入：**
    * $C$：表示初始浓度场的二维数组，形状为$(Nx, Ny)$
    * $D$：扩散系数（标量）
    * $\Delta t$：时间步长（标量）
    * $\Delta x, \Delta y$：分别是x和y方向的网格间距（标量）

**输出：**
* $C_{n+1}$：表示经过一个时间步长后更新的浓度场的二维数组

- **步骤：**
    1. 初始化$C_{n+1} \leftarrow C$（创建初始浓度数组的副本）。
    2. **对于**每个内部网格点$(i, j)$，其中$1 \le i \le Nx - 2$且$1 \le j \le Ny - 2$：
        a. **如果**$C[i, j] \neq -1$且$C[i, j] \neq -0.75$**则**：
            i. 使用以下公式更新$C_{n+1}[i, j]$：
            $$C(i, j)^{n+1} = C(i, j)^n + D \Delta t \left( \frac{C(i+1, j)^n - 2C(i, j)^n + C(i-1, j)^n}{\Delta x^2} + \frac{C(i, j+1)^n - 2C(i, j)^n + C(i, j-1)^n}{\Delta y^2} \right)$$
        b. **结束如果**。
    3. **结束对于**。
    4. 返回$C_{n+1}$（返回更新后的浓度场）。

```python
import numpy as np

def diffuse_test(C, D, delta_t, delta_x, delta_y):
    C_n_plus_1 = C.copy()
    for i in range(1, C.shape[0] - 1):
        for j in range(1, C.shape[1] - 1):
            if C[i, j] != -1 and C[i, j] != -0.75:
                C_n_plus_1[i, j] += D * delta_t * ((C[i+1, j] - 2 * C[i, j] + C[i-1, j]) / delta_x ** 2 + (C[i, j+1] - 2 * C[i, j] + C[i, j-1]) / delta_y ** 2)
    return C_n_plus_1

def test_diffusion():
    C = np.zeros((5, 5))
    C[2, 2] = 1  # Initial concentration at the center
    D = 1.0
    delta_t = 0.2  # Time step for stability
    delta_x = delta_y = 1  # Grid spacing
    C_n_plus_1 = diffuse_test(C, D, delta_t, delta_x, delta_y)
    expected_center = 1 - 4 * D * delta_t / delta_x ** 2
    expected_adjacent = D * delta_t / delta_x ** 2
    assert np.isclose(C_n_plus_1[2, 2], expected_center), f"Central value should decrease to {expected_center}"
    assert np.isclose(C_n_plus_1[1, 2], expected_adjacent), f"Adjacent cells should increase to {expected_adjacent}"

test_diffusion()
print("Test passed!")
```

**代码清单4.2** 此代码用于确保FSL的实现

总之，验证确认了腐蚀模拟代码中的扩散实现遵循FSL。有限差分格式应用正确，稳定性条件得到满足，单元测试验证了预期的扩散行为。因此，模拟的扩散部分实现准确。

#### 反应动力学

本节验证了腐蚀模拟中实现的RK（反应动力学）是否遵循基于给定参数的预期行为，确保腐蚀过程遵循不同金属类型的反应阈值和腐蚀概率。

用于验证的代码（详见代码清单4.3）由ChatGPT-4o根据算法框5中提出的算法生成。一个测试函数初始化一个代表金属板的网格，该网格具有腐蚀和浓度的特定初始条件。然后应用反应动力学函数来验证单元格是否按预期腐蚀。为确保结果一致，随机种子被固定，并且特定单元格被故意腐蚀。

```python
labels = ['Corroded Cells', 'Initial Damage', 'Top Metal', 'Bottom Metal', 'Protective Layer']
handles = [plt.Line2D([0], [0], marker='o', color='w', markerfacecolor=c, markersize=10) for c in colors]
ax1.legend(handles, labels, bbox_to_anchor=(1.28, 1.05), loc='upper left', borderaxespad=0.)
#### Count the number of each type of cell
corroded_count = np.sum(state == 1)
top_metal_count = np.sum((state == 0) & (np.arange(state.shape[0]).reshape(-1, 1) < state.shape[0] // 2))
bottom_metal_count = np.sum((state == 0) & (np.arange(state.shape[0]).reshape(-1, 1) >= state.shape[0] // 2))
protective_layer_count = np.sum(C == -1)
corroded_counts.append(corroded_count)
top_metal_counts.append(top_metal_count)
bottom_metal_counts.append(bottom_metal_count)
protective_layer_counts.append(protective_layer_count)
ax2.clear()
ax2.plot(corroded_counts, color='yellow', label='Corroded Cells')
ax2.plot(top_metal_counts, color='midnightblue', label='Top Metal')
ax2.plot(bottom_metal_counts, color='darkviolet', label='Bottom Metal')
ax2.plot(protective_layer_counts, color='black', label='Protective Layer')
ax2.set_xlabel('Time Step')
ax2.set_ylabel('Number of Cells')
ax2.legend()
return im,
ani = animation.FuncAnimation(fig, update, frames=time_steps, repeat=False, interval=50, blit=True)
#### Set the colorbar
cbar = plt.colorbar(ax1.imshow(np.zeros((N_x, N_y)), animated=True, cmap='inferno', vmin=-1, vmax=1, ax=ax1, orientation='vertical', pad=0.1))
cbar.ax.set_ylabel('Corrosion Status')
plt.subplots_adjust(left=0.2, right=0.85, top=0.85, bottom=0.2)  # Adjust plot size
plt.tight_layout()  # Adjust layout to make space for legend
#### Save the animation as a GIF using Pillow
ani.save(filename, writer='pillow')
plt.show()
return ani
#### Example usage with specified initial conditions
N_x, N_y = 200, 200  # Dimensions of the plate
D_top = 1.4  # Diffusion coefficient for the top metal
D_bottom = 1.35  # Diffusion coefficient for the bottom metal
time_steps = 500  # Number of time steps to ensure full corrosion
delta_x = delta_y = 1  # Grid spacing
delta_t = 0.2  # Increased time step to ensure full corrosion
protection_layer_thickness = 2  # Thickness of the protective layer
reaction_threshold = 0.1  # Threshold concentration to trigger corrosion
#### Corrosion probabilities
corrosion_probability_top = 0.35  # 35% chance of each cell being corroded in the top metal
corrosion_probability_low = 0.33  # 33% chance of each cell being corroded in the low metal
#### Call the simulation function and save the animation
filename = 'corrosion_simulation.gif'
ani = simulate_corrosion(N_x, N_y, D_top, D_bottom, time_steps,
                        delta_x, delta_y, delta_t, protection_layer_thickness,
                        reaction_threshold,
                        corrosion_probability_top, corrosion_probability_low,
                        filename)
```

**代码清单4.1** ChatGPT-4o输出的使用CA求解二维腐蚀建模的代码

### 算法5：计算反应动力学以验证腐蚀建模

**1 输入：**

- $C$：表示浓度场的二维数组，形状为 ($Nx$, $Ny$)
- $state$：表示当前腐蚀状态的二维数组，形状为 ($Nx$, $Ny$)
- $reaction\_threshold$：表示腐蚀浓度阈值的标量值
- $corrosion\_probability\_top$：顶层金属的腐蚀概率
- $corrosion\_probability\_low$：底层金属的腐蚀概率
- $step$：表示当前模拟步数的整数

**输出：**

- $new\_state$：表示更新后腐蚀状态的二维数组

**步骤：**

1.  初始化 $new\_state \leftarrow state$。
2.  如果 $step < 50$，则返回 $new\_state$。
3.  识别满足 $C \ge reaction\_threshold$ 且 $state == 0$ 的单元格。
4.  创建布尔掩码 $is\_top\_metal$ 以识别顶层金属区域。
5.  根据 $is\_top\_metal$ 分配 $corrosion\_probability$。
6.  设置固定的随机种子以确保可重复性。
7.  生成随机数组 $probabilistic\_corrosion$。
8.  手动将 $probabilistic\_corrosion[4, 5]$ 和 $probabilistic\_corrosion[6, 5]$ 设置为 0。
9.  对于每个内部网格点 ($i$, $j$)：
    a. 如果 $corroded[i, j]$ 为真：
        i. 提取 $state[i, j]$ 的邻居。
        ii. 如果任何邻居已腐蚀：
            A. 如果 $probabilistic\_corrosion[i, j] < corrosion\_probability[i, j]$，则设置 $new\_state[i, j] = 1$。
        iii. 否则，打印一条消息表示未腐蚀。
    b. 否则，打印一条消息表示没有已腐蚀的邻居。
10. 返回 $new\_state$。

```python
import numpy as np

#### Corrected apply_reaction_kinetics function with deterministic outcome for testing
def apply_reaction_kinetics(C, state, reaction_threshold,
                            corrosion_probability_top, corrosion_probability_low, step):
    new_state = state.copy()
    if step < 50:
        print(f"Step {step}: No corrosion applied (initial delay).")
        return new_state  # No corrosion until step 50

    corroded = (C >= reaction_threshold) & (state == 0)
    is_top_metal = np.zeros_like(C, dtype=bool)
    is_top_metal[:C.shape[0] // 2, :] = True  # First half rows are top metal
    corrosion_probability = np.where(is_top_metal,
                                     corrosion_probability_top, corrosion_probability_low)

    # Set a fixed random seed for reproducibility
    np.random.seed(0)
    probabilistic_corrosion = np.random.rand(*C.shape)
    # Force the cells [4, 5] and [6, 5] to corrode for testing purposes
    probabilistic_corrosion[4, 5] = 0
    probabilistic_corrosion[6, 5] = 0

    for i in range(1, state.shape[0] - 1):
        for j in range(1, state.shape[1] - 1):
            if corroded[i, j]:
                neighbors = state[i - 1:i + 2, j - 1:j + 2]
                if np.any(neighbors == 1):
                    if probabilistic_corrosion[i, j] < corrosion_probability[i, j]:
                        new_state[i, j] = 1  # New cells become corroded with specified probability
                        print(
                            f"Cell ({i}, {j}) corroded. Neighbors: {neighbors.flatten()}, Prob: {corrosion_probability[i, j]}, Rand: {probabilistic_corrosion[i, j]}"
                        )
                    else:
                        print(
                            f"Cell ({i}, {j}) not corroded. Neighbors: {neighbors.flatten()}, Prob: {corrosion_probability[i, j]}, Rand: {probabilistic_corrosion[i, j]}"
                        )
                else:
                    print(f"Cell ({i}, {j}) has no corroded neighbors.")
            else:
                print(f"Cell ({i}, {j}) not above reaction threshold.")
    return new_state

#### Test function for reaction kinetics
#### The test function initializes the grid and verifies the corrosion process.
def test_reaction_kinetics():
    N_x, N_y = 10, 10  # Small grid for testing
    C = np.zeros((N_x, N_y))
    state = np.zeros((N_x, N_y))
    # Set initial conditions
    reaction_threshold = 0.1
    corrosion_probability_top = 0.5
    corrosion_probability_low = 0.3
    # Set specific cells to meet the corrosion threshold
    C[4, 5] = 0.2  # Above threshold in top metal
    C[6, 5] = 0.2  # Above threshold in bottom metal
    state[4, 4] = 1  # Initial corroded cell near top threshold cell
    state[6, 6] = 1  # Initial corroded cell near bottom threshold cell

    # Print initial state and concentration
    print("Initial State:")
    print(state)
    print("Initial Concentration (C):")
    print(C)

    # Apply reaction kinetics
    step = 51  # Step beyond the initial delay
    new_state = apply_reaction_kinetics(C, state,
        reaction_threshold, corrosion_probability_top,
        corrosion_probability_low, step)

    # Print new state after applying reaction kinetics
    print("New State After Reaction Kinetics:")
    print(new_state)

    # Check if the specific cells have corroded based on their neighbors and probabilities
    assert new_state[4, 5] == 1, "Top metal cell should be corroded."
    assert new_state[6, 5] == 1, "Bottom metal cell should be corroded."

#### Run the test
test_reaction_kinetics()
```

**代码清单 4.3** 用于测试反应动力学正确实现的代码

### 4.1 结果

初始条件设置为特定单元格处于腐蚀阈值。应用反应动力学函数，调试语句提供了对过程的洞察。如预期，位于 [4, 5] 和 [6, 5] 的单元格发生腐蚀，这证实了函数在受控条件下的行为，如图 5 所示。

验证过程表明，RK 实现遵循基于给定参数的预期行为。通过使用固定的随机种子并强制特定单元格腐蚀，确保了确定性结果，从而确认了实现的正确性。这种方法可以扩展到验证腐蚀模拟的其他方面。

仓库 [6] 中提供的代码用于指定问题的初始和边界条件。通过验证获得的结果与高精度高度匹配，也确保了研究的可行性。

![](img/2c3862d08f86317d19b10d042ed1853d_107_0.png)

(a) 初始浓度矩阵，单元格 [4, 5] 和 [6, 5] 满足腐蚀阈值 (b) 腐蚀后的最终矩阵。单元格 [4, 5] 和 [6, 5] 已腐蚀

图 5 RK 测试中初始和最终浓度矩阵的比较

## 5 讨论

**可重复性作为可靠性标志** 聊天机器人的主要响应形式保持一致，对类似提示的反应也相似。然而，在细节上存在明确的差异。

### 5.1 错误、遗漏

缺点可总结如下：

- **违反规则：** ChatGPT-4o 生成的代码有时违反基本规则。例如，允许材料的腐蚀部分恢复到原始状态，这是不现实的。
- **无法修复可视化错误：** 生成的代码中的一些可视化错误需要手动干预，尽管尝试使用二次提示来解决它们。
- **绘图标签不当：** 图例部分的一些标签错误地打印在彼此之上，通过调整绘图大小解决。
- **菲克第二定律实现不正确：** 初始模拟未正确遵循 FSL。这通过使用适当函数的二次提示解决。
- **初始条件不足：** 生成的代码错误地显示初始损伤并包含错误，通过手动代码编辑解决。在本版本中，遭受初始损伤的单元格坐标被准确输入。
- **更新单元格错误：** 最初，损伤区域外的单元格没有腐蚀。为反应动力学函数提供了一个新的提示，纠正了这一点，确保整个金属可以腐蚀。
- **忽略定义的边界条件：** 腐蚀仅在相邻单元格已腐蚀时发生，但初始代码允许在任何地方腐蚀。这个问题通过放置一个新的 if 语句并指定其条件来解决。
- **主要损伤显示不正确：** 聊天机器人在基本问题上遇到困难。通过调整单元格类型的定义顺序来解决该问题。

### 5.2 经验教训

总之，ChatGPT-4o 是一个强大的研究助手，能够通过提供全面的信息、数据分析和见解，显著简化研究过程。然而，ChatGPT-4o 生成的结果需要专家审查，以纠正任何小问题或不准确之处，确保信息的可靠性和准确性。聊天机器人的有效性高度依赖于用户的正确使用，用户必须了解其优势和局限性，以最大化响应质量。如果使用得当，ChatGPT 可以提供非常有价值的结果，为研究工作做出有意义的贡献。

该项目突出了 ChatGPT 最新版本的重大改进，特别是 3.5 和 4o 版本之间的差异。ChatGPT-4o 在上下文理解、信息检索和响应连贯性方面表现出显著增强，使其成为更有效和可靠的研究工具。这些进步使用户能够处理更复杂的任务，节省时间并提高输出质量。虽然专家审查仍然至关重要，但 ChatGPT-4o 增强的功能显著提高了其作为智能和可靠研究助手的实用性。

### 5.3 精炼的腐蚀模拟提示

图 6 所示的提示用于编辑图 4 所示初始提示生成的代码。最终代码显示在代码清单 4.1 中。

**目标：**
通过引入特定的初始条件和域修改，增强用于二维腐蚀模拟的初始Python程序。

**说明：**

- **初始与边界条件：**
  - 在每种金属的顶部和底部以两条裂纹的形式放置初始损伤。
  - 腐蚀性物质应通过这些区域进入。
- **腐蚀传播：**
  - 腐蚀应从初始损伤点开始，并在整个金属中蔓延。
- **保护层：**
  - 在部件周围添加保护层以抑制腐蚀。
  - 使用不同颜色直观地表示保护层。
- **域规格：**
  - 将绘图尺寸设置为200 x 200个单元格。
- **状态变更规则：**
  - 一旦单元格被腐蚀，它就不能恢复到之前的状态，并在模拟期间保持腐蚀状态。
- **材料异质性：**
  - 将部件的下半部分修改为不同类型的金属（用不同颜色表示）。为每种金属设置不同的扩散系数和腐蚀概率值。

**注释：**
更新代码以包含这些更改，并添加注释以解释新功能和修改。

**预期输出：**
一个改进的动画图，展示腐蚀随时间的进展，显示保护层的效果以及不同金属的不同腐蚀速率。

图6 用于代码最终编辑的提示

```
示例用法：
simulate_corrosion($N_x$, $N_y$, $D$, initial_concentration, time_steps)

预期输出：
一个腐蚀演变的动画图，可选择保存为gif文件。
```

图6（续）

### 5.4 可视化结果

本节展示了腐蚀模拟过程在不同阶段的可视化记录，图7(a)突出显示了初始阶段，(b)为中间阶段，(c)为高级阶段，(d)为腐蚀进展的最终阶段。通过较大的扩散系数（比较表1中的值），模拟域上部的进展更快，这一点清晰可见。

## 6 结论

本研究的目标是开发一个稳健的二维CA模型来模拟腐蚀过程，结合了扩散的FSL和RK。该模拟工具旨在预测各种环境条件下腐蚀的引发和传播，最终目标是制定有效的腐蚀预防和控制策略。
研究的主要结果总结如下：
**模型开发：** 成功开发了一个二维CA模型来模拟腐蚀。该模型准确捕捉了腐蚀性物质的传输以及随后在材料表面发生的化学反应。
**扩散验证：** 对FSL的实现进行了严格测试。验证过程确认该模型正确模拟了扩散过程，符合理论预期和稳定性条件。
**反应动力学验证：** 通过受控测试验证了反应动力学。结果表明，该模型准确模拟了腐蚀过程，考虑了不同金属的不同腐蚀速率以及初始条件的影响。
**模拟结果：** 模拟有效展示了腐蚀的进展，显示了保护层的影响和金属的不同腐蚀速率。经过优化的提示和代码调整确保了模拟符合指定条件。

使用元胞自动机建模腐蚀

105

![](img/2c3862d08f86317d19b10d042ed1853d_111_0.png)

![](img/2c3862d08f86317d19b10d042ed1853d_111_1.png)

![](img/2c3862d08f86317d19b10d042ed1853d_111_2.png)

(a) 初始阶段

(b) 中间阶段

![](img/2c3862d08f86317d19b10d042ed1853d_111_3.png)

![](img/2c3862d08f86317d19b10d042ed1853d_111_4.png)

![](img/2c3862d08f86317d19b10d042ed1853d_111_5.png)

(c) 高级阶段

(d) 最终阶段

![](img/2c3862d08f86317d19b10d042ed1853d_111_6.png)

(e) 不同单元格类型随时间的变化数量

图7 腐蚀过程的不同阶段a–d以及e不同单元格类型的时间演变

### 6.1 讨论与未来工作

在开发用于模拟腐蚀的二维CA模型过程中，遇到了由ChatGPT生成的初始代码的几个挑战。主要问题包括规则执行不当，例如允许腐蚀单元格恢复到原始状态，以及需要手动修复的可视化挑战。次要问题涉及通过调整绘图大小解决的绘图标签错误。初始提示缺乏足够的细节，导致诸如FSL实现不正确和初始条件不足等问题。这些问题通过迭代提示和手动编辑得到解决。

尽管存在这些挑战，但该过程突出了精确和详细的提示对于确保生成代码准确性的重要性。虽然代码结构一致，但更精细细节的变化强调了仔细审查和专家监督的必要性。ChatGPT被证明是一个强大的研究助手，极大地促进了开发过程。然而，其有效性取决于提示的清晰度和特异性，以及应用于审查和完善其输出的专业知识。

未来的研究可以专注于扩展模型以包含更复杂的环境条件和不同类型的材料，并结合机器学习技术以增强模型的预测能力。

总之，所开发的用于模拟腐蚀的二维CA模型是预测和管理腐蚀过程的稳健工具。通过迭代优化提示和验证模型的过程，确保了最终模拟达到所需的准确性和可靠性标准。本研究强调了像ChatGPT这样的AI辅助工具在科学研究中的潜力，同时强调了持续优化和专家监督的必要性。

## 参考文献

1. Wang, Y., Guan, B., Wei, X., Lu, J., Ding, J. 镍基合金在氯化物熔盐中的高温腐蚀：一种元胞自动机模型。*Corrosion Science.* **150**, pp. 17-28 (2019). https://doi.org/10.1016/j.corsci.2019.110170.
2. Reinoso-Burrows, J.C., Toro, N., Cortés, M. 元胞自动机建模在腐蚀管理中的应用。*Materials.* **16**(6051) (2023). https://doi.org/10.3390/ma16176051.
3. Stafiej, J., di Caprio, D., Bartosik, L. 基于元胞自动机的模拟研究中的腐蚀-钝化过程。*Journal of Supercomputing.* **65**, pp. 697-709 (2013). https://doi.org/10.1007/s11227-013-0933-8.
4. Valor, A., Caleyo, F., Hallen, J.M. 使用元胞自动机对低碳钢中的点蚀进行建模。*Corrosion.* **66**(2), pp. 025004-1–025004-8 (2010).
5. Chen, H., Chen, Y., Zhang, J. 钢在液态金属环境中腐蚀/氧化机制的元胞自动机建模。*Progress in Nuclear Energy.* **50**(5-6), pp. 587–593 (2008). Elsevier. https://doi.org/10.1016/j.pnucene.2007.11.044.
6. Gooo, T. 元胞自动机腐蚀。(2021). 可访问于: https://github.com/tracygooo/cellular-automata-corrosion. 代码发布日期: 2021年6月21日, 访问日期: 2024年5月5日.

使用元胞自动机建模腐蚀

107

7. Chen, M.C., Wen, Q.Q. 使用元胞自动机方法模拟结构的腐蚀过程。*IOP Conference Series: Materials Science and Engineering*, **216**, 012012 (2017). IOP Publishing. https://doi.org/10.1088/1757-899X/216/1/012012.

8. Xiao, Z., Jun, H., Yuqi, W., Maosheng, Z., Zaoxiao, Z. 使用元胞自动机模型模拟镍基合金的点蚀。*Rare Metal Materials and Engineering*, **44**(10), pp. 2347–2352 (2015). Elsevier. https://doi.org/10.1016/S1875-5372(16)30018-2

## 具有任意圆形孔洞的矩形域上的非定常热传导

Aagashram Neelakandan 和 Bernhard Eidel

**摘要** 本章介绍了使用ChatGPT-4生成和评估用于模拟具有多个孔洞的矩形域中二维非定常热传导的Python代码。重点是通过前向时间中心空间（FTCS）方案（一种有限差分方法）求解傅里叶热传导方程。本章首先详细推导了算法方法，从控制偏微分方程过渡到用于温度更新的离散FTCS方案。生成的代码的准确性和可靠性经过了严格测试，包括与解析解的比较，展示了AI辅助编码在计算材料科学和力学中的有效性。

## 1 引言

本研究专注于理解ChatGPT-4通过提出使用前向时间中心空间（FTCS）方案[5]实现二维傅里叶瞬态热传导问题来生成科学问题代码的能力和用法。

热传导方程描述了热量如何在材料内部随时间传递。其一般形式的二维热传导方程为

$$\frac{\partial T}{\partial t} = \alpha \left( \frac{\partial^2 T}{\partial x^2} + \frac{\partial^2 T}{\partial y^2} \right),$$

A. Neelakandan (✉) · B. Eidel
M5, IMFD, TUBAF, Freiberg, Germany
e-mail: aagashram.neelakandan@student.tu-freiberg.de

B. Eidel
e-mail: bernhard.eidel@imfd.tu-freiberg.de

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2025
B. Eidel (ed.), *GPT for Python-Coding in Computational Materials Science and Mechanics*, Studies in Computational Intelligence 1198,
https://doi.org/10.1007/978-3-031-85470-5_5

其中 $T$ 代表温度，$t$ 是时间，$x$ 和 $y$ 是空间坐标，$\alpha$ 是热扩散率。该方程表示能量守恒，并将温度的时间变化与空间变化联系起来，同时考虑了材料的热扩散率。

FTCS 格式是一种用于近似求解偏微分方程的数值方法，它基于有限差分法（FDM），对空间和时间量都进行了离散化。FTCS 格式使用中心差分格式近似空间导数，使用前向欧拉方法近似时间导数。

为了应用 FTCS 格式，我们对空间和时间域进行离散化。设 $\Delta x$ 和 $\Delta y$ 分别为 $x$ 和 $y$ 方向的空间步长，$\Delta t$ 为时间步长。将网格点定义为 $x_i = i\Delta x$ 和 $y_j = j\Delta y$（其中 $i$ 和 $j$ 为整数），以及 $t_n = n\Delta t$（其中 $n$ 为整数）。网格点 $(x_i, y_j)$ 在时间 $t_n$ 的温度表示为 $T_{i,j}^n$。

一阶和二阶导数的有限差分近似由下式给出

$$\frac{\partial T}{\partial t} \approx \frac{T_{i,j}^{n+1} - T_{i,j}^n}{\Delta t}, \quad (2)$$
$$\frac{\partial^2 T}{\partial x^2} \approx \frac{T_{i+1,j}^n - 2T_{i,j}^n + T_{i-1,j}^n}{\Delta x^2}, \quad (3)$$
$$\frac{\partial^2 T}{\partial y^2} \approx \frac{T_{i,j+1}^n - 2T_{i,j}^n + T_{i,j-1}^n}{\Delta y^2}. \quad (4)$$

将方程 (2)、(3) 和 (4) 代入热传导方程 (1)，我们得到 FTCS 格式

$$T_{i,j}^{n+1} = T_{i,j}^n + \alpha \Delta t \left( \frac{T_{i+1,j}^n - 2T_{i,j}^n + T_{i-1,j}^n}{\Delta x^2} + \frac{T_{i,j+1}^n - 2T_{i,j}^n + T_{i,j-1}^n}{\Delta y^2} \right), \quad (5)$$

其中 $T_{i,j}^{n+1}$ 是根据时间 $t_n$ 的已知温度 $T_{i,j}^n$ 计算出的时间 $t_{n+1}$ 的温度，$\Delta t = t_{n+1} - t_n$ 是离散化的时间步长，$\Delta x$ 和 $\Delta y$ 是如图 1 所示的空间步长。

非稳态热传导的算法在算法框 1 中给出，用于生成该算法的提示在图 2 框中提及。

![](img/2c3862d08f86317d19b10d042ed1853d_116_0.png)

图 1 基于 FDM 的 FTCS 格式的二维表示，显示了用于计算下一个时间点（$T_{i,j}^{n+1}$）的空间点（$T_{i,j}^n$, $T_{i+1,j}^n$, $T_{i-1,j}^n$, $T_{i,j+1}^n$, $T_{i,j-1}^n$）

> 生成用于求解二维瞬态热传导问题的 LaTeX 代码，该问题使用前向时间中心空间（FTCS）格式。该算法应使用 LaTeX 中的 algorithm 环境进行格式化。

图 2 用于生成使用二维 FTCS 格式求解非稳态热传导的 $\text{\LaTeX}$ 伪代码算法的提示

### 算法 1：使用二维 FTCS 格式的非稳态热传导

```
输入：网格大小 (Nx, Ny)，时间步数 T，时间步长 Δt，网格间距 Δx, Δy，热扩散率 α，初始温度场 T(x, 0)，边界条件
输出：随时间变化的温度场 T(x, t)

1 初始化：
2 设置大小为 (Nx, Ny) 的网格；
3 初始化温度场 T(x, 0)；
4 设置热扩散率 α；
5 for t = 0 to T with step Δt do
6     更新温度场：
7     foreach 内部网格点 (i, j) do
8         使用 FTCS 格式计算下一个时间步的温度 T(i, j)^(n+1)：

         T(i, j)^(n+1) = T(i, j)^n + αΔt ( (T(i+1, j)^n - 2T(i, j)^n + T(i-1, j)^n) / Δx^2 + (T(i, j+1)^n - 2T(i, j)^n + T(i, j-1)^n) / Δy^2 )

9     end
10    应用边界条件：
11    将指定的边界条件应用于温度场 T(x, t)；
12 end
13 输出：
14 返回随时间变化的温度场 T(x, t)；
```

## 2 提示

该提示旨在使用 ChatGPT-4 生成代码，以数值计算在具有任意数量不同圆形孔洞约束的矩形二维域中随时间变化的温度场，该域具有任意尺寸，应用前述理论中用于求解热传导方程的 FTCS 格式。

为了制定一个用于 ChatGPT-4 生成使用 FTCS 方法的二维瞬态热传导 Python 模拟的提示，我们必须提及每个关键参数。这些参数包括板尺寸、热扩散率、空间步长和最大迭代时间。提示 5.2 概述了精确的边界条件，包括顶部的狄利克雷条件和其他边的诺伊曼条件，同时描述了孔洞配置，包括坐标、半径、类型和值。提示还包括定义用于网格初始化、孔洞条件应用、温度分布计算和高分辨率可视化输出生成的函数。对提示的实验表明，某些函数需要加强强调，例如孔洞演化、可视化和详细日志记录。详细日志记录的目的是提供关于程序状态的广泛而详细的信息，通常

> 我希望你扮演一位精通力学、计算材料科学和热力学的科学 Python 程序员。你的工作是提供一个完整的、生产就绪的、可运行的代码，以下是提示。

**用于生成二维热传导模拟 Python 脚本的提示：**

创建一个 Python 脚本，使用前向时间中心空间（FTCS）方法模拟方形板上的二维瞬态热传导。该脚本应预配置数值参数，并在无需运行时用户输入的情况下执行，包含详细的注释以供教学目的。

**所需功能和参数：**

- **固定数值参数：** 将 `plate_length` 设置为 50.0 单位，`max_iter_time` 设置为 750 次迭代，`alpha`（热扩散率）设置为 2.0，`delta_x`（空间步长）设置为 1.0。根据这些值自动计算 `delta_t`（时间步长）和 `gamma`（FTCS 常数）。
- **边界条件：** 实现一个边界字典，默认设置为：顶部为 100.0 的狄利克雷条件，其他边为 0.0 的诺伊曼条件。
- **孔洞配置：** 在孔洞列表中，定义一个默认的中心孔洞，坐标为 (25.0, 25.0)，半径 5.0，狄利克雷类型 'D'，值为 0.0。孔洞在模拟中应视觉上明显区分，其热演化应被准确表示。

图 3 用于求解二维傅里叶瞬态热传导问题的提示

用于调试或监控目的。提示还要求检查库的可用性，优先使用 OpenCV 进行视频创建，并在需要时无缝回退到 Pillow。预期的结果是一个精心记录的、独立的脚本，准备好提供精确的模拟，具有明确的孔洞演化可见性，归档为视频和 GIF（图 3）。

## 3 生成结果

ChatGPT-4 无法持续生成相同结果的原因在于其非确定性，这受到生成过程中随机采样和上下文依赖性的影响。模型在多样化数据集上的训练导致了响应的可变性。为了缓解这些缺陷并加速编程，一个

- **FTCS 模拟函数：** 编写用于初始化带有边界条件的网格、应用孔洞配置、计算温度分布以及生成高分辨率热图可视化输出的函数。
- **详细输出：** 在整个模拟过程中，提供详细输出，显示孔洞的演化，包括每个时间步的温度变化。
- **输出分辨率：** 确保生成的热图适合 720P 分辨率输出。如果 OpenCV 可用，则将热图编译成 1280x720 像素的视频；否则，使用 Pillow 创建高清 GIF。
- **执行流程：** 设计主函数以系统地准备模拟环境、应用孔洞条件、运行 FTCS 计算并保存可视化结果。

### 明确说明：

- **孔洞的视觉强调：** 确保孔洞在整个模拟过程中保持清晰可见，其边界条件正确影响温度分布，而不被周围材料的温度覆盖。
- **详细演化显示：** 实现详细日志记录，以跟踪和显示每个模拟步骤中孔洞内的温度演化。
- **库可用性检查：** 脚本必须检查 OpenCV 是否存在以用于视频创建。如果 OpenCV 不可用，则应启用回退到 Pillow 进行 GIF 输出。

### 结果预期：

该脚本应是独立的、注释良好的，并且可以运行，使用给定的默认参数产生准确的模拟结果。最终的模拟应清晰准确地显示孔洞的演化，并将结果保存为视频（如果 OpenCV 存在）和 GIF 格式，以便于查看。

图 3（续）

需要通过精心的提示工程来细化输入并重新生成答案，以控制随机性，用户应理解在单个提示中无法保证完全生成。代码清单 3 中的以下代码是由 ChatGPT-4 使用给定提示生成的，没有任何额外输入，其中一个输出图如图 4 所示。

## 4 测试与验证

为评估 ChatGPT-4 的代码生成准确性，我们采用内在验证法 [3]。该方法通过将输出与既定基准（如一维热传导问题）进行比较来验证结果。为此，我们设定平板左边界（$x = 0$ mm）温度为 $T_1 = 1000$ K，右边界（$x = 1000$ mm）温度为较低的 $T_2 = 0$ K，从而在 $x$ 方向形成温度梯度。这将问题简化为一维问题，通过求解一维方程 (1) 可得到封闭形式解，即用误差函数 erf 表示的公式 (6)：

$$T(x, t) = T_1 - (T_1 - T_2) * \text{erf}\left(\frac{x}{2\sqrt{\alpha t}}\right), \quad (6)$$

$$\text{其中} \quad \text{erf} = \frac{2}{\sqrt{\pi}} \int_0^z e^{-y^2} dy. \quad (7)$$

解析解用于验证代码生成的数值解，偏差通过均方误差 (MSE) 衡量，定义为：

$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (T_{\text{analytical}, i} - T_{\text{FTCS}, i})^2, \quad (8)$$

其中 $n$ 是沿平板中截面的数据点数量，$T_{\text{analytical}, i}$ 是使用解析解计算的点 $i$ 处的温度，$T_{\text{FTCS}, i}$ 是使用 FTCS 格式计算的点 $i$ 处的温度。

图 5 和图 6 中的图表展示了沿平板中截面，解析解与 FTCS 格式计算的温度之间的 MSE。误差随时间延长而减小，且对于 1000 mm 的平板，整体误差范围在 10% 以内，这表明直接使用 ChatGPT-4 生成的代码（无论是否经过微调）来解决科学任务是一个可行的选择。

## 5 讨论

ChatGPT-4 生成的代码及其验证结果，为将大语言模型 (LLMs) 作为解决科学问题的关键工具奠定了坚实基础。尽管由于数据来源、训练和推理过程，它们在生成数据的保真度方面存在问题，即所谓的 *幻觉* [2]，这可能导致输出在事实上不正确或因记忆数据而存在推理缺陷，但已有多种方法被开发出来以减轻其影响。在后端，模型对其在训练中见过的陈述赋予比其正在生成的陈述更高的概率，并且对于用户给定提示中不存在的令牌，存在较高的不确定性误差。虽然普通用户无法控制由数据和训练引起的幻觉效应，但可以通过保真度增强解码来缓解推理引起的错误，该方法强调用户指令及其与生成内容的一致性 [1]。文献 [4] 的作者开发了一种方法，当 LLM 的输出与用户提示之间存在高度差异或不确定性时，优先考虑来自用户上下文的输入/令牌。因此，如果给定的输入足够详细且不依赖外部事实，输出包含大量幻觉内容的可能性就较小，这也是强调提供详细用户提示以从 ChatGPT 获得更少错误输出来解决科学问题的原因之一。然而，生成极其详细的提示并非总是易事，因为提供细节没有终点。信息的数量及其组织方式也会影响 ChatGPT 的输出。在许多初始测试中，尽管 ChatGPT-4 更有可能生成开箱即用、无需重新生成的代码，但给定的提示在 ChatGPT-3.5 上生成了完整代码，而非 ChatGPT-4，因为它假设用户是在询问代码结构，只提供了整体框架而非实际实现。一种可能的缓解方法是使用命令链或调整提示，强制 ChatGPT 每次都提供完整代码，本研究采用了后一种方法。

科学计算中的一个有用策略是使用 LaTeX 生成的伪代码作为代码生成之前的中间步骤。这种方法为经验丰富的开发者提供了更大的控制权：首先通过 ChatGPT 生成 LaTeX 算法，审查和完善它，然后用它来生成代码。这种方法确保了在实现之前具有清晰、逻辑的结构，减少了潜在错误。虽然 LaTeX 提供了精确性和一致性，但这种方法也带来了挑战，例如模型需要解码 LaTeX，这可能会使较长的提示或复杂的修改变得复杂。此外，这种方法可能无法很好地扩展到复杂问题，并且对于不熟悉伪代码的用户来说可能不太容易上手。对于熟练的编码者来说，ChatGPT 的主要优势可能是节省时间，而不是增强理解，因此这种算法方法并非普遍适用。

## 6 结论

本章的核心目的是探讨 ChatGPT-4 在为复杂科学问题生成代码方面的性能，本例中重点关注使用 FTCS 格式实现矩形板（具有任意数量孔洞）的二维傅里叶瞬态热传导问题。提示的制定方式封装了模拟中使用的每个参数以及精确的边界条件，并强调了生成用户请求图表所需的库。ChatGPT-4 生成的代码经过测试和验证，结果与解析解一致。剩余误差很小，可追溯至由完美代码实现的数值方法 (FTCS)。讨论阐明了与 LLMs 密切相关的幻觉普遍问题，我们提出了克服这些问题的有效措施，例如在提示中提供详细的指令。总体而言，本研究结果强烈表明，LLMs 将在未来作为开发和迭代更快解决方案的助手发挥重要作用，从而推动科学计算和问题解决的边界。

## 参考文献

1.  Huang, L., Yu, W., Ma, W., Zhong, W., Feng, Z., Wang, H., Chen, Q., Peng, W., Feng, X., Qin, B. 等。关于大型语言模型中幻觉的综述：原理、分类、挑战与开放问题。*ArXiv 预印本* ArXiv:2311.05232. (2023)
2.  Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., Ishii, E., Bang, Y., Madotto, A. & Fung, P. 自然语言生成中的幻觉综述。*ACM 计算机综述。* 55, 1-38 (2023)
3.  Oliveira, J., Nascimento, J., Ribeiro, S., Oliveira, G., Costa, G., Guimarães, G. & Santos Jr, J. 使用格林函数求解二维瞬态热传导问题的解析解。*热工程杂志。* 19, 66-71 (2020)
4.  Poel, L., Cotterell, R. & Meister, C. 互信息缓解抽象摘要中的幻觉。*2022年自然语言处理实证方法会议论文集。* pp. 5956-5965 (2022.12), https://aclanthology.org/2022.emnlp-main.399
5.  Suárez-Carreño, F. & Rosales-Romero, L. 热方程模拟中显式和隐式格式的收敛性与稳定性。*应用科学。* 11, 4468 (2021)

## 基于微观结构图像的合金分类迁移学习

Aditya Deshmukh 和 Bernhard Eidel

**摘要** 本研究探讨了大型语言模型（LLMs），特别是GPT-4，在开发一个基于钢微观结构扫描电子显微镜（SEM）图像预测合金类型的深度学习（DL）模型方面的性能。该方法利用迁移学习（TL）和两个预训练模型ResNet-50与DenseNet-121的集成，这两个模型在33种钢的SEM扫描图像上进行了微调。两个模型分别达到了97.6%和98.4%的验证准确率，集成模型的测试准确率达到99.2%。结果凸显了LLM辅助编码在计算材料科学中计算机视觉任务（如图像分类）的潜力。同时也讨论了其局限性。

## 1 引言

本研究评估了GPT-4在编写一个基于迁移学习的模型方面的能力，该模型可根据微观结构的扫描电子显微镜（SEM）扫描图像预测合金类型。本节描述了与此任务相关的数据和方法。第2节描述了提示工程方法和提示。第3节列出了由该提示生成的代码。第4节报告了代码的性能。第5节讨论了GPT-4犯下的编码错误及采取的措施。最后，在第6节，我们总结了研究发现。

A. Deshmukh (✉) · B. Eidel
M5, IMFD, TUBAF, Freiberg, Germany
e-mail: aditya.deshmukh@student.tu-freiberg.de

B. Eidel
e-mail: bernhard.eidel@imfd.tu-freiberg.de

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2025
B. Eidel (ed.), *GPT for Python-Coding in Computational Materials Science and Mechanics*, Studies in Computational Intelligence 1198,
https://doi.org/10.1007/978-3-031-85470-5_6

### 1.1 数据

我们使用了33种9% Cr钢微观结构的原始SEM扫描图像[4]。数据被分为三个文件夹，每个文件夹对应一种合金（CPJ, HR, P92），每个文件夹又包含特定合金（例如CPJ7J）的子文件夹，其中存储了该特定合金的微观结构图像。这三类合金在功能上密切相关。它们具有耐热性并表现出良好的抗蠕变性。总共有837张图像和33种合金，每种合金的图像数量各不相同。图1展示了一个微观结构SEM扫描的示例。

**注释。** 在商业合金的背景下，缩写HR通常代表耐热（Heat-Resistant）。该名称通常用于标识那些专门设计用于承受高温同时保持其机械性能和耐腐蚀性的合金。缩写CPJ代表铜磷接头（Copper-Phosphorus-Joint）合金。这些是用于连接铜和铜基材料的专用钎焊合金。术语P92指的是一种特定类型的合金，用于高温应用，特别是在发电和石化工业中。P92合金是一种抗蠕变的铁素体-马氏体钢，以其优异的高温强度、抗氧化性和耐腐蚀性而闻名。它通常用于制造高温蒸汽和压力环境中的管道、管子和配件等组件。

图1 钢微观结构的SEM扫描样本。其分辨率为630 × 592像素，比例尺延伸至100 μm

![](img/2c3862d08f86317d19b10d042ed1853d_128_0.png)

### 1.2 深度学习

数据科学，特别是深度学习（DL）引入材料科学领域具有革命性意义[1]。深度学习是机器学习（ML）的一个子集，它使用人工神经网络（NNs），这是一种重复计算层的结构，执行线性和非线性运算以将输入数据转换为新的有用表示，并最终提取知识，以解决多种类型的问题，例如计算机视觉、自然语言处理，应用于医学、经济学、地球科学以及当然还有计算材料科学等多个学科。在计算材料科学中，深度学习主要用于加速材料优化和发现的过程，这包括与正向模拟和逆向设计相关的问题，以更好地理解或利用性能-结构-工艺之间的联系[5]。

理论上，足够深的深度学习模型可以逼近任何函数。因此它们非常强大。然而，目标不仅仅是拟合输入数据（称为训练数据）。一个模型只有在具有泛化能力，或者在分布外数据上也表现良好时，才被认为是可用的。因此，模型会在测试数据上进行测试，与此测试数据相关的性能指标表明了模型在实际应用中的表现。训练深度学习模型还需要第三组数据，称为验证集，用于调整与模型相关的超参数，例如epoch数（即模型处理整个数据集以学习其参数或权重的次数），或学习率（一个优化参数，控制优化算法采取的步长）。在监督深度学习中，在每个优化步骤，深度学习模型输出其预测。这些预测通过损失函数与真实值进行比较。损失的减小表示拟合良好。优化步骤朝着减少损失的方向进行。经过多个epoch和相应的权重更新后，模型找到使损失函数最小化的最优权重，问题即被认为解决。

### 1.3 迁移学习

尽管材料科学的数据量在增加，但这种增加主要对应于某些特定的材料类别和性能子集。材料实验成本高昂。大多数可用的大数据来自计算；例如，DFT数据库、有限元分析。对于许多有趣的问题，材料数据通常不是大数据。这限制了材料科学家充分利用深度学习的潜力。

例如，深度学习无法用于一些可用数据稀缺的材料问题，因为深度学习通常是数据饥渴型的。然而，一些深度学习模型是可迁移的。例如，卷积神经网络（CNN）的较浅层学习图像的更通用概念。在更深的卷积层中，内核反映更具体的知识。当两个问题具有可比性时，为第一个问题训练的深度学习模型可用于微调第二个问题的模型。这被称为迁移学习（TL），当一个问题拥有大数据而手头的问题只有小数据时——这是材料科学中的常见场景——这是一种极其有用的方法。关于迁移学习的深入讨论，请参考[2]。

由于钢的微观结构在特定钢类别内看起来非常相似，仅用小数据进行预测具有挑战性——因此，我们使用迁移学习。我们使用ResNet-50和DenseNet-121，这两个模型都在ImageNet数据的数百万张图像上进行了预训练，作为集成的两个预训练模型[3, 6]。ResNet-50的架构包含残差连接，有助于缓解梯度消失问题，从而改善深层网络的学习。另一方面，DenseNet-121具有密集连接性，其中每一层都与其他所有层相连，这增强了特征传播并减少了参数数量，从而提高了性能。由于架构差异，两个模型可能产生不同的输出。通过将它们集成在一起，我们结合了两个模型的优势。

ResNet-50和DenseNet模型是一个很好的选择，因为我们的问题本质上是一个图像分类问题，并且这些模型在ImageNet上训练了权重，应该能够识别通用的图像模式和特征。在进行迁移学习时，预训练模型会与新的层堆叠，或者至少与一层堆叠，以匹配第二个任务的输出维度。这里，只有最后的全连接层被替换为一个输出张量大小与合金类型数量相匹配的层。由于ImageNet可能不包含许多与合金微观结构非常相似的图像，我们微调了输出层和内部层的权重。为此，我们保持冻结的默认设置，即不冻结。整体模型从基础预训练模型导入权重，并在我们的小数据集上进行微调，从而解决了我们的问题（图2）。

## 2 编码任务的表述

### 2.1 提示工程方法

在描述提示之前，我们先简要讨论一下提示工程方法。虽然简洁的问题陈述可能就足够了，但由此生成的代码可能会存在问题。最好的情况是，GPT-4会留给用户某些编程选择，并告诉他们何时需要做出何种选择以及如何实现。最坏的情况是，用户必须自己排查错误并重新提示以修复问题。通过描述所有用户期望（包括实现细节），可以使GPT-4更“知情”，从而减少此类错误。

如果用户不知道实现细节，例如训练、验证和测试的数据划分比例、使用哪种优化方法、是否应该实施数据增强等技术，可以从现有研究中获取这些信息，或者更好的做法是直接询问GPT-4。将问题陈述提供给它，并询问实现细节。对于我们的问题，GPT-4给出了正确的建议，例如数据增强和集成技术，以及使用哪些模型。将这些信息包含在主提示中。一个足够详细的提示对于避免多次补充提示和代码更新是必要的，因为在这些过程中可能会出现变量名或实现逻辑改变等一致性问题。

### 2.2 提示

我们现在提供给GPT-4的提示。它包含了数据和模型的详细描述。我们还提供了以下实现细节：数据划分的说明、选择的深度学习框架（PyTorch）、优化方法、学习率调度器（这里使用了ReduceLROnPlateau；如果验证损失在给定的epoch数内保持平稳，它会按给定幅度降低学习率）、GPU设备（明确提到了MPS，因为这个程序最初是为Mac构建的）以及可视化说明。我们还明确指示进行数据增强和使用集成方法。数据增强是一种技术，其中训练数据的随机切片会以简单的方式进行变换，例如翻转、旋转或颜色调整。这种增加的数据方差有助于防止模型过拟合训练数据，通过鼓励它学习更通用的特征。不同的模型有不同的优缺点，集成方法结合了这些模型的结果，从而结合了优点并缓解了缺点。

我们的目标是仅通过一个主提示生成完全可用的代码。然而，一些补充提示是必要的。这些将在第5节中讨论。

## 3 代码清单

基于图3中描述的提示，GPT-4生成了此处列出的代码。

```
#### Import necessary libraries
import os
import copy
import pandas as pd
import random
import numpy as np
from sklearn.model_selection import train_test_split
import torch
from torchvision import transforms, models
from torch.utils.data import DataLoader
import torch.nn as nn
import torch.optim as optim
from sklearn.metrics import accuracy_score
import matplotlib.pyplot as plt
from PIL import Image
from sklearn.preprocessing import LabelEncoder

#### Set random seeds for reproducibility
random_seed = 99
torch.manual_seed(random_seed)
torch.cuda.manual_seed(random_seed)
np.random.seed(random_seed)
random.seed(random_seed)
```

```
#### Data Preparation

#### Directory path
base_path = '/Users/adityadeshmukh/Desktop/RJSC'

#### Alloy folders
alloy_folders = {
    'hr_alloys20220208': 'hr',
    'CPJ_alloys': 'cpj',
    'P92 OTHER': 'p92'
}

#### Creating a dataframe
data = {'alloy': [], 'image': [], 'alloy type': []}

#### Looping through each main folder and its subfolders
for folder, alloy in alloy_folders.items():
    folder_path = os.path.join(base_path, folder)
    for subfolder in os.listdir(folder_path):
        subfolder_path = os.path.join(folder_path, subfolder)
        if os.path.isdir(subfolder_path):
            for file in os.listdir(subfolder_path):
                if file.endswith('.bmp'):
                    file_path = os.path.join(subfolder_path, file)
                    data['alloy'].append(alloy)
                    data['image'].append(file_path)
                    data['alloy type'].append(subfolder)

#### Converting to pandas DataFrame
df = pd.DataFrame(data)
print(df.head())

#### Label Encoding: Convert string labels to numerical labels (which is what the model expects)
label_encoder = LabelEncoder()
df['alloy type'] = label_encoder.fit_transform(df['alloy type'])

#### Splitting data
#### the first line splits data into training:test sets in the ratio 70:30.
#### the second line splits the test set into two halves: validation set and test set.
#### so that ultimately we have train:valid:test = 70:15:15
train_df, test_df = train_test_split(df, test_size=0.3, stratify=df['alloy type'], random_state=random_seed)
val_df, test_df = train_test_split(test_df, test_size=0.5, stratify=test_df['alloy type'], random_state=random_seed)

#### Data augmentation and normalization.
#### Two different sets of transformations are necessary because data augmentation transformations
#### only apply to the training set, not test and validation.
data_transforms = {
    'train': transforms.Compose([
        transforms.ToTensor(),
        # Crop the top and bottom 25 pixels to remove miscellaneous SEM annotations
        transforms.Lambda(lambda x: x[:, 25:-25, :]),
        # Randomly crop and resize images to 224x224 (required for pre-trained models)
        transforms.RandomResizedCrop(224),
        # Randomly apply horizontal flipping and rotation for data augmentation:
        # Each time an image is loaded during training, the DataLoader applies the transformations randomly.
        # Essentially, this means the model sees slightly different versions of the training images throughout
        # the training process, which helps it generalize better by learning from a more diverse set of data
        # representations.
        transforms.RandomHorizontalFlip(),
        transforms.RandomRotation(15),
        # Normalize images based on pre-defined mean and standard deviation of ImageNet dataset
        transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
    ]),
    'val': transforms.Compose([
        transforms.ToTensor(),
        transforms.Lambda(lambda x: x[:, 25:-25, :]),
        transforms.Resize((224, 224)),
        transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
    ]),
}

#### Custom dataset class to load images and apply transformations
class SteelDataset(torch.utils.data.Dataset):
    def __init__(self, dataframe, transform=None):
        self.dataframe = dataframe
        self.transform = transform

    def __len__(self):
        return len(self.dataframe)

    def __getitem__(self, idx):
        img_name = self.dataframe.iloc[idx, 1]
        image = Image.open(img_name)
        label = self.dataframe.iloc[idx, 2]

        if self.transform:
            image = self.transform(image)

        return image, label


#### Datasets
train_dataset = SteelDataset(train_df, transform=data_transforms['train'])
val_dataset = SteelDataset(val_df, transform=data_transforms['val'])
test_dataset = SteelDataset(test_df, transform=data_transforms['val'])

#### DataLoaders in PyTorch are iterators that enable efficient
#### loading of data during the training, validation,
#### and testing phases of a machine learning model.
batch_size = 32
train_loader = DataLoader(train_dataset, batch_size=batch_size,
                         shuffle=True, worker_init_fn=lambda _: np.random.seed(random_seed))
val_loader = DataLoader(val_dataset, batch_size=batch_size,
                       worker_init_fn=lambda _: np.random.seed(random_seed))
test_loader = DataLoader(test_dataset, batch_size=batch_size,
                        worker_init_fn=lambda _: np.random.seed(random_seed))

#### Device configuration
#### if your device has a gpu, it needs to be declared explicitly
#### . For macbooks, the gpu is mps.
#### if you use windows or linux, you should try cuda instead.
device = torch.device("mps" if torch.backends.mps.is_available() else "cpu")

#### Load and modify pretrained models
def load_model(model_name, num_classes):
    if model_name == "resnet":
        # When pretrained=True, it means that the model is
        # initialized with weights that have already been learned
        # .
        model = models.resnet50(pretrained=True)
        # This line extracts the number of input features to
        # the last fully connected layer (fc)
        num_ftrs = model.fc.in_features
        # This line replaces the last fc with a new fc
        # tailored for our task by setting its output to number
        # of classes,
        # or number of steel alloys.
        model.fc = nn.Linear(num_ftrs, num_classes)
    elif model_name == "densenet":
        model = models.densenet121(pretrained=True)
        num_ftrs = model.classifier.in_features
        model.classifier = nn.Linear(num_ftrs, num_classes)
    return model


#### Number of classes
num_classes = len(df['alloy type'].unique())

#### Load models
resnet = load_model("resnet", num_classes).to(device)
densenet = load_model("densenet", num_classes).to(device)
torch.manual_seed(random_seed)
torch.cuda.manual_seed(random_seed)

#### Loss and optimizer
```

### 损失函数量化了模型预测与训练数据中标签的匹配程度。优化器（此处为随机梯度下降）是一种算法，用于在训练过程中调整神经网络的参数（权重和偏置），以最小化损失。

```python
criterion = nn.CrossEntropyLoss()
#### Momentum is generally set to 0.9. LR, the learning rate, will be tuned.
optimizer_resnet = optim.SGD(resnet.parameters(), lr=0.001, momentum=0.9)
optimizer_densenet = optim.SGD(densenet.parameters(), lr=0.001, momentum=0.9)

#### Learning rate scheduler.
#### LR is tuned in this way: if the loss plateaus for 5 epochs (iterations), LR is reduced by a factor of 0.1
scheduler_resnet = optim.lr_scheduler.ReduceLROnPlateau(
    optimizer_resnet, 'min', factor=0.1, patience=5, verbose=True)
scheduler_densenet = optim.lr_scheduler.ReduceLROnPlateau(
    optimizer_densenet, 'min', factor=0.1, patience=5, verbose=True)
```

### 训练函数
在机器学习中，数据以数据加载器的形式输入模型，进行多次迭代，称为训练周期。在每个训练周期中，模型尝试学习能使训练损失最小化的最优权重。该模型随后在验证周期中使用验证数据进行评估。通过调整超参数以获得更低的验证损失。每个周期的准确率也会被记录。最终返回具有最佳验证准确率的模型，以及完整的训练损失、训练准确率、验证损失和验证准确率历史记录。

```python
def train_model(model, dataloaders, criterion, optimizer, scheduler, num_epochs=25):
    best_acc = 0.0
    # Initialize arrays to store metrics
    train_losses, val_losses, train_accs, val_accs = [], [], [], []

    for epoch in range(num_epochs):
        print('Epoch {}/{}'.format(epoch, num_epochs - 1))
        print('-' * 10)

        # Each epoch has a training and validation phase
        for phase in ['train', 'val']:
            if phase == 'train':
                model.train()  # Set model to training mode. Here weights are learned.
            else:
                model.eval()   # Set model to evaluate mode. Here we only use the learned weights to make predictions.

            running_loss = 0.0
            running_corrects = 0

            # Iterate over data
            for inputs, labels in dataloaders[phase]:
                inputs = inputs.to(device)
                labels = labels.to(device)

                # Zero the parameter gradients
                optimizer.zero_grad()

                # Forward
                with torch.set_grad_enabled(phase == 'train'):
                    outputs = model(inputs)
                    _, preds = torch.max(outputs, 1)
                    loss = criterion(outputs, labels)

                    # Backward + optimize only if in training phase
                    if phase == 'train':
                        loss.backward()
                        optimizer.step()

                # Statistics
                running_loss += loss.item() * inputs.size(0)
                running_corrects += torch.sum(preds == labels.data)

            epoch_loss = running_loss / len(dataloaders[phase].dataset)
            epoch_acc = running_corrects.float() / len(dataloaders[phase].dataset)

            # Record metrics
            if phase == 'train':
                train_losses.append(epoch_loss)
                train_accs.append(epoch_acc.item())
            else:
                val_losses.append(epoch_loss)
                val_accs.append(epoch_acc.item())
                scheduler.step(epoch_loss)  # Adjust learning rate based on validation loss

            print('{} Loss: {:.4f} Acc: {:.4f}'.format(phase, epoch_loss, epoch_acc))

            # Deep copy the best-performing model
            if phase == 'val' and epoch_acc > best_acc:
                best_acc = epoch_acc
                best_model_wts = copy.deepcopy(model.state_dict())

        print()

    print('Best val Acc: {:4f}'.format(best_acc))

    # Load best model weights
    model.load_state_dict(best_model_wts)

    return model, train_losses, val_losses, train_accs, val_accs
```

```python
#### this function plots train_losses, val_losses and train_accs, val_accs in two graphs.
def plot_performance(train_losses, val_losses, train_accs, val_accs, file_name):
    np.random.seed(random_seed)
    plt.figure(figsize=(12, 5))

    plt.subplot(1, 2, 1)
    plt.plot(train_losses, label='Training loss')
    plt.plot(val_losses, label='Validation loss')
    plt.title('Training and Validation Loss')
    plt.xlabel('Epochs')
    plt.ylabel('Loss')
    plt.legend()

    plt.subplot(1, 2, 2)
    plt.plot(train_accs, label='Training accuracy')
    plt.plot(val_accs, label='Validation accuracy')
    plt.title('Training and Validation Accuracy')
    plt.xlabel('Epochs')
    plt.ylabel('Accuracy')
    plt.legend()
    plt.savefig(file_name)
```

```python
#### Train models
dataloaders = {'train': train_loader, 'val': val_loader}
print('\n RESNET-50_______________________________ \n')
resnet, resnet_train_loss, resnet_val_loss, resnet_train_acc, resnet_val_acc = train_model(resnet, dataloaders, criterion, optimizer_resnet, scheduler_resnet, num_epochs=500)
print('\n DENSENET-121_______________________________ \n')
densenet, densenet_train_loss, densenet_val_loss, densenet_train_acc, densenet_val_acc = train_model(densenet, dataloaders, criterion, optimizer_densenet, scheduler_densenet, num_epochs=500)

torch.save(resnet.state_dict(), 'resnet_model.pth')
torch.save(densenet.state_dict(), 'densenet_model.pth')
```

### 集成
我们对两个模型的输出取平均值，并使用此平均输出进行预测。

```python
class AveragingEnsemble(nn.Module):
    def __init__(self, modelA, modelB):
        super(AveragingEnsemble, self).__init__()
        self.modelA = modelA
        self.modelB = modelB

    def forward(self, x):
        # Get predictions from both models
        outputA = self.modelA(x)
        outputB = self.modelB(x)

        # Average the predictions
        average_output = (outputA + outputB) / 2
        return average_output

ensemble_model = AveragingEnsemble(resnet, densenet)
```

```python
#### Evaluate Ensemble
def evaluate_model(model, dataloader):
    model.eval()
    all_preds = []
    all_labels = []
    with torch.no_grad():
        for inputs, labels in dataloader:
            inputs = inputs.to(device)
            labels = labels.to(device)
            outputs = model(inputs)
            _, preds = torch.max(outputs, 1)
            all_preds.extend(preds.tolist())
            all_labels.extend(labels.tolist())

    accuracy = accuracy_score(all_labels, all_preds)
    return accuracy


test_accuracy = evaluate_model(ensemble_model, test_loader)
print('Test Accuracy of Ensemble: {:.4f}%'.format(test_accuracy * 100))

#### Plotting functions
plot_performance(resnet_train_loss, resnet_val_loss, resnet_train_acc, resnet_val_acc, "res1.png")
plot_performance(densenet_train_loss, densenet_val_loss, densenet_train_acc, densenet_val_acc, "res2.png")
```

代码清单 6.1  由 ChatGPT-4 生成的用于分类微观结构的程序

我需要一个 Python 程序，使用迁移学习根据合金类型对钢材微观结构图像进行分类。下面提供了数据和模型的描述。

### 数据

我在目录 /Users/adityadeshmukh/Desktop/RJSC 中有三个钢材微观结构图像文件夹。每个文件夹描述如下：

- 文件夹 ‘hr_alloys20220208’ 包含 HR 合金的初始微观结构。
  - 它包含 11 个子文件夹，子文件夹标题对应特定的 HR 合金。
  - 每个子文件夹中的 ‘.bmp’ 文件是该特定合金的原始微观结构图像。
- 文件夹 ‘CPJ_alloys’ 包含 CPJ 合金的初始微观结构。
  - 它包含 18 个子文件夹，子文件夹标题对应特定的 CPJ 合金。
  - 每个子文件夹中的 ‘.bmp’ 文件是该特定合金的原始微观结构图像。
- 文件夹 ‘P92 OTHER’ 包含 P92 合金的初始微观结构。
  - 它包含 4 个子文件夹，子文件夹标题对应特定的 P92 合金。
  - 每个子文件夹中的 ‘.bmp’ 文件是该特定合金的原始微观结构图像。

请注意，所有三个文件夹和子文件夹的命名和项目数量都不同。你首先需要创建一个包含三列的 pandas 数据框：‘alloy’（cpj、hr 或 p92）、‘image’（.bmp 图像文件的路径）、‘alloy type’（图像所在子文件夹的名称，即特定合金）。

### 模型

- 迁移学习需要一个预训练模型。请评论 ResNet-50 和 DenseNet-121 对于此任务的可行性。对两者都进行微调并创建一个集成模型。
- 使用 PyTorch 框架。
- 将 GPU 设备设置为 ‘mps’。
- 微调时，确保不冻结任何层。

图 3 用于分类微观结构的提示

## 4 性能

图4和图5分别展示了微调后的ResNet-50模型和微调后的DenseNet-121模型的性能。对于这两个模型，随着训练轮数的增加，训练损失和验证损失均下降，因此训练准确率和验证准确率均上升。在最后一个训练轮次，我们观察到ResNet-50和DenseNet-121的验证准确率分别为97.6190%和98.4127%，如表1所示，集成模型的测试准确率为99.2063%。

![](img/2c3862d08f86317d19b10d042ed1853d_141_0.png)

图4 ResNet50模型性能。（左：）训练与验证损失。（右：）训练与验证准确率

![](img/2c3862d08f86317d19b10d042ed1853d_142_0.png)

![](img/2c3862d08f86317d19b10d042ed1853d_142_1.png)

图5 DenseNet121模型性能。（左：）训练与验证损失。（右：）训练与验证准确率

表1 模型性能比较

| | ResNet-50 | DenseNet-121 | 集成模型 |
|---|---|---|---|
| 验证准确率 | 97.6190% | 98.4127% | |
| 测试准确率 | | | 99.2063% |

图6展示了从测试集中随机抽取的12张图像。真实标签与预测标签高度一致。请注意，由于使用了ImageNet归一化，这些图像与图1中显示的样本图像看起来有所不同；这是在使用ResNet-50等预训练模型进行预处理时的必要步骤。

在图4和图5的左侧，观察到验证损失几乎始终小于训练损失，这可能有多种原因。增强后的数据可能对模型来说更难学习，而且由于数据增强变换仅应用于训练集的部分样本，而完全不应用于验证集，因此验证结果不受影响。较小的数据集（验证集）比更大的数据集（训练集）具有更小的内在方差；回想它们70:15的比例。或者，这仅仅是数据划分恰好适合这种行为的一个偶然情况。

基于显微组织图像的合金分类迁移学习

141

![](img/2c3862d08f86317d19b10d042ed1853d_143_0.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_1.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_2.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_3.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_4.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_5.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_6.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_7.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_8.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_9.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_10.png)

![](img/2c3862d08f86317d19b10d042ed1853d_143_11.png)

图6 从测试集中随机抽取的12张图像及其真实标签和预测标签

## 5 讨论

结果表明，GPT-4在为使用迁移学习对钢显微组织的SEM扫描图像进行分类的问题生成可运行代码方面是成功的。虽然几乎全部代码都是通过主提示生成的，但为了实现完全功能的代码，通过补充提示进行了一些微调是必要的。

### 5.1 错误

错误在下面分为三类进行描述：主要错误，即需要修正才能使代码运行的错误；次要错误，即代码可以运行但性能不佳的错误；以及被忽略的任务。

#### 5.1.1 主要错误

- 某些函数所需的导入语句并非总是默认编写（例如，`from PIL import Image`）。
- 在创建数据框时，遍历相关目录需要异常处理以忽略由于Mac上存在的`.DS_Store`文件导致的`Not a directory`错误。请注意，对此类错误的事先处理是一种不应期望LLM具备的远见，因为这是一个例外，而非规范。因此，这不一定是缺点。
- 需要标签编码，因为原始标签是字符串，而PyTorch需要数字。执行`labels = labels.to(device)`时遇到`AttributeError: 'tuple' object has no attribute 'to'`。这表明标签是一个元组，而预期是一个PyTorch张量。

#### 5.1.2 次要错误

- 图像预处理中需要额外的变换来裁剪图像的顶部和底部部分，因为这些条带包含杂项的SEM注释。GPT-4无法——也不应被期望——修复它甚至不知道的此类特定错误。然而，后文描述的修复方法很简单。
- 学习率调度器步长最初是基于训练损失而非验证损失进行的。
- 初始集成模型使用了一个神经网络，该网络包含一个线性层，用于组合两个模型（ResNet-50和DenseNet-121）的单独输出，以及ReLU。其性能相当差。根据要求，它被替换为平均操作。
- 使用了学习率调度器参数的默认值。我们测试了多个模型来调整这些值。GPT-4没有提供独特的指导来引导这些值，但优化需要通过反复尝试来扫描超参数空间。这显然超出了LLM自身能做的范围。

#### 5.1.3 被忽略的任务

每个训练轮次的训练损失、训练准确率、验证损失和验证准确率均未被记录。可视化任务被完全忽略。

### 5.2 修复

上述错误很容易修复。GPT-4擅长故障排除；只需将Python IDE遇到的错误复制粘贴到GPT-4中即可。GPT-4会给出一个或多个潜在解决方案。有些错误相当隐蔽。GPT-4一开始并未弄清楚标签编码的情况。它首先检查了SteelDataset类的`__getitem__`方法以及训练循环内的标签解包。当我们明确指出这两者都正确时，它列出了更多可能性。其中之一是标签转换，这提醒我们标签最初是字符串，而PyTorch要求标签进行数字编码。GPT-4最终建议使用标签编码。这是一个过程；然而，如果在主提示中直接指出这一点，本可以避免。在修复其他问题时，例如替换集成函数或获取之前被忽略任务的代码，简单的指令通常就足够了。表2列出了这些补充提示。

除了这些修复外，代码还进行了轻微修改以使结果可复现；只要随机种子保持不变（其目的是保持程序中生成的随机数的一致性），每次都会得到相同的结果。请注意，我们训练模型500个轮次是为了观察长期是否有任何学习发生。然而，仅用50个轮次也能达到类似的结果。

表2 修改与补充提示

| 修改 | 补充提示 |
| :--- | :--- |
| 新的集成函数 | 给我一个简单取平均值的集成方法 |
| 学习率步长修正 | 修复这个，使其基于验证损失进行调度器步长更新 |
| 可视化函数 | 我需要存储每个轮次的验证损失、验证准确率、训练损失、训练准确率数组，以便稍后打印。同时实现这个功能，并给我可视化性能的代码 |

## 6 结论

我们通过GPT-4获得了一个可运行的代码，用于根据合金的SEM扫描图像预测其微观结构。最终模型是两个预训练模型ResNet-50和DenseNet-121的集成，这两个模型在一个包含33种不同类型9% Cr钢微观结构SEM扫描图像的训练集上进行了微调。该模型在测试集上达到了99.20%的准确率，表明其性能相当出色。

GPT-4擅长解析提示、理解提示、编写代码、在需要时进行广义上以及逐行的代码解释，并且生成的代码文档也十分完善。提供足够详细的提示会很有帮助，这些提示不仅应包含问题性质的信息，还应包含实现细节。通过简单地向GPT-4提供遇到的错误回溯信息，故障排除变得很容易。需要修改或重写的代码可以通过额外的简单提示进行编辑。

通过解决这个问题，我们证明了在人类干预下，GPT-4能够为计算材料科学中常见的计算机视觉任务（如图像分类）生成代码。

## 参考文献

1.  Agrawal, A. & Choudhary, A. 视角：材料信息学与大数据：实现材料科学中的“第四范式”。*Apl Materials*. **4** (2016)
2.  Zhuang, F., Qi, Z., Duan, K., Xi, D., Zhu, Y., Zhu, H., Xiong, H. & He, Q. 迁移学习综述。*Proceedings Of The IEEE*. **109**, 43-76 (2021)
3.  He, K., Zhang, X., Ren, S. & Sun, J. 用于图像识别的深度残差学习。*Proceedings Of The IEEE Conference On Computer Vision And Pattern Recognition*. pp. 770-778 (2016)
4.  Rozman, K., Doğan, Ö., Chinn, R., Jablonski, P., Detrois, M. & Gao, M. 用于9% Cr钢微观结构机器学习的数据集。*Data In Brief*. **45** pp. 108714 (2022)
5.  Choudhary, Kamal, et al. 深度学习方法在材料科学中的最新进展与应用。*Npj Computational Materials*, vol. 8, no. 1, 2022, pp. 1-26. www.nature.com, https://doi.org/10.1038/s41524-022-00734-6.
6.  Huang, G., Liu, Z., Van Der Maaten, L. & Weinberger, K. 密集连接的卷积网络。*2017 IEEE Conference On Computer Vision And Pattern Recognition (CVPR)* https://doi.org/10.1109/cvpr.2017.243

# 用于微观结构图像分割的迁移学习

Rahul Narkhede 和 Bernhard Eidel

**摘要** 微观结构分割是材料科学中的一项关键任务，它有助于详细的材料表征以及建立加工-结构-性能关联。图像分割是计算机视觉中的一项经典技术，已有多种深度学习模型可用于此任务。此外，迁移学习可以通过使用在大型数据集上预训练的参数来初始化模型，从而提升这些深度学习模型在新数据集上的性能。在本章中，迁移学习被应用于使用一个名为MicroNet的大型显微图像数据集预训练的模型，对镍基高温合金微观结构图像进行分割。我们指示ChatGPT Plus上的GPT-4生成执行此任务的Python代码。通过精心设计的提示序列，GPT-4在实现该任务方面提供了有希望的结果。同时，我们也考虑了提示设计、错误处理和结果测试等方面。

## 1 引言

图像分割是视觉数据分析的一项基础技术，它能够根据不同的特征区分图像中的物体。这项技术在材料科学中对于微观结构的量化和分析尤为重要，这是理解材料性能和行为的基础。传统上，分割是手动或通过半自动化方法完成的，这可能既费力又容易出错。随着计算机视觉和机器学习的出现，已经开发出更复杂和自动化的方法，显著提高了准确性和效率[1, 2]。

迁移学习是机器学习中一种强大的策略，其中为一个任务开发的模型被重新用于第二个相关任务。这种方法在数据稀缺或从头训练新模型在计算上代价高昂的环境中尤其有价值。通过利用在大型数据集上预训练的模型，迁移学习不仅节省资源，还提高了模型准确性，使其成为数据获取具有挑战性领域的重要工具[3]。

在现有的几种深度学习架构中，ResNet50 [4]架构以其深度和残差连接的使用而闻名，这使得训练比以前可行的网络深得多的网络成为可能。该架构擅长提取对准确分割至关重要的详细特征，因此经常被用作分割任务中的编码器。编码器将输入图像转换为丰富、特征密集的表示，以便模型捕获图像上下文。然后，这些表示通过解码器架构（如UNet++）被转换回有意义的分割图。UNet++ [5]是对经典UNet架构的改进，在分割精度上有所提升。微观结构分割任务的整体框架如图1所示。

本章的任务是应用迁移学习，将镍基高温合金的微观结构图像分割为基体、二次相和三次相。为此，它使用ResNet50架构作为编码器，UNet++作为解码器。编码器在一个名为MicroNet的大型显微数据集上进行了预训练。因此，应用预训练编码器意味着使用迁移学习来分割镍基高温合金数据集。本章的工作主要基于[6]作为补充材料提供的名为`multiclass_segmentation_example.ipynb`的示例笔记本。此分割任务包含以下关键步骤：

-   **数据准备**：自动提取图像并将其与相应的掩模关联，为监督学习建立真实标签。
-   **数据增强**：应用旋转、翻转以及亮度和对比度调整等变换，以增强模型的鲁棒性。
-   **模型构建**：基于在MicroNet数据集上预训练的ResNet50编码器和UNet++解码器构建模型。
-   **损失函数**：整合Dice损失和二元交叉熵（BCE）损失，以优化分割重叠度和逐像素分类准确性。
-   **性能指标**：采用交并比（IoU）来量化模型性能，这是分割模型评估中的标准指标。
-   **模型训练与早停**：基于IoU改进实施早停，以防止过拟合。
-   **测试与可视化**：在未见过的数据上评估模型，并可视化结果以定性评估性能。

![](img/2c3862d08f86317d19b10d042ed1853d_149_0.png)

图1 示意图展示了使用在MicroNet数据集上预训练的编码器，通过迁移学习进行微观结构图像分割。编码器（顶部），如ResNet50，是一个卷积神经网络，后面跟着一个密集神经网络分类器（显示在顶部的灰色矩形框中），该分类器经过训练，可将显微图像分类为不同的材料类别。编码器在包含超过100,000张微观结构图像的MicroNet数据集上进行了预训练。通过迁移学习，预训练的编码器随后被用于编码器-解码器分割模型（显示在底部），然后在一个小型的微观结构图像数据集上进行训练，以将微观结构分割成不同的类别。

## 2 提示

用于微观结构图像分割的Python代码由GPT-4生成。此任务需要数据预处理、使用预训练权重构建深度学习模型、实现具有多重复杂性的训练流程、评估模型性能以及可视化预测结果。它还涉及实现来自多个Python库的方法。考虑到这些方面，我们决定将GPT-4指导为多个子任务，其中包括所有上述步骤的细节。此外，还观察到，将此分割任务的所有细节作为一个一次性提示提供，会导致生成不完整的Python代码，并且忽略了某些指令。利用提示工程的基本原理，并且有时使用GPT-4将其步骤总结为精炼的在起草了提示词后，我们设计了一个结构清晰、指令详尽的提示序列。这个过程涉及多次迭代并解决了若干错误，这些内容也将在后续章节中讨论。

该提示序列基于典型的迁移学习和图像分割任务所涉及的步骤：

- 包含所有子任务通用指令的系统提示
- 加载和预处理数据
    - 导入显微结构图像并为掩膜分配类别。
    - 通过随机图像变换来增强数据集。
    - 加载增强后的数据用于模型训练和推理。
- 模型设置
    - 使用预训练权重构建模型。
    - 创建损失函数和评估模型性能的指标。
- 训练和测试模型
    - 设置训练和验证循环。
    - 评估模型性能并可视化预测精度。

考虑到这些步骤，我们使用了六个提示来生成分割任务所需的Python代码：

- **提示1：** 系统提示
- **提示2：** 数据集配置
- **提示3：** 数据增强和数据加载
- **提示4：** 模型设置、损失函数和指标
- **提示5：** 训练循环设置
- **提示6：** 模型测试和预测可视化。

### 2.1 系统提示

系统提示将聊天机器人引导至特定任务。在这个系统提示中，ChatGPT 4被指示扮演一个具备执行分割任务所需库和知识的角色。通过这样的系统提示，聊天机器人还收到了具体指令，以缓解生成代码中持续出现的错误。

针对图2所示的提示，ChatGPT 4确认已准备好帮助用户完成任务，并期待进一步的指令。

> **提示1**
你是一名计算机视觉和机器学习专家工程师。你具备深度学习的基础知识、方法及其工作原理，以及用于图像分类和分割的流行深度学习架构。你特别精通PyTorch及相关库，如albumentations、segmentation_models_pytorch、DataLoader等。你可以从URL加载预训练模型，并针对手头的具体任务进行微调。你编写无错误的代码。具体来说，你的代码在深度学习过程中各种张量和数组的维度上不会遇到任何问题。你在呈现代码前会分析其中的任何错误。你生成带有文档的完整代码。你只编写被要求部分的代码，不涉及额外步骤。只执行明确指示的内容。除非被要求，否则不展示示例用法。你在整个代码中跟踪矩阵维度并处理任何维度错误。你还确保任何torch张量在转换为NumPy数组之前都被移动到CPU。任何数组维度错误都会给你的表现留下不良评分。我想要完成的任务很复杂，我将逐步告诉你指令。

图2 在提供分割任务具体指令前提供给ChatGPT 4的系统提示

### 2.2 加载和预处理数据

作为分割任务的第一步也是关键步骤之一，ChatGPT 4收到了所有细节，以便以合适的格式加载数据，用于后续处理和应用深度学习模型进行分割。

该提示首先简要描述了整体分割任务，并提供了模型架构的详细信息。这个简短描述为聊天机器人在后续回复中提供了上下文。还要求添加随机种子以确保结果可复现。

提示中指定了训练、验证和测试数据的位置。还指定了图像和掩膜的尺寸及其文件格式。给出了读取图像和掩膜，然后为掩膜分配类别的具体代码指令。详细的指令对于保持标注掩膜与图像的正确对应至关重要。

预处理图像涉及数据增强和图像数据归一化。图像分割中的数据增强涉及对现有图像应用翻转、旋转以及对比度和亮度调整等变换，以增强数据集多样性和模型泛化能力，而无需增加原始图像数量。这种方法有助于防止过拟合，尤其是在数据集较小或多样性不足的情况下。增强后，使用预训练模型（本例中为使用'imagenet'数据集预训练的'ResNet50'模型）的均值和标准差对图像进行归一化。

**提示2**
数据集配置：

- 数据集路径：
    - 基础目录：`./Super1`
    - 训练图像：`base_directory/train`
    - 训练掩膜：`base_directory/train_annot`
    - 验证图像：`base_directory/val`
    - 验证掩膜：`base_directory/val_annot`
    - 测试图像：`base_directory/test`
    - 测试掩膜：`base_directory/text_annot`

- 图像和掩膜格式：图像和掩膜均为`.tif`格式，形状为(512, 512, 3)。请注意，图像名称例如为`spot3_0d_3.tif`，其对应的掩膜名称为`spot3_0d_3_mask.tif`。

- 包含一个自定义数据集类，用于处理图像和掩膜加载、应用变换以及解析特定类别的掩膜。

- 使用`cv2.cvtColor`配合`cv2.COLOR_BGR2RBG`参数读取图像。使用`cv2.imread(mask_path, 1)`读取掩膜。不要使用`cv2.COLOR_BGR2RGB`，因为它会改变顺序。

- 从掩膜中提取类别。使用以下掩膜颜色并将其分配给数据集中的类别。掩膜类别颜色：
    - 基质：`[0, 0, 0]`
    - 次级：`[255, 0, 0]`
    - 三级：`[0, 0, 255]`

为每个类别创建二值掩膜，并通过检查上述类别颜色分配名称'matrix'、'secondary'和'tertiary'。然后再次更新第一个掩膜，即'matrix'，因为它是由提取'secondary'和'tertiary'类别后所有剩余像素形成的。

- 在代码的其余部分使用这个堆叠的掩膜数组作为掩膜的类别。

图3 包含获取数据指令的提示

预处理后的数据随后被传递给数据加载器。数据加载器通过批处理、打乱和准备数据以输入模型，高效地管理训练过程中的数据流。它们处理将数据从数据集加载到内存、实时应用数据增强等变换，并确保数据以适合高效处理的格式提供给模型，从而优化计算资源的使用。

下一个提示向ChatGPT 4提供了预处理数据以及为训练、验证和测试创建数据加载器的具体指令。图4中数据预处理的详细变换和图5中加载最终预处理数据用于模型训练、测试和验证的指令在提示3中提供。

> **提示3**
**数据增强：** 使用'albumentations'库按照以下说明应用变换：

* 创建一个函数'get_training_augmentation'，该函数使用一系列图像变换增强数据，然后对数据进行归一化。以下是管道中包含的变换分解：
    * 翻转：图像以0.75的概率水平翻转。
    * 旋转：图像以1的概率随机旋转90度，意味着每张图像都会被旋转。
    * 高斯噪声：以0.5的概率向图像添加高斯噪声，以模拟图像伪影和传感器噪声。
    * 对比度和亮度调整：
        * CLAHE：增强图像的对比度。
        * 随机亮度和对比度：以0.25的限制调整亮度并修改对比度，随机应用。
        * 随机伽马：调整图像的伽马值。
        这些调整被分组在一个OneOf块中，意味着这些变换中的一个将以0.50的概率随机应用。
    * 锐度和模糊：
        * 锐化：增强图像的锐度。
        * 模糊：应用模糊效果，模糊限制为3。
        这些也位于一个概率为0.50的OneOf块中，确保每个选定的图像应用这些变换中的一个。
    * 颜色调整：
        * 随机亮度和对比度：进一步调整亮度和对比度，并对对比度有特定限制。
        * 色相和饱和度：修改图像的色相和饱和度值。
        这组是另一个概率为0.50的OneOf排列。
    * 归一化：使用'resnet50'编码器的'imagenet'数据集的均值和标准差对数据集中的像素值进行标准化。使用segmentation_models.pytorch中的函数获取均值和标准差值。
    * 张量转换：将图像从NumPy数组转换为PyTorch张量，便于在深度学习模型中使用。
    整套变换使用以下方式组合成管道

**图4** 提示3的第一部分，提供数据预处理的指令

### 2.3 模型设置

对于微观结构图像分割，采用了带有'UNet++'分割模型的'resnet50'编码器。预训练编码器权重从模型设置中的一个URL下载。生成该URL的函数`get_pretrained_microscopy_url`直接沿用自来源[6]。在提示4（图6）中，提供了关于架构和获取预训练编码器权重的源URL的这些细节，以及关于模型设置输入、模型输出激活函数、在可用时使用GPU以及预期输出的更多细节。

为了跟踪模型训练过程中的损失，创建了一个自定义损失函数，该函数结合了Dice损失和二元交叉熵（BCE）损失，如示例笔记本`multiclass_segmentation_example.ipynb`中所用。模型性能使用交并比（IoU）指标进行检查，该指标可从`segmentation_models_pytorch`库中获取。然而，注意到ChatGPT 4并不了解该库中最新版本的IOU函数。为了克服使用IOU指标时持续出现的语法错误，在图7所示的提示4的损失函数和指标部分，提供了一个基于最新版本语法的使用示例。

> **提示4**
> **模型设置**
>
> *   目标：编写一个名为`setup_segmentation_model`的Python函数，该函数初始化一个带有自定义预训练ResNet50编码器的UNet++分割模型。该函数应处理模型下载、初始化以及设置设备兼容性，以便在CPU或GPU上运行。
> *   输入：
>     *   `encoder_name`：一个字符串，指示编码器类型，默认为'resnet50'。
>     *   `class_values`：一个列表，包含分割任务的唯一类别标识符。
>     *   `encoder_weights`：'micronet'或'image-micronet'。这是两个数据集名称，预训练权重可基于它们提供。
> *   模型初始化：
>     *   使用提供的`encoder_name`初始化一个UNet++模型。
>     *   将`encoder_weights`设置为None以跳过默认权重加载。
>     *   模型应接受3通道输入，并根据`class_values`的长度输出类别数量。
>     *   如果是多类别分割，输出层激活使用'softmax2d'。如果是二元分割，使用'sigmoid'函数。
> *   设备兼容性：确定CUDA是否可用于GPU利用；如果不可用，则默认使用CPU。相应地设置加载模型的映射。
> *   加载自定义权重：
>     *   使用以下函数生成加载模型的URL：`get_pretrained_microscopy_url('resnet50', encoder_weights)`。我已有此函数，无需编写代码，直接使用即可。
>     *   然后使用以下方式将预训练编码器权重设置到UNet++架构的编码器：`model.encoder.load_state_dict(model_zoo.load_url(url, map_location=map))`
> *   输出：返回初始化并配置好的模型以及模型设置所在的设备，准备好进行训练或推理。
>
> **图6** 设置模型的提示

#### 提示4（续）
损失函数和指标

-   实现一个结合了Dice和二元交叉熵（BCE）的损失函数，并带有针对BCE损失的权重因子。输入必须通过sigmoid函数处理，BCE损失应使用`torch.nn.functional`库的`binary_cross_entropy_with_logits`函数计算。要重塑输入和目标，请使用reshape方法。
-   定义并实现一个用于性能评估的交并比（IoU）指标。该指标应适用于二元或多类别分类的任一情况。你可以使用'segmentation_models_pytorch'库来实现。其IoU指标函数的一个示例如下。

```python
import segmentation_models_pytorch as smp

#### lets assume we have multilabel prediction for 3 classes
output = torch.rand([10, 3, 256, 256])
target = torch.rand([10, 3, 256, 256]).round().long()

#### first compute statistics for true positives, false positives, false negative and
#### true negative "pixels"
tp, fp, fn, tn = smp.metrics.get_stats(output, target, mode='multilabel', threshold=0.5)

#### then compute metrics with required reduction (see metric docs)
iou_score = smp.metrics.iou_score(tp, fp, fn, tn, reduction="micro")
```

-   在模型训练中使用损失函数和IoU函数，我将在后续步骤中指导你。

**图7** 创建损失函数和模型评估指标的提示

### 2.4 训练模型

在设置好训练、验证和测试数据、模型、损失函数和指标之后，需要一个训练模型的函数。该函数应将各个组件整合在一起，并创建训练循环。如图8中的提示所示，ChatGPT 4被指示设置优化器，使用损失作为模型准则，然后建立训练循环。还指示了其他细节，例如通过评估验证数据上的IoU指标来使用早停法以避免过拟合，使用混合精度训练以减少内存使用，以及在给定数量的epoch后定期保存模型检查点。还提供了具体说明以确保消除某些常见错误。

> **提示5**
> **训练循环**
>
> *   **设置：**
>     *   指定Adam优化器，学习率为2e-4。
>     *   使用之前创建的损失函数设置模型训练的准则，其中BCE损失的权重为0.7。
>
> *   **训练循环：**
>     *   在训练模型函数中设置训练和验证循环。
>     *   基于验证损失配置早停法以防止过拟合。允许用户设置早停的耐心值。
>     *   设置详细日志记录以监控每个epoch的训练和验证损失及IoU。为每个epoch包含一个tqdm进度条。
>     *   保存所有epoch的训练和验证损失及IoU，以便在训练后绘制它们。
>     *   使用GradScaler和autocast进行混合精度训练，以减少模型训练期间的内存使用。
>     *   每隔k个epoch保存一次模型检查点。允许用户通过参数决定k值。
>     *   单独保存所有epoch中性能最佳的模型。
>
> *   **确保以下事项以避免错误：**
>     *   确保掩码和输出格式正确，以确保与Dice损失兼容。如果格式和形状不兼容，则引发错误。在错误中提及当前的输出和掩码形状、它们的格式以及兼容性所需的格式。
>     *   确保掩码和输出格式正确，以确保与IoU计算兼容。如果格式和形状不兼容，则引发错误。在错误中提及当前的输出和掩码形状、它们的格式以及兼容性所需的格式。
>     *   根据输出通道的数量，对多类别分割应用softmax，对二元分割应用sigmoid。
>     *   在必要时重塑掩码和输出，以解决任何可能的维度错误。
>     *   如果需要将张量转换为NumPy数组，请先将其移动到CPU再进行转换。
>
> **图8** 设置模型训练的提示

### 2.5 在测试数据上评估模型性能

训练好的模型在测试数据上的性能再次使用IoU指标进行评估，同时也借助可视化来辅助。为此，创建了一个函数，该函数通过实例化训练好的模型，在测试数据上执行一次前向传播。在前向传播过程中，计算测试样本的损失和IoU指标，并返回它们的平均值。为确保此过程无误执行，提示词中包含了前向传播所涉及步骤的分解说明。

预测结果通过两种方式进行可视化：（1）将测试样本的真实掩码与预测掩码进行比较；（2）将预测掩码叠加在真实掩码上，并用不同颜色标记真阳性、真阴性、假阳性和假阴性像素。这两种可视化的函数是根据图9所示的提示词中的指令生成的。

## 3 生成的代码与讨论

本节展示了基于为微观结构图像分割提供的提示词所生成的代码。除了代码清单外，还提到了生成的输出以及对生成代码的一些评述。

### 3.1 加载与预处理数据

根据图3、4和5中的提示词，生成了以下代码清单1。ChatGPT 4生成了一个Python脚本，该脚本导入所需的库，创建一个插入随机种子的函数，然后创建一个名为`MicrostructureDataset`的类，该类根据指定的细节提取图像和掩码，应用转换，并返回包含提取数据的两个变量`images`和`masks`。

针对图4和5中提到的提示词，ChatGPT 4首先创建了函数`get_training_augmentation`，该函数在管道中按提及的顺序设置提示词中提到的所有转换。它还使用了适当的函数`get_preprocessing_fn`，利用在'imagenet'数据集上预训练的'resnet50'模型架构的均值和标准差来归一化图像数据。类似地，也创建了函数`get_validation_augmentation`，该函数仅对图像数据进行归一化。

数据增强后，聊天机器人使用Pytorch中的`DataLoader`函数，结合之前创建的`MicrostructureDataset`，为训练、验证和测试创建数据加载器。最后，还创建了一个可视化函数来绘制增强后的图像及其对应的掩码。

#### 提示词6
模型测试与预测可视化

- 测试模型：创建一个名为`test_model`的Python函数，以可靠地评估分割模型的测试性能：
  - 输入：
    - model：训练好的分割模型，根据训练期间保存的权重设置。
    - test_loader：测试数据的DataLoader。
    - criterion：再次使用损失函数来评估模型。
    - device：模型运行的设备（CPU或GPU）。
  - 功能：
    - 将模型设置为评估模式。
    - 初始化列表以存储按批次计算的测试损失和IoU分数。
    - 使用DataLoader遍历测试数据。
  - 对于每个批次：
    - 将输入和掩码移动到指定设备。
    - 如有必要，使用`.permute`确保掩码形状正确为[batch_size, num_classes, height, width]。
    - 确保掩码数据类型正确（用于criterion的float类型和用于IoU计算的long类型）。
    - 通过模型执行前向传播以获取输出。
    - 对多类分割应用`torch.softmax`，对二元分割应用`torch.sigmoid`。
    - 使用指定的criterion计算损失。
    - 将掩码转换为整数类型以进行IoU计算。
    - 使用`compute_iou`函数计算IoU分数。
    - 将损失和IoU分数分别追加到各自的列表中。
    - 计算所有批次的平均测试损失和IoU分数。
    - 打印并返回平均测试损失和IoU分数。
  - 确保鲁棒性：
    - 在转换为numpy数组进行计算之前，将所有张量移动到CPU。
    - 处理任何与张量形状和数据类型相关的潜在错误，并提供信息丰富的错误消息。
- 可视化预测：创建一个Python函数，将测试图像的预测掩码与真实掩码并排绘制以进行比较。绘制方式为：图像旁边是真实掩码（矩阵、三级和二级），其下方是对应的预测掩码。允许用户决定样本数量。确保正确处理真实掩码、预测掩码和图像尺寸，以避免绘图时出现任何尺寸问题。

图9 测试训练好的模型并可视化预测的提示词

- 可视化预测准确性：创建一个Python函数，将真实掩码和预测掩码叠加，然后显示真阳性像素为白色，真阴性像素为黑色，假阳性像素为蓝色，假阴性像素为粉色。绘制这些叠加的掩码，并在测试样本的每个图像旁边显示相应颜色的像素。在子图开头包含所有像素颜色的通用图例。

使用所有这些函数。加载最佳模型，并通过可视化评估测试性能。

图9（续）

```python
import os
import numpy as np
import cv2
import torch
import random
from torch.utils.data import Dataset, DataLoader
from albumentations import Compose, Normalize, Resize
from albumentations.pytorch import ToTensorV2

#### Set random seeds for reproducibility
SEED = 42
random.seed(SEED)
np.random.seed(SEED)
torch.manual_seed(SEED)
torch.cuda.manual_seed_all(SEED)
torch.backends.cudnn.deterministic = True
torch.backends.cudnn.benchmark = False

#### Load Data from directory

#### Paths to dataset
base_directory = '/kaggle/input/ni-super-alloy/Super1'
train_images_dir = os.path.join(base_directory, 'train')
train_masks_dir = os.path.join(base_directory, 'train_annot')
val_images_dir = os.path.join(base_directory, 'val')
val_masks_dir = os.path.join(base_directory, 'val_annot')
test_images_dir = os.path.join(base_directory, 'test')
test_masks_dir = os.path.join(base_directory, 'test_annot')

class MicrostructureDataset(Dataset):
    def __init__(self, images_dir, masks_dir, transform=None):
        self.images_dir = images_dir
        self.masks_dir = masks_dir
        self.transform = transform
        self.images = sorted(os.listdir(images_dir))
        self.masks = sorted(os.listdir(masks_dir))

    def __len__(self):
        return len(self.images)

    def __getitem__(self, idx):
        # Implementation continues...
```

用于微观结构图像分割的迁移学习

```python
#### Define training augmentations
def get_training_augmentation_pmm():
    return A.Compose([
        A.HorizontalFlip(p=0.75),
        A.RandomRotate90(p=1),
        A.GaussNoise(p=0.5),
        A.OneOf([
            A.CLAHE(),
            A.RandomBrightnessContrast(brightness_limit=0.25, contrast_limit=0.25),
            A.RandomGamma()
        ], p=0.5),
        A.OneOf([
            A.Sharpen(),
            A.Blur(blur_limit=3)
        ], p=0.5),
        A.OneOf([
            A.RandomBrightnessContrast(),
            A.HueSaturationValue()
        ], p=0.5),
        A.Normalize(mean=mean, std=std),
        ToTensorV2()
    ])

#### Define validation augmentations
def get_validation_augmentation():
    return A.Compose([
        A.Normalize(mean=mean, std=std),
        ToTensorV2()
    ])

#### Create DataLoaders and visualize some samples

import matplotlib.pyplot as plt

#### Custom dataset class already defined above

#### Define training, validation, and test datasets with augmentations
train_dataset = MicrostructureDataset(train_images_dir, train_masks_dir, transform=get_training_augmentation_pmm())
val_dataset = MicrostructureDataset(val_images_dir, val_masks_dir, transform=get_validation_augmentation())
test_dataset = MicrostructureDataset(test_images_dir, test_masks_dir, transform=get_validation_augmentation())

#### Define DataLoaders
train_loader = DataLoader(train_dataset, batch_size=4, shuffle=True, num_workers=0)
```

val_loader = DataLoader(val_dataset, batch_size=4, shuffle=False, num_workers=0)
test_loader = DataLoader(test_dataset, batch_size=1, shuffle=False, num_workers=0)

#### 可视化增强图像及其掩码的函数
def visualize_augmentations(dataset, num_samples=4):
    fig, axs = plt.subplots(num_samples, 4, figsize=(20, 5 * num_samples))

    for i in range(num_samples):
        idx = random.randint(0, len(dataset) - 1)
        image, mask = dataset[idx]

        # 将张量转换为numpy数组以便可视化
        image_np = image.permute(1, 2, 0).cpu().numpy()
        mask_np = mask.cpu().numpy()

        # 绘制图像和掩码
        axs[i, 0].imshow(image_np)
        axs[i, 0].set_title("图像")
        axs[i, 1].imshow(mask_np[..., 0], cmap='gray')
        axs[i, 1].set_title("矩阵掩码")
        axs[i, 2].imshow(mask_np[..., 1], cmap='gray')
        axs[i, 2].set_title("次要掩码")
        axs[i, 3].imshow(mask_np[..., 2], cmap='gray')
        axs[i, 3].set_title("第三掩码")

        for j in range(4):
            axs[i, j].axis('off')

    plt.tight_layout()
    plt.show()

#### 可视化增强效果
visualize_augmentations(train_dataset, num_samples=4)

**代码清单 1** 加载和预处理数据

用户可视化增强图像及其掩码非常重要。增强后的图像应体现增强函数中的一些变换，并且这些变换在图像之间应有所不同。此外，所有图像的“矩阵”、“次要”和“第三”掩码应保持一致。一个常见的错误是忽略了在提取“次要”和“第三”掩码后，用所有剩余未分配的像素更新“矩阵”掩码的指令。提取掩码并将其分配给图像中相应像素时的错误会阻碍模型的良好训练。主要问题是像素标签分配不正确，因此即使经过多个epoch的训练，损失仍然较高。图10展示了一张增强图像及其对应的掩码。

![](img/2c3862d08f86317d19b10d042ed1853d_164_0.png)

图 10 增强图像及其对应掩码的示例

### 3.2 模型设置

根据图6的模型设置提示，创建了用于从预训练权重设置分割模型、计算组合Dice和BCE损失以及计算IoU指标的函数。这里还提到了用于生成下载预训练权重URL的函数 `get_pretrained_microscopynet_url`。它直接取自参考文献[6]的GitHub仓库，而非使用ChatGPT 4生成。

```python
import torch
import torch.utils.model_zoo as model_zoo
from segmentation_models_pytorch import UnetPlusPlus
from segmentation_models_pytorch.encoders import get_preprocessing_params

#### 假设 get_pretrained_microscopynet_url 函数已提供
#### from custom_utils import get_pretrained_microscopynet_url

def get_pretrained_microscopynet_url(encoder, encoder_weights,
                                     version=1.1, self_supervision=''):
    """获取下载指定预训练编码器的URL。

    Args:
        encoder (str): 预训练编码器模型名称（例如 resnet50）
        encoder_weights (str): 预训练数据集，可以是 'micronet' 或
            'imagenet-micronet'，后者表示编码器首先在imagenet上预训练，
            然后在microscopynet上微调
        version (float): 使用的模型版本，默认为最新版。
            当前选项为 1.0 或 1.1。
        self_supervision (str): 使用的自监督方法。
            如果未使用自监督，则设置为 ''（默认值）。

    Returns:
        str: 下载预训练模型的URL
    """
    # resnext101_32x8d 的名称存在错误，因此
    # 捕获并返回
    # （目前该模型只有版本1.0，因此
    # 不需要检查版本。）
    if encoder == 'resnext101_32x8d':
        return 'https://nasa-public-data.s3.amazonaws.com/microscopy_segmentation_models/resnext101_pretrained_microscopynet_v1.0.pth.tar'

    # 只有 resnet50/micronet 有版本1.1，所以我现在不打算
    # 把这个弄得过于复杂。
    if encoder != 'resnet50' or encoder_weights != 'micronet':
        version = 1.0

    # 设置自监督
    if self_supervision != '':
        version = 1.0
        self_supervision = '_' + self_supervision

    # 更正URL中的名称
    if encoder_weights == 'micronet':
        encoder_weights = 'microscopynet'
    elif encoder_weights == 'image-micronet':
        encoder_weights = 'imagenet-microscopynet'
    else:
        raise ValueError("encoder_weights 必须是 'micronet' 或 'image-micronet'")

    # 获取URL
    url_base = 'https://nasa-public-data.s3.amazonaws.com/microscopy_segmentation_models/'
    url_end = '_v%s.pth.tar' %str(version)
    return url_base + f'{encoder}{self_supervision}_pretrained_{encoder_weights}' + url_end
```

```python
#### 模型设置

def setup_segmentation_model(encoder_name='resnet50',
    class_values=None, encoder_weights='micronet'):
    if class_values is None:
        raise ValueError("必须提供 class_values，且不应为 None")

    # 确定类别数量
    num_classes = len(class_values)

    # 根据类别数量定义激活函数
    activation = 'softmax2d' if num_classes > 1 else 'sigmoid'

    # 初始化 U-Net++ 模型
    model = UnetPlusPlus(
        encoder_name=encoder_name,
        encoder_weights=None,  # 跳过默认权重加载
        in_channels=3,
        classes=num_classes,
        activation=activation
    )

    # 确定设备
    device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
    map_location = 'cuda' if torch.cuda.is_available() else 'cpu'

    # 加载自定义权重
    url = get_pretrained_microscopynet_url(encoder_name, encoder_weights)
    state_dict = model_zoo.load_url(url, map_location=map_location)
    model.encoder.load_state_dict(state_dict)

    # 将模型移动到相应设备
    model = model.to(device)

    return model, device

#### 损失和IoU指标

import torch
import torch.nn.functional as F
import numpy as np
import segmentation_models_pytorch as smp

#### 组合Dice和BCE损失函数
def dice_bce_loss(inputs, targets, bce_weight=0.5):
    # 对输入应用sigmoid
    inputs = torch.sigmoid(inputs)

    # 展平输入和目标
    inputs = inputs.reshape(-1) #手动
    targets = targets.reshape(-1) #手动

    # 计算Dice损失
    intersection = (inputs * targets).sum()
    dice_loss = 1 - (2. * intersection + 1) / (inputs.sum() + targets.sum() + 1)

    # 使用logits计算BCE损失
    bce_loss = F.binary_cross_entropy_with_logits(inputs, targets.float())

    # 组合Dice和BCE损失
    combined_loss = dice_loss + bce_weight * bce_loss
    return combined_loss

#### 使用smp的IoU指标函数
def compute_iou(output, target):
    # 获取用于IoU计算的统计信息
    tp, fp, fn, tn = smp.metrics.get_stats(output, target, mode='multilabel', threshold=0.5)

    # 计算IoU分数
    iou_score = smp.metrics.iou_score(tp, fp, fn, tn, reduction="micro")
    return iou_score
```

**代码清单 2** 模型设置、损失函数和评估指标函数

如代码清单2所示，创建了一个用于计算组合Dice和BCE损失的函数。在一些试验中，ChatGPT 4忽略了使用 `torch.reshape` 方法改变损失函数中输出和目标维度的具体指令。它使用了 `torch.Tensor.view` 方法，该方法同样可以改变数组维度，但通常不适用于连续和非连续张量。IoU是根据提示中提供的示例计算的。

### 3.3 训练模型

利用所有先前的函数，根据提示图8创建了一个 `train_model` 函数来训练模型。按照提示中的指令创建了一个合适的训练模型函数。然而，确保避免错误的指令并不总是被遵循。然后可以通过向聊天机器人请求示例用法来使用训练模型函数。需要调整epoch数量、早停的耐心参数、学习率以及损失函数中的权重标准，以训练出具有更高IoU指标值的模型。此外，用户还可以提示ChatGPT 4绘制损失值随epoch数量减少的图表。

```python
import os
import torch
import torch.optim as optim
from torch.cuda.amp import GradScaler, autocast
from torch.utils.data import DataLoader
import numpy as np
from tqdm import tqdm

#### 定义训练和验证循环
```

### 代码清单 3 训练模型的函数

```python
def train_model(model, train_loader, val_loader, criterion,
                optimizer, num_epochs, patience, device,
                checkpoint_interval):
    best_model_wts = None
    best_iou = 0.0
    epochs_no_improve = 0

    # Store losses and IoUs for plotting
    train_losses = []
    val_losses = []
    train_ious = []
    val_ious = []

    scaler = GradScaler()

    for epoch in range(num_epochs):
        print(f'Epoch {epoch}/{num_epochs - 1}')
        print('-' * 10)

        # Each epoch has a training and validation phase
        for phase in ['train', 'val']:
            if phase == 'train':
                model.train()  # Set model to training mode
                data_loader = train_loader
            else:
                model.eval()   # Set model to evaluate mode
                data_loader = val_loader

            running_loss = 0.0
            running_iou = 0.0

            # Iterate over data with progress bar
            with tqdm(total=len(data_loader), desc=f'{phase.capitalize()} Epoch {epoch + 1}', unit='batch') as pbar:
                for inputs, masks in data_loader:
                    inputs = inputs.to(device)
                    masks = masks.to(device)
                    masks = masks.permute(0, 3, 1, 2)  # Correcting mask shape

                    # Check mask and input shapes for compatibility
                    if masks.shape != inputs.shape:
                        raise ValueError(f"Mask shape {masks.shape} and input shape {inputs.shape} are incompatible for Dice loss and IoU computation.")

                    # Zero the parameter gradients
                    optimizer.zero_grad()

                    # Forward pass
                    with autocast(enabled=True):
                        outputs = model(inputs)
                        if outputs.shape[1] == 1:
                            outputs = torch.sigmoid(outputs)
                        else:
                            outputs = torch.softmax(outputs, dim=1)

                    loss = criterion(outputs, masks)

                    if phase == 'train':
                        # Backward pass and optimization
                        scaler.scale(loss).backward()
                        scaler.step(optimizer)
                        scaler.update()

                    # Statistics
                    running_loss += loss.item() * inputs.size(0)
                    iou = compute_iou(outputs, masks)
                    running_iou += iou * inputs.size(0)

                    # Update progress bar
                    pbar.update(1)
                    pbar.set_postfix(loss=loss.item(), iou=iou.item())

            epoch_loss = running_loss / len(data_loader.dataset)
            epoch_iou = running_iou / len(data_loader.dataset)

            if phase == 'train':
                train_losses.append(epoch_loss)
                train_ious.append(epoch_iou)
            else:
                val_losses.append(epoch_loss)
                val_ious.append(epoch_iou)

            print(f'{phase} Loss: {epoch_loss:.4f} IoU: {epoch_iou:.4f}')

            # Early stopping
            if phase == 'val':
                if epoch_iou > best_iou:
                    best_iou = epoch_iou
                    best_model_wts = model.state_dict()
                    epochs_no_improve = 0
                    torch.save(model.state_dict(), 'best_model.pth')
                else:
                    epochs_no_improve += 1

        # Checkpoint the model every `checkpoint_interval` epochs
        if (epoch + 1) % checkpoint_interval == 0:
            checkpoint_path = f'model_checkpoint_epoch_{epoch + 1}.pth'
            torch.save(model.state_dict(), checkpoint_path)
            print(f'Model checkpoint saved at {checkpoint_path}')

        if epochs_no_improve >= patience:
            print('Early stopping triggered')
            break

    # Load best model weights
    if best_model_wts:
        model.load_state_dict(best_model_wts)

    # Save losses and ious for plotting, ensuring tensors are moved to CPU
    np.save('train_losses.npy', np.array(train_losses))
    np.save('val_losses.npy', np.array(val_losses))
    np.save('train_ious.npy', np.array([iou.cpu().numpy() for iou in train_ious]))
    np.save('val_ious.npy', np.array([iou.cpu().numpy() for iou in val_ious]))

    return model

#### Usage
class_values = [0, 1, 2]  # Example class values
model, device = setup_segmentation_model(encoder_name='resnet50', class_values=class_values, encoder_weights='micronet')
optimizer = optim.Adam(model.parameters(), lr=2e-4)
criterion = lambda outputs, masks: dice_bce_loss(outputs, masks, bce_weight=0.7)

#### Train model
num_epochs = 250
patience = 30
checkpoint_interval = 10  # Save model every 10 epochs
model = train_model(model, train_loader, val_loader, criterion, optimizer, num_epochs, patience, device, checkpoint_interval)
```

在使用较高的轮数和较高的早停耐心值运行 `train_model` 函数之前，必须先用少量轮数（例如，50轮，耐心值为5）检查以下几项：

-   检查掩码和图像的形状是否正确。理想情况下，如果图像和掩码的形状不适合损失和IoU指标计算，函数应引发错误。
-   检查训练好的模型是否在给定的轮数间隔后被定期保存。
-   确保训练和验证的损失及IoU值在每个轮次后都被存储。
-   在最初的几个轮次中，训练损失应有相对较大且快速的下降，并且随着损失的减少，验证IoU值应持续增加。
-   检查如果某个轮次的验证IoU值未超过上一次的最佳验证IoU值，早停是否被触发。

使用代码清单3中的函数，模型训练了250轮，耐心值为30轮。图11中的图表显示了训练和验证损失随轮次的变化。

![图 11 训练和验证损失随轮次的变化](img/2c3862d08f86317d19b10d042ed1853d_171_0.png)

### 3.4 在测试数据上评估模型性能

模型评估函数和所需的可视化是根据图9的提示由ChatGPT 4生成的。有时，掩码的维度可能无法正确处理，在这种情况下，需要少量的人工干预。

```python
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches

#### Function to evaluate the model on the test set
def test_model(model, test_loader, criterion):
    model.eval()
    test_loss, test_iou = [], []

    with torch.no_grad():
        for images, masks in test_loader:
            images, masks = images.to(device), masks.to(device)

            # Convert masks to the shape [batch_size,
            # num_classes, height, width]
            if masks.ndim == 4 and masks.shape[-1] == 3:
                masks = masks.permute(0, 3, 1, 2)  # Change
                # shape from [batch_size, height, width, num_classes] to [
                # batch_size, num_classes, height, width]
            masks = masks.float()  # Ensure masks are in the
            # correct format

            outputs = model(images)
            if outputs.shape[1] > 1:  # Multiclass segmentation
                outputs = torch.softmax(outputs, dim=1)
            else:  # Binary segmentation
                outputs = outputs  # Use logits directly

            loss = criterion(outputs, masks)
            masks_int = masks.long()  # Convert masks to
            # integer type for IoU calculation
            iou = compute_iou(outputs, masks_int)

            test_loss.append(loss.item())
            test_iou.append(iou.cpu().numpy())  # Move IoU to
            # CPU for numpy operations

    avg_test_loss = np.mean(test_loss)
    avg_test_iou = np.mean(test_iou)

    print(f'Test Loss: {avg_test_loss:.4f}, Test IoU: {avg_test_iou:.4f}')
    return avg_test_loss, avg_test_iou

#### Function to visualize predictions and true masks
def visualize_predictions(model, test_dataset, device,
    num_samples=4):
    model.eval()
    fig, axs = plt.subplots(2 * num_samples, 4, figsize=(20, 10
        * num_samples))

    for i in range(num_samples):
        idx = random.randint(0, len(test_dataset) - 1)
        image, true_mask = test_dataset[idx]
        image = image.to(device).unsqueeze(0)

        with torch.no_grad():
            output = model(image)
            if output.shape[1] == 1:
                output = torch.sigmoid(output)
            else:
                output = torch.softmax(output, dim=1)
            output = output.squeeze().cpu().numpy()
```

```python
image = image.squeeze().permute(1, 2, 0).cpu().numpy()
true_mask = true_mask.cpu().numpy()  # 确保形状正确

#### 绘制原始图像
axs[2 * i, 0].imshow(image)
axs[2 * i, 0].set_title("图像")

#### 绘制真实掩码
axs[2 * i, 1].imshow(true_mask[..., 0], cmap='gray')
axs[2 * i, 1].set_title("真实基体掩码")
axs[2 * i, 2].imshow(true_mask[..., 1], cmap='gray')
axs[2 * i, 2].set_title("真实次级掩码")
axs[2 * i, 3].imshow(true_mask[..., 2], cmap='gray')
axs[2 * i, 3].set_title("真实三级掩码")

#### 绘制预测掩码
axs[2 * i + 1, 0].imshow(image)
axs[2 * i + 1, 0].set_title("图像")
axs[2 * i + 1, 1].imshow(output[0], cmap='gray')
axs[2 * i + 1, 1].set_title("预测基体掩码")
axs[2 * i + 1, 2].imshow(output[1], cmap='gray')
axs[2 * i + 1, 2].set_title("预测次级掩码")
axs[2 * i + 1, 3].imshow(output[2], cmap='gray')
axs[2 * i + 1, 3].set_title("预测三级掩码")

for j in range(4):
    axs[2 * i, j].axis('off')
    axs[2 * i + 1, j].axis('off')

plt.tight_layout()
plt.show()

#### 叠加预测和真实掩码以突出显示错误的函数
def visualize_prediction_accuracy(model, test_dataset, device, num_samples=4):
    model.eval()
    fig, axs = plt.subplots(num_samples, 4, figsize=(20, 5 * num_samples))

    for i in range(num_samples):
        idx = random.randint(0, len(test_dataset) - 1)
        image, true_mask = test_dataset[idx]
        image = image.to(device).unsqueeze(0)

        with torch.no_grad():
            output = model(image)
            if output.shape[1] == 1:
                output = torch.sigmoid(output)
            else:
                output = torch.softmax(output, dim=1)

output = output.squeeze().permute(1, 2, 0).cpu().numpy()

image = image.squeeze().permute(1, 2, 0).cpu().numpy()
true_mask = true_mask.cpu().numpy()

#print("output: ", output.shape)
#print("image: ", image.shape)
#print("true mask: ", true_mask.shape)
if output.shape != true_mask.shape:
    raise ValueError(f"形状不匹配：预测掩码形状 {output.shape} 和真实掩码形状 {true_mask.shape} 不兼容，无法进行可视化。")

axs[i, 0].imshow(image)
axs[i, 0].set_title("图像")

for j in range(3):
    pred_mask = output[:, :, j] > 0.5
    true_class_mask = true_mask[:, :, j]

    overlay = np.zeros((*true_class_mask.shape, 3), dtype=np.uint8)
    #print("pred_mask :", pred_mask.shape)
    #print("true_class_Mask: ", true_class_mask.shape)

    true_positives = (pred_mask == 1) & (true_class_mask == 1)
    true_negatives = (pred_mask == 0) & (true_class_mask == 0)
    false_positives = (pred_mask == 1) & (true_class_mask == 0)
    false_negatives = (pred_mask == 0) & (true_class_mask == 1)

    overlay[true_positives] = [255, 255, 255]  # 白色
    overlay[true_negatives] = [0, 0, 0]        # 黑色
    overlay[false_positives] = [0, 0, 255]     # 蓝色
    overlay[false_negatives] = [255, 105, 180] # 粉色

    axs[i, j + 1].imshow(overlay)
    axs[i, j + 1].set_title(f"掩码 {j+1} 叠加图")

for j in range(4):
    axs[i, j].axis('off')

white_patch = mpatches.Patch(color='white', label='真正例')
black_patch = mpatches.Patch(color='black', label='真负例')
blue_patch = mpatches.Patch(color='blue', label='假正例')
pink_patch = mpatches.Patch(color='pink', label='假负例')
plt.legend(handles=[white_patch, black_patch, blue_patch, pink_patch], loc='upper right')
plt.tight_layout()
plt.show()

#### 使用方法

#### 250个epoch，耐心值 = 30，从未触发早停
model.load_state_dict(torch.load('model_checkpoint_epoch_250.pth'))

#### 在测试集上评估模型
test_loss, test_iou = evaluate_model(model, test_loader, criterion, device)

#### 可视化预测和准确率
#visualize_predictions(model, test_dataset, device, num_samples=4)
visualize_prediction_accuracy(model, test_dataset, device, num_samples=4)
```

**代码清单 4** 用于评估模型在测试数据上的性能并可视化预测的函数

`test_model` 函数使用训练好的模型对测试数据集进行前向传播，并计算损失和IoU指标。虽然该函数在试验中未出现错误，但仍建议检查测试准确率和IoU值是否与保存最佳模型时的epoch观察到的值接近。如果存在显著偏差，第一步是检查 `test_model` 函数是否实现正确。如果函数实现正确但偏差仍然显著，则可能是模型训练存在问题。然而，在任何试验中均未出现此类错误。

除了检查损失和IoU值，视觉观察也能很好地判断模型性能。这里，可视化函数非常有用。在图12a和b中，可以观察到两个模型的预测掩码和真实掩码：一个训练了50个epoch，另一个训练了250个epoch。

预测准确率也可以通过将预测掩码叠加在真实掩码上并标记假正例和假负例像素来检查。图13a和b分别展示了训练50个epoch和250个epoch的模型的情况。

![](img/2c3862d08f86317d19b10d042ed1853d_176_0.png)

(a) 50个epoch

![](img/2c3862d08f86317d19b10d042ed1853d_176_1.png)

(b) 250个epoch

**图 12** 不同训练epoch数模型的真实掩码和预测掩码。**a** 和 **b** 中的第一行分别显示真实掩码，第二行显示同一图像的预测掩码

## 4 讨论

使用迁移学习进行微观结构图像分割是一项相对复杂的任务，主要因为涉及多个子步骤，每个步骤都需要使用不同的Python库和函数。此外，由于大多数机器学习任务没有确定的解决方案，因此存在大量可能的解决方案空间。机器学习方法在此类复杂任务中的这种内在自由度需要多次迭代和变化，而像ChatGPT 4这样的LLM可以极大地提供帮助。然而，如果解决方案已经确定，则应向LLM提供详细信息和所需的具体要求，以期望获得理想的结果。这里，遵循了参考文献[6]中提供的示例笔记本 `multiclass_segmentation_example.ipynb` 的解决方案，因此必须通过提供详细说明来消除任何假设的空间。通过适当的提示，可以观察到ChatGPT 4提供了适合执行任务的Python代码。生成的代码很少出现语法错误，但有一些逻辑错误。本节将讨论这些错误。此外，还包括为避免这些错误而在提示中或直接对生成代码所做的更改。错误进一步分为“主要错误”和“次要错误”。

![](img/2c3862d08f86317d19b10d042ed1853d_177_0.png)

(a) 50个epoch

![](img/2c3862d08f86317d19b10d042ed1853d_177_1.png)

(b) 250个epoch

**图 13** 不同训练epoch数模型的预测准确率可视化。假负例像素为粉色，假正例像素为蓝色

### 4.1 主要错误

-   **图像提取**：如果未提供从目录加载图像命令的具体说明，ChatGPT 4会将图像尺寸更改为适合常见深度学习架构（如‘ResNet50’）的尺寸。它还会使用随机变换增强图像，并使用不合适的均值和标准差值进行归一化。为确保对图像应用正确的变换，用户必须指定增强管道中所需的步骤及其参数，以及用于归一化图像的正确均值和标准差值。提示图3和4确保了图像以所需的增强和归一化方式加载。

-   **将掩码分配给像素**：在原始数据中，像素以三种不同颜色标注，以指示微观结构中的三个相。如果没有提取掩码的具体说明，ChatGPT 4会将所有掩码转换为灰度，然后加载到数据中以执行分割任务。此外，ChatGPT 4经常忽略在分配次级和三级掩码后，将所有剩余像素分配给基体掩码以更新基体掩码的指令。结果是基体相构成了所有黑色像素。这些错误导致样本图像的标签不正确，最终会阻碍模型训练。作为此问题的解决方案，在提示图3中提供了非常具体的说明，以从目录中提取掩码并将其分配给像素。如果忽略了在将所有其他掩码分配给像素后更新基体掩码的具体说明，则再次向聊天机器人提供相同的提示。通常，在再次提供相同的提示后，所有具体细节都会在代码生成中被考虑。

-   **坚持使用旧版本的导入库方法**：对于某些特定情况，例如使用 `segmentation_models_pytorch` 库中的IoU指标，ChatGPT 4使用了旧版本的语法。直到通过库文档中的示例用法明确提供了函数的最新语法，ChatGPT 4才继续使用旧版本。这可能是因为像ChatGPT 4这样的LLM不经常重新训练，而当前版本可能是在这些库的旧版本存在时训练的。通过在提示图6中仅提供一个示例用法，ChatGPT 4就能将其代码响应调整为IoU指标的最新语法。

-   **模型检查点**：尽管在提示图8中提供了模型检查点的具体说明，但ChatGPT 4遗漏了在给定epoch数后包含定期模型检查点。如果训练在大量epoch上进行且需要较长的训练时间，此步骤至关重要。

### 4.2 次要错误

-   **维度错误**：ChatGPT 4生成语法正确的代码。然而，出现维度错误的情况相当频繁，主要是在掩码的维度上。根本原因可能是ChatGPT 4在跟踪掩码在数据加载、预处理和训练过程中通过多个函数传递时的维度变化方面可能不够有效。尝试缓解此错误的方法是明确要求ChatGPT 4确保其生成的代码中没有维度错误。这可以观察到

## 5 结论

使用在MicroNet数据集上预训练的ResNet50编码器和UNet++解码器，通过ChatGPT 4对微观结构图像进行“基体”、“二次相”和“三次相”类别的分割。本文讨论了实现这一目标的关键步骤，并通过向ChatGPT 4提供精心设计的提示词生成了相应的代码。ChatGPT 4在生成此类复杂任务的代码方面提供了有前景的结果。在过程中观察到了一些主要和次要错误，同样讨论了其修复方法。由于在机器学习任务中没有确定的解决方案，因此需要一个迭代过程来获得期望的输出，如果未提供详细信息，聊天机器人有很大的空间做出自己的假设。在此，这些迭代中遇到的错误可以通过向提示词添加特定指令来解决。还观察到GPT-4忽略了提示词中的一些特定指令。在提供相同提示词后，ChatGPT 4考虑了遗漏的指令。类似于本任务中提到的提示词，可以根据具体的微观结构应用于二分类或多分类分割。此外，使用迁移学习使该方法对少样本学习具有鲁棒性，即用非常少量的标记微观结构图像训练模型。因此，预测的掩模可以高精度地用于估计给定微观结构图像中存在的相量，并进行进一步分析。

## 参考文献

1.  Akers, S., Kautz, E., Trevino-Gavito, A., Olszta, M., Matthews, B., Wang, L., Du, Y. & Spurgeon, S. 使用少样本机器学习对电子显微镜数据进行快速灵活的分割。*Npj Computational Materials.* **7**, 187 (2021,11,17), https://doi.org/10.1038/s41524-021-00652-z
2.  Stan, T., Thompson, Z. & Voorhees, P. 构建用于分割大型材料科学成像数据集的通用神经网络。*Developments In X-Ray Tomography XII.* **11113** pp. 111131G (2019), https://doi.org/10.1117/12.2525290
3.  Zhuang, F., Qi, Z., Duan, K., Xi, D., Zhu, Y., Zhu, H., Xiong, H. & He, Q. 迁移学习综述。(2020)
4.  He, K., Zhang, X., Ren, S. & Sun, J. 用于图像识别的深度残差学习。(2015)
5.  Zhou, Z., Siddiquee, M., Tajbakhsh, N. & Liang, J. UNet++：用于医学图像分割的嵌套U-Net架构。(2018)
6.  Stuckner, J., Harder, B. & Smith, T. 使用在大型显微镜数据集上预训练的深度学习编码器进行微观结构分割。*Npj Computational Materials.* **8**, 200 (2022,9,19), https://doi.org/10.1038/s41524-022-00878-5

# 弹性波传播

Muhammad Saad Qureshi 和 Bernhard Eidel

**摘要** 本章研究了ChatGPT在计算材料科学领域生成代码的能力，特别是使用GPT-4。本研究的重点是求解二维波动方程，考虑弹性波传播，并使用Python和有限差分时域（FDTD）方案可视化结果。波动方程对于理解波（如声波或地震波）如何在不同介质中传播至关重要。FDTD方法是一种通过离散化时间和空间来模拟波传播的数值技术。这涉及建立计算网格、应用初始和边界条件，并迭代求解波动方程以模拟波随时间的行为。结果的可视化有助于解释物理现象并验证计算模型的准确性。

## 1 引言

人工智能，特别是像ChatGPT这样的大型语言模型（LLM），在包括代码生成在内的多个领域显示出巨大潜力；关于数值方法的开创性工作参见[1]。本章探讨了ChatGPT生成Python代码的能力，该代码基于有限差分时域（FDTD）方法求解二维弹性波传播问题。具体而言，本工作旨在验证代码，评估其在模拟和可视化波传播行为方面的准确性和效率。总体而言，我们强调了GPT-4在处理复杂科学问题方面的优势和局限性。

M. S. Qureshi · B. Eidel (✉)
M5, IMFD, TUBAF, Freiberg, Germany
e-mail: bernhard.eidel@imfd.tu-freiberg.de

M. S. Qureshi
e-mail: muhammad-saad.qureshi@student.tu-freiberg.de

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2025
B. Eidel (ed.), *GPT for Python-Coding in Computational Materials Science and Mechanics*, Studies in Computational Intelligence 1198,
https://doi.org/10.1007/978-3-031-85470-5_8

### 1.1 二维波动方程

波动方程是一个描述波行为的二阶线性偏微分方程（PDE）。在二维$(x, y)$坐标系中，它定义为[4]

$$\frac{\partial^2 u}{\partial t^2} = c^2 \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right).$$

考虑在正方形区域中的弹性波传播，$x$和$y$代表长度相等为$N$的轴，$u$代表偏离静止位置的位移向量，$c$代表波速，由$c = \sqrt{E/\rho}$计算，其中$E$是杨氏模量，$\rho$是质量密度。

### 1.2 有限差分时域（FDTD）

有限差分方法是使用有限差分来近似导数的数值技术。FDTD方法由Kane S. Yee引入，用于数值求解与时间相关的麦克斯韦方程组[2]。该方法基于中心差分近似对空间和时间偏导数进行离散化[5]。将FDTD近似应用于方程(1)，我们以位移分量$u_x$的导数为例得到

$$\frac{\partial^2 u_x}{\partial x^2} \approx \frac{u_x(x+h, y; t) - 2u_x(x, y; t) + u_x(x-h, y; t)}{h^2},$$
$$\frac{\partial^2 u_x}{\partial y^2} \approx \frac{u_x(x, y+h; t) - 2u_x(x, y; t) + u_x(x, y-h; t)}{h^2},$$
$$\frac{\partial^2 u_x}{\partial t^2} \approx \frac{u_x(x, y; t+\Delta t) - 2u_x(x, y; t) + u_x(x, y; t-\Delta t)}{\Delta t^2}.$$

不失一般性，我们考虑一个正方形区域，其在$x$和$y$方向上具有均匀的空间网格尺寸$h$，以及均匀的时间离散化$\Delta t$作为恒定的时间步长。使用方程(2)、(3)、(4)代入方程(1)，并采用符号$u(x, y; t) =: u_{x,y}^n$，$u(x, y; t \pm \Delta t) =: u_{x,y}^{n\pm 1}$，$u(x \pm h, y; t) =: u_{x\pm 1,y}^n$，$u(x, y \pm h; t) =: u_{x,y\pm 1}^n$，其中$n$指当前时间$t_n$，$n \pm 1$指时间$t_n \pm \Delta t$，得到

$$\frac{1}{\Delta t^2} \left( u_{x,y}^{n+1} - 2u_{x,y}^n + u_{x,y}^{n-1} \right) = \frac{c^2}{h^2} \left( u_{x+1,y}^n + u_{x-1,y}^n + u_{x,y+1}^n + u_{x,y-1}^n - 4u_{x,y}^n \right).$$

基于 $t_n$ 时刻的数据求解 $u_{x,y}^{t+1}$，可得到由FDTD离散化的二维波动方程的最终形式：

$$u_{x,y}^{n+1} = \frac{c^2 \Delta t^2}{h^2} (u_{x+1,y}^n + u_{x-1,y}^n + u_{x,y+1}^n + u_{x,y-1}^n - 4u_{x,y}^n) + 2u_{x,y}^n - u_{x,y}^{n-1}. \quad (6)$$

此外，为了构建一个完整的初边值问题（IBVP），必须定义初始条件（ICs）和边界条件（BCs）；数值求解方案需要选择离散化参数 $\Delta x$、$\Delta y$ 和 $\Delta t$。

### 1.3 初始条件

考虑使用两种类型的激励函数来定义域内的初始条件。

- 正弦函数
  $$u(t) = A \sin(2\pi f t + \phi), \quad (7)$$
  其中 $A$ 是振幅，$f$ 是频率，$\phi$ 是相位角，见图 1（底部）。
- 高斯函数
  $$u(t) = a \exp \left( -\frac{(t-b)^2}{2c^2} \right), \quad (8)$$
  其中 $a$ 是曲线峰值的高度，$b$ 是峰值的中心，$c$ 是标准差，见图 1（顶部）。

![](img/2c3862d08f86317d19b10d042ed1853d_184_0.png)

图 1 高斯函数（$a = 1, b = 0, c = 1$）和正弦函数（$A = 1, f = \frac{1}{2\pi}, \phi = 0$）

### 1.4 边界条件

考虑两种类型的边界条件：

- 狄利克雷（Dirichlet）或反射边界条件：边界处无位移，波被完全反射
  $$u_{0,y} = u_{x,0} = u_{N,y} = u_{x,N} = 0. \quad (9)$$
- 默（Mur）或吸收边界条件，最初为时间相关的麦克斯韦方程组引入[3]：边界处完全吸收，无波反射。在离散化设置中，Mur边界条件为[7]
  $$u_{0,y}^{n+1} = u_{1,y}^{n} - \frac{h - c\Delta t}{h + c\Delta t} \left(u_{1,y}^{n+1} - u_{0,y}^{n}\right), \quad (10)$$
  $$u_{N,y}^{n+1} = u_{N-1,y}^{n} + \frac{h - c\Delta t}{h + c\Delta t} \left(u_{N,y}^{n} - u_{N-1,y}^{n+1}\right), \quad (11)$$
  $$u_{x,0}^{n+1} = u_{x,1}^{n} - \frac{h - c\Delta t}{h + c\Delta t} \left(u_{x,1}^{n+1} - u_{x,0}^{n}\right), \quad (12)$$
  $$u_{x,N}^{n+1} = u_{x,N-1}^{n} + \frac{h - c\Delta t}{h + c\Delta t} (u_{x,N}^{n} - u_{x,N-1}^{n+1}). \quad (13)$$

此处，(10) 指向 $-x$ 方向传播的波或方形域的左侧，(11) 指向 $+x$ 方向传播的波或方形域的右侧，(12) 指向 $-y$ 方向传播的波或方形域的底部，(13) 指向 $+y$ 方向传播的波或方形域的顶部。

### 1.5 库朗-弗里德里希-列维条件

对于涉及显式时间积分的偏微分方程数值解，库朗-弗里德里希-列维（CFL）收敛条件是收敛的必要条件。作为显式时间积分器FDTD的结果，给定固定的空间增量，时间步长必须小于某个上限；此处，设 $c_x$ 和 $c_y$ 为 $x$ 和 $y$ 方向的波速，对于均匀空间网格尺寸 $h$，CFL条件可依据[6]给出：

$$\frac{c_x \Delta t}{h} + \frac{c_y \Delta t}{h} \leq C_{\max},$$

当 $C_{\max}$ 取值为1时满足该条件。式(14)中的等式条件可用于计算临界时间步长 $\Delta t_{\max}$。为满足CFL条件，时间步长 $\Delta t$ 必须等于或小于 $\Delta t_{\max}$。

### 1.6 应变与应力

一旦计算出整个域的更新位移场，即可利用位移场的梯度计算弹性应变，并基于此，利用胡克定律计算应力。假设材料行为为各向同性线弹性。

$$\varepsilon_x = \frac{\partial u_x}{\partial x}, \quad \varepsilon_y = \frac{\partial u_y}{\partial y}, \quad \gamma_{xy} = \frac{\partial u_y}{\partial x} + \frac{\partial u_x}{\partial y}.$$

此处，$\varepsilon_x$ 和 $\varepsilon_y$ 是正应变分量，$\gamma_{xy}$ 是剪应变。

$$\sigma_{xx} = \frac{E}{1 - \nu^2} (\varepsilon_x + \nu \varepsilon_y),$$
$$\sigma_{yy} = \frac{E}{1 - \nu^2} (\varepsilon_y + \nu \varepsilon_x),$$
$$\sigma_{xy} = \frac{E}{1 + \nu} (\gamma_{xy}).$$

此处，$\sigma_{xx}$ 和 $\sigma_{yy}$ 是正应力，$\sigma_{xy}$ 是剪应力。$E$ 是材料的杨氏模量，$\nu$ 是泊松比。根据正应力和剪应力，主应力计算如下：

$$\sigma_1, \sigma_2 = \frac{\sigma_{xx} + \sigma_{yy}}{2} \pm \sqrt{\left(\frac{\sigma_{xx} - \sigma_{yy}}{2}\right)^2 + \sigma_{xy}^2}. \qquad (19)$$

二维弹性波传播FDTD模拟的算法见算法框1。

```
**算法 1：使用FDTD进行弹性波传播和应力计算**

**输入**：网格尺寸 $N$，网格间距 $h$，前半部分的材料属性（$E_1, \nu_1, \rho_1$），后半部分的材料属性（$E_2, \nu_2, \rho_2$）
**输出**：随时间变化的应力分布

1 根据CFL条件初始化网格尺寸和时间步长；
2 将位移场 $u_{x,y}^n, u_{x,y}^{n-1}, u_{x,y}^{n+1}$ 初始化为零；
3 将应力场 $\sigma_{xx}, \sigma_{yy}, \sigma_{xy}$ 初始化为零；
4 定义源的位置、频率和振幅；
5 **for** *每个时间步 $t$* **do**
6 &nbsp;&nbsp;&nbsp;&nbsp;**for** *除边界外的每个网格点 $(x, y)$* **do**
7 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;根据位置获取材料属性（$E, \nu, c$）；
8 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;使用FDTD方程更新位移 $u_{x,y}^{n+1}$；
9 &nbsp;&nbsp;&nbsp;&nbsp;在源位置施加源激励；
10 &nbsp;&nbsp;&nbsp;&nbsp;**if** *边界条件为 'Mur'* **then**
11 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;考虑波速，应用Mur边界条件；
12 &nbsp;&nbsp;&nbsp;&nbsp;**else if** *边界条件为 'Dirichlet'* **then**
13 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;应用狄利克雷边界条件（零位移）；
14 &nbsp;&nbsp;&nbsp;&nbsp;更新前一时刻和当前时刻的位移场；
15 &nbsp;&nbsp;&nbsp;&nbsp;将应变 $\varepsilon_x, \varepsilon_y, \gamma_{xy}$ 计算为位移场的梯度；
16 &nbsp;&nbsp;&nbsp;&nbsp;**for** *除边界外的每个网格点 $(x, y)$* **do**
17 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;使用材料属性和应变计算应力 $\sigma_{xx}, \sigma_{yy}, \sigma_{xy}$；
18 &nbsp;&nbsp;&nbsp;&nbsp;**if** *计算主应力* **then**
19 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;计算主应力 $\sigma_1, \sigma_2$；
20 **for** *每个时间步 $t$* **do**
21 &nbsp;&nbsp;&nbsp;&nbsp;**if** *计算主应力* **then**
22 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;用 $\sigma_1, \sigma_2$ 更新绘图；
23 &nbsp;&nbsp;&nbsp;&nbsp;**else**
24 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;用 $\sigma_{xx}, \sigma_{yy}, \sigma_{xy}$ 更新绘图；
25 &nbsp;&nbsp;&nbsp;&nbsp;渲染动画帧；
```

### 1.7 问题

波动方程模型和FDTD求解方案生成代码的正确功能应在两个问题中进行测试。表1中定义的问题在互联网上有一个对应的参考代码[7]，因此所有参数和值的选择都与参考代码匹配。此处，时间步长显著小于临界时间步长。由于此问题仅旨在对波传播进行定量数值分析，我们可以安全地将参数限制在其量纲上，而非明确单位。GPT-4生成的代码输出与参考代码的输出在第4节中进行比较和讨论。

表1 问题1：位移研究的设置

| 参数 | 值/类型 | 量纲 |
| :--- | :--- | :--- |
| 域尺寸 ($N$) | 200 | $[L]$ |
| 域类型 | 均匀 | |
| 波速 ($c$) | 0.2 | $[LT^{-1}]$ |
| 空间步长 ($h$) | 1 | $[L]$ |
| 临界时间步长 ($\Delta t_{\text{max}}$) | 2.5 | $[T]$ |
| 时间步长 ($\Delta t$) | 1 | $[T]$ |
| 边界条件 | 狄利克雷和Mur | |
| 激励函数类型 | 正弦 | |
| 振幅 ($A$) | 80 | $[L]$ |
| 频率 | 1/50 | $[T^{-1}]$ |
| 源点 | (100, 100) | $[L]$ |
| 输出 | 位移动画 | |

表2中的问题在异质域、两种激励函数类型、应变和应力计算以及两种应力图类型方面增加了进一步的复杂性。此处，时间步长等于临界时间步长。

## 2 提示词

最终的提示词如图2所示。它用于生成代码清单1。图表的正确标注必须手动完成。
对于问题2：应力研究，所期望的灵活性水平无法在单个提示词中完全体现。代码清单2是迭代生成的。此外，还进行了人工干预以标注图表。

请将自己视为计算物理和有限差分法领域的专家。我需要一个Python脚本，使用时域有限差分法模拟二维区域中的波传播。该区域尺寸应为200个单位，空间离散化参数（$h$）设为1.0，时间步长（$\Delta t$）为1个单位，此情况下不使用CFL条件。

确保选择一致的坐标系。使用`np.linspace`和`np.meshgrid`生成网格。
模拟应包括：材料与波属性：单一均匀材料，波速为0.2单位。波源位于区域内的位置(100, 100)，发射频率为0.04 Hz、振幅为80单位的正弦波。
边界条件：能够在'Mur'（吸收）和'Dirichlet'（反射）边界条件之间切换：Mur条件应最小化边界处的反射，根据局部波速正确计算出射波的过渡。例如，对于-x方向的方程为：

> $$u_{0,j}^{n+1} = u_{1,j}^{n} - \frac{h - c\Delta t}{h + c\Delta t} (u_{1,j}^{n+1} - u_{0,j}^{n}).$$

Dirichlet条件应在所有边界处将位移设为零，从而有效地将入射波反射回区域。
FDTD更新机制：一个更新函数，在每个时间步长重新计算整个区域的波场，并根据波源和所选边界条件调整波场。
可视化：一个动画，显示波场随时间的演变，每帧更新以反映波传播的变化。该动画应使用颜色映射来可视化位移场，以表示位移大小。
附加说明：确保脚本完全可运行，并包含注释解释代码的关键部分，包括边界条件如何应用以及波源如何影响区域。
输出：脚本应允许轻松切换边界条件，并包含启动可视化波传播的动画的代码。可选地，提供将动画保存为视频文件的方法。
程序的结构应如下所示：定义参数、网格并初始化场。函数'source'返回波源激励。函数'update'涉及FDTD方法和边界条件。函数'animate'用于动画。

图2 问题1的提示词：位移研究

> 请提供满足这些规格的完整Python代码，确保所有组件按描述运行，并适合在模拟环境中演示波传播的基本原理。确保代码中的所有变量保持一致。

图2（续）

## 3 代码清单

```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

#### Simulation parameters
size = 200        # domain size
dx = dy = 1.0      # spatial discretization
dt = 1.0           # time step
c = 0.2            # wave speed

#### Create a spatial grid
x = np.linspace(0, size-1, size)
y = np.linspace(0, size-1, size)
X, Y = np.meshgrid(x, y)

#### Initialize fields
u = np.zeros((size, size))    # current wave field
u_prev = np.zeros((size, size))  # previous wave field
u_next = np.zeros((size, size))  # next wave field

#### Source parameters
source_amplitude = 80
source_frequency = 0.04
source_position = (100, 100)

def source(t):
    """ Returns the source value at time t """
    return source_amplitude * np.sin(2 * np.pi * source_frequency * t)

def update(u, u_prev, t, boundary_condition='Mur'):
    """ Update wave field for the next time step using the FDTD method """
    # Core update (finite difference)
    for i in range(1, size-1):
        for j in range(1, size-1):
            u_next[i, j] = (c**2 * dt**2 / dx**2) * (u[i+1, j] + u[i-1, j] + u[i, j+1] + u[i, j-1] - 4*u[i, j]) + 2*u[i, j] - u_prev[i, j]

#### Apply source
u_next[source_position] += source(t)

#### Apply boundary conditions
if boundary_condition == 'Mur':  # Absorbing boundary
    for j in range(size):
        # Left and right boundaries
        u_next[0, j] = u[1, j] - (dx-c*dt)/(dx+c*dt) * (
            u_next[1, j] - u[0, j])
        u_next[-1, j] = u[-2, j] - (dx-c*dt)/(dx+c*dt) * (
            u_next[-2, j] - u[-1, j])
        # Top and bottom boundaries
        u_next[j, 0] = u[j, 1] - (dx-c*dt)/(dx+c*dt) * (
            u_next[j, 1] - u[j, 0])
        u_next[j, -1] = u[j, -2] - (dx-c*dt)/(dx+c*dt) * (
            u_next[j, -2] - u[j, -1])
elif boundary_condition == 'Dirichlet':  # Reflecting boundary
    u_next[0, :] = u_next[-1, :] = u_next[:, 0] = u_next[:,
        -1] = 0

#### Update arrays for next iteration
u_prev[:, :] = u[:, :]
u[:, :] = u_next[:, :]

def animate(i):
    """ Animation function """
    update(u, u_prev, i, boundary_condition='Mur')  # Toggle 'Mur' or 'Dirichlet'
    img.set_data(u)
    img.set_clim(-source_amplitude, source_amplitude)
    return img,

#### Setup plot for animation
fig, ax = plt.subplots()
img = ax.imshow(u, origin='lower', cmap='viridis',
                interpolation='nearest', animated=True, vmin=-source_amplitude, vmax=source_amplitude)
ax.set_title("Wave Propagation in homogeneous medium", fontsize = 12)
ax.set_xlabel("x-axis", fontsize = 12)
ax.set_ylabel("y-axis", fontsize = 12)
cbar = fig.colorbar(img, ax=ax)
cbar.set_label('Wave Amplitude')

#### Create animation
ani = FuncAnimation(fig, animate, frames=1000, interval=50, blit=True)

#### Optionally save the animation
#ani.save('wave_propagation2.mp4', writer='ffmpeg')
plt.show()
```
代码清单1 由ChatGPT生成的用于解决问题1（位移研究）的输出

```
#### -*- coding: utf-8 -*-
"""
Created on Fri Jul 12 19:15:36 2024

@author: Saad Qureshi
"""

import numpy as np
import matplotlib.pyplot as plt
from matplotlib import animation, rc

#### Constants and Material Properties
E1 = 280e9  # Young's modulus in Pascals for first half (Chromium)
nu1 = 0.2   # Poisson's ratio for first half
rho1 = 7100 # Density in kg/m^3 for first half
E2 = 70e9   # Young's modulus in Pascals for second half (Aluminum)
nu2 = 0.33  # Poisson's ratio for second half
rho2 = 2700 # Density in kg/m^3 for second half
c1 = np.sqrt(E1 / rho1)  # Wave speed for first half
c2 = np.sqrt(E2 / rho2)  # Wave speed for second half

domain_size = 200
dx = 1.0
dy = 1.0
dt = dx / (max(c1, c2)*(2))  # CFL condition for stability

calculate_principal_stresses = True
boundary_type = 'Mur'  # Can be 'Mur' or 'Dirichlet'
excitation_type = 'gaussian'  # Can be 'sinusoidal' or 'gaussian'

#### Initialize fields
x = np.linspace(0, domain_size-1, domain_size)
y = np.linspace(0, domain_size-1, domain_size)
u = np.zeros((domain_size, domain_size))
u_prev = np.zeros((domain_size, domain_size))
u_next = np.zeros((domain_size, domain_size))
stress_xx = np.zeros((domain_size, domain_size))
stress_yy = np.zeros((domain_size, domain_size))
stress_xy = np.zeros((domain_size, domain_size))

#### Source definitions
sources = [{"position": (100, 100), "frequency": 0.04, "amplitude": 80}]

def source(t, frequency, amplitude, excitation_type):
    if excitation_type == 'sinusoidal':
        omega = 2 * np.pi * frequency
        return amplitude * np.sin(omega * t)
```

## 4 验证测试

针对问题1中的位移研究，我们使用了一个同样基于FDTD方法的参考代码[7]来测试GPT-4生成的代码输出。为确保比较的合理性，问题参数（如表1所示）被设置为完全相同。

### 4.1 测试1

我们对两种边界条件（BCs）的输出进行了比较。
图3显示了反射边界条件下的全反射现象。反之，图4显示了吸收边界条件下的全吸收现象。此外，两种情况呈现出相同的模式。因此，可以得出结论：初始条件（ICs）、边界条件（BCs）以及FDTD方法均按预期工作。

**图3** 反射边界条件下的振幅动画快照

![](img/2c3862d08f86317d19b10d042ed1853d_196_0.png)

![](img/2c3862d08f86317d19b10d042ed1853d_196_1.png)

**图4** 吸收边界条件下的振幅动画快照

![](img/2c3862d08f86317d19b10d042ed1853d_197_0.png)

![](img/2c3862d08f86317d19b10d042ed1853d_197_1.png)

### 4.2 测试2

对于问题2中的应力研究，需要针对分层区域的应力和应变解进行合理性验证。请注意，色图没有关联单位。在代码中，色图的最小值和最大值被定义为相应应力的最小值和最大值，但由于绘图的动态特性，程序无法确定一个有用的色图范围。从代码清单8.2中，可以轻松验证应变和应力的正确计算。此外，图5表明，应力场在区域的下半部分（铬）传播速度快于上半部分（铝），这与铬具有更高的波速常数（6280 m/s）而铝为5090 m/s是一致的。

![](img/2c3862d08f86317d19b10d042ed1853d_198_0.png)

这些结论可以进一步应用于其他激励函数和边界条件。

## 5 讨论

获得所需输出的方法论如下：

-   从一个详细的提示词开始，涵盖代码所需的所有功能。
-   测试代码。如果出现错误，将错误信息传达给GPT-4，并说明正确的输出应该是什么。持续进行这些迭代，直到生成具有正确输出的代码。
-   最后，利用从迭代中获得的知识修改提示词。要求GPT-4特别关注最常出现错误的区域。利用已知正确输出的代码知识，简要解释所需代码的结构（例如不同函数等）。

上述方法论适用于问题1的位移研究，但对于异质区域中的应力研究（即问题2）则不能正常工作；原因是，似乎无法在一个提示词中成功捕获所请求的众多功能，以便聊天机器人能够处理。

因此，对于问题2，需要采用一种提示词工程的解决方案策略，即通过多个提示词来传达代码中所有需要的功能。所有将这些连续提示词通用化的尝试都失败了，因为它们导致GPT-4在每次尝试中生成了大量不同的代码输出。正是这种不稳定性——无法为相同的提示词生成一个保证质量的唯一代码——使得本章无法呈现问题2的提示词。相反，我们仅限于最终解决了该问题的生成代码。

在处理提示词、生成代码和测试过程中，注意到的一些重要方面包括：

-   GPT-4经常使用代码中未定义的变量。因此，运行代码时会出现NameError。
-   当提供详细的提示词给GPT-4时，它有时会完全忽略某些功能。有时它仅将某个函数定义为描述其用途的注释行，而实现部分则留空。
-   GPT-4的另一个常见错误是未能正确定义区域的原点。绘图的x轴将从正方形的左下角开始，而y轴从左上角开始。
-   GPT-4在代码的动画部分犯了很多错误。需要大量的调试和迭代才能使该部分代码按预期运行。
-   即使一个表达式被明确定义，GPT-4有时也会使用不同的表达式。例如，提示词中解释了用于计算Δt的CFL公式，但GPT-4会使用不同的公式。
-   一个反复出现的问题是GPT-4在生成代码时会停止。文本生成的速度非常慢。
-   可重复性对GPT-4来说仍然是一个严重问题。在测试代码清单8.1中提到的提示词时，大多数时候能生成正确的输出，但并非总是如此。如果输出代码中存在一些错误，重新生成代码通常会消除这些错误。
-   GPT-4在实现吸收边界条件时犯了很多错误，这会导致波在边界处反射。为了解决这个问题，提示词中包含了离散化公式（10）作为参考，从而解决了该问题。

## 6 结论

本研究使用GPT-4，通过有限差分时域方案对二维波动方程进行了数值求解。结果表明，GPT-4在波动问题和数值方法方面均展现出足够的领域专业知识，能够生成用于波传播位移研究的正确代码解决方案，同时涵盖吸收和反射边界条件。在涉及应力计算的异质介质中波传播这一更复杂的问题上，GPT-4暴露出需要人工干预的缺陷。尽管GPT-4在代码生成方面表现出色，但本项目也揭示了其当前的局限性：（i）代码生成不稳定，完全相同的提示词会产生不同的输出；（ii）无法在单个提示词中处理复杂问题的所有不同任务。这些缺点使得为复杂问题设计单一提示词变得困难，并使得连续提示和人工干预不可避免。

## 参考文献

1.  Kashefi, A., Mukerji, T. ChatGPT for programming numerical methods. *Journal of Machine Learning for Modeling and Computing*. **4** pp. 1–74 (2023), http://dx.doi.org/10.1615/JMachLearnModelComput.2023048492
2.  Yee, K. Numerical solution of initial boundary value problems involving maxwell's equations in isotropic media. *Institute of Electrical and Electronics Engineers (IEEE)*. **14** pp. 302–307 (1966), http://dx.doi.org/10.1109/TAP.1966.1138693
3.  Mur, G. Absorbing Boundary Conditions for the Finite-Difference Approximation of the Time-Domain Electromagnetic-Field Equations. *IEEE Transactions on Electromagnetic Compatibility*. **EMC-23** pp. 377–382 (1981), http://dx.doi.org/10.1109/TEMC.1981.303970
4.  Agarwal, R.P., O'Regan, D. Two-Dimensional Wave Equation. In: Ordinary and Partial Differential Equations. *Springer, New York, NY*. pp. 292–299 (2009), https://doi.org/10.1007/978-0-387-79146-3_37
5.  Linge, S., Langtangen, H.P. Wave Equations. In: Finite Difference Computing with PDEs. *Texts in Computational Science and Engineering, vol 16. Springer, Cham*. pp. 93–205 (2017), https://doi.org/10.1007/978-3-319-55456-3_2
6.  Wikipedia contributors. (https://en.wikipedia.org/wiki/Courant–Friedrichs–Lewy_condition), [在线；访问于2024年7月]
7.  Hill, C. (https://scipython.com/blog/the-two-dimensional-wave-equation/), [在线；访问于2024年7月]

# 介质中的电磁波传播

Tejas Viresh Anvekar 和 Bernhard Eidel

**摘要** 本研究利用条件生成预训练Transformer（特别是ChatGPT-4），开发了一个基于Python的应用程序，用于分析电磁波在介质中的传播，采用二维有限差分时域（FDTD）方法。主要目标是研究电磁波如何与各种介质环境相互作用，重点关注其反射、透射和吸收特性。本工作旨在利用ChatGPT-4的能力来构建一个精确的仿真工具。对ChatGPT-4生成的FDTD仿真性能进行了评估。研究结果表明，ChatGPT-4成功创建了符合预期物理结果的FDTD程序代码，尽管存在轻微差异。本研究强调了人工智能在处理复杂电磁仿真任务方面的潜力和准确性。

## 1 引言

研究电磁波在各种介质中的传播对于电信、雷达和电子系统工程的发展至关重要。有限差分时域（FDTD）方法由Yee于1966年提出，提供了一种动态的数值技术，用于在时域中求解麦克斯韦方程组。该方法因其直接的算法形式而备受推崇，能够处理复杂的边界条件（BC）和变化的介质特性。

随着计算方法的进步，FDTD已与流体动力学概念广泛结合，以增强对各种介质中波传播的研究。流体动力学原理，例如由玻尔兹曼方程所概括的原理，允许对复杂介质中的波相互作用进行建模。通过将流体动力学行为（通过粒子或场的分布）与电磁波传播相结合，我们能够更深入地理解波与不同材料的相互作用。玻尔兹曼-FDTD方法将粒子动力学与波行为联系起来，捕捉了反射、折射和吸收等基本特征。这种基于流体动力学的方法通过纳入介质的基本物理特性，提高了仿真的准确性，为能量传递、波动力学和材料相互作用提供了见解。

随着人工智能（AI）的出现，特别是机器学习和算法生成方面的进步，为增强和自动化数值仿真提供了新的可能性。OpenAI的条件生成预训练Transformer ChatGPT-4就是这些进步的证明，它提供了复杂的语言理解和代码生成能力。本工作采用ChatGPT-4来设计一个Python程序，使用FDTD方法模拟介质中的电磁波相互作用。

本研究的主要目标是创建一个全面的仿真平台，以研究电磁波（特别是高斯脉冲和平面波）如何在不同的介质环境中相互作用。选择这些波类型是因为它们在实际应用中的相关性及其独特的传播特性，这对于详细研究包括反射、透射、吸收和散射在内的波现象至关重要。

模拟电磁波传播的关键挑战之一是选择合适的模型维度。虽然三维仿真提供最详细的分析，但其计算成本高昂且耗时。为了在精度和计算效率之间取得平衡，本工作从三维模型过渡到二维横截面仿真。二维模型捕捉了反射、折射和吸收等基本现象，同时显著减少了计算负担。这种方法如图1所示，其中具有球形介质的三维仿真箱被简化为二维横截面视图。

本研究中使用的介质是研究电磁波行为的核心。该介质具有特定的相对介电常数和电导率，选择这些参数是为了能够详细观察关键的波现象。放置在仿真域中心的介质圆柱体（如图1所示）作为测试对象，用于可视化电磁波的反射、折射和吸收。这些现象不仅对于理解波-材料相互作用至关重要，而且对于开发通信和雷达系统中的实用设备也至关重要。

本工作还探讨了各种边界条件，特别是完美匹配层（PML），以最小化计算域边界的反射，这对于精确模拟开放区域电磁问题至关重要。通过将ChatGPT-4集成到开发过程中，本研究旨在将计算电磁学与人工智能相结合，实现电磁模型的快速原型设计和验证。ChatGPT-4生成的仿真结果将与解析模型和已建立的FDTD软件输出进行严格比较，以评估其准确性。

### 1.1 电磁理论

麦克斯韦方程组构成了经典电磁学的基础，描述了电场和磁场如何传播并与物质相互作用。在电介质中，这些方程可以表示为如下微分形式 [1]：

$$
\begin{aligned}
\nabla \cdot \boldsymbol{D} &= \rho, \quad &(1) \\
\nabla \cdot \boldsymbol{B} &= 0, \quad &(2) \\
\nabla \times \boldsymbol{E} &= -\frac{\partial \boldsymbol{B}}{\partial t}, \quad &(3) \\
\nabla \times \boldsymbol{H} &= \boldsymbol{J} + \frac{\partial \boldsymbol{D}}{\partial t}, \quad &(4)
\end{aligned}
$$

其中 **E** 是电场，**H** 是磁场，**D** 是电通量密度，**B** 是磁通量密度，$\rho$ 是电荷密度，**J** 是电流密度。这些方程可以使用 FDTD 方法进行离散化以用于计算。

在二维 FDTD 仿真中，我们考虑 TM（横磁）波，其中电场只有 z 分量 ($E_z$)，磁场有 x 和 y 分量 ($H_x$, $H_y$)。在此模式下，电场 $E_z$ 沿 z 轴方向，而磁场分量 $H_x$ 和 $H_y$ 分别沿 x 和 y 方向，并且垂直于波的传播方向，如图 2 所示。该模式的麦克斯韦旋度方程为

$$\frac{\partial H_x}{\partial t} = -\frac{1}{\mu} \frac{\partial E_z}{\partial y}, \quad (5)$$
$$\frac{\partial H_y}{\partial t} = \frac{1}{\mu} \frac{\partial E_z}{\partial x}, \quad (6)$$
$$\frac{\partial E_z}{\partial t} = \frac{1}{\epsilon} \left( \frac{\partial H_y}{\partial x} - \frac{\partial H_x}{\partial y} \right), \quad (7)$$

其中 $\epsilon$ 是介质的介电常数，$\mu$ 是磁导率。这些方程在时间和空间上进行离散化，使得场可以在每个时间步长上迭代更新。

### 1.2 降维

为了解决 FDTD 仿真中的计算复杂性和内存需求，标准做法是在二维网格上实施这些仿真。在本工作中，我们假设场分量与 $z$ 坐标无关 ($\partial/\partial z = 0$)。在此假设下，平面电磁场可以分解为横电（TE）和横磁（TM）波。这些波模式具有以下特征关系 [3]：

TE : $E_z = 0$, $H_x = H_y = 0$ (8)
TM : $H_z = 0$, $E_x = E_y = 0$ (9)

考虑 TM 波，电场分量 $E_z$ 的更新方程为

$E_z^{n+1}(i, j) = E_z^n(i, j) + \frac{\Delta t}{\epsilon} \left[ \frac{H_y^n(i, j) - H_y^n(i-1, j)}{\Delta x} - \frac{H_x^n(i, j) - H_x^n(i, j-1)}{\Delta y} \right]$。 (10)

对于磁场分量 $H_x$ 和 $H_y$，更新方程为

$H_x^{n+1/2}(i, j) = H_x^{n-1/2}(i, j) - \frac{\Delta t}{\mu} \frac{E_z^n(i, j+1) - E_z^n(i, j)}{\Delta y}$， (11)

$H_y^{n+1/2}(i, j) = H_y^{n-1/2}(i, j) + \frac{\Delta t}{\mu} \frac{E_z^n(i+1, j) - E_z^n(i, j)}{\Delta x}$。 (12)

这里，$\Delta x$ 和 $\Delta y$ 分别表示 $x$ 和 $y$ 方向的空间步长，而 $\Delta t$ 表示时间步长。索引 $i$ 和 $j$ 指代空间中的网格点，$n$ 表示时间步。磁场分量 $H_x$ 和 $H_y$ 相对于电场分量 $E_z$ 是交错排列的。这种交错对于在每个时间步长上准确计算场至关重要，遵循 Yee 网格结构，这是 FDTD 仿真中的标准方法。如图 3 所示，这些场的交错确保了电磁场在整个计算域中正确传播。这些更新方程被迭代应用以实现这种传播。

### 1.3 吸收边界条件（BC）

在 FDTD 仿真中，精确的边界条件（BC）对于最小化来自计算域边缘的反射至关重要，这些反射会干扰结果。吸收出射波最有效的方法之一是完美匹配层（PML）边界条件。

PML 旨在吸收仿真域边界的电磁波，防止它们反射回内部。这是通过在 PML 区域逐渐增加材料的电导率来实现的，当波穿过该层时会被衰减。PML 有效性的关键在于它与内部域的阻抗匹配，确保最小的反射。

#### 1.3.1 使用 PML 更新

在二维 FDTD 仿真中实现 PML 涉及修改 PML 区域内电场和磁场的更新方程。电场和磁场分量被分成两个辅助变量，分别进行更新。麦克斯韦方程可以如下更新 [5]

$$D_z^{n+1/2}(i, j) = g_{i3}(i)g_{j3}(j)D_z^{n-1/2}(i, j) + 0.5g_{i2}(i)g_{j2}(j) \times \left[ H_y^n\left(i + \frac{1}{2}, j\right) - H_y^n\left(i - \frac{1}{2}, j\right) - H_x^n\left(i, j + \frac{1}{2}\right) + H_x^n\left(i, j - \frac{1}{2}\right) \right].$$

(13)

如图 4 所示，PML 内的参数分布确保了出射波被有效吸收。角落处的重叠区域表示两组参数相交的位置，这对于最小化反射至关重要。参数 $g_{i2}$、$g_{i3}$、$g_{j2}$、$g_{j3}$ 由下式给出

$$g_{i2} = g_{j2} = \frac{1}{1 + \frac{\sigma \Delta t}{2\epsilon_0}}$$

(14)

$$g_{i3} = g_{j3} = \frac{\frac{\sigma \Delta t}{2\epsilon_0}}{1 + \frac{\sigma \Delta t}{2\epsilon_0}}$$

(15)

电场的旋度可以表示为

$$\nabla \times \boldsymbol{E} = E_x^{n+1/2}(i+1, j) - E_x^{n+1/2}(i, j). \tag{16}$$

$y$ 方向的入射磁场可以表示为

$$H_y^{n+1/2}\left(i+\frac{1}{2}, j\right) = H_y^{n-1/2}\left(i+\frac{1}{2}, j\right) + \nabla \times \boldsymbol{E}. \tag{17}$$

$y$ 方向的总磁场可以递归计算如下

$$H_y^{n+1/2}\left(i+\frac{1}{2}, j\right) = g_{i3}\left(i+\frac{1}{2}\right) H_y^n\left(i+\frac{1}{2}, j\right) - 0.5g_{i2}\left(i+\frac{1}{2}\right) \nabla \times \boldsymbol{E} - g_{i1}(j) H_y^n\left(i+\frac{1}{2}, j\right), \tag{18}$$

其中 $g_{i1}$ 由下式给出：

$$g_{i1} = \frac{\sigma \Delta t}{2\epsilon_0}. \tag{19}$$

$x$ 方向的入射磁场由下式给出

$$I_{H_x}^{n+1/2}\left(i, j+\frac{1}{2}\right) = I_{H_x}^{n-1/2}\left(i, j+\frac{1}{2}\right) + \nabla \times \boldsymbol{E}. \tag{20}$$

$x$ 方向的总磁场可以通过下式获得

$$H_x^{n+1}\left(i, j+\frac{1}{2}\right) = g_{j3}\left(j+\frac{1}{2}\right) H_x^n\left(i, j+\frac{1}{2}\right) + 0.5 g_{j2}\left(j+\frac{1}{2}\right) \nabla \times \boldsymbol{E} + g_{j1}(j) I_{H_y}^{n+1/2}\left(i, j+\frac{1}{2}\right). \tag{21}$$

#### 1.3.2 PML 参数

PML 的有效性取决于参数的选择，例如电导率分布。一种常见的方法是使用电导率的多项式分级，使其从界面处的零逐渐增加到 PML 外边缘的最大值。PML 中的电导率 $\sigma$ 可以表示为 [4]

$$\sigma(x) = \sigma_{\text{max}} \left(\frac{x}{d_{\text{PML}}}\right)^m, \tag{22}$$其中 $d_{\text{PML}}$ 是 PML 的厚度，$\sigma_{\text{max}}$ 是最大电导率，$m$ 是阶数。通过仔细选择这些参数，PML 可以在宽角度和频率范围内有效吸收出射波，确保最小的反射和准确的仿真结果。

### 1.4 高斯正弦脉冲

在 FDTD 仿真中，高斯正弦脉冲因其局域化和宽带特性常被用作源。该脉冲由一个高斯包络调制一个正弦载波定义，其数学表达式为 [4]：

$$E(t) = E_0 \exp\left(-\frac{(t - t_0)^2}{2\sigma^2}\right) \sin(2\pi f_c t), \quad (23)$$

其中 $E_0$ 是峰值振幅，$t_0$ 是时间延迟，$\sigma$ 是脉冲宽度，$f_c$ 是正弦波的中心频率。高斯包络确保脉冲在时间上是局域化的，而正弦分量决定了其频率内容。

在 FDTD 的背景下，可以通过更新特定网格点的电场分量将源引入仿真域。这允许研究脉冲与各种介质和边界的相互作用。

这意味着体积内能量密度的变化是由于能量通过体积边界的净通量造成的。图中能量的稳定表明在考虑边界吸收后，内部能量守恒 [2]。

在本工作中，将一个圆形介质引入二维 FDTD 计算域，以研究电磁波与介质物体的相互作用，如图 1 所示。介质圆柱体的相对介电常数 ($\epsilon_r$) 为 30，电导率 ($\sigma$) 为 0.3 S m$^{-1}$。圆柱体的直径为 20 cm，代表无损和有损线性各向同性均匀介质 (LIHMs)。

*无损*线性各向同性均匀介质 (LIHM) 是指材料电导率为零 ($\sigma = 0$ S m$^{-1}$) 的介质。在这种介质中，电磁波可以无能量损失地传播。材料的属性，如相对介电常数 ($\epsilon_r$)，会影响波的速度和方向，但不会影响其振幅。

相比之下，*有损* LIHM 是一种电导率非零 ($\sigma > 0$ S m$^{-1}$) 的材料。在这种情况下，介质会吸收部分电磁波的能量，导致波在传播过程中衰减。本工作中以 $\sigma = 0.3$ S m$^{-1}$ 为特征的介质圆柱体就是有损介质的一个例子，它允许研究理想化（无损）和现实（有损）两种条件。

介质圆柱体的存在会影响电磁波的传播，引起反射、折射和散射等现象。这些效应对于理解波在现实世界应用（如雷达和无线通信）中的行为至关重要。

在存在介质的情况下，FDTD 仿真的更新方程被修改以考虑材料属性。对于电场分量 $E_z$，更新方程为

$$E_z^{n+1}(i, j) = \frac{1 - \frac{\sigma \Delta t}{2\epsilon}}{1 + \frac{\sigma \Delta t}{2\epsilon}} E_z^n(i, j) + \frac{\Delta t}{\epsilon \left(1 + \frac{\sigma \Delta t}{2\epsilon}\right)} \left[ \frac{H_y^n(i, j) - H_y^n(i - 1, j)}{\Delta x} - \frac{H_x^n(i, j) - H_x^n(i, j - 1)}{\Delta y} \right], \quad (24)$$

其中 $\epsilon$ 是介质的介电常数，$\Delta t$ 是时间步长，$\Delta x$ 和 $\Delta y$ 分别是 $x$ 和 $y$ 方向的空间步长。

对于磁场分量 $H_x$ 和 $H_y$，更新方程与自由空间情况相同，因为磁导率被假定为自由空间的磁导率 ($\mu = \mu_0$)

$$H_x^{n+1/2}(i, j) = H_x^{n-1/2}(i, j) - \frac{\Delta t}{\mu_0} \frac{E_z^n(i, j + 1) - E_z^n(i, j)}{\Delta y}, \quad (25)$$

$$H_y^{n+1/2}(i, j) = H_y^{n-1/2}(i, j) + \frac{\Delta t}{\mu_0} \frac{E_z^n(i + 1, j) - E_z^n(i, j)}{\Delta x}. \quad (26)$$

通过将圆形介质集成到 FDTD 仿真中，本研究旨在深入了解电磁波与介质材料之间复杂的相互作用。理解这些相互作用对于各种电磁系统（如雷达和无线通信系统）的设计和分析至关重要。该仿真有助于可视化和量化介质对波传播的影响，从而能够更好地预测和优化系统性能 [4]。

介质中电磁波传播仿真的算法见算法框 1。

### 算法 1：带 PML 和介质的二维 FDTD 电磁波仿真

**数据：** 仿真参数：$dx, dy, dt, Lx, Ly, T$
**结果：** 电磁波传播的动画和绘图

**1 初始化：**
- 定义常数：$c_0, \epsilon_0, \mu_0$
- 计算网格大小 $Nx, Ny$，时间步数 $Nt$
- 初始化介电常数矩阵 $\epsilon_r$ 和电导率矩阵 $\sigma$
- 在 $\epsilon_r$ 和 $\sigma$ 中设置圆形介质
- 初始化场数组 $E_z, H_x, H_y$
- 定义源参数：位置、脉冲宽度、频率 $f_0$
- 对 $\sigma$ 应用 PML 边界条件

**9 主要仿真步骤：**
- **对于**每个时间步 $n$ 从 $0$ 到 $Nt - 1$ **执行**
  - 计算当前时间 $t = n \times dt$
  - 计算时间 $t$ 的源脉冲
- **结束**

- 使用以下公式更新源位置的电场 $E_z$：
$$E_z^{n+1}(i, j) = \frac{1 - \frac{\sigma \Delta t}{2\epsilon_0}}{1 + \frac{\sigma \Delta t}{2\epsilon_0}} E_z^n(i, j) + \frac{\Delta t}{\epsilon \left(1 + \frac{\sigma \Delta t}{2\epsilon_0}\right)} \times \left[ \frac{H_y^n(i, j) - H_y^n(i - 1, j)}{\Delta x} - \frac{H_x^n(i, j) - H_x^n(i, j - 1)}{\Delta y} \right]$$

- 使用以下公式更新磁场 $H_x, H_y$：
$$H_x^{n+1/2}(i, j) = H_x^{n-1/2}(i, j) - \frac{\Delta t}{\mu_0} \left( \frac{E_z^n(i, j + 1) - E_z^n(i, j)}{\Delta y} \right)$$
$$H_y^{n+1/2}(i, j) = H_y^{n-1/2}(i, j) + \frac{\Delta t}{\mu_0} \left( \frac{E_z^n(i + 1, j) - E_z^n(i, j)}{\Delta x} \right)$$

- 应用 PML 条件并使用以下公式更新场：
$$D_z^{n+1/2}(i, j) = g_{i3}(i)g_{j3}(j)D_z^{n-1/2}(i, j) + 0.5g_{i2}(i)g_{j2}(j) \times \left[ H_y^n\left(i + \frac{1}{2}, j\right) - H_y^n\left(i - \frac{1}{2}, j\right) - H_x^n\left(i, j + \frac{1}{2}\right) + H_x^n\left(i, j - \frac{1}{2}\right) \right].$$

- 每 10 步存储结果并计算总能量：**如果** $n \mod 10 == 0$ **则**
  - 存储当前 $E_z$ 场用于动画
  - 计算并存储系统中的总能量
- **结束**

**21 可视化：**
- 创建 $E_z$ 随时间变化的二维动画
- 在选定的时间步生成 $E_z$ 的三维曲面图
- 绘制总电磁能量随时间变化的函数

### 1.5 问题描述

本工作基于在介质中模拟二维 FDTD 电磁波传播。该仿真将包含反射、折射和吸收的高级特性和可视化。仿真设置包括各种物理常数、仿真参数、材料属性、场初始化、源配置和 PML 边界条件 (BC)。所选参数见表 1。

在此仿真中，真空空间与介质一起考虑，以研究电磁波在理想条件下的行为。包含真空使我们能够观察波的自然行为，最大限度地减少色散和损耗等外部影响。这为理解反射和折射等波现象提供了清晰的基准。

表 1 常数、材料属性、源配置和 PML BC 汇总

| 参数 | 值/类型 | 单位 |
|---|---|---|
| *常数* | | |
| 光速 ($c_0$) | $3 \times 10^8$ | $\text{m s}^{-1}$ |
| 真空介电常数 ($\epsilon_0$) | $8.54 \times 10^{-12}$ | $\text{F m}^{-1}$ |
| 真空磁导率 ($\mu_0$) | $4\pi \times 10^{-7}$ | $\text{H m}^{-1}$ |
| *材料属性* | | |
| 相对介电常数 ($\epsilon_r$) | 30 | – |
| 电导率 ($\sigma$) | 0.30 | $\text{S m}^{-1}$ |
| 介质圆柱体直径 | 0.20 | m |
| *仿真参数* | | |
| $x$ 方向空间步长 ($\Delta x$) | 0.01 | m |
| $y$ 方向空间步长 ($\Delta y$) | 0.01 | m |
| 时间步长 ($\Delta t$) | $0.9 \times \frac{\Delta x}{c_0\sqrt{2}}$ | s |
| $x$ 方向域长度 ($L_x$) | 2.0 | m |
| $y$ 方向域长度 ($L_y$) | 2.0 | m |
| 介质中心位置 | 1.0, 1.0 | m |
| 总仿真时间 ($T$) | $1 \times 10^{-7}$ | s |
| *源配置* | | |
| 位置 | $\left(\frac{N_x}{4}, \frac{N_y}{2}\right) = (0.5, 1.0)$ | m |
| 脉冲宽度 | $10^{-10}$ | s |
| 频率 ($f_0$) | $5 \times 10^6$ | Hz |
| *PML BC* | | |
| 厚度 | 20 | cells |
| 最大电导率 ($\sigma_{\text{max}}$) | 0.1 | $\text{S m}^{-1}$ |

介电介质以其相对介电常数和电导率为特征，被包含在相同的仿真环境中，以观察这些材料特性如何影响波的传播。通过研究波与介电介质的相互作用，我们可以分析它如何在反射、折射和吸收方面改变波的行为。这种综合方法确保在受控的仿真环境中，能够清晰理解介电介质对波行为的影响。

## 2 提示词

为了有效利用 ChatGPT 来构建和求解介电介质中的二维 FDTD 电磁波传播仿真，提示词必须结构化，包含具体指令，并提供全面而精确的输入。目标是确保问题被清晰阐述，并包含所有必要参数，以获得精确且正确的解决方案。该任务涉及完美地定义物理常数、仿真参数、材料特性、场初始化、源配置、PML 边界条件和分析要求。提示词必须指定以下细节：

- **物理常数**：指定光速、真空介电常数和真空磁导率。
- **仿真参数**：描述空间步长、时间步长、计算域尺寸和仿真时间。
- **材料特性**：定义介电介质的相对介电常数和电导率，及其在计算域中的几何位置。
- **场初始化**：指定电场和磁场的初始化。
- **源配置**：描述源类型、位置、脉冲宽度和频率。
- **PML 边界条件**：提及 PML 边界的厚度和最大电导率。
- **单位**：确保所有输入使用一致的单位，以避免仿真中的错误。

提示词还必须包含一组指令或指南，以确保 ChatGPT 清晰理解任务并按要求显示结果。以下是针对该特定研究领域提供的指令：

- **FDTD 设置**：定义空间和时间步长、初始化场数组以及应用电场和磁场的 FDTD 更新方程的指令。将材料特性和 PML 边界条件纳入仿真的指令。
- **源实现**：定义源配置的指令，包括其位置、脉冲宽度和频率。
- **后处理**：计算输出（如电场和磁场分布）、随时间可视化场以及分析波与介电介质相互作用的指令。在适用的情况下，可以提供公式或伪代码，以减少对 ChatGPT 的假设。
- **可视化**：在提示词中提及输出格式。提供生成场分布图或动画的指令，并包含适当的图例、标签和颜色映射，以便更好地理解。
- **要求 ChatGPT 在代码中添加注释的指令**：请求在代码中添加注释，以解释所执行的步骤和计算。

> 作为一名计算物理学家，生成一个完整的 Python 程序，用于介电介质中的二维有限差分时域（FDTD）电磁波传播仿真。该程序必须包含以下组件和功能，并使用与本脚本中相同的函数名。

1. **导入必要的库：**
   - `numpy` 用于数值计算，
   - `matplotlib` 用于绘图和动画，
   - `cm` 来自 `matplotlib`。

2. **定义物理常数：**
   - 真空中的光速 ($c_0 = 3 \times 10^8 \text{ m s}^{-1}$)，
   - 真空介电常数 ($\epsilon_0 = 8.54 \times 10^{-12} \text{ F m}^{-1}$)，
   - 真空磁导率 ($\mu_0 = 4\pi \times 10^{-7} \text{ H m}^{-1}$)。

3. **设置仿真参数：**
   - 空间步长 ($\Delta x, \Delta y$) = (0.01, 0.01 m)，
   - 为稳定性计算的时间步长 ($\Delta t$) = $0.9 \times \frac{\Delta x}{c_0\sqrt{2}}$，
   - 计算域尺寸 ($L_x, L_y$) = (2, 2 m)，
   - 总仿真时间 ($T$) = $1 \times 10^{-7}$ s，
   - 计算网格尺寸 ($N_x, N_y$) 和时间步数 ($N_t$)。

4. **创建材料特性：**
   - 在计算域中心定义一个圆形介电介质：$\epsilon_r, \sigma$，
   - 中心：$center\_x = 0.5 \times N_x, center\_y = 0.5 \times N_y$，
   - 半径：$radius = \frac{0.20}{\Delta x}$，
   - 为该介质设置相对介电常数 ($\epsilon_r$) = 30 和电导率 ($\sigma$) = 0.30 S m$^{-1}$。

5. **初始化场数组：**
   - 电场 ($E_z$)，
   - 磁场 ($H_x, H_y$)。

6. **设置源参数：**
   - 源位置：$(N_x//4, N_y//2)$，
   - 脉冲宽度：$1 \times 10^{-10}$ s，
   - 频率：$5 \times 10^6$ Hz。

7. **设置 PML 边界条件：**
   - PML 厚度：20 个网格单元，
   - 最大电导率 ($\sigma_{\text{max}}$)：0.1 S m$^{-1}$。

   创建一个函数 `apply_pml()`，使用 `for` 循环在 `pml_thickness` 范围内。此函数将 PML 边界条件应用于二维网格中的电导率数组 `sigma`，该数组在 FDTD 仿真中用于在边界吸收出射波并防止反射。

8. **创建电磁场的更新函数：**
   - 包括在单个函数中更新磁场 $H_x$ 和 $H_y$、更新电场 $E_z$，然后应用电导率进行吸收。

9. **仿真函数：**
   - 创建一个函数 `run_simulation()`：此函数运行电磁波传播仿真，并定期捕获电场快照。该函数应在由相对介电常数 ($\epsilon_r$) 和电导率 ($\sigma$) 表征的介质中传播高斯调制正弦脉冲波。它每 10 个时间步捕获一次电场 ($E_z$)，并将这些快照作为“帧”存储在列表中，以供后续分析或可视化。
   - 创建一个函数 `animate(frames, title)`：从一系列帧创建电场动画，并将其保存为 GIF 或 MP4 文件。
   - 创建一个函数 `run_simulation_3D_plot()`：在特定时间帧（100、500、1000、1200）捕获电场 ($E_z$) 快照，用于三维绘图。
   - 创建一个函数 `plot_3d_surface(Ez, title)`：绘制电场分量 $E_z$ 的三维曲面图。
   - 创建一个函数 `calculate_energy(Ez, Hx, Hy, eps_r, dx, dy)`：计算系统中的总电磁能量。
   - 创建一个函数 `run_simulation_with_energy()`：运行仿真并定期跟踪系统的能量。

10. **运行仿真并绘制结果：**
    - 调用函数 `energies = run_simulation_with_energy()` 并使用适当的标签和标题绘制结果。
    - 调用函数 `frames = run_simulation()`。
    - 调用函数 `frames_1 = run_simulation_3D_plot()`。
    - 调用函数 `animate(frames, '2D FDTD Simulation of Gaussian Pulse')`。
    - 为特定时间间隔绘制三维曲面图。

## 3 代码清单

```python
#### 运行代码的说明。
#* 第 104 行和第 106 行允许用户保存此可视化的 GIF 和动画视频。
#* 如果你将第 104 行运行为 GIF，可视化效果最佳，因为视频处理可能需要一段时间。

import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from matplotlib import cm
from mpl_toolkits.mplot3d import Axes3D

#### 常数
c0 = 3e8  # 真空中的光速
eps0 = 8.854e-12  # 真空介电常数
mu0 = 4 * np.pi * 1e-7  # 真空磁导率

#### 仿真参数
dx = 0.01  # 空间步长 (m)
dy = 0.01  # 空间步长 (m)
dt = 0.9 * dx / (c0 * np.sqrt(2))  # 时间步长 (s)
Lx = 2.0  # 计算域在 x 方向的长度 (m)
Ly = 2.0  # 计算域在 y 方向的长度 (m)
T = 1e-7  # 总仿真时间 (s)

Nx = int(Lx / dx)  # x 方向的空间步数
Ny = int(Ly / dy)  # y 方向的空间步数
Nt = int(T / dt)  # 时间步数

#### 圆形介电介质的材料特性
eps_r = np.ones((Nx, Ny))
sigma = np.zeros((Nx, Ny))
center_x = int(0.5 * Nx)
center_y = int(0.5 * Ny)
```

## 4 验证测试

工作的最重要部分是验证由ChatGPT-4生成的程序，并确保结果符合问题描述中所述问题的解决方案。

本工作的验证是通过将FDTD仿真结果与其他技术论文中呈现的结果进行比较，并通过自我验证来完成的。由ChatGPT生成的FDTD程序在集成开发环境（IDE）上运行。它生成电磁波传播的可视化，包括反射、折射和吸收，并与预期结果进行比较。比较涉及检查场分布的准确性以及随时间变化的能量守恒。

接下来，我将讨论通过匹配研究论文中的类似图表进行的验证。将FDTD仿真的结果与已确立的研究结果进行比较，以确保ChatGPT生成代码的准确性和有效性。

### 4.1 验证：图形化

在时间帧 $t = 1200$ s 时的FDTD仿真结果与[5]中讨论的类似研究中观察到的结果非常吻合。对称性、波相互作用模式和边界条件都反映了FDTD程序生成的仿真的准确性。

来自[5]的图像显示了在时间帧 $t = 75$ s 时平面波入射到介质圆柱体上的仿真，而图5是FDTD在时间帧 $t = 1200$ s 时对高斯波的仿真。尽管波形和仿真参数不同，但两个结果都展示了与介质一致的相互作用，从而可以对波的反射和折射模式进行比较分析。

- **波相互作用模式：** 两个可视化都显示了两个明显的峰值，中间有一个谷值，表明与介质的波相互作用模式相似。
- **对称性：** 两个图像中的波传播都呈现对称性，表明介质属性和边界的建模是正确的。
- **边界条件：** 两个仿真都使用了吸收边界条件（PML），这从边缘没有反射波可以明显看出。

这些相似之处验证了所采用的FDTD仿真方法，并证实了其在模拟介质中电磁波相互作用的可靠性。

#### 4.1.1 验证：能量守恒分析

提示词有其自己的方法，通过下面讨论的能量守恒方法来验证它生成的程序。

图6中的图表显示了总电磁能量随时间的变化。图7中相应的快照直观地描绘了波在不同时间步与介质的相互作用。关键观察包括：

![](img/2c3862d08f86317d19b10d042ed1853d_221_0.png)

**图5** 使用二维有限差分时域（FDTD）仿真在时间帧 $t = 1200$ s 时生成的电场分量 $E_z$ 的三维可视化。该图说明了电磁波在介质内的传播，展示了波在介质内反射和折射时的复杂相互作用。

![](img/2c3862d08f86317d19b10d042ed1853d_221_1.png)

**图6** 二维FDTD仿真中总电磁能量随时间的变化。该图展示了计算域内的能量守恒，并验证了FDTD仿真随时间变化的准确性。

```python
radius = int(0.20 / dx)

for i in range(Nx):
    for j in range(Ny):
        if (i - center_x)**2 + (j - center_y)**2 <= radius**2:
            eps_r[i, j] = 30
            sigma[i, j] = 0.3

#### Field arrays
Ez = np.zeros((Nx, Ny))
Hx = np.zeros((Nx, Ny))
Hy = np.zeros((Nx, Ny))

#### Source parameters
source_position = (Nx // 4, Ny // 2)
pulse_width = 1e-10

f0 = 5e6 # Frequency (Hz)

#### PML boundary conditions
pml_thickness = 20  # Number of cells in PML
sigma_max = 0.1  # Maximum conductivity in PML

def apply_pml(sigma, pml_thickness, sigma_max):
    for i in range(pml_thickness):
        sigma[i, :] = sigma_max * (pml_thickness - i) / pml_thickness
        sigma[-i-1, :] = sigma_max * (pml_thickness - i) / pml_thickness
        sigma[:, i] = sigma_max * (pml_thickness - i) / pml_thickness
        sigma[:, -i-1] = sigma_max * (pml_thickness - i) / pml_thickness

apply_pml(sigma, pml_thickness, sigma_max)

def update_fields(Ez, Hx, Hy, eps_r, sigma):
    # Update magnetic fields Hx and Hy
    Hx[:, :-1] -= (dt / mu0 / dy) * (Ez[:, 1:] - Ez[:, :-1])
    Hy[:-1, :] += (dt / mu0 / dx) * (Ez[1:, :] - Ez[:-1, :])

    # Update electric field Ez
    Ez[1:-1, 1:-1] += (dt / eps0 / eps_r[1:-1, 1:-1]) * (
        (Hy[1:-1, 1:-1] - Hy[:-2, 1:-1]) / dy -
        (Hx[1:-1, 1:-1] - Hx[1:-1, :-2]) / dx
    )

    # Apply conductivity for absorption
    Ez *= np.exp(-sigma * dt / eps0)

def run_simulation():
    frames = []
    for n in range(Nt):
        t = n * dt
        pulse = np.exp(-((t - 4 * pulse_width) ** 2) / (
            pulse_width ** 2)) * np.cos(2 * np.pi * f0 * t)
        Ez[source_position] += pulse

        update_fields(Ez, Hx, Hy, eps_r, sigma)

        if n % 10 == 0:
            frames.append(np.copy(Ez))

    return frames

def animate(frames, title):
    fig, ax = plt.subplots()

    def update(frame):
        ax.clear()
        im = ax.imshow(frame.T, cmap=cm.viridis, vmin=-0.01, vmax=0.01, animated=True)
        ax.set_title(title)
        return [im]

    ani = animation.FuncAnimation(fig, update, frames=frames,
        interval=50, blit=True)
    #Save as GIF using Pillow
    #ani.save("2D_FDTD_Simulation.gif", writer='pillow')
    #Save as MP4 video using ffmpeg
    #ani.save("2D_FDTD_Simulation.mp4", writer='ffmpeg')
    plt.show()
    return ani

def run_simulation_3D_plot():
    frames_1 = []
    time_frames = [100, 500, 1000, 1200]  # Time frames for capturing the results
    for n in range(Nt):
        t = n * dt
        pulse = np.exp(-((t - 4 * pulse_width) ** 2) / (
            pulse_width ** 2)) * np.cos(2 * np.pi * f0 * t)
        Ez[source_position] += pulse

        update_fields(Ez, Hx, Hy, eps_r, sigma)

        if n in time_frames:
            frames_1.append(np.copy(Ez))

    return frames_1

def plot_3d_surface(Ez, title):
    fig = plt.figure()
    ax = fig.add_subplot(111, projection='3d')
    X, Y = np.meshgrid(np.arange(Ez.shape[0]), np.arange(Ez.shape[1]))
    surf = ax.plot_surface(X, Y, Ez.T, cmap=cm.viridis, edgecolor='black')
    ax.set_title(title)
    ax.set_xlabel('X')
    ax.set_ylabel('Y')
    ax.set_zlabel('Electric Field (Vm$^{-1}$)')

    plt.show()

def calculate_energy(Ez, Hx, Hy, eps_r, dx, dy):
    electric_energy = 0.5 * eps0 * np.sum(eps_r * Ez**2) * dx * dy
    magnetic_energy = 0.5 * np.sum((Hx**2 + Hy**2) / mu0) * dx * dy
    total_energy = electric_energy + magnetic_energy
    return total_energy

def run_simulation_with_energy():
    energies = []
    for n in range(Nt):
        t = n * dt
        pulse = np.exp(-((t - 4 * pulse_width) ** 2) / (pulse_width ** 2)) * np.cos(2 * np.pi * f0 * t)
        Ez[source_position] += pulse

        update_fields(Ez, Hx, Hy, eps_r, sigma)

        if n % 10 == 0:
            energy = calculate_energy(Ez, Hx, Hy, eps_r, dx, dy)
            energies.append(energy)
    return energies

#### Run the simulations and plotting
energies = run_simulation_with_energy()
plt.figure()
plt.plot(np.arange(0, Nt, 10) * dt, energies)
plt.xlabel('Time (s)')
plt.ylabel('Total Electromagnetic Energy (J)')
plt.title('Energy Conservation in 2D FDTD Simulation')
plt.grid(True)
plt.show()

#### Run simulation and create animation, create 3D surface plots
frames = run_simulation()
frames_1 = run_simulation_3D_plot()

time_labels = [100, 500, 1000, 1200]
animate(frames, '2D FDTD Simulation of Gaussian Pulse')
for frame_1, label in zip(frames_1, time_labels):
    plot_3d_surface(frame_1, f'2D FDTD Simulation at T={label} s')
```

清单1 ChatGPT解决介质中电磁波传播问题的输出

## 5 讨论

在 ChatGPT-4 生成程序后，将其在任何集成开发环境（IDE）中运行之前，有几个方面需要验证。这些方面总结如下：

- **程序的完整性**：你必须确认 ChatGPT 4 已为此类工作提供了完整的程序，其中你需要展示结果而非生成数字。主要问题在于，每次输入提示词时，生成的提示词版本会略有不同，这使得结果难以预测。
- **分步骤生成**：有时，ChatGPT-4 会以分步骤的方式生成代码，而不是作为一个单一、集成的应用程序。如果发生这种情况，请请求提供完整的程序。
- **短期记忆容量**：ChatGPT-4 的输出存在限制，它会精确输出提示词所指示的内容；之后，你必须再次提示，以专注于第一次提示中提供的细节。虽然声称其准确，但最新版本的 ChatGPT-4o 可以完整阅读提示词，并生成尽可能精确的程序；根据提示词，它能够基于准确的用户提示提供所需的输出。
- **更新与帧**：作为可视化目标，必须检查更新后的电场方程是否在每一步都捕获了帧，以实现平滑的模拟。
- **经验教训**：与现有任何其他模型相比，ChatGPT-4 在解决复杂任务方面更为先进。你提供的参考资料和资源越多，准确性就越高。比较 ChatGPT-4 和 4o 这两个模型，较新的模型能精确地、甚至超出预期地交付结果；与 ChatGPT-4 相比，它能处理更大量的数据。如果你需要复杂的数学推理，版本 4 值得考虑。

## 6 结论

本研究旨在使用 ChatGPT-4 生成一个 Python 程序，利用二维时域有限差分（FDTD）方法模拟电磁波在介质中的传播。目标是研究波在不同介质环境中的相互作用，如反射、透射和吸收。

观察到 ChatGPT-4 需要全面且精确的输入才能准确执行，正如在提示词部分所讨论的那样。详细的任务描述和明确的指令是必要的，以确保 ChatGPT-4 不会对 FDTD 模拟设置中的关键因素做出任何假设。

将 ChatGPT-4 生成的 FDTD 程序与理论模型和既定方法进行比较，表明其解是正确构建的。模拟结果，包括电场和磁场分布，与理论预测一致，并且与其他既定方法产生的结果具有可比性。

通过图形解进行的验证表明，随着网格分辨率的增加，FDTD 结果趋于收敛。高斯正弦脉冲及其与圆柱形介质相互作用的模拟，提供了波传播现象的精确可视化。完美匹配层边界条件（PML BC）的实施有效地最小化了边界处的反射，进一步验证了模拟的准确性。

能量守恒分析证实了生成代码的物理准确性，在初始被 PML 边界吸收后，总能量随时间趋于稳定。ChatGPT-4 生成的 FDTD 模拟的整体性能表现出高精度和高可靠性。

总之，本研究验证了 ChatGPT-4 能够生成准确且可靠的 FDTD 模拟程序，极大地简化并改进了解决具有挑战性的电磁波传播问题的过程。这种 AI 在计算电磁学中的有效应用展示了其在科学计算中的广泛适用性，并为自动化创建复杂模拟工具提供了一种可行的方法。

## 参考文献

1.  D. Sarkar, “FDTD Analysis of Guided Electromagnetic Wave Interaction with Time-Modulated Dielectric Medium,” *Springer Nature Singapore*, 2022. ISBN: 978-981-19-1630-4, https://doi.org/10.1007/978-981-19-1630-4.
2.  J. Chen and Y. Kougong, “Energy and momentum of electromagnetic waves in media,” *Journal of Optics*, 2023, https://doi.org/10.1007/s12596-023-01183-0.
3.  N. Faruk and U. M. Gana, “FDTD Modelling of Electromagnetic waves in Stratified Medium,” *Global Journal of Engineering Research*, 2013, https://doi.org/10.4314/gjer.v12i1.1.
4.  D. M. Sullivan, “Electromagnetic Simulation Using the FDTD Method,” *Wiley-IEEE Press*, 2013. ISBN: 9781118646700, https://doi.org/10.1002/9781118646700.
5.  E. Balti, “Finite-Difference Time-Domain Simulations,” *engrxiv*, 2021, https://doi.org/10.31224/osf.io/yjcs8.
6.  K. Yee, “Numerical solution of initial boundary value problems involving Maxwell’s equations in isotropic media,” *IEEE Transactions on Antennas and Propagation*, vol. 14, no. 3, pp. 302–307, 1966, https://doi.org/10.1109/TAP.1966.1138693.
7.  J. X. Liu, Z. K. Yang, L. Ju, et al. “Boltzmann Finite-Difference Time-Domain Method Research Electromagnetic Wave Oblique Incidence into Plasma.” *Plasmonics* 13, 1699–1704, 2018, https://doi.org/10.1007/s11468-017-0681-3.

# 使用格子玻尔兹曼方法模拟绕障碍物流动

Fenil Lathiya 和 Bernhard Eidel

**摘要** 本章深入探讨了 ChatGPT-4o 为圆形或方形障碍物周围的二维流体流动模拟生成 Python 代码的过程。数值解是通过使用 D2Q9 模型的格子玻尔兹曼方法（LBM）实现的。本章的大部分内容致力于该特定任务的提示词工程的复杂性，以及对生成代码的彻底验证。代码的性能通过与商业求解器获得的结果进行严格测试，重点关注速度场、压力场和压力分布。所有标准上显著的定量一致性证明了 GPT-4o 在为复杂流体动力学模拟生成准确可靠代码方面的有效性。

## 1 引言

流体动力学的研究涉及理解流体绕障碍物的流动行为，这是一项需要先进计算方法的任务。格子玻尔兹曼方法（LBM）是计算流体动力学（CFD）中的一种方法，它采用基于格子网格的方法。该方法在微观层面使用粒子分布函数和动力学理论对流体行为进行建模，然后可以将其转化为宏观流体特性。关于格子玻尔兹曼方法及其应用的全面概述，我们参考文献 [1]；关于 LBM 在流体流动中的可靠介绍，参考文献 [2]。

本文分为几个部分，以全面讨论人工智能辅助编码项目。在本引言之后，下一节详细介绍了编码任务的制定，解释了问题设置和所采取的方法。

F. Lathiya · B. Eidel (✉)
M5, IMFD, TUBAF, Freiberg, Germany
e-mail: [bernhard.eidel@imfd.tu-freiberg.de](mailto:bernhard.eidel@imfd.tu-freiberg.de)

F. Lathiya
e-mail: [Fenil-Maganbhai.Lathiya@student.tu-freiberg.de](mailto:Fenil-Maganbhai.Lathiya@student.tu-freiberg.de)

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2025
B. Eidel (ed.), *GPT for Python-Coding in Computational Materials Science and Mechanics*, Studies in Computational Intelligence 1198,
[https://doi.org/10.1007/978-3-031-85470-5_10](https://doi.org/10.1007/978-3-031-85470-5_10)

接下来，代码清单部分展示了用于LBM模拟的AI生成的Python代码。代码测试/性能部分通过测试以及与ANSYS Fluent的对比，评估了代码的性能和准确性。讨论部分对结果进行了分析，并阐述了从项目中获得的见解。最后，结论部分总结了研究的发现和意义。附录中包含了更多细节和数据。

### 1.1 格子玻尔兹曼方法：理论与建模

LBM背后的核心思想是使用在离散格子网格上移动并相互碰撞的粒子来表示流体。该方法的关键在于描述粒子分布函数演化的玻尔兹曼方程。该方程的一个关键组成部分是碰撞步骤[7]，其表达式为

$$f_{\text{out}} = f_{\text{in}} - \omega \left(f_{\text{in}} - f_{\text{eq}}\right),$$

其中 $f_{\text{in}}$ 是入射粒子分布函数，$f_{\text{out}}$ 是碰撞后的出射粒子分布函数，$\omega$ 是松弛参数，$f_{\text{eq}}$ 是平衡分布函数。

LBM的优势在于其处理复杂边界条件（BC）的简便性以及模拟各种类型流动的灵活性，这使其成为研究障碍物周围流体流动的理想方法。该方法通过对微观粒子动力学进行平均，将其转化为宏观流动特性，如速度场和压力场。

在LBM中，流体被建模为位于离散格子节点上的粒子集合。这些粒子传播到相邻节点并发生碰撞，根据预定义的规则重新分配其速度。流体的宏观属性，如密度和速度，是通过对粒子分布函数取矩获得的。

LBM的一个显著优势是其能够轻松处理复杂几何形状和边界条件。传统的计算流体动力学（CFD）方法通常需要复杂的网格划分技术和边界条件公式。相比之下，LBM使用简单的反弹规则在固体表面施加无滑移边界条件，使其在处理涉及障碍物的问题时实现起来更为直接。

LBM中使用的标准格子模型是用于二维流动的D2Q9模型（见第1.2节）。在该模型中，格子中的每个节点有九个可能的速度矢量，包括一个静止的和八个向不同方向运动的。每个节点处的粒子分布函数根据LBM方程演化，[3]

$$f_i(\boldsymbol{x} + \boldsymbol{e}_i, t + 1) = f_i(\boldsymbol{x}, t) + \Omega_i,$$

其中 $f_i$ 是沿方向 $\boldsymbol{e}_i$ 的粒子分布函数，$\Omega_i$ 表示碰撞算子，它模拟了由于碰撞导致的粒子重新分布。碰撞算子 $\Omega_i$ 通常由Bhatnagar-Gross-Krook（BGK）近似表示，其简化为[7]：

$$\Omega_i = -\frac{1}{\tau} \left( f_i(\mathbf{x}, t) - f_i^{\text{eq}}(\mathbf{x}, t) \right). \tag{3}$$

这里，$\tau$ 是松弛时间参数，$f_i^{\text{eq}}$ 是局部平衡分布函数。BGK近似确保系统随时间向平衡态松弛，松弛速率由 $\tau$ 控制。碰撞算子 $\Omega_i$ 将碰撞项简化为向局部平衡分布 $f_i^{\text{eq}}$ 的松弛。这个松弛过程发生在特征时间尺度 $\tau$ 上，确保系统逐渐接近平衡。

D2Q9模型的平衡分布函数 $f_{\text{eq}}$ 由下式给出[4]

$$f_{\text{eq},i} = w_i \rho \left[ 1 + \frac{\mathbf{e}_i \cdot \mathbf{u}}{c_s^2} + \frac{(\mathbf{e}_i \cdot \mathbf{u})^2}{2c_s^4} - \frac{u^2}{2c_s^2} \right], \tag{4}$$

其中 $w_i$ 是与每个方向相关的权重，$\rho$ 是流体密度，$\mathbf{u}$ 是宏观速度，$c_s$ 是格子中的声速。

宏观流体属性，如密度 $\rho$ 和速度 $\mathbf{u}$，是通过对粒子分布函数取矩获得的[4]

$$\rho = \sum_i f_i, \tag{5}$$
$$\rho \mathbf{u} = \sum_i f_i \mathbf{e}_i. \tag{6}$$

### 1.2 D2Q9模型

D2Q9模型，是“二维、九方向”的缩写，是LBM中用于模拟二维流体流动的一种常用格子模型。该模型在CFD中至关重要，因为它在宏观层面模拟复杂流体行为方面效率很高。

**结构与速度矢量：** D2Q9模型建立在方形格子上，其中每个节点与其最近邻和次近邻相连，从而能够全面表示流体流动方向。每个节点的连接性和可能的运动方向如图1所示：

- $\mathbf{e}_0 = (0, 0)$：表示静止粒子。
- $\mathbf{e}_1 = (1, 0)$, $\mathbf{e}_2 = (0, 1)$, $\mathbf{e}_3 = (-1, 0)$, $\mathbf{e}_4 = (0, -1)$：向最近邻运动。
- $\mathbf{e}_5 = (1, 1)$, $\mathbf{e}_6 = (-1, 1)$, $\mathbf{e}_7 = (-1, -1)$, $\mathbf{e}_8 = (1, -1)$：向次近邻运动。

**权重与分布函数：** 通过公式(4)与这些速度矢量相关的权重 $w_i$ 在模型的粒子分布计算中起着基础性作用[6]：

- $w_0 = \frac{4}{9}$ 对应静止粒子，
- $w_{1,2,3,4} = \frac{1}{9}$ 对应向最近邻运动的粒子，
- $w_{5,6,7,8} = \frac{1}{36}$ 对应向次近邻运动的粒子。

这些权重有助于定义平衡分布函数 $f_{eq}$，该函数将这些权重与密度和速度等宏观变量结合起来。此函数确保符合质量和动量守恒的宏观方程，从而在各种条件下提供准确的流体动力学模拟。

### 1.3 碰撞与迁移步骤

在LBM中，模拟通过两个主要步骤进行：碰撞和迁移。

#### 1.3.1 碰撞步骤

在此步骤中，每个格子节点处的粒子发生碰撞，并根据碰撞算子重新分配其速度。该算子通常基于Bhatnagar-Gross-Krook（BGK）近似，它通过假设单一的松弛参数 $\omega$ 来简化碰撞过程。碰撞后的分布函数由下式给出[3]

$$f_i^*(\boldsymbol{x}, t) = f_i(\boldsymbol{x}, t) + \omega \left( f_{\text{eq},i}(\boldsymbol{x}, t) - f_i(\boldsymbol{x}, t) \right). \tag{8}$$

#### 1.3.2 迁移步骤

在此步骤中，粒子根据其速度移动到相邻的格子节点。分布函数按如下方式更新[3]

$$f_i(\boldsymbol{x} + \boldsymbol{e}_i \Delta t, t + \Delta t) = f_i^*(\boldsymbol{x}, t). \tag{9}$$

### 1.4 边界条件

应用适当的边界条件对于准确模拟障碍物周围的流体流动至关重要。在LBM中，可以轻松实现多种边界条件[8]：

- **无滑移边界条件**：此条件应用于固体边界（例如障碍物表面），使用反弹规则。撞击边界的粒子沿其入射方向被反射回来，确保边界处的速度为零。
- **入口和出口边界条件**：这些条件用于指定模拟域边界的流体流动。常见的方法包括在入口指定恒定的速度剖面，在出口指定零梯度条件。

### 1.5 模拟设置

围绕方形/圆形障碍物的流体流动模拟涉及定义离散的格子网格、初始化粒子分布函数以及迭代应用碰撞和迁移步骤。边界条件，包括障碍物上的无滑移条件以及周期性的入口和出口条件，使用简单的反弹规则实现。模拟运行指定的迭代次数，并计算和可视化宏观属性，如速度场和压力场。

为此项目生成的Python代码使用D2Q9模型来模拟方形/圆形障碍物周围的流体流动。该代码初始化格子，设置边界条件，并迭代更新粒子分布函数。结果通过速度大小和压力场进行可视化，提供了关于障碍物周围流动行为的见解。

### 算法1：二维流体流动的格子玻尔兹曼方法

```
输入：格子尺寸 (Nx, Ny)，时间步数 T，雷诺数 Re，初始分布函数 f_i(x, t = 0)，边界条件，障碍物类型（方形/圆形），障碍物参数（中心 (cx, cy) 和尺寸）
输出：速度场 u(x, T)，密度场 ρ(x, T)

1 初始化：
2 初始化尺寸为 (Nx, Ny) 的格子网格，并设置障碍物形状和位置（方形或圆形）；
3 根据 Re 计算松弛参数 ω；
4 设置初始宏观变量：密度 ρ(x, 0) 和速度 u(x, 0)；
5 根据平衡分布函数 f_i^{eq}(ρ, u) 初始化分布函数 f_i(x, 0)；
6 for t = 0 to T do
7   碰撞步骤：
8   foreach 格子节点 x ∈ (Nx, Ny) do
9     从 f_i(x, t) 计算宏观变量 ρ(x, t) 和 u(x, t)；
10    计算平衡分布 f_i^{eq}(ρ, u)；
11    使用 BGK 近似更新分布函数：
      f_i(x, t + Δt) = f_i(x, t) - ω(f_i(x, t) - f_i^{eq}(ρ, u))
12  end
13  流动步骤：
14  foreach 格子方向 i do
15    将分布函数移动到相邻节点：
      f_i(x + c_i Δt, t + Δt) = f_i(x, t + Δt)
16  end
17  应用边界条件：
18  在 f_i(x, t + Δt) 上应用适当的边界条件（例如，墙壁的反弹格式、周期性、流出条件等）；
19  更新宏观量：
20  计算宏观量 ρ(x, t + Δt) 和 u(x, t + Δt)；
21 end
22 输出：
23 返回最终速度场 u(x, T) 和压力场 ρ(x, T)；
```

### 1.6 Python代码概述

理想情况下，AI为该项目生成的程序应使用D2Q9模型来模拟方形或圆形障碍物周围的流体流动，并包含以下关键组件：[5]

1.  **初始化**：应定义格子网格，并初始化粒子分布函数。
2.  **碰撞和流动**：代码应迭代应用碰撞和流动步骤来更新粒子分布函数。
3.  **边界条件**：应使用反弹规则应用无滑移边界条件。应指定入口和出口条件以维持流动。
4.  **可视化**：应计算并可视化宏观属性，如速度大小和压力场，以分析流动行为。

AI生成的代码展示了人工智能在协助复杂计算任务方面的潜力。通过提供详细的提示，AI能够生成使用LBM模拟流体流动的功能性代码。

本项目使用AI，特别是GPT-4o，来协助编写用于模拟障碍物周围流体流动的LBM代码。目标是评估AI在此复杂任务中生成Python代码的能力。后续章节将介绍待解决的具体问题、AI生成的提示、生成的代码、结果、其验证以及关于GPT-4o的一些评述。

通过审视AI与计算流体动力学的交叉点，本报告旨在突出AI辅助编码在科学研究中的优势和局限性。

## 2 提示

### 2.1 问题陈述定义

该模拟涉及使用LBM在二维矩形域内对障碍物周围的流体流动进行建模。该域由以下参数定义：

-   **域尺寸**：计算域的宽度为 $nx$，高度为 $ny$。此处1个格子间距等于1mm，即在 $nx$ mm宽度方向有 $nx$ 个格子节点，在 $ny$ mm高度方向有 $ny$ 个格子节点。
-   **坐标系**：原点 (0,0) 位于域的左下角。$x$ 轴水平向右延伸，$y$ 轴垂直向上延伸。
-   **障碍物**：障碍物可以是方形或圆形，根据用户输入定位在域内。
    -   对于**方形障碍物**，用户指定中心 ($cx$, $cy$) 的 $x$ 和 $y$ 坐标以及边长。
    -   对于**圆形障碍物**，用户指定中心 $(cx, cy)$ 的 $x$ 和 $y$ 坐标以及半径。

**离散化：** 格子节点均匀分布，形成覆盖该域的网格。流动模拟使用这些离散点来建模流体动力学。

图2草绘了带有示例障碍物的模拟域。
为了在编码任务中明确起见，参数选择如表1所示。

表1 用于带障碍物流体模拟研究的参数选择

| 参数 | 值/类型 | 单位 |
| :--- | :--- | :--- |
| 域宽度 ($nx$) | 400 | mm |
| 域高度 ($ny$) | 100 | mm |
| 障碍物类型 | 圆形/方形 | |
| 障碍物中心 ($cx, cy$) | (100, 50) | (mm, mm) |
| 圆形半径 | 25 | mm |
| 方形边长 | 40 | mm |
| LBM单元尺寸 | 1 | mm |
| 时间步长 $\Delta t$ | 1 | s |
| 总时间步数 | 4000 | |
| 雷诺数 ($Re$) | 50 | |
| 上游速度 $u$ | 0.04 | mm/s |
| 模型类型 | 反弹格式 | |
| 障碍物边界条件 | 无滑移 | |
| 输出 | 速度、压力和流线图 | |

最终可用的提示如图3所示。它用于生成代码清单1。

> 扮演计算材料科学家和Python专家。
编写一个使用格子玻尔兹曼方法模拟二维障碍物周围流动的综合Python脚本。该脚本应完成以下任务：

-   初始化：
    -   定义一个宽度为 $nx$ = 400个格子节点、高度为 $ny$ = 100个格子节点的二维矩形计算域。
    -   初始化格子网格和每个格子节点的粒子分布函数。
    -   要求用户选择障碍物类型（方形或圆形）并指定尺寸和位置：
        -   对于方形障碍物，提示输入中心 ($cx$, $cy$) 的 $x$ 和 $y$ 坐标以及边长。
        -   对于圆形障碍物，提示输入中心 ($cx$, $cy$) 的 $x$ 和 $y$ 坐标以及半径。
        -   确保用户输入经过验证，以防止障碍物被放置在域外。
    -   设置雷诺数 $Re = 50$ 以模拟中等流动条件。使用格子速度 $u_{LB} = 0.04$ 作为特征速度。
-   函数和模拟循环：
    -   使用D2Q9模型实现LBM，包括以下步骤：
        -   碰撞步骤：使用BGK近似作为碰撞算子：
          $$f_{\text{out}} = f_{\text{in}} - \omega \cdot (f_{\text{in}} - f_{\text{eq}})$$
          其中 $\omega$ 是松弛参数，$f_{\text{eq}}$ 是平衡分布函数。
        -   流动步骤：根据粒子速度将粒子移动到相邻的格子节点。
        -   边界条件：在障碍物处使用反弹规则应用无滑移边界条件。指定入口和出口条件以维持流动。
    -   运行模拟4000个时间步，迭代更新粒子分布函数。
-   宏观变量：
    -   计算每个格子节点的宏观变量，如密度 $\rho$、速度 ($\mathbf{u}$) 和压力。
-   预期输出：
    -   使用Matplotlib可视化结果：
        -   绘制速度大小和压力场。
        -   创建更密集的流线图以描绘流动方向轮廓。
        -   绘制每个时间步的速度轮廓以创建流动动画。

确保脚本文档齐全且模块化，具有清晰的函数定义和解释每个步骤的注释。

## 3 代码清单

由 GPT-4o 生成的最终代码版本见代码清单 1。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import cm
import pandas as pd

#### Function to get obstacle parameters from the user
def get_obstacle_parameters():
    obstacle_type = input("Enter the type of obstacle (square/circle): ").strip().lower()
    if obstacle_type == "square":
        return get_square_parameters()
    elif obstacle_type == "circle":
        return get_circle_parameters()
    else:
        raise ValueError("Invalid obstacle type. Please enter 'square' or 'circle'.")

#### Function to get parameters for a square obstacle from the user
def get_square_parameters():
    while True:
        try:
            cx = int(input("Enter the x-coordinate of the square center (cx): "))
            cy = int(input("Enter the y-coordinate of the square center (cy): "))
            side = int(input("Enter the side length of the square: "))
            # Ensure the square is within the simulation domain
            if cx - side // 2 < 0 or cx + side // 2 >= nx or cy - side // 2 < 0 or cy + side // 2 >= ny:
                raise ValueError("Square parameters are outside the region or not feasible.")
            return "square", cx, cy, side
        except ValueError as e:
            print(e)

#### Function to get parameters for a circular obstacle from the user
def get_circle_parameters():
    while True:
        try:
            cx = int(input("Enter the x-coordinate of the circle center (cx): "))
            cy = int(input("Enter the y-coordinate of the circle center (cy): "))
            r = int(input("Enter the radius of the circle (r): "))
            # Ensure the circle is within the simulation domain
            if cx - r < 0 or cx + r >= nx or cy - r < 0 or cy + r >= ny:
                raise ValueError("Circle parameters are outside the region or not feasible.")
            return "circle", cx, cy, r
        except ValueError as e:
            print(e)

#### Flow definition
maxIter = 4000  # Total number of time iterations.
nx, ny = 400, 100  # Number of lattice nodes in the x and y directions.
ly = ny - 1  # Height of the domain in lattice units.
Re = 50.0  # Reynolds number.
uLB = 0.04  # Velocity in lattice units.

#### Get obstacle parameters from the user
obstacle_type, cx, cy, size = get_obstacle_parameters()
#### Calculate viscosity in lattice units based on Reynolds number and characteristic length (size)
nulb = uLB * size / Re
#### Calculate relaxation parameter for the Lattice Boltzmann method
omega = 1. / (3. * nulb + 0.5)

#### Lattice Constants
#### Define the discrete velocity set for D2Q9 model (9 velocities)
v = np.array([[1, 1], [1, 0], [1, -1], [0, 1], [0, 0], [0, -1], [-1, 1], [-1, 0], [-1, -1]])
#### Define the weights for each velocity direction
t = np.array([1./36., 1./9., 1./36., 1./9., 4./9., 1./9., 1./36., 1./9., 1./36.])

#### Define columns for streaming step (used for shifting the distribution functions)
col1 = np.array([0, 1, 2])
col2 = np.array([3, 4, 5])
col3 = np.array([6, 7, 8])

#### Function Definitions
#### Function to compute macroscopic variables (density and velocity) from distribution functions
def macroscopic(fin):
    """
    Compute macroscopic variables (density rho and velocity u) from the distribution functions (fin).
    Args:
        fin (ndarray): Distribution functions.
    Returns:
        rho (ndarray): Density field.
        u (ndarray): Velocity field.
    """
    # Compute density as the sum of distribution functions
    rho = np.sum(fin, axis=0)
    # Initialize velocity array with zeros
    u = np.zeros((2, nx, ny))
    # Compute velocity as the weighted sum of distribution functions
    for i in range(9):
        u[0, :, :] += v[i, 0] * fin[i, :, :]
        u[1, :, :] += v[i, 1] * fin[i, :, :]
    # Normalize velocity by density
    u = u / rho
    return rho, u

#### Function to compute the equilibrium distribution function
def equilibrium(rho, u):
    """
    Compute the equilibrium distribution function based on density and velocity.
    Args:
        rho (ndarray): Density field.
        u (ndarray): Velocity field.
    Returns:
        feq (ndarray): Equilibrium distribution functions.
    """
    # Compute the square of the velocity magnitude
    usqr = 3. / 2. * (u[0]**2 + u[1]**2)
    # Initialize equilibrium distribution function array
    feq = np.zeros((9, nx, ny))
    # Compute equilibrium distribution function for each velocity direction
    for i in range(9):
        cu = 3. * (v[i, 0] * u[0, :, :] + v[i, 1] * u[1, :, :])
        feq[i, :, :] = rho * t[i] * (1. + cu + 0.5 * cu**2 - usqr)
    return feq

#### Setup: obstacle and velocity inlet with perturbation
#### Function to create a mask for a square obstacle
def obstacle_fun_square(x, y):
    return np.logical_and(np.abs(x - cx) <= size // 2, np.abs(y - cy) <= size // 2)

#### Function to create a mask for a circular obstacle
def obstacle_fun_circle(x, y):
    return (x - cx)**2 + (y - cy)**2 <= size**2

#### Create the obstacle mask based on user input
if obstacle_type == "square":
    obstacle = np.fromfunction(obstacle_fun_square, (nx, ny))
else:
    obstacle = np.fromfunction(obstacle_fun_circle, (nx, ny))

#### Function to initialize the velocity field with a slight perturbation
def inivel(d, x, y):
    """
    Initialize the velocity field with a slight perturbation to trigger instabilities.
    Args:
        d (int): Dimension index (0 for x-direction, 1 for y-direction).
        x (ndarray): x-coordinates of the grid points.
        y (ndarray): y-coordinates of the grid points.
    Returns:
        velocity (ndarray): Initial velocity field.
    """
    return (1. - d) * uLB * (1. + 1.e-4 * np.sin(y / ly * 2. * np.pi))

#### Initialize the velocity field with the perturbation
vel = np.fromfunction(inivel, (2, nx, ny))

#### Initialize the distribution functions at equilibrium with the initial velocity
fin = equilibrium(1., vel)

#### Main time loop
for time in range(maxIter):
    # Right wall: outflow condition (copy the values from the second last column to the last column)
    fin[col3, -1, :] = fin[col3, -2, :]

    # Compute macroscopic variables (density and velocity)
    rho, u = macroscopic(fin)

    # Left wall: inflow condition (impose velocity and compute density)
    u[:, 0, :] = vel[:, 0, :]
    rho[0, :] = 1. / (1. - u[0, 0, :]) * (np.sum(fin[col2, 0, :], axis=0) + 2. * np.sum(fin[col3, 0, :], axis=0))

    # Compute equilibrium distribution function based on updated macroscopic variables
    feq = equilibrium(rho, u)
    fin[[0, 1, 2], 0, :] = feq[[0, 1, 2], 0, :] + fin[[8, 7, 6], 0, :] - feq[[8, 7, 6], 0, :]

    # Collision step: relaxation towards equilibrium
    fout = fin - omega * (fin - feq)

    # Bounce-back condition for obstacle: reflect distribution functions
    for i in range(9):
        fout[i, obstacle] = fin[8 - i, obstacle]

    # Streaming step: propagate the distribution functions to neighboring nodes
    for i in range(9):
        fin[i, :, :] = np.roll(np.roll(fout[i, :, :], v[i, 0], axis=0), v[i, 1], axis=1)

    # Visualization every 100 iterations
    if time % 100 == 0:
        plt.clf()
        # Plot velocity magnitude
        plt.imshow(np.sqrt(u[0]**2 + u[1]**2).transpose(), cmap=cm.Reds)
        plt.colorbar()
        plt.title(f'Velocity magnitude at time step {time}')
        plt.pause(0.1)

#### Post-Processing
#### Compute final macroscopic variables (density and velocity) from distribution functions
rho, u = macroscopic(fin)

#### Set velocity to zero inside the obstacle (no flow inside the obstacle)
u[0, obstacle] = 0
u[1, obstacle] = 0

#### Pressure field calculation (assuming ideal gas law: p = rho * RT, with RT = 1)
pressure = rho
pressure[obstacle] = np.nan  # Mask the pressure inside the obstacle

#### Plotting
#### Compute velocity magnitude field
velocity_magnitude = np.sqrt(u[0]**2 + u[1]**2)
velocity_magnitude[obstacle] = np.nan  # Mask the velocity magnitude inside the obstacle

plt.figure(figsize=(12, 6))
plt.subplot(121)
#### Plot velocity magnitude
plt.imshow(velocity_magnitude.transpose(), cmap=cm.viridis)
cbar = plt.colorbar(location='bottom')
cbar.ax.tick_params(labelsize=13)
plt.title('Velocity Magnitude(m/s)', size='16')
plt.xticks(fontsize=13)
plt.yticks(fontsize=13)

plt.subplot(122)
#### Plot pressure field
plt.imshow(pressure.transpose(), cmap=cm.viridis)
```

## 4 验证测试

验证对于确保计算模拟的准确性和可靠性至关重要。它涉及将模拟结果与解析解或实验数据进行比较，以确认模型行为符合预期。

为了验证从Python代码获得的结果，我们使用ANSYS Fluent进行了类似的模拟。ANSYS模拟设置包括定义相同的计算域和障碍物尺寸，施加适当的边界条件，并按照Python LBM代码中的方式运行模拟。

流体流动使用纳维-斯托克斯方程建模，并通过有限体积法求解。计算域使用结构化网格进行离散化，网格单元按规则模式排列。为了准确捕捉障碍物周围的边界层效应，同时保持通道内部网格分辨率较粗，从而在效率与精度之间取得平衡，采用了较高的网格密度。

模拟中实现的单元尺寸为 $h = 2.0616 \times 10^{-5}$mm。与本文中的LBM对应部分类似，采用了恒定时间步长方法，固定时间步长为 $\Delta t = 0.04$ s。

边界条件包括带有轻微扰动的均匀入口流、出口处的出口条件，以及障碍物表面上的无滑移条件，以模拟流体与固体边界之间的相互作用。

ANSYS Fluent的结果提供了一个基准，用于比较和验证从AI生成的Python代码获得的结果。模拟结果，包括速度场和压力场，在第4.1节中与基于Python的格子玻尔兹曼方法模拟进行了比较。

### 4.1 比较

为了验证结果，我们比较了Python代码和ANSYS模拟的速度、流线和压力分布（图4和图5），以及几何体中线（$ny = 50$ mm）处的数据（图6）。为此，从Python代码和ANSYS模拟中提取了速度数据。图6a和图6b中 $x$-速度和 $y$-速度分布的比较表明，本代码与使用商业求解器获得的结果高度一致。

从Python代码和ANSYS Fluent模拟获得的分布显示出高度的一致性。流线模式和速度大小图显示了障碍物周围相似的流动特性。具体而言：

- **流线图**：两个模拟框架的结果（图4a和图4c）都显示了障碍物后方预期的涡脱落现象，表明流动分离和回流区域被准确捕捉。
- **速度云图**：本模拟结果与商业求解器在速度分布和最大值方面一致（图4a和图4c）。
- **速度分量分布**：几何体中线处的 $x$-速度和 $y$-速度分布（图6）在本Python代码和商业求解器之间高度一致，这进一步有力地表明了GPT-4o生成代码的正确性。

尽管存在微小差异，但两组结果之间的总体一致性表明，GPT-4o生成的代码准确地模拟了障碍物周围的流体流动。流线模式、速度大小分布和速度分布的紧密匹配表明，本文的Python代码性能与复杂的商业软件ANSYS Fluent相当。

![](img/2c3862d08f86317d19b10d042ed1853d_243_0.png)

(a) 圆形障碍物的速度（上）和流线（下）图

![](img/2c3862d08f86317d19b10d042ed1853d_243_1.png)

(b) 圆形障碍物的压力分布图

![](img/2c3862d08f86317d19b10d042ed1853d_243_2.png)

(c) 来自ANSYS Fluent模拟的速度（上）和流线（下）图

![](img/2c3862d08f86317d19b10d042ed1853d_243_3.png)

(d) 来自ANSYS Fluent模拟的圆形障碍物压力分布图

**图4** Python代码的模拟结果 **a**, **b** 与商业求解器参考解 **c**, **d** 的比较（圆形障碍物）

![](img/2c3862d08f86317d19b10d042ed1853d_244_0.png)

(a) 方形障碍物的速度（上）和流线（下）图

![](img/2c3862d08f86317d19b10d042ed1853d_244_1.png)

(b) 方形障碍物的压力分布图

**图5** 方形障碍物的Python代码模拟结果 **a**, **b**

### 4.2 雷诺数50与300时流动现象的讨论

除了上述比较之外，我们还简要分析了雷诺数为50时圆形障碍物周围的流动特性，并将其与雷诺数为300的额外结果进行比较，这揭示了有趣的流体动力学现象。这些现象可以分为三个不同的区域：

#### 4.2.1 障碍物前方的流动（上游）

- **流动减速与驻点**：当流体接近圆形障碍物时，由于障碍物的阻挡，流体开始减速。在障碍物正前方形成一个驻点，此处流速降至零。在该点，流体被分流绕过障碍物。
- **压力升高**：驻点附近流体的减速导致障碍物前方压力升高，这符合伯努利原理。流线更密集，表明压力积聚。注意，对于Re = 50，压力最大值位于距障碍物一定距离处（图4b），而对于Re = 300，则直接位于障碍物处（图7b）。

![](img/2c3862d08f86317d19b10d042ed1853d_245_0.png)

(a) *x*-速度分布

![](img/2c3862d08f86317d19b10d042ed1853d_245_1.png)

(b) *y*-速度分布

**图6** 圆形障碍物在中线（*ny* = 50 mm）处速度分布的比较：本Python模拟结果与商业求解器ANSYS的参考解

![](img/2c3862d08f86317d19b10d042ed1853d_246_0.png)

(a) 速度云图（上）和流线图（下）

![](img/2c3862d08f86317d19b10d042ed1853d_246_1.png)

(b) 压力分布云图

**图7** Re = 300时圆形障碍物的模拟结果

#### 4.2.2 流体绕过障碍物的流动（沿两侧）

- **边界层发展**：当流体绕过障碍物时，沿障碍物表面形成边界层。由于雷诺数较低，该边界层最初是层流，但随着沿两侧流动而开始增厚。
- **流动分离**：鉴于雷诺数约为50，障碍物两侧发生流动分离。当流体绕过弯曲的侧面时，无法保持附着在障碍物表面。这导致边界层在某个点（通常在障碍物的后半部分）与表面分离。
- **分离的对称性**：在Re = 50时，分离是对称的，即障碍物两侧的分离点大致发生在相同位置。

当 Re = 300 时，分离表现出轻微的不对称性，导致尾流中形成交替的涡旋。

#### 4.2.3 障碍物后方的流动（下游）

- **回流区：** 由于流动分离，障碍物后方形成一个回流区。在此区域，流体运动方向与主流相反，从而产生涡旋。当 Re = 50 时，这些涡旋——被称为*回流涡*或*涡对*——表现出高度的对称性。在此雷诺数下，回流区的长度相对较短。相比之下，当 Re = 300 时，回流区表现出交替的涡旋。流动进入周期性涡脱落状态，形成*卡门涡街*。这一现象在涡量和流线图中清晰可见，其中尾流两侧的交替涡旋十分显著。
- **涡脱落起始：** 在雷诺数约为 50 时，流动处于过渡状态，涡脱落可能开始发生；然而在当前情况下，并未出现明显的涡脱落。当 Re = 300 时，障碍物后方的尾流特征是在尾流两侧形成交替的涡旋。
- **尾流对称性：** 当 Re = 50 时，尾流是对称的，这意味着障碍物两侧的涡旋大小和强度相似。在障碍物下游一定距离处，流动恢复为层流。当 Re = 300 时，由于非稳态涡脱落，尾流本质上是不对称的。涡旋在强度和大小上交替变化，这是该雷诺数范围内涡脱落过程的特征。
- **向湍流的转变：** 流动在尾流区域表现出向湍流过渡的特征。交替的涡旋开始相互作用，其动力学过程促进了下游更复杂、非稳态流动模式的发展。

这些观察结果突显了增加雷诺数对障碍物周围流动行为的显著影响。与 Re = 50 相比，流动变得更加不稳定，具有显著的交替涡脱落和复杂的尾流动力学，表明惯性力相对于粘性力的主导地位日益增强。

## 5 讨论

本节讨论了项目的各个方面，包括错误与遗漏、完整性、可重复性以及过程中获得的经验教训。

### 5.1 错误与遗漏

在代码生成过程中，遇到了各种错误和遗漏，可分为主要问题和次要问题。

- **主要问题：**
  - 索引不匹配错误：这些错误频繁且难以识别，常导致代码无法正常执行。
  - 代码不可重复：即使使用相同的提示，每次尝试生成的代码也存在显著差异。这种不一致性使得难以获得可靠的结果。
  - 输出不完整：在多次情况下，代码运行无错误但未产生任何输出，导致空白的配置文件。
- **次要问题：**
  - 细节缺失：尽管提供了详细的提示，GPT-4o 有时仍会遗漏实现一些简单但关键的细节。

### 5.2 完整性与短期记忆能力

GPT-4o 在实现提示中指定的细节方面表现出良好的能力。然而，值得注意的是，虽然详细的提示是必要的，但过于详细的提示可能导致 GPT-4o 遗忘部分细节，从而导致实现不完整。在提示中提供细节的水平上取得平衡至关重要，以确保获得最佳结果。

### 5.3 可重复性作为可靠性的标志

遗憾的是，使用相同提示生成的代码的可重复性无法保证。在代码生成和提示制定过程中，记录了以下几点观察：

- GPT-4o 每次试验生成不同的代码，许多实例导致编译错误，如数组维度不匹配。
- 为 GPT-4o 分配一个在相关领域是专家的角色在很大程度上是有益的。此外，在处理专业主题时，向 GPT-4o 提供有用的原理和方程可以提高结果的准确性。
- 输入给 GPT-4o 的会话历史在根据需要更准确地生成进一步结果方面起着关键作用。因此，即使使用相同的表述，相同的任务也可能由于会话历史的影响而不会产生完全相同的输出。

### 5.4 获得的经验教训

在项目过程中获得了几条宝贵的经验教训：

- 提供清晰、详细和结构化的提示给 GPT-4o，对于提高生成代码的质量和准确性至关重要。
- 理解 GPT-4o 在可重复性方面的局限性，以及会话历史对生成输出的影响。
- 认识到人工干预以完善和验证结果的必要性，以确保模拟的准确性和可靠性。
- 欣赏 AI 辅助编码在生成复杂算法方面的潜力，同时也认识到需要人类专业知识来完善和验证结果。

总体而言，该项目突显了使用 GPT-4o 等 AI 工具进行 CFD 模拟的优势和局限性。经验强调了将 AI 能力与人类专业知识相结合以实现可靠和准确结果的重要性。

## 6 结论

本章展示了 GPT-4o 使用 LBM 生成用于模拟障碍物周围流体流动的功能性 Python 代码的能力。生成的代码通过与商业求解器 ANSYS Fluent 的结果进行基准模拟验证；比较表明高度一致，证实了 AI 辅助编码方法的准确性。

虽然 GPT-4o 在生成复杂 CFD 算法方面被证明是一个强大的工具，但在本工作中，人工干预对于完善、调试和验证结果至关重要。我们特别指出了与可重复性和错误处理相关的挑战，强调了需要清晰、平衡的提示和人工监督。尽存在这些挑战，但与 ANSYS Fluent 的验证表明，GPT-4o 生成的代码可以与先进的商业软件相媲美，突显了 GPT-4o 辅助编码在科学研究和工程应用中的可行性。

总体而言，虽然 GPT-4o 无法完全取代人类专业知识，但它可以显著加快编码过程，使其成为提高计算模拟效率和创新的宝贵工具。

## 参考文献

1. T. Krüger, H. Kusumaatmaja, A. Kuzmin, O. Shardt, G. Silva, and E. M. Viggen, “The Lattice Boltzmann Method: Principles and Practice,” Springer, 2017. https://doi.org/10.1007/978-3-319-44649-3.
2. S. Chen and G. D. Doolen, “Lattice Boltzmann Method for Fluid Flows,” *Annual Review of Fluid Mechanics*, vol. 30, pp. 329–364, 1998. https://doi.org/10.1146/annurev.fluid.30.1.329.
3. J. Yojina, W. Ngamsaad, N. Nuttavut, D. Triampo, Y. Lenbury, P. Kanthang, S. Sriyab, and W. Triampo, “Investigating flow patterns in a channel with complex obstacles using the lattice Boltzmann method,” *Journal of Mechanical Science and Technology*, vol. 24, no. 10, pp. 2025–2034, 2010.
4. W. Abassi, F. Aloui, S. Ben Nasrallah, and J. Legrand, “Lattice Boltzmann Method Used to Simulate an Unsteady Flow Around an Obstacle in Laminar Regime,” in *ASME/JSME/KSME 2011 Joint Fluids Engineering Conference*, Hamamatsu, Japan, July 2011.
5. P. Mocz, “latticeboltzmann-python: Lattice Boltzmann simulation in Python,” GitHub repository, 2023. [Online]. Available: https://github.com/pmocz/latticeboltzmann-python. [Online accessed: June-2024].
6. A. Majumder, V. Kariwala, S. Ansumali, and A. Rajendran, “Lattice Boltzmann method for population balance equations with simultaneous growth, nucleation, aggregation and breakage,” *Chemical Engineering Science*, vol. 69, no. 1, pp. 316–328, 2012. https://doi.org/10.1016/j.ces.2011.10.051.
7. D. Heubes, A. Bartel, and M. Ehrhardt, *An Introduction to the Lattice Boltzmann Method for Coupled Problems*, Preprint BUW-IMACM 11/28, Institute of Mathematical Modelling, Analysis and Computational Mathematics (IMACM), Bergische Universität Wuppertal, December 2011.
8. Z. Guo and C. Shu, *Lattice Boltzmann Method and its Applications in Engineering*. World Scientific Publishing Co. Pte. Ltd., 2013.

## 经验教训与建议

Bernhard Eidel, Rahul Narkhede, and Aagashram Neelakandan

**摘要** 本章将本书不同章节中总结的经验教训，提炼为针对聊天机器人GPT-4/4o在计算材料与力学领域进行Python编程任务的提示工程建议。此外，还提供了关于代码验证的详细建议。

### 1 在编码任务中负责任地使用GPT-4

要负责任地使用聊天机器人作为编程助手，必须具备其应用领域的专业知识。这指的是通过微分方程对自然界和科学问题进行建模的领域，以及用于求解这些方程的数值方法。同样，这也涉及专业编程领域。

因此，在构建提示之前，必须具备这些专业知识——并且这些知识无疑将极大地帮助构建提示。在严格的代码测试中，包括验证测试和确认测试，同样需要这些专业知识。在本书中，我们仅限于验证，简而言之，就是通过与已知解的比较来评估代码及其对计算模型求解的准确性。确认则是通过与实验数据的比较来评估计算模拟的准确性。

虽然GPT-4在生成复杂算法方面被证明是一个强大的工具，但在本书的所有章节中，人工干预始终是必要的。

B. Eidel (✉) · R. Narkhede · A. Neelakandan
M5, IMFD, TUBAF, Freiberg, Germany
e-mail: bernhard.eidel@imfd.tu-freiberg.de

R. Narkhede
e-mail: rahul-vishnu.narkhede@student.tu-freiberg.de

A. Neelakandan
e-mail: aagashram.neelakandan@student.tu-freiberg.de

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2025
B. Eidel (ed.), *GPT for Python-Coding in Computational Materials Science and Mechanics*, Studies in Computational Intelligence 1198,
https://doi.org/10.1007/978-3-031-85470-5_11

### 2 提示工程的实用建议

在使用GPT-4为计算问题（特别是在计算材料科学、固体力学、波传播和流体力学领域）生成Python代码的过程中，我们提炼出了几个关键的经验教训和策略，这些可以增强AI交互的有效性。以下是经过验证的、能够从GPT-4获得高质量响应的详细提示工程建议。我们包含了关于大语言模型及其在聊天机器人中表现的一般特性的链接。

在书籍的语境下，与GPT-4的交互仅限于一个或几个精心构建的提示，因此必须仔细设计每个提示，以确保其能引导生成高质量的代码。多个迭代提示或反馈循环通常不切实际，因此重点应放在从一开始就优化每个提示，使其尽可能有效。

1.  **角色分配：生成上下文**
    一种有效的技术是策略性地使用*角色分配*，即赋予GPT-4特定的角色或上下文。通过分配一个具有特定领域知识（例如，在晶粒生长方面具有专业知识的计算材料科学专家）的角色，生成的解决方案将更符合用户期望。这有助于GPT-4恰当地构建其答案，增加一层专业性。这种方法提供了上下文，确保输出在解决方案和解释方面都具有相关性。*角色分配*还可用于定制聊天机器人生成的响应，使其遵循特定格式并考虑某些通用指令。

2.  **明确你的需求：指定语言、输出格式或技术**
    提示的清晰度决定了响应的清晰度。必须指定编程语言、要使用的方法或库以及期望的输出格式。以下列出了一些确保提示清晰度的措施：
    -   以LaTeX格式提供方程或关系式，以确保GPT准确理解。
    -   提及输入和预期输出的数据类型，并给出示例。如果输入是图像或任何其他形式的数据，请提及文件格式，例如'.jpg'或'.tif'。
    -   清晰提及矩阵和向量的预期维度。
    -   如果一个术语可能被GPT以不同方式解释，请在提示中简要指定其期望含义。
    这确保了解决方案精确地针对问题的要求，避免了不相关的方法。

3.  **迭代优化过程**
    根据我们在几乎所有主题章节中的经验，提示的第一次迭代很少是最终版本并产生最佳的代码输出。对于需要将问题分解为多个步骤的复杂问题，建议在新聊天中开始新的迭代。
    也可以使用GPT-4，利用上一次迭代的解决方案或简要解释期望的输出来创建一个提示。这可以作为后续提示优化的良好起点。
    通过在最终提交前优化提示，输出将更加完整，从而减少进一步迭代的需要。

### 4. 问题分解

在处理复杂任务时，将问题分解为更小、更易管理的部分是有益的。与其一次性请求完整的解决方案，分解任务可以提高清晰度和输出质量。理想情况下，问题应分解为合理且合乎逻辑的部分，例如，在机器学习中，问题可以拆分为工作流程的步骤，即模型输入、模型创建、训练和测试。也可以通过添加“让我们一步一步思考”这行文字来提示GPT-4以逐步方式处理复杂问题，从而调用提示工程的*思维链*技术。如果提示-响应聊天变得过长，建议通过简单地将先前的响应或陈述添加到当前提示中，来提供直接引用。这样，就可以克服有限记忆带来的问题。
这种循序渐进的方法构建了交互结构，引导GPT-4有条不紊地处理复杂问题。

### 5. 嵌入式解释与评论：单个提示中的思维链

为了增强生成代码的清晰度，指示GPT-4在代码中包含解释和评论。这模拟了*思维链*技术，确保AI在提供解决方案的同时也提供推理过程。
通过在代码中嵌入解释，模型既生成了解决方案，也为读者提供了类似教程的指南。

### 6. 调用自我反思：质疑正确性

在处理复杂主题或新领域时，一个关于理论信息非常少的提示可能会导致GPT-4误解提示所涉及的知识领域。解决这个问题的一种方法是就感兴趣的主题提出后续问题，以充分理解GPT-4的立场。另一种方法是包含自我反思评论或批判性问题，让GPT-4质疑所提供的信息是否正确，作为一种自我反思的形式。这通常可以提高从文件中检索数据的质量，但也可以应用于一般性提示[3]。
通过结合批判与自我反思，可以提高从外部文件检索文本的准确性，并减少对一般性提示响应中的幻觉。

### 7. 解决提示工程中的幻觉问题

幻觉，即语言模型生成的事实不正确或虚构的内容，对AI的可靠使用构成了重大挑战，尤其是在准确性至关重要的科学领域[2]。幻觉源于模型的训练数据、数据源和推理方法，当模型基于记忆或低置信度数据产生输出时，就会导致错误。虽然最终用户控制有限

尽管数据和训练相关的幻觉问题存在，但通过采用优先考虑与用户提示忠实度的策略，可以最大限度地减少推理层面的错误。
例如，*忠实度增强解码*技术会调整模型的概率权重，以优先考虑用户提供的上下文和指令对齐，从而通过关注最相关的词元来有效减少幻觉输出[1]。此外，具有清晰精确上下文的详细提示可以减少歧义，帮助模型生成更可能紧密遵循输入并减少错误的响应。当输入提示足够详细、具体和清晰时，幻觉的可能性会降低，从而提高响应准确性。
因此，对于高风险的科学应用，详细、结构良好的提示至关重要。这包括迭代优化、提示调整，以及在需要时采用结构化查询模式（如链接命令）来指导GPT-4生成完全可运行的响应。

### 3 代码验证测试，内置与独立

代码验证测试是不可或缺的。我们可以区分我们已经要求聊天机器人执行的、内置在提示中的测试行动，以及我们自行设计和规划的测试。

1.  **纳入测试与验证：请求边缘情况处理**
    鉴于验证的重要性，提示GPT-4包含测试用例，特别是针对边缘条件。这促进了稳健的代码生成，这在计算力学中至关重要。
2.  **检查问题初始化**
    许多问题需要在某个域上初始化变量或初始化模型的参数。如果初始化不正确，即使解决方案本身正确，也可能导致错误的结果。因此，在继续验证GPT-4提供的其余解决方案之前，应检查问题的初始化。
3.  **验证边界条件**
    尽管有明确的指示，GPT-4仍可能忽略问题的某些边界条件。可以对这些边界处的变量值进行简单检查，以确保它们是否被正确包含在问题中。
4.  **确保数据输入正确**
    对于需要将外部数据源导入模型的问题，应确保数据的正确处理。例如，在图像分割中，如果掩码分配不正确，那么模型将无法产生正确的分割结果。
5.  **数值实现的数学准确性**
    用于求解微分方程的数值方法在实现时可能存在微小的不准确性，这可能导致与预期输出产生重大偏差。例如，在求和 $\sum_{i \neq j}^{N} (\eta_{i}^{n})^2$ 中，生成的代码可能未能确保 $i \neq j$，从而导致错误的求和。应检查此类数值实现的细节。
6.  **在特定设置下与解析解进行比较**
    一些复杂问题可以简化为存在解析解的形式。在提示中提供此信息有助于GPT-4生成相应的解析方程，然后可以对其进行编码以验证结果。然而，如果生成的结果不令人满意或不正确，以方程形式提供明确的解析形式也是可行的。
7.  **与（商业）软件系统进行比较**
    当针对商业软件验证代码时，有几个步骤和考虑因素以确保比较有意义且稳健；(i) 明确定义范围和目标（选择一个可以在生成的代码和商业软件中等效建模的问题；选择比较指标；倾向于相对简单的基准问题），(ii) 确保模型一致性（几何形状、材料属性、边界条件、载荷、网格等），(iii) 匹配求解器设置（例如，对于有限元：单元公式、数值积分、求解器算法、容差），(iv) 谨慎处理非线性。
    对观察到的差异应谨慎解释。差异可能源于隐藏的原因。例如，商业软件通常使用高度优化且专有的算法，这些算法可能在细微之处有所不同。此外，浮点运算中的微小差异可能在迭代计算中累积。此外，我们建议谨慎地将商业软件视为“黄金标准”；其结果并非固有地绝对正确。

### 4 当前局限性——GPT-4在何处、为何以及如何失败，以及如何克服

1.  **长而复杂的编码任务**
    尽管GPT-4拥有128000个上下文长度的大型上下文窗口[4]，但对于长任务来说这仍然不够。有多种方法可以缓解这个问题。其中一些是，
    - 明确告知GPT-4提示很长，并等待完整代码。
    - 将代码分段分解（而不是按最大词元数分割），这将帮助GPT-4更好地理解上下文，而不是在随机点停止。
    - 使用自我反思和思维链可以提高响应质量。
2.  **任务跳过**
    当构建具有多个相互引用任务的高度复杂提示时，例如“任务1。任务2。任务3引用任务2。任务4现在引用任务3...”，GPT-4可能会忘记某些任务，导致它们被完全忽略。在任务跳过明显的情况下，总是建议以更清晰、更直接的方式重构提示。
3.  **坚持使用旧版本库**
    对于最近已更新到新版本的Python库，GPT-4可能提供基于旧版本语法和用法的代码。这有时可能导致与其他库不兼容。为了解决这个问题，可以添加一个包含来自原始文档的库方法当前用法的提示，以更新GPT-4生成的代码。
4.  **‘Strawberry’中的‘r’**
    GPT-4词元化问题的一个著名例子是询问“单词‘Strawberry’中有多少个‘r’？”。尽管明显答案是3，但GPT-4经常给出不同的答案，这是词元化过程的结果。GPT-4通常基于注意力读取词元，这意味着当它处理问题时，关于该单词的信息可能出现在预测之前或之后，而最后一个词元的权重可能不会影响结果。通过再次提示相同的问题或质疑答案的正确性进行自我反思，可能会解决这个问题。另一种可能的方法是在提示中添加指令“使用代码计算”。这允许GPT-4通过生成一个验证并提供正确响应的程序来计算答案。然而，在本书出版前的最新版本中，此问题已得到修补。

## 参考文献

1.  Huang, L., Yu, W., Ma, W., Zhong, W., Feng, Z., Wang, H., Chen, Q., Peng, W., Feng, X., Qin, B. & Liu, T. A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions. *ACM Trans. Inf. Syst.*. (2024, 11)
2.  Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., Ishii, E., Bang, Y., Madotto, A. & Fung, P. Survey of hallucination in natural language generation. *ACM Computing Surveys*. **55**, 1–38 (2023)
3.  Asai, A., Wu, Z., Wang, Y., Sil, A. & Hajishirzi, H. Self-rag: Learning to retrieve, generate, and critique through self-reflection. *ArXiv Preprint ArXiv:2310.11511*. (2023)
4.  OpenAI, “OpenAI Platform - Models Documentation,” 2024. [Online]. Available: https://platform.openai.com/docs/models/. [Accessed: 26- Sep- 2024].

## 索引

**A**
- 吸收边界条件, 184
- 缩写词, xi
- Allen-Cahn方程, 56
- ANSYS Fluent, 243

**B**
- 基, 3
- 伯努利原理, 245
- Bhatnagar-Gross-Krook (BGK) 近似, 229, 230
- 体心立方 (BCC), 5, 24
- 反弹规则, 231
- 边界条件 (BCs), 183
- 边界层, 247
- 布拉维点阵, 3
- 柏氏矢量, 4, 6, 22

**C**
- 元胞自动机 (CA), 84
- 电荷密度, 203
- 贡献者, ix
- 卷积神经网络, 128
- Courant-Friedrichs-Lewy (CFL) 条件, 185
- 晶体, 3, 5
- 晶格, 5
- 电流密度, 203

**D**
- D2Q9模型, 228, 229
- 数据增强, 130
- 数据划分, 129
- 深度学习, 127
- DenseNet-121, 128
- 电介质, 210
- 狄利克雷边界条件, 184
- 位错, 4, 17
- 位错线, 4

**E**
- 刃型位错, 4
- 边缘位移, 17
- 电场, 203
- 电通量密度, 203
- 电磁能量, 221
- 能量守恒, 50, 220
- 集成, 130
- 平衡分布, 229
- 误差函数 (erf), 117
- 激发函数, 183

**F**
- 面心立方 (FCC), 5, 24
- 菲克第二定律 (FSL), 85
- 有限差分法, 56
- 时域有限差分法 (FDTD), 182, 210
- 有限体积法, 242
- 流动分离, 243
- Fluent, 242
- FTCS格式, 109

**G**
- 高斯函数, 183
- 高斯正弦脉冲, 209

© 编者（如适用）和作者，根据Springer Nature Switzerland AG 2025的独家许可
B. Eidel (编), *GPT在计算材料科学与力学中的Python编程*, 计算智能研究 1198, https://doi.org/10.1007/978-3-031-85470-5

### H

- 泛化性，127
- 图形处理单元（GPU），130
- 无滑移边界条件，231
- 幻觉，77，119，120
- 热传导，109
- 六方最密堆积（HCP），5，24
- 高温腐蚀，85
- 人类专业知识，250
- 超参数，127

### I

- ImageNet，128
- 初边值问题（IBVP），183
- 初始条件（ICs），183
- 入口和出口边界条件，231
- 集成开发环境（IDE），223

### L

- 层流，247
- 大语言模型（LLMs），23，26，119，181
- 格子玻尔兹曼方法（LBM），228
- 晶格常数，4，8
- 格子网格，232
- 晶格参数，4
- LBM碰撞，230
- LBM网格，229
- LBM迁移，230
- 学习率，127，142
- Lennard-Jones势，34

### M

- 磁场，203
- 磁通量密度，203
- 麦克斯韦-玻尔兹曼分布，36
- 麦克斯韦方程组，203
- 均方误差（MSE），118
- 网格密度，242
- MicroNet，146
- 微观结构，142
- Mur边界条件，184

### N

- 原生取向，16
- 纳维-斯托克斯方程，242
- 非布拉维格子，3

### O

- 优化，130
- 过拟合，130
- OVITO，16，23

### P

- 参数，127
- 偏微分方程（PDE），182
- 完美匹配层（PML），206，208
- 周期性，9
- 磁导率，204
- 介电常数，204，210
- 点蚀，85
- 泊松比，7
- 完美晶体，17
- PyTorch，130

### R

- 反应动力学（RK），86
- 回流，248
- 反射边界条件，184
- 反射，210
- 折射，210
- ReLU，142
- 可重复性，26，249
- ResNet50，128，146
- 旋转矩阵，27

### S

- 扫描电子显微镜（SEM），125，142
- 散射，210
- 螺型位错，4
- 螺旋位移，18
- 分割，145
- 短期记忆容量，30
- 短期记忆，25
- 单晶，16
- 正弦函数，183
- 驻点，245
- 统计系综，36
- 结构生成，15
- 高温合金，146

### T

- 测试，129
- 训练，129
- 训练数据，127
- 迁移学习，128，142，146
- 横电波，205
- 横磁波，205

### U

- UNet，146
- UNet++，146
- 单胞，8

### V

- 验证，127，129
- 范德华力，34
- 速度Verlet积分，36
- Voronoi镶嵌，57，58，63，71
- 涡，248
- 涡量，248

### W

- 波动方程，182
- 权重，127