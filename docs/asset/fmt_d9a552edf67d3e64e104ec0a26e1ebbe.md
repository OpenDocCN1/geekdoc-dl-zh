
# 并行策略与内存分析

## 并行策略概述

| **数据并行** | 激活是批量分片，其他一切都是完全复制的，我们在反向传播期间进行 `all-reduce` 梯度。 |
| **FSDP** | 激活、权重和优化器都是批量分片，权重在使用前收集，梯度是 `reduce-scattered`。 |
| **张量并行（又称 Megatron，模型）** | 激活沿 \(d_\text{model}\) 分片，权重沿 \(d_{ff}\) 分片，在 `W[in]` 之前收集激活，在 `W[out]` 之后 `reduce-scattered`。 |
| **混合 FSDP + 张量并行** | 上述两种，其中 FSDP 收集模型分片权重。 |

这里是每种方法的“公式”：

\[
\small \begin{array}{cc} \text{策略} & \text{公式}\\ \hline \text{DP} & \text{In}[B_X, D] \cdot_D W_\text{in}[D, F] \cdot_F W_\text{out}[F, D] \rightarrow \text{Out}[B_X, D] \\ \text{FSDP} & \text{In}[B_X, D] \cdot_D W_\text{in}[D_X, F] \cdot_F W_\text{out}[F, D_X] \rightarrow \text{Out}[B_X, D] \\ \text{TP} & \text{In}[B, D_Y] \cdot_D W_\text{in}[D, F_Y] \cdot_F W_\text{out}[F_Y, D] \rightarrow \text{Out}[B, D_Y] \\ \text{TP + FSDP} & \text{In}[B_X, D_Y] \cdot_D W_\text{in}[D_X, F_Y] \cdot_F W_\text{out}[F_Y, D_X] \rightarrow \text{Out}[B_X, D_Y] \\ \hline \end{array}
\]

这些策略中的每一个都有一个限制，当它们的每个设备的计算和通信达到这个限制时，它们就会变成网络/通信受限。这里假设 \(X\) 是 FSDP，\(Y\) 是张量并行，以下是每层的计算和通信。

\[
\small \begin{array}{ccc} \text{策略} & \text{每层的计算} & \text{每层的通信} \\ & \text{(忽略门控 einstein 求和)} & \text{(字节，正向和反向传递)}\\ \hline \text{DP} & 4BDF/X + 8BDF/X & 0 + 8DF \\ \text{FSDP} & 4BDF/X + 8BDF/X & 4DF + 8DF \\ \text{TP} & 4BDF/Y + 8BDF/Y & 4BD + 4BD \\ \text{FSDP + TP} & 4BDF/(XY) + 8BDF/(XY) & (4BD/X + 4DF/Y) + (8BD/X + 8DF/Y) \\ \hline \end{array}
\]

- 纯数据并行很少有用，因为模型及其优化器状态使用的字节数是参数数量的 10 倍。这意味着我们很少能在内存中拟合超过几十亿个参数。
- 当每个分片的数据批量大小小于 \(C / W\)，即网络的算术强度时，数据并行和 FSDP 会变成通信限制。对于 ICI 来说这是 2,550，对于 DCN 来说这是 75,000。这可以通过更多的并行轴来增加。
- 当 \(\lvert Y\rvert > F / 2550\) 时，张量并行会变成通信限制。**这对于大多数模型来说大约是 8-16 路。** 这与批量大小无关。
- 混合 FSDP + 张量并行使我们能够将批量大小降低到 \(2550² / 2F \approx 100\)。这非常低。
- 在 Pod 之间进行数据并行需要每个 Pod 的最小批量大小约为 75,000，才能达到 DCN 限制。
- 基本上，如果你的批量大小很大或你的模型很小，事情很简单。你可以进行数据并行或 DCN 上的 FSDP + 数据并行。中间部分是事情变得有趣的地方。

## 一些需要解决的问题

让我们使用 LLaMA-2 13B 作为本节的基本模型。以下是模型详细信息：

| hyperparam | value |
| --- | --- |
| L | 40 |
| D | 5,120 |
| F | 13824 |
| N | 40 |
| K | 40 |
| H | 128 |
| V | 32,000 |

LLaMA-2 有独立的嵌入和输出矩阵以及一个门控 MLP 块。

**问题 1：** LLaMA-2 13B 有多少个参数（我知道这很傻，但做一下数学计算）？*注意，正如在 Transformer Math 中，LLaMA-3 有 3 个大 FFW 矩阵，两个上投影和一个下投影。在本节中，我们忽略了两个“门控”einstein 求和矩阵，但它们在本节中的行为与 `W[in]` 相同。*

点击此处查看答案。

- FFW 参数：\(3LDF\) = `8.5e9`
- 注意力参数：\(4DNHL\) = `4.2e9`
- 词汇参数：\(2VD\) = `0.3e9`
- 总计：`8.5e9 + 4.2e9 + 0.39e9 = 13.1e9`，正如预期的那样！

**问题 2：** 假设我们使用 BS=16M tokens 和 Adam 进行训练。暂时忽略并行性，模型参数、优化器状态和激活总共使用了多少内存？*假设我们将参数存储在 bf16 中，将优化器状态存储在 fp32 中，并将每层的激活每三次存储（在三个大的矩阵乘法之后）。*

点击此处查看答案。

用于参数（bf16）和两个优化器状态（fp32，第一和第二矩累计器）的总内存是`(2 + 4 + 4) * 13e9 ~ 130GB`。在第一个两个矩阵乘法之后的激活形状是 \(BF\)，在最后一个矩阵乘法之后是 \(BD\)（根据上面的 Transformer 图），所以 bf16 的总内存是 \(2 \cdot L \cdot (BD + 2 * BF) = 2LB \cdot (D + 2F)\) 或 `2 * 40 * 16e6 * 5,120 * (1 + 2 * 2.7) ~ 4.2e13 = 42TB`，因为 `B=16e6`。所有其他激活量或多或少可以忽略不计。

**问题 3**：假设我们想在 TPUv5p 16x16x16 切片上使用 32k 序列长度和 3M 标记的总批量大大小进行训练。假设我们想使用 bfloat16 权重和 float32 优化器，如上所述。

1. 我们能否使用纯数据并行？为什么或为什么不？
2. 我们能否使用纯 FSDP？为什么或为什么不？使用纯 FSDP，每个设备将使用多少内存（假设我们只在 3 个大 FFW 矩阵之后进行梯度检查点）？
3. 我们能否使用混合 FSDP + 张量并行？为什么或为什么不？如果是这样，\(X\) 和 \(Y\) 应该是多少？每个设备将存储多少内存？仅使用屋顶线 FLOPs 估计并忽略注意力，每个训练步骤在 40% MFU 下将花费多长时间？

点击此处查看答案。

首先，让我们写下一些数字。在 32k 序列长度和 3M 批量大小的条件下，我们有一个序列批量大小的 96。在一个 TPU v5p 16x16x16 切片上，我们有 `393TB` 的 HBM。

1. 我们不能使用纯数据并行，因为它在每个芯片上复制了参数和优化器状态，这些状态已经大约有 130GB（来自 Q2），这比我们每个芯片的 HBM（96GB）还要多。
2. 让我们先纯粹地看看内存。在 Q2 中将 BS=16M 替换为 3M，我们得到 `~7.86e12` 的总检查点激活量，加上 1.3e11 的优化器状态，这使我们几乎正好达到 8e12 = 8TB。TPUv5p 切片总共有 `393TB` 的 HBM，所以我们安全地低于 HBM 限制。接下来，让我们看看我们是否会受到通信或计算的约束。在 4096 个芯片和 3 个并行轴的情况下，我们可以进行最小批量大小的 `850 * 4096 = 3.48M` 个标记。这略高于我们的 3M 批量大小的限制。所以实际上我们是通信受限的，这是令人遗憾的。所以一般的答案是**我们不能单独使用 FSDP**。
3. 现在我们知道我们的主要问题是通信受限，所以让我们插入一些数字。首先，我们知道从上面来看，我们的每个芯片的批量大大小于混合 FSDP + 张量并行需要超过 \(2550² / 2F = 235\)。这意味着理论上我们可以做到这一点！让我们弄清楚每一部分是多少。

我们有规则 \(X_{opt} = \sqrt((F / B) * (M_X / M_Y) * N)\)，所以这里我们有 `sqrt(3e6 * 2 * 4096 / 13824) = 1333`，这意味着我们将大约进行 1024 路 DP 和 4 路 TP。每个 TPU 的内存将如 (2) 所示，步骤时间将是 `6 * 3e6 * 13e9 / (4096 * 4.6e14 * 0.4) = 300ms`。

### 这就是第五部分的内容！对于第六部分，它将此内容应用于实际的 LLaMA 模型，点击此处！

## 附录

### 附录 A：推导反向传播通信

在上面，我们将 Transformer 层的前向传播简化为 `Out[B, D] = In[B, D] *[D] W[in][D, F] *[F] W[out][F, D]`。我们如何推导反向传播所需的通信？

这是从上一节中关于单个矩阵乘法规则 `Y = X * A` 的规则中相当自然地得出的：

\[
\frac{dL}{dA} = \frac{dL}{dY}\frac{dY}{dA} = X^T \left(\frac{dL}{dY}\right)
\]
\[
\frac{dL}{dX} = \frac{dL}{dY}\frac{dY}{dX} = \left(\frac{dL}{dY}\right) A^T
\]

使用这个，我们得到以下公式（让 `Tmp[B, F]` 代表 `In[B, D] * W[in][D, F]`）：

1. `dW[out][F, D] = Tmp[B, F] *[B] dOut[B, D]`
2. `dTmp[B, F] = dOut[B, D] *[D] W[out][F, D]`
3. `dW[in] = dTmp[B, F] *[B] Tmp[B, F]`
4. `dIn[B, D] = dTmp[B, F] *[F] W[in][D, F]`

注意，这些公式是数学陈述，没有提及分片。反向传播的任务是计算这四个量。因此，为了确定必要的通信，我们只需取上述四个方程（`Tmp`, `dOut`, `W[out]`, `W[in]`）中所有要矩阵乘的量的分片，这些分片由我们的并行化方案指定，并使用分片矩阵乘的规则来确定我们必须进行的通信。注意，`dOut` 的分片方式与 `Out` 相同。

### 杂项

^*在 Google DeepMind 完成的工作，现在在 MatX。

### 引用

在学术环境中进行归属时，请引用本工作如下：

```py
Austin et al., "How to Scale Your Model", Google DeepMind, online, 2025.
```

或者作为一个 BibTeX 条目：

```py
@article{scaling-book,
      title = {How to Scale Your Model},
      author = {Austin, Jacob and Douglas, Sholto and Frostig, Roy and Levskaya, Anselm and Chen, Charlie and Vikram, Sharad
      and Lebron, Federico and Choy, Peter and Ramasesh, Vinay and Webson, Albert and Pope, Reiner},
      publisher = {Google DeepMind},
      howpublished = {Online},
      note = {Retrieved from https://jax-ml.github.io/scaling-book/},
      year = {2025}
    }
```
