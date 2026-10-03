
我们可以像第11.5.4节中那样将这些嵌入存储在`pandas DataFrame`中，并将它们保存到文件中。

### 语义相似度

一旦我们的模型训练完成，我们可以使用第11.6节中的函数计算几个单词的余弦相似度。使用批处理大小为1024，`mean()`函数聚合向量，以及五个训练周期，`he`、`she`、`ulysses`、`penelope`、`achaeans`和`trojans`的五个最相似单词分别是：

```
he ['she', 'they', 'i']
she ['he', 'vulcan', 'they']
ulysses ['telemachus', 'antinous', 'juno']
penelope ['helen', 'telemachus', 'juno']
achaeans ['danaans', 'trojans', 'argives']
trojans ['danaans', 'achaeans', 'argives']
```

这些都对应于语义相关的术语。这些列表可能因网络初始化而异。

#### 11.9.4 Skipgram模型

##### 模型概述

在skipgram任务中，我们试图预测给定单词的上下文，即其周围的单词。例如，取单词`goddess`：

> Sing, O goddess, the anger of Achilles son of Peleus,

以及其左右各两个单词的窗口，我们将预测：`Sing`、`O`、`the`和`anger`。

为此，skipgram模型试图最大化上下文的平均对数概率。对于由 $T$ 个单词序列 $w_1, w_2, \dots, w_T$ 组成的语料库，这产生：

$$\frac{1}{T} \sum_{t=c+1}^{T-c} \sum_{\substack{j=-c, \ j \neq 0}}^{c} \log P(w_{t+j} | w_t),$$

其中 $c$ 是上下文大小。使用我们的例子和单词`goddess`，这对应于以下对数的和：$P(\text{sing}|\text{goddess})$、$P(\text{o}|\text{goddess})$、$P(\text{the}|\text{goddess})$和$P(\text{anger}|\text{goddess})$。

给定一个输入单词 $w_i$，例如`goddess`，我们使用它们各自嵌入的点积来计算单词 $w_o$ 出现在其上下文中的概率 $P(w_o|w_i)$，中心词的嵌入为 $\mathbf{v}_{w_i}$，上下文词的嵌入为 $\mathbf{v}'_{w_o}$。这个点积 $\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o}$ 反映了两个嵌入的接近程度。然后我们使用softmax函数来归一化值并获得概率和为1：

$$P(w_o|w_i) = \frac{\exp(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o})}{\sum_{w \in V} \exp(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w})},$$

其中 $V$ 是词汇表。

##### Skipgram负采样

skipgram的初始设置导致模型具有大量参数。为了减少参数数量，Mikolov等人（2013b）提出了一种二元分类，他们提取由单词和上下文单词组成的对，形成正类，以及第二个单词在上下文之外的对，形成负类。作为类别，当单词共现时，我们有 $y = 1$，当不共现时，$y = 0$。

我们用它们的嵌入表示单词，并计算由输入单词和上下文中的单词组成的向量对的点积。对于负类，我们使用由输入单词和从语料库中随机抽取的单词组成的对。

再次使用我们的`goddess`例子和其左右各两个单词的窗口，我们有正对：

$$X = \begin{bmatrix} \text{goddess sing} \ \text{goddess o} \ \text{goddess the} \ \text{goddess anger} \end{bmatrix} ; \mathbf{y} = \begin{bmatrix} 1 \ 1 \ 1 \ 1 \end{bmatrix}$$

对于每个正对，Mikolov等人（2013b）建议随机抽取 $k$ 个负对，例如`labours`、`to`、`end`、`before`、`and`等。

$$X = \begin{bmatrix} \text{goddess labours} \ \text{goddess to} \ \text{goddess end} \ \text{goddess before} \ \text{goddess } \dots \end{bmatrix} ; \mathbf{y} = \begin{bmatrix} 0 \ 0 \ 0 \ 0 \ \dots \end{bmatrix}$$

其中 $k$ 是介于2和25之间的参数。

点积的取值范围是 $-\infty$ 到 $\infty$。为了使对数损失与神经网络架构兼容，我们使用逻辑曲线作为激活函数。请参阅下方的损失函数。

##### 网络

