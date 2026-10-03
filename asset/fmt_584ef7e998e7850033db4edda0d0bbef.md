
8. Hochreiter, S. and Schmidhuber, J., Long short-term memory. *Neural Comput.*, 9, 8, 1735–1780, 1997.

9. Hinton, G.E. and Osindero, S., A fast learning algorithm for deep belief nets. *Neural Comput.*, 18, 7, 1527–54, 2006.

10. Singh, P. and Manure, A., *Learn TensorFlow 2.0: Implement machine learning and deep learning models with Python*, Apress Publisher, New York, United States, 2019.

11. Rungta, K., *TensorFlow in 1 day: Make your own neural network*, Amazon Digital Services LLC - KDP Print US, 2018.

# 7 开发聊天机器人的面部检测与识别

本章展示了人工智能的重要性及其在人机交互中的关键作用，无论是通过文本还是语音形式。这意味着程序能够与人类交流，并允许他们像正常人一样进行对话。这些系统[[1]](#c07.xhtml_ref1)广泛应用于企业对消费者（B2C）和企业对企业（B2B）环境中，以处理简单任务。同时，本章还使用 Python 程序描述了设计聊天机器人、使用 API 开发及其应用的步骤。这类系统被称为聊天机器人，它们是自动执行用户任务的工具。

## 7.1 为什么需要聊天机器人？

聊天机器人[[2]](#c07.xhtml_ref2)将捕捉用户的意图并与他们进行对话。意图无非是理解用户寻求的信息。大多数机构或组织使用聊天机器人来提高服务和销售效率，从而节省成本。例如：当用户使用食物名称（如附近的比尔亚尼饭）搜索附近的餐厅时，聊天机器人会理解其意图，并将餐厅名称列表作为响应发送。

## 7.2 聊天机器人的设计与功能

设计聊天机器人[[3]](#c07.xhtml_ref3)每次遵循相同的步骤，但每个输出的处理方法不同。创建一个好的聊天机器人需要考虑以下几点。

- 必须确定聊天机器人的目的。
- 决定使用基于规则的平台还是自然语言处理（NLP）平台。
- 应规划平台的局限性。
- 设计聊天机器人的个性和语气非常重要。
- 应检查聊天机器人是否像人类一样发短信。
- 必须设计处理用户通信流程和通过集成视觉元素来处理延迟的方法。
- 应教育用户如何与聊天机器人打交道，并决定处理用户的方法。
- 应设计从机器人到人工转换的通信策略。

设计聊天机器人时必须记住这些要点。

## 7.3 构建聊天机器人的步骤

聊天机器人被广泛用于与用户沟通[[4]](#c07.xhtml_ref4)。最初，来自用户的输入消息使用以下步骤进行处理。

1. **分词** – 这无非是将句子分割成单个单词（标记）。下面展示了使用 Python 进行分词的步骤，其中标记存储在列表中。

```python
from nltk.tokenize import TreebankWordTokenizer
from nltk.corpus import stpword
l = "AI is about applying math"
tok = TreebankWordTokenizer().tokenize(l)
op = []
op = [m for m in tok if m.isalpha()]
print(op)
```

2. **文本处理** – 在此步骤中，必须移除不必要的标点符号和停用词（那些不会提供太多意义且不会影响语句含义的词）。下面展示了文本处理的代码行。

```python
from nltk.tokenize import TreebankWordTokenizer
from nltk.corpus import stpword
l = "AI is about applying math"
tok = TreebankWordTokenizer().tokenize(l)
st_wd = set(stpword.word('spain'))
op = []
for m in token:
    if m not in st_wd:
        op.append(m)
print(op)
```

3. **实体分类器** – 这无非是识别句子中的实体，并将这些实体（例如地名、人名等）分类到相应的预定义类别中。

在 Python 中，NER 包用于句子中的命名实体识别，下面展示了 Stanford NER、预训练 MITIE NER 和自训练 NER 的 NER 代码。

```python
from nltk.tag import StanfordNERTagger
from nltk.tokenize import word_tokenz
StanfordNERTagger("stanford-ner/classifiers/english.all.3class.distsim.crf.ser.gz", "stanford-ner/stanford-ner.jar")
txt = "Ram was the founder of Raman Institute at India"
txt = word_tokenz(txt)
nr_tgs = nr_tggr.tg(txt)
print(nr_tgs)
```

这些是使用 Stanford NER 进行实体识别的代码行。运行上述代码行后，运行下面的代码，该代码包含用于命名实体识别的 MITIE 预训练数据集。

```python
from mitie.mitie import *
from nltk.tokenize import word_tokenize
print("loading NER model...")
nr = name_enti_extrac("mitie/MITIE-models/english/nr_model.dat".encode("utf8"))
txt = "Ram was the founder of Raman Institute at India".encode("utf-8")
txt = word_tokenize(text)
nr_tgs = nr.extrac_enti(txt)
print("\nEntities found:", nr_tgs)
for s in nr_tgs:
    range = s[0]
    tag = s[1]
    enti_txt = " ".join(txt[a].decode() for a in range)
    print(str(tag) + " : " + enti_txt)
```

下面的代码行有一个小变化，展示了使用自训练数据进行命名实体识别。

```python
from mitie.mitie import *
smp = nr_train_inst([d"Tom", d"is", d"the", d"Head", d"of ", d"Tom", d"Institute", d"at", d"New", d"Delhi", d"."])
smp.add_enti(range(0, 1), "person".encode("utf-8"))
smp.add_enti(range(5, 7), "organization".encode("utf-8"))
smp.add_enti(range(8, 10), "Location".encode("utf-8"))
trn = nr_trn("mitie/MITIE-models/english/total_word_feature_extractor.dat".encode("utf-8"))
trn.add(smp)
nr = trn.train()
tok = [d"Ram", d"is", d"the", d"Head", d"of ", d"Ram", d"University", d"."]
entis = nr.ext_entis(tok)
print ("\nEntities found:", entis)
for d in entis:
    range = d[0]
    tag = d[1]
    enty_txt = " ".join(str(tok[a]) for a in range)
    print (" " + str(tag) + ": " + enty_txt)
```

### 4. 意图分类器

这是识别用户需求，并使用算法将请求分类到特定意图类别的步骤。在该步骤中，句子被转换为向量，以便使用分类器模型处理意图。下面给出了基于支持向量机（SVM）的意图分类器模型的工作原理和代码行。

```python
from random import sample
from sklearn.preprocessing import LabelEncoder
from sklearn.feature_ext.text import TfdfVectorizer
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn.metrics import f1_score, accuracy_score
dat = pd.read_csv("int.csv")
print(dat.smp(6))
```

导入所需的包和模块后，需要将数据划分为训练集和测试集。下面给出了为训练模型准备数据的代码行，包括划分数据、向量化输入和标记标签。

```python
L_trn, M_tst, M_trn, M_tst = trn_tst_split(data ["Description"], dat["intent_label"], tst_size=3)
print(L_trn.shape, L_tst.shape, M_trn.shape, M_tst.shape)
tfdf = tfdf.fit(L_trn)
L_trn = tfdf.trnfm(L_trn)
L_tst = tfdf.trnfm(L_tst)
M_trn = le.trnfm(M_trn)
M_tst = le.trnfm(Y_tst)
```

最后，使用`model.fit`和`model.predict`方法进行分类，并计算模型的 F1 分数和准确率。

```python
model = model.fit(L_trn, M_trn)
p = model.predict(L_tst)
print("f1_score:", f1_score( M_tst, p, average="micro"))
print("accuracy_score:",accuracy_score(M_tst, p))
```

为了获取词向量，有多种方法可用于文本输入。支持此转换的技术为相似的词提供相似的向量。为此转换，使用了 Word2Vec 技术，并在词向量上应用了一维卷积神经网络（1D-CNN）。下面通过代码行展示了该模型的工作原理。首先导入所有必要的包和模块。

```python
from gensim.models import Word2Vec
import pandas as pd
import numpy as np
from keras.preprocessing.txt import tokenizer.
from keras.preprocessing.sequence import pad_sequences
from keras.utils.np_utils import to_categorical
from keras.layers import Dense, Input, Flatten
from keras.layers import Conv1D, MaxPooling1D, Embedding, Dropout
from keras.models import Model
from sklearn.preprocessing import LabelEncoder
from sklearn.model_selection import train_test_split
from sklearn.metrics import f1_score, accuracy_score
data = pd.read_csv("intent1.csv")
```

这里，数据被划分为训练数据和测试数据，然后训练模型以获得结果。

```python
L_trn, L_tst, M_trn, M_tst =trn_tst_split(data ["Description"], data["intent_label"], tst_size=6)
M_trn = le.trnsfrm(M_trn)
M_tst = le.trnsfrm(M_tst)
L_tst = [sent for sent in L_tst]
print("done with training word vector")
```

下面的 CNN 模型代码行将处理每个句子包含 20 个词的数据，这些数据经过分词和序列化处理。之后，数据被转换为矩阵形式进行处理，以获得词语的分类意图。

```python
Tokn()
tokn.fit_on_txt(L_trn)
seq = tokn.txt_to_seq(L_trn)
seq_tst = tokn.txt_to_seq(L_tst)
wrd_indx = tokn.wrd_indx
vocab_size = len(wrd_indx)
L_tst = pad_seq(seq_tst, maxlen=max_sent_len)
for wrd, a in wrd_indx.items():
    try:
        embd_vct = wrd_vecs[wrd]
    except:
        embd_vct = None
    if embd_vct is not None:
        embd_matrix[a] = embd_vct
print("done with embedding ")
vocab_size = len(embd_matx)
m = to_categorical(np.asarray(M_trn))
embd_layr = Embd(vocab_size, 100, weg=[emb_matx], inpt_leng=max_sent_len, trn=True)
seq_ipt = Ipt(shape=(max_sent_len,), dtype='int32')
embd_seq = embd_lay(seq_ipt)
l_cov1 = Conv1D(128, 4, activation='relu')(embd_seq)
l_pool1 = MaxPooling1D(4)(l_cov1)
l_flat = Flatten()(l_pool1)
hidn = Dense(100, activation='relu')(l_flat)
preds = Dense(len(y[0]), activation='softmax')(hidden)
model = Model(seq_ipt, preds)
model.compile(loss='binary_crossentropy',optimizer='Adam')
print("model fitting - simplified CNN")
model.summary()
model.fit(x, y, epoc=10, bat_siz=128)
k = [np.argmax(i) for i in k]
score_cnn = f1_score(Y_test, k, avg="mcro")
print("accu_value:",accu_score(Y_test, k))
print("f1_value:", score_cnn)
```

该模型 [[5]](#c07.xhtml_ref5) 包含 105,731 个总参数，以及可训练参数，非可训练参数为 0。此外，gensim 包用于意图分类，这是一个来自 Google 的预训练模型，用于英语，具有三百个维度。相似度指数计算的工作原理如下代码行所示。

```python
import genism
load_word2vec_format('GoogleNews-vectorsnegative300.bin', binary=True)
print(model.similarity('King', 'Queen'))
print(model.most_similar(positive=[Prince, Girl], negative=[Boy]))
Vect ("Prince") – Vect("boy") + Vect("girl") ≈ Vect("Princess")
```

### 5. 聊天机器人的回复

完成前四个步骤后，聊天机器人将根据分类的意图生成随机回复。聊天机器人处理来自用户的输入，根据用户的问题及其意图生成回复。随机响应生成的代码如下所示。
