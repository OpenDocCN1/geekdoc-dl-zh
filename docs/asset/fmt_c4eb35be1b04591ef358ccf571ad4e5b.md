
# 加载库

## spaCy

```python
import spacy
```

## MLflow

```python
import mlflow
import mlflow.spacy
```

## 加载模型

```python
nlp = spacy.load("en_textcat_prodigy_V3_base_full")
```

我们可以查看模型的元数据以确认文本分类的详细信息：

```python
# 打印元数据
nlp.meta
```

该模型的描述为：“使用 AG News 数据集训练标签的文本分类模型。”该模型的`textcat_score`为`91.774875419`。

现在让我们使用 MLflow 记录模型。⁵ 要开始 MLflow 运行，我们使用提示`mlflow.start_run`并传递一个`run_name`。现在，我们可以记录运行的参数，例如运行的标签（这些是键值对，如`model_flavor: spacy`）：

```python
# MLflow 跟踪
with mlflow.start_run(run_name='SpaCy-TextCat-Prodigy-V3-Base-Full'):
    mlflow.set_tag('model_flavor', 'spacy')
    mlflow.spacy.log_model(spacy_model=nlp, artifact_path='model')
    mlflow.log_metric('textcat_score', 91.774875419)
    my_run_id = mlflow.active_run().info.run_id
```

要记录我们的模型，我们可以使用 MLflow 记录 spaCy 模型的命令；该命令称为`mlflow.spacy.log_model`。⁶ 我们向此命令传递我们的 spaCy 模型（`nlp`）和工件路径（`model`）。我们还可以记录准确度指标（`textcat_score`为`91.774875419`）。最后，让我们捕获活动 MLflow 运行的`run_id`。

代码运行完成后，点击页面右上角的“实验”选项卡。你应该会看到“实验”选项卡打开，并显示你的运行和详细信息，类似于图 11-25 所示。

接下来，点击最新运行旁边的展开窗口图标（图 11-25 中红圈突出显示的图标）。这将打开一个单独的窗口，其中包含所有运行详细信息，包括你的笔记、参数、指标和标签。你应该会看到之前记录的指标（`textcat_score`：`91.77`，在“指标”下）以及你的标签（`model_flavor`：`spacy`，在“标签”下）。

导航到页面底部，找到“工件”部分。选择`model`。你应该会看到 MLflow 模型的详细信息出现在小部件的右侧部分，类似于图 11-26。

现在，点击此小部件中的蓝色“注册模型”按钮。是的，就这么简单。我们已经完成了加载模型、使用 MLflow 记录它并将其注册到模型仓库。在继续之前，请注意你可以按照小部件中显示的说明（见图 11-26）将模型作为 Spark UDF 或 PyFuncModel 加载。换句话说，如果你愿意，此模型可在你的 Databricks 笔记本中使用。

## MLflow 模型服务

让我们不将模型用作 Spark UDF，而是部署模型并通过 REST API 提供服务。首先，点击 Databricks 左侧面板中的“模型”（见图 11-27）。

在这里，你应该会看到我们刚刚注册的 spaCy 文本分类模型。它应该名为`nlp-demo-textcat-prodigy-V3-base-full`。点击模型名称，然后点击“版本 1”。在这里，你可以看到此版本模型的所有详细信息。这些详细信息对于组织内和跨团队的协作非常有用。我们不会在这里深入探讨太多，但请注意可以记录和跟踪的详细信息类型。例如，我们可以将模型的阶段从“无”更改为“暂存”再到“生产”，以帮助跟踪我们在模型测试和部署周期中的位置。让我们将模型移动到“暂存”。

现在，让我们返回上一个屏幕。点击“服务”选项卡，该选项卡在图 11-28 中以红色突出显示。

在“服务”选项卡中，我们可以通过点击蓝色的“启用服务”按钮来选择启用服务。请注意，这将启动一个单节点集群。⁷

点击该按钮。你将看到一个琥珀色的“待处理”状态，这意味着执行模型服务的集群正在启动。这将需要几分钟时间来启动。

一旦集群启动，我们就可以测试 MLflow 提供的 REST API。有三种调用模型的方式：通过浏览器、cURL 或 Python。

让我们先尝试浏览器方法。在“请求”框中，我们需要以正确格式的列表输入文本，如下所示（这些也是 AG News 数据集的前 10 篇文章描述）：

```json
[
    "Reuters - Short-sellers, Wall Street's dwindling band of ultra-cynics, are seeing green again.",
    "Reuters - Private investment firm Carlyle Group, which has a reputation for making well-timed and occasionally controversial plays in the defense industry, has quietly placed its bets on another part of the market.",
    "Reuters - Soaring crude prices plus worries about the economy and the outlook for earnings are expected to hang over the stock market next week during the depth of the summer doldrums.",
    "Reuters - Authorities have halted oil export flows from the main pipeline in southern Iraq after intelligence showed a rebel militia could strike infrastructure, an oil official said on Saturday.",
    "AFP - Tearaway world oil prices, toppling records and straining wallets, present a new economic menace barely three months before the US presidential elections.",
    "Reuters - Stocks ended slightly higher on Friday but stayed near lows for the year as oil prices surged past $46 a barrel, offsetting a positive outlook from computer maker Dell Inc. (DELL.O)",
    "AP - Assets of the nation's retail money market mutual funds fell by $1.17 billion in the latest week to $849.98 trillion, the Investment Company Institute said Thursday.",
    "USATODAY.com - Retail sales bounced back a bit in July, and new claims for jobless benefits fell last week, the government said Thursday, indicating the economy is improving from a midsummer slump.",
    "Forbes.com - After earning a PH.D. in Sociology, Danny Bazil Riley started to work as the general manager at a commercial real estate firm at an annual base salary of $70,000. Soon after, a financial planner stopped by his desk to drop off brochures about insurance benefits available through his employer. But, at 32, \"buying insurance was the furthest thing from my mind,\" says Riley.",
    "NEW YORK (Reuters) - Short-sellers, Wall Street's dwindling band of ultra-cynics, are seeing green again.",
    "NEW YORK (Reuters) - Soaring crude prices plus worries about the economy and the outlook for earnings are expected to hang over the stock market next week during the depth of the summer doldrums."
]
```

