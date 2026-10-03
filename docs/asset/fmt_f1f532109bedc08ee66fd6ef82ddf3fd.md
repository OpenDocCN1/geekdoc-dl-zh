

# Python 卷积神经网络(CNN)教程

> 原文：<https://pub.towardsai.net/convolutional-neural-networks-cnns-tutorial-with-python-417c29f0403f?source=collection_archive---------0----------------------->

![](img/0f96eb650f6b81f642cd33c3690279f0.png)

来源: [Pixabay](https://pixabay.com/photos/neural-networks-brain-5321301/)

## [深度学习](https://towardsai.net/p/category/machine-learning/deep-learning)、[编辑](https://towardsai.net/p/category/editorial)、[编程](https://towardsai.net/p/category/programming)

## 关于使用 Python 的卷积神经网络(CNN)的深入教程

最后更新，2021 年 1 月 8 日

**作者:**萨妮娅·帕维斯，[罗伯托·伊里翁多](https://mktg.best/vguzs)

[](https://members.towardsai.net/) [## 加入我们吧↓ |面向人工智能成员|数据驱动的社区

### 加入人工智能，成为会员，你将不仅支持人工智能，但你将有机会…

members.towardsai.net](https://members.towardsai.net/) 

**本教程的代码可在**[**Github**](https://github.com/towardsai/tutorials/tree/master/convolutional-neural-networks-python)**上获得，其完整实现也可在**[**Google Colab**](https://colab.research.google.com/drive/1OLBEe0LwK9DcyzInOSDBmPp_Z5udLyqI?usp=sharing)**上获得。**

## 目录

1. [简介](#124c)
2. [网络架构](#e8a2)
3. [卷积](#a889)
4. [卷积层](#5f95)
5. [汇集层/子采样层](#d143)
6. [跨步](#9deb)
7. [全连接层](#78ff)
8. [非线性层](#48df)
9. [卷积神经网络的 Python 实现](#c55c)
10. [CNN 的超参数](#14b9)
11. [CNN 中的正则化方法](#0703)
12. [结论](#d39a)
13. [资源](#c6be)
14. [参考文献](#ee0b)

> 📚查看我们对[最佳机器学习书籍](https://towardsai.net/p/machine-learning/best-machine-learning-books-free-and-paid-ml-book-recommendations-40c9ab30b0c)的编辑推荐。📚

# 介绍

[**Yann le Cun**](http://yann.lecun.com/)**和 [**Yoshua Bengio**](https://yoshuabengio.org/) 于 1995 年推出卷积神经网络[ [1](https://www.researchgate.net/profile/Yann_Lecun/publication/2453996_Convolutional_Networks_for_Images_Speech_and_Time-Series/links/0deec519dfa2325502000000.pdf) ]，也称为卷积网络或 CNN。CNN 是一种特殊的多层神经网络[ [2](https://doi.org/10.3390/sym12050803) ]，以明显的网格状拓扑结构处理数据。它的网络基础基于一种叫做**卷积**的数学运算。从根本上说，[**机器学习**](https://mld.ai/mldcmu) 算法使用矩阵乘法，但相比之下，CNN 至少在一层中使用卷积来代替矩阵乘法——卷积是一种特殊的线性运算。**

**卷积神经网络(CNN)无疑是最受欢迎的深度学习架构。它们的应用无处不在，包括图像和视频识别、图像分析、推荐系统、自然语言处理、计算接口、金融时间序列以及其他一些应用。**

**生物学发现激发了具有以下标准能力的神经网络的发展:**

**输入→权重→逻辑功能→输出**

**关于 CNN 的基本事实:**

* CNN 是由视觉皮层中的局部敏感和方向选择性神经细胞的发现在神经生物学上驱动的。
* 它们是一个多层神经网络。
* 它们隐含地提取相关特征。
* 它们是一个前馈网络，可以从图像中提取拓扑特征。
* 它们通过最少的预处理直接从像素图像中识别视觉模式。
* 它们惊人地强大，因为它们可以很容易地识别具有极端可变性的模式。例如手写。
* 用一种反向传播算法来训练 CNN。
* CNN 在视觉皮层中具有神经元细胞，构成了 CNN 背后的基础，并监视特定的特征。

## 为什么需要 CNN？

对于图像识别和其他应用，CNN 有几个优点，例如:

* 使用 CNN 的检测对于像由于相机镜头、不同照明条件、不同姿势、部分遮挡的存在、水平和垂直移动等引起的形状变化这样的失真是鲁棒的。
* 它需要更少的内存来处理和执行。
* 很直白，适合训练。通过使用 CNN，我们可以显著减少参数的数量。因此，培训时间也相应减少。

## 卷积神经网络的类型

以下是一些不同类型的 CNN:

* **1D CNN →** 在这种情况下，内核向一个方向移动。1D CNN 的输入和输出数据是二维的。1D CNN 主要用于时间序列。
* **2D CNN →** 在 2D CNN 的领导下，内核向两个方向移动。2D CNN 的输入和输出数据是三维的。我们通常在图像数据问题上使用这个。
* **3D CNN →** 这里，内核向三个方向移动。3D CNN 的输入和输出数据是四维的。工程师在 3D 图像上使用 3D CNNs，如磁共振成像、CT 扫描和其他复杂应用的 DICOM 图像。

# 网络体系结构

CNN 架构由不同层的堆叠开发，这些层通过可微分函数将输入音量转换成输出音量。通常使用几种不同类型的层。

下面是 CNN 中不同层的堆栈:

* 卷积层
* 汇集层
* 全连接层

总之，完整 CNN 层的例子:

![](img/07083099ae9b92aa46816524e260047a.png)

图 1:一个全卷积神经网络(CNN)架构的例子。

CNN 的完整架构:

![](img/772250dd5bb2c696ea29169631bec4fa.png)

图 2:CNN 架构的完整概述。

![](img/c40ea3b557ac82ae4646319c80c29da4.png)

图 3:卷积神经网络如何表现|来源:分解它:关于机器学习的问答[ [5](https://www.google.com/about/main/machine-learning-qa/) ]

**图像处理**是对一幅图像进行操作以获得增强图像或从中提取一些关键信息的过程。有三种不同的方法来执行图像处理:

* 直方图处理。
* 转换函数。
* 卷积。

# 盘旋

卷积是对名为 **f** 和 **g** 的两个函数的数学计算，给出第三个函数 **(f * g)** 。第三个函数揭示了一个函数的形状是如何被另一个函数修改的。它的数学方程式如下:

![](img/f2029bdd36114b2731e34183d94b1a77.png)

图 4:卷积方程。

在了解卷积的概念之前，有必要了解遮罩或滤镜的概念。

![](img/f3b1ffbf508d1f975bb6c74f3b7f3226.png)

图 5:卷积方程。

## 遮罩或滤镜

掩码是一个小矩阵，其值称为权重。一个二维矩阵表示它。它也被称为过滤。它有趣的一点是应该是奇数。否则很难找到面膜的 mid。

![](img/4602ac38323f50720526426057632bf9.png)

图 6:一个数组的掩码。

下面是数组中掩码的代码示例:

```
import numpy as np
import numpy.ma as ma

original_array = np.array([1, 2, 3, -1, 5])
original_array
```

![](img/49d425c2a6ea95e42718205ac278401e.png)

图 7:原始数组。

创建原始数组的掩码:

```
masked = ma.masked_array(original_array, mask=[0, 0, 0, 1, 0])
masked
```

![](img/efd3fdef5f45eef219d16b79a35bd447.png)

图 8:原始数组的掩码。

## 为什么卷积在 CNN 中很重要？

CNN 中的**卷积**循环至关重要，因为它可以在以下情况下处理图像:

* 模糊
* 磨刀
* 边缘检测
* 噪声降低

## 卷积是如何执行的？

执行卷积的步骤如下:

* 水平和垂直翻转遮罩仅一次。
* 将遮罩滑动到图像上。
* 将相似的元素相乘，然后相加。
* 重复上述所有步骤，直到计算出图像的所有值[ [8](https://www.tutorialspoint.com/dip/concept_of_convolution.htm) ]。

![](img/b00f346cd16e16d48ccae94b7bac7007.png)

图 9:卷积特征或激活图或特征图。

按照上述步骤:

面具下方:

![](img/8ccd33b40ec18a1771b63763a4ccee92.png)

图 10:掩模阵列。

水平翻转→

![](img/75e3dcea814b32c0d6cd9db3d456fc1a.png)

图 11:水平翻转蒙版。

垂直翻转→

![](img/d96f9230b8815585cc00ee40b09dfccc.png)

图 12:垂直翻转遮罩。

让我们来看看下面这张图片的尺寸:

![](img/7ad6c94bfe626fe58aa8feec019c0e6d.png)

图 13:图像的尺寸。

现在，为了**计算卷积**,请遵循以下步骤:

* 将遮罩的核心放在图像的每个部分。
* 将类似的元素相乘并相加
* 最后，将结果粘贴到蒙版中心所在的图像元素上。

![](img/3224101f8e29a5e488b90fa9e0113ff4.png)

图 14:图像上的遮罩。

从图 14 中可以看出:

* 绿色框是遮罩，框中的绿色值是遮罩的值
* 蓝框及其值与图像相关

**现在，计算图像的第一个像素↓**

`px1 = (5 * 2) + (4 *4) + (1* 0)`

`px1 = 10+ 16+16+10`

`px1 = 52`

图像第一个像素的结果是 52。因此，根据结果，我们遵循以下步骤:

* 将值 52 放在原始图像的第一个索引处。
* 对图像的每个像素重复此步骤。

# 卷积层

CNN 是具有一些卷积层和一些其他层的神经网络。卷积层有几个执行卷积运算的滤波器。卷积层应用于二维输入，由于其出色的图像分类工作性能而非常著名。它们基于一个小核 **k** 与一个二维输入的离散卷积，这个输入可以是另一个卷积层的输出。卷积层是 CNN [ [9](https://en.wikipedia.org/wiki/Convolutional_neural_network) ]的核心构件。

![](img/0db4339b1aae2da689d06b94f882ba21.png)

图 15:带滤波器的卷积层。

![](img/87146c1cf528f0e53a46da63277139d4.png)

图 16:卷积层。

卷积在所有空间位置上共享相同的参数；然而，传统的矩阵乘法不共享任何参数。

![](img/526559e7c42734a9d14530f045878b9a.png)

图 17:卷积共享相同参数。

在 Keras 中构建卷积图层:

```
from keras.models import Sequential
from keras.layers.convolutional import Conv2D

model = Sequential()
model.add(Conv2D(32, (3, 3), input_shape=(32, 32, 3), padding='same', activation='relu'))
```

以上代码实现的解释:

* 输出将有 **32** 特征地图。
* 内核大小将会是 3x3。
* 输入形状为三通道的 **32x32** 。
* **填充=相同**。这意味着输入需要相同维度的输出。
* 激活指定激活功能。

接下来，使用不同的参数值构建一个卷积层，如下所示:

```
model.add(Conv2D(32, (3, 3), activation='relu', padding='valid')
```

所以，从上面卷积层的代码来看:

* 内核=3X3
* **padding=valid:** 这意味着输出维度可以采用任何形式[ [10](https://github.com/sagar448/Keras-Convolutional-Neural-Network-Python) ]。

# 汇集层/子采样层

基本上，池层用于降低图像的维度。它还用于使用多个过滤器检测图像中的边缘、眼睛、鼻子、角落等。它的功能是减少参数的数量，也减少网络中的空间大小。有两种方法可以实现池化:

* **Max Pooling** :表示矩形邻域内的最大输出。
* **平均池**:表示一个矩形邻域的平均输出。

最常用的池是最大池和平均池。图像的空间尺寸减小了，因为它给出了更少的像素和更少的特征或参数用于进一步的计算。

因此，池层有两个重要目的:

* 随着网络从一个卷积图层移动到下一个卷积图层，要素地图的空间大小不断减小，从而减少了参数的数量。
* 弃牌时逐步识别基本特征(这在最大池中比在平均池中更真实)。

![](img/1c7a3ecc4e48c931fa923b8c0d01b432.png)

图 18:池层中的输入和输出矩阵。

上图显示了一个最大池，带有一个步幅为 2 的 2X2 过滤器。

最大池和平均池的描述如下:

![](img/a669789e1ee672e6dbef1ee3e5136b81.png)

图 19:最大池和平均池。

在 Keras 中实现最大池层，如下所示:

```
model.add(MaxPooling2D(pool_size=(2, 2)))
```

这里，内核大小= 2 x 2

对像素进行二次采样不会改变对象，因此池化可以对像素进行二次采样以使图像变小。

![](img/e9cb7ff51931eb76545f5f2957e6e4c7.png)

图 20:按池进行二次抽样。

# 进展

它是神经网络中的一个组件，主要修改视频和图像的运动。步幅是一个与填充配合使用的参数。例如，如果步幅设置为 1，我们一次移动一个像素或单位。类似地，如果步幅设置为 2，我们移动 2 个单位像素或单位。

本质上，步幅是卷积滤波器经过的像素数量，就像滑动窗口一样，在它刚刚覆盖的所有像素的加权平均值上移动。旧的加权平均值成为下一图层中的要素地图中的一个像素。下一个加权平均值来自一个新的像素集合，它形成了后续图层中的特征图中的下一个像素。

下面是一个 stride 的动画演示:

**1**的步幅:

![](img/2ad292e55c1f6b71004bf86fbbf223f9.png)

图 21:1 的步幅。

**2 的步幅:**

