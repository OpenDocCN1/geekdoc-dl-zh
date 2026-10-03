
```py
def load_split(path):
	# grab the list of images in the input directory, then initialize
	# the list of data (i.e., images) and class labels
	imagePaths = list(paths.list_images(path))
	data = []
	labels = []

	# loop over the image paths
	for imagePath in imagePaths:
		# extract the class label from the filename
		label = imagePath.split(os.path.sep)[-2]

		# load the input image, convert it to grayscale, and resize
		# it to 200x200 pixels, ignoring aspect ratio
		image = cv2.imread(imagePath)
		image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
		image = cv2.resize(image, (200, 200))

		# threshold the image such that the drawing appears as white
		# on a black background
		image = cv2.threshold(image, 0, 255,
			cv2.THRESH_BINARY_INV | cv2.THRESH_OTSU)[1]

		# quantify the image
		features = quantify_image(image)

		# update the data and labels lists, respectively
		data.append(features)
		labels.append(label)

	# return the data and labels
	return (np.array(data), np.array(labels))
```

`load_split`函数的目标是接受数据集`path`并返回所有特征`data`和相关类`labels`。让我们一步一步地分解它：

- 该函数被定义为在**行 23** 上接受数据集的`path`（波形或螺旋）。
- 从那里我们获取输入`imagePaths`，利用 imutils（**第 26 行**）。
- `data`和`labels`列表都被初始化（**行 27 和 28**）。
- 从那里开始，我们循环所有从第 31 行**开始的`imagePaths`：
  - 每个`label`都是从路径中提取的（**行 33**）。
  - 每个`image`都被加载和预处理（**第 37-44 行**）。阈值处理步骤从输入图像中分割出图画，使图画在*黑色*背景上呈现为*白色*前景。
  - 通过我们的`quantify_image`函数（**第 47 行**）提取特征。
  - `features`和`label`分别被追加到`data`和`labels`列表中（**第 50-51 行**）。
- 最后`data`和`labels`被转换成 NumPy 数组，并在一个元组中方便地返回（**第 54 行**）。

