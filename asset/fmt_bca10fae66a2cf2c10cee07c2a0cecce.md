
# LSA主题模型示例

```python
import numpy as np
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.decomposition import TruncatedSVD

# 示例文本语料库
corpus = [
    "Data science is an interdisciplinary field.",
    "Machine learning is a subset of data science.",
    "Artificial intelligence is a broader concept than machine learning.",
    "Deep learning is a subset of machine learning."
]

# 创建TF-IDF向量化器
vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(corpus)

# 使用TruncatedSVD应用LSA
lsa = TruncatedSVD(n_components=2, random_state=42)
X_reduced = lsa.fit_transform(X)

# 打印术语及其对应的成分
terms = vectorizer.get_feature_names_out()
for i, comp in enumerate(lsa.components_):
    terms_comp = zip(terms, comp)
    sorted_terms = sorted(terms_comp, key=lambda x: x[1], reverse=True)[:5]
    print(f"Topic {i}:")
    for term, weight in sorted_terms:
        print(f" - {term}: {weight:.4f}")
```

输出结果：

```
Topic 0:
 - machine: 0.5126
 - learning: 0.5126
 - is: 0.3561
 - of: 0.2715
 - science: 0.2121
Topic 1:
 - data: 0.5462
 - science: 0.5462
 - interdisciplinary: 0.3583
 - field: 0.3583
 - is: -0.0000
```

# LDA主题模型示例

```python
import gensim
from gensim import corpora
from gensim.models import LdaModel
from pprint import pprint

# 示例文本语料库
corpus = [
    "Natural language processing enables computers to understand human language.",
    "Computer vision allows machines to interpret and make decisions based on visual data.",
    "Robotics combines engineering and computer science to create intelligent machines.",
    "Quantum computing leverages quantum mechanics to perform complex calculations."
]

# 对文本进行分词并移除停用词
texts = [[word for word in document.lower().split()] for document in corpus]

# 创建文档的字典表示
dictionary = corpora.Dictionary(texts)

# 将字典转换为语料库的词袋表示
corpus_bow = [dictionary.doc2bow(text) for text in texts]

# 训练LDA模型
lda_model = LdaModel(corpus=corpus_bow, id2word=dictionary, num_topics=2, random_state=42, passes=10)

# 打印主题
print("Topics:")
pprint(lda_model.print_topics(num_topics=2, num_words=5))
```

输出结果：

```
Topics:
[(0,
  '0.067*"language" + 0.067*"natural" + 0.067*"processing" + 0.067*"enables" + 0.067*"computers"'),
 (1,
  '0.070*"machines" + 0.070*"computer" + 0.070*"science" + 0.070*"engineering" + 0.070*"combines"')]
```

# HDP主题模型示例

```python
import gensim
from gensim import corpora
from gensim.models import HdpModel
from pprint import pprint

# 示例文本语料库
corpus = [
    "Climate change impacts global weather patterns.",
    "Renewable energy sources reduce carbon emissions.",
    "Biodiversity is essential for ecosystem balance.",
    "Conservation efforts protect endangered species."
]

# 对文本进行分词并移除停用词
texts = [[word for word in document.lower().split()] for document in corpus]

# 创建文档的字典表示
dictionary = corpora.Dictionary(texts)

# 将字典转换为语料库的词袋表示
corpus_bow = [dictionary.doc2bow(text) for text in texts]

# 训练HDP模型
hdp_model = HdpModel(corpus=corpus_bow, id2word=dictionary)

# 打印主题
print("Topics:")
pprint(hdp_model.print_topics(num_topics=2, num_words=5))
```

输出结果：

```
Topics:
[(0,
  '0.120*species + 0.120*protect + 0.120*efforts + 0.120*endangered + 0.120*conservation'),
 (1,
  '0.107*emissions + 0.107*carbon + 0.107*reduce + 0.107*sources + 0.107*energy')]
```

# 模型一致性评估与新文档预测

```python
from gensim.models.coherencemodel import CoherenceModel

# 计算一致性分数
coherence_model_lda = CoherenceModel(model=lda_model, texts=texts, dictionary=dictionary, coherence='c_v')
coherence_lda = coherence_model_lda.get_coherence()
print(f"Coherence Score: {coherence_lda}")
```

输出结果：

```
Coherence Score: 0.4705210160925866
```

```python
# 新文档
new_doc = "Renewable energy is crucial for combating climate change."
new_doc_bow = dictionary.doc2bow(new_doc.lower().split())

# 为新文档分配主题
print("Topic Distribution for the new document:")
pprint(hdp_model[new_doc_bow])
```

输出结果：

```
Topic Distribution for the new document:
[(0, 0.6891036362224583), (1, 0.31089636377754165)]
```

# NLTK文本摘要

```python
pip install nltk
```

```python
import nltk
from nltk.tokenize import sent_tokenize, word_tokenize
from nltk.corpus import stopwords
from nltk.probability import FreqDist
from nltk.cluster.util import cosine_distance
import numpy as np
import networkx as nx

nltk.download('punkt')
nltk.download('stopwords')

# 示例文本
text = """Natural language processing (NLP) is a subfield of linguistics, computer science, and artificial intelligence concerned with the interactions between computers and human language, in particular how to program computers to process and analyze large amounts of natural language data. Challenges in natural language processing frequently involve speech recognition, natural language understanding, and natural language generation."""

# 预处理文本
```

```python
import nltk
from nltk.tokenize import sent_tokenize, word_tokenize
from nltk.corpus import stopwords
from nltk.probability import FreqDist
from nltk.cluster.util import cosine_distance
import numpy as np
import networkx as nx

nltk.download('punkt')
nltk.download('stopwords')

# 示例文本
text = """自然语言处理（NLP）是语言学、计算机科学和人工智能的一个子领域，专注于计算机与人类语言之间的交互，特别是如何编程计算机来处理和分析大量的自然语言数据。自然语言处理中的挑战通常涉及语音识别、自然语言理解和自然语言生成。"""

# 文本预处理
sentences = sent_tokenize(text)
stop_words = set(stopwords.words('english'))

def preprocess_sentence(sentence):
    words = word_tokenize(sentence.lower())
    words = [word for word in words if word.isalnum() and word not in stop_words]
    return words

# 基于词频的句子评分
def score_sentences(sentences):
    sentence_scores = []
    word_frequencies = FreqDist([word for sentence in sentences for word in preprocess_sentence(sentence)])

    for sentence in sentences:
        words = preprocess_sentence(sentence)
        sentence_score = sum(word_frequencies[word] for word in words)
        sentence_scores.append((sentence, sentence_score))

    return sentence_scores

# 选择排名靠前的句子
def select_sentences(sentence_scores, num_sentences=2):
    sentence_scores.sort(key=lambda x: x[1], reverse=True)
    selected_sentences = [sentence[0] for sentence in sentence_scores[:num_sentences]]
    return selected_sentences

# 生成摘要
sentence_scores = score_sentences(sentences)
summary_sentences = select_sentences(sentence_scores)
summary = ' '.join(summary_sentences)

print("摘要:")
print(summary)

# 构建句子相似度矩阵
def build_similarity_matrix(sentences):
    similarity_matrix = np.zeros((len(sentences), len(sentences)))

    for i, sentence1 in enumerate(sentences):
        for j, sentence2 in enumerate(sentences):
            if i != j:
                words1 = preprocess_sentence(sentence1)
                words2 = preprocess_sentence(sentence2)
                similarity_matrix[i][j] = 1 - cosine_distance(words1, words2)

    return similarity_matrix

# 应用TextRank算法
def textrank(sentences, num_sentences=2):
    similarity_matrix = build_similarity_matrix(sentences)
    similarity_graph = nx.from_numpy_array(similarity_matrix)
    scores = nx.pagerank(similarity_graph)

    ranked_sentences = sorted(((scores[i], sentence) for i, sentence in enumerate(sentences)), reverse=True)
    selected_sentences = [sentence for score, sentence in ranked_sentences[:num_sentences]]

    return selected_sentences

# 生成摘要
summary_sentences = textrank(sentences)
summary = ' '.join(summary_sentences)

print("摘要:")
print(summary)

摘要:
自然语言处理中的挑战通常涉及语音识别、自然语言理解和自然语言生成。
自然语言处理（NLP）是语言学、计算机科学和人工智能的一个子领域，专注于计算机与人类语言之间的交互，特别是如何编程计算机来处理和分析大量的自然语言数据。
```

# 示例文档

```python
documents = [
    "The cat sat on the mat",
    "The dog chased the ball",
    "The bird flew in the sky"
]
```

# 创建一个词项-文档矩阵（独热编码）

```python
from sklearn.feature_extraction.text import CountVectorizer

vectorizer = CountVectorizer()
term_document_matrix = vectorizer.fit_transform(documents)
```

# 执行奇异值分解（SVD）

```python
from sklearn.decomposition import TruncatedSVD

svd = TruncatedSVD(n_components=2)  # 将维度降至2以进行可视化
lsa_matrix = svd.fit_transform(term_document_matrix)
```

# 降维后的词项和文档表示（主题）

```python
terms = vectorizer.get_feature_names_out()
lsa_topics = svd.components_
```

# 打印结果（示例）
