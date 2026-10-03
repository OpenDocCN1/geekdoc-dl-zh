
`region = cv2.cvtColor(region, cv2.COLOR_BGR2GRAY)`

# 使用高斯模糊防止帧噪声被标记为边缘。

`region = cv2.GaussianBlur(region, (5,5), 0)`

`return region`

### `get_average()`：为图像差分创建背景的加权平均值

```python
def get_average(region):

    # 我们必须使用 global 关键字，因为我们想要编辑
    # 全局变量。
    global background

    # 如果我们还没有捕获背景，则将当前区域
    # 设为背景。
    if background is None:
        background = region.copy().astype("float")
        return

    # 否则，将此捕获的帧添加到背景的
    # 平均值中。
    cv2.accumulateWeighted(region, background, BG_WEIGHT)
```

### `segment()`：使用图像差分将手与背景分离

```python
# 这里我们使用差分将背景与感兴趣对象
# 分离。
def segment(region):

    global hand

    # 找出背景与当前帧之间的绝对差异。
    diff = cv2.absdiff(background.astype(np.uint8), region)

    # 使用严格的 0 或 1 规则对该区域进行阈值处理，只保留
    # 前景。
    thresholded_region = cv2.threshold(diff, OBJ_THRESHOLD, 255, cv2.THRESH_BINARY)[1]

    # 获取区域的轮廓，这将返回手的
    # 轮廓。
    #(_, contours, _) = cv2.findContours(thresholded_region.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    (contours, _) = cv2.findContours(thresholded_region.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    # 如果我们没有得到任何东西，说明没有手。
    if len(contours) == 0:
        if hand is not None:
            hand.isInFrame = False
        return

    # 否则返回一个包含填充手（thresholded_region）的元组，
    # 以及轮廓（segmented_region）。
    else:
        if hand is not None:
            hand.isInFrame = True
        segmented_region = max(contours, key = cv2.contourArea)
        return (thresholded_region, segmented_region)
```

### `get_hand_data()`：找到手的极端点并将它们放入全局 `hand` 对象中

```python
def get_hand_data(thresholded_image, segmented_image):

    global hand

    # 用凸包包围极端点周围的区域，以连接所有突出部分。
    convexHull = cv2.convexHull(segmented_image)

    # 找到凸包的极端点并将其存储为点。
    top    = tuple(convexHull[convexHull[:, :, 1].argmin()][0])
    bottom = tuple(convexHull[convexHull[:, :, 1].argmax()][0])
    left   = tuple(convexHull[convexHull[:, :, 0].argmin()][0])
    right  = tuple(convexHull[convexHull[:, :, 0].argmax()][0])

    # 获取手掌中心，以便我们可以检查挥手并找到手指。
    centerX = int((left[0] + right[0]) / 2)

    # 我们将所有信息放入一个对象中以便于提取（明白了吗？HANDy？）
    if hand == None:
        hand = HandData(top, bottom, left, right, centerX)
    else:
        hand.update(top, bottom, left, right)

    # 每 6 帧只检查一次挥手。
    if frames_elapsed % 6 == 0:
        hand.check_for_waving(centerX)

    # 我们每帧都计算竖起的手指数量，但只有在
    # 过去 12 帧后才更改 hand.fingers，以防止手势计数不稳定。
    hand.gestureList.append(count_fingers(thresholded_image))
    if frames_elapsed % 12 == 0:
        hand.fingers = most_frequent(hand.gestureList)
        hand.gestureList.clear()
```

### `count_fingers()`：使用一条与指尖相交的线来计算手指数量

