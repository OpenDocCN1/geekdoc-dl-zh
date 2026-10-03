
第 51 行初始化我们的 FPS 计数器用于基准测试。

帧处理从我们的`while`循环开始：

```py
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

我们从**线 56** 的网络摄像头上抓拍到一张`frame`。我们`resize`帧（**线 61**），然后在检测脸部所在位置（**线 65-72**）之前构建斑点。

给定我们的新`detections`，让我们在画面中识别人脸。但是，首先我们需要过滤弱`detections`并提取人脸 ROI：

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

在这里，我们对第 75 条线上的`detections`进行循环，并提取第 78 条线上的**每个的置信度。**

然后，我们将置信度与命令行`args`字典中包含的最小概率检测阈值进行比较，确保计算出的概率大于最小概率（**第 81 行**）。

从那里，我们提取出`face` ROI（**第 84-89 行**），并确保其空间维度足够大（**第 92 和 93 行**）。

识别脸部 ROI 的名称只需要几个步骤：

```py
			# construct a blob for the face ROI, then pass the blob
			# through our face embedding model to obtain the 128-d
			# quantification of the face
			faceBlob = cv2.dnn.blobFromImage(cv2.resize(face,
				(96, 96)), 1.0 / 255, (96, 96), (0, 0, 0),
				swapRB=True, crop=False)
			embedder.setInput(faceBlob)
			vec = embedder.forward()

			# perform classification to recognize the face
			preds = recognizer.predict_proba(vec)[0]
			j = np.argmax(preds)
			proba = preds[j]
			name = le.classes_[j]
```

首先，我们构造一个`faceBlob`（来自`face` ROI）并通过`embedder`来生成一个 128-D 向量，该向量量化了人脸（**第 98-102 行**）。

然后，我们将`vec`通过我们的 SVM 识别器模型（**第 105 行**），其结果是我们对谁在面部 ROI 中的*预测*。

我们取最大概率索引，并查询我们的标签编码器以找到`name`（**行 106-108**）。

**注意：**您可以通过对概率应用额外的阈值测试来进一步过滤掉弱的人脸识别。例如，插入`if proba < T`（其中`T`是您定义的变量）可以提供一个额外的过滤层，以确保更少的误报人脸识别。

现在，让我们显示这个特定帧的人脸识别结果：

```py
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

* 在人脸和人名周围画一个包围框和对应的预测概率（**第 112-117 行**）。
* 更新我们的`fps`计数器（**Line 120**）。
* 显示带注释的帧（**第 123 行**）并等待按下`q`键，此时我们退出循环（**第 124-128 行**）。
* 停止我们的`fps`计数器并在终端中打印统计数据（**第 131-133 行**）。
* 通过关闭窗口和释放指针（**行 136 和 137**）进行清理。

## 基于 Movidius NCS 结果的人脸识别

现在，我们已经（1）提取了人脸嵌入，（2）在嵌入上训练了机器学习模型，以及（3）在视频流驱动脚本中编写了我们的人脸识别，让我们看看最终的结果。

确保您遵循了以下步骤：

1. **步骤#1：** [收集你的人脸识别数据集](https://pyimagesearch.com/2018/06/11/how-to-build-a-custom-face-recognition-dataset/)。
2. **步骤#2：** 提取面部嵌入（通过`extract_embeddings.py`脚本）。
3. **步骤#3：** 使用`train_model.py`在嵌入集合上训练机器学习模型（例如今天例子中的支持向量机）。

在这里，设置您的 Raspberry Pi 和 Movidius NCS 进行面部识别：

* 连接您的 PiCamera 或 USB 摄像头，并配置实时人脸识别脚本的 **Line 46** 或 **Line 47**（但不是两者）来启动您的视频流。
* 插入您的英特尔 Movidius NCS2（NCS1 也是兼容的）。
* 启动您的`openvino`虚拟环境，并设置如下所示的关键环境变量：

```py
$ source ~/start_openvino.sh
Starting Python 3.7 with OpenCV-OpenVINO 4.1.1 bindings...
$ source setup.sh
```

使用 OpenVINO 4.1.1 很关键。较新的 4.1.2 有许多问题导致它不能很好地工作。

从那里，打开一个终端并执行以下命令：

```py
$ python recognize_video.py --detector face_detection_model \
	--embedding-model face_embedding_model/openface_nn4.small2.v1.t7 \
	--recognizer output/recognizer.pickle \
	--le output/le.pickle
[INFO] loading face detector...
[INFO] loading face recognizer...
[INFO] starting video stream...
[INFO] elasped time: 60.30
[INFO] approx. FPS: 6.29
```

**注意：**确保您用于部署的 scikit-learn 版本与您用于培训的版本相匹配。如果版本不匹配，那么当您试图从磁盘加载模型时，可能会遇到问题。特别是你可能会遇到`AttributeError: 'SVC' object has no attribute '_n_support'`。如果您在笔记本电脑/台式机/云环境中进行培训并部署到 Raspberry Pi，这一点尤为重要。版本很容易不同步，所以一定要通过`pip freeze | grep scikit`在两个地方检查它们。要在您的环境中安装一个特定的版本，只需使用这个命令：`pip install scikit-learn==0.22.1`，根据需要替换这个版本。

如你所见，人脸已经被正确识别。更重要的是，与严格使用 CPU 的 **2.59 FPS** 相比，我们使用 Movidius NCS 实现了 **6.29 FPS**。使用 RPi 4B 和 Movidius NCS2，**加速达到 243%**。

我请 PyImageSearch 团队成员 Abhishek Thanki 录制了一段我们的 Movidius NCS 人脸识别演示。您可以在下面找到演示：

正如你所看到的，Raspberry Pi 和 Movidius NCS 的结合能够近乎实时地识别 Abhishek 的面部——仅使用*Raspberry Pi CPU*不足以获得这样的速度。

## 我的人脸识别系统无法正确识别人脸

[![](img/547cca553817d57f7c6d6dfd1d08bb32.png)](https://pyimagesearch.com/wp-content/uploads/2020/01/face_reco_misclassified.jpg)

**Figure 4:** Misclassified faces occur for a variety of reasons when performing Raspberry Pi and Movidius NCS face recognition.

提醒一下，请务必参考以下两个资源：

1. [*OpenCV 人脸识别*](https://pyimagesearch.com/2018/09/24/opencv-face-recognition/) 包含一个名为*“弊端、局限性，以及如何获得更高的人脸识别准确率”*的章节。
2. *“如何获得更高的人脸识别准确率”*，第十四章的一个章节，*树莓上的人脸识别（[树莓用于计算机视觉](https://pyimagesearch.com/raspberry-pi-for-computer-vision/)）*。

在 OpenCV 无法正确识别人脸的情况下，这两种资源都可以帮助您。

简言之，您可能需要：

* 更多数据。这是人脸识别系统失败的首要原因。作为一般规则，我建议你的数据集中每人有 20-50 张人脸图像。
* 当每个面部 ROI 经历嵌入过程时，执行[面部对准](https://pyimagesearch.com/2017/05/22/face-alignment-with-opencv-and-python/)。
* 来调整你的机器学习分类器超参数。

同样，如果你的人脸识别系统不匹配人脸或将人脸标记为“未知”，请务必花时间改进你的人脸识别系统。

## 摘要

在本教程中，我们使用 OpenVINO 和我们的 Movidius NCS 来执行人脸识别。

我们的人脸识别渠道由四个阶段组成：

1. **步骤#1：** 创建你的面部图像数据集。当然，如果您遵循当今项目的相同数据集目录结构，您可以换入自己的人脸数据集。
2. **步骤#2：** 提取数据集中每个人脸的人脸嵌入。
3. **步骤#3：** 在人脸嵌入的基础上训练机器学习模型（支持向量机）。
4. **步骤#4：** 利用 OpenCV 和我们的 Movidius NCS 来识别视频流中的人脸。

我们将我们的 Movidius NCS 仅用于以下深度学习任务之一：

* **人脸检测：**在图像中定位人脸（运动）
* **提取人脸嵌入：**生成 128 维向量，对人脸进行数值量化（CPU）

然后，我们使用 Raspberry Pi CPU 来处理用于对 128-D 嵌入进行预测的*非 DL* 机器学习分类器。

这看起来好像 CPU 正在做更多的任务，只是要记住，深度学习人脸检测是一个非常计算“昂贵”的操作。

这种职责分离的过程允许 CPU 发号施令，同时使用 NCS 来承担重任。我们使用 Movidius NCS 在视频流中进行人脸识别，实现了 243% 的**加速。**

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中留下您的电子邮件！***
