
作为评估指标，他们使用了双语评估替代（BLEU）算法（Papineni 等人 2002）。`BLEU`将机器翻译的文本与相应的人工翻译进行比较。它使用一个测试集，其中每个句子由一个或多个人工翻译，并为每个句子计算一个分数，然后计算测试集上的平均分。最基本的分数是逐词比较。它对应于机器翻译的单词中出现在人工翻译中的数量，除以机器翻译句子中的总单词数。测试集上的最终分数范围从 0 到 1。

Papineni 等人指出，重复单词的序列，例如冠词，即使没有意义也可能获得高分。因此，他们修改了最初的算法，为每个单词设置了一个最大计数。这个最大计数是从人工翻译中计算出来的。

`BLEU`将逐词比较扩展到*n*-gram，使用机器翻译的*n*-gram 与人工翻译匹配的计数，除以机器翻译句子中的*n*-gram 总数。

当他们发表论文时，Vaswani 等人（2017）报告了法英对 41 分和德英对 26.4 分的 `BLEU`分数。这优于当时的最新技术水平。

## 17.5 编程：机器翻译

我们现在将用一个机器翻译程序来举例说明 transformer 架构。我们将使用来自 Tatoeba 项目^(⁶³)的法语和英语对齐句子语料库，该语料库来自 Anki 网站的精选版本。^(⁶⁴)此外，我们将用字符序列替代 Vaswani 等人（2017）的子词输入，因为它简化了程序。

正如第 15.​12 节中关于编码器的描述，`PyTorch`提供了现成的解码器组件，遵循图 17.4 右侧的结构。它还有一个完整的 transformer 类，包含一个编码器和一个解码器。我们首先描述这些类，然后将使用 transformer 类来构建翻译模型。

### 17.5.1 PyTorch `TransformerDecoder` 类

解码器的编程方案与编码器相同。我们首先使用`TransformerDecoderLayer()`创建一个解码器层：

```python
decoder_layer = nn.TransformerDecoderLayer(d_model,
                                          nhead,
                                          batch_first=True)
```

然后使用`nn.TransformerDecoder`创建一个由*N*个相同层组成的解码器堆栈：

```python
decoder = nn.TransformerDecoder(decoder_layer, num_layers)
```

创建后，解码器对象的输入是一个目标和一个记忆。作为可选参数，我们通常添加一个上三角目标掩码`tgt_mask`以实现自回归模型，以及两个填充掩码，分别用于目标和记忆，即`tgt_key_padding_mask`和`memory_key_padding_mask`。它们从注意力机制中移除小批量中的填充 token，就像我们在第 15.​12 节中对编码器所做的那样。

```python
dec_output = decoder(target,
                     memory,
                     tgt_mask=U,
                     tgt_key_padding_mask=tgt_padding,
                     memory_key_padding_mask=mem_padding)
```

### 17.5.2 PyTorch `Transformer` 类

`nn.Transformer`类比解码器更容易使用。语句

```python
transformer = nn.Transformer(batch_first=True)
```

创建一个具有默认参数的 transformer，这些参数与 Vaswani 等人的基础模型相同：

*   `d_model` = 512;

*   `nhead` = 8

*   `num_encoder_layers`和`num_decoder_layers`设置为 6；

*   `dim_feedforward` = 2048。

参见他们论文中的表 3。

在`nn.Transformer`类内部，`__init__()`方法创建一个编码器和一个解码器。其`forward()`方法将它们应用于源、目标和目标掩码：

```python
trans_output = transformer(source,
                           target,
                           tgt_mask=U)
```

其中编码器对源进行编码并返回一个记忆，解码器解码这个记忆和目标。我们通过以下方式访问编码器和解码器对象：

```python
>>> transformer.encoder
TransformerEncoder(
  (layers): ModuleList(
    (0-5): 6 x TransformerEncoderLayer(
      (self_attn): MultiheadAttention(
      ...
```

和

