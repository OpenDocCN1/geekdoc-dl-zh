
# 保守 DPO（cDPO）和身份偏好优化（IPO）

**保守 DPO（cDPO）和身份偏好优化（IPO）** 通过假设偏好数据中的噪声来解决过拟合问题。cDPO 假设 N% 的数据被错误标记 [[20]](ch021.xhtml#ref-rafailov2024direct)，而 IPO 通过将偏好概率的优化改为软化概率而不是直接从标签优化，来改变优化方式 [[211]](ch021.xhtml#ref-azar2024general)。实际上，IPO 将偏好概率转换为非线性函数，远离 Bradley-Terry 假设，其中 `\Psi(q) = \log\left(\frac{q}{1-q}\right)`。

**带偏移的 DPO（ODPO）** "要求首选和次选响应之间的似然差异大于偏移值" [[212]](ch021.xhtml#ref-amini2024direct) – 不要平等对待每个数据对，但这可能会以更困难的标记环境为代价。

一些 DPO 的变体试图通过微小地改变损失或通过减少内存使用来提高应用效率，以改善学习信号。

# 奇偶比策略优化（ORPO）

**奇偶比策略优化（ORPO）** 直接通过向所选响应的拉力来更新策略模型，类似于指令微调损失，对所选响应施加小惩罚 [[213]](ch021.xhtml#ref-hong2024reference)。这种损失函数的改变消除了对参考模型的需求，简化了设置。ORPO 的最佳看法是受 DPO 启发，而不是 DPO 的衍生物。

# 简单偏好优化（SimPO）

**简单偏好优化（SimPO）** 对 DPO 优化进行了微小调整，通过平均对数概率而不是求和（SimPO）或添加长度归一化，以提高性能 [[214]](ch021.xhtml#ref-meng2025simpo)。

![图 19：DPO 中偏好位移的草图。](img/file17.png)

图 19：DPO 中偏好位移的草图。

DPO 的一个核心问题*明显*在于，优化过程仅驱动增加所选和拒绝响应之间的概率差距。从数值上看，模型降低了所选和拒绝响应的概率，但如图 19 所示，*拒绝响应的降低程度更大*。直观上，不清楚这如何泛化，但已有研究提出，这增加了未解决行为（即语言模型可以生成但不在训练后数据集分布中的标记）的概率 [[215]](ch021.xhtml#ref-razin2024unintentional) [[216]](ch021.xhtml#ref-ren2024learning)。简单的方法——如 `Cal-DPO` [[217]](ch021.xhtml#ref-xiao2024cal)，它调整优化过程，以及 `AlphaPO` [[218]](ch021.xhtml#ref-gupta2025alphapo)，它修改奖励形状——可以减轻这种**偏好位移**。在实践中，这种影响的精确程度尚不清楚，但指向了在线方法可能优于传统 DPO 的一个潜在原因。

最大的其他原因是，与基于在线（基于强化学习）的 RLHF 方法相比，DPO-like 方法在性能上存在较低的上限，这是因为训练信号来自先前或其他模型的完成。DPO 的在线变体通过生成新的完成并在训练时引入偏好信号来缓解这些限制。**在线 DPO** [[219]](ch021.xhtml#ref-guo2024direct) 从当前模型中采样生成，而**判别器引导的 DPO**（`D2PO`） [[220]](ch021.xhtml#ref-singhal2024d2po) 通过奖励模型重标记实时创建新的偏好数据，并且存在许多其他变体。

还有其他许多 DAA 变体，如直接纳什优化（`DNO`） [[221]](ch021.xhtml#ref-rosset2024direct) 或二分类器优化（`BCO`） [[222]](ch021.xhtml#ref-jung2024binary)，但算法的选择远不如初始模型和所使用的数据重要 [[6]](ch021.xhtml#ref-lambert2024t) [[223]](ch021.xhtml#ref-zhao2024rainbowpo) [[224]](ch021.xhtml#ref-gorbatovski2025differences)。

# 实现考虑

与策略梯度优化器相比，DAA（如 DPO）的实现方式大相径庭。DPO 损失，从原始实现中提取，大致可以总结如下 [[20]](ch021.xhtml#ref-rafailov2024direct)：

```py
pi_logratios = policy_chosen_logps - policy_rejected_logps
ref_logratios = reference_chosen_logps - reference_rejected_logps

logits = pi_logratios - ref_logratios  # also known as h_{\pi_\theta}^{y_w,y_l}

losses = -F.logsigmoid(beta * logits)

chosen_rewards = beta * (policy_chosen_logps - reference_chosen_logps).detach()
rejected_rewards = beta * (policy_rejected_logps - reference_rejected_logps).detach()
```

这可以在标准的语言模型训练堆栈中使用，因为这种信息已经在模型的正向传递过程中收集（添加一个参考模型）。

在大多数方面，这更简单，也是生活质量的提升，但同时也带来了一组不同的考虑因素。

1. **KL 距离是静态的**：在 DPO 和其他算法中，KL 距离是通过 `\beta` 参数显式设置的，该参数平衡了距离惩罚对优化的影响。这是因为 DPO 根据数据向 RLHF 目标的最优解进行梯度步骤——它精确地走向由 `\beta` 项设定的解集。另一方面，基于 RL 的优化器根据批量和最近的数据进行步骤。

2. **缓存对数概率**：DPO 的简单实现同时进行策略模型和参考模型的正向传递，以方便损失函数。尽管如此，这加倍了内存的使用，并导致 GPU 使用增加。为了避免这种情况，可以先计算参考模型在训练数据集上的对数概率，然后在计算损失和按批更新参数时引用它，从而将峰值内存使用量减少 50%。

# DAAs 与 RL：在线数据与离线数据

广义上，这个论点归结为一个问题：我们需要强化学习的内部工作原理，包括价值函数、策略梯度等，来使语言模型与 RLHF 对齐吗？这个问题，就像大多数以这种方式表述的问题一样，过于简单化。当然，这两种方法都是成熟的，但重要的是要说明它们之间的基本差异和性能差异在哪里。

多份报告得出结论，基于策略梯度和 RL 的方法优于 DPO 及其变体。这些论点采取了不同的形式，从使用不同算法但受控的数据训练模型 [[190]](ch021.xhtml#ref-ivison2024unpacking) [[225]](ch021.xhtml#ref-xu2024dpo) 或研究 RL 优化循环中在线策略数据的作用 [[226]](ch021.xhtml#ref-tajwar2024preference)。在这些所有情况下，DPO 算法都略逊一筹。

即使有这种性能差异，DAA 仍然在领先模型中广泛使用，因为其简单性。DAAs 提供了一个受控的环境，其中可以快速对训练数据和其他配置进行迭代，鉴于数据通常比算法更重要，使用 DPO 是可以接受的。

随着以 RL 为主要训练目标的推理模型的兴起，进一步的投入将回归到使用 RL 进行偏好调整，从长远来看，这将提高 RL 基础设施的鲁棒性并巩固 DAAs 和 RL 在从人类反馈中进行优化之间的差距。
