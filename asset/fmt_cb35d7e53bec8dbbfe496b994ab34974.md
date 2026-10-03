
## 7.8 增强现实

增强现实（AR）和虚拟现实（VR）是当前最热门的两项技术。增强现实意味着将虚拟对象融入真实世界的视频图像中，而虚拟现实意味着用虚拟世界取代真实世界。这通常通过佩戴VR眼镜来实现。

增强现实可用于许多实际应用。其中一个例子是微软的`HoloLens 2`，这是一个令人惊叹的设备，可用于工程、医疗保健等领域。有关更多详细信息，请参阅以下链接：

https://www.microsoft.com/en-us/hololens/

以下链接展示了一个关于增强现实项目的有趣GitHub网站。这是一个关于如何使用`OpenCV`创建增强现实的两部分教程。本教程向你展示如何检测和识别图像中的目标平面，估计单应性，从单应性推导出从目标表面坐标系到目标图像坐标系的变换，最后将3D模型投影到图像中的目标表面并绘制出来。

- https://github.com/juangallostra/augmented-reality
- https://bitesofcode.wordpress.com/2017/09/12/augmented-reality-with-python-and-opencv-part-1/

以下链接展示了另一个使用`OpenCV`实现增强现实的例子。这是来自`LearnOpenCV` GitHub网站的一个名为“在`OpenCV`中使用`AruCo`标记实现增强现实”的项目。本项目向你展示如何使用`AruCo`标记替换图片中的图像，以在画面中显示新的图像或视频。

https://github.com/spmallick/learnopencv/tree/master/Augmented-RealityWithArucoMarkers

`ArUco`标记是由宽黑边框和内部二进制矩阵组成的合成方形标记，该矩阵决定了其标识符（`id`）。有关更多详细信息，请参阅以下链接。

https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html

以下链接展示了来自`PyImageSearch`网站的另一个`OpenCV`增强现实示例。本教程向你展示如何在视频流中执行实时增强现实。

https://www.pyimagesearch.com/2021/01/11/opencv-video-augmented-reality/

## 7.9 总结

本章涵盖了目标检测和图像分割，这两个都是人工智能领域中研究深入的方向。图像分类是指将整幅图像归入不同类别，目标检测是指检测并定位图像中的不同物体，而图像分割则是指将图像划分为不同的区域。

目标检测可以通过检测颜色、形状和轮廓来实现，你可以使用流行的`OpenCV`库来实现这一点。目标检测也可以通过使用预训练的深度学习模型来实现，例如在`COCO`图像数据集上训练的模型。你可以检测多个预定义类别的物体。你也可以在自己的图像数据上重新训练或更新现有的深度学习模型，以检测新的物体，这是一种迁移学习。你可以使用`OpenCV`、`YOLO`、`ImageAI`等工具进行这种迁移学习。

目标跟踪也是一个有趣的领域，你可以从一系列图像（如视频）中检测和跟踪物体。

图像分割包括图像语义分割和图像实例分割。图像语义分割根据内容将图像划分为不同的区域，并将单个类别中的多个物体视为一个整体。而图像实例分割则识别单个物体，并据此将图像划分为不同的区域。

`K-means`聚类是另一种流行的图像分割算法。它用于根据像素数据与不同中心的相似程度将图像划分为不同的区域。同一聚类中的像素数据点比其他聚类中的数据点更为相似。

分水岭算法将图像视为地形图，其中每个点的亮度代表其高度，并找到沿着山脊顶部延伸的线条。然后，分水岭算法利用山脊和山谷来分割图像。

背景去除检测并移除图像的背景。
深度估计从单个或多个二维图像估计深度。
增强现实将计算机生成的图案与实时摄像机图像实时混合。

## 7.10 章节复习题