```python
>>> transformer.decoder
TransformerDecoder(
  (layers): ModuleList(
    (0-5): 6 x TransformerDecoderLayer(
      (self_attn): MultiheadAttention(
      ...
```

transformer 具有与单独编码器或解码器相同的填充掩码参数。此外，`nn.Transformer`有一个静态方法来创建上三角掩码，我们在前面章节中将其表示为*U*：

```python
nn.Transformer.generate_square_subsequent_mask(size)
```

### 17.5.3 准备数据集

Tatoeba 双语语料库^(⁶⁵)由句子对组成，每个句子前都有一个句子标识符，例如：

> 16492 What are you doing? 4306545 Qu’est-ce que vous faites ?

我们下载它的 Anki 版本：^(⁶⁶)一个仅限于母语者撰写的句子的子集。其格式略有不同，并包含文本归属信息：

> What are you doing? Qu’est-ce que vous faites ? CC-BY 2.0 (France) Attribution: tatoeba.org #16492 (CK) & #4306545 (gillux)

我们读取句子：

```python
with open(data_path, 'r', encoding='utf-8') as f:
    lines = f.read().strip().split('\n')
```

然后我们统计它们的数量：

```python
>>> len(lines)
229803
```

这已经是一个相当大的数字了，我们将其限制为 50,000 对。我们创建两个列表，分别包含少于 100 个字符的源语言和目标语言句子：

```python
max_len = 100
num_samples = 50000

def create_pairs(lines, max_len, num_samples, shuffle=True):
    src_seqs = []
    tgt_seqs = []
    if shuffle:
        random.shuffle(lines)
    for line in lines:
        src_seq, tgt_seq, _ = line.split('\t')
        if len(src_seq) <= max_len and len(tgt_seq) <= max_len:
            src_seqs.append(src_seq)
            tgt_seqs.append(tgt_seq)
    return src_seqs[:num_samples], tgt_seqs[:num_samples]

tgt_seqs, src_seqs = create_pairs(lines, max_len, num_samples)
```

法语将是源语言，英语是目标语言。我们有：

```python
>>> src_seqs[5]
'Je suis sans argent.'
>>> tgt_seqs[5]
"I haven't got any money."
```

现在我们可以将数据集按 80/20 的比例划分为训练集和验证集。我们计算训练/验证集的索引：

```python
TRAIN_PERCENTAGE = 0.8
train_val = int(TRAIN_PERCENTAGE * num_samples)
```

然后创建这些集合：

```python
train_src_seqs = src_seqs[:train_val]
train_tgt_seqs = tgt_seqs[:train_val]
val_src_seqs = src_seqs[train_val:]
val_tgt_seqs = tgt_seqs[train_val:]
```

这将产生 40,000 个训练样本和 10,000 个验证样本。

### 17.5.4 符号索引化

到目前为止，我们的数据由字符字符串组成。我们现在将它们转换为索引列表。这是我们已经做过几次的过程。语言对将共享与 Vaswani 等人（2017）相同的词汇表。

我们首先从源语言和目标语言训练集中收集字符，并提取字符集：

```python
src_chars = set(''.join(train_src_seqs))
tgt_chars = set(''.join(train_tgt_seqs))
charset = sorted(
    list(set.union(src_chars,
                   tgt_chars)))
```

我们为填充和未知符号以及序列的开始和结束保留四个特殊标记：

```python
special_tokens = ['<pad>', '<unk>', '<s>', '</s>']
```

我们将它们添加到字符集中，并构建索引到标记和标记到索引的字典：

```python
charset = special_tokens + charset
idx2token = dict(enumerate(charset))
token2idx = {char: idx for idx, char in idx2token.items()}
```

我们现在有：

```python
>>> idx2token
{0: '<pad>', 1: '<unk>', 2: '<s>', 3: '</s>', 4: ' ', 5: '!', 6: '"', 7: '$', ...}
```

总共 110 个符号。

我们现在有了将字符字符串列表转换为索引张量列表的数据结构：

```python
def seqs2tensors(seqs, token2idx):
    tensors = []
    for seq in seqs:
        seq = ['<s>'] + list(seq) + ['</s>']
        tensors += torch.tensor([
            list(map(lambda x: token2idx.get(x, 1),
                     seq))])  # <unk> -> 1
    return tensors
```

以及反向转换：

```python
def tensors2seqs(tensors, idx2token):
    seqs = []
    for tensor in tensors:
        tensor = list(tensor)
        seqs += [list(
            map(lambda x: idx2token.get(x.item(), '<unk>'),
                tensor))]
    return seqs
```

我们有：

```python
>>> train_tgt_seqs[:2]
["I've always been very proud of you.", "I'm aware of the consequences."]
```

以及

```python
>>> seqs2tensors(train_tgt_seqs[:2], token2idx)
[tensor([ 2, 36,  9, 75, 58,  4, 54, ...,  3]), tensor([ 2, 36,  9, 66,  4, 54, 76, ...,  3])]
```

### 17.5.5 构建 Transformer 模型

图 17.4 中的数据输入从源序列和目标序列的嵌入开始。我们已经在第 15.​10 节实现了一个`Embedding`类，这里我们重用它。Transformer 本身是上一节中的 PyTorch 类，最后一层只是一个线性模块。我们从这些组件组合一个模型，使其封装了我们需要拟合的所有参数。

*   在`__init__()`方法中，我们创建嵌入层、Transformer 本身和最后的线性层。与 Vaswani 等人（2017）一样，我们共享嵌入权重；

*   在`__forward__()`方法中，我们嵌入源序列和目标序列；我们使用内置的 Transformer 方法创建目标自回归掩码；并将它们传递给 Transformer。我们还传递填充掩码。

我们使用与`nn.Transformer()`类相同的默认值。大部分代码行是参数初始化：

```python
class Translator(nn.Module):
    def __init__(self,
                 d_model=512,
                 nhead=8,
                 num_encoder_layers=6,
                 num_decoder_layers=6,
                 dim_feedforward=2048,  # 4 x d_model
                 dropout=0.1,
                 vocab_size=30000,
                 max_len=128):
        super().__init__()
        self.embedding = Embedding(vocab_size,
                                   d_model,
                                   max_len=max_len)
        self.transformer = nn.Transformer(
            d_model,
            nhead,
            num_encoder_layers,
            num_decoder_layers,
            dim_feedforward,
            dropout,
            batch_first=True)
        self.fc = nn.Linear(d_model, vocab_size)
        self.fc.weight = \
            self.embedding.input_embedding.weight

    def forward(self, src, tgt,
                src_padding, tgt_padding):
        src_embs = self.embedding(src)
        tgt_embs = self.embedding(tgt)
        tgt_mask = \
            nn.Transformer.generate_square_subsequent_mask(
                tgt.size(dim=1))
        x = self.transformer(
            src_embs,
            tgt_embs,
            tgt_mask=tgt_mask,
            src_key_padding_mask=src_padding,
            memory_key_padding_mask=src_padding,
            tgt_key_padding_mask=tgt_padding)
        return self.fc(x)
```

使用这个类，我们创建一个翻译器对象：

```python
translator = Translator(vocab_size=len(idx2token))
```

我们现在可以将我们的 Transformer 应用于输入并检查其输出。我们首先分别格式化源语言和目标语言字符：我们选择一个包含 32 个样本的小批量，将两个字符字符串列表转换为两个张量列表，并填充它们以获得张量：

```python
src_batch = pad_sequence(seqs2tensors(
    train_src_seqs[:32], token2idx),
    batch_first=True, padding_value=0)
tgt_batch = pad_sequence(seqs2tensors(
    train_tgt_seqs[:32], token2idx),
    batch_first=True, padding_value=0)
```

我们现在有两个张量，分别代表源语言和目标语言。
