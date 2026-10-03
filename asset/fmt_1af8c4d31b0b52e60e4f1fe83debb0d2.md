
其中`${\mathbf {x}}_j$`是索引`j`处的输入，`K`是指示函数的数量。`${\mathbf {x}}_j$`可以简单地是索引`j`处的单词，或者是围绕`$x_j$`的一个词窗口。一个指示函数可以是三元组`$(y_{i-1}, y_j, x_i)$`，例如标签 Outside 和 Begin 以及单词`the`，或者更简单地，是二元组`$(y_{i-1}, y_j)$`和`$(y_j, x_i)$`。

对于整个序列，我们有：

```math
\prod_{j=1}^{N} \exp \sum_{i = 1}^{K} w_i f_i(y_{j-1}, y_{j}, {\mathbf{x}}_j)
```

我们像上面一样对其进行归一化：

```math
P(\mathbf{y}|\mathbf{x})= \frac{ \displaystyle{\prod_{j=1}^{N} \exp \sum_{i = 1}^{K} w_i f_i(y_{j-1}, y_{j}, {\mathbf{x}}_j)}}{\displaystyle{\sum_{\mathbf{y}' \in Y} \prod_{j=1}^{N} \exp \sum_{i = 1}^{K} w_i f_i(y^{\prime}_{j-1}, y^{\prime}_{j}, {\mathbf{x}}_j)}}
```

### 14.12.3 预测序列

在预测步骤中，最优序列由以下公式给出：

```math
\mathop{\arg \max}\limits_{\mathbf{y}} \sum_{j=1}^{N} \sum_{i = 1}^{K} w_i f_i(y_{j-1}, y_{j}, {\mathbf{x}}_j)
```

其中我们省略了分母，因为它对所有序列都是相同的，同时也省略了指数运算。

然而，我们无法预先知道`$\mathbf {y}$`。我们可以使用暴力方法：生成所有可能的序列并保留概率最高的那个，从而得到最佳的标签序列。当然，这种方法无法扩展，我们需要转而使用维特比搜索，如第 13.​4.​3 节所述。

### 14.12.4 在 LSTM 网络中添加 CRF 层

在处理实际应用时，潜在的指示函数数量可能非常大，使得它们的选择相当棘手。为了解决这个问题，我们将遵循 Lample 等人 (2016) 的方法及其用于命名实体识别的序列标注器实现。这些作者提出了一种流水线架构，他们在双向 LSTM 上添加了一个 CRF 层。在这个模型中，

1. 输入由一系列词嵌入或词嵌入与字符组成。作者使用 skipgram 算法来推导词嵌入，详见第 11.​9.​4 节；
2. 嵌入被传递到一个双向 LSTM 层；
3. LSTM 的输出被传递到一个线性层，产生一系列标签预测。在序列的索引`i`处，每个可能的标签都与一个 logit 相关联。我们可以将这些 logit 与概率联系起来。我们只需要对它们应用 softmax 函数；
4. 预测最终被传递到一个 CRF 层。该层使用一组仅限于二元输出转换以及 LSTM 输出与输出对的指示函数。

给定一个词序列作为输入：

```math
\displaystyle \begin{aligned} \mathbf{x} = (x_1, x_2, ..., x_N), \end{aligned}
```

Lample 等人（2016）定义了预测标签序列的得分：

```math
\displaystyle \begin{aligned} \mathbf{y} = (y_1, y_2, ..., y_N) \end{aligned}
```

为

```math
\displaystyle \begin{aligned} Score(\mathbf{x}, \mathbf{y}) = \sum_{i=0}^N a_{y_i, y_{i+1}}+ \sum_{i=1}^N P_{i,y_i}, \end{aligned}
```

其中`$a_{i,j}$`是从标签`i`到标签`j`的转移得分，`$P_{i,y_i}$`是从 LSTM 获得的序列中索引`i`处标签`$y_i$`的 logit。后一项被称为发射得分。

条件概率为：

```math
\displaystyle \begin{aligned} P(\mathbf{y}|\mathbf{x}) = \frac{\exp Score(\mathbf{x},\mathbf{y})}{\sum_{\mathbf{y'} \in Y} \exp Score(\mathbf{x}, \mathbf{y'})} \end{aligned}
```

