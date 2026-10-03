
图 7.17 展示了上述程序的两个示例输出，包括检测到的 A4 纸掩码、以像素为单位的 A4 纸宽度和高度，以及计算出的 A4 纸到网络摄像头的距离（以毫米为单位）。

![](img/0af3630b4fb74ae50fd5239700832216_414_0.png)

**图 7.17：** 检测到的 A4 纸掩码（左），以像素为单位的 A4 纸宽度和高度，以及计算出的 A4 纸到网络摄像头的距离（以毫米为单位）（右）

#### 练习 7.22

修改前面的两个程序，使其能够处理圆形物体。运行程序并评论结果。

你可以从以下网站找到更多关于检测物体尺寸、距离和相机焦距的详细信息：

- http://emaraic.com/blog/distance-measurement
- https://www.pyimagesearch.com/2015/01/19/find-distance-camera-objectmarker-using-python-opencv/
- https://www.pyimagesearch.com/2016/04/04/measuring-distance-between-objects-in-an-image-with-opencv/

## 第7章 ■ 目标检测与图像分割 389

![](img/0af3630b4fb74ae50fd5239700832216_420_0.png)

图7.19：通过网络摄像头进行多目标跟踪。选择了两个高尔夫球（顶部和中部）并进行了跟踪（底部）。

## 示例7.19 YOLOV4 DEEPSORT.IPYNB程序

```
# Example 7.19 YOLOv4_DeepSORT on Google Colab

#https://github.com/theAIGuysCode/yolov4-deepsort

#!git clone https://github.com/theAIGuysCode/yolov4-deepsort

!git clone https://github.com/PerryXiao2015/yolov4-deepsort

# TensorFlow GPU

!pip install -r requirements-gpu.txt

!curl -L "https://drive.google.com/u/0/uc?export=download&confirm=T6-x&id=1cewMfusmpjYWbrnuJRuKhPMwRe_b9PaT" > yolov4.weights

!mv yolov4.weights /content/yolov4-deepsort/data/

# Convert darknet weights to tensorflow model

!python save_model.py --model yolov4

# Run yolov4 deep sort object tracker on video

!python object_tracker.py --video ./data/video/car.mp4 --output ./outputs/car.avi --model yolov4

# Run yolov4 deep sort object tracker on webcam (set video flag to 0)

#!python object_tracker.py --video 0 --output ./outputs/webcam.avi --model yolov4

!wget https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v4_pre/yolov4-tiny.weights

!mv yolov4-tiny.weights /content/yolov4-deepsort/data/

import os

os.environ["CUDA_VISIBLE_DEVICES"] = "1"

from google.colab.patches import cv2_imshow

#cv2_imshow(img)

# save yolov4-tiny model

!python save_model.py --weights ./data/yolov4-tiny.weights --output ./checkpoints/yolov4-tiny-416 --model yolov4 --tiny

# Run yolov4-tiny object tracker

!python object_tracker.py --weights ./checkpoints/yolov4-tiny-416 --model yolov4 --video ./data/video/cars.mp4 --output ./outputs/cartiny.avi --tiny
```

图7.20展示了上述程序的视频跟踪结果输出。如你所见，它可以识别并跟踪不同的汽车；从每个汽车框中心延伸出的跟踪尾迹显示了汽车在画面内的相对运动。

![](img/0af3630b4fb74ae50fd5239700832216_422_0.png)

