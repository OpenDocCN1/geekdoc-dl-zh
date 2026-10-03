
本节将探讨 HuggingFace 的预训练模型、TensorFlow 接口及其约定。HuggingFace 提供多种模型，如图 16.1 所示。每个模型专门用于文本分类、问答和序列到序列建模等任务。

图 16.9 展示了 `distilbert-base-uncased-distilled-squad` 模型的 HuggingFace 文档。文档左上角分配了一个问答任务标签，后面是支持的深度学习库 PyTorch、TensorFlow、TFLite、TFSavedModel、训练数据集（例如 `squad`）、模型语言（例如 `en` 代表英语）；许可证和基础模型名称（例如 `DistilBERT`）。

一些模型使用属于同一模型家族的类似算法进行训练。例如，`DistilBERT` 家族有许多模型，如 `distilbert-base-uncased` 和 `distilbert-multilingual-cased`。每个模型名称包含区分大小写或模型语言（如 `en`、`de` 或多语言）等信息。

HuggingFace 文档提供了每个模型家族的详细信息以及各个模型的 API。图 16.10 展示了可用模型列表和 BERT 模型架构变体。

BERT 模型有许多任务变体，如文本分类、问答和 NSP。

这些模型中的每一个都是通过在 BERT 输出之上添加额外层获得的，因为这些输出是输入句子每个词的词向量序列。

![](img/88d4660cb765070eb78d07634d6263a6_434_0.png)

图 16.9 `distilbert-base-uncased-distilled-squad` 模型的文档

## 16.6.2 使用 BERT 分词器

BERT 使用 WordPiece 算法进行分词，以确保每个输入词被划分为子词。

让我们看看如何使用 HuggingFace 库准备输入数据。

```python
# 导入 transformer 包
from transformers import BertTokenizer
# 创建 bert_tokenizer 和示例语句 (utt1) 及词元 (tok1)
btokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
utt1 = "He lived characteristically idle and romantic."
utt1 = "[CLS] " + utt1 + " [SEP]"
tok1 = btokenizer.tokenize(utt1)
```

```python
# 显示 bert 词元
tok1
```

```
['[CLS]',
 'he',
 'lived',
 'characteristic',
 '##ally',
 'idle',
 'and',
 'romantic',
 '.',
 '[SEP]']
```

```python
# 将 bert 词元转换为 ID (id1)
id1 = btokenizer.convert_tokens_to_ids(tok1)
id1
```

```
[101, 2002, 2973, 8281, 3973, 18373, 1998, 6298, 1012, 102]
```

1.  导入 `BertTokenizer`。请注意，不同的模型有不同的分词器，例如，`XLNet` 模型的分词器称为 `XLNetTokenizer`。

2.  在分词器对象上调用 `from_pretrained` 方法并提供模型名称。无需下载预训练的 `bert-base-uncased`（或模型），因为此方法会自行下载模型。

3.  调用 `tokenize` 方法。它通过将所有单词划分为子词来对句子进行分词。

4.  打印词元以检查子词。存在于分词器词汇表中的单词 `he`、`lived`、`idle` 将被保留。`Characteristically` 是一个罕见词，不存在于分词器的词汇表中。因此，分词器将此词拆分为子词 `characteristic` 和 `##ally`。注意 `##ally` 以字符 `##` 开头，以强调这是一个词片段。

5.  调用 `convert_tokens_to_ids`。

由于 `[CLS]` 和 `[SEP]` 词元必须添加到输入句子的开头和结尾，因此需要在前面的代码中手动添加它们，但这些预处理步骤可以在单一步骤中完成。

BERT 提供了一个名为 `encode` 的方法，它可以：

-   为输入句子添加 `CLS` 和 `SEP` 词元
-   通过将词元划分为子词来对句子进行分词
-   将词元转换为其词元 ID

如下直接在输入句子上调用 `encode` 方法：

```python
from transformers import BertTokenizer
btokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
utt2 = "He lived characteristically idle and romantic."
id2 = btokenizer.encode(utt2)
print(id2)
```

