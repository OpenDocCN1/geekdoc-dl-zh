
```python
from keras.preprocessing import image as image_utils
from keras import utils

# Function to preprocess an image for MobileNetV2
def preprocess_image(im):
    img = utils.load_img(im, target_size=(224, 224))
    img = utils.img_to_array(img)
    img = np.expand_dims(img, axis=0)
    img = preprocess_input(img)
    return img

# Function to classify an image using MobileNetV2
def classify_image_using_tensorflow(imagepath):
    predicted_labels = []

    # Load the pre-trained MobileNetV2 model with weights from the ImageNet dataset
    model = MobileNetV2(include_top=True, weights='imagenet')

    # Preprocess the input image using the preprocess_image function
    preprocessed_image = preprocess_image(imagepath)

    # Make a prediction using the pre-trained model on the preprocessed image
    pred = model.predict(preprocessed_image)

    # Decode and process the prediction to get the top predicted labels
    for prediction in decode_predictions(pred, top=7)[0]:
        predicted_labels.append(prediction)

    # Return the list of predicted labels
    return predicted_labels

# Main script execution
if __name__ == "__main__":
    # Call the classify_image_using_tensorflow function with the specified image file path
    labels = classify_image_using_tensorflow("../input_images/aeroplane.jpg")

    # Iterate over the list of predicted labels and print each label
    for l in labels:
        print(l)
```

`preprocess_image` 函数接受一个图像文件路径，使用 Keras 工具加载并预处理图像，并返回适合 `MobileNetV2` 的预处理图像。`classify_image_using_tensorflow` 函数使用 Keras 对图像进行分类。它加载一个预训练的 `MobileNetV2` 模型，使用 `preprocess_image` 函数预处理输入图像，使用模型进行预测，并解码预测结果以获取排名靠前的预测标签。它调用 `classify_image_using_tensorflow` 函数来分类一张飞机的输入图像，然后遍历预测的标签并打印它们。

执行此脚本会生成以下输出：

```
D:\bpb\995\7>python classify_mobilenet_keras.py
2023-08-12 09:55:53.770728: I tensorflow/core/platform/cpu_feature_guard.cc:193] This TensorFlow binary is optimized with oneAPI Deep Neural Network Library (oneDNN) to use the following CPU instructions in performance-critical operations:  AVX AVX2
To enable them in other operations, rebuild TensorFlow with the appropriate compiler flags.
1/1 [==============================] - 1s 961ms/step
('n02690373', 'airliner', 0.7056889)
('n04552348', 'warplane', 0.16613244)
('n04592741', 'wing', 0.034881666)
('n02687172', 'aircraft_carrier', 0.016458299)
('n04266014', 'space_shuttle', 0.0023486638)
('n03126707', 'crane', 0.0014191336)
('n03355925', 'flagpole', 0.0012728848)
```

## OpenCV DNN 实现

以下代码使用 OpenCV DNN 进行基于 MobileNet 架构的图像分类：

```python
# Import necessary libraries
import os
import numpy as np
import cv2

# File paths to the MobileNetV2 model weights and class names
imagenet_classes_filepath = "../weights/7/ILSVRC2012.txt"
mobilenetv2_weights_filepath = "../weights/7/mobilenet/mobilenetv2.pb"

# Shape of the input image expected by the MobileNetV2 model
mobilenetv2_shape = (224, 224)

# Function to decode and format the predicted labels
def decode_predictions(predictions, class_names, top=5):
    results = []
    top_indices = predictions[0].argsort()[-top:][::-1]
    for i in top_indices:
        result = class_names[i] + ": " + str(predictions[0][i])
        results.append(result)
    return results

# Function to classify an image using OpenCV's dnn module and MobileNetV2
def classify_image_using_opencvdnn(imagepath):
    # Read the class names from the provided file
    imagenet_class_names = None
    with open(imagenet_classes_filepath, 'rt') as f:
        imagenet_class_names = f.read().rstrip('\n').split('\n')

    # Load the MobileNetV2 model from disk
    model = cv2.dnn.readNet(mobilenetv2_weights_filepath)

    # Read and preprocess the input image
    im = cv2.imread(imagepath)
    resized_image = cv2.resize(im, mobilenetv2_shape)
    image_blob = cv2.dnn.blobFromImage(resized_image, 1/127.5, mobilenetv2_shape, [127.5, 127.5, 127.5])

    # Set the input blob for the model and perform forward pass
    model.setInput(image_blob)
    predictions = model.forward()

    # Return the decoded predictions using the decode_predictions function
    return decode_predictions(predictions, imagenet_class_names, 7)

# Main script execution
if __name__ == "__main__":
    # Call the classify_image_using_opencvdnn function with the specified image file path
    labels_and_confidences = classify_image_using_opencvdnn("../input_images/aeroplane.jpg")

    # Iterate over the list of labels and confidences and print each label with confidence
    for label in labels_and_confidences:
        print(label)
```

