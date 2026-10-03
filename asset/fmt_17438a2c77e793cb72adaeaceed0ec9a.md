
让我们定义`nyu_dataloader`类，它从根目录加载数据集，并执行数据转换和数据扩充。

```py
height, width = 480, 640
class NYUDataset(Dataloader):
    def __init__(self, root, type, sparsifier=None, modality='rgb'):
        super(NYUDataset, self).__init__(root, type, sparsifier, modality)
        self.output_size = (228, 304)

    def train_transform(self, rgb, depth):
        s = np.random.uniform(1.0, 1.5)  
        depth_np = depth / s
        angle = np.random.uniform(-5.0, 5.0)  
        do_flip = np.random.uniform(0.0, 1.0) < 0.5  

        transform = transforms.Compose([
            transforms.Resize(250.0 / height),  
            transforms.Rotate(angle),
            transforms.Resize(s),
            transforms.CenterCrop(self.output_size),
            transforms.HorizontalFlip(do_flip)
        ])
        rgb_np = transform(rgb)
        rgb_np = self.color_jitter(rgb_np)  
        rgb_np = np.asfarray(rgb_np, dtype='float') / 255
        depth_np = transform(depth_np)

        return rgb_np, depth_np
```

我们还在 Neptune 实验中记录了所有这些信息，以便跟踪数据集目录和应用的转换。

开始你的实验：

```py
run = neptune.init(project='aymane.hachcham/FCRN, api_token='ANONYMOUS') # your credentials
```

```py
run['config/dataset/path'] = 'Documents/FCRN/dataset'
run['config/dataset/size'] = 407024
run['config/dataset/transforms'] = {
    'train': transforms.Compose([
            transforms.Rotate(angle),
            transforms.Resize(int(250 / height)),
            transforms.CenterCrop((228, 304)),
            transforms.RandomHorizontalFlip(p=0.5)
        ])
}
```

![Depth estimation - Neptune](img/5cca3caa62895cb0c6678353591be9b6.png)

*Neptune dataset configurations*

在开始培训之前，让我们记录我们想要使用的模型的超参数。

```py
hparams = {
    'batch_size': 128,
    'decoder':'upproj',
    'epochs':10,
    'lr':0.01,
    'lr_patience':2,
    'manual_seed':1,
    'momentum':0.9,
    'print_freq':10,
    'resume':None,
    'weight_decay':0.0005,
    'workers':0
}
run["params"] = hparams
```

在记录了所有需要的超参数后，我们将启动 epochs 的培训课程。我们将把损失和所有指标记录到 Neptune，以跟踪进度。

```py
def train(train_loader, model, criterion, optimizer, epoch, logger):
    average_meter = AverageMeter()
    model.train()  
    end = time.time()

    batch_num = len(train_loader)

    for i, (input, target) in enumerate(train_loader):

        input, target = input.cuda(), target.cuda()
        torch.cuda.synchronize()
        data_time = time.time() - end

        end = time.time()

        pred = model(input)
        loss = criterion(pred, target)
        optimizer.zero_grad()
        loss.backward()  
        optimizer.step()
        torch.cuda.synchronize()
        gpu_time = time.time() - end

        result = Result()
        result.evaluate(pred.data, target.data)
        acc = result.evaluate(pred.data/target.data)
        average_meter.update(result, gpu_time, data_time, input.size(0))
        end = time.time()

        run["training/batch/accuracy"].log(acc)
        run["training/batch/loss"].log(loss)

        if (i + 1) % args.print_freq == 0:
            current_step = epoch * batch_num + i
            logger.add_scalar('Train/RMSE', result.rmse, current_step)
            logger.add_scalar('Train/rml', result.absrel, current_step)
            logger.add_scalar('Train/Log10', result.lg10, current_step)
            logger.add_scalar('Train/Delta1', result.delta1, current_step)
            logger.add_scalar('Train/Delta2', result.delta2, current_step)
            logger.add_scalar('Train/Delta3', result.delta3, current_step)
```

### Neptune 中的精度和损耗设置

对于训练会话，我们清楚地观察到这两个指标运行良好，除了由数据插值引起的精度曲线的线性下降，其中上卷积层丢失深度信息，并被连续实时呈现的索引矩阵的比例淹没。

即使我们执行新的训练课程，改变历元数或稍微调整训练数据，变化也不会很大。

通过增加历元的数量和减少数据转换的数量，我们在准确度分数上获得了轻微的提高，并且还消除了由数据插值引起的差异。

一个很酷的提示 Shan 建议在训练时使用较低的历元数（< 100）是降低**学习率**并增加**速率优化器**。这样，梯度计算得更慢，反向计算更同步，从而为模型留出相应的适应空间。

因此，新运行的新超参数如下所示：

```py
hparams = {
    'batch_size': 128,
    'decoder':'upproj',
    'epochs':10,
    'lr':0.002,
    'lr_patience': 2.5,
    'manual_seed':1,
    'momentum':0.9,
    'print_freq':10,
    'resume':None,
    'weight_decay':0.0005,
    'workers':0
}
```

这是两次运行之间的比较：

[![Depth estimation - Neptune comparison](img/a94206dfcbce8877a67400c75d207068.png)](https://web.archive.org/web/20221206054745/https://app.neptune.ai/aymane.hachcham/FCRN/experiments?compare=EwGgjEA&split=cmp&dash=charts&viewId=standard-view)

*Blue chart: previous accuracy, Red chart: the improved one | [See in the app](https://web.archive.org/web/20221206054745/https://app.neptune.ai/aymane.hachcham/FCRN/experiments?compare=EwGgjEA&split=cmp&dash=charts&viewId=standard-view)*

我们清楚地注意到，超参数调整和选择 30 个周期的长时间训练极大地提高了准确度标准。

我会把海王星项目的链接留给你。快来看看吧：[FCRN 实验](https://web.archive.org/web/20221206054745/https://app.neptune.ai/aymane.hachcham/FCRN/experiments?split=tbl&dash=charts&viewId=standard-view)

## 最终输出

一旦执行了训练，我们可以看看由模型基于来自验证集的看不见的室内图像生成的结果深度图。

为了加强和断言关于模型结果的确定性，Github repo 展示了我们在这里使用的相同模型的预训练版本，其中包含一系列令人满意的断言模型推理质量的指标。

### 结果

在成功完成训练后，作者给出了一些与错误相关的度量，以便评估他的实现与以前的实现相比的性能。

显然，他用 Pytorch 的实现通过略微改进定义为基于地面真实深度图值归一化的绝对误差的**rel**（相对绝对误差），以及**log10**（ABS(log10(gt)–log10(pred))（其中 gt 是地面真实深度图，pred 是预测深度图），击败了先前的尝试。

### 定性结果

![Depth estimation results](img/4f649f0f7866498e310880c80fea9924.png)

*RGB images from validation set, their ground truth and final results generated by the model*

正如在官方论文中所解释的那样，全卷积残差网络提高了精度，这要归功于其使用增强型上投影模块和上采样技术的特定架构，上采样技术涉及使用连续 2×2 内核的去卷积。定性地说，与相同数据集上的其他不同的完全卷积变体相比，这种方法在输出中保留了更多的结构。

## 结论和展望

我们浏览了深度估计领域中使用的各种技术和架构。我们实践和训练了 FCRN 的一个现有实现，以展示和观察这种方法在定性结果方面的能力。

您可能想尝试的一个有趣的项目是实现 FCRN 模型的设备版本，并创建一个实时执行深度估计的小型 IOS 应用程序。MLCore 和 Apple Vision 已经提出了预训练 FCRN 模型的不同变体，这些模型可以快速用于涉及前置摄像头和深度传感器的任务。也许我可以在下一篇关于这个主题的文章中考虑这个问题。敬请期待！

一如既往，我将为您留下一些有用的资源，您可以查找关于该主题的深入知识。
