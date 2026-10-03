
```py
# grab the Fashion MNIST dataset (if this is your first time running
# this the dataset will be automatically downloaded)
print("[INFO] loading Fashion MNIST...")
((trainX, trainY), (testX, testY)) = fashion_mnist.load_data()

# Fashion MNIST images are 28x28 but the network we will be training
# is expecting 32x32 images
trainX = np.array([cv2.resize(x, (32, 32)) for x in trainX])
testX = np.array([cv2.resize(x, (32, 32)) for x in testX])

# scale data to the range of [0, 1]
trainX = trainX.astype("float32") / 255.0
testX = testX.astype("float32") / 255.0

# reshape the data matrices to include a channel dimension (required
# for training)
trainX = trainX.reshape((trainX.shape[0], 32, 32, 1))
testX = testX.reshape((testX.shape[0], 32, 32, 1))
```

**34 线**装载[时尚 MNIST](https://pyimagesearch.com/2019/02/11/fashion-mnist-with-keras-and-deep-learning/) 。

**第 38-48 行**然后预处理数据，包括(1)调整大小到 *32×32* , (2)缩放像素强度到范围*【0，1】*,( 3)增加通道尺寸。

从这里，我们将(1)二进制化我们的标签，以及(2)初始化我们的[数据扩充](https://pyimagesearch.com/2019/07/08/keras-imagedatagenerator-and-data-augmentation/)对象:

```py
# convert the labels from integers to vectors
lb = LabelBinarizer()
trainY = lb.fit_transform(trainY)
testY = lb.transform(testY)

# construct the image generator for data augmentation
aug = ImageDataGenerator(width_shift_range=0.1,
	height_shift_range=0.1, horizontal_flip=True,
	fill_mode="nearest")
```

现在来看看**加载模型检查点的代码:**

```py
# if there is no specific model checkpoint supplied, then initialize
# the network (ResNet-56) and compile the model
if args["model"] is None:
	print("[INFO] compiling model...")
	opt = SGD(lr=1e-1)
	model = ResNet.build(32, 32, 1, 10, (9, 9, 9),
		(64, 64, 128, 256), reg=0.0001)
	model.compile(loss="categorical_crossentropy", optimizer=opt,
		metrics=["accuracy"])

# otherwise, we're using a checkpoint model
else:
	# load the checkpoint from disk
	print("[INFO] loading {}...".format(args["model"]))
	model = load_model(args["model"])

	# update the learning rate
	print("[INFO] old learning rate: {}".format(
		K.get_value(model.optimizer.lr)))
	K.set_value(model.optimizer.lr, 1e-2)
	print("[INFO] new learning rate: {}".format(
		K.get_value(model.optimizer.lr)))
```

如果没有提供模型检查点，那么我们需要初始化模型(**第 62-68 行**)。注意，我们在第 64 行的**上指定初始学习速率为`1e-1`。**

否则，**行 71-81** 加载模型检查点(即先前通过`ctrl + c`停止的模型)并更新学习率。**第 79 行**将成为**你编辑**的那一行，只要你想 ***更新学习率。***

接下来，我们将**构造我们的回调:**

```py
# build the path to the training plot and training history
plotPath = os.path.sep.join(["output", "resnet_fashion_mnist.png"])
jsonPath = os.path.sep.join(["output", "resnet_fashion_mnist.json"])

# construct the set of callbacks
callbacks = [
	EpochCheckpoint(args["checkpoints"], every=5,
		startAt=args["start_epoch"]),
	TrainingMonitor(plotPath,
		jsonPath=jsonPath,
		startAt=args["start_epoch"])]
```

第 84 行和第 85 行指定了我们的 plot 和 JSON 路径。

**第 88-93 行**构造两个`callbacks`，将它们直接放入一个列表中:

*   这个回调函数负责保存我们的模型，因为它当前处于每个时期的末尾。这样，如果我们通过`ctrl + c`(或者不可预见的电源故障)停止训练，我们不会丢失我们机器的工作——对于在巨大数据集上训练复杂模型来说，这确实可以节省您几天的时间。

*   `TrainingMonitor`:将我们的训练精度/损失信息保存为 PNG 图像 plot 和 JSON 字典的回调。我们将能够在任何时候打开我们的训练图来查看我们的训练进度——对作为从业者的您来说是有价值的信息，尤其是对于多日训练过程。

同样，请自行查看`epochcheckpoint.py`和`trainingmonitor.py`以了解详细信息和/或您是否需要添加功能。我在 [*用 Python*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/) 对计算机视觉进行深度学习里面详细介绍了这些回调。

最后，我们有了开始、停止和恢复训练所需的一切。这最后一块实际上**开始或恢复训练:**

```py
# train the network
print("[INFO] training network...")
model.fit(
	x=aug.flow(trainX, trainY, batch_size=128),
	validation_data=(testX, testY),
	steps_per_epoch=len(trainX) // 128,
	epochs=80,
	callbacks=callbacks,
	verbose=1)
```

**2020-06-05 更新:**以前，TensorFlow/Keras 需要使用一种叫做`.fit_generator`的方法来完成数据扩充。现在，`.fit`方法也可以处理数据扩充，使代码更加一致。这也适用于从`.predict_generator`到`.predict`的迁移(本例中未使用)。请务必查看我关于 [fit 和 fit_generator](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/) 以及[数据扩充](https://pyimagesearch.com/2019/07/08/keras-imagedatagenerator-and-data-augmentation/)的文章。

我们对`.fit`的调用适合/训练我们的`model`使用和我们的回调(**第 97-103 行**)。请务必查看我的关于 Keras 拟合方法的教程[以获得关于如何使用`.fit`函数训练我们的模型的更多细节。](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/)

我想提醒您注意`epochs`参数(**第 101 行** ) — **当您调整学习速率时，您通常也会想要更新纪元。**通常情况下，你应该*高估历元的数量*，你将在接下来的三节中看到。

关于开始、停止和恢复训练的更详细的解释(以及我的`EpochCheckpoint`和`TrainingMonitor`类的实现)，请务必参考使用 Python 进行计算机视觉深度学习的 ***[。](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)***

### 阶段# 1:1e-1 的 40 个历元

确保你已经使用了这篇博文的 ***【下载】*** 部分来下载本教程的源代码。

从那里，打开一个终端并执行以下命令:

```py
$ python train.py --checkpoints output/checkpoints
[INFO] loading Fashion MNIST...
[INFO] compiling model...
[INFO] training network...
Epoch 1/40
468/468 [==============================] - 46s 99ms/step - loss: 1.2367 - accuracy: 0.7153 - val_loss: 1.0503 - val_accuracy: 0.7712
Epoch 2/40
468/468 [==============================] - 46s 99ms/step - loss: 0.8753 - accuracy: 0.8427 - val_loss: 0.8914 - val_accuracy: 0.8356
Epoch 3/40
468/468 [==============================] - 45s 97ms/step - loss: 0.7974 - accuracy: 0.8683 - val_loss: 0.8175 - val_accuracy: 0.8636
Epoch 4/40
468/468 [==============================] - 46s 98ms/step - loss: 0.7490 - accuracy: 0.8850 - val_loss: 0.7533 - val_accuracy: 0.8855
Epoch 5/40
468/468 [==============================] - 46s 98ms/step - loss: 0.7232 - accuracy: 0.8922 - val_loss: 0.8021 - val_accuracy: 0.8587
...
Epoch 36/40
468/468 [==============================] - 44s 94ms/step - loss: 0.4111 - accuracy: 0.9466 - val_loss: 0.4719 - val_accuracy: 0.9265
Epoch 37/40
468/468 [==============================] - 44s 94ms/step - loss: 0.4052 - accuracy: 0.9483 - val_loss: 0.4499 - val_accuracy: 0.9343
Epoch 38/40
468/468 [==============================] - 44s 94ms/step - loss: 0.4009 - accuracy: 0.9485 - val_loss: 0.4664 - val_accuracy: 0.9270
Epoch 39/40
468/468 [==============================] - 44s 94ms/step - loss: 0.3951 - accuracy: 0.9495 - val_loss: 0.4685 - val_accuracy: 0.9277
Epoch 40/40
468/468 [==============================] - 44s 95ms/step - loss: 0.3895 - accuracy: 0.9497 - val_loss: 0.4672 - val_accuracy: 0.9254
```

[![](img/eeb266a7e6860561dfb7c01bb03563a7.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/resnet_fashion_mnist_phase1.png)

**Figure 3:** Phase 1 of training ResNet on the Fashion MNIST dataset with a learning rate of 1e-1 for 40 epochs before we stop via `ctrl + c`, adjust the learning rate, and resume Keras training.

在这里，我已经开始使用 SGD 优化器和 1e-1 的初始学习率在时尚 MNIST 数据集上训练 ResNet。

在每个时期后，我在图 3 中的损失/准确度图会更新，使我能够实时监控训练。

过了第 20 个纪元，我们可以看到训练和验证损失开始出现分歧，到了第 40 个纪元，我决定`ctrl + c`退出`train.py`脚本。

### 阶段 2:1e-2 的 10 个时期

下一步是更新两者:

1.  我的学习速度

2.  要训练的纪元数

对于学习率，标准的做法是将其降低一个数量级。

回到`train.py`的**行 64** 我们可以看到我的初始学习率是`1e-1`:

```py
# if there is no specific model checkpoint supplied, then initialize
# the network (ResNet-56) and compile the model
if args["model"] is None:
	print("[INFO] compiling model...")
	opt = SGD(lr=1e-1)
	model = ResNet.build(32, 32, 1, 10, (9, 9, 9),
		(64, 64, 128, 256), reg=0.0001)
	model.compile(loss="categorical_crossentropy", optimizer=opt,
		metrics=["accuracy"])
```

我现在将把我的学习率更新为第 79 行的**上的`1e-2`:**

```py
# otherwise, we're using a checkpoint model
else:
	# load the checkpoint from disk
	print("[INFO] loading {}...".format(args["model"]))
	model = load_model(args["model"])

	# update the learning rate
	print("[INFO] old learning rate: {}".format(
		K.get_value(model.optimizer.lr)))
	K.set_value(model.optimizer.lr, 1e-2)
	print("[INFO] new learning rate: {}".format(
		K.get_value(model.optimizer.lr)))
```

那么，为什么我更新的是**行 79** 而不是**行 64** ？

原因在于`if/else`声明。

`else`语句处理我们何时需要从磁盘加载特定于*的*检查点——一旦我们有了检查点，我们将恢复训练，因此需要在`else`块中更新学习率。

其次，我也在**线 101** 更新我的`epochs`。最初，`epochs`值是`80`:
