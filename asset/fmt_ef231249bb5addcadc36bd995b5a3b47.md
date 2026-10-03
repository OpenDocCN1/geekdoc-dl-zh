

# Keras：开始、停止和恢复训练

> 原文：<https://pyimagesearch.com/2019/09/23/keras-starting-stopping-and-resuming-training/>

[![](img/dd43337ee371a674ee02ee083d355db4.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/keras_start_stop_resume_header.jpg)

在本教程中，您将学习如何使用 Keras 来训练神经网络，停止训练，更新您的学习率，然后使用新的学习率从您停止的地方继续训练。使用这种方法，您可以提高精确度，同时减少模型损失。

今天的教程是受我从张敏的 PyImageSearch 读者那里收到的一个问题的启发。

张敏写道：

> 嗨，阿德里安，感谢你的图片搜索博客。我有两个问题：
>
> 首先，我正在进行我的毕业设计，我的大学允许我在他们的 GPU 机器上共享时间。问题是，我只能以两个小时为增量访问 GPU 机器——在我的两个小时结束后，我会自动从 GPU 启动。如何保存我的训练进度，安全地停止训练，然后从我停止的地方继续训练？
>
> 其次，我最初的实验并不顺利。我的模型很快跳到 80% 以上的准确率，但之后又停留了 50 个纪元。**我还能做些什么来提高我的模型准确性？** 我的导师说我应该考虑调整学习率，但我不确定该怎么做。
>
> 谢谢艾利安。

学习如何开始、停止和恢复训练深度学习模型是一项需要掌握的*超级重要的*技能——在你深度学习从业者职业生涯的某个时候，你会遇到类似张敏的情况：

*   您在 GPU 实例上的时间有限（这可能发生在 Google Colab 或使用 Amazon EC2 的更便宜的 spot 实例时）。
*   您的 SSH 连接中断，并且您忘记使用终端多路复用器来保存您的会话（例如 `screen` 或 `tmux`）。
*   你的深度学习平台会锁定并强制关闭。

想象一下，花整整一周的时间来训练一个最先进的深度神经网络… *结果你的模型却因为断电而丢失了！*

幸运的是，有一个解决方案，但是当这些情况发生时，你需要知道如何：

1.  获取在培训期间保存/序列化到磁盘的快照模型。
2.  将模型加载到内存中。
3.  从你停止的地方继续训练。

**其次，开始、停止、恢复训练是*手动调整学习率时的标准做法*：**

1.  开始训练您的模型，直到损失/准确性达到稳定水平
2.  每隔 *N* 个时期（通常是 *N={1，5，10}* ）给你的模型拍快照
3.  停止训练，通常通过 `ctrl + c` 强制退出
4.  打开你的代码编辑器，调整你的学习速度（通常降低一个数量级）
5.  回到您的终端，重新启动训练脚本，从最后一个模型权重快照开始

使用这种 `ctrl + c` 训练方法，你可以提高你的模型准确性，同时降低损失，得到更准确的模型。

调整学习速率的能力是任何一个深度学习实践者都需要掌握的关键技能，所以现在就花时间去学习和练习吧！

**学习如何开始、停止和恢复 Keras 训练，*继续阅读！***

## Keras：开始、停止和恢复训练

***2020-06-05 更新：** 此博文现已兼容 TensorFlow 2+！*

在这篇博文的第一部分，我们将讨论为什么我们想要开始、停止和恢复深度学习模型的训练。

我们还将讨论停止训练以降低你的学习率如何能够提高你的模型准确性（以及为什么学习率计划/衰减可能是不够的）。

在这里，我们将实现一个 Python 脚本来处理 Keras 的启动、停止和恢复训练。

然后，我将向您介绍整个培训过程，包括：

1.  开始初始培训脚本
2.  监控损失/准确性
3.  注意损失/准确性何时趋于平稳
4.  停止训练
5.  降低你的学习速度
6.  用新的、降低的学习率从你停止的地方继续训练

使用这种训练方法，您通常能够提高模型的准确性。

让我们开始吧！

### 为什么我们需要开始、停止和恢复训练？

您可能需要开始、停止和恢复深度学习模型的训练有许多原因，但两个主要原因包括：

1.  **您的训练课程被终止，训练停止**（由于停电、GPU 课程超时等原因）。
2.  **需要调整你的学习率来提高模型精度**（通常通过降低学习率一个数量级）。

第二点尤其重要——如果你回过头去阅读开创性的 AlexNet、SqueezeNet、ResNet 等。你会发现论文的作者都说了一些类似的话：

> 我们开始用 SGD 优化器训练我们的模型，初始学习率为 `1e-1`。我们分别在第 30 和第 50 个时期将学习速度降低了一个数量级。

为什么下降学习率如此重要？它如何能导致一个更精确的模型？

为了探究这个问题，看一下下面在 CIFAR-10 数据集上训练的 ResNet-18 的图：

[![](img/434f8f83712c822b635738c0127c43cf.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/keras_start_stop_resume_resnet_cifar10.png)

**Figure 1：** Training ResNet-18 on the CIFAR-10 dataset. The characteristic drops in loss and increases in accuracy are evident of learning rate changes. Here, (1) training was stopped on epochs 30 and 50, (2) the learning rate was lowered, and (3) training was resumed. ([image source](https://github.com/raghakot/keras-resnet))

请注意，对于时段 1-29，在训练网络时会遇到一条相当“标准”的曲线：

1.  损失开始时非常高，但随后迅速下降
2.  准确度开始时非常低，但随后迅速上升
3.  最终损失和准确性趋于平稳

但是在第 30 纪元前后发生了什么呢？

为什么亏损下降得这么厉害？为什么准确度会提高这么多？

**出现这种行为的原因是因为：**

1.  训练被**停止**
2.  学习率**降低了一个数量级**
3.  然后训练**恢复**

同样的情况也发生在第 50 纪元——再次，训练停止，学习率降低，然后训练重新开始。

每次我们都会遇到一个典型的损失下降，然后精度略有增加。

随着学习率*变小*，学习率降低的影响*越来越小*的影响。

**最终，我们遇到了两个问题：**

1.  学习率变得非常小，这又使得权重更新非常小，因此模型不能取得任何有意义的进展。
2.  由于学习率低，我们开始过度适应。该模型下降到损失范围中的较低损失区域，过度适合训练数据，而不能推广到验证数据。

在上面图 1 中的**时期 50 之后，过拟合行为是明显的。**

注意验证损失是如何稳定下来的，甚至开始有所上升。与此同时，培训损失持续下降，这是过度适应的明显迹象。

降低你的学习率是在训练期间提高你的模型的准确性的一个很好的方法，只要意识到存在 (1) 一个收益递减点，以及 (2) 如果训练没有得到适当的监控，有可能过度拟合。

### 为什么不使用学习率调度器或衰减？

[![](img/514349c7459ec94f209d3c58c096d2ba.png)](https://pyimagesearch.com/wp-content/uploads/2019/07/keras_learning_rates_header.png)

**Figure 2：** Learning rate schedulers are great for some training applications; however, starting/stopping Keras training typically leads to more control over your deep learning model.

你可能想知道*“为什么不使用一个学习率计划程序？”*

我们可以使用许多学习率计划程序，包括：

*   [线性和多项式衰减](https://pyimagesearch.com/2019/07/22/keras-learning-rate-schedules-and-decay/)
*   [周期学习率](https://pyimagesearch.com/2019/07/29/cyclical-learning-rates-with-keras-and-deep-learning/) (CLRs)
*   Keras 的 `ReduceLROnPlateau` 类

**如果目标是通过降低学习率来提高模型的准确性，*那么为什么不仅仅依靠那些各自的时间表和课程呢？***

问得好。

***问题* 是你可能没有好主意：**

*   要训练的大概历元数
*   什么是合适的初始学习率
*   CLR 使用什么学习率范围

此外，使用我所谓的 `ctrl + c` 培训的一个好处是**它给你*对你的模型更精细的控制*。**

能够在特定的时间手动停止你的训练，调整你的学习率，然后从你停止的地方继续训练（用新的学习率），这是大多数学习率计划者不允许你做的。

一旦你用 `ctrl + c` 训练进行了一些实验，你就会对你的超参数应该是什么有一个好主意——当这发生时，*然后* 你开始结合硬编码的学习率时间表来进一步提高你的准确性。

**最后，请记住，几乎所有在 ImageNet 上接受培训的 CNN 开创性论文都使用了一种方法来开始/停止/恢复培训。**

仅仅因为其他方法*存在*并不能使它们天生*更好*——作为深度学习实践者，你需要学习如何使用 `ctrl + c` 训练以及学习速率调度（不要严格依赖后者）。

如果你有兴趣了解更多关于 `ctrl + c` 训练的信息，以及我在训练你自己的模型时的技巧、建议和最佳实践，一定要参考我的书， *[用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)* 。

### 配置您的开发环境

要针对本教程配置您的系统，我首先建议您遵循以下任一教程：

*   [*如何在 Ubuntu 上安装 TensorFlow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)
*   *[如何在 macOS 上安装 TensorFlow 2.0](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)*

这两个教程都将帮助您在一个方便的 Python 虚拟环境中，用这篇博文所需的所有软件来配置您的系统。

请注意 [PyImageSearch 不推荐也不支持 CV/DL 项目](https://pyimagesearch.com/faqs/single-faq/can-you-help-me-do-___-on-windows/)的窗口。

### 项目结构

让我们回顾一下我们的项目结构：

```py
$ tree --dirsfirst
.
├── output
│   ├── checkpoints
│   └── resnet_fashion_mnist.png
├── pyimagesearch
│   ├── callbacks
│   │   ├── __init__.py
│   │   ├── epochcheckpoint.py
│   │   └── trainingmonitor.py
│   ├── nn
│   │   ├── __init__.py
│   │   └── resnet.py
│   └── __init__.py
└── train.py

5 directories, 8 files
```

今天我们将回顾我们的训练脚本 `train.py`。这个脚本在 ResNet 上训练[时尚 MNIST](https://pyimagesearch.com/2019/02/11/fashion-mnist-with-keras-and-deep-learning/) 。

这个训练脚本的关键是它使用了两个“回调”，`epochcheckpoint.py` 和 `trainingmonitor.py`。我在使用 Python 的计算机视觉深度学习*中详细回顾了这些回调——今天没有涉及它们，但我鼓励你回顾代码。

这两个回调允许我们 (1) 在每个第 *N* 个时期结束时保存我们的模型，以便我们可以根据需要恢复训练，以及 (2) 在每个时期结束时输出我们的训练图，确保我们可以轻松地监控我们的模型是否有过度拟合的迹象。

模型在 `output/checkpoints/` 目录中进行检查点检查（即保存）。

***2020-06-05 更新：** 本教程的 `output/` 文件夹中不再有附带的 JSON 文件。对于 TensorFlow 2+，这是不必要的，而且会引入一个错误。*

训练图在每个时期结束时被覆盖为 `resnet_fashion_mnist.png`。我们将密切关注训练情节，以决定何时停止训练。

### 实施培训脚本

让我们开始实现我们的 Python 脚本，该脚本将用于启动、停止和恢复 Keras 的训练。

本指南是为中级从业者编写的，尽管它教授的是一项基本技能。如果你是 Keras 或深度学习的新手，或者也许你只是需要温习一下基础知识，一定要先看看我的 [Keras 教程](https://pyimagesearch.com/2018/09/10/keras-tutorial-how-to-get-started-with-keras-deep-learning-and-python/)。

打开一个新文件，将其命名为 `train.py`，并插入以下代码：

```py
# set the matplotlib backend so figures can be saved in the background
import matplotlib
matplotlib.use("Agg")

# import the necessary packages
from pyimagesearch.callbacks.epochcheckpoint import EpochCheckpoint
from pyimagesearch.callbacks.trainingmonitor import TrainingMonitor
from pyimagesearch.nn.resnet import ResNet
from sklearn.preprocessing import LabelBinarizer
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.optimizers import SGD
from tensorflow.keras.datasets import fashion_mnist
from tensorflow.keras.models import load_model
import tensorflow.keras.backend as K
import numpy as np
import argparse
import cv2
import sys
import os
```

**第 2-19 行** 导入我们需要的包，即我们的 `EpochCheckpoint` 和 `TrainingMonitor` 回调。我们还导入我们的 `fashion_mnist` 数据集和 `ResNet` CNN。`tensorflow.keras.backend as K` 将允许我们检索和设置我们的学习速度。

现在让我们继续[解析命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

```py
# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-c", "--checkpoints", required=True,
    help="path to output checkpoint directory")
ap.add_argument("-m", "--model", type=str,
    help="path to *specific* model checkpoint to load")
ap.add_argument("-s", "--start-epoch", type=int, default=0,
    help="epoch to restart training at")
args = vars(ap.parse_args())
```

我们的命令行参数包括：

*   `--checkpoints`：输出检查点目录的路径。
*   `--model`：恢复训练时加载的*可选*路径到 ***特定*** 模型检查点。
*   `--start-epoch`：如果恢复训练，可以提供*可选的*开始时间。默认情况下，训练在时期 `0` 开始。

让我们继续加载我们的数据集：

