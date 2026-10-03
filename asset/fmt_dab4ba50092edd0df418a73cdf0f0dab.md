
或者，您可以使用`--plot`参数为生成的精度/损失图指定一个基本文件名。当我们在脚本中遇到这些命令行参数时，我会再次指出它们。如果**第 21-32 行**对你来说像希腊语，请看我的 [argparse +命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)的博客文章。

现在，让我们建立四个重要的训练变量：

```py
# initialize the number of epochs to train for, initial learning rate,
# batch size, and image dimensions
EPOCHS = 50
INIT_LR = 1e-3
BS = 32
IMAGE_DIMS = (96, 96, 3)
```

我们在第 36-39 行设置了以下变量：

- `EPOCHS`：历元数设置为`50`。通过实验，我发现`50`时代产生了一个低损失的模型，并且没有过度适应训练集（或者尽我们所能不过度适应）。
- `INIT_LR`：我们的初始学习率设定为`0.001`。学习率控制着我们沿着梯度前进的“步伐”。较小的值表示较小的步长，较大的值表示较大的步长。我们很快就会看到，我们将使用 Adam 优化器，同时随着时间的推移逐渐降低学习率。
- `BS`：我们将以`32`的批量训练我们的网络。
- `IMAGE_DIMS`：所有输入的图像都将通过`3`通道（RGB）调整到`96 x 96`。我们正在用这些维度进行培训，我们的网络架构输入维度也反映了这些维度。当我们在后面的部分用示例图像测试我们的网络时，测试维度*必须*匹配训练维度。

我们的下一步是抓住我们的图像路径，并随机洗牌。我们还将初始化列表，分别保存图像本身以及服装类别和颜色：

```py
# grab the image paths and randomly shuffle them
print("[INFO] loading images...")
imagePaths = sorted(list(paths.list_images(args["dataset"])))
random.seed(42)
random.shuffle(imagePaths)

# initialize the data, clothing category labels (i.e., shirts, jeans,
# dresses, etc.) along with the color labels (i.e., red, blue, etc.)
data = []
categoryLabels = []
colorLabels = []
```

随后，我们将循环遍历`imagePaths`，预处理，并填充`data`、`categoryLabels`和`colorLabels`列表：

```py
# loop over the input images
for imagePath in imagePaths:
	# load the image, pre-process it, and store it in the data list
	image = cv2.imread(imagePath)
	image = cv2.resize(image, (IMAGE_DIMS[1], IMAGE_DIMS[0]))
	image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
	image = img_to_array(image)
	data.append(image)

	# extract the clothing color and category from the path and
	# update the respective lists
	(color, cat) = imagePath.split(os.path.sep)[-2].split("_")
	categoryLabels.append(cat)
	colorLabels.append(color)
```

我们开始在**第 54 行**上循环我们的`imagePaths`。

在循环内部，我们将图像加载到`IMAGE_DIMS`并调整其大小。我们还将我们的图像从 BGR 排序转换为 RGB。我们为什么要进行这种转换？回想一下我们在`build_category_branch`函数中的`FashionNet`类，我们在 Lambda 函数/层中使用了 TensorFlow 的`rgb_to_grayscale`转换。正因为如此，我们首先在**第 58 行**转换成 RGB，最终将预处理后的图像追加到`data`列表中。

接下来，仍然在循环内部，我们从当前图像所在的目录名中提取*颜色*和*类别*标签（**第 64 行**）。

要了解这一点，只需在您的终端中启动 Python，并提供一个示例`imagePath`进行实验，如下所示：

```py
$ python
>>> import os
>>> imagePath = "dataset/red_dress/00000000.jpg"
>>> (color, cat) = imagePath.split(os.path.sep)[-2].split("_")
>>> color
'red'
>>> cat
'dress'
```