图7.20：YOLOv4-DeepSORT项目的视频跟踪结果
(来源：https://colab.research.google.com/drive/1EnaiYUrH-M8ZDKJPCX_D7_9tNziPICf0)

## 练习7.24

根据前面的信息，尝试在你自己的视频上运行DeepSORT项目程序。评论结果。

### 7.4.3 使用Gluon进行目标跟踪

你也可以使用Gluon库进行目标跟踪；更多信息请参见以下链接。

```
https://cv.gluon.ai/build/examples_tracking/index.html
```

### 7.5 图像分割

图像分割对许多应用都很重要。图像分割可分为图像语义分割和图像实例分割。*图像语义分割*是找出每个像素属于哪个物体类别。*图像实例分割*与图像语义分割类似，但更进一步；它不仅识别每个像素属于哪个物体类别，还识别每个像素属于哪个物体实例。

图7.21展示了图像语义分割和图像实例分割之间的区别。

![](img/0af3630b4fb74ae50fd5239700832216_423_0.png)

当应用语义分割时，所有的梨都属于同一类别，因此被着以相同的颜色。在实例分割中，它更进一步；不同的梨属于不同的实例，因此被着以不同的颜色。

### 7.5.1 图像语义分割与图像实例分割

本节涵盖用于图像语义分割和图像实例分割的不同工具。

### PexelLib

PexelLib是一个Python库，可以执行目标检测、图像语义分割和图像实例分割；参见 https://github.com/ayoolaolafenwa/PixelLib。

示例7.20是一个图像语义分割示例。你需要从 https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.1/deeplabv3_xception_tf_dim_ordering_tf_kernels.h5 下载DeepLab V3 Xception模型库。

```python
#Example 7.20 Pixellib Semantic Segmentation

#pip install pixellib

import pixellib

from pixellib.semantic import semantic_segmentation

import cv2

segment_image = semantic_segmentation()

segment_image.load_pascalvoc_model("deeplabv3_xception_tf_dim_ordering_tf_kernels.h5")

f = "city0.jpeg"

segment_image.segmentAsPascalvoc(f, output_image_name = "output.jpg",

overlay = True)

image = cv2.imread(f)

cv2.imshow("Original", image)

output = cv2.imread("output.jpg")

cv2.imshow("Semantic Segment", output)
```

## 练习7.25

修改前面的程序，尝试不同的图像。运行程序并评论结果。

你也可以在网络摄像头或视频文件上应用语义分割，如示例7.21所示。如你所见，在网络摄像头和视频上应用语义分割相当慢。

## 示例7.21 PIXELLIB SEMANTIC WEBCAM.PY程序

```python
#Example 7.21 Pixellib Semantic Segmentation - Webcam Feed

#Model download

#https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.1/deeplabv3_xception_tf_dim_ordering_tf_kernels.h5

import pixellib

from pixellib.semantic import semantic_segmentation

import cv2

capture = cv2.VideoCapture(0)

segment_video = semantic_segmentation()

segment_video.load_pascalvoc_model("deeplabv3_xception_tf_dim_ordering_tf_kernels.h5")

#Webcam

segment_video.process_camera_pascalvoc(capture, overlay = True,

frames_per_second= 15, output_video_name="output_video.mp4", show_

frames= True,frame_name= "frame", check_fps = True)

#Video

#segment_video.process_video("cityscene.mp4", show_bboxes = True,

frames_per_second= 15, output_video_name="output_video.mp4")
```

## 练习7.26

修改前面的程序，先尝试在网络摄像头运行；然后尝试在视频文件上运行。运行程序并评论结果。

示例7.22展示了前面网络摄像头示例的一个不同版本。在这个示例中，它从网络摄像头逐帧处理，将结果保存到文件中。然后加载文件并显示文件。正如你将看到的，这种方法甚至更慢。

## 示例7.22 PIXELLIB SEMANTIC WEBCAM 2.PY程序

```python
import pixellib

from pixellib.semantic import semantic_segmentation

import cv2

segment_frame = semantic_segmentation()

segment_frame.load_pascalvoc_model("deeplabv3_xception_tf_dim_ordering_tf_kernels.h5")

cap = cv2.VideoCapture(0)

count = 0

while True:

    ret, frame = cap.read()

    outfile = str(count) + ".jpg"

    segment_frame.segmentFrameAsPascalvoc(frame, output_frame_name=outfile, overlay = True)

    image = cv2.imread(outfile)

    cv2.imshow("Semantic Segmentation",image)

    count = count + 1

    k = cv2.waitKey(1) & 0xff

    if k == 27 :

        break

cap.release()

cv2.destroyAllWindows()
```

示例7.23是一个使用PixelLib的图像实例分割示例。

## 示例7.23 PIXELLIB INSTANCE SEGMENT.PY程序

```python
#Example 7.23 Pixellib Instance Segment

#pip install pixellib

import pixellib

from pixellib.instance import instance_segmentation

import cv2

segment_frame = instance_segmentation()

segment_frame.load_model("mask_rcnn_coco.h5")

image = cv2.imread("strawberrys2.jpeg")

cv2.imshow("Original", image)

segmask, output =segment_frame.segmentFrame(image)

cv2.imshow("Instance Segment", output)
```

示例7.24是前面图像实例分割示例的网络摄像头版本。

## 示例7.24 PIXELLIB INSTANCE WEBCAM.PY程序

```python
#Example 7.24 Pixellib Instance Webcam Feed

import time

import pixellib

from pixellib.instance import instance_segmentation

import cv2

segment_frame = instance_segmentation()

segment_frame.load_model("mask_rcnn_coco.h5")

capture = cv2.VideoCapture(0)

while True:

    start = time.time()

    ret, frame = capture.read()

    segmask, output =segment_frame.segmentFrame(frame)

    # Display result

    cv2.imshow("Webcam", output)

    # Exit if ESC pressed

    k = cv2.waitKey(1) & 0xff

    if k == 27 :

        break

    end = time.time()

    print(f"Inference Time: {end-start:.2f}seconds")
```

## 练习7.27

修改前面的程序，尝试不同的实例分割模型。运行程序并评论结果。

PixelLib 的主要优势之一是其简洁性。你只需使用 PixelLib 编写七行代码，就能构建自己的自定义训练目标检测器；详情请参阅以下链接。

```
https://github.com/ayoolaolafenwa/PixelLib#Custom-Training-with-7-Lines-of-Code
```

## Detectron2

Facebook 的 Detectron2 是另一个流行的图像分割库。Detectron2 基于 PyTorch 框架。它还提供了一个 Google Colab 笔记本文件供你尝试；详情请参阅以下链接。

```
https://github.com/facebookresearch/detectron2

https://colab.research.google.com/drive/16jcaJoc6bCFAQ96jDe2HwtXj7BMD_-m5
```

## Gluon CV

另一个强大的深度学习框架是 Gluon CV，它可以执行一系列任务，包括图像分割和目标检测。Gluon 的 GitHub 网站请参阅以下链接。

```
https://github.com/gluon-api/gluon-api
```

以下链接展示了 Gluon 在 Mxnet 上的文档站点。

```
https://gluon.mxnet.io/
```

以下链接展示了 Gluon 在语义分割方面的示例。

```
https://cv.gluon.ai/build/examples_segmentation/index.html
```

以下链接展示了 Gluon 在实例分割方面的示例。

```
https://cv.gluon.ai/build/examples_instance/index.html
```

Gluon 还发布了一本名为 *Dive into Deep Learning* 的开源教科书，涵盖了深度学习的各个方面；详情请参阅以下网站。

```
https://d2l.ai/
```

### 7.5.2 K-means 聚类图像分割

K-means 聚类是另一种流行的图像分割技术。它通过最小化所有点与聚类中心之间的平方距离之和，将图像像素分组到不同的簇中。

示例 7.25 展示了使用 K-means 聚类进行图像分割的一些简单代码。

## 示例 7.25 THE KMEANS_IMAGE.PY 程序

```
#示例 7.25 用于图像分割的 K-means 聚类

import numpy as np

import matplotlib.pyplot as plt

import cv2

# 加载图像并更改 RGB 颜色

image = cv2.imread('strawberry.jpeg')

cv2.imshow('Original',image)

image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
```
