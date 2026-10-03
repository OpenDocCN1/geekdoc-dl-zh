

# 树莓 Pi 人脸识别

> 原文：<https://pyimagesearch.com/2018/06/25/raspberry-pi-face-recognition/>

在上周的博文中，你学习了如何用 Python、OpenCV 和深度学习执行 [*人脸识别*](https://pyimagesearch.com/2018/06/18/face-recognition-with-opencv-python-and-deep-learning/)。

但正如我在帖子中暗示的那样，为了在 **Raspberry Pi** 上执行人脸识别，你首先需要考虑一些优化——否则，人脸识别管道将彻底失败。

也就是说，在 Raspberry Pi 上执行人脸识别时，您应该考虑：

*   你在哪个机器上 ***为你的训练集计算你的人脸识别嵌入***（例如，在 Raspberry Pi 上，在笔记本电脑/台式机上，在带有 GPU 的机器上）
*   你用于 ***人脸检测的方法***（哈尔喀斯，HOG + 线性 SVM，或 CNN）
*   你如何从你的相机传感器 ***轮询帧***（线程与非线程）

当在 Raspberry Pi 上执行准确的人脸识别时，所有这些考虑因素和相关假设都是至关重要的，我将在这里指导您完成这些工作。

**要了解更多关于使用 Raspberry Pi 进行人脸识别的信息，*请跟随。***

## 树莓 Pi 人脸识别

**这篇文章假设你已经通读了上周关于 OpenCV 人脸识别的文章——如果你还没有阅读，请回到文章中阅读，然后再继续。**

在今天博客文章的第一部分，我们将讨论在训练图像集上计算面部嵌入时应该考虑的因素。

在那里，我们将回顾可用于在 Raspberry Pi 上执行人脸识别的源代码，包括许多不同的优化。

最后，我将提供一个使用我的 Raspberry Pi 在视频流中识别人脸（包括我自己）的演示。

### 为面部识别配置您的 Raspberry Pi

让我们为今天的博文配置我们的 Raspberry Pi。

首先，如果你还没有安装 OpenCV 的话，安装它。你可以按照我在这个 **[OpenCV 安装教程](https://pyimagesearch.com/opencv-tutorials-resources-guides/)** 页面上链接的说明来获取最新的说明。

接下来，让我们将 Davis King 的 [dlib toolkit](http://dlib.net/) 软件安装到您安装 OpenCV 的同一个 Python 虚拟环境中（假设您正在使用一个虚拟环境）：

```py
$ workon <your env name> # optional
$ pip install dlib
```

如果你想知道戴维斯·金是谁，看看我 2017 年对戴维斯的采访！

从那里，只需使用 pip 安装 Adam Geitgey 的[面部识别模块](https://github.com/ageitgey/face_recognition)：

```py
$ workon <your env name> # optional
$ pip install face_recognition
```

别忘了安装我的便利功能包：

```py
$ workon <your env name> # optional
$ pip install imutils
```

### PyImageConf 2018，一场 PyImageSearch 大会

[![](img/1277c0c2be9fdbcc8f4733f780f07996.png)](https://pyimagesearch.com/wp-content/uploads/2018/03/dsvm_pyimageconf.jpg)

您愿意在加州旧金山举行的 PyImageSearch 大会上接受我、Davis King、Adam Geitgey 和其他人的现场培训吗？

无论是 **戴维斯·金**（[dlib](http://dlib.net/) 的创造者）还是 **亚当·盖特基**（*[机器学习都很有趣！](https://medium.com/@ageitgey/machine-learning-is-fun-80ea3ec3c471)* 系列）将在 **PyImageConf 2018** 授课，你不想错过！你还可以向其他 ***杰出的计算机视觉*** ***深度学习行业演讲人***，包括我！

你会遇到业内的其他人，你可以向他们学习并与之合作。您甚至可以在晚间活动中与与会者交流。

只剩下少数几张票了，一旦我总共卖出 200 张，我就没有地方给你了。**不要拖延！**

[I want to attend *PyImageConf* 2018!](https://www.pyimageconf.com)

### 项目结构

如果你今天想在你的树莓派上执行面部识别，请前往这篇博客文章的 ***【下载】*** 部分并获取代码。从那里，将 zip 文件复制到您的 Raspberry Pi（我使用 SCP）中，让我们开始吧。

在您的 Pi 上，您应该解压缩归档文件，更改工作目录，并查看项目结构，就像我下面所做的那样：

```py
$ unzip pi-face-recognition.zip
...
$ cd pi-face-recognition
$ tree
.
├── dataset
│   ├── adrian
│   │   ├── 00000.png
│   │   ├── 00001.png
│   │   ├── 00002.png
│   │   ├── 00003.png
│   │   ├── 00004.png
│   │   └── 00005.png
│   └── ian_malcolm
│       ├── 00000000.jpg
│       ├── 00000001.jpg
│       ├── 00000003.jpg
│       ├── 00000005.jpg
│       ├── 00000007.jpg
│       ├── 00000008.jpg
│       └── 00000009.jpg
├── encode_faces.py
├── encodings.pickle
├── haarcascade_frontalface_default.xml
└── pi_face_recognition.py

3 directories, 17 files
```

我们的项目有一个包含两个子目录的目录：

*   `dataset/`：这个目录应该包含你希望你的面部识别系统识别的每个人的子目录。
    *   `adrian/`：这个子目录包含了我的照片。你想把它换成你自己的照片？
    *   `ian_malcolm/`：侏罗纪公园的*角色*、[伊恩·马尔科姆](http://jurassicpark.wikia.com/wiki/Ian_Malcolm)的照片都在这个文件夹里，但是你很可能会用你想认识的其他人的目录来替换这个目录。

从那里开始，我们在`pi-face-recognition/`中有四个文件：

*   `encode_faces.py`：这个文件将在我们的数据集中找到人脸，并将它们编码成 128 维向量。
*   `encodings.pickle`：我们的人脸编码（128 维向量，每个人脸一个）存储在这个 pickle 文件中。
*   `haarcascade_frontalface_default.xml`：为了检测和定位帧中的人脸，我们依靠 OpenCV 预先训练的 Haar 级联文件。
*   `pi_face_recognition.py`：这是我们的主要执行脚本。我们将在这篇文章的后面回顾它，这样你就能理解代码和在引擎盖下发生了什么。从那里开始，你可以随意地为你自己的项目进行修改。

现在我们已经熟悉了项目文件和目录，让我们讨论为您的 Raspberry Pi 构建人脸识别系统的第一步。

### 第一步：收集你的面部数据集

[![](img/959f98eef1e6bc7a7089a702459a625e.png)](https://pyimagesearch.com/wp-content/uploads/2018/06/pi_face_recognition_dataset.jpg)

**Figure 1:** A face recognition dataset is necessary for building a face encodings file to use with our Python + OpenCV + Raspberry Pi face recognition method.

在应用人脸识别之前，我们首先需要收集我们想要识别的示例图像的数据集。

我们可以通过多种方式收集此类图像，包括：

1.  通过使用相机 + 面部检测来收集样本面部，从而执行面部注册
2.  使用各种 API（例如、谷歌、脸书、推特等）来自动下载示例面孔
3.  手动收集图像

这篇文章假设你已经收集了一个人脸数据集，但如果你还没有，或者正在收集人脸数据集，请确保阅读我的博客文章 **[*如何创建自定义人脸识别数据集*](https://pyimagesearch.com/2018/06/11/how-to-build-a-custom-face-recognition-dataset/)** 来帮助你开始。

为了这篇博文，我收集了两个人的照片：

*   本人（共 5 人）
*   [伊恩·马尔科姆博士](http://jurassicpark.wikia.com/wiki/Ian_Malcolm)来自电影 [*侏罗纪公园*](https://en.wikipedia.org/wiki/Jurassic_Park)（共 6 部）

仅使用这少量的图像，我将演示如何创建一个能够部署到 Raspberry Pi 的准确的人脸识别应用程序。

### 第二步：计算你的人脸识别嵌入

[![](img/fbe7b7d4690e350d27ba15bc1d5263fb.png)](https://pyimagesearch.com/wp-content/uploads/2018/06/pi_face_recognition_flowchart.png)

**Figure 2:** Beginning with capturing input frames from our Raspberry Pi, our workflow consists of detecting faces, computing embeddings, and comparing the vector to the database via a voting method. OpenCV, dlib, and `face_recognition` are required for this face recognition method.

我们将使用深度神经网络来计算 128-d 向量（即，128 个浮点值的列表），该向量将量化数据集中的每个面部。我们已经在上周的博客文章中回顾了（1）我们的深度神经网络如何执行面部识别以及（2）相关的源代码，但是为了完整起见，我们也将在这里回顾代码。

让我们从 ***【下载】*** 中打开`encode_faces.py`与这篇博文相关的评论：

```py
# import the necessary packages
from imutils import paths
import face_recognition
import argparse
import pickle
import cv2
import os

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--dataset", required=True,
	help="path to input directory of faces + images")
ap.add_argument("-e", "--encodings", required=True,
	help="path to serialized db of facial encodings")
ap.add_argument("-d", "--detection-method", type=str, default="cnn",
	help="face detection model to use: either `hog` or `cnn`")
args = vars(ap.parse_args())
```

首先，我们需要导入所需的包。值得注意的是，这个脚本需要安装`imutils`、`face_recognition`和 OpenCV。向上滚动到*“为面部识别配置您的 Raspberry Pi”*部分，安装必要的软件。

从那里，我们用`argparse`处理我们的[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

*   `--dataset`：我们数据集的路径（我们使用上周博文中的[方法 2 创建了一个数据集](https://pyimagesearch.com/2018/06/11/how-to-build-a-custom-face-recognition-dataset/)）。
*   `--encodings`：我们的面部编码被写到这个参数指向的文件中。
*   `--detection-method`：在我们能够*编码图像中的*张脸之前，我们首先需要*检测*张脸。我们的两种人脸检测方法包括`hog`或`cnn`。这两个标志是唯一适用于`--detection-method`的标志。

***注：*** *树莓派是**不具备运行 CNN 检测方法的能力。**如果你想运行 CNN 检测方法，你应该使用一个有能力的计算，如果你正在处理一个大数据集，最好是一个带有 GPU 的计算。否则，使用`hog`人脸检测方法。*

现在我们已经定义了参数，让我们获取数据集中图像文件的路径（并执行两次初始化）：

```py
# grab the paths to the input images in our dataset
print("[INFO] quantifying faces...")
imagePaths = list(paths.list_images(args["dataset"]))

# initialize the list of known encodings and known names
knownEncodings = []
knownNames = []
```

从这里开始，我们将继续遍历数据集中的每个面：

```py
# loop over the image paths
for (i, imagePath) in enumerate(imagePaths):
	# extract the person name from the image path
	print("[INFO] processing image {}/{}".format(i + 1,
		len(imagePaths)))
	name = imagePath.split(os.path.sep)[-2]

	# load the input image and convert it from BGR (OpenCV ordering)
	# to dlib ordering (RGB)
	image = cv2.imread(imagePath)
	rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

	# detect the (x, y)-coordinates of the bounding boxes
	# corresponding to each face in the input image
	boxes = face_recognition.face_locations(rgb,
		model=args["detection_method"])

	# compute the facial embedding for the face
	encodings = face_recognition.face_encodings(rgb, boxes)

	# loop over the encodings
	for encoding in encodings:
		# add each encoding + name to our set of known names and
		# encodings
		knownEncodings.append(encoding)
		knownNames.append(name)
```

在循环内部，我们：

*   从路径中提取人物的`name`（**行 32**）。
*   加载并转换`image`到`rgb`（**第 36 和 37 行**）。
*   定位图像中的人脸（**第 41 行和第 42 行**）。
*   计算面部嵌入，并将它们添加到`knownEncodings`中，同时将它们的`name`添加到`knownNames`（**第 45-52 行**）中相应的列表元素中。

让我们将面部编码导出到磁盘，以便在面部识别脚本中使用：

```py
# dump the facial encodings + names to disk
print("[INFO] serializing encodings...")
data = {"encodings": knownEncodings, "names": knownNames}
f = open(args["encodings"], "wb")
f.write(pickle.dumps(data))
f.close()
```

**第 56 行**用两个键`"encodings"`和`"names"`构造一个字典。与键相关联的值包含编码和名称本身。

然后在**第 57-59 行**上将`data`字典写入磁盘。

要创建我们的面部嵌入，打开一个终端并执行以下命令：

