

# 训练细胞神经网络时混合正常图像和敌对图像

> 原文：<https://pyimagesearch.com/2021/03/15/mixing-normal-images-and-adversarial-images-when-training-cnns/>

在本教程中，您将学习如何在训练过程中生成(1)正常图像和(2)敌对图像的图像批次。这样做可以提高您的模型的概括能力和防御敌对攻击的能力。

上周，我们学习了一个简单的方法来抵御敌对攻击。这种方法是一个简单的三步过程：

1. 在你的原始训练集上训练 `CNN`
2. 从测试集(或等价的抵制集)中生成对立的例子
3. 微调 `CNN` 上的对抗性例子

这种方法效果很好，但可以通过改变训练过程来大大改善。

我们可以改变批量生成过程本身，而不是在一组对立的例子上微调网络。

当我们训练神经网络时，我们是在批量数据中进行的。每批都是训练数据的子集，通常大小为 2 的幂(8、16、32、64、128 等。)。对于每一批，我们执行网络的正向传递，计算损耗，执行反向传播，然后更新网络的权重。这是基本上任何神经网络的标准训练协议。

我们可以通过以下方式修改此标准培训程序，以纳入对抗性示例：

1. 初始化我们的神经网络
2. 选择总共 *N* 个训练实例
3. 使用该模型和类似于 [FGSM](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/) 的方法来生成总共 *N* 个对抗示例
4. 将两组组合，形成一批尺寸 *Nx2*
5. 在对立示例和原始训练样本上训练模型

这种方法的好处是模型可以自我学习。

每次批量更新后，模型都有两个因素的改进。首先，模型已经在训练数据中理想地学习了更多的辨别模式。第二，模型已经学会了抵御模型本身产生的对抗性例子。

在整个训练过程中(几十到几百个时期，有几万到几十万次批量更新)，模型自然地学会了防御敌对攻击。

这种方法比基本的微调方法更复杂，但好处远远大于坏处。

**学习如何在训练中混合正常图像和对立图像，以提高模型的鲁棒性，*继续阅读。***

## 训练 CNN 时混合正常图像和敌对图像

在本教程的第一部分，我们将学习如何在训练过程中混合正常图像和敌对图像。

从那里，我们将配置我们的开发环境，然后检查我们的项目目录结构。

我们今天要实现几个 Python 脚本，包括：

1. 我们的 `CNN` 架构
2. 对抗图像生成器
3. 一个数据生成器，它(1)对训练数据点进行采样，以及(2)动态生成对立的示例
4. 一份将所有内容整合在一起的培训脚本

我们将通过在混合敌对图像生成过程中训练我们的模型来结束本教程，然后讨论结果。

我们开始吧！

### 如何在训练中混合正常图像和敌对图像？

将训练图像与敌对图像混合在一起可以得到最好的视觉解释。我们从神经网络架构和训练集开始：

*普通*训练过程的工作方式是从训练集中抽取一批数据，然后训练模型：

**然而，我们想要合并对抗性训练，所以我们需要一个*单独的过程*，它使用模型来生成对抗性的例子：**

现在，在我们的训练过程中，我们对训练集进行采样并生成对立的例子，然后训练网络：

训练过程稍微复杂一点，因为我们从训练集*和*中取样，动态生成对立的例子。不过，好处是该模型可以：

1. 从*原始*训练集中学习模式
2. 从*对立的例子*中学习句型

由于该模型现在已经在对立的例子上被训练，所以当呈现对立的图像时，它将更健壮并且概括得更好。

### 配置您的开发环境

这篇关于防御恶意图像攻击的教程使用了 `Keras` 和 `TensorFlow`。如果你打算遵循这个教程，我建议你花时间配置你的深度学习开发环境。

您可以利用这两个指南中的任何一个在您的系统上安装 `TensorFlow` 和 `Keras`：

* [*如何在 Ubuntu 上安装 tensor flow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)
* [*如何在 macOS 上安装 tensor flow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)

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

让我们从回顾我们的项目目录结构开始本教程。

使用本指南的 ***“下载”*** 部分检索源代码。然后，您将看到以下目录：

```py
$ tree . --dirsfirst
.
├── pyimagesearch
│   ├── __init__.py
│   ├── datagen.py
│   ├── fgsm.py
│   └── simplecnn.py
└── train_mixed_adversarial_defense.py

1 directory, 5 files
```

我们的目录结构基本上与上周关于用 `Keras` 和 `TensorFlow` 防御对抗性图像攻击的教程 [*相同。主要区别在于：*](https://pyimagesearch.com/2021/03/08/defending-against-adversarial-image-attacks-with-keras-and-tensorflow/)

1. 我们在我们的`datagen.py`文件中添加了一个新函数，来处理同时混合训练图像和动态生成的敌对图像*。*
2. 我们的驱动程序训练脚本`train_mixed_adversarial_defense.py`，有一些额外的附加功能来处理混合训练。

**如果你还没有，我强烈建议你阅读本系列的前两个教程：**

1. [](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)
2. *[*用 Keras 和 TensorFlow 防御对抗性图像攻击*](https://pyimagesearch.com/2021/03/08/defending-against-adversarial-image-attacks-with-keras-and-tensorflow/)*

**他们被认为是** ***必读*** **才继续！**

### 我们的基本 CNN

我们的 `CNN` 架构可以在项目结构的`simplecnn.py`文件中找到。在我们的[快速梯度符号方法教程](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)中，我已经详细回顾了这个模型定义，所以我将把对代码的完整解释留给那个指南。

也就是说，我在下面列出了`SimpleCNN`的完整实现供您查看：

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

**第 2-8 行**导入我们需要的 Python 包。

然后我们可以创建`SimpleCNN`架构：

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

这种架构的突出之处包括：

1. **第一套`CONV => RELU => BN`图层。**`CONV`层学习总共 32 个 *3×3* 滤波器，用 *2×2* 步进卷积减少体积大小。
2. **第二套`CONV => RELU => BN`图层。**同上，但这次`CONV`层学习 64 个滤镜。
3. 一组密集/完全连接的层。其输出是我们的 softmax 分类器，用于返回每个类别标签的概率。

### 使用 FGSM 生成对抗图像

我们使用快速梯度符号方法(FGSM)来生成图像对手。我们已经在本系列的前面[中详细介绍了这个实现，所以你可以在那里查阅完整的代码回顾。](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)

也就是说，如果你打开项目目录结构中的`fgsm.py`文件，你会发现下面的代码：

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

概括地说，这段代码是：

1. 接受一个我们想要“愚弄”做出错误预测的`model`
2. 获取`model`并使用它对输入`image`进行预测
3. 基于地面实况类`label`计算模型的`loss`
4. 计算损失相对于图像的梯度
5. 获取梯度的符号(或者`-1`、`0`、`1`)，然后使用带符号的梯度来创建图像对手

**最终结果将是一个输出图像，看起来*与原始图像*在视觉上*相同，但是 CNN 将会错误地分类。***

同样，你可以参考我们的 [FGSM 指南来详细查看代码](https://pyimagesearch.com/2021/03/01/adversarial-attacks-with-fgsm-fast-gradient-sign-method/)。

### 更新我们的数据生成器，在运行中混合正常图像和敌对图像

在本节中，我们将实现两个功能：

1. `generate_adversarial_batch`：使用我们的 FGSM 实现生成总共 *N 张*敌对图像。
2. `generate_mixed_adverserial_batch`：生成一批 *N 张*图像，一半是正常图像，另一半是敌对图像。

我们在上周的教程 [*中实现了第一种方法，用 Keras 和 TensorFlow*](https://pyimagesearch.com/2021/03/08/defending-against-adversarial-image-attacks-with-keras-and-tensorflow/) 防御对抗性图像攻击。第二个函数是全新的，是本教程独有的。

让我们从数据批处理生成器开始吧。在我们的项目结构中打开`datagen.py`文件，并插入以下代码：

```py
# import the necessary packages
from .fgsm import generate_image_adversary
from sklearn.utils import shuffle
import numpy as np
```

2-4 号线处理我们所需的进口。

我们正在从我们的`fgsm`模块导入`generate_image_adversary`，这样我们就可以生成镜像对手。

导入`shuffle`函数以将图像和标签混洗在一起。

下面是我们的`generate_adversarial_batch`函数的定义，我们在上周实现了：

