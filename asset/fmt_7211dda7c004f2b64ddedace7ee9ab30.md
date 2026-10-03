
## 第六章

## 案例研究 I

## 图像分类

### 6.1 问题陈述

本案例研究展示了深度学习在图像分类问题中的实际应用。在此，我们使用迁移学习来利用预训练模型进行特征提取的优势。为了训练和测试我们的模型，我们使用了一个包含877张交通标志图像的开源数据集，这些图像被分为四类（交通信号灯、停止、限速和人行横道）。该数据集可在Kaggle网站上获取，并可从[1]下载。本案例研究及本书其他案例研究中呈现的程序结构保持了相似的编码结构，以便于理解。

“道路标志检测”数据为每张图像提供了矩形边界框尺寸，这些尺寸以Pascal虚拟对象类（VOC）XML注释的形式存在于名为`annotations`的下载文件夹中。`annotations`文件夹中有877个已注释的XML文件（`road0.xml`到`road876.xml`），用于标记`image`文件夹中的877张道路图像（`road0.png`到`road876.png`）。案例研究 I 的目标是使用给定的带标签图像训练一个深度学习模型，并使用未知或未见过的交通标志来评估训练好的模型。如果训练得当，该模型应能将任何图像分类为四个类别之一：交通信号灯、停止、限速和人行横道。我们建议本书读者下载数据集，并按照第5章给出的说明以及本章提供的代码来重现结果。

![](img/da9f77d3d9a79b9746b7f45ac2e474ee_88_0.png)

图6.1 使用预训练深度学习网络`ResNet50`进行迁移学习的示意图。

为了识别不同类别的图像，我们使用了预训练模型`ResNet50`[2]。`ResNet50`是残差网络（ResNet）架构的一个流行变体，主要用于图像分类任务。它有五十个隐藏层，并在ImageNet数据集上进行训练。ResNet架构在解决反向传播过程中的梯度消失问题方面非常高效。因此，当有带标签的大型数据集可用时，ResNet及其变体被广泛用作图像分类迁移学习的起点。图6.1展示了使用预训练网络进行迁移学习过程的示意图。在数据集上成功训练和测试后，我们使用了几张随机的道路标志图片（从网上下载）来评估深度学习模型在未见过的图像上的性能。

在接下来的章节中，我们将解释用于训练和测试操作的Python代码。本章中呈现的所有代码均使用Anaconda的Spyder集成开发环境（IDE）编写和执行。需要注意的是，应通过Anaconda Navigator或在`Anaconda Prompt`中执行`spyder`命令来打开Spyder IDE。否则，程序可能找不到PyTorch所需的CUDA环境，并且Spyder控制台中的`torch.cuda.is_available()`命令将返回`False`。

### 6.2 定义默认配置

在大型Python编程任务中，创建能够将相似类型的数据和函数分组的Python类是很方便的。Python中的`类`形成一个对象来维护一组属性。在此程序中，创建了一个新的类变量（`DefaultConfigs`）来设置或定义可在整个程序中使用的重要默认参数（对象）。`DefaultConfigs`类通过`config`变量调用（图6.2），所有类属性都可以使用引用运算符点`.`来访问。这里声明的类对象是`Image_PATH`、`Annot_PATH`和`Model_PATH`，用于分配数据位置并将模型参数保存在该路径中。`num_classes`、`img_width`、`img_height`、`channels`、`lr`（学习率）、`batch_size`、`epochs`和`seed`被定义为分配默认数值。

```python
class DefaultConfigs(object):
    Image_PATH = r"C:\Users\tarigarif\Desktop\Road Sign Detection\archive\images"
    Annot_PATH = r"C:\Users\tarigarif\Desktop\Road Sign Detection\archive\annotations"
    Model_PATH = r"C:\Users\tarigarif\Desktop\Road Sign Detection\archive"
    num_classes = 4
    img_width = 256
    img_height = 256
    channels = 3
    lr = 0.001
    batch_size = 128
    epochs = 20
    seed= 112

config = DefaultConfigs()
```

图6.2 创建一个`DefaultConfigs`类来定义将在整个程序中使用的参数。

### 6.3 随机种子和导入模块/库

本节介绍了运行深度学习所需的主要模块和库。导入了`random`、`numpy`和`torch`库，并使用默认配置中分配的`seed`值设置所有随机种子。`torch`是使用PyTorch框架与深度学习模型所必需的[3]，`numpy`库用于操作多维数组，种子数字用于为程序分配可重复性，其中任何值都可以任意选择。定义了一个函数`set_all_random_seed`，使用图6.2中分配的默认种子来设置`numpy`和`torch`的随机种子。图6.3显示了在Spyder编辑器中导入这些库和函数的命令。

接下来，导入了Python的`os`模块（用于与操作系统交互）、`xml.dom`中的`minidom`（用于访问XML文档）以及`pandas`库（用于数据分析和操作）。图6.3显示了在Spyder编辑器中导入这些模块和库的命令。

接下来，创建了变量`annotations`来定义操作系统中`annotations`文件夹的位置，并使用pandas数据

3. Chollet, F., 等, 2015, “Keras: 为人类设计的深度学习,” https://github.com.

4. Jia, Y., Shelhamer, E., Donahue, J., Karayev, S., Long, J., Girshick, R., Guadarrama, S., and Darrell, T., 2014, “Caffe: 用于快速特征嵌入的卷积架构,” Proceedings of the 22nd ACM International Conference on Multimedia, Association for Computing Machinery, pp. 675–678.

5. Seide, F., and Agarwal, A., 2016, “CNTK: 微软的开源深度学习工具包,” Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, Association for Computing Machinery, p. 2135.

6. Team, T., Al-Rfou, R., Alain, G., Almahairi, A., Angermueller, C., Bahdanau, D., Ballas, N., Bastien, F., Bayer, J., Belikov, A., Belopolsky, A., Bergeron, A., Bergstra, J., Bisson, V., Bleecher Snyder, J., Bouchard, N., Boulanger-Lewandowski, N., Bouthillier, X., and Zhang, Y., 2016, “Theano: 用于快速计算数学表达式的Python框架。” https://arxiv.org/abs/1605.02688.

7. Gibson, A., Nicholson, C., Patterson, J., Warrick, M., Black, A., Kokorin, V., Audet, S., and Eraly, S., 2016, Deeplearning4j: 用于Java和Scala在Hadoop和Spark上的分布式开源深度学习。 https://figshare.com/articles/software/deeplearning4j-deeplearning4j-parent-0_4-rc3_8_zip/3362644/2.

8. 2020, “基于TensorFlow的神经网络库,” https://github.com/deepmind/sonnet.

9. Tokui, S., Okuta, R., Akiba, T., Niitani, Y., Ogawa, T., Saito, S., Suzuki, S., Uenishi, K., Vogel, B., and Vincent, H. Y., 2019, “Chainer: 加速研究周期的深度学习框架,” Proceedings of the 25th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining, Association for Computing Machinery, pp. 2002–2011.

10. Chen, T., Li, M., Li, Y., Lin, M., Wang, N., Wang, M., Xiao, T., Xu, B., Zhang, C., and Zhang, Z., 2015, “MXNet: 用于异构分布式系统的灵活高效的机器学习库,” https://arxiv.org/abs/1512.01274.

11. Dathathri, R., Gill, G., Hoang, L., Dang, H.-V., Brooks, A., Dryden, N., Snir, M., and Pingali, K., 2018, “Gluon: 用于分布式异构图分析的通信优化基底,” Proceedings of the 39th ACM SIGPLAN Conference on Programming Language Design and Implementation, Association for Computing Machinery, pp. 752–768.

12. NVIDIA Corporation, 2023, “您的GPU计算能力,” https://developer.nvidia.com/cuda-gpus.

13. 2023, “开始使用 - 选择偏好并运行命令在本地安装PyTorch，或通过支持的云平台快速开始。” https://pytorch.org/get-started/locally/.

14. VS Revo Group Ltd., 2023, “Revo Uninstaller,” https://www.revouninstaller.com/revo-uninstaller-free-download/.

15. NVIDIA Corporation, 2023, “NVIDIA cuDNN,” https://developer.nvidia.com/cudnn.

16. 2023, “cuDNN支持矩阵,” https://docs.nvidia.com/deeplearning/cudnn/support-matrix/index.html.

17. 2023, “Microsoft Windows的CUDA安装指南,” https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html.

18. 2023, “NVIDIA cuDNN,” https://developer.nvidia.com/cudnn.

19. Bradski, G., 2000, “OpenCV库,” https://opencv.org/

20. 2023, “OpenCV,” https://opencv.org/about/.

21. Jung, A., 等, 2020, “imgaug,” https://github.com/aleju/imgaug.

22. Cadene, R., 2020, “PyTorch的预训练模型,” https://github.com/Cadene/pretrained-models.pytorch.

### 6.4 定义数据集类与属性

定义了一个名为`TrafficDataset`的新类变量，它具有四个不同的属性。这些属性是`images_df`、`augment`、`mode`、`mean`和`std`。这些属性赋值如图6.9所示。`__init__`方法用于设置实例的初始值，`__len__`方法返回`images_df`中图像项目的数量，而`__getitem__`方法使用索引读取图像并为训练创建标签。`augmentor()`方法被`__getitem__`调用，以辅助生成人工图像。它还使用`ToTensor()`将`ndarray`（图像特征）转换为张量，并将像素强度值从0缩放到1 [8]。

在`TrafficDataset`类内部，创建了一个名为`read_images`的方法，用于读取和裁剪图像，裁剪依据是数据集提供的边界框尺寸。然后，裁剪后的图像数据类型被转换为无符号`uint8`格式（0–255），并根据默认配置调整为默认的图像宽度/高度（图6.10）。

```python
class TrafficDataset(Dataset):
    def __init__(self,images_df,base_path,mean,std,augment=True,mode="train"):
        self.images_df = images_df.copy()
        self.augment = augment
        self.mode = mode
        self.mean = mean
        self.std = std

    def __len__(self):
        return len(self.images_df)

    def __getitem__(self,index):
        X = self.read_images(index)

        if not self.mode == "test":
            y = self.images_df.iloc[index].label
        else:
            y = (self.images_df.iloc[index].filename)

        if self.augment:
            X = self.augmentor(X)

        X = T.Compose([T.ToTensor(),T.Normalize(self.mean,self.std)])(X.copy())#please pass a copy of the X here
        return X.float(),y                     # convert the image to floatTensor, as model weights are in floatTensor
```

图6.9 `TrafficDataset`类及`__init__`、`__len__`、`__getitem__`方法。

```python
###########################
#import libraries and set random seeds
import random
import numpy as np
import torch

def set_all_random_seed(seed = config.seed):
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    return seed

print(f'random seed {set_all_random_seed()}')

###########################
#import libraries and read in data and create dataframe
import os                        # to list all files in a folder
from xml.dom import minidom      #to process the XML documents
import pandas as pd              #to create dataframe object
```

图6.3 导入`random`、`numpy`、`torch`、操作系统模块、`minidom`、`pandas`模块，以及一个用于设置随机种子的函数。