或使用对数：

```math
\displaystyle \begin{aligned} \log P(\mathbf{y}|\mathbf{x}) = Score(\mathbf{x},\mathbf{y}) - \log \sum_{\mathbf{y'} \in Y} \exp Score(\mathbf{x}, \mathbf{y'}). \end{aligned}
```

要拟合一个 CRF 模型，我们需要一个标注语料库，从中提取`X`和`Y`矩阵。与逻辑回归类似，我们最大化观测序列的对数似然（或最小化负对数似然）。我们通过梯度下降找到最优的 CRF 和 LSTM 权重。

截至今天，PyTorch 没有内置的 CRF 模块。然而，PyTorch 文档提供了一个关于如何为命名实体识别实现 CRF 的优秀教程^(⁴⁹)（Guthrie 2023）。示例程序使用的符号与 Lample 等人（2016）中的符号接近。

在 LSTM 上添加一个 CRF 层，Lample 等人（2016）报告在 CoNLL 2003 数据集的英语部分得分为 90.20，当在输入中包含字符时甚至达到 90.94。

## 14.13 分词

序列标注在另一个完全不同主题上的应用是分词。我们已经在第 9.​2.​4 节看到，我们可以使用分类器来对文本进行分词。这里我们将描述 Shao 等人（2018）提出的一种使用循环网络的技术。

数据集由序列对组成，其中输入是句子的原始字符，输出是标记单词及其边界的标签。Shao 等人（2018）将字符与第 14.10.3 节中的 BIOES 标签对齐，其中 B 是标记的开始，E 是结束，I 是标记内可能的字符，S 是单字符标记。他们还使用 X 标签来标记分隔符，主要是空格，如下面这个从他们论文中节选的例子：

| 字符 | On considère qu’environ 50 000 Allemands du Wartheland ont péri. |
| --- | --- |
| 标签 | BEXBIIIIIIIEXBIEBIIIIIEXBIIIIEXBIIIIIIIEXB̄ĒXBIIIIIIIIEXBIEXBIIES |

Shao 等人（2018）使用来自 Universal Dependencies 的语料库来构建训练集。他们从未经处理的句子及其 CoNLL-U 格式（第 12.​3 节）的分词中创建输入和输出序列。该模型包括：

1. 一个嵌入层，其中嵌入表示当前字符。对于亚洲语言，嵌入是当前字符、当前字符与前一个字符的二元组以及与两个相邻字符的三元组的拼接。我们可以将其与我们在第 11.​10 节看到的内容联系起来，这里是使用循环网络；
2. 双向门控循环单元（GRU），这是 LSTM 架构的一个更简单的变体，以及
3. 一个 CRF 层。

一旦训练完成，将模型应用于字符序列使我们能够从标签中提取标记：这些只是输出字符串中所有匹配 BI*E 和 S 模式的标记。对于上面的例子，这对应于`On`、`considère`、`qu’`、`environ`、`50 000`、`Allemands`、`du`、`Wartheland`、`ont`、`péri`以及结束句子的句号。请注意，空格分词器会错误地将多词`qu’environ`以及数字`50 000`进行分词。

`B̄`和![](img/116925_3_En_14_Figaaa_HTML.png)

标签是 B 和 E 的变体。在句子中，它们意味着单词`du`应该进一步转换为`de`和`le`，如第 14.3 节和表 14.3 所示。由于这些转换在法语中总体上是明确的，作者使用字典来处理它们。

Shao 等人（2018）在他们论文发表时报告了最佳的分词性能。他们的模型也可以扩展到句子分割。

## 14.14 延伸阅读

词性标注在语言处理中有着悠久的历史。Brill 的程序标志着一个突破，当时他应用了从标注语料库中归纳出的规则的符号技术。Roche 和 Schabes（1995）使用转换器对他的标注器进行了显著的优化。

我们在本章看到的线性分类器构成了另一条高效的工具线。Ratnaparkhi（1996）是使用逻辑回归的早期例子。除了局部分类外，Ratnaparkhi 还优化了完整的词性序列。他将每次标注操作的输出概率相乘，并搜索标签序列，使得乘积：

