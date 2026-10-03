
然后我们创建`PCA`对象并将鸢尾花数据拟合到它❷。有两个特征，因此这种情况下成分的数量也是两个。`PCA` Python类模仿了`sklearn`的标准方法：它定义模型，然后将数据拟合到模型。完成后，主成分存储在`pca`中，并可通过成员变量`components_`访问。我们将`v`设置为一个向量，表示每个主成分方向所解释的数据方差的比例。由于有两个成分，这个向量也有两个成分。

成分总是按降序排列，因此第一个成分是描述大部分方差的方向，第二个成分是次重要的，依此类推。在这种情况下，第一个成分描述了大约84%的方差，第二个成分描述了剩余的16%。在生成新的增强样本时，我们将使用这种排序。这里我们使用这个比例来缩放图中箭头的长度，以显示主成分方向和相对重要性。

一旦你知道了主成分，你就可以使用`PCA`通过旋转数据使其与主成分对齐来创建派生变量。`PCA`类的`transform`方法通过将输入（在我们的例子中是原始数据）映射到一个新的表示来实现这一点，在这个新表示中，方差与主成分对齐。这个映射是精确的，你可以通过使用`inverse_transform`方法来逆转它。

仅仅这样做并不能为我们生成新样本。如果我们取原始数据`x`，将其转换为新表示，然后逆转换，我们最终会回到起点，得到`x`。但是，如果我们转换`x`，然后在调用逆转换之前修改一些主成分，我们就会返回一组基于`x`的新样本。这正是我们进行数据增强所需要的。接下来，我们将看到要修改哪些成分以及如何修改。

`pca`类按重要性对成分进行排序。我们希望保持最重要的成分不变，这样逆转换产生的数据看起来与原始数据非常相似。我们不想过多地改变值，否则新样本将不再是我们声称它们所代表的类别的合理实例。我们将任意设定，我们希望保留那些累计代表数据中90%到95%方差的成分。我们完全不会修改这些成分。

我们通过添加正态分布的噪声来修改剩余的成分，这种噪声遵循钟形曲线，因此大多数时候值接近中间值（我们将其设置为0，意味着不对成分进行更改），并且越来越罕见地出现较大的值。我们将噪声添加到现有成分中，并调用逆转换来生成与原始样本相似但不完全相同的新样本。

让我们用代码来理解上一段。清单2-6展示了我们生成增强数据的方法。

```python
import numpy as np
from sklearn import decomposition

def generateData(pca, x, start):
    original = pca.components_.copy()
    ncomp = pca.components_.shape[0]
    a = pca.transform(x)
    for i in range(start, ncomp):
        pca.components_[i,:] += np.random.normal(scale=0.1, size=ncomp)
    b = pca.inverse_transform(a)
    pca.components_ = original.copy()
    return b

def main():
    x = np.load("../data/iris/iris_features.npy")
    y = np.load("../data/iris/iris_labels.npy")

    N = 120
    x_train = x[:N]
    y_train = y[:N]
    x_test = x[N:]
    y_test = y[N:]

    pca = decomposition.PCA(n_components=4)
    pca.fit(x)
    print(pca.explained_variance_ratio_)
    start = 2
    nsets = 10
    nsamp = x_train.shape[0]
    newx = np.zeros((nsets*nsamp, x_train.shape[1]))
    newy = np.zeros(nsets*nsamp, dtype="uint8")

    for i in range(nsets):
        if (i == 0):
            newx[0:nsamp,:] = x_train
            newy[0:nsamp] = y_train
        else:
            newx[(i*nsamp):(i*nsamp+nsamp),:] = \
                generateData(pca, x_train, start)
            newy[(i*nsamp):(i*nsamp+nsamp)] = y_train

    idx = np.argsort(np.random.random(nsets*nsamp))
    newx = newx[idx]
    newy = newy[idx]
    np.save("../data/iris/iris_train_features_augmented.npy", newx)
    np.save("../data/iris/iris_train_labels_augmented.npy", newy)
    np.save("../data/iris/iris_test_features_augmented.npy", x_test)
    np.save("../data/iris/iris_test_labels_augmented.npy", y_test)

main()
```

清单2-6：使用`PCA`增强鸢尾花数据

`main`函数加载现有的鸢尾花数据`x`和相应的标签`y`，然后调用`PCA`，这次使用数据集的所有四个特征。

这给出了四个主成分，告诉我们每个成分解释了多少方差：

`0.92461621 0.05301557 0.01718514 0.00518309`

前两个主成分描述了超过97%的方差。因此，我们将保留前两个成分（索引0和1）不变，并在想要生成新样本时从索引2开始。

我们声明要定义的集合数量③。这里，一个集合意味着一组新的样本。由于样本基于为训练保留的原始数据（`x_train`，有120个样本），每个新集合也将包含120个样本。事实上，它们的顺序将与原始样本相同，因此每个新样本对应的类别标签与`y_train`中的类别标签顺序相同。

我们也不想丢失原始数据，因此`nsets = 10`将原始数据和基于该原始数据的九组新样本——总共1,200个样本——放入新数据集中。我们获取`x_train`中的样本数量120，并定义数组来保存我们的新特征（`newx`）和相关标签（`newy`）。

接下来，我们循环生成新样本，每次生成一组120个④。第一次遍历只是将原始数据复制到输出数组中。其余遍历类似，适当地更新输出数组的源和目标索引，但我们不是赋值`x`，而是赋值`generateData`的输出。当循环完成时，我们打乱整个数据集的顺序并将其写入磁盘⑤。

所有的魔法都在`generateData`中①。我们传入`PCA`对象（`pca`）、原始数据（`x_train`）和起始主成分索引（`start`）。我们将最后一个参数设置为2，以保留两个最重要的成分不变。我们保留实际成分的副本，以便在返回前可以重置`pca`对象。然后我们定义`ncomp`（主成分的数量）以方便使用，并调用正向变换将原始数据沿主成分映射。

循环通过添加从均值为0、标准差为0.1的正态曲线中抽取的随机值来更新两个最不重要的成分。选择0.1是任意的；如果标准差较小，新样本将接近旧样本，而如果标准差较大，它们将离得更远，并且可能不再代表该类别。

接下来，我们使用修改后的主成分调用逆变换，并恢复实际成分。最后，我们返回新的样本集。图2-6显示了新数据集。

## CIFAR-10 数据集

虽然增强鸢尾花数据集涉及大量讨论和一些不太直观的数学运算，但增强图像通常要简单得多，同时在训练现代模型时同样有效。让我们基于现有图像的额外版本来构建一个新数据集。

图 2-4 展示了 CIFAR-10 数据集中每个类别的代表性图像。这些是存储为 RGB 数据（红、绿、蓝通道）的彩色图像。它们是从地面视角拍摄的，因此左右翻转在这里是合理的，而上下翻转则不合适。小幅度的旋转和平移（沿 x 或 y 方向移动图像，或两者兼有）是常用的技术。

对于平移或旋转后没有数据的像素，我们该如何处理？如果我们将图像向左平移 3 个像素，就需要填充右侧的三列。或者，如果向右旋转，右上角和左下角的像素就需要被填充。我们可以通过几种方式来处理。一种是简单地将像素留黑，或全部设为 0 值，让模型学习到那里没有有用信息。另一种是用图像的平均值替换像素，这同样不提供信息，并且希望模型会忽略它。然而，最流行的解决方案是裁剪图像。

图像尺寸为 $32\times32$ 像素。从图像中随机提取一个，比如 $28\times28$ 像素的块，相当于将图像在 x 或 y 方向上随机平移最多 4 个像素，而无需填充任何内容。如果我们先旋转图像（这需要对像素进行插值），然后裁剪以移除边缘区域，那么同样不会有空像素需要担心。

