
## 8.4.4 LSTM

### 8.4.4.1 什么是 LSTM？

长短期记忆 (LSTM) 网络 (Staudemeyer and Morris 2019; Yu et al. 2019) 是一种`RNN`，具有特殊的隐藏层，用于解决长序列训练过程中的梯度爆炸和消失问题，由 Hochreiter 和 Schmidhuber (1997) 提出。与朴素 RNN 相比，`LSTM` 在训练更长序列时具有更好的性能。

`LSTM` 和朴素 RNN 的结构框架如图 8.13 所示。

![](img/533412_1_En_8_Fig13_HTML.png)

图 8.13 标准 RNN（左）和 LSTM（右）

LSTM 与 RNN 类似，具有两个隐藏层，其中一层的记忆单元用于替代隐藏节点。与 RNN 相比，RNN 只有一个传递状态`h^(t)`，而 LSTM 有两个传递状态：`c^(t)`（单元状态）和`h^(t)`（隐藏状态）。RNN 的`h^(t)`对应于 LSTM 的`c^(t)`。`c^(t)`在它们之间传递信息，输出的`c^(t)`是由从前一状态传递来的`c^(t-1)`与前一步的值相加产生的。RNN 的`h^(t)`通常在节点间差异较大。

### 8.4.4.2 LSTM 架构

`x^(t)`和`h^(t-1)`是来自前一状态的拼接输入，用于训练四个状态的激活函数，如图 8.14 所示。

![images/533412_1_En_8_Chapter/533412_1_En_8_Fig14_HTML.png](img/533412_1_En_8_Fig14_HTML.png)

图 8.14

LSTM 的四个状态

`z`是通过将拼接向量与权重`w`相乘计算得到的输入，并通过激活函数`tanh`转换为`0-1`之间的值。`z^(f)`、`z^(i)`、`z^(o)`是通过将拼接向量与相应的权重相乘，并通过 sigmoid 函数 σ 转换为`0-1`之间的值来计算的，以生成门控状态。`z^(f)`代表遗忘门，`z^(i)`代表输入门，`z^(o)`代表输出门。LSTM 记忆单元的计算如图 8.15 所示。

![images/533412_1_En_8_Chapter/533412_1_En_8_Fig15_HTML.png](img/533412_1_En_8_Fig15_HTML.png)

图 8.15

LSTM 记忆单元中的计算

记忆单元`c^(t)`、`h^(t)`、`y^(t)`通过门控状态按以下公式计算：（⨁ 是矩阵加法，⊙ 是哈达玛积）

![images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ4.png](img/533412_1_En_8_Chapter_TeX_Equ4.png)(8.4)

LSTM 包括：(1) 遗忘，(2) 记忆选择，和 (3) 输出阶段。

1. 遗忘阶段

   此阶段保留前一个节点`c^(t-1)`（前一个单元状态）传递来的重要信息，并丢弃不重要的信息。计算出的`z^(f)`用作遗忘门，以控制`c^(t-1)`的哪些类型信息应被保留或丢弃。

2. 记忆选择阶段

   此阶段*有选择地*记忆输入`x^(t)`以记录重要信息。`z`指当前输入。`z^(i)`是输入门，用于控制门控信号。

3. 输出阶段

   此阶段确定什么被视为`h^(t)`（当前状态）以传递到下一层。`z^(o)`是输出门，在`c^(t)`从记忆选择阶段缩放（通过`tanh`函数转换）之前控制此过程。

每一层的输出`y^(t)`是通过将权重与`h^(t)`相乘，并将乘积通过激活函数转换来计算的，类似于 RNN，单元状态`c^(t)`在每一层结束时传递到下一层。

## 8.4.5 门控循环单元 (GRU)

### 8.4.5.1 什么是 GRU？

门控循环单元 (GRU) 可以被视为一种类似 LSTM 的 RNN，但用于管理反向传播梯度问题 (Chung et al. 2014; Dey and Salem 2017)。2014 年提出的 GRU 和 1997 年提出的 LSTM 在许多情况下具有相似的性能，但由于计算简单且结果与后者相当，前者经常被使用。

GRU 的输入和输出结构类似于 RNN。有输入`x^(t)`和`h^(t-1)`，包含前一个节点的相关信息。当前输出`y^(t)`和`h^(t)`是通过组合`x^(t)`和`h^(t-1)`计算得出的。GRU 架构如图 8.16 所示。

![images/533412_1_En_8_Chapter/533412_1_En_8_Fig16_HTML.png](img/533412_1_En_8_Fig16_HTML.png)

图 8.16

GRU 的通用架构

### 8.4.5.2 GRU 内部架构

`r`是重置门，`z`是更新门。它们与来自前一个节点的输入`x^(t)`和隐藏状态`h^(t-1)`拼接，并将结果与权重相乘，如图 8.17 所示。

![images/533412_1_En_8_Chapter/533412_1_En_8_Fig17_HTML.png](img/533412_1_En_8_Fig17_HTML.png)

图 8.17

GRU 的重置门和更新门

当门控信号可用时，应用`r`重置门以获得重置后的数据`h^(t-1) = h^(t-1)er`，将`h^(t-1)`与`x^(t)`拼接，并应用 tanh 函数生成范围在 (−1, 1) 内的数据，如图 8.18 所示。

![images/533412_1_En_8_Chapter/533412_1_En_8_Fig18_HTML.png](img/533412_1_En_8_Fig18_HTML.png)

图 8.18

`h`的计算

此时，`h^(′)`包含当前输入`x^(t)`，其选择记忆阶段类似于 LSTM。

最后，更新记忆阶段是最关键的步骤，其中遗忘和记忆步骤同时执行。先前获得的门`z`应用如下：

![images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ5.png](img/533412_1_En_8_Chapter_TeX_Equ5.png)(8.5)

其中`z`（门控信号）在 0–1 范围内。如果它接近 1 或 0，则分别表示保留或遗忘更多数据。

`(1-z) ⊙ h^(t-1)`表示有选择地遗忘原始隐藏状态。`(1-z)`被视为遗忘门，用于遗忘`h^(t-1)`的不重要信息。

`z ⊙ h^′`表示当前节点的`h^′`记忆选择信息。与`(1-z)`类似，它将遗忘`h^(′)`的不重要信息，或被视为选择性的`h^′`信息。

`h^(t) = (1-z) ⊙ h^(t-1) + z ⊙ h^′`是用于遗忘从传递下来的`h^(t-1)`信息并添加来自当前节点的信息的计算。

值得注意的是，遗忘`z`和选择`(1-z)`因子是关联的，这意味着它将有选择地遗忘传递进来的信息。当权重`z`被遗忘时，它将应用`h^′`中的权重来配置`(1-z)`使其保持恒定状态。

GRU 的输入和输出结构类似于 RNN，其内部概念类似于 LSTM。与 LSTM 相比，GRU 少一个内部门，参数更少，但可以以更少的时间和计算资源实现相当的满意结果。GRU 计算模块如图 8.19 所示。

![images/533412_1_En_8_Chapter/533412_1_En_8_Fig19_HTML.png](img/533412_1_En_8_Fig19_HTML.png)

图 8.19

GRU 的计算模块

## 8.4.6 双向循环神经网络 (BRNNs)

### 8.4.6.1 什么是 BRNN？

双向循环神经网络 (BRNN) 是一种具有两个方向 RNN 层的类型 (Singh et al. 2016)。它将先前和后续的信息输出连接起来，以对 RNN 和 LSTM 进行推理，从而拥有来自前一个的信息。例如，在文本摘要中，仅考虑来自先前内容的信息是不够的，有时还需要后续文本信息来预测句子中的单词。BRNN 就是为处理这些情况而提出的。

BRNN 由两个相互叠加的 RNN 组成。输出由两个 RNN 状态共同生成。BRNN 结构如图 8.20 所示。

![images/533412_1_En_8_Chapter/533412_1_En_8_Fig20_HTML.png](img/533412_1_En_8_Fig20_HTML.png)

图 8.20

BRNN 的结构

BRNN 训练过程如下：

1. 从时间步`1`到时间步`T`开始前向传播，计算隐藏层的输出并在每个时间步保存，
2. 从时间步`T`进行到时间步`t`，以计算反向隐藏层输出并在每个时间步保存，
3. 在从正向和反向方向计算所有输入时刻后，根据正向和反向隐藏层获得每个时刻的最终输出。

