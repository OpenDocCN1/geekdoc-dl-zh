
# 面向 MLOps 的 Azure ML (AML) 替代方案

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/azure-ml-alternatives-for-mlops>

Azure 机器学习 (AML) 是一种基于云的机器学习服务，面向数据科学家和 ML 工程师。您可以使用 AML 来管理机器学习生命周期——训练、开发和测试模型，还可以快速、高效、高质量地运行 [MLOps 流程](/web/20221206124501/https://neptune.ai/blog/mlops)。

![Automated machine learning](img/b143e8eed5a8f7dc5a45a7799135bc5e.png)

*Azure Machine Learning | Source: [Azure ML](https://web.archive.org/web/20221206124501/https://azure.microsoft.com/en-us/services/machine-learning/#features)*

对于希望扩大 ML 运营规模并释放人工智能潜力的组织来说，AML 等工具非常重要。像 AML 这样的一体化解决方案简化了 MLOps 流程。创建推动业务增长的机器学习解决方案变得更加容易。

**但是，如果您不需要像 AML 这样的全面 MLOps 解决方案，该怎么办？** 也许您想要构建自己的堆栈，并且需要特定的工具来完成跟踪、部署等任务，或者管理 MLOps 的其他关键部分？你很幸运——在这篇文章中，我们回顾了针对 MLOps 的 Azure 机器学习 (AML) 的多种替代方案。

## Azure ML 到底是做什么的？

为了找到 AML 的替代方案，首先，我们需要准确分析 AML 的作用：

1. 实验跟踪
2. 模型管理
3. 模型部署
4. 模型谱系
5. 模型监控
6. 数据标记

### 1. 实验跟踪

[实验跟踪](/web/20221206124501/https://neptune.ai/experiment-tracking)记录您在 ML 实验中关心的每一条信息。机器学习是一个迭代的过程，所以这真的很重要。

Azure ML 为机器学习环境中的所有指标提供实验性跟踪。设置 AML 工作区以获取所需数据，可以更轻松地复制实验和比较结果。

### 2. 模型管理

[机器学习中的模型管理](/web/20221206124501/https://neptune.ai/blog/machine-learning-model-management)是关于管理从模型创建到模型部署的 ML 生命周期中的每个过程。这是任何 ML 管道的基本部分。AML 用于管理机器学习项目周期中的模型。有效的模型管理使用日志条目和模型/数据版本化来创建更好的实验环境。

使用 Azure ML，您可以控制实验并增强科学家之间的协作。该工具将与您的实验相关的参数记录在一个中心位置，您可以在这里看到每个模型，并根据需要复制它。

### 3. 模型部署

[模型部署](/web/20221206124501/https://neptune.ai/blog/best-8-machine-learning-model-deployment-tools)让你的模型对人们有用。机器学习操作中的模型部署通常变得复杂和具有挑战性，因为它需要计算能力和资源。在这方面，Azure ML 特别有帮助。

使用 Azure ML Studio，您可以将 ML 模型部署到云中，将它们转换成 web 服务，并对它们进行测试。此外，它有助于在将应用程序发送到云之前对其进行打包和调试，并提高部署的成功率。

### 4. 模型和数据谱系

数据科学家和 ML 工程师面临的一个大问题是向他们的模型提供准确的数据。Azure ML 对于在机器学习过程中处理模型和[数据血统](/web/20221206124501/https://neptune.ai/blog/best-data-lineage-tools)很有用。Azure ML 监控模型历史并跟踪它所使用的数据的变化。

你可以看到一个模型——以及支持它的数据——在 ML 生产周期的各个阶段是如何发展的。模型和数据沿袭很重要，因为它有助于您提高生产模型所使用的数据的质量。这减少了错误预测的机会，使模型更有价值。

### 5. 模型监控

高效的[模型监控](/web/20221206124501/https://neptune.ai/blog/ml-model-monitoring-best-tools)使得在模型投入生产之前发现问题变得更加容易。像 Azure ML 这样强大的 MLOps 平台可以帮助您监控数据集的漂移、历史模型性能变化、公平性和偏见以及其他关键指标。

生产团队经常面临监控模型的预测性能，因为错误可能会导致不利的经济影响、用户信任度下降和风险暴露增加。Azure Monitor 通过记录数据指标和活动记录，让职业生活变得更加轻松。这样，您可以密切跟踪您的模型，并知道它们的预测性能何时开始下降。

### 6. 数据标记

[数据标记](/web/20221206124501/https://neptune.ai/blog/data-labeling-and-data-collection)是为更好的训练标记原始数据的过程。在创建、管理和监控数据标签项目时，AML 中的标签非常有用。它处理图像和文本数据。可以为图像分类、对象检测 (边界框) 或实例分割 (多边形) 设置标签。

在 Azure ML 中，你可以从 [Azure Marketplace](https://web.archive.org/web/20221206124501/https://azuremarketplace.microsoft.com/marketplace/consulting-services?page=1&search=AzureMLVend) 中选择一家厂商标签公司。你可以将你的本地数据集上传到 [Azure Storage Explorer](https://web.archive.org/web/20221206124501/https://azure.microsoft.com/features/storage-explorer/) 。

- 协调数据、标签和团队成员，有效管理标签任务。
- 跟踪进度并维护未完成的标签任务队列。
- 启动和停止项目，控制贴标进度。
- 检查标记的数据并导出为 Azure 机器学习数据集。

Azure 机器学习是一个很棒的套件，但如果你有非常具体的需求，或者不需要 Azure 提供的选项，它可能会令人不知所措。

在 Azure ML 的 [G2 人群评论](https://web.archive.org/web/20221206124501/https://www.g2.com/products/azure-machine-learning-studio/reviews#survey-response-2622257)中，用户提到：

1. Azure ML 不符合他们特定用例的要求；它不够灵活，定制也很困难。
2. 很难用 Azure 集成数据来创建模型。
3. 相对于其他平台来说比较贵。
4. 它的执行速度相当慢。
5. 它只在网上可用，你需要强大的互联网连接才能有效地与 Azure Machine Learning Studio 合作。

因此，这里有多种可供选择的工具，你应该喜欢！

![Get started](img/bc1f7c1e3b3fef8408d562eb1300131e.png)

*Example of experiment tracking dashboard in Neptune | [Source](https://web.archive.org/web/20221206124501/https://app.neptune.ai/o/common/org/example-project-tensorflow-keras/e/TFKERAS-14/dashboard/summary-6f234f52-6b77-476a-9486-63037655b3be)*

Neptune 是一个 MLOps 工具，为机器学习实验提供元数据存储。除了记录 ML 元数据，Neptune 还是一个跟踪实验改进的优秀工具。它可以帮助您监控正在进行的实验，并调试它们以提高性能。更好的是，你可以与他人分享你的工作，并获得有价值的反馈，以使你的模型更好。

![MLflow](img/a519c0b5a7de1aa33bb8145667ff1147.png)

*Experiment tracking in MLflow | Source: [MLflow](https://web.archive.org/web/20221206124501/https://mlflow.org/)*

MLflow 是一个开源平台，用于管理机器学习工作流的各个部分，如模型构建、培训、测试和部署。它旨在标准化和统一机器学习过程。它有四个主要组件，帮助组织机器学习生命周期的不同部分。

1. 物流跟踪
2. MLFlow 模型
3. MLFlow 模型注册表
4. MLFlow 项目

MLflow 跟踪可用于实验跟踪。MLflow 擅长记录参数、代码版本、度量和与每次运行相关的工件，作为一个实验跟踪工具。

- MLflow tracking 提供可视化功能，可比较不同运行的结果。
- 它与 Java、REST API、R 和 Python 集成得很好，因此您可以轻松地记录和查询您的实验。

Weight and Bias (WandB) 是一个平台，用于 ML 开发人员跟踪、比较、评估、版本化、可视化和共享他们的机器学习和深度学习实验。

- 它内置了与流行框架 (TensorFlow、PyTorch、Keras) 和工具 (Kubeflow、SageMaker) 的集成，可以轻松地将实验跟踪和数据版本化集成到现有项目中。
- 使用 WandB 可视化结果更容易，因为用户界面非常直观且易于导航。您可以选择在仪表板上查看您的实验数据，或者使用 WandB 公共 API 在 Python 中自动创建报告。
- WandB 对团队来说是有益的，因为它有增强协作的特性。
- WandB 将 ML 元数据存储在中央位置

| 工具 | 跟踪 | 记录 | 元数据存储 | 计划 |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

*实验跟踪工具对比*

[![Metadata dashboard artifacts](img/a0863ca35d17e86069210e37decaeab8.png)](https://web.archive.org/web/20221206124501/https://app.neptune.ai/o/common/org/example-project-tensorflow-keras/e/TFKERAS-13/dashboard/artifacts-9cc55d46-8e2b-476e-8ce7-f30ff1b01549)

*Example of artifacts dashboard in Neptune | [Source](https://web.archive.org/web/20221206124501/https://app.neptune.ai/o/common/org/example-project-tensorflow-keras/e/TFKERAS-13/dashboard/artifacts-9cc55d46-8e2b-476e-8ce7-f30ff1b01549)*

正如我们前面提到的，Neptune 提供了实验跟踪和版本控制，这是其模型管理框架的一部分。这意味着您可以鸟瞰您的实验，并跟踪模型在不同测试阶段的表现。

Neptune 还允许您在安全的中央存储库中记录、存储、显示、组织、比较和查询机器学习生命周期中生成的所有元数据。

- Neptune 为您的模型提供了一个[模型注册表](https://web.archive.org/web/20221206124501/https://docs.neptune.ai/how-to-guides/model-registry)；
- 当你注册 Neptune 时，你会得到一个免费的管理服务选项，包括 100 GB 的存储空间、无限的实验、私人和公共项目
- Neptune 的集成列表非常广泛，涵盖了大多数流行的框架。

![Metaflow](img/16ba68b03b19213a3b74af2b637fe776.png)

*Model management in Metaflow | Source: [Metaflow](https://web.archive.org/web/20221206124501/https://metaflow.org/)*

Metaflow 是一个 Python 友好的框架，用于创建和管理数据科学工作流和生命周期。它是由网飞开发的。Metaflow 为执行数据科学项目 (从原型到生产) 所需的基础架构堆栈提供了统一的 API。Metaflow 使用数据流范式，将程序建模为操作的有向图，并管理这些操作。

它配备了内置功能，如：

- Metaflow 帮助您管理计算资源 (GPU 等)
- 它管理外部依赖关系
- 版本、重放和恢复工作流运行
- 用于检查过去运行情况的客户端 API 适用于笔记本电脑

通过阅读 [Metaflow 文档](https://web.archive.org/web/20221206124501/https://docs.metaflow.org/) 了解更多关于 Metaflow 的信息。

Vertex AI 是新的集成谷歌云人工智能平台。这是一个统一的人工智能平台，通过预先训练和定制的工具来构建和部署模型。它可以管理你的整个机器学习生命周期。它包括可以处理 ML 开发和实验的每个部分的工具。

Vertex AI 允许你管理你的实验、模型、版本等，通过 [谷歌云控制台](https://web.archive.org/web/20221206124501/https://console.cloud.google.com/mlengine/models?_ga=2.39494628.614598155.1632414037-349661943.1626905547)。它有一个 GUI，您可以在其中访问 Vertex AI 提供的所有选项，如存储管理、日志记录、监控等。

![Vertex AI](img/c46e7ae98f61ceb20363d1f6208886eb.png)

*Model management in Vertex AI | Source: Author*

如果你是命令行的粉丝，Vertex AI 还提供了一个用于执行 ML 任务的命令行工具，名为 [gcloud 命令行工具](https://web.archive.org/web/20221206124501/https://cloud.google.com/sdk/gcloud/reference/ai-platform)。

Vertex AI 平台提供了一个 REST API，用于管理您在 Google Cloud 上的笔记本、工作流、数据、模型、版本和托管预测模型。

在 Vertex AI 上，你可以用笔记本电脑创建虚拟机实例，这些笔记本电脑预装了 [JupyterLab](https://web.archive.org/web/20221206124501/https://jupyterlab.readthedocs.io/en/stable/getting_started/overview.html) ，并支持 TensorFlow 和 PyTorch 框架。它还允许笔记本与 Github 集成。

Vertex AI (Google Cloud AI) 提供了一组[深度学习虚拟机映像](https://web.archive.org/web/20221206124501/https://cloud.google.com/deep-learning-vm/docs)，这些映像针对机器学习和数据科学任务进行了优化。

虽然 Vertex AI 平台不仅仅是模型管理，它对于个人、工具和组织来说都是一个很好的模型管理工具。

查看[谷歌云人工智能文档](https://web.archive.org/web/20221206124501/https://cloud.google.com/ai-platform/docs/technical-overview)，看看它是否有你的用例。

| 工具 | 模型注册表 | 存储管理 | 资源管理 |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

*模型管理工具对比*

Streamlit 是一个开源 Python 库，用于为您的 Python 数据科学项目和机器学习模型创建、管理和部署自定义 web 应用程序。

它要求您的项目位于公共 GitHub repo 上，然后您登录到 Streamlit，单击 deploy app 选项，然后粘贴到 GitHub repo 中。在几分钟内，Streamlit 可以将您的代码转换为 web 应用程序。

使用 Streamlit，您可以用简单的 Python 代码创建应用程序的前端，它还提供了创建前端的模板。Streamlit 为您处理后端。

在 Streamlit 上，开发人员可以使用 Streamlit 应用程序中呈现的 Streamlit "组件" 编写 JavaScript 和 HTML 来创建更多功能。它允许您从 Python 脚本接收数据，也允许您向 Python 脚本发送数据。Streamlit 还有一个社区制作的[组件库](https://web.archive.org/web/20221206124501/https://streamlit.io/components)，你可以找到已经制作好的组件并在你的应用中使用。Streamlit 兼容 OpenCV、TensorFlow、PyTorch、Keras、matplotlib、Altair 等等。
