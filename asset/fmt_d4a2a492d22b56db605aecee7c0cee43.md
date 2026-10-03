
```python
class Net(nn.Module):
    def __init__(self):
        super(Net, self).__init__()
        self.block1 = nn.Sequential(
            nn.Conv2d(1, 32, 3, 1),
            nn.BatchNorm2d(32),
            nn.ReLU(inplace=True),
            nn.Conv2d(32, 64, 3, 1),
            nn.BatchNorm2d(64),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2),
            nn.Dropout(0.25),
        )
        self.block2 = nn.Sequential(
            nn.Flatten(),
            nn.Linear(9216, 128),
            nn.BatchNorm1d(128),
            nn.ReLU(inplace=True),
            nn.Dropout(0.5),
            nn.Linear(128,10),
            nn.BatchNorm1d(10)
        )

    def forward(self, x):
        x = self.block1(x)
        return self.block2(x)
```

最后，我们使用`Adam`优化器来训练我们的卷积网络。经过一段时间的训练，我们的网络在没有批归一化的情况下在`CIFAR-10`任务上达到了令人印象深刻的`92.3%`准确率，在有批归一化的情况下达到了`96.7%`的准确率。这个结果实际上匹配（并可能超过）当前关于此任务的最先进研究。在下一节中，我们将更仔细地研究学习并可视化我们的网络表现。

## 可视化卷积网络中的学习

从高层次来看，我们可以做的最简单的可视化训练的事情是绘制成本函数和验证错误随训练进展的时间变化。通过比较我们两个网络的收敛速度，我们可以清楚地展示批归一化的好处。训练过程中期的图表如图7-18所示。

## 残差学习与跳跃连接：面向极深网络

过去十年，计算机视觉领域取得了巨大进展，本节我们将介绍其中一项较新的突破。此前，我们讨论了`AlexNet`——它在神经网络方法应用于图像分类方面实现了里程碑式的突破。此后，研究者们不断探索更深的网络架构，期望以此解决图像分类问题。然而，自`AlexNet`取得突破以来，至少有几项权威研究表明，简单地堆叠网络层反而会导致训练准确率*下降*，相比更浅的网络架构表现更差。

尤其值得注意的是，问题甚至不在于过拟合（过拟合通常表现为训练准确率低而验证准确率高），对于参数量如此庞大的网络而言，过拟合本是可理解的。此外，我们甚至可以轻松构建一个与浅层网络性能完全相同的深层网络：只需采用已训练好的浅层网络层，并简单地堆叠执行恒等映射的层即可。令人惊讶的是，通过专门的优化算法训练的网络，其表现反而不如我们这种朴素的构建方式。问题在于，训练会因某些难以解释的原因而停滞，陷入一个无法逃脱的局部最小值。遗憾的是，目前对此现象的理论解释仍有些模糊。

2015年，何恺明等人¹⁶提出了`ResNet34`架构，这一深层架构在各大图像分类竞赛中超越了所有同类模型。该架构包含超过30个可训练层，何恺明等人重新定义了我们训练深层计算机视觉架构的方式。他们的核心贡献在于引入了我们现在所称的*跳跃连接*，该连接将某一层获得的特征向量与当前层之后一两层获得的特征向量相加。更准确地说，假设我们目前处于网络中间，原始输入`x`已被转换为某个中间表示`x'`。跳跃连接会将`x'`与下一层`F(x')`的结果相加，然后再将该表示传递给后续层`G`。因此，`G`看到的不是`F(x')`，而是`F(x') + x'`。需要注意的是，跳跃连接并不一定需要将当前表示与`F`的结果相加。如图7-21所示，我们也可以将`x'`与`G`的结果相加，这样下一层`H`看到的就是`G(F(x')) + x'`，而不仅仅是`G(F(x'))`。

> 16 He et. al. "Deep Residual Learning for Image Recognition." *arXiv Preprint arXiv:1512.03385*. 2015.

![](img/a04d31ba3c3f23a8484b07d88729757b_163_0.png)

图7-21. 此处的跳跃连接跳过了`F`和`G`，将输入到`F`的信号与`G`的输出相加，该输出构成了`H`的输入

![](img/a04d31ba3c3f23a8484b07d88729757b_163_1.png)

这些跳跃连接本质上是恒等映射，因此不会增加任何需要训练的额外参数。此外，由于跳跃连接是恒等映射，在跳跃连接跳过两层的示例中，`x'`和`G(F(x'))`必须具有相同的维度。否则，我们将无法将这两个特征向量相加。这确实对网络架构施加了约束，但我们无论如何都希望构建深层网络，而这种方法非常适合此类网络，因为我们不希望维度下降过快（回顾关于填充的讨论）。

