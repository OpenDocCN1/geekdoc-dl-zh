
![](img/Image00124.jpg)

# 关于作者

Sergio Ozunawas 毕业于美国大学，获得计算机科学工程学位。他拥有十年的计算机编程经验，其大部分经验与文本处理、数据库系统和自然语言处理（NLP）相关。目前，他为金融和出版行业的公司提供数据库应用咨询服务。

# 目录

- 关于作者
- 目录
- Python 深度学习基础
- 第一部分：循环神经网络
  - 第 1 章：NLTK 简介：分词、词干提取、词形还原、词性标注
    - 自然语言工具包（NLTK）
    - 分词
    - 词干提取与词形还原
      - 词干提取
      - 词形还原
    - 词性标注
  - 第 2 章：NLP 中的词嵌入
    - 什么是词嵌入？
    - 词嵌入的目标
    - 词嵌入的实现：
      - 1) Word2Vec：
        - 1.1) 连续词袋模型（CBOW）
        - 1.2) Skip Gram
      - 2) GloVe：
    - 常见错误：
    - 使用词嵌入的好处：
    - 词嵌入的缺点：
  - 第 3 章：使用循环神经网络（RNN）进行情感分析
    - 导入库和数据集
    - SimpleRNN（也称为 Vanilla RNN）
    - 门控循环单元（GRU）
    - 长短期记忆网络（LSTM）
    - 双向 LSTM 模型
  - 第 4 章：短期记忆
    - LSTM
    - 重要提示：
  - 第 5 章：深度学习 | 长短期记忆网络简介
    - LSTM 的结构：
  - 第 6 章：长短期记忆网络详解
  - 第 7 章：LSTM – 时间反向传播的推导
  - 第 8 章：机器学习 | 使用门控循环单元网络进行文本生成
    - Python3
    - Python3
    - Python3
    - Python3
    - Python3
    - Python3
    - Python3
    - Python3
    - Python3
    - Python3
    - Python3
- 第二部分：生成式学习
  - 第 9 章：自编码器如何工作？
    - 实现一个深度卷积自编码器 –
    - 如何为自编码器添加噪声 –
  - 第 10 章：机器学习 | 使用 TensorFlow 2.0 的自编码器
  - 第 11 章：在 PyTorch 中实现自编码器
    - 编码器结构
    - 解码器结构
    - 潜在空间结构
    - 所需模块
    - 在 Pytorch 中实现自编码器
  - 第 12 章：生成对抗网络（GAN）基础
  - 第 13 章：生成对抗网络（GAN）
    - 什么是生成对抗网络？
    - 为什么最初要开发 GAN？
    - GAN 是如何工作的？
      - 生成器模型
      - 判别器模型
    - 不同类型的 GAN 模型
    - 使用 Pytorch 实现 GAN
      - 步骤 1：导入所需的库
      - 步骤 2：加载数据集
      - 步骤 3：定义后续过程中使用的参数
      - 步骤 4：定义用于构建生成器的实用类
      - 步骤 5：定义用于构建判别器的实用类
      - 步骤 6：构建生成对抗网络
      - 步骤 7：训练生成对抗网络
    - 生成对抗网络（GAN）的应用：
    - 生成对抗网络（GAN）的优势：
    - 生成对抗网络（GAN）的劣势：
  - 第 14 章：生成对抗网络的用例
    - 优势或劣势：
      - 生成对抗网络（GAN）用例的优势：
      - 生成对抗网络（GAN）用例的劣势：
  - 第 15 章：使用 Keras 构建生成对抗网络
  - 第 16 章：循环生成对抗网络（CycleGAN）
  - 第 17 章：StyleGAN – 风格生成对抗网络
- 第三部分：强化学习
  - 第 18 章：深入理解强化学习
    - 为什么监督学习与强化学习不同？
    - 强化学习的工作原理：
    - 策略梯度的缺点：
    - 信用分配困境：
    - 蒙特祖玛的复仇强化学习算法
    - 奖励分片：
  - 第 19 章：汤普森采样简介 | 强化学习
  - 第 20 章：马尔可夫决策过程
    - 强化学习：
    - 什么是状态？
    - 什么是模型？
    - 什么是动作？
    - 什么是奖励？
    - 什么是策略？
  - 第 21 章：贝尔曼方程
  - 第 22 章：机器学习中的元学习
    - 为什么我们需要元学习
    - 学习元参数
    - 元学习方法
    - 各种元学习技术的比较：
    - 元学习的优势：
    - 元学习优化
    - 元学习的应用：
  - 第 23 章：Python 中的 Q 学习



# Python 深度学习基础

# 第一部分：循环神经网络

## 第一章：NLTK 入门：分词、词干提取、词形还原、词性标注

自然语言处理是人工智能的一个广泛子领域，涉及对文本数据的处理和预测。Python 以其为各种机器学习/深度学习任务提供的丰富库而闻名——在自然语言处理任务方面，它当然也不例外。

自然语言工具包是用于执行各种自然语言处理任务的最庞大的 Python 库之一。从文本预处理等基础任务到文本向量化表示等任务——NLTK 的 API 涵盖了所有内容。在本文中，我们将熟悉 NLTK 的基础知识，并执行一些关键的自然语言处理任务：分词、词干提取、词形还原和词性标注。

### 自然语言工具包

如前所述，NLTK 是 Python 用于执行人类语言相关任务的 API 库。它可以对文本数据执行各种操作，如分类、分词、词干提取、标注、解析、语义推理等。

### 安装

NLTK 可以简单地使用`pip`安装，或运行以下代码。

```
pip install nltk
```

### 访问其他资源

要使用其他资源，例如英语以外的语言资源——你可以在 Python 脚本中运行以下命令。这只需在系统中首次运行时执行一次。

```python
import nltk
nltk.download('all')
```

现在，我们已经在系统中成功安装了 NLTK，让我们使用 NLTK 对文本数据执行一些基本操作。

### 分词

分词是指将文本分解为更小的单元。它包括将段落分成句子，将句子分成单词。这是任何自然语言处理流程的初始步骤之一。让我们看看 NLTK 提供的两种主要分词类型：

#### 词分词

它涉及将文本分解为单词。

"I study Machine Learning on GeeksforGeeks." 将被词分词为

`['I', 'study', 'Machine', 'Learning', 'on', 'GeeksforGeeks', '.']`。

#### 句子分词

它涉及将文本分解为单个句子。

示例：

"I study Machine Learning on GeeksforGeeks. Currently, I'm studying NLP"

将被句子分词为

`['I study Machine Learning on GeeksforGeeks.', 'Currently, I'm studying NLP.']`

在 Python 中，这两种分词都可以在 NLTK 中实现如下：

```python
# 使用 NLTK 进行分词
from nltk import word_tokenize, sent_tokenize

sent = "GeeksforGeeks is a great learning platform. It is one of the best for Computer Science students."
print(word_tokenize(sent))
print(sent_tokenize(sent))
```

输出：

```
['GeeksforGeeks', 'is', 'a', 'great', 'learning', 'platform', '.',
 'It', 'is', 'one', 'of', 'the', 'best', 'for', 'Computer', 'Science', 'students', '.']

['GeeksforGeeks is a great learning platform.',
 'It is one of the best for Computer Science students.']
```

### 词干提取和词形还原

在处理自然语言时，我们对单词的形式不太感兴趣——相反，我们关心的是单词想要传达的含义。因此，我们尝试将语言中的每个单词映射到其根/基本形式。这个过程称为规范化。

例如，单词‘play’、‘plays’、‘played’和‘playing’传达相同的动作——因此，我们可以将它们全部映射到其基本形式，即‘play’。

现在，有两种广泛使用的规范化技术：词干提取和词形还原。

#### 词干提取

词干提取通过移除单词的词缀从屈折形式生成基本词。它有一套预定义的规则来管理这些词缀的删除。必须注意的是，词干提取器可能并不总是产生语义上有意义的基本词。词干提取器比词形还原器更快，计算成本更低。

在下面的代码中，我们将使用 Porter 词干提取器——最广泛使用的词干提取器之一——对单词进行词干提取：

```python
from nltk.stem import PorterStemmer

# 创建 PorterStemmer 类的对象
porter = PorterStemmer()
print(porter.stem("play"))
print(porter.stem("playing"))
print(porter.stem("plays"))
print(porter.stem("played"))
```

输出：

```
play
play
play
play
```

我们可以看到，单词‘play’的所有变体都已简化为同一个单词——‘play’。在这种情况下，输出是一个有意义的单词‘play’。然而，情况并非总是如此。让我们举一个例子。

请注意，这些组存储在词形还原器中；不像词干提取器那样移除词缀。

```python
from nltk.stem import PorterStemmer

# 创建 PorterStemmer 类的对象
porter = PorterStemmer()
print(porter.stem("Communication"))
```

输出：

```
commun
```

词干提取器将单词‘communication’简化为基本词‘commun’，这本身是无意义的。

#### 词形还原

词形还原涉及将同一单词的屈折形式分组。通过这种方式，我们可以找到任何单词的基本形式，该形式在本质上是有意义的。这里的基本形式称为词元。

词形还原器比词干提取器更慢，计算成本更高。

示例：

'play'、'plays'、'played'和'playing'的词元是'play'。

在 Python 中，这两种分词都可以在 NLTK 中实现如下：

```python
from nltk.stem import WordNetLemmatizer

# 创建 WordNetLemmatizer 类的对象
lemmatizer = WordNetLemmatizer()
print(lemmatizer.lemmatize("plays", 'v'))
print(lemmatizer.lemmatize("played", 'v'))
print(lemmatizer.lemmatize("play", 'v'))
print(lemmatizer.lemmatize("playing", 'v'))
```

输出：

```
play
play
play
play
```

请注意，在词形还原器中，我们需要将单词的词性与单词一起作为函数参数传递。

此外，词干提取器总是产生有意义的基本词。让我们以词干提取器为例的相同例子为例。

```python
from nltk.stem import WordNetLemmatizer

# 创建 WordNetLemmatizer 类的对象
lemmatizer = WordNetLemmatizer()
print(lemmatizer.lemmatize("Communication", 'v'))
```

输出：

```
Communication
```

### 词性标注

词性标注是指将句子中的每个单词分配到其词性。它很重要，因为它有助于更好地了解句子的句法结构。

示例：

"GeeksforGeeks is a Computer Science platform."

让我们看看 NLTK 的词性标注器将如何标注这个句子。

在 Python 中，这两种分词都可以在 NLTK 中实现如下：

```python
from nltk import pos_tag
from nltk import word_tokenize

text = "GeeksforGeeks is a Computer Science platform."
tokenized_text = word_tokenize(text)
tags = tokens_tag = pos_tag(tokenized_text)
```

输出：

```
[('GeeksforGeeks', 'NNP'),
 ('is', 'VBZ'),
 ('a', 'DT'),
 ('Computer', 'NNP'),
 ('Science', 'NNP'),
 ('platform', 'NN'),
 ('.', '.')]
```

## 第二章：自然语言处理中的词嵌入

### 什么是词嵌入？

它是一种表示单词和文档的方法。词嵌入或词向量是一种数值向量输入，它在低维空间中表示一个单词。它允许具有相似含义的单词具有相似的表示。它们也可以近似含义。一个具有 50 个值的词向量可以表示 50 个独特的特征。

特征：任何将单词相互关联的事物。例如：年龄、运动、健身、就业等。每个词向量都有与这些特征相对应的值。

### 词嵌入的目标

*   降低维度
*   使用一个单词来预测其周围的单词
*   必须捕获词间语义

### 如何使用词嵌入？



# 词嵌入

词嵌入被用作机器学习模型的输入。

获取词语 ——> 给出其数值表示 ——> 用于训练或推理

它们也用于表示或可视化用于训练它们的语料库中任何潜在的使用模式。

## 词嵌入的实现

词嵌入是一种从文本中提取特征的方法，以便我们可以将这些特征输入到机器学习模型中来处理文本数据。它们试图保留句法和语义信息。诸如词袋模型（BOW）、`CountVectorizer` 和 `TFIDF` 等方法依赖于句子中的词频，但不保存任何句法或语义信息。在这些算法中，向量的大小是词汇表中的元素数量。如果大多数元素为零，我们可以得到一个稀疏矩阵。大的输入向量意味着大量的权重，这将导致训练所需的计算量很高。词嵌入为这些问题提供了解决方案。

让我们举一个例子来理解如何通过使用在特定条件下最常用的表情符号来生成词向量，并将每个表情符号转换为一个向量，而条件将作为我们的特征。

| 开心 | ???? | ???? | ???? |
| --- | --- | --- | --- |
| 悲伤 | ???? | ???? | ???? |
| 兴奋 | ???? | ???? | ???? |
| 生病 | ???? | ???? | ???? |

这些表情符号的向量将是：

`[开心, 悲伤, 兴奋, 生病]`

`???? =[1,0,1,0]`

`???? =[0,1,0,1]`

`???? =[0,0,1,1]`

.....

类似地，我们也可以根据给定的特征为不同的单词创建词向量。具有相似向量的单词很可能具有相同的含义或用于传达相同的情感。

在本文中，我们将讨论两种获取词嵌入的不同方法：

### 1) Word2Vec

在 `Word2Vec` 中，每个词都被分配一个向量。我们从一个随机向量或独热向量开始。

独热向量：一种表示，其中向量中只有一位是 1。如果语料库中有 500 个单词，那么向量长度将是 500。在为每个词分配向量后，我们取一个窗口大小并遍历整个语料库。在此过程中，我们使用两种神经网络嵌入方法：

#### 1.1) 连续词袋模型（CBOW）

在这个模型中，我们尝试将窗口中的邻近词拟合到中心词。

![`media.geeksforgeeks.org/wp-content/uploads/20200904032437/cbow.png`](img/Image00000.jpg)

#### 1.2) Skip Gram

在这个模型中，我们尝试使中心词更接近邻近词。它与 CBOW 模型完全相反。研究表明，这种方法能产生更有意义的嵌入。

![`media.geeksforgeeks.org/wp-content/uploads/20200904034523/skipgram.png`](img/Image00001.jpg)

应用上述神经网络嵌入方法后，经过多次遍历语料库，我们得到了每个词的训练后向量。这些训练后的向量保留了句法或语义信息，并被转换为低维表示。具有相似含义或语义信息的向量在空间中彼此靠近。

### 2) GloVe

这是另一种创建词嵌入的方法。在这种方法中，我们获取语料库并遍历它，得到每个词与语料库中其他词的共现关系。通过这个过程，我们得到一个共现矩阵。彼此相邻出现的词的值为 1，如果相隔一个词则为 1/2，相隔两个词则为 1/3，以此类推。

让我们举一个例子来理解矩阵是如何创建的。我们有一个小语料库：

**语料库：**

It is a nice evening.

Good Evening!

Is it a nice evening?

| | it | is | a | nice | evening | good |
| --- | --- | --- | --- | --- | --- | --- |
| it | 0 | | | | | |
| is | 1+1 | 0 | | | | |
| a | 1/2+1 | 1+1/2 | 0 | | | |
| nice | 1/3+1/2 | 1/2+1/3 | 1+1 | 0 | | |
| evening | 1/4+1/3 | 1/3+1/4 | 1/2+1/2 | 1+1 | 0 | |
| good | 0 | 0 | 0 | 0 | 1 | 0 |

矩阵的上半部分将是下半部分的镜像。我们也可以考虑一个窗口框架，通过移动框架直到语料库末尾来计算共现。这有助于收集关于词语使用上下文的信息。

最初，每个词的向量是随机分配的。然后我们取两对向量，看看它们在空间中有多接近。如果它们一起出现的频率更高，或者在共现矩阵中的值更高，但在空间中相距很远，那么它们会被拉近。如果它们彼此接近但很少或不经常一起使用，那么它们在空间中会被移开。

经过上述过程的多次迭代，我们将得到一个近似于共现矩阵信息的向量空间表示。`GloVe` 在语义和句法捕捉方面的性能都优于 `Word2Vec`。

## 预训练词嵌入模型

人们通常使用预训练模型进行词嵌入。其中一些是：

*   `SpaCy`

*   `fastText`

*   `Flair` 等。

## 常见错误

*   在部署模型时，你需要使用与创建词嵌入训练数据时完全相同的处理流程。如果你使用不同的分词器或处理空白、标点等的不同方法，你可能会得到不兼容的输入。

*   你的输入中没有预训练向量的词。这类词被称为词汇表外词（OOV）。你可以做的是将这些词替换为“UNK”（表示未知），然后单独处理它们。

*   维度不匹配：向量可以有多种长度。如果你用长度为 400 的向量训练了一个模型，然后在推理时尝试使用长度为 1000 的向量，你将会遇到错误。因此，请确保在整个过程中使用相同的维度。

## 使用词嵌入的好处

*   比手工构建的模型（如使用图嵌入的 `WordNet`）训练速度快得多

*   几乎所有现代 NLP 应用都从嵌入层开始

*   它存储了意义的近似表示

## 词嵌入的缺点

*   可能非常消耗内存

*   它依赖于语料库。任何潜在的偏差都会影响你的模型

*   它无法区分同音词。例如：brake/break, cell/sell, weather/whether 等。

# 第三章：使用循环神经网络（RNN）进行情感分析

当需要捕捉信息序列时（另一个用例可能包括时间序列、下一个词预测等），循环神经网络（`RNN`）就派上用场了。由于其内部记忆因素，它能记住过去的序列以及当前的输入，这使其能够捕捉上下文，而不仅仅是单个词。为了更好地理解，请阅读 GeeksforGeeks 上的文章《循环神经网络导论》及相关文章。

我们将使用 `Tensorflow` 进行情感分析，以理解文本分类！

## 导入库和数据集

*   Python3

```python
from tensorflow.keras.layers import SimpleRNN, LSTM, GRU, Bidirectional, Dense, Embedding
from tensorflow.keras.datasets import imdb
from tensorflow.keras.models import Sequential
import numpy as np
```

我们将使用 `Keras` 的 IMDB 数据集。词汇表大小是一个参数，用于获取包含整个文本数据语料库中给定数量最常见词的数据。

*   Python3

```python
# 获取包含整个文本评论数据语料库中
# 5000 个最常见词的评论
vocab_size = 5000
(x_train, y_train), (x_test, y_test) = imdb.load_data(num_words=vocab_size)
print(x_train[0])
```

输出：

```
[1, 14, 22, 16, 43, 530, 973, 1622, 1385, 65, 458, 4468, 66,3941, 4, 173, 36, 256, 5, 25, 100, 43, 838, 112, 50, 670, 2, 9, 35, 480, 284, 5, 150, 4, 172,
112, 167, 2, 336, 385, 39, 4, 172, 4536, 1111, 17, 546, 38, 13, 447, 4, 192, 50, 16, 6, 147, 2025, 19, 14, 22,
```



4, 1920, 4613, 469, 4, 22, 71, 87, 12, 16, 43, 530, 38, 76, 15, 13, 1247, 4, 22, 17, 515, 17, 12, 16, 626, 18,

2, 5, 62, 386, 12, 8, 316, 8, 106, 5, 4, 2223, 2, 16, 480, 66, 3785, 33, 4, 130, 12, 16, 38, 619, 5, 25, 124,

..]

这些是单词的索引值，因此我们看不到任何评论内容。

*   Python3

```python
# 从 word_index 字典中获取所有单词
word_idx = imdb.get_word_index()
# 原本是值的索引号，而不是键，
# 因此将索引转换为键，单词转换为值
word_idx = {i: word for word, i in word_idx.items()}
# 再次打印评论
print([word_idx[i] for i in x_train[0]])
```

输出：

['the', 'as', 'you', 'with', 'out', 'themselves', 'powerful', 'lets', 'loves', 'their', 'becomes', 'reaching', 'had', 'journalist', 'of', 'lot', 'from', 'anyone', 'to', 'have', 'after', 'out', 'atmosphere', 'never', 'more', 'room', 'and', 'it', 'so', 'heart', 'shows', 'to', 'years', 'of', 'every', 'never', 'going', 'and', 'help', 'moments', 'or', 'of', 'every', 'chest', 'visual', 'movie', 'except', 'her', 'was', 'several', 'of', 'enough', 'more', 'with', 'is', 'now', 'current', 'film', 'as', 'you', 'of', 'mine', 'potentially', 'unfortunately', 'of', 'you', 'than', 'him', 'that', 'with', 'out', 'themselves', 'her', 'get', 'for', 'was', 'camp', 'of', 'you', 'movie', 'sometimes', 'movie', 'that', 'with', 'scary', 'but', 'and', 'to', 'story', 'wonderful', 'that', 'in', 'seeing', 'in', 'character', 'to', 'of', '70s', 'and', 'with', 'heart', 'had', 'shadows', 'they', 'of', 'here', 'that', 'with', 'her', 'serious', 'to', 'have', 'does', 'when', 'from', 'why', 'what', 'have', 'critics', 'they', 'is', 'you', 'that', "isn't", 'one', 'will', 'very', 'to', 'as', 'itself', 'with', 'other', 'and', 'in', 'of', 'seen', 'over', 'and', 'for', 'anyone', 'of', 'and', 'br', "show's", 'to', 'whether', 'from', 'than', 'out', 'themselves', 'history', 'he', 'name', 'half', 'some', 'br', 'of', 'and', 'odd', 'was', 'two', 'most', 'of', 'mean', 'for', '1', 'any', 'an', 'boat', 'she', 'he', 'should', 'is', 'thought', 'and', 'but', 'of', 'script', 'you', 'not', 'while', 'history', 'he', 'heart', 'to', 'real', 'at', 'and', 'but', 'when', 'from', 'one', 'bit', 'then', 'have', 'two', 'of', 'script', 'their', 'with', 'her', 'nobody', 'most', 'that', 'with', "wasn't", 'to', 'with', 'armed', 'acting', 'watch', 'an', 'for', 'with', 'and', 'film', 'want', 'an']

让我们检查一下这个数据集中评论的长度范围。

*   Python3

```python
# 获取评论的最小和最大长度
print("Max length of a review:: ", len(max((x_train+x_test), key=len)))
print("Min length of a review:: ", len(min((x_train+x_test), key=len)))
```

输出：

Max length of a review::  2697

Min length of a review::  70

我们看到最长的评论有 2697 个单词，最短的有 70 个。在使用神经网络时，将所有输入调整为固定大小非常重要。为了实现这个目标，我们将对评论句子进行填充。

*   Python3

```python
from tensorflow.keras.preprocessing import sequence
# 将所有评论的固定长度保持为最多 400 个单词
max_words = 400
x_train = sequence.pad_sequences(x_train, maxlen=max_words)
x_test = sequence.pad_sequences(x_test, maxlen=max_words)
x_valid, y_valid = x_train[:64], y_train[:64]
x_train_, y_train_ = x_train[64:], y_train[64:]
```

## SimpleRNN（也称为 Vanilla RNN）

它们是循环神经网络最基本的形式，试图记忆序列信息。然而，它们存在梯度爆炸和梯度消失的固有问题。要详细了解 RNN 的工作原理及其局限性，请阅读文章《循环神经网络解释》。

*   Python3

