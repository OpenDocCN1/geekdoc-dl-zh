
```py
# set the matplotlib backend so figures can be saved in the background
import matplotlib
matplotlib.use("Agg")

# import the necessary packages
from pyimagesearch.learningratefinder import LearningRateFinder
from pyimagesearch.minigooglenet import MiniGoogLeNet
from pyimagesearch.clr_callback import CyclicLR
from pyimagesearch import config
from sklearn.preprocessing import LabelBinarizer
from sklearn.metrics import classification_report
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.optimizers import SGD
from tensorflow.keras.datasets import fashion_mnist
import matplotlib.pyplot as plt
import numpy as np
import argparse
import cv2
import sys
```

**2-19 行**导入我们需要的包。注意我们如何导入我们的`LearningRateFinder`以及我们的`CyclicLR`回调。我们将在`fashion_mnist`训练`MiniGoogLeNet`。要了解更多关于数据集的信息，请务必阅读《时尚 MNIST 与 Keras》和《深度学习》。

让我们继续[解析命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

```py
# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-f", "--lr-find", type=int, default=0,
	help="whether or not to find optimal learning rate")
args = vars(ap.parse_args())
```

我们有一个单独的命令行参数，`--lr-find`，一个标志，指示是否找到最优的学习速率。

接下来，让我们准备数据：

```py
# load the training and testing data
print("[INFO] loading Fashion MNIST data...")
((trainX, trainY), (testX, testY)) = fashion_mnist.load_data()

# Fashion MNIST images are 28x28 but the network we will be training
# is expecting 32x32 images
trainX = np.array([cv2.resize(x, (32, 32)) for x in trainX])
testX = np.array([cv2.resize(x, (32, 32)) for x in testX])

# scale the pixel intensities to the range [0, 1]
trainX = trainX.astype("float") / 255.0
testX = testX.astype("float") / 255.0

# reshape the data matrices to include a channel dimension (required
# for training)
trainX = trainX.reshape((trainX.shape[0], 32, 32, 1))
testX = testX.reshape((testX.shape[0], 32, 32, 1))

# convert the labels from integers to vectors
lb = LabelBinarizer()
trainY = lb.fit_transform(trainY)
testY = lb.transform(testY)

# construct the image generator for data augmentation
aug = ImageDataGenerator(width_shift_range=0.1,
	height_shift_range=0.1, horizontal_flip=True,
	fill_mode="nearest")
```

在这里我们：

*   加载时尚 MNIST 数据集（**第 29 行**）。
*   在第 33 行和第 34 行上，将每个图像从 *28×28* 图像调整为 *32×32* 图像（我们的网络期望的输入）。
*   将像素强度缩放到范围 *[0，1]*（**第 37 行和第 38 行**）。
*   二进制化标签（**第 46-48 行**）。
*   构造我们的数据扩充对象（**第 51-53 行**）。在我的[以前的帖子](https://pyimagesearch.com/tag/data-augmentation/)中以及在*的 [*的*实践者包中阅读更多关于使用 Python](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)* 进行计算机视觉深度学习的信息。

从这里，我们可以`compile`我们的`model`：

```py
# initialize the optimizer and model
print("[INFO] compiling model...")
opt = SGD(lr=config.MIN_LR, momentum=0.9)
model = MiniGoogLeNet.build(width=32, height=32, depth=1, classes=10)
model.compile(loss="categorical_crossentropy", optimizer=opt,
	metrics=["accuracy"])
```

我们的`model`是用`SGD`（随机梯度下降）优化编译的。我们使用`"categorical_crossentropy"`损失，因为我们有 **> 2** 职业。如果您的数据集只有 2 个类，请务必使用`"binary_crossentropy"`。

下面的 if-then 块处理我们寻找最佳学习率时的情况：

```py
# check to see if we are attempting to find an optimal learning rate
# before training for the full number of epochs
if args["lr_find"] > 0:
	# initialize the learning rate finder and then train with learning
	# rates ranging from 1e-10 to 1e+1
	print("[INFO] finding learning rate...")
	lrf = LearningRateFinder(model)
	lrf.find(
		aug.flow(trainX, trainY, batch_size=config.BATCH_SIZE),
		1e-10, 1e+1,
		stepsPerEpoch=np.ceil((len(trainX) / float(config.BATCH_SIZE))),
		batchSize=config.BATCH_SIZE)

	# plot the loss for the various learning rates and save the
	# resulting plot to disk
	lrf.plot_loss()
	plt.savefig(config.LRFIND_PLOT_PATH)

	# gracefully exit the script so we can adjust our learning rates
	# in the config and then train the network for our full set of
	# epochs
	print("[INFO] learning rate finder complete")
	print("[INFO] examine plot and adjust learning rates before training")
	sys.exit(0)
```

第 64 行检查我们是否应该尝试找到最佳学习率。假设如此，我们：

*   初始化`LearningRateFinder`（**第 68 行**）。
*   以`1e-10`的学习率开始训练，并以指数方式增加，直到我们达到`1e+1`（**第 69-73 行**）。
*   绘制损失与学习率的关系图，并保存结果数字（**第 77 行和第 78 行**）。
*   在向用户输出几条消息后，优雅地退出脚本（**第 83-85 行**）。

在这段代码执行之后，我们现在需要：

1.  查看生成的图。
2.  分别用我们的`MIN_LR`和`MAX_LR`更新`config.py`。
3.  在我们的完整数据集上训练网络。

假设我们已经完成了第 1 步和第 2 步，现在让我们处理第 3 步，我们的最小和最大学习率已经在配置中找到并更新了。在这种情况下，是时候初始化我们的[循环学习率类](https://pyimagesearch.com/2019/07/29/cyclical-learning-rates-with-keras-and-deep-learning/)并开始训练了：

```py
# otherwise, we have already defined a learning rate space to train
# over, so compute the step size and initialize the cyclic learning
# rate method
stepSize = config.STEP_SIZE * (trainX.shape[0] // config.BATCH_SIZE)
clr = CyclicLR(
	mode=config.CLR_METHOD,
	base_lr=config.MIN_LR,
	max_lr=config.MAX_LR,
	step_size=stepSize)

# train the network
print("[INFO] training network...")
H = model.fit(
	x=aug.flow(trainX, trainY, batch_size=config.BATCH_SIZE),
	validation_data=(testX, testY),
	steps_per_epoch=trainX.shape[0] // config.BATCH_SIZE,
	epochs=config.NUM_EPOCHS,
	callbacks=[clr],
	verbose=1)

# evaluate the network and show a classification report
print("[INFO] evaluating network...")
predictions = model.predict(x=testX, batch_size=config.BATCH_SIZE)
print(classification_report(testY.argmax(axis=1),
	predictions.argmax(axis=1), target_names=config.CLASSES))
```

**2020-06-11 更新：**以前，TensorFlow/Keras 需要使用一种叫做`.fit_generator`的方法来完成数据扩充。现在，`.fit`方法也可以处理数据扩充，使代码更加一致。这也适用于从`.predict_generator`到`.predict`的迁移。请务必查看我关于 [fit 和 fit_generator](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/) 以及[数据扩充](https://pyimagesearch.com/2019/07/08/keras-imagedatagenerator-and-data-augmentation/)的文章。

我们的`CyclicLR`用配置文件中新设置的参数初始化（**第 90-95 行**）。

然后我们的`model`是使用`.fit_generator` 通过我们的`aug`数据增强对象和我们的`clr`回调（**第 99-105 行**）训练的[。](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/)

训练完成后，我们继续在测试集上评估我们的网络（**Line 109**）。终端打印出一个`classification_report`供我们检查。

最后，让我们绘制我们的培训历史和 CLR 历史：

```py
# construct a plot that plots and saves the training history
N = np.arange(0, config.NUM_EPOCHS)
plt.style.use("ggplot")
plt.figure()
plt.plot(N, H.history["loss"], label="train_loss")
plt.plot(N, H.history["val_loss"], label="val_loss")
plt.plot(N, H.history["accuracy"], label="train_acc")
plt.plot(N, H.history["val_accuracy"], label="val_acc")
plt.title("Training Loss and Accuracy")
plt.xlabel("Epoch #")
plt.ylabel("Loss/Accuracy")
plt.legend(loc="lower left")
plt.savefig(config.TRAINING_PLOT_PATH)

# plot the learning rate history
N = np.arange(0, len(clr.history["lr"]))
plt.figure()
plt.plot(N, clr.history["lr"])
plt.title("Cyclical Learning Rate (CLR)")
plt.xlabel("Training Iterations")
plt.ylabel("Learning Rate")
plt.savefig(config.CLR_PLOT_PATH)
```

***2020-06-11 更新：**为了使该绘图片段与 TensorFlow 2+ 兼容，更新了`H.history`字典键，以完全拼出“精度”而没有“acc”（即`H.history["val_accuracy"]`和`H.history["accuracy"]`）。“val”没有拼成“validation”，这有点令人困惑；我们必须学会热爱 API 并与之共存，并永远记住这是一项正在进行的工作，世界各地的许多开发人员都为此做出了贡献。*

为训练程序生成了两个图，以配合我们已经应该有的学习率查找器图：

*   训练准确度/损失历史（**第 114-125 行**）。标准的情节格式包含在我的大部分教程和[我的深度学习书的每个实验中。](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)
*   学习率历史（**第 128-134 行**）。该图将帮助我们直观地验证我们的学习率是根据我们的 CLR 意图而波动的。

### 使用 Keras 找到我们的最佳学习率

我们现在可以找到我们的最佳学习率了！

确保您已经使用本教程的 ***“下载”*** 部分下载了源代码——从那里，打开一个终端并执行以下命令：
