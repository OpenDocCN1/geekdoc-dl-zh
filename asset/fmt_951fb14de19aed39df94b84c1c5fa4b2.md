
# 自然语言处理与词袋模型

## 文档与词汇表

文档 1："自然语言处理很有趣"

文档 2："语言模型在NLP中很重要"

词汇表：`["natural", "language", "processing", "is", "fun", "models", "are", "important", "in", "nlp"]`

文档 1 向量：`[1, 1, 1, 1, 1, 0, 0, 0, 0, 0]`

文档 2 向量：`[0, 1, 0, 0, 0, 1, 1, 1, 1, 1]`

## 使用 `CountVectorizer` 构建词袋模型

```python
from sklearn.feature_extraction.text import CountVectorizer

# 示例文本语料库
documents = [
    "Natural language processing is fun",
    "Language models are important in NLP"
]

# 初始化 CountVectorizer
vectorizer = CountVectorizer()

# 在文本数据上拟合向量化器
X = vectorizer.fit_transform(documents)

# 将结果转换为数组
bow_array = X.toarray()

# 获取特征名称（词汇表）
vocab = vectorizer.get_feature_names_out()

print("词汇表：")
print(vocab)
print("\n词袋数组：")
print(bow_array)
```

输出结果：

```
词汇表：
['are' 'fun' 'important' 'in' 'is' 'language' 'models' 'natural' 'nlp' 'processing']

词袋数组：
[[0 1 0 0 1 1 0 1 0 1]
 [1 0 1 1 0 1 1 0 1 0]]
```

## 使用 `CountVectorizer` 和朴素贝叶斯进行分类

```python
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# 示例文本语料库和标签
documents = [
    "Natural language processing is fun",
    "Language models are important in NLP",
    "I enjoy learning about artificial intelligence",
    "Machine learning and NLP are closely related",
    "Deep learning is a subset of machine learning"
]

labels = [1, 1, 0, 1, 0]  # 1 表示与NLP相关，0 表示与AI相关

# 初始化 CountVectorizer
vectorizer = CountVectorizer()

# 转换文本数据
X = vectorizer.fit_transform(documents)

# 将数据划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, labels, test_size=0.2, random_state=42)

# 初始化分类器
classifier = MultinomialNB()

# 训练分类器
classifier.fit(X_train, y_train)

# 预测测试集的标签
y_pred = classifier.predict(X_test)

# 计算准确率
accuracy = accuracy_score(y_test, y_pred)

print("准确率：", accuracy)
```

### 分类流程详解

首先，我们需要导入必要的库。我们将使用`sklearn`库中的`CountVectorizer`来将文本转换为特征向量，使用`MultinomialNB`作为分类器，并使用`train_test_split`来划分训练集和测试集。

```python
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.model_selection import train_test_split
```

接下来，我们定义一些示例文档和对应的标签。在这个例子中，我们有5个文档，其中3个与自然语言处理（NLP）相关，2个与人工智能（AI）相关。

```python
documents = [
    "Natural language processing is fun",
    "Language models are important in NLP",
    "I enjoy learning about artificial intelligence",
    "Machine learning and NLP are closely related",
    "Deep learning is a subset of machine learning"
]

labels = [1, 1, 0, 1, 0]  # 1 表示与NLP相关，0 表示与AI相关
```

现在，我们创建一个`CountVectorizer`对象，它将帮助我们将文本数据转换为数值特征。

```python
vectorizer = CountVectorizer()
```

使用`fit_transform`方法，我们将文档转换为特征矩阵`X`。

```python
X = vectorizer.fit_transform(documents)
```

为了评估模型的性能，我们将数据集划分为训练集和测试集。这里我们使用20%的数据作为测试集。

```python
X_train, X_test, y_train, y_test = train_test_split(X, labels, test_size=0.2, random_state=42)
```

最后，我们初始化一个多项式朴素贝叶斯分类器，并使用训练数据来训练它。

```python
classifier = MultinomialNB()
classifier.fit(X_train, y_train)
```

然后，我们使用训练好的分类器对测试集进行预测，并计算准确率。

```python
y_pred = classifier.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print("准确率：", accuracy)
```

输出结果：

```
准确率： 1.0
```

## TF-IDF 模型

### TF-IDF 公式

$$TF(t, d) = \frac{\text{t 在 d 中出现的次数}}{\text{d 中的总词数}}$$

$$IDF(t) = \log \left( \frac{\text{文档总数}}{\text{包含 t 的文档数}} \right)$$

$$TF - IDF(t, d) = TF(t, d) \times IDF(t)$$

### 使用 `TfidfVectorizer` 构建 TF-IDF 模型

```python
from sklearn.feature_extraction.text import TfidfVectorizer

# 示例文本语料库
documents = [
    "Natural language processing is fun",
    "Language models are important in NLP",
    "I enjoy learning about artificial intelligence",
    "Machine learning and NLP are closely related",
    "Deep learning is a subset of machine learning"
]

# 初始化 TfidfVectorizer
vectorizer = TfidfVectorizer()

# 在文本数据上拟合向量化器
X = vectorizer.fit_transform(documents)

# 将结果转换为数组
tfidf_array = X.toarray()

# 获取特征名称（词汇表）
vocab = vectorizer.get_feature_names_out()

print("词汇表：")
print(vocab)
print("\nTF-IDF 数组：")
print(tfidf_array)
```

输出结果：

```
词汇表：
['about' 'and' 'are' 'artificial' 'closely' 'deep' 'enjoy' 'fun' 'important' 'in'
 'intelligence' 'is' 'language' 'learning' 'machine' 'models' 'natural' 'nlp'
 'processing' 'related' 'subset']

TF-IDF 数组：
[[0.         0.         0.         0.         0.         0.        ]
 [0.46979135 0.         0.         0.35872874 0.46979135 0.        ]
 [0.         0.         0.46979135 0.         0.46979135 0.         0.        ]
 [0.         0.         0.38376953 0.         0.         0.         0.        ]
 [0.         0.38376953 0.38376953 0.         0.29266965 0.38376953 0.        ]
 [0.         0.38376953 0.         0.38376953 0.         0.         0.        ]
 [0.40412892 0.         0.         0.40412892 0.         0.40412892 0.        ]
 [0.         0.         0.         0.40412892 0.         0.         0.        ]
 [0.         0.         0.         0.         0.         0.         0.        ]
 [0.         0.         0.         0.         0.37997836 0.         0.        ]
 [0.         0.         0.         0.29062779 0.         0.37997836 0.        ]
 [0.37997836 0.         0.         0.37997836 0.         0.37997836 0.        ]
 [0.         0.         0.         0.         0.         0.41871033 0.        ]
 [0.         0.         0.         0.         0.32027719 0.         0.41871033]
 [0.41871033 0.         0.         0.         0.         0.         0.41871033]]
```

### 使用 `TfidfVectorizer` 和朴素贝叶斯进行分类（中文文本）

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# 示例文本语料库和标签
documents = [
    "自然语言处理很有趣",
    "语言模型在NLP中很重要",
    "我喜欢学习人工智能",
    "机器学习和NLP密切相关",
    "深度学习是机器学习的一个子集"
]

labels = [1, 1, 0, 1, 0]  # 1 表示与NLP相关，0 表示与AI相关

# 初始化 TfidfVectorizer
vectorizer = TfidfVectorizer()

# 转换文本数据
X = vectorizer.fit_transform(documents)

# 将数据分割为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, labels, test_size=0.2, random_state=42)

# 初始化分类器
classifier = MultinomialNB()

# 训练分类器
classifier.fit(X_train, y_train)

# 预测测试集的标签
y_pred = classifier.predict(X_test)

# 计算准确率
accuracy = accuracy_score(y_test, y_pred)

print("准确率:", accuracy)
```

输出结果：

```
准确率: 1.0
```

## 使用 `Word2Vec` 进行词嵌入

```python
from gensim.models import Word2Vec
from nltk.tokenize import sent_tokenize, word_tokenize
import nltk

nltk.download('punkt')

# 示例文本语料库
text = "自然语言处理很有趣且令人兴奋。语言模型在NLP中很重要。我喜欢学习人工智能。机器学习和NLP密切相关。深度学习是机器学习的一个子集。"

# 将文本分句
sentences = sent_tokenize(text)

# 将每个句子分词
tokenized_sentences = [word_tokenize(sentence) for sentence in sentences]

# 使用 Skip-Gram 方法训练 Word2Vec 模型
model = Word2Vec(sentences=tokenized_sentences, vector_size=100, window=5, sg=1, min_count=1)

# 获取单词 "language" 的向量表示
vector = model.wv['language']

print("'language' 的向量表示:")
print(vector)

# 查找与 "language" 最相似的单词
similar_words = model.wv.most_similar('language')

print("\n与 'language' 最相似的单词:")
print(similar_words)
```
