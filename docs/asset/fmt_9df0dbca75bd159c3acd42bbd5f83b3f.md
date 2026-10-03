
# 通信原语

## ReduceScatter 与 AllReduce

- **ReduceScatter**：通过在该轴上对分片求和来从数组中移除一个“未减少”的后缀，使数组在第二个轴上分片。
- **AllReduce**：移除一个“未减少”的后缀，使数组在该轴上未分片。

在混合专家（MoE）模型和其他计算的情况下，还有一个核心通信原语需要提及：**AllToAll**。

## 我们最终的通信原语：AllToAll

当考虑分片矩阵乘法时，不会自然出现的一个最终基本集体操作，但在实践中却经常出现，是 **AllToAll** 集体操作，或者更确切地说，是 *分片转置* 或重新分片操作的特例。例如：

\[\textbf{AllToAll}_{X, J} A[I_X, J] \rightarrow A[I, J_X]\]

AllToAll 通常需要在不同区域的分片计算中重新排列分片布局，这些区域没有兼容的布局方案。当考虑分片混合专家模型时，它们自然出现。*你可以将 AllToAll 视为将下标从一个轴移动到另一个轴*。因为全到全不需要在环中复制每个分片的全部数据，所以实际上它比 AllGather（因子为 1/4）更便宜。对于偶数大小的双向环，每个设备将向右发送$(N/2 + (N/2-1) + … + 1)$个块，向左发送$((N/2-1) + … + 1)$个块$= 0.5 \cdot (N / 2) \cdot (N/2 + 1) + 0.5 \cdot (N / 2) \cdot (N/2 - 1) = N²/4$。每个块的大小（即分片的分片）是$\text{bytes} / N²$，因此每个设备的成本是$(\text{bytes} / N²) \cdot N² / 4 = \text{bytes} / 4$。这个结果随着总带宽与设备数量的比例而扩展。

<picture>![](img/865f2fcd262948f187f426bc5b11abff.png)</picture>

如果我们将问题推广到 ND AllToAll，那么在 AxBxC 网格上，一个包含$V$字节的数组的总成本是

\[T_\text{comms per AllToAll} = \frac{V \cdot \max(A, B, C, ...)}{4 \cdot N \cdot W_\text{ici}}\]

其中，$W_\text{ici}$是双向 ICI 带宽。对于 1D 网格，这减少到$V / (4 \cdot W_\text{ici})$，这是 AllReduce 成本的 1/4。在 2D 中，成本实际上随着最小轴的大小而降低。

*旁注：如果你想要一个关于这个事实的手动推导，可以从 1D 环面$\mathbb{Z} / N\mathbb{Z}$开始。如果我们随机选择一个源节点和目标节点，它们平均相距 N / 4 个跳数，这给我们带来了$(V \cdot N) / (4 \cdot N)$的成本。现在如果我们考虑一个 ND 环面，每个轴基本上是独立的。每个节点有$1 / N$字节，并且平均需要跳过其数据$\max(A, B, C, …) / 4$个跳数。*

## 更多关于 ReduceScatter 的信息

ReduceScatter 比最初看起来更基本，因为它实际上是 AllGather 的导数，反之亦然。即如果在正向传递中我们有：

\[\textbf{AllGather}_X A[I_X] \rightarrow A[I]\]

然后我们将逆模式的导数**A’**（通常在每个分片上都是不同的）ReduceScatter 到分片**A’**：

\[\textbf{ReduceScatter}_X A'[I] \{ U_X \} \rightarrow A'[I_X]\]

同样，正向传递中的$\text{ReduceScatter}_X(A[I] \{U_X\}) \to A[I_X]$意味着反向传递中的$\text{AllGather}_{X}(A'[I_X]) \to A'[I]$。

有关如何将 AllGather 和 ReduceScatter 视为彼此的导数，请点击此处。

这源于广播和减少作为线性算子的转置，而 AllGather 和 ReduceScatter 分别是广播和减少的外积（也称为 [克罗内克积](https://en.wikipedia.org/wiki/Kronecker_product)）。具体来说，如果我们有一个向量 $x \in \mathbb{R}^n$，任意数量的设备 $p \in \mathbb{N}$，并且我们让 $u = (1, \ldots, 1) \in \mathbb{R}^p$，我们可以按以下方式定义广播和减少，这应该符合你对它们的直观理解：

\[\begin{align*} \text{broadcast} &: \mathbb{R}^n \rightarrow \mathbb{R}^{p n} \\ \text{broadcast} &= u \otimes \mathbf{I}_n \\ \text{reduce} &: \mathbb{R}^{p n} \rightarrow \mathbb{R}^n \\ \text{reduce} &= u^T \otimes \mathbf{I}_n \end{align*}\]

让我们通过一个例子来看看这个效果，其中 $n = 1$, $p = 2$。如果 $x = (7)$，则 $\text{broadcast}(x) = \left(\begin{pmatrix} 1 \\ 1 \end{pmatrix} \otimes \begin{pmatrix} 1 \end{pmatrix}\right) x = \begin{pmatrix} 1 \\ 1 \end{pmatrix} x = \begin{pmatrix} 7\\ 7 \end{pmatrix} \in \mathbb{R}^{p n}$。这符合我们的预期，将 $\mathbb{R}^n$ 中的向量广播到 $\mathbb{R}^{pn}$。现在让 $y = (8, 9)$，则 $\text{reduce}(y) = \left(\begin{pmatrix} 1 & 1 \end{pmatrix} \otimes \begin{pmatrix} 1\end{pmatrix}\right) y = \begin{pmatrix} 1 & 1 \end{pmatrix} \begin{pmatrix} 8 \\ 9 \end{pmatrix} = \begin{pmatrix} 17 \end{pmatrix}$。这同样符合我们的预期，将 $\mathbb{R}^{p n}$ 中的向量减少到 $\mathbb{R}^{n}$ 中的向量。由于 $(A \otimes B)^T = A^T \otimes B^T$ 对任何两个矩阵 $A$ 和 $B$ 都成立，我们看到 $\text{reduce} = \text{broadcast}^T$。我们恢复 AllGather 和 ReduceScatter 为以下外积：

\[\begin{align*} \text{AllGather} &: \mathbb{R}^{p n} \rightarrow \mathbb{R}^{p² n} \\ \text{AllGather} &= \text{broadcast} \otimes \mathbf{I}_p \\ \text{ReduceScatter} &= \mathbb{R}^{p² n} \rightarrow \mathbb{R}^{p n} \\ \text{ReduceScatter} &= \text{reduce} \otimes \mathbf{I}_p \end{align*}\]

在这里，我们将 $\mathbb{R}^{p² n}$ 视为 $\mathbb{R}^{p \times p n}$，因此每个设备都有一个 $\mathbb{R}^{p n}$ 向量。我们建议通过小例子进行尝试，比如 $n = 2$，$p = 3$，看看这些算子作为矩阵看起来是什么样子。使用相同的转置性质，我们再次得到 $\text{AllGather}^T = \text{ReduceScatter}$，当然 $\text{ReduceScatter}^T = \text{AllGather}$。这种转置将在反向传播中出现，因为如果我们有 $y = Ax$ 对于某个线性算子 $A$，例如 AllGather 或 ReduceScatter，那么在反向传播过程中，我们将有损失相对于 $y$ 的导数 $\frac{\partial L}{\partial y}$，并且我们得到 $\frac{\partial L}{\partial x}$ 作为 $\frac{\partial L}{\partial x} = A^T \frac{\partial L}{\partial y}$。这表明 AllGather 的导数将是 ReduceScatter，反之亦然。

将 AllReduce 转换为 AllGather 和 ReduceScatter 也具有一个方便的特性，即我们可以将最终的 AllGather 延迟到稍后的某个时刻。非常常见的情况是我们宁愿不承担重新组装跨设备复制的完整矩阵乘积的成本。相反，我们希望在将两个具有分片收缩维度的乘数组合的情况下，保留分片状态：

\[A[I, J_X] \cdot B[J_X, K] \rightarrow C[I, K_X]\]

在这种情况下，我们也可以执行 ReduceScatter 而不是 AllReduce，然后可选地在稍后某个时间执行 AllGather，即

\[\begin{align*} A[I, J_X] \cdot_{LOCAL} B[J_X, K] \rightarrow &\ C[I, K] \{ U_X \} \\ \textbf{ReduceScatter}_{X,K} C[I, K] \{ U_X \} \rightarrow &\ C[I, K_X] \end{align*}\]

注意到 ReduceScatter **引入**了一个分片维度，因此在这种情况下，它自然地具有沿着 **I** 或 **K** 命名维度分片的能力。当我们使用 ReduceScatter 时，通常需要选择 **哪个** 命名维度来引入新的分片（尽管选择通常由更大的建模上下文所强制）。这就是为什么我们使用 **ReduceScatter[X,K]** 语法来指定分片轴。

## 我们学到了什么？

- 数组的分片由一个 **Mesh** 指定，它命名了我们的 TPU 网格的物理、硬件轴，以及一个 **Sharding** 将网格轴名称分配给数组的逻辑轴。
  - 例如，**A**[I[XY], J] 描述了一个抽象数组 **A**，其第一维度沿着两个网格轴 X 和 Y 分片。结合 Mesh(mesh_shape=(4, 8), axis_names=(‘X’，‘Y’)) 或缩写形式 Mesh({‘X’: 4, ‘Y’: 8})，这告诉我们我们的数组在第一维度上以 32 种方式分片。
- **使用分片数组的算术运算与未分片数组的工作方式完全相同，除非你在分片轴上执行收缩**。在这种情况下，我们必须引入一些通信。我们考虑四种情况：
  1. *两个数组都没有沿着收缩维度分片：不需要通信。
  2. *一个数组沿着收缩维度分片*（或收缩维度沿着不同的轴分片）：在执行操作之前，我们会对输入中的一个进行 AllGather。
  3. *两个数组在收缩维度上具有相同的分片：我们在本地乘以分片，然后执行 AllReduce 或 ReduceScatter。
  4. *两个数组沿着非收缩维度的相同网格轴分片：我们首先对输入中的一个进行 AllGather*。
- TPUs 使用大约 **4 个核心通信原语**：
  1. AllGather: $[A_X, B] \to [A, B]$
  2. ReduceScatter: $[A, B] \{U_X\} \to [A, B_X]$
  3. AllToAll: $[A, B_X] \to [A_X, B]$
  4. AllReduce: $[A_X, B]\{U_Y\} \to [A_X, B]$ （技术上不是原语，因为它结合了 ReduceScatter + AllGather）

<picture>![](img/6debbf8c6010b147346ea865cb36415f.png)</picture>

- 这些操作的**成本和延迟**（只要它们是带宽受限的）不依赖于轴的大小，而只依赖于输入数组的大小和链路的带宽。对于一个单向 AllGather/ReduceScatter：

\[T_{\text{comm per AllGather or ReduceScatter}} = \frac{\text{Data volume}}{\text{bandwidth}} \cdot \frac{\text{Axis} - 1}{\text{Axis}} \longrightarrow \frac{\text{Data volume}}{\text{bandwidth (bidirectional)}}\]

- AllReduce 由一个 ReduceScatter 后跟一个 AllGather 组成，因此成本是上述的两倍。AllToAll 只需在环形中传递部分分片，因此成本是 AllGather 的 1/4。以下是一个总结：

| 操作 | 描述 | 语法 | 运行时间 |
| --- | --- | --- | --- |
| **AllGather** | 沿着一个轴收集一个分片数组的所有分片，并移除下标。 | $[A_X, B] \to [A, B]$ | 字节数 / (双向 ICI 带宽 * 轴数) |
| **ReduceScatter** | 沿着一个轴对部分求和的数组进行求和，并沿另一个轴进行分片（添加下标）。 | $[A, B] \{U_X\} \to [A_X, B]$ | 与 AllGather 相同 |
| **AllReduce** | 沿着一个轴对部分求和的数组进行求和。移除 { U[x] }。结合 AllGather 和 ReduceScatter。 | $[A_X, B]\{U_Y\} \to [A_X, B]$ | 2 * AllGather |
| **AllToAll** | 沿着同一轴收集一个轴并沿同一轴分片另一个维度。 | $[A, B_X] \to [A_X, B]$ | 双向环形 AllGather / 4 |

## 一些需要解决的问题

*这里有一些基于本节内容的指导性问题。目前我们不会包括所有答案，但随着我们的能力增强，我们会写出更多答案。*

**问题 1 [复制分片]**：一个数组以 $A[I_X, J, K, \ldots]$（即仅在 $X$ 上分片）的形式分片，与网格 `Mesh({'X': 4, 'Y': 8, 'Z': 2})` 相对应。$A$ 在所有芯片上占用的总字节数与数组一个副本的大小之比是多少？

点击此处查看答案。

我们数组仅在 X 轴上分片，大小为 4，因此每个分片的有效大小为 $[I / 4, J, K, \ldots] = \text{sizeof}(A) / 4$。由于我们的数组在 Y 和 Z 轴上进行了复制，因此总大小为 $Y \cdot Z \cdot \text{sizeof}(A)$，所以总大小与单个芯片大小之比为 $Y \cdot Z \cdot \text{sizeof}(A) / \text{sizeof}(A) = 16$。

**问题 2 [AllGather 延迟]**：在具有网格 `Mesh({'X': 4, 'Y': 4, 'Z': 4})` 的 TPUv4p 4x4x4 切片中，如果 $B=1024$ 和 $D=4096$ 以 bfloat16 为单位，$\text{AllGather}_X([B_X, D_Y])$ 应该需要多长时间？$\text{AllGather}_{XY}([B_X, D_Y])$ 又如何？$\text{AllReduce}_Z([B_X, D_Y] \{U_Z \})$ 呢？

点击此处查看答案。

由于我们有一个完整的 `4x4x4` 立方体，因此我们在所有轴上都有一个环绕链接，因此我们有 9e10 双向带宽可供使用。

1. 因为我们只是在单个轴上收集，而另一个轴是分片的，所以我们实际上在 1 个轴上收集$2BD / Y$字节。*如果您只考虑 Y 轴上的单个分片，X 轴上的 AllGather 看起来就像一个未分片的 AllGather，字节只有 Y 分之一*。由于我们的 TPU v4p 的 ICI 带宽为 9e10 字节/秒双向，这将需要$2BD / (\text{9e10} \cdot Y) = 2 \cdot 1024 \cdot 4096 / (\text{9e10} \cdot 4) = 23 \mu s$。
2. 我们现在的带宽是之前的两倍，但我们正在全阵列进行 AllGather，所以 `T = 2BD / (2 * W) = 2*1024*4096 / (2 * 9e10) = 46us`。这远低于 4us 的延迟界限（每跳 1us），所以我们没问题。
3. AllReduce 的成本是 AllGather 的两倍。每个分片的大小为$2BD / (X * Y)$，所以成本大约是$4BD / (X * Y * W)$，或者大约`4 * 1024 * 4096 / (16 * 9e10) = 11.6us`。

**问题 3 [延迟界限 AllGather]**：假设我们正在执行$\text{AllGather}_X([B_X])$，但$B$非常小（比如说 128）。在具有 mesh `Mesh({'X': 4, 'Y': 4, 'Z': 4})`的 TPUv4p 4x4x4 切片上，这需要多长时间？*提示：你可能受延迟限制的影响*。

点击此处查看答案。

我们在 bfloat16 中使用的数组总共只有 256 字节，每个设备只有 64 字节。由于我们在 TPU v4p 上有一个大小为 4 的轴，所以我们有一个环绕链接，因此我们可以向两个方向发送数组。在`4.5e10`的单向带宽下，每个跳转大约需要`64 / 4.5e10 ~ 0`，所以我们肯定受延迟限制。计算跳转次数，我们可以在仅 2 次跳转中完成全部收集，所以大约 2us 是一个好的估计。
