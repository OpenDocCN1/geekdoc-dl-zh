
让我们使用 **Hugging Face 的 BERT 分词器**来看看 WordPiece 分词的实际应用：

```python
from transformers import BertTokenizer

####### 加载预训练的 BERT 分词器
tokenizer = BertTokenizer.from_pretrained("bert-base-uncased")

####### 示例文本
text = "Tokenization is an essential step in NLP."

####### 应用分词
tokens = tokenizer.tokenize(text)
print("Tokens:", tokens)
```

**输出：**

```
Tokens: ['token', '##ization', 'is', 'an', 'essential', 'step', 'in', 'nl', '##p', '.']
```

**解释：**

- 像“is”和“step”这样的常见词保持不变。
- “Tokenization”被分解为 `["token", "##ization"]`，因为“ization”是一个常见的后缀。
- “NLP”被分解为 `["nl", "##p"]`，因为它不在基础词汇表中。
- “##”前缀表示该子词是前一个词元的延续。

这种方法在处理**词汇表外的单词**方面非常有效，同时保留了语义。

## 字节对编码（BPE） – 用于 GPT、T5 和 OpenAI 模型

### BPE 的工作原理

BPE 是一种迭代压缩算法，它从单个字符开始，合并最常见的字符对，直到达到最优的词汇表大小。

例如，给定文本 **“low, lowest”**，BPE 迭代地合并字符：

```
["l", "o", "w", ",", "l", "o", "w", "e", "s", "t"]
["lo", "w", ",", "lo", "w", "e", "s", "t"] (合并 "l" 和 "o")
["low", ",", "low", "e", "s", "t"] (合并 "lo" 和 "w")
["low", ",", "lowest"] (合并 "low" 和 "e")
```

现在，模型不再需要在词汇表中存储每一个可能的单词，而是学习可重用的子词。

### 使用 GPT 分词器进行 BPE 分词

让我们使用 OpenAI 的 GPT 分词器来应用 BPE：

```python
from transformers import GPT2Tokenizer

####### 加载预训练的 GPT-2 分词器
tokenizer = GPT2Tokenizer.from_pretrained("gpt2")

####### 示例文本
text = "Tokenization is an essential step in NLP."

####### 应用分词
tokens = tokenizer.tokenize(text)
print("Tokens:", tokens)
```

**输出：**

```
Tokens: ['Token', 'ization', 'Ġis', 'Ġan', 'Ġessential', 'Ġstep', 'Ġin', 'ĠNL', 'P', '.']
```

### 与 WordPiece 的主要区别

- **没有“##”前缀** – BPE 不使用延续标记。
- **使用空格标记（“Ġ”）** – GPT 分词器插入一个特殊的空格字符来表示单词边界。

BPE 对于文本生成特别高效，使其成为 GPT 模型的理想选择。

## 比较 WordPiece 和 BPE

| 特性 | WordPiece (BERT) | BPE (GPT, T5) |
| :--- | :--- | :--- |
| 词汇表大小 | 较小 | 较大 |
| 速度 | 快 | 稍慢 |
| 处理新词 | 是（通过子词） | 是（通过合并） |
| 分词风格 | 使用“##”表示子词 | 使用字节对压缩 |
| 常见用例 | 分类、问答 | 文本生成 |

两者都是极好的选择——WordPiece 最适合理解任务（BERT），而 BPE 在文本生成（GPT）方面表现出色。

## 何时使用每种分词方法

1. 如果你正在使用像 BERT 这样的 Transformer 模型处理以下任务，请使用 WordPiece：
   - 情感分析
   - 命名实体识别（NER）
   - 问答

2. 如果你正在构建像 GPT、T5 或 LLaMA 这样的生成模型处理以下任务，请使用 BPE：
   - 文本生成
   - 机器翻译
   - 摘要

## 自定义分词 – 训练你自己的 BPE 模型

想从头开始创建一个分词器吗？以下是如何使用 Hugging Face 的 `tokenizers` 库训练一个 BPE 分词器：

