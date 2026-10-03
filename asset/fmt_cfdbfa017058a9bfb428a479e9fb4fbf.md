
$P(t_i|w_{i-2}, w_{i-1}, w_i, w_{i+1}, w_{i+2}, t_{i-2}, t_{i-1})$。

¹ https://nlp.stanford.edu/projects/glove/.

图 14.6 一个简单的循环神经网络；虚线表示可训练的连接。改编自 Elman (1990)

![](img/39cfff310d50245d61f3d39d37c665c1_416_0.png)

![](img/39cfff310d50245d61f3d39d37c665c1_416_1.png)

图 14.7 图 14.6 中的网络在时间上展开。在此图中，隐藏状态与输出之间的连接不可训练

虽然我们可以用前馈架构实现这些特性，但循环神经网络（RNN）正是为此类任务设计的一类网络：将前一步的预测（输出）作为当前步的输入进行重用。

Elman (1990) 提出了一种包含输入、隐藏和输出单元的三层简单循环结构。这种结构与具有一个隐藏层的前馈网络非常相似。唯一的区别是，隐藏单元的输出被重新引入作为序列下一步的输入，参见图 14.6。我们可以通过输入序列展开单元来理解网络如何处理每个输入。图 14.7 展示了一个简单 RNN 模型的展开单元。

我们使用两个矩阵来建模两个可训练的连接：一个位于输入层和隐藏层之间，记为 $W$；另一个位于序列中两个连续的隐藏单元之间，记为 $U$。我们使用这些矩阵和一个包含可能截距 $\mathbf{b}$ 的递归公式来计算序列中索引 $i$ 处的隐藏层值：

$W\mathbf{x}_i + U\mathbf{h}_{i-1} + \mathbf{b}$。

$W$ 的行数对应于隐藏单元的数量。我们将结果通过一个激活函数（通常是双曲正切函数）来获得索引 $i$ 处的隐藏层输出：

$$\mathbf{h}_i = \tanh(W\mathbf{x}_i + U\mathbf{h}_{i-1} + \mathbf{b}).$$

隐藏向量 $\mathbf{h}_i$ 被传递到一个线性层，然后通过一个 softmax 函数来预测输出向量 $\mathbf{y}_i$。

## 14.8.1 为词性标注编程 RNN

使用循环神经网络和 PyTorch 设计一个简单的词性标注器很容易。我们加载数据集，并像第 14.5.1 节那样进行字典化处理。然后，我们从所有句子中提取对齐的 $\mathbf{x}$ 和 $\mathbf{y}$ 序列，以创建 $X$ 和 $Y$ 矩阵。我们将矩阵构建分为四个步骤：

1. 对于语料库中的每个句子，收集单词和词性的并行序列。这对应于表 12.10 中的 FORM 和 UPOS 列；
2. 构建单词和词性索引，并用它们的索引替换列表中的每个单词和词性；
3. 用填充符号填充列表，使所有列表具有相同的长度，并从两个列表的列表创建两个矩阵；
4. 最后，将数字转换为嵌入向量。与第 14.7 节一样，我们将使用 GloVe 嵌入。

我们使用 `extract_cols()` 函数（如第 14.5.1 节）收集单词和词性的列表。它默认提取 FORM 和 UPOS 列，并为每个句子返回两个列表。使用与第 14.5.1 节相同的推导式，我们构建单词和词性的列表：

```
train_sent_words, train_sent_pos
val_sent_words, val_sent_pos
test_sent_words, test_sent_pos
```

对于训练集，我们运行以下语句

```
train_sent_words = [list(map(str.lower, sentence))
                    for sentence in train_sent_words]
```

其中我们将单词设置为小写以与 GloVe 兼容。我们对验证集和测试集执行相同的操作。

## 索引

为了创建单词和词性索引，我们首先从训练集中收集唯一的单词列表以及词性列表。

```
corpus_words = sorted(set([word
    for sentence in train_sent_words
        for word in sentence]))

pos_list = sorted(set([pos
    for sentence in train_sent_pos
        for pos in sentence]))
```

我们还像第 14.7 节一样从嵌入字典中收集单词，并合并词汇表：

```
embeddings_words = embeddings_dict.keys()
vocabulary = set(corpus_words + list(embeddings_words))
```

然后我们创建将用作 PyTorch 嵌入表输入的单词索引。单词或字符序列本质上长度不同。由于 PyTorch 主要处理矩形维度的张量，我们需要填充输入，使所有序列具有相等的长度。为了与其他索引区分，`Embedding` 类有一个参数将填充符号分配给给定索引：`padding_idx`。在嵌入表中，相应的行将用零填充，且参数不可训练。

```
>>> embedding_pad = nn.Embedding(vocab_size, embedding_dim,
                                padding_idx=0)
```

在单词索引中，我们从 2 开始，为填充符号 0 和未知单词 1 预留位置。词性索引将从 1 开始，以区分词性索引与填充符号：

```
idx2word = dict(enumerate(vocabulary, start=2))
idx2pos = dict(enumerate(pos_list, start=1))
word2idx = {v: k for k, v in idx2word.items()}
pos2idx = {v: k for k, v in idx2pos.items()}
```

我们使用一个 `to_index()` 函数创建并行的索引序列，该函数在索引字典中执行查找：

```
def to_index(X: list[list[str]],
             word2idx: dict[str, int],
             unk: int = 1) -> torch.LongTensor:
    X_idx = []
    for x in X:
        # 我们将未知单词映射为 1
        x_idx = torch.LongTensor(
            list(map(lambda x:
                word2idx.get(x, unk), x)))
        X_idx += [x_idx]
    return X_idx
```

我们将训练句子和词性的列表转换为张量：

```
X_train_idx = to_index(train_sent_words, word2idx)
Y_train_idx = to_index(train_sent_pos, pos2idx)
```

我们对 `X_val_idx`、`Y_val_idx`、`X_test_idx` 和 `Y_test_idx` 应用相同的程序。此时，我们已将数据集转换为单词和词性索引的并行列表。

### 填充

我们现在可以使用 PyTorch 的内置函数 `pad_sequence()` 将序列填充到相同的长度。此长度对应于批次中最长句子的长度。如我们所决定的，我们将填充索引设置为 0。

我们之前看到，X 输入矩阵的传统格式是将观测值（此处为一个句子）的特征存储在一行中。每一行包含该句子的单词。然后我们垂直堆叠 X 中的观测值。输入矩阵的第一维因此被称为批次维度或批次轴。

PyTorch 对于循环网络和 `pad_sequence()` 函数有一个默认格式，其中列是句子，行是跨句子的单词。例如，第一行包含批次中所有句子的第一个单词。可以通过参数 `batch_first=True` 来改变此顺序，以恢复传统顺序。

为了看到区别，让我们用传统顺序填充语料库中的三个短句：

```
>>> pad_sequence(X_train_idx[8131:8134], batch_first=True)

tensor([[272459, 396470,  91221, 381705, 357368, 272459,
        331885, 189667, 270325,   925],
       [387146, 149841, 396470,  91221, 368115, 340721,
        196974,   925,     0,     0],
       [164208, 362757,  43521, 349110, 364861,   925,
            0,     0,     0,     0]])
```

以及默认顺序：

```
>>> pad_sequence(X_train_idx[8131:8134])

tensor([[272459, 387146, 164208],
       [396470, 149841, 362757],
       [ 91221, 396470,  43521],
       [381705,  91221, 349110],
       [357368, 368115, 364861],
       [272459, 340721,   925],
       [331885, 196974,     0],
       [189667,   925,     0],
       [270325,     0,     0],
       [  925,     0,     0]])
```

在本章的其余部分，我们将使用传统的批次优先顺序，因为我们已经习惯了它。

```
from torch.nn.utils.rnn import pad_sequence

X_train = pad_sequence(X_train_idx, batch_first=True)
Y_train = pad_sequence(Y_train_idx, batch_first=True)
```

我们类似地创建 `X_val`、`Y_val`、`X_test` 和 `Y_test`。

此时，我们已将数据集表示为单词和词性的索引张量。

### 嵌入

我们使用 GloVe 的值或随机值为训练语料库中（但不在 GloVe 中）的单词创建嵌入矩阵：

