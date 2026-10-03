

# 如何构建一个开放领域问答系统？

> 原文：[`lilianweng.github.io/posts/2020-10-29-odqa/`](https://lilianweng.github.io/posts/2020-10-29-odqa/)

2020-11-12 更新：添加一个示例，展示使用 OpenAI API（beta）进行闭合书事实问答的示例。

一个能够回答关于事实知识的任何问题的模型可以导致许多有用和实用的应用，例如作为聊天机器人或 AI 助手🤖。在本文中，我们将回顾构建这样一个开放领域问答系统的几种常见方法。

鉴于野外有如此多的论文：

+ 假设我们可以访问一个强大的预训练[语言模型](https://lilianweng.github.io/posts/2019-01-31-lm/)。
+ 我们不在这里讨论如何使用结构化知识库（例如 Freebase，WikiData）。
+ 我们只关注单轮问答，而不是多轮对话式问答。
+ 我们主要关注包含神经网络的问答模型，特别是基于 Transformer 的语言模型。
+ 我承认我错过了很多在 2017-2019 年间专门设计用于问答任务的架构的论文😔

# 什么是开放领域问答？

**开放领域问答（ODQA）**是一种语言任务类型，要求模型以自然语言产生对事实性问题的答案。真实答案是客观的，因此评估模型性能很简单。

例如，

```py
Question: What did Albert Einstein win the Nobel Prize for?
Answer: The law of the photoelectric effect. 
```

“开放领域”部分指的是对于任意提出的事实性问题缺乏相关背景信息。在上述情况下，模型只接受问题作为输入，但没有提供关于“为什么爱因斯坦因相对论未获诺贝尔奖”的文章，其中可能提到“光电效应定律”的术语。当提供问题和上下文时，任务被称为**阅读理解（RC）**。

一个 ODQA 模型可以使用或不使用*外部知识源*（例如维基百科），这两种条件分别称为*开放书*或*闭合书*问答。

在考虑不同类型的开放领域问题时，我喜欢按照[Lewis 等人，2020](https://arxiv.org/abs/2008.02637)的分类，按照难度递增的顺序：

1. 一个模型能够正确地记忆并回答在训练时见过的问题的答案。
2. 一个模型能够在测试时回答新颖的问题，并从训练时见过的答案集中选择一个答案。
3. 一个模型能够回答训练数据集中没有包含答案的新颖问题。

![](img/ef5af34b63b5c143825c6fbb409dea14.png)

图 1。本文讨论的三种框架概述。

## 符号

给定一个问题$x$和一个地面真实答案跨度$y$，包含真实答案的上下文段落被标记为$z \in \mathcal{Z}$，其中$\mathcal{Z}$是一个外部知识语料库。维基百科是这样一个外部知识来源的常见选择。

## QA 数据微调的问题

在我们深入讨论下面许多模型的细节之前，我想指出一个关于使用常见 QA 数据集对模型进行微调的问题，这在几个 ODQA 模型中作为一个微调步骤出现。这可能令人担忧，因为在几个公共 QA 数据集中，训练集和测试集中的问题存在显著重叠。

[Lewis 等人（2020）](https://arxiv.org/abs/2008.02637)（[代码](https://github.com/facebookresearch/QA-Overlap)）发现 58-71%的测试时间答案也出现在某处的训练集中，28-34%的测试集问题在其对应的训练集中有近似重复的释义。在他们的实验中，当从训练集中删除重复或释义问题时，几个模型的表现明显较差。

# 开放式问答：检索器-阅读器

给定一个事实性问题，如果语言模型没有上下文或不足够大以记住训练数据集中存在的上下文，那么猜测正确答案的可能性很小。在开卷考试中，学生可以在回答测试问题时参考外部资源，如笔记和书籍。类似地，ODQA 系统可以与丰富的知识库配对，以识别相关文档作为答案的证据。

我们可以将回答给定问题的过程分解为两个阶段：

1. 在外部知识库中找到相关内容；
2. 处理检索到的内容以*提取*答案。

![](img/31e9dac723bf29e2d59178871b39a297.png)

图 2. 检索器-阅读器问答框架将信息检索与机器阅读理解结合起来。

这样的检索器+阅读器框架最初是由**DrQA**（由[Chen 等人，2017](https://arxiv.org/abs/1704.00051)提出；[代码](https://github.com/facebookresearch/DrQA)）提出的。检索器和阅读器组件可以独立设置和训练，或者进行联合训练端到端。

## 检索器模型

实现检索器的两种流行方法是使用依赖于（1）经典非学习型[TF-IDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf)特征的信息检索（“经典 IR”）或（2）由神经网络生成的文本的密集嵌入向量的密集嵌入向量（“神经 IR”）。

### 经典 IR

**DrQA**（[Chen 等人，2017](https://arxiv.org/abs/1704.00051)）采用了基于[向量空间模型](https://en.wikipedia.org/wiki/Vector_space_model)的高效非学习型搜索引擎。每个查询和文档都被建模为词袋向量，其中每个术语都由 TF-IDF（词频$\times$逆文档频率）加权。

$$ \begin{aligned} \text{tf-idf}(t, d, \mathcal{D}) &= \text{tf}(t, d) \times \text{idf}(t, \mathcal{D}) \\ \text{tf}(t, d) &= \log(1 + \text{freq}(t, d)) \\ \text{idf}(t, \mathcal{D}) &= \log \Big( \frac{\vert\mathcal{D}\vert}{\vert d\in\mathcal{D}: t\in d\vert} \Big) \end{aligned} $$

其中$t$是来自文档$d$的单个词或双词术语，来自文档集合$\mathcal{D}$。$\text{freq}(t, d)$衡量术语$t$在$d$中出现的次数。请注意，这里的词频也包括双词计数，这是非常有帮助的，因为通过双词考虑了局部词序。作为实现的一部分，DrQA 使用无符号 murmur3 哈希将$2^{24}$个 bin 的双词映射。

具体来说，DrQA 将维基百科作为其知识来源，这个选择自那时以来已成为许多 ODQA 研究的默认设置。非机器学习文档检索器在给定问题的情况下返回前$k=5$个最相关的维基百科文章。

**BERTserini**（[Yang 等，2019](https://arxiv.org/abs/1902.01718)）将开源[*Anserini*](https://github.com/castorini/anserini)信息检索工具包与经过微调的预训练 BERT 模型配对作为阅读器。通过`post-v3.0`分支的 Anserini 检索前$k$个文档（$k=10$），将查询视为词袋。检索到的文本段通过[BM25](https://en.wikipedia.org/wiki/Okapi_BM25)进行排名，这是一种经典的基于 TF-IDF 的检索评分函数。在文本粒度对性能的影响方面，他们发现段落检索 > 句子检索 > 文章检索。

![](img/029b4c5dba542aa068e30d1ad6a2b08e.png)

图 3\. BERTserini 架构示意图。（图片来源：[Yang 等，2019](https://arxiv.org/abs/1902.01718)）

*ElasticSearch + BM25*被**多段 BERT**问答模型所使用（[Wang 等，2019](https://arxiv.org/abs/1908.08167)）。他们发现，通过*滑动窗口*将文章分割成长度为 100 个单词的段落可以带来 4%的改进，因为将文档分割成没有重叠的段落可能导致一些接近边界的证据失去有用的上下文。

### 神经信息检索

学习文本的低维表示已有很长的历史，比原始基于术语的向量更密集（[Deerwester 等，1990](http://lsa.colorado.edu/papers/JASIS.lsi.90.pdf); [Yih 等，2011](https://www.aclweb.org/anthology/W11-0329/)）。密集表示可以通过矩阵分解或一些神经网络架构（例如 MLP，LSTM，双向 LSTM 等）学习。当涉及神经网络时，这些方法被称为“神经信息检索”，神经信息检索是检索问题的新类别方法，但不一定比经典信息检索表现更好/更优越（[Lim，2018](https://sigir.org/wp-content/uploads/2019/01/p040.pdf)）。

在许多大规模[通用语言模型](https://lilianweng.github.io/posts/2019-01-31-lm/)取得成功之后，许多问答模型采用以下方法：

$$ h_x = E_x(x)\quad h_z = E_z(z)\quad \text{score}(x, z) = h_x^\top h_z $$

1. 通过将问题$x$和上下文段落$z$的密集表示馈送到语言模型中来提取；
2. 使用这两个表示的点积作为检索分数来排名和选择最相关的段落。

ORQA、REALM 和 DPR 都使用这样一个用于上下文检索的评分函数，将在后续部分中详细描述端到端 QA 模型。

一种极端的方法，由**DenSPI**（“Dense-Sparse Phrase Index”; [Seo et al., 2019](https://arxiv.org/abs/1906.05807)）调查，是在知识语料库中以*短语*级别编码所有文本，然后仅依赖检索器识别最相关的短语作为预测答案。这样，检索器+阅读器流水线仅减少到检索器。当然，索引会更大，检索问题更具挑战性。

DenSPI 引入了一个文档短语的*查询无关*可索引表示。准确地说，它在维基百科离线中编码文本跨度的查询无关表示，并在推理时通过执行最近邻搜索来查找答案。这可以极大地加快推理时间，因为不需要为每个新查询重新编码文档，这通常是读者模型所要求的。

给定一个问题 $x$ 和一组固定的（维基百科）文档，$z_1, \dots, z_K$，每个文档 $z_k$ 包含 $N_k$ 个词，$z_k = \langle z_k^{(1)}, \dots, z_k^{(N_k)}\rangle$。一个 ODQA 模型是一个为每个候选短语跨度 $z_k^{(i:j)}, 1 \leq i \leq j \leq N_k$ 计算得分的函数 $F$，使得真实答案是得分最高的短语：$y = {\arg\max}_{k,i,j} F(x, z_k^{(i:j)})$。

短语表示 $z_k^{(i:j)}$ 结合了密集向量和稀疏向量，$z_k^{(i:j)} = [d_k^{(i:j)}, s_k^{(i:j)}] \in \mathbb{R}^{d^d + d^s}$（注意 $d^d \ll d^s$）：

+ 密集向量 $d_k^{(i:j)}$ 有效地编码了本地*句法*和*语义*线索，就像预训练语言模型所学到的那样。
+ 稀疏向量 $s_k^{(i:j)}$ 在编码精确的*词汇*信息方面表现优异。这个稀疏向量是基于词频的编码。DenSPI 使用与 DrQA 相同的 2-gram 词频，导致高度稀疏的表示（$d^s \approx 16$M）。

密集向量 $d^{(i:j)}$ 进一步分解为三部分，$d^{(i:j)} = [a_i, b_j, c_{ij}] \in \mathbb{R}^{2d^b + 1}$，其中 $2d^b + 1 = d^d$。所有三个组件都是基于微调后的 BERT 表示学习的。

+ 向量 $a_i$ 编码文档中第 $i$ 个词的*起始*位置；
+ 向量 $b_j$ 编码文档中第 $j$ 个词的*结束*位置；
+ 标量 $c_{ij}$ 衡量了起始向量和结束向量之间的*连贯性*，有助于在推理过程中避免非成分短语。

对于所有可能的 $(i,j,k)$ 元组，其中 $j-i < J$，文本跨度嵌入被预先计算并存储为*短语索引*。最大跨度长度 $J$ 是一个预定义的标量常数。

![](img/ac4d275deeb39bc73a001ce0bdc33c29.png)

图 4\. Dense-Sparse Phrase Index（DenSPI）架构示意图。 (图片来源: [Seo et al., 2019](https://arxiv.org/abs/1906.05807))

推理时，问题被映射到相同的向量空间 $x=[d’, s’] \in \mathbb{R}^{d^d + d^s}$，其中密集向量 $d’$ 是从特殊的 `[CLS]` 符号的 BERT 嵌入中提取的。相同的 BERT 模型用于编码问题和短语。最终答案由 $k^*, i^*, j^* = \arg\max x^\top z_k^{(i:j)}$ 预测。

## 读者模型

读者模型学习解决阅读理解任务 — 从给定上下文文档中提取问题的答案。这里我们只讨论使用神经网络进行机器理解的方法。

### 双向 LSTM

**DrQA**的答案检测读者模型（[Chen et al., 2017](https://arxiv.org/abs/1704.00051)）是一个具有隐藏大小为 128 的 3 层双向 LSTM。检索到的维基百科文章的每个相关段落都被编码为特征向量序列，$\{\tilde{\mathbf{z}}_1, \dots, \tilde{\mathbf{z}}_m \}$。每个特征向量 $\hat{\mathbf{z}}_i \in \mathbb{R}^{d_z}$ 预计能够捕获围绕一个标记 $z_i$ 的有用上下文信息。该特征包括几类特征：

1. 词嵌入：从 800B Web 爬取数据训练的 300d [Glove](https://lilianweng.github.io/posts/2017-10-15-word-embedding/#glove-global-vectors)词嵌入，$f_\text{embed} = E_g(z_i)$。
2. 精确匹配：一个词 $z_i$ 是否出现在问题 $x$ 中，$f_\text{match} = \mathbb{I}(z_i \in x)$。
3. 标记特征：包括 POS（词性标注）、NER（命名实体识别）和 TF（词频），$f_\text{token}(z_i) = (\text{POS}(z_i), \text{NER}(z_i), \text{TF}(z_i))$。
4. 对齐的问题嵌入：注意力分数 $y_{ij}$ 设计用于捕获句子间匹配和段落标记 $z_i$ 与问题词 $x_j$ 之间的相似性。该特征增加了类似但非相同单词之间的软对齐。

$$ \begin{aligned} f_\text{align}(z_i) &= \sum_j y_{i,j} E_g(x_j) \\ y_{i,j} &= \frac{\exp(\alpha(E_g(z_i))^\top \alpha(E_g(x_j)) )}{\sum_{j'} \exp(\alpha(E_g(z_i))^\top \alpha(E_g(x_{j'})) ) } \end{aligned} $$

其中 $\alpha$ 是一个具有 ReLU 的单个密集层，$E_g(.)$ 是 glove 词嵌入。

一个包含$m$个标记的段落的特征向量被馈送到 LSTM 中以获得最终段落向量：

$$ \begin{aligned} \mathbf{z} = \{\mathbf{z}_1, \dots, \mathbf{z}_m\} &= \text{LSTM}(\{\tilde{\mathbf{z}}_1, \dots, \tilde{\mathbf{z}}_m\}) \\ \text{where } \tilde{\mathbf{z}}_i &= \{f_\text{embed}, f_\text{match}, f_\text{token}, f_\text{align}\} \end{aligned} $$

问题被编码为问题中每个单词的嵌入的加权和：

$$ \mathbf{x} = \sum_j b_j E(x_j) \quad b_j = \text{softmax}(\mathbf{w}^\top E(x_j)) $$

其中 $\mathbf{w}$ 是一个学习的权重向量。

一旦为问题和所有相关段落构建了特征向量，阅读器需要预测段落中每个位置成为答案范围起始和结束的概率，分别为 $p_\text{start}(i_s)$ 和 $p_\text{end}(i_s)$。在所有段落中，以最大的 $p_\text{start}(i_s) \times p_\text{end}(i_e) $ 返回最佳范围作为最终答案。

$$ \begin{aligned} p_\text{start}(i_s) &\propto \exp(\mathbf{z}_{i_s} \mathbf{W}_s \mathbf{x}) \\ p_\text{end}(i_e) &\propto \exp(\mathbf{z}_{i_e} \mathbf{W}_e \mathbf{x}) \\ \text{ s.t. } i_s &\leq i_e \leq i_s + 15 \end{aligned} $$

其中 $\mathbf{W}_s$ 和 $\mathbf{W}_e$ 是学习的参数。

### BERT-universe

