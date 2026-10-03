
### PyTorch

```py
### Import necessary packages
from torch import nn

### Squeeze and Excitation Class definition
class SE(nn.Module):
    def __init__(self, channel, reduction_ratio =16):
        super(SE, self).__init__()
        ### Global Average Pooling
        self.gap = nn.AdaptiveAvgPool2d(1)

        ### Fully Connected Multi-Layer Perceptron (FC-MLP)
        self.mlp = nn.Sequential(
            nn.Linear(channel, channel // reduction_ratio, bias=False),
            nn.ReLU(inplace=True),
            nn.Linear(channel // reduction_ratio, channel, bias=False),
            nn.Sigmoid()
        )

    def forward(self, x):
        b, c, _, _ = x.size()
        y = self.gap(x).view(b, c)
        y = self.mlp(y).view(b, c, 1, 1)
        return x * y.expand_as(x)
```

#### TensorFlow

```py
import tensorflow as tf

__all__ = [
    'squeeze_and_excitation_block',
]

def squeeze_and_excitation_block(input_X, out_dim, reduction_ratio=16, layer_name='SE-block'):
    """Squeeze-and-Excitation (SE) Block
    SE block to perform feature recalibration - a mechanism that allows
    the network to perform feature recalibration, through which it can
    learn to use global information to selectively emphasise informative
    features and suppress less useful ones
    """

    with tf.name_scope(layer_name):

        # Squeeze: Global Information Embedding
        squeeze = tf.nn.avg_pool(input_X, ksize=[1, *input_X.shape[1:3], 1], strides=[1, 1, 1, 1], padding='VALID', name='squeeze')

        # Excitation: Adaptive Feature Recalibration
        ## Dense (Bottleneck) -> ReLU
        with tf.variable_scope(layer_name+'-variables'):
            excitation = tf.layers.dense(squeeze, units=out_dim/reduction_ratio, name='excitation-bottleneck')
        excitation = tf.nn.relu(excitation, name='excitation-bottleneck-relu')

        ## Dense -> Sigmoid
        with tf.variable_scope(layer_name+'-variables'):
            excitation = tf.layers.dense(excitation, units=out_dim, name='excitation')
        excitation = tf.nn.sigmoid(excitation, name='excitation-sigmoid')

        # Scaling
        scaler = tf.reshape(excitation, shape=[-1, 1, 1, out_dim], name='scaler')

        return input_X * scaler
```

## 有效网中的 MBConv

MobileNet v2 和 Efficient Nets 采用了压缩激励模块，其中一些最具影响力的工作都使用了移动反向残差模块(MBConv)。高效网络还增加了一个挤压激励模块。

![](img/e91d2e57056ccb79d1935640108592dc.png)

MBConv Blocks in Efficient Nets

在 MBConv 中，压缩激励模块放在最后一个卷积层之前，在该模块的空间卷积之后。这使得它更像是一个不可或缺的部分，而不是一个附件，这正是它最初的目的。SE-Net 的作者进行了消融研究，也测试了这种积分方法，但是他们选择了在最终 1×1 卷积后添加 SE-block 的默认配置。在许多任务中，从标准 ImageNet-1k 数据集上的图像分类到 MS-COCO 数据集上的对象检测，高效的网络被认为是最先进的(SOTA)。这证明了通道注意力的重要性，以及挤压兴奋块的效率。

## 基准

作者在 ImageNet、MS-COCO 和 Places-365 等竞争标准数据集上提供了图像分类、场景分类和对象检测等不同任务的大量结果。下表展示了在上述任务中使用 SE 模块的效率和优势:

#### CIFAR-10 分类任务

| 体系结构 | 香草 | SE-variant |
| --- | --- | --- |
| ResNet-110 | Six point three seven | **5.21** |
| ResNet-164 | Five point four six | **4.39** |
| WRN-16-8 | Four point two seven | **3.88** |
| Shake-Shake 26 2x96d +镂空 | Two point five six | **2.12** |

这里用于比较的度量是分类误差。作者还添加了一种数据增强形式，即 Shake-Shake 网络中的 Cutout，以确认使用 SE-module 时获得的性能改善是否与使用不同的性能增强技术(如数据增强技术)一致。

