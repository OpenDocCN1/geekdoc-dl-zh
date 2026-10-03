
在 CSV 文件中，类`label`是每一行中的第一个字段（使我们能够在训练期间轻松地从该行中提取它）。特征`vec`如下。

每个 CSV 文件将通过**行 83** 关闭。回想一下，在完成后，我们将为每个数据分割创建一个 CSV 文件。

最后，我们可以将标签编码器转储到磁盘中（**第 86-88 行**）。

---

让我们使用在 ImageNet 上预先训练的 VGG16 网络从数据集中提取特征。

使用本教程的 **“下载”** 部分下载源代码，并从那里执行以下命令：

```py
$ python extract_features.py
[INFO] loading network...
[INFO] processing 'training split'...
...
[INFO] processing batch 92/94
[INFO] processing batch 93/94
[INFO] processing batch 94/94
[INFO] processing 'evaluation split'...
...
[INFO] processing batch 30/32
[INFO] processing batch 31/32
[INFO] processing batch 32/32
[INFO] processing 'validation split'...
...
[INFO] processing batch 30/32
[INFO] processing batch 31/32
[INFO] processing batch 32/32
```

在 NVIDIA K80 GPU 上，从 Food-5K 数据集中的 5000 张图像中提取特征需要 2m55s。

你可以用 CPU 来代替，但是它会花费更多的时间。

### 实施我们的培训脚本

通过特征提取进行迁移学习的最后一步是实现一个 Python 脚本，该脚本将从 CNN 中提取特征，然后在这些特征的基础上训练一个逻辑回归模型。

**再次提醒，请记住我们的 CNN *没有预测任何事情！* 相反，CNN 被视为一个任意的特征提取器。**

我们向网络输入一幅图像，它被正向传播，然后我们从最大池层提取层输出——这些输出作为我们的特征向量。

要了解我们如何在这些特征向量上训练一个模型，打开`train.py`文件，让我们开始工作：

```py
# import the necessary packages
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report
from pyimagesearch import config
import numpy as np
import pickle
import os

def load_data_split(splitPath):
	# initialize the data and labels
	data = []
	labels = []

	# loop over the rows in the data split file
	for row in open(splitPath):
		# extract the class label and features from the row
		row = row.strip().split(",")
		label = row[0]
		features = np.array(row[1:], dtype="float")

		# update the data and label lists
		data.append(features)
		labels.append(label)

	# convert the data and labels to NumPy arrays
	data = np.array(data)
	labels = np.array(labels)

	# return a tuple of the data and labels
	return (data, labels)
```

在**第 2-7 行**，我们导入我们需要的包。值得注意的是，我们将使用`LogisticRegression`作为我们的**机器学习分类器**。与提取特征相比，我们的训练脚本需要更少的导入。这部分是因为训练脚本本身实际上更简单。

让我们在**第 9 行**上定义一个名为`load_data_split`的函数。该函数负责加载给定数据分割 CSV 文件路径的所有数据和标签（参数`splitPath`）。

在函数内部，我们首先初始化我们的`data`和`labels`列表（**第 11 行和第 12 行**）。

从那里，我们打开 CSV，并从**第 15 行**开始循环所有行。在循环中，我们：

*   将`row`中所有逗号分隔的值加载到一个列表中（**第 17 行**）。
*   通过**第 18 行**抓取类`label`（列表中的第一个值）。
*   提取该行中的所有`features`（**第 19 行**）。这些都是列表中除了类标签之外的值。结果就是我们的**特征向量**。
*   从那里，我们将特征向量和`label`分别添加到`data`和`labels`列表中（**第 22 和 23 行**）。

最后，`data`和`labels`返回到调用函数（**第 30 行**）。

随着`load_data_split`函数准备就绪，让我们通过加载我们的数据来让它工作：

```py
# derive the paths to the training and testing CSV files
trainingPath = os.path.sep.join([config.BASE_CSV_PATH,
	"{}.csv".format(config.TRAIN)])
testingPath = os.path.sep.join([config.BASE_CSV_PATH,
	"{}.csv".format(config.TEST)])

# load the data from disk
print("[INFO] loading data...")
(trainX, trainY) = load_data_split(trainingPath)
(testX, testY) = load_data_split(testingPath)

# load the label encoder from disk
le = pickle.loads(open(config.LE_PATH, "rb").read())
```

**第 33-41 行**从磁盘加载我们的训练和测试特征数据。我们使用前面代码块中的函数来处理加载过程。

**第 44 行**加载我们的标签编码器。

有了内存中的数据，我们现在准备好**训练我们的机器学习分类器**：

```py
# train the model
print("[INFO] training model...")
model = LogisticRegression(solver="lbfgs", multi_class="auto",
	max_iter=150)
model.fit(trainX, trainY)

# evaluate the model
print("[INFO] evaluating...")
preds = model.predict(testX)
print(classification_report(testY, preds, target_names=le.classes_))

# serialize the model to disk
print("[INFO] saving model...")
f = open(config.MODEL_PATH, "wb")
f.write(pickle.dumps(model))
f.close()
```

**第 48-50 行**负责初始化和训练我们的**逻辑回归** `model`。

**注：** 要详细了解逻辑回归和其他机器学习算法，一定要参考 [PyImageSearch 大师](https://pyimagesearch.com/pyimagesearch-gurus/)，我的旗舰计算机视觉课程和社区。

**第 54 和 55 行**便于在测试机上评估`model`并在终端打印分类统计。

最后，`model`以 Python 的 pickle 格式输出（**第 59-61 行**）。

我们的培训脚本到此结束！如您所知，在要素数据的基础上编写用于训练逻辑回归模型的代码非常简单。在下一部分中，我们将运行培训脚本。

如果你想知道我们如何处理如此多的特征数据，以至于它不能一次全部放入内存，请继续关注下周的教程。

**注意：** 本教程已经够长了，所以我还没有介绍如何调整逻辑回归模型的超参数，这是我*肯定*推荐的，以确保获得尽可能高的精度。如果您有兴趣了解更多关于迁移学习的知识，以及如何在特征提取过程中调整超参数，请务必参考[使用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)，其中我将更详细地介绍这些技术。

### 在提取的特征上训练模型

此时，我们已经准备好通过 Keras 的特征提取来执行迁移学习的最后一步。

让我们简要回顾一下到目前为止我们所做的工作：

1.  下载了 Food-5K 数据集（分别属于“食物”和“非食物”两类的 5000 张图片）。
2.  以一种更适合迁移学习的格式重构了数据集的原始目录结构（特别是微调，我们将在本系列的后面讨论）。
3.  使用在 ImageNet 上预先训练的 VGG16 从图像中提取特征。

现在，我们将在这些提取特征的基础上训练一个逻辑回归模型。

请再次记住，VGG16 没有经过训练，无法识别“食物”和“非食物”类别。相反，它被训练识别 1000 个 ImageNet 类。

但是，通过利用：

1.  用 VGG16 进行特征提取
2.  并且在那些提取的特征之上应用逻辑回归分类器

我们将能够识别新的类别，尽管 VGG16 从未被训练来识别它们！

继续使用本教程的 **【下载】** 部分下载本指南的源代码。

从那里，打开一个终端并执行以下命令：

```py
$ python train.py
[INFO] loading data...
[INFO] training model...
[INFO] evaluating...
              precision    recall  f1-score   support

        food       0.99      0.98      0.98       500
    non_food       0.98      0.99      0.99       500

    accuracy                           0.98      1000
   macro avg       0.99      0.98      0.98      1000
weighted avg       0.99      0.98      0.98      1000

[INFO] saving model...
```

在我的机器上的训练只花了 **27 秒**，正如你可以从我们的输出中看到的，**我们在测试集上获得了 98-99% 的准确率！**

## 什么时候应该使用迁移学习和特征提取？

通过特征提取进行迁移学习通常是在你自己的项目中获得基线准确度的最简单的方法之一。

每当我面对一个新的深度学习项目时，我经常用 Keras 进行特征提取，只是为了看看会发生什么：

*   在某些情况下，精确度是足够的。
*   在其他情况下，它需要我根据我的逻辑回归模型调整超参数，或者尝试另一个预先训练好的 CNN。
*   在其他情况下，我需要探索微调，甚至用定制的 CNN 架构从头开始训练。

无论如何，在*最好的情况下*通过特征提取的迁移学习给了我很好的准确性，项目可以完成。

在最糟糕的情况下，我将获得一个基线，在未来的实验中超越它。

## 摘要

今天标志着我们关于 Keras 和深度学习的*迁移学习*系列的开始。

通过深度学习进行特征提取的两种主要形式是：

1.  特征提取
2.  微调

今天教程的重点是*特征提取*，将预先训练好的网络视为任意特征提取器的过程。

通过特征提取执行迁移学习的步骤包括：

1.  从预先训练的网络开始（通常在诸如 ImageNet 或 COCO 的数据集上；大到足以让模型学习区分滤波器）。
2.  允许输入图像向前传播到任意（预先指定的）层。
3.  获取该层的输出，并将其作为特征向量。
4.  在提取特征的数据集上训练“标准”机器学习模型。

通过特征提取执行迁移学习的好处是，我们不需要训练（或重新训练）我们的神经网络。

相反，网络充当黑盒特征提取器。

那些被提取的特征被假设为本质上是非线性的（因为它们是从 CNN 中提取的），然后被传递到线性模型中用于分类。

如果你有兴趣学习更多关于迁移学习、特征提取和微调的知识，一定要参考我的书，[*用 Python 进行计算机视觉的深度学习*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)，我在那里更详细地讨论了这个主题。

我希望你喜欢今天的帖子！下周我们将讨论当我们的数据集太大而无法放入内存时如何进行特征提取，敬请关注。

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中输入您的电子邮件地址！***
