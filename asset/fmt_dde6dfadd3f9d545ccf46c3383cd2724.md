

# 机器学习实验管理：如何组织你的模型开发过程

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/experiment-management>

机器学习或深度学习[实验跟踪](/web/20220928194919/https://neptune.ai/experiment-tracking)是交付成功结果的关键因素。没有它，你不可能成功。

我来分享一个听了太多次的故事。

> *“所以我和我的团队开发了一个机器学习模型，经过几周的大量实验，我们**得到了有希望的结果**……*
>
> *…不幸的是，我们无法确切地说出什么表现最好，因为**我们没有跟踪**功能版本，没有记录参数，并且使用不同的环境来运行我们的模型……*
>
> *…几周后，**我们甚至不确定我们实际尝试了什么**，所以我们需要重新运行几乎所有的东西”*

听起来很熟悉？

在这篇文章中，我将向您展示如何跟踪您的机器学习实验，并组织您的模型开发工作，以便这样的故事永远不会发生在您身上。

**您将了解到：**

## 什么是机器学习实验管理？

机器学习环境中的实验管理是一个**跟踪实验元数据**的过程，例如：

*   代码版本，
*   数据版本，
*   超参数，
*   环境，
*   度量标准，

**以有意义的方式组织它们**，并使它们**可用于在您的组织内访问和协作**。

在接下来的部分中，您将通过示例和实现看到这到底意味着什么。

## 如何跟踪机器学习实验

我所说的**跟踪是指收集所有关于你的机器学习实验的元信息**，这是为了：

*   与团队（以及未来的你）分享你的成果和见解，
*   重现机器学习实验的结果，
*   保持你的结果，这需要很长时间才能产生，安全。

让我们一个接一个地检查我认为应该被记录下来的所有实验片段。

### 数据科学的代码版本控制

好的，在 2022 年，我认为几乎每个从事代码工作的人都知道版本控制。未能跟踪您的代码是一个很大的（但明显且容易修复的）疏忽。

我们应该继续下一部分吗？没那么快。

#### 问题 1：Jupyter 笔记本版本控制

很大一部分**数据科学发展发生在 Jupyter 笔记本**中，它不仅仅是代码。幸运的是，有一些工具可以帮助笔记本版本控制和区分。我知道的一些工具：

一旦你有了你的笔记本版本，我会建议你再多做一点，确保它从上到下运行。为此，您可以使用 `jupytext` 或 `nbconvert`：

```py
jupyter nbconvert --to script train_model.ipynb;
python train_model.py
```

#### 问题 2：脏提交实验

数据科学人员倾向于不遵循软件开发的最佳实践。你总能发现有人（包括我）会问：

“但是如何跟踪提交之间的代码呢？如果有人在没有提交代码的情况下运行一个实验会怎么样？”

一种选择是明确禁止在脏提交（包含修改或未跟踪文件的提交）上运行代码。另一个选择是每当用户进行实验时，给他们一个额外的安全网和快照代码。

### 注意：

Neptune [记录你的 git 信息](https://web.archive.org/web/20220928194919/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display#git-information) 同时跟踪一个 *运行*，并提醒你 *运行* 是否在脏回购中启动。

### 跟踪超参数

大多数像样的机器学习模型和管道都调整了非默认超参数。这些可能是学习率、树的数量或缺失值插补方法。未能跟踪超参数会导致浪费数周时间寻找它们或重新训练模型。

好的一面是，**跟踪超参数非常简单**。让我们从人们倾向于定义它们的方式开始，然后我们将继续进行超参数跟踪：

#### 配置文件

通常是一个 `*.yaml` 文件，包含脚本运行所需的所有信息。例如：

```py
data:
    train_path: '/path/to/my/train.csv'
    valid_path: '/path/to/my/valid.csv'

model:
    objective: 'binary' 
    metric: 'auc'
    learning_rate: 0.1
    num_boost_round: 200
    num_leaves: 60
    feature_fraction: 0.2
```

#### 命令行 + argparse

您只需将参数作为参数传递给脚本：

```py
python train_evaluate.py \
    --train_path '/path/to/my/train.csv' \
    --valid_path '/path/to/my/valid.csv' \
    -- objective 'binary' \
    -- metric 'auc' \
    -- learning_rate 0.1 \
    -- num_boost_round 200 \
    -- num_leaves 60 \
    -- feature_fraction 0.2
```

#### main.py 中的参数字典

您将所有参数放在脚本中的字典中：

```py
TRAIN_PATH = '/path/to/my/train.csv' 
VALID_PATH = '/path/to/my/valid.csv'

PARAMS = {'objective': 'binary',
          'metric': 'auc',
          'learning_rate': 0.1,
          'num_boost_round': 200,
          'num_leaves': 60,
          'feature_fraction': 0.2}
```

#### 水螅

`Hydra` 是脸书开源开发的一个配置管理框架。

其背后的关键理念是：

*   动态地**创建一个**一个**层次化的** **配置** **由** **组成**，
*   需要时通过命令行覆盖它，
*   通过 CLI 传递新参数（配置中没有）——它们将被自动处理

`Hydra` 使您能够准备和覆盖复杂的配置设置（包括配置组和层次结构），同时跟踪任何被覆盖的值。

为了理解它是如何工作的，让我们举一个 `config.yaml` 文件的简单例子：

```py
project: ORGANIZATION/home-credit
name: home-credit-default-risk
parameters:

	n_cv_splits: 5
	validation_size: 0.2
	stratified_cv: True
	shuffle: 1

	rf__n_estimators: 2000
	rf__criterion: gini
	rf__max_depth: 40
	rf__class_weight: balanced
```

只需调用 `hydra` decorator，就可以在应用程序中使用这种配置：

```py
import hydra
from omegaconf import DictConfig
@hydra.main(config_path='config.yaml')
def train(cfg):
	print(cfg.pretty())  
	print(cfg.parameters.rf__n_estimators)  
if __name__ == "__main__":
	train()
```

运行上述脚本将产生以下输出：

```py
name: home-credit-default-risk
parameters:
	n_cv_splits: 5
	rf__class_weight: balanced
	rf__criterion: gini
	rf__max_depth: 40
	rf__n_estimators: 2000
	shuffle: 1
	stratified_cv: true
	validation_size: 0.2
project: ORGANIZATION/home-credit
2000
```

要覆盖现有参数或添加新参数，只需将它们作为 CLI 参数传递即可：

```py
python hydra-main.py parameters.rf__n_estimators=1500 parameters.rf__max_features=0.2
```

***注意：** 添加新参数必须关闭严格模式：*

```py
@hydra.main(config_path='config.yaml', strict=False)
```

`Hydra` 的一个缺点是，要共享配置或跨实验跟踪它，您必须手动保存 `config.yaml` 文件。

`Hydra` 正在积极开发中，请务必查看他们的最新文档。

#### 到处都是神奇的数字

每当你需要传递一个参数时，你只需传递该参数的一个值。

```py
...
train = pd.read_csv('/path/to/my/train.csv')

model = Model(objective='binary',
              metric='auc',
              learning_rate=0.1,
              num_boost_round=200,
              num_leaves=60,
              feature_fraction=0.2)
model.fit(train)

valid = pd.read_csv('/path/to/my/valid.csv')
model.evaluate(valid)
```

我们有时都会这样做，但这不是一个好主意，尤其是当有人需要接管你的工作时。

好吧，所以我确实喜欢 `*.yaml` 配置和从命令行传递参数（选项 1 和 2），但是除了幻数之外的任何东西都可以。重要的是你**记录每个实验的参数**。

如果您决定将所有参数作为脚本参数**传递，请确保将它们记录在某个地方**。这很容易忘记，所以使用一个实验管理工具可以自动做到这一点，可以节省你的时间。

```py
parser = argparse.ArgumentParser()
parser.add_argument('--number_trees')
parser.add_argument('--learning_rate')
args = parser.parse_args()

experiment_manager.create_experiment(params=vars(args))
...
```

没有什么比**在一个完美的数据版本上拥有一个完美的脚本来产生完美的指标更痛苦的了，只是**发现你不记得作为参数传递的超参数**是什么了。**

#### **海王星**

`Neptune` 通过提供各种选项，使得在运行中跟踪超参数变得非常容易：

*   单独记录超参数：

```py
run["parameters/epoch_nr"] = 5
run["parameters/batch_size"] = 32
run["parameters/dense"] = 512
run["parameters/optimizer"] = "sgd"
run["parameters/metrics"] = ["accuracy", "mae"]
run["parameters/activation"] = "relu"  
```

*   将它们作为字典记录在一起：

```py
params = {
	"epoch_nr": 5,
	"batch_size": 32,
	"dense": 512,
	"optimizer": "sgd",
	"metrics": ["accuracy", "binary_accuracy"],
	"activation": "relu",
}

run["parameters"] = params
```

在上述两种情况下，参数都记录在 *运行* UI 的 *所有元数据* 部分下：

```py
run["config_file"].upload("config.yaml")
```

该文件将被记录在 *运行* 界面的 *所有元数据* 部分下：

### 数据版本化

在实际项目中，数据会随着时间而变化。一些典型的情况包括：

*   添加新的图像，
*   标签得到了改进，
*   标签错误/错误的数据被移除，
*   发现了新的数据表，
*   新的特征被设计和处理，
*   验证和测试数据集会发生变化，以反映生产环境。

每当你的**数据改变**，你的分析、报告或者**实验结果的输出将可能改变**，即使代码和环境没有改变。这就是为什么要确保你在比较苹果和苹果，你需要**跟踪你的数据版本**。

拥有几乎所有的版本并得到不同的结果是非常令人沮丧的，**可能意味着浪费大量的时间（和金钱）**。可悲的是，事后你对此无能为力。所以，再一次，保持你的实验数据版本化。

对于绝大多数用例，每当有新数据进来时，您可以**将它保存在一个新位置，并记录这个位置和数据的散列**。即使数据非常大，例如在处理图像时，您也可以创建一个包含图像路径和标签的较小的元数据文件，并跟踪该文件的更改。

一位智者曾经告诉我：

> “存储很便宜，但在一个 8 GPU 的节点上训练一个模型两周就不便宜了。”

如果你仔细想想，记录这些信息并不一定是火箭科学。

```py
exp.set_property('data_path', 'DATASET_PATH')
exp.set_property('data_version', md5_hash('DATASET_PATH'))
```

你可以自己计算散列，使用一个简单的数据版本扩展（`T1`）或者将散列外包给一个成熟的数据版本工具，比如 `T2 DVC T3`。

您可以自己计算和记录散列，或者使用成熟的数据版本化工具，该工具为您提供了更强大的版本化功能。阅读以下市场上一些最佳工具的更多信息。

无论您决定哪个选项最适合您的项目**，请将您的数据**版本化。

### 跟踪模型性能指标

我从来没有发现自己在这种情况下认为我为我的实验记录了太多的指标，你呢？

**在现实世界的项目中，由于新的发现或不断变化的规范，您关心的指标可能会发生变化**，因此记录更多的指标实际上可以在将来为您节省一些时间和麻烦。

不管怎样，我的建议是：

> *“记录指标，全部记录”*

通常，指标就像一个简单的数字

```py
exp.send_metric('train_auc', train_auc)
exp.send_metric('valid_auc', valid_auc)
```

但我喜欢把它想得更宽泛一些。为了了解你的模型是否有所改进，你可能想看看图表、混淆矩阵或预测分布。在我看来，这些仍然是度量标准，因为它们帮助你衡量实验的表现。

```py
exp.send_image('diagnostics', 'confusion_matrix.png')
exp.send_image('diagnostics', 'roc_auc.png')
exp.send_image('diagnostics', 'prediction_dist.png')
```

### 注意：

在训练和验证数据集上跟踪指标**可以帮助您评估模型在生产中表现不佳的风险。差距越小，风险越低。Jean-Fran ois Puget 的 kaggle days 演讲是一个很好的资源。**

[https://web.archive.org/web/20220928194919if_/https://www.youtube.com/embed/VC8Jc9_lNoY?feature=oembed](https://web.archive.org/web/20220928194919if_/https://www.youtube.com/embed/VC8Jc9_lNoY?feature=oembed)

视频

此外，如果您正在处理在不同时间戳收集的数据，您可以评估模型性能衰减并**建议一个合适的模型再训练方案**。只需跟踪验证数据不同时间段的指标，并查看性能如何下降。

### 版本化实验环境

环境版本控制的大部分问题可以用一句臭名昭著的话来概括：

> “我不明白，它在我的机器上工作。”

有助于解决这个问题的一种方法可以称为 ***“环境作为代码”***，其中环境可以通过逐步执行指令（`*bash/yaml/docker*`）来创建。通过采用这种方法，您可以**从版本化环境切换到版本化环境设置代码**，我们知道如何做。

据我所知，在实践中有几个选项可以使用（这绝不是一个完整的方法列表）。

#### Docker 图像

这是首选方案，关于这个主题有很多资源。我特别喜欢的一个是杰夫·黑尔的“学足够多的 Docker 有用”系列。简而言之，您用一些指令定义 docker 文件。

```py
FROM continuumio/miniconda3

RUN pip install jupyterlab==0.35.6 && \
pip install jupyterlab-server==0.2.0 && \
conda install -c conda-forge nodejs

RUN pip install neptune-client && \
pip install neptune-notebooks && \
jupyter labextension install neptune-notebooks

ARG NEPTUNE_API_TOKEN
ENV NEPTUNE_API_TOKEN=$NEPTUNE_API_TOKEN

ADD . /mnt/workdir
WORKDIR /mnt/workdir
```

您可以根据这些说明构建您的环境：

```py
docker build -t jupyterlab \
    --build-arg NEPTUNE_API_TOKEN=$NEPTUNE_API_TOKEN .
```

您可以通过以下方式在环境中运行脚本：

