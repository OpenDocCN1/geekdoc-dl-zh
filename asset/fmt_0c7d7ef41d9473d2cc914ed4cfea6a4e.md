
# 计算机视觉项目管道的最佳 MLOps 工具

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/best-mlops-tools-for-computer-vision-project>

应用或软件系统的生命周期（也称为 [SDLC](https://web.archive.org/web/20230117104424/https://www.tutorialspoint.com/sdlc/sdlc_overview.htm)）有几个主要阶段：

* 策划
* 发展
* 测试
* 部署

然后，根据需要返回到包含特性、更新和/或修复的新版本。

为了执行这些过程，软件开发依赖于 DevOps 来简化开发，同时持续交付新版本并保持质量。

计算机视觉模型或任何机器学习模型的工作流程也遵循类似的模式。它与传统软件开发的不同之处在于它运行的环境。

例如，[计算机视觉](https://web.archive.org/web/20230117104424/https://towardsdatascience.com/everything-you-ever-wanted-to-know-about-computer-vision-heres-a-look-why-it-s-so-awesome-e8a58dfb641e)主要是数据驱动的，因此在行为上是不确定的。此外，正如最近的全球事件所表明的那样，我们的世界在不断变化，因此 CV 从业者必须预期驱动其模型的真实世界数据也将不可避免地发生变化。

因此，ML 实践者已经接受了 ML 模型的 DevOps 实践，并提出了 MLOps。在维基百科的术语中，*MLOps 是将实验机器学习模型投入生产的过程*。[ [来源](https://web.archive.org/web/20230117104424/https://en.wikipedia.org/wiki/MLOps) ]

Gartner 将 MLOps 定义为 [ModelOps](https://web.archive.org/web/20230117104424/https://www.gartner.com/en/information-technology/glossary/modelops) 的子集。MLOps 专注于 ML 模型的可操作性，而 ModelOps 涵盖所有类型的 AI 模型的可操作性。[ [来源](https://web.archive.org/web/20230117104424/https://www.gartner.com/document/3987104) ]

在这篇博客中，我们主要关注的是计算机视觉中的模型运算（*如果你对模型运算的重要性更感兴趣，你可以看看这篇博客* [](https://web.archive.org/web/20230117104424/https://www.forbes.com/sites/cognitiveworld/2020/03/31/modelops-is-the-key-to-enterprise-ai/?sh=765f135f6f5a)）。

## MLOps 和 DevOps 的主要区别是什么？

MLOps 比 DevOps 要复杂一些。所有这些值得做吗？

## 你为什么要做 MLOps，而不仅仅是专注于创造一个更好的 ML 模型？

您可以在没有 MLOps 的情况下实现和训练具有良好性能和准确性的模型。然而，真正的挑战是建立一个集成的 ML 系统，使其在生产中持续运行。

下图显示了真实 ML 系统中只有一小部分是由代码组成的。所需的周围元素是巨大而复杂的。

上图显示了你在 CV 项目中应该遵循的步骤。现在，**这些步骤的自动化水平定义了 CV 项目的成熟度**。

什么叫成熟？让我们来看看谷歌在“[MLOps：机器学习中的连续交付和自动化管道](https://web.archive.org/web/20230117104424/https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning#devops_versus_mlops)”中简要规定的三个层次的 MLOps：

### MLOps 0 级

在这里，开发人员手动控制从收集数据到构建模型和部署模型的所有步骤。这个过程通常是通过在笔记本上编写和执行实验代码来实现的，直到产生一个可行的模型。在这个级别，一个经过训练的模型被部署为一个生产服务。

### MLOps 一级

在级别 1 中，整个 ML 管道是自动化的。在这里，使用新数据在生产中重新训练模型的过程是自动化的。此外，为此，数据和模型验证步骤以及元数据管理需要自动化。在这一级，自动和循环运行以服务于训练模型的整个训练管道被部署为预测服务。

### MLOps 二级

在第 2 级中，CI/CD 管道与 ML 管道一起实现自动化。自动化 CI/CD 使您能够探索围绕功能工程或模型架构的新想法，并通过自动化管道构建、测试和部署轻松实现它们。

现在我们知道了 MLOps 的重要性，让我们来详细看看您的计算机视觉项目的每个阶段和组件，以及所有相关的 MLOps 工具。

## 数据和特征管理

### 数据收集

以下是常见 CV 项目中使用的数据集列表（除了非常著名的 [CIFAR-10](https://web.archive.org/web/20230117104424/http://www.cs.toronto.edu/~kriz/cifar.html) 、 [ImageNet](https://web.archive.org/web/20230117104424/https://image-net.org/) 和 [MS Coco](https://web.archive.org/web/20230117104424/https://cocodataset.org/#home)）：

1. [IMDB-Wiki 数据集](https://web.archive.org/web/20230117104424/https://data.vision.ee.ethz.ch/cvl/rrothe/imdb-wiki/)

   最大的开源人脸图像数据集之一，带有性别和年龄标签。它由 523051 张人脸图像组成。

2. [城市景观数据集](https://web.archive.org/web/20230117104424/https://www.cityscapes-dataset.com/)

   最大的数据集之一，包含在 50 个不同城市的街道场景中记录的一组不同的立体视频序列，除了 20，000 个弱注释帧之外，还有 5，000 个高质量注释帧。

3. [时尚 MNIST](https://web.archive.org/web/20230117104424/https://github.com/zalandoresearch/fashion-mnist)

   它由 60，000 个训练样本和 10，000 个测试样本组成，每个样本都是与 10 个类别的标签相关联的 28 X 28 灰度图像。

4. [动力学 | DeepMind](https://web.archive.org/web/20230117104424/https://deepmind.com/research/open-source/kinetics)

   该数据集由 Youtube 上的 6，50，000 个 10 秒钟的视频剪辑组成，包括大约 700 个人类动作类，每个类中至少有 600 个视频剪辑。一系列以人为本的行动。

5. [200 亿左右的 V2 数据集 | 20 亿](https://web.archive.org/web/20230117104424/https://20bn.com/datasets/something-something)

   这个开源数据集有密集标记的视频剪辑，这些视频剪辑是人类用日常物品执行预定义的基本动作。它是为 CV 模型创建的，目的是为了更好地理解物理世界中发生的基本动作。包含的视频总数为 220，847 个，其中 168，913 个是训练集，24，777 个是验证集，27，157 个是测试集。

### 数据创建

如果您想要构建自己的数据集，以下是计算机视觉中常用的工具，它们可以帮助您创建数据集：

1. [贴标](https://web.archive.org/web/20230117104424/https://github.com/tzutalin/labelImg)

   * 这是一个图形图像注释工具。
   * 用 python 编写，图形界面使用 Qt。
   * 注释以 PASCAL VOC 格式保存在 XML 中，[ImageNet](https://web.archive.org/web/20230117104424/https://www.image-net.org/) 使用的格式。还支持 YOLO 和 CreateML 格式。

2. [计算机视觉标注工具](https://web.archive.org/web/20230117104424/https://github.com/openvinotoolkit/cvat)

   * 这是一个免费的在线交互式视频和图像注释工具。
   * 具有深度学习的无服务器自动标注功能。

3. [标签工作室](https://web.archive.org/web/20230117104424/https://github.com/heartexlabs/label-studio)

   * 这是一个开源的数据标签工具，用于图像、视频、音频等，有一个简单的用户界面。
   * 导出到各种模型格式。
   * 除了创建原始数据，还可以用于改进现有数据。

4. [视觉对象标记工具](https://web.archive.org/web/20230117104424/https://github.com/Microsoft/VoTT)

   * VoTT 是一个 React + Redux 的 Web 应用，用 [TypeScript](https://web.archive.org/web/20230117104424/https://github.com/Microsoft/TypeScript) 编写。
   * 用于导入和导出数据的可扩展模型。

### 数据管理

1. [海王星](https://web.archive.org/web/20230117104424/https://docs.neptune.ai/how-to-guides/data-versioning)

   除了通过出色的 UI 很好地完成数据版本控制，Neptune 还允许您[记录图像目录的可视快照](https://web.archive.org/web/20230117104424/https://docs.neptune.ai/how-to-guides/data-versioning/log-image-directory-snapshots)，这对于您的计算机视觉项目非常有帮助。

2. [数据版本控制 DVC](https://web.archive.org/web/20230117104424/https://dvc.org/)

   旨在处理大型文件和数据集以及机器学习模型和指标。

3. [Roboflow](https://web.archive.org/web/20230117104424/https://roboflow.com/)

   凭借无限制导出、通用主机、标签和注释工具等功能，Roboflow 非常适合您的计算机视觉项目。

4. [大台库](https://web.archive.org/web/20230117104424/https://www.dataiku.com/)

   Dataiku 是为那些喜欢使用代码而不是可视化工具来操作、转换和建模数据的人准备的。

### 数据验证

要检查图像或视频数据的质量保证，以下是一些工具：

1. [鳞核](https://web.archive.org/web/20230117104424/https://scale.com/)

   Scale 通过帮助计算机视觉团队生成高质量的地面真实数据，加速了 AI 应用的开发。他们先进的激光雷达、视频和图像注释 API 允许自动驾驶、无人机和机器人团队专注于构建差异化的模型，而不是标记数据。它为所有人工智能应用程序提供高质量的培训和验证数据的付费服务，包括按需客户和企业客户。

2. [远大 _ 期望](https://web.archive.org/web/20230117104424/https://github.com/great-expectations/great_expectations)

   Great Expectations 是开源的，通过数据测试、文档和概要分析，帮助数据团队消除管道债务。

3. [汽水数据可观察性](https://web.archive.org/web/20230117104424/https://www.soda.io/)

   它为您所有数据的端到端可观察性和控制提供付费服务。它的一些特性包括监控、测试和检查数据的适用性。

### 数据处理

数据处理和数据管道非常重要。有三个关键要素：

* 一个来源
* 处理步骤
* 这是一个可以提供给模型使用的名称

数据管道架构需要考虑很多因素。要了解更多关于数据管道及其架构的信息，请阅读本文。

以下是您应该考虑用于数据处理和数据管道的一些工具：

1. [阿帕奇风暴](https://web.archive.org/web/20230117104424/https://storm.apache.org/)

   这个由 Twitter 构建的开源数据编排器以可靠的方式对无界数据流进行批处理。它消耗数据流，并以任意复杂的方式处理这些数据流，在每个计算阶段之间重新划分数据流。

2. [天星](https://web.archive.org/web/20230117104424/https://dagster.io/)

   用于机器学习、分析和 ETL（提取、转换、加载）的数据编排器。它允许您根据称为实体的逻辑组件之间的数据流来定义管道。这些管道都是在本地建设的，可以在任何地方运行。

3. [阿帕奇火花](https://web.archive.org/web/20230117104424/https://spark.apache.org/docs/latest/)

   这种开源且灵活的内存框架可作为 map-reduce 的替代方案，用于处理批处理、实时分析和数据处理工作负载。

### 专题报道

开发一个 ML 管道不同于开发软件，主要是从数据的角度。数据或特性的质量与代码的质量一样重要。多亏了特征库，我们可以重用特征，而不是为不同的模型重新构建它们。这种自动化是 MLOps 的重要组成部分。

1. [无黄油的](https://web.archive.org/web/20230117104424/https://github.com/quintoandar/butterfree)

   该特征库构建库以下列概念为中心：

   * ETL：创建数据管道的中心框架。基于 Spark 的提取、转换和加载模块随时可用。
   * **声明式特征工程**：关心你要计算什么，而不是如何编码。
   * **特征库建模**：该库轻松提供您处理和加载数据到特征库所需的一切。

2. [盛宴](https://web.archive.org/web/20230117104424/https://feast.dev/)

   这个开源、易于使用的特征库是将分析数据用于模型训练的最快途径。主要特点是：

   * 它调用您的离线数据，以便可以进行实时预测，而无需自定义管道。
   * 通过保证在训练和推理过程中输入相同的数据，它消除了训练服务偏差。
   * 它重用现有的基础设施，并在需要时旋转新的资源，因为它运行在云管理的服务之上。

   ![Computer vision tools - Feast](img/a46d2ca6176dbb6e22d889cfe3ec7c1c.png)

   *Fig: Workflow with Feast [[Source](https://web.archive.org/web/20230117104424/https://feast.dev/)]*

3. [SageMaker](https://web.archive.org/web/20230117104424/https://aws.amazon.com/sagemaker/)

   Amazon SageMaker 功能商店是一个专门构建的存储库，您可以在其中存储和访问功能，因此在团队之间命名、组织和重用功能更加容易，无需编写额外的代码或创建手动流程来保持功能的一致性。

   ![Computer vision tools - SageMaker](img/d2d297249bf73ef039ea06a7759fed19.png)

   *Fig: Other features of Amazon SageMaker [[Source](https://web.archive.org/web/20230117104424/https://www.domo.com/domopalooza/resources/amazon-sagemaker-adoption)]*

4. [字节跳动](https://web.archive.org/web/20230117104424/https://www.bytehub.ai/)

   存储时间序列数据的另一个显著特征。这个开源、方便、基于 Python 的功能库提供了：

   * 类似熊猫的数据和功能界面
   * 每个特征的时间序列
   * 用于元数据存储的数据库
   * 每个名称空间的数据存储位置
   * 与 Jupyter 笔记本等流行工具兼容

## 模型开发

### 模型注册表

构建 ML 模型的核心思想是不断改进模型，这就是为什么 MLOps 增加了另一个关键的连续性支柱，称为持续培训（除了持续集成和持续发展）。模型注册中心通过维护模型血统、源代码版本和注释来帮助您完成这项任务。以下是您可以用来存储这些信息的一些工具及其主要功能，以帮助您进行选择：
