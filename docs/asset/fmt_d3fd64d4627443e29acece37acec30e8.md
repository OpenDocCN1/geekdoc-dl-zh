
# 文本表示与自然语言处理

## 词频-逆文档频率（TF-IDF）

```
['advancements', 'are', 'complex', 'impactful', 'is', 'language',
'natural', 'processing', 'significant']
[[0.         0.         0.         0.52640543 0.4317071  0.33151387
  0.52640543 0.4317071  0.        ]
 [0.         0.         0.65458863 0.         0.5364795  0.41176563
  0.         0.5364795  0.        ]
 [0.4317071  0.4317071  0.         0.         0.         0.33151387
  0.52640543 0.4317071  0.52640543]]
```

词频-逆文档频率（`TF-IDF`）为在文档中常见但在其他文档中罕见的术语赋予高分，从而提供更具相关性的文本表示。它非常适合文档分类和信息检索等应用。

## 词嵌入

词嵌入在语义空间中提供单词的稠密向量表示，捕捉每个术语的上下文关系和含义。与词袋模型等稀疏表示相反，嵌入通过将句法和语义关系直接转换为向量运算，促进了类比求解和情感分类等任务。

### Word2Vec

`Word2Vec`由 Mikolov 等人开发，包括 Skip-Gram 和连续词袋模型。这些模型通过优化局部上下文窗口内的单词上下文来学习向量表示。

- Skip-Gram 根据输入单词预测上下文单词。
- 连续词袋模型根据周围的上下文单词预测输入单词。

使用 `gensim`，可以从给定的语料库开发 `Word2Vec`，以有效地训练词嵌入。

```
from gensim.models import Word2Vec 

sentences = [ 
    ["natural", "language", "processing", "is", "impactful"], 
    ["language", "processing", "is", "complex"], 
    ["natural", "language", "processing", "advancements", "are", "significant"] 
] 

model = Word2Vec(sentences, vector_size=100, window=5, min_count=1, sg=1) 
vector = model.wv['natural'] 
print(vector)
```

生成的向量可作为神经网络的有效输入，并支持使用向量算术进行相似性检测任务。这一特性对于语义相似性和语言翻译等应用至关重要。

### 全局词向量表示（GloVe）

全局词向量表示（`GloVe`）由 Pennington 等人开发，通过聚合全局的词-词共现统计来构建词嵌入。它也在语料库上进行训练以生成向量表示，反映大型数据集中固有的语义关联。

典型的全局词向量表示过程聚合共现矩阵，提高了跨词汇表算术运算的一致性，以推导词关系。预训练的全局词向量表示模型或使用类似方法进行的自定义训练可以集成到自然语言处理系统中。

```
import gensim.downloader as api 

glove_vectors = api.load("glove-wiki-gigaword-100") 
vector_new = glove_vectors.get_vector("natural") 
print(vector_new)
```

利用全局词向量表示嵌入有助于理解关系任务，使系统能够在超细粒度上深入审视语义方面——这是问答和命名实体识别等复杂任务的有力选择。

选择合适的文本表示技术取决于任务需求、计算限制以及期望的解释方面。基于计数的稀疏方法，如`BoW`和`TF-IDF`，为系统提供了简单性和易用性，但对于大规模词汇表，可能需要额外的降维技术，如潜在语义分析（`LSA`）。相反，像`Word2Vec`和`GloVe`这样的稠密嵌入将语义封装在紧凑的形式中，值得在需要深刻语言理解的动态智能系统中采用。

表示方法影响特征选择、维度、内存使用，并最终影响自然语言处理任务的性能。掌握这些表示方法并明智地结合它们，为自然语言处理从业者提供了精密的工具，能够将非结构化的语言输入转化为可操作的见解和优化的应用。通过这些基础性的见解，从情感分析到机器翻译等多样化的任务，在不断发展的计算语言学领域中能够展现出更高的准确性和更丰富的可解释性。

## 10.3 使用 Python 进行情感分析

情感分析，通常被称为意见挖掘，涉及对文本中表达的观点、情感、评价、评估、态度和情绪的计算研究。它在市场营销、政治、客户服务和社交媒体监控等多个领域发挥着至关重要的作用。其目标是确定给定文本的极性，识别所表达的情感是积极的、消极的还是中性的。

本节深入探讨在 Python 中执行情感分析的方法和技术，展示使用`NLTK`和`TextBlob`等库的实现示例。此外，它还探讨了利用算法来提高情感分类准确性的机器学习方法。

### 理解情感分析

情感分析主要涉及情感分类任务，该任务依赖于多种技术，如基于词典的方法、使用预构建情感语料库的机器学习模型，以及使用复杂神经架构的深度学习方法。这些技术的有效性通常取决于数据的质量以及适用于特定领域的所选特征。

### 基于词典的情感分析

基于词典的方法应用一个词典，其中每个词都有一个预定义的情感分数。这些词典通过聚合单个词的情感来帮助从文本中提取情感。尽管基于词典的方法直接且可解释，但它们可能会忽略上下文以及不同领域或面对上下文用法时的情感变化。

#### 使用 NLTK 进行情感分析

`NLTK`是 Python 中一个流行的自然语言处理库，它提供了工具来促进使用`VADER`（用于情感推理的效价感知词典）情感分析工具进行基于词典的情感分析。`VADER`特别擅长在社交媒体环境中表现出色。

```python
from nltk.sentiment import SentimentIntensityAnalyzer 

# Initialize the VADER sentiment analyzer 
sia = SentimentIntensityAnalyzer() 

# Example sentence 
sentence = "NLTK is a fantastic library for textual analysis with Python!" 

# Perform sentiment analysis 
sentiment_scores = sia.polarity_scores(sentence) 
print(sentiment_scores)
```

```
{'neg': 0.0, 'neu': 0.588, 'pos': 0.412, 'compound': 0.699}
```

`polarity_scores`函数返回一个包含四个分数的字典：负面、中性、正面，以及一个综合这些分数的复合分数，其校准范围从-1（负面情感）到+1（正面情感）。`VADER`对上下文方面和表情符号的理解为极性评估增添了深度。

#### 使用 TextBlob 进行情感分析

`TextBlob`是一个建立在`NLTK`和`Pattern`之上的高级自然语言处理库，为情感分析提供了流畅的实现体验。通过其简化的 API，它提供了情感极性和主观性测量的便利。

```python
from textblob import TextBlob 

# Sentence to analyze 
sentence = "TextBlob makes sentiment analysis easy to implement!" 

# Create a TextBlob object 
blob = TextBlob(sentence) 

# Perform sentiment analysis 
polarity = blob.sentiment.polarity 
subjectivity = blob.sentiment.subjectivity 
print(f"Polarity: {polarity}, Subjectivity: {subjectivity}")
```

```
Polarity: 0.45454545454545453, Subjectivity: 0.6545454545454545
```

在`TextBlob`中，极性表示所表达的情感，而主观性衡量文本中包含的个人观点或情感的程度。极性接近 1 表示积极情感，而接近-1 则表示消极情感。

### 基于机器学习的情感分析

机器学习方法利用标记数据集来训练分类器，然后用于情感预测。在有足够数据和有效特征作为输入的情况下，这些数据驱动模型在准确性上超越了基于词典的方法。

#### 数据准备与特征提取

第一个主要步骤涉及数据预处理和特征提取，将文本转换为学习算法可理解的格式。预处理中包含的常见做法包括分词、停用词移除和 n-gram 生成。之后，可以使用`TF-IDF`或嵌入等模型将文本表示为数值特征。

```python
from sklearn.feature_extraction.text import TfidfVectorizer 
from sklearn.model_selection import train_test_split 

# Dummy dataset with text and corresponding labels (1 for positive, 0 for negative) 
documents = [ 
    "I love this product! It’s absolutely wonderful.", 
    "This is a terrible experience. I am not happy.", 
    "Quite satisfactory work, though I’ve seen better.", 
    "Excellent results by the team, very impressed!", 
    "Disappointing service, not recommended." 
] 
labels = [1, 0, 1, 1, 0]  # 1 for positive sentiment, 0 for negative 

# Convert text data to TF-IDF features 
vectorizer = TfidfVectorizer() 
X = vectorizer.fit_transform(documents) 

# Split the dataset into training and testing sets 
X_train, X_test, y_train, y_test = train_test_split(X, labels, test_size=0.2, random_state=42)
```

一旦特征提取完成，准备好的数据集就可以用于训练机器学习模型。

#### 训练机器学习模型

几种机器学习算法可以有效地执行情感分类，包括朴素贝叶斯、支持向量机（`SVM`）和基于集成的方法，如随机森林。模型的选择取决于数据集大小、复杂性和期望的可解释性等因素。

```python
from sklearn.naive_bayes import MultinomialNB 
from sklearn.metrics import accuracy_score, classification_report 

# Train a Naive Bayes classifier on the training data 
clf = MultinomialNB() 
clf.fit(X_train, y_train) 

# Predict sentiment on the test data 
y_pred = clf.predict(X_test) 

# Evaluate model accuracy 
accuracy = accuracy_score(y_test, y_pred) 
report = classification_report(y_test, y_pred) 
print(f"Accuracy: {accuracy}") 
print(f"Classification Report:\n{report}")
```

```
Accuracy: 1.0
Classification Report:
              precision    recall  f1-score   support

           0       1.00      1.00      1.00         1
           1       1.00      1.00      1.00         1

    accuracy                           1.00         2
   macro avg       1.00      1.00      1.00         2
weighted avg       1.00      1.00      1.00         2
```

`MultinomialNB`分类器对于文本分类中像词频这样的离散计数数据特别有效，其评估基于精确率、召回率和 f1 分数等指标。

### 用于情感分析的深度学习

新兴方法论严重依赖神经网络来建模文本数据中的复杂关系。卷积神经网络（`CNN`）、循环神经网络（`RNN`）以及基于 Transformer 的架构利用更深层的结构来解读文本中的上下文细微差别。

## LSTM 网络

长短期记忆（`LSTM`）网络是`RNN`的一种变体，能够高效捕捉时间序列数据中的序列依赖性，因此特别适用于情感分析等任务。实现一个`LSTM`分类器涉及嵌入、序列输入准备和模型训练，以对情感进行分类。

```python
import numpy as np 
from keras.preprocessing.text import Tokenizer 
from keras.preprocessing.sequence import pad_sequences 
from keras.models import Sequential 
from keras.layers import Embedding, LSTM, Dense 

# Word tokenization 
tokenizer = Tokenizer(num_words=5000) 
tokenizer.fit_on_texts(documents) 
sequences = tokenizer.texts_to_sequences(documents) 

# Padding sequences for uniform input size 
X_sequence = pad_sequences(sequences, maxlen=100) 

# Construct the LSTM model 
model = Sequential() 
model.add(Embedding(input_dim=5000, output_dim=64, input_length=100)) 
model.add(LSTM(units=128)) 
model.add(Dense(1, activation='sigmoid')) 

model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy']) 

# Train the LSTM model 
model.fit(X_sequence, np.array(labels), epochs=5, batch_size=4)
```

`LSTM`网络得益于管理长期依赖性的门控机制，使其能够理解在文本序列中大范围内演变的情感表达。

情感分析应用已经彻底改变了行业理解和响应消费者洞察的方式，在实时营销情报和社交媒体监控等动态场景中生成了适应性。词典、机器学习和深度学习方法的融合——既独立工作又相互补充——赋予这些系统进化的能力，并以有意义的洞察力促进高预测准确性的实现。随着技术的进一步发展，多语言情感处理和跨领域情感泛化持续推动着情感分析如何被有效且有利地应用的边界。

## 10.4 命名实体识别（NER）

命名实体识别（`NER`）是自然语言处理（`NLP`）的一个关键组成部分，涉及在文本中定位和分类命名实体到预定义类别，如人物、组织、地点、日期等。它有助于提取有意义的信息，并在跨不同数据源的信息检索、问答和知识表示中发挥关键作用。

本节全面审视`NER`，探讨基于规则和机器学习的方法、深度学习进展，以及使用`NLTK`和`SpaCy`等 Python 库的实现示例。

### 理解命名实体识别

`NER`通过识别指定现实世界对象的词序列来工作。这个概念涵盖识别（检测实体边界）和分类（分配实体类型）。它通过结构化非结构化数据来增强文本分析，使系统能够高效地解读叙述并生成可操作的洞察。

`NER`系统通常涉及两个主要过程：

- 实体检测：在文本中定位实体的起始和结束位置。
- 实体分类：将预定义类别（例如，人物、日期、组织）分配给检测到的实体。

由于这些任务强调准确的边界和类别预测，因此通常使用精确率、召回率和 F1 分数进行评估。

### 基于规则和统计的方法

传统的`NER`系统依赖于使用手工规则或统计模型的基于规则的方法论。这些系统采用词汇和句法特征，通常包含预定义的词典或地名索引以及正则表达式。

#### 基于规则的方法

基于规则的方法应用语言模式来识别实体，通常由理解特定模式和指示实体边界的线索的领域专家设计。
