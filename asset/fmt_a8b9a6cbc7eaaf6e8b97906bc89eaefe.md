
图 4.19 展示了前述基于网络摄像头图像的 `VGG16` 分类器的输出，该分类器以 90% 的置信度正确识别了一个计算机鼠标。

![](img/0af3630b4fb74ae50fd5239700832216_182_0.png)

图 4.19：`VGG16` 网络摄像头分类程序的输出

## 练习 4.11

修改 Python `VGG16` 网络摄像头程序，使用 `VGG19` 对网络摄像头图像进行分类。比较两者的性能。

示例 4.14 展示了一段 Python 代码，该代码基于网络摄像头，使用不同的深度学习神经网络（如 `VGG16`、`ResNet50`、`MobileNet` 和 Google 的 `Inception V3`）进行图像分类。

## 示例 4.14 WEBCAMCLASSIFY2.PY 程序

```python
# Example 4.14
import cv2
from tensorflow.keras.preprocessing.image import img_to_array
from keras.applications.imagenet_utils import decode_predictions
from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)
import numpy as np

# init the models
#model = vgg16.VGG16(weights='imagenet')
model = resnet50.ResNet50(weights='imagenet')
#model = mobilenet.MobileNet(weights='imagenet')
#model = inception_v3.InceptionV3(weights='imagenet')

print(model.summary())

camera = cv2.VideoCapture(0)
image_size = 224
#image_size = 299
while camera.isOpened():
    ok, cam_frame = camera.read()

    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)

    #processed_image = vgg16.preprocess_input(image_batch.copy())
    processed_image = resnet50.preprocess_input(image_batch.copy())
    #processed_image = mobilenet.preprocess_input(image_batch.copy())
    #processed_image = inception_v3.preprocess_input(image_batch.copy())

    # get the predicted probabilities for each class
    predictions = model.predict(processed_image)
    label = decode_predictions(predictions)

    # format final image visualization to display the results of experiments
    cv2.putText(cam_frame, "{}, {:.1f}".format(label[0][0][1],
    label[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0),
    2)

    cv2.imshow('video image', cam_frame)

    key = cv2.waitKey(30)
    if key == 27: # press 'ESC' to quit
        break
```

## 练习 4.12

修改示例 4.14 中的 Python 程序，并添加 `DenseNet` 模型来对网络摄像头图像进行分类。比较各模型的性能。

