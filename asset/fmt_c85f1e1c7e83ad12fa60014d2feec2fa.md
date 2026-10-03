
# 模型变体

YOLOv5 有不同的大小，标记为`YOLOv5s`、`YOLOv5m`、`YOLOv5l`和`YOLOv5x`，具有不同数量的层和参数。这些变体提供了速度和准确性之间的权衡，允许用户选择最适合其需求的模型。

# 效率和可移植性

YOLOv5 旨在提高效率，可以轻松部署在各种平台上，包括边缘设备和嵌入式系统。

总的来说，YOLOv5 建立在 YOLO 单次检测的概念之上，同时在骨干网络架构、特征聚合和训练策略方面进行了改进。由于其性能和用户友好的设计，它已成为实时对象检测任务的热门选择。

YOLOv5 有不同的模型变体，每个变体具有不同数量的层和参数。这些变体允许您根据特定的应用需求在速度和准确性之间进行权衡。

- `YOLOv5s`（小）：`YOLOv5s`是 YOLOv5 系列中最小的变体。它具有更少的层和参数，使其成为变体中最快但最不准确的选项。`YOLOv5s`适用于实时或接近实时推理速度至关重要，且中等精度水平就足够的场景。

- `YOLOv5m`（中）：`YOLOv5m`是一个中等大小的变体，在速度和准确性之间取得平衡。与`YOLOv5s`相比，它提供了更好的检测性能，同时仍保持相对较快的推理时间。当您需要在速度和准确性之间取得权衡，并希望为各种应用提供通用模型时，`YOLOv5m`是一个不错的选择。

- `YOLOv5l`（大）：`YOLOv5l`是一个较大的变体，具有更多的层和参数，与较小的变体相比，以稍慢的推理速度为代价提供了更高的准确性。它适用于准确性优先级较高且实时性能不是至关重要的应用。

- `YOLOv5x`（超大）：`YOLOv5x`是 YOLOv5 系列中最大、最强大的变体。它具有最多的层和参数，从而实现最高的准确性，但推理时间较慢。`YOLOv5x`非常适合需要达到最高可能准确性且可以在一定程度上牺牲实时性能的任务。

总体而言，`YOLOv5s`、`YOLOv5m`、`YOLOv5l`和`YOLOv5x`之间的选择取决于您的具体项目要求，包括您需要实现的精度与速度之间的平衡。建议在选择合适的 YOLOv5 变体时，考虑可用硬件、期望的精度水平以及应用程序的实时性约束等因素。

# YOLOv3 与 v5 的区别

YOLOv3 和 YOLOv5 都是 YOLO 目标检测模型家族的成员。虽然它们有一些相似之处，但在架构、设计理念和性能方面也存在显著差异。YOLOv5 引入了多项架构和训练方面的改进，旨在简化训练过程、增强特征聚合，并为不同应用提供一系列模型变体。有关 YOLOv3 和 YOLOv5 的比较，请参考表 8.1：

|  | YOLOv3 | YOLOv5 |
| --- | --- | --- |
| 骨干网络架构 | 使用 Darknet-53 骨干网络，包含 53 个卷积层，用于从输入图像中提取特征。它专注于捕获低级和高级特征，以提高检测精度。 | 使用 CSPDarknet53 骨干网络，这是 Darknet-53 的一个改进版本。它引入了跨阶段层次结构，以增强不同尺度间的特征重用，并提升表征能力。 |
| 颈部架构 | 没有专门的颈部架构用于不同尺度间的特征聚合。 | 引入了路径聚合网络作为颈部架构。PANet 有助于聚合来自多个尺度的特征，增强了网络检测不同尺寸目标的能力。 |
| 检测头 | 拥有一个检测头，用于预测三个不同尺度锚框的边界框坐标、类别概率和目标得分。 | 拥有类似的检测头，但引入了一些改进。 |
| 多尺度训练 | 在训练期间使用固定的输入图像尺寸。 | 采用多尺度训练策略，模型在不同分辨率的图像上进行训练。这有助于提高模型对不同目标尺度的鲁棒性。 |
| 模型变体 | 提供单一的完整变体，具有特定的骨干网络架构和检测头设计。 | 提供多种变体（`s`、`m`、`l`和`x`），具有不同数量的层和参数，允许用户在速度和精度之间进行权衡选择。 |
| 训练技术 | 使用焦点损失和二元交叉熵损失进行分类和目标预测。它还结合了锚框设计和其他技术以实现更好的检测效果。 | 使用类似的损失函数，但引入了一些额外的训练策略和数据增强技术以提高性能。 |
| 易用性和部署 | 广为人知并被广泛使用，但其配置和训练过程可能较为复杂。 | 设计重点在于简单性、易用性和高效部署。它提供了更简化的训练流程，并提供预训练模型以便快速实现。 |

