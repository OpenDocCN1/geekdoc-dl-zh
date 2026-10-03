
编码器的结构出奇地简单。它本质上是一个有 $|V|$ 行的查找表，其中第 $i^{th}$ 行是对应于词汇表中第 $i^{th}$ 个单词的嵌入。编码器要做的就是获取输入单词的索引，并输出查找表中相应的行。这是一个高效的操作，因为在GPU上，这个操作可以表示为查找表的转置与表示输入单词的独热向量的乘积。我们可以用以下PyTorch函数简单地实现这一点：

```
emb = nn.Embedding(10, 100)
x = torch.tensor([0])
out = emb(x)
```

其中`out`是嵌入矩阵，`x`是我们想要查找的索引张量。有关可选参数的信息，请参阅 [PyTorch API 文档](https://pytorch.org/docs/stable/nn.html#torch.nn.Embedding)。

解码器稍微复杂一些，因为我们为了性能做了一些修改。构建解码器的朴素方法是尝试重建输出的独热编码向量，我们可以用一个普通的前馈层加上softmax来实现。唯一的问题是这效率低下，因为我们必须在整个词汇空间上生成一个概率分布。

为了减少参数数量，Mikolov 等人使用了一种称为噪声对比估计（NCE）的解码器实现策略。该策略如[图8-20](#figure-8-20)所示。一个二元逻辑回归将目标词的嵌入与上下文词的嵌入以及随机采样的非上下文词的嵌入进行比较。我们构建一个损失函数来描述嵌入在区分目标词上下文中的单词与目标词上下文之外的单词方面的有效性。

⁷ Mikolov, Tomas, et al. “Distributed Representations of Words and Phrases and their Compositionality.” *Advances in Neural Information Processing Systems*. 2013.

⁸ Tomas Mikolov, Kai Chen, Greg Corrado, and Jeffrey Dean. “Efficient Estimation of Word Representations in Vector Space.” *ICLR Workshop*, 2013.

### 实现Skip-Gram架构

为了构建Skip-Gram模型的数据集，我们将使用`input_word_data.py`中PyTorch Word2Vec数据读取器的修改版本。我们将首先设置几个用于训练和定期检查模型的重要参数。特别值得注意的是，我们采用32个样本的小批量大小，并训练5个周期（完整遍历数据集）。我们将使用大小为128的嵌入向量。我们将使用目标词左右各五个词的上下文窗口，并从该窗口中采样四个上下文词。最后，我们将使用64个随机选择的非上下文词进行NCE（噪声对比估计）。

实现嵌入层并不特别复杂。我们只需用一个值矩阵初始化查找表：

```python
vocab_size = 500
emb_vector_len = 128

embedding = nn.Embedding(num_embeddings=vocab_size,
                        embedding_dim=emb_vector_len)
```

PyTorch目前没有内置的NCE损失函数。但是，网上有一些实现。一个例子是`info-nce-pytorch`库：

```bash
pip install info-nce-pytorch
```

我们利用InfoNCE来计算每个训练样本的NCE成本，然后将小批量中的所有结果编译成一个单一的度量：

```python
loss = InfoNCE()
batch_size, embedding_size = 32, 128
query = embedding(outputs)
positive_key = embedding(targets)
output = loss(query, positive_key)
```

现在，我们的目标函数已表示为NCE成本的均值，我们像往常一样设置训练。在这里，我们效仿Mikolov等人的做法，采用学习率为0.1的随机梯度下降：

```python
optimizer = optim.SGD(embedding.parameters(),
                    lr=0.1)

def train(inputs, targets, embedding):
    optimizer.zero_grad()
    input_emb = embedding(inputs)
    target_emb = embedding(targets)
    loss = loss_fn(input_emb, target_emb)
    loss.backward()
    optimizer.step()
    return loss
```

我们还使用一个验证函数定期检查模型，该函数对查找表中的嵌入进行归一化，并使用余弦相似度来计算一组验证词与词汇表中所有其他词之间的距离：

```python
cosine_similarity = nn.CosineSimilarity()

def evaluate(inputs, targets, embedding):
    with torch.no_grad():
        input_emb = embedding(inputs)
        target_emb = embedding(targets)
        norm = torch.sum(input_emb, dim=1)
        normalized = input_emb/norm
        score = cosine_similarity(normalized, target_emb)
        return normalized, score
```

将所有这些组件组合在一起，我们终于准备好运行Skip-Gram模型了。我们略过这部分代码，因为它与我们过去构建模型的方式非常相似。唯一的区别是在检查步骤中添加了额外的代码。我们从包含10,000个词的词汇表中，随机选择500个最常见词中的20个验证词。对于这些词中的每一个，我们都使用我们构建的余弦相似度函数来查找最近的邻居：

```python
n_epochs = 1
for epoch in range(n_epochs):
    # 训练
    running_loss = 0.0
    for inputs, targets in trainloader:
        loss = train(inputs, targets)
        running_loss += loss.item()

    writer.add_scalar('Train Loss',
                      running_loss/len(trainloader), epoch)
    # 验证
    running_score = 0.0
    for inputs, targets in valloder:
        _, score = evaluate(inputs, targets)
        running_score += score

    writer.add_scalar('Val Score',
                      running_score/len(valloder), epoch)
```

代码开始运行，我们可以开始观察模型随时间如何演变。一开始，模型在嵌入方面表现不佳（从检查步骤中可以明显看出）。然而，到训练完成时，模型显然已经找到了有效捕捉单个词含义的表示：

- ancient: egyptian, cultures, mythology, civilization, etruscan, greek, classical, preserved

- however: but, argued, necessarily, suggest, certainly, nor, believe, believed

- type: typical, kind, subset, form, combination, single, description, meant

- white: yellow, black, red, blue, colors, grey, bright, dark

- system: operating, systems, unix, component, variant, versions, version, essentially

- energy: kinetic, amount, heat, gravitational, nucleus, radiation, particles, transfer

- world: ii, tournament, match, greatest, war, ever, championship, cold

- y: z, x, n, p, f, variable, mathrm, sum,

- line: lines, ball, straight, circle, facing, edge, goal, yards,

- among: amongst, prominent, most, while, famous, particularly, argue, many

- image: png, jpg, width, images, gallery, aloe, gif, angel

- kingdom: states, turkey, britain, nations, islands, namely, ireland, rest

- long: short, narrow, thousand, just, extended, span, length, shorter

- through: into, passing, behind, capture, across, when, apart, goal

- i: you, t, know, really, me, want, myself, we

- source: essential, implementation, important, software, content, genetic, alcohol, application

- because: thus, while, possibility, consequently, furthermore, but, certainly, moral

- eight: six, seven, five, nine, one, four, three, b

- french: spanish, jacques, pierre, dutch, italian, du, english, belgian

- written: translated, inspired, poetry, alphabet, hebrew, letters, words, read

虽然不完美，但这里捕捉到了一些意义显著的聚类。数字、国家和文化聚集在一起。代词“I”与其他代词聚在一起。有趣的是，“world”一词与“championship”和“war”都很接近。而“written”一词被发现与“translated”、“poetry”、“alphabet”、“letters”和“words”相似。

最后，我们在图8-21中通过可视化我们的词嵌入来结束本节。为了在二维空间中显示我们的128维嵌入，我们将使用一种称为t-SNE的可视化方法。如果你还记得，我们在第7章中也使用了t-SNE来可视化ImageNet中图像之间的关系。使用t-SNE非常简单，因为它在常用的机器学习库scikit-learn中有一个内置函数。

我们可以使用以下代码构建可视化：

```python
tsne = TSNE(perplexity=30, n_components=2, init='pca',
           n_iter=5000)
plot_embeddings = np.asarray(final_embeddings[:plot_num,:],
                           dtype='float')
low_dim_embs = tsne.fit_transform(plot_embeddings)
labels = [reverse_dictionary[i] for i in xrange(plot_only)]
data.plot_with_labels(low_dim_embs, labels)
```

在图8-21中，我们注意到相似的概念比不同的概念更接近，这表明我们的嵌入编码了关于单个词功能和定义的有意义信息。

### 理论：PCA 与 SVD

任何学过应用线性代数的人可能都熟悉 SVD，它是整个线性代数中最重要的矩阵分解之一。对于那些不熟悉 SVD 的人，我将首先解释其背后的关键概念（假设具备一定的线性代数知识），然后再探讨它与 PCA 的关系。

SVD 指出，任何维度为 $m$ 乘 $n$ 的矩阵 $M$ 都可以分解为 $U\Sigma V^\top$ 的形式（其中 $\top$ 表示转置运算），其中 $U$ 的维度为 $m$ 乘 $m$，$\Sigma$ 的维度为 $m$ 乘 $n$，$V$ 的维度为 $n$ 乘 $n$。矩阵 $U$ 和 $V$ 都是正交矩阵。正交矩阵是由正交归一化列向量构成的方阵。关于正交矩阵的一个重要事实是，它们的转置也是正交矩阵，因此分解式中的 $V^\top$ 仍然是正交的。此外，正交矩阵的转置就是其逆矩阵，所以我们有 $U^\top U = UU^\top = I_m$ 和 $V^\top V = VV^\top = I_n$。$\Sigma$ 是一个矩形对角矩阵，其对角线上只有非负项，这些项被称为 $M$ 的*奇异值*。虽然 SVD 本身不是唯一的，但矩阵的奇异值是唯一的。如果我们考察乘积 $\Sigma x$，其中 $x$ 是任意向量，我们会注意到，由于 $\Sigma$ 是对角矩阵（当为矩形对角矩阵时，高矩阵会增加值为 0 的维度，宽矩阵则会移除维度），它实际上只是对 $x$ 的每个维度进行缩放。

正交矩阵另一个重要且可能更不明显的性质是，它们保持与之相乘的任何向量的长度或 L2 范数不变（这留作练习）。正交矩阵只能改变向量的方向，因此我们将正交矩阵对向量的作用描述为旋转。出于这个原因，我们称 L2 范数等范数具有*旋转不变性*。你已经熟悉的一个著名的正交矩阵例子是单位矩阵 $I$——这个矩阵将任何向量映射到自身，因此我们可以将其视为 0 度旋转。

为了更直观地理解 SVD，让我们想象矩阵-向量乘积 $Mx$ 被分解为 $U\Sigma V^\top x$。根据我们目前的讨论，我们可以看到矩阵 $M$ 对 $x$ 的作用可以分解为一次旋转，接着一次缩放，再接着另一次旋转。

既然我们对 SVD 有了直观的理解，让我们将其与正文中介绍的 PCA 算法联系起来。假设我们有一个数据矩阵 $X$，其维度为 $d$ 乘 $n$，其中 $d$ 代表每个数据点的特征数，$n$ 代表数据点的数量。同样，为简单起见，我们假设 $X$ 的行已经过 z-score 标准化。PCA 算法可以简化为对相关矩阵 $\frac{1}{n}XX^\top$ 进行特征分解，我们将其表示为 $PDP^T$。特征值矩阵 $D$ 是一个对角矩阵，而矩阵 $P$ 是以相应特征向量为列的矩阵。通常，矩阵的特征分解形式为 $PDP^{-1}$，但这里相关矩阵是对称的，因此特征向量是正交的（这留作练习）。因此，一旦特征向量被归一化为单位长度，我们就可以将 $P$ 表示为一个正交矩阵，此时其逆矩阵和转置矩阵相等。

与其处理相关矩阵，不如我们先处理数据矩阵，然后再转向相关矩阵。我们首先将 $X$ 表示为 $U\Sigma V^T$。现在，我们用 SVD 的分量来表示相关矩阵：

$$\frac{1}{n}XX^T = \frac{1}{n}U\Sigma V^T V\Sigma^T U^T$$

$$= \frac{1}{n}U\Sigma^2 U^T$$

我们已经看到了与相关矩阵特征分解的明显相似之处：$U$ 是正交的，奇异值矩阵的平方也是一个对角矩阵（这个矩阵就是所有奇异值平方的对角矩阵）。可以证明，$U$ 的列，也称为*左奇异向量*，是相关矩阵的特征向量。想象将 $\frac{1}{n}U\Sigma^2 U^T$ 乘以 $Ue_i$，其中 $e_i$ 是一个向量，除了对应于任何单列的索引处为 1 外，其余全为零（$Ue_i$ 是 $U$ 的第 $i$ 列）。实际上，使用数据矩阵的 SVD 而不是计算相关矩阵的特征分解是更理想的，因为计算相关矩阵（它是两个可能非常大的矩阵的乘积）时存在精度问题。

### 总结

在本章中，我们探讨了表示学习中的各种方法。我们学习了如何使用自编码器进行有效的降维。我们还学习了去噪和稀疏性，它们为自编码器增添了有用的特性。在讨论了自编码器之后，我们将注意力转向了当输入的上下文比输入本身更具信息量时的表示学习。我们学习了如何使用 Skip-Gram 模型为英语单词生成嵌入，这将在我们探索用于理解语言的深度学习模型时证明是有用的。在下一章中，我们将在此基础上，使用深度学习来分析语言和其他序列。

# 第 9 章

## 序列分析模型

Surya Bhupatiraju

### 分析可变长度输入

到目前为止，我们只处理过固定大小的数据：来自 MNIST、CIFAR-10 和 ImageNet 的图像。这些模型非常强大，但在许多情况下，固定长度的模型是不够的。我们日常生活中绝大多数的互动都需要对序列有深刻的理解——无论是阅读晨报、冲一碗麦片、听广播、看演示，还是决定在股票市场上执行一笔交易。为了适应可变长度的输入，我们在设计深度学习模型时需要更加巧妙。

图 9-1 展示了我们的前馈神经网络在分析序列时是如何失效的。如果序列与输入层大小相同，模型可以按预期执行。甚至可以通过在输入末尾填充零来处理较小的输入，直到其达到合适的长度。然而，一旦输入超过输入层的大小，简单地使用前馈网络就不再有效。

前馈网络在固定输入大小的问题上表现出色。零填充可以处理较小的输入，但当简单地使用时，这些模型在输入超过固定输入大小时就会失效。
