
OpenCV可以通过使用形状、轮廓、颜色或Haar级联代码来检测目标。

示例7.1是一个简单的Python圆形检测代码。它首先从名为`ball.jpeg`的文件读取图像，转换为灰度图，然后使用`cv2.HoughCircles()`函数检测圆形。图像文件`ball.jpeg`再次来自http://www.pexels.com。

```python
#示例7.1 圆形检测
import cv2

img = cv2.imread("ball.jpeg")
width,height,c=img.shape
print(img.shape)

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
gray = cv2.medianBlur(gray, 5)
circles = cv2.HoughCircles(gray,cv2.HOUGH_GRADIENT,1,20,
                          param1=50,param2=30,minRadius=35,maxRadius=50)

for co, i in enumerate(circles[0, :], start=1):
    cv2.circle(img,(int(i[0]),int(i[1])),int(i[2]),(0,255,0),2)
    cv2.circle(img,(int(i[0]),int(i[1])),2,(0,0,255),3)
print("Number of circles detected:", co)
cv2.imshow('Circle Detection',img)
```

图7.1显示了输出。你可以使用`minRadius`和`maxRadius`来控制检测到的圆形数量。

![](img/0af3630b4fb74ae50fd5239700832216_375_0.png)

**图7.1：** 示例7.1程序的输出，检测到两个圆形

### 练习7.1

修改示例7.1的Python程序，尝试不同的图像，并评论检测的准确性。调整`cv2.HoughCircles()`函数的参数，看看它们如何影响结果。

示例7.2是一个简单的Python形状检测代码。它从名为`shapes1.jpeg`的文件读取图像，将其转换为灰度图，使用`cv2.medianBlur()`函数模糊图像，使用`cv2.findContours()`函数检测不同的形状，然后仅选择面积大于10的轮廓。图像文件`shapes1.jpeg`再次来自http://www.pexels.com。

### 示例7.2 OPENCV2.PY程序

```python
#示例7.2 形状检测
import cv2
import numpy as np

img = cv2.imread("shapes1.jpeg")
width,height,c=img.shape
print(img.shape)

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
gray = cv2.medianBlur(gray, 5)
ret, thresh = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)
cnts, _ = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
cnts = np.array(cnts)[[cv2.contourArea(c)>10 for c in cnts]]
```

```python
for c in cnts:
    area = cv2.contourArea(c)
    if area > 10:
        cv2.drawContours(img, [c], -1, (0, 255, 0), 2)
        M = cv2.moments(c)
        if M["m00"] != 0:
            cX = int((M["m10"] / M["m00"]) )
            cY = int((M["m01"] / M["m00"]) )
        # 查找斑点（检测到的轮廓）的中心
        cv2.circle(img, (cX,cY), 2, (255, 255,0), 2)
cv2.imshow("Output", img)
cv2.waitKey(0)
```

图7.2显示了输出。

![](img/0af3630b4fb74ae50fd5239700832216_376_0.png)

**图7.2：** 示例7.2程序的输出，检测到不同的形状

### 练习7.2

修改示例7.2的Python程序，尝试不同的图像，并评论检测的准确性。

示例7.2a是前面Python形状检测代码的一个不同版本。它首先从文件读取图像，转换为灰度图，然后使用`cv2.Canny()`函数查找边缘，使用`cv2.findContours()`函数检测不同的形状，并使用`cv2.drawContours()`函数绘制不同的轮廓。

### 示例7.2A OPENCV2A.PY程序

```python
#示例7.2a 使用OpenCV识别和绘制轮廓
import cv2
import numpy as np

image = cv2.imread('shapes.jpeg')
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

```python
edged = cv2.Canny(gray, 30, 200)

contours, hierarchy = cv2.findContours(edged,
    cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)

print("Number of Contours found = " + str(len(contours)))

# contourIdx=-1 signifies drawing all contours  3: thickness
cv2.drawContours(image=image, contours=contours, contourIdx=-1,
    color=(0, 255, 0), thickness=2, lineType=cv2.LINE_AA)

cv2.imshow('Contours', image)
cv2.waitKey(0)
```

## 练习 7.3

修改示例 7.2a 的 Python 程序，尝试不同的图像并评论检测的准确性。调整 `cv2.Canny()` 函数的参数，观察它们如何影响结果。

示例 7.3 是一个基于颜色的简单 Python 物体检测代码。它使用网络摄像头读取图像，使用跟踪条选择 HSV 值的范围，使用 HSV 范围生成掩码，然后使用掩码遮盖图像的背景。我们剩下的是检测到的物体。你可以使用此程序为你想要的物体选择所需的颜色范围，例如皮肤或手。

## 示例 7.3 OPENCV3.PY 程序

```python
#Example 7.3 Color Detection
import cv2
import numpy as np

def callback(x):
    pass

cap = cv2.VideoCapture(0)
cv2.namedWindow('HSV Color')

# create trackbars for HSV color
cv2.createTrackbar('H0','HSV Color',0,179,callback)
cv2.createTrackbar('H1','HSV Color',179,179,callback)

cv2.createTrackbar('S0','HSV Color',0,255,callback)
cv2.createTrackbar('S1','HSV Color',255,255,callback)

cv2.createTrackbar('V0','HSV Color',0,255,callback)
cv2.createTrackbar('V1','HSV Color',255,255,callback)

