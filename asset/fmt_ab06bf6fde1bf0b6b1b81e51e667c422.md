
```py
$ python my_app.py db=postgresql db.timeout=20
db:
  driver: postgresql
  pass: drowssap
  timeout: 20
  user: postgre_user
website:
	domain: example.com
```

通过射线发射器插件启动 AWS

通过 `joblib` 插件进行本地并行执行

*   还有更多。

*   [网站](https://web.archive.org/web/20221206133724/https://hydra.cc/) | [GitHub](https://web.archive.org/web/20221206133724/https://github.com/facebookresearch/hydra) | [教程](https://web.archive.org/web/20221206133724/https://hydra.cc/docs/tutorial/simple_cli) | [博文](https://web.archive.org/web/20221206133724/https://medium.com/pytorch/hydra-a-fresh-look-at-configuration-for-machine-learning-projects-50583186b710) | [推特](https://web.archive.org/web/20221206133724/http://hydra_framework/)

*   **Larq**

*   二值化神经网络

**描述**

Larq 是一个开源 Python 包的生态系统，用于构建、训练和部署二进制神经网络(BNNs)。BNNs 是深度学习模型，其中激活和权重不使用 32、16 或 8 位编码，而是仅使用 1 位。这可以大大加快推理时间和降低能耗，使 BNNs 非常适合移动和边缘设备。

---

## 开源 Larq 生态系统由三个主要组件组成:

![](img/a645f25fe6fc98ce84831cdee9297959.png)

### Larq 是一个强大而易用的库，用于构建和训练极度量化的神经网络。它提供了一致而简单的 API，可扩展并与更大的 TensorFlow Keras 生态系统完全兼容。这允许在您当前的代码库中逐步采用，并在开发模型时实现快速迭代。虽然 Larq 主要关注于 BNNs，但它也可以用于训练具有任意精确权重和激活的网络。

Larq Zoo 提供了 BNNs 的参考实现，可与预训练的权重一起使用。它的目的是鼓励可复制的研究，使研究人员能够在最新的 BNN 文献的基础上进行研究，而不必花费大量的时间复制现有的论文。

### Larq 计算引擎是一个用于部署 BNNs 的推理库。它构建在 TensorFlow Lite 之上，包括一个基于 MLIR 的转换器，用于将 Larq 模型转换为与 TF Lite 运行时兼容的 FlatBuffer 文件。它目前支持基于 ARM64 的移动平台，如 Android 手机和 Raspberry Pi，并通过使用手动优化的二进制卷积内核和针对 BNN 模型的网络级优化，在设备上的推理速度方面实现了一流的性能。

我们不断创造更好、更快的模型，并将 Larq 生态系统扩展到新的硬件平台和深度学习应用。例如，我们目前正在致力于 8 位量化的端到端集成，因此您可以使用 Larq 来训练和部署混合二进制和 8 位网络。

[网站](https://web.archive.org/web/20221206133724/https://larq.dev/)|[GitHub larq/larq](https://web.archive.org/web/20221206133724/https://github.com/larq/larq)|[GitHub larq/zoo](https://web.archive.org/web/20221206133724/https://github.com/larq/zoo)|[GitHub larq/compute-engine](https://web.archive.org/web/20221206133724/https://github.com/larq/compute-engine)|[教程](https://web.archive.org/web/20221206133724/https://docs.larq.dev/larq/tutorials/mnist/) | [博客](https://web.archive.org/web/20221206133724/https://blog.larq.dev/) | [推特](https://web.archive.org/web/20221206133724/https://twitter.com/plumeraihq)

1.  麦克内尔

2.  对数线性时间内的近似核展开

3.  **描述**

第一个开源的 C++库，通过随机特性提供了内核近似值，还提供了一个成熟的 DL 框架。

McKernel 提供了四种不同的可能用途:

---

## 独立照明快速开源 Hadamard。用于:压缩、加密或量子计算。

![](img/6c99f67985707acc289e06c6e356062f.png)

### 极快的内核方法。用在:SVM 在 DL 上有用的地方。例如在机器人和医疗保健的 ML 的一些应用中。其他令人兴奋的新兴用途包括联合学习和通信中的信道估计。

DL 方法和内核扩展的集成。培育具有更好的人为/数学先验的新 DL 架构。

### DL 研究框架。解决 ML 中的多重开放问题。

控制整个计算的等式如下:

在这里，我们开创了一种通过使用随机特征来解释 DL 和内核方法([arxiv.org/pdf/1702.08159](https://web.archive.org/web/20221206133724/https://www.arxiv.org/pdf/1702.08159))的形式主义。理论背景依赖于四个巨人:高斯、维纳、傅立叶和卡尔曼。构建模块由拉希米和雷希特(NIPS 2007)和勒等人(2013)建立。

1.  **记住目标用户**

2.  McKernel 的主要受众是机器人、医疗保健、信号处理和通信领域的 ML 研究人员和从业者，他们正在寻找高效快速的 C++实现。在这种情况下，大多数 DL 库不能满足这种特定的需求，因为它们主要依赖于 Python 中的高级实现。以及更广泛的 ML 和 DL 社区中试图通过利用内核方法提出更好的 NN 架构的人们。

3.  下面是一个非常简单的实践示例，可以让库立即运行起来:

4.  下一步是什么？

端到端的训练，自我监督学习，元学习，与进化策略的集成，NAS 大大减少搜索空间，…

[GitHub](https://web.archive.org/web/20221206133724/http://github.com/curto2/mckernel) | [完整呈现](https://web.archive.org/web/20221206133724/http://www.decurto.tw/c/iclr2020_DeCurto.pdf)

#### **SCCH 培训引擎**

自动化 DL 开发例程

**描述**

#### **什么事？**

一个典型的深度学习流水线开发是相当标准的:数据预处理、任务设计/实现、训练、评估。然而，从一个项目到另一个项目的开发需要开发人员在开发过程的每个阶段都参与进来。这导致了相同动作的重复，代码复制粘贴，最终导致了错误。

SCCH 培训引擎的目标是两个最流行的框架 PyTorch 和 TensorFlow 的 DL 开发例程的统一和自动化。单个条目允许最小化开发时间，并防止开发错误。

---

## **为谁？**

![](img/451c7178d5f5caa2ba12cb1515aed438.png)

### SCCH 培训引擎的灵活架构有两个用户交互级别:

**基本。**在这个级别，用户需要在配置文件中提供他的数据并定义训练参数。此后，包括数据处理、训练和验证在内的所有过程都将自动完成。因此，将提供一个已定义框架中的训练有素的网络。

### **高级。**由于发动机的模块化概念，用户可以根据自己的需要，通过部署自己的模型、损失和精度功能来修改发动机。这种模块化允许在不干扰核心管道的情况下添加额外的特征。

#### 它能做什么？

目前的特点是:

在 TensorFlow 和 PyTorch 上工作

#### 来自不同格式的数据解析的标准化管道

标准化的培训和验证渠道

支持分类、分割和检测任务

支持交叉验证

#### 开发中的功能:

训练参数的超参数搜索

*   给定检查点的负重和训练

*   GAN 架构支持

*   它是如何工作的？

*   要查看 SCCH 培训引擎的工作情况，您需要执行 2 个步骤:

*   只需复制存储库并使用`pip install requirements.txt`安装需求

运行`python main.py`查看在 LeNet-5 上处理和训练的 MNIST 玩具示例

*   关于如何创建配置文件以及如何使用高级特性的所有信息都可以在我们的 GitHub 页面上找到。

*   *主要功能稳定发布:2020 年 5 月底*

*   [GitHub](https://web.archive.org/web/20221206133724/https://github.com/SCCH-KVS/training-engine) | [网站](https://web.archive.org/web/20221206133724/https://www.scch.at/)

#### **记号标记符**

语言:Rust with Python API

1.  **描述**

2.  [huggingface/tokenizers](https://web.archive.org/web/20221206133724/https://github.com/huggingface/tokenizers) 提供最先进的 tokenizers，重点关注性能和多功能性。这使得培训新的标记器和使用它们变得轻而易举。无论你是 NLP 研究者还是 NLP 实践者，tokenizers 都能帮到你。

主要特点:

**极快**:标记化不应该成为 NLP 管道中的瓶颈，也不应该对数据集进行预处理。由于 Rust 中的本机实现，标记千兆字节的文本只需几秒钟。

**偏移/对准**:提供对准跟踪，即使是复杂的标准化处理。这使得像 NER 或问答这样的任务的文本提取变得容易。

---

## **预处理**:在输入你的语言模型之前，处理任何需要的预处理(截断、填充、添加特殊标记等等)。

![](img/088fb1e1cfe0262a61b53c7c9d6f3608.png)

### **简单训练**:在新的语料库上训练任何分词器。例如，为 BERT 培训一门新语言的标记器从未如此简单。

**多语言**:多语言绑定。现在，您可以开始在 Python、Node.js 或 Rust 中使用它。更多即将推出！

### 示例:

很快:

任何标记化器的单文件序列化和单行加载。

*   支持 Unigram。

*   在[拥抱脸](https://web.archive.org/web/20221206133724/https://huggingface.co/)，我们的使命是帮助每个人推进和民主化 NLP。

*   **资源和链接**

*   [GitHub hugging face/变形金刚](https://web.archive.org/web/20221206133724/https://github.com/huggingface/transformers)|[GitHub hugging face/tokenizers](https://web.archive.org/web/20221206133724/https://github.com/huggingface/tokenizers)|[Twitter](https://web.archive.org/web/20221206133724/https://twitter.com/huggingface)

*   摘要

首先:

感谢 Anthony，J. de Curtó i Díaz，Luca，Lukas，Mandar，Natalia，Nicholas 和 Omry 为这篇文章付出的努力！

*   没有你，它永远不会被创造出来。

*   在这篇文章中，工具制造商只是强调了现在可能的前沿。考虑的主题范围从配置管理思想、有效的文本标记到知识图嵌入。我们甚至接触了二值化的神经网络。

我们强烈建议给他们一个尝试，因为他们可以让你的研究更容易和(可能)更快——无论是在学术还是工业环境中。

### 最后，我们愿意听取更多关于深度学习开源生态系统的信息。如果您有一些问题、想法或工具想带到舞台上，请联系 Kamil。你可以在下面找到他的联系方式。

本文由 ICLR 社交活动协办方协调:

---

# **PS:**

我们还针对 ICLR 2020 期间讨论的主要话题([来源](https://web.archive.org/web/20221206133724/https://www.analyticsvidhya.com/blog/2020/05/key-takeaways-iclr-2020/))发布了一系列帖子，即:

> **深度学习**(此处)

> 

> **强化学习**(此处)

**生成型**(此处)

**自然语言处理/理解**(此处)

找点时间看看它们吧！

This post was coordinated by the ICLR social event co-hosts:

---

**PS:**

We also built a series of posts focused on the main topics ([source](https://web.archive.org/web/20221206133724/https://www.analyticsvidhya.com/blog/2020/05/key-takeaways-iclr-2020/)) discussed during ICLR 2020, that is:

*   **Deep learning** ([here](/web/20221206133724/https://neptune.ai/blog/iclr-2020-deep-learning))

*   **Reinforcement learning** ([here](/web/20221206133724/https://neptune.ai/blog/iclr-2020-reinforcement-learning))

*   **Generative models** ([here](/web/20221206133724/https://neptune.ai/blog/iclr-2020-generative-models))

*   **Natural Language Processing/Understanding** ([here](/web/20221206133724/https://neptune.ai/blog/iclr-2020-nlp-nlu))

Find some time to take a look at them!
