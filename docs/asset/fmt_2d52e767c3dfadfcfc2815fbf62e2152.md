
```py
# import the necessary packages
from imutils import paths
import numpy as np
import argparse
import imutils
import pickle
import cv2
import os

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--dataset", required=True,
	help="path to input directory of faces + images")
ap.add_argument("-e", "--embeddings", required=True,
	help="path to output serialized db of facial embeddings")
ap.add_argument("-d", "--detector", required=True,
	help="path to OpenCV's deep learning face detector")
ap.add_argument("-m", "--embedding-model", required=True,
	help="path to OpenCV's deep learning face embedding model")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
args = vars(ap.parse_args())
```

第 2-8 行导入提取人脸嵌入所需的包。

第 11-22 行解析五个[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

- `--dataset`：人脸图像输入数据集的路径。
- `--embeddings`：输出嵌入文件的路径。我们的脚本将计算面部嵌入，我们将序列化到磁盘。
- `--detector`：OpenCV 基于 Caffe 的深度学习人脸检测器的路径，用于实际*定位*图像中的人脸。
- `--embedding-model`：OpenCV 深度学习火炬嵌入模型的路径。这个模型将允许我们*提取*一个 128-D 的面部嵌入向量。
- `--confidence`：筛选周人脸检测的可选阈值。

我们现在准备好**加载我们的面部*检测器*和面部*嵌入器***：

```py
# load our serialized face detector from disk
print("[INFO] loading face detector...")
protoPath = os.path.sep.join([args["detector"], "deploy.prototxt"])
modelPath = os.path.sep.join([args["detector"],
	"res10_300x300_ssd_iter_140000.caffemodel"])
detector = cv2.dnn.readNetFromCaffe(protoPath, modelPath)
detector.setPreferableTarget(cv2.dnn.DNN_TARGET_MYRIAD)

# load our serialized face embedding model from disk and set the
# preferable target to MYRIAD
print("[INFO] loading face recognizer...")
embedder = cv2.dnn.readNetFromTorch(args["embedding_model"])
embedder.setPreferableTarget(cv2.dnn.DNN_TARGET_MYRIAD)
```

这里我们加载人脸检测器和嵌入器：

- `detector`：通过线 26-29 加载。我们使用基于 Caffe 的 DL 人脸检测器来定位图像中的人脸。
- `embedder`：装在 33 线上。这个模型是基于 Torch 的，负责*通过深度学习特征提取提取*面部嵌入。

注意，我们使用各自的`cv2.dnn`函数来加载两个独立的模型。`dnn`模块由英特尔 OpenVINO 开发人员优化。

正如你在行 30 和行 36 看到的，我们调用`setPreferableTarget`并传递无数常量设置。这些调用确保 Movidius 神经计算棒将为我们进行深度学习。

接下来，让我们获取图像路径并执行初始化：

```py
# grab the paths to the input images in our dataset
print("[INFO] quantifying faces...")
imagePaths = list(paths.list_images(args["dataset"]))

# initialize our lists of extracted facial embeddings and
# corresponding people names
knownEmbeddings = []
knownNames = []

# initialize the total number of faces processed
total = 0
```

建立在第 40 行上的`imagePaths`列表包含数据集中每个图像的路径。`imutils`功能，`paths.list_images`自动遍历目录树，找到所有图像路径。

我们的嵌入和相应的名称将保存在两个列表中：(1) `knownEmbeddings`，和 (2) `knownNames`（第 44 行和第 45 行）。

我们还将记录我们已经处理了多少张脸的`total`变量（第 48 行）。

让我们开始在`imagePaths`上循环——这个循环将负责从每个图像中找到的人脸中提取嵌入：

```py
# loop over the image paths
for (i, imagePath) in enumerate(imagePaths):
	# extract the person name from the image path
	print("[INFO] processing image {}/{}".format(i + 1,
		len(imagePaths)))
	name = imagePath.split(os.path.sep)[-2]

	# load the image, resize it to have a width of 600 pixels (while
	# maintaining the aspect ratio), and then grab the image
	# dimensions
	image = cv2.imread(imagePath)
	image = imutils.resize(image, width=600)
	(h, w) = image.shape[:2]
```

我们开始在线 51 的`imagePaths`上循环。

首先，我们从路径中提取人名（Line 55）。为了解释其工作原理，请考虑 Python shell 中的以下示例：

```py
$ python
>>> from imutils import paths
>>> import os
>>> datasetPath = "../datasets/face_recognition_dataset"
>>> imagePaths = list(paths.list_images(datasetPath))
>>> imagePath = imagePaths[0]
>>> imagePath
'dataset/adrian/00004.jpg'
>>> imagePath.split(os.path.sep)
['dataset', 'adrian', '00004.jpg']
>>> imagePath.split(os.path.sep)[-2]
'adrian'
>>>
```

请注意，通过使用`imagePath.split`并提供拆分字符（操作系统路径分隔符——Unix 上的“`/`”和非 Unix 系统上的“`\`”），该函数生成了一个文件夹/文件名（字符串）列表，这些名称沿着目录树向下排列。我们获取倒数第二个索引，即人名，在本例中是`adrian`。

最后，我们通过加载`image`并将其调整到已知的宽度（第 60 行和第 61 行）来结束上面的代码块。

让我们检测和定位人脸：

```py
	# construct a blob from the image
	imageBlob = cv2.dnn.blobFromImage(
		cv2.resize(image, (300, 300)), 1.0, (300, 300),
		(104.0, 177.0, 123.0), swapRB=False, crop=False)

	# apply OpenCV's deep learning-based face detector to localize
	# faces in the input image
	detector.setInput(imageBlob)
	detections = detector.forward()
```

在的第 65-67 行，我们构造了一个`blob`。blob 将图像打包成与 OpenCV 的`dnn`模块兼容的数据结构。要了解这个过程的更多信息，请阅读 [*深度学习：OpenCV 的 blobFromImage 如何工作*](https://pyimagesearch.com/2017/11/06/deep-learning-opencvs-blobfromimage-works/) 。

从那里，我们通过让`imageBlob`通过检测器网络（线 71 和 72）来检测图像中的人脸。

现在，让我们来处理`detections`：

```py
	# ensure at least one face was found
	if len(detections) > 0:
		# we're making the assumption that each image has only ONE
		# face, so find the bounding box with the largest probability
		j = np.argmax(detections[0, 0, :, 2])
		confidence = detections[0, 0, j, 2]

		# ensure that the detection with the largest probability also
		# means our minimum probability test (thus helping filter out
		# weak detection)
		if confidence > args["confidence"]:
			# compute the (x, y)-coordinates of the bounding box for
			# the face
			box = detections[0, 0, j, 3:7] * np.array([w, h, w, h])
			(startX, startY, endX, endY) = box.astype("int")

			# extract the face ROI and grab the ROI dimensions
			face = image[startY:endY, startX:endX]
			(fH, fW) = face.shape[:2]

			# ensure the face width and height are sufficiently large
			if fW < 20 or fH < 20:
				continue
```

`detections`列表包含概率和边界框坐标来定位图像中的人脸。假设我们至少有一个检测，我们将进入`if`-语句的主体（第 75 行）。

我们假设图像中只有*一张*人脸，因此我们提取具有最高`confidence`的检测，并检查以确保置信度满足用于过滤弱检测的最小概率阈值（第 78-84 行）。

当我们达到阈值时，我们提取面部 ROI 并抓取/检查尺寸以确保面部 ROI 足够大（第 87-96 行）。

从那里，我们将利用我们的`embedder` CNN 和**提取人脸嵌入**：

```py
			# construct a blob for the face ROI, then pass the blob
			# through our face embedding model to obtain the 128-d
			# quantification of the face
			faceBlob = cv2.dnn.blobFromImage(face, 1.0 / 255,
				(96, 96), (0, 0, 0), swapRB=True, crop=False)
			embedder.setInput(faceBlob)
			vec = embedder.forward()

			# add the name of the person + corresponding face
			# embedding to their respective lists
			knownNames.append(name)
			knownEmbeddings.append(vec.flatten())
			total += 1
```

我们构建另一个斑点，这一次是从脸部 ROI（*而不是像我们之前做的那样*整个图像）在线 101 和 102 上。

随后，我们将`faceBlob`通过`embedder` CNN（行 103 和 104）。这会生成一个 128 维的矢量（`vec`）来量化面部。我们将利用这些数据，通过机器学习来识别新面孔。

然后我们简单地将`name`和嵌入`vec`分别添加到`knownNames`和`knownEmbeddings`（第 108 行和第 109 行）。

我们也不能忘记我们设置的用于跟踪`total`张面孔数量的变量——我们继续增加行 110 的值。

我们继续这个循环遍历图像、检测人脸以及为数据集中的每个图像提取人脸嵌入的过程。

当循环结束时，剩下的就是将数据转储到磁盘：

```py
# dump the facial embeddings + names to disk
print("[INFO] serializing {} encodings...".format(total))
data = {"embeddings": knownEmbeddings, "names": knownNames}
f = open(args["embeddings"], "wb")
f.write(pickle.dumps(data))
f.close()
```

我们将名称和嵌入数据添加到字典中，然后在第 113-117 行将它序列化到 pickle 文件中。

此时，我们已经准备好**通过执行我们的脚本**来提取嵌入。在运行嵌入脚本之前，确保您的`openvino`环境和附加环境变量已经设置，如果您在上一节中没有这样做的话。这里有一个最快的方法来提醒你：

```py
$ source ~/start_openvino.sh
Starting Python 3.7 with OpenCV-OpenVINO 4.1.1 bindings...
$ source setup.sh
```

在那里，打开一个终端，执行以下命令，用 OpenCV 和 Movidius 计算人脸嵌入：

```py
$ python extract_embeddings.py \
	--dataset dataset \
	--embeddings output/embeddings.pickle \
	--detector face_detection_model \
	--embedding-model face_embedding_model/openface_nn4.small2.v1.t7
[INFO] loading face detector...
[INFO] loading face recognizer...
[INFO] quantifying faces...
[INFO] processing image 1/120
[INFO] processing image 2/120
[INFO] processing image 3/120
[INFO] processing image 4/120
[INFO] processing image 5/120
...
[INFO] processing image 116/120
[INFO] processing image 117/120
[INFO] processing image 118/120
[INFO] processing image 119/120
[INFO] processing image 120/120
[INFO] serializing 116 encodings...
```

此过程在 RPi 4B 上用**57 秒**完成，NCS2 插入 USB 3.0 端口。在加载模型时，您可能会注意到开始时的延迟。从那里开始，每幅图像将会被快速处理。
