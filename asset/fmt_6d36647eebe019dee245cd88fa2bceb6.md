
# 问题 4

假设我们想在 TPUv5e 4x4 切片上使用 int8 FLOPs 和参数/激活来提供这个模型。我们将如何为预填充和解码进行分片？*提示：也许先回答这些问题：*

1. 在 4x4 上 ICI 看起来像什么？
2. 张量并行性的 roofline 界限是什么？
3. 我们如何分片 KV 缓存？

对于这种分片，生成的大致每步延迟是多少？

# 问题 5

让我们假设上面的模型实际上是一个 MoE。MoE 模型实际上是一个具有 E 个 FFW 块的密集模型。每个 token 通过 k 个 FFW 块，这些`k`个块被平均以产生输出。让我们使用`E=16`和`k=2`的上述设置。

1. 它有多少总参数和激活参数？*激活参数是指任何给定 token 使用的参数。*
2. 需要多少批次大小才能在 TPU v5e 上成为 FLOPs 限制？
3. 每个 token 的 KV 缓存有多大？
4. 在一个包含 T 个 token 的前向传递中涉及多少 FLOPs？

点击此处查看答案。

(1) 作为 MoE，每个 MLP 块现在有$3 * E * D * F$个参数，比密集版本增加了$E$。因此，它现在有$L * D * (3EF + 2H * (N + K)) + D * V$或`64 * 4096 * (3*16*16384 + 2 * 256 * (32 + 8)) + 4096 * 32128 = 212e9`个总参数，比密集版本增加了约 12 倍。对于激活参数，我们有$k$而不是$E$个激活参数，总共有`64 * 4096 * (3*2*16384 + 2 * 256 * (32 + 8)) + 4096 * 32128 = 31.2e9`，比密集版本增加了不到 2 倍。

(2) 因为我们只有$k$倍更多的 FLOPs 就有$E$倍更多的参数，我们的 HBM roofline 增加了$E/k$倍。这意味着在 TPU v5e 上我们需要大约`240 * (16 / 2) = 1920`个 token。

(3) KV 缓存的大小与 MoE 字符保持一致，因为 MoE 字符没有改变注意力机制。

(4) 这仍然是$2ND$，其中$D$是激活参数的数量。因此，这是$2 * \text{31.2e9} * T$。

# 问题 6

使用 MoEs，我们可以进行“专家分片”，即在网格的一个轴上分割我们的专家。按照我们的标准符号，我们的第一个 FFW 权重形状为 `[E, D, F]`，我们将其分片为 `[E[Z], D[X], F[Y]]`，其中`X`仅在训练期间作为我们的 FSDP 维度使用。假设我们想在 TPU v5e 上进行推理：

1. 对于 TPU v5e 8x16 切片上上述模型，Y=8，Z=16 的 HBM 权重加载时间是多少？每个 TPU 有多少空闲 HBM？
2. 我们能将模型放入最小的切片中吗？

# 问题 7 [2D 模型分片]

我们将通过[ESTI 论文](https://arxiv.org/pdf/2211.05102)中称为 2D 权重静态分片的数学问题。我们在附录 B 中简要描述了这一点，但先尝试解决这个问题，看看你是否能解决数学问题。2D 权重静态分片的基本思想是沿着$D$和$F$轴分片我们的权重，使得每个块大致为正方形。这减少了通信负载，并允许我们稍微扩展一些。

这是 2D 权重静态分片的算法：

1. `In[B, D[X]]` = **AllGather**YZ
2. `Tmp[B, F[YZ]] {U.X}` = `In[B, D[X]] *[D] W[in][D[X], F[YZ]]`
3. `Tmp[B, F[YZ]]` = **AllReduce**X
4. `Out[B, D[X]] {U.YZ}` = `Tmp[B, F[YZ]] *[F] W2[F[YZ], D[X]]`
5. `Out[B, D[XYZ]]` = **ReduceScatter**YZ

你的目标是计算出这个算法的$T_\text{math}$和$T_\text{comms}$，并找出何时它会优于传统的 3D 模型分片？

点击此处查看答案！

让我们计算出$T_\text{math}$和$T_\text{comms}$。我们所有的 FLOPs 都是完全分片的，所以和之前一样，我们有$T_\text{math} = 4BDF / (N \cdot C)$，但我们的通信现在是

\[\begin{align*} T_\text{2D comms} = \frac{2BD}{2X \cdot W_\text{ici}} + \frac{4BF}{YZ \cdot W_\text{ici}} + \frac{2BD}{2X \cdot W_\text{ici}} = \frac{2BD}{X \cdot W_\text{ici}} + \frac{4BF}{YZ \cdot W_\text{ici}} \end{align*}\]

我们注意到 AllReduce 的成本是两倍，并且我们通过每个操作执行的轴的数量来缩放我们的通信。假设我们有选择拓扑的自由，并且假设$F=4D$（如 LLaMA-2 中所示），我们声称（通过一些基本的微积分）$X$、$Y$和$Z$的最佳值分别是$X = \sqrt{N / 8}$，$YZ = \sqrt{8N}$，因此总的通信量是

\[T_\text{2D comms} = \frac{2B}{W_\text{ici}} \left(\frac{D}{X} + \frac{8D}{YZ}\right) = \frac{\sqrt{128} BD}{\sqrt{N} \cdot W_\text{ici}} \approx \frac{11.3 BD}{\sqrt{N} \cdot W_\text{ici}}\]

首先，从上面复制，正常的 1D 模型并行会有$T_\text{model parallel comms} = 4BD / (3 \cdot W_\text{ici})$，那么何时新的通信会更小？我们有

\[\begin{align*} T_\text{model parallel comms} > T_\text{2D comms} \iff \frac{4BD}{3 \cdot W_\text{ici}} > \frac{\sqrt{128} BD}{\sqrt{N} \cdot W_\text{ici}} \\ \iff N > 128 \cdot \left(\frac{3}{4}\right)² = 81 \end{align*}\]

对于一般的$F$，我们声称这个条件是

\[N > 32 \cdot \left(\frac{F}{D}\right) \cdot \left(\frac{3}{4}\right)²\]

所以这告诉我们，如果我们有超过 81 个芯片，我们最好使用这个新方案。现在这是一个有点奇怪的结果，因为我们历史上在约 20 倍张量并行时发现自己处于 ICI 瓶颈。但在这里，即使我们处于通信瓶颈，我们的总通信量仍然随着总芯片数的增加而持续减少！这告诉我们，我们可以继续增加芯片，增加批量大小，进行更多的参数缩放，并看到延迟的降低。

### 第七部分的内容到此结束！要了解如何在 TPU 上运行 LLaMA 3，请点击这里。

# 附录

## 附录 A：批量大小>240 规则的真实性如何？

我们上面提供的简单规则，即我们的批量大小必须大于 240 个 token 才能成为计算瓶颈，大致上是正确的，但它忽略了 TPU 在执行其他操作（如设备间通信）时预取权重的能力。

这里是一个小型 Transformer 的层时间（以微秒为单位）的经验性图表，其 `d[model]` 为 8192，`d[ff]` 为 32768，并且每层只有 2 个 matmuls。这来自[这个 Colab 笔记本](https://colab.sandbox.google.com/drive/1_6krERgtolH7hbUIo7ewAMLlbA4fqEF8?usp=sharing)。您会看到，步骤时间在约 240 个批次之前增长非常缓慢，然后线性增长。

<picture>![](img/e72ff0ae288f12ea126cefef7d9b0fa9.png)</picture>

这里是实际的吞吐量（以 token/μs 为单位）。这使得论点相当清晰。由于我们的层大约有 600M 个参数，分片 4 次，我们预计至少的延迟为 365μs。

<picture>![](img/a5a8f07ebed03d5c12afbef591eef5b7.png)</picture>

因此，至少在这个模型中，我们确实看到吞吐量在约 BS240 每个数据并行分片时增加。

## 附录 B：二维权重静态分片

随着拓扑的增长，如果我们能够访问更高维度的网格（如 TPU 的网格），则可以使用“**二维权重分片**”进一步细化。通过引入第二个分片轴。我们称之为“**二维权重静态**”，这在《Efficiently Scaling Transformer Inference》论文中有更详细的描述。[Efficiently Scaling Transformer Inference](https://arxiv.org/abs/2211.05102)。

由于我们在 Megatron 中只分片隐藏的\(F\)维度，一旦芯片数量随着 1D 分片增长而变得很大，它就可以显著小于\(E\)（\(d_\text{model}\)维度）。这意味着在更大的批量大小下，在 MLP 的第一层应用之后在隐藏维度上执行部分集体操作可能更加经济。

<picture>![](img/d9711b60a15e135573d6707a74847a42.png)</picture>

此图显示了：

1. 一维权重静态分片，也称为纯 Megatron 分片，其中激活在 AllGather 之后完全复制，权重在隐藏的 F 维度上完全分片。
2. 2D 权重静态分片，其中权重在隐藏 F 和减少 E 维度上分片，激活在 E 维度上分片。我们在第一层之前在(yz)轴上进行 AllGather，然后在(x)轴上进行 ReduceScatter。

对于注意力层，Megatron 风格的分片对于较小的芯片数量来说也比较简单。然而，Megatron 是在\(n_\text{heads}\)维度上进行的，这限制了可能进行的分片数量。通过修改 2D 分片（而不是分片隐藏层，而是分片\(n_\text{heads}\)维度），我们获得了进一步扩展的能力。

## 附录 C：延迟限制通信

作为回顾，在第三部分中，我们推导了在每个 TPU 上执行 AllGather 到大小为 B 的张量所需的时间，在 1D 全双工带宽为 WICI 和延迟 Tmin 的环链上的 X 个芯片上。

\[T_{total} = \max\left(\frac{T_{min} \cdot |X|}{2}, \frac{B}{W_{ICI}}\right)\]

对于大的 B，墙钟时间相对恒定，因为当你向系统中添加更多芯片时，你同时增加了执行操作所需的数据移动量以及总带宽。

![图片](img/f03965598db4a6903bb29ab3fd3f29bf.png)

由于在延迟优化推理过程中移动的数据量相对较低，激活上的集体操作通常受延迟项的限制（特别是对于小批量大小）。可以通过计算完成前所需的跳数来很容易地可视化延迟。

在 TPU 上，如果通信的张量大小相关部分小于每跳 1 微秒（跳是指两个相邻设备之间的通信），我们可能会因为实际调度集体操作的固定开销而成为瓶颈。在`4.5e10`单向 ICI 带宽下，当：\((\text{bytes} / n_\text{shards}) / 4.5e10 < 1e-6\)时，ICI 通信变为延迟限制。对于 8 路 Megatron 分片，这是当`buffer_size < 360kB`时。**实际上，在推理过程中并不算小**：在`BS=16`和`D=8192`的 int8 中，我们的激活将使用`16*8192=131kB`，因此我们已经达到延迟限制。

**要点**：当\(\text{total bytes} < W_{ICI} \times 1e-6\)时，我们的通信变为延迟限制。例如，当模型并行超过\(Y\)时，我们在 int8 中成为限制，当\(Y > BD / 45,000\)时。

这里可以与计算屋顶线进行类比——我们正在承担一些小操作（通信的延迟，矩阵乘法的内存带宽）的固定成本。

## 附录 D：推测采样

当我们**真正**关心端到端延迟时，我们可以使用一个额外的技巧，称为推测采样<sup><a id="spec1"></a><a id="spec2"></a></sup>。作为回顾，我们通常逐个从大型 Transformer 生成标记：

![图片](img/d2c88f2b82fc249eed187209f4f7a3d2.png)

使用推测性采样时，我们使用一个较小、较便宜的小型模型生成标记，然后使用大模型检查结果。这可以通过**贪婪解码**来最容易理解：

<picture>![](img/bcb8d3bf69526010b4291cbcb26c5eef.png)</picture>

1. 我们从一些较小、较便宜的小型模型中进行贪婪采样。理想情况下，我们使用训练以匹配较大模型的模型，例如通过蒸馏，但它可能只是简单地使用 n-gram 或与小型文本语料库进行标记匹配。
2. 在我们生成 K 个标记后，我们使用大模型计算到目前为止生成的所有标记的下一个标记的 logits。
3. 由于我们是贪婪解码，我们只需检查较小模型生成的标记是否是所有可能标记中概率最高的。如果其中一个标记是错误的，我们取最长的正确前缀，并用正确的标记替换第一个错误的标记，然后回到（1）。如果所有标记都是正确的，我们可以在回到（1）之前使用最后一个正确的 logit 来采样一个额外的标记。

**为什么这会降低延迟？** 这个方案仍然要求我们对每个标记进行一次大模型的 FLOPs 等效的前向传递，但由于我们可以将大量标记一起批处理，我们可以在一次前向传递中完成所有这些 FLOPs，并利用我们**不是**计算受限的事实来免费为更多标记评分。

每个被接受的标记在平均 FLOPs（因为一些会被拒绝，我们不得不调用一个草稿模型）方面都会变得更贵，但我们从硬件中榨取了更多的 FLOPs，小型模型又很便宜，所以总体上我们是赢家。我们还跨多个步骤共享 KV 缓存加载，因此**推测性解码也可以为长上下文带来吞吐量的提升**。由于一切都已经由大模型检查过，我们根本不需要改变采样分布（尽管非贪婪的情况下，确切的轨迹会有所不同）。

传统上，推测性解码依赖于存在一个与目标模型具有相似采样分布的小型模型，例如 LLaMA-2 2B 用于 LLaMA-2 70B，这通常是不存在的。即使这种模型可用，如果接受率低，较小的草稿模型仍然可能过于昂贵。相反，将草稿模型嵌入到主模型中可能有所帮助，例如通过向基础模型的后几层添加一个专门的草稿头<参考文献 key="eagle"><参考文献 key="medusa"><参考文献 key="DeepSeek3">。因为这个头与主模型共享大多数参数，所以运行速度更快，并且更接近采样分布。</参考文献></参考文献></参考文献>

对于正常的自回归采样，标记/步与步时间相同。我们仍然受制于这里算术强度部分的理论最小步时间（实际上，推测性采样的步时间通常比正常的自回归采样慢得多，但因为我们平均每步可以得到超过 1 个标记，我们可以得到更好的标记/秒）。

<picture>![](img/a191201792c3a62420edbb823dd16d51.png)</picture>

**图示：** 这张图显示了 Chinchilla（DeepMind 的一个 70B 模型）与一个 4B 参数的 drafter（小型模型）的每步延迟和投机成功率。对于 XSum（一个自然语言数据集），理想的投机量大约是 3-4 个令牌，而 HumanEval（一个编码数据集）则更可预测，并且从更激进的投机中看到收益。

**非贪婪解码是如何工作的？** 这要复杂一些，但本质上归结为一个受 Metropolis-Hastings 启发的算法，其中我们有了从 logits 推导出的 \(P_{\text{draft model}}(\text{chosen token})\) 和 \(P_{\text{target model}}(\text{chosen token})\)，如果这些概率的比率小于某个阈值，则概率性地拒绝所选的令牌。

这两篇[论文](https://arxiv.org/abs/2211.17192) [和这篇](https://arxiv.org/abs/2302.01318) 同时推导出这一结论，并提供了很好的实际应用示例。

**要点总结：** 投机采样是另一种强大的杠杆，可以在吞吐量和每令牌延迟之间进行权衡。然而，在批大小受限的情况下（例如，小硬件占用或大 KV 缓存），它成为一种双赢的局面。

### 杂项

^*在 Google DeepMind 的工作，现在在 MatX。

### 引用

在学术环境中进行归属时，请引用以下工作：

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
