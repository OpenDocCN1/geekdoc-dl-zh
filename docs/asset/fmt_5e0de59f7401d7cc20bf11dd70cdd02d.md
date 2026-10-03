
```py
$ python train_simple_nn.py --dataset animals --model output/simple_nn.model \
	--label-bin output/simple_nn_lb.pickle --plot output/simple_nn_plot.png
Using TensorFlow backend.
[INFO] loading images...
[INFO] training network...
Train on 2250 samples, validate on 750 samples
Epoch 1/80
2250/2250 [==============================] - 1s 311us/sample - loss: 1.1041 - accuracy: 0.3516 - val_loss: 1.1578 - val_accuracy: 0.3707
Epoch 2/80
2250/2250 [==============================] - 0s 183us/sample - loss: 1.0877 - accuracy: 0.3738 - val_loss: 1.0766 - val_accuracy: 0.3813
Epoch 3/80
2250/2250 [==============================] - 0s 181us/sample - loss: 1.0707 - accuracy: 0.4240 - val_loss: 1.0693 - val_accuracy: 0.3533
...
Epoch 78/80
2250/2250 [==============================] - 0s 184us/sample - loss: 0.7688 - accuracy: 0.6160 - val_loss: 0.8696 - val_accuracy: 0.5880
Epoch 79/80
2250/2250 [==============================] - 0s 181us/sample - loss: 0.7675 - accuracy: 0.6200 - val_loss: 1.0294 - val_accuracy: 0.5107
Epoch 80/80
2250/2250 [==============================] - 0s 181us/sample - loss: 0.7687 - accuracy: 0.6164 - val_loss: 0.8361 - val_accuracy: 0.6120
[INFO] evaluating network...
              precision    recall  f1-score   support

        cats       0.57      0.59      0.58       236
        dogs       0.55      0.31      0.39       236
       panda       0.66      0.89      0.76       278

    accuracy                           0.61       750
   macro avg       0.59      0.60      0.58       750
weighted avg       0.60      0.61      0.59       750

[INFO] serializing network and label binarizer...
```

这个网络很小，当与一个小数据集结合时，在我的 CPU 上每个时期只需要 2 秒钟。

这里你可以看到我们的网络获得了 60%的准确率。

由于我们有 1/3 的机会随机选择给定图像的正确标签，我们知道我们的网络实际上已经学习了可以用来区分这三类图像的模式。

我们还保存了我们的一个情节:

*   培训损失
*   验证损失
*   训练准确性
*   验证准确性

…确保我们能够轻松发现结果中的过度拟合或欠拟合。

[![](img/992568cb2fcd1d2196af531463940e6a.png)](https://pyimagesearch.com/wp-content/uploads/2018/09/simple_nn_plot.png)

**Figure 10:** Our simple neural network training script (created with Keras) generates an accuracy/loss plot to help us spot under/overfitting.

查看我们的图，我们看到少量的过度拟合开始出现在大约 45 个时期之后，此时我们的训练和验证损失开始发散，并出现明显的缺口。

最后，我们可以将模型保存到磁盘上，这样我们就可以在以后重用它，而不必重新训练它:

```py
# save the model and label binarizer to disk
print("[INFO] serializing network and label binarizer...")
model.save(args["model"], save_format="h5")
f = open(args["label_bin"], "wb")
f.write(pickle.dumps(lb))
f.close()
```

### 8.使用 Keras 模型对新数据进行预测

在这一点上，我们的模型已经被训练好了——但是如果我们想在我们的网络已经被训练好的之后*对图像进行预测呢？*

那我们该怎么办？

我们如何从磁盘加载模型？

如何加载一幅图像，然后进行预处理进行分类？

在`predict.py`脚本中，我将向您展示如何操作，因此打开它并插入以下代码:

```py
# import the necessary packages
from tensorflow.keras.models import load_model
import argparse
import pickle
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
	help="path to input image we are going to classify")
ap.add_argument("-m", "--model", required=True,
	help="path to trained Keras model")
ap.add_argument("-l", "--label-bin", required=True,
	help="path to label binarizer")
ap.add_argument("-w", "--width", type=int, default=28,
	help="target spatial dimension width")
ap.add_argument("-e", "--height", type=int, default=28,
	help="target spatial dimension height")
ap.add_argument("-f", "--flatten", type=int, default=-1,
	help="whether or not we should flatten the image")
args = vars(ap.parse_args())
```

首先，我们将导入我们需要的包和模块。

每当您编写脚本从磁盘加载 Keras 模型时，您都需要从`tensorflow.keras.models`显式导入`load_model`。OpenCV 将用于注释和显示。`pickle`模块将用于加载我们的标签二进制化器。

接下来，让我们解析我们的命令行参数:

*   `--image`:我们输入图像的路径。
*   `--model`:我们经过训练和序列化的 Keras 模型路径。
*   `--label-bin`:序列化标签二进制化器路径。
*   `--width`:CNN 的输入形状的宽度。记住——你不能在这里随便指定任何东西。您需要指定模型的设计宽度。
*   `--height`:输入 CNN 的图像的高度。指定的高度还必须与网络的输入形状相匹配。
*   我们是否应该使图像变平。默认情况下，我们不会展平图像。如果需要展平图像，应该为此参数传递一个`1`。

接下来，让我们加载图像并根据命令行参数调整其大小:

```py
# load the input image and resize it to the target spatial dimensions
image = cv2.imread(args["image"])
output = image.copy()
image = cv2.resize(image, (args["width"], args["height"]))

# scale the pixel values to [0, 1]
image = image.astype("float") / 255.0
```

然后我们会`flatten`图片如果需要的话:

```py
# check to see if we should flatten the image and add a batch
# dimension
if args["flatten"] > 0:
	image = image.flatten()
	image = image.reshape((1, image.shape[0]))

# otherwise, we must be working with a CNN -- don't flatten the
# image, simply add the batch dimension
else:
	image = image.reshape((1, image.shape[0], image.shape[1],
		image.shape[2]))
```

展平标准全连接网络的图像非常简单 (**第 33-35 行**)。

在 CNN 的情况下，我们也添加了批处理维度，但是我们没有展平图像 (**第 39-41 行**)。下一节将介绍一个 CNN 的例子。

从那里，让我们将模型+标签二进制化器加载到内存中，并进行预测:

```py
# load the model and label binarizer
print("[INFO] loading network and label binarizer...")
model = load_model(args["model"])
lb = pickle.loads(open(args["label_bin"], "rb").read())

# make a prediction on the image
preds = model.predict(image)

# find the class label index with the largest corresponding
# probability
i = preds.argmax(axis=1)[0]
label = lb.classes_[i]
```

我们的模型和标签二进制化器通过**线 45 和 46** 加载。

我们可以通过调用`model.predict` (**第 49 行**)对输入`image`进行预测。

`preds`数组是什么样子的？

```py
(Pdb) preds
array([[5.4622066e-01, 4.5377851e-01, 7.7963534e-07]], dtype=float32)
```

2D 数组包含(1)批中图像的索引(这里只有一个索引，因为只有一个图像被传入神经网络进行分类)和(2)对应于每个类标签的百分比，如在我的 [Python 调试器](https://docs.python.org/3/library/pdb.html)中查询变量所示:

*   猫:54.6%
*   狗:45.4%
*   熊猫:约 0%

换句话说，我们的网络“认为”它看到了*、【猫】、*，而且它肯定“知道”它没有看到*、【熊猫】、*。

**第 53 行**找到最大值的*指标*(第 0 个“猫”指标)。

并且**行 54** 从标签二进制化器中提取*【猫】*字符串标签。

简单对吗？

现在让我们显示结果:

```py
# draw the class label + probability on the output image
text = "{}: {:.2f}%".format(label, preds[0][i] * 100)
cv2.putText(output, text, (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7,
	(0, 0, 255), 2)

# show the output image
cv2.imshow("Image", output)
cv2.waitKey(0)
```

我们在第 57 行的**上格式化我们的`text`字符串。这包括`label`和百分比格式的预测值。**

然后我们将`text`放在`output`图像上 (**第 58 行和第 59 行**)。

最后，我们在屏幕上显示输出图像，并等待直到用户按下第 62 行**和第 63 行**上的任意键([观察 Homer Simpson 试图定位“任意”键](https://www.youtube.com/watch?v=st6-DgWeuos))。

我们的预测脚本相当简单。

一旦您使用本教程的 ***【下载】*** 部分下载了代码，您就可以打开一个终端，尝试在自定义映像上运行我们训练有素的网络:

```py
$ python predict.py --image images/cat.jpg --model output/simple_nn.model \
	--label-bin output/simple_nn_lb.pickle --width 32 --height 32 --flatten 1
Using TensorFlow backend.
[INFO] loading network and label binarizer...
```

确保从相对于脚本的文件夹中复制/粘贴或键入了整个命令(包括命令行参数)。如果你在命令行参数上有问题，请阅读一下[这篇博文](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)。

[![](img/c943b908d397633ebb42da7a7f6a637e.png)](https://pyimagesearch.com/wp-content/uploads/2018/09/keras_tutorial_simplenn_01.jpg)

**Figure 11:** A cat is correctly classified with a simple neural network in our Keras tutorial.

这里可以看到，我们简单的 Keras 神经网络已经以 55.87%的概率将输入图像分类为*“猫”*，尽管猫的脸被一片面包部分遮挡。

### 9.额外收获:用 Keras 训练你的第一个卷积神经网络

诚然，使用标准的前馈神经网络对图像进行分类并不是一个明智的选择。

相反，我们应该利用卷积神经网络(CNN ),它旨在对图像的原始像素强度进行操作，并学习可用于高精度分类图像的鉴别过滤器。

我们今天将在这里讨论的模型是 [VGGNet](https://pyimagesearch.com/2017/03/20/imagenet-vggnet-resnet-inception-xception-keras/) 的一个较小的变体，我将其命名为“SmallVGGNet”。

类似 VGGNet 的模型有两个共同的特征:

1.  仅使用 3×3 卷积
2.  在应用破坏性池操作之前，卷积层在网络体系结构中更深地堆叠在彼此之上

现在让我们开始实现 SmallVGGNet。

**打开`smallvggnet.py`文件，插入以下代码:**

```py
# import the necessary packages
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import BatchNormalization
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import MaxPooling2D
from tensorflow.keras.layers import Activation
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dropout
from tensorflow.keras.layers import Dense
from tensorflow.keras import backend as K
```

从**2-10**线的进口可以看出，`SmallVGGNet`所需的一切都来自`keras`。我鼓励你在 [Keras 文档](https://keras.io/)和我的[深度学习书籍](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)中熟悉每一个。

然后我们开始定义我们的`SmallVGGNet`类和`build`方法:
