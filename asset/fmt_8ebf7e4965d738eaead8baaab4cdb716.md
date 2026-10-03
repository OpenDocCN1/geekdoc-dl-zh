
这一行代码`pipeline.fit(X1, y1)`将这两个步骤集成到一个简化的流程中，确保数据被高效地预处理和模型被高效地训练。

训练过程成功完成，流程已拟合到训练数据。此步骤使模型具备了根据训练示例对意图进行分类的能力，为在未见数据上进行评估做好了准备。通过将预处理和训练封装到一个统一的流程中，你确保了工作流的一致性和可重现性。模型训练完成后，你现在可以继续在示例输入和保留的测试集上测试其性能了。

## 样本输入分类

此步骤演示了如何使用训练好的`SGDClassifier`流程对一组小的示例短语进行分类。代码对输入文本进行分词，使用`CountVectorizer`进行向量化，并使用训练好的模型预测每个短语最可能的意图。通过测试几个不同的示例，你可以验证该流程处理一系列意图的能力，包括范围内和超出范围的输入。这个快速测试提供了对模型分类性能的直观感受。代码如下：

```python
mini_test = [
    "I lost my bag at the airport.",
    "Is it safe to travel to Turkey now?",
    "Can you recommend a good movie?"
]

pred = pipeline.predict(mini_test)

for phrase, topic in zip(mini_test, pred):
    print(f"{topic}: {phrase}")
```

流程所做的预测与其对应的输入短语一起打印出来。输出显示了模型如何为不同的查询分配意图标签，例如`lost_luggage`、`travel_alert`和`oos`。这种即时反馈突出了模型区分范围内意图和识别超出范围示例的能力，如下方打印输出所示：

```
lost_luggage: I lost my bag at the airport.
travel_alert: Is it safe to travel to Turkey now?
oos: Can you recommend a good movie?
```

接下来的步骤将涉及在更大的测试数据集上评估模型的性能，以更深入地了解其准确性和可靠性。

## 混淆矩阵

此步骤生成并可视化`SGDClassifier`流程在测试数据集上进行预测的混淆矩阵。混淆矩阵提供了模型如何区分不同意图类别的细粒度视图。通过绘制混淆矩阵，你可以识别对角线上的正确分类和非对角线上的误分类，从而能够对模型或数据集进行有针对性的改进。代码如下：

```python
from sklearn.metrics import confusion_matrix, ConfusionMatrixDisplay
# Predict the test set labels
pred = pipeline.predict(X2)
# Compute the confusion matrix
cm = confusion_matrix(
    y2,
    pred,
    labels=topics
)
# Display the confusion matrix
disp = ConfusionMatrixDisplay(
    confusion_matrix=cm,
    display_labels=topics
)
disp.plot(cmap='Blues')
# Show the plot
import matplotlib.pyplot as plt
plt.show()
```

混淆矩阵在*图5.6*中进行了可视化，展示了`SGDClassifier`流程在测试数据集上的性能。正确的分类出现在对角线上，而误分类则显示在非对角线单元格中。此可视化突出了特定意图类别之间的任何混淆模式，例如`lost_luggage`被误认为`oos`。通过分析*图5.6*，你可以识别模型表现不佳的领域，并优先调整以提高分类性能。

*图5.6*中的混淆矩阵显示，`SGDClassifier`管道在三个选定意图上表现良好，大多数预测落在对角线上，表明分类准确。与上一个食谱中经过微调的DistilBERT模型相比，这种传统机器学习方法在此特定设置中表现出更好的性能。

然而，需要注意的是，本食谱中的测试用例数量较少。由于CLINC150数据集的80%被分配给训练集，只有20%的数据集被保留用于测试。这个较小的测试集可能会影响评估指标，因为较少的样本会降低评估场景的变异性和复杂性。

尽管有这些考虑，结果仍然突显了使用传统机器学习技术构建良好管道的潜力，特别是在应用于精心策划和平衡的数据子集时。这种方法为意图分类任务提供了一个高效且可解释的基线。

## Pickle the pipeline

在本食谱的最后一步中，你使用Python的`joblib`库将训练好的机器学习管道保存到磁盘。此步骤确保管道（包括`CountVectorizer`和`SGDClassifier`）可以轻松地在未来的实验或生产应用中重新加载和重用。通过持久化训练好的模型，你消除了每次重新训练的需要，节省了时间和计算资源。

```python
import joblib
joblib.dump(pipeline, 'models/sdgc_clinc150_pipeline.pkl')
print("Pipeline saved to disk.")
```

管道已保存到磁盘文件`models/sdgc_clinc150_pipeline.pkl`中。这个序列化模型现在可以重新加载，用于预测、评估或集成到更大的工作流中，而无需重复训练过程。在下一个食谱中，你将看到如何加载此管道，并使用MLflow等工具来系统地管理实验和跟踪性能指标。

## 31. MLflow

