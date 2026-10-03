
源语言中的句子表示为`s_i, 1 <= i <= I`，目标语言中的句子表示为`t_i, 1 <= i <= J`。`D(i, j)`是句子`s_1, s_2, ..., s_i`和`t_1, t_2, ..., t_j`之间的最小距离，`d(source_1, target_1; source_2, target_2)`是句子之间的距离函数。该算法通过插入、删除、替换、扩展、收缩或合并，识别出六种可能的对齐情况。它们由以下公式表示：

```
D(i,j) = min(
    D(i,j - 1) + d(0,t_j ;0,0),
    D(i - 1,j) + d(s_i ,0;0,0),
    D(i - 1,j - 1) + d(s_i ,t_j ;0,0),
    D(i - 1,j - 2) + d(s_i ,t_j ;0,t_{j - 1}),
    D(i - 2,j - 1) + d(s_i ,t_j ;s_{i - 1} ,0),
    D(i - 2,j - 2) + d(s_i ,t_j ;s_{i - 1}, t_{j - 1})
)
```

距离函数定义为`- log P(alignment | delta)`，其中

```
delta = (l_2 - l_1 * c) / sqrt(l_1 * s²)
```

`l_1`和`l_2`是所考虑句子的长度，`c`是目标语言`L_1`中每个字符在源语言`L_2`中对应的平均字符数，`s²`是其方差。Gale 和 Church (1993) 发现，对于法语-英语对，`c`的值为 1.06，对于德语-英语对为 1.1。这意味着法语和德语文本比其英语对应文本更长：法语长 6%，德语长 10%。他们发现德语-英语的`s² = 7.3`，法语-英语的`s² = 5.6`。

利用贝叶斯定理，我们可以推导出一个新的距离函数：

```
- log P(delta | alignment) - log P(alignment)
```

Gale 和 Church (1993) 使用以下数值估算了他们六种可能对齐的概率`P(alignment)`：替换 1–1：0.89，删除和替换 0–1 或 1–0：0.0099，扩展和收缩 2–1 或 1–2：0.089，合并 2–2：0.011。他们将`P(delta | alignment)`重写为`2(1 - P(|delta|))`，这可以从统计表中计算得出。详见 Gale 和 Church 的原始文章。

单词和短语的对齐使用类似的技术，然而，它更为复杂。图 17.1 和 17.2 展示了 Brown 等人 (1993) 的对齐示例。

![图 17.1](img/116925_3_En_17_Fig1_HTML.png)

插图表示将一行文本翻译成另一种语言。该行文本为：And the program has been implemented. 每个单词的翻译形式在底部标出。

**图 17.1**

对齐。引自 Brown 等人 (1993)

![图 17.2](img/116925_3_En_17_Fig2_HTML.png)

一幅插图展示了将一行文本翻译成另一种语言的过程。该行文本为“穷人没有任何钱”。每个单词的翻译形式在底部标出。

**图 17.2**

一种通用对齐方式。改编自 Brown 等人 (1993)

## 17.3 编码器-解码器架构

在第 14 章 *词性与序列标注*、第 15 章 *自注意力与 Transformer* 以及第 16 章 *预训练编码器：BERT 语言模型* 中，我们看到了为单词序列标注标签序列（词性、短语块或命名实体）的技术。那么，为什么不尝试用目标语言的单词来替换这些标签呢？不幸的是，这个想法行不通，因为大多数语言对的序列长度不同。

编码器-解码器架构是一种将一个序列转换为另一个序列的技术，它对序列长度没有这样的约束。我们在第 10.8 节中看到，使用语言模型，可以从一个种子符号（一个单词或一个字符）生成一个序列。使用自回归技术，在第 *i* 步，生成器根据步骤`1, ..., i-1`的结果输出一个符号：

```
generator(y_1, y_2, ..., y_{i-1}) = y_i.
```

`y_i`符号被添加到输入中，然后重复生成过程，直到满足结束条件。我们还在第 16 章 *预训练编码器：BERT 语言模型* 中看到，编码器 Transformer 可以构建其输入的语义表示。Transformer 由两个相似的组件组成：一个类似于第 15 章 *自注意力与 Transformer* 中的编码器，以及一个解码器，它们组合在一起执行序列到序列的转换：

1. 编码器使用语言模型构建输入序列`(x_1, x_2, ..., x_n)`的表示。Vaswani 等人 (2017) 将此表示称为记忆`M`，

```
encoder(x_1, x_2, ..., x_n) = M;
```

2. 解码器配备了一个类似的语言模型，使用`M`和起始符号`<s>`作为第一个输入来生成目标序列。在每一步，解码器根据先前输入和上一个输出的连接生成一个新的输出符号。除了标记序列开始的标签外，它还使用第二个标签来指示停止，`</s>`：

```
decoder(M, <s>) = y'_1,
decoder(M, <s>, y'_1) = y'_2,
decoder(M, <s>, y'_1, y'_2) = y'_3,
...
decoder(M, <s>, y'_1, y'_2, ..., y'_{p-1}) = y'_p,
decoder(M, <s>, y'_1, y'_2, ..., y'_{p-1}, y'_p) = </s>.
```

