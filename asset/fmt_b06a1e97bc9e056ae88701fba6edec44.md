
# 使用机器学习对图像去噪以获得更好的 OCR 准确度

## 训练我们的文档去噪模型

```py
# train a random forest regressor on our data
print("[INFO] training model...")
model = RandomForestRegressor(n_estimators=10)
model.fit(trainX, trainY)

# compute the root mean squared error on the testing set
print("[INFO] evaluating model...")
preds = model.predict(testX)
rmse = np.sqrt(mean_squared_error(testY, preds))
print("[INFO] rmse: {}".format(rmse))

# serialize our random forest regressor to disk
f = open(config.MODEL_PATH, "wb")
f.write(pickle.dumps(model))
f.close()
```

第 39 行初始化我们的`RandomForestRegressor`，指示它训练 10 个独立的回归树。然后在第 40 行上训练该模型。

训练完成后，我们计算均方根误差（RMSE）来衡量我们在预测干净、去噪的图像方面做得有多好。更低的误差值，表示把工作做得更好。

最后，我们将训练好的 RFR 模型序列化到磁盘上，这样我们就可以用它来预测我们的噪声图像。

随着我们的`train_denoiser.py`脚本的实现，我们现在准备训练我们的自动图像降噪器！首先，打开一个 shell，然后执行`train_denoiser.py`脚本：

```py
$ time python train_denoiser.py
[INFO] loading dataset...
[INFO] training model...
[INFO] evaluating model...
[INFO] rmse: 0.04990744293857625

real	1m18.708s
user	1m19.361s
sys     0m0.894s
```

训练我们的脚本只需要一分多钟，产生了一个约 0.05 的 RMSE。这是一个非常低的损失值，表明我们的模型成功地接受了有噪声的输入像素 ROI，并正确地预测了目标输出值。

检查我们的项目目录结构，您会看到 RFR 模型已经被序列化到磁盘上，名为`denoiser.pickle`：

```py
$ ls -l *.pickle
adrianrosebrock  staff  77733392 Oct 23 denoiser.pickle
```

在下一节中，我们将从磁盘中加载经过训练的`denoiser.pickle`模型，然后使用它来自动清理和预处理我们的输入文档。

## 创建文档降噪脚本

这个项目的最后一步是采用我们训练过的 denoiser 模型来自动清理我们的输入图像。

现在打开`denoise_document.py`，我们将看到这个过程是如何完成的：

```py
# import the necessary packages
from config import denoise_config as config
from pyimagesearch.denoising import blur_and_threshold
from imutils import paths
import argparse
import pickle
import random
import cv2
```

第 2-8 行处理导入我们需要的 Python 包。然后我们继续解析我们的命令行参数：

```py
# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-t", "--testing", required=True,
	help="path to directory of testing images")
ap.add_argument("-s", "--sample", type=int, default=10,
	help="sample size for testing images")
args = vars(ap.parse_args())
```

我们的`denoise_document.py`脚本接受两个命令行参数：

