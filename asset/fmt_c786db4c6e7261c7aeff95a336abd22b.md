
我们的下一步是定义一些超参数，用于模型的构建和训练。定义了添加到总共 10 个类别中的类别数（0-9）。我们将设置默认输入大小为 784（28×28 是 MNIST 数据的图像大小），学习率为 0.0001，批量大小为 64，并且我们将在总共 3 个时期上训练构建的模型。

```py
num_classes = 10
input_size = 784
batch_size = 64
lr = 0.0001
epochs = 3
```

下一步，我们将加载我们的数据。`PyTorch`框架类似于`TensorFlow`库，可以访问一些默认数据集，`MNIST`就是其中之一。我们将以训练和测试数据集的形式分离图像（大约 60000 个）。`DataLoader`函数在加载我们的数据时提供了非常好的工具。下面的代码片段展示了如何在`PyTorch`中加载数据。

```py
T = torchvision.transforms.Compose([torchvision.transforms.ToTensor()])

X_train = torchvision.datasets.MNIST(root='/datasets', train=True, download=True, transform=T)
train_loader = DataLoader(dataset=X_train, batch_size=batch_size, shuffle=True)

X_test = torchvision.datasets.MNIST(root='/datasets', train=False, download=True, transform=T)
test_loader = DataLoader(dataset=X_test, batch_size=batch_size, shuffle=True)
```

现在我们已经收集了所需的数据，我们终于可以使用`PyTorch`深度学习框架来构建神经网络架构了。我们将使用完全连接的层类型构建来解决我们的问题。

使用`PyTorch`构建深度学习模型的过程非常简单，并且遵循`Pythonic`方法。我们将为神经网络定义一个类，并为我们的模型声明完全连接的层。注意，在`TensorFlow`的情况下，我们将对完全连接的层使用稠密函数。

```py
class neural_network(nn.Module):
    def __init__(self, input_size, num_classes):
        super(neural_network, self).__init__()
        self.fc1 = nn.Linear(in_features=input_size, out_features=50)
        self.fc2 = nn.Linear(in_features=50, out_features=num_classes)

    def forward(self, x):
        x = self.fc1(x)
        x = F.relu(x)
        x = self.fc2(x)
        return x
```

既然我们已经用`PyTorch`完成了数据收集和深度学习模型的构建，我们可以继续定义我们将利用的损失类型和最适合该任务的优化器类型。交叉熵损失对于像`MNIST`项目这样的多类分类问题来说是一个非常好的选择。

`Adam`是最好的默认优化器之一，几乎可以在任何场景中找到效用。我们将为指定数量的纪元训练我们的模型。对于训练过程，我们将使用前馈完全卷积网络，然后应用反向传播来学习相应的最佳权重。

```py
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=lr)

for epoch in range(epochs):
    for batch, (data, target) in enumerate(train_loader):

        data = data.to(device=device)
        target = target.to(device=device)

        data = data.reshape(data.shape[0], -1)

        score = model(data)
        loss = criterion(score, target)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

最后，现在我们的训练方法已经完成，我们可以继续训练和评估构建的模型，并相应地检查训练和测试的准确性。完成以下操作的步骤也非常简单，因为我们可以在正确分类的图像和错误分类的图像之间进行评估，并相应地计算准确度。

```py
def check_accuracy(loader, model):
    num_correct = 0
    num_samples = 0
    model.eval()

    with torch.no_grad():
        for x, y in loader:
            x = x.to(device=device)
            y = y.to(device=device)
            x = x.reshape(x.shape[0], -1)

            scores = model(x)
            _, predictions = scores.max(1)
            num_correct += (predictions == y).sum()
            num_samples += predictions.size(0)

        if num_samples == 60000:
            print(f"Train accuracy = "
                  f"{float(num_correct) / float(num_samples) * 100:.2f}")
        else:
            print(f"Test accuracy = "
                  f"{float(num_correct) / float(num_samples) * 100:.2f}")

    model.train()
check_accuracy(train_loader, model)
check_accuracy(test_loader, model)
```

通过这个构建模型来解决深度学习任务的简单过程，您可以在测试和训练数据上实现大约 91% 的准确率。即使我们只利用了一个简单的全连接神经网络结构，我们也能够获得不错的结果。更重要的是，我们明白在`PyTorch`的帮助下，构建几乎任何类型的研究项目都非常简单。

## 该不该从 TensorFlow 转到 PyTorch？

在本节中，我们将权衡`PyTorch`的利弊，以得出最终结论，即是否值得从`TensorFlow`转换到`PyTorch`。为了深度学习神经网络的研究和开发，研究人员花费所有时间从`TensorFlow`过渡到`PyTorch`，这值得吗？让我们开始分析`PyTorch`的利弊。

### PyTorch 的优点

#### 1. 自然界中的蟒蛇

`PyTorch`的构建方式直观易懂，易于开发机器学习项目。`PyTorch`中部署的大部分代码都是`Pythonic`的，这意味着过程化编码类似于`Python`的大部分元素。当使用`TensorFlow`时，代码更低级，更难理解，即使您对框架有很好的理解。

因此，现在有一个额外的`Keras`高级 API 集成到`TensorFlow 2.0`中，您可以在其中更轻松地开发模型。`PyTorch`的功能可以很容易地用其他神奇的库实现，比如`Numpy`、`Scipy`和`Cython`。因为`PyTorch`的大部分语法和应用程序与传统的`Python`编程非常相似，所以学习起来也非常容易。

#### 2. 良好的文档和社区支持

`PyTorch`拥有最好的[文档之一](https://web.archive.org/web/20230131065431/https://pytorch.org/docs/stable/index.html)，可用于掌握大多数基本概念。他们有详细的描述，在那里你可以理解大部分的核心话题：`torch.Tensor`、张量属性、张量视图、`torch.autograd`等等。你也有一些深度学习项目的博客和教程支持。除了默认文档之外，整个社区都高度支持`PyTorch`及其相关项目。

#### 3. 动态图表

正如在本文前面一节中详细讨论的，`PyTorch`支持动态图，而不是`TensorFlow`的静态图。这个特性对于动态创建图表特别有用。当您无法预先确定特定计算的内存分配或其他细节时，动态创建的图形最有用。它们为用户开发项目提供了更高的灵活性。

#### 4. 许多开发人员选择 PyTorch 进行项目

最近，开发人员和研究人员倾向于更多地转向`PyTorch`来构建深度学习项目。大多数研究人员更喜欢在`GitHub`等网站上分享他们的代码和他们的`PyTorch`项目实现。

这个社区充满了奇妙的资源，当人们对某个特定的话题有任何困惑时，他们愿意伸出援助之手。在研究项目中，工作、共享和开发`PyTorch`项目更加容易。

### PyTorch 的缺点

#### 1. 缺乏可视化技术

在`TensorBoard`的帮助下，`TensorFlow`为其开发的模型的工作可视化提供了最佳选择之一。`TensorBoard`是一个非常棒的数据可视化工具包，通过它您可以监控一些功能，如训练和验证的准确性和损失、模型图、查看构建的直方图、显示图像等等。`PyTorch`在可视化方面没有太大的选择，通常最好将[TensorBoard](https://web.archive.org/web/20230131065431/https://pytorch.org/tutorials/recipes/recipes/tensorboard_with_pytorch.html)与`PyTorch`一起使用。

#### 2. 生产所需的 API 服务器

`TensorFlow`相对于`PyTorch`的另一个优势是，它有许多生产工具，可以随时部署已开发的模型。`TensorFlow`提供的可伸缩性很高，因为它是为生产准备的。

`TensorFlow Serving`为针对生产环境设计的机器学习模型提供了一个灵活的高性能服务系统。它处理大多数推理方面，并管理训练模型的生命周期。

另一方面，我们有`TorchServe`，它灵活且易于使用，但它没有`TensorFlow`的紧凑性，在与高级部署工具竞争之前还有很长的路要走。

## 结论

在本文中，我们已经涵盖了从`TensorFlow`深度学习框架成功过渡到`PyTorch`所需的大部分要素。`PyTorch`非常适合快速原型的开发。现代的开发人员在大多数研究项目中使用`PyTorch`来产生快速有效的结果。

|  | TensorFlow | PyTorch |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  | 直截了当的蟒方法 |
|  | 用于高质量可视化的张量板 | 在这方面稍有欠缺 |
|  | 复低阶张量流码 |  |
|  |  |  |
|  |  | 研究型快速原型开发 |

深度神经网络实现的多功能性、`Pythonic`性质、巨大的灵活性和构造的高速度使得该框架成为研究和开发的最佳选择之一。

### 相关来源
