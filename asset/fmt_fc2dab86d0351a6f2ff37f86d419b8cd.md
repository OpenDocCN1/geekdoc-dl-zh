
```py
# initialize the optimizer and model
print("[INFO] compiling model...")
opt = Adam(lr=1e-4, decay=1e-4 / args["epochs"])
model = SimpleNet.build(width=64, height=64, depth=1,
	classes=len(le.classes_), reg=l2(0.0002))
model.compile(loss="binary_crossentropy", optimizer=opt,
	metrics=["accuracy"])
```

我们用学习率`1e-4`和学习率衰减（第 78 行）初始化`Adam`优化器。

**注：**`Adam`的默认学习速率是`1e-3`，但是我通过实验发现使用`1e-3`太高了——网络无法获得任何“牵引力”，无法学习。使用`1e-4`作为初始学习速率允许网络开始学习。这向你展示了理解深度学习的参数和基础是多么重要。拿一本我的书《用 Python 进行计算机视觉的深度学习》，看看我在调整这些参数时的最佳实践、技巧和建议。

我还包含了少量的正则化，以帮助防止过度拟合，并确保网络泛化。这种正则化显示在第 79 行和第 80 行上，在这里我们`build`我们的模型，同时指定我们的维度、编码标签以及正则化强度。

我们在第 81 行和第 82 行展示我们的模型。因为我们的网络只有两个类，所以我们使用`"binary_crossentropy"`。如果你有 > 2 个类，你会想要使用`"categorical_crossentropy"`。

接下来是培训，然后是评估：

```py
# train the network
print("[INFO] training network for {} epochs...".format(
	args["epochs"]))
H = model.fit(x=trainX, y=trainY, validation_data=(testX, testY),
	batch_size=32, epochs=args["epochs"], verbose=1)

# evaluate the network
print("[INFO] evaluating network...")
predictions = model.predict(testX, batch_size=32)
print(classification_report(testY.argmax(axis=1),
	predictions.argmax(axis=1), target_names=le.classes_))
```

培训，也称为“试模”，在第 87 行和第 88 行开始。我已经设置了`32`的批量。

然后我们评估网络并在终端中打印一个`classification_report`（第 92-94 行）。

接下来，我们使用 matplotlib 生成一个训练图：

```py
# plot the training loss and accuracy
N = args["epochs"]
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

**2020-06-15 更新：** 为了使这个绘图片段与 TensorFlow 2+ 兼容，更新了`H.history`字典键，以完全拼出“acc”而没有“ACC”（即`H.history["val_accuracy"]`和`H.history["accuracy"]`）。“val”没有拼成“validation”，这有点令人困惑；我们必须学会热爱 API 并与之共存，并永远记住这是一项正在进行的工作，世界各地的许多开发人员都为此做出了贡献。

以上是在使用 Keras 和深度学习时制作训练图的一个很好的参考配方。该代码在整个训练期间（*x* 轴）在同一曲线图（*y* 轴）上绘制损失和准确度。

我们调用`savefig`将绘图图像导出到磁盘（第 108 行）。

最后，让我们可视化输出：

```py
# randomly select a few testing images and then initialize the output
# set of images
idxs = np.arange(0, testY.shape[0])
idxs = np.random.choice(idxs, size=(25,), replace=False)
images = []

# loop over the testing indexes
for i in idxs:
	# grab the current testing image and classify it
	image = np.expand_dims(testX[i], axis=0)
	preds = model.predict(image)
	j = preds.argmax(axis=1)[0]
	label = le.classes_[j]

	# rescale the image into the range [0, 255] and then resize it so
	# we can more easily visualize it
	output = (image[0] * 255).astype("uint8")
	output = np.dstack([output] * 3)
	output = cv2.resize(output, (128, 128))

	# draw the colored class label on the output image and add it to
	# the set of output images
	color = (0, 0, 255) if "non" in label else (0, 255, 0)
	cv2.putText(output, label, (3, 20), cv2.FONT_HERSHEY_SIMPLEX, 0.5,
		color, 2)
	images.append(output)

# create a montage using 128x128 "tiles" with 5 rows and 5 columns
montage = build_montages(images, (128, 128), (5, 5))[0]

