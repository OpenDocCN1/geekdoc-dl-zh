
# 图像数据集中的类别不平衡及其对卷积神经网络的影响

> 原文：<https://blog.paperspace.com/class-imbalance-in-image-datasets/>

在深度学习中处理图像分类任务时，训练集中每个类别的图像数量往往不一样。这种场景被称为**类不平衡**，是在为深度学习任务获取数据时发现的一个极其常见的问题。

**在本文中，我们将研究类不平衡如何以及是否影响模型性能，以及它对评估指标选择的影响。**

## 为什么阶级不平衡？

在大多数情况下，数据集中的阶级不平衡通常是因为这是不可避免的。考虑这样一种情况，例如，人们想要管理一个音频数据集来检测汽车引擎中的机械故障。显然，将需要两个音频等级，一个用于处于完美工作状态的发动机，另一个用于处于缺陷状态的发动机。

不言而喻，与处于故障状态的发动机相比，处于完美工作状态的发动机将有更多的音频样本，并且收集的数据很可能也不会反映这种模式。这实质上建立了一种阶级不平衡，我们试图模拟的情况最终成为少数阶级。这种情况在垃圾邮件检测、欺诈交易检测等数据集中也很明显。

## 模型目标

当为一个特定的任务建立模型时，经常会有一个清晰的目的/目标需要存档。因此，为了简单起见，让我们考虑一个二元分类任务，即只有两个类。二元分类任务可以被定义/描述为真/假任务，并且通常被标记为 1(真/正)或 0(假/负)。该任务的一种流行形式是用于癌症诊断的医学图像分类，其中建立模型以将图像(CT 扫描)分类为癌性(真/正/1)或非癌性(假/负/0)。

因为我们知道模型从来不是 100%准确的，所以在这种性能关键任务中，目标是建立一个假阴性分类率非常低的模型。换句话说，你想要一个将癌变图像归类为非癌变图像的几率非常低的模型。想想看，我们不会因为我们的模型不准确而将癌症患者送回家，那可能会危及生命。

这种模型总是将边缘图像分类为癌症阳性，这很可能产生许多假阳性分类。然而，在实际的医生在场的情况下，通过模型筛选所有的阳性分类，假阳性分类将最终被剔除。这代表了更安全和更有效的权衡。

## 评估指标

在本节中，我们将了解分类任务中的一些评估指标，这将使我们更容易评估模型与手头目标的匹配程度。

### 准确(性)

准确性可能是最流行的分类指标，是正确分类的数据实例占分类实例总数的比例。它通常是一个指针，指示一个模型对其接受训练的数据实例的概括程度，但在大多数情况下，它并不能说明全部情况。它在 0-100 或 0-1(标准化)的范围内测量。

![](img/db8f9424d2bf6b53798a908e479c0edf.png)

### 回忆

召回率也是以与准确度类似的尺度来衡量的，它是真的肯定分类与真的肯定和假的否定分类之和的比率。回忆并不关心模型与数据的吻合程度；相反，它更关心的是测量一个模型给出错误的否定分类的倾向。

![](img/dffe1add534f5a42c041a0c6bfee1d75.png)

回忆分数越接近 100，模型产生假阴性分类的可能性就越小。关于上一节中描述的目标是最小化假阴性的医学成像任务，需要寻找具有高召回率的模型。

### 精确

与前面提到的两个度量标准类似，精度是用 0-100 的标度来衡量的，它被定义为真阳性分类与真阳性和假阳性分类之和的比率。与回忆相反，精确度衡量的是模型给出错误肯定分类的倾向。模型的精度分数越接近 100，产生假阳性分类的可能性就越小。

![](img/71ce4adbd5feb8d99a595c2f74576f81.png)

### F-1 分数

F-1 分数是测量精确度和召回率之间的平衡/折衷的度量。这是两个指标的调和平均值。我们可以在精确度-召回率的权衡对模型的成功不重要的情况下使用这个。例如，癌症诊断就不是这一指标的理想位置。

![](img/45b5522a306ebbe7947438d3d34de68e.png)

## 设置

```py
#  article dependencies
import torch
import torch.nn as nn
import torch.nn.functional as F
import torchvision
import torchvision.transforms as transforms
import torchvision.datasets as Datasets
from torch.utils.data import Dataset, DataLoader
import numpy as np
import matplotlib.pyplot as plt
from tqdm.notebook import tqdm
from tqdm import tqdm as tqdm_regular
import seaborn as sns
from torchvision.utils import make_grid
import random
```

```py
#  setting up device
if torch.cuda.is_available():
  device = torch.device('cuda:0')
  print('Running on the GPU')
else:
  device = torch.device('cpu')
  print('Running on the CPU')
```

我们需要导入这些包来运行本教程。

## 评估评估指标

为了理解这些评估指标，让我们使用一个真实的数据集。为此，我们将使用下面代码单元中加载的 CIFAR-10 数据集。

```py
#  loading training data
training_set = Datasets.CIFAR10(root='./', download=True,
                              transform=transforms.ToTensor())

#  loading validation data
validation_set = Datasets.CIFAR10(root='./', download=True, train=False,
                                transform=transforms.ToTensor())
```

为了设置一个二元分类任务，我们只需要提取这个数据集中包含的 10 个类中的两个。下面的代码单元包含一个提取猫和狗的图像的函数。然后在训练图像中产生有利于猫的 4:1 不平衡(80%猫，20%狗)。然而，在验证图像中不存在不平衡，因为存在相等数量的图像实例。

```py
def extract_images(dataset):
  cats = []
  dogs = []

  for idx in tqdm_regular(range(len(dataset))):
    if dataset.targets[idx]==3:
      cats.append((dataset.data[idx], 0))
    elif dataset.targets[idx]==5:
      dogs.append((dataset.data[idx], 1))
    else:
      pass
  return cats, dogs

#  extracting training images
cats, dogs = extract_images(training_set)
#  creating training data with a 80:20 imbalance in favour of cats
training_images = cats[:4800] + dogs[:1200]
random.shuffle(training_images)

#  extracting validation images
cats, dogs = extract_images(validation_set)
#  creating validation data
validation_images = cats + dogs
random.shuffle(validation_images)
```

### 建造探测器

本节设置了一个假设场景，需要我们稍微配合一下。想象一个只有猫和狗的社区。这里的目标是创建一个深度学习模型，它将在猫收容所的无人安全系统中工作。流浪猫可以走向这个安全系统并被允许进入收容所，而流浪狗则被拒绝进入并被送回。

我们可以将这个模型称为狗检测器，因此狗被标记为 1(阳性)，而猫被标记为 0(阴性)，如上面的代码单元所示。请记住，在我们的数据集中，有 4:1 的不平衡有利于猫。这里的模型目标是创建一个假阴性率低的模型，因为在猫舍养狗是一个坏主意。因此，我们希望最大化召回率。

首先，我们需要定义一个 PyTorch 数据集类，这样我们就可以从上面定义的对象中创建 PyTorch 数据集。

```py
#  defining dataset class
class CustomCatsvsDogs(Dataset):
  def __init__(self, data, transforms=None):
    self.data = data
    self.transforms = transforms

  def __len__(self):
    return len(self.data)

  def __getitem__(self, idx):
    image = self.data[idx][0]
    label = torch.tensor(self.data[idx][1])

    if self.transforms!=None:
      image = self.transforms(image)
    return(image, label)

#  creating pytorch datasets
training_data = CustomCatsvsDogs(training_images, transforms=transforms.Compose([transforms.ToTensor(),
                                                                                 transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))]))
validation_data = CustomCatsvsDogs(validation_images, transforms=transforms.Compose([transforms.ToTensor(),
                                                                                     transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))]))
```

### 训练模拟模型

准备好训练和验证集后，我们可以开始为我们的二元分类任务训练模型。如果准确性是唯一需要关注的指标，那么我们实际上根本不需要训练一个模型。我们需要做的只是简单地定义一个函数作为模拟模型，将训练集中的每个图像实例分类为 cat (0)。使用这个模拟模型，我们将在训练集上获得 80%的准确率，因为所有图像的 80%是猫图像。然而，当在验证集上使用这个模拟模型时，准确率下降到 50%，因为在验证集中只有 50%的图像是猫的。

```py
#  creating a mock model
def mock_model(image_instance, batch_mode=False):
  """
  This function serves as a mock model which classifies
  all images as 0\. If batch_mode=True supply a list of image-label
  pairs as parameter image_instance.
  """
  if not batch_mode:
    classification = 0
    label = image_instance[1].item()
    print(f'model classification = {classification}\ntrue label = {label}')

  else:
    #  extracting true labels
    labels = [x[1] for x in image_instance]
    labels = np.array(labels)

    #  classifying all instances as class 0
    classifications = [0]*(len(image_instance))
    classifications = np.array(classifications)

    #  computing accuracy
    accuracy = (sum(labels==classifications)/len(labels))
    print('model accuracy:')
    return round(accuracy, 3)

#  testing model in batch mode
mock_model(training_data, batch_mode=True)
>>>> model accuracy:
     0.8

#  testing model in batch mode
mock_model(validation_data, batch_mode=True)
>>>> model accuracy:
     0.5
```

因此，我们最终得到了一个在训练集上表现出色的模型，但在未经训练的数据(验证数据)上表现平平。在相同的情况下，尽管我们的模拟模型在训练集上有 80%的准确性，但它在训练集和验证集上的召回率和精确度都为零，因为没有真正的正分类。事实上，根本没有积极的分类(标签 1)。由于我们已经将模型目标定义为构建一个能够最大化召回率的模型，因此该模型不符合我们的模型目标。

### 训练卷积神经网络

如果我们决定训练一个实际的深度学习模型呢？当然，它能够学习两类图像之间的显著特征，并最终具有辨别力？让我们通过构建一个自定义的`ConvNet`来做到这一点，如下面的代码单元格中所定义的。
