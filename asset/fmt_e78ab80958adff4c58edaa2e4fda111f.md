
如果你的损失函数开始返回`NaN`，很可能你的权重已经增长到足以导致溢出错误。

这并不一定在你开始训练网络时立即发生。有时网络可能愉快地训练数小时，然后突然损失函数返回`NaN`，你的网络就爆炸了。这可能会极其令人恼火。为了防止这种情况发生，你需要理解梯度爆炸问题的根本原因。

## 协变量偏移

将输入数据缩放到神经网络的原因之一是为了确保训练在最初几次迭代中有一个稳定的开始。由于网络的权重最初是随机的，未缩放的输入可能会产生巨大的激活值，从而立即导致梯度爆炸。例如，我们通常不会将 0–255 的像素值直接输入到输入层，而是将这些值缩放到–1 到 1 之间。

因为输入被缩放了，所以很自然地期望所有后续层的激活值也相对良好地缩放。最初这可能是正确的，但随着网络训练的进行，权重逐渐远离其随机初始值，这个假设可能会开始失效。这种现象被称为*协变量偏移*。

### 协变量偏移类比

想象一下，你抱着一摞高高的书，突然被一阵风吹到。你将书向风吹的反方向移动以作补偿，但在这个过程中，一些书发生了移动，使得这摞书比之前稍微不稳定一些。起初，这没问题，但随着每一阵风吹来，这摞书变得越来越不稳定，直到最终书移动得太多，整摞书倒塌了。这就是协变量偏移。

将此与神经网络联系起来，每一层就像这摞书中的一本书。为了保持稳定，当网络更新权重时，每一层都隐含地假设其来自下一层的输入分布在迭代过程中大致一致。然而，由于没有任何机制阻止任何激活分布在某个方向上发生显著偏移，这有时会导致权重值失控和网络整体崩溃。

### 使用批归一化进行训练

*批归一化*是一种能大幅减少此问题的技术。其解决方案出奇地简单。在训练过程中，批归一化层计算其每个输入通道在整个批次上的均值和标准差，并通过减去均值并除以标准差来进行归一化。然后，每个通道有两个可学习的参数：缩放（`gamma`）和偏移（`beta`）。输出就是归一化后的输入，经过`gamma`缩放和`beta`偏移。图 2-14 展示了整个过程。

![](img/gdl2_0214.png)

