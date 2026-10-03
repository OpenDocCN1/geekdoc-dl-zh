
如你所见，PyTorch 在构建自定义模型架构和损失函数方面提供了卓越的灵活性。在我们开始训练之前，还有一个函数可以自定义：优化器。让我们看看如何创建自定义优化器。

## 自定义优化器算法

优化器在训练神经网络模型中扮演着重要角色。优化器是一种在训练过程中更新模型参数的算法。当我们使用 `loss.backward()` 执行反向传播时，我们确定参数应该增加还是减少以最小化损失。优化器使用梯度来确定在每个步骤中参数应该改变多少，并进行更改。

PyTorch 有一个自己的子模块 `torch.optim`，其中包含许多内置的优化器算法，正如我们在第 3 章所看到的。要创建一个优化器，我们传入模型的参数和任何优化器特定的选项。例如，以下代码创建了一个学习率为 `0.01`、动量值为 `0.9` 的 SGD 优化器：

```
from torch import optim

optimizer = optim.SGD(model.parameters(),
                     lr=0.01, momentum=0.9)
```

在 PyTorch 中，我们还可以为不同的参数指定不同的选项。当你想为模型的不同层指定不同的学习率时，这很有用。每组参数称为一个参数组。我们可以使用字典来指定不同的选项，如下所示：

```
optim.SGD([
    {'params': model.features.parameters()},
    {'params': model.classifier.parameters(),
     'lr': 1e-3}
], lr=1e-2, momentum=0.9)
```

假设我们使用的是 AlexNet 模型，前面的代码将分类器层的学习率设置为 `1e-3`，并为特征层使用默认的学习率 `1e-2`。

PyTorch 提供了一个 `torch.optim.Optimizer` 基类，以便于创建你自己的自定义优化器。以下是 `Optimizer` 基类的简化版本：

```
from collections import defaultdict

class Optimizer(object):
    def __init__(self, params, defaults):
        self.defaults = defaults
        self.state = defaultdict(dict)
        self.param_groups = []

        param_groups = list(params)
        if len(param_groups) == 0:
            raise ValueError(
                """optimizer got an empty parameter list""")
        if not isinstance(param_groups[0], dict):
            param_groups = [{'params': param_groups}]

        for param_group in param_groups:
            self.add_param_group(param_group)

    def __getstate__(self):
        return {
            'defaults': self.defaults,
            'state': self.state,
            'param_groups': self.param_groups,
        }

    def __setstate__(self, state):
        self.__dict__.update(state)

    def zero_grad(self):
        for group in self.param_groups:
            for p in group['params']:
                if p.grad is not None:
                    p.grad.detach_()
                    p.grad.zero_()

    def step(self, closure):
        raise NotImplementedError
```

1. 根据需要定义 `state`。
2. 根据需要定义 `param_groups`。
3. 根据需要定义 `zero_grad()`。
4. 你需要编写自己的 `step()` 方法。

优化器有两个主要属性或组件：`state` 和 `param_groups`。`state` 属性是一个字典，在不同的优化器中可能有所不同。它主要用于在每次调用 `step()` 函数之间维护值。`param_groups` 属性也是一个字典。它包含参数本身以及每组的关联选项。

`Optimizer` 基类中的重要方法是 `zero_grad()` 和 `step()`。`zero_grad()` 方法用于在每次训练迭代期间将梯度归零或重置。`step()` 方法用于执行优化器算法，计算每个参数的更改，并更新模型对象中的参数。`zero_grad()` 方法已经为你实现好了。但是，在创建自定义优化器时，你必须创建自己的 `step()` 方法。

让我们通过创建我们自己的简单版本的 SGD 来演示这个过程。我们的 SGD 优化器将有一个选项——学习率（LR）。在每个优化器步骤中，我们将梯度乘以 LR 并将其加到参数上（即调整模型的权重）：

```
from torch.optim import Optimizer

class SimpleSGD(Optimizer):

    def __init__(self, params, lr='required'):
        if lr is not 'required' and lr < 0.0:
            raise ValueError(
                "Invalid learning rate: {}".format(lr))

        defaults = dict(lr=lr)
        super(SimpleSGD, self).__init__(
            params, defaults)

    def step(self):
        for group in self.param_groups:
            for p in group['params']:
                if p.grad is None:
                    continue
                d_p = p.grad
                p.add_(d_p, alpha=-group['lr'])

        return
```

`__init__()` 函数设置默认选项值，并根据输入参数初始化参数组。注意，我们不必编写任何代码来完成此操作，因为 `super(SGD, self).init(params, defaults)` 调用了基类的初始化方法。我们真正需要做的就是编写 `step()` 方法。对于每个参数组，我们通过首先将参数乘以组的 LR，然后从参数本身减去该乘积来更新参数。这是通过调用 `p.add_(d_p, alpha=-group['lr'])` 来完成的。

以下是如何使用我们的新优化器的示例：

```
optimizer = SimpleSGD(model.parameters(),
                      lr=0.001)
```

我们也可以使用以下代码为模型中的不同层定义不同的学习率。这里我们假设再次使用 AlexNet 作为模型，其层名为 `feature` 和 `classifier`：

```
optimizer = SimpleSGD([
    {'params': model.features.parameters()},
    {'params': model.classifier.parameters(),
     'lr': 1e-3}
], lr=1e-2)
```

## 自定义训练、验证和测试循环

在整本书中，我们一直在使用自定义的训练、验证和测试循环。这是因为在 PyTorch 中，所有的训练、验证和测试循环都是由程序员手动创建的。

与 Keras 不同，PyTorch 没有像 `fit()` 或 `eval()` 这样执行循环的方法。相反，PyTorch 要求你编写自己的循环。在许多情况下，这实际上是一个优势，因为你可以控制训练过程中发生的事情。

事实上，第 123 页“生成学习——使用 DCGAN 生成 Fashion-MNIST 图像”中的参考设计展示了如何创建更复杂的训练循环。

在本节中，我们将探讨编写循环的常规方式，并讨论开发者自定义循环的常见方法。让我们回顾一些常用于训练、验证和测试循环的代码：

```python
for epoch in range(n_epochs):

    # Training
    for data in train_dataloader:
        input, targets = data
        optimizer.zero_grad()
        output = model(input)
        train_loss = criterion(output, targets)
        train_loss.backward()
        optimizer.step()

    # Validation
    with torch.no_grad():
        for input, targets in val_dataloader:
            output = model(input)
            val_loss = criterion(output, targets)

    # Testing
    with torch.no_grad():
        for input, targets in test_dataloader:
            output = model(input)
            test_loss = criterion(output, targets)
```

这段代码应该看起来很熟悉，因为我们在整本书中经常使用它。我们假设 `n_epochs`、`model`、`criterion`、`optimizer` 以及 `train_`、`val_` 和 `test_dataloader` 已经定义好了。对于每个 epoch，我们执行训练和验证循环。训练循环一次处理一个批次，将批次输入发送到模型中，并计算损失。然后我们执行反向传播来计算梯度，并执行优化器来更新模型的参数。

验证循环禁用梯度计算，并将验证数据一次一个批次地通过网络。测试循环将测试数据一次一个批次地通过模型，并计算测试数据的损失。

让我们为循环添加一些额外的功能。可能性是无穷无尽的，但这个示例将演示一些简单的任务，如打印信息、重新配置模型以及在训练过程中调整超参数。让我们逐步查看以下代码，看看这是如何完成的：

```python
for epoch in range(n_epochs):
    total_train_loss = 0.0 ①
    total_val_loss = 0.0 ①

    if (epoch == epoch//2):
        optimizer = optim.SGD(model.parameters(),
                             lr=0.001) ②

    # Training
    model.train() ③
    for data in train_dataloader:
        input, targets = data
        optimizer.zero_grad()
        output = model(input)
        train_loss = criterion(output, targets)
        train_loss.backward()
        optimizer.step()
        total_train_loss += train_loss ❶

    # Validation
    model.eval() ❸
    with torch.no_grad():
        for input, targets in val_dataloader:
            output = model(input)
            val_loss = criterion(output, targets)
            total_val_loss += val_loss ❶

    print("""Epoch: {}
        Train Loss: {}
        Val Loss {}""".format(
        epoch, total_train_loss,
        total_val_loss)) ❶

    # Testing
    model.eval()
    with torch.no_grad():
        for input, targets in test_dataloader:
            output = model(input)
            test_loss = criterion(output, targets)
```

- ❶ 打印 epoch、训练损失和验证损失的示例
- ❷ 重新配置模型的示例（最佳实践）
- ❸ 在训练过程中修改超参数的示例

在前面的代码中，我们添加了一些变量来跟踪运行中的训练和验证损失，并为每个 epoch 打印它们。接下来，我们使用 `train()` 或 `eval()` 方法分别将模型配置为训练或评估模式。这仅适用于模型的 `forward()` 函数在训练和评估时行为不同的情况。

例如，一些模型可能在训练期间使用 dropout，但在验证或测试期间不应应用 dropout。在这种情况下，我们可以通过在执行前调用 `model.train()` 或 `model.eval()` 来重新配置模型。

最后，我们在训练进行到一半时修改了优化器中的学习率。这使我们能够在开始时以更快的速率进行训练，同时在训练了一半的 epoch 后对参数更新进行微调。

这个示例简单地演示了如何自定义你的循环。训练、验证和测试循环可以更复杂，例如同时训练多个网络、使用多模态数据，或设计更复杂的网络甚至可以训练其他网络。PyTorch 提供了灵活性，可以为训练、验证和测试设计特殊和创新的流程。

> **提示**

PyTorch Lightning 是一个第三方 PyTorch 包，它为训练、验证和测试循环提供了样板模板。该包提供了一个框架，允许你创建自定义循环，而无需为每个模型实现重复输入样板代码。我们将在第 8 章讨论 PyTorch Lightning。你也可以在 PyTorch Lightning 网站上找到更多信息。

在本章中，你学习了如何为在 PyTorch 中开发深度学习模型创建自己的自定义组件。随着你的模型变得越来越复杂，你可能会发现训练模型所需的时间可能变得相当长——也许是几天甚至几周。在下一章中，你将看到如何使用 PyTorch 的内置功能来加速和优化你的训练过程，从而显著减少整体模型开发时间。

# 第 6 章

## PyTorch 加速与优化

在前面的章节中，你学习了如何使用 PyTorch 的内置功能，并通过为深度学习创建自己的自定义组件来扩展这些功能。这样做使你能够快速设计新的模型和算法来训练它们。

然而，在处理非常大的数据集或更复杂的模型时，在单个 CPU 或 GPU 上训练模型可能需要极长的时间——可能需要几天甚至几周才能获得初步结果。较长的训练时间可能会变得令人沮丧，特别是当你想使用不同的超参数配置进行许多实验时。

在本章中，我们将探讨使用 PyTorch 加速和优化模型开发的最新技术。首先，我们将研究使用张量处理单元（TPU）而不是 GPU 设备，并考虑使用 TPU 可以提高性能的情况。接下来，我将向你展示如何使用 PyTorch 的内置功能进行并行处理和分布式训练。这将为在多个 GPU 和多台机器上训练模型提供快速参考，以便在有更多硬件资源时快速扩展你的训练。在探索加速训练的方法之后，我们将研究如何使用高级技术（如超参数调整、量化和剪枝）来优化你的模型。

本章还将提供参考代码以方便入门，并引用我们使用过的关键包和库。一旦你创建了模型和训练循环，你可以返回本章获取有关如何加速和优化训练过程的提示。

让我们首先探讨如何在 TPU 上运行你的模型。

### 在 TPU 上运行 PyTorch

随着深度学习和 AI 的日益普及，公司正在开发定制的硬件芯片或 ASIC，旨在优化硬件中的模型性能。谷歌为其神经网络加速开发了自己的 ASIC，称为 TPU。由于 TPU 是为神经网络设计的，它没有 GPU 的一些缺点，GPU 是为图形处理设计的。谷歌的 TPU 现在可以作为 Google Cloud TPU 的一部分供你使用。你也可以在 TPU 上运行 Google Colab。

在前面的章节中，我向你展示了如何使用 GPU 测试和训练你的深度模型。如果以下条件适用于你的用例，你应该继续使用 CPU 和 GPU 进行训练：

- 你拥有小到中等规模的模型，且批次大小较小。
- 你的模型训练时间不长。
- 数据的输入和输出是你的主要瓶颈。
- 你的计算经常分支或主要按元素进行，或者你使用稀疏内存访问。
- 你需要使用高精度。双精度不适合 TPU。

另一方面，有几种原因可能促使你选择 TPU 而非 GPU 进行训练。TPU 在执行密集向量和矩阵计算方面速度极快，它们针对特定工作负载进行了优化。当你的用例满足以下条件时，应强烈考虑使用 TPU：

- 你的模型以矩阵计算为主。
- 你的模型训练时间较长。
