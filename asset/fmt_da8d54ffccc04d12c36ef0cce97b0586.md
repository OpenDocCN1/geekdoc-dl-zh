
## 增强的可再现性

由于 Domino Data Lab 自动跟踪代码、使用的工具、框架和包的变化，显示可再现的结果变得更加容易。您可以向客户端团队提供在他们那边部署模型或在将来更新模型所需的所有信息。

## 企业级安全

机器学习模型有一个复杂的架构，这使得它更难保护它们免受漏洞和恶意攻击。Domino Data Lab 提供了一个环境，在这个环境中，可定制的权限可以安全地保护每个数据科学操作、单点登录（`SAML` 或 `OIDC`）和凭证传播。

## 可审计的环境

Domino Data Lab 使监控模型如何随时间变化变得容易。它跟踪变更的历史，并使您能够追溯到管道的任何阶段，以满足必要的法规。

## 强大的集成

该工具集成了许多流行的协作、数据科学和项目管理工具，如吉拉、谷歌云、`AWS`、英伟达等。

### 4. 数据处理机

[Datatron](https://web.archive.org/web/20221206003956/https://www.datatron.com/) 是一个用于 AI 模型操作和模型治理的集中式平台。它将帮助您自动化模型部署、监控、治理，并跨不同部门标准化流程。

以下是 Datatron 对于模型治理的一些关键特性：

#### Dashboard

`Dashboard` 选项卡让您有机会概述 ML 模型的健康状况，而不必深入了解细节。您可以为模型调查设置定制的度量和参数。例如，您可以监控使用的 `CPU`、内存等。

![Tools for ml model governance - datatron](img/26ddbcba40d849fe73545884be5c0165.png)

*Monitor model health with Datatron dashboard I [Source](https://web.archive.org/web/20221206003956/https://datatron.com/)*

#### 健康度评分

该功能自动评估模型的整体健康度，并以通俗易懂的方式展示。

![Tools for ml model governance - datatron](img/8c8b6a71a89964cbe5e9bd50362fec8d.png)

*Datatron scores the health of your model | [Source](https://web.archive.org/web/20221206003956/https://datatron.com/)*

#### ML 网关

在复杂的多组件项目中，这些网关可以改进模型和数据的编排。网关被设计为快速扩展并支持更多的用例，这样即使在经历活跃增长时，您的项目也能保持合规性。

#### 偏差、漂移、性能、异常检测

偏差、漂移和异常如果未被宣布，会导致严重的问题。Datatron 具有强大的偏置监控功能。它的异常检测机制通过从多个来源收集数据、分析模型和系统日志来识别潜在问题，并向工程师发出警报。它还捕捉数据漂移，即模型部署后发生的数据变化。

![Tools for ml model governance - datatron](img/34c060c5ee1d62bbb67570c9b35e79da.png)

*You can easily conduct anomaly detection with Datatron | [Source](https://web.archive.org/web/20221206003956/https://datatron.com/)*

#### 自定义 KPI

每个企业在实施模型治理策略时追求不同的目标。该功能允许公司定义自己的 `KPI`，设置阈值和警报。中央治理仪表板显示每个用户的 `KPI`。

![Tools for ml model governance - datatron](img/6d04fb117854ba5a18fa3c9c3243b1f8.png)

*Datatron allows companies to define their own KPIs | [Source](https://web.archive.org/web/20221206003956/https://datatron.com/)*

#### 警报

如果出现问题，Datatron 会自动通知用户，例如，如果模型落后于性能阈值或发现数据异常。可以选择不同的沟通渠道，如电子邮件、`Slack` 或其他信使。

![Tools for ml model governance - datatron](img/321ef08326a6c46eb201201b7d79996d.png)

*Datatron sends alerts if the model doesn’t meet predefined KPIs | [Source](https://web.archive.org/web/20221206003956/https://datatron.com/)*

#### 可解释性

模型治理和可解释性携手并进。Datatron 的可解释性管理功能包括监控模型，跟踪和可视化他们的见解，使用有效负载日志记录端点来捕获评分请求。这允许 L 团队增加涉众和用户对他们产品的信任。

#### Jupyter 支持

Datatron 一个令人兴奋的特性是支持 `Jupyter` 笔记本的直接导入。它们可以由数据科学家与当前模型一起运行，这有助于更快地进行实验，并简化假设的验证。

### 5. 海王星

[Neptune.ai](https://web.archive.org/web/20221206003956/https://neptune.ai/) 是一个平台，使数据科学家和机器学习工程师能够管理他们所有的模型，并在一个地方构建、记录、存储和显示他们的 `MLOps` 元数据。它还提供了用于实验跟踪和模型注册的工具，这些工具对于从事研究和生产以及运行许多实验的团队来说是非常有用的。

海王星。人工智能并不是专门为模型治理而构建的。然而，它支持多种模型治理特性。如果您正在为一个小型或中型团队寻找一个工具，希望增强对模型开发的控制，这是正确的选择，因为该工具是轻量级的，并且易于理解。

以下是一些可能会让您考虑将 Neptune 用于模型治理的特性：

#### 了解模型是如何构建的

当您将模型投入生产时，您希望确切了解它是如何构建的，这样您就可以对其结果的可重复性充满信心。`Neptune.ai` 允许你[精确地监控哪些工件被使用了](https://web.archive.org/web/20221206003956/https://docs.neptune.ai/you-should-know/displaying-metadata#artifacts)，它们在哪里，并且如果需要的话，允许未来的用户重新运行这个模型。

#### 打包、测试和评审新模型版本

当您从数据科学家那里获得一个新模型时，您希望能够快速打包、测试和评审它，而不要浪费时间调整它以用于生产用途。该工具自动化了模型的打包和测试过程，并提供了[版本控制工具](https://web.archive.org/web/20221206003956/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display#data-version-control-dvc)以方便部署。

#### 拥有完整的模型谱系和可追溯性

当来自法律/合规/业务部门的人员要求进行生产模型审计时，您希望能够拥有完整的模型谱系，知道它是针对哪些数据进行培训的、由谁构建的、何时更新的。`Neptune.ai` 让你可以自信地向商业利益相关者展示这些信息。

#### 构建 MLOps 平台

当您[为您的数据科学团队构建 MLOps 平台](/web/20221206003956/https://neptune.ai/mlops-tool-stack)时，您想要添加一个用于实验跟踪、模型注册、数据版本控制的组件，以便模型构建管道是可管理的、可复制的和符合规范的。所有这些都可以使用 `Neptune.ai` 平台访问，并且比使用企业级解决方案花费更少的时间进行微调。

### 6. 权重和偏差

![Tools for ml model governance - wandb](img/a256d6e4c5fc588136ac19df38208b21.png)

*Weights & Biases is a feature-rich tool for model governance, model lineage, and model provenance | [Source](https://web.archive.org/web/20221206003956/https://wandb.ai/site)*

[权重](https://web.archive.org/web/20221206003956/https://wandb.ai/site) [&偏差](https://web.archive.org/web/20221206003956/https://wandb.ai/site)是一个帮助 ML 团队用不同的超参数组合并行训练他们的模型的解决方案。

它也是一个有用的深度学习实验跟踪工具。您只需要编写模型训练的代码并调整超参数。解决方案将帮助您完成剩下的工作。它将管理批量和实时评估的生产节点的移动。原因有几个：

#### 个性化的可共享仪表板

在权重&偏好下，您可以轻松创建项目仪表板，并与其他利益相关者共享。您甚至可以安排仪表板更新，以便参与项目开发的每个人都可以看到您的工作成果并跟踪 `KPI` 合规性。

#### 简单协作

这个工具是为满足企业级项目的需求而制作的。如果您使用数百个不同的数据集，并一遍又一遍地经历数据转换过程的各个步骤，那么对于您和您的团队来说，之后仍然很容易找到您想要的东西。

#### 权限控制

`W & B` 允许你给不同的团队成员分配控制权，点击几下就能管理。这些权限包括项目的创建、修改、只读模式等等。用户可以属于多个组，并且他们的访问权限可以根据项目和/或组织而有所不同。

#### 可审计性

得益于透明且易于管理的环境，总是可以跟踪不同项目之间的变更并维护 ML 模型血统。在内部或外部审计的情况下，您不必担心任何事情，因为您需要的所有数据都被安全地存储和备份。

### 7. 亚马逊 SageMaker

![Tools for ml model governance - Amazon SageMaker](img/3686c9cccd27b3179ec4b10fdf7d1315.png)

*Amazon SageMaker can be used for production monitoring and experiment management | [Source](https://web.archive.org/web/20221206003956/https://aws.amazon.com/sagemaker/)*

[亚马逊 SageMaker](https://web.archive.org/web/20221206003956/https://aws.amazon.com/sagemaker/) 是一个帮助数据科学家管理他们的机器学习项目的平台。在这里，您可以在云中创建和训练机器学习模型，并将它们部署到您的环境中。

`Amazon SageMaker` 还为其用户配备了 ML 模型治理工具。当我们谈论模型治理时，必须提到的工具是 `Amazon SageMaker` 模型监视器。

这是亚马逊 SageMaker 相对较新的功能。模型监视器对您的项目很有帮助，原因如下：

#### 生产监控

该工具持续监控您的模型的性能，跟踪并记录任何变化、偏差和数据漂移。它有助于实验跟踪和研究，但也可以应用于生产模型的开发和部署。如果需要立即采取行动，模型监视器会提醒您。

#### 预测

模型部署后，它们可以展示与您预期不同的性能。在这种情况下，重要的是手头有一个工具，它可以收集关于什么出错的事后数据，并预测它的请求和来自您的端点的响应。

#### 实验管理

模型监视器可以分析在 ML 模型运行期间收集的数据，以将其与其他训练实验进行比较。

#### ML 模型优化

亚马逊 SageMaker 自动优化 ML 模型进行部署。`SageMaker Edge Manager` 可以让你的模型运行速度提高 25 倍，具体取决于你选择的硬件。它还允许您使用不同的框架（如 `DarkNet`、`Keras`、`PyTorch`）来优化模型。

#### 集成

您可以使用 `API` 将 `SageMaker Edge Manager` 与您现有的应用程序集成。它支持 `Java`、`Go`、`Python`、`Ruby` 和其他常见的编程语言。

## 结论

如果您一步一步地接近它，选择模型治理工具会变得容易。首先，您需要定义您的目标和期望，以选择具有适合您业务的功能的工具。只有在这一步完成之后，您才应该开始接触供应商并测试他们的工具。

|  | 易于设置 | 集成支持 | 企业级可扩展 | 模型版本控制 | 易于审计 | 文档和社区 |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
