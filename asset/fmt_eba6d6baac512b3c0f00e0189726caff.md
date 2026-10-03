
# 使用 Keras 和 Creme 进行增量学习

## 加载 ResNet50 网络

```py
# load the ResNet50 network and store the batch size in a convenience
# variable
print("[INFO] loading network...")
model = ResNet50(weights="imagenet", include_top=False)
bs = args["batch_size"]
```

在第 27 行，我们加载`model`，同时指定两个参数：

- `weights="imagenet"`：加载预训练的 ImageNet 权重用于迁移学习。
- `include_top=False`：我们**不包括 softmax 分类器的全连接头**。换句话说，我们砍掉了网络的头。

加载了权重，加载了没有头部的模型，我们现在可以进行迁移学习了。我们将直接使用网络的输出值，将结果存储为特征向量。

我们的每个特征向量将是 100,352 维（即*7×7×2048*，这是没有 FC 层报头的 ResNet50 的输出体积的尺寸）。

## 提取图像路径和标签

从这里，让我们拿起`imagePaths`并提取我们的标签：

```py
# grab all image paths in the input directory and randomly shuffle
# the paths
imagePaths = list(paths.list_images(args["dataset"]))
random.seed(42)
random.shuffle(imagePaths)

# extract the class labels from the image paths, then encode the
# labels
labels = [p.split(os.path.sep)[-1].split(".")[0] for p in imagePaths]
le = LabelEncoder()
labels = le.fit_transform(labels)
```

在第 32-34 行，我们继续抓取所有`imagePaths`并随机洗牌。

从那里，我们的类`labels`被从路径本身中提取出来（第 38 行）。每个图像路径的格式为：

- `train/cat.0.jpg`
- `train/dog.0.jpg`
- *等。*

在 Python 解释器中，我们可以测试第 38 行的完整性。随着您开发解析+列表理解，您的解释器可能如下所示：

```py
$ python
>>> import os
>>> label = "train/cat.0.jpg".split(os.path.sep)[-1].split(".")[0]
>>> label
'cat'
>>> imagePaths = ["train/cat.0.jpg", "train/dog.0.jpg", "train/dog.1.jpg"]
>>> labels = [p.split(os.path.sep)[-1].split(".")[0] for p in imagePaths]
>>> labels
['cat', 'dog', 'dog']
>>>
```

第 39 行和第 40 行然后实例化并安装我们的标签编码器，确保我们可以将字符串类标签转换为整数。

## 定义 CSV 列并写入文件

让我们定义 CSV 列并将它们写入文件：

```py
# define our set of columns
cols = ["feat_{}".format(i) for i in range(0, 7 * 7 * 2048)]
cols = ["class"] + cols

# open the CSV file for writing and write the columns names to the
# file
csv = open(args["csv"], "w")
csv.write("{}\n".format(",".join(cols)))
```

我们将把提取的特征写入一个 CSV 文件。

Creme 库要求 CSV 文件有一个标题，并包含每个列的名称，即：

1. 类别标签的列名
2. 每个功能的名称

第 43 行为每个 *7 x 7 x 2048 = 100,352* 特征创建列名，而第 44 行定义类名列（将存储类标签）。

因此，我们的 CSV 文件的前*五行*和*十列*将如下所示：

```py
$ head -n 5 features.csv | cut -d ',' -f 1-10
class,feat_0,feat_1,feat_2,feat_3,feat_4,feat_5,feat_6,feat_7,feat_8
1,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0
1,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0
0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0
0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0
```

注意`class`是第一列。然后这些列从`feat_0`一直延伸到`feat_100351`，总共有 100,352 个特征。如果您编辑该命令以打印 10 列以上——比方说 5000 列——那么您会看到并非所有的值都是 0。

## 批量处理图像

接下来，让我们分批循环查看图像：

```py
# loop over the images in batches
for (b, i) in enumerate(range(0, len(imagePaths), bs)):
	# extract the batch of images and labels, then initialize the
	# list of actual images that will be passed through the network
	# for feature extraction
	print("[INFO] processing batch {}/{}".format(b + 1,
		int(np.ceil(len(imagePaths) / float(bs)))))
	batchPaths = imagePaths[i:i + bs]
	batchLabels = labels[i:i + bs]
	batchImages = []
```

我们将以`bs`（线 52）的批量循环`imagePaths`。

第 58 和 59 行然后抓取该批路径和标签，而第 60 行初始化一个列表来保存该批图像。

### 遍历当前批处理

让我们遍历当前批处理：

```py
	# loop over the images and labels in the current batch
	for imagePath in batchPaths:
		# load the input image using the Keras helper utility while
		# ensuring the image is resized to 224x224 pixels
		image = load_img(imagePath, target_size=(224, 224))
		image = img_to_array(image)

		# preprocess the image by (1) expanding the dimensions and
		# (2) subtracting the mean RGB pixel intensity from the
		# ImageNet dataset
		image = np.expand_dims(image, axis=0)
		image = imagenet_utils.preprocess_input(image)

		# add the image to the batch
		batchImages.append(image)
```

循环遍历批处理中的路径（行 63），我们将加载每个`image`，对其进行预处理，并将其聚集到`batchImages`。`image`本身装载在线 66 上。

我们将通过以下方式对图像进行预处理：

- 通过线 66 上的`target_size`参数调整到 *224×224* 像素。
- 转换成数组格式（第 67 行）。
- 添加批次尺寸（行 72）。
- 执行均值减法（第 73 行）。

**注：** 如果这些预处理步骤出现在国外，请参考[用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)我在那里详细讲述。

最后，通过线 76 将`image`添加到批次中。

## 提取特征

为了**提取特征**，我们现在将通过我们的网络传递这批图像：

```py
	# pass the images through the network and use the outputs as our
	# actual features, then reshape the features into a flattened
	# volume
	batchImages = np.vstack(batchImages)
	features = model.predict(batchImages, batch_size=bs)
	features = features.reshape((features.shape[0], 7 * 7 * 2048))

	# loop over the class labels and extracted features
	for (label, vec) in zip(batchLabels, features):
		# construct a row that consists of the class label and extracted
		# features
		vec = ",".join([str(v) for v in vec])
		csv.write("{},{}\n".format(label, vec))

# close the CSV file
csv.close()
```

我们的一批图像经由线 81 和 82 通过网络发送。

请记住，我们已经删除了网络的全连接头层。相反，正向传播*在平均池层之前停止*。我们将把这一层的输出视为一个列表`features`，也称为“特征向量”。

卷的输出维度为 *(batch_size, 7 x 7 x, 2048)*。因此，我们可以将`features`转换成一个形状为`(batch_size, 7 * 7 * 2048)`的 NumPy 数组，将 CNN 的输出视为一个特征向量。

为了保持我们的批处理效率，`features`和相关的类标签被写入我们的 CSV 文件（第 86-90 行）。

在 CSV 文件中，类`label`是每一行中的第一个字段（使我们能够在训练期间轻松地从该行中提取它）。特征`vec`如下。

特征 CSV 文件通过第 93 行关闭，这是我们脚本的最后一步。

## 使用 Keras 进行特征提取

现在我们已经编码了`extract_features.py`，让我们将它应用到我们的数据集。

确保你有：

1. 使用本教程的 ***【下载】*** 部分下载源代码。
2. 从 [Kaggle 的网站](https://www.kaggle.com/c/dogs-vs-cats)下载了狗与猫的数据集。

打开终端并执行以下命令：

```py
$ python extract_features.py --dataset train --csv features.csv
Using TensorFlow backend.
[INFO] loading network...
[INFO] processing batch 1/782
[INFO] processing batch 2/782
[INFO] processing batch 3/782
...
[INFO] processing batch 780/782
[INFO] processing batch 781/782
[INFO] processing batch 782/782
```

使用 NVIDIA K80 GPU，整个特征提取过程花费了**20 分 45 秒**。

你也可以使用你的 CPU，但是记住特征提取过程将花费*更长的时间*。

在您的脚本完成运行后，看看`features.csv`的输出大小：

```py
$ ls -lh features.csv 
-rw-rw-r-- 1 ubuntu ubuntu 12G Jun  10 11:16 features.csv
```

**生成的文件超过 12GB！**

如果我们将该文件加载到 RAM 中，假设特征向量为 32 位浮点数，***我们将需要 10.03GB！***

你的机器可能有也可能没有那么多内存…但这不是重点。最终，您会遇到一个太大的数据集，无法在主存中处理。到时候，你需要使用增量学习。

## 使用 Creme 的增量学习

如果您正在学习本教程，那么我将假设您已经使用 Keras 和 ResNet50（在 ImageNet 上进行了预训练）从狗和猫的数据集中提取了特征。

但是现在呢？

我们假设提取的特征向量的整个数据集太大，不适合内存— **我们如何在这些数据上训练机器学习分类器？**

打开`train_incremental.py`文件，让我们看看：

```py
# import the necessary packages
from creme.linear_model import LogisticRegression
from creme.multiclass import OneVsRestClassifier
from creme.preprocessing import StandardScaler
from creme.compose import Pipeline
from creme.metrics import Accuracy
from creme import stream
import argparse
```

第 2-8 行导入使用 Creme 进行增量学习所需的包。我们将利用 Creme 对`LogisticRegression`的实现。Creme 的`stream`模块包括一个超级方便的 CSV 数据生成器。在整个培训过程中，我们将使用 Creme 内置的`metrics`工具计算并打印出当前的`Accuracy`。

现在让我们使用 [argparse 来解析我们的命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

```py
# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-c", "--csv", required=True,
	help="path to features CSV file")
ap.add_argument("-n", "--cols", type=int, required=True,
	help="# of feature columns in the CSV file (excluding class column")
args = vars(ap.parse_args())
```

我们的两个命令行参数包括：

- `--csv`：输入 CSV 特征文件的路径。
- `--cols`：我们的特征向量的维数（即我们的特征向量有多少列）。

现在我们已经解析了我们的命令行参数，我们需要指定 CSV 文件的数据类型来正确使用 Creme 的`stream`模块：

```py
# construct our data dictionary which maps the data types of the
# columns in the CSV file to built-in data types
print("[INFO] building column names...")
types = {"feat_{}".format(i): float for i in range(0, args["cols"])}
types["class"] = int
```

第 21 行为 CSV 的每个特性列构建了一个数据类型（浮点）列表。我们将有 100,352 辆车。

类似地，第 22 行指定我们的`class`列是整数类型。

接下来，让我们初始化数据生成器并构建管道：

```py
# create a CSV data generator for the extracted Keras features
dataset = stream.iter_csv(args["csv"], target="class", converters=types)

# construct our pipeline
model = Pipeline([
	("scale", StandardScaler()),
	("learn", OneVsRestClassifier(classifier=LogisticRegression()))
])
```

第 25 行创建一个 CSV 迭代器，它将`stream`特征+类标签添加到我们的模型中。

第 28-31 行然后构建模型管道，它：

- 首先执行标准缩放（缩放数据以使平均值和单位方差为零）。
- 然后以增量方式（一次一个数据点）训练我们的逻辑回归模型。

逻辑回归是一个**二元分类器，这意味着它只能用于预测两个类别**（这正是狗和猫的数据集）。
