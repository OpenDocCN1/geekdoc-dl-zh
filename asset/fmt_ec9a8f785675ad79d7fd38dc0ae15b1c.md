

# 用 Python 进行图像分类：CNN 与变形金刚

> 原文：<https://pub.towardsai.net/image-classification-with-python-cnn-vs-transformers-fe509cbbc2d0?source=collection_archive---------0----------------------->

## 计算机视觉 & 用卷积神经网络、迁移学习、ViT、TensorFlow 和 HuggingFace 进行解释

## 摘要

在这篇文章中，我将使用计算机视觉和 Python 来解释 3 种不同的图像分类策略：从头开始构建一个 *CNN*，利用一个预先训练好的模型，并应用尖端的 *Vision Transformers*（*ViT*）。

照片由 [Jamie Street](https://unsplash.com/@jamie452?utm_source=medium&utm_medium=referral) 拍摄，来自 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

[**计算机视觉（CV）**](https://en.wikipedia.org/wiki/Computer_vision) 是人工智能领域研究计算机如何获得对数字图像或视频的高层次理解。CV 始于 20 世纪 60 年代的麻省理工学院，当时一名暑期学生的任务是通过将相机连接到计算机来描述图像中的物体。虽然这个项目不是很成功，但它为几十年来开发现代计算机视觉的实验奠定了基础。

CV 的主要任务是图像分类和目标检测。**图像分类**是根据特定的规则或模型对图像中的像素组进行分类和标记的过程。

本教程比较了著名的 *卷积神经网络* 和最先进的基于注意力的 *Transformers*，它们彻底改变了人工智能的面貌。除此之外，我还将展示如何从头开始构建一个模型，转移学习，并解释模型结果。

我将展示一些有用的 Python 代码，这些代码可以很容易地应用于其他类似的情况（只需复制、粘贴、运行），并通过注释遍历每一行代码，以便您可以复制这个示例（下面是完整代码的链接）。

[DataScience_ArtificialIntelligence_Utils/example_img_classification.ipynb](https://github.com/mdipietro09/DataScience_ArtificialIntelligence_Utils/blob/master/computer_vision/example_img_classification.ipynb)

我将使用“**犬种**”数据集，其中为您提供了几幅不同犬种的图片（链接如下）。

[犬种识别 - Kaggle](https://www.kaggle.com/competitions/dog-breed-identification/overview)

特别是，我将经历：

*   设置：导入包、数据分析、预处理
*   用 *TensorFlow* 从零开始构建 CNN，评估 & 可解释性，数据扩充
*   CNN 迁移学习与 *TensorFlow*，评估 & 可解释性
*   使用预先训练的 *ViT* 和 *Transformers*

## 设置

首先，我需要导入以下库：

```python
## for data
import os
import pandas as pd
import numpy as np
from tqdm.notebook import tqdm

## for plotting
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px

## for metrics
from sklearn import metrics

## for cnn
from tensorflow.keras import models, layers, callbacks #(2.6.0)

## for explainer
from lime import lime_image
from skimage import segmentation

## for vit
import transformers #(4.18.0)
```

当处理图像时，有两个主要的 Python 包：[Pillow](https://pillow.readthedocs.io/en/stable/) 和 [OpenCV](https://github.com/opencv/opencv-python)。它们都执行相同的任务，但后者要快一点，因此我倾向于使用 *OpenCV*（`cv2`）。

```python
## for images
import cv2
```

为了读取数据，应该将图像保存在本地，并加载将图片 id 与其标签进行映射的数据帧。

```python
## for this tutorial I will use a subset of labels
labels = ["scottish_deerhound", "maltese_dog", "afghan_hound", "entlebucher", "bernese_mountain_dog"]

dtf = pd.read_csv("dogs_labels.csv").rename(columns={"breed":"label"})
dtf = dtf[dtf["label"].isin(labels)].sort_values("id").reset_index(drop=True)

dtf["y"] = dtf["label"].factorize(sort=True)[0]
dic_y_mapping = dict(dtf[['y','label']].drop_duplicates().sort_values('y').values)
print(dic_y_mapping)
dtf
```

对于计算机来说，图像只是一个像素矩阵，每个像素是一个代表 RGB 颜色组合的点。换句话说，彩色图像是一个 3D 矩阵，其值在 0 到 255 之间，其中值 0 表示黑色，值 255 表示白色。

我将写下两个有用的函数来加载和绘制这些 3D 数组（`plot` 函数可以应用于单个图像，也可以应用于多个图片）。

让我们在一张图片上尝试一下：

```python
img = load_img(file="data_dogs/0042188c895a2f14ef64a918ed9c7b64.jpg")
plot_imgs(img, "shape: "+str(img.shape))
```

因此，如果我们想分解这张图片的 RGB 通道，我们可以这样做：

```python
lst = []
for i in range(3):
    tmp = np.zeros(img.shape, dtype='uint8')
    tmp[:,:,i] = img[:,:,i]
    lst.append(tmp)

plot_imgs(lst, ["r","g","b"])
```

现在让我们加载整个数据集：

```python
## load all
dirpath = "folder name here"
ext = ['.png','.jpg','.jpeg','.JPG']

lst_imgs = []
errors = 0
for file in tqdm(sorted(os.listdir(dirpath))):
    try:
        if file.endswith(tuple(ext)):
            img = load_img(file=os.path.join(dirpath, file), 
                           ext=ext)
            lst_imgs.append(img)
    except Exception as e:
        print("failed on:", file, "| error:", e)
        errors += 1
        lst_imgs.append(np.nan)
        pass

dtf["img"] = lst_imgs
dtf = dtf[["id","img","label","y"]]
print("check:", len(lst_imgs), "=", len(dtf), " |  Nas:", errors, "=", dtf["img"].isna().sum())
dtf.head()
```

```python
plot_imgs(dtf["img"].head(), dtf["label"].head())
```

在开始研究这些模型之前，有一些**数据分析**要做。具体来说，我将回答 3 个问题：

1. 数据集平衡吗？似乎是这样，不过它很小。

```python
dtf["y"].value_counts().plot(kind="barh", title="Y", figsize=(5,3)).grid(axis='x')
plt.show()
```

2. 既然所有的图像都必须有相同的形状，那么选择什么样的尺寸才是合适的呢？通常，我会选择最常用的形状，并根据它来调整大小。

```python
width = [img.shape[0] for img in dtf["img"]]
height = [img.shape[1] for img in dtf["img"]]

fig, ax = plt.subplots(nrows=1, ncols=2, figsize=(15,5))

## all
ax[0].scatter(x=width, y=height, color="black")
ax[0].set(xlabel='width', ylabel="height", title="Size distribution")
ax[0].grid()

## zoom
ax[1].scatter(x=width, y=height, color="black")
ax[1].set(xlabel='width', ylabel="height", xlim=[100,700], ylim=[100,700], title="Zoom")
ax[1].grid()

plt.show()
```

```python
## resize
img_size = (500,500)  #<-- 500x500
dtf["img"] = [cv2.resize(img, img_size) for img in dtf["img"]]
plot_imgs(dtf["img"].head(), dtf["y"].head())
```

3. 我应该保留颜色还是转换黑白图像（2D 阵列而不是 3D）？一般来说，如果机器能够处理训练，我会说保留颜色。无论如何，如果有人想检查颜色和类别之间是否存在相关性（即所有 1 都系统地比 0 暗），我建议从每个图像中提取主色，并绘制 RGB 分布。因此，如果有一个模式，图像数据点将出现在集群中。

```python
## try one
i = 0

rgb = dtf["img"][i].copy()
unique, counts = np.unique(rgb.reshape(-1,3), axis=0, return_counts=True)
rgb[:,:,0], rgb[:,:,1], rgb[:,:,2] = unique[np.argmax(counts)]
plot_imgs([dtf["img"][i], rgb], ["image","main color"])
```

```python
## do all
r,g,b,y = [],[],[],[]
for img,label in tqdm(zip(dtf["img"],dtf["y"])):
    unique, counts = np.unique(img.reshape(-1,3), axis=0, 
                               return_counts=True)
    red, green, blue = unique[np.argmax(counts)]
    r.append(red)
    g.append(green)
    b.append(blue)
    y.append(label)

## plot 3D (with plotly)
data = pd.DataFrame({"r":r,"g":g,"b":b,"y":y})
data["y"] = data["y"].astype(str)
fig = px.scatter_3d(data, x='r', y='g', z='b', color='y',
                    labels={"r":"red","g":"green","b":"blue"})
fig.show()
```

最后，我们可以继续进行**预处理**：scale（因为当我们处理神经网络时，数据最好在 0 和 1 之间）并将其分成训练集和测试集。

```python
## scaling
dtf["img"] = dtf["img"]/255

## partitioning
split = 500
X_train = np.array([x for x in dtf["img"].head(split).values])
y_train = np.array([y for y in dtf["y"].head(split).values])

X_test = np.array([x for x in dtf["img"].tail(len(dtf)-split).values])
y_test = np.array([y for y in dtf["y"].tail(len(dtf)-split).values])
```

现在一切都准备好进入模型了。

## 卷积神经网络

[*CNN*](https://en.wikipedia.org/wiki/Convolutional_neural_network) 是一种专门用于处理像素数据的人工神经网络。它们是在 90 年代发明的，但在 2012 年得到了广泛应用，当时技术开始允许重型模型通过利用 GPU 在笔记本电脑上运行（*TensorFlow* 于 2015 年发布）。

**CNN** 解决了一个具体问题：如何从 3D 矩阵中提取特征，这是一个复杂的数据结构。主要思想是算法学习如何用一个数学公式（即均值）来概括一组像素，而不是做手工的特征工程。

