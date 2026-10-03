
# 使用 TensorFlow 和 Keras 的 NeRF 的计算机图形和深度学习：第 1 部分

> 原文：<https://pyimagesearch.com/2021/11/10/computer-graphics-and-deep-learning-with-nerf-using-tensorflow-and-keras-part-1/>

几天前，在浏览我的图片库时，我看到了三张图片，如图 1 所示。

我们可以看到，这些照片是一个楼梯，但从不同的角度。我拍了三张照片，因为我不确定仅凭一张照片就能捕捉到这美丽的一幕。我担心我会错过正确的视角。

这让我想到，“如果有一种方法可以从这些照片中捕捉整个 3D 场景，会怎么样？”

这样，你（我的观众）就能确切地看到我那天所看到的。

在 [NeRF：将场景表示为用于视图合成的神经辐射场中，Mildenhall 等人（2020）](https://arxiv.org/abs/2003.08934) 提出了一种方法，事实证明这正是我所需要的。

让我们看看通过复制论文的方法我们取得了什么，如图 **图 2** 所示。例如，给算法一些不同视角的一盘热狗的图片（*上*）就可以精确地生成整个 3D 场景（*下*）。

神经辐射场（NeRF）汇集了**深度学习**和**计算机图形学**。虽然我们 PyImageSearch 已经写了很多关于深度学习的文章，但这将是我们第一次谈论计算机图形学。这个系列的结构将最适合初学者。***我们期望没有计算机图形学知识的人***。

***注：*** *一个更简单的 NeRF 实现为我们赢得了* [*TensorFlow 社区聚焦奖*](https://twitter.com/TensorFlow/status/1466150113814929413) *。*

**要了解计算机图形学和图像渲染，*继续阅读。***

---

## 使用 TensorFlow 和 Keras 的 NeRF 的计算机图形学和深度学习：第 1 部分

计算机图形学是现代技术的奇迹之一。渲染真实 3D 场景的应用范围从电影、太空导航到医学。

本课是关于使用 TensorFlow 和 Keras 的 NeRF 的计算机图形和深度学习的 3 部分系列的第 1 部分：

*   使用 TensorFlow 和 Keras 的 NeRF 的计算机图形学和深度学习：第 1 部分（本教程）
*   使用 TensorFlow 和 Keras 的 NeRF 的计算机图形学和深度学习：第二部分（下周教程）
*   使用 TensorFlow 和 Keras 的 NeRF 的计算机图形学和深度学习：第 3 部分

在本教程中，我们将涵盖计算机图形世界中的相机工作。我们还将向您介绍我们将要工作的数据集。

我们将本教程分为以下几个小节：

*   **世界坐标框架：** 表示物理的 3D 世界
*   **摄像机坐标框架：** 表示虚拟 3D 摄像机世界
*   **坐标变换：** 从一个坐标系映射到另一个坐标系
*   **投影变换：** 在 2D 平面（相机传感器）上形成图像
*   **数据集：** 了解 NeRF 的数据集

想象一下。你带着相机出去，发现了一朵美丽的花。你想想你想捕捉它的方式。现在是时候调整相机方向，校准设置，并点击图片。

将世界场景转换为图像的整个过程被封装在一个通常称为**前向成像模型**的数学模型中。我们可以将模型可视化在**图 3** 中。

前向成像模型从**世界坐标框架**中的一点开始。然后我们使用**坐标转换**将它转换到**摄像机坐标框架**。之后，我们使用**投影变换**将摄像机坐标变换到**图像平面**上。

---

### 世界坐标框架

我们在现实世界中看到的所有形状和物体都存在于 3D 参照系中。我们称这个参考系为世界坐标系统。使用这个框架，我们可以很容易地定位三维空间中的任何点或物体。

让我们来点 `P`，在 3D 空间中如图 **图 4** 所示。

在这里，`x̂_w`、`ŷ_w` 和 `ẑ_w` 代表世界坐标框架中的三个轴。点 `P` 的位置通过向量 `X_w` 表示。

```
X_w = [x_w, y_w, z_w]^T
```

---

### 摄像机坐标框

和世界坐标系一样，我们有另一个参照系，叫做相机坐标系，如图 **图 5** 所示。

***这一帧位于摄像机*** 的中心。与世界坐标框架不同，这不是一个静态的参考框架。我们可以像移动相机拍照一样移动这个框架。

同一点 `P`，从 **图 4** 中，现在可以用两个参照系来定位，如图 **图 6** 所示。

而在世界坐标框架中，该点由 `X_w` 向量定位，在相机坐标框架中，它由 `X_c` 向量定位，如图 **图 6** 所示。

```
X_c = [x_c, y_c, z_c]^T
```

***注：*** *点的位置 `P` 不变。只是看待这个点的方式随着参照系的变化而变化。*

---

### 坐标变换

我们建立了两个坐标框架：世界和相机。现在让我们定义两者之间的映射。

让我们来点 `P`，从 **图 6** 中。我们的目标是在相机坐标 `X_c` 和世界坐标 `X_w` 之间建立一座桥梁。

从 **图 5**，我们可以说

```
X_c = R × (X_w - C_w)
```

在哪里

*   `R` 表示摄像机坐标框架相对于世界坐标框架的方向。方向由矩阵表示。

```
R = [[r11, r12, r13],
     [r21, r22, r23],
     [r31, r32, r33]]
```

`[r11, r12, r13]` → 世界坐标系中的 `x_c` 方向。

`[r21, r22, r23]` → 世界坐标系中的 `y_c` 方向。

`[r31, r32, r33]` → 世界坐标系中 `z_c` 的方向。

*   `C_w` 代表摄像机坐标框架相对于世界坐标框架的位置。位置由向量表示。

我们可以将上面的等式展开如下

```
X_c = R × (X_w - C_w)
⇒ X_c = R × X_w - R × C_w
⇒ X_c = R × X_w + t
```

其中 `t` 表示平移矩阵 `-(R × C_w)`。两个坐标系之间的映射已经设计出来，但尚未完成。在上面的等式中，我们有一个矩阵乘法以及一个矩阵加法。如果可能的话，我们总是更倾向于将事物压缩为单个矩阵乘法。为此，我们将使用一个称为[齐次坐标](https://en.wikipedia.org/wiki/Homogeneous_coordinates)的概念。

齐次坐标系允许我们将一个 `N` 维点 `x = [x_0, x_1, ..., x_n]` 表示在一个 `N+1` 维空间 `x̃ = [x̃_0, x̃_1, ..., x̃_n, w]` 中，带有一个虚构变量 `w ≠ 0`，使得

```
x_0 = x̃_0 / w, x_1 = x̃_1 / w, ..., x_n = x̃_n / w
```

使用齐次坐标系我们可以转换 `X_w`（3D）到 `X̃_w`（4D）。

```
X_w ≡ [x, y, z, 1]^T ≡ [wx_w, wy_w, wz_w, w]^T ≡ [x̃, ỹ, z̃, w]^T ≡ X̃_w
```

有了齐次坐标，我们可以把方程压缩成矩阵乘法。



## 相机外参矩阵

![$\tilde{X}_c = \begin{bmatrix} x_c\\ y_c\\ z_c\\ 1\\ \end{bmatrix} = \begin{bmatrix} R & t \\ 0 & 1 \\ \end{bmatrix} \times \tilde{X}_w = \begin{bmatrix} r_{11} & r_{12} & r_{13} & t_x\\ r_{21} & r_{22} & r_{23} & t_y\\ r_{31} & r_{32} & r_{33} & t_z\\ 0 & 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x_w\\ y_w\\ z_w\\ 1\\ \end{bmatrix} \Rightarrow \boxed{ \tilde{X}_c = C_{ex} \times \tilde{X}_w}$](img/bf15e602243542ca9789007692828a32.png)

其中 $C_{ex}$ 是包含相机坐标系的方向和位置的矩阵。我们可以称这个矩阵为**相机外参**，因为它表示旋转和平移等值，这两者都是相机的外部属性。

![$C_{ex} = \begin{bmatrix} r_{11} & r_{12} & r_{13} & t_x\\ r_{21} & r_{22} & r_{23} & t_y\\ r_{31} & r_{32} & r_{33} & t_z\\ 0 & 0 & 0 & 1 \end{bmatrix}$](img/cf1b370e85abedb7ea55e6de1eabc78d.png)

---

### 射影变换

我们从一个点 $P$ 及其（齐次）世界坐标 $\tilde{X}_w$ 开始。借助相机外参矩阵 $C_{ex}$，$\tilde{X}_w$ 被变换为其（齐次）相机坐标 $\tilde{X}_c$。

现在我们来到从 3D 相机坐标 $\tilde{X}_c$ 实际生成图像的最终阶段，如图 7 所示。

要理解射影变换，我们唯一需要的就是相似三角形。我们来做一个类似三角形的入门。

我们已经在图 8 和图 9 中看到了类似的三角形。具有相似的三角形：

![$\displaystyle\frac{AB}{A' B'} = \displaystyle\frac{CB}{C' B'}$](img/25f1afe140a5def1b8397910de0e6bce.png)

是的，你猜对了，$AB'C'$ 和 $ABP$ 是图 10 中的相似三角形。

从相似三角形的性质，我们可以推导出：

![$\displaystyle\frac{x_i}{f} = \displaystyle\frac{x_c}{z_c}; \space \displaystyle\frac{y_i}{f} = \displaystyle\frac{y_c}{z_c}$](img/0887e274e65aaf1cdc2a876984448e26.png)

因此，它遵循：

![$x_i = f\displaystyle\frac{x_c}{z_c}\\ \space \\ y_i = f\displaystyle\frac{y_c}{z_c}\\$](img/80b56c2c61a859a6a6a52cd20c8c38fb.png)

现在，重要的是要记住，实际的图像平面不是虚拟平面，而是图像传感器阵列。3D 场景落在该传感器上，这导致图像的形成。因此 $x_i$ 和 $y_i$ 在图像平面中可以用像素值 $u,v$ 代替。

![$u = f\displaystyle\frac{x_c}{z_c} \\ \space \\ v = f\displaystyle\frac{y_c}{z_c} \\$](img/dea77942f046f0a4323db8993320b147.png)

图像平面中的像素从左上角 `(0, 0)` 开始，因此也需要相对于图像平面的中心移动像素。

![$u = f\displaystyle\frac{x_c}{z_c} + o_x \\ \space \\ v = f\displaystyle\frac{y_c}{z_c} + o_y$](img/e39a7561b81916d7b2ec4b395a6b42ff.png)

在这里，$o_x$ 和 $o_y$ 是图像平面的中心点。

现在我们有一个来自 3D 摄像机空间的点，用 $u,v$ 来表示在图像平面中。同样为了使矩阵一致，我们必须使用齐次表示来表达像素值。

$u,v$ 的齐次表示，其中 $u = \displaystyle\frac{\tilde{u}}{\tilde{w}}$ 且 $v = \displaystyle\frac{\tilde{v}}{\tilde{w}}$：

![$\begin{bmatrix} u\\ v\\ 1\\ \end{bmatrix} \equiv \begin{bmatrix} \tilde{u}\\ \tilde{v}\\ \tilde{w}\\ \end{bmatrix} \equiv \begin{bmatrix} z_cu\\ z_cv\\ z_c\\ \end{bmatrix}$](img/c9d7418b12f30cf0fff348144003b247.png)

这可以进一步表示为：

![$\begin{bmatrix} z_cu\\ z_cv\\ z_c\\ \end{bmatrix}= \begin{bmatrix} fx_c +z_co_x\\ fy_c +y_co_y\\ z_c\\ \end{bmatrix} = \begin{bmatrix} f & 0 & o_x & 0\\ 0 & f & o_y & 0\\ 0 & 0 & 1 & 0\\ \end{bmatrix} \begin{bmatrix} x_c\\ y_c\\ z_c\\ 1\\ \end{bmatrix}$](img/b930def3a6113cc1778341e030906429.png)

最后，我们有：

![$\begin{bmatrix} \tilde{u}\\ \tilde{v}\\ \tilde{w}\\ \end{bmatrix} = \begin{bmatrix} f & 0 & o_x & 0\\ 0 & f & o_y & 0\\ 0 & 0 & 1 & 0\\ \end{bmatrix} \begin{bmatrix} x_c\\ y_c\\ z_c\\ 1\\ \end{bmatrix}$](img/fbe746c998164db2e894c5e4340dfdb6.png)

这可以简单地表达为：

![$\tilde{u} = C_{in} \times \tilde{x}_c$](img/9b36fd5d4dc0f76ca68a9f7e99bca997.png)

其中 $\tilde{x}_c$ 是包含相机坐标空间中点位置的向量集合，$\hat{u}$ 是包含图像平面上点位置的值的集合。相应地，$C_{in}$ 表示将点从 3D 相机空间映射到 2D 空间所需的一组值。

![$C_{in} = \begin{bmatrix} f & 0 & o_x & 0\\ 0 & f & o_y & 0\\ 0 & 0 & 1 & 0\\ \end{bmatrix}$](img/90373b4e27a14bffb32c86834fb20945.png)

我们可以叫 $C_{in}$ 为**相机内参**，因为它表示焦距和图像平面沿 $x$ 和 $y$ 轴的中心等值，这两者都是相机的内部属性。

---

### 数据集

理论够了！给我看一些代码。

在本节中，我们将讨论我们将要处理的数据。作者开源了他们的数据集，你可以在这里找到它。数据集的链接发表在 [NeRF](https://github.com/bmild/nerf) 的官方知识库中。数据集的结构如图 11 所示。

有两个文件夹，`nerf_synthetic` 和 `nerf_llff_data`。接下来，我们将使用这个系列的合成数据集。

让我们看看 `nerf_synthetic` 文件夹里有什么。`nerf_synthetic` 文件夹中的数据如图 12 所示。

这里有很多人造物体。让我们下载其中一个，看看里面有什么。我们选择了 "ship" 数据集，但是可以随意下载其中的任何一个。

解压缩数据集后，您会发现包含图像的三个文件夹：

- `train`
- `val`
- `test`

以及包含照相机的方向和位置的三个文件：

- `transforms_train.json`
- `transforms_val.json`
- `transforms_test.json`

为了更好地理解 json 文件，我们可以打开一个[空白的 Colab 笔记本](https://research.google.com/colaboratory/)，上传 `transforms_train.json`。我们现在可以对它进行探索性的数据分析。



```py
# import the necessary packages
import json
import numpy as np

# define the json training file
jsonTrainFile = "transforms_train.json"

# open the file and read the contents of the file
with open(jsonTrainFile, "r") as fp:
    jsonTrainData = json.load(fp)

# print the content of the json file
print(f"[INFO] Focal length train: {jsonTrainData['camera_angle_x']}")
print(f"[INFO] Number of frames train: {len(jsonTrainData['frames'])}")

# OUTPUT
# [INFO] Focal length train: 0.6911112070083618
# [INFO] Number of frames train: 100
```

我们从在**线 2 和 3**上导入必要的包`json`和`numpy`开始。

然后我们加载 json 并在**第 6-10 行**读取它的值。

JSON 文件有两个父键，分别叫做`camera_angle_x`和`frames`。我们看到`camera_angle_x`对应于相机的视野，`frames`是每个图像(帧)的元数据集合。

在**第 13 行和第 14 行**，我们打印 json 键的值。**第 17 行和第 18 行**显示输出。

让我们再深入调查一下`frames`。

```py
# grab the first frame
firstFrame = jsonTrainData["frames"][0]

# grab the transform matrix and file name
tMat = np.array(firstFrame["transform_matrix"])
fName = firstFrame["file_path"]

# print the data
print(tMat)
print(fName)

# OUTPUT
# array([[-0.92501402,  0.27488998, -0.26226836, -1.05723763],
#       [-0.37993318, -0.66926789,  0.63853836,  2.5740304 ],
#       [ 0\.        ,  0.6903013 ,  0.72352195,  2.91661024],
#       [ 0\.        ,  0\.        ,  0\.        ,  1\.        ]])
# ./train/r_0
```

我们在第 20 行抓取第一帧。每一帧都是一个字典，包含两个键`transform_matrix`和`file_path`，如**第 23 行和第 24 行**所示。`file_path`是考虑中的图像(帧)的路径，`transform_matrix`是该图像的摄像机到世界矩阵。

在**第 27 行和第 28 行**，我们打印了`transform_matrix`和`file_path`。**第 31-35 行**显示输出。

---

## 汇总

在本教程中，我们研究了计算机图形学中的一些基本主题。这对于理解 NeRF 至关重要。虽然这是基本的，但仍然是向前迈进的重要一步。

我们可以回忆一下我们在**三个简单步骤**中学到的内容:

1. 正向成像模式(拍照)
2. 世界到相机(3D 到 3D)转换
3. 相机到图像(3D 到 2D)转换

此时，我们也熟悉了所需的数据集。这涵盖了所有的先决条件。

下周我们将看看这篇论文的各种基本概念: [NeRF:将场景表示为用于视图合成的神经辐射场](https://arxiv.org/abs/2003.08934)。我们还将学习如何使用 TensorFlow 和 Python 实现这些概念。

我们希望你喜欢这个教程，一定要下载数据集并尝试一下。

### 引用信息

**gothipaty，A. R .，和 Raha， **R.**** “使用 TensorFlow 和 Keras 的 NeRF 的计算机图形学和深度学习:第 1 部分”， *PyImageSearch* ，2021，[https://PyImageSearch . com/2021/11/10/Computer-Graphics-and-Deep-Learning-with-NeRF-using-tensor flow-and-Keras-Part-1/](https://pyimagesearch.com/2021/11/10/computer-graphics-and-deep-learning-with-nerf-using-tensorflow-and-keras-part-1/)

```py
@article{Gosthipaty_Raha_2021_pt1,
    author = {Aritra Roy Gosthipaty and Ritwik Raha},
    title = {Computer Graphics and Deep Learning with {NeRF} using {TensorFlow} and {Keras}: Part 1},
    journal = {PyImageSearch},
    year = {2021},
    note = {https://pyimagesearch.com/2021/11/10/computer-graphics-and-deep-learning-with-nerf-using-tensorflow-and-keras-part-1/},   
}
```

**要下载这篇文章的源代码(并在未来教程在 PyImageSearch 上发布时得到通知)，*只需在下面的表格中输入您的电子邮件地址！***
