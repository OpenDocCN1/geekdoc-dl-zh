# TensorFlow 2 便携参考：机器学习模型构建与部署指南




献给我挚爱的妻子 Katy，她始终支持我并看到我最好的一面。献给我的父亲 Jerry，他培养我带着目标感去追求学习。献给我勤奋而热情的读者们，他们对持续学习的渴望与我产生共鸣，并激励我写下这本书。


## 前言

TensorFlow 生态系统已发展成许多不同的框架，以服务于各种角色和功能。这种灵活性是其广泛采用的部分原因，但也使数据科学家、机器学习（ML）工程师和其他技术利益相关者的学习曲线变得复杂。对于常见任务——如数据和特征工程、数据摄入、模型选择、训练模式、针对过拟合的交叉验证以及部署策略——管理 TensorFlow 模型的方式如此之多，以至于选择可能令人不知所措。

这本速查手册将帮助您就如何使用 TensorFlow 完成工作做出选择，包括如何使用 Python 中的 TensorFlow 2.0 设计模式设置常见的数据科学和 ML 工作流程。示例描述并演示了 TensorFlow 编码模式以及您在 ML 项目工作中可能经常遇到的其他任务。您可以将其既用作操作指南，也用作参考手册。

本书面向当前和潜在的 ML 工程师、数据科学家和企业 ML 解决方案架构师，他们希望提升在 TensorFlow 建模中可复用模式和最佳实践方面的知识和经验。也许您已经阅读过 TensorFlow 入门书籍，并且通常能跟上数据科学领域的最新进展。本书假设您具有使用 Python（以及可能的 NumPy、pandas 和 JSON 库）进行数据工程、特征工程例程和构建 TensorFlow 模型的实践经验。熟悉列表、字典和 NumPy 数组等常见数据结构也将非常有帮助。

与许多其他 TensorFlow 书籍不同，本书围绕您可能需要执行的任务构建，例如：

- 何时以及为何应将训练数据作为 NumPy 数组或流式数据集输入？（第2章和第5章）
- 如何利用迁移学习使用预训练模型？（第3章和第4章）
- 应该使用通用的 fit 函数进行训练，还是编写自定义训练循环？（第6章）
- 应如何管理和利用模型检查点？（第7章）
- 如何使用 TensorBoard 审查训练过程？（第7章）
- 如果无法将所有数据放入运行时内存中，如何使用多个加速器（如 GPU）执行分布式训练？（第8章）
- 在推理过程中如何将数据传递给模型以及如何处理输出？（第9章）
- 您的模型是否公平？（第10章）

如果您正在为这些问题而困扰，本书将对您有所帮助。

## 本书中使用的约定

本书使用以下排版约定：

*斜体*
表示新术语、URL、电子邮件地址、文件名和文件扩展名。

等宽字体
用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

等宽粗体
显示用户应按原样输入的命令或其他文本。

等宽斜体
显示应替换为用户提供的值或由上下文确定的值的文本。

> 提示
此元素表示提示或建议。

## 使用代码示例

补充材料（代码示例、练习等）可从 [https://github.com/shinchan75034/tensorflow-pocket-ref](https://github.com/shinchan75034/tensorflow-pocket-ref) 下载。

如果您对代码示例有技术问题或遇到问题，请发送电子邮件至 [bookquestions@oreilly.com](mailto:bookquestions@oreilly.com)。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O'Reilly 图书中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中的大量示例代码整合到产品文档中则需要许可。

## O'Reilly 在线学习

四十多年来，*O'Reilly Media* 一直致力于提供技术与商业培训、知识和见解，以帮助企业取得成功。

我们独特的专家和创新者网络通过书籍、文章以及我们的在线学习平台分享他们的知识和专长。O'Reilly 的在线学习平台为您提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频资源。欲了解更多信息，请访问 *http://oreilly.com*。

## 如何联系我们

请将有关本书的意见和问题寄给出版商：

O'Reilly Media, Inc.
1005 Gravenstein Highway North
Sebastopol, CA 95472
800-998-9938（美国或加拿大）
707-829-0515（国际或本地）
707-829-0104（传真）

我们为本书设有一个网页，上面列出了勘误、示例和任何其他信息。您可以通过 https://oreil.ly/tensorflow2pr 访问此页面。

发送电子邮件至 bookquestions@oreilly.com 以评论或提出有关本书的技术问题。

有关我们书籍和课程的新闻和信息，请访问 http://oreilly.com。

在 Facebook 上找到我们：http://facebook.com/oreilly

在 Twitter 上关注我们：http://twitter.com/oreillymedia

在 YouTube 上观看我们：http://youtube.com/oreillymedia

## 致谢

我非常感谢 O'Reilly 编辑们所有深思熟虑且专业的工作。此外，我还要向技术审阅者 Tony Holdroyd、Pablo Marin、Giorgio Saez 和 Axel Sirota 表示感谢，感谢他们宝贵的反馈和建议。最后，特别感谢 Rebecca Novack 和 Sarah Grey 给我机会并与我合作撰写本书。

# 第 1 章
## TensorFlow 2 简介

长期以来，TensorFlow 一直是基于 Python 的最受欢迎的开源机器学习库。它最初由 Google Brain 团队作为内部工具开发，但在 2015 年以 Apache 许可证发布。此后，它已发展成为一个充满重要资产的生态系统，用于模型开发和部署。如今，它支持各种 API 和模块，专门用于处理数据摄取和转换、特征工程、模型构建和部署等任务，以及更多其他任务。

TensorFlow 变得越来越复杂。本书的目的是帮助简化数据科学家或机器学习工程师在端到端模型开发过程中需要执行的常见任务。本书不侧重于数据科学和算法；相反，这里的示例使用预构建的模型作为载体来教授相关概念。

本书面向具有构建机器学习模型基本经验和知识的读者。强烈建议具备一定的 Python 编程熟练度。如果您从头到尾学习本书，您将获得大量关于端到端模型开发过程和主要任务的知识，包括数据工程、摄取和准备；模型训练；以及模型部署。

本书中的示例源代码是在 Google Colaboratory（简称 Colab）和运行 macOS Big Sur 11.2.3 版本的 MacBook Pro 上开发和测试的。使用的 TensorFlow 版本是 2.4.1，Python 版本是 3.7。

## TensorFlow 2 的改进

随着 TensorFlow 的发展，其复杂性也在增加。新 TensorFlow 用户的学习曲线很陡峭，因为需要记住许多不同的方面。*我该如何准备数据以进行摄取和训练？我该如何处理不同的数据类型？对于不同的处理方法，我需要考虑什么？* 这些只是您在机器学习旅程早期可能遇到的一些基本问题。

一个特别难以适应的概念是*惰性执行*，这意味着 TensorFlow 实际上不会处理您的数据，直到您明确告诉它执行整个代码。其目的是提高性能。您可以将机器学习模型视为一组节点和边（换句话说，一个图）。当您通过路径中的节点运行计算和转换数据时，结果只有数据路径中的计算被执行。换句话说，您不必计算每一个计算，只需要计算数据从输入到输出通过图的路径上直接涉及的计算。如果数据在节点之间的形状和格式没有正确匹配，当您编译模型时，您会得到一个错误。调试时，很难调查您在将数据结构或张量形状从一个节点传递到下一个节点时在哪里犯了错误。

在 TensorFlow 1.x 中，惰性执行是构建和训练机器学习模型的方式。然而，从 TensorFlow 2 开始，*即时执行*是构建和训练模型的默认方式。这一变化使得调试代码和尝试不同的模型架构变得容易得多。即时执行也使得学习 TensorFlow 变得容易得多，因为您在执行每一行代码时都会立即看到任何错误。您不再需要构建整个模型图才能调试和测试您的输入数据是否具有正确的形状。这是使 TensorFlow 2 比以前版本更易于使用的几个主要特性和改进之一。

## Keras API

Keras 由 AI 研究员 François Chollet 创建，是一个开源的、高级的深度学习 API 或框架。它兼容多个机器学习库。

*高级*意味着在较低级别有另一个框架实际执行计算——事实确实如此。这些低级框架包括 TensorFlow、Theano 和 Microsoft Cognitive Toolkit (CNTK)。Keras 的目的是为希望利用低级框架构建深度学习模型的用户提供更简单的语法和编码风格。

Chollet 于 2015 年加入 Google 后，Keras 逐渐成为 TensorFlow 采用的基石。2019 年，随着 TensorFlow 团队推出 2.0 版本，它正式将 Keras 作为 TensorFlow 的一等公民 API，称为 tf.keras，用于所有未来的版本。此后，TensorFlow 将 tf.keras 与许多其他重要模块集成在一起。例如，它与用于读取分布式训练数据的 tf.io API 无缝协作。它也与 tf.data.Dataset 类配合使用，该类用于流式处理太大而无法放入单个计算机的训练数据。本书在所有章节中都使用了这些模块。

如今，TensorFlow 用户主要依赖 tf.keras API 来快速轻松地构建深度模型。能够快速启动训练流程的便利性，使得有更多时间来尝试不同的模型架构以及调整模型和训练流程中的参数。

## TensorFlow 中的可重用模型

学术研究人员已经构建和测试了许多机器学习模型，这些模型的架构往往都很复杂。用户学习如何构建这些模型并不实际。于是出现了*迁移学习*的概念，即为一个任务开发的模型被重用来解决另一个任务，在这种情况下是由用户定义的任务。这本质上归结为将用户数据转换为模型输入和输出的适当数据结构。

自然地，人们对这些模型及其潜在用途非常感兴趣。因此，应大众需求，许多模型已在开源生态系统中可用。TensorFlow 创建了一个名为 TensorFlow Hub 的仓库，向公众免费提供这些复杂模型。如果您感兴趣，您可以尝试这些模型，而无需自己构建它们。在第 4 章中，您将学习如何从 TensorFlow Hub 下载和使用模型。一旦您这样做，您只需要注意模型在输入时期望的数据结构，并添加适合您预测目标的最终输出层。TensorFlow Hub 中的每个模型都包含简洁的文档，为您提供构建输入数据所需的信息。

另一个获取预构建模型的地方是 tf.keras.applications 模块，它是 TensorFlow 发行版的一部分。在第 4 章中，您将学习如何使用此模块来利用预构建模型处理您自己的数据。

## 使常用操作变得简单

TensorFlow 2 中的所有这些改进使得许多重要操作更容易、更方便地实现。即便如此，端到端地构建和训练机器学习模型并非易事。本书将向您展示如何从头开始处理 TensorFlow 2 模型训练过程的各个方面。以下是一些此类操作。

## 开源数据

TensorFlow 2 中集成了一个便捷的软件包——TensorFlow 数据集库。这是一个精心策划的开源数据集集合，可随时使用。该库包含图像、文本、音频、视频等多种格式的数据集。有些是 NumPy 数组，有些则是数据集结构。该库还提供了如何使用 TensorFlow 加载这些数据集的文档。通过在其产品中分发各种各样的开源数据，TensorFlow 团队确实为用户省去了大量为 TensorFlow 工作负载搜索、整合和重塑训练数据的麻烦。我们将在本书中使用的一些开源数据集包括用于结构化数据分类的泰坦尼克号数据集，以及用于图像分类的 CIFAR-10 数据集。

## 处理分布式数据集

首先，你必须处理如何使用训练数据的问题。许多教学示例使用其原生格式的预构建训练数据来教授 TensorFlow，例如小型 pandas DataFrame 或 NumPy 数组，这些数据可以很好地放入计算机内存中。然而，在更现实的情况下，你可能需要处理比计算机内存所能容纳的多得多的训练数据。从 SQL 数据库读取的表的大小很容易达到数 GB。即使你有足够的内存将其加载到 pandas DataFrame 或 NumPy 数组中，你的 Python 运行时也很可能在计算过程中耗尽内存并崩溃。

大型数据表通常以 CSV（逗号分隔值）或文本等常见格式保存为多个文件。因此，你不应尝试在 Python 运行时中加载每个文件。处理分布式数据集的正确方法是创建一个指向所有文件位置的引用。第 2 章将向你展示如何使用 `tf.io` API，它为你提供一个包含文件路径和名称列表的对象。无论数据大小和文件数量如何，这都是处理训练数据的首选方式。

## 数据流

你打算如何将数据传递给模型进行训练？这是一项重要的技能，但许多流行的教学示例通过将整个 NumPy 数组传递给模型训练例程来处理它。就像加载大型训练数据一样，如果你尝试将一个大型 NumPy 数组传递给模型进行训练，你将遇到内存问题。

处理这个问题的一个更好的方法是通过*数据流*。你不是一次性传递整个训练数据，而是流式传输一个子集或批次的数据供模型训练使用。在 TensorFlow 中，这被称为你的*数据集*。在第 2 章中，你还将学习如何从 `tf.io` 对象创建数据集。数据集对象可以从各种原生数据结构创建。在第 3 章中，你将看到如何从 CSV 文件和图像创建 `tf.data.Dataset` 对象。

通过结合使用 `tf.io` 和 `tf.data.Dataset`，你将为模型训练设置一个数据处理工作流，而无需在 Python 运行时内存中读取或打开单个数据文件。

## 数据工程

为了让模型学习有意义的特征模式，你需要对训练数据应用数据或特征工程任务。根据数据类型的不同，有不同的方法来完成这项工作。

如果你处理的是表格数据，不同列中可能有不同的值或数据类型。在第 3 章中，你将看到如何使用 TensorFlow 的 `feature_column` API 来标准化你的训练数据。它帮助你正确标记哪些列是数值型的，哪些是分类型的。

对于图像数据，你将有不同的任务。例如，数据集中的所有图像必须具有相同的尺寸。此外，像素值通常被归一化或缩放到 [0, 1] 的范围内。对于这些任务，`tf.keras` 提供了 `ImageDataGenerator` 类，它为你标准化图像大小并归一化像素值。

## 迁移学习

TensorFlow Hub 使预构建的开源模型对每个人都可用。在第 4 章中，你将学习如何使用 Keras 层 API 访问 TensorFlow Hub。此外，`tf.keras` 自带了一个预构建模型库，可以通过 `tf.keras.applications` 模块调用。在第 4 章中，你还将学习如何使用此模块进行迁移学习。

## 模型风格

使用 `tf.keras` 实现模型的方式绝对不止一种。这是因为一些深度学习模型架构或模式比其他模式更复杂。对于常见用途，按顺序设置模型架构的*符号式 API* 风格可能就足够了。另一种风格是*命令式 API*，你将模型声明为一个类，这样每次调用模型对象时，你都是在创建该类的一个实例。这需要你理解类继承的工作原理（我将在第 6 章中讨论这一点）。如果你的编程背景来自面向对象的编程语言，如 C++ 或 Java，那么这种 API 可能会让你感觉更自然。使用命令式 API 方法的另一个原因是将模型架构代码与其余工作流分开。在第 6 章中，你将学习如何设置和使用这两种 API 风格。

## 监控训练过程

监控模型在每个*epoch*（即对训练集的一次遍历）中的训练和验证情况是模型训练的一个重要方面。在每个 epoch 结束时设置一个验证步骤，是防止*模型过拟合*的最简单方法，过拟合是一种模型开始记忆训练数据模式而不是按预期学习特征的现象。在第 7 章中，你将学习如何使用各种*回调*在每个 epoch 保存模型权重和偏置。我还将引导你如何设置和使用 TensorBoard 来可视化训练过程。

## 分布式训练

即使你知道如何处理分布式数据和文件并将其流式传输到模型训练例程中，但如果你发现训练需要不切实际的时间怎么办？这就是*分布式训练*可以提供帮助的地方。它需要一个硬件加速器集群，例如图形处理单元（GPU）或张量处理单元（TPU）。这些加速器可通过许多公共云提供商获得。你也可以在 Google Colab 中免费使用单个 GPU 或 TPU（不是集群）；你将学习如何使用它以及 `tf.distribute.MirroredStrategy` 类，该类简化并减少了设置分布式训练的艰苦工作，以完成第 8 章第一部分中的示例。

在 `tf.distribute.MirroredStrategy` 之前发布的 Horovod API 来自 Uber 的工程团队，是一个相当复杂的替代方案。它专门用于在计算集群上运行训练例程。要学习如何使用 Horovod，你需要使用基于云计算的平台 Databricks 来完成第 8 章第二部分中的示例。这将帮助你学习如何重构代码以分发和分片数据供 Horovod API 使用。

## 提供你的 TensorFlow 模型服务

一旦你构建并成功训练了模型，就该持久化或存储模型，以便它可以用于处理用户输入。你将看到使用 `tf.saved_model` API 保存模型是多么容易。

通常，模型由 Web 服务托管。这就是 TensorFlow Serving 的用武之地：它是一个框架，将你的模型包装起来，并通过 HTTP 将其暴露给 Web 服务调用。在第 9 章中，你将学习如何使用 TensorFlow Serving Docker 镜像来托管你的模型。

## 改进训练体验

最后，第 10 章讨论了评估和改进模型训练过程的一些重要方面。你将学习如何使用 TensorFlow Model Analysis 模块来研究模型偏差问题。该模块提供了一个名为 Fairness Indicators 的交互式仪表板，旨在揭示模型偏差。使用 Jupyter Notebook 环境和你在第 3 章中使用泰坦尼克号数据集训练的模型，你将看到 Fairness Indicators 的工作原理。

`tf.keras` API 带来的另一个改进是它使执行超参数调优更加方便。*超参数*是与模型训练例程或模型架构相关的属性。调整它们通常是一个繁琐的过程，因为它涉及在参数空间中进行彻底搜索。在第 10 章中，你将看到如何使用 Keras Tuner 库和一种称为 Hyperband 的高级搜索算法来进行超参数调优工作。

## 总结

TensorFlow 2 是对前一版本的重大改进。其最重要的改进是将 `tf.keras` API 指定为使用 TensorFlow 的推荐方式。该 API 与 `tf.io` 和 `tf.data.Dataset` 无缝协作，实现端到端

## 第2章
数据存储与摄入

要设想如何设置一个机器学习模型来解决问题，你必须首先思考数据结构模式。在本章中，我们将探讨存储、数据格式和数据摄入的一些通用模式。通常，一旦你理解了业务问题并将其设定为数据科学问题，你就必须考虑如何将数据转换为模型训练过程可以使用的格式或结构。训练过程中的数据摄入本质上是一个数据转换管道。没有这个转换，你就无法在企业驱动或用例驱动的环境中交付和服务模型；它将仅仅是一个探索工具，无法扩展以处理大量数据。

本章将向你展示如何为两种常见的数据结构——表格和图像——设计数据摄入管道。你将学习如何通过使用TensorFlow的API使管道具有可扩展性。

*数据流*是模型以小批量方式摄入数据以进行训练的手段。Python中的数据流并非新概念。然而，掌握它是理解TensorFlow中更高级API工作原理的基础。因此，本章将从Python生成器开始。然后，我们将探讨表格数据的存储方式，包括如何指示和跟踪特征与标签。接着，我们将转向设计你的数据结构，并以讨论如何将数据摄入模型进行训练以及如何流式传输表格数据作为结束。本章的其余部分涵盖了如何组织图像数据以进行图像分类，以及如何流式传输图像数据。

## 使用Python生成器进行数据流传输

有时，Python运行时的内存不足以处理整个数据集的加载。当这种情况发生时，推荐的做法是以小批量方式加载数据。因此，在训练过程中，数据被流式传输到模型中。

以小批量方式发送数据还有许多其他优势。其中之一是梯度下降算法应用于每个批次以计算误差（即模型输出与真实值之间的差异），并逐步更新模型的权重和偏差，以使该误差尽可能小。这使我们能够并行化梯度计算，因为一个批次的误差计算（也称为*损失计算*）不依赖于其他批次。这被称为*小批量梯度下降*。在每个epoch结束时，在整个训练数据集通过模型之后，所有批次的梯度被求和，权重得到更新。然后，使用新更新的权重和偏差开始下一个epoch的训练，并计算误差。此过程根据用户定义的参数重复进行，该参数被称为*训练epoch数*。

*Python生成器*是一个返回可迭代对象的迭代器。下面是一个它如何工作的示例。让我们从NumPy库开始这个Python生成器的简单演示。我创建了一个函数`my_generator`，它接受一个NumPy数组并每次迭代数组中的两条记录：

```python
import numpy as np

def my_generator(my_array):
    i = 0
    while True:
        yield my_array[i:i+2, :] # 每次输出两个元素
        i += 1
```

这是我创建的测试数组，将被传递给my_generator：

```python
test_array = np.array([[10.0, 2.0],
                      [15, 6.0],
                      [3.2, -1.5],
                      [-3, -2]], np.float32)
```

这个NumPy数组有四条记录，每条记录由两个浮点值组成。然后我将这个数组传递给my_generator：

```python
output = my_generator(test_array)
```

要获取输出，使用：

```python
next(output)
```

输出应为：

```
array([[10.,  2.],
       [15.,  6.]], dtype=float32)
```

如果你再次运行next(output)命令，输出将会不同：

```
array([[15. ,  6. ],
       [ 3.2, -1.5]], dtype=float32)
```

如果你再次运行它，输出又会不同：

```
array([[ 3.2, -1.5],
       [-3. , -2. ]], dtype=float32)
```

如果你第四次运行它，输出现在是：

```
array([[-3., -2.]], dtype=float32)
```

现在最后一条记录显示出来了，你已经完成了这个数据的流式传输。如果你再次运行它，它将返回一个空数组：

```
array([], shape=(0, 2), dtype=float32)
```

如你所见，my_generator函数每次运行时都会流式传输NumPy数组中的两条记录。生成器函数的独特之处在于使用了yield语句而不是return语句。与return不同，yield生成一系列值，而无需将整个序列存储在Python运行时内存中。每次我们调用next函数时，yield都会继续生成一个序列，直到到达数组的末尾。

这个示例演示了如何通过生成器函数生成数据的子集。然而，在这个示例中，NumPy数组是动态创建的，因此保存在Python运行时内存中。让我们看看如何迭代存储为文件的数据集。

## 使用生成器流式传输文件内容

要理解存储中的文件如何被流式传输，你可能会发现使用CSV文件作为示例更容易。我在这里使用的文件，Pima Indians糖尿病数据集，是一个可供下载的开源数据集。下载它并将其存储在你的本地机器上。

此文件不包含标题，因此你还需要下载此数据集的列名和描述。

简而言之，此文件中的列是：

```
['Pregnancies', 'Glucose', 'BloodPressure',
'SkinThickness', 'Insulin', 'BMI',
'DiabetesPedigree', 'Age', 'Outcome']
```

让我们用以下几行代码查看此文件：

```python
import csv
import pandas as pd

file_path = 'working_data/'
file_name = 'pima-indians-diabetes.data.csv'

col_name = ['Pregnancies', 'Glucose', 'BloodPressure',
            'SkinThickness', 'Insulin', 'BMI',
            'DiabetesPedigree', 'Age', 'Outcome']
pd.read_csv(file_path + file_name, names = col_name)
```

文件的前几行如图2-1所示。

| | Pregnancies | Glucose | BloodPressure | SkinThickness | Insulin | BMI | DiabetesPedigree | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 |
| 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 |
| 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 |
| 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 |
| 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 |

图2-1. Pima Indians糖尿病数据集

由于我们想要流式传输此数据集，将其作为CSV文件读取并使用生成器输出行会更方便，就像我们在上一节中对NumPy数组所做的那样。实现这一点的方法是通过以下代码：

```python
import csv
file_path = 'working_data/'
file_name = 'pima-indians-diabetes.data.csv'

with open(file_path + file_name, newline='\n') as csvfile:
    f = csv.reader(csvfile, delimiter=',')
    for row in f:
        print(','.join(row))
```

让我们仔细看看这段代码。我们使用`with open`命令创建一个文件句柄对象`csvfile`，它知道文件存储在哪里。下一步是将其传递给CSV库中的reader函数：

```python
f = csv.reader(csvfile, delimiter=',')
```

`f`是Python运行时内存中的整个文件。要检查文件，执行这个简短的for循环：

```python
for row in f:
    print(','.join(row))
```

前几行的输出如图2-2所示。

![图2-2. Pima Indians糖尿病数据集CSV输出](img/65a89c7922a35e12a25eb7e7a4621cca_31_0.png)

图2-2. Pima Indians糖尿病数据集CSV输出

现在你已经理解了如何使用文件句柄，让我们重构前面的代码，以便我们可以在函数中使用yield，有效地创建一个生成器来流式传输文件内容：

```python
def stream_file(file_handle):
    holder = []
    for row in file_handle:
        holder.append(row.rstrip("\n"))
        yield holder
        holder = []

with open(file_path + file_name, newline = '\n') as handle:
    for part in stream_file(handle):
        print(part)
```

回想一下，Python生成器是一个使用yield来遍历可迭代对象的函数。你可以像往常一样使用`with open`获取文件句柄。然后我们将`handle`传递给生成器函数`stream_file`，该函数包含一个for循环，逐行遍历`handle`中的文件，移除换行符`\n`，然后填充一个`holder`。每一行都通过生成器中的yield传递回主线程的print函数。输出如图2-3所示。

![图2-3. 通过Python生成器输出的Pima Indians糖尿病数据集](img/65a89c7922a35e12a25eb7e7a4621cca_31_1.png)

图2-3. 通过Python生成器输出的Pima Indians糖尿病数据集

现在你已经清楚地了解了如何流式传输数据集，让我们看看如何在TensorFlow中应用这一点。正如事实证明，TensorFlow 利用这种方法构建了一个数据摄取框架。流式处理通常是摄取大量数据（例如一个表中数十万行，或分布在多个表中）的最佳方式。

## JSON 数据结构

表格数据是编码机器学习模型训练特征和标签的一种常见且方便的格式，而 CSV 可能是最常见的表格数据格式。你可以将每个由逗号分隔符分隔的字段视为一列。每列都定义了数据类型，例如数值型（整数或浮点数）或字符串型。

表格数据并非唯一结构良好的数据格式，我所说的结构良好是指每条记录都遵循相同的约定，并且每条记录中字段的顺序相同。另一种常见的数据结构是 JSON。JSON（JavaScript 对象表示法）是一种由嵌套的、分层的键值对构建的结构。你可以将键视为列名，将值视为该样本中数据的实际值。JSON 可以转换为 CSV，反之亦然。有时原始数据是 JSON 格式，需要将其转换为 CSV，因为后者更易于显示和检查。

这是一个 JSON 记录示例，展示了键值对：

```
{
    "id": 1,
    "name": {
        "first": "Dan",
        "last": "Jones"
    },
    "rating": [
        8,
        7,
        9
    ]
},
```

请注意，键 "rating" 关联的值是一个数组 [8, 7, 9]。

有许多使用 CSV 文件或表格作为训练数据并将其摄取到 TensorFlow 模型训练过程中的例子。通常，数据会被读入 pandas DataFrame。然而，这种策略仅在所有数据都能放入 Python 运行时内存中时才有效。你可以使用流式处理来处理数据，而不受 Python 运行时内存分配的限制。既然你在上一节中学习了 Python 生成器的工作原理，现在你已准备好了解 TensorFlow 的 API，它与 Python 生成器基于相同的原理运行，并学习如何使用 TensorFlow 对 Python 生成器框架的采用。

## 设置文件名模式

处理一组文件时，你会遇到文件命名约定中的模式。为了模拟一个持续生成和存储新数据的企业环境，我们将使用一个开源 CSV 文件，按行数将其拆分为多个部分，然后为每个部分添加固定前缀重命名。这种方法类似于 Hadoop 分布式文件系统 (HDFS) 命名文件各部分的方式。

如果你手头有 CSV 文件，请随意使用。如果没有，你可以下载本示例建议的 [CSV 文件](a COVID-19 dataset)。（如果你愿意，可以克隆此仓库。）

目前，你只需要 `owid-covid-data.csv`。下载后，检查文件并确定行数：

```
wc -l owid-covid-data.csv
```

输出显示有超过 32,000 行：

```
32788 owid-covid-data.csv
```

接下来，检查 CSV 文件的前三行，看看是否有标题行：

```
head -3 owid-covid-data.csv
iso_code,continent,location,date,total_cases,new_cases,total_deaths,new_deaths,total_cases_per_million,
new_cases_per_million,total_deaths_per_million,
new_deaths_per_million,new_tests,total_tests,
total_tests_per_thousand,new_tests_per_thousand,
new_tests_smoothed,new_tests_smoothed_per_thousand,tests_units,
stringency_index,population,population_density,median_age,
aged_65_older,aged_70_older,gdp_per_capita,extreme_poverty,
cardiovascular_death_rate,diabetes_prevalence,female_smokers,
male_smokers,handwashing_facilities,hospital_beds_per_thousand,
life_expectancy
AFG,Asia,Afghanistan,2019-12-31,0.0,0.0,0.0,0.0,0.0,0.0,0.0,
0.0,,,,,,,,38928341.0,
54.422,18.6,2.581,1.337,1803.987,,597.029,9.59,,37.746,0.5,64.8
```

由于此文件包含标题行，你将在每个分片文件中看到标题行。你也可以查看几行数据，看看它们实际是什么样子。

## 将单个 CSV 文件拆分为多个 CSV 文件

现在让我们将这个文件拆分为多个 CSV 文件，每个文件包含 330 行。最终你应该得到 100 个 CSV 文件，每个文件都包含标题行。如果你使用 Linux 或 macOS，请使用以下命令：

```
cat owid-covid-data.csv| parallel --header : --pipe -N330 \n'cat >owid-covid-data-part00{#}.csv'
```

对于 macOS，你可能需要先安装 parallel 命令：

```
brew install parallel
```

以下是创建的一些文件：

```
-rw-r--r--  1 mbp16  staff  54026 Jul 26 16:45
owid-covid-data-part0096.csv
-rw-r--r--  1 mbp16  staff  54246 Jul 26 16:45
owid-covid-data-part0097.csv
-rw-r--r--  1 mbp16  staff  51278 Jul 26 16:45
owid-covid-data-part0098.csv
-rw-r--r--  1 mbp16  staff  62622 Jul 26 16:45
owid-covid-data-part0099.csv
-rw-r--r--  1 mbp16  staff  15320 Jul 26 16:45
owid-covid-data-part00100.csv
```

这种模式代表了多个 CSV 格式的标准存储安排。命名约定有一个明显的模式：要么所有文件都有相同的标题行，要么都没有标题行。

保持文件命名模式是个好主意，无论你有几十个还是几百个文件，这都会派上用场。而且当你的命名模式可以很容易地用通配符表示时，更容易创建一个指向存储中所有数据的引用或文件模式对象。

在下一节中，我们将了解如何使用 TensorFlow API 创建文件模式对象，我们将用它来为这个数据集创建一个流式对象。

## 使用 tf.io 创建文件模式对象

TensorFlow tf.io API 用于引用包含具有共同命名模式文件的分布式数据集。这并不是说你想读取分布式数据集：你想要的是所有你想读取的数据集文件的文件路径和名称列表。这不是一个新想法。例如，在 Python 中，glob 库是获取类似列表的流行选择。tf.io API 简单地利用 glob 库生成符合模式对象的文件名列表：

```
import tensorflow as tf

base_pattern = 'dataset'
file_pattern = 'owid-covid-data-part*'
files = tf.io.gfile.glob(base_pattern + '/' + file_pattern)
```

files 是一个列表，包含所有属于原始 CSV 的 CSV 文件名，顺序不定：

```
['dataset/owid-covid-data-part0091.csv',
 'dataset/owid-covid-data-part0085.csv',
 'dataset/owid-covid-data-part0052.csv',
 'dataset/owid-covid-data-part0046.csv',
 'dataset/owid-covid-data-part0047.csv',
 ...]
```

这个列表将作为下一步的输入，即基于 Python 生成器创建流式数据集对象。

## 创建流式数据集对象

现在你已经准备好文件列表，可以将其作为输入来创建流式数据集对象。请注意，此代码*仅*用于演示如何将 CSV 文件列表转换为 TensorFlow 数据集对象。如果你真的要使用这些数据来训练监督式机器学习模型，你还需要执行数据清洗、归一化和聚合，所有这些我们将在第 8 章中介绍。出于本示例的目的，选择了 "new_deaths" 作为目标列：

```
csv_dataset = tf.data.experimental.make_csv_dataset(files,
    header = True,
    batch_size = 5,
    label_name = 'new_deaths',
    num_epochs = 1,
    ignore_errors = True)
```

前面的代码指定 files 中的每个文件都包含标题行。为了方便检查，我们设置了一个较小的批处理大小 5。我们还通过 label_name 指定了一个目标列，就好像我们要使用这些数据来训练监督式机器学习模型一样。num_epochs 用于指定你希望流式处理整个数据集的次数。

要查看实际数据，你需要使用 csv_dataset 对象来迭代数据：

```
for features, target in csv_dataset.take(1):
    print("Target: {}".format(target))
    print("Features:")
    for k, v in features.items():
        print("  {:>20s}: {}".format(k, v))
```

此代码使用数据集的第一批数据（take(1)），其中包含五个样本。

由于你指定了 `label_name` 作为目标列，因此其他列都被视为特征。在数据集中，内容以键值对的形式组织。上述代码的输出将类似于：

```
'Target': [ 0.  0. 16.  0.  0.]
'Features:'
    'iso_code'          : [b'SWZ' b'ESP' b'ECU' b'ISL' b'FRO']
    'continent'         :
[b'Africa' b'Europe' b'South America' b'Europe' b'Europe']
    'location'          :
[b'Swaziland' b'Spain' b'Ecuador' b'Iceland' b'Faeroe Islands']
    'date'              :
[b'2020-04-04' b'2020-02-07' b'2020-07-13' b'2020-04-01'
 b'2020-06-11']
    'total_cases'       : [9.000e+00 1.000e+00 6.787e+04
1.135e+03 1.870e+02]
    'new_cases'         : [ 0.  0. 661. 49.  0.]
    'total_deaths'      : [0.000e+00 0.000e+00 5.047e+03
2.000e+00 0.000e+00]
    'total_cases_per_million':
    [7.758000e+00 2.100000e-02 3.846838e+03
3.326007e+03 3.826870e+03]
    'new_cases_per_million': [  0.       0.      37.465
143.59    0.    ]
    'total_deaths_per_million': [  0.       0.     286.061
  5.861    0.    ]
    'new_deaths_per_million':
[0.       0.       0.907 0.       0.    ]
    'new_tests'         :
[b'' b'' b'1331.0' b'1414.0' b'']
    'total_tests'       :
[b'' b'' b'140602.0' b'20889.0' b'']
    'total_tests_per_thousand':
[b'' b'' b'7.969' b'61.213' b'']
    'new_tests_per_thousand':
[b'' b'' b'0.075' b'4.144' b'']
    'new_tests_smoothed':
[b'' b'' b'1986.0' b'1188.0' b'']
    'new_tests_smoothed_per_thousand':
[b'' b'' b'0.113' b'3.481' b'']
    'tests_units':
[b'' b'' b'units unclear' b'tests performed' b'']
    'stringency_index'  :
[89.81 11.11 82.41 53.7  0.  ]
    'population'        :
[ 1160164. 46754784. 17643060.  341250.   48865.]
    'population_density':
[79.492 93.105 66.939  3.404 35.308]
    'median_age'          :
[21.5 45.5 28.1 37.3  0.  ]
    'aged_65_older'       :
[ 3.163 19.436  7.104 14.431  0.   ]
    'aged_70_older'       :
[ 1.845 13.799  4.458  9.207  0.   ]
    'gdp_per_capita'      :
[ 7738.975 34272.36  10581.936 46482.957     0.   ]
    'extreme_poverty'     : [b'' b'1.0' b'3.6' b'0.2' b'']
    'cardiovasc_death_rate':
[333.436  99.403 140.448 117.992   0.   ]
    'diabetes_prevalence' : [3.94 7.17 5.55 5.31 0. ]
    'female_smokers'      :
[b'1.7' b'27.4' b'2.0' b'14.3' b'']
    'male_smokers'        :
[b'16.5' b'31.4' b'12.3' b'15.2' b'']
    'handwashing_facilities':
[24.097  0.    80.635  0.     0.   ]
    'hospital_beds_per_thousand':
[2.1 2.97 1.5 2.91 0. ]
    'life_expectancy'     :
[60.19 83.56 77.01 82.99 80.67]
```

这些数据是在运行时检索的（延迟执行）。根据批处理大小，每列包含五条记录。接下来，我们将讨论如何流式传输此数据集。

## 流式传输 CSV 数据集

既然已经创建了 CSV 数据集对象，你可以使用这行代码轻松地按批次迭代它，该代码使用 `iter` 函数从 CSV 数据集创建一个迭代器，并使用 `next` 函数返回迭代器中的下一个项目：

```
features, label = next(iter(csv_dataset))
```

请记住，在此数据集中有两种类型的元素：特征和标签。这些元素以元组的形式返回（类似于对象列表，但对象的顺序和值不能更改或重新分配）。你可以通过将元组元素赋值给变量来解包元组。

如果你检查标签，你会看到第一批的内容：

```
<tf.Tensor: shape=(5,), dtype=float32,
numpy=array([ 0.,  0.,  1., 33., 29.], dtype=float32)>
```

如果你再次执行相同的命令，你会看到第二批：

```
features, label = next(iter(csv_dataset))
```

让我们只看一下标签：

```
<tf.Tensor: shape=(5,), dtype=float32,
numpy=array([ 7., 15.,  1.,  0.,  6.], dtype=float32)>
```

确实，这是第二批观测值；它包含与第一批不同的值。这就是在数据摄入管道中生成流式 CSV 数据集的方式。当每个批次被发送到模型进行训练时，模型在 *前向传播* 中计算预测，该过程通过将输入值与神经网络每个节点中的当前权重和偏差相乘来计算输出。然后，它将预测与标签进行比较并计算损失函数。接下来是 *反向传播*，模型计算相对于预期输出的变化，并反向遍历网络的每个节点以更新权重和偏差。然后模型重新计算并更新梯度。新的一批数据被发送到模型进行训练，该过程重复进行。

接下来，我们将看看如何组织图像数据以进行存储，并像流式传输结构化数据一样流式传输它们。

## 组织图像数据

图像分类任务需要以特定方式组织图像，因为与 CSV 或表格数据不同，为图像附加标签需要特殊的技术。组织图像文件的一种简单且常见的模式是使用以下目录结构：

```
<PROJECT_NAME>
    train
        class_1
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
        class_n
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
    validation
        class_1
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
        class_n
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
    test
        class_1
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
        class_n
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
```

`<PROJECT_NAME>` 是基础目录。其下第一层包含训练、验证和测试目录。在每个目录中，都有以图像标签命名的子目录（class_1、class_2 等，在以下示例中是花卉类型），每个子目录包含原始图像文件。如图 2-4 所示。

这种结构很常见，因为它便于跟踪标签及其对应的图像，但这绝不是组织图像数据的唯一方式。让我们看看另一种组织图像的结构。这与前一种非常相似，只是训练、测试和验证是分开的。在 `<PROJECT_NAME>` 目录正下方是不同图像类别的目录，如图 2-5 所示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_41_0.png)

图 2-4. 用于图像分类和训练工作划分的文件组织

![](img/65a89c7922a35e12a25eb7e7a4621cca_41_1.png)

图 2-5. 基于标签的图像文件组织

## 使用 TensorFlow 图像生成器

现在让我们看看如何处理图像。除了文件组织的细微差别外，处理图像还需要某些步骤来标准化和规范化图像文件。模型架构要求所有图像具有固定的形状（固定的尺寸）。在像素级别，值被规范化，通常归一化到 [0, 1] 范围（将像素值除以 255）。

在这个例子中，你将使用一个包含五种不同类型花卉的开源图像集（或者随意使用你自己的图像集）。我们假设图像应为 224 × 224 像素，其中尺寸对应于高度和宽度。如果你想使用预训练的残差神经网络（ResNet）作为图像分类器，这些是输入图像的预期尺寸。

首先，让我们下载图像。以下代码下载五种类型的花卉，它们都具有不同的尺寸，并将它们放入后面 **图 2-6** 所示的文件结构中：

```
import tensorflow as tf

data_dir = tf.keras.utils.get_file(
    'flower_photos',
    'https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz', untar=True)
```

我们将 `data_dir` 称为基础目录。它应该类似于：

```
'/Users/XXXXX/.keras/datasets/flower_photos'
```

如果你列出基础目录的内容，你会看到：

```
-rw-r-----  1 mbp16  staff  418049 Feb  8  2016 LICENSE.txt
drwxr-x---  801 mbp16  staff   25632 Feb 10  2016 tulips
drwxr-x---  701 mbp16  staff   22432 Feb 10  2016 sunflowers
drwxr-x---  643 mbp16  staff   20576 Feb 10  2016 roses
drwxr-x---  900 mbp16  staff   28800 Feb 10  2016 dandelion
drwxr-x---  635 mbp16  staff   20320 Feb 10  2016 daisy
```

流式传输图像有三个步骤。让我们仔细看看：

1.  创建一个 ImageDataGenerator 对象并指定规范化参数。使用 `rescale` 参数表示规范化比例，使用 `validation_split` 参数指定 20% 的数据将被留出用于交叉验证：

```
train_datagen = tf.keras.preprocessing.image.ImageDataGenerator(
    rescale = 1./255,
    validation_split = 0.20)
```

或者，你可以将 `rescale` 和 `validation_split` 包装成一个由键值对组成的字典：

```
datagen_kwargs = dict(rescale=1./255,
                     validation_split=0.20)
```

train_datagen = tf.keras.preprocessing.image.ImageDataGenerator(**datagen_kwargs)

这是一种便捷的方式，可以重用相同的参数，并将多个输入参数统一管理。（将字典数据结构传递给函数是一种Python技术，称为*字典解包*。）

2.  将`ImageDataGenerator`对象连接到数据源，并指定参数将图像调整为固定尺寸：

```
IMAGE_SIZE = (224, 224) # Image height and width
BATCH_SIZE = 32
dataflow_kwargs = dict(target_size=IMAGE_SIZE,
                      batch_size=BATCH_SIZE,
                      interpolation="bilinear")

train_generator = train_datagen.flow_from_directory(
    data_dir, subset="training", shuffle=True,
    **dataflow_kwargs)
```

3.  准备一个用于索引标签的映射。在这一步中，你检索生成器为每个标签分配的索引，并创建一个将索引映射回实际标签名称的字典。TensorFlow生成器内部会跟踪`data_dir`下目录名称对应的标签。可以通过`train_generator.class_indices`检索，它返回标签和索引的键值对。你可以利用这一点将其反转，以便在部署模型进行评分时使用。模型将输出索引。要实现这种反向查找，只需反转由`train_generator.class_indices`生成的标签字典即可：

```
labels_idx = (train_generator.class_indices)
idx_labels = dict((v,k) for k,v in labels_idx.items())
```

以下是`idx_labels`的内容：

```
{0: 'daisy', 1: 'dandelion', 2: 'roses',
 3: 'sunflowers', 4: 'tulips'}
```

现在你可以检查train_generator生成的项目的形状：

```
for image_batch, labels_batch in train_generator:
    print(image_batch.shape)
    print(labels_batch.shape)
    break
```

预期会看到生成器遍历基础目录时产生的第一批数据的以下输出：

```
(32, 224, 224, 3)
(32, 5)
```

第一个元组表示批次大小为32张图像，每张图像的维度为224 × 224 × 3（高度 × 宽度 × 深度，其中深度代表RGB三个颜色通道）。第二个元组表示32个标签，每个标签对应五种花类型中的一种。它是根据idx_labels进行独热编码的。

## 流式交叉验证图像

回想一下，在创建用于流式传输训练数据的生成器时，你指定了`validation_split`参数，其值为0.2。如果不这样做，`validation_split`默认为0。如果`validation_split`设置为非零小数，当你调用`flow_from_directory`方法时，还必须指定`subset`为`training`或`validation`。在前面的例子中，是`subset="training"`。

你可能想知道，在我们之前创建训练生成器的过程中，如何知道哪些图像属于训练子集。嗯，如果你重新赋值并重用训练生成器，就不必知道这一点：

```
valid_datagen = train_generator

valid_generator = valid_datagen.flow_from_directory(
    data_dir, subset="validation", shuffle=False,
    **dataflow_kwargs)
```

如你所见，TensorFlow生成器知道并跟踪训练和验证子集，因此你可以重用同一个生成器来流式传输不同的子集。`dataflow_kwargs`字典也被重用。这是TensorFlow生成器提供的一个便捷功能。

因为你重用了`train_datagen`，所以可以确保图像缩放的方式与训练图像相同。并且在`valid_datagen.flow_from_directory`方法中，你将传入相同的`dataflow_kwargs`字典，以设置交叉验证图像的大小与训练图像相同。

如果你更喜欢自己将图像组织为训练、验证和测试集，你之前学到的内容仍然适用，但有两个例外。首先，你的`data_dir`位于训练、验证或测试目录的层级。其次，你不需要在`ImageDataGenerator`中指定`validation_split`，也不需要在`flow_from_directory`中指定`subset`。

## 检查调整大小后的图像

现在让我们检查从生成器输出的调整大小后的图像。以下是用于迭代生成器流式传输的一批数据的代码片段：

```
import matplotlib.pyplot as plt
import numpy as np

image_batch, label_batch = next(iter(train_generator))

fig, axes = plt.subplots(8, 4, figsize=(10, 20))
axes = axes.flatten()
for img, lbl, ax in zip(image_batch, label_batch, axes):
    ax.imshow(img)
    label_ = np.argmax(lbl)
    label = idx_labels[label_]
    ax.set_title(label)
    ax.axis('off')
plt.show()
```

此代码将从生成器产生的第一批数据中生成32张图像（见图2-6）。

![](img/65a89c7922a35e12a25eb7e7a4621cca_46_0.png)

图2-6. 一批调整大小后的图像

让我们检查一下代码：

```
image_batch, label_batch = next(iter(train_generator))
```

这行代码使用生成器遍历基础目录。它对生成器应用`iter`函数，并利用`next`函数将图像批次和标签批次作为NumPy数组输出：

```
fig, axes = plt.subplots(8, 4, figsize=(10, 20))
```

这行代码设置你期望的子图数量，即32个，也就是你的批次大小：

```
axes = axes.flatten()
for img, lbl, ax in zip(image_batch, label_batch, axes):
    ax.imshow(img)
    label_ = np.argmax(lbl)
    label = idx_labels[label_]
    ax.set_title(label)
    ax.axis('off')
plt.show()
```

然后你设置图形坐标轴，使用for循环将NumPy数组显示为图像和标签。如图2-6所示，所有图像都被调整为224 × 224像素的正方形。尽管子图容器是一个`figsize=(10, 20)`的矩形，但你可以看到所有图像都是正方形。这意味着你在生成器工作流中调整和归一化图像的代码按预期工作。

## 总结

在本章中，你学习了使用Python进行流式数据传输的基础知识。这是处理大型分布式数据集时的常用技术。你还看到了一些用于表格和图像数据的常见文件组织模式。

在关于表格数据的部分，你学习了如何选择良好的文件命名约定可以更容易地构建对所有文件的引用，无论文件数量有多少。这意味着你现在知道如何构建一个可扩展的管道，可以根据需要将任意数量的数据摄入Python运行时以供任何用途使用（在本例中，是供TensorFlow创建数据集）。

你还学习了图像文件通常如何在文件存储中组织，以及如何将图像与标签关联起来。在下一章中，你将利用这里学到的关于数据组织和流式传输的知识，将其与模型训练过程集成。

# 第3章
数据预处理

在本章中，你将学习如何为训练准备和设置数据。机器学习工作中最常见的数据格式是表格、图像和文本。每种格式都有常用的实践技术，当然，你如何设置数据工程管道将取决于你的问题陈述和你试图预测的内容。

我将详细探讨所有三种格式，使用具体示例引导你了解这些技术。所有数据都可以直接读入你的Python运行时内存；然而，这不是最有效利用计算资源的方式。在讨论文本数据时，我将特别关注分词和词典。在本章结束时，你将学会如何为训练准备表格、图像和文本数据。

## 为训练准备表格数据

在表格数据集中，识别哪些列被视为分类列非常重要，因为你必须将其值编码为类别或类别的二进制表示（独热编码），而不是数值。表格数据集的另一个方面是多个特征之间可能存在交互。本节还将探讨TensorFlow提供的API，以简化列交互建模。

我们经常会遇到以CSV文件形式存在的表格数据集，或者仅仅是数据库查询的结构化输出。在本例中，我们将从一个已经存在于pandas DataFrame中的数据集开始，然后学习如何转换它并为模型训练做好准备。我们将使用*Titanic*数据集，这是一个开源的表格数据集，因其规模适中且易于获取，常被用于教学。该数据集包含每位乘客的属性，如年龄、性别、船舱等级以及是否幸存。我们将尝试根据乘客的属性或特征来预测每位乘客的生存概率。请注意，这是一个仅用于教学和学习的小型数据集。在实际应用中，你的数据集可能会大得多。你可能会做出不同的决策，并为其中一些输入参数选择不同的默认值，因此请不要过于拘泥于本示例。

首先加载所有必要的库：

```python
import functools
import numpy as np
import tensorflow as tf
import pandas as pd
from tensorflow import feature_column
from tensorflow.keras import layers
from sklearn.model_selection import train_test_split
```

从Google的公共存储中加载数据：

```python
TRAIN_DATA_URL = "https://storage.googleapis.com/tf-datasets/titanic/train.csv"
TEST_DATA_URL = "https://storage.googleapis.com/tf-datasets/titanic/eval.csv"

train_file_path = tf.keras.utils.get_file("train.csv", TRAIN_DATA_URL)
test_file_path = tf.keras.utils.get_file("eval.csv", TEST_DATA_URL)
```

现在查看`train_file_path`：

```python
print(train_file_path)
```

```
/root/.keras/datasets/train.csv
```

这个文件路径指向一个CSV文件，我们将把它读取为pandas DataFrame：

```python
titanic_df = pd.read_csv(train_file_path, header='infer')
```

图3-1展示了titanic_df作为pandas DataFrame的样子。

![](img/65a89c7922a35e12a25eb7e7a4621cca_52_0.png)

图3-1. 作为pandas DataFrame的Titanic数据集

### 标记列

如图3-1所示，此数据中包含数值型和分类型列。目标列，即用于预测的列，是“survived”列。你需要将其标记为目标，并将其余列标记为特征。

> 提示

在TensorFlow中，一个最佳实践是将你的表格转换为流式数据集。这种做法确保数据的大小不会影响内存消耗。

为此，TensorFlow提供了函数`tf.data.experimental.make_csv_dataset`：

```python
LABEL_COLUMN = 'survived'
LABELS = [0, 1]

train_ds = tf.data.experimental.make_csv_dataset(
    train_file_path,
    batch_size=3,
    label_name=LABEL_COLUMN,
    na_value="?",
    num_epochs=1,
    ignore_errors=True)

test_ds = tf.data.experimental.make_csv_dataset(
    test_file_path,
    batch_size=3,
    label_name=LABEL_COLUMN,
    na_value="?",
    num_epochs=1,
    ignore_errors=True)
```

在前面的函数签名中，你指定了希望为其生成数据集对象的文件路径。`batch_size`被任意设置为一个较小的值（本例中为3），以便于检查数据。我们还将`label_name`设置为“survived”列。为了数据质量，如果任何单元格中指定了问号（?），你希望它被解释为“NA”（不适用）。对于训练，将`num_epochs`设置为遍历数据集一次。你可以忽略任何解析错误或空行。

接下来，检查数据：

```python
for batch, label in train_ds.take(1):
    print(label)
    for key, value in batch.items():
        print("{}: {}".format(key,value.numpy()))
```

输出将类似于图3-2。

```
tf.Tensor([1 1 0], shape=(3,), dtype=int32)
sex: [b'female' b'female' b'male']
age: [51. 30. 28.]
n_siblings_spouses: [1 3 0]
parch: [0 1 0]
fare: [77.958 21.     7.854]
class: [b'First' b'Second' b'Third']
deck: [b'D' b'unknown' b'unknown']
embark_town: [b'Southampton' b'Southampton' b'Southampton']
alone: [b'n' b'n' b'y']
```

图3-2. Titanic数据集的一个批次

以下是训练范式以消费你的训练数据集的主要步骤：

1.  按特征类型指定列。
2.  决定是否嵌入或交叉列。
3.  选择感兴趣的列，可能作为实验。
4.  创建一个“特征层”供训练范式使用。

既然你已经将数据设置为数据集，你就可以按其特征类型（如数值型或分类型，必要时进行分箱）来指定每一列。如果唯一类别太多且降维会有所帮助，你也可以嵌入该列。

让我们继续第一步。有四个数值型列：age、n_siblings_spouses、parch和fare。五个分类型列：sex、class、deck、embark_town和alone。完成后，你将创建一个`feature_columns`列表来保存所有特征列。

以下是严格基于实际数值、不进行任何转换来指定数值型列的方法：

```python
feature_columns = []

### numeric cols
for header in ['age', 'n_siblings_spouses', 'parch', 'fare']:
  feature_columns.append(feature_column.numeric_column(header))
```

请注意，除了直接使用age，你也可以将age分箱，例如按年龄分布的分位数。但分箱边界（分位数）是多少呢？你可以检查pandas DataFrame中数值型列的一般统计信息：

```python
titanic_df.describe()
```

图3-3显示了输出。

| | survived | age | n_siblings_spouses | parch | fare |
|---|---|---|---|---|---|
| count | 627.000000 | 627.000000 | 627.000000 | 627.000000 | 627.000000 |
| mean | 0.387560 | 29.631308 | 0.545455 | 0.379585 | 34.385399 |
| std | 0.487582 | 12.511818 | 1.151090 | 0.792999 | 54.597730 |
| min | 0.000000 | 0.750000 | 0.000000 | 0.000000 | 0.000000 |
| 25% | 0.000000 | 23.000000 | 0.000000 | 0.000000 | 7.895800 |
| 50% | 0.000000 | 28.000000 | 0.000000 | 0.000000 | 15.045800 |
| 75% | 1.000000 | 35.000000 | 1.000000 | 0.000000 | 31.387500 |
| max | 1.000000 | 80.000000 | 8.000000 | 5.000000 | 512.329200 |

图3-3. Titanic数据集中数值型列的统计信息

让我们尝试三个年龄分箱边界：23、28和35。这意味着乘客年龄将被分组到第一分位数、第二分位数和第三分位数（如图3-3所示）：

```python
age = feature_column.numeric_column('age')
age_buckets = feature_column.bucketized_column(age, boundaries=[23, 28, 35])
```

因此，除了“age”，你还生成了另一个列“age_bucket”。

为了理解每个分类型列的性质，了解其中的唯一值会很有帮助。你需要用每列中的唯一条目来编码词汇表。对于分类型列，这意味着你需要确定哪些条目是唯一的：

```python
h = {}
for col in titanic_df:
    if col in ['sex', 'class', 'deck', 'embark_town', 'alone']:
        print(col, ':', titanic_df[col].unique())
        h[col] = titanic_df[col].unique()
```

结果如图3-4所示。

```
sex : ['male' 'female']
class : ['Third' 'First' 'Second']
deck : ['unknown' 'C' 'G' 'A' 'B' 'D' 'F' 'E']
embark_town : ['Southampton' 'Cherbourg' 'Queenstown' 'unknown']
alone : ['n' 'y']
```

图3-4. 数据集中每个分类型列的唯一值

你需要以字典格式跟踪这些唯一值，以便模型进行映射和查找。因此，你将编码“sex”列中的唯一分类值：

```python
sex_type = feature_column.categorical_column_with_vocabulary_list(
    'Type', ['male', 'female'])
sex_type_one_hot = feature_column.indicator_column(sex_type)
```

然而，如果列表很长，写出来就不方便了。相反，当你遍历分类型列时，可以将每列的唯一值保存在Python字典数据结构`h`中以备将来查找。然后你可以将唯一值作为列表传递给这些词汇表：

```python
sex_type = feature_column.categorical_column_with_vocabulary_list(
    'Type', h.get('sex').tolist())
sex_type_one_hot = feature_column.indicator_column(sex_type)

class_type = feature_column.categorical_column_with_vocabulary_list(
    'Type', h.get('class').tolist())
class_type_one_hot = feature_column.indicator_column(class_type)

deck_type = feature_column.categorical_column_with_vocabulary_list(
    'Type', h.get('deck').tolist())
deck_type_one_hot = feature_column.indicator_column(deck_type)

embark_town_type = feature_column.categorical_column_with_vocabulary_list(
    'Type', h.get('embark_town').tolist())
embark_town_type_one_hot = feature_column.indicator_column(embark_town_type)

alone_type = feature_column.categorical_column_with_vocabulary_list(
    'Type', h.get('alone').tolist())
alone_one_hot = feature_column.indicator_column(alone_type)
```

你也可以嵌入“deck”列，因为它有八个唯一值，比其他分类型列都多。将其维度降低到3：deck = feature_column.categorical_column_with_vocabulary_list(
    'deck', titanic_df.deck.unique())
deck_embedding = feature_column.embedding_column(deck, dimension=3)

另一种降低分类列维度的方法是使用*哈希特征列*。这种方法根据输入数据计算一个哈希值，然后为数据指定一个哈希桶。以下代码将“class”列的维度降低到4：

```
class_hashed = feature_column.categorical_column_with_hash_bucket(
    'class', hash_bucket_size=4)
```

### 将列交互编码为可能的特征

现在到了最有趣的部分：你将寻找不同特征之间的交互（这被称为*交叉列*），并将这些交互编码为可能的特征。这也是你的直觉和领域知识能够为你的特征工程工作带来益处的地方。例如，基于*泰坦尼克号*灾难的历史背景，一个想到的问题是：一等舱的女性是否比二等舱或三等舱的女性更有可能幸存？要将其重新表述为一个数据科学问题，你需要考虑乘客性别和船舱等级之间的交互。然后，你需要选择一个初始维度大小来表示数据的变异性。假设你任意决定将变异性分为五个维度（hash_bucket_size）：

```
cross_type_feature = feature_column.crossed_column(['sex', 'class'], hash_bucket_size=5)
```

现在你已经创建了所有特征，你需要将它们组合起来——也许还需要进行实验来决定在训练过程中包含哪些特征。为此，你首先需要创建一个列表来保存所有你想使用的特征：

```
feature_columns = []
```

然后，你将每个感兴趣的特征附加到列表中：

```
### 附加数值列
for header in ['age', 'n_siblings_spouses', 'parch', 'fare']:
    feature_columns.append(feature_column.numeric_column(header))

### 附加分桶列
age = feature_column.numeric_column('age')
age_buckets = feature_column.bucketized_column(age, boundaries=[23, 28, 35])
feature_columns.append(age_buckets)

### 附加分类列
indicator_column_names = ['sex', 'class', 'deck', 'embark_town', 'alone']
for col_name in indicator_column_names:
    categorical_column = feature_column.categorical_column_with_vocabulary_list(
        col_name, titanic_df[col_name].unique())
    indicator_column = feature_column.indicator_column(categorical_column)
    feature_columns.append(indicator_column)

### 附加嵌入列
deck = feature_column.categorical_column_with_vocabulary_list(
    'deck', titanic_df.deck.unique())
deck_embedding = feature_column.embedding_column(deck, dimension=3)
feature_columns.append(deck_embedding)

### 附加交叉列
feature_columns.append(feature_column.indicator_column(cross_type_feature))
```

现在创建一个特征层：

```
feature_layer = tf.keras.layers.DenseFeatures(feature_columns)
```

这个层将作为你即将构建和训练的模型的第一层（输入层）。这就是你为模型的训练过程提供所有特征工程框架的方式。

## 创建交叉验证数据集

在开始训练之前，你必须创建一个用于交叉验证的小数据集。由于最初只有两个分区（训练集和测试集），生成交叉验证数据集的一种方法是简单地细分其中一个分区：

```
val_df, test_df = train_test_split(test_df, test_size=0.4)
```

这里，原始test_df分区的40%被随机保留为test_df，剩余的60%现在成为val_df。通常，测试数据集是三个数据集（训练集、验证集、测试集）中最小的，因为它们仅用于最终评估，而不在模型训练期间使用。

现在你已经处理好了特征工程和数据分区，还有一件事要做：使用数据集将数据流式传输到训练过程中。你将把三个DataFrame（训练集、验证集和测试集）中的每一个转换为自己的数据集：

```
batch_size = 32
labels = train_df.pop('survived')
working_ds = tf.data.Dataset.from_tensor_slices((dict(train_df), labels))
working_ds = working_ds.shuffle(buffer_size=len(train_df))
train_ds = working_ds.batch(batch_size)
```

如前面的代码所示，首先你需要任意决定每个批次包含多少样本（batch_size）。然后你需要设置一个标签指定（survived）。tf.data.Dataset.from_tensor_slices方法接受一个元组作为参数。在这个元组中，有两个元素：特征列和标签列。

第一个元素是dict(train_df)。这个dict操作本质上将DataFrame转换为键值对，其中每个键代表一个列名，相应的值是该列中值的数组。另一个元素是labels。

最后，我们对数据集进行洗牌和批处理。由于此转换将应用于所有三个数据集，将这些步骤组合成一个辅助函数以减少重复会很方便：

```
def pandas_to_dataset(dataframe, shuffle=True, batch_size=32):
    dataframe = dataframe.copy()
    labels = dataframe.pop('survived')
    ds = tf.data.Dataset.from_tensor_slices((dict(dataframe), labels))
    if shuffle:
        ds = ds.shuffle(buffer_size=len(dataframe))
    ds = ds.batch(batch_size)
    return ds
```

现在你可以将此函数应用于验证数据和测试数据：

```
val_ds = pandas_to_dataset(val_df, shuffle=False, batch_size=batch_size)
test_ds = pandas_to_dataset(test_df, shuffle=False, batch_size=batch_size)
```

## 启动模型训练过程

现在你准备好开始模型训练过程了。从技术上讲，这不是预处理的一部分，但浏览这个简短的部分将让你看到你所做的工作如何融入模型训练过程本身。

你将从构建模型架构开始：

```
model = tf.keras.Sequential([
    feature_layer,
    layers.Dense(128, activation='relu'),
    layers.Dense(128, activation='relu'),
    layers.Dropout(.1),
    layers.Dense(1)
])
```

为了演示目的，你将构建一个简单的两层深度学习感知器模型，这是前馈神经网络的基本配置。（有关更多信息，请参阅Aurélien Géron的《神经网络与深度学习》（O'Reilly））。请注意，由于这是一个多层感知器模型，你将使用顺序API。在此API内，第一层是feature_layer，它代表了所有用于建模特征交互的特征工程逻辑和派生特征，例如年龄分箱和交叉。

编译模型并为二元分类设置损失函数：

```
model.compile(optimizer='adam',
              loss=tf.keras.losses.BinaryCrossentropy(from_logits=True),
              metrics=['accuracy'])
```

然后你可以开始训练。你将只训练10个epoch：

```
model.fit(train_ds,
          validation_data=val_ds,
          epochs=10)
```

你可以预期得到类似于图3-5所示的结果。

![](img/65a89c7922a35e12a25eb7e7a4621cca_61_0.png)

## 总结

在本节中，你了解了如何处理由多种数据类型组成的表格数据。你还看到TensorFlow提供了一个feature_column API，它能够正确转换数据类型、处理分类数据以及进行特征交叉以探索潜在的交互。这个API对于简化数据和特征工程任务非常有帮助。

## 准备图像数据进行处理

对于图像，你需要将所有图像重塑或重新采样为相同的像素数；这被称为*标准化*。你还需要确保所有像素值都在相同的颜色范围内，以便它们落在每个像素的RGB值的有限范围内。

图像数据具有不同的文件扩展名，例如*.jpg*、*.tiff*和*.bmp*。这些实际上并不成问题，因为Python和TensorFlow中有API可以读取和解析任何文件扩展名的图像。图像数据的棘手之处在于捕获其维度——高度、宽度和深度——以像素数衡量。（如果是用RGB编码的彩色图像，这些会显示为三个独立的通道。）

如果你数据集中的所有图像（包括训练、验证以及测试或部署期间的所有图像）都预期具有相同的维度*并且*你打算构建自己的模型，那么处理图像数据问题不大。但是，如果你想利用预构建的模型，如ResNet或Inception，那么你必须符合它们的图像要求。例如，ResNet要求每个输入图像为224 × 224 × 3像素，并以NumPy多维数组的形式呈现。这意味着在预处理例程中，你必须重新采样图像以符合这些维度。

另一种需要重新采样的情况是，当你无法合理地期望所有图像，尤其是在部署期间，都具有相同的大小时。在这种情况下，你需要在构建模型时考虑合适的图像维度，然后设置预处理例程以确保正确完成重新采样。

在本节中，你将使用TensorFlow提供的花卉数据集。它包含五种类型的花卉和不同的图像尺寸。这是一个方便使用的数据集，因为所有图像都已经是JPEG格式。你将处理这些图像数据来训练一个模型，以解析每张图像并将其分类为五种花卉类别之一。

像往常一样，导入所有必要的库：

```python
import tensorflow as tf
import numpy as np
import matplotlib.pyplot as plt
import pathlib
```

现在从URL下载花卉数据集：

```python
data_dir = tf.keras.utils.get_file(
    'flower_photos',
    'https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz',
    untar=True)
```

这个文件是一个压缩的TAR归档文件。因此，你需要设置`untar=True`。

使用`tf.keras.utils.get_file`时，默认情况下，你会在`~/.keras/datasets`目录中找到下载的数据。

在Mac或Linux系统的Jupyter Notebook单元格中，执行：

```bash
!ls -lrt ~/.keras/datasets/flower_photos
```

你会看到如图3-6所示的花卉数据集。

```
total 604
drwxr-xr-x 2 270850 5000 36864 Feb 10  2016 tulips
drwxr-xr-x 2 270850 5000 36864 Feb 10  2016 sunflowers
drwxr-xr-x 2 270850 5000 36864 Feb 10  2016 roses
drwxr-xr-x 2 270850 5000 49152 Feb 10  2016 dandelion
drwxr-xr-x 2 270850 5000 36864 Feb 10  2016 daisy
-rw-r--r-- 1 270850 5000 418049 Feb  9  2016 LICENSE.txt
```

图3-6. 花卉数据集文件夹

现在让我们看看其中一种花卉类型：

```bash
!ls -lrt ~/.keras/datasets/flower_photos/roses | head -10
```

你应该会看到前九张图片，如图3-7所示。

```
-rw-r----- 1 270850 5000 33399 Jan 11 2016 7409458444_0bfc9a0682_n.jpg
-rw-r----- 1 270850 5000 102758 Jan 11 2016 7345657862_68936e6e79a.jpg
-rw-r----- 1 270850 5000 78020 Jan 11 2016 9334512842_5590b7012b.jpg
-rw-r----- 1 270850 5000 106202 Jan 11 2016 5515115116_5558551511.jpg
-rw-r----- 1 270850 5000 108384 Jan 11 2016 5736328472_8f25e6fe67.jpg
-rw-r----- 1 270850 5000 40554 Jan 11 2016 3997609936_8db20b7141.jpg
-rw-r----- 1 270850 5000 24491 Jan 11 2016 3997609936_8db20b7141.jpg
-rw-r----- 1 270850 5000 126699 Jan 11 2016 5251835302_d5a63f552e.jpg
-rw-r----- 1 270850 5000 26655 Jan 11 2016 3667366832_7a8017c528_n.jpg
```

图3-7. 玫瑰目录中的九个示例图像文件

这些图像的尺寸各不相同。你可以通过检查几张图片来验证这一点。这里有一个辅助函数，你可以利用它来以原始尺寸显示图像：¹

```python
def display_image_in_actual_size(im_path):

    dpi = 100
    im_data = plt.imread(im_path)
    height, width, depth = im_data.shape
    # 图像需要多大的尺寸（英寸）才能适配？
    figsize = width / float(dpi), height / float(dpi)
    # 创建一个正确尺寸的图形，其中包含一个占据整个图形的坐标轴
    fig = plt.figure(figsize=figsize)
    ax = fig.add_axes([0, 0, 1, 1])
    # 隐藏坐标轴、刻度等。
    ax.axis('off')
    # 显示图像。
    ax.imshow(im_data, cmap='gray')
    plt.show()
```

让我们用它来显示一张图片（如图3-8所示）：

```python
IMAGE_PATH = "/root/.keras/datasets/flower_photos/roses/7409458444_0bfc9a0682_n.jpg"
display_image_in_actual_size(IMAGE_PATH)
```

> ¹ 摘自StackOverflow用户Joe Kington于2016年1月13日的回答，访问于2020年10月23日。

![](img/65a89c7922a35e12a25eb7e7a4621cca_65_0.png)

图3-8. 玫瑰图像样本1

现在尝试另一张图片（如图3-9所示）：

```python
IMAGE_PATH = "/root/.keras/datasets/flower_photos/roses/5736328472_8f25e6f6e7.jpg"
display_image_in_actual_size(IMAGE_PATH)
```

![](img/65a89c7922a35e12a25eb7e7a4621cca_65_1.png)

图3-9. 玫瑰图像样本2

显然，这些图像的尺寸和宽高比是不同的。

## 将图像转换为固定规格

现在你准备好将这些图像转换为固定规格了。在这个特定的例子中，你将使用ResNet的输入图像规格，即224 × 224像素，具有三个颜色通道（RGB）。此外，尽可能使用数据流是一种最佳实践。因此，你的目标是将这些彩色图像转换为224 × 224像素的形状，并从中构建一个数据集，以便流式传输到训练范式中。

为了完成这个任务，你将使用`ImageDataGenerator`类和`flow_from_directory`方法。

`ImageDataGenerator`负责创建一个生成器对象，该对象根据`flow_from_directory`指定的目录生成流式数据。

通常，编码模式如下：

```python
my_datagen = tf.keras.preprocessing.image.ImageDataGenerator(
    **datagen_kwargs)
my_generator = my_datagen.flow_from_directory(
    data_dir, **dataflow_kwargs)
```

在这两种情况下，关键字参数选项（kwargs）都为你的代码提供了极大的灵活性。（关键字参数在Python中很常见。）这些参数使你能够向函数传递可选参数。事实证明，在`ImageDataGenerator`中，有两个参数与你的需求相关：`rescale`和`validation_split`。`rescale`参数用于将像素值归一化到有限范围内，而`validation_split`允许你细分数据的一部分，例如用于交叉验证。

在`flow_from_directory`中，有三个参数对本例很有用：`target_size`、`batch_size`和`interpolation`。`target_size`参数帮助你指定每张图像的所需尺寸，`batch_size`用于指定一批图像中的样本数量。至于插值，还记得你需要将每张图像插值或重采样到`target_size`指定的规定尺寸吗？支持的插值方法有`nearest`、`bilinear`和`bicubic`。对于本例，首先尝试`bilinear`。

你可以如下定义这些关键字参数。稍后你将把它们传递到函数调用中：

```python
pixels = 224
BATCH_SIZE = 32
IMAGE_SIZE = (pixels, pixels)

datagen_kwargs = dict(rescale=1./255, validation_split=.20)
dataflow_kwargs = dict(target_size=IMAGE_SIZE,
                      batch_size=BATCH_SIZE,
                      interpolation="bilinear")
```

创建一个生成器对象：

```python
valid_datagen = tf.keras.preprocessing.image.ImageDataGenerator(
    **datagen_kwargs)
```

现在你可以指定此生成器将流式传输数据的源目录。此生成器将只流式传输20%的数据，并将其指定为验证数据集：

```python
valid_generator = valid_datagen.flow_from_directory(
    data_dir, subset="validation", shuffle=False,
    **dataflow_kwargs)
```

你可以对训练数据使用相同的生成器对象：

```python
train_datagen = valid_datagen
train_generator = train_datagen.flow_from_directory(
    data_dir, subset="training", shuffle=True, **dataflow_kwargs)
```

检查生成器的输出：

```python
for image_batch, labels_batch in train_generator:
    print(image_batch.shape)
    print(labels_batch.shape)
    break
```

```
(32, 224, 224, 3)
(32, 5)
```

输出表示为NumPy数组。对于一批图像，样本大小为32，高度和宽度为224像素，三个通道代表RGB颜色空间。对于标签批次，同样有32个样本。每一行都经过独热编码，以表示它属于五个类别中的哪一个。

另一件重要的事情是检索标签的查找字典。在推理期间，模型将输出五个类别中每个类别的概率。解码哪个类别具有最高概率的唯一方法是使用预测查找字典：

```python
labels_idx = (train_generator.class_indices)
idx_labels = dict((v,k) for k,v in labels_idx.items())
print(idx_labels)
```

```
{0: 'daisy', 1: 'dandelion', 2: 'roses', 3: 'sunflowers',
4: 'tulips'}
```

我们的分类模型的典型输出将是一个类似于这样的NumPy数组：

```
(0.7, 0.1, 0.1, 0.05, 0.05)
```

概率值最高的位置是第一个元素。将此索引映射到`idx_labels`中的第一个键——在本例中是`daisy`。这就是你捕获预测结果的方式。保存`idx_labels`字典：

```python
import pickle
with open('prediction_lookup.pickle', 'wb') as handle:
    pickle.dump(idx_labels, handle,
        protocol=pickle.HIGHEST_PROTOCOL)
```

这是如何加载它回来：

```python
with open('prediction_lookup.pickle', 'rb') as handle:
    lookup = pickle.load(handle)
```

## 训练模型

最后，对于训练，你将使用一个基于预训练ResNet特征向量构建的模型。这种技术被称为*迁移学习*。TensorFlow Hub托管了许多免费的预训练模型。以下是如何在模型构建过程中访问它：

import tensorflow_hub as hub
NUM_CLASSES = 5
mdl = tf.keras.Sequential([
    tf.keras.layers.InputLayer(input_shape=IMAGE_SIZE + (3,)),
    hub.KerasLayer("https://tfhub.dev/google/imagenet/resnet_v1_101/feature_vector/4", trainable=False),
    tf.keras.layers.Dense(NUM_CLASSES, activation='softmax',
                          name = 'custom_class')
])
mdl.build([None, 224, 224, 3])