**图 2-14\. 批归一化过程**（来源：[Ioffe and Szegedy, 2015](https://arxiv.org/abs/1502.03167)）^(6)

我们可以在全连接层或卷积层之后放置批归一化层来归一化输出。

> **提示**
>
> 参考我们之前的例子，这有点像用几组可调节的小弹簧连接书层，以确保它们的位置随时间推移不会发生整体的巨大偏移。

### 使用批归一化进行预测

你可能想知道这个层在预测时是如何工作的。当涉及到预测时，我们可能只想预测单个观测值，因此没有*批次*来计算均值和标准差。为了解决这个问题，在训练期间，批归一化层还会计算每个通道的均值和标准差的移动平均值，并将此值存储为层的一部分，以便在测试时使用。

一个批归一化层包含多少个参数？对于前一层的每个通道，需要学习两个权重：缩放（`gamma`）和偏移（`beta`）。这些是*可训练*参数。每个通道还需要计算移动平均值和标准差，但由于它们是从通过层的数据中推导出来的，而不是通过反向传播训练出来的，因此它们被称为*不可训练*参数。总的来说，这为前一层的每个通道提供了四个参数，其中两个是可训练的，两个是不可训练的。

在 Keras 中，`BatchNormalization`层实现了批归一化功能，如示例 2-14 所示。

#### 示例 2-14\. Keras 中的`BatchNormalization`层

```
from tensorflow.keras import layers
layers.BatchNormalization(momentum = 0.9)
```

`momentum`参数是在计算移动平均值和移动标准差时赋予前一个值的权重。

## Dropout

在备考时，学生通常会使用往届试卷和样题来提高对学科材料的理解。有些学生试图记住这些问题的答案，但在考试中却会遇到困难，因为他们并没有真正理解学科内容。最优秀的学生使用练习材料来加深他们的普遍理解，这样即使面对他们从未见过的新问题，他们仍然能够正确回答。

同样的原则也适用于机器学习。任何成功的机器学习算法都必须确保它能泛化到未见过的数据，而不仅仅是*记住*训练数据集。如果一个算法在训练数据集上表现良好，但在测试数据集上表现不佳，我们说它存在*过拟合*问题。为了对抗这个问题，我们使用*正则化*技术，这些技术确保模型在开始过拟合时受到惩罚。

正则化机器学习算法的方法有很多，但对于深度学习来说，最常见的方法之一是使用*dropout*层。这个想法由 Hinton 等人在 2012 年提出^(7)，并在 Srivastava 等人 2014 年的一篇论文中进行了阐述^(8)。

Dropout 层非常简单。在训练过程中，每个 dropout 层从前一层中随机选择一组单元，并将其输出设置为 0，如图 2-15 所示。

令人难以置信的是，这个简单的添加通过确保网络不会过度依赖某些单元或单元组（这些单元实际上只是记住了训练集中的观测值）来大幅减少过拟合。如果我们使用 dropout 层，网络就不能过度依赖任何一个单元，因此知识更均匀地分布在整个网络中。

![](img/gdl2_0215.png)

**图 2-15\. Dropout 层**

这使得模型在泛化到未见过的数据时表现更好，因为网络已经被训练成即使在不熟悉的条件下（例如由随机丢弃单元引起的条件）也能产生准确的预测。Dropout 层内没有需要学习的权重，因为要丢弃的单元是随机决定的。在预测时，dropout 层不会丢弃任何单元，因此使用完整的网络进行预测。

### Dropout 类比

回到我们的类比，这有点像一个数学学生在练习往届试卷时，公式手册中随机缺少了一些关键公式。这样，他们通过理解核心原理来学习如何回答问题，而不是总是在手册的同一位置查找公式。当考试时，由于他们能够超越训练材料进行泛化，他们会发现回答从未见过的问题要容易得多。

Keras 中的`Dropout`层实现了此功能，其中`rate`参数指定从前一层丢弃的单元比例，如示例 2-15 所示。

#### 示例 2-15\. Keras 中的`Dropout`层

```
from tensorflow.keras import layers
layers.Dropout(rate = 0.25)
```

Dropout 层最常用于全连接层之后，因为全连接层由于权重数量较多，最容易出现过拟合，不过你也可以在卷积层之后使用它们。

> **提示**
>
> 批量归一化也被证明可以减少过拟合，因此许多现代深度学习架构根本不使用 dropout，完全依赖批量归一化进行正则化。与大多数深度学习原则一样，并没有适用于所有情况的黄金法则——唯一确定最佳方案的方法是测试不同的架构，并观察哪个在保留数据集上表现最好。

## 构建 CNN

你现在已经了解了三种新的 Keras 层类型：`Conv2D`、`BatchNormalization`和`Dropout`。让我们将这些部分组合成一个 CNN 模型，并看看它在 CIFAR-10 数据集上的表现。

### 运行本示例的代码

你可以在本书代码库中名为`notebooks/02_deeplearning/02_cnn/cnn.ipynb`的 Jupyter 笔记本中运行以下示例。

我们将测试的模型架构如示例 2-16 所示。

#### 示例 2-16\. 使用 Keras 构建 CNN 模型的代码

```python
from tensorflow.keras import layers, models

input_layer = layers.Input((32,32,3))

x = layers.Conv2D(filters = 32, kernel_size = 3
	, strides = 1, padding = 'same')(input_layer)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)

x = layers.Conv2D(filters = 32, kernel_size = 3, strides = 2, padding = 'same')(x)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)

x = layers.Conv2D(filters = 64, kernel_size = 3, strides = 1, padding = 'same')(x)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)

x = layers.Conv2D(filters = 64, kernel_size = 3, strides = 2, padding = 'same')(x)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)

x = layers.Flatten()(x)

x = layers.Dense(128)(x)
x = layers.BatchNormalization()(x)
x = layers.LeakyReLU()(x)
x = layers.Dropout(rate = 0.5)(x)

output_layer = layers.Dense(10, activation = 'softmax')(x)

model = models.Model(input_layer, output_layer)
```

我们使用了四个堆叠的`Conv2D`层，每个层后面都跟着一个`BatchNormalization`层和一个`LeakyReLU`层。在展平得到的张量后，我们将数据通过一个大小为 128 的`Dense`层，同样后面跟着一个`BatchNormalization`层和一个`LeakyReLU`层。紧接着是一个用于正则化的`Dropout`层，网络以一个大小为 10 的输出`Dense`层结束。

> **提示**
>
> 使用批量归一化层和激活层的顺序是一个偏好问题。通常批量归一化层放在激活层之前，但一些成功的架构使用相反的顺序。如果你确实选择在激活之前使用批量归一化，你可以用首字母缩写词*BAD*（批量归一化、激活，然后 dropout）来记住这个顺序！

模型摘要如表 2-3 所示。

**表 2-3\. 用于 CIFAR-10 的 CNN 模型摘要**

| 层（类型） | 输出形状 | 参数数量 |
| --- | --- | --- |
| `InputLayer` | `(None, 32, 32, 3)` | 0 |
| `Conv2D` | `(None, 32, 32, 32)` | 896 |
| `BatchNormalization` | `(None, 32, 32, 32)` | 128 |
| `LeakyReLU` | `(None, 32, 32, 32)` | 0 |
| `Conv2D` | `(None, 16, 16, 32)` | 9,248 |
| `BatchNormalization` | `(None, 16, 16, 32)` | 128 |
| `LeakyReLU` | `(None, 16, 16, 32)` | 0 |
| `Conv2D` | `(None, 16, 16, 64)` | 18,496 |
| `BatchNormalization` | `(None, 16, 16, 64)` | 256 |
| `LeakyReLU` | `(None, 16, 16, 64)` | 0 |
| `Conv2D` | `(None, 8, 8, 64)` | 36,928 |
| `BatchNormalization` | `(None, 8, 8, 64)` | 256 |
| `LeakyReLU` | `(None, 8, 8, 64)` | 0 |
| `Flatten` | `(None, 4096)` | 0 |
| `Dense` | `(None, 128)` | 524,416 |
| `BatchNormalization` | `(None, 128)` | 512 |
| `LeakyReLU` | `(None, 128)` | 0 |
| `Dropout` | `(None, 128)` | 0 |
| `Dense` | `(None, 10)` | 1290 |
| 总参数 | 592,554 | |
| 可训练参数 | 591,914 | |
| 不可训练参数 | 640 | |

> **提示**
>
> 在继续之前，确保你能够手动计算每一层的输出形状和参数数量。这是一个很好的练习，可以向自己证明你已经完全理解了每一层是如何构建的，以及它如何与前一层连接！不要忘记包含作为`Conv2D`和`Dense`层一部分的偏置权重。

### 训练和评估 CNN

我们以与之前完全相同的方式编译和训练模型，并调用`evaluate`方法来确定其在保留数据集上的准确率（图 2-16）。

![CNN 性能](img/gdl2_0216.png)

**图 2-16\. CNN 性能**

如你所见，这个模型现在达到了 71.5%的准确率，比之前的 49.0%有了很大提升！好得多！图 2-17 展示了一些来自我们新卷积模型的预测结果。

这种改进仅仅是通过改变模型架构，加入卷积层、批量归一化层和 dropout 层来实现的。请注意，尽管层数大大增加，我们新模型的参数数量实际上比之前的模型更少。这证明了在模型设计中进行实验的重要性，以及熟悉如何利用不同层类型的优势。在构建生成模型时，理解模型的内部工作原理变得更加重要，因为正是网络的中间层捕获了你最感兴趣的高级特征。

![CNN 预测](img/gdl2_0217.png)

**图 2-17\. CNN 预测**

## 总结

本章介绍了开始构建深度生成模型所需的核心深度学习概念。我们首先使用 Keras 构建了一个多层感知机（MLP），并训练该模型来预测 CIFAR-10 数据集中给定图像的类别。然后，我们通过引入卷积层、批量归一化层和 dropout 层来改进这个架构，创建了一个卷积神经网络（CNN）。

从本章中需要记住的一个非常重要的点是，深度神经网络在设计上是完全灵活的，在模型架构方面确实没有固定的规则。有指导原则和最佳实践，但你应该自由地尝试不同的层及其出现顺序。不要觉得只能使用你在本书或其他地方读到的架构！就像一个拿着一套积木的孩子，你的神经网络设计只受限于你自己的想象力。

在下一章中，我们将看到如何使用这些构建模块来设计一个可以生成图像的网络。

[¹]: Kaiming He et al., “Deep Residual Learning for Image Recognition,” December 10, 2015, [*https://arxiv.org/abs/1512.03385*](https://arxiv.org/abs/1512.03385).

[²]: Alex Krizhevsky, “Learning Multiple Layers of Features from Tiny Images,” April 8, 2009, [*https://www.cs.toronto.edu/~kriz/learning-features-2009-TR.pdf*](https://www.cs.toronto.edu/~kriz/learning-features-2009-TR.pdf).

[³]: Diederik Kingma and Jimmy Ba, “Adam: A Method for Stochastic Optimization,” December 22, 2014, [*https://arxiv.org/abs/1412.6980v8*](https://arxiv.org/abs/1412.6980v8).

[⁴]: Samuel L. Smith et al., “Don’t Decay the Learning Rate, Increase the Batch Size,” November 1, 2017, [*https://arxiv.org/abs/1711.00489*](https://arxiv.org/abs/1711.00489).

[⁵]: Vincent Dumoulin and Francesco Visin, “A Guide to Convolution Arithmetic for Deep Learning,” January 12, 2018, [*https://arxiv.org/abs/1603.07285*](https://arxiv.org/abs/1603.07285).

^(6) Sergey Ioffe and Christian Szegedy, “Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift,” February 11, 2015, [`https://arxiv.org/abs/1502.03167`](https://arxiv.org/abs/1502.03167).

^(7) Hinton et al., “Networks by Preventing Co-Adaptation of Feature Detectors,” July 3, 2012, [`https://arxiv.org/abs/1207.0580`](https://arxiv.org/abs/1207.0580).

^(8) Nitish Srivastava et al., “Dropout: A Simple Way to Prevent Neural Networks from Overfitting,” *Journal of Machine Learning Research* 15 (2014): 1929–1958, [`http://jmlr.org/papers/volume15/srivastava14a/srivastava14a.pdf`](http://jmlr.org/papers/volume15/srivastava14a/srivastava14a.pdf).

## 第二部分. 方法

在第二部分中，我们将深入探讨六大类生成模型，包括其背后的理论以及构建每种模型类型的实践示例。