根据这些定义，我们可以构建一个网络。与CBOW模型不同，该架构不是序列结构，我们需要像第8.5.3节那样定义一个新的类。我们有一个由输入词`i_word`和上下文词组成的对，上下文词对应于网络中的输出`o_word`。两个词分别通过我们在`__init__`方法中定义的嵌入层。在`forward`方法中，我们将输入`X`拆分为两列，并计算成对向量的点积：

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

##### 损失函数

为了训练模型，我们需要一个损失函数。Mikolov等人（2013b）根据网络输出（即输入和输出嵌入的点积）将其定义为：

$$-\log \sigma(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o}) - \sum_{i=1}^{k} \log \sigma(-\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_n}),$$

其中 $\sigma$ 是逻辑函数，$w_i$ 是中心词，$w_o$ 是上下文中的一个词，$w_n$ 是上下文之外的一个词。这个损失函数反映了这样的特性：上下文中的词应该与中心词相似，而其他词则应该不相似。

PyTorch中没有内置这样的损失函数，所以我们需要自己定义。在第11.8.5节中，我们编写了一个计算自定义损失的函数。这里，我们将看到另一种方法，即使用一个类来处理具有相同签名`loss_fn(y_pred, y)`的批次，并返回批次的均值或总和。

`y_pred`向量包含正类和负类的预测值。我们计算两个中间损失向量：对于类别1，$\log \sigma(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o})$；对于类别0，$\log \sigma(-\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_n})$。然后，我们通过与`y`进行逐点乘法来提取与正类相关的值：

$$y \odot \log \sigma(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o}),$$

对于负类，则与 $1 - y$ 进行逐点乘法：

$$(1 - y) \odot \log \sigma(-\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_n}).$$

我们将这两个向量相加，并计算均值得到损失。这对应于以下类：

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

##### 数据集准备

与CBOW一样，我们对语料库进行分词，并通过遍历列表提取`(w_i, w_o)`对。然后我们需要构建负样本对：`(w_i, w_n)`。接着我们从它们的分布中随机抽取。我们可以使用以下函数来实现：

```python
random.choices(word_idx, weights=frequencies, k=N)
```

该函数将根据权重分布返回k个索引。

为了得到分布，我们需要统计词频并除以语料库大小，从而得到一个概率分布U。然而，Mikolov等人（2013b）注意到，对U应用幂运算可以得到更好的结果：

$$U(w) = \frac{C(w)^{\text{power}}}{\sum_i C(w_i)^{\text{power}}}$$

我们使用以下函数对初始计数或分布应用幂变换：

```python
def power_transform(dist, power):
    dist_pow = {k: math.pow(v, power)
                for k, v in dist.items()}
    total = sum(dist_pow.values())
    dist_pow = {k: v/total
                for k, v in dist_pow.items()}
    return dist_pow
```

并返回经过幂变换的概率。我们使用 $\frac{3}{4}$ 作为幂值。

有了这些函数，我们就可以构建索引矩阵 $X$ 和 $\mathbf{y}$，创建数据集和数据加载器，并运行训练循环。Mikolov等人（2013b）还提出了对高频词进行下采样。为此，他们以如下概率丢弃语料库中的每个词 $w$：

$$P(w) = 1 - t \sqrt{\frac{\sum_i C(w_i)}{C(w)}}$$

其中 $t \approx 0.003$。

##### 语义相似度

在荷马的《伊利亚特》和《奥德赛》上训练五个周期后，我们列表中词语的三个最相似词是：

```
he ['she', 'they', 'it']
she ['he', 'her', 'him']
ulysses ['achilles', 'telemachus', 'hector']
penelope ['speak', 'nestor', 'telemachus']
achaeans ['trojans', 'argives', 'two']
trojans ['achaeans', 'argives', 'cyprian']
```

### 11.10 嵌入在语言检测中的应用

语言检测是分类的一个例子，我们预测文本或句子的语言，正如我们在第8.5和8.6节中看到的那样。到目前为止，我们一直使用字母计数作为逻辑回归的输入。作为本章所学内容的一个应用，我们将训练一个模型，其输入由字符 $n$-gram 的嵌入组成。这个模型类似于Google公开的紧凑语言检测器（CLD3）。$^1$

