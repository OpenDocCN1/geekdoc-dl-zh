

# 利用 TensorFlow、Keras 和深度学习实现像素混洗超分辨率

> 原文：<https://pyimagesearch.com/2021/09/27/pixel-shuffle-super-resolution-with-tensorflow-keras-and-deep-learning/>

当图像的尺寸增加时（沿着宽度和高度），传统方法导致新的像素信息被创建，这经常降低图像质量，给出柔和且模糊的图像作为输出。值得庆幸的是，正如近年来的大多数话题一样，深度学习给了我们许多可行的解决方案来解决这个问题。

在今天的博客中，我们将学习如何实现像素洗牌超分辨率，这是一个美丽的概念，让我们领略了深度学习对超分辨率领域的贡献。

该博客将涵盖：

- 利用 BSDS500 数据集
- 了解剩余密集块体系结构
- 实现像素洗牌
- 展示一系列预处理和后处理方法
- 训练我们自己的超分辨率模型
- 从模型结果中得出推论
- 根据标准指标评估结果
- 在模型上测试你自己的图像

在本教程结束时，你将对像素洗牌和这里显示的概念有一个清晰的理解。

您还可以定义自己的超分辨率架构，享受自定义图像带来的乐趣！如果这听起来很有趣，那就让我们开始吧。

**要了解如何实现像素洗牌超分辨率，** *继续阅读。*

## 使用 TensorFlow、Keras 和深度学习的像素混合超分辨率

