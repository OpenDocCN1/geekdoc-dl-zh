
我们知道文本是非结构化的，而**机器学习**（`ML`）算法需要结构化的、固定长度的输入数据。借助`BoW`技术，我们可以轻松地将原始数据（可变长度的文本）转换为固定长度的向量。

我们也知道`ML`算法更适合处理数值数据而非文本数据。借助`BoW`技术，我们可以轻松地将文本数据转换为等效的数值向量。

**示例：**

以下是一个示例，用于理解`BoW`技术如何将文本转换为向量：

* **句子 1**：`Bag-of-Words model is a very useful NLP technique.`
* **句子 2**：`Bag-of-Words model is used to extract the features from the text.`

根据上述句子，我们有以下 16 个不同的单词：

* `bag`
* `of`
* `words`
* `model`
* `is`
* `very`
* `useful`
* `NLP`
* `technique`
* `used`
* `to`
* `extract`
* `the`
* `features`
* `from`
* `text`

我们看到词汇表有 16 个不同的单词。我们可以使用 16 的固定长度表示，向量中的一个位置用于对每个单词进行评分。评分方法非常简单，每个单词出现则用 1，否则用 0。

下表将表示句子 1 的评分：

| **单词** | **频率** |
| --- | --- |
| `Bag` | 1 |
| `Of` | 1 |
| `Words` | 1 |
| `Model` | 1 |
| `Is` | 1 |
| `Very` | 1 |
| `Useful` | 1 |
| `NLP` | 1 |
| `Technique` | 1 |
| `Used` | 0 |
| `To` | 0 |
| `Extract` | 0 |
| `the` | 0 |
| `Features` | 0 |
| `from` | 0 |
| `Text` | 0 |

**表 62：** 句子 1 的评分

我们可以将上述频率写成向量形式，如下所示：

**句子 1 -** `[1,1,1,1,1,1,1,1,1,0,0,0,0,0,0,0]`

`Tokenized text with stop words:`

`['Hey', ',', 'this', 'is', 'pretty', 'cool', '.', 'We', 'will', 'do', 'more', 'such', 'cool', 'things', '.']`

`Tokenized text without stop words:`

`['Hey', ',', 'pretty', 'cool', '.', 'We', 'cool', 'things', '.']`

## 理解向量化和 Transformer

向量化是一种将词汇表中的单词或短语映射到其对应实数向量的方法。这些实数向量进一步用于查找单词相似性和单词发现。简单来说，将单词转换为数字的过程称为向量化。

### 向量化技术

以下是一些有用的向量化技术：

- **计数向量化**：这是执行文本向量化最简单的技术之一。在这种技术中，会创建一个文档-词项矩阵，这是一组指示特定单词是否出现在文档中的哑变量。文档-词项矩阵中的每个单元格表示单词在特定文档中的频率（称为词频），而列代表语料库中的每个单词。让我们通过一个例子来理解：

    **示例**

    要实现这个示例，我们将使用 Scikit-learn Python 库的`CountVectorizer`包。该包位于`sklearn.feature_extraction.text`下。

    ```
    from sklearn.feature_extraction.text import CountVectorizer

    Data_corpus = [
    'This book is on Artificial Intelligence.',
    'This book implements programs in Python.',
    'And Python is one of the best programming language.',
    'Is this the first book?',
    ]

    Count_vectorizer = CountVectorizer()
    M = Count_vectorizer.fit_transform(Data_corpus)
    print(Count_vectorizer.get_feature_names())
    print(M.toarray())
    ```

    `['and', 'artificial', 'best', 'book', 'first', 'implements', 'in', 'intelligence', 'is', 'language', 'of', 'on', 'one', 'programming', 'programs', 'python', 'the', 'this']`

    `[[0 1 0 1 0 0 0 1 1 0 0 1 0 0 0 0 0 1]`

    `[0 0 0 1 0 1 1 0 0 0 0 0 0 0 0 1 0 1]`

*“Transformer 是第一个完全依赖自注意力机制来计算输入和输出表示的转导模型，而不使用序列对齐的 RNN 或卷积。”*

这里的转导（`transduction`）指的是将输入序列转换为输出序列；因此，我们可以说 Transformer 的基本概念是使用自注意力和递归来处理输入与输出之间的依赖关系。

让我们理解自注意力的含义。根据前面提到的论文：

*“自注意力，有时也称为内部注意力，是一种将单个序列的不同位置关联起来以计算该序列表示的注意力机制。”*

**图 6.9：** 理解自注意力

