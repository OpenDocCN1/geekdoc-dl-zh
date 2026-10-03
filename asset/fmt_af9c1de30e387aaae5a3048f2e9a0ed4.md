
```python
class TransformerEncoderLayer(nn.Module):
    def __init__(self, d_model, nhead, d_ff=2048):
        super().__init__()
        self.multihead_attn = MultiheadAttention(d_model,
                                                nhead)
        self.layer_norm_1 = nn.LayerNorm(d_model)
        self.W1 = nn.Linear(d_model, d_ff)
        self.relu = nn.ReLU()
        self.W2 = nn.Linear(d_ff, d_model)
        self.layer_norm_2 = nn.LayerNorm(d_model)

    def forward(self, X):
        Xprime, _ = self.multihead_attn(X)
        Xprime = self.layer_norm_1(X + Xprime)

        Y = self.W2(self.relu(self.W1(Xprime)))
        Y = self.layer_norm_2(Xprime + Y)
        return Y
```

使用这个类，我们为具有5个头的GloVe嵌入创建一个编码器层：

```python
>>> encoder_layer = TransformerEncoderLayer(d_model, nhead)
```

然后我们将其应用于输入：

```python
>>> enc_layer_output = encoder_layer(X)
```

以从该层获得上下文嵌入。

## 15.7 完整的编码器

图15.1和15.8中的完整编码器由 $N$ 个编码器层的堆栈组成。我们现在已编程实现了构建它所需的所有模块。我们将其称为`TransformerEncoder`。

`TransformerEncoderLayer`类只有一层。我们首先创建一个层对象`encoder_layer`，并将其作为输入传递给`TransformerEncoder`类。在这个类中，我们通过深度复制编码器层来创建一个包含 $N$ 层的列表，并像第15.3节中的多头注意力一样，使用`ModuleList`注册参数。在原始论文中，Vaswani等人（2017）提出了 $N = 6$。

```python
class TransformerEncoder(nn.Module):
    def __init__(self,
                 encoder_layer,
                 num_layers):
        super().__init__()
        self.encoder_stack = nn.ModuleList(
            [copy.deepcopy(encoder_layer)
             for _ in range(num_layers)])

    def forward(self, x):
        for encoder_layer in self.encoder_stack:
            x = encoder_layer(x)
        return x
```

我们使用以下代码创建一个编码器层：

```python
>>> encoder_layer = TransformerEncoderLayer(d_model, nhead)
```

然后使用以下代码创建一个包含 $N$ 层 `encoder_layer` 对象的编码器：

```python
>>> num_layers = 6
>>> encoder = TransformerEncoder(encoder_layer, num_layers)
```

最后，我们调用编码器：

```python
>>> encoder(X)
```

以获得编码后的嵌入。

## 15.8 输入嵌入

在应用编码器之前，我们必须将输入单词转换为可训练的嵌入向量。我们首先从词汇表中创建索引到单词和单词到索引的字典。如第14.8节所述，我们将未知词元分配给索引1，填充符号分配给0：

```python
idx2word = dict(enumerate(vocabulary, start=2))
word2idx = {word: idx for idx, word in idx2word.items()}
```

然后我们创建一个查找表`input_embeddings`，如第14.8节所述，我们用GloVe50作为初始值填充它。我们用随机值初始化输入嵌入张量：

```python
input_embeddings = torch.rand(
    (len(word2idx) + 2, d_model))/10 - 0.05
```

当存在GloVe向量时，我们用它们替换随机的行向量。

```python
for word in embeddings_dict:
    input_embeddings[word2idx[word]] = embeddings_dict[word]
```

## 15.9 位置编码

在第9.5.3节中，我们介绍了词袋技术，在文档或句子的向量化过程中，词序并不重要。到目前为止，我们的编码器具有相同的特性和弱点。显然，句子中单词的顺序传达了其部分含义，因此词袋方法遗漏了部分语义。

Vaswani等人（2017）提出了两种添加单词位置信息的技术。两者都由维度为 $d_{\text{model}}$ 的向量组成，这些向量与输入嵌入相加：

1. 第一种是可训练的位置嵌入，即索引 $i$ 与一个维度为 $d_{\text{model}}$ 的向量相关联，该向量与索引 $i$ 处输入单词的嵌入相加；

