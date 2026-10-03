
# 人脸聚类：使用 Python 和深度学习

问题是，很多聚类算法如 [k-means](https://en.wikipedia.org/wiki/K-means_clustering) 和[层次凝聚聚类](https://en.wikipedia.org/wiki/Hierarchical_clustering)，都要求我们提前指定要寻找的聚类数。

对于这个例子，我们知道只有五名足球运动员——但是在现实世界的应用程序中，您可能不知道一个数据集中有多少不同的个体。

因此，我们需要使用一个基于密度或基于图的聚类算法，它不仅可以聚类数据点，还可以根据数据的密度确定聚类的数量。

对于人脸聚类，我推荐两种算法：

1. 具有噪声的应用的基于密度的空间聚类（[DBSCAN](https://en.wikipedia.org/wiki/DBSCAN)）
2. [窃窃私语群集](https://en.wikipedia.org/wiki/Chinese_Whispers_(clustering_method))

我们将在本教程中使用 DBSCAN，因为我们的数据集相对较小。对于真正的大规模数据集，你应该考虑使用中文耳语算法，因为它在时间上是线性的。

DBSCAN 算法的工作原理是将紧密封装在一个 *N* 维空间中的点组合在一起。距离较近的点将被分组到一个聚类中。

DBSCAN 还自然地处理异常值，如果它们落在“最近的邻居”距离很远的低密度区域，就标记它们。

## 使用 DBSCAN 实现面部聚类

让我们继续使用 DBSCAN 实现面部聚类。

打开一个新文件，将其命名为`cluster_faces.py`，并插入以下代码：

```py
# import the necessary packages
from sklearn.cluster import DBSCAN
from imutils import build_montages
import numpy as np
import argparse
import pickle
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-e", "--encodings", required=True,
	help="path to serialized db of facial encodings")
ap.add_argument("-j", "--jobs", type=int, default=-1,
	help="# of parallel jobs to run (-1 will use all CPUs)")
args = vars(ap.parse_args())
```

DBSCAN 内置于 scikit-learn 中。我们在第 2 行导入 DBSCAN 实现。

我们也从第 3 行上的`imutils`导入`build_montages`模块。我们将使用这个函数为每个集群建立一个“人脸蒙太奇”。如果你对图像剪辑感兴趣，一定要看看我之前关于 OpenCV 的[图像剪辑的帖子](https://pyimagesearch.com/2017/05/29/montages-with-opencv/)。

我们的其他进口产品应该对第 4-7 行相当熟悉。

让我们解析两个命令行参数：

- `--encodings`：我们在前面的脚本中生成的编码 pickle 文件的路径。
- `--jobs`：DBSCAN 是多线程的，可以将一个参数传递给包含要运行的并行作业数量的构造函数。值`-1`将使用所有可用的 CPU（也是这个命令行参数的默认值）。

让我们加载面部嵌入数据：

```py
# load the serialized face encodings + bounding box locations from
# disk, then extract the set of encodings to so we can cluster on
# them
print("[INFO] loading encodings...")
data = pickle.loads(open(args["encodings"], "rb").read())
data = np.array(data)
encodings = [d["encoding"] for d in data]
```

在这个街区，我们已经：

- 从磁盘加载面部编码`data`（第 21 行）。
- 将`data`组织成一个 NumPy 数组（第 22 行）。
- 从`data`中提取 128-d `encodings`，将它们放入一个列表中（第 23 行）。

现在我们可以在下一个代码块中聚集`encodings`：

```py
# cluster the embeddings
print("[INFO] clustering...")
clt = DBSCAN(metric="euclidean", n_jobs=args["jobs"])
clt.fit(encodings)

# determine the total number of unique faces found in the dataset
labelIDs = np.unique(clt.labels_)
numUniqueFaces = len(np.where(labelIDs > -1)[0])
print("[INFO] # unique faces: {}".format(numUniqueFaces))
```

为了让对编码进行聚类，我们只需创建一个`DBSCAN`对象，然后在`encodings`本身上`fit`模型（第 27 行和第 28 行）。

没有比这更简单的了！

现在让我们来确定在数据集中找到的独特面孔！

参考第 31 行，`clt.labels_`包含我们数据集中所有人脸的标签 ID（即每个人脸属于哪个聚类）。要找到唯一的面孔/唯一的标签 id，我们只需使用 NumPy 的`unique`函数。结果是一个独特的`labelIDs`列表。

在第 32 行，我们数着`numUniqueFaces`。在`labelIDs`中可能存在值`-1`——该值对应于“离群值”类，其中 128-d 嵌入离任何其他聚类太远而不能添加到它。这种点被称为“异常值”，并且可能值得检查或者基于面部聚类的应用而简单地丢弃。

在我们的例子中，我们在这个计数中排除了负数`labelIDs`，因为我们知道我们的数据集只包含 5 个人的图像。你是否做出这样的假设在很大程度上取决于你的项目。

我们的接下来的三个代码块的目标是在我们的数据集中生成独特的足球/五人制足球运动员的面部蒙太奇。

我们通过循环所有独特的`labelIDs`来开始这个过程：

```py
# loop over the unique face integers
for labelID in labelIDs:
	# find all indexes into the `data` array that belong to the
	# current label ID, then randomly sample a maximum of 25 indexes
	# from the set
	print("[INFO] faces for face ID: {}".format(labelID))
	idxs = np.where(clt.labels_ == labelID)[0]
	idxs = np.random.choice(idxs, size=min(25, len(idxs)),
		replace=False)

	# initialize the list of faces to include in the montage
	faces = []
```

在第 41-43 行中，我们找到当前`labelID`的所有索引，然后随机抽取最多 25 张图像包含在蒙太奇中。

`faces`列表将包括面部图像本身（第 46 行）。我们需要另一个循环来填充这个列表：

```py
	# loop over the sampled indexes
	for i in idxs:
		# load the input image and extract the face ROI
		image = cv2.imread(data[i]["imagePath"])
		(top, right, bottom, left) = data[i]["loc"]
		face = image[top:bottom, left:right]

		# force resize the face ROI to 96x96 and then add it to the
		# faces montage list
		face = cv2.resize(face, (96, 96))
		faces.append(face)
```

我们在第 49 行开始循环我们随机样本中的所有`idxs`。

在循环的第一部分，我们：

- 从磁盘中加载`image`并使用在我们的面部嵌入步骤中找到的边界框坐标提取`face` ROI（第 51-53 行）。
- 将脸部大小调整为固定的 *96×96*（第 57 行），这样我们就可以将它添加到用于可视化每个集群的`faces`蒙太奇（第 58 行）中。

为了完成我们的顶级循环，让我们构建蒙太奇并将其显示到屏幕上：

```py
	# create a montage using 96x96 "tiles" with 5 rows and 5 columns
	montage = build_montages(faces, (96, 96), (5, 5))[0]

	# show the output montage
	title = "Face ID #{}".format(labelID)
	title = "Unknown Faces" if labelID == -1 else title
	cv2.imshow(title, montage)
	cv2.waitKey(0)
```

我们使用 [imutils](https://github.com/jrosebr1/imutils/blob/ad3a7ac220d09a5d1875cd5b0f0720bae60dd572/imutils/convenience.py#L173) 的`build_montages`函数生成包含`faces`（行 61）的 *5×5* 网格的单幅图像`montage`。

从那里，我们`title`窗口（第 64 行和第 65 行），然后在我们的屏幕上显示窗口中的`montage`。

只要 OpenCV 打开的窗口是打开的，你就可以按一个键来显示下一个人脸聚类蒙太奇。

## 人脸聚类结果

请务必使用这篇博文的下载部分来下载运行这个脚本所需的代码和数据。

这个脚本只需要一个[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)——编码文件的路径。要为足球运动员执行面部聚类，只需在终端中输入以下命令：

```py
$ python cluster_faces.py --encodings encodings.pickle
[INFO] loading encodings...
[INFO] clustering...
[INFO] # unique faces: 5
[INFO] faces for face ID: -1
[INFO] faces for face ID: 0
[INFO] faces for face ID: 1
[INFO] faces for face ID: 2
[INFO] faces for face ID: 3
[INFO] faces for face ID: 4
```

识别五个面部聚类类别。-1 的面 ID 包含找到的任何离群值。你会在屏幕上看到集群蒙太奇。要生成下一个面部聚类蒙太奇，只需按一个键（窗口处于焦点状态，以便 OpenCV 的 highgui 模块可以捕获您的按键）。

以下是从我们的 128 维面部嵌入和数据库扫描聚类算法中生成的面部聚类：

[![](img/c08beec5adac1fec0aa8186714e637ca.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/face_clustering_id_0.jpg)

**图 3：** 用 Python 进行人脸聚类对世界杯球员小内马尔的相似人脸进行分组

[![](img/13503dc9fef2d682b10b8de07a1d28eb.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/face_clustering_id_1.jpg)

**图 4：** 在用 Python 脚本运行我们的人脸聚类后，梅西的人脸图像由于相似而被分组在一起。

[![](img/46a5ff09d2145f8793acf33137ceae80.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/face_clustering_id_2.jpg)

**图 5：** 人脸聚类通过 Python 和 face_recognition 库识别出 2018 世界杯球员穆罕默德·萨拉赫的聚类。

[![](img/d19576a1281bd2167e409f2dd34af898.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/face_clustering_id_3.jpg)

**图 6：** 我们的 Python 人脸聚类脚本可以让我们找到相似的人脸图片，识别离群点。在这种情况下，我们发现了 2018 世界杯球员路易斯·苏亚雷斯的类似图片。

[![](img/b803bbe096e8508a846c4e352eda4e2d.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/face_clustering_id_4.jpg)

**图 7：** c 罗是 2018 世界杯足球运动员。克里斯蒂亚诺的所有 25 张照片被我们的 Python 人脸聚类脚本分组在一起。

最后，未知的面孔出现了（它实际上是首先显示的，但我最后在这里提供评论）：

[![](img/4748c896980cf3c03e941f93cd157cf4.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/face_clustering_id_neg_1.jpg)

**图 8：** 这张莱昂内尔·梅西的照片没有被聚类在一起，并作为“未知面孔”呈现，因为它不属于任何其他聚类。我们的 Python 人脸聚类算法在聚类图像方面做得相当好，只有这张人脸照片被错误聚类。

在我们的数据集中的 5 个人的 129 个图像中，只有一个单一人脸没有被分组到现有的聚类中（图 8；莱昂内尔·梅西）。

我们的无监督学习 DBSCAN 方法生成了五组数据。不幸的是，莱昂内尔·梅西的一张照片没有与他的其他照片聚集在一起，但总的来说，这种方法非常有效。

我们今天使用的这种方法可以用于在您自己的应用程序中对人脸进行聚类。

## 摘要

在今天的博文中，你学习了如何使用 Python 和深度学习来执行人脸聚类。

与人脸识别不同，人脸识别是一个监督学习任务，人脸聚类是一个非监督学习任务。

有了人脸识别，我们同时拥有了：

1. 人们的面孔
2. 以及它们的名（即类别标签）

但是在人脸聚类中，我们只有人脸，也没有相应的名字。缺乏名称/类别标签，我们只能利用无监督的学习算法，在这种情况下，聚类技术。

为了将真实的人脸分组，我们选择使用 [DBSCAN 算法](https://en.wikipedia.org/wiki/DBSCAN)。也可以使用其他聚类算法——Davis King（dlib 的创建者）建议使用[中文耳语算法](https://en.wikipedia.org/wiki/Chinese_Whispers_(clustering_method))。

要了解更多关于人脸识别和计算机视觉+人脸应用的信息，请务必参考本系列的前两篇博文：

- [人脸识别用 OpenCV、Python 和深度学习](https://pyimagesearch.com/2018/06/18/face-recognition-with-opencv-python-and-deep-learning/)
- [如何构建自定义人脸识别数据集](https://pyimagesearch.com/2018/06/11/how-to-build-a-custom-face-recognition-dataset/)

我希望你喜欢今天的帖子！

在 PyImageSearch 博客上发布新的博文时，我们会通知您，请在下面的表格中输入您的电子邮件地址！