查看 *图 6.9*，试着弄清楚 *it* 这个词指的是什么？它是指 *coffee* 还是 *Raghav*？这对人类来说很简单，但对算法来说却不容易回答。当 NLP 模型处理单词 *it* 时，自注意力试图将其与 *coffee* 关联起来。

简单来说，为了更好地理解序列中的特定单词，自注意力允许 NLP 模型检查输入序列中的其他单词。

在下一节中，我们将使用 Scikit-learn Python 库的`TfidfTransformer`包来进行示例。该包将计数矩阵转换为归一化的`Term Frequency`（`TF`）或`Term Frequency`–`InverseOccurrence Frequency`（`TF`–`IDF`）表示。

### 一些示例

在本节中，我们将使用 Python 编程语言解决两个简单但有用的 NLP 示例，即 *预测类别* 和 *性别判断*。

### 预测类别

每个词都很重要，但对文档进行分类同样重要。对文档进行分类意味着确定一个词属于哪一类文本。例如，我们想要预测给定的句子属于哪个类别，如电子邮件、体育、商业等。对于下面的示例，我们将使用 Scikit-learn Python 库中的 20 个新闻组数据集：

```
#导入所需的包
from sklearn.datasets import fetch_20newsgroups
from sklearn.naive_bayes import MultinomialNB
from sklearn.feature_extraction.text import TfidfTransformer
from sklearn.feature_extraction.text import CountVectorizer

#定义五个不同的类别映射
c_map = {'talk.religion.misc': 'Religion', 'rec.autos': 'Autos','rec.sport.hockey':'Hockey','sci.electronics':'Electronics', 'sci.space': 'Space'}

#创建训练集
t_data = fetch_20newsgroups(subset='train',
categories=c_map.keys(), shuffle=True, random_state=5)

#构建计数向量提取器并提取词项计数
v_count = CountVectorizer()
train_tc = v_count.fit_transform(t_data.data)
print("\nDimensions of training data:", train_tc.shape)

#创建 tf-idf 转换器
tfidf = TfidfTransformer()
train_tfidf = tfidf.fit_transform(train_tc)

#定义测试数据
input_data = [
'Columbia is the name of a space shuttle',
'Hindu, isai, Sikh, Muslim all are religions',
'We should drive safely',
'Puck is a round disk made of hard rubber',
'Television, Microwave, Mixer Grinder, Refrigerator, all uses electricity']

#多项式朴素贝叶斯分类器训练
classifier = MultinomialNB().fit(train_tfidf, t_data.target)

#使用计数向量提取器转换输入数据
input_tc = v_count.transform(input_data)

#使用 tf-idf 转换器转换向量化数据
input_tfidf = tfidf.transform(input_tc)

#预测输出类别
predictions = classifier.predict(input_tfidf)
for sent, category in zip(input_data, predictions):
    print('\nThe Input Data is:', sent,'\n Category:', c_map[t_data.target_names[category]])
```

在上述程序中，首先，我们获取`Sklearn 20newsgroup`数据集和其他有用的包。由于我们要预测类别，因此需要定义不同的类别。我们为该程序定义了五个类别。之后，我们从数据集中创建训练集。

完成训练集后，我们需要提取词项计数，为此，我们使用`Sklearn CountVectorizer()`包构建计数向量提取器。现在我们需要定义转换器，我们使用的是 Sklearn`TF`–`IDF`转换器。除了训练集，分类器还需要测试数据。因此，接下来，我们将定义测试数据集。

现在我们需要拟合模型，这里对于此任务，我们使用多项式朴素贝叶斯分类器。接下来，我们需要使用计数向量提取器对输入数据进行向量化。之后，我们需要将这些向量化数据传递给`TF`–`IDF`转换器进行转换。最后，我们将使用`predict()`函数来预测输出类别。

**输出：**

以下是前述 Python 脚本的输出：

**图 6.10：** 预测的输出类别

### 性别判断

这个示例旨在训练一个分类器，通过提供男性和女性的名字来预测性别。首先，分类器将决定输入的哪些特征是有效的。其次，分类器将决定如何对这些特征进行编码。我们需要创建一个特征提取函数，该函数将构建一个包含给定名字（男性或女性）相关信息的字典。

