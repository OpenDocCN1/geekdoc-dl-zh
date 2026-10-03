
# 使用 Python 和 Keras 训练 LeNet

## 导入必要的包

```py
# import the necessary packages
from pyimagesearch.cnn.networks.lenet import LeNet
from sklearn.model_selection import train_test_split
from keras.datasets import mnist
from keras.optimizers import SGD
from keras.utils import np_utils
from keras import backend as K
import numpy as np
import argparse
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-s", "--save-model", type=int, default=-1,
	help="(optional) whether or not model should be saved to disk")
ap.add_argument("-l", "--load-model", type=int, default=-1,
	help="(optional) whether or not pre-trained model should be loaded")
ap.add_argument("-w", "--weights", type=str,
	help="(optional) path to weights file")
args = vars(ap.parse_args())
```

**第 2-10 行**处理导入我们需要的 Python 包。注意我们是如何从`cnn`和`pyimagesearch`的`networks`子模块中导入我们的`LeNet`类的。

**注意:** 如果你正在关注这篇博文并打算执行代码，请使用本文底部的“下载”部分。为了保持这篇文章的简洁，我省略了`__init__.py`更新，这些更新可能会让新的 Python 开发者感到困惑。

从那里，**行 13-20** 解析三个可选的命令行参数，下面详细介绍了每个参数：

- `--save-model`：一个指示变量，用于指定在训练 LeNet 之后，我们是否应该*保存*我们的模型到磁盘。
- `--load-model`：另一个指示变量，这次指定我们是否应该*从磁盘中加载*一个预先训练好的模型。
- `--weights`：在提供了`--save-model`的情况下，`--weights-path`应该指向我们要*保存*序列化模型的地方。在提供了`--load-model`的情况下，`--weights`应该指向预先存在的权重文件在我们系统中的位置。

## 加载 MNIST 数据集

我们现在准备加载 MNIST 数据集，并将其划分为训练和测试部分：

```py
# grab the MNIST dataset (if this is your first time running this
# script, the download may take a minute -- the 55MB MNIST dataset
# will be downloaded)
print("[INFO] downloading MNIST...")
((trainData, trainLabels), (testData, testLabels)) = mnist.load_data()

# if we are using "channels first" ordering, then reshape the
# design matrix such that the matrix is:
# num_samples x depth x rows x columns
if K.image_data_format() == "channels_first":
	trainData = trainData.reshape((trainData.shape[0], 1, 28, 28))
	testData = testData.reshape((testData.shape[0], 1, 28, 28))

# otherwise, we are using "channels last" ordering, so the design
# matrix shape should be: num_samples x rows x columns x depth
else:
	trainData = trainData.reshape((trainData.shape[0], 28, 28, 1))
	testData = testData.reshape((testData.shape[0], 28, 28, 1))

# scale data to the range of [0, 1]
trainData = trainData.astype("float32") / 255.0
testData = testData.astype("float32") / 255.0
```

**第 26 行**从磁盘加载 MNIST 数据集。如果这是您第一次使用`"MNIST Original"`字符串调用`fetch_mldata`函数，那么需要下载 MNIST 数据集。MNIST 数据集是一个 55MB 的文件，因此根据您的互联网连接，下载可能需要几秒到几分钟的时间。

**第 31-39 行**处理“通道优先”或“通道最后”实施的整形数据。例如，TensorFlow 支持“通道最后”排序。

最后，**行 42-43** 执行训练和测试分割，使用 2/3 的数据进行训练，剩余的 1/3 用于测试。我们还将图像从范围*[0，255]*缩小到*[0，1.0]*，这是一种常见的缩放技术。

## 处理标签

下一步是处理我们的标签，以便它们可以用于分类交叉熵损失函数：

