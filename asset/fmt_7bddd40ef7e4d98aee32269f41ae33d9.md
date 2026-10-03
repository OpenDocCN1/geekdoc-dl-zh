
# 数据准备与多类边界框回归教程

## 1. 数据准备

首先，查看数据集中注释文件的前几行：

```bash
$ head -n 5 dataset/annotations/*.csv
==> dataset/annotations/airplane.csv <==
image_0001.jpg,49,30,349,137,airplane
image_0002.jpg,59,35,342,153,airplane
image_0003.jpg,47,36,331,135,airplane
image_0004.jpg,47,24,342,141,airplane
image_0005.jpg,48,18,339,146,airplane

==> dataset/annotations/face.csv <==
image_0001.jpg,251,15,444,300,face
image_0002.jpg,106,31,296,310,face
image_0003.jpg,207,17,385,279,face
image_0004.jpg,102,55,303,328,face
image_0005.jpg,246,30,446,312,face

==> dataset/annotations/motorcycle.csv <==
image_0001.jpg,31,19,233,141,motorcycle
image_0002.jpg,32,15,232,142,motorcycle
image_0003.jpg,30,20,234,143,motorcycle
image_0004.jpg,30,15,231,132,motorcycle
image_0005.jpg,31,19,232,145,motorcycle
```

在我们的循环中，我们对逗号分隔的`row`（第 39 行和第 40 行）进行解包，给出 CSV 中特定行的`filename`、`(x, y)`-坐标和类`label`。

接下来让我们使用这些值：

```python
# derive the path to the input image, load the image (in
# OpenCV format), and grab its dimensions
imagePath = os.path.sep.join([config.IMAGES_PATH, label,
    filename])
image = cv2.imread(imagePath)
(h, w) = image.shape[:2]

# scale the bounding box coordinates relative to the spatial
# dimensions of the input image
startX = float(startX) / w
startY = float(startY) / h
endX = float(endX) / w
endY = float(endY) / h
```

最后，让我们加载图像并进行预处理：

```python
# load the image and preprocess it
image = load_img(imagePath, target_size=(224, 224))
image = img_to_array(image)

# update our list of data, class labels, bounding boxes, and
# image paths
data.append(image)
labels.append(label)
bboxes.append((startX, startY, endX, endY))
imagePaths.append(imagePath)
```

尽管我们的数据准备循环已经完成，但我们仍有一些预处理任务要处理：

```python
# convert the data, class labels, bounding boxes, and image paths to
# NumPy arrays, scaling the input pixel intensities from the range
# [0, 255] to [0, 1]
data = np.array(data, dtype="float32") / 255.0
labels = np.array(labels)
bboxes = np.array(bboxes, dtype="float32")
imagePaths = np.array(imagePaths)

# perform one-hot encoding on the labels
lb = LabelBinarizer()
labels = lb.fit_transform(labels)

# only there are only two labels in the dataset, then we need to use
# Keras/TensorFlow's utility function as well
if len(lb.classes_) == 2:
    labels = to_categorical(labels)
```

