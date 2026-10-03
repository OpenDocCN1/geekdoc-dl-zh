
# 用于图像分类的 k-NN 分类器

> 原文：<https://pyimagesearch.com/2016/08/08/k-nn-classifier-for-image-classification/>

![knn_classifier_header](img/b541d6fb1b2bec8c3d47792c6b41f61f.png)

现在我们已经在 LeNet 上的上周博客文章[中领略了深度学习和卷积神经网络，我们将后退一步，开始更深入地研究图像分类背景下的机器学习。](https://pyimagesearch.com/2016/08/01/lenet-convolutional-neural-network-in-python/)

首先，我们将回顾 k-最近邻（k-NN）分类器，可以说是最简单、最容易理解的机器学习算法。**事实上，k-NN 是*如此简单的*，它根本不执行任何“学习”！**

在这篇博文的剩余部分，我将详细说明 k-NN 分类器是如何工作的。然后，我们将 k-NN 应用于 [Kaggle Dogs vs. Cats 数据集](https://www.kaggle.com/c/dogs-vs-cats/data)，这是来自微软的 [Asirra 数据集的子集。](http://research.microsoft.com/en-us/um/redmond/projects/asirra/)

顾名思义，狗与猫数据集的目标是对给定图像是否包含一只*狗*或一只*猫*进行分类。我们将在未来的博客文章中大量使用这个数据集*（原因我将在本教程稍后解释），所以请确保你现在花时间通读这篇文章并熟悉这个数据集。*

说了这么多，***让我们开始实现用于图像分类的 k-NN，以识别图像中的狗和猫！***

## 用于图像分类的 k-NN 分类器

在上周第一次体验了卷积神经网络的[之后，你可能会觉得我们今天讨论 k-NN 是在向*倒退*一大步。](https://pyimagesearch.com/2016/08/01/lenet-convolutional-neural-network-in-python/)

怎么回事？

好吧，是这样的。

我曾经写过一篇关于[摆脱深度学习潮流并获得一些观点](https://pyimagesearch.com/2014/06/09/get-deep-learning-bandwagon-get-perspective/)的（有争议的）博文。尽管标题令人反感，但这篇文章的总主题围绕着机器学习历史的各种趋势，如神经网络（以及神经网络的研究如何在 70-80 年代几乎消亡）、支持向量机和集成方法。

当这些方法中的每一种被引入时，研究人员和从业者都配备了新的、强大的技术——实质上，他们得到了一把锤子，每个问题看起来都像一个钉子，而在现实中，他们需要的只是简单地转动几下菲利普头来解决特定的问题。

我有消息告诉你：**深度学习也没什么不同。**

去参加绝大多数流行的机器学习和计算机视觉会议，看看最近的出版物列表。最重要的主题是什么？

*深度学习。*

然后，跳上与计算机视觉和机器学习相关的大型 LinkedIn 群。很多人在问什么？

*如何将深度学习应用于他们的数据集。*

在那之后，去看看流行的计算机科学分支，比如 [/r/machinelearning](https://www.reddit.com/r/machinelearning)。有哪些教程是最被一致看好的？

*你猜对了：深度学习。*

这是底线：

**是的，我会在这个博客上教你关于深度学习和卷积神经网络的知识——*但是你会明白深度学习只是一种工具，就像任何其他工具一样，使用它有一个*正确的*和*错误的*时间。***

正因为如此，在我们走得太远之前，了解机器学习的基础知识对我们来说很重要。在接下来的几周里，我将讨论机器学习和神经网络的基础知识，最终建立深度学习（在这里你将能够更多地欣赏这些算法的内部工作方式）。

### Kaggle 狗对猫数据集

狗对猫的数据集实际上是几年前的一个 Kaggle 挑战赛的一部分。这个挑战本身很简单：*给定一张图片，预测它是包含一只狗还是一只猫：*

![Figure 4: Examples from the Kaggle Dogs vs. Cats dataset.](img/216738fb02e479fccc6e859c18d355b0.png)

**Figure 1:** Examples from the Kaggle Dogs vs. Cats dataset.

很简单，但是如果你了解图像分类，你就会明白：

*   视点变化
*   标度变化
*   变形
*   闭塞
*   背景杂斑
*   类内变异

这个问题比表面上看起来要困难得多。

通过简单的随机猜测，**你应该可以达到 50% 的准确率**（因为只有两个类别标签）。一个机器学习算法将需要获得 > 50% 的准确性，以证明它事实上已经“学习”了一些东西（或在数据中发现了一个潜在的模式）。

**就我个人而言，我喜欢狗与猫的挑战，*尤其是教授深度学习的*。**

为什么？

数据集简单到足以让你晕头转向——只有两个类：*【狗】*或*【猫】*。

然而，数据集的大小很好，在训练数据中包含 *25,000* 张图像。这意味着你有足够的数据从头开始训练数据饥渴的卷积神经网络。

在未来的博客文章中，我们会大量使用这个数据集。为了您的方便，我实际上已经将它包含在这篇博文的 ***【下载】*** 部分，所以在您继续之前，请向下滚动以获取代码+数据。

### 项目结构

一旦你下载了这篇博文的归档文件，把它解压到一个方便的地方。从这里我们来看一下项目目录结构：

```py
$ tree --filelimit 10
.
├── kaggle_dogs_vs_cats
│   └── train [25000 entries exceeds filelimit, not opening dir]
└── knn_classifier.py

2 directories, 1 file
```

Kaggle 数据集包含在`kaggle_dogs_vs_cats/train`目录中（它来自 [Kaggle 网页](https://www.kaggle.com/c/dogs-vs-cats/data)上的`train.zip`）。

我们今天将回顾一个 Python 脚本— `knn_classifier.py`。该文件将加载数据集，建立并运行 K-NN 分类器，并打印出评估指标。

### k-NN 分类器是如何工作的？

[k 近邻](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm)分类器是*到目前为止*最简单的机器学习/图像分类算法。事实上，*非常简单*，它实际上并没有“学习”任何东西。

在内部，这种算法简单地依赖于特征向量之间的距离，[很像构建一个图像搜索引擎](https://pyimagesearch.com/2014/12/01/complete-guide-building-image-search-engine-python-opencv/)——只是这一次，我们有了与每张图像相关联的*标签*，因此我们可以预测并返回该图像的实际*类别*。

简单来说，k-NN 算法通过在 ***k 个最接近的例子中找到*个最常见的类*来对未知数据点进行分类。**T5*k*最接近的例子中的每个数据点进行投票，得票最多的类别获胜！*

或者，说白了：*“告诉我你的邻居是谁，我就知道你是谁”*

为了形象化这一点，看一下下面的玩具示例，我沿着 *x 轴*绘制了动物的“蓬松度”，并在 *y 轴*绘制了它们皮毛的亮度：

![Figure 2: Plotting the fluffiness of animals along the x-axis and the lightness of their coat on the y-axis.](img/750081126c327c3efbf625e9374767fb.png)

**Figure 2:** Plotting the fluffiness of animals along the *x-axis* and the lightness of their coat on the *y-axis*.

这里我们可以看到有两类图像，每个类别中的每个数据点在一个 *n-* 维空间中相对紧密地组合在一起。我们的狗往往有深色的皮毛，不是很蓬松，而我们的猫有非常浅色的皮毛，非常蓬松。

这意味着*红色圆圈*中的两个数据点之间的距离*比*红色圆圈*中的数据点和*蓝色圆圈*中的数据点之间的距离*小得多。

为了应用 k-最近邻分类，我们需要定义一个[距离度量或相似性函数](https://pyimagesearch.com/2014/02/17/building-an-image-search-engine-defining-your-similarity-metric-step-3-of-4/)。常见的选择包括[欧几里德距离](https://en.wikipedia.org/wiki/Euclidean_distance)：

![Figure 2: The Euclidean distance.](img/5b060e7529600586af0c228c7aee9619.png)

**Figure 3:** The Euclidean distance.

以及[曼哈顿/城市街区距离](https://en.wikipedia.org/wiki/Taxicab_geometry)：

![Figure 3: The Manhattan/city block distance.](img/886e395460ff6d78d805c7590a3f02db.png)

**Figure 4:** The Manhattan/city block distance.

根据您的数据类型，可以使用其他距离度量/相似性函数（卡方距离通常用于分布[即直方图]）。在今天的博文中，为了简单起见，我们将使用欧几里德距离来比较图像的相似性。

### 用 Python 实现 k-NN 图像分类

既然我们已经讨论了 k-NN 算法是什么，以及我们要将它应用到什么数据集，那么让我们编写一些代码来使用 k-NN 实际执行图像分类。

打开一个新文件，命名为`knn_classifier.py`，让我们开始编码：

```py
# import the necessary packages
from sklearn.neighbors import KNeighborsClassifier
from sklearn.model_selection import train_test_split
from imutils import paths
import numpy as np
import argparse
import imutils
import cv2
import os
```

我们从第 2-9 行开始，导入我们需要的 Python 包。如果你还没有安装 [scikit-learn 库](http://scikit-learn.org/stable/)，那么你会希望[按照这些说明](http://scikit-learn.org/stable/install.html)现在就安装它。

***注：** 此博文已更新为兼容未来`scikit-learn==0.20`其中`sklearn.cross_validation`已被`sklearn.model_selection`取代。*

其次，我们将使用 [imutils 库](https://github.com/jrosebr1/imutils)，这是我创建的一个包，用来存储常见的计算机视觉处理函数。如果您还没有安装`imutils`，您现在就想安装：

```py
$ pip install imutils
```

接下来，我们将定义两种方法来获取输入图像并将其转换为[特征向量](https://pyimagesearch.com/2014/03/03/charizard-explains-describe-quantify-image-using-feature-vectors/)，或者量化图像内容的数字列表。第一种方法如下图所示：

```py
def image_to_feature_vector(image, size=(32, 32)):
    # resize the image to a fixed size, then flatten the image into
    # a list of raw pixel intensities
    return cv2.resize(image, size).flatten()
```

`image_to_feature_vector`方法是一个非常简单的函数，它简单地获取一个输入`image`并将其调整为固定的宽度和高度（`size`），然后将 RGB 像素亮度展平为一个数字列表。

这意味着我们的输入`image`将被缩小到*32×32*像素，并且分别给每个红色、绿色和蓝色分量三个通道，我们的输出“特征向量”将是一列*32×32×3 = 3072 个*数字。

严格地说，`image_to_feature_vector`的输出不是真正的“特征向量”，因为我们倾向于将“特征”和“描述符”视为图像内容的抽象量化。

此外，利用原始像素强度作为机器学习算法的输入往往会产生很差的结果，即使是旋转、平移、视点、比例等的小变化，能否*显著*影响图像本身（从而影响你的输出特征表示）。

***注：** 正如我们将在后面的教程中发现的，卷积神经网络使用原始像素强度作为输入获得了惊人的结果——但这是因为它们**在训练过程中学习了**一组强大的鉴别过滤器。*

然后我们定义第二个方法，这个方法叫做`extract_color_histogram`：

```py
def extract_color_histogram(image, bins=(8, 8, 8)):
    # extract a 3D color histogram from the HSV color space using
    # the supplied number of `bins` per channel
    hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)
    hist = cv2.calcHist([hsv], [0, 1, 2], None, bins,
        [0, 180, 0, 256, 0, 256])

    # handle normalizing the histogram if we are using OpenCV 2.4.X
    if imutils.is_cv2():
        hist = cv2.normalize(hist)

    # otherwise, perform "in place" normalization in OpenCV 3 (I
    # personally hate the way this is done
    else:
        cv2.normalize(hist, hist)

    # return the flattened histogram as the feature vector
    return hist.flatten()
```

顾名思义，这个函数接受一个输入`image`并构建一个颜色直方图来描述图像的颜色分布。

首先，我们将第 19 行的`image`转换到 HSV 色彩空间。然后我们应用`cv2.calcHist`函数来计算`image`（**行 20 和 21**）的 3D 颜色直方图。你可以在这篇文章中阅读更多关于[计算颜色直方图的内容](https://pyimagesearch.com/2014/01/22/clever-girl-a-guide-to-utilizing-color-histograms-for-computer-vision-and-image-search-engines/)。您可能还会对[将颜色直方图应用于图像搜索引擎](https://pyimagesearch.com/2014/12/01/complete-guide-building-image-search-engine-python-opencv/)以及[如何比较颜色直方图的相似性](https://pyimagesearch.com/2014/07/14/3-ways-compare-histograms-using-opencv-python/)感兴趣。

给定我们计算出的`hist`，然后我们将其规范化，注意使用基于 OpenCV 版本的适当的`cv2.normalize`函数签名（**第 24-30 行**）。

给定分别用于色调、饱和度和值通道的 *8 个面元*，我们的最终特征向量的大小为*8×8×8 = 512*，因此我们的图像由 *512-d* 特征向量表征。

接下来，让我们解析我们的命令行参数：

```py
# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-d", "--dataset", required=True,
    help="path to input dataset")
ap.add_argument("-k", "--neighbors", type=int, default=1,
    help="# of nearest neighbors for classification")
ap.add_argument("-j", "--jobs", type=int, default=-1,
    help="# of jobs for k-NN distance (-1 uses all available cores)")
args = vars(ap.parse_args())
```

我们只需要一个命令行参数，后面跟着两个可选参数，下面详细介绍了每个参数：

*   `--dataset`：这是我们输入的 Kaggle 狗对猫数据集目录的路径。
*   `--neighbors`：这里我们可以提供给定数据点分类时考虑的最近邻的数量。我们将这个值默认为*一个*，这意味着图像将通过在一个*n*–*维*空间中找到其最近的邻居来分类，然后取最近图像的标签。在下周的帖子中，我将演示如何自动调优 *k* 以获得最佳精度。