while(1):
    ret, frame = cap.read()
    h0 = cv2.getTrackbarPos('H0', 'HSV Color')
    h1 = cv2.getTrackbarPos('H1', 'HSV Color')
    s0 = cv2.getTrackbarPos('S0', 'HSV Color')
    s1 = cv2.getTrackbarPos('S1', 'HSV Color')
    v0 = cv2.getTrackbarPos('V0', 'HSV Color')
    v1 = cv2.getTrackbarPos('V1', 'HSV Color')

    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    cv2.imshow('HSV', hsv)
    lower = np.array([h0, s0, v0])
    higher = np.array([h1, s1, v1])
    mask = cv2.inRange(hsv, lower, higher)
    frame = cv2.bitwise_and(frame, frame, mask=mask)

    cv2.imshow('frame', frame)

    if(cv2.waitKey(1) & 0xFF == ord('q')):
        break
cv2.destroyAllWindows()
cap.release()
```

图 7.3 显示了上述程序的输出，包括掩码图像、HSV 颜色空间中的图像和 HSV 滑块。

![img/0af3630b4fb74ae50fd5239700832216_378_0.png](img/0af3630b4fb74ae50fd5239700832216_378_0.png)

**图 7.3：** 示例 7.3 程序的输出，显示了原始网络摄像头图像（左上）、掩码图像（右上）和 HSV 滑块（下方）

## 练习 7.4

修改示例 7.3 的 Python 程序，使用 `cv2.imshow()` 函数也显示掩码。

示例 7.4 是一个基于 Haar 级联代码的简单 Python 全身检测代码。你可以从 https://github.com/opencv/opencv/tree/master/data/haarcascades 了解更多关于 Haar 级联代码的信息。

## 示例 7.4 OPENCV4.PY 程序

```python
#Example 7.4 Haar Cascade Code Detection
import time
import numpy as np
import cv2
classifier = cv2.CascadeClassifier('haarcascade_fullbody.xml')
cap = cv2.VideoCapture(0)

while cap.isOpened():
    ret, frame = cap.read()
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # Pass frame to the classifier
    bodys = classifier.detectMultiScale(gray, 1.5, 10)

    # Extract bounding boxes for any bodies identified
    for (x,y,w,h) in bodys:
        cv2.rectangle(frame, (x, y), (x+w, y+h), (0, 255, 255), 2)

    cv2.imshow('Body', frame)
    if cv2.waitKey(1) == 13: #13 is the Enter Key
        break
cap.release()
cv2.destroyAllWindows()
```

## 练习 7.5

修改示例 7.4 的 Python 程序，使其能够使用上半身 Haar 级联代码（位于 `haarcascade_upperbody.xml`）来检测上半身。

### 7.2.2 使用 YOLO 进行物体检测

YOLO 是最受欢迎的物体检测库之一。你可以使用 YOLO 检测 20 种不同类别的物体。更多详情，请参阅以下内容：

https://github.com/pjreddie/darknet

示例 7.5 是一个简单的 Python YOLO 程序，适用于 YOLOv3 和 YOLOv4。它修改自这个 GitHub 仓库：https://github.com/iArunava/YOLOv3-Object-Detection-with-OpenCV。它有两个文件：`yolov3.py` 和 `yolo_util.py`。要运行此程序，你还需要从以下链接下载 YOLOv3 权重、CFG 和 COCO 标签文件，并将它们保存到名为 `yolov3-coco` 的子文件夹中：

https://pjreddie.com/media/files/yolov3.weights

https://github.com/pjreddie/darknet/blob/master/cfg/yolov3.cfg

https://github.com/pjreddie/darknet/blob/master/data/coco.names

https://github.com/iArunava/YOLOv3-Object-Detection-with-OpenCV/blob/master/yolov3-coco/coco-labels

这是 `yolov3.py` 程序。

```python
#Example 7.5 YOLOv3 Detection
import numpy as np
import argparse
import cv2 as cv
import subprocess
import time
import os
from yolo_utils import infer_image, show_image
from types import SimpleNamespace

d = {'confidence':0.5,'threshold':0.3,
     'weights':'./yolov3-coco/yolov3.weights',
     'config':'./yolov3-coco/yolov3.cfg',
     'show_time':False}
FLAGS = SimpleNamespace(**d)
cocolabels='./yolov3-coco/coco-labels'
labels = open(cocolabels).read().strip().split('\n')
print(FLAGS)

colors = np.random.randint(0, 255, size=(len(labels), 3), dtype='uint8')
net = cv.dnn.readNetFromDarknet(FLAGS.config, FLAGS.weights)

layer_names = net.getLayerNames()
layer_names = [layer_names[i[0] - 1] for i in net
.getUnconnectedOutLayers()]

vid = cv.VideoCapture(0)

while True:
    _, frame = vid.read()
    #frame = cv.resize(frame, (1280,720), interpolation = cv.INTER_AREA)
    #1920, 1080
    frame = cv.resize(frame, (640,360), interpolation = cv.INTER_AREA)
    height, width = frame.shape[:2]
    frame, boxes, confidences, classids, idxs = infer_image(net,
        layer_names, height, width, frame, colors, labels, FLAGS)
    cv.imshow('webcam', frame)

    if cv.waitKey(1) & 0xFF == ord('q'):
        break
vid.release()
cv.destroyAllWindows()
```

这是 `yolo_utils.py` 程序：