2. 另一种是编码单词位置的固定向量。对于索引 $i$ 处的单词，向量坐标由两个函数定义：

$$PE(i, 2j) = \sin\left(\frac{i}{10000^{2j/d_{\text{model}}}}\right),$$

$$PE(i, 2j+1) = \cos\left(\frac{i}{10000^{2j/d_{\text{model}}}}\right).$$

让我们为长度为`max_len`的输入序列编程实现第二个函数。输出数据结构将是一个具有`max_len`行和 $d_{\text{model}}$ 列的矩阵，其中索引 $i$ 处的行包含该位置的嵌入向量。我们通过将其分解为被除数 $i$（代表单词索引）和除数 $10000^{2j/d_{\text{model}}}$（代表嵌入中的一个坐标）来计算正弦和余弦的角度。然后我们使用PyTorch的花式索引特性交替计算这些角度的正弦和余弦：

```python
def pos_encoding(max_len, d_model):
    dividend = torch.arange(max_len).unsqueeze(0).T
    divisor = torch.pow(10000.0,
                       torch.arange(0, d_model, 2)/d_model)
    angles = dividend / divisor
    pe = torch.zeros((max_len, d_model))
    pe[:, 0::2] = torch.sin(angles)
    pe[:, 1::2] = torch.cos(angles)
    return pe
```

我们使用以下代码创建具有最大句子长度的位置编码向量：

```python
max_len = 100
pos_embeddings = pos_encoding(max_len, d_model)
```

## 15.10 转换输入单词

我们现在可以创建一个`Embedding`类，将输入单词的索引转换为嵌入并添加位置编码。在`__init__()`方法中，我们创建嵌入表。我们将位置编码设置为不可训练。在`forward()`方法中，我们只需将输入嵌入和位置嵌入相加。遵循Vaswani等人（2017）的方法，我们将输入嵌入乘以 $\sqrt{d_{\text{model}}}$，并对嵌入之和应用dropout。

```python
class Embedding(nn.Module):
    def __init__(self,
                 vocab_size,
                 d_model,
                 dropout=0.1,
                 max_len=500):
        super().__init__()
        self.d_model = d_model
        self.input_embedding = nn.Embedding(vocab_size, d_model)
        pe = self.pos_encoding(max_len, d_model)
        self.pos_embedding = nn.Embedding.from_pretrained(
            pe, freeze=True)
        self.dropout = nn.Dropout(dropout)

    def forward(self, X):
        pos_mat = torch.arange(X.size(dim=-1))
        X = self.input_embedding(X) * math.sqrt(self.d_model)
        X += self.pos_embedding(pos_mat)
        return self.dropout(X)

    def pos_encoding(self, max_len, d_model):
        dividend = torch.arange(max_len).unsqueeze(0).T
        divisor = torch.pow(10000.0,
                           torch.arange(0, d_model, 2)/d_model)
        angles = dividend / divisor
        pe = torch.zeros((max_len, d_model))
        pe[:, 0::2] = torch.sin(angles)
        pe[:, 1::2] = torch.cos(angles)
        return pe
```

我们使用以下代码创建一个嵌入对象：

```python
>>> vocab_size = len(word2idx) + 2
>>> embedding = Embedding(vocab_size, d_model)
```

该对象的输入嵌入是随机初始化的。我们使用以下代码为其分配预训练值：

```python
>>> embedding.input_embedding.weight = nn.Parameter(input_embeddings)
```

然后我们从《奥德赛》引文的单词列表生成输入索引：

```python
>>> x = torch.LongTensor(
        list(map(lambda x: word2idx.get(x, 1), words_o)))
```

由于`Embedding`类包含dropout，它将在训练模式下丢弃样本。在评估模式下，它将保留所有样本。这正是我们想要的，我们将其应用于索引：

```python
>>> embedding.eval()
>>> X = embedding(x)
```

`x`是编码器的输入：

```python
>>> Y = encoder(X)
```

它从输入嵌入创建输出向量。

## 15.11 改进编码器

