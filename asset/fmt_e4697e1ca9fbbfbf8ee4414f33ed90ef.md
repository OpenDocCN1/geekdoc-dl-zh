
# Cifar10Dataset 类

```py
class Cifar10Dataset(torch.utils.data.Dataset):
    def __init__(self, data_dir, data_size = 0, transforms = None):
        files = os.listdir(data_dir)
        files = [os.path.join(data_dir,x) for x in files]

        if data_size < 0 or data_size > len(files):
            assert("Data size should be between 0 to number of files in the dataset")

        if data_size == 0:
            data_size = len(files)

        self.data_size = data_size
        self.files = random.sample(files, self.data_size)
        self.transforms = transforms

    def __len__(self):
        return self.data_size

    def __getitem__(self, idx):
        image_address = self.files[idx]
        image = Image.open(image_address)
        image = preprocess(image)
        label_name = image_address[:-4].split("_")[-1]
        label = label_mapping[label_name]

        image = image.astype(np.float32)

        if self.transforms:
            image = self.transforms(image)

        return image, label 
```

我们还使用了`__getitem__`函数来提取编码在文件名中的图像标签。

类允许我们结合惰性数据加载原则。这意味着不是一次将所有数据加载到内存中(这可以通过在`__init__`函数中加载内存中的所有图像来完成，而不仅仅是地址)，而是只在需要的时候加载一个数据示例(当`__getitem__`被调用时)。

当您创建一个`Dataset`类的对象时，您基本上可以像遍历任何 python iterable 一样遍历该对象。每次迭代，`__getitem__`用递增的索引`i`作为它的输入参数。

## 数据扩充

我还在`__init__`函数中传递了一个`transforms`参数。这可以是任何进行数据扩充的 python 函数。虽然可以在预处理代码中进行数据扩充，但是在`__getitem__`中进行只是个人喜好的问题。

在这里，我们还可以添加数据增强。这些数据扩充可以作为函数或类来实现。你只需要确保你能够在`__getitem__`功能中将它们应用到你想要的结果中。

我们有大量的数据扩充库可以用来扩充数据。

对于我们的例子，`torchvision` library 提供了许多预构建的转换，以及将它们组合成一个更大的转换的能力。但是我们将把我们的讨论限制在 PyTorch。

## torch.utils.data.Dataloader

`Dataloader`类促进了

1.  数据批处理
2.  数据混洗
3.  使用线程一次加载多个数据
4.  预取，即在 GPU 处理当前批次的同时，`Dataloader`可以同时将下一批次加载到内存中。这意味着 GPU 不必等待下一批，它加快了训练速度。

用一个`Dataset`对象实例化一个`Dataloader`对象。然后你可以迭代一个`Dataloader`对象实例，就像你迭代一个`dataset`实例一样。

但是，您可以指定各种选项，以便更好地控制循环选项。

```py
trainset = Cifar10Dataset(data_dir = "cifar/train/", transforms=None)
trainloader = torch.utils.data.DataLoader(trainset, batch_size=128, shuffle=True, num_workers=2)

testset = Cifar10Dataset(data_dir = "cifar/test/", transforms=None)
testloader = torch.utils.data.DataLoader(testset, batch_size=128, shuffle=True, num_workers=2)
```

`trainset`和`trainloader`对象都是 python 生成器对象，可以通过以下方式迭代。

```py
for data in trainloader:   # or trainset
	img, label = data
```

但是，`Dataloader`类比`Dataset`类方便多了。在每次迭代中，`Dataset`类只会返回给我们`__getitem__`函数的输出，`Dataloader`做的远不止这些。

1.  请注意，`trainset`的方法`__getitem__`返回了一个形状为`3 x 32 x 32`的 numpy 数组。`Dataloader`将图像批量化为形状张量 `128 x 3 x 32 x 32`。(因为`batch_size` = 128 在我们的代码中)。
2.  还要注意，当我们的`__getitem__`方法输出一个 numpy 数组时，`Dataloader`类自动将其转换成一个`Tensor`
3.  即使`__getitem__`方法返回一个非数字类型的对象，`Dataloader`类也会将它转换成一个大小为`B`的列表/元组(在我们的例子中是 128)。假设`__getitem__`也返回一个字符串，即标签字符串。如果我们在实例化 dataloader 时设置 batch = 128，那么每次迭代，`Dataloader`都会给我们一个 128 个字符串的元组。

加上预取，多线程加载到上面的好处，几乎每次都首选使用`Dataloader`类。

# 培训和评估

在开始编写训练循环之前，我们需要确定超参数和优化算法。PyTorch 通过其`torch.optim`为我们提供了许多预置的优化算法。

## 火炬. optim

`torch.optim`模块为您提供多种与培训/优化相关的功能，例如。

1.  不同的优化算法(如`optim.SGD`、`optim.Adam`)
2.  能够安排学习速度(使用`optim.lr_scheduler`)
3.  对于不同的参数有不同的学习率的能力(我们不会在这篇文章中讨论)。

我们使用交叉熵损失和基于动量的 SGD 优化算法。我们的学习率在第 150 和 200 个纪元时衰减了 0.1 倍。

```py
device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu")     #Check whether a GPU is present.

clf = ResNet()
clf.to(device)   #Put the network on GPU if present

criterion = nn.CrossEntropyLoss()
optimizer = optim.SGD(clf.parameters(), lr=0.1, momentum=0.9, weight_decay=5e-4)
scheduler = torch.optim.lr_scheduler.MultiStepLR(optimizer, milestones=[150, 200], gamma=0.1)
```