## 8.5 Transformer 技术

### 8.5.1 什么是 Transformer？

`Transformer`是一种基于注意力机制的网络，不包含循环和卷积单元（Vaswani 等人 2017）。Transformer 和 LSTM 具有不同的训练过程。LSTM 是串行和迭代的；在处理前一个词之前无法继续，而 Transformer 是并行的，这意味着所有词同时被训练以提高计算效率。Transformer 系统结构如图 8.21 所示。![](img/533412_1_En_8_Fig21_HTML.png)

图 8.21

Transformer 架构

### 8.5.2 Transformer 架构

Transformer 模型有两个部分：(1) 编码器和 (2) 解码器。语言序列作为输入被提取，编码器将其映射到隐藏层，解码器将隐藏层逆向映射为输出序列。

#### 8.5.2.1 编码器

Transformer 中有六个相同的编码器层，每个编码器层包含两个子层：(1) 自注意力和 (2) 前馈。自注意力层是第一个子层，用于执行注意力机制，一个简单的全连接前馈网络是第二个子层。每个子层之后都遵循一个残差连接和层归一化。编码器层架构如图 8.22 所示。![](img/533412_1_En_8_Fig22_HTML.png)

图 8.22

编码器层架构

#### 8.5.2.2 解码器

Transformer 中有 6 个相同的编码器层。除了与每个编码层相同的两个子层外，解码器还添加了第三个子层来执行多头注意力，以上一个编码器层的输出作为输入。所有子层都顺序使用残差连接和层归一化，这与编码器相同。解码器的自注意力通过掩码进行修改，以确保位置的推断只能使用来自已知位置的信息，或者换句话说，其之前位置的信息。

### 8.5.3 深入编码器

#### 8.5.3.1 位置编码

由于 Transformer 没有迭代过程，必须提供每个词的位置信息，以确保它能够识别语言中的位置关系。应用`sin`和`cos`函数的线性变换来为模型提供位置信息，公式如下：![$$ \mathrm{PE}\left(\mathrm{pos},2i\right)=\sin \left(\mathrm{pos}/10,{000}^{2i/{d}_{\mathrm{model}}}\right) $$](img/533412_1_En_8_Chapter_TeX_Equa.png)![$$ \mathrm{PE}\left(\mathrm{pos},2i+1\right)=\cos \left(\mathrm{pos}/10,{000}^{2i/{d}_{\mathrm{model}}}\right) $$](img/533412_1_En_8_Chapter_TeX_Equ6.png)(8.6)其中`pos`表示词在句子中的位置，`i`表示词向量的维度编号，`d_model`表示嵌入维度的值。存在一组公式，例如集合 0、1 或 2、3 分别用上述求和函数处理。随着维度编号的增加，周期性变化适度，以生成包含位置信息的纹理。

#### 8.5.3.2 自注意力机制

对于输入句子，每个词的词向量通过词嵌入获得，所有词的位置向量通过位置编码以相同维度获得，可以直接相加以获得真实的向量表示。第`i`个词的向量写为`x[i]`，`X`是由所有词向量组合而成的输入矩阵。第`i`行指的是第`i`个词向量。

`W[Q]`、`W[K]`、`W[V]`是定义的矩阵，用于与`X`执行三个线性变换，分别生成三个矩阵`Q`（查询）、`K`（键）和`V`（值）。![$$ \mathrm{Q}=X\cdot {W}_{\mathrm{Q}} $$](img/533412_1_En_8_Chapter_TeX_Equb.png)![$$ K=X\cdot {W}_K $$](img/533412_1_En_8_Chapter_TeX_Equc.png)![$$ V=X\cdot {W}_V $$](img/533412_1_En_8_Chapter_TeX_Equ7.png)(8.7)注意力机制计算可以描述为：![$$ \mathrm{Attention}\left(Q,K,V\right)=\mathrm{softmax}\left(\frac{Q{K}^T}{\sqrt{d_k}}\right)V $$](img/533412_1_En_8_Chapter_TeX_Equ8.png)(8.8)

点积通过将查询`Q`乘以键`K`来计算，将结果除以 ![$$ \sqrt{d_k} $$](img/533412_1_En_8_Chapter_TeX_IEq1.png) ，并应用 softmax 函数以获得值分数`V`。

#### 8.5.3.3 多头注意力

先前定义的`Q`、`K`、`V`集合允许一个词使用相关词的信息。多个`Q`、`K`、`V`定义组可以使一个词在不同位置表示子空间，计算过程相同，只是线性变换的矩阵从一组（`W[Q]`、`W[K]`、`W[V]`）变为多组 ![$$ \left({\mathrm{W}}_{\mathrm{Q}}⁰,{\mathrm{W}}_{\mathrm{K}}⁰,{\mathrm{W}}_{\mathrm{V}}⁰\right) $$](img/533412_1_En_8_Chapter_TeX_IEq2.png) , ![$$ \left({\mathrm{W}}_{\mathrm{Q}}¹,{\mathrm{W}}_{\mathrm{K}}¹,{\mathrm{W}}_{\mathrm{V}}¹\right) $$](img/533412_1_En_8_Chapter_TeX_IEq3.png) ... 如公式所示：![$$ \mathrm{MultiHead}\;\left(Q,K,V\right)=\mathrm{Concat}\;\left(\mathrm{head}1,\dots, \mathrm{head}\ h\right)\cdot WO $$](img/533412_1_En_8_Chapter_TeX_Equd.png)其中![$$ head\;i= Attention\left(X{W}_Q^i,X{W}_K^i,X{W}_V^i\right) $$](img/533412_1_En_8_Chapter_TeX_Equ9.png)(8.9)其中`W[O]`是拼接结果的权重。将输入与一个子层（例如自注意力层）相加以生成残差连接，公式如下：![$$ {X}_{\mathrm{attention}}={X}_{\mathrm{embedding}}+\mathrm{Attention}\;\left(Q,K,V\right) $$](img/533412_1_En_8_Chapter_TeX_Equ10.png)(8.10)

#### 8.5.3.4 注意力子层的层归一化

层归一化是为了独立地标准化隐藏层的分布，以有效改善收敛和训练过程。![$$ {X}_{\mathrm{attention}}=\mathrm{LayerNorm}\left({X}_{\mathrm{attention}}\right) $$](img/533412_1_En_8_Chapter_TeX_Equ11.png)(8.11)

#### 8.5.3.5 前馈层

它是一个带有激活函数（即`ReLU`）的两层线性映射。![$$ {X}_{\mathrm{hidden}}=\mathrm{Linear}\left( ReLU\left(\mathrm{Linear}\;\left({X}_{\mathrm{attention}}\right)\right)\right) $$](img/533412_1_En_8_Chapter_TeX_Eque.png)随后是残差连接和层归一化方案：![$$ {X}_{\mathrm{hidden}}={X}_{\mathrm{attention}}+{X}_{\mathrm{hidden}} $$](img/533412_1_En_8_Chapter_TeX_Equf.png)![$$ {X}_{\mathrm{hidden}}=\mathrm{LayerNorm}\left({X}_{\mathrm{hidden}}\right) $$](img/533412_1_En_8_Chapter_TeX_Equ12.png)(8.12)

## 8.6 BERT

### 8.6.1 什么是 BERT？

BERT 是一个语言表示的预训练模型，称为来自 Transformer 的双向编码器表示（Devlin 等人 2018）。它使用`MLM`（掩码语言模型）来生成深度双向语言表示，而不是传统的单向模型或连接两个单向模型来预训练语言。

### 8.6.2 BERT 的架构

BERT 模型此前通过从左到右或从右到左的语言模型进行预训练，这种单向特性限制了模型结构只能获取单向的上下文信息和表征倾向。BERT 在预训练阶段采用了 MLM（掩码语言模型）和深层双向 Transformer 来构建整个模型，其生成的表征整合了左右两侧的内容信息。BERT 的系统架构如图 8.23 所示。![](img/533412_1_En_8_Fig23_HTML.png)

图 8.23

BERT 的系统架构

### 8.6.3 BERT 的训练