人们自然会问，为什么跳跃连接效果如此显著？毕竟，这看起来只是对普通深层网络架构的一个相当简单的修改。让我们回顾最初的动机：通过实验，研究者们注意到随着网络加深，性能会出现下降。然而，更深的网络至少应该能够达到与较浅网络相当的性能，因为我们可以通过一个朴素的解决方案来实现这一点，即让额外的层执行恒等映射。同样重要的是，要注意到像`AlexNet`这样的较浅网络所学习的表示相当出色，因为就在几年前它们还取得了最先进的性能。如果我们假设深层网络中下游层的表示在相邻层之间只会略有不同——考虑到较浅网络仍然能够学习到非常好的表示，这一假设是合理的——那么优化表示之间的差异（对于所有权重，该差异应接近零）就比试图实现接近恒等映射（这是一种非常特定且不平衡的权重设置）更有意义。

这正是残差连接发挥作用的地方。神经网络的下游层，如`F`和`G`，正在学习的正是这种表示之间的差异，然后将该差异加回传入的表示`x'`，从而获得仅略有不同的表示`G(F(x')) + x'`。这与传统的前馈神经网络范式形成对比，后者试图学习

## 构建具有超人视觉的残差网络

在上一节中，我们讨论了残差连接以及它们如何改善深度神经网络中的梯度流。在本节中，我们将复现一个具有残差连接的神经网络的实现，具体是`He`等人原始论文中的`ResNet34`架构。

`PyTorch`的`Torchvision`库为许多常用的`ResNet`提供了构造器。我们可以用它来创建一个`ResNet34`模型：

```python
from torchvision.models import resnet34

model = resnet34()
```

让我们看看`resnet34`是如何创建残差网络的。

大多数版本的残差网络由以下结构组成：

- 卷积块（`CONV->BN->ReLU->MAXPOOL`）
- 四个残差层
- 一个包含平均池化和线性层的分类器块

每个残差层由一个或多个残差块组成。例如，图7-21中的层`F`和`G`构成一个残差块。以下是`ResNet34`残差块简化实现的`PyTorch`代码：

```python
class ResidualBlock(nn.Module):
    def __init__(self, in_layers, out_layers, downsample=None):
        super(ResidualBlock, self).__init__()
        self.conv1 = nn.Conv2d(in_layers, out_layers,
                               kernel_size=3, stride=1, padding=1)
        self.bn1 = nn.BatchNorm2d(out_layers)
        self.conv2 = nn.Conv2d(out_layers, out_layers,
                               kernel_size=3, stride=1, padding=1)
        self.bn2 = nn.BatchNorm2d(out_layers)
        self.downsample = downsample
        self.relu = nn.ReLU(inplace=True)

    def forward(self, inp):
        # 残差块
        out = self.conv1(inp)
        out = self.bn1(out)
        out = self.relu(out)
        out = self.conv2(out)
        out = self.bn2(out)
        if self.downsample:
            inp = self.downsample(inp)

        # 捷径连接
        out += inp
        return out
```

与上一节类似，`ResNet34`架构中的每个残差块由两个卷积层组成。`downsample`参数允许使用一个可选的下采样函数。下采样的目的是在输入和残差块输出维度不同时，匹配它们的尺寸。

以下是一个下采样器的示例，它将输入的通道数匹配到残差块输出的通道数。请注意，这个下采样器不会改变每个特征图的大小，因为`kernel_size`为`1`且`stride`也为`1`，它仅通过将特征图数量从`64`增加到`128`来影响维度：

```python
downsample = nn.Sequential(
    nn.Conv2d(64, 128, kernel_size=1, stride=1, bias=False),
    nn.BatchNorm2d(128)
)
```

`ResNet34`中四个残差层的残差块数量分别定义为`[3, 4, 6, 3]`。`ResNet34`架构之所以如此命名，是因为它有`33`个卷积层和`1`个全连接层（位于网络末端，作为预测部分）。这`33`个卷积层被安排在四个部分中，分别包含`3`、`4`、`6`和`3`个残差块。为了达到总数`33`，在最开始有一个单独的卷积层作用于原始图像输入（假设有`3`个通道）。

以下`PyTorch`代码初始化了这些组件中的每一个，紧密模仿了官方`PyTorch`对原始论文中各种版本的实现。第一个组件（直到最大池化）作用于原始输入，而后续的每个组件仅在组件之间需要下采样。这是因为，在每个组件内部，每个`ResidualBlock`的输入和输出维度是相同的。虽然我们不会在本节中明确展示，但`kernel_size`为`3`、`stride`为`1`、`padding`为`1`的组合确保了每个特征图的大小从头到尾保持不变。此外，由于每个组件内的特征图数量保持不变，所有维度最终都保持相同：

