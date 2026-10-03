
# 带 Keras 和 TensorFlow 的 GANs

> 原文：<https://pyimagesearch.com/2020/11/16/gans-with-keras-and-tensorflow/>

在本教程中，你将学习如何使用 Keras 和 TensorFlow 实现生成式对抗网络(GANs)。

Goodfellow 等人在其 2014 年的论文 *[中首次引入了生成对抗网络](https://arxiv.org/abs/1406.2661)。*这些网络可用于生成合成(即伪造)图像，这些图像在感知上与真实可信的原始图像几乎相同。

为了生成合成图像，我们在训练期间使用了两个神经网络：

1. 一个**发生器**，它接受随机产生的噪声的输入向量，并产生一个输出“模仿”图像，该图像看起来与真实图像相似，如果不是完全相同的话
2. 一个**鉴别器**或**对手**，试图确定给定图像是“真实的”还是“伪造的”

通过同时训练这些网络，一个给另一个反馈，我们可以学习生成合成图像。

在本教程中，我们将实现拉德福德等人论文的一个变体， *[使用深度卷积生成对抗网络](https://arxiv.org/abs/1511.06434)* 的无监督表示学习——或者更简单地说， **DCGANs**。

我们会发现，训练 GANs 可能是一项众所周知的艰巨任务，因此我们将实施拉德福德等人和弗朗索瓦·乔莱(Keras 的创始人和谷歌深度学习科学家)推荐的一些最佳实践。

在本教程结束时，您将拥有一个功能完整的 GAN 实现。

**要学习如何用 Keras 和 TensorFlow 实现生成式对抗网络(GANs)，*继续阅读。***

## 具有 Keras 和 TensorFlow 的 GANs

***注：**本教程是我的书[用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)中的一章。如果你喜欢这篇文章，并想了解更多关于深度学习在计算机视觉中的应用，请务必阅读我的书* — *我毫不怀疑它将带你从深度学习初学者一路成为专家。*

在本教程的第一部分，我们将讨论什么是生成对立网络，包括它们与你以前见过的用于分类和回归的更“普通”的网络架构有何不同。

在此基础上，我们将讨论一般的 GAN 培训流程，包括您在培训自己的 GAN 时应该遵循的一些指南和最佳实践。

接下来，我们将回顾项目的目录结构，然后使用 Keras 和 TensorFlow 实现我们的 GAN 架构。

一旦我们的 GAN 被实现，我们将在时尚 MNIST 数据集上训练它，从而允许我们生成假的/合成的时尚服装图像。

最后，我们将讨论我们的结果来结束这个关于生成性敌对网络的教程。

### 什么是生成敌对网络？

对 GANs 的典型解释通常涉及两个人合谋伪造一套文件、复制一件艺术品或印刷假币的某种变体——假币印刷机是我个人最喜欢的，也是 Chollet 在工作中使用的。

在这个例子中，我们有两个人：

1. 杰克，假冒的打印机(*发生器*)
2. 杰森(Jason)，美国财政部(负责美国印钞)的雇员，专门检测假币(即*鉴别器*)

杰克和杰森是青梅竹马，都是在波士顿的贫民区长大的，没有多少钱。经过艰苦的努力，杰森获得了大学奖学金，而杰克没有，随着时间的推移，他开始转向非法企业赚钱(在这种情况下，制造假币)。

杰克知道他不太擅长制造假币，但他觉得经过适当的训练，他可以复制出流通中还过得去的钞票。

一天，在感恩节假期里，杰森在当地一家酒吧喝了几杯后，无意中向杰克透露了他对自己的工作不满意。他报酬过低。他的老板既讨厌又恶毒，经常在其他员工面前大喊大叫，让杰森尴尬。杰森甚至想辞职。

杰克发现了一个机会，可以利用杰森在美国财政部的权限来设计一个复杂的伪造印刷计划。他们的阴谋是这样运作的：

1. 假钞印刷商杰克会印刷假钞，然后把假钞和真钱混在一起，然后给专家杰森看。
2. 杰森会对钞票进行分类，将每张钞票分为“假钞”或“真钞”，一路上向杰克提供反馈，告诉他如何改进伪造的印刷技术。

起初，杰克在印制伪钞方面做得很差。但随着时间的推移，在杰森的指导下，杰克最终提高到杰森不再能够分辨钞票之间的差异。在这个过程结束时，杰克和杰森都有了一叠叠可以骗过大多数人的假币。

### 甘的一般训练程序

我们已经从类比的角度讨论了什么是甘，但是训练他们的实际*程序*是什么？大多数 GANs 都是通过六个步骤来训练的。

首先(步骤 1)，我们随机生成一个矢量(即噪声)。我们让这个噪声通过我们的生成器，它生成一个实际的图像(步骤 2)。然后，我们从我们的训练集中采样真实图像，并将它们与我们的合成图像混合(步骤 3)。

下一步(步骤 4)是使用这个混合集训练我们的鉴别器。鉴别器的目标是正确地将每个图像标记为“真”或“假”。

接下来，我们将再次生成随机噪声，但这一次我们将有目的地将每个噪声向量标记为“真实图像”(步骤 5)。然后，我们将使用噪声向量和“真实图像”标签来训练 GAN，即使它们不是实际的真实图像(步骤 6)。

这一过程之所以有效是由于以下原因：

1. 我们在这个阶段冻结了鉴别器的权重，这意味着当我们更新生成器的权重时，鉴别器没有学习。
2. 我们试图“愚弄”鉴别者，使其无法判断哪些图像是真实的，哪些是合成的。来自鉴别器的反馈将允许生成器学习如何产生更真实的图像。

如果您对这个过程感到困惑，我会继续阅读本教程后面的实现——看到用 Python 实现的 GAN，然后进行解释，会更容易理解这个过程。

### 培训 GANs 时的指南和最佳实践

众所周知，由于**不断演变的亏损格局**，gan 们很难训练。在我们算法的每次迭代中，我们：

1. 生成随机图像，然后训练鉴别器来正确区分这两者
2. 生成额外的合成图像，但这一次故意试图欺骗鉴别者
3. 基于鉴别器的反馈更新生成器的权重，从而允许我们生成更真实的图像

从这个过程中，你会注意到我们需要观察两个损耗：一个是鉴频器的损耗，另一个是发电机的损耗。由于发电机的损耗状况可以根据鉴频器的反馈而改变，*我们最终得到了一个动态系统。*

在训练 gan 时，我们的目标不是寻求最小损失值，而是在两者之间找到某种平衡(Chollet 2017)。

这种寻找平衡的概念在理论上可能是有意义的，但是一旦你尝试实现和训练你自己的 GANs，你会发现这是一个不简单的过程。

**在他们的[论文](https://arxiv.org/abs/1511.06434)中，拉德福德等人为更稳定的 GANs 推荐了以下架构指南：**

* 用交错卷积替换任何池层(参见[本教程](https://pyimagesearch.com/2018/12/31/keras-conv2d-and-convolutional-layers/)了解更多关于卷积和交错卷积的信息)。
* 在生成器和鉴别器中使用批处理规范化。
* 移除深层网络中的全连接层。
* 在发生器中使用 ReLU，除了最后一层，它将使用 *tanh*。
* 在鉴别器中使用泄漏 ReLU。

在他的书中，Francois Chollet 提供了更多关于训练 GANs 的建议：

1. 从*正态分布*(即高斯分布)而非*均匀分布*中抽取随机向量。
2. 将 dropout 添加到鉴别器中。
3. 训练鉴别器时，将噪声添加到类别标签中。
4. 要减少输出图像中的棋盘格像素伪像，在发生器和鉴别器中使用卷积或转置卷积时，请使用可被步幅整除的核大小。
5. 如果你的对抗性损失急剧上升，而你的鉴别器损失下降到零，尝试降低鉴别器的学习率，增加鉴别器的漏失。

请记住，这些都只是在许多情况下有效的*试探法*——我们将使用*拉德福德等人和乔莱建议的一些*技术，而不是*所有的*。

很可能，甚至很有可能，这里列出的技巧对你的 GANs 不起作用。现在花时间设定你的期望，当调整你的 GANs 的超参数时，与更基本的分类或回归任务相比，你可能会运行*数量级更多的实验*。

### 配置您的开发环境，使用 Keras 和 TensorFlow 训练 GANs

我们将使用 Keras 和 TensorFlow 来实现和培训我们的 gan。

我建议您按照这两个指南中的任何一个在您的系统上安装 TensorFlow 和 Keras：

* *[如何在 Ubuntu 上安装 tensor flow 2.0](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)*
* *[如何在 macOS 上安装 tensor flow 2.0](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)*

这两个教程都将帮助您在一个方便的 Python 虚拟环境中，用这篇博文所需的所有软件来配置您的系统。

### 在配置开发环境时遇到了问题？

说了这么多，你是：

* 时间紧迫？
* 了解你雇主的行政锁定系统？
* 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
* **准备好在你的 Windows、macOS 或 Linux 系统上运行代码*了吗？**

那今天就加入 [PyImageSearch 加](https://pyimagesearch.com/pyimagesearch-plus/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南已经过*预配置*，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

### 项目结构

现在我们已经了解了生成性对抗网络的基础，让我们回顾一下这个项目的目录结构。

确保您使用本教程的 ***【下载】*** 部分将源代码下载到我们的 GAN 项目：

```py
$ tree . --dirsfirst
.
├── output
│   ├── epoch_0001_output.png
│   ├── epoch_0001_step_00000.png
│   ├── epoch_0001_step_00025.png
...
│   ├── epoch_0050_step_00300.png
│   ├── epoch_0050_step_00400.png
│   └── epoch_0050_step_00500.png
├── pyimagesearch
│   ├── __init__.py
│   └── dcgan.py
└── dcgan_fashion_mnist.py

3 directories, 516 files
```

### 用 Keras 和 TensorFlow 实现我们的“生成器”

现在我们已经回顾了我们的项目目录结构，让我们开始使用 Keras 和 TensorFlow 实现我们的生成式对抗网络。

在我们的项目目录结构中打开`dcgan.py`文件，让我们开始吧：

```py
# import the necessary packages
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import BatchNormalization
from tensorflow.keras.layers import Conv2DTranspose
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import LeakyReLU
from tensorflow.keras.layers import Activation
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dense
from tensorflow.keras.layers import Reshape
```

**第 2-10 行**导入我们需要的 Python 包。所有这些类对你来说应该看起来相当熟悉，尤其是如果你已经读过我的 [*Keras 和 TensorFlow* 教程](https://pyimagesearch.com/category/keras-and-tensorflow/)或者我的书 [*用 Python 进行计算机视觉的深度学习*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)。

唯一的例外可能是`Conv2DTranspose`类。转置卷积层，有时被称为*分数步长卷积*或(不正确的)*反卷积*，当我们需要在常规卷积的*相反方向*进行变换时使用。

我们的 GAN 的生成器将接受一个 *N* 维输入向量(即一个*列表*的数字，但是一个*体积*像一个图像)，然后将 *N* 维向量转换成一个输出图像。

这个过程意味着我们需要*重塑*，然后*在这个向量通过网络时将其放大*成一个体积——为了完成这种重塑和放大，我们需要转置卷积。

因此，我们可以将转置卷积视为实现以下目的的方法：

1. 接受来自网络中前一层的输入量
2. 产生比输入量大的输出量
3. 维护输入和输出之间的连接模式

本质上，我们的转置卷积层将重建我们的目标空间分辨率，并执行正常的卷积操作，利用花哨的零填充技术来确保满足我们的输出空间维度。

要了解转置卷积的更多信息，请查看 Theano 文档中的 [*卷积运算教程*](http://deeplearning.net/software/theano/tutorial/conv_arithmetic.html)以及 Paul-Louis prve 的 *[深度学习中不同类型卷积的介绍](https://towardsdatascience.com/types-of-convolutions-in-deep-learning-717013397f4d)* 。

现在让我们开始实现我们的`DCGAN`类：

```py
class DCGAN:
	@staticmethod
	def build_generator(dim, depth, channels=1, inputDim=100,
		outputDim=512):
		# initialize the model along with the input shape to be
		# "channels last" and the channels dimension itself
		model = Sequential()
		inputShape = (dim, dim, depth)
		chanDim = -1
```

当我们在下一个代码块中定义网络主体时，这些参数的用法将变得更加清楚。

下面我们可以找到我们的发电机网络的主体：

```py
		# first set of FC => RELU => BN layers
		model.add(Dense(input_dim=inputDim, units=outputDim))
		model.add(Activation("relu"))
		model.add(BatchNormalization())

		# second set of FC => RELU => BN layers, this time preparing
		# the number of FC nodes to be reshaped into a volume
		model.add(Dense(dim * dim * depth))
		model.add(Activation("relu"))
		model.add(BatchNormalization())
```

**第 23-25 行**定义了我们的第一组`FC => RELU => BN`层——应用批量标准化来稳定 GAN 训练是拉德福德等人的指导方针(参见上面的*“训练 GAN 时的指导方针和最佳实践”*部分)。

注意我们的`FC`层将如何拥有一个输入维度`inputDim`(随机生成的输入向量)，然后输出维度`outputDim`。通常`outputDim`会比`inputDim`大*。

**第 29-31 行**应用第二组`FC => RELU => BN`层，但是这次我们准备`FC`层中的节点数等于`inputShape` ( **第 29 行**)中的单元数。尽管我们仍在使用扁平化的表示，但我们需要确保这个`FC`层的输出可以被整形为我们的目标卷 sze(即`inputShape`)。

实际的整形发生在下一个代码块中：

```py
		# reshape the output of the previous layer set, upsample +
		# apply a transposed convolution, RELU, and BN
		model.add(Reshape(inputShape))
		model.add(Conv2DTranspose(32, (5, 5), strides=(2, 2),
			padding="same"))
		model.add(Activation("relu"))
		model.add(BatchNormalization(axis=chanDim))
```

在提供`inputShape`的同时调用`Reshape`允许我们从**行 29** 上的全连接层创建一个 3D 体积。**同样，这种整形仅在`FC`层中输出节点的数量与目标`inputShape`匹配的情况下才有可能。**

在训练你自己的 GANs 时，我们现在达成了一个重要的指导方针：

1. 为了*增加*空间分辨率，使用步长为 *> 1 的转置卷积。*
2. 要创建更深的 GAN *而不增加空间分辨率，您可以使用标准卷积或转置卷积(但保持跨距等于 1)。*

在这里，我们的转置卷积层正在学习`32`滤波器，每个滤波器都是 *5×5* ，同时应用一个 *2×2* 步幅——由于我们的步幅是 *> 1* ，我们可以增加我们的空间分辨率。

让我们应用另一个转置卷积：