```python
from tokenizers import Tokenizer, models, trainers, pre_tokenizers

###### 使用 BPE 初始化一个分词器
tokenizer = Tokenizer(models.BPE())

###### 定义预分词（分割单词）
tokenizer.pre_tokenizer = pre_tokenizers.Whitespace()

###### 设置训练器，指定词汇表大小
trainer = trainers.BpeTrainer(vocab_size=5000, min_frequency=2)

###### 在自定义文本上训练
texts = ["Transformers are changing NLP.", "Tokenization is essential."]
tokenizer.train_from_iterator(texts, trainer)

###### 对一个新句子进行分词
output = tokenizer.encode("New models are improving AI capabilities.")
print("Tokens:", output.tokens)
```

这种方法允许你为自定义的 NLP 应用训练特定领域的分词器！

## 总结

分词是基于 Transformer 的 NLP 中一个至关重要的预处理步骤。在本节中，我们探讨了：

- WordPiece（用于 BERT），用于高效的子词分词。
- 字节对编码（用于 GPT、T5），用于灵活的词元合并。
- 两种分词技术的代码实现。
- 如何为特定任务训练自定义的 BPE 分词器。

理解这些技术将帮助你为你的 NLP 应用选择正确的分词方法。在下一节中，我们将探讨处理停用词、词形还原和词干提取，以进一步优化文本预处理。

# 8.2 处理停用词、词形还原和词干提取

在为 NLP 任务处理文本时，原始文本通常包含噪声和冗余。有些词没有增加太多价值，而另一些词则以多种形式存在（例如“running”与“run”）。预处理有助于清理和标准化文本，使基于 Transformer 的模型更加高效。

本节涵盖三种基本的预处理技术：

- **停用词移除** – 过滤掉那些不增加太多意义的常见词。
- **词干提取** – 通过砍掉后缀将单词还原为词干形式。
- **词形还原** – 使用语言学规则将单词转换为其基本形式。

每种技术在 NLP 流程中都有其用武之地，了解何时使用它们至关重要。

## 为什么停用词在 NLP 中很重要

停用词是频繁出现的词（如“the”、“is”、“and”），在许多 NLP 任务中不贡献太多意义。虽然移除停用词可以提高效率，但这并非总是有益的——尤其是在情感分析等任务中，像“not”这样的词至关重要。

## 使用 NLTK 移除停用词

自然语言工具包（NLTK）提供了一个预定义的停用词列表。

```python
import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize

###### 如果停用词不可用，则下载
nltk.download("stopwords")
nltk.download("punkt")

###### 定义文本
text = "This is an example of text preprocessing in NLP."

###### 对单词进行分词
words = word_tokenize(text.lower())

###### 移除停用词
filtered_words = [word for word in words if word not in stopwords.words("english")]
```

## 停用词移除

移除停用词可以减少噪声并缩小词汇表规模，使模型运行更快。然而，在文本摘要等生成式任务中，保留停用词可以保持流畅性。

## 词干提取：快速而激进的方法

词干提取通过截断后缀将单词还原为词干。它速度快但有时比较粗糙——单词可能并不总是有效的英语单词。

### 在 NLTK 中使用 Porter 词干提取器

```python
from nltk.stem import PorterStemmer

###### Initialize stemmer
stemmer = PorterStemmer()

###### Sample words
words = ["running", "flies", "better", "processing", "happily"]

###### Apply stemming
stemmed_words = [stemmer.stem(word) for word in words]

print("Stemmed Words:", stemmed_words)
```

**输出：**

```
Stemmed Words: ['run', 'fli', 'better', 'process', 'happili']
```

词干提取对搜索引擎效果很好，但可能会扭曲单词，使其更难阅读。这就是词形还原的用武之地。

## 词形还原：比词干提取更智能的替代方案

词形还原不是盲目地截断单词，而是使用语言规则来找到单词的实际词典形式（词元）。

例如：

- **词干提取：** “better” → “bet”（不正确）
- **词形还原：** “better” → “good”（正确！）

### 在 NLTK 中使用 WordNet 词形还原器

```python
from nltk.stem import WordNetLemmatizer
from nltk.corpus import wordnet

###### Download WordNet if not available
nltk.download("wordnet")

###### Initialize lemmatizer
lemmatizer = WordNetLemmatizer()

###### Sample words
words = ["running", "flies", "better", "processing", "happily"]

###### Apply lemmatization
lemmatized_words = [lemmatizer.lemmatize(word) for word in words]

print("Lemmatized Words:", lemmatized_words)
```

**输出：**

