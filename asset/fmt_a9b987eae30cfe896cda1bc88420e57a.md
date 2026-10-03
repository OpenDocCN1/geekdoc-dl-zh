
我们的第二个函数`load_face_dataset`，遍历加州理工学院人脸数据集中的所有图像，并对每张图像应用人脸检测：

```py
def load_face_dataset(inputPath, net, minConfidence=0.5,
	minSamples=15):
	# grab the paths to all images in our input directory, extract
	# the name of the person (i.e., class label) from the directory
	# structure, and count the number of example images we have per
	# face
	imagePaths = list(paths.list_images(inputPath))
	names = [p.split(os.path.sep)[-2] for p in imagePaths]
	(names, counts) = np.unique(names, return_counts=True)
	names = names.tolist()

	# initialize lists to store our extracted faces and associated
	# labels
	faces = []
	labels = []

	# loop over the image paths
	for imagePath in imagePaths:
		# load the image from disk and extract the name of the person
		# from the subdirectory structure
		image = cv2.imread(imagePath)
		name = imagePath.split(os.path.sep)[-2]

		# only process images that have a sufficient number of
		# examples belonging to the class
		if counts[names.index(name)] < minSamples:
			continue
```

`load_face_dataset`要求我们将`inputPath`提供给加州理工学院人脸数据集、人脸检测模型（`net`）、正面检测的最小置信度以及每个人脸所需的最小数量的示例图像。

第 46 行获取加州理工学院人脸数据集中所有输入图像的路径，而第 47-49 行从子目录结构中提取个人姓名，并计算与每个人相关联的图像数量。

然后我们循环第 57 行的所有`imagePaths`，从磁盘加载`image`并提取这个人的`name`。

如果这个特定的`name`的图像少于`minSamples`，我们会丢弃该图像，并且在训练我们的面部识别器时*不会*考虑这个人。我们这样做是为了避免类不平衡的问题（处理类不平衡超出了本教程的范围）。

如果通过了`minSamples`测试，我们将继续执行面部检测：

```py
		# perform face detection
		boxes = detect_faces(net, image, minConfidence)

		# loop over the bounding boxes
		for (startX, startY, endX, endY) in boxes:
			# extract the face ROI, resize it, and convert it to
			# grayscale
			faceROI = image[startY:endY, startX:endX]
			faceROI = cv2.resize(faceROI, (47, 62))
			faceROI = cv2.cvtColor(faceROI, cv2.COLOR_BGR2GRAY)

			# update our faces and labels lists
			faces.append(faceROI)
			labels.append(name)

	# convert our faces and labels lists to NumPy arrays
	faces = np.array(faces)
	labels = np.array(labels)

	# return a 2-tuple of the faces and labels
	return (faces, labels)
```

对于每个检测到的人脸，我们提取人脸 ROI，将其调整为固定大小（执行 PCA 时的*要求*），然后将图像从彩色转换为灰度。

得到的一组`faces`和`labels`被返回给调用函数。

