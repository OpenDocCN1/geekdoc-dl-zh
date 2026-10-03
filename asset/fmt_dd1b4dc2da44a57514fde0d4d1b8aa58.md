
```py
from typing import Optional
import torch

def masked_mean(values: torch.Tensor, mask: torch.Tensor, axis: Optional[int] = None) -> torch.Tensor:
    """Compute mean of tensor with masked values."""
    if axis is not None:
        return (values * mask).sum(axis=axis) / mask.sum(axis=axis)
    else:
        return (values * mask).sum() / mask.sum()

def masked_sum(
        values: torch.Tensor,
        mask: torch.Tensor,
        axis: Optional[int] = None,
        constant_normalizer: float = 1.0,
    ) -> torch.Tensor:
    """Compute sum of tensor with masked values. Use a constant to normalize."""
    if axis is not None:
        return (values * mask).sum(axis=axis) / constant_normalizer
    else:
        return (values * mask).sum() / constant_normalizer

ratio = torch.tensor(
    [[1., 1, 1, 1, 1, 1, 1,],
    [1, 1, 1, 1, 1, 1, 1,]], requires_grad=True)

advs = torch.tensor(
    [[2, 2, 2, 2, 2, 2, 2,],
    [2, 2, 2, 2, 2, 2, 2,]])

masks = torch.tensor(
    [[1, 1, 1, 1, 0, 0, 0,],
    [1, 1, 1, 1, 1, 1, 1,]])

max_gen_len = 7

masked_mean_result = masked_mean(ratio * advs, masks, axis=1)
masked_mean_token_level = masked_mean(ratio, masks, axis=None)
masked_sum_result = masked_sum(ratio * advs, masks, axis=1, constant_normalizer=max_gen_len)

print("masked_mean", masked_mean_result)
print("masked_sum", masked_sum_result)
print("masked_mean_token_level", masked_mean_token_level)

# masked_mean tensor([2., 2.], grad_fn=<DivBackward0>)
# masked_sum tensor([1.1429, 2.0000], grad_fn=<DivBackward0>)
# masked_mean_token_level tensor(1., grad_fn=<DivBackward0>)

masked_mean_result.mean().backward()
print("ratio.grad", ratio.grad)
ratio.grad.zero_()
# ratio.grad tensor([[0.2500, 0.2500, 0.2500, 0.2500, 0.0000, 0.0000, 0.0000],
# [0.1429, 0.1429, 0.1429, 0.1429, 0.1429, 0.1429, 0.1429]])

masked_sum_result.mean().backward()
print("ratio.grad", ratio.grad)
ratio.grad.zero_()
# ratio.grad tensor([[0.1429, 0.1429, 0.1429, 0.1429, 0.0000, 0.0000, 0.0000],
# [0.1429, 0.1429, 0.1429, 0.1429, 0.1429, 0.1429, 0.1429]])

masked_mean_token_level.mean().backward()
print("ratio.grad", ratio.grad)
# ratio.grad tensor([[0.0909, 0.0909, 0.0909, 0.0909, 0.0000, 0.0000, 0.0000],
# [0.0909, 0.0909, 0.0909, 0.0909, 0.0909, 0.0909, 0.0909]])
```

输出显示，使用策略 1（`masked_mean`），短序列的每词梯度（0.25）比长序列（0.14）大。策略 2 和 3 在序列间均等化了每词梯度。请注意，如果使用梯度累积，这些结果可能会有很大差异，其中梯度在反向步骤之前跨多个小批量求和——在这种情况下，短序列和长序列之间的平衡可能会翻转。

在实践中，最佳策略取决于具体的训练设置。在 RLHF 中，通常更倾向于具有最佳数值稳定性或损失方差最小的方法。

## 相关：MDP 与 Bandit 框架