```math
\displaystyle \begin{aligned} \hat {T} = \mathop{\arg \max}\limits_{t_1, t_2, t_3, ..., t_n} \prod_{i = 1}^{n} P(t_i|w_{i-2}, w_{i -1}, w_i, w_{i+1}, w_{i+2}, t_{i-2}, t_{i-1}, t_{i-1}) \end{aligned}
```

达到最大值。Ratnaparkhi 应用了束搜索来找到最优序列。

组检测和命名实体识别的发展主要由应用驱动，而不考虑特定的语言框架。这与当时语言处理的许多其他领域形成了显著差异。由于所涉及方法的简单性，部分或浅层解析在 1990 年代引起了相当大的兴趣。

Ramshaw 和 Marcus (1995) 创建了 IOB 标注集，并改编了 Brill (1995) 的算法，以从标注语料库中学习规则来检测组块。Kudoh 和 Matsumoto (2000) 应用了基于支持向量机的分类器进行组块检测。条件随机场通常用作循环神经网络的最后一层。Sutton 和 McCallum (2011) 对它们进行了全面描述，包括理论、算法和一些示例。

浅层句法分析是计算自然语言学习（CoNLL）系列会议的主题。每年，CoNLL 会议都会组织一个“共享任务”，提供一个标注好的训练集。参与者可以在此数据集上训练他们的系统，在一个公共测试集上进行评估，并在会议论文集中报告他们的算法描述和结果。1999 年，共享任务专注于名词组块分析；^(⁵⁰) 2000 年扩展到其他组块；^(⁵¹) 2001 年的主题是子句识别；^(⁵²) 而在 2002 年和 2003 年，任务是多语言命名实体识别。^(⁵³)![$${^{,}}$$](img/116925_3_En_14_Chapter_TeX_IEq158.png)^(⁵⁴) CoNLL 的网站和论文集极具价值，因为它们提供了数据集、标注方案、良好的背景文献以及对当前技术水平的清晰认识。

