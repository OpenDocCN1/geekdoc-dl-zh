
# EfficientNet

`EfficientNet`是由Google AI的Mingxing Tan于2019年5月开发的一种相对较新的深度学习神经网络。它基于AutoML和复合缩放开发。首先，使用AutoML MNAS Mobile框架开发了一个名为`EfficientNet-B0`的移动尺寸基线网络。然后，使用复合缩放方法将该基线网络扩展，得到`EfficientNet-B1`到`B7`。`EfficientNet`在准确性和效率方面都优于以前的卷积神经网络。`EfficientNet-B7`在ImageNet上实现了84.3%的顶级准确率；参见图4.17。`EfficientNet`接受输入图像尺寸为224（高度）× 224（宽度）× 3（通道）。

## 4.17 不同深度学习神经网络在ImageNet上的准确率

（来源：https://ai.googleblog.com/2019/05/efficientnet-improving-accuracy-and.html）

`EfficientNet`在ImageNet分类排行榜上也名列前茅，如图4.18所示。

## 4.18 ImageNet图像分类的SOTA榜单

（来源：https://sotabench.com/benchmarks/image-classification-on-imagenet）

更多关于`EfficientNet`的细节，请参阅以下链接：

- https://arxiv.org/abs/1905.11946
- https://github.com/tensorflow/tpu/tree/master/models/official/efficientnet

# YOLO

YOLO（you only look once）是一个用于实时目标检测的先进系统。与其他卷积神经网络不同，YOLO将单个神经网络应用于整个图像，然后将图像划分为区域，并为每个区域预测边界框和概率。这些边界框由预测的概率加权。更多详情，请访问YOLO网站：

https://pjreddie.com/darknet/yolo/

现在让我们看一些示例代码。

示例4.10展示了加载深度学习神经网络（如`VGG16`）并打印模型摘要的Python代码。

```python
#Example 4.10
from tensorflow.keras.preprocessing import image
from tensorflow.keras.applications.vgg16 import VGG16
from tensorflow.keras.applications.vgg16 import preprocess_input
from keras.applications.imagenet_utils import decode_predictions
import numpy as np

model = VGG16(weights='imagenet')
print(model.summary())
```

这是示例的输出，显示了`VGG16`网络的摘要：

```
Using TensorFlow backend.
Model: "vgg16"

Layer (type)                 Output Shape              Param #
=================================================================
input_1 (InputLayer)         [(None, 224, 224, 3)]     0
_________________________________________________________________
block1_conv1 (Conv2D)        (None, 224, 224, 64)      1792
_________________________________________________________________
block1_conv2 (Conv2D)        (None, 224, 224, 64)      36928
_________________________________________________________________
block1_pool (MaxPooling2D)   (None, 112, 112, 64)      0
_________________________________________________________________
block2_conv1 (Conv2D)        (None, 112, 112, 128)     73856
_________________________________________________________________
block2_conv2 (Conv2D)        (None, 112, 112, 128)     147584
_________________________________________________________________
block2_pool (MaxPooling2D)   (None, 56, 56, 128)       0
_________________________________________________________________
block3_conv1 (Conv2D)        (None, 56, 56, 256)       295168
_________________________________________________________________
block3_conv2 (Conv2D)        (None, 56, 56, 256)       590080
_________________________________________________________________
block3_conv3 (Conv2D)        (None, 56, 56, 256)       590080
_________________________________________________________________
block3_pool (MaxPooling2D)   (None, 28, 28, 256)       0
_________________________________________________________________
block4_conv1 (Conv2D)        (None, 28, 28, 512)       1180160
_________________________________________________________________
block4_conv2 (Conv2D)        (None, 28, 28, 512)       2359808
_________________________________________________________________
block4_conv3 (Conv2D)        (None, 28, 28, 512)       2359808
_________________________________________________________________
block4_pool (MaxPooling2D)   (None, 14, 14, 512)       0
_________________________________________________________________
block5_conv1 (Conv2D)        (None, 14, 14, 512)       2359808
_________________________________________________________________
block5_conv2 (Conv2D)        (None, 14, 14, 512)       2359808
_________________________________________________________________
block5_conv3 (Conv2D)        (None, 14, 14, 512)       2359808
_________________________________________________________________
block5_pool (MaxPooling2D)   (None, 7, 7, 512)         0
_________________________________________________________________
flatten (Flatten)            (None, 25088)             0
_________________________________________________________________
fc1 (Dense)                  (None, 4096)              102764544
_________________________________________________________________
fc2 (Dense)                  (None, 4096)              16781312
_________________________________________________________________
predictions (Dense)          (None, 1000)              4097000
=================================================================
Total params: 138,357,544
Trainable params: 138,357,544
Non-trainable params: 0
_________________________________________________________________
None
```

