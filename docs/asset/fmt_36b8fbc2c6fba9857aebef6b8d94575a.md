

# 使用 PyTorch 构建您自己的生成性对抗网络（GAN）

> 原文：<https://pub.towardsai.net/build-your-own-generative-adversarial-network-gan-using-pytorch-c367b8506987?source=collection_archive---------0----------------------->

## [深度学习](https://towardsai.net/p/category/machine-learning/deep-learning)

## 使用 PyTorch 使用 DCGAN 生成人脸的简单分步指南

> 生成对抗网络是近十年来机器学习中最有趣的概念。
> 
> ——Yann LeCun（Facebook AI 总监）

GAN 是由蒙特利尔大学的博士生 Ian Goodfellow 在 2014 年首次提出的。GAN 最常见的应用之一是生成图像。有一个[网站](https://thispersondoesnotexist.com/)展示不存在的人脸，这正是 GAN 能力的体现，也是本课中我们要构建的内容。

生成对抗网络由两个相互竞争的神经网络——**生成器**和**鉴别器**——组成。我将在本课后面详细解释每个步骤。如果你对这个话题完全不熟悉，建议你先学习以下课程：

*   Luis Serrano 对 GAN 的介绍
*   Ian Goodfellow 的研究论文

本课结束时，你将能够从头开始训练和构建自己的生成对抗网络。那么，让我们开始吧。

我也在 Google Colab [这里](https://github.com/Ahmad-shaikh575/Face-Generation-using-GANS/blob/master/dlnd_face_generation_colab.ipynb)建立了这个生成网络。你可以轻松打开 Google Colaboratory 并跟进。

# 前方的路

*   步骤 0：导入数据集
*   步骤 1：图像的加载和预处理
*   步骤 2：定义鉴别器算法
*   步骤 3：定义生成器算法
*   步骤 4：编写训练算法
*   步骤 5：训练模型
*   步骤 6：测试模型

你兴奋吗？让我们开始吧！

# 步骤 0：导入数据集

第一步是下载数据并将其加载到内存中。我们将使用[名人面孔属性数据集（CelebA）](http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html)来训练你的对抗网络。

*   点击[此处](https://s3.amazonaws.com/video.udacity-data.com/topher/2018/November/5be7eb6f_processed-celeba-small/processed-celeba-small.zip)下载数据集。
*   解压缩数据集。
*   克隆这个 Github [仓库](https://github.com/Ahmad-shaikh575/Face-Generation-using-GANS.git)。

完成后，你可以在 Colab 环境中打开它，也可以使用自己的电脑来训练模型。

# 导入必要的库

在笔记本的第一个代码块中导入所有要使用的库，这始终被认为是一个好的实践。

# 步骤 1：图像的加载和预处理

在这一步中，我们将对上一节中下载的图像数据进行预处理。将采取以下步骤：

1.  调整图像大小
2.  转换为张量
3.  加载到 PyTorch 数据集中
4.  加载到 PyTorch 数据加载器中

图像的大小应足够小，这将有助于加快模型训练。张量本质上是 NumPy 数组，我们将图像转换为 PyTorch 中所需的 NumPy 数组。

然后，我们将这个转换加载到 PyTorch 数据集。之后，我们将训练数据分成小批量。这个数据加载器将在每次迭代中为我们的模型提供图像数据。

然后，我们将使用 NumPy 和 pyplot 检查加载的图像数据。该[辅助函数](https://www.javatpoint.com/pytorch-testing-of-image-recognition-model)在笔记本中提供。调用此函数后，你会得到类似下面的输出。

![从数据集中加载](img/8491e4d69c6c96f179b7e99349b932e5.png)

当数据被加载后，我们就可以对图像进行预处理了。

# 图像预处理

我们将在训练中使用 [tanh](https://stackoverflow.com/questions/41489907/generative-adversarial-networks-tanh) 激活函数作为生成器。该生成器的输出范围在 -1 到 1 之间。我们也需要将图像重新缩放到这个范围内，所以你需要这样做。

这个函数将缩放任何输入图像。我们将在稍后的训练中使用该功能。

现在我们完成了枯燥的预处理步骤，激动人心的部分来了。现在我们需要为生成器和鉴别器神经网络编写代码。

# 步骤 2：定义鉴别器算法

![鉴别器模型视觉效果。](img/bf7e177f4926b445a92b879e3d7382b9.png) [图片来源](https://www.google.com/search?q=generator+model+in+gans&tbm=isch&ved=2ahUKEwiNwfSS-dLxAhUHXxoKHSLfBsUQ2-cCegQIABAA&oq=generator+model+in+gans&gs_lcp=CgNpbWcQAzoECAAQGFD5K1jnMmDfOWgAcAB4AIABgwKIAbYMkgEDMi03mAEAoAEBqgELZ3dzLXdpei1pbWfAAQE&sclient=img&ei=najmYM3-HYe-aaK-m6gM&bih=819&biw=1920#imgrc=6zeXQnrqCq4NMM)

鉴别器是一种能够区分真假图像的神经网络。真实图像和生成器生成的图像都将被输入给它。

我们将首先定义一个辅助函数，它在创建卷积网络层时非常方便。

这个辅助函数接收创建任何卷积层所需的参数，并返回一个顺序容器。现在我们将使用这个辅助函数来创建我们自己的鉴别器网络。

# 步骤 3：定义生成器算法

![生成器模型视觉效果](img/a7e94ccd1f7bd4512c41eca03ea67099.png) [图片来源](https://www.google.com/search?q=generator+model+in+gans&tbm=isch&client=2ahUKEwiNwfSS-dLxAhUHXxoKHSLfBsUQ2-cCegQIABAA&oq=generator+model+in+gans&gs_lcp=CgNpbWcQAzoECAAQGFD5K1jnMmDfOWgAcAB4AIABgwKIAbYMkgEDMi03mAEAoAEBqgELZ3dzLXdpei1pbWfAAQE&sclient=img&ei=najmYM3-HYe-aaK-m6gM&bih=819&biw=1920#imgrc=6zeXQrqCq4NMM)

从图中可以看出，我们将一个高斯噪声向量输入网络，它以某种形式输出。图中的 `z` 表示噪声，右边的 `G(z)` 表示生成的样本。

与鉴别器类似，我们将首先创建一个辅助函数来构建生成器网络，如下所示：

现在，是时候构建生成器网络了！

为了帮助模型更快地收敛，我们将初始化线性层和卷积层的权重。根据[研究论文](https://arxiv.org/pdf/1511.06434.pdf)：

> *所有权重均从以零为中心的正态分布初始化，标准偏差为 0.02。*

我们将为此定义一个函数，如下所示：

现在，我们将初始化超参数和两个网络，如下所示：

输出应该类似于：

![网络初始化输出](img/06688ce502921482045ae30d98f0a344.png)

**鉴别器损失：**

> *对于鉴别器，总损失是真实和虚假图像的损失之和，即 `d_loss = d_real_loss + d_fake_loss`。*
> 
> *记住，我们希望鉴别器为真实图像输出 1，为虚假图像输出 0，因此我们需要设置损失来反映这一点。*
> 
> *来源：* [*DCGAN 研究论文*](https://arxiv.org/pdf/1511.06434.pdf)

我们将定义两个损失函数，一个用于真实损失，另一个用于虚假损失，如下所示：

**生成器损失：**

> *生成器损失仅在标签翻转时看起来相似。生成器的目标是让鉴别器*认为*它生成的图像是*真实的*。*
> 
> *来源：* [*DCGAN 研究论文*](https://arxiv.org/pdf/1511.06434.pdf)

现在，是时候为我们的网络设置优化器了。

我将使用 Adam 优化器进行训练，因为它被认为对 GAN 训练有好处。你可以参考[这篇论文](https://arxiv.org/abs/1906.04848)来选择你自己的优化器。超参数的值是根据这篇研究论文设定的，他们通过实验证明了这些值是最佳的！

# 步骤 4：编写训练算法

我们必须为两个神经网络编写训练算法。首先，我们需要初始化噪声向量，并在整个训练过程中保持固定。

**对于鉴别器：**

我们首先将真实图像通过鉴别器网络，然后计算真实损失。然后，我们生成假图像并通过鉴别器网络，以计算虚假损失。

在计算真实和虚假损失后，我们将它们相加，并采取优化步骤进行训练。

**对于生成器：**

我们将对生成器网络的训练做类似的事情。在通过鉴别器传递假图像后，我们将计算其真实损失，然后优化生成器网络。

# 步骤 5：训练模型

现在我们将开始训练，共 **100 个 epoch**。

经过训练后，损失图看起来会像这样：

![训练损失图](images/78050d0928960d0c7c9201ad2df3ebe8.png)

我们可以看到，鉴别器损失非常平滑，甚至在 100 个 epoch 后也收敛到某个特定值。但生成器损失则急剧上升。

从下面的结果中可以看到，在 60 个 epoch 之后，生成的图像开始失真。因此，我们可以得出结论，60 个 epoch 可以被认为是最佳的训练时长。

因为这两个损失在那时都处于最小值，并且生成器正在产生一些非常好的图像！

# 步骤 6：测试模型

**10 个 epoch 后：**

![10 个 epoch 后的结果](images/cee68131939cf674596ba50649b10589.png)

**20 个 epoch 后：**

![20 个 epoch 后的结果](images/70604c63e032f0089fd3353cd9962ce0.png)

**30 个 epoch 后：**

![30 个 epoch 后的结果](images/72bf755f6c01fbfb8e1075e00f3cd954.png)

**40 个 epoch 后：**

![40 个 epoch 后的结果](images/35d9ae29378b74069b28430dc82a7dcf.png)

**50 个 epoch 后：**

![50 个 epoch 后的结果](images/8e85a713e45e54db4a4450ab2f8583a6.png)

**60 个 epoch 后：**

![60 个 epoch 后的结果](images/0ff2313a588c00baabc49fdddd329e4c.png)

# 结论

我们可以看到，训练一个生成对抗网络并不意味着它一定会生成好的图像。

从结果中可以看出，在 40-60 个 epoch 期间，生成器生成的图像相对其他时期更好。

你可以尝试改变优化器、学习率和其他超参数，以使其产生更好的图像！你能坚持到这里真是太好了！

整个笔记本可以在[这里](https://github.com/Ahmad-shaikh575/Face-Generation-using-GANS)找到。

这是我的 [Github](https://github.com/Ahmad-shaikh575) 和 [LinkedIn](https://www.linkedin.com/in/ahmad-shaikh-5a0b3a1b3/) 账户，欢迎随时联系。

# 参考

*   [DCGAN 原始论文](https://arxiv.org/pdf/1511.06434.pdf) — Alec Radford 等人的研究论文。
*   [研究论文作者](https://arxiv.org/abs/1906.04848) — Hugo Berard 等人。
*   [Udacity 深度学习纳米学位](https://www.udacity.com/course/deep-learning-nanodegree--nd101)

