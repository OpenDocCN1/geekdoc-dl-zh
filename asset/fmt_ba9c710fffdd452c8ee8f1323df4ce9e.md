
```python
import matplotlib.pyplot as plt

df["label_name"].value_counts(ascending=True).plot.barh()
plt.title("Frequency of Classes")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_59_0.png)

在这种情况下，我们可以看到数据集严重不平衡；`joy`和`sadness`类别出现频繁，而`love`和`surprise`则稀少约 5-10 倍。处理不平衡数据有多种方法，包括：

- 随机过采样少数类。
- 随机欠采样多数类。
- 从代表性不足的类别中收集更多带标签的数据。

为了在本章中保持简单，我们将使用原始的、不平衡的类别频率。如果你想了解更多关于这些采样技术的内容，我们建议查看 [Imbalanced-learn 库](https://imbalanced-learn.org/)。只需确保不要在创建训练/测试集划分*之前*应用采样方法，否则会导致数据泄露！

现在我们已经查看了类别，让我们看看推文本身。

## 我们的推文有多长？

Transformer 模型有一个最大输入序列长度，称为*最大上下文大小*。对于使用 DistilBERT 的应用，最大上下文大小是 512 个 token，相当于几段文本。正如我们将在下一节看到的，token 是文本的原子单位；目前，我们将 token 视为单个单词。我们可以通过查看每条推文的单词数分布来粗略估计每种情绪的推文长度：

```python
df["Words Per Tweet"] = df["text"].str.split().apply(len)
df.boxplot("Words Per Tweet", by="label_name", grid=False,
           showfliers=False, color="black")
plt.suptitle("")
plt.xlabel("")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_61_0.png)

从图中我们可以看到，对于每种情绪，大多数推文长度在 15 个单词左右，最长的推文也远低于 DistilBERT 的最大上下文大小。超过模型上下文大小的文本需要被截断，如果截断的文本包含关键信息，这可能导致性能下降；在这种情况下，看起来不会成为问题。

现在让我们弄清楚如何将这些原始文本转换为适合 🤗 Transformers 的格式！同时，既然我们不再需要 DataFrame 格式，让我们也重置数据集的输出格式：

```python
emotions.reset_format()
```

## 从文本到 Token

像 DistilBERT 这样的 Transformer 模型不能接收原始字符串作为输入；相反，它们假设文本已经过*分词*和*编码*为数值向量。分词是将字符串分解为模型使用的原子单位的步骤。有几种分词策略可以采用，而将单词最优地拆分为子单元通常是从语料库中学习到的。在查看用于 DistilBERT 的分词器之前，让我们考虑两种极端情况：*字符*分词和*单词*分词。

## 字符分词

最简单的分词方案是将每个字符单独输入模型。在 Python 中，`str`对象在底层实际上是数组，这使我们只需一行代码就能快速实现字符级分词：

```python
text = "Tokenizing text is a core task of NLP."
tokenized_text = list(text)
print(tokenized_text)
```

```
['T', 'o', 'k', 'e', 'n', 'i', 'z', 'i', 'n', 'g', ' ', 't', 'e', 'x', 't', ' ',
 'i', 's', ' ', 'a', ' ', 'c', 'o', 'r', 'e', ' ', 't', 'a', 's', 'k', ' ', 'o',
 'f', ' ', 'N', 'L', 'P', '.']
```

这是一个好的开始，但我们还没完成。我们的模型期望将每个字符转换为整数，这个过程有时称为*数值化*。一个简单的方法是为每个唯一的 token（在这种情况下是字符）分配一个唯一的整数进行编码：

```python
token2idx = {ch: idx for idx, ch in enumerate(sorted(set(tokenized_text)))}
print(token2idx)
```

```
{' ': 0, '.': 1, 'L': 2, 'N': 3, 'P': 4, 'T': 5, 'a': 6, 'c': 7, 'e': 8, 'f': 9,
 'g': 10, 'i': 11, 'k': 12, 'n': 13, 'o': 14, 'r': 15, 's': 16, 't': 17, 'x': 18,
 'z': 19}
```

这为我们提供了从词汇表中每个字符到唯一整数的映射。我们现在可以使用`token2idx`将分词后的文本转换为整数列表：

```python
input_ids = [token2idx[token] for token in tokenized_text]
print(input_ids)
```

```
[5, 14, 12, 8, 13, 11, 19, 11, 13, 10, 0, 17, 8, 18, 17, 0, 11, 16, 0, 6, 0, 7,
 14, 15, 8, 0, 17, 6, 16, 12, 0, 14, 9, 0, 3, 2, 4, 1]
```

每个 token 现在都映射到一个唯一的数字标识符（因此得名`input_ids`）。最后一步是将`input_ids`转换为 one-hot 向量的二维张量。One-hot 向量在机器学习中常用于编码分类数据，这些数据可以是有序的或名义的。例如，假设我们想编码 *Transformers* 电视剧中角色的名字。一种方法是将每个名字映射到一个唯一的 ID，如下所示：

