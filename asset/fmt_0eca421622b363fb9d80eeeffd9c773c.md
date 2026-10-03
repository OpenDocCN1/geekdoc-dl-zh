
# 11.9 Skipgrams 负采样

## 11.9.1 Skipgram 模型

Skipgram 模型的目标函数如下：

```
\frac{1}{T} \sum_{t=c + 1}^{T-c} \sum_{\substack{j = -c, \\ j \neq 0}}^{c} \log P(w_{t + j}|w_t),
```

其中`c`是上下文大小。以我们的例子和单词`goddess`为例，这对应于以下对数的总和：`P(\text{sing}|\text{goddess})`、`P(\text{o}|\text{goddess})`、`P(\text{the}|\text{goddess})`和`P(\text{anger}|\text{goddess})`。

给定一个输入词`w_i`，例如`goddess`，我们使用它们各自嵌入向量的点积来计算单词`w_o`出现在其上下文中的概率`P(w_o|w_i)`，其中`{\mathbf {v}}_{w_i}`是中心词的嵌入向量，`\mathbf {v'}_{w_o}`是上下文词的嵌入向量。这个点积`{\mathbf {v}}_{w_i} \cdot \mathbf {v'}_{w_o}`反映了两个嵌入向量的接近程度。然后我们使用 softmax 函数对值进行归一化，得到总和为一的概率：

```
P(w_o|w_i) = \frac{\exp({\mathbf{v}}_{w_i} \cdot \mathbf{v'}_{w_o})}{\sum_{w \in V} \exp({\mathbf{v}}_{w_i} \cdot \mathbf{v'}_w)},
```

其中`V`是词汇表。

## 11.9.2 负采样

skipgram 的初始设置会导致一个参数数量巨大的模型。为了减少参数量，Mikolov 等人 (2013b) 提出了一种二元分类方法，他们提取由一个词和一个上下文词组成的词对作为正类，以及第二个词在上下文之外的词对作为负类。因此，当两个词共现时，类别标签为`y = 1`，否则为`y = 0`。

我们用词的嵌入向量来表示这些词，并计算由输入词和上下文中的一个词组成的向量对的点积。对于负类，我们使用由输入词和从语料库中随机抽取的一个词组成的词对。

再次使用我们的`goddess`例子，并取其左右各两个词的窗口，我们得到正类词对：

```
X = \begin{bmatrix} \text{goddess} & \text{sing} \\ \text{goddess} & \text{o} \\ \text{goddess} & \text{the} \\ \text{goddess} & \text{anger} \end{bmatrix}; \mathbf{y} = \begin{bmatrix} 1 \\ 1 \\ 1 \\ 1 \end{bmatrix}
```

对于每个正类词对，Mikolov 等人 (2013b) 提议随机抽取`k`个负类词对，例如`labours`、`to`、`end`、`before`、`and`等。

```
X = \begin{bmatrix} \text{goddess} & \text{labours} \\ \text{goddess} & \text{to} \\ \text{goddess} & \text{end} \\ \text{goddess} & \text{before} \\ \text{goddess} & \ldots \end{bmatrix}; \mathbf{y} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 0 \\ \ldots \end{bmatrix}
```

其中`k`是一个介于 2 到 25 之间的参数。

点积的范围是从`- \infty`到`\infty`。为了使对数损失与神经网络架构兼容，我们使用逻辑曲线作为激活函数。请参见下面的损失函数。

## 11.9.3 网络结构

根据这些定义，我们可以构建一个网络。与 CBOW 模型相反，其架构不是一个序列，我们需要像第 8.5.3 节那样定义一个新的类。我们有一个由输入词`i_word`和一个上下文词组成的词对，该上下文词对应于网络中的输出`o_word`。这两个词分别通过我们在`__init__`方法中定义的嵌入层。在`forward`方法中，我们将输入`X`拆分为两列，并计算成对向量的点积：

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

## 11.9.4 损失函数

