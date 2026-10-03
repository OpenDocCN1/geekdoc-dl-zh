
在**第 96-99 行**中，我们构建了我们的`SmallerVGGNet`模型，注意到`finalAct="sigmoid"`参数表明我们将执行**多标签分类**。

在那里，我们将编译模型并开始培训（这可能需要一段时间，具体取决于您的硬件）：

```py
# compile the model using binary cross-entropy rather than
# categorical cross-entropy -- this may seem counterintuitive for
# multi-label classification, but keep in mind that the goal here
# is to treat each output label as an independent Bernoulli
# distribution
model.compile(loss="binary_crossentropy", optimizer=opt,
	metrics=["accuracy"])

# train the network
print("[INFO] training network...")
H = model.fit(
	x=aug.flow(trainX, trainY, batch_size=BS),
	validation_data=(testX, testY),
	steps_per_epoch=len(trainX) // BS,
	epochs=EPOCHS, verbose=1)
```

**2020-06-12 更新：** 以前，TensorFlow/Keras 需要使用一种叫做`.fit_generator`的方法来完成数据扩充。现在，`.fit`方法也可以处理数据扩充，使代码更加一致。这也适用于从`.predict_generator`到`.predict`的迁移。请务必查看我关于 [fit 和 fit_generator](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/) 以及[数据扩充](https://pyimagesearch.com/2019/07/08/keras-imagedatagenerator-and-data-augmentation/)的文章。

在第 **109 和 110 行**，我们使用**二元交叉熵**而不是**分类交叉熵**来编译模型。

对于多标签分类来说，这似乎是违反直觉的；然而，我们的目标是将每个输出标签视为一个独立的伯努利分布，我们希望独立地惩罚每个输出节点。

从那里，我们用我们的数据扩充生成器启动训练过程（**行 114-118**）。

训练完成后，我们可以将模型和标签二进制化器保存到磁盘：

```py
# save the model to disk
print("[INFO] serializing network...")
model.save(args["model"], save_format="h5")

# save the multi-label binarizer to disk
print("[INFO] serializing label binarizer...")
f = open(args["labelbin"], "wb")
f.write(pickle.dumps(mlb))
f.close()
```

**2020-06-12 更新：** 注意，对于 TensorFlow 2.0+ 我们建议明确设置`save_format="h5"`（HDF5 格式）。

在此基础上，我们绘制精度和损耗图：

```py
# plot the training loss and accuracy
plt.style.use("ggplot")
plt.figure()
N = EPOCHS
plt.plot(np.arange(0, N), H.history["loss"], label="train_loss")
plt.plot(np.arange(0, N), H.history["val_loss"], label="val_loss")
plt.plot(np.arange(0, N), H.history["accuracy"], label="train_acc")
plt.plot(np.arange(0, N), H.history["val_accuracy"], label="val_acc")
plt.title("Training Loss and Accuracy")
plt.xlabel("Epoch #")
plt.ylabel("Loss/Accuracy")
plt.legend(loc="upper left")
plt.savefig(args["plot"])
```

**2020-06-12 更新：** 为了使这个绘图片段与 TensorFlow 2+ 兼容，更新了`H.history`字典键，以完全拼出“acc”而没有“ACC”（即`H.history["val_accuracy"]`和`H.history["accuracy"]`）。“val”没有拼成“validation”，这有点令人困惑；我们必须学会热爱 API 并与之共存，并永远记住这是一项正在进行的工作，世界各地的许多开发人员都为此做出了贡献。

在**行 131-141** 上绘制了训练和验证的准确度+损失。该图在**行 142** 保存为图像文件。

在我看来，训练剧情和模型本身一样重要。在我满意地在博客上与你分享之前，我通常会经历几次反复的训练和观看情节。

我喜欢在这个迭代过程中将图保存到磁盘，原因有两个：（1）我在一个无头服务器上，不想依赖 X-forwarding，以及（2）我不想忘记保存图（即使我正在使用 X-forwarding 或者如果我在一个有图形桌面的机器上）。

回想一下，我们在上面的脚本的第 3 行**处修改了 matplotlib 后端，以便于保存到磁盘。

### 训练用于多标签分类的 Keras 网络

不要忘记使用本文的 ***【下载】*** 部分下载代码、数据集和预先训练好的模型（以防万一你不想自己训练模型）。

如果你想自己训练模型，打开一个终端。从那里，导航到项目目录，并执行以下命令：

```py
$ python train.py --dataset dataset --model fashion.model \
	--labelbin mlb.pickle
Using TensorFlow backend.
[INFO] loading images...
[INFO] data matrix: 2165 images (467.64MB)
[INFO] class labels:
1\. black
2\. blue
3\. dress
4\. jeans
5\. red
6\. shirt
[INFO] compiling model...
[INFO] training network...
Epoch 1/30
54/54 [==============================] - 2s 35ms/step - loss: 0.3184 - accuracy: 0.8774 - val_loss: 1.1824 - val_accuracy: 0.6251
Epoch 2/30
54/54 [==============================] - 2s 37ms/step - loss: 0.1881 - accuracy: 0.9427 - val_loss: 1.4268 - val_accuracy: 0.6255
Epoch 3/30
54/54 [==============================] - 2s 38ms/step - loss: 0.1551 - accuracy: 0.9471 - val_loss: 1.0533 - val_accuracy: 0.6305
...
Epoch 28/30
54/54 [==============================] - 2s 41ms/step - loss: 0.0656 - accuracy: 0.9763 - val_loss: 0.1137 - val_accuracy: 0.9773
Epoch 29/30
54/54 [==============================] - 2s 40ms/step - loss: 0.0801 - accuracy: 0.9751 - val_loss: 0.0916 - val_accuracy: 0.9715
Epoch 30/30
54/54 [==============================] - 2s 37ms/step - loss: 0.0636 - accuracy: 0.9770 - val_loss: 0.0500 - val_accuracy: 0.9823
[INFO] serializing network...
[INFO] serializing label binarizer...
```

如您所见，我们对网络进行了 30 个纪元的训练，实现了：

*   训练集上的多标签分类准确率为 97.70%
*   测试集上的多标签分类准确率为 98.23%

训练图如**图 3：** 所示

[![](img/279bc44b6a5731fbb82339123dcdaeef.png)](https://pyimagesearch.com/wp-content/uploads/2018/05/keras_multi_label_plot.png)

**Figure 3：** Our Keras deep learning multi-label classification accuracy/loss graph on the training and validation data.

### 将 Keras 多标签分类应用于新图像

现在我们的多标签分类 Keras 模型已经训练好了，让我们将它应用于测试集之外的图像*。*

这个脚本与我的 [**上一篇**](https://pyimagesearch.com/2018/04/16/keras-and-convolutional-neural-networks-cnns/) 中的`classify.py`脚本非常相似——一定要注意多标签的区别。

准备就绪后，在项目目录中打开创建一个名为`classify.py`的新文件，并插入以下代码（或者跟随 ***“下载”*** 中包含的文件）：

```py
# import the necessary packages
from tensorflow.keras.preprocessing.image import img_to_array
from tensorflow.keras.models import load_model
import numpy as np
import argparse
import imutils
import pickle
import cv2
import os

# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-m", "--model", required=True,
	help="path to trained model model")
ap.add_argument("-l", "--labelbin", required=True,
	help="path to label binarizer")
ap.add_argument("-i", "--image", required=True,
	help="path to input image")
args = vars(ap.parse_args())
```

在**第 2-9 行**我们`import`了这个脚本的必要包。值得注意的是，我们将在这个脚本中使用 Keras 和 OpenCV。

然后我们继续解析第 12-19 行上的三个必需的命令行参数。

从那里，我们加载并预处理输入图像：

```py
# load the image
image = cv2.imread(args["image"])
output = imutils.resize(image, width=400)

# pre-process the image for classification
image = cv2.resize(image, (96, 96))
image = image.astype("float") / 255.0
image = img_to_array(image)
image = np.expand_dims(image, axis=0)
```

我们小心地以与预处理训练数据相同的方式对图像进行预处理。

接下来，我们加载模型+多标签二值化器，对图像进行分类：

```py
# load the trained convolutional neural network and the multi-label
# binarizer
print("[INFO] loading network...")
model = load_model(args["model"])
mlb = pickle.loads(open(args["labelbin"], "rb").read())

# classify the input image then find the indexes of the two class
# labels with the *largest* probability
print("[INFO] classifying image...")
proba = model.predict(image)[0]
idxs = np.argsort(proba)[::-1][:2]
```

我们将`model`和多标签二进制化器从磁盘加载到内存的**行 34 和 35**。

从那里，我们对（预处理的）输入`image`（**第 40 行**）进行分类，并通过以下方式提取最高的两个类别标签索引（**第 41 行**）：

*   按关联概率降序排列数组索引
*   抓取前两个类标签索引，这两个类标签索引因此是我们网络中的前 2 个预测

如果愿意，您可以修改这段代码来返回更多的类标签。我还建议设定概率阈值，只返回置信度为 *> N%* 的标签。

在此基础上，我们将准备分类标签+相关联的置信度值，以便叠加在输出图像上：

```py
# loop over the indexes of the high confidence class labels
for (i, j) in enumerate(idxs):
	# build the label and draw the label on the image
	label = "{}: {:.2f}%".format(mlb.classes_[j], proba[j] * 100)
	cv2.putText(output, label, (10, (i * 30) + 25), 
		cv2.FONT_HERSHEY_SIMPLEX, 0.7, (0, 255, 0), 2)

# show the probabilities for each of the individual labels
for (label, p) in zip(mlb.classes_, proba):
	print("{}: {:.2f}%".format(label, p * 100))

# show the output image
cv2.imshow("Output", output)
cv2.waitKey(0)
```

**行 44-48** 上的循环在`output`图像上画出前两个多标签预测和相应的置信度值。

类似地，**行 51 和 52** 上的循环打印终端中的所有预测。这对于调试非常有用。

最后，我们在屏幕上显示`output`图像（**第 55 行和第 56 行**）。

### Keras 多标签分类结果

让我们使用命令行参数让`classify.py`工作。您不需要修改上面讨论的代码来通过 CNN 传递新的图像。简单地在你的终端中使用[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)，如下所示。

让我们尝试一幅红色连衣裙的图像—注意运行时处理的三个命令行参数：

```py
$ python classify.py --model fashion.model --labelbin mlb.pickle \
	--image examples/example_01.jpg
Using TensorFlow backend.
[INFO] loading network...
[INFO] classifying image...
black: 0.00%
blue: 3.58%
dress: 95.14%
jeans: 0.00%
red: 100.00%
shirt: 64.02%
```

[![](img/f9443835886b1f3d8cbb29e106e15d00.png)](https://pyimagesearch.com/wp-content/uploads/2018/04/keras_multi_label_output_01.png)

**Figure 4：** The image of a red dress has correctly been classified as *“red”* and *“dress”* by our Keras multi-label classification deep learning script.

成功！注意这两个类（*“红色”*和*“礼服”*）是如何被标记为高置信度的。

现在让我们试试一条蓝色的裙子：
