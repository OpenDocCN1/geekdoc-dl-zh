
`bg = image.copy().astype("float")`

`return`

```python
# 计算加权平均值，累积并更新背景
cv2.accumulateWeighted(image, bg, accumWeight)
```

# 分割图像中的手部区域

```python
def segment(image, threshold=25):
    global bg

    # 查找背景与当前帧之间的绝对差异
    diff = cv2.absdiff(bg.astype("uint8"), image)

    # 对差异图像进行阈值处理，以获取前景
    thresholded = cv2.threshold(diff, threshold, 255, cv2.THRESH_BINARY)[1]

    # 获取阈值化图像中的轮廓
    #(_, cnts, _) = cv2.findContours(thresholded.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    (cnts, _) = cv2.findContours(thresholded.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)

    # 如果未检测到轮廓，则返回 None
    if len(cnts) == 0:
        return
    else:
        # 根据轮廓面积，获取最大的轮廓，即手部
        segmented = max(cnts, key=cv2.contourArea)
        return (thresholded, segmented)
```

# 计算分割手部区域中的手指数量

```python
def count(thresholded, segmented):
    # 查找分割手部区域的凸包
    chull = cv2.convexHull(segmented)

    # 查找凸包中最极端的点
    extreme_top    = tuple(chull[chull[:, :, 1].argmin()][0])
    extreme_bottom = tuple(chull[chull[:, :, 1].argmax()][0])
    extreme_left   = tuple(chull[chull[:, :, 0].argmin()][0])
    extreme_right  = tuple(chull[chull[:, :, 0].argmax()][0])

    # 查找手掌中心
    cX = int((extreme_left[0] + extreme_right[0]) / 2)
    cY = int((extreme_top[1] + extreme_bottom[1]) / 2)

    # 查找手掌中心与凸包最极端点之间的最大欧几里得距离
    distance = pairwise.euclidean_distances([(cX, cY)], Y=[extreme_left,
    extreme_right, extreme_top, extreme_bottom])[0]
    maximum_distance = distance[distance.argmax()]

    # 计算半径为最大欧几里得距离 80% 的圆的半径
    radius = int(0.8 * maximum_distance)

    # 查找圆的周长
    circumference = (2 * np.pi * radius)

    # 提取包含手掌和手指的圆形感兴趣区域
    circular_roi = np.zeros(thresholded.shape[:2], dtype="uint8")

    # 绘制圆形感兴趣区域
    cv2.circle(circular_roi, (cX, cY), radius, 255, 1)

    # 使用圆形感兴趣区域作为掩码，对阈值化手部图像进行按位与操作
    # 这将得到使用掩码在阈值化手部图像上获得的切割区域
    circular_roi = cv2.bitwise_and(thresholded, thresholded,
    mask=circular_roi)

    # 计算圆形感兴趣区域中的轮廓
    #(_, cnts, _) = cv2.findContours(circular_roi.copy(), cv2.RETR_
    #EXTERNAL, cv2.CHAIN_APPROX_NONE)
    (cnts, _) = cv2.findContours(circular_roi.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_NONE)

    # 初始化手指计数
    count = 0

    # 遍历找到的轮廓
    for c in cnts:
        # 计算轮廓的边界框
        (x, y, w, h) = cv2.boundingRect(c)

        # 仅在以下情况下增加手指计数：
        # 1. 轮廓区域不是手腕（底部区域）
        # 2. 沿轮廓的点数不超过圆形感兴趣区域周长的 25%
        if ((cY + (cY * 0.25)) > (y + h)) and ((circumference * 0.25) > c.shape[0]):
            count += 1

    return count
```

# 主函数

```python
if __name__ == "__main__":
    # 初始化累积权重
    accumWeight = 0.5

    # 获取网络摄像头的引用
    camera = cv2.VideoCapture(0)

    # 感兴趣区域 (ROI) 坐标
    #top, right, bottom, left = 10, 350, 225, 590
    top, right, bottom, left = 10, 10, 250, 300

    # 初始化帧数
    num_frames = 0

    # 校准指示器
    calibrated = False

    # 持续循环，直到中断
    while(True):
        # 获取当前帧
        (grabbed, frame) = camera.read()

        # 调整帧的大小
        frame = imutils.resize(frame, width=700)

        # 翻转帧，使其不是镜像视图
        frame = cv2.flip(frame, 1)

        # 克隆帧
        clone = frame.copy()

        # 获取帧的高度和宽度
        (height, width) = frame.shape[:2]

        # 获取感兴趣区域
        roi = frame[top:bottom, right:left]

        # 将感兴趣区域转换为灰度图并进行模糊处理
        gray = cv2.cvtColor(roi, cv2.COLOR_BGR2GRAY)
        gray = cv2.GaussianBlur(gray, (9, 9), 0)

        # 为了获取背景，持续观察直到达到一个阈值
        # 这样我们的加权平均模型就能完成校准
        if num_frames < 30:
            run_avg(gray, accumWeight)
            if num_frames == 1:
                print("[STATUS] 请稍候！正在校准...")
            elif num_frames == 29:
                print("[STATUS] 校准成功...")
        else:
            # 分割手部区域
            hand = segment(gray)

            # 检查手部区域是否被分割出来
            if hand is not None:
                # 如果是，则解包阈值化图像和分割区域
                (thresholded, segmented) = hand

                # 绘制分割区域并显示帧
                cv2.drawContours(clone, [segmented + (right, top)], -1, (0, 0, 255))

                # 计算手指数量
                fingers = count(thresholded, segmented)
                cv2.putText(clone, str(fingers), (70, 45), cv2.FONT_HERSHEY_SIMPLEX, 1, (0,0,255), 2)

                # 显示阈值化图像
                cv2.imshow("Thresholded", thresholded)

            # 绘制分割出的手部
            cv2.rectangle(clone, (left, top), (right, bottom), (0,255,0), 2)

        # 增加帧数
        num_frames += 1

        # 显示带有分割手部的帧
        cv2.imshow("Video Feed", clone)

        # 观察用户的按键
        keypress = cv2.waitKey(1) & 0xFF
```

## 练习 8.1

下载之前的 Python GitHub 项目。运行程序并评论结果。

以下展示了一个基于 OpenCV 的类似手势识别。它基于与前一个示例相同的原理，可以识别手势为指向、石头、布、剪刀；你还需要将手放在摄像头的特定区域。

```
https://github.com/ishfulthinking/Python-Hand-Gesture-Recognition
```

示例 8.3 展示了基于 (https://github.com/ishfulthinking/Python-Hand-Gesture-Recognition/blob/master/checkpoint5.ipynb) 的 `checkpoint5.py` 示例代码，并进行了少量修改。

## 示例 8.3 CHECKPOINT5.PY 程序

```python
# 示例 8.3 checkpoint5.py
# https://github.com/ishfulthinking/Python-Hand-Gesture-Recognition/
# blob/master/checkpoint5.ipynb
# 进行了少量修改。

#!/usr/bin/env python
# coding: utf-8

# # Python 手势识别（检查点 5）
# 此检查点位于目标 5 的末尾。
#
# 此时，你的代码应该完全可用——它将识别
# 挥手、指向、和平手势（剪刀）和拳头（石头）。恭喜
# 你走到这一步！

# ### 头部：导入库并创建全局变量
# In[21]:

import numpy as np
import cv2

# 保存背景帧用于背景减除。
background = None

# 保存手的数据，使其所有细节集中在一起。
hand = None

# 用于计算已过去帧数和设置窗口大小的变量。
frames_elapsed = 0
FRAME_HEIGHT = 480
FRAME_WIDTH = 640

# 人类有各种美丽的肤色和色调。
# 如果你的程序在识别你的肤色时遇到问题，可以尝试编辑这些值。
CALIBRATION_TIME = 30
BG_WEIGHT = 0.5
OBJ_THRESHOLD = 18

# ### HandData：一个保存手的所有细节和标志的类
# In[22]:

class HandData:
    top = (0,0)
    bottom = (0,0)
    left = (0,0)
    right = (0,0)
    centerX = 0
    prevCenterX = 0
    isInFrame = False
    isWaving = False
    fingers = None
    gestureList = []

    def __init__(self, top, bottom, left, right, centerX):
        self.top = top
        self.bottom = bottom
        self.left = left
        self.right = right
        self.centerX = centerX
        self.prevCenterX = 0
        isInFrame = False
        isWaving = False

    def update(self, top, bottom, left, right):
        self.top = top
        self.bottom = bottom
        self.left = left
        self.right = right

    def check_for_waving(self, centerX):
        self.prevCenterX = self.centerX
        self.centerX = centerX
        if abs(self.centerX - self.prevCenterX > 3):
            self.isWaving = True
        else:
            self.isWaving = False

# ### write_on_image()：写入手势相关信息并勾勒出感兴趣区域
# In[23]:

# 这里我们获取当前帧、已过去的帧数以及我们检测到的手指数量，
# 以便在屏幕上打印当前发生的手势（或摄像头是否正在校准）。
def write_on_image(frame):
    text = "Searching..."
    if frames_elapsed < CALIBRATION_TIME:
        text = "Calibrating..."
    elif hand == None or hand.isInFrame == False:
        text = "No hand detected"
    else:
        if hand.isWaving:
            text = "Waving"
        elif hand.fingers == 0:
            text = "Rock"
        elif hand.fingers == 1:
            text = "Pointing"
        elif hand.fingers == 2:
            text = "Scissors"

    cv2.putText(frame, text, (10,20), cv2.FONT_HERSHEY_COMPLEX, 0.4, (0, 0, 0), 2, cv2.LINE_AA)
    cv2.putText(frame, text, (10,20), cv2.FONT_HERSHEY_COMPLEX, 0.4, (255,255,255), 1, cv2.LINE_AA)

    # 高亮显示感兴趣区域。
    cv2.rectangle(frame, (region_left, region_top), (region_right, region_bottom), (255,255,255), 2)

# ### get_region()：分离感兴趣区域并为边缘检测做准备
# In[24]:

def get_region(frame):
    # 将感兴趣区域从帧的其余部分分离出来。
    region = frame[region_top:region_bottom, region_left:region_right]

    # 将其转换为灰度图，以便更容易检测边缘。
```
