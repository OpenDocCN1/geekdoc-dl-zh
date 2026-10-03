
在开发过程中，你可能想查看卷积神经网络（CNN）每一层的输出，无论是出于调试目的还是仅仅出于好奇。

最简单的方法是单独可视化每一层。以下示例展示了如何可视化`VGG19`模型中不同卷积层的输出；它基于一篇关于可视化卷积神经网络中滤波器和特征图的优秀文章（https://machinelearningmastery.com/how-to-visualize-filters-and-feature-maps-in-convolutional-neural-networks/）修改而来。

我们将分节展示代码。你可以在名为`CNN_Visualize_Filters.ipynb`的文件中找到完整代码。我们将通过将其上传到`Google Colab`来运行它。

示例4.17是代码的第一部分，展示了如何加载`VGG19`模型并显示模型摘要。

```
# 示例 4.17 CNN Visualize Filters.ipynb
#修改自：
#https://machinelearningmastery.com/how-to-visualize-filters-and-feature-maps-in-convolutional-neural-networks/
```

```
# 加载vgg模型
from keras.applications.vgg19 import VGG19
# 加载模型
model = VGG19()
# 显示模型摘要
model.summary()
```

以下是显示模型摘要的输出：

模型："vgg19"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| input_31 (InputLayer) | [(None, 224, 224, 3)] | 0 |
| block1_conv1 (Conv2D) | (None, 224, 224, 64) | 1792 |
| block1_conv2 (Conv2D) | (None, 224, 224, 64) | 36928 |
| block1_pool (MaxPooling2D) | (None, 112, 112, 64) | 0 |
| block2_conv1 (Conv2D) | (None, 112, 112, 128) | 73856 |
| block2_conv2 (Conv2D) | (None, 112, 112, 128) | 147584 |
| block2_pool (MaxPooling2D) | (None, 56, 56, 128) | 0 |
| block3_conv1 (Conv2D) | (None, 56, 56, 256) | 295168 |
| block3_conv2 (Conv2D) | (None, 56, 56, 256) | 590080 |
| block3_conv3 (Conv2D) | (None, 56, 56, 256) | 590080 |
| block3_conv4 (Conv2D) | (None, 56, 56, 256) | 590080 |
| block3_pool (MaxPooling2D) | (None, 28, 28, 256) | 0 |
| block4_conv1 (Conv2D) | (None, 28, 28, 512) | 1180160 |
| block4_conv2 (Conv2D) | (None, 28, 28, 512) | 2359808 |
| block4_conv3 (Conv2D) | (None, 28, 28, 512) | 2359808 |
| block4_conv4 (Conv2D) | (None, 28, 28, 512) | 2359808 |
| block4_pool (MaxPooling2D) | (None, 14, 14, 512) | 0 |
| block5_conv1 (Conv2D) | (None, 14, 14, 512) | 2359808 |
| 层（类型） | 输出形状 | 参数数量 |
|---|---|---|
| block5_conv2 (Conv2D) | (None, 14, 14, 512) | 2359808 |
| block5_conv3 (Conv2D) | (None, 14, 14, 512) | 2359808 |
| block5_conv4 (Conv2D) | (None, 14, 14, 512) | 2359808 |
| block5_pool (MaxPooling2D) | (None, 7, 7, 512) | 0 |
| flatten (Flatten) | (None, 25088) | 0 |
| fc1 (Dense) | (None, 4096) | 102764544 |
| fc2 (Dense) | (None, 4096) | 16781312 |
| predictions (Dense) | (None, 1000) | 4097000 |
| 总参数：143,667,240 |
| 可训练参数：143,667,240 |
| 不可训练参数：0 |

示例 4.17 展示了如何显示`VGG19`模型中的所有层，并显示层编号。

## 示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 2 部分）

```
n=0
for layer in model.layers:
    print(n,layer.name)
    n+=1
```

以下是输出结果，显示了所有 25 层的层编号和层名称：

```
0 input_16
1 block1_conv1
2 block1_conv2
3 block1_pool
4 block2_conv1
5 block2_conv2
6 block2_pool
7 block3_conv1
8 block3_conv2
9 block3_conv3
10 block3_conv4
11 block3_pool
12 block4_conv1
13 block4_conv2
14 block4_conv3
15 block4_conv4
16 block4_pool
17 block5_conv1
18 block5_conv2
19 block5_conv3
20 block5_conv4
21 block5_pool
22 flatten
23 fc1
24 fc2
25 predictions
```

