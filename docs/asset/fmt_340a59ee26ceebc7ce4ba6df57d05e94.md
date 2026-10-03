
SentencePiece 已成为最受欢迎的子词分词器之一。它可以从 GitHub ([`github.com/google/sentencepiece`](https://github.com/google/sentencepiece)) 获取，也可以通过以下命令作为 Python 模块安装：

```bash
pip install sentencepiece
```

## 13.6 Hugging Face 分词器

Hugging Face 公司使用最常见的算法重新实现了一套分词器。它们易于使用且速度非常快。它们附带预训练模型，我们也可以在特定语料库上训练它们。

Hugging Face 分词器在 Python 中共享一个通用 API。一个分词器由一系列类组成的流水线构成：

1. `Normalizer`，用于规范化文本，例如转换为小写、移除重音符号或规范化 Unicode；
2. `PreTokenizer`，例如空格分词器；
3. `Model`，从语料库训练的算法，例如 BPE；
4. `Decoder`，在拥有训练好的模型后，用于分词文本的程序；
5. `PostProcessor`，用于添加一些特殊标记，如开始或结束标记。

我们可以创建一个实现此序列的类，或者重用一个在语料库上训练过的现有类。在下一节中，我们将描述一个预训练的 BPE，然后是如何从头开始构建分词器。

### 13.6.1 预训练的 BPE

在这个实验中，我们将使用 GPT-2 分词器。我们使用以下语句创建模型：

```python
from tokenizers import Tokenizer
tokenizer = Tokenizer.from_pretrained('gpt2')
```

这会下载一个 `tokenizer.json` 文件，其中包含分词器参数以及合并规则。这会用处理组件（例如预分词器）初始化 `tokenizer`。我们可以检查这些组件：

```python
>>> tokenizer.pre_tokenizer
<tokenizers.pre_tokenizers.ByteLevel at 0x7fb3f018c2f0>
>>> tokenizer.model
<tokenizers.models.BPE at 0x7ff3903efd10>
```

在本节的其余部分，我们将使用以下引文展示分词器结果：

```python
ecloges_str = """Exiled from home am I; while, Tityrus, you
Sit careless in the shade"""
```

预分词的结果是：

![一张代码图，展示了一个正则表达式模块，其中包含一个与反转字符串“celebration”中指定模式匹配的子字符串列表。](img/116925_3_En_13_Figaat_HTML.png)

整个分词的结果是：

![一张代码图，展示了该模式，旨在根据字符类别将文本分词为不同类型的单元。](img/116925_3_En_13_Figaau_HTML.png)

### 13.6.2 训练 BPE

我们也可以从头开始创建一个分词器并在语料库上训练它。以下是 BPE 的最小配置：

```python
from tokenizers import Tokenizer, decoders, models, \
    pre_tokenizers, processors, trainers

tokenizer = Tokenizer(models.BPE())
tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=False)
tokenizer.decoder = decoders.ByteLevel()
tokenizer.post_processor = processors.ByteLevel()
trainer = trainers.BpeTrainer(vocab_size=500)
```

我们向训练器指定词表大小，并在存储在文本字符串中的荷马的《伊利亚特》和《奥德赛》上对其进行训练。在此之前，我们将字符串拆分为段落：

```python
trainer = trainers.BpeTrainer(vocab_size=500)
text_sentences = re.split(r'\n+', text)
tokenizer.train_from_iterator(text_sentences, trainer=trainer)
```

训练完成后，我们对我们的引文进行分词：

![一张代码图。导入了正则表达式模块 `re`，并有一个变量 `word`，其中包含一个元组单词列表。提取了单词的匹配项及其起始和结束索引。](img/116925_3_En_13_Figaav_HTML.png)

并保存模型：

```python
tokenizer.save('homer.json')
```

## 13.7 延伸阅读

虽然 BPE 可追溯至 1994 年，但子词分词器在自然语言处理领域却是相当晚近的产物。它们的普及得益于超大规模多语言语料库的出现，以及无法对无限数量的词语进行编码的现实。这或许解释了为何其最初应用于机器翻译领域；参见吴等人（2016）*等*研究。Transformer 模型（Vaswani 等人，2017）使其广为流行，因为子词分词是其标准输入格式。我们将在第 15 章《*自注意力与 Transformer*》中探讨这一架构。

子词分词器包含许多复杂的技术细节，若对其具体实现存疑，最佳途径是阅读其源代码。Karpathy（2022）在 GitHub 上提供了 BPE 的详实教学实现，Kudo（2017）则提供了 SentencePiece 的实现。Hugging Face 团队用 Rust 语言创建了多种子词分词器的快速实现，^(⁴⁵) 并提供了完善的 API 文档。^(⁴⁶)

脚注 123© 作者，经 Springer Nature Switzerland AG 2024 独家许可 P. M. Nugues《Python 自然语言处理》认知技术[`doi.org/10.1007/978-3-031-57549-5_14`](https://doi.org/10.1007/978-3-031-57549-5_14)

# 14. 词性标注与序列标注

Pierre M. Nugues^(1 )(1)瑞典隆德大学计算机科学系

在第 12.5 节中，我们看到同一个词可能具有两种或更多词性，从而导致不同的形态分析或句法解释。单词*can*就是这种歧义的典型例子，因为它可以被标注为两种词性：名词或情态动词。在短语*a can of soup*中它是名词，而在*I can swim*中则是情态动词。

歧义消解，即仅保留一种词性（POS）而舍弃其他词性，通常被称为词性标注或词性赋码。本章将介绍如何利用机器学习技术自动完成这一任务。我们将从最简单的系统逐步过渡到更复杂的系统。首先介绍一种基础的基线技术，然后使用采用独热编码和词嵌入的前馈网络；最后将引入一种称为循环神经网络的新型架构。

## 14.1 解决词性歧义

作为儿童，我们（可能）通过观察词语在句子中的上下文并应用规则，学会了进行人工语法分析。在短语*a can of soup*中，*can*前面是冠词，因此属于名词短语的一部分。由于其前面没有其他词，*can*是名词。在第二个短语*I can swim*中，*can*前面是代词*I*，而代词通常不会出现在名词之前，因此*can*是情态动词。

Voutilainen 和 Järvinen（1995）用以下句子描述了一个更复杂的例子：

> That round table might collapse.

正确的词性标注应为：

> *That*/限定词 *round*/形容词 *table*/名词 *might*/情态动词 *collapse*/动词。

但简单的词典查询或形态分析会产生多种可能的解读，如表 14.1 所示。表 14.1

句子*That round table might collapse*的词性标注歧义

| 词语 | 可能标签 | 使用示例 | UPOS 标签 |
| --- | --- | --- | --- |
| ***That*** | 从属连词 | *That he can swim is good* | SCONJ |
|   | 限定词 | *That white table* | DET |
|   | 副词 | *It is not that easy* | ADV |
|   | 代词 | *That is the table* | PRON |
|   | 关系代词 | *The table that collapsed* | PRON |
| ***round*** | 动词 | *Round up the usual suspects* | VERB |
|   | 介词 | *Turn round the corner* | ADP |
|   | 名词 | *A big round* | NOUN |
|   | 形容词 | *A round box* | ADJ |
|   | 副词 | *He went round* | ADV |
| ***table*** | 名词 | *That white table* | NOUN |
|   | 动词 | *I table that* | VERB |
| ***might*** | 名词 | *The might of the wind* | NOUN |
|   | 情态动词 | *She might come* | AUX |
| ***collapse*** | 名词 | *The collapse of the empire* | NOUN |
|   | 动词 | *The empire can collapse* | VERB |

作为创建自动词性标注器的初步构想，我们可以考虑词语偏好。词典中的大多数词只有一种词性，或对其中一种有强烈偏好，尽管高频词往往更具歧义。基于不同语料库的文本统计显示，在英语和法语中，Merialdo（1994）和 Vergne（1999）报告称，50%至 60%的词具有唯一可能标签，15%至 25%的词仅有两种标签。在这两种语言中，用最常见词性标注单词的成功率超过 75%。Charniak（1993）甚至报告英语的准确率超过 90%。这个数值被称为**基线**。

基线术语在自然语言处理中广泛使用，指代通常易于实现的起点以及相应最小算法所获得的分数。随后我们将使用基线结果来评估更复杂算法带来的改进。

为创建更精确的词性标注器，我们可以编写模拟人类推理的逻辑规则（如本章引言所述），或使用机器学习技术——在标注语料库上训练模型。本章剩余部分将聚焦于机器学习方法。

## 14.2 基线

在开始编写复杂的标注算法之前，让我们先实现基线技术，因为它所需的工作量极少。如前所述，基线方法是用每个词最常见的词性进行标注。我们可以从词性标注语料库（如通用依存关系（UD）仓库中的语料库，参见第 12.3 节）中获取词频统计。在英语 UD 语料库中，最大的是英语网络树库（EWT），包含约 25 万个词，分为训练集、验证集和测试集。

我们从 GitHub 收集训练集、验证集和测试集，并将它们以字符串形式存储在`train_sentences`、`val_sentences`和`test_sentences`中。使用第 12.4 节中的`CoNLL`字典化器，我们从这些字符串创建字典列表，其中列名作为键：

```python
conll_dict = CoNLLDictorizer(col_names)
train_dict = conll_dict.transform(train_sentences)
val_dict = conll_dict.transform(val_sentences)
test_dict = conll_dict.transform(test_sentences)
```

我们使用以下函数统计这种格式化语料库的词性：

```python
def count_word(corpus, word_key='FORM'):
    word_cnt = Counter()
    for sentence in corpus:
        for row in sentence:
            word_cnt[row[word_key]] += 1
    return word_cnt
```

然后，我们使用这个应用于训练集的函数来计算一个词的词性分布：

```python
def distribution(corpus, word_key='FORM', pos_key='UPOS'):
    word_cnt = count_word(corpus, word_key)
    pos_dist = {key: Counter() for key in word_cnt.keys()}
    for sentence in corpus:
        for row in sentence:
            distribution = pos_dist[row[word_key]]
            distribution[row[pos_key]] += 1
    return pos_dist
```

作为预处理，我们可以将字母转换为小写或保持原样。表 14.2 显示了句子*That round table might collapse*中单词的词性分布，计数是在不改变大小写的情况下提取的。

**表 14.2**

EWT 中的词性分布。我们保留了字母的原始大小写

| 单词 | 词性计数 | 最常见词性 | 正确词性 |
| --- | --- | --- | --- |
| That | PRON: 58, DET: 15, SCONJ: 6 | PRON | DET |
| round | NOUN: 4, ADV: 3, ADJ: 2, ADP: 2 | NOUN | ADJ |
| table | NOUN: 14 | NOUN | NOUN |
| might | AUX: 77 | AUX | AUX |
| collapse | NOUN: 2, VERB: 1 | NOUN | VERB |

然后，词性标注器模型只是一个将单词与其最常见词性相关联的字典。我们使用此函数来获取关联：

```python
word_pos = {}
for word in pos_dist:
    word_pos[word] = max(pos_dist[word],
                         key=pos_dist[word].get)
```

词性标注因此非常简单：它只是一个字典查找。表 14.2 显示，在我们高度歧义的句子上，基线准确率仅为 2/5，即 40%。

我们不能直接将标注器应用于测试集，因为它包含训练集中未见过的单词。最后需要决定如何处理这些单词。第一个策略是使用最频繁的标签。为此，我们只需对`word_pos`的值应用一个计数器：

```python
>>> Counter(word_pos.values())
Counter({'NOUN': 7322,
         'PROPN': 3805,
         'VERB': 3412,
         ...
```

然后，我们会将未见过的单词标注为名词。另一个想法是检查哪个标签在不同的语料库上能获得最佳结果。我们为此有验证集，我们将在对测试集进行最终评估之前使用它来调整模型。为了实现此方法，我们计算未见过的单词（即不在`word_pos`字典中的单词）的分布：

```python
def unseen_words_pos_dist(corpus,
                          word_pos,
                          word_key='FORM',
                          pos_key='UPOS'):
    unseen_words = Counter()
    for sentence in corpus:
        for word in sentence:
            if not word[word_key] in word_pos:
                unseen_words[word[pos_key]] += 1
    return unseen_words
```

并将此函数应用于验证集：

```python
>>> unseen_words_pos_dist(val_dict, word_pos)
Counter({'PROPN': 739,
         'NOUN': 622,
         'VERB': 206,
         ...
```

这些结果表明，如果我们选择将未知单词标注为名词，我们会正确 622 次，但如果我们选择将其标注为专有名词，则会正确 739 次。因此，后一种方法更好，我们将把未见过的单词标注为专有名词。

## 14.3 评估

将我们的标注器应用于测试集，我们在英语 EWT 语料库上达到了 86.4%的准确率，并且使用相同的方法，我们在法语 GSD 语料库（Guillaume 等人 2019）上获得了 91.2%的准确率。

在 EWT 和 GSD 语料库中，缩写形式如*can't*、*don't*或*won't*在标注句子中出现两次，如表 14.3 所示，一次是原始形式*can't*，另一次是两个形态解析的词元*can*和*not*。同样在法语中，单词*du*和*des*分别扩展为*de le*和*de les*。我们没有应用任何特定的预处理来移除它们，因为这对最终准确率的影响微不足道。

**表 14.3**

英语句子*I can't remember.*在 EWT 中的标注。注意，在此语料库中，*not*被标注为小品词，而不是更传统的副词

| ID | FORM | LEMMA | UPOS | FEATS |
| --- | --- | --- | --- | --- |
