
# Keras 图像数据生成器和数据扩充

> 原文：<https://pyimagesearch.com/2019/07/08/keras-imagedatagenerator-and-data-augmentation/>

[![](img/fadfbce9068de8ed2f9479ce2f2af409.png)](https://pyimagesearch.com/wp-content/uploads/2019/07/keras_data_augmentation_header.png)

在今天的教程中，您将学习如何使用 Keras 的 `ImageDataGenerator` 类来执行数据扩充。我还将消除围绕什么是数据增强、我们为什么使用数据增强以及它做什么/不做什么的常见困惑。

知道我要写一篇关于数据扩充的教程，两个周末前我决定找点乐子，故意在我的 [Twitter feed](https://twitter.com/PyImageSearch/status/1142765698575413248) 上发布一个*半恶作剧问题*。

问题很简单— **数据增强能做以下哪些事情？**

1. 添加更多培训数据
2. 替换培训数据
3. 两者都有吗
4. 我不知道

结果如下：

[![](img/d96e075f6f078ac41f5e4ff11011527d.png)](https://pyimagesearch.com/wp-content/uploads/2019/07/keras_data_augmentation_poll.png)

**Figure 1:** My [**@PyImageSearch**](https://twitter.com/pyimagesearch) [twitter poll](https://twitter.com/PyImageSearch/status/1142765698575413248) on the concept of Data Augmentation.

只有 5%的受访者“正确”回答了这个问题（至少如果你使用的是 Keras 的 `ImageDataGenerator` 类）。

同样，这是一个棘手的问题，因此这并不是一个公平的评估，但事情是这样的：

虽然单词*“augment”*的意思是使某物“更大”或“增加”某物（在本例中是数据），但 Keras `ImageDataGenerator` 类*实际上是通过以下方式工作的：*

1. 接受一批用于训练的图像。
2. 取这一批并对这一批中的每个图像应用一系列随机变换（包括随机旋转、调整大小、剪切等）。
3. 用新的、随机转换的批次替换原始批次。
4. 在这个随机转换的批次上训练 CNN（即原始数据*本身*是*而不是*用于训练）。

没错——**Keras `ImageDataGenerator` 类是*而不是*一个“加法”运算。**它不是获取原始数据，对其进行随机转换，然后返回*原始数据和转换后的数据。*

**相反，`ImageDataGenerator` 接受原始数据，对其进行随机转换，并只向*返回*新的转换后的数据。**

但还记得我说过这是个棘手的问题吗？

*从技术上来说*，所有的答案都是正确的——**但是你知道一个给定的数据增强定义是否正确的唯一方法是通过它的应用环境。**

我将帮助您澄清一些关于数据扩充的困惑（并为您提供成功应用它所需的背景）。

在今天的剩余教程中，您将：

* 了解三种类型的数据扩充。
* 消除你对数据扩充的任何困惑。
* 了解如何使用 Keras 和 `ImageDataGenerator` 类应用数据扩充。

**要了解更多关于数据增强的信息，包括使用 Keras 的 `ImageDataGenerator` 类，*请继续阅读！***

## Keras 图像数据生成器和数据扩充

***2020-06-04 更新：** 此博文现已兼容 TensorFlow 2+！*

我们将从讨论数据扩充和我们为什么使用它开始本教程。

然后，我将介绍在训练深度神经网络时您将看到的三种类型的数据增强：

1. 通过数据扩充生成数据集和扩展数据（不太常见）
2. 就地/动态数据扩充（最常见）
3. 组合数据集生成和就地扩充

从那以后，我将教您如何使用 Keras 的 `ImageDataGenerator` 类将数据扩充应用到您自己的数据集（使用所有三种方法）。

### 什么是数据增强？

数据扩充包括一系列技术，用于通过应用随机抖动和扰动（但同时确保数据的类别标签不变）从原始样本生成“新”训练样本。

**我们应用数据扩充的目标是提高模型的概化能力。**

假设我们的网络不断看到输入数据的新的、稍微修改的版本，网络能够学习更健壮的特征。

在测试时，我们不应用数据扩充，而是简单地在未修改的测试数据上评估我们的训练网络——在大多数情况下，您会看到测试准确性的提高，也许是以训练准确性的轻微下降为代价。

#### 一个简单的数据扩充示例

[![](img/f149a53f32fa7cfefe06168e0d3f24c4.png)](https://pyimagesearch.com/wp-content/uploads/2019/07/keras_data_augmentation_jitter.png)

**Figure 2:** ***Left：*** A sample of 250 data points that follow a normal distribution exactly. ***Right：*** Adding a small amount of random “jitter” to the distribution. This type of data augmentation increases the generalizability of our networks.

让我们考虑均值和单位方差为零的正态分布的**图 2**（*左*）。

在这些数据上训练一个机器学习模型可能会导致我们精确地模拟分布*——然而，在现实世界的应用中，数据很少遵循这样一个漂亮、整洁的分布。*

*相反，为了增加我们分类器的泛化能力，我们可以首先通过添加一些随机值 ![\epsilon](img/45334ee8666ba29e99721105b54223ad.png "\epsilon") 来随机抖动分布中的点，这些值是从随机分布（*右*）中抽取的。*

我们的图仍然遵循一个近似的正态分布，但是它不像左边的那样是一个完美的 T2 分布。

根据这种修改的、扩充的数据训练的模型更有可能推广到不包括在训练集中的示例数据点。

#### 计算机视觉和数据增强

[![](img/256f033eed4b496d6b284270ead23542.png)](https://pyimagesearch.com/wp-content/uploads/2019/07/keras_data_augmentation_random_adjustments.jpg)

**Figure 3:** In computer vision, data augmentation performs random manipulations on images. It is typically applied in three scenarios discussed in this blog post.

在计算机视觉的背景下，数据扩充自然地有助于它自己。

例如，我们可以通过应用简单的几何变换从原始图像中获得增强数据，例如随机：

1. 翻译
2. 旋转
3. 规模的变化
4. 剪羊毛
5. 水平（在某些情况下，垂直）翻转

对输入图像应用（少量）变换会略微改变其外观，但它*不会*改变类别标签——从而使数据增强成为应用于计算机视觉任务的非常自然、简单的方法。

### 三种类型的数据扩充

在计算机视觉应用的背景下应用深度学习时，您可能会遇到三种类型的数据增强。

**数据扩充的确切定义是“正确的”，*完全取决于*你的项目/一组实验的背景。**

花时间仔细阅读这一部分*，因为我看到许多深度学习从业者混淆了数据增强做什么和不做什么。*

#### 类型 1：数据集生成和扩展现有数据集（不太常见）

[![](img/705b6e61bff1aa427c32d818ac67d446.png)](https://pyimagesearch.com/wp-content/uploads/2019/07/keras_data_augmentation_dataset_generation.png)

**Figure 4:** **Type #1** of data augmentation consists of dataset generation/dataset expansion. This is a less common form of data augmentation.

第一种类型的数据扩充是我所说的**数据集生成**或**数据集扩展**。

正如你所知，机器学习模型，尤其是神经网络，可能需要相当多的训练数据— **但是如果你一开始就没有太多的训练数据，那该怎么办呢？**

让我们来看看最简单的情况，您只有*一张图像*，并且您想要应用数据扩充来创建一个完整的图像数据集，所有这些都基于那一张图像。

要完成这项任务，您需要：

1. 从磁盘加载原始输入图像。
2. 通过一系列随机平移、旋转等随机变换原始图像。
3. 将转换后的图像写回磁盘。
4. 总共重复步骤 2 和 3 N 次。

执行此过程后，您将拥有一个目录，其中包含随机转换的“新”图像，您可以使用这些图像进行训练，所有这些都基于单个输入图像。

当然，这是一个非常简单的例子。

你很可能有不止一张图片——你可能有 10 张或 100 张图片，现在你的目标是将这个较小的集合变成 1000 张图片用于训练。

在这些情况下，数据集扩展和数据集生成可能值得探索。

但是这种方法有一个问题——我们并没有增加模型的泛化能力。

是的，我们通过生成额外的示例增加了我们的训练数据，但所有这些示例都基于一个*超小型*数据集。

请记住，我们的神经网络的好坏取决于它接受训练的数据。

**我们*不能*期望在少量数据上训练一个神经网络，然后期望它推广到它*从未*训练过并且从未见过的数据。**

如果您发现自己正在认真考虑数据集生成和数据集扩展，您应该后退一步，转而花时间收集额外的数据或研究**行为克隆**的方法（然后应用下面的*“组合数据集生成和就地增强”*部分中涵盖的数据增强类型）。

#### 类型 2：就地/动态数据扩充（最常见）

[![](img/cd75d6dc0056fb7f96dc2de67e807a69.png)](https://pyimagesearch.com/wp-content/uploads/2019/07/keras_data_augmentation_in_place.png)

**Figure 5:** **Type #2** of data augmentation consists of on-the-fly image batch manipulations. This is the most common form of data augmentation with Keras.

第二种类型的数据增强被称为**就地数据增强**或**动态数据增强**。这种类型的数据扩充是 Keras 的 `ImageDataGenerator` 类实现的。

使用这种类型的数据增强，我们希望确保我们的网络在接受训练时，在每个时期都能看到我们数据的新变化。

**图 5** 展示了应用就地数据扩充的过程：

1. **步骤 #1：** 一批输入图像被呈现给 `ImageDataGenerator`。
2. **步骤 #2：** `ImageDataGenerator` 通过一系列的随机平移、旋转等变换批中的每个图像。
3. **步骤 #3：** 然后将随机转换的批处理返回给调用函数。

**我想提醒你注意两点：**

1. `ImageDataGenerator` 是*而不是*返回原始数据和转换后的数据— ***该类只返回随机转换后的数据。***
2. 我们称之为“就地”和“实时”数据增强，因为**这种增强是在训练时间** 完成的*（即，我们不是提前/在训练之前生成这些例子）。*

当我们的模型被训练时，我们可以把我们的 `ImageDataGenerator` 类想象成“截取”原始数据，随机转换它，然后返回给神经网络进行训练，*而神经网络一直不知道数据被修改了！*

我在 PyImageSearch 博客上写过以前的教程，读者认为 Keras 的 `ImageDataGenerator` 类是一个“加法运算”，类似于下图（不正确）：

[![](img/94c2af3101e6c97def2685e79d11d588.png)](https://pyimagesearch.com/wp-content/uploads/2019/07/keras_data_augmentation_incorrect.png)

**Figure 6:** How Keras data augmentation does **not** work.

在上图中，`ImageDataGenerator` 接受一批输入图像，随机转换该批图像，然后返回原始图像和修改后的数据— **，这是*而不是* Keras `ImageDataGenerator` 所做的。相反，`ImageDataGenerator` 类将返回*随机转换的数据。***

当我向读者解释这个概念时，下一个问题通常是：

> 但是艾利安，原始的训练数据呢？为什么不用？原来的训练数据不是对训练还有用吗？

**请记住，本节描述的数据增强技术的*整点*是为了确保网络在每个时期都能看到以前*从未“见过”的“新”图像。***

如果我们在每一批中包括原始训练数据和扩充数据，那么网络将多次“看到”原始训练数据，实际上违背了目的。其次，回想一下，数据扩充的总体目标是增加模型的可推广性。

为了实现这个目标，我们用随机转换的、扩充的数据“替换”训练数据。

在实践中，这导致模型在我们的验证/测试数据上表现更好，但在我们的训练数据上表现稍差（由于随机转换引起的数据变化）。

在本教程的后面，您将学习如何使用 Keras `ImageDataGenerator` 类。

#### 类型 3：结合数据集生成和就地扩充

最后一种数据扩充寻求将*数据集生成*和就地扩充结合起来——在执行**行为克隆**时，您可能会看到这种类型的数据扩充。

行为克隆的一个很好的例子可以在自动驾驶汽车应用中看到。

创建自动驾驶汽车数据集可能非常耗时且昂贵——解决这个问题的一个方法是使用视频游戏和汽车驾驶模拟器。

视频游戏图形已经变得如此栩栩如生，以至于现在可以将它们用作训练数据。

因此，您可以不驾驶*实际的*车辆，而是：

* 玩电子游戏
* 写一个玩电子游戏的程序
* 使用视频游戏的底层渲染引擎

**…生成可用于训练的实际数据。**

一旦获得了训练数据，您就可以返回并对通过模拟收集的数据应用类型 2 数据扩充（即就地/即时数据扩充）。

### 配置您的开发环境

要针对本教程配置您的系统，我首先建议您遵循以下任一教程：

* [*如何在 Ubuntu 上安装 TensorFlow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)
* *[如何在 macOS 上安装 TensorFlow 2.0](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)*

这两个教程都将帮助您在一个方便的 Python 虚拟环境中，用这篇博文所需的所有软件来配置您的系统。

请注意 [PyImageSearch 不推荐也不支持 CV/DL 项目](https://pyimagesearch.com/faqs/single-faq/can-you-help-me-do-___-on-windows/)的窗口。

### 项目结构

在深入研究代码之前，让我们先回顾一下项目的目录结构：

```py
$ tree --dirsfirst --filelimit 10
.
├── dogs_vs_cats_small
│   ├── cats [1000 entries]
│   └── dogs [1000 entries]
├── generated_dataset
│   ├── cats [100 entries]
│   └── dogs [100 entries]
├── pyimagesearch
│   ├── __init__.py
│   └── resnet.py
├── cat.jpg
├── dog.jpg
├── plot_dogs_vs_cats_no_aug.png
├── plot_dogs_vs_cats_with_aug.png
├── plot_generated_dataset.png
├── train.py
└── generate_images.py

7 directories, 9 files
```

首先，有两个数据集目录**，不要混淆：**

* `dogs_vs_cats_small/`：流行的[卡格狗对猫](https://www.kaggle.com/c/dogs-vs-cats)比赛数据集的子集。在我策划的子集中，只有 2，000 幅图像（每类 1，000 幅）（与挑战赛的 25，000 幅图像相反）。
* `generated_dataset/`：我们将使用父目录中的 `cat.jpg` 和 `dog.jpg` 图像创建这个生成的数据集。我们将利用数据扩充类型 #1 来自动生成这个数据集，并用图像填充这个目录。

接下来，我们有我们的 `pyimagesearch` 模块，它包含我们的 ResNet CNN 分类器的实现。

今天，我们将回顾两个 Python 脚本：

* `train.py`：用于训练**类型 #1** 和**类型 #2**（如果用户愿意，还可以选择**类型 #3**）数据增强技术的模型。我们将执行三个训练实验，分别生成项目文件夹中的三个 `plot*.png` 文件。
* `generate_images.py`：用于使用**类型 #1** 从单幅图像生成数据集。

我们开始吧。
