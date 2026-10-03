

# Keras Conv2D 和卷积层

> 原文：<https://pyimagesearch.com/2018/12/31/keras-conv2d-and-convolutional-layers/>

[![](img/3c3fa0d58fa3729b0b2aa70239efe48b.png)](https://pyimagesearch.com/wp-content/uploads/2018/12/keras_conv2d_header.jpg)

在今天的教程中，我们将讨论 Keras `Conv2D` 类，包括在训练自己的卷积神经网络(CNN)时需要调整的最重要的参数。接下来，我们将使用 Keras `Conv2D` 类实现一个简单的 CNN。然后我们将在 CALTECH-101 数据集上训练和评估这个 CNN。

今天这篇文章的灵感来自于 PyImageSearch 的读者 Danny。

丹尼问道:

> 嗨，Adrian，我在理解 Keras 的 `Conv2D` 类的参数时遇到了一些问题。
> 
> 哪些是重要的？
> 
> 哪些应该保留默认值？
> 
> 我对深度学习有点陌生，所以在创建自己的 CNN 时，我对如何选择参数值有点困惑。

Danny 提出了一个很好的问题 Keras 的 `Conv2D` 类有很多参数。如果你是计算机视觉和深度学习领域的新手，那么这个数字可能会有点令人难以招架。

**在今天的教程中，我将讨论 Keras `Conv2D` 类的每一个参数，**解释每一个参数，并举例说明何时何地需要设置特定值，使您能够:

1. **快速确定*是否*需要对 Keras `Conv2D` 类使用特定参数**
2. ***为该特定参数确定适当值***
3. **有效训练**自己的卷积神经网络

总的来说，我的目标是帮助减少使用 Keras 的 `Conv2D` 类时的任何困惑、焦虑或挫折。阅读完本教程后，您将对 Keras `Conv2D` 参数有一个深入的了解。

**要了解更多关于 Keras `Conv2D` 类和卷积层的信息，*请继续阅读！***

## Keras Conv2D 和卷积层

***2020-06-03 更新:**此博文现已兼容 TensorFlow 2+!*

在本教程的第一部分，我们将讨论 Keras `Conv2D` 类的参数。

接下来，我们将利用 `Conv2D` 类来实现一个简单的卷积神经网络。

然后，我们将采用我们的 CNN 实现，然后在 CALTECH-101 数据集上训练它。

最后，我们将评估网络并检查其性能。

让我们开始吧！

### Keras Conv2D 类

Keras `Conv2D` 类构造函数具有以下签名:

```py
tensorflow.keras.layers.Conv2D(filters, kernel_size, strides=(1, 1),
  padding='valid', data_format=None, dilation_rate=(1, 1),
  activation=None, use_bias=True, kernel_initializer='glorot_uniform',
  bias_initializer='zeros', kernel_regularizer=None,
  bias_regularizer=None, activity_regularizer=None,
  kernel_constraint=None, bias_constraint=None)
```

看起来有点势不可挡，对吧？

你究竟应该如何正确地设置这些值呢？

不要担心——让我们分别检查这些参数，让你不仅清楚地了解*每个参数控制*什么，还清楚地了解*如何正确设置每个参数*。

#### 过滤

[![](img/563cab12e324bbf5226836361f37b63b.png)](https://pyimagesearch.com/wp-content/uploads/2018/12/keras_conv2d_num_filters.png)

**Figure 1:** The Keras `Conv2D` parameter, `filters` determines the number of kernels to [convolve](https://pyimagesearch.com/2016/07/25/convolutions-with-opencv-and-python/) with the input volume. Each of these operations produces a 2D activation map.

第一个必需的 `Conv2D` 参数是卷积层将学习的`filters`的编号。

网络架构中较早的*层(即，更接近实际输入图像)学习*较少的*卷积滤波器，而网络中较深的*层(即，更接近输出预测)将学习*较多的*滤波器。

中间的 `Conv2D` 层将比早期的 `Conv2D` 层学习更多的滤波器，但比更靠近输出的层学习更少的滤波器。让我们来看一个例子:

```py
model.add(Conv2D(32, (3, 3), padding="same", activation="relu"))
model.add(MaxPooling2D(pool_size=(2, 2)))
...
model.add(Conv2D(64, (3, 3), padding="same", activation="relu"))
model.add(MaxPooling2D(pool_size=(2, 2)))
...
model.add(Conv2D(128, (3, 3), padding="same", activation="relu"))
model.add(MaxPooling2D(pool_size=(2, 2)))
...
model.add(Activation("softmax"))
```

在第 1 行的**上，我们总共学习了`32`个过滤器。然后使用最大池来减少输出体积的空间维度。**

然后我们学习**线 4** 上的`64`滤波器。同样，最大池用于减少空间维度。

最终的 `Conv2D` 层学习`128`滤波器。

请注意，随着我们的输出空间音量*减少*，我们学习的滤波器数量*增加*——这是设计 CNN 架构的常见做法，我建议您也这样做。至于选择合适的`filters`数，我几乎总是推荐使用 2 的幂作为值。

您可能需要根据(1)数据集的复杂性和(2)神经网络的深度来调整确切的值，但我建议从早期的*【32，64，128】*范围内的过滤器开始，增加到更深层的*【256，512，1024】*。

同样，这些值的确切范围可能因人而异，但开始时要减少*个过滤器，只在必要时增加数量。*

#### 内核大小

[![](img/1225f08439001501931945051a2b148b.png)](https://pyimagesearch.com/wp-content/uploads/2018/12/keras_conv2d_filter_size.png)

**Figure 2:** The Keras deep learning `Conv2D` parameter, `filter_size`, determines the dimensions of the kernel. Common dimensions include *1×1*, *3×3*, *5×5*, and *7×7* which can be passed as `(1, 1)`, `(3, 3)`, `(5, 5)`, or `(7, 7)` tuples.

您需要向 Keras `Conv2D` 类提供的第二个必需参数是`kernel_size`，它是一个 2 元组，指定 2D 卷积窗口的宽度和高度。

**`kernel_size`也必须是一个*奇*整数。**

`kernel_size`的典型值包括:`(1, 1)`、`(3, 3)`、`(5, 5)`、`(7, 7)`。很少看到内核大小大于 *7×7* 的。

那么，你什么时候使用它们呢？

如果您的输入图像大于 *128×128* ，您可以选择使用内核大小> 3 来帮助(1)学习更大的空间过滤器和(2)帮助减少体积大小。

其他网络，如 VGGNet、*exclusive*在整个网络中使用`(3, 3)`过滤器。

更高级的架构，如 Inception、ResNet 和 SqueezeNet，设计整个*微架构*，它们是网络内部的【模块】*，学习不同尺度的本地特征(即 *1×1* 、 *3×3* 和 *5×5* )，然后*组合*输出。*

一个很好的例子可以在下面的 Inception 模块中看到:

[![](img/255f4a90fb515087c7a6633ef1e87a34.png)](https://pyimagesearch.com/wp-content/uploads/2018/12/keras_conv2d_inception_module.png)

**Figure 3:** The Inception/GoogLeNet CNN architecture uses “micro-architecture” modules inside the network that learn local features at different scales (`filter_size`) and then *combine* the outputs.

ResNet 架构中的残差模块使用 *1×1* 和 *3×3* 过滤器作为一种降维形式，这有助于保持网络中的参数数量较少(或在给定网络深度的情况下尽可能少):

[![](img/0705c8b12f48c32b29713fe586482e65.png)](https://pyimagesearch.com/wp-content/uploads/2018/12/keras_conv2d_resnet_module.png)

**Figure 4:** The ResNet “Residual module” uses 1×1 and 3×3 filters for dimensionality reduction. This helps keep the overall network smaller with fewer parameters.

**那么，你应该如何选择你的`filter_size`？**

首先，检查您的输入图像—它是否大于 *128×128* ？

如果是这样，考虑使用一个 *5×5* 或 *7×7* 内核来学习更大的特性，然后快速降低空间维度——然后开始使用 *3×3* 内核:

```py
model.add(Conv2D(32, (7, 7), activation="relu"))
...
model.add(Conv2D(32, (3, 3), activation="relu"))
```

如果你的图像小于 *128×128* ，你可能要考虑坚持使用严格的 *1×1* 和 *3×3* 滤镜。

如果您打算使用 ResNet 或类似 Inception 的模块，您将希望手工实现相关的模块和架构。涵盖如何实现这些模块超出了本教程的范围，但如果你有兴趣了解更多关于它们的知识(包括如何手工编码)，请参考我的书， [*用 Python*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/) 进行计算机视觉的深度学习。

#### 大步

`strides`参数是一个二元整数组，指定沿着输入体积的 *x* 和 *y* 轴的卷积的“步长”。

`strides`值默认为`(1, 1)`，这意味着:

1. 给定的卷积滤波器被应用于输入体积的当前位置
2. 滤波器向右移动 1 个像素，再次将滤波器应用于输入体积
3. 这个过程一直执行到我们到达体积的最右边界，在这里我们将滤波器向下移动一个像素，然后再从最左边开始

通常情况下，`strides`参数会保留默认的`(1, 1)`值；但是，您可能偶尔会将它增加到`(2, 2)`，以帮助减少输出音量的大小(因为滤波器的步长更大)。

通常情况下，您会看到以 *2×2* 的步幅取代最大池:

```py
model.add(Conv2D(128, (3, 3), strides=(1, 1), activation="relu"))
model.add(Conv2D(128, (3, 3), strides=(1, 1), activation="relu"))
model.add(Conv2D(128, (3, 3), strides=(2, 2), activation="relu"))
```

在这里，我们可以看到前两个 `Conv2D` 层的跨距为 1×1。最终的 `Conv2D` 层；但是，取代了最大池层，而是通过步长卷积减少了输出体积的空间维度。

2014 年，Springenber 等人发表了一篇题为 [*力求简单:全卷积网*](https://arxiv.org/abs/1412.6806) 的论文，该论文证明了在某些情况下，用步长卷积替换池层可以提高准确性。

受欢迎的 CNN ResNet 已经接受了这一发现——如果你曾经查看过 ResNet 实现(或自己实现)的源代码，你会看到 ResNet 基于步长卷积而不是最大池来减少剩余模块之间的空间维度。

#### 填料

![](img/b265d293219739b958cf169e22f03629.png)

**Figure 5:** A *3×3* kernel applied to an image with padding. The Keras `Conv2D` padding parameter accepts either `"valid"` (no padding) or `"same"` (padding + preserving spatial dimensions). This animation was contributed to StackOverflow ([source](https://stackoverflow.com/questions/52067833/how-to-plot-an-animated-matrix-in-matplotlib)).

Keras `Conv2D` 类的`padding`参数可以取两个值之一:`valid`或`same`。

使用`valid`参数，输入体积不是零填充的，空间尺寸允许通过卷积的自然应用来减少。

下面的例子自然会减少我们体积的空间维度:

```py
model.add(Conv2D(32, (3, 3), padding="valid"))
```

***注:**如果你需要帮助理解应用卷积时空间维度如何以及为什么会自然减少，请参见本教程的[卷积基础知识](https://pyimagesearch.com/2016/07/25/convolutions-with-opencv-and-python/)。*

如果您希望保留体积的空间维度，以使输出体积大小与输入体积大小相匹配，那么您可能希望为`padding`提供一个值`same`:

```py
model.add(Conv2D(32, (3, 3), padding="same"))
```

虽然默认的 Keras `Conv2D` 值为`valid`，但我通常会将网络中大多数层的值设置为`same`，然后通过以下任一方式减小我的体积的空间维度:

1. 最大池化
2. 步进卷积

我建议您也使用类似的方法填充 Keras `Conv2D` 类。

#### 数据格式

[![](img/8efb2158e8400eaad1e305ed70374f62.png)](https://pyimagesearch.com/wp-content/uploads/2018/12/keras_conv2d_channel_ordering.png)

**Figure 6:** Keras, as a high-level framework, supports multiple deep learning backends. Thus, it includes support for both “channels last” and “channels first” channel ordering.

`Conv2D` 类中的数据格式值可以是`channels_last`或`channels_first`:

* Keras 的 TensorFlow 后端使用上次订购的渠道。
* Theano 后端使用通道优先排序。

出于两个原因，您通常不应该像 Keras 那样接触这个值:

1. 您很可能使用 TensorFlow 后端来访问 Keras
2. 如果没有，您可能已经更新了您的`~/.keras/keras.json`配置文件来设置您的后端和相关的通道排序

我的建议是永远不要在 `Conv2D` 类中显式设置`data_format`，除非你有非常好的理由这样做。

#### 膨胀率

[![](img/7563820c86ff38e8807b5ace3b904120.png)](https://pyimagesearch.com/wp-content/uploads/2018/12/keras_conv2d_dilation_rate.png)

**Figure 7:** The Keras deep learning `Conv2D` parameter, `dilation_rate`, accepts a 2-tuple of integers to control dilated convolution ([source](http://www.erogol.com/dilated-convolution/)).

`Conv2D` 类的`dilation_rate`参数是一个 2 元组整数，控制膨胀卷积的膨胀率。扩张卷积是一种基本卷积，仅应用于具有确定间隙的输入体积，如上面的图 7 所示。

在以下情况下，可以使用扩张卷积:

1. 您正在处理更高分辨率的图像，但精细的细节仍然很重要
2. 您正在构建一个参数更少的网络

#### 激活