这个模型代表了一个比我们之前在本章中看到的更现实的应用案例。它的开发将需要一个更长的程序，我们将把它分解成更小的任务，其中我们将：

1.  选择和预处理一个数据集；

2.  平衡它；

$^1$ GitHub仓库：https://github.com/google/cld3。

![](img/39cfff310d50245d61f3d39d37c665c1_335_0.png)

图 11.8 Google的CLD3架构

3.  使用嵌入表对文本的字符、字符二元组和三元组进行编码，并计算它们的均值。这对应于图11.8的左侧部分；

4.  创建一个逻辑回归模型，该模型接受嵌入均值的拼接作为输入，并输出语言代码；参见图11.8的中间和右侧部分；

5.  训练这个模型，即嵌入表和逻辑层，并报告结果。

#### 11.10.1 语料库

在训练模型之前，第一步是找到一个数据集。我们将使用Tatoeba的数据集，这是一个协作网站，用户可以在其中添加或翻译短文本，并用语言标签进行标注。截至2023年底，Tatoeba语料库已包含超过400种语言的近1200万条文本。它在一个名为`sentences.csv`的文件中提供。² 许多应用程序使用Tatoeba来训练机器学习模型，包括翻译和语言检测。

数据集的结构如下：每行一个文本，每行由一个唯一标识符、文本和语言代码组成：

```
sentence identifier [tab] language code [tab] text [cr]
```

字段之间用制表符分隔，并以回车符结束。语言代码遵循ISO标准：eng代表英语，fra代表法语，cmn代表中文，deu代表德语，等等。以下是数据集中的几行：

² Tatoeba下载站点：https://tatoeba.org/eng/downloads。

11.10 嵌入在语言检测中的应用 315

```
('1276', 'eng', "Let's try something.")
('1277', 'eng', 'I have to go to sleep.')

('3091', 'fra', 'Essayons quelque chose\u202f!')
('3093', 'fra', "Qu'est-ce que tu fais\u202f?")

('6057', 'deu', 'Möchten Sie eine Tasse Kaffee?')
('6058', 'deu', 'Ich gehe in einem Park spazieren.')
```

#### 11.10.2 数据集的预处理和平衡

Tatoeba数据集非常庞大，同时，有些语言只有少量的文本。我们将从中提取一个工作数据集，只包含至少有20,000条句子的语言。然后我们将对这些数据进行下采样，使每种语言的句子数量相等。最后，我们将其分割为训练集、验证集和测试集。

我们首先使用一个生成器读取句子：

```python
def file_reader(file):
    with open(file, encoding='utf8', errors='ignore') as f:
        for line in f:
            row = line.strip()
            yield tuple(row.split('\t'))

line_generator = file_reader('sentences.csv')
```

并统计每种语言的文本数量，以便我们保留有足够训练数据的语言：

```python
>>> lang_freqs = Counter(map(lambda x: x[1], line_generator))
>>> lang_freqs.most_common(3)
[('eng', 1854349), ('rus', 1027631), ('ita', 867469)]
```

我们使用以下语句选择样本数超过20,000的语言：

```python
SENT_PER_LANG = 20000

selected_langs = {lang: freq for lang, freq
                  in lang_freqs.items()
                  if freq > SENT_PER_LANG}
```

分类器倾向于将其选择偏向于样本最多的类别。为了抵消这一点，我们将平衡语料库，并为每种语言保留大约20,000条文本。这对应于Tatoeba语料库的一个比例，该比例取决于语言。英语有1,854,349个样本，我们将选择其中的 $\frac{20,000}{1,854,349} = 0.011\%$；俄语有1,027,631个样本，我们将选择 $\frac{20,000}{1,027,631} = 0.019\%$，依此类推。

为了选择样本，我们将使用一个在0和1之间均匀分布的随机数生成器。我们将扫描数据集中的句子，并为每个句子抽取一个随机数。如果我们想选择给定语言句子的10%

#### 11.10.3 字符 N-Gram

谷歌的CLD3使用字符作为输入，同时也使用字符二元组和三元组，每种都有其独立的嵌入表。我们使用以下函数从字符串中提取给定 $n$ 值的 $n$-gram：
