
![](img/5017d758635d952e1cc9d9281d993eae_77_0.png)

图 3-10. 模型所有特征的平均 Shapley 值条形图。

## 解读 Shapley 值的特征归因

一旦你有了 Shapley 值，它们实际意味着什么？使用 Shapley 值归因模型中特征的影响提供了三方面信息：

- 对预测分数的数值贡献
- 该特征是促使模型从基线预测分数向预测分数移动，还是使其远离
- 该特征的贡献相对于数据集中其他特征的相对大小

“向”或“远离”是什么意思？特征归因值可能为正或负，但这并不一定意味着正归因以积极的方式贡献了模型的预测。可能是该特征实际上正将模型引向不同的预测值，但其影响小于其他特征。对于一个预测分数为 –100、基线预测分数为 0 的模型，负特征归因将“向”最终预测分数贡献，而正归因则使其远离。同样，对于基线预测分数大于预测值的情况，负归因值将向最终预测值贡献。

## 托管 Shapley 值

许多最大的机器学习平台提供生成 Shapley 值以理解特征影响的服务，也有许多开源库。广义上，托管的 Shapley 服务分为两类：提供 SHAP 托管版本的，以及构建了自己的 Shapley 值库的。鉴于我们目前专注于 SHAP 库，你可能会问采用不同实现有什么优势。虽然 SHAP 已广泛流行，但它只是计算 Shapley 值的一种方式，可能不是最准确的。为了演示如何使用托管的可解释 AI 服务，我们将重点介绍使用 Google Cloud 的 Vertex AI Python SDK，因为我们对此最为熟悉。

## Google Cloud Platform (GCP) — 可解释 AI

Google Cloud 的可解释 AI 产品支持基于 Shapley 值计算特征归因。虽然实现是专有的，但 Google 声称它提供比其他实现更快的采样 Shapley 值计算，并且比许多其他表格特征归因技术更稳健。该框架与模型无关，原生支持 TensorFlow、PyTorch、XGBoost 和 scikit-learn，并且能够通过使用 Vertex 自定义容器解释任何模型。

有几种方法可以使用 Google Cloud 的可解释 AI，如表 3-5 所示。

表 3-5. 如何访问 GCP 的可解释 AI

| 访问方式 | 适用于 |
| :--- | :--- |
| CLI (gCloud SDK) | 从命令行轻松测试 |
| REST API | 集成到现有工作流中 |
| Vertex AI Python SDK | 从笔记本生成基于云的解释 |
| Vertex AI Notebooks and Workbench | 在笔记本的虚拟机内本地计算解释 |

如果你已经（或计划）使用 GCP Vertex AI 平台中的其他产品，一个额外的优势是他们的可解释 AI 产品内置于其他几个产品中，例如 AutoML、在线和批量预测以及模型监控。由于所有这些产品都依赖于相同的可解释 AI 技术，这为你的解释提供了可移植性的灵活性。例如，AutoML 模型的全局特征归因值对于理解在模型投入生产时作为在线预测请求一部分计算的任何特征归因值都是有效的。

可解释 AI 框架旨在为你的模型和解释技术提供灵活性。对于大多数 DNN 模型，使用 Vertex AI SDK 是最简单的，它将尝试推断模型的输入和输出，并为你生成一个元数据配置，我们可以增强该配置以指定我们想要的技术（在本例中为采样 Shapley）和要计算的样本路径数。在本例中，我们假设你已经有一个训练好的 TensorFlow 2 模型上传到 Vertex AI（尽管可解释 AI 适用于 TensorFlow 和其他框架）：

```python
from google.cloud import aiplatform
from google.cloud.aiplatform.explain.metadata.tf.v2 import saved_model_metadata_builder

explainable_ai_builder = saved_model_metadata_builder.SavedModelMetadataBuilder(path_to_my_model)
explainable_ai_metadata = explainable_ai_builder.get_metadata()

explanations_parameters = aiplatform.explain.ExplanationParameters({"sampled_shapley_attribution": {"path_count": 20}})

endpoint = model.deploy(machine_type="n1-standard-2",
                        explanation_metadata=explainable_ai_metadata,
                        explanation_parameters=explanations_parameters)
```

