
# 使用 Pix2Pix 进行图像翻译

> 原文：<https://pyimagesearch.com/2022/07/27/image-translation-with-pix2pix/>

---

## 目录

---

## 图像翻译用 Pix2Pix

我们之前遇到的生成对抗网络（GAN）将我们带到了超分辨率领域，在那里我们训练了一个 GAN 来将低分辨率图像提升到更高的分辨率。该教程有效地展示了如何强大的 GAN 可以做到这一点。

这就把我们带到了今天的研究领域：图像到图像的翻译。我们本质上是将属于输入数据分布的图像转换为属于输出数据分布的图像。在当今的技术世界中，与计算机视觉相关的翻译问题非常普遍，这放大了今天主题的重要性。

在本教程中，您将学习使用 Pix2Pix GAN 进行图像翻译。

本课是关于 **GANs 201** 的 4 部分系列的一部分：

1. [](https://pyimg.co/lgnrx)
2. *[](https://pyimg.co/jt2cb)*
3. ****[*图片翻译用 Pix2Pix*](https://pyimg.co/ma1qi)（本教程）****
4. ***CycleGAN***

****要学习如何**用 Pix2Pix** 进行图像翻译，继续阅读。****

---

## 图像翻译用 Pix2Pix

---

### 简介

图像翻译适用于各种任务，从简单的照片增强和编辑到更细微的任务，如灰度到 RGB。例如，假设您的任务是图像增强，而您的数据集是一组成对的正常图像及其增强的对应物。这里的目标是学习输入图像到输出图像的有效映射。

Pix2Pix 的作者建立在找出输入-输出映射的基础方法上，并训练了一个额外的损失函数来加强这种映射。根据 [Pix2Pix 论文](https://arxiv.org/pdf/1611.07004.pdf)，他们的方法在各种任务中都很有效，包括（但不限于）从分割蒙版合成照片。

今天，我们将应用构建 Pix2Pix GAN 来学习如何使用加州大学伯克利分校托管的 [`cityscapes`](http://efrosgans.eecs.berkeley.edu/pix2pix/datasets/) 数据集从分割图构建真实图像。该数据集包含成对的分割蒙版集及其对应的城市景观实景图像。

需要注意的是，图像翻译可以分为两类：成对翻译和不成对翻译。我们今天的任务属于成对翻译，因为特定的分段掩码将对应于特定的真实对象。

---

### Pix2Pix GAN 解构

[在新标签中预览](https://pyimagesearch.com/?p=29437)

在我们深入架构细节之前，让我们理解标准 GAN 和条件 GAN 之间的区别。标准 GAN 发生器描述为 `(G(z) \rightarrow y)`，其中 `G` 是生成器，`z` 是某种随机噪声，`y` 是我们的输出。

问题是，由于随机噪声被映射到我们的输出，我们将无法控制产生什么输出。在条件 GAN 中，我们是将标签（不同于真假标签，这里的标签是指不同类型的输出数据）的思想插入到 GAN 方程中（**图 1**）。

鉴别器现在考虑输入数据 `x` 以及输出 `y`。生成器的方程现在显示，我们输入的是输入数据 + 噪声，而不是噪声。同时，鉴别器观察输入数据 `x` 和生成器的输出。

这有助于我们创建输入和我们想要的输出类型之间的映射。

在条件 GANs 的基础上，Pix2Pix 还混合了真实图像和生成图像之间的 L1 距离（两点之间的距离）。

对于生成器，Pix2Pix 利用了 U 形网（**图 2**），因为它采用了跳跃连接。U-Net 通常由其第一组下采样层（瓶颈层）以及随后的上采样层来表征。这里要记住的关键点是下采样层连接到相应的上采样层，在**图 2** 中用虚线表示。

鉴别器是贴片 GAN 鉴别器。我们来看看**图 3**。

正常的 GAN 鉴别器将图像作为输入，并输出单个值 0（假）或 1（真）。补丁 GAN 鉴别器将输入作为本地图像补丁进行分析。它将评估图像中的每个补丁是真是假。

在 Pix2Pix 中，补丁 GAN 将接受一对图像：输入遮罩和生成的图像，以及输入遮罩和目标图像。这是因为输出取决于输入。因此，将输入图像保留在混音中很重要（如图**图 1** 所示，其中鉴别器接收两个输入）。

让我们回顾一下生成器培训程序（**图 4**）。

输入屏蔽被送到生成器，给我们假输出。然后，我们将把（输入掩码，生成的输出）对提供给鉴别器，但标签为 1。这是“愚弄鉴别器”的部分，它将告诉生成器离生成真实图像还有多远。

接下来我们来了解一下鉴别器的流程（**图 5**）。

鉴别器训练相当简单，唯一的区别是有条件的补丁 GAN 训练。将（输入掩码，目标图像）对与 1 的标签补丁进行比较，将（输入掩码，生成的输出）对与 0 的标签补丁进行比较。

让我们使用 TensorFlow 来实现它，看看它是如何工作的。

---

### 配置您的开发环境

要遵循这个指南，您需要在您的系统上安装 OpenCV 库。

幸运的是，OpenCV 可以通过 pip 安装：

```py
$ pip install opencv-contrib-python
```

**如果您需要帮助配置 OpenCV 的开发环境，我们*强烈推荐*阅读我们的** [***pip 安装 OpenCV* 指南**](https://pyimagesearch.com/2018/09/19/pip-install-opencv/)——它将在几分钟内让您启动并运行。

---

### 在配置开发环境时遇到了问题？

说了这么多，你是：

- 时间紧迫？
- 了解你雇主的行政锁定系统？
- 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
- **准备好在您的 Windows、macOS 或 Linux 系统上运行代码**？

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是** ***预先配置的*** **，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

---

### 项目结构

我们首先需要回顾我们的项目目录结构。

首先访问本教程的 ***“下载”*** 部分，检索源代码和示例图像。

从这里，看一下目录结构：

```py
!tree .
.
├── inference.py
├── outputs
│   ├── images
│   └── models
├── pyimagesearch
│   ├── config.py
│   ├── data_preprocess.py
│   ├── __init__.py
│   ├── Pix2PixGAN.py
│   ├── Pix2PixTraining.py
│   └── train_monitor.py
└── train_pix2pix.py

2 directories, 10 files
```

在 `pyimagesearch` 目录中，我们有：

- `config.py`：包含我们项目的完整配置管道。
- `data_preprocess.py`：包含帮助我们准备 GAN 培训数据的脚本。
- `__init__.py`：使 `pyimagesearch` 目录像 Python 库一样工作。
- `Pix2PixGAN.py`：包含 Pix2Pix GAN 架构。
- `Pix2PIxTraining.py`：包含打包成类的完整 GAN 训练管道。
- `train_monitor.py`：包含帮助监控模型训练的回调。

在核心目录中，我们有：

- `outputs`：包含我们项目的输出（即推理图像和模型权重）。
- `inference.py`：包含使用我们训练的模型权重进行推理的脚本。
- `train_pix2pix.py`：包含训练 Pix2Pix GAN 模型的脚本。

---

### 配置先决条件

`pyimagesearch` 目录中的 `config.py` 脚本包含了这个项目的整个配置管道。

```py
# import the necessary packages
import os

# name of the dataset we will be using 
DATASET = "cityscapes"

# build the dataset URL
DATASET_URL = f"http://efrosgans.eecs.berkeley.edu/pix2pix/datasets/{DATASET}.tar.gz"

# define the batch size
TRAIN_BATCH_SIZE = 32
INFER_BATCH_SIZE = 8

# dataset specs
IMAGE_WIDTH = 256
IMAGE_HEIGHT = 256
IMAGE_CHANNELS = 3

# training specs
LEARNING_RATE = 2e-4
EPOCHS = 150
STEPS_PER_EPOCH = 100

# path to our base output directory
BASE_OUTPUT_PATH = "outputs"

# GPU training pix2pix model paths
GENERATOR_MODEL = os.path.join(BASE_OUTPUT_PATH, "models",
  "generator")

# define the path to the inferred images and to the grid image
BASE_IMAGES_PATH = os.path.join(BASE_OUTPUT_PATH, "images")
GRID_IMAGE_PATH = os.path.join(BASE_IMAGE_PATH, "grid.png")
```

在**第 5** 行，我们指定了将用于我们项目的加州大学伯克利分校数据集。数据集的相应 URL 在第 8 行的**中指定。**

随后在**行 11 和 12** 上定义训练和推理批量。

接下来，定义图像规范（**第 15-17 行**）。最后，定义 GAN 训练规范，即学习速率、时期和每个时期的步数（**第 20-22 行**）。

在**第 25 行**上，我们定义了 `outputs` 文件夹，接着是保存生成器权重的路径（**第 28 和 29 行**）。最后，定义 `images` 文件夹和推理图像网格路径（**第 32 行和第 33 行**），结束 `config.py` 脚本。

---

### 创建数据处理管道

GAN 严重依赖于数据。因此，拥有强大的数据管道非常重要。让我们看看 `data_preprocess.py` 脚本中的数据管道。

```py
# import the necessary packages
import tensorflow as tf

# define the module level autotune
AUTO = tf.data.AUTOTUNE

def load_image(imageFile):
	# read and decode an image file from the path
	image = tf.io.read_file(imageFile)
	image = tf.io.decode_jpeg(image, channels=3)

	# calculate the midpoint of the width and split the
	# combined image into input mask and real image 
	width = tf.shape(image)[1]
	splitPoint = width // 2
	inputMask = image[:, splitPoint:, :]
	realImage = image[:, :splitPoint, :]

	# convert both images to float32 tensors and
	# convert pixels to the range of -1 and 1
	inputMask = tf.cast(inputMask, tf.float32)/127.5 - 1
	realImage = tf.cast(realImage, tf.float32)/127.5 - 1

	# return the input mask and real label image
	return (inputMask, realImage)
```

在第 7 行的**上，我们有 `load_image` 函数，它将图像路径作为它的参数。**

首先，我们从图像的路径中读取并解码图像（**行 9 和 10**）。我们数据集的图像采用**图 7** 的格式。

图像的形状为 `(256, 512, 3)`。为了创建输入掩模和实像对，我们计算中点（**行 14 和 15**）并相应地将基础图像分割成输入掩模和实像对（**行 16 和 17**）。

有了创建的对，我们将张量转换成 `float32` 格式，并将像素带到从 `0` 到 `255` 到 `-1` 到 `1` 的范围内（**第 21 行和第 22 行**）。

```py
def random_jitter(inputMask, realImage, height, width):
	# upscale the images for cropping purposes
	inputMask = tf.image.resize(inputMask, [height, width],
		method=tf.image.ResizeMethod.NEAREST_NEIGHBOR)
	realImage = tf.image.resize(realImage, [height, width],
		method=tf.image.ResizeMethod.NEAREST_NEIGHBOR)

	# return the input mask and real label image
	return (inputMask, realImage)
```

Pix2Pix 的作者谈到了生成器输入中随机噪声的重要性。注意在**图 1** 中，随着输入 `x`，生成器也接收随机噪声 `z`。这是因为如果我们不提供噪声，我们会使 GAN 非常特定于数据集。

为了确保泛化，我们需要在输入中加入一些随机噪声。我们通过简单地将输入图像调整到更高的分辨率（**第 29-32 行**）然后使用 `random_jitter` 函数将它们缩小（在我们加载数据之前）来实现。

```py
class ReadTrainExample(object):
	def __init__(self, imageHeight, imageWidth):
		self.imageHeight = imageHeight
		self.imageWidth = imageWidth

	def __call__(self, imageFile):
		# read the file path and unpack the image pair
		inputMask, realImage = load_image(imageFile)

		# perform data augmentation
		(inputMask, realImage) = random_jitter(inputMask, realImage,
			self.imageHeight+30, self.imageWidth+30)

		# reshape the input mask and real label image
		inputMask = tf.image.resize(inputMask,
			[self.imageHeight, self.imageWidth])
		realImage = tf.image.resize(realImage,
			[self.imageHeight, self.imageWidth])

		# return the input mask and real label image
		return (inputMask, realImage)
```