```python
# 将每个单词的嵌入大小固定为 32
embd_len = 32
# 创建一个 RNN 模型
RNN_model = Sequential(name="Simple_RNN")
RNN_model.add(Embedding(vocab_size,
                        embd_len,
                        input_length=max_words))
# 在堆叠（多于一层 RNN）的情况下
# 使用 return_sequences=True
RNN_model.add(SimpleRNN(128,
                        activation='tanh',
                        return_sequences=False))
RNN_model.add(Dense(1, activation='sigmoid'))
# 打印模型摘要
print(RNN_model.summary())
# 编译模型
RNN_model.compile(
    loss="binary_crossentropy",
    optimizer='adam',
    metrics=['accuracy'])
# 训练模型
history = RNN_model.fit(x_train_, y_train_,
                        batch_size=64,
                        epochs=5,
                        verbose=1,
                        validation_data=(x_valid, y_valid))
# 打印模型在测试数据上的得分
print()
print("Simple_RNN Score---> ", RNN_model.evaluate(x_test, y_test, verbose=0))
```

输出：

![`media.geeksforgeeks.org/wp-content/uploads/20220913161122/Capture1.JPG`](img/Image00002.jpg)

RNN 的原始形式为我们提供了 64.95% 的测试准确率。Simple RNN 的局限性在于，由于其梯度消失问题，它无法很好地处理长句子。

## 门控循环单元（GRU）

GRU 是知名度较低但同样强大的算法，用于解决简单 RNN 的局限性。请阅读文章《门控循环单元网络》以更好地理解其工作原理。

*   Python3

```python
# 定义 GRU 模型
gru_model = Sequential(name="GRU_Model")
gru_model.add(Embedding(vocab_size,
                        embd_len,
                        input_length=max_words))
gru_model.add(GRU(128,
                  activation='tanh',
                  return_sequences=False))
gru_model.add(Dense(1, activation='sigmoid'))
# 打印摘要
print(gru_model.summary())
# 编译模型
gru_model.compile(
    loss="binary_crossentropy",
    optimizer='adam',
    metrics=['accuracy'])
# 训练 GRU 模型
history2 = gru_model.fit(x_train_, y_train_,
                         batch_size=64,
                         epochs=5,
                         verbose=1,
                         validation_data=(x_valid, y_valid))
# 打印模型在测试数据上的得分
print()
print("GRU model Score---> ", gru_model.evaluate(x_test, y_test, verbose=0))
```

输出：

![`media.geeksforgeeks.org/wp-content/uploads/20220913161302/Capture2.JPG`](img/Image00003.jpg)

GRU 的测试准确率为 88.14%。GRU 是 RNN 的一种形式，比简单 RNN 更好，并且由于其相对较少的训练参数，通常比 LSTM 更快。

## 长短期记忆（LSTM）

LSTM 在捕捉序列信息记忆方面优于简单 RNN。要了解 LSTM 的理论方面，请访问文章《长短期记忆网络解释》。由于比 GRU 更复杂，其训练速度较慢，但通常，LSTM 比 GRU 提供更高的准确率。

*   Python3

```python
# 定义 LSTM 模型
lstm_model = Sequential(name="LSTM_Model")
lstm_model.add(Embedding(vocab_size,
                         embd_len,
                         input_length=max_words))
lstm_model.add(LSTM(128,
                    activation='relu',
                    return_sequences=False))
lstm_model.add(Dense(1, activation='sigmoid'))
# 打印模型摘要
print(lstm_model.summary())
# 编译模型
lstm_model.compile(
    loss="binary_crossentropy",
    optimizer='adam',
    metrics=['accuracy'])
# 训练模型
history3 = lstm_model.fit(x_train_, y_train_,
                          batch_size=64,
                          epochs=5,
                          verbose=2,
                          validation_data=(x_valid, y_valid))
# 显示模型在测试数据上的准确率
print()
print("LSTM model Score---> ", lstm_model.evaluate(x_test, y_test, verbose=0))
```

输出：

![`media.geeksforgeeks.org/wp-content/uploads/20220913161431/Capture3.JPG`](img/Image00004.jpg)

LSTM 模型提供了 81.95% 的测试准确率。

## 双向 LSTM 模型



# 双向 LSTM

双向 LSTM 是传统 LSTM 的衍生模型。这里，使用两个 LSTM 来捕捉输入的前向和后向序列。这有助于比普通 LSTM 更好地捕捉上下文信息。有关双向 LSTM 的更多信息，请阅读文章《使用双向 LSTM 进行情感检测》。

*   Python3

```python
# 定义双向 LSTM 模型
bi_lstm_model = Sequential(name="Bidirectional_LSTM")
bi_lstm_model.add(Embedding(vocab_size,
                            embd_len,
                            input_length=max_words))
bi_lstm_model.add(Bidirectional(LSTM(128,
                                     activation='tanh',
                                     return_sequences=False)))
bi_lstm_model.add(Dense(1, activation='sigmoid'))

# 打印模型摘要
print(bi_lstm_model.summary())

# 编译模型摘要
bi_lstm_model.compile(
  loss="binary_crossentropy",
  optimizer='adam',
  metrics=['accuracy'])

# 训练模型
history4 = bi_lstm_model.fit(x_train_, y_train_,
                             batch_size=64,
                             epochs=5,
                             verbose=2,
                             validation_data=(x_test, y_test))

# 打印模型在测试数据上的得分
print()
print("双向 LSTM 模型得分---> ",
      bi_lstm_model.evaluate(x_test, y_test, verbose=0))
```

输出：

![`media.geeksforgeeks.org/wp-content/uploads/20220913161528/Capture4.JPG`](img/Image00005.jpg)

双向 LSTM 的测试得分为 87.48%。

## 第四章：短期记忆

在神经学家和大脑研究者的广泛群体中，人们普遍认为，两个时间上不同的过程共同促进了大脑功能的获取和表达。这些变化可能导致神经元活动的持久改变，例如通过活动依赖性的突触传递变化。现在有强有力的证据表明，存在一个互补的过程，在中等时间尺度上发挥作用，称为短期记忆或 STM。该过程涉及执行需要临时存储和操作信息以指导适当行动的任务。

短期记忆，也称为工作记忆，指的是在头脑中被积极使用和操作的信息的临时存储。它是一个认知系统，允许个体在短时间内保持和处理信息。信息可以是视觉、听觉或运动信息的形式。短期记忆的容量有限，通常约为 7（±2）个项目，持续时间约为 20-30 秒。短期记忆中的信息可以通过复述或编码到长期记忆中，以便日后回忆。短期记忆的概念经常在心理学和认知科学中研究，被认为是人类认知的一个基本方面。

以下是研究 STM 时应解决的一些重要问题：

*   神经信息如何被选择存储并暂时保存在 STM 中，以便在感觉运动事件的时间序列中未来使用？

*   如果未来用途未知，我们如何决定缓冲大量存储？

*   如何构建时间序列的长期记忆表示？STM 选择的信息如何转移到长期记忆？

在本文中，我们将讨论 LSTM，这是 STM 的一个流行用例。我们还将讨论 LSTM 的不同变体。

![`media.geeksforgeeks.org/wp-content/uploads/20210310181852/slowlearningandfastlearning-660x552.JPG`](img/Image00006.jpg)

### 互补学习系统

在生物学背景下，短期记忆在大脑的海马体结构中建模，它存在于大脑的互补学习系统中，该系统包含两个部分，即海马体结构和新皮层。在这里，新皮层充当传统的长期记忆，但海马体结构快速学习不同的观察，形成更稀疏、不重叠且因此不干扰的表示，充当短期记忆（STM）。受此启发的一种架构是人工海马体算法，我们在本文中讨论过。

## LSTM

LSTM 由 Sepp Hochreiter 和 Jurgen Schmidhuber 在 1990 年代提出。其主要思想是纠正 RNN 在某些情况下的失败。它无法在较长时间内存储信息。有时，需要参考很久以前存储的某些信息来预测当前输出。但 RNN 完全无法处理这种“长期依赖关系”。以下是 LSTM 的架构：

![`media.geeksforgeeks.org/wp-content/uploads/20200304231933/LSTM_cell.png`](img/Image00007.gif)

### LSTM 架构

每个 LSTM 单元接收两个输入：前一个单元状态`C t-1`的输出、隐藏状态`h t-1`和输入状态`x t`。在第一个 sigmoid 层中，它接收输入`x t`和隐藏单元`h t-1`。其输出是遗忘门`f t`。在下一层中，它接收输入`x t`和隐藏单元`h t-1`的连接，分别通过 sigmoid 层和`tanh`层，并应用逐点乘法将它们组合起来，这就是输入门。在输出门中，我们只取输入门中使用的输入的 sigmoid，并与单元状态的`tanh`进行逐点乘法。有关 LSTM 的更多详细信息，请查看本文。

在下一节中，我们将讨论一个基于 LSTM 的架构：

## 浅层注意力融合与深层注意力融合

浅层注意力融合将 LSTM-N（类似于 LSTM，但记忆单元被记忆网络取代）视为一个独立的模块，可以轻松地用于编码器-解码器架构中，以替代标准的 RNN 或 LSTM。解码器和编码器都由一个内部注意力模块塑造。当解码器读取到与之相似的目标标记时，会触发外部注意力。

![`media.geeksforgeeks.org/wp-content/uploads/20210303172100/deepattentionfusion-660x295.JPG`](img/Image00008.jpg)

### 浅层注意力融合

深层注意力融合在计算状态更新时结合了外部和内部注意力。在这里，外部注意力充当编码器和解码器架构之间的连接，并且与浅层注意力融合不同，输出是由解码器生成的，而不是由内部注意力模块生成。

![`media.geeksforgeeks.org/wp-content/uploads/20210303172102/shallowattention.JPG`](img/Image00009.jpg)

### 深层注意力融合

## 重要要点

1.  短期记忆是一个认知系统，允许个体在短时间内保持和处理信息。

2.  短期记忆的容量有限，通常约为 7（±2）个项目，持续时间约为 20-30 秒。

3.  短期记忆中的信息可以通过复述或编码到长期记忆中，以便日后回忆。

4.  短期记忆的概念经常在心理学和认知科学中研究，被认为是人类认知的一个基本方面。

5.  短期记忆对于广泛的认知任务非常重要，例如注意力、推理、问题解决和决策。

6.  Baddeley 和 Hitch 在 1974 年提出的工作记忆模型认为，短期记忆由多个子系统组成，如语音环路、视觉空间画板和中央执行系统。

7.  关于短期记忆的本质存在不同的理论，例如模态模型和连接主义模型。

8.  短期记忆的容量和持续时间可以通过诸如位置法、组块化和使用记忆术等技术来提高。

9.  某些因素，如年龄、压力、睡眠剥夺和一些医疗状况，会影响短期记忆的功能。

10. 该领域的研究正在进行中，新的发现有望加深我们对短期记忆所涉及的认知过程的理解，以及如何优化它。



# 第五章：深度学习 | 长短期记忆网络简介

长短期记忆网络是一种循环神经网络。在 RNN 中，上一步的输出会作为当前步的输入。LSTM 由 Hochreiter 和 Schmidhuber 设计。它解决了 RNN 的长期依赖问题，即 RNN 无法预测存储在长期记忆中的单词，但能根据近期信息给出更准确的预测。随着间隔长度的增加，RNN 的性能会下降。LSTM 默认能够长期保留信息。它用于基于时间序列数据的处理、预测和分类。

长短期记忆网络是一种专门设计用于处理序列数据（如时间序列、语音和文本）的循环神经网络。LSTM 网络能够学习序列数据中的长期依赖关系，这使其非常适合语言翻译、语音识别和时间序列预测等任务。

传统的 RNN 有一个随时间传递的单一隐藏状态，这使得网络难以学习长期依赖关系。LSTM 通过引入记忆单元来解决这个问题，记忆单元是一个可以长时间保存信息的容器。记忆单元由三个门控制：输入门、遗忘门和输出门。这些门决定了哪些信息要添加到记忆单元、从记忆单元中移除以及从记忆单元中输出。

输入门控制哪些信息被添加到记忆单元。遗忘门控制哪些信息从记忆单元中移除。输出门控制哪些信息从记忆单元中输出。这使得 LSTM 网络能够在信息流经网络时选择性地保留或丢弃信息，从而使其能够学习长期依赖关系。

LSTM 可以堆叠以创建深度 LSTM 网络，从而能够学习序列数据中更复杂的模式。LSTM 也可以与其他神经网络架构（如用于图像和视频分析的卷积神经网络）结合使用。

## LSTM 的结构

LSTM 具有链式结构，包含四个神经网络和称为单元的不同记忆块。

![`media.geeksforgeeks.org/wp-content/uploads/newContent1.png`](img/Image00010.jpg)

信息由单元保留，记忆操作由门完成。有三个门：

### 1. 遗忘门

遗忘门用于移除单元状态中不再有用的信息。两个输入`x_t`（特定时间的输入）和`h_t-1`（前一个单元输出）被送入门中，并与权重矩阵相乘，然后加上偏置。结果通过激活函数，产生二进制输出。如果对于特定的单元状态输出为 0，则该信息被遗忘；如果输出为 1，则该信息被保留以供将来使用。遗忘门的方程为：

`f_t = σ(W_f · [h_t-1, x_t] + b_f)`

其中：

*   `W_f`表示与遗忘门相关的权重矩阵。
*   `[h_t-1, x_t]`表示当前输入和前一个隐藏状态的连接。
*   `b_f`是遗忘门的偏置。
*   `σ`是 sigmoid 激活函数。

![`media.geeksforgeeks.org/wp-content/uploads/newContent2.png`](img/Image00011.jpg)

### 2. 输入门

输入门负责将有用信息添加到单元状态。首先，使用 sigmoid 函数调节信息，并使用输入`h_t-1`和`x_t`过滤要记住的值，类似于遗忘门。然后，使用`tanh`函数创建一个向量，该向量输出-1 到+1 之间的值，包含来自`h_t-1`和`x_t`的所有可能值。最后，将向量的值与调节后的值相乘以获得有用信息。输入门的方程为：

`i_t = σ(W_i · [h_t-1, x_t] + b_i)`

`Ĉ_t = tanh(W_c · [h_t-1, x_t] + b_c)`

`C_t = f_t ⊙ C_t-1 + i_t ⊙ Ĉ_t`

其中

*   `⊙`表示逐元素乘法
*   `tanh`是 tanh 激活函数

![`media.geeksforgeeks.org/wp-content/uploads/newContent4.png`](img/Image00012.jpg)

### 3. 输出门

输出门的任务是从当前单元状态中提取有用信息作为输出。首先，通过对单元应用`tanh`函数生成一个向量。然后，使用 sigmoid 函数调节信息，并使用输入`h_t-1`和`x_t`过滤要记住的值。最后，将向量的值与调节后的值相乘，作为输出发送并输入到下一个单元。输出门的方程为：

`o_t = σ(W_o · [h_t-1, x_t] + b_o)`

![`media.geeksforgeeks.org/wp-content/uploads/newContent3.png`](img/Image0013.jpg)

## LSTM 的优势

1.  LSTM 网络能够捕获长期依赖关系。它们拥有一个能够长期存储信息的记忆单元。
2.  在传统的 RNN 中，当模型在长序列上训练时，会出现梯度消失和爆炸的问题。LSTM 网络通过使用选择性地回忆或遗忘信息的门控机制来处理这个问题。
3.  LSTM 使模型能够捕获并记住重要的上下文，即使序列中相关事件之间存在显著的时间间隔。因此，在需要理解上下文的地方会使用 LSTM，例如机器翻译。

## LSTM 的劣势

1.  与前馈神经网络等更简单的架构相比，LSTM 网络的计算成本更高。这可能会限制它们在大规模数据集或受限环境中的可扩展性。
2.  由于计算复杂性，训练 LSTM 网络可能比训练更简单的模型更耗时。因此，训练 LSTM 通常需要更多的数据和更长的训练时间才能达到高性能。
3.  由于它以顺序方式逐词处理，因此很难并行化处理句子的工作。

## LSTM 的应用

LSTM 的一些著名应用包括：

1.  长短期记忆网络是一种强大的循环神经网络，已被广泛应用于各种领域。以下是 LSTM 的一些著名应用：
2.  **语言建模**：LSTM 已被用于自然语言处理任务，如语言建模、机器翻译和文本摘要。它们可以通过学习句子中单词之间的依赖关系来生成连贯且语法正确的句子。
3.  **语音识别**：LSTM 已被用于语音识别任务，如将语音转录为文本和识别语音命令。它们可以被训练来识别语音中的模式并将其与相应的文本匹配。
4.  **时间序列预测**：LSTM 已被用于时间序列预测任务，如预测股票价格、天气和能源消耗。它们可以学习时间序列数据中的模式，并利用这些模式对未来事件进行预测。
5.  **异常检测**：LSTM 已被用于异常检测任务，如检测欺诈和网络入侵。它们可以被训练来识别偏离正常模式的数据模式，并将其标记为潜在的异常。
6.  **推荐系统**：LSTM 已被用于推荐任务，如推荐电影、音乐和书籍。它们可以学习用户行为中的模式，并利用这些模式进行个性化推荐。
7.  **视频分析**：LSTM 已被用于视频分析任务，如目标检测、活动识别和动作分类。它们可以与其他神经网络架构（如卷积神经网络）结合使用，以分析视频数据并提取有用信息。

# 第六章：长短期记忆网络详解



**前提条件：** 循环神经网络

为了解决深度循环神经网络中梯度消失和梯度爆炸的问题，人们开发了许多变体。其中最著名的是长短期记忆网络（LSTM）。从概念上讲，LSTM 循环单元试图“记住”网络迄今为止看到的所有过去知识，并“忘记”无关数据。这是通过引入不同目的的、称为“门”的不同激活函数层来实现的。每个 LSTM 循环单元还维护一个称为内部单元状态的向量，该向量在概念上描述了前一个 LSTM 循环单元选择保留的信息。

LSTM 网络是循环神经网络（RNN）最常用的变体。LSTM 的关键组件是记忆单元和门（包括遗忘门和输入门），记忆单元的内部内容由输入门和遗忘门调制。假设这两个门都关闭，记忆单元的内容在一个时间步和下一个时间步之间将保持不变。这种门控结构允许信息跨越多个时间步保留，因此也允许梯度跨越多个时间步流动。这使得 LSTM 模型能够克服大多数循环神经网络模型中出现的梯度消失问题。

长短期记忆网络由四个用于不同目的的不同门组成，如下所述：-

1.  **遗忘门（f）：** 在遗忘门处，输入与先前的输出结合，生成一个介于 0 和 1 之间的分数，该分数决定了需要保留多少先前状态（或者换句话说，应该忘记多少状态）。然后将此输出与先前状态相乘。注意：激活输出为 1.0 意味着“记住一切”，激活输出为 0.0 意味着“忘记一切”。从另一个角度来看，遗忘门的一个更好的名称可能是“记忆门”。

2.  **输入门（i）：** 输入门处理与遗忘门相同的信号，但这里的目的是决定哪些新信息将进入 LSTM 的状态。输入门的输出（同样是一个介于 0 和 1 之间的分数）与`tanh`块的输出相乘，该块产生必须添加到先前状态的新值。然后将这个门控向量添加到先前状态以生成当前状态。

3.  **输入调制门（g）：** 它通常被认为是输入门的一个子部分，许多关于 LSTM 的文献甚至没有提到它，并假设它在输入门内部。它用于通过向信息添加非线性并使信息零均值化，来调制输入门将写入内部状态单元的信息。这样做是为了减少学习时间，因为零均值输入具有更快的收敛速度。尽管这个门的操作不如其他门重要，并且通常被视为提供精细调整的概念，但将此门包含在 LSTM 单元的结构中是一个好的实践。

4.  **输出门（o）：** 在输出门处，输入和先前状态像以前一样被门控，以生成另一个缩放分数，该分数与`tanh`块的输出结合，该块带来当前状态。然后输出此输出。输出和状态被反馈回 LSTM 块。

长短期记忆网络的基本工作流程与循环神经网络的工作流程相似，唯一的区别是内部单元状态也与隐藏状态一起向前传递。

![`media.geeksforgeeks.org/wp-content/uploads/20190702161054/unrolled2.png`](img/Image00014.jpg)

LSTM 循环单元的工作原理：

1.  接收当前输入、先前的隐藏状态和先前的内部单元状态作为输入。

2.  按照以下步骤计算四个不同门的值：-

    *   对于每个门，通过将相关向量与每个门的相应权重进行逐元素乘法，计算当前输入和先前隐藏状态的参数化向量。

    *   对每个门的参数化向量逐元素应用相应的激活函数。下面列出了门及其要应用的激活函数。

3.  通过首先计算输入门和输入调制门的逐元素乘法向量，然后计算遗忘门和先前内部单元状态的逐元素乘法向量，最后将两个向量相加，来计算当前内部单元状态。

    ![描述：c_{t} = i\odot g + f\odot c_{t-1}](img/Image00015.jpg)

4.  通过首先取当前内部单元状态向量的逐元素双曲正切，然后与输出门进行逐元素乘法，来计算当前隐藏状态。

上述工作原理如下图所示：-

![`media.geeksforgeeks.org/wp-content/uploads/20190702161123/working3.png`](img/Image00016.jpg)

请注意，蓝色圆圈表示逐元素乘法。权重矩阵`W`包含每个门的当前输入向量和先前隐藏状态的不同权重。

与循环神经网络一样，LSTM 网络也在每个时间步生成一个输出，该输出用于使用梯度下降训练网络。

![`media.geeksforgeeks.org/wp-content/uploads/20190702161217/yt2.png`](img/Image00017.jpg)

循环神经网络和长短期记忆网络的反向传播算法之间唯一的主要区别与算法的数学有关。

设每个时间步的预测输出为，每个时间步的实际输出为。那么每个时间步的误差由下式给出：-

因此，总误差由所有时间步的误差之和给出。

![描述：E = \sum _{t} E_{t} ](img/Image00018.jpg)

![描述：\Rightarrow E = \sum _{t} -y_{t}log(\overline{y}_{t}) ](img/Image00019.jpg)

## 第 7 章：LSTM – 时间反向传播的推导

LSTM（长短期记忆）是 RNN（循环神经网络）的一种类型，它是一种著名的深度学习算法，非常适合进行具有时间特性的预测和分类。在本文中，我们将推导时间反向传播算法，并找到特定时间戳处所有权重的梯度值。

顾名思义，时间反向传播类似于 DNN（深度神经网络）中的反向传播，但由于 RNN 和 LSTM 中时间的依赖性，我们将不得不应用具有时间依赖性的链式法则。

![`media.geeksforgeeks.org/wp-content/uploads/20200521222902/forwardpass3.jpg`](img/Image00020.jpg)

设 LSTM 单元中时间`t`的输入为`x_t`，时间`t-1`和`t`的单元状态为`c_{t-1}`和`c_t`，时间`t-1`和`t`的输出为`h_{t-1}`和`h_t`。`c_t`和`h_t`在`t = 0`时的初始值将为零。

### 步骤 1：权重初始化

不同门的权重为：

输入门：`w_{xi}`, `w_{xg}`, `b_i`, `w_{hj}`, `w_g`, `b_g`

遗忘门：`w_{xf}`, `b_f`, `w_{hf}`

输出门：`w_{xo}`, `b_o`, `w_{ho}`

### 步骤 2：通过不同的门

输入：`x_t`和`h_{t-1}`, `c_{t-1}`被输入到 LSTM 单元

通过输入门：

```
Z_g = w_{xg} * x + w_{hg} * h_{t-1} + b_g
g = tanh(Z_g)
Z_i = w_{xi} * x + w_{hi} * h_{t-1} + b_i
i = sigmoid(Z_i)
Input_gate_out = g * i
```

通过遗忘门：

```
Z_f = w_{xf} * x + w_{hf} * h_{t-1} + b_f
f = sigmoid(Z_f)
Forget_gate_out = f
```

通过输出门：

```
Z_o = w_{xo} * x + w_{ho} * h_{t-1} + b_o
o = sigmoid(Z_o)
Out_gate_out = o
```

### 步骤 3：计算输出`h_t`和当前单元状态`c_t`

计算当前单元状态`c_t`：


计算输出门 `h_t`：

`h_t = out_gate_out * tanh(c_t)`

**步骤 4：** 使用链式法则计算时间戳 `t` 处通过时间反向传播的梯度。

![`media.geeksforgeeks.org/wp-content/uploads/20200521223049/backwardpass21.jpg`](img/Image00021.jpg)

设上方单元格传递下来的梯度为：

`E_delta = dE/dh_t`

如果使用 MSE（均方误差）作为误差函数，则：

`E_delta = (y - h(x))`

其中 `y` 是真实值，`h(x)` 是预测值。

**关于输出门的梯度**

`dE/do = (dE/dh_t) * (dh_t/do) = E_delta * (dh_t/do)`

`dE/do = E_delta * tanh(c_t)`

**关于 `c_t` 的梯度**

`dE/dc_t = (dE/dh_t) * (dh_t/dc_t) = E_delta * (dh_t/dc_t)`

`dE/dc_t = E_delta * o * (1 - tanh²(c_t))`

**关于输入门 `dE/di`、`dE/dg` 的梯度**

`dE/di = (dE/di) * (dc_t/di)`

`dE/di = E_delta * o * (1 - tanh²(c_t)) * g`

同理，

`dE/dg = E_delta * o * (1 - tanh²(c_t)) * i`

**关于遗忘门的梯度**

`dE/df = E_delta * (dE/dc_t) * (dc_t/dt)_t`

`dE/df = E_delta * o * (1 - tanh²(c_t)) * c_{t-1}`

**关于 `c_{t-1}` 的梯度**

`dE/dc_t = E_delta * (dE/dc_t) * (dc_t/dc_{t-1})`

`dE/dc_t = E_delta * o * (1 - tanh²(c_t)) * f`

**关于输出门权重的梯度：**

`dE/dw_xo = dE/do * (do/dw_xo) = E_delta * tanh(c_t) * sigmoid(z_o) * (1 - sigmoid(z_o)) * x_t`

`dE/dw_ho = dE/do * (do/dw_ho) = E_delta * tanh(c_t) * sigmoid(z_o) * (1 - sigmoid(z_o)) * h_{t-1}`

`dE/db_o = dE/do * (do/db_o) = E_delta * tanh(c_t) * sigmoid(z_o) * (1 - sigmoid(z_o))`

**关于遗忘门权重的梯度：**

`dE/dw_xf = dE/df * (df/dw_xf) = E_delta * o * (1 - tanh²(c_t)) * c_{t-1} * sigmoid(z_f) * (1 - sigmoid(z_f)) * x_t`

`dE/dw_hf = dE/df * (df/dw_hf) = E_delta * o * (1 - tanh²(c_t)) * c_{t-1} * sigmoid(z_f) * (1 - sigmoid(z_f)) * h_{t-1}`

`dE/db_o = dE/df * (df/db_o) = E_delta * o * (1 - tanh²(c_t)) * c_{t-1} * sigmoid(z_f) * (1 - sigmoid(z_f))`

**关于输入门权重的梯度：**

`dE/dw_xi = dE/di * (di/dw_xi) = E_delta * o * (1 - tanh²(c_t)) * g * sigmoid(z_i) * (1 - sigmoid(z_i)) * x_t`

`dE/dw_hi = dE/di * (di/dw_hi) = E_delta * o * (1 - tanh²(c_t)) * g * sigmoid(z_i) * (1 - sigmoid(z_i)) * h_{t-1}`

`dE/db_i = dE/di * (di/db_i) = E_delta * o * (1 - tanh²(c_t)) * g * sigmoid(z_i) * (1 - sigmoid(z_i))`

`dE/dw_xg = dE/dg * (dg/dw_xg) = E_delta * o * (1 - tanh²(c_t)) * i * (1 - tanh²(z_g)) * x_t`

`dE/dw_hg = dE/dg * (dg/dw_hg) = E_delta * o * (1 - tanh²(c_t)) * i * (1 - tanh²(z_g)) * h_{t-1}`

`dE/db_g = dE/dg * (dg/db_g) = E_delta * o * (1 - tanh²(c_t)) * i * (1 - tanh²(z_g))`

最后，与权重相关的梯度为：

![`media.geeksforgeeks.org/wp-content/uploads/20200520150648/formulas1.jpg`](img/Image00022.jpg)

使用所有梯度，我们可以轻松更新与输入门、输出门和遗忘门相关的权重。

## 第 8 章：机器学习 | 使用门控循环单元网络进行文本生成

本文将演示如何通过构建一个**门控循环单元网络**来构建一个**文本生成器**。训练网络的概念过程是首先将网络训练文本中每个字符的映射（映射到一个唯一数字）输入网络。然后，每个字符被独热编码为一个向量，这是网络所需的格式。

所述过程的数据是著名诗人的著名短诗的集合，格式为 `.txt`。可以从[此处](https://media.geeksforgeeks.org/wp-content/uploads/20190710114735/text12.png)下载。

**步骤 1：导入所需的库**

```python
from __future__ import absolute_import, division, print_function, unicode_literals
import numpy as np
import tensorflow as tf
from keras.models import Sequential
from keras.layers import Dense, Activation
from keras.layers import LSTM
from keras.optimizers import RMSprop
from keras.callbacks import LambdaCallback
from keras.callbacks import ModelCheckpoint
from keras.callbacks import ReduceLROnPlateau
import random
import sys
```

**步骤 2：将数据加载到字符串中**

```python
# 将工作位置更改为文本文件的位置
cd C:\Users\Dev\Desktop\Kaggle\Poems
# 将文本文件读入字符串
with open('poems.txt', 'r') as file:
    text = file.read()
# 预览文本文件
print(text)
```

![`media.geeksforgeeks.org/wp-content/uploads/20190710114735/text12.png`](img/Image00023.jpg)

**步骤 3：创建从文本中每个唯一字符到唯一数字的映射**

```python
# 存储文本中所有唯一的字符
vocabulary = sorted(list(set(text)))
# 创建字典，将每个字符映射到一个索引
char_to_indices = dict((c, i) for i, c in enumerate(vocabulary))
indices_to_char = dict((i, c) for i, c in enumerate(vocabulary))
print(vocabulary)
```

![`media.geeksforgeeks.org/wp-content/uploads/20190710114737/vocabulary1.png`](img/Image00024.jpg)

**步骤 4：预处理数据**

```python
# 将文本划分为长度为 max_length 的子序列
# 这样在每个时间步，下一个 max_length 个字符
# 被输入到网络中
max_length = 100
steps = 5
sentences = []
next_chars = []
for i in range(0, len(text) - max_length, steps):
    sentences.append(text[i: i + max_length])
    next_chars.append(text[i + max_length])
# 将每个字符独热编码为一个布尔向量
# 初始化一个布尔向量矩阵，每列代表
# 字符的独热编码表示
X = np.zeros((len(sentences), max_length, len(vocabulary)), dtype=np.bool)
y = np.zeros((len(sentences), len(vocabulary)), dtype=np.bool)
# 在每个向量的适当位置放置值 1
# 以完成独热编码过程
for i, sentence in enumerate(sentences):
    for t, char in enumerate(sentence):
        X[i, t, char_to_indices[char]] = 1
    y[i, char_to_indices[next_chars[i]]] = 1
```

**步骤 5：构建 GRU 网络**

```python
# 初始化 LSTM 网络
model = Sequential()
# 定义单元格类型
model.add(GRU(128, input_shape=(max_length, len(vocabulary))))
# 定义全连接神经网络层
model.add(Dense(len(vocabulary)))
# 定义单元格的激活函数
model.add(Activation('softmax'))
# 定义优化函数
optimizer = RMSprop(lr=0.01)
# 配置模型以进行训练
model.compile(loss='categorical_crossentropy', optimizer=optimizer)
```

**步骤 6：定义一些在训练网络期间将使用的辅助函数**

请注意，下面给出的前两个函数参考了 Keras 团队[官方文本生成示例](https://media.geeksforgeeks.org/wp-content/uploads/20190710114735/text12.png)的文档。

a) 采样下一个字符的辅助函数：

```python
# 从概率数组中采样索引的辅助函数
def sample_index(preds, temperature=1.0):
    # temperature 决定了函数在生成文本时的自由度
    # 将预测向量转换为 numpy 数组
    preds = np.asarray(preds).astype('float64')
    # 归一化预测数组
    preds = np.log(preds) / temperature
    exp_preds = np.exp(preds)
    preds = exp_preds / np.sum(exp_preds)
    # 主要的采样步骤。创建一个概率数组，表示
    # 每个字符成为生成文本中下一个字符的概率
    probas = np.random.multinomial(1, preds, 1)
    # 返回概率最大的字符作为生成文本中的下一个字符
    return np.argmax(probas)
```

b) 在每个 epoch 后生成文本的辅助函数

```python
```


# 第二部分：生成式学习

## 第九章：自编码器的工作原理

自编码器是数据集中的模型，它通过利用神经网络的极端非线性来寻找低维表示。自编码器由两部分组成：

- **编码器** – 将输入（高维）转换为简洁且短小的代码。
- **解码器** – 将短代码转换回高维输入。

假设从一个数据生成过程 `pdata(x)` 中，`X` 是一组抽取的样本。假设 `xi >> n`；但是，不对支持结构施加任何限制。例如，对于 RGB 图像，`xi >> n×m×3`。

这是一个通用自编码器的简单示意图：

![`media.geeksforgeeks.org/wp-content/uploads/20190515184000/autoencoder1.png`](img/Image00027.jpg)

对于一个 p 维向量代码，编码器被定义为一个参数化函数 `e(•)`：

![`media.geeksforgeeks.org/wp-content/uploads/20190515184019/autoencoder2.png`](img/Image00028.jpg)

类似地，解码器是另一个参数化函数 `d(•)`：

![`media.geeksforgeeks.org/wp-content/uploads/20190515184036/autoencoder3.png`](img/Image00029.jpg)

因此，当给定一个输入样本 `xi` 时，一个完整的自编码器（一个组合函数）将提供最佳的替代输出：

![`media.geeksforgeeks.org/wp-content/uploads/20190515184052/autoencoder4.png`](img/Image00030.jpg)

自编码器通常使用反向传播算法进行训练，该算法通常基于均方误差代价函数，原因是自编码器通常通过神经网络实现。

![`media.geeksforgeeks.org/wp-content/uploads/20190515184107/autoencoder5.png`](img/Image00031.jpg)

另一方面，如果你考虑数据生成过程，你可以查看参数化条件分布 `q(•)` 来重申目标：

![`media.geeksforgeeks.org/wp-content/uploads/20190515184119/autoencoder6.png`](img/Image00032.jpg)

这导致代价函数演变为 `pdata(•)` 和 `q(•)` 之间的 Kullback-Leibler 散度：

![`media.geeksforgeeks.org/wp-content/uploads/20190515184134/autoencoder7.png`](img/Image00033.jpg)

使用优化过程，可以排除 `pdata`，因为其熵是常数。现在，`pdata` 和 `q` 之间的交叉熵最小化与散度最小化是等价的。Kullback-Leibler 代价函数与均方误差是等价的。如果你假设 `pdata` 和 `q` 是高斯分布，你可以互换这两种方法。

在某些情况下，你可以为 `pdata` 和 `q` 实现伯努利分布。但是，这只有在你将数据范围归一化到 `(0, 1)` 时才可能。从形式上讲，这并不完全正确，因为伯努利分布是二元的，且 `xi ? {0, 1}d`。使用 sigmoid 输出单元也将导致对连续样本 `xi? (0, 1)d` 的有效优化。现在，代价函数将如下所示：

![`media.geeksforgeeks.org/wp-content/uploads/20190515184158/autoencoder8.png`](img/Image00034.jpg)

### 实现深度卷积自编码器

现在让我们看一个基于 TensorFlow 的深度卷积自编码器的例子。我们将使用 Olivetti 人脸数据集，因为它体积小、适合目的，并且包含多种表情。

**步骤 #1：** 加载 400 个 64 × 64 的灰度图像样本，为训练集做准备：

```python
from sklearn.datasets import fetch_olivetti_faces
faces = fetch_olivetti_faces(shuffle=True, random_state=1000)
X_train = faces['images']
```

**步骤 #2：** 现在，为了提高计算速度，我们将它们调整为 32 × 32。这也将有助于避免任何内存问题。我们可能会损失一点视觉精度。请注意，如果你有高计算资源，可以跳过此步骤。

**步骤 #3：** 让我们定义主要常量。

- `nb_epochs`
- `batch_size`
- `code_length`
- `graph`

```python
import tensorflow as tf
nb_epochs = 600
batch_size = 50
code_length = 256
width = 32
height = 32
graph = tf.Graph()
```

---

## 辅助函数

### c) 在每个损失下降的 epoch 后保存模型的辅助函数

```python
# 定义一个辅助函数，在每个损失下降的 epoch 后保存模型
filepath = "weights.hdf5"
checkpoint = ModelCheckpoint(filepath, monitor='loss',
                             verbose=1, save_best_only=True,
                             mode='min')
```

### d) 在每次学习进入平台期时降低学习率的辅助函数

```python
# 定义一个辅助函数，在每次学习进入平台期时降低学习率
reduce_alpha = ReduceLROnPlateau(monitor='loss', factor=0.2,
                                 patience=1, min_lr=0.001)
callbacks = [print_callback, checkpoint, reduce_alpha]
```

### 在每个 epoch 结束时生成文本的辅助函数

```python
### 在每个 epoch 结束时生成文本的辅助函数
def on_epoch_end(epoch, logs):
    print()
    print('----- 在第 % d 个 epoch 后生成文本' % epoch)
    # 为文本生成选择一个随机起始索引
    start_index = random.randint(0, len(text) - max_length - 1)
    # 为不同的多样性值进行采样
    for diversity in [0.2, 0.5, 1.0, 1.2]:
        print('----- 多样性:', diversity)
        generated = ''
        # 种子句子
        sentence = text[start_index: start_index + max_length]
        generated += sentence
        print('----- 使用种子生成: "' + sentence + '"')
        sys.stdout.write(generated)
        for i in range(400):
            # 初始化预测向量
            x_pred = np.zeros((1, max_length, len(vocabulary)))
            for t, char in enumerate(sentence):
                x_pred[0, t, char_to_indices[char]] = 1.
            # 对下一个字符进行预测
            preds = model.predict(x_pred, verbose=0)[0]
            # 获取最可能的下一个字符的索引
            next_index = sample_index(preds, diversity)
            # 使用构建的映射获取最可能的下一个字符
            next_char = indices_to_char[next_index]
            # 构建生成的文本
            generated += next_char
            sentence = sentence[1:] + next_char
            sys.stdout.write(next_char)
            sys.stdout.flush()
        print()

# 定义一个自定义回调函数来描述网络的内部状态
print_callback = LambdaCallback(on_epoch_end=on_epoch_end)
```

---

## 步骤 7：训练 GRU 模型

```python
# 训练 GRU 模型
model.fit(X, y, batch_size=128, epochs=30, callbacks=callbacks)
```

![`media.geeksforgeeks.org/wp-content/uploads/20190710115540/training5.png`](img/Image00025.jpg)

## 步骤 8：生成新的随机文本

```python
def generate_text(length, diversity):
    # 获取随机起始文本
    start_index = random.randint(0, len(text) - max_length - 1)
    # 定义生成的文本
    generated = ''
    sentence = text[start_index: start_index + max_length]
    generated += sentence
    # 生成给定长度的新文本
    for i in range(length):
            # 初始化预测向量
            x_pred = np.zeros((1, max_length, len(vocabulary)))
            for t, char in enumerate(sentence):
                x_pred[0, t, char_to_indices[char]] = 1.
            # 进行预测
            preds = model.predict(x_pred, verbose=0)[0]
            # 获取下一个最可能的索引
            next_index = sample_index(preds, diversity)
            # 使用构建的映射获取最可能的下一个字符
            next_char = indices_to_char[next_index]
            # 生成新文本
            generated += next_char
            sentence = sentence[1:] + next_char
    return generated

print(generate_text(500, 0.2))
```

![`media.geeksforgeeks.org/wp-content/uploads/20190710115538/output87.png`](img/Image00026.jpg)

**注意：** 尽管目前的输出意义不大，但通过训练模型更多的 epoch，输出可以显著改善。



步骤 #4：现在，我们使用每批 50 个样本，训练模型 600 个周期。图像尺寸为 64 × 64 = 4,096，我们将获得 4,096/256 = 16 倍的压缩比。你可以随时尝试不同的配置，以最大化收敛速度和最终精度。

步骤 #5：使用以下层构建编码器。

-> 16 个（3 × 3）滤波器、（2 × 2）步幅、ReLU 激活和相同填充的二维卷积。

-> 32 个（3 × 3）滤波器、（1 × 1）步幅、ReLU 激活和相同填充的二维卷积。

-> 64 个（3 × 3）滤波器、（1 × 1）步幅、ReLU 激活和相同填充的二维卷积。

-> 128 个（3 × 3）滤波器、（1 × 1）步幅、ReLU 激活和相同填充的二维卷积。

步骤 #6：解码器通过反卷积（一系列转置卷积）实现。

-> 128 个（3 × 3）滤波器、（2 × 2）步幅、ReLU 激活和相同填充的二维转置卷积。

-> 64 个（3 × 3）滤波器、（1 × 1）步幅、ReLU 激活和相同填充的二维转置卷积。

-> 32 个（3 × 3）滤波器、（1 × 1）步幅、ReLU 激活和相同填充的二维转置卷积。

-> 1 个（3 × 3）滤波器、（1 × 1）步幅、Sigmoid 激活和相同填充的二维转置卷积。

损失函数基于重构图像与原始图像之间差异的 L2 范数。这里，Adam 是优化器，学习率为α =0.001。现在，让我们看看 TensorFlow DAG 的编码器部分：

```python
import tensorflow as tf
with graph.as_default():
    input_images_xl = tf.placeholder(tf.float32,
                                     shape=(None, X_train.shape[1],
                                     X_train.shape[2], 1))
    input_images = tf.image.resize_images(input_images_xl,
                                          (width, height),
                                          method=tf.image.ResizeMethod.BICUBIC)
    # Encoder
    conv_0 = tf.layers.conv2d(inputs=input_images,
                              filters=16,
                              kernel_size=(3, 3),
                              strides=(2, 2),
                              activation=tf.nn.relu,
                              padding='same')
    conv_1 = tf.layers.conv2d(inputs=conv_0,
                              filters=32,
                              kernel_size=(3, 3),
                              activation=tf.nn.relu,
                              padding='same')
    conv_2 = tf.layers.conv2d(inputs=conv_1,
                              filters=64,
                              kernel_size=(3, 3),
                              activation=tf.nn.relu,
                              padding='same')
    conv_3 = tf.layers.conv2d(inputs=conv_2,
                              filters=128,
                              kernel_size=(3, 3),
                              activation=tf.nn.relu,
                              padding='same')
```

以下是 DAG 的编码部分：

```python
import tensorflow as tf
with graph.as_default():
    # Code layer
    code_input = tf.layers.flatten(inputs=conv_3)
    code_layer = tf.layers.dense(inputs=code_input,
                                 units=code_length,
                                 activation=tf.nn.sigmoid)
    code_mean = tf.reduce_mean(code_layer, axis=1)
```

现在，让我们看看 DAG 的解码器：

```python
import tensorflow as tf
with graph.as_default():
    # Decoder
    decoder_input = tf.reshape(code_layer,
                               (-1, int(width / 2),
                                int(height / 2), 1))
    convt_0 = tf.layers.conv2d_transpose(inputs=decoder_input,
                                         filters=128,
                                         kernel_size=(3, 3),
                                         strides=(2, 2),
                                         activation=tf.nn.relu,
                                         padding='same')
    convt_1 = tf.layers.conv2d_transpose(inputs=convt_0,
                                         filters=64,
                                         kernel_size=(3, 3),
                                         activation=tf.nn.relu,
                                         padding='same')
    convt_2 = tf.layers.conv2d_transpose(inputs=convt_1,
                                         filters=32,
                                         kernel_size=(3, 3),
                                         activation=tf.nn.relu,
                                         padding='same')
    convt_3 = tf.layers.conv2d_transpose(inputs=convt_2,
                                         filters=1,
                                         kernel_size=(3, 3),
                                         activation=tf.sigmoid,
                                         padding='same')
    output_images = tf.image.resize_images(convt_3, (X_train.shape[1],
                                                     X_train.shape[2]),
                                           method=tf.image.ResizeMethod.BICUBIC)
```

步骤 #7：以下是定义损失函数和 Adam 优化器的方法 –

```python
import tensorflow as tf
with graph.as_default():
    # Loss
    loss = tf.nn.l2_loss(convt_3 - input_images)
    # Training step
    training_step = tf.train.AdamOptimizer(0.001).minimize(loss)
```

步骤 #8：既然我们已经定义了完整的 DAG，我们可以启动会话并初始化所有变量。

```python
import tensorflow as tf
session = tf.InteractiveSession(graph=graph)
tf.global_variables_initializer().run()
```

步骤 #9：在 TensorFlow 初始化之后，我们可以开始训练过程：

```python
import numpy as np
for e in range(nb_epochs):
    np.random.shuffle(X_train)
    total_loss = 0.0
    code_means = []
    for i in range(0, X_train.shape[0] - batch_size, batch_size):
        X = np.expand_dims(X_train[i:i + batch_size, :, :],
                           axis=3).astype(np.float32)
        _, n_loss, c_mean = session.run([training_step, loss, code_mean],
                                        feed_dict={input_images_xl: X})
        total_loss += n_loss
        code_means.append(c_mean)
    print('Epoch {}) Average loss per sample: {} (Code mean: {})'.format(e + 1, total_loss / float(X_train.shape[0]),
          np.mean(code_means)))
```

输出：

```
Epoch 1) Average loss per sample: 11.933397521972656 (Code mean: 0.5420681238174438)

Epoch 2) Average loss per sample: 10.294102325439454 (Code mean: 0.4132006764411926)

Epoch 3) Average loss per sample: 9.917563934326171 (Code mean: 0.38105469942092896)

...

Epoch 600) Average loss per sample: 0.4635812330245972 (Code mean: 0.42368677258491516)
```

