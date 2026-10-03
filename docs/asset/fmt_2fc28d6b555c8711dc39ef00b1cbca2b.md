
首先，我们构建一个大的矩形内核，它的宽度比高度大（**第 37 行**）。然后，我们对图像应用小的高斯模糊，并计算 `blackhat` 输出，显示亮背景上的暗区域（即亮背景上的暗文本）。

下一步是计算 `blackhat` 图像的梯度幅度表示，并将输出图像缩放回范围 `[0, 255]`（**第 43-47 行**）。

我们现在可以应用一个关闭操作（**线 52**）。**我们在这里使用我们的大矩形 `kernel` 来缩小表格中文本行之间的间隙。**

我们通过对图像进行阈值处理并应用一系列扩张来放大前景区域来完成流水线。

**图 5** 显示该预处理流水线的输出。在*左边*，我们有我们的原始输入图像。这张图片是迈克尔·乔丹棒球卡的背面（当他离开 NBA 一年去打棒球的时候）。由于他们没有乔丹的任何棒球数据，他们在卡片的背面包括了他的篮球数据，尽管这是一张棒球卡（我知道这很奇怪，这也是为什么他的棒球卡是收藏家的物品）。

**我们的目标是 OCR 他的*“完整 NBA 记录”*表。**如果你看一下**图 5**（*右*），你可以看到这个桌子是一个大的矩形斑点。

我们的下一个代码块处理检测和提取这个表：

```py
# find contours in the thresholded image and grab the largest one,
# which we will assume is the stats table
cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
	cv2.CHAIN_APPROX_SIMPLE)
cnts = imutils.grab_contours(cnts)
tableCnt = max(cnts, key=cv2.contourArea)

# compute the bounding box coordinates of the stats table and extract
# the table from the input image
(x, y, w, h) = cv2.boundingRect(tableCnt)
table = image[y:y + h, x:x + w]

# show the original input image and extracted table to our screen
cv2.imshow("Input", image)
cv2.imshow("Table", table)
```

首先，我们检测阈值图像中的所有轮廓（**行 60-62**）。然后我们根据轮廓的面积找到一个最大的轮廓（**线 63**）。

