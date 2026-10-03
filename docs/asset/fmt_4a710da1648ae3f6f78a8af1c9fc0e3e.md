
使用线搜索，单次迭代就足以达到最小值。检查各个损失值，我们还看到算法几乎每次探测函数时都会降低损失，而在线搜索之前，情况并非如此。

## 11 模块化神经网络

让我们回忆一下几章前我们构建的网络。它的目的是回归，但其方法不是*线性*的。相反，一个激活函数（ReLU，代表“修正线性单元”）引入了非线性，位于单个隐藏层和输出层之间。在这个原始实现中，“层”只是张量：权重和偏置。你不会惊讶地听到这些将被*模块*取代。

训练过程将如何改变？从概念上讲，我们可以区分四个阶段：前向传播、损失计算、梯度反向传播和权重更新。让我们思考一下我们的新工具将如何融入其中：

- 前向传播，不再是调用张量上的函数，而是调用模型。
- 在计算损失时，我们现在利用 `torch` 的 `nnf_mse_loss()`。
- 梯度反向传播实际上是唯一保持不变的操作。
- 权重更新由优化器负责。

一旦我们做出了这些改变，代码将更加模块化，也更加易读。

### 11.1 数据

作为先决条件，我们生成数据，与上次相同。

```r
# 输入维度（输入特征的数量）
d_in <- 3
# 训练集中的观测数量
n <- 100

x <- torch_randn(n, d_in)
coefs <- c(0.2, -1.3, -0.5)
y <- x$matmul(coefs)$unsqueeze(2) + torch_randn(n, 1)
```

### 11.2 网络

通过 ReLU 激活连接两个线性层，最简单的选择是顺序模块，与我们在模块介绍中看到的非常相似：

```r
# 隐藏层维度
d_hidden <- 32
# 输出维度（预测特征的数量）
d_out <- 1

net <- nn_sequential(
  nn_linear(d_in, d_hidden),
  nn_relu(),
  nn_linear(d_hidden, d_out)
)
```

### 11.3 训练

以下是更新后的训练过程。我们使用 Adam 优化器，这是一个流行的选择。

```r
opt <- optim_adam(net$parameters)

### 训练循环 ----------------------------------------

for (t in 1:200) {

  ### -------- 前向传播 --------
  y_pred <- net(x)

  ### -------- 计算损失 --------
  loss <- nnf_mse_loss(y_pred, y)
  if (t %% 10 == 0)
    cat("Epoch: ", t, "  Loss: ", loss$item(), "\n")

  ### -------- 反向传播 --------
  opt$zero_grad()
  loss$backward()

  ### -------- 更新权重 --------
  opt$step()
}
```

```
Epoch:  10    Loss:  2.549933
Epoch:  20    Loss:  2.422556
Epoch:  30    Loss:  2.298053
Epoch:  40    Loss:  2.173909
Epoch:  50    Loss:  2.0489
Epoch:  60    Loss:  1.924003
Epoch:  70    Loss:  1.800404
Epoch:  80    Loss:  1.678221
Epoch:  90    Loss:  1.56143
Epoch:  100   Loss:  1.453637
Epoch:  110   Loss:  1.355832
Epoch:  120   Loss:  1.269234
Epoch:  130   Loss:  1.195116
Epoch:  140   Loss:  1.134008
Epoch:  150   Loss:  1.085828
Epoch:  160   Loss:  1.048921
Epoch:  170   Loss:  1.021384
Epoch:  180   Loss:  1.0011
Epoch:  190   Loss:  0.9857832
Epoch:  200   Loss:  0.973796
```

除了缩短和简化代码外，我们的更改还在性能方面带来了巨大差异。

### 11.4 未来展望

你现在对 `torch` 的工作原理以及如何在各种场景下使用它来最小化代价函数有了很多了解，例如训练神经网络。但对于实际应用，`torch` 还有更多功能。本书的下一部分——也是篇幅最大的一部分——将专注于深度学习。

## 第二部分

## 使用 torch 进行深度学习

## 12

# 概述

本书的这一部分完全致力于深度学习的应用。我们将深入探讨两类主题：与工作流程相关的主题，以及与领域适配相关的主题。

关于工作流程，我们将学习如何：

- 准备模型可以处理的输入数据形式；
- 高效且有效地训练模型，监控进度并动态调整超参数；
- 保存和加载模型；
- 使模型能够泛化到训练数据之外；
- 加速训练；
- 以及更多内容。

其次——除了高效的工作流程——具体任务本身也很重要。像我们在第一部分学习 `torch` 时使用的那种线性层组合，当我们的目标是建模图像或时间序列时，将不再足够。成功使用深度学习意味着要根据具体领域定制模型架构。为此，我们从具体任务出发，直接通过示例介绍适用的架构。

具体来说，计划如下。接下来的两章将向你介绍实践中不可或缺的工作流程相关技术。你将遇到另一个包 `luz`，它为 `torch` 增加了一个重要的抽象层，并显著简化了工作流程。一旦你知道如何使用它，我们就可以开始看第一个应用：图像分类。为了改进我们的初步结果，然后我们将回过头来探索两个更高级的工作流程相关主题：如何提高泛化能力，以及如何加速训练。掌握了这些知识后，我们首先回到图像，然后将我们的领域相关技能扩展到表格数据、时间序列和音频。

## 13

### 加载数据

我们的示例（我们将在下一章看到它的第三个也是最后一个版本）让模型在一个非常小的数据集上训练——小到可以一次性将所有观测值传递给模型。如果情况不是这样呢？假设我们有 10,000 个项目，每个项目都是一个 256 x 256 像素的 RGB 图像。即使在非常强大的硬件上，我们也无法一次性在完整数据上训练模型。

因此，像 `torch` 这样的深度学习框架包含一个输入管道，允许你以 *批次* 的形式将数据传递给模型——即观测值的子集。这个过程涉及两个类：`dataset()` 和 `dataloader()`。在我们研究如何构建这些类的实例之前，让我们先根据它们的用途来描述它们。

### 13.1 数据 vs. `dataset()` vs. `dataloader()` – 有什么区别？

在本书中，“dataset”（可变宽度字体，无括号），或者简称为“数据”，通常指的是像 R 矩阵、`data.frames` 以及其中包含的内容。然而，`dataset()`（固定宽度字体，有括号）是一个 `torch` 对象，它知道如何做一件事：*向调用者传递一个单独的项目*。这个项目通常是一个列表，由一个输入和一个目标张量组成。（不过，它可以是任何东西——任何对任务有意义的东西。例如，如果输入和目标相同，它可以是一个单独的张量。或者，如果不同的输入应该传递给不同的模块，则可以是多个张量。）

只要它满足上述约定，`dataset()` 可以自由地做任何需要做的事情。例如，它可以从互联网下载数据，将它们存储在某个临时位置，进行一些预处理，然后在被要求时，返回符合某类模型预期形状的小块数据。无论它在后台做什么，它的调用者只关心它返回一个单独的项目。它的调用者，就是 `dataloader()`。

`dataloader()` 的角色是以 *批次* 的形式向模型提供输入。一个直接的原因是计算机内存：大多数 `dataset()` 都太大，无法一次性传递给模型。但分批处理还有额外的好处。由于梯度是按 *批次* 计算（并更新模型权重）的，这个过程具有内在的随机性，这种随机性有助于模型训练。我们将在接下来的章节中更详细地讨论这一点。

### 13.2 使用 `dataset()`

`dataset()` 有各种类型，从开箱即用的——由某个包提供，比如 `torchvision` 或 `torchtatasets`，或者任何选择以 `torch` 就绪形式提供数据访问的包——到完全定制的（即由你创建）。创建 `dataset()` 很简单，因为它们是 R6 对象，只需要实现三个方法。这些方法是：

1. `initialize(...)`。传递给 `initialize()` 的参数在实例化 `dataset()` 时传入。可能性包括但不限于：对 R `data.frames` 的引用、文件系统路径、下载 URL，以及 `dataset()` 期望的任何配置和参数化。

2. `.getitem(i)`。这是负责履行约定的方法。无论它返回什么，都算作一个单独的项目。参数 `i` 是一个索引，在许多情况下，它将用于确定底层数据结构中的起始位置（例如，一个 `data.frame` 或文件系统路径）。然而，`dataset()` 并不 *必须* 实际使用该参数。例如，对于极其巨大的 `dataset()`，或者在存在严重类别不平衡的情况下，它可能决定基于 *采样* 来返回项目。

3. `.length()`。这通常是一行代码，其唯一目的是告知 `dataset()` 中可用项目的数量。

以下是创建 `dataset()` 的蓝图：

```r
ds <- dataset(
  initialize = function(...) {
    ...
  },
  .getitem = function(index) {
    ...
  },
  .length = function() {
    ...
  }
)
```

话虽如此，让我们比较三种获取可用 `dataset()` 的方式，从量身定制到最大程度的省力。

#### 13.2.1 自建 `dataset()`

假设我们想基于流行的 iris 替代数据集 `palmerpenguins` 构建一个分类器。

```r
library(torch)
library(palmerpenguins)
library(dplyr)
```

```r
penguins %>% glimpse()
```

```
$ species           <fct> Adelie, Adelie, Adelie, Adelie,...
$ island            <fct> Torgersen, Torgersen, Torgersen,...
$ bill_length_mm    <dbl> 39.1, 39.5, 40.3, NA, 36.7, 39.3,...
$ bill_depth_mm     <dbl> 18.7, 17.4, 18.0, NA, 19.3, 20.6,...
$ flipper_length_mm <int> 181, 186, 195, NA, 193, 190, 181,...
$ body_mass_g       <int> 3750, 3800, 3250, NA, 3450, 3650,...
$ sex               <fct> male, female, NA, female,...
$ year              <int> 2007, 2007, 2007, 2007, 2007,...
```