```python
def count_fingers(thresholded_image):

    # 找到用于计数手指的线条高度。
    line_height = int(hand.top[1] + (0.2 * (hand.bottom[1] - hand.top[1])))

    # 获取手指可能出现的线性感兴趣区域。
    line = np.zeros(thresholded_image.shape[:2], dtype=int)

    # 在这个感兴趣区域上画一条线，手指应该在这里。
    cv2.line(line, (thresholded_image.shape[1], line_height), (0, line_height), 255, 1)

    # 进行按位与运算，找到线条与手相交的位置——这就是手指所在的位置。
    line = cv2.bitwise_and(thresholded_image, thresholded_image, mask=line.astype(np.uint8))

    # 获取线条的新轮廓。轮廓基本上就是横跨手指的大线条中由间隙形成的小线条，
    # 因此除非它非常宽，否则每条都代表一根手指。
    #(_, contours, _) = cv2.findContours(line.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)
    (contours, _) = cv2.findContours(line.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)

    fingers = 0

    # 通过确保轮廓线是“手指大小”的（即不太宽）来计数手指。
    # 这可以防止“石头”手势被误认为是手指。
    for curr in contours:
        width = len(curr)

        if width < 3 * abs(hand.right[0] - hand.left[0]) / 4 and width > 5:
            fingers += 1

    return fingers
```

### `most_frequent()`: 返回列表中出现最频繁的值

```python
def most_frequent(input_list):
    dict = {}
    count = 0
    most_freq = 0

    for item in reversed(input_list):
        dict[item] = dict.get(item, 0) + 1
        if dict[item] >= count :
            count, most_freq = dict[item], item

    return most_freq
```

### 主函数：从摄像头获取输入并调用函数进行理解

```python
# 我们的感兴趣区域将是画面的右上部分。
region_top = 0
region_bottom = int(2 * FRAME_HEIGHT / 3)
region_left = int(FRAME_WIDTH / 2)
region_right = FRAME_WIDTH

frames_elapsed = 0

capture = cv2.VideoCapture(0)

while (True):
    # 存储视频捕获的帧并将其调整为窗口大小。
    ret, frame = capture.read()
    frame = cv2.resize(frame, (FRAME_WIDTH, FRAME_HEIGHT))
    # 沿垂直轴翻转帧，使其像镜子一样工作，这对用户来说更直观。
    frame = cv2.flip(frame, 1)

    # 分离感兴趣区域并为其边缘检测做准备。
    region = get_region(frame)
    if frames_elapsed < CALIBRATION_TIME:
        get_average(region)
    else:
        region_pair = segment(region)
        if region_pair is not None:
            # 如果我们成功分割了区域，就在另一个窗口中为用户显示它们。
            (thresholded_region, segmented_region) = region_pair
            cv2.drawContours(region, [segmented_region], -1, (255, 255, 255))
            cv2.imshow("Segmented Image", region)

            get_hand_data(thresholded_region, segmented_region)

            # 在屏幕上写下正在执行的手势动作，并绘制感兴趣区域。
            write_on_image(frame)
            # 显示之前捕获的帧。
            cv2.imshow("Camera Input", frame)
            frames_elapsed += 1
            # 检查用户是否想要退出。
            if (cv2.waitKey(1) & 0xFF == ord('x')):
                break

# 当我们退出循环时，也必须停止捕获。
capture.release()
cv2.destroyAllWindows()
```

图 8.3 显示了输出。

![](img/0af3630b4fb74ae50fd5239700832216_484_0.png)

**图 8.3：** Python-Hand-Gesture-Recognition 项目中 `checkpoint5.py` 代码的输出

## 练习 8.2

下载之前的 Python GitHub 项目。运行程序并评论结果。然后添加一个三指敬礼手势，如大片电影《饥饿游戏》中所示。

以下网站展示了另一个名为 Hand Gesture Recognition 的手语识别示例项目。这个 Python 项目首先创建三个模板图像来表示胜利、点赞和尊重三种手势。然后它使用网络摄像头捕获图像中的手，并使用 OpenCV 的 `cv2.matchTemplate()` 函数来寻找与手势模板图像的最佳匹配。

```
https://github.com/adilsofficial/HandGesture
```

以下展示了一个名为 Training a Neural Network to Detect Gestures with OpenCV in Python 的 GitHub 项目；它基本上只用一个网络摄像头就构建了微软 Kinect 的功能。

```
https://github.com/athena15/project_kojak
```

## 8.2.2 TensorFlow.js