脚注 12345678© 作者，根据 Springer Nature Switzerland AG 2024 的独家许可 P. M. NuguesPython 自然语言处理认知技术[`doi.org/10.1007/978-3-031-57549-5_15`](https://doi.org/10.1007/978-3-031-57549-5_15)

# 15. 自注意力与 Transformer

Pierre M. Nugues^(1 )(1)计算机科学系，隆德大学，隆德，瑞典

继第 8 章 *神经网络* 和第 14 章 *词性与序列标注* 中的前馈网络和循环网络之后，Transformer（Vaswani 等人 2017）是第三种形式的网络（实际上是一种前馈网络）。这种基于注意力概念的架构具有两个称为 *编码器* 和 *解码器* 的双生处理流水线。

## 15.1 Transformer 架构

给定一个长度为 *n* 的输入序列，由维度为 ![$$d_{\text{model}}$$](img/116925_3_En_15_Chapter_TeX_IEq1.png) 的嵌入向量组成，Transformer 的第一部分，即编码器，输出一个长度相同、维度相同的嵌入向量序列。输入嵌入通常表示单词、子词或字符，并且在输出端添加一个分类器后，编码器产生一个等长的标签序列。这种应用对应于第 14 章 *词性与序列标注* 和图 14.​3 中的序列标注。

更准确地说，编码器由 *N* 个相同层的堆栈组成，其中每一层是图 15.1 所示的两个主要组件的流水线：

1. 一个注意力机制，将 *X* 输入向量转换为依赖于上下文的向量；此注意力并行应用，其结果称为头，被拼接形成多头注意力，参见图 15.1 中的粉色块；![](img/116925_3_En_15_Fig1_HTML.png)

   Transformer 架构图。它包含 N 个相同层的堆栈。每一层是 2 个组件的流水线。X 输入向量被转换为依赖于上下文的向量以获得多头注意力，然后传递到前馈网络，产生最终输出 Y。

   图 15.1

   编码器层堆叠 *N* 次。*X* 和 *Y* 矩阵具有相同的大小。根据 Vaswani 等人 (2017)

2. 多头注意力的输出随后被传递到前馈网络以产生最终输出 *Y*，参见图 15.1 中的绿色块。*X* 和 *Y* 矩阵具有相同的大小。

在本章中，我们将从描述注意力机制和 Transformer 的编码器部分开始，并概述如何用 Python 程序实现它们。PyTorch 也内置了注意力和编码器层的模块，可以直接使用。我们将描述它们，因为它们使编程变得容易得多。

我们可以将编码器和解码器作为独立组件使用。在接下来的章节中，我们将描述如何训练编码器 Transformer，然后我们将看到完整的编码器-解码器架构。

## 15.2 自注意力

一旦训练完成，我们在第 11 章 *稠密向量表示* 中看到的词嵌入（无论是 Word2Vec 还是 GloVe）的值，无论其周围的单词如何，都是不可变的。此外，这些嵌入忽略了单词可能的含义。例如，`note` 至少有两个含义，如 *musical note*（音符）和 *taking note*（记下），但只有一个嵌入向量。这种嵌入被称为静态或非上下文相关的。虽然静态嵌入改善了单词相对于独热编码的表示，但它们对上下文的不敏感性也带来了一个明显的局限性。

自注意力是一种机制，它将使我们能够根据上下文改变嵌入向量。我们将通过《奥德赛》第一卷中的这段引文来展示这是如何工作的：

> 我必须回到我的船和我的船员身边。

并比较 `ship` 的嵌入与以下句子中同一单词的嵌入：

> 我们以最具成本效益的方式处理和运送您的订单 [in the most cost-efficient way possible]

摘自 Amazon.com 的商业页面。^(⁵⁵)

### 15.2.1 GloVe 静态嵌入

作为静态嵌入，我们将在本章中使用 GloVe 50 维向量（Pennington 等人 2014）。^(⁵⁶) 我们使用第 14.​7 节中的`read_embeddings()`函数从`glove.6B.50d.txt`文件中读取 GloVe 嵌入，该函数将单词和嵌入存储在字典中。

```python
embedding_file = '/PATH/glove.6B.50d.txt'
embeddings_dict = read_embeddings(embedding_file)
```

我们从句子中创建两个单词列表：

```python
sentence_odyssey = 'I must go back to my ship and to my crew'
sentence_amazon = 'We process and ship your order'
words_o = sentence_odyssey.lower().split()
words_a = sentence_amazon.lower().split()
```

并为《奥德赛》的引文从嵌入字典创建一个 PyTorch 张量 *X*：

```python
def embedding_matrix(words, embeddings_dict):
    X = [embeddings_dict[word] for word in words]
    X = torch.stack(X)
    return X

X = embedding_matrix(words_o, embeddings_dict)
```

`ship`的嵌入是一个 50 坐标的向量，开头为：

![$$\displaystyle \begin{aligned} \mathbf{emb}(ship) = (1.5213, 0.1052, 0.3816, -0.5080, 0.0324, -0.1348, -1.2474, \ldots) \end{aligned}$$](img/116925_3_En_15_Chapter_TeX_Equa.png)

### 15.2.2 使用加权余弦创建上下文相关嵌入

我们在第 11.6 节中已经看到，可以通过两个词`w_i`和`w_j`的嵌入向量`emb(w_i)`和`emb(w_j)`的余弦值来评估它们之间的语义相似度，定义如下：

```
cos(emb(w_i), emb(w_j)) = (emb(w_i) · emb(w_j)) / (||emb(w_i)|| · ||emb(w_j)||)
```

通过自注意力机制，我们将计算句子或序列中所有词对之间的相似度。利用这种相似度，我们就能创建新的嵌入向量，以建模它们之间的相互影响。

实际上，我们使用第 5.6.3 节中的程序来计算这些词对的余弦值。图 15.2 展示了荷马引文中所有嵌入向量对的余弦值。对于给定的词，其周围词的余弦值反映了它们与该词共享意义的程度。例如，`ship`和`crew`这对词的分数为 0.78，这两个词可以说是相关的。

![图 15.2](img/116925_3_En_15_Fig2_HTML.png)

一个表格列出了 12 列和 11 行数据。列标题和第一列依次为 I, must, go, back, to, my, ship, and, to, my, crew。第 7 行被高亮显示。

**图 15.2**