当模型部署到预测端点时，我们还会（可选地）传递所需的信息，以告知可解释 AI 如何理解我们模型的输入和输出（元数据），以及关于我们想要何种可解释性类型的参数。

要获得解释，我们然后进行正常的预测调用，如以下代码所示。如果我们愿意，我们还可以为特定预测覆盖一些可解释 AI 配置，以更改路径数、使用不同的基线，或按 Shapley 值返回前 K 个特征：

```python
instances = [{'dense_31_input': test_data.iloc[0].values.tolist()}]
explanation_spec_override = {"parameters":{"sampled_shapley_attribution": {"path_count": 5}}}
endpoint.explain({"instances": instances, "explanation_spec_override": explanation_spec_override})
```

作为预测响应的一部分，Vertex 还会返回一个包含特征归因值（本例中为 Shapley 值）和近似误差的负载，近似误差表示这些值的准确程度。然后，我们可以使用以下代码片段通过包含的可视化小部件可视化这些特征归因：

```python
m = explainable_ai_sdk.load_model_from_vertex(my_project, 'us-central1', model_endpoint_id)
explanations = m.explain(instances)
explanations[0].visualize_attributions()
```

## 微软 Azure 与 AWS SageMaker

当然，还有其他云服务提供商也提供模型可解释性功能，其中最著名的是微软 Azure 和 AWS SageMaker，两者都使用了 SHAP 的某个版本。SageMaker 的 Clarity 工具使用 SHAP 的 KernelSHAP 来生成特征归因（如本指南所示），允许配置采样路径数量、Shapley 值的聚合方式以及基线。基线可以手动提供为列表，也可以从提供的数据集中自动采样和计算。

Azure 提供了一项可解释性服务，支持 TreeExplainer、Deep Explainer、LinearExplainer 和 KernelExplainer。该服务还包含一个 Tabular Explainer，旨在作为 SHAP 的高性能改进版，根据模型类型选择正确的 Explainer。TabularExplainer 还可以通过从训练数据集中提取摘要统计信息来生成合成解释。同样，TabularExplainer 可以从验证数据集中采样解释。解释结果可以在 Azure 的 ML Studio 中进行可视化。

## 解释基于树的模型

以下是关于基于树的模型解释需要了解的内容：

- 决策树本质上是可解释的，因为每个预测都可以描述为模型特征的一系列决策点，最终导向最终预测。
- 对于集成树方法，如随机森林，预测的解释仅仅是偏差项的平均值加上森林中每棵树内每个特征贡献的平均值。

基于树的模型可以是任何类型，从简单的决策树到梯度提升树和随机森林。在考虑这些类型模型的可解释性时，以下是一些需要考虑的通用优缺点。

| 优点 | 缺点 |
| --- | --- |
| • 决策树的可解释性直观，易于向非技术受众传达。<br>• `treeinterpreter` 是一个易于实现的库，可用于确定 scikit-learn 中许多基于树模型的特征贡献。 | • 尽管本质上可解释，但简单的决策树通常性能不如更复杂的树模型，如随机森林或梯度提升树。<br>• 目前，`treeinterpreter` 库不支持多标签分类。 |

决策树是回归和分类问题的流行工具，并提供了可解释性的典范，前提是它们不会太深。决策树由一系列节点组成，每个节点为各种特征提供一个分裂点或决策点，最终导向模型输出。特征和决策边界点由训练数据确定，其方式是尽量减少树最终叶节点中类标签的混合。这种混合通常使用熵来衡量，形式为信息增益、基尼指数，或在回归任务中使用加权均方误差。

