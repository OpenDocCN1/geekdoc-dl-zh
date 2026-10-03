
`fig, axes = plt.subplots(ncols=3, figsize=(9, 3), sharex=True, sharey=True)`

`ax = axes.ravel()`

`ax[0].imshow(image_rgb, cmap=plt.cm.gray)`

`ax[0].set_title('Overlapping objects')`

`ax[1].imshow(-distance, cmap=plt.cm.gray)`

`ax[1].set_title('Distances')`

`ax[2].imshow(labels, cmap=plt.cm.nipy_spectral)`

`ax[2].set_title('Separated objects')`

`for a in ax:`

`    a.set_axis_off()`

`fig.tight_layout()`

`plt.show()`

```
![](img/0af3630b4fb74ae50fd5239700832216_437_0.png)
```

图 7.28：`plot_watershed.ipynb` 文件的 Google Colab 输出

图 7.28 展示了 `plot_watershed.ipynb` 文件的 Google Colab 输出。

示例 7.30 是一个使用 PoreSpy 库 (https://github.com/PMEAL/porespy) 中的 SNOW 滤波器进行的简单分水岭图像分割。PoreSpy 是一个流行的库，用于从多孔材料的 3D 图像中提取信息。

### 示例 7.30 PORESPY SNOW.PY 程序

```python
#Example 7.30 Image segmentation by using SNOW filter from Porespy
#https://www.researchgate.net/post/Watershed-segmentation-implementation-using-scikit-image
#pip install porespy

import porespy as ps
import os
import matplotlib.pyplot as plt
import cv2
import numpy as np

# Import image
file="blueberrys.jpeg"
gray= cv2.imread(file,0)
plt.imshow(gray)
plt.show()

#ret,thresh = cv2.threshold(gray,164,255,cv2.THRESH_BINARY)
thresh = cv2.adaptiveThreshold(gray,255,cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY,11,2)
#cv2.imshow('Thresh',thresh)
plt.imshow(thresh)
plt.show()

# Perform SNOW on Binarized image
watershed = ps.filters.snow_partitioning(thresh > 0, randomize=True,
                                        return_all=True)

# Display and Load
plt.imshow(watershed.regions)
plt.show()
```

图 7.29 展示了使用 SNOW 滤波器进行分水岭分割的输出。

## 7.6 背景移除

在 2020 年的 COVID-19 大流行期间，许多人被迫在家工作。Zoom、Microsoft Teams、WebEx、Google Meet 等在线会议工具因此变得流行起来。在线会议软件的功能之一是能够设置背景。在本节中，我们将向您展示如何使用 Python 移除背景和设置背景。

### 7.6.1 使用 OpenCV 进行背景移除

示例 7.31 展示了一些使用 OpenCV 进行背景减除的简单代码。OpenCV 提供了三种不同的背景减除器；您可以尝试看看哪一种适用于您的视频。参见图 7.30。

## 406 第三部分 ■ AI 应用

```
![](img/0af3630b4fb74ae50fd5239700832216_439_0.png)
![](img/0af3630b4fb74ae50fd5239700832216_439_1.png)
![](img/0af3630b4fb74ae50fd5239700832216_439_2.png)
```

图 7.29：使用 SNOW 滤波器进行分水岭分割的输出。顶部是原始灰度图像，中间是对应的阈值图像，底部是分割后的图像。

## 示例 7.31 BACKGROUNDSUBTRACTIONOPENCV.PY 程序

```python
#Example 7.31 OpenCV Background Subtractor
# importing libraries
import numpy as np
import cv2

# creating background subtractor object
fgbg = cv2.bgsegm.createBackgroundSubtractorMOG();
#fgbg = cv2.createBackgroundSubtractorMOG2();
#fgbg = cv2.bgsegm.createBackgroundSubtractorGMG();
#cap = cv2.VideoCapture(0);
cap = cv2.VideoCapture('vtest.avi')

while(1):
    # read frames
    ret, img = cap.read();
    fgmask = fgbg.apply(img);
    output = cv2.bitwise_and(img, img, mask=fgmask)
    cv2.imshow("Video", output)
    k = cv2.waitKey(30) & 0xff;
    if k == 27:
        break;
cap.release();
cv2.destroyAllWindows();
```

## 练习 7.31

修改前面的程序，尝试不同的背景移除方法，并尝试不同的图像。运行程序并评论结果。

移除视频背景后，您还可以添加新的背景。示例 7.32 是前面代码的修订版本；它从图像文件读取背景并将其设置为视频背景。参见图 7.31。

## 408 第三部分 ■ AI 应用

```
![](img/0af3630b4fb74ae50fd5239700832216_441_0.png)
![](img/0af3630b4fb74ae50fd5239700832216_441_1.png)
```

**图 7.30：** 背景减除程序的输出。顶部是原始视频，底部是移除背景后的视频。

## 示例 7.32 BACKGROUNDSUBTRACTIONOPENCV1.PY 程序

```python
#Example 7.32 OpenCV Background Subtractor
# importing libraries
import numpy as np
import cv2

# creating background subtractor object
fgbg = cv2.bgsegm.createBackgroundSubtractorMOG();
#fgbg = cv2.createBackgroundSubtractorMOG2();
#fgbg = cv2.bgsegm.createBackgroundSubtractorGMG();
# Kernel for denoise
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3, 3));
#cap = cv2.VideoCapture(0);
cap = cv2.VideoCapture('vtest.avi')
bg=cv2.imread("londoneye.jpg")

while(1):
    # read frames
    ret, img = cap.read();
    fgmask = fgbg.apply(img);
    fgmask = cv2.morphologyEx(fgmask, cv2.MORPH_OPEN, kernel);
    output = cv2.bitwise_and(img, img, mask=fgmask)
    #Change the background========================================
    height,width,depth = output.shape
    dim = (width, height)
    bg = cv2.resize(bg, dim, interpolation = cv2.INTER_AREA)
    fgmask1a = cv2.bitwise_not(fgmask)
    bg2 = cv2.bitwise_and(bg, bg, mask=fgmask1a)
    output = cv2.add(output,bg2)
    cv2.imshow("Video", output)
    k = cv2.waitKey(30) & 0xff;
    if k == 27:
        break;
cap.release();
cv2.destroyAllWindows();
```

示例 7.33 是一个评估不同 OpenCV 背景减除方法效果的例子。参见图 7.32 和图 7.33。

410 第三部分 ■ AI 应用

```
![](img/0af3630b4fb74ae50fd5239700832216_443_0.png)
```

图 7.31：重置背景后的背景减除程序输出

## 示例 7.33 BACKGROUNDSUBTRACTIONOPENCV2 程序

```python
# https://www.geeksforgeeks.org/background-subtraction-opencv/?ref=rp
# OpenCV Background Subtraction
# Worked on TensorFlow 2.0 23/10/2020
# importing libraries
import numpy as np
import cv2

# creating object
fgbg1 = cv2.bgsegm.createBackgroundSubtractorMOG();
fgbg2 = cv2.createBackgroundSubtractorMOG2();
fgbg3 = cv2.bgsegm.createBackgroundSubtractorGMG();
# Kernel for denoise
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3, 3));
#Create a tracker bars========================================
def nothing(x):
    # any operation
    pass

cv2.namedWindow("Trackbars")
cv2.createTrackbar("Alpha", "Trackbars", 4, 10, nothing)

# capture frames from a camera  or a video ====================
#cap = cv2.VideoCapture(0);
cap = cv2.VideoCapture('vtest.avi')
#load background image
bg = cv2.imread("bg.jpg")
#cv2.imshow("background", bg)

while(1):
    # read frames
    ret, img = cap.read();
    # apply mask for background subtraction ==========================
    fgmask1 = fgbg1.apply(img);
    fgmask2 = fgbg2.apply(img);
    fgmask3 = fgbg3.apply(img);
    # apply transformation to remove noise ===========================
    fgmask4 = cv2.morphologyEx(fgmask3, cv2.MORPH_OPEN, kernel);
    #Bitwise AND the image and mask
    output = cv2.bitwise_and(img, img, mask=fgmask1)
    #Change the background============================================
    height,width,depth = output.shape
    dim = (width, height)
    # resize background image
    bg = cv2.resize(bg, dim, interpolation = cv2.INTER_AREA)
    fgmask1a = cv2.bitwise_not(fgmask1)
    bg2 = cv2.bitwise_and(bg, bg, mask=fgmask1a)
    alpha=cv2.getTrackbarPos("Alpha", "Trackbars")/10
    output2 = cv2.addWeighted(output,alpha,bg2,1-alpha,0)
    output3 = cv2.add(output,bg2)
    #Display the images ===============================================
    res1 = np.hstack((fgmask1, fgmask2,fgmask3, fgmask4))
    res2 = np.hstack((img, output,output2,output3))
    cv2.namedWindow("Mask", 0)
    cv2.resizeWindow("Mask", 640, 480)
    cv2.imshow("Mask", res1)
    cv2.namedWindow("Video", 0)
    cv2.resizeWindow("Video", 640, 480)
    cv2.imshow("Video", res2)
    k = cv2.waitKey(30) & 0xff;
    if k == 27:
        break;
cap.release();
cv2.destroyAllWindows();
```

412 第三部分 ■ AI 应用

```
![](img/0af3630b4fb74ae50fd5239700832216_445_0.png)
```

图 7.32：用于调整的滑块

```
![](img/0af3630b4fb74ae50fd5239700832216_445_1.png)
![](img/0af3630b4fb74ae50fd5239700832216_445_2.png)
```

图 7.33：重置背景后的背景减除程序输出

示例 7.34 是另一种使用 OpenCV 进行背景移除的方法。在这种情况下，它首先使用阈值将彩色图像转换为黑白图像，然后使用`cv.findContours()`方法查找图像的轮廓，接着使用`cv.copyMakeBorder()`方法在轮廓周围创建边框。最后，它基于这些边框移除背景。参见图 7.34。

## 示例 7.34 BGREMOVAL.PY 程序

```python
# Example 7.34 BGRemoval with OpenCV
import cv2 as cv

def remove_background(image, thresh, scale_factor=.25, kernel_range=range(1, 15), border=None):
    gray = cv.cvtColor(image, cv.COLOR_BGR2GRAY)
    im_bw = cv.threshold(gray, thresh, 255, cv.THRESH_BINARY)[1]
    im_bw_inv = cv.bitwise_not(im_bw)
    contour, _ = cv.findContours(im_bw_inv, cv.RETR_CCOMP, cv.CHAIN_APPROX_SIMPLE)
    for cnt in contour:
        cv.drawContours(im_bw_inv, [cnt], 0, 255, -1)
    nt = cv.bitwise_not(im_bw)
    im_bw_inv = cv.bitwise_or(im_bw_inv, nt)
    border = border or kernel_range[-1]
    small = cv.resize(im_bw_inv, None, fx=scale_factor, fy=scale_factor)
    bordered = cv.copyMakeBorder(small, border, border, border, border, cv.BORDER_CONSTANT)
```