这里我们需要考虑一点。到目前为止，我们一直在讨论为训练模型构建数据集。当我们想使用模型时该怎么办？我们不会将测试输入的随机裁剪版本交给模型，而是交给模型一个以图像为中心的裁剪版本。因此，对于 CIFAR-10，我们取每个 $32\times32$ 的测试输入，通过丢弃外围 6 个像素将其裁剪为 $28\times28$，然后将其呈现给模型。我们这样做是因为中心裁剪仍然代表实际的测试图像，而不是其增强版本。

图 2-7 说明了我们所说的旋转、翻转、用于训练的随机裁剪以及用于测试的中心裁剪的含义。

![](img/aff4cbedab42a3921d1e5fe11934c379_94_0.png)

在 (a) 中，我们旋转图像并进行中心裁剪。输出图像位于白色方框内。在 (b) 中，我们进行左右翻转并随机裁剪。在 (c) 中，我们进行两次随机裁剪而不翻转。在 (d) 中，我们进行用于测试的中心裁剪，没有任何旋转或翻转。有些人会增强测试图像，但我们这里不会这样做。

清单 2-7 展示了如何通过随机裁剪、旋转和翻转来增强 CIFAR-10 训练集。

```python
cifar10_augment.py
import numpy as np
from PIL import Image

def augment(im, dim):
    img = Image.fromarray(im)
    if (np.random.random() < 0.5):
        img = img.transpose(Image.FLIP_LEFT_RIGHT)
    if (np.random.random() < 0.3333):
        z = (32-dim)/2
        r = 10*np.random.random()-5
        img = img.rotate(r, resample=Image.BILINEAR)
        img = img.crop((z, z, 32-z, 32-z))
    else:
        x = int((32-dim-1)*np.random.random())
        y = int((32-dim-1)*np.random.random())
        img = img.crop((x, y, x+dim, y+dim))
    return np.array(img)

def main():
    x = np.load("../data/cifar10/cifar10_train_images.npy")
    y = np.load("../data/cifar10/cifar10_train_labels.npy")
    factor = 10
    dim = 28
    z = (32-dim)/2
    newx = np.zeros((x.shape[0]*factor, dim, dim, 3), dtype="uint8")
    newy = np.zeros(y.shape[0]*factor, dtype="uint8")
    k = 0
    for i in range(x.shape[0]):
        im = Image.fromarray(x[i,:])
        im = im.crop((z, z, 32-z, 32-z))
        newx[k,...] = np.array(im)
        newy[k] = y[i]
        k += 1
        for j in range(factor-1):
            newx[k,...] = augment(x[i,:], dim)
            newy[k] = y[i]
            k += 1
    idx = np.argsort(np.random.random(newx.shape[0]))
    newx = newx[idx]
    newy = newy[idx]
    np.save("../data/cifar10/cifar10_aug_train_images.npy", newx)
    np.save("../data/cifar10/cifar10_aug_train_labels.npy", newy)

    x = np.load("../data/cifar10/cifar10_test_images.npy")
    newx = np.zeros((x.shape[0], dim, dim, 3), dtype="uint8")
    for i in range(x.shape[0]):
        im = Image.fromarray(x[i,:])
        im = im.crop((z, z, 32-z, 32-z))
        newx[i,...] = np.array(im)
    np.save("../data/cifar10/cifar10_aug_test_images.npy", newx)
```

清单 2-7：增强 CIFAR-10 数据集

主函数加载现有数据集，并定义增强因子、裁剪尺寸以及用于定义中心裁剪的常量 ❷。

新图像将被放入`newx`中，其维度为 (500,000, 28, 28, 3)；有 50,000 张训练图像，每张为 32×32 像素，包含 3 个颜色通道。我们将增强因子设置为 10。同样，将有 500,000 个标签。计数器`k`用于索引这个新数据集。对于旧数据集中的每张图像，我们将创建九个新版本，并对原始图像进行中心裁剪 ❸。

