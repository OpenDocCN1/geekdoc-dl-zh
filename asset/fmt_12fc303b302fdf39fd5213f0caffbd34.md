
为了在生产中监控我们的模型，我们将使用完美的开源组合 [Prometheus 和 Grafana](https://web.archive.org/web/20221206141011/https://prometheus.io/docs/visualization/grafana/)——`Prometheus`是一个时间序列数据库，用于收集监控数据，`Grafana`将监控的指标和组件可视化在图表上。有非常有用的文档和教程，告诉我们如何将它们转换成 ML 监控服务。它们是非常强大的工具。

我们还将考虑使用 [Prometheus 的 Alertmanager](https://web.archive.org/web/20221206141011/https://prometheus.io/docs/alerting/latest/alertmanager/) 从我们的工具发送服务报告之外的通知，以实现持续监控和可观察性。

对于日志系统指标，我们将使用来自 [ELK 栈](https://web.archive.org/web/20221206141011/https://www.elastic.co/what-is/elk-stack)的 [Elasticsearch](https://web.archive.org/web/20221206141011/https://www.elastic.co/elasticsearch/) ，因为它是开源的，受流行平台支持。

我们还可以记录对我们系统的 API 调用的详细信息；成功的、失败的和超时的调用。

我们还可以跟踪吞吐量，因为这是一个核心规范，根据系统进行的交易量、它处理的请求数量以及交付前 n 名(这可能是前 5 名或前 10 名，取决于客户的请求)推荐文章所用的时间，以及它们在数据库中的相似性得分。

### 模型管理工具

[Neptune.ai](/web/20221206141011/https://neptune.ai/product/model-registry) 可以作为每次训练运行的**模型注册表**。模型版本可以被记录下来，以便进行追溯。

对于**工作流调度和编排**，我们将使用 [Apache Airflow](https://web.archive.org/web/20221206141011/https://airflow.apache.org/) ，这可能是最广泛使用的编排工具。

### 模型治理工具

在能够解释模型建议方面，我们将使用 [SHAP](https://web.archive.org/web/20221206141011/https://shap.readthedocs.io/en/latest/example_notebooks/overviews/An%20introduction%20to%20explainable%20AI%20with%20Shapley%20values.html) ，因为它可以给我们一个[总体解释](https://web.archive.org/web/20221206141011/https://stats.stackexchange.com/a/394944/216023)为什么模型做出某些预测。

这就是实现选择—您可以看到它是基于结构构建的，并且符合我们在规划阶段定义的需求和范围。我们现在将继续使用我们之前看到的 AWS 架构良好的框架(机器学习镜头)。

#### 用架构良好的框架内联评审架构

**卓越运营**

*   我们能够在 ML 工作流的早期识别端到端架构和操作模型。
*   我们确保整合对机器学习工作负载的持续监控和测量。
*   我们根据我们的问题陈述、需求和预算建立了一个模型再培训策略。
*   我们在培训管道中实现了对模型和工件进行版本控制的组件。
*   我们的自动化工作流和将我们的训练代码提交给工作流工具确保了我们模型的持续集成和部署。

**安全**

*   到目前为止，我们只实施了数据和模型谱系可追溯性——这是一个很好的补充。
*   在实施过程中，我们将使用的大多数工具都提供了访问级别控制，因此我们可以遵循安全最佳实践。
*   我们可以期待规划其他措施，例如生产环境的运营安全、灾难恢复，以及对传输中和静态的流数据源中的数据进行加密。
*   审计安全措施也将是这个架构允许我们做的事情。

**可靠性**

*   到目前为止，我们已经能够使我们的系统运行时不可知，并训练我们的模型一次，并在任何地方运行它。
*   对于 `Apache Beam` 和 `Apache Airflow`，我们需要做的一件事是为接收到数据管道中的数据实现可测试性。

**性能效率**

*   `Kubernetes` 可以限制资源来运行我们的工作负载，它会自动调整我们的工作负载，以优化 ML 工作负载的资源。
*   使用 `Prometheus` 和 `Grafana` 监控系统指标可以帮助我们跟踪模型的资源使用情况。
*   我们的监控工具将通过系统指标实现对系统性能的持续监控和测量。

**成本优化**

*   我们的架构允许流式传输任何大小的数据集，无论大小，我们都可以考虑尝试不同的大小。
*   我们的大多数工具目前都是内部部署的，但由于我们的运行时环境是可移植的，我们总是可以将其迁移到托管基础架构中。
*   我们可以在 `Kubernetes` 的 `YAML` 文件中指定 ML 工作负载所使用的资源。

### 你的挑战

一开始，我说我要给你一个挑战。这是:

对于承诺次日履行的企业，您将如何构建一个需要与订单管理服务集成的欺诈检测系统？

你可以随意定义你想要的业务，但是你可能要考虑一个比前一个项目更大的范围。

如果您准备好迎接挑战，您可以在本文末尾的“为您的项目选择最佳 MLOps 架构的参考资料”一节中找到我(基于该问题)提出的参考架构示例。祝你好运！

## 现在轮到您了:您应该如何为您的项目选择最佳的 MLOps 架构？

要为您的项目选择最佳架构，我建议您执行以下操作:

1.  **清楚地理解并阐明项目所需的需求、范围和约束**:这里有一个由 [Michael Perlin](https://web.archive.org/web/20221206141011/https://www.linkedin.com/in/michael-perlin-7227909/) 制作的 [3 集系列视频](https://web.archive.org/web/20221206141011/https://www.youtube.com/channel/UCMsO3QYSkzgixQ_4QgUtGYA)，你可以用它来开始这个项目。其他资源可以在参考和资源部分找到。您的需求应该清楚地陈述业务目标以及什么构成了良好的用户体验。

2.  **根据需求**设计系统的结构，此时不要考虑适合该结构的实现或技术。您的主要目标是根据上一步的要求定义结构。我建议看看其他人在这一点上根据他们自己的系统结构/架构已经做了什么/正在做什么。(*我在本文末尾的参考资料部分链接了一些你可以学习的架构中心*。)

3.  **现在是你决定自己实现的时候了**！在选择工具和技术时，要确保它们足够健壮，能够用于 ML 管道的任何阶段。如果它是一个监控工具，确保它是可扩展的，并且具有所有必要的功能。

4.  最后，**通过使用来自 AWS** 的 [**机器学习架构良好的框架**](https://web.archive.org/web/20221206141011/https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/welcome.html) **设计原则和最佳实践或者任何其他好的模板来证明你的架构。**

要明白，你的架构只是形成了基础，并为你提供了如何构建你的 ML 系统的途径。它不应该把你锁在一个实现盒子里，而应该只给你一个清晰的路径——理解当你迭代地构建你的 ML 系统时，你可以调整事情。这就是为什么敏捷 ML 软件构建是一条可行之路，因此您可以快速发现问题，甚至可以看到更好的工具或平台来帮助您的实现，并帮助您在必要的时间内交付最佳的 ML 系统。

### 您可能会发现一些有用的提示…

1.  遵循**已确立的最佳实践+健壮的工具和实现+尽快发布 MVP**以迭代构建最佳解决方案。

2.  您应该在机器学习项目生命周期的早期就开始考虑和规划您的 MLOps 架构。这将帮助您协调活动，并找到开发和操作中的盲点。

3.  给别人“烤”你的架构的机会。在 [MLOPs 社区](https://web.archive.org/web/20221206141011/https://mlops.community/) Slack 频道经常发生的事情是，我看到其他人上传他们架构的公共版本，让其他人有机会评论它并给出有用的反馈。你可以加入这样的社区，与其他从业者互动，设计你认为你的系统应该是什么样子。允许其他从业者通过共享公共版本和必要的需求来评论它。

4.  如果您发现您的需求可能涉及在一个平台上训练您的模型，并在另一个平台上为其提供服务，无论该平台是内部平台、不同的云供应商还是微控制器/边缘设备，您还可以深入研究[具有多云和多平台解决方案的混合 ML 系统](https://web.archive.org/web/20221206141011/https://www.kubeflow.org/docs/about/use-cases/#end-to-end-hybrid-and-multi-cloud-ml-workloads)以及嵌入式系统 MLOps 架构。

## 结论

在本文中，我们了解到:

*   用于培训和服务的通用 MLOps 架构模式，
*   如何为您的项目选择最佳的 MLOps 架构，
*   为您的项目选择最佳 MLOps 架构的框架，
*   最重要的是:

![MLOps architecture 2](img/0a04230542dc4bb9944bef6a276138e0.png)

*Source: Author*

感谢您的阅读！

### 为您的项目选择最佳 MLOps 架构的资源

1.  如果您想了解有关分析数据科学业务需求的更多信息，请查看 Pluralsight 上的[课程。](https://web.archive.org/web/20221206141011/https://app.pluralsight.com/library/courses/data-science-business-requirements-analyzing/table-of-contents)

2.  对于**架构模板**，查看；

3.  想为您的 MLOps 实施选择强大的工具吗？在 [Neptune.ai 的博客](/web/20221206141011/https://neptune.ai/blog)上查看[这类文章](/web/20221206141011/https://neptune.ai/blog/category/machine-learning-tools)。

4.  想看看实际情况吗？退房；

    1.  你可以参加 [Kumaran Ponnambalam](https://web.archive.org/web/20221206141011/https://www.linkedin.com/learning/instructors/kumaran-ponnambalam) 在 LinkedIn 学习的课程“[架构大数据应用:实时应用工程](https://web.archive.org/web/20221206141011/https://www.linkedin.com/learning/architecting-big-data-applications-real-time-application-engineering)”和“[架构大数据应用:批处理模式应用工程](https://web.archive.org/web/20221206141011/https://www.linkedin.com/learning/architecting-big-data-applications-real-time-application-engineering)”。

    2.  同样，另一个更好地设计 ML 系统的方法是看看别人在做什么。关于 Quora、优步、网飞、DoorDash、Spotify 或其他不太知名的公司如何构建自己的系统，有一些网络研讨会和博客帖子。退房；

        1.  YouTube 上的 MLconf 是非常好的课程。
        2.  YouTube 上的数据块视频。
        3.  我最近写了一篇关于 8 家公司如何实施 MLOps 的文章，你可以在这里查看。

5.  这里有一个最近发布的[如何从零开始构建一个 ML 平台](https://web.archive.org/web/20221206141011/https://www.youtube.com/watch?v=s8Jj9gzQ3xA)，我想你会觉得有用。

6.  如果你想将你自己和你的团队从所有第三方工具中抽象出来，并为每个组件使用单独的工具，你可以考虑使用一些好的 MLOps 平台:[管理机器学习生命周期的最佳 MLOps 平台](/web/20221206141011/https://neptune.ai/blog/best-mlops-platforms-to-manage-machine-learning-lifecycle)

7.  我对所给挑战的解决方案。

### 参考
