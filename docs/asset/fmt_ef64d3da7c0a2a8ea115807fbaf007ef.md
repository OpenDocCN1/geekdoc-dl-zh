
# 训练技巧与故障排除

## 训练技巧

1. 遵循杰瑞米·霍华德的建议，在训练时使用渐进式调整大小。我不能再强调这件事的重要性了。当我开始用`256 × 256`的大小训练时，我不得不使用批量大小`1`，因为否则我的 GPU 会死。看到结果花了很多时间，相信我，你需要修改很多。如果你每次实验都要等几个小时，那就需要很长时间。所以从较小的尺寸开始，比如`64 × 64`，然后逐渐增加输入图像的尺寸。这帮助我以`32`的批量运行（快了`32`倍）。这种技巧是可行的，因为网络的初始特征层学习相同的概念，而不管图像大小。

2. 密切关注鉴别器、生成器、循环、身份丢失。如果一个损失超过另一个，试着调整系数`λ1`、`λ2`。否则，模型可能会专注于优化一个损失，而牺牲其他损失。例如，如果循环损失占主导地位，则循环图像看起来与输入图像相同，但生成的图像不会如我们所期望的那样，即年龄增长可能没有发生，因为网络将更多的注意力放在循环损失上。

## 排除故障

与传统的分类任务不同，我们不能通过查看损耗来判断网络的性能，也不能说如果损耗降低，模型就会改善，因为在 GAN 中，损耗不会一直降低。一种是试图降低损耗的鉴频器，另一种是工作原理相反的发电机，它试图增加鉴频器损耗，因此损耗以颠倒的方式进行。

但是我们怎么知道网络正在被训练？我们通过在训练过程中观察发电机的输出来做到这一点。在每几次迭代中，对一些图像进行采样，并通过生成器来查看产生了什么结果。如果你觉得结果看起来不吸引人，或者你觉得只有损失得到优化，你可以尝试修补几个部分，修复它，并重新开始训练。

此外，这种查看输出和检查输出的方式比在分类任务中查看一个简单的数字更有价值，也更容易上瘾。当我开发应用程序时，我不能停止等待每几个迭代完成，这样我就可以看到生成的输出，同时为生成器的胜利欢呼（抱歉歧视者）。

在使用上述技术和技巧训练了大约`50`个时期后，结果看起来如下，相当不错：

![](img/c4b047ac84f0a5a208c0cd71c3b0bc3e.png)

Age conversion

## 现实世界中的用法

正如你在上面看到的，用于训练的图像是完美捕捉的头像，但在现实世界中，可能并不总是有可能获得这样的图像来使用我们的 CycleGAN 进行面部老化。我们需要能够找到一张脸在图像中的位置，并修改图像的这一部分。

为此，我们将在将图像传递给 CycleGAN 之前运行人脸检测器。面部检测器给出图像中各种面部的边界框。然后，我们将编写一个脚本，将这些盒子中的作物发送到我们的网络。然后，我们将把输出放回输入图像。这样我们就可以处理来自真实世界的任何图像。

为此，我们将使用来自[这里的](https://github.com/spmallick/learnopencv/blob/master/FaceDetectionComparison/face_detection_opencv_dnn.py) OpenCV 人脸检测器，基于 ResNet-SSD 架构。

```py
def detectFaceOpenCVDnn(net, frame, ctype):
    frameOpencvDnn = frame.copy()
    frameHeight = frameOpencvDnn.shape[0]
    frameWidth = frameOpencvDnn.shape[1]
    blob = cv2.dnn.blobFromImage(frameOpencvDnn, 1.0, (frameHeight, frameWidth), [104, 117, 123], False, False)

    net.setInput(blob)
    detections = net.forward()
    bboxes = []
    for i in range(detections.shape[2]):
        confidence = detections[0, 0, i, 2]
        if confidence > conf_threshold:
            x1 = int(detections[0, 0, i, 3] * frameWidth)
            y1 = int(detections[0, 0, i, 4] * frameHeight)
            x2 = int(detections[0, 0, i, 5] * frameWidth)
            y2 = int(detections[0, 0, i, 6] * frameHeight)
            bboxes.append([x1, y1, x2, y2])
            if not(x1<30 or y1<30 or x2>frameWidth-30 or y2>frameHeight-30):
              y1, y2 = y1-20, y2+20
              x1, x2 = x1-20, x2+20
            else:
              continue
            crop_img = frameOpencvDnn[y1:y2, x1:x2]
            crop_img = cv2.cvtColor(crop_img, cv2.COLOR_BGR2RGB).astype("float32")
            cv2.imwrite("cropped"+str(i)+".jpg", crop_img)
            inp = np.array([gan.data_loader.get_img(crop_img)])
            case1 = np.ones(gan.condition_shape)
            case2 = np.zeros(gan.condition_shape)   
            if ctype==0:
              case = case1
            else:
              case = case2
            case1stack = np.array([case]*1)
            old_img = gan.g_AB.predict([inp, case1stack])
            new_img = revert_img(old_img[0], (y2-y1, x2-x1))
            new_img = cv2.cvtColor(new_img, cv2.COLOR_RGB2BGR).astype("float32")
            frameOpencvDnn[y1:y2, x1:x2] = new_img
            scipy.misc.imsave("old"+str(i)+".jpg", new_img)
    return frameOpencvDnn, bboxes

conf_threshold = 0.8
modelFile = "opencv_face_detector_uint8.pb"
configFile = "opencv_face_detector.pbtxt"
net = cv2.dnn.readNetFromTensorflow(modelFile, configFile)
frame = cv2.imread("big3.jpg")
outOpencvDnn, bboxes = detectFaceOpenCVDnn(net,frame,0)
cv2.imwrite("big3_old.jpg", outOpencvDnn)
outOpencvDnn, bboxes = detectFaceOpenCVDnn(net,frame,1)
cv2.imwrite("big3_black.jpg", outOpencvDnn) 
```

### 原象

![](img/c5da8820d15e9011f8cf895a1c67ddcf.png)

Source: [https://www.sportskeeda.com/tennis/top-3-tennis-players-of-the-21st-century](https://www.sportskeeda.com/tennis/top-3-tennis-players-of-the-21st-century)

### 年龄转换

![](img/ad24238f08056a1bf47758eaa0ba9ec5.png)

正如我们所看到的，对于我们训练的有限数据和图像大小来说，结果相当不错。此外，上面的图像看起来与模型训练的数据有很大不同，但模型仍然工作得很好，因此模型没有过度拟合。通过在更大的图像（UTKFace 为`256x256`）和更真实的图像（如上）上训练网络，可以进一步改善结果，然后我们将有一个生产就绪的类似 FaceApp 的应用程序。

## 摘要

我们已经了解了什么是 GAN，以及如何使用变体 CycleGAN 来构建像 **FaceApp** 这样的应用。同样，我们讨论了一些稳定训练的方法。我们设计了一个实验，让发电机有足够的能力执行多项任务。

从这里去哪里？我们可以在条件部分进行更多的实验，尝试看看我们是否可以同时执行多个任务，尝试看看生成器在不同条件输入下的表现。实验和改进的空间很大。

你也可以看看[这个](https://arxiv.org/pdf/1702.08423.pdf)，通过使用变分自动编码器（另一种流行的生成算法）的变体，可以获得类似的结果。
