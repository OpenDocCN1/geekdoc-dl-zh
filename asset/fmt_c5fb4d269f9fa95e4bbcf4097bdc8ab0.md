
# Keras 和卷积神经网络（CNN）

> 原文：<https://pyimagesearch.com/2018/04/16/keras-and-convolutional-neural-networks-cnns/>

[![](img/3fdedb9a9eced1990455e650b9d1fca3.png)](https://pyimagesearch.com/wp-content/uploads/2018/04/cnn_keras_header.jpg)

使用 Keras 构建卷积神经网络，以识别 Bulbasaur 毛绒宝可梦。

今天的博客文章是关于构建完整的端到端图像分类 + 深度学习应用的三部分系列的第二部分：

* **第一部分：** [如何（快速）建立深度学习图像数据集](https://pyimagesearch.com/2018/04/09/how-to-quickly-build-a-deep-learning-image-dataset/)
* **第二部分：** Keras 和卷积神经网络（今日博文）
* **第三部分：** 在 iOS 上运行 Keras 模型（将于下周发布）

在今天的博文结束时，你将理解如何在你自己的定制数据集上实现、训练和评估卷积神经网络。

在下周的帖子中，我将展示如何使用经过训练的 Keras 模型，并通过几行代码将其部署到智能手机应用程序中！

为了让这个系列轻松有趣，*我正在实现我童年的一个梦想*——建造一个 Pokedex。Pokedex 是一种存在于口袋妖怪世界的设备，口袋妖怪是一种流行的电视节目、视频游戏和交易卡系列（我过去是/现在仍然是一个超级口袋妖怪迷）。

如果你不熟悉口袋妖怪，你应该把 Pokedex 想象成一个智能手机应用程序，它可以识别口袋妖怪，即存在于口袋妖怪世界中的类似动物的生物。

你可以交换你自己的数据集，当然，我只是玩玩，享受一点童年的怀旧。

**要了解如何在自己定制的数据集上用 Keras 和深度学习训练一个卷积神经网络，*继续阅读。***

## Keras 和卷积神经网络

***2020-05-13 更新：** 此博文现已兼容 TensorFlow 2+！*

在上周的博客文章中，我们学习了如何快速构建深度学习图像数据集——我们使用了文章中介绍的过程和代码来收集、下载和组织磁盘上的图像。

现在我们已经下载并组织了我们的图像，下一步是在数据的基础上训练一个卷积神经网络（CNN）。

在今天的帖子中，我将向你展示如何使用 Keras 和深度学习来训练你的 CNN。本系列的最后一部分将于下周发布，将展示如何使用经过训练的 Keras 模型，只需几行代码就能将其部署到智能手机（尤其是 iPhone）上。

本系列的最终目标是帮助您构建一个功能齐全的深度学习应用程序——使用本系列作为灵感和起点，帮助您构建自己的深度学习应用程序。

让我们开始用 Keras 和深度学习来训练 CNN。

### 配置您的开发环境

要针对本教程配置您的系统，我首先建议您遵循以下任一教程：

* *[如何在 Ubuntu 上安装 TensorFlow 2.0](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)*
* *[如何在 macOS 上安装 TensorFlow 2.0](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)*

这两个教程都将帮助您在一个方便的 Python 虚拟环境中，用这篇博文所需的所有软件来配置您的系统。

请注意 [PyImageSearch 不推荐也不支持 CV/DL 项目的 Windows](https://pyimagesearch.com/faqs/single-faq/can-you-help-me-do-___-on-windows/)。

### 我们的深度学习数据集

[![](img/02d7cc45d6f5d0cfc56933279dc94cda.png)](https://pyimagesearch.com/wp-content/uploads/2018/04/cnn_keras_dataset.jpg)

**Figure 1：** 我们的 Pokemon 深度学习数据集的样本剪辑，描绘了每个类别（即 Pokemon 物种）。如我们所见，数据集是多样化的，包括插图、电影/电视节目剧照、动作玩偶、玩具等。

我们的深度学习数据集由 1,191 张口袋妖怪（存在于流行的电视节目、视频游戏和交易卡系列口袋妖怪世界中的类似动物的生物）的图像组成。

我们的目标是使用 Keras 和深度学习训练一个卷积神经网络，以 ***识别*** 和 ***对这些口袋妖怪的每一个进行分类***。

我们将认识的口袋妖怪包括：

* [妙蛙种子](https://bulbapedia.bulbagarden.net/wiki/Bulbasaur_(Pok%C3%A9mon))（234 张图片）
* [小火龙](https://bulbapedia.bulbagarden.net/wiki/Charmander_(Pok%C3%A9mon))（238 张图片）
* [杰尼龟](https://bulbapedia.bulbagarden.net/wiki/Squirtle_(Pok%C3%A9mon))（223 张图片）
* [皮卡丘](https://bulbapedia.bulbagarden.net/wiki/Pikachu_(Pok%C3%A9mon))（234 张图片）
* [Mewtwo](https://bulbapedia.bulbagarden.net/wiki/Mewtwo_(Pok%C3%A9mon))（239 张图片）

在上面的**图 1** 中可以看到每个班级的训练图像剪辑。

如您所见，我们的培训图像包括以下内容：

* 电视节目和电影中的静止画面
* 交易卡
* 动作玩偶
* 玩具和毛绒玩具
* 粉丝提供的图纸和艺术效果图

这种训练图像的多样化组合将允许我们的 CNN 在一系列图像中识别我们的五个口袋妖怪类别— **正如我们将看到的，我们将能够获得 *82%+* 的分类准确性！**

### 卷积神经网络和 Keras 项目结构

今天的项目有几个移动部分，为了帮助我们理解项目，让我们先回顾一下项目的目录结构：

```py
├── dataset
│   ├── bulbasaur [234 entries]
│   ├── charmander [238 entries]
│   ├── mewtwo [239 entries]
│   ├── pikachu [234 entries]
│   └── squirtle [223 entries]
├── examples [6 entries]
├── pyimagesearch
│   ├── __init__.py
│   └── smallervggnet.py
├── plot.png
├── lb.pickle
├── pokedex.model
├── classify.py
└── train.py
```

有 3 个目录：

1. `dataset`：包含五个类，每个类都有自己的子目录，以方便解析类标签。
2. `examples`：包含我们将用来测试 CNN 的图片。
3. `pyimagesearch` 模块：包含我们的 `SmallerVGGNet` 模型类（我们将在本文稍后实现）。

和根目录中的 5 个文件：

1. `plot.png`：运行训练脚本后生成的我们的训练/测试准确度和损失图。
2. `lb.pickle`：我们的 `LabelBinarizer` 序列化对象文件——它包含类名查找机制的类索引。
3. `pokedex.model`：这是我们序列化的 Keras 卷积神经网络模型文件（即“权重文件”）。
4. `train.py`：我们将使用这个脚本来训练我们的 Keras CNN，绘制准确度/损失，然后序列化 CNN 并将二进制化器标记到磁盘。
5. `classify.py`：我们的测试脚本。

### 我们的 Keras 和 CNN 架构

[![](img/234e67f30d1abaaceb66ab64766ab1f7.png)](https://pyimagesearch.com/wp-content/uploads/2018/04/cnn_keras_smallervggnet.png)

**Figure 2：** 一个类似 VGGNet 的网络，我称之为“SmallerVGGNet”，将用于使用 Keras 训练深度学习分类器。您可以在 [此处](https://pyimagesearch.com/wp-content/uploads/2018/04/smallervggnet_model.png) 找到此网络架构图的完整分辨率版本。

我们今天将利用的 CNN 架构是 VGGNet 网络的一个更小、更紧凑的变体，由 Simonyan 和 Zisserman 在他们 2014 年的论文 [*用于大规模图像识别的超深度卷积网络*](https://arxiv.org/abs/1409.1556) 中介绍。

类似 VGGNet 的架构具有以下特征：

1. 仅使用 3×3 的卷积层，以递增的深度相互堆叠
2. 通过最大池化减少卷大小
3. softmax 分类器之前网络末端的全连接图层

我假设您已经在系统上安装并配置了 Keras。如果没有，下面是我整理的几个深度学习开发环境配置教程的链接：

* [用 Python 为深度学习配置 Ubuntu](https://pyimagesearch.com/2017/09/25/configuring-ubuntu-for-deep-learning-with-python/)
* [用 Python 设置 Ubuntu 16.04 + CUDA + GPU 进行深度学习](https://pyimagesearch.com/2017/09/27/setting-up-ubuntu-16-04-cuda-gpu-for-deep-learning-with-python/)
* [用 Python 配置 macOS 进行深度学习](https://pyimagesearch.com/2017/09/29/macos-for-deep-learning-with-python-tensorflow-and-keras/)

如果你想*跳过配置你的深度学习环境*，我会推荐使用以下**云中预先配置的实例**之一：

* [用 Python 进行深度学习的亚马逊 AMI](https://pyimagesearch.com/2017/09/20/pre-configured-amazon-aws-deep-learning-ami-with-python/)
* [微软用于深度学习的数据科学虚拟机（DSVM）](https://pyimagesearch.com/2018/03/21/my-review-of-microsofts-deep-learning-virtual-machine/)

让我们继续实现 `SmallerVGGNet`，我们的小版本 VGGNet。在 `pyimagesearch` 模块中创建一个名为 `smallervggnet.py` 的新文件，并插入以下代码：

```py
# import the necessary packages
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import BatchNormalization
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import MaxPooling2D
from tensorflow.keras.layers import Activation
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dropout
from tensorflow.keras.layers import Dense
from tensorflow.keras import backend as K
```

首先我们导入我们的模块——注意它们都来自 Keras。在阅读 [*使用 Python 进行计算机视觉的深度学习*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/) 的整个过程中，这些都被广泛涵盖。

**注意：** 您还需要在 `pyimagesearch` 中创建一个 `__init__.py` 文件，这样 Python 就知道这个目录是一个模块。如果你不熟悉 `__init__.py` 文件或者它们是如何被用来创建模块的，不要担心，只需使用这篇博文末尾的 **“下载”** 部分来下载我的目录结构、源代码和数据集 + 示例图像。

从那里，我们定义了我们的 `SmallerVGGNet` 类：

```py
class SmallerVGGNet:
    @staticmethod
    def build(width, height, depth, classes):
        # initialize the model along with the input shape to be
        # "channels last" and the channels dimension itself
        model = Sequential()
        inputShape = (height, width, depth)
        chanDim = -1

        # if we are using "channels first", update the input shape
        # and channels dimension
        if K.image_data_format() == "channels_first":
            inputShape = (depth, height, width)
            chanDim = 1
```

我们的构建方法需要四个参数：

* `width`：图像宽度尺寸。
* `height`：图像高度尺寸。
* `depth`：图像的深度——也称为通道数。
* `classes`：我们数据集中的类的数量（这将影响我们模型的最后一层）。我们在本帖中使用了 5 个口袋妖怪类别，但是不要忘记，如果你为每个物种下载了足够多的示例图片，你*可以*使用 807 个口袋妖怪物种！

***注意：*** *我们将处理深度为 `3`、`96 x 96` 的输入图像（我们将在本文后面看到）。当我们解释输入量在网络中的空间维度时，请记住这一点。*

由于我们使用 TensorFlow 后端，我们用“通道最后”数据排序来安排输入形状，但是如果您想使用“通道优先”（Theano，等等），然后在**行 23-25** 上自动处理。

现在，让我们开始添加层到我们的模型：

```py
        # CONV => RELU => POOL
        model.add(Conv2D(32, (3, 3), padding="same",
            input_shape=inputShape))
        model.add(Activation("relu"))
        model.add(BatchNormalization(axis=chanDim))
        model.add(MaxPooling2D(pool_size=(3, 3)))
        model.add(Dropout(0.25))
```

上面是我们的第一个 `CONV => RELU => POOL` 区块。

卷积层有带 `3 x 3` 内核的 `32` 滤镜。我们使用 `RELU` 激活函数，然后进行批量标准化。

我们的 `POOL` 层使用一个 `3 x 3` `POOL` 大小来快速将空间维度从 `96 x 96` 减少到 `32 x 32`（我们将使用 `96 x 96 x 3` 输入图像来训练我们的网络，我们将在下一节中看到）。

从代码块中可以看出，我们还将在网络架构中利用 dropout。Dropout 通过随机断开从当前层到下一层的*节点*来工作。这种在训练批次期间随机断开的过程有助于自然地将冗余引入到模型中——层中没有单个节点负责预测某个类、对象、边或角。

在应用另一个 `POOL` 层之前，我们将添加 `(CONV => RELU) * 2` 层：

```py
        # (CONV => RELU) * 2 => POOL
        model.add(Conv2D(64, (3, 3), padding="same"))
        model.add(Activation("relu"))
        model.add(BatchNormalization(axis=chanDim))
        model.add(Conv2D(64, (3, 3), padding="same"))
        model.add(Activation("relu"))
        model.add(BatchNormalization(axis=chanDim))
        model.add(MaxPooling2D(pool_size=(2, 2)))
        model.add(Dropout(0.25))
```

将多个 `CONV` 和 `RELU` 层堆叠在一起（在减少体积的空间维度之前）允许我们学习更丰富的特征集。

注意如何：
