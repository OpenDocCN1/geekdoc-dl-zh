
# 气泡表测试扫描仪与评分器

## 查找问题轮廓

```py
# find contours in the thresholded image, then initialize
# the list of contours that correspond to questions
cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
	cv2.CHAIN_APPROX_SIMPLE)
cnts = imutils.grab_contours(cnts)
questionCnts = []

# loop over the contours
for c in cnts:
	# compute the bounding box of the contour, then use the
	# bounding box to derive the aspect ratio
	(x, y, w, h) = cv2.boundingRect(c)
	ar = w / float(h)

	# in order to label the contour as a question, region
	# should be sufficiently wide, sufficiently tall, and
	# have an aspect ratio approximately equal to 1
	if w >= 20 and h >= 20 and ar >= 0.9 and ar <= 1.1:
		questionCnts.append(c)
```

**第 64-67 行**处理在我们的`thresh`二进制图像上寻找轮廓，随后初始化`questionCnts`，这是对应于考试上的问题/气泡的轮廓列表。

为了确定图像的哪些区域是气泡，我们首先遍历每个单独的轮廓（**行 70**）。

对于这些轮廓中的每一个，我们计算边界框（**行 73**），这也允许我们计算*纵横比*，或者更简单地说，宽度与高度的比率（**行 74**）。

为了将轮廓区域视为气泡，该区域应该：

1. 足够宽和高（在这种情况下，两个维度都至少有 20 个像素）。
2. 具有大约等于 1 的纵横比。

只要这些检查有效，我们就可以更新我们的`questionCnts`列表，并将该区域标记为气泡。

下面我附上了一张截图，它在我们的图片上画出了`questionCnts`的输出：

![Figure 6: Using contour filtering allows us to find all the question bubbles in our bubble sheet exam recognition software.](img/055fda79732de8b900b2470a7925a1f6.png)

**Figure 6:** Using contour filtering allows us to find all the question bubbles in our bubble sheet exam recognition software.

请注意*只有*考试的问题区域被突出显示，其他什么都没有。

## 对问题轮廓进行排序

我们现在可以进入 OMR 系统的“分级”部分：

```py
# sort the question contours top-to-bottom, then initialize
# the total number of correct answers
questionCnts = contours.sort_contours(questionCnts,
	method="top-to-bottom")[0]
correct = 0

# each question has 5 possible answers, to loop over the
# question in batches of 5
for (q, i) in enumerate(np.arange(0, len(questionCnts), 5)):
	# sort the contours for the current question from
	# left to right, then initialize the index of the
	# bubbled answer
	cnts = contours.sort_contours(questionCnts[i:i + 5])[0]
	bubbled = None
```

首先，我们必须从上到下对我们的`questionCnts`进行排序。这将确保考试中靠近顶端的*行*问题将出现在排序列表中的*第一个*。

我们还初始化了一个 bookkeeper 变量来跟踪`correct`答案的数量。

在第 90 行，我们开始循环我们的问题。由于每个问题有 5 个可能的答案，我们将应用 NumPy 数组切片和轮廓排序从左到右对*当前轮廓集*进行排序。

这种方法有效的原因是因为我们已经从上到下对轮廓进行了排序。我们*知道*每个问题的 5 个泡泡将依次出现在我们的列表中——**但是我们*不知道*这些泡泡是否会从左到右排序。**在**行 94** 上的轮廓排序调用解决了这个问题，并确保轮廓的每一行从左到右排序成行。

为了形象化这个概念，我在下面附上了一个截图，用不同的颜色描绘了每一行问题：

![Figure 7: By sorting our contours from top-to-bottom, followed by left-to-right, we can extract each row of bubbles. Therefore, each row is equal to the bubbles for one question.](img/e1a595be869114b0e64fd0d80416e705.png)

**Figure 7:** By sorting our contours from top-to-bottom, followed by left-to-right, we can extract each row of bubbles. Therefore, each row is equal to the bubbles for one question.

## 确定填充的气泡

给定一排气泡，下一步是确定填充哪个气泡。

我们可以通过使用我们的`thresh`图像并计算每个气泡区域中非零像素（即*前景像素*）的数量来实现这一点：

```py
	# loop over the sorted contours
	for (j, c) in enumerate(cnts):
		# construct a mask that reveals only the current
		# "bubble" for the question
		mask = np.zeros(thresh.shape, dtype="uint8")
		cv2.drawContours(mask, [c], -1, 255, -1)

		# apply the mask to the thresholded image, then
		# count the number of non-zero pixels in the
		# bubble area
		mask = cv2.bitwise_and(thresh, thresh, mask=mask)
		total = cv2.countNonZero(mask)

		# if the current total has a larger number of total
		# non-zero pixels, then we are examining the currently
		# bubbled-in answer
		if bubbled is None or total > bubbled[0]:
			bubbled = (total, j)
```

**行 98** 处理在该行中每个排序的气泡上的循环。

然后，我们为**行 101** 上的当前气泡构建一个遮罩，然后对被遮罩区域中非零像素的数量进行计数（**行 107 和 108**）。我们计数的非零像素越多，前景像素就越多，因此具有最大非零计数的气泡是考生冒泡的气泡的索引（**行 113 和 114**）。

下面我提供了一个例子，创建一个遮罩并应用到与问题相关的每个气泡上：

![Figure 8: An example of constructing a mask for each bubble in a row.](img/793f80b91b3631acd380657327e8e5ae.png)

**Figure 8:** An example of constructing a mask for each bubble in a row.

显然，与*“B”*相关联的气泡具有最多的阈值像素，因此是用户已经在他们的检查上标记的气泡。

## 标记正确答案

下一个代码块处理在`ANSWER_KEY`中查找正确答案，更新任何相关的簿记员变量，最后在我们的图像上绘制标记的气泡：

```py
	# initialize the contour color and the index of the
	# *correct* answer
	color = (0, 0, 255)
	k = ANSWER_KEY[q]

	# check to see if the bubbled answer is correct
	if k == bubbled[1]:
		color = (0, 255, 0)
		correct += 1

	# draw the outline of the correct answer on the test
	cv2.drawContours(paper, [cnts[k]], -1, color, 3)
```

基于应试者是正确的还是不正确的，产生了在考试中抽取哪种颜色。如果应试者的答案*正确*，我们将用*绿色*突出显示他们的答案。但是，如果考生犯了错误并标记了错误答案，我们会通过用*红色*突出显示*正确的*答案让他们知道：

![Figure 9: Drawing a "green" circle to mark "correct" or a "red" circle to mark "incorrect".](img/bfd35ccbd2681fef6faa81cda41c41d8.png)

**Figure 9:** Drawing a “green” circle to mark “correct” or a “red” circle to mark “incorrect”.

## 计算分数

最后，我们的最后一个代码块处理考试评分并在屏幕上显示结果：

```py
# grab the test taker
score = (correct / 5.0) * 100
print("[INFO] score: {:.2f}%".format(score))
cv2.putText(paper, "{:.2f}%".format(score), (10, 30),
	cv2.FONT_HERSHEY_SIMPLEX, 0.9, (0, 0, 255), 2)
cv2.imshow("Original", image)
cv2.imshow("Exam", paper)
cv2.waitKey(0)
```

下面您可以看到我们完全评分的示例图像的输出：

![Figure 10: Finishing our OMR system for grading human-taken exams.](img/fc0ca0d7f061dbaf634d299bd7b75e23.png)

**Figure 10:** Finishing our OMR system for grading human-taken exams.

在这种情况下，读者在考试中获得了 80 分。他们唯一错过的问题是第 4 题，他们错误地将*【C】*标为正确答案（正确答案是*【D】*）。

## 为什么不用圆检测？

阅读完本教程后，您可能会想知道：