在第一行代码中，如果 GPU 编号为 0(如果存在的话),那么`device`将被设置为`cuda:0`,否则将被设置为`cpu`。

默认情况下，当我们初始化一个网络时，它驻留在 CPU 上。`clf.to(device)`将网络移动到 GPU(如果有)。我们将在另一部分更详细地讨论如何使用多个 GPU。我们也可以使用`clf.cuda(0)`将我们的网络`clf`转移到 GPU `0`。(一般情况下用 GPU 的索引代替`0`

`criterion`基本上是一个`nn.CrossEntropy`类对象，顾名思义，实现了交叉熵损失。它基本上是`nn.Module`的子类。

然后我们将变量`optimizer`定义为一个`optim.SGD`对象。`optim.SGD`的第一个参数是`clf.parameters()`。一个`nn.Module`对象的`parameters()`函数返回它所谓的`parameters`(实现为`nn.Parameter`对象，我们将在下一部分学习这个类，在那里我们将探索高级 PyTorch 功能。现在，把它想象成一个相关的`Tensors`列表，它们是**可以学习的。** `clf.parameters()`基本上都是我们神经网络的权重。

正如您将在代码中看到的，我们将在代码中对`optimizer`调用`step()`函数。当调用`step()`时，优化器使用梯度更新规则等式更新`clf.parameters()`中的每个`Tensor`。使用每个`Tensor`的`grad`属性访问渐变

一般来说，对于任何优化器，不管是 SGD、Adam 还是 RMSprop，第一个参数都是它应该更新的`Tensors`列表。其余的参数定义了各种超参数。

`scheduler`顾名思义，可以调度`optimizer`的各种超参数。`optimizer`用于实例化`scheduler`。每次我们调用`scheduler.step()`时，它都会更新超参数

## 编写训练循环

我们最终训练了 200 个纪元。您可以增加纪元的数量。这在 GPU 上可能需要一段时间。同样，本教程的目的是展示 PyTorch 是如何工作的，而不是达到最佳精度。

我们评估每个时期的分类准确性。

```py
for epoch in range(10):
    losses = []
    scheduler.step()
    # Train
    start = time.time()
    for batch_idx, (inputs, targets) in enumerate(trainloader):
        inputs, targets = inputs.to(device), targets.to(device)

        optimizer.zero_grad()                 # Zero the gradients

        outputs = clf(inputs)                 # Forward pass
        loss = criterion(outputs, targets)    # Compute the Loss
        loss.backward()                       # Compute the Gradients

        optimizer.step()                      # Updated the weights
        losses.append(loss.item())
        end = time.time()

        if batch_idx % 100 == 0:
          print('Batch Index : %d Loss : %.3f Time : %.3f seconds ' % (batch_idx, np.mean(losses), end - start))

          start = time.time()
    # Evaluate
    clf.eval()
    total = 0
    correct = 0

    with torch.no_grad():
      for batch_idx, (inputs, targets) in enumerate(testloader):
          inputs, targets = inputs.to(device), targets.to(device)

          outputs = clf(inputs)
          _, predicted = torch.max(outputs.data, 1)
          total += targets.size(0)
          correct += predicted.eq(targets.data).cpu().sum()

      print('Epoch : %d Test Acc : %.3f' % (epoch, 100.*correct/total))
      print('--------------------------------------------------------------')
    clf.train() 
```

上面是一大段代码。我没有把它分成更小的部分，以免影响连续性。虽然我已经在代码中添加了注释来通知读者发生了什么，但我现在将解释代码中不那么琐碎的部分。

我们首先在 epoch 开始时调用`scheduler.step()`，以确保`optimizer`将使用正确的学习速率。

我们在循环中做的第一件事是将我们的`input`和`target`移动到 GPU 0。这应该是我们的模型所在的设备，否则 PyTorch 将会抛出错误并停止。

注意我们在向前传球之前调用了`optimizer.zero_grad()`。这是因为叶子`Tensor` s(权重是)将保留先前过程的梯度。如果在丢失时再次调用`backward`，新的渐变将简单地添加到由`grad`属性包含的早期渐变中。使用 RNNs 时，此功能很方便，但现在，我们需要将梯度设置为零，这样梯度就不会在后续过程之间累积。

我们还将评估代码放在`torch.no_grad`上下文中，这样就不会为评估创建图形。如果您觉得这令人困惑，您可以回到第 1 部分来更新您亲笔签名的概念。

还要注意，我们在评估之前调用模型上的`clf.eval()`，然后在评估之后调用`clf.train()`。PyTorch 中的模型有两种状态`eval()`和`train()`。状态之间的差异源于状态层，如批处理范数(训练中的批处理统计与推理中的总体统计)和丢弃，它们在推理和训练期间表现不同。`eval`告诉`nn.Module`将这些层置于推理模式，而训练告诉`nn.Module`将其置于训练模式。

# 结论

这是一个详尽的教程，我们向你展示了如何建立一个基本的训练分类器。虽然这只是一个开始，但是我们已经涵盖了可以让您开始使用 PyTorch 开发深层网络的所有构件。

在本系列的下一部分，我们将研究 PyTorch 中的一些高级功能，这些功能将增强您的深度学习设计。这些包括创建更复杂架构的方法，如何定制培训，例如不同参数有不同的学习率。

# 进一步阅读

1.  [PyTorch 文档](https://pytorch.org/docs/stable/index.html)
2.  [更多 PyTorch 教程](https://pytorch.org/tutorials/)
3.  [如何配合 PyTorch 使用 Tensorboard】](https://medium.com/@dexterhuang/tensorboard-for-pytorch-201a228533c5)
