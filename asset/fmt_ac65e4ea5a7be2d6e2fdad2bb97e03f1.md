
在本章中，我们探索了使用基于 LSTM、GRU 和 CNN 的网络进行文本分类的不同技术。我们还触及了主题建模，这是文本分类中的一个相关问题。介绍了一个使用 `gensim` 进行主题建模的简单示例。我们看到了一些使用真实世界数据集进行情感分类、评论评分预测和垃圾邮件检测的解决方案。这让我们概述了如何使用循环神经网络和卷积网络等深度学习技术来处理文本分类问题。还涵盖了一个使用预训练词嵌入进行迁移学习的例子。最后，我们讨论了最先进技术，如极端多标签分类和注意力网络，这些技术可应用于复杂的文本分类场景。

在下一章中，我们将探讨关于搜索和去重以识别相似文档的深度学习方法。

# 使用 CNN 进行搜索和去重

深度神经网络在提供大量数据点时已被证明工作得非常好。然而，对于大多数搜索引擎来说，构建大型搜索引擎的数据匮乏是一个主要问题。在文本数据中搜索的传统方法涉及领域理解和关键词映射。这些为搜索引擎提供了包含主题足够信息的知识图谱，以便引擎能够找到答案。然后，搜索引擎还能够通过获取主题之间的关系来扩展到新主题。

在本章中，我们将探索如何使用`机器学习`（`ML`）构建搜索引擎，并将其用于匹配和去重等任务。为了理解深度学习如何改进我们的搜索，我们将使用传统方法（如 TF-IDF 和潜在语义索引）构建基线方法。随后，我们将开发一个`卷积神经网络`（`CNN`），该网络学习识别重复文本。我们将比较传统方法与 CNN，以理解每种方法的优缺点。

我们将搜索任务视为理解句子语义的能力。在大型数据语料库中搜索文本需要获得文本的适当表示。我们将把去重任务作为分类器的扩展来处理。

## 数据

为了构建我们的搜索和检索系统，我们将使用相同的数据进行训练和测试。我们将使用`Quora`重复问题数据来构建我们的搜索和检索方法。Quora 重复问题对的任务是确定两对问题是否具有相同的意义。数据包含一对问题和一个由人类专家标记的真实标签，指出这对问题是否是重复的。提供的真实数据还提到这些标签是主观的，意味着并非所有人类专家都可能同意这对问题是否相似。因此，由于文本数据固有的主观性，数据应被视为*有参考价值的*，而非 100%准确。

## 数据描述

提供的数据以 `id`、`qid1`、`qid2`、`question1`、`question2` 和 `is_duplicate` 的形式呈现。其中，`id` 字段提供训练对的 ID，`qid1` 和 `qid2` 分别提供每个问题的 ID，`question1` 和 `question2` 是用于训练的每个问题的完整文本，而 `is_duplicate` 是一个布尔值或目标值，如果文本对是重复的（语义上相同）则设置为 1，如果不是重复的则设置为 0。我们将用于训练的数据包含大约 404,000 个问题对及其标签。

## 训练模型

我们将训练一个模型来匹配这些问题对。首先，导入相关库，如下所示：

```python
import sys
import os
import pandas as pd
import numpy as np
import string
import tensorflow as tf
```

以下是一个函数，它接受一个 pandas 文本序列作为输入。然后，该序列被转换为一个列表。列表中的每个项目都被转换为字符串，转换为小写，并去除周围的空格。整个列表被转换为一个 NumPy 数组，然后返回：

```python
def read_x(x):
    x = np.array([list(str(line).lower().strip()) for line in x.tolist()])
    return x
```

接下来是一个函数，它接受一个 pandas 序列作为输入，将其转换为列表，并作为 NumPy 数组返回：

```python
def read_y(y):
    return np.asarray(y.tolist())
```

下一个函数将数据分为训练集和验证集。验证数据有助于查看在训练数据上训练的模型在未见过的数据上的泛化能力。验证数据是通过随机打乱数据索引来选择的。该函数接受问题对及其对应的标签作为输入，以及分割比例：

