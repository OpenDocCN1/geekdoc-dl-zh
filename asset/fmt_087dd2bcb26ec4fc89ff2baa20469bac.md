
## 下一句预测（NSP）

我们创建可能接续也可能不接续的句子对。每对对应一个输入样本，我们训练模型预测第二个句子是否是第一个句子的后续。以下是两个带有两个类别的示例，其中可能被遮蔽的词以明文写出：

- 句子对：(1) Tell me, O Muse, of that ingenious hero (2) Many cities did he visit
- 是否为下一句：`True`

- 句子对：(1) Tell me, O Muse, of that ingenious hero (2) Exiled from home am I;
- 是否为下一句：`False`

## 16.2 创建数据集

Devlin 等人（2019）创建了带有遮蔽词的句子对，以精确匹配这两个任务。作为预训练语料库，BERT 使用了英文维基百科（不包括表格和图表）和 BooksCorpus，总计约 33 亿词。他们将语料库格式化为每行一个句子，文档之间用空行分隔。他们使用 WordPiece 对文本进行分词，参见第 13 章*子词分割*，将词汇表限制为 30,000 个标记。

我们现在将编写一个小程序来实现这些想法。完整的实现可从 Google Research GitHub 仓库获取。⁵⁸

### 16.2.1 输入序列

假设我们已经读取了语料库，将其分割成句子，并将数据集格式化为句子列表，如下所示：

```python
sentences = [
    'Tell me, O Muse, of that ingenious hero',
    'Many cities did he visit'
]
```

对于每对标记为*A*和*B*的句子，我们构建两个输入序列：标记列表和段标识符列表。

1. 我们连接两个段*A*和*B*的标记列表。我们插入两个特殊标记来标记它们的边界：在第一个段的开头插入`[CLS]`，在两个段的末尾都插入`[SEP]`。考虑我们的两个句子，并暂不考虑子词分词，这会产生以下标记：

   > `[CLS] Tell me , O Muse , of that ingenious hero [SEP] Many cities did he visit [SEP]`

2. 在段列表中，我们将段*A*中的每个词替换为 0，段*B*中的每个词替换为 1。

以下是实现此功能的代码，我们将这些对存储在一个字典列表中。一个字典目前包含三个键：`tokens`（标记列表）、`segment_ids`（段标记列表）和`is_next`（一个布尔值，表示两个段是否接续）：

```python
def create_sample(tokens_a, tokens_b, next=True):
    tokens = ['[CLS]'] + tokens_a + ['[SEP]']
    segment_ids = len(tokens) * [0]
    tokens.extend(tokens_b + ['[SEP]'])
    segment_ids += (len(tokens_b) + 1) * [1]
    sample = {'tokens': tokens,
              'segment_ids': segment_ids,
              'is_next': True}
    if not next:
        sample['is_next'] = False
    return sample
```

我们使用以下代码进行分词并创建样本：

```python
import regex as re
pat = r'\p{P}|[^\s\p{P}]+'
tokenized_sents = []
for sent in sentences:
    tokenized_sents += [re.findall(pat, sent)]
dataset = []
for i in range(len(tokenized_sents) - 1):
    sample = create_sample(tokenized_sents[i],
                  tokenized_sents[i + 1])
    dataset += [sample]
```

对于我们的小型数据集，这会产生：

```python
[{'tokens': ['[CLS]', 'Tell', 'me', ',', 'O', 'Muse', ',',
   'of', 'that', 'ingenious', 'hero', '[SEP]', 'Many',
   'cities', 'did', 'he', 'visit', '[SEP]'],
  'segment_ids': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
   1, 1, 1, 1, 1, 1],
  'is_next': True}]
```

### 16.2.2 下一句预测

BERT 的预训练输入由段对组成。在这些对中，有一半的句子是相互接续的，如我们的例子所示。在另一半中，第二个句子是从另一个文档中随机采样的。在 BERT 的原始实现中，输入长度恰好是 128 或 512 个子词标记。为了创建这些对，完整的算法是：

1. 追加语料库中的连续句子，直到达到或超过这个长度；
2. 将结果随机分成两个段*A*和*B*，使得每个段由非空的句子序列组成；
3. 在一半的对中，第二个段不应该是第一个段的后续。对于这些样本，用另一个文档中的句子替换第二个段；
4. 修剪最长段的前部和尾部的多余标记，以匹配长度限制。

这个算法比我们本章中的例子更复杂。我们将其实现留给读者。

一旦我们有了包含连续和非连续段的数据集，我们就可以训练模型了。下一句预测任务是一个二元分类，其中`is_next`布尔值设置为`True`或`False`。它旨在学习句子之间的关系。为此，我们在编码器顶部添加一个线性层，并使用`'[CLS]'`标记的编码值来预测`is_next`，如第 15.14 节和图 15.9 所示。

### 16.2.3 掩码语言模型

此 MLM 任务是一个完形填空测试，其中 Devlin 等人（2019）随机选择 15%的单词进行掩码，且每个样本至少有一个被掩码的单词。这也适用于段落对，对于我们这两个句子，由于我们有 15 个词元，这将对应 3 个单词，例如：

> `[CLS] Tell me , O [MASK] , of that ingenious [MASK] [SEP] Many [MASK] did he visit [SEP]`

下面的程序对句子进行分词，并将 15%的词元替换为`[MASK]`。我们向字典中添加两个键：`masked_pos`，即被掩码单词的位置，以及`masked_tokens`，即它们的值。