当训练过程结束时，每个样本的平均损失为 0.46（考虑 32 × 32 图像），编码的平均值为 0.42。这证明编码相对密集，使平均值接近 0.5。我们的重点是在比较结果时观察稀疏性。

一些样本图像产生了以下自编码器输出：

![`media.geeksforgeeks.org/wp-content/uploads/20190515184223/autoencoder9.png`](img/Image00035.jpg)

当图像放大到 64 × 64 时，重构质量会部分受到影响。然而，我们可以降低压缩比并增加编码长度以获得更好的结果。

## 如何使用去噪自编码器？

自编码器的一个应用在依赖于从输入到输出的转换过程时会很有帮助。它不一定与自编码器寻找低维表示的能力相关。

让我们看一个例子，我们假设`X`是一个零中心数据集和一个带噪声的版本，其样本结构如下：

![`media.geeksforgeeks.org/wp-content/uploads/20190515185647/autoencoder11.png`](img/Image00036.jpg)



此处，自编码器的重点是去除噪声项并恢复原始样本`xi`。从数学角度来看，标准自编码器和去噪自编码器本质上是相同的，但我们需要考虑这些模型的容量需求。由于它们必须从被破坏的输入（其特征占据更大的样本空间）中恢复原始样本，因此层数和维度可能比标准自编码器更大。

当然，考虑到复杂性，没有一些测试是不可能有清晰认识的；因此，我强烈建议从较小的模型开始，逐步增加容量，直到代价函数达到合适的值。你可以使用多种策略添加噪声，例如破坏每个批次中包含的样本、使用噪声层作为编码器的输入 1，或使用 dropout 层作为编码器的输入 1。

最常见的选择之一是假设噪声是高斯噪声。如果是这样，我们可以创建同方差噪声和异方差噪声。第一种情况的方差对所有分量保持恒定（即`n(i) ? N(0, ?2I)`），而第二种情况的分量具有各自的方差。根据问题的性质，我们可以选择另一种合适的解决方案。但是，最好实现异方差噪声以提高整个系统的稳健性。

## 如何向自编码器添加噪声

我们将修改深度卷积自编码器，使其能够处理带噪声的输入样本。由于有向无环图几乎相同，我们需要包含原始图像和带噪声的图像。

```python
import tensorflow as tf
with graph.as_default():
    input_images_xl = tf.placeholder(tf.float32,
                          shape=(None, X_train.shape[1],
                         X_train.shape[2], 1))
    input_noisy_images_xl = tf.placeholder(tf.float32,
                              shape=(None, X_train.shape[1],
                             X_train.shape[2], 1))
    input_images = tf.image.resize_images(input_images_xl,
                                       (width, height),
                      method=tf.image.ResizeMethod.BICUBIC)
    input_noisy_images = tf.image.resize_images(input_noisy_images_xl,
                                          (width, height),
                                      method=tf.image.ResizeMethod.BICUBIC)
    # Encoder
    conv_0 = tf.layers.conv2d(inputs=input_noisy_images,
                          filters=16,
                          kernel_size=(3, 3),
                          strides=(2, 2),
                          activation=tf.nn.relu,
                          padding='same')
```

考虑新图像后，我们可以计算损失函数：

```python
# Loss
loss = tf.nn.l2_loss(convt_3 - input_images)
# Training step
training_step = tf.train.AdamOptimizer(0.001).minimize(loss)
```

一旦变量的标准初始化完成，我们就可以开始训练过程，考虑加性噪声`ni ? N(0, 0.45)`（即`? ? 0.2`）：

```python
import numpy as np
for e in range(nb_epochs):
    np.random.shuffle(X_train)
    total_loss = 0.0
    code_means = []
    for i in range(0, X_train.shape[0] - batch_size, batch_size):
        X = np.expand_dims(X_train[i:i + batch_size, :, :],
                                 axis=3).astype(np.float32)
        Xn = np.clip(X + np.random.normal(0.0, 0.2,
                  size=(batch_size, X_train.shape[1],
                 X_train.shape[2], 1)), 0.0, 1.0)
        _, n_loss, c_mean = session.run([training_step, loss, code_mean],
                               feed_dict={ input_images_xl: X,
                                         input_noisy_images_xl: Xn })
        total_loss += n_loss
        code_means.append(c_mean)
    print('Epoch {}) Average loss per sample: {} (Code mean: {})'.
                format(e + 1, total_loss / float(X_train.shape[0]),
                                             np.mean(code_means)))
```

现在我们已经训练好了模型，我们使用一些带噪声的样本来测试它。以下是此操作的输出结果——

![`media.geeksforgeeks.org/wp-content/uploads/20190515190112/autoencoder12.png`](img/Image00037.jpg)

我们已经成功教会了自编码器对输入图像进行去噪，无论输入图像的质量如何。你可以继续尝试不同的数据集，以实现最大的噪声方差。

## 第 10 章：机器学习 | 使用 TensorFlow 2.0 的自编码器

本教程演示了如何在 TensorFlow 2.0 中使用图模式执行，通过训练自编码器来生成手写数字图像。

自编码器是一种使用神经网络和/或卷积神经网络实现的数据压缩和解压缩算法。数据被压缩到一个维度低于初始输入的瓶颈层。解压缩使用中间表示来重新生成相同的输入图像。让我们使用默认为即时执行模式的 TensorFlow 2.0 编写一个良好的自编码器，以理解该算法的机制。自编码器被认为是更高级生成模型（如 GANs 和 CVAEs）的良好先决条件。

首先，根据可用硬件下载 TensorFlow 2.0。如果你使用 Google Colab，请按照此 IPython Notebook 或此 colab 演示进行操作。确保为 GPU 安装提供了适当版本的 CUDA 和 CUDNN。请访问 TensorFlow 页面上的官方下载说明。

### 代码：导入库

*   Python3

```python
# Install TensorFlow 2.0 by using the following command
# For CPU installation
# pip install -q tensorflow == 2.0
# For GPU installation (CUDA and CuDNN must be available)
# pip install -q tensorflow-gpu == 2.0
from __future__ import absolute_import
from __future__ import division
from __future__ import print_function
import tensorflow as tf
print(tf.__version__)
```

确认下载了合适的 TensorFlow 后，导入用于数据增强的其他依赖项，并定义自定义函数，如下所示。标准缩放器通过转换列来缩放数据。`get_random_block_from_data`函数在使用`tf.GradientTape`执行自动微分以获取梯度时非常有用。

*   Python3

```python
import numpy as np
import sklearn.preprocessing as prep
import tensorflow.keras.layers as layers
def standard_scale(X_train, X_test):
    preprocessor = prep.StandardScaler().fit(X_train)
    X_train = preprocessor.transform(X_train)
    X_test = preprocessor.transform(X_test)
    return X_train, X_test
def get_random_block_from_data(data, batch_size):
    start_index = np.random.randint(0, len(data) - batch_size)
    return data[start_index:(start_index + batch_size)]
```

自编码器可能具有有损的中间表示，也称为压缩表示。这种降维在许多存在无损图像数据压缩的用例中非常有用。因此我们可以说，自编码器的编码器部分将数据编码为密集表示。这里我们将使用 TensorFlow 子类化 API 来定义编码器和解码器的自定义层。

*   Python3




## 第 11 章：在 PyTorch 中实现自编码器

自编码器是一种神经网络，它对给定的输入生成“n 层”编码，并尝试使用生成的代码重构输入。这种神经网络架构分为编码器结构、解码器结构和潜在空间（也称为“瓶颈”）。为了学习输入的数据表示，网络使用无监督数据进行训练。这些压缩的数据表示经过解码过程，从而重构输入。自编码器是一个建模恒等函数的回归任务。

## 编码器结构

该结构包含一个传统的前馈神经网络，其结构旨在预测输入数据的潜在视图表示。其表示为：

![描述：h_z = f_e(g_e(x_i))](img/Image00038.jpg)

其中代表隐藏层 1，代表隐藏层 2，代表自编码器的输入，而`h`代表输入的低维数据空间。

## 解码器结构

该结构包含一个前馈神经网络，但数据的维度按照编码器层的顺序增加，以预测输入。其表示为：

其中代表隐藏层 1，代表隐藏层 2，代表编码器结构生成的低维数据空间，而![描述：\bar x ](img/Image00039.jpg)代表重构的输入。

## 潜在空间结构

这是模型输入的数据表示或低级压缩表示。解码器结构使用这种低维形式的数据来重构输入。它由![描述：h_z](img/Image00040.jpg)表示。

![`media.geeksforgeeks.org/wp-content/uploads/20210706190234/autoencoderarchitecture-552x660.png`](img/Image00041.gif)

## 自编码器架构

在上图中，顶部的三层代表编码器块，而底部的三层代表解码器块。潜在状态空间位于架构的中间。自编码器用于图像压缩、特征提取、降维等。现在让我们看看实现。

## 所需模块

*   `torch`：这个 Python 包提供了基于自动微分系统的高级张量计算和深度神经网络。

```
pip install torch
```

*   `torchvision`：该模块包含用于计算机视觉的广泛数据库、图像架构和转换。

```
pip install torchvision
```

## 在 Pytorch 中实现自编码器

### 步骤 1：导入模块

我们将使用`torch`包中的`torch.optim`和`torch.nn`模块，以及`torchvision`包中的`datasets`和`transforms`。在本文中，我们将使用流行的 MNIST 数据集，该数据集包含 0 到 9 之间手写单个数字的灰度图像。

```python
import torch
from torchvision import datasets
from torchvision import transforms
import matplotlib.pyplot as plt
```

### 步骤 2：加载数据集

此代码片段使用`DataLoader`模块将 MNIST 数据集加载到加载器中。数据集被下载并转换为图像张量。使用`DataLoader`模块，张量被加载并准备使用。数据集加载时启用了打乱功能，批处理大小为 64。

```python
# 将图像转换为 PyTorch 张量
tensor_transform = transforms.ToTensor()

# 下载 MNIST 数据集
dataset = datasets.MNIST(root = "./data",
                         train = True,
                         download = True,
                         transform = tensor_transform)

# DataLoader 用于加载数据集
# 用于训练
loader = torch.utils.data.DataLoader(dataset = dataset,
                                     batch_size = 32,
                                     shuffle = True)
```

### 步骤 3：创建自编码器类

在此代码片段中，编码器部分按顺序降低数据的维度，如下所示：

`28*28 = 784 ==> 128 ==> 64 ==> 36 ==> 18 ==> 9`

## TensorFlow 实现

然后我们扩展`tf.keras.Model`来定义一个自定义模型，该模型利用我们之前定义的自定义层来形成自编码器模型。`call`函数被重写，这是当数据提供给模型对象时的前向传播。注意`@tf.function`函数装饰器。它确保函数执行发生在图中，从而加快执行速度。

```python
class Encoder(tf.keras.layers.Layer):
    '''编码来自 MNIST 数据集的数字'''
    def __init__(self,
                n_dims,
                name ='encoder',
                **kwargs):
        super(Encoder, self).__init__(name = name, **kwargs)
        self.n_dims = n_dims
        self.n_layers = 1
        self.encode_layer = layers.Dense(n_dims, activation ='relu')

    @tf.function
    def call(self, inputs):
        return self.encode_layer(inputs)

class Decoder(tf.keras.layers.Layer):
    '''解码来自 MNIST 数据集的数字'''
    def __init__(self,
                n_dims,
                name ='decoder',
                **kwargs):
        super(Decoder, self).__init__(name = name, **kwargs)
        self.n_dims = n_dims
        self.n_layers = len(n_dims)
        self.decode_middle = layers.Dense(n_dims[0], activation ='relu')
        self.recon_layer = layers.Dense(n_dims[1], activation ='sigmoid')

    @tf.function
    def call(self, inputs):
        x = self.decode_middle(inputs)
        return self.recon_layer(x)
```

```python
class Autoencoder(tf.keras.Model):
    '''用于 MNIST 数字的普通自编码器'''
    def __init__(self,
                 n_dims =[200, 392, 784],
                 name ='autoencoder',
                 **kwargs):
        super(Autoencoder, self).__init__(name = name, **kwargs)
        self.n_dims = n_dims
        self.encoder = Encoder(n_dims[0])
        self.decoder = Decoder([n_dims[1], n_dims[2]])

    @tf.function
    def call(self, inputs):
        x = self.encoder(inputs)
        return self.decoder(x)
```

以下代码块准备数据集，并在训练自编码器之前，将数据准备好输入到函数的预处理管道中。

```python
mnist = tf.keras.datasets.mnist
(X_train, _), (X_test, _) = mnist.load_data()

X_train = tf.cast(np.reshape(
        X_train, (X_train.shape[0],
                  X_train.shape[1] * X_train.shape[2])), tf.float64)

X_test = tf.cast(
        np.reshape(X_test,
                   (X_test.shape[0],
                    X_test.shape[1] * X_test.shape[2])), tf.float64)

X_train, X_test = standard_scale(X_train, X_test)
```

TensorFlow 的最佳实践是使用`tf.data.Dataset`从数据集中快速获取带有打乱批次的张量切片，用于训练。以下代码块演示了`tf.data`的使用，并定义了训练自编码器模型的超参数。

```python
train_data = tf.data.Dataset.from_tensor_slices(
        X_train).batch(128).shuffle(buffer_size = 1024)
test_data = tf.data.Dataset.from_tensor_slices(
        X_test).batch(128).shuffle(buffer_size = 512)

n_samples = int(len(X_train) + len(X_test))
training_epochs = 20
batch_size = 128
display_step = 1

optimizer = tf.optimizers.Adam(learning_rate = 0.01)
mse_loss = tf.keras.losses.MeanSquaredError()
loss_metric = tf.keras.metrics.Mean()
```

我们已经完成了训练自编码器模型的所有先决条件！我们剩下的就是定义一个自编码器对象，并使用优化器和损失函数编译模型，然后在上面调用`model.train`，使用上面定义的超参数。瞧！你可以看到损失在减少，自编码器在提高其性能！

```python
ae = Autoencoder([200, 392, 784])
ae.compile(optimizer = tf.optimizers.Adam(0.01),
           loss ='categorical_crossentropy')
ae.fit(X_train, X_train, batch_size = 64, epochs = 5)
```




输入节点的数量为 784，这些节点被编码为潜在空间中的 9 个节点。而在解码器部分，数据的维度被线性增加到原始输入大小，以重建输入。

`9 ==> 18 ==> 36 ==> 64 ==> 128 ==> 784 ==> 28*28 = 784`

其中输入是 9 节点的潜在空间表示，输出是`28*28`的重建输入。

编码器从`28*28`个节点的`Linear`层开始，后接一个`ReLU`层，如此继续直到维度减少到 9 个节点。解码器使用这 9 个数据表示，通过编码器架构的逆过程来恢复原始图像。解码器架构使用一个`Sigmoid`层将值范围限制在 0 到 1 之间。

*   Python3

```python
# 创建一个 PyTorch 类
# 28*28 ==> 9 ==> 28*28
class AE(torch.nn.Module):
    def __init__(self):
        super().__init__()
        # 构建一个线性编码器，包含 Linear 层
        # 后接 Relu 激活函数
        # 784 ==> 9
        self.encoder = torch.nn.Sequential(
            torch.nn.Linear(28 * 28, 128),
            torch.nn.ReLU(),
            torch.nn.Linear(128, 64),
            torch.nn.ReLU(),
            torch.nn.Linear(64, 36),
            torch.nn.ReLU(),
            torch.nn.Linear(36, 18),
            torch.nn.ReLU(),
            torch.nn.Linear(18, 9)
        )
        # 构建一个线性解码器，包含 Linear 层
        # 后接 Relu 激活函数
        # Sigmoid 激活函数
        # 输出值在 0 到 1 之间
        # 9 ==> 784
        self.decoder = torch.nn.Sequential(
            torch.nn.Linear(9, 18),
            torch.nn.ReLU(),
            torch.nn.Linear(18, 36),
            torch.nn.ReLU(),
            torch.nn.Linear(36, 64),
            torch.nn.ReLU(),
            torch.nn.Linear(64, 128),
            torch.nn.ReLU(),
            torch.nn.Linear(128, 28 * 28),
            torch.nn.Sigmoid()
        )

    def forward(self, x):
        encoded = self.encoder(x)
        decoded = self.decoder(encoded)
        return decoded
```

## 步骤 4：初始化模型

我们使用均方误差函数来验证模型，并使用学习率为 0.1、权重衰减为 10^{-8}的 Adam 优化器。

*   Python3

```python
# 模型初始化
model = AE()

# 使用 MSE 损失函数进行验证
loss_function = torch.nn.MSELoss()

# 使用学习率 lr = 0.1 的 Adam 优化器
optimizer = torch.optim.Adam(model.parameters(),
                             lr = 1e-1,
                             weight_decay = 1e-8)
```

## 步骤 5：创建输出生成

每个 epoch 的输出通过将参数传递给`Model()`类来计算，最终的张量存储在输出列表中。图像被重塑为`(-1, 784)`并作为参数传递给`Autoencoder`类，该类随后返回重建的图像。损失函数使用`MSELoss`函数计算并绘制。在优化器中，初始梯度值通过`zero_grad()`设为零。`loss.backward()`计算梯度值并存储。使用`step()`函数更新优化器。

输出列表中的原始图像和重建图像被分离并转换为 NumPy 数组，用于绘制图像。

注意：此代码片段的执行时间取决于处理器类型，大约需要 15 到 20 分钟。为获得快速结果，请初始化`epoch = 1`。使用 GPU/TPU 运行时以加快计算速度。

*   Python3

```python
epochs = 20
outputs = []
losses = []
for epoch in range(epochs):
    for (image, _) in loader:
      # 将图像重塑为 (-1, 784)
      image = image.reshape(-1, 28*28)
      # 自编码器的输出
      reconstructed = model(image)
      # 计算损失函数
      loss = loss_function(reconstructed, image)
      # 梯度被设为零，
      # 计算梯度并存储。
      # .step() 执行参数更新
      optimizer.zero_grad()
      loss.backward()
      optimizer.step()
      # 将损失存储在列表中以便绘图
      losses.append(loss)
    outputs.append((epochs, image, reconstructed))

# 定义绘图样式
plt.style.use('fivethirtyeight')
plt.xlabel('Iterations')
plt.ylabel('Loss')
# 绘制最后 100 个值
plt.plot(losses[-100:])
```

输出：

![`media.geeksforgeeks.org/wp-content/uploads/20210708155146/lossgraph.png`](img/Image00043.jpg)

损失函数图

## 步骤 6：自编码器的输入/重建输入

第一个输入图像数组和第一个重建输入图像数组已使用`plt.imshow()`绘制。

*   Python3

```python
for i, item in enumerate(image):
  # 重塑数组以便绘图
  item = item.reshape(-1, 28, 28)
  plt.imshow(item[0])

for i, item in enumerate(reconstructed):
  item = item.reshape(-1, 28, 28)
  plt.imshow(item[0])
```

输出：

![`media.geeksforgeeks.org/wp-content/uploads/20210708112221/inputandrecon.png`](img/Image00044.gif)

示例图 1：输入图像（左）和重建输入（右）

![`media.geeksforgeeks.org/wp-content/uploads/20210708162404/inputandrecon1.png`](img/Image00045.gif)

示例图 2：输入图像（左）和重建输入（右）

尽管重建的图片看起来足够，但它们非常粗糙。为了改善这一结果，可以添加额外的层和/或神经元，或者可以在卷积神经网络架构上构建自编码器模型。对于降维，自编码器非常有用。然而，它也可用于数据去噪和理解数据集的分布。

## 第 12 章：生成对抗网络（GANs）基础

GANs 是一种使用深度学习方法（如 CNN，卷积神经网络）进行生成建模的方法。生成建模是一种无监督学习方法，涉及自动发现和学习输入数据中的模式，以便模型可用于从原始数据集生成新的样本。

GANs 是一种通过将问题构建为包含两个子模型的监督学习问题来训练生成模型的方法。GANs 有两个组成部分：

1.  生成器：它被训练来生成新的数据集，例如在计算机视觉中，它从现有的真实世界图像生成新的图像。
2.  判别器：它将这些图像与一些真实世界的样本进行比较，并对真实和虚假图像进行分类。

示例：

生成器生成一些随机图像（例如桌子），然后判别器将这些图像与一些真实世界的桌子图像进行比较，并将反馈发送给自己和生成器。请看图 1 中的 GAN 结构。

![`media.geeksforgeeks.org/wp-content/uploads/20200518193100/gan_1.png`](img/Image00046.jpg)

图 1：GAN 结构

GAN 是如何工作的？让我们以生成狗的图像为例。

### 步骤 1 - 判别器的训练

1.  首先，一些随机噪声信号被发送给生成器，生成器创建一些包含噪声的无用图像
2.  （见图 2）。
3.  判别器接收两个输入。第一个是从生成器生成的样本输出图像，第二个是真实世界的狗图像样本。
4.  之后，判别器在比较两幅图像后填充一些值（概率），如图 2 所示。它为生成器输出图像计算出 0.8、0.3 和 0.5，为真实世界图像计算出 0.1、0.9 和 0.2。
5.  现在，通过将生成图像的概率与 0（零）比较，将真实世界图像的概率与 1（一）比较来计算误差。（例如：0-0.8，0-0.3，0-0.5 和 1-0.1，1-0.9，1-0.2）。
6.  计算完各个误差后，它将计算累积误差（损失），该误差被反向传播，判别器的权重被调整。这就是判别器的训练方式。

![`media.geeksforgeeks.org/wp-content/uploads/20200518193309/step1_gan.png`](img/Image00047.jpg)

图 2：GAN 步骤 1

### 步骤 2 – 生成器的训练：




# 第 13 章：生成对抗网络（GAN）

生成对抗网络（GAN）是一种深度学习架构，由两个神经网络在零和博弈框架中相互竞争组成。GAN 的目标是生成与已知数据分布相似的新合成数据。

## 什么是生成对抗网络？

生成对抗网络（GAN）是一类强大的神经网络，用于无监督学习。它由 Ian J. Goodfellow 于 2014 年开发并引入。GAN 基本上由两个相互竞争的神经网络模型系统组成，它们相互竞争，能够分析、捕捉和复制数据集内的变化。

## 为什么最初要开发 GAN？

人们注意到，大多数主流神经网络只需在原始数据中添加少量噪声，就很容易被欺骗而错误分类。令人惊讶的是，添加噪声后的模型对错误预测的置信度甚至高于正确预测时的置信度。这种对抗性的原因在于，大多数机器学习模型是从有限数量的数据中学习的，这是一个巨大的缺点，因为它容易过拟合。此外，输入和输出之间的映射几乎是线性的。尽管不同类别之间的分离边界看起来是线性的，但实际上它们是由线性部分组成的，特征空间中一个点的微小变化都可能导致数据被错误分类。

## GAN 是如何工作的？

生成对抗网络（GAN）可以分为三个部分：

