
### 将卷积转换为计算图

为了计算每个节点输入和参数的偏导数，将其转换为计算图会更容易。这里我将转换之前的 1d 卷积，但这也可以扩展到 2d 卷积。

![](img/Conv1d_Manual_symbolic.png)

这里我们的图将在翻转的卷积核（权重）完全插入到我们的输入窗口的有效情况下创建。

![](img/Simple_1d_Conv_graph.png)

我们将在未来使用这个图来推断卷积层的输入 (`x`) 和权重 (`w`) 的梯度。

### 2d 卷积

扩展到第二维，2d 卷积用于图像滤波器，以及当你想要在图像上找到特定的补丁时。

![](img/Conv2dUsage1.png)

![](img/PatternMatch.png)

### Matlab 和 Python 示例

![](img/MatlabConv2_Example.png)

### 手动操作

首先我们应该翻转卷积核，然后将卷积核滑动到输入信号上。

在手动操作之前，看看展示滑动如何工作的动画。

![](img/Convolution_schematic.gif)

![](img/Conv2d_Manual.png)

### 步幅

默认情况下，当我们进行卷积时，我们每次移动一个像素的窗口（步幅=1），但有时在卷积神经网络中我们会移动多个像素。步幅为 2 用于池化层。

注意到在红色窗口下方移动的比一个像素时间更多。

![](img/Pooling_schematic.gif)

### 2d 的输出大小

如果考虑填充和步幅，卷积的输出大小定义为：

![](img/200d3e57.png)

`F` 是卷积核的大小，通常我们使用方形卷积核，因此 `F` 既是卷积核的宽度又是高度。

### 实现卷积操作

下面的例子将用一个 5x5x3（WxHx3）输入进行卷积，使用以下参数的卷积层 `Stride=2, Pad=1, F=3`（3x3 内核），和 `K=2`（两个滤波器）。我们的输入有 3 个通道，所以我们需要一个 3x3x3 的内核权重。我们有 2 个滤波器（`K=2`），所以我们有 2 个输出激活（3x3x2）。计算输出大小我们有：`(5 - 3 + 2)/2 + 1 = 3`。

![](img/Conv_Example.png)

因此，基本上我们需要计算 2 个卷积，一个用于每个 3x3x3 滤波器（`w0`，`w1`），并记得添加偏差。

![](img/Conv_Vanilla_1.png)

下面的代码（基础版本）不能在实际生活中使用，因为它会很慢。通常，深度学习库会将卷积作为矩阵乘法进行，使用 `im2col`/`col2im`。

```
%% Convolution n dimensions
% The following code is just a extension of conv2d_vanila for n dimensions.
% Parameters:
% Input: H x W x depth
% K: kernel F x F x depth
% S: stride (How many pixels he window will slide on the input)
% This implementation is like the 'valid' parameter on normal convolution

function outConv = convn_vanilla(input, kernel, S)
% Get the input size in terms of rows and cols. The weights should have
% same depth as the input volume(image)
[rowsIn, colsIn, ~] = size(input);

% Get volume dimensio
depthInput = ndims(input);

% Get the kernel size, considering a square kernel always
F = size(kernel,1);

%% Initialize outputs
sizeRowsOut = ((rowsIn-F)/S) + 1;
sizeColsOut = ((colsIn-F)/S) + 1;
outConvAcc = zeros(sizeRowsOut , sizeColsOut, depthInput);

%% Do the convolution
% Convolve each channel on the input with it's respective kernel channel,
% at the end sum all the channel results.
for depth=1:depthInput
    % Select input and kernel current channel
    inputCurrDepth = input(:,:,depth);
    kernelCurrDepth = kernel(:,:,depth);
    % Iterate on every row and col, (using stride)
    for r=1:S:(rowsIn-1)
        for c=1:S:(colsIn-1)
            % Avoid sampling out of the image.
            if (((c+F)-1) <= colsIn) && (((r+F)-1) <= rowsIn)
                % Select window on input volume (patch)
                sampleWindow = inputCurrDepth(r:(r+F)-1,c:(c+F)-1);
                % Do the dot product
                dotProd = sum(sampleWindow(:) .* kernelCurrDepth(:));
                % Store result
                outConvAcc(ceil(r/S),ceil(c/S),depth) = dotProd;
            end
        end
    end
end

% Sum elements over the input volume dimension (sum all the channels)
outConv = sum(outConvAcc,depthInput);
end 
```

### 下一章

下一章我们将学习有关深度学习的内容。

# 卷积神经网络

![](img/ConvnetDiagram.png)

![](img/Conv_Relu_pool_FC.png)

## 介绍

CNN 由过滤器（卷积）输入组成，以获取有用信息。这些卷积层有参数（内核），可以学习这些过滤器，使得这些过滤器自动调整以从手头的任务中提取最有用的信息，而不需要特征选择。CNN 更适合处理图像。普通神经网络不太适合图像分类问题。

## 普通神经网络的比较

在普通神经网络中，我们需要将图像转换为单个 1d 向量 ![](img/49e0430d.png)，然后将这些数据发送到完全连接的隐藏层。在这种情况下，每个神经元将每个神经元具有 ![](img/51d4cd80.png) 参数。

![](img/WeightSharing.png)

## 常见的架构

通常模式 `[CONV->ReLU->Pool->CONV->ReLU->Pool->FC->Softmax_loss(在训练期间)]` 是相当常见的。

![](img/Common_CNN_Arch.png)

## 主要演员卷积层

卷积神经网络中最重要的操作是卷积层，想象一下一个 32x32x3 图像，如果我们将这个图像与一个 5x5x3 卷积（滤波器的深度必须与输入的深度相同）卷积，结果将是一个激活地图 28x28x1。

![](img/ezgif.com-optimize.gif)

过滤器将在整个图像中寻找特定的东西，这意味着它将在整个图像中寻找一个模式，只需要一个滤波器。

![](img/Conv11.PNG)

现在考虑我们希望我们的卷积层查找 6 个不同的东西。在这种情况下，我们的卷积层将有 6 个 5x5x3 滤波器。每一个都在图像上寻找一个特定的模式。

![](img/Conv2.PNG)

顺便说一句，卷积本身是一种线性操作，如果我们不想遭受线性分类器的相同问题，我们需要在卷积层末尾添加一个非线性层。（通常是 `Relu`）

使用卷积作为模式匹配的另一个重要点是，我们要在图像上搜索的物体的位置是无关紧要的。在神经网络的情况下，模型/假设将在训练期间物体所在的确切位置学习一个对象。

## 卷积层超参数

这些是用于配置卷积层的参数：

+   核大小（`K`）：越小越好（但如果是在第一层，会占用大量内存）
+   步幅（`S`）：核窗口将滑动的像素数（通常为 1，在卷积层中，池化层为 2）
+   零填充（`pad`）：在图像边界上放置零以使卷积输出大小与输入大小相同（`F=1, PAD=0`；`F=3, PAD=1`；`F=5, PAD=2`；`F=7, PAD=3`）
+   滤波器数量（`F`）：卷积层将寻找的模式数量。

## 输出大小

默认情况下，卷积输出将始终比输入小。要避免这种行为，我们需要使用填充。要计算卷积输出（激活图）大小，我们需要使用以下公式：

![](img/36938e90.png)

![](img/b60caaa0.png)

## 可视化卷积

这里我们将看到一些示例，演示卷积窗口在输入图像上滑动并更改一些超参数。

#### 不带填充且步幅为 1 的卷积

这里我们有一个输入 4x4 与一个滤波器 3x3（`K=3`）卷积，步幅（`S=1`）和填充（`pad=0`）。

![](img/no_padding_no_strides.gif)

#### 带填充和步幅为 1 的卷积

现在我们有一个输入 5x5 与一个滤波器 3x3（`k=3`）卷积，步幅（`S=1`）和填充（`pad=1`）。在某些库中，有一个功能总是计算正确数量的填充以保持输出空间维度与输入维度“相同”。

![](img/same_padding_no_strides.gif)

## 参数数量（权重）

这里我们展示了如何计算一个卷积层使用的参数数量。我们将用一个简单的例子加以说明：

输入：32x32x3，32x32 RGB 图像

CONV：核（`F`）：5x5，步幅：1，填充：2，滤波器数量：10

![](img/edc7a412.png)

您可以省略“+1”参数（偏置），以简化计算。

## 内存量

这里我们展示了如何计算卷积层所需的内存量。

输入：32x32x3，32x32 RGB 图像

CONV：核（`F`）：5x5，步幅：1，填充：2，滤波器数量：10，由于我们使用填充，所以我们的输出体积将是 32x32x10，因此内存量为：10240 字节。

因此，内存量基本上只是输出体积尺寸的维度乘积，它是一个 4 维张量。

![](img/41e9054c.png)

其中：

+   ![](img/e768559f.png)：输出批量大小
+   ![](img/48a9667f.png)：输出体积或在卷积情况下滤波器的数量
+   ![](img/fdb9624c.png)：输出激活图的高度
+   ![](img/6b7ff93.png)：输出激活图的宽度

## 1x1 卷积

这种类型的卷积通常用于调整深度，通过合并它们而不改变空间信息。

## 替换大卷积

这里我们解释了级联几个小卷积的效果，在下面的图表中，我们有 2 个 3x3 卷积层。如果从最右边的第二层开始，第二层上的一个神经元具有 3x3 的感受野，而第一层上的每个神经元在输入上创建一个 5x5 的感受野。

所以简单地说，级联可以用来表示更大的卷积。

![](img/CascadingConvolutions.png)

新成功模型的新趋势是使用更小的卷积，例如，一个 7x7 卷积可以被同样深度的 3 个 3x3 卷积替代。由于第一个卷积层和输入文件深度之间的深度不匹配（除非您的第一层只有 3 个滤波器），因此无法在第一卷积层上进行此替换。

![](img/ConvLayer.png)

在上图中，我们用 3 个 3x3 卷积代替了一个 7x7 卷积，注意它们之间有 `relu` 层，所以我们有更多的非线性。此外，我们有更少的权重和乘加操作，所以计算速度会更快。

#### 计算 7x7 卷积的替换

想象一下，一个 7x7 卷积，有 `C` 个滤波器，被用在一个输入体积 `WxHxC` 上，我们可以计算权重的数量为：

![](img/d1009d9b.png)

现在如果我们使用 3 个带有 `C` 个滤波器的 3x3 卷积，我们会得到：

![](img/f12a1879.png)

我们仍然有更少的参数，因为我们需要在层之间使用 `Relu` 打破线性（否则级联的卷积层将表现为单个 3x3 层），我们有更多的非线性，更少的参数和更好的性能。

## 对第一层的替换

如前所述，我们不能在第一层上替换大的卷积。事实上，第一层上的小卷积会导致内存消耗的激增。

为了说明问题，让我们比较一个卷积神经网络的第一层，一个是 3x3 的，有 64 个滤波器，步幅为 1，另一个是深度相同，但是是 7x7 的，步幅为 2，考虑图像大小为 256x256x3。

![](img/6843150f.png)

TODO：步幅和卷积大小如何影响内存消耗

## 继续进行 3x3 替换（瓶颈）

还可以通过称为瓶颈的机制简化 3x3 卷积。这将再次以普通 3x3 卷积的方式表示，但参数较少，非线性更多。

注意，替换是在与上一层相同深度的 3x3 卷积上进行的（在这种情况下是 50x50x64）。

![](img/Conv_Bottleneck.png)

这里我们计算了我们在瓶颈上使用了多少参数，记住，在 3x3 上是 ![](img/3251489b.png)。

![](img/Botleneck_Calc.PNG)

因此瓶颈使用的是 ![](img/b94f9821.png)，这个值较小。

瓶颈也被用在微软的残差网络中。

![](img/ResnetBottleneck.jpg)

打破 3x3xC 卷积的另一个选择是使用 1x3xC，然后是 3x1xC，这在残差 googlenet inception 层中已经被使用。

![](img/Subs_3x3.PNG)

![](img/NewInception.PNG)

## FC -> 卷积层转换

完全连接的层和卷积层之间可以相互转换，但我们更感兴趣的是 `FC->Conv` 转换。这是为了提高性能。
