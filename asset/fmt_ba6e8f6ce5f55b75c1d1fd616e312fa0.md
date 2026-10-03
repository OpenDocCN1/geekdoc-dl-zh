
# 八、用于 TensorFlow Eager 序列分类的动态循环神经网络

大家好！在本教程中，我们将构建一个循环神经网络，用于对 IMDB 电影评论进行情感分析。我选择了这个数据集，因为它很小，很容易被任何人下载，所以数据采集没有瓶颈。

本教程的主要目的不是教你如何构建一个简单的 RNN，而是如何构建一个 RNN，为你提供模型开发的更大灵活性（例如，使用目前在 Keras 中不可用的新 RNN 单元，更容易访问 RNN 的展开输出，从磁盘批量读取数据）。我希望能够让你看看，在你可能感兴趣的任何领域中，如何继续建立你自己的模型，不管它们有多复杂。

## 教程步骤

![](img/8-1.png)

+ 下载原始数据并将其转换为 TFRecords（TensorFlow 默认文件格式）。
+ 准备一个数据集迭代器，它从磁盘中批量读取数据，并自动将可变长度的输入数据填充到批量中的最大大小。
+ 使用 LSTM 和 UGRNN 单元构建单词级 RNN 模型。
+ 在测试数据集上比较两个单元的性能。
+ 保存/恢复训练模型
+ 在新评论上测试网络
+ 可视化 RNN 激活

如果你想在本教程中添加任何内容，请告诉我们。此外，我很高兴听到你的任何改进建议。

## 导入实用的库

```py
# 导入函数来编写和解析 TFRecords
from data_utils import imdb2tfrecords
from data_utils import parse_imdb_sequence

# 导入 TensorFlow 和 TensorFlow Eager
import tensorflow as tf
import tensorflow.contrib.eager as tfe

# 为数据处理导入 pandas，为数据读取导入 pickle
import pandas as pd
import pickle

# 导入绘图库
import matplotlib.pyplot as plt
%matplotlib inline

# 开启 Eager 模式。一旦开启不能撤销！只执行一次。
tfe.enable_eager_execution(device_policy=tfe.DEVICE_PLACEMENT_SILENT)
```

## 下载数据并转换为 TFRecords

或者，如果你克隆这个仓库，你将自动将下载的数据解析为 TFRecords，因此请随意跳过此步骤。

大型电影评论数据集是“二元情感分类的数据集，包含比以前的基准数据集更多的数据”（来源）。它由 25000 个评论的训练数据集（12500 个正面和 125000 个负面）和 25000 个评论的测试数据集（12500 个正面和 125000 个负面）组成。

以下是正面评论的示例：

> Rented the movie as a joke. My friends and I had so much fun laughing at it that I went and found a used copy and bought it for myself. Now when all my friends are looking for a funny movie I give them Sasquatch Hunters. It needs to be said though there is a rule that was made that made the movie that much better. No talking is allowed while the movie is on unless the words are Sasquatch repeated in a chant. I loved the credit at the end of the movie as well. "Thanks for the Jeep, Tom!" Whoever Tom is I say thank you because without your Jeep the movie may not have been made. In short a great movie if you are looking for something to laugh at. If you want a good movie maybe look for something else but if you don't mind a laugh at the expense of a man in a monkey suit grab yourself a copy.

以下是负面评论的示例：

> The Good: I liked this movie because it was the first horror movie I've seen in a long time that actually scared me. The acting wasn't too bad, and the "Cupid" killer was believable and disturbing. The Bad: The story line and plot of this movie is incredibly weak. There just wasn't much to it. The ways the killer killed his victims was very horrifying and disgusting. I do not recommend this movie to anyone who can not handle gore. Overall: A good scare, but a bad story.

为了下载数据集，只需在终端中执行：

```
chmod o+x datasets/get_imdb_dataset.sh
datasets/get_imdb_dataset.sh
```

让我们来看看评论长度的分布（单词/评论）：

```py
length_reviews = pickle.load(open('datasets/aclImdb/length_reviews.pkl', 'rb'))
pd.DataFrame(length_reviews, columns=['Length reviews']).hist(bins=50, color='orange');
plt.grid(False);
```

![](img/8-2.png)

似乎大多数评论都有大约 250 个单词。然而，由于一些相当长的评论，分布似乎有一个很长的尾巴。由于我们必须将可变长度输入序列填充到批量中的最大序列，因此保留这些评论将是非常低效的。

因此，我在`imdb2tfrecords`函数中添加了一个参数，你可以在其中指定评论中允许的最大字数。这将简单地采用评论中的最后一个`max_words`来提高训练效率，并避免在很多时间步长内展开神经网络，这可能导致内存问题。

下载数据集后，只需运行`imdb2tfrecords`函数即可。此函数将每个评论解析为单词索引列表。

```py
# 用于将原始数据转换为 TFRecords 的函数，将评论中每个单词转换为整数索引
#imdb2tfrecords(path_data='datasets/aclImdb/', min_word_frequency=5, max_words_review=700)
```

处理结束时，每个`tfrecord`将由以下内容组成：

| TFrecord | 描述 |
| --- | --- |
| 'token_indexes' | 评论中出现的单词索引的序列 |
| 'target' | 负面情感为 0，正面情感为 1 |
| 'sequence_length' | 评论的序列长度 |

如果你想使用新数据集测试此 RNN 网络，请查看`data_utils.py`脚本中的`imdb2tfrecords`或`parse_imdb_sequence`，来了解如何将新数据解析为 TFRecords。我真的建议使用这种文件格式，因为它非常容易处理非常大的数据集，而不受 RAM 容量的限制。

## 创建训练和测试迭代器

```py
train_dataset = tf.data.TFRecordDataset('datasets/aclImdb/train.tfrecords')
train_dataset = train_dataset.map(parse_imdb_sequence).shuffle(buffer_size=10000)
train_dataset = train_dataset.padded_batch(512, padded_shapes=([None],[],[]))

test_dataset = tf.data.TFRecordDataset('datasets/aclImdb/test.tfrecords')
test_dataset = test_dataset.map(parse_imdb_sequence).shuffle(buffer_size=10000)
test_dataset = test_dataset.padded_batch(512, padded_shapes=([None],[],[]))

# 读取词汇表
word2idx = pickle.load(open('datasets/aclImdb/word2idx.pkl', 'rb'))
```

## 用于序列分类的 RNN 模型，兼容 Eager API

在下面的单元格中，你可以找到我为 RNN 模型创建的类。API 与我在上一个教程中创建的 API 非常相似，只是现在我们跟踪模型的准确率而不是损失。

网络的想法非常简单。我们只需在评论中选择每个单词，选择相应的单词嵌入（在开头随机初始化），然后将其传递给 RNN 单元。然后，我们在序列的末尾获取 RNN 单元的输出并将其传递通过密集层（具有 ReLU 激活）来获得最终预测。

通常，网络继承自`tf.keras.Model`，以便跟踪所有变量并轻松保存/恢复它们。

![](img/8-3.png)
