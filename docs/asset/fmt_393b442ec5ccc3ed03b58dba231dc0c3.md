
```python
import cv2
import numpy as np

def process_detection(image, detection):
    # YOLO returns values between 0 and 1. This value has to be scaled to suit the image size.
    # This is the reverse of standardizing the data.
    height, width, channels = image.shape
    center_x = int(detection[0] * width)
    center_y = int(detection[1] * height)
    object_width = int(detection[2] * width)
    object_height = int(detection[3] * height)

    # Rectangle coordinates
    topleft_x = int(center_x - object_width/2)
    topleft_y = int(center_y - object_height/2)

    return (topleft_x, topleft_y, object_width, object_height)

def detect_coco80objects_using_opencvdnn(impath, confidence_threshold = 0.5):
    scaling_factor = 1/255
    yolo_shape = (416,416)

    # Load Yolo
    model = cv2.dnn.readNet("../weights/8/yolo/yolov3.weights", "../weights/8/yolo/yolov3.cfg")

    # Read the COCO class names
    with open("../weights/8/yolo/coco.names", 'r') as file:
        lines = file.readlines()
        classes = [line.strip() for line in lines]    

    image = cv2.imread(impath)
    blob = cv2.dnn.blobFromImage(image, scaling_factor, yolo_shape, (0, 0, 0))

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

    for one_layer in results:
        # each layer can have multiple detections. Cycle through them all.
        for one_detection in one_layer:
            # Each detection is a  1d array. The contents are as explained below
            # 1st position (index 0 for Python) - x-coordinate of the bounding box's centroid of the detected object
            # 2nd position (index 1 for Python) - y-coordinate of the bounding box's centroid of the detected object
            # 3rd position                      - width of the bounding box
            # 4th position                      - height of the bounding box
            # 5th till end                      - Confidence level for each class of detected object. In case of this program,
            #                                     it is the COCO80 dataset
            confidence_scores_for_classes = one_detection[5:]
            classid_with_highest_confidence = np.argmax(confidence_scores_for_classes)
            class_confidence = confidence_scores_for_classes[classid_with_highest_confidence]

            if class_confidence > confidence_threshold:
                object_location = process_detection(image, one_detection)
                object_coordinates.append(object_location)
                object_confidences.append(float(class_confidence))
                object_classes.append(classes[classid_with_highest_confidence])

    # Now we are left with only objects that meet the confidence threshold. However, there can still be multiple detections 
    # for the same object with overlapping areas.
    # So, we need to de-duplicate them. We shall do so 
    # using the Non Maximum Suppression algorithm.
    indexes = cv2.dnn.NMSBoxes(object_coordinates, object_confidences, 0.4, 0.3)

    # indexes contains the objects which are of 
    # interest to us. Cycle through the indexes and calculate the coordinates in a way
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
        objects_and_locations.append(one_object)

    return objects_and_locations

def draw_outlines_around_detections(impath, objects_and_locations):
    image = cv2.imread(impath)
    for one_object in objects_and_locations:
        cv2.rectangle(image, one_object["top_left"], one_object["bottom_right"], (255,255,255), 3)
        cv2.putText(image, one_object["class"], one_object["top_left"], cv2.FONT_HERSHEY_SIMPLEX, 1, (255,255,255), 3)

    return image

# Main script execution
if __name__ == "__main__":
    image_path = "../input_images/test_image1.jpeg"

    objects_and_locations = detect_coco80objects_using_opencvdnn(image_path)

    image = draw_outlines_around_detections(image_path, objects_and_locations)
    cv2.namedWindow("object detections", cv2.WINDOW_FULLSCREEN)
    cv2.imshow("object detections", image)
    cv2.waitKey(0)
```

我们将在此理解函数`detect_coco80objects_using_opencvdnn`。该函数与我们之前看到的 SSD 和 Faster R-CNN 的实现有显著不同，需要更详细的解释。让我们逐步分析该函数：

1. 设置缩放和形状参数：
   - `scaling_factor = 1/255`：此变量将输入图像的像素值缩放到 [0, 1] 范围。
   - `yolo_shape = (416, 416)`：这指定了 YOLO 期望的输入图像形状（416x416 像素）。

2. 加载 YOLO 模型：
   - `model = cv2.dnn.readNet(...)`：使用其配置文件（`yolov3.cfg`）和预训练权重（`yolov3.weights`）加载 YOLO 模型。

3. 读取 COCO 类别名称：
   - 从文件`coco.names`读取 COCO 类别名称并存储在`classes`列表中。请注意，此`coco.names`与`coco80`数据集匹配。

4. 加载并预处理输入图像：
   - `image = cv2.imread(impath)`：读取输入图像。
   - `blob = cv2.dnn.blobFromImage(...)`：通过将图像转换为 YOLO 模型可以处理的 blob 来预处理图像。它对图像应用缩放、调整大小和归一化。

5. 获取输出层名称：
   - `layer_names = model.getLayerNames()`：获取 YOLO 模型中所有层的名称。
   - `output_layers = [...]`：使用`model.getUnconnectedOutLayers()`过滤并选择 YOLO 模型的输出层。