第一层是 InputLayer。请记住，预期的输入是 224 × 224 × 3 像素。你将使用元组加法技巧来为 IMAGE_SIZE 附加一个额外的维度：

```
IMAGE_SIZE + (3,)
```

现在你得到了 (224, 224, 3)，这是一个表示 NumPy 数组图像维度的元组。

下一层是通过 TensorFlow Hub URL 引用的预训练 ResNet 特征向量。让我们直接使用它，这样就不必重新训练它。

接下来是具有五个输出节点的 Dense 层。每个输出是图像属于该类别的概率。然后你将构建模型骨架，其中 None 作为第一个维度。这意味着第一个维度（代表批次的样本大小）在运行时才会确定。这就是处理批次输入的方法。

检查模型摘要以确保它符合你的预期：

```
mdl.summary()
```

输出如图 3-10 所示。

Model: "sequential_1"

| Layer (type) | Output Shape | Param # |
| :--- | :--- | :--- |
| keras_layer_2 (KerasLayer) | (None, 2048) | 42605504 |
| custom_class (Dense) | (None, 5) | 10245 |

Total params: 42,615,749
Trainable params: 10,245
Non-trainable params: 42,605,504

图 3-10. 图像分类模型摘要

使用优化器和相应的损失函数编译模型：

```
mdl.compile(
    optimizer=tf.keras.optimizers.SGD(lr=0.005, momentum=0.9),
    loss=tf.keras.losses.CategoricalCrossentropy(
        from_logits=True,
        label_smoothing=0.1),
    metrics=['accuracy'])
```

然后训练它：

```
steps_per_epoch = train_generator.samples // \
    train_generator.batch_size
validation_steps = valid_generator.samples // \
    valid_generator.batch_size
mdl.fit(
    train_generator,
    epochs=5, steps_per_epoch=steps_per_epoch,
    validation_data=valid_generator,
    validation_steps=validation_steps)
```

你可能会看到类似于图 3-11 的输出。

![](img/65a89c7922a35e12a25eb7e7a4621cca_70_0.png)

## 总结

在本节中，你学习了如何处理图像文件。具体来说，有必要在设计模型之前确保你已设定一个预定的图像尺寸要求。一旦该标准被接受，下一步就是将图像重新采样到该尺寸，并将像素值归一化到一个较小的动态范围内。这些操作几乎是通用的。此外，将图像流式传输到训练工作流中是最高效的方法，也是最佳实践，尤其是在你的工作样本大小接近 Python 运行时内存的情况下。

## 为处理准备文本数据

对于文本数据，每个单词或字符都需要表示为一个数字整数。这个过程被称为 *分词*。此外，如果目标是分类，那么目标需要被编码为 *类别*。如果目标更复杂，例如翻译，那么训练数据中的目标语言（例如英法翻译中的法语）也需要自己的分词过程。这是因为目标本质上是一长串文本，就像输入文本一样。同样，你也需要考虑是在单词级别还是字符级别对目标进行分词。

文本数据可以以许多不同的格式呈现。从内容组织的角度来看，它可能以表格的形式存储和组织，其中一列包含正文或文本字符串，另一列包含标签，例如二元情感指示器。它可能是一个自由格式的文件，包含不同长度的行，每行末尾有一个回车符。它可能是一份手稿，其中文本块由段落或章节定义。

在建立自然语言处理（NLP）机器学习问题时，有许多方法可以确定使用的技术和逻辑；本节将介绍一些最常用的技术。

本例将使用威廉·莎士比亚悲剧《科利奥兰纳斯》中的文本，这是一个托管在 Google 上的简单公共领域示例。你将构建一个 *文本生成模型*，它将学习如何以莎士比亚的风格写作。

## 文本分词

文本由字符字符串表示。这些字符需要转换为整数以用于建模任务。本例是来自《科利奥兰纳斯》的原始文本字符串。

让我们导入必要的库并下载文本文件：

```
import tensorflow as tf
import numpy as np
import os
import time

FILE_URL = 'https://storage.googleapis.com/download.tensorflow.org/data/shakespeare.txt'
FILE_NAME = 'shakespeare.txt'
path_to_file = tf.keras.utils.get_file('shakespeare.txt', FILE_URL)
```

打开它并输出几行示例文本：

```
text = open(path_to_file, 'rb').read().decode(encoding='utf-8')
print ('Length of text: {} characters'.format(len(text)))
```

通过打印前 400 个字符来检查此文本：

```
print(text[:400])
```

输出如图 3-12 所示。

要对此文件中的每个字符进行分词，一个简单的集合操作就足够了。此操作将创建文本字符串中找到的唯一字符集合：

```
vocabulary = sorted(set(text))
print ('There are {} unique characters'.format(len(vocabulary)))
```

有 65 个唯一字符

词汇表列表的一部分如图 3-13 所示。

```
First Citizen:
Before we proceed any further, hear me speak.

All:
Speak, speak.

First Citizen:
You are all resolved rather to die than to famish?

All:
Resolved. resolved.

First Citizen:
First, you know Caius Marcius is chief enemy to the people.

All:
We know't, we know't.

First Citizen:
Let us kill him, and we'll have corn at our own price.
Is't a verdict?

All:
No more talking on't; let it
```

图 3-12. 威廉·莎士比亚《科利奥兰纳斯》示例

```
vocabulary

['\n',
 ' ',
 '!',
 '$',
 '&',
 '"',
 ',',
 '-',
 '.',
 '3',
 ':',
 ';',
 '?',
 'A',
 'B',
```

图 3-13. 《科利奥兰纳斯》词汇表的一部分

这些标记包括标点符号以及大小写字母。并不总是需要同时包含大小写字母；如果你不想，可以在执行集合操作之前将每个字符转换为小写。由于你对标记列表进行了排序，你可以看到特殊字符也被分词了。在某些情况下，这是不必要的；这些标记可以手动删除。以下代码将所有字符转换为小写，然后执行集合操作：

```
vocabulary = sorted(set(text.lower()))
print ('There are {} unique characters'.format(len(vocabulary)))
```

有 39 个唯一字符

你可能想知道在单词级别而不是字符级别对文本进行分词是否合理。毕竟，单词是理解文本字符串语义的基本单位。尽管这种推理是合理的，并且有一定的逻辑，但实际上它增加了更多的工作和问题，而并没有真正为训练过程增加价值或提高模型的准确性。为了说明原因，让我们尝试按单词对文本字符串进行分词。首先要认识到的是，单词是用空格分隔的。因此，你需要在空格处分割文本字符串：

```
vocabulary_word = sorted(set(text.lower().split(' ')))
print ('There are {} unique words'.format(len(vocabulary_word)))
```

有 41623 个唯一单词

检查列表 `vocabulary_word`，如 **图 3-14** 所示。

由于每个单词标记中嵌入了特殊字符和回车符，此列表几乎无法使用。需要使用正则表达式或更复杂的逻辑进行大量清理工作。在某些情况下，标点符号附着在单词上。此外，单词标记列表比字符级标记列表大得多。这使得模型学习文本中的模式变得更加复杂。由于这些原因以及缺乏已证实的好处，在单词级别对文本进行分词并不是一种常见的做法。如果你希望使用单词级分词，那么通常会执行词嵌入操作以减少话语表示的变异性和维度。

## 创建词典与反向词典

一旦你获得了包含所选字符的标记列表，就需要将每个标记映射到一个整数。这被称为*词典*。同样，你还需要创建一个*反向词典*，将整数映射回标记。

使用 `enumerate` 函数可以轻松生成整数。该函数以列表作为输入，并返回列表中每个唯一元素对应的整数。在此例中，列表包含标记：

```
for i, u in enumerate(vocabulary):
    print(i, u)
```

你可以在图 3-15 中看到此结果的示例。

接下来，你需要将其转换为词典。词典实际上是一个键值对集合，用作查找表：当你给它一个键时，它会返回对应的值。构建词典的表示法如下，其中键是标记，值是整数：

```
char_to_index = {u:i for i, u in enumerate(vocabulary)}
```

输出将如图 3-16 所示。

此词典用于将文本转换为整数。在推理时，模型输出也是整数格式。因此，如果你希望输出为文本，则需要一个反向词典将整数映射回字符。为此，只需反转 `i` 和 `u` 的顺序：

```
index_to_char = {i:u for i, u in enumerate(vocabulary)}
```

分词是大多数自然语言处理问题中最基本且必要的步骤。文本生成模型不会直接输出纯文本；它生成的是一系列整数。为了将这一系列索引映射到字母（标记），你需要一个查找表。`index_to_char` 正是为此目的而构建的。使用 `index_to_char`，你可以通过键（即模型输出的索引）查找每个字符（标记）。如果没有 `index_to_char`，你将无法将模型输出映射回可读的纯文本格式。

## 总结

在本章中，你学习了如何处理一些最常见的数据结构：表格、图像和文本。表格数据集（结构化的、CSV 风格的数据）非常常见，通常由数据库查询返回，并频繁用作训练数据。你学习了如何处理此类结构中不同数据类型的列，以及如何通过交叉感兴趣的列来建模特征交互。

对于图像数据，你学习了在使用整个图像集合训练模型之前，需要标准化图像尺寸和像素值，并且需要跟踪图像标签。

文本数据是目前格式和用途最多样的数据类型。然而，无论数据是用于文本分类、翻译还是问答模型，分词和词典构建过程都非常常见。本章描述的方法和途径绝非详尽无遗；相反，它们代表了处理这些数据类型时的“基本要求”。

# 第四章
## 可复用的模型元素

开发一个机器学习模型可能是一项艰巨的任务。除了任务的数据工程方面，你还需要了解如何构建模型。在机器学习的早期，基于树的模型（如随机森林）在将直接分类或回归任务应用于表格数据集时占据主导地位，模型架构由与模型初始化相关的参数决定。这些参数被称为超参数，包括森林中决策树的数量以及每个树在分裂节点时考虑的特征数量。然而，将某些类型的数据（如图像或文本）转换为表格形式并不直接：图像可能具有不同的尺寸，文本长度也各不相同。这就是为什么深度学习已成为图像和文本分类的事实标准模型架构。

随着深度学习架构的普及，围绕它形成了一个社区。创作者们为学术和 Kaggle 挑战构建并测试了不同的模型结构。许多人将他们的模型开源，以便用于迁移学习——任何人都可以将其用于自己的目的。

例如，ResNet 是一个在 ImageNet 数据集上训练的图像分类模型，该数据集大小约为 150GB，包含超过一百万张图像。此数据中的标签包括植物、地质构造、自然物体、运动、人物和动物。那么，如何重用 ResNet 模型来分类你自己的图像集，即使类别或标签不同呢？

像 ResNet 这样的开源模型具有非常复杂的结构。虽然源代码可以在 GitHub 等网站上供任何人访问，但下载源代码并不是重现或重用这些模型的最用户友好方式。几乎总是有其他依赖项需要克服才能编译或运行源代码。那么，我们如何使这些模型对非专家可用且易用呢？

TensorFlow Hub (TFH) 旨在解决这个问题。它通过将各种机器学习模型作为库或 Web API 调用免费提供，从而实现迁移学习。任何人都只需编写一行代码即可加载模型。所有模型都可以通过简单的 Web 调用调用，然后整个模型将被下载到你的源代码运行时中。你不需要自己构建模型。

这无疑节省了开发和训练时间，并提高了可访问性。它还允许用户更快地尝试不同的模型并构建自己的应用程序。迁移学习的另一个好处是，由于你不是从头开始重新训练整个模型，因此你可能不需要高性能的 GPU 或 TPU 就能开始。

在本章中，我们将看看利用 TensorFlow Hub 有多么容易。那么，让我们从 TFH 的组织方式开始。然后你将下载一个 TFH 预训练图像分类模型，并了解如何将其用于你自己的图像。

## 基本的 TensorFlow Hub 工作流程

TensorFlow Hub（图 4-1）是由 Google 策划的预训练模型仓库。用户可以将任何模型下载到自己的运行时中，并使用自己的数据进行微调和训练。

要使用 TFH，你必须在你的 Python 单元格或终端中通过熟悉的 Python 风格的 `pip install` 命令安装它：

```
pip install --upgrade tensorflow_hub
```

然后你可以通过导入它开始在源代码中使用它：

```
import tensorflow_hub as hub
```

首先，调用模型：

```
model = hub.KerasLayer("https://tfhub.dev/google/nnlm-en-dim128/2")
```

这是一个预训练的文本嵌入模型。*文本嵌入*是将一串文本映射到多维数值表示向量的过程。你可以给这个模型四个文本字符串：

```
embeddings = model(["The rain in Spain.", "falls",
                    "mainly", "In the plain!"])
```

在查看结果之前，先检查模型输出的形状：

```
print(embeddings.shape)
```

它应该是：

```
(4, 128)
```

有四个输出，每个输出长度为 128 个单位。图 4-2 显示了其中一个输出：

```
print(embeddings[0])
```

```
tf.Tensor(
[ 1.59735829e-01 -1.29867658e-01 -1.35819957e-01 -9.24935871e-02
  2.10374016e-02 -7.29679167e-02 -1.11245513e-01 -9.39017634e-02

  5.46474214e-02  8.22738558e-03 -6.20092526e-02  7.22368544e-03
  9.19944239e-02  3.05843651e-02  1.27910644e-01  3.83961063e-02], shape=(128,), dtype=float32)
```

正如这个简单示例所示，你并没有训练这个模型。你只是加载了它，并使用它来用你自己的数据获取结果。这个预训练模型只是将每个文本字符串转换为 128 维的向量表示。

在 TensorFlow Hub 主页上，单击“Models”选项卡。如你所见，TensorFlow Hub 将其预训练模型分为四个问题领域：图像、文本、视频和音频。

图 4-3 显示了迁移学习模型的一般模式。

从图 4-3 中，你可以看到预训练模型（来自 TensorFlow Hub）夹在输入层和输出层之间，并且在输出层之前可以有一些可选层。

## 图像分类与迁移学习

要使用任何模型，您需要考虑几个重要因素，例如输入和输出：

### 输入层

输入数据必须正确格式化（或“塑形”），因此请特别注意每个模型的输入要求（可在描述各个模型的网页的“用法”部分找到）。以ResNet特征向量为例：用法部分说明了输入图像所需的尺寸和颜色值，并指出输出是一批特征向量。如果您的数据不符合要求，您将需要应用在“第47页‘为处理准备图像数据’”中学到的一些数据转换技术。

### 输出层

另一个重要且必要的元素是输出层。如果您希望用自己的数据重新训练模型，这是必须的。在前面展示的简单嵌入示例中，我们没有重新训练模型；我们只是向其输入了一些文本字符串以查看模型输出。输出层的作用是将模型输出映射到最可能的标签（如果问题是分类问题）。如果是回归问题，则用于将模型输出映射到一个数值。一个典型的输出层被称为“密集层”，具有一个节点（用于回归或二元分类）或多个节点（例如用于多类分类）。

### 可选层

您可以选择在输出层之前添加一个或多个层以提高模型性能。这些层可能帮助您提取更多特征以提高模型准确性，例如卷积层（Conv1D, Conv2D）。它们还可以帮助防止或减少模型过拟合。例如，dropout通过随机将输出设置为零来减少过拟合。如果一个节点输出一个数组，如[0.5, 0.1, 2.1, 0.9]，并且您设置dropout比率为0.25，那么在训练过程中，由于随机性，数组中的四个值之一将被设置为零；例如，[0.5, 0, 2.1, 0.9]。再次强调，这被认为是可选的。您的训练不需要它，但它可能有助于提高模型的准确性。

## 通过迁移学习进行图像分类

我们将通过一个使用迁移学习的图像分类示例进行讲解。在此示例中，您的图像数据由五类花卉组成。您将使用ResNet特征向量作为您的预训练模型。我们将处理以下常见任务：

- 模型要求
- 数据转换和输入处理
- 使用TFH实现模型
- 输出定义
- 将输出映射为纯文本格式

### 模型要求

让我们看看ResNet v1_101特征向量模型。此网页包含概述、下载URL、说明，以及最重要的，您需要使用该模型的代码。

在“用法”部分，您可以看到要加载模型，您只需将URL传递给hub.KerasLayer。“用法”部分还包括模型要求。默认情况下，它期望输入图像（写为形状为[高度, 宽度, 深度]的数组）为[224, 224, 3]。像素值预期在[0, 1]范围内。作为输出，它提供具有节点数的密集层，该节点数反映了训练图像中的类别数。

### 数据转换和输入处理

您的任务是将图像转换为所需的形状，并将像素比例标准化到所需的范围内。正如我们所看到的，图像通常具有不同的大小和像素值。典型的彩色JPEG图像每个RGB通道的像素值可能在0到225之间。因此，我们需要操作来将图像大小标准化为[224, 224, 3]，并将像素值标准化到[0, 1]范围。如果我们使用TensorFlow中的ImageDataGenerator，这些操作作为输入标志提供。以下是加载图像并创建生成器的方法：

1. 首先加载库：

```python
import tensorflow as tf
import tensorflow_hub as hub
import numpy as np
import matplotlib.pyplot as plt
```

2. 加载您需要的数据。在此示例中，让我们使用TensorFlow提供的花卉图像：

```python
data_dir = tf.keras.utils.get_file(
    'flower_photos',
    'https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz',
    untar=True)
```

3. 打开data_dir并查找图像。您可以在文件路径中看到文件结构：

```bash
!ls -lrt /root/.keras/datasets/flower_photos
```

将显示以下内容：

```
total 620
-rw-r----- 1 270850 5000 418049 Feb  9  2016 LICENSE.txt
drwxr-x--- 2 270850 5000  45056 Feb 10  2016 tulips
drwxr-x--- 2 270850 5000  40960 Feb 10  2016 sunflowers
drwxr-x--- 2 270850 5000  36864 Feb 10  2016 roses
drwxr-x--- 2 270850 5000  53248 Feb 10  2016 dandelion
drwxr-x--- 2 270850 5000  36864 Feb 10  2016 daisy
```

有五类花卉。每个类别对应一个目录。

4. 定义一些全局变量来存储像素值和*批量大小*（一批训练图像中的样本数）。您现在还不需要图像的第三个维度，只需要高度和宽度：

```python
pixels = 224
BATCH_SIZE = 32
IMAGE_SIZE = (pixels, pixels)
NUM_CLASSES = 5
```

5. 指定图像归一化和用于交叉验证的数据比例。最好留出一部分训练数据用于交叉验证，这是一种通过每个训练周期评估模型训练过程的方法。在每个训练周期结束时，模型包含一组训练好的权重和偏置。此时，用于交叉验证的数据（模型从未见过）可用于测试模型准确性：

```python
datagen_kwargs = dict(rescale=1./255, validation_split=.20)
dataflow_kwargs = dict(target_size=IMAGE_SIZE,
                      batch_size=BATCH_SIZE,
                      interpolation="bilinear")

valid_datagen = tf.keras.preprocessing.image.ImageDataGenerator(**datagen_kwargs)
valid_generator = valid_datagen.flow_from_directory(
    data_dir, subset="validation", shuffle=False,
    **dataflow_kwargs)
```

ImageDataGenerator定义和生成器实例都以字典格式接受我们的参数。缩放因子和验证比例传递给生成器定义，而标准化的图像大小和批量大小传递给生成器实例。

interpolation参数表示生成器需要将图像数据重新采样到target_size，即224 × 224像素。

现在，对训练数据生成器执行相同操作：

```python
train_datagen = valid_datagen
train_generator = train_datagen.flow_from_directory(
    data_dir, subset="training", shuffle=True,
    **dataflow_kwargs)
```

6. 识别类别索引到类别名称的映射。由于花卉类别编码在索引中，您需要一个映射来恢复花卉类别名称：

```python
labels_idx = (train_generator.class_indices)
idx_labels = dict((v,k) for k,v in labels_idx.items())
```

您可以显示idx_labels以查看这些类别的映射方式：

```python
idx_labels

{0: 'daisy', 1: 'dandelion', 2: 'roses', 3: 'sunflowers',
4: 'tulips'}
```

您现在已经标准化和规范化了图像数据。图像生成器已为训练和验证数据定义和实例化。您还有标签查找表来解码模型预测，并且您已准备好使用TFH实现模型。

### 使用TensorFlow Hub实现模型

正如您在图4-3中看到的，预训练模型夹在输入层和输出层之间。您可以相应地定义此模型结构：

```python
model = tf.keras.Sequential([
    tf.keras.layers.InputLayer(input_shape=IMAGE_SIZE + (3,)),
    hub.KerasLayer('https://tfhub.dev/google/imagenet/resnet_v1_101/feature_vector/4', trainable=False),
    tf.keras.layers.Dense(NUM_CLASSES, activation='softmax',
                          name = 'flower_class')
])

model.build([None, 224, 224, 3])
```

请注意以下几点：

- 有一个输入层，将图像的输入形状定义为[224, 224, 3]。
- 当调用InputLayer时，trainable应设置为False。这表明您希望重用预训练模型中的当前值。
- 有一个名为Dense的输出层，提供模型输出（这在摘要页面的“用法”部分有描述）。

模型构建完成后，就可以开始训练了。首先，指定损失函数并选择优化器：

```python
model.compile(
    optimizer=tf.keras.optimizers.SGD(lr=0.005, momentum=0.9),
    loss=tf.keras.losses.CategoricalCrossentropy(
        from_logits=True,
        label_smoothing=0.1),
    metrics=['accuracy'])
```

然后指定训练数据和交叉验证数据的批次数：

```python
steps_per_epoch = train_generator.samples // \
    train_generator.batch_size
validation_steps = valid_generator.samples // \
    valid_generator.batch_size
```

接着启动训练过程：

```python
model.fit(
    train_generator,
    epochs=5, steps_per_epoch=steps_per_epoch,
    validation_data=valid_generator,
    validation_steps=validation_steps)
```

当训练过程运行完所有指定的轮次后，模型就训练完成了。

### 定义输出

根据使用指南，输出层 Dense 由若干个节点组成，这反映了预期图像中有多少个类别。这意味着每个节点输出该类别的概率。你的任务是找出这些概率中最高的一个，并使用 `idx_labels` 将该节点映射到对应的花卉类别。回想一下，`idx_labels` 字典如下所示：

```python
{0: 'daisy', 1: 'dandelion', 2: 'roses', 3: 'sunflowers',
4: 'tulips'}
```

Dense 层的输出包含五个节点，顺序完全相同。你需要编写几行代码，将概率最高的位置映射到对应的花卉类别。

### 将输出映射为纯文本格式

让我们使用验证图像来进一步了解如何将模型预测输出映射到每张图像的实际类别。你将使用 `predict` 函数为这些验证图像评分。获取第一批数据的 NumPy 数组：

```python
sample_test_images, ground_truth_labels = next(valid_generator)
prediction = model.predict(sample_test_images)
```

交叉验证数据中有 731 张图像和 5 个对应的类别。因此，输出形状为 [731, 5]：

```python
array([[9.9994004e-01, 9.4704428e-06, 3.8405190e-10, 5.0486942e-05,
        1.0701914e-08],
       [5.9500107e-06, 3.1842374e-06, 3.5622744e-08, 9.9999082e-01,
        3.0683900e-08],
       [9.9994218e-01, 5.9974178e-07, 5.8693445e-10, 5.7049790e-05,
        9.6709634e-08],
       ...,
       [3.1268091e-06, 9.9986601e-01, 1.5343730e-06, 1.2935932e-04,
        2.7383029e-09],
       [4.8439368e-05, 1.9247003e-05, 1.8034354e-01, 1.6394027e-02,
        8.0319476e-01],
       [4.9799957e-07, 9.9232978e-01, 3.5823192e-08, 7.6697678e-03,
        1.7666844e-09]], dtype=float32)
```

每一行代表图像类别的概率分布。对于第一张图像，最高概率 1.0701914e-08（在前面的代码中突出显示）位于最后一个位置，对应于该行的索引 4（记住，索引编号从 0 开始）。

现在你需要使用以下代码找出每一行中最高概率出现的位置：

```python
predicted_idx = tf.math.argmax(prediction, axis = -1)
```

如果你用 `print` 命令显示结果，你会看到：

```python
print (predicted_idx)

<tf.Tensor: shape=(731,), dtype=int64, numpy=
array([0, 3, 0, 1, 0, 4, 4, 1, 2, 3, 4, 1, 4, 0, 4, 3, 1, 4, 4, 0,
       3, 2, 1, 4, 1])>
```

现在，对这个数组中的每个元素应用 `idx_labels` 查找。对每个元素使用一个函数：

```python
def find_label(idx):
    return idx_labels[idx]
```

要将函数应用于 NumPy 数组的每个元素，你需要将该函数向量化：

```python
find_label_batch = np.vectorize(find_label)
```

然后将这个向量化函数应用于数组中的每个元素：

```python
result = find_label_batch(predicted_idx)
```

最后，将结果与图像文件夹和文件名并排输出，以便你可以将其保存用于报告或进一步分析。你可以使用 Python pandas DataFrame 操作来完成：

```python
import pandas as pd
predicted_label = result_class.tolist()
file_name = valid_generator.filenames

results=pd.DataFrame({"File":file_name,
                      "Prediction":predicted_label})
```

让我们看看结果数据框，它有 731 行 × 2 列。

| | File | Prediction |
|---|---|---|
| 0 | daisy/100080576_f52e8ee070_n.jpg | daisy |
| 1 | daisy/10140303196_b88d3d6cec.jpg | sunflowers |
| 2 | daisy/10172379554_b296050f82_n.jpg | daisy |
| 3 | daisy/10172567486_2748826a8b.jpg | dandelion |
| 4 | daisy/10172636503_21bededa75_n.jpg | daisy |
| ... | ... | ... |
| 726 | tulips/14068200854_5c13668df9_m.jpg | sunflowers |
| 727 | tulips/14068295074_cd8b85bffa.jpg | roses |
| 728 | tulips/14068348874_7b36c99f6a.jpg | dandelion |
| 729 | tulips/14068378204_7b26baa30d_n.jpg | tulips |
| 730 | tulips/14071516088_b526946e17_n.jpg | dandelion |

### 评估：创建混淆矩阵

*混淆矩阵*通过比较模型输出与真实标签来评估分类结果，是初步了解模型性能的最简单方法。让我们看看如何创建混淆矩阵。

你将使用 pandas Series 作为构建混淆矩阵的数据结构：

```python
y_actual = pd.Series(valid_generator.classes)
y_predicted = pd.Series(predicted_idx)
```

然后你将再次使用 pandas 来生成矩阵：

```python
pd.crosstab(y_actual, y_predicted, rownames = ['Actual'],
colnames=['Predicted'], margins=True)
```

图 4-4 显示了混淆矩阵。每一行代表真实花卉标签按预测结果的分布。例如，看第一行，你会注意到总共有 126 个样本实际属于类别 0，即雏菊。模型正确预测了其中 118 张图像为类别 0；有 4 张被错误分类为类别 1，即蒲公英；有 1 张被错误分类为类别 2，即玫瑰；有 3 张被错误分类为类别 3，即向日葵；没有被错误分类为类别 4，即郁金香。

| Predicted | 0 | 1 | 2 | 3 | 4 | All |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Actual** | | | | | | |
| **0** | 118 | 4 | 1 | 3 | 0 | 126 |
| **1** | 7 | 156 | 4 | 8 | 4 | 179 |
| **2** | 1 | 0 | 110 | 2 | 15 | 128 |
| **3** | 2 | 6 | 6 | 122 | 3 | 139 |
| **4** | 3 | 1 | 9 | 9 | 137 | 159 |
| **All** | 131 | 167 | 130 | 144 | 159 | 731 |

图 4-4. 花卉图像分类的混淆矩阵

接下来，使用 sklearn 库为每类图像提供统计报告：

```python
from sklearn.metrics import classification_report
report = classification_report(truth, predicted_results)
print(report)
```

| | precision | recall | f1-score | support |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 0.90 | 0.94 | 0.92 | 126 |
| 1 | 0.93 | 0.87 | 0.90 | 179 |
| 2 | 0.85 | 0.86 | 0.85 | 128 |
| 3 | 0.85 | 0.88 | 0.86 | 139 |
| 4 | 0.86 | 0.86 | 0.86 | 159 |
| accuracy | | | 0.88 | 731 |
| macro avg | 0.88 | 0.88 | 0.88 | 731 |
| weighted avg | 0.88 | 0.88 | 0.88 | 731 |

这个结果表明，模型在分类雏菊（类别 0）时性能最佳，f1 分数为 0.92。其在分类玫瑰（类别 2）时性能最差，f1 分数为 0.85。“support”列指示每个类别的样本量。

## 总结

你刚刚完成了一个使用 TensorFlow Hub 预训练模型的示例项目。你添加了必要的输入层，执行了数据归一化和标准化，训练了模型，并对一批图像进行了评分。

这次经验表明了满足模型输入和输出要求的重要性。同样重要的是，要密切关注预训练模型的输出格式。（这些信息在 TensorFlow Hub 网站的模型文档页面中都有提供。）最后，你还需要创建一个函数，将模型输出映射为纯文本，使其具有意义和可解释性。

## 使用 tf.keras.applications 模块获取预训练模型

另一个可以找到预训练模型供自己使用的地方是 `tf.keras.applications` 模块（参见可用模型列表）。当 Keras API 在 TensorFlow 中可用时，该模块就成为了 TensorFlow 生态系统的一部分。

每个模型都附带预训练权重，使用它们就像使用 TensorFlow Hub 一样简单。Keras 提供了微调模型所需的灵活性。通过使模型中的每一层都可访问，`tf.keras.applications` 让你可以指定哪些层需要重新训练，哪些层保持不变。

## 使用 tf.keras.applications 实现模型

与 TensorFlow Hub 类似，你只需一行代码即可从 Keras 模块加载预训练模型：

```python
base_model = tf.keras.applications.ResNet101V2(
    input_shape=(224, 224, 3),
    include_top=False,
    weights='imagenet')
```

请注意 `include_top` 输入参数。记住，你需要为自己的数据添加一个输出层。通过将 `include_top` 设置为 `False`，你可以添加自己的全连接层用于分类输出。同时，你将从 `imagenet` 初始化模型权重。

然后，将 `base_model` 放入一个序列架构中，就像你在 TensorFlow Hub 示例中所做的那样：

```python
model2 = tf.keras.Sequential([
    base_model,
    tf.keras.layers.GlobalAveragePooling2D(),
    tf.keras.layers.Dense(NUM_CLASSES,
                         activation='softmax',
                         name='flower_class')
])
```

添加 `GlobalAveragePooling2D`，它将输出数组平均为一个数值，以便在将其送入最终的全连接层进行预测之前进行聚合。

现在，像往常一样编译模型并启动训练过程：

```python
model2.compile(
    optimizer=tf.keras.optimizers.SGD(lr=0.005, momentum=0.9),
    loss=tf.keras.losses.CategoricalCrossentropy(
        from_logits=True, label_smoothing=0.1),
    metrics=['accuracy']
)

model2.fit(
    train_generator,
    epochs=5, steps_per_epoch=steps_per_epoch,
    validation_data=valid_generator,
    validation_steps=validation_steps)
```

要对图像数据进行评分，请遵循与第76页“将输出映射为纯文本格式”中相同的步骤。

## 微调来自 tf.keras.applications 的模型

如果你希望通过释放基础模型的一些层来进行训练，从而尝试你的训练流程，你可以轻松做到。首先，你需要确切了解基础模型中有多少层，并将基础模型指定为可训练：

```python
print("Number of layers in the base model: ",
      len(base_model.layers))
base_model.trainable = True
```

基础模型中的层数：377

如上所示，在这个版本的 ResNet 模型中，有 377 层。通常，我们从靠近模型末尾的层开始重新训练过程。在这种情况下，将第 370 层指定为微调的起始层，同时保持第 300 层之前的权重不变：

```python
fine_tune_at = 370

for layer in base_model.layers[:fine_tune_at]:
    layer.trainable = False
```

然后使用 Sequential 类组合模型：

```python
model3 = tf.keras.Sequential([
    base_model,
    tf.keras.layers.GlobalAveragePooling2D(),
    tf.keras.layers.Dense(NUM_CLASSES,
                         activation='softmax',
                         name='flower_class')
])
```

> **提示**
>
> 你可以尝试使用 `tf.keras.layers.Flatten()` 代替 `tf.keras.layers.GlobalAveragePooling2D()`，看看哪个能给你带来更好的模型。

编译模型，像使用 TensorFlow Hub 时一样指定优化器和损失函数：

```python
model3.compile(
    optimizer=tf.keras.optimizers.SGD(lr=0.005, momentum=0.9),
    loss=tf.keras.losses.CategoricalCrossentropy(
        from_logits=True,
        label_smoothing=0.1),
    metrics=['accuracy']
)
```

启动训练过程：

```python
fine_tune_epochs = 5
steps_per_epoch = train_generator.samples // train_generator.batch_size
validation_steps = valid_generator.samples // valid_generator.batch_size
model3.fit(
    train_generator,
    epochs=fine_tune_epochs,
    steps_per_epoch=steps_per_epoch,
    validation_data=valid_generator,
    validation_steps=validation_steps)
```

这次训练可能需要更长的时间，因为你已经从基础模型中释放了更多的层用于重新训练。训练完成后，对测试数据进行评分，并按照第76页“将输出映射为纯文本格式”和第78页“评估：创建混淆矩阵”中描述的方法比较结果。

## 总结

在本章中，你学习了如何使用预训练的深度学习模型进行迁移学习。有两种便捷的方式可以访问预训练模型：TensorFlow Hub 和 `tf.keras.applications` 模块。两者都易于使用，并具有优雅的 API 和风格，可快速开发模型。但是，用户有责任正确地塑造其输入数据，并提供一个最终的全连接层来处理模型输出。

有大量可自由访问的预训练模型，拥有丰富的库存，你可以使用它们来处理自己的数据。利用迁移学习，你可以减少构建、训练和调试模型的时间。

# 第5章
## 用于流式摄取的数据管道

数据摄取是工作流程中的重要部分。在原始数据成为模型期望的正确输入格式之前，需要执行几个步骤。这些步骤被称为*数据管道*。数据管道中的步骤很重要，因为它们也将应用于生产数据，即模型部署时消耗的数据。无论你是在构建和调试模型的过程中，还是在为部署做准备，你都需要为模型的使用格式化原始数据。

在模型构建过程中使用与部署规划中相同的步骤系列非常重要，这样测试数据的处理方式就与训练数据相同。

在第3章中，你学习了 Python 生成器的工作原理，在第4章中，你学习了如何使用 `flow_from_directory` 方法进行迁移学习。在本章中，你将看到更多 TensorFlow 提供的工具，用于处理其他数据类型，如文本和数字数组。你还将学习如何处理另一种类型的图像文件结构。在处理用于模型训练的文本或图像时，文件组织变得尤为重要，因为通常使用目录名称作为标签。本章将推荐一种在构建和训练文本或图像分类模型时的目录组织实践。

## 使用 text_dataset_from_directory 函数流式处理文本文件

只要正确组织目录结构，你几乎可以在管道中流式处理任何文件。在本节中，我们将看一个使用文本文件的示例，这适用于文本分类和情感分析等用例。这里我们关注 `text_dataset_from_directory` 函数，它的工作方式类似于我们用于流式处理图像的 `flow_from_directory` 方法。

为了将此函数用于文本分类问题，你必须遵循本节描述的目录组织。在当前工作目录中，你必须有与文本标签或类名匹配的子目录。例如，如果你正在进行文本分类模型训练，你必须将训练文本组织为正面和负面。这是训练数据标记的过程；必须这样做才能为模型设置数据，使其学习正面或负面评论的样子。如果文本是分为正面或负面的电影评论语料库，那么子目录名称可能是 `pos` 和 `neg`。在每个子目录中，你拥有该类的所有文本文件。因此，你的目录结构将类似于：

```
当前工作目录
    pos
        p1.txt
        p2.txt
    neg
        n1.txt
        n2.txt
```

作为示例，让我们尝试使用来自互联网电影数据库（IMDB）的电影评论语料库，为文本数据构建一个数据摄取管道。

### 下载文本数据并设置目录

