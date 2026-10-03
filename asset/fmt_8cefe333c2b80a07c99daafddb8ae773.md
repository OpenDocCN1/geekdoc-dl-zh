
### 实现特征提取脚本

定义了`blur_and_threshold`函数后，我们可以继续编写`build_features.py`脚本。

顾名思义，这个脚本负责从*有噪*图像中创建`5 x 5 - 25-d`特征向量，然后从相应的黄金标准图像中提取*目标*（即清理后的）像素值。

我们将以 CSV 格式将这些特征保存到磁盘，然后在“实现我们的去噪训练脚本”一节中对它们训练一个随机森林回归模型。

现在让我们开始实施：

```py
# import the necessary packages
from config import denoise_config as config
from pyimagesearch.denoising import blur_and_threshold
from imutils import paths
import progressbar
import random
import cv2
```

**第 2 行**导入`config`来访问数据集文件路径并输出 CSV 文件路径。注意，我们在这里使用了`blur_and_threshold`函数。

下面的代码块获取`TRAIN_PATH`（噪声图像）和`CLEANED_PATH`（我们的 RFR 将学习预测的干净图像）中所有图像的路径：

```py
# grab the paths to our training images
trainPaths = sorted(list(paths.list_images(config.TRAIN_PATH)))
cleanedPaths = sorted(list(paths.list_images(config.CLEANED_PATH)))

# initialize the progress bar
widgets = ["Creating Features: ", progressbar.Percentage(), " ",
	progressbar.Bar(), " ", progressbar.ETA()]
pbar = progressbar.ProgressBar(maxval=len(trainPaths),
	widgets=widgets).start()
```

注意，`trainPaths`包含了我们所有的*噪音*图像，`cleanedPaths`包含相应的*清洗过的*图像。

**图 5** 显示了一个例子。在*顶部*是我们的输入训练图像，在*底部*是相应的图像清理版本。我们将从`trainPaths`和`cleanedPaths`中提取`5 x 5`区域——目标是使用有噪声的`5 x 5`区域来预测干净的版本。

现在让我们开始循环这些图像组合：

```py
# zip our training paths together, then open the output CSV file for
# writing
imagePaths = zip(trainPaths, cleanedPaths)
csv = open(config.FEATURES_PATH, "w")

# loop over the training images together
for (i, (trainPath, cleanedPath)) in enumerate(imagePaths):
	# load the noisy and corresponding gold-standard cleaned images
	# and convert them to grayscale
	trainImage = cv2.imread(trainPath)
	cleanImage = cv2.imread(cleanedPath)
	trainImage = cv2.cvtColor(trainImage, cv2.COLOR_BGR2GRAY)
	cleanImage = cv2.cvtColor(cleanImage, cv2.COLOR_BGR2GRAY)
```

在**第 21 行**，我们使用 Python 的`zip`函数将`trainPaths`和`cleanedPaths`组合在一起，然后打开输出`csv`文件，写入**第 22 行**。

**第 25 行**在`imagePaths`组合上开始循环。对于每个`trainPath`，我们也有相应的`cleanedPath`。

我们从磁盘中加载`trainImage`和`cleanImage`，并将它们转换成灰度（**第 28-31 行**）。

接下来，我们需要在每个方向用 2 像素的边框填充`trainImage`和`cleanImage`：

```py
	# apply 2x2 padding to both images, replicating the pixels along
	# the border/boundary
	trainImage = cv2.copyMakeBorder(trainImage, 2, 2, 2, 2,
		cv2.BORDER_REPLICATE)
	cleanImage = cv2.copyMakeBorder(cleanImage, 2, 2, 2, 2,
		cv2.BORDER_REPLICATE)

	# blur and threshold the noisy image
	trainImage = blur_and_threshold(trainImage)

	# scale the pixel intensities in the cleaned image from the range
	# [0, 255] to [0, 1] (the noisy image is already in the range
	# [0, 1])
	cleanImage = cleanImage.astype("float") / 255.0
```

为什么我们要为填充物费心呢？我们从输入图像的*从左到右*和*从上到下*滑动一个窗口，并使用窗口内的像素来预测位于`x = 2`、`y = 2`的输出*中心*像素，这与卷积运算没有什么不同（只有卷积我们的滤波器是固定和定义的）。

像卷积一样，您需要填充输入图像，以便输出图像的大小不会变小。如果你不熟悉这个概念，请参考我的关于 OpenCV 和 Python 卷积的指南。

填充完成后，我们对`trainImage`进行模糊和阈值处理，并手动将`cleanImage`缩放到范围`[0, 1]`。由于`blur_and_threshold`内的最小-最大缩放，`trainImage`已经*缩放到`[0, 1]`范围*。

对我们的图像进行预处理后，我们现在可以在图像上滑动一个`5 x 5`窗口：

```py
	# slide a 5x5 window across the images
	for y in range(0, trainImage.shape[0]):
		for x in range(0, trainImage.shape[1]):
			# extract the window ROIs for both the train image and
			# clean image, then grab the spatial dimensions of the
			# ROI
			trainROI = trainImage[y:y + 5, x:x + 5]
			cleanROI = cleanImage[y:y + 5, x:x + 5]
			(rH, rW) = trainROI.shape[:2]

			# if the ROI is not 5x5, throw it out
			if rW != 5 or rH != 5:
				continue
```

