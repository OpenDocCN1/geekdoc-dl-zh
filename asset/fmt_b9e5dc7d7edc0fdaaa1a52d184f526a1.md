
# 在 PyTorch 中从头开始训练对象检测器

> 原文：<https://pyimagesearch.com/2021/11/01/training-an-object-detector-from-scratch-in-pytorch/>

在本教程中，您将学习如何使用 PyTorch 从头开始训练自定义对象检测器。

本课是高级 PyTorch 技术 3 部分系列的第 2 部分：

1. [*在 PyTorch*](https://pyimagesearch.com/2021/10/25/training-a-dcgan-in-pytorch/) 训练一个 DCGAN（上周教程）
2. *在 PyTorch 中从头开始训练一个物体探测器*（今天的教程）
3. *U-Net：在 PyTorch 中训练图像分割模型*（下周博文）

从童年开始，人工智能（AI）的想法就吸引了我（就像其他孩子一样）。但是，当然，我对人工智能的概念与它的实际情况有很大的不同，毫无疑问是由于流行文化。直到我少年时代的末期，我坚信 AI 不受抑制的成长会导致 T-800（终结者中的终结者）之类的东西。幸运的是，使用**图 1** 可以更好地解释实际场景：

不过，不要误会我的意思。机器学习可能是一堆矩阵和微积分结合在一起，但我们可以用一个词来最好地描述这些东西的数量：*无限*。

我一直感兴趣的一个这样的应用是对象检测。注入图像数据来获取标签是一回事，但是让我们的模型知道标签在哪里呢？那是完全不同的一场球赛，就像一些间谍电影一样。这正是我们今天要经历的！

在今天的教程中，我们将学习如何在 PyTorch 中从头开始训练我们自己的物体检测器。这个博客将帮助你：

- 理解物体检测背后的直觉
- 了解构建您自己的对象检测器的逐步方法
- 了解如何微调参数以获得理想的结果

**要学习如何在 Pytorch 中从头开始训练物体检测器，*继续阅读。***

## 在 PyTorch 中从头开始训练物体检测器

在今天强大的深度学习算法存在之前，物体检测是一个历史上广泛研究的领域。从 20 世纪 90 年代末到 21 世纪 20 年代初，提出了许多新的想法，这些想法至今仍被用作深度学习算法的基准。不幸的是，在那个时候，研究人员没有太多的计算能力可供他们支配，所以大多数这些技术都依赖于大量的额外数学来减少计算时间。谢天谢地，我们不会面临这个问题。

## 我们的目标检测方法

我们先来了解一下物体检测背后的直觉。我们将要采用的方法非常类似于训练一个简单的分类器。分类器的权重不断变化，直到它为给定数据集输出正确的标签并减少损失。对于今天的任务，我们将做与*完全相同的*事情，除了我们的模型将输出 **5 个值**，**4 个是围绕我们对象的边界框**的**坐标。**第 5 个值是被检测对象的标签**。注意图 2** 中**的架构。

主模型将分为两个子集：回归器和分类器。前者将输出边界框的起始和结束坐标，而后者将输出对象标签。由这些**值**产生的组合损耗将用于我们的反向传播。很简单的开始方式，不是吗？

当然，多年来，一些强大的算法接管了物体检测领域，如 [R-CNN](https://arxiv.org/abs/1311.2524) 和 [YOLO](https://arxiv.org/abs/1506.02640)。但是我们的方法将作为一个合理的起点，让你的头脑围绕物体检测背后的基本思想！

## 配置您的开发环境

要遵循这个指南，首先需要在系统中安装 PyTorch。要访问 PyTorch 自己的视觉计算模型，您还需要在您的系统中安装 Torchvision。对于一些数组和存储操作，我们使用了 `numpy`。我们也使用 `imutils` 包进行数据处理。对于我们的情节，我们将使用 `matplotlib`。为了更好地跟踪我们的模型训练，我们将使用 `tqdm`，最后，我们的系统中需要 OpenCV！

幸运的是，上面提到的所有包都是 pip-installable！

```py
$ pip install opencv-contrib-python
$ pip install torch
$ pip install torchvision
$ pip install imutils
$ pip install matplotlib
$ pip install numpy
$ pip install tqdm
```

**如果你需要帮助为 OpenCV 配置开发环境，我*强烈推荐*阅读我的** [***pip 安装 OpenCV* 指南**](https://pyimagesearch.com/2018/09/19/pip-install-opencv/)——它将在几分钟内让你启动并运行。

## 在配置开发环境时遇到了问题？

说了这么多，你是：

- 时间紧迫？
- 了解你雇主的行政锁定系统？
- 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
- **准备好在您的 Windows、macOS 或 Linux 系统上运行代码*****？***

*那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！*

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是** ***预先配置的*** **，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

## 项目结构

我们首先需要回顾我们的项目目录结构。

首先访问本教程的 ***“下载”*** 部分，检索源代码和示例图像。

从这里，看一下目录结构：

```py
!tree .
.
├── dataset.zip
├── output
│   ├── detector.pth
│   ├── le.pickle
│   ├── plots
│   │   └── training.png
│   └── test_paths.txt
├── predict.py
├── pyimagesearch
│   ├── bbox_regressor.py
│   ├── config.py
│   ├── custom_tensor_dataset.py
│   └── __init__.py
└── train.py
```

目录中的第一项是 `dataset.zip`。这个 zip 文件包含完整的数据集（图像、标签和边界框）。在后面的章节中会有更多的介绍。

接下来，我们有了 `output` 目录。这个目录是我们所有保存的模型、结果和其他重要需求被转储的地方。

父目录中有两个脚本：

- `train.py`：用于训练我们的目标探测器
- `predict.py`：用于从我们的模型中进行推断，并查看运行中的对象检测器

最后，我们有最重要的目录，即 `pyimagesearch` 目录。它包含了 3 个非常重要的脚本。

- `bbox_regressor.py`：容纳完整的物体检测器架构
- `config.py`：包含端到端训练和推理管道的配置
- `custom_tensor_dataset.py`：包含数据准备的自定义类

我们的项目目录审查到此结束。

## 配置物体检测的先决条件

我们的第一个任务是配置我们将在整个项目中使用的几个超参数。为此，让我们跳到 `pyimagesearch` 文件夹并打开 `config.py` 脚本。

```py
# import the necessary packages
import torch
import os

# define the base path to the input dataset and then use it to derive
# the path to the input images and annotation CSV files
BASE_PATH = "dataset"
IMAGES_PATH = os.path.sep.join([BASE_PATH, "images"])
ANNOTS_PATH = os.path.sep.join([BASE_PATH, "annotations"])

# define the path to the base output directory
BASE_OUTPUT = "output"

# define the path to the output model, label encoder, plots output
# directory, and testing image paths
MODEL_PATH = os.path.sep.join([BASE_OUTPUT, "detector.pth"])
LE_PATH = os.path.sep.join([BASE_OUTPUT, "le.pickle"])
PLOTS_PATH = os.path.sep.join([BASE_OUTPUT, "plots"])
TEST_PATHS = os.path.sep.join([BASE_OUTPUT, "test_paths.txt"])
```

我们首先定义几个路径，我们稍后会用到它们。然后在**第 7-12 行**，我们为数据集（图像和注释）和输出定义路径。接下来，我们为我们的检测器和标签编码器创建单独的路径，然后是我们的绘图和测试图像的路径（**第 16-19 行**）。

```py
# determine the current device and based on that set the pin memory
# flag
DEVICE = "cuda" if torch.cuda.is_available() else "cpu"
PIN_MEMORY = True if DEVICE == "cuda" else False

# specify ImageNet mean and standard deviation
MEAN = [0.485, 0.456, 0.406]
STD = [0.229, 0.224, 0.225]

# initialize our initial learning rate, number of epochs to train
# for, and the batch size
INIT_LR = 1e-4
NUM_EPOCHS = 20
BATCH_SIZE = 32

# specify the loss weights
LABELS = 1.0
BBOX = 1.0
```

由于我们正在训练一个对象检测器，建议在 GPU 上训练，而不是在 CPU 上，因为计算更复杂。因此，如果我们的系统中有兼容 CUDA 的 GPU，我们就将 PyTorch 设备设置为 CUDA（**第 23 行和第 24 行**）。

当然，我们将在数据集准备期间使用 PyTorch 变换。因此，我们指定平均值和标准偏差值（**第 27 行和第 28 行**）。这三个值分别代表通道方向、宽度方向和高度方向的平均值和标准偏差。最后，我们为我们的模型初始化超参数，如学习速率、时期、批量大小和损失权重（**第 32-38 行**）。

## 创建自定义对象检测数据处理器

让我们看看我们的数据目录。

```py
!tree . 
.
├── dataset
│   ├── annotations
│   └── images
│       ├── airplane
│       ├── face
│       └── motorcycle
```

数据集细分为两个文件夹：annotations（包含边界框起点和终点的 CSV 文件）和 images（进一步分为三个文件夹，每个文件夹代表我们今天将使用的类）。

因为我们将使用 PyTorch 自己的数据加载器，所以以数据加载器能够接受的方式预处理数据[是很重要的。`custom_tensor_dataset.py` 脚本将完全做到这一点。](https://pytorch.org/docs/stable/data.html)

```py
# import the necessary packages
from torch.utils.data import Dataset

class CustomTensorDataset(Dataset):
	# initialize the constructor
	def __init__(self, tensors, transforms=None):
		self.tensors = tensors
		self.transforms = transforms
```

我们创建了一个定制类 `CustomTensorDataset`，它继承自 `torch.utils.data.Dataset` 类（**第 4 行**）。这样，我们可以根据需要配置内部函数，同时保留 `torch.utils.data.Dataset` 类的核心属性。

在**的第 6-8 行**，构造函数 `__init__` 被创建。构造函数接受两个参数：

- `tensors`：三个张量的元组，即图像、标签和边界框坐标。
- `transforms`：将用于处理图像的 `torchvision.transforms` 实例。

```py
	def __getitem__(self, index):
		# grab the image, label, and its bounding box coordinates
		image = self.tensors[0][index]
		label = self.tensors[1][index]
		bbox = self.tensors[2][index]

		# transpose the image such that its channel dimension becomes
		# the leading one
		image = image.permute(2, 0, 1)

		# check to see if we have any image transformations to apply
		# and if so, apply them
		if self.transforms:
			image = self.transforms(image)

		# return a tuple of the images, labels, and bounding
		# box coordinates
		return (image, label, bbox)
```

因为我们使用的是自定义类，所以我们将覆盖父类（`Dataset`）的方法。因此，根据我们的需要改变了 `__getitem__` 方法。但是，首先，`tensor` 元组被解包到它的组成元素中（**第 12-14 行**）。

图像张量最初的形式是 `Height` × `Width` × `Channels`。然而，所有 PyTorch 模型都需要他们的输入成为**“通道优先”**相应地，`image.permute` 方法重新排列图像张量（**行 18**）。

我们在第 22 行和第 23 行上为 `torchvision.transforms` 实例添加了一个检查。如果检查结果为 `true`，图像将通过 `transform` 实例传递。此后，`__getitem__` 方法返回图像、标签和边界框。

```py
	def __len__(self):
		# return the size of the dataset
		return self.tensors[0].size(0)
```

我们要覆盖的第二个方法是 `__len__` 方法。它返回图像数据集张量的大小（**第 29-31 行**）。这就结束了 `custom_tensor_dataset.py` 脚本。

## 构建异议检测架构

谈到这个项目需要的模型，我们需要记住两件事。首先，为了避免额外的麻烦和有效的特征提取，我们将使用一个预先训练的模型作为基础模型。其次，基础模型将被分成两部分；盒式回归器和标签分类器。这两者都是独立的模型实体。

要记住的第二件事是，只有盒子回归器和标签分类器具有可训练的权重。预训练模型的重量将保持不变，如图**图 4** 所示。

考虑到这一点，让我们进入 `bbox_regressor.py`！

```py
# import the necessary packages
from torch.nn import Dropout
from torch.nn import Identity
from torch.nn import Linear
from torch.nn import Module
from torch.nn import ReLU
from torch.nn import Sequential
from torch.nn import Sigmoid

class ObjectDetector(Module):
	def __init__(self, baseModel, numClasses):
		super(ObjectDetector, self).__init__()

		# initialize the base model and the number of classes
		self.baseModel = baseModel
		self.numClasses = numClasses
```

对于定制模型 `ObjectDetector`，我们将使用 `torch.nn.Module` 作为父类（**第 10 行**）。对于构造函数 `__init__`，有两个外部参数；基本型号和标签数量（**第 11-16 行**）。

```py
		# build the regressor head for outputting the bounding box
		# coordinates
		self.regressor = Sequential(
			Linear(baseModel.fc.in_features, 128),
			ReLU(),
			Linear(128, 64),
			ReLU(),
			Linear(64, 32),
			ReLU(),
			Linear(32, 4),
			Sigmoid()
		)
```