```python
def split_train_val(x1, x2, y, ratio=0.1):
    indicies = np.arange(x1.shape[0])
    np.random.shuffle(indicies)
    num_train = int(x1.shape[0]*(1-ratio))
    train_indicies = indicies[:num_train]
    val_indicies = indicies[num_train:]
```

训练和验证的比例设置为 10%，相应地，通过切片数组将打乱的索引分为训练和验证。由于索引已经打乱，它们可以直接用于分割训练数据。输入数据有两个问题对，`x1` 和 `x2`，以及一个 `y` 标签，指示该对是否重复：

```python
    train_x1 = x1[train_indicies, :]
    train_x2 = x2[train_indicies, :]
    train_y = y[train_indicies]
```

类似于训练问题对和标签，验证数据也基于索引的 10% 比例分割进行切片：

```python
    val_x1 = x1[val_indicies, :]
    val_x2 = x2[val_indicies, :]
    val_y = y[val_indicies]
    return train_x1, train_x2, train_y, val_x1, val_x2, val_y
```

训练和验证数据是从打乱的索引中选取的，数据基于索引进行分割。

请注意，问题对必须从索引中选取，无论是训练还是测试。

## 文本编码

接下来，创建一个函数将字符串列表转换为向量。首先通过连接英文字符来构建字符集，并创建一个字典，以这些字符为键，整数为值：

```python
def get_encoded_x(train_x1, train_x2, test_x1, test_x2):
    chars = string.ascii_lowercase + '? ()=+-_~"`<>,./\|[]{}!@#$%^&*:;' + "'"
```

前面的示例只是英语语言中的一组字符。也可以包含其他语言字符，以使该方法适用于不同语言。请注意，此字符集可以从数据集中推断出来，以包含非英语字符。

接下来，在字符集和整数之间形成一个字符映射。字符映射以字典形式形成，如以下代码片段所示：

```python
    char_map = dict(zip(list(chars), range(len(chars))))
```

接下来，通过遍历每个问题从数据集中获取最大句子长度。首先，形成每个单独行的长度列表，并从中取最大值：

```python
    max_sent_len = max([len(line) for line in
                        np.concatenate((train_x1, train_x2, test_x1, test_x2))])
    print('max sentence length: {}'.format(max_sent_len))
```

我们需要预设所有问题的最大长度，以便将向量量化到该大小。每当一个问题长度较短（与最大长度相比）时，只需在文本后附加空格：

```python
    def quantize(line):
        line_padding = line + [' '] * (max_sent_len - len(line))
        encode = [char_map[char] if char in char_map.keys() else
                  char_map[' '] for char in line_padding]
        return encode
```

训练和测试问题对通过调用前面的 `quantize` 函数并将其转换为 NumPy 数组进行编码。每个问题都迭代量化，如下所示：

```python
    train_x1_encoded = np.array([quantize(line) for line in train_x1])
    train_x2_encoded = np.array([quantize(line) for line in train_x2])
    test_x1_encoded = np.array([quantize(line) for line in test_x1])
    test_x2_encoded = np.array([quantize(line) for line in test_x2])
    return train_x1_encoded, train_x2_encoded, test_x1_encoded,
           test_x2_encoded, max_sent_len, char_map
```

接下来是量化，其中每个字符在填充空格后使用字符映射进行分割和编码。然后，整数数组被转换为 NumPy 数组。下一个函数结合前面的函数来预处理数据。数据以 `.csv` 形式存在，用于训练和测试。问题 1 和问题 2 来自数据框的不同列，并相应地进行分割。数据是二元的，表示问题是否重复。

首先，使用 pandas 框架加载训练和测试数据集的 `.csv` 文件：

```python
def pre_process():
    train_data = pd.read_csv('train.csv')
    test_data = pd.read_csv('test.csv')
```

然后，将 pandas 数据框传递给开头定义的函数，将原始文本转换为 NumPy 数组，如下所示。问题 pandas 序列在传递给函数之前进行子集化：

```python
    train_x1 = read_x(train_data['question1'])
    train_x2 = read_x(train_data['question2'])
    train_y = read_y(train_data['is_duplicate'])
```

使用此处显示的相同函数将测试问题对转换为 NumPy 数组：

```python
    test_x1 = read_x(test_data['question1'])
    test_x2 = read_x(test_data['question2'])
