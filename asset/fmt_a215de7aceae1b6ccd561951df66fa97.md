
在本章中，我们研究了 GAN 的两个主要组成部分：生成器和判别器。我们讨论了设计生成器和判别器架构的重要性，并探讨了在指导训练过程和优化模型方面起关键作用的损失函数。

此外，我们深入研究了 VAE，它涉及生成建模的概率方法。VAE 利用编码和解码神经网络的能力，使它们能够学习输入数据的有意义表示，并通过从潜在空间采样来生成新样本。

构建 GAN 模型是机器学习和计算机视觉领域中一个令人兴奋且快速发展的领域。虽然挑战依然存在，GAN 仍在不断推动生成建模的边界，并在艺术、娱乐和许多其他领域具有巨大的应用潜力。

在下一章中，我们将了解更多关于应用 GAN 进行图像重建的内容。

## 要点回顾

* 生成模型旨在学习并模拟底层数据分布，以生成新的、逼真的数据点。
* GAN 和 VAE 是两种流行的生成模型，各自具有学习和生成数据的方法。
* GAN 由两个神经网络组成，即生成器和判别器，它们参与一个双人极小极大博弈。生成器旨在产生与真实数据无法区分的数据，而判别器的目标是区分真实数据和生成数据。
* 深度卷积 GAN（DCGAN）是 GAN 的一种变体，在生成器和判别器中都使用卷积层。实现 DCGAN 涉及定义生成器和判别器模型、指定损失函数以及训练 GAN。
* VAE 是结合了自编码器和概率建模思想的生成模型。它们旨在学习数据与潜在空间之间的概率映射，从而实现受控的数据生成和插值。我们开发了一个 VAE 模型来重建图像。

## 参考文献

* GAN by Ian Goodfellow, a NIPS 2016 tutorial: `https://www.youtube.com/watch?v=HGYYEUSm-0Q`
* Generative models by OpenAI: `https://openai.com/research/generative-models`
* Convolution arithmetic: `https://github.com/vdumoulin/conv_arithmetic`
* TensorFlow Conv2DTranspose layer official documentation: `https://www.tensorflow.org/api_docs/python/tf/keras/layers/Conv2DTranspose`
* TensorFlow LeakyReLU layer official documentation: `https://www.tensorflow.org/api_docs/python/tf/keras/layers/LeakyReLU`

---

[1] Ian Goodfellow, Jean Pouget-Abadie, Mehdi Mirza, Bing Xu, David Warde-Farley, Sherjil Ozair, Aaron Courville, and Yoshua Bengio. "Generative adversarial nets." Advances in neural information processing systems 27 (2014).

[2] Anh Nguyen, Jeff Clune, Yoshua Bengio, Alexey Dosovitskiy, and Jason Yosinski. "Plug & play generative networks: Conditional iterative generation of images in latent space." In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 4467-4477. 2017.

[3] Alec Radford, Luke Metz, and Soumith Chintala. "Unsupervised representation learning with deep convolutional generative adversarial networks." arXiv preprint arXiv:1511.06434 (2015).

[4] Han Xiao, Kashif Rasul, and Roland Vollgraf. "Fashion-mnist: a novel image dataset for benchmarking machine learning algorithms." arXiv preprint arXiv:1708.07747 (2017).

[5] Diederik P. Kingma and Max Welling. "Auto-encoding variational bayes." arXiv preprint arXiv:1312.6114 (2013).

加入本书的 Discord 空间

加入本书的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的互动环节：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/Discord.png)

# 第 14 章

## 使用 GAN 生成人工人脸

## 引言

人工智能领域取得了显著的进步，尤其是在计算机视觉领域。其中一个引起广泛关注、令研究人员和爱好者着迷的领域是**人造人脸生成**。随着生成对抗网络（GANs）的出现，一种新颖而强大的方法应运而生，能够创建高度逼真、视觉吸引力十足的合成人脸。

生成人造人脸的能力具有巨大的潜力，应用范围广泛，涵盖电子游戏、虚拟现实、电影制作、人脸识别系统，乃至人机交互等领域。GANs 作为一类深度学习模型，通过生成几乎与真实图像无法区分的照片级真实感图像，彻底改变了图像合成领域。它们在生成面部图像方面显著推进了最先进技术的发展，克服了以往技术的诸多挑战和局限性。

本章将深入探讨使用 GANs 生成人造人脸所采用的技术和方法。我们将深入研究其基本概念和底层原理，这些原理使得生成令人信服且多样化的人脸图像成为可能。

此外，我们将研究生成人脸所面临的挑战。我们将考察一种名为**条件 GAN** 的 GAN 变体，并深入探讨其可控人脸合成的独特特性。本章旨在为读者提供关于人造人脸生成的全面概述，最终推动计算机视觉和人机交互领域的可能性边界。

## 结构

本章将涵盖以下主题：

* 条件生成对抗网络
* cGANs 的架构与训练
* cGANs 的应用
* 理解数据
* 构建模型
* 训练 cGAN 模型
* 生成并绘制输出结果

## 目标

