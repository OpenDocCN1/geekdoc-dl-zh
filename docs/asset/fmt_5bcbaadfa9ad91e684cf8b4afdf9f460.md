
输出训练、评估和验证目录的路径在第 13-15 行中指定。

在第 18 行上以列表形式指定了`CLASSES`。如前所述，我们将使用`"food"`和`"non_food"`图像。

在提取特征时，我们将把数据分成称为批次的小块。`BATCH_SIZE`指定在**线 21** 上。

最后，我们可以建立其余的路径：

```py
# initialize the label encoder file path and the output directory to
# where the extracted features (in CSV file format) will be stored
LE_PATH = os.path.sep.join(["output", "le.cpickle"])
BASE_CSV_PATH = "output"

# set the path to the serialized model after training
MODEL_PATH = os.path.sep.join(["output", "model.cpickle"])
```

我们的标签编码器路径连接在第 25 行上，其中连接路径的结果是 Linux/Mac 上的`output/le.cpickle`或 Windows 上的`output\le.cpickle`。

提取的特征将存在于`BASE_CSV_PATH`中指定路径的 CSV 文件中。

最后，我们在`MODEL_PATH`中组装导出模型文件的路径。

### 构建用于特征提取的数据集

在我们从输入图像集中提取特征之前，让我们花点时间在磁盘上组织我们的图像。

我更喜欢将磁盘上的数据集组织成以下格式：

`dataset_name/class_label/example_of_class_label.jpg`

维护此目录结构：

* 不仅在磁盘上组织我们的数据集…
* **…但是*也*使我们能够利用 Keras 的`flow_from_directory`函数，当我们在本系列教程的后面进行微调时。**

由于 Food-5K 数据集还提供了*预先提供的数据分割，*我们最终的目录结构将具有以下形式：

`dataset_name/split_name/class_label/example_of_class_label.jpg`

现在让我们继续构建我们的数据集+目录结构。

打开`build_dataset.py`文件并插入以下代码：

```py
# import the necessary packages
from pyimagesearch import config
from imutils import paths
import shutil
import os

# loop over the data splits
for split in (config.TRAIN, config.TEST, config.VAL):
	# grab all image paths in the current split
	print("[INFO] processing '{} split'...".format(split))
	p = os.path.sep.join([config.ORIG_INPUT_DATASET, split])
	imagePaths = list(paths.list_images(p))
```

我们的包装是在 2-5 线进口的。我们将在整个脚本中使用我们的`config`（**Line 2**）来调用我们的设置。其他三个导入——`paths`、`shutil`和`os`——将允许我们遍历目录、创建文件夹和复制文件。

在第 8 行，我们开始循环我们的培训、测试和验证部分。

**第 11 行和第 12 行**创建了一个所有`imagePaths`在 split 中的列表。

从这里开始，我们将继续遍历`imagePaths`：

```py
	# loop over the image paths
	for imagePath in imagePaths:
		# extract class label from the filename
		filename = imagePath.split(os.path.sep)[-1]
		label = config.CLASSES[int(filename.split("_")[0])]

		# construct the path to the output directory
		dirPath = os.path.sep.join([config.BASE_PATH, split, label])

		# if the output directory does not exist, create it
		if not os.path.exists(dirPath):
			os.makedirs(dirPath)

		# construct the path to the output image file and copy it
		p = os.path.sep.join([dirPath, filename])
		shutil.copy2(imagePath, p)
```

对于分割中的每个`imagePath`，我们继续：

* 从文件名中提取类`label`（**第 17 行和第 18 行**）。
* 根据`BASE_PATH`、`split`和`label`（**第 21 行**）构建输出目录的路径。
* 通过**线 24 和 25** 创建`dirPath`（如有必要）。
* 将图像复制到目标路径（**第 28 行和第 29 行**）。

---

既然`build_dataset.py`已经被编码，使用教程的 ***“下载”*** 部分下载源代码的档案。

然后，您可以使用以下命令执行`build_dataset.py`：

```py
$ python build_dataset.py
[INFO] processing 'training split'...
[INFO] processing 'evaluation split'...
[INFO] processing 'validation split'...
```

在这里，您可以看到我们的脚本成功执行。

要验证磁盘上的目录结构，请使用`ls`命令：

```py
$ ls dataset/
evaluation  training  validation
```

在数据集目录中，我们有培训、评估和验证部分。

在每个目录中，我们都有类别标签目录：

```py
$ ls dataset/training/
food  non_food
```

### 使用 Keras 和预训练的 CNN 从我们的数据集中提取特征

让我们转到迁移学习的实际特征提取部分。

使用预先训练的 CNN 进行特征提取的所有代码将存在于`extract_features.py`中—打开该文件并插入以下代码：

```py
# import the necessary packages
from sklearn.preprocessing import LabelEncoder
from tensorflow.keras.applications import VGG16
from tensorflow.keras.applications.vgg16 import preprocess_input
from tensorflow.keras.preprocessing.image import img_to_array
from tensorflow.keras.preprocessing.image import load_img
from pyimagesearch import config
from imutils import paths
import numpy as np
import pickle
import random
import os

# load the VGG16 network and initialize the label encoder
print("[INFO] loading network...")
model = VGG16(weights="imagenet", include_top=False)
le = None
```

在**第 2-12 行**，提取特征所需的所有包都被导入。最值得注意的是这包括`VGG16`。

**VGG16** 是我们用来进行迁移学习的卷积神经网络（CNN）（**第 3 行**）。

在第 16 行的**上，我们加载`model`，同时指定两个参数：

* `weights="imagenet"`：加载预训练的 ImageNet 权重用于迁移学习。
* `include_top=False`：我们不包括 softmax 分类器的全连接头部。换句话说，我们砍掉了网络的头。

随着重量的拨入和无头部模型的加载，我们现在准备好进行迁移学习了。我们将直接使用网络*的输出值，*将结果存储为特征向量。

最后，我们的标签编码器在**行 17** 被初始化。

让我们循环一下我们的数据分割：

```py
# loop over the data splits
for split in (config.TRAIN, config.TEST, config.VAL):
	# grab all image paths in the current split
	print("[INFO] processing '{} split'...".format(split))
	p = os.path.sep.join([config.BASE_PATH, split])
	imagePaths = list(paths.list_images(p))

	# randomly shuffle the image paths and then extract the class
	# labels from the file paths
	random.shuffle(imagePaths)
	labels = [p.split(os.path.sep)[-2] for p in imagePaths]

	# if the label encoder is None, create it
	if le is None:
		le = LabelEncoder()
		le.fit(labels)

	# open the output CSV file for writing
	csvPath = os.path.sep.join([config.BASE_CSV_PATH,
		"{}.csv".format(split)])
	csv = open(csvPath, "w")
```

每个`split`（训练、测试和验证）的循环从**第 20 行**开始。

首先，我们为`split`（**第 23 行和第 24 行**）抓取所有的`imagePaths`。

路径通过**行 28** 被随机打乱，从那里，我们的类`labels`被从路径本身中提取出来（**行 29**）。

如果有必要，我们的标签编码器被实例化和安装（**第 32-34 行**），确保我们可以将字符串类标签转换为整数。

接下来，我们构建输出 CSV 文件的路径（**第 37-39 行**）。我们将有三个 CSV 文件—每个数据分割一个。每个 CSV 将有 *N* 个行数—数据分割中的每个图像一行。

下一步是循环遍历`BATCH_SIZE`块中的`imagePaths`：

```py
	# loop over the images in batches
	for (b, i) in enumerate(range(0, len(imagePaths), config.BATCH_SIZE)):
		# extract the batch of images and labels, then initialize the
		# list of actual images that will be passed through the network
		# for feature extraction
		print("[INFO] processing batch {}/{}".format(b + 1,
			int(np.ceil(len(imagePaths) / float(config.BATCH_SIZE)))))
		batchPaths = imagePaths[i:i + config.BATCH_SIZE]
		batchLabels = le.transform(labels[i:i + config.BATCH_SIZE])
		batchImages = []
```

为了创建我们的批处理`imagePaths`，我们使用 Python 的`range`函数。该函数接受三个参数：`start`、`stop`和`step`。你可以在[这篇详解](https://realpython.com/python-range/)中读到更多关于`range`的内容。

我们的批处理将遍历整个列表`imagePaths`。`step`是我们的批量大小（`32`，除非您在配置设置中调整它）。

在**行 48 和 49** 上，使用数组切片提取当前一批图像路径和标签。然后我们的`batchImages`列表在**第 50 行**被初始化。

现在让我们继续填充我们的`batchImages`：

```py
		# loop over the images and labels in the current batch
		for imagePath in batchPaths:
			# load the input image using the Keras helper utility
			# while ensuring the image is resized to 224x224 pixels
			image = load_img(imagePath, target_size=(224, 224))
			image = img_to_array(image)

			# preprocess the image by (1) expanding the dimensions and
			# (2) subtracting the mean RGB pixel intensity from the
			# ImageNet dataset
			image = np.expand_dims(image, axis=0)
			image = preprocess_input(image)

			# add the image to the batch
			batchImages.append(image)
```

循环遍历`batchPaths`（**第 53 行**），我们将加载每个`image`，对其进行预处理，并将其聚集到`batchImages`。

`image`本身装载在**线 56** 上。

预处理包括：

* 通过**行 56** 上的`target_size`参数调整到 *224×224* 像素。
* 转换成数组格式（**第 57 行**）。
* 添加批次尺寸（**行 62**）。
* 均值减法（**第 63 行**）。

*如果这些预处理步骤出现外来，请参考[用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)。*

最后，通过**线 66** 将`image`添加到批次中。

现在，我们将通过我们的网络将该批图像传递给**以提取特征**：

```py
		# pass the images through the network and use the outputs as
		# our actual features, then reshape the features into a
		# flattened volume
		batchImages = np.vstack(batchImages)
		features = model.predict(batchImages, batch_size=config.BATCH_SIZE)
		features = features.reshape((features.shape[0], 7 * 7 * 512))
```

我们的一批图像经由**线 71 和 72 通过网络发送。**

请记住，我们已经删除了网络的全连接层头。相反，正向传播*在最大池层停止*。我们将把 max-pooling 层的输出视为一个列表`features`，也称为“特征向量”。

最大池层的输出尺寸为 *(batch_size，7 x 7 x 512)* 。因此，我们可以将`features`转换成一个形状为`(batch_size, 7 * 7 * 512)`、*、**的 NumPy 数组，将 CNN 的输出视为一个特征向量。***

让我们总结一下这个脚本：

```py
		# loop over the class labels and extracted features
		for (label, vec) in zip(batchLabels, features):
			# construct a row that exists of the class label and
			# extracted features
			vec = ",".join([str(v) for v in vec])
			csv.write("{},{}\n".format(label, vec))

	# close the CSV file
	csv.close()

# serialize the label encoder to disk
f = open(config.LE_PATH, "wb")
f.write(pickle.dumps(le))
f.close()
```

为了保持我们的批处理效率，`features`和相关的类标签被写入我们的 CSV 文件（**第 76-80 行**）。
