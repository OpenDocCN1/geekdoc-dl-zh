
# 对象检测入门第 1 部分：梯度向量、HOG 和 SS

> 原文：[`lilianweng.github.io/posts/2017-10-29-object-recognition-part-1/`](https://lilianweng.github.io/posts/2017-10-29-object-recognition-part-1/)

我从未在计算机视觉领域工作过，也不知道当自动驾驶汽车被配置为区分停车标志和戴红帽的行人时，这种魔法是如何运作的。为了激励自己深入研究对象识别和检测算法背后的数学，我正在撰写一些关于这个主题“对象检测入门”的帖子。本文，第 1 部分，从图像处理中的超基础概念和一些图像分割方法开始。暂时不涉及深度神经网络。对象检测和识别的深度学习模型将在[第 2 部分](https://lilianweng.github.io/posts/2017-12-15-object-recognition-part-2/)和[第 3 部分](https://lilianweng.github.io/posts/2017-12-31-object-recognition-part-3/)中讨论。

> 免责声明：当我开始时，我将“对象识别”和“对象检测”互换使用。我认为它们并不相同：前者更多地是告诉一个图像中是否存在对象，而后者需要找出对象的位置。然而，它们高度相关，许多对象识别算法为检测奠定了基础。

系列中所有帖子的链接：[[第 1 部分](https://lilianweng.github.io/posts/2017-10-29-object-recognition-part-1/)] [[第 2 部分](https://lilianweng.github.io/posts/2017-12-15-object-recognition-part-2/)] [[第 3 部分](https://lilianweng.github.io/posts/2017-12-31-object-recognition-part-3/)] [[第 4 部分](https://lilianweng.github.io/posts/2018-12-27-object-recognition-part-4/)]。

# 图像梯度向量

首先，我想确保我们能区分以下术语。它们非常相似，密切相关，但并非完全相同。

|  | **导数** | **方向导数** | **梯度** |
| --- | --- | --- | --- |
| 值类型 | 标量 | 标量 | 向量 |
| 定义 | 函数`f(x,y,z,…)`在点`(x_0,y_0,z_0,…)`处的变化率，即该点切线的斜率。 | `f(x,y,z, …)`在单位向量`\vec{u}`方向的瞬时变化率。 | 它指向函数增长速度最快的方向，包含多变量函数的所有偏导数信息。 |

在图像处理中，我们想要知道颜色从一个极端变化到另一个极端的方向（即在灰度图像上从黑到白）。因此，我们想要测量像素颜色上的“梯度”。图像上的梯度是离散的，因为每个像素是独立的，无法进一步分割。

[图像梯度向量](https://en.wikipedia.org/wiki/Image_gradient)被定义为每个单独像素的度量，包含 x 轴和 y 轴上的像素颜色变化。该定义与连续多变量函数的梯度一致，这是所有变量的偏导数向量。假设`f(x, y)`记录位置`(x, y)`处像素的颜色，则像素`(x, y)`的梯度向量定义如下：

```math
\begin{align*} \nabla f(x, y) = \begin{bmatrix} g_x \\ g_y \end{bmatrix} = \begin{bmatrix} \frac{\partial f}{\partial x} \\[6pt] \frac{\partial f}{\partial y} \end{bmatrix} = \begin{bmatrix} f(x+1, y) - f(x-1, y)\\ f(x, y+1) - f(x, y-1) \end{bmatrix} \end{align*}
```

`\frac{\partial f}{\partial x}`项是 x 方向的偏导数，计算为目标左右相邻像素的颜色差异，`f(x+1, y) - f(x-1, y)`。类似地，`\frac{\partial f}{\partial y}`项是 y 方向的偏导数，测量为`f(x, y+1) - f(x, y-1)`，目标上下相邻像素的颜色差异。

图像梯度有两个重要属性：

+ **幅度**是向量的 L2 范数，`g = \sqrt{ g_x² + g_y² }`。
+ **方向**是两个方向上偏导数比率的反正切，`\theta = \arctan{(g_y / g_x)}`。

![](img/33ef74d3621b903d0c4ee4ce46d7f960.png)

图 1。要计算目标像素在位置`(x, y)`处的梯度向量，我们需要知道其四个邻居的颜色（或者根据核心的不同，可能是周围八个像素）。

图 1 中示例的梯度向量是：

```math
\begin{align*} \nabla f = \begin{bmatrix} f(x+1, y) - f(x-1, y)\\ f(x, y+1) - f(x, y-1) \end{bmatrix} = \begin{bmatrix} 55-105\\ 90-40 \end{bmatrix} = \begin{bmatrix} -50\\ 50 \end{bmatrix} \end{align*}
```

因此，

+ 幅度为`\sqrt{50² + (-50)²} = 70.7107`，以及
+ 方向为`\arctan{(-50/50)} = -45^{\circ}`。

对每个像素迭代地重复梯度计算过程太慢了。相反，可以很好地转化为在整个图像矩阵`\mathbf{A}`上应用卷积运算符，使用其中一个特别设计的卷积核。

让我们从图 1 中的 x 方向开始，使用核`[-1,0,1]`沿 x 轴滑动；`\ast`是卷积运算符：

```math
\begin{align*} \mathbf{G}_x &= [-1, 0, 1] \ast [105, 255, 55] = -105 + 0 + 55 = -50 \end{align*}
```

类似地，在 y 方向上，我们采用核`[+1, 0, -1]^\top`：

```math
\begin{align*} \mathbf{G}_y &= [+1, 0, -1]^\top \ast \begin{bmatrix} 90\\ 255\\ 40 \end{bmatrix} = 90 + 0 - 40 = 50 \end{align*}
```

在 python 中尝试这个：

```py
import numpy as np
import scipy.signal as sig
data = np.array([[0, 105, 0], [40, 255, 90], [0, 55, 0]])
G_x = sig.convolve2d(data, np.array([[-1, 0, 1]]), mode='valid')
G_y = sig.convolve2d(data, np.array([[-1], [0], [1]]), mode='valid')
```

这两个函数分别返回`array([[0], [-50], [0]])`和`array([[0, 50, 0]])`。（请注意，在 numpy 数组表示中，90 显示在 40 之前，因此在核心中相应地列出-1 在 1 之前。）

## 常见图像处理卷积核

[普雷维特算子](https://en.wikipedia.org/wiki/Prewitt_operator)：普雷维特算子不仅依赖于四个直接相邻的像素，还利用周围八个像素以获得更平滑的结果。

```math
\mathbf{G}_x = \begin{bmatrix} -1 & 0 & +1 \\ -1 & 0 & +1 \\ -1 & 0 & +1 \end{bmatrix} \ast \mathbf{A} \text{ and } \mathbf{G}_y = \begin{bmatrix} +1 & +1 & +1 \\ 0 & 0 & 0 \\ -1 & -1 & -1 \end{bmatrix} \ast \mathbf{A}
```

[Sobel 算子](https://en.wikipedia.org/wiki/Sobel_operator)：为了更强调直接相邻像素的影响，它们被赋予更高的权重。

```math
\mathbf{G}_x = \begin{bmatrix} -1 & 0 & +1 \\ -2 & 0 & +2 \\ -1 & 0 & +1 \end{bmatrix} \ast \mathbf{A} \text{ and } \mathbf{G}_y = \begin{bmatrix} +1 & +2 & +1 \\ 0 & 0 & 0 \\ -1 & -2 & -1 \end{bmatrix} \ast \mathbf{A}
```

不同的卷积核用于不同的目标，如边缘检测、模糊、锐化等。查看[此维基页面](https://en.wikipedia.org/wiki/Kernel_(image_processing))获取更多示例和参考资料。

## 示例：2004 年的 Manu

让我们对 2004 年 Manu Ginobili 的照片进行一个简单的实验[下载图片{:target="_blank"}]，当时他还有很多头发。为简单起见，照片首先转换为灰度。对于彩色图像，我们只需要分别在每个颜色通道中重复相同的过程。

![](img/a1377b70c65b8e62eb83745d3d318505.png)

图 2。2004 年的 Manu Ginobili 有头发。（图片来源：[Manu Ginobili's bald spot through the years](http://ftw.usatoday.com/2013/05/manu-ginobilis-bald-spot-through-the-years)）

```py
import numpy as np
import scipy
import scipy.signal as sig
# With mode="L", we force the image to be parsed in the grayscale, so it is
# actually unnecessary to convert the photo color beforehand.
img = scipy.misc.imread("manu-2004.jpg", mode="L")

# Define the Sobel operator kernels.
kernel_x = np.array([[-1, 0, 1],[-2, 0, 2],[-1, 0, 1]])
kernel_y = np.array([[1, 2, 1], [0, 0, 0], [-1, -2, -1]])

G_x = sig.convolve2d(img, kernel_x, mode='same')
G_y = sig.convolve2d(img, kernel_y, mode='same')

# Plot them!
fig = plt.figure()
ax1 = fig.add_subplot(121)
ax2 = fig.add_subplot(122)

# Actually plt.imshow() can handle the value scale well even if I don't do
# the transformation (G_x + 255) / 2.
ax1.imshow((G_x + 255) / 2, cmap='gray'); ax1.set_xlabel("Gx")
ax2.imshow((G_y + 255) / 2, cmap='gray'); ax2.set_xlabel("Gy")
plt.show()
```

![](img/17127761825d65d967c663fc9de4fc30.png)

图 3。在示例图像上应用 Sobel 算子卷积核。

您可能会注意到大部分区域是灰色的。因为两个像素之间的差异在-255 和 255 之间，我们需要将它们转换回[0, 255]以供显示目的。一个简单的线性转换（`\mathbf{G}` + 255）/2 会将所有的零（即，常色背景显示梯度无变化）解释为 125（显示为灰色）。

# 方向梯度直方图（HOG）

方向梯度直方图（HOG）是从像素颜色中提取特征以构建对象识别分类器的高效方法。通过了解图像梯度向量的知识，理解 HOG 的工作原理并不难。让我们开始吧！

## HOG 的工作原理

1. 预处理图像，包括调整大小和颜色归一化。
1. 计算每个像素的梯度向量、大小和方向。
1. 将图像分成许多 8x8 像素单元。在每个单元格中，这 64 个单元格的大小值被分组并累加到 9 个无符号方向的桶中（没有符号，因此是 0-180 度而不是 0-360 度；这是基于经验实验的实际选择）。

   为了更好的鲁棒性，如果像素的梯度向量的方向位于两个桶之间，其幅度不会全部分配给更接近的一个，而是在两者之间按比例分配。例如，如果像素的梯度向量幅度为 8，角度为 15 度，则它位于角度 0 和 20 之间的两个桶中，我们将分配 2 给桶 0，6 给桶 20。

   这种有趣的配置使得直方图在图像受到轻微扭曲时更加稳定。

![](img/332464bfa795f8e6a52463939ff90129.png)

图 4\. 如何分割一个梯度向量的幅度，如果其角度在两个角度区间之间。（图片来源：https://www.learnopencv.com/histogram-of-oriented-gradients/）

1. 然后我们在图像上滑动一个 2x2 单元格（因此是 16x16 像素）的块。在每个块区域内，4 个单元格的 4 个直方图被连接成一个 36 个值的一维向量，然后归一化为单位权重。最终的 HOG 特征向量是所有块向量的连接。它可以被输入到像 SVM 这样的分类器中，用于学习目标识别任务。

## 例如：2004 年的 Manu

让我们重复使用前一节中的相同示例图像。记住我们已经计算出整个图像的`\mathbf{G}_x`和`\mathbf{G}_y`。

```py
N_BUCKETS = 9
CELL_SIZE = 8  # Each cell is 8x8 pixels
BLOCK_SIZE = 2  # Each block is 2x2 cells

def assign_bucket_vals(m, d, bucket_vals):
    left_bin = int(d / 20.)
    # Handle the case when the direction is between [160, 180)
    right_bin = (int(d / 20.) + 1) % N_BUCKETS
    assert 0 <= left_bin < right_bin < N_BUCKETS

    left_val= m * (right_bin * 20 - d) / 20
    right_val = m * (d - left_bin * 20) / 20
    bucket_vals[left_bin] += left_val
    bucket_vals[right_bin] += right_val

def get_magnitude_hist_cell(loc_x, loc_y):
    # (loc_x, loc_y) defines the top left corner of the target cell.
    cell_x = G_x[loc_x:loc_x + CELL_SIZE, loc_y:loc_y + CELL_SIZE]
    cell_y = G_y[loc_x:loc_x + CELL_SIZE, loc_y:loc_y + CELL_SIZE]
    magnitudes = np.sqrt(cell_x * cell_x + cell_y * cell_y)
    directions = np.abs(np.arctan(cell_y / cell_x) * 180 / np.pi)

    buckets = np.linspace(0, 180, N_BUCKETS + 1)
    bucket_vals = np.zeros(N_BUCKETS)
    map( lambda (m, d): assign_bucket_vals(m, d, bucket_vals), zip(magnitudes.flatten(), directions.flatten()) )
    return bucket_vals

def get_magnitude_hist_block(loc_x, loc_y):
    # (loc_x, loc_y) defines the top left corner of the target block.
    return reduce( lambda arr1, arr2: np.concatenate((arr1, arr2)), [get_magnitude_hist_cell(x, y) for x, y in zip( [loc_x, loc_x + CELL_SIZE, loc_x, loc_x + CELL_SIZE], [loc_y, loc_y, loc_y + CELL_SIZE, loc_y + CELL_SIZE], )] )
```

以下代码简单地调用函数来构建直方图并绘制它。
