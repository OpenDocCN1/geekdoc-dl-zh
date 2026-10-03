
# 分布式训练：框架与云平台指南

## 在多个 GPU 之间快速扩展

- 如果您希望在多个 GPU 之间快速扩展单个 GPU 脚本。
- 如果你使用微软 Azure 作为你的云计算平台。

![Distributed training: Ray](img/cde47843a938193e3e4f343ae066ece5.png)

*Distributed training: Ray | [Source](https://web.archive.org/web/20230307085657/https://github.com/ray-project/ray)*

## Ray 框架

`Ray` 是构建在 `Pytorch` 之上的另一个用于分布式培训的开源框架。它提供了在任何云提供商上启动 GPU 集群的工具。与我们迄今为止讨论的任何其他库不同，`Ray` 非常灵活，可以在任何地方工作，如 Azure、GCD、AWS Apache Spark 和 Kubernetes。

`Ray` 在其捆绑包中提供了以下库，用于超参数调整、强化学习、深度学习、缩放等等：

1. [调优](https://web.archive.org/web/20230307085657/https://docs.ray.io/en/master/tune.html)：可伸缩超参数调优。
2. [RLlib](https://web.archive.org/web/20230307085657/https://docs.ray.io/en/master/rllib/index.html)：分布式强化学习。
3. [Train](https://web.archive.org/web/20230307085657/https://docs.ray.io/en/master/train/train.html)：分布式深度学习，目前测试版。
4. [数据集](https://web.archive.org/web/20230307085657/https://docs.ray.io/en/master/data/dataset.html)：分布式数据加载和计算，目前处于测试版。
5. [发球](https://web.archive.org/web/20230307085657/https://docs.ray.io/en/master/serve/index.html)：可伸缩可编程发球。
6. [工作流程](https://web.archive.org/web/20230307085657/https://docs.ray.io/en/master/workflows/concepts.html)：快速、持久的应用流程。

除了这些库之外，`Ray` 还集成了第三方库和框架，允许您以最少的代码更改来开发、培训和扩展您的工作负载。下面给出了集成库的列表：

1. 气流
2. 课堂视觉
3. 达斯克
4. 弗兰贝
5. 霍罗沃德
6. 拥抱面部变形金刚
7. 英特尔分析动物园
8. 约翰·斯诺实验室
9. 莱特格姆
10. 路德维希艾
11. 三月
12. 莫丁（莫丁）
13. 插入记号
14. `PyTorch` 闪电
15. `RayDP`
16. `scikit` 很少学习不在场证明
17. `XGBoost`
18. 优势
19. 它支持 `Jupyter` 笔记本

### Ray 的特点

- 它使您的代码在单台和多台机器上并行运行。
- 它集成了多个框架和库。
- 它适用于所有主要的云计算平台。

### 什么时候用 Ray？

你应该用 `Ray`：

- 如果你想进行分布式强化学习。
- 如果您想要执行分布式超参数调整。
- 如果您想在不同的机器上使用分布式数据加载和计算。
- 如果你想为你的应用服务。

## 分布式培训的云平台

到目前为止，我们已经讨论了可用于支持分布式培训的框架和库。现在，让我们来讨论和探索云平台，在这里您可以使用硬件来高效地训练您的 DL 模型。但在此之前，让我们列出一些标准，让您能够根据自己的需求选择最佳的云平台。

### 选择云平台的标准

- **硬件和软件支持**：学习和理解这些平台提供的硬件（如 GPU、TPU、存储单元等）非常重要。除此之外，你还应该看到他们提供的 API，这样（取决于你的项目）你就可以访问托管设施、容器、数据分析工具等等。
- **可用性区域**：可用性区域是云计算中的一个重要因素，它为用户提供了在世界任何地方建立和部署项目的灵活性。用户也可以随时转移他们的项目。
- **定价**：平台是根据你的使用情况收费，还是提供基于订阅的模式。

现在，让我们讨论云计算选项。我们将讨论两个极其可行的即用型实验笔记本平台和三个最流行的云计算服务。

## Google Colab

`Google Colab` 是中小型项目中最可靠和最容易使用平台之一。`Google Colab` 的一个好处是，你可以轻松地连接到 `Google Cloud`，并且可以使用上面提到的任何 `python` 库。它提供三种型号：

- `Google Colab` 是免费的，它可以让你访问 GPU 和 TPU。但是你可以使用有限的存储和内存。一旦其中任何一个超过，程序就会停止。

![Magic quadrant for cloud infrastructure as a service](img/d0fd6173b31e5a06cc67914295f80c83.png)

*Magic quadrant for cloud infrastructure as a service | [Source](https://web.archive.org/web/20230307085657/https://www.c-sharpcorner.com/article/top-10-cloud-service-providers/)*

![Distributed training: Google Colab](img/dfcfbbab56f0b1df56fd2c824fdf3a96.png)

*Distributed training: Google Colab | [Source](https://web.archive.org/web/20230307085657/https://colab.research.google.com/)*

- **Google Colab Pro** 是 `Google Colab` 的订阅版本，在这里你有额外的内存和存储空间。你可以运行一个很重的模型，但是它也是有限的。
- **Google Colab Pro +** 是一种基于订阅模式的新服务，也很贵。它提供了更快的 GPU 和 TPU 以及额外的内存，因此您可以在相当大的数据集上运行相当大的模型。

下面给出的是三者的官方对比。

## AWS SageMaker

`AWS SageMaker` 是最受欢迎和最古老的分布式培训云计算平台之一。它与 `Apache MXNet`、`Pytorch` 和 `TensorFlow` 非常好地集成在一起，允许您轻松部署深度学习算法，并减少代码修改。`SageMaker` API 有 [18+机器学习算法](https://web.archive.org/web/20230307085657/https://docs.aws.amazon.com/sagemaker/latest/dg/algos.html)，其中一些算法是从零开始重写的，使整个过程变得可扩展和简单。这些内置算法经过优化，可以充分利用硬件。

`SageMaker` 还有一个集成的 `Jupyter` 笔记本，允许数据科学家和机器学习工程师在旅途中构建和开发管道算法，并允许您直接在托管环境中部署它们。您可以从 `SageMaker Studio` 或 `SageMaker` 控制台根据您的需求和偏好配置硬件和环境。所有的托管和开发都按照每分钟的**使用量计费**。

![Distributed training: AWS SageMaker](img/06a002f4b3167ba7c82b36dca7790a62.png)

*Distributed training: AWS SageMaker | [Source](https://web.archive.org/web/20230307085657/https://nub8.net/machine-learning-with-amazon-sagemaker/)*

`AWS SageMaker` 提供数据并行和模型并行分布式培训。事实上，`SageMaker` 还提供了一种混合训练策略，在这种策略中，您可以同时使用模型和数据并行性。

## Google 云计算

谷歌云计算是谷歌在 2010 年开发的，旨在加强他们自己的平台，如谷歌搜索引擎和 `Youtube`。渐渐地，他们开始向公众开放源代码。谷歌云计算提供了所有谷歌平台使用的相同基础设施。

`Google` 云计算为 `TensorFlow`、`Pytorch`、`Scikit-Learn` 等库提供内置支持。此外，除了在工作流程中配置 GPU 之外，您还可以添加 TPU 来加快培训过程。就像我之前提到的，你可以将你的谷歌实验室连接到谷歌云平台，并访问它提供的所有功能。

![Distributed training: AWS SageMaker](img/bcc6223860423af70ee2663afe2a5a74.png)

*Distributed training: AWS SageMaker | [Source](https://web.archive.org/web/20230307085657/https://aws.amazon.com/blogs/machine-learning/the-aws-deep-learning-ami-now-with-ubuntu/)*

![Distributed training: Google Cloud Computing](img/5e891dde35f0099f14209ff5b1cb346c.png)

*Distributed training: Google Cloud Computing | [Source](https://web.archive.org/web/20230307085657/https://cloud.google.com/)*

它提供的一些功能有：

- 计算（虚拟硬件，如 GPU 和 TPU）
- 储物桶
- 数据库
- 建立工作关系网
- 管理工具
- 安全性
- 物联网
- API 平台
- 托管服务

值得注意的是，与 AWS 相比，GCP 的可用性区域较少，但成本也较低。

## 微软 Azure

微软 Azure 是另一个非常受欢迎的云计算平台。`OpenAI` 的一个流行语言模型 `GPT-3` 就是在 Azure 中训练出来的。它还提供了[数据并行](https://web.archive.org/web/20230307085657/https://docs.microsoft.com/en-us/azure/machine-learning/concept-distributed-training#data-parallelism)和[模型并行](https://web.archive.org/web/20230307085657/https://docs.microsoft.com/en-us/azure/machine-learning/concept-distributed-training#model-parallelism)方法，并支持 `TensorFlow` 和 `Pytorch`。事实上，如果你想优化计算速度，你也可以利用优步的 `Horovod`。

Azure 机器学习服务面向编码人员和非编码人员。它只是提供了一个拖放方法，可以优化您的工作流程。它还通过自动机器学习减少了手动工作，可以帮助您开发更智能的工作原型。

![Distributed training: Google Cloud Computing](img/8ae55a95010059dcdbb8e0543c79ccd6.png)

*Distributed training: Google Cloud Computing | Source: Author*

![Distributed training: Microsoft Azure](img/62f6df5ae7a4d384c86c449fc4a91dd6.png)

*Distributed training: Microsoft Azure | [Source](https://web.archive.org/web/20230307085657/https://medium.com/analytics-vidhya/azure-machine-learning-service-part-1-80e43e4af71b)*

Azure Python SDK 还允许您在任何 Python 环境中进行交互，如 `Jupyter` 笔记本、`Visual Studio` 代码等等。在提供服务方面，它与 AWS 和 GCP 非常相似。这些是 Azure 提供的服务：

- 人工智能、机器学习和深度学习
- 计算能力（GPU）
- 分析学
- 区块链
- 容器
- 数据库
- 开发者工具
- DevOps
- 物联网
- 混合现实
- 移动的
- 网络等等

## 云平台对照表

让我们一起来比较一下这三个主要工具，让你在选择时有一个更好的视角。

![Distributed training: Microsoft Azure](img/beb16a7fcd00d0ad73e6564db67325d3.png)

*Distributed training: Microsoft Azure | [Source](https://web.archive.org/web/20230307085657/https://docs.microsoft.com/en-us/azure/azure-portal/azure-portal-dashboards)*

## 最后的想法

在本文中，我们看到了不同的库和工具，它们可以帮助您为自己的深度学习应用程序实现分布式培训。请记住，所有的库都是好的，并且在它们所做的事情上非常有效，最终，这一切都归结于您的偏好和需求。

![Comparison table for cloud platform](img/7f4189da541b7fe12fe77922030e1c6f.png)

*Comparison table for cloud platform | [Source](https://web.archive.org/web/20230307085657/https://medium.com/georgian-impact-blog/comparing-google-cloud-platform-aws-and-azure-d4a52a3adbd2)*

您一定已经注意到，所有讨论的框架都主要以某种方式集成了 `Pytorch` 和 `TensorFlow`。这个特质很容易帮你隔离选择的框架。一旦你的框架确定下来，你就可以看看它的优势，决定哪种分布式培训工具最适合你。

我希望你喜欢这篇文章。如果你想尝试我们讨论过的所有框架，那么请点击教程链接。

感谢阅读！

### References

Thanks for reading!