让我们继续[解析我们的命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

```py
# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-d", "--dataset", required=True,
	help="path to input dataset")
ap.add_argument("-t", "--trials", type=int, default=5,
	help="# of trials to run")
args = vars(ap.parse_args())
```

我们的脚本处理两个命令行参数：

- `--dataset`：输入数据集的路径（波浪或螺旋）。
- `--trials`：要运行的试验次数（默认情况下我们运行`5`试验）。

为了准备培训，我们将进行初始化：

```py
# define the path to the training and testing directories
trainingPath = os.path.sep.join([args["dataset"], "training"])
testingPath = os.path.sep.join([args["dataset"], "testing"])

# loading the training and testing data
print("[INFO] loading data...")
(trainX, trainY) = load_split(trainingPath)
(testX, testY) = load_split(testingPath)

# encode the labels as integers
le = LabelEncoder()
trainY = le.fit_transform(trainY)
testY = le.transform(testY)

# initialize our trials dictionary
trials = {}
```

在这里，我们正在构建训练和测试输入目录的路径（**行 65 和 66**）。

从那里，我们通过将每个路径传递到`load_split`（**第 70 行和第 71 行**）来加载我们的训练和测试分割。

我们的`trials`字典在**第 79 行**被初始化（回想一下，默认情况下我们将运行`5`试验）。

让我们现在开始试验：

```py
# loop over the number of trials to run
for i in range(0, args["trials"]):
	# train the model
	print("[INFO] training model {} of {}...".format(i + 1,
		args["trials"]))
	model = RandomForestClassifier(n_estimators=100)
	model.fit(trainX, trainY)

	# make predictions on the testing data and initialize a dictionary
	# to store our computed metrics
	predictions = model.predict(testX)
	metrics = {}

	# compute the confusion matrix and and use it to derive the raw
	# accuracy, sensitivity, and specificity
	cm = confusion_matrix(testY, predictions).flatten()
	(tn, fp, fn, tp) = cm
	metrics["acc"] = (tp + tn) / float(cm.sum())
	metrics["sensitivity"] = tp / float(tp + fn)
	metrics["specificity"] = tn / float(tn + fp)

	# loop over the metrics
	for (k, v) in metrics.items():
		# update the trials dictionary with the list of values for
		# the current metric
		l = trials.get(k, [])
		l.append(v)
		trials[k] = l
```

在第 82 行的**上，我们循环每个试验。在每次试验中，我们：**

- 初始化我们的**随机森林分类器**并训练模型（**第 86 和 87 行**）。关于随机森林的更多信息，包括它们如何在计算机视觉环境中使用，请务必参考 **[*PyImageSearch 大师*](https://pyimagesearch.com/pyimagesearch-gurus/)**。
- 在测试数据上做`predictions`（**行 91**）。
- 计算准确性、敏感性和特异性`metrics`（**第 96-100 行**）。
- 更新我们的`trials`字典（**第 103-108 行**）。

循环查看我们的每个指标，我们将打印统计信息：

```py
# loop over our metrics
for metric in ("acc", "sensitivity", "specificity"):
	# grab the list of values for the current metric, then compute
	# the mean and standard deviation
	values = trials[metric]
	mean = np.mean(values)
	std = np.std(values)

	# show the computed metrics for the statistic
	print(metric)
	print("=" * len(metric))
	print("u={:.4f}, o={:.4f}".format(mean, std))
	print("")
```

在第 111 行的**上，我们循环遍历每个`metric`。**

然后我们继续从`trials`（**线 114**）中抓取`values`。

使用`values`，计算每个指标的平均值和标准偏差（**第 115 和 116 行**）。

从那里，统计数据显示在终端中。

现在是视觉盛宴——我们将创建一个蒙太奇，以便我们可以直观地分享我们的工作：

```py
# randomly select a few images and then initialize the output images
# for the montage
testingPaths = list(paths.list_images(testingPath))
idxs = np.arange(0, len(testingPaths))
idxs = np.random.choice(idxs, size=(25,), replace=False)
images = []

# loop over the testing samples
for i in idxs:
	# load the testing image, clone it, and resize it
	image = cv2.imread(testingPaths[i])
	output = image.copy()
	output = cv2.resize(output, (128, 128))

	# pre-process the image in the same manner we did earlier
	image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
	image = cv2.resize(image, (200, 200))
	image = cv2.threshold(image, 0, 255,
		cv2.THRESH_BINARY_INV | cv2.THRESH_OTSU)[1]
```

首先，我们从测试集中随机抽取图像样本（**第 126-128 行**）。

我们的`images`列表将保存每个波浪或螺旋图像以及通过 OpenCV 绘图函数添加的注释（**第 129 行**）。

我们继续循环第 132 行**上的随机图像索引。**

在循环内部，每个图像以与训练期间相同的方式处理（**行 134-142**）。

接下来，我们将使用新的 **HOG +基于随机森林的分类器**自动对图像进行分类，并添加颜色编码注释：

```py
	# quantify the image and make predictions based on the extracted
	# features using the last trained Random Forest
	features = quantify_image(image)
	preds = model.predict([features])
	label = le.inverse_transform(preds)[0]

	# draw the colored class label on the output image and add it to
	# the set of output images
	color = (0, 255, 0) if label == "healthy" else (0, 0, 255)
	cv2.putText(output, label, (3, 20), cv2.FONT_HERSHEY_SIMPLEX, 0.5,
		color, 2)
	images.append(output)

# create a montage using 128x128 "tiles" with 5 rows and 5 columns
montage = build_montages(images, (128, 128), (5, 5))[0]

# show the output montage
cv2.imshow("Output", montage)
cv2.waitKey(0)
```

每个`image`用猪`features`（**线 146**）量化。

然后通过这些`features`到`model.predict`（**行 147 和 148**）对图像进行分类。

等级标签用颜色`green`表示【健康】和`red`否则（**线 152**）。标签绘制在图像的左上角（**行 153 和 154**）。

每个`output`图像然后被添加到一个`images`列表中（**第 155 行**），这样我们就可以开发一个`montage`（**第 158 行**）。你可以了解更多关于用 OpenCV 创建 [*蒙太奇。*](https://pyimagesearch.com/2017/05/29/montages-with-opencv/)

然后通过**线 161** 显示`montage`，直到按下一个键。

### 训练帕金森检测器模型

[![](img/df9811c07d36c3366c5b04964a46edd2.png)](https://pyimagesearch.com/wp-content/uploads/2019/04/detect_parkinsons_opencv_results.jpg)

**Figure 4:** Using Python, OpenCV, and machine learning (Random Forests), we have classified Parkinson’s patients using their hand-drawn spirals with 83.33% accuracy.

让我们来测试一下我们的帕金森病检测器吧！

使用本教程的 ***“下载”*** 部分下载源代码和数据集。

从那里，导航到您下载的位置。zip 文件，将其解压缩，然后**执行下面的命令来训练我们的“wave”模型：**

```py
$ python detect_parkinsons.py --dataset dataset/wave
[INFO] loading data...
[INFO] training model 1 of 5...
[INFO] training model 2 of 5...
[INFO] training model 3 of 5...
[INFO] training model 4 of 5...
[INFO] training model 5 of 5...
acc
===
u=0.7133, o=0.0452

sensitivity
===========
u=0.6933, o=0.0998

specificity
===========
u=0.7333, o=0.0730
```

检查我们的输出，你会看到我们在测试集上获得了 **71.33%的分类准确率**，灵敏度 **69.33%**（真阳性率），特异性**73.33%**（真阴性率）。

很重要的一点是，我们要衡量灵敏度和特异性，因为：

1. **灵敏度**测量也被预测为*阳性*的*真阳性*。
2. **特异性**测量也被预测为*阴性*的*真阴性*。

**机器学习模型，*尤其是*医疗领域的机器学习模型，在平衡真阳性和真阴性时需要格外小心：**

- 我们不想把某人归类为*【非帕金森】*，而事实上他们是帕金森阳性。
- 同样，我们不想将某人归类为*【帕金森阳性】*，而事实上他们并没有患病。

**现在让我们在“螺旋”图上训练我们的模型：**
