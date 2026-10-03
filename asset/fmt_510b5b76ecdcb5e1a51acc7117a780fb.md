
在本章结束时，你应该能够：

- 理解基于 Python 的图像库。
- 实现并理解 `PIL` 中图像处理的基本功能。
- 区分 `OpenCV` 和 `PIL`。
- 实现一个小程序来理解和查找图像的颜色。

## 5.1 Python Imaging Library

`PIL` 是一个开源的 Python 库，由 Secret Labs, AB 的 *Fredrik Lundh* [9, 10] 于 1995 年开发，其开发工作一直持续到 Python 1.5.2 – 2.7 版本，直至 2011 年。`PIL` 的最新版本是 2009 年发布的 1.1.7；目前该库已由项目 'Pillow' 分支，并继续为其开发 Python 3.x 版本。它主要是一个图像处理库，与运行在 Python 容器上的 `OpenCV` 不同，该库本身是用 Python 和 C 开发的。

`PIL` 理想情况下不应被视为 `OpenCV` 的替代品，因为它主要是一个图像库，包括读取 GIF，而 `OpenCV` 则涵盖了计算机视觉的整个广阔领域。你可以随意使用这两个库中的许多功能和操作，但请务必检查性能，因为基于 C/C++ 开发的 `OpenCV` 提供了更好的处理性能，而 `PIL` 则为你提供了更好的开发便利性。

`PIL` 的主要功能，即通常在计算机视觉任务中使用且在本书范围内的功能，将在以下章节中介绍。

## 基本图像操作

所有基本图像操作，如读取、显示和保存，都通过 `PIL` 库的 `image` 模块执行，该模块提供了一个同名的类来表示 `PIL` 图像。如前所述的操作非常容易执行，并且更符合 Python 的风格。

## 读取图像

在 `PIL` 中读取图像类似于在 Python 中打开文件，但使用的是 `image` 模块类。格式和实现如下：

`PIL.Image.open('文件名/路径', mode)`

- `文件名/路径`：字符串、`pathlib.path` 或文件对象。
- `mode`：默认值，如果提供，应始终为 '`r`'。

```python
from PIL import Image
img = Image.open('saphira.jpg')
```

## 显示图像

显示图像使用 `Image` 类的 `show()` 函数。让我们先使用 `PIL` 将图像转换为灰度图，然后显示它。格式和实现如下：

![](img/Figure-5.1.jpg)

**图 5.1：** 拉布拉多犬的图像

`img.show()`

- `img`：之前读取的图像

```python
from PIL import Image
img = Image.open('saphira.jpg')
img = img.convert("L")
img.show()
```

如果你注意到这里，`PIL` 中转换为灰度图像是通过 `img.convert()` 函数执行的。我们将在本章后面讨论不同类型的图像格式及其转换。

## 写入/保存图像

使用 `PIL` 处理后的图像保存通过 `save()` 函数执行。格式和实现如下：

`img.save('文件名/路径', '文件格式')`

- `img`：之前读取的图像
- `文件名/路径`：字符串、`pathlib.path` 或文件对象。
- `文件格式`：图像格式，默认为 '`JPEG`'。

![](img/Figure-5.2.jpg)

**图 5.2：** 拉布拉多犬的灰度转换图像

```python
from PIL import Image
img = Image.open('saphira.jpg')
img = img.convert("L")
img.show()
img.save('saphira-grey.jpg')
```

## 图像属性和调整大小

在 `PIL` 中，图像属性与 `OpenCV` 类似，尽管实现方式略有不同。查找属性的代码如下：

```python
from PIL import Image
img = Image.open('saphira.jpg')
print(img.size)
print(img.mode)
print(img.format)
```

**输出：**

```
(952, 959) RGB JPEG
```

`PIL` 中的图像大小仅表示图像的高度和宽度，这与 `OpenCV` 不同，在 `OpenCV` 中使用 `size` 函数会得到图像的像素数。`PIL` 的 `size` 函数提供的输出类似于 `OpenCV` 的 `shape`，但不包括颜色通道/波段，后者由 `PIL` 的 `mode` 函数表示。要获取 `PIL` 图像中的像素数，请将图像的宽度和高度乘以通道/波段的数量。对于彩色图像（如此处所示），像素值应为 952*959*3，等于 2738904。

图像通道在 `PIL` 中由 '`mode`' 函数表示，`PIL` 中的主要模式类型如下：

- **1**：1 位双层（仅 2 种颜色），0 表示黑色，255 表示白色。

```python
from PIL import Image
img = Image.open(r'saphira.jpg')
img = img.convert("1")
print(img.size)
print(img.getpixel((100,600)))
print(img.getpixel((100,700)))
```

**输出：**

```
(952, 959)
255
0
```

![](img/Figure-5.3.jpg)

**图 5.3：** 1 位双层模式下的拉布拉多犬图像

- **L**：8 位灰度，0 表示黑色，255 表示白色。

```python
from PIL import Image
img = Image.open(r'saphira.jpg')
img = img.convert("L")
print(img.size)
print(img.getpixel((100,600)))
print(img.getpixel((100,700)))
```

**输出：**

```
(952, 959)
154
129
```

- **P**：8 位调色板映射图像，调色板映射通过将颜色减少到 256 种来减小图像大小。

```python
from PIL import Image
img = Image.open(r'saphira.jpg')
img = img.convert("P")
print(img.size)
print(img.getpixel((100,600)))
print(img.getpixel((100,700)))
```

**输出：**

```
(952, 959)
67
66
```

- **RGB**：24 位真彩色。

```python
from PIL import Image
img = Image.open(r'saphira.jpg')
img = img.convert("RGB")
print(img.size)
print(img.getpixel((100,600)))
print(img.getpixel((100,700)))
```

**输出：**

```
(952, 959)
(148, 170, 88)
(119, 147, 63)
```

- **RGBX:** 8 位带填充的真彩色。

```python
from PIL import Image
img = Image.open(r'saphira.jpg')
img = img.convert("RGBX")
print(img.size)
print(img.getpixel((100,600)))
print(img.getpixel((100,700)))
```

**输出：**

```
(952, 959)
(148, 170, 88, 255)
(119, 147, 63, 255)
```

`PIL` 中的调整大小与 `OpenCV` 类似，具有相同的函数名 `resize`，而 `PIL` 的 `resize` 的输入参数只是坐标（宽度，高度），并且该函数作为图像对象的方法被调用。

```python
from PIL import Image
img = Image.open(r'saphira.jpg')
print(img.size)
img = img.resize((400,400))
print(img.size)
```

**输出：**

```
(952, 959)
(400, 400)
```

## 像素操作

对于像素操作，我们首先需要知道像素中的颜色，然后需要修改这些像素值以成功操作它们。我们将使用的两个函数是：

- `image.getpixel()`：获取所需坐标的像素值。
  - **格式**：`img.getpixel((x,y))`
    - **(x,y):** 图像中像素在 XY 平面的坐标
- `image.putpixel()`：在指定坐标添加/覆盖所需像素。
  - **格式**：`img.putpixel((x,y),(r,g,b))`
    - **(x,y):** 图像中像素在 xy 平面的坐标

![](img/ent.jpg) `(r,g,b)`：要添加/覆盖的颜色波段

因此，像素操作可以执行如下：

```python
from PIL import Image
img = Image.open(r'saphira.jpg')
print(img.getpixel((100,500)))
img.putpixel((100,500),(255,255,255))
print(img.getpixel((100,500)))
```

**输出：**

```
(159, 193, 99)
(255, 255, 255)
```

## 图像区域和填充

要获取图像的区域或裁剪图像的一部分，`PIL` 使用一个简单的函数 `Image.crop(box)`。`box` 的测量值可以理解为（左，上，右，下）。实现如下：

```python
from PIL import Image
img = Image.open(r'saphira.jpg')
box = (100,350,830,750)
img = img.crop(box)
img.show()
```

![](img/Figure-5.4.jpg)

**图 5.4：** 拉布拉多犬的裁剪图像

与 `OpenCV` 不同，`PIL` 中没有预定义的填充函数，需要手动编码实现。因此，如果您需要填充选项，我建议使用 `OpenCV` 进行填充，然后在 `PIL` 操作中使用填充后的图像。自己编写图像填充代码始终是一项非常有趣的任务。

`PIL` 的另一个重要功能是旋转图像。旋转图像可能看起来不是一项重要任务，但在深度学习算法（稍后讨论）中，我们有时会遇到数据集较小的情况，需要对图像进行增强。这些增强有多种类型，其中最常用的一种就是通过旋转图像。`PIL` 提供了一个简单的函数 `Image.Rotate()`，效果非常好。实现如下：

`img.rotate(degree)`

- `degree`：以逆时针方向指定。

```python
from PIL import Image

img = Image.open(r'saphira.jpg')

img = img.rotate(45)

img.show()
```

![](img/Figure-5.5.jpg)

**图 5.5：** 拉布拉多犬的旋转图像

如果您仔细观察，`PIL` 在旋转图像后会自动添加黑色边框。

## 图像增强

我们将讨论的最后一个操作是图像增强。`PIL` 允许增强图像特征，这在处理图像相关任务和进行图像增强时非常有用。与之前在 `image` 模块中执行的操作不同，增强功能属于 `ImageEnhance` 模块。可以通过 `PIL` 增强的特征包括：

![](img/Figure-5.6.jpg)

**图 5.6：** 锐度（左上）、对比度（右上）、颜色（左下）、亮度（右下）

- **颜色**：用于调整图像的颜色。该函数通过一个介于 0 和 1 之间的波段调用，其中 1 表示原始图像。
  - **格式**：`ImageEnhance.Color(image).enhance(band)`

```python
from PIL import Image, ImageEnhance

img = Image.open(r'saphira.jpg')

img = ImageEnhance.Color(img).enhance(0.2)

img.show()
```

- **对比度**：调整图像的对比度，实现方式与颜色类似。
  - **格式**：`ImageEnhance.Contrast(image).enhance(band)`

```python
img = ImageEnhance.Contrast(img).enhance(0.2)
```

- **亮度**：调整图像的亮度。
  - **格式**：`ImageEnhance.Brightness(image).enhance(band)`

```python
img = ImageEnhance.Brightness(img).enhance(0.2)
```

- **锐度**：调整图像的锐度。
  - **格式**：`ImageEnhance.Sharpness(image).enhance(band)`

```python
img = ImageEnhance.Sharpness(img).enhance(0.2)
```

`PIL` 还有更多操作和模块可供学习和使用。例如，之前在 `OpenCV` 章节中，我们讨论了用于视频和图像处理及保存的解码器。`PIL` 允许您开发自己的解码器。我建议您探索 `PIL`（Pillow，[`pillow.readthedocs.io/en/stable/`](https://pillow.readthedocs.io/en/stable/)）中更多的技术和操作，看看如何通过它执行不同类型的图像处理任务。

## 一张病毒式传播的图片

既然我们已经了解了 `PIL` 的基础知识，现在让我们来探讨一个著名的人类视觉问题的实现，看看能否通过计算机视觉技术解决它。

2015 年拍摄的一张著名连衣裙照片在网上疯传，因为不同的人在照片中看到了不同的颜色，包括蓝黑色或金白色。有许多理论解释了人类视觉和大脑的工作原理。让我们尝试利用目前掌握的技能，通过计算机视觉来理解这条裙子到底是什么颜色。

```python
from PIL import Image, ImageEnhance

import webcolors

img = Image.open(r'Dress_jpg.jpg')

#Get Colour Name

def colour(colour):

min_colours = {}

for key, name in webcolors.css3_hex_to_names.items():

r_c, g_c, b_c = webcolors.hex_to_rgb(key)

rd = (r_c - colour[0]) ** 2

gd = (g_c - colour[1]) ** 2

bd = (b_c - colour[2]) ** 2

min_colours[(rd + gd + bd)] = name

return min_colours[min(min_colours.keys())]

#Iterate over the pixels to find the pixel bands pixellist= []

width, height = img.size

for x in range(width):

for y in range(height):

[r,g,b] = img.getpixel((x,y))

pixellist.append(colour_name((r,g,b)))

#Get all unique colours and count repetitions across image

fullist = {}

allcolours = []

for i in set(pixellist):

closest_name = colour(i)

allcolours.append(closest_name)

freq = {}

for item in allcolours:

if (item in freq):

freq[item] += 1

else:

freq[item] = 1

#Sort the list to give us the most occuring colour

freq = {k: v for k, v in sorted(freq.items(), key=lambda item: item[1])}

for key, value in freq.items():

print ("% s : % d"%(key, value))
```

![](img/Figure-5.7.jpg)

**图 5.7：** 那条裙子

在上面的程序中，我们使用了一个额外的 Python 库 `webcolors`，它为我们提供了像素波段值的英文名称。根据上面开发的代码，图像中出现频率最高的前 10 种颜色是：

- 暗灰色：5273
- 亮石板灰：3634
- 暗石板灰：2632
- 暗橄榄绿：2599
- 石板灰：2409
- 深灰色：2053
- 灰色：1499
- 浅钢蓝：926
- 棕褐色：551
- 银色：485

这个输出清楚地表明，这张图片更偏向于蓝黑色，而不是金白色，这实际上就是"那条裙子"真正颜色的正确答案。所以，如果您看到的是金白色的裙子（就像我看到的那样），您可能错了，但这背后肯定有一个很好的解释。

## 结论
