
# VGG16 from Scratch

## 超参数

任何机器或深度学习项目的重要部分之一是优化超参数。这里，我们不会用不同的值进行实验，但是我们必须事先定义它们。这些包括定义时期数、批量大小、学习率、损失函数以及优化器

```py
num_classes = 100
num_epochs = 20
batch_size = 16
learning_rate = 0.005

model = VGG16(num_classes).to(device)

# Loss and optimizer
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.SGD(model.parameters(), lr=learning_rate, weight_decay = 0.005, momentum = 0.9)  

# Train the model
total_step = len(train_loader)
```

Setting the hyper-parameters

## 培养

我们现在准备训练我们的模型。我们将首先看看如何在`torch`中训练我们的模型，然后看看代码:

- 对于每个时期，我们遍历我们的`train_loader`中的图像和标签，并将这些图像和标签移动到 GPU(如果有的话)。这是自动发生的

- 我们使用我们的模型来预测标签(`model(images)`)，然后使用我们的损失函数(`criterion(outputs, labels)`)来计算预测和真实标签之间的损失

- 然后，我们使用该损失反向传播(`loss.backward`)并更新权重(`optimizer.step()`)。但是一定要记住在每次更新之前将渐变设置为零。这是使用`optimizer.zero_grad()`完成的

- 此外，在每个时期结束时，我们也使用我们的验证集来计算模型的准确性。在这种情况下，我们不需要梯度，所以我们使用`with torch.no_grad()`进行快速评估

现在，我们将所有这些合并到下面的代码中:

```py
total_step = len(train_loader)

for epoch in range(num_epochs):
    for i, (images, labels) in enumerate(train_loader):  
        # Move tensors to the configured device
        images = images.to(device)
        labels = labels.to(device)

        # Forward pass
        outputs = model(images)
        loss = criterion(outputs, labels)

        # Backward and optimize
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

    print ('Epoch [{}/{}], Step [{}/{}], Loss: {:.4f}' 
                   .format(epoch+1, num_epochs, i+1, total_step, loss.item()))

    # Validation
    with torch.no_grad():
        correct = 0
        total = 0
        for images, labels in valid_loader:
            images = images.to(device)
            labels = labels.to(device)
            outputs = model(images)
            _, predicted = torch.max(outputs.data, 1)
            total += labels.size(0)
            correct += (predicted == labels).sum().item()
            del images, labels, outputs

        print('Accuracy of the network on the {} validation images: {} %'.format(5000, 100 * correct / total)) 
```

Training

我们可以看到上面代码的输出如下，它确实显示了模型实际上正在学习，因为损耗随着每个时期而减少:

![](img/bea93edd66275ef60b359385d54af1e1.png)

Training Losses

## 测试

对于测试，我们使用与验证完全相同的代码，但是使用了`test_loader`:

```py
with torch.no_grad():
    correct = 0
    total = 0
    for images, labels in test_loader:
        images = images.to(device)
        labels = labels.to(device)
        outputs = model(images)
        _, predicted = torch.max(outputs.data, 1)
        total += labels.size(0)
        correct += (predicted == labels).sum().item()
        del images, labels, outputs

    print('Accuracy of the network on the {} test images: {} %'.format(10000, 100 * correct / total)) 
```

Testing

使用上述代码并训练 20 个时期的模型，我们能够在测试集上实现 75%的准确度。

## 结论

现在让我们总结一下我们在本文中所做的工作:

- 我们从理解 VGG-16 模型的架构和不同种类的层开始

- 接下来，我们使用`torchvision`加载并预处理了 CIFAR100 数据集

- 然后，我们使用`PyTorch`从头开始构建我们的 VGG-16 模型，同时理解`torch`中可用的不同类型的层

- 最后，我们在 CIFAR100 数据集上训练和测试了我们的模型，该模型在测试数据集上表现良好，准确率为 75%

## 未来的工作

通过这篇文章，你可以得到一个很好的介绍和实践学习，但是如果你扩展这篇文章，看看你还能做些什么，你会学到更多:

- 你可以尝试使用不同的数据集。一个这样的数据集是 CIFAR10 或 ImageNet 数据集的子集。

- 您可以试验不同的超参数，并查看它们在模型中的最佳组合

- 最后，您可以尝试在数据集中添加或移除图层，以查看它们对模型功能的影响。更好的是，尝试建立这个模型的 VGG-19 版本