最近，NVIDIA 制造了一个名为 [**深度学习超级采样**（DLSS）](https://www.nvidia.com/en-in/geforce/technologies/dlss/)的发明。它使用深度学习将低分辨率图像提升到更高的分辨率，以适应高分辨率显示器的显示。问题是，放大的图像显示的质量类似于以更高的分辨率自然渲染图像的质量。

与此同时，大部分计算是在图像分辨率较低的情况下完成的。这有效地使计算机基础较弱的人能够享受游戏而不损害质量。那么，这是怎么发生的？

### 配置您的开发环境

要遵循本指南，您需要在系统上安装 TensorFlow 机器学习库。对于额外的图像处理目的，您将使用 Python 图像库（PIL）和 Imutils 库。

幸运的是，上面所有的库都是 pip 安装的！

```py
$ pip install tensorflow
$ pip install pillow
$ pip install imutils
```

以上是本指南所需的环境配置！

### 在配置开发环境时遇到了问题？

说了这么多，你是：

- 时间紧迫？
- 了解你雇主的行政锁定系统？
- 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
- **准备好在您的 Windows、macOS 或 Linux 系统上运行代码** *？*

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是** *预先配置的* **，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！** 无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

### 项目结构

在我们开始实现像素洗牌超分辨率之前，让我们看看项目结构。

一旦我们下载了我们的项目目录，它应该看起来像这样：

```py
$ tree .
.
├── generate_super_res.py
├── output
│   ├── super_res_model
│   │   ├── saved_model.pb
│   │   └── variables
│   │       ├── variables.data-00000-of-00001
│   │       └── variables.index
│   ├── training.png
│   └── visualizations
│       ├── 0_viz.png
│       ├── 1_viz.png
│       ├── 2_viz.png
│       ├── 3_viz.png
│       ├── 4_viz.png
│       ├── 5_viz.png
│       ├── 6_viz.png
│       ├── 7_viz.png
│       ├── 8_viz.png
│       └── 9_viz.png
├── pyimagesearch
│   ├── config.py
│   ├── data_utils.py
│   ├── __init__.py
│   └── subpixel_net.py
└── train.py

5 directories, 20 files
```

父目录有两个 python 脚本和两个文件夹。

- `generate_super_res.py`：包含使用我们训练好的模型生成超分辨率图像的脚本。它还包含几个将用于图像预处理和后处理的函数。
- `train.py`：python 脚本将调用我们定义的模型，训练它，并评估它的质量。它还包含我们将在模型中使用的定制度量函数。

接下来，让我们进入`pyimagesearch`目录！在其中，我们将找到 4 个 python 脚本：

- `__init__.py`：这将使 python 把`pyimagesearch`目录当作一个模块
- `config.py`：该脚本包含各种超参数预设，并定义数据路径
- `data_utils.py`：这个脚本将有助于在训练期间输入到我们的模型之前处理输入
- `subpixel_net.py`：这个脚本包含了我们的超分辨率模型，它将被`train.py`脚本调用

最后，我们有一个`output`目录，其中包含：

- `super_res_model`：我们训练好的模型将被存储的目录
- `training.png`：样本模型评估图
- `visualizations`：存储我们生成的所有超分辨率图像的目录。

### 什么是像素洗牌超分辨率？

**超分辨率**是一类技术的总称，其中添加了精确或接近精确的像素信息，以从其低分辨率形式构建高分辨率图像，同时保持其原始质量。

**像素混洗超分辨率**是一种上采样技术，其中**图像超分辨率**以一种相当巧妙的方法实现。特征地图是在它的 **LR**（低分辨率）空间中提取的（与在 **HR**（高分辨率）空间中完成的早期技术相反）。

然而，这种方法的亮点是一种新颖的**高效亚像素卷积层**，它学习一系列过滤器来将最终的 LR 特征映射放大到 HR 输出中。这种方法不仅取得了巨大的成功，而且降低了时间复杂度，因为大量的计算是在图像处于低分辨率状态时完成的。

我们还使用了**剩余密集块**（RDBs），这是一种架构，主要关注保持在先前层提取的信息有效，同时计算当前层的输出。

### 配置先决条件

对于今天的任务，我们将使用 **BSDS500**，也称为伯克利分段数据集。该数据集是专门为图像分割领域提供帮助而创建的，包含 500 幅图像。

如果使用的是非 Linux 系统，可以在这里获取数据集[（右键保存链接）](http://www.eecs.berkeley.edu/Research/Projects/CS/vision/grouping/BSR/BSR_bsds500.tgz)。这将启动压缩数据集的下载。将这个 zip 文件的内容解压缩到项目的目录中。

如果您使用的是 Linux 系统，您可以简单地导航到项目的目录并执行以下命令：

```py
$ wget http://www.eecs.berkeley.edu/Research/Projects/CS/vision/grouping/BSR/BSR_bsds500.tgz
$ tar xvf BSR_bsds500.tgz
```

在开始实现之前，让我们设置路径和超参数。为此，我们将进入模块`config.py`。我们项目中的大多数其他脚本将调用这个模块并使用它的预置。

```py
# import the necessary packages
import os

# specify root path to the BSDS500 dataset
ROOT_PATH = os.path.join("BSR", "BSDS500", "data", "images")

# specify paths to the different splits of the dataset
TRAIN_SET = os.path.join(ROOT_PATH, "train")
VAL_SET = os.path.join(ROOT_PATH, "val")
TEST_SET = os.path.join(ROOT_PATH, "test")
```

首先，我们将把我们的`ROOT_PATH`设置为数据集，如**第 5 行**所示。从`ROOT_PATH`开始，我们分别定义我们的训练、验证和测试集路径（**第 8-10 行**）。为了方便起见，**BSDS500** 已经以数据集被分为训练集、验证集和测试集的方式进行了设置。

```py
# specify the initial size of the images and downsampling factor
ORIG_SIZE = (300, 300)
DOWN_FACTOR = 3

# specify number of RDB blocks, batch size, number of epochs, and
# initial learning rate to train our model
RDB_LAYERS = 3
BATCH_SIZE = 8
EPOCHS = 100
LR = 1e-3

#define paths to serialize trained model, training history plot, and
# path to our inference visualizations
SUPER_RES_MODEL = os.path.join("output", "super_res_model")
TRAINING_PLOT = os.path.join("output", "training.png")
VISUALIZATION_PATH = os.path.join("output", "visualizations")
```

我们的下一步工作是设置一些重要的超参数：

- `ORIG_SIZE`：将是我们图像的原始和目标形状（**第 13 行**）
- `DOWN_FACTOR`：确定我们将缩减原始图像的采样量（**第 14 行**）
- `RDB_LAYERS`：指定单个 RDB 内的卷积层数（**第 18 行**）

除此之外，我们还设置**批量大小、时期、**和**学习速率**（**第 19-21 行**），并定义路径来序列化我们训练过的模型和历史图（**第 25 和 26 行**）。我们还创建了一个路径来保存将要创建的可视化效果（**第 27 行**）。

### 数据（图像）处理步骤

我们的下一步是创建一个处理图像处理任务的模块。为此，我们转到`data_utils.py`脚本。

```py
# import the necessary packages
from . import config
import tensorflow as tf

def process_input(imagePath, downFactor=config.DOWN_FACTOR):
	# determine size of the downsampled images
	resizeShape = config.ORIG_SIZE[0] // downFactor

	# load the original image from disk, decode it as a JPEG image,
	# scale its pixel values to [0, 1] range, and resize the image
	origImage = tf.io.read_file(imagePath)
	origImage = tf.image.decode_jpeg(origImage, 3)
	origImage = tf.image.convert_image_dtype(origImage, tf.float32)
	origImage = tf.image.resize(origImage, config.ORIG_SIZE,
		method="area")
```

根据我们的图像处理要求，我们编写了一个以`imagePath`和`downFactor`为参数的函数`process_input`（**第 5 行**）。我们直接使用在`config.py`模块中设置的下采样因子。在**第 7 行**上，注意我们正在使用`downFactor`和原始图像尺寸来创建缩小尺寸所需的值。这一步的意义将在后面解释。

**第 11-15 行**包含基本的图像处理步骤，例如从指定的路径读取图像，将图像转换成必要的数据类型（本例中为`Float32`），以及根据我们之前在`config.py`模块中设置的大小调整图像大小。

```py
	# convert the color space from RGB to YUV and only keep the Y
	# channel (which is our target variable)
	origImageYUV = tf.image.rgb_to_yuv(origImage)
	(target, _, _) = tf.split(origImageYUV, 3, axis=-1)

	# resize the target to a lower resolution
	downImage = tf.image.resize(target, [resizeShape, resizeShape],
		method="area")

	# clip the values of the input and target to [0, 1] range
	target = tf.clip_by_value(target, 0.0, 1.0)
	downImage = tf.clip_by_value(downImage, 0.0, 1.0)

	# return a tuple of the downsampled image and original image
	return (downImage, target)
```

接下来，我们做剩下的处理。在**第 19 和 20 行**，我们使用`tf.image.rgb_to_yuv`函数将我们的图像从`RGB`转换成`YUV`格式，并分离出 **Y 通道**（因为它将是我们的目标变量）。在**第 23 和 24 行**上，我们使用`tf.image.resize`创建缩小的图像，最后，在**第 27 和 28 行**上，我们使用`tf.clip_by_value`功能，通过范围`[0.0, 1.0]`裁剪目标和缩小图像的值。

### 用剩余密集块（RDB）实现亚像素 CNN

在我们进入`subpixel_net.py`模块之前，让我们试着去理解**剩余密集块**背后的动机。

当我们第一次了解 CNN 时，关于它们的一个主要主题是，当我们从最初的层到后来的层时，CNN 的层提取简单的特征到越来越复杂/抽象/高级的特征。

RDB 打算尽可能地利用这一想法，用卷积层的密集连接网络提取尽可能多的层次特征。为了更好地理解这一点，让我们来看看 RDB。

**图 2** 显示了在一个 RDB 中，所有层都是相互连接的，以确保充分提取局部特征。每一层都从所有前面的层（通过连接）获得额外的输入，并将自己的特征映射传递给后面的层。

这样，也保留了网络的前馈性质。注意另一件重要的事情；来自先前层的输出与当前 RDB 内的所有本地连接有直接链接。最简单的含义是，来自前一层的信息将总是与当前状态一起可用，这使得我们的模型能够自适应地从各种特征中选择和区分优先级。这样，每一点信息都被保存了！

*如果你听说过* ***ResNets*** *和* ***密集块***，**图 2** *可能看起来很熟悉，因为 RDB 利用了这两个概念。*

我们来看一下`subpixel_net.py`中剩余密集块的代码。

```py
# import the necessary packages
from . import config
from tensorflow.keras.layers import Add
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import Input
from tensorflow.keras.models import Model
import tensorflow as tf

def rdb_block(inputs, numLayers):
	# determine the number of channels present in the current input
	# and initialize a list with the current inputs for concatenation
	channels = inputs.get_shape()[-1]
	storedOutputs = [inputs]
```

我们从`rdb_block`函数（**第 9 行**）开始，它接受一个层输入和块数作为参数。在**第 12 行和第 13 行**，我们将通道的数量存储在一个变量中以备后用，同时创建一个列表`storedOutputs`，当遇到它们时，它将连接输出。