谷歌的 TensorFlow.js 是一个用于 JavaScript 机器学习的库。使用 TensorFlow.js 库，你可以用 JavaScript 开发机器学习模型，并直接在浏览器或 Node.js 中使用机器学习。

以下展示了谷歌 TensorFlow.js MediaPipe Handpose 项目的 GitHub 网站。它有一个令人印象深刻的实时演示网站（见图 8.4），可以使用你的网络摄像头实时检测手部姿势。

```
https://github.com/tensorflow/tfjs-models/tree/master/handpose
```

![](img/0af3630b4fb74ae50fd5239700832216_485_0.png)

**练习 8.3**

访问之前的实时手部姿势演示网站，并使用你自己的网络摄像头尝试。也尝试用不同的手在不同的背景下进行。评论结果。

TensorFlow.js 提供了适用于一系列应用的模型；例如图像分类、物体检测、身体分割、姿势检测、手部姿势检测等。详情请参见以下链接。

`https://www.tensorflow.org/js/models`

Kaggle 上也有一个手势识别数据库和相应的项目。更多信息，请参见以下内容：

`https://www.kaggle.com/gti-upm/leapgestrecog`
`https://www.kaggle.com/benenharrington/hand-gesture-recognition-database-with-cnn`

## 8.3 手语检测

与手势检测相关的是手语检测。一个很好的起点是 Kaggle，它有一个 Sign Language MNIST 数据集和一系列手语项目；详情请参见以下链接。

`https://www.kaggle.com/datamunge/sign-language-mnist/kernels`

以下展示了一个有趣的 Kaggle 项目，名为“CNN using Keras (100% Accuracy)”。这个仓库使用 CNN Keras，并在 Sign Language MNIST 数据集上达到了 100% 的准确率。

`https://www.kaggle.com/madz2000/cnn-using-keras-100-accuracy`

**练习 8.4**

从网络浏览器登录你的 Kaggle 账户，找到之前的 Kaggle 项目，并将其复制并添加到你自己的账户中。运行代码并评论结果。

图 8.5 展示了另一个名为 Sign Language Recognition Using OpenCV 的手语项目示例。
以下是该项目的相应 GitHub 网站，你可以在那里获取所有源代码：

`https://github.com/Arshad221b/Sign-Language-Recognition`

![](img/0af3630b4fb74ae50fd5239700832216_487_0.png)

图 8.5：一个名为 Sign Language Recognition Using OpenCV 的项目，用于 Sign Language MNIST 数据集
（来源：`https://www.arshad-kazi.com/sign-language-recognition-using-cnn-and-opencv/`）

## 8.4 人体姿势检测

在本节中，我们将展示如何使用不同的库来检测人体姿势，例如 OpenPose、OpenCV、Gluon、PoseNet、ML5JS、MediaPipe 等。

### 8.4.1 OpenPose

OpenPose 是一个在卡内基梅隆大学开发的用于人体姿势检测的开源库，是人体姿势估计最准确的库之一。它是第一个能够实时在单张图像上联合检测人体、手、面部和脚关键点（总共 135 个关键点）的多人系统。
OpenPose 使用基于卷积神经网络的方法，并使用多阶段分类器来解决姿势估计问题。每个阶段都改进了前一个阶段的结果。第一阶段接收输入图像，并预测图像中每个关键点的可能位置及其置信度分数，称为*置信度图*。每个后续阶段不仅接收图像数据，还接收前一阶段的置信度图。这在每一步之后都改进了预测。

置信度图（confidence map）适用于单人姿态估计，但在多人姿态估计中效果不佳，因为重叠的身体部位使得难以唯一识别每个人的肢体。为了解决这个问题，OpenPose引入了部分亲和图（part affinity maps）的概念，即引入另一个卷积神经网络分支来预测肢体的位置和方向。

在最后阶段，它只需使用贪心推理（greedy inference）连接这些点，即可生成图像中所有人的姿态关键点。

以下展示了OpenPose项目的GitHub网站，你可以按照说明运行代码。