```python
def mask_tokens(sample,
                mask_prob=0.15,
                max_predictions=20):
    cand_idx = [
        i for i in range(len(sample['tokens']))
        if sample['tokens'][i] not in ['[CLS]', '[SEP]']]
    mask_cnt = max(1, int(round(len(sample['tokens'])
                                * mask_prob)))
    mask_cnt = min(mask_cnt, max_predictions)
    random.shuffle(cand_idx)
    sample['masked_pos'] = sorted(cand_idx[:mask_cnt])
    sample['masked_tokens'] = [
        token for i, token in
        enumerate(sample['tokens'])
        if i in sample['masked_pos']]
    sample['tokens'] = [
        '[MASK]' if i in sample['masked_pos'] else token
        for i, token in enumerate(sample['tokens'])]
    return sample
```

将此函数应用于我们的数据集，我们得到：

```python
>>> dataset[{'tokens': ['[CLS]', 'Tell', 'me', ',', 'O', '[MASK]', ',',  'of', 'that', 'ingenious', '[MASK]', '[SEP]', 'Many',  '[MASK]', 'did', 'he', 'visit', '[SEP]'], 'segment_ids': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,  1, 1, 1, 1, 1, 1], 'is_next': True, 'masked_pos': [5, 10, 13], 'masked_tokens': ['Muse', 'hero', 'cities']}]
```

通过此过程，模型可能在其他应用中过度依赖`[MASK]`词元进行预测。为了消除这种依赖，在完整实现中，从选出的 15%词元中：

- 80%的情况下，程序保持替换为`[MASK]`不变；
- 10%的情况下，它用随机单词替换掩码；
- 10%的情况下，它保留原始单词。

## 16.3 输入嵌入

一旦我们创建了句子对，我们就将每个词元映射到三个可训练嵌入向量的总和：词元嵌入、段嵌入和词元在句子中的位置嵌入：

- 词汇表中的每个词元（BERT 基础版中有 30,000 个 WordPiece 子词）都与一个特定的嵌入向量相关联；
- 对于段，我们有两个嵌入向量，分别代表第一句或第二句；
- 序列中的每个位置索引都与一个学习到的嵌入向量相关联。两个句子的组合长度小于 512，因此有 512 个位置嵌入。请注意，这与第 15.9 节中编码器的恒定位置编码有所不同。

在 BERT 基础版本中，每个嵌入是一个 768 维的向量。

图 16.1 展示了从上一节简化而来的两个句子的输入：

> Tell me of that hero. Many cities did he visit.

![](img/116925_3_En_16_Fig1_HTML.png)

> 一个框图表示一组词元输入，经过词元嵌入、位置嵌入和段嵌入后，到达输入嵌入。

> 图 16.1

> BERT 输入由两个段组成，由`[CLS]`和`[SEP]`符号界定。输入嵌入是三个可训练嵌入的总和：词元、段和位置。每个嵌入是一个![$$d_{\text{model}}$$](img/116925_3_En_16_Chapter_TeX_IEq1.png)维向量，其中在 BERT 中![$$d_{\text{model}} = 768$$](img/116925_3_En_16_Chapter_TeX_IEq2.png)。

我们去掉了标点符号。对于每个词元，BERT 查找三个对应的向量：词元、段和位置，并将它们相加得到输入表示。图 16.1 中的前两个向量是：![$${E}_{\mathtt {CLS}} + {E}_A + {E}_0$$](img/116925_3_En_16_Chapter_TeX_IEq3.png)和![$${E}_{\text{Tell}} + {E}_A + {E}_1$$](img/116925_3_En_16_Chapter_TeX_IEq4.png)。这 13 个单词的最终输入表示是一个大小为![$$13 \times 768$$](img/116925_3_En_16_Chapter_TeX_IEq5.png)的矩阵，每个单词对应一个向量（行）。

为了获得词嵌入，我们使用 PyTorch 的`Embedding`类。我们首先需要将词元转换为索引，以及五个特殊词元：`['CLS']`、`['UNK']`、`['PAD']`、`['SEP']`和`['MASK']`。我们提取词汇表`vocabulary`、词汇表大小`vocab_size`、词到索引和索引到词的字典。这是我们在本书中多次做过的事情，我们跳过这段代码。我们将填充索引设置为 0。为了存储它们，我们向字典中添加最后两个键：`token_ids`和`masked_ids`。

从荷马的作品中计算这些索引并应用词到索引转换，我们得到我们的小数据集：

```python
>>> dataset[{'tokens': ['[CLS]', 'Tell', 'me', ',', 'O', '[MASK]', ',',  'of', 'that', 'ingenious', '[MASK]', '[SEP]', 'Many',  '[MASK]', 'did', 'he', 'visit', '[SEP]'],  'token_ids': [1897, 1688, 6051, 7, 1209, 1898, 7, 6428,   8726, 5463, 1898, 1899, 1064, 1898, 3680, 5075, 9308, 1899],...}]
```

现在让我们编写一个类来表示这些嵌入。`forward`方法将向量相加，并且根据 Devlin 等人（2019），我们添加 10%的 dropout 并应用层归一化。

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

这产生一个大小为`torch.Size([1, 18, 768])`的张量，因为我们有一个样本，18 个词元，且![$$d_{\text{model}} = 768$$](img/116925_3_En_16_Chapter_TeX_IEq6.png)。

## 16.4 创建批次

训练输入由序列批次组成。我们创建一个函数来从数据集中提取所有输入参数。对于可训练嵌入，我们需要词元和段索引。我们在`BERTEmbedding`类中生成位置索引。对于预测，我们需要知道第二个段是否是第一个段的后续，以及被掩码单词的位置和它们的值：`masked_pos`和`masked_ids`。

与 BERT 不同，在我们的示例中，序列具有不同的长度。我们用填充符号填充词元和序列标识符以创建输入张量。它们在 PyTorch 填充函数和编码器转换器中的默认顺序是`(sequence, batch, d_model)`。我们更喜欢将批次索引放在前面的常见约定，因此我们使用参数`batch_first=True`来改变顺序。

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
```