1. `--testing`：包含 Kaggle 的 [*去噪脏文档*](https://www.kaggle.com/c/denoising-dirty-documents/data) 数据集测试图像的目录路径
2. `--sample`：当应用我们的去噪模型时，我们将采样的测试图像的数量

说到我们的去噪模型，让我们从磁盘加载序列化模型：

```py
# load our document denoiser from disk
model = pickle.loads(open(config.MODEL_PATH, "rb").read())

# grab the paths to all images in the testing directory and then
# randomly sample them
imagePaths = list(paths.list_images(args["testing"]))
random.shuffle(imagePaths)
imagePaths = imagePaths[:args["sample"]]
```

我们还抓取测试集的所有`imagePaths`部分，随机洗牌，然后选择总共`--sample`个图像，在这些图像中应用我们的自动降噪模型。

让我们循环一遍`imagePaths`的样本：

```py
# loop over the sampled image paths
for imagePath in imagePaths:
	# load the image, convert it to grayscale, and clone it
	print("[INFO] processing {}".format(imagePath))
	image = cv2.imread(imagePath)
	image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
	orig = image.copy()

	# pad the image followed by blurring/thresholding it
	image = cv2.copyMakeBorder(image, 2, 2, 2, 2,
		cv2.BORDER_REPLICATE)
	image = blur_and_threshold(image)
```

这里，我们执行的预处理步骤与我们在培训阶段使用的步骤相同：

- 我们从磁盘加载输入图像
- 将其转换为灰度
- 在每个方向用两个像素填充图像
- 应用`blur_and_threshold`功能

现在我们需要循环处理过的`image`并提取每个 `5 x 5` 像素邻域的 ROI：

```py
	# initialize a list to store our ROI features (i.e., 5x5 pixel
	# neighborhoods)
	roiFeatures = []

	# slide a 5x5 window across the image
	for y in range(0, image.shape[0]):
		for x in range(0, image.shape[1]):
			# extract the window ROI and grab the spatial dimensions
			roi = image[y:y + 5, x:x + 5]
			(rH, rW) = roi.shape[:2]

			# if the ROI is not 5x5, throw it out
			if rW != 5 or rH != 5:
				continue

			# our features will be the flattened 5x5=25 pixels from
			# the training ROI
			features = roi.flatten()
			roiFeatures.append(features)
```

第 42 行初始化一个列表`roiFeatures`，以存储每个`5 x 5` 邻域。

然后我们将一个`5 x 5` 窗口从*左右*和*上下*滑过`image`。在窗口的每一步，我们提取`roi`（第 48 行），抓取它的空间维度（第 49 行），如果 ROI 大小不是`5 x 5`（第 52 行和第 53 行）。

然后我们取我们的`5 x 5` 像素邻域，展平成一个`features`的列表，更新我们的`roiFeatures`列表（第 57 行和第 58 行）。

现在，在我们的滑动窗口`for`循环之外，我们用每一个可能的`5 x 5` 像素邻域填充了我们的`roiFeatures`。

然后我们可以对这些`roiFeatures`进行预测，得到最终的清洁图像：

```py
	# use the ROI features to predict the pixels of our new denoised
	# image
	pixels = model.predict(roiFeatures)

	# the pixels list is currently a 1D array so we need to reshape
	# it to a 2D array (based on the original input image dimensions)
	# and then scale the pixels from the range [0, 1] to [0, 255]
	pixels = pixels.reshape(orig.shape)
	output = (pixels * 255).astype("uint8")

	# show the original and output images
	cv2.imshow("Original", orig)
	cv2.imshow("Output", output)
	cv2.waitKey(0)
```

第 62 行调用`.predict`方法作为我们的 RFR，产生`pixels`，我们的前景对背景预测。

然而，我们的`pixels`列表目前是一个 1D 数组，所以我们必须注意将`reshape`数组转换成 2D 图像，然后将像素亮度缩放回`[0, 255]`（第 67 行和第 68 行）。

最后，我们可以在屏幕上显示原始图像（有噪声的图像）和输出图像（干净的图像）。

## 运行我们的文档降噪器

你成功了！这是一个很长的章节，但是我们终于准备好将我们的文档 denoiser 应用于我们的测试数据。

要查看我们的`denoise_document.py`脚本的运行情况，请打开一个终端并执行以下命令：

```py
$ python denoise_document.py --testing denoising-dirty-documents/test
[INFO] processing denoising-dirty-documents/test/133.png
[INFO] processing denoising-dirty-documents/test/160.png
[INFO] processing denoising-dirty-documents/test/40.png
[INFO] processing denoising-dirty-documents/test/28.png
[INFO] processing denoising-dirty-documents/test/157.png
[INFO] processing denoising-dirty-documents/test/190.png
[INFO] processing denoising-dirty-documents/test/100.png
[INFO] processing denoising-dirty-documents/test/49.png
[INFO] processing denoising-dirty-documents/test/58.png
[INFO] processing denoising-dirty-documents/test/10.png
```

我们的结果可以在图 6 中看到。每个样本的*左侧*图像显示有噪声的输入文档，包括污点、褶皱、折叠等。右边的*显示了我们的 RFR 生成的清晰图像。

如你所见，我们的 RFR 在自动清理这些图像方面做得非常好！

## 总结

在本教程中，您学习了如何使用计算机视觉和机器学习对脏文档进行降噪。

使用这种方法，我们可以接受已经“损坏”的文档图像，包括裂口、撕裂、污点、起皱、折叠等。然后，通过以一种新的方式应用机器学习，我们可以将这些图像清理到接近原始状态，使 OCR 引擎更容易检测文本，提取文本，并正确地进行 OCR。

当你发现自己将 OCR 应用于真实世界的图像时，*尤其是*扫描的文档，你将不可避免地遇到质量差的文档。不幸的是，当这种情况发生时，您的 OCR 准确性可能会受到影响。

与其认输，不如考虑一下本教程中使用的技术会有什么帮助。是否可以手动预处理这些图像的子集，然后将它们用作训练数据？在此基础上，您可以训练一个模型，该模型可以接受有噪声的像素 ROI，然后生成原始、干净的输出。

通常，我们不使用原始像素作为机器学习模型的输入（当然，卷积神经网络除外）。通常，我们会使用一些特征检测器或描述符提取器来量化输入图像。从那里，产生的特征向量被交给机器学习模型。

很少有人看到标准的机器学习模型对原始像素强度进行操作。这是一个巧妙的技巧，但感觉在实践中并不可行。然而，正如你在这里看到的，这个方法是有效的！

我希望在实现文档去噪管道时，您可以将本教程作为一个起点。

更深入地说，您可以使用去噪自动编码器来提高去噪质量。在这一章中，我们使用了一个随机森林回归器，一个不同决策树的集合。你可能想探索的另一个系综是极端梯度增强，简称 XGBoost。

### 引用信息

A. Rosebrock，“使用机器学习对图像去噪以获得更好的 OCR 准确度”，*PyImageSearch*，2021，[https://PyImageSearch . com/2021/10/20/Using-Machine-Learning-to-de-noise-Images-for-Better-OCR-Accuracy/](https://pyimagesearch.com/2021/10/20/using-machine-learning-to-denoise-images-for-better-ocr-accuracy/)

```
@article{Rosebrock_2021_Denoise,
author = {Adrian Rosebrock},
title = {Using Machine Learning to Denoise Images for Better {OCR} Accuracy},
journal = {PyImageSearch},
year = {2021},
note = {https://pyimagesearch.com/2021/10/20/using-machine-learning-to-denoise-images-for-better-ocr-accuracy/},
}
```

要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！
