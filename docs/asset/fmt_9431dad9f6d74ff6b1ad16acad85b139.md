

# 对象检测：使用 Keras、TensorFlow 和深度学习的包围盒回归

> 原文：<https://pyimagesearch.com/2020/10/05/object-detection-bounding-box-regression-with-keras-tensorflow-and-deep-learning/>

在本教程中，您将学习如何训练一个自定义深度学习模型，通过 Keras 和 TensorFlow 的边界框回归来执行对象检测。

今天的教程受到了我从 PyImageSearch 读者 Kyle 那里收到的一条消息的启发：

> *嗨，阿德里安，*
>
> *非常感谢你的* [关于区域提议物体探测器的四部分系列教程。](https://pyimagesearch.com/2020/07/13/r-cnn-object-detection-with-keras-tensorflow-and-deep-learning/) *它帮助我了解了 R-CNN 物体探测器的基本工作原理。*
>
> 但是我对“包围盒回归”这个术语有点困惑那是什么意思？包围盒回归是如何工作的？包围盒回归如何预测图像中对象的位置？

问得好，凯尔。

基本的 R-CNN 物体检测器[，比如我们在 PyImageSearch 博客](https://pyimagesearch.com/2020/07/13/r-cnn-object-detection-with-keras-tensorflow-and-deep-learning/)上提到的那些，依赖于**区域提议**生成器的概念。

这些区域提议算法（例如，选择性搜索）检查输入图像，然后识别潜在对象*可能*在哪里。请记住，他们完全不知道*是否*一个物体存在于一个给定的位置，只知道图像的区域*看起来很有趣*并需要进一步检查。

在 Girshick 等人的 R-CNN 的经典实现中，这些区域建议用于从预训练的 CNN（减去全连接层头）中提取输出特征，然后输入到 SVM 中进行最终分类。**在该实现中，来自区域提议的位置被视为*边界框*，而 SVM 为边界框区域产生了*类别标签*。**

本质上，最初的 R-CNN 架构实际上并没有“学习”如何检测边界框——它是*而不是*端到端可训练的（未来的迭代，如更快的 R-CNN，实际上*是*端到端可训练的）。

但这也带来了问题：

*   如果我们想训练一个端到端的物体探测器呢？
*   有没有可能构建一个可以输出边界框坐标的 CNN 架构，这样我们就可以真正地*训练*这个模型来做出更好的物体探测器预测？
*   如果是这样，我们如何着手训练这样一个模型？

所有这些问题的关键在于**边界框回归**的概念，这正是我们今天要讨论的内容。在本教程结束时，您将拥有一个端到端的可训练对象检测器，能够为图像中的对象生成*边界框预测*和*类别标签预测*。

**要了解如何使用 Keras、TensorFlow 和深度学习通过包围盒回归来执行对象检测，*请继续阅读。***

## **物体检测：使用 Keras、TensorFlow 和深度学习的包围盒回归**

在本教程的第一部分，我们将简要讨论包围盒回归的概念，以及如何使用它来训练端到端的对象检测器。

然后，我们将讨论用于训练边界框回归器的数据集。

从那里，我们将回顾项目的目录结构，以及一个简单的 Python 配置文件（因为我们的实现跨越多个文件）。给定我们的配置文件，我们将能够实现一个脚本，通过 Keras 和 TensorFlow 的包围盒回归来实际训练我们的对象检测模型。

训练好我们的模型后，我们将实现第二个 Python 脚本，这个脚本处理新输入图像上的*推理*（即，进行对象检测预测）。

我们开始吧！

### **什么是包围盒回归？**

我们可能都熟悉通过深度神经网络进行图像分类的概念。执行图像分类时，我们：

1.  向 CNN 展示输入图像
2.  向前通过 CNN
3.  输出一个包含 *N* 个元素的向量，其中 *N* 是类别标签的总数
4.  选择具有最大概率的类别标签作为我们最终预测的类别标签

**从根本上讲，我们可以把图像分类看作是预测一个*类标签*。**

但不幸的是，这种类型的模型不能转化为对象检测。我们不可能为输入图像中的（x，y）坐标边界框的每个可能组合*构造一个类别标签*。

相反，我们需要依赖一种不同类型的机器学习模型，称为**回归。**与产生标签的分类不同，**回归使我们能够预测连续值。**

通常，回归模型适用于以下问题：

*   预测房屋价格（[，我们在本教程中实际上已经做过](https://pyimagesearch.com/2019/02/04/keras-multiple-inputs-and-mixed-data/)
*   预测股票市场
*   确定疾病在人群中传播的速度
*   *等。*

这里的要点是，回归模型的输出*不像分类模型那样局限于被离散化到“箱”中（记住，分类模型只能输出一个类标签，仅此而已）。*

相反，回归模型可以输出特定范围内的任何真实值。

通常，我们在训练期间将值的输出范围缩放到*【0，1】*，然后在预测之后将输出缩放回来（如果需要）。

**为了执行用于对象检测的包围盒回归，我们需要做的就是调整我们的网络架构：**

1.  在网络的顶端，放置一个具有四个神经元的全连接层，分别对应于左上和右下（x，y）坐标。
2.  给定四个神经元层，实现一个 sigmoid 激活函数，使得输出在范围 *[0，1]内返回。*
3.  对训练数据使用诸如均方误差或平均绝对误差的损失函数来训练模型，该训练数据包括（1）输入图像和（2）图像中对象的边界框。

在训练之后，我们可以向我们的包围盒回归器网络呈现输入图像。然后，我们的网络将执行向前传递，然后实际上*预测*对象的输出边界框坐标。

在本教程中，我们将通过包围盒回归为一个*单类*对象检测，但下周我们将把它扩展到*多类*对象检测。

### **我们的对象检测和包围盒回归数据集**

我们今天在这里使用的示例数据集是 CALTECH-101 数据集的子集，可用于训练对象检测模型。

具体来说，我们将使用由 **800 张图像**和图像中飞机的相应边界框坐标组成的**飞机**类。我已经在**图 2** 中包含了飞机示例图像的子集。

我们的目标是训练一个能够准确预测输入图像中飞机边界框坐标的目标检测器。

***注意：**没有必要从加州理工学院 101 的网站上下载完整的数据集。我已经在与本教程相关的**“下载”**部分包含了飞机图像的子集，包括一个 CSV 文件的边界框。*

### 配置您的开发环境

要针对本教程配置您的系统，我建议您遵循以下任一教程：

*   [*如何在 Ubuntu 上安装 tensor flow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)
*   [*如何在 macOS 上安装 tensor flow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)

这两个教程都将帮助您在一个方便的 Python 虚拟环境中，用这篇博文所需的所有软件来配置您的系统。

**这样说来，你是：**

*   时间紧迫？
*   在你雇主被行政锁定的笔记本电脑上学习？
*   想要跳过与包管理器、bash/ZSH 概要文件和虚拟环境的争论吗？
*   准备好立即运行代码了吗（并尽情地试验它）？

那今天就加入 [PyImageSearch 加](https://pyimagesearch.com/pyimagesearch-plus/)吧！在您的浏览器 — *中访问运行在**谷歌的 Colab 生态系统*上的 PyImageSearch 教程 **Jupyter 笔记本**！****

### **项目结构**

去拿吧。本教程的 ***【下载】*** 部分的 zip 文件。在里面，您将找到数据子集以及我们的项目文件：

```py
$ tree --dirsfirst --filelimit 10
.
├── dataset
│   ├── images [800 entries]
│   └── airplanes.csv
├── output
│   ├── detector.h5
│   ├── plot.png
│   └── test_images.txt
├── pyimagesearch
│   ├── __init__.py
│   └── config.py
├── predict.py
└── train.py

4 directories, 8 files
```

### **创建我们的配置文件**

在实现边界框回归训练脚本之前，我们需要创建一个简单的 Python 配置文件，该文件将存储在训练和预测脚本中重用的变量，包括图像路径、模型路径等。

打开`config.py`文件，让我们看一看：

```py
# import the necessary packages
import os

# define the base path to the input dataset and then use it to derive
# the path to the images directory and annotation CSV file
BASE_PATH = "dataset"
IMAGES_PATH = os.path.sep.join([BASE_PATH, "images"])
ANNOTS_PATH = os.path.sep.join([BASE_PATH, "airplanes.csv"])
```

```py
# define the path to the base output directory
BASE_OUTPUT = "output"

# define the path to the output serialized model, model training plot,
# and testing image filenames
MODEL_PATH = os.path.sep.join([BASE_OUTPUT, "detector.h5"])
PLOT_PATH = os.path.sep.join([BASE_OUTPUT, "plot.png"])
TEST_FILENAMES = os.path.sep.join([BASE_OUTPUT, "test_images.txt"])
```

```py
# initialize our initial learning rate, number of epochs to train
# for, and the batch size
INIT_LR = 1e-4
NUM_EPOCHS = 25
BATCH_SIZE = 32
```

我们的深度学习超参数包括初始学习速率、时期数和批量大小。这些参数放在一个方便的地方，以便您可以跟踪您的实验输入和结果。

### **用 Keras 和 TensorFlow 实现我们的包围盒回归训练脚本**

实现了配置文件后，我们可以开始创建边界框回归训练脚本了。

该脚本将负责：

1.  从磁盘加载我们的飞机训练数据（即类标签和边界框坐标）
2.  从磁盘加载 VGG16（在 ImageNet 上预先训练），从网络中移除完全连接的分类层头，并插入我们的边界框回归层头
3.  在我们的训练数据上微调包围盒回归图层头

我假设你已经习惯了[修改网络架构并对其进行微调](https://pyimagesearch.com/2019/06/03/fine-tuning-with-keras-and-deep-learning/)。

如果您对这个概念还不太熟悉，我建议您在继续之前阅读上面链接的文章。

边界框回归是一个最好通过代码解释的概念，所以打开项目目录中的`train.py`文件，让我们开始工作：

```py
# import the necessary packages
from pyimagesearch import config
from tensorflow.keras.applications import VGG16
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dense
from tensorflow.keras.layers import Input
from tensorflow.keras.models import Model
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.preprocessing.image import img_to_array
from tensorflow.keras.preprocessing.image import load_img
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
import numpy as np
import cv2
import os
```

我们的训练脚本从选择导入开始。其中包括：

*   `config`：我们在上一节开发的配置文件，由路径和超参数组成
*   `VGG16`：CNN 架构作为我们微调方法的基础网络
*   `tf.keras`：从 TensorFlow/Keras 导入，包括图层类型、优化器和图像加载/预处理例程
*   `train_test_split`：Scikit-learn 的便利实用程序，用于将我们的网络分成训练和测试子集
*   `matplotlib`：Python 的事实绘图包
*   `numpy`：Python 的标准数值处理库
*   `cv2`：OpenCV

同样，您需要遵循*“配置您的开发环境”*一节，以确保您已经安装了所有必要的软件，或者选择在 Jupyter 笔记本中运行该脚本。

现在，我们的环境已经准备就绪，包也已导入，让我们来处理我们的数据：

```py
# load the contents of the CSV annotations file
print("[INFO] loading dataset...")
rows = open(config.ANNOTS_PATH).read().strip().split("\n")

# initialize the list of data (images), our target output predictions
# (bounding box coordinates), along with the filenames of the
# individual images
data = []
targets = []
filenames = []
```

这里，我们加载我们的边界框注释 CSV 数据（**第 19 行**）。文件中的每条记录都由一个图像文件名和与该图像关联的任何对象边界框组成。

然后我们进行三次列表初始化：

*   `data`：即将容纳我们所有的图像
*   `targets`：很快就会拥有我们所有的预测和包围盒坐标
*   `filenames`：与实际图像相关联的文件名`data`

这是三个相互对应的独立列表。我们现在开始一个循环，试图从 CSV 数据填充列表：

```py
# loop over the rows
for row in rows:
    # break the row into the filename and bounding box coordinates
    row = row.split(",")
    (filename, startX, startY, endX, endY) = row
```

遍历 CSV 文件中的所有行（**第 29 行**），我们的第一步是解开特定条目的`filename`和边界框坐标（**第 31 行和第 32 行**）。

为了对 CSV 数据有所了解，让我们来看一下内部情况：

```py
image_0001.jpg,49,30,349,137
image_0002.jpg,59,35,342,153
image_0003.jpg,47,36,331,135
image_0004.jpg,47,24,342,141
image_0005.jpg,48,18,339,146
image_0006.jpg,48,24,344,126
image_0007.jpg,49,23,344,122
image_0008.jpg,51,29,344,119
image_0009.jpg,50,29,344,137
image_0010.jpg,55,32,335,106
```

如您所见，每行包含五个元素：

1.  文件名
2.  起始*x*-坐标
3.  开始 *y* 坐标
4.  终点*x*-坐标
5.  终点*y*-坐标

这些正是我们脚本的第 32 行**解包到这个循环迭代的便利变量中的值。**

我们仍在循环中工作，接下来我们将加载一个图像：

```py
    # derive the path to the input image, load the image (in OpenCV
    # format), and grab its dimensions
    imagePath = os.path.sep.join([config.IMAGES_PATH, filename])
    image = cv2.imread(imagePath)
    (h, w) = image.shape[:2]

    # scale the bounding box coordinates relative to the spatial
    # dimensions of the input image
    startX = float(startX) / w
    startY = float(startY) / h
    endX = float(endX) / w
    endY = float(endY) / h
```

让我们结束我们的循环：