**注：** 如果你想了解更多关于这两个函数如何工作的细节，我建议你阅读我之前的指南，关于使用局部二进制模式（LBPs）和 OpenCV 的[人脸识别](https://pyimagesearch.com/2021/05/03/face-recognition-with-local-binary-patterns-lbps-and-opencv/)，其中我详细介绍了`detect_faces`和`load_face_dataset`。

## 用 OpenCV 实现特征脸

现在让我们用 OpenCV 实现用于人脸识别的特征脸！

打开项目目录结构中的`eigenfaces.py`文件，让我们开始编码：

```py
# import the necessary packages
from sklearn.preprocessing import LabelEncoder
from sklearn.decomposition import PCA
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report
from skimage.exposure import rescale_intensity
from pyimagesearch.faces import load_face_dataset
from imutils import build_montages
import numpy as np
import argparse
import imutils
import time
import cv2
import os
```

第 2-15 行导入我们需要的 Python 包。我们主要的进口产品包括：

- `LabelEncoder`：用于将类别标签（即个人姓名）编码为整数而不是字符串（这是利用 OpenCV 的 LBP 人脸识别器的一个要求）
- `PCA`：进行主成分分析
- 我们的支持向量机（SVM）分类器，我们将在数据集的特征脸表示上训练它
- `train_test_split`：从我们的加州理工学院人脸数据集构建一个训练和测试分割
- `rescale_intensity`：用于可视化特征脸表示

我们现在可以转到命令行参数：

```py
# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--input", type=str, required=True,
	help="path to input directory of images")
ap.add_argument("-f", "--face", type=str,
	default="face_detector",
	help="path to face detector model directory")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
ap.add_argument("-n", "--num-components", type=int, default=150,
	help="# of principal components")
ap.add_argument("-v", "--visualize", type=int, default=-1,
	help="whether or not PCA components should be visualized")
args = vars(ap.parse_args())
```

我们的命令行参数包括：

1. `--input`：我们的输入数据集的路径，该数据集包含我们想要训练 LBP 人脸识别器的个人的图像
2. `--face`：OpenCV 深度学习人脸检测器之路
3. `--confidence`：用于过滤弱检测的最小概率
4. `--num-components`：应用 PCA 时主成分的数量（我们稍后将更详细地讨论这个变量）
5. `--visualize`：是否可视化数据的特征脸表示

接下来，让我们从磁盘加载我们的人脸检测模型：

```py
# load our serialized face detector model from disk
print("[INFO] loading face detector model...")
prototxtPath = os.path.sep.join([args["face"], "deploy.prototxt"])
weightsPath = os.path.sep.join([args["face"],
	"res10_300x300_ssd_iter_140000.caffemodel"])
net = cv2.dnn.readNet(prototxtPath, weightsPath)
```

从那里，让我们加载加州理工学院人脸数据集：

```py
# load the CALTECH faces dataset
print("[INFO] loading dataset...")
(faces, labels) = load_face_dataset(args["input"], net,
	minConfidence=0.5, minSamples=20)
print("[INFO] {} images in dataset".format(len(faces)))

# flatten all 2D faces into a 1D list of pixel intensities
pcaFaces = np.array([f.flatten() for f in faces])

# encode the string labels as integers
le = LabelEncoder()
labels = le.fit_transform(labels)

# construct our training and testing split
split = train_test_split(faces, pcaFaces, labels, test_size=0.25,
	stratify=labels, random_state=42)
(origTrain, origTest, trainX, testX, trainY, testY) = split
```

第 41 行和第 42 行从磁盘加载 CALTECH Faces 数据集，产生一个 2 元组：

1. `faces`：来自加州理工人脸数据集的人脸 ROI
2. `labels`：每个面部 ROI 中的个人姓名

请记住，每张脸都是 2D，*M×N* 的图像；然而，为了应用 PCA，我们需要每张脸的 1D 表示。因此，第 46 行将所有的 2D 面展平成像素强度的 1D 列表。

然后我们将`labels`编码为整数而不是字符串。

第 53-55 行然后构建我们的训练和测试分割，使用 75%的数据进行训练，剩下的 25%用于评估。

现在让我们在 1D 人脸列表上执行 PCA：

```py
# compute the PCA (eigenfaces) representation of the data, then
# project the training data onto the eigenfaces subspace
print("[INFO] creating eigenfaces...")
pca = PCA(
	svd_solver="randomized",
	n_components=args["num_components"],
	whiten=True)
start = time.time()
trainX = pca.fit_transform(trainX)
end = time.time()
print("[INFO] computing eigenfaces took {:.4f} seconds".format(
	end - start))
```

这里，我们指出 *N*，初始化`PCA`类时我们要使用的主成分的数量。在我们找到顶部的`--num-components`之后，我们使用它们将原始训练数据投影到特征脸子空间。

现在我们已经执行了 PCA，让我们来看一下主要组件：

```py
# check to see if the PCA components should be visualized
if args["visualize"] > 0:
	# initialize the list of images in the montage
	images = []

	# loop over the first 16 individual components
	for (i, component) in enumerate(pca.components_[:16]):
		# reshape the component to a 2D matrix, then convert the data
		# type to an unsigned 8-bit integer so it can be displayed
		# with OpenCV
		component = component.reshape((62, 47))
		component = rescale_intensity(component, out_range=(0, 255))
		component = np.dstack([component.astype("uint8")] * 3)
		images.append(component)

	# construct the montage for the images
	montage = build_montages(images, (47, 62), (4, 4))[0]

	# show the mean and principal component visualizations
	# show the mean image
	mean = pca.mean_.reshape((62, 47))
	mean = rescale_intensity(mean, out_range=(0, 255)).astype("uint8")
	cv2.imshow("Mean", mean)
	cv2.imshow("Components", montage)
	cv2.waitKey(0)
```

第 71 行检查是否设置了`--visualize`命令行参数，如果设置了，我们初始化一个`images`列表来存储我们的可视化。

从那里，我们循环遍历每个顶部 PCA 组件（第 76 行），将图像重新整形为 *47×62* 像素位图图像（第 80 行），然后将像素强度重新调整到范围 *[0, 255]*（第 81 行）。

为什么我们要为重新缩放操作费心呢？

简单——我们的特征值分解产生实值特征向量，但是为了用 OpenCV 和`cv2.imshow`可视化图像，我们的图像必须是在 *[0, 255]* 范围内的无符号 8 位整数，第 81 行和第 82 行为我们处理这个操作。

然后将结果`component`添加到我们的`images`列表中，以便可视化。

在第 86 行上，我们制造了一个顶级组件`montage`。

然后我们以类似的方式在第 90-94 行显示平均特征向量表示。

考虑到可视化，让我们在特征脸表示上训练我们的 SVM：

```py
# train a classifier on the eigenfaces representation
print("[INFO] training classifier...")
model = SVC(kernel="rbf", C=10.0, gamma=0.001, random_state=42)
model.fit(trainX, trainY)

# evaluate the model
print("[INFO] evaluating model...")
predictions = model.predict(pca.transform(testX))
print(classification_report(testY, predictions,
	target_names=le.classes_))
```

第 98 和 99 行初始化我们的 SVM 并训练它。

然后，我们使用该模型对我们的测试数据进行预测，在进行预测之前，小心地将测试数据投影到特征值子空间*上*。

**这个投影是一个** ***需求***。如果您忘记执行投影，将会发生以下两种情况之一：

1. 您的代码将出错（由于特征向量和 SVM 模型之间的维度不匹配）
2. SVM 将返回无意义分类（因为模型的训练数据被投影到特征脸表示中）

第 104 和 105 行然后显示分类报告，显示我们的特征脸识别模型的准确性。
