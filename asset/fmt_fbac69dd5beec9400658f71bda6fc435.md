
# 信用卡 OCR 系统实现详解

## 计算 Scharr 梯度

```py
# compute the Scharr gradient of the tophat image, then scale
# the rest back into the range [0, 255]
gradX = cv2.Sobel(tophat, ddepth=cv2.CV_32F, dx=1, dy=0,
	ksize=-1)
gradX = np.absolute(gradX)
(minVal, maxVal) = (np.min(gradX), np.max(gradX))
gradX = (255 * ((gradX - minVal) / (maxVal - minVal)))
gradX = gradX.astype("uint8")
```

我们分离数字的下一步是计算`tophat`图像在 *x* 方向的[沙尔梯度](https://en.wikipedia.org/wiki/Sobel_operator)。我们在第 69 行和第 70 行完成这个计算，将结果存储为`gradX`。

在计算了`gradX`数组中每个元素的绝对值之后，我们采取一些步骤将这些值缩放到范围 *[0-255]*（因为图像当前是浮点数据类型）。为此，我们计算`gradX`（第 72 行）的`minVal`和`maxVal`，然后是第 73 行所示的缩放等式（即最小/最大归一化）。最后一步是将`gradX`转换为`uint8`，其范围为 *[0-255]*（第 74 行）。

结果如下图所示：

[![](img/740f57d5d48fe22f32e558e9b89fd0a7.png)](https://pyimagesearch.com/wp-content/uploads/2017/06/ocr_gradient.jpg)

**Figure 8:** Computing the Scharr gradient magnitude representation of the image reveals vertical changes in the gradient.

## 形态学操作与阈值处理

让我们继续改进我们的信用卡数字查找算法：

```py
# apply a closing operation using the rectangular kernel to help
# cloes gaps in between credit card number digits, then apply
# Otsu's thresholding method to binarize the image
gradX = cv2.morphologyEx(gradX, cv2.MORPH_CLOSE, rectKernel)
thresh = cv2.threshold(gradX, 0, 255,
	cv2.THRESH_BINARY | cv2.THRESH_OTSU)[1]

# apply a second closing operation to the binary image, again
# to help close gaps between credit card number regions
thresh = cv2.morphologyEx(thresh, cv2.MORPH_CLOSE, sqKernel)
```

为了缩小间隙，我们在第 79 行上进行关闭操作。注意，我们再次使用了`rectKernel`。随后，我们对`gradX`图像执行 [Otsu](https://en.wikipedia.org/wiki/Otsu%27s_method) 和二进制阈值处理（第 80 和 81 行），随后是另一个关闭操作（第 85 行）。这些步骤的结果如下所示：

[![](img/67532b4ffc42928b7ce11817c716db73.png)](https://pyimagesearch.com/wp-content/uploads/2017/06/ocr_thresh.jpg)

**Figure 9:** Thresholding our gradient magnitude representation reveals candidate regions for the credit card numbers we are going to OCR.

## 查找轮廓并初始化数字分组位置

接下来，让我们找到轮廓并初始化数字分组位置列表。

```py
# find contours in the thresholded image, then initialize the
# list of digit locations
cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
	cv2.CHAIN_APPROX_SIMPLE)
cnts = imutils.grab_contours(cnts)
locs = []
```

在第 89-91 行中，我们找到轮廓并把它们存储在一个列表中，`cnts`。然后，我们初始化一个列表来保存第 92 行上的数字组位置。

现在让我们循环遍历轮廓，同时根据每个轮廓的纵横比进行过滤，这样我们就可以从信用卡的其他不相关区域中删除数字组位置：

```py
# loop over the contours
for (i, c) in enumerate(cnts):
	# compute the bounding box of the contour, then use the
	# bounding box coordinates to derive the aspect ratio
	(x, y, w, h) = cv2.boundingRect(c)
	ar = w / float(h)

	# since credit cards used a fixed size fonts with 4 groups
	# of 4 digits, we can prune potential contours based on the
	# aspect ratio
	if ar > 2.5 and ar < 4.0:
		# contours can further be pruned on minimum/maximum width
		# and height
		if (w > 40 and w < 55) and (h > 10 and h < 20):
			# append the bounding box region of the digits group
			# to our locations list
			locs.append((x, y, w, h))
```

在第 95 行，我们以和参考图像相同的方式循环遍历轮廓。在计算了每个轮廓的外接矩形之后，`c`（第 98 行），我们通过将宽度除以高度（第 99 行）来计算纵横比，`ar`。

使用纵横比，我们分析每个轮廓的形状。如果`ar`在 2.5 和 4.0 之间（宽大于高），以及`w`在 40 和 55 像素之间，而`h`在 10 和 20 像素之间，我们将边界矩形参数以一个方便的元组追加到`locs`（第 101-110 行）。

**注意：** 这些长宽比以及最小宽度和高度的值是在我的输入信用卡图像集上通过实验找到的。您可能需要为自己的应用程序更改这些值。

下图显示了我们找到的分组——出于演示目的，我让 OpenCV 在每个分组周围绘制了一个边界框：

[![](img/1981dd74c16bed3e37d032d74be4c895.png)](https://pyimagesearch.com/wp-content/uploads/2017/06/ocr_groupings.jpg)

**Figure 10:** Highlighting the four groups of four digits (sixteen overall) on a credit card.

## 对分组排序并初始化输出列表

接下来，我们将从左到右对分组进行排序，并为信用卡数字初始化一个列表：

```py
# sort the digit locations from left-to-right, then initialize the
# list of classified digits
locs = sorted(locs, key=lambda x:x[0])
output = []
```

在第 114 行上，我们根据 *x-* 值对`locs`进行排序，因此它们将从左到右排序。

我们初始化一个列表`output`，它将在第 115 行中保存图像的信用卡号。

## 遍历分组并提取数字

现在我们知道了每组四位数的位置，让我们遍历这四个已排序的分组并确定其中的位数。

这个循环相当长，分为三个代码块，这是第一个代码块：

```py
# loop over the 4 groupings of 4 digits
for (i, (gX, gY, gW, gH)) in enumerate(locs):
	# initialize the list of group digits
	groupOutput = []

	# extract the group ROI of 4 digits from the grayscale image,
	# then apply thresholding to segment the digits from the
	# background of the credit card
	group = gray[gY - 5:gY + gH + 5, gX - 5:gX + gW + 5]
	group = cv2.threshold(group, 0, 255,
		cv2.THRESH_BINARY | cv2.THRESH_OTSU)[1]

	# detect the contours of each individual digit in the group,
	# then sort the digit contours from left to right
	digitCnts = cv2.findContours(group.copy(), cv2.RETR_EXTERNAL,
		cv2.CHAIN_APPROX_SIMPLE)
	digitCnts = imutils.grab_contours(digitCnts)
	digitCnts = contours.sort_contours(digitCnts,
		method="left-to-right")[0]
```

在该循环的第一个块中，我们在每侧提取并填充该组 5 个像素（第 125 行），应用阈值处理（第 126 和 127 行），并查找和排序轮廓（第 129-135 行）。详情一定要参考代码。

下面显示的是已提取的单个组：

[![](img/79c79e613f319cf51347ad6ef2e32ea3.png)](https://pyimagesearch.com/wp-content/uploads/2017/06/ocr_group_extraction.jpg)

**Figure 11:** An example of extracting a single group of digits from the input credit card for OCR.

## 模板匹配与相似性得分提取

让我们用一个嵌套循环继续这个循环，进行模板匹配和相似性得分提取：

```py
	# loop over the digit contours
	for c in digitCnts:
		# compute the bounding box of the individual digit, extract
		# the digit, and resize it to have the same fixed size as
		# the reference OCR-A images
		(x, y, w, h) = cv2.boundingRect(c)
		roi = group[y:y + h, x:x + w]
		roi = cv2.resize(roi, (57, 88))

		# initialize a list of template matching scores	
		scores = []

		# loop over the reference digit name and digit ROI
		for (digit, digitROI) in digits.items():
			# apply correlation-based template matching, take the
			# score, and update the scores list
			result = cv2.matchTemplate(roi, digitROI,
				cv2.TM_CCOEFF)
			(_, score, _, _) = cv2.minMaxLoc(result)
			scores.append(score)

		# the classification for the digit ROI will be the reference
		# digit name with the *largest* template matching score
		groupOutput.append(str(np.argmax(scores)))
```

使用`cv2.boundingRect`我们获得提取包含每个数字的 ROI 所需的参数（第 142 和 143 行）。为了使模板匹配具有一定程度的准确性，我们将第 144 行上的`roi`调整为与我们的参考 OCR-A 字体数字图像（57×88 像素）相同的大小。

我们在第 147 行上初始化一个`scores`列表。请将此视为我们的置信度得分——它越高，就越有可能是正确的模板。

现在，让我们循环（第三个嵌套循环）每个参考数字并执行模板匹配。这是为这个脚本所做的繁重工作。

OpenCV 有一个方便的函数叫做`cv2.matchTemplate`，在这个函数中你提供两个图像：一个是模板，另一个是输入图像。对这两幅图像应用`cv2.matchTemplate`的目的是确定它们有多相似。

在这种情况下，我们提供参考图像`digitROI`和来自包含候选数字的信用卡的`roi`。使用这两幅图像，我们调用模板匹配函数并存储`result`（第 153 和 154 行）。

接下来，我们从`result`（第 155 行）中提取`score`，并将其添加到我们的`scores`列表中（第 156 行）。这就完成了最内层的循环。

使用分数（0-9 的每个数字一个），我们取最大分数——最大分数*应该是我们正确识别的数字*。我们在第 160 行找到得分最高的数字，通过`np.argmax`抓取具体指标。这个索引的整数名称表示基于与每个模板的比较的最可能的数字（再次，记住索引已经预先排序为 0-9）。

## 绘制结果并输出

最后，让我们在每组周围画一个矩形，并以红色文本查看图像上的信用卡号：

```py
	# draw the digit classifications around the group
	cv2.rectangle(image, (gX - 5, gY - 5),
		(gX + gW + 5, gY + gH + 5), (0, 0, 255), 2)
	cv2.putText(image, "".join(groupOutput), (gX, gY - 15),
		cv2.FONT_HERSHEY_SIMPLEX, 0.65, (0, 0, 255), 2)

	# update the output digits list
	output.extend(groupOutput)
```

对于这个循环的第三个也是最后一个块，我们在组周围画一个 5 像素的填充矩形（第 163 和 164 行），然后在屏幕上画文本（第 165 和 166 行）。

最后一步是将数字附加到输出列表中。Pythonic 式的方法是使用`extend`函数，将 iterable 对象（本例中是一个列表）的每个元素附加到列表的末尾。

## 显示输出结果

为了查看脚本的执行情况，让我们将结果输出到终端，并在屏幕上显示我们的图像。

```py
# display the output credit card information to the screen
print("Credit Card Type: {}".format(FIRST_NUMBER[output[0]]))
print("Credit Card #: {}".format("".join(output)))
cv2.imshow("Image", image)
cv2.waitKey(0)
```

第 172 行将信用卡类型打印到控制台，然后在随后的第 173 行上打印信用卡号。

在最后一行，我们在屏幕上显示图像，并在退出脚本前等待任何键被按下（第 174 和 175 行）。

## 总结

花一点时间祝贺自己——你坚持到了最后。概括地说，这个脚本：

1. 在字典中存储信用卡类型。
2. 拍摄参考图像并提取数字。
3. 将数字模板存储在字典中。
4. 本地化四个信用卡号码组，每个组包含四个数字（总共 16 个数字）。
5. 提取要“匹配”的数字。
6. 对每个数字执行模板匹配，将每个 ROI 与每个数字模板 0-9 进行比较，同时存储每个尝试匹配的分数。
7. 找到每个候选数字的最高分，并构建一个名为`output`的列表，其中包含信用卡号。
8. 将信用卡号和信用卡类型输出到我们的终端，并将输出图像显示到我们的屏幕上。

## 信用卡 OCR 结果

现在是时候看看脚本的运行情况并检查我们的结果了。

在这个例子中，我们显然不能使用真实的信用卡号码，所以我使用 Google 收集了一些信用卡的示例图片。这些信用卡*显然是伪造的*，并且仅用于演示目的。

然而，你可以在这篇博文中应用同样的技术来识别真实信用卡上的数字。

要查看我们的信用卡 OCR 系统的运行情况，请打开一个终端并执行以下命令：
