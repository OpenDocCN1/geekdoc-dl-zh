
# StridedNet 架构实现与训练脚本

## 构建 CNN 架构

我们的第一个 `Conv2D` 层将学习总共 16 个滤波器，每个滤波器大小为 7x7。我们应用 2x2 的步长来减少卷的空间维度：

```py
# our first CONV layer will learn a total of 16 filters, each
# Of which are 7x7 -- we'll then apply 2x2 strides to reduce
# the spatial dimensions of the volume
model.add(Conv2D(16, (7, 7), strides=(2, 2), padding="valid",
    kernel_initializer=init, kernel_regularizer=reg,
    input_shape=inputShape))
```

接下来，我们堆叠两个 `Conv2D` 层，每层学习总共 32 个 3x3 滤波器：

```py
# here we stack two CONV layers on top of each other where
# each layerswill learn a total of 32 (3x3) filters
model.add(Conv2D(32, (3, 3), padding="same",
    kernel_initializer=init, kernel_regularizer=reg))
model.add(Activation("relu"))
model.add(BatchNormalization(axis=chanDim))
model.add(Conv2D(32, (3, 3), strides=(2, 2), padding="same",
    kernel_initializer=init, kernel_regularizer=reg))
model.add(Activation("relu"))
model.add(BatchNormalization(axis=chanDim))
model.add(Dropout(0.25))
```

每个 `Conv2D` 与 `model.add` 堆叠在网络上。

注意，对于第一个 `Conv2D` 层，我们已经明确指定了我们的 `inputShape`，这样 CNN 架构就有了开始和构建的地方。然后，从这里开始，每次调用 `model.add` 时，前一层就作为下一层的输入。

考虑到前面讨论过的 `Conv2D` 的参数，你会注意到我们正在使用步长卷积来减少空间维度，而不是合并操作。

应用 ReLU 激活（参见**图 8**）以及批量标准化和丢弃。

我几乎总是推荐批处理规范化，因为它有助于稳定训练并使超参数的调整更容易。也就是说，它可以让你的训练时间增加两倍或三倍。明智地使用它。

辍学的目的是帮助你的网络一般化，而不是过度拟合。来自当前层的神经元，以概率 *p*，将随机断开与下一层神经元的连接，因此网络必须依赖现有的连接。我强烈建议利用辍学。

让我们看看 StridedNet 的更多层：

```py
# stack two more CONV layers, keeping the size of each filter
# as 3x3 but increasing to 64 total learned filters
model.add(Conv2D(64, (3, 3), padding="same",
    kernel_initializer=init, kernel_regularizer=reg))
model.add(Activation("relu"))
model.add(BatchNormalization(axis=chanDim))
model.add(Conv2D(64, (3, 3), strides=(2, 2), padding="same",
    kernel_initializer=init, kernel_regularizer=reg))
model.add(Activation("relu"))
model.add(BatchNormalization(axis=chanDim))
model.add(Dropout(0.25))

# increase the number of filters again, this time to 128
model.add(Conv2D(128, (3, 3), padding="same",
    kernel_initializer=init, kernel_regularizer=reg))
model.add(Activation("relu"))
model.add(BatchNormalization(axis=chanDim))
model.add(Conv2D(128, (3, 3), strides=(2, 2), padding="same",
    kernel_initializer=init, kernel_regularizer=reg))
model.add(Activation("relu"))
model.add(BatchNormalization(axis=chanDim))
model.add(Dropout(0.25))
```

网络越深入，我们学到的过滤器就越多。

在大多数网络的末端，我们会添加一个全连接层：

```py
# fully-connected layer
model.add(Flatten())
model.add(Dense(512, kernel_initializer=init))
model.add(Activation("relu"))
model.add(BatchNormalization())
model.add(Dropout(0.5))

# softmax classifier
model.add(Dense(classes))
model.add(Activation("softmax"))

# return the constructed network architecture
return model
```

具有 `512` 节点的单个全连接层被附加到 CNN。

最后，一个 `"softmax"` 分类器被添加到网络中——这一层的输出是预测值本身。

那是一个包裹。

正如您所看到的，一旦您知道了参数的含义，Keras 的语法就非常简单了（`Conv2D` 可能有相当多的参数）。

让我们来学习如何用一些数据写一个脚本来训练 StridedNet！

## 实施培训脚本

现在我们已经实现了我们的 CNN 架构，让我们创建用于训练网络的驱动程序脚本。

打开 `train.py` 文件并插入以下代码：

```py
# set the matplotlib backend so figures can be saved in the background
import matplotlib
matplotlib.use("Agg")

# import the necessary packages
from pyimagesearch.stridednet import StridedNet
from sklearn.preprocessing import LabelBinarizer
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.regularizers import l2
from imutils import paths
import matplotlib.pyplot as plt
import numpy as np
import argparse
import cv2
import os
```

我们在**线 2-18** 导入我们的模块和包。注意，我们没有在任何地方导入 `Conv2D`。我们的 CNN 实现包含在 `stridednet.py` 中，我们的 `StridedNet` 导入处理它（**行 6**）。

我们的 `matplotlib` 后端设置在**行 3**——这是必要的，这样我们可以将我们的绘图保存为图像文件，而不是在 GUI 中查看。

