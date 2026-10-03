

# 使用 Keras、TensorFlow 和深度学习进行标签平滑

> 原文：<https://pyimagesearch.com/2019/12/30/label-smoothing-with-keras-tensorflow-and-deep-learning/>

[![](img/bc33e9676f3a7d67162daf27b76f570d.png)](https://pyimagesearch.com/wp-content/uploads/2019/12/keras_label_smoothing_header.jpg)

在本教程中，您将学习使用 Keras、TensorFlow 和深度学习实现标注平滑的两种方法。

当训练你自己的定制深度神经网络时，有两个关键问题你应该不断地问自己：

1. 我是否让过度适应我的训练数据？
2. 我的模型*会将*推广到我的训练和测试分割之外的数据吗？

**正则化方法**用于帮助克服过度拟合，并帮助我们的模型泛化。正则化方法的例子包括丢弃、L2 权重衰减、数据扩充等。

然而，还有另一个我们还没有讨论的正则化技术*—**标签平滑。***

标签平滑：

* 将“硬”类别标签分配转换为“软”标签分配。
* 对标签本身直接操作*。*
* 实现起来非常简单。
* 可以产生一个更好的模型。

在本教程的剩余部分，我将向您展示如何实现标签平滑，并在训练您自己的自定义神经网络时使用它。

**要了解更多关于使用 Keras 和 TensorFlow 进行标签平滑的信息，*请继续阅读！***

## 使用 Keras、TensorFlow 和深度学习进行标签平滑

在本教程的第一部分，我将解决三个问题：

1. 什么是标签平滑？
2. 为什么我们要应用标签平滑？
3. 标签平滑如何改进我们的输出模型？

在这里，我将向您展示使用 Keras 和 TensorFlow 实现标注平滑的两种方法：

1. 通过**显式更新你的标签列表**来平滑标签
2. 使用损失函数进行标签平滑

然后，我们将使用这两种方法训练我们自己的定制模型，并检查结果。

### 什么是标注平滑，我们为什么要使用它？

当执行图像分类任务时，我们通常认为标签是硬的二进制分配。

例如，让我们考虑来自 MNIST 数据集的以下图像：

[![](img/fe803dc90e6e1f9885add86b2119d524.png)](https://pyimagesearch.com/wp-content/uploads/2019/12/keras_label_smoothing_mnist_digit.png)

**Figure 1:** Label smoothing with Keras, TensorFlow, and Deep Learning is a regularization technique with a goal of enabling your model to generalize to new data better.

这个数字显然是一个*“7”*，如果我们写出这个数据点的独热编码标签向量，它将看起来像下面这样：

`[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0]`

注意我们在这里是如何执行**硬标签赋值的**：向量中的所有条目都是 `0` *，除了第 8 个索引（对应于数字 7）的*是一个`1`。

硬标签分配对我们来说是很自然的，并映射到我们的大脑希望如何有效地将信息分类并存储在标签和包装整齐的盒子中。

例如，我们会看着**图 1** 并说类似这样的话：

“我确定那是一个 7。我要给它贴上 7 的标签，把它放进‘7’的盒子里。”

说下面的话会觉得尴尬和不直观：

“嗯，我肯定那是一个 7。但即使我 100%确定这是一个 7，我还是会把这 7 的 90%放在‘7’框中，然后把剩下的 10%分到所有的框中，这样我的大脑就不会过度适应‘7’的样子。”

如果我们将软标签分配应用到上面的独热编码向量，它现在看起来像这样：

`[0.01 0.01 0.01 0.01 0.01 0.01 0.01 0.91 0.01 0.01]`

注意如何对值列表求和等于`1`，就像在原始的独热编码向量中一样。

这种类型的标签分配称为**软标签分配**。

与类别标签为二元的硬标签分配不同（即一个类别为正，所有其他类别为负），软标签分配允许：

* 概率最大的正类
* 而所有其他类别的概率非常小

那么，为什么要大费周章呢？

答案是，我们不希望我们的模型对其预测过于自信。

通过应用标签平滑，我们可以降低模型的可信度，并防止它陷入过度拟合发生的损失景观的深裂缝中。

对于标签平滑的数学讨论，我推荐阅读毛蕾的文章。

此外，请务必阅读 Müller 等人 2019 年的论文 *[标签平滑何时有帮助？](https://arxiv.org/abs/1906.02629)* 同贺在艾尔讯 s *[卷积神经网络图像分类小窍门](https://arxiv.org/abs/1812.01187)* 标签平滑详细研究。

在本教程的剩余部分，我将向您展示如何使用 Keras 和 TensorFlow 实现标签平滑。

### 项目结构

继续从今天教程的 ***【下载】*** 部分获取今天的文件。

一旦您提取了文件，您可以使用如图所示的`tree`命令来查看项目结构：

```py
$ tree --dirsfirst
.
├── pyimagesearch
│   ├── __init__.py
│   ├── learning_rate_schedulers.py
│   └── minigooglenet.py
├── label_smoothing_func.py
├── label_smoothing_loss.py
├── plot_func.png
└── plot_loss.png

1 directory, 7 files
```

在`pyimagesearch`模块中，您会发现两个文件：

* `learning_rate_schedulers.py`：一定要参考之前的 PyImageSearch 教程 [*Keras 学习率调度器和衰减*](https://pyimagesearch.com/2019/07/22/keras-learning-rate-schedules-and-decay/)。
* 迷你谷歌网是我们将利用的 CNN 架构。关于模型架构的更多细节，一定要参考我的书， [*用 Python 进行计算机视觉的深度学习*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/) 。

我们今天将*不*讨论上述实现，而是将重点放在我们的两种标签平滑方法上：

1. **方法#1** 通过显式更新`label_smoothing_func.py`中的标签列表来使用标签平滑。
2. **方法#2** 包括使用`label_smoothing_loss.py`中的张量流/Keras 损失函数进行标签平滑。

### 方法 1：通过显式更新标注列表来平滑标注

我们将看到的第一个标签平滑实现**在一次性编码**后直接修改我们的标签——我们需要做的就是实现一个简单的定制函数。

让我们开始吧。

打开项目结构中的`label_smoothing_func.py`文件，插入以下代码：

```py
# set the matplotlib backend so figures can be saved in the background
import matplotlib
matplotlib.use("Agg")

# import the necessary packages
from pyimagesearch.learning_rate_schedulers import PolynomialDecay
from pyimagesearch.minigooglenet import MiniGoogLeNet
from sklearn.metrics import classification_report
from sklearn.preprocessing import LabelBinarizer
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.callbacks import LearningRateScheduler
from tensorflow.keras.optimizers import SGD
from tensorflow.keras.datasets import cifar10
import matplotlib.pyplot as plt
import numpy as np
import argparse
```

**第 2-16 行**导入我们的包、模块、类和函数。特别是，我们将使用 scikit-learn `LabelBinarizer`（**第 9 行**）。

方法#1 的**核心在于`smooth_labels`函数**：

```py
def smooth_labels(labels, factor=0.1):
    # smooth the labels
    labels *= (1 - factor)
    labels += (factor / labels.shape[1])

    # returned the smoothed labels
    return labels
```

**第 18 行**定义了`smooth_labels`功能。该函数接受两个参数：

* `labels`：包含数据集中所有数据点的*的独热编码标签。
* `factor`：可选的“平滑因子”默认设置为 10%。

`smooth_labels`函数的其余部分是**,最好用一个两步示例来解释。**

**首先，**让我们假设下面的独热编码向量被提供给我们的函数：

`[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0]`

注意我们在这里有一个硬标签分配——真正的类标签是`1`而所有其他的都是 `0`。

**第 20 行**将我们的`1`硬分配标签减去供应的`factor`数量。使用`factor=0.1`，在**线 20** 上的操作产生以下向量：

`[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.9, 0.0, 0.0]`

注意`1.0`的硬赋值是如何被降到`0.9`的。

下一步是对向量中的其余类别标签应用*非常小的*置信度。

我们通过用`factor`除以可能的类标签总数来完成这个任务。在我们的例子中，有`10`个可能的类标签，因此当`factor=0.1`时，我们有`0.1 / 10 = 0.01`——那个值被加到我们在**行 21** 的向量上，结果是：

`[0.01 0.01 0.01 0.01 0.01 0.01 0.01 0.91 0.01 0.01]`

注意这里的“不正确的”类有非常小的可信度。这看起来不多，但在实践中，它可以帮助我们的模型避免过拟合。

最后，**第 24 行**将平滑后的标签返回给调用函数。

***注：**`smooth_labels`函数部分来自[程维的文章](https://www.dlology.com/blog/bag-of-tricks-for-image-classification-with-convolutional-neural-networks-in-keras/)，其中他们讨论了**用卷积神经网络进行图像分类的技巧**论文。如果您对文章中的实现感兴趣，请务必阅读这篇文章。*

让我们继续实施：

```py
# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-s", "--smoothing", type=float, default=0.1,
    help="amount of label smoothing to be applied")
ap.add_argument("-p", "--plot", type=str, default="plot.png",
    help="path to output plot file")
args = vars(ap.parse_args())
```

我们的两个[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)包括：

* `--smoothing`：平滑`factor`（参考上面的`smooth_labels`函数和例子）。
* `--plot`：输出绘图文件的路径。

让我们准备好超参数和数据：

```py
# define the total number of epochs to train for, initial learning
# rate, and batch size
NUM_EPOCHS = 70
INIT_LR = 5e-3
BATCH_SIZE = 64

# initialize the label names for the CIFAR-10 dataset
labelNames = ["airplane", "automobile", "bird", "cat", "deer", "dog",
    "frog", "horse", "ship", "truck"]

# load the training and testing data, converting the images from
# integers to floats
print("[INFO] loading CIFAR-10 data...")
((trainX, trainY), (testX, testY)) = cifar10.load_data()
trainX = trainX.astype("float")
testX = testX.astype("float")

# apply mean subtraction to the data
mean = np.mean(trainX, axis=0)
trainX -= mean
testX -= mean
```

**第 36-38 行**初始化三个训练超参数，包括要训练的总时期数、初始学习率和批量大小。

**第 41 和 42 行**然后为 [CIFAR-10 数据集](https://www.cs.toronto.edu/~kriz/cifar.html)初始化我们的类`labelNames`。

**第 47-49 行**处理加载 CIFAR-10 数据集。

均值减法（Mean subtraction）是一种标准化形式，包含在使用 Python 的 [*计算机视觉深度学习的*实践者包*中，通过**行 52-54** 应用于数据。*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)

让我们**通过方法#1 应用标签平滑**：

```py
# convert the labels from integers to vectors, converting the data
# type to floats so we can apply label smoothing
lb = LabelBinarizer()
trainY = lb.fit_transform(trainY)
testY = lb.transform(testY)
trainY = trainY.astype("float")
testY = testY.astype("float")

# apply label smoothing to the *training labels only*
print("[INFO] smoothing amount: {}".format(args["smoothing"]))
print("[INFO] before smoothing: {}".format(trainY[0]))
trainY = smooth_labels(trainY, args["smoothing"])
print("[INFO] after smoothing: {}".format(trainY[0]))
```

**第 58-62 行**对标签进行一次性编码，并将其转换为浮点数。

**第 67 行**使用我们的`smooth_labels`函数应用标签平滑。

在这里，我们将准备数据扩充和我们的学习率调度程序：