*“嗨阿德里安，一个答案泡泡是一个圆。那么为什么你提取轮廓而不是应用[霍夫圆](https://pyimagesearch.com/2014/07/21/detecting-circles-images-using-opencv-hough-circles/)来寻找图像中的圆呢？”*

问得好。

首先，在图像到图像的基础上调整霍夫圆的参数可能是一个真正的痛苦。但这只是次要原因。

**真正的原因**是：

***用户错误。***

有多少次，不管是有意还是无意，你在泡泡表上填了线以外的内容？我不是专家，但我不得不猜测，每 20 分中至少有 1 分是考生“稍微”超出标准的。

你猜怎么着？

霍夫圆不能很好地处理其轮廓的变形——在这种情况下，您的圆检测将完全失败。

因此，我建议使用轮廓和轮廓属性来帮助你过滤气泡和答案。`cv2.findContours`函数不关心气泡是“圆的”、“完全圆的”，还是“哦，我的上帝，那是什么鬼东西？”。

相反，`cv2.findContours`函数将返回一组*斑点*给你，它们将是你图像中的前景区域。然后你可以对这些区域进行处理和过滤，找到你的问题（就像我们在本教程中所做的那样），然后继续你的工作。

## 我们的气泡纸测试扫描仪和分级机结果

要查看我们的气泡表测试分类器，请务必使用教程底部的 ***“下载”*** 部分下载源代码和示例图像。

我们已经在这篇文章的前面看到了`test_01.png`作为我们的例子，所以让我们试试`test_02.png`：

```py
$ python test_grader.py --image images/test_02.png
```

这里我们可以看到一个特别邪恶的用户参加了我们的考试。他们对测试不满意，在测试的前面写下了 *"#yourtestsux"* 和一个激发 *"#breakthesystem"* 的无政府状态。他们还在所有答案上标注了*【A】*。

用户在考试中仅获得可怜的 20%的分数，这也许不足为奇，完全是因为运气：

![Figure 11: By using contour filtering, we are able to ignore the regions of the exam that would have otherwise compromised its integrity.](img/05e2014fa2f3110f2d96ffef02615735.png)

**Figure 11:** By using contour filtering, we are able to ignore the regions of the exam that would have otherwise compromised its integrity.

让我们尝试另一个图像：

```py
$ python test_grader.py --image images/test_03.png
```

这一次，这位读者做得稍微好一点，得了 60 分：

![Figure 12: Building a bubble sheet scanner and test grader using Python and OpenCV.](img/20a2f614b70a81a8e634ce94c9b3526d.png)

**Figure 12:** Building a bubble sheet scanner and test grader using Python and OpenCV.

在这个特殊的例子中，读者只需沿着对角线标记所有答案：

```py
$ python test_grader.py --image images/test_04.png
```

![Figure 13: Optical Mark Recognition for test scoring using Python and OpenCV.](img/1d3453c2063b341d579afb4e3f36c4df.png)

**Figure 13:** Optical Mark Recognition for test scoring using Python and OpenCV.

不幸的是，对于应试者来说，这个策略并没有得到很好的回报。

让我们看最后一个例子：

```py
$ python test_grader.py --image images/test_05.png
```

![Figure 14: Recognizing bubble sheet exams using computer vision.](img/5f591b34931caabe2996e19607508b30.png)

**Figure 14:** Recognizing bubble sheet exams using computer vision.

这个学生显然提前学习了，考试得了满分。

## 扩展 OMR 和测试扫描仪

无可否认，去年夏天/初秋是我一生中最忙的时期之一，所以我需要在上周五的一个下午[时间盒](https://en.wikipedia.org/wiki/Timeboxing)开发 OMR 和测试扫描仪软件。

虽然我已经实现了一个可以工作的气泡纸测试扫描仪的框架，但是仍然有一些地方需要改进。最明显需要改进的地方是处理未填充气泡的*逻辑*。

在当前的实现中，我们（天真地）假设读者在每个问题行中填写了*一个*和*仅一个*气泡。

然而，由于我们简单地通过计数一行中阈值像素的数量，然后以降序排序来确定特定气泡是否被“填充”，这可能导致两个问题：

1. 如果用户*没有*给出特定问题的答案，会发生什么？
2. 如果用户居心叵测，在同一行将多个气泡标记为*“正确”怎么办？*

幸运的是，检测和处理这些问题并不是非常具有挑战性，我们只需要插入一点逻辑。

对于问题 #1，如果读者选择*而不是*来冒泡特定行的答案，那么我们可以在**行 108** 上放置一个*最小阈值*，在那里我们计算`cv2.countNonZero`：

![Figure 15: Detecting if a user has marked zero bubbles on the exam.](img/84c82cabd89986c619c57f5ca4c15504.png)
