

# 深度学习的顶级开源工具和库——ICLR 2020 经验

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/iclr-2020-deep-learning-open-source>

前沿的深度学习是在哪里产生和讨论的？

排名靠前的地方之一是 ICLR，这是一个领先的深度学习会议，于 2020 年 4 月 27 日至 30 日举行。作为一个完全虚拟的活动，有 5600 多名参与者和近 700 份论文/海报，它可以被称为一个巨大的成功。您可以在这里、[这里](https://web.archive.org/web/20221206133724/https://medium.com/@iclr_conf/gone-virtual-lessons-from-iclr2020-1743ce6164a3)或[这里](https://web.archive.org/web/20221206133724/https://www.analyticsvidhya.com/blog/2020/05/key-takeaways-iclr-2020/)找到关于会议的全面信息。

虚拟社交会议是 ICLR 2020 的吸引力之一。我们决定在最先进的 DL 研究中运行我们自己命名为**的开源工具和实践。我们选择这个主题是因为合适的工具是深度学习研究不可避免的一部分。该领域的进步导致了大型框架生态系统(TensorFlow、[、PyTorch](/web/20221206133724/https://neptune.ai/blog/model-training-libraries-pytorch-ecosystem) 、MXNet)以及服务于特定需求的小型定向工具的激增。**

我们社交活动的目的是会见开源工具的创造者和用户，并与深度学习社区分享经验和印象。我们总共召集了 100 多人，包括**工具的维护人员**，我们给了他们很短的时间来展示他们的工作。我们对展示的**工具和库的多样性和创造性感到惊讶和兴奋。**

在本帖**中，创作者再次登台**,**告诉我们更多关于他们的项目**。

在这里，出席 ICLR 社交活动的八位创造者分享了更多关于他们工具的点滴。因此，亲爱的读者，由于他们的工作，你对所有可能的奇迹有了第一手的了解。

每一部分都以非常简洁的方式告诉您几件事情:

1.  工具/库解决什么问题？
2.  如何运行或创建一个极简的例子？
3.  深入了解库/工具的外部资源数量。
4.  创作者简介，以防你想联系到他们。

你可以跳到下面特定部分，或者只是一个一个地浏览，以获得一些灵感:

*(按工具名称的字母顺序)*

---

## 放大图

![](img/d6d13a7f84c07e1394ce8877ae8bf2b2.png)

### 知识图嵌入模型

**描述**

知识图是一种表示复杂系统的通用语言。

无论是社交网络、生物信息学数据集，还是零售购买数据，将知识建模为图表可以让组织捕捉到否则会被忽略的模式。

然而，揭示这些数据之间的联系需要专门为图表设计的机器学习模型。

[AmpliGraph](https://web.archive.org/web/20221206133724/https://github.com/Accenture/AmpliGraph) 是 Apache 2 许可的一套神经机器学习模型，称为知识图嵌入。这种模型用低维向量对图的节点和边进行编码，并组合它们来预测缺失的事实。仅举几个例子，知识图嵌入在知识图完成、知识发现和基于链接的聚类中有应用。

AmpliGraph 降低了知识图嵌入的门槛，使这种模型可以被没有经验的用户使用，从而培养了一个从业者社区，可以利用开源 API 的优势在知识图上进行机器学习。我们将学习如何从真实世界的知识图中生成和可视化嵌入，以及如何在下游的机器学习任务中使用它们。

首先，下面是一个最小的代码片段，用于在基准图数据集上训练模型，并预测缺失的链接:

AmpliGraph 最初由埃森哲都柏林实验室开发，用于各种工业项目。

```py
from ampligraph.datasets import load_fb15k_237
from ampligraph.latent_features import TransE

X = load_fb15k_237()

model = TransE(batches_count=100, epochs=20, k=20, verbose=True)

model.fit(X['train'])

model.calibrate(X['valid'], positive_base_rate=0.5)

X['test'][42]

model.predict_proba(X['test'][42])
```

![](img/84cb11f65e871b9ab1f42d9a31cd9eed.png)

*AmpliGraph's machine learning models generate knowledge graph embeddings, vector representations of concepts in a metric space.*

![](img/52ffc45dda1397563a196b926ce6429b.png)

*It then combines embeddings with model-specific scoring functions to predict unseen and novel links.*

[GitHub](https://web.archive.org/web/20221206133724/https://github.com/Accenture/AmpliGraph) | [文档](https://web.archive.org/web/20221206133724/https://docs.ampligraph.org/)

## 自动装载

---

## 表格数据预处理平台

![](img/4924f632459a053f4a03c20d2a4908fc.png)

### **描述**

[Automunge](https://web.archive.org/web/20221206133724/https://www.automunge.com/) 是一个 Python 库平台，为机器学习准备表格数据。通过应用，简单的特征工程变换被应用于标准化、数字编码和插入填充。转换"适合"训练集的属性，然后在此基础上一致地应用于测试数据。转换可以自动执行，从内部库分配，或由用户自定义。填充选项包括"ML 填充"，其中自动机器学习模型针对每个列进行训练，以预测填充。

### 换句话说，简单地说:

`automunge(.)`为机器学习准备表格数据。

`postmunge(.)`持续高效地准备额外数据。

*   pip 安装现在可以使用自动安装:

*   安装后，在笔记本中运行以初始化:

使用默认参数运行自动列车组处理的位置:

```py
pip install Automunge
```

为了测试数据的后续一致处理，使用从相应的`automunge(.)`调用中填充的`postprocess_dict`字典，运行:

```py
from Automunge import Automunger
am = Automunger.AutoMunge()
```

用户可以通过`assigncat`和`assigninfill`参数在`automunge(.)`调用中指定转换或填充类型。例如，对于具有列标题"列 1"和"列 2"的训练集，可以将具有 ML 填充的最小-最大缩放("mnmx")分配给列 1，将具有模式填充的单热编码("text")分配给列 2。任何未明确指定的列都将遵从自动化。

```py
train, trainID, labels,
validation1, validationID1, validationlabels1,
validation2, validationID2, validationlabels2,
test, testID, testlabels,
labelsencoding_dict, finalcolumns_train, finalcolumns_test,
featureimportance, postprocess_dict
= am.automunge(df_train)
```

[网站](https://web.archive.org/web/20221206133724/http://automunge.com/) [](https://web.archive.org/web/20221206133724/https://github.com/Automunge/AutoMunge)| [GitHub](https://web.archive.org/web/20221206133724/https://github.com/Automunge/AutoMunge) | [简介](https://web.archive.org/web/20221206133724/https://medium.com/automunge/automunge-explained-in-brief-354c9b92aa1c)

```py
test, testID, testlabels,
labelsencoding_dict, postreports_dict
= am.postmunge(postprocess_dict, df_test)
```

## DynaML

---

## Scala 中的机器学习

### **描述**

![](img/0c2440089dea31f8e9c0a7deb784da64.png)

DynaML 是一个基于 Scala 的工具箱，用于机器学习研究和应用。它旨在为用户提供一个端到端的环境，有助于:

1.  开发/原型模型。
2.  处理大型复杂的数据管道。
3.  可视化数据和结果。
4.  以脚本、笔记本的形式重用代码。

DynaML 充分利用了 Scala 语言和生态系统的优势，提供了一个能够提高性能和灵活性的环境。它基于[菊石](https://web.archive.org/web/20221206133724/https://ammonite.io/) scala shell、 [Tensorflow-Scala](https://web.archive.org/web/20221206133724/https://github.com/eaplatanios/tensorflow_scala) 和 [Breeze](https://web.archive.org/web/20221206133724/https://github.com/scalanlp/breeze) 数值计算库等优秀项目构建。

DynaML 的一个关键组件是 REPL/shell，它具有语法高亮和高级自动完成/命令历史。

在终端会话中复制粘贴代码片段，以运行它们。

该环境加载了 2d 和 3d 可视化支持，可以直接从 shell 会话中绘制结果。

[数据管道](https://web.archive.org/web/20221206133724/https://transcendent-ai-labs.github.io/DynaML/pipes/pipes/)模块可以方便地以可组合和模块化的方式创建数据处理管道。使用`DataPipe`构造函数创建函数并包装它们，使用`>`操作符组成功能块。

![](img/1e9913e7f55d4d74e6c5c268a8e50d2d.png)

一个实验性的 Jupyter 笔记本集成特性也是可用的，资源库中的 [*笔记本*](https://web.archive.org/web/20221206133724/https://github.com/transcendent-ai-labs/DynaML/tree/master/notebooks) 目录包含了一些使用 DynaML-Scala Jupyter 内核的例子。

[用户指南](https://web.archive.org/web/20221206133724/https://transcendent-ai-labs.github.io/DynaML/)包含广泛的支持和文档，用于学习和充分利用 DynaML 环境。

![](img/2c595472b89e14c9b826b8f4d2672530.png)

*3D charts are rendered using the [jzy3d](https://web.archive.org/web/20221206133724/http://www.jzy3d.org/) Java API.*

突出 DynaML 优势的一些有趣的应用程序是:

![](img/e94eb060652949ad91cb50c955f7f959.png)

*Processing streams of data is intuitive when using pipe composition, the pipeline is divided logically into steps; with each step doing a single task.*

[GitHub](https://web.archive.org/web/20221206133724/https://github.com/transcendent-ai-labs/DynaML/) | [用户指南](https://web.archive.org/web/20221206133724/https://transcendent-ai-labs.github.io/DynaML/)

![](img/d733acf1e0aa1bb182717bdf9bad0ba0.png)

*The [linear regression notebook](https://web.archive.org/web/20221206133724/https://github.com/transcendent-ai-labs/DynaML/blob/master/notebooks/linear-regression.ipynb) demonstrates the use of the low level Tensorflow API to compute coefficients of a linear regression model.*

## 九头蛇

---

## 配置和参数管理器

### **描述**

Hydra 由脸书人工智能公司开发，是一个简化研究应用程序开发的 Python 框架，提供了通过配置文件和命令行组合和覆盖配置的能力。它还提供参数扫描支持，通过插件远程和并行执行，自动工作目录管理和动态标签完成。

![](img/fe026db8c8b484e99f52fb478e1cdda1.png)

使用 Hydra 还可以使您的代码在不同的机器学习环境中具有更好的可移植性。使您能够在个人工作站、公共集群和私有集群之间移动，而无需更改代码。它通过可插拔架构实现这一点。

### 基本示例:

这个例子使用了数据库配置，但是您可以很容易地用模型、数据集或任何您想要的东西来替换它。

**config.yaml**

**my_app.py** :

您可以从命令行覆盖配置中的任何内容:

**作文示例:**

您可能希望在两种不同的数据库配置之间进行切换:

```py
db:
  driver: mysql
  user: omry
  pass: secret
```

创建此目录结构:

```py
import hydra
from omegaconf import DictConfig

@hydra.main(config_path="config.yaml")
def my_app(cfg : DictConfig) -> None:
  print(cfg.pretty())

if __name__ == "__main__":
  my_app()
```

**config.yaml:**

```py
$ python my_app.py db.user=root db.pass=1234
db:
  driver: mysql
  user: root
  pass: 1234
```

`defaults`是一个特殊的指令，告诉 Hydra 在构造配置对象时使用`db/mysql.yaml`。

您现在可以从中选择要使用的数据库配置，并从命令行覆盖值:

查看[教程](https://web.archive.org/web/20221206133724/https://hydra.cc/docs/next/tutorials/intro)了解更多信息。

此外，一些激动人心的新功能即将推出:

```py
├── db
│ ├── mysql.yaml
│ └── postgresql.yaml
├── config.yaml
└── my_app.py
```

强类型配置(结构化配置)

```py
defaults:
  - db: mysql

website:
  domain: example.com
```

通过 Ax 和 Nevergrad 插件优化超参数