本章演示了条件生成对抗网络（cGAN）的实现，用于创建特定年龄类别的合成人脸图像。本章旨在探索 cGANs 在生成逼真且多样化的人脸图像方面的能力，同时将生成过程以年龄标签为条件进行控制。本章将介绍 cGANs 的概念，并描述 cGANs 与传统 GANs 的区别。本章将介绍使用 TensorFlow 2 开发的条件 GAN 的架构，包括生成器和判别器网络。本章还将讨论所选架构背后的原理，以及为适应年龄条件所做的任何修改。此外，本章将指导我们使用适当的损失函数、优化器和数据管道来训练 cGANs，并演示如何使用训练好的 cGAN 生成给定年龄类别的合成人脸图像。

## 条件生成对抗网络

GAN 框架的一个重要扩展是 cGAN^(1)，它引入了**条件生成**的概念。我们在第 13 章《学习构建 GAN 模型》中了解到，标准 GAN 由两个主要组件组成：生成器和判别器。生成器以随机噪声为输入并生成合成数据，而判别器旨在区分真实数据和虚假数据。生成器和判别器在双人极小极大博弈中同时训练，其中生成器试图欺骗判别器，而判别器则努力正确分类真实和虚假数据。

cGAN 通过在生成器和判别器中引入额外信息来扩展传统 GAN 架构。这些额外信息被称为**条件变量**，使我们能够控制生成过程并产生期望的输出。这些条件变量可以是任何辅助信息，例如类别标签、文本描述或输入图像。

## cGANs 的架构与训练

在 cGAN 中，生成器和判别器架构经过修改以适应条件变量。生成器接收随机噪声和条件变量作为输入，生成基于所提供信息的条件样本。判别器则接收真实或生成的样本以及相应的条件变量，并判断其真实性。cGAN 的架构如图 14.1 所示，该图直接取自原始 cGAN 论文：

![](img/Figure_14.1.png)

图 14.1：cGAN 架构

在训练过程中，目标是优化生成器和判别器网络。生成器旨在生成不仅逼真而且适当条件的样本。相反，判别器学习区分真实和虚假样本，同时考虑条件变量。通过迭代过程，生成器和判别器网络变得越来越擅长生成紧密匹配目标分布的条件输出。

## cGANs 的应用

cGANs 有许多实际应用。其中一些解释如下：

* **图像到图像转换**：cGANs 擅长在保留特定属性的同时将图像从一个域转换到另一个域。例如，它们可以将草图转换为逼真的图像，将白天场景转换为夜晚场景，甚至根据提供的条件变量将马变成斑马。

生成器接收来自一个域的输入图像（灰度图像）和一个条件输入（标签图或部分目标图像）。它生成目标域的输出图像。判别器也接收输出图像和用于生成器的相同条件输入。然后它试图区分生成输出和目标域的真实图像。图像到图像转换的示例如下所示，这些示例取自 Phillip Isola 等人撰写的论文^(2)：

![](img/Figure_14.2.png)

图 14.2：使用 cGAN 进行图像到图像转换

* **语义图像合成**：通过在类别标签或文本描述上条件化生成器，cGANs 能够生成与特定语义概念对齐的图像。这在计算机视觉领域有广泛的应用，包括生成不同物体类别的图像，甚至基于文本输入创建独特的构图。在文本到图像合成中，条件 GAN 将文本描述作为条件输入，并生成与该描述对应的图像。文本到图像转换的示例如下所示，这些示例直接取自 Scott Reed 等人撰写的论文^(3)：

![](img/Figure_14.3.png)

图 14.3：使用 cGAN 进行文本到图像转换

* **交互式图像生成**：cGANs 可用于交互式应用，用户可以通过条件变量控制生成过程。例如，用户可以调整生成人脸的属性，如年龄、性别或情绪，提供可定制和交互式的体验。

* **数据增强**：通过在特定属性上条件化生成器，cGANs 可用于训练机器学习模型时的数据增强。生成器接收条件信息并生成合成数据样本，而判别器则试图区分真实和生成数据，同时考虑数据和条件信息。合成样本的条件信息需要与期望增强的特征保持一致。这有助于多样化训练数据，提高模型的鲁棒性和泛化能力。

cGANs 在生成逼真且受控的输出方面展现出了卓越的能力。在本章中，我们将探索如何开发一个条件生成对抗网络，用于生成针对不同年龄组的人造人脸。通过在生成器和判别器架构中引入条件变量，cGANs 能够对生成的样本进行精确控制。随着 cGANs 领域的不断发展，我们可以期待更加复杂和多样化的应用，进一步模糊人工智能世界中真实与合成之间的界限。

## 理解数据

为了开发用于生成人造人脸的 cGAN 模型，我们将使用 IMDB-WIKI 人脸图像。IMDB-WIKI 带年龄和性别标签的人脸图像数据集，可在苏黎世联邦理工学院（ETH Zurich）获取，是计算机视觉领域中一个全面且广泛使用的数据集。它包含大量面部图像及相应的年龄和性别标签，使其成为年龄估计、性别分类和人脸识别等各种任务的宝贵资源。该数据集结合了两个现有数据集——IMDb 数据集和 Wikipedia 数据集，创建了一个多样化且广泛的面部图像集合。该数据集的主页是 `https://data.vision.ee.ethz.ch/cvl/rrothe/imdb-wiki/`。我们将仅使用来自 Wikipedia 的面部图像，其大小约为 1 GB。该网站提供了一个 Matlab（`.mat`）文件，包含所有图像的元信息。元信息包含：

- `dob`：出生日期
- `photo_taken`：照片拍摄年份
- `full_path`：图像文件路径
- `gender`：0 表示女性，1 表示男性，NaN 表示未知
- `name`：名人姓名
- `face_location`：人脸位置
- `face_score`：检测器分数（越高越好）。Inf 表示图像中未检测到人脸
- `second_face_score`：第二高分数人脸的检测器分数。这有助于忽略包含多张人脸的图像。如果未检测到第二张人脸，该分数为 NaN

该数据集涵盖了广泛的年龄范围，从新生儿到老年人，并包含了来自不同种族、性别和背景的多样化个体。图像来自公开可用的 IMDb 和 Wikipedia 页面，提供了来自不同领域的丰富多样的面部表征。在该数据集中，每张人脸图像都关联有一个年龄标签，表示图像拍摄时个人的大致年龄。除了年龄标签外，数据集还为每张人脸图像包含了性别标签。这促进了性别分类任务，并允许探索面部图像中与性别相关的特征。该数据集作为宝贵的资源，推动了对面部图像理解和分析的进步。

### 预处理元数据

要开始人脸生成应用的工作，我们需要导入必要的库，如以下代码所示：

```
import numpy as np
import pandas as pd
import tensorflow as tf
import scipy.io
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
```

从 IMDB-WIKI 人脸数据的主页，我们可以复制 WIKI 仅人脸数据集的位置为 `https://data.vision.ee.ethz.ch/cvl/rrothe/imdb-wiki/static/wiki_crop.tar`。我们需要通过 `wget` 命令获取该数据集。然后，我们可以从 tar 归档文件中提取数据。参考以下代码：

```
!wget -qq https://data.vision.ee.ethz.ch/cvl/rrothe/imdb-wiki/static/wiki_crop.tar
!tar -xf wiki_crop.tar
```

执行上述代码后，我们可以在会话文件存储的左侧面板中看到 `wiki_crop` 目录。

`wiki_crop` 目录包含一个名为 `wiki.mat` 的 Matlab 文件，其中包含图像文件的元数据。我们将使用 `scipy.io` 中的 `loadmat()` 函数来读取 Matlab 文件。参考以下代码：

```
metadata = scipy.io.loadmat("wiki_crop/wiki.mat")
```

如上述代码所示，变量 `metadata` 包含 `wiki.mat` 文件的内容。数据以字典形式加载，我们可以使用名为 `"wiki"` 的键来访问数据。我们将提取 `"dob"`、`"photo_taken"`、`"full_path"`、`"name"`、`"face_score"` 和 `"second_face_score"` 的值，并从中创建一个 pandas DataFrame。参考以下代码：

```
df = pd.DataFrame(columns=["dob", "photo_taken", "full_path", "name", "face_score", "second_face_score"])
df["dob"] = metadata["wiki"][0, 0]["dob"][0]
df["photo_taken"] = metadata["wiki"][0, 0]["photo_taken"][0]
df["full_path"] = ["wiki_crop/"+i[0] for i in metadata["wiki"][0, 0]["full_path"][0]]
df["name"] = metadata["wiki"][0, 0]["name"][0]
df["face_score"] = metadata["wiki"][0, 0]["face_score"][0]
df["second_face_score"] = metadata["wiki"][0, 0]["second_face_score"][0]
```

如上述代码所示，我们使用键 `wiki` 提取了元数据。存在嵌套数组，然后我们获取值并插入到 pandas DataFrame 的相应列中。创建 pandas DataFrame 将使数据操作部分变得更加容易。

我们需要保留只有单张人脸的图像。这意味着我们将只保留 `second_face_score` 为 NaN 的图像。参考以下代码：

```
df = df[df["second_face_score"].isna()]
```

现在，如果我们通过运行 `df.shape` 来检查 DataFrame `df` 的形状，应该会看到共有 58232 行。

有些图像未检测到人脸，它们的 `face_score` 为 `-Inf` 或负无穷。由于负无穷是可能的最低值，它也是列 `face_score` 的最小值。如果我们考虑 `face_score` 大于其最小值的行，就可以排除未检测到人脸的图像。参考以下代码：

```
df = df[df["face_score"] > min(df["face_score"])]
```

我们现在将通过获取出生日期与照片拍摄年份之间的差值来计算照片中人物的年龄。我们将创建一个函数来获取该差值。参考以下代码：

```
def get_age(taken, dob):
    birth = datetime.fromordinal(int(dob)) + timedelta(days=dob%1) - timedelta(days = 366)
    if birth.month < 7:
        return taken - birth.year
    else:
        return taken - birth.year - 1

df["age"] = df.apply(lambda x: get_age(x["photo_taken"], x["dob"]), axis=1)
```
