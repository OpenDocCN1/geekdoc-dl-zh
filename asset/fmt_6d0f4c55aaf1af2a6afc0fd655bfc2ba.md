

# 在 CIFAR10 数据集上应用模型可解释性算法

> 原文：<https://blog.paperspace.com/illustration-of-integrated-gradients-on-cifar10-dataset/>

## 介绍

像 `Torchvision` 和 `Torchtext` 这样的 `PyTorch` 库支持专门的数据，如计算机视觉和自然语言数据。`torchvision.datasets` 模块演示了如何使用内置类加载数据。使用 `torchvision.datasets` 模块时，您可以通过各种子类从众所周知的数据集中加载图像数据。本教程演示了如何将 `Captum` 库中的模型可解释性算法应用于一个简单的模型和来自 CIFAR 数据集的测试样本。

在本教程中，我们将建立一个基本模型，类似于这里的[所示](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html#sphx-glr-beginner-blitz-cifar10-tutorial-py)。然后，我们将使用 `IntegratedGradients`、`Saliency`、`DeepLift` 和 `NoiseTunnel` 等归因算法将图像的标签归因于输入像素，并将其可视化。在学习本教程之前，需要安装 `torchvision` 和 `captum`。

## 导入库

```py
import matplotlib.pyplot as plt
import numpy as np

%matplotlib inline

import torch
import torchvision
import torchvision.transforms as transforms
import torchvision.transforms.functional as TF
import torch.optim as optim
import torch.nn as nn
import torch.nn.functional as F

from torchvision import models

from captum.attr import IntegratedGradients
from captum.attr import Saliency
from captum.attr import DeepLift
from captum.attr import NoiseTunnel
from captum.attr import visualization as v
```

## 使用数据加载器为培训准备数据

我们通过下面的代码加载测试和训练数据集，定义图像转换器，并支持分类标签类。在使用数据对 NN 模型进行训练和测试之前，可能需要对数据进行一些调整。数据的值可以被标准化以促进训练过程，被补充以产生更广泛的数据集，或者从一种类型的对象改变为张量。

通过使用 `transforms.Compose`，我们定义了一个转换集合。这个类将接受一个转换列表，然后按照给定的顺序应用它们。在这一步中，我们首先将图像转换为张量，然后根据预设的平均值和标准偏差对张量的值进行归一化。`torch.utils.data.DataLoader` 类使批处理变得简单。

一种常见的做法是以“小批量”的方式通过模型输入样本，在每次迭代中重新排列数据以最小化过度拟合，并利用 Python 的多重处理来加速数据检索。一个名为 `DataLoader` 的 iterable 用一个简单的 API 为我们包装了这种复杂性。我们的模型使用两个卷积层、两个最大池层和三个全连接或线性层。

```py
class Net(nn.Module): ## create layers as class attributes
    def __init__(self): ## Parameters initialization with __init__() function
        super(Net, self).__init__() ## call the parent constuctor
        self.conv1 = nn.Conv2d(3, 6, 5) ## Appy our first set of conv layers
        self.pool1 = nn.MaxPool2d(2, 2) ## Apply our first set of max pooling layers
        self.pool2 = nn.MaxPool2d(2, 2) ## Apply our second set of maxpooling layers
        self.conv2 = nn.Conv2d(6, 16, 5) ## second set of conv layers
        self.fc1 = nn.Linear(16 * 5 * 5, 120) ##first set of fully conneted layers
        self.fc2 = nn.Linear(120, 84) ## second set of fullly conneted layers
        self.fc3 = nn.Linear(84, 10) ## third set of fully connected layer
        self.relu1 = nn.ReLU() ## Apply RELU activation function
        self.relu2 = nn.ReLU()
        self.relu3 = nn.ReLU()
        self.relu4 = nn.ReLU()

    def forward(self, x): ## specify how the model handles the data. 
        x = self.pool1(self.relu1(self.conv1(x)))
        x = self.pool2(self.relu2(self.conv2(x)))
        x = x.view(-1, 16 * 5 * 5)
        x = self.relu3(self.fc1(x))
        x = self.relu4(self.fc2(x))
        x = self.fc3(x)
        return x

## Model initialization
net = Net()
```

## 定义损失函数和优化器

接下来，我们需要指定损失函数（也称为标准），以及优化它的技术。损失函数决定了我们的模型表现如何，它用于计算实际结果和预测之间的损失。在训练过程中，我们将调整模型参数，以尽量减少损失。确保在代码中包含您的型号的 `model.parameters()`。本教程将 `CrossEntropyLoss()` 函数与随机梯度下降（SGD）优化器结合使用。以下代码显示了如何使用 `torch.optim` 和 `torch.nn` 包来创建损失函数和优化器。

```py
# Initialize criterion and optimizer
criterion = nn.CrossEntropyLoss()
optimizer = optim.SGD(net.parameters(), lr=0.001, momentum=0.9)
```

## 训练模型

我们在“模型”文件夹中保存了一个预训练模型的版本，以便我们可以加载它，而不必每次都从头开始训练过程。您可以从这里下载：

[https://github.com/pytorch/captum/blob/master/tutorials/models/cifar_torchvision.pt](https://github.com/pytorch/captum/blob/master/tutorials/models/cifar_torchvision.pt)

```py
USE_PRETRAINED_MODEL = True
## If using the pretrained model, load it through the function load_state_dict
if USE_PRETRAINED_MODEL:
    print("Using existing trained model")
    net.load_state_dict(torch.load('models/cifar_torchvision.pt'))
else:
    for epoch in range(5):  # loop over the dataset multiple times

        running_loss = 0.0 ## Resetting running_loss to zero 
        for i, data in enumerate(trainloader, 0): ## restarts the trainloader iterator on each epoch.
            # get the inputs
            inputs, labels = data
            # If you don't reset the gradients to zero before each ##backpropagation run, you'll end up with an accumulation of them. 
            optimizer.zero_grad()

            outputs = net(inputs) ## Carry out the forward pass. 
            loss = criterion(outputs, labels)## loss computation
            loss.backward() ## Carry out backpropagation, and estimate ##gradients. 
            optimizer.step() ## Make adjustments to the parameters according ##to the gradients. 

            # print statistics
            running_loss += loss.item() ## Build up the batch loss so that we ##can get an average across the epoch. 
            if i % 2000 == 1999:    # print every 2000 mini-batches
                print('[%d, %5d] loss: %.3f' %
                      (epoch + 1, i + 1, running_loss / 2000))
                running_loss = 0.0

    print('Finished Training')
    torch.save(net.state_dict(), 'models/cifar_torchvision.pt')
```

- 如果使用预先训练好的模型，通过函数 `load_state_dict()` 加载。如果没有，就跟着程序的其余部分走。
- 对于生成的每一批，输入都被传递到模型中。成功完成正向传递后，它返回计算的输出。
- 我们的下一步是使用 `criterion()` 函数，通过将模型结果（输出）与来自训练数据集的实际值进行比较来计算误差或损失。
- 接下来，我们通过调整模型参数来最小化损失。为此，我们将首先使用 `loss.backward()` 对梯度计算进行反向传播，然后使用 `backward().step()` 执行优化程序，根据已经计算的梯度更新参数。

## 制作一个图像网格

下面的代码加载测试数据集中的大量图像样本，然后进行一些预测。我们使用函数 `torchvision.utils.make_grid()` 来制作图像网格，并显示 groundtruth 和预测标签。一步一步来就行了。

```py
## Define imwshow function
def imshow(img, transpose = True):
    img = img / 2 + 0.5     # unnormalize
    npimg = img.numpy() ## convert image to numpy
    plt.imshow(np.transpose(npimg, (1, 2, 0))) ## The supplied matrix, npimg, ##has to be transposed into numpy with the values of x,y, and z positioned at ##the indexes 1,2,0 respectively. 
    plt.show()
## iterate through the dataset. Each iteration returns a batch of images and ##labels
dataiter = iter(testloader)
images, labels = dataiter.next()
# print images
imshow(torchvision.utils.make_grid(images)) ## Display images with ##torchvision.utils.make_grid() function
print('GroundTruth: ', ' '.join('%5s' % classes[labels[j]] for j in range(4))) ## Display labels for ground truth

outputs = net(images) ## outcome prediction for each batch
_, predicted = torch.max(outputs, 1) ## Find the class index that has the ##highest probability and pick that one. 

print('Predicted: ', ' '.join('%5s' % classes[predicted[j]] ## Display labels for predicted classes
                              for j in range(4)))
```

输出：

![](img/d4904fa7c6a0ea379da353333a14202a.png)

让我们选择一个索引为 `ind` 的测试图像，并对其运行一些属性算法。

```py
ind = 3
input = images[ind].unsqueeze(0) ## adds an additional dimension to the tensor.
input.requires_grad = True
```

**注**：最常用的 `requires_grad_()` 功能是指示亲笔签名开始对张量进行记录操作。如果一个张量具有 `requires_grad=False` 属性（因为它是通过数据加载器或所需的预处理或初始化获得的），调用 `tensor.requires_grad_()` 将导致亲笔签名的开始对张量进行记录操作。

现在，出于解释目的，我们将模型设置为 eval 模式。重要的是要记住，在开始推理之前，您需要执行 `model.eval()` 方法。如果不采取这一步骤，推理结果将是不一致的。

```py
## Set the model in evaluation mode
net.eval()
```

输出：