我们假设最大的轮廓是我们的桌子，我们可以从**图 5**（*右图*）中验证，事实确实如此。但是，您可能需要更新轮廓处理，以使用[其他方法](https://pyimagesearch.com/?s=contour+processing)为您的项目找到表格。这里介绍的方法当然不是万能的解决方案。

给定对应于表格的轮廓 `tableCnt`，我们计算其边界框并提取 `table` 本身（**行 67 和 68**）。

提取的 `table` 然后通过**线 72**（**图 6**）显示到我们的屏幕上。

现在我们有了统计数据 `table`，让我们对其进行 OCR：

```py
# set the PSM mode to detect sparse text, and then localize text in
# the table
options = "--psm 6"
results = pytesseract.image_to_data(
	cv2.cvtColor(table, cv2.COLOR_BGR2RGB),
	config=options,
	output_type=Output.DICT)

# initialize a list to store the (x, y)-coordinates of the detected
# text along with the OCR'd text itself
coords = []
ocrText = []
```

**第 76-80 行**使用 Tesseract 来计算 `table` 中每段文本的边界框位置。

此外，注意我们在这里是如何使用 `--psm 6` 的，原因是当文本是单个统一的文本块时，这种特殊的页面分割模式工作得很好。

大多数数据表*和*将是统一的。他们将利用几乎相同的字体和字体大小。

如果 `--psm 6` 对你不太管用，你应该试试教程中涉及的其他 PSM 模式，**[tesserac Page Segmentation Modes（PSMs）讲解：如何提高你的 OCR 准确率](https://pyimg.co/irgus)**。具体来说，我建议看一下关于检测稀疏文本的 `--psm 11`——这种模式也适用于表格数据。

在应用 OCR 文本检测之后，我们初始化两个列表：`coords` 和 `ocrText`。`coords` 列表将存储文本边界框的 *(x，y)*-坐标，而 `ocrText` 将存储实际的 OCR 文本本身。

让我们继续循环我们的每个文本检测：

```py
# loop over each of the individual text localizations
for i in range(0, len(results["text"])):
	# extract the bounding box coordinates of the text region from
	# the current result
	x = results["left"][i]
	y = results["top"][i]
	w = results["width"][i]
	h = results["height"][i]

	# extract the OCR text itself along with the confidence of the
	# text localization
	text = results["text"][i]
	conf = int(results["conf"][i])

	# filter out weak confidence text localizations
	if conf > args["min_conf"]:
		# update our text bounding box coordinates and OCR'd text,
		# respectively
		coords.append((x, y, w, h))
		ocrText.append(text)
```

**行 91-94** 从检测到的文本区域提取边界框坐标，而**行 98 和 99** 提取 OCR 处理的文本本身，以及文本检测的置信度。

**第 102 行**过滤掉弱文本检测。如果 `conf` 小于我们的 `--min-conf`，我们忽略文本检测。否则，我们分别更新我们的 `coords` 和 `ocrText` 列表。

我们现在可以进入项目的集群阶段：

```py
# extract all x-coordinates from the text bounding boxes, setting the
# y-coordinate value to zero
xCoords = [(c[0], 0) for c in coords]

# apply hierarchical agglomerative clustering to the coordinates
clustering = AgglomerativeClustering(
	n_clusters=None,
	affinity="manhattan",
	linkage="complete",
	distance_threshold=args["dist_thresh"])
clustering.fit(xCoords)

# initialize our list of sorted clusters
sortedClusters = []
```

**第 110 行**从文本边界框中提取所有的 *x* 坐标。注意我们是如何在这里形成一个合适的 *(x，y)-* 坐标元组，但是为每个条目设置 `y = 0`。为什么 `y` 设置为 `0`？

答案是双重的：

1. 首先，为了应用 HAC，我们需要一组输入向量（也称为“特征向量”）。我们的输入向量必须至少是二维的*，所以我们添加了一个包含值 `0` 的平凡维度。
2. 其次，我们对 y 坐标值不感兴趣。我们只想聚集在 *x* 坐标位置上。具有相似的 *x* 坐标的文本片段很可能是表格中某一列的一部分。

从那里，**行 113-118** 应用层次凝聚聚类。我们将 `n_clusters` 设置为 `None`，因为我们*不知道*我们想要生成多少个集群——相反，我们希望 HAC 自然地形成集群，并继续使用我们的 `distance_threshold` 来创建集群。一旦没有两个聚类的距离小于 `--dist-thresh`，我们就停止聚类处理。

另外，请注意，我们在这里使用的是曼哈顿距离函数。为什么不是其他的距离函数（例如欧几里德距离函数）？

虽然你可以（也应该）尝试我们的距离度量标准，但曼哈顿似乎是一个合适的选择。我们想要非常严格地要求 *x* 坐标彼此靠近。但是，我还是建议你尝试其他的距离方法。

关于 scikit-learn 的 `AgglomerativeClustering` 实现的更多细节，包括对参数和自变量的全面回顾，请务必参考 [scikit-learn 关于方法](http://pyimg.co/y3bic)的文档。

现在我们的聚类已经完成，让我们遍历每个独特的聚类：

```py
# loop over all clusters
for l in np.unique(clustering.labels_):
	# extract the indexes for the coordinates belonging to the
	# current cluster
	idxs = np.where(clustering.labels_ == l)[0]

	# verify that the cluster is sufficiently large
	if len(idxs) > args["min_size"]:
		# compute the average x-coordinate value of the cluster and
		# update our clusters list with the current label and the
		# average x-coordinate
		avg = np.average([coords[i][0] for i in idxs])
		sortedClusters.append((l, avg))

# sort the clusters by their average x-coordinate and initialize our
# data frame
sortedClusters.sort(key=lambda x: x[1])
df = pd.DataFrame()
```

**第 124 行**循环遍历所有唯一的集群标签。然后，我们使用 NumPy 来查找当前标签为 `l`（**第 127 行**）的所有数据点的索引，从而暗示它们都属于同一个集群。

**第 130 行**然后验证当前的集群中有超过 `--min-size` 个项目。

然后，我们计算集群内的 *x* 坐标的平均值，并用包含当前标签 `l` 和平均 *x* 坐标值的二元组更新我们的 `sortedClusters` 列表。

**第 139 行**根据我们的平均 *x* 坐标对我们的 `sortedClusters` 列表进行排序。我们执行这个排序操作，使得我们的集群在页面上从左到右排序*。

最后，我们初始化一个空的 `DataFrame` 来存储我们的多列 OCR 结果。

现在让我们循环遍历排序后的集群：

```py
# loop over the clusters again, this time in sorted order
for (l, _) in sortedClusters:
	# extract the indexes for the coordinates belonging to the
	# current cluster
	idxs = np.where(clustering.labels_ == l)[0]

	# extract the y-coordinates from the elements in the current
	# cluster, then sort them from top-to-bottom
	yCoords = [coords[i][1] for i in idxs]
	sortedIdxs = idxs[np.argsort(yCoords)]

	# generate a random color for the cluster
	color = np.random.randint(0, 255, size=(3,), dtype="int")
	color = [int(c) for c in color]
```

**第 143 行**在我们的 `sortedClusters` 列表中的标签上循环。然后，我们找到属于当前聚类标签 `l` 的所有数据点的索引（`idxs`）。

使用这些索引，我们从集群中的所有文本片段中提取出 *y-* 坐标，并从*到*（**第 150 行和第 151 行**）对它们进行排序。

我们还为当前列初始化了一个随机的 `color`（这样我们就可以可视化哪些文本属于哪一列）。

现在，让我们遍历该列中的每一段文本：

```py
	# loop over the sorted indexes
	for i in sortedIdxs:
		# extract the text bounding box coordinates and draw the
		# bounding box surrounding the current element
		(x, y, w, h) = coords[i]
		cv2.rectangle(table, (x, y), (x + w, y + h), color, 2)

	# extract the OCR'd text for the current column, then construct
	# a data frame for the data where the first entry in our column
	# serves as the header
	cols = [ocrText[i].strip() for i in sortedIdxs]
	currentDF = pd.DataFrame({cols[0]: cols[1:]})

	# concatenate *original* data frame with the *current* data
	# frame (we do this to handle columns that may have a varying
	# number of rows)
	df = pd.concat([df, currentDF], axis=1)
```

对于每个 `sortedIdx`，我们抓取边界框 *(x，y)*——文本块的坐标，并将其绘制在我们的 `table`（**第 158-162 行**）上。

然后我们抓取当前集群中所有的 `ocrText` 片段，从*到*（**第 167 行**）排序。**这些文本代表表格中的一个唯一列（`cols`）。**

既然我们已经提取了当前列，我们为它创建一个单独的 `DataFrame`，假设列中的第一个条目是标题，其余的是数据（**第 168 行**）。

最后，我们将原始数据帧 `df` 与新数据帧 `currentDF`（**第 173 行**）连接起来。我们执行这个连接操作来处理某些列比其他列有更多行的情况（自然地，由于表的设计，或者由于 Tesseract OCR 引擎在一行中缺少一段文本）。

至此，我们的表格 OCR 过程已经完成，我们只需要将表格保存到磁盘：

```py
# replace NaN values with an empty string and then show a nicely
# formatted version of our multi-column OCR'd text
df.fillna("", inplace=True)
print(tabulate(df, headers="keys", tablefmt="psql"))

# write our table to disk as a CSV file
print("[INFO] saving CSV file to disk...")
df.to_csv(args["output"], index=False)

# show the output image after performing multi-column OCR
cv2.imshow("Output", image)
cv2.waitKey(0)
```

如果一些列比其他列有更多的条目，那么空条目将被填充一个“非数字”（`NaN`）值。我们在第 177 行的**中用一个空字符串替换所有的 `NaN` 值。**

第 178 行向我们的终端显示了一个格式良好的表格，表明我们已经成功地对多列数据进行了 OCR。

然后，我们将数据帧作为 CSV 文件保存到磁盘的第 **182 行。**

最后，我们在屏幕的第 185 行显示输出图像。

### 多列 OCR 结果

我们现在可以看到我们的多列 OCR 脚本了！

打开终端并执行以下命令：
