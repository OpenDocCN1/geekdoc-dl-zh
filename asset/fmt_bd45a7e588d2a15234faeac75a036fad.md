
## 开运算

程序以灰度模式读取输入图像，并定义用于闭运算的结构元素。在此示例中，使用了大小为 5x5 的矩形结构元素，但你可以调整`kernel_size`变量来改变结构元素的大小和形状。然后，程序通过先腐蚀图像，再对腐蚀后的图像进行膨胀来应用开运算。最后，程序使用 OpenCV 的`imshow()`函数显示原始图像和开运算后的图像。运行程序时，你将看到原始图像和开运算后的图像并排显示。

```python
import cv2
import numpy as np

# Read the input image
image = cv2.imread("input_images/4_ThresholdingImage.jpg")

# Check if the image was successfully loaded
if image is None:
    print("Unable to load the image.")
    exit()

# Define the structuring element for erosion
kernel_size = 5
structuring_element = cv2.getStructuringElement(cv2.MORPH_RECT, (kernel_size, kernel_size))

# Perform image erosion
eroded_image = cv2.erode(image, structuring_element)

# Perform image dilation
opened_image = cv2.dilate(eroded_image, structuring_element)

# Display the original image and the opened image
stacked_results = np.hstack((image, opened_image))
cv2.imshow('Opened Image', stacked_results)

# Wait for key press and then close all windows
cv2.waitKey(0)
cv2.destroyAllWindows()
cv2.imwrite("output_images/opened.jpg", stacked_results)
```

> **注意：** 开运算通过腐蚀和膨胀来消除图像中的微小突起。

它有助于平滑物体边界并去除图像中微小、孤立的区域。开运算的效果取决于结构元素的大小和形状及其与图像中物体的关系。此代码产生如下输出，如图 4.4 所示。

![图 4.4](img/Figure_4.4.jpg)

图 4.4：左侧是原始图像，右侧是开运算后的图像

### 闭运算

闭运算是开运算的逆操作。这里先进行膨胀，再进行腐蚀。它可以消除前景物体中的小孔洞。闭运算的代码如下：

```python
import cv2
import numpy as np

# Read the input image
image = cv2.imread("input_images/4_ThresholdingImage.jpg")

# Check if the image was successfully loaded
if image is None:
    print("Unable to load the image.")
    exit()

# Define the structuring element for erosion
kernel_size = 5
structuring_element = cv2.getStructuringElement(cv2.MORPH_RECT, (kernel_size, kernel_size))

# Perform image dilation
dilated_image = cv2.dilate(image, structuring_element)

# Perform image erosion
closed_image = cv2.erode(dilated_image, structuring_element)

# Display the original image and the closed image
stacked_results = np.hstack((image, closed_image))
cv2.imshow('Closed Image', stacked_results)

# Wait for key press and then close all windows
cv2.waitKey(0)
cv2.destroyAllWindows()
cv2.imwrite("output_images/closed.jpg", stacked_results)
```

程序以灰度模式读取输入图像，并定义用于闭运算的结构元素。在此示例中，使用了大小为 5x5 的矩形结构元素，但你可以调整`kernel_size`变量来改变结构元素的大小和形状。然后，程序先对图像应用膨胀操作，再对结果图像进行腐蚀。最后，程序使用 OpenCV 的`imshow()`函数显示原始图像和闭运算后的图像。运行程序时，你将看到原始图像和闭运算后的图像并排显示。

> **注意：** 闭运算结合了膨胀和腐蚀，用于填充图像中的间隙和关闭小孔洞。

它有助于平滑物体边界并去除图像中微小、孤立的区域。闭运算的效果取决于结构元素的大小和形状及其与图像中物体的关系。此代码产生如下输出，如图 4.5 所示：

![图 4.5](img/Figure_4.5.jpg)

图 4.5：左侧是原始图像，右侧是闭运算后的图像

形态学操作是计算机视觉中用于形状分析和操作的相对简单但功能强大的工具。它们的通用性、保持物体边界的能力以及直接的实现方式，使其在各种图像处理任务中至关重要，有助于提取有意义的信息并增强对图像的分析和理解。

## 阈值化

阈值化是计算机视觉中的一种基本技术，用于根据像素强度将物体或感兴趣区域从图像中分离出来。它是一种简单而强大的方法，依赖于指定的阈值来确定像素属于前景还是背景。在阈值化中，图像中的每个像素都与阈值进行比较。如果像素强度高于阈值，则将其分配给前景；否则，分配给背景。此过程有效地创建了一个二值图像，其中前景像素代表物体或感兴趣区域。阈值化在图像处理任务中有多种应用，例如图像分割、物体检测和特征提取。当所需物体与背景具有明显的强度特征时，它特别有用。

