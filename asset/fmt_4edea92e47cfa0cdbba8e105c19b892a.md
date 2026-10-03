
# 16.3 输入表示

我们去掉了标点符号。对于每个词元，BERT 查找三个对应的向量：词元、段和位置，并将它们相加得到输入表示。图 16.1 中的前两个向量是：`E_CLS + E_A + E_0` 和 `E_Tell + E_A + E_1`。这 13 个单词的最终输入表示是一个大小为 `13 × 768` 的矩阵，每个单词对应一个向量（行）。

为了获得词嵌入，我们使用 PyTorch 的 `Embedding` 类。我们需要首先将词元转换为索引，以及五个特殊词元：`['CLS']`、`['UNK']`、`['PAD']`、`['SEP']` 和 `['MASK']`。我们提取词汇表 `vocabulary`、词汇表大小 `vocab_size`、词到索引和索引到词的字典。这是我们在本书中多次做过的事情，我们跳过这段代码。我们将填充索引设置为 0。为了存储它们，我们向字典中添加最后两个键：`token_ids` 和 `masked_ids`。

从荷马的作品中计算这些索引并应用词到索引转换，对于我们的小数据集，我们得到：

```python
>>> dataset[{'tokens': ['[CLS]', 'Tell', 'me', ',', 'O', '[MASK]', ',',  'of', 'that', 'ingenious', '[MASK]', '[SEP]', 'Many',  '[MASK]', 'did', 'he', 'visit', '[SEP]'],  'token_ids': [1897, 1688, 6051, 7, 1209, 1898, 7, 6428,   8726, 5463, 1898, 1899, 1064, 1898, 3680, 5075, 9308, 1899],...}]
```

现在让我们编写一个类来表示这些嵌入。前向方法将向量相加，并且根据 Devlin 等人（2019）的方法，我们添加 10% 的 dropout 并应用层归一化。

```python
class BERTEmbedding(nn.Module):
    def __init__(self, vocab_size,
                 d_model=d_model,
                 maxlen=512,
                 n_segments=2,
                 dropout=0.1):
        super().__init__()
        self.d_model = d_model
        self.tok_embedding = nn.Embedding(vocab_size, d_model,
                                          padding_idx=0)
        self.pos_embedding = nn.Embedding(maxlen, d_model)
        self.seg_embedding = nn.Embedding(n_segments, d_model)
        self.dropout = nn.Dropout(dropout)
        self.layer_norm = nn.LayerNorm(d_model)

    def forward(self, token_ids, segment_ids):
        pos_ids = torch.arange(token_ids.size(dim=1),
                               dtype=torch.long).unsqueeze(0)
        embedding = self.tok_embedding(token_ids) + \
                    self.pos_embedding(pos_ids) + \
                    self.seg_embedding(segment_ids)
        return self.layer_norm(self.dropout(embedding))
```

我们创建一个嵌入对象并将其应用于我们的序列：

```python
embeddings = BERTEmbedding(vocab_size)
embeddings(dataset[0]['token_ids'].unsqueeze(0),
           dataset[0]['segment_ids'].unsqueeze(0))
```

这产生一个大小为 `torch.Size([1, 18, 768])` 的张量，因为我们有一个样本，18 个词元，且 `d_model = 768`。

## 16.4 创建批次

训练输入由序列批次组成。我们创建一个函数来从数据集中提取所有输入参数。对于可训练的嵌入，我们需要词元和段索引。我们在 `BERTEmbedding` 类中生成位置索引。对于预测，我们需要知道第二段是否是第一段的后续，以及被掩码单词的位置和它们的值：`masked_pos` 和 `masked_ids`。

与 BERT 不同，在我们的示例中，序列具有不同的长度。我们用填充符号填充词元和序列标识符以创建输入张量。它们在 PyTorch 填充函数和编码器转换器中的默认顺序是 `(sequence, batch, d_model)`。我们更喜欢将批次索引放在前面的常见约定，因此我们使用参数 `batch_first=True` 来改变顺序。

```python
def make_batch(dataset, start, BATCH_SIZE=BATCH_SIZE):
    tok_ids = []
    seg_ids = []
    masked_pos = []
    masked_ids = []
    y_nsp = []

    if len(dataset) < start + BATCH_SIZE:
        end = len(dataset)
    else:
        end = start + BATCH_SIZE

    for i in range(start, end):
        tok_ids += [dataset[i]['token_ids']]
        masked_pos += [dataset[i]['masked_pos']]
        masked_ids += [dataset[i]['masked_ids']]
        seg_ids += [dataset[i]['segment_ids']]

        if dataset[i]['is_next']:
            y_nsp += [1]
        else:
            y_nsp += [0]

    y_nsp = torch.LongTensor(y_nsp)
    tok_ids = torch.nn.utils.rnn.pad_sequence(tok_ids,
                                              batch_first=True)
    seg_ids = torch.nn.utils.rnn.pad_sequence(seg_ids,
                                              batch_first=True)

    return tok_ids, seg_ids, y_nsp, masked_pos, masked_ids
```

## 16.5 BERT 架构

在其基础版本中，BERT 的架构由 12 层组成，每层有 8 个自注意力头。嵌入维度为 768，且必须能被头数整除。使用第 15.12 节中的 PyTorch 类，我们可以在 `__init__()` 方法中轻松实现它。`forward()` 方法有两个参数：用于计算嵌入的 token 序列和 segment 标识符序列。