```

接下来，将训练和测试数据的 NumPy 数组传递进行编码，并返回编码后的问题对、最大句子长度和字符映射：

```python
    train_x1, train_x2, test_x1, test_x2, max_sent_len, char_map = get_encoded_x(train_x1, train_x2, test_x1, test_x2)
    train_x1, train_x2, train_y, val_x1, val_x2, val_y = split_train_val(train_x1, train_x2, train_y)
    return train_x1, train_x2, train_y, val_x1, val_x2, val_y, test_x1, test_x2, max_sent_len, char_map
```

编码可以在训练过程中调用。

## 使用 CNN 建模

接下来，我们将构建一个基于字符的 CNN 模型。我们将从创建嵌入查找开始，维度为字符数量和 50。首先，从字符映射中获取字符集长度：

```python
def character_CNN(tf_char_map, char_map, char_embed_dim=50):
    char_set_len = len(char_map.keys())
```

每个卷积层都使用随机变量初始化权重和偏置。卷积层函数将在模型构建时被调用：

```python
def conv2d(x, W, b, strides=1):
    x = tf.nn.conv2d(x, W, strides=[1, strides, strides, 1], padding="SAME")
    x = tf.nn.bias_add(x, b)
    return tf.nn.relu(x)
```

每个层之后还跟有一个最大池化层，定义如下：

```python
def maxpool2d(x, k=2):
    return tf.nn.max_pool(x, ksize=[1, k, k, 1], strides=[1, k, k, 1], padding="SAME")
```

接下来，为输入创建一个嵌入，并用随机值初始化：

```python
with tf.name_scope('embedding'):
    embdded_chars = tf.nn.embedding_lookup(params=tf.Variable(tf.random_normal([char_set_len, char_embed_dim])), ids=tf_char_map, name='embedding')
    embedded_chars_expanded = tf.expand_dims(embdded_chars, -1)
```

最后，该层被展平。接着，创建了四层卷积层，其滤波器数量和步长逐渐增加。更大的步长用于捕捉文本中更长的时间维度：

```python
prev_layer = embedded_chars_expanded

with tf.name_scope('Character_CNN'):

    for idx, layer in enumerate([[3, 3, 1, 16], [3, 3, 16, 32], [3, 3, 32, 64], [3, 3, 64, 128]]):

        with tf.name_scope('Conv{}'.format(idx)):

            w = tf.Variable(tf.truncated_normal(layer, stddev=1e-1),

                            name='weights')

            b = tf.Variable(tf.truncated_normal([layer[

                1]], stddev=1e-1), name='bias')

            conv = conv2d(prev_layer, w, b)

            pool = maxpool2d(conv, k=2)

            prev_layer = pool

prev_layer = tf.reshape(prev_layer, [-1, prev_layer.shape[1]._value * prev_layer.shape[2].value * prev_layer.shape[3]._value])

return prev_layer
```

接下来，创建一个函数，为每个问题对构建并拼接两个前述的 CNN。然后，通过降低维度创建三个全连接层，以形成最终的激活输出：

```python
def model(x1_pls, x2_pls, char_map, keep_prob):

    out_layer1 = character_CNN(x1_pls, char_map)

    out_layer2 = character_CNN(x2_pls, char_map)

    prev = tf.concat([out_layer1, out_layer2], 1)
```

该模型类似于一个孪生网络，其中两个编码器同时进行训练：

```python
with tf.name_scope('fc'):

    output_units = [1024, 512, 128, 2]

    for idx, unit in enumerate(output_units):

        if idx != 3:

            prev = tf.layers.dense(prev,

                                   units=unit, activation=tf.nn.relu)

            prev = tf.nn.dropout(prev, keep_prob)

        else:

            prev = tf.layers.dense(prev, units=unit, activation=None)

            prev = tf.nn.dropout(prev, keep_prob)

    return prev
```

至此，模型构建完成，包含若干卷积层和最大池化层。

## 训练

接下来，创建一个函数来训练数据。为问题对及其标签创建占位符。将前述函数创建的模型输出通过交叉熵 softmax 作为损失函数。使用 Adam 优化器来优化模型权重，如下所示：
