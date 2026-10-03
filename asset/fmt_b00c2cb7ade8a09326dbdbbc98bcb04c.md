
# 使用 TensorFlow 和 Keras 的图像字幕

> 原文：<https://blog.paperspace.com/image-captioning-with-tensorflow/>

当我们看一幅图像时，我们对该特定图像的视觉感知可以解释许多不同的事情。例如，在上面的图像中，我们大脑中的视觉感知的一个解释可能是“一艘载有乘客的船在河中航行”，或者我们可以完全忽略船，而专注于其他元素，例如“一个美丽的风景描绘了一些有桥的建筑。”虽然所提供的任何图像的这些观点都是正确的，但有时必须指出图像模式中的主要实体，并对其进行注释。在观察任何特定的视觉模式时，人类大脑访问以下任何信息应该没有问题。然而，神经网络真的有可能发现如此复杂的问题，并像我们拥有完美视觉受体的人脑那样解释解决方案吗？

这个问题挺耐人寻味的。这个问题的解决方案看起来非常乐观，因为有了正确的想法，我们可以成功地执行前面提到的任务。图像字幕的问题可以通过结合使用我们之前的两篇文章来解决，即“[具有序列到序列模型和点注意机制的机器翻译](https://blog.paperspace.com/nlp-machine-translation-with-keras/)和[“迁移学习的完整直观指南”](https://blog.paperspace.com/transfer-learning-explained/)我强烈建议尚未阅读以下两篇文章的读者，如果他们对这两个要素没有完整的理论知识，请立即阅读。用于分析图像的迁移学习和注意解释适当文本数据的序列到序列模型的组合知识对于解决图像字幕问题是有用的。

通过简短的介绍和一些其他更小的复杂的细节，本指南将直接进入 TensorFlow 和 Keras 的图像字幕项目的收缩。我强烈建议任何深度学习的初学者在不跳过任何基本概念的情况下检查大多数基本主题。但是，如果您对图像字幕项目感到满意，并且只想关注某些细节或要点，下面提供了目录列表。本指南应该能够引导您完成本文中讨论的各种重要主题。

## 简介

在我们直接进入项目的构造之前，让我们了解一下图像字幕的概念。那么，到底什么是图像字幕呢？ ***图像字幕*** 是一种为任何提供的视觉表示（如图像或视频）生成文本描述的方法。虽然为特定图像思考适当的说明或标题的过程对于任何人来说都不是复杂的问题，但这种情况对于深度学习模型或一般机器来说并不相同。然而，有了适量的信息和数据集、完善的建筑结构和足够的有用资源，就可以实现相当高精度的图像字幕任务。

在现代社会中，图像字幕的应用极其广泛。为了提及图像字幕的一些显著应用，我们可以将它们的用例包括在编辑应用程序的推荐中、在虚拟助理中的使用中、在图像索引中的使用中、在视障人士中的使用中、在社交媒体中的使用中，以及在许多其他自然语言处理应用程序中的使用中。在 TensorFlow 和 Keras 的帮助下从头开始构建也是一个有趣的项目，但请确保您的环境满足运行这样一个项目的要求。

深度学习框架 TensorFlow 和 Keras 的知识对于理解这个项目中实现的所有理论和实践概念极其重要。在深入研究任何进一步的代码块之前，强烈建议您查看我以前关于这些主题的文章，这些文章详细介绍了 [TensorFlow](https://blog.paperspace.com/absolute-guide-to-tensorflow/) 和 [Keras](https://blog.paperspace.com/the-absolute-guide-to-keras/) 。此外，如前所述，我们将利用迁移学习的方法进行模型的视觉推理。我们还可以利用[序列的概念，对注意力](https://blog.paperspace.com/nlp-machine-translation-with-keras/)进行序列建模，以成功生成以下每个图像的文本描述或标题。那些至少对这些主题有基本了解的人将从这篇文章中受益匪浅。

## 方法和途径

对于这个关于 TensorFlow 和 Keras 图像字幕的项目，我们的首要目标是收集所有有用的信息和数据。用于这项任务的流行数据集之一是 Flickr 数据集。一旦我们为我们的训练过程和模型架构的构建收集了足够的信息，我们将理解预处理的基本方法。我们将相应地预处理和准备图像及其各自的标签/说明。

对于标题的准备，我们将删除任何不必要的元素，并将重点放在主要要求上。首先，我们必须执行自然语言处理（NLP）风格的清理和数据集准备。我们会将所有的字母更新为小写格式，并从句子中删除任何单个字母或标点符号。为了处理每个图像，我们将利用迁移学习模型 `InceptionV3`。这种迁移学习模型的目的是将我们的图像转换成适当的矢量表示。对于这一步，我们将排除最后的 `SoftMax` 功能层。我们将使用 2048 特性来执行精确的矢量编码。

一旦我们将所有的图像向量和单词转换成它们各自的索引号，我们将定义一个预先设想的最大长度，并创建适当的嵌入。下一个重要步骤是构建我们的数据加载器/数据生成器，用于相应地提供相应的输入和输出。最后，我们将为图像字幕任务的计算构建我们的 LSTM 模型架构。训练过程完成后，我们将保存模型及其重量。这些保存的模型可用于重新训练以提高准确性。您还可以将此保存的模型用于部署目的，以便对其他影像和数据集进行预测。有了这个主题的基本要点和理解，让我们从主要目标开始。

### 数据集集合

任何深度学习项目的第一个基本步骤是收集可用于完成特定任务的有用数据。对于图像字幕问题，我们将考虑的两个主要数据收集来源如下：

1. 1gb 飞行数据集 - <https://www.kaggle.com/adityajn105/flickr8k/activity>
2. 完整的飞行数据集 - <https://www.kaggle.com/hsankesara/flickr-image-dataset>

Kaggle 数据集存储库中的 zip 文件包含 8000 多张图像。以下每张图片都来自六个不同的 Flickr 群组。这些图片被配上了五种不同的说明文字。所有这些标题都清晰准确地描述了可能的特征、突出的实体和其他事件。第二个 URL 链接为用户提供了一个使用更大的数据集来构建一个整体复杂且高效的模型的机会。数据集包含更多的信息和数据，可用于构建有效的模型架构。

然而，对于本文，我们将坚持使用更小的 1gb 数据集，因为这样更方便。它也适用于更广泛的受众，这些受众由于缺乏资源而无法准备和训练更复杂的数据集。无论如何，如果你对处理大型数据集感兴趣，如果你想用有限的 PC 资源开发更高端的模型，我强烈建议你看看 Paperspace 上的[渐变平台](https://gradient.run)。Gradient 使个人和团队能够快速开发、跟踪和协作任何规模和复杂性的机器学习模型。

## 数据集准备

我们项目中最重要的第一步是预处理我们使用的所有数据。这个过程以这样一种方式完成，即，当使用深度学习模型（即，LSTM 层）来获得自然语言处理任务的上下文的知识时，所获得的所有结果都是以兼容的形式来获得最佳结果。在这一步的第一部分，我们将导入解决图像字幕任务所需的所有基本库。我们将需要 TensorFlow 和 Keras 深度学习框架以及一些其他基本库，如 `numpy`、`glob`、`cv2` 等，以顺利完成本项目。如果你想了解这两个深度学习框架的更多信息，你可以从以下链接中了解它们。下面的[链接](https://blog.paperspace.com/absolute-guide-to-tensorflow/)用于 TensorFlow，这个[链接](https://blog.paperspace.com/the-absolute-guide-to-keras/)用于 Keras。

### 导入基本库

```py
import tensorflow as tf
from tensorflow import keras
import matplotlib.pyplot as plt
from tensorflow.keras.applications import InceptionV3
from tensorflow.keras.models import Model
from keras.preprocessing.sequence import pad_sequences
from keras.utils import to_categorical
import numpy as np
from numpy import array
import pandas as pd
import cv2
from glob import glob
import PIL
import time
from tqdm import tqdm
import os
```

一旦我们导入了完成任务所需的所有必要的库，我们就可以继续添加各自的路径，并在存储图像的目录中找到图像的总数。为了执行这个操作，我们将利用 `glob` 库并计算 `.jpg` 格式在我们的图像目录。如果路径不同于您正在使用的特定系统，请随意更改。

```py
image_path = "Images/"
images = glob(image_path + "*.jpg")
len(images)
```

### 输出

```py
8091 
```

### 可视化数据

在下面的块中，我们将可视化一个小的数据样本（大约五个图像），以了解我们在该数据集中处理的图像类型。`matplotlib` 库用于绘制这些图像，而计算机视觉 `OpenCV` 库用于读取图像，然后将它们从默认的 BGR 格式转换为 RGB 格式。

```py
for i in range(5):
    plt.figure()
    image = cv2.imread(images[i])
    image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
    plt.imshow(image)
```

![](img/92e7e42b4c61b7a5a3a7886fb76189bf.png)

2 sample images from the Flickr datasets, converted to RGB format.

这是通过运行以下代码可以看到的前两个图像。运行代码块后，您可以看到另外三个图像。[整个 Jupyter 笔记本可以在这里找到](https://github.com/gradient-ai/Image_Captioning_TF_Keras/blob/main/Image%20Captioning.ipynb)。请随意查看提供的笔记本中的完整代码和可视化效果，看看其他三个图像是什么样子的。

### 数据预处理

现在，我们已经对我们的可视化效果和我们正在处理的图像类型有了一个简单的概念，是时候预处理标题了。让我们创建一个函数来加载适当的文件，然后相应地查看它们。

```py
# Defining the function to load the captions

def load(filename):
    file = open(filename, 'r')
    text = file.read()
    file.close()
    return text

file = "captions.txt"
info = load(file)
print(info[:484])
```

### 输出

```py
image,caption
1000268201_693b08cb0e.jpg,A child in a pink dress is climbing up a set of stairs in an entry way . 
```

您将收到另外五个输出，但它们与我们当前的目标无关。我们可以看到，每个图像都用逗号与它的特定语句隔开。我们的目标是分离这两个实体。但首先，让我们删除第一行，这是不必要的，也要确保在文本文档的结尾没有空行。将此文件重命名并保存为 `captions1.txt`。这样做是为了确保万一我们犯了错误，我们可以用初始的 `captions.txt` 重新执行这些步骤。保存预处理数据的副本通常也是一种好的做法。现在让我们想象一下您的数据应该是什么样子。

```py
# Delete the first line as well as the last empty line and then rename the file as captions1.txt

file = "captions1.txt"
info = load(file)
print(info[:470])
```

### 输出

```py
1000268201_693b08cb0e.jpg,A child in a pink dress is climbing up a set of stairs in an entry way . 
```

在下一步中，我们将创建一个字典来存储图像文件及其相应的标题。我们知道每张图片都有五种不同的标题可供选择。因此，我们将定义 `.jpg` 图像作为键，它们各自的五个标题代表这些值。我们将适当地拆分这些值，并将它们存储在一个字典中。下面的函数可以这样写。请注意，我们将所有这些信息存储在 `data` 变量中。

```py
# Creating a function to create a dictionary for the images and their respective captions

def load_captions(info):
    dict_1 = dict()
    count = 0
    for line in info.split('\n'):

        splitter = line.split('.jpg,')
#         print(splitter)
        # The image_code and image_captions are the list of the images with their respective captions
        image_code, image_caption = splitter[0], splitter[1]

        # Create dictionary
        if image_code not in dict_1:
            dict_1[image_code] = list()

        dict_1[image_code].append(image_caption)

    return dict_1

data = load_captions(info)
print(len(data))
```

您可以用下面几行来查看字典的键和值。

```py
list(data.keys())[:5]
```

```py
['1000268201_693b08cb0e',
 '1001773457_577c3a7d70',
 '1002674143_1b742ab4b8',
 '1003163366_44323f5815',
 '1007129816_e794419615'] 
```

```py
data['1000268201_693b08cb0e']
```

```py
['A child in a pink dress is climbing up a set of stairs in an entry way .',
 'A girl going into a wooden building .',
 'A little girl climbing into a wooden playhouse .',
 'A little girl climbing the stairs to her playhouse .',
 'A little girl in a pink dress going into a wooden cabin .'] 
```

我们的下一步是继续进一步预处理数据集，并通过进行一些必要的更改来准备字幕数据。我们将确保每个句子中的所有单词都被转换为小写，因为我们不希望在计算问题时将同一个单词存储为两个独立的向量。我们还将删除长度小于 2 的单词，以确保我们删除了不相关的字符，如单个字母和标点符号。完成此任务的函数和代码编写如下：

```py
# Cleanse and pre-process the data

def cleanse_data(data):
    dict_2 = dict()
    for key, value in data.items():
        for i in range(len(value)):
            lines = ""
            line1 = value[i]
            for j in line1.split():
                if len(j) < 2:
                    continue
                j = j.lower()
                lines += j + " "
            if key not in dict_2:
                dict_2[key] = list()

            dict_2[key].append(lines)

    return dict_2

data2 = cleanse_data(data)
print(len(data2)) 
```

请注意，我们将所有这些重要的清理信息存储在 `data2` 变量中，需要时将在编程部分的其余部分使用该变量。

### 更新词汇和数据

一旦我们完成了文本文件中图像标题的清理和预处理，我们就可以继续创建单词的词汇表，并计算存在的唯一实体的总数。在我们完成构建模型架构之后，我们将更新用于计算和进行预测的唯一单词。让我们看看执行以下任务的代码块。
