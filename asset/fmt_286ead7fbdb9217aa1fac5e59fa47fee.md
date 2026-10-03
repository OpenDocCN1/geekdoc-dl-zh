
```python
embedding = Embedding(vocab_size, d_model, dropout=dropout)
embedding.input_embedding.weight = nn.Parameter(embedding_table)
```

在创建模型时，我们将此嵌入对象传递给它：

```python
model = Model(embedding,
              d_model,
              nhead,
              num_layers,
              NB_CLASSES + 1,
              dim_feedforward=dim_feedforward,
              dropout=dropout)
```

程序的其余部分：数据集准备和训练循环与第 14.8 节中的相同。训练编码器并在 CoNLL 2003 数据上进行评估，我们无法达到使用 LSTM 所获得的分数。我们将在下一章看到如何通过预训练来改进它们。

## 15.14 应用：分类

我们也可以将编码器应用于文本分类。由于这里只有一个输出，即文本的类别，我们将在输入序列前添加一个特定的起始标记 `[CLS]`，参见图 15.9。然后，我们将使用它的编码向量，即图中的 ![$${\mathbf {h}}_0$$](img/116925_3_En_15_Chapter_TeX_IEq89.png)，作为线性层的输入。收集所有标记影响的多头注意力将使其能够整合句子的语义。使用 softmax 函数，我们将输出类别。这种技术类似于 BERT 系统（Devlin 等人 2019）的技术，我们将在下一章描述。

![](img/116925_3_En_15_Fig9_HTML.png)

使用编码器进行句子分类的架构图。反向流程包括输入序列、输入嵌入和位置编码、编码器、y 0、线性层和类别。

图 15.9

使用编码器进行句子分类

要实现这个想法，我们只需修改上一个类的最后一行：

```python
return self.fc(X)
```

以及 `X` 矩阵，以提取批次中句子的第一个输出向量并将其传递给线性层：

```python
return self.fc(X[:, 0, :])
```

## 15.15 延伸阅读

当 Vaswani 等人在 2017 年提出自注意力和 Transformer 架构时，它们立即引起了相当大的兴趣。作者报告了完整的编码器-解码器架构在翻译性能上的显著提升，不久之后，Devlin 等人（2019）仅使用编码器就在分类任务上超越了当时的最先进水平。这种架构取得了非凡的成功，并催生了无数的变体。这使其成为当今自然语言处理许多领域的主导模型；参见 Lin 等人（2022）的综述。

大量的程序员重新实现了 Transformer 架构。其中，Rush 的《The Annotated Transformer》（2018）是一本有趣的读物，因为它包含了原始论文的文本以及 PyTorch 和 Python notebook 的逐行实现。

像 PyTorch 或 Keras 这样的张量库对 Transformer 有极好的实现。它们的文档，以及在需要时查看其源代码，是极其宝贵的信息来源。最后，Hugging Face（Wolf 等人 2020）是一个开源 Transformer 实现的仓库。

