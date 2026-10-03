
进入`/path/to/xxx`目录，找到`xxx.json`。

在表达式`cvar = avar + bvar`中，加法运算符（`+`）将`avar`与`bvar`相加，得到它们的和`cvar`。

在`List.of(arg0, arg1, arg2)`中，`List`接口的工厂方法`of()`接受一系列的元素，返回包含它们的只读列表。

之后我们这样调用`cmd`命令：`cmd arg0 arg1 arg2`。

```
if (condVar > someVal) {console.log("xxx")}
```

---

```python
>>> embedding(X[2:5])
>>> embedding(X[2:5]).size()
torch.Size([3, 4, 5])
```

其中第一个轴对应于批处理大小，这里是 3，从`X[2]`到`X[4]`；第二个轴对应于输入大小，这里是构成上下文的四个词；第三个轴是嵌入向量的维度：5。

在图 11.7 中，我们对构成上下文的嵌入求和或计算均值。我们只需在张量上添加`sum()`或`mean()`，并指定操作的维度，这里是四个上下文词：

```python
>>> embedding(X[2:5]).mean(dim=1)
tensor([[ 0.0108, -0.6135,  0.1026,  0.0504,  0.3282],
        [ 0.7513,  0.1777, -0.0256, -0.1262,  0.7771],
        [ 0.2507,  0.1822, -0.1035,  0.1529,  0.4330]],
       grad_fn=<MeanBackward1>)
```

#### 嵌入袋

由于嵌入的求和或均值是常见操作，PyTorch 有一个专门的嵌入类`EmbeddingBag`可以自动计算它，默认是均值。

```python
>>> embedding_bag = nn.EmbeddingBag(vocab_size, embedding_dim)
```

此语句创建一个新的嵌入矩阵。为了与我们第一个嵌入具有相同的内容，我们加载第一个嵌入矩阵：

```python
embedding_bag = nn.EmbeddingBag.from_pretrained(
    embedding.state_dict()['weight'])
```

结果与上一节中使用`mean()`的结果相同：

```python
>>> embedding_bag(X[2:5])
tensor([[ 0.0108, -0.6135,  0.1026,  0.0504,  0.3282],
        [ 0.7513,  0.1777, -0.0256, -0.1262,  0.7771],
        [ 0.2507,  0.1822, -0.1035,  0.1529,  0.4330]])
```

#### 网络

现在用 PyTorch 编程实现图 11.7 中的架构很容易。我们只需声明张量维度的序列：

```python
embedding_dim = 50
model = nn.Sequential(
    nn.EmbeddingBag(vocab_size, embedding_dim),
    nn.Linear(embedding_dim, vocab_size))
```

我们选择一个损失函数和一个优化器：

```python
loss_fn = nn.CrossEntropyLoss()
optimizer = torch.optim.NAdam(model.parameters(), lr=0.025)
```

最后，我们创建一个数据集和一个数据加载器：

```python
dataset = TensorDataset(X, y)
dataloader = DataLoader(dataset, batch_size=BATCH_SIZE, shuffle=True)
```

训练循环与第 8.8 节中的相同。

#### CBOW 嵌入

我们使用以下命令保存整个模型：

```python
torch.save(model, 'cbow.model')
```

实际上，只有嵌入是真正有趣的。它们对应于模型的第一层。我们使用以下命令提取它：

```python
model[0].weight
```

我们可以像第 11.5.4 节那样将这些嵌入存储在 pandas DataFrame 中，并将它们保存到文件中。

#### 语义相似度

一旦模型训练完成，我们可以使用第 11.6 节中的函数计算几个词的余弦相似度。使用批处理大小为 1024，`mean()`函数聚合向量，以及五个 epoch，`he`、`she`、`ulysses`、`penelope`、`achaeans`和`trojans`的五个最相似词分别是：

```
he ['she', 'they', 'i']
she ['he', 'vulcan', 'they']
ulysses ['telemachus', 'antinous', 'juno']
penelope ['helen', 'telemachus', 'juno']
achaeans ['danaans', 'trojans', 'argives']
trojans ['danaans', 'achaeans', 'argives']
```

这些都对应于语义相关的术语。这些列表可能因网络初始化而异。

### 11.9.4 Skipgram

#### 模型

在 skipgram 任务中，我们试图预测给定词的上下文，即其周围的词。例如，取以下句子中的词`goddess`：

> Sing, O goddess, the anger of Achilles son of Peleus,

并且，对于其左右各两个词的窗口，我们将预测：*Sing*、*O*、*the* 和 *anger*。为此，skipgram 模型试图最大化上下文的平均对数概率。对于一个由 *T* 个词组成的语料库序列 `w_1, w_2, \ldots , w_T`，这可以表示为：

```
\frac{1}{T} \sum_{t=c + 1}^{T-c} \sum_{\substack{j = -c, \\ j \neq 0}}^{c} \log P(w_{t + j}|w_t),
```