`decode_predictions` 函数与前面的示例类似，将模型的预测解码为人类可读的标签。`classify_image_using_opencvdnn` 函数使用 OpenCV 的 DNN 模块对图像进行分类。它从文件中读取类名，加载 `MobileNetV2` 模型，预处理输入图像，执行模型的前向传播，并返回解码后的预测结果。它调用 `classify_image_using_opencvdnn` 函数来分类一张飞机的输入图像，然后遍历预测的标签并打印它们。此代码生成以下输出：

```
D:\bpb\995\7>python classify_mobilenet_dnn.py
airliner: 0.8213743
warplane, military plane: 0.048832133
wing: 0.03108493
aircraft carrier, carrier, flattop, attack aircraft carrier: 0.0054382924
space shuttle: 0.0034200125
projectile, missile: 0.003020886
reel: 0.0024129024
```

### 模型比较

让我们根据几个关键方面比较和对比这三个模型：`ResNet`、`Inception-v3` 和 `MobileNetV2`。请参考表 7.1：

| 比较维度 | ResNet | Inception-v3 | MobileNetV2 |
| --- | --- | --- | --- |
| 处理图像尺寸 | 224 x 224 像素 | 299 x 299 像素 | 224 x 224 像素 |
| 架构与构建模块 | `ResNet` 使用带有捷径连接的残差块来解决梯度消失问题，并实现深度网络的训练。 | `Inception-v3` 使用包含多个不同尺寸并行卷积层的 Inception 模块，以捕获多尺度模式和特征层次结构。 | `MobileNetV2` 采用带有深度可分离卷积和线性瓶颈的倒残差块，以减少参数和操作数量，实现高效的设备端推理。 |
| 模型大小与复杂度 | `ResNet` 比其他两个模型更深，参数数量更多，因此相对更复杂。 | `Inception-v3` 比 `MobileNetV2` 深，但在模型大小和复杂度方面通常比 `ResNet` 轻量。 | `MobileNetV2` 旨在轻量化，是三个模型中参数数量最少的，使其在设备端推理方面效率极高。 |
| 准确率 | `ResNet` 以其卓越的准确率而闻名，并在许多图像分类基准测试中取得了最先进的结果。 | `Inception-v3` 也实现了高准确率，并在图像分类任务中表现良好，尽管可能略逊于一些更新的模型。 | `MobileNetV2` 考虑到其小巧的尺寸，提供了良好的准确率，但可能无法匹配像 `ResNet` 和 `Inception-v3` 这样更大、更复杂模型的顶级性能。 |
| 计算效率 | 虽然 `ResNet` 实现了高准确率，但由于其深度和参数数量，它需要更多的计算资源和内存。 | `Inception-v3` 比 `ResNet` 更具计算效率，但它仍然比 `MobileNetV2` 需要更多资源。 | `MobileNetV2` 专为效率而设计，使其非常适合设备端推理，特别是在移动和嵌入式设备上。 |
| 用例 | `ResNet` 非常适合高准确率是首要考虑因素且计算资源不受限制的应用。 | `Inception-v3` 是准确率至关重要且计算资源适中时的良好选择。 | `MobileNetV2` 是资源受限环境（如手机和嵌入式设备）的理想选择，在这些环境中高效推理至关重要。 |

