
# PyTorch：训练你的第一个卷积神经网络（CNN）

> 原文：<https://pyimagesearch.com/2021/07/19/pytorch-training-your-first-convolutional-neural-network-cnn/>

在本教程中，您将获得关于使用 PyTorch 深度学习库训练您的第一个卷积神经网络（CNN）的温和介绍。这个网络将能够识别手写的平假名字符。

今天的教程是 PyTorch 基础知识五部分系列的第三部分：

1. [*PyTorch 是什么？*](https://pyimagesearch.com/2021/07/05/what-is-pytorch/)
2. [*PyTorch 简介：用 PyTorch*](https://pyimagesearch.com/2021/07/12/intro-to-pytorch-training-your-first-neural-network-using-pytorch/) 训练你的第一个神经网络
3. *PyTorch：训练你的第一个卷积神经网络*（今天的教程）
4. *使用预训练网络的 PyTorch 图像分类*（下周教程）
5. *使用预训练网络的 PyTorch 对象检测*

上周你学习了[如何使用 PyTorch 库](https://pyimagesearch.com/2021/07/12/intro-to-pytorch-training-your-first-neural-network-using-pytorch/)训练一个非常基本的前馈神经网络。该教程侧重于简单的数字数据。

今天，我们将进行下一步，学习如何使用 Kuzushiji-MNIST（KMNIST）数据集训练 CNN 识别手写平假名字符。

正如您将看到的，在图像数据集上训练 CNN 与在数字数据上训练基本的多层感知器（MLP）没有什么不同。我们仍然需要：

1. 定义我们的模型架构
2. 从磁盘加载我们的数据集
3. 循环我们的纪元和批次
4. 预测并计算我们的损失
5. 适当地调零我们的梯度，执行反向传播，并更新我们的模型参数

此外，这篇文章还会给你一些 PyTorch 的`DataLoader`实现的经验，这使得*处理数据集变得超级容易*——精通 PyTorch 的`DataLoader`是你作为深度学习实践者想要发展的一项关键技能（这是我在 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)专门开设了一门课程的主题）。

**要学习如何用 PyTorch 训练你的第一个 CNN，** ***继续阅读。***

## **PyTorch：训练你的第一个卷积神经网络（CNN）**

在本教程的剩余部分，您将学习如何使用 PyTorch 框架训练您的第一个 CNN。

我们将首先配置我们的开发环境来安装`torch`和`torchvision`，然后回顾我们的项目目录结构。

然后，我将向您展示包含平假名字符的 KMNIST 数据集（MNIST 数字数据集的替代物）。在本教程的后面，您将学习如何训练 CNN 识别 KMNIST 数据集中的每个平假名字符。

然后，我们将使用 PyTorch 实现三个 Python 脚本，包括 CNN 架构、训练脚本和用于对输入图像进行预测的最终脚本。

在本教程结束时，您将熟悉使用 PyTorch 训练 CNN 所需的步骤。

我们开始吧！

### **配置您的开发环境**

要遵循本指南，您需要在系统上安装 PyTorch、OpenCV 和 scikit-learn。

幸运的是，使用 pip 安装这三个都非常容易：

```py
$ pip install torch torchvision
$ pip install opencv-contrib-python
$ pip install scikit-learn
```

**如果您需要帮助配置 PyTorch 的开发环境，我*强烈推荐*您** [**阅读 PyTorch 文档**](https://pytorch.org/get-started/locally/)**——PyTorch 的文档非常全面，可以让您快速上手并运行。**

如果你需要帮助安装 OpenCV，[一定要参考我的 *pip 安装 OpenCV* 教程](https://pyimagesearch.com/2018/09/19/pip-install-opencv/)。

### **在配置开发环境时遇到了问题？**

说了这么多，你是：

* 时间紧迫？
* 了解你雇主的行政锁定系统？
* 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
* **准备好在您的 Windows、macOS 或 Linux 系统上运行代码*****？***

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是** ***预先配置的*** **，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

### **KMNIST 数据集**

我们今天使用的数据集是库祖什基-MNIST 数据集，简称 KMNIST。该数据集旨在替代标准的 MNIST 数字识别数据集。

KMNIST 数据集由 70,000 幅图像及其对应的标注组成（60,000 幅用于训练，10,000 幅用于测试）。

KMNIST 数据集中总共有 10 个类（即 10 个平假名字符），每个类都是均匀分布和表示的。我们的目标是训练一个 CNN，它可以准确地对这 10 个角色进行分类。

幸运的是，KMNIST 数据集内置于 PyTorch 中，这让我们非常容易使用！

### **项目结构**

在我们开始实现任何 PyTorch 代码之前，让我们先回顾一下我们的项目目录结构。

首先访问本教程的 ***“下载”*** 部分，以检索源代码和预训练模型。

然后，您将看到以下目录结构：

```py
$ tree . --dirsfirst
.
├── output
│   ├── model.pth
│   └── plot.png
├── pyimagesearch
│   ├── __init__.py
│   └── lenet.py
├── predict.py
└── train.py

2 directories, 6 files
```

我们今天要复习三个 Python 脚本：

1. 著名的 LeNet 架构的 PyTorch 实现
2. `train.py`：使用 PyTorch 在 KMNIST 数据集上训练 LeNet，然后将训练好的模型序列化到磁盘（即`model.pth`）
3. 从磁盘加载我们训练好的模型，对测试图像进行预测，并在屏幕上显示结果

一旦我们运行`train.py`，目录`output`将被填充`plot.png`（我们的训练/验证损失和准确性的图表）和`model.pth`（我们的训练模型文件）。

回顾了我们的项目目录结构后，我们可以继续用 PyTorch 实现我们的 CNN。

### **用 PyTorch 实现卷积神经网络（CNN）**

我们在这里用 PyTorch 实现的卷积神经网络（CNN）是开创性的 [LeNet 架构](https://pyimagesearch.com/2016/08/01/lenet-convolutional-neural-network-in-python/)，由深度学习的创始人之一 Yann LeCunn 首先提出。

按照今天的标准，LeNet 是一个*非常浅的*神经网络，由以下几层组成：

`(CONV => RELU => POOL) * 2 => FC => RELU => FC => SOFTMAX`

正如您将看到的，我们将能够用 PyTorch 用 60 行代码（包括注释）实现 LeNet。

用 PyTorch 学习 CNN 的最好方法是实现一个，所以说，打开`pyimagesearch`模块中的`lenet.py`文件，让我们开始工作：

```py
# import the necessary packages
from torch.nn import Module
from torch.nn import Conv2d
from torch.nn import Linear
from torch.nn import MaxPool2d
from torch.nn import ReLU
from torch.nn import LogSoftmax
from torch import flatten
```

**第 2-8 行**导入我们需要的包。让我们逐一分析：

* `Module`：我们没有使用`Sequential` PyTorch 类来实现 LeNet，而是子类化了`Module`对象，这样你就可以看到 PyTorch 是如何使用类来实现神经网络的
* `Conv2d`：PyTorch 实现[卷积层](https://pyimagesearch.com/2021/05/14/convolution-and-cross-correlation-in-neural-networks/)
* `Linear`：全连接层
* `MaxPool2d`：应用 2D 最大池来减少输入体积的空间维度
* `ReLU`：我方 ReLU [激活功能](https://pyimagesearch.com/2021/05/14/convolutional-neural-networks-cnns-and-layer-types/)
* `LogSoftmax`：在构建 softmax 分类器时使用，以返回每个类别的预测概率
* `flatten`：展平多维体的输出（例如，CONV 或池层），以便我们可以对其应用完全连接的层

有了我们的导入，我们可以使用 PyTorch 实现我们的`LeNet`类：

```py
class LeNet(Module):
	def __init__(self, numChannels, classes):
		# call the parent constructor
		super(LeNet, self).__init__()

		# initialize first set of CONV => RELU => POOL layers
		self.conv1 = Conv2d(in_channels=numChannels, out_channels=20,
			kernel_size=(5, 5))
		self.relu1 = ReLU()
		self.maxpool1 = MaxPool2d(kernel_size=(2, 2), stride=(2, 2))

		# initialize second set of CONV => RELU => POOL layers
		self.conv2 = Conv2d(in_channels=20, out_channels=50,
			kernel_size=(5, 5))
		self.relu2 = ReLU()
		self.maxpool2 = MaxPool2d(kernel_size=(2, 2), stride=(2, 2))

		# initialize first (and only) set of FC => RELU layers
		self.fc1 = Linear(in_features=800, out_features=500)
		self.relu3 = ReLU()

		# initialize our softmax classifier
		self.fc2 = Linear(in_features=500, out_features=classes)
		self.logSoftmax = LogSoftmax(dim=1)
```

**第 10 行**定义了`LeNet`类。注意我们是如何子类化`Module`对象的——通过将我们的模型构建为一个类，我们可以很容易地：

* 重用变量
* 实现定制函数来生成子网/组件（在实现更复杂的网络时经常使用*，如 ResNet、Inception 等）。*
* 定义我们自己的`forward`传递函数

最棒的是，当定义正确时，PyTorch 可以自动应用其签名的模块来执行自动微分——反向传播由 PyTorch 库为我们处理！

`LeNet`的构造函数接受两个变量：

1. `numChannels`：输入图像的通道数（`1`表示灰度，`3`表示 RGB）
2. `classes`：数据集中唯一类标签的总数

**第 13 行**调用父构造函数（即`Module`），它执行许多 PyTorch 特定的操作。

从那里，我们开始定义实际的 LeNet 架构。

第 16-19 行初始化我们的第一组`CONV => RELU => POOL`层。我们的第一个 CONV 层一共学习了 20 个滤镜，每个滤镜都是 *5×5*。然后应用一个 ReLU 激活函数，接着是一个 *2×2* max-pooling 层，步长为 *2×2* 以减少我们输入图像的空间维度。

然后我们在第 22-25 行**上有了第二组`CONV => RELU => POOL`层。**我们将 CONV 层中学习到的滤镜数量增加到 50，但是保持 *5×5* 的内核大小。再次应用 ReLU 激活，然后是最大池。

接下来是我们的第一组也是唯一一组完全连接的层（**28 和 29**）。我们定义该层的输入数量（`800`）以及我们期望的输出节点数量（`500`）。FC 层之后是 ReLu 激活。

最后，我们应用我们的 softmax 分类器（**第 32 行和第 33 行**）。将`in_features`的数量设置为`500`，这是来自上一层的*输出*维度。然后我们应用`LogSoftmax`，这样我们可以在评估过程中获得预测的概率。

**理解这一点很重要，在这一点上我们所做的只是*初始化变量*。**这些变量本质上是占位符。PyTorch 完全不知道网络架构是什么，只知道一些变量存在于类定义中。

**为了构建网络架构本身（也就是说，哪一层是其他层的输入），我们需要覆盖`Module`类的`forward`方法。**

`forward`功能有多种用途：

1. 它通过类的构造函数（即`__init__`）中定义的变量将层/子网连接在一起
2. 它定义了网络体系结构本身
3. 它允许模型向前传递，产生我们的输出预测
4. 此外，由于 PyTorch 的自动模块，它允许我们执行自动区分和更新我们的模型权重

现在让我们检查一下`forward`功能：

```py
	def forward(self, x):
		# pass the input through our first set of CONV => RELU =>
		# POOL layers
		x = self.conv1(x)
		x = self.relu1(x)
		x = self.maxpool1(x)

		# pass the output from the previous layer through the second
		# set of CONV => RELU => POOL layers
		x = self.conv2(x)
		x = self.relu2(x)
		x = self.maxpool2(x)

		# flatten the output from the previous layer and pass it
		# through our only set of FC => RELU layers
		x = flatten(x, 1)
		x = self.fc1(x)
		x = self.relu3(x)

		# pass the output to our softmax classifier to get our output
		# predictions
		x = self.fc2(x)
		output = self.logSoftmax(x)

		# return the output predictions
		return output
```

`forward`方法接受一个参数`x`，它是网络的一批输入数据。

然后，我们将我们的`conv1`、`relu1`和`maxpool1`层连接在一起，形成网络的第一个`CONV => RELU => POOL`层（**第 38-40 行**）。

在**线 44-46** 上执行类似的操作，这次构建第二组`CONV => RELU => POOL`层。

此时，变量`x`是一个多维张量；然而，为了创建我们完全连接的层，我们需要将这个张量“展平”成本质上相当于 1D 值列表的东西——第 50 行**上的`flatten`函数**为我们处理这个操作。

从那里，我们将`fc1`和`relu3`层连接到网络架构（**线 51 和 52**），然后连接最后的`fc2`和`logSoftmax`（**线 56 和 57**）。

然后将网络的`output`返回给调用函数。

**我想再次重申*在构造函数*中初始化变量相对于*在`forward`函数中构建网络本身的重要性：***

* 你的`Module`的构造器只初始化你的层类型。PyTorch 跟踪这些变量，但是它不知道这些层是如何相互连接的。
* 为了让 PyTorch 理解您正在构建的网络架构，您定义了`forward`函数。
* 在`forward`函数中，你获取在你的构造函数中初始化的变量并连接它们。
* PyTorch 可以使用您的网络进行预测，并通过自动签名模块进行自动反向传播

祝贺你用 PyTorch 实现了你的第一个 CNN！

### **用 PyTorch 创建我们的 CNN 培训脚本**

随着 CNN 架构的实现，我们可以继续用 PyTorch 创建我们的训练脚本。
