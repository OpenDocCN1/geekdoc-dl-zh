
```python
validation_transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize(
        [0.485, 0.456, 0.406],
        [0.229, 0.224, 0.225])
])

validation_data = datasets.CIFAR10(
    root='data',
    train=False,
    download=True,
    transform=validation_transform)

validation_loader = DataLoader(
    dataset=validation_data,
    batch_size=100,
    shuffle=True)
```

4. 使用`Sequential`类定义我们的CNN。它具有以下特性：

- 三个块，每个块包含两个卷积层（3×3滤波器）和一个最大池化层。
- 每个卷积层后都有批归一化。
- 前两个块的卷积应用了`padding=1`，因此它们不会减小特征图的大小。
- **高斯误差线性单元（GELU）**激活函数。
- 最后一个池化层之后的特征图被展平为大小为512的张量，并作为具有10个输出（每个类别一个）的线性（全连接）层的输入。最终的激活函数是softmax。

让我们看看定义：

```python
from torch.nn import Sequential, Conv2d, BatchNorm2d, GELU, \
    MaxPool2d, Dropout2d, Linear, Flatten

model = Sequential(
    Conv2d(in_channels=3, out_channels=32,
           kernel_size=3, padding=1),
    BatchNorm2d(32),
    GELU(),
    Conv2d(in_channels=32, out_channels=32,
           kernel_size=3, padding=1),
    BatchNorm2d(32),
    GELU(),
    MaxPool2d(kernel_size=2, stride=2),
    Dropout2d(0.2),

    Conv2d(in_channels=32, out_channels=64,
           kernel_size=3, padding=1),
    BatchNorm2d(64),
    GELU(),
    Conv2d(in_channels=64, out_channels=64,
           kernel_size=3, padding=1),
    BatchNorm2d(64),
    GELU(),
    MaxPool2d(kernel_size=2, stride=2),
    Dropout2d(p=0.3),

    Conv2d(in_channels=64, out_channels=128,
           kernel_size=3),
    BatchNorm2d(128),
    GELU(),
    Conv2d(in_channels=128, out_channels=128,
           kernel_size=3),
    BatchNorm2d(128),
    GELU(),
    MaxPool2d(kernel_size=2, stride=2),
    Dropout2d(p=0.5),
    Flatten(),

    Linear(512, 10),
)
```

5. 运行训练和验证。我们将使用在*第3章* MNIST PyTorch示例中实现的相同`train_model`和`test_model`函数。因此，我们不会在这里实现它们，但完整的源代码可在本章的GitHub仓库中找到（包括一个Jupyter Notebook）。我们可以预期以下结果：1个epoch后准确率为51%，5个epoch后准确率为70%，75个epoch后准确率约为82%。

我们的PyTorch示例到此结束。

#### 使用Keras对图像进行分类

我们的第二个示例是相同的任务，但这次使用Keras实现：

1. 首先下载数据集。我们还将数值标签转换为one-hot编码的张量：

```python
import tensorflow as tf

(X_train, Y_train), (X_validation, Y_validation) = \
    tf.keras.datasets.cifar10.load_data()
Y_train = tf.keras.utils.to_categorical(Y_train, 10)
Y_validation = \
    tf.keras.utils.to_categorical(Y_validation, 10)
```

2. 创建`ImageDataGenerator`的实例，它对训练集图像的每个通道应用z-normalization。它还在训练期间提供数据增强（随机水平和垂直翻转）。另外，请注意，为了获得最佳性能，我们将训练集的均值和标准差应用于测试集：

```python
from tensorflow.keras.preprocessing.image import \
    ImageDataGenerator

data_generator = ImageDataGenerator(
    featurewise_center=True,
    featurewise_std_normalization=True,
    horizontal_flip=True,
    vertical_flip=True)

# Apply z-normalization on the training set
data_generator.fit(X_train)

# Standardize the validation set
X_validation = \
    data_generator.standardize(
    X_validation.astype('float32'))
```

3. 然后，我们可以使用`Sequential`类定义我们的CNN。我们将使用在*使用PyTorch对图像进行分类*部分定义的相同架构。以下是该模型的Keras定义：

```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, Dense, MaxPooling2D, \
    Dropout, BatchNormalization, Activation, Flatten

model = Sequential(layers=[
    Conv2D(32, (3, 3),
           padding='same',
           input_shape=X_train.shape[1:]),
    BatchNormalization(),
    Activation('gelu'),
    Conv2D(32, (3, 3), padding='same'),
    BatchNormalization(),
    Activation('gelu'),
    MaxPooling2D(pool_size=(2, 2)),
    Dropout(0.2),
    Conv2D(64, (3, 3), padding='same'),
    BatchNormalization(),
    Activation('gelu'),
    Conv2D(64, (3, 3), padding='same'),
    BatchNormalization(),
    Activation('gelu'),
    MaxPooling2D(pool_size=(2, 2)),
    Dropout(0.3),
    Conv2D(128, (3, 3)),
    BatchNormalization(),
    Activation('gelu'),
    Conv2D(128, (3, 3)),
    BatchNormalization(),
    Activation('gelu'),
    MaxPooling2D(pool_size=(2, 2)),
    Dropout(0.5),
    Flatten(),
    Dense(10, activation='softmax')
])
```

4. 定义训练参数（为了清晰起见，我们还将打印模型摘要）：

```python
model.compile(loss='categorical_crossentropy',
              optimizer='adam', metrics=['accuracy'])
print(model.summary())
```

5. 运行训练50个epoch：

```python
batch_size = 50

model.fit(
    x=data_generator.flow(x=X_train,
                          y=Y_train,
                          batch_size=batch_size),
    steps_per_epoch=len(X_train) // batch_size,
    epochs=100,
    verbose=1,
    validation_data=(X_validation, Y_validation),
    workers=4)
```

根据epoch的数量，该模型将产生以下结果：1个epoch后准确率为50%，5个epoch后准确率为72%，45个epoch后准确率约为85%。我们的Keras示例比PyTorch中的示例准确率略高，尽管它们应该是相同的。也许我们在某个地方有个bug。我们可能永远无法知道，但我们可以吸取一个教训：机器学习模型不容易调试，因为它们可能以性能略微下降而不是直接报错的方式失败。找到这种性能损失的确切原因可能很困难。

既然我们已经两次实现了第一个完整的CNN，我们将关注一些更高级的卷积类型。

## 高级卷积类型

到目前为止，我们已经讨论了“经典”的卷积操作。在本节中，我们将介绍几种新的变体及其特性。

### 一维、二维和三维卷积

在本章中，我们使用了**二维卷积**，因为使用二维图像的计算机视觉是最常见的CNN应用。但我们也可以有一维和三维卷积，其中单元分别排列在一维或三维空间中。在所有情况下，滤波器其维度与输入相同，并且权重在输入上共享。例如，我们会对时间序列数据使用一维卷积，因为这些值是沿着单一时间轴排列的。在下图中，左侧展示了一维卷积的示例：

![](img/5f071b2e626bf363c4b0bd4a6b06a2f5_130_0.png)

具有相同虚线的权重共享相同的值。一维卷积的输出也是一维的。如果输入是三维的，例如三维MRI，我们可以使用三维卷积，它也会产生三维输出。这样，我们就能保持输入数据的空间排列。我们可以在上图右侧看到三维卷积的示例。输入的维度为H/W/L，滤波器在所有维度上具有单一尺寸F。输出也是三维的。

### 1×1卷积

1×1（逐点）卷积是卷积的一种特殊情况，其中卷积滤波器的每个维度大小均为1（在二维卷积中为1×1，在三维卷积中为1×1×1）。起初，这似乎没有意义——1×1滤波器不会增加输出单元的感受野大小。这种卷积的结果将是逐点缩放。但它在另一方面可能很有用——我们可以用它来改变输入和输出体之间的深度。为了理解这一点，让我们回顾一下，通常我们有一个深度为$C_{in}$个切片的输入体，以及$C_{out}$个滤波器用于生成$C_{out}$个输出切片。每个输出切片是通过在所有输入切片上应用一个独特的滤波器生成的。如果我们使用1×1滤波器且$C_{in} \neq C_{out}$，我们将得到大小相同但体积深度不同的输出切片。同时，我们不会改变输入和输出之间的感受野大小。最常见的用例是减少输出体，即$C_{in} > C_{out}$（降维），俗称“**瓶颈**”层。

### 深度可分离卷积

在跨通道卷积中，一个输出切片使用单个滤波器接收来自所有输入切片的输入。该滤波器试图在三维空间中学习特征，其中两个维度是空间的（切片的高度和宽度），第三个是通道。因此，该滤波器同时映射空间和跨通道相关性。

**深度可分离卷积**（DSCs，*Xception: Deep Learning with Depthwise Separable Convolutions*，https://arxiv.org/abs/1610.02357）可以完全解耦跨通道和空间相关性。DSC结合了两种操作：深度卷积和1×1卷积。在深度卷积中，单个输入切片产生单个输出切片，因此它只映射空间（而非跨通道）相关性。而1×1卷积则相反。下图表示了DSC：

![](img/5f071b2e626bf363c4b0bd4a6b06a2f5_131_0.png)

DSC通常在第一个（深度）操作后不实现非线性。

> **注意**

让我们比较标准卷积和深度可分离卷积。假设我们有32个输入和输出通道，以及一个大小为3×3的滤波器。在标准卷积中，一个输出切片是通过对32个输入切片中的每一个应用一个滤波器得到的结果，总共有32 * 3 * 3 = 288个权重（不包括偏置）。在可比的深度卷积中，滤波器只有3 * 3 = 9个权重，而1×1卷积的滤波器有32 * 1 * 1 = 32个权重。总权重数为32 + 9 = 41。因此，与标准卷积相比，深度可分离卷积更快且更节省内存。

### 空洞卷积

常规卷积在*n×n*的感受野上应用一个*n×n*滤波器。在空洞卷积中，我们在大小为(*n* * *l* - 1) × (*n* * *l* - 1)的感受野上稀疏地应用相同的滤波器，其中*l*是**空洞率**。我们仍然将每个滤波器权重乘以一个输入切片单元格，但这些单元格彼此之间的距离为*l*。常规卷积是空洞率*l* = 1的空洞卷积的特例。这最好用下图来说明：

![](img/5f071b2e626bf363c4b0bd4a6b06a2f5_132_0.png)

图4.14 – 空洞率为l=2的空洞卷积。这里显示了操作的前两个步骤。底层是输入，顶层是输出。来源：https://github.com/vdumoulin/conv_arithmetic

空洞卷积可以在不损失分辨率或覆盖范围的情况下，指数级地增加感受野的大小。我们也可以通过步幅卷积或池化来增加感受野，但代价是分辨率和/或覆盖范围。为了理解这一点，让我们想象一下我们有一个步幅$s > 1$的步幅卷积。在这种情况下，输出切片比输入小$s$倍（分辨率损失）。如果我们进一步增加$s > F$（$F$是池化或卷积核的大小），我们会损失覆盖范围，因为输入切片的某些区域将完全不参与输出。此外，空洞卷积不会增加计算和内存成本，因为滤波器使用的权重数量与常规卷积相同。

### 转置卷积

在我们迄今为止讨论的卷积操作中，输出维度等于或小于输入维度。相比之下，转置卷积（最初由Matthew D. Zeiler、Dilip Krishnan、Graham W. Taylor和Rob Fergus在*Deconvolutional Networks*中提出：https://www.matthewzeiler.com/mattzeiler/deconvolutionalnetworks.pdf）允许我们对输入数据进行上采样（其输出大于输入）。此操作也称为**反卷积**、**分数步幅卷积**或**亚像素卷积**。这些名称有时会引起混淆。为了澄清，请注意转置卷积实际上是一个常规卷积，其输入切片或卷积滤波器经过了轻微修改。

对于更长的解释，我们将从单个输入和输出切片上的一维常规卷积开始：

![](img/5f071b2e626bf363c4b0bd4a6b06a2f5_133_0.png)

它使用一个*大小* = 4、*步幅* = 2和*填充* = 2（在上图中用灰色表示）的滤波器。输入是一个大小为6的向量，输出是一个大小为4的向量。滤波器，一个向量，**f** = [1,2,3,4]，始终相同，但为了表示我们应用它的每个位置，用不同的颜色标记。相应的输出单元格用相同的颜色标记。箭头显示哪些输入单元格对一个输出单元格有贡献。

> **注意**

本节讨论的示例受论文*Is the deconvolution layer the same as a convolutional layer?*（https://arxiv.org/abs/1609.07009）的启发。

接下来，我们将讨论相同的示例（一维，单个输入和输出切片，以及一个*大小* = 4、*填充* = 2和*步幅* = 2的滤波器），但针对转置卷积。下图显示了我们可以实现它的两种方式：

![](img/5f071b2e626bf363c4b0bd4a6b06a2f5_133_1.png)

让我们详细讨论它们：

- 在第一种情况下，我们有一个*步幅* = 2的常规卷积，滤波器表示为一个转置行矩阵（等同于列矩阵），大小为4：**f**ᵀ = [1, 2, 3, 4]ᵀ（如上图左侧所示）。请注意，步幅应用于输出层，这与常规卷积中我们在输入上步幅相反。通过将步幅设置为大于1，我们可以增加输出大小（相对于输入）。这里，输入切片的大小为*I*，滤波器的大小为*F*，步幅为*S*，输入填充为*P*。因此，转置卷积的输出切片大小*O*由以下公式给出：*O* = *S*(*I* - 1) + *F* - 2*P*。在这种情况下，大小为4的输入产生大小为2 * (4 - 1) + 4 - 2 * 2 = 6的输出。我们还裁剪了输出向量开头和结尾的两个单元格，因为它们只从单个输入单元格收集输入。
