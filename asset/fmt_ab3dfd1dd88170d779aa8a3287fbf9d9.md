
# 使用 OpenCV 进行整体嵌套边缘检测（HED）

## 运行图像检测示例

首先，让我们通过命令行运行图像边缘检测脚本：

```py
$ python detect_edges_image.py --edge-detector hed_model --image images/guitar.jpg
[INFO] loading edge detector...
[INFO] performing Canny edge detection...
[INFO] performing holistically-nested edge detection...
```

[![](img/97af3a1a1971ee1d08c1d76a997fdd59.png)](https://pyimagesearch.com/wp-content/uploads/2019/03/holistically_nested_edge_detection_guitar.png)

**Figure 3:** 我在办公室弹吉他的照片（*左*）。Canny 边缘检测结果（*中*）。整体嵌套边缘检测结果（*右*）。

在上面的**图 3** 中，我们可以看到我弹吉他的例子。使用 Canny 边缘检测器，会有许多由地毯纹理和图案引起的“噪声”——相反，HED 没有这样的噪声。

此外，HED 在捕捉我的衬衫、牛仔裤（包括牛仔裤上的洞）和吉他的对象边界方面做得更好。

让我们做最后一个图像示例：

```py
$ python detect_edges_image.py --edge-detector hed_model --image images/janie.jpg
[INFO] loading edge detector...
[INFO] performing Canny edge detection...
[INFO] performing holistically-nested edge detection...
```

[![](img/020704490b84e3536bc99ce32a6f8825.png)](https://pyimagesearch.com/wp-content/uploads/2019/03/holistically_nested_edge_detection_janie.png)

**Figure 4:** 我的比格犬 Janie，使用 OpenCV 和深度学习进行 Canny 和整体嵌套边缘检测（HED）。

这幅图像中有两个物体：（1）Janie，一只狗，和（2）她身后的椅子。

Canny 边缘检测器（*中*）在突出椅子的轮廓方面做得很好，但不能正确地捕捉到狗的对象边界，主要是因为她的外套中的亮/暗和暗/亮过渡。

HED（*右*）更容易捕捉到 Janie 的整个轮廓。

## 视频中整体嵌套的边缘检测

我们已经用 OpenCV 对图像应用了整体嵌套边缘检测——对视频也可以这样做吗？

让我们找出答案。

打开`detect_edges_video.py`文件并插入以下代码：

```py
# import the necessary packages
from imutils.video import VideoStream
import argparse
import imutils
import time
import cv2
import os

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-d", "--edge-detector", type=str, required=True,
	help="path to OpenCV's deep learning edge detector")
ap.add_argument("-i", "--input", type=str,
	help="path to optional input video (webcam will be used otherwise)")
args = vars(ap.parse_args())
```

我们的视频脚本需要三个额外的导入：

* `VideoStream`：从网络摄像头、视频文件或其他输入源读取帧。
* `imutils`：我在 [GitHub](https://github.com/jrosebr1/imutils) 和 [PyPi](https://pypi.org/project/imutils/) 上提供的便利功能包。我们正在使用我的`resize`函数。
* `time`：该模块允许我们发出睡眠命令，以允许我们的视频流建立并“预热”。

第 10-15 行上的两个命令行参数非常相似：

* `--edge-detector`：OpenCV 的 HED 边缘检测器之路。
* `--input`：输入视频文件的*可选*路径。如果没有提供路径，将使用网络摄像头。

我们的`CropLayer`类与我们之前定义的相同：

```py
class CropLayer(object):
	def __init__(self, params, blobs):
		# initialize our starting and ending (x, y)-coordinates of
		# the crop
		self.startX = 0
		self.startY = 0
		self.endX = 0
		self.endY = 0

	def getMemoryShapes(self, inputs):
		# the crop layer will receive two inputs -- we need to crop
		# the first input blob to match the shape of the second one,
		# keeping the batch size and number of channels
		(inputShape, targetShape) = (inputs[0], inputs[1])
		(batchSize, numChannels) = (inputShape[0], inputShape[1])
		(H, W) = (targetShape[2], targetShape[3])

		# compute the starting and ending crop coordinates
		self.startX = int((inputShape[3] - targetShape[3]) / 2)
		self.startY = int((inputShape[2] - targetShape[2]) / 2)
		self.endX = self.startX + W
		self.endY = self.startY + H

		# return the shape of the volume (we'll perform the actual
		# crop during the forward pass
		return [[batchSize, numChannels, H, W]]

	def forward(self, inputs):
		# use the derived (x, y)-coordinates to perform the crop
		return [inputs[0][:, :, self.startY:self.endY,
				self.startX:self.endX]]
```

在定义了我们的*相同的*`CropLayer`类之后，我们将继续初始化我们的视频流和 HED 模型：

```py
# initialize a boolean used to indicate if either a webcam or input
# video is being used
webcam = not args.get("input", False)

# if a video path was not supplied, grab a reference to the webcam
if webcam:
	print("[INFO] starting video stream...")
	vs = VideoStream(src=0).start()
	time.sleep(2.0)

# otherwise, grab a reference to the video file
else:
	print("[INFO] opening video file...")
	vs = cv2.VideoCapture(args["input"])

# load our serialized edge detector from disk
print("[INFO] loading edge detector...")
protoPath = os.path.sep.join([args["edge_detector"],
	"deploy.prototxt"])
modelPath = os.path.sep.join([args["edge_detector"],
	"hed_pretrained_bsds.caffemodel"])
net = cv2.dnn.readNetFromCaffe(protoPath, modelPath)

# register our new layer with the model
cv2.dnn_registerLayer("Crop", CropLayer)
```

无论我们选择使用我们的`webcam`还是一个视频文件，脚本都将动态地为这两者工作（**第 51-62 行**）。

我们的 HED 模型被加载，`CropLayer`被注册在**第 65-73 行**。

让我们循环获取帧并应用边缘检测！

```py
# loop over frames from the video stream
while True:
	# grab the next frame and handle if we are reading from either
	# VideoCapture or VideoStream
	frame = vs.read()
	frame = frame if webcam else frame[1]

	# if we are viewing a video and we did not grab a frame then we
	# have reached the end of the video
	if not webcam and frame is None:
		break

	# resize the frame and grab its dimensions
	frame = imutils.resize(frame, width=500)
	(H, W) = frame.shape[:2]
```

我们开始在第 76-80 行的**帧上循环**。如果我们到达一个视频文件的结尾（当一帧是`None`时就会发生），我们将从循环中断开（**第 84 行和第 85 行**）。

第 88 行和第 89 行调整我们的框架大小，使其宽度为 500 像素。然后，我们在调整大小后获取框架的尺寸。

现在，让我们像在之前的脚本中一样处理帧*和*：

```py
	# convert the frame to grayscale, blur it, and perform Canny
	# edge detection
	gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
	blurred = cv2.GaussianBlur(gray, (5, 5), 0)
	canny = cv2.Canny(blurred, 30, 150)

	# construct a blob out of the input frame for the Holistically-Nested
	# Edge Detector, set the blob, and perform a forward pass to
	# compute the edges
	blob = cv2.dnn.blobFromImage(frame, scalefactor=1.0, size=(W, H),
		mean=(104.00698793, 116.66876762, 122.67891434),
		swapRB=False, crop=False)
	net.setInput(blob)
	hed = net.forward()
	hed = cv2.resize(hed[0, 0], (W, H))
	hed = (255 * hed).astype("uint8")
```

在输入帧上计算 Canny 边缘检测（**第 93-95 行**）和 HED 边缘检测（**第 100-106 行**）。

从那里，我们将显示边缘检测结果：

```py
	# show the output edge detection results for Canny and
	# Holistically-Nested Edge Detection
	cv2.imshow("Frame", frame)
	cv2.imshow("Canny", canny)
	cv2.imshow("HED", hed)
	key = cv2.waitKey(1) & 0xFF

	# if the `q` key was pressed, break from the loop
	if key == ord("q"):
		break

# if we are using a webcam, stop the camera video stream
if webcam:
	vs.stop()

# otherwise, release the video file pointer
else:
	vs.release()

# close any open windows
cv2.destroyAllWindows()
```

我们的三个输出帧显示在**第 110-112 行**：（1）原始的、调整大小的帧，（2）Canny 边缘检测结果，以及（3）HED 结果。

按键通过**第 113 行**捕获。如果按下`"q"`，我们将中断循环并清理（**第 116-128 行**）。

## 视频和 HED 结果

那么，如何使用 OpenCV 实时执行整体嵌套边缘检测呢？

让我们找出答案。

请务必使用这篇博文的 ***【下载】*** 部分下载源代码和 HED 模型。

从那里，打开一个终端并执行以下命令：

```py
$ python detect_edges_video.py --edge-detector hed_model
[INFO] starting video stream...
[INFO] loading edge detector...
```

![](img/80a95a38c259e508aab5e134f1f19e10.png)

在上面简短的 GIF 演示中，你可以看到 HED 模型的演示。

请特别注意，当使用 Canny 边缘检测器时，背景中的灯边界是如何完全丢失的；然而，当使用 HED 时，边界被保留。

在性能方面，我在收集上面的演示时使用的是我的 3Ghz 英特尔至强 W 处理器。我们使用 HED 模型在 CPU 上获得了接近实时的性能。

要获得真正的实时性能，您需要利用 GPU。但是，请记住，OpenCV 的`dnn`模块的 GPU 支持特别有限（具体来说，目前不支持 NVIDIA GPUs）。

与此同时，如果您需要实时性能，您可以考虑使用 Caffe + Python 绑定。

## 摘要

在本教程中，您学习了如何使用 OpenCV 和深度学习来执行整体嵌套边缘检测（HED）。

与 Canny 边缘检测器不同，Canny 边缘检测器需要预处理步骤、手动调整参数，并且通常在使用不同照明条件捕获的图像上表现不佳，整体嵌套边缘检测寻求创建一个*端到端*深度学习边缘检测器。

正如我们的结果显示，HED 产生的输出边缘图比简单的 Canny 边缘检测器更好地保留了对象边界。整体嵌套边缘检测可以在环境和光照条件潜在地未知或简单地不可控的应用中潜在地替代 Canny 边缘检测。

不利的一面是，HED 的计算成本比 Canny 高得多。Canny 边缘检测器可以在 CPU 上超实时运行；然而，HED 的实时性能需要 GPU。

我希望你喜欢今天的帖子！

**要下载本指南的源代码，并在 PyImageSearch 上发布未来教程时得到通知，*只需在下表中输入您的电子邮件地址！***
