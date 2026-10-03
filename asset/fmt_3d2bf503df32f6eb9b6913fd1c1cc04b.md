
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
