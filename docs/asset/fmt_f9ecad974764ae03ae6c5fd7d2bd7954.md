

# 利用 Keras 和 TensorFlow 防御恶意图像攻击

> 原文：<https://pyimagesearch.com/2021/03/08/defending-against-adversarial-image-attacks-with-keras-and-tensorflow/>

在本教程中，您将学习如何使用 Keras 和 TensorFlow 防御恶意图像攻击。

到目前为止，您已经学习了如何使用三种不同的方法生成对立的图像：

1. [*用 Keras 和 TensorFlow 攻击对抗性图像*](https://pyimagesearch.com/2020/10/19/adversarial-images-and-attacks-with-keras-and-tensorflow/)
2. [*用 Keras 和 TensorFlow 进行针对性的对抗性攻击*](https://pyimagesearch.com/2020/10/26/targeted-adversarial-attacks-with-keras-and-tensorflow/)
3. [*使用 FGSM（快速梯度符号法）进行对抗性攻击*](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)

使用对立的图像，我们可以欺骗我们的卷积神经网络（CNN）做出不正确的预测。虽然根据人类的眼睛，敌对的图像可能看起来与它们的原始副本*一样*，但是它们包含小的干扰，导致我们的 CNN 做出非常不正确的预测。

[正如我在本教程中讨论的](https://pyimagesearch.com/2020/10/19/adversarial-images-and-attacks-with-keras-and-tensorflow/)，将未设防的模型部署到野外会有*巨大的*后果。

例如，想象一下部署到自动驾驶汽车上的深度神经网络。邪恶的用户可以生成敌对的图像，打印它们，然后将它们应用于道路、标志、立交桥等，这将导致模型认为有行人、汽车或障碍物，而实际上没有！结果可能是灾难性的，包括车祸、受伤和生命损失。

鉴于敌对图像带来的风险，这就提出了一个问题：

> 我们能做些什么来抵御这些攻击呢？

我们将在关于对抗性图像防御的两部分系列中讨论这个问题：

1. *使用 Keras 和 TensorFlow 防御恶意图像攻击*（今天的教程）
2. *训练 CNN 时混合正常图像和敌对图像*（下周指南）

对抗性的形象辩护不是闹着玩的。如果您正在将模型部署到现实世界中，那么请确保您有适当的程序来防御恶意攻击。

通过遵循这些教程，你可以训练你的 CNN 做出正确的预测*，即使*他们面对的是敌对的图像。

**要了解如何训练 CNN 抵御 Keras 和 TensorFlow 的对抗性攻击，*继续阅读。***

## 使用 Keras 和 TensorFlow 防御恶意图像攻击

在本教程的第一部分，我们将讨论作为“军备竞赛”的对立图像的概念，以及我们可以做些什么来抵御它们。

然后，我们将讨论两种我们可以用来抵御敌对形象的方法。我们今天实现第一个方法，下周实现第二个方法。

从那里，我们将配置我们的开发环境，并审查我们的项目目录结构。

然后，我们要回顾几个 Python 脚本，包括：

1. 我们的 CNN 架构
2. 使用 FGSM 生成对抗图像的功能
3. 一个数据生成器功能，用于生成*批*对立的图像，这样我们就可以对它们进行微调
4. 一个将所有片段放在一起的训练脚本，在 MNIST 数据集上训练我们的模型，生成敌对的图像，然后对 CNN 进行微调以提高准确性

我们开始吧！

### 对立的图像是一场“军备竞赛”，我们需要防范它们

防御敌对攻击已经并将继续是一个活跃的研究领域。没有“灵丹妙药”的方法可以让你的模型在对抗攻击时变得健壮。

相反，你应该重新定义你对对抗性攻击的想法——这不像是“灵丹妙药”程序的*和*，而更像是一场军备竞赛。

在美苏冷战期间，两国都投入了巨额资金和无数时间进行研发：

1. 制造强大的武器
2. 同时创造系统来防御这些武器

对于核武器棋盘上的每一步棋，都有同等的防御企图。

我们一直看到这种类型的军备竞赛：

一家公司在业内创造新产品，而另一家公司创造自己的版本。本田和丰田就是一个很好的例子。当本田在 1986 年推出他们的高端豪华车版本讴歌时，丰田在 1989 年推出了他们的豪华车版本雷克萨斯作为反击。

另一个例子来自反病毒软件，它可以持续防御新的攻击。当一种新的计算机病毒进入数字世界时，反病毒公司会迅速向其软件发布补丁，以检测和删除这些病毒。

不管我们喜欢与否，我们生活在一个不断升级的世界里。对于每一个动作，都有一个相等的反作用力。这不仅仅是物理，这是世界的方式。

假设我们的计算机视觉和深度学习模型存在于真空中，缺乏操纵，这是不明智的。它们可以（也确实）被操纵。

就像我们的计算机可以感染黑客开发的病毒一样，我们的神经网络也容易受到各种类型的攻击，最常见的是敌对攻击。

好消息是我们可以抵御这些攻击。

### 你如何抵御对抗性的形象攻击？

防御敌对攻击的最简单方法之一是在这些类型的图像上训练你的模型。

例如，如果我们担心邪恶的用户将 FGSM 攻击应用于我们的模型，那么我们可以通过在我们自己的 FSGM 图像上训练他们来“接种”我们的神经网络。

典型地，这种类型的对抗性接种通过以下任一方式应用：

1. 在给定数据集上训练我们的模型，生成一组对立图像，然后在对立图像上微调模型
2. 生成混合批次的*原始训练图像*和*对抗图像*，随后在这些混合批次上微调我们的神经网络

第一种方法更简单，需要更少的计算（因为我们只需要生成一组对立的图像）。不利的一面是，这种方法往往不够稳健，因为我们只是在训练结束时对对立例子的模型进行微调。

第二种方法*要复杂得多*并且需要*明显*更多的计算。我们需要使用该模型为每批生成敌对图像*，其中网络被训练*。

第二种方法的好处是，该模型往往更鲁棒，因为它在训练期间的每一次批量更新中都看到了*原始训练图像*和*对抗图像*。

此外，*模型本身*用于在每批期间生成对抗图像。**随着模型越来越善于愚弄自己，它可以从错误中学习，从而产生一个可以更好地抵御对抗性攻击的模型。**

今天我们将讨论第一种方法。下周我们将实现更高级的方法。

### 对抗性图像防御的问题和考虑事项

前面提到的两种对抗性图像防御方法都依赖于：

1. 用于生成对立示例的模型架构和权重
2. 用于生成它们的优化器

如果我们简单地用一个*不同的*模型（可能是一个更复杂的模型）创建一个敌对的形象，这些训练方案可能不能很好地推广。

此外，如果我们只在对抗性图像上训练*而不是*，那么这个模型在常规图像上可能表现不好。这种现象通常被称为[灾难性遗忘](https://en.wikipedia.org/wiki/Catastrophic_interference)，在对抗性防御的背景下，意味着模型已经“忘记”了真实图像的样子。

为了缓解这个问题，我们首先生成一组对立的图像，将它们与常规训练集混合，然后最终训练模型（我们将在下周的博客文章中进行）。

### 配置您的开发环境

这篇关于防御恶意图像攻击的教程使用了 Keras 和 TensorFlow。如果你打算遵循这个教程，我建议你花时间配置你的深度学习开发环境。

您可以利用这两个指南中的任何一个在您的系统上安装 TensorFlow 和 Keras：

* [*如何在 Ubuntu 上安装 TensorFlow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)
* [*如何在 macOS 上安装 TensorFlow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)

这两个教程都将帮助您在一个方便的 Python 虚拟环境中，用这篇博文所需的所有软件来配置您的系统。

### 在配置开发环境时遇到了问题？

说了这么多，你是：

* 时间紧迫？
* 了解你雇主的行政锁定系统？
* 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
* 准备好在您的 Windows、macOS 或 Linux 系统上运行代码*了吗*？

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-plus/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南已经过*预配置*，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

### 项目结构

在我们深入任何代码之前，让我们首先回顾一下我们的项目目录结构。

请务必访问本指南的 ***“下载”*** 部分以检索源代码：

```py
$ tree . --dirsfirst
.
├── pyimagesearch
│   ├── __init__.py
│   ├── datagen.py
│   ├── fgsm.py
│   └── simplecnn.py
└── train_adversarial_defense.py

1 directory, 5 files
```

在`pyimagesearch`模块中，您会发现三个文件：

1. `datagen.py`：实现一次批量生成对抗图像的功能。我们将使用这个函数来训练和评估我们的 CNN 对抗防御的准确性。
2. `fgsm.py`：执行[快速梯度符号法（FGSM）](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)生成对抗图像。
3. 我们的 CNN 架构，我们将对其进行训练和评估，以进行图像攻击防御。

最后，`train_adversarial_defense.py`将所有这些部分粘合在一起，并展示：

1. 如何训练我们的 CNN 架构
2. 如何评价 CNN 对我们的测试集
3. 如何使用我们训练有素的 CNN 生成一批图像对手
4. 如何评价我们 CNN 对图像对手的准确性
5. 如何微调我们的 CNN 形象对手
6. 如何重新评价 CNN 对*双方*最初的训练设置和形象的敌对

在本指南结束时，你将对训练 CNN 进行基本的图像对手防御有一个很好的理解。

### 我们简单的 CNN 架构

我们将训练一个基本的 CNN 架构，并用它来演示对抗性图像防御。

虽然我今天在这里介绍了这个模型的实现，但我在上周关于[快速梯度符号方法](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)的教程中详细介绍了这个架构，所以如果你需要更全面的复习，我建议你参考那里。

打开您的`pyimagesearch`模块中的`simplecnn.py`文件，您会发现以下代码：

```py
# import the necessary packages
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import BatchNormalization
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import Activation
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dropout
from tensorflow.keras.layers import Dense
```

我们文件的顶部由我们的 Keras 和 TensorFlow 导入组成。

然后我们定义`SimpleCNN`架构。

```py
class SimpleCNN:
	@staticmethod
	def build(width, height, depth, classes):
		# initialize the model along with the input shape
		model = Sequential()
		inputShape = (height, width, depth)
		chanDim = -1

		# first CONV => RELU => BN layer set
		model.add(Conv2D(32, (3, 3), strides=(2, 2), padding="same",
			input_shape=inputShape))
		model.add(Activation("relu"))
		model.add(BatchNormalization(axis=chanDim))

		# second CONV => RELU => BN layer set
		model.add(Conv2D(64, (3, 3), strides=(2, 2), padding="same"))
		model.add(Activation("relu"))
		model.add(BatchNormalization(axis=chanDim))

		# first (and only) set of FC => RELU layers
		model.add(Flatten())
		model.add(Dense(128))
		model.add(Activation("relu"))
		model.add(BatchNormalization())
		model.add(Dropout(0.5))

		# softmax classifier
		model.add(Dense(classes))
		model.add(Activation("softmax"))

		# return the constructed network architecture
		return model
```

正如你所看到的，这是一个基本的 CNN 模型，包括两组`CONV => RELU => BN`图层，后跟一个 softmax 图层头。softmax 分类器将返回给定输入图像的类别标签概率分布。

同样，你应该参考[上周的教程](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)获得更详细的解释。

### 用于生成对抗图像的 FGSM 技术

我们将使用快速梯度符号方法（FGSM）来生成对抗图像。上周我们讨论了[这种技术，但是为了完整起见，我今天在这里加入了代码](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)。

如果您在`pyimagesearch`模块中打开`fgsm.py`文件，您会发现以下代码：

```py
# import the necessary packages
from tensorflow.keras.losses import MSE
import tensorflow as tf

def generate_image_adversary(model, image, label, eps=2 / 255.0):
	# cast the image
	image = tf.cast(image, tf.float32)

	# record our gradients
	with tf.GradientTape() as tape:
		# explicitly indicate that our image should be tacked for
		# gradient updates
		tape.watch(image)

		# use our model to make predictions on the input image and
		# then compute the loss
		pred = model(image)
		loss = MSE(label, pred)

	# calculate the gradients of loss with respect to the image, then
	# compute the sign of the gradient
	gradient = tape.gradient(loss, image)
	signedGrad = tf.sign(gradient)

	# construct the image adversary
	adversary = (image + (signedGrad * eps)).numpy()

	# return the image adversary to the calling function
	return adversary
```

本质上，该函数跟踪图像的梯度，对其进行预测，计算损失，然后使用梯度的符号来更新输入图像的像素强度，例如：

1. 这张照片最终被我们的 CNN 错误分类了
2. 然而图像看起来与原始图像完全相同（根据人眼的观察）

参考上周关于[快速梯度符号方法](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)的教程，了解更多关于该技术如何工作及其实现的细节。

### 实现自定义数据生成器，用于在训练期间生成对抗图像