我们从第 7-9 行的**上的 `sklearn` 导入功能**：

- `LabelBinarizer`：对我们的类标签进行"一次性"编码。
- `train_test_split`：用于分割我们的数据，这样我们就有了训练集和评估集。
- `classification_report`：我们将用它来打印评估的统计数据。

从 `keras` 开始，我们将使用：

- `ImageDataGenerator`：用于数据扩充。关于 Keras 数据生成器的更多信息，请参见上周的博客文章。
- `Adam`：SGD 的替代优化器。
- `l2`：我们将使用的正则化子。向上滚动阅读正则项。应用正则化可以减少过度拟合，有助于泛化。

我的 [imutils](https://github.com/jrosebr1/imutils) `paths` 模块将用于获取数据集中图像的路径。

我们将使用 `argparse` 在运行时处理命令行参数，OpenCV（`cv2`）将用于从数据集中加载和预处理图像。

现在让我们继续[解析命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

```py
# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-d", "--dataset", required=True,
    help="path to input dataset")
ap.add_argument("-e", "--epochs", type=int, default=50,
    help="# of epochs to train our network for")
ap.add_argument("-p", "--plot", type=str, default="plot.png",
    help="path to output loss/accuracy plot")
args = vars(ap.parse_args())
```

我们的脚本可以接受三个命令行参数：

- `--dataset`：输入数据集的路径。
- `--epochs`：训练的历元数。到 `default`，我们将为 `50` 时代而训练。
- `--plot`：我们的损失/精度图将被输出到磁盘。此参数包含文件路径。默认就是简单的 `"plot.png"`。

让我们准备加载数据集：

```py
# initialize the set of labels from the CALTECH-101 dataset we are
# going to train our network on
LABELS = set(["Faces", "Leopards", "Motorbikes", "airplanes"])

# grab the list of images in our dataset directory, then initialize
# the list of data (i.e., images) and class images
print("[INFO] loading images...")
imagePaths = list(paths.list_images(args["dataset"]))
data = []
labels = []
```

在实际加载数据集之前，我们将继续初始化：

- 我们将用于培训的标签。
- `imagePaths`：数据集目录的图像路径列表。我们将很快根据从文件路径中解析的类标签过滤这些文件。
- `data`：一个保存我们的图像的列表，我们的网络将被训练。
- `labels`：一个列表，用于保存与数据相对应的类标签。

让我们填充我们的 `data` 和 `labels` 列表：

```py
# loop over the image paths
for imagePath in imagePaths:
    # extract the class label from the filename
    label = imagePath.split(os.path.sep)[-2]

    # if the label of the current image is not part of of the labels
    # are interested in, then ignore the image
    if label not in LABELS:
        continue

    # load the image and resize it to be a fixed 96x96 pixels,
    # ignoring aspect ratio
    image = cv2.imread(imagePath)
    image = cv2.resize(image, (96, 96))

    # update the data and labels lists, respectively
    data.append(image)
    labels.append(label)
```

从第 42 行的**开始，我们将循环所有的 `imagePaths`。在循环中，我们**：

- 从路径中提取 `label`（**行 44**）。
- 仅过滤 `LABELS` 集合中的类（**第 48 行和第 49 行**）。这两行使我们跳过任何分别属于面孔、豹子、摩托车或飞机类的 `label` *而不是*，如**行 32** 所定义。
- 加载和 `resize` 我们的 `image`（**53 线和 54 线**）。
- 最后，将 `image` 和 `label` 添加到它们各自的列表中（**行 57 和 58**）。

下一个模块中有四个动作：

```py
# convert the data into a NumPy array, then preprocess it by scaling
# all pixel intensities to the range [0, 1]
data = np.array(data, dtype="float") / 255.0

# perform one-hot encoding on the labels
lb = LabelBinarizer()
labels = lb.fit_transform(labels)

# partition the data into training and testing splits using 75% of
# the data for training and the remaining 25% for testing
(trainX, testX, trainY, testY) = train_test_split(data, labels,
    test_size=0.25, stratify=labels, random_state=42)

# construct the training image generator for data augmentation
aug = ImageDataGenerator(rotation_range=20, zoom_range=0.15,
    width_shift_range=0.2, height_shift_range=0.2, shear_range=0.15,
    horizontal_flip=True, fill_mode="nearest")
```

这些行动包括：

- 将 `data` 转换成一个 NumPy 数组，每个 `image` 缩放到范围 *[0, 1]*（**第 62 行**）。
- 用我们的 `LabelBinarizer`（**第 65 行和第 66 行**）将我们的 `labels` 二进制化为"一热编码"。这意味着我们的 `labels` 现在用数字表示，而"一个热点"的例子可能是：
  - `[0, 0, 0, 1]` 为"飞机"
  - `[0, 1, 0, 0]` 为"豹子"
  - 等等。
- 将我们的 `data` 分成培训和测试（**第 70 行和第 71 行**）。
- 初始化我们的 `ImageDataGenerator` 进行数据扩充（**第 74-76 行**）。你可以[在这里](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/)了解更多。

现在我们准备编写代码来实际训练我们的模型。
