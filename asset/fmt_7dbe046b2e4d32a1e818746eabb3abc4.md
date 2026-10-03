

# 超分辨率生成对抗网络

> 原文：<https://pyimagesearch.com/2022/06/06/super-resolution-generative-adversarial-networks-srgan/>

## 目录

- [超分辨率生成对抗网络](#超分辨率生成对抗网络)
  - [目录](#目录)
  - [引言](#引言)
  - [GANs 简介](#gans-简介)
  - [使用 GANs 的超分辨率](#使用-gans-的超分辨率)
  - [配置您的开发环境](#配置您的开发环境)
  - [在配置开发环境时遇到了问题？](#在配置开发环境时遇到了问题)
  - [项目结构](#项目结构)
  - [创建配置管道](#创建配置管道)
  - [搭建数据处理管道](#搭建数据处理管道)

## 引言

超分辨率（SR）是以最小的信息失真将低分辨率图像上采样到更高的分辨率。自从研究人员获得了足够强大的机器来计算大量数据，超分辨率领域已经取得了重大进展，双三次调整大小、高效的亚像素网络等。

要理解超分辨率的重要性，环顾一下当今的技术世界就会自动解释它。从保存旧媒体材料（电影和连续剧）到增强显微镜的视野，超分辨率的影响是广泛而又极其明显的。稳健的超分辨率算法在当今世界极其重要。

由于生成对抗网络（GANs）的引入在深度学习领域掀起了风暴，所以结合 GAN 的超分辨率技术的引入只是时间问题。

今天我们将学习 SRGAN，这是一种巧妙的超分辨率技术，结合了 GANs 的概念和传统的 SR 方法。

在本教程中，您将学习如何实现 SRGAN。

本课是 4 部分系列 **GANs 201** 的第 1 部分。

1. **超分辨率生成对抗网络（SRGAN）**（本教程）
2. 增强型超分辨率生成对抗网络（ESRGAN）
3. 用于图像到图像转换的像素 2 像素氮化镓
4. 用于图像到图像转换的 CycleGAN

**要学习如何实现 SRGANs，继续阅读。**

虽然 GANs 本身是一个革命性的概念，但其应用领域仍然是一个相当新的领域。在超分辨率中引入 GANs 并不像听起来那么简单。简单地在一个类似超分辨率的架构中添加 GANs 背后的数学将无法实现我们的目标。

SRGAN 的想法是通过结合有效的子像素网络的元素以及传统的 GAN 损失函数来构思的。在我们深入探讨这个问题之前，让我们先简要回顾一下生成敌对网络。

## GANs 简介

用最常见的侦探和伪造者的例子（**图 1**）来最好地描述 GAN 的想法。

伪造者试图制造出逼真的艺术品，而侦探则负责辨别真假艺术品。造假者是生产者，侦探是鉴别者。

理想的训练将生成欺骗鉴别器的数据，使其相信该数据属于训练数据集。

**注：** 关于 GANs 最重要的直觉是，生成器产生的数据不一定是训练数据的复制品，但它必须**看起来**像它属于训练数据分布。

## 使用 GANs 的超分辨率

SRGANs 保留了 GANs 的核心概念（即 min-max 函数），使生成器和鉴别器通过相互对抗来一致学习。SRGAN 引入了一些自己独有的附加功能，这些功能是基于之前在该领域所做的研究。让我们先来看看 SRGAN 的完整架构（**图 2**）。

一些**要点**要注意：

- 生成器网络采用残差块，其思想是保持来自先前层的信息有效，并允许网络自适应地从更多特征中进行选择。
- 我们传递低分辨率图像，而不是添加随机噪声作为发生器输入。

**鉴别器网络**非常标准，其工作原理与普通 GAN 中的鉴别器一样。

SRGANs 中的**突出因素**是感知损失函数。虽然生成器和鉴别器将基于 GAN 架构进行训练，但 SRGANs 使用另一个损失函数的帮助来达到其目的地：感知/内容损失函数。

这个想法是，SRGAN 设计了一个损失函数，通过计算出感知相关的特征来达到它的目标。因此，不仅对抗性的损失有助于调整权重，内容损失也在发挥作用。

**内容损失**被定义为 VGG 损失，这意味着然后按像素比较预训练的 VGG 网络输出。真实图像 VGG 输出和伪图像 VGG 输出相似的唯一方式是当输入图像本身相似时。这背后的直觉是，逐像素比较将有助于实现超分辨率的核心目标。

当 GAN 损失和含量损失相结合时，结果确实是正的。我们生成的超分辨率图像非常清晰，能够反映高分辨率（HR）图像。

在我们的项目中，为了展示 SRGAN 的威力，我们将它与预训练的发生器和原始高分辨率图像进行比较。为了使我们的训练更有效，我们将把我们的数据转换成 [`TFRecords`](https://www.tensorflow.org/tutorials/load_data/tfrecord)。

## 配置您的开发环境

要遵循这个指南，您需要在您的系统上安装 OpenCV 库。

幸运的是，OpenCV 可以通过 pip 安装：

```py
$ pip install opencv-contrib-python
$ pip install tensorflow
```

**如果您需要帮助配置 OpenCV 的开发环境，我们强烈推荐阅读我们的** [**pip 安装 OpenCV 指南**](https://pyimagesearch.com/2018/09/19/pip-install-opencv/)——它将在几分钟内让您启动并运行。

## 在配置开发环境时遇到了问题？

说了这么多，你是：

- 时间紧迫？
- 了解你雇主的行政锁定系统？
- 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
- **准备好在您的 Windows、macOS 或 Linux 系统上运行代码？**

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是预先配置的，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！** 无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

## 项目结构

我们首先需要回顾我们的项目目录结构。

首先访问本教程的 **“下载”** 部分，检索源代码和示例图像。

从这里，看一下目录结构：

```py
!tree .
.
├── create_tfrecords.py
├── inference.py
├── outputs
├── pyimagesearch
│   ├── config.py
│   ├── data_preprocess.py
│   ├── __init__.py
│   ├── losses.py
│   ├── srgan.py
│   ├── srgan_training.py
│   ├── utils.py
│   └── vgg.py
└── train_srgan.py

2 directories, 11 files
```

在 `pyimagesearch` 目录中，我们有：

- `config.py`：包含完整项目的端到端配置管道。
- `data_preprocess.py`：包含辅助数据处理的功能。
- `__init__.py`：使目录的行为像一个 Python 包。
- `losses.py`：初始化训练 SRGAN 所需的损耗。
- `srgan.py`：包含 SRGAN 架构。
- `srgan_training.py`：包含运行 SRGAN 训练的训练类。
- `utils.py`：包含附加实用程序。
- `vgg.py`：初始化用于感知损失计算的 VGG 模型。

在根目录中，我们有：

- `create_tfrecords.py`：从我们将要使用的数据集创建 `TFRecords`。
- `inference.py`：使用训练好的模型进行推理。
- `train_srgan.py`：使用 `srgan.py` 和 `srgan_training.py` 脚本执行 SRGAN 训练。

## 创建配置管道

在实施 SRGAN 时，有许多因素在起作用。为此，我们创建了一个在整个项目中使用的全局配置文件。让我们转到位于 `pyimagesearch` 目录中的 `config.py` 文件。

```py
# import the necessary packages
import os

# name of the TFDS dataset we will be using
DATASET = "div2k/bicubic_x4"

# define the shard size and batch size
SHARD_SIZE = 256
TRAIN_BATCH_SIZE = 64
INFER_BATCH_SIZE = 8

# dataset specs
HR_SHAPE = [96, 96, 3]
LR_SHAPE = [24, 24, 3]
SCALING_FACTOR = 4

# GAN model specs
FEATURE_MAPS = 64
RESIDUAL_BLOCKS = 16
LEAKY_ALPHA = 0.2
DISC_BLOCKS = 4

# training specs
PRETRAIN_LR = 1e-4
FINETUNE_LR = 1e-5
PRETRAIN_EPOCHS = 2500
FINETUNE_EPOCHS = 2500
STEPS_PER_EPOCH = 10
```

在**第 5 行**，引用了 `TFDS` 数据集。我们将在我们的项目中使用 [`div2k`](https://data.vision.ee.ethz.ch/cvl/DIV2K/) 数据集。该数据集的目的是帮助进行图像超分辨率研究，因为它包含各种高分辨率图像。

在**第 8 行**，我们已经定义了创建 `TFRecords` 所需的分片大小。随后是**第 9 和第 10 行**的训练和推理批量。

在**第 13 行**，定义高分辨率图像形状。这是我们的输出形状，图像将被放大。定义的下一个变量是低分辨率形状，它将作为我们的输入（**第 14 行**）。

相应地，比例因子被定义为 `4`（96/24）（**第 15 行**）。

在**第 18-21 行**中，定义了 GAN 型号规格。这些是：

- `FEATURE_MAPS`：定义 CNN 的过滤器尺寸
- `RESIDUAL_BLOCKS`：如前所述，生成器利用残差块，这定义了残差块的数量
- `LEAKY_ALPHA`：为我们的激活函数值定义 `alpha` 参数
- `DISC_BLOCKS`：定义鉴别器的块

然后我们定义训练参数（**第 24-28 行**），包括：

- `PRETRAIN_LR`：学习率定义预训练。
- `FINETUNE_LR`：用于微调的学习率
- `PRETRAIN_EPOCHS`：定义为预训练的时期数
- `FINETUNE_EPOCHS`：用于微调的时期数
- `STEPS_PER_EPOCH`：定义每个时期运行的步数

```py
# define the path to the dataset
BASE_DATA_PATH = "dataset"
DIV2K_PATH = os.path.join(BASE_DATA_PATH, "div2k")

# define the path to the tfrecords for GPU training
GPU_BASE_TFR_PATH = "tfrecord"
GPU_DIV2K_TFR_TRAIN_PATH = os.path.join(GPU_BASE_TFR_PATH, "train")
GPU_DIV2K_TFR_TEST_PATH = os.path.join(GPU_BASE_TFR_PATH, "test")

# define the path to the tfrecords for TPU training
TPU_BASE_TFR_PATH = "gs://<PATH_TO_GCS_BUCKET>/tfrecord"
TPU_DIV2K_TFR_TRAIN_PATH = os.path.join(TPU_BASE_TFR_PATH, "train")
TPU_DIV2K_TFR_TEST_PATH = os.path.join(TPU_BASE_TFR_PATH, "test")

# path to our base output directory
BASE_OUTPUT_PATH = "outputs"

# GPU training SRGAN model paths
GPU_PRETRAINED_GENERATOR_MODEL = os.path.join(BASE_OUTPUT_PATH,
    "models", "pretrained_generator")
GPU_GENERATOR_MODEL = os.path.join(BASE_OUTPUT_PATH, "models",
    "generator")

# TPU training SRGAN model paths
TPU_OUTPUT_PATH = "gs://<PATH_TO_GCS_BUCKET>/outputs"
TPU_PRETRAINED_GENERATOR_MODEL = os.path.join(TPU_OUTPUT_PATH,
    "models", "pretrained_generator")
TPU_GENERATOR_MODEL = os.path.join(TPU_OUTPUT_PATH, "models",
    "generator")

# define the path to the inferred images and to the grid image
BASE_IMAGE_PATH = os.path.join(BASE_OUTPUT_PATH, "images")
GRID_IMAGE_PATH = os.path.join(BASE_IMAGE_PATH, "grid.png")
```

在**第 31 行和第 32 行**，我们已经定义了存储数据集的引用路径。

由于我们将在 GPU 和 TPU 上训练我们的数据，我们已经为每个训练选择分别创建了 `tfrecords`。如你所知，这个项目是数据密集型的。因此，需要将我们的数据转换到 `tfrecords` 以进行优化和更快的训练。

首先，我们为 GPU 训练数据定义了到 `tfrecords` 的路径（**第 35-37 行**）。接下来是参考 TPU 训练数据的 `tfrecords` 的定义（**第 40-42 行**）。

训练和推断数据路径完成后，我们在**第 45 行**定义了全局输出目录。

我们将比较预训练的主干和我们完全训练的发电机模型。我们在**第 48-51 行**定义了 GPU 预训练生成器和普通生成器。

如前所述，由于我们也将在 TPU 上训练，我们在**第 54-58 行**上定义单独的 TPU 训练输出和发生器路径。

最后，我们在**第 61 行和第 62 行**添加推断图像子目录以及网格图像子目录，以结束我们的 `config.py` 脚本。

## 搭建数据处理管道

由于数据无疑是我们项目中最重要的一块拼图，我们必须建立一个广泛的数据处理管道来处理我们所有的需求，这涉及到几种数据扩充方法。为此，让我们移到 `pyimagesearch` 目录中的 `data_preprocess.py`。

我们创建了一系列函数来帮助我们扩充数据集。

