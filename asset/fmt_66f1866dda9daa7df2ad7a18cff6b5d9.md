
# 图像去雾的深度学习——什么、为什么和如何

> 原文：<https://blog.paperspace.com/image-dehazing-the-what-why-and-how/>

雾霾是一种常见的大气现象，会损害日常生活和机器视觉系统。雾霾的存在降低了场景的能见度，影响了人们对物体的判断，浓厚的雾霾甚至会影响日常活动，如交通安全。对于计算机视觉来说，在大多数情况下，雾霾通过部分或完全遮挡物体来降低捕获图像的质量。它会影响模型在高级视觉任务中的可靠性，进一步误导机器系统，如自动驾驶。所有这些使得图像去雾成为一项有意义的低级视觉任务。

![](img/37c8713b6fd8579b8548858a74e5b503.png)

Examples of images with haze and their corresponding dehazed images. Source: [O-HAZE Dataset](https://data.vision.ee.ethz.ch/cvl/ntire18//o-haze/)

因此，许多研究者试图从模糊图像中恢复出高质量的清晰场景。在深度学习被广泛用于计算机视觉任务之前，图像去雾算法主要依赖于各种先验假设和大气散射模型。这些基于统计规则的方法的处理流程具有良好的可解释性，但是当面对复杂的真实世界场景时，它们可能会表现出缺点。因此，最近在图像去雾方面的努力采用了深度学习模型。

在这篇文章中，我们将涵盖图像去雾的数学基础，并讨论不同类别的去雾。我们将看看深度学习文献中提出的最流行的图像去雾架构，并详细讨论图像去雾的应用。

# 图像去雾的数学建模

大气散射模型是模糊图像生成过程的经典描述，其数学定义如下:

![](img/42b7e6af3878310c5cedb48cee0b978a.png)

这里， *I(x)* 是观察到的模糊图像， *J(x)* 是要恢复的场景亮度(“干净图像”)。有两个关键参数: *A* 表示全局大气光， *t(x)* 是传输矩阵，定义如下，散射系数“ *β* ”，物体与相机的距离 *d(x)* :

![](img/19888a44dd29ef9255f371fc3100c234.png)

这个数学模型背后的想法是，光线在到达相机镜头之前会被空气中的悬浮颗粒(薄雾)散射。实际捕获的光量取决于存在多少薄雾，反映在 *β* 中，也取决于物体离相机有多远，反映在 *d(x)* 中。

深度学习模型试图学习传输矩阵。大气光单独计算，基于大气散射模型恢复干净图像。

# 图像去雾的评价指标

视觉线索不足以评估和比较不同去雾方法的性能，因为它们本质上是非常主观的。需要一种通用的去雾性能定量方法来公平地比较模型。

峰值信噪比(PSNR)和结构相似性(SSIM)指数是用于评估去雾性能的两个最常用的评估度量。一般来说，与现有技术相比，PSNR 和 SSIM 度量都用于去雾方法的公平评估

接下来让我们讨论这些指标。

## PSNR

峰值信噪比或 PSNR 是一种客观度量，其测量通过去雾算法获得的无雾图像和地面真实图像之间的信号失真程度。在数学上，它定义如下，其中“DH”表示从模型获得的去雾图像，而“GT”表示地面真实干净图像:

![](img/22c43aba63dbb88afdb0bdf4977c921c.png)

这里，“MSE”代表图像之间的像素级均方误差，“M”是图像中一个像素的最大可能值(对于 8 位 RGB 图像，我们习惯 M=255)。PSNR 值(以分贝/dB 为单位)越高，重建质量越好。在`Python3`中，PSNR 可以编码如下:

```py
import numpy as np
from math import log10

def PSNR(img1, img2):
    mse = np.mean((img1 - img2) ** 2)
    if(mse == 0):  # MSE is zero means no noise is present in the signal .
                  # Therefore PSNR have no importance.
        return 100
    max_pixel = 255.0
    psnr = 10 * log10(max_pixel**2 / mse)
    return psnr
```

## SSIM

由于 PSNR 在人类视觉判断方面无效，因此，许多研究人员利用了结构相似性指数度量(SSIM)，这是一种主观测量，根据地面真实图像和去雾图像之间的对比度、亮度和结构一致性来评估去雾性能。

![](img/128f720ccf7c29bda5399b19baae0043.png)![](img/e65609ad156eb3ab1586e67984ff4020.png)

SSIM 的范围在 0 和 1 之间，其中较高的值表示较大的结构一致性，因此去雾效果较好。在`Python3`中，`skimage`包中包含了 SSIM 函数，可以很方便地使用:

```py
from skimage.metrics import structural_similarity as ssim

similarity = ssim(img1, img2)
```

# 单幅与多幅图像去雾

根据可用的输入信息量，存在两种类型的图像去雾方法。在单幅图像去雾中，只有一幅模糊图像可用，它需要映射到它的去雾对应物。然而，在多图像去雾中，同一场景或物体的多个模糊图像是可用的，它们都被用于映射到单个去雾图像。

在单幅图像去雾方法中，由于可用的输入信息量较少，因此在重构的去雾图像中可能出现伪图案，该伪图案与原始图像的上下文没有可辨别的联系。这可能会产生歧义，进而导致最终(人类)决策者的误导。

在完全监督的多图像去雾方法中，典型地，对干净图像(地面实况)使用不同的退化函数，以获得相同场景的略微不同类型的模糊图像。由于可用信息的多样性，这有助于模型做出更好的概括。

直观上，我们可以理解多图像去雾性能更好，因为它有更多的输入信息要处理。然而，在这种情况下，计算成本也增加了几倍，使得它在许多具有大量资源约束的应用场景中不可行。此外，获得同一物体的多个模糊图像通常是乏味且不实际的。因此，在诸如监视、水下探测等应用中，单幅图像去雾与真实世界更密切相关。，虽然是更有挑战性的问题陈述。

然而，在一些应用领域，如遥感领域，同一场景的多幅模糊图像通常很容易获得，因为多颗卫星和多台相机(通常在不同的曝光设置下)同时拍摄同一地点的图像。

一种使用多图像去雾的方法是基于 CNN 的 [RSDehazeNet](https://ieeexplore.ieee.org/abstract/document/9134800) 模型，以从多光谱遥感数据中去除薄雾。RSDehazeNet 由三种类型的模块组成:

1.  通道细化块或 CRB，用于对通道特征之间的相互依赖性进行建模，因为多光谱图像的通道高度相关

2.  残差信道细化块或 RCRB，因为具有残差块的 CNN 模型能够捕捉弱信息，从而驱动网络以更快的速度收敛并具有更高的性能。

3.  特征融合块(FFB ),用于特征地图的全局融合和多光谱遥感图像的去雾。

RSDehazeNet 模型的架构如下所示。

![](img/141dae3f9c53af8039a9937f145e33fa.png)

Source: [Paper](https://ieeexplore.ieee.org/abstract/document/9134800)

通过 RSDehazeNet 模型获得的一些结果如下所示。

![](img/7af125e8b16f224dfd6ba4e94547c2ce.png)

Source: [Paper](https://ieeexplore.ieee.org/abstract/document/9134800)

# 去雾方法的分类

基于模糊输入图像的地面真实图像的可用性，图像去雾方法可以分为以下几类:

1.  监督方法

2.  半监督方法

3.  无监督方法

接下来让我们讨论这些方法。

## 监督方法

在完全监督的方法中，对应于模糊图像的去雾图像都可以用于训练网络。有监督去雾模型通常需要不同类型的监督信息来指导训练过程，如透射图、大气光、无霾图像标签等。

快速准确的多尺度去雾网络就是这样一种解决单幅图像去雾问题的监督方法，其目的是提高网络的推理速度。fame ed-Net 由一个完全卷积的端到端多尺度网络(带有三个不同尺度的编码器)组成，可以有效地处理任意大小的模糊图像。著名的网络模型的架构如下所示。

![](img/d74f7aec5d9df4a1db62989f9832ed24.png)

Source: [Paper](https://doi.org/10.1109/TIP.2019.2922837)

## 半监督方法

半监督学习是一种机器学习范式，其中大数据集的小子集(比如说 5-10%的数据)包含基础事实标签。因此，一个模型会受到大量未标记数据以及少量用于网络训练的标记样本的影响。与全监督方法相比，半监督方法在图像去雾方面受到的关注较少。

PSD 或 Principled Synthetic-to-Real 去雾是一种半监督去雾模型，包括两个阶段:监督预训练和非监督微调。对于预训练，作者使用合成数据并使用真实模糊的未标记数据进行无监督微调，采用无监督的[域适应](https://www.v7labs.com/blog/domain-adaptation-guide)进行合成到真实图像的转换。模型框架如下所示。

![](img/ea380609d4150350eb91fc0f46721bfd.png)

Source: [Paper](https://openaccess.thecvf.com/content/CVPR2021/papers/Chen_PSD_Principled_Synthetic-to-Real_Dehazing_Guided_by_Physical_Priors_CVPR_2021_paper.pdf)

与现有技术相比，通过 PSD 方法获得的一些视觉结果如下所示。

![](img/85340aa6e7a2ae69dccb8ced619aeaaf.png)

Source: [Paper](https://openaccess.thecvf.com/content/CVPR2021/papers/Chen_PSD_Principled_Synthetic-to-Real_Dehazing_Guided_by_Physical_Priors_CVPR_2021_paper.pdf)

## 无监督方法

在无监督学习中，数据标签是完全缺失的。深度网络将需要完全使用非结构化数据进行训练。这使得图像去雾问题更加具有挑战性。

例如， [SkyGAN](https://openaccess.thecvf.com/content/WACV2021/papers/Mehta_Domain-Aware_Unsupervised_Hyperspectral_Reconstruction_for_Aerial_Image_Dehazing_WACV_2021_paper.pdf) 是一种无监督去雾模型，其利用生成式对抗网络(GAN)架构来对高光谱图像去雾。SkyGAN 使用具有循环一致性的条件 GAN (cGAN)框架，即，添加正则化参数，假设去模糊图像在降级时应该再次返回模糊输入图像。SkyGAN 模型的架构如下所示。

![](img/ed96b39d2384b189124ba62d59d331c0.png)

Source: [Paper](http://paper)

SkyGAN 模型获得的结果令人印象深刻，因为它们甚至超过了完全监督的方法。获得的一些视觉结果如下所示。

![](img/c37dcc678ec75e93cd6a17a7a6992a12.png)

Source: [Paper](http://paper)

受监督的单一去雾问题的代码中最重要的部分是管理自定义数据集，以获得模糊和干净的图像。同样的 PyTorch 代码如下所示:

```py
import torch
import torch.utils.data as data
import torchvision.transforms as transforms
import numpy as np
from PIL import Image
import os

class DehazingDataset(data.Dataset):
    def __init__(self, hazy_images_path, clean_images_path, transform=None):
        #Get the images
        self.hazy_images = [hazy_images_path + f for f in os.listdir(hazy_images_path) if  f.endswith('.jpg') or f.endswith('.png') or f.endswith('.jpeg')]
        self.clean_images = [clean_images_path + f for f in os.listdir(clean_images_path) if f.endswith('.jpg') or f.endswith('.png') or f.endswith('.jpeg')]

        #Filter the images to ensure they are counterparts of the same scene
        self.filter_files()
        self.size = len(self.hazy_images)
        self.transform=transform

    def filter_files(self):
        assert len(self.hazy_images) == len(self.clean_images)
        hazy_ims = []
        clean_ims = []
        for hazy_img_path, clean_img_path in zip(self.hazy_images, self.clean_images):
            hazy = Image.open(hazy_img_path)
            clean = Image.open(clean_img_path)
            if hazy.size == clean.size:
                hazy_ims.append(hazy_img_path)
                clean_ims.append(clean_img_path)
        self.hazy_images = hazy_ims
        self.clean_images = clean_ims

    def __getitem__(self, index):
        hazy_img = self.rgb_loader(self.hazy_images[index])
        clean_img = self.rgb_loader(self.clean_images[index])
        hazy_img = self.transform(hazy_img)
        clean_img = self.transform(clean_img)
        return hazy_img, clean_img

    def rgb_loader(self, path):
        with open(path, 'rb') as f:
            img = Image.open(f)
            return img.convert('RGB')

    def __len__(self):
        return self.size

#Main code for dataloader

hazy_path = "/path/to/train/haimg/"
clean_path = "/path/to/train/cleimg/"
transforms = transforms.Compose([
                                 transforms.Resize((224, 224)),
                                 transforms.ToTensor(),
                                 transforms.Normalize([0.485, 0.456, 0.406],[0.229, 0.224, 0.225])
                                 ])
dataset = DehazingDataset(hazy_path, clean_path, transform = transforms)
data_loader = data.DataLoader(dataset=dataset,
                              batch_size=32,
                              shuffle=True,
                              num_workers=2)
```

一旦数据集准备就绪，任何图像到图像的转换模型代码都可以应用于它。

# 流行的模型

多年来，已经提出了几种不同的基于深度学习的模型架构来解决图像去雾问题。让我们讨论一些主要的模型，它们已经成为未来研究方向的垫脚石。这些模型中的大多数在各自的 GitHub 存储库中都有 Python 实现。

如果你想在渐变中使用下面的代码，只需打开下面的链接，将库克隆到笔记本中。这个笔记本预先设置了上面使用的代码。

## MSCNN

MSCNN ，或称多尺度卷积神经网络，是针对单幅图像去雾问题的早期尝试之一。顾名思义，MSCNN 本质上是多尺度的，有助于从朦胧图像中学习有效特征，用于场景透射图的估计。场景透射图首先由粗尺度网络估计，然后由细尺度网络细化。
