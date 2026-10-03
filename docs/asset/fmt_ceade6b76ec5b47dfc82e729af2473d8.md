
我们将创建一个`pyimagesearch`模块来组织我们的代码。在`pyimagesearch`模块中，我们将创建`localbinarypatterns.py`，顾名思义，这里将存储我们的本地二进制模式实现。

说到本地二进制模式，现在让我们继续创建描述符类：

```py
# import the necessary packages
from skimage import feature
import numpy as np

class LocalBinaryPatterns:
	def __init__(self, numPoints, radius):
		# store the number of points and radius
		self.numPoints = numPoints
		self.radius = radius

	def describe(self, image, eps=1e-7):
		# compute the Local Binary Pattern representation
		# of the image, and then use the LBP representation
		# to build the histogram of patterns
		lbp = feature.local_binary_pattern(image, self.numPoints,
			self.radius, method="uniform")
		(hist, _) = np.histogram(lbp.ravel(),
			bins=np.arange(0, self.numPoints + 3),
			range=(0, self.numPoints + 2))

		# normalize the histogram
		hist = hist.astype("float")
		hist /= (hist.sum() + eps)

		# return the histogram of Local Binary Patterns
		return hist
```

我们从导入 [scikit-image](http://scikit-image.org/) 的`feature`子模块开始，它包含本地二进制模式描述符的实现。

**第 5 行**为我们的`LocalBinaryPatterns`类定义了构造函数。正如上一节提到的，我们知道 LBPs 需要两个参数：围绕中心像素的图案的*半径*，以及沿着外半径的*点数*。我们将把这两个值存储在第 8 行和第 9 行上。

从那里，我们在第 11 行定义我们的`describe`方法，它接受一个必需的参数——我们想要从中提取 LBP 的图像。

使用我们提供的半径和点数，在第 15 行和第 16 行处理实际的 LBP 计算。`uniform`方法表明我们正在计算 LBPs 的旋转和灰度不变形式。

然而，由`local_binary_patterns`函数返回的`lbp`变量不能直接用作特征向量。相反，`lbp`是一个 2D 数组，其宽度和高度与我们的输入图像相同——`lbp`中的每个值的范围从 *[0，numPoints + 2]*，每个可能的 *numPoints + 1* 可能的旋转不变原型的值（有关更多信息，请参见本文顶部对*均匀模式*的讨论）以及所有*不*均匀模式的额外维度，总共产生 *numPoints + 2* 个维度。

因此，为了构建实际的特征向量，我们需要调用`np.histogram`，它计算每个 LBP 原型出现的次数。返回的直方图是 *numPoints + 2* 维的，每个原型的整数计数。然后，我们获取这个直方图并对其进行归一化，使其总和为 *1*，然后将其返回给调用函数。

既然已经定义了我们的`LocalBinaryPatterns`描述符，让我们看看如何用它来识别纹理和图案。创建一个名为`recognize.py`的新文件，让我们开始编码：

```py
# import the necessary packages
from pyimagesearch.localbinarypatterns import LocalBinaryPatterns
from sklearn.svm import LinearSVC
from imutils import paths
import argparse
import cv2
import os

# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-t", "--training", required=True,
	help="path to the training images")
ap.add_argument("-e", "--testing", required=True, 
	help="path to the tesitng images")
args = vars(ap.parse_args())

# initialize the local binary patterns descriptor along with
# the data and label lists
desc = LocalBinaryPatterns(24, 8)
data = []
labels = []
```

我们从第 2-7 行开始，导入必要的命令行参数。注意我们是如何从上面定义的`pyimagesearch`子模块导入`LocalBinaryPatterns`描述符的。

从那里，第 10-15 行处理解析我们的命令行参数。这里我们只需要两个开关：到`--training`数据的路径和到`--testing`数据的路径。

在本例中，我们将纹理分为两组：每组 4 个图像的训练组（每组 4 个图像 = 总共 16 个图像），以及每组 1 个图像的测试组（每组 4 个图像 x 每组 1 个图像 = 4 个图像）。16 幅图像的训练集将用于“训练”我们的分类器，然后我们将在 4 幅图像的测试集上评估性能。

在第 19 行上，我们使用 *numPoints=24* 和 *radius=8* 初始化我们的`LocalBinaryPattern`描述符。

为了存储 LBP 特征向量和与每个纹理类相关联的标签名称，我们将初始化两个列表：`data`存储特征向量，`labels`存储每个纹理的名称（第 20 行和第 21 行）。

现在是时候从我们的训练图像集中提取 LBP 特征了：

```py
# loop over the training images
for imagePath in paths.list_images(args["training"]):
	# load the image, convert it to grayscale, and describe it
	image = cv2.imread(imagePath)
	gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
	hist = desc.describe(gray)

	# extract the label from the image path, then update the
	# label and data lists
	labels.append(imagePath.split(os.path.sep)[-2])
	data.append(hist)

# train a Linear SVM on the data
model = LinearSVC(C=100.0, random_state=42)
model.fit(data, labels)
```

我们开始在第 24 行循环播放我们的训练图像。对于这些图像中的每一个，我们从磁盘加载它们，将它们转换成灰度，并提取局部二进制模式特征。然后从图像路径中提取标签（即纹理名称），并分别更新我们的`labels`和`data`列表。

一旦我们提取了我们的特征和标签，我们就可以在第 36 行和第 37 行上训练我们的[线性支持向量机](https://en.wikipedia.org/wiki/Support_vector_machine#Linear_SVM)来学习各种纹理类别之间的差异。

一旦我们的线性 SVM 被训练，我们可以用它来分类后续的纹理图像：

```py
# loop over the testing images
for imagePath in paths.list_images(args["testing"]):
	# load the image, convert it to grayscale, describe it,
	# and classify it
	image = cv2.imread(imagePath)
	gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
	hist = desc.describe(gray)
	prediction = model.predict(hist.reshape(1, -1))

	# display the image and the prediction
	cv2.putText(image, prediction[0], (10, 30), cv2.FONT_HERSHEY_SIMPLEX,
		1.0, (0, 0, 255), 3)
	cv2.imshow("Image", image)
	cv2.waitKey(0)
```

正如我们在第 24 行的*训练图像*上循环以收集数据来训练我们的分类器一样，我们现在在第 40 行的*测试图像*上循环以测试我们的分类器的性能和准确性。

同样，我们需要做的只是从磁盘加载我们的图像，将其转换为灰度，从灰度图像中提取局部二进制模式，然后将特征传递到我们的线性 SVM 进行分类（第 43-46 行）。

我想提醒您注意第 46 行上的`hist.reshape(1, -1)`。这将我们的直方图从 1D 阵列重塑为 2D 阵列，从而允许多个特征向量的潜力来运行预测。

第 49-52 行显示了我们屏幕的输出分类。

## 结果

让我们通过执行以下命令来尝试我们的纹理分类系统：

```py
$ python recognize.py --training images/training --testing images/testing
```

这是我们分类的第一张输出图像：

[![Figure 11: Our Linear SVM + Local Binary Pattern combination is able to correctly classify the area rug pattern.](img/ec3f9b60fe5dbec135b45c41ebf5cba6.png)](https://pyimagesearch.com/wp-content/uploads/2015/12/lbp_area_rug_result.jpg)

**Figure 11:** Our Linear SVM + Local Binary Pattern combination is able to correctly classify the area rug pattern.

果然，图像被正确分类为“区域地毯”。

让我们试试另一个：

[![Figure 12: We are also able to recognize the carpet pattern.](img/2fcbfb26b306bab7d5b40c86bf2a31fe.png)](https://pyimagesearch.com/wp-content/uploads/2015/12/lbp_carpet_result.jpg)

**Figure 12:** We are also able to recognize the carpet pattern.

我们的分类器再次正确地识别了图像的纹理/图案。

以下是正确标记键盘模式的示例：

[![Figure 13: Classifying the keyboard pattern is also easy for our method.](img/fbc06c9a0bd047aa69fa2f1d1cb5b30b.png)](https://pyimagesearch.com/wp-content/uploads/2015/12/lbp_keyboard_result.jpg)

**Figure 13:** Classifying the keyboard pattern is also easy for our method.

最后，我们还能够识别包装纸的纹理和图案：

[![Figure 14: Using Local Binary Patterns to classify the texture of an image.](img/3f7944bdc423ac66439ea07e7c23f75a.png)](https://pyimagesearch.com/wp-content/uploads/2015/12/lbp_wrapping_paper_result.jpg)

**Figure 14:** Using Local Binary Patterns to classify the texture of an image.

虽然这个例子很小很简单，但它仍然能够证明，通过使用局部二进制模式特征和一点机器学习，我们能够正确地对图像的纹理和模式进行分类。

## 摘要

在这篇博文中，我们学习了如何从图像中提取局部二进制模式，并使用它们（以及一点机器学习）来执行 ***纹理和模式识别***。

如果你喜欢这篇博文，一定要看一看 ***[PyImageSearch 大师课程](https://pyimagesearch.com/pyimagesearch-gurus/)*** 这一课的大部分内容都是从那里得来的。

在课程中，你会发现超过 **166 节课** 涵盖 **1291** 页的计算机视觉主题，例如：

*   人脸识别。
*   深度学习。
*   自动车牌识别。
*   训练您自己的自定义对象检测器。
*   构建图像搜索引擎。
*   …还有更多！

**如果您对此感兴趣，*[请务必看一看，并考虑报名参加下一次公开招生！](https://pyimagesearch.com/pyimagesearch-gurus/)***

下周见！
