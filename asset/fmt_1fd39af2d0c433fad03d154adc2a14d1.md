
```py
$ python train_digit_classifier.py --model output/digit_classifier.h5
[INFO] accessing MNIST...
[INFO] compiling model...
[INFO] training network...
[INFO] training network...
Epoch 1/10
469/469 [==============================] - 22s 47ms/step - loss: 0.7311 - accuracy: 0.7530 - val_loss: 0.0989 - val_accuracy: 0.9706
Epoch 2/10
469/469 [==============================] - 22s 47ms/step - loss: 0.2742 - accuracy: 0.9168 - val_loss: 0.0595 - val_accuracy: 0.9815
Epoch 3/10
469/469 [==============================] - 21s 44ms/step - loss: 0.2083 - accuracy: 0.9372 - val_loss: 0.0452 - val_accuracy: 0.9854
...
Epoch 8/10
469/469 [==============================] - 22s 48ms/step - loss: 0.1178 - accuracy: 0.9668 - val_loss: 0.0312 - val_accuracy: 0.9893
Epoch 9/10
469/469 [==============================] - 22s 47ms/step - loss: 0.1100 - accuracy: 0.9675 - val_loss: 0.0347 - val_accuracy: 0.9889
Epoch 10/10
469/469 [==============================] - 22s 47ms/step - loss: 0.1005 - accuracy: 0.9700 - val_loss: 0.0392 - val_accuracy: 0.9889
[INFO] evaluating network...
              precision    recall  f1-score   support

           0       0.98      1.00      0.99       980
           1       0.99      1.00      0.99      1135
           2       0.99      0.98      0.99      1032
           3       0.99      0.99      0.99      1010
           4       0.99      0.99      0.99       982
           5       0.98      0.99      0.98       892
           6       0.99      0.98      0.99       958
           7       0.98      1.00      0.99      1028
           8       1.00      0.98      0.99       974
           9       0.99      0.98      0.99       1009

    accuracy                           0.99     10000
   macro avg       0.99      0.99      0.99     10000
weighted avg       0.99      0.99      0.99     10000

[INFO] serializing digit model...
```

```py
$ ls -lh output
total 2824
-rw-r--r--@ 1 adrian  staff   1.4M Jun  7 07:38 digit_classifier.h5
```

这个`digit_classifier.h5`文件包含我们的 Keras/TensorFlow 模型，我们将在本教程的后面使用它来识别数独板上的数字。

