
假设我们的 HBM 带宽为`8.1e11`字节/秒，我们的 int8 峰值 OPs/s 为`3.94e14`（大约是 bfloat16 的两倍）。

点击此处查看答案。

1. 因为我们将参数存储在 int8 格式中，每个参数占用 1 个字节，所以从 HBM 加载了\(BD + DF\)个字节，并写回了\(BF\)个字节。

2. 这与 bfloat16 相同，但在理论上 int8 OPs/s 应该更快。所以这仍然是\(2BDF\) FLOPs。

3. 算术强度是 \(2BDF / (BD + DF + BF)\)。如果我们对\(B \ll D\)和\(B \ll F\)做出相同的假设，我们得到算术强度为\(2B\)，这意味着我们的规则变为$B > \text{HBM int8 arithmetic intensity} / 2$。使用给定的数字，这个 int8 强度是`3.94e14 / 8.1e11 = 486`，所以规则是$B > 486 / 2 = 243$。请注意，这基本上没有变化！

4. \(T_\text{math} = 2BDF / 3.94e14\) 和 \(T_\text{comms} = (BD + DF + BF) / 8.1e11\)，因此一个合理的下限是 \(\max(T_\text{math}, T_\text{comms})\)，一个上限是 \(T_\text{math} + T_\text{comms}\)。

## 问题 2 [int8 + bf16 矩阵乘法]

在实际操作中，我们经常对权重和激活进行不同的量化，因此我们可能会以非常低的精度存储权重，但保持激活（和计算）以更高的精度。假设我们想以 int8 量化权重，但保持激活（和计算）以 bfloat16 精度。在什么批量大小下我们成为计算限制？假设 bfloat16 FLOPs/s 为`1.97e14`。

*提示：这特别意味着 `bfloat16[B, D] * int8[D, F] -> bfloat16[B, F]` 其中 $B$ 是“批量大小”.*

点击此处查看答案。

再次假设 B 很小，我们有 2BDF bfloat16 FLOPs，但只有 DF 权重（而不是 bfloat16 中的 2DF）。这意味着当\(2B > 240\)或\(B > 120\)时，我们成为计算限制。这要低得多，这意味着如果我们能够进行 int8 权重量化（这相对容易做到），但仍然进行 bfloat16 FLOPs，我们将在效率上获得有意义的提升（尽管 int8 操作会更好）。

## 问题 3

从问题 2 的设置出发，为\(F = D = 4096\)和\(F = D = 1024\)绘制峰值 FLOPs/s 与$B$的关系图。*使用确切的字节数加载，而不是近似值。*

点击此处查看答案。

这里是相关的问题图：

<picture>![](img/183a7a5b6f767193725b26b73105376f.png)</picture>

注意，这两个模型最终都达到了峰值硬件 FLOPs/s，但更大的 D/F 模型更早实现。D=F=1024 几乎将关键批量大小翻倍。生成此图的代码在此：

```py
import matplotlib.pyplot as plt
import numpy as np

bs = np.arange(1, 512)

def roofline(B, D, F):
  total_flops = 2*B*D*F
  flops_time = total_flops / 1.97e14
  comms_time = (2*B*D + D*F + 2*B*F) / 8.2e11
  total_time = np.maximum(flops_time, comms_time)
  return total_flops / total_time

roofline_big = roofline(bs, 4096, 4096)
roofline_small = roofline(bs, 1024, 1024)

plt.figure(figsize=(8, 4))
plt.plot(bs, roofline_big, label='F=D=4096')
plt.plot(bs, roofline_small, label='F=D=1024')
plt.legend()
plt.xlabel('batch size')
plt.ylabel('peak bfloat16 FLOPs/s on TPU v5e')
plt.grid() 
```

## 问题 4

如果我们想执行$\text{int8[B, D]} *_D \text{int8[B, D, F]} \rightarrow \text{int8[B, F]}$，其中我们想象为每个批量元素有一个不同的矩阵。这个操作的算术强度是多少？

点击此处查看答案。

让我们先看看总的 FLOPs 和通信量。

1. 总 FLOPs：FLOPs 基本上是相同的，因为我们执行相同数量的\(BD \times DF\)矩阵乘法（这将在第四部分中进一步讨论）。所以这仅仅是\(2BDF\)。

2. 总通信量：这里有很多通信：\(BD + BDF + BF\)。

3. 因此，我们的算术强度现在是实际上 \(2BDF / (BD + BDF + BF)\)。由于 \(BDF\) 在分母中占主导地位，这大约是 \(2\)。所以它不再依赖于批量大小，这实际上是常数。这是不好的，因为它意味着我们基本上总是通信限制，无论什么情况。

## 问题 5 [GPU 的内存屋顶线]

使用 NVIDIA 为 H100 提供的 [规格表](https://www.nvidia.com/en-us/data-center/h100/)，计算矩阵乘法成为计算限制时的批量大小。*注意，由于只有通过结构化稀疏性才能实现，Tensor Core FLOPs 数值是真实值的两倍。*

点击此处查看答案。

从规格表中，我们看到报告的 bfloat16 FLOPs 值为 `1.979e15` FLOPs/s，旁边有一个星号注明“具有稀疏性”。真实值在没有稀疏性的情况下是这一数值的一半，即接近 `1e15` FLOPs/s。内存带宽为 3.35TB/s，或 `3.35e12` 字节/秒。因此 $B_\text{crit}$ 是 `1e15 / 3.35e12 = 298`，与 TPU 非常相似。

### 第一部分到此结束！对于第二部分，我们将探讨真实 TPUs 如何处理 FLOPs 和通信，点击此处。

### 杂项

^*在 Google DeepMind 完成的工作，现在在 MatX。

### 引用

在学术环境中进行归属时，请引用此工作如下：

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