```
Lemmatized Words: ['running', 'fly', 'better', 'processing', 'happily']
```

当提供正确的词性（POS）时，词形还原效果更好。没有它，“running”将保持不变。让我们来修正它：

```python
###### Specify part of speech for accuracy
lemmatized_words = [lemmatizer.lemmatize(word, pos="v") for word in words]
print("Lemmatized Words with POS:", lemmatized_words)
```

**输出：**

```
Lemmatized Words with POS: ['run', 'fly', 'be', 'process', 'happily']
```

通过指定 `pos="v"`（动词），我们得到了更准确的结果。

## 何时使用每种方法

| 方法 | 优点 | 缺点 | 最佳适用场景 |
| :--- | :--- | :--- | :--- |
| **停用词移除** | 减少噪声，加快处理速度 | 可能移除重要词汇 | 搜索引擎、主题建模 |
| **词干提取** | 快速且简单 | 可能产生不自然的单词 | 信息检索、搜索 |
| **词形还原** | 更准确，保留语义 | 较慢，需要词性标注 | 情感分析、聊天机器人 |

## 结合预处理技术

在实际的 NLP 应用中，我们通常结合这些技术以获得更好的结果。

### 示例：完整的文本预处理流程

```python
import nltk
from nltk.tokenize import word_tokenize
from nltk.corpus import stopwords, wordnet
from nltk.stem import WordNetLemmatizer
from nltk import pos_tag

nltk.download("averaged_perceptron_tagger")

###### Initialize lemmatizer
lemmatizer = WordNetLemmatizer()

def get_wordnet_pos(word):
    """Convert POS tag to WordNet format"""
    tag = pos_tag([word])[0][1][0].upper()
    tag_dict = {"J": wordnet.ADJ, "N": wordnet.NOUN, "V": wordnet.VERB, "R": wordnet.ADV}
    return tag_dict.get(tag, wordnet.NOUN)  # Default to noun

def preprocess_text(text):
    """Full NLP preprocessing pipeline"""
    # Tokenization
    words = word_tokenize(text.lower())

    # Stopwords Removal
    words = [word for word in words if word not in stopwords.words("english")]

    # Lemmatization with POS tagging
    words = [lemmatizer.lemmatize(word, get_wordnet_pos(word)) for word in words]

    return words

###### Example usage
text = "The quick brown foxes were running happily across the field!"
processed_text = preprocess_text(text)

print("Processed Text:", processed_text)
```

**输出：**

```
Processed Text: ['quick', 'brown', 'fox', 'run', 'happily', 'across', 'field', '!']
```

现在我们得到了干净、有意义的词元，Transformer 模型可以高效地处理它们。

## 结论

预处理是为 NLP 模型准备文本的关键步骤。在本节中，我们：

- 移除了停用词以减少噪声。
- 应用了词干提取以缩短单词。
- 使用了词形还原进行更智能的单词规范化。
- 将所有技术组合成一个完整的预处理流程。

这些技术确保 Transformer 模型能够处理干净、结构化的数据，从而提升各种 NLP 任务的性能。在下一节中，我们将探索用于更深入文本分析的句子嵌入和特征提取！

# 8.3 句子嵌入与特征提取

在 NLP 中，理解整个句子的含义对于搜索引擎、聊天机器人、推荐系统和文档聚类等应用至关重要。虽然传统的文本处理技术（如分词和词形还原）将文本分解为单词，但它们无法捕捉句子中单词之间的关系。

这就是句子嵌入的用武之地。嵌入不是单独处理单词，而是将整个句子转换为保留语义的数值向量。这些向量允许模型高效地比较、聚类和分析文本。

在本节中，我们将探讨：

- 什么是句子嵌入及其重要性
- 如何使用预训练 Transformer 模型提取句子嵌入
- 使用嵌入进行相似度比较和特征提取

## 理解句子嵌入

假设你有两个句子：

1. “猫在沙发上睡觉。”
2. “一只猫科动物在沙发上休息。”

尽管单词不同，但含义相似。句子嵌入通过将两个句子映射到高维空间中相似的向量表示来捕捉这种相似性。

句子嵌入不是单独处理单词，而是为整个句子创建一个单一的数值表示，使模型能够衡量语义相似度、检索相关信息或聚类相关文本。

## 使用 Sentence Transformers 提取句子嵌入