这个模型非常小，可以部署到一个 [Raspberry Pi](https://pyimagesearch.com/category/raspberry-pi/) 甚至是一个[移动设备，比如运行 CoreML 框架的 iPhone](https://pyimagesearch.com/2018/04/23/running-keras-models-on-ios-with-coreml/)。

### 用 OpenCV 在图像中寻找数独拼图板

至此，我们有了一个可以识别图像中数字的模型；然而，如果数字识别器不能在图像中找到数独拼图板，它就没什么用了。

例如，假设我们向系统展示了以下数独拼图板:

我们如何在图像中找到真正的数独拼图板呢？

一旦我们找到了谜题，我们如何识别每一个单独的细胞？

为了让我们的生活更轻松，我们将实现两个助手工具:

*   `find_puzzle`:从输入图像中定位并提取数独拼图板

*   `extract_digit`:检查数独拼图板上的每个单元格，并从单元格中提取数字(前提是有数字)

```py
# import the necessary packages
from imutils.perspective import four_point_transform
from skimage.segmentation import clear_border
import numpy as np
import imutils
import cv2

def find_puzzle(image, debug=False):
	# convert the image to grayscale and blur it slightly
	gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
	blurred = cv2.GaussianBlur(gray, (7, 7), 3)
```

*   `image`:一张数独拼图的照片。

*   `debug`:可选布尔值，表示是否显示中间步骤，以便您可以更好地可视化我们的计算机视觉管道中正在发生的事情。如果你遇到任何问题，我建议设置`debug=True`并使用你的计算机视觉知识来消除任何错误。

```py
	# apply adaptive thresholding and then invert the threshold map
	thresh = cv2.adaptiveThreshold(blurred, 255,
		cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)
	thresh = cv2.bitwise_not(thresh)

	# check to see if we are visualizing each step of the image
	# processing pipeline (in this case, thresholding)
	if debug:
		cv2.imshow("Puzzle Thresh", thresh)
		cv2.waitKey(0)
```

二进制自适应阈值操作允许我们将灰度像素锁定在*[0，255]*像素范围的两端。在这种情况下，我们都应用了二进制阈值，然后反转结果，如下面的**图 5** 所示:

```py
	# find contours in the thresholded image and sort them by size in
	# descending order
	cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
		cv2.CHAIN_APPROX_SIMPLE)
	cnts = imutils.grab_contours(cnts)
	cnts = sorted(cnts, key=cv2.contourArea, reverse=True)

	# initialize a contour that corresponds to the puzzle outline
	puzzleCnt = None

	# loop over the contours
	for c in cnts:
		# approximate the contour
		peri = cv2.arcLength(c, True)
		approx = cv2.approxPolyDP(c, 0.02 * peri, True)

		# if our approximated contour has four points, then we can
		# assume we have found the outline of the puzzle
		if len(approx) == 4:
			puzzleCnt = approx
			break
```

*   从**线 35** 开始循环所有轮廓

*   确定轮廓的周长(**线 37** )

*   [近似轮廓](https://docs.opencv.org/4.4.0/d3/dc0/group__imgproc__shape.html#ga0012a5fdaea70b8a9970165d98722b4c) ( **线 38** )

*   检查轮廓是否有四个顶点，如果有，标记为`puzzleCnt`，并且`break`退出循环(**第 42-44 行**)

有可能数独网格的轮廓没有找到。既然如此，我们来举个`Exception`:

```py
	# if the puzzle contour is empty then our script could not find
	# the outline of the Sudoku puzzle so raise an error
	if puzzleCnt is None:
		raise Exception(("Could not find Sudoku puzzle outline. "
			"Try debugging your thresholding and contour steps."))

	# check to see if we are visualizing the outline of the detected
	# Sudoku puzzle
	if debug:
		# draw the contour of the puzzle on the image and then display
		# it to our screen for visualization/debugging purposes
		output = image.copy()
		cv2.drawContours(output, [puzzleCnt], -1, (0, 255, 0), 2)
		cv2.imshow("Puzzle Outline", output)
		cv2.waitKey(0)
```

有了拼图的轮廓(手指交叉)，我们就可以对图像进行倾斜校正，从而获得拼图的俯视图:

```py
	# apply a four point perspective transform to both the original
	# image and grayscale image to obtain a top-down bird's eye view
	# of the puzzle
	puzzle = four_point_transform(image, puzzleCnt.reshape(4, 2))
	warped = four_point_transform(gray, puzzleCnt.reshape(4, 2))

	# check to see if we are visualizing the perspective transform
	if debug:
		# show the output warped image (again, for debugging purposes)
		cv2.imshow("Puzzle Transform", puzzle)
		cv2.waitKey(0)

	# return a 2-tuple of puzzle in both RGB and grayscale
	return (puzzle, warped)
```

我们的`find_puzzle`返回签名由所有操作后的原始 RGB 图像和灰度图像的二元组组成，包括最终的四点透视变换。

到目前为止做得很好！

让我们继续朝着解决数独难题的方向前进。现在我们需要一种从数独谜题单元格中提取数字的方法，我们将在下一节中这样做。

### 用 OpenCV 从数独游戏中提取数字

在上一节中，您学习了如何使用 OpenCV 从图像中检测和提取数独拼图板。

本节将向您展示如何检查数独棋盘中的每个单元格，检测单元格中是否有数字，如果有，提取数字。

继续上一节我们停止的地方，让我们再次打开`puzzle.py`文件并开始工作:

```py
def extract_digit(cell, debug=False):
	# apply automatic thresholding to the cell and then clear any
	# connected borders that touch the border of the cell
	thresh = cv2.threshold(cell, 0, 255,
		cv2.THRESH_BINARY_INV | cv2.THRESH_OTSU)[1]
	thresh = clear_border(thresh)

	# check to see if we are visualizing the cell thresholding step
	if debug:
		cv2.imshow("Cell Thresh", thresh)
		cv2.waitKey(0)
```

在第 80-82 行上，我们的第一步是阈值化和清除任何接触单元格边界的前景像素(例如单元格分割线的任何线条标记)。该操作的结果可以通过**线 85-87** 显示。

让我们看看能否找到手指轮廓:

```py
	# find contours in the thresholded cell
	cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
		cv2.CHAIN_APPROX_SIMPLE)
	cnts = imutils.grab_contours(cnts)

	# if no contours were found than this is an empty cell
	if len(cnts) == 0:
		return None

	# otherwise, find the largest contour in the cell and create a
	# mask for the contour
	c = max(cnts, key=cv2.contourArea)
	mask = np.zeros(thresh.shape, dtype="uint8")
	cv2.drawContours(mask, [c], -1, 255, -1)
```

```py
	# compute the percentage of masked pixels relative to the total
	# area of the image
	(h, w) = thresh.shape
	percentFilled = cv2.countNonZero(mask) / float(w * h)

	# if less than 3% of the mask is filled then we are looking at
	# noise and can safely ignore the contour
	if percentFilled < 0.03:
		return None

	# apply the mask to the thresholded cell
	digit = cv2.bitwise_and(thresh, thresh, mask=mask)

	# check to see if we should visualize the masking step
	if debug:
		cv2.imshow("Digit", digit)
		cv2.waitKey(0)

	# return the digit to the calling function
	return digit
```

伟大的工作实现数字提取管道！

### 实现我们的 OpenCV 数独解谜器

此时，我们配备了以下组件:

*   我们定制的**数独网模型**在 MNIST 数字数据集上训练，而**驻留在准备使用的磁盘**上

*   **表示提取数独拼图板**并应用透视变换

*   一个**管道来提取数独谜题的单个单元格**中的数字，或者忽略我们认为是噪音的数字

*   在我们的 Python 虚拟环境中安装了 **[py-sudoku 解谜器](https://pypi.org/project/py-sudoku/)**,这让我们不必手工设计算法，让我们可以专注于计算机视觉挑战

我们现在准备把每一部分放在一起构建一个 OpenCV 数独解算器！

打开`solve_sudoku_puzzle.py`文件，让我们完成数独求解器项目:
