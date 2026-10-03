
# 聚类算法应用

![Customer segmentation clusters](img/b5c10d00c130a3fda9c9b8980301babb.png)

*Clusters formed from Age versus SpendingScore using K-Means*

这些数据形成了四个不同的集群。蓝色聚类代表消费得分较高的年轻客户，紫色聚类代表消费得分较低的老年客户。

可以遵循上面实施的类似步骤来聚类“年龄”对“年度收入”以及“支出分数”对“年度收入”。所有这三个都可以结合起来，用一个可以在 [Jupyter 笔记本](https://web.archive.org/web/20221206013350/https://github.com/AravindR7/Clustering-Algorithms/blob/main/customer_segmentation.ipynb)中找到的 3D 绘图来绘制。它还对相同的数据实现了不同的聚类算法。

## 图像压缩

图像压缩是一种在不降低图片质量的情况下应用于图像的压缩技术。图像尺寸的减小有助于将它们存储在有限的驱动器空间中。

为什么需要图像压缩技术？图像压缩有多种需求。压缩在医疗保健中至关重要，因为医疗图像需要存档，而且数据量非常大。

当我们需要提取和存储图像中最有用的部分（表示为嵌入）时，图像压缩可能是存储更多数据的非常有益的方法。

有两种图像压缩技术：

1. **无损压缩**：这种方法用于减小文件的大小，同时保持与压缩前相同的质量。文件可以恢复到原始形式，因为这种技术不会损害数据质量。

2. **有损压缩**：有损压缩是一种消除不明显数据的方法。它给照片一个更小的尺寸；有损压缩会丢弃图片中一些不太重要的部分。在这种类型的压缩技术中，被压缩的图像不能被恢复到它的原始图像，并且数据的大小改变。

让我们使用 K-Means 聚类来解决这个问题。

您可能已经知道，一幅图像由 3 个通道组成，**RGB**，每个通道的值都在**【0，255】**范围内。因此，一个特定的图像可能有 255*255*255 种不同的颜色。所以在我们输入图像之前，我们需要对它进行预处理。

我们将要处理的图像的大小是(1365，2048，3)。因此，对于每个像素位置，我们将有两个 8 位整数来指定红色、绿色和蓝色强度值。我们的目标是将它减少到 25 种颜色，并且只用这些颜色来表现照片。

下面导入了此任务所需的一些包：

```py
import matplotlib.pyplot as plt
from matplotlib.image import imread
import pandas as pd
import numpy as np
import seaborn as sns
from sklearn.cluster import KMeans
```

从[这里](https://web.archive.org/web/20221206013350/https://github.com/AravindR7/Clustering-Algorithms/blob/main/palace.jpg)下载图片并读入。

```py
img = imread('palace.jpg')
img_size = img.shape
```

![](img/362d5f9882decbb6c7a3c2429c3a5afc.png)

重塑 2D 的形象。我们将 K-Means 算法应用于图片，并将每个像素视为一个数据点来选择使用什么颜色。这意味着将图像从高 X 宽 X 通道重塑为(高 X 宽)X 通道；我们将有 1365 x 2048 = 2795520 个数据点。

遵循这种方法将有助于我们使用 25 个质心来表示图像，并减少图像的大小。当我们使用质心作为像素颜色的查找时，会有一个相当大的不同，这将把每个像素位置的大小减少到 4 位，而不是 8 位。

```py
X = img.reshape(img_size[0] * img_size[1], img_size[2])
```

### 运行 K 均值算法

上一节给出了 K-means 算法的详细说明。在本例中，我们将重点关注压缩部分。

```py
km = KMeans(n_clusters=25)
km.fit(X)
```

使用质心来压缩图像。

```py
X_cmpresd = km.cluster_centers_[km.labels_]
X_cmpresd = np.clip(X_cmpresd.astype('uint8'), 0, 255)
```

将`X_cmpresd`整形为与原始图像 128 * 128 * 3 相同的尺寸

```py
X_cmpresd = X_cmpresd.reshape(img_size[0], img_size[1], img_size[2])
```

现在，将原始图像和压缩图像相邻绘制。

```py
figre, axs = plt.subplots(1, 2, figsize = (14, 10))
axs[1].imshow(img)
axs[1].set_title('Initial image')
axs[0].imshow(X_cmpresd)
axs[0].set_title('Compressed one (25 colors)')
for axs in figre.axes:
    axs.axis('off')
plot.tight_layout();
```

这里，我使用了 25 个质心。压缩图像看起来更接近原始图像(意味着真实图像的许多特征被保留)。使用更少的聚类数，我们会以牺牲图像质量为代价获得更高的压缩率。相似的颜色被分组到 k 个簇中(k = 25(不同的 RGB 值))。

## 数字分类

在这个实现中，我们将使用小批量 K-Means 来执行图像分类。聚类也可以用于图像分析。利用 Scikit-learn 和 [MNIST](https://web.archive.org/web/20221206013350/http://yann.lecun.com/exdb/mnist/) 数据集，我们将研究小批量 K 均值聚类在计算机视觉中的应用。

安装依赖项：

```py
pip install keras tensorflow
```

导入库：

```py
import sys
import sklearn
import matplotlib
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
```

加载 MNIST 数据集。可以通过 [Keras](https://web.archive.org/web/20221206013350/https://keras.io/) 买到。

```py
figur, axi = plt.subplots(3, 3, figsize=(14, 14))
plt.gray()

for j, axs in enumerate(axi.flat):
    axs.matshow(x_train[j])
    axs.axis('off')
    axs.set_title('number {}'.format(y_train[j]))

figur.show()
```

### 图像预处理

存储为 Numpy 数组的图像是二维数组。Scikit-learn 提供的小批量 K 均值聚类算法吸收了 1D 数组。因此，我们需要重塑形象。MNIST 包含 28 x 28 像素的图像；因此，一旦我们将它们成形为 1D 阵列，它们的长度将为 784。

```py
X = x_train.reshape(len(x_train), -1)
Y = y_train

X = X.astype(float) / 255.
print(X.shape)
print(X[0].shape)
```

### 聚类

由于数据集的大小，我们使用 K-Means 的小批量实现。该算法需要更少的时间来拟合数据。MNIST 数据集包含整数 0-9 的图像。因此，让我们通过将聚类数设置为 10 来开始聚类。

```py
from sklearn.cluster import MiniBatchKMeans
n_digits = len(np.unique(y_test))
print(n_digits)

kmeans = MiniBatchKMeans(n_clusters=n_digits)

kmeans.fit(X)
kmeans.labels_
```

### 分配聚类标签

Mini-Batch K-means 是一种无监督的 ML 方法，这意味着由算法分配的标签指的是每个阵列被分配到的聚类，而不是实际的目标整数。为了解决这个问题，让我们定义一些函数来预测哪个整数对应于每个聚类。

```py
def cluster_labels_infer(kmeans, actual_lbls):
    """
    returns: dictionary(clusters assigned to labels)
    """
    infrd_labels = {}
    for n in range(kmeans.n_clusters):
        labels = []
        index = np.where(kmeans.labels_ == n)
        labels.append(actual_lbls[index])

        if len(labels[0]) == 1:
            counts = np.bincount(labels[0])
        else:
            counts = np.bincount(np.squeeze(labels))

        if np.argmax(counts) in infrd_labels:

            infrd_labels[np.argmax(counts)].append(n)
        else:

            infrd_labels[np.argmax(counts)] = [n]

    return infrd_labels
```

```py
def data_labels_infer(X_labels, clstr_labels):
    """
    Depending on the cluster assignment find the label
    predicted labels are returned for each array
    """
    pred_labels = np.zeros(len(X_labels)).astype(np.uint8)

    for l, clstr in enumerate(X_labels):
        for key, val in clstr_labels.items():
            if clstr in val:
                pred_labels[i] = key

    return pred_labels
```

让我们测试上面写的函数来预测哪个整数对应于每个集群。

```py
clstr_labels = cluster_labels_infer(kmeans, Y)
input_clusters = kmeans.predict(X)
pred_labels = data_labels_infer(input_clusters, clstr_labels)

print(pred_labels[:20])
print(Y[:20])
```

![](img/fabc262997effea0435ae5fba8de2eaf.png)

### 评估和优化聚类算法

利用上面返回的函数，我们可以确定算法的准确性。由于我们使用聚类算法进行分类，准确性成为一个重要的衡量标准。一些度量可以直接应用于集群，而不考虑相关联的标签。使用的指标有：

之前，我们在选择 K 的特定值时做了假设，但情况可能并不总是如此。让我们将小批量 K-Means 算法适用于不同的 K 值，并使用我们的指标评估性能。计算模型指标的函数定义如下。

```py
from sklearn import metrics

def calculate_metrics(estimator, data, labels):

    print('Number of Clusters: {}'.format(estimator.n_clusters))
    print('Inertia: {}'.format(estimator.inertia_))
    print('Homogeneity: {}'.format(metrics.homogeneity_score(labels, estimator.labels_)))
```

现在我们已经定义了指标，让我们为不同数量的集群运行模型。

```py
clusters = [10, 16, 36, 64, 144, 256]

for n_clusters in clusters:
    estimator = MiniBatchKMeans(n_clusters = n_clusters)
    estimator.fit(X)

    calculate_metrics(estimator, X, Y)

    cluster_labels = cluster_labels_infer(estimator, Y)
    predicted_Y = data_labels_infer(estimator.labels_, cluster_labels)

    print('Accuracy: {}n'.format(metrics.accuracy_score(Y, predicted_Y)))
```

![](img/61fed0b76263504a08d2224810455336.png)

让我们使用 256 作为分类数在测试集中运行模型，因为它对于这个特定的数字有更高的准确性。

```py
X_test = x_test.reshape(len(x_test),-1)

X_test = X_test.astype(float) / 255.

kmeans = MiniBatchKMeans(n_clusters = 256)
kmeans.fit(X)
cluster_labels = cluster_labels_infer(kmeans, Y)

test_clusters = kmeans.predict(X_test)
predicted_labels = data_labels_infer(kmeans.predict(X_test),
cluster_labels)

print('Accuracy: {}n'.format(metrics.accuracy_score(y_test,
predicted_labels)))
```

![](img/a90a81d6e24b2a346e689828f69f2cae.png)

### 可视化集群质心

质心是每个聚类中有代表性的点。如果我们处理 A，B 点，质心就是图上的一个点。因为我们使用长度为 784 的数组，所以我们的质心也是长度为 784 的数组。我们可以将这个数组重新整形为 28×28 像素的图像，并绘制出来。

```py
kmeans = MiniBatchKMeans(n_clusters = 36)
kmeans.fit(X)

centroids = kmeans.cluster_centers_

images = centroids.reshape(36, 28, 28)
images *= 255
images = images.astype(np.uint8)

cluster_labels = cluster_labels_infer(kmeans, Y)

fig, axs = plt.subplots(6, 6, figsize = (20, 20))
plt.gray()

for i, ax in enumerate(axs.flat):

    for key, value in cluster_labels.items():
        if i in value:
            ax.set_title('Inferred Label: {}'.format(key))

    ax.matshow(images[i])
    ax.axis('off')

fig.show()
```

这些图形显示了该群集最具代表性的图像。

![Clustering algorithms - digit classification ](img/8058701892fd6c28e11d3f2facafc0d5.png)

*Result: Most representative image for each cluster*

随着聚类数量和数据点数量的增加，计算时间的相对节省也会增加。只有当集群数量巨大时，节省的时间才会更加明显。只有当聚类数较大时，批量大小对计算时间的影响才更明显。

聚类数的增加降低了小批量 K-均值解与 K-均值解的相似性。随着集群数量的增加，分区之间的一致性会降低。这意味着最终的分区不同，但质量更接近。

## 聚类度量

有一些评估标准可以用来检查通过您的聚类算法获得的聚类有多好。

### 同质性得分

[同质性度量](https://web.archive.org/web/20221206013350/https://scikit-learn.org/stable/modules/generated/sklearn.metrics.homogeneity_score.html#sklearn.metrics.homogeneity_score)：如果所有聚类只包含属于单一类别的数据点，则聚类结果满足同质性。该指标独立于标签的绝对值。它被定义为：

同质性得分介于 0 和 1 之间。低值表示同质性低，1 代表完全同质的标签。

当`Ypred`的知识减少了`Ytrue`的不确定性时，变小(h → 1)，反之亦然。