- Q7.1. 什么是目标检测？
- Q7.2. `R-CNN`、`YOLO`和`SSD`在目标检测中有什么区别？
- Q7.3. 什么是`R-CNN`？
- Q7.4. 什么是`Fast R-CNN`？
- Q7.5. 什么是`Faster R-CNN`？
- Q7.6. 什么是`Mask R-CNN`？
- Q7.7. 什么是`YOLO`？
- Q7.8. 什么是`SSD`？
- Q7.9. 什么是`Haar`级联代码？
- Q7.10. 什么是`COCO`数据集？
- Q7.11. 什么是基于迁移学习的目标检测？
- Q7.12. 什么是目标跟踪？
- Q7.13. 什么是图像语义分割，什么是图像实例分割？
- Q7.14. 什么是`K-means`聚类图像分割？
- Q7.15. 什么是分水岭图像分割？
- Q7.16. 什么是图像背景去除？
- Q7.17. 什么是图像深度估计？
- Q7.18. 什么是增强现实？

# 第8章

## 姿态检测

> “软件正在吞噬世界，但人工智能将吞噬软件。”
—黄仁勋（英伟达联合创始人兼首席执行官）

## 章节大纲

- 8.1. 引言
- 8.2. 手势检测
- 8.3. 手语检测
- 8.4. 身体姿态检测
- 8.5. 人体活动识别
- 8.6. 总结
- 8.7. 章节复习题

## 8.1 引言

姿态检测，也称为*人体姿态检测*或*人体姿态估计*，是过去几十年来计算机视觉领域关注的热门研究课题。姿态检测的关键在于检测和定位图像或视频中的人体关节，也称为*关键点*，例如头部、颈部、肩部、臀部、肘部、手腕、膝盖、脚踝等。姿态估计问题通常被称为*透视n点问题*，其目标是使用校准的相机找到物体的姿态，并找到物体上`n`个三维点的位置及其在图像中对应的二维投影。

通过姿态检测，你可以做很多很酷的事情，例如识别人的活动、在线教学（运动、锻炼、瑜伽）和游戏。在2020年COVID-19大流行期间，使用姿态检测帮助人们在线学习瑜伽的瑜伽应用程序兴起。

在本章中，我们将首先向你展示如何检测和识别手势，以及相关的手语。然后我们将介绍身体姿态检测，最后是人体活动识别（HAR）。

以下是一些姿态检测数据集和挑战：

- `COCO`关键点挑战
  https://cocodataset.org/#keypoints-2020
- `MPII`人体姿态数据集
  http://human-pose.mpi-inf.mpg.de/
- `VGG`姿态数据集
  https://www.robots.ox.ac.uk/~vgg/data/pose_evaluation/
- 剑桥-帝国理工`APE`（动作-姿态-估计）数据集
  https://labicvl.github.io/APE.html

有关人体姿态检测的更多信息，请参阅以下链接：

https://learnopencv.com/tag/human-pose-estimation/
https://learnopencv.com/deep-learning-based-human-pose-estimation-using-opencv-cpp-python/
https://github.com/garyzhao/SemGCN
https://docs.openvinotoolkit.org/latest/omz_demos_python_demos_human_pose_estimation_3d_demo_README.html

## 8.2 手势检测

手势检测是人机交互中最流行的解决方案之一。它在视频游戏、医疗、无障碍支持等领域得到了广泛应用。它也在智能手机、平板电脑和笔记本电脑等设备上流行起来。在本节中，我们将介绍如何使用`OpenCV`库和`TensorFlow.js`库进行手势检测。

### 8.2.1 OpenCV

以下展示了使用`OpenCV`进行手势检测的示例。这是一个分为两部分的教程。在第1部分中，它基本上通过减去背景来识别手，因此需要一个简单、纯色的背景。它还要求手位于摄像头的特定区域。

https://github.com/Gogul09/gesture-recognition

示例8.1展示了第1部分中可以将手从背景中分离出来的`segment.py`代码（https://github.com/Gogul09/gesture-recognition/blob/master/segment.py），并进行了少量修改。

```python
# Example 8.1 segment.py

# https://github.com/Gogul09/gesture-recognition/blob/master/segment.py

# With minor modifications.

#----------------------------------------------------

# SEGMENT HAND REGION FROM A VIDEO SEQUENCE

#----------------------------------------------------

# organize imports

import cv2

import imutils

import numpy as np

# global variables

bg = None

#----------------------------------------------------

# To find the running average over the background

#----------------------------------------------------

def run_avg(image, aWeight):

    global bg

    # initialize the background

    if bg is None:

        bg = image.copy().astype("float")

        return

    # compute weighted average, accumulate it and update the background

    cv2.accumulateWeighted(image, bg, aWeight)

#----------------------------------------------------

# To segment the region of hand in the image

#----------------------------------------------------

def segment(image, threshold=25):

    global bg

    # find the absolute difference between background and current frame

    diff = cv2.absdiff(bg.astype("uint8"), image)

    # threshold the diff image so that we get the foreground

    thresholded = cv2.threshold(diff, threshold, 255, cv2.THRESH_BINARY)[1]

    # get the contours in the thresholded image

    #(_, cnts, _) = cv2.findContours(thresholded.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    (cnts, _) = cv2.findContours(thresholded.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    # return None, if no contours detected

    if len(cnts) == 0:

        return

    else:

        # based on contour area, get the maximum contour which is the hand

        segmented = max(cnts, key=cv2.contourArea)

        return (thresholded, segmented)

#------------------

# MAIN FUNCTION

#------------------

if __name__ == "__main__":

    # initialize weight for running average

    aWeight = 0.5

    # get the reference to the webcam

    camera = cv2.VideoCapture(0)

    # region of interest (ROI) coordinates

    #top, right, bottom, left = 10, 350, 225, 590

    top, right, bottom, left = 10, 10, 250, 300

    # initialize num of frames

    num_frames = 0

    # keep looping, until interrupted

    while(True):

        # get the current frame

        (grabbed, frame) = camera.read()

        # resize the frame

        frame = imutils.resize(frame, width=700)

        # flip the frame so that it is not the mirror view

        frame = cv2.flip(frame, 1)

        # clone the frame

        clone = frame.copy()

        # get the height and width of the frame

        (height, width) = frame.shape[:2]

        # get the ROI

        roi = frame[top:bottom, right:left]

        # convert the roi to grayscale and blur it

        gray = cv2.cvtColor(roi, cv2.COLOR_BGR2GRAY)

        gray = cv2.GaussianBlur(gray, (9, 9), 0)

        # to get the background, keep looking till a threshold is reached

        # so that our running average model gets calibrated

        if num_frames < 30:

            run_avg(gray, aWeight)

        else:

            # segment the hand region

            hand = segment(gray)

            # check whether hand region is segmented

            if hand is not None:

                # if yes, unpack the thresholded image and

                # segmented region

                (thresholded, segmented) = hand

                # draw the segmented region and display the frame

                cv2.drawContours(clone, [segmented + (right, top)], -1, (0, 0, 255))

                cv2.imshow("Thresholded", thresholded)

            # draw the segmented hand

            cv2.rectangle(clone, (left, top), (right, bottom), (0,255,0), 2)

            # increment the number of frames

            num_frames += 1

            # display the frame with segmented hand

            cv2.imshow("Video Feed", clone)

            # observe the keypress by the user

            keypress = cv2.waitKey(1) & 0xFF

            # if the user pressed "q", then stop looping

            if keypress == ord("q"):

                break

# free up memory

camera.release()

cv2.destroyAllWindows()
```

图 8.1 展示了教程第一部分中`segment.py`代码的输出，该代码演示了如何从图像中提取手部。

![](img/0af3630b4fb74ae50fd5239700832216_471_0.png)

**图 8.1：** 手势识别项目教程第一部分中`segment.py`代码的输出

在第二部分教程中，我们识别并计算手指的数量。示例 8.2 展示了第二部分中可以识别并计算手指数量的`recognize.py`代码（https://github.com/Gogul09/gesture-recognition/blob/master/recognize.py），并进行了少量修改。

```python
# 示例 8.2

# https://github.com/Gogul09/gesture-recognition/blob/master/recognize.py

# 进行了少量修改。

#--------------------------------------------------------------

# 从视频序列中分割、识别并计数手指

#--------------------------------------------------------------

# 组织导入

import cv2

import imutils

import numpy as np

from sklearn.metrics import pairwise

# 全局变量

bg = None

#-----------------------------------------------------------------------

# 查找背景的运行平均值

#-----------------------------------------------------------------------

def run_avg(image, accumWeight):

    global bg

    # 初始化背景

    if bg is None:
