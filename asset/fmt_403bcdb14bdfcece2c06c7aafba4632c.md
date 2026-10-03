

# 使用 Keras 调谐器和 TensorFlow 轻松调整超参数

> 原文：<https://pyimagesearch.com/2021/06/07/easy-hyperparameter-tuning-with-keras-tuner-and-tensorflow/>

在本教程中，您将学习如何使用 Keras Tuner 软件包通过 Keras 和 TensorFlow 轻松进行超参数调谐。

本教程是我们关于超参数调优的四部分系列的第四部分：

1. [*使用 scikit-learn 和 Python*](https://pyimagesearch.com/2021/05/17/introduction-to-hyperparameter-tuning-with-scikit-learn-and-python/) 进行超参数调优的介绍（本系列的第一篇教程）
2. [*【网格搜索超参数调优】用 scikit-learn（GridSearchCV）*](https://pyimagesearch.com/2021/05/24/grid-search-hyperparameter-tuning-with-scikit-learn-gridsearchcv/)（教程来自两周前）
3. [*用 scikit-learn、Keras 和 TensorFlow*](https://pyimagesearch.com/2021/05/31/hyperparameter-tuning-for-deep-learning-with-scikit-learn-keras-and-tensorflow/) 进行深度学习的超参数调优（上周的帖子）
4. *使用 Keras 调谐器和 TensorFlow 轻松调整超参数*（今天的帖子）

上周我们学习了如何使用 scikit-learn 与 Keras 和 TensorFlow 进行交互，以执行随机交叉验证的超参数搜索。

然而，还有更先进的超参数调整算法，包括**贝叶斯超参数优化**和**超带**，这是对传统随机超参数搜索的适应和改进。

贝叶斯优化和 Hyperband 都在 [keras 调谐器包](https://keras-team.github.io/keras-tuner/)中实现。正如我们将看到的，在您自己的深度学习脚本中使用 Keras Tuner 就像单个导入和单个类实例化一样简单——从那里开始，它就像训练您的神经网络一样简单！

除了易于使用，你会发现 Keras 调谐器：

1. 集成到您现有的深度学习培训管道中，只需最少的代码更改
2. 实现新的超参数调整算法
3. 可以用最少的努力提高准确性

**要了解如何使用 Keras Tuner 调整超参数，** ***继续阅读。***

## 使用 Keras 调谐器和 TensorFlow 轻松调谐超参数

在本教程的第一部分，我们将讨论 Keras Tuner 包，包括它如何帮助用最少的代码自动调整模型的超参数。

然后，我们将配置我们的开发环境，并检查我们的项目目录结构。

我们今天要回顾几个 Python 脚本，包括：

1. 我们的配置文件
2. 模型架构定义（我们将调整超参数，包括 CONV 层中的过滤器数量、学习速率等。）
3. 绘制我们训练历史的实用程序
4. 一个驱动程序脚本，它将所有部分粘合在一起，并允许我们测试各种超参数优化算法，包括贝叶斯优化、超波段和传统的随机搜索

我们将讨论我们的结果来结束本教程。

### 什么是 Keras Tuner，它如何帮助我们自动调整超参数？

[上周，您学习了如何使用 scikit-learn 的超参数搜索功能](https://pyimagesearch.com/2021/05/31/hyperparameter-tuning-for-deep-learning-with-scikit-learn-keras-and-tensorflow/)来调整基本前馈神经网络的超参数（包括批量大小、要训练的时期数、学习速率和给定层中的节点数）。

虽然这种方法工作得很好（并且给了我们一个很好的准确性提升），但是代码并不一定“漂亮”。

更重要的是，*它使我们不容易调整模型架构的“内部”参数*（例如，CONV 层中过滤器的数量、步幅大小、池的大小、辍学率等。）。

像 [keras tuner](https://keras-team.github.io/keras-tuner/) 这样的库使得以一种*有机的方式*将超参数优化实现到我们的训练脚本中变得非常简单：

* 当我们实现我们的模型架构时，我们定义我们想要为给定的参数搜索什么范围（例如，我们的第一 CONV 层中的过滤器的数量，第二 CONV 层中的过滤器的数量，等等。）
* 然后我们定义一个`Hyperband`、`RandomSearch`或`BayesianOptimization`的实例
* keras tuner 包负责剩下的工作，运行多次试验，直到我们收敛到最佳的超参数集

这听起来可能很复杂，但是一旦你深入研究了代码，这就很容易了。

此外，如果您有兴趣了解更多关于 Hyperband 算法的信息，请务必阅读李等人的 2018 年出版物，[*Hyperband：一种基于 Bandit 的超参数优化新方法*](https://arxiv.org/abs/1603.06560)。

要了解关于贝叶斯超参数优化的更多信息，请参考多伦多大学教授兼研究员[罗杰·格罗斯](https://www.cs.toronto.edu/~rgrosse/)的[幻灯片](http://www.cs.toronto.edu/~rgrosse/courses/csc321_2017/slides/lec21.pdf)。

### 配置您的开发环境

要遵循本指南，您需要安装 TensorFlow、OpenCV、scikit-learn 和 Keras Tuner。

所有这些软件包都是 pip 可安装的：

```py
$ pip install tensorflow # use "tensorflow-gpu" if you have a GPU
$ pip install opencv-contrib-python
$ pip install scikit-learn
$ pip install keras-tuner
```

此外，这两个指南提供了在您的计算机上安装 Keras 和 TensorFlow 的更多详细信息、帮助和提示：

* [*如何在 Ubuntu 上安装 tensor flow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)
* [*如何在 macOS 上安装 tensor flow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)

这两个教程都有助于在一个方便的 Python 虚拟环境中为您的系统配置这篇博客文章所需的所有软件。

### 在配置开发环境时遇到了问题？

说了这么多，你是：

* 时间紧迫？
* 了解你雇主的行政锁定系统？
* 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
* **准备好在您的 Windows、macOS 或 Linux 系统上运行代码** ***？***

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是** ***预先配置的*** **，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！** 无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

### 项目结构

在我们可以使用 Keras Tuner 来调优我们的 Keras/TensorFlow 模型的超参数之前，让我们首先回顾一下我们的项目目录结构。

通过访问本教程的 ***【下载】*** 部分来检索源代码。

从那里，您将看到以下目录结构：

```py
$ tree . --dirsfirst --filelimit 10
.
├── output
│   ├── bayesian [12 entries exceeds filelimit, not opening dir]
│   ├── hyperband [79 entries exceeds filelimit, not opening dir]
│   └── random [12 entries exceeds filelimit, not opening dir]
│   ├── bayesian_plot.png
│   ├── hyperband_plot.png
│   └── random_plot.png
├── pyimagesearch
│   ├── __init__.py
│   ├── config.py
│   ├── model.py
│   └── utils.py
└── train.py

2 directories, 8 files
```

在`pyimagesearch`模块中，我们有三个 Python 脚本：

1. `config.py`：包含重要的配置选项，例如输出路径目录、输入图像尺寸以及数据集中唯一类标签的数量
2. `model.py`：包含`build_model`函数，负责实例化我们模型架构的一个实例；该函数设置将要调整的超参数以及每个超参数的适当取值范围
3. `utils.py`：实现`save_plot`，一个助手/便利函数，生成训练历史图

`train.py`脚本使用`pyimagesearch`模块中的每个实现来执行三种类型的超参数搜索：

1. 超波段
2. 随意
3. 贝叶斯优化

每个实验的结果都保存在`output`目录中。为每个实验使用专用输出目录的主要好处是，您可以启动、停止和恢复超参数调整实验。这一点*尤其重要*，因为超参数调整可能需要相当长的时间。

### 创建我们的配置文件

在使用 Keras Tuner 优化超参数之前，我们首先需要创建一个配置文件来存储重要的变量。

打开项目目录结构中的`config.py`文件，插入以下代码：

```py
# define the path to our output directory
OUTPUT_PATH = "output"

# initialize the input shape and number of classes
INPUT_SHAPE = (28, 28, 1)
NUM_CLASSES = 10
```

**第 2 行**定义了我们的输出目录路径（即存储训练历史图和超参数调整实验日志的位置）。

在这里，我们定义了数据集中图像的输入空间维度以及唯一类标签的总数（**第 5 行和第 6 行**）。

下面我们定义我们的训练变量：

```py
# define the total number of epochs to train, batch size, and the
# early stopping patience
EPOCHS = 50
BS = 32
EARLY_STOPPING_PATIENCE = 5
```

对于每个实验，我们将允许我们的模型训练*最大*的`50`个时期。我们将在每个实验中使用批量`32`。

对于没有显示有希望迹象的短路实验，我们定义了一个早期停止耐心`5`，这意味着如果我们的精度在`5`个时期后没有提高，我们将终止训练过程，并继续进行下一组超参数。

调整超参数是一个计算量非常大的过程。如果我们可以通过取消表现不佳的实验来减少需要进行的实验数量，我们就可以节省大量的时间。

### 实现我们的绘图助手功能

在为我们的模型找到最佳超参数后，我们将希望在这些超参数上训练模型，并绘制我们的训练历史（包括训练集和验证集的损失和准确性）。

为了简化这个过程，我们可以在`utils.py`文件中定义一个`save_plot`助手函数。

现在打开这个文件，让我们来看看：

```py
# set the matplotlib backend so figures can be saved in the background
import matplotlib
matplotlib.use("Agg")

# import the necessary package
import matplotlib.pyplot as plt

def save_plot(H, path):
	# plot the training loss and accuracy
	plt.style.use("ggplot")
	plt.figure()
	plt.plot(H.history["loss"], label="train_loss")
	plt.plot(H.history["val_loss"], label="val_loss")
	plt.plot(H.history["accuracy"], label="train_acc")
	plt.plot(H.history["val_accuracy"], label="val_acc")
	plt.title("Training Loss and Accuracy")
	plt.xlabel("Epoch #")
	plt.ylabel("Loss/Accuracy")
	plt.legend()
	plt.savefig(path)
```

`save_plot`函数需要我们传入两个变量：通过调用`model.fit`获得的训练历史`H`和输出图的`path`。

然后，我们绘制训练损失、验证损失、训练准确度和验证准确度。

结果图保存到输出`path`。

### 创建我们的 CNN

可以说，本教程最重要的部分是定义我们的 CNN 架构，也就是说，因为这是我们设置想要调谐的超参数的地方。

打开`pyimagesearch`模块内的`model.py`文件，让我们看看发生了什么：

```py
# import the necessary packages
from . import config
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import BatchNormalization
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import MaxPooling2D
from tensorflow.keras.layers import Activation
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dropout
from tensorflow.keras.layers import Dense
from tensorflow.keras.optimizers import Adam
```

**2-11 行**导入我们需要的包。请注意我们是如何导入我们在本指南前面创建的`config`文件的。

如果您以前使用 Keras 和 TensorFlow 创建过 CNN，那么这些导入的其余部分对您来说应该很熟悉。如果没有，建议你看我的 [Keras 教程](https://pyimagesearch.com/2018/09/10/keras-tutorial-how-to-get-started-with-keras-deep-learning-and-python/)，连同我的书 [*用 Python 进行计算机视觉的深度学习*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/) *。*

现在让我们构建我们的模型：

```py
def build_model(hp):
	# initialize the model along with the input shape and channel
	# dimension
	model = Sequential()
	inputShape = config.INPUT_SHAPE
	chanDim = -1

	# first CONV => RELU => POOL layer set
	model.add(Conv2D(
		hp.Int("conv_1", min_value=32, max_value=96, step=32),
		(3, 3), padding="same", input_shape=inputShape))
	model.add(Activation("relu"))
	model.add(BatchNormalization(axis=chanDim))
	model.add(MaxPooling2D(pool_size=(2, 2)))
```

`build_model`函数接受单个对象`hp`，这是我们从 Keras Tuner 得到的超参数调整对象。在本教程的后面，我们将在我们的驱动脚本`train.py`中创建`hp`。

**第 16-18 行**初始化我们的`model`，获取我们数据集中输入图像的空间维度，并设置通道排序（假设“通道最后”）。

从那里，**行 21-26** 定义了我们的第一个 conv =>=>池层集，最重要的一行是**行 22。**

这里，我们定义了第一个要搜索的超参数——conv 层中过滤器的数量。

由于 CONV 层中滤镜的数量是一个整数，我们使用`hp.Int`创建一个整数超参数对象。

超参数被命名为`conv_1`，可以接受范围*【32，96】*内的值，步长为`32`。这意味着`conv_1`的有效值是`32, 64, 96`。

我们的超参数调谐器将*自动*为这个 CONV 层选择最大化精度的最佳值。

同样，我们对第二个 CONV => RELU = >池层集做同样的事情：