为了训练模型，我们需要一个损失函数。Mikolov 等人 (2013b) 根据网络输出（即输入和输出嵌入向量的点积）将其定义为：

```
- \log \sigma ({\mathbf{v}}_{w_i} \cdot \mathbf{v'}_{w_o}) - \sum_{i = 1}^k \log \sigma(-{\mathbf{v}}_{w_i} \cdot \mathbf{v'}_{w_n}),
```

其中`\sigma`是逻辑函数，`w_i`是中心词，`w_o`是上下文中的一个词，`w_n`是上下文之外的一个词。这个损失函数反映了这样的特性：上下文中的词应该与中心词相似，而其他词则应该不相似。

PyTorch 中没有这样的内置损失函数，所以我们需要自己定义。在第 11.8.5 节中，我们编写了一个函数来计算自定义损失。这里，我们将看到另一种方法，即使用一个类来处理具有相同签名`loss_fn(y_pred, y)`的批次，并返回批次的均值或总和。

`y_pred`向量包含对正类和负类的预测。我们计算两个中间损失向量：对于类别 1，为`log σ(v_{w_i} · v'_{w_o})`；对于类别 0，为`log σ(-v_{w_i} · v'_{w_n})`。然后，我们通过与`y`进行逐点乘法来提取与正类相关的值：

`y ⊙ log σ(v_{w_i} · v'_{w_o})`

对于负类，则与`1 - y`进行逐点乘法：

`(1 - y) ⊙ log σ(-v_{w_i} · v'_{w_n})`。

我们将这两个向量相加，并计算均值以得到损失。这对应于以下类：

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

## 11.9.5 数据集准备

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

## 11.9.6 语义相似性

在荷马的《伊利亚特》和《奥德赛》上训练五个周期后，与我们列表中词语最相似的三个词是：

```
he ['she', 'they', 'it']
she ['he', 'her', 'him']
ulysses ['achilles', 'telemachus', 'hector']
penelope ['speak', 'nestor', 'telemachus']
achaeans ['trojans', 'argives', 'two']
trojans ['achaeans', 'argives', 'cyprian']
```

# 11.10 嵌入在语言检测中的应用

语言检测是分类的一个例子，我们预测文本或句子的语言，正如我们在第 8.5 节和 8.6 节中所见。到目前为止，我们一直使用字母计数作为逻辑回归的输入。作为本章所学内容的一个应用，我们将训练一个模型，其输入由字符*n*-gram 的嵌入组成。这个模型类似于 Google 公开的紧凑语言检测器（CLD3）。⁴⁰

这个模型代表了一个比我们之前在本章中看到的更现实的应用案例。它的开发将需要一个较长的程序，我们将把它分解成更小的任务，其中我们将：

1. 选择并预处理一个数据集；
2. 平衡它；
3. 使用嵌入表对文本的字符、字符二元组和三元组进行编码，并计算它们的均值。这对应于图 11.8 的左侧部分；

![](img/116925_3_En_11_Fig8_HTML.png)

CLD3 架构。它包含以下层：嵌入层、拼接层、Soft Max 层、预测层。

图 11.8 Google 的 CLD3 架构

4. 创建一个逻辑回归模型，该模型接收嵌入均值的拼接作为输入，并输出语言代码；参见图 11.8 的中间和右侧部分；
5. 训练这个模型，即嵌入表和逻辑层，并报告结果。

## 11.10.1 语料库

在训练模型之前，第一步是找到一个数据集。我们将使用 Tatoeba 的数据集，这是一个协作网站，用户在其中添加或翻译短文本，并用语言标签进行标注。截至 2023 年底，Tatoeba 语料库已包含近 1200 万条文本，涵盖 400 多种语言。它以名为`sentences.csv`的单个文件提供。⁴¹ 许多应用程序使用 Tatoeba 来训练机器学习模型，包括翻译和语言检测。