在本食谱中，你将把训练好的`SGDClassifier`管道与MLflow集成，这是一个强大的机器学习实验管理平台。MLflow允许你以结构化的方式记录数据集、模型、指标和其他实验工件，从而实现更好的可重复性和结果跟踪。它分为三个主要步骤：

1. **获取样本**：使用CLINC150数据集创建训练和测试分割，确保实验的输入数据一致。

2. **加载模型**：从磁盘加载先前保存的`SGDClassifier`管道，使其可用于预测和性能评估。

3. **运行实验**：使用MLflow记录输入数据、注册训练好的模型，并记录测试数据集的准确率和预测时间等指标。

本食谱演示了如何使用MLflow系统地组织和跟踪机器学习实验。通过记录工作流的关键组件，你可以提高实验的可重复性，促进协作，并简化不同模型和数据集之间的比较。以下详细步骤将指导你加载保存的管道、在测试集上运行预测，以及将指标和模型记录到MLflow。

完成本食谱后，你将掌握一个使用MLflow管理实验的结构化流程。你将学习如何高效地记录数据集、模型和指标，从而能够跟踪性能并在不同实验之间比较结果。这种能力对于优化工作流、提高模型性能以及在机器学习项目中保持透明度非常宝贵。

### 获取样本

在此步骤中，你将通过将数据集分割为训练和测试子集来为MLflow实验准备数据集。使用*食谱27*中的`get_samples()`函数来检索CLINC150数据集的精选子集，确保实验的输入数据一致。通过分割数据集，你可以公平地评估模型的性能，因为训练集用于拟合模型，而测试集保留用于验证。这个基础步骤确保了实验的完整性和可重复性。代码如下：

```python
from sklearn.model_selection import train_test_split
samples = get_samples()
X1, X2, y1, y2 = train_test_split(
    samples['text'],
    samples['intent'],
    test_size=0.2,
    random_state=42
)
```

数据集已使用`get_samples()`函数成功分割为训练和测试子集。训练数据已准备好用于评估，测试数据保留用于验证，你现在可以加载训练好的`SGDClassifier`管道并开始MLflow实验。此设置确保后续步骤基于结构良好且一致的数据集。

### 加载模型

在此步骤中，你使用Python的`joblib`库从磁盘加载训练好的机器学习管道。该管道在*食谱30*中准备，在CLINC150数据集的子集上进行训练并保存以供重用。通过加载这个序列化模型，你消除了重新训练的需要，节省了时间和计算资源。此步骤确保预训练管道已准备好用于预测和集成到MLflow实验中。代码如下：

```python
import joblib
PKL = "models/sdgc_clinc150_pipeline.pkl"
sgd = joblib.load(PKL)
print("Pipeline loaded from disk.")
```

管道已成功从磁盘加载，确认在*食谱30*中准备的模型完好无损且可供使用。管道加载到内存后，你可以继续运行预测、记录指标，并使用MLflow跟踪实验。此步骤建立了从模型训练和保存到实验管理的无缝过渡。

### 运行实验

此步骤涉及运行MLflow实验，以记录训练好的`SGDClassifier`管道的关键组件。实验捕获输入数据、模型以及准确率和预测时间等关键指标。`log_input`函数记录用于测试的数据集，而`log_model`注册训练好的管道，从而实现可重复性。计算并记录准确率和推理时间等指标，以提供模型性能的见解。这种结构化的日志记录有助于跟踪实验并在MLflow中与其他实验进行比较。在运行以下代码片段之前，请确保已使用`pip install mlflow`安装了MLflow：

```python
import time
from mlflow import (
    log_metrics,
    log_input,
    start_run,
    set_experiment,
    get_run
)
from mlflow.data import from_pandas
from mlflow.sklearn import log_model
from mlflow.models.signature import infer_signature
set_experiment("Cookbook")
with start_run(run_name="SGDClassifier") as run:
    log_input(from_pandas(samples))
    log_model(
        sk_model=sgd,
        artifact_path="model",
        signature=infer_signature(samples)
    )
    start_time = time.time()
    pred = sgd.predict(X2)
    log_metrics({
        "time": round(time.time() - start_time,3),
        "accuracy": round(sum(pred == y2)/len(pred),2)
    })
r = get_run(run.info.run_id)
print("run_id", r.info.run_id)
print("metrics", r.data.metrics)
```

MLflow实验已成功完成，捕获了数据集、模型和关键指标。以下Python输出显示了此实验的唯一运行ID和记录的指标，包括模型的准确率和推理时间。这些输出提供了实验结果的快照，并展示了MLflow如何促进跨多次运行的跟踪和比较。

`run_id` 77885d000ea1438abf6732f9e5162246

`metrics` {'accuracy': 0.06, 'time': 0.023}

### 探索图形用户界面

MLflow实验完成后，你可以使用MLflow图形用户界面探索结果。要启动界面，请在终端中运行`mlflow ui`。此命令启动一个本地服务器，你可以在其中与MLflow的实验跟踪功能进行交互。打开浏览器并导航到提供的本地URL（通常是[http://127.0.0.1:5000](http://127.0.0.1:5000)），以查看如*图5.7*所示的结果：

*图5.7：MLflow截图*

MLflow图形用户界面提供以下功能：

- **查看实验运行**：查看所有记录的运行，包括其运行ID、时间戳和相关指标。

- **比较指标**：分析记录的指标，如准确率和推理时间，以评估模型性能。

- **检查工件**：访问存储的工件，包括序列化模型和输入数据，以实现可重复性。

- **下载模型**：直接从界面检索保存的模型，以进行进一步测试或部署。

使用图形用户界面检查此实验的记录指标。在实验跟踪页面上查找它，以确认记录的结果（例如，准确率分数为0.06，预测时间为0.023秒）。

MLflow图形用户界面提供了一种直观的方式来管理实验并获取深入了解模型性能。通过可视化和比较多次运行，你可以优化工作流程，并系统性地获得更好的结果。

如需一般性介绍，请访问 MLflow Tracking QuickStart；若想深入探索，可直接进入直观的用户界面，探索你已记录的实验数据。

## 结论

在本章中，我们探讨了意图分类系统的关键组成部分，涵盖了基础概念、实际工作流程和高级技术。通过专注于结构化方法和真实世界数据集（如 CLINC150），我们展示了如何从原始文本数据构建出稳健且有效的分类器。

基于本章所建立的知识和技能，你已为应对真实世界应用中的意图分类挑战做好了充分准备。下一章将扩展这些能力，重点介绍如何利用 Hugging Face 的生态系统进行高级自然语言处理。

在下一章 *Hugging Face 与 GPT* 中，我们将进一步深入探讨 Hugging Face 平台——这是使用 OpenAI 的 GPT 模型和其他基于 Transformer 架构的重要工具。虽然前面的章节已经介绍了 Hugging Face 生态系统的组成部分，但本章将全面探索其功能和特性，帮助你利用它来完成更高级的 NLP 任务。

## 要点回顾

本章不仅展示了机器学习技术的应用，还强调了可复现性、系统性评估和数据准备在构建真实世界解决方案中的重要性。关键见解包括：

- **理解意图分类**：我们确立了意图分类在对话式 AI 中的重要性，并概述了构建可靠模型所需的系统性方法。

- **评估指标**：准确率、精确率、召回率和 F1 分数等指标被强调为评估性能的基本工具。混淆矩阵提供了关于误分类的详细见解，从而能够进行针对性的改进。

- **数据集准备**：本章强调了高质量数据集在训练有效模型中的作用，并讨论了类别不平衡、噪声标签和超出范围查询等挑战。

- **技术**：介绍了多种技术，从使用 SGDClassifier 的基于特征的机器学习，到 DistilBERT 等预训练和微调模型，以及使用 GPT 模型的零样本和少样本学习。

这些实践方案建立在这一理论基础之上，以提供实践经验。例如：

- **方案 27** 演示了如何探索和准备 CLINC150 数据集。

- **方案 28** 介绍了使用 GPT-4 进行零样本、单样本和少样本学习。

- **方案 29** 利用预训练的 DistilBERT 模型进行意图分类。

- **方案 30** 展示了如何使用 SGDClassifier 构建可解释、高效的流程。

- **方案 31** 集成了 MLflow 用于实验跟踪和性能记录。

## 练习

1. 重新审视 CLINC150 数据集，并创建一个包含至少五个意图的新平衡子集。使用基于特征的方法和预训练 Transformer 模型评估一个模型，并比较它们的性能。

2. 通过为三个自定义意图创建提示，尝试基于 GPT 的零样本和少样本学习。分析提示质量如何影响分类准确率。

3. 使用 MLflow 记录微调模型的多次运行，改变学习率或数据集大小等参数。使用 MLflow GUI 比较不同运行的结果。

## 延伸阅读

- **MLflow 文档**：了解更多关于跟踪和管理实验的信息——https://mlflow.org/docs/latest/tracking.html

- **OpenAI API 文档**：阅读关于提示工程中意图分类的建议——https://platform.openai.com/docs/guides/prompt-engineering#tactic-use-intent-classification-to-identify-the-most-relevant-instructions-for-a-user-query

- **Papers with code**：截至撰写本文时，意图分类主题——https://paperswithcode.com/task/intent-classification 拥有 109 篇带代码的论文、4 个基准和 13 个数据集。

## 加入本书的 Discord 空间

加入本书的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

https://discord.bpbonline.com

![](img/056cfd40d338ab2d7367a8ae8e2388fc_215_0.png)

# 第 6 章

## Hugging Face 与 GPT

## 引言

在 *Python GPT Cookbook* 的 *第 6 章* 中，我们将更深入地探讨 Hugging Face。这个平台已成为使用 OpenAI GPT 模型不可或缺的工具。尽管我们在前面的章节中已经瞥见了 Hugging Face 的 Transformers 库，但在这里，我们将深入探索其功能和特性。