```python
class ResNet34(nn.Module):
    def __init__(self):
        super(ResNet34, self).__init__()

        self.conv1 = nn.Sequential(
            nn.Conv2d(3, 64, kernel_size=7,
                      stride=2, padding=3, bias=False),
            nn.BatchNorm2d(64),
            nn.ReLU(),
            nn.MaxPool2d(kernel_size=3,
                        stride=2, padding=1)
        )

        # 注意每个ResidualBlock有2个卷积层
        # 连续3个块，6个卷积层
        self.comp1 = nn.Sequential(
            ResidualBlock(64, 64),
            ResidualBlock(64, 64),
            ResidualBlock(64, 64)
        )

        # 连续4个块，8个卷积层
        downsample1 = nn.Sequential(
            nn.Conv2d(64, 128, kernel_size=1,
                      stride=1, bias=False),
            nn.BatchNorm2d(128)
        )
        self.comp2 = nn.Sequential(
            ResidualBlock(64, 128, downsample=downsample1),
            ResidualBlock(128, 128),
            ResidualBlock(128, 128),
            ResidualBlock(128, 128)
        )

        # 连续6个块，12个卷积层
        downsample2 = nn.Sequential(
            nn.Conv2d(128, 256, kernel_size=1, stride=1, bias=False),
            nn.BatchNorm2d(256)
        )
        self.comp3 = nn.Sequential(
            ResidualBlock(128, 256, downsample=downsample2),
            ResidualBlock(256, 256),
            ResidualBlock(256, 256),
            ResidualBlock(256, 256),
            ResidualBlock(256, 256),
            ResidualBlock(256, 256),
        )

        # 连续3个块，6个卷积层
        downsample3 = nn.Sequential(
            nn.Conv2d(256, 512, kernel_size=1, stride=1, bias=False),
            nn.BatchNorm2d(512)
        )
        self.comp4 = nn.Sequential(
            ResidualBlock(256, 512, downsample=downsample3),
            ResidualBlock(512, 512),
            ResidualBlock(512, 512)
        )

        self.avgpool = nn.AdaptiveAvgPool2d((1, 1))
        # ImageNet分类器：1000个类别
        self.fc = nn.Linear(512, 1000)

    def forward(self, inp):
        out = self.conv1(inp)

        out = self.comp1(out)
        out = self.comp2(out)
        out = self.comp3(out)
        out = self.comp4(out)

        out = self.avgpool(out)
        out = torch.flatten(out, 1)
        out = self.fc(out)

        return out
```

在下一节中，我们将介绍计算机视觉领域关于神经风格迁移的一些最新进展。

## 利用卷积滤波器复制艺术风格

在过去的几年里，我们还开发了以更具创造性的方式利用卷积网络的算法。其中一种算法称为*神经风格*。<sup>17</sup> 神经风格的目标是能够获取任意照片，并将其渲染成仿佛是以著名艺术家的风格绘制的。这似乎是一项艰巨的任务，而且如果我们没有卷积网络，我们可能不清楚如何处理这个问题。然而，事实证明，对卷积滤波器的巧妙操作可以在这个问题上产生惊人的效果。

让我们取一个预训练的卷积网络。我们处理三张图像。前两张是内容源`p`和风格源`a`。第三张图像是生成的图像`x`。我们的目标是推导出一个可以反向传播的误差函数，当该函数被最小化时，将完美地结合所需照片的内容和所需艺术品的风格。

我们首先从内容开始。如果网络中的某一层有`k_l`个滤波器，那么它总共产生`k_l`个特征图。让我们将每个特征图的大小称为`m_l`，即特征图的高度乘以宽度。这意味着该层所有特征图中的激活值可以存储在一个大小为`k_l × m_l`的矩阵`F^(l)`中。我们也可以将照片的所有激活值表示在矩阵`P^(l)`中，将生成图像的所有激活值表示在矩阵`X^(l)`中。我们使用原始`VGGNet`的`relu4_2`层：

$$E_{content}(\mathbf{p}, \mathbf{x}) = \sum_{ij} (P_{ij}^{(l)} - X_{ij}^{(l)})^2$$

现在我们可以尝试处理风格。为此，我们构建一个称为*Gram矩阵*的矩阵，它表示给定层中特征图之间的相关性。这些相关性代表了所有特征共有的纹理和感觉，无论我们查看的是哪些特征。为给定图像构建`Gram`矩阵（大小为`k_l × k_l`）的方法如下：

$$\mathbf{G}_{ij}^{(l)} = \sum_{c=0}^{m_l} \mathbf{F}_{ic}^{(l)} \mathbf{F}_{jc}^{(l)}$$
