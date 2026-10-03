

# 在自定义数据集上训练 YOLOv7 的分步说明

> 原文：<https://blog.paperspace.com/train-yolov7-custom-data/>

按照本指南获取在自定义数据集的渐变笔记本中运行 YOLOv7 模型训练的分步说明。本教程基于我们流行的使用梯度运行 [YOLOv5 自定义训练的指南，并对 YOLOv7 进行了更新。](https://blog.paperspace.com/train-yolov5-custom-data/)

我们将首先设置 Python 代码在笔记本中运行。接下来，我们将下载定制数据集，并将注释转换为 Yolov7 格式。提供了帮助器函数，以便于测试注释是否与图像匹配。然后，我们将数据集划分为训练集和验证集。对于训练，我们将建立几个训练选项，并设置我们的数据和超参数配置文件。然后，我们将介绍如何根据自定义数据的需要修改网络架构。一旦设置完成，我们将展示如何为 100 个时期训练模型，然后使用它在我们的验证集上生成预测。然后，我们将使用结果来计算测试数据的映射，以便我们可以评估最终模型的质量。

## 设置代码

我们首先克隆 YOLOv7 存储库，并设置运行 YOLOv7 所需的依赖项。如果您正在使用上面的梯度运行链接，这一步将为您完成。您还可以使用笔记本创建页面中的高级选项开关将 YOLOv7 repo 设置为您的工作区目录。

接下来，我们将安装所需的软件包。在终端中(或使用 cell magic)，键入:

```py
pip install -r requirements.txt
```

> 注意:如果你在一个渐变笔记本中工作，上面的步骤是不需要的-这些包已经被安装了。

安装完依赖项后，我们将导入所需的模块，以结束笔记本的设置。

```py
import torch
from IPython.display import Image  # for displaying images
import os 
import random
import shutil
from sklearn.model_selection import train_test_split
import xml.etree.ElementTree as ET
from xml.dom import minidom
from tqdm import tqdm
from PIL import Image, ImageDraw
import numpy as np
import matplotlib.pyplot as plt

random.seed(108)
```

## 下载数据

对于本教程，我们将使用来自 [MakeML](https://makeml.app/datasets/road-signs) 的路标对象检测数据集。只需几个步骤，我们就可以从 [Kaggle](https://www.kaggle.com/datasets/andrewmvd/road-sign-detection) 获取这些数据。

为此，首先我们将创建一个名为`Road_Sign_Dataset`的目录来保存我们的数据集。该目录需要与我们刚刚克隆的`YOLOv7`存储库文件夹在同一个文件夹中/这是我们在笔记本中的工作区目录。

```py
mkdir Road_Sign_Dataset
cd Road_Sign_Dataset
```

要从 Kaggle 下载用于渐变笔记本的数据集，首先要获得一个 Kaggle 帐户。接下来，通过转到您的帐户设置创建一个 API 令牌，并将 `kaggle.json` 保存到您的本地机器。将 `kaggle.json` 上传到渐变笔记本。最后，运行下面的代码单元格下载 zip 文件。

```py
pip install kaggle
mkdir ~/.kaggle
mv kaggle.json ~/.kaggle
kaggle datasets download andrewmvd/road-sign-detection 
```

解压缩数据集。

```py
unzip road-sign-detection.zip
```

删除不需要的文件。

```py
rm -r road-sign-detection.zip
```

## 探索数据集

我们在这个例子中使用的数据集相对较小，总共只包含 877 幅图像。推荐的通常值是每类 3000 张图像以上。我们可以对更大的数据集(如 [LISA 数据集](http://cvrr.ucsd.edu/LISA/lisa-traffic-sign-dataset.html))应用用于该数据集的所有相同技术，以充分实现 YOLO 的功能，但我们将在本教程中使用一个小数据集来促进快速原型制作。典型的训练需要不到半个小时，这将允许您快速迭代涉及不同超参数的实验。

数据集包含属于 4 类的路标:

1.  红绿灯
2.  停车标志
3.  限速标志
4.  人行横道标志

![](img/5760649f47f1f37930a573143d81be76.png)

Road Sign Dataset

## 将注释转换为 YOLO 版本 5 的格式

现在我们有了数据集，我们需要将注释转换成 YOLOv7 期望的格式。YOLOv7 希望数据以特定的方式组织，否则它无法解析目录。重新排序我们的数据将确保我们没有问题开始训练。

路标检测数据集的注释都遵循 PASCAL VOC XML 格式。这是一种非常流行的格式，因为在一个表结构中存储多种类型的数据非常简单。因为这是一种流行的格式，所以有许多简单易用的在线转换工具来重新格式化 XML 数据。尽管如此，我们还是提供了代码来展示如何转换其他流行的格式(您可能找不到流行的工具)。

PASCAL VOC 格式将其注释存储在 XML 文件中，其中各种属性由标签描述。让我们看一个示例注释文件。

```py
# Assuming you're in the data folder
cat annotations/road4.xml
```

输出如下所示。

```py
<annotation>
    <folder>images</folder>
    <filename>road4.png</filename>
    <size>
        <width>267</width>
        <height>400</height>
        <depth>3</depth>
    </size>
    <segmented>0</segmented>
    <object>
        <name>trafficlight</name>
        <pose>Unspecified</pose>
        <truncated>0</truncated>
        <occluded>0</occluded>
        <difficult>0</difficult>
        <bndbox>
            <xmin>20</xmin>
            <ymin>109</ymin>
            <xmax>81</xmax>
            <ymax>237</ymax>
        </bndbox>
    </object>
    <object>
        <name>trafficlight</name>
        <pose>Unspecified</pose>
        <truncated>0</truncated>
        <occluded>0</occluded>
        <difficult>0</difficult>
        <bndbox>
            <xmin>116</xmin>
            <ymin>162</ymin>
            <xmax>163</xmax>
            <ymax>272</ymax>
        </bndbox>
    </object>
    <object>
        <name>trafficlight</name>
        <pose>Unspecified</pose>
        <truncated>0</truncated>
        <occluded>0</occluded>
        <difficult>0</difficult>
        <bndbox>
            <xmin>189</xmin>
            <ymin>189</ymin>
            <xmax>233</xmax>
            <ymax>295</ymax>
        </bndbox>
    </object>
</annotation>
```

上面的注释文件描述了一个名为`road4.jpg`的文件。我们可以看到它的尺寸为`267 x 400 x 3`。它还有 3 个`object`标签，每个标签代表 3 个相应的边界框。该类由`name`标签指定，边界框坐标的定位由`bndbox`标签表示。边界框由其左上角(`x_min`、`y_min`)和右下角(`xmax`、`ymax`)的坐标来描述。

#### YOLOv7 注释格式

让我们更仔细地看看注释文件。YOLOv7 希望每个图像都有一个`.txt`文件形式的注释，其中文本文件的每一行都描述了一个边界框。考虑下面的图像。

![](img/f7d6eb9ddc4810f836a13623f7e56fae.png)

图像的注释文件包含上面显示的每个边界框的坐标。这些标签的格式如下所示:

![](img/cba8d51933f597bebe95e41535244f23.png)

我们可以看到，总共有 3 个对象(2 个`person`和一个`tie`)。每条线代表这些对象中的一个。每条线的规格如下。

*   每个对象一行
*   栏目格式为`class`、`x_center`、`y_center`、`width`、`height`。
*   这些框坐标必须标准化为图像的尺寸(即具有 0 到 1 之间的值)
*   类别号是零索引的(从 0 开始)。

接下来，我们将编写一个函数，它接受 VOC 格式的注释，并将它们转换为一种格式，在这种格式下，关于边界框的信息存储在字典中。

```py
# Function to get the data from XML Annotation
def extract_info_from_xml(xml_file):
    root = ET.parse(xml_file).getroot()

    # Initialise the info dict 
    info_dict = {}
    info_dict['bboxes'] = []

    # Parse the XML Tree
    for elem in root:
        # Get the file name 
        if elem.tag == "filename":
            info_dict['filename'] = elem.text

        # Get the image size
        elif elem.tag == "size":
            image_size = []
            for subelem in elem:
                image_size.append(int(subelem.text))

            info_dict['image_size'] = tuple(image_size)

        # Get details of the bounding box 
        elif elem.tag == "object":
            bbox = {}
            for subelem in elem:
                if subelem.tag == "name":
                    bbox["class"] = subelem.text

                elif subelem.tag == "bndbox":
                    for subsubelem in subelem:
                        bbox[subsubelem.tag] = int(subsubelem.text)            
            info_dict['bboxes'].append(bbox)

    return info_dict
```

让我们在一个示例注释文件上尝试这个函数。

```py
print(extract_info_from_xml('annotations/road4.xml'))
```

这将输出:

```py
{'bboxes': [{'class': 'trafficlight', 'xmin': 20, 'ymin': 109, 'xmax': 81, 'ymax': 237}, {'class': 'trafficlight', 'xmin': 116, 'ymin': 162, 'xmax': 163, 'ymax': 272}, {'class': 'trafficlight', 'xmin': 189, 'ymin': 189, 'xmax': 233, 'ymax': 295}], 'filename': 'road4.png', 'image_size': (267, 400, 3)} 
```

这有效地提取了使用 YOLOv7 所需的信息。

接下来，我们将创建一个函数来将这些信息(现在包含在`info_dict`中)转换成 YOLOv7 样式的注释，并将它们写入`txt`文件。如果我们的注释不同于 PASCAL VOC 注释，我们可以编写一个新的函数将它们转换成`info_dict`格式，并使用下面相同的函数将它们转换成 YOLOv7 样式的注释。只要保存了`info-dict`格式，这段代码应该可以工作。

```py
# Dictionary that maps class names to IDs
class_name_to_id_mapping = {"trafficlight": 0,
                           "stop": 1,
                           "speedlimit": 2,
                           "crosswalk": 3}

# Convert the info dict to the required yolo format and write it to disk
def convert_to_yolov5(info_dict):
    print_buffer = []

    # For each bounding box
    for b in info_dict["bboxes"]:
        try:
            class_id = class_name_to_id_mapping[b["class"]]
        except KeyError:
            print("Invalid Class. Must be one from ", class_name_to_id_mapping.keys())

        # Transform the bbox co-ordinates as per the format required by YOLO v5
        b_center_x = (b["xmin"] + b["xmax"]) / 2 
        b_center_y = (b["ymin"] + b["ymax"]) / 2
        b_width    = (b["xmax"] - b["xmin"])
        b_height   = (b["ymax"] - b["ymin"])

        # Normalise the co-ordinates by the dimensions of the image
        image_w, image_h, image_c = info_dict["image_size"]  
        b_center_x /= image_w 
        b_center_y /= image_h 
        b_width    /= image_w 
        b_height   /= image_h 

        #Write the bbox details to the file 
        print_buffer.append("{} {:.3f} {:.3f} {:.3f} {:.3f}".format(class_id, b_center_x, b_center_y, b_width, b_height))

    # Name of the file which we have to save 
    save_file_name = os.path.join("annotations", info_dict["filename"].replace("png", "txt"))

    # Save the annotation to disk
    print("\n".join(print_buffer), file= open(save_file_name, "w"))
```

接下来，我们对每个`xml`文件使用这个函数，将所有的`xml`注释转换成 YOLO 风格的`txt`注释。

