
# 使用 Keras 和 TensorFlow 关注渠道

> 原文：<https://pyimagesearch.com/2022/05/30/attending-to-channels-using-keras-and-tensorflow/>

---

## 目录

---

## 利用 Keras 和 TensorFlow 参加渠道

使用卷积神经网络(CNN)，我们可以让我们的模型从图像中找出空间和通道特征。然而，空间特征侧重于如何计算等级模式。

在本教程中，您将了解如何使用 Keras 和 TensorFlow 关注渠道，这是一种新颖的研究理念，其中您的模型侧重于信息的渠道表示，以更好地处理和理解数据。

**要学习如何实施渠道关注，只要保持阅读。**

---

## 利用 Keras 和 TensorFlow 参加渠道

2017 年，胡等人发表了题为[压缩-激发网络](https://arxiv.org/abs/1709.01507)的论文。他们的方法基于这样一个概念，即以某种方式关注通道方式的特征表示和空间特征将产生更好的结果。

这个想法是一种新颖的架构，它自适应地为通道特性分配一个加权值，本质上是模拟通道之间的相互依赖关系。

这种被提议的结构被称为挤压激励(SE)网络。作者成功地实现了利用频道功能重新校准的附加功能来帮助网络更多地关注基本功能，同时抑制不太重要的功能的目标。

---

### SE 网络块

SE 网络块可以是任何标准卷积神经网络的附加模块。网络的完整架构见**图 1**。

在进入代码之前，让我们先看一下完整的架构。

首先，我们有一个输入数据 `X`，维度为 `H' × W' × C'`。`X` 通过一个变换（可以视为卷积操作）`F_tr`。

现在我们有 `U` 特征图，维度为 `H × W × C`。我们知道另一个正常的卷积操作会给我们带来一些空间信息或其他信息的通道。

但是如果我们走不同的路线呢？我们使用操作 `F_sq` 来压缩我们的输入特征图 `U`。现在我们有了一个形状为 `1 × 1 × C` 的表示。这被认为是通道的全局表示。

现在我们将应用“激发”操作。我们将简单地创建一个具有 sigmoid 激活函数的小型密集网络。这确保了我们没有对这种表示使用简单的一次性编码。

一键编码违背了在多个通道而不仅仅是一个通道上实现强调的目的。我们可以从**图 2** 中大致了解一下密集网络。

通过该模块的激励部分，我们旨在创建一个没有线性的小网络。当我们在网络中前进时，你可以看到层的形状是如何变化的。

第一密集层使用比率 `r` 减少过滤器。这降低了计算复杂度，同时保持了网络的非线性、sigmoid 性质。

SE 块的最后一个 sigmoid 层输出一个通道式关系，应用到你的特征图 `U`。现在你已经实现了一个卷积块输出，其中通道的重要性也被指定了！（检查**图 1** 末尾的彩色输出。颜色方案表示通道级的重要性。）

---

### 配置您的开发环境

要遵循这个指南，您需要在您的系统上安装 OpenCV 库。

幸运的是，OpenCV 可以通过 pip 安装：

```py
$ pip install opencv-contrib-python
$ pip install tensorflow
```

**如果您需要帮助配置 OpenCV 的开发环境，我们强烈推荐阅读我们的** [**pip 安装 OpenCV 指南**](https://www.pyimagesearch.com/2018/09/19/pip-install-opencv/)——它将在几分钟内让您启动并运行。

---

### 在配置开发环境时遇到了问题？

说了这么多，你是：

- 时间紧迫？
- 了解你雇主的行政锁定系统？
- 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
- **准备好在您的 Windows、macOS 或 Linux 系统上运行代码？**

那今天就加入 [PyImageSearch 大学](https://www.pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是预先配置的，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

---

### 项目结构

我们首先需要回顾我们的项目目录结构。

首先访问本教程的 **“下载”** 部分，检索源代码和示例图像。

从这里，看一下目录结构：

```py
!tree .
.
├── output.txt
├── pyimagesearch
│   ├── config.py
│   ├── data.py
│   ├── __init__.py
│   └── model.py
├── README.md
└── train.py

1 directory, 7 files
```

首先，让我们检查一下 `pyimagesearch` 目录：

- `config.py`：包含完整项目的端到端配置管道。
- `data.py`：包含处理数据的实用函数。
- `model.py`：包含了我们项目要使用的模型架构。
- `__init__.py`：在 python 目录中创建目录，以便于包调用和使用。

在核心目录中，我们有：

- `output.txt`：包含我们项目输出的文本文件。
- `train.py`：包含我们项目的培训程序。

---

### 配置先决条件

首先，我们将回顾位于我们代码的 `pyimagesearch` 目录中的 `config.py` 脚本。该脚本包含几个定义的参数和超参数，将在整个项目流程中使用。

```py
# define the number of convolution layer filters and dense layer units
CONV_FILTER = 64
DENSE_UNITS = 4096

# define the input shape of the dataset
INPUT_SHAPE = (32, 32, 3)

# define the block hyperparameters for the VGG models
BLOCKS = [
	(1, 64),
	(2, 128),
	(2, 256)
]

# number of classes in the CIFAR-10 dataset
NUMBER_CLASSES = 10

# the ratio for the squeeze-and-excitation layer
RATIO = 16

# define the model compilation hyperparameters
OPTIMIZER = "adam"
LOSS = "sparse_categorical_crossentropy"
METRICS = ["acc"]

# define the number of training epochs and the batch size
EPOCHS = 100
BATCH_SIZE = 32
```

在**第 2 行和第 3 行**上，我们已经定义了卷积滤波器和密集节点的数量，稍后在定义我们的模型时将会用到它们。

在第 6 行的**上，定义了我们的图像数据集的输入形状。**

VGG 模型的块超参数在第 9-13 行的**中定义。它采用元组格式，包含层的数量和层的过滤器数量。接下来指定数据集中类的数量（**第 16 行**）。**

励磁块所需的比率已在**行 19** 中定义。然后，在**的第 22-24 行**，指定了优化器、损失和度量等模型规范。

我们最终的配置变量是时期和批量大小（**第 27 行和第 28 行**）。

---

### 预处理 CIFAR-10 数据集

对于我们今天的项目，我们将使用 [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) 数据集来训练我们的模型。数据集将为我们提供 60000 个 **32×32×3** 图像的实例，每个实例属于 **10 个类别**中的一个。

在将其插入我们的项目之前，我们将执行一些预处理，以使数据更适合于训练。为此，让我们转到 `pyimagesearch` 目录中的 `data.py` 脚本。

```py
# import the necessary packages
from tensorflow.keras.datasets import cifar10
import numpy as np

def standardization(xTrain, xVal, xTest):
	# extract the mean and standard deviation from the train dataset
	mean = np.mean(xTrain)
	std  = np.std(xTrain)

	# standardize the training, validation, and the testing dataset
	xTrain = ((xTrain - mean) / std).astype(np.float32)
	xVal = ((xVal - mean) / std).astype(np.float32)
	xTest  = ((xTest  - mean) / std).astype(np.float32)

	# return the standardized training, validation and the testing
	# dataset
	return (xTrain, xVal, xTest)
```

我们已经使用 tensorflow 将 `cifar10` 数据集直接加载到我们的项目中（**Line 2**）。

我们将使用的第一个预处理函数是 `standardization`（**第 5 行**）。它使用训练图像、验证图像和测试图像作为其参数。

我们在第 7 行和第 8 行获取训练集的平均值和标准偏差。我们将使用这些值来改变我们所有的分割。在**的第 11-13 行**，我们根据训练集的平均值和标准偏差值对训练集、验证集和测试集进行标准化。

你可能会想，为什么我们要故意改变图像的像素值呢？这是为了让我们可以将完整数据集的分布调整为更精确的曲线。这有助于我们的模型更好地理解数据，并更准确地做出预测。

这样做的唯一缺点是，在将推断图像输入到我们的模型之前，我们还必须以这种方式改变它们，否则我们很可能会得到错误的预测。

```py
def get_cifar10_data():
	# get the CIFAR-10 data
	(xTrain, yTrain), (xTest, yTest) = cifar10.load_data()

	# split the training data into train and val sets
	trainSize = int(0.9 * len(xTrain))
	((xTrain, yTrain), (xVal, yVal)) = (
		(xTrain[:trainSize], yTrain[:trainSize]),
		(xTrain[trainSize:], yTrain[trainSize:]))
	(xTrain, xVal, xTest) = standardization(xTrain, xVal, xTest)

	# return the train, val, and test datasets
	return ((xTrain, yTrain), (xVal, yVal), (xTest, yTest))
```

我们的下一个功能是 19 号线的**上的 `get_cifar10_data`。我们使用 **`tensorflow`** 加载 **`cifar10`** 数据集，并将其解包到训练集和测试集中。**

接下来，在**第 24-27 行**，我们使用索引将训练集分成两部分：训练集和验证集。在返回 3 个分割之前，我们使用之前创建的 `standardization` 函数来预处理数据集（**第 28-31 行**）。

---

### 定义我们的培训模式架构

随着我们的数据管道都开始工作，我们清单上的下一件事是模型架构。为此，我们将转移到位于 `pyimagesearch` 目录中的 `model.py` 脚本。

模型架构受到[惯用程序员模型动物园](https://github.com/GoogleCloudPlatform/keras-idiomatic-programmer)的大量启发。