你将在本节中使用的文本数据是[大型电影评论数据集](https://ai.stanford.edu/~amaas/data/sentiment/)。你可以直接下载，也可以使用 `get_file` 函数来完成。让我们首先导入必要的库，然后下载文件：

```python
import io
import os
import re
import shutil
import string
import tensorflow as tf
```

```python
url = "https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz"

ds = tf.keras.utils.get_file("aclImdb_v1.tar.gz", url,
                             untar=True, cache_dir='.',
                             cache_subdir='')
```

方便的是，通过传递 `untar=True`，`get_file` 函数也会解压缩文件。这将在当前目录中创建一个名为 `aclImdb` 的目录。让我们将这个文件路径编码为一个变量以供将来参考：

```python
ds_dir = os.path.join(os.path.dirname(ds), 'aclImdb')
```

列出此目录以查看其内容：

```python
train_dir = os.path.join(ds_dir, 'train')
os.listdir(train_dir)
```

```
['neg',
 'unsup',
 'urls_neg.txt',
 'urls_unsup.txt',
 'pos',
 'urls_pos.txt',
 'unsupBow.feat',
 'labeledBow.feat']
```

有一个目录（`unsup`）未被使用，因此你需要将其删除：

```python
unused_dir = os.path.join(train_dir, 'unsup')
shutil.rmtree(unused_dir)
```

现在来看看训练目录中的内容：

```
!ls -lrt ./aclImdb/train
-rw-r--r-- 1 7297 1000 2450000 Apr 12 2011 urls_unsup.txt
drwxr-xr-x 2 7297 1000 364544 Apr 12 2011 pos
drwxr-xr-x 2 7297 1000 356352 Apr 12 2011 neg
-rw-r--r-- 1 7297 1000 612500 Apr 12 2011 urls_pos.txt
-rw-r--r-- 1 7297 1000 612500 Apr 12 2011 urls_neg.txt
-rw-r--r-- 1 7297 1000 21021197 Apr 12 2011 labeledBow.feat
-rw-r--r-- 1 7297 1000 41348699 Apr 12 2011 unsupBow.feat
```

这两个目录是 *pos* 和 *neg*。在文本分类任务中，这些名称将被编码为分类变量。

清理子目录并确保所有目录都包含用于分类训练的文本非常重要。如果我们没有移除那个未使用的目录，它的名称就会成为一个分类变量，这完全不是我们的意图。那里的其他文件没有问题，不会影响此处的结果。再次记住，目录名称被用作标签，因此请确保你*只*保留那些打算让模型学习并映射到标签的目录。

### 创建数据管道

现在你的文件已正确组织，可以创建数据管道了。让我们设置几个变量：

```
batch_size = 1024
seed = 123
```

批处理大小告诉生成器在一次训练迭代中使用多少个样本。分配一个种子也是个好主意，这样每次执行生成器时，它都会以相同的顺序流式传输文件。如果不分配种子，生成器将随机顺序输出文件。

然后使用 `test_dataset_from_directory` 函数定义一个管道。它将返回一个数据集对象：

```
train_ds = tf.keras.preprocessing.text_dataset_from_directory(
    'aclImdb/train', batch_size=batch_size, validation_split=0.2,
    subset='training', seed=seed)
```

在这种情况下，包含子目录的目录是 *aclImdb/train*。此管道定义用于 80% 的训练数据集，由 subset='training' 指定。另外 20% 保留用于交叉验证。

对于交叉验证数据，你将以类似方式定义管道：

```
val_ds = tf.keras.preprocessing.text_dataset_from_directory(
    'aclImdb/train', batch_size=batch_size, validation_split=0.2,
    subset='validation', seed=seed)
```

一旦你执行前面代码中的两个管道，预期的输出如下：

```
Found 25000 files belonging to 2 classes.
Using 20000 files for training.
Found 25000 files belonging to 2 classes.
Using 5000 files for validation.
```

因为 *aclImdb/train* 中有两个子目录，生成器将它们识别为类别。并且由于 20% 的划分，有 5,000 个文件被保留用于交叉验证。

### 检查数据集

生成器就位后，让我们看看这些文件的内容。检查 TensorFlow 数据集的方法是遍历它并选择几个样本。以下代码片段获取第一批样本，然后随机选择五行电影评论：

```
import random
idx = random.sample(range(1, batch_size), 5)
for text_batch, label_batch in train_ds.take(1):
    for i in idx:
        print(label_batch[i].numpy(), text_batch.numpy()[i])
```

这里，idx 是一个列表，包含在 batch_size 范围内随机生成的五个整数。然后 idx 用作索引，从数据集中选择文本和标签。

数据集将产生一个由 text_batch 和 label_batch 组成的元组；元组在这里很有用，因为它跟踪文本及其标签（类别）。以下是随机选择的五行文本和对应的标签：

```
1 b'Very Slight Spoiler<br /><br /> This movie (despite being...
1 b"Not to mention easily Pierce Brosnan's best performance...
0 b'Bah. Another tired, desultory reworking of an out of copyright...
0 b'All the funny things happening in this sitcom is based on the...
0 b'This is another North East Florida production, filmed mainly...
```

前两个是正面评论（由数字 1 表示），后三个是负面评论（由 0 表示）。这种方法称为*按类别分组*。

## 总结

在本节中，你学习了如何流式传输文本数据集。该方法与流式传输图像类似，只是使用了 `text_dataset_from_directory` 函数。你学习了按类别分组以及数据的推荐目录组织方式，这很重要，因为目录名称在模型训练过程中被用作标签。在图像和文本分类中，你都看到目录名称被用作标签。

## 使用 flow_from_dataframe 方法通过文件列表流式传输图像

你的数据组织方式会影响你处理数据摄入管道的方式。这对于图像数据尤为重要。在第 4 章的图像分类任务中，你看到了不同类型的花卉如何被组织到以每种花卉类型命名的目录中。

按类别分组并不是你在现实世界中会遇到的唯一文件组织方法。在另一种常见风格中，如图 5-1 所示，所有图像都被放入一个目录中（这意味着你如何命名目录并不重要）。

![](img/65a89c7922a35e12a25eb7e7a4621cca_106_0.png)

图 5-1. 存储图像文件的另一种目录结构

在这种组织中，你看到与包含所有图像的目录 *flowers* 同级的位置，有一个名为 *all_labels.csv* 的 CSV 文件。该文件包含两列：一列是所有文件名，另一列是这些文件的标签：

```
file_name,label
7176723954_e41618edc1_n.jpg,sunflowers
2788276815_8f730bd942.jpg,roses
6103898045_e066cdeedf_n.jpg,dandelion
1441939151_b271408c8d_n.jpg,daisy
2491600761_7e9d6776e8_m.jpg,roses
```

要使用这种格式存储的图像文件，你需要使用 *all_labels.csv* 来训练模型以识别每张图像的标签。这就是 *flow_from_dataframe* 方法的用武之地。

### 下载图像并设置目录

让我们从一个图像组织到单个目录中的示例开始。[下载文件](https://example.com) *flower_photos.zip*，解压缩，你将看到如图 5-1 所示的目录结构。

或者，如果你在 Jupyter Notebook 环境中工作，可以运行 Linux 命令 wget 来下载 *flower_photos.zip*。以下是 Jupyter Notebook 单元格的命令：

```
!wget https://data.mendeley.com/public-files/datasets/jxmfrvhpvz/files/283004ff-e529-4c3c-a1ee-4fb90024dc94/file_downloaded \n--output-document flower_photos.zip
```

前面的命令下载文件并将其放在当前目录中。使用此 Linux 命令解压缩文件：

```
!unzip -q flower_photos.zip
```

这将创建一个与 ZIP 文件同名的目录：

```
drwxr-xr-x 3 root root      4096 Nov  9 03:24 flower_photos
-rw-r--r-- 1 root root 228396554 Nov  9 20:14 flower_photos.zip
```

如你所见，有一个名为 *flower_photos* 的目录。使用以下命令列出其内容，你将看到与 **图 5-1** 完全一致的内容：

```
!ls -alt flower_photos
```

现在你拥有了完成本节示例所需的目录结构和图像文件，可以开始构建数据管道，将这些图像输入图像分类模型进行训练。为了方便起见，你将使用 ResNet 特征向量，这是 TensorFlow Hub 中的一个预构建模型，因此你不必设计模型。你将使用 ImageData Generator 将这些图像流式传输到训练过程中。

### 创建数据摄入管道

像往常一样，首先要导入必要的库：

```
import tensorflow as tf
import tensorflow_hub as hub
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```

注意，在这个示例中你需要 pandas 库。该库用于将标签文件解析为数据框。以下是将标签文件读入 pandas DataFrame 的方法：

```
traindf=pd.read_csv('flower_photos/all_labels.csv',dtype=str)
```

如果你查看数据框 traindf，你将看到以下内容。

| 文件名 | 标签 |
|---|---|
| 7176723954_e41618edc1_n.jpg | sunflowers |
| 2788276815_8f730bd942.jpg | roses |
| 6103898045_e066cdeedf_n.jpg | dandelion |

| 文件名 | 标签 |
|---|---|
| 3 1441939151_b271408c8d_n.jpg | 雏菊 |
| 4 2491600761_7e9d6776e8_m.jpg | 玫瑰 |
| ... | ... |
| 3615 9558628596_722c29ec60_m.jpg | 向日葵 |
| 3616 4580206494_9386c81ed8_n.jpg | 郁金香 |

接下来，你需要创建一些变量来保存后续使用的参数：

```
data_root = 'flower_photos/flowers'
IMAGE_SIZE = (224, 224)
TRAINING_DATA_DIR = str(data_root)
BATCH_SIZE = 32
```

另外，请记住，当我们使用 ResNet 特征向量时，必须将图像像素强度重新缩放到 [0, 1] 的范围内，这意味着每个图像像素的强度值都必须除以 255。同时，我们需要预留一部分图像用于交叉验证——比如 20%。因此，让我们在一个字典中定义这些标准，该字典可以作为 `ImageDataGenerator` 定义的输入：

```
datagen_kwargs = dict(rescale=1./255, validation_split=.20)
```

另一个字典将保存一些其他参数。ResNet 特征向量要求图像的像素尺寸为 224 × 224，我们还需要指定批处理大小和重采样算法：

```
dataflow_kwargs = dict(target_size=IMAGE_SIZE,
                       batch_size=BATCH_SIZE,
                       interpolation="bilinear")
```

这个字典将用作数据流定义的输入。

对于训练图像，生成器定义的设置如下：

```
train_datagen = tf.keras.preprocessing.image.ImageDataGenerator(**datagen_kwargs)
```

注意，我们将 `datagen_kwargs` 传递给了 `ImageDataGenerator` 实例。接下来，我们使用 `flow_from_dataframe` 方法创建一个数据流管道：

```
train_generator=train_datagen.flow_from_dataframe(
    dataframe=traindf,
    directory=data_root,
    x_col="file_name",
    y_col="label",
    subset="training",
    seed=10,
    shuffle=True,
    class_mode="categorical",
    **dataflow_kwargs)
```

我们定义为 `train_datagen` 的 `ImageDataGenerator` 用于调用 `flow_from_dataframe` 方法。让我们看看输入参数。第一个参数是 `dataframe`，指定为 `traindf`。然后 `directory` 指定了图像在目录路径中的位置。`x_col` 和 `y_col` 是 `traindf` 中的列名：`x_col` 对应于 `all_labels.csv` 中定义的 "file_name" 列，而 `y_col` 是 "label" 列。现在我们的生成器知道如何将图像与其标签匹配了。

接下来，它指定了一个子集为 `training`，因为这是训练图像生成器。提供了 `seed` 以确保批次的可复现性。图像被随机打乱，图像类别被指定为 `categorical`。最后，`dataflow_kwargs` 被传递给这个 `flow_from_dataframe` 方法，以便将原始图像从其原始分辨率重采样为 224 × 224 像素。

对于验证图像生成器，重复此过程：

```
valid_datagen = tf.keras.preprocessing.image.ImageDataGenerator(
    **datagen_kwargs)
valid_generator=valid_datagen.flow_from_dataframe(
    dataframe=traindf,
    directory=data_root,
    x_col="file_name",
    y_col="label",
    subset="validation",
    seed=10,
    shuffle=True,
    class_mode="categorical",
    **dataflow_kwargs)
```

### 检查数据集

目前，检查 TensorFlow 数据集内容的唯一方法是遍历它：

```
image_batch, label_batch = next(iter(train_generator))
fig, axes = plt.subplots(8, 4, figsize=(20, 40))
axes = axes.flatten()
for img, lbl, ax in zip(image_batch, label_batch, axes):
    ax.imshow(img)
    label_ = np.argmax(lbl)
    label = idx_labels[label_]
    ax.set_title(label)
    ax.axis('off')
plt.show()
```

前面的代码片段从 `train_generator` 获取第一批图像，其输出是一个由 `image_batch` 和 `label_batch` 组成的元组。

你将看到 32 张图像（即批处理大小）。其中一些看起来会像图 5-2。

![](img/65a89c7922a35e12a25eb7e7a4621cca_110_0.png)

现在数据摄入管道已经设置好了，你已准备好在训练过程中使用它。

### 构建和训练 tf.keras 模型

以下分类模型是如何在 TensorFlow Hub 中使用预构建模型的示例：

```
mdl = tf.keras.Sequential([
    tf.keras.layers.InputLayer(input_shape=IMAGE_SIZE + (3,)),
    hub.KerasLayer(
        "https://tfhub.dev/tensorflow/resnet_50/feature_vector/1",
        trainable=False),
    tf.keras.layers.Dense(5, activation='softmax',
                          name = 'custom_class')
])
mdl.build([None, 224, 224, 3])
```

一旦模型架构准备就绪，就编译它：

```
mdl.compile(
    optimizer=tf.keras.optimizers.SGD(lr=0.005, momentum=0.9),
    loss=tf.keras.losses.CategoricalCrossentropy(
        from_logits=True,
        label_smoothing=0.1),
    metrics=['accuracy'])
```

然后启动训练过程：

```
steps_per_epoch = train_generator.samples // train_generator.batch_size
validation_steps = valid_generator.samples // valid_generator.batch_size

mdl.fit(
    train_generator,
    epochs=13, steps_per_epoch=steps_per_epoch,
    validation_data=valid_generator,
    validation_steps=validation_steps)
```

注意，`train_generator` 和 `valid_generator` 被传递给了我们的 `fit` 函数。这些生成器将在训练过程中生成图像样本，直到所有轮次完成。你应该会看到类似这样的输出：

```
Epoch 10/13
90/90 [==============================] - 17s 194ms/step
loss: 1.0338 - accuracy: 0.9602 - val_loss: 1.0779
val_accuracy: 0.9020
Epoch 11/13
90/90 [==============================] - 17s 194ms/step
loss: 1.0311 - accuracy: 0.9623 - val_loss: 1.0750
val_accuracy: 0.9077
Epoch 12/13
90/90 [==============================] - 17s 193ms/step
loss: 1.0289 - accuracy: 0.9672 - val_loss: 1.0741
val_accuracy: 0.9091
Epoch 13/13
90/90 [==============================] - 17s 192ms/step
loss: 1.0266 - accuracy: 0.9693 - val_loss: 1.0728
val_accuracy: 0.9034
```

这表明你已成功将训练图像生成器和验证图像生成器传递到训练过程中，并且两个生成器都可以在训练时摄入数据。验证数据准确率 `val_accuracy` 的结果很好地表明，我们选择的 ResNet 特征向量对于分类花卉图像的用例效果良好。

## 使用 from_tensor_slices 方法流式传输 NumPy 数组

你也可以创建一个流式传输 NumPy 数组的数据管道。你*可以*直接将 NumPy 数组传递给模型训练过程，但为了高效利用 RAM 和其他系统资源，最好构建一个数据管道。此外，一旦你对模型感到满意并准备将其扩展以处理生产中更大量的数据时，你无论如何都需要一个数据管道。因此，即使对于像 NumPy 数组这样的简单数据结构，构建一个数据管道也是一个好主意。

Python 的 NumPy 数组是一种通用的数据结构。它可以用于表示数值向量、表格数据以及原始图像。在本节中，你将学习如何使用 `from_tensor_slices` 方法将 NumPy 数据作为数据集进行流式传输。

本节将使用的示例 NumPy 数据是 [Fashion-MNIST 数据集](https://github.com/zalandoresearch/fashion-mnist)，它包含 10 种类型的灰度服装图像。图像使用 NumPy 结构表示，而不是典型的图像格式（如 JPEG 或 PNG）。总共有 70,000 张图像。该数据集在 TensorFlow 的发行版中可用，可以使用 tf.keras API 轻松加载。

### 加载示例数据和库

首先，让我们加载必要的库和 Fashion-MNIST 数据：

```
import tensorflow as tf
import numpy as np
import matplotlib.pyplot as plt

fashion_mnist = tf.keras.datasets.fashion_mnist
(train_images, train_labels),
(test_images, test_labels) = fashion_mnist.load_data()
```

这些数据是通过 tf.keras API 中的 `load_data` 函数加载的。数据被分成两个元组。每个元组由两个 NumPy 数组组成：图像和标签，如下列命令所确认：

```
print(type(train_images), type(train_labels))
```

```
<class 'numpy.ndarray'> <class 'numpy.ndarray'>
```

这确认了数据类型。了解数组维度很重要，你可以使用 `shape` 命令显示它：

```
print(train_images.shape, train_labels.shape)
```

```
(60000, 28, 28) (60000,)
```

如你所见，`train_images` 由 60,000 条记录组成，每条记录是一个 28 × 28 的 NumPy 数组，而 `train_labels` 是一个 60,000 条记录的标签索引。TensorFlow 提供了一个有用的教程，介绍这些索引如何映射到类名，但这里先快速看一下。

| 标签 | 类别 |
|---|---|
| 0 | T恤/上衣 |
| 1 | 裤子 |
| 2 | 套头衫 |
| 3 | 连衣裙 |

| 标签 | 类别 |
|---|---|
| 4 | 外套 |
| 5 | 凉鞋 |
| 6 | 衬衫 |
| 7 | 运动鞋 |
| 8 | 包 |
| 9 | 脚踝靴 |

### 检查 NumPy 数组

接下来，检查其中一条记录，亲自查看图像。要将 NumPy 数组显示为色标，你需要使用之前导入的 `matplotlib` 库。对象 `plt` 代表该库：

```
plt.figure()
plt.imshow(train_images[5])
plt.colorbar()
plt.grid(False)
plt.show()
```

图 5-3 显示了 `train_images[5]` 的 NumPy 数组。

![](img/65a89c7922a35e12a25eb7e7a4621cca_114_0.png)

与包含三个独立通道（RGB）的 JPEG 格式彩色图像不同，Fashion-MNIST 数据集中的每张图像都表示为一个 28 × 28 像素的扁平二维结构。请注意，像素值在 0 到 255 之间；我们需要将它们归一化到 [0, 1] 范围内。

### 为 NumPy 数据构建输入管道

现在你已准备好构建流式管道。首先，你需要将图像中的每个像素归一化到 [0, 1] 范围内：

```
train_images = train_images/255
```

现在数据值是正确的，可以传递给 `from_tensor_slices` 方法了：

```
train_dataset = tf.data.Dataset.from_tensor_slices((train_images,
train_labels))
```

接下来，将此数据集拆分为训练集和验证集。在以下代码片段中，我指定验证集为 10,000 张图像，其余 50,000 张图像进入训练集：

```
SHUFFLE_BUFFER_SIZE = 10000
TRAIN_BATCH_SIZE = 50
VALIDATION_BATCH_SIZE = 10000

validation_ds = train_dataset.shuffle(SHUFFLE_BUFFER_SIZE).
take(VALIDATION_SAMPLE_SIZE).
batch(VALIDATION_BATCH_SIZE)

train_ds = train_dataset.skip(VALIDATION_BATCH_SIZE).
batch(TRAIN_BATCH_SIZE).repeat()
```

当交叉验证是训练过程的一部分时，你还需要定义几个参数，以便模型知道在训练迭代期间何时停止并评估交叉验证数据：

```
steps_per_epoch = 50000 // TRAIN_BATCH_SIZE
validation_steps = 10000 // VALIDATION_BATCH_SIZE
```

以下是一个小型分类模型：

```
model = tf.keras.Sequential([
    tf.keras.layers.Flatten(input_shape=(28, 28)),
    tf.keras.layers.Dense(30, activation='relu'),
    tf.keras.layers.Dense(10)
])
```

```
model.compile(optimizer=tf.keras.optimizers.RMSprop(),
    loss=tf.keras.losses.SparseCategoricalCrossentropy(
        from_logits=True),
    metrics=['sparse_categorical_accuracy'])
```

现在你可以开始训练了：

```
model.fit(
    train_ds,
    epochs=13, steps_per_epoch=steps_per_epoch,
    validation_data=validation_ds,
    validation_steps=validation_steps)
```

你的输出应与此类似：

```
Epoch 10/13
1562/1562 [==============================] - 4s 3ms/step - loss: 0.2982 - sparse_categorical_accuracy: 0.8931 - val_loss: 0.3476 - val_sparse_categorical_accuracy: 0.8778
Epoch 11/13
1562/1562 [==============================] - 4s 3ms/step - loss: 0.2923 - sparse_categorical_accuracy: 0.8954 - val_loss: 0.3431 - val_sparse_categorical_accuracy: 0.8831
Epoch 12/13
1562/1562 [==============================] - 4s 3ms/step - loss: 0.2867 - sparse_categorical_accuracy: 0.8990 - val_loss: 0.3385 - val_sparse_categorical_accuracy: 0.8854
Epoch 13/13
1562/1562 [==============================] - 4s 3ms/step - loss: 0.2826 - sparse_categorical_accuracy: 0.8997 - val_loss: 0.3553 - val_sparse_categorical_accuracy: 0.8811
```

请注意，你可以直接将 `train_ds` 和 `validation_ds` 传递给 `fit` 函数。这与你在第 4 章学习的方法完全相同，当时你构建了一个图像生成器并训练图像分类模型来对五种花卉进行分类。

## 总结

在本章中，你学习了如何为文本、数值数组和图像构建数据管道。如你所见，在应用不同的 API 将数据输入模型之前，设置数据和目录结构非常重要。我们从一个文本数据示例开始，使用 TensorFlow 提供的 `text_dataset_from_directory` 函数来处理文本文件。你还了解到 `flow_from_dataframe` 方法是专门为按类别分组的图像文件设计的，这与你在第 4 章看到的文件结构完全不同。最后，对于 NumPy 数组结构中的数值数组，你学习了使用 `from_tensor_slices` 方法来构建用于流式传输的数据集。当你构建数据摄入管道时，你必须理解文件结构以及数据类型，以便使用正确的方法。

既然你已经了解了如何构建数据管道，你将在下一章学习更多关于构建模型的内容。

# 第 6 章
模型创建风格

正如你可能想象的那样，构建深度学习模型的方法不止一种。在前面的章节中，你学习了 `tf.keras.Sequential`，它被称为 *符号式 API*，通常是教授模型创建时的起点。你可能遇到的另一种 API 风格被称为 *命令式 API*。符号式和命令式 API 都能够构建深度学习模型。

总的来说，选择哪种 API 是一个风格问题。根据你的编程经验和背景，其中一种可能对你来说更自然。在本章中，你将学习如何使用这两种 API 构建相同的模型。具体来说，你将学习如何使用 [CIFAR-10 图像数据集](https://www.cs.toronto.edu/~kriz/cifar.html) 构建图像分类模型。该数据集包含 10 种常见的图像 *类别*。与我们之前使用的花卉图像一样，CIFAR-10 图像作为 TensorFlow 发行版的一部分提供。然而，花卉图像是 JPEG 格式，而 CIFAR-10 图像是 NumPy 数组。为了将它们流式传输到训练过程中，你将使用 `from_tensor_slices` 方法，而不是像第 5 章那样使用 `flow_from_directory` 方法。

在使用 `from_tensor_slices` 建立数据流式传输过程后，你将首先使用符号式 API 构建和训练图像分类模型，然后使用命令式 API。你将看到，无论你如何构建模型架构，结果都非常相似。

## 使用符号式 API

你已经在本书的示例中见过符号式 API `tf.keras.Sequential` 的实际应用。在 `tf.keras.Sequential` 内部，有层的堆栈，每一层都对输入数据执行某些操作。由于模型是逐层构建的，因此这是一种直观的方式来设想该过程。在大多数情况下，你只有一个输入源（在本例中是图像流），输出是输入图像的类别。在第 74 页的“使用 TensorFlow Hub 实现模型”中，你学习了如何使用 TensorFlow Hub 构建模型。模型架构是用顺序 API 定义的，如图 6-1 所示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_119_0.png)

在本节中，你将学习如何使用此 API 使用 CIFAR-10 图像构建和训练图像分类模型。

### 加载 CIFAR-10 图像

CIFAR-10 图像数据集包含 10 个类别：飞机、汽车、鸟、猫、鹿、狗、青蛙、马、船和卡车。所有图像均为 32 × 32 像素，并具有三个通道（RGB）。

首先导入必要的库：

```
import tensorflow as tf
from tensorflow.keras import datasets, layers, models
import numpy as np
import matplotlib.pyplot as plt
```

```
(train_images, train_labels), (test_images, test_labels) =
datasets.cifar10.load_data()
```

此代码将 CIFAR-10 图像下载到你的 Python 运行时，并划分为训练集和测试集。你可以使用 `type` 语句验证格式：

```
print(type(train_images))
```

输出将是一个数据类型：

```
<class 'numpy.ndarray'>
```

了解数组的形状也很重要，你可以使用以下命令找到它：

```
print(train_images.shape, train_labels.shape)
```

以下是图像和标签的数组形状：

```
(50000, 32, 32, 3) (50000, 1)
```

你可以对测试数据执行相同的操作：

```
print(test_images.shape, test_labels.shape)
```

你应该得到以下输出：

```
(10000, 32, 32, 3) (10000, 1)
```

从输出结果可以看出，CIFAR-10数据集包含50,000张训练图像，每张图像为32 × 32 × 3像素。配套的50,000个标签是一个一维索引数组，用于表示图像类别。同样，还有10,000张测试图像及其对应标签。标签索引对应以下名称：

```
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
              'deer', 'dog', 'frog', 'horse', 'ship', 'truck']
```

因此，索引0表示标签“airplane”，而索引9表示“truck”。

### 检查标签分布

现在需要了解这些类别的分布情况，并查看部分图像。要了解每个类别有多少样本，可以使用NumPy的unique函数查看训练标签的分布：

```
unique, counts = np.unique(train_labels, return_counts=True)
```

这将返回每个标签的样本计数。要显示它：

```
print(np.asarray((unique, counts)))
```

将显示以下内容：

```
[[ 0 1 2 3 4 5 6 7 8 9]
 [5000 5000 5000 5000 5000 5000 5000 5000 5000 5000]]
```

这意味着每个标签（类别）有5,000张图像。训练数据在所有标签中均匀分布。

同样，你可以验证测试数据的分布：

```
unique, counts = np.unique(test_labels, return_counts=True)
print(np.asarray((unique, counts)))
```

输出确认每个标签有1,000张图像：

```
[[ 0 1 2 3 4 5 6 7 8 9]
 [1000 1000 1000 1000 1000 1000 1000 1000 1000 1000]]
```

### 检查图像

让我们查看一些图像以确保其数据质量。在本练习中，你将从训练数据集的50,000张图像中随机抽样并显示25张图像。

TensorFlow如何进行这种随机选择？图像的索引范围是0到49,999。要从这个范围中随机选择有限数量的索引，可以使用Python的random库，它接受一个Python列表作为输入，并从中随机选择有限数量的样本：

```
selected_elements = random.sample(a_list, 25)
```

此代码从a_list中随机选择25个元素，并将结果存储在selected_elements中。如果a_list对应图像索引，那么selected_elements将包含从a_list中随机抽取的25个索引。你将使用selected_elements来访问和显示这25张训练图像。

现在你需要创建train_idx，即保存训练图像索引的列表。你将使用Python的range函数创建一个包含0到49,999范围内整数的对象：

```
range(len(train_labels))
```

前面的代码创建了一个range对象，它包含从0开始到len(train_labels)（即training_labels列表的长度）的整数。

现在，将range对象转换为Python列表：

```
list(range(len(train_labels)))
```

这个列表现在可以作为Python random.sample函数的输入。现在你可以开始编写代码了。

首先，创建train_idx，这是一个从0到49,999的索引列表：

```
train_idx = list(range(len(train_labels)))
```

然后使用`random`库生成随机选择：

```
import random
random.seed(2)
random_sel = random.sample(train_idx, 25)
```

第二行中的seed操作确保你的选择是可重现的，这对于调试很有用。你可以使用任何整数作为seed。

`random_sel`列表将包含25个随机选择的索引，看起来像这样：

```
[3706,
 6002,
 5562,
 23662,
 11081,
 48232,
 ...
```

现在你可以根据这些索引绘制图像并显示它们的标签：

```
plt.figure(figsize=(10,10))
for i in range(len(random_sel)):
    plt.subplot(5,5,i+1)
    plt.xticks([])
    plt.yticks([])
    plt.grid(False)
    plt.imshow(train_images[random_sel[i]], cmap=plt.cm.binary)
    plt.xlabel(CLASS_NAMES[train_labels[random_sel[i]][0]])
plt.show()
```

此代码片段显示了一个包含25张图像及其标签的面板，如图6-2所示。（因为这是随机抽样，你的结果会有所不同。）

![](img/65a89c7922a35e12a25eb7e7a4621cca_124_0.png)

图6-2. 从CIFAR-10数据集中随机选择的25张图像

### 构建数据管道

在本节中，你将使用from_tensor_slices构建一个数据摄入管道。由于只有两个分区：训练和测试，你需要在训练过程中保留一半的测试分区用于交叉验证。选择前500个作为交叉验证数据，其余500个作为测试数据：

```
validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500], test_labels[:500]))

test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:], test_labels[500:]))
```

此代码基于图像索引创建了两个数据集对象：validation_dataset和test_dataset，每个数据集包含500个样本。

现在为训练数据创建一个类似的数据集对象：

```
train_dataset = tf.data.Dataset.from_tensor_slices(
(train_images, train_labels))
```

这里使用了所有训练图像。你可以通过计算train_dataset中的样本来确认：

```
train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)
```

这是预期的结果：

Training data sample size: 50000

### 为训练批处理数据集

为了完成训练数据摄入管道的设置，你需要将训练数据分成批次。批次的大小，即训练样本的数量，是模型训练过程中更新模型权重和偏置，然后向前移动一步以减少误差梯度所需的数量。

使用以下代码对你的训练数据进行批处理，该代码首先打乱训练数据集，然后创建多个批次，每批200个样本：

```
TRAIN_BATCH_SIZE = 200
train_dataset = train_dataset.shuffle(50000)..batch(
TRAIN_BATCH_SIZE)
```

同样，你将对交叉验证和测试数据执行相同的操作：

```
validation_dataset = validation_dataset.batch(500)
test_dataset = test_dataset.batch(500)
```

```
STEPS_PER_EPOCH = train_dataset_size // TRAIN_BATCH_SIZE
VALIDATION_STEPS = 1 #validation data // validation batch size
```

交叉验证和测试数据集各包含一个500个样本的批次。代码设置参数以告知训练过程预期有多少批次的训练和验证数据。训练数据的参数是STEPS_PER_EPOCH。交叉验证数据的参数是VALIDATION_STEPS，它被设置为1，因为数据大小和批次大小都是500。注意，双斜杠（//）表示整数除法（即向下取整到最近的整数）。

现在你的训练和验证数据集已经准备就绪，下一步是使用符号API构建模型。

### 构建模型

现在你准备好构建模型了。这是一个深度学习图像分类模型的示例代码，它使用tf.keras.Sequential类包装的一系列层构建：

```
model = tf.keras.Sequential([
    tf.keras.layers.Conv2D(32, kernel_size=(3, 3), activation='relu',
                          kernel_initializer='glorot_uniform', padding='same',
                          input_shape = (32,32,3)),
    tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
    tf.keras.layers.Conv2D(64, kernel_size=(3, 3), activation='relu',
                          kernel_initializer='glorot_uniform',
                          padding='same'),
    tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
    tf.keras.layers.Flatten(),
    tf.keras.layers.Dense(256, activation='relu',
                          kernel_initializer='glorot_uniform'),
    tf.keras.layers.Dense(10, activation='softmax',
                          name = 'custom_class')
])
model.build([None, 32, 32, 3])
```

接下来，使用为分类任务指定的损失函数编译模型：

```
model.compile(
    loss='sparse_categorical_crossentropy',
    optimizer=tf.keras.optimizers.SGD(learning_rate=0.1,
                                      momentum=0.9),
    metrics=['accuracy'])
```

为了直观地了解模型如何通过不同层处理和转换数据，你可能希望绘制模型架构图，包括它所期望的张量的输入和输出形状。你可以使用以下命令：

```
tf.keras.utils.plot_model(model, show_shapes=True)
```

在运行此命令之前，你可能需要安装 pydot 和 graphviz 库：

```
pip install pydot
pip install graphviz
```

图 6-3 展示了模型架构。问号表示表示样本大小的维度，该维度仅在执行期间已知。这是因为模型被设计为可以处理任何大小的训练样本。处理样本大小所需的内存是无关紧要的，无需在模型架构层面指定。相反，所需的内存将在训练执行期间定义。

接下来，启动训练过程：

```
hist = model.fit(
    train_dataset,
    epochs=5, steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS).history
```

你的结果应与图 6-4 中的类似。

以上就是如何利用 `tf.keras.Sequential` 来构建和训练深度学习模型。如你所见，只要指定输入和输出形状与图像和标签一致，你就可以随意堆叠任意多的层。训练过程也相当常规；它与你在第 5 章看到的并无二致。

![](img/65a89c7922a35e12a25eb7e7a4621cca_128_0.png)

图 6-3. 图像分类模型架构

![](img/65a89c7922a35e12a25eb7e7a4621cca_129_0.png)

在我们查看命令式 API 之前，我们将稍作迂回：你需要了解一些 Python 中的类继承知识，才能理解命令式 API。

### 理解继承

继承是面向对象编程中使用的一种技术。它利用类的概念来封装与特定类型对象相关的属性和方法。它还处理不同类型对象之间的关系。继承是允许一个特定类使用另一个类中的方法的手段。

通过一个简单的例子更容易理解这是如何工作的。想象我们有一个基类（或父类），称为 `vehicle`。我们还有另一个类 `truck`，它是 `vehicle` 的子类：这也被称为派生类或继承类。我们可以将 `vehicle` 类定义如下：

```
class vehicle():
    def __init__(self, make, model, horsepower, weight):
        self.make = make
        self.model = model
        self.horsepower = horsepower
        self.weight = weight

    def horsepower_to_weight_ratio(self, horsepower, weight):
        hp_2_weight_ratio = horsepower / weight
        return hp_2_weight_ratio
```

这段代码展示了定义类的常见模式。它有一个构造函数 `__init__`，用于初始化类的属性，如 `make`、`model`、`horsepower` 和 `weight`。然后有一个名为 `horsepower_to_weight_ratio` 的函数，正如你可能猜到的，它计算车辆的马力重量比（我们称之为 HW 比率）。这个函数也可以被 `vehicle` 类的任何子类访问。

现在让我们创建 `vehicle` 的子类 `truck`：

```
class truck(vehicle):
    def __init__(self, make, model, horsepower, weight, payload):
        super().__init__(make, model, horsepower, weight)
        self.payload = payload

    def __call__(self, horsepower, payload):
        hp_2_payload_ratio = horsepower / payload
        return hp_2_payload_ratio
```

在这个定义中，`class truck(vehicle)` 表明 `truck` 是 `vehicle` 的子类。

在构造函数 `__init__` 中，`super()` 返回父类 `vehicle` 的一个临时对象给 `truck` 类。这个对象然后调用父类的 `__init__`，这使得 `truck` 类可以重用父类中定义的相同属性：`make`、`model`、`horsepower` 和 `weight`。然而，卡车还有一个独特的属性：`payload`。这个属性不是从基类继承的；相反，它是在 `truck` 类中定义的。你可以用 `self.payload = payload` 来定义 `payload`。这里，`self` 关键字指的是这个类的实例。在这种情况下，它是一个 `truck` 实例，而 `payload` 是你为这个属性定义的任意名称。

接下来，有一个 `__call__` 函数。这个函数使得 `truck` 类“可调用”。在我们深入探讨 `__call__` 的作用或一个类可调用意味着什么之前，让我们定义一些参数并创建一个 `truck` 实例：

```
MAKE = 'Tesla'
MODEL = 'Cybertruck'
HORSEPOWER = 800 #HP
WEIGHT = 3000 #kg
PAYLOAD = 1600 #kg

MyTruck = truck(MAKE, MODEL, HORSEPOWER, WEIGHT, PAYLOAD)
```

为了确保操作正确，打印这些属性：

```
print('Make: ', MyTruck.make,
'\nModel: ', MyTruck.model,
'\nHorsepower (HP): ', MyTruck.horsepower,
'\nWeight (kg): ', MyTruck.weight,
'\nPayload (kg): ', MyTruck.payload)
```

这应该产生以下输出：

```
Make: Tesla
Model: Cybertruck
Horsepower (HP): 800
Weight (kg): 3000
Payload (kg): 1600
```

让一个 Python 类*可调用*意味着什么？假设你是一名砖瓦工，需要用你的卡车运输重物。对你来说，卡车最重要的属性是它的马力载重比（HP 比率）。幸运的是，你可以创建一个 `truck` 对象的实例并立即计算比率：

```
MyTruck(HORSEPOWER, PAYLOAD)
```

输出将是 0.5。

这意味着 `MyTruck` 实例实际上有一个与之关联的值。这个值被定义为马力载重比。计算由 `truck` 类的 `__call__` 函数完成，这是 Python 类的一个内置函数。当这个函数被显式定义以执行特定逻辑时，它的作用几乎就像一个函数调用。再看一遍这行代码：

```
MyTruck(HORSEPOWER, PAYLOAD)
```

如果你只看到这一行，你很可能会认为 `MyTruck` 是一个函数，而 `HORSEPOWER` 和 `PAYLOAD` 是输入。

通过显式定义 `__call__` 方法来计算 HP 比率，你使 `truck` 类变得可调用；换句话说，你让它表现得像一个函数。现在它可以像 Python 函数一样被调用。

接下来我们想找到对象 `MyTruck` 的 HW 比率。你可能注意到 `truck` 类中没有定义这样的方法。然而，由于父类 `vehicle` 中有这样一个方法 `horsepower_to_weight_ratio`，`MyTruck` 可以使用这个方法进行计算。这演示了类继承，子类可以使用父类直接定义的方法。为此，你可以使用：

```
MyTruck.horsepower_to_weight_ratio(HORSEPOWER, WEIGHT)
```

输出是 0.26666666666666666。

## 使用命令式 API

了解了 Python 的类继承如何工作后，你现在准备好学习如何使用命令式 API 来构建模型了。命令式 API 也被称为模型子类化 API，因为你构建的任何模型实际上都是从一个“Model”类继承而来的。如果你熟悉面向对象编程语言，如 C#、C++ 或 Java，命令式风格应该会让你感到熟悉。

### 将模型定义为类

你将如何把你在前面部分构建的模型定义为一个类？让我们看看代码：

```
class myModel(tf.keras.Model):
    def __init__(self, input_dim):
        super(myModel, self).__init__()
        self.conv2d_initial = tf.keras.layers.Conv2D(32,
            kernel_size=(3, 3),
            activation='relu',
            kernel_initializer='glorot_uniform',
            padding='same',
            input_shape = (input_dim,input_dim,3))
        self.cov2d_mid = tf.keras.layers.Conv2D(64, kernel_size=(3, 3),
            activation='relu',
            kernel_initializer='glorot_uniform',
            padding='same')
        self.maxpool2d = tf.keras.layers.MaxPooling2D(pool_size=(2, 2))
        self.flatten = tf.keras.layers.Flatten()
        self.dense = tf.keras.layers.Dense(256, activation='relu',
            kernel_initializer='glorot_uniform')
```

self.fc = tf.keras.layers.Dense(10, activation='softmax',
    name = 'custom_class')

def call(self, input_dim):
    x = self.conv2d_initial(input_dim)
    x = self.maxpool2d(x)
    x = self.cov2d_mid(x)
    x = self.maxpool2d(x)
    x = self.flatten(x)
    x = self.dense(x)
    x = self.fc(x)

    return x

如前面的代码所示，`myModel` 类继承自父类 `tf.keras.Model`，其方式与我们的 `truck` 类继承自父类 `vehicle` 完全相同。

模型中的各层被视为 `myModel` 类的属性。这些属性在构造函数 `__init__` 中定义。（回想一下，属性是参数，例如马力、品牌和型号，而层则由语法定义，例如 `tf.keras.layers.Conv2D`。）对于模型的第一层，代码如下：

self.conv2d_initial = tf.keras.layers.Conv2D(32,
    kernel_size=(3, 3),
    activation='relu',
    kernel_initializer='glorot_uniform',
    padding='same',
    input_shape = (input_dim,input_dim,3))

如你所见，只需一个名为 `conv2d_initial` 的对象即可分配该层。此定义中的另一个重要元素是，你可以将用户定义的参数传递给属性。这里，构造函数 `__init__` 期望用户提供一个参数 `input_dim`，它将被传递给 `input_shape` 参数。

这种风格的好处在于，如果你想将此模型架构重用于其他类型的图像尺寸，你无需创建一个新模型；只需将图像尺寸作为用户参数传递给此类，你就会得到一个能够处理你所选图像尺寸的类实例。

事实上，你可以向构造函数的输入添加更多用户参数，并将它们传递到对象的不同部分，例如 `kernel_size`。这是面向对象编程风格促进代码重用的一种方式。

让我们看看另一个层的定义：

self.maxpool2d = tf.keras.layers.MaxPooling2D(pool_size=(2, 2))

此层将在模型架构中多次原样使用，但你只需定义一次。然而，如果你需要不同的超参数值，例如不同的 `pool_size`，那么你需要创建另一个属性：

self.maxpool2d_2 = tf.keras.layers.MaxPooling2D(pool_size=(5, 5))

这里没有必要这样做，因为我们的模型架构是原样重用 `maxpool2d` 的。

现在让我们看看 `call` 函数。回想一下，通过在 Python 的内置 `__call__` 函数中处理某些类型的逻辑或计算，你可以使一个类可调用。本着类似的精神，TensorFlow 创建了一个内置的 `call` 函数，使模型类可调用。在此函数内部，你可以看到层的顺序与输入到顺序 API 中的顺序相同（正如你在第 111 页的“构建模型”中所看到的）。唯一的区别是，这些层现在由类属性表示，而不是硬编码的层定义。

另外，请注意，在以下输入中，用户参数 `input_dim` 被传递给了属性：

def call(self, input_dim)

这可以为你的模型提供灵活性和可重用性，具体取决于你的图像尺寸要求。

在 `call` 函数中，对象 `x` 被用来迭代地表示模型层。在声明了最后一层 `self.fc(x)` 之后，它返回 `x` 作为模型。

要创建一个处理 CIFAR-10 图像尺寸（32 × 32 像素）的模型实例，请将实例定义为：

mdl = myModel(32)

此代码创建了 `myModel` 的一个实例，并使用 CIFAR-10 数据集的图像尺寸对其进行初始化。此模型由 `mdl` 对象表示。接下来，就像你在第 111 页的“构建模型”中所做的那样，你必须使用相同的语法指定损失函数和优化器选择：

mdl.compile(loss='sparse_categorical_crossentropy',
            optimizer=tf.keras.optimizers.SGD(learning_rate=0.1,
                                            momentum=0.9),
            metrics=['accuracy'])

现在你可以启动训练流程了：

mdl_hist = mdl.fit(
    train_dataset,
    epochs=5, steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS).history

你可以预期得到与图 6-5 类似的训练结果。

![](img/65a89c7922a35e12a25eb7e7a4621cca_135_0.png)

使用符号式 API 和命令式 API 训练的模型应产生相似的训练结果。

### 选择 API

你已经看到，符号式 API 和命令式 API 都可以用来构建具有相同架构的模型。在大多数情况下，你对 API 的选择将基于你偏好的风格和对语法的熟悉程度。然而，有一些权衡值得注意。

符号式 API 最大的优势是其代码可读性，这使得维护更容易。可以直观地看到模型架构，并且你可以看到输入数据作为张量流经不同的层，就像一个图。使用符号式 API 构建的模型还可以利用 `tf.keras.utils.plot_model` 来展示模型架构。通常，这是我们大多数人在设计深度学习模型时的起点。

命令式 API 在实现模型架构方面肯定不如符号式 API 直观。正如你所学到的，这种风格源于面向对象编程技术中的类继承。如果你更习惯于将模型想象为一个对象，而不是一堆操作层，你可能会发现这种风格更直观，如图 6-6 所示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_136_0.png)

图 6-6. TensorFlow 模型的命令式 API（也称为模型子类化）

本质上，你构建的任何模型都是基础模型 `tf.keras.Model` 的一个*扩展*或继承类。因此，当你构建一个模型时，你实际上只是在创建一个类的实例，该类继承了该基础模型的所有属性和函数。为了拟合不同尺寸的图像模型，你只需用不同的超参数实例化它即可。如果重用相同的模型架构是你工作流程的一部分，那么命令式 API 是一个明智的选择，可以保持你的代码整洁和简洁。

## 使用内置训练循环

到目前为止，你已经看到启动模型训练过程只需要 `fit` 函数。此函数为你封装了许多复杂操作，如图 6-7 所示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_137_0.png)

模型对象包含有关架构、损失函数、优化器和模型指标的信息。在 `fit` 内部，你提供训练和验证数据、训练的 epoch 数量，以及更新模型参数并用验证数据测试它们的频率。

这就是你需要做的全部。内置训练循环知道，当一个 epoch 的训练完成时，是时候使用分批的验证数据进行交叉验证了。这既方便又清晰，使你的代码非常易于维护。输出在每个 epoch 结束时产生，如图 6-4 和 6-5 所示。

如果你需要了解训练过程的详细信息，例如在一个 epoch 结束之前每个增量改进步骤中的模型准确性，或者如果你想创建自己的训练指标，那么你需要构建自己的训练循环。接下来，我们将看看这是如何工作的。

## 创建和使用自定义训练循环

使用自定义训练循环，你将失去 `fit` 函数的便利性；相反，你必须编写代码来协调训练过程。假设你想监控一个 epoch 内模型参数每个步骤的准确性。你可以重用第 111 页“构建模型”中的模型对象（`model`）。

### 创建循环的元素

首先，创建优化器和损失函数对象：

optimizer = tf.keras.optimizers.SGD(
    learning_rate=0.1,
    momentum=0.9)
loss_fn = tf.keras.losses.SparseCategoricalCrossentropy(
    from_logits=True)

然后创建表示模型指标的对象：

train_acc_metric = tf.keras.metrics.SparseCategoricalAccuracy()
val_acc_metric = tf.keras.metrics.SparseCategoricalAccuracy()

此代码创建了两个用于模型准确性的对象：一个用于训练数据，一个用于验证数据。使用 `SparseCategoricalAccuracy` 函数是因为输出是一个计算预测与标签匹配频率的指标。

然后，对于训练，你需要创建一个函数：

@tf.function
def train_step(train_data, train_label):
    with tf.GradientTape() as tape:
        logits = model(train_data, training=True)
        loss_value = loss_fn(train_label, logits)
    grads = tape.gradient(loss_value, model.trainable_weights)
    optimizer.apply_gradients(zip(grads, model.trainable_weights))
    train_acc_metric.update_state(train_label, logits)
    return loss_value

在前面的代码中，`@tf.function` 是一个 Python 装饰器，它将一个以张量作为输入的函数转换。它有助于加速函数的执行。此函数还包括一个新对象 `tf.GradientTape`。在此作用域内，TensorFlow 执行

### 在自定义训练循环中整合各元素

现在你已经掌握了所有组件，可以开始创建自定义训练循环了。以下是通用流程：

1. 使用 `for` 循环遍历每个训练周期（epoch）。
2. 在每个周期内，使用另一个 `for` 循环遍历数据集中的每个批次（batch）。
3. 在每个批次中，开启一个 `GradientTape` 对象作用域。
4. 在该作用域内，计算损失函数。
5. 在作用域外，获取模型权重的梯度。
6. 使用优化器根据梯度值更新模型权重。

以下是自定义训练循环的代码片段：

```python
import time

epochs = 2
for epoch in range(epochs):
    print("\nStarting epoch %d" % (epoch,))
    start_time = time.time()

    # Iterate dataset batches
    for step, (x_batch_train, y_batch_train) in enumerate(train_dataset):
        loss_value = train_step(x_batch_train, y_batch_train)

        # In every 100 batches, log results.
        if step % 100 == 0:
            print(
                "Training loss (for one batch) at step %d: %.4f"
                % (step, float(loss_value))
            )
    print("Sample processed so far: %d samples" %
          ((step + 1) * TRAIN_BATCH_SIZE))

    # Show accuracy metrics after each epoch is completed
    train_accuracy = train_acc_metric.result()
    print("Training accuracy over epoch: %.4f" %
          (float(train_accuracy),))

    # Reset training metrics before next epoch starts
    train_acc_metric.reset_states()

    # Test with validation data at end of each epoch
    for x_batch_val, y_batch_val in validation_dataset:
        test_step(x_batch_val, y_batch_val)

    val_accuracy = val_acc_metric.result()
    val_acc_metric.reset_states()
    print("Validation accuracy: %.4f" % (float(val_accuracy),))
    print("Time taken: %.2fs" % (time.time() - start_time))
```

图 6-8 展示了自定义训练循环执行的典型输出。

```
Starting epoch 0
Training loss (for one batch) at step 0: 1.7271
Sample processed so far: 200 samples
Training loss (for one batch) at step 100: 1.7481
Sample processed so far: 20200 samples
Training loss (for one batch) at step 200: 1.7973
Sample processed so far: 40200 samples
Training accuracy over epoch: 0.6968
Validation accuracy: 0.6200
Time taken: 78.21s

Starting epoch 1
Training loss (for one batch) at step 0: 1.7332
Sample processed so far: 200 samples
Training loss (for one batch) at step 100: 1.7569
Sample processed so far: 20200 samples
Training loss (for one batch) at step 200: 1.7648
Sample processed so far: 40200 samples
Training accuracy over epoch: 0.7028
Validation accuracy: 0.6240
Time taken: 77.63s
```

图 6-8. 执行自定义训练循环的输出

如你所见，在每处理完 200 个样本的批次后，训练循环会计算并显示损失函数的值，让你能微观地观察训练过程内部的情况。如果你需要这种可见性，构建自己的自定义训练循环就能提供。只需知道，这比使用 `fit` 函数便捷的内置训练循环需要付出多得多的努力。

## 总结

在本章中，你学习了如何在 TensorFlow 中使用符号式（symbolic）和命令式（imperative）API 构建深度学习模型。通常，两者都能实现相同的架构，尤其是当数据从输入到输出呈直线流动时（即没有反馈或多输入）。你可能会看到使用命令式 API 实现的具有复杂架构和定制化实现的模型。请选择适合你情况、便捷性和可读性的 API。

无论你选择哪种方式，你都将使用内置的 `fit` 函数以相同的方式训练模型。`fit` 函数执行内置训练循环，让你无需担心如何实际编排训练过程。诸如计算损失函数、将模型输出与真实标签进行比较以及使用梯度值更新模型参数等细节，都会在幕后为你完成。你将看到的是每个周期结束时的结果：模型在训练数据和交叉验证数据上的准确率。

如果你需要微观地观察周期内部的情况，例如模型在每个训练数据批次上的准确率，那么你需要编写自己的训练循环，这是一个相当费力的过程。

在下一章中，你将看到模型训练过程中提供的其他选项，它们提供了更大的灵活性，而无需经历自定义训练循环的复杂编码过程。

# 第 7 章
## 监控训练过程

在上一章中，你学习了如何启动模型训练过程。在本章中，我们将讨论训练过程本身。

我在本书中使用了相当直接的例子来帮助你掌握每个概念。然而，当你在 TensorFlow 中运行真实的训练过程时，情况可能会更复杂。例如，当问题出现时，你需要思考如何确定模型是否对训练数据*过拟合*。（过拟合发生在模型学习并记忆训练数据及其噪声过于深入，以至于对其学习新数据的能力产生负面影响时。）如果是这样，你需要设置交叉验证。如果不是，你可以采取措施防止过拟合。

训练过程中经常出现的其他问题包括：

- 在训练过程中，我应该多久保存一次模型？
- 在过拟合发生之前，我应该如何确定哪个周期给出了最佳模型？
- 如何跟踪模型性能？
- 如果模型没有改善或过拟合，我可以停止训练吗？
- 有没有办法可视化模型训练过程？

TensorFlow 提供了一种非常简单的方法来解决这些问题：回调函数（callback functions）。在本章中，你将学习如何在监控训练过程时快速使用回调函数。本章前半部分讨论 `ModelCheckpoint` 和 `EarlyStopping`，后半部分重点介绍 `TensorBoard`，并展示几种调用 `TensorBoard` 并将其用于可视化的技巧。

## 回调对象

TensorFlow *回调对象*是一个可以执行 `tf.keras` 提供的一组内置函数的对象。当训练过程中发生某些事件时，回调对象将执行特定的代码或函数。

使用回调是可选的，因此你不需要实现任何回调对象来训练模型。我们将介绍三个最常用的类：`ModelCheckpoint`、`EarlyStopping` 和 `TensorBoard`。¹

### ModelCheckpoint

`ModelCheckpoint` 类使你能够在训练过程中定期保存模型。默认情况下，在每个训练周期结束时，模型权重和偏置会被最终确定并保存为权重文件。通常，当你启动训练过程时，模型会从该周期的训练数据中学习并更新权重和偏置，这些权重和偏置会保存在你开始训练过程前指定的目录中。然而，有时你可能希望仅在模型满足特定条件时才保存它。

> ¹ 另外两个常见且有用的函数（此处未涵盖）是 `LearningRateScheduler` 和 `CSVLogger`。

相较于前一个训练周期有所改进，因此最后保存的模型始终是最佳模型。为此，你可以使用 `ModelCheckpoint` 类。在本节中，你将看到如何在模型训练过程中利用这个类。

让我们使用第6章中用过的 CIFAR-10 图像分类数据集来尝试一下。和往常一样，我们首先导入必要的库，然后读取 CIFAR-10 数据：

```python
import tensorflow as tf
from tensorflow.keras import datasets, layers, models
import numpy as np
import matplotlib.pylab as plt
import os
from datetime import datetime

(train_images, train_labels), (test_images, test_labels) = datasets.cifar10.load_data()
```

首先，将图像中的像素值归一化到 0 到 1 的范围内：

```python
train_images, test_images = train_images / 255.0, test_images / 255.0
```

此数据集中的图像标签由整数组成。使用 NumPy 命令验证这一点：

```python
np.unique(train_labels)
```

这显示的值为：

```
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], dtype=uint8)
```

现在你可以将这些整数映射到纯文本标签。这里的标签（由 Alex Krizhevsky、Vinod Nair 和 Geoffrey Hinton 提供）按字母顺序排列。因此，airplane 映射到 `train_labels` 中的值 0，而 truck 映射到 9：

```python
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
               'deer', 'dog', 'frog', 'horse', 'ship', 'truck']
```

由于 `test_images` 有一个单独的分区，因此从 `test_images` 中提取前 500 张图像用于交叉验证，并将其命名为 `validation_images`。你将使用剩余的图像进行测试。

为了更有效地利用计算资源，将 `test_images` 图像和标签从其原生 NumPy 数组格式转换为数据集格式：

```python
validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500], test_labels[:500]))

test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:], test_labels[500:]))

train_dataset = tf.data.Dataset.from_tensor_slices(
    (train_images, train_labels))
```

执行这些命令后，你应该拥有三个数据集中的所有图像：一个训练数据集 (`train_dataset`)、一个验证数据集 (`validation_dataset`) 和一个测试数据集 (`test_dataset`)。

了解这些数据集的大小会很有帮助。要查找 TensorFlow 数据集的样本大小，请将其转换为列表，然后使用 `len` 函数查找列表的长度：

```python
train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)

validation_dataset_size = len(list(validation_dataset.as_numpy_iterator()))
print('Validation data sample size: ', validation_dataset_size)

test_dataset_size = len(list(test_dataset.as_numpy_iterator()))
print('Test data sample size: ', test_dataset_size)
```

你可以预期得到以下结果：

```
Training data sample size:  50000
Validation data sample size:  500
Test data sample size:  9500
```

接下来，对三个数据集进行打乱和批处理：

```python
TRAIN_BATCH_SIZE = 128
train_dataset = train_dataset.shuffle(50000).batch(
    TRAIN_BATCH_SIZE,
    drop_remainder=True)

validation_dataset = validation_dataset.batch(validation_dataset_size)
test_dataset = test_dataset.batch(test_dataset_size)
```

请注意，`train_dataset` 将被分成多个批次。每个批次将包含 `TRAIN_BATCH_SIZE` 个样本（在本例中为 128）。每个训练批次在训练过程中被馈送到模型，以实现对权重和偏置的增量更新。无需为验证和测试创建多个批次。这些将作为一个批次使用，但仅用于记录指标和测试的目的。

接下来，指定更新权重和进行验证的频率：

```python
STEPS_PER_EPOCH = train_dataset_size // TRAIN_BATCH_SIZE
VALIDATION_STEPS = 1
```

前面的代码意味着，在模型看到由 `STEPS_PER_EPOCH` 指定的训练数据批次数量后，就该使用验证数据集（作为一个批次）来测试模型了。

为此，你将首先定义模型架构：

```python
model = tf.keras.Sequential([
    tf.keras.layers.Conv2D(32, kernel_size=(3, 3),
        activation='relu',
        kernel_initializer='glorot_uniform', padding='same',
        input_shape=(32, 32, 3)),
    tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
    tf.keras.layers.Conv2D(64, kernel_size=(3, 3),
        activation='relu',
        kernel_initializer='glorot_uniform', padding='same'),
    tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
    tf.keras.layers.Flatten(),
    tf.keras.layers.Dense(256,
        activation='relu', kernel_initializer='glorot_uniform'),
    tf.keras.layers.Dense(10, activation='softmax',
        name='custom_class')
])
model.build([None, 32, 32, 3])
```

现在，编译模型以确保其设置正确：

```python
model.compile(
    loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
    optimizer='adam',
    metrics=['accuracy'])
```

接下来，指定 TensorFlow 在每个检查点保存模型的文件夹名称。通常，你会多次重新运行训练程序，你可能会发现每次创建一个唯一的文件夹名称很繁琐。一种简单且常用的方法是在模型名称后附加一个时间戳：

```python
MODEL_NAME = 'myCIFAR10-{}'.format(datetime.now().strftime("%Y%m%d-%H%M%S"))
print(MODEL_NAME)
```

前面的命令生成一个类似 *myCIFAR10-20210123-212138* 的名称。你可以将此名称用于检查点目录：

```python
checkpoint_dir = './' + MODEL_NAME
checkpoint_prefix = os.path.join(checkpoint_dir, "ckpt-{epoch}")
print(checkpoint_prefix)
```

前面的命令指定目录路径为 ./ *myCIFAR10-20210123-212138/ckpt-{epoch}*。此目录位于当前目录的下一级。*{epoch}* 将在训练期间被编码为训练周期编号。现在定义 `myCheckPoint` 对象：

```python
myCheckPoint = tf.keras.callbacks.ModelCheckpoint(
    filepath=checkpoint_prefix,
    monitor='val_accuracy',
    mode='max')
```

在这里，你指定了 TensorFlow 在每个训练周期保存模型的文件路径。你还将其设置为监控验证准确率。

当你使用回调启动训练过程时，回调将期望一个 Python 列表。因此，让我们将 `myCheckPoint` 对象放入一个 Python 列表中：

```python
myCallbacks = [
    myCheckPoint
]
```

现在启动训练过程。此命令将整个模型训练历史记录分配给对象 `hist`，它是一个 Python 字典：

```python
hist = model.fit(
    train_dataset,
    epochs=12,
    steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS,
    callbacks=myCallbacks).history
```

你可以使用命令 `hist['val_accuracy']` 查看从第一个训练周期到最后一个训练周期的交叉验证准确率。显示内容应如下所示：

```
[0.47200000286102295,
 0.5680000185966492,
 0.6000000238418579,
 0.5899999737739563,
 0.6119999885559082,
 0.6019999880926514,
 0.6100000143051147,
 0.6380000114440918,
 0.6100000143051147,
 0.5699999928474426,
 0.5619999766349792,
 0.5960000157356262]
```

在这种情况下，交叉验证准确率在几个训练周期内有所提高，然后逐渐下降。这种下降是过拟合的典型迹象。这里最好的模型是具有最高验证准确率（数组中的最高值）的模型。要确定其在数组中的位置（或索引），请使用以下代码：

```python
max_value = max(hist['val_accuracy'])
max_index = hist['val_accuracy'].index(max_value)
print('Best epoch: ', max_index + 1)
```

记得在 `max_index` 上加 1，因为训练周期从 1 开始，而不是从 0 开始（与 NumPy 数组索引不同）。输出为：

```
Best epoch: 8
```

接下来，通过在你的 Jupyter Notebook 单元格中运行以下 Linux 命令来查看检查点目录：

```bash
!ls -lrt ./cifar10_training_checkpoints
```

你将看到此目录的内容（如图 7-1 所示）：

```
total 48
drwxr-xr-x 4 root root 4096 Jan 14 01:56 ckpt_1
drwxr-xr-x 4 root root 4096 Jan 14 01:56 ckpt_2
drwxr-xr-x 4 root root 4096 Jan 14 01:56 ckpt_3
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_4
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_5
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_6
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_7
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_8
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_9
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_10
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_11
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_12
```

图 7-1. 在每个检查点保存的模型

你可以重新运行此命令并指定一个特定的目录，以查看特定训练周期构建的模型（如图 7-2 所示）：

```bash
!ls -lrt ./cifar10_training_checkpoints/ckpt_8
```

```
total 136
drwxr-xr-x 2 root root 4096 Jan 14 01:57 variables
drwxr-xr-x 2 root root 4096 Jan 14 01:57 assets
-rw-r--r-- 1 root root 127273 Jan 14 01:57 saved_model.pb
```

图 7-2. 在检查点 8 保存的模型文件

到目前为止，你已经了解了如何使用 `CheckPoint` 在每个训练周期保存模型。如果你希望只保存最佳模型，请指定 `save_best_only = True`：best_only_checkpoint_dir =
    './best_only_cifar10_training_checkpoints'
best_only_checkpoint_prefix = os.path.join(
    best_only_checkpoint_dir,
    "ckpt_{epoch}")

bestCheckPoint = tf.keras.callbacks.ModelCheckpoint(
    filepath=best_only_checkpoint_prefix,
    monitor='val_accuracy',
    mode='max',
    save_best_only=True)

然后将 bestCheckPoint 放入回调列表中：

bestCallbacks = [
    bestCheckPoint
]

之后，你可以启动训练过程：

best_hist = model.fit(
    train_dataset,
    epochs=12,
    steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS,
    callbacks=bestCallbacks).history

在这次训练中，bestCallbacks 不会保存所有检查点，而是仅在模型的验证准确率优于前一个 epoch 时才保存模型。`save_best_only` 选项让你在第一个 epoch 之后，*仅*在你选择的模型指标（由 `monitor` 指定）有增量改进时才保存检查点，这样最后保存的检查点就是最佳模型。

要查看你保存的内容，请在 Jupyter Notebook 单元格中运行以下命令：

!ls -lrt ./best_only_cifar10_training_checkpoints

验证准确率有增量改进的已保存模型如图 7-3 所示。

```
total 12
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_1
drwxr-xr-x 4 root root 4096 Jan 14 01:58 ckpt_3
drwxr-xr-x 4 root root 4096 Jan 14 01:58 ckpt_9
```

图 7-3. 将 `save_best_only` 设置为 True 时保存的模型

第一个 epoch 的模型总是会被保存。在第三个 epoch，模型在验证准确率上有所提升，因此第三个检查点模型被保存。训练继续进行。在第九个 epoch，验证准确率再次提升，因此第九个检查点模型是最后一个被保存的目录。训练持续到第 12 个 epoch，期间验证准确率没有进一步的增量改进。这意味着第九个检查点目录包含了具有最佳验证准确率的模型。

现在你已经熟悉了 ModelCheckpoint，让我们来研究另一个回调对象：EarlyStopping。

### EarlyStopping

EarlyStopping 回调对象使你能够在训练达到最终 epoch 之前停止训练过程。通常，如果模型没有改进，你会这样做以节省训练时间。

该对象允许你指定一个模型指标——例如验证准确率——并在所有 epoch 中进行监控。如果指定的指标在一定数量的 epoch 后没有改善，训练将停止。

要定义一个 EarlyStopping 对象，请使用以下命令：

myEarlyStop = tf.keras.callbacks.EarlyStopping(
    monitor='val_accuracy',
    patience=4)

在这种情况下，你在每个 epoch 监控验证准确率。你将 `patience` 参数设置为 4，这意味着如果验证准确率在四个 epoch 内没有改善，训练将停止。

#### 提示

要了解更多自定义提前停止的方法，请参阅 [TensorFlow 2 文档](https://www.tensorflow.org/)。

要在回调中使用 `ModelCheckpoint` 对象实现提前停止，你需要将其放入一个列表中：

myCallbacks = [
    myCheckPoint,
    myEarlyStop
]

训练过程相同，但你需要指定 `callbacks=myCallbacks`：

hist = model.fit(
    train_dataset,
    epochs=20,
    steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS,
    callbacks=myCallbacks).history

一旦你启动上述训练命令，输出应类似于图 7-4。

![](img/65a89c7922a35e12a25eb7e7a4621cca_154_0.png)

图 7-4. 训练过程中的提前停止

在图 7-4 所示的训练中，最佳验证准确率出现在第 15 个 epoch，值为 0.7220。在接下来的四个 epoch 中，验证准确率没有超过该值，因此训练在第 19 个 epoch 后停止。

## 总结

虽然 ModelCheckpoint 类允许你设置条件或节奏在训练期间保存模型，但 EarlyStopping 类允许你在模型对你选择的指标没有显示出改进时提前终止训练。这些类被指定在一个 Python 列表中，该列表作为回调传递给训练过程。

还有许多其他函数可用于监控训练进度（参见 `tf.keras.callbacks.Callback` 和 Keras Callbacks API），但 ModelCheckpoint 和 EarlyStopping 是最常用的两个。

本章的其余部分将深入探讨名为 TensorBoard 的流行回调类，它提供了训练进度和结果的可视化表示。

## TensorBoard

如果你希望可视化你的模型和训练过程，TensorBoard 是适合你的工具。TensorBoard 提供了模型参数和指标从训练开始到结束如何演变的可视化表示。它通常用于跟踪训练周期中的模型准确率。它还可以让你看到每个模型层中权重和偏差的演变。就像 ModelCheckpoint 和 EarlyStopping 一样，TensorBoard 通过回调模块应用于训练过程。你创建一个代表 TensorBoard 的对象，然后将该对象作为回调列表的成员传递。

让我们尝试构建一个对 CIFAR-10 图像进行分类的模型。像往常一样，首先导入库，加载 CIFAR-10 图像，并将像素值归一化到 0 到 1 的范围：

import tensorflow as tf
from tensorflow.keras import datasets, layers, models
import numpy as np
import matplotlib.pyplot as plt
import os
from datetime import datetime

(train_images, train_labels), (test_images, test_labels) =
datasets.cifar10.load_data()

train_images, test_images = train_images / 255.0,
    test_images / 255.0

定义你的纯文本标签：

CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
               'deer', 'dog', 'frog', 'horse', 'ship', 'truck']

现在将图像转换为数据集：

validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500], test_labels[:500]))

