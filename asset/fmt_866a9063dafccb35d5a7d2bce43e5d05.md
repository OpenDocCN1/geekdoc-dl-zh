
在[BERT](https://lilianweng.github.io/posts/2019-01-31-lm/#bert)（[Devlin et al., 2018](https://arxiv.org/abs/1810.04805)）取得成功之后，许多问答模型基于 BERT 开发了机器理解组件。让我们将 BERT 模型定义为一个函数，可以接受一个或多个字符串（由`[SEP]`连接）作为输入，并输出特殊`[CLS]`标记和每个输入标记的一组 BERT 编码向量：

$$ \text{BERT}(s_1, s_2, \dots) = [\mathbf{h}^\texttt{[CLS]}, \mathbf{h}^{(1)}, \mathbf{h}^{(2)}, \dots] $$

其中$\mathbf{h}^\texttt{[CLS]}$是特殊`[CLS]`标记的嵌入向量，$\mathbf{h}^{(i)}$是第$i$个标记的嵌入向量。

要使用 BERT 进行阅读理解，它学习两个额外的权重，$\mathbf{W}_s$和$\mathbf{W}_e$，并且$\text{softmax}(\mathbf{h}^{(i)}\mathbf{W}_s)$和$\text{softmax}(\mathbf{h}^{(i)}\mathbf{W}_e)$定义了每个标记预测范围的起始和结束位置的两个概率分布。

**BERTserini**（[Yang et al., 2019](https://arxiv.org/abs/1902.01718)）利用预训练的 BERT 模型作为阅读器。他们的实验表明，用 SQuAD 对预训练的 BERT 进行微调就足以在识别答案范围方面取得高准确度。

![](img/dd711961782416f2d66312e8efcce9b1.png)

图 5\. BERT 如何用于解决问答任务。（图片来源：[Devlin et al., 2018](https://arxiv.org/abs/1810.04805)）

BERTserini 阅读器与原始 BERT 的关键区别在于：为了允许对不同段落的结果进行比较和聚合，移除了不同答案范围上的最终 softmax 层。预训练的 BERT 模型在 SQuAD 的训练集上进行微调，其中所有输入都被填充到 384 个标记，并且学习率为 3e-5。

在对所有提取的答案范围进行排名时，检索器分数（BM25）和阅读器分数（token 是起始位置的概率$\times$相同 token 是结束位置的概率）通过线性插值进行组合。

原始的 BERT 独立地为每个段落的每个标记规范化起始和结束位置的概率分布。与之不同的是，**多段 BERT**（[Wang 等，2019](https://arxiv.org/abs/1908.08167)）在一个问题的所有检索到的段落中全局地规范化答案分数。准确地说，多段 BERT 去除了 BERT 中用于 QA 的每个段落的最终规范化层（与 BERTserini 中相同），然后在所有段落的所有单词位置上添加一个全局的`softmax`。全局规范化使阅读器模型在从大量段落中找到答案时更加稳定。

此外，多段 BERT 通过另一个 BERT 模型实现了独立的*段落排名器*模型，并且$(x, z)$的排名分数是通过对第一个`[CLS]`标记的表示向量进行`softmax`生成的。段落排名器带来额外的 2%改进。在[Nogueira & Cho，2019](https://arxiv.org/abs/1901.04085)中也讨论了使用 BERT 重新排列段落的类似想法。

有趣的是，[Wang 等，2019](https://arxiv.org/abs/1908.08167)发现，在使用 BERT 进行 RC 任务时，*显式的句间匹配*似乎并不是关键因素；请查看原始论文以了解实验是如何设计的。一个可能的原因是 BERT 中的多头自注意力层已经嵌入了句间匹配。

## 端到端联合训练

检索器和阅读器组件可以联合训练。本节涵盖了 R³、ORQA、REALM 和 DPR。有许多共同的设计，例如基于 BERT 的密集向量用于检索和最大化获得真实答案的边际似然的损失函数。

**R³**（“强化排名-阅读器”；[Wang 等，2017](https://arxiv.org/abs/1709.00023)）QA 系统中的检索器和阅读器模型通过[强化学习](https://lilianweng.github.io/posts/2018-02-19-rl-overview/)联合训练。（请注意，在本节中保持术语一致，原始 R³ 论文中的“排名器”模型在这里被称为“检索器”模型。）这两个组件都是[Match-LSTM](https://arxiv.org/abs/1512.08849)的变体，依赖于注意机制来计算段落和问题序列之间的单词相似性。

**Match-LSTM 模块是如何工作的？** 给定一个包含$d_x$个单词的问题$\mathbf{X}$和一个包含$d_z$个单词的段落$\mathbf{Z}$，两个表示都使用固定的[Glove](https://lilianweng.github.io/posts/2017-10-15-word-embedding/#glove-global-vectors)词嵌入，

$$ \begin{aligned} \mathbf{H}^x &= \text{BiLSTM}(\mathbf{X}) \in \mathbb{R}^{l \times d_x} \\ \mathbf{H}^z &= \text{BiLSTM}(\mathbf{Z}) \in \mathbb{R}^{l \times d_z} \\ \mathbf{G} &= \text{softmax}((\mathbf{W}^g \mathbf{H}^x + \mathbf{b}^g \otimes \mathbf{e}_{d_x})^\top \mathbf{H}^z) \in \mathbb{R}^{d_x \times d_z} & \text{; 一个注意力矩阵}\\ \bar{\mathbf{H}}^x &= \mathbf{H}^x \mathbf{G} \in \mathbb{R}^{l \times d_z} \\ \mathbf{M} &= \text{ReLU} \Big( \mathbf{W}^m \begin{bmatrix} \mathbf{H}^z \\ \bar{\mathbf{H}}^x \\ \mathbf{H}^z \odot \bar{\mathbf{H}}^x \\ \mathbf{H}^z - \bar{\mathbf{H}}^x \end{bmatrix} \Big) \in \mathbb{R}^{2l \times d_z} \\ \mathbf{H}^m &= \text{BiLSTM}(M) \in \mathbb{R}^{l \times d_z} \end{aligned} $$

其中$l$是双向 LSTM 模块的隐藏维度。$\mathbf{W}^g \in \mathbb{R}^{l\times l}$，$\mathbf{b}^g \in \mathbb{R}^l$，$\mathbf{W}^m \in \mathbb{R}^{2l \times 4l}$是要学习的参数。运算符$\otimes \mathbf{e}_{d_x}$是外积，重复列向量$\mathbf{b}^g$ $d_x$次。

排序器和阅读器组件在最后一层中共享相同的 Match-LSTM 模块，导致$\mathbf{H}^\text{rank}$和$\mathbf{H}^\text{reader}$。

![](img/77a18c1ac97832793216d3fe33ae3eae.png)

图 6。R³（强化排序器-阅读器）架构概述。两个组件共享相同的 Match-LSTM 模块。（图片来源：[Wang, et al., 2017](https://arxiv.org/abs/1709.00023)）

信息检索器对每个段落进行最大池化操作，然后聚合输出每个段落包含答案的概率。

$$ \begin{aligned} \mathbf{u}_i &= \text{max-pooling}(\mathbf{H}^\text{rank}_i) \in \mathbb{R}^l \\ \mathbf{C} &= \text{tanh}(\mathbf{W}^c[\mathbf{u}_1;\dots;\mathbf{u}_N] + \mathbf{b}^c \otimes \mathbf{e}_N) \in \mathbb{R}^{l \times n} \\ \gamma &= \text{softmax}(\mathbf{w}^c \mathbf{C}) \in \mathbb{R}^n \end{aligned} $$

最后，信息检索器被视为一个*策略*，输出动作以根据预测的$\gamma$抽取段落，

$$ \pi(z \vert x; \theta^\gamma) = \gamma_z $$

阅读器预测答案跨度的起始位置$\beta^s$和结束位置$\beta^e$。两个位置以相同方式计算，具有独立的学习参数。所有涉及的段落中共有$V$个单词。

$$ \begin{aligned} \mathbf{H}^\text{read} &= [\mathbf{H}^\text{read}_\tau; \mathbf{H}^\text{read}_{\text{neg}_1}; \dots; \mathbf{H}^\text{read}_{\text{neg}_n}] \\ \mathbf{F}^s &= \text{tanh}(\mathbf{W}^s \mathbf{H}^\text{read} + \mathbf{b}^s \otimes \mathbf{e}_V) \quad \beta^s = \text{softmax}(\mathbf{w}^s \mathbf{F}^s) \in \mathbb{R}^V \\ \mathbf{F}^e &= \text{tanh}(\mathbf{W}^e \mathbf{H}^\text{read} + \mathbf{b}^e \otimes \mathbf{e}_V) \quad \beta^e = \text{softmax}(\mathbf{w}^e \mathbf{F}^e) \in \mathbb{R}^V \\ L(y \vert z, x) &= -\log(\beta^s_{y_z^s})-\log(\beta^e_{y_z^e}) \end{aligned} $$

其中$y$是地面真相答案，段落$z$由检索器采样。$\beta^s_{y_z^s}$和$\beta^s_{y_z^e}$表示$y$在段落$z$中起始和结束位置的概率。

端到端 R³ QA 系统的训练目标是最小化给定问题$x$的正确答案$y$的负对数似然，

$$ \begin{aligned} \mathcal{J}(\theta) &= -\mathbb{E}_{z\sim\pi(.\vert x)} [L(y \vert z, x)] \\ \nabla \mathcal{J}(\theta) &= - \nabla_\theta \sum_z \pi(z \vert x) L(y \vert z, x) \\ &= - \sum_z \big( L(y \vert z, x) \nabla_\theta\pi(z \vert x) + \pi(z \vert x) \nabla_\theta L(y \vert z, x) \big) \\ &= - \mathbb{E}_{z\sim\pi(.\vert x)} \big( \color{red}{L(y \vert z, x)\nabla_\theta\log\pi(z \vert x)} + \nabla_\theta L(y \vert z, x) \big) \\ &\approx - \mathbb{E}_{z\sim\pi(.\vert x)} \big( \underbrace{\color{red}{R(y \vert z, x)\nabla_\theta\log\pi(z \vert x)}}_\text{REINFORCE} + \nabla_\theta L(y \vert z, x) \big) \end{aligned} $$

训练过程中，给定由检索器采样的段落$z$，阅读器通过梯度下降进行训练，而检索器则通过[REINFORCE](https://lilianweng.github.io/posts/2018-04-08-policy-gradient/#reinforce)进行训练，使用$L(y \vert z, x)$作为奖励函数。然而，$L(y \vert z, x)$并非有界，可能引入很多方差。该论文通过比较地面真相$y$和阅读器提取的答案$\hat{y}$，用自定义评分函数替换奖励：

$$ R(y, \hat{y} \vert z) = \begin{cases} 2 & \text{if } y = \hat{y}\\ f1(y, \hat{y}) & \text{if } y \cap \hat{y} = \varnothing \\ -1 & \text{otherwise} \end{cases} $$

![](img/8266be557a80072acd8a9ba12c582d15.png)

图 7\. R³ 训练过程的工作流程。（图片来源：[acl2020-openqa-tutorial/slides/part4](https://github.com/danqi/acl2020-openqa-tutorial/blob/master/slides/part4-retriever-reader.pdf)）

**ORQA**（“开放式检索问答”；[Lee 等，2019](https://arxiv.org/abs/1906.00300)）共同学习检索器+阅读器 QA 模型，以监督方式优化获得正确答案的边际对数似然。没有明确的“黑盒”IR 系统参与。相反，它能够检索开放语料库中的任何文本。在训练过程中，ORQA 不需要地面真相上下文段落（即阅读理解数据集），而只需要（问题，答案）字符串对。检索器和阅读器组件都基于 BERT，但不共享。

![](img/d1d494451a1b61d82bbbf05f30b1b6ff.png)

图 8\. ORQA 中检索器组件的示意图。（图片来源：重新绘制，基于[acl2020-openqa-tutorial/slides/part5](https://github.com/danqi/acl2020-openqa-tutorial/blob/master/slides/part5-dense-retriever-e2e-training.pdf)中的一张幻灯片）

所有证据块都按检索分数排名，定义为问题$x$的`[CLS]`标记和证据块$z$的 BERT 嵌入向量的内积。请注意，问题和上下文的编码器是独立的。

$$ \begin{aligned} h_x &= \mathbf{W}_x \text{BERT}_x(x)^{\mathtt{[CLS]}} \\ h_z &= \mathbf{W}_z \text{BERT}_z(z)^{\mathtt{[CLS]}} \\ S_\text{retr}(z, x) &= h_x^\top h_z \end{aligned} $$

检索器模块使用*Inverse Cloze Task (ICT)*进行预训练，即给定一个句子预测上下文，与标准的[Cloze Task](https://en.wikipedia.org/wiki/Cloze_test)相反。ICT 目标是最大化给定随机句子$x$的正确上下文$z$的检索分数：

$$ L_\text{ICT} = p_\text{early}(z \vert x) = \frac{\exp(S_\text{retr}(z, x))}{\sum_{z'\in\text{BATCH}(\mathcal{Z})} \exp(S_\text{retr}(z', x))} $$

其中$\text{BATCH}(\mathcal{Z})$是同一批次中用作负样本的证据块集合。

经过这样的预训练，预期 BERT 检索器的表示足够好以进行证据检索。只需对问题编码器进行微调以进行答案提取。换句话说，证据块编码器（即$\mathbf{W}_z$和$\text{BERT}_z$）是固定的，因此所有证据块编码都可以预先计算，并支持快速最大内积搜索（MIPS）。

![](img/07848864f28b51f46371ee5e738d6a60.png)

图 9\. ORQA 中阅读器组件的示意图（图片来源：[acl2020-openqa-tutorial/slides/part5](https://github.com/danqi/acl2020-openqa-tutorial/blob/master/slides/part5-dense-retriever-e2e-training.pdf)）

阅读器遵循原始[BERT RC](https://lilianweng.github.io/posts/2019-01-31-lm/#use-bert-in-downstream-tasks)实验中的相同设计。它以监督方式学习，而证据块编码器的参数是固定的，所有其他参数都进行微调。给定问题$x$和黄金答案字符串$y$，阅读器损失包含两部分：

$$ \mathcal{L}(x, y) = \mathcal{L}_\text{early}(x, y) + \mathcal{L}_\text{full}(x, y) $$

(1) 在前$k$个证据块中找到所有正确的文本跨度，并优化匹配真实答案$y$的文本跨度$s$的边际似然：