**第 49 行和第 50 行**从*左右*和*上下*滑动一个`5 x 5`窗口穿过`trainImage`和`cleanImage`。在每次滑动窗口停止时，我们提取训练图像和干净图像的`5 x 5`*ROI*（**第 54 行和第 55 行**）。

我们获取**第 56 行**上`trainROI`的宽度和高度，如果宽度或高度不是五个像素（由于我们在图像的边界上），我们丢弃 ROI（因为我们只关心`5 x 5`区域）。

接下来，我们构建特征向量，并将该行保存到 CSV 文件中：

```py
			# our features will be the flattened 5x5=25 raw pixels
			# from the noisy ROI while the target prediction will
			# be the center pixel in the 5x5 window
			features = trainROI.flatten()
			target = cleanROI[2, 2]

			# if we wrote *every* feature/target combination to disk
			# we would end up with millions of rows -- let's only
			# write rows to disk with probability N, thereby reducing
			# the total number of rows in the file
			if random.random() <= config.SAMPLE_PROB:
				# write the target and features to our CSV file
				features = [str(x) for x in features]
				row = [str(target)] + features
				row = ",".join(row)
				csv.write("{}\n".format(row))

	# update the progress bar
	pbar.update(i)

# close the CSV file
pbar.finish()
csv.close()
```

**第 65 行**从`trainROI`中取出`5 x 5`像素区域，将其展平成一个`5 x 5 = 25-d`列表——**这个列表作为我们的特征向量**。

**第 66 行**然后从`cleanROI`的中心提取*清洁/黄金标准*像素值。**这个像素值就是我们希望 RFR 预测的值**。

此时，我们可以将特征向量和目标值的组合写入磁盘；然而，如果我们将每个特性/目标组合的*写到 CSV 文件中，我们最终会得到一个几千兆字节大小的文件。

为了避免产生大量的 CSV 文件，我们需要在下一步中处理它。因此，我们改为只允许将`SAMPLE_PROB`（在本例中，2%）行写入磁盘（**第 72 行**）。进行这种采样可以减小生成的 CSV 文件的大小，并使其更易于管理。

**第 74 行**构建了`features`行，并在前面加上了`target`像素值。然后，我们将该行写入 CSV 文件。我们对所有`imagePaths`重复这个过程。

### 运行特征提取脚本

我们现在准备运行特征提取器。首先，打开一个终端，然后执行`build_features.py`脚本：

```py
$ python build_features.py
Creating Features: 100% |#########################| Time:  0:01:05
```

在我的 3 GHz 英特尔至强 W 处理器上，整个特征提取过程只花了一分多钟。

检查我的项目目录结构，您现在可以看到结果 CSV 文件的特性：

```py
$ ls -l *.csv
adrianrosebrock  staff  273968497 Oct 23 06:21 features.csv
```

如果您打开系统中的`features.csv`文件，您会看到每行包含 26 个条目。

行中的第一个条目是目标输出像素。我们将尝试根据该行剩余部分的内容预测输出像素值，这些内容是输入 ROI 像素的`5 x 5 = 25`。

下一节将介绍如何训练一个 RFR 模型来做到这一点。

### 实施我们的去噪训练脚本

现在我们的`features.csv`文件已经生成，我们可以继续学习训练脚本了。这个脚本负责加载`features.csv`文件，训练一个 RFR 接受一个*有噪*图像的`5 x 5`区域，然后预测*清理后的*中心像素值。

让我们开始检查代码：

```py
# import the necessary packages
from config import denoise_config as config
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import train_test_split
import numpy as np
import pickle
```

**第 2-7 行**处理我们需要的 Python 包，包括：

- `config`：我们的项目配置保存了我们的输出文件路径和训练变量
- `RandomForestRegressor`：我们将用来预测像素值的回归模型的 scikit-learn 实现
- 我们的误差/损失函数——这个值越低，我们在图像去噪方面做得越好
- `train_test_split`：用于从我们的`features.csv`文件创建培训/测试分割
- `pickle`：用于将我们训练过的 RFR 序列化到磁盘

让我们继续从磁盘加载我们的 CSV 文件：

```py
# initialize lists to hold our features and target predicted values
print("[INFO] loading dataset...")
features = []
targets = []

# loop over the rows in our features CSV file
for row in open(config.FEATURES_PATH):
	# parse the row and extract (1) the target pixel value to predict
	# along with (2) the 5x5=25 pixels which will serve as our feature
	# vector
	row = row.strip().split(",")
	row = [float(x) for x in row]
	target = row[0]
	pixels = row[1:]

	# update our features and targets lists, respectively
	features.append(pixels)
	targets.append(target)
```

**第 11 行和第 12 行**初始化`features`（`5 x 5`像素区域）和目标（我们要预测的目标输出像素值）。

我们在**第 15 行**开始循环 CSV 文件的所有行。对于每个`row`，我们提取`target`和`pixel`值（**第 19-22 行**），然后分别更新`features`和`targets`列表。

将 CSV 文件加载到内存中后，我们可以构建训练和测试分割：

```py
# convert the features and targets to NumPy arrays
features = np.array(features, dtype="float")
target = np.array(targets, dtype="float")

# construct our training and testing split, using 75% of the data for
# training and the remaining 25% for testing
(trainX, testX, trainY, testY) = train_test_split(features, target,
	test_size=0.25, random_state=42)
```

这里，我们使用 75%的数据进行训练，剩下的 25%用于测试。这种类型的分割在机器学习领域是相当标准的。

最后，我们可以训练我们的 RFR：