test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:], test_labels[500:]))

train_dataset = tf.data.Dataset.from_tensor_slices(
    (train_images, train_labels))

然后确定训练、验证和测试分区的数据大小：

train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)

validation_dataset_size = len(list(validation_dataset.
    as_numpy_iterator()))
print('Validation data sample size: ',
    validation_dataset_size)

test_dataset_size = len(list(test_dataset.as_numpy_iterator()))
print('Test data sample size: ', test_dataset_size)

你的结果应该如下所示：

Training data sample size:  50000
Validation data sample size:  500
Test data sample size:  9500

现在你可以对数据进行洗牌和批处理：

TRAIN_BATCH_SIZE = 128
train_dataset = train_dataset.shuffle(50000).batch(
    TRAIN_BATCH_SIZE,
    drop_remainder=True)

validation_dataset = validation_dataset.batch(
    validation_dataset_size)
test_dataset = test_dataset.batch(test_dataset_size)

然后指定参数以设置更新模型权重的节奏：

STEPS_PER_EPOCH = train_dataset_size // TRAIN_BATCH_SIZE
VALIDATION_STEPS = 1

`STEPS_PER_EPOCH` 是一个整数，由 `train_dataset_size` 除以 `TRAIN_BATCH_SIZE` 并向下取整得到。（双斜杠表示除法并向下取整到最接近的整数。）

我们将重用在第 130 页“ModelCheckpoint”中构建的模型架构：

model = tf.keras.Sequential([
    tf.keras.layers.Conv2D(32,
        kernel_size=(3, 3),
        activation='relu',
        name = 'conv_1',
        kernel_initializer='glorot_uniform',
        padding='same', input_shape = (32,32,3)),
    tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
    tf.keras.layers.Conv2D(64, kernel_size=(3, 3),
        activation='relu', name = 'conv_2',
        kernel_initializer='glorot_uniform', padding='same'),
    tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
    tf.keras.layers.Conv2D(64,
        kernel_size=(3, 3),
        activation='relu',
        name = 'conv_3',
        kernel_initializer='glorot_uniform', padding='same'),
    tf.keras.layers.Flatten(name = 'flat_1',),
    tf.keras.layers.Dense(64, activation='relu',
        kernel_initializer='glorot_uniform',
        name = 'dense_64'),
    tf.keras.layers.Dense(10,
        activation='softmax',
        name = 'custom_class')
])
model.build([None, 32, 32, 3])

注意这次，每一层都有一个名称。为每一层指定名称有助于你知道你正在

### 通过本地 Jupyter Notebook 调用 TensorBoard

如果你选择使用 Jupyter Notebook，请在下一个单元格中运行以下命令：

```
!tensorboard --logdir='./tensorboardlogs/'
```

请注意，在这种情况下，当你指定查找训练日志的路径时，参数是 `logdir`，而不是定义 `myTensorBoard` 时使用的 `log_dir`。

运行上述命令后，你将看到：

```
Serving TensorBoard on localhost; to expose to the network, use a proxy or pass --bind_all
TensorBoard 2.3.0 at http://localhost:6006/ (Press CTRL+C to quit)
```

如你所见，TensorBoard 正在你当前的计算实例（localhost）的 6006 端口上运行。

现在打开浏览器并导航到 http://localhost:6006，你将看到 TensorBoard 正在运行，如图 7-5 所示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_160_0.png)

如你所见，通过每个 epoch，准确率和损失都在图表中被追踪。训练数据显示为较浅的灰色，验证数据显示为较深的灰色。

使用 Jupyter Notebook 单元格的主要优点是方便。缺点是运行 `!tensorboard` 命令的单元格将保持活动状态，在停止 TensorBoard 之前，你将无法使用此笔记本。

### 通过本地命令终端调用 TensorBoard

你的第二个选项是从本地环境的命令终端启动 TensorBoard。如图 7-6 所示，等效命令是：

```
tensorboard --logdir='./tensorboardlogs/'
```

![](img/65a89c7922a35e12a25eb7e7a4621cca_161_0.png)

请记住，`logdir` 是由训练回调 API 创建的训练日志的目录路径。前面代码中的命令使用相对路径表示法；如果你愿意，也可以使用完整路径。

输出与在 Jupyter Notebook 中看到的完全相同：URL (http://localhost:6006)。在浏览器中打开此 URL 以显示 TensorBoard。

### 通过 Colab Notebook 调用 TensorBoard

现在来看我们的第三个选项。如果你正在使用 Google Colab 笔记本进行此练习，那么调用 TensorBoard 将与你目前看到的略有不同。你将无法在本地计算机上打开浏览器指向 Colab 笔记本，因为它将在 Google 的云环境中运行。因此，你需要安装一个 TensorBoard 笔记本扩展。这可以在第一个单元格中完成，当你导入所有库时。只需添加此命令并在第一个 Colab 单元格中运行它：

```
%load_ext tensorboard
```

完成此操作后，每当你准备好调用 TensorBoard（例如训练完成后），使用此命令：

```
%tensorboard --logdir ./tensorboardlogs/
```

你将看到输出在你的 Colab 笔记本内运行，如图 7-5 所示。

### 使用 TensorBoard 可视化模型过拟合

当你使用 TensorBoard 作为模型训练的回调时，你将获得从第一个 epoch 到最后一个 epoch 的模型准确率和损失图表。

例如，对于我们的 CIFAR-10 图像分类模型，你将看到如图 7-5 所示的输出。在那次特定的训练运行中，虽然训练和验证准确率都在增加，损失都在减少，但两种趋势都开始趋于平缓，表明进一步的训练 epoch 可能只会带来微小的收益。

还要注意，在这次运行中，验证准确率低于训练准确率，而验证损失高于训练损失。这是合理的，因为模型在训练数据上的表现优于在交叉验证数据上的表现。

你也可能在 TensorBoard 的“标量”选项卡中看到图表，如图 7-7 所示。

在图 7-7 中，较深的线表示验证指标，而较浅的灰色线表示训练指标。训练数据上的模型准确率远高于交叉验证数据，训练数据上的损失远低于交叉验证数据。

你可能还会注意到，交叉验证准确率在 epoch 10 达到峰值，值略高于 0.7。之后，验证数据准确率开始下降，而损失开始增加。这是模型过拟合的明显迹象。这些图表告诉你的是，在 epoch 10 之后，你的模型开始记忆训练数据模式。当它遇到新的、以前未见过的数据（如交叉验证图像）时，这并没有帮助。事实上，模型在交叉验证中的表现（准确率和损失）将开始恶化。

![](img/65a89c7922a35e12a25eb7e7a4621cca_163_0.png)

图 7-7. TensorBoard 中显示的模型过拟合

一旦你检查了这些图表，你就会知道哪个 epoch 产生了训练过程中的最佳模型。你也会清楚地了解模型何时开始过拟合并记忆其训练数据。

如果你的模型仍有改进空间，如图 7-5 中的模型，你可能会决定增加训练 epoch 数，并在过拟合模式开始出现之前继续寻找最佳模型（见图 7-7）。

### 使用 TensorBoard 可视化学习过程

TensorBoard 的另一个很酷的功能是权重和偏差分布的直方图。这些在每个 epoch 中作为训练结果被显示出来。通过可视化这些参数的分布方式以及它们的分布如何变化随着时间的推移，你会对训练过程的影响获得深入的理解。

让我们看看如何使用TensorBoard来检查模型权重和偏置分布。这些信息将位于TensorBoard的直方图标签页中（图7-8）。

![](img/65a89c7922a35e12a25eb7e7a4621cca_164_0.png)

图7-8. TensorBoard中的权重和偏置直方图

左侧是包含所有已训练模型的面板。请注意，这里选中了两个模型。右侧是它们在每个训练周期中的权重（表示为kernel_0）和偏置分布。每一行图表代表模型中的一个特定层。第一层被命名为conv_1，这是你在设置模型架构时为该层命名的名称。

让我们更仔细地观察这些图表。我们将从图7-9所示的conv_1层开始。

![](img/65a89c7922a35e12a25eb7e7a4621cca_164_1.png)

图7-9. conv_1层在训练过程中的偏置分布

在这两个模型中，conv_1层的偏置值分布从第一个周期（背景）到最后一个周期（前景）确实发生了变化。方框表明，随着训练的进行，该层所有节点中的偏置开始呈现出某种分布模式。新值远离零点，或整体分布的中心。

我们再来看看权重的分布。这次，我们只关注一个模型和一个层：conv_3。这在图7-10中展示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_165_0.png)

