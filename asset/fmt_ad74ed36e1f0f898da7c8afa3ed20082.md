

# 使用 Kedro 构建和管理数据科学管道

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/data-science-pipelines-with-kedro>

通过机器学习的强大功能，数据科学有望在所有行业产生巨大的商业价值。然而，[Gartner](https://web.archive.org/web/20220926103904/https://www.gartner.com/en/newsroom/press-releases/2021-11-22-gartner-forecasts-worldwide-artificial-intelligence-software-market-to-reach-62-billion-in-2022)最近的一份报告显示，尽管有足够的数据和意图，但大多数数据科学项目都无法超越实验。

为了释放数据科学的全部潜力，机器学习模型需要作为可扩展的端到端系统部署在现实世界中，并自动管理。最大化数据科学影响的愿望导致了机器学习操作（[MLOps](/web/20220926103904/https://neptune.ai/blog/mlops)）的兴起，这是一套用于构建、维护和监控机器学习生产系统的最佳实践。

作为 MLOps 的一部分，数据科学管道形成了有效部署和使用机器学习模型的基础。本文探讨了数据科学管道（专注于机器学习）背后的**概念**，以及如何利用开源框架 Kedro 来创建一个**。**

## 什么是数据科学管道？

顾名思义，数据科学管道包括各种组件的无缝链接，以促进数据按预期顺利移动。

如果我们在网上搜索数据科学管道，我们会看到令人眼花缭乱的管道设计。好消息是，我们可以将这些管道归结为六个核心要素：

1. 数据检索和摄取
2. 数据准备
3. 模型训练
4. 模型评估和调整
5. 模型部署
6. 监控

上图说明了这六个组件是如何连接起来形成一个管道的，在这个管道中，机器学习模型可以在生产环境中提供最佳结果。

![Data science pipeline](img/163e6ef25189539e55f88db18fe345e2.png)

*Data science pipeline | Source: Author*

让我们仔细看看这些组件：

### 数据检索和摄取

数据是所有数据科学项目的生命线，因此第一步是从各种数据源中识别相关的原始数据。

- 这一步比听起来更具挑战性，因为数据通常以不同的格式存储在不同的孤岛中（例如，第三方来源、内部数据库）。
- 一旦所需的数据集被正确识别，它们就被提取并整合到一个中心位置，以供下游处理。

### 数据准备

来自数据的洞察力的质量取决于数据质量本身。因此，数据准备花费最多的时间和精力也就不足为奇了。

- 用于数据准备的技术基于手边的任务（例如，分类、回归等），并包括[数据清理](/web/20220926103904/https://neptune.ai/blog/data-cleaning-process)、数据转换、特征选择和[特征工程](/web/20220926103904/https://neptune.ai/blog/feature-engineering-in-machine-learning)等步骤。

### 模型训练

现在，我们已经准备好使用准备好的数据在训练数据集上运行机器学习。

[模型训练](/web/20220926103904/https://neptune.ai/blog/top-10-best-machine-learning-tools-for-model-training)是模型在数据中潜行，学习潜在的模式。经过训练的模型将被表示为从数据中捕获模式信息的统计函数。

- 要实现的机器学习模型的选择取决于实际任务、数据的性质和业务需求。

### 模型评估和调整

一旦模型训练完成，评估其表现是至关重要的。评估是通过让模型对它以前从未见过的数据集运行预测来完成的。它代表了它在现实世界中的表现。

- 评估指标有助于指导优化模型性能所需的更改（例如，选择不同的模型、调整超参数配置等）。
- 机器学习开发周期是高度迭代的，因为有许多方法可以基于度量和错误分析来调整模型。

### 部署

一旦我们确信我们的模型可以提供出色的预测，我们就通过将它部署到生产环境中来将模型暴露给实际的操作。

[![Example of a model management system using Neptune.ai](img/1f911eb1be6da8a461292a52af81372d.png)](https://web.archive.org/web/20220926103904/https://neptune.ai/building-and-managing-data-science-pipelines-with-kedro3)

*Example of a model management system using Neptune.ai |* [*Source*](https://web.archive.org/web/20220926103904/https://app.neptune.ai/common/example-project-tensorflow-keras/experiments?compare=JwGgzEA&split=tbl&dash=artifacts&viewId=44675986-88f9-4182-843f-49b9cfa48599&base=TFKERAS-9&to=TFKERAS-12)

模型部署（又名服务）是将模型集成到生产环境中的关键步骤，在生产环境中，模型接收实际数据并为数据驱动的业务决策生成输出。

### 监控

虽然看起来我们已经成功地完成了模型部署，但是我们离完成还有一段距离。

为了保持一个强大且持续运行的数据科学管道，最重要的是我们要监控它在部署后的表现。

除了模型性能和数据质量，监控指标还可以包括操作方面，如[资源利用率和模型延迟](https://web.archive.org/web/20220926103904/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display#hardware-consumption)。

- 在成熟的 MLOps 设置中，我们可以根据预测性能或新数据的可用性触发新的模型训练迭代。
- 需要强调的重要一点是，数据科学管道是动态的，需要迭代改进，以确保持续的稳健性和准确性。

在前面的六个核心管道组件的图表中，我们看到了几个虚线箭头连接到管道的前面的元素。这些箭头反映了我们更新组件以响应监控指标变化时所需的各种迭代。

[![Arize-drift-monitor](img/9fe25bb62d6b0b831ec7bafa46517b21.png)](https://web.archive.org/web/20220926103904/https://neptune.ai/blog/ml-model-monitoring-best-tools/arize-drift-monitor)

**Example drift monitor in Arize | [Source](https://web.archive.org/web/20220926103904/https://arize.com/)**

例如，假设输入客户数据的年龄分布在最近几周越来越不均匀。在这种情况下，团队应该考虑检查数据准备步骤，或者根据新数据重新训练模型。

## 数据科学管道的重要性

首先理解数据科学管道的重要性和好处至关重要，因为它们需要努力构建。

这些管道的目标是创建一个系统化的工作流程，将原始数据以自动化和可重复的方式转化为可操作的业务洞察。

它的重要性来自于自动化数据科学开发周期中的手动步骤，这些步骤是重复的、劳动密集型的、容易出错的和耗时的。

这种简化的数据移动允许数据科学家专注于他们最擅长的事情，即改进数据和模型，而不用担心数据流、算法更新和模型部署的工程方面。

以下是数据科学管道可以带来的商业优势：

- 加快数据驱动的决策制定，以响应不断变化的业务需求和客户偏好。
- 通过将数据从孤岛整合到单个目的地，释放新的机会和全面的洞察力。
- 确保数据洞察力的一致性、可再现性和质量。
- 简化了向机器学习系统中引入新的商业想法和需求。

## 数据科学管道用例

数据科学管道是行业不可知的，因此我们可以预计它们可能会在不同的领域带来巨大的好处。

以下是行业中实施的数据科学管道的一些真实示例：

**软件行业** — [Dropbox](https://web.archive.org/web/20220926103904/https://dropbox.tech/machine-learning/creating-a-modern-ocr-pipeline-using-computer-vision-and-deep-learning) 建立了一个现代光学字符识别管道，以创建移动文档扫描功能。

**运输行业** — [Lyft](https://web.archive.org/web/20220926103904/https://eng.lyft.com/introducing-flyte-cloud-native-machine-learning-and-data-processing-platform-fb2bb3046a59) 利用内部管道框架来加速机器学习和数据协调，以实现定价、位置和到达时间估计等核心乘车功能。

**保险行业** — [USAA](https://web.archive.org/web/20220926103904/https://cloud.google.com/blog/products/ai-machine-learning/usaa-and-google-cloud-transform-insurance-operations) 利用机器学习管道，通过创建一项服务来绘制应该修理或更换的受损车辆零件的照片，从而改善汽车索赔处理。

![Creating a modern ocr pipeline using computer vision and deep learning](img/dd82f421d8fa890e70181e5924c56bc7.png)

*Creating a modern OCR pipeline using computer vision and deep learning | [Source](https://web.archive.org/web/20220926103904/https://dropbox.tech/machine-learning/creating-a-modern-ocr-pipeline-using-computer-vision-and-deep-learning)*

**医疗保健行业** — 英国[国家卫生系统（NHS）](https://web.archive.org/web/20220926103904/https://link.springer.com/article/10.1007/s10994-020-05921-4#Ack1) 开发并部署了一套机器学习管道，作为新冠肺炎国家医院容量规划系统的一部分。

## Kedro 是什么？

看到数据科学管道可以带来的巨大价值后，让我们探索如何实现它们，并将这些理论优势转化为系统现实。

对管道重要性的认识促进了一些有效建设和管理管道的框架的发展。Kedro 就是这样一个框架，这是本文的重点。

[Kedro](https://web.archive.org/web/20220926103904/https://kedro.readthedocs.io/en/stable/01_introduction/01_introduction.html) 是一个开源的 Python 框架，用于创建可复制、可维护和模块化的数据科学代码。该框架有助于加速数据流水线，增强数据科学原型，并促进流水线的可再现性。

Kedro 将软件工程概念应用于开发生产就绪的机器学习代码，以减少成功部署模型所需的时间和精力。

它的影响是通过消除低质量代码的重新设计工作和无缝协作的项目模板的标准化来实现的。

让我们看看 Kedro 中的应用概念：

- **再现性**：准确一致地跨不同管道运行和环境重新创建工作流程步骤的能力。
- **模块化**：将大的代码块分解成更小的、独立的、易于理解的单元，这些单元易于测试和修改。
- **可维护性**：使用标准代码模板，允许团队成员容易理解和维护任何项目的设置，从而促进协作开发的标准化方法。
- **版本控制**：精确跟踪每个项目的每个管道运行中使用的数据、配置和机器学习模型。
- **文档**：清晰结构化的代码信息，便于阅读和理解。
- **无缝打包**：允许数据科学项目被记录并有效地运送到生产中（使用诸如 Airflow 或 Docker 之类的工具）。

## 为什么选择 Kedro？

将数据科学项目从试点开发带入生产的过程充满了挑战。

一些重大困难包括：

- 需要为生产环境重写代码，导致项目严重延迟。
- 项目结构可能是杂乱无章和不连贯的，这给协作带来了挑战。
- 难以追踪的数据流。
- 过于冗长且难以测试或重用的功能。
- 难以理解的函数之间的关系。

QuantumBlack 团队开发了 Kedro 来应对上述挑战。它诞生于一个共同的信念，即数据科学代码应该从一开始就为生产做好准备，因为它是成功管道部署的严格起点。

## 真实世界中的 Kedro

和所有项目一样，证据就在布丁里。以下是 Kedro 在现实应用中成功使用的一些例子：

- [美国宇航局](https://web.archive.org/web/20220926103904/https://github.com/nasa/ML-airport-taxi-out)利用 Kedro 作为其基于云的预测引擎的一部分，预测空域内受阻和无障碍滑行的持续时间。
- 在 Kedro 的帮助下，JungleScout 加快了 18 次销售估算模型的培训和评审。
- [Telkomsel](https://web.archive.org/web/20220926103904/https://medium.com/life-at-telkomsel/how-we-build-a-production-grade-data-pipeline-7004e56c8c98) 使用 Kedro 运行数百个功能工程任务，并在其生产环境中服务数十个机器学习模型。
- [Element AI](https://web.archive.org/web/20220926103904/https://medium.com/quantumblack/element-ai-uses-kedro-to-apply-research-and-develop-enterprise-ai-models-bbbf2e3ff722) 通过在他们的调度软件中利用 Kedro 来测量历史性能和创建回放场景，提高了他们的工作效率。

## 为异常检测构建数据科学管道

现在我们已经了解了 Kedro，让我们进入激动人心的部分，通过一个实际动手的例子来工作。

该项目用例围绕财务欺诈检测展开。我们将使用**隔离森林**作为我们的机器学习模型，构建一个**异常检测管道**，来识别信用卡交易中的异常。

[信用卡交易数据](https://web.archive.org/web/20220926103904/https://github.com/Fraud-Detection-Handbook)从 Worldline 和[机器学习小组](https://web.archive.org/web/20220926103904/http://mlg.ulb.ac.be/)的合作中获得。这是对真实世界信用卡交易的真实模拟，旨在包括复杂的欺诈检测问题。

下面的可视化展示了我们最终的异常检测管道将会是什么样子，并作为我们将在以下部分构建的**蓝图**。

随意查看这个项目的 [**GitHub repo**](https://web.archive.org/web/20220926103904/https://github.com/kennethleungty/Anomaly-Detection-Pipeline-Kedro) 来跟随这个演练。

## Kedro 管道