对于英语和法语的两个字符源序列和目标序列：

源序列：('H', 'e', 'l', 'l', 'o')

目标序列：('B', 'o', 'n', 'j', 'o', 'u', 'r')

我们首先编码源序列 *Hello*：

```
encoder(H, e, l, l, o) = M;
```

然后，使用`M`并从`<s>`开始，迭代地解码目标序列：

```
decoder(M, <s>) = B,
decoder(M, <s>, B) = o,
decoder(M, <s>, B, o) = n,
...
decoder(M, <s>, B, o, n, j, o, u) = r,
decoder(M, <s>, B, o, n, j, o, u, r) = </s>,
```

其中`</s>`停止生成。实际上，我们简化了解码器的输出，因为它是一个向量。为了完整起见，我们需要一个线性层将其映射到字符预测。图 17.3 总结了这个架构。

![](img/116925_3_En_17_Fig3_HTML.png)

一个框图展示了编码器-解码器架构。左侧描绘了从嵌入层到编码器的流程。右侧表示通过嵌入层、解码器以及另外两层后获得输出的流程。它代表了从编码器到解码器的流程。

**图 17.3**

编码器-解码器架构

## 17.4 编码器-解码器 Transformer

在第 15 章 *自注意力与 Transformer* 中，我们看到了带有前馈网络的多头注意力编码器架构；在第 16 章 *预训练编码器：BERT 语言模型* 中，我们看到了如何将其预训练为大型语言模型，并用于分类、序列标注和问答。图 17.4 现在展示了完整的 Transformer 架构，它由左侧的编码器和右侧的解码器组成。

![](img/116925_3_En_17_Fig4_HTML.png)

一个流程图描绘了输入嵌入经过多层多头注意力、加法与归一化以及前馈网络，然后经过线性层和 softmax 层，最终获得输出概率的过程。

**图 17.4**

由 *N* 个相同的编码器层（左）和 *N* 个解码器层（右）组成的 Transformer。改编自 Vaswani 等人 (2017)

解码器也建立在多头注意力的基础上，但略有不同：它的第一个注意力模块使用掩码使其成为自回归的，第二个注意力模块则合并源序列和目标序列，以便解码器中的序列位置可以关注编码器中的位置。我们现在来描述这些差异。

### 17.4.1 掩码注意力

正如我们之前提到的，Vaswani 等人（2017）首次将编码器-解码器 Transformer 应用于翻译任务。在图 17.4 中，输入和输出对应于源语言和目标语言对。移位后的输出仅仅是目标序列加上一个起始符号`<s>`，用于初始化解码过程：

$$

\displaystyle \begin{aligned} \displaystyle \begin{array}{cccccccccrcccccccc} &amp;&amp;&amp;&amp;&amp;&amp;&amp;&amp;&amp;\mathbf{Output:}&amp;\mathtt{B}&amp;\mathtt{o}&amp;\mathtt{n}&amp;\mathtt{j}&amp;\mathtt{o}&amp;\mathtt{u}&amp;\mathtt{r}&amp;\mathtt{\textless /s\textgreater }\\ &amp;&amp;&amp;&amp;&amp;&amp;&amp;&amp;&amp;&amp;\uparrow&amp;\uparrow&amp;\uparrow&amp;\uparrow&amp;\uparrow&amp;\uparrow&amp;\uparrow&amp;\uparrow\\ \mathbf{Input:} &amp;\mathtt{\textless s\textgreater }&amp;\mathtt{H}&amp;\mathtt{e}&amp;\mathtt{l}&amp;\mathtt{l}&amp;\mathtt{o}&amp;\mathtt{\textless /s\textgreater }&amp;~&amp;\mathbf{Shifted\ output:}&amp;\mathtt{\textless s\textgreater }&amp;\mathtt{B} &amp;\mathtt{o}&amp;\mathtt{n}&amp;\mathtt{j}&amp;\mathtt{o}&amp;\mathtt{u}&amp;\mathtt{r}\\ \end{array} \end{aligned}

$$

在翻译一个序列时，源序列是预先已知的，而目标序列则是一次解码一个符号（可以是词、子词或字符）。这与我们训练模型时的数据集格式不符，因为正如我们之前描述的，注意力函数可以完全访问源序列和目标序列对。为了在预测时获得相同的信息，在解码序列的第*i*个位置，解码器堆栈应该只关注其之前的符号。

因此，Vaswani 等人（2017）修改了注意力层，并添加了一个掩码来指示需要关注的位置。实际上，我们向`QK^T`添加一个严格上三角矩阵`U_{-∞}`，该矩阵填充了`-∞`值，这样 softmax 函数就会将超过*i*位置的注意力权重设置为 0：

$$

\text{MaskedAttention}(Q, K, V, U_{-\infty}) = \text{softmax}\left (\frac{QK^\intercal}{\sqrt{d_k}} + U_{-\infty}\right ) V.