```
[101, 2002, 2973, 8281, 3973, 18373, 1998, 6298, 1012, 102]
```

此代码段在单一步骤中输出词元 ID，而不是逐步进行。结果是一个 Python 列表。

由于数据集中的所有输入句子必须具有相等的长度，因为 BERT 无法处理可变长度的句子，因此需要使用参数 `padding='longest'` 将数据集中的最长句子填充到较短的句子。

如果使用 TensorFlow 张量而不是普通列表，还需要编写转换代码。HuggingFace 库提供了 `encode_plus`，将所有这些步骤组合到单个方法中，如下所示：

```python
from transformers import BertTokenizer
btokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
utt3 = "He lived characteristically idle and romantic."
encoded = btokenizer.encode_plus(
    text=utt3,
    add_special_tokens=True,
    padding='longest',
    return_tensors="tf"
)
id3 = encoded["input_ids"]
print(id3)
```

```
tf.Tensor([[ 101 2002 2973 8281 3973 18373 1998 6298 1012 102]], shape=(1, 10), dtype=int32)
```

直接在输入句子上调用 `encode_plus`。它被填充到长度为 10，包括特殊词元 `[CLS]` 和 `[SEP]`。输出是带有词元 ID 的直接 TensorFlow 张量。

通过以下方式验证 `encode_plus()` 的参数列表：

```python
btokenizer.encode_plus?
```

```
Signature:
btokenizer.encode_plus(
    text: Union[str, List[str], List[int]],
    text_pair: Union[str, List[str], List[int], NoneType] = None,
    add_special_tokens: bool = True,
    padding: Union[bool, str, transformers.utils.generic.PaddingStrategy] = False,
    truncation: Union[bool, str, transformers.tokenization_utils_base.TruncationStrategy] = None,
    max_length: Optional[int] = None,
    stride: int = 0,
    is_split_into_words: bool = False,
    pad_to_multiple_of: Optional[int] = None,
    return_tensors: Union[str, transformers.utils.generic.TensorType, NoneType] = None,
    return_token_type_ids: Optional[bool] = None,
    return_attention_mask: Optional[bool] = None,
    return_overflowing_tokens: bool = False,
    return_special_tokens_mask: bool = False,
    return_offsets_mapping: bool = False,
    return_length: bool = False,
    verbose: bool = True,
    **kwargs,
) -> transformers.tokenization_utils_base.BatchEncoding
...
```

BERT 分词器为输入句子提供了多种方法。数据准备并非一蹴而就，但熟能生巧。尝试使用自己的文本运行代码示例。

现在已准备好将转换后的输入句子处理到 BERT 模型并获取 BERT 词向量。

## 16.6.3 BERT 中的词向量

本节将检查 BERT 模型的输出，因为它们是为每个输入词分配的一个向量的词向量序列。BERT 具有特殊的输出格式。让我们先看代码。

```python
from transformers import BertTokenizer, TFBertModel
btokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
bmodel = TFBertModel.from_pretrained("bert-base-uncased")
utt4 = "He was idle."
encoded = btokenizer.encode_plus(
    text=utt4,
    add_special_tokens=True,
    padding='longest',
    max_length=10,
    return_attention_mask=True,
    return_tensors="tf"
)
id4 = encoded["input_ids"]
outputs = bmodel(id4)
```

-   导入 `TFBertModel`。
-   使用 `bert-base-uncased` 预训练模型初始化 BERT 模型。
-   使用 `encode_plus` 将输入句子转换为 BERT 输入格式，并将结果 `tf.Tensor` 捕获到输入变量中。
-   将句子输入 BERT 模型，并使用输出变量捕获输出。

BERT 模型输出是一个包含两个元素的元组。让我们打印输出对的形状：

```python
print(outputs[0].shape)
```

```
(1, 6, 768)
```

```python
print(outputs[1].shape)
```

```
(1, 768)
```