到目前为止，本章我们已经描述了构建Transformer编码器部分所需的所有元素。这使我们能够更深入地理解其结构。为了简化实现，我们创建了适用于单个样本（即一个句子）的函数。在实际应用中，对代码的可能改进之一是需要处理存储在三阶张量（有时称为3D矩阵）中的小批量数据，其中第一轴对应样本，第二轴对应词索引，第三轴对应嵌入。

为了了解如何处理小批量，让我们将《奥德赛》和Amazon.com的两个句子整合到矩阵$X$中。我们首先用以下代码创建索引列表：

```python
sentences = [words_o] + [words_a]
sent_idx = []
for sent in sentences:
    sent_idx += [torch.LongTensor(
        list(map(lambda x: word2idx.get(x, 1),
                 sent)))]
```

然后用以下语句进行填充：

```python
>>> from torch.nn.utils.rnn import pad_sequence
>>> X_idx = pad_sequence(sent_idx, batch_first=True)
```

得到输入张量：

```python
tensor([[  43,  392,  244,  139,     6,  194, 1372,     7,
           6,  194, 1696],
        [  55,  548,     7, 1372,   394,   462,     0,     0,
           0,     0,     0]])
```

我们用以下代码创建批量嵌入：

```python
>>> X_batch = embedding(X_idx)
```

并检查嵌入张量是否由两个样本组成，每个样本包含11个对齐的词索引，每个词由一个50维的嵌入表示：

```python
>>> X_batch.size()
torch.Size([2, 11, 50])
```

然而，我们不能将编码器栈`encoder()`直接应用于这个新的$X_{\text{batch}}$张量，因为我们是通过矩阵乘积计算自注意力的。操作：

```python
X_batch @ X_batch.T
```

会抛出错误。相反，我们必须使用批量矩阵乘法`bmm(a, b)`，它计算`a`和`b`中矩阵对的乘积。我们还需要转置第二项的索引和嵌入轴：

```python
torch.bmm(X_batch,
          torch.transpose(X_batch, 1, 2))
```

相应的矩阵乘积存储在一个批次中，我们可以用softmax函数进行归一化，然后进一步与$X_{\text{batch}}$相乘。然后我们会将结果传递给栈的其余部分。尽管如此，将编码器完全适配到批量处理留作练习。

## 15.12 PyTorch Transformer模块

幸运的是，PyTorch提供了一组优化的模块来实现能够处理小批量的Transformer。我们现在来描述它们。总体而言，它们使用与前面章节相同的名称，并且对于基本输入，使用相同的参数。我们只需添加`nn.`来引用PyTorch模块。当然，这些模块有更多的选项。

在小批量中，索引矩阵与最长句子对齐，因此包含其他句子的填充标记。我们必须从注意力机制中移除这些标记。我们通过一个掩码矩阵来实现这一点，当遇到填充符号时，我们将元素设置为true。对于我们的两个句子，我们有：

```python
>>> padding_mask = (X_idx == 0)
>>> padding_mask
tensor([[False, False, False, False, False, False, False,
        False, False, False, False],
       [False, False, False, False, False, False,  True,
         True,  True,  True,  True]])
```

### 15.12.1 PyTorch多头注意力类

第一个模块是多头注意力类。我们用以下代码创建一个多头注意力对象：

```python
multihead_attn = nn.MultiheadAttention(d_model,
                                       nhead,
                                       batch_first=True)
```

这里使用五个头，针对GloVe 50维嵌入。$d_k$的值遵循第15.3节的规则：`d_model // nhead`。我们使用常规顺序的批次，其中行对应输入词，我们需要将`batch_first`设置为true。

我们用以下代码将注意力应用于输入向量：

```python
attn_output, attn_weights = multihead_attn(Q, K, V)
```

以及一个`key_padding_mask`参数。在自注意力的情况下，Q、K和V是与第15.2.3节相同的张量，这里是$X_{\text{batch}}$。对于我们的两个句子，这就是：

```python
attn_output, attn_weights = multihead_attn(
    X_batch, X_batch, X_batch, key_padding_mask=padding_mask)
```

`attn_output`包含输出嵌入，默认情况下`attn_weights`在各头上取平均值。$W^Q$、$W^K$、$W^V$和$W^O$矩阵是随机初始化的。我们可以用`state_dict()`方法检查它们。
