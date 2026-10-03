
# 图像特征提取与匹配

> **注意**：本内容涉及专利技术，不可用于商业用途。

## 环境准备

安装所需依赖：

```
pip install opencv-contrib-python==3.4.2.16
pip install opencv-python==3.4.2.16
```

## SURF 特征

### 使用 OpenCV 实现 SURF 特征

```python
import numpy as np
import cv2
from matplotlib import pyplot as plt

img = cv2.imread("imgs/chapter9/indoor.jpg", 1)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

surf = cv2.xfeatures2d.SURF_create(1000)
keypoints, descriptors = surf.detectAndCompute(gray, None)

for i in keypoints:
    x, y = int(i.pt[0]), int(i.pt[1])
    cv2.circle(img, (x, y), 5, (0, 125, 125), -1)

plt.figure(figsize=(8, 8))
plt.imshow(img[:, :, ::-1])
plt.show()
```

![](img/e557ae87cf977fd47c7c48b8c15983ec.png)

## BRIEF 特征

### 简要特征

*   二元鲁棒独立基本特征。
*   在许多情况下，在速度和识别率方面优于 SURF 和 SIFT 等其他快速描述符。

### 步伐

*   使用高斯核的图像平滑。
*   转换成二进制特征向量。

### 使用 OpenCV 实现 BRIEF 特性

```python
import numpy as np
import cv2
from matplotlib import pyplot as plt

img = cv2.imread("imgs/chapter9/indoor.jpg", 1)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Initiate FAST detector
star = cv2.xfeatures2d.StarDetector_create()
kp = star.detect(gray, None)

brief = cv2.xfeatures2d.BriefDescriptorExtractor_create()
keypoints, descriptors = brief.compute(gray, kp)

for i in keypoints:
    x, y = int(i.pt[0]), int(i.pt[1])
    cv2.circle(img, (x, y), 5, (0, 125, 125), -1)

plt.figure(figsize=(8, 8))
plt.imshow(img[:, :, ::-1])
plt.show()
```

![](img/7c5336588e7ca2e110ec9d0efe589291.png)

## BRISK 特征

二元鲁棒独立基本特征。

### 由三部分组成

*   采样模式：描述符周围的采样点

![](img/3d578e02631fc27b894f70209e80c626.png)

*   方向补偿：一些关键点和旋转方向的机制。
*   采样对：构建最终描述符时要比较哪些对。

```python
import numpy as np
import cv2
from matplotlib import pyplot as plt

img = cv2.imread("imgs/chapter9/indoor.jpg", 1)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

brisk = cv2.BRISK_create()
keypoints, descriptors = brisk.detectAndCompute(gray, None)

for i in keypoints:
    x, y = int(i.pt[0]), int(i.pt[1])
    cv2.circle(img, (x, y), 5, (0, 125, 125), -1)

plt.figure(figsize=(8, 8))
plt.imshow(img[:, :, ::-1])
plt.show()
```

![](img/afade48bae754177221d95ceb14b5064.png)

## KAZE 和 AKAZE 特征

### 使用 OpenCV 的 KAZE 特性

```python
import numpy as np
import cv2
from matplotlib import pyplot as plt

img = cv2.imread("imgs/chapter9/indoor.jpg", 1)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

kaze = cv2.KAZE_create()
keypoints, descriptors = kaze.detectAndCompute(gray, None)

for i in keypoints:
    x, y = int(i.pt[0]), int(i.pt[1])
    cv2.circle(img, (x, y), 5, (0, 125, 125), -1)

plt.figure(figsize=(8, 8))
plt.imshow(img[:, :, ::-1])
plt.show()
```

![](img/b8264ea9079c378b50274cd66a68e3ad.png)

### 使用 OpenCV 的 AKAZE 特性

```python
import numpy as np
import cv2
from matplotlib import pyplot as plt

img = cv2.imread("imgs/chapter9/indoor.jpg", 1)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

akaze = cv2.AKAZE_create()
keypoints, descriptors = akaze.detectAndCompute(gray, None)

for i in keypoints:
    x, y = int(i.pt[0]), int(i.pt[1])
    cv2.circle(img, (x, y), 5, (0, 125, 125), -1)

plt.figure(figsize=(8, 8))
plt.imshow(img[:, :, ::-1])
plt.show()
```

![](img/7ab908814c7b15d5e6fdaf29889cf44c.png)

## ORB 特征

面向快速和健壮的简要特征。

### 使用 OpenCV 的 ORB 特性

```python
import numpy as np
import cv2
from matplotlib import pyplot as plt

img = cv2.imread("imgs/chapter9/indoor.jpg", 1)
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

orb = cv2.ORB_create(500)
keypoints, descriptors = orb.detectAndCompute(gray, None)

for i in keypoints:
    x, y = int(i.pt[0]), int(i.pt[1])
    cv2.circle(img, (x, y), 5, (0, 125, 125), -1)

plt.figure(figsize=(8, 8))
plt.imshow(img[:, :, ::-1])
plt.show()
```

![](img/34ebe1e6a1a68b0bdf349e700989b567.png)

# 特征匹配

*   这样做是为了识别多幅图像中的相似特征。
*   用于对象检测。

## 方法

1. **蛮力匹配**：将图像 1 中的每个特征与图像 2 中的每个特征进行匹配。