损失聚合的选择与我们对强化学习问题框架的更深层次区别相关。**MDP（标记级）** 视图将每个标记 `a_t` 视为一个动作，状态 `s_t` 是运行的前缀。在实践中，当我们使用学习到的值函数 `V(s_t)`（例如，GAE [[179]](ch021.xhtml#ref-schulman2015high)）计算标记级优势并按标记应用 KL 惩罚时，使用的是这种框架。PPO 使用学习到的值网络是典型的例子 [[183]](ch021.xhtml#ref-schulman2017proximal)。

相比之下，**带式（序列级）** 视图将整个完成视为一个单一的动作，具有一个标量奖励 `R`。在代码中，这意味着计算序列级优势 `A_seq` 并将其广播到所有标记。RLOO 和 GRPO 风格的优点通常用于这种带式设置 [[182]](ch021.xhtml#ref-kool2019buy) [[178]](ch021.xhtml#ref-ahmadian2024back) [[188]](ch021.xhtml#ref-shao2024deepseekmath)。直接对齐方法如 DPO 和 A-LoL 也定义序列级目标，尽管它们不是策略梯度估计器 [[194]](ch021.xhtml#ref-baheti2023leftover)。

注意，许多 GRPO 实现使用带式优势 *并且* 在损失中添加一个单独的按标记 KL 项，而许多 PPO/RLOO 实现则在计算优势之前将 KL 折叠到奖励中；这两种惯例在实践中都存在。

### 异步性

政策梯度算法的默认实现被称为**按策略**执行，其中在更新模型之前，对代理（语言模型）采取的动作（生成）进行评分。政策梯度的理论推导依赖于所有动作都完全按策略进行，即模型始终与最新试验/展开的结果保持最新。在实践中，保持完全按策略执行会显著减慢训练 [[195]](ch021.xhtml#ref-noukhovitch2024asynchronous)——而且完美的同步在技术上是不可能的。因此，所有最近关于语言模型的实证结果都略偏离理论证明。在实践中发生的是设计实际工作的算法和系统。

![图 16：根据 Noukhovitch 等人 2024 年的研究，同步或异步 RL 训练的生成-更新阶段的比较](img/file14.png)

图 16：根据 Noukhovitch 等人 2024 年的研究，同步或异步强化学习训练的生成和更新阶段的比较。

常用的解决方案是在不同的 GPU 节点上不断运行推理和训练，使用软件来高效地运行两者，如图 16 底部所示。在流行的开源强化学习工具中，对于语言模型，常见的做法是使用分布式进程管理库，如 Ray，通过高效的推理引擎（例如 VLLM）在策略梯度学习循环和推理循环之间传递信息。在这些设置中，专门用于执行强化学习步骤的 GPU 被称为“学习者”，而专门用于从语言模型中采样的 GPU 被称为“演员”。在使训练更加异步时面临的主要挑战是保持训练的稳定性并维护学习信号。

![图 17：一个示例分布式强化学习系统，其中两个队列被管理以将数据传递给学习者和演员 GPU，它们都可以与分布式计算库（如 Ray）同步。Olmo 团队 2025，许可 CC-BY。](img/file15.png)

图 17：一个示例分布式强化学习系统，其中两个队列被管理以将数据传递给学习者和演员 GPU，它们都可以与分布式计算库（如 Ray）同步。Olmo 团队 2025，许可 CC-BY。

这些系统被设计和实现的前提是，几乎符合策略的数据对于稳定学习来说已经足够好。在这里，生成和更新阶段可以轻松同步，以避免训练系统任一部分的空闲计算，如图 17 中所示，即从学习者向演员传递模型权重。在需要每个答案 10K 到 100K+个 token 的问题中，推理的极长特性使得生成 roll-out 成为一个远更强的瓶颈。在更同步的强化学习基础设施上训练推理模型时遇到的一个常见问题是，批处理中的一个提示的回答可能需要更多的时间来生成（无论是通过更多的 token 还是更多的工具调用），导致大部分分配的计算资源在完成之前都是空闲的。解决这种长度不匹配问题的第二种解决方案，称为序列级打包，是通过巧妙的掩码在批次中堆叠较短的样本，以使模型能够继续生成 roll-out，并在批次内的样本之间更好地分配长度归一化。分布式强化学习基础设施的完整复杂性超出了本书的范围，因为它可能导致许多其他微妙的问题，这些问题会减慢训练速度或导致不稳定。

随着这些推理模型的出现，进一步的兴趣在于使训练和推理循环完全离线，其中策略梯度更新的训练批次填充了多个实例生成答案的最新完成的回滚 [[196]](ch021.xhtml#ref-wu2025llamarl) [[197]](ch021.xhtml#ref-fu2025areal)。完全异步训练还可以通过增加学习节点（执行策略梯度步骤）和演员（试图解决问题）之间权重同步的时间来更容易地扩展 RL 训练运行 [[198]](ch021.xhtml#ref-primeintellectteam2025intellect2reasoningmodeltrained)。

相关方法正在探索完全离线的策略梯度算法 [[199]](ch021.xhtml#ref-roux2025tapered)。

### 近端策略优化

PPO 有许多实现。核心 *损失* 计算如下所示。对于稳定性能至关重要的是 *价值* 计算，其中存在多种选择（包括 *价值模型* 损失的多种选择）。

注意，这里的参考策略（或旧的 logprobs）是从生成样本的时间点来的，并不一定是参考策略。参考策略仅用于 KL 距离约束/惩罚。