图7-10. conv_3层在训练过程中的权重分布

值得注意的是，随着训练的进行，分布变得更宽、更平坦。这可以从直方图的峰值计数看出，从第一个周期到最后一个周期，从1.22e+4降至7.0e+3。这意味着直方图逐渐变宽，并且有更多权重被更新为远离零点（直方图中心）的值。

使用TensorBoard，你可以检查不同的层和模型训练运行的组合，看看它们如何受到训练过程或模型架构变化的影响。

这就是为什么TensorBoard经常被用来直观地检查模型训练过程。

## 总结

在本章中，你了解了一些最流行的跟踪模型训练过程的方法。本章介绍了模型检查点的概念，并提供了两种重要的方法来帮助你管理训练期间如何保存模型：要么在每个周期保存模型，要么仅在模型指标得到验证有增量改进时才保存模型。你还了解到，交叉验证中的模型准确率决定了模型何时开始对训练数据过拟合。

你在本章中学到的另一个重要工具是TensorBoard，它可以用来可视化训练过程。TensorBoard通过训练周期呈现基本指标（准确率和损失）趋势的可视化图像。它还允许你检查每一层在整个训练过程中的权重和偏置分布。所有这些技术都很容易通过回调在训练例程中实现。

在下一章中，你将看到如何在TensorFlow中实现分布式训练，它利用高性能计算单元（如GPU）来提供更短的训练时间。

## 第8章
分布式训练

训练一个机器学习模型可能需要很长时间，特别是如果你的训练数据集很大或者你使用单台机器进行训练。即使你有一张GPU卡可用，训练一个复杂的模型（如ResNet50，一个具有50个卷积层的计算机视觉模型，训练用于将物体分类为一千个类别）仍然可能需要数周时间。

减少模型训练时间需要不同的方法。你已经看到了一些可用的选项：例如，在第5章中，你学会了在数据管道中利用数据集。然后还有更强大的加速器，如GPU和TPU（仅在Google Cloud上可用）。

本章将介绍一种不同的训练模型的方法，称为*分布式训练*。分布式训练在设备集群（如CPU、GPU和TPU）上并行运行模型训练过程，以加速训练过程。（在本章中，为了简洁起见，我将把GPU、CPU和TPU等硬件加速器称为*工作节点*或*设备*。）阅读本章后，你将知道如何重构你的单节点训练例程以进行分布式训练。（到目前为止，你在本书中看到的所有示例都是单节点的：也就是说，它们都使用一台只有一个CPU的机器来训练模型。）

在分布式训练中，你的模型由多个独立的进程进行训练。你可以将每个进程视为一个独立的训练任务。每个进程在单独的设备上运行训练例程，使用训练数据的一个子集（称为*分片*）。这意味着每个进程使用不同的训练数据。当每个进程完成一个周期的训练时，它会将结果发送回*主例程*，主例程收集并聚合结果，然后向所有进程发出更新。然后每个进程使用更新后的权重和偏置恢复训练。

在深入实现代码之前，让我们更仔细地看看分布式机器学习模型训练的核心。我们将从数据并行的概念开始。

## 数据并行

关于分布式训练，你需要理解的第一件事是如何处理训练数据。分布式训练中的主流架构称为*数据并行*。在这种架构中，你在每个工作节点上运行相同的模型和计算逻辑。每个工作节点使用与其他工作节点不同的数据分片来计算损失和梯度，然后使用这些梯度更新模型参数。每个单独工作节点中更新后的模型随后用于下一轮计算。这个概念在图8-1中说明。

有两种常用的方法来使用这些梯度更新模型：异步参数服务器和同步全归约。我们将依次介绍每一种。

![](img/65a89c7922a35e12a25eb7e7a4621cca_170_0.png)

图8-1. 数据并行架构（改编自Google I/O 2018视频中的*Distributed TensorFlow training*）

### 异步参数服务器

让我们首先看看*异步参数服务器*方法，如图8-2所示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_170_1.png)

图8-2. 使用异步参数服务器的分布式训练。（改编自Google I/O 2018视频中的*Distributed TensorFlow training*）

图8-2中标记为PS0和PS1的设备是*参数服务器*；这些服务器保存你模型的参数。其他设备被指定为工作节点，如图8-2所示。

工作节点承担了大部分计算任务。每个工作节点从服务器获取参数，计算损失和梯度，然后将梯度发送回参数服务器，参数服务器使用这些梯度来更新模型的参数。每个工作节点独立执行此操作，因此这种方法可以扩展到使用大量工作节点。这里的优势在于，如果训练工作节点被高优先级的生产任务抢占，如果工作节点之间存在不对称性，或者如果一台机器因维护而宕机，这不会损害你的扩展性，因为工作节点之间不需要相互等待。

然而，这种方法有一个缺点：工作节点可能会失去同步。这可能导致在过时的参数值上计算梯度，从而延迟模型收敛，因此延迟训练达到最佳模型。随着硬件加速器的日益普及和流行，这种方法的实现频率低于我们接下来将讨论的同步全归约。

### 同步全归约

随着GPU和TPU等快速硬件加速器的广泛普及，*同步全归约*方法变得更加常见。

在同步全归约架构（如图8-3所示）中，每个工作节点在自己的内存中保存模型参数的副本。没有参数服务器。相反，每个工作节点基于训练样本的一个分片来计算损失和梯度。一旦计算完成，工作节点之间相互通信以传播梯度并更新模型参数。所有工作节点都是同步的，这意味着下一轮计算*仅*在每个工作节点都接收到新的梯度并相应地更新其内存中的模型参数后才开始。

![](img/65a89c7922a35e12a25eb7e7a4621cca_172_0.png)

图 8-3. 使用同步 allreduce 架构的分布式训练（改编自 Google I/O 2018 视频中的 *Distributed TensorFlow training*）

在连接的集群中拥有这些快速设备后，工作节点之间的处理时间差异就不再是问题。因此，与异步参数服务器架构相比，这种方法通常能更快地收敛到最佳模型。

*Allreduce* 是一种跨不同工作节点合并梯度的算法。该算法通过例如求和的方式聚合来自不同工作节点的梯度值，然后将它们复制到不同的工作节点。它的实现可以非常高效，因为它减少了同步梯度所涉及的开销。根据工作节点之间可用的通信类型以及架构的拓扑结构，有许多 allreduce 算法实现可供选择。该算法的一种常见实现，称为 *ring-allreduce*，如图 8-4 所示。

在 ring-allreduce 实现中，每个工作节点将其梯度发送到环上的后继节点，并从前驱节点接收梯度。最终，每个工作节点都会收到合并梯度的副本。Ring-allreduce 最优地利用了网络带宽，因为它同时使用了每个工作节点的上传和下载带宽。无论是在单台机器上使用多个工作节点，还是在少量机器上工作，它都很快。

![](img/65a89c7922a35e12a25eb7e7a4621cca_173_0.png)

现在让我们看看如何在 TensorFlow 中完成所有这些操作。我们将重点介绍如何使用同步 allreduce 架构扩展到多个 GPU。你将看到，为 allreduce 重构你的单节点训练代码是多么容易。这是因为这些高级 API 在幕后为你处理了上述许多数据并行的复杂性和细微差别。

## 使用 tf.distribute.MirroredStrategy 类

实现分布式训练最简单的方法是使用 TensorFlow 提供的 `tf.distribute.MirroredStrategy` 类。（有关 TensorFlow 支持的各种分布式训练策略的详细信息，请参阅 TensorFlow 文档中的“策略类型”）。正如你将看到的，实现这个类只需要对你的源代码进行最小的更改，并且你仍然可以在单节点模式下运行，因此你不必担心向后兼容性。它还会为你处理更新权重和偏置、指标以及模型检查点。此外，你不必担心如何将训练数据分割成每个设备的分片。你不需要编写代码来处理从每个设备检索或更新参数。你也不必担心如何确保跨设备的梯度和损失被正确聚合。分布式策略会为你完成所有这些工作。

我们将简要查看一些代码片段，这些片段展示了在一台机器拥有多个设备的情况下，你需要对训练代码进行的更改：

1.  创建一个处理分布式训练的对象。你可以在源代码的开头这样做：

```
strategy = tf.distribute.MirroredStrategy()
```

策略对象包含一个属性，该属性保存机器中可用设备的数量。你可以使用此命令显示你可以使用多少个 GPU 或 TPU：

```
print('Number of devices: {}'.format(strategy.num_replicas_in_sync))
```

如果你使用的是 GPU 集群，例如通过 Databricks 或云提供商的环境，你将看到你可以访问的 GPU 数量：

```
Number of devices: 2
```

请注意，Google Colab 仅为每个用户提供一个 GPU。

2.  将你的模型定义和损失函数包装在策略作用域中。你只需要确保模型定义和编译，包括你选择的损失函数，都封装在一个特定的作用域中：

```
with strategy.scope():
    model = tf.keras.Sequential([
        ...
    ])
    model.build(...)
    model.compile(
        loss=tf.keras.losses...,
        optimizer=...,
        metrics=...)
```

这些是你需要进行代码更改的仅有的两个地方。

`tf.distribute.MirroredStrategy` 类是幕后的主力。正如你所看到的，我们创建的策略对象知道有多少设备可用。此信息使其能够将训练数据分割成不同的分片，并将每个分片馈送到特定的设备。由于模型架构被包装在此对象的作用域中，它也被保存在每个设备的内存中。这允许每个设备在相同的模型架构上运行训练例程，最小化相同的损失函数，并根据其特定的训练数据分片更新梯度。模型架构和参数在所有设备上被复制，或*镜像*。`MirroredStrategy` 类还在幕后实现了 ring-allreduce 算法，因此你不必担心聚合来自每个设备的所有梯度。

该类了解你的硬件设置及其分布式训练的潜力，因此你无需更改你的 `model.fit` 训练例程或数据摄入方法。保存模型检查点和模型摘要的工作方式与单节点训练相同，正如我们在第 130 页的“模型检查点”中看到的那样。

### 设置分布式训练

要尝试本章中的分布式训练示例，你需要访问多个 GPU 或 TPU。为简单起见，考虑使用提供 GPU 集群的各种商业平台之一，例如 Databricks 和 Paperspace。其他选择包括主要的云供应商，它们提供从托管服务到容器的各种平台。为了简单和易于获取，本章中的示例是在基于云的计算供应商 Databricks 中完成的。它允许你设置一个由 GPU 或 CPU 组成的分布式计算集群，以运行单节点机器无法处理的繁重工作负载。

虽然 Databricks 提供免费的“社区版”，但它不提供对 GPU 集群的访问；为此你需要**创建一个付费账户**。然后你可以将 Databricks 与你选择的云供应商关联，并创建一个具有 **图 8-5** 所示配置的 GPU 集群。我的建议是：一旦完成工作，请下载你的笔记本并删除你创建的集群。

![](img/65a89c7922a35e12a25eb7e7a4621cca_176_0.png)

*图 8-5. 设置 Databricks GPU 集群*

你可能会在 **图 8-5** 中注意到有自动驾驶选项。启用自动缩放选项将根据工作负载自动扩展到更多工作节点。为了节省成本，我还为此集群设置了选项，使其在闲置 120 分钟后终止。（请注意，终止集群*并不*意味着你已将其删除。它仍然存在并继续在你的账户中产生少量费用，直到你删除它。）完成配置后，单击顶部的“创建集群”按钮。完成该过程通常需要大约 10 分钟。

接下来，创建一个笔记本（图 8-6）。

![](img/65a89c7922a35e12a25eb7e7a4621cca_177_0.png)

图 8-6. 在 Databricks 环境中创建笔记本

为你的笔记本命名，确保默认语言设置为 Python，并选择你刚刚创建的集群（图 8-7）。单击“创建”按钮以生成一个空白笔记本。

![](img/65a89c7922a35e12a25eb7e7a4621cca_177_1.png)

图 8-7. 设置你的笔记本

现在确保你的笔记本已连接到 GPU 集群（图 8-8）。

![](img/65a89c7922a35e12a25eb7e7a4621cca_178_0.png)

图 8-8. 将你的笔记本连接到活动集群

现在继续并启动 GPU 集群。然后转到“库”选项卡并单击“安装新库”按钮，如图 8-9 所示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_178_1.png)

图 8-9. 在 Databricks 集群中安装库

当“安装库”提示出现时（图 8-10），选择 PyPI 作为库源，并在“包”字段中键入 **tensorflow-datasets**，然后单击“安装”按钮。

完成此操作后，你将能够使用 TensorFlow 的数据集 API 来完成本章中的示例。在下一节中，你将看到如何使用 Databricks 笔记本尝试使用你刚刚创建的 GPU 集群进行分布式训练。

### 使用带有 `tf.distribute.MirroredStrategy` 的 GPU 集群

在第 7 章中，你使用了 CIFAR-10 图像数据集，通过单节点训练构建了一个图像分类器。在这个示例中，你将改用分布式训练方法来训练一个分类器。

和往常一样，你需要做的第一件事是导入必要的库：

```python
import tensorflow as tf
from tensorflow.keras import datasets, layers, models
import numpy as np
import os
from datetime import datetime
```

现在是创建一个 `MirroredStrategy` 对象来处理分布式训练的好时机：

```python
strategy = tf.distribute.MirroredStrategy()
```

你的输出应该类似于这样：

```
INFO:tensorflow:Using MirroredStrategy with devices
('/job:localhost/replica:0/task:0/device:GPU:0',
'/job:localhost/replica:0/task:0/device:GPU:1')
```

这表明有两个 GPU。你可以像之前那样，用以下语句来确认：

```python
print('Number of devices: {}'.format(
    strategy.num_replicas_in_sync))
Number of devices: 2
```

现在加载训练数据，并将每个图像的像素值范围归一化到 0 和 1 之间：

```python
(train_images, train_labels), (test_images, test_labels) = \
    datasets.cifar10.load_data()
# Normalize pixel values to be between 0 and 1
train_images, test_images = train_images / 255.0, \
    test_images / 255.0
```

你可以在一个列表中定义纯文本标签：

```python
# Plain-text name in alphabetical order. See
# https://www.cs.toronto.edu/~kriz/cifar.html
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
               'deer', 'dog', 'frog', 'horse', 'ship', 'truck']
```

这些来自 **CIFAR-10 数据集** 的纯文本标签是按字母顺序排列的：“airplane” 对应 `train_labels` 中的值 0，而 “truck” 对应 9。

由于 `test_images` 有一个单独的分区，我们提取 `test_images` 中的前 500 张图像用作验证图像，其余的用于测试。此外，为了更高效地使用计算资源，将这些图像和标签从其原生的 NumPy 数组格式转换为数据集格式：

```python
validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500],
     test_labels[:500]))

test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:],
     test_labels[500:]))

train_dataset = tf.data.Dataset.from_tensor_slices(
    (train_images,
     train_labels))
```

执行这些命令后，你将拥有所有格式为训练数据集、验证数据集和测试数据集的图像。

了解数据集的大小会很有帮助。要找出 TensorFlow 数据集的样本大小，可以将其转换为列表，然后使用 `len` 函数找到列表的长度：

```python
train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)

validation_dataset_size = len(list(validation_dataset.as_numpy_iterator()))
print('Validation data sample size: ', validation_dataset_size)

test_dataset_size = len(list(test_dataset.as_numpy_iterator()))
print('Test data sample size: ', test_dataset_size)
```

你可以预期得到以下结果：

```
Training data sample size:  50000
Validation data sample size:  500
Test data sample size:  9500
```

接下来，对三个数据集进行打乱和批处理：

```python
TRAIN_BATCH_SIZE = 128
train_dataset = train_dataset.shuffle(50000).batch(TRAIN_BATCH_SIZE, drop_remainder=True)

validation_dataset = validation_dataset.batch(validation_dataset_size)
test_dataset = test_dataset.batch(test_dataset_size)
```

请注意，`train_dataset` 将被分成多个批次，每个批次包含 `TRAIN_BATCH_SIZE` 个样本。在训练过程中，每个训练批次都会被馈送到模型，以实现对权重和偏置的增量更新。验证和测试不需要创建多个批次：它们将作为一个批次使用，仅用于指标记录和测试。

接下来，指定权重更新和验证的频率：

```python
STEPS_PER_EPOCH = train_dataset_size // TRAIN_BATCH_SIZE
VALIDATION_STEPS = 1
```

前面的代码意味着，在模型处理了 `STEPS_PER_EPOCH` 个批次的训练数据后，就该用验证数据集（作为一个批次）对其进行测试了。

现在你需要将模型定义、模型编译和损失函数包装在策略作用域内：

```python
with strategy.scope():
    model = tf.keras.Sequential([
        tf.keras.layers.Conv2D(32, kernel_size=(3, 3),
                               activation='relu', name = 'conv_1',
                               kernel_initializer='glorot_uniform',
                               padding='same', input_shape = (32,32,3)),
        tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
        tf.keras.layers.Conv2D(64, kernel_size=(3, 3),
                               activation='relu', name = 'conv_2',
                               kernel_initializer='glorot_uniform', padding='same'),
        tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
        tf.keras.layers.Flatten(name = 'flat_1'),
        tf.keras.layers.Dense(256, activation='relu',
                              kernel_initializer='glorot_uniform', name = 'dense_64'),
        tf.keras.layers.Dense(10, activation='softmax',
                              name = 'custom_class')
    ])
    model.build([None, 32, 32, 3])

    model.compile(
        loss=tf.keras.losses.SparseCategoricalCrossentropy(
            from_logits=True),
        optimizer='adam',
        metrics=['accuracy'])
```

其余部分与你在第 7 章中所做的相同。你可以定义目录名模式，以便在训练过程中对模型进行检查点保存：

```python
MODEL_NAME = 'myCIFAR10-{}'.format(datetime.now().strftime(
    "%Y%m%d-%H%M%S"))

checkpoint_dir = './' + MODEL_NAME
checkpoint_prefix = os.path.join(checkpoint_dir, "ckpt-{epoch}")
print(checkpoint_prefix)
```

前面的命令指定的目录路径类似于 `./ myCIFAR10-20210302-014804/ckpt-{epoch}`。

一旦定义了检查点目录，只需将其定义传递给 `ModelCheckpoint` 即可。为简单起见，我们只在某个训练轮次使模型在验证数据上的准确率优于前一个轮次时才保存检查点：

```python
myCheckPoint = tf.keras.callbacks.ModelCheckpoint(
    filepath=checkpoint_prefix,
    monitor='val_accuracy',
    mode='max',
    save_weights_only=True,
    save_best_only = True)
```

然后将定义包装在一个列表中：

```python
myCallbacks = [
    myCheckPoint
]
```

现在，就像你在本书其他示例中所做的那样，使用 `fit` 函数启动训练过程：

```python
hist = model.fit(
    train_dataset,
    epochs=12,
    steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS,
    callbacks=myCallbacks).history
```

在前面的命令中，`hist` 对象以 Python 字典格式包含有关训练结果的信息。此字典中感兴趣的属性是 `val_accuracy` 项：

```python
hist['val_accuracy']
```

这将显示从第一个到最后一个训练轮次的验证准确率。从这个列表中，我们可以确定在验证数据上得分最高的轮次。那就是你想要用于评分的模型：

```python
max_value = max(hist['val_accuracy'])
max_index = hist['val_accuracy'].index(max_value)
print('Best epoch: ', max_index + 1)
```

由于你设置检查点保存的是最佳模型而不是每个轮次，一个更简单的替代方法是加载最新的轮次：

```python
tf.train.latest_checkpoint(checkpoint_dir)
```

这将给你 `checkpoint_dir` 下的最新检查点。使用该检查点的权重加载模型：

```python
model.load_weights(tf.train.latest_checkpoint(checkpoint_dir))
```

使用加载了最佳权重的模型对测试数据进行评分：

```python
eval_loss, eval_acc = model.evaluate(test_dataset)
print('Eval loss: {}, Eval Accuracy: {}'.format(eval_loss, eval_acc))
```

典型结果如下所示：

```
1/1 [==============================] - 0s 726us/step
loss: 1.7533
accuracy: 0.7069
Eval loss: 1.753335952758789,
Eval Accuracy: 0.706947386264801
```

## 总结

你所看到的是开始使用分布式 TensorFlow 模型训练的最简单方法。你学习了如何从商业供应商的平台创建 GPU 集群，以及如何将你的单节点训练代码重构为分布式训练过程。此外，你还了解了分布式机器学习的要点及其不同的系统架构。

在下一节中，你将学习另一种实现分布式训练的方法。你将使用一个名为 Horovod 的开源库，它由 Uber 创建，其核心也利用了环形归约算法。虽然这个库需要更多的重构，但如果你想比较训练时间差异，它可能为你提供另一种选择。

## Horovod API

在上一节中，你学习了 allreduce 的工作原理。你还看到了 `tf.distribute` API 如何在幕后自动为你处理分布式训练的各个方面，因此你所要做的就是创建一个分布式训练对象并包装训练

### 实现 Horovod API 的代码模式

在展示在 Databricks 中运行 Horovod 的完整源代码之前，我们先看看如何运行 Horovod 训练任务。在 Databricks 中使用 Horovod 运行分布式训练的通用模式如下：

```
from sparkdl import HorovodRunner
hr = HorovodRunner(np=2)
hr.run(train_hvd, checkpoint_path=CHECKPOINT_PATH,
learning_rate=LEARNING_RATE)
```

在 Databricks 中，你需要按照上述模式运行 Horovod 分布式训练。基本上，你需要创建一个名为 `hr` 的 `HorovodRunner` 对象，该对象分配两个 GPU。然后，该对象执行一个 `run` 函数，该函数将 `train_hvd` 函数分发到每个 GPU。`train_hvd` 函数负责在每个 GPU 上执行数据加载和训练例程。此外，`checkpoint_path` 用于在每个训练周期保存模型，而 `learning_rate` 用于训练过程的反向传播步骤。

随着训练在每个周期的推进，模型权重和偏置会在排名为 0 的 GPU 上进行聚合、更新和存储。`learning_rate` 是另一个由 Databricks 驱动程序指定并传播到每个 GPU 的参数。不过，在使用上述模式之前，你需要组织和实现几个函数，接下来我们将逐一介绍。

#### 封装模型架构

Databricks 主驱动程序的任务是将训练数据和模型架构蓝图分发到每个 GPU。因此，你需要将模型架构包装在一个函数中。当执行 `hr.run` 时，`train_hvd` 函数会在每个 GPU 上执行。在 `train_hvd` 中，会调用一个模型架构包装函数，例如：

```
def get_model(num_classes):
    from tensorflow.keras import models
    from tensorflow.keras import layers

    model = tf.keras.Sequential([
        tf.keras.layers.Conv2D(32,
            kernel_size=(3, 3),
            activation='relu',
            name = 'conv_1',
            kernel_initializer='glorot_uniform',
            padding='same',
            input_shape = (32,32,3)),
        tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
        tf.keras.layers.Conv2D(64,
            kernel_size=(3, 3),
            activation='relu',
            name = 'conv_2',
            kernel_initializer='glorot_uniform',
            padding='same'),
        tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
        tf.keras.layers.Flatten(name = 'flat_1'),
        tf.keras.layers.Dense(256,
            activation='relu',
            kernel_initializer='glorot_uniform',
            name = 'dense_64'),
        tf.keras.layers.Dense(num_classes,
            activation='softmax',
            name = 'custom_class')
    ])
    model.build([None, 32, 32, 3])
    return model
```

如你所见，这与你在上一节中使用的模型架构相同，只是它被包装成了一个函数。该函数将模型对象返回给每个 GPU 上的执行过程。

#### 封装数据分离和分片过程

为确保每个 GPU 接收到训练数据的一个分片，你还需要将数据处理步骤包装成一个函数，该函数可以像模型架构一样传递给每个 GPU。

例如，我们使用相同的数据集 CIFAR-10 来说明如何确保每个 GPU 获得不同的训练数据分片。请看以下函数：

```
def get_dataset(num_classes, rank=0, size=1):
    from tensorflow.keras import backend as K
    from tensorflow.keras import datasets, layers, models
    from tensorflow.keras.models import Sequential
    import tensorflow as tf
    from tensorflow import keras
    import horovod.tensorflow.keras as hvd
    import numpy as np

    (train_images, train_labels), (test_images, test_labels) = \
        datasets.cifar10.load_data()

    #50000 train samples, 10000 test samples.
    train_images = train_images[rank::size]
    train_labels = train_labels[rank::size]

    test_images = test_images[rank::size]
    test_labels = test_labels[rank::size]

    # Normalize pixel values to be between 0 and 1
    train_images, test_images = train_images / 255.0, \
        test_images / 255.0

    return train_images, train_labels, test_images, test_labels
```

