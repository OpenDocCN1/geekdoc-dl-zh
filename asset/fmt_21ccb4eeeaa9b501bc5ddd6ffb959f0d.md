

# 用于自然语言处理的 BERT 变换器

> 原文：<https://blog.paperspace.com/bert-natural-language-processing/>

![Support me: https://paypal.me/ugurakdemir

Instagram: https://www.instagram.com/ugur_akdemir/](img/18baec74f6b13f667970b044d6ca4d82.png)

Photo by [Ugur Akdemir](https://unsplash.com/@ugur?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit) / [Unsplash](https://unsplash.com/?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit)

人工智能的辉煌，尤其是在深度学习的子领域，一直在不断前进，随着进步的加速，每个月都有无数的成就。我的许多文章主要关注深度学习的两个重要子领域：即计算机视觉和自然语言处理（NLP）。NLP 侧重于语言任务、语法和对语言的语义理解。我们利用深度学习模型来确保我们可以提出一种模式，让人工智能解码复杂的细节和特定文本或句子上下文的特定模式。为此，自该领域开始以来，已经开发了许多方法，旨在解决一些主要的 NLP 问题，例如文本分类、语言翻译（机器翻译）、聊天机器人以及其他类似的任务。

解决这类任务的一些流行方法包括序列对序列模型、注意力机制的应用、变形器和其他类似的流行技术。在本文中，我们的主要焦点是变压器的一个更成功的变体，来自变压器的双向编码器表示（BERT）。我们将理解入门所需的大多数基本概念，并利用这个 BERT 体系结构来计算自然语言处理问题的解决方案。下面的目录显示了我们将在这篇博文中讨论的特性列表。对于并行运行代码，我建议使用 Paperspace 上的渐变平台。

## 简介

![](img/deacf294e9d5904f2bd555f38f66b85a.png)

[Image Source](https://arxiv.org/pdf/1810.04805.pdf)

大多数与自然语言处理相关的任务最初都是在简单的 LSTMs（长短期记忆）网络的帮助下解决的。这些层可以相互叠加，形成矢量单词的学习过程。然而，这些网络本身不足以产生高质量的结果，并且在需要更高精度的任务和项目中失败，例如神经机器翻译和文本分类任务。简单 LSTMs 失败的主要原因是它们是缓慢而笨重的网络。此外，LSTM 的任何变体都不是完全双向的。因此，当我们在学习过程中前进时，单词向量的上下文和真正含义就丢失了。

这些任务中的一项突破性变革发生在 2017 年，推出了变压器。这些变压器网络发表在“[Attention is all you need](https://arxiv.org/abs/1706.03762)”研究论文中，以其独特的方法来解决简单 LSTM 架构中先前存在的问题，从而彻底改变了自然语言处理的世界。在我以前的一篇文章中，我们已经非常详细地介绍了变形金刚的概念。我强烈推荐通过下面的[链接](https://blog.paperspace.com/transformers-text-classification/)来看看这篇博客。在下一节中，我们将进一步了解变压器网络和 BERT 架构之间的密切关系。

然而，现在值得注意的是，当我们堆叠变压器网络的一堆解码器层而忽略变压器的编码器网络时，我们将获得*生成预训练变压器（GPT）*模型。这种流行的架构在 GPT-2 和 GPT-3 网络中有了更多的变化，并在以前的版本中不断改进。然而，如果我们忽略变压器的解码器网络并堆叠变压器模型的编码器部分，我们将从变压器（BERT）获得*双向编码器表示*。在接下来的部分，我们将更详细地了解 BERT 变压器的工作机制，通过它我们可以轻松解决许多问题。

---

## 了解 BERT 变压器

![](img/cfa041d99bd61e7d416b9d25df69ba44.png)

[Image Source](https://arxiv.org/pdf/1810.04805.pdf)

与简单的 LSTM 网络不同，伯特变换器能够以更加复杂的方式理解语言。在变压器架构中，单独的编码器网络和解码器模块都具有理解语言的能力。因此，这些层中的任何一层的叠加都会产生这样一种场景，其中所产生的网络能够理解和学习语言。但是，问题是这些 BERT 模型究竟是如何被训练和利用来执行各种自然语言处理任务的。

BERT 的训练过程主要包括两个阶段，即 BERT 模型的预训练和 BERT 模型的微调。在预训练步骤中，我们的主要目标是教会我们的 BERT 模型对语言的理解。这个过程是通过使用半监督学习方法来完成的：在从网络或其他资源收集的大量信息上训练数据。在 BERT 模型的预训练步骤中，同时运行两个任务，包括掩蔽语言模型（MLM）和下一句预测（NSP）以理解上下文（或语言）。

在掩蔽语言模型（MLM）中，我们利用掩蔽来隐藏句子中的一些数据（大约 15%），以使模型更好地理解句子的上下文。目标是输出这些屏蔽的标记，以通过利用双向性来实现期望的语言理解。在下一个句子预测（NSP）的情况下，BERT 模型考虑两个句子，并确定第二个句子是否是第一个句子的适当后续。

在预训练的帮助下，BERT 模型能够实现对上下文和语言的理解。然而，为了将它用于我们试图执行的特定任务，我们需要进行第二步微调。在微调 BERT 模型时，我们用新的层网络替换了完全连接的输出层。BERT 模型的微调步骤是一个监督学习任务，我们训练模型来完成特定的任务。

由于网络已经被预先训练，微调步骤将相对更快，因为只有新的网络必须被训练，而其他权重被相应地稍微修改（微调）用于特定项目。我们将在本文的应用部分讨论这些具体任务。现在，让我们继续与 BERT 一起开发一个评审分数分类项目。

---

## 使用 TensorFlow-Hub 与 BERT 一起开发项目

在本文的这一部分，我们将详细探讨如何加载 TensorFlow Hub 提供的预训练 BERT 模型，并向该 BERT 模型添加额外的迁移学习层，以构建文本分类项目。在本文中，我们将利用 TensorFlow 和 Keras 深度学习框架。如果你不熟悉这两个库，我强烈推荐你去看看我以前的博客中的这两个库，或者快速温习一下这些主题。你可以查看下面的[文章](https://blog.paperspace.com/absolute-guide-to-tensorflow/)来了解更多关于 TensorFlow 和 Keras 文章[这里](https://blog.paperspace.com/the-absolute-guide-to-keras/)。让我们通过导入必要的库来开始创建 BERT 工作管道。

### 导入所需的库

TensorFlow 深度学习框架以及 TensorFlow Hub 导入是这个项目的精髓。TensorFlow Hub 库使开发人员能够加载预训练的模型，以便进一步微调和部署众多项目。我们还将导入一些额外的层，这些层将添加到 BERT 模型的合并输出层，并使用这些更改来创建迁移学习模型，以执行文本分类任务。

我们还将使用一些额外的回调来保存训练好的模型，并使用张量板可视化性能。此外，还使用了一些其他的基本导入，如 NumPy 库、用于访问系统组件的 `os` 库、用于调节正则表达式操作的 `re`，以及用于过滤掉不必要注释的 `warnings`。

```py
#Importing the essential libraries

import tensorflow as tf
import tensorflow_hub as hub
from tensorflow.keras.models import Model
from tensorflow.keras.layers import Input, Dense, Activation, Dropout, Flatten
from tensorflow.keras.layers import BatchNormalization, Conv2D, MaxPool2D
from tensorflow.keras.models import Model, Sequential
from tensorflow.keras.callbacks import ModelCheckpoint, ReduceLROnPlateau
from tensorflow.keras.callbacks import LearningRateScheduler, TensorBoard
from datetime import datetime
from sklearn.metrics import roc_auc_score
import numpy as np
import pandas as pd
from tqdm import tqdm
import os
import re
import warnings
warnings.filterwarnings("ignore")
```

### 准备数据集

我们将利用从以下 [Kaggle](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews) 链接获得的*亚马逊美食评论*数据集。下面是对数据集及其相应代码片段的简要描述，以便阅读和理解数据。确保该文件位于构建项目的工作目录中。

> 这个数据集由亚马逊的美食评论组成。这些数据跨越了 10 多年的时间，包括截至 2012 年 10 月的所有约 500，000 篇评论。评论包括产品和用户信息、评级和纯文本评论。它还包括所有其他亚马逊类别的评论。

> - [卡格尔](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews)

```py
#Read the dataset - Amazon fine food reviews
reviews = pd.read_csv("Reviews.csv")

#check the info of the dataset
reviews.info()
```

在下一步中，我们将过滤掉任何不必要的“非数字”（NAN）值，同时只检索文本信息及其各自的分数。

```py
# Retrieving only the text and score columns while drop NAN values

reviews = reviews.loc[:, ['Text', 'Score']]
reviews = reviews.dropna(how='any')
reviews.head(1)
```

![](img/ae56a789411df409fed90b5de923e3bb.png)

在下一步中，我们将通过省略中性分数，将文本数据的分数转换为只有负面或正面评论的二元分类任务。中性分数，即值为 3 的分数被移除。由于这是一个关于自然语言处理的二元分类任务，我们尽量避免中性评论。所有小于 2 的分数都被认为是负面评价，所有大于 3 的分数都被认为是正面评价。

```py
reviews.loc[reviews['Score'] <= 2, 'Score'] = 0 
reviews.loc[reviews['Score'] > 3, 'Score'] = 1
reviews.drop(reviews[reviews['Score']==3].index, inplace=True)

reviews.shape
```

```py
(525814, 2) 
```

在下一步中，我们将对数据集执行一些必要的预处理。我们将创建两个函数。第一个函数将使我们能够只检索前 50 个单词，第二个函数将允许我们删除训练过程中不需要的一些不必要的字符。我们可以调用函数并获得新的数据集。下面是预处理后的代码块和样本数据集。

```py
def get_wordlen(x):
    return len(x.split())
reviews['len'] = reviews.Text.apply(get_wordlen)
reviews = reviews[reviews.len<50]
reviews = reviews.sample(n=100000, random_state=30)

def remove_html(text):
    html_pattern = re.compile('<.*?>')
    return html_pattern.sub(r'', text)

text=reviews['Text']
preprocesstext=text.map(remove_html)
reviews['Text']=preprocesstext

#print head 5
reviews.head(5)
```

![](img/ab489dabd12d4bca317612d6fae5484d.png)

下面是用分层抽样和特定随机状态分割数据的代码块。分层抽样分裂允许我们在训练和测试数据中保持 0 和 1 的平衡计数，即保持适当的二进制组成。随机状态规范允许我们跨各种系统和平台以不变的方式更容易地跟踪结果。下面是分割数据集及其各自的训练和测试图的代码片段。

```py
# Split the data into train and test data(20%) with Stratify sampling and random state 33 

from sklearn.model_selection import train_test_split
X = reviews['Text']
y = reviews["Score"].values
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.20, stratify=y, random_state = 33)
```

![](img/366eb0c45ac13544ee21b2f8e1ac2d6e.png)

Image by Author

最后，在执行完本节中的所有步骤后，您可以将数据以预处理的 CSV 文件的形式保存到工作目录中，以便在需要时进行任何进一步的计算。

```py
# Saving to disk. if we need, we can load preprocessed data directly. 
reviews.to_csv('preprocessed.csv', index=False)
```

---

### 开发 BERT 模型

对于这个项目，我们将使用 BERT 无案例模型，您可以从以下 TensorFlow Hub [网站](https://tfhub.dev/tensorflow/bert_en_uncased_L-12_H-768_A-12/4)获得该模型。它使用 L=12 个隐藏层（即变压器块），隐藏大小 H=768，A=12 个注意头。如前一节所述，在使用预训练的 BERT 模型时，我们还将传递屏蔽输入。我们可以从 BERT 模型中检索所需的输出，并继续对其执行进一步的迁移学习操作。

```py
## Loading the Pretrained Model from tensorflow HUB
tf.keras.backend.clear_session()

max_seq_length = 55

# Creating the necessary requirements
input_word_ids = tf.keras.layers.Input(shape=(max_seq_length,), dtype=tf.int32, name="input_word_ids")
input_mask = tf.keras.layers.Input(shape=(max_seq_length,), dtype=tf.int32, name="input_mask")
segment_ids = tf.keras.layers.Input(shape=(max_seq_length,), dtype=tf.int32, name="segment_ids")

#bert layer 
bert_layer = hub.KerasLayer("https://tfhub.dev/tensorflow/bert_en_uncased_L-12_H-768_A-12/1", trainable=False)
pooled_output, sequence_output = bert_layer([input_word_ids, input_mask, segment_ids])

bert_model = Model(inputs=[input_word_ids, input_mask, segment_ids], outputs=pooled_output)
bert_model.summary()
```