```python
categorical_df = pd.DataFrame(
    {"Name": ["Bumblebee", "Optimus Prime", "Megatron"], "Label ID": [0,1,2]})
categorical_df
```

| | Name | Label ID |
|---|---|---|
| 0 | Bumblebee | 0 |
| 1 | Optimus Prime | 1 |
| 2 | Megatron | 2 |

这种方法的问题在于它在名字之间创造了一种虚构的顺序关系，而神经网络*非常*擅长学习这类关系。因此，我们可以为每个类别创建一个新列，并在该类别为真时分配 1，否则分配 0。在 Pandas 中，可以使用`get_dummies()`函数实现如下：

```python
pd.get_dummies(categorical_df["Name"])
```

| | Bumblebee | Megatron | Optimus Prime |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 2 | 0 | 1 | 0 |

这个 DataFrame 的行就是 one-hot 向量，其中只有一个“热”条目为 1，其他位置均为 0。现在，看看我们的`input_ids`，我们有一个类似的问题：这些元素创建了一个有序尺度。这意味着对两个 ID 进行加法或减法是没有意义的操作，因为结果是一个代表另一个随机 token 的新 ID。

另一方面，两个 one-hot 编码相加的结果很容易解释：两个“热”条目表示相应的 token 共同出现。我们可以通过将`input_ids`转换为张量并应用`one_hot()`函数在 PyTorch 中创建 one-hot 编码，如下所示：

```python
import torch
import torch.nn.functional as F

input_ids = torch.tensor(input_ids)
one_hot_encodings = F.one_hot(input_ids, num_classes=len(token2idx))
one_hot_encodings.shape
```

```
torch.Size([38, 20])
```

对于 38 个输入 token 中的每一个，我们现在都有一个 20 维的 one-hot 向量，因为我们的词汇表由 20 个唯一字符组成。

> **警告**
>
> 始终在`one_hot()`函数中设置`num_classes`很重要，否则 one-hot 向量可能最终会短于词汇表长度（并且需要手动用零填充）。在 TensorFlow 中，等效函数是`tf.one_hot()`，其中`depth`参数扮演`num_classes`的角色。

通过检查第一个向量，我们可以验证在`input_ids[0]`指示的位置出现了一个 1：

```
print(f"Token: {tokenized_text[0]}")
print(f"Tensor index: {input_ids[0]}")
print(f"One-hot: {one_hot_encodings[0]}")
```

```
Token: T
Tensor index: 5
One-hot: tensor([0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
```

从我们的简单示例中可以看出，字符级分词忽略了文本中的任何结构，并将整个字符串视为字符流。虽然这有助于处理拼写错误和罕见词，但主要缺点是像单词这样的语言结构需要从数据中*学习*。这需要大量的计算、内存和数据。因此，字符分词在实践中很少使用。相反，在分词步骤中会保留文本的某些结构。*词分词*是实现这一目标的直接方法，因此让我们看看它是如何工作的。

## 词分词

与其将文本拆分为字符，我们可以将其拆分为单词，并将每个单词映射到一个整数。从一开始就使用单词使模型能够跳过从字符学习单词的步骤，从而降低训练过程的复杂性。

一类简单的词分词器使用空格来分词文本。我们可以通过直接对原始文本应用 Python 的`split()`函数来实现这一点（就像我们之前测量推文长度时所做的那样）：

```
tokenized_text = text.split()
print(tokenized_text)
```

```
['Tokenizing', 'text', 'is', 'a', 'core', 'task', 'of', 'NLP.']
```

由此，我们可以采取与字符分词器相同的步骤，将每个单词映射到一个 ID。然而，我们已经可以看到这种分词方案的一个潜在问题：标点符号没有被考虑在内，因此`NLP.`被视为一个单独的标记。考虑到单词可能包含词形变化、动词变位或拼写错误，词汇表的大小很容易增长到数百万！

> **注意**
>
> 一些词分词器对标点符号有额外的规则。也可以应用词干提取或词形还原，这会将单词规范化为其词干（例如，“great”、“greater”和“greatest”都变成“great”），但代价是丢失文本中的一些信息。

拥有庞大的词汇表是一个问题，因为它要求神经网络具有大量的参数。为了说明这一点，假设我们有 100 万个唯一单词，并希望在神经网络的第一层将 100 万维的输入向量压缩到 1000 维的向量。这是大多数 NLP 架构中的标准步骤，而这一层的权重矩阵将包含 100 万 × 1000 = 10 亿个权重。这已经与最大的 GPT-2 模型⁣相当，该模型总共有大约 15 亿个参数！