`Image-Classifier` 库是一个分类模型库，支持 13 种不同类型的深度学习神经网络。它基于 `Keras` 和 `TensorFlow` (https://pypi.org/project/image-classifiers/)。要使用该库，必须先安装它。

```
pip install image-classifiers
```

示例 4.15 展示了一段 Python 代码，该代码基于网络摄像头，使用 `Image-Classifier` 库进行图像分类，该库支持多种不同的深度学习神经网络，例如 `VGG`、`ResNet`、`MobileNet` 和 Google 的 `Inception` 等。

## 示例 4.15 WEBCLASSIFY3.PY 程序

```python
# Example 4.15
#https://pypi.org/project/image-classifiers/

!pip install image-classifiers
from keras.applications.imagenet_utils import decode_predictions
from keras.applications.imagenet_utils import preprocess_input
from classification_models.keras import Classifiers

import numpy as np
import cv2

#Set up a model
clf, preprocess_input = Classifiers.get('vgg16')
#clf, preprocess_input = Classifiers.get('resnet50')
#clf, preprocess_input = Classifiers.get('mobilenetv2')
#clf, preprocess_input = Classifiers.get('densenet201')
sz = 224
#clf, preprocess_input = Classifiers.get('inceptionv3')
#sz = 299
model = clf(input_shape=(sz,sz,3), weights='imagenet', classes=1000)

model.summary()
while True:
    ret, cam_frame = camera.read()
    frame= cv2.resize(cam_frame, (image_size, image_size))
    image = np.asarray(frame)
    image = np.expand_dims(image, 0)
    image = preprocess_input(image)

    preds = model.predict(image)
    label = decode_predictions(preds)


    cv2.putText(cam_frame, "{}, {:.1f}".format(label[0][0][1],
label[0][0][2]),
        (10, 30),cv2.FONT_HERSHEY_SIMPLEX, 0.9, (0, 255, 0), 2)
    cv2.imshow("Classification", cam_frame)
    key = cv2.waitKey(30)
    if key == 27: # press 'ESC' to quit
        break

camera.release()
cv2.destroyAllWindows()
```

## 练习 4.13

修改示例 4.15 中的 Python 程序，取消注释不同的模型，并比较它们的性能。

## 练习 4.14

修改示例 4.15 中的 Python 程序，使用 `if-else` 语句来选择用于分类的模型。

### 4.3.3 U-Net

`U-Net` 是一种卷积神经网络，由德国弗莱堡大学计算机科学系计算机视觉小组开发，用于生物医学图像分割。图 4.20 展示了 `U-Net` 网站及其架构。

![](img/0af3630b4fb74ae50fd5239700832216_185_0.png)

`U-Net` 基于全卷积网络，输入尺寸为 572 × 572。它使用三个卷积层和池化层将输入图像缩减为一个 1,024 特征向量。然后，它使用三个池化层和卷积层将特征向量恢复为 382 × 382 的分割图像。其架构看起来像一个 *U*，这也是其名称的由来。

迄今为止，`U-Net` 已在许多生物医学图像分割应用中得到使用，例如脑图像分割、肝脏图像分割和医学图像重建。

实现 `U-Net` 最简单的方法是使用 `Keras-Unet` 库。更多详情请参见以下链接：

- https://pypi.org/project/keras-unet/

- https://github.com/karolzak/keras-unet

要安装 `Keras-Unet` 库，请执行以下操作：

```
pip install keras-unet
```

要创建一个简单的原生 `U-Net` 模型并显示模型摘要，请使用以下代码：

```python
from keras_unet.models import vanilla_unet
model = vanilla_unet(input_shape=(512, 512, 3))
model.summary()
```

以下是原生 `U-Net` 的模型摘要。如您所见，`U-Net` 从输入尺寸 (512 × 512 × 3) 逐渐缩减至 (44 × 44 × 512)，然后再恢复至 (324 × 324 × 1)。

模型: "model"

| 层 (类型) | 输出形状 | 参数数量 | 连接到 |

| :--- | :--- | :--- | :--- |

| input_1 (InputLayer) | [(None, 512, 512, 3)] | 0 | |

| conv2d (Conv2D) | (None, 510, 510, 64) | 1792 | input_1[0][0] |

| conv2d_1 (Conv2D) | (None, 508, 508, 64) | 36928 | conv2d[0][0] |

| max_pooling2d (MaxPooling2D) | (None, 254, 254, 64) | 0 | conv2d_1[0][0] |

| conv2d_2 (Conv2D) | (None, 252, 252, 128) | 73856 | max_pooling2d[0][0] |

| conv2d_3 (Conv2D) | (None, 250, 250, 128) | 147584 | conv2d_2[0][0] |

| max_pooling2d_1 (MaxPooling2D) | (None, 125, 125, 128) | 0 | conv2d_3[0][0] |

| conv2d_4 (Conv2D) | (None, 123, 123, 256) | 295168 | max_pooling2d_1[0][0] |

| conv2d_5 (Conv2D) | (None, 121, 121, 256) | 590080 | conv2d_4[0][0] |

| max_pooling2d_2 (MaxPooling2D) | (None, 60, 60, 256) | 0 | conv2d_5[0][0] |

## 154 第二部分 ■ 机器学习与深度学习

| 层（类型） | 输出形状 | 参数数量 | 连接至 |

| :--- | :--- | :--- | :--- |

| conv2d_6 (Conv2D) | (None, 58, 58, 512) | 1180160 | max_pooling2d_2[0][0] |

| conv2d_7 (Conv2D) | (None, 56, 56, 512) | 2359808 | conv2d_6[0][0] |

| max_pooling2d_3 (MaxPooling2D) | (None, 28, 28, 512) | 0 | conv2d_7[0][0] |

| dropout (Dropout) | (None, 28, 28, 512) | 0 | max_pooling2d_3[0][0] |

| conv2d_8 (Conv2D) | (None, 26, 26, 1024) | 4719616 | dropout[0][0] |

| conv2d_9 (Conv2D) | (None, 24, 24, 1024) | 9438208 | conv2d_8[0][0] |

| conv2d_transpose (Conv2DTranspose) | (None, 48, 48, 512) | 2097664 | conv2d_9[0][0] |

| cropping2d (Cropping2D) | (None, 48, 48, 512) | 0 | conv2d_7[0][0] |

| concatenate (Concatenate) | (None, 48, 48, 1024) | 0 | conv2d_transpose[0][0]<br>cropping2d[0][0] |

| conv2d_10 (Conv2D) | (None, 46, 46, 512) | 4719104 | concatenate[0][0] |

| conv2d_11 (Conv2D) | (None, 44, 44, 512) | 2359808 | conv2d_10[0][0] |

| conv2d_transpose_1 (Conv2DTranspose) | (None, 88, 88, 256) | 524544 | conv2d_11[0][0] |

| cropping2d_1 (Cropping2D) | (None, 88, 88, 256) | 0 | conv2d_5[0][0] |

| concatenate_1 (Concatenate) | (None, 88, 88, 512) | 0 | conv2d_transpose_1[0][0]<br>cropping2d_1[0][0] |

| conv2d_12 (Conv2D) | (None, 86, 86, 256) | 1179904 | concatenate_1[0][0] |

| conv2d_13 (Conv2D) | (None, 84, 84, 256) | 590080 | conv2d_12[0][0] |

| conv2d_transpose_2 (Conv2DTranspose) | (None, 168, 168, 128) | 131200 | conv2d_13[0][0] |

| cropping2d_2 (Cropping2D) | (None, 168, 168, 128) | 0 | conv2d_3[0][0] |

| concatenate_2 (Concatenate) | (None, 168, 168, 256) | 0 | conv2d_transpose_2[0][0]<br>cropping2d_2[0][0] |

| conv2d_14 (Conv2D) | (None, 166, 166, 128) | 295040 | concatenate_2[0][0] |

| conv2d_15 (Conv2D) | (None, 164, 164, 128) | 147584 | conv2d_14[0][0] |

| conv2d_transpose_3 (Conv2DTranspose) | (None, 328, 328, 64) | 32832 | conv2d_15[0][0] |

| cropping2d_3 (Cropping2D) | (None, 328, 328, 64) | 0 | conv2d_1[0][0] |

| concatenate_3 (Concatenate) | (None, 328, 328, 128) | 0 | conv2d_transpose_3[0][0]<br>cropping2d_3[0][0] |

| conv2d_16 (Conv2D) | (None, 326, 326, 64) | 73792 | concatenate_3[0][0] |

| conv2d_17 (Conv2D) | (None, 324, 324, 64) | 36928 | conv2d_16[0][0] |

| conv2d_18 (Conv2D) | (None, 324, 324, 1) | 65 | conv2d_17[0][0] |

| ================================================================= | | | |

| 总参数: 31,031,745 | | | |

| 可训练参数: 31,031,745 | | | |

| 不可训练参数: 0 | | | |

以下代码展示了如何绘制 `U-Net` 模型并将模型保存为可移植网络图形（PNG）文件。图 4.21 展示了 `U-Net` 的绘图。

```
from keras.utils import plot_model
plot_model(model, to_file='model.png')
```

你也可以创建一个自定义的 `U-Net` 模型，并使用以下代码显示模型摘要：
