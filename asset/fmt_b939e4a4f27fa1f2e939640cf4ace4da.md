
```py
# initialize the training training data augmentation object
trainAug = ImageDataGenerator(
	rotation_range=25,
	zoom_range=0.1,
	width_shift_range=0.1,
	height_shift_range=0.1,
	shear_range=0.2,
	horizontal_flip=True,
	fill_mode="nearest")

# initialize the validation/testing data augmentation object (which
# we'll be adding mean subtraction to)
valAug = ImageDataGenerator()

# define the ImageNet mean subtraction (in RGB order) and set the
# the mean subtraction value for each of the data augmentation
# objects
mean = np.array([123.68, 116.779, 103.939], dtype="float32")
trainAug.mean = mean
valAug.mean = mean
```

数据扩充允许训练我们图像的时间突变，包括随机旋转、缩放、移位、剪切、翻转和均值减法。**第 35-42 行**用这些参数的选择初始化我们的训练数据扩充对象。类似地，**第 46 行**初始化确认/测试数据增加对象(它将仅用于均值减法)。

我们的两个数据扩充对象都被设置为实时执行均值减法(**第 51-53 行**)。

我们现在将从我们的数据扩充对象实例化三个 Python 生成器:

```py
# initialize the training generator
trainGen = trainAug.flow_from_directory(
	config.TRAIN_PATH,
	class_mode="categorical",
	target_size=(224, 224),
	color_mode="rgb",
	shuffle=True,
	batch_size=config.BS)

# initialize the validation generator
valGen = valAug.flow_from_directory(
	config.VAL_PATH,
	class_mode="categorical",
	target_size=(224, 224),
	color_mode="rgb",
	shuffle=False,
	batch_size=config.BS)

# initialize the testing generator
testGen = valAug.flow_from_directory(
	config.TEST_PATH,
	class_mode="categorical",
	target_size=(224, 224),
	color_mode="rgb",
	shuffle=False,
	batch_size=config.BS)
```

让我们加载我们的 ResNet50 分类模型，并为[微调](https://pyimagesearch.com/2019/06/03/fine-tuning-with-keras-and-deep-learning/)做准备:

```py
# load the ResNet-50 network, ensuring the head FC layer sets are left
# off
print("[INFO] preparing model...")
baseModel = ResNet50(weights="imagenet", include_top=False,
	input_tensor=Input(shape=(224, 224, 3)))

# construct the head of the model that will be placed on top of the
# the base model
headModel = baseModel.output
headModel = AveragePooling2D(pool_size=(7, 7))(headModel)
headModel = Flatten(name="flatten")(headModel)
headModel = Dense(256, activation="relu")(headModel)
headModel = Dropout(0.5)(headModel)
headModel = Dense(len(config.CLASSES), activation="softmax")(headModel)

# place the head FC model on top of the base model (this will become
# the actual model we will train)
model = Model(inputs=baseModel.input, outputs=headModel)

# loop over all layers in the base model and freeze them so they will
# *not* be updated during the training process
for layer in baseModel.layers:
	layer.trainable = False
```

微调的最后一步是确保我们 CNN 的基础权重被冻结(**行 103 和 104**)——我们只想训练(即微调)网络的负责人。

如果你需要温习微调的概念，请参考我的[微调文章](https://pyimagesearch.com/tag/fine-tuning/)，特别是 *[用 Keras 和深度学习](https://pyimagesearch.com/2019/06/03/fine-tuning-with-keras-and-deep-learning/)进行微调。*

我们现在已经准备好使用 TensorFlow、Keras 和深度学习来微调我们基于 ResNet 的伪装检测器:

```py
# compile the model
opt = Adam(lr=config.INIT_LR, decay=config.INIT_LR / config.NUM_EPOCHS)
model.compile(loss="binary_crossentropy", optimizer=opt,
	metrics=["accuracy"])

# train the model
print("[INFO] training model...")
H = model.fit_generator(
	trainGen,
	steps_per_epoch=totalTrain // config.BS,
	validation_data=valGen,
	validation_steps=totalVal // config.BS,
	epochs=config.NUM_EPOCHS)
```

首先，我们用[学习率衰减](https://pyimagesearch.com/2019/07/22/keras-learning-rate-schedules-and-decay/)和 [Adam 优化器](https://pyimagesearch.com/2019/10/07/is-rectified-adam-actually-better-than-adam/)使用`"binary_crossentropy"`损失来编译我们的模型，因为这是两类问题(**第 107-109 行**)。如果您使用两类以上的数据进行训练，请确保将您的`loss`设置为`"categorical_crossentropy"`。

**第 113-118 行**然后使用我们的训练和验证数据生成器训练我们的模型。

培训完成后，我们将在测试集上评估我们的模型:

```py
# reset the testing generator and then use our trained model to
# make predictions on the data
print("[INFO] evaluating network...")
testGen.reset()
predIdxs = model.predict_generator(testGen,
	steps=(totalTest // config.BS) + 1)

# for each image in the testing set we need to find the index of the
# label with corresponding largest predicted probability
predIdxs = np.argmax(predIdxs, axis=1)

# show a nicely formatted classification report
print(classification_report(testGen.classes, predIdxs,
	target_names=testGen.class_indices.keys()))

# serialize the model to disk
print("[INFO] saving model...")
model.save(config.MODEL_PATH, save_format="h5")
```

```py
# plot the training loss and accuracy
N = config.NUM_EPOCHS
plt.style.use("ggplot")
plt.figure()
plt.plot(np.arange(0, N), H.history["loss"], label="train_loss")
plt.plot(np.arange(0, N), H.history["val_loss"], label="val_loss")
plt.plot(np.arange(0, N), H.history["accuracy"], label="train_acc")
plt.plot(np.arange(0, N), H.history["val_accuracy"], label="val_acc")
plt.title("Training Loss and Accuracy on Dataset")
plt.xlabel("Epoch #")
plt.ylabel("Loss/Accuracy")
plt.legend(loc="lower left")
plt.savefig(args["plot"])
```

一旦绘图生成， **Line 151** 将它保存到磁盘上由我们的`--plot`命令行参数指定的位置。

### 使用 Keras 和 TensorFlow 结果微调 ResNet

我们现在准备用 Keras 和 TensorFlow 对 ResNet 进行微调。

确保你有:

*   使用本教程的 ***【下载】*** 部分下载源代码

*   按照上面的“*下载我们的迷彩服与普通服装数据集”*部分下载数据集

*   执行`build_dataset.py`脚本，将数据集组织到项目目录结构中进行训练

从那里，打开一个终端，运行`train_camo_detector.py`脚本:

```py
$ python train_camo_detector.py
Found 10731 images belonging to 2 classes.
Found 1192 images belonging to 2 classes.
Found 3975 images belonging to 2 classes.
[INFO] preparing model...
[INFO] training model...
Epoch 1/20
335/335 [==============================] - 311s 929ms/step - loss: 0.1736 - accuracy: 0.9326 - val_loss: 0.1050 - val_accuracy: 0.9671
Epoch 2/20
335/335 [==============================] - 305s 912ms/step - loss: 0.0997 - accuracy: 0.9632 - val_loss: 0.1028 - val_accuracy: 0.9586
Epoch 3/20
335/335 [==============================] - 305s 910ms/step - loss: 0.0729 - accuracy: 0.9753 - val_loss: 0.0951 - val_accuracy: 0.9730
...
Epoch 18/20
335/335 [==============================] - 298s 890ms/step - loss: 0.0336 - accuracy: 0.9878 - val_loss: 0.0854 - val_accuracy: 0.9696
Epoch 19/20
335/335 [==============================] - 298s 891ms/step - loss: 0.0296 - accuracy: 0.9896 - val_loss: 0.0850 - val_accuracy: 0.9679
Epoch 20/20
335/335 [==============================] - 299s 894ms/step - loss: 0.0275 - accuracy: 0.9905 - val_loss: 0.0955 - val_accuracy: 0.9679
[INFO] evaluating network...
                   precision    recall  f1-score   support

    normal_clothes       0.95      0.99      0.97      2007
camouflage_clothes       0.99      0.95      0.97      1968

          accuracy                           0.97      3975
         macro avg       0.97      0.97      0.97      3975
      weighted avg       0.97      0.97      0.97      3975

[INFO] saving model...
```

在这里，你可以看到我们在普通服装与迷彩服检测器上获得了 **~97%的准确率**。

我们的训练图如下所示:

我们的培训损失比我们的验证损失减少得更快；此外，在训练接近尾声时，验证损失可能上升，这表明模型*可能*过度拟合。

未来的实验应该考虑对模型应用额外的正则化，以及收集额外的训练数据。

两周后，我将向您展示如何将这个经过微调的 ResNet 模型用于实际的应用程序中！

敬请关注帖子；你不会想错过的！

### 信用

没有以下条件，本教程是不可能完成的:

*   GDI 的维克多·格弗斯。基金会，他让我注意到了这个项目

*   Nitin Rai 负责策划普通服装与迷彩服的对比，并将数据集发布在 Kaggle 上

*   Julia Riede 策划了一个数据集的变体

此外，我要感谢[韩等人](https://www.researchgate.net/publication/322621180_Deep_neural_networks_show_an_equivalent_and_often_superior_performance_to_dermatologists_in_onychomycosis_diagnosis_Automatic_construction_of_onychomycosis_datasets_by_region-based_convolutional_deep_)在此图片标题中使用的 ResNet-152 可视化。

## 摘要

在本教程中，您学习了如何使用 Keras 和 TensorFlow 微调 ResNet。

微调是以下过程:

1.  采用预先训练的深度神经网络(在这种情况下，ResNet)

2.  从网络中移除全连接的层头

3.  在网络主体的顶部放置新的、刚刚初始化的层头

4.  可选地冻结身体中各层的重量

5.  训练模型，使用预先训练的权重作为起点来帮助模型更快地学习

使用微调，我们可以获得更高精度的模型，通常需要更少的工作、数据和训练时间。

作为一个实际应用，我们在迷彩服和非迷彩服的数据集上对 ResNet 进行了微调。

这个数据集是由 PyImageSearch 的读者 Julia Riede 和 T2 Nitin Rai 为我们策划和整理的——没有他们，这个教程以及我和 Victor Gevers 正在进行的项目就不可能完成！**如果你在网上看到朱莉娅和尼廷，请向他们致谢。**

在两周内，我将详细介绍我和 Victor Gevers 正在进行的项目，其中包括我们最近在 PyImageSearch 上涉及的以下主题:

*   人脸检测

*   年龄检测

*   从深度学习数据集中移除重复项

*   迷彩服与非迷彩服检测的模型微调

这是一个很棒的帖子，有非常真实的应用程序，用计算机视觉和深度学习让世界变得更美好——你不会想错过它的！

**要下载这篇文章的源代码(并在未来教程在 PyImageSearch 上发布时得到通知)，*只需在下面的表格中输入您的电子邮件地址！****