当然，您可以随意组织目录结构（但是您必须修改代码）。我最喜欢的两种方法包括（1）为每个标签使用子目录，或者（2）将所有的*图像存储在一个目录中，然后创建一个 CSV 或 JSON 文件来将图像文件名映射到它们的标签。

让我们将这三个列表转换为 NumPy 数组，将标签二进制化，并将数据划分为训练和测试部分：

```py
# scale the raw pixel intensities to the range [0, 1] and convert to
# a NumPy array
data = np.array(data, dtype="float") / 255.0
print("[INFO] data matrix: {} images ({:.2f}MB)".format(
	len(imagePaths), data.nbytes / (1024 * 1000.0)))

# convert the label lists to NumPy arrays prior to binarization
categoryLabels = np.array(categoryLabels)
colorLabels = np.array(colorLabels)

# binarize both sets of labels
print("[INFO] binarizing labels...")
categoryLB = LabelBinarizer()
colorLB = LabelBinarizer()
categoryLabels = categoryLB.fit_transform(categoryLabels)
colorLabels = colorLB.fit_transform(colorLabels)

# partition the data into training and testing splits using 80% of
# the data for training and the remaining 20% for testing
split = train_test_split(data, categoryLabels, colorLabels,
	test_size=0.2, random_state=42)
(trainX, testX, trainCategoryY, testCategoryY,
	trainColorY, testColorY) = split
```

我们最后的预处理步骤——转换成 NumPy 数组并将原始像素亮度缩放到`[0, 1]`——可以在**第 70 行**上一次性完成。