以下代码段展示了`VGG16`模型中卷积层的滤波器形状和偏置形状。它使用函数`layer.get_weights()`来获取滤波器和偏置参数。

```
示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 3 部分）

n=0
for layer in model.layers:
    if 'conv' in layer.name:
        filters, biases = layer.get_weights()
        print(n,layer.name, filters.shape, biases.shape)
        n+=1
```

以下输出显示了所有卷积层、它们的层编号以及它们的滤波器和偏置参数。共有 20 个卷积层。对于第 1 层，有 3 个颜色通道；滤波器核为 (3,3)，滤波器总数为 64，偏置总数也为 64。

```
1 block1_conv1 (3, 3, 3, 64) (64,)
2 block1_conv2 (3, 3, 64, 64) (64,)
4 block2_conv1 (3, 3, 64, 128) (128,)
5 block2_conv2 (3, 3, 128, 128) (128,)
7 block3_conv1 (3, 3, 128, 256) (256,)
8 block3_conv2 (3, 3, 256, 256) (256,)
9 block3_conv3 (3, 3, 256, 256) (256,)
10 block3_conv4 (3, 3, 256, 256) (256,)
12 block4_conv1 (3, 3, 256, 512) (512,)
13 block4_conv2 (3, 3, 512, 512) (512,)
14 block4_conv3 (3, 3, 512, 512) (512,)
15 block4_conv4 (3, 3, 512, 512) (512,)
17 block5_conv1 (3, 3, 512, 512) (512,)
18 block5_conv2 (3, 3, 512, 512) (512,)
19 block5_conv3 (3, 3, 512, 512) (512,)
20 block5_conv4 (3, 3, 512, 512) (512,)
```

以下代码段展示了`VGG19`模型中第一个卷积层（`n = 1`）的滤波器。同样，使用函数`layer.get_weights()`来获取滤波器和偏置参数。此外，为了可视化目的，滤波器被归一化到 0–1 范围。然后，显示了第一层总共 64 个滤波器中的前四个滤波器（`n_filters, ix = 4, 1`）。

```
示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 4 部分）

from matplotlib import pyplot
# 从第一个隐藏层检索权重
n = 1
filters, biases = model.layers[n].get_weights()
s = filters.shape
print("颜色通道数：", s[0])
print("滤波器大小：", s[1],s[2])

print("滤波器总数：", s[3])
# 将滤波器值归一化到 0-1 范围以便可视化
f_min, f_max = filters.min(), filters.max()
filters = (filters - f_min) / (f_max - f_min)
# 绘制前几个滤波器
#n_filters, ix = s[3], 1
n_filters, ix = 4, 1

pyplot.figure(figsize=(10,10))
for i in range(n_filters):
    # 获取滤波器
    f = filters[:, :, :, i]

    # 分别绘制每个通道
    for j in range(s[0]):
        ax = pyplot.subplot(n_filters, s[0], ix)
        ax.set_xticks([])
        ax.set_yticks([])
        pyplot.imshow(f[j,:, :], cmap='gray')
        ix += 1
# 显示图形
pyplot.show()
```

图 4.28 显示了上述代码的输出，表明第 1 层有 3 个颜色通道，(3,3) 的滤波器大小，以及总共 64 个滤波器。它还显示了第 1 层的 (3,3) 滤波器。

## 练习 4.15

修改上一个示例中的 Python 代码，通过将 `n = 1` 改为 `n = 2` 来选择第二个卷积层进行可视化，并对结果进行评论。

# 170 第二部分 ■ 机器学习与深度学习

![](img/0af3630b4fb74ae50fd5239700832216_203_0.png)

图 4.28：上一个示例代码的输出，显示了第 1 层的滤波器

## 练习 4.16

修改上一个示例中的 Python 代码，通过将 `n_filters, ix = 4, 1` 改为 `n_filters, ix = s[3], 1` 来显示所有滤波器，并对结果进行评论。

以下是一个简单的函数，用于在具有多行多列的子图中绘制特征图。列数设置为八，`col = 8`。

## 示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 5 部分）

```
def plot_feature_maps(feature_maps):
    # 绘制所有特征图
    col = 8
    row = int(feature_maps.shape[3]/col)
    ix = 1
    plt.figure(figsize=(20,20))
    for _ in range(row):
        for _ in range(col):
            # 指定子图并关闭坐标轴
            ax = plt.subplot(row, col, ix)
            ax.set_xticks([])
            ax.set_yticks([])
            # 以灰度图绘制滤波器通道
            plt.imshow(feature_maps[0, :, :, ix-1], cmap='gray')
            ix += 1
    # 显示图形
    plt.show()
```

你可以通过将第 1 层（`n = 1`）的输出设置为模型输出来可视化`VGG19`模型第一层的输出；参见以下代码段中的`Model(inputs=model.inputs, outputs=model.layers[n].output)`。然后使用`feature_maps = model.predict(img)`来获取第 1 层的输出。我们将这个第 1 层的输出称为特征图。接着，调用`plot_feature_maps(feature_maps)`来显示特征图。特征图基本上显示了应用所有第 1 层滤波器后图像的样子。你可以通过更改`n = 1`来切换到其他层。

```
示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 6 部分）

from keras.applications.vgg19 import VGG19
from keras.applications.vgg19 import preprocess_input
from keras.preprocessing.image import load_img
from keras.preprocessing.image import img_to_array
from keras.models import Model
import matplotlib.pyplot as plt
from numpy import expand_dims
# 加载模型
model = VGG19()
# 选择要可视化的隐藏层
n = 1
# 重新定义模型以在隐藏层之后输出
model = Model(inputs=model.inputs, outputs=model.layers[n].output)
model.summary()

# 加载所需形状的图像
img = load_img('Elephant.jpg', target_size=(224, 224))
# 将图像转换为数组
img = img_to_array(img)
# 扩展维度以表示单个“样本”
img = expand_dims(img, axis=0)
# 准备图像（例如，为 vgg 缩放像素值）
img = preprocess_input(img)
# 获取第一个隐藏层的特征图
feature_maps = model.predict(img)
print("特征图：", feature_maps.shape)
# 绘制所有特征图
plot_feature_maps(feature_maps)
```

图 4.29 显示了上述代码的输出，展示了以第一层为输出的`VGG19`模型结构。它还显示了第 1 层的特征图（输出）。

# 172 第二部分 ■ 机器学习与深度学习

![](img/0af3630b4fb74ae50fd5239700832216_205_0.png)

**图 4.29：** 上述代码的输出，展示了以第一层为输出的`VGG19`模型结构。它还显示了第 1 层的特征图（输出）。

> **练习 4.17**

修改上一个示例的 Python 代码，通过将 `n = 1` 改为 `n = 2` 等来选择第二个、第三个或第四个卷积层进行可视化，并对结果进行评论。

另一种可视化每一层的方法是使用 Keras 可视化工具包，详情请参见以下链接。

```
https://raghakot.github.io/keras-vis/
```

图 4.30 展示了 Keras 可视化工具包中的卷积滤波器可视化、全连接层可视化和注意力图示例。以下是关于卷积神经网络中间层可视化的更多示例：

```
https://keras.io/examples/conv_filter_visualization/
https://www.analyticsvidhya.com/blog/2018/03/essentials-of-deep-learning-visualizing-convolutional-neural-networks/
https://github.com/JGuillaumin/DeepLearning-NoBlaBla/blob/master/KerasViz.ipynb
https://towardsdatascience.com/visualizing-intermediate-activation-in-convolutional-neural-networks-with-keras-260b36d60d0
https://github.com/gabrielpierobon/cnnshapes/blob/master/README.md
https://www.kaggle.com/amarjeet007/visualize-cnn-with-keras
```

## 4.4 循环神经网络

循环神经网络（RNN）是与卷积神经网络并列的另一种流行的深度学习神经网络。卷积神经网络专精于处理图像，而`RNN`则专精于处理序列。`RNN`源自前馈神经网络，能够利用其内部状态（记忆）来处理可变长度的输入序列。`RNN`已被应用于序列预测、文本分析和语音识别。
