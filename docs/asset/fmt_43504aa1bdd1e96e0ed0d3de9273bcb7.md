
# 这些来源是什么？

## 请求车身参数

这是接收用于预测的特征的最简单方式。获取这些特性并将它们传递给 ML 模型的责任被委托给推理 API Web 服务的客户或消费者。然而，这并不是最常见的特征供给方式。事实上，请求参数往往包含从其他来源获取特征向量所需的唯一标识符。这些通常是用户 id、内容 id、时间戳、搜索查询等。

## 数据库

根据特性模式和延迟的可发展性需求，特性可以存在于不同的数据库中，如 Cassandra、DynamoDb、Redis、PostgreSQL 或任何其他快速 NoSQL 或 SQL 数据库。从在线服务获取这些功能非常简单。您可以使用任何 Python 库，如用于 DynamoDb 的 `boto`、用于 redis 的 `pyredis`、用于 PostgreSQL 的 `psycopg2`、用于 mysql 的 `mysql-connector-python`、用于 cassandra 的 `cassandra-driver` 等等。

数据库中的每一行都有一个主键或索引，在运行时可用于每个预测请求。其余的列或值将是您可以使用的功能。

为了填写这些表格，我们可以根据要计算的特征的性质使用不同的方法：

### 批处理作业

这些是计算密集型、繁重且“缓慢”的，这就是为什么它们只提供由它们需要多*新鲜*所定义的特定类型的功能。当构建不同的用例时，你会意识到不是每个模型都需要实时特性。如果你使用的是产品的平均评分，你不需要每秒计算一次平均值。像这样的大多数特征只需要一个日常计算。如果该功能需要高于 1 天的更新频率，您应该开始考虑批处理作业。

![Batch processing example](img/59c1b1adf8ede3545e8da11f45f40523.png)

*An example of a batch processing | [Source](https://web.archive.org/web/20230106144203/https://datawhatnow.com/batch-processing-mapreduce/)*

谈到常见的技术堆栈，老朋友们开始为不同的目的和规模服务：

- 气流+ DBT 或 Python 是调度和运行这些作业的良好开端。
- 如果在分布式内存方面需要更大的规模，我们可以开始考虑 Kubernetes 集群来执行 Spark 或 Dask 作业。

一些流程编排工具的替代品是 Prefect、Dagster、Luigi 或 Flyte。看看[数据科学编排和工作流工具](/web/20230106144203/https://neptune.ai/blog/best-workflow-and-pipeline-orchestration-tools)的对比。

### 流接收

需要流或（近）实时计算的功能对时间很敏感。需要实时功能的常见用例有欺诈检测、实时产品推荐、预测性维护、动态定价、语音助手、聊天机器人等。对于这样的用例，我们需要一个非常快速的数据转换服务。

![Building ML pipeline with Feature](img/c6e03fa1b5bb2973cc9db53e328bd3df.png)

*Building ML pipeline with Feature | [Source](https://web.archive.org/web/20230106144203/https://medium.com/data-for-ai/building-real-time-ml-pipelines-with-a-feature-store-9f90091eeb4)*

这里有两个重要的维度需要考虑——**频率**和**复杂度**。例如，计算单个交易的“当前价格与月平均价格的标准差”既是实时的，也是复杂的汇总。

![Feature Store Streaming Ingestion](img/fc411d4faea2a2f74b4397eb17d1f51c.png)

*Amazon SageMaker Feature Store Streaming Ingestion | [Source](https://web.archive.org/web/20230106144203/https://aws.amazon.com/es/blogs/aws-spanish/ingesta-de-streaming-con-amazon-sagemaker-feature-store-para-tomar-decisiones-respaldadas-por-ml-casi-en-tiempo-real/)*

除了有一个收集事件的流工具（Kafka）之外，我们还需要一个高速和可伸缩的（每秒处理任意数量的事件）功能即服务（如 AWS Lambda）来读取和处理这些事件。更重要的是，转换服务需要支持聚合、分组、连接、自定义函数、过滤器、滑动窗口，以便在给定的时间段内每隔 X 分钟或小时计算数据，等等。

# 特性存储在 MLOps 架构中处于什么位置？

特征库是 ML 平台的固有部分。如前所述，自从第一批 ML 车型投入生产以来，它就一直是其中的一部分，但直到几年前，这一概念才在 MLOps 世界中获得了自己的身份。

可以使用 Neptune、MLFlow 或 SageMaker Experiments 等实验跟踪工具来跟踪要素数据源。也就是说，假设您正在训练一个欺诈检测模型，并且您使用了另一个团队构建的一些共享功能。如果您将这些要素元数据记录为参数，则在跟踪实验时，它们将与您的实验结果和代码一起被版本化。

![Orchestrating Spark ML Pipelines and MLflow for Production](img/e95e651e74ed5bbeec53828ea6719e74.png)

The Killer Feature Store: Orchestrating Spark ML Pipelines and MLflow for Production | [Source](https://web.archive.org/web/20230106144203/https://www.slideshare.net/databricks/the-killer-feature-store-orchestrating-spark-ml-pipelines-and-mlflow-for-production)

此外，当模型处于生产阶段时，它们成为关键部分。现场直播时，有几个组件需要同步和密切监控。如果其中一个失败，预测可能会很快降级。这些组件是功能计算和摄取管道以及来自生产服务的功能消费。计算管道需要以特定的频率运行，以便特征的新鲜度不会影响在线预测。例如：如果一个推荐系统需要知道你昨天观看的电影，那么在你再次进入媒体流服务之前，应该运行特征管道！

# 如何实现功能商店？

在本节中，我们将讨论不同的架构，这些架构可以针对数据科学团队的不同阶段和规模来实施。在[这篇非常好的文章](https://web.archive.org/web/20230106144203/https://eugeneyan.com/writing/feature-stores/)中，你可以看到作者如何使用*需求层次*来非常明确地展示哪些是你需要解决的主要问题。他将 ***访问*** 需求，包括透明性和血统，作为比 ***服务*** 更基础性的需求。我不完全同意，因为产品中的特性可用性释放了更高的商业价值。

下面给出的建议将基于 AWS 服务（尽管它们可以很容易地与其他公共云服务互换）。

## 最简单的解决方案

这种架构基于托管服务，托管服务需要较少的维护开销，更适合能够快速运行的小型团队。

我的初始设置是 Redshift 作为离线存储，DynamoDB 作为在线键值存储，Airflow 管理批量特征计算作业。此外，Pandas 作为两种选择的数据处理引擎。在这种架构中，所有要素计算管道都在 Airflow 中进行调度，并且需要使用 Python 脚本来接收数据，这些脚本从红移或 S3 中提取数据，对其进行转换，并将其放入 DynamoDB 以用于在线服务，然后再次放入红移以用于离线要素存储。

![The initial setup chart](img/2ae92301157bf7d3b4b6da8da28b128f.png)

*The initial setup | Source: author*

## 中型功能商店

如果您已经在处理大数据、接近实时的功能需求以及跨数据科学团队的可重用性需求，那么您可能正在寻求跨功能管道的更多标准化和某种程度的可重用性。

在这种情况下，当数据科学团队规模相对较大时（比如说，超过 8-10 名数据科学家），我会建议开始使用第三方功能商店供应商。首先，我会探索 Feast，因为它是最常用的开源解决方案，并且可以在现有的基础设施上工作。您可以将 Redshift 用作离线特性存储，将 DynamoDB 或 Redis 用作在线特性存储。对于延迟要求较低的在线预测服务，后者速度更快。[Feast](https://web.archive.org/web/20230106144203/https://feast.dev/) 将通过他们的 SDK 和网络用户界面（尽管仍处于试验阶段）帮助分类和提供功能。如果你想要一个全面管理的商业工具，我恳求你尝试一下[泰克顿](https://web.archive.org/web/20230106144203/https://www.tecton.ai/product/)。

如果有大数据需求，现在可以使用普通 Python 或 Spark 开发特性计算管道，利用 [Feast SDK](https://web.archive.org/web/20230106144203/https://rtd.feast.dev/en/master/) 管理数据摄取。

![Running Feast in production](img/3f3227b62b8ef978d7d82153ab2afb35.png)

*Running Feast in production | [Source](https://web.archive.org/web/20230106144203/https://docs.feast.dev/how-to-guides/running-feast-in-production)*

在这种规模下，也很可能有一些实时特性和新鲜度需求的用例。在这种情况下，我们需要一个流媒体服务，将功能直接吸收到在线功能商店中。我们可以使用 Kinesis 服务和 AWS Lambda 将特征向量直接写入 Redis 或 DynamoDB。如果需要窗口聚合，那么 Kinesis 数据分析、KafkaSQL 或 Spark Streaming 可能是合理的选择。

## 企业级功能商店

在这个阶段，我们假设该公司有大量的数据科学家为不同的业务或技术领域创建不同类型的模型。为这种规模的开发团队设置架构的一个关键原则是提供一个可靠的、可伸缩的、安全的、标准化的数据平台。因此，SLA、GDPR、审计和访问控制列表是必须实施的强制性要求。在每个组织规模中，这些都是需要考虑的要点，但在这种情况下，它们扮演着重要的角色。

![Feature Store](img/16efc40d7321b56d4722dd16ce776507.png)

feature store explained | [Source](https://web.archive.org/web/20230106144203/https://www.featureform.com/post/feature-stores-explained-the-three-common-architectures)

技术领域的大多数大公司都根据自己的需求、安全原则、现有基础设施和托管可用性建立了自己的功能商店，以避免在服务完全托管的情况下出现单点故障。

但如果情况并非如此，并且你正在运行一个公共云繁重的工作负载，那么使用 AWS [SageMaker 功能商店](https://web.archive.org/web/20230106144203/https://aws.amazon.com/sagemaker/feature-store/)或 [GCP Vertex AI 功能商店](https://web.archive.org/web/20230106144203/https://cloud.google.com/vertex-ai/docs/featurestore)可能是不错的选择。他们的 API 与开源产品非常相似，如果你已经在使用 SageMaker 或 Vertex，那么设置他们的特性存储服务应该很简单。

![Amazon SageMaker Feature Store](img/0918088d3295a875d34de8e14d323a86.png)

*Amazon SageMaker Feature Store for machine learning | [Source](https://web.archive.org/web/20230106144203/http://amazon%20sagemaker%20feature%20store%20for%20machine%20learning%20(ml)/)*

Databricks 还提供嵌入式功能存储服务，这也是一个很好的选择，可以与像 [MLFlow](https://web.archive.org/web/20230106144203/https://mlflow.org/) 这样的工具完美兼容。

![Databricks Feature Store](img/ad3f4cbd76eaffc0259358d26b500ffb.png)

*Databricks Feature Store | [Source](https://web.archive.org/web/20230106144203/https://www.databricks.com/it/product/feature-store)*

# 购买还是制造的问题

MLOps 的格局一直由脸书、网飞、优步、Spotify 等大玩家主导和塑造。这些年来，通过他们非常有影响力的工程师和博客。但是 ML 团队应该能够认识到他们在自己的组织、团队和业务领域中运作的环境。一个 20 万用户的应用程序不需要 2000 万用户的规模、标准化和僵化。这就是为什么[合理规模的 m lops](/web/20230106144203/https://neptune.ai/blog/mlops-at-reasonable-scale)成为不在 FAANG 类公司工作的资深从业者的热门话题。

![Graphic explanation of a feature store](img/5ca493b5c0265ef1acaebc03a371ced7.png)

*Explanation of a feature store | [Source](https://web.archive.org/web/20230106144203/https://towardsdatascience.com/do-you-need-a-feature-store-35b90c3d8963)*

## 谁应该建立一个功能商店？

正如本文开头所提到的，在内部构建一个类似于商店的功能平台和购买一个商业或开源产品，如 T2 盛宴、霍普斯沃斯、T3 或 T4 泰克顿 T5 之间，存在着一场持续的争斗。这种紧张关系的存在主要是因为这些产品在其架构和 SDK 中可能会有某种程度的固执己见。因此，这些工具中的大多数需要有一个中央服务来处理在线商店上的功能服务，这成为生产 ML 服务的单点故障。

此外，一些其他产品是完全 SaaS，成为一些团队不确定的关键部分。因此，ML 工程师怀疑是否在他们的 MLOps 旅程中过早地使用这些工具。

在中小型公司或初创公司中，ML 和数据工程团队共享相同的技术堆栈是非常常见的。出于这个原因，迁移到一个特性商店可能会引起很大的麻烦，并暴露一些隐藏的成本。在计划、遗产维护、操作性、两面性等方面。，它成为另一个具有不同于传统数据工程的特定 SDK 的基础设施。

## 谁应该购买功能商店？

为了从商业功能商店中获取最大价值，您的用例以及数据科学团队的设置需要与它们提供的核心优势保持一致。严重依赖实时复杂 ML 用例的产品，如推荐系统、动态定价或欺诈检测，是最能利用这些工具的产品。

一个庞大的数据科学家团队也是拥有特征库的一个很好的理由，因为它将提高生产率和特征的可重用性。除此之外，它们通常提供一个很好的 UI 来发现和探索特性。尽管如此，商业特性库 SDK 和 API 提供了一组标准，以更为一致的方式获取和检索特性。作为副产品，数据被治理，可靠的元数据总是被记录。

在各种各样的 ML 团队领域中，上述情况并不总是满足的，并且建立这些新的商业栈有时仅仅是工程师的个人开发愿望，以跟上新技术的发展。

这就是为什么仍然有团队没有迁移到一个完整打包的特性库，而是仍然依赖现有的数据工程栈来运行他们的产品特性工程层。在我看来，这是完全正确的。

总而言之，特性存储只是在现有的数据工程堆栈上添加了一个方便的外壳，以提供统一的访问 API，一个发现和管理特性集的漂亮 UI，保证在线和特性存储之间的一致性，等等。但是所有这些特性并不是每个 ML 团队用例的关键。

# 结论

我希望这篇文章提供了一个关于什么是特性存储的广阔的视野。但更重要的是，它们之所以必要的原因，以及构建时需要解决的关键组件。

功能存储对于提升数据科学行业的生产服务是必要的。但是你需要他们背后的工程师。ML 工程师角色对于处理特征管道是至关重要的，因为它们只是一种特定类型的数据转换和摄取过程。像这样的混合角色使数据科学家能够更加专注于实验方面，并保证高质量的交付成果。

此外，我特别注意解释了*构建与购买*的困境。从我个人的经验来看，这个问题在任何一个成熟的 ML 团队中迟早都会出现。我试图描述它们对实现速度和标准化至关重要的情况，但也留下了一些思考，即为什么环境意识对于实现这项新技术是必要的。有经验的高级角色应考虑他们所处的 MLOps 旅程阶段。
