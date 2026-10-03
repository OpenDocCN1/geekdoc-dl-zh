
在下一节中，我们将在动物数据集上训练 k-NN 分类器，并在测试集上评估该模型。我鼓励您尝试不同的`k`值和不同的距离指标，注意性能的变化。

## 实现 k-NN

本部分的目标是在动物数据集的原始像素亮度上训练一个 k-NN 分类器，并使用它对未知动物图像进行分类。

- **步骤 #1 — 收集我们的数据集：** 动物数据集由 3,000 张图像组成，每只狗、猫和熊猫分别有 1,000 张图像。每个图像都用 RGB 颜色空间表示。我们将对每张图片进行预处理，将其调整为 32×32 像素。考虑到三个 RGB 通道，调整后的图像尺寸意味着数据集中的每个图像都由 32×32×3 = 3072 个整数表示。

- **步骤 #2 — 拆分数据集：** 对于这个简单的例子，我们将对数据进行两次拆分。一部分用于培训，另一部分用于测试。我们将省略超参数调优的验证集，把它作为一个练习留给读者。

- **步骤 #3 — 训练分类器：** 我们的 k-NN 分类器将在训练集中的图像的原始像素强度上进行训练。

- **步骤 #4 — 评估：** 一旦我们的 k-NN 分类器被训练，我们就可以在测试集上评估性能。

让我们开始吧。打开一个新文件，将其命名为`knn.py`，并插入以下代码：

```py
# import the necessary packages
from sklearn.neighbors import KNeighborsClassifier
from sklearn.preprocessing import LabelEncoder
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report
from pyimagesearch.preprocessing import SimplePreprocessor
from pyimagesearch.datasets import SimpleDatasetLoader
from imutils import paths
import argparse
```

**第 2-9 行**导入我们需要的 Python 包。需要注意的最重要的是：

- **第 2 行：** `KNeighborsClassifier`是我们对 k-NN 算法的实现，由 scikit-learn 库提供。

- **第 3 行：** `LabelEncoder`，一个帮助实用程序，将表示为字符串的标签转换为整数，其中每个类标签有一个唯一的整数（应用机器学习时的常见做法）。

- **第 4 行：** 我们将导入`train_test_split`函数，这是一个方便的函数，用来帮助我们创建训练和测试分割。

- **第 5 行：** `classification_report`函数是另一个实用函数，用于帮助我们评估分类器的性能，并将格式良好的结果表打印到控制台。

您还可以看到我们分别在**第 6 行和第 7 行**上导入的`SimplePreprocessor`和`SimpleDatasetLoader`的实现。

接下来，让我们解析我们的命令行参数：

```py
# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-d", "--dataset", required=True,
	help="path to input dataset")
ap.add_argument("-k", "--neighbors", type=int, default=1,
	help="# of nearest neighbors for classification")
ap.add_argument("-j", "--jobs", type=int, default=-1,
	help="# of jobs for k-NN distance (-1 uses all available cores)")
args = vars(ap.parse_args())
```

我们的脚本需要一个命令行参数，后面跟着两个可选参数，每个参数如下所示：

- `--dataset`：输入图像数据集在磁盘上的路径。

- `--neighbors`：可选，使用 k-NN 算法时要应用的邻居数量 *k*。

- `--jobs`：可选，计算输入数据点与训练集之间的距离时要运行的并发作业的数量。值`-1`将使用处理器上所有可用的内核。

既然我们的命令行参数已经被解析，我们就可以获取数据集中图像的文件路径，然后加载并预处理它们（分类管道中的**步骤 #1**）：

```py
# grab the list of images that we'll be describing
print("[INFO] loading images...")
imagePaths = list(paths.list_images(args["dataset"]))

# initialize the image preprocessor, load the dataset from disk,
# and reshape the data matrix
sp = SimplePreprocessor(32, 32)
sdl = SimpleDatasetLoader(preprocessors=[sp])
(data, labels) = sdl.load(imagePaths, verbose=500)
data = data.reshape((data.shape[0], 3072))

# show some information on memory consumption of the images
print("[INFO] features matrix: {:.1f}MB".format(
	data.nbytes / (1024 * 1024.0)))
```

**第 23 行**获取数据集中所有图像的文件路径。然后我们初始化我们的`SimplePreprocessor`，用来在**第 27 行**上将每个图像的大小调整为 32×32 像素。