由于序列长度不等，我们在批次中使用填充符号对齐了它们。我们创建一个布尔值掩码 `input_mask` 来指示填充的位置。我们通过 `src_key_padding_mask` 参数告知编码器忽略它。这对于从注意力机制中移除相应的符号是必要的。

```python
class BERT(nn.Module):
    def __init__(self, vocab_size,
                 d_model=768,
                 maxlen=128,
                 n_segments=2,
                 nhead=8,
                 num_layers=12):
        super().__init__()
        self.embeddings = BERTEmbedding(vocab_size,
                                        d_model,
                                        maxlen,
                                        n_segments)
        self.encoder_layer = nn.TransformerEncoderLayer(
            d_model,
            batch_first=True,
            nhead=nhead,
            dim_feedforward=4 * d_model)
        self.encoder = nn.TransformerEncoder(
            self.encoder_layer,
            num_layers=num_layers)

    def forward(self, token_ids, segment_ids):
        padding_mask = (token_ids == 0)
        embeddings = self.embeddings(token_ids, segment_ids)
        y = self.encoder(embeddings,
                         src_key_padding_mask=padding_mask)
        return y
```

我们使用默认参数创建一个 `BERT` 对象：

```python
bert = BERT(vocab_size)
```

然后将其应用于一个批次：

```python
tok_ids, seg_ids, _, _, _ = make_batch(dataset, 0)
bert(tok_ids, seg_ids)
```

## 16.6 BERT 预训练

一旦我们构建了 BERT 结构，就可以使用掩码语言模型和下一句预测来训练它。我们在编码器顶部添加两个线性模块，参见图 16.2：

1. 一个模块将使用 `[CLS]` 输出来预测第二句是否是第一句的后续；

   ![](img/116925_3_En_16_Fig2_HTML.png)

   一个框图表示一组 token 输入经过 token 嵌入、位置嵌入、segment 嵌入、输入嵌入、输出嵌入和预测前的线性层。

   图 16.2

   BERT 预训练：`[CLS]` 位置用于预测第二句是否跟随第一句，`[MASK]` 输入用于预测实际单词，此处展示了完美的结果

2. 第二个模块将读取被掩码 token 的输出并预测相应的单词。在原始实现中，掩码语言模型使用 token 嵌入矩阵的权重作为线性层，并添加可训练的偏差。⁵⁹

编码器输出序列中所有 token 的向量。我们只考虑被掩码的单词来计算损失。我们在预测它们的值之前，使用 `extract_rows()` 方法从编码器输出中提取它们。

```python
class BERTLM(nn.Module):
    def __init__(self, vocab_size,
                 d_model=768,
                 maxlen=128,
                 n_segments=2,
                 nhead=8,
                 num_layers=12):
        super().__init__()
        self.bert = BERT(vocab_size, d_model=d_model,
                         maxlen=maxlen,
                         n_segments=n_segments,
                         nhead=nhead,
                         num_layers=num_layers)
        self.masked_lm = nn.Linear(d_model, vocab_size)
        self.masked_lm.weight = self.bert.embeddings.
                                tok_embedding.weight
        self.next_sentence = nn.Linear(d_model, 2)

    def forward(self, token_ids,
                segment_ids,
                masked_pos):
        y = self.bert(token_ids, segment_ids)
        y_lm = self.extract_rows(y, masked_pos)
        y_lm = self.masked_lm(y_lm)
        y_nsp = y[:, 0, :]  # we extract CLS
        y_nsp = self.next_sentence(y_nsp)
        return y_lm, y_nsp

    def extract_rows(self, matrix, row_ids):
        y_lm_pred = []
        for x in range(matrix.size(dim=0)):
            y_lm_pred += [matrix[x, row_ids[x]]]
        return torch.cat(y_lm_pred)
```

我们使用以下代码创建一个语言模型对象：

```python
bert_lm = BERTLM(vocab_size)
```

并将其应用于一个批次：

```python
tok_ids, seg_ids, y_nsp, masked_pos, masked_ids = \
          make_batch(dataset, 0)
Y_lm, Y_nsp = bert_lm(tok_ids, seg_ids, masked_pos)
```

## 16.7 训练循环

对于两种预测，损失都是交叉熵。对于一批输入序列，我们将下一句预测损失的均值和掩码语言模型损失的均值相加。我们使用 `nn.CrossEntropyLoss()` 计算这个交叉熵损失。

我们创建损失函数和优化器：

```python
loss_fn = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(bert_lm.parameters(), lr=0.01)
```

并编写一个训练循环：

```python
for epoch in range(60):
    random.shuffle(dataset)
    loss_sum_lm = 0
    loss_sum_nsp = 0
    bert_lm.train()
    for i in tqdm(range(n_batches)):
        t_ids, s_ids, y_nsp, masked_pos, masked_ids = make_batch(
            dataset, BATCH_SIZE * i)
        y_lm_pred, y_nsp_pred = bert_lm(
            t_ids, s_ids, masked_pos)
        masked_ids = torch.LongTensor(
            [id for ids in masked_ids for id in ids])
        loss_nsp = loss_fn(y_nsp_pred, y_nsp)
        loss_lm = loss_fn(y_lm_pred, masked_ids)
        loss = loss_nsp + loss_lm
        loss_sum_lm += loss_lm.item()
        loss_sum_nsp += loss_nsp.item()
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```