$$

让我们修改第 15.2.5 节中的`attention()`函数，以包含这个`U_{-∞}`矩阵。我们首先使用以下函数创建一个掩码，其大小参数对应于序列长度：

```python
def attn_mask(size):
    U = torch.empty(size, size).fill_(float('-inf'))
    return torch.triu(U, diagonal=1)
```

该函数用`-∞`值填充一个方阵，并使用`torch.triu()`将下三角部分设置为 0：

```python
>>> attn_mask(5)
tensor([[0., -inf, -inf, -inf, -inf],
        [0., 0., -inf, -inf, -inf],
        [0., 0., 0., -inf, -inf],
        [0., 0., 0., 0., -inf],
        [0., 0., 0., 0., 0.]])
```

然后我们修改注意力函数，将掩码添加到`QK^T`中：

```python
def attention_masked(Q, K, V, U):
    d_k = K.size(dim=-1)
    attn_weights = F.softmax(Q @ K.T/math.sqrt(d_k)
                             + U, dim=-1)
    attn_output = attn_weights @ V
    return attn_output, attn_weights
```

我们现在可以使用第 15 章 *自注意力与 Transformer* 中的句子 *I must go back to my ship and to my crew* 重复实验，并计算注意力权重。我们看到，虽然图 15.4 中的初始权重考虑了整个句子，但图 17.5 中的掩码权重只考虑了过去的单词。当权重与`V`矩阵相乘时，单词 *I* 保持其初始嵌入向量；*must* 的嵌入向量是其原始向量与 *I* 的向量的加权和；对于 *go*，它将是其自身、*I* 和 *must* 的向量的加权和，依此类推。

![掩码自注意力权重。此表使用在 Wikipedia 2014 和 Gigaword 5 上训练的 GloVe 50d 向量。与图 15.4 中的结果进行比较](img/116925_3_En_17_Fig5_HTML.png)

一个包含 11 行和 11 列的表格，包含一组十进制数和 0 值。行和列标题用一行文本中的单词标记。文本内容为：I must go back to my ship and to my crew。0 值被突出显示。

**图 17.5**

掩码自注意力权重。此表使用在 Wikipedia 2014 和 Gigaword 5 上训练的 GloVe 50d 向量。与图 15.4 中的结果进行比较

### 17.4.2 交叉注意力

在神经机器翻译的早期，Bahdanau 等人（2015）表明，编码器-解码器架构受益于解码器关注编码序列的所有位置。这正是图 17.4 中解码器第二个注意力层的目的，它接收记忆（即输入的编码值）作为输入，并与解码器第一个注意力的结果相结合。在此操作中，记忆提供键和值，`K_enc`和`V_enc`，而解码器提供查询，`Q_dec`：

$$

\text{softmax}\left (\frac{Q_{\text{dec}}K_{\text{enc}}^\intercal}{\sqrt{d_k}}\right )V_{\text{enc}}.

$$

该操作不再是自注意力，而是交叉注意力，因为它涉及源序列和目标序列。

在这个第二个多头注意力操作中，矩阵大小不同，这可能会令人困惑。让我们用单头注意力来详细说明计算过程，此时`d_k`被设置为嵌入的维度`d_model`。我们有三个矩阵，其中两个来自编码器且相同，`K_enc = V_enc = M`，一个来自解码器，`Q_dec`。我们检查它们的尺寸是否与矩阵乘法兼容：

* 一个包含*n*个标记或符号的源输入序列，例如`(H, e, l, l, o)`，产生一个大小为`n × d_model`的编码器输出`M`；

* 一个包含*p*个标记的目标输入序列，例如`(<s>, B, o, n, j, o, u, r)`，产生一个大小为`p × d_model`的矩阵。这也是经过掩码注意力层后`Q_enc`的大小。

暂且不考虑交叉注意力层输入端的三个线性函数，我们有：

![$$\displaystyle \begin{aligned} \text{CrossAttention}(Q, M) = \text{softmax}\left (\frac{Q_{\text{dec}}M^\intercal}{\sqrt{d_{\text{model}}}}\right )M. \end{aligned}$$](img/116925_3_En_17_Chapter_TeX_Equl.png)

乘积`Q_dec M^T`的尺寸为`p × n`，softmax 函数不会改变其尺寸，将其与`M`相乘后，我们得到`p × d_model`。这证实了解码器目标输入序列的长度（图 17.4 右下角）与 transformer 输出序列的长度（图右上角）是相同的：`p`个 token。

除了交叉注意力创建的连接外，transformer 还在输入、输出和解码器的最后一个线性层之间共享嵌入矩阵。

### 17.4.3 评估翻译

Vaswani 等人（2017）分别在 3600 万和 450 万的英法和英德句子对上训练了他们的 transformer。对于两者，他们都使用了子词分词，法语使用 WordPiece，德语使用 BPE。这使他们能够将 token 数量分别限制在 32,000 和 37,000。
