
# BERT 中的句子相似度

Word2vec 和 GloVe 使用词嵌入来找到两个词之间的语义相似度。然而，句子除了包含两个词之间的关系外，还包含额外的信息。以下一对句子清楚地说明了需要上下文感知的必要性：

狗没有穿过街道，因为它太窄了。

狗没有穿过街道，因为它太累了。

句子相似度的一种技术涉及计算每个句子中单词的词嵌入的平均值，然后计算由此产生的单词嵌入对的余弦相似度。这种方法简单且计算效率高，但它可能不如更复杂的方法那样有效地捕捉句子语义的细微差别，因为它没有考虑到单词的顺序和它们之间的关系。它本质上将句子视为“词袋”。然而，尽管其简单，它仍然可以在许多情况下提供相当好的结果，尤其是在与高质量的词嵌入一起使用时。

请记住，虽然许多词嵌入技术，包括 Word2Vec 和 GloVe，都是通过使用大型语料库的无监督方式训练的，但这并不是所有词嵌入技术都必须无监督的内在要求。还有监督和半监督的词嵌入技术。

## BERT 中的词上下文

列表 6.6 显示了 `bert_context.py` 的内容，说明了 BERT 如何为在不同上下文中使用的相同单词生成不同的词向量。

要运行列表 6.6 中的代码，请确保你已经通过在命令行中输入以下命令安装了 `transformers` 库：

```
pip3 install transformers
```

**注意：** 此代码下载了一个 536 MB 的 BERT 模型。

*列表 6.6: bert_context.py*

```py
import transformers

text1 = "cell phone"

# instantiate a BERT tokenizer and model:
tokenizer = transformers.BertTokenizer.from_pretrained('bert-base-uncased', do_lower_case=True)

nlp = transformers.TFBertModel.from_pretrained('bert-base-uncased')

# hidden layer with embeddings:
input_ids1 = np.array(tokenizer.encode(text1))[None,:]
embedding1 = nlp(input_ids1)

# display text1 and its context:
print("text1:",text1)
print("embedding1[0][0]:")
print(embedding1[0][0])
print()

text2 = "cell mate"
# hidden layer with embeddings:
input_ids2 = np.array(tokenizer.encode(text2))[None,:]
embedding2 = nlp(input_ids2)

# display text2 and its context:
print("text2:",text2)
print("embedding2[0][0]:")
print(embedding2[0][0])
```

列表 6.6 从导入语句开始，然后以与之前代码示例中完全相同的方式初始化变量 `tokenizer`、`nlp`、`input_ids1` 和 `embedding1`。接下来的代码块显示了 `text1` 和 `embedding1[0][0]` 的值。

列表 6.6 的下一部分几乎与之前的代码块相同，基于用 `text2` 替换 `text1`。以下是列表 6.6 的输出：

```py
text1: cell phone
embedding1[0][0]:
tf.Tensor(
[[-0.30501425  0.14509355 -0.18064171 ...
-0.3127299  -0.12173399
  -0.09033043]
 [ 0.80547976 -0.15233847  0.61319923 ...
-0.7498784 0.00167803
  -0.11698578]
 [ 1.0339862  -0.66511637 -0.17642722 ...
-0.24407595 0.03978422
  -0.8694502 ]
 [ 0.87851435  0.10932285 -0.27658027 ...
0.18180653 -0.5829581
  -0.34113947]], shape=(4, 768), dtype=float32)

text2: cell mate
embedding2[0][0]:
tf.Tensor(
[[-0.24141303  0.1146469  -0.13710016 ...
-0.2908613  -0.04577148
   0.2965925 ]
 [ 0.05608664 -1.0035615   0.12738925 ...
-0.30271983  0.17530476
   0.7245784 ]
 [ 0.2818157  -0.28047347 -0.6547173  ...
0.04996978 0.01698243
   0.03285426]
 [ 1.039136   0.12364347  -0.2661501  ...
0.09439699 -0.7794917
  -0.24966209]], shape=(4, 768), dtype=float32)
```

列表 6.6 还生成了以下信息性消息：

```py
Some weights of the model checkpoint at bert-base-uncased were not used when initializing TFBertModel: ['nsp___cls', 'mlm___cls']
- This IS expected if you are initializing TFBertModel from the checkpoint of a model trained on another task or with another architecture (e.g. initializing a BertForSequenceClassification model from a BertForPretraining model).
- This IS NOT expected if you are initializing TFBertModel from the checkpoint of a model that you expect to be exactly identical (initializing a BertForSequenceClassification model from a BertForSequenceClassification model).
All the weights of TFBertModel were initialized from the model checkpoint at bert-base-uncased.
If your task is similar to the task the model of the ckeckpoint was trained on, you can already use TFBertModel for predictions without further training.
```

## 什么是 Sentence-BERT？

Sentence-BERT 是一个基于 BERT LLM 的预训练 LLM，它执行 Sentence-BERT-Networks，这些网络修改了 BERT 和 RoBERTa 架构。然后，输出是一个固定大小的句子嵌入，它通过以下技术生成：

1. 向 `transformers` 的输出添加一个池化操作。
2. 计算所有输出向量的平均值。
3. 计算输出向量的最大时间值。

有几个可下载的预训练 Sentence-BERT 模型可用：

*[`public.ukp.informatik.tu-darmstadt.de/reimers/sentence-transformers/v0.2/`](https://public.ukp.informatik.tu-darmstadt.de/reimers/sentence-transformers/v0.2/)*

现在你已经看到了一个例子，其中 BERT 为在不同上下文中使用的单词生成不同的词向量，让我们看看 BERT 标记，这是下一节的主题。

## 生成 BERT 标记（1）

列表 6.7 展示了 `bert_tokens1.py` 的内容，说明了如何将文本字符串转换为 BERT 兼容字符串，然后将后者字符串分词成 BERT 标记。

*列表 6.7：bert_tokens1.py*

```py
from transformers import BertTokenizer, BertModel

tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')

text1 = "Pizza with four toppings and trimmings."
marked_text1 = "[CLS] " + text1 + " [SEP]"
tokenized_text1 = tokenizer.tokenize(marked_text1)

print("input sentence #1:")
print(text1)
print()

print("Tokens from input sentence #1:")
print(tokenized_text1)
print()

print("Some tokens in BERT:")
print(list(tokenizer.vocab.keys())[1000:1020])
print()
```

列表 6.7 导入了 `BertTokenizer` 和 `BertModel`，并使用前者初始化 `tokenizer` 变量。接下来，将 `text1` 初始化为一个文本字符串，并在 `text1` 前添加 `[CLS]`，然后在其后添加 `[SEP]`。最后初始化的变量是 `tokenized_text1`，它被分配给在 `marked_text1` 上调用 `tokenizer()` 方法的结果。

接下来的三个 `print()` 语句块分别显示了 `text1`、`tokenized_text1` 和一系列 20 个 BERT 标记的内容。运行列表 6.7 中的代码，你会看到以下输出：

```py
input sentence #1:
Pizza with four toppings and trimmings.

Tokens from input sentence #1:
['[CLS]', 'pizza', 'with', 'four', 'topping',
'##s', 'and', 'trim', '##ming', '##s', '.',
'[SEP]']

Some tokens in BERT:
['"', '#', '$', '%', '&', "'", '(', ')', '*', '+',
',', '-', '.', '/', '0', '1', '2', '3', '4', '5']
```

## 生成 BERT 标记（2）

列表 6.8 展示了 `bert_tokens2.py` 的内容，说明了如何将文本字符串转换为 BERT 兼容字符串，然后将后者字符串分词成 BERT 标记。

*列表 6.8：bert_tokens2.py*

```py
from transformers import BertTokenizer, BertModel

tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')

text2 = "I got a book and after I book for an hour, it's time to book it."
marked_text2 = "[CLS] " + text2 + " [SEP]"
tokenized_text2 = tokenizer.tokenize(marked_text2)

print("input sentence #2:")
print(text2)
print()

print("Tokens from input sentence #2:")
print(tokenized_text2)
print()

# Map token strings to their vocabulary indices:
indexed_tokens2 = tokenizer.convert_tokens_to_ids(tokenized_text2)

# Display the words with their indices:
for pair in zip(tokenized_text2, indexed_tokens2):
  print('{:<12} {:>6,}'.format(pair[0], pair))
```

列表 6.8 的前半部分几乎与列表 6.2 的前半部分相同，使用 `text2` 变量而不是 `text1`。

列表 6.8 的下一部分包含两个 `print()` 语句块，分别显示 `text2` 和 `tokenized_text2` 的内容。接下来的代码片段初始化 `indexed_tokens2` 变量，其值为将 `tokenized_text2` 中的标记转换为 id 值的结果。

列表 6.8 的最后部分包含一个循环，显示标记及其关联的 id 值。列表 6.8 的输出如下：

```py
input sentence #2:
I got a book and after I book for an hour, it's time to book it.

Tokens from input sentence #2:
['[CLS]', 'i', 'got', 'a', 'book', 'and', 'after',
'i', 'book', 'for', 'an', 'hour', ',', 'it', "'",
's', 'time', 'to', 'book', 'it', '.', '[SEP]']

[CLS]           101
i             1,045
got           2,288
a             1,037
book          2,338
and           1,998
after         2,044
i             1,045
book          2,338
for           2,005
an            2,019
hour          3,178
,             1,010
it            2,009
'             1,005
s             1,055
time          2,051
to            2,000
book          2,338
it            2,009
.             1,012
[SEP]           102
```

## BERT 家族

BERT（来自谷歌）衍生出了一系列令人瞩目的原始 BERT 模型变体，每个变体都提供了一些有趣的功能。其中一些变体在此列出：

- ALBERT（谷歌）
- 双向和自回归 Transformer（BART）
- BERT（谷歌）
- BIO BERT
- 临床 BERT
- DeBERTa（微软）
- DistilBERT（Hugging Face）
- DOC BERT
- KeyBERT
- Google SMITH
- SBERT
- TinyBERT
- VisualBERT
- XLM-R
- XLNET

前面列表中的一些模型将在以下小节中讨论，你可以在线搜索有关本章未讨论的模型的更多信息。此外，RoBERTa 将在下一节中讨论。

### ALBERT

ALBERT（来自谷歌研究和丰田技术研究所）是用于语言表示自监督学习的轻量级 BERT 的缩写。ALBERT 和 RoBERTa 比 BERT 小得多，但功能远超 BERT。