6. 检测目标：

## YOLOv3 检测流程与 NMSBoxes() API

1. `model.setInput(blob)`：将预处理后的图像设置为模型的输入。
2. `results = model.forward(output_layers)`：执行 YOLO 模型的前向传播并获取检测结果。

7. 处理检测结果：
   - 遍历每一层的检测结果。
   - 对于层中的每个检测，提取边界框的 x、y、宽度和高度，以及每个类别的置信度分数。
   - 为检测选择置信度分数最高的类别。
   - 如果类别置信度高于给定的`confidence_threshold`，则使用`process_detection`函数处理该检测以获取边界框坐标。
   - 处理后的检测信息（类别标签、坐标和置信度）被添加到相应的列表（`object_classes`、`object_coordinates`和`object_confidences`）中。

8. 非极大值抑制：
   - 处理完所有检测后，应用 NMS 来移除冗余和重叠的检测。
   - `cv2.dnn.NMSBoxes(...)`返回通过 NMS 的选定检测的索引。

9. 最终确定对象和位置：使用选定的检测来填充`objects_and_locations`列表，其中包含包含类别标签、边界框左上角和右下角坐标的字典。

10. 返回检测到的对象和位置。

这里最大的区别是使用了 OpenCV DNN 模块的`NMSBoxes()`函数。此操作由 SSD 和 Faster R-CNN 自动执行。对于 YOLOv3，开发者需要显式调用它。执行此程序会生成图 8.5 所示的输出：

1. `D:\bpb\995\8>python detect_yolov3_dnn.py`

![图 8.5：使用 YOLOv3 进行对象检测](img/Figure_8.5.jpg)

图 8.5：使用 YOLOv3 进行对象检测

## NMSBoxes() API 概述

OpenCV DNN 模块中的`NMSBoxes`函数用于对边界框检测列表应用 NMS。NMS 是一种后处理步骤，常用于对象检测任务中，以消除重复和重叠的检测，确保每个对象只被检测一次。NMS 有助于提高最终检测结果的质量和可靠性。

输入参数如下：

* `bboxes`：边界框列表，每个边界框表示为`(x, y, width, height)`的元组。
* `scores`：与边界框关联的置信度分数列表。
* `score_threshold`：置信度分数的阈值。分数低于此阈值的边界框将被丢弃。
* `nms_threshold`：NMS 的阈值。交并比（IoU）重叠大于或等于此阈值的边界框将被抑制。

NMS 应用于置信度分数高于`score_threshold`的边界框。它涉及比较成对的边界框，如果它们的交并比高于`nms_threshold`，则抑制置信度较低的那个。这防止了冗余和重叠的检测被包含在最终结果中。

该函数返回一个索引列表，对应于 NMS 后选定的边界框。这些索引可以用于检索通过置信度阈值和 NMS 的最终检测对象集。

### YOLOv5

YOLOv5 是 YOLO 系列对象检测模型的演进版本。YOLOv5 旨在改进其前身，重点在于简单性、效率和性能。它由 Ultralytics 团队开发，并因其易用性、速度和强大的检测能力而广受欢迎。以下是 YOLOv5 架构的概述：

* **骨干网络**：YOLOv5 使用`CSPDarknet53`骨干网络，这是 YOLOv3 中使用的 Darknet 骨干网络的修改版本。`CSPDarknet53`采用跨阶段层次结构，允许在不同尺度上更好地重用特征。
* **颈部**：YOLOv5 引入了`PANet`（路径聚合网络）作为颈部架构。`PANet`有助于聚合来自不同尺度的特征，并增强网络的表示能力。
* **检测头**：检测头由一系列卷积层和上采样层组成。该头在多个尺度上为每个锚框预测边界框坐标、类别概率和目标性分数。
* **锚框**：YOLOv5 使用不同大小和长宽比的锚框，类似于之前的 YOLO 版本。网络预测偏移量和缩放比例以调整这些锚框，从而实现准确的对象定位。
* **特征金字塔**：YOLOv5 使用特征金字塔方法来捕获多尺度信息。来自不同尺度的特征被融合，以提供对输入图像更全面的表示。
* **多尺度训练**：YOLOv5 引入了多尺度训练策略，在训练的不同阶段使用不同分辨率的图像进行训练。这提高了模型对不同对象尺度的鲁棒性。
* **损失函数**：YOLOv5 中使用的损失函数结合了目标性损失、定位损失（通常是 Smooth L1 损失）和分类损失（交叉熵损失）。它还采用焦点损失等技术来优先处理困难样本并改善收敛。
* **数据增强**：YOLOv5 在训练期间使用广泛的数据增强，包括随机缩放、裁剪、旋转和颜色调整。这有助于模型更好地泛化到不同场景。
* **推理**：在推理期间，YOLOv5 采用 NMS 后处理步骤，根据置信度分数和重叠阈值移除冗余和重叠的边界框。