一旦你将此内容复制到“请求”框中并点击蓝色的“发送请求”按钮，你应该会在右侧的“响应”框中看到预测结果（见图 11-29）。

---

⁴ 如果你想了解更多详细信息，请访问 [MLflow 官方文档](https://www.mlflow.org/docs/latest/models.html)。

⁵ 有关此命令的更多信息，请访问 [MLflow spaCy 模型文档](https://www.mlflow.org/docs/latest/models.html#spacy-model-flavor)。

⁶ 有关 Databricks 上 MLflow 模型服务的更多信息，请访问官方指南。

![](img/bef2737432932b89d3973fb5f01f26fa_293_0.png)

图 11-29. 调用模型

以下是响应结果。请注意，对于我们发送的每篇文章描述，模型都按预期返回了四个类别（`World`、`Sci_Tech`、`Business`和`Sports`）的预测结果：

```json
[
  {
    "predictions": {
      "World": 0.0957181304693222,
      "Sci_Tech": 0.6589348912239075,
      "Business": 0.24223914742469788,
      "Sports": 0.0031078553292900324
    }
  },
  {
    "predictions": {
      "World": 0.002171833999454975,
      "Sci_Tech": 0.21052186191082,
      "Business": 0.7844370007514954,
      "Sports": 0.002869191113859415
    }
  },
  {
    "predictions": {
      "World": 0.003616414498537779,
      "Sci_Tech": 0.0010920974891632795,
      "Business": 0.9949613809585571,
      "Sports": 0.00033012236235663295
    }
  },
  {
    "predictions": {
      "World": 0.8058245182037354,
      "Sci_Tech": 0.0005569260101765394,
      "Business": 0.19326980412006378,
      "Sports": 0.00034875082201324403
    }
  },
  {
    "predictions": {
      "World": 0.2849672734737396,
      "Sci_Tech": 0.007292506285011768,
      "Business": 0.7071781158447266,
      "Sports": 0.0005621095770038664
    }
  },
  {
    "predictions": {
      "World": 0.0023397665936499834,
      "Sci_Tech": 0.00239493977278471,
      "Business": 0.9952585101127625,
      "Sports": 0.000006784629476896953
    }
  },
  {
    "predictions": {
      "World": 0.003856266150251031,
      "Sci_Tech": 0.02379118837416172,
      "Business": 0.9723222255706787,
      "Sports": 0.000030239543775678612
    }
  },
  {
    "predictions": {
      "World": 0.00020332192070782185,
      "Sci_Tech": 0.00014183521852828562,
      "Business": 0.9996367692947388,
      "Sports": 0.00001810084722819738
    }
  },
  {
    "predictions": {
      "World": 0.00003446835762588307,
      "Sci_Tech": 0.0063316719606518745,
      "Business": 0.9936137795448303,
      "Sports": 0.000020146884708083235
    }
  },
  {
    "predictions": {
      "World": 0.196404829621315,
      "Sci_Tech": 0.375182181596756,
      "Business": 0.4262356758117676,
      "Sports": 0.002177357906475663
    }
  },
  {
    "predictions": {
      "World": 0.004218680318444967,
      "Sci_Tech": 0.00035350999678485096,
      "Business": 0.99529629945755,
      "Sports": 0.00013148739526513964
    }
  }
]
```

这是个好消息。通过 REST API 提供的模型按预期工作。现在，让我们使用 Google Colab 通过 cURL 发送一个请求。要跟随操作，请参考我们书籍 GitHub 仓库中的相应笔记本。

首先，连接到你的 Google Drive：

```python
# 连接到 Google Drive
from google.colab import drive
drive.mount('/content/drive', force_remount=True)
```

要通过 cURL 发送请求，我们先准备一个文章描述的 JSON 文件。为此，加载 AG News 数据集：

```python
# 加载库
import numpy as np
import pandas as pd

# 定义读取数据的函数
def read_data(file):
    read_path = '/content/drive/My Drive/Applied-NLP-in-the-Enterprise'
    data = pd.read_csv(read_path+file)
    return data

# 读取数据
data = read_data('/data/ag_dataset/prepared/train_prepared.csv')
```

让我们将前 10 条描述转换为 JSON 并保存文件：

```python
# 转换为 JSON
data.loc[:10,"description"].to_json(path_or_buf=
    '/content/drive/My Drive/Applied-NLP-in-the-Enterprise/data/
    ag_dataset/prepared/sample.json', orient="records")
```

现在，我们准备好发送 cURL 请求了。在 Databricks 页面上，选择“Call The Model”下的“Curl”选项卡。你应该会看到一个类似这样的示例 cURL 请求：

```bash
curl \
  -u token:$DATABRICKS_TOKEN \
  -H "Content-Type: application/json; format=pandas-records" \
  -d@data.json $MODEL_PATH
```