由于数据集由图像组成，以图像形式处理数据最为方便，因此我们将当前样本转换为`PIL`图像，以便于裁剪。这是原始图像的中心裁剪。我们将其存储在新的输出数组中。

代码在这里使用了两个我们将会多次看到的 Python 惯用法。第一个是将表示图像的 NumPy 数组转换为`PIL`图像：

```python
im = Image.fromarray(arr)
```

第二个是反向操作，将`PIL`图像转换为 NumPy 数组：

```python
arr = np.array(im)
```

我们必须确保 NumPy 数组是有效的图像数据类型，例如无符号字节（`uint8`）。使用 NumPy 数组的`astype`方法在类型之间进行转换，并记住你需要对转换的含义承担全部责任。

回到清单 2-7，我们正在创建当前图像的九个版本。对于每个版本，我们复制标签，并为输出数组分配一个增强版本。我们稍后将描述`augment`函数。一旦新数据集构建完成，我们就打乱顺序，并将增强后的训练数据集写入磁盘 ❹。

我们还没有完全完成。我们创建了一个增强训练集，将原始的 32×32 图像裁剪为 28×28。因此，我们至少必须裁剪原始测试集 ❺。如前所述，我们对测试数据使用中心裁剪，不进行增强。因此，我们只需加载测试数据集，定义新的输出测试数据集，并运行一个循环将 32×32 的图像裁剪为 28×28。完成后，我们将裁剪后的测试数据写入磁盘。请注意，我们没有修改测试集中图像的顺序；我们只是裁剪了它们，因此不需要为测试标签编写新文件。

`augment`函数 ❶ 是所有操作发生的地方。我们立即将输入的 NumPy 数组转换为`PIL`图像对象。接下来，我们以 50-50 的概率决定是否将图像左右翻转。请注意，我们此时还没有裁剪图像。

接下来，我们询问是否应该旋转图像。我们以 33% 的概率（三分之一的机会）选择旋转。我选择这个数字是因为我们似乎可能比旋转更经常地进行随机裁剪。我们甚至可以将这个概率降低到 20%（五分之一的机会）。如果我们确实旋转，我们选择旋转角度 [-5, 5]，然后调用`rotate`方法，使用双线性插值使旋转后的图像看起来比使用最近邻插值（`PIL`的默认值）更好一些。接下来，我们对旋转后的图像进行中心裁剪。这样，我们就不会在边缘出现任何黑色像素，因为旋转在这些位置没有图像信息可用。

如果我们不旋转，我们就可以自由选择随机裁剪。我们选择这个随机裁剪的左上角，确保裁剪的正方形不会超出原始图像的尺寸。最后，我们将数据转换回 NumPy 数组并返回。

## 总结

在本章中，我们构建了四个数据集，将在本书的后续部分作为示例使用。前两个，鸢尾花和乳腺癌组织学，基于特征向量。后两个，MNIST 和 CIFAR-10，以图像形式表示。然后我们探讨了两种数据增强方法：通过使用`PCA`增强连续值的特征向量，以及对于深度学习更为关键的，通过基本变换增强图像。

在下一章中，我们将过渡到对经典机器学习模型的讨论。在第 4 章中，我们将使用这些数据集与这些模型。

# 第二部分

## 经典机器学习

在深度学习之前，就有了机器学习；或者更准确地说，深度学习是机器学习的一个子领域。经典机器学习使用了许多在深度学习中也能找到的框架组件。事实上，要完全理解深度学习，就需要理解其之前的发展。经典机器学习为我们学习神经网络和深度学习打下了基础，同时也告诉我们，有时候，经典老方法依然很管用。

## 3

## 机器学习简介

![](img/aff4cbedab42a3921d1e5fe11934c379_100_0.png)