表 8.1：YOLO v3 与 v5 的比较

Ultralytics 团队后续还发布了 YOLO 的更新版本。截至本书撰写时，最新的模型是 YOLOv8。然而，从 OpenCV 程序员的角度来看，使用 v5 和 v8 的代码几乎相似。

YOLOv5 模型以 Pytorch 文件形式提供。OpenCV DNN 要求模型以 ONNX 格式编写。因此，应将 Pytorch 模型转换为 ONNX，然后才能在以下代码中使用。本章后续部分提供了转换步骤。

```python
import cv2
import numpy as np

def process_detection(image, yolo_shape, detection):
    height, width, channels = image.shape
    x_scaling = width/yolo_shape[0]
    y_scaling = height/yolo_shape[1]

    center_x = detection[0]
    center_y = detection[1]
    object_width = detection[2]
    object_height = detection[3]

    # Rectangle coordinates
    topleft_x = int(x_scaling * (center_x - object_width/2))
    topleft_y = int(y_scaling * (center_y - object_height/2))

    object_width = int(x_scaling * object_width)
    object_height = int(y_scaling * object_height)

    return (topleft_x, topleft_y, object_width, object_height)

def detect_coco80objects_using_opencvdnn(impath, confidence_threshold = 0.5):
    scaling_factor = 1/255
    nms_threshold = 0.1
    yolo_shape = (640,640)

    # Load Yolo
    model = cv2.dnn.readNet("../weights/8/yolo/YOLOv5s.onnx")

    # Read the COCO class names
    with open("../weights/8/yolo/coco.names", 'r') as file:
        lines = file.readlines()
        classes = [line.strip() for line in lines]    

    image = cv2.imread(impath)
    blob = cv2.dnn.blobFromImage(image, scaling_factor, yolo_shape, (0, 0, 0), 1,crop=False)

    # get all the layer names of the model
    layer_names = model.getLayerNames()
    # filter and choose only the output layers
    output_layers = [layer_names[i - 1] for i in model.getUnconnectedOutLayers()]

    # Detecting objects
    model.setInput(blob)
    results = model.forward(output_layers)

    # results is a tuple. Its length is equal to the number of output layers in the model.
    object_classes = []
    object_confidences = []
    object_coordinates = []

    number_of_detections = results[0].shape[1]
    for inx in range(number_of_detections):
        one_detection = results[0][0][inx]

        # Each detection is a  1d array. The contents are as explained below
        # 1st position (index 0 for Python) - x-coordinate of the bounding box's centroid of the detected object
        # 2nd position (index 1 for Python) - y-coordinate of the bounding box's centroid of the detected object
        # 3rd position               - width of the bounding box
        # 4th position               - height of the bounding box
        # 5th till end                      - Confidence level for each class of detected object. In case of this program,
        #                it is the COCO80 dataset

        confidence_scores_for_classes = one_detection[5:]
        classid_with_highest_confidence = np.argmax(confidence_scores_for_classes)
        class_confidence = confidence_scores_for_classes[classid_with_highest_confidence]

        if class_confidence > confidence_threshold:
            object_location = process_detection(image, yolo_shape, one_detection)
            object_coordinates.append(object_location)
            object_confidences.append(float(class_confidence))
            object_classes.append(classes[classid_with_highest_confidence])            

    # Now we are left with only objects that meet the confidence threshold. However, there can still be multiple detections 
    # for the same object with overlapping areas.
    # So, we need to de-duplicate them. We shall do so using the Non Maximum Suppression algorithm.
    indexes = cv2.dnn.NMSBoxes(object_coordinates, object_confidences, confidence_threshold, nms_threshold)

    # indexes contains the objects which are of interest to us. Cycle through the indexes and calculate the coordinates in a way
    # that OpenCV can understand them.
    objects_and_locations = []
    for inx in indexes:
        class_label = object_classes[inx]
        (x,y,width,height) = object_coordinates[inx]
        top_left_coordinate = (x, y)
        bottom_right_coordinate = (x + width, y + height)

        one_object = {}
        one_object["class"] = class_label
        one_object["top_left"] = top_left_coordinate
        one_object["bottom_right"] = bottom_right_coordinate
        one_object["confidence"] = object_confidences[inx]
        objects_and_locations.append(one_object)

    return objects_and_locations    

def draw_outlines_around_detections(impath, objects_and_locations):
    image = cv2.imread(impath)
    for one_object in objects_and_locations:
        cv2.rectangle(image, one_object["top_left"], one_object["bottom_right"], (255,255,255), 3)
```