选择合适的阈值对于获得准确结果至关重要。存在不同的阈值化技术，包括全局阈值化、自适应阈值化和 Otsu 阈值化。这些方法根据局部或全局图像特征自动确定阈值，从而提高分割的准确性。虽然阈值化是一种简单的技术，但它有局限性。它假设前景和背景像素的强度分布是分离良好的，这在复杂图像中可能并非总是如此。光照变化、噪声和不均匀的背景会影响阈值化过程，导致结果不准确。为了克服这些局限性，可以采用更高级的技术，例如多级阈值化和多颜色通道阈值化。这些方法利用额外的信息来细化分割结果并处理更复杂的场景。

让我们通过一个简单的代码来看看它的实际应用。对图 4.1 中的图像应用不同的阈值化算法会产生不同的结果。以下代码对该图像执行阈值化：

```python
import cv2
import numpy as np
import sys

# Read the input image
image = cv2.imread("input_images/4_ThresholdingImage.jpg", 0)

# Check if the image was successfully loaded
if image is None:
    print("Unable to load the image.")
    sys.exit()

# Get the thresholding level from command line argument
threshold_level = int(sys.argv[1])

# Apply different thresholding algorithms
ret, thresh_binary = cv2.threshold(image, threshold_level, 255, cv2.THRESH_BINARY)
ret, thresh_binary_inv = cv2.threshold(image, threshold_level, 255, cv2.THRESH_BINARY_INV)
ret, thresh_trunc = cv2.threshold(image, threshold_level, 255, cv2.THRESH_TRUNC)
ret, thresh_tozero = cv2.threshold(image, threshold_level, 255, cv2.THRESH_TOZERO)
ret, thresh_tozero_inv = cv2.threshold(image, threshold_level, 255, cv2.THRESH_TOZERO_INV)
ret, thresh_otsu = cv2.threshold(image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

stacked_results = np.hstack((thresh_binary, thresh_binary_inv, thresh_trunc, thresh_tozero, thresh_tozero_inv, thresh_otsu))
# Create a window to display the thresholded images
cv2.namedWindow('Thresholding', cv2.WINDOW_NORMAL)
cv2.imshow('Thresholding', stacked_results)

# Wait for a key press and then close the window
cv2.waitKey(0)
cv2.destroyAllWindows()
```

30. `cv2.waitKey(0)`

31. `cv2.destroyAllWindows()`

33. `cv2.imwrite("output_images/thresholding.jpg", stacked_results)`

让我们看看上述代码在不同阈值水平上的结果。该程序对输入图像应用不同的阈值算法（二值化、反二值化、截断、阈值化为零、反阈值化为零和 Otsu），并指定阈值水平。然后，它通过水平堆叠所有阈值图像来创建一个复合图像。阈值限制为 127 的阈值化结果请参见图 4.6。从左到右使用的算法依次是二值化、反二值化、截断、阈值化为零、反阈值化为零和 Otsu。请参考下图：

![](img/Figure_4.6.jpg)

图 4.6：阈值限制为 127 的阈值化结果

阈值限制为 64 的阈值化结果请参见图 4.7。从左到右使用的算法依次是二值化、反二值化、截断、阈值化为零、反阈值化为零和 Otsu。请参考下图：

![](img/Figure_4.7.jpg)

图 4.7：阈值限制为 64 的阈值化结果

阈值化是计算机视觉中一种基础而强大的技术，用于根据像素强度将对象或感兴趣区域从图像中分离出来。它广泛应用于各种图像处理任务，并作为更高级分割算法的基础。然而，在处理复杂图像或具有挑战性的条件时，考虑阈值化的局限性并探索先进技术非常重要。

### 检测边缘和角点

接下来我们将讨论边缘和角点检测这两种基本技术。这些技术用于识别和定位图像中的重要特征。这些特征在各种图像处理任务中起着至关重要的作用，例如对象识别、图像拼接和三维重建。

边缘检测旨在识别像素强度的突然变化，这些变化通常对应于对象边界或重要的图像结构。它有助于提取图像中对象的轮廓或剪影。流行的边缘检测算法包括 Canny 边缘检测器、Sobel 算子和拉普拉斯高斯（LoG）算子。

另一方面，角点检测侧重于识别图像梯度的急剧变化，这些变化代表边缘的交点或对象的角点。角点是独特的特征，可用于图像配准、跟踪和匹配。著名的角点检测算法包括 Harris 角点检测器、Shi-Tomasi 角点检测器和加速段测试特征（FAST）角点检测器。

虽然边缘检测更侧重于捕捉连续的边界，但角点检测旨在识别离散的、局部化的特征。因此，边缘检测算法通常对噪声更敏感，可能产生较粗的边缘，而角点检测算法对噪声更鲁棒，可以提供精确的角点位置。

边缘和角点检测算法都依赖于对图像梯度和局部图像属性的分析。它们通常涉及导数计算、卷积和阈值化操作，以识别所需的特征。它们为后续处理步骤（如分割、对象识别和跟踪）提供了重要线索。然而，它们在处理复杂场景、遮挡和变化的光照条件时可能会遇到困难。此外，参数的选择和调整会显著影响检测结果。

以下代码对图 4.1 所示的图像应用了 Canny 边缘检测、Sobel 边缘检测和拉普拉斯边缘检测算法：

```python
import cv2
import numpy as np
import sys

# Read the input image
image = cv2.imread("input_images/4_ThresholdingImage.jpg")

# Check if the image was successfully loaded
if image is None:
    print("Unable to load the image.")
    sys.exit()

# Convert the image to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply different edge detection algorithms
canny_edges = cv2.Canny(gray, 100, 200)
sobel_x = cv2.Sobel(gray, cv2.CV_64F, 1, 0, ksize=3)
sobel_y = cv2.Sobel(gray, cv2.CV_64F, 0, 1, ksize=3)
laplacian_edges = cv2.Laplacian(gray, cv2.CV_64F, ksize=3)

# Create a window to display the images
cv2.namedWindow('Edge Detection', cv2.WINDOW_NORMAL)

# Display the original image and edge detection results side by side
stacked_results = np.hstack((canny_edges, sobel_x, sobel_y, laplacian_edges))
cv2.imshow('Edge Detection', stacked_results)

# Wait for a key press and then close the window
cv2.waitKey(0)
cv2.destroyAllWindows()

cv2.imwrite("output_images/edge_detect.jpg", stacked_results)
```

该程序读取输入图像，将其转换为灰度图，并应用不同的边缘检测算法，如 Canny、Sobel（x 和 y 梯度）和拉普拉斯。然后，使用`addWeighted()`将检测到的边缘叠加到原始图像上以组合图像。最后，使用 OpenCV 的`imshow()`函数显示结果，该结果展示了叠加了边缘的原始图像。图 4.8 显示了此代码的结果。如图所示，这些算法在边缘检测上产生了不同的结果。从左到右使用的算法依次是 Canny、x 轴导数的 Sobel、y 轴导数的 Sobel 和拉普拉斯。请参考下图：

![](img/Figure_4.8.jpg)

图 4.8：边缘检测结果

边缘和角点检测是计算机视觉中用于识别重要图像特征的重要技术。它们构成了众多图像处理应用的基础，并使得后续的图像分析和解释成为可能。理解这些技术及其优势和局限性，对于在计算机视觉任务中有效处理图像至关重要。

### 图像变换

图像变换是计算机视觉和图像处理中的基本操作，涉及修改图像的外观或几何属性。这些变换可以应用于实现各种目标，例如校正畸变、改变视角、增强或操作图像内容，以及为后续分析准备图像。

几何变换通常用于修改图像中像素的空间排列。一些常见的几何变换包括缩放（调整大小）、旋转、平移（移动）和错切。这些变换可用于修改图像中对象的大小、方向、位置和形状。仿射变换是一种保持平行线和距离比例的几何变换。它们包括平移、旋转、缩放和错切。仿射变换广泛应用于图像对齐、配准和透视校正等任务。非仿射变换，如投影变换，会引入透视失真，并允许对图像几何进行更复杂的修改。投影变换特别适用于图像变形、三维重建和虚拟现实应用等任务。除了几何变换，还有各种图像增强和操作技术，例如对比度调整、亮度校正、颜色操作和滤波。这些变换可用于改善视觉质量、增强特定图像特征或从图像中提取相关信息。

图像变换是通过操作图像像素值的数学运算和算法来实现的。OpenCV 提供了内置函数和方法来高效地执行这些变换。

### 区域生长

区域生长是一种基于像素相似性进行图像分割的技术。它旨在将具有相似特征（如颜色或强度）的相邻像素分组为有意义的区域或对象。区域生长算法从一个初始种子像素或一组种子开始，并根据预定义的相似性准则迭代地将相邻像素添加到区域中。此过程持续进行，直到没有更多像素满足相似性准则或达到停止条件。该算法利用像素的空间连通性来形成连贯的区域。它利用了图像中的对象通常表现出空间连续性这一事实，即相邻像素往往具有相似的属性。

区域生长可用于各种应用，包括图像分割、对象提取和边界检测。它通过将具有相似特征的像素分组，实现从图像中提取有意义结构的目的。区域生长的成功取决于种子像素的选择和相似性准则的定义。仔细选择种子和适当的相似性度量对于获得准确可靠的结果至关重要。区域生长算法可以适应处理不同类型的图像，例如灰度图像或彩色图像。它们还可以结合额外的约束条件，例如梯度信息或纹理特征，以增强分割过程。
