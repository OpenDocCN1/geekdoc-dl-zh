
我将在第**行的第 46 行和第 47 行的第**行分解等级 1 的准确性提取—其他提取遵循相同的格式。

对于时段 3，批次 500，日志文件如下所示(从第 38 行的**开始):**

```py
INFO:root:Epoch[3] Batch [500]	Speed: 1692.63 samples/sec	Train-accuracy=0.159705
INFO:root:Epoch[3] Batch [500]	Speed: 1692.63 samples/sec	Train-top_k_accuracy_5=0.352742
INFO:root:Epoch[3] Batch [500]	Speed: 1692.63 samples/sec	Train-cross-entropy=4.523639

```

等级 1 精度位于“=”之后的第 38 行的末端**。**

所以我们要寻找“Epoch[**3**]”+*<any char(s)>*+“Train-accuracy = "+*<**”rank-1 浮点值** >* 。

首先，我们构建正则表达式格式字符串`s`。我们匹配(寻找)的内容大部分是拼写出来的，但是也有一些特殊的正则表达式格式字符混合在一起:

*   反斜杠(“\”)是转义字符。因为我们明确地寻找'['和']'，所以我们在每个前面加了一个反斜杠。

*   的”。* "表示任何字符—在这种情况下，它位于格式字符串的中间，这意味着中间可能有任何字符。

*   关键字符是'('和')'，它标记我们的提取。在这种情况下，我们提取的是行中“=”后面的字符。

然后，在我们构造了`s`之后，在下一行我们调用`re.findall`。使用我们的格式字符串，`s`和`rows`,`re.findall`函数找到所有匹配项并提取排名 1 的精确度。神奇！

***旁注:**我们只对最后一个值感兴趣，因此有了`[-1]`列表索引。*

要查看这个 Python 正则表达式的运行情况，我们来看一个来自[Regex101.com](http://regex101.com)的截图(点击图片放大):

[![](img/979dca29421c5067054ce5c826566c2c.png)](https://pyimagesearch.com/wp-content/uploads/2017/12/mxnet_regex101_not_scaled.png)

**Figure 2:** Using [Regex101.com](http://regex101.com), we can easily work on Regular Expressions with Python.

我再次强烈推荐 Regex101 从正则表达式开始。它对于解析高级和复杂的字符串也非常有用(幸运的是我们的相对简单)。

接下来的两个表达式在第 48-51 行以同样的方式被解析。

我们已经成功提取了这些值，所以下一步是将这些值以浮点形式添加到它们各自的列表中的第 54-56 行上。

从那里，我们可以用同样的方式获取验证信息:

```py
	# extract the validation rank-1 and rank-5 accuracies for each
	# epoch, followed by the loss
	bValRank1 = re.findall(r'Validation-accuracy=(.*)', rows)
	bValRank5 = re.findall(r'Validation-top_k_accuracy_5=(.*)', rows)
	bValLoss = re.findall(r'Validation-cross-entropy=(.*)', rows)

	# convert the validation rank-1, rank-5, and loss lists to floats
	bValRank1 = [float(x) for x in bValRank1]
	bValRank5 = [float(x) for x in bValRank5]
	bValLoss = [float(x) for x in bValLoss]

```

我不会再重复复杂的正则表达式匹配了。因此，一定要研究上面的例子，并将其应用到第 60-63 行中，在这里我们提取验证等级 1、等级 5 和损失值。如果需要，将日志文件数据和正则表达式字符串插入 Regex101，如图**图 2** 所示。

和以前一样，我们将字符串转换成浮点型(这里是列表理解)并将列表附加到各自的批处理列表中(**第 65-67 行**)。

接下来，我们将计算出我们的数组切片，以便我们可以更新将用于绘图的列表:

```py
	# check to see if we are examining a log file other than the
	# first one, and if so, use the number of the final epoch in
	# the log file as our slice index
	if i > 0 and endEpoch is not None:
		trainEnd = endEpoch - logs[i - 1][0]
		valEnd = endEpoch - logs[i - 1][0]

	# otherwise, this is the first epoch so no subtraction needs
	# to be done
	else:
		trainEnd = endEpoch
		valEnd = endEpoch

```

这里需要设置`trainEnd`和`valEnd`。这些临时值将用于切片。

为此，我们检查当前正在解析哪个日志文件。我们知道哪个日志正在被解析，因为我们在开始循环时枚举了这些值。

如果我们碰巧检查的不是第一个日志，我们将使用日志文件中最后一个时期的时期号作为我们的片索引(**第 72-74 行**)。

否则，不需要发生减法，所以我们简单地将`trainEnd`和`valEnd`设置为`endEpoch` ( **第 78-80 行**)。

最后但同样重要的是，我们需要更新培训和验证列表:

```py
	# update the training lists
	trainRank1.extend(bTrainRank1[0:trainEnd])
	trainRank5.extend(bTrainRank5[0:trainEnd])
	trainLoss.extend(bTrainLoss[0:trainEnd])

	# update the validation lists
	valRank1.extend(bValRank1[0:valEnd])
	valRank5.extend(bValRank5[0:valEnd])
	valLoss.extend(bValLoss[0:valEnd])

```

使用来自循环每次迭代的批列表，我们将它们以元素的方式(这在 Python 中被称为扩展)添加到各自的训练列表(**第 83-85 行**)和验证列表(**第 88-90 行**)。

在我们遍历每个日志文件之后，我们有 6 个方便的列表可以绘制。

现在，我们的数据已经在这些有用的列表中进行了解析和组织，让我们继续使用 matplotlib 构建图表:

```py
# plot the accuracies
plt.style.use("ggplot")
plt.figure()
plt.plot(np.arange(0, len(trainRank1)), trainRank1,
	label="train_rank1")
plt.plot(np.arange(0, len(trainRank5)), trainRank5,
	label="train_rank5")
plt.plot(np.arange(0, len(valRank1)), valRank1,
	label="val_rank1")
plt.plot(np.arange(0, len(valRank5)), valRank5,
	label="val_rank5")
plt.title("{}: rank-1 and rank-5 accuracy on {}".format(
	args["network"], args["dataset"]))
plt.xlabel("Epoch #")
plt.ylabel("Accuracy")
plt.legend(loc="lower right")

```

这里我们绘制了训练+验证的 1 级和 5 级精度。我们还从命令行参数中为我们的图指定了一个标题。

同样，让我们绘制训练+验证损失:

```py
# plot the losses
plt.style.use("ggplot")
plt.figure()
plt.plot(np.arange(0, len(trainLoss)), trainLoss,
	label="train_loss")
plt.plot(np.arange(0, len(valLoss)), valLoss,
	label="val_loss")
plt.title("{}: cross-entropy loss on {}".format(args["network"],
	args["dataset"]))
plt.xlabel("Epoch #")
plt.ylabel("Loss")
plt.legend(loc="upper right")
plt.show()

```

在 mxnet 0.12 和更高版本中，日志文件的格式略有变化。

主要区别是训练精度和损失现在显示在同一行。这里有一个来自第三纪元的例子，批次 500:

```py
INFO:root:Epoch[3] Batch [500]	Speed: 1997.40 samples/sec	accuracy=0.013391	top_k_accuracy_5=0.048828	cross-entropy=6.878449

```

确保向右滚动以查看**行 47** 的全部输出。

感谢澳大利亚国立大学医学院的丹尼尔·邦纳博士，我们有了一个更新的剧本:

```py
	# loop over the epochs
	for e in epochs:
		# find all rank-1 accuracies, rank-5 accuracies, and loss
		# values, then take the final entry in the list for each
		s = r'Epoch\[' + str(e) + '\].*accuracy=([0]*\.?[0-9]+)'
		rank1 = re.findall(s, rows)[-2]
		s = r'Epoch\[' + str(e) + '\].*top_k_accuracy_5=([0]*\.?[0-9]+)'
		rank5 = re.findall(s, rows)[-2]
		s = r'Epoch\[' + str(e) + '\].*cross-entropy=([0-9]*\.?[0-9]+)'
		loss = re.findall(s, rows)[-2]

		# update the batch training lists
		bTrainRank1.append(float(rank1))
		bTrainRank5.append(float(rank5))
		bTrainLoss.append(float(loss))

```

请务必查看下面的 ***“下载”*** 部分，在那里您可以下载这两个版本的脚本。

### 结果

我用 [mxnet](https://mxnet.apache.org/) 框架在 [ImageNet 数据集](http://image-net.org/)上训练了 Krizhevsky 等人的 [AlexNet](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf) CNN，在我的书《用 Python 进行计算机视觉的 [*中有详细介绍。*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)

一路上，我一边调整学习率，一边停止/开始训练过程。这个过程产生了前面提到的三个日志文件。

现在，通过一个命令，使用这篇博文中描述的方法，我已经解析了所有三个日志文件，并使用 matplotlib 生成了训练进度图:

```py
$ python plot_log.py --network AlexNet --dataset ImageNet

```

[![](img/10893f50f0ffe543dbbadf71f5a34bc8.png)](https://pyimagesearch.com/wp-content/uploads/2017/12/mxnet_plot_logs_screenshot.png)

**Figure 3:** The `plot_logs.py` script has been used to plot data from mxnet training log files using Python and matplotlib.

## 摘要

在今天的博文中，我们学习了如何解析 mxnet 日志文件，提取训练和验证信息(包括损失和准确性)，然后绘制这些信息。

解析 mxnet 日志可能有点乏味，所以我希望这篇博客文章中提供的代码可以帮助你。

如果你有兴趣学习如何使用 mxnet 库训练自己的卷积神经网络，一定要看看我的新书《用 Python 进行计算机视觉的深度学习[](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)*》的 ImageNet 包。*

 ***否则，*请务必在下面的表格中输入您的电子邮件地址*，以便在以后的博客文章发布时得到通知！*****