在第 28 行**上初始化`SimpleDatasetLoader`，为我们实例化的`SimplePreprocessor`提供一个参数（这意味着`sp`将被应用到数据集中的每个图像）。

对第 29 行**上的`.load`的调用从磁盘加载了我们实际的图像数据集。这个方法返回一个二元组的`data`（每张图片调整到 32×32 像素）以及每张图片的`labels`。

从磁盘加载我们的图像后，`data` NumPy 数组有一个`.shape`的`(3000, 32, 32, 3)`，表示数据集中有 3000 个图像，每个 32×32 像素有 3 个通道。

然而，为了应用 k-NN 算法，我们需要将我们的图像从 3D 表示“展平”为像素强度的单一列表。我们完成这个，**第 30 行**调用`data` NumPy 数组上的`.reshape`方法，将 32×32×3 图像展平成一个形状为`(3000, 3072)`的数组。实际的图像数据一点也没有改变——图像被简单地表示为 3000 个条目的列表，每个条目为 3072-dim（32×32×3 = 3072）。

为了演示在内存中存储这 3,000 个图像需要多少内存，**第 33 行和第 34 行**计算数组消耗的字节数，然后将该数字转换为兆字节。

接下来，让我们构建我们的培训和测试分割（管道中的**步骤 #2**）：

```py
# encode the labels as integers
le = LabelEncoder()
labels = le.fit_transform(labels)

# partition the data into training and testing splits using 75% of
# the data for training and the remaining 25% for testing
(trainX, testX, trainY, testY) = train_test_split(data, labels,
	test_size=0.25, random_state=42)
```

**第 37 行和第 38 行**将我们的`labels`（表示为字符串）转换成整数，其中我们每个类有唯一的整数。这种转换允许我们将*猫*类映射到整数`0`，将*狗*类映射到整数`1`，将*熊猫*类映射到整数`2`。许多机器学习算法假设类别标签被编码为整数，所以我们养成执行这一步骤的习惯是很重要的。

计算我们的训练和测试分割是由第 42 行和第 43 行上的`train_test_split`函数处理的。这里，我们将我们的`data`和`labels`分成两个不同的集合：75%的数据用于训练，25%用于测试。

通常使用变量 *X* 来指代包含我们将用于训练和测试的数据点的数据集，而 *y* 指代类标签（您将在关于 *参数化学习* 的课程中了解更多）。因此，我们使用变量`trainX`和`testX`分别指代训练和测试示例。变量`trainY`和`testY`是我们的训练和测试标签。你会在我们的课程以及你可能阅读的其他机器学习书籍、课程和教程中看到这些常见的符号。

最后，我们能够创建我们的 k-NN 分类器并评估它（图像分类管道中的**步骤 #3 和 #4**）：

```py
# train and evaluate a k-NN classifier on the raw pixel intensities
print("[INFO] evaluating k-NN classifier...")
model = KNeighborsClassifier(n_neighbors=args["neighbors"],
	n_jobs=args["jobs"])
model.fit(trainX, trainY)
print(classification_report(testY, model.predict(testX),
	target_names=le.classes_))
```

**第 47 和 48 行**初始化`KNeighborsClassifier`类。对第 49 行**上的`.fit`方法的调用“训练”了分类器，尽管这里没有实际的“学习”在进行——k-NN 模型只是在内部存储了`trainX`和`trainY`数据，因此它可以通过计算输入数据和`trainX`数据之间的距离，在测试集上创建预测。

**第 50 行和第 51 行**使用`classification_report`函数评估我们的分类器。这里我们需要提供`testY`类标签，来自`model`的预测类标签，以及可选的类标签名称（例如，“狗”、“猫”、“熊猫”）。

## k-NN 结果

要运行我们的 k-NN 分类器，请执行以下命令：

```py
$ python knn.py --dataset ../datasets/animals
```

然后，您应该会看到类似以下内容的输出：

```py
[INFO] loading images...
[INFO] processed 500/3000
[INFO] processed 1000/3000
[INFO] processed 1500/3000
[INFO] processed 2000/3000
[INFO] processed 2500/3000
[INFO] processed 3000/3000
[INFO] features matrix: 8.8MB
[INFO] evaluating k-NN classifier...
              precision    recall  f1-score   support

        cats       0.37      0.52      0.43       239
        dogs       0.35      0.43      0.39       249
       panda       0.70      0.28      0.40       262

    accuracy                           0.41       750
   macro avg       0.47      0.41      0.41       750
weighted avg       0.48      0.41      0.40       750
```

请注意，我们的特征矩阵对于 3000 幅图像只消耗了 8.8MB 的内存，每幅图像的大小为 32×32×3，这个数据集可以很容易地存储在现代机器的内存中，没有任何问题。

评估我们的分类器，我们看到我们获得了 48% 的准确度——对于一个根本不做任何真正“学习”的分类器来说，这个准确度还不错，因为随机猜测正确答案的概率是 1/3。

然而，检查每个类标签的准确性是很有趣的。“熊猫”类有 70% 的时间被正确分类，可能是因为熊猫大部分是黑白的，因此这些图像在我们的 3,072-dim 空间中靠得更近。

狗和猫分别获得 35% 和 37% 的低得多的分类准确度。这些结果可以归因于这样一个事实，即狗和猫可能有非常相似的皮毛色调，它们皮毛的颜色不能用来区分它们。背景噪声（如后院的草地、动物休息的沙发的颜色等）也可以“混淆”k-NN 算法，因为它不能学习这些物种之间的任何区别模式。这种混乱是 k-NN 算法的主要缺点之一：虽然它很简单，但它也无法从数据中学习。

## k-NN 的利弊

k-NN 算法的一个主要优点是它的实现和理解非常简单。此外，训练分类器绝对不需要时间，因为我们需要做的只是存储我们的数据点，以便以后计算到它们的距离并获得我们的最终分类。

然而，我们在分类时为这种简单付出了代价。对新的测试点进行分类需要与我们训练数据中的每一个数据点进行比较，这会扩展 *O(N)*，使得处理更大的数据集在计算上非常困难。

我们可以通过使用**近似最近邻（ANN）** 算法（例如 kd-trees、FLANN、随机投影（Dasgupta，2000；Bingham 和 Mannila，2001；Dasgupta 和 Gupta，2003）等）来缓解；然而，使用这些算法要求我们用空间/时间复杂度来换取最近邻算法的“正确性”，因为我们是在执行近似。也就是说，在许多情况下，使用 k-NN 算法的努力和较小的精度损失是非常值得的。这种行为与大多数机器学习算法（以及所有神经网络）形成对比，在这些算法中，我们花费大量时间预先训练我们的模型以获得高精度，反过来，在测试时有非常快速的分类。

最后，k-NN 算法更适合低维特征空间（图像不是）。高维特征空间中的距离通常是不直观的，您可以在 Pedro Domingos’（2012）的优秀论文中了解更多信息。

同样重要的是要注意，k-NN 算法实际上并没有“学习”任何东西——如果它犯了错误，它也不能让自己变得更聪明；它只是简单地依靠一个 *n* 维空间中的距离来进行分类。

考虑到这些缺点，为什么还要研究 k-NN 算法呢？原因是算法简单。这是容易理解的。最重要的是，它给了我们一个基准，我们可以用它来比较神经网络和卷积神经网络，因为我们将继续学习剩下的课程。

## 总结

在本课中，我们学习了如何构建一个简单的图像处理器并将图像数据集加载到内存中。然后我们讨论了 *k-最近邻分类器* 或者简称为 *k-NN*。

k-NN 算法通过将未知数据点与训练集中的每个数据点进行比较来对未知数据点进行分类。使用距离函数或相似性度量来进行比较。然后从训练集中最 *k* 个相似的例子中，累计每个标签的“投票”数。最高票数的类别“胜出”，并被选为总体分类。

虽然简单直观，但 k-NN 算法有许多缺点。首先，它实际上并没有“学习”任何东西——如果算法出错，它没有办法为后面的分类“纠正”和“改进”自己。其次，在没有专门的数据结构的情况下，k-NN 算法随着数据点的数量而线性扩展，这不仅使其在高维中的使用具有实际挑战性，而且就其使用而言在理论上也是有问题的（Domingos，2012）。现在我们已经使用 k-NN 算法获得了图像分类的基线，我们可以继续进行 *参数化学习*，这是所有深度学习和神经网络建立的基础。使用参数化学习，我们实际上可以从我们的输入数据中学习，并发现潜在的模式。这个过程将使我们能够建立高精度的图像分类器，使 k-NN 的性能大打折扣。