1.  形状，即批处理大小、序列长度和隐藏大小是输出的第一个元素。批处理大小是可以同时馈送到模型的句子数量。当馈送一个句子时，批处理大小为 1。序列长度为 10，因为句子以 `max_length=10` 馈送到分词器并填充到长度 10。`hidden_size` 是 BERT 参数。BERT 架构具有 768 个隐藏层大小，以生成 768 维的词向量。因此，第一个输出元素包含每个词的 768 维向量，意味着它包含 10 个词 x 768 维向量。

2.  第二个输出只是一个 768 维的向量。此向量是 `[CLS]` 词元的词嵌入。由于 `[CLS]` 词元是整个句子的聚合，因此此词元嵌入被视为句子中所有词的池化版本嵌入。输出元组的形状始终是批处理大小，`hidden_size`。它基本上用于收集每个输入句子的 `[CLS]` 词元嵌入。

提取 BERT 嵌入后，可以使用 TensorFlow 和 `tf.keras` 训练文本分类模型。

## 16.7 使用 BERT 重新审视文本分类

部分代码将沿用上一个研讨会的内容，但这次代码更短，因为嵌入层和 LSTM 层将被 BERT 替换，以使用 `tf.keras` 训练一个二元文本分类器。

本节将使用 NLP Workshop6 GitHub 仓库（NLPGitHub 2024）中的电子邮件日志数据集 `emails.csv` 进行垃圾邮件分类。

## 16.7.1 数据准备

在创建使用 BERT 的文本分类模型之前，让我们像上一个研讨会中学到的那样先准备数据：

1.  导入相关模块：

```python
import pandas as pd
import numpy as np
import tensorflow
from tensorflow.keras.layers import Dense, Input
from tensorflow.keras.models import Model
```

2.  读取 `emails.csv` 数据文件。

```python
emails=pd.read_csv("emails.csv",encoding='ISO-8859-1')
emails.head()
```

## 16.7.2 开始构建 BERT 模型

4.  导入 BERT 模型和分词器：

```python
from transformers import BertTokenizer, TFBertModel, BertConfig, TFBertForSequenceClassification
bert_tokenizer = BertTokenizer.from_pretrained("bert-base-uncased")
bmodel = TFBertModel.from_pretrained("bert-base-uncased")
```

1.  导入 `BertTokenizer` 和 BERT 模型 `TFBertModel`。

2.  使用预训练的 `bert-base-uncased` 模型初始化分词器和 BERT 模型。请注意，模型名称以 `TF` 开头，因为所有 HuggingFace 的 TensorFlow 预训练模型名称都以 `TF` 开头。在使用其他 Transformer 模型时，请注意这一点。

# 5. 使用 `BertTokenizer` 处理输入数据：

```python
emails.head()
```

| text | label |
|---|---|
| Subject: naturally irresistible your corporate... | 1 |
| Subject: the stock trading gunslinger fanny i... | 1 |
| Subject: unbelievable new homes made easy im ... | 1 |
| Subject: 4 color printing special request add... | 1 |
| Subject: do not have money , get software cds ... | 1 |

# 6. 再次检查数据库，查看数据是否包含：

```python
messages = emails['text']
labels = emails['label']
len(messages), len(labels)
(5728, 5728)
```

# 7. 使用 BERT 分词器：

```python
input_ids = []
attention_masks = []
for msg in messages:
    bert_inp = bert_tokenizer.encode_plus(
        msg,
        add_special_tokens=True,
        max_length=64,
        padding='max_length',
        truncation=True,
        return_attention_mask=True
    )
    input_ids.append(bert_inp['input_ids'])
    attention_masks.append(bert_inp['attention_mask'])
input_ids = np.asarray(input_ids)
attention_masks = np.array(attention_masks)
labels = np.array(labels)
```

注意：此代码片段将为数据集的每个输入句子生成 token ID，并将它们追加到一个列表中。标签是一个由 0 和 1 组成的类别标签列表。然后，我们将 Python 列表 `input_ids` 和 `labels` 转换为 numpy 数组，以便将它们输入到 Keras 模型中。

8.  使用以下代码定义 Keras 模型：
