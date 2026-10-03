

# 用 Python 和 Keras 实现的简单神经网络

> 原文：<https://pyimagesearch.com/2016/09/26/a-simple-neural-network-with-python-and-keras/>

![Image Source](img/594059d5f572046d75dc58033a951dcf.png)

[Image Source](http://cs231n.github.io/neural-networks-1/)

如果你一直在关注这一系列的博客文章，那么你已经知道我是 [Keras](https://keras.io/) 的超级粉丝。

`Keras`是一个超级强大、易于使用的 Python 库，用于构建神经网络和深度学习网络。

在这篇博文的剩余部分，我将演示如何使用 Python 和 Keras 构建一个简单的神经网络，然后将其应用于图像分类任务。

## 用 Python 和 Keras 实现的简单神经网络

为了开始这篇文章，我们将快速回顾一下最常见的神经网络架构——前馈网络。

然后，我们将讨论我们的项目结构，然后编写一些 Python 代码来定义我们的前馈神经网络，并将其具体应用于 [Kaggle Dogs vs. Cats](https://www.kaggle.com/c/dogs-vs-cats/data) 分类挑战。这个挑战的目标是正确分类给定的图像是包含一只*狗*还是一只*猫*。

我们将回顾我们简单的神经网络结构的结果，并讨论改进它的方法。

我们的最后一步将是构建一个测试脚本，它将加载图像并用 OpenCV、Keras 和我们训练好的模型对它们进行分类。

### 前馈神经网络

虽然有许多*许多*不同的神经网络架构，但最常见的架构是 ***前馈网络:***

![Figure 1: An example of a feedforward neural network with 3 input nodes, a hidden layer with 2 nodes, a second hidden layer with 3 nodes, and a final output layer with 2 nodes.](img/f83aa31f3c8bff515280d98dfc35c843.png)

**Figure 1:** An example of a feedforward neural network with 3 input nodes, a hidden layer with 2 nodes, a second hidden layer with 3 nodes, and a final output layer with 2 nodes.

在这种类型的架构中，两个节点之间的连接*仅允许*从层 *i* 中的节点到层 *i + 1* 中的节点(因此术语*前馈*；不允许向后或层间连接)。

此外，层 *i* 中的节点**完全连接到层 *i + 1* 中的节点**。这意味着层 *i* 中的每个节点都连接到层 *i + 1* 中的每个节点。例如，在上图中，第 0 层和第 1 层之间总共有 *2 x 3 = 6* 个连接，这就是术语“完全连接”或简称“FC”的来源。

我们通常使用一个整数序列来快速简洁地描述每一层中节点的数量。

例如，上面的网络是 3-2-3-2 前馈神经网络:

*   **层 0** 包含 3 个输入，我们的![x_{i}](img/b354ced23c56d153aec748d5ed03991a.png "x_{i}")值。这些可以是原始像素亮度或来自特征向量的条目。

*   **层 1 和 2** 为 ***隐藏层*** ，分别包含 2 和 3 个节点。

*   **层 3** 是 ***输出层*** 或 ***可见层***——这是我们从我们的网络中获得整体输出分类的地方。输出层通常具有与类标签一样多的节点；每个潜在输出一个节点。在我们的 Kaggle Dogs vs. Cats 示例中，我们有两个输出节点——一个用于“dog ”,另一个用于“cat”。

### 项目目录结构

[![](img/ff389ed3fd8b4610dbdead1a93a9ac1c.png)](https://pyimagesearch.com/wp-content/uploads/2016/09/simple_neural_network_kaggle_dogscats.jpg)

**Figure 2:** The Kaggle Dogs vs. Cats dataset is used in our simple neural network with Keras.

在我们开始之前，前往这篇博文的 ***【下载】*** 部分，下载文件和数据。从这里开始，你将能够跟随我们学习今天的例子。

一旦你的压缩文件被下载，解压文件。

在目录中，让我们运行带有两个[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)的`tree`命令来列出我们的项目结构:

```py
$ tree --filelimit 10 --dirsfirst
.
├── kaggle_dogs_vs_cats
│ └── train [25000 entries exceeds filelimit, not opening dir]
├── test_images [50 entries exceeds filelimit, not opening dir]
├── output
│ └── simple_neural_network.hdf5
├── simple_neural_network.py
└── test_network.py

4 directories, 4 files
```

第一个命令行参数很重要，因为它可以防止`tree`显示所有的图像文件，使我们的终端变得混乱。

Kaggle Dogs vs. Cats 数据集在相关目录(`kaggle_dogs_vs_cats`)中。所有 25，000 张图像都包含在`train`子目录中。这些数据来自 Kaggle 上的`train.zip` [数据集。](https://www.kaggle.com/c/dogs-vs-cats/data)

我还在他们的网站上放了 50 个 Kaggle `test1.zip`的样品。

`output`目录包含我们的序列化模型，我们将在第一个脚本的底部用 Keras 生成该模型。

在接下来的章节中，我们将回顾两个 Python 脚本，`simple_neural_network.py`和`test_network.py`。

### 用 Python 和 Keras 实现我们自己的神经网络

既然我们已经了解了前馈神经网络的基础，让我们使用 Python 和 Keras 实现一个用于图像分类的前馈神经网络。

首先，您需要遵循适用于您的系统的教程来安装 TensorFlow 和 Keras:

*   [用 Python 为深度学习配置 Ubuntu](https://pyimagesearch.com/2017/09/25/configuring-ubuntu-for-deep-learning-with-python/)

*   [用 Python 设置 Ubuntu 16.04 + CUDA + GPU 进行深度学习](https://pyimagesearch.com/2017/09/27/setting-up-ubuntu-16-04-cuda-gpu-for-deep-learning-with-python/)

*   [用 Python 配置 macOS 进行深度学习](https://pyimagesearch.com/2017/09/29/macos-for-deep-learning-with-python-tensorflow-and-keras/)

***注意:**一个 GPU 是**而不是今天的博文所需要的**——你的笔记本电脑可以轻松运行这个非常基本的网络。也就是说，一般来说，我不建议使用笔记本电脑进行深度学习。笔记本电脑是为了提高工作效率，而不是处理许多深度学习活动所需的 TB 级数据集。我推荐[亚马逊 AWS 用我预配置的 AMI](https://pyimagesearch.com/2017/09/20/pre-configured-amazon-aws-deep-learning-ami-with-python/) 或者[微软的 DSVM](https://pyimagesearch.com/2018/03/21/my-review-of-microsofts-deep-learning-virtual-machine/) 。这两个环境都在不到 5 分钟的时间内准备就绪。*

从那里，打开一个新文件，命名为`simple_neural_network.py`，我们将得到编码:

```py
# import the necessary packages
from sklearn.preprocessing import LabelEncoder
from sklearn.model_selection import train_test_split
from keras.models import Sequential
from keras.layers import Activation
from keras.optimizers import SGD
from keras.layers import Dense
from keras.utils import np_utils
from imutils import paths
import numpy as np
import argparse
import cv2
import os
```

我们从导入所需的 Python 包开始。我们将使用大量 scikit-learn 实现以及 Keras 层和激活函数。如果您还没有为 Keras 配置开发环境，[请参见这篇博文](https://pyimagesearch.com/2016/07/18/installing-keras-for-deep-learning/)。

我们还将使用 [imutils](https://github.com/jrosebr1/imutils) ，这是我个人的 OpenCV 便利函数库。如果您的系统上尚未安装`imutils`，您可以通过`pip`进行安装:

```py
$ pip install imutils
```

接下来，让我们定义一个方法来接受和成像并描述它。在[之前的教程](https://pyimagesearch.com/2016/08/08/k-nn-classifier-for-image-classification/)中，我们已经从图像中提取了颜色直方图，并使用这些分布来表征图像的内容。

这一次，让我们使用原始像素强度。为了实现这一点，我们定义了`image_to_feature_vector`函数，该函数接受一个输入`image`，并将其大小调整为一个固定的`size`，忽略纵横比:

```py
def image_to_feature_vector(image, size=(32, 32)):
	# resize the image to a fixed size, then flatten the image into
	# a list of raw pixel intensities
	return cv2.resize(image, size).flatten()
```

我们将`image`的大小调整为固定的空间维度，以确保输入数据集中的每个图像都具有相同的“特征向量”大小。这是利用我们的神经网络时的一个要求——每个图像必须用一个向量来表示。

在这种情况下，我们将图像的大小调整为 32 x 32 像素，然后将 32 x 32 x 3 像素的 T2 图像(其中我们有三个通道，分别用于红色、绿色和蓝色通道)展平成一个 3072-d 特征向量。

下一个代码块处理对命令行参数的解析，并负责一些初始化工作:

```py
# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-d", "--dataset", required=True,
	help="path to input dataset")
ap.add_argument("-m", "--model", required=True,
	help="path to output model file")
args = vars(ap.parse_args())

# grab the list of images that we'll be describing
print("[INFO] describing images...")
imagePaths = list(paths.list_images(args["dataset"]))

# initialize the data matrix and labels list
data = []
labels = []
```

这里我们只需要一个开关`--dataset`，它是包含 Kaggle Dogs vs. Cats 图片的输入目录的路径。这个数据集可以从官方的[卡格狗对猫比赛页面](https://www.kaggle.com/c/dogs-vs-cats/data)下载。

**第 30 行**获取驻留在磁盘上的图像的路径。然后，我们分别在第 33 行**和第 34 行**初始化`data`和`labels`列表。

现在我们有了`imagePaths`，我们可以逐个循环它们，从磁盘加载它们，将图像转换成特征向量，并更新`data`和`labels`列表:

```py
# loop over the input images
for (i, imagePath) in enumerate(imagePaths):
	# load the image and extract the class label (assuming that our
	# path as the format: /path/to/dataset/{class}.{image_num}.jpg
	image = cv2.imread(imagePath)
	label = imagePath.split(os.path.sep)[-1].split(".")[0]

	# construct a feature vector raw pixel intensities, then update
	# the data matrix and labels list
	features = image_to_feature_vector(image)
	data.append(features)
	labels.append(label)

	# show an update every 1,000 images
	if i > 0 and i % 1000 == 0:
		print("[INFO] processed {}/{}".format(i, len(imagePaths)))
```

`data`列表现在包含我们数据集中每个图像的展平的 *32 x 32 x 3 = 3，072-d* 表示。然而，在我们可以训练我们的神经网络之前，我们首先需要执行一些预处理:

```py
# encode the labels, converting them from strings to integers
le = LabelEncoder()
labels = le.fit_transform(labels)

# scale the input image pixels to the range [0, 1], then transform
# the labels into vectors in the range [0, num_classes] -- this
# generates a vector for each label where the index of the label
# is set to `1` and all other entries to `0`
data = np.array(data) / 255.0
labels = np_utils.to_categorical(labels, 2)

# partition the data into training and testing splits, using 75%
# of the data for training and the remaining 25% for testing
print("[INFO] constructing training/testing split...")
(trainData, testData, trainLabels, testLabels) = train_test_split(
	data, labels, test_size=0.25, random_state=42)
```

**第 61 行和第 62 行**处理将输入数据缩放到范围*【0，1】*，随后将`labels`从一组整数转换为一组向量(这是我们在训练神经网络时将应用的交叉熵损失函数的要求)。

然后，我们在第 67 行**和第 68 行**构建我们的训练和测试分割，使用 75%的数据进行训练，剩余的 25%用于测试。

关于数据预处理阶段更详细的回顾，[请看这篇博文](https://pyimagesearch.com/2016/08/01/lenet-convolutional-neural-network-in-python/)。

我们现在准备使用 Keras 定义我们的神经网络:

