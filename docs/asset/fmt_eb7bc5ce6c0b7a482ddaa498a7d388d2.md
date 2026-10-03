
**Figure 6:** Facial recognition with OpenCV has determined that this person is “unknown”.

第三个图像是一个“未知”人的例子，实际上是来自 [*《美国惊魂记》*](https://www.imdb.com/title/tt0144084/) 的 Patrick Bateman 相信我，这不是你想在你的图像或视频流中看到的人！

### 额外收获：在视频流中识别人脸

作为奖励，我决定在视频流中包含一个专门用于 OpenCV 人脸识别的部分！

实际的管道本身与识别图像中的人脸几乎相同，只有一些更新，我们将一路回顾。

打开`recognize_video.py`文件，让我们开始吧：

```py
# import the necessary packages
from imutils.video import VideoStream
from imutils.video import FPS
import numpy as np
import argparse
import imutils
import pickle
import time
import cv2
import os

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-d", "--detector", required=True,
	help="path to OpenCV's deep learning face detector")
ap.add_argument("-m", "--embedding-model", required=True,
	help="path to OpenCV's deep learning face embedding model")
ap.add_argument("-r", "--recognizer", required=True,
	help="path to model trained to recognize faces")
ap.add_argument("-l", "--le", required=True,
	help="path to label encoder")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
args = vars(ap.parse_args())
```

我们的导入与上面的**步骤#3** 部分相同，除了**线 2 和 3** 处我们使用了`imutils.video`模块。我们将使用`VideoStream`从相机中捕捉帧，使用`FPS`计算每秒帧数。

命令行参数也是一样的，只是我们没有通过命令行传递静态图像的路径。相反，我们将获取对我们的网络摄像头的引用，然后处理视频。如果您需要查看参数，请参考**步骤 3**。

我们的三个型号和标签编码器在这里加载：

```py
# load our serialized face detector from disk
print("[INFO] loading face detector...")
protoPath = os.path.sep.join([args["detector"], "deploy.prototxt"])
modelPath = os.path.sep.join([args["detector"],
	"res10_300x300_ssd_iter_140000.caffemodel"])
detector = cv2.dnn.readNetFromCaffe(protoPath, modelPath)

# load our serialized face embedding model from disk
print("[INFO] loading face recognizer...")
embedder = cv2.dnn.readNetFromTorch(args["embedding_model"])

# load the actual face recognition model along with the label encoder
recognizer = pickle.loads(open(args["recognizer"], "rb").read())
le = pickle.loads(open(args["le"], "rb").read())
```

这里我们加载人脸`detector`，人脸`embedder`模型，人脸`recognizer`模型（线性 SVM），以及标签编码器。

同样，如果您对三种型号或标签编码器感到困惑，请务必参考**步骤#3**。

让我们初始化视频流并开始处理帧：

```py
# initialize the video stream, then allow the camera sensor to warm up
print("[INFO] starting video stream...")
vs = VideoStream(src=0).start()
time.sleep(2.0)

# start the FPS throughput estimator
fps = FPS().start()

# loop over frames from the video file stream
while True:
	# grab the frame from the threaded video stream
	frame = vs.read()

	# resize the frame to have a width of 600 pixels (while
	# maintaining the aspect ratio), and then grab the image
	# dimensions
	frame = imutils.resize(frame, width=600)
	(h, w) = frame.shape[:2]

	# construct a blob from the image
	imageBlob = cv2.dnn.blobFromImage(
		cv2.resize(frame, (300, 300)), 1.0, (300, 300),
		(104.0, 177.0, 123.0), swapRB=False, crop=False)

	# apply OpenCV's deep learning-based face detector to localize
	# faces in the input image
	detector.setInput(imageBlob)
	detections = detector.forward()
```

我们的`VideoStream`对象在**行 43** 初始化并启动。我们等待摄像机传感器在**线 44** 上预热。

我们还初始化我们的每秒帧数计数器（**行 47**）并开始在**行 50** 的帧上循环。我们从**线 52** 上的网络摄像头抓取一个`frame`。

从这里开始，一切都与第三步相同。我们`resize`帧（**L** **ine 57**），然后我们从帧中构造一个斑点+检测人脸的位置（**行 61-68**）。

现在我们来处理检测结果：

```py
	# loop over the detections
	for i in range(0, detections.shape[2]):
		# extract the confidence (i.e., probability) associated with
		# the prediction
		confidence = detections[0, 0, i, 2]

		# filter out weak detections
		if confidence > args["confidence"]:
			# compute the (x, y)-coordinates of the bounding box for
			# the face
			box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
			(startX, startY, endX, endY) = box.astype("int")

			# extract the face ROI
			face = frame[startY:endY, startX:endX]
			(fH, fW) = face.shape[:2]

			# ensure the face width and height are sufficiently large
			if fW < 20 or fH < 20:
				continue
```

就像上一节一样，我们开始循环遍历`detections`并过滤掉弱的（**第 71-77 行**）。然后，我们提取`face` ROI，并确保空间维度足够大，足以进行下一步操作（**第 84-89 行**）。

现在是时候执行 OpenCV 人脸识别了：

```py
			# construct a blob for the face ROI, then pass the blob
			# through our face embedding model to obtain the 128-d
			# quantification of the face
			faceBlob = cv2.dnn.blobFromImage(face, 1.0 / 255,
				(96, 96), (0, 0, 0), swapRB=True, crop=False)
			embedder.setInput(faceBlob)
			vec = embedder.forward()

			# perform classification to recognize the face
			preds = recognizer.predict_proba(vec)[0]
			j = np.argmax(preds)
			proba = preds[j]
			name = le.classes_[j]

			# draw the bounding box of the face along with the
			# associated probability
			text = "{}: {:.2f}%".format(name, proba * 100)
			y = startY - 10 if startY - 10 > 10 else startY + 10
			cv2.rectangle(frame, (startX, startY), (endX, endY),
				(0, 0, 255), 2)
			cv2.putText(frame, text, (startX, y),
				cv2.FONT_HERSHEY_SIMPLEX, 0.45, (0, 0, 255), 2)

	# update the FPS counter
	fps.update()
```

在这里我们：

*   构建`faceBlob`（**第 94 和 95 行**）并通过深度学习计算面部嵌入（**第 96 和 97 行**）。
*   在计算概率的同时识别出最有可能的`name`（**第 100-103 行**）。
*   围绕人脸和人物的`name` +概率（**第 107-112 行**）画一个边界框。

我们的`fps`计数器在**行 115** 更新。

让我们显示结果并清理：

```py
	# show the output frame
	cv2.imshow("Frame", frame)
	key = cv2.waitKey(1) & 0xFF

	# if the `q` key was pressed, break from the loop
	if key == ord("q"):
		break

# stop the timer and display FPS information
fps.stop()
print("[INFO] elasped time: {:.2f}".format(fps.elapsed()))
print("[INFO] approx. FPS: {:.2f}".format(fps.fps()))

# do a bit of cleanup
cv2.destroyAllWindows()
vs.stop()
```

为了结束脚本，我们：

*   显示带注释的`frame`（**第 118 行**）并等待按下“q”键，此时我们将退出循环（**第 119-123 行**）。
*   停止我们的`fps`计数器并在终端中打印统计数据（**第 126-128 行**）。
*   通过关闭窗口和释放指针（**行 131 和 132**）进行清理。

要在视频流上执行我们的 OpenCV 人脸识别管道，打开一个终端并执行以下命令：

```py
$ python recognize_video.py --detector face_detection_model \
	--embedding-model openface_nn4.small2.v1.t7 \
	--recognizer output/recognizer.pickle \
	--le output/le.pickle
[INFO] loading face detector...
[INFO] loading face recognizer...
[INFO] starting video stream...
[INFO] elasped time: 12.52
[INFO] approx. FPS: 16.13
```

如你所见，我们的人脸检测器正在工作！我们的 OpenCV 人脸识别管道在我的 iMac 上也获得了大约 16 FPS。在我的 MacBook Pro 上，我获得了大约 14 FPS 的吞吐速率。

### 缺点、局限性以及如何获得更高的人脸识别准确率

[![](img/118c49edbcc4d2a1094433e4760cbb84.png)](https://pyimagesearch.com/wp-content/uploads/2018/09/opencv_face_reco_misclassification.jpg)

**Figure 8:** All face recognition systems are error-prone. There will never be a 100% accurate face recognition system.

不可避免地，您会遇到 OpenCV 无法正确识别人脸的情况。

在这种情况下你会怎么做？

以及如何提高自己的 OpenCV 人脸识别准确率？在这一节中，我将详细介绍一些建议的方法来提高面部识别管道的准确性

#### 你可能需要更多的数据

[![](img/ecd97d08b1e6087f836a2d2e736dd9bb.png)](https://pyimagesearch.com/wp-content/uploads/2018/09/opencv_face_reco_more_data.jpg)

**Figure 9:** Most people aren’t training their OpenCV face recognition models with enough data. ([image source](http://chenlab.ece.cornell.edu/projects/KinshipVerification/))

我的第一个建议可能是最明显的一个，但它值得分享。

在我之前的关于人脸识别的教程中，一些 PyImageSearch 的读者问为什么他们的人脸识别准确率很低，并且人脸被错误分类——对话是这样的（转述）：

> **他们：**嗨 Adrian，我正在尝试对我同学的人脸数据集进行人脸识别，但准确率真的很低。如何提高人脸识别的准确率？
>
> **我：**你一个人有多少张人脸图像？
>
> **他们：**只有一两个。
>
> **我：**收集更多数据。

我得到的印象是，大多数读者已经知道他们需要更多的人脸图像，但他们每人只有一两张示例人脸，但我怀疑他们希望我从我的提示和技巧包中拿出一种计算机视觉技术来解决这个问题。

不是这样的。

如果你发现自己的人脸识别准确率很低，而且每个人只有几个样本人脸，那么就收集更多的数据——没有什么“计算机视觉技巧”可以把你从数据收集过程中拯救出来。

投资您的数据，您将拥有更好的 OpenCV 人脸识别渠道。总的来说，我会推荐一个每人至少 10-20 张面孔的**。**

***注：**你可能在想，“但是阿德里安，你在今天的帖子中只收集了每人 6 张图片！”是的，你是对的——我那样做是为了证明一点。我们今天在这里讨论的 OpenCV 人脸识别系统是可行的，但总是可以改进的。有时候，较小的数据集会给你想要的结果，尝试较小的数据集并没有错，但是当你没有达到想要的精度时，你会想要收集更多的数据。*

#### 执行面对齐

[![](img/9cfd5220cb17cba8be69373441929512.png)](https://pyimagesearch.com/wp-content/uploads/2018/09/opencv_face_reco_alignment.jpg)

**Figure 9:** Performing face alignment for OpenCV facial recognition can dramatically improve face recognition performance.

OpenCV 用来计算 128 维人脸嵌入的人脸识别模型来自于 [OpenFace 项目](https://cmusatyalab.github.io/openface/)。

OpenFace 模型在已对齐的面上会表现得更好。

面部对齐是一个过程：