```python
cv2.putText(image, one_object["class"], one_object["top_left"], cv2.FONT_HERSHEY_SIMPLEX, 1, (255,255,255), 3)
```

```python
return image
```

# 主脚本执行

```python
if __name__ == "__main__":
    image_path = "../input_images/aeroplane.jpg"
    confidence_threshold=0.99

    objects_and_locations = detect_coco80objects_using_opencvdnn(image_path, confidence_threshold)

    image = draw_outlines_around_detections(image_path, objects_and_locations)

    cv2.namedWindow("object detections", cv2.WINDOW_FULLSCREEN)
    cv2.imshow("object detections", image)
    cv2.waitKey(0)
```

这里我们将只关注 v3 和 v5 模型推理代码的差异。

- `process_detection()`函数
  - YOLOv3 处理固定尺寸的图像。因此，无需对模型返回的坐标应用缩放。而 v5 可以根据所选模型处理多种尺寸的图像。因此，v5 代码必须应用缩放因子。
  - 图像尺寸取决于你选择的 Yolo 模型。P5 系列模型`v5n`(nano), `v5s`(small), `v5m`(medium), `v5l`(large), `v5x`(extra large) 使用 640*640 像素的图像尺寸。P6 系列模型`YOLOv5n6`, `YOLOv5s6`, `YOLOv5m6`, `YOLOv5l6`, `YOLOv5x6`使用尺寸为(1280,1280)的图像。此值在函数中由`yolo_size`参数表示。

- `detect_coco80objects_using_opencvdnn()`函数
  - v3 代码加载了与 darknet 兼容的 CFG 和权重文件。
  - v5 代码加载了 ONNX 格式的 YOLOv5s 模型。
  - 模型处理的返回值在对象和数据格式上有所不同。这些已在 for 循环中处理。V3 模型需要嵌套 for 循环。V5 模型则不需要。

执行上述代码将生成图 8.6 所示的输出：

```bash
D:\bpb\995\8>python detect_yolov5_dnn.py
```

![](img/Figure_8.6.jpg)

图 8.6：使用 YOLOv5 进行目标检测

# 获取 v5 模型 ONNX 文件

在本书的代码 GitHub 仓库中，已提供了所有模型和权重。然而，YOLOv5 及后续模型的许可证略有不同。因此，本书仓库未提供权重文件。此处提供了下载权重的详细步骤。鼓励读者分析许可条款，并按照此处提到的步骤下载模型。建议在使用 venv 或 Anaconda 创建的单独 Python 虚拟环境中运行这些步骤。以下脚本使用 Anaconda：
