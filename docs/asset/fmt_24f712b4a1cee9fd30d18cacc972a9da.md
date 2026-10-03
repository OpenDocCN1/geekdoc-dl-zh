
*   `--plot`：`matplotlib` 输出图的路径。如果终端中未提供该参数，则分配默认值`plot.png`。

接下来，我们初始化超参数并预处理我们的 MNIST 数据集：

```py
# initialize the number of epochs to train for and batch size
EPOCHS = 25
BS = 32

# load the MNIST dataset
print("[INFO] loading MNIST dataset...")
((trainX, _), (testX, _)) = mnist.load_data()

# add a channel dimension to every image in the dataset, then scale
# the pixel intensities to the range [0, 1]
trainX = np.expand_dims(trainX, axis=-1)
testX = np.expand_dims(testX, axis=-1)
trainX = trainX.astype("float32") / 255.0
testX = testX.astype("float32") / 255.0
```

我们的训练周期将是`25`，我们将使用`32`的批量。

我们继续抓取 MNIST 数据集（**第 30 行**），而**第 34-37 行** (1)向数据集中的每个图像添加通道维度，以及(2)将像素强度缩放到范围`[0, 1]`。

此时，我们将**偏离上周的教程**：

```py
# sample noise from a random normal distribution centered at 0.5 (since
# our images lie in the range [0, 1]) and a standard deviation of 0.5
trainNoise = np.random.normal(loc=0.5, scale=0.5, size=trainX.shape)
testNoise = np.random.normal(loc=0.5, scale=0.5, size=testX.shape)
trainXNoisy = np.clip(trainX + trainNoise, 0, 1)
testXNoisy = np.clip(testX + testNoise, 0, 1)
```

为了**将随机噪声**添加到 MNIST 数字中，我们使用 NumPy 的*随机正态分布*，以`0.5`为中心，标准差为`0.5`（**第 41-44 行**）。

下图显示了添加噪声前*（左）*和添加噪声后*（右）*的图像：

[![](img/e6a649baa88113b8537c9a596f735104.png)](https://pyimagesearch.com/wp-content/uploads/2020/02/keras_denoising_autoencoder_noise_added.png)

**Figure 2:** Prior to training a denoising autoencoder on MNIST with Keras, TensorFlow, and Deep Learning, we take input images *(left)* and deliberately add noise to them *(right)*.

正如你所看到的，我们的图像非常糟糕——从噪声中恢复原始数字需要一个强大的模型。

幸运的是，我们的去噪自动编码器将胜任这项任务：

```py
# construct our convolutional autoencoder
print("[INFO] building autoencoder...")
(encoder, decoder, autoencoder) = ConvAutoencoder.build(28, 28, 1)
opt = Adam(lr=1e-3)
autoencoder.compile(loss="mse", optimizer=opt)

# train the convolutional autoencoder
H = autoencoder.fit(
	trainXNoisy, trainX,
	validation_data=(testXNoisy, testX),
	epochs=EPOCHS,
	batch_size=BS)

# construct a plot that plots and saves the training history
N = np.arange(0, EPOCHS)
plt.style.use("ggplot")
plt.figure()
plt.plot(N, H.history["loss"], label="train_loss")
plt.plot(N, H.history["val_loss"], label="val_loss")
plt.title("Training Loss and Accuracy")
plt.xlabel("Epoch #")
plt.ylabel("Loss/Accuracy")
plt.legend(loc="lower left")
plt.savefig(args["plot"])
```

**第 48 行**构建我们的去噪自动编码器，传递必要的参数。使用初始学习速率为`1e-3`的`Adam`优化器，我们继续用均方差`loss`（**第 49 行和第 50 行**）编译自动编码器。

通过**第 53-57 行**启动培训。使用训练历史数据`H`，**第 60-69 行**绘制损失，将结果数字保存到磁盘。

让我们编写一个快速循环来帮助我们可视化去噪自动编码器的结果：

```py
# use the convolutional autoencoder to make predictions on the
# testing images, then initialize our list of output images
print("[INFO] making predictions...")
decoded = autoencoder.predict(testXNoisy)
outputs = None

# loop over our number of output samples
for i in range(0, args["samples"]):
	# grab the original image and reconstructed image
	original = (testXNoisy[i] * 255).astype("uint8")
	recon = (decoded[i] * 255).astype("uint8")

	# stack the original and reconstructed image side-by-side
	output = np.hstack([original, recon])

	# if the outputs array is empty, initialize it as the current
	# side-by-side image display
	if outputs is None:
		outputs = output

	# otherwise, vertically stack the outputs
	else:
		outputs = np.vstack([outputs, output])

# save the outputs image to disk
cv2.imwrite(args["output"], outputs)
```

我们继续使用我们训练过的自动编码器从测试集中的图像中去除噪声（**第 74 行**）。

然后我们抓取 *N* 个`--samples`值的`original`和重建数据，并放在一起形成一个可视化蒙太奇（**第 78-93 行**）。**第 96 行**将可视化图形写入磁盘进行检查。

## 用 Keras 和 TensorFlow 训练去噪自动编码器

为了训练你的去噪自动编码器，确保你使用本教程的 ***【下载】*** 部分下载源代码。

从那里，打开一个终端并执行以下命令：

```py
$ python train_denoising_autoencoder.py --output output_denoising.png \
	--plot plot_denoising.png
[INFO] loading MNIST dataset...
[INFO] building autoencoder...
Train on 60000 samples, validate on 10000 samples
Epoch 1/25
60000/60000 [==============================] - 85s 1ms/sample - loss: 0.0285 - val_loss: 0.0191
Epoch 2/25
60000/60000 [==============================] - 83s 1ms/sample - loss: 0.0187 - val_loss: 0.0211
Epoch 3/25
60000/60000 [==============================] - 84s 1ms/sample - loss: 0.0177 - val_loss: 0.0174
Epoch 4/25
60000/60000 [==============================] - 84s 1ms/sample - loss: 0.0171 - val_loss: 0.0170
Epoch 5/25
60000/60000 [==============================] - 83s 1ms/sample - loss: 0.0167 - val_loss: 0.0177
...
Epoch 21/25
60000/60000 [==============================] - 67s 1ms/sample - loss: 0.0146 - val_loss: 0.0161
Epoch 22/25
60000/60000 [==============================] - 67s 1ms/sample - loss: 0.0145 - val_loss: 0.0164
Epoch 23/25
60000/60000 [==============================] - 67s 1ms/sample - loss: 0.0145 - val_loss: 0.0158
Epoch 24/25
60000/60000 [==============================] - 67s 1ms/sample - loss: 0.0144 - val_loss: 0.0155
Epoch 25/25
60000/60000 [==============================] - 67s 1ms/sample - loss: 0.0144 - val_loss: 0.0157
[INFO] making predictions...
```

[![](img/292ac1f6f84e996357b747b4c81b137c.png)](https://pyimagesearch.com/wp-content/uploads/2020/02/plot-1.png)

**Figure 3:** Example results from training a deep learning denoising autoencoder with Keras and Tensorflow on the MNIST benchmarking dataset. Inside our training script, we added random noise with NumPy to the MNIST images.

在我的配备 3 GHz 英特尔至强 W 处理器的 iMac Pro 上训练降噪自动编码器花费了 **~32.20 分钟。**

如图 3 所示，我们的训练过程稳定，没有过度适应的迹象。

## 去噪自动编码器结果

我们的去噪自动编码器已经被成功训练，**但是它在去除我们添加到 MNIST 数据集的噪声时表现如何呢？**

要回答这个问题，请看一下**图 4**：

[![](img/d7c5c7cd463be9eb34e952c460535f90.png)](https://pyimagesearch.com/wp-content/uploads/2020/02/keras_denoising_autoencoder_results.png)

**Figure 4:** The results of removing noise from MNIST images using a denoising autoencoder trained with Keras, TensorFlow, and Deep Learning.

在*左侧*我们有添加了噪声的原始 MNIST 数字，而在*右侧*我们有去噪自动编码器的输出— **我们可以清楚地看到去噪自动编码器能够在去除噪声的同时从图像中恢复原始信号（即数字）。**

更先进的去噪自动编码器可用于自动预处理图像，以提高 OCR 准确度。

## 摘要

在本教程中，您了解了**去噪自动编码器**，顾名思义，它是用于从信号中去除噪声的模型。

在计算机视觉的背景下，去噪自动编码器可以被视为*非常*强大的过滤器，可以用于**自动预处理**。例如，去噪自动编码器可用于自动预处理图像，提高 OCR 算法的质量，从而*提高* OCR 准确度。

为了演示去噪自动编码器的运行，我们向 MNIST 数据集添加了噪声，从而大大降低了图像质量，以至于任何模型都难以正确分类图像中的数字。使用我们的去噪自动编码器，我们能够从图像中去除噪声，恢复原始信号（即数字）。

在下周的教程中，您将了解自动编码器的另一个实际应用——异常和异常值检测。

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中输入您的电子邮件地址！***