```py
# transform the training and testing labels into vectors in the
# range [0, classes] -- this generates a vector for each label,
# where the index of the label is set to `1` and all other entries
# to `0`; in the case of MNIST, there are 10 class labels
trainLabels = np_utils.to_categorical(trainLabels, 10)
testLabels = np_utils.to_categorical(testLabels, 10)

# initialize the optimizer and model
print("[INFO] compiling model...")
opt = SGD(lr=0.01)
model = LeNet.build(numChannels=1, imgRows=28, imgCols=28,
	numClasses=10,
	weightsPath=args["weights"] if args["load_model"] > 0 else None)
model.compile(loss="categorical_crossentropy", optimizer=opt,
	metrics=["accuracy"])
```

**第 49 行和第 50 行**处理我们的训练和测试标签（即，MNIST 数据集中每幅图像的“地面真相”标签）。

由于我们正在使用[分类交叉熵损失函数](https://jamesmccaffrey.wordpress.com/2013/11/05/why-you-should-use-cross-entropy-error-instead-of-classification-error-or-mean-squared-error-for-neural-network-classifier-training/)，我们需要应用`to_categorical`函数，将我们的标签从*整数*转换为*向量*，其中每个向量的范围从`[0, classes]`开始。该函数为*的每个*类标签生成一个向量，其中正确标签的索引被设置为 *1*，所有其他条目被设置为 *0*。

在 MNIST 数据集的情况下，我们有 10 个类标签，因此每个标签现在被表示为一个 *10-d* 向量。例如，考虑培训标签*“3”*。在应用了`to_categorical`函数后，我们的向量现在看起来像这样：

```py
[0, 0, 0, 1, 0, 0, 0, 0, 0, 0]
```

注意向量中的所有条目都是零*，除了现在被设置为 1 的第三个索引的*。

我们将使用[随机梯度下降（SGD）](https://en.wikipedia.org/wiki/Stochastic_gradient_descent)来训练我们的网络，学习速率为`0.01`（**第 54 行**）。分类交叉熵将用作我们的损失函数，这是处理具有两个以上类别标签的数据集时的一个相当标准的选择。然后我们的模型被编译并加载到内存的第 55-59 行**上**。

## 训练 LeNet 模型

我们现在准备好构建我们的`LeNet`架构，可选地从磁盘加载任何预训练的权重，然后训练我们的网络：

```py
# only train and evaluate the model if we *are not* loading a
# pre-existing model
if args["load_model"] < 0:
	print("[INFO] training...")
	model.fit(trainData, trainLabels, batch_size=128, epochs=20,
		verbose=1)

	# show the accuracy on the testing set
	print("[INFO] evaluating...")
	(loss, accuracy) = model.evaluate(testData, testLabels,
		batch_size=128, verbose=1)
	print("[INFO] accuracy: {:.2f}%".format(accuracy * 100))
```

在`--load-model` *没有供给*的情况下，我们需要训练我们的网络（**63 线**）。

训练我们的网络是通过调用实例化的`model`（**第 65 和 66 行**）的`.fit`方法来完成的。我们将允许我们的网络训练 **20 个时期**（表示我们的网络将“看到”每个训练示例总共 20 次，以学习每个数字类别的区分过滤器）。

然后，我们根据测试数据（**第 70-72 行**）评估我们的网络，并将结果显示到我们的终端上。

## 保存模型权重

接下来，我们检查是否应该将网络权重序列化到文件中，这样我们就可以运行`lenet_mnist.py`脚本*后续的*，而不必从头开始重新训练网络：

```py
# check to see if the model should be saved to file
if args["save_model"] > 0:
	print("[INFO] dumping weights to file...")
	model.save_weights(args["weights"], overwrite=True)
```

## 评估模型

我们的最后一个代码块处理从我们的测试集中随机选择几个数字，然后将它们通过我们训练过的 LeNet 网络进行分类：

```py
# randomly select a few testing digits
for i in np.random.choice(np.arange(0, len(testLabels)), size=(10,)):
	# classify the digit
	probs = model.predict(testData[np.newaxis, i])
	prediction = probs.argmax(axis=1)

	# extract the image from the testData if using "channels_first"
	# ordering
	if K.image_data_format() == "channels_first":
		image = (testData[i][0] * 255).astype("uint8")

	# otherwise we are using "channels_last" ordering
	else:
		image = (testData[i] * 255).astype("uint8")

	# merge the channels into one image
	image = cv2.merge([image] * 3)

	# resize the image from a 28 x 28 image to a 96 x 96 image so we
	# can better see it
	image = cv2.resize(image, (96, 96), interpolation=cv2.INTER_LINEAR)

	# show the image and prediction
	cv2.putText(image, str(prediction[0]), (5, 20),
				cv2.FONT_HERSHEY_SIMPLEX, 0.75, (0, 255, 0), 2)
	print("[INFO] Predicted: {}, Actual: {}".format(prediction[0],
		np.argmax(testLabels[i])))
	cv2.imshow("Digit", image)
	cv2.waitKey(0)
```

对于每个随机选择的数字，我们使用 LeNet 模型对图像进行分类（**第 82 行**）。

我们网络的实际`prediction`是通过寻找*最大概率* *的类标签的索引得到的。*记住，我们的网络将通过 softmax 函数返回一组概率，每个类别标签一个——因此网络的实际“预测”是具有最大概率的类别标签。

**第 87-103 行**处理将 *28 x 28* 图像调整到 *96 x 96* 像素，这样我们可以更好地可视化它，然后在`image`上绘制`prediction`。

最后，**行 104-107** 将结果显示到我们的屏幕上。

## 用 Python 和 Keras 训练 LeNet

为了在 MNIST 数据集上训练 LeNet，请确保您已经使用本教程底部的 ***【下载】*** 表单下载了源代码。这个`.zip`文件包含了我在本教程中详述的所有代码——此外，这些代码被组织在我在上面详述的*相同的项目结构*中，其中*确保*将在您的系统上正确运行（[假设您已经正确配置了您的环境](https://pyimagesearch.com/2016/07/18/installing-keras-for-deep-learning/)）。

下载完`.zip`代码档案后，您可以通过执行以下命令在 MNIST 上训练 LeNet：

```py
$ python lenet_mnist.py --save-model 1 --weights output/lenet_weights.hdf5
```

我在下面包括了我的机器的输出：

[![Figure 3: Training LeNet on the MNIST dataset on my Titan X takes approximately 3 seconds per epoch. After 20 epochs, LeNet is reaching 98.90% classification accuracy on the training data and 98.49% accuracy on the testing data.](img/73829eb6972326b33b210f9bbb4bd65b.png)](https://pyimagesearch.com/wp-content/uploads/2016/06/lenet_training.jpg)

**Figure 3:** Training LeNet on the MNIST dataset on my Titan X takes approximately 3 seconds per epoch. After 20 epochs, LeNet is reaching 98.90% classification accuracy on the training data and 98.49% accuracy on the testing data.

在我的 Titan X GPU 上，每个历元大约需要 3 秒钟，允许*整个训练过程*在大约 60 秒内完成。

仅经过 20 个历元，LeNet 在 MNIST 数据集— *上的分类准确率就达到了**98.49%【一点也不差，计算时间仅 60 秒！】**

**注意：** 如果你在我们的 CPU 而不是 GPU 上执行`lenet_mnist.py`脚本，预计每历元时间会跳到 **70-90 秒**。仍然有可能在你的 CPU 上训练 LeNet，只是需要多花一点时间。

## 使用 Python 和 Keras 评估 LeNet

下面，我提供了一些来自我们 LeNet + MNIST 实施的示例评估图片：

![Figure 4: Applying LeNet to classify a digit from the MNIST dataset.](img/de6bc8f2e169f716d2cfb3d46c2b90e0.png)

**Figure 4:** Applying LeNet to classify a digit from the MNIST dataset.

在上图中，我们能够正确地将数字分类为*“6”*。

在这张图片中，LeNet 正确地将数字识别为*“2”*：