*   **生成式：** 学习一个生成模型，该模型用概率模型描述数据是如何生成的。
*   **对抗式：** 模型的训练是在对抗环境中进行的。
*   **网络：** 使用深度神经网络作为人工智能（AI）算法进行训练。

在 GAN 中，有一个生成器和一个判别器。生成器生成数据的假样本（无论是图像、音频等），并试图欺骗判别器。另一方面，判别器试图区分真实样本和假样本。生成器和判别器都是神经网络，它们在训练阶段相互竞争运行。这些步骤会重复多次，在此过程中，生成器和判别器在各自的工作上会变得越来越好。这项工作可以通过下面的图示来可视化：

![生成对抗网络架构及其组件](img/Image00049.jpg)

生成对抗网络架构及其组件

这里，生成模型捕捉数据的分布，并以这样的方式训练：它试图最大化判别器犯错的概率。另一方面，判别器基于一个模型，该模型估计它收到的样本来自训练数据而非生成器的概率。GAN 被表述为一个极小极大博弈，其中判别器试图最小化其奖励`V(D, G)`，而生成器试图最小化判别器的奖励，或者换句话说，最大化其损失。这可以用下面的公式进行数学描述：

![GAN 模型的损失函数](img/Image00050.jpg)

GAN 模型的损失函数

其中，

*   `G` = 生成器
*   `D` = 判别器
*   `Pdata(x)` = 真实数据的分布
*   `P(z)` = 生成器的分布
*   `x` = 来自`Pdata(x)`的样本
*   `z` = 来自`P(z)`的样本
*   `D(x)` = 判别器网络
*   `G(z)` = 生成器网络

## 生成器模型

生成器在判别器空闲时进行训练。在判别器被生成器的假数据训练后，我们可以获得其预测结果，并利用这些结果来训练生成器，使其比之前的状态更好，以试图欺骗判别器。

## 判别器模型

判别器在生成器空闲时进行训练。在此阶段，网络仅进行前向传播，不进行反向传播。判别器在真实数据上训练`n`个周期，看它是否能正确地将它们预测为真实数据。同时，在此阶段，判别器也在来自生成器的假生成数据上进行训练，看它是否能正确地将它们预测为假数据。

## 不同类型的 GAN 模型

1.  **原始 GAN：** 这是最简单的 GAN 类型。这里，生成器和判别器是简单的多层感知器。在原始 GAN 中，算法非常简单，它试图使用随机梯度下降来优化数学方程。
2.  **条件 GAN（CGAN）：** CGAN 可以被描述为一种深度学习方法，其中引入了一些条件参数。在 CGAN 中，生成器中添加了一个额外的参数`y`以生成相应的数据。标签也被放入判别器的输入中，以便判别器帮助区分真实数据和假生成数据。
3.  **深度卷积 GAN（DCGAN）：** DCGAN 是 GAN 最流行也是最成功的实现之一。它由卷积网络代替多层感知器组成。卷积网络的实现没有使用最大池化，实际上被卷积步幅所取代。此外，各层不是全连接的。
4.  **拉普拉斯金字塔 GAN（LAPGAN）：** 拉普拉斯金字塔是一种线性可逆的图像表示，由一组相隔一个倍频程的带通图像加上一个低频残差组成。这种方法使用多个生成器和判别器网络以及不同级别的拉普拉斯金字塔。这种方法主要用于因为它能产生非常高质量的图像。图像首先在金字塔的每一层进行下采样，然后在反向传播的每一层再次上采样，在此过程中，图像在这些层从条件 GAN 中获取一些噪声，直到达到其原始大小。
5.  **超分辨率 GAN（SRGAN）：** SRGAN 顾名思义是一种设计 GAN 的方法，其中使用深度神经网络与对抗网络一起以产生更高分辨率的图像。这种类型的 GAN 在将原生低分辨率图像进行最优上采样以增强其细节并最小化误差方面特别有用。

## 使用 Pytorch 实现 GAN

### 步骤 1：导入所需的库

*   Python3

```python
import torch
import torch.nn as nn
import torch.optim as optim
import torchvision
from torchvision import datasets, transforms
import matplotlib.pyplot as plt
import numpy as np

# Set device
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
```

### 步骤 2：加载数据集

*   Python3

## GAN 训练过程

1.  如步骤 1 中所述，损失被反向传播到判别器以调整其权重。现在我们还需要将误差反向传播到生成器，以便它也能调整其权重并训练自己生成改进的图像。
2.  现在，从生成器生成的图像被用作生成器本身的输入，而不是随机噪声。
3.  生成器新生成的图像现在将作为判别器的输入，判别器再次计算概率，如 0.5、0.1 和 0.2。（见图 2）
4.  现在，通过将生成图像的概率与 1（一）进行比较来计算误差。
5.  计算单个误差后，它将计算累积误差（损失），该误差被反向传播，并调整生成器的权重。这就是生成器的训练方式。

![`media.geeksforgeeks.org/wp-content/uploads/20200518193436/step2_gan.png`](img/Image00048.jpg)

图 2：GAN 步骤 2

经过几次迭代后，你会看到生成器开始生成接近真实世界的图像。

## GAN 的应用

1.  生成图像
2.  超分辨率
3.  图像修改
4.  照片级真实感图像
5.  人脸老化




### 步骤 3：定义后续流程中使用的参数

```python
# 超参数
latent_dim = 100
lr = 0.0002
beta1 = 0.5
beta2 = 0.999
num_epochs = 10
```

### 步骤 4：定义用于构建生成器的工具类

```python
# 定义生成器
class Generator(nn.Module):
    def __init__(self, latent_dim):
        super(Generator, self).__init__()
        self.model = nn.Sequential(
            nn.Linear(latent_dim, 128 * 8 * 8),
            nn.ReLU(),
            nn.Unflatten(1, (128, 8, 8)),
            nn.Upsample(scale_factor=2),
            nn.Conv2d(128, 128, kernel_size=3, padding=1),
            nn.BatchNorm2d(128, momentum=0.78),
            nn.ReLU(),
            nn.Upsample(scale_factor=2),
            nn.Conv2d(128, 64, kernel_size=3, padding=1),
            nn.BatchNorm2d(64, momentum=0.78),
            nn.ReLU(),
            nn.Conv2d(64, 3, kernel_size=3, padding=1),
            nn.Tanh()
        )

    def forward(self, z):
        img = self.model(z)
        return img
```

### 步骤 5：定义用于构建判别器的工具类

```python
# 定义判别器
class Discriminator(nn.Module):
    def __init__(self):
        super(Discriminator, self).__init__()
        self.model = nn.Sequential(
            nn.Conv2d(3, 32, kernel_size=3, stride=2, padding=1),
            nn.LeakyReLU(0.2),
            nn.Dropout(0.25),
            nn.Conv2d(32, 64, kernel_size=3, stride=2, padding=1),
            nn.ZeroPad2d((0, 1, 0, 1)),
            nn.BatchNorm2d(64, momentum=0.82),
            nn.LeakyReLU(0.25),
            nn.Dropout(0.25),
            nn.Conv2d(64, 128, kernel_size=3, stride=2, padding=1),
            nn.BatchNorm2d(128, momentum=0.82),
            nn.LeakyReLU(0.2),
            nn.Dropout(0.25),
            nn.Conv2d(128, 256, kernel_size=3, stride=1, padding=1),
            nn.BatchNorm2d(256, momentum=0.8),
            nn.LeakyReLU(0.25),
            nn.Dropout(0.25),
            nn.Flatten(),
            nn.Linear(256 * 5 * 5, 1),
            nn.Sigmoid()
        )

    def forward(self, img):
        validity = self.model(img)
        return validity
```

### 步骤 6：构建生成对抗网络

```python
# 定义生成器和判别器
# 初始化生成器和判别器
generator = Generator(latent_dim).to(device)
discriminator = Discriminator().to(device)

# 损失函数
adversarial_loss = nn.BCELoss()

# 优化器
optimizer_G = optim.Adam(generator.parameters()
                         , lr=lr, betas=(beta1, beta2))
optimizer_D = optim.Adam(discriminator.parameters()
                         , lr=lr, betas=(beta1, beta2))
```

### 步骤 7：训练生成对抗网络

```python
# 训练循环
for epoch in range(num_epochs):
    for i, batch in enumerate(dataloader):
        # 将列表转换为张量
        real_images = batch[0].to(device)
        # 对抗性真实标签
        valid = torch.ones(real_images.size(0), 1, device=device)
        fake = torch.zeros(real_images.size(0), 1, device=device)
        # 配置输入
        real_images = real_images.to(device)

        # ---------------------
        #  训练判别器
        # ---------------------
        optimizer_D.zero_grad()
        # 采样噪声作为生成器输入
        z = torch.randn(real_images.size(0), latent_dim, device=device)
        # 生成一批图像
        fake_images = generator(z)
        # 衡量判别器对真实和虚假图像的分类能力
        real_loss = adversarial_loss(discriminator
                                     (real_images), valid)
        fake_loss = adversarial_loss(discriminator
                                     (fake_images.detach()), fake)
        d_loss = (real_loss + fake_loss) / 2
        # 反向传播并优化
        d_loss.backward()
        optimizer_D.step()

        # -----------------
        #  训练生成器
        # -----------------
        optimizer_G.zero_grad()
        # 生成一批图像
        gen_images = generator(z)
        # 对抗性损失
        g_loss = adversarial_loss(discriminator(gen_images), valid)
        # 反向传播并优化
        g_loss.backward()
        optimizer_G.step()

        # ---------------------
        #  进度监控
        # ---------------------
        if (i + 1) % 100 == 0:
            print(
                f"Epoch [{epoch+1}/{num_epochs}]"
                f"Batch {i+1}/{len(dataloader)} "
                f"Discriminator Loss: {d_loss.item():.4f} "
                f"Generator Loss: {g_loss.item():.4f}"
            )

    # 每个 epoch 保存生成的图像
    if (epoch + 1) % 10 == 0:
        with torch.no_grad():
            z = torch.randn(16, latent_dim, device=device)
            generated = generator(z).detach().cpu()
            grid = torchvision.utils.make_grid(generated,
                                               nrow=4, normalize=True)
            plt.imshow(np.transpose(grid, (1, 2, 0)))
            plt.axis("off")
            plt.show()
```

**输出：**

```
Epoch [10/10] Batch 1500/1563 Discriminator Loss: 0.5253 Generator Loss: 1.3269
```

## 生成对抗网络（GANs）的应用

GANs，即生成对抗网络，在许多不同领域有着广泛的用途。以下是 GANs 一些被广泛认可的应用：

1.  **图像合成与生成**：GANs 常用于图像合成和生成任务。通过学习描述数据集的分布，它们可以创建模仿训练数据的、全新的、逼真的图像。这类生成网络促进了逼真头像、高分辨率照片和新艺术作品的创作。

2.  **图像到图像的转换**：GANs 可用于解决图像到图像转换的问题，其目标是将输入图像从一个域转换到另一个域，同时保留其关键特征。例如，GANs 可用于将白天图像转换为夜晚图像，将草图转换为逼真图像，或改变图像的艺术风格。

3.  **文本到图像的合成**：GANs 已被用于根据文本描述创建视觉内容。给定一个文本输入（如短语或标题），GANs 可以生成与该描述相对应的图像。这种应用可能会影响如何使用基于文本的指令来制作逼真的视觉材料。

4.  **数据增强**：GANs 可以通过创建合成数据样本来增强现有数据，从而提高机器学习模型的鲁棒性和泛化能力。

5.  **用于训练的数据生成**：GANs 可以增强低分辨率图像的分辨率和质量。通过在低分辨率和高分辨率图像对上进行训练，GANs 可以从低分辨率输入生成高分辨率图像，从而在医学成像、卫星成像和视频增强等各种应用中实现更好的图像质量。

6.  **风格迁移与编辑**：GANs 已被用于图像和视频的风格迁移与编辑。它们可以学习参考图像或视频的风格，并将该风格应用于其他图像或视频，从而实现艺术转换，例如将照片转换为绘画或改变视频的外观。

## 生成对抗网络（GANs）的优势

1.  **合成数据生成**：GANs 可以生成新的、类似于某些已知数据分布的合成数据，这对于数据增强、异常检测或创意应用非常有用。

2.  **高质量结果**：GANs 可以在图像合成、视频合成、音乐合成和其他任务中产生高质量、逼真的结果。

3.  **无监督学习**：GANs 可以在没有标签数据的情况下进行训练，使其适用于标签数据稀缺或难以获取的无监督学习任务。




## 优势
GANs 具有广泛的适用性，可用于图像合成、文本到图像合成、图像到图像转换、异常检测、数据增强等多种任务。

## 生成对抗网络（GANs）的缺点

1.  **训练不稳定性**：GANs 可能难以训练，存在不稳定、模式崩溃或无法收敛的风险。
2.  **计算成本**：GANs 可能需要大量计算资源，训练速度较慢，尤其是在处理高分辨率图像或大型数据集时。
3.  **过拟合**：GANs 可能会对训练数据过拟合，生成的合成数据与训练数据过于相似，缺乏多样性。
4.  **偏见与公平性**：GANs 可能会反映训练数据中存在的偏见和不公平，导致生成具有歧视性或偏见的合成数据。
5.  **可解释性与问责性**：GANs 可能是不透明的，难以解释或说明，这使得确保其应用的问责性、透明度或公平性变得具有挑战性。

## 第 14 章：生成对抗网络（GANs）的用例

- **图像合成**：从给定的数据分布生成新的、逼真的图像，例如人脸、风景或动物。
- **文本到图像合成**：根据文本描述生成图像，例如场景描述、物体描述或属性。
- **图像到图像转换**：将图像从一个领域转换到另一个领域，例如将灰度图像转换为彩色、改变场景的季节或将草图转换为逼真的图像。
- **异常检测**：识别数据中的异常或离群值，例如检测金融交易中的欺诈、检测网络入侵或在医学影像中识别病症。
- **数据增强**：增加用于训练深度学习模型的数据集的大小和多样性，例如在计算机视觉、语音识别或自然语言处理中。
- **视频合成**：从给定的数据分布生成新的、逼真的视频序列，例如人类动作序列、动物行为或动画序列。
- **音乐合成**：从给定的数据分布生成新的、原创的音乐，例如音乐流派、风格或配器。
- **3D 模型合成**：从给定的数据分布生成新的、逼真的 3D 模型，例如物体、场景或形状。

生成对抗网络（GANs）因其能够从给定的图像数据集生成图像而广受欢迎，但除此之外，GANs 现在正被用于各种应用。这是一类神经网络，包含一个判别器模块和一个生成器模块，它们协同工作，能够生成新的样本，而不仅仅是分类或预测样本的类别。

一些新发现的 GANs 用例包括：

- **安全**：人工智能已被证明对许多行业大有裨益，但它也面临着网络威胁的问题。GANs 被证明是应对对抗性攻击的有力工具。对抗性攻击使用多种技术来欺骗深度学习架构。通过创建虚假样本并训练模型来识别它们，我们能够抵御这些攻击。
- **使用 GANs 生成数据**：数据是任何深度学习算法最重要的关键。通常，数据越多，任何深度学习算法的性能就越好。但在许多情况下，例如健康诊断，数据量是受限的，在这种情况下，就需要生成高质量的数据。GANs 正被用于此目的。
- **隐私保护**：在许多情况下，我们的数据需要保密。这在国防和军事应用中尤其有用。我们有许多数据加密方案，但每种方案都有其局限性，在这种情况下，GANs 可能会很有用。最近，在 2016 年，谷歌开启了一项新的研究路径，使用 GAN 竞争框架来解决加密问题，其中两个网络必须在创建代码和破解代码方面进行竞争。
- **数据操作**：我们可以将 GANs 用于伪风格迁移，即修改主体的一部分，而无需进行完整的风格迁移。例如，在许多应用中，我们希望给图像添加微笑，或者只处理图像的眼睛部分。这也可以扩展到其他领域，如自然语言处理、语音处理等。例如，我们可以处理段落中选定的词语，而不修改整个段落。

## 优势或劣势

### 生成对抗网络（GAN）用例的优势

1.  **图像合成**：GANs 可以生成高质量、逼真的图像，可用于娱乐、艺术或营销等多种应用。
2.  **文本到图像合成**：GANs 可以根据文本描述生成图像，这对于生成插图、动画或虚拟环境很有用。
3.  **图像到图像转换**：GANs 可以将图像从一个领域转换到另一个领域，可用于着色、风格迁移或数据增强。
4.  **异常检测**：GANs 可以识别数据中的异常或离群值，这对于检测欺诈、网络入侵或病症很有用。
5.  **数据增强**：GANs 可以增加用于训练深度学习模型的数据集的大小和多样性，从而提高其性能、鲁棒性或泛化能力。
6.  **视频合成**：GANs 可以生成高质量、逼真的视频序列，可用于动画、电影或视频游戏。
7.  **音乐合成**：GANs 可以生成新的、原创的音乐，可用于音乐创作、表演或娱乐。
8.  **3D 模型合成**：GANs 可以生成高质量、逼真的 3D 模型，可用于建筑、设计或工程。

### 生成对抗网络（GAN）用例的缺点

1.  **训练难度**：GANs 可能难以训练，并且需要大量计算资源，这对某些应用来说可能是一个障碍。
2.  **过拟合**：GANs 可能会对训练数据过拟合，生成的合成数据与训练数据过于相似，缺乏多样性。
3.  **偏见与公平性**：GANs 可能会反映训练数据中存在的偏见和不公平，导致生成具有歧视性或偏见的合成数据。
4.  **可解释性与问责性**：GANs 可能是不透明的，难以解释或说明，这使得确保其应用的问责性、透明度或公平性变得具有挑战性。
5.  **质量控制**：如果生成器和判别器没有得到适当训练，GANs 可能会生成不真实或不相关的合成数据，这会影响结果的质量。

## 第 15 章：使用 Keras 构建生成对抗网络

**前提条件**：生成对抗网络

本文将演示如何使用 Keras 库构建一个生成对抗网络。使用的数据集是预加载到 Keras 中的 `CIFAR10 Image dataset`。你可以在此处阅读关于该数据集的信息。

![`media.geeksforgeeks.org/wp-content/uploads/20190625151115/gans_gfg1.jpg`](img/Image00049.jpg)

### 步骤 1：导入所需的库

```python
import numpy as np
import matplotlib.pyplot as plt
import keras
from keras.layers import Input, Dense, Reshape, Flatten, Dropout
from keras.layers import BatchNormalization, Activation, ZeroPadding2D
from keras.layers.advanced_activations import LeakyReLU
from keras.layers.convolutional import UpSampling2D, Conv2D
from keras.models import Sequential, Model
from keras.optimizers import Adam, SGD
```

### 步骤 2：加载数据

```python
# 加载 CIFAR10 数据
(X, y), (_, _) = keras.datasets.cifar10.load_data()
# 选择单个类别的图像
# 数字是随机选择的，可以选择 1 到 10 之间的任何数字
X = X[y.flatten() == 8]
```

### 步骤 3：定义后续过程中使用的参数

```python
# 定义输入形状
image_shape = (32, 32, 3)
latent_dimensions = 100
```




步骤 4：定义一个用于构建生成器的实用函数

```python
def build_generator():
    model = Sequential()
    #Building the input layer
    model.add(Dense(128 * 8 * 8, activation="relu",
                    input_dim=latent_dimensions))
    model.add(Reshape((8, 8, 128)))
    model.add(UpSampling2D())
    model.add(Conv2D(128, kernel_size=3, padding="same"))
    model.add(BatchNormalization(momentum=0.78))
    model.add(Activation("relu"))
    model.add(UpSampling2D())
    model.add(Conv2D(64, kernel_size=3, padding="same"))
    model.add(BatchNormalization(momentum=0.78))
    model.add(Activation("relu"))
    model.add(Conv2D(3, kernel_size=3, padding="same"))
    model.add(Activation("tanh"))
    #Generating the output image
    noise = Input(shape=(latent_dimensions,))
    image = model(noise)
    return Model(noise, image)
```

步骤 5：定义一个用于构建判别器的实用函数

```python
def build_discriminator():
    #Building the convolutional layers
    #to classify whether an image is real or fake
    model = Sequential()
    model.add(Conv2D(32, kernel_size=3, strides=2,
                     input_shape=image_shape, padding="same"))
    model.add(LeakyReLU(alpha=0.2))
    model.add(Dropout(0.25))
    model.add(Conv2D(64, kernel_size=3, strides=2, padding="same"))
    model.add(ZeroPadding2D(padding=((0,1),(0,1))))
    model.add(BatchNormalization(momentum=0.82))
    model.add(LeakyReLU(alpha=0.25))
    model.add(Dropout(0.25))
    model.add(Conv2D(128, kernel_size=3, strides=2, padding="same"))
    model.add(BatchNormalization(momentum=0.82))
    model.add(LeakyReLU(alpha=0.2))
    model.add(Dropout(0.25))
    model.add(Conv2D(256, kernel_size=3, strides=1, padding="same"))
    model.add(BatchNormalization(momentum=0.8))
    model.add(LeakyReLU(alpha=0.25))
    model.add(Dropout(0.25))
    #Building the output layer
    model.add(Flatten())
    model.add(Dense(1, activation='sigmoid'))
    image = Input(shape=image_shape)
    validity = model(image)
    return Model(image, validity)
```

步骤 6：定义一个用于显示生成图像的实用函数

```python
def display_images():
    r, c = 4,4
    noise = np.random.normal(0, 1, (r * c,latent_dimensions))
    generated_images = generator.predict(noise)
    #Scaling the generated images
    generated_images = 0.5 * generated_images + 0.5
    fig, axs = plt.subplots(r, c)
    count = 0
    for i in range(r):
        for j in range(c):
            axs[i,j].imshow(generated_images[count, :,:,])
            axs[i,j].axis('off')
            count += 1
    plt.show()
    plt.close()
```

步骤 7：构建生成对抗网络

```python
# Building and compiling the discriminator
discriminator = build_discriminator()
discriminator.compile(loss='binary_crossentropy',
                      optimizer=Adam(0.0002,0.5),
                      metrics=['accuracy'])

#Making the Discriminator untrainable
#so that the generator can learn from fixed gradient
discriminator.trainable = False

# Building the generator
generator = build_generator()

#Defining the input for the generator
#and generating the images
z = Input(shape=(latent_dimensions,))
image = generator(z)

#Checking the validity of the generated image
valid = discriminator(image)

#Defining the combined model of the Generator and the Discriminator
combined_network = Model(z, valid)
combined_network.compile(loss='binary_crossentropy',
                         optimizer=Adam(0.0002,0.5))
```

步骤 8：训练网络

```python
num_epochs=15000
batch_size=32
display_interval=2500
losses=[]

#Normalizing the input
X = (X / 127.5) - 1.

#Defining the Adversarial ground truths
valid = np.ones((batch_size, 1))
#Adding some noise 
valid += 0.05 * np.random.random(valid.shape)
fake = np.zeros((batch_size, 1))
fake += 0.05 * np.random.random(fake.shape)

for epoch in range(num_epochs):
            #Training the Discriminator
            #Sampling a random half of images
            index = np.random.randint(0, X.shape[0], batch_size)
            images = X[index]
            #Sampling noise and generating a batch of new images
            noise = np.random.normal(0, 1, (batch_size, latent_dimensions))
            generated_images = generator.predict(noise)
            #Training the discriminator to detect more accurately
            #whether a generated image is real or fake
            discm_loss_real = discriminator.train_on_batch(images, valid)
            discm_loss_fake = discriminator.train_on_batch(generated_images, fake)
            discm_loss = 0.5 * np.add(discm_loss_real, discm_loss_fake)
            #Training the Generator
            #Training the generator to generate images
            #which pass the authenticity test
            genr_loss = combined_network.train_on_batch(noise, valid)
            #Tracking the progress
            if epoch % display_interval == 0:
                 display_images()
```

Epoch 0:

![Epoch 0](img/Image00051.jpg)

Epoch 2500:

![Epoch 2500](img/Image00052.jpg)

Epoch 5000:

![Epoch 5000](img/Image00053.jpg)

Epoch 7500:

![Epoch 7500](img/Image00054.jpg)

Epoch 10000:

![Epoch 10000](img/Image00055.jpg)

Epoch 12500:

![Epoch 12500](img/Image00056.jpg)

请注意，图像质量随着每个 epoch 的增加而提高。

步骤 8：评估性能

网络的性能将通过将最后一个 epoch 生成的图像与原始图像进行视觉比较来评估。

a) 绘制原始图像

```python
#Plotting some of the original images 
s=X[:40]
s = 0.5 * s + 0.5
f, ax = plt.subplots(5,8, figsize=(16,10))
for i, image in enumerate(s):
    ax[i//8, i%8].imshow(image)
    ax[i//8, i%8].axis('off')
plt.show()
```

![原始图像](img/Image00057.jpg)

b) 绘制最后一个 epoch 生成的图像

```python
#Plotting some of the last batch of generated images
noise = np.random.normal(size=(40, latent_dimensions))
generated_images = generator.predict(noise)
generated_images = 0.5 * generated_images + 0.5
f, ax = plt.subplots(5,8, figsize=(16,10))
for i, image in enumerate(generated_images):
    ax[i//8, i%8].imshow(image)
    ax[i//8, i%8].axis('off')
plt.show()
```

![生成图像](img/Image00058.jpg)

通过视觉比较这两组图像，可以得出结论：该网络正在以可接受的水平运行。可以通过训练网络更长时间或调整网络参数来提高图像质量。

## 第 16 章：循环生成对抗网络 (CycleGAN)

GANs 由 Ian Goodfellow 提出。Cycle GAN 用于将一张图像的特征转移到另一张图像，或者可以将图像的分布映射到另一张图像。在 CycleGAN 中，我们将问题视为图像重建问题。我们首先获取一个图像输入（`x`），并使用生成器`G`将其转换为重建图像。然后，我们使用生成器`F`将此过程从重建图像反转回原始图像。然后，我们计算真实图像和重建图像之间的均方误差损失。这个`cycle_GAN`最重要的特点是，它可以在没有配对的图像上进行这种图像转换，即输入图像和输出图像之间不存在任何关系。

![配对与非配对](img/Image00059.jpg)

## 架构



# CycleGAN 架构详解

与所有对抗网络一样，CycleGAN 也包含两个部分：生成器和判别器。生成器的任务是从期望的分布中生成样本，而判别器的任务是判断样本是来自真实分布（真实）还是由生成器生成的（伪造）。

![CycleGAN 架构](img/Image00060.jpg)

CycleGAN 的架构与其他 GAN 的不同之处在于，它包含两个映射函数（`G` 和 `F`）作为生成器，以及它们对应的判别器（`Dx` 和 `Dy`）。生成器映射函数如下：

![生成器映射函数](img/Image00061.jpg)

其中 `X` 是输入图像分布，`Y` 是期望的输出分布（例如梵高风格）。对应的判别器为：

- `Dx`：区分 `G(X)`（生成的输出）与 `Y`（真实输出）。
- `Dy`：区分 `F(Y)`（生成的逆向输出）与 `X`（输入分布）。

为了进一步规范化映射，作者在对抗损失之外，还使用了两个额外的损失函数：前向循环一致性损失和后向循环一致性损失。前向循环一致性损失优化了以下循环：

![前向循环](img/Image00062.jpg)

![前向循环一致性损失](img/Image00063.jpg)

后向循环一致性损失优化了以下循环：

![后向循环](img/Image00064.jpg)

![后向循环一致性损失](img/Image00065.jpg)

![输入输出重构](img/Image00066.jpg)

## 生成器架构

每个 CycleGAN 生成器包含三个部分：

*   编码器
*   转换器
*   解码器

输入图像被送入编码器。编码器通过卷积从输入图像中提取特征，压缩图像的表示，但增加了通道数。编码器包含 3 个卷积层，将表示尺寸缩小为原始图像的 1/4。考虑一个尺寸为 `(256, 256, 3)` 的图像输入编码器，编码器的输出将是 `(64, 64, 256)`。

然后，编码器的输出在应用激活函数后被送入转换器。转换器包含 6 或 9 个残差块，具体数量取决于输入的大小。转换器的输出随后被送入解码器，解码器使用 2 个分数步长的反卷积块，将表示尺寸恢复到原始大小。

![生成器架构](img/Image00067.jpg)

生成器的架构为：

`c7s1-64, d128, d256, R256, R256, R256, R256, R256, R256, u128, u64, c7s1-3`

其中：
- `c7s1-k` 表示一个 7×7 的卷积-实例归一化-ReLU 层，具有 `k` 个滤波器，步长为 1。
- `dk` 表示一个 3×3 的卷积-实例归一化-ReLU 层，具有 `k` 个滤波器，步长为 2。
- `Rk` 表示一个残差块，包含两个 3×3 的卷积层，两层具有相同数量的滤波器。
- `uk` 表示一个 3×3 的分数步长卷积-实例归一化-ReLU 层，具有 `k` 个滤波器，步长为 1/2（即反卷积操作）。

## 判别器架构

在判别器中，作者使用了 PatchGAN 判别器。PatchGAN 与常规 GAN 判别器的区别在于，常规 GAN 将 256×256 的图像映射到一个标量输出，表示“真实”或“伪造”，而 PatchGAN 将 256×256 的图像映射到一个 NxN（此处为 70×70）的输出数组 `X`，其中每个 `X_ij` 表示图像中的 `ij` 块是真实还是伪造。

![判别器架构](img/Image00068.jpg)

判别器的架构为：

`C64-C128-C256-C512`

其中 `Ck` 是一个 4×4 的卷积-实例归一化-LeakyReLU 层，具有 `k` 个滤波器，步长为 2。我们在第一层（`C64`）不应用实例归一化。在最后一层之后，我们应用卷积操作来产生 1×1 的输出。

## 应用

*   **集合风格迁移**：作者在从 Flickr 和 WikiArt 下载的风景照片上训练了模型。与其他神经风格迁移的工作不同，CycleGAN 学习模仿整个艺术作品集的风格，而不是转移单个选定艺术品的风格。因此，它可以生成不同的风格，例如：梵高、塞尚、莫奈和浮世绘。

![风格迁移](img/Image00069.jpg)

**风格迁移结果**

![风格迁移结果对比](img/Image00070.jpg)

**不同风格迁移结果对比**

*   **对象变换**：CycleGAN 可以将对象从一个 ImageNet 类别变换到另一个类别，例如：斑马与马、苹果与橙子等。

    *   苹果 <—> 橙子：

![苹果与橙子变换](img/Image00071.jpg)

*   **季节迁移**：CycleGAN 也可以将图像从冬季迁移到夏季，反之亦然。为此，模型在从 Flickr 下载的 854 张冬季照片和 1273 张夏季照片（优胜美地）上进行训练。

![季节迁移](img/Image00072.jpg)

*   **从绘画生成照片**：CycleGAN 也可以用于将绘画转换为照片，反之亦然。然而，为了改进这种转换，作者还引入了一个额外的损失，称为身份损失。该损失可以定义为：

![身份损失公式](img/Image00073.jpg)

![从绘画生成照片](img/Image00074.jpg)

*   **照片增强**：CycleGAN 也可用于照片增强。为此，模型接收来自两个类别的图像，这些图像由智能手机相机拍摄（通常由于低光圈而具有较深的景深）和 DSLR 拍摄（具有较浅的景深）。对于此任务，模型将图像从智能手机质量转换为 DSLR 质量。

![照片增强](img/Image00075.jpg)

## 评估指标

*   **AMT 感知研究**：对于地图/航拍照片任务，作者在 Amazon Mechanical Turk (AMT) 上运行了“真实 vs 伪造”感知研究，以评估我们输出的真实性。参与者被展示一系列图像对，其中一张是真实照片或地图，另一张是伪造的（由我们的算法或基线生成），并被要求点击他们认为是真实的图像。

*   **FCN 分数**：对于 Cityscapes 标签/照片数据集，作者使用了 FCN 分数。FCN 为生成的照片预测一个标签图。然后可以使用标准的语义分割指标将该标签图与输入的真实标签进行比较。这里使用的标准分割指标是 Cityscapes 数据集中常用的逐像素精度、每类 IoU 和平均类 IoU。

## 结果

*   对于地图/航拍任务，AMT“真实 vs 伪造”测试的结果如下：

![AMT 结果](img/Image00076.jpg)

在此任务中，作者从 Google Maps 和 Google Earth 抓取数据，并在不同的 GAN 方法上进行评估，并与真实数据进行比较。



![`media.geeksforgeeks.org/wp-content/uploads/20200529223858/maptolabelresult.PNG`](img/Image00077.jpg)

![`media.geeksforgeeks.org/wp-content/uploads/20200529225059/FCNscores.PNG`](img/Image00078.jpg)

## 不同指标的分类性能

Cityscapes 数据集的部分结果如下

![`media.geeksforgeeks.org/wp-content/uploads/20200529225058/FCNscoreresults.PNG`](img/Image00079.jpg)

## 缺点与局限性

*   当我们需要执行颜色或纹理变换时，`CycleGAN` 可能很有用，然而当应用于执行几何变换时，`CycleGAN` 的表现并不理想。这是因为其生成器架构是为执行图像的外观变化而训练的。

![`media.geeksforgeeks.org/wp-content/uploads/20200529234321/FailureCases-660x256.PNG`](img/Image00080.jpg)

Cycle GAN 的失败案例

# 第 17 章：StyleGAN – 风格生成对抗网络

生成对抗网络（`GAN`）由 Ian Goodfellow 于 2014 年提出。自诞生以来，已有大量改进被提出，使其成为生成合成数据（包括合成图像）的最先进方法。然而，这些改进大多集中在模型的判别器部分，以优化生成器的生成能力。这也意味着，对生成器部分的关注较少，导致对 `GAN` 的生成器部分缺乏控制。在生成过程中，有一些参数可以改变，例如背景、前景和风格；对于人脸，也有许多特征可以在生成不同图像时被修改，例如姿态、发色、眼睛颜色等。

`Style GAN` 在生成器部分提出了许多改变，使其能够生成照片级逼真的高质量图像，并能修改生成器部分的某些部分。

## 架构

`Style GAN` 使用了基线渐进式 `GAN` 架构，并对其生成器部分提出了一些改变。然而，判别器架构与基线渐进式 `GAN` 非常相似。让我们逐一看看这些架构上的改变。

![`media.geeksforgeeks.org/wp-content/uploads/20200522215634/20200522.jpg`](img/Image00081.jpg)

Style GAN 架构

*   **基线渐进式增长 GAN：** `Style GAN` 使用基线渐进式 `GAN` 架构，这意味着生成图像的尺寸从非常低的分辨率（4×4）逐渐增加到高分辨率（1024 x1024）。这是通过在两个模型中添加新的块来支持更大的分辨率来实现的，该过程在模型适应较小分辨率后进行，以使其更加稳定。

*   **双线性采样：** 论文作者在生成器和判别器中都使用了双线性采样，而不是最近邻上/下采样（这在之前的基线渐进式 `GAN` 架构中使用过）。他们通过在每个上采样层之后和每个下采样层之前，使用可分离的二阶二项式滤波器对激活进行低通滤波来实现这种双线性采样。

*   **映射网络和风格网络：** 映射网络的目标是将输入的潜在向量生成为中间向量，其不同元素控制不同的视觉特征。这里没有直接将潜在向量提供给输入层，而是使用了映射。在本文中，大小为 512 的潜在向量（`z`）被映射到另一个大小为 512 的向量（`w`）。映射函数使用 8 层 `MLP`（8 个全连接层）实现。映射网络的输出（`w`）在传入合成网络之前，会经过一个学习到的仿射变换（`A`），该合成网络包含 `AdaIN`（自适应实例归一化）模块。该模型将编码的映射转换为生成的图像。

![`media.geeksforgeeks.org/wp-content/uploads/20200521215508/traditionvsstyleGAN.PNG`](img/Image00082.jpg)

Style GAN 与传统架构的生成器架构对比

*   `AdaIN` 的输入是 `y = (y_s, y_b)`，这是通过对（`w`）应用（`A`）生成的。`AdaIN` 操作由以下方程定义：

![描述：AdaIN (x_i, y) = y_{s, i}\left ( \left ( x_i - \mu_i \right )/ \sigma_i \right )) + y_{b, i} ](img/Image00083.jpg)

其中每个特征图 `x` 都被单独归一化，然后使用风格 `y` 中对应的标量分量进行缩放和偏置。因此，`y` 的维度是该层特征图（`x`）数量的两倍。合成网络包含 18 个卷积层，每个分辨率（4×4 – 1024×1024）对应 2 层。

*   **移除传统的（潜在）输入：** 大多数先前的风格迁移模型使用随机输入来创建生成器的初始潜在代码，即 4×4 级别的输入。然而，Style-GAN 的作者得出结论，图像生成特征由 `w` 和 `AdaIN` 控制。因此，他们用一个 4x4x512 的常量矩阵替换了初始输入。这也提高了网络的性能。

*   **添加噪声输入：** 在 `AdaIN` 操作之前，向每个激活图添加高斯噪声（由 `B` 表示）。每个块生成不同的噪声样本，并根据该层的缩放因子进行解释。

*   人脸有许多微小且可视为随机的方面，例如雀斑、头发的确切位置、皱纹等特征，这些使图像更逼真并增加了输出的多样性。将这些小特征插入 `GAN` 图像的常用方法是向输入向量添加随机噪声。

*   **混合正则化：** 风格生成在合成网络的每一级使用中间向量，这可能导致网络学习不同级别之间的相关性。为了减少相关性，模型随机选择两个输入向量（`z_1` 和 `z_2`）并为它们生成中间向量（`w_1` 和 `w_2`）。然后，它使用第一个向量训练某些级别，并在随机分割点切换到另一个向量来训练其余级别。这种在随机分割点的切换确保了网络不会过多地学习相关性。

## 基于分辨率的风格：图像

![`media.geeksforgeeks.org/wp-content/uploads/20200521215633/coarsefineresult.PNG`](img/Image00084.jpg)

粗糙、中等和精细图像中的风格变化。这里 A 和 B 是从风格混合生成的结果

为了对生成图像的风格有更多控制，合成网络提供了对不同细节级别（或分辨率）风格的控制。这些不同级别定义为：

1.  **粗糙** – 分辨率（4×4 – 8×8） – 影响姿态、大致发型、脸型等

2.  **中等** – 分辨率（16×16 – 32×32） – 影响更精细的面部特征、发型、眼睛开合等。

3.  **精细** – 分辨率（64×64 – 1024×1024） – 影响（眼睛、头发和皮肤）的颜色以及微观特征。

本文作者还在这些级别之间改变了噪声。因此，噪声将控制这些级别中风格的变化。例如：粗糙级别的噪声导致更广泛结构的变化，而精细级别的噪声导致图像更精细细节的变化。

## 特征解耦研究

这些特征解耦研究的目的是衡量特征分离的变化。在本文中，作者提出了两个独立的特征解耦指标：

*   **感知路径长度：** 在这个指标中，我们测量在两个随机输入之间进行插值时，两个连续图像的 `VGG` 嵌入之间的加权差异。

    *   潜在空间 `Z` 上的平均感知路径长度定义为所有可能端点的平均值




*   其中`z1`, `z2` ? `P(z)`, `t` ? `U(0, 1)`, `G`是生成器（即，对于基于风格的网络，`g ?f`），而`d(·, ·)`评估生成图像之间的感知距离。这里`slerp`代表球面插值。感知距离的剧烈变化意味着多个特征同时发生了变化，并且它们可能是纠缠在一起的。

*   线性可分性：在此方法中，我们观察潜在空间点通过线性超平面被分离成两个不同集合的程度，使得每个集合对应于图像的特定二元属性。例如，每张人脸图像要么属于男性，要么属于女性。

本文作者将这些指标应用于`w`（中间映射）和`z`（潜在空间），并得出结论：`w`更具可分性。这也强调了 8 层映射网络的重要性。

结果：

![`media.geeksforgeeks.org/wp-content/uploads/20200521220330/ffhqvariation-660x137.PNG`](img/Image00085.jpg)

本文在 Celeba-HQ 数据集上生成了最先进的结果。本文还提出了一种新的人脸数据集，称为 Flicker Face HQ (FFHQ)数据集，其变化性远大于 Celeba-HQ。这种风格-GAN 架构在 FFHQ 数据集上也生成了相当好的结果。以下是该架构在这两个数据集上的结果（FID 分数）。

![`media.geeksforgeeks.org/wp-content/uploads/20200521204248/Results.png`](img/Image00086.jpg)

这里我们使用从训练集中随机选择的 50,000 张图像计算 FID 分数，并取训练过程中遇到的最低距离。

# 第三部分：强化学习

## 第 18 章：深入理解强化学习

近年来，强化学习的主题绝对得到了发展，自从在旧 Atari 游戏上取得了惊人的结果，DeepMind 以 AlphaGo 取得的胜利，以及在机器人手臂操作方面的惊人突破（甚至在 1v1 dota 中击败了职业选手）。自 2012 年 ImageNet 分类挑战赛取得令人印象深刻的突破以来，监督式深度学习的成功不断积累，各行各业的人们开始使用深度神经网络来解决各种新问题，包括如何在复杂动态环境中学习智能行为。

### 为什么监督学习不同于强化学习？

因此，监督学习被用于大多数机器学习应用中。这意味着你向神经网络模型提供输入，并知道你的模型应该产生什么输出。因此，你可以使用反向传播方法计算梯度来训练网络以产生你想要的输出。那么，假设你想在监督设置中教一个神经网络玩乒乓球，你会让一个优秀的人类玩家玩几个小时的乒乓球，你会创建一个数据集，其中记录了人类在屏幕上看到的所有帧，以及他对这些帧采取的行动。因此，无论是什么驱动了向上或向下箭头，我们都可以将这些输入帧输入到一个非常简单的神经网络中，该网络可以在输出端产生两种简单的行为。它要么选择向上或向下动作，我们可以通过简单地在人类游戏数据集上使用反向传播等方法来训练该神经网络以复制人类游戏玩家的动作。

然而，这种方法有两个显著的缺点：

*   监督学习需要创建一个数据集进行训练，这并非总是一项容易的任务。

*   如果你训练你的神经网络模型仅仅模仿人类玩家的动作，那么你的智能体永远不可能比那个人类玩家更擅长玩乒乓球游戏。例如，如果你想训练一个神经网络比那个人类玩家更擅长玩乒乓球游戏。

### 强化学习的工作原理：

![`media.geeksforgeeks.org/wp-content/uploads/20220214110501/ImagefromiOS1-660x296.jpg`](img/Image00087.jpg)

幸运的是，有一种方法，它被称为强化学习。因此，框架和强化学习与监督学习框架惊人地相似。所以我们仍然有一个输入帧，我们将其通过一个神经网络模型，网络产生一个输出动作，向上或向下。但现在我们不知道目标标签，所以我们不知道在任何情况下我们应该向上还是向下，因为我们没有数据集进行训练。策略网络是强化学习中将输入帧转换为输出动作的网络。一种称为策略梯度的策略现在是训练策略网络的最简单方法之一。在策略梯度中，策略是从一个完全随机的网络开始。你从游戏引擎向该网络输入一帧。它生成一个随机的向上动作，你意识到，要么向上，要么向下。带着这个动作返回到游戏引擎。循环继续，游戏引擎生成下一帧，而在这个例子中，网络可能是一个完全连接的网络。

然而，你也可以在那里使用卷积，你的网络的输出现在将由两个数字组成：向上的概率和向下的概率。在训练期间，你将从分布中采样，这样你就不会总是重复完全相同的动作。这将帮助你的智能体更随机地探索世界，希望发现更大的奖励，更重要的是，更好的行为。因为我们希望我们的智能体能够完全自主地学习，我们将给它的唯一反馈是游戏的记分牌。所以，任何时候我们的智能体得分，它会得到+1 的奖励，如果对手得分，我们的智能体会得到-1 的惩罚，而智能体的主要目标是优化其策略以收集尽可能多的奖励。所以，为了训练我们的策略网络，我们要做的第一件事是收集大量数据。只需运行一些游戏帧通过你的网络，选择随机动作，并将它们反馈给引擎以生成一系列随机的乒乓球游戏。显然，因为我们的智能体还没有学到任何有价值的东西，它会输掉大部分比赛，但关键是，我们的智能体可能会幸运地随机选择一系列真正导致得分的动作。在这种情况下，我们的智能体会得到奖励，并且重要的是要记住，对于每个回合，无论我们想要的是正奖励还是负奖励，我们都可以计算出梯度，这些梯度将使我们的智能体的动作在未来更有可能发生。这是至关重要的，因为策略梯度将使用普通梯度来提高那些动作在未来发生的概率，对于每个我们有正奖励的回合。当我们得到负奖励时，我们将应用相同的梯度，但我们将它乘以-1，这个负号将确保我们在一个特别糟糕的回合中做出的所有动作在未来发生的可能性降低。因此，在训练我们的策略网络时，导致负奖励的动作将逐渐被过滤掉，而导致正奖励的动作将变得越来越可能，所以从某种意义上说，我们的智能体正在学习打乒乓球。

### 策略梯度的缺点：

所以，我们可以利用策略梯度来训练一个神经网络打乒乓球。但使用这种策略有几个实质性的缺点，就像往常一样。让我们再次回到乒乓球。想象一下，你的智能体已经练习了一段时间，并且实际上非常擅长打乒乓球，来回击球，但然后在回合结束时犯了一个错误。它让球穿过并受到了惩罚。策略梯度的问题在于，它们假设因为我们输掉了那个回合，我们在那里做出的所有动作一定都是糟糕的，这将降低未来重复这些动作的可能性。

### 信用分配困境：




但请记住，在该片段的大部分时间里，我们的表现都非常出色，因此我们不想降低这些行为出现的概率，这在强化学习中被称为**信用分配困境**。这种情况指的是，如果你在片段结束时获得了一个奖励，那么究竟是哪些特定行为导致了这一特定奖励？这个问题完全源于我们处于**稀疏奖励**的设定中。也就是说，我们并非对每一个动作都获得奖励，而是在一个完整的片段结束后才获得奖励，我们的智能体必须弄清楚其动作序列中的哪个元素最终导致了它所获得的奖励，就像打砖块的例子一样。例如，我们的智能体应该理解，只有在球撞击前的那些动作才是真正关键的；球飞走之后的所有动作都与最终回报无关。由于这种稀疏奖励设定，强化学习算法的采样效率通常很低，这意味着你必须给它们大量的训练时间，它们才能学到有价值的东西。

## 蒙特祖玛的复仇强化学习算法

当比较强化学习算法与人类学习的效率时，事实证明，在某些极端情况下，稀疏奖励设定会完全失效。在游戏《蒙特祖玛的复仇》中，智能体的任务是穿越一系列梯子、跳过骷髅、拿到钥匙，然后前往门口——以进入下一关。问题在于，通过随机行动，你的智能体永远看不到任何奖励，因为你知道获得该奖励所需的行动序列过于复杂。通过随机行动，它永远无法到达那里，你的策略梯度也永远不会收到任何正奖励，因此它将无从下手。机器人领域也是如此，你可能想训练一个机械臂抓取一个物体并将其堆叠到另一个物体上。一个普通的机器人大约有七个可活动的关节，因此它的动作空间很大。如果你只在它通过随机探索成功堆叠了一个方块时才给予正奖励，它将永远看不到任何好处。同样值得注意的是，这与我们在计算机视觉等领域看到的常规监督式深度学习成就相比如何。计算机视觉之所以如此有效，是因为每个输入帧都有一个目标标签，允许使用反向传播等技术进行非常高效的梯度下降。而在强化学习场景中，你面对的是稀疏奖励设定这一巨大难题。这就是为什么，尽管像将一个方块堆叠到另一个方块上这样看似简单的任务，即使对于最先进的深度学习来说也显得相当困难，但解决稀疏奖励问题的常用方法一直是使用**奖励塑形**。

![Image00088.jpg](img/Image00088.jpg)

## 奖励塑形

手动创建一个奖励函数以引导你的策略朝向某些期望行为的做法被称为奖励塑形。例如，在《蒙特祖玛的复仇》中，你可以每次在智能体避开骷髅或拿到钥匙时给予它奖励，这些额外的奖励将鼓励你的策略以特定方式行动。

虽然这显然使你的策略更容易收敛到期望行为，但奖励塑形存在一些缺点：

*   首先，奖励塑形是一个特定的过程，必须为每个你想训练策略的新环境单独完成。如果以雅达利基准测试为例，你将不得不为其中的每个游戏创建不同的奖励系统，这根本无法扩展。

*   第二个问题是，奖励塑形受到所谓的**对齐问题**的困扰。事实证明，在许多情况下，塑造你的奖励函数是相当困难的。你的智能体会设计出一些巧妙的方案，以确保它在无所作为的情况下获得大量奖励。在某种程度上，策略只是对你设计的那个特定奖励函数过拟合，而不是泛化到你心中预期的行为。

有很多奖励塑形失败的有趣例子。例如，如果一个智能体被训练跳跃，而奖励函数是其脚与地面之间的距离，那么该智能体会学会长出非常高的身体并做一些后空翻，以确保它的脚离地面非常远。请看下面的方程式，这是一个用于机器人控制任务的塑形奖励函数，可以让你了解奖励塑形可能有多困难。

![Image00089.jpg](img/Image00089.jpg)

![Image00090.jpg](img/Image00090.jpg)

![Image00091.jpg](img/Image00091.jpg)

人们只能想象研究人员为了实现期望行为，在开发这个精确的奖励机制上花费了多少心血。



最后，在某些情况下，例如 AlphaGo，你不想进行任何奖励塑造，因为它会将你的策略限制在人类行为范围内，而这并不总是可取的。因此，我们目前面临的困境是：我们知道在稀疏环境中进行训练很困难，但构建奖励函数也同样困难，而且我们并不总是想这样做。许多网络资源将强化学习描述为某种神奇的 AI 秘方，使智能体能够自我学习或超越其先前形态，但现实是，这些进步中的大多数都是当今世界上最杰出的头脑工作的结果。幕后有大量的艰苦工程工作，因此我认为，在我们这个由广告业务驱动的点击诱饵海洋中，驾驭数字领域最困难的方面之一就是区分事实与虚构。波士顿动力公司的 Atlas 机器人就是我所说的一个很好的例子。所以，如果你走到街上问一千个人谁拥有最先进的机器人，他们很可能会指向波士顿动力公司的 Atlas，因为每个人都看过它做后空翻的视频。然而，如果你考虑波士顿动力公司真正擅长什么，从他们之前的研究记录论文来看，那里进行大量深度学习的可能性极低。别误会，他们确实在做很多先进的机器人技术，但这些机器人中并没有太多自主行为或智能决策，所以请不要误会。波士顿动力公司是一家优秀的机器人公司，但他们所塑造的媒体印象可能会让许多不了解幕后情况的人感到困惑。尽管如此，鉴于当前的研究状况，我们不应轻视这些技术可能带来的潜在危险。越来越多的人对 AI 安全研究感兴趣是件好事，因为像自主武器和大规模监控这样的问题必须得到认真对待。我们唯一的希望是国际法能够跟上我们正在见证的巨大技术进步。另一方面，我认为媒体过于关注这些技术的负面方面，仅仅因为人们害怕他们不理解的东西，而恐惧比乌托邦更能卖出广告。大多数（如果不是全部）技术进步从长远来看都是有益的，只要我们能确保没有垄断者能够通过恶意使用 AI 来维持或强制执行其主导地位。

## 第 19 章：汤普森采样简介 | 强化学习

强化学习是机器学习的一个分支，也称为在线学习。它用于根据截至时间`t`的数据来决定在`t+1`时刻采取什么行动。这个概念被用于人工智能应用中，例如行走。强化学习的一个流行例子是国际象棋引擎。在这里，智能体根据棋盘状态（环境）决定一系列走法，奖励可以定义为游戏结束时的胜负。

![`media.geeksforgeeks.org/wp-content/uploads/20190820200745/Untitled-drawing13-1.png`](img/Image00092.gif)

汤普森采样（后验采样或概率匹配）是一种用于选择行动的算法，旨在解决多臂老虎机问题中的探索-利用困境。行动会被多次执行，这被称为探索。它使用评估所采取行动的训练信息，而不是通过给出正确行动来指导。正是这一点产生了主动探索的需求，需要明确地进行试错搜索以寻找良好行为。根据这些行动的结果，机器会获得该行动的奖励（1）或惩罚（0）。为了最大化可能改善未来性能的奖励，会执行进一步的行动。假设一个机器人需要拾取几个罐子并将它们放入容器中。每次它将罐子放入容器时，它会记住所遵循的步骤，并训练自己以更好的速度和精度（奖励）执行任务。如果机器人无法将罐子放入容器，它将不会记住该过程（因此速度和性能不会提高），并将被视为惩罚。

汤普森采样的优势在于，随着我们获得越来越多的信息，搜索倾向会减少，这模拟了问题中理想的权衡，即我们希望在更少的搜索中获得尽可能多的信息。因此，当我们数据较少时，该算法倾向于更“以搜索为导向”，而当我们数据很多时，则不那么“以搜索为导向”。

### 多臂老虎机问题

多臂老虎机与具有多个臂的老虎机同义。每次行动选择就像玩一次老虎机的拉杆，奖励就是赢得头奖的回报。通过重复的行动选择，你需要通过将行动集中在最好的拉杆上来最大化你的 winnings。每台机器从特定于该机器的平均奖励的概率分布中提供不同的奖励。在不知道这些概率的情况下，赌徒必须通过一系列拉杆来最大化获得的奖励总和。如果你维护行动价值的估计，那么在任何时间步长，至少有一个行动的估计价值最大。我们称之为贪婪行动。这个问题的类比可以是用户访问网页时显示的广告。臂是每次用户连接到网页时向他们显示的广告。每次用户连接到页面都会产生一次点击。在每一轮中，我们选择一个广告向用户展示。在每一轮`n`中，广告`i`给出奖励`ri(n) ε {0, 1}`：如果用户点击了广告`i`，则`ri(n)=1`，如果用户没有点击，则为`0`。算法的目标将是最大化奖励。另一个类比是医生为一系列重病患者选择实验性治疗。每次行动选择就是一次治疗选择，每次奖励就是患者的生存或健康状况。

### 算法

![`media.geeksforgeeks.org/wp-content/uploads/20190819182956/image-2-2.png`](img/Image00093.jpg)

### 一些实际应用

*   **Netflix 基于物品的推荐系统：** 向用户展示与电影/节目相关的图片，使其更有可能观看。
*   **竞价与股票交易所：** 基于当前股票价格数据预测股票。
*   **交通信号灯控制：** 预测信号延迟。
*   **工业自动化：** 用于在无人干预情况下运输和交付物品的机器人和机器。
*   **机器人技术：** 强化学习用于机器人技术中的运动规划、抓取物体和控制机器人运动。它使机器人能够从经验中学习并根据其环境做出决策。
*   **游戏 AI：** 强化学习已被用于训练 AI 智能体玩国际象棋、围棋和扑克等游戏。它已被用于开发可以与人类玩家竞争的游戏机器人。
*   **自然语言处理（NLP）：** 强化学习在 NLP 中用于训练聊天机器人和虚拟助手，为用户提供个性化回复。它使聊天机器人能够从用户交互中学习，并随着时间的推移改进其回复。
*   **广告：** 强化学习在广告中用于优化广告投放和目标受众。它使广告商能够了解哪些广告表现最佳，并相应地调整其活动。
*   **金融：** 强化学习在金融中用于投资组合管理、欺诈检测和风险评估。它使金融

## 第 20 章：马尔可夫决策过程

强化学习：



# 强化学习

强化学习是机器学习的一种类型。它允许机器和软件代理在特定上下文中自动确定理想行为，以最大化其性能。代理需要简单的奖励反馈来学习其行为；这被称为强化信号。

有许多不同的算法来解决这个问题。事实上，强化学习是由特定类型的问题定义的，其所有解决方案都被归类为强化学习算法。在这个问题中，代理应该根据其当前状态决定要选择的最佳行动。当这个步骤重复时，该问题被称为马尔可夫决策过程。

马尔可夫决策过程模型包含：

*   一组可能的世界状态 `S`。
*   一组模型。
*   一组可能的行动 `A`。
*   一个实值奖励函数 `R(s,a)`。
*   一个策略，即马尔可夫决策过程的解决方案。

![`media.geeksforgeeks.org/wp-content/uploads/markovdecision11.jpg`](img/Image00094.jpg)

## 什么是状态？

状态是一组令牌，表示代理可能处于的每个状态。

## 什么是模型？

模型（有时称为转移模型）给出了行动在状态中的效果。具体来说，`T(S, a, S')` 定义了一个转移 `T`，其中处于状态 `S` 并采取行动 `a` 会将我们带到状态 `S'`（`S` 和 `S'` 可能相同）。对于随机行动（有噪声、非确定性），我们还定义了一个概率 `P(S'|S,a)`，它表示在状态 `S` 中采取行动 `a` 后达到状态 `S'` 的概率。注意，马尔可夫性质指出，在状态中采取的行动的效果仅取决于该状态，而不取决于先前的历史。

## 什么是行动？

行动 `A` 是所有可能行动的集合。`A(s)` 定义了在状态 `S` 中可以采取的行动集合。

## 什么是奖励？

奖励是一个实值奖励函数。`R(s)` 表示仅处于状态 `S` 的奖励。`R(S,a)` 表示处于状态 `S` 并采取行动 `a` 的奖励。`R(S,a,S')` 表示处于状态 `S`，采取行动 `a` 并最终到达状态 `S'` 的奖励。

## 什么是策略？

策略是马尔可夫决策过程的解决方案。策略是从 `S` 到 `a` 的映射。它指示在状态 `S` 中要采取的行动 `a`。

让我们以一个网格世界为例：

![`media.geeksforgeeks.org/wp-content/uploads/markovdecision.jpg`](img/Image00095.jpg)

一个代理生活在这个网格中。上面的例子是一个 3*4 的网格。网格有一个起始状态（网格编号 1,1）。代理的目的是在网格中游荡，最终到达蓝色钻石（网格编号 4,3）。在任何情况下，代理都应该避免火网格（橙色，网格编号 4,2）。另外，网格编号 2,2 是一个被阻挡的网格，它充当墙壁，因此代理无法进入。

代理可以采取以下任何一种行动：`UP`、`DOWN`、`LEFT`、`RIGHT`。

墙壁会阻挡代理的路径，即，如果代理要采取的方向有墙，代理将停留在原地。所以例如，如果代理在起始网格说 `LEFT`，他将停留在起始网格。

**首要目标**：找到从起始点到钻石的最短序列。可以找到两个这样的序列：

*   `RIGHT RIGHT UP UPRIGHT`
*   `UP UP RIGHT RIGHT RIGHT`

让我们取第二个（`UP UP RIGHT RIGHT RIGHT`）进行后续讨论。

现在移动是有噪声的。80% 的时间预期行动正确执行。20% 的时间代理采取的行动导致它以直角移动。例如，如果代理说 `UP`，向上移动的概率是 0.8，而向左移动的概率是 0.1，向右移动的概率是 0.1（因为左和右是向上的直角）。

代理在每个时间步接收奖励：-

*   每一步都有一个小奖励（当也可以称为惩罚时，可以是负数，在上面的例子中，进入火网格的奖励可以是 -1）。
*   大奖励在最后到来（好的或坏的）。
*   目标是最大化奖励总和。

## 第 21 章：贝尔曼方程

根据贝尔曼方程，在给定行动中的长期奖励等于当前行动的奖励加上在后续时间采取的未来行动的预期奖励。让我们先试着理解一下。

让我们举个例子：

这里我们有一个迷宫，这是我们的环境，我们代理的唯一目标是到达奖杯状态（`R = 1`）或获得好奖励，并避免火状态，因为那将是失败（`R = -1`）或会得到坏奖励。

![`media.geeksforgeeks.org/wp-content/uploads/20210914203249/Env11-660x408.png`](img/Image00096.jpg)

图：没有贝尔曼方程

没有贝尔曼方程会发生什么？

最初，我们会给我们的代理一些时间来探索环境，并让它找出一条通往目标的路径。一旦它到达目标，它将回溯其步骤回到起始位置，并标记所有最终通向目标的状态的值为 `V = 1`。

代理将不会遇到任何问题，直到我们改变其起始位置，因为它将无法找到通往奖杯状态的路径，因为所有状态的值都等于 1。所以，为了解决这个问题，我们应该使用贝尔曼方程：

`V(s)=max a (R(s,a)+ γV(s’))`

*   `State(s)`：代理在环境中的当前状态。
*   `Next State(s')`：在状态 `s` 中采取行动 `a` 后，代理到达 `s'`。
*   `Value(V)`：状态的数值表示，帮助代理找到其路径。`V(s)` 这里表示状态 `s` 的值。
*   `Reward(R)`：代理执行行动 `a` 后获得的奖励。
    *   `R(s)`：处于状态 `s` 的奖励。
    *   `R(s,a)`：处于状态并执行行动 `a` 的奖励。
    *   `R(s,a,s')`：处于状态 `s`，采取行动 `a` 并最终到达 `s'` 的奖励。
    *   例如，好奖励可以是 `+1`，坏奖励可以是 `-1`，无奖励可以是 `0`。
*   `Action(a)`：代理在状态 `s` 中可以采取的可能行动集合。例如（`LEFT`、`RIGHT`、`UP`、`DOWN`）。
*   `Discount factor(γ)`：确定代理对遥远未来的奖励相对于即时未来的关心程度。它的值在 0 和 1 之间。较低的值鼓励短期奖励，而较高的值承诺长期奖励。

![`media.geeksforgeeks.org/wp-content/uploads/20210914210519/env21-660x409.png`](img/Image00097.jpg)

图：使用贝尔曼方程

`max` 表示代理在特定状态中可以采取的所有行动中最优的行动，该行动可以在重复此过程的每个连续步骤后带来奖励。

例如：

*   火状态左侧的状态（`V = 0.9`）可以向上、向下、向右移动，但不能向左移动，因为那是墙（不可访问）。在所有这些可用行动中，该状态的最大值是向上行动。
*   我们的代理的当前起始状态可以选择任何随机行动向上或向右，因为两者都以相同的步数通向奖励。

通过使用贝尔曼方程，我们的代理将计算每一步的值，除了奖杯和火状态（`V = 0`），它们不能有值，因为它们是迷宫的终点。

所以，在制定这样的计划后，我们的代理可以通过遵循递增值轻松实现其目标。

## 第 22 章：机器学习中的元学习

传统的机器学习需要一个特定于特定任务的大型数据集，并希望使用这些数据集训练一个用于回归或分类目的的模型。这与人类如何利用过去的经验从仅有的几个例子中快速学习新任务截然不同。



元学习，也被称为“学会学习”，是人工智能（AI）的一种类型，专注于创建能够学习如何学习的模型。换句话说，元学习算法旨在创建能够适应新任务并随时间推移提升性能的 AI 系统，而无需进行大量的重新训练。

元学习算法通常涉及在各种不同的任务上训练模型，目标是学习可泛化的知识，以便能够迁移到新任务。这与传统的机器学习不同，传统机器学习通常在单一任务上训练模型，然后仅用于该任务。

元学习是机器学习的一种，专注于训练模型去学习。它训练开发中的算法，使其能够以最少的人工干预和最短的时间解决新问题。因此，它通常被称为“学会学习”算法。它需要另一个在数据集上训练的机器学习算法。元学习通过分析先前训练算法的输出来学习。

形式上，它可以定义为使用算法或模型的元数据来理解自动学习如何在解决学习问题时变得灵活，从而提高现有学习算法的性能或学习学习算法本身。每个学习算法都基于一组关于数据的假设，这被称为其归纳偏置。它有时也被称为算法的学习偏置。元学习利用元数据，如算法属性（性能指标和准确性）或先前从数据中得出的模式，来学习、选择、修改或组合不同的学习算法，以有效地解决给定的学习问题。

学会学习的过程或元训练过程可以粗略地总结在下图中：

![元学习 - Geeksforgeeks](img/Image00098.jpg)

元学习

## 为什么我们需要元学习

元学习能够使机器从有限的数据中更高效、更有效地学习，并且能够快速适应问题的任何变化。以下是一些元学习过程的例子：

*   **小样本学习**：它是一种学习算法或技术，能够在很少的训练步骤和有限的样本上进行学习。

*   **迁移学习**：它是一种技术，如果两个任务之间存在一些相似性，则可以将知识从一个任务转移到另一个任务。在这种情况下，可以利用另一个预训练模型的知识，使用非常有限的数据和少量步骤的训练来开发另一个模型。

## 学习元参数

一种学习方法是利用著名的反向传播算法。我们可以沿着整个训练过程，将元损失的梯度反向传播回模型的初始权重。通过模型的梯度反向传播元损失涉及计算导数的导数，即二阶导数，这通常计算量很大（增加了元学习模型的复杂性）。像`PyTorch`和`Tensorflow`这样的流行深度学习框架提供了这些功能。为了获得误差值，我们可以简单地将模型的预测与真实标签进行比较。我们还需要一个指标来衡量我们的元学习器（即训练模型本身）的表现如何。找到元损失的一种方法可以是将我们在训练过程中计算的模型损失组合起来（一种可能的组合方式就是简单地将这些损失相加）。像`SGD`、`RMSProp`和`Adam`这样的优化器可以用作元优化器来更新参数（本质上是算法的学习部分）。

元学习包含的三个主要步骤如下：

1.  包含一个学习子模型。

2.  动态归纳偏置：改变学习算法的归纳偏置以匹配给定的问题。这是通过改变学习算法的关键方面来实现的，例如假设表示、启发式公式或参数。存在许多不同的方法。

3.  从模型的元数据中提取有用的知识和经验：元数据包含关于先前学习过程的知识，用于有效地为新任务开发有效的假设。这也是一种归纳迁移的形式。

## 元学习方法

元学习有几种方法，一些常见的方法如下：

*   **基于度量的元学习**：这种方法基本上旨在找到一个度量空间。它类似于最近邻算法，通过测量相似性或距离来学习给定的样本。目标是学习一个函数，将输入样本转换到一个度量空间，其中相近的点具有相似的标签，而相距较远的点具有不同的标签。基于度量的元学习模型的成功取决于核函数的选择，该函数决定了每个标记样本在预测新样本标签时的权重。

    基于度量的元学习的应用包括小样本分类，其目标是使用非常少的样本对新类别进行分类。

1.  **基于优化的元学习**：这种方法专注于优化算法，使其能够在非常少的样本下快速解决新任务。在神经网络中，为了更好地完成任务，通常使用多个神经网络。一个神经网络负责优化（可以使用不同的技术）另一个神经网络的超参数，以提高其性能。

    强化学习中的小样本学习是基于优化的元学习应用的一个例子，其目标是学习一个策略，该策略能够用少量样本处理新问题。

2.  **模型无关元学习（MAML）**：它是一个基于优化的元学习框架，通过学习可泛化的特征（这些特征可用于不同的任务），使模型能够仅用几个样本快速适应新任务。在`MAML`中，模型在一组元训练任务上进行训练，这些任务与目标任务相似但具有不同的数据分布。模型学习一组可泛化的参数，通过执行几个梯度下降步骤，这些参数可以仅用几个样本快速适应新任务。

3.  **基于模型的元学习**：基于模型的元学习是一种著名的元学习算法，它学习如何正确初始化模型参数，以便能够用少量样本快速适应新任务。它通过几个训练步骤快速更新其参数，并通过学习一组通用参数快速适应新任务。它可能是一个为快速更新而设计的具有特定架构的神经网络，也可能是一个可以快速适应新任务的更通用的优化算法。无论哪种情况，快速学习模型都是使用一组元训练任务进行训练的，这些任务与目标任务相似但具有不同的数据分布。

    模型的参数经过训练，使得即使使用来自新任务（新领域）的相对较少的数据样本进行几次梯度下降迭代，也能在该任务上实现良好的泛化。

    基型元学习在各个领域都取得了令人印象深刻的结果，包括小样本学习、机器人技术和自然语言处理。




## 记忆增强神经网络

记忆增强神经网络是一种基于模型的元学习，就像神经图灵机（NTMs）和可微分神经计算机（DNCs）一样，它们使用外部存储器来存储信息，并利用这些信息来提升在新任务上的性能。这些模型通常包含一个与外部存储矩阵交互的控制器网络，使其能够在训练和推理过程中读写存储器。这使它们能够存储重要信息以备后用，并执行复杂的推理和推理任务。NTMs 和 DNCs 在各种任务上都表现出色，包括机器翻译、图像描述和问答。

## 元网络

元网络是一种基于模型的元学习。元网络背后的核心思想是使用一个元学习器来生成特定任务网络的权重，然后用该网络来解决新任务。这个特定任务网络被设计为接收来自元学习器的输入，并产生针对新任务的输出。换句话说，特定任务网络的架构是在元训练阶段由元学习器动态学习的，这使得它能够仅用少量样本就快速适应新任务。

## 贝叶斯元学习

贝叶斯元学习或贝叶斯优化是一族元学习算法，它使用贝叶斯方法来优化一个评估代价高昂的黑盒函数。其方法是构建该函数的概率模型，然后随着新数据的获取而迭代更新该模型。

## 各种元学习技术的比较

| 方法 | 描述 | 应用 |
| :--- | :--- | :--- |
| 基于度量的元学习 | 学习一个度量空间，其中相近的点具有相似的标签。 | 小样本分类。 |
| 基于优化的元学习 | 优化算法，以便在有限数据下快速解决新任务。 | 强化学习中的小样本学习。 |
| 模型无关元学习（MAML） | 一个在有限数据下快速适应新任务的框架。 | 各种机器学习任务。 |
| Reptile | 一种基于梯度的元学习算法，通过迭代更新模型参数。 | 小样本学习。 |
| 通过梯度下降学习梯度下降（L2L-GD2） | 一种优化元优化算法的元学习方法。 | 小样本学习和迁移学习。 |

## 元学习的优势

1.  **元学习提供更快的速度：** 元学习方法能够产生比手工设计模型性能更好、速度更快的学习架构。
2.  **更好的泛化能力：** 元学习模型通过“学会学习”，通常能更有效地泛化到新任务，即使新任务与训练任务差异很大。
3.  **可扩展性：** 元学习可以自动化选择和微调算法的过程，从而增加扩展人工智能应用的潜力。
4.  **所需数据更少：** 这些方法有助于开发更通用的系统，这些系统可以将知识从一个上下文迁移到另一个上下文。这减少了在新上下文中解决问题所需的数据量。
5.  **性能提升：** 元学习可以通过使机器学习模型适应不同的数据集和学习环境来帮助提升其性能。通过利用先验知识和经验，元学习模型可以快速适应新情况并做出更好的决策。
6.  **超参数更少：** 元学习可以帮助减少需要手动调整的超参数数量。通过学习自动优化这些参数，元学习模型可以提升性能并减少手动调优的需求。
7.  **可解释性增强：** 元学习模型可以提供关于不同模型在不同任务和数据集上表现的见解。这可以帮助研究人员和实践者更好地理解机器学习的基本原理，并提高模型的可解释性。
8.  **灵活性更高：** 元学习模型非常灵活，可以应用于广泛的任务和领域。这使得它们非常适合数据稀缺或环境不断变化的应用场景。
9.  **适应性强：** 元学习模型可以从经验中学习并适应新情况，使其对变化的环境具有高度适应性。这在数据分布可能随时间变化的应用中尤其有用，例如自然语言处理或计算机视觉。

## 元学习优化

在机器学习算法的训练过程中，超参数决定了应使用哪些参数。这些变量直接影响模型训练的成功与否。优化超参数可以通过多种方式进行。

1.  **网格搜索：** 网格搜索技术使用手动设置的超参数。在网格搜索期间，会测试所有合适的超参数值组合（在给定范围内）。然后，模型选择最佳的超参数值。但由于这个过程耗时且效率低下，这种方法被视为传统方法。可以在`Sklearn`库中找到网格搜索。
2.  **随机搜索：** 随机搜索方法使用超参数的随机组合来寻找所创建模型的最优解。尽管它具有与网格搜索相似的特点，但已被证明总体上能产生更好的结果。随机搜索的缺点是在计算时会产生较高的波动性。可以在`Sklearn`库中找到随机搜索。随机搜索优于网格搜索。

```python
# Sklearn library installation
pip install sklearn

# Import sklearn library
from sklearn.model_selection import GridSearchCV

# Import sklearn library
from sklearn.linear_model import LinearRegression
```

## 元学习的应用

元学习算法已经在各种应用中得到使用，其中一些包括：

1.  强化学习中的在线学习任务
2.  自然语言处理中的序列建模
3.  计算机视觉中的图像分类任务
4.  **小样本学习：** 元学习可用于训练能够仅用有限数据快速适应新任务的模型。这在收集大量数据成本过高的场景中特别有用，例如医疗诊断或自动驾驶。
5.  **模型选择：** 元学习可以通过学习根据过去的经验为给定任务选择最佳模型，从而帮助自动化模型选择过程。这可以节省时间和资源，同时提高所得模型的准确性和鲁棒性。
6.  **超参数优化：** 元学习可用于自动调整机器学习模型的超参数。通过从过去的经验中学习，元学习模型可以快速找到给定任务的最佳超参数，从而带来更好的性能和更快的训练时间。
7.  **迁移学习：** 元学习可用于促进迁移学习，即将在一个领域学到的知识转移到另一个领域。这在数据稀缺或目标领域与源领域差异巨大的场景中尤其有用。
8.  **推荐系统：** 元学习可用于构建更好的推荐系统，通过学习根据过去的用户行为推荐最相关的项目。这可以提高推荐的准确性和相关性，从而带来更好的用户参与度和满意度。

## 第 23 章：Python 中的 Q 学习





**前置知识：强化学习**

强化学习简而言之是一种学习过程范式，其中学习智能体通过与环境持续交互，随时间推移学会在特定环境中采取最优行为。智能体在其学习过程中会经历其所处环境中的各种不同情况，这些情况被称为状态。当智能体处于某个状态时，它可以从一组允许的动作中进行选择，这些动作可能带来不同的奖励（或惩罚）。学习智能体随时间推移学会最大化这些奖励，以便在任何给定状态下都能表现出最优行为。Q-Learning 是强化学习的一种基本形式，它使用 Q 值（也称为动作值）来迭代地改进学习智能体的行为。

1.  **Q 值或动作值**：Q 值是为状态和动作定义的。`Q(s, a)` 是对在状态 `s` 下执行动作 `a` 有多好的一种估计。`Q(s, a)` 的这种估计将使用 TD 更新规则进行迭代计算，我们将在后续章节中看到。

2.  **奖励与回合**：一个智能体在其生命周期中，从一个起始状态开始，根据其选择的动作以及它所交互的环境，进行多次从当前状态到下一个状态的转换。在每次转换步骤中，智能体从一个状态执行一个动作，从环境中观察到一个奖励，然后转换到另一个状态。如果在任何时间点，智能体最终进入某个终止状态，这意味着没有进一步的转换可能。这被称为一个回合的完成。

3.  **时序差分或 TD 更新**：时序差分或 TD 更新规则可以表示如下：
    ![TD 更新公式](img/Image00099.jpg)
    这个用于估计 Q 值的更新规则应用于智能体与环境交互的每个时间步。所使用的术语解释如下：
    *   `S`：智能体的当前状态。
    *   `A`：根据某种策略选择的当前动作。
    *   `S'`：智能体最终到达的下一个状态。
    *   `A'`：使用当前 Q 值估计选择的下一个最佳动作，即在下一个状态中选择具有最大 Q 值的动作。
    *   `R`：在当前动作响应下从环境观察到的当前奖励。
    *   `γ`（>0 且<=1）：未来奖励的折扣因子。未来奖励的价值低于当前奖励，因此必须进行折扣。由于 Q 值是对从一个状态获得预期奖励的估计，折扣规则也适用于此。
    *   `α`：用于更新 `Q(S, A)` 估计值的步长。

4.  **使用ε-贪婪策略选择动作**：ε-贪婪策略是一种使用当前 Q 值估计选择动作的非常简单的策略。其过程如下：
    *   以概率 `(1-ε)` 选择具有最高 Q 值的动作。
    *   以概率 `(ε)` 随机选择任何动作。

优点：
*   对于那些极难实现的长期结果，这种策略是最佳的实现方式。
*   这种学习范式与人类的学习方式非常相似。因此，它几乎是理想的。
*   该模型有能力修正训练过程中犯下的错误。
*   一旦模型修正了错误，它再次发生的可能性实际上很小。
*   它可以生成解决特定问题的理想模型。

缺点：
*   使用实际样本的缺点。以机器人为例。机器人的硬件通常相当昂贵，容易磨损，并且需要精心维护。修复机器人系统的成本很高。
*   我们不必完全放弃强化学习，而是可以将其与其他技术相结合，以缓解其许多困难。深度学习和强化学习是一种常见的组合。

## 第 24 章：机器学习 | 强化学习算法：使用 Q-learning 的 Python 实现

**前置知识**：Q-Learning 技术。

强化学习是机器学习范式的一种，其中学习算法不是在预设数据上训练，而是基于反馈系统进行训练。这些算法被誉为机器学习的未来，因为它们消除了收集和清理数据的成本。

在本文中，我们将演示如何实现一种基本的强化学习算法，称为 Q-Learning 技术。在这个演示中，我们尝试使用 Q-Learning 技术教一个机器人到达其目的地。

### 步骤 1：导入所需的库

```python
import numpy as np
import pylab as pl
import networkx as nx
```

### 步骤 2：定义并可视化图

```python
edges = [(0, 1), (1, 5), (5, 6), (5, 4), (1, 2),
         (1, 3), (9, 10), (2, 4), (0, 6), (6, 7),
         (8, 9), (7, 8), (1, 7), (3, 9)]
goal = 10
G = nx.Graph()
G.add_edges_from(edges)
pos = nx.spring_layout(G)
nx.draw_networkx_nodes(G, pos)
nx.draw_networkx_edges(G, pos)
nx.draw_networkx_labels(G, pos)
pl.show()
```

![图可视化](img/Image00110.jpg)

**注意**：由于 Python 中的`networkx`库会从给定的边生成随机图，因此重新运行代码时，上述图形可能看起来不同。

### 步骤 3：为机器人定义系统奖励

```python
MATRIX_SIZE = 11
M = np.matrix(np.ones(shape =(MATRIX_SIZE, MATRIX_SIZE)))
M *= -1
for point in edges:
    print(point)
    if point[1] == goal:
        M[point] = 100
    else:
        M[point] = 0
    if point[0] == goal:
        M[point[::-1]] = 100
    else:
        M[point[::-1]]= 0        # point 的反向
M[goal, goal]= 100
print(M)
# 添加目标点往返
```

![奖励矩阵](img/Image00111.jpg)

### 步骤 4：定义训练中要使用的一些实用函数

```python
Q = np.matrix(np.zeros([MATRIX_SIZE, MATRIX_SIZE]))
gamma = 0.75 # 学习参数
initial_state = 1

# 确定给定状态的可用动作
def available_actions(state):
    current_state_row = M[state, ]
    available_action = np.where(current_state_row >= 0)[1]
    return available_action

available_action = available_actions(initial_state)

# 从可用动作中随机选择一个
def sample_next_action(available_actions_range):
    next_action = int(np.random.choice(available_action, 1))
    return next_action

action = sample_next_action(available_action)

def update(current_state, action, gamma):
  max_index = np.where(Q[action, ] == np.max(Q[action, ]))[1]
  if max_index.shape[0] > 1:
      max_index = int(np.random.choice(max_index, size = 1))
  else:
      max_index = int(max_index)
  max_value = Q[action, max_index]
  Q[current_state, action] = M[current_state, action] + gamma * max_value
  if (np.max(Q) > 0):
    return(np.sum(Q / np.max(Q)*100))
  else:
    return (0)

# 根据选择的路径更新 Q 矩阵
update(initial_state, action, gamma)
```

### 步骤 5：使用 Q 矩阵训练和评估机器人





# 第六步：根据环境线索定义并可视化新图

```python
# 定义警察和毒品痕迹的位置
police = [2, 4, 5]
drug_traces = [3, 8, 9]
G = nx.Graph()
G.add_edges_from(edges)
mapping = {0:'0 - Detective', 1:'1', 2:'2 - Police', 3:'3 - Drug traces',
           4:'4 - Police', 5:'5 - Police', 6:'6', 7:'7', 8:'Drug traces',
           9:'9 - Drug traces', 10:'10 - Drug racket location'}
H = nx.relabel_nodes(G, mapping)
pos = nx.spring_layout(H)
nx.draw_networkx_nodes(H, pos, node_size =[200, 200, 200, 200, 200, 200, 200, 200])
nx.draw_networkx_edges(H, pos)
nx.draw_networkx_labels(H, pos)
pl.show()
```

![`media.geeksforgeeks.org/wp-content/uploads/20190529113619/Graph21-300x183.png`](img/Image00114.jpg)

注意：上面的图可能看起来与之前的图有些不同，但它们实际上是相同的图。这是由于 `networkx` 库随机放置节点所致。

# 第七步：为训练过程定义一些实用函数

```python
Q = np.matrix(np.zeros([MATRIX_SIZE, MATRIX_SIZE]))
env_police = np.matrix(np.zeros([MATRIX_SIZE, MATRIX_SIZE]))
env_drugs = np.matrix(np.zeros([MATRIX_SIZE, MATRIX_SIZE]))
initial_state = 1

# 与上文相同
def available_actions(state):
    current_state_row = M[state, ]
    av_action = np.where(current_state_row >= 0)[1]
    return av_action

# 与上文相同
def sample_next_action(available_actions_range):
    next_action = int(np.random.choice(available_action, 1))
    return next_action

# 探索环境
def collect_environmental_data(action):
    found = []
    if action in police:
        found.append('p')
    if action in drug_traces:
        found.append('d')
    return (found)

available_action = available_actions(initial_state)
action = sample_next_action(available_action)

def update(current_state, action, gamma):
  max_index = np.where(Q[action, ] == np.max(Q[action, ]))[1]
  if max_index.shape[0] > 1:
      max_index = int(np.random.choice(max_index, size = 1))
  else:
      max_index = int(max_index)
  max_value = Q[action, max_index]
  Q[current_state, action] = M[current_state, action] + gamma * max_value
  environment = collect_environmental_data(action)
  if 'p' in environment:
    env_police[current_state, action] += 1
  if 'd' in environment:
    env_drugs[current_state, action] += 1
  if (np.max(Q) > 0):
    return(np.sum(Q / np.max(Q)*100))
  else:
    return (0)

# 与上文相同
update(initial_state, action, gamma)

def available_actions_with_env_help(state):
    current_state_row = M[state, ]
    av_action = np.where(current_state_row >= 0)[1]
    # 如果有多个路径，则不偏好任何负值路径
    env_pos_row = env_matrix_snap[state, av_action]
    if (np.sum(env_pos_row < 0)):
        # 我们能否从 av_act 中移除负方向？
        temp_av_action = av_action[np.array(env_pos_row)[0]>= 0]
        if len(temp_av_action) > 0:
            av_action = temp_av_action
    return av_action

# 根据环境确定可用动作
```

# 第八步：可视化环境矩阵

```python
scores = []
for i in range(1000):
    current_state = np.random.randint(0, int(Q.shape[0]))
    available_action = available_actions(current_state)
    action = sample_next_action(available_action)
    score = update(current_state, action, gamma)

# 打印环境矩阵
print('Police Found')
print(env_police)
print('')
print('Drug traces Found')
print(env_drugs)
```

![`media.geeksforgeeks.org/wp-content/uploads/20190529114659/Police_found-300x173.png`](img/Image00115.jpg)

![`media.geeksforgeeks.org/wp-content/uploads/20190529114728/Drugs_found-300x174.png`](img/Image00116.jpg)

# 第九步：训练和评估模型

```python
scores = []
for i in range(1000):
    current_state = np.random.randint(0, int(Q.shape[0]))
    available_action = available_actions_with_env_help(current_state)
    action = sample_next_action(available_action)
    score = update(current_state, action, gamma)
    scores.append(score)

pl.plot(scores)
pl.xlabel('Number of iterations')
pl.ylabel('Reward gained')
pl.show()
```

![`media.geeksforgeeks.org/wp-content/uploads/20190529115331/Plot21-300x190.png`](img/Image00117.jpg)

上面的例子非常基础，许多实际例子，如 `自动驾驶汽车`，都涉及 `博弈论` 的概念。

## 第 25 章：深度 Q 学习

`Q 学习` 是先决条件，因为 Q 学习的过程为工作代理创建了一个精确的矩阵，代理可以“参考”该矩阵以在长期内最大化其奖励。虽然这种方法本身没有错，但它只适用于非常小的环境，当环境中的状态和动作数量增加时，它很快就会失去可行性。上述问题的解决方案源于认识到矩阵中的值只有相对重要性，即这些值相对于其他值才具有重要性。因此，这种思考引导我们走向 `深度 Q 学习`，它使用 `深度神经网络` 来近似这些值。只要相对重要性得以保留，这种值的近似就不会造成损害。深度 Q 学习的基本工作步骤是将初始状态输入神经网络，它返回所有可能动作的 Q 值作为输出。Q 学习和深度 Q 学习之间的区别可以如下图所示：

![`media.geeksforgeeks.org/wp-content/uploads/20190613102817/q-learning.png`](img/Image00118.jpg) ![`media.geeksforgeeks.org/wp-content/uploads/20190613104538/Deep-Q-Learning.png`](img/Image00119.jpg)

## 伪代码

初始化所有 `(s,a)` 对的 `Q_{0}(s,a)`
`s = 初始状态`
`k = 0`
`while(未达到收敛)`
{
    模拟动作 `a` 并到达状态 `s'`
    `if(s' 是终止状态)`
    {
        `target = R(s,a,s')`
    }
    `else`
    {
        `target = R(s,a,s') + \gamma max_{a'}Q_{k}(s',a')`
    }
    `\theta _{k+1} = \theta _{k}-\alpha \Delta _{\theta }E_{s'~P(s'|s,a)}[(Q_{\theta }(s,a)-target(s'))^{2}]|_{\theta = \theta _{k}}`
    `s = s'`
}





注意，在方程 `target = R(s,a,s') + ` 中，项 `![Description: \gamma max_{a'}Q_{k}(s',a') ](img/Image00121.jpg)` 是一个变量项。因此，在这个过程中，神经网络的目标是可变的，这不同于其他典型深度学习过程中目标是固定的情况。这个问题通过使用两个神经网络而非一个来解决。一个神经网络用于调整网络参数，另一个用于计算目标，它与第一个网络具有相同的架构，但参数是冻结的。在主网络进行 `x` 次迭代后，参数会被复制到目标网络。

![`media.geeksforgeeks.org/wp-content/uploads/20190613112505/target-network.png`](img/Image00123.jpg)

深度 Q 学习是一种强化学习算法，它使用深度神经网络来近似 Q 函数，该函数用于确定在给定状态下应采取的最优动作。Q 函数表示在特定状态下采取特定动作并遵循特定策略的预期累积奖励。在 Q 学习中，Q 函数随着智能体与环境的交互而迭代更新。深度 Q 学习应用于各种领域，如游戏、机器人和自动驾驶车辆。

深度 Q 学习是 Q 学习的一个变体，它使用深度神经网络来表示 Q 函数，而不是一个简单的值表。这使得算法能够处理具有大量状态和动作的环境，以及从图像或传感器数据等高维输入中学习。

实现深度 Q 学习的一个关键挑战是 Q 函数通常是非线性的，并且可能存在许多局部最小值。这可能使神经网络难以收敛到正确的 Q 函数。为了解决这个问题，已经提出了几种技术，例如经验回放和目标网络。

经验回放是一种技术，智能体将其部分经验（状态、动作、奖励、下一状态）存储在记忆缓冲区中，并从该缓冲区中采样以更新 Q 函数。这有助于去相关数据并使学习过程更加稳定。另一方面，目标网络用于稳定 Q 函数的更新。在这种技术中，使用一个单独的网络来计算目标 Q 值，然后用这些值来更新 Q 函数网络。

深度 Q 学习已被应用于广泛的问题，包括游戏、机器人和自动驾驶车辆。例如，它已被用于训练能够玩 Atari 和围棋等游戏的智能体，以及控制机器人执行抓取和导航等任务。

## 第 26 章：使用 Tensorflow 实现深度 Q 学习

**前提条件：** 深度 Q 学习 本文将演示如何在比之前演示的更大环境中进行强化学习。我们将使用 Tensorflow 实现深度 Q 学习技术。

**注意：** 以下演示需要图形渲染库。对于 Windows 操作系统，建议使用`PyOpenGl`，而对于 Ubuntu 操作系统，推荐使用`OpenGl`。

深度 Q 学习是一种强化学习算法，它使用深度神经网络来近似 Q 函数，该函数表示智能体在特定状态下采取特定动作的预期累积奖励。TensorFlow 是一个开源机器学习库，可用于实现深度 Q 学习。

以下是使用 TensorFlow 实现深度 Q 学习的一般步骤：

1.  **定义 Q 网络：** Q 网络是一个深度神经网络，它接收智能体的当前状态并输出每个可能动作的 Q 值。Q 网络可以使用 TensorFlow 的 Keras API 定义。
2.  **初始化 Q 网络的参数：** Q 网络的参数可以使用 TensorFlow 的变量初始化器进行初始化。
3.  **定义损失函数：** 损失函数用于更新 Q 网络的参数。损失函数通常定义为 Q 网络预测的 Q 值与目标 Q 值之间的均方误差。
4.  **定义优化器：** 优化器用于最小化损失函数并更新 Q 网络的参数。TensorFlow 提供了广泛的优化器，如 Adam、RMSprop 等。
5.  **收集经验：** 智能体与环境交互，并以 `(state, action, reward, next_state)` 的形式收集经验。

### 步骤 1：导入所需的库

```python
import numpy as np
import gym
from keras.models import Sequential
from keras.layers import Dense, Activation, Flatten
from keras.optimizers import Adam
from rl.agents.dqn import DQNAgent
from rl.policy import EpsGreedyQPolicy
from rl.memory import SequentialMemory
```

### 步骤 2：构建环境

**注意：** 将使用来自 OpenAI `gym`模块的预加载环境，该模块包含许多用于不同目的的环境。环境列表可以从他们的网站查看。这里将使用‘MountainCar-v0’环境。在这个环境中，一辆汽车（智能体）被困在两座山之间，必须驶上其中一座山的上坡。汽车的发动机不够强大，无法自行驶上，因此汽车必须积累动量才能上坡。

```python
# 构建环境
environment_name = 'MountainCar-v0'
env = gym.make(environment_name)
np.random.seed(0)
env.seed(0)

# 提取可能动作的数量
num_actions = env.action_space.n
```

### 步骤 3：构建学习智能体

学习智能体将使用深度神经网络构建，为此，我们将使用`Keras`模块的`Sequential`类。

```python
agent = Sequential()
agent.add(Flatten(input_shape =(1, ) + env.observation_space.shape))
agent.add(Dense(16))
agent.add(Activation('relu'))
agent.add(Dense(num_actions))
agent.add(Activation('linear'))
```

### 步骤 4：寻找最优策略

```python
# 构建模型以寻找最优策略
strategy = EpsGreedyQPolicy()
memory = SequentialMemory(limit = 10000, window_length = 1)
dqn = DQNAgent(model = agent, nb_actions = num_actions,
               memory = memory, nb_steps_warmup = 10,
               target_model_update = 1e-2, policy = strategy)
dqn.compile(Adam(lr = 1e-3), metrics =['mae'])

# 可视化训练过程
dqn.fit(env, nb_steps = 5000, visualize = True, verbose = 2)
```

智能体尝试不同的方法到达顶部，从而从每个情节中获取知识。

### 步骤 5：测试学习智能体

```python
# 测试学习智能体
dqn.test(env, nb_episodes = 5, visualize = True)
```