如果你对一键编码不熟悉，请参考我的 [Keras 教程：如何入门 Keras、深度学习和 Python](https://pyimagesearch.com/2018/09/10/keras-tutorial-how-to-get-started-with-keras-deep-learning-and-python/) 或我的书 [用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/) 中的解释和例子。

让我们继续划分我们的数据分割：

```python
# partition the data into training and testing splits using 80% of
# the data for training and the remaining 20% for testing
split = train_test_split(data, labels, bboxes, imagePaths,
    test_size=0.20, random_state=42)

# unpack the data split
(trainImages, testImages) = split[:2]
(trainLabels, testLabels) = split[2:4]
(trainBBoxes, testBBoxes) = split[4:6]
(trainPaths, testPaths) = split[6:]

# write the testing image paths to disk so that we can use then
# when evaluating/testing our object detector
print("[INFO] saving testing image paths...")
f = open(config.TEST_PATHS, "w")
f.write("\n".join(testPaths))
f.close()
```

使用 scikit-learn 的实用程序，我们将数据分成 80%用于训练，20%用于测试（第 86 行和第 87 行）。`split`数据通过列表切片经由行 90-93 被进一步解包。

出于评估目的，我们将在*预测*脚本中使用我们的测试图像路径，所以现在是将它们以文本文件形式导出到磁盘的好时机（第 98-100 行）。

唷！这就是数据准备——正如你所看到的，为深度学习准备图像数据集可能是乏味的，但如果我们想成为成功的计算机视觉和深度学习实践者，这是没有办法的。

## 2. 构建多输出模型

**现在到了换挡到准备我们的[多输出（二分支）模型](https://pyimagesearch.com/2018/06/04/keras-multiple-outputs-and-multiple-losses/)用于多类包围盒回归的时候了。** 当我们建造模型时，我们将为[微调](https://pyimagesearch.com/2019/06/03/fine-tuning-with-keras-and-deep-learning/)做准备。我的建议是在单独的窗口打开[上周的教程](https://pyimagesearch.com/2020/10/05/object-detection-bounding-box-regression-with-keras-tensorflow-and-deep-learning/)，这样你就可以并排看到*单类*和*多类*包围盒回归的区别。

事不宜迟，让我们准备我们的模型：

```python
# load the VGG16 network, ensuring the head FC layers are left off
vgg = VGG16(weights="imagenet", include_top=False,
    input_tensor=Input(shape=(224, 224, 3)))

# freeze all VGG layers so they will *not* be updated during the
# training process
vgg.trainable = False

# flatten the max-pooling output of VGG
flatten = vgg.output
flatten = Flatten()(flatten)
```

第 103 行和第 104 行用在 ImageNet 数据集上预先训练的权重加载 VGG16 网络。我们省略了全连接的层头（`include_top=False`），因为我们将构建一个*新的*层头，负责多输出预测（即，类标签*和*边界框位置）。

行 108 冻结 VGG16 网络的主体，这样在微调过程中权重将*而不是*被更新。

然后我们展平网络的输出，这样我们就可以构建我们的新层 had，并将其添加到网络主体中（行 111 和 112）。

说到构建新的层头，让我们现在就做：

```python
# construct a fully-connected layer header to output the predicted
# bounding box coordinates
bboxHead = Dense(128, activation="relu")(flatten)
bboxHead = Dense(64, activation="relu")(bboxHead)
bboxHead = Dense(32, activation="relu")(bboxHead)
bboxHead = Dense(4, activation="sigmoid",
    name="bounding_box")(bboxHead)

# construct a second fully-connected layer head, this one to predict
# the class label
softmaxHead = Dense(512, activation="relu")(flatten)
softmaxHead = Dropout(0.5)(softmaxHead)
softmaxHead = Dense(512, activation="relu")(softmaxHead)
softmaxHead = Dropout(0.5)(softmaxHead)
softmaxHead = Dense(len(lb.classes_), activation="softmax",
    name="class_label")(softmaxHead)

# put together our model which accept an input image and then output
# bounding box coordinates and a class label
model = Model(
    inputs=vgg.input,
    outputs=(bboxHead, softmaxHead))
```

利用 [TensorFlow/Keras 的功能 API](https://pyimagesearch.com/2019/10/28/3-ways-to-create-a-keras-model-with-tensorflow-2-0-sequential-functional-and-model-subclassing/)，**我们构建了两个全新的分支。**

1. 对应于预测边界框的左上角和右上角的 `(x, y)` 坐标的`4`神经元。
2. 然后，我们使用一个`sigmoid`函数来确保我们的输出预测值在范围*[0, 1]*内（因为我们在数据预处理步骤中将目标/地面真实边界框坐标缩放到这个范围）。

新的两个分支图层头的可视化如下所示：

请注意图层头是如何附加到 VGG16 的主体上，然后分裂成类别标签预测的分支*（左）*以及边界框 `(x, y)`-坐标预测*（右）*。

如果你之前从未创建过多输出神经网络，我建议你看看我的教程 [Keras：多输出多损失。](https://pyimagesearch.com/2018/06/04/keras-multiple-outputs-and-multiple-losses/)

## 3. 定义损失并编译模型

下一步是定义我们的损失并编译模型：

```python
# define a dictionary to set the loss methods -- categorical
# cross-entropy for the class label head and mean absolute error
# for the bounding box head
losses = {
    "class_label": "categorical_crossentropy",
    "bounding_box": "mean_squared_error",
}

# define a dictionary that specifies the weights per loss (both the
# class label and bounding box outputs will receive equal weight)
lossWeights = {
    "class_label": 1.0,
    "bounding_box": 1.0
}

# initialize the optimizer, compile the model, and show the model
# summary
opt = Adam(lr=config.INIT_LR)
model.compile(loss=losses, optimizer=opt, metrics=["accuracy"], loss_weights=lossWeights)
print(model.summary())
```

第 140 行定义了一个字典来存储我们的损失方法。我们将使用分类交叉熵作为我们的类标签分支，使用均方误差作为我们的包围盒回归头。

优化器初始化后，我们编译模型并在终端上显示模型架构的摘要（第 155 行和第 156 行）——我们将在本教程稍后执行`train.py`脚本时查看模型摘要的输出。

接下来，我们需要再定义两个字典：

```python
# construct a dictionary for our target training outputs
trainTargets = {
    "class_label": trainLabels,
    "bounding_box": trainBBoxes
}

# construct a second dictionary, this one for our target testing
# outputs
testTargets = {
    "class_label": testLabels,
    "bounding_box": testBBoxes
}
```

## 4. 训练模型

我们现在准备训练我们的多类包围盒回归器：

```python
# train the network for bounding box regression and class label
# prediction
print("[INFO] training model...")
H = model.fit(
    trainImages, trainTargets,
    validation_data=(testImages, testTargets),
    batch_size=config.BATCH_SIZE,
    epochs=config.NUM_EPOCHS,
    verbose=1)

# serialize the model to disk
print("[INFO] saving object detector model...")
model.save(config.MODEL_PATH, save_format="h5")

# serialize the label binarizer to disk
print("[INFO] saving label binarizer...")
f = open(config.LB_PATH, "wb")
f.write(pickle.dumps(lb))
f.close()
```

我们将`LabelBinarizer`序列化，以便在运行我们的`predict.py`脚本时，我们可以将预测的类标签转换回人类可读的字符串。

现在让我们构建一个图来可视化我们的总损失、类别标签损失（分类交叉熵）和边界框回归损失（均方误差）。