2. **FLANN 基础匹配**：
   *   近似最近邻的快速库。
   *   它包含一组针对大型数据集中的快速最近邻搜索和高维特征优化的算法。

## 使用 OpenCV 进行特征匹配

### 使用 Brute-Force 匹配

```python
'''
Using Brute-Force matching
'''
import numpy as np
import cv2
from matplotlib import pyplot as plt

orb = cv2.ORB_create(500)

img1 = cv2.imread("imgs/chapter9/indoor_lamp.jpg", 1)
img1 = cv2.resize(img1, (256, 256))
gray1 = cv2.cvtColor(img1, cv2.COLOR_BGR2GRAY)

img2 = cv2.imread("imgs/chapter9/indoor.jpg", 1)
img2 = cv2.resize(img2, (640, 480))
gray2 = cv2.cvtColor(img2, cv2.COLOR_BGR2GRAY)

# find the keypoints and descriptors with SIFT
kp1, des1 = orb.detectAndCompute(img1, None)
kp2, des2 = orb.detectAndCompute(img2, None)

# BFMatcher with default params
bf = cv2.BFMatcher()
matches = bf.knnMatch(des1, des2, k=2)

# Apply ratio test
good = []
for m, n in matches:
    if m.distance < 0.75 * n.distance:
        good.append([m])

# cv.drawMatchesKnn expects list of lists as matches.
img3 = cv2.drawMatchesKnn(img1, kp1, img2, kp2, good, None, flags=cv2.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)

plt.figure(figsize=(15, 15))
plt.imshow(img3[:, :, ::-1])
plt.show()
```

![](img/e67358034e5bef191ed5ce48ef515b4e.png)

### 使用 OpenCV 的 FLANN 匹配器

```python
'''
Using Flann-based matching on ORB features
'''
import numpy as np
import cv2
from matplotlib import pyplot as plt
import imutils

orb = cv2.ORB_create(500)

img1 = cv2.imread("imgs/chapter9/indoor_lamp.jpg", 1)
img1 = cv2.resize(img1, (256, 256))
gray1 = cv2.cvtColor(img1, cv2.COLOR_BGR2GRAY)

img2 = cv2.imread("imgs/chapter9/indoor.jpg", 1)
img2 = cv2.resize(img2, (640, 480))
gray2 = cv2.cvtColor(img2, cv2.COLOR_BGR2GRAY)

# find the keypoints and descriptors with SIFT
kp1, des1 = orb.detectAndCompute(img1, None)
kp2, des2 = orb.detectAndCompute(img2, None)

# FLANN parameters
FLANN_INDEX_LSH = 6
index_params = dict(algorithm=FLANN_INDEX_LSH,
                    table_number=6,   # 12
                    key_size=12,      # 20
                    multi_probe_level=1)  # 2
search_params = dict(checks=50)   # or pass empty dictionary
flann = cv2.FlannBasedMatcher(index_params, search_params)
matches = flann.knnMatch(des1, des2, k=2)

# Need to draw only good matches, so create a mask
matchesMask = [[0, 0] for i in range(len(matches))]

# ratio test as per Lowe's paper
for i, (m, n) in enumerate(matches):
    if m.distance < 0.7 * n.distance:
        matchesMask[i] = [1, 0]

draw_params = dict(matchColor=(0, 255, 0),
                   singlePointColor=(255, 0, 0),
                   matchesMask=matchesMask,
                   flags=cv2.DrawMatchesFlags_DEFAULT)
img3 = cv2.drawMatchesKnn(img1, kp1, img2, kp2, matches, None, **draw_params)

plt.figure(figsize=(15, 15))
plt.imshow(img3[:, :, ::-1])
plt.show()
```

![](img/adb05daf12df2c776a87f9c12edf6826.png)

# 图像拼接

*   图像拼接或照片拼接是将多个具有重叠视野的照片图像组合起来以产生分段全景或高分辨率图像的过程。

![](img/3c7011b3600ae65791b26d9f530702b6.png)

## 使用 OpenCV 的图像拼接

```python
from matplotlib import pyplot as plt
%matplotlib inline
import cv2
import numpy as np
import argparse
import sys

modes = (cv2.Stitcher_PANORAMA, cv2.Stitcher_SCANS)

# read input images
imgs = [cv2.imread("imgs/chapter9/left.jpeg", 1), cv2.imread("imgs/chapter9/right.jpeg", 1)]

stitcher = cv2.Stitcher.create(cv2.Stitcher_PANORAMA)
status, pano = stitcher.stitch(imgs)

f = plt.figure(figsize=(15, 15))
f.add_subplot(1, 2, 1).set_title('Left Image')
plt.imshow(imgs[0][:, :, ::-1])
f.add_subplot(1, 2, 2).set_title('Right Image')
plt.imshow(imgs[1][:, :, ::-1])
plt.show()
```

![](img/98e18c8d9daec677ccdad8e543c115a8.png)

```python
plt.figure(figsize=(15, 15))
plt.imshow(pano[:, :, ::-1])
plt.show()
```

![](img/ebb697867544d533bb32ec6ac5313d35.png)

你可以在 [Github](https://github.com/Tessellate-Imaging/monk_v1/blob/master/study_roadmaps/3_image_processing_deep_learning_roadmap/1_image_processing_basics/9)%20Features%20in%20Images.ipynb) 上找到完整的 jupyter 笔记本。
