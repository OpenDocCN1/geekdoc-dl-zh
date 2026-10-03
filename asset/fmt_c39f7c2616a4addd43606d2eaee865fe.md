
因此，我们得到最终的**验证损失**为`0.0021`和**验证 PSNR** 得分`25.9741`。

**图 3** 显示了训练历史曲线，显示了不同时期的训练损失和 PSNR 分数。

### 像素混洗生成超分辨率图像

既然我们的模特培训结束了，那就来讨论几件事吧。我们模型的图表和分数表明，`RDB`的使用并没有显著提高`PSNR`的统计数据。那么，我们的模型擅长于哪里呢？让我们测试一下，自己看看。

为了最终通过使用经过训练的具有`RDB`的亚像素 CNN 应用超分辨率来生成图像，让我们打开`generate_super_res.py`并开始编码。

```py
# USAGE
# python generate_super_res.py

# import the necessary packages
from pyimagesearch import config
from PIL import Image
from tensorflow.keras.preprocessing.image import load_img
from tensorflow.keras.models import load_model
from imutils import paths
import matplotlib.pyplot as plt
import tensorflow as tf
import numpy as np

def psnr(orig, pred):
	# cast the target images to integer
	orig = orig * 255.0
	orig = tf.cast(orig, tf.uint8)
	orig = tf.clip_by_value(orig, 0, 255)

	# cast the predicted images to integer
	pred = pred * 255.0
	pred = tf.cast(pred, tf.uint8)
	pred = tf.clip_by_value(pred, 0, 255)

	# return the psnr
	return tf.image.psnr(orig, pred, max_val=255)
```

我们从第 15 行开始，定义另一个函数`psnr`，它计算预测输出和原始图像的`PSNR`。如前所述，`PSNR`越高，结果越好。

```py
def load_image(imagePath):
	# load image from disk and downsample it using the bicubic method
	orig = load_img(imagePath)
	downsampled = orig.resize((orig.size[0] // config.DOWN_FACTOR,
		orig.size[1] // config.DOWN_FACTOR), Image.BICUBIC)

	# return a tuple of the original and downsampled image
	return (orig, downsampled)
```

在第 29 行上，我们编写了一个辅助函数`load_image`，它将图像路径作为参数，并返回原始图像和缩减采样后的图像。注意在第 32 和 33 行上，我们根据在`config.py`模块中定义的`DOWN_FACTOR`对图像进行下采样。这是非常重要的一步，因为我们模型的输出尺寸取决于此。

```py
def get_y_channel(image):
	# convert the image to YCbCr colorspace and then split it to get the
	# individual channels
	ycbcr = image.convert("YCbCr")
	(y, cb, cr) = ycbcr.split()

	# convert the y-channel to a numpy array, cast it to float, and
	# scale its pixel range to [0, 1]
	y = np.array(y)
	y = y.astype("float32") / 255.0

	# return a tuple of the individual channels
	return (y, cb, cr)
```

接下来，我们定义一个名为`get_y_channel`的函数，它将`RGB`图像转换为其等效的`YCbCr`形式，以隔离`Y`通道。根据我们在整个博客中维护的东西，在通过我们的模型之前，我们将像素值缩放到范围`[0.0, 1.0]`（第 47 行）。

```py
def clip_numpy(image):
	# cast image to integer, clip its pixel range to [0, 255]
	image = tf.cast(image * 255.0, tf.uint8)
	image = tf.clip_by_value(image, 0, 255).numpy()

	# return the image
	return image
```

第 52-58 行包含我们最后的辅助函数`clip_numpy`，它根据给定的范围裁剪图像的值。由于该函数是我们后处理步骤的一部分，我们将从`[0.0, 1.0]`（第 54 行）再次将范围扩大到`[0, 255]`，并剪裁任何超出给定边界（第 55 行）的值。

```py
def postprocess_image(y, cb, cr):
	# do a bit of initial preprocessing, reshape it to match original
	# size, and then convert it to a PIL Image
	y = clip_numpy(y).squeeze()
	y = y.reshape(y.shape[0], y.shape[1])
	y = Image.fromarray(y, mode="L")

	# resize the other channels of the image to match the original
	# dimension
	outputCB= cb.resize(y.size, Image.BICUBIC)
	outputCR= cr.resize(y.size, Image.BICUBIC)

	# merge the resized channels altogether and return it as a numpy
	# array
	final = Image.merge("YCbCr", (y, outputCB, outputCR)).convert("RGB")
	return np.array(final)
```

在这里，让我提醒你，我们的模型只适用于`Y`通道，因此也将输出一个`Y`通道。第 60-75 行包含`postprocess_image`将我们的预测结果转换成`RGB`图像。

完成所有的效用函数后，我们终于可以继续生成一些超分辨率图像了。我们创建一个名为`testPaths`的变量，它将包含所有可用测试图像的路径。第二个变量`currentTestPaths`将在每次被调用时从可用的测试路径中随机选择 10 个值。我们还加载了之前保存的模型。

```py
# load the test image paths from disk and select ten paths randomly
print("[INFO] loading test images...")
testPaths = list(paths.list_images(config.TEST_SET))
currentTestPaths = np.random.choice(testPaths, 10)

# load our super-resolution model from disk
print("[INFO] loading model...")
superResModel = load_model(config.SUPER_RES_MODEL,
	custom_objects={"psnr" : psnr})
```

遍历`currentTestPaths`（第 80 行）中可用的测试图像路径，我们将图像通过我们的模型，并将预测与使用朴素双三次方法（用于放大图像的旧技术之一）调整大小的图像进行比较。

```py
# iterate through our test image paths
print("[INFO] performing predictions...")
for (i, path) in enumerate(currentTestPaths):
	# grab the original and the downsampled images from the
	# current path
	(orig, downsampled) = load_image(path)

	# retrieve the individual channels of the current image and perform
	# inference
	(y, cb, cr) = get_y_channel(downsampled)
	upscaledY = superResModel.predict(y[None, ...])[0]

	# postprocess the output and apply the naive bicubic resizing to
	# the downsampled image for comparison
	finalOutput = postprocess_image(upscaledY, cb, cr)
	naiveResizing = downsampled.resize(orig.size, Image.BICUBIC)

	# visualize the results and save them to disk
	path = os.path.join(config.VISUALIZATION_PATH, f"{i}_viz.png")
	(fig, (ax1, ax2)) = plt.subplots(ncols=2, figsize=(12, 12))
	ax1.imshow(naiveResizing)
	ax2.imshow(finalOutput.astype("int"))
	ax1.set_title("Naive Bicubic Resizing")
	ax2.set_title("Super-res Model")
	fig.savefig(path, dpi=300, bbox_inches="tight")
```

一旦进入循环，我们从第 92 行开始，将当前迭代中的路径传递给`load_image`函数，然后用`get_y_channel`函数隔离`Y`通道。在第 97 行上，我们将隔离的`Y`通道传递给我们的超分辨率模型。注意格式是怎样的`superResModel.predict(y)[0]`。这是因为我们只需要模型输出的列表中第一个元素的值。我们通过`postprocess_image`函数传递预测的输出。

我们已经完成了推理代码。在第 105 行处，我们引用了为保存可视化效果而创建的目录。现在是时候浏览由第 106-111 行生成的剧情了。

### 可视化生成的超分辨率图像

有了所有的代码，我们剩下要做的就是在 shell 脚本中运行`python generate_super_res.py`命令。

```py
$ python generate_super_res.py
[INFO] loading test images...
[INFO] loading model...
[INFO] performing predictions...
```

如前所述，使用**剩余密集块**对`PSNR`属性没有任何显著影响。然而，通过对图像（图 4-7）的可视化，我们看到它们在视觉质量上比简单的双三次方法优越。从这些可视化中可以得出一个微妙的结论；`RDNs`很好地学习了**层次特征**，足以让图像升级到如此值得称赞的视觉质量。

## 总结

在本教程中，我们学习了一种方法来实现超分辨率的帮助下，一个有效的亚像素 CNN 拟合剩余密集块。在这个过程中，我们还遇到了几个在实现中使用的漂亮概念。

最后，我们观察到子像素 CNN 产生了与原始图像几乎相同质量的图像。鼓励读者修改参数（例如，`RDB`内的层数）以查看结果是如何受到影响的。当你与全世界分享你的结果时，一定要标记 PyImageSearch（[@PyImageSearch](https://twitter.com/hashtag/pyimagesearch?src=hashtag_click)）！

### 引用信息

**Chakraborty，D.** “使用 TensorFlow、Keras 和深度学习的像素混洗超分辨率”， *PyImageSearch* ，2021 年，[https://PyImageSearch.com/2021/09/27/Pixel-shuffle-super-resolution-with-tensorflow-Keras-and-deep-learning/](https://pyimagesearch.com/2021/09/27/pixel-shuffle-super-resolution-with-tensorflow-keras-and-deep-learning/)

`@article{dev2021, author = {Devjyoti Chakraborty}, title = {Pixel Shuffle Super Resolution with {TensorFlow}, {K}eras, and Deep Learning}, journal = {PyImageSearch}, year = {2021}, note = {https://pyimagesearch.com/2021/09/27/pixel-shuffle-super-resolution-with-tensorflow-keras-and-deep-learning/}, }`

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！**