# show the output montage
cv2.imshow("Output", montage)
cv2.waitKey(0)
```

每当你测试一个机器学习或深度学习模型时，你不应该只依赖统计数据来证明模型正在工作。您还应该在测试图像上可视化您的结果。有时我会编写一个单独的脚本来加载任意图像并分类 + 显示它。鉴于这些图像都是相似的，我选择制作一个图像蒙太奇，这样我们就可以直观地检查我们的模型是否表现良好。

做到这一点的步骤包括：

1. 随机选择一些测试图像指标进行可视化（第 112 行和第 113 行）。还要初始化一个列表来保存`images`（第 114 行）。

2. 从第 117 行开始循环随机图像`idxs`：
   - 加载并分类图像（第 119-122 行）。我们获取最高预测的索引，并将该索引提供给我们的标签编码器，以生成一个`label`。
   - 重新缩放/调整图像大小以便可视化（第 126-128 行）。
   - 在输出图像上绘制`label`文本（第 132-134 行）。发根（好的）会有`green`字体，非发根（坏的）会有红色。
   - 将输出图像添加到我们的图像列表中，以便我们稍后可以构建一个蒙太奇（第 135 行）。

3. 构建结果的蒙太奇（第 138 行）。用 OpenCV 学习构建蒙太奇。

最后，我们显示结果，直到在最后两行上按下一个键。

### 根健康分类结果

要了解我们的根健康深度神经网络的表现，请务必使用本文的 **【下载】** 部分下载源代码和数据集。

从那里，打开一个终端，导航到您下载并提取代码的位置，然后执行以下命令：

```py
$ python train_network.py --dataset dataset
Using TensorFlow backend.
[INFO] loading images...
[INFO] compiling model...
[INFO] training network for 100 epochs...
Epoch 1/100
29/29 [==============================] - 1s 23ms/step - loss: 0.9461 - accuracy: 0.4956 - val_loss: 0.9262 - val_accuracy: 0.5098
Epoch 2/100
29/29 [==============================] - 0s 14ms/step - loss: 0.9149 - accuracy: 0.5470 - val_loss: 0.9097 - val_accuracy: 0.4902
Epoch 3/100
29/29 [==============================] - 0s 15ms/step - loss: 0.9045 - accuracy: 0.5208 - val_loss: 0.8931 - val_accuracy: 0.5098
...
Epoch 98/100
29/29 [==============================] - 0s 13ms/step - loss: 0.1081 - accuracy: 0.9891 - val_loss: 0.1360 - val_accuracy: 0.9770
Epoch 99/100
29/29 [==============================] - 0s 13ms/step - loss: 0.2083 - accuracy: 0.9551 - val_loss: 0.1358 - val_accuracy: 0.9852
Epoch 100/100
29/29 [==============================] - 0s 16ms/step - loss: 0.2043 - accuracy: 0.9420 - val_loss: 0.1648 - val_accuracy: 0.9541
[INFO] evaluating network...
                precision    recall  f1-score   support

    hairy_root       1.00      0.91      0.95       299
non_hairy_root       0.92      1.00      0.96       311

      accuracy                           0.95       610
     macro avg       0.96      0.95      0.95       610
  weighted avg       0.96      0.95      0.95       610
```

**Figure 7：** 我们的深度学习训练图包含了水培植物根系健康案例研究的准确率和损失曲线。CNN 使用 Keras 训练，图使用 Matplotlib 生成。

如我们所见，我们的网络获得了 95% 的分类准确率，并且如我们的图所示，没有过拟合。

此外，我们可以检查我们的结果蒙太奇，这再次表明我们的网络正在准确地分类每个根类型：

**Figure 8：** 我们的水培根系分类系统结果的蒙太奇。Keras + 深度学习被用来构建一个“hairy_root” vs “non_hairy_root”分类器。训练图像由 Darrah 等人的研究提供。

使用这样的技术，深度学习研究人员、从业者和工程师可以帮助解决现实世界的问题。

## 摘要

在今天的博客文章中，我们探索了深度学习的一个现实世界应用：自动分类水培农场中的植物根系健康，特别是如何在大规模增长的（不是双关语）医用大麻行业中利用这样一个系统。

为了对根部健康状况进行分类，我们用 Keras 和 Python 训练了一个卷积神经网络，将根部标记为“有毛”或“无毛”。

根上的毛越多，就越容易吸收营养。根上的毛发越少，吸收养分就越困难，这可能会导致植物死亡和作物损失。

使用今天帖子中详细介绍的方法，我们能够以超过 95% 的准确率对根健康进行分类。

有关水培和计算机视觉如何交叉的更多信息，请参考 Darrah 等人的 2017 年出版物。

我希望你喜欢今天关于将深度学习应用于现实世界应用的博文。

**要下载这篇博文的源代码（并注册 PyImageSearch 时事通讯），只需在下面的表格中输入您的电子邮件地址！**
