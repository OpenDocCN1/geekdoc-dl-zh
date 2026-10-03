

# 亚马逊 SageMaker 的最佳替代品[用于实验跟踪和模型管理]

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/amazon-sagemaker-alternatives>

机器学习项目远比典型的软件项目复杂。与主要涉及编写和测试一些代码的软件项目相比，ML 项目遵循一个迭代过程，需要大量的实验。ML 项目失败不仅仅是因为代码错误，还因为概念漂移、超参数值的不良调整以及错误的模型架构。[追踪机器学习模型](/web/20220926082702/https://neptune.ai/experiment-tracking)帮助[数据科学家和 ML 工程师](/web/20220926082702/https://neptune.ai/blog/ml-engineer-vs-data-scientist)处理这类问题。市场上有许多工具可以帮助专业人员跟踪模型实验及其管理。

在本文中：

- 我们将看看这一类别中最流行的工具之一— [AWS SageMaker](/web/20220926082702/https://neptune.ai/vs/sagemakerstudio) 及其功能。
- 我们还将讨论 AWS SageMaker 存在不足的几种情况，以及我们可以参考的替代方案。

## AWS SageMaker 概述

[Amazon SageMaker](https://web.archive.org/web/20220926082702/https://aws.amazon.com/sagemaker/) 是一项完全托管的服务，为每个开发人员和数据科学家提供了准备、构建、训练和部署机器学习模型的能力，没有任何麻烦。SageMaker 负责所有复杂的过程，并使其用户更容易开发高质量的模型。为了使模型可以投入生产，并通过机器学习模型创造价值，数据科学家和 ML 工程师定期训练数千个不同版本的模型，以找到最准确的模型。

当 ML 团队必须处理成千上万的工作，跟踪不同的度量标准，比较不同实验的结果等时，创建模型并找到最佳模型可能是一项乏味的工作。Amazon SageMaker 在一个罩下包含不同的功能，可以帮助机器学习服务的端到端处理。

[亚马逊 SageMaker 实验](https://web.archive.org/web/20220926082702/https://docs.aws.amazon.com/sagemaker/latest/dg/experiments.html)和[模型监控](https://web.archive.org/web/20220926082702/https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)是亚马逊 SageMaker Studio 集成的两项功能。ML 工程师可以很容易地运行查询来可视化模型、性能指标和任何概念漂移，如果有的话。它还提供了[模型注册表](https://web.archive.org/web/20220926082702/https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html)功能，用户可以在其中识别模型实例——以前的模型元数据、训练指标、超参数等。

### 如何在亚马逊 SageMaker 中管理实验

[SageMaker 实验](https://web.archive.org/web/20220926082702/https://docs.aws.amazon.com/sagemaker/latest/dg/experiments.html)自动跟踪每次实验迭代的输入、参数、配置和结果。它与 SageMaker Studio 集成在一起，并提供可视化功能来查看实验，根据关键指标进行比较，并决定哪一个是性能最佳的模型。它支持跟踪所有用于创建模型的工件，并且用户可以轻松地重新访问模型以进行故障诊断或审计。

**组织实验**—它为用户组织模型实验提供了一种结构化的方式。一个实验可以有多个试验，一个试验是运行 ML 模型所需的输入资产的集合。通过 SageMaker 实验，用户可以对每个机器学习迭代进行分组，然后确定哪个试验产生了最好的模型。

![AWS SageMaker: experiments](img/1de6586d6c322f5169d591a01f113dcb.png)

*AWS SageMaker: experiments | [Source](https://web.archive.org/web/20220926082702/https://aws.amazon.com/blogs/aws/amazon-sagemaker-studio-the-first-fully-integrated-development-environment-for-machine-learning/)*

- **跟踪实验**–有两种方法可以使用此功能跟踪实验——自动和手动。它可以自动记录和跟踪独立的训练、批量转换、所有实验工件，包括数据集、算法、超参数和度量等。对于手动跟踪，SageMaker 提供了跟踪 API 来在笔记本上本地记录和跟踪 ML 实验。
- **比较和评估实验**—使用 SageMaker Studio，用户可以使用度量图表和图形比较多个实验。这些实验可视化随着实验的进行而实时更新。
- **SageMaker AutoPilot**—AutoPilot 自动构建、训练和调整 ML 模型。这消除了繁重的工作，并自动探索不同的实验以找到最佳模型。

### 如何在亚马逊 SageMaker 中监控你的模型

[SageMaker 模型监控](https://web.archive.org/web/20220926082702/https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)自动监控生产中的机器学习模型，如果出现任何不准确的预测和数据漂移，可以提醒 ML 工程师。

根据 2010 年的一些数据训练的模型在 2021 年运行时可能会失败，因为输入数据的统计性质会逐渐改变，最终会影响模型的准确性。它还有助于识别机器学习模型中的任何潜在偏差。用户可以使用预构建的模型监控功能，也可以根据自己的需求进行编辑。SageMaker 为模型监控提供了以下功能：

![AWS SageMaker: model monitoring](img/6d4b6df6e08d41c1d6b7ea5cb5d3b61b.png)

*AWS SageMaker: model monitoring | [Source](https://web.archive.org/web/20220926082702/https://aws.amazon.com/blogs/aws/amazon-sagemaker-studio-the-first-fully-integrated-development-environment-for-machine-learning/)*

**数据质量**—用户可以创建基准作业并分析输入数据集。这些基线作业可以计算基线模式约束和统计数据。监控数据质量有助于了解模型是否开始失去准确性。

- **模型质量**—模型质量可以使用性能指标进行监控。用户可以将模型的预测与实际情况进行比较。
- **偏差漂移**–SageMaker 用户可以定期监控模型的偏差。当训练数据不同于实时数据时，可能会引入偏差。
- **特征归因漂移**–与偏差漂移类似，使用特征归因漂移，用户可以查看单个特征，并比较训练数据和实时数据的排名。

### 亚马逊 SageMaker 模型注册表

[亚马逊 SageMaker 模型注册中心](https://web.archive.org/web/20220926082702/https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html)帮助对模型的不同版本进行编目。用户可以按照几个步骤注册模型版本，然后将其部署到生产环境中。下面是使用模型注册中心可以完成的事情：

- 创建模型目录，将模型的不同版本打包在一起。
- 管理模型版本。
- 将元数据与模型相关联。
- 跟踪一组中的所有模型。

## AWS SageMaker 什么时候不是最佳选择？

![AWS SageMaker: model groups and registry](img/fd61ecbacd589676b2b650b4c75bbba4.png)

*AWS SageMaker: model groups and registry | [Source](https://web.archive.org/web/20220926082702/https://docs.aws.amazon.com/sagemaker/latest/dg/images/model_registry/model-version-details.png)*

AWS SageMaker 为其用户提供了对其机器学习模型和维护的完全控制。这有助于客户专注于创造价值，而不是不断检查他们的模型。尽管 AWS 是一个非常受欢迎的选择，但它在很多事情和很多情况下都是失败的：

**灵活性**—AWS SageMaker 具有多种功能，可帮助用户跟踪和比较模型实验，但它们都是一个生态系统（即 AWS SageMaker）的一部分，不能单独使用。这是它的不足之处，因为它没有为不同专业水平的用户提供灵活性，这些用户只希望利用少数几个功能，并且只对跟踪实验和发现哪个模型是最好的感兴趣。

- **费用**—AWS SageMaker 可免费使用 AWS 免费层服务。尽管免费层有一些限制，但用户可以使用一些基本服务和有限的功能。如果用户超出基线，AWS 会相应收费。与其他可用的解决方案相比，AWS 非常昂贵，并且随着用户继续消费更多的服务，成本会呈指数级增长。AWS SageMaker 实例比同等的 AWS EC2 实例[贵 40%](https://web.archive.org/web/20220926082702/https://stackoverflow.com/questions/52198660/which-is-lower-cost-sagemaker-or-ec2)。
- **模型比较**–通过 AWS SageMaker，用户可以比较多个 ML 作业，尽管它支持的视觉效果和数据类型数量有限。它不提供不同实验的表格比较，用户不能一次比较 3 个以上的实验。用户不能使用笔记本或代码记录自定义比较。
- **强制工作流**–AWS 最初是一家云服务提供商，现在已经增加了多种 ML 功能。AWS SageMaker 不仅仅是一个服务，而是一个端到端的平台，让用户创建 ML 管道。这有点像一个封闭的盒子，用户只能在 AWS 的能力范围内工作，例如 ML 模型和相关资产存储在 S3 上，这使得很难与他人分享结果。
- **文档和社区支持**—SageMaker 提供了大量的设置文档，但这些文档令人困惑，而且需要花费时间才能找到正确的指南或教程。尽管 SageMaker 已经存在了一段时间，但在 StackOverflow 这样的平台上很难找到在线解决方案。每次你在网上搜索答案的时候，你都会发现 AWS 网页上只有教程和博客，它们可能并不相关。用户能做的最好的事情就是查看 Python SDK 代码或联系 AWS 支持。用户也可以在 AWS 论坛上发布他们的问题，但可能需要一段时间才能得到答案。

总的来说，当您的企业或团队已经使用 AWS 时，AWS SageMaker 是一个很好的工具。市场上还有其他高级工具，它们可以通过广泛的集成阵容为客户提供最佳体验。这些工具也更加简单，可移植，允许用户访问 SageMaker。

## 亚马逊 SageMaker 替代品

### 1. Neptune.ai

[Neptune.ai](/web/20220926082702/https://neptune.ai/) 是一个 ML [元数据存储库](/web/20220926082702/https://neptune.ai/blog/ml-metadata-store)，它提供了一个单一的位置来记录、存储、显示、组织、比较和查询所有的模型构建元数据。这个 [ML 元数据](https://web.archive.org/web/20220926082702/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display)包括度量、超参数、学习曲线、训练代码、配置文件、控制台日志、诊断图表、模型版本、数据集版本等等。

记录的 ML 元数据用于[实验跟踪](https://web.archive.org/web/20220926082702/https://docs.neptune.ai/how-to-guides/experiment-tracking)和[模型注册](https://web.archive.org/web/20220926082702/https://docs.neptune.ai/how-to-guides/model-registry)。它使 ML 工程师和数据科学家能够在实验运行时监控实验，并跟踪指标、参数等。Neptune.ai 提供了一个非常友好的用户体验，允许用户搜索、分组和比较实验。用户可以很容易地[与他们的团队成员](https://web.archive.org/web/20220926082702/https://docs.neptune.ai/you-should-know/collaboration-in-neptune)分享结果。

#### Neptune.ai 的优势

- 它提供了与 25 种以上不同工具的简单无缝集成。
- 团队可以轻松协作、共享报告和见解等。
- 它有一个非常直观和灵活的用户界面，允许用户根据自己的选择可视化和安排数据。
- Neptune.ai 存储了大部分元数据及其版本，可以帮助用户重现模型。
- 用户可以选择使用不同的过滤器搜索实验和数据。

#### 模型跟踪和管理的主要功能

##### 实验跟踪

通过 [Neptune.ai 的实验跟踪](/web/20220926082702/https://neptune.ai/product/experiment-tracking)，用户可以在一个地方轻松记录任何模型对象，并显示它们以供监控。用户可以在任何地方运行实验——在个人笔记本电脑、云、笔记本电脑等。但仍然能够使用托管版本或内部部署将结果整合到一个地方。

在对比实验时，平台会自动将差异显示在表格中。用户还可以利用交互式性能图表来清楚地了解每个实验。可以将比较视图保存为仪表板，供以后使用，或者与其他利益相关者一起研究和共享结果。

[![Neptune: experiment tracking](img/0b1ca10c80ebfbeef242ebab3a85b5bb.png)](https://web.archive.org/web/20220926082702/https://i0.wp.com/neptune.ai/wp-content/uploads/Alternatives-to-Amazon-SageMaker-for-Experiment-Tracking-and-Model-Management_2.png?ssl=1)

*Neptune.ai: experiment tracking | [Source](https://web.archive.org/web/20220926082702/https://app.neptune.ai/common/project-cv/e/PROJCV-103/dashboard/model-a72c0f5f-76e0-4386-b960-b186427a8b91)*

此外，所有记录的对象和比较视图都可以提取到本地机器上。用户甚至可以在几个月后回到实验中，并且可以在任何需要的时候访问这些实验。更多细节请查看 Neptune.ai 的[概述](/web/20220926082702/https://neptune.ai/product/experiment-tracking)。

[![Neptune: comparing experiments](img/c1c5154aa8dfdb728a07d53ff8afb20a.png)](https://web.archive.org/web/20220926082702/https://i0.wp.com/neptune.ai/wp-content/uploads/Alternatives-to-Amazon-SageMaker-for-Experiment-Tracking-and-Model-Management_9.png?ssl=1)

*Neptune.ai: comparing experiments | [Source](https://web.archive.org/web/20220926082702/https://app.neptune.ai/common/project-cv/experiments?compare=KwdgNAzAHEA&split=cmp&dash=leaderboard&viewId=46a5f9b7-26ad-4dc1-a7ae-d571ca246c3c)*

##### 模型注册表

[Neptune.ai 中的模型注册表](/web/20220926082702/https://neptune.ai/product/model-registry)帮助用户存储不同版本的机器学习模型和建模元数据。这允许用户在中央模型注册中心组织模型。它存储任何模型的每个训练版本以及数据集、代码和参数，这有助于重现、重新运行和部署模型。

### 2. 彗星

