
# 数据并行训练推理脚本解析

```py
# calculate the inverse mean and standard deviation
invMean = [-m/s for (m, s) in zip(config.MEAN, config.STD)]
invStd = [1/s for s in config.STD]

# define our denormalization transform
deNormalize = transforms.Normalize(mean=invMean, std=invStd)

# create test data loader
(testDS, testLoader) = create_dataloaders.get_dataloader(config.TEST,
	transforms=testTransform, bs=BATCH_SIZE, shuffle=True)

# load up the DenseNet121 model
baseModel = models.densenet121(pretrained=True)

# initialize our food classifier
model = FoodClassifier(baseModel, len(testDS.classes))

# load the model state
model.load_state_dict(torch.load(config.MODEL_PATH))
```

理解我们为什么计算第 30 和 31 行的反均值和反标准差值很重要。这是因为我们的`torchvision.transforms`实例在数据集被插入模型之前对其进行了规范化。所以，为了把图像变回原来的形式，我们要预先计算这些值。我们很快就会看到这些是如何使用的！

用这些值，我们创建一个`torchvision.transforms.Normalize`实例供以后使用（第 34 行）。接下来，我们在第 37 和 38 行使用`create_dataloaders`方法创建我们的测试数据集和数据加载器。

注意，我们已经在`train_distributed.py`中保存了训练好的模型状态。接下来，我们将像在训练脚本中一样初始化模型（第 41-44 行），并使用`model.load_state_dict`函数将训练好的模型权重插入到初始化的模型（第 47 行）。

```py
# if we have more than one GPU then parallelize the model
if NUM_GPU > 1:
	model = nn.DataParallel(model)

# move the model to the device and set it in evaluation mode
model.to(config.DEVICE)
model.eval()

# grab a batch of test data
batch = next(iter(testLoader))
(images, labels) = (batch[0], batch[1])

# initialize a figure
fig = plt.figure("Results", figsize=(10, 10 * NUM_GPU))
```

我们使用`nn.DataParallel`重复并行化模型，并将模型设置为评估模式（第 50-55 行）。因为我们将处理单个数据点，所以我们不需要遍历整个测试数据集。相反，我们将使用`next(iter(loader))`（第 58 行和第 59 行）抓取一批测试数据。您可以运行此功能（直到发生器用完批次）来随机化批次选择。

```py
# switch off autograd
with torch.no_grad():
	# send the images to the device
	images = images.to(config.DEVICE)

	# make the predictions
	preds = model(images)

	# loop over all the batch
	for i in range(0, BATCH_SIZE):
		# initialize a subplot
		ax = plt.subplot(BATCH_SIZE, 1, i + 1)

		# grab the image, de-normalize it, scale the raw pixel
		# intensities to the range [0, 255], and change the channel
		# ordering from channels first to channels last
		image = images[i]
		image = deNormalize(image).cpu().numpy()
		image = (image * 255).astype("uint8")
		image = image.transpose((1, 2, 0))

		# grab the ground truth label
		idx = labels[i].cpu().numpy()
		gtLabel = testDS.classes[idx]

		# grab the predicted label
		pred = preds[i].argmax().cpu().numpy()
		predLabel = testDS.classes[pred]

		# add the results and image to the plot
		info = "Ground Truth: {}, Predicted: {}".format(gtLabel,
			predLabel)
		plt.imshow(image)
		plt.title(info)
		plt.axis("off")

	# show the plot
	plt.tight_layout()
	plt.show()
```

同样，由于我们不打算改变模型的权重，我们关闭了自动渐变功能（第 65 行），并将测试图像刷新到我们的设备中。最后，在第 70 行，我们直接对批量图像进行模型预测。

在批处理的图像中循环，我们选择单个图像，反规格化它们，放大它们的值并改变它们的尺寸顺序（第 80-83 行）。如果我们显示图像，改变尺寸是必要的，因为 PyTorch 选择将其模块设计为接受通道优先输入。也就是说，我们刚从`torchvision.transforms`出来的图像现在是`Channels * Height * Width`。为了显示它，我们必须以`Height * Width * Channels`的形式重新排列维度。

我们使用图像的单独标签，通过使用`testDS.classes`（第 86 行和第 87 行）来获得类的名称。接下来，我们得到单个图像的预测类别（第 90 行和第 91 行）。最后，我们比较单个图像的真实和预测标签（第 94-98 行）。

这就结束了我们的数据并行训练的推理脚本！

## 数据并行训练模型的 PyTorch 可视化

让我们看看我们的推理脚本`distributed_inference.py`绘制的一些结果。

由于我们已经在推理脚本中采用了 4 的批次大小，我们的绘图将显示当前批次的图片。

发送给我们的推理脚本的那批数据包含：牡蛎壳的图像（图 6）、薯条的图像（图 7）、包含肉的图像（图 8）和巧克力蛋糕的图像（图 9）。

这里我们看到 3 个预测是正确的，共 4 个。这一点，加上我们完整的测试集分数，告诉我们使用 PyTorch 的数据并行非常有效！

## 总结

在今天的教程中，我们领略了 PyTorch 的大量分布式训练程序。就内部工作而言，`nn.DataParallel`可能不是其他分布式培训程序中最有效或最快的，但它肯定是一个很好的起点！它很容易理解，只需要一行代码就可以实现。正如我之前提到的，其他过程需要更多的代码，但是它们是为了更有效地处理事情而创建的。

`nn.DataParallel`的一些非常明显的问题是：

- 创建整个模型实例本身的冗余
- 当模型变得太大而不适合时无法工作
- 当可用的 GPU 不同时，无法自适应地调整训练

尤其是在处理大型架构时，模型并行是首选，在这种情况下，您可以在 GPU 之间划分模型层。

也就是说，如果你的系统中有多个 GPU，那么使用`nn.DataParallel`充分利用你的系统所能提供的每一点计算能力。

我希望本教程对你有足够的帮助，为你从整体上掌握分布式培训的好奇心铺平道路！

### 引用信息

Chakraborty, D. "PyTorch 分布式培训简介", *PyImageSearch*, 2021, [https://pyimagesearch.com/2021/10/18/introduction-to-distributed-training-in-pytorch/](https://pyimagesearch.com/2021/10/18/introduction-to-distributed-training-in-pytorch/)

```
@article{Chakraborty_2021_Distributed,
  author = {Devjyoti Chakraborty},
  title = {Introduction to Distributed Training in {PyTorch}},
  journal = {PyImageSearch},
  year = {2021},
  note = {https://pyimagesearch.com/2021/10/18/introduction-to-distributed-training-in-pytorch/}
}
```

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！**