数据集的结构如下：每行一个文本，每行由一个唯一标识符、文本和语言代码组成：

```
sentence identifier [tab] language code [tab] text [cr]
```

字段之间用制表符分隔，并以回车符结束。语言代码遵循 ISO 标准：`eng`代表英语，`fra`代表法语，`cmn`代表中文，`deu`代表德语，等等。以下是数据集中的几行示例：

```
('1276', 'eng', "Let's try something.")
('1277', 'eng', 'I have to go to sleep.')
('3091', 'fra', 'Essayons quelque chose\u202f!')
('3093', 'fra', "Qu'est-ce que tu fais\u202f?")
('6057', 'deu', 'Möchten Sie eine Tasse Kaffee?')
('6058', 'deu', 'Ich gehe in einem Park spazieren.')
```

## 11.10.2 数据集的预处理与平衡

Tatoeba 数据集非常庞大，同时，有些语言只有少量文本。我们将从中提取一个工作数据集，只包含至少有 20,000 个句子的语言。然后，我们将对这些数据进行下采样，使每种语言的句子数量相等。最后，我们将它分割成训练集、验证集和测试集。

我们首先使用一个生成器来读取句子：

```python
def file_reader(file):
    with open(file, encoding='utf8', errors='ignore') as f:
        for line in f:
            row = line.strip()
            yield tuple(row.split('\t'))
```

然后我们统计每种语言的文本数量，以便保留拥有足够训练数据的语言：

```python
>>> lang_freqs = Counter(map(lambda x: x[1], line_generator))
>>> lang_freqs.most_common(3)
[('eng', 1854349), ('rus', 1027631), ('ita', 867469)]
```

我们使用以下语句选择样本数超过 20,000 的语言：

```python
SENT_PER_LANG = 20000
selected_langs = {lang: freq for lang, freq
                  in lang_freqs.items()
                  if freq > SENT_PER_LANG}
```

分类器倾向于偏向选择数量最多的类别。为了抵消这种倾向，我们将平衡语料库，并为每种语言保留大约 20,000 篇文本。这对应于 Tatoeba 语料库中取决于语言的一个比例。英语有 1,854,349 个样本，我们将选择其中的`20,000 / 1,854,349 = 0.011%`；俄语有 1,027,631 个样本，我们将选择`20,000 / 1,027,631 = 0.019%`，依此类推。

为了选择样本，我们将使用一个在 0 和 1 之间均匀分布的随机数生成器。我们将扫描数据集中的句子，并为每个句子抽取一个随机数。如果我们想选择某种语言 10%的句子，我们将返回随机数小于 0.1 的句子；对于 20%，则返回小于 0.2 的句子，依此类推。在我们的案例中，我们计算百分比，以便每种语言都有 20,000 篇文本。

```python
lang_percentage = dict()
for lang, cnt in selected_langs.items():
    lang_percentage[lang] = SENT_PER_LANG/cnt
```

现在我们可以提取工作语料库的句子并对其进行打乱：

```python
line_generator = file_reader('sentences.csv')
working_corpus = []
for lang_tuple in line_generator:
    lang = lang_tuple[1]
    if (lang in lang_percentage and
            random.random() < lang_percentage[lang]):
        working_corpus += [lang_tuple]
random.shuffle(working_corpus)
```

我们按照 80%、10%和 10%的比例将其划分为训练集、验证集和测试集：

```python
TRAIN_PERCENT = 0.8
VAL_PERCENT = 0.1
TEST_PERCENT = 0.1
split_sizes = list(map(lambda x: int(len(working_corpus) * x),
                   (TRAIN_PERCENT, VAL_PERCENT, TEST_PERCENT)))
```

这分别产生了 656,871、82,108 和 82,108 个样本的数据集。

我们使用以下代码计算工作语料库中相应的偏移量：

```python
offsets = [sum(split_sizes[:i])
           for i in range(len(split_sizes))]
```

并从中提取我们的数据集：
