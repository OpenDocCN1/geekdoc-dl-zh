
# 使用预训练模型进行迁移学习

## 微调与特征提取

CIFAR-10测试集中每个类别有1,000个样本，这意味着混淆矩阵中每行的总和正好是1,000。类别6（青蛙）表现最好，准确率为80.5%。最差的是类别3（猫），为36.2%。猫最常与类别6（青蛙）、类别5（狗）和类别2（鸟类）混淆，顺序如此。

从相对较少的例子中学习青蛙对我来说是有道理的。毕竟，青蛙的外观很独特，在CIFAR-10的其他类别中更是如此。将猫与狗混淆似乎也合理，尽管将猫与青蛙和鸟类混淆乍一看有点奇怪。CIFAR-10图像只有32×32像素，因此猫的性能不佳可能是由于图像尺寸太小；我们根本没有足够的像素来捕捉猫与其他动物相比的定义性特征。

微调有效，是一项有价值的技术，我们应该在可能的时候使用它。然而，像VGG16这样在ImageNet上预训练的模型产生的嵌入本身在微调到另一个数据集之外也有价值。让我们拓宽视野，探索预训练模型作为特征生成器。

### 使用迁移学习创建新特征

经典机器学习在大多数图像分类任务中失败，因为原始像素对于小型模型来说过于冗余，无法提取有意义的区分特征。CNN通过引入新特征表示和分类器的联合学习改变了游戏规则。

网络的预训练卷积部分，如在ImageNet上预训练的VGG16，就像特征生成器一样，将输入（对我们来说是图像）转换为我们可以用于其他目的的新表示。这是我们对*迁移学习*的定义。在本节中，我们探讨一些其含义。

### 使用VGG16提取CIFAR-10特征

让我们使用预训练的VGG16来转换CIFAR-10数据集。从概念上讲，我们正在将原始图像映射到一个新的嵌入空间，即VGG16卷积部分的扁平化输出。我们将执行两次：首先使用完整的VGG16模型，然后使用第3块（第10层）的输出。

您在本章前面了解到，冻结前三个块产生了最佳的微调模型，这意味着第一个三个块是CIFAR-10输入的良好表示。清单14-4展示了转换过程。

```python
import numpy as np
import tensorflow.keras as keras
from tensorflow.keras.applications.vgg16 import VGG16, preprocess_input
from tensorflow.keras import Model, Input
from tensorflow.keras.layers import Flatten

x_train = np.load("../data/cifar10/cifar10_train_images.npy")
x_test = np.load("../data/cifar10/cifar10_test_images.npy")
x_train = preprocess_input(x_train)
x_test = preprocess_input(x_test)

inp = Input(shape=(32, 32, 3))
base = VGG16(input_tensor=inp, include_top=False, weights='imagenet')
outp = Flatten()(base.output)
model = Model(inputs=inp, outputs=outp)

xtrn = model.predict(x_train, verbose=0)
xtst = model.predict(x_test, verbose=0)

np.save("features_cifar10_train.npy", xtrn)
np.save("features_cifar10_test.npy", xtst)
```

清单14-4：将CIFAR-10通过预训练的VGG16模型

输入图像从磁盘读取，然后传递给Keras的`preprocess_input`函数，为VGG16模型进行预处理，将通道顺序从RGB更改为BGR，并减去ImageNet每个通道的平均颜色值。

执行映射需要一个小模型。导入语句之后的第二段代码通过添加一个合适的输入层、使用ImageNet权重初始化VGG16，然后添加一个`Flatten`层来构建模型，该层将最终最大池化层的3D输出（一个1×1×512的张量）转换为一个512元素的向量。我们将使用这个向量作为输入图像的新表示。清单14-4中的最后一段代码在将转换后的数据集转储到磁盘之前，运行训练和测试数据通过模型。你可以在*features_cifar10_vgg16.py*中找到代码。

提取第3块的输出需要创建一个辅助模型，这是一种常用的技术，你应该熟悉。完整代码在*features_cifar10_vgg16_block.py*中。清单14-5向我们展示了这个技巧。

```python
inp = Input(shape=(32, 32, 3))
base = VGG16(input_tensor=inp, include_top=False, weights='imagenet')
layer = base.layers[10]
model = Model(inputs=base.input, outputs=layer.output)

xtrn = model.predict(x_train, verbose=0).reshape((50000, 4*4*256))
xtst = model.predict(x_test, verbose=0).reshape((10000, 4*4*256))
```

清单14-5：提取任意层的输出

首先，像之前一样创建一个`Input`层和VGG16基础模型。然后，访问我们想要捕获其输出的所需层，即`base.layers[10]`。在`base`上调用`summary`方法可以让我们计算需要哪一层——这里是第3块的`MaxPooling`层的输出。

现在是技巧所在：通过使用基础模型的输入和第10层的输出作为输出来创建一个新的`Model`。这就是`model`，我们通过`predict`使用它，通过将4×4×256的输出张量重塑为4,096元素的向量来生成新的特征向量。

### 可视化特征

我们的微调实验使我们相信，从ImageNet预训练的VGG16模型中提取的特征，作为CIFAR-10的新表示，可能比原始图像更有用。让我们使用t-SNE将原始图像（3,072元素向量）、从VGG16顶部提取的512元素特征以及第10层的4,096元素特征可视化。考虑图14-5，它是*features_tsne_plots.py*的输出。

![](img/aff4cbedab42a3921d1e5fe11934c379_426_0.png)

每个图显示了200个随机选择的测试集样本，每个图都相同——每个类别20个样本，因此有10个不同的绘图符号。哪个符号对应哪个类别并不重要；相反，我们将关注图中点的组织结构。我们有原始特征（图像）、嵌入特征（VGG16的输出）和第10层特征。

如果特征在各自的3,072维、512维或4,096维空间中是聚集的，我们期望t-SNE图能捕捉到这些簇。从视觉上看，我无法在图中辨别出任何有意义的聚类。如果我们仔细观察，可能会开始相信我们看到了一些组织结构，特别是对于嵌入特征（中间）或第10层特征（右侧），但我们知道不能太相信自己的眼睛。

我们能做些什么来确信VGG16生成的特征本质上比原始图像更有帮助吗？是的，我们可以测量聚类的纯度。

### 测量纯度

*纯度*计算每个聚类中与该聚类中最常见标签匹配的样本（类别标签）数量。这是主导标签。例如，如果一个聚类包含19个样本，其中16个属于同一类别（比如类别3），那么该类别（类别3）就是该聚类的主导类别。纯度是每个聚类中主导聚类的样本数量之和除以总样本数。如果一个聚类将每个样本分配到该标签是聚类中唯一标签的聚类中，那么该聚类的纯度为1。因此，产生更接近1的纯度的聚类更可取。如果特征最初分组良好，我们期望机器学习模型比特征最初分组不佳时更容易学习。

清单14-6计算了`rr`、`ee`和`bb`的纯度，它们是分别保存图14-5中原始特征、嵌入特征和第10层特征的200个点的2D数组。

```python
features_tsne_plots.py

from sklearn.cluster import KMeans

krr = KMeans(n_clusters=10).fit_predict(rr)
kee = KMeans(n_clusters=10).fit_predict(ee)
kbb = KMeans(n_clusters=10).fit_predict(bb)

srr, see, sbb = [], [], []
for i in range(10):
    idx = np.where(krr == i)[0]; srr.append(ysamples[idx])
    idx = np.where(kee == i)[0]; see.append(ysamples[idx])
    idx = np.where(kbb == i)[0]; sbb.append(ysamples[idx])

scrr = scee = scbb = 0
for i in range(10):
    scrr += np.bincount(srr[i], minlength=10).max()
    scee += np.bincount(see[i], minlength=10).max()
    scbb += np.bincount(sbb[i], minlength=10).max()

N = len(ee)
print("Purity:")
print("    raw image features: %0.4f" % (scrr / N))
print("    embedded features : %0.4f" % (scee / N))
print("    layer 10 features : %0.4f" % (scbb / N))
```

*清单14-6：计算t-SNE空间中特征的聚类纯度*

在第一段代码中，sklearn的`KMeans`类学习了10个聚类中心，理想情况下是CIFAR-10中10个类别各一个。第二段代码捕获每个聚类中每个样本的类别标签（来自`ysamples`）。第三段代码使用NumPy的`np.bincount`来确定每个聚类中具有主导标签的样本数量。最后，`print`调用通过将跨聚类的总和除以总样本数来显示每个聚类的纯度：

```
Purity:
    raw image features: 0.2800
    embedded features : 0.3400
    layer 10 features : 0.3450
```

第10层特征具有最高的纯度。因此，我们可能声称第10层特征在CIFAR-10类别上更有组织性，并且应该比完整的VGG16特征或图像本身导致性能更好的模型。本章前面的微调实验证实了这一直觉。

然而，代码使用了固定的伪随机数种子，并且我们在t-SNE图中每个类别只有20个样本。我们应该想知道输出的代表性如何。从CIFAR-10数据集中重复采样的分布是什么？为了找出答案，我通过使用每个类别100个样本，运行了代码的一个略微修改版本20次，并跟踪了每种情况下的纯度。

原始图像纯度为0.2306 ± 0.0028（均值 ± 标准误）。完整的VGG16特征导致纯度为0.3271 ± 0.0046，第10层特征导致纯度为0.3416 ± 0.0048。原始特征与VGG16特征（完整或第10层）之间的均值差异在统计上显然是显著的。对于两个VGG16特征，我们从t检验得到*p* = 0.034，从Mann–Whitney U检验得到*p* = 0.040。当使用传统的阈值*p* < 0.05时，两者都倾向于统计显著性，但证据并不压倒性。Cohen's *d* = 0.69表示中等偏大的效应量。

将所有三个结果放在一起意味着完整的VGG16特征和第10层特征之间在纯度上存在真实差异，这种差异在实际效应上很大。因此，就性能而言，我期望在使用这些特征进行下游分类任务时观察到以下情况：

$$M_{\text{raw}} < M_{\text{VGG16}} < M_{\text{layer 10}}$$

这里*M*是某种模型。让我们来验证我的说法。

### 使用CIFAR-10特征训练经典模型

假设从预训练VGG16模型中提取的特征能更好地表示原始CIFAR-10图像，那么即使使用经典机器学习技术，我们也应该能够从中创建出相当不错的模型。本节将验证这一假设。

所需代码位于*features_classic.py*中。它使用sklearn，通过原始特征、VGG16特征和第10层特征来训练传统模型。*features_classic.py*文件与我们在第4章中使用的代码类似，因此此处不再列出。如果你查看它，会注意到完整的CIFAR-10数据集被缩减为20,000个训练样本和5,000个测试样本。你还会注意到，在训练MLP之前，数据被标准化为每个特征的均值为0，标准差为1。

表14-2展示了我使用`raw`、`vgg16`和`layer10`作为命令行参数执行*features_classic.py*后得到的结果。

表14-2：CIFAR-10特征上的经典模型

| | 原始特征 | VGG16 | 第10层 |
|---|---|---|---|
| 高斯朴素贝叶斯 | 0.2976 | 0.4740 | 0.5876 |
| 最近质心 | 0.2758 | 0.5278 | 0.5830 |
| k-NN (k = 3) | 0.3068 | 0.5244 | 0.6508 |
| k-NN (k = 7) | 0.3212 | 0.5540 | 0.6590 |
| 随机森林 (n = 100) | 0.4428 | 0.6098 | 0.6702 |
| 随机森林 (n = 400) | 0.4610 | 0.6250 | 0.6876 |
| MLP (512, 256) | 0.4810 | 0.6414 | **0.8002** |

原始特征列代表了深度学习出现之前的世界状态。RGB图像被展平成向量并输入模型。最佳模型的准确率不到50%。虽然这比随机猜测好五倍，但这样的模型在实践中可能没什么用处。

使用预训练的VGG16特征改善了所有模型类型的表现。第10层特征提供了进一步的改进。特别注意MLP达到的80%准确率。使用第10层特征与MLP，与本章前面进行的微调实验（我们冻结了预训练CNN直到第10层的权重，并允许其余的VGG16 CNN层和顶部添加的全连接层在训练时自行调整）相比，差异不大。回想一下，该模型的准确率约为82%。

浏览表14-2的各列，你会看到我在上一节中对所有模型类型提出的主张是合理的。在所有情况下，$M_{\text{raw}} < M_{\text{VGG16}} < M_{\text{layer 10}}$ 成立。

MLP的结果引起了我的兴趣，我运行了*features_mlp.py*，该脚本使用所有50,000个第10层特征进行训练，所有10,000个进行测试，共运行了10次。得到的平均准确率为0.8154 ± 0.0011，与我们微调时发现的结果基本相同——这再次证明了预训练模型及其生成特征的实用性。

CIFAR-10特征不仅限于训练分类器；它们还有其他用途。让我们探索其中两个：异常检测和图像检索。

### 使用CIFAR-10特征检测异常

*异常*是指不属于某类或超出常规的事物。对于许多系统来说，检测异常至关重要。例如，这笔信用卡交易对此人来说是否异常？生产线上的这个瓶子是否有裂缝？相机陷阱是否拍到了象牙喙啄木鸟的照片？

我们有CIFAR-10特征，这意味着我们有10个类别被表示出来。为了使用CIFAR-10特征检测异常，我们首先将除青蛙以外的所有动物称为“正常”。然后，我们将构建一个单类支持向量机（一种经典但有限的异常检测方法），并将所有动物特征作为正常样本输入其中。最后，我们将把青蛙和飞机的特征输入单类SVM，看看有多少被标记为异常。我们将进行两次，首先使用原始特征，然后使用第10层特征。

单类SVM试图学习代表正常状态的边界（支持向量）。幸运的是，sklearn包含一个单类SVM类`OneClassSVM`。如果输入不被视为异常，`predict`方法返回+1；如果是异常，则返回-1。你可以在*features_anomaly.py*中找到所有代码，相关部分见清单14-7。

```python
from sklearn.svm import OneClassSVM

def KeepAnimals(x, y):
    animal, frog, airplane = [], [], []
    for i in range(len(y)):
        if (y[i] in [2, 3, 4, 5, 7]):
            animal.append(x[i])
        elif (y[i] == 6):
            frog.append(x[i])
        elif (y[i] == 0):
            airplane.append(x[i])
    return np.array(animal), np.array(frog), np.array(airplane)

xtrn0, xtstf0, xtsta0 = KeepAnimals(xtrn0, ytrn)
xtst0, _, _ = KeepAnimals(xtst0, ytst)

np.random.seed(1066)
idx = np.argsort(np.random.random(len(xtrn0)))
xtrn0 = xtrn0[idx][:10000]
np.random.seed()

clf0 = OneClassSVM(nu=0.03)
clf0.fit(xtrn0)
```

```python
frog0 = clf0.predict(xtstf0)
airp0 = clf0.predict(xtsta0)
anim0 = clf0.predict(xtsto)

bfr0 = np.bincount(frog0+1, minlength=3)
bai0 = np.bincount(airp0+1, minlength=3)
ban0 = np.bincount(anim0+1, minlength=3)
```