脚注 12© 作者，根据 Springer Nature Switzerland AG 2024 的独家许可。P. M. Nugues《Python 自然语言处理》认知技术[`doi.org/10.1007/978-3-031-57549-5_16`](https://doi.org/10.1007/978-3-031-57549-5_16)

# 16. 预训练编码器：BERT 语言模型

Pierre M. Nugues^(1  )(1)计算机科学系，隆德大学，隆德，瑞典![](img/116925_3_En_16_Figa_HTML.png)

一幅画描绘了一群人坐在长凳和课桌旁。右边一个人握着一台机器的把手。一位年长者正将一些书放入机器顶部的漏斗中。

*En l’an 2000, À l’École*，作者：让-马克·科泰？（来源：[`commons.wikimedia.org/wiki/File:France_in_XXI_Century._School.jpg`](https://commons.wikimedia.org/wiki/File:France_in_XXI_Century._School.jpg)）

到目前为止，除了我们最初使用的 GloVe 嵌入之外，编码器堆栈中填充的是我们在 CoNLL 2003（一个相对较小的标注数据集）上训练的随机参数。Devlin 等人（2019）提出了一种在非常大的原始语料库上预训练模型的方法，该方法在整个语言处理应用领域都找到了应用：来自 Transformer 的双向编码器表示（BERT）。

为了拟合参数，BERT 分两步进行：

1.  第一步本质上归结为在大型数据集上训练一个语言模型。该语言模型预测句子中被遮蔽的词，以及两个句子是否连续。这一步使用原始语料库，不需要标注。它使模型能够学习词与词之间的关联。这一步被称为预训练；

2.  第二步将模型调整到特定应用，例如文本分类或命名实体识别。它需要一个标注数据集，通常小得多，在那里它将进一步更精细地调整参数。这一步被称为微调。

第一步的两个主要支柱是语料库的收集与准备，以及语言模型的创建。我们现在来描述它们，并且为了举例说明这些过程，我们将使用*《奥德赛》*的前两个节选句子：^(⁵⁷)

> 告诉我，缪斯，关于那位足智多谋的英雄
>
> 他到访了许多城市

## 16.1 预训练任务

在第 10 章*《词序列》*中，我们设计了一个语言模型，给定一个词序列，预测下一个词。BERT 的语言模型略有不同。它的灵感来源于完形填空测试（Taylor 1953），我们在第 11.9 节已经见过。

预训练步骤包括两个同时进行的分类任务，其中每个输入样本是一对句子（实际上是词序列）：

1.  掩码语言模型（MLM），我们用一个特殊的掩码标记`[MASK]`替换输入样本中的一些标记。我们训练模型预测被遮蔽词的值，如下例所示（仅限一个句子）：

    输入：Tell me , O [MASK] , of that ingenious [MASK]

    预测：Muse hero

2.  下一句预测（NSP），我们创建可能连续也可能不连续的句子对。每对对应一个输入样本，我们训练模型预测第二句是否是第一句的后续。下面是两个带有两个类别的示例，其中可能被遮蔽的词以明文写出：

    句子对：(1) Tell me , O Muse , of that ingenious hero (2) Many cities did he visit

    是否为下一句：True

    句子对：(1) Tell me , O Muse , of that ingenious hero (2) Exiled from home am I ;

    是否为下一句：False

## 16.2 创建数据集

Devlin 等人（2019）创建了带有遮蔽词的句子对，以精确匹配这两个任务。作为预训练语料库，BERT 使用了英文维基百科（不包括表格和图表）和 BooksCorpus，总计约 33 亿词。他们将语料库格式化为每行一个句子，文档之间用空行分隔。他们使用 WordPiece 对文本进行分词，参见第 13 章*《子词分词》*，将词汇表限制为 30,000 个标记。

我们现在将编写一个小程序来实现这些想法。完整的实现可在 Google Research 的 GitHub 仓库中找到。^(⁵⁸)

### 16.2.1 输入序列

假设我们已经读取了语料库，将其分割成句子，并将数据集格式化为句子列表，如下所示：

```python
sentences = [
    'Tell me, O Muse, of that ingenious hero',
    'Many cities did he visit'
]
```

对于每对标记为*A*和*B*的句子，我们构建两个输入序列：标记列表和段标识符列表。

1.  我们连接两个段*A*和*B*的标记列表。我们插入两个特殊标记来标记它们的边界：在第一个段的开头插入`[CLS]`，在两个段的末尾都插入`[SEP]`。考虑我们的两个句子，并暂且不考虑子词分词，这会产生以下标记：

    > [CLS] Tell me , O Muse , of that ingenious hero [SEP] Many cities did he visit [SEP]

2.  在段列表中，我们将段*A*中的每个词替换为 0，段*B*中的每个词替换为 1。

以下是实现此功能的代码，我们将这些对存储在一个字典列表中。一个字典目前包含三个键：`tokens`（标记列表）、`segment_ids`（段标记列表）和`is_next`（一个布尔值，表示两个段是否连续）：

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

BERT 的预训练输入由段对组成。在这些对中，有一半的句子是连续的，就像我们的例子一样。在另一半中，第二句是从另一个文档中随机采样的。在 BERT 的原始实现中，输入的长度恰好是 128 或 512 个子词标记。为了创建这些对，完整的算法是：

1.  将语料库中的连续句子追加起来，直到达到或超过这个长度；

2.  将结果随机分成两个段*A*和*B*，使得每个段由一个非空的句子序列组成；

3.  在一半的对中，第二个段不应该是第一个段的后续。对于这些样本，用另一个文档中的句子替换第二个段；

4.  修剪最长段的前端和末尾的多余标记，以匹配长度限制。

这个算法比我们本章中的例子更复杂。我们将其实现留给读者。

一旦我们有了一个包含连续和非连续段的数据集，我们就可以训练模型了。下一句预测任务是一个二元分类，其中`is_next`布尔值设置为`True`或`False`。它的设计目的是学习句子之间的关系。为此，我们在编码器顶部添加一个线性层，并使用`'[CLS]'`标记的编码值来预测`is_next`，如第 15.14 节和图 15.9 所示。

### 16.2.3 掩码语言模型

这个 MLM 任务是一个完形填空测试，其中 Devlin 等人（2019）随机选择了 15%的单词进行掩码，每个样本至少有一个被掩码的单词。这也适用于段落对，对于我们两个句子的情况，由于我们有 15 个词元，这将对应 3 个单词，例如：

> [CLS] Tell me , O [MASK] , of that ingenious [MASK] [SEP] Many [MASK] did he visit [SEP]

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

通过这个过程，模型在其他应用中可能过度依赖`[MASK]`词元进行预测。为了消除这种依赖，在完整的实现中，从选出的 15%词元中：

*   80%的情况下，程序保持替换为`[MASK]`不变；

*   10%的情况下，它用随机单词替换掩码；

*   10%的情况下，它保留原始单词。

## 16.3 输入嵌入

一旦我们创建了句子对，我们就将每个词元映射到三个可训练嵌入向量的总和：词元嵌入、段嵌入和词元在句子中的位置嵌入：

*   词汇表中的每个词元（BERT 基础版中有 30,000 个 WordPiece 子词）都与一个特定的嵌入向量相关联；

*   对于段，我们有两个嵌入向量，分别代表第一句或第二句；

*   序列中的每个位置索引都与一个学习到的嵌入向量相关联。两个句子的组合长度小于 512，因此有 512 个位置嵌入。请注意，这与第 15.9 节中编码器的恒定位置编码有所不同。

在 BERT 基础版本中，每个嵌入是一个 768 维的向量。

图 16.1 展示了从上一节简化而来的两个句子的输入：

> Tell me of that hero. Many cities did he visit.

![](img/116925_3_En_16_Fig1_HTML.png)

> 一个框图表示一组词元输入，经过词元嵌入、位置嵌入和段嵌入后，到达输入嵌入。
>
> 图 16.1
>
> BERT 输入由两个段组成，由`[CLS]`和`[SEP]`符号界定。输入嵌入是三个可训练嵌入的总和：词元、段和位置。每个嵌入是一个![$$d_{\text{model}}$$](img/116925_3_En_16_Chapter_TeX_IEq1.png)维向量，其中![$$d_{\text{model}} = 768$$](img/116925_3_En_16_Chapter_TeX_IEq2.png)（BERT 基础版）
