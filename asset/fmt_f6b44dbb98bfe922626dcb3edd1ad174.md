
# 8 位创作者和核心贡献者谈论他们来自 PyTorch 生态系统的模型训练库

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/model-training-libraries-pytorch-ecosystem>

## 雅各布·查肯

大部分是 ML 的人。构建 MLOps 工具，编写技术资料，在 Neptune 进行想法实验。

我在 2018 年初使用 `py torch 0 . 3 . 1` 版本开始训练我的模型。我被 Pythonic 的手感、易用性和灵活性深深吸引。

在 Pytorch 中做事情要比在 Tensorflow 或 Theano 中容易得多。但是我错过的是 PyTorch 的类似 Keras 的高级接口，当时还没有太多。

快进到 2020 年，**我们在 [PyTorch 生态系统](https://web.archive.org/web/20220926085913/https://pytorch.org/ecosystem/)中有 6 个高级培训 API。**

- 但是你应该选择哪一个呢？
- 每一种使用的利弊是什么？

我想：谁能比作者自己更好地解释这些库之间的差异呢？

我拿起我的手机，请他们和我一起写一篇文章。他们都同意，这就是这个职位是如何创建的！

所以，**我请作者们谈谈他们图书馆的以下几个方面：**

- 项目理念
- API 结构
- 新用户的学习曲线
- 内置功能（开箱即用）
- 扩展能力（研究中集成的简单性）
- 再现性
- 分布式培训
- 生产化
- 流行

…他们确实回答得很透彻🙂

### 可以跳转到自己感兴趣的库或者直接到最后我的主观对比。

## 本杰明·博桑 核心撰稿人

[斯科奇](https://web.archive.org/web/20220926085913/https://github.com/skorch-dev/skorch)发展背后的**理念**可以总结如下：

- 遵循 sklearn API
- don't hide PyTorch
- 不要多此一举
- 可以被黑客攻击

这些原则规划了我们的设计空间。关于 **scikit-learn API**，它最明显的表现在你**如何训练和预测**：

```py
from skorch import NeuralNetClassifier

net = NeuralNetClassifier(...)
net.fit(X_train, y_train)
net.predict(X_test)
```

因为 skorch 正在使用这个**简单且完善的 API**，所以每个人都应该能够很快开始使用它。

但是 sklearn 的整合比"适应"和"预测"更深入。您可以将您的 skorch 模型无缝集成到 sklearn 的 `Pipeline` 中，使用 sklearn 的众多指标（无需重新实现 F1、R 等。），并配合 `GridSearchCV` 使用。

说到**参数扫描**：你可以使用任何其他的超参数搜索策略，只要有一个 sklearn 兼容的实现。

我们特别自豪的是**你可以搜索几乎任何超参数，而不需要额外的工作**。例如，如果您的模块有一个名为 `num_units` 的初始化参数，您可以立即对该参数进行网格搜索。

这里有一个**的列表，你可以用网格搜索现成的：**

- 您的 `Module` 上的任何参数（单元和层数、非线性度、辍学率等）
- 优化器（学习率、动力……）
- 标准
- `DataLoader`（批量大小，洗牌，…）
- 回调（任何参数，甚至是自定义回调）

这是它在代码中的样子：

```py
from sklearn.model_selection import GridSearchCV

params = {
    'lr': [0.01, 0.02],
    'max_epochs': [10, 20],
    'module__num_units': [10, 20],
    'optimizer__momentum': [0.6, 0.9, 0.95],
    'iterator_train__shuffle': [True, False],
    'callbacks__mycallback__someparam': [1, 2, 3],
}

net = NeuralNetClassifier(...)
gs = GridSearchCV(net, params, cv=3, scoring='accuracy')
gs.fit(X, y)

print(gs.best_score_, gs.best_params_)
```

据我所知，没有其他框架提供这种灵活性。最重要的是，通过使用 dask 并行后端，您可以 [**将超参数搜索**](https://web.archive.org/web/20220926085913/https://skorch.readthedocs.io/en/stable/user/parallelism.html) 分布到您的集群中，而不会有太多麻烦。

使用成熟的 sklearn API，skorch 用户可以**避免在纯 PyTorch 中编写训练循环、验证循环和超参数搜索时常见的样板代码**。

从 PyTorch 方面来说，我们决定不像 keras 那样将后端隐藏在抽象层之后。相反，**我们公开了 PyTorch** 的众多组件。作为用户，你可以使用 PyTorch 的 `Dataset`（想想 torchvision，包括 TTA）`DataLoader`，和学习率调度器。最重要的是，你可以不受限制地使用 PyTorch `Module` 们。

因此，我们有意识地努力**尽可能多地重用 sklearn 和 PyTorch 的现有功能**，而不是重新发明轮子。这使得 skorch **易于在你现有的代码库**上使用，或者在你最初的实验阶段后移除它，而没有任何锁定效应。

例如，您可以用任何 sklearn 模型替换神经网络，或者您可以提取 PyTorch 模块并在没有 skorch 的情况下使用它。

在重用现有功能的基础上，我们添加了一些自己的功能。最值得注意的是，skorch **可以开箱即用地处理许多常见的数据类型**。除了 `Dataset` 们，您还可以使用：

- numpy 数组，
- 火炬张量，
- 熊猫，
- 保存异构数据的 Python 字典，
- 外部/自定义数据集，如 torchvision 的 [ImageFolder。](https://web.archive.org/web/20220926085913/https://nbviewer.jupyter.org/github/skorch-dev/skorch/blob/master/notebooks/Transfer_Learning.ipynb)

我们已经付出了额外的努力来使这些与 sklearn 一起很好地工作。

此外，我们实现了一个简单而**强大的回调系统**，你可以用它来**根据你的喜好**调整 skorch 的大部分行为。我们提供的一些回调包括：

- 学习率调度程序，
- 评分功能（使用自定义或 sklearn 指标），
- 提前停车，
- 检查点，
- 参数冻结，
- 以及 TensorBoard 和 Neptune 集成。

如果这还不足以满足您的定制需求，**我们尽力帮助您实施自己的回访或您自己的模型培训师**。我们的文档包含了如何实现[定制回调](https://web.archive.org/web/20220926085913/https://skorch.readthedocs.io/en/stable/user/callbacks.html#callback-base-class)和[定制训练者](https://web.archive.org/web/20220926085913/https://skorch.readthedocs.io/en/stable/user/neuralnet.html#subclassing-neuralnet)的例子，修改每一个可能的行为直到训练步骤。

对于任何熟悉 sklearn 和 PyTorch 的人来说，不重新发明轮子的哲学应该使 skorch 易于学习。由于我们围绕定制和灵活性设计了 skorch，因此应该不难掌握。要了解更多关于 skorch 的信息，请查看这些[示例](https://web.archive.org/web/20220926085913/https://github.com/skorch-dev/skorch/tree/master/examples)和[笔记本](https://web.archive.org/web/20220926085913/https://github.com/skorch-dev/skorch/tree/master/notebooks)。

sko rch**面向生产**并用于生产。我们讨论了一些关于生产化的常见问题，特别是：

- 我们确保**是向后兼容的**，并在必要时给出足够长的折旧期。
- 可以**在 GPU 上训练，在 CPU 上服务，**
- 你可以**腌制一整只包含 skorch 模型的 sklearn `Pipeline`** 以备后用。
- 我们提供了一个助手函数来 **[将您的训练代码转换成命令行脚本](https://web.archive.org/web/20220926085913/https://github.com/skorch-dev/skorch/tree/master/examples/cli)**，它将您的所有模型参数，包括它们的文档，作为命令行参数公开，只需要三行额外的代码

也就是说，我已经实现了，或者知道有人已经实现了，更多的**研究** -y 的东西，像 **GANs** 和无数类型的**半监督学习**技术。不过，这确实需要对 skorch 有更深入的了解，所以您可能需要更深入地研究文档，或者向我们寻求 github 的指导。

就我个人而言，我还没有遇到任何人使用 skorch 进行强化学习，但我想听听人们对此有什么体验。

自从我们在 2017 年夏天首次发布 skorch 以来，该项目已经成熟了很多，并且围绕它已经发展了一个活跃的社区。在一个典型的星期里，github 上会打开一些问题，或者在 stackoverflow 上提出一个问题。我们会在一天之内回答大多数问题，如果有好的功能需求或 bug 报告，我们会尝试引导报告者自己实现它。

通过这种方式，**在项目的整个生命周期中，我们有 20 多个贡献者，其中 3 个是常客**，这意味着项目的健康不依赖于一个人。

fastai 说，skorch 和其他一些高级框架的最大区别是 skorch 不"包含电池"。这意味着，实现他们自己的模块或者使用许多现有集合中的一个（比如 torchvision）的模块取决于用户。斯科奇提供骨架，但你得带上肉。

### 何时不使用 skorch

- 超级自定义 PyTorch 代码，可能是强化学习
- 后端不可知代码（在 PyTorch、tensorflow 等之间切换）
- 根本不需要 sklearn API
- 避免非常轻微的性能开销

### 何时使用 skorch

- 获得 sklearn API 和所有相关的好处，如超参数搜索
- 大多数 PyTorch 工作流都能正常工作
- 避免样板文件，规范代码
- 使用上面讨论的许多实用程序中的一些

## 谢尔盖·科列斯尼科夫 创造者

### 哲学

催化剂背后的想法很简单：

- 在一个框架中收集所有技术、开发、深度学习的东西，
- 使重复使用枯燥的日常组件变得容易，
- 在我们的项目中关注研究和假设检验。

为了实现这一点，我们研究了一个典型的深度学习项目，它通常具有以下结构：

```py
for stage in stages:
    for epoch in epochs:
        for dataloader in dataloaders:
            for batch in dataloader:
                handle(batch)
```

想想看，大多数时候，您需要做的就是为新模型指定处理方法，以及如何将数据批量提供给该模型。那么，为什么我们把这么多时间花在实现流水线和调试训练循环上，而不是开发新东西或测试假设呢？

我们意识到有可能**将工程与研究**分开，这样我们就可以**将我们的时间一次性**投入到高质量、可重复使用的**工程**主干上**在所有项目中使用它**。

Catalyst 就是这样诞生的：一个开源的 PyTorch 框架，它允许你编写紧凑但功能齐全的管道，**抽象工程样板文件，**让你专注于项目的主要部分。

> 我们在 Catalyst 的任务。团队将使用我们的软件工程和深度学习专业知识来标准化工作流，并实现深度学习和强化学习研究人员之间的跨领域交流。

我们相信，开发摩擦的减少和思想的自由流动将导致未来数字图书馆的突破，这样的 R&D 生态系统将有助于实现这一目标。

### 学习曲线

Catalyst 可以被 DL 新手和经验丰富的专家轻松采用，这得益于两个 API：

- **笔记本 API**，它的开发重点是**简单的实验和 Jupyter 笔记本的使用**——开始你的可重复 DL 研究之路。
- **Config API**，主要关注**可伸缩性和 CLI 接口**——即使在大型集群上也能发挥 DL/RL 的威力。

说到 PyTorch 用户体验，我们真的希望它尽可能简单：

- 您可以像平时一样定义加载器、模型、标准、优化器和调度器：

```py
import torch

loaders = {"train": ..., "valid": ...}

model = Net()
criterion = torch.nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters())
scheduler = torch.optim.lr_scheduler.ReduceLROnPlateau(optimizer)
```

- 你把这些 PyTorch 对象传递给 Catalyst `Runner`

```py
from catalyst.dl import SupervisedRunner

logdir = "./logdir"
num_epochs = 42

runner = SupervisedRunner()

runner.train(
    model=model,
    criterion=criterion,
    optimizer=optimizer,
    scheduler=scheduler,
    loaders=loaders,
    logdir=logdir,
    num_epochs=num_epochs,
    verbose=True,)
```

**在几乎没有样板文件的情况下，将工程与深度学习明确分离**。这是我们觉得深度学习代码应该有的样子。

要开始使用这两种 API，你可以遵循我们的[教程和管道](https://web.archive.org/web/20220926085913/https://github.com/catalyst-team/catalyst#docs-and-examples)或者如果你不想选择，只需检查最常见的：[分类](https://web.archive.org/web/20220926085913/https://colab.research.google.com/github/catalyst-team/catalyst/blob/master/examples/notebooks/classification-tutorial.ipynb)和[分割。](https://web.archive.org/web/20220926085913/https://colab.research.google.com/github/catalyst-team/catalyst/blob/master/examples/notebooks/segmentation-tutorial.ipynb)

### 设计和架构

关于 **Notebook 和 Config API 最有趣的部分是它们使用了相同的"后端"逻辑**——`Experiment`、`Runner`、`State` 和 `Callback` 抽象，这是 Catalyst 的核心特性。

- [**实验**：](https://web.archive.org/web/20220926085913/https://github.com/catalyst-team/catalyst/blob/master/catalyst/core/experiment.py) 包含实验信息的抽象——模型、标准、优化器、调度器以及它们的超参数。它还包含有关使用的数据和转换的信息。总的来说，实验知道**你想要运行什么**。
- [**Runner**：](https://web.archive.org/web/20220926085913/https://github.com/catalyst-team/catalyst/blob/master/catalyst/core/runner.py) 知道如何进行实验的类。它包含了**如何**运行实验、阶段（催化剂的另一个显著特征）、时期和批次的所有逻辑。
