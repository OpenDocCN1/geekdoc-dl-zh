
# 机器学习团队在生产中使用 CI/CD 的 4 种方式

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/ways-ml-teams-use-ci-cd-in-production>

[DevOps](https://web.archive.org/web/20220926093601/https://en.wikipedia.org/wiki/DevOps) 中的一个核心概念现在正在走向机器学习操作（[MLOps](/web/20220926093601/https://neptune.ai/blog/mlops)）是 CI/CD——持续集成和持续交付或持续部署。CI/CD 作为核心 DevOps 实践，包含了通过简化应用程序的构建、测试和生产部署来可靠地交付软件应用程序的工具和方法。让我们在下面定义这些概念：

* [连续交付](https://web.archive.org/web/20220926093601/https://en.wikipedia.org/wiki/Continuous_delivery)（CD）是将每个构建部署到类似生产的环境中，并在部署之前执行应用程序的自动化集成和测试的实践。
* [持续部署](https://web.archive.org/web/20220926093601/https://en.wikipedia.org/wiki/Continuous_deployment)（CD）通过将应用程序的配置和部署自动化到生产环境，补充了额外步骤的持续集成。

![Continuous Integration vs Continuous Delivery vs Continuous Deployment](img/825565c3cd2e591d422547646a545f7f.png)

*Continuous Integration vs Continuous Delivery vs Continuous Deployment | [Source](https://web.archive.org/web/20220926093601/https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)*

过去几年开发的大多数 CI/CD 工具都是为传统软件应用程序而专门构建的。您（可能）知道，开发和部署传统软件应用程序与构建和部署机器学习（ML）应用程序在许多方面有很大不同。这些问题就变成了：

* ML 团队如何采用现有的 CI/CD 工具来适应他们的机器学习用例？
* 有没有更好的专门为 ML 应用程序构建的选项？

在本文中，您将了解 4 个不同的团队如何使用或已经使用 CI/CD 概念、工具和技术来构建和部署他们的机器学习应用程序。本文的目的是从这些团队实施的不同解决方案（包括其使用案例）中，为您提供 CI/CD 使用的广阔视角。

## 使用 Azure DevOps 为机器学习（ML）提供持续集成和交付（CI/CD）

在本节中，我们将介绍一个团队的工作流程，该团队在 [Azure DevOps](https://web.archive.org/web/20220926093601/https://azure.microsoft.com/en-us/services/devops/) 中为其机器学习工作负载编排 CI/CD 流程。他们的机器学习工作负载大多运行在 [Azure Cloud](https://web.archive.org/web/20220926093601/https://azure.microsoft.com/en-us/) 上。

*感谢 [Emmanuel Raj](https://web.archive.org/web/20220926093601/https://www.linkedin.com/in/emmanuelraj7/) 接受我的采访，介绍他的团队如何为他们的 ML 工作负载进行 CI/CD。这一部分利用了采访中 Emmanuel 的回答和他关于 MLOps 的非常实用的书；[【工程机器学习运算】](https://web.archive.org/web/20220926093601/https://www.amazon.com/gp/product/1800562888/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=1800562888&linkCode=as2&tag=aischool-20&linkId=be8ff7bb86db916ab514294d387c3c8c)。*

### 工业

零售和消费品。

### 用例

这个团队帮助零售客户使用机器学习以自动化的方式解决问题。当用户提出票证或票证由维护问题产生时，机器学习用于将票证分类为不同的类别，帮助更快地解决票证问题。

### 概观

为了协调他们的 CI/CD 工作流，团队使用了 Azure DevOps [产品套件](https://web.archive.org/web/20220926093601/https://azure.microsoft.com/en-in/solutions/devops/#products)。他们还为 ML 工作负载配置了开发和生产环境。这些工作流由所有 CI/CD 流程组成，这些流程发生在将模型部署到生产之前的**和部署之后的**。

### 将模型部署到生产之前的 CI/CD 工作流

1. 使用[发布管道](https://web.archive.org/web/20220926093601/https://docs.microsoft.com/en-in/azure/devops/pipelines/build/triggers?view=azure-devops#classic-release-pipelines)将工件部署到基础设施目标。在开发环境中测试之后，发布管道将工件转移到[质量保证](https://web.archive.org/web/20220926093601/https://medium.com/globant/designing-a-qa-strategy-for-a-machine-learning-application-c3a577926686)（或 QA）阶段。
2. **模型测试发生在 QA 阶段**，团队在模型服务上执行 [A/B 测试](https://web.archive.org/web/20220926093601/https://netflixtechblog.com/what-is-an-a-b-test-b08cc1b57962)和[压力测试](https://web.archive.org/web/20220926093601/https://en.wikipedia.org/wiki/Stress_testing_(software)#:~:text=Stress%20testing%20is%20a%20software,for%20all%20types%20of%20software.)，以确保模型准备好部署到生产环境。
3. 人类验证者，通常是产品所有者，确保模型通过测试，已经被验证，然后批准模型使用发布管道被部署到生产环境中。

### 将模型部署到生产后的 CI/CD 工作流

1. 在将模型部署到生产中后，团队**设置 cron 作业**（作为其 CI/CD 管道的一部分），每周监控[数据漂移](https://web.archive.org/web/20220926093601/https://docs.evidentlyai.com/reports/data-drift)和[概念漂移](https://web.archive.org/web/20220926093601/https://neptune.ai/blog/concept-drift-best-practices)的模型指标，以便当出现需要重新训练模型的不可接受的漂移时，管道可以被[触发](https://web.archive.org/web/20220926093601/https://docs.microsoft.com/en-in/azure/devops/pipelines/process/scheduled-triggers?view=azure-devops&tabs=yaml)。
2. 他们还通过检查 Azure DevOps 管道中的管道版本来监控生产中 CI/CD 管道的性能。检查的目的是确保他们的 CI/CD 管道处于健康和稳定的状态。他们在检查 CI/CD 渠道时遵循的指导方针包括：
   * 定期审核系统日志和事件。
   * 集成自动化验收测试。
   * 需要拉请求来改变管道。
   * 在将每个故事或功能添加到管道之前，对它们进行同行代码评审。
   * 定期报告对团队所有成员可见的指标。

总而言之，Azure DevOps 为团队提供了一套有用的工具，使开发（机器学习；模型构建）和运营团队和谐地工作。

## 使用 Jenkins 和 Argo 工作流实现 ML 与 GitOps 的持续集成和交付（CI/CD）

在本节中，您将了解一个团队如何能够创建一个框架来编排他们的机器学习工作流，并使用 [GitOps](https://web.archive.org/web/20220926093601/https://www.gitops.tech/) 运行 CI/CD 管道。

感谢格林斯团队前 ML 工程师 [Tymoteusz Wolodzko](https://web.archive.org/web/20220926093601/https://www.linkedin.com/in/twolodzko/) 接受我的采访。本节利用了 Tymoteusz 在采访中得到的回复以及他在 Neptune.ai 博客上发表的 [案例研究博文](/web/20220926093601/https://neptune.ai/blog/mlops-at-greensteam-shipping-machine-learning-case-study)。

### 工业

计算机软件

### 用例

[greens team](https://web.archive.org/web/20220926093601/https://www.greensteam.com/)——一家 i4 Insight 公司为海洋行业提供软件解决方案，帮助减少燃料消耗。过量使用燃料既费钱又对环境有害，国际海事组织要求船只经营者更加环保，到 2050 年减少 50% 的二氧化碳排放量。

### 概观

为了实现 CI/CD，团队利用 Jenkins 运行代码质量检查的 [GitOps](https://web.archive.org/web/20220926093601/https://www.gitops.tech/) 和在测试环境中使用类似生产运行的冒烟测试。团队有一个模型代码的单一管道，每个拉请求都经过代码审查和自动化的[单元测试](https://web.archive.org/web/20220926093601/https://en.wikipedia.org/wiki/Unit_testing)。

拉取请求还经过了自动化的[冒烟测试](https://web.archive.org/web/20220926093601/https://en.wikipedia.org/wiki/Smoke_testing_(software))，在测试中，他们训练模型并进行预测，在一小块真实数据上运行整个端到端管道，以确保管道的每个阶段都按照预期运行，不会出现任何问题。

对于模型的连续交付，在训练每个模型之后，生成模型质量报告，并且在它们最终被手动部署之前，由领域专家通过手动过程进行审查，在得到领域专家的验证并且通过所有先前的检查之后。

### 了解 GitOps

GitOps 在一些常见的 [DevOps 原则](https://web.archive.org/web/20220926093601/https://www.devopsagileskills.org/dasa-devops-principles/)、[实践](https://web.archive.org/web/20220926093601/https://www.netapp.com/devops-solutions/what-is-devops/)和[工具](https://web.archive.org/web/20220926093601/https://www.guru99.com/devops-tools.html#:~:text=DevOps%20Tool%20is%20an%20application%20that%20helps%20automate%20the%20software%20development%20process.&text=DevOps%20tool%20also%20enables%20teams,and%20helps%20reduce%20manual%20efforts.)之上应用了以 Git 为中心的方法。在 GitOps 中，存储在存储库中的代码和配置被认为是事实的来源，其中基础设施适应代码的变化。GitOps 帮助他们在亚马逊 EKS 以团队要求的速度交付管道，没有运营问题。

### 代码质量检查和使用 Jenkins 管理 CI 渠道

Jenkins 是开发人员中最流行的持续集成工具之一。该团队采用 Jenkins 进行持续集成，以使他们的测试、检查和评审套件更加高效。

1. 为了保持代码质量的一致性，他们把所有的代码检查都移到了包含模型代码的 [Docker](https://web.archive.org/web/20220926093601/https://www.docker.com/) 容器中，这样包括 [flake8](https://web.archive.org/web/20220926093601/https://pypi.org/project/flake8/) 、 [black](https://web.archive.org/web/20220926093601/https://pypi.org/project/black/) 、 [mypy](https://web.archive.org/web/20220926093601/http://mypy-lang.org/) 、 [pytest](https://web.archive.org/web/20220926093601/https://pytest.org/) 在内的代码质量检查工具的版本和配置都统一了。这也帮助他们将本地开发设置与他们在 Jenkins 上使用的相统一。
2. Docker 确保他们不再有不同版本的依赖关系的问题，这些问题可能会导致本地和 Jenkins 或生产中的不同结果。
3. 对于本地开发，他们有一个 [Makefile](https://web.archive.org/web/20220926093601/https://makefiletutorial.com/) 来构建 [Docker 映像](https://web.archive.org/web/20220926093601/https://docs.docker.com/engine/reference/commandline/images/)并对代码运行所有的检查和测试。
4. 对于代码审查，他们设置了 Jenkins，它作为 CI 管道的一部分运行相同的检查。

### 使用 Argo 管理 CI/CD 管道

该团队需要在不同的场景中针对不同客户的多个数据集测试他们的模型。正如 Tymoteusz Wolodzko 在他的 [explainer 博客帖子](/web/20220926093601/https://neptune.ai/blog/mlops-at-greensteam-shipping-machine-learning-case-study)中承认的那样，这不是他们想要手动设置和运行的东西。

他们需要能够轻松插入生产环境的流程编排和自动化管道。对他们的 ML 代码进行 Dockerizing 使得跨不同环境移动应用程序变得容易，这包括生产环境。

对于编排，团队从[气流](https://web.archive.org/web/20220926093601/https://airflow.apache.org/)切换到 [Argo 工作流](https://web.archive.org/web/20220926093601/https://argoproj.github.io/workflows/)，因此插入他们的容器只是写几行 YAML 代码的问题。

Argo Workflows & Pipelines 是一个开源的容器原生工作流引擎，用于在 Kubernetes 上编排并行作业。这是一个完全为 Kubernetes 设计的云原生解决方案。您可以定义管道工作流，其中各个步骤被视为一个容器。

Argo 工作流允许团队在其亚马逊 EKS 集群上轻松运行机器学习或数据处理的计算密集型作业。流水线中的模型将根据预定的任务定期进行再训练，并接受必要的测试和检查。但是在部署模型之前，它们要经过领域专家的审查和审计。一旦专家确认模型适合部署，那么模型将被手动部署。

下图显示了团队针对 ML 工作负载的整个体系：

[![GreenSteam-MLOPs-toolstack_1](img/0b6e9156723fa08f4306a9500a3b2e5c.png)](https://web.archive.org/web/20220926093601/https://i0.wp.com/neptune.ai/wp-content/uploads/GreenSteam-MLOPs-toolstack_1.png?ssl=1)

*MLOps technological stack at GreenSteams | [Source](/web/20220926093601/https://neptune.ai/blog/mlops-at-greensteam-shipping-machine-learning-case-study)*
