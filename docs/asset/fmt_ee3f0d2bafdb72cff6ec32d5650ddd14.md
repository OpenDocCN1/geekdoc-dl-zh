
### 实验步骤的输出被输入到模型注册中心

这涉及到一个手动过程，数据科学家准备模型工件和元数据，也可以在注册它们之前打包它们（[序列化](https://web.archive.org/web/20221008041956/https://en.wikipedia.org/wiki/Serialization)、[容器化](https://web.archive.org/web/20221008041956/https://www.ibm.com/cloud/learn/containerization)）。在将打包的模型部署到可以与其他应用程序集成的预测服务引擎之前，运营团队可以将打包的模型推送到临时环境进行测试。

#### MLOps 0 级中的模型注册表

[![MLOps level 0 workflow with a model registry](img/c5d147405670855567214eb6bde546a7.png)](https://web.archive.org/web/20221008041956/https://i0.wp.com/neptune.ai/wp-content/uploads/ML-Model-Registry_11.png?ssl=1)

*MLOps level 0 workflow with a model registry | [Source](https://web.archive.org/web/20221008041956/https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning#mlops_level_0_manual_process) (modified)*

与 0 级（其中工作流是手动过程）相反，[1 级](https://web.archive.org/web/20221008041956/https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning#mlops_level_1_ml_pipeline_automation)中工作流的目标是通过自动化 ML 管道来执行模型的连续训练。这是一个模型注册中心能够很好实现的过程，因为它能够与管道集成。在这一级，整个管道被部署，并且当模型在所提供的数据集上被训练时，输出（被训练的模型和元数据）被馈送到模型注册中心，在那里它可以被登台，并且如果它通过必要的测试和检查，它可以被馈送到连续交付管道用于发布。

#### MLOps 级别 1 中的模型注册表

在 MLOps 工作流程的第 1 级中，模型注册中心的角色也与第 2 级的角色相同——自动化管道将经过训练的模型交付到模型注册中心，在那里进行准备，可能通过 QA 检查，然后发送到连续交付管道：

[![MLOps level 1 workflow with a model registry](img/17eec46df691dea8be4448e76acfddf8.png)](https://web.archive.org/web/20221008041956/https://i0.wp.com/neptune.ai/wp-content/uploads/ML-Model-Registry_6.png?ssl=1)

*MLOps level 1 workflow with a model registry | [Source](https://web.archive.org/web/20221008041956/https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning#mlops_level_1_ml_pipeline_automation) (modified)*

#### 模型注册中心在任何自动化管道中都是一个至关重要的组件

因为事件触发器可以与它集成，以便在对新数据或归档模型进行重新训练时提升具有良好指标的模型。

### 模型登记册的关键功能

[![Stages of the CI/CD automated ML pipeline with a model registry](img/dc1cc90834d78bf11050fe3fdd11e9bf.png)](https://web.archive.org/web/20221008041956/https://i0.wp.com/neptune.ai/wp-content/uploads/ML-Model-Registry_2.png?ssl=1)

*Stages of the CI/CD automated ML pipeline with a model registry | [Source](https://web.archive.org/web/20221008041956/https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning#mlops_level_2_cicd_pipeline_automation) (modified)*

在上一节中，我们学习了模型注册如何适应您的 MLOps 工作流。为了理解模型注册中心的关键功能及其必备条件，让我们看看它是如何适应开发和运营的。

### 模型注册表中的关键功能包括：

- 与实验管理系统或培训管道集成。

[![Workflow components of an ideal model registry](img/14f72d06a71b9a646b308acc73500f35.png)](https://web.archive.org/web/20221008041956/https://i0.wp.com/neptune.ai/wp-content/uploads/ML-Model-Registry_4.png?ssl=1)

*Workflow components of an ideal model registry | Source: Author*

- 为您的定型模型提供登台环境。
- 与自动化的模型交付工具和服务集成。
- 与模型部署工具集成。
- 整合实验管理系统或培训管道。

模型注册中心必须能够与输出经过训练的模型的系统集成。经过训练的模型可以是原始的工件（模型权重、配置和元数据）或者是为了与生产环境兼容而被序列化为文件（例如 ONNX 文件）或者被容器化（使用 Docker）以导出到生产环境的模型。

#### 模型注册中心应该能够：

- **登记**车型、
- **给**分配一个版本、
- 注意模型被训练的数据集的**版本**、
- 添加**注释**和**标签**、
- 从实验管理系统中检索模型上的**参数**、**验证结果**（包括度量和可视化），以及其他**相关的模型元数据**。

**为了使协作更容易**，注册管理机构还应包括以下详细信息：

- 模型所有者或开发者、
- 模型在实验运行 ID 下被训练、
- 版本化模型源代码、
- 用于训练模型（和版本）的环境运行时依赖性、
- 评论和模型改变历史、
- 和模型文档。

#### 为您的训练模型集成登台环境

模型注册中心应该提供与登台环境集成的功能，以便在模型上运行所有类型的检查和平衡。这些检查可以包括在模型被提升到生产环境之前的[集成测试](https://web.archive.org/web/20221008041956/https://www.guru99.com/integration-testing.html)（与其他应用程序）和其他 [QA 测试](https://web.archive.org/web/20221008041956/https://www.guru99.com/all-about-quality-assurance.html)。

应该为该环境中的模型启用共享和协作，以便部署工程师可以与数据科学家合作来测试模型，并确保它们适合部署。

在阶段环境中，模型评审者还应该能够对模型执行公平性检查，以确保它：

- 输出**可解释的结果**、
- 符合**法规要求**、
- 并提供**有用的商业利益**。

通常，治理和批准工作流应该在这种环境中配置。对于这种环境中的模型，还应该有访问级别控制和安全授权，尤其是那些使用带有敏感信息的数据进行训练的模型。

自动化是构建任何可伸缩软件的关键部分。在机器学习中，建立自动化管道将允许你花更多的时间**来构建新产品，而不是维护旧模型**。

模型注册中心应该能够与管道自动化工具集成，并提供自定义 API，允许您插入自定义工作流工具。例如，使用 Webhooks 来触发基于注册表中预定义事件的下游操作。

您还应该能够通过**开发（培训）**、**登台（测试）**、**生产（服务）**等不同环境**配置模型推广方案**。性能是构建自动化管道的关键要求。模型注册中心应该对基于事件或时间表的自动化作业高度可用，以支持模型的持续培训和交付。

最终，必须部署模型，部署过程越高效越好。模型注册中心应该能够与下游服务和 REST 服务集成，这些服务可以消费模型，并在生产环境中为模型服务。

注册中心还应该能够收集生产模型的实时（或聚合）指标，以记录模型的性能细节。这将有助于模型之间的比较（已部署的和已部署的），以及审计生产模型以供审查。

### 如何建立一个 ML 模型注册中心？

#### 构建与管理和购买

为您的 MLOps 工作流设置模型注册中心需要您决定是构建一个、维护一个还是购买一个。到目前为止，在本指南中，我们已经重点了解了什么是模型注册中心以及为什么您需要一个模型注册中心。您还了解了模型注册中心在 MLOps 工作流的特定实现级别中的位置。我们还发现，无论您处于什么样的 MLOps 实现级别，模型注册中心都是有用的。也许级别越高，您就越需要一个模型注册中心。

我想到的一个更重要的决定是，您是应该构建自己的、管理的还是自己托管的解决方案，还是购买完全托管的解决方案。让我们仔细看看这些决定中的每一个，以及在做出选择之前要考虑的因素。

#### 构建模型注册中心解决方案

像任何软件解决方案一样，如果你了解关键功能和需求，你可以[自己构建一个系统](https://web.archive.org/web/20221008041956/https://mlinproduction.com/model-registries-for-ml-deployment-deployment-series-06/)。模型注册中心就是这种情况。您可能希望设置以下内容：

- [**存储对象**](https://web.archive.org/web/20221008041956/https://en.wikipedia.org/wiki/Object_storage) 为模型和构件。
- [**数据库**](https://web.archive.org/web/20221008041956/https://en.wikipedia.org/wiki/Database) 用于记录模型详细信息。
- [**API 集成**](https://web.archive.org/web/20221008041956/https://tray.io/blog/what-is-an-api-integration-for-non-technical-people) 用于接收模型、跨各种环境推广模型以及从不同环境收集模型信息。
- [**用户界面**](https://web.archive.org/web/20221008041956/https://www.indeed.com/career-advice/career-development/user-interface)（UI）供 ML 团队与可视化工作流进行交互。

虽然自己构建解决方案可能看起来很理想，但您应该考虑以下因素：

- **激励**：构建您的解决方案的激励是什么？是为了定制还是为了拥有解决方案的专有许可证？
- **人力资源**：你有能力和技能来构建你的解决方案吗？
- **时间**：你需要多长时间来构建一个解决方案，值得等待吗？
- **运营**：当解决方案最终建成时，谁来维护它的运营？
- **成本**：构建一个解决方案需要多少成本，包括解决方案的维护？

#### 维护自托管的模型注册中心

如果您不想构建解决方案，另一个可以考虑的选择是自己维护现有的解决方案。在这个场景中，解决方案已经构建好了，但是您可能需要管理一些特性，比如对象存储和数据库。这些现有的解决方案大多是开源解决方案。

以下是需要考虑的因素：

- **解决方案类型**：您是选择没有许可成本的开源解决方案还是有许可成本的闭源解决方案？
- **运营**：谁来管理解决方案？该解决方案是否支持一致的维护和软件更新？
- **成本**：就托管解决方案的基础设施和运行成本而言，运营该解决方案的成本是多少？
- **特性**：已经实现了哪些特性，有哪些特性是你要自己构建和管理的？与构建您的解决方案相比，它是否值得采用？
- **支持**：如果在操作过程中发生故障，有什么类型的支持？有社区或专门的客户支持渠道吗？对于开源解决方案，虽然您可能有一个社区，但与闭源解决方案相比，您可能缺少解决问题所需的必要的开发人员支持。
- **可访问性**：开始使用该解决方案有多容易？文档是否足够全面？从模型评审人员到模型开发人员和软件工程师，每个人都能直观地使用该解决方案吗？

#### 购买全面管理解决方案的许可证

要考虑的最后一个选项是订阅完全托管的解决方案，由解决方案供应商处理注册中心的运营和管理。在这种情况下，您不必担心构建或维护解决方案。您只需要确保您的系统和服务能够与注册中心集成。

以下是需要考虑的因素：

- **行业类型**：模型是为什么类型的行业打造的？模特们学到了哪些敏感信息？是否有数据隐私合规措施？模型只允许留在内部吗？
- **特性**：该解决方案中是否提供了任何模型注册中心的关键特性和功能？有哪些额外功能可用，它们与您的工作流程有多大关联？
- **成本**：购买许可证的成本是多少，这些功能是否物有所值？
- **安全性**：托管解决方案的平台有多安全？抗第三方攻击吗？
- **性能**：注册表的性能高吗？对于模型太大的情况，注册中心能提供模型让服务以低延迟消费吗？
- **可用性**：解决方案的正常运行时间有多长，是否满足您要求的[服务水平协议（SLA）](https://web.archive.org/web/20221008041956/https://en.wikipedia.org/wiki/Service-level_agreement)？
- **支持**：万一事情变糟，可以提供什么级别的支持？
- **可访问性**：开始使用该解决方案有多容易？文档和学习支持是否足够好？在使用方面有什么学习曲线？

现在，您已经了解了可供您决定是否要选择解决方案的各种选项。您还应该仔细考虑每个选项下的因素，以便做出最佳决策。让我们来看看市场上的一些模型注册中心解决方案。

### 有哪些 ML 模型注册解决方案？

#### 1. Neptune.ai 模型注册表

**类型**：专有，提供免费和付费服务。

**选项**：托管（自托管）、完全托管的产品。

Neptune 是 MLOps 的元数据存储库，为运行大量实验的研究和生产团队而构建。

它为您提供了一个中心位置来记录、存储、显示、组织、比较和查询机器学习生命周期中生成的所有元数据。

[![Model registry header](img/a3882df7ef1b67a946f0dca8a50f8961.png)](https://web.archive.org/web/20221008041956/https://i0.wp.com/neptune.ai/wp-content/uploads/Model-registry-header.png?ssl=1)

*Neptune model registry dashboard | [Source](/web/20221008041956/https://neptune.ai/product/model-registry)*

个人和组织使用 Neptune 进行[实验跟踪](/web/20221008041956/https://neptune.ai/product/experiment-tracking)和[模型注册](/web/20221008041956/https://neptune.ai/product/model-registry)来控制他们的实验和模型开发。

##### 特征

海王星让你：

- **创建模型**并跟踪通用模型元数据，例如模型签名和验证数据集。
- **为您的模型创建版本**：
  - 日志参数和其他元数据可能会从一个版本更改到另一个版本。
  - 跟踪或存储模型二进制文件。
  - 跟踪特定模型版本的性能。
  - **使用四个可用阶段管理模型阶段转换**。
  - **查询并下载**任何存储的模型文件和元数据。

查看[型号注册文档](https://web.archive.org/web/20221008041956/https://docs.neptune.ai/how-to-guides/model-registry)了解更多详情。

海王星商店：

- 数据集元数据、
- 模型源代码版本、
- 环境配置版本、
- 模型参数、
- 模型评估指标、
- 模型二进制。

它[支持和存储许多 ML 模型相关的元数据](https://web.archive.org/web/20221008041956/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display)类型，您可以对建模过程中生成的大多数元数据进行版本化、显示和查询。
