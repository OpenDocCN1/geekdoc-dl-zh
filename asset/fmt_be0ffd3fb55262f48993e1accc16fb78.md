
我们的数据准备工作还没有完成。接下来，我们将对我们的`labels`进行编码，对我们的数据集进行分区，并为[数据扩充](https://pyimagesearch.com/2019/07/08/keras-imagedatagenerator-and-data-augmentation/)做准备：

```py
# perform one-hot encoding on the labels
lb = LabelBinarizer()
labels = lb.fit_transform(labels)
labels = to_categorical(labels)

# partition the data into training and testing splits using 80% of
# the data for training and the remaining 20% for testing
(trainX, testX, trainY, testY) = train_test_split(data, labels,
	test_size=0.20, stratify=labels, random_state=42)

# construct the training image generator for data augmentation
aug = ImageDataGenerator(
	rotation_range=20,
	zoom_range=0.15,
	width_shift_range=0.2,
	height_shift_range=0.2,
	shear_range=0.15,
	horizontal_flip=True,
	fill_mode="nearest")
```

**第 67-69 行** one-hot 编码我们的类标签，这意味着我们的数据将采用以下格式：

```py
$ python  train_mask_detector.py --dataset  dataset 
[INFO] loading images...
-> (trainX, testX, trainY, testY) = train_test_split(data, labels,
(Pdb) labels[500:]
array([[1., 0.],
       [1., 0.],
       [1., 0.],
       ...,
       [0., 1.],
       [0., 1.],
       [0., 1.]], dtype=float32)
(Pdb)
```

```py
# load the MobileNetV2 network, ensuring the head FC layer sets are
# left off
baseModel = MobileNetV2(weights="imagenet", include_top=False,
	input_tensor=Input(shape=(224, 224, 3)))

# construct the head of the model that will be placed on top of the
# the base model
headModel = baseModel.output
headModel = AveragePooling2D(pool_size=(7, 7))(headModel)
headModel = Flatten(name="flatten")(headModel)
headModel = Dense(128, activation="relu")(headModel)
headModel = Dropout(0.5)(headModel)
headModel = Dense(2, activation="softmax")(headModel)

# place the head FC model on top of the base model (this will become
# the actual model we will train)
model = Model(inputs=baseModel.input, outputs=headModel)

# loop over all layers in the base model and freeze them so they will
# *not* be updated during the first training process
for layer in baseModel.layers:
	layer.trainable = False
```

微调设置分为三个步骤：

1. 用预先训练好的 [ImageNet](http://www.image-net.org/) 权重加载 MobileNet，留下网络头（**行 88 和 89**）
2. 构建一个新的 FC 头，并将其附加到基座上以代替旧的头（**第 93-102 行**）
3. 冻结网络的基本层（**行 106 和 107**）。这些基本层的权重在反向传播过程中不会更新，而头层权重*将*被调整。

微调是一种策略，我几乎总是推荐这种策略来建立基线模型，同时节省大量时间。要了解更多关于理论、目的和策略的信息，请参考我的[微调博文](https://pyimagesearch.com/tag/fine-tuning/)和 *[用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)*（从业者捆绑第五章）。

准备好数据和用于微调的模型架构后，我们现在准备编译和训练我们的面罩检测器网络：

```py
# compile our model
print("[INFO] compiling model...")
opt = Adam(lr=INIT_LR, decay=INIT_LR / EPOCHS)
model.compile(loss="binary_crossentropy", optimizer=opt,
	metrics=["accuracy"])

# train the head of the network
print("[INFO] training head...")
H = model.fit(
	aug.flow(trainX, trainY, batch_size=BS),
	steps_per_epoch=len(trainX) // BS,
	validation_data=(testX, testY),
	validation_steps=len(testX) // BS,
	epochs=EPOCHS)
```

训练完成后，我们将在测试集上评估结果模型：

```py
# make predictions on the testing set
print("[INFO] evaluating network...")
predIdxs = model.predict(testX, batch_size=BS)

# for each image in the testing set we need to find the index of the
# label with corresponding largest predicted probability
predIdxs = np.argmax(predIdxs, axis=1)

# show a nicely formatted classification report
print(classification_report(testY.argmax(axis=1), predIdxs,
	target_names=lb.classes_))

# serialize the model to disk
print("[INFO] saving mask detector model...")
model.save(args["model"], save_format="h5")
```

我们的最后一步是绘制精度和损耗曲线：

```py
# plot the training loss and accuracy
N = EPOCHS
plt.style.use("ggplot")
plt.figure()
plt.plot(np.arange(0, N), H.history["loss"], label="train_loss")
plt.plot(np.arange(0, N), H.history["val_loss"], label="val_loss")
plt.plot(np.arange(0, N), H.history["accuracy"], label="train_acc")
plt.plot(np.arange(0, N), H.history["val_accuracy"], label="val_acc")
plt.title("Training Loss and Accuracy")
plt.xlabel("Epoch #")
plt.ylabel("Loss/Accuracy")
plt.legend(loc="lower left")
plt.savefig(args["plot"])
```

一旦我们的绘图准备就绪，**第 152 行**使用`--plot`文件路径将数字保存到磁盘。

### 用 Keras/TensorFlow 训练新冠肺炎口罩检测器

我们现在准备使用 Keras、TensorFlow 和深度学习来训练我们的面罩检测器。

确保您已经使用本教程的 ***【下载】*** 部分下载源代码和面罩数据集。

从那里，打开一个终端，并执行以下命令：

```py
$ python train_mask_detector.py --dataset dataset
[INFO] loading images...
[INFO] compiling model...
[INFO] training head...
Train for 34 steps, validate on 276 samples
Epoch 1/20
34/34 [==============================] - 30s 885ms/step - loss: 0.6431 - accuracy: 0.6676 - val_loss: 0.3696 - val_accuracy: 0.8242
Epoch 2/20
34/34 [==============================] - 29s 853ms/step - loss: 0.3507 - accuracy: 0.8567 - val_loss: 0.1964 - val_accuracy: 0.9375
Epoch 3/20
34/34 [==============================] - 27s 800ms/step - loss: 0.2792 - accuracy: 0.8820 - val_loss: 0.1383 - val_accuracy: 0.9531
Epoch 4/20
34/34 [==============================] - 28s 814ms/step - loss: 0.2196 - accuracy: 0.9148 - val_loss: 0.1306 - val_accuracy: 0.9492
Epoch 5/20
34/34 [==============================] - 27s 792ms/step - loss: 0.2006 - accuracy: 0.9213 - val_loss: 0.0863 - val_accuracy: 0.9688
...
Epoch 16/20
34/34 [==============================] - 27s 801ms/step - loss: 0.0767 - accuracy: 0.9766 - val_loss: 0.0291 - val_accuracy: 0.9922
Epoch 17/20
34/34 [==============================] - 27s 795ms/step - loss: 0.1042 - accuracy: 0.9616 - val_loss: 0.0243 - val_accuracy: 1.0000
Epoch 18/20
34/34 [==============================] - 27s 796ms/step - loss: 0.0804 - accuracy: 0.9672 - val_loss: 0.0244 - val_accuracy: 0.9961
Epoch 19/20
34/34 [==============================] - 27s 793ms/step - loss: 0.0836 - accuracy: 0.9710 - val_loss: 0.0440 - val_accuracy: 0.9883
Epoch 20/20
34/34 [==============================] - 28s 838ms/step - loss: 0.0717 - accuracy: 0.9710 - val_loss: 0.0270 - val_accuracy: 0.9922
[INFO] evaluating network...
              precision    recall  f1-score   support

   with_mask       0.99      1.00      0.99       138
without_mask       1.00      0.99      0.99       138

    accuracy                           0.99       276
   macro avg       0.99      0.99      0.99       276
weighted avg       0.99      0.99      0.99       276
```

如你所见，我们在测试集上获得了 **~99%的准确率**。

查看**图 10**，我们可以看到几乎没有过度拟合的迹象，验证损失*低于培训损失*（我在这篇博文中讨论了[这一现象](https://pyimagesearch.com/2019/10/14/why-is-my-validation-loss-lower-than-my-training-loss/)）。

鉴于这些结果，我们希望我们的模型能够很好地推广到我们的训练和测试集之外的图像。

### 用 OpenCV 实现我们的新冠肺炎人脸面具检测器

既然我们的面罩检测器已经过培训，让我们来学习如何：

1. 从磁盘加载输入图像
2. 检测图像中的人脸
3. 应用我们的面罩检测器将面部分类为`with_mask`或`without_mask`

打开目录结构中的`detect_mask_image.py`文件，让我们开始吧：

```py
# import the necessary packages
from tensorflow.keras.applications.mobilenet_v2 import preprocess_input
from tensorflow.keras.preprocessing.image import img_to_array
from tensorflow.keras.models import load_model
import numpy as np
import argparse
import cv2
import os
```

我们的驱动程序脚本需要三个 TensorFlow/Keras 导入来（1）加载我们的 MaskNet 模型和（2）预处理输入图像。

显示和图像操作需要 OpenCV。

下一步是解析[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

```py
# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
	help="path to input image")
ap.add_argument("-f", "--face", type=str,
	default="face_detector",
	help="path to face detector model directory")
ap.add_argument("-m", "--model", type=str,
	default="mask_detector.model",
	help="path to trained face mask detector model")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
args = vars(ap.parse_args())
```

我们的四个命令行参数包括：

* `--image`：包含用于推断的面部的输入图像的路径
* `--face`：人脸检测器模型目录的路径（我们需要在分类之前定位人脸）
* `--model`：我们之前在本教程中训练的面罩检测器模型的路径
* `--confidence`：可选的概率阈值可以设置为覆盖 50%来过滤弱的人脸检测

接下来，我们将加载我们的人脸检测器和人脸面具分类器模型：
