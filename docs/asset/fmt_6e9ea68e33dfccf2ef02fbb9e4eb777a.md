
# 构建验证与测试数据集

```py
# build the validation dataset and data input pipeline
valDS = tf.data.Dataset.from_tensor_slices(valPaths)
valDS = (valDS
	.map(load_images, num_parallel_calls=AUTOTUNE)
	.cache()
	.batch(config.BS)
	.prefetch(AUTOTUNE)
)

# build the testing dataset and data input pipeline
testDS = tf.data.Dataset.from_tensor_slices(testPaths)
testDS = (testDS
	.map(load_images, num_parallel_calls=AUTOTUNE)
	.cache()
	.batch(config.BS)
	.prefetch(AUTOTUNE)
)
```

**第 76-82 行**建立验证管道。请注意，我们在这里没有调用`shuffle`或`augment`，这是因为：

1. 验证数据不需要被打乱
2. 数据扩充不适用于验证数据

我们仍然使用`prefetch`，因为这允许我们在每个时期结束时优化评估例程。

类似地，我们在**第 85-91 行**创建测试`tf.data`管道。

# 实例化网络架构

如果不考虑数据集初始化，我们会实例化我们的网络架构：

```py
# initialize our CancerNet model and compile it
model = CancerNet.build(width=48, height=48, depth=3,
	classes=1)
opt = Adagrad(lr=config.INIT_LR,
	decay=config.INIT_LR / config.NUM_EPOCHS)
model.compile(loss="binary_crossentropy", optimizer=opt,
	metrics=["accuracy"])
```

**第 94 和 95 行**初始化`CancerNet`模型。我们在这里提供`classes=1`，尽管这是一个两类问题，因为我们在`CancerNet`中有一个 sigmoid 激活函数作为最终层——sigmoid 激活将自然地处理这个两类问题。

然后，我们初始化优化器，并使用二进制交叉熵损失编译模型。

# 训练模型

从那里，培训可以开始：

```py
# initialize an early stopping callback to prevent the model from
# overfitting
es = EarlyStopping(
	monitor="val_loss",
	patience=config.EARLY_STOPPING_PATIENCE,
	restore_best_weights=True)

# fit the model
H = model.fit(
	x=trainDS,
	validation_data=valDS,
	class_weight=classWeight,
	epochs=config.NUM_EPOCHS,
	callbacks=[es],
	verbose=1)

# evaluate the model on test set
(_, acc) = model.evaluate(testDS)
print("[INFO] test accuracy: {:.2f}%...".format(acc * 100))
```

**第 103-106 行**初始化`EarlyStopping`标准。如果验证损失在总共`EARLY_STOPPING_PATIENCE`个时期后没有下降，那么我们将停止训练过程并保存 CPU/GPU 周期。

在**第 109-115 行**上调用`model.fit`开始训练过程。

如果你以前曾经用 Keras/TensorFlow 训练过一个模型，那么这个函数调用应该看起来很熟悉，但是请注意，为了利用`tf.data`，我们需要做的就是通过我们的训练和测试`tf.data`管道对象——**真的很容易！**

**第 118 和 119 行**在测试集上评估模型。

# 绘制训练历史

最后一步是绘制我们的训练历史：

```py
# plot the training loss and accuracy
plt.style.use("ggplot")
plt.figure()
plt.plot(H.history["loss"], label="train_loss")
plt.plot(H.history["val_loss"], label="val_loss")
plt.plot(H.history["accuracy"], label="train_acc")
plt.plot(H.history["val_accuracy"], label="val_acc")
plt.title("Training Loss and Accuracy on Dataset")
plt.xlabel("Epoch #")
plt.ylabel("Loss/Accuracy")
plt.legend(loc="lower left")
plt.savefig(args["plot"])
```

然后将结果图保存到磁盘。

## TensorFlow 和 tf.data 管道结果

我们现在准备使用定制的`tf.data`管道来训练一个卷积神经网络。

首先访问本教程的**【下载】**部分来检索源代码。从那里，您可以启动`train_model.py`脚本：

```py
$ python train_model.py 
1562/1562 [==============================] - 39s 23ms/step - loss: 0.6887 - accuracy: 0.7842 - val_loss: 0.4085 - val_accuracy: 0.8357
Epoch 2/40
1562/1562 [==============================] - 30s 19ms/step - loss: 0.5556 - accuracy: 0.8317 - val_loss: 0.5096 - val_accuracy: 0.7744
Epoch 3/40
1562/1562 [==============================] - 30s 19ms/step - loss: 0.5384 - accuracy: 0.8378 - val_loss: 0.5246 - val_accuracy: 0.7727
Epoch 4/40
1562/1562 [==============================] - 30s 19ms/step - loss: 0.5296 - accuracy: 0.8412 - val_loss: 0.5035 - val_accuracy: 0.7819
Epoch 5/40
1562/1562 [==============================] - 30s 19ms/step - loss: 0.5227 - accuracy: 0.8431 - val_loss: 0.5045 - val_accuracy: 0.7856
Epoch 6/40
1562/1562 [==============================] - 30s 19ms/step - loss: 0.5177 - accuracy: 0.8451 - val_loss: 0.4866 - val_accuracy: 0.7937
434/434 [==============================] - 5s 12ms/step - loss: 0.4184 - accuracy: 0.8333
[INFO] test accuracy: 83.33%...
```

正如你所看到的，我们在检测输入图像中的乳腺癌时获得了大约 83% 的准确率。但是*更有趣的*是查看每个历元的速度——**注意，使用`tf.data`会导致历元花费大约 30 秒来完成。**

现在让我们将 epoch speed 与我们关于乳腺癌分类的[原始教程](https://pyimagesearch.com/2019/02/18/breast-cancer-classification-with-keras-and-deep-learning/)进行比较，该教程利用了`ImageDataGenerator`功能：

```py
$ python train_model.py
Found 199818 images belonging to 2 classes.
Found 22201 images belonging to 2 classes.
Found 55505 images belonging to 2 classes.
Epoch 1/40
6244/6244 [==============================] - 142s 23ms/step - loss: 0.5954 - accuracy: 0.8211 - val_loss: 0.5407 - val_accuracy: 0.7796
Epoch 2/40
6244/6244 [==============================] - 135s 22ms/step - loss: 0.5520 - accuracy: 0.8333 - val_loss: 0.4786 - val_accuracy: 0.8097
Epoch 3/40
6244/6244 [==============================] - 133s 21ms/step - loss: 0.5423 - accuracy: 0.8358 - val_loss: 0.4532 - val_accuracy: 0.8202
...
Epoch 38/40
6244/6244 [==============================] - 133s 21ms/step - loss: 0.5248 - accuracy: 0.8408 - val_loss: 0.4269 - val_accuracy: 0.8300
Epoch 39/40
6244/6244 [==============================] - 133s 21ms/step - loss: 0.5254 - accuracy: 0.8415 - val_loss: 0.4199 - val_accuracy: 0.8318
Epoch 40/40
6244/6244 [==============================] - 133s 21ms/step - loss: 0.5244 - accuracy: 0.8422 - val_loss: 0.4219 - val_accuracy: 0.8314
```

**使用`ImageDataGenerator`作为数据管道导致需要大约 133 秒来完成的时期。**

数字说明了一切——通过用`tf.data`替换`ImageDataGenerator`调用，我们获得了大约 **4.4 倍的加速！**

如果你愿意做一些额外的工作来编写一个定制的`tf.data`管道，那么性能的提升是非常值得的。

## 总结

在本教程中，您学习了如何使用 TensorFlow 和`tf.data`模块实现自定义数据管道来训练深度神经网络。

在训练我们的网络时，当使用`tf.data`而不是`ImageDataGenerator`时，我们获得了 **4.4 倍的加速比**。

缺点是它*要求我们编写额外的代码，包括实现两个自定义函数：*

1. 一个用来加载我们的图像数据，然后解析类标签
2. 另一个执行一些基本的数据扩充

说到数据扩充，下周我们将学习一些更高级的技术，在`tf.data`管道内执行数据扩充——请继续收听该教程，您不会想错过它的。

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！**