我们还将`categoryLabels`和`colorLabels`转换成 NumPy 数组（**第 75 行和第 76 行**）。这是必要的，因为接下来我们将使用之前导入的 scikit-learn 的`LabelBinarizer`（**第 80-83 行**）对标签进行二值化。由于我们的网络有两个独立的分支，我们可以使用两个独立的标签二值化器——这不同于我们使用`MultiLabelBinarizer`（也来自 scikit-learn）的[多标签分类](https://pyimagesearch.com/2018/05/07/multi-label-classification-with-keras/)。

接下来，我们在数据集上执行典型的 80%训练/20%测试分割（**第 87-96 行**）。

让我们建立网络，定义我们的独立损失，并编译我们的模型：

```py
# initialize our FashionNet multi-output network
model = FashionNet.build(96, 96,
	numCategories=len(categoryLB.classes_),
	numColors=len(colorLB.classes_),
	finalAct="softmax")

# define two dictionaries: one that specifies the loss method for
# each output of the network along with a second dictionary that
# specifies the weight per loss
losses = {
	"category_output": "categorical_crossentropy",
	"color_output": "categorical_crossentropy",
}
lossWeights = {"category_output": 1.0, "color_output": 1.0}

# initialize the optimizer and compile the model
print("[INFO] compiling model...")
opt = Adam(lr=INIT_LR, decay=INIT_LR / EPOCHS)
model.compile(optimizer=opt, loss=losses, loss_weights=lossWeights,
	metrics=["accuracy"])
```

在**第 93-96 行**，我们实例化了我们的多输出`FashionNet`模型。当我们在其中创建`FashionNet`类和`build`函数时，我们剖析了这些参数，所以一定要看看我们在这里实际提供的值。

接下来，我们需要为全连接头的*每个*定义*两个* `losses`。

定义多个损失是通过使用每个分支激活层名称的字典来完成的— **这就是为什么我们在 FashionNet 实现中命名我们的输出层！**每个损失将使用分类交叉熵，这是使用 *> 2* 类训练网络进行分类时使用的标准损失方法。

我们还在单独的字典中定义*等于* `lossWeights`（同名键具有相等的值）在**第 105 行**上。在您的特定应用中，您可能希望将一个损失看得比另一个更重。

既然我们已经实例化了我们的模型并创建了我们的`losses` + `lossWeights`字典，让我们用学习率衰减（**第 109 行**）和`compile`我们的`model`（**第 110 和 111 行**）初始化`Adam`优化器。

我们的下一个模块只是开始了训练过程：

```py
# train the network to perform multi-output classification
H = model.fit(x=trainX,
	y={"category_output": trainCategoryY, "color_output": trainColorY},
	validation_data=(testX,
		{"category_output": testCategoryY, "color_output": testColorY}),
	epochs=EPOCHS,
	verbose=1)

# save the model to disk
print("[INFO] serializing network...")
model.save(args["model"], save_format="h5")
```

***2020-06-12 更新：**注意，对于 TensorFlow 2.0+我们建议明确设置`save_format="h5"`（HDF5 格式）。*

回想一下**的第 87-90 行**，我们将数据分为训练（`trainX`）和测试（`testX`）。在**第 114-119 行**，我们在提供数据的同时启动训练过程。注意第 115 行，在这里我们将标签作为字典传递。第 116 行和第 117 行也是如此，我们为验证数据传入一个 2 元组。当使用 Keras 执行多输出分类时，以这种方式传递训练和验证标签是一个*要求*。我们需要指示 Keras 哪组目标标签对应于网络的哪一个输出分支。

使用我们的命令行参数（`args["model"]`），我们将序列化的模型保存到磁盘上以备将来调用。

我们还将做同样的事情，将我们的标签二进制化器保存为序列化的 pickle 文件：

```py
# save the category binarizer to disk
print("[INFO] serializing category label binarizer...")
f = open(args["categorybin"], "wb")
f.write(pickle.dumps(categoryLB))
f.close()

# save the color binarizer to disk
print("[INFO] serializing color label binarizer...")
f = open(args["colorbin"], "wb")
f.write(pickle.dumps(colorLB))
f.close()
```

使用命令行参数路径（`args["categorybin"]`和`args["colorbin"]`），我们将两个标签二进制化器（`categoryLB`和`colorLB`）写入磁盘上的序列化 pickle 文件。

从这里开始，所有的工作都是在这个脚本中绘制结果：

```py
# plot the total loss, category loss, and color loss
lossNames = ["loss", "category_output_loss", "color_output_loss"]
plt.style.use("ggplot")
(fig, ax) = plt.subplots(3, 1, figsize=(13, 13))

# loop over the loss names
for (i, l) in enumerate(lossNames):
	# plot the loss for both the training and validation data
	title = "Loss for {}".format(l) if l != "loss" else "Total loss"
	ax[i].set_title(title)
	ax[i].set_xlabel("Epoch #")
	ax[i].set_ylabel("Loss")
	ax[i].plot(np.arange(0, EPOCHS), H.history[l], label=l)
	ax[i].plot(np.arange(0, EPOCHS), H.history["val_" + l],
		label="val_" + l)
	ax[i].legend()

# save the losses figure
plt.tight_layout()
plt.savefig("{}_losses.png".format(args["plot"]))
plt.close()
```

上述代码块负责在单独但堆叠的图上绘制每个损失函数的损失历史，包括：

- 全损
- 类别输出的损失
- 色彩输出的损失

同样，我们将在单独的图像文件中绘制精度：

```py
# create a new figure for the accuracies
accuracyNames = ["category_output_accuracy", "color_output_accuracy"]
plt.style.use("ggplot")
(fig, ax) = plt.subplots(2, 1, figsize=(8, 8))

# loop over the accuracy names
for (i, l) in enumerate(accuracyNames):
	# plot the loss for both the training and validation data
	ax[i].set_title("Accuracy for {}".format(l))
	ax[i].set_xlabel("Epoch #")
	ax[i].set_ylabel("Accuracy")
	ax[i].plot(np.arange(0, EPOCHS), H.history[l], label=l)
	ax[i].plot(np.arange(0, EPOCHS), H.history["val_" + l],
		label="val_" + l)
	ax[i].legend()

# save the accuracies figure
plt.tight_layout()
plt.savefig("{}_accs.png".format(args["plot"]))
plt.close()
```