```
#导入所需的包
import random
from nltk.corpus import names
from nltk import NaiveBayesClassifier
from nltk.classify import accuracy

#定义计算特征的函数
def features(name):
    name = name.lower()
    return {
        'last_char': name[-1],
        'last_two': name[-2:],
        'last_three': name[-3:],
        'first': name[0],
        'first2': name[:2]
    }

names_M = [(name, 'male') for name in names.words(r"C:/Users/Leekha/Desktop/malenames.txt")]
names_F = [(name, 'female') for name in names.words(r"C:/Users/Leekha/Desktop/femalenames.txt")]
names_labels = names_M + names_F
random.shuffle(names_labels)

## 将数据集拆分为训练集和测试集
train_set, test_set = names_labels[500:], names_labels[:500]

## 训练朴素贝叶斯分类器
classifier = NaiveBayesClassifier.train(train_set)
male_gender = classifier.classify(features('Aarav'))
female_gender = classifier.classify(features('Shilpi'))
print("Aarav is a {}.".format(male_gender))
print("Shilpi is a {}.".format(female_gender))

#获取准确率
print(accuracy(classifier, test_set))

#打印前 15 个特征集
classifier.show_most_informative_features(15)
```

**输出：**

**图 6.11：** 预测的性别

## 结论

在本章中，我们学习了自然语言处理（NLP）的基本概念，并在 Python 编程语言中实现了一些示例。我们了解到，NLP 是人工智能的一个领域，致力于使机器能够理解和处理我们交流所使用的语言，即我们的自然语言。我们还了解了 NLP 的工作原理。我们理解了 NLP 的四个阶段，即形态分析、句法分析、语义分析和语用分析。

从 Python 编程语言的实现角度来看，我们讨论了一个极其有用的包——NLTK。你还学习了在各种操作系统上安装此包及其语料库/数据集的命令。我们还讨论了一些重要的概念，如分词、词干提取和词形还原。我们还使用 Python 的 NLTK 包实现了它们。

我们还了解了一个名为分块（`chunking`）的重要 NLP 流程，它用于分析句子结构，以识别名词组、动词组、动词等成分。我们还借助示例讨论了短语结构，并使用 Python 编程语言实现了它。

词袋（`BoW`）模型是 NLP 中一个重要且最常用的模型，本文也对其进行了讨论。它用于从文本中提取特征，以便为机器学习算法提供结构化且固定长度的输入数据。我们还使用 Python 的 Scikit-learn 库实现了`BoW`模型的示例。

你可以使用 NLP 解决各种问题并构建各种应用。通过两个有用的实现示例，即`预测类别`和`性别识别`，我们学习了如何解决该领域的问题。

在下一章中，你将学习语音识别的基本概念，以及它在 Python 编程语言中的实现。

## 习题

1. 什么是自然语言处理（NLP）？它是如何工作的？
2. 解释 NLP 的各个阶段。
3. 什么是分词？如何使用 NLTK 包实现它？
4. 什么是词干提取？解释 NLTK 包提供的各种词干提取算法，并举例说明。
5. 什么是词形还原？解释词干提取和词形还原之间的区别。
6. 定义分块。我们如何在 Python 中实现它？
7. 什么是词袋（`BoW`）模型？借助示例解释其重要性。
8. NLP 中的停用词是什么？如何使用 NLTK Python 包去除它们？
9. 什么是向量化？解释各种向量化技术并举例说明。
10. 解释 NLP 中 Transformer 的概念。

---

**1** **[`arxiv.org/abs/1706.03762`](https://arxiv.org/abs/1706.03762)**

# 第 7 章

## 使用 Python 实现语音识别

### 引言

除了我们的自然语言之外，还有什么在人类之间的交互中扮演着重要角色？是语音，不是吗？因此，我们自然会期望与机器有语音交互界面。在过去四十年里，为了缓解人类与机器之间的沟通障碍，语音技术应运而生。但在过去 6 到 7 年里，我相信每个人都毫无疑问地注意到了质量的飞跃式提升，这体现在各种支持语音的个人助手上，如亚马逊的 Alexa、苹果的 Siri、谷歌助手或微软的 Cortana，以及声控电器和我们周围其他类似技术。同样，很快，超过一半的网页搜索将通过语音完成。

在本章中，我们将学习语音识别，这是一项从第一个实验室模型到当今市场上可买到的商业产品都取得了惊人成就的技术。你还将了解如何使用 Python 编程语言构建语音识别器。我们还将讨论在开发语音识别系统时可能遇到的困难。

### 结构

本章结构如下：

* 语音识别基础
  * 语音识别系统的工作原理
* 构建语音识别器
  * 开发语音识别系统时的困难
  * 音频信号的可视化
  * 音频信号的特征描述
  * 单调音频信号生成
  * 从语音中提取特征
  * 识别口语单词

### 目标

本章的主要目标是让你了解如何使用 Python 编程语言开发语音识别系统。但在此之前，你必须了解语音识别系统的基础知识和工作原理。本章也将实现这一目标。最后但同样重要的是，本章还将让你了解在开发自动语音识别（ASR）系统时可能遇到的困难。

### 语音识别基础