# 练习4.9

修改示例4.10中的Python程序，使其加载`VGG19`模型，而不是`VGG16`模型。

示例4.11展示了前一个示例代码的改进版本。在这种情况下，它还使用模型对图像进行分类。

# 示例4.11 VGG16A.PY程序

```python
#Example 4.11
from tensorflow.keras.preprocessing import image
from tensorflow.keras.applications.vgg16 import VGG16
from tensorflow.keras.applications.vgg16 import preprocess_input
from keras.applications.imagenet_utils import decode_predictions
import numpy as np

model = VGG16(weights='imagenet')

img_path = 'Elephant.jpg'
img = image.load_img(img_path, target_size=(224, 224))
x = image.img_to_array(img)
x = np.expand_dims(x, axis=0)
x = preprocess_input(x)

# prediction
predictions = model.predict(x)
results = decode_predictions(predictions)

print(results)
```

这是示例的输出，显示了分类结果：

```
[[('n02504458', 'African_elephant', 0.80238396), ('n01871265',
'tusker', 0.12562281), ('n02504013', 'Indian_elephant', 0.07094732),
('n02099849', 'Chesapeake_Bay_retriever', 0.00035384137), ('n02437312',
'Arabian_camel', 0.00018172464)]]
```

## 练习 4.10

修改示例 4.11 中的 Python 程序，使用 `VGG19` 进行分类，并将其性能与 `VGG16` 进行比较。

示例 4.12 展示了一段 Python 代码，该代码可以加载一组深度学习神经网络模型，例如 `VGG16`、`ResNet50`、`MobileNet` 和 `Inception V3`，显示模型摘要，并使用该模型对图像进行分类。

## 示例 4.12 MULTICLASSIFY.PY 程序

```python
#Example 4.12
from tensorflow.keras.preprocessing import image
from keras.applications.imagenet_utils import decode_predictions
import numpy as np

from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)

# init the models
#model = vgg16.VGG16(weights='imagenet')
#model = resnet50.ResNet50(weights='imagenet')
model = mobilenet.MobileNet(weights='imagenet')
#model = inception_v3.InceptionV3(weights='imagenet')
print(model.summary())

img_path = 'Elephant.jpg'
img = image.load_img(img_path, target_size=(224, 224))
x = image.img_to_array(img)
x = np.expand_dims(x, axis=0)
#processed_image = vgg16.preprocess_input(x)
#processed_image = resnet50.preprocess_input(x)
processed_image = mobilenet.preprocess_input(x)
#processed_image = inception_v3.preprocess_input(x)

# prediction
predictions = model.predict(x)
results = decode_predictions(predictions)
print(results)
```

网络摄像头（webcam）是捕获图像的有用工具，可为使用深度学习进行图像分类提供数据资源。示例 4.13 展示了一段 Python 代码，该代码基于网络摄像头（webcam）的图像数组，使用 `VGG16` 深度学习神经网络进行图像分类。

## 示例 4.13 WEBCAMCLASSIFY.PY 程序

```python
#Example 4.13

import cv2
from tensorflow.keras.preprocessing.image import img_to_array
from keras.applications.imagenet_utils import decode_predictions
from tensorflow.keras.applications import vgg16
import numpy as np

image_size = 224
model = vgg16.VGG16(weights='imagenet')
print(model.summary())

camera = cv2.VideoCapture(0)

while camera.isOpened():
    ok, cam_frame = camera.read()

    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    processed_image = vgg16.preprocess_input(image_batch.copy())

    # get the predicted probabilities for each class
    predictions = model.predict(processed_image)
    label = decode_predictions(predictions)

    # format final image visualization to display the results of experiments
    cv2.putText(cam_frame, "VGG16: {}, {:.1f}".format(label[0][0][1],
    label[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0), 2)


    cv2.imshow('video image', cam_frame)

    key = cv2.waitKey(30)
    if key == 27: # press 'ESC' to quit
        break

camera.release()
cv2.destroyAllWindows()
```
