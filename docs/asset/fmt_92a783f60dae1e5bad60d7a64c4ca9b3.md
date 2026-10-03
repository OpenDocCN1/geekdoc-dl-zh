

# Transformer 家族

> 原文：[`lilianweng.github.io/posts/2020-04-07-the-transformer-family/`](https://lilianweng.github.io/posts/2020-04-07-the-transformer-family/)

[更新于 **2023-01-27**：近三年过去了，我对这篇文章进行了大规模的重构更新，以整合自 2020 年以来的一系列新 Transformer 模型。这篇文章的增强版本在这里：[**Transformer 家族 2.0 版**](https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/)。请参考该文章了解更多内容。]

距离我上一篇关于[注意力](https://lilianweng.github.io/posts/2018-06-24-attention/)的文章已经将近两年了。最近对 Transformer 的新版本和增强版本的进展激励我撰写了这个特定主题的另一篇文章，重点关注如何改进传统 Transformer 以提高长期注意力跨度、减少内存和计算消耗、解决强化学习任务等方面。

## 符号

| 符号 | 含义 |
| --- | --- |
| $d$ | 模型大小 / 隐藏状态维度 / 位置编码大小。 |
| $h$ | 多头注意力层中的头数。 |
| $L$ | 输入序列的段长度。 |
| $\mathbf{X} \in \mathbb{R}^{L \times d}$ | 输入序列，其中每个元素都映射为形状为 $d$ 的嵌入向量，与模型大小相同。 |
| $\mathbf{W}^k \in \mathbb{R}^{d \times d_k}$ | 键权重矩阵。 |
| $\mathbf{W}^q \in \mathbb{R}^{d \times d_k}$ | 查询权重矩阵。 |
| $\mathbf{W}^v \in \mathbb{R}^{d \times d_v}$ | 值权重矩阵。通常情况下 $d_k = d_v = d$。 |
| $\mathbf{W}^k_i, \mathbf{W}^q_i \in \mathbb{R}^{d \times d_k/h}; \mathbf{W}^v_i \in \mathbb{R}^{d \times d_v/h}$ | 每个头的权重矩阵。 |
| $\mathbf{W}^o \in \mathbb{R}^{d_v \times d}$ | 输出权重矩阵。 |
| $\mathbf{Q} = \mathbf{X}\mathbf{W}^q \in \mathbb{R}^{L \times d_k}$ | 查询嵌入输入。 |
| $\mathbf{K} = \mathbf{X}\mathbf{W}^k \in \mathbb{R}^{L \times d_k}$ | 键嵌入输入。 |
| $\mathbf{V} = \mathbf{X}\mathbf{W}^v \in \mathbb{R}^{L \times d_v}$ | 值嵌入输入。 |
| $S_i$ | 第 $i$ 个查询 $\mathbf{q}_i$ 需要关注的关键位置集合。 |
| $\mathbf{A} \in \mathbb{R}^{L \times L}$ | 输入序列长度为 $L$ 时的自注意力矩阵。$\mathbf{A} = \text{softmax}(\mathbf{Q}\mathbf{K}^\top / \sqrt{d_k})$。 |
| $a_{ij} \in \mathbf{A}$ | 查询 $\mathbf{q}_i$ 和键 $\mathbf{k}_j$ 之间的标量注意力分数。 |
| $\mathbf{P} \in \mathbb{R}^{L \times d}$ | 位置编码矩阵，其中第 $i$ 行 $\mathbf{p}_i$ 是输入 $\mathbf{x}_i$ 的位置编码。 |

# 注意力和自注意力

*注意力*是神经网络中的一种机制，模型可以通过有选择地关注给定的数据集来学习预测。注意力的多少由学习到的权重来量化，因此输出通常形成加权平均。

*自注意力*是一种注意力机制，模型使用关于同一样本的其他部分的观察来预测数据样本的一部分。在概念上，它与[非局部均值](https://en.wikipedia.org/wiki/Non-local_means)非常相似。还要注意，自注意力是置换不变的；换句话说，它是一个集合上的操作。

注意/自注意力有各种形式，Transformer（[Vaswani 等人，2017](https://arxiv.org/abs/1706.03762)）依赖于*缩放点积注意力*：给定一个查询矩阵$\mathbf{Q}$，一个键矩阵$\mathbf{K}$和一个值矩阵$\mathbf{V}$，输出是值向量的加权和，其中分配给每个值槽的权重由查询与相应键的点积确定：

$$ \text{注意力}(\mathbf{Q}, \mathbf{K}, \mathbf{V}) = \text{softmax}(\frac{\mathbf{Q} {\mathbf{K}}^\top}{\sqrt{d_k}})\mathbf{V} $$

对于查询和键向量$\mathbf{q}_i, \mathbf{k}_j \in \mathbb{R}^d$（查询和键矩阵中的行向量），我们有一个标量分数：

$$ a_{ij} = \text{softmax}(\frac{\mathbf{q}_i {\mathbf{k}_j}^\top}{\sqrt{d_k}}) = \frac{\exp(\mathbf{q}_i {\mathbf{k}_j}^\top)}{ \sqrt{d_k} \sum_{r \in S_i} \exp(\mathbf{q}_i {\mathbf{k}_r}^\top) } $$

其中$S_i$是第$i$个查询要关注的键位置的集合。

如果感兴趣，可以查看我以前的[帖子](https://lilianweng.github.io/posts/2018-06-24-attention/#a-family-of-attention-mechanisms)了解其他类型的注意力。

# 多头自注意力

*多头自注意力*模块是 Transformer 中的一个关键组件。与仅计算一次注意力不同，多头机制将输入分成较小的块，然后并行计算每个子空间的缩放点积注意力。独立的注意力输出简单地连接并线性转换为期望的维度。

$$ \begin{aligned} \text{多头注意力}(\mathbf{X}_q, \mathbf{X}_k, \mathbf{X}_v) &= [\text{头}_1; \dots; \text{头}_h] \mathbf{W}^o \\ \text{其中头}_i &= \text{注意力}(\mathbf{X}_q\mathbf{W}^q_i, \mathbf{X}_k\mathbf{W}^k_i, \mathbf{X}_v\mathbf{W}^v_i) \end{aligned} $$

其中$[.;.]$是一个连接操作。$\mathbf{W}^q_i, \mathbf{W}^k_i \in \mathbb{R}^{d \times d_k/h}, \mathbf{W}^v_i \in \mathbb{R}^{d \times d_v/h}$是权重矩阵，用于将大小为$L \times d$的输入嵌入映射到查询、键和值矩阵。而$\mathbf{W}^o \in \mathbb{R}^{d_v \times d}$是输出线性变换。所有权重都应在训练期间学习。

![](img/52244c658beb541179924e3c6d384a70.png)

图 1. 多头缩放点积注意力机制的示意图。（图片来源：[Vaswani 等人，2017](https://arxiv.org/abs/1706.03762)中的图 2）

# Transformer

**Transformer**（将其称为“传统 Transformer”以区别于其他增强版本；[Vaswani 等人，2017](https://arxiv.org/abs/1706.03762)）模型具有编码器-解码器架构，这在许多[NMT](https://lilianweng.github.io/posts/2018-06-24-attention/#born-for-translation)模型中常用。后来简化的 Transformer 在语言建模任务中表现出色，例如仅编码器的[BERT](https://lilianweng.github.io/posts/2019-01-31-lm/#bert)或仅解码器的[GPT](https://lilianweng.github.io/posts/2019-01-31-lm/#openai-gpt)。

**编码器-解码器架构**

**编码器**生成一个基于注意力的表示，具有定位大背景中特定信息的能力。它由一堆 6 个恒等模块组成，每个模块包含两个子模块，一个*多头自注意力*层和一个*逐点*全连接前馈网络。逐点意味着它将相同的线性变换（具有相同权重）应用于序列中的每个元素。这也可以看作是一个滤波器大小为 1 的卷积层。每个子模块都有残差连接和层归一化。所有子模块输出相同维度$d$的数据。

Transformer 的**解码器**的功能是从编码表示中检索信息。该架构与编码器非常相似，只是解码器包含两个多头注意力子模块，而不是每个相同重复模块中的一个。第一个多头注意力子模块是*掩码*的，以防止位置关注未来。

![](img/ac11054b46acb073d1d5adddcfbeb98d.png)

图 2。传统 Transformer 模型的架构。（图片来源：[Figure 17](https://lilianweng.github.io/posts/2018-06-24-attention/#full-architecture)）

**位置编码**

因为自注意力操作是置换不变的，所以使用适当的**位置编码**为模型提供*顺序信息*非常重要。位置编码$\mathbf{P} \in \mathbb{R}^{L \times d}$与输入嵌入具有相同的维度，因此可以直接添加到输入上。传统的 Transformer 考虑了两种编码类型：

(1) *正弦位置编码*定义如下，给定令牌位置$i=1,\dots,L$和维度$\delta=1,\dots,d$：

$$ \text{PE}(i,\delta) = \begin{cases} \sin(\frac{i}{10000^{2\delta'/d}}) & \text{if } \delta = 2\delta'\\ \cos(\frac{i}{10000^{2\delta'/d}}) & \text{if } \delta = 2\delta' + 1\\ \end{cases} $$

这样，位置编码的每个维度对应于不同维度中不同波长的正弦波，从$2\pi$到$10000 \cdot 2\pi$。

![](img/49f652aa0f8209d1c16427be9b2fabfa.png)

图 3。正弦位置编码，$L=32$，$d=128$。值介于-1（黑色）和 1（白色）之间，值为 0 为灰色。

(2) *学习的位置编码*，顾名思义，为每个元素分配一个学习的列向量，编码其*绝对*位置（[Gehring 等人，2017](https://arxiv.org/abs/1705.03122)）。

**快速跟进**

在基础 Transformer 之后，[Al-Rfou 等人（2018）](https://arxiv.org/abs/1808.04444)添加了一组辅助损失，以便在字符级语言建模上训练深度 Transformer 模型，这超过了 LSTMs。使用了几种类型的辅助任务：

+   不仅在序列末尾产生一个预测，还要求每个*即时位置*也进行正确预测，迫使模型在给定更小上下文（例如上下文窗口开头的前几个标记）时进行预测。

+   每个中间 Transformer 层也用于进行预测。随着训练的进行，较低层的权重会逐渐减少对总损失的贡献。

+   每个序列中的位置可以预测多个目标，即未来标记的两个或更多预测。

![](img/0506a3e893de360e86a1b184f7961551.png)

图 4. 深度 Transformer 用于字符级语言建模的辅助预测任务。（图片来源：[Al-Rfou 等人（2018）](https://arxiv.org/abs/1808.04444)）

# 自适应计算时间（ACT）

**自适应计算时间**（简称**ACT**；[Graves, 2016](https://arxiv.org/abs/1603.08983)）是一种动态决定循环神经网络中需要多少计算步骤的机制。这里有一个关于 ACT 的很酷的[教程](https://distill.pub/2016/augmented-rnns/#adaptive-computation-time)来自 distill.pub。

假设我们有一个由输入权重$W_x$、参数化状态转移函数$\mathcal{S}(.)$、一组输出权重$W_y$和输出偏置$b_y$组成的 RNN 模型$\mathcal{R}$。给定一个输入序列$(x_1, \dots, x_L)$，输出序列$(y_1, \dots, y_L)$由以下计算得出：

$$ s_t = \mathcal{S}(s_{t-1}, W_x x_t), \quad y_t = W_y s_t + b_y\quad\text{for }t=1, \dots, L $$

ACT 使上述 RNN 设置能够在每个输入元素上执行可变数量的步骤。多个计算步骤导致中间状态序列$(s_t¹, \dots, s_t^{N(t)})$和输出$(y_t¹, \dots, y_t^{N(t)})$ — 它们都共享相同的状态转移函数$\mathcal{S}(.)$，以及相同的输出权重$W_y$和偏置$b_y$：

$$ \begin{aligned} s_t⁰ &= s_{t-1} \\ s_t^n &= \mathcal{S}(s_{t}^{n-1}, x_t^n) = \mathcal{S}(s_{t}^{n-1}, x_t + \delta_{n,1}) \text{ for } n=1, \dots, N(t)\\ y_t^n &= W_y s_t^n + b_y \end{aligned} $$

其中$\delta_{n,1}$是一个二进制标志，指示输入步骤是否已增加。

步数$N(t)$由额外的 S 形停止单元$h$确定，具有相关的权重矩阵$W_h$和偏置$b_h$，在第$t$个输入元素的即时步骤$n$处输出一个停止概率$p_t^n$：

$$ h_t^n = \sigma(W_h s_t^n + b_h) $$

为了允许计算在单个步骤后停止，ACT 引入了一个小常数$\epsilon$（例如 0.01），因此每当累积概率超过$1-\epsilon$时，计算就会停止。

$$ \begin{aligned} N(t) &= \min(\min\{n': \sum_{n=1}^{n'} h_t^n \geq 1 -\epsilon\}, M) \\ p_t^n &= \begin{cases} h_t^n & \text{if }n < N(t) \\ R(t) = 1 - \sum_{n=1}^{N(t)-1} h_t^n & \text{if }n= N(t)\\ \end{cases} \end{aligned} $$

其中$M$是允许的中间步骤数的上限。

最终状态和输出是均场更新：

$$ s_t = \sum_{n=1}^{N(t)} p_t^n s_t^n,\quad y_t = \sum_{n=1}^{N(t)} p_t^n y_t^n $$

![](img/71f6ca1bfeb08d5453814f08b73bd114.png)

图 5. 具有 ACT 机制的 RNN 的计算图。 (图片来源：[Graves, 2016](https://arxiv.org/abs/1603.08983))

为了避免对每个输入进行不必要的思考，ACT 在损失函数中添加了一个*思考成本*$\mathcal{P}(x) = \sum_{t=1}^L N(t) + R(t)$，以鼓励较少的中间计算步骤。

# 改进的注意力跨度

改善注意力跨度的目标是使自注意力中可以使用的上下文更长、更高效和更灵活。

## 更长的注意力跨度（Transformer-XL）

普通 Transformer 具有固定且有限的注意力跨度。模型在每个更新步骤中只能关注同一段中的其他元素，不能在分隔的固定长度段之间传递信息。

这种*上下文分割*会引起几个问题：

+   模型无法捕捉非常长期的依赖关系。

+   在没有或很少上下文的情况下，很难预测每个片段中的前几个标记。

+   评估是昂贵的。每当段向右移动一个位置时，新段都会从头开始重新处理，尽管有很多重叠的标记。

**Transformer-XL** ([Dai 等人，2019](https://arxiv.org/abs/1901.02860); “XL”代表“extra long”) 通过两个主要修改解决了上下文分割问题：

1.  在段之间重用隐藏状态。

1.  采用适合重用状态的新位置编码。

**隐藏状态重用**

模型通过持续使用先前段的隐藏状态引入了段之间的循环连接。

![](img/72c12a971746eb755dfd93a3edb368dd.png)

图 6. 普通 Transformer 和 Transformer-XL 在训练阶段的比较，段长度为 4。 (图片来源：[Dai 等人，2019](https://arxiv.org/abs/1901.02860)中图 2 的左部分)

