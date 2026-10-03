
一旦建立了虚拟环境，您就可以继续编写培训脚本了。确保您使用今天帖子的 **【下载】** 部分获取源代码和 Flowers-17 CSV 图像数据集。

打开`train.py`文件并插入以下代码：

```py
# set the matplotlib backend so figures can be saved in the background
import matplotlib
matplotlib.use("Agg")

# import the necessary packages
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.optimizers import SGD
from sklearn.preprocessing import LabelBinarizer
from sklearn.metrics import classification_report
from pyimagesearch.minivggnet import MiniVGGNet
import matplotlib.pyplot as plt
import numpy as np
```

**2-12 行**导入我们需要的包和模块。因为我们将把我们的训练图保存到磁盘上，**第 3 行**适当地设置了`matplotlib`的后端。

值得注意的进口包括`ImageDataGenerator`，它包含数据增强和图像生成器功能，以及`MiniVGGNet`，我们的 CNN，我们将培训。

让我们定义一下`csv_image_generator`函数：

```py
def csv_image_generator(inputPath, bs, lb, mode="train", aug=None):
	# open the CSV file for reading
	f = open(inputPath, "r")
```

在**第 14 行**我们定义了`csv_image_generator`。这个函数负责读取我们的 CSV 数据文件并将图像加载到内存中。它向我们的 Keras `.fit_generator`函数生成批量数据。

因此，该函数接受以下参数：

*   `inputPath`：CSV 数据集文件的路径。
*   `bs`：批量大小。我们将使用 32。
*   `lb`：一个包含我们的类标签的标签二进制化器对象。
*   `mode`：（缺省值为`"train"`）当且仅当`mode=="eval"`时，则做出特殊调整，不通过`aug`对象（如果提供的话）应用数据扩充。
*   `aug`：（默认为`None`）如果指定了增强对象，那么我们将在生成图像和标签之前应用它。

在**第 16** 行，我们将打开 CSV 数据文件进行读取。

让我们开始遍历数据行：

```py
	# loop indefinitely
	while True:
		# initialize our batches of images and labels
		images = []
		labels = []
```

CSV 文件中的每一行数据都包含一个序列化为文本字符串的图像。同样，我从 Flowers-17 数据集生成了文本字符串。此外，我知道这不是存储图像的最有效的方式，但是对于这个例子来说非常好。

我们的 Keras 发生器必须按照**第 19 行**的定义无限循环。每当需要新的一批数据时，`.fit_generator`函数将调用我们的`csv_image_generator`函数。

此外，Keras 维护着一个数据缓存/队列，确保我们正在训练的模型始终有数据可以训练。Keras 一直保持这个队列满，所以即使你已经达到了训练的总次数，记住 Keras 仍然在给数据生成器提供数据，保持数据在队列中。

一定要确保你的函数返回数据，否则，Keras 会报错说它不能从你的生成器获得更多的训练数据。

在循环的每次迭代中，我们将把我们的`images`和`labels`重新初始化为空列表（**第 21 行和第 22 行**）。

从这里开始，我们将开始向这些列表添加图像和标签，直到达到我们的批量大小：

```py
		# keep looping until we reach our batch size
		while len(images) < bs:
			# attempt to read the next line of the CSV file
			line = f.readline()

			# check to see if the line is empty, indicating we have
			# reached the end of the file
			if line == "":
				# reset the file pointer to the beginning of the file
				# and re-read the line
				f.seek(0)
				line = f.readline()

				# if we are evaluating we should now break from our
				# loop to ensure we don't continue to fill up the
				# batch from samples at the beginning of the file
				if mode == "eval":
					break

			# extract the label and construct the image
			line = line.strip().split(",")
			label = line[0]
			image = np.array([int(x) for x in line[1:]], dtype="float32")
			image = image.reshape((64, 64, 3))

			# update our corresponding batches lists
			images.append(image)
			labels.append(label)
```

让我们来看看这个循环：

*   首先，我们从文本文件对象`f`（**第 27 行**）中读取一个`line`。
*   如果`line`为空：
    *   …我们重置我们的文件指针并尝试读取一个`line`（**第 34 行和第 35 行**）。
    *   如果我们在评估`mode`，我们继续从循环`break`（**第 40 行和第 41 行**）。
*   此时，我们将从 CSV 文件中解析我们的`image`和`label`（**第 44-46 行**）。
*   我们继续调用`.reshape`将我们的 1D 数组整形为我们的图像，它是 64×64 像素，有 3 个颜色通道（**第 47 行**）。
*   最后，我们将`image`和`label`添加到它们各自的列表中，*重复这个过程，直到我们的图像批次满了*（**第 50 行和第 51 行**）。

**注：**这里做评价工作的关键是我们提供`steps`到`model.predict_generator`的数量，保证测试集中的每张图像只被预测一次。我将在教程的后面介绍如何完成这个过程。

准备好我们的图像批次和相应的标签后，我们现在可以在生成批次之前采取两个步骤：

```py
		# one-hot encode the labels
		labels = lb.transform(np.array(labels))

		# if the data augmentation object is not None, apply it
		if aug is not None:
			(images, labels) = next(aug.flow(np.array(images),
				labels, batch_size=bs))

		# yield the batch to the calling function
		yield (np.array(images), labels)
```

我们的最后步骤包括：

*   一键编码`labels`（**第 54 行**）
*   必要时应用数据扩充（**第 57-59 行**）

