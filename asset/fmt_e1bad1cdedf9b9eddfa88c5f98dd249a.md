
# 使用预训练的 ResNet-18 进行迁移学习

在`torchvision`中，我们可以找到许多在 ImageNet 上训练好的可使用模型。其中之一是 ResNet-18（He 等人，2015）。ResNet 中的“Res”代表“残差”，或“残差连接”。在这里，“残差”正如在统计学中常见的那样，用来指代误差项。其想法是让某些层预测，不是全新的东西，而是目标与前一层的预测之间的差异——即误差。如果这听起来很困惑，请不要担心。对我们来说，重要的是由于它们的架构，ResNets 可以承受非常深的网络，而不会变得过于难以训练。这反过来又意味着它们非常高效，并且经常被用作预训练的特征检测器。

第一次使用预训练模型时，其权重会被下载并缓存到操作系统特定的位置。

```r
resnet <- model_resnet18(pretrained = TRUE)
resnet
```

```r
An `nn_module` containing 11,689,512 parameters.

── Modules ───────────────────────────────────────
• conv1: <nn_conv2d> #9,408 parameters
• bn1: <nn_batch_norm2d> #128 parameters
• relu: <nn_relu> #0 parameters
• maxpool: <nn_max_pool2d> #0 parameters
• layer1: <nn_sequential> #147,968 parameters
• layer2: <nn_sequential> #525,568 parameters
• layer3: <nn_sequential> #2,099,712 parameters
• layer4: <nn_sequential> #8,393,728 parameters
• avgpool: <nn_adaptive_avg_pool2d> #0 parameters
• fc: <nn_linear> #513,000 parameters
```

看一下最后一个模块，一个线性层：

```r
resnet$fc
```

从权重中我们可以看到，这个层将具有 512 个特征的张量映射到具有 1000 个特征的张量——这是 ImageNet 挑战中使用的 1000 种不同的图像类别。为了使这个模型适应我们的目的，我们只需将最后一层替换为一个输出长度为十的特征向量：

```r
resnet$fc <- nn_linear(resnet$fc$in_features, 10)
resnet$fc
```

```r
An `nn_module` containing 5,130 parameters.

── Parameters ───────────────────────────────────────────────────────────────────────────────────────────────
• weight: Float [1:10, 1:512]
• bias: Float [1:10]
```

如果我们现在在 MNIST 上训练修改后的模型会发生什么？由于需要在大网络上传播梯度，训练将像禅宗乌龟一样缓慢。这不仅浪费时间；而且毫无用处。如果我们非常有耐心，甚至可能是有害的：我们可能会破坏预训练模型学习到的复杂特征层次结构。当然，在分类数字时，我们将仅使用学习到的更高阶特征的一个非常小的子集，但这不是问题。无论如何，凭借我们这些凡人可用的资源，我们不太可能改进 ResNet 的数字识别能力。

因此，我们做的是将所有层权重设置为不可训练，除了我们替换的最后一层。

将所有这些放在一起，我们得到了以下简洁的模型定义：

```r
convnet <- nn_module(
 initialize = function() {
 self$model <- model_resnet18(pretrained = TRUE)
 for (par in self$parameters) {
 par$requires_grad_(FALSE)
 }
 self$model$fc <- nn_linear(self$model$fc$in_features, 10)
 },
 forward = function(x) {
 self$model(x)
 }
)
```

我们现在可以用`luz`来训练，就像之前一样。只需要再进行一个额外的步骤，这仅仅是因为我在使用 MNIST 来举例。由于 ResNet 是在 RGB 图像上训练的，它的第一层期望有三个通道，而不是一个。我们可以通过使用`torch_expand()`将单个灰度通道复用到三个相同的通道上，来解决这个问题。对于重要的实际任务，这可能不是一个最优的解决方案；但对于 MNIST 来说，这已经足够好了。

扩展的一个方便位置是在数据预处理管道中，这里以修改后的形式重复。

```r
train_ds <- mnist_dataset(
 dir,
 download = TRUE,
 transform = . %>%
 transform_to_tensor() %>%
 (function(x) x$expand(c(3, 28, 28))) %>%
 transform_random_affine(
 degrees = c(-45, 45), translate = c(0.1, 0.1)
 )
)

train_dl <- dataloader(
 train_ds,
 batch_size = 128,
 shuffle = TRUE
)

valid_ds <- mnist_dataset(
 dir,
 train = FALSE,
 transform = . %>%
 transform_to_tensor %>%
 (function(x) x$expand(c(3, 28, 28)))
)

valid_dl <- dataloader(valid_ds, batch_size = 128)
```

训练的代码看起来和往常一样。

```r
model <- convnet %>%
 setup(
 loss = nn_cross_entropy_loss(),
 optimizer = optim_adam,
 metrics = list(luz_metric_accuracy())
 ) %>%
 fit(train_dl,
 epochs = 5,
 valid_data = valid_dl)
```

在我们结束这两个部分和章节之前，还有一个额外的评论。我们上面采取的方法——用单个模块输出最终分数来替换最后一层——只是最简单、最直接的事情。

对于 MNIST 来说，这已经足够了。也许，在检查时，我们会发现单个数字已经构成了 ResNet 的特征层次结构的一部分；即使不是，一个具有约 5000 个参数的线性层也应该足以学习它们。然而，还有更多“需要学习”的内容——相当于数据集或任务与模型预训练中使用的（完成，分别）有所不同——我们就需要更强大的子模块来串联。我们将在下一章中看到这个例子。

## 参考文献

He, Kaiming, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. 2015\. “深度残差学习在图像识别中的应用.” *CoRR* abs/1512.03385\. [`arxiv.org/abs/1512.03385`](http://arxiv.org/abs/1512.03385).

Ioffe, Sergey, and Christian Szegedy. 2015\. “批量归一化：通过减少内部协变量偏移来加速深度网络训练.” [`arxiv.org/abs/1502.03167`](https://arxiv.org/abs/1502.03167).

Loshchilov, Ilya, and Frank Hutter. 2016\. “SGDR: 带有重启的随机梯度下降.” *CoRR* abs/1608.03983\. [`arxiv.org/abs/1608.03983`](http://arxiv.org/abs/1608.03983).

Smith, Leslie N. 2015\. “不再需要繁琐的学习率猜测游戏.” *CoRR* abs/1506.01186\. [`arxiv.org/abs/1506.01186`](http://arxiv.org/abs/1506.01186).

Smith, Leslie N., and Nicholay Topin. 2017\. “超级收敛：使用大学习率快速训练残差网络.” *CoRR* abs/1708.07120\. [`arxiv.org/abs/1708.07120`](http://arxiv.org/abs/1708.07120).