表 7.1：图像分类模型比较

`ResNet`、`Inception-v3` 和 `MobileNetV2` 都是强大的深度学习模型，各自具有独特的优势和用例。`ResNet` 在准确率方面表现出色，但对于资源有限的环境可能计算成本较高。`Inception-v3` 实现了高准确率，并在准确率和计算效率之间提供了良好的平衡。`MobileNetV2` 优先考虑效率，专为设备端推理而设计，使其成为移动和嵌入式应用的绝佳选择，在这些应用中资源限制是一个重要的考虑因素。模型的选择取决于应用程序的具体要求和约束。

## `blobFromImage()` 的参数

细心的读者可能已经注意到，三个模型调用 `cv2.dnn.blobFromImage()` 时使用的参数是不同的。这自然意味着它们具有某种重要性。我们将在此简要讨论这些参数。

`cv2.dnn.blobFromImage(image, scalefactor=1.0, size, mean, swapRB=True)`

*   `image`：此参数表示我们打算在将其输入深度神经网络进行分类之前进行预处理的输入图像。
*   `scalefactor`：应用均值减法后，我们可以选择按某个因子缩放图像。默认值为 1.0，表示不缩放。值得注意的是，缩放因子应为 `1 / σ`。
*   `size`：这里，我们提供卷积神经网络期望的空间维度。大多数现代最先进的神经网络通常使用 224x224、227x227 或 299x299 等尺寸。
*   `mean`：此参数对应于我们在均值减法期间减去的值。它可以是一个表示 RGB 均值的三元组，也可以是一个从图像每个通道减去的单个值。执行均值减法时，以 (R, G, B) 顺序提供三元组至关重要，特别是当 `swapRB` 参数设置为 `True`（这是其默认行为）时。
*   `swapRB`：OpenCV 假设图像采用 BGR 通道顺序，而 `mean` 参数假设 RGB 顺序。为了协调这种差异，我们可以通过将此参数设置为 `true` 来交换图像中的 R 和 B 通道。默认情况下，OpenCV 会为我们处理此通道交换。

## 结论

本章阐明了图像分类这个迷人的世界，展示了将最先进的深度学习模型应用于以显著准确率对图像进行分类。我们揭示了 `ResNet`、`Inception-v3` 和 `MobileNetV2` 等著名架构的复杂性，揭示了它们各自的优势和权衡。掌握了这些知识，我们就能自信地处理图像分类任务，从预处理和模型选择到解码预测和解释结果。

## 练习

1.  尝试在代码库中提供的其他图像上运行模型。
2.  计算 DNN 模块处理图像所花费的时间，并将其与 Keras 处理同一图像所花费的时间进行比较。
3.  尝试调整 `blobFromImage()` 输入的参数值，并分析其对结果的影响。

* * *

1  https://www.researchgate.net/figure/Network-structures-of-ResNet101-top-and-ResNet152-bottom_fig11_343137490
2  https://www.researchgate.net/figure/The-architecture-of-MobileNetV2-DNN_fig1_361260658

**加入我们的书籍 Discord 空间**

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/Discord.png)

# 第 8 章

目标检测的现代解决方案

## 简介

在本章中，我们深入探讨目标检测，这是计算机视觉中的一项基本任务，涉及在图像中识别和定位物体。我们探索关键的目标检测架构和技术，从 R-CNN 和 YOLO 等基础方法到 SSD 和 Faster R-CNN 等高级模型。通过理解这些架构背后的原理，您将深入了解现代计算机视觉系统如何在现实场景中高效准确地检测物体。此外，我们还揭示了目标检测的复杂性及其在深度学习中的演变。

## 结构

本章讨论以下主题：

*   用于目标检测的卷积神经网络架构