```
EMBEDDING_DIM = 100

embedding_table = torch.randn(
    (len(vocabulary) + 2, EMBEDDING_DIM))/10
for word in vocabulary:
    if word in embeddings_dict:
        embedding_table[word2idx[word]] = embeddings_dict[word]
```

### 网络架构

现在我们已经处理了数据，可以将其用作 RNN 的输入。我们使用一个派生自 `Module` 的类来构建网络，其中我们在管道中堆叠层。我们从一个嵌入层开始；添加一个 PyTorch 的 `RNN()` 层；最后是一个 `Linear()` 层进行预测。`RNN()` 最重要的参数是：

1. 输入大小，此处对应于嵌入维度；
2. 隐藏大小，对应于循环网络的输出维度。此处我们使用 128；
3. 我们使用 `num_layers` 定义要堆叠的循环层数。我们将创建两层；
4. 我们将 `batch_first` 设置为 true；
5. 我们可以定义一个 dropout 率，我们将在下一节中解释；
6. 默认情况下，`RNN()` 从左到右运行单元，如图 14.7 所示。它不考虑当前单词右侧的 RNN 输出。我们将双向布尔值设置为 true，以并行地从左到右和从右到左运行 `RNN()`。然后对于给定的单词，双向 RNN 层会连接左右 RNN 的输出。

在双向网络中，隐藏节点的数量是单向的两倍。因此，我们需要将线性输入大小乘以二。

作为输出，一个 `RNN` 对象返回两个值：整个预测序列和对应于句子中最后一个单词的最后一个预测。我们将预测整个词性序列。我们的类如下：

```python
class Model(nn.Module):

    def __init__(self, embedding_table, hidden_size,
                 nbr_classes, freeze_embs=True,
                 num_layers=1, bidirectional=False):
        super().__init__()
        embedding_dim = embedding_table.size(dim=-1)
        self.embeddings = nn.Embedding.from_pretrained(
            embedding_table,
            freeze=freeze_embs,
            padding_idx=0)
        self.recurrent = nn.RNN(embedding_dim,
                                hidden_size,
                                batch_first=True,
                                num_layers=num_layers,
                                bidirectional=bidirectional)
        if not bidirectional:
            self.fc = nn.Linear(hidden_size, nbr_classes)
        else:
            # twice the units if bidirectional
            self.fc = nn.Linear(2*hidden_size, nbr_classes)

    def forward(self, sentence):
        embeds = self.embeddings(sentence)
        rec_out, _ = self.recurrent(embeds)
        logits = self.fc(rec_out)
        return logits
```

我们使用以下代码创建模型：

```python
model = Model(embedding_table,
              128,
              len(pos2idx) + 1,
              freeze_embs=False,
              num_layers=2,
              bidirectional=True)
```

其中，我们将类别数加 1 以考虑填充符号。我们定义损失函数和优化器，并在损失函数中指定忽略填充索引：

```python
loss_fn = nn.CrossEntropyLoss(ignore_index=0)
optimizer = torch.optim.NAdam(model.parameters(), lr=0.005)
```

### 训练循环

训练循环与我们之前编写的循环总体相同。唯一的区别在于损失的计算。我们的输入由垂直堆叠在矩阵中的句子组成，模型输出预测序列。这个输出是一个三阶张量（有时称为 3D 矩阵），其中第一轴是批次，第二轴是句子中的单词位置，第三轴是词性的概率。

作为损失函数的输入，我们需要提供一个概率张量和一个索引张量。为此，我们将包含真实词性索引的 $Y$ 矩阵展平为一个单一的索引向量。我们使用：`Y.reshape(-1)`。类似地，$Y_{pred}$ 是句子的堆叠，其中行包含每个输入单词的词性概率。我们将它们重塑为一个矩阵，其中第一轴代表首尾相连的行，第二轴代表每个词性的预测概率：

```python
Y_pred.reshape(-1, Y_pred.size(dim=-1))
```

我们为训练集创建 `Dataset` 和 `DataLoader` 对象：

```python
train_dataset = TensorDataset(X_train, Y_train)
train_dataloader = DataLoader(
    train_dataset, batch_size=BATCH_SIZE, shuffle=True)
```

同样为验证集和测试集创建相应的对象。

评估函数比前馈网络更复杂，因为我们必须从计算中移除填充符号：
