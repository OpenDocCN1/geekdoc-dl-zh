
`print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")`

# 指定源语言

`translation = translator.translate("Wie gehts ?", src="de")`

`print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")`

# 打印所有翻译和其他数据

`pprint(translation.extra_data)`

# 翻译多个短语

```
sentences = [
    "Hello everyone",
    "How are you ?",
    "Do you speak english ?",
    "Good bye!"
]

translations = translator.translate(sentences, dest="tr")

for translation in translations:
    print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")
```

# 检测一种语言

`detection = translator.detect(" नमस्ते दुनिया ! ")`

`print("Language code:", detection.lang)`

`print("Confidence:", detection.confidence)`

# 打印检测到的语言

`print("Language:", constants.LANGUAGES[detection.lang])`

# 打印所有可用语言

`print("Total supported languages:", len(constants.LANGUAGES))`

`print("Languages:")`

`pprint(constants.LANGUAGES)`

### translate_doc.py

```python
from googletrans import Translator
import argparse
import os

# 初始化翻译器
translator = Translator()

def translate(text, src="auto", dest="en"):
    """将 `text` 从 `src` 语言翻译成 `dest` 语言"""
    return translator.translate(text, src=src, dest=dest).text

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="使用 Google Translate API（googletrans 封装）翻译文本的简单 Python 脚本")
    parser.add_argument("target", help="要翻译的文本/文档")
    parser.add_argument("-s", "--source", help="源语言，默认是 Google Translate 的自动检测", default="auto")
    parser.add_argument("-d", "--destination", help="目标语言，默认是英语", default="en")
    args = parser.parse_args()

    target = args.target
    src = args.source
    dest = args.destination

    if os.path.isfile(target):
        # 翻译文档
        # 获取文件的基本名称
        basename = os.path.basename(target)
        # 获取路径目录
        dirname = os.path.dirname(target)
        try:
            filename, ext = basename.split('.')
        except:
            # 没有扩展名
            filename = basename
            ext = ""
        translated_text = translate(open(target).read(), src=src, dest=dest)
        # 写入新的文档文件
        open(os.path.join(dirname, f"{filename}_{dest}{f'.{ext}' if ext else ''}"), "w").write(translated_text)
    else:
        # 不是文件，只是文本，将翻译后的文本打印到标准输出
        print(translate(target, src=src, dest=dest))
```

### 用法

```
python translate_doc.py --help
```

输出：

```
usage: translate_doc.py [-h] [-s SOURCE] [-d DESTINATION] target

使用 Google Translate API（googletrans 封装）翻译文本的简单 Python 脚本

positional arguments:
  target                要翻译的文本/文档

optional arguments:
  -h, --help            显示此帮助消息并退出
  -s SOURCE, --source SOURCE
                        源语言，默认是 Google Translate 的自动检测
  -d DESTINATION, --destination DESTINATION
                        目标语言，默认是英语
```

例如，如果你想将文档 `wonderland.txt` 中的文本从英语（`en`）翻译成阿拉伯语（`ar`），你可以使用：

```
python translate_doc.py wonderland.txt --source en --destination ar
```

当前目录中将出现一个新文件 `wonderland_ar.txt`，其中包含翻译后的文档。

你也可以翻译文本并打印到标准输出：

```
python translate_doc.py 'Bonjour' -s fr -d en
```

输出：

```
'Hello'
```

## 第 13 章：使用 Tensorflow 2 和 Keras 在 Python 中执行文本分类

使用 Python 中的 Tensorflow 和 Keras 构建深度学习模型（使用嵌入层和循环层），用于不同的文本分类问题，例如情感分析或 20 个新闻组分类。