最后，我们的生成器根据请求将我们的图像数组和标签列表“产出”给调用函数（**Line 62**）。如果您不熟悉`yield`关键字，它被用于 Python 生成器函数，作为一种方便的快捷方式来代替构建一个消耗较少内存的迭代器类。你可以[在这里](https://wiki.python.org/moin/Generators)阅读更多关于 Python 生成器的内容。

让我们初始化我们的训练参数：

```py
# initialize the paths to our training and testing CSV files
TRAIN_CSV = "flowers17_training.csv"
TEST_CSV = "flowers17_testing.csv"

# initialize the number of epochs to train for and batch size
NUM_EPOCHS = 75
BS = 32

# initialize the total number of training and testing image
NUM_TRAIN_IMAGES = 0
NUM_TEST_IMAGES = 0
```

在本示例培训脚本中，许多初始化都是硬编码的：

*   我们的培训和测试 CSV 文件路径（**第 65 行和第 66 行**）。
*   用于训练的时期数和批量大小（**行 69 和 70**）。
*   保存训练和测试图像数量的两个变量（**行 73 和 74**）。

让我们看看下一段代码：

```py
# open the training CSV file, then initialize the unique set of class
# labels in the dataset along with the testing labels
f = open(TRAIN_CSV, "r")
labels = set()
testLabels = []

# loop over all rows of the CSV file
for line in f:
	# extract the class label, update the labels list, and increment
	# the total number of training images
	label = line.strip().split(",")[0]
	labels.add(label)
	NUM_TRAIN_IMAGES += 1

# close the training CSV file and open the testing CSV file
f.close()
f = open(TEST_CSV, "r")

# loop over the lines in the testing file
for line in f:
	# extract the class label, update the test labels list, and
	# increment the total number of testing images
	label = line.strip().split(",")[0]
	testLabels.append(label)
	NUM_TEST_IMAGES += 1

# close the testing CSV file
f.close()
```

这段代码很长，但它有三个用途：

1.  从我们的训练数据集中提取所有标签，以便我们可以随后确定唯一的标签。注意`labels`是一个`set`，它只允许唯一的条目。
2.  汇总一份`testLabels`清单。
3.  数一数`NUM_TRAIN_IMAGES`和`NUM_TEST_IMAGES`。

让我们构建我们的`LabelBinarizer`对象，并构建数据扩充对象：

```py
# create the label binarizer for one-hot encoding labels, then encode
# the testing labels
lb = LabelBinarizer()
lb.fit(list(labels))
testLabels = lb.transform(testLabels)

# construct the training image generator for data augmentation
aug = ImageDataGenerator(rotation_range=20, zoom_range=0.15,
	width_shift_range=0.2, height_shift_range=0.2, shear_range=0.15,
	horizontal_flip=True, fill_mode="nearest")
```

使用唯一的标签，我们将`.fit`我们的`LabelBinarizer`对象（**第 107 行和第 108 行**）。

我们还将继续把我们的`testLabels`转换成二进制的单热码`testLabels`（**第 109 行**）。

从那里，我们将构造`aug`，一个`ImageDataGenerator`（**行 112-114**）。我们的图像数据增强对象将随机旋转、翻转、剪切等。我们的训练图像。

现在让我们初始化我们的训练和测试图像生成器：

```py
# initialize both the training and testing image generators
trainGen = csv_image_generator(TRAIN_CSV, BS, lb,
	mode="train", aug=aug)
testGen = csv_image_generator(TEST_CSV, BS, lb,
	mode="train", aug=None)
```

我们的`trainGen`和`testGen`生成器对象使用`csv_image_generator`（**第 117-120 行**）从各自的 CSV 文件生成图像数据。

注意细微的相似和不同之处：

*   我们对两个生成器都使用了`mode="train"`
*   只有`trainGen`会执行数据扩充

让我们用 Keras 初始化+编译我们的 MiniVGGNet 模型，并开始训练：

```py
# initialize our Keras model and compile it
model = MiniVGGNet.build(64, 64, 3, len(lb.classes_))
opt = SGD(lr=1e-2, momentum=0.9, decay=1e-2 / NUM_EPOCHS)
model.compile(loss="categorical_crossentropy", optimizer=opt,
	metrics=["accuracy"])

# train the network
print("[INFO] training w/ generator...")
H = model.fit(
	x=trainGen,
	steps_per_epoch=NUM_TRAIN_IMAGES // BS,
	validation_data=testGen,
	validation_steps=NUM_TEST_IMAGES // BS,
	epochs=NUM_EPOCHS)
```

**2020-05-13 更新：**本帖现已兼容 TensorFlow 2+！我们不再使用`.fit_generator`函数；相反，我们使用`.fit`方法。

**第 123-126 行**编译我们的模型。我们正在使用一个随机梯度下降优化器，它的初始学习速率为`1e-2`。学习率衰减应用于每个时期。使用分类交叉熵是因为我们有两个以上的类（否则会使用二进制交叉熵）。请务必参考我的 [Keras 教程](https://pyimagesearch.com/2018/09/10/keras-tutorial-how-to-get-started-with-keras-deep-learning-and-python/)进行额外阅读。

在**行 130-135** 我们调用`.fit`开始训练。

`trainGen`生成器对象负责向`.fit`函数生成批量数据和标签。

**请注意我们如何根据图像数量和批次大小计算每个时期的步骤和验证步骤。**我们提供`steps_per_epoch`值是非常重要的，否则 Keras 将不知道一个纪元何时开始，另一个纪元何时开始。

现在让我们来评估培训的结果：
