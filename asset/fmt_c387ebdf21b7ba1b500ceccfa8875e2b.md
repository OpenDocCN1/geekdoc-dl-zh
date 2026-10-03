
`cv2.putText(img, text, (x, y), FONT, FONT_SCALE, (R, G, B), THICKNESS)`

- `img`: image to put text on
- `text`: text to put on image
- `X`: text distance from X axis
- `Y`: text distance from Y axis
- `FONT`: Type of FONT ([ALL FONT TYPES](https://gist.github.com/Abhayparashar31/c8ada068052002defb0272416356c5e8))
- `FONT_SCALE`: Scale of Font (Integer)
- `R, G, B`: color in RGB form (255,255,0)
- `THICKNESS`: thickness of rectangle (integer)

Example:

```
cv2.putText(img, "HELLO", (120, 250), cv2.FONT_HERSHEY_COMPLEX, 1, (255, 255, 255), 2)
```

![](img/280c572ac7acd42e92734f729525e49b.png)

"[作者图片](https://medium.com/@parasharabhay13)"

从[**这里**](https://www.artnews.com/wp-content/uploads/2020/09/mona-lisa.jpg?w=611)下载蒙娜丽莎的图像。

任务：使用形状和文字为左图中的蒙娜丽莎的脸创建一个框架。

**提示：**先画圆，再画矩形，然后根据圆和矩形放文字，最后根据文字放线。

"先试着自己做，再去寻求解决方案。"

## 👉[解决方案](https://gist.github.com/Abhayparashar31/af36bf25ce61345266db4b54aba33be1)

# 检测并裁剪面

在创建人脸识别系统时，人脸检测非常有用。在 OpenCV 中，我们有许多预先训练好的 Haar 级联分类器，可用于不同的目的。在 OpenCV [**GitHub**](https://github.com/opencv/opencv/tree/master/data/haarcascades)上查看分类器的完整列表。

为了检测 OpenCV 中的人脸，我们使用了`haarcascade_frontalface_default.xml`分类器。它将返回图像的四个坐标（`w`, `h`, `x`, `y`）。使用这些坐标，我们将在面部绘制一个矩形，然后使用相同的坐标，我们将裁剪面部。现在使用`imwrite`，我们将在目录中保存裁剪后的图像。

```
import cv2

# Load the cascade
face_cascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')

# Read the input image
img = cv2.imread('images/img0.jpg')

# Convert into grayscale
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Detect faces
faces = face_cascade.detectMultiScale(gray, 1.3, 4)

# Draw rectangle around the faces
for (x, y, w, h) in faces:
    cv2.rectangle(img, (x, y), (x+w, y+h), (255, 0, 0), 2)
    # Cropping Face
    crop_face = img[y:y + h, x:x + w]
    # Saving Cropped Face
    cv2.imwrite(str(w) + str(h) + '_faces.jpg', crop_face)

cv2.imshow('img', img)
cv2.imshow("imgcropped", crop_face)
cv2.waitKey()
```

![](img/5a7a8e1ec37213b137cd0143d1007e41.png)

"图片中被裁剪的脸——作者的[图片](https://medium.com/@parasharabhay13)"

## 感谢阅读😀

## 参考文献

【1】https://opencv.org/about/
【2】https://pypi.org/project/opencv-python/
【3】https://www.murtazahassan.com/