#### CIFAR-100 分类任务

| 体系结构 | 香草 | SE-variant |
| --- | --- | --- |
| ResNet-110 | Twenty-six point eight eight | **23.85** |
| ResNet-164 | Twenty-four point three three | **21.31** |
| WRN-16-8 | Twenty point four three | **19.14** |
| Shake-Shake 26 2x96d +镂空 | Fifteen point eight five | **15.41** |

#### ImageNet-1k 分类任务

![](img/b8f98e7b8ffe7343a1e60ef4c9e499e0.png)

ImageNet classification performance comparison for standard deep architectures

![](img/c8814afd5436a3183d91ac641fef6b7a.png)

ImageNet classification performance comparison for light mobile architectures

#### 训练动态

![](img/5068e9c91a80e8251ababf4f766916ea.png)

Training curves of different networks with and without Squeeze Excitation (SE).

如上图所示，配备挤压和激励模块的网络显示出一致的改进曲线，从而导致更好的通用性和更高的性能。

#### Places-365 数据集上的场景分类任务

| 体系结构 | 最高错误率 | 前 5 名错误率 |
| --- | --- | --- |
| 地点-365-CNN | Forty-one point zero seven | Eleven point four eight |
| ResNet-152 | Forty-one point one five | Eleven point six one |
| SE-ResNet-152 | **40.37** | **11.01** |

#### 基于快速 RCNN 的 MS-COCO 数据集上的目标检测任务

| 毅力 | AP@IoU=0.5 | 美国联合通讯社(Associated Press) |
| --- | --- | --- |
| ResNet-50 | Fifty-seven point nine | Thirty-eight |
| SE-ResNet-50 | **61.0** | **40.4** |
| ResNet-101 | Sixty point one | Thirty-nine point nine |
| SE-ResNet-101 | **62.7** | **41.9** |

## 缺点

尽管这篇论文本身是革命性的，但它的结构和一些不确定的设计策略存在一些缺陷。

1. 这种方法成本很高，并且在基线模型的基础上增加了大量的参数和触发器。尽管从整体来看，这种开销可能非常小，但已经有许多旨在以极低的成本提供频道关注的新方法，其表现优于 SENets，例如 [ECANet](https://github.com/BangguWu/ECANet) (在 2020 年 CVPR 发布)。

2. 尽管信道注意在参数和 FLOPs 开销方面似乎是有效的，但是一个主要缺陷是缩放操作，其中加权信道向量被广播并被逐元素地应用/乘以输入张量。这个中间广播张量与输入张量具有相同的维度空间，导致记忆复杂度大幅度增加。这使得训练过程更慢并且更加占用内存。

3. 为了降低计算复杂度，在该块的激励模块的 MLP 中存在瓶颈结构，其中通道的数量以指定的减少比率减少。这导致信息丢失，因此不是最佳的。

4. 由于 SENet 仅围绕通过使用专用的全局特征描述符(在这种情况下是全局平均池(GAP ))来提供频道关注，因此存在信息损失，并且所提供的关注是点状的。这意味着所有像素都被统一映射到特征图的空间域中，因此不会区分重要的或确定类别的像素与属于背景的一部分或不包含有用信息的像素。因此，空间注意力的重要性/需要与通道注意力相结合是合理的。同样的一个主要例子是 [CBAM](https://openaccess.thecvf.com/content_ECCV_2018/papers/Sanghyun_Woo_Convolutional_Block_Attention_ECCV_2018_paper.pdf) (在 2018 年 ECCV 发布)。

5. 关于 SENet 有一些不确定的设计策略。作者指出，这超出了本文理解最佳设置的范围，包括 SE 模块的位置整合策略和 MLP 中使用的缩减率。

## 参考

1. [挤压和激励网络，TPAMI 2018。](https://arxiv.org/pdf/1709.01507.pdf)
2. CBAM:卷积块注意模块，ECCV 2018。
3. ECA-Net:深度卷积神经网络的有效通道关注，CVPR 2020。
4. SENet 原始存储库。