[文本分类](https://example.com)是监督机器学习中基本且常见的任务之一。它涉及将文档、文章、书籍、评论、推文或任何涉及文本的内容分配一个类别（一个类）。它是自然语言处理中的核心任务。

许多应用程序将文本分类作为主要任务；例子包括[垃圾邮件过滤](https://example.com)、[情感分析](https://example.com)、语音标注、语言检测等。

在本教程中，我们将使用 Python 中的 Tensorflow 构建一个基于 RNN 的文本分类模型；我们将使用 [IMDB 评论数据集](https://example.com)，该数据集包含 50K 条真实的电影评论及其情感（正面或负面）。在本教程结束时，我将向你展示如何集成你自己的数据集，以便你可以在其上训练模型。

尽管我们使用的是情感分析数据集，但本教程旨在执行任何任务的文本分类。如果你希望开箱即用地执行情感分析，请查看[本教程](https://example.com)。

如果你希望使用最先进的 Transformer 模型，例如 BERT，请查看[本教程，我们为自定义数据集微调 BERT](https://example.com)。

首先，你需要安装以下库：

```
pip3 install tqdm numpy tensorflow==2.0.0 sklearn
```

现在打开一个新的 Python notebook 或文件，跟着一起操作。让我们导入必要的模块：

```python
from tqdm import tqdm
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.layers import Dense, Dropout, LSTM, Embedding, Bidirectional
from tensorflow.keras.models import Sequential
from tensorflow.keras.preprocessing.text import Tokenizer
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.utils import to_categorical
from tensorflow.keras.callbacks import TensorBoard
from sklearn.model_selection import train_test_split
import numpy as np
from glob import glob
import random
import os
```

### 数据准备

在将数据集加载到 Python 之前，你需要[在此处](https://www.kaggle.com/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)下载数据集；你会看到两个文件，`reviews.txt`，其中每行包含一条电影评论，以及 `labels.txt`，其中包含其对应的标签。

以下函数用于加载和预处理数据集：

```python
def load_imdb_data(num_words, sequence_length, test_size=0.25, oov_token=None):
    # read reviews
    reviews = []
    with open("data/reviews.txt") as f:
        for review in f:
            review = review.strip()
            reviews.append(review)

    labels = []
    with open("data/labels.txt") as f:
        for label in f:
            label = label.strip()
            labels.append(label)

    # tokenize the dataset corpus, delete uncommon words such as names, etc.
    tokenizer = Tokenizer(num_words=num_words, oov_token=oov_token)
    tokenizer.fit_on_texts(reviews)
    X = tokenizer.texts_to_sequences(reviews)
    X, y = np.array(X), np.array(labels)

    # pad sequences with 0's
    X = pad_sequences(X, maxlen=sequence_length)

    # convert labels to one-hot encoded
    y = to_categorical(y)

    # split data to training and testing sets
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=test_size, random_state=1)

    data = {}
    data["X_train"] = X_train
    data["X_test"] = X_test
    data["y_train"] = y_train
    data["y_test"] = y_test
    data["tokenizer"] = tokenizer
    data["int2label"] = {0: "negative", 1: "positive"}
    data["label2int"] = {"negative": 0, "positive": 1}
    return data
```

这里有很多内容需要讲解。这个函数执行以下操作：

- 它从前面提到的文件中加载数据集。
- 之后，它使用 Keras 的实用工具 `Tokenizer` 类，该类帮助我们自动移除所有标点符号、对语料库进行分词、移除像名字这样的罕见词，并将文本句子转换为数字序列（每个词对应一个数字）。
- 我们已经知道神经网络期望固定长度的输入，而由于评论的词数并不相同，我们需要一种方法来使序列长度固定。`pad_sequences()` 函数就派上了用场；我们告诉它我们只想要每条评论中大约 300 个词（`maxlen` 参数），它会移除超过该数量的词，并为少于 300 个词的评论用 0 填充。
- 我们使用 Keras 的 `to_categorical()` 函数对标签进行独热编码，这是一个二元分类问题，所以它会将标签 0 转换为 [1, 0] 向量，将 1 转换为 [0, 1]。但总的来说，它将分类标签转换为固定长度的向量。
- 之后，我们使用 sklearn 的 `train_test_split()` 函数将数据集分为训练集和测试集，并使用数据字典添加训练过程中所需的所有内容：数据集、分词器和标签编码字典。

# 构建模型

现在我们知道了如何加载数据集，让我们来构建模型。

我们将使用一个**嵌入层**作为模型的第一层。[嵌入](https://www.google.com/search?q=embedding+layer)被证明在将分类变量（在这种情况下是词）映射到连续数字向量方面非常有用；它在自然语言处理任务中被广泛使用。

更准确地说，我们将使用预训练的 [GloVe](https://www.google.com/search?q=glove+word+vectors) 词向量，这些是预训练的向量，将每个词映射到一个特定大小的向量。这个大小参数通常被称为嵌入大小，尽管 GloVe 使用 50、100、200 或 300 维的嵌入大小向量。我们将在本教程中尝试所有这些，看看哪个表现最好。此外，两个意思相同的词往往具有非常接近的向量。

第二层将是[循环层](recurrent)，你可以选择任何你想要的循环单元，包括 [LSTM](LSTM)、[GRU](GRU)，或者甚至只是 **SimpleRNN**，同样，我们将看看哪一个表现更优。

最后一层应该是一个具有 N 个神经元的**全连接层**。N 应该与你数据集中的类别数量相同。在正/负情感分析的情况下，它应该是 2。

模型的一般架构如下图所示（摘自[垃圾邮件分类器教程](spam classifier tutorial)）：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_208_0.png)

现在你需要下载预训练的 GloVe（在此处下载）。完成之后，将它们全部解压到 data 文件夹中（你会发现不同嵌入大小对应不同的向量），以下函数加载这些向量：

```python
def get_embedding_vectors(word_index, embedding_size=100):
    embedding_matrix = np.zeros((len(word_index) + 1, embedding_size))
    with open(f"data/glove.6B.{embedding_size}d.txt", encoding="utf8") as f:
        for line in tqdm(f, "Reading GloVe"):
            values = line.split()
            # get the word as the first word in the line
            word = values[0]
            if word in word_index:
                idx = word_index[word]
                # get the vectors as the remaining values in the line
                embedding_matrix[idx] = np.array(values[1:], dtype="float32")
    return embedding_matrix
```

现在我们需要一个函数，根据给定的[超参数](hyperparameters)从头开始创建模型：

```python
