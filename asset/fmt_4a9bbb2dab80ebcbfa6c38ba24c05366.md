
# ProGAN：渐进增长的生成性对抗网络

> 原文：<https://blog.paperspace.com/progan/>

![faces](img/6bfa2264917a1cecffa8932504748877.png)

Photo by [Andrew Seaman](https://unsplash.com/@amseaman?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit) / [Unsplash](https://unsplash.com/?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit)

人类学习的过程是一个渐进的曲线。作为婴儿，我们在几个月的时间里慢慢地从坐、爬、站、走、跑等等进步。大多数对概念的理解也是从初学者逐渐进步，并继续学习到高级/大师水平。即使是语言的学习也是一个渐进的过程，从学习字母表、理解单词开始，最后发展形成句子的能力。这些例子提供了人类如何理解最基本概念的要点。我们慢慢适应并学习新的主题，但这样的场景在机器和深度学习模型的情况下如何工作？

在以前的博客中，我们已经研究了几种不同类型的生成性敌对网络，它们都有自己独特的方法来获得特定的目标。之前的一些作品包括[循环甘](https://blog.paperspace.com/unpaired-image-to-image-translations-with-cycle-gans/)、 [pix-2-pix 甘](https://blog.paperspace.com/pix2pix-gan/)、【their 甘，以及其他多个生成网络，都有各自独特的特质。然而，在这篇文章中，我们将重点关注一个名为*GANs*Progressive Growing 的生成性对抗网络，它以大多数人都会采用的方式学习模式，从最低级开始，到更高级的理解。本文提供的代码可以有效地运行在 Paperspace Gradient 平台上，利用其大规模、高质量的资源来实现预期的结果。

## 简介

在 ProGANs 之前建立的大多数生成网络使用独特的技术，主要涉及损失函数的修改以获得期望的结果。这些体系结构的生成器和鉴别器中的层总是同时被训练。此时，大多数生成网络都在改进其他基本特征和参数，以提高结果，但并不真正涉及渐进增长。然而，随着*逐渐增长的生成性对抗网络*的引入，训练程序的重点是逐渐增长网络，一次一层。

对于这种渐进增长的训练过程，直观的想法是经常人为地将训练图像缩小和收缩到最小的像素化尺寸。一旦我们有了最低分辨率的图像，我们就可以开始训练程序，随着时间的推移获得稳定性。在本文中，我们将更详细地探讨 ProGANs。在接下来的部分中，我们将学习对 ProGANs 如何工作有一个概念性理解的大部分要求。然后从头开始构建网络以生成面部结构。事不宜迟，让我们深入了解这些创意网络。

---

## 理解程序

![](img/b2bdd7bc76c5f6714cfbeb8e2aa5871f.png)

[Image Source](https://arxiv.org/pdf/1710.10196.pdf)

ProGAN 网络的主要思想是从最低层到最高层构建。在接下来的[研究论文](https://arxiv.org/pdf/1710.10196.pdf)中，作者描述了生成器和鉴别器逐步学习的方法。如上图所示，我们从一个 4 x 4 的低分辨率图像开始，然后开始添加额外的微调和更高的参数变量，以获得更有效的结果。网络首先学习并理解 4 x 4 图像的工作原理。一旦完成，我们开始教它 8 x 8 的图像，16 x 16 的分辨率，等等。上述示例中使用的最高分辨率为 1024 x 1024。

这种渐进式训练的方法使模型在整个训练过程中获得了前所未有的结果，整体稳定性更高。我们知道，这一革命性网络的主要理念之一是利用不断发展的技术。我们之前也注意到，它没有像其他架构一样过多地考虑这些网络的损失函数。在本实验中使用了默认的 Wasserstein 损失，但是也可以使用其他类似的损失函数，如最小平方损失。观众可以从我之前的一篇关于沃瑟斯坦生成对抗网络(WGAN)的文章中，通过这个[链接](https://blog.paperspace.com/wgans/)了解更多关于这种损失的信息。

除了渐进生长网络的概念之外，本文还介绍了其他一些有意义的主题，即最小批量标准偏差、新层中的褪色、像素归一化和均衡学习速率。在我们着手实现这些概念之前，我们将在本节中更详细地探索和理解每一个概念。

由于只考虑小批量，所以小批量标准偏差鼓励生成网络在生成的图像中产生更多变化。由于只考虑小批量，鉴别器更容易区分图像的真假，迫使生成器生成更多种类的图像。这种简单的技术解决了生成网络的一个主要问题，与各自的训练数据相比，生成的图像通常变化较小。

![](img/537e87a0a53b35bae09bb8e9c03e8e69.png)

[Image Source](https://arxiv.org/pdf/1710.10196.pdf)

研究论文中讨论的另一个重要概念是在新层中引入淡化。当从一个阶段过渡到另一个阶段时，即从较低分辨率切换到下一个较高分辨率时，新的层被平滑地淡入。这防止了在添加这个新层时先前的层受到突然的“冲击”。参数$\alpha$用于控制衰落。该参数在多次训练迭代中线性插值。如上图所示，最终公式可以写成如下形式：

$$(1-\ alpha)\倍上采样\，层+(\ alpha)\倍输出\，层$ $

我们将在本节简要介绍的最后两个概念是均衡学习率和像素归一化。通过均衡的学习速率，我们可以相应地调整每一层的权重。公式类似于明凯初始化或 he 初始化。但是均衡学习率在每次向前传递时都使用它，而不是把它作为一个单独的初始化器。最后，使用像素归一化代替批量归一化，因为注意到内部协变量移位的问题在 GANs 中并不突出。像素归一化将每个像素中的特征向量归一化为单位长度。有了对这些基本概念的理解，我们可以着手构建用于生成面部图像的 ProGAN 网络架构。

---

## 从零开始构建 ProGAN 架构网络

在本节中，我们将涵盖从零开始构建渐进增长的生成性对抗网络所需的大多数必要元素。我们将致力于利用这些网络架构生成面部图像。完成这个编码构建的主要要求是一个像样的用于训练的 GPU（或 Paperspace Gradient Platform）以及 TensorFlow 和 Keras 深度学习框架的一些基础知识。如果你不熟悉这两个库，我推荐你看看 TensorFlow 的这个[链接](https://blog.paperspace.com/absolute-guide-to-tensorflow/)和 Keras 的下面这个[链接](https://blog.paperspace.com/the-absolute-guide-to-keras/)。让我们从导入必要的库开始。

### 导入基本库

第一步，我们将导入有效计算 ProGAN 网络所需的所有基本库。我们将导入 TensorFlow 和 Keras 深度学习框架，用于构建最佳鉴别器和生成器网络。NumPy 库将用于大多数需要执行的数学运算。我们也将利用一些计算机视觉库来相应地处理图像。此外，可以使用简单的 pip install 命令安装 mtcnn 库。下面是代表这个项目所需的所有库的代码片段。

```py
from math import sqrt
from numpy import load, asarray, zeros, ones, savez_compressed
from numpy.random import randn, randint
from skimage.transform import resize
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.models import Sequential, Model
from tensorflow.keras.layers import Input, Dense, Flatten, Reshape, Conv2D
from tensorflow.keras.layers import UpSampling2D, AveragePooling2D, LeakyReLU, Layer, Add
from keras.constraints import max_norm
from keras.initializers import RandomNormal
import mtcnn
from mtcnn.mtcnn import MTCNN
from keras import backend
from matplotlib import pyplot
import cv2
import os
from os import listdir
from PIL import Image
import cv2
```

### 数据预处理

本项目数据集可从以下 [网站](https://drive.google.com/file/d/0B7EVK8r0v71pZjFTYXZWM3FlRnM/view?usp=sharing&resourcekey=0-dYn9z10tMJOBAkviAcfdyQ)下载。*名人面孔属性(CelebA)数据集*是用于面部检测和识别相关任务的更受欢迎的数据集之一。在本文中，我们将主要使用这些数据，在 ProGAN 网络的帮助下生成新的独特面孔。我们将在下一个代码块中定义的一些基本函数将帮助我们以更合适的方式处理项目。首先，我们将定义一个函数来加载图像，将其转换为 RGB 图像，并以 numpy 数组的形式存储它。

在接下来的几个函数中，我们将利用预训练的多任务级联卷积神经网络(MTCNN)，它被认为是用于人脸检测的最先进的精度深度学习模型。使用这个模型的主要目的是确保我们只考虑这个名人数据集中可用的人脸，而忽略一些不必要的背景特征。因此，在将图像调整到所需的大小之前，我们将使用之前安装在本地系统上的 mtcnn 库来执行面部检测和提取。

```py
# Loading the image file
def load_image(filename):
    image = Image.open(filename)
    image = image.convert('RGB')
    pixels = asarray(image)
    return pixels

# extract the face from a loaded image and resize
def extract_face(model, pixels, required_size=(128, 128)):
    # detect face in the image
    faces = model.detect_faces(pixels)
    if len(faces) == 0:
        return None

    # extract details of the face
    x1, y1, width, height = faces[0]['box']
    x1, y1 = abs(x1), abs(y1)

    x2, y2 = x1 + width, y1 + height
    face_pixels = pixels[y1:y2, x1:x2]
    image = Image.fromarray(face_pixels)
    image = image.resize(required_size)
    face_array = asarray(image)

    return face_array

# load images and extract faces for all images in a directory
def load_faces(directory, n_faces):
    # prepare model
    model = MTCNN()
    faces = list()

    for filename in os.listdir(directory):
        # Computing the retrieval and extraction of faces
        pixels = load_image(directory + filename)
        face = extract_face(model, pixels)
        if face is None:
            continue
        faces.append(face)
        print(len(faces), face.shape)
        if len(faces) >= n_faces:
            break

    return asarray(faces)
```

根据您的系统功能，下一步可能需要一些时间来完全计算。数据集中有大量可用的数据。如果读者有更多的时间和计算资源，最好提取整个数据，并在完整的 CelebA 数据集上进行训练。然而，出于本文的目的，我将只利用 10000 张图片进行个人培训。使用下面的代码片段，我们可以提取数据并以 `.npz` 压缩格式保存，以备将来使用。

```py
# load and extract all faces
directory = 'img_align_celeba/img_align_celeba/'
all_faces = load_faces(directory, 10000)
print('Loaded: ', all_faces.shape)

# save in compressed format
savez_compressed('img_align_celeba_128.npz', all_faces)
```

可以加载保存的数据，如下面的代码片段所示。

```py
# load the prepared dataset
from numpy import load
data = load('img_align_celeba_128.npz')
faces = data['arr_0']
print('Loaded: ', faces.shape)
```

### 构建基本功能

在这一节中，我们将着重于构建我们之前在理解 ProGANs 如何工作时讨论过的所有函数。我们将首先构造像素归一化函数，该函数允许我们将每个像素中的特征向量归一化为单位长度。下面的代码片段可用于计算相应的像素归一化。

```py
# pixel-wise feature vector normalization layer
class PixelNormalization(Layer):
    # initialize the layer
    def __init__(self, **kwargs):
        super(PixelNormalization, self).__init__(**kwargs)

    # perform the operation
    def call(self, inputs):
        # computing pixel values
        values = inputs**2.0
        mean_values = backend.mean(values, axis=-1, keepdims=True)
        mean_values += 1.0e-8
        l2 = backend.sqrt(mean_values)
        normalized = inputs / l2
        return normalized

    # define the output shape of the layer
    def compute_output_shape(self, input_shape):
        return input_shape
```

在我们之前讨论的下一个重要方法中，我们将确保模型在小批量标准偏差上训练。小批量功能仅用于鉴频器网络的输出层。我们利用 minibatch 标准偏差来确保模型考虑较小的批次，从而使生成的各种图像更加独特。下面是计算迷你批次标准差的代码片段。
