
# 训练交通标志分类模型

## 初始化训练参数

```py
# initialize the number of epochs to train for, base learning rate,
# and batch size
NUM_EPOCHS = 30
INIT_LR = 1e-3
BS = 64

# load the label names
labelNames = open("signnames.csv").read().strip().split("\n")[1:]
labelNames = [l.split(",")[1] for l in labelNames]
```

**第 74-76 行**初始化要训练的时期数、初始学习率和批量大小。

**第 79 行和第 80 行**从一个`.csv`文件中加载类`labelNames`。文件中不必要的标记会被自动丢弃。

## 加载并预处理数据

```py
# derive the path to the training and testing CSV files
trainPath = os.path.sep.join([args["dataset"], "Train.csv"])
testPath = os.path.sep.join([args["dataset"], "Test.csv"])

# load the training and testing data
print("[INFO] loading training and testing data...")
(trainX, trainY) = load_split(args["dataset"], trainPath)
(testX, testY) = load_split(args["dataset"], testPath)

# scale data to the range of [0, 1]
trainX = trainX.astype("float32") / 255.0
testX = testX.astype("float32") / 255.0

# one-hot encode the training and testing labels
numLabels = len(np.unique(trainY))
trainY = to_categorical(trainY, numLabels)
testY = to_categorical(testY, numLabels)

# calculate the total number of images in each class and
# initialize a dictionary to store the class weights
classTotals = trainY.sum(axis=0)
classWeight = dict()

# loop over all classes and calculate the class weight
for i in range(0, len(classTotals)):
	classWeight[i] = classTotals.max() / classTotals[i]
```

在这一部分中，我们：

- 导出到训练和测试分割的路径（**行 83 和 84**）。
- 使用`load_split`函数来分别加载每个训练/测试分割（**行 88 和 89**）。
- 通过将图像缩放到范围*[0，1]*（**第 92 行和第 93 行**）来预处理图像。
- 对培训/测试类别标签进行一次性编码（**第 96-98 行**）。
- 考虑数据集中的倾斜（即，事实上我们有*比其他类别多*多得多的图像）。**第 102-107 行**为每个类分配一个权重，供训练时使用。

## 准备并训练模型

```py
# construct the image generator for data augmentation
aug = ImageDataGenerator(
	rotation_range=10,
	zoom_range=0.15,
	width_shift_range=0.1,
	height_shift_range=0.1,
	shear_range=0.15,
	horizontal_flip=False,
	vertical_flip=False,
	fill_mode="nearest")

# initialize the optimizer and compile the model
print("[INFO] compiling model...")
opt = Adam(lr=INIT_LR, decay=INIT_LR / (NUM_EPOCHS * 0.5))
model = TrafficSignNet.build(width=32, height=32, depth=3,
	classes=numLabels)
model.compile(loss="categorical_crossentropy", optimizer=opt,
	metrics=["accuracy"])

# train the network
print("[INFO] training network...")
H = model.fit(
	aug.flow(trainX, trainY, batch_size=BS),
	validation_data=(testX, testY),
	steps_per_epoch=trainX.shape[0] // BS,
	epochs=NUM_EPOCHS,
	class_weight=classWeight,
	verbose=1)
```

**第 110-118 行**用随机旋转、缩放、移动、剪切和翻转设置初始化我们的[数据扩充](https://pyimagesearch.com/2019/07/08/keras-imagedatagenerator-and-data-augmentation/)对象。请注意，我们在这里*没有*应用水平或垂直翻转，因为野外的交通标志*不会*翻转。

**第 121-126 行**用`Adam`优化器和学习率衰减编译`TraffigSignNet`模型。

**130-136 行**使用[Keras 的`fit`方法](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/)训练`model`。注意，`class_weight`参数被传递以适应数据集中的倾斜。

## 评估并保存模型

```py
# evaluate the network
print("[INFO] evaluating network...")
predictions = model.predict(testX, batch_size=BS)
print(classification_report(testY.argmax(axis=1),
	predictions.argmax(axis=1), target_names=labelNames))

# save the network to disk
print("[INFO] serializing network to '{}'...".format(args["model"]))
model.save(args["model"])
```

**行 140** 对测试集上的`model`进行评估。从那里，**行 141 和 142** 在终端打印分类报告。

**第 146 行**将 Keras `model`序列化到磁盘，以便我们稍后可以在预测脚本中使用它进行推断。

## 绘制训练曲线

```py
# plot the training loss and accuracy
N = np.arange(0, NUM_EPOCHS)
plt.style.use("ggplot")
plt.figure()
plt.plot(N, H.history["loss"], label="train_loss")
plt.plot(N, H.history["val_loss"], label="val_loss")
plt.plot(N, H.history["accuracy"], label="train_acc")
plt.plot(N, H.history["val_accuracy"], label="val_acc")
plt.title("Training Loss and Accuracy on Dataset")
plt.xlabel("Epoch #")
plt.ylabel("Loss/Accuracy")
plt.legend(loc="lower left")
plt.savefig(args["plot"])
```

请特别注意，TensorFlow 2.0 已将训练历史键重命名为：

- `H.history["acc"]`现在是`H.history["accuracy"]`。
- `H.history["val_acc"]`现在是`H.history["val_accuracy"]`。

此时，您应该正在使用 TensorFlow 2.0（内置了 Keras），但如果不是，您可以调整键名（**第 154 行和第 155 行**）。

就我个人而言，我仍然没有弄明白为什么 TensorFlow 的开发人员做出了更改，以拼出“准确性”，但没有拼出“验证”。对我来说，这似乎违反直觉。也就是说，所有的框架和代码库都有我们需要学会处理的细微差别。

## 在交通标志数据集上训练 TrafficSignNet

要训练我们的交通标志分类模型，请确保您具有：

1. 使用本教程的***【下载】***部分下载源代码。
2. 按照上面的*“项目结构”*部分下载我们的交通标志数据集。

从那里，打开一个终端并执行以下命令：