基尼指数是一个介于 0 和 1 之间的数字，表示分类分裂的纯度。它通过从 1 中减去每个类别的概率平方和来计算。基尼指数为 0 表示分类的绝对纯度；即每个类别被完美分离。基尼指数为 1 表示类别之间呈随机分布；即类别在子集中均匀分割。理想情况下，你希望根据产生低基尼指数的特征来分割数据集中的样本。因此，在训练决策树时，选择在每个分裂处使用的特征和截止值，以使每个分裂的基尼指数最小化。

该过程从树的根节点开始，每个后续的非叶节点对数据进行分裂，以便当到达叶节点时，你有一个预测结果。通过这种方式，可以沿着树中的精确决策分裂路径进行追踪，并解释特征最终如何对特定预测做出贡献。此外，由于这种结构，决策树很容易进行反事实分析，用户能够提出（并回答！）关于模型如何做出决策的假设性问题。

再次查看加利福尼亚住房数据集，并训练一个最大深度为三个节点的简单决策树，我们可以可视化最终模型，如图 3-11 所示。完整代码可在本书的 GitHub 仓库中找到。注意，一个特征可能用于多个分裂，如使用 `MedInc` 特征的两个节点，或者一个特征可能根本未被使用，如 `Population`、`HouseAge` 或 `AveBedrms` 特征：

```python
dt_reg = DecisionTreeRegressor(max_depth=3)
dt_reg.fit(X_train, y_train)

dot_data = export_graphviz(dt_reg, out_file="ca_housing.dot",
                          feature_names=cal_features,
                          filled=True, rounded=True,
                          special_characters=True,
                          leaves_parallel=False)

graph = pydotplus.graphviz.graph_from_dot_file("CA_housing.dot")
Image(graph.create_png())
```

由于最大深度仅为三个节点，最终模型并不难以可视化。从图 3-11 中，我们看到这个决策树的根节点是 MedInc ≤ 5.132，每个后续节点由类似的特征截止值确定。如果节点的条件满足，决策路径向左移动；否则，决策路径向右移动。图 3-12 追踪了测试集中给定实例的决策路径。对于这个特定实例，沿着决策树的每个步骤，由于 MedInc ≤ 5.132、MedInc ≥ 3.074 和 AveOccup ≥ 2.344，预测的房屋中位数价值为 190,400 美元。

根节点的值是从训练数据中获取的标签的平均值。这是模型的初始偏差。要解释这个或任何给定实例的预测，我们从根节点开始，在决策路径中为每个节点添加或减去特征贡献。再次查看图 3-12 和那里的示例实例，我们看到预测由 1.904 = 2.065（偏差）– 0.32（因为 MedInc ≤ 5.132）+ 0.357（因为 MedInc ≥ 3.074）– 0.198（因为 AveOccup ≥ 2.344）给出。

每个决策分裂由一个特征确定，有时一个特征可能被多次使用（如 MedInc），每个分裂要么增加要么减少当前值，直到返回最终的预测结果。这给出了每个决策分裂的贡献，如图 3-12 中的示例所示。通过将每个特征的贡献相加，我们可以确切地看到每个特征对预测的贡献有多大。

## 从决策树到树集成

当然，一旦我们从简单的决策树转向集成技术，如随机森林和梯度提升树，情况就变得有点复杂了。集成方法是元算法，它们结合多个机器学习模型作为降低偏差和/或方差以提高模型性能的技术。通过构建多个具有不同归纳偏置的模型并聚合它们的输出，我们希望获得一个性能更好的模型。

随机森林使用 bagging 集成技术，其中许多决策树并行训练，然后聚合它们的预测以创建最终模型预测。梯度提升树和自适应提升算法则顺序构建单个决策树。梯度提升背后的思想是迭代地构建一个模型集成，其中每个后续模型专注于学习前一个模型错误的样本，最终对这些预测进行加权平均以产生最终模型。

### 基于树的模型与外推

像随机森林和提升树这样的基于树的模型在机器学习从业者中非常流行，已成为首选模型，特别是对于结构化数据。它们可用于回归、分类或排序问题，并且易于使用 scikit-learn 和 TensorFlow 中的包来实现。然而，与任何技术一样，这一系列模型也有其缺点，你应该意识到。具体来说，当预测值超出训练数据范围时，它们表现不佳。

这是这些模型如何分割给定问题输入空间的产物。无论是决策树的随机森林，还是梯度提升框架下的决策树集成，这些模型都被训练来找到输入的特征集有时会深入多个层次，以便将每个实例归入其对应的标签值。更正式地说，一个具有 $L$ 个叶子节点的决策树将特征空间划分为 $L$ 个区域，并从训练数据中确定一组规则，从而能够基于平均值向叶子节点输出一个值。这些模型本质上是非连续函数，因此它们在向未见过或不常见的标签进行外推时可能会遇到困难。

例如，由于加利福尼亚住房数据集仅包含房屋中位数价值在 $15,000 到 $500,000 之间的样本，我们的模型在预测标签为 $1,000,000 的实例时可能表现不佳。自然，这对于分类任务来说问题较小，因为标签非0即1，但对于回归任务，这是需要牢记的一点。

集成树模型在机器学习从业者和工业界的数据科学家中备受青睐，因为它们易于训练并能产生非常强大的模型。事实上，对于结构化数据，提升树算法通常被认为是首选模型，并且你经常会看到它出现在许多Kaggle竞赛的排行榜上。然而，由于其集成的特性，这些模型往往以可解释性换取性能。事实上，即使是一棵深度为10的单棵树也可能已经有数千个节点，这意味着将其用作解释性模型几乎是不可能的。

决策树可解释性的主要思想是，任何预测结果都可以从根节点开始，经过各个节点决策点，最终到达决定预测的叶子节点。为了解释为什么做出某个预测，你可以从根节点开始追踪决策路径，根据特征值和学习到的决策阈值，在每个节点上加上或减去其贡献。对于随机森林，由于预测是森林中所有树预测的平均值，因此预测的解释仅仅是偏差项的平均值加上每棵树中每个特征贡献的平均值。

`treeinterpreter` 包有一个很好的Python实现，可以用于scikit-learn的 `DecisionTreeRegressor`、`DecisionTreeClassifier`、`RandomForestRegressor`、`RandomForestClassifier`、`ExtraTreeRegressor`、`ExtraTreeClassifier`、`ExtraTreesRegressor` 和 `ExtraTreesClassifier`。

对于测试集中的给定元素，使用tree interpreter调用 *predict* 会返回训练好的模型：

```
from treeinterpreter import treeinterpreter as ti
prediction, bias, contributions = ti.predict(rf_reg,
                                            X_test.iloc[[0]].values)
```

回想一下，偏差是模型中每棵树偏差的平均值。贡献是一个大小等于数据集中特征数量的向量；在本例中，为2.07。我们可以解析这些值得到以下结果：

```
Bias term (training set mean): [2.06854048]
Feature contributions:
MedInc -0.96
Population 0.61
AveBedrms 0.12
AveRooms -0.11
AveOccup -0.06
Longitude -0.05
Latitude 0.02
HouseAge -0.02
```

这是对给定实例的训练好的随机森林的事后、局部解释。

![](img/5017d758635d952e1cc9d9281d993eae_85_0.png)

到目前为止，我们已经讨论了如何使用 `treeinterpreter` 库进行回归和单标签分类任务。但是多标签分类任务呢？与标签由两个或多个潜在类别上的互斥标签组成的普通分类任务不同，多标签分类任务的标签由多个非互斥的类别标签组成。例如，一张图片可能同时包含狗和猫，或者一条有毒评论可能既具有侮辱性又具有威胁性，或者一部电影可能既是动作片又是冒险片，或者一个患者可能同时有患心脏病和中风的风险。在撰写本文时，`treeinterpreter` 库不支持多标签分类。

## SHAP的TreeExplainer

TreeSHAP是一种也可用于为基于树的模型计算Shapley值的算法。TreeExplainer库基于与上一节描述的相同的Shapley值计算原理构建，并针对XGBoost、LightGBM、CatBoost、PySpark以及大多数其他基于树的scikit-learn模型进行了优化。
