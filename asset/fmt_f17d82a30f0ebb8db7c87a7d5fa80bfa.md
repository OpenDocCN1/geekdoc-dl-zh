
# 数学推导

$$
\begin{aligned}
\text{设 }w'_k &= w_k - \xi \nabla_w \mathcal{L}_\text{train}(w_k, \alpha_{k-1}) & \\
J_\alpha &= \mathcal{L}_\text{val}(w_k - \xi \nabla_w \mathcal{L}_\text{train}(w_k, \alpha_{k-1}), \alpha_{k-1}) = \mathcal{L}_\text{val}(w'_k, \alpha_{k-1}) & \\
\nabla_\alpha J_\alpha &= \nabla_{\alpha_{k-1}} \mathcal{L}_\text{val}(w'_k, \alpha_{k-1}) \nabla_\alpha \alpha_{k-1} + \nabla_{w'_k} \mathcal{L}_\text{val}(w'_k, \alpha_{k-1})\nabla_\alpha w'_k & \\
& \text{；多变量链式法则}\\
&= \nabla_{\alpha_{k-1}} \mathcal{L}_\text{val}(w'_k, \alpha_{k-1}) + \nabla_{w'_k} \mathcal{L}_\text{val}(w'_k, \alpha_{k-1}) \big( - \xi \color{red}{\nabla²_{\alpha, w} \mathcal{L}_\text{train}(w_k, \alpha_{k-1})} \big) & \\
&\approx \nabla_{\alpha_{k-1}} \mathcal{L}_\text{val}(w'_k, \alpha_{k-1}) - \xi \nabla_{w'_k} \mathcal{L}_\text{val}(w'_k, \alpha_{k-1}) \color{red}{\frac{\nabla_\alpha \mathcal{L}_\text{train}(w_k^+, \alpha_{k-1}) - \nabla_\alpha \mathcal{L}_\text{train}(w_k^-, \alpha_{k-1}) }{2\epsilon}} & \\
& \text{；应用数值微分近似}
\end{aligned}
$$

红色部分使用数值微分近似，其中 $w_k^+ = w_k + \epsilon \nabla_{w’_k} \mathcal{L}_\text{val}(w’_k, \alpha_{k-1})$ 和 $w_k^- = w_k - \epsilon \nabla_{w’_k} \mathcal{L}_\text{val}(w’_k, \alpha_{k-1})$。

![](img/5f93c962518c89f572619ac9356b32b9.png)

图 21. DARTS 的算法概述。（图片来源：[Liu et al 2019](https://arxiv.org/abs/1806.09055)）

作为与 DARTS 类似的另一个想法，随机 NAS（[Xie et al., 2019](https://arxiv.org/abs/1812.09926)）通过采用具体分布（CONCRETE = CONtinuous relaxations of disCRETE random variables；[Maddison et al 2017](https://arxiv.org/abs/1611.00712)）和重新参数化技巧进行连续放松。其目标与 DARTS 相同，即使离散分布可微分，从而通过梯度下降进行优化。

DARTS 能够大大降低 GPU 计算成本。他们用单个 GPU 进行搜索 CNN 单元的实验，$N=7$，只需 1.5 天。然而，由于其对网络架构的连续表示，它存在高 GPU 内存消耗的问题。为了将模型适应单个 GPU 的内存，他们选择了一个较小的 $N$。

为了限制 GPU 内存消耗，**ProxylessNAS**（[Cai et al., 2019](https://arxiv.org/abs/1812.00332)）将 NAS 视为 DAG 中的路径级修剪过程，并将架构参数二值化，以强制在两个节点之间一次只激活一条路径。然后通过对几个二值化架构进行采样并使用*BinaryConnect*（[Courbariaux et al., 2015](https://arxiv.org/abs/1511.00363)）来更新相应的概率，学习边缘被屏蔽或不被屏蔽的概率。ProxylessNAS 展示了 NAS 与模型压缩之间的强连接。通过使用路径级压缩，它能够将内存消耗节省一个数量级。

让我们继续讨论图表示。在 DAG 邻接矩阵$G$中，$G_{ij}$表示节点$i$和$j$之间的边，其值可以从候选原始操作集合$\vert \mathcal{O} \vert$中选择，$\mathcal{O} = \{ o_1, \dots \}$。One-Shot 模型、DARTS 和 ProxylessNAS 都将每条边视为操作混合体$m_\mathcal{O}$，但具有不同的调整。

在 One-Shot 中，$m_\mathcal{O}(x)$是所有操作的总和。在 DARTS 中，它是加权和，其中权重是长度为$\vert \mathcal{O} \vert$的实值架构权重向量$\alpha$上的 softmax。ProxylessNAS 将$\alpha$的 softmax 概率转换为二进制门，并使用二进制门一次只保留一个操作处于活动状态。

$$
\begin{aligned}
m^\text{one-shot}_\mathcal{O}(x) &= \sum_{i=1}^{\vert \mathcal{O} \vert} o_i(x) \\
m^\text{DARTS}_\mathcal{O}(x) &= \sum_{i=1}^{\vert \mathcal{O} \vert} p_i o_i(x) = \sum_{i=1}^{\vert \mathcal{O} \vert} \frac{\exp(\alpha_i)}{\sum_j \exp(\alpha_j)} o_i(x) \\
m^\text{binary}_\mathcal{O}(x) &= \sum_{i=1}^{\vert \mathcal{O} \vert} g_i o_i(x) = \begin{cases} o_1(x) & \text{with probability }p_1, \\ \dots &\\ o_{\vert \mathcal{O} \vert}(x) & \text{with probability }p_{\vert \mathcal{O} \vert} \end{cases} \\
\text{ where } g &= \text{binarize}(p_1, \dots, p_N) = \begin{cases} [1, 0, \dots, 0] & \text{with probability }p_1, \\ \dots & \\ [0, 0, \dots, 1] & \text{with probability }p_N. \\ \end{cases}
\end{aligned}
$$

![](img/f7b2de1bd5c2b3fc14ab6dfd4e6515d0.png)

图 22。ProxylessNAS 有两个交替运行的训练步骤。（图片来源：[Cai et al., 2019](https://arxiv.org/abs/1812.00332)）

ProxylessNAS 交替运行两个训练步骤：

1. 在训练权重参数$w$时，冻结架构参数$\alpha$并根据上述$m^\text{binary}_\mathcal{O}(x)$随机采样二进制门$g$。权重参数可以使用标准梯度下降进行更新。

2. 在训练架构参数$\alpha$时，冻结$w$，重置二进制门，然后在验证集上更新$\alpha$。遵循*BinaryConnect*的思想，可以使用$\partial \mathcal{L} / \partial g_i$来近似估计架构参数的梯度，替代$\partial \mathcal{L} / \partial p_i$：

$$
\begin{aligned}
\frac{\partial \mathcal{L}}{\partial \alpha_i} &= \sum_{j=1}^{\vert \mathcal{O} \vert} \frac{\partial \mathcal{L}}{\partial p_j} \frac{\partial p_j}{\partial \alpha_i} \approx \sum_{j=1}^{\vert \mathcal{O} \vert} \frac{\partial \mathcal{L}}{\partial g_j} \frac{\partial p_j}{\partial \alpha_i} = \sum_{j=1}^{\vert \mathcal{O} \vert} \frac{\partial \mathcal{L}}{\partial g_j} \frac{\partial \frac{e^{\alpha_j}}{\sum_k e^{\alpha_k}}}{\partial \alpha_i} \\
&= \sum_{j=1}^{\vert \mathcal{O} \vert} \frac{\partial \mathcal{L}}{\partial g_j} \frac{\sum_k e^{\alpha_k} (\mathbf{1}_{i=j} e^{\alpha_j}) - e^{\alpha_j} e^{\alpha_i} }{(\sum_k e^{\alpha_k})²} = \sum_{j=1}^{\vert \mathcal{O} \vert} \frac{\partial \mathcal{L}}{\partial g_j} p_j (\mathbf{1}_{i=j} -p_i)
\end{aligned}
$$

除了 BinaryConnect，还可以使用 REINFORCE 来进行参数更新，目标是最大化奖励，而不涉及 RNN 元控制器。

计算$\partial \mathcal{L} / \partial g_i$需要计算并存储$o_i(x)$，这需要$\vert \mathcal{O} \vert$倍的 GPU 内存。为了解决这个问题，他们将从$N$个选择路径中选择一个路径的任务分解为多个二进制选择任务（直觉：“如果一条路径是最佳选择，那么它应该比任何其他路径更好”）。在每次更新步骤中，只有两条路径被采样，而其他路径被屏蔽。这两条选定的路径根据上述方程进行更新，然后适当缩放，以使其他路径权重保持不变。经过这个过程，被采样的路径中的一条被增强（路径权重增加），另一条被削弱（路径权重减少），而所有其他路径保持不变。

除了准确性，ProxylessNAS 还将*延迟*视为优化的重要指标，因为不同设备可能对推理时间延迟有非常不同的要求（例如 GPU、CPU、移动设备）。为了使延迟可微分，他们将延迟建模为网络维度的连续函数。混合操作的预期延迟可以写成$\mathbb{E}[\text{latency}] = \sum_j p_j F(o_j)$，其中$F(.)$是一个延迟预测模型：

![](img/a655071e726bab3619152647bd51474d.png)

图 23. 在 ProxylessNAS 的训练中添加一个可微分的延迟损失。（图片来源：[Cai et al., 2019](https://arxiv.org/abs/1812.00332)）

# 未来展望？

到目前为止，我们已经看到了许多有趣的新想法，通过神经架构搜索自动化网络架构工程，并且许多已经取得了非常令人印象深刻的性能。然而，很难推断为什么某些架构效果好，以及我们如何开发能够跨任务通用而不是非常特定于数据集的模块。

正如[Elsken 等人（2019）](https://arxiv.org/abs/1808.05377)中所指出的：

> “……，到目前为止，它对为什么特定架构效果好提供了很少的见解，以及独立运行中导出的架构有多相似提供了很少的见解。识别共同的主题，理解为什么这些主题对高性能很重要，并研究这些主题是否能够在不同问题上泛化将是可取的。”

与此同时，纯粹专注于验证准确性的改进可能还不够（[Cai 等人，2019](https://arxiv.org/abs/1812.00332)）。像手机这样的设备通常具有有限的内存和计算能力。虽然 AI 应用正在影响我们的日常生活，但不可避免地会更*特定于设备*。

另一个有趣的调查是考虑*无标签数据集*和[自监督学习](https://lilianweng.github.io/posts/2019-11-10-self-supervised/)用于 NAS。有标签数据集的大小总是有限的，很难判断这样的数据集是否存在偏见或与真实世界数据分布有很大偏差。

[Liu 等人（2020）](https://arxiv.org/abs/2003.12056)深入探讨了“我们是否可以在没有人工标注标签的情况下找到高质量的神经架构？”的问题，并提出了一种称为*无监督神经架构搜索*（**UnNAS**）的新设置。在搜索阶段需要以无监督的方式估计架构的质量。该论文对三个无监督的[前提任务](https://lilianweng.github.io/posts/2019-11-10-self-supervised/#images-based)进行了实验：图像旋转预测、着色和解决拼图问题。

他们在一系列 UnNAS 实验中观察到：

1. 在*同一数据集*上，监督准确性和前提准确性之间存在很高的等级相关性。通常，无论数据集、搜索空间和前提任务如何，等级相关性都高于 0.8。

2. 在*跨数据集*上，监督准确性和前提准确性之间存在很高的等级相关性。

3. 更好的前提准确性会转化为更好的监督准确性。

4. UnNAS 架构的性能与监督对应物相当，尽管还没有更好。

一个假设是架构质量与图像统计数据相关。因为 CIFAR-10 和 ImageNet 都是关于自然图像的，它们是可比较的，结果是可转移的。UnNAS 有可能在搜索阶段吸收更多未标记数据，从而更好地捕捉图像统计数据。

超参数搜索是机器学习社区中长期存在的话题。NAS 自动化了架构工程。我们逐渐尝试自动化机器学习中通常需要大量人力的过程。再进一步，是否可能自动发现机器学习算法？**AutoML-Zero** ([Real 等人 2020](https://arxiv.org/abs/2003.03384)) 探讨了这个想法。使用老化进化算法，AutoML-Zero 自动搜索整个机器学习算法，只使用简单的数学运算作为构建块，形式上几乎没有限制。

它学习三个组件函数。每个函数只采用非常基本的操作。

+ `设置`: 初始化内存变量（权重）。

+ `学习`: 修改内存变量

+ `预测`: 从输入 $x$ 进行预测。

![](img/91e35e425d80cefdc533367d79b67b16.png)

图 24\. 在一个任务上的算法评估 (图片来源: [Real 等人 2020](https://arxiv.org/abs/2003.03384))

当变异父基因型时，考虑三种操作类型：

1. 在一个组件函数中的随机位置插入一个随机指令或删除一个指令;

2. 在一个组件函数中随机化所有指令;

3. 通过用随机选择替换指令的一个参数来修改指令之一（例如“交换输出地址”或“更改常量的值”）

![](img/05f4e105c9f2dd76faa6928646062b59.png)

图 25\. 在投影的二进制 CIFAR-10 上的进化进展的示例代码插图 (图片来源: [Real 等人 2020](https://arxiv.org/abs/2003.03384))

# 附录: NAS 论文摘要

| 模型名称 | 搜索空间 | 搜索算法 | 子模型评估 |

| --- | --- | --- | --- |

| [NEAT (2002)](http://nn.cs.utexas.edu/downloads/papers/stanley.ec02.pdf) | - | 进化算法 (遗传算法) | - |

| [NAS (2017)](https://arxiv.org/abs/1611.01578) | 顺序逐层操作 | 强化学习 (REINFORCE) | 从头开始训练直到收敛 |

| [MetaQNN (2017)](https://arxiv.org/abs/1611.02167) | 顺序逐层操作 | 强化学习 (Q-learning with $\epsilon$-greedy) | 训练 20 个时代 |

| [HNAS (2017)](https://arxiv.org/abs/1711.00436) | 分层结构 | 进化算法 (锦标赛选择) | 训练固定次数的迭代 |

| [NASNet (2018)](https://arxiv.org/abs/1707.07012) | 基于单元的 | 强化学习 (PPO) | 训练 20 个时代 |

| [AmoebaNet (2018)](https://arxiv.org/abs/1802.01548) | NASNet 搜索空间 | 进化算法 (带有老化正则化的锦标赛选择) | 训练 25 个时代 |

| [EAS (2018a)](https://arxiv.org/abs/1707.04873) | 网络转换 | 强化学习 (REINFORCE) | 两阶段训练 |

| [PNAS (2018)](https://arxiv.org/abs/1712.00559) | NASNet 搜索空间的简化版本 | SMBO; 逐渐搜索增加复杂性的架构 | 训练 20 个时代 |

| [ENAS (2018)](https://arxiv.org/abs/1802.03268) | 顺序和基于单元的搜索空间 | 强化学习 (REINFORCE) | 使用共享权重训练一个模型 |
