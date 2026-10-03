
在方程`41`中，`x`表示输入向量，`w`表示层。共有`L`层。输入图像通常是一张图像，表示为`$x^1$`，是一个3阶张量。输入图像`$x^1$`经过第一个处理层，表示为`$w^1$`。第一个处理层的输出是`$x^2$`，它作为第二个处理层`$w^2$`的输入。这个过程持续进行，直到解析完CNN的所有层并到达最后一层。最后，在CNN中添加一个额外的层来反向传播误差，以便有效地学习参数。一个概率函数，在大多数情况下是softmax激活函数，用于处理分类问题。为了使`$x^L$`成为概率质量函数，第（L-1）层的处理可以通过一个合适的softmax变换来定义。最后一层通常是损失层，用于计算损失梯度。如果定义了目标，那么`$w^L$`层的输出与目标`t`之间的误差差可以通过一个定义为（类似于传统反向传播）的误差函数计算为`z`：

`$z = \frac{1}{2} \|t - x^L\|^2$` (42)

这种损失函数通常用于回归问题，而在分类问题中，使用交叉熵。在分类问题中，目标`t`被转换为一个`C`维向量。这种转换使得`C`和`t`都成为概率密度函数；因此，交叉熵损失可以衡量它们之间的距离。因此，可以最小化交叉熵。最好的例子是softmax层。

一旦CNN模型的所有参数都学习完毕，那么该模型就准备好进行预测了。在预测过程中，模型只进行前向传播。以图像分类问题为例，输入`$x^1$`被允许通过第一层`$w^1$`以获得`$x^2$`。反过来，`$x^2$`通过第二层`$w^2$`，这个过程持续进行直到最后一层`$w^L$`。最后一层估计`$x^1$`属于`C`个类别中某一类的概率。CNN的预测给出为

`$\arg \max x_i^L$`

此时一个关键的观察是，预测不需要损失层。相反，它仅在训练过程中学习CNN参数时使用。

现在问题出现了，CNN如何执行学习。与其他学习神经网络模型类似，CNN模型的参数被优化以最小化方程`42`中定义的损失`z`。

### 3.6. CNN训练：优化

考虑`$x^1$`作为CNN模型的输入。读者应该理解，训练过程涉及模型在两个方向上运行：前向和后向传播。在前向传播中，网络直到损失层的输出产生`$x^L$`，以使用当前的CNN参数实现预测。现在，这些预测必须与输入`$x^1$`对应的目标`t`进行比较。损失层给出一个输出`z`，这是一个监督信号。这个信号让用户了解模型的参数应如何更新。参数更新使用随机梯度下降（SGD）方法执行。参数使用SGD方法更新如下：

`$w^i \leftarrow w^i - \eta \frac{\partial z}{\partial w^i}$`

其中`$\leftarrow$`符号隐式表示参数`$w^i$`（第`i`层的参数）从时间`t`更新到`t + 1`。带有时间索引的方程表示为：

### 3.7. ALEXNET

`$(w^i)^{t+1} \leftarrow (w^i)^t - \eta \frac{\partial z}{\partial (w^i)^t}$`

偏导数项`$\frac{\partial z}{\partial (w^i)^t}$`衡量了目标值`$z$`相对于`$w^i$`在不同维度上变化的增长率。在数学优化中，这个导数向量被称为*梯度*。如果`$w^i$`在一个小的空间区域内沿着梯度确定的方向移动，那么目标值`$z$`将会增加。因此，为了最小化这个损失，`$w^i$`应该沿着梯度的反方向进行更新。这种更新规则被称为梯度下降规则。

如果`$w^i$`在负梯度方向上移动得太远，损失函数可能会增加。因此，在每次更新时，参数只能沿着负梯度方向改变一小部分。这个小部分由控制参数`$\eta$`决定，即学习率。通常，`$\eta > 0$`，并且通常设置为一个较小的数值，例如`0.001`。参数需要在所有训练样本上进行更新，这被称为一个`epoch`。在一个`epoch`中，可以发现训练集上的平均损失会减少，直到学习系统对训练数据过拟合。梯度下降更新规则可以应用于多个`epoch`，最终终止以获得CNN参数。终止标准可以是验证集上的平均损失开始增加。

随机梯度下降方法是指使用从一小部分训练样本估计的梯度来更新参数。可以计算所有训练样本的梯度，然后更新参数。但这种批处理涉及大量计算，在实际问题中实现时会变得复杂。因此，将训练样本分组为小批次来克服这个问题，并相应地更新参数。在使用这种小批次时，还需要指定批次大小给CNN。因此，它演变成一个四阶张量，例如`H x W x D x sb`，其中`H`是行数，`W`代表列数，`D`代表通道数，`sb`代表小批次的大小。例如，对于一个大小为`64`的小批次，CNN的输入表示为`H x W x 3 x 64`。学习CNN参数的最佳典型方法是随机梯度下降（SGD）（使用小批次策略），这适用于此后发展出的所有CNN模型。

现在的重点是如何计算梯度。使用SGD的参数更新规则`$w^i \leftarrow w^i - \eta \frac{\partial z}{\partial w^i}$`，很明显，最后一层的偏导数项可以直接计算，因为`$x^L$`通过参数`$w^L$`与`$z$`相连。因此，显然可以毫无困难地计算`$\frac{\partial z}{\partial w^L}$`和`$\frac{\partial z}{\partial x^L}$`。可以观察到，在每一层中，计算两组梯度：关于层参数`$w^i$`的偏导数和关于层输入`$x^i$`的偏导数。项`$\frac{\partial z}{\partial w^i}$`用于更新当前第`i`层的参数。项`$\frac{\partial z}{\partial x^i}$`用于向后更新，即在第`(i-1)`层。这种逐层反向更新过程使得学习CNN变得简单得多。可以观察到，在反向传播中更新第`i`层时，第`(i+1)`层的过程已经完成，即偏导数项已经计算并存储在内存中。使用链式法则，第`i`层的偏导数项计算如下：

`$$\frac{\partial z}{\partial (vec(w^i)^T)} = \frac{\partial z}{\partial (vec(w^{i+1})^T)} \frac{\partial vec(x^{i+1})}{\partial (vec(w^i)^T)}$$` (45)

`$$\frac{\partial z}{\partial (vec(x^i)^T)} = \frac{\partial z}{\partial (vec(x^{i+1})^T)} \frac{\partial vec(x^{i+1})}{\partial (vec(x^i)^T)}$$` (46)

使用这些方程，研究了CNN模型的反向传播，并相应地更新参数。

CNN的主要技术是局部感受野、权重共享、按时间或空间进行子采样，以提取特征并减少训练参数的大小。CNN算法的好处在于，为了防止显式提取特征并从训练数据中隐式学习，特征映射表面上相同的神经元权重允许网络并行学习。

AlexNet是在机器学习领域，更具体地说是在将深度学习应用于机器视觉方面产生巨大影响的卷积神经网络。AlexNet被认为是挑战了CNN的架构。AlexNet在2012年ImageNet LSVRC-2012竞赛中以巨大优势获胜（错误率15.3%对比26.2%（第二名））。尽管该网络的架构与Yann LeCun等人的LeNet非常相似，但更深，每层有更多的滤波器，并且堆叠了卷积层。AlexNet包含`11 × 11`、`5 × 5`、`3 × 3`卷积、最大池化、dropout、数据增强、ReLU激活、带动量的SGD。每个卷积层和全连接层之后都跟有一个ReLU激活。AlexNet在两个Nvidia Geforce GTX 580 GPU上同时训练了六天，这是一个双流水线架构。

几年前，使用的是由数万张图像组成的小型数据集，如CIFAR和NORB。这些数据集足以让机器学习模型学习基本的识别任务。然而，现实生活从来都不简单，其变量远比这些小型数据集所能捕捉的要多。因此，最近可用的大型数据集（如ImageNet，包含数十万到数百万张带标签的图像）推动了对极其强大的深度学习模型的需求。

卷积神经网络（CNN）一直是物体识别的首选模型——它们是强大、易于控制且更容易学习的模型。当应用于数百万张照片时，它们不会在任何令人不安的程度上遇到过拟合问题。其效率与相同大小的标准前馈神经网络几乎相同。唯一的限制是高分辨率图像的应用，这使得AlexNet难以应用。

#### 3.7.1. 架构

如图`26`所示的AlexNet架构由八个加权层组成，其中五个是卷积层，三个是全连接层。在每个卷积层和全连接层之后，都添加了一个ReLU激活。最后一个全连接层的输出被送入一个`1000`路的softmax，该softmax能够生成`1000`个类标签的概率分布。在第一个和第二个全连接层之前应用了dropout。网络的目标是最大化多项式逻辑回归。第三卷积层的内核与第二层中的所有内核映射相连。类似地，全连接层中的神经元与前一层中的所有神经元相连。

一个惊人的事实是，AlexNet有`6230`万个参数，一次前向传播需要`11`亿次计算单元。卷积层占所有参数的`6%`，但消耗了`95%`的计算量。

为了提高性能，AlexNet的创建者提出了以下方案：

- 1. 将卷积层复制到不同的GPU；将全连接层分配到不同的GPU。
- 2. 对于每个GPU（数据并行），将一批训练数据输入到卷积层。
- 3. 将卷积层的结果输入到按批次分布的全连接层（模型并行）。当每个GPU完成最后一步时，逐批反向传播梯度并同步层权重。

![](img/8bbd352d7da32703f462cdff14f0ccb1_113_0.png)

来源：Krizhevsky, Alex, Ilya Sutskever, and Geoffrey E. Hinton. "ImageNet classification with deep convolutional neural networks." Advances in neural information processing systems 25 (2012): 1097-1105.

图 26. AlexNet架构。

这利用了诸如“卷积层参数少但计算量大，全连接层则相反”等特性。

#### 3.7.2. 训练

该网络在两块GTX 580 GPU上训练了六天，共`90`个周期。AlexNet使用的学习率为`0.01`，动量为`0.9`，权重衰减为`0.0005`。在训练过程中，观察到学习率降低了三次。AlexNet拥有`6230`万个参数，这导致了严重的过拟合问题。为消除过拟合，采用了以下方法：

- *数据增强*：AlexNet的开发者使用了保留标记的变换，使数据更加多样化。他们创建了图像平移和水平翻转，使训练集增加了`2048`倍。他们还对RGB像素值进行了主成分分析（PCA），以调整RGB通道强度，这使top-1错误率降低了超过`1%`。

- *Dropout*：该方法以固定概率（例如`50%`）“关闭”神经元。这意味着每次迭代使用模型的不同参数集，使每个神经元能够学习到更鲁棒的特征，这些特征可以随机与其他神经元配合使用。然而，Dropout也增加了模型收敛所需的训练时间。

#### 3.7.3. AlexNet – 一个实际示例

AlexNet是CNN时代的先驱，为更多研究领域打开了大门。本节将展示使用Keras实现的AlexNet。AlexNet网络使用Keras库定义。网络的参数将根据3.7.1和3.7.2节提供的网络描述来设置。在AlexNet的定义中，有五个卷积层，其卷积核大小分别为`11 x 11`、`5 x 5`、`3 x 3`、`3 x 3`，三个全连接层，除输出层外所有层均使用ReLU作为激活函数。

对于AlexNet，让我们使用流行的深度学习API – Keras。Keras是一个用Python编写的深度学习API，运行在TensorFlow机器学习平台之上。它的开发重点在于支持快速实验。能够尽快从想法到结果是做好研究的关键。我们需要导入Python库（API）– Keras以及后续的函数，如`Dense`、`Activation`、`Dropout`和`Flatten`等，如下所示：

```python
import keras
from keras.models import Sequential
from keras.layers import Dense, Activation, Dropout, Flatten, Conv2D, MaxPooling2D
from keras.layers.normalization import BatchNormalization
import numpy as np
np.random.seed(1000)
#Instantiate an empty model
model = Sequential()
```

# 顺序模型适用于一个简单的层堆栈，其中每个层只有一个输入和一个输出。这里我们使用`.add()`方法逐层创建顺序模型。

```python
# 1st Convolutional Layer
model.add(Conv2D(filters=96, input_shape=(224,224,3), kernel_size=(11,11), strides=(4,4), padding='valid'))
model.add(Activation('relu'))
# Max Pooling
model.add(MaxPooling2D(pool_size=(2,2), strides=(2,2), padding='valid'))
```

## 卷积神经网络

105

```python
# 2nd Convolutional Layer
model.add(Conv2D(filters=256, kernel_size=(11,11), strides=(1,1), padding='valid'))
model.add(Activation('relu'))
# Max Pooling
model.add(MaxPooling2D(pool_size=(2,2), strides=(2,2), padding='valid'))
```

```python
# 3rd Convolutional Layer
model.add(Conv2D(filters=384, kernel_size=(3,3), strides=(1,1), padding='valid'))
model.add(Activation('relu'))
```

```python
# 4th Convolutional Layer
model.add(Conv2D(filters=384, kernel_size=(3,3), strides=(1,1), padding='valid'))
model.add(Activation('relu'))
```

```python
# 5th Convolutional Layer
model.add(Conv2D(filters=256, kernel_size=(3,3), strides=(1,1), padding='valid'))
model.add(Activation('relu'))
# Max Pooling
model.add(MaxPooling2D(pool_size=(2,2), strides=(2,2), padding='valid'))
```

# 上面的代码段展示了用户如何逐层创建模型。下面使用`Flatten`方法来展平输入。这不会影响批处理大小。完成此操作后，我们可以将其传递给全连接层。

```python
# Passing it to a Fully Connected layer
model.add(Flatten())
```

# 下面实现了`Dense`类。`Dense`类的语法是

# `activation(dot(input, kernel) + bias)`。

# 这里，`input`是我们上面定义的`input_shape`。`activation`是作为`activation`参数传递的逐元素激活函数。在其他参数中，`kernel`指的是由层创建的权重矩阵，`bias`指的是由层创建的偏置向量。

```python
# 1st Fully Connected Layer
model.add(Dense(4096, input_shape=(224*224*3,)))
model.add(Activation('relu'))
# Add Dropout to prevent overfitting
model.add(Dropout(0.4))

# 2nd Fully Connected Layer
model.add(Dense(4096))
model.add(Activation('relu'))
# Add Dropout
model.add(Dropout(0.4))

# 3rd Fully Connected Layer
model.add(Dense(1000))
model.add(Activation('relu'))
# Add Dropout
model.add(Dropout(0.4))

# Output Layer
model.add(Dense(17))
model.add(Activation('softmax'))
```

# 模型构建完成后，我们可以使用`summary`方法打印已构建网络的字符串摘要。`summary`方法的语法（参数）是 - `Model.summary(line_length=None, positions=None, print_fn=None)`。请注意，如果在模型构建之前调用`summary`函数，它会抛出错误。我们可以使用的其他模型相关方法有 - `model.save()`、`model.evaluate()`和`model.fitgenerator()`

```python
model.summary()
```

```python
#Once the above model is created, the user can now configure the model with losses and metrics #with model.compile(), train the model with model.fit(), and use the model to do prediction #with model. predict().
```
