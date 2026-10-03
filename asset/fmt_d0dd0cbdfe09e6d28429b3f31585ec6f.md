
# SRGAN：超分辨率生成对抗网络

> 原文：<https://blog.paperspace.com/super-resolution-generative-adversarial-networks/>

![A picture taken just after sunset giving it some sort of a tense look.](img/461083688d28756ed4cabffc2679fa0a.png)

Photo by [Karim MANJRA](https://unsplash.com/@karim_manjra?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit) / [Unsplash](https://unsplash.com/?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit)

如今，高分辨率图像和高清视频是人们享受 R&R 时最流行的必需品。特定图像或视频的质量越高，观众的整体观看体验就变得越愉快和值得关注。当今世界开发的每一项现代化视觉技术都旨在满足高质量视频和音频性能的要求。随着这些图像和视频质量的快速提高，这些产品的供应和需求也在快速增长。然而，由于正当程序中面临的技术限制，可能并不总是能够获得或生成最高质量的图像或视频。

超分辨率生成对抗网络（SRGANs）提供了对由于技术约束或导致这些限制的任何其他原因而遇到的这些问题的解决方案。借助这些巨大的 GAN 架构，您可以将许多低分辨率图像或视频内容升级为高分辨率实体。

在本文中，我们的主要目标是使用这些 SRGAN 模型架构来实现从较低质量图像获得超分辨率图像的目标。我们将探索这个架构，并用 SRGANs 网络构建一个简单的项目。我建议看看我之前的两部作品，以了解这篇文章的最新内容。要开始使用 GANs，请查看以下链接——“[生成性对抗网络（GANs）完全指南](https://blog.paperspace.com/complete-guide-to-gans/)”；要进一步了解 DCGANs，请查看以下链接——“[开始使用 DCGANs](https://blog.paperspace.com/getting-started-with-dcgans/)”。

在本文中，我们将涵盖与理解如何在 SRGANs 的帮助下将低分辨率图像转换为超分辨率图像相关的大多数基本内容。在简要介绍了众多的分辨率频谱并理解了 SRGAN 的基本概念后，我们将开始实现 SRGAN 的架构。我们将构建生成器和鉴别器模型，我们可以利用它们来构建许多与 SRGAN 相关的项目。我们将最终用这些架构开发一个项目，并进一步了解它们的实现是如何工作的。如果您的本地系统无法访问高质量的 GPU，强烈建议您利用 Paperspace 上的 Gradient Platform 来为我们开发的项目产生最有效的结果。

## 简介

![](img/9355f637bf525152849a5b7fc4490afe.png)

[Image Source](https://www.youtube.com/watch?v=sUhbIdSd6dc)

在我们进一步探讨超分辨率图像这个话题之前，让我们先了解一下现代世界中常见的各种视频质量。在线观看视频时，典型的较低质量是 144p、240p 或 360p。这些分辨率描述了您可以流化或观看特定视频或查看图像的较低质量。在如此低的分辨率下，特定视觉表示的一些更精细的细节和更适当的关注点可能无法被人眼察觉。因此，观众的整体体验可能不如预期的那样美观。

480p 分辨率是大多数观看格式的最低标准分辨率。该分辨率支持 640 X 480 像素大小的质量，并且是早期计算中的典型标准。观看视觉表示的这个标准定义（SD）具有 4:3 的纵横比，并且被认为是大多数表示的规范。从 720p 开始，更进一步的是高清晰度（HD），通常像素大小约为 1280 x 720。

然后，我们有 1080p 短格式的全高清（FHD），代表 1920x1080 的像素大小，还有 1440p 短格式的四高清（QHD），代表 2560x1440 的像素大小。所有这三种比例都具有 16:9 的纵横比，并且是大多数普通计算引擎更广泛使用的一些比例。最终的缩放范围包括 2K、4K 和 8K 分辨率的更现代的可视化光谱。随着技术进步的改善，目标是进一步改善这些图像和视频质量，以便观众或观众能够获得最佳体验。

但是，我们可能会注意到，有时我们没有获得我们想要的图像质量或视频质量。这些原因可能是相机镜头类型、缩放功能、缺乏高效技术、无效编辑、模糊背景捕捉或任何其他类似因素。虽然一些软件可能有助于解决这个问题，但解决这些问题的最佳高级解决方案之一是借助深度学习神经网络，即超分辨率生成对抗网络（SRGANs）架构，将这些低分辨率图像（或视频）转换为更高质量的内容。

在上面的 GIF 表示中，我们可以注意到视频的较低图像分辨率在 135p 的观看范围内，并且它缺少图像中一些非常重要的细节。内容的整体质量，如较细的岩石颗粒的飞行和宇宙飞船的整体视图，看起来相当模糊。然而，通过使用 SRGANs，视频被转换为 540p 格式，使观众能够更好地了解电影的复杂细节。我推荐查看下面的图片来源剪辑，因为它展示了一个从低分辨率到高分辨率的星际电影场景转换的伟大工作。现在让我们对 SRGANs 有一个概念性的了解，然后根据所获得的知识相应地实现它们。

---

## 了解 SRGANs

SRGANs 的概念是最早的技术之一，它允许模型对大多数图像视觉效果实现近 4 倍的放大系数。从低分辨率图像估计并生成高分辨率图像的想法是一项极具挑战性的任务。CNN 早期用于制作高分辨率图像，训练速度更快，精确度更高。然而，在某些情况下，它们无法恢复更精细的细节，并且经常生成模糊的图像。提出的 SRGAN 架构解决了这些问题中的大部分，用于生成高质量、最先进的图像。

大多数处理超分辨率的监督算法利用所获取的高分辨率图像和特定图像的地面真实情况之间的均方误差损失。这种方法被证明是方便的，因为最小化均方误差自动最大化峰值信噪比（PSNR）。PSNR 是用于评估超分辨率图像的最常用术语之一。然而，这些术语更倾向于寻找每个单独像素的特征，而不是更多的视觉感知属性，例如特定图片的高纹理细节。

因此，下面的关于使用生成对抗网络生成*照片级真实单幅图像超分辨率*的[研究论文](https://arxiv.org/pdf/1609.04802.pdf)提出了一种损失，该损失被确定为借助于新引入的称为感知损失的损失来对抗更多面向感知的特征。VGG 损失是在实时风格传输的感知损失和超分辨率超分辨率和风格传输框架中引入的一种内容损失。感知损失是对抗性损失和内容损失的结合。这一损失的提法可以用以下解释来解释。

![](img/623754ca852ae8b55a5bad254ebc45b8.png)

这种损失优于均方误差损失，因为我们不关心图像的逐像素比较。我们最关心的是图像质量的提高。因此，通过在 SRGAN 模型中使用该损失函数，我们能够获得更理想的结果。

---

## 分解 SRGAN 架构

在本文的这一部分，我们将更详细地了解 SRGAN 体系结构的构造。我们将分别探讨生成器和鉴别器架构，并理解它们是如何工作的。生成器架构基本上是用于生成高质量超分辨率图像的全卷积 SRRESNET 模型。作为图像分类器的鉴别器模型的添加被构造成确保整体架构根据图像的质量进行调整，并且所得到的图像更加优化。SRGAN 架构可生成具有高感知质量的逼真自然图像。

### 生成器

![](img/506d498d31500d389a549c3226a74ff3.png)

[Image Source](https://arxiv.org/pdf/1609.04802.pdf)

SRRESNET 生成器网络的生成器架构由低分辨率输入组成，该输入通过 9×9 内核和 64 个特征映射的初始卷积层，然后是参数 ReLU 层。值得注意的是，整个发生器架构利用参数 ReLU 作为主要激活功能。选择参数 ReLU 的原因是因为它是将低分辨率图像映射到高分辨率图像这一特定任务的最佳非线性函数之一。

像 ReLU 这样的激活函数也可以执行以下任务，但是当小于零的值被直接映射到零时，由于死神经元的概念，可能会出现一些问题。另一种选择是 Leaky ReLU，其中小于零的值被映射到用户设置的数字。然而，在参数 ReLU 的情况下，我们可以让神经网络自己选择最佳值，因此在这种情况下是首选的。

前馈全卷积 SRRESNET 模型的下一层利用了一堆残余块。每个残差块包含一个 3×3 内核和 64 个特征映射的卷积层，随后是一个批量归一化层、一个参数化 ReLU 激活函数、另一个批量归一化的卷积层和一个最终的逐元素求和方法。逐元素求和方法使用前馈输出和跳过连接输出来提供最终的结果输出。

关于下面的神经网络体系结构，需要注意的一个关键方面是，每个卷积层都使用相似的填充，因此下面的输入和输出的大小不会改变。不像 U-Net 架构这样的完全卷积网络，你可以从下面的[链接](https://blog.paperspace.com/unet-architecture-image-segmentation/)查看，通常利用池层来减少图像大小。但是，我们不要求我们的 SRGAN 模型满足以下条件，因为图像大小不需要减小。相反，这与我们希望实现的目标恰恰相反。

一旦构建了残差块，就构建了生成器模型的其余部分，如上图所示。在卷积层的 4x 上采样之后，我们利用该生成器模型架构中的像素混洗器来产生超分辨率图像。像素混洗器从通道维度获取值，并将它们粘贴到高度和宽度维度中。在这种情况下，高度和宽度都乘以 2，而通道除以 2。本文的下一部分将详细介绍生成器架构构建的代码。

### 鉴别器

![](img/93eed080eb2a91fde4ddac9742f1b0f3.png)

[Image Source](https://arxiv.org/pdf/1609.04802.pdf)

鉴频器架构以支持典型 GAN 程序的最佳方式构建。生成器和鉴别器都在相互竞争，同时都在改进。当鉴别器网络试图找到假图像时，发生器试图产生真实的图像，以便它可以逃避鉴别器的检测。在 SRGANs 的情况下工作也是类似的，其中生成模型 *G* 的目标是欺骗一个可微分的鉴别器 *D*，该鉴别器被训练来区分超分辨率图像和真实图像。

因此，上图所示的鉴别器架构可以区分超分辨率图像和真实图像。所构造的鉴别器模型旨在解决对立的极小极大问题。这个方程的公式的一般思想可以解释如下：

![](img/cbf87dc6dacd1fa26d409ff69d8aa7f3.png)

构造的鉴别器体系结构非常直观，易于理解。我们利用一个初始卷积层，后面跟着一个泄漏 ReLU 激活函数。对于该结构，泄漏 ReLU 的 alpha 值被设置为 0.2。然后我们有一堆卷积层的重复块，后面是批量归一化层和泄漏 ReLU 激活函数。一旦有了五个这样的重复块，我们就有了致密层，然后是用于执行分类动作的 sigmoid 激活功能。请注意，初始起始卷积大小为 64 x 64，在两个完整的块之后乘以 2，直到我们达到 512 x 512 的 8 倍放大因子。这个鉴别器模型帮助生成器更有效地学习并产生更好的结果。

---

## 与 SRGANs 一起开发项目

在本文的这一部分，我们将与 SRGANs 一起开发一个项目。有许多数据集可用于完成这项任务。该研究论文利用了来自 ImageNet 数据集的 35 万幅图像的随机样本。然而，ImageNet 数据集的大小约为 150 GB，训练这样一个模型将花费大量时间。因此，对于这个项目，我们将在多样化的 2k（div2k）数据中使用一个更方便、更小的数据集，大约 5GB。

对于这个项目，我们将利用 TensorFlow 和 Keras 深度学习框架来构建 SRGAN 模型，并根据需要对其进行训练。如果你对这两个库都不熟悉，我建议你看看下面的[指南](https://blog.paperspace.com/absolute-guide-to-tensorflow/)来了解 TensorFlow，以及这个[链接](https://blog.paperspace.com/the-absolute-guide-to-keras/)来开始使用 Keras。用于构建这个项目的大部分代码来自下面的 [GitHub 库](https://github.com/jlaihong/image-super-resolution)，我强烈推荐查看。事实上，我建议将 `datasets` 和 `utils` 文件夹下载到您的工作目录中，因为这将简化提取数据的工作，并且我们可以专注于构建和训练 SRGANs 架构模型。

### 导入基本库

开始 SRGAN 项目的第一步是实现执行以下任务所需的所有基本库。确保您的设备上启用了 TensorFlow 的 GPU 版本，并导入以下代码块中提到的所有必需的库。损耗、优化器、层、VGG16 损耗的 VGG19 架构和其他必要的库。其他重要的导入是从前面提到的 GitHub 链接的下载文件夹中直接导入。确保 `datasets` 和 `utils` 文件夹位于您的工作目录中。这些将用于简化数据集准备，并减少训练模型的工作量。

```py
import tensorflow as tf
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.optimizers.schedules import PiecewiseConstantDecay
from tensorflow.keras.losses import MeanSquaredError, BinaryCrossentropy, MeanAbsoluteError
from tensorflow.keras.layers import Input, Conv2D, BatchNormalization, Add, Lambda, LeakyReLU, Flatten, Dense
from tensorflow.python.keras.layers import PReLU
from tensorflow.keras.applications.vgg19 import VGG19, preprocess_input
from tensorflow.keras.models import Model
from tensorflow.keras.metrics import Mean
from PIL import Image
import time
import os

from datasets.div2k.parameters import Div2kParameters 
from datasets.div2k.loader import create_training_and_validation_datasets
from utils.normalization import normalize_m11, normalize_01, denormalize_m11
from utils.dataset_mappings import random_crop, random_flip, random_rotate, random_lr_jpeg_noise
from utils.metrics import psnr_metric
from utils.config import config
from utils.callbacks import SaveCustomCheckpoint
```

### 准备数据集

多样化的 2K 数据集包含许多分辨率的高质量图像，这对于我们想要构建的 SRGANs 模型来说是完美的。你可以从下面的[网站](https://data.vision.ee.ethz.ch/cvl/DIV2K/)下载数据集。为了阅读本文的其余部分，我建议您下载下面代码片段中提到的四个单独的 zip 文件。这四个文件包含低分辨率和高分辨率图像的训练和验证文件。下载完成后，您可以相应地提取它们。

确保创建一个标记为 `div2k` 的新目录，并将所有提取的文件放在新创建的目录中。我们有低分辨率图像及其对应的高分辨率图像，我们的模型将利用这些图像进行训练。在研究论文中，他们使用了 96 x 96 大小的随机作物，因此我们将在训练方法中使用相同的作物。低分辨率图像的每个样本将被相应地裁剪成其对应的高分辨率面片。