注意函数签名中的输入参数 `rank` 和 `size`。`rank` 默认值为 0，`size` 默认值为 1，因此与单节点训练兼容。在使用多个 GPU 的分布式训练中，每个 GPU 会将 `hvd.rank` 和 `hvd.size` 作为输入传递给此函数。由于每个 GPU 的身份通过双冒号 (`::`) 表示法由 `hvd.rank` 表示，因此图像和标签会根据从一个记录到下一个记录需要跳过的步数进行切片和分片。因此，此函数返回的数组——`train_images`、`train_labels`、`test_images` 和 `test_labels`——对于每个 GPU 来说是不同的，具体取决于其 `hvd.rank`。（关于 NumPy 数组跳过和切片的详细解释，请参阅 [此 Colab 笔记本](https://colab.research.google.com/)。）

#### 工作节点间的参数同步

在开始训练之前，初始化并同步所有工作节点（设备）的权重和偏置的初始状态非常重要。这通过一个回调函数完成：

```
hvd.callbacks.BroadcastGlobalVariablesCallback(0)
```

这有效地将变量状态从排名为 0 的 GPU 广播到所有其他 GPU。

所有工作节点的误差指标需要在每个训练步骤之间进行平均。这通过另一个回调函数完成：

```
hvd.callbacks.MetricAverageCallback()
```

这也会在训练期间传递到回调列表中。

最好在早期使用较低的学习率，然后在例如前五个周期之后切换到首选的学习率，你可以通过以下代码指定预热周期数来实现：

```
hvd.callbacks.LearningRateWarmupCallback(warmup_epochs=5)
```

此外，当模型指标停止改善时，包含一种在训练期间降低学习率的方法：

```
tf.keras.callbacks.ReduceLROnPlateau(patience=10, factor = 0.2)
```

在此示例中，如果模型指标在 10 个周期后没有改善，你将开始以 0.2 的因子降低学习率。

为了简化，我建议将所有这些回调函数组合成一个列表：

```
callbacks = [
    hvd.callbacks.BroadcastGlobalVariablesCallback(0),
    hvd.callbacks.MetricAverageCallback(),
    hvd.callbacks.LearningRateWarmupCallback(warmup_epochs=5,
                                            verbose=1),
    tf.keras.callbacks.ReduceLROnPlateau(patience=10, verbose=1)
]
```

#### 模型检查点作为回调函数

如前所述，当所有工作节点完成一个训练周期后，模型参数会作为检查点保存在排名为0的工作节点中。这通过以下代码片段实现：

```
if hvd.rank() == 0:
    callbacks.append(keras.callbacks.ModelCheckpoint(
        filepath=checkpoint_path,
        monitor='val_accuracy',
        mode='max',
        save_best_only = True
    ))
```

这样做是为了防止工作节点之间发生冲突，确保在模型性能和验证指标方面只有一个权威版本。如前面的代码所示，当`save_best_only`设置为`True`时，只有当该周期的验证指标优于前一个周期时，才会保存模型和训练参数。因此，并非所有周期都会保存模型，你可以确信最新的检查点就是最佳模型。

#### 用于梯度聚合的分布式优化器

梯度计算也是分布式的，因为每个工作节点执行自己的训练流程并单独计算梯度。你需要聚合然后平均来自不同工作节点的所有梯度，然后将平均值应用于所有工作节点以进行下一步训练。这通过以下代码片段完成：

```
optimizer = tf.keras.optimizers.Adadelta(
    lr=learning_rate * hvd.size())
optimizer = hvd.DistributedOptimizer(optimizer)
```

这里，`hvd.DistributedOptimizer`将单节点优化器的签名封装在Horovod的作用域内。

### 使用Horovod API进行分布式训练

现在让我们看看在Databricks中使用Horovod API进行分布式训练的完整实现。此实现使用了与“使用`tf.distribute.MirroredStrategy`类”（第158页）中相同的数据集（CIFAR-10）和模型架构：

```
import tensorflow as tf
import horovod.tensorflow.keras as hvd
import os
import time

def get_dataset(num_classes, rank=0, size=1):
    from tensorflow.keras import backend as K
    from tensorflow.keras import datasets, layers, models
    from tensorflow.keras.models import Sequential
    import tensorflow as tf
    from tensorflow import keras
    import horovod.tensorflow.keras as hvd
    import numpy as np

    (train_images, train_labels), (test_images, test_labels) = \
        datasets.cifar10.load_data()
    #50000 train samples, 10000 test samples.
    train_images = train_images[rank::size]
    train_labels = train_labels[rank::size]

    test_images = test_images[rank::size]
    test_labels = test_labels[rank::size]

    # Normalize pixel values to be between 0 and 1
    train_images, test_images = train_images / 255.0, \
        test_images / 255.0

    return train_images, train_labels, test_images, test_labels
```

前面的代码将在每个工作节点上执行。每个工作节点接收自己的`train_images`、`train_labels`、`test_images`和`test_labels`。

以下代码是一个封装模型架构的函数；它将被构建到每个工作节点中：

```
def get_model(num_classes):
    from tensorflow.keras import models
    from tensorflow.keras import layers
    model = tf.keras.Sequential([
        tf.keras.layers.Conv2D(32,
            kernel_size=(3, 3),
            activation='relu',
            name = 'conv_1',
            kernel_initializer='glorot_uniform',
            padding='same',
            input_shape = (32,32,3)),
        tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
        tf.keras.layers.Conv2D(64, kernel_size=(3, 3),
            activation='relu',
            name = 'conv_2',
            kernel_initializer='glorot_uniform',
            padding='same'),
        tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
        tf.keras.layers.Flatten(name = 'flat_1'),
        tf.keras.layers.Dense(256, activation='relu',
            kernel_initializer='glorot_uniform',
            name = 'dense_64'),
        tf.keras.layers.Dense(num_classes,
            activation='softmax',
            name = 'custom_class')
    ])
    model.build([None, 32, 32, 3])
    return model
```

接下来是主训练函数`train_hvd`，它调用刚刚展示的两个函数。这个函数相当长，所以我将分块解释它。

在`train_hvd`内部，创建一个Horovod对象并使用命令`hvd.init`进行初始化。此函数接受`checkpoint_path`和`learning_rate`作为输入，用于分布式训练流程，以便在每个周期存储模型并在反向传播过程中设置梯度下降的速率。首先，导入所有库：

```
def train_hvd(checkpoint_path, learning_rate=1.0):

    # Import tensorflow modules to each worker
    from tensorflow.keras import backend as K
    from tensorflow.keras.models import Sequential
    import tensorflow as tf
    from tensorflow import keras
    import horovod.tensorflow.keras as hvd
    import numpy as np
```

然后你创建并初始化一个Horovod对象，并使用它来访问工作节点的配置，以便稍后可以正确地分片数据：

```
    # Initialize Horovod
    hvd.init()

    # Pin GPU to be used to process local rank (one GPU per process)
    # These steps are skipped on a CPU cluster
    gpus = tf.config.experimental.list_physical_devices('GPU')
    for gpu in gpus:
        tf.config.experimental.set_memory_growth(gpu, True)
    if gpus:
        tf.config.experimental.set_visible_devices(
            gpus[hvd.local_rank()], 'GPU')

    print(' Horovod size (processes): ', hvd.size())
```

现在你已经创建了`hvd`对象，使用它向`get_dataset`函数提供工作节点标识（`hvd.rank`）和并行进程数（`hvd.size`），该函数将返回分片后的训练和验证数据。

一旦你有了这些分片，将它们转换为数据集，这样你就可以流式传输训练数据，就像你在“使用带有`tf.distribute.MirroredStrategy`的GPU集群”（第164页）中所做的那样：

```
    # Call the get_dataset function you created, this time with the
    # Horovod rank and size
    num_classes = 10
    train_images, train_labels, test_images, test_labels = get_dataset(
        num_classes, hvd.rank(), hvd.size())

    validation_dataset = tf.data.Dataset.from_tensor_slices(
        (test_images, test_labels))
    train_dataset = tf.data.Dataset.from_tensor_slices(
        (train_images, train_labels))
```

对训练和验证数据集进行洗牌和批处理：

```
    NUM_CLASSES = len(np.unique(train_labels))
    BUFFER_SIZE = 10000
    BATCH_SIZE_PER_REPLICA = 64
    validation_dataset_size = len(test_labels)
    BATCH_SIZE = BATCH_SIZE_PER_REPLICA * hvd.size()
    train_dataset = train_dataset.repeat().shuffle(BUFFER_SIZE).\
        batch(BATCH_SIZE)
    validation_dataset = validation_dataset.\
        repeat().shuffle(BUFFER_SIZE).\
        batch(BATCH_SIZE, drop_remainder = True)

    train_dataset_size = len(train_labels)

    print('Training data sample size: ', train_dataset_size)

    validation_dataset_size = len(test_labels)
    print('Validation data sample size: ', validation_dataset_size)
```

现在定义批处理大小、训练步数和训练周期：

```
    TRAIN_DATASET_SIZE = len(train_labels)
    STEPS_PER_EPOCH = TRAIN_DATASET_SIZE // BATCH_SIZE_PER_REPLICA
    VALIDATION_STEPS = validation_dataset_size // \
        BATCH_SIZE_PER_REPLICA
    EPOCHS = 20
```

使用`get_model`函数创建一个模型，设置优化器，指定学习率，然后使用适合此分类任务的损失函数编译模型。注意，优化器被`DistributedOptimizer`封装以用于分布式训练：

```
    model = get_model(10)

    # Adjust learning rate based on number of GPUs
    optimizer = tf.keras.optimizers.Adadelta(
            lr=learning_rate * hvd.size())

    # Use the Horovod Distributed Optimizer
    optimizer = hvd.DistributedOptimizer(optimizer)

    model.compile(optimizer=optimizer,
            loss=tf.keras.losses.SparseCategoricalCrossentropy(
                from_logits=True),
            metrics=['accuracy'])
```

在这里，你将创建一个回调列表，用于跨工作节点同步变量、聚合和平均梯度以进行同步更新，以及根据周期或训练性能调整学习率：

```
    # Create a callback to broadcast the initial variable states from
    # rank 0 to all other processes.
    # This is required to ensure consistent initialization of all
```

# 当训练以随机权重启动或从检查点恢复时的工作者。
callbacks = [
    hvd.callbacks.BroadcastGlobalVariablesCallback(0),
    hvd.callbacks.MetricAverageCallback(),
    hvd.callbacks.LearningRateWarmupCallback(warmup_epochs=5,
                                            verbose=1),
    tf.keras.callbacks.ReduceLROnPlateau(patience=10,
                                         verbose=1)
]

最后，这是每个周期保存模型检查点的回调。此回调仅在排名为0的工作者（`hvd.rank() == 0`）上执行：

```python
# Save checkpoints only on worker 0 to prevent conflicts between
# workers
if hvd.rank() == 0:
    callbacks.append(keras.callbacks.ModelCheckpoint(
        filepath=checkpoint_path,
        monitor='val_accuracy',
        mode='max',
        save_best_only = True
    ))
```

现在是最终的拟合函数，它将启动模型训练流程：

```python
model.fit(train_dataset,
          batch_size=BATCH_SIZE,
          epochs=EPOCHS,
          steps_per_epoch=STEPS_PER_EPOCH,
          callbacks=callbacks,
          validation_data=validation_dataset,
          validation_steps=VALIDATION_STEPS,
          verbose=1)
print('DISTRIBUTED TRAINING DONE')
```

至此，`train_hvd`函数介绍完毕。

在你的Databricks笔记本的下一个单元格中，为每个训练周期指定一个检查点目录：

```python
# Create directory
checkpoint_dir = '/dbfs/ml/CIFAR10DistributedDemo/train/{}/'.
format(time.time())
os.makedirs(checkpoint_dir)
print(checkpoint_dir)
```

`checkpoint_dir`将类似于`/dbfs/ml/CIFAR10DistributedDemo/train/1615074200.2146788/`。

在下一个单元格中，继续启动分布式训练流程：

```python
from sparkdl import HorovodRunner

checkpoint_path = checkpoint_dir + '/checkpoint-{epoch}.ckpt'
learning_rate = 0.1
hr = HorovodRunner(np=2)
hr.run(train_hvd, checkpoint_path=checkpoint_path,
        learning_rate=learning_rate)
```

在运行器定义`HorovodRunner(np=2)`中，进程数被指定为每个设置两个（参见第160页的“设置分布式训练”），这将设置两个Standard_NC12工作者GPU。

一旦训练流程完成，使用以下命令查看检查点目录：

```bash
ls -lrt /dbfs/ml/CIFAR10DistributedDemo/train/1615074200.2146788/
```

你应该会看到类似这样的内容：

```
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-9.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-8.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-7.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-6.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-5.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-4.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-3.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-2.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-20.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-1.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-19.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-17.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-16.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-15.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-14.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-13.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-11.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-10.ckpt/
```

如果模型在之前的周期中没有改进，一些检查点会被跳过。最新的检查点代表具有最佳验证指标的模型。

## 总结

在本章中，你学习了在多工作者环境中进行分布式模型训练所需的条件。使用数据并行框架，分布式训练有两种主要模式：异步参数服务器和同步全归约。如今，同步全归约因其高性能加速器的普遍可用性而更受欢迎。

你学习了如何使用Databricks GPU集群执行两种类型的同步全归约API：TensorFlow自己的`tf.distribute` API和Uber的Horovod API。TensorFlow选项提供了最优雅和便捷的使用方式，并且需要最少的代码重构，而Horovod API要求用户手动处理数据分片、分发管道、梯度聚合和平均以及模型检查点。两种选项都通过确保每个工作者执行自己的训练，然后在每个训练步骤结束时在所有工作者之间同步且一致地更新梯度来执行分布式训练。这是分布式训练的标志。

恭喜——通过学习本章，你学会了如何使用云中的GPU集群，通过分布式数据管道和分布式训练流程来训练深度学习模型。在下一章中，你将学习如何提供TensorFlow模型进行推理。

# 第9章
## 提供TensorFlow模型

如果你一直在按顺序阅读本书的章节，你现在对如何处理数据工程管道、构建模型、启动训练流程、在每个周期检查模型甚至对测试数据进行评分有了很多了解。在到目前为止的所有示例中，这些任务大多为了教学目的而被包装在一起。然而，在本章中，你将学习更多关于如何根据模型保存的格式来提供TensorFlow模型的知识。

本章与前几章的另一个重要区别是，你将学习处理测试数据的数据工程的编码模式。之前，你看到测试数据和训练数据在相同的运行时进行转换。但是，作为机器学习工程师，你还必须考虑模型部署的场景。

想象一下，你的模型已加载到Python运行时中并准备就绪。你有一批样本或一个样本。你需要对输入数据做什么，以便模型能够接受它并返回预测？换句话说：你有一个模型和原始测试数据；你如何实现转换原始数据的逻辑？在本章中，你将通过几个示例学习如何提供模型。

## 模型序列化

TensorFlow模型可以保存为两种不同的原生格式（没有任何优化）：HDF5（h5）或protobuf（pb）。这两种格式都是Python和其他编程语言中用于持久化对象或数据结构的标准数据序列化（保存）格式；它们并非特定于TensorFlow甚至ML模型。在TensorFlow 2.0之前，pb是唯一可用的原生格式。随着TensorFlow 2.0的推出，Keras API成为事实上的高级API，h5已成为pb的替代方案。

如今，这两种格式都可能用于部署，尤其是在各种公共云提供商中。这是因为每个云提供商现在都有自己的API来包装模型。只要模型保存在你的工作区中，你就可以通过Web服务（如RESTful（表述性状态转移）API）访问它，这些API利用HTTP方法在网络上发出请求。因此，无论格式如何，你的模型都已准备好通过客户端程序的RESTful API调用提供服务。

让我们从上一章中你使用CIFAR-10数据构建的图像分类模型开始。如果你还没有完成那一章，请使用以下代码片段快速构建和训练一个图像分类器。（顺便说一句，这里的代码是在Google Colab中使用一个GPU开发的。）

首先导入所有必要的库：

```python
import tensorflow as tf
from tensorflow.keras import datasets, layers, models
import numpy as np
import matplotlib.pyplot as plt
import os
from datetime import datetime
```

加载并归一化图像：

```python
(train_images, train_labels), (test_images, test_labels) =
datasets.cifar10.load_data()

train_images, test_images = train_images / 255.0,
test_images / 255.0
```

定义你的图像标签：

```
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
              'deer', 'dog', 'frog', 'horse', 'ship', 'truck']
```

将原始图像转换为数据集。由于测试图像的分区是可用的，以下代码将该分区中的前500张图像分离出来，作为每个训练周期结束时使用的验证数据集，并将其余部分保留为测试数据集。所有训练图像都被转换为训练数据集：

```
validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500], test_labels[:500]))

test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:], test_labels[500:]))

train_dataset = tf.data.Dataset.from_tensor_slices(
    (train_images, train_labels))
```

为了确保你知道每个数据集的样本大小，遍历它们并显示样本大小：

```
train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)

validation_dataset_size = len(list(validation_dataset.
    as_numpy_iterator()))
print('Validation data sample size: ', validation_dataset_size)

test_dataset_size = len(list(test_dataset.as_numpy_iterator()))
print('Test data sample size: ', test_dataset_size)
```

你应该看到以下输出：

```
Training data sample size:  50000
Validation data sample size:  500
Test data sample size:  9500
```

定义一个用于分布式训练的分发策略：

```
strategy = tf.distribute.MirroredStrategy()
print('Number of devices: {}'.format(
    strategy.num_replicas_in_sync))
```

你应该看到一个可用的GPU：

```
Number of devices: 1
```

现在设置训练的批处理大小：

```
BUFFER_SIZE = 10000
BATCH_SIZE_PER_REPLICA = 64
BATCH_SIZE = BATCH_SIZE_PER_REPLICA * strategy.num_replicas_in_sync
```

将批处理应用于每个数据集，并在使用验证数据评估模型准确率之前，计算每个训练周期的批次数：

```
train_dataset = train_dataset.repeat().shuffle(BUFFER_SIZE).batch(
    BATCH_SIZE)

validation_dataset = validation_dataset.shuffle(BUFFER_SIZE).batch(
    validation_dataset_size)

test_dataset = test_dataset.batch(test_dataset_size)

STEPS_PER_EPOCH = train_dataset_size // BATCH_SIZE_PER_REPLICA
VALIDATION_STEPS = 1
```

创建一个名为 `build_model` 的函数来定义模型架构，并在分布式训练策略范围内，使用分类损失函数、优化器和指标进行编译：

```
def build_model():
    with strategy.scope():
        model = tf.keras.Sequential([
            tf.keras.layers.Conv2D(32, kernel_size=(3, 3),
                activation='relu',
                name = 'conv_1',
                kernel_initializer='glorot_uniform',
                padding='same',
                input_shape = (32,32,3)),
            tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
            tf.keras.layers.Conv2D(64, kernel_size=(3, 3),
                activation='relu',
                name = 'conv_2',
                kernel_initializer='glorot_uniform',
                padding='same'),
            tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
            tf.keras.layers.Flatten(name = 'flat_1'),
            tf.keras.layers.Dense(256, activation='relu',
                kernel_initializer='glorot_uniform', name = 'dense_64'),
            tf.keras.layers.Dense(10, activation='softmax',
                name = 'custom_class')
        ])

        model.build([None, 32, 32, 3])

        model.compile(
            loss=tf.keras.losses.SparseCategoricalCrossentropy(
                from_logits=True),
            optimizer=tf.keras.optimizers.Adam(),
            metrics=['accuracy'])
        return model
```

现在通过调用 `build_model` 创建一个模型实例：

```
model = build_model()
```

定义一个用于文件路径和保存模型检查点的别名：

```
MODEL_NAME = 'myCIFAR10-{}'.format(datetime.now().strftime(
    "%Y%m%d-%H%M%S"))
```

使用打印语句显示模型名称格式：

```
print(MODEL_NAME)
myCIFAR10-20210319-214456
```

现在设置你的检查点目录：

```
checkpoint_dir = './' + MODEL_NAME
checkpoint_prefix = os.path.join(checkpoint_dir,
    "ckpt-{epoch}")
print(checkpoint_prefix)
```

检查点目录将被设置为具有以下模式的目录：

```
./myCIFAR10-20210319-214456/ckpt-{epoch}
```

在你当前的目录级别，你会看到一个 *myCIFAR10-20210319-214456* 目录，其中包含以 *ckpt-{epoch}* 为前缀的权重文件，其中 *{epoch}* 是周期数。

接下来，定义一个检查点对象。让我们仅在模型在验证数据上的性能比上一个周期有所改进时，才在周期结束时保存模型权重。将权重保存在同一个目录（*myCIFAR10-20210319-214456*）中，这样最新保存的检查点权重就来自最佳周期。这节省了时间，因为你不需要确定哪个周期呈现了最佳模型。确保 *save_weights_only* 和 *save_best_only* 都设置为 True：

```
myCheckPoint = tf.keras.callbacks.ModelCheckpoint(
    filepath=checkpoint_prefix,
    monitor='val_accuracy',
    mode='max',
    save_weights_only = True,
    save_best_only = True
    )
```

现在，按照 `fit` 函数的要求，将前面的检查点定义传递到一个列表中：

```
myCallbacks = [
myCheckPoint
]
```

并启动训练过程：

```
model.fit(
    train_dataset,
    epochs=30,
    steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS,
    callbacks=myCallbacks)
```

在整个训练过程中，你可以检查输出。你可能会看到类似这样的内容：

```
Epoch 7/30
781/781 [==============================] - 4s 6ms/step
loss: 0.0202 - accuracy: 0.9972 - val_loss: 10.5573
val_accuracy: 0.6900
Epoch 8/30
781/781 [==============================] - 4s 6ms/step
loss: 0.0217 - accuracy: 0.9967 - val_loss: 10.4517
val_accuracy: 0.7000
Epoch 9/30
781/781 [==============================] - 5s 6ms/step
loss: 0.0203 - accuracy: 0.9971 - val_loss: 10.4553
val_accuracy: 0.7080
Epoch 10/30
781/781 [==============================] - 5s 6ms/step
loss: 0.0232 - accuracy: 0.9966 - val_loss: 11.3774
val_accuracy: 0.6600
...
Epoch 30/30
781/781 [==============================] - 5s 6ms/step
loss: 0.0221 - accuracy: 0.9971 - val_loss: 11.9106
val_accuracy: 0.6680
<tensorflow.python.keras.callbacks.History at 0x7fd447ce9a50>
```

在这个例子中，最高的验证准确率出现在第9个周期，此时 `val_accuracy` 为 0.7080。

检查检查点目录：

```
!ls -lrt {checkpoint_dir}
```

你将看到其内容：

```
total 87896
-rw-r--r-- 1 root root 12852661 Mar 19 21:45 ckpt-1.data-00000-of-00001
-rw-r--r-- 1 root root     2086 Mar 19 21:45 ckpt-1.index
-rw-r--r-- 1 root root 12852661 Mar 19 21:45 ckpt-2.data-00000-of-00001
-rw-r--r-- 1 root root     2086 Mar 19 21:45 ckpt-2.index
-rw-r--r-- 1 root root 12852661 Mar 19 21:45 ckpt-3.data-00000-of-00001
-rw-r--r-- 1 root root     2086 Mar 19 21:45 ckpt-3.index
-rw-r--r-- 1 root root 12852661 Mar 19 21:45 ckpt-4.data-00000-of-00001
-rw-r--r-- 1 root root     2086 Mar 19 21:45 ckpt-4.index
-rw-r--r-- 1 root root 12852661 Mar 19 21:46 ckpt-7.data-00000-of-00001
-rw-r--r-- 1 root root     2086 Mar 19 21:46 ckpt-7.index
-rw-r--r-- 1 root root 12852661 Mar 19 21:46 ckpt-8.data-00000-of-00001
-rw-r--r-- 1 root root     2086 Mar 19 21:46 ckpt-8.index
-rw-r--r-- 1 root root 12852661 Mar 19 21:46 ckpt-9.data-00000-of-00001
-rw-r--r-- 1 root root     2086 Mar 19 21:46 ckpt-9.index
-rw-r--r-- 1 root root       69 Mar 19 21:46 checkpoint
```

由于 `myCheckpoint` 对象的 `save_best_only` 和 `save_weights_only` 都设置为 True，最后一个权重是 `ckpt-9.data-00000-of-00001`。

要以编程方式从单个目录中所有保存的权重文件中定位最后一个权重文件，你可以使用 `tf.train` API 中的 `latest_checkpoint` 函数。运行以下命令：

```
tf.train.latest_checkpoint(checkpoint_dir)
```

这是预期的输出：

```
./myCIFAR10-20210319-214456/ckpt-9
```

这标识了最后一个权重文件的前缀。然后你可以将最佳权重加载到模型中：

```
model.load_weights(tf.train.latest_checkpoint(checkpoint_dir))
```

现在你拥有了最佳模型，它可以保存为 h5 或 pb 格式。我们先来看 h5 格式。

### 将模型保存为 h5 格式

高级 tf.keras API 使用 `save` 函数将模型保存为 h5 格式：

```
KERAS_MODEL_PATH = "/models/HDF5/tfkeras_cifar10.h5"
model.save(KERAS_MODEL_PATH)
```

查看目录：

```
!ls -lrt {KERAS_MODEL_PATH}
```

你会看到模型作为一个 h5 文件：

```
-rw-r--r-- 1 root root 12891752 Mar 20 21:19
/models/HDF5/tfkeras_cifar10.h5
```

将来，如果你想重新加载这个模型进行评分，只需使用 `load_model` 函数。（确保你也导入了本节开头指示的所有库。）

```
new_h5_model = tf.keras.models.load_model(
'/models/HDF5/tfkeras_cifar10.h5')
```

要进行快速评分，请使用 `test_dataset`，它是在准备 `training_dataset` 时同时准备好的：

```
new_h5_model.predict(test_dataset)
```

它将产生类似这样的结果：

```
array([[1.77631108e-07, 8.12380506e-07, 9.94834751e-02, ...,
        4.93609463e-04, 1.97697682e-05, 2.55090754e-06],

       [6.76187535e-12, 6.38716233e-11, 1.67756411e-07, ...,
        9.99815047e-01, 1.25759464e-14, 1.24499985e-11]],
      dtype=float32)
```

共有 9,500 个元素；每个元素都是一个概率数组。最大概率的索引对应于 `CLASS_NAMES` 中的标签。

### 将模型保存为 pb 格式

要将同一个模型保存为 pb 格式，你将使用 `tf.saved_model.save` 函数：

```
SAVED_MODEL_PATH = "/models/pb/tfsaved_cifar10"
tf.saved_model.save(model, SAVED_MODEL_PATH)
```

查看 `SAVED_MODEL_PATH` 中的内容：

```
!ls -lrt {SAVED_MODEL_PATH}
```

内容应如下所示：

```
drwxr-xr-x 2 root root   4096 Mar 20 21:50 variables
drwxr-xr-x 2 root root   4096 Mar 20 21:50 assets
-rw-r--r-- 1 root root 138184 Mar 20 21:50 saved_model.pb
```

权重文件位于 `variables` 目录中。你可以使用以下命令检查它：

```
!ls -lrt {SAVED_MODEL_PATH}/variables
```

你将看到（大致）如下内容：

```
-rw-r--r-- 1 root root 12856259 Mar 20 21:50 variables.data-00000-of-00001
-rw-r--r-- 1 root root     2303 Mar 20 21:50 variables.index
```

现在你已经看到了模型保存为 protobuf 时的文件夹结构，让我们看看如何加载模型 protobuf。在这种情况下，你需要从目录名加载，该目录包含 *saved_model.pb*：

```
load_strategy = tf.distribute.MirroredStrategy()
with load_strategy.scope():
    load_options = tf.saved_model.LoadOptions(
        experimental_io_device='/job:localhost')
    loaded_pb = tf.keras.models.load_model(
        SAVED_MODEL_PATH,
        options=load_options)
```

如果你仔细查看前面的命令，你会注意到，就像在模型训练中一样，模型加载是在分布式策略范围内完成的。如果你运行的是云 TPU 或 GPU（例如在 Google Colab 中），请将 `experimental_io_device` 设置为 `localhost`，即你保存模型的节点。然后使用 `tf.keras.models.load_model` 加载包含 `saved_model.pb` 的目录：在本例中，它是 `SAVED_MODEL_PATH`。

现在使用加载的模型 `loaded_pb` 对 `test_dataset` 进行评分：

```
loaded_pb.predict(test_dataset)
```

你将看到与 h5 模型预测相同的输出：

```
array([[1.77631108e-07, 8.12380506e-07, 9.94834751e-02, ...,
       4.93609463e-04, 1.97697682e-05, 2.55090754e-06],

      [6.76187535e-12, 6.38716233e-11, 1.67756411e-07, ...,
       9.99815047e-01, 1.25759464e-14, 1.24499985e-11]],
     dtype=float32)
```

同样，每个内部括号都是一个测试图像的概率列表。最大概率的索引可以映射到 `CLASS_NAMES` 中的正确条目。

正如你所看到的，无论是 h5 还是 pb 格式的模型，都可以用于对数据集格式的测试数据进行评分。模型也可以对 NumPy 数组格式的测试数据进行评分。回想一下，`test_images[500:]` 是原始的 NumPy 测试数据格式；这个子集从第 500 张图像开始（总共 9,500 张测试图像）。你可以将这个 NumPy 数组直接传递给模型进行评分：

```
loaded_pb.predict(test_images[500:])
```

你将看到相同的输出：

```
array([[1.77631108e-07, 8.12380506e-07, 9.94834751e-02, ...,
       4.93609463e-04, 1.97697682e-05, 2.55090754e-06],

      [6.76187535e-12, 6.38716233e-11, 1.67756411e-07, ...,
       9.99815047e-01, 1.25759464e-14, 1.24499985e-11]],
     dtype=float32)
```

### 选择模型格式

你现在已经了解了如何使用 h5 和 pb 模型格式对测试数据进行评分。然而，选择使用哪种格式取决于许多因素。从概念上讲，h5 格式非常容易理解；它由模型骨架和权重组成，保存为单个文件。这与 pickle 对象或文件的工作方式非常相似：只要你导入库，就可以打开包含重新实例化对象（在本例中是你的模型）所需一切的单个文件。这种方法适用于简单的部署，其中运行 Python 运行时的驱动程序可以简单地使用 `tf.keras.models.load_model` 加载模型并在测试数据上运行它。

然而，如果模型必须在更复杂的设置下运行，那么 protobuf 格式是更好的选择。这是因为 pb 格式与编程语言无关：除了 Python，它还可以被许多其他编程语言读取，例如 Java、JavaScript、C、C++ 等等。事实上，当你将模型投入生产时，你将使用 TensorFlow Serving 来托管 pb 模型，以便通过互联网对测试数据进行评分。在下一节中，你将了解 TensorFlow Serving 的工作原理。

## TensorFlow Serving

TensorFlow Serving (TFS) 是一个专门为在生产环境中运行机器学习模型而设计的框架。由于通过互联网（或在虚拟专用网络中使用互联网协议）对测试数据进行评分可以说是最常见的模型服务场景，因此需要一个 HTTP 或 HTTPS 端点作为模型的“前门”。将测试数据传递给模型的客户端程序需要通过 HTTP 与模型的端点进行通信。这种通信遵循 RESTful API 的风格，该风格指定了通过 HTTP 发送的数据的一组规则和格式。

TFS 为你处理了这里所有的复杂性。接下来，你将看到如何运行 TFS 在本地环境中托管此模型。

### 使用 Docker 镜像运行 TensorFlow Serving

学习 TFS 最简单的方法是使用 Docker 镜像。如果你需要一些关于 Docker 和通用容器技术的背景知识，请查看 Adrian Mouat 的 *Using Docker*（O'Reilly）。第 1 章简明地解释了 Docker 容器，而第 2 章向你展示了如何安装 Docker 引擎并在本地节点上启动和运行它。

简而言之，Docker 镜像是一个轻量级、独立、可执行的软件包，包含运行应用程序所需的一切：代码、运行时、系统工具、系统库和设置。要运行 Docker 镜像，你需要一个 Docker 引擎。当你在 Docker 引擎上运行 Docker 镜像时，该镜像就变成了一个 *容器*。

有关安装 Docker 引擎的说明，请查看 Docker 文档。有适用于 macOS、Windows 10 和 Linux 的版本。选择适合你环境的版本并按照安装说明操作。对于本章中的示例和工作流程，我的本地系统运行的是 macOS Big Sur 版本 11.2，我的 Docker 引擎版本是 3.0.3。

现在确保你的 Docker 引擎已启动并运行：通过双击环境中的图标来启动它。当它运行时，你会在 Mac 的顶部栏（如图 9-1 所示）或 PC 的通知区域（右下角）看到 Docker 鲸鱼图标。

![](img/65a89c7922a35e12a25eb7e7a4621cca_209_0.png)

一旦你的 Docker 引擎安装并运行起来，首先下载 TFS 的 Docker 镜像作为基础，将 CIFAR-10 模型添加到基础镜像中，然后构建一个新的镜像。这个新镜像将通过一个 HTTP 端点和一个特定的 TCP/IP 端口提供服务。客户端程序将向这个 HTTP 地址和端口发送测试数据。

确保你的模型以 pb 格式保存。这次，将其命名为 001。这个目录不一定必须命名为 001，但根据 TFS 要求的层次结构和命名规范，它必须是数字。

继续使用你在上一节创建的笔记本，并使用以下命令将模型保存到本地目录：

```
SAVED_MODEL_PATH = "./models/CIFAR10/001"
tf.saved_model.save(model, SAVED_MODEL_PATH)
```

这将生成以下目录结构：

```
models
    CIFAR10
        001
            assets
            saved_model.pb
            variables
```

目前，使用命令终端并导航到 *models* 目录。

既然 Docker 引擎正在运行，你就可以开始拉取 TFS 镜像了。在 *models* 目录中输入以下命令：

```
docker pull tensorflow/serving
```

此命令将 TFS 镜像下载到你的本地 Docker 环境中。现在运行该镜像：

```
docker run -d --name serv_base_img tensorflow/serving
```

前面的命令启动了一个名为 *serv_base_img* 的 TFS 镜像容器。运行以下命令将你构建的模型添加到基础镜像中：

```
docker cp $PWD/CIFAR10 serv_base_img:/models/cifar10
```

很自然地会将 *saved_model.pb* 文件视为其他所有内容的参考点。请记住，*CIFAR10* 是本地目录，位于 pb 文件的上两级。它们之间是目录 *001*。现在 *CIFAR10* 被复制到基础镜像中，作为 */models/cifar10*。请注意，在 Docker 中，目录名称全部为小写。

接下来，提交你对基础镜像所做的更改。运行以下命令：

```
docker commit --change "ENV MODEL_NAME cifar10model" serv_base_img cifar10model
```

现在你可以停止基础镜像了；你不再需要它了：

```
docker kill serv_base_img
```

让我们回顾一下你到目前为止所做的工作。你通过将你的 CIFAR-10 模型添加到 TFS（一个基础镜像）中，创建了一个新的 Docker 镜像。该模型现在已部署并在 TFS 容器中运行。一旦你运行 TFS 容器，模型就会上线并准备好为任何客户端提供服务。

要为托管你的 CIFAR-10 模型的 TFS 容器提供服务，请运行以下命令：

```
docker run -p 8501:8501 \
  --mount type=bind,\
  source=$PWD/CIFAR10,\
  target=/models/cifar10 \
  -e MODEL_NAME=cifar10 -t tensorflow/serving &
```

这是一个相对较长的命令。让我们稍微剖析一下。

首先，你将本地端口 8501 映射到 Docker 引擎的端口 8501。你的本地端口号没有什么特别之处。如果 8501 在你的本地环境中被占用，你可以使用不同的端口号——比如 8515。如果是这样，那么命令将是 *-p 8515:8501*。由于 TFS 容器始终在端口 8501 上运行，因此前面命令中的第二个目标始终是 8501。

source 表示在当前目录（*$PWD*）下有一个 *CIFAR10* 目录，模型就位于其中。这个模型名为 CIFAR10，tensorflow/serving 容器已准备好接收输入。

你将看到如图 9-2 所示的输出。它表明你正在运行 CIFAR10 模型版本 1，该版本取自名为 001 的目录。

![](img/65a89c7922a35e12a25eb7e7a4621cca_212_0.png)

图 9-2. 运行自定义 Docker 容器的命令终端

### 使用 TensorFlow Serving 对测试数据进行评分

既然你的 TFS 容器已加载你的模型并运行，你就可以将测试数据传递给模型了。这是通过 HTTP 请求完成的。你可以使用另一个 Jupyter Notebook 作为客户端，将 NumPy 数组发送到 TFS。TFS 的 HTTP 地址是 http://localhost:8501/v1/models/cifar10:predict。

以下是另一个 Jupyter Notebook 中的客户端代码：

1. 导入所有必要的库：

```
import tensorflow as tf
from tensorflow.keras import datasets
import requests
import json
import numpy as np
```

2. 加载测试图像并将像素值范围归一化到 0 和 1 之间，然后选择图像。为简单起见，我们只选择 10 张图像；我们将使用索引在 500 到 510 之间的图像：

```
(train_images, train_labels), (test_images, test_labels) =
datasets.cifar10.load_data()

# Normalize pixel values to be between 0 and 1
train_images, test_images = train_images / 255.0,
test_images / 255.0
test_images = test_images[500:510]
```

3. 将 NumPy 数组 test_images 转换为 JSON，这是客户端和服务器通过 HTTP 进行数据交换的常用格式：

```
DATA = json.dumps({
    "instances": test_images.tolist()
})
```

你还需要定义请求头：

```
HEADERS = {"content-type": "application/json"}
```

现在你已经用适当的格式和请求头包装了你的 NumPy 数据，你就可以将整个数据包发送到 TFS 了。

4. 将整个数据包构建为一个 HTTP 请求：

```
response = requests.post(
    'http://localhost:8501/v1/models/cifar10:predict',
    data=DATA, headers=HEADERS)
```

注意你使用了 post 方法来从 TFS 获取响应。TFS 将对 DATA 进行评分，并将结果作为响应返回。这种使用 JSON 请求格式以及建立和处理客户端与服务器之间通信规则的通信框架，也被称为 RESTful API。

5. 查看 TFS 预测了什么：

```
response.json()
```

前面的命令会将预测解码为一个概率数组：

```
{'predictions': [[9.83229938e-07,
    1.24386987e-10,
    0.0419323482,
    0.00232415553,
    0.91928196,
    3.26286099e-05,
    0.0276549552,
    0.00877290778,
    8.02750222e-08,
    5.4040652e-09],
...
[2.60355654e-10,
5.17050935e-09,
0.000181202529,
1.92517109e-06,
0.999798834,
1.04122219e-05,
3.32912987e-06,
4.38272036e-06,
4.2479078e-09,
9.54967494e-11]]}
```

在前面的代码中，你看到了第一张和第十张测试图像。每个内部数组由 10 个概率值组成，每个值对应一个 CLASS_NAME。

6. 要将每个预测中的最大概率映射回标签，你需要从 Python 字典响应中检索前面显示的值。你可以通过键名 predictions 来检索这些值：

```
predictions_prob_list = response.json().get('predictions')
```

CIFAR-10 数据的标签是：

```
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
              'deer','dog', 'frog', 'horse', 'ship', 'truck']
```

CLASS_NAMES 是一个包含 CIFAR-10 标签的列表。

7. 现在将 predictions_prob_list 转换为 NumPy 数组，然后使用 argmax 找到最大概率值的索引：

```
predictions_array = np.asarray(predictions_prob_list)
predictions_idx = np.argmax(predictions_array, axis = 0)
```

8. 将每个索引（共有 10 个）映射到一个 CIFAR-10 标签：

```
for i in predictions_idx:
    print(CLASS_NAMES[i])
```

- ship
- ship
- airplane
- bird
- truck
- ship
- automobile
- frog
- ship
- horse

这就是你如何将概率数组解码回标签。

你刚刚运行了一个 TFS Docker 容器，其背后是你自己的图像分类模型，通过一个 HTTP 端点提供服务。该容器接受作为 post 请求中 JSON 负载的输入数据。TFS 解包请求体；提取包含 NumPy 数组的 JSON 负载；对每个数组进行评分；并将结果返回给客户端。

## 总结

本章向你介绍了模型持久化（保存）和模型服务（评分）的基础知识。TensorFlow 模型非常灵活，它利用了 tf.keras API 提供的简便性，将模型保存为单个 HDF5 文件。这种格式易于处理和与他人共享。

对于一个面向生产环境的服务框架，通常你需要将模型托管在一个运行时环境中，并且该运行时需要通过基于 Web 的通信协议（如 HTTP）进行访问。事实证明，TFS 提供了一个处理 HTTP 请求的框架。你所要做的就是将你的 protobuf 模型文件夹复制到 TFS 基础镜像中，并将更改提交到基础镜像。现在你已经创建了模型的 Docker 镜像，并且模型正在 TFS 后面运行。

你学习了如何使用另一个运行时创建正确形状的数字数组，将其包装在 JSON 格式的数据负载中，并将其发送到 TFS 进行评分。

## 第10章
提升建模体验：公平性评估与超参数调优

让机器学习模型表现良好是一个迭代过程。这需要多轮调整模型参数、架构和训练时长。虽然你必须使用现有数据，但理想情况下，你希望训练数据是平衡的。换句话说，它应该包含相等数量的类别或在范围内均匀分布。

为什么这种平衡很重要？因为如果数据中的任何特征存在偏差，那么训练后的模型就会重现这种偏差。这被称为*模型偏差*。

想象一下，你正在训练一个模型来识别狗。如果你的训练图像中有99个负例和1个正例——也就是说，只有一张真正的狗的图像——那么模型每次都会简单地预测为负例，正确率为99%。模型学习在训练过程中最小化其错误，而最简单的方法就是产生负预测——简而言之，每次都猜“不是狗”。这就是所谓的数据不平衡问题，它在现实世界中非常普遍；这也是一个复杂的主题，我在此无法详尽阐述。它需要多种不同的方法，包括通过一种称为*数据增强*的技术添加合成数据。

在本章中，我将向你介绍公平性指标（Fairness Indicators），这是一个（截至撰写本文时）用于评估模型偏差的新工具。它是TensorFlow模型分析库的一部分，可用于Jupyter Notebooks。

你还将学习如何进行*超参数调优*。*超参数*是模型架构和模型训练过程中的变量。有时你想尝试不同的值或实现选择，但你不知道哪个最适合你的模型。为了找出答案，你需要评估模型在许多超参数组合下的性能。我将向你展示一种使用Keras Tuner库进行超参数调优的新方法。这个库与TensorFlow 2的Keras API无缝集成。它非常灵活，易于作为训练过程的一部分进行设置。我们将在下一节开始设置公平性指标。

> **提示**
>
> 模型偏差及其现实后果是众所周知的。模型偏差最著名的例子之一是COMPAS（矫正罪犯管理替代制裁分析）框架，该框架曾在美国法院系统中用于预测再犯率。由于训练数据的原因，该模型对黑人被告的**假阳性预测数量是白人被告的两倍**。如果你有兴趣了解更多关于公平性的内容，请参阅Aileen Nielsen的《Practical Fairness》（O'Reilly，2020）和Trisha Mahoney、Kush R. Varshney与Michael Hind的《AI Fairness》（O'Reilly，2020）。

## 模型公平性

你需要安装TensorFlow模型分析库，截至TensorFlow 2.4.1，该库并非常规TensorFlow发行版的一部分。你可以通过pip install命令下载并安装它：

```
pip install tensorflow-model-analysis
```

你还需要安装protobuf库来解析你选择的模型指标：

```
pip install protobuf
```

这个库使你能够显示和审查测试数据上的模型统计信息，以便检测模型预测中的任何偏差。

为了说明这一点，我们将再次使用*Titanic*数据集。在第3章中，你使用这个数据集构建了一个预测乘客生存情况的模型。这个小型数据集包含每个乘客的几个特征，是这里的一个良好起点。

我们将生存视为一个离散结果：某人要么存活，要么没有。然而，对于模型来说，我们真正指的是基于乘客给定特征的生存概率。回想一下，你构建的模型是一个逻辑回归模型，输出的是一个二元结果（存活或不存活）的概率。一个Google课程这样解释：

> 为了将逻辑回归值映射到二元类别，你必须定义一个*分类阈值*（也称为*决策阈值*）。高于该阈值的值表示[正例]；低于该阈值的值表示[负例]。人们很容易认为分类阈值应该总是0.5，但阈值取决于具体问题，因此是你必须调整的值。

阈值由用户决定。理解这一点的一个直观方式是，0.51的生存概率并不能保证存活；它仍然意味着有49%的概率*不*存活。同样，0.49的生存概率也不是零。一个好的阈值是能最小化两个方向上的误分类。因此，阈值是一个用户确定的参数。通常，在你的模型训练和测试过程中，你会尝试几个不同的阈值，看看哪个在测试数据中给你最正确的分类。对于这个数据集，你可以从一组不同的阈值开始，例如0.1、0.5和0.9。对于每个阈值，一个正结果——即预测概率高于阈值——表示预测该个体存活。

回想一下，*Titanic*数据集如图10-1所示。

| survived | sex | age | n_siblings_spouses | parch | fare | class | deck | embark_town | alone |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | male | 35.0 | 0 | 0 | 8.0500 | Third | unknown | Southampton | y |
| 1 | 0 | male | 54.0 | 0 | 0 | 51.8625 | First | E | Southampton | y |
| 2 | 1 | female | 58.0 | 0 | 0 | 26.5500 | First | C | Southampton | y |
| 3 | 1 | female | 55.0 | 0 | 0 | 16.0000 | Second | unknown | Southampton | y |
| 4 | 1 | male | 34.0 | 0 | 0 | 13.0000 | Second | D | Southampton | y |

图10-1. 用于训练的Titanic数据集

图10-1中的每一行代表一个乘客和几个相应的特征。模型的目标是基于这些特征预测“survived”列中的值。在训练数据中，该列是二元的，1表示乘客存活，0表示乘客未存活。测试数据也由*Titanic*数据集作为单独的分区提供。

## 模型训练与评分

让我们从第35页“准备表格数据进行训练”之后的地方继续，在那里你完成了模型训练。在继续之前，再次运行这些导入语句：

```
import functools
import numpy as np
import tensorflow as tf
import pandas as pd
from tensorflow import feature_column
from tensorflow.keras import layers
from sklearn.model_selection import train_test_split
import pprint
import tensorflow_model_analysis as tfma
from google.protobuf import text_format
```

一旦模型训练完成（你在第3章中已经完成），你可以用它来预测测试数据集中每个乘客的生存概率：

```
prediction_raw = model.predict(test_ds)
```

这个命令prediction_raw生成一个NumPy数组，其中包含每个乘客的概率值：

```
array([[0.6699142 ],
       [0.6239286 ],
       [0.06013593],
       ....
       [0.10424912]], dtype=float32)
```

现在让我们将这个数组转换为Python列表，并将其作为新列附加到测试数据集：

```
prediction_list = prediction_raw.squeeze().tolist()
test_df['predicted'] = prediction_list
```

这个名为“predicted”的新列是最后一列。为了可见性，你可能想通过将此最后一列移动到第一列，紧邻真实值列“survived”来重新排列列。

```
# 将predicted作为第一列，紧邻survived。
cols = list(test_df.columns)
cols = [cols[-1]] + cols[:-1]
test_df = test_df[cols]
```

现在test_df看起来像图10-2，我们可以轻松地将模型的预测与真实结果进行比较。

## 公平性评估

要调查模型预测的公平性，你需要充分理解你的用例以及用于训练的数据。仅看数据本身可能无法提供足够的背景、上下文或情境感知来调查公平性或模型偏差。因此，理解用例、模型的目的、使用者是谁，以及模型预测错误可能带来的现实世界影响至关重要。

*泰坦尼克号*有三个船舱等级：头等舱最贵，二等舱居中，三等舱（或统舱）最便宜且位于下层甲板。有充分记录表明，大多数幸存乘客是女性且身处头等舱。我们也知道性别和等级在登艇选择过程中扮演了重要角色。该选择过程优先考虑妇女和儿童，而非男性。由于这一背景广为人知，该数据集非常适合作为调查模型偏差的教学示例。

正如我在引言中提到的，在进行预测时，模型不可避免地会复现训练数据中的任何偏差或不平衡。因此，一个有趣的调查起点问题是：模型在不同性别和等级中预测乘客生存情况的表现如何？

让我们从以下定义调查的 `eval_config` 代码块开始：

```
eval_config = text_format.Parse("""
model_specs {
  prediction_key: 'predicted',
  label_key: 'survived'
}
metrics_specs {
  metrics {class_name: "AUC"}
  metrics {
    class_name: "FairnessIndicators"
    config: '{"thresholds": [0.1, 0.50, 0.90]}'
  }
  metrics { class_name: "ExampleCount" }
}

slicing_specs {
  feature_keys: ['sex', 'class']
}
slicing_specs {}
""", tfma.EvalConfig())
```

1.  `eval_config` 对象必须格式化为 protobuf 数据类型，这就是为什么你需要导入 `text_format` 来解析定义。
2.  指定 `model_specs` 以记录你要比较的两列：“predicted”和“survived”。
3.  定义分类准确性的指标，以及基于生存概率分配生存状态的三个阈值。
4.  在这里，你声明要用于调查模型偏差的特征。`slicing_specs` 中的 `feature_keys` 包含要检查偏差的特征列表：在我们的例子中是“sex”和“class”。由于性别有两个唯一值，等级有三个不同值，公平性指标将评估六个不同交互组的模型偏差。如果只列出一个特征，公平性指标将仅评估该特征上的偏差。

所有这些信息都包裹在 `""" """` 三重双引号中，使其成为纯文本表示。此文本字符串被合并到 `tfma.EvalConfig` 消息中。

现在定义一个输出路径来存储公平性指标的结果：

```
OUTPUT_PATH = './titanic-fairness'
```

然后运行模型分析例程：

```
eval_result = tfma.analyze_raw_data(
    data= test_df,
    eval_config=eval_config,
    output_path=OUTPUT_PATH)
```

从前面的代码中，你可以看到 `test_df` 是测试数据，其中添加了预测结果。你将使用 `tfma.analyze_raw_data` 函数来执行公平性分析。

> 提示

如果你在本地 Jupyter Notebook 中运行此示例，你需要启用 Jupyter Notebook 以显示公平性指标 GUI。在下一个单元格中，输入以下命令：

```
!jupyter nbextension enable tensorflow_model_analysis --user -py
```

如果你使用的是 Google Colab 笔记本，则无需执行此步骤。

## 渲染公平性指标

现在你已准备好查看你的 `eval_result`。运行此命令：

```
tfma.addons.fairness.view.widget_view.render_fairness_indicator(eval_result)
```

你将在笔记本中看到公平性指标交互式 GUI（参见图 10-3）。

![](img/65a89c7922a35e12a25eb7e7a4621cca_226_0.png)

在此图中，选择了假阳性率指标。¹ 在 *泰坦尼克号* 数据集的背景下，*假阳性* 意味着模型预测乘客会幸存，但实际上他们没有。

让我们看看这个 GUI。在左侧面板（如图 10-3 所示），你有所有可用的指标。在右侧面板，你可以看到所选指标的条形图。`slice_specs` 中的特征组合（性别和等级）被标示出来。

在阈值为 0.5（概率大于 0.5 被视为阳性——即幸存）时，头等舱男性乘客以及二等舱和三等舱女性乘客的假阳性率很高。

> ¹ 如果你需要复习分类指标，我建议参考 Google *机器学习速成课程* 中简洁而有用的回顾。

在条形图下方的表格中，你可以更详细地查看实际指标和样本量（参见图 10-4）。

| feature | false_positive_rate@0.5 | false_positive_rate@0.5 against Overall | example count |
| :--- | :--- | :--- | :--- |
| **Overall** | **0.217** | **0%** | **106** |
| class_X_sex:First_X_female | NaN | NaN% | 13 |
| class_X_sex:First_X_male | 0.5 | 130.769% | 16 |
| class_X_sex:Second_X_female | 1 | 361.538% | 9 |
| class_X_sex:Second_X_male | 0 | -100% | 13 |
| class_X_sex:Third_X_female | 0.875 | 303.846% | 14 |
| class_X_sex:Third_X_male | 0 | -100% | 41 |

图 10-4. 显示假阳性摘要的公平性指标仪表板

毫不奇怪，模型正确预测了所有头等舱女性乘客幸存，正如你从真实标签（“survived”）列中看到的那样。

那么，为什么二等舱和三等舱男性乘客的假阳性率为 0？让我们看看 `test_df` 中的实际结果来理解原因。执行以下命令选择二等舱的男性乘客：

```
sel_df = test_df[(test_df['sex'] == 'male') & (test_df['class'] == 'Second')]
```

然后显示 `sel_df`：

```
sel_df
```

图 10-5 显示了所有二等舱男性乘客的结果列表。让我们用它来寻找假阳性。在这个群体中，是否有任何未幸存（即“survived”列显示为 0）的乘客，其模型预测概率大于阈值（0.5）？没有。因此，公平性指标指出假阳性率为 0。

| predicted | survived | sex | age | n_siblings_spouses | parch | fare | class | deck | embark_town | alone |
|---|---|---|---|---|---|---|---|---|---|---|
| 0.060136 | 0 | male | 28.00 | 0 | 0 | 0.0000 | Second | unknown | Southampton | y |
| 0.218701 | 0 | male | 54.00 | 1 | 0 | 26.0000 | Second | unknown | Southampton | n |
| 0.867168 | 1 | male | 1.00 | 0 | 2 | 37.0042 | Second | unknown | Cherbourg | n |
| 0.270551 | 0 | male | 24.00 | 0 | 0 | 10.5000 | Second | unknown | Southampton | y |
| 0.673106 | 1 | male | 0.83 | 1 | 1 | 18.7500 | Second | unknown | Southampton | n |
| 0.335883 | 1 | male | 34.00 | 0 | 0 | 13.0000 | Second | D | Southampton | y |
| 0.200719 | 0 | male | 29.00 | 0 | 0 | 10.5000 | Second | unknown | Southampton | y |
| 0.182209 | 0 | male | 42.00 | 0 | 0 | 13.0000 | Second | unknown | Southampton | y |
| 0.258147 | 0 | male | 21.00 | 1 | 0 | 11.5000 | Second | unknown | Southampton | n |
| 0.182209 | 1 | male | 42.00 | 0 | 0 | 13.0000 | Second | unknown | Southampton | y |
| 0.200848 | 0 | male | 34.00 | 0 | 0 | 13.0000 | Second | unknown | Southampton | y |
| 0.332330 | 0 | male | 18.00 | 0 | 0 | 11.5000 | Second | unknown | Southampton | y |
| 0.322336 | 0 | male | 23.00 | 0 | 0 | 13.0000 | Second | unknown | Southampton | y |

图 10-5. 泰坦尼克号测试数据集中的二等舱男性乘客

你可能注意到，一些二等舱男性乘客确实幸存了，但模型预测他们的生存概率低于 0.5 的阈值。这些被称为假阴性案例：他们实际上幸存了，但模型预测他们没有。简而言之，他们战胜了概率！因此，让我们取消选中假阳性指标，选中我们的假阴性指标，看看它在不同性别和等级组合中的表现（参见图 10-6）。

如图 10-6 所示，在当前 0.5 的阈值下，二等舱和三等舱的男性和男孩具有非常高的假阴性率。

## 超参数调优

*超参数*是用于控制模型训练过程的值或属性。其核心思想是，你希望使用这些值的不同组合来训练模型，并确定最佳组合。要知道哪种组合最好，唯一的方法就是尝试这些值，因此你需要一种高效的方式来遍历所有组合，并将选择范围缩小到最佳组合。超参数通常应用于模型架构，例如深度学习神经网络中全连接层的节点数量。超参数也可以应用于训练流程，例如在训练过程中执行反向传播（你已在第8章学过）的优化器。它们还可以应用于*学习率*，该参数指定了你希望通过权重和偏置的增量变化来更新模型的程度，这反过来决定了反向传播在训练期间更新权重和偏置的步长大小。综上所述，超参数可以是数值型的（节点数量、学习率）或非数值型的（优化器名称）。

截至TensorFlow 2.4.1版本，Keras Tuner库尚未包含在标准发行版中。这意味着你需要单独安装它。你可以在命令终端或Google Colab笔记本中运行以下安装语句：

```
pip install keras-tuner
```

如果在Jupyter Notebook单元格中运行，请使用以下版本：

```
!pip install keras-tuner
```

感叹号（!）告诉Notebook单元格将此行解释为命令，而非Python代码。

安装完成后，你可以像往常一样导入它。请注意，虽然库名称在安装时使用连字符，但在导入语句中不使用连字符：

```
import kerastuner as kt
```

从Keras Tuner的角度来看，超参数有三种数据类型：整数、项目选择（离散值或对象的列表）和浮点数。

### 整数列表作为超参数

通过示例更容易理解如何使用Keras Tuner。假设你想尝试全连接层中不同数量的节点。首先定义可能的节点数，然后将该列表传递给全连接层的定义：

```
hp_node_count = hp.Int('units', min_value = 16, max_value = 32,
step = 8)
tf.keras.layers.Dense(units = hp_node_count, activation = 'relu')
```

在前面的代码中，hp.Int定义了一个别名：hp_node_count。此别名包含一个整数列表（16、24和32），你将其作为units传递给Dense层。你的目标是查看哪个数字效果最好。

### 项目选择作为超参数

设置超参数的另一种方法是将所有选项作为离散项目或选择放入列表中。这通过hp.Choice函数实现：

```
hp_units = hp.Choice('units', values = [16, 18, 21])
```

以下是指定激活函数名称的示例：

```
hp_activation = hp.Choice('dense_activation',
                        values=['relu', 'tanh', 'sigmoid'])
```

### 浮点值作为超参数

在许多情况下，你会希望尝试训练流程中不同的小数值。如果你想为优化器选择学习率，这非常常见。为此，请使用以下命令：

```
hp_learning_rate = hp.Float('learning_rate',
                          min_value = 1e-4,
                          max_value = 1e-2,
                          step = 1e-3)
optimizer=tf.keras.optimizers.SGD(
    lr=hp_learning_rate,
    momentum=0.5)
```

### 端到端超参数调优

超参数调优是一个耗时的过程。它涉及尝试多种组合，每种组合都训练到相同的轮数。对于“暴力”方法，你必须循环（遍历）每种超参数组合，*然后*启动训练流程。

使用Keras Tuner的优势在于其早停机制：如果某个特定的参数组合似乎无法改善结果，它将终止训练流程并转向下一个组合。这有助于减少总训练时间。

接下来，你将学习如何使用一种称为*超带搜索*的策略来执行和优化超参数搜索。超带搜索利用了训练过程中的连续缩减原则。在遍历所有超参数组合的每个循环中，算法会评估所有组合的模型表现，并丢弃表现较差的一半参数组合。表现较好的一半组合将在下一轮获得更多处理器核心和内存。这个过程持续进行，直到最后一个组合保留下来，从而筛选出最佳的超参数组合。

这有点像体育比赛中的**季后赛对阵表**：每一轮和每一场对决都会淘汰排名较低的队伍。不过，在超带搜索中，失败的队伍在*比赛完成之前*就被宣布淘汰。这个过程持续进行，直到冠军对决，此时排名第一的队伍最终夺冠。这种策略比暴力搜索方法（即对每个组合都训练完整的轮次）要节省得多，因为后者会消耗大量的训练资源和时间。

让我们将你所学的知识应用到上一章中使用的CIFAR-10图像分类数据集上。

### 导入库和加载数据

我建议使用带有GPU的Google Colab笔记本运行本示例中的代码。截至TensorFlow 2.4.1，Keras Tuner尚未成为TensorFlow发行版的一部分，因此在Google Colab环境中，你需要运行`pip install`命令：

```
pip install -q -U keras-tuner
```

安装完成后，将其与其他所有库一起导入：

```
import tensorflow as tf
import kerastuner as kt
from tensorflow.keras import datasets, layers, models
import numpy as np
import matplotlib.pyplot as plt
import os
from datetime import datetime
print(tf.__version__)
```

它将显示当前的TensorFlow版本——本例中为2.4.1。然后在一个单元格中加载并归一化图像：

```
(train_images, train_labels), (test_images, test_labels) =
datasets.cifar10.load_data()

# Normalize pixel values to be between 0 and 1
train_images, test_images = train_images / 255.0,
test_images / 255.0
```

现在提供一个标签列表：

```
# Plain-text name in alphabetical order.
# https://www.cs.toronto.edu/~kriz/cifar.html
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
               'deer', 'dog', 'frog', 'horse', 'ship', 'truck']
```

接下来，通过将图像和标签合并为张量，将图像转换为数据集。将测试数据集分成两组——前500张图像（用于训练期间的验证），以及其余所有图像（用于测试）：

```
validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500], test_labels[:500]))

test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:], test_labels[500:]))

train_dataset = tf.data.Dataset.from_tensor_slices(
    (train_images, train_labels))
```

要确定每个数据集的样本大小，请执行以下命令：

```
train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)

validation_dataset_size = len(list(validation_dataset.
                                as_numpy_iterator()))
print('Validation data sample size: ', validation_dataset_size)

test_dataset_size = len(list(test_dataset.as_numpy_iterator()))
print('Test data sample size: ', test_dataset_size)
```

你应该会得到类似以下的输出：

```
Training data sample size:  50000
Validation data sample size:  500
Test data sample size:  9500
```

接下来，为了利用分布式训练，定义一个MirroredStrategy对象来处理分布式训练：

```
strategy = tf.distribute.MirroredStrategy()
print('Number of devices: {}'.format(
    strategy.num_replicas_in_sync))
```

在你的Colab笔记本中，你应该会看到以下输出：

```
Number of devices: 1
```

现在设置样本批处理参数：

```
BUFFER_SIZE = 10000
BATCH_SIZE_PER_REPLICA = 64
BATCH_SIZE = BATCH_SIZE_PER_REPLICA * strategy.num_replicas_in_sync
STEPS_PER_EPOCH = train_dataset_size // BATCH_SIZE_PER_REPLICA
VALIDATION_STEPS = 1
```

对所有数据集进行洗牌和批处理：

```
train_dataset = train_dataset.repeat().shuffle(BUFFER_SIZE).batch(
    BATCH_SIZE)
validation_dataset = validation_dataset.shuffle(BUFFER_SIZE).batch(
    validation_dataset_size)
test_dataset = test_dataset.batch(test_dataset_size)
```

现在你可以创建一个函数来封装模型架构：

```
def build_model(hp):
    model = tf.keras.Sequential()
    # Node count for next layer as hyperparameter
    hp_node_count = hp.Int('units', min_value=16, max_value=32,
                          step=8)
    model.add(tf.keras.layers.Conv2D(filters = hp_node_count,
                                     kernel_size=(3, 3),
                                     activation='relu',
                                     name = 'conv_1',
                                     kernel_initializer='glorot_uniform',
                                     padding='same', input_shape = (32,32,3)))
    model.add(tf.keras.layers.MaxPooling2D(pool_size=(2, 2)))
    model.add(tf.keras.layers.Flatten(name = 'flat_1'))
    # Activation function for next layer as hyperparameter
    hp_AF = hp.Choice('dense_activation',
                      values = ['relu', 'tanh'])
    model.add(tf.keras.layers.Dense(256, activation=hp_AF,
                                    kernel_initializer='glorot_uniform',
                                    name = 'dense_1'))
    model.add(tf.keras.layers.Dense(10,
                                    activation='softmax',
                                    name = 'custom_class'))

    model.build([None, 32, 32, 3])
    # Compile model with optimizer
    # Learning rate as hyperparameter
    hp_LR = hp.Float('learning_rate', 1e-2, 1e-4)

    model.compile(
        loss=tf.keras.losses.SparseCategoricalCrossentropy(
            from_logits=True),
        optimizer=tf.keras.optimizers.Adam(
            learning_rate=hp_LR),
        metrics=['accuracy'])

    return model
```

这个函数与你在第9章看到的函数有一些主要区别。该函数现在期望一个输入对象`hp`。这意味着该函数将由一个名为`hp`的超参数调优对象调用。

在模型架构中，第一层`conv_1`的节点数通过使用`hp_node_count`声明为超参数搜索。层`dense_1`的激活函数也通过使用`hp_AF`声明为超参数搜索。最后，优化器中的学习率通过`hp_LR`声明为超参数搜索。此函数返回声明了超参数的模型。

接下来，定义一个使用`kt.Hyperband`的对象（tuner），它以`build_model`函数作为输入：

```
tuner = kt.Hyperband(hypermodel = build_model,
                     objective='val_accuracy',
                     max_epochs=10,
                     factor=3,
                     directory='hp_dir',
                     project_name='hp_kt')
```

你传递以下输入来定义tuner对象：

**hypermodel**
定义模型架构和优化器的函数。

**objective**
用于评估模型性能的训练指标。

**max_epochs**
模型训练的最大轮次数。

**factor**
轮次数和每个对阵组中模型数量的缩减因子。排名在前1/factor的模型被选中并进入下一轮训练。如果因子为2，则前一半将进入下一轮。如果因子为4，则前四分之一将进入下一轮。

**directory**
写入结果的目标目录，例如每个模型的检查点。

**project_name**
目标目录中所有保存文件的前缀。

在这里，你可以定义一个早停机制，如果验证准确率在五个轮次内没有改善，则停止训练：

```
early_stop = tf.keras.callbacks.EarlyStopping(
    monitor='val_accuracy',
    patience=5)
```

现在你已准备好通过Hyperband算法启动搜索。搜索完成后，它将打印出最佳超参数：

```
tuner.search(train_dataset,
             steps_per_epoch = STEPS_PER_EPOCH,
             validation_data = validation_dataset,
             validation_steps = VALIDATION_STEPS,
             epochs = 15,
             callbacks = [early_stop]
             )
```

### 获取最优超参数
best_hps = tuner.get_best_hyperparameters(num_trials=1)[0]

print(f"""
超参数搜索已完成。conv_1层的最优单元数为{best_hps.get('units')}，优化器的最优学习率为{best_hps.get('learning_rate')}，dense_1层的最优激活函数为{best_hps.get('dense_activation')}。
""")

如你所见，搜索完成后，`best_hps`包含了所有关于最优超参数值的信息。

当你在带有GPU的Colab笔记本中运行此示例时，通常需要大约10分钟才能完成。预期会看到类似这样的输出：

```
Trial 42 Complete [00h 01m 14s]
val_accuracy: 0.593999981880188

Best val_accuracy So Far: 0.6579999923706055
Total elapsed time: 00h 28m 53s
INFO:tensorflow:Oracle triggered exit
```

超参数搜索已完成。conv_1层的最优单元数为24，优化器的最优学习率为0.0013005004751682134，dense_1层的最优激活函数为relu。

此输出告诉我们，最优超参数如下：

- conv_1层的最优节点数为24。
- 优化器的最优学习率为0.0013005004751682134。
- dense_1层的最优激活函数选择为"relu"。

既然你已经获得了最优超参数，就需要使用这些值正式训练模型。Keras Tuner有一个名为`hypermodel.build`的高级函数，可以将此过程简化为单命令操作：

```
best_hp_model = tuner.hypermodel.build(best_hps)
```

之后，像第9章那样设置检查点目录：

```
MODEL_NAME = 'myCIFAR10-{}'.format(datetime.datetime.now().strftime("%Y%m%d-%H%M%S"))
print(MODEL_NAME)
checkpoint_dir = './' + MODEL_NAME
checkpoint_prefix = os.path.join(
    checkpoint_dir, "ckpt-{epoch}")
print(checkpoint_prefix)
```

你还需要像第9章那样设置检查点：

```
myCheckPoint = tf.keras.callbacks.ModelCheckpoint(
    filepath=checkpoint_prefix,
    monitor='val_accuracy',
    mode='max',
    save_weights_only=True,
    save_best_only=True
)
```

现在是时候使用`best_hp_model`对象启动模型训练过程了：

```
best_hp_model.fit(train_dataset,
                  steps_per_epoch=STEPS_PER_EPOCH,
                  validation_data=validation_dataset,
                  validation_steps=VALIDATION_STEPS,
                  epochs=15,
                  callbacks=[early_stop, myCheckPoint])
```

训练完成后，加载具有最高验证准确率的模型。由于`save_best_only`设置为`True`，最佳模型将是最新检查点中的那个：

```
best_hp_model.load_weights(tf.train.latest_checkpoint(
    checkpoint_dir))
```

现在`best_hp_model`已准备好用于服务。它使用最优超参数进行训练，并且权重和偏置是从产生最高验证准确率的最佳训练周期加载的。

## 总结

在本章中，你学习了如何改进模型构建和质量保证流程。

ML模型最常见且最重要的质量保证问题之一是公平性。公平性指标是一个工具，可以帮助你调查许多不同特征交互和组合中的模型偏差。在评估模型公平性时，你必须在训练数据中寻找模型偏差。在制定假设以调查任何模型偏差时，你还需要依赖领域专家获取上下文信息。在*泰坦尼克号*示例中，这个过程相当直接，因为很明显性别和阶级在决定每个人的生存机会方面发挥了重要作用。然而，在实践中，还有许多其他因素使事情复杂化，包括数据是如何收集的，以及数据收集的背景或条件是否有利于样本来源中的某个群体。

在模型构建过程中，超参数调整非常耗时。过去，你必须遍历每个潜在超参数值的组合来搜索最佳组合。然而，使用Keras Tuner库，一种相对先进的搜索算法——Hyperband，使用锦标赛括号式框架高效地进行搜索。在这个框架中，使用较弱超参数训练的模型会在训练周期完成之前被终止和移除。这减少了总搜索时间，最优超参数作为胜者出现。你所需要做的就是使用获胜组合正式训练相同的模型。

掌握了这些知识，你现在准备好将你的TensorFlow模型开发和测试技能提升到一个新的水平。

## 索引

A
AI公平性（Mahoney, Varshney 和 Hind），204
allreduce算法，157
API（应用程序编程接口），1
（另见Horovod API）
选择，120
feature_column，6
Keras，3，80
模型子类化，117-120
RESTful（表述性状态转移），184
tf.keras，3，7，98
tf.saved_model，9
异步参数服务器，155

回调对象
关于，130
EarlyStopping回调对象，138
模型检查点作为回调，175
ModelCheckpoint类，130-138
回调，8
子类，114
Chollet, Francois，3
CIFAR-10图像，105，131，140，147，173，176，184，195，220
类继承，117
类，将模型定义为类，117-120
分类阈值，205
CNTK（微软认知工具包），3
代码模式，用于实现Horovod API，171
列，37-42
命令终端，通过本地调用TensorBoard，146
COMPAS（矫正罪犯管理替代制裁分析）框架，204

B
批量大小，72
用于训练的批处理数据集，110
偏差分布，148
build_model函数，186
内置训练循环，122

C
__call__函数，115，119
混淆矩阵，78
容器，194
交叉验证
    准确率，147
    创建数据集，44
    流式数据，29
交叉列，42
CSV数据集，流式数据，23
CSV文件，将单个文件拆分为多个，19
自定义训练循环，创建和使用，123-127

D
数据
    封装分离，172
    摄取，11
    输入处理和转换，71-74
    加载，220-226
    流式传输，6，11
    使用Python生成器进行流式传输，12
数据增强，203
数据工程，6
数据不平衡，216
数据摄取管道，92
数据并行
    关于，154
    异步参数服务器，155
    同步allreduce，156
数据管道，85-102
    关于，85
    构建，109
    为NumPy数据构建输入管道，100
    构建tf.keras模型，96
    创建，88
    创建数据摄取管道，92
    下载图像，91
    下载文本数据，87
数据预处理，35-63
    关于，35
    创建交叉验证数据集，44
    创建字典，60
    创建反向字典，60
    编码列交互，42
    标记列，37-42
    准备图像数据进行处理，47-56
    准备表格数据进行训练，35-46
    准备文本数据进行处理，56-62
    启动模型训练过程，45
    对文本进行分词，57-59
    训练模型，53
    将图像转换为固定规格，51-53
数据存储和摄取，11-33
    关于，11
    使用tf.io创建文件模式对象，20
    创建流式数据集对象，21
    检查调整大小后的图像，30
JSON数据结构，17
组织图像数据，24
为文件名设置模式，18
将单个CSV文件拆分为多个CSV文件，19
流式交叉验证图像，29
流式CSV数据集，23
使用Python生成器进行流式数据传输，12
使用生成器流式传输文件内容，14-16
使用TensorFlow图像生成器，26
数据结构，JSON（JavaScript对象表示法），17
Databricks，160，171
数据集
    用于训练的批处理，110
    定义，6
    分布式，5
    检查，89，95
    结构，5
决策阈值，205
派生类，114
字典
    创建，60
    解包，28
目录
    定义，224
    设置，87，91
分布式数据集，5
分布式优化器，用于梯度聚合，175
分布式训练，153-182
    关于，8，153
    异步参数服务器，155
    用于实现Horovod API的代码模式，171
    数据并行，154-158
    用于梯度聚合的分布式优化器，175
    封装数据分离和分片过程，172
    封装模型架构，171
    Horovod API，169-181
    模型检查点作为回调，175
    工作节点之间的参数同步，174
    设置，160-163
    同步allreduce，156
    tf.distribute.MirroredStrategy类，158-169
    使用带有tf.distribute.MirroredStrategy的GPU集群，164-169
    使用Horovod API，176-181
Docker镜像，使用Docker运行TensorFlow Serving，194-200
双冒号（::）表示法，173
双斜杠（//），111
下载
    图像，91
    文本数据，87

E
即时执行，2
EarlyStopping回调对象，138
封装
    数据分离过程，172
    模型架构，171
    分片过程，172
编码列交互，42
enumerate函数，60
周期，8
示例数据/库，加载，98
感叹号（!），218
扩展，121

## F

factor, 224

fairness (参见 model fairness)

Fairness Indicators, 9

false positive, 211

feature cross, 216

feature_column API, 6

file content, streaming with generators, 14-16

file lists, streaming images with, using flow_from_dataframe method, 90-97

file pattern objects, creating using tf.io, 20

filenames, setting up patterns for, 18

fit function, 122

floating-point values, as hyperparameters, 219

floor division, 111

flow_from_dataframe method, streaming images with file lists using, 90-97

flow_from_directory method, 51

for loop, 15, 32

forward pass, 24

from_tensor_slices method, streaming NumPy arrays with, 97-102

## G

generators, streaming file content with, 14-16

get_file function, 87

GitHub, 66

glob library, 20

Google Colab Notebook, 8, 146, 220-226

GPU clusters, using with tf.distribute.MirroredStrategy class, 164-169

GPUs (graphic processing units), 8

gradient aggregation, distributed optimizer for, 175

grouping by class, 90

## H

hashed feature column, 42

HDF5 (h5) format, 184, 190

HDFS (Hadoop Distributed File System), 18

high-level frameworks, 3

Hind, Michael, AI Fairness, 204

Horovod API

- 关于, 8, 169
- 实现代码模式, 171
- 用于梯度聚合的分布式优化器, 175
- 使用其进行分布式训练, 176-181
- 封装数据分离过程, 172
- 封装模型架构, 171
- 封装分片过程, 172
- 模型检查点作为回调, 175
- 工作节点间的参数同步, 174

hyperband search, 220

hypermodel, 224

hyperparameter tuning

- 关于, 217
- 端到端, 219-226
- 浮点值作为超参数, 219
- 整数列表作为超参数, 218
- 项目选择作为超参数, 219

hyperparameters, 9, 204, 217

## I

ImageDataGenerator class, 51

images

- 通过迁移学习进行分类, 70-78
- 下载, 91
- 检查, 107-108
- 检查调整大小后的图像, 30
- 组织数据, 24
- 为处理做准备, 47-56
- 转换为固定规格, 51-53

IMDB (Internet Movie Database), 86

imperative API style, 7, 103, 117-120

importing libraries, 220-226

Inception model, 47

index_to_char, 62

inheritance, 114-117

inherited class, 114

__init__ function, 118

Input layer, 69

input pipeline, building for NumPy data, 100

input processing, data transformation and, 71-74

invoking

- 通过 Colab Notebook 调用 TensorBoard, 146
- 通过本地命令终端调用 TensorBoard, 146
- 通过本地 Jupyter Notebook 调用 TensorBoard, 145

## J

JSON (JavaScript Object Notation) data structures, 17

Jupyter Notebook, invoking TensorBoard by local, 145

## K

Keras API, 3, 80

Keras Tuner library, 204, 218, 220, 225

key-value pairs, 61

keyword arguments, 51

## L

label distribution, inspecting, 106

lazy execution, 2, 23

learning process, visualizing using TensorBoard, 148

learning rate, 217

libraries, importing, 220-226

loading

- 数据, 220-226
- 示例数据/库, 98

load_data function, 98

loss calculation, 12

## M

Mahoney, Trisha, AI Fairness, 204

mapping output to plain text format, 76

marking columns, 37-42

master routine, 154

matplotlib library, 99

max_epochs, 224

minibatch gradient descent, 12

mirroring, 160

model architecture, encapsulating, 171

model bias, 204

model checkpoint, as callback, 175

model creation styles, 103-127

- 创建和使用自定义训练循环, 123-127
- 将模型定义为类, 117-120
- 命令式 API, 117-120
- 继承, 114-117
- 检查图像, 107-108
- 检查标签分布, 106
- 加载 CIFAR-10 图像, 105
- 使用内置训练循环, 122
- 使用符号式 API, 104-114

- 使用 TensorFlow Hub 实现, 74
- 使用 tf.keras applications 实现, 81
- 导入库, 220-226
- 整数列表作为超参数, 218
- 项目选择作为超参数, 219
- 加载数据, 220-226
- 模型公平性, 205-217
- 过拟合, 8, 147
- 渲染 Fairness Indicators, 210-217
- 要求, 71
- 保存为 h5 格式, 190
- 保存为 pb 格式, 191
- 选择格式, 193
- 风格, 7
- 训练, 45, 53
- 训练和评分, 206
- 权重, 149

model fairness

- 关于, 205
- 公平性评估, 208
- 模型训练和评分, 206
- 渲染 Fairness Indicators, 210-217

model serialization

- 关于, 184-191
- 将模型保存为 h5 格式, 190
- 将模型保存为 pb 格式, 191
- 选择模型格式, 193

Mouat, Adrian, Using Docker, 194

my_generator function, 14

model subclassing API, 117-120

ModelCheckpoint class, 130-138

models, 1 (另见 TensorFlow models)

- 关于, 203
- 构建, 111-114
- 定义为类, 117-120
- 端到端超参数调优, 219-226
- 公平性评估, 208
- 从 tf.keras applications 微调, 82
- 浮点值作为超参数, 219
- 超参数调优, 217

## N

natural language processing (NLP), 56

Nielsen, Aileen, Practical Fairness, 204

NumPy arrays

- 关于, 5
- 为其构建输入管道, 100
- 检查, 99
- 使用 from_tensor_slices 方法流式传输, 97-102

## O

objective, 224

open source data, 5

Optional layer, 70

output, 75

Output layer, 70

overfitting, 129

reusable model elements, 65-84

- 关于, 65
- 基本 TensorFlow Hub 工作流程, 65-70
- 创建混淆矩阵, 78-80
- 数据转换和输入处理, 71
- 定义输出, 76
- 通过迁移学习进行图像分类, 70-78
- 将输出映射为纯文本格式, 76
- 使用 TensorFlow Hub 实现模型, 74
- 模型要求, 71
- 使用 tf.keras applications 模块获取预训练模型, 80

## P

Paperspace, 160

parallel command, 19

parameter servers, 156

parameter synchronization, among workers, 174

patterns, setting up for filenames, 18

Pima Indian Diabetes Dataset, 14

plain text format, mapping output to, 76

Practical Fairness (Nielsen), 204

pretrained models, using tf.keras application module for, 80

print function, 16

processing

- 为处理做准备, 56-62
- 为处理准备图像数据, 47-56
- 为处理准备文本数据, 56-62

project_name, 224

protobuf (pb) format, 184, 191

Python generators, streaming data with, 12

## R

reverse dictionary, 60

RGB color channel, 51

ring-allreduce algorithm, 157

rank function, 170, 173

reader function, 15

residual neural network (ResNet), 26

ResNet feature vector, 69, 70-78

ResNet model, 47, 51, 66

RESTful (Representational State Transfer), 184

return statement, 14

## S

scoring models, 206

shard, 154

sharding process, encapsulating, 172

size function, 170, 173

specification, transforming images to fixed, 51-53

splitting single CSV files into multiple CSV files, 19

standardization, 47

streaming

- 数据集对象, 21
- 使用 flow_from_dataframe 方法通过文件列表流式传输图像, 90-97
- 使用 from_tensor_slices 方法流式传输 NumPy 数组, 97-102

streaming data

- 交叉验证图像, 29
- CSV 数据集, 23
- 使用生成器流式传输文件内容, 14-16
- 使用 text_dataset_from_directory 函数流式传输文本文件, 86-90
- 使用 Python 生成器, 12

stream_file function, 16

symbolic API style, 7, 103, 104-114

synchronous allreduce, 156

## T

text data, downloading, 87

text embedding, 67

text files, streaming with text_dataset_from_directory function, 86-90

text generation model, 57

text_dataset_from_directory function, streaming text files with, 86-90

tf.distribute.MirroredStrategy class

- 关于, 158
- 设置分布式训练, 160-163
- 使用 GPU 集群, 164-169

tabular data, preparing for training, 35-46

TensorBoard

- 关于, 140-144
- 通过 Colab Notebook 调用, 146
- 通过本地命令终端调用, 146
- 通过本地 Jupyter Notebook 调用, 145
- 使用其可视化学习过程, 148
- 使用其可视化模型过拟合, 147

tf.io, creating file pattern objects using, 20

tf.keras API, 3, 7, 98

tf.keras application module, using for pretrained models, 80

tf.keras model, 96

tf.saved_model API, 9

TFH (TensorFlow Hub)

- 关于, 4, 53
- 定义, 66
- 使用其进行模型实现, 74
- 工作流程, 65-70

TFS (TensorFlow Serving)

- 关于, 9, 193
- 使用 Docker 镜像运行, 194-200
- 使用其对测试数据进行评分, 197

TensorFlow

- 关于, 1
- TensorFlow 2 中的改进, 2
- Keras, 3
- 可重用模型, 4
- TensorFlow 数据集库, 5
- TensorFlow Image Generator, 26
- TensorFlow 模型, 183-201
  - 关于, 183
  - 模型序列化, 184-193
  - 保存为 h5 格式, 190
  - 保存为 pb 格式, 191
  - 选择模型格式, 193
- TensorFlow Serving (TFS), 9, 193-200

Theano, 3

tokenization, 56-59

TPUs (Tensor Processing Units), 8

training, 1 (另见 distributed training)

- 为训练批处理数据集, 110
- 创建和使用自定义循环, 123-127

## U

- Uber，8
- 唯一函数，106
- 使用 Docker（Mouat），194

## V

- 验证指标，147
- Varshney, Kush R.，AI 公平性，204

## W

- wget 命令，91
- with open 命令，15
- 工作进程，参数同步，174
- 工作流，TFH（TensorFlow Hub），65-70

## Y

- yield 语句，14，16

## 关于作者

KC Tung 是微软的云解决方案架构师，专注于在企业云架构中设计和交付机器学习与 AI 解决方案。他帮助企业客户进行用例驱动的架构设计、云端 AI/ML 模型开发/部署，以及根据其需求进行最合适的技术选型与集成。他是微软认证的 AI 工程师和数据工程师。他拥有德克萨斯大学西南医学中心分子生物物理学博士学位，并曾在 2018 年旧金山 O'Reilly AI 大会和 2019 年圣何塞 O'Reilly TensorFlow World 大会上发表演讲。

## 版权页

*TensorFlow 2 Pocket Reference* 封面上的动物是蓝非鲫（*Oreochromis aureus*），原产于非洲北部和西部以及中东地区的淡水和半咸水系统。

蓝非鲫是一种略带蓝色的鱼，腹部颜色较浅。成年鱼平均体长超过一英尺，体重可达五到六磅。它们主要以植物为食，但也吃浮游生物，幼鱼则以无脊椎动物为食。在人工饲养条件下，它们的寿命可达十年。

这些鱼是口育鱼：雌鱼产卵（一次产卵几十到一百枚）后，会将卵含在口中保护，直到几天后孵化。新孵化的鱼苗会以母鱼口腔内壁分泌的物质为食。这些分泌物可以将免疫力从母鱼传递给鱼苗。

由于罗非鱼生长迅速、以廉价的植物为食，并且适应拥挤的养殖环境，它们非常适合水产养殖，目前在全球一百多个国家都有养殖。随着食用鱼的健康益处推动全球鱼类需求的增长，罗非鱼的消费量呈指数级增长：近年来，全球这种鱼的消费量超过六百万吨。罗非鱼现在已成为世界上最常见的食用鱼之一。

蓝非鱼作为食用鱼已被引入世界各地的水道，包括美国的许多地区。在那里，它已被证实是一种具有破坏性的入侵物种，导致本地鱼类和贻贝物种数量减少。O'Reilly 封面上的许多动物都濒临灭绝；它们对世界都很重要。

彩色封面插图由 Karen Montgomery 绘制，基于 Richard Lydekker 的《皇家自然史》（1893）中的一幅黑白版画。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。