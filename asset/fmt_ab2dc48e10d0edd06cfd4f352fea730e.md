

# 对比表示学习

> 原文：[`lilianweng.github.io/posts/2021-05-31-contrastive/`](https://lilianweng.github.io/posts/2021-05-31-contrastive/)

对比表示学习的目标是学习这样一个嵌入空间，其中相似的样本对彼此保持接近，而不相似的样本则相距甚远。对比学习可以应用于监督和无监督设置。在处理无监督数据时，对比学习是自监督学习中最强大的方法之一。

# 对比训练目标

在对比学习的早期损失函数版本中，只涉及一个正样本和一个负样本。最近训练目标的趋势是在一个批次中包含多个正样本和负样本对。

## 对比损失

**对比损失**（[Chopra et al. 2005](http://yann.lecun.com/exdb/publis/pdf/chopra-05.pdf)）是最早用于深度度量学习的对比方式的训练目标之一。

给定一组输入样本$\{ \mathbf{x}_i \}$，每个样本都有对应的标签$y_i \in \{1, \dots, L\}$，其中$L$表示类别数。我们希望学习一个函数$f_\theta(.): \mathcal{X}\to\mathbb{R}^d$，将$x_i$编码为一个嵌入向量，使得同一类别的示例具有相似的嵌入，而不同类别的示例具有非常不同的嵌入。因此，对比损失接受一对输入$(x_i, x_j)$，当它们来自同一类别时最小化嵌入距离，否则最大化距离。

$$ \mathcal{L}_\text{cont}(\mathbf{x}_i, \mathbf{x}_j, \theta) = \mathbb{1}[y_i=y_j] \| f_\theta(\mathbf{x}_i) - f_\theta(\mathbf{x}_j) \|²_2 + \mathbb{1}[y_i\neq y_j]\max(0, \epsilon - \|f_\theta(\mathbf{x}_i) - f_\theta(\mathbf{x}_j)\|_2)² $$

其中$\epsilon$是一个超参数，定义了不同类别样本之间的最小距离。

## 三元组损失

**三元组损失**最初是在 FaceNet（[Schroff et al. 2015](https://arxiv.org/abs/1503.03832)）论文中提出的，用于学习同一人在不同姿势和角度下的人脸识别。

![](img/19873e3fb6f7eb34c0c44aedf4722d17.png)

图 1. 给定一个锚点一个正样本和一个负样本的三元组损失示意图。（图片来源：[Schroff et al. 2015](https://arxiv.org/abs/1503.03832)）

给定一个锚点输入$\mathbf{x}$，我们选择一个正样本$\mathbf{x}^+$和一个负样本$\mathbf{x}^-$，意味着$\mathbf{x}^+$和$\mathbf{x}$属于同一类别，而$\mathbf{x}^-$则来自另一个不同的类别。三元组损失学习通过以下方程式同时最小化锚点$\mathbf{x}$和正样本$\mathbf{x}^+$之间的距离，并最大化锚点$\mathbf{x}$和负样本$\mathbf{x}^-$之间的距离：

$$ \mathcal{L}_\text{triplet}(\mathbf{x}, \mathbf{x}^+, \mathbf{x}^-) = \sum_{\mathbf{x} \in \mathcal{X}} \max\big( 0, \|f(\mathbf{x}) - f(\mathbf{x}^+)\|²_2 - \|f(\mathbf{x}) - f(\mathbf{x}^-)\|²_2 + \epsilon \big) $$

其中边界参数 $\epsilon$ 被配置为相似 vs 不相似对之间距离的最小偏移量。

选择具有挑战性的 $\mathbf{x}^-$ 对于真正改进模型至关重要。

## 提升的结构化损失

**提升的结构化损失** ([Song et al. 2015](https://arxiv.org/abs/1511.06452)) 利用一个训练批次内的所有成对边以提高计算效率。

![](img/9c28ebadf2b706afb7e88e22b2152516.png)

图 2\. 比较对比损失、三元组损失和提升的结构化损失。红色和蓝色边分别连接相似和不相似的样本对。（图片来源：[Song et al. 2015](https://arxiv.org/abs/1511.06452)）

令 $D_{ij} = | f(\mathbf{x}_i) - f(\mathbf{x}_j) |_2$，定义一个结构化损失函数为

$$ \begin{aligned} \mathcal{L}_\text{struct} &= \frac{1}{2\vert \mathcal{P} \vert} \sum_{(i,j) \in \mathcal{P}} \max(0, \mathcal{L}_\text{struct}^{(ij)})² \\ \text{where } \mathcal{L}_\text{struct}^{(ij)} &= D_{ij} + \color{red}{\max \big( \max_{(i,k)\in \mathcal{N}} \epsilon - D_{ik}, \max_{(j,l)\in \mathcal{N}} \epsilon - D_{jl} \big)} \end{aligned} $$

其中 $\mathcal{P}$ 包含正样本对的集合，$\mathcal{N}$ 是负样本对的集合。注意，密集的成对平方距离矩阵可以很容易地在每个训练批次中计算。

$\mathcal{L}_\text{struct}^{(ij)}$ 中的红色部分用于挖掘困难的负样本。然而，在实践中，它并不平滑，可能导致收敛到一个糟糕的局部最优解。因此，它被放宽为：

$$ \mathcal{L}_\text{struct}^{(ij)} = D_{ij} + \log \Big( \sum_{(i,k)\in\mathcal{N}} \exp(\epsilon - D_{ik}) + \sum_{(j,l)\in\mathcal{N}} \exp(\epsilon - D_{jl}) \Big) $$

在论文中，他们还提出通过积极地将一些难以处理的负样本纳入每个批次来增强负样本的质量，给定一些随机的正样本对。

## N-对损失

**多类 N-对损失** ([Sohn 2016](https://papers.nips.cc/paper/2016/hash/6b180037abbebea991d8b1232f8a8ca9-Abstract.html)) 将三元组损失推广到包括与多个负样本的比较。

给定一个 $(N + 1)$-元组的训练样本，$\{ \mathbf{x}, \mathbf{x}^+, \mathbf{x}^-_1, \dots, \mathbf{x}^-_{N-1} \}$，包括一个正样本和 $N-1$ 个负样本，N-对损失定义为：

$$ \begin{aligned} \mathcal{L}_\text{N-pair}(\mathbf{x}, \mathbf{x}^+, \{\mathbf{x}^-_i\}^{N-1}_{i=1}) &= \log\big(1 + \sum_{i=1}^{N-1} \exp(f(\mathbf{x})^\top f(\mathbf{x}^-_i) - f(\mathbf{x})^\top f(\mathbf{x}^+))\big) \\ &= -\log\frac{\exp(f(\mathbf{x})^\top f(\mathbf{x}^+))}{\exp(f(\mathbf{x})^\top f(\mathbf{x}^+)) + \sum_{i=1}^{N-1} \exp(f(\mathbf{x})^\top f(\mathbf{x}^-_i))} \end{aligned} $$

如果每个类别只采样一个负样本，那么它等效于多类分类的 softmax 损失。

## NCE

**噪声对比估计**，简称**NCE**，是一种用于估计统计模型参数的方法，由[Gutmann & Hyvarinen](http://proceedings.mlr.press/v9/gutmann10a.html)于 2010 年提出。其思想是运行逻辑回归来区分目标数据和噪声。了解更多关于 NCE 如何用于学习词嵌入的信息，请点击[这里](https://lilianweng.github.io/posts/2017-10-15-word-embedding/#noise-contrastive-estimation-nce)。

令$\mathbf{x}$为目标样本$\sim P(\mathbf{x} \vert C=1; \theta) = p_\theta(\mathbf{x})$，$\tilde{\mathbf{x}}$为噪声样本$\sim P(\tilde{\mathbf{x}} \vert C=0) = q(\tilde{\mathbf{x}})$。注意，逻辑回归模型了 logit（即 log-odds），在这种情况下，我们希望对来自目标数据分布的样本$u$的 logit 进行建模，而不是噪声分布：

$$ \ell_\theta(\mathbf{u}) = \log \frac{p_\theta(\mathbf{u})}{q(\mathbf{u})} = \log p_\theta(\mathbf{u}) - \log q(\mathbf{u}) $$

将 logits 转换为概率后，我们可以应用交叉熵损失：

$$ \begin{aligned} \mathcal{L}_\text{NCE} &= - \frac{1}{N} \sum_{i=1}^N \big[ \log \sigma (\ell_\theta(\mathbf{x}_i)) + \log (1 - \sigma (\ell_\theta(\tilde{\mathbf{x}}_i))) \big] \\ \text{ where }\sigma(\ell) &= \frac{1}{1 + \exp(-\ell)} = \frac{p_\theta}{p_\theta + q} \end{aligned} $$

这里列出了仅适用于一个正样本和一个噪声样本的 NCE 损失的原始形式。在许多后续作品中，包含多个负样本的对比损失也被广泛称为 NCE。

## InfoNCE

**InfoNCE 损失**在 CPC（[对比预测编码](https://lilianweng.github.io/posts/2019-11-10-self-supervised/#contrastive-predictive-coding); [van den Oord, et al. 2018](https://arxiv.org/abs/1807.03748)）中使用了受 NCE 启发的分类交叉熵损失，以识别一组无关噪声样本中的正样本。

给定上下文向量$\mathbf{c}$，正样本应该从条件分布$p(\mathbf{x} \vert \mathbf{c})$中抽取，而$N-1$个负样本则从与上下文$\mathbf{c}$独立的提议分布$p(\mathbf{x})$中抽取。为简洁起见，让我们将所有样本标记为$X=\{ \mathbf{x}_i \}^N_{i=1}$，其中只有一个$\mathbf{x}_\texttt{pos}$是正样本。我们正确检测到正样本的概率是：

$$ p(C=\texttt{pos} \vert X, \mathbf{c}) = \frac{p(x_\texttt{pos} \vert \mathbf{c}) \prod_{i=1,\dots,N; i \neq \texttt{pos}} p(\mathbf{x}_i)}{\sum_{j=1}^N \big[ p(\mathbf{x}_j \vert \mathbf{c}) \prod_{i=1,\dots,N; i \neq j} p(\mathbf{x}_i) \big]} = \frac{ \frac{p(\mathbf{x}_\texttt{pos}\vert c)}{p(\mathbf{x}_\texttt{pos})} }{ \sum_{j=1}^N \frac{p(\mathbf{x}_j\vert \mathbf{c})}{p(\mathbf{x}_j)} } = \frac{f(\mathbf{x}_\texttt{pos}, \mathbf{c})}{ \sum_{j=1}^N f(\mathbf{x}_j, \mathbf{c}) } $$

其中评分函数为$f(\mathbf{x}, \mathbf{c}) \propto \frac{p(\mathbf{x}\vert\mathbf{c})}{p(\mathbf{x})}$。

InfoNCE 损失优化了正确分类正样本的负对数概率：

$$ \mathcal{L}_\text{InfoNCE} = - \mathbb{E} \Big[\log \frac{f(\mathbf{x}, \mathbf{c})}{\sum_{\mathbf{x}' \in X} f(\mathbf{x}', \mathbf{c})} \Big] $$

$f(x, c)$估计密度比$\frac{p(x\vert c)}{p(x)}$与最大化输入$x$和上下文向量$c$之间的互信息有关，我们有：

$$ I(\mathbf{x}; \mathbf{c}) = \sum_{\mathbf{x}, \mathbf{c}} p(\mathbf{x}, \mathbf{c}) \log\frac{p(\mathbf{x}, \mathbf{c})}{p(\mathbf{x})p(\mathbf{c})} = \sum_{\mathbf{x}, \mathbf{c}} p(\mathbf{x}, \mathbf{c})\log\color{blue}{\frac{p(\mathbf{x}|\mathbf{c})}{p(\mathbf{x})}} $$

其中蓝色中的对数项由$f$估计。

对于序列预测任务，CPC 模型通过建模保持$\mathbf{x}_{t+k}$和$\mathbf{c}_t$之间的互信息的密度函数，而不是直接建模未来观测$p_k(\mathbf{x}_{t+k} \vert \mathbf{c}_t)$（这可能相当昂贵）：

$$ f_k(\mathbf{x}_{t+k}, \mathbf{c}_t) = \exp(\mathbf{z}_{t+k}^\top \mathbf{W}_k \mathbf{c}_t) \propto \frac{p(\mathbf{x}_{t+k}\vert\mathbf{c}_t)}{p(\mathbf{x}_{t+k})} $$

其中$\mathbf{z}_{t+k}$是编码输入，$\mathbf{W}_k$是可训练的权重矩阵。

## 软最近邻损失

**软最近邻损失**（[Salakhutdinov & Hinton 2007](http://proceedings.mlr.press/v2/salakhutdinov07a.html)，[Frosst et al. 2019](https://arxiv.org/abs/1902.01889)）将其扩展为包括多个正样本。

给定一批样本，$\{\mathbf{x}_i, y_i)\}^B_{i=1}$，其中$y_i$是$\mathbf{x}_i$的类标签，以及用于衡量两个输入之间相似性的函数$f(.,.)$，在温度$\tau$下定义软最近邻损失：

$$ \mathcal{L}_\text{snn} = -\frac{1}{B}\sum_{i=1}^B \log \frac{\sum_{i\neq j, y_i = y_j, j=1,\dots,B} \exp(- f(\mathbf{x}_i, \mathbf{x}_j) / \tau)}{\sum_{i\neq k, k=1,\dots,B} \exp(- f(\mathbf{x}_i, \mathbf{x}_k) /\tau)} $$

温度$\tau$用于调整特征在表示空间中的集中程度。例如，在低温下，损失由小距离主导，而广泛分离的表示不能贡献太多并变得无关紧要。

## 常见设置

我们可以放宽软最近邻损失中“类”和“标签”的定义，通过例如应用数据增强来创建原始样本的噪声版本，从无监督数据中创建正负样本对。

最近的研究遵循以下对比学习目标的定义，以整合多个正负样本。根据 ([Wang & Isola 2020](https://arxiv.org/abs/2005.10242)) 中的设置，让 $p_\texttt{data}(.)$ 是 $\mathbb{R}^n$ 上的数据分布，$p_\texttt{pos}(., .)$ 是 $\mathbb{R}^{n \times n}$ 上正样本对的分布。这两个分布应满足：

+   对称性：$\forall \mathbf{x}, \mathbf{x}^+, p_\texttt{pos}(\mathbf{x}, \mathbf{x}^+) = p_\texttt{pos}(\mathbf{x}^+, \mathbf{x})$

+   匹配边际：$\forall \mathbf{x}, \int p_\texttt{pos}(\mathbf{x}, \mathbf{x}^+) d\mathbf{x}^+ = p_\texttt{data}(\mathbf{x})$

为了学习一个编码器 $f(\mathbf{x})$ 来学习一个 *L2-归一化特征向量*，对比学习的目标是：