在预测物种时，我们只想使用列的一个子集：`bill_length_mm`、`bill_depth_mm`、`flipper_length_mm` 和 `body_mass_g`。我们构建一个 `dataset()`，它只返回所需的内容：

```r
penguins_dataset <- dataset(
  name = "penguins_dataset()",
  initialize = function(df) {
    df <- na.omit(df)
    self$x <- as.matrix(df[, 3:6]) %>% torch_tensor()
    self$y <- torch_tensor(
      as.numeric(df$species)
    )$to(torch_long())
  },
  .getitem = function(i) {
    list(x = self$x[i, ], y = self$y[i])
  },
  .length = function() {
    dim(self$x)[1]
  }
)
```

一旦我们实例化了一个 `penguins_dataset()`，我们应该立即执行一些检查。首先，它是否具有预期的长度？

```r
ds <- penguins_dataset(penguins)
length(ds)
[1] 333
```

其次，单个元素是否具有预期的形状和数据类型？方便的是，我们可以通过索引像访问张量值一样访问 `dataset()` 项目：

```r
ds[1]
$x
torch_tensor
  39.1000
  18.7000
 181.0000
3750.0000
[ CPUFloatType{4} ]

$y
torch_tensor
1
[ CPULongType{} ]
```

这对于 `dataset()` 中“更靠后”的项目也有效——它必须有效：当对 `dataset()` 进行索引时，后台发生的是调用 `.getitem(i)`，并传递所需的位置 `i`。

说实话，在这种情况下，我们并不真的需要构建自己的 `dataset()`。由于预处理工作量很小，有一个替代方案：`tensor_dataset()`。

#### 13.2.2 `tensor_dataset()`

当你已经有一个张量，或者可以轻松转换为张量的东西时，你可以利用内置的 `dataset()` 生成器：`tensor_dataset()`。这个函数可以传递任意数量的张量；然后每个批次项目都是一个张量值的列表：

```r
three <- tensor_dataset(
  torch_randn(10), torch_randn(10), torch_randn(10)
)
three[1]
[[1]]
torch_tensor
```

```
0.522735
[ CPUFloatType{} ]
```

```
[[2]]
torch_tensor
-0.976477
[ CPUFloatType{} ]
```

```
[[3]]
torch_tensor
-1.14685
[ CPUFloatType{} ]
```

在我们的企鹅数据场景中，最终得到两行代码：

```r
penguins <- na.omit(penguins)
ds <- tensor_dataset(
  torch_tensor(as.matrix(penguins[, 3:6])),
  torch_tensor(
    as.numeric(penguins$species)
  )$to(torch_long())
)

ds[1]
```

不过，我们承认并未利用数据集的所有列。你需要 `dataset()` 进行的预处理越多，就越可能希望编写自己的数据集。

第三点，也是最后一点，这里是最省力的方式。

### 13.2.3 `torchvision::mnist_dataset()`

当你使用 `torch` 生态系统中的包时，它们很可能已经包含了一些 `dataset()`，无论是出于演示目的还是数据本身的价值。例如，`torchvision` 包含了许多经典图像数据集——其中就包括典范中的典范，MNIST。

由于我们将在后续章节讨论图像处理，这里不会评论 `mnist_dataset()` 的参数；不过，我们确实包含了一个快速检查，以确保提供的数据符合我们的预期：

```r
library(torchvision)

dir <- "~/.torch-datasets"

ds <- mnist_dataset(
  root = dir,
  train = TRUE, # 默认值
  download = TRUE,
  transform = function(x) {
    x %>% transform_to_tensor()
  }
)

first <- ds[1]
cat("Image shape: ", first$x$shape, " Label: ", first$y, "\n")
```

Image shape: 1 28 28 Label: 6

至此，关于 `dataset()` 我们需要了解的就这些了——在本书中我们会遇到很多。现在，我们从单个转向多个。

## 13.3 使用 `dataloader()`

继续使用新创建的 MNIST `dataset()`，我们为其实例化一个 `dataloader()`。`dataloader()` 将以批次形式提供图像和标签对：每次三十二个。在每个 epoch 中，它会以不同的顺序返回它们（`shuffle = TRUE`）：

```r
dl <- dataloader(ds, batch_size = 32, shuffle = TRUE)
```

就像 `dataset()` 一样，`dataloader()` 也可以查询其长度：

```r
length(dl)
```

```
[1] 1875
```

不过，这次返回的值不是项目数量；而是批次数。

要遍历批次，我们首先获取一个迭代器，一个知道如何遍历此 `dataloader()` 中元素的对象。调用 `dataloader_next()`，然后我们可以逐个访问连续的批次：

```r
first_batch <- dl %>%
  # 获取此数据加载器的迭代器
  dataloader_make_iter() %>%
  dataloader_next()

dim(first_batch$x)
dim(first_batch$y)
```

```
[1] 32 1 28 28
[1] 32
```