其中 *c* 是上下文大小。以我们的例子和单词 *goddess* 为例，这对应于以下对数的总和：`P(\text{sing}|\text{goddess})`、`P(\text{o}|\text{goddess})`、`P(\text{the}|\text{goddess})` 和 `P(\text{anger}|\text{goddess})`。

给定一个输入词 `w_i`，例如 *goddess*，我们使用它们各自嵌入向量的点积来计算单词 `w_o` 出现在其上下文中的概率 `P(w_o|w_i)`，其中 `{\mathbf {v}}_{w_i}` 是中心词的嵌入向量，`\mathbf {v'}_{w_o}` 是上下文词的嵌入向量。这个点积 `{\mathbf {v}}_{w_i} \cdot \mathbf {v'}_{w_o}` 反映了两个嵌入向量的接近程度。然后我们使用 softmax 函数对值进行归一化，得到一个总和为一的概率：

```
P(w_o|w_i) = \frac{\exp({\mathbf{v}}_{w_i} \cdot \mathbf{v'}_{w_o})}{\sum_{w \in V} \exp({\mathbf{v}}_{w_i} \cdot \mathbf{v'}_w)},
```

其中 *V* 是词汇表。

#### Skipgrams 负采样

skipgram 的初始设置会导致一个具有大量参数的模型。为了减少参数量，Mikolov 等人 (2013b) 提出了一种二元分类方法，他们提取由一个词和一个上下文词组成的词对作为正类，以及第二个词在上下文之外的词对作为负类。因此，当两个词共现时，我们有 `y = 1`；当不共现时，`y = 0`。

我们用词的嵌入向量来表示这些词，并计算由输入词和上下文中的一个词组成的向量对的点积。对于负类，我们使用由输入词和从语料库中随机抽取的一个词组成的词对。

再次使用我们的 *goddess* 例子，以及其左右各两个词的窗口，我们有正类词对：

```
X = \begin{bmatrix} \text{goddess} & \text{sing} \\ \text{goddess} & \text{o} \\ \text{goddess} & \text{the} \\ \text{goddess} & \text{anger} \end{bmatrix}; \mathbf{y} = \begin{bmatrix} 1 \\ 1 \\ 1 \\ 1 \end{bmatrix}
```

对于每个正类词对，Mikolov 等人 (2013b) 提议随机抽取 *k* 个负类词对，例如 *labours*、*to*、*end*、*before*、*and* 等。

```
X = \begin{bmatrix} \text{goddess} & \text{labours} \\ \text{goddess} & \text{to} \\ \text{goddess} & \text{end} \\ \text{goddess} & \text{before} \\ \text{goddess} & \ldots \end{bmatrix}; \mathbf{y} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 0 \\ \ldots \end{bmatrix}
```

其中 *k* 是一个介于 2 到 25 之间的参数。

点积的范围是从 `- \infty` 到 `\infty`。为了使对数损失与神经网络架构兼容，我们使用逻辑曲线作为激活函数。请参见下面的损失函数。

#### 网络

根据这些定义，我们可以构建一个网络。与 CBOW 模型相反，其架构不是一个序列，我们需要像第 8.5.3 节那样定义一个新的类。我们有一个由输入词 `i_word` 和一个上下文词组成的词对，该上下文词对应于网络中的输出 `o_word`。这两个词分别通过我们在 `__init__` 方法中定义的嵌入层。在 `forward` 方法中，我们将 *X* 输入拆分为两列，并计算成对向量的点积：

```python
class Skipgram(nn.Module):
    def __init__(self):
        super().__init__()
        self.i_embedding = nn.Embedding(vocab_size,
                                        embedding_dim)
        self.o_embedding = nn.Embedding(vocab_size,
                                        embedding_dim)

    def forward(self, X):
        i_embs = self.i_embedding(X[:, 0])
        o_embs = self.o_embedding(X[:, 1])
        x = (i_embs * o_embs).sum(dim=-1, keepdim=True)
        return x
```

#### 损失函数

为了训练模型，我们需要一个损失函数。Mikolov 等人 (2013b) 根据网络输出（输入和输出嵌入向量的点积）将其定义为：

```
- \log \sigma ({\mathbf{v}}_{w_i} \cdot \mathbf{v'}_{w_o}) - \sum_{i = 1}^k \log \sigma(-{\mathbf{v}}_{w_i} \cdot \mathbf{v'}_{w_n}),
```

其中 `\sigma` 是逻辑函数，`w_i` 是中心词，`w_o` 是上下文中的一个词，`w_n` 是上下文之外的一个词。这个损失函数反映了这样一个特性：上下文中的词应该与中心词相似，而其他词则应该不相似。

PyTorch 中没有这样的内置损失函数，所以我们需要自己定义。在第 11.8.5 节中，我们编写了一个函数来计算自定义损失。这里，我们将看到另一种方法，即使用一个类来处理具有相同签名 `loss_fn(y_pred, y)` 的批次，并返回批次的均值或总和。

`y_pred`向量包含正类和负类的预测结果。我们计算两个中间损失向量：对于类别 1，为`log σ(v_{w_i} · v'_{w_o})`；对于类别 0，为`log σ(-v_{w_i} · v'_{w_n})`。然后，我们通过与`y`进行逐点乘法来提取与正类相关的值：

`y ⊙ log σ(v_{w_i} · v'_{w_o})`

对于负类，则与`1 - y`进行逐点乘法：

`(1 - y) ⊙ log σ(-v_{w_i} · v'_{w_n})`。

我们将这两个向量相加，并计算其均值以得到损失。这对应于以下类：

```python
class NegSamplingLoss(nn.Module):
    def __init__(self):
        super().__init__()
    def forward(self, y_pred, y):
        p = y * torch.log(torch.sigmoid(y_pred))
        n = (1.0 - y) * torch.log(torch.sigmoid(-y_pred))
        return -(p + n).mean(dim=0)
```

我们使用以下语句创建损失函数、模型和优化器：

```python
model = Skipgram()
loss_fn = NegSamplingLoss()
optimizer = torch.optim.RMSprop(model.parameters(), lr=0.001)
```

#### 数据集准备

与 CBOW 类似，我们对语料库进行分词，并通过遍历列表提取`(w_i, w_o)`对。然后，我们需要构建负样本对：`(w_i, w_n)`。接着，我们从它们的分布中随机抽取。我们可以使用以下函数来实现：

```python
random.choices(word_idx, weights=frequencies, k=N)
```

该函数将根据权重分布返回`k`个索引。

为了得到分布，我们需要统计词频并除以语料库大小，从而得到一个概率分布`U`。然而，Mikolov 等人（2013b）注意到，对`U`应用幂次变换能获得更好的结果：

`U(w) = C(w)^power / Σ_i C(w_i)^power`

我们使用以下函数对初始计数或分布应用幂次变换：

```python
def power_transform(dist, power):
    dist_pow = {k: math.pow(v, power)
                for k, v in dist.items()}
    total = sum(dist_pow.values())
    dist_pow = {k: v/total
                for k, v in dist_pow.items()}
    return dist_pow
```

并返回经过幂次变换的概率。我们使用`3/4`作为幂次。

利用这些函数，我们可以构建索引的`X`和`y`矩阵，创建数据集和数据加载器，并运行训练循环。Mikolov 等人（2013b）还提出了对高频词进行下采样。为此，他们以如下概率丢弃语料库中的每个词`w`：

`P(w) = 1 - t√(Σ_i C(w_i) / C(w))`

其中`t ≈ 0.003`。

#### 语义相似性

在荷马的《伊利亚特》和《奥德赛》上训练五个周期后，我们列表中单词的三个最相似词如下：

```
he ['she', 'they', 'it']
she ['he', 'her', 'him']
ulysses ['achilles', 'telemachus', 'hector']
penelope ['speak', 'nestor', 'telemachus']
achaeans ['trojans', 'argives', 'two']
trojans ['achaeans', 'argives', 'cyprian']
```

## 11.10 嵌入在语言检测中的应用

语言检测是分类的一个例子，我们预测文本或句子的语言，正如我们在第 8.5 节和 8.6 节中所见。到目前为止，我们一直使用字母计数作为逻辑回归的输入。作为本章所学内容的一个应用，我们将训练一个模型，其输入由字符*n*-gram 的嵌入组成。这个模型类似于 Google 公开的紧凑语言检测器（CLD3）。⁴⁰

这个模型代表了一个比我们之前在本章中看到的更现实的应用案例。其开发将需要一个较长的程序，我们将把它分解成更小的任务，其中我们将：

1. 选择并预处理一个数据集；
2. 平衡它；
3. 使用嵌入表对文本的字符、字符二元组和三元组进行编码，并计算它们的均值。这对应于图 11.8 的左侧部分；

![](img/116925_3_En_11_Fig8_HTML.png)

CLD3 架构。它包含以下层：嵌入层、拼接层、Soft Max 层、预测层。

图 11.8

Google 的 CLD3 架构

4. 创建一个逻辑回归模型，该模型接受嵌入均值的拼接作为输入，并输出语言代码；参见图 11.8 的中间和右侧部分；
5. 训练这个模型，即嵌入表和逻辑层，并报告结果。

### 11.10.1 语料库

在训练模型之前，第一步是找到一个数据集。我们将使用 Tatoeba 的数据集，这是一个协作网站，用户可以在其中添加或翻译短文本，并用语言标签进行标注。截至 2023 年底，Tatoeba 语料库已包含近 1200 万条文本，涵盖 400 多种语言。它在一个名为`sentence.csv`的文件中提供。⁴¹ 许多应用程序使用 Tatoeba 来训练机器学习模型，包括翻译和语言检测。

数据集的结构如下：每行一个文本，每行由一个唯一标识符、文本和语言代码组成：

```
sentence identifier [tab] language code [tab] text [cr]
```

字段之间用制表符分隔，并以回车符结束。语言代码遵循 ISO 标准：`eng`代表英语，`fra`代表法语，`cmn`代表中文，`deu`代表德语，等等。以下是数据集中的几行示例：