自然，我们希望避免如此浪费模型参数，因为模型训练成本高昂，且更大的模型更难维护。一种常见的方法是限制词汇表并丢弃罕见词，例如，只考虑语料库中最常见的 100,000 个单词。不属于词汇表的单词被归类为“未知”并映射到一个共享的 UNK 标记。这意味着我们在词分词过程中丢失了一些潜在的重要信息，因为模型对与 UNK 相关的单词一无所知。

如果能在字符分词和词分词之间找到一个折中方案，既能保留所有输入信息*又能*保留部分输入结构，那不是很好吗？确实存在这样的方案：*子词分词*。

## 子词分词

子词分词背后的基本思想是结合字符分词和词分词的优点。一方面，我们希望将罕见词拆分为更小的单元，以便模型能够处理复杂的单词和拼写错误。另一方面，我们希望将频繁出现的单词保持为独立的实体，以便将输入长度保持在可管理的范围内。子词分词（以及词分词）的主要区别特征在于，它是使用统计规则和算法的混合从预训练语料库中*学习*得到的。

NLP 中有几种常用的子词分词算法，但让我们从 WordPiece⁵ 开始，BERT 和 DistilBERT 分词器就使用了它。理解 WordPiece 工作原理最简单的方法是看它的实际应用。🤗 Transformers 提供了一个方便的`AutoTokenizer`类，允许你快速加载与预训练模型关联的分词器——我们只需调用它的`from_pretrained()`方法，并提供 Hub 上的模型 ID 或本地文件路径。让我们从加载 DistilBERT 的分词器开始：

```
from transformers import AutoTokenizer

model_ckpt = "distilbert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
```

`AutoTokenizer`类属于更大的“auto”类集合，其工作是从检查点的名称自动检索模型的配置、预训练权重或词汇表。这允许你在模型之间快速切换，但如果你希望手动加载特定类，也可以这样做。例如，我们可以这样加载 DistilBERT 分词器：

```
from transformers import DistilBertTokenizer

distilbert_tokenizer = DistilBertTokenizer.from_pretrained(model_ckpt)
```

> **注意**
>
> 当你第一次运行`AutoTokenizer.from_pretrained()`方法时，你会看到一个进度条，显示预训练分词器的哪些参数是从 Hugging Face Hub 加载的。当你第二次运行代码时，它会从缓存中加载分词器，通常位于`~/.cache/huggingface`。

让我们通过向其输入我们简单的“Tokenizing text is a core task of NLP.”示例文本来检查这个分词器的工作原理：

```
encoded_text = tokenizer(text)
print(encoded_text)
```

```
{'input_ids': [101, 19204, 6026, 3793, 2003, 1037, 4563, 4708, 1997, 17953,
2361, 1012, 102], 'attention_mask': [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]}
```

就像字符分词一样，我们可以看到单词已经被映射到`input_ids`字段中的唯一整数。我们将在下一节讨论`attention_mask`字段的作用。现在我们有了`input_ids`，可以使用分词器的`convert_ids_to_tokens()`方法将它们转换回标记：

```
tokens = tokenizer.convert_ids_to_tokens(encoded_text.input_ids)
print(tokens)
```

```
['[CLS]', 'token', '##izing', 'text', 'is', 'a', 'core', 'task', 'of', 'nl',
'##p', '.', '[SEP]']
```

我们可以观察到三件事。首先，一些特殊的`[CLS]`和`[SEP]`标记被添加到了序列的开头和结尾。这些标记因模型而异，但它们的主要作用是指示序列的开始和结束。其次，标记都被转换成了小写，这是这个特定检查点的一个特征。最后，我们可以看到“tokenizing”和“NLP”被拆分成了两个标记，这是合理的，因为它们不是常见词。`##izing`和`##p`中的`##`前缀表示前面的字符串不是空格；任何带有此前缀的标记在将标记转换回字符串时都应与前一个标记合并。`AutoTokenizer`类有一个`convert_tokens_to_string()`方法正是用于此目的，因此让我们将其应用于我们的标记：

```
print(tokenizer.convert_tokens_to_string(tokens))
```

```
[CLS] tokenizing text is a core task of nlp. [SEP]
```

`AutoTokenizer`类还有几个属性可以提供有关分词器的信息。例如，我们可以检查词汇表大小：

```
tokenizer.vocab_size
```

```
30522
```

以及相应模型的最大上下文大小：

```
tokenizer.model_max_length
```

```
512
```

另一个需要了解的有趣属性是模型在前向传播中期望的字段名称：

```
tokenizer.model_input_names
```

```
['input_ids', 'attention_mask']
```

现在我们对单个字符串的分词过程有了基本的了解，让我们看看如何对整个数据集进行分词！

> **警告**
>
> 使用预训练模型时，确保使用与模型训练时相同的分词器*真的*很重要。从模型的角度来看，更换分词器就像打乱词汇表。如果你周围的人都开始随机交换像“house”和“cat”这样的词，你也会很难理解发生了什么！

## 对整个数据集进行分词
