
# 模型响应（作者创建）

## 车型网址

在服务页面上，您将看到模型 URL 端点，使用这些端点通过 API 令牌身份验证来查询您的模型。

关于使用 REST API 提供服务的更多信息（代码片段），请查看服务文档。

[在 Azure 数据块上服务的 MLflow 模型 - Azure 数据块 - 工作区](https://docs.microsoft.com/en-us/azure/databricks/applications/mlflow/model-serving#score-deployed-model-versions)

> MLflow 模型服务允许您将来自模型注册表的机器学习模型作为更新的 REST 端点提供服务。

## 集群设置

- 默认情况下，`databricks` 将为服务集群分配一个基本实例类型。但是，如果您正在处理一个非常大的数据集，您可能需要一个更强大的集群来实时处理大量的预测（响应）。
- 要更改群集设置，请转到群集设置，根据您的使用情况更改实例类型，然后单击保存。

![群集设置（作者创建）](img/13c12ecd09dab5f6205c0931458ef184.png)

- 重要的是，不要将这个集群与我们在设置 AutoML 实验时创建的集群相混淆。
  - **服务集群**：与服务端点关联的集群。
  - **数据块集群**：与执行 AutoML/Spark 关联的集群。

**注**：

- 只要启用了服务，就会维护服务群集，即使不存在活动的模型版本。
- 只要维护服务集群，就会按照您选择服务的实例的配置向您收费。

**记得在从 azure 帐户注销之前停止这两个群集。**

- 要停止服务集群，请单击服务页面上状态旁边的停止按钮。
- 要停止 `databricks` 集群，请将鼠标悬停在左侧栏上，转到“clusters”页面，选择集群并单击“terminate”。

现在你知道了，我们已经成功地配置了 AutoML 实验，并把最好的产品投入到实时服务中。

![阿拉斯代尔·埃尔默斯在 Unsplash 上拍摄的照片](img/5a74f82c2cc95aa6baac80cd19465c92.png)

# 下一步是什么？

> 练习练习

在本教程中，我们只讨论了分类问题，但是您也可以使用 AutoML 尝试回归问题，并完全理解模型自动化和将模型转换到生产环境。

- 除了从 UI 配置 AutoML，您甚至可以使用 AutoML 的 Python API 在代码中包含 AutoML 功能。
- 查看 `databricks` [AutoML 文档](https://docs.databricks.com/applications/machine-learning/automl.html#automl-python-api)，了解如何配置 Python API 和相关代码片段。

# 结论

在本文中，我们首先讨论了 `databricks` AutoML 的概述。之后，我们讨论了如何在 azure 门户中设置和启动 azure `databricks` 服务。然后，我们看到了如何使用红酒质量数据集配置 AutoML 实验。最后，我们学习了如何在模型注册中心转换模型阶段，并使用 REST API 启用模型服务。

如果您在完成本教程的过程中有任何问题，请随时通过 LinkedIn 或 Twitter 联系我。我希望这篇文章能帮助你开始使用 AutoML 并理解它是如何工作的。

在我的下一篇博客中，我们将讨论如何在您的本地计算机上设置 PySpark，并动手使用 PySpark。所以确保你在媒体上跟随着我，以便在它下跌时得到通知。

直到下次和平 :)

NK。

## 参考资料

1. [https://mlflow.org/](https://mlflow.org/)
2. [https://databricks.com/product/mlflow-model-registry](https://databricks.com/product/mlflow-model-registry)
3. [MLflow 模型注册示例](https://docs.microsoft.com/en-us/azure/databricks/applications/mlflow/model-registry-example)
4. [服务于 Azure 数据块的 MLflow 模型](https://docs.microsoft.com/en-us/azure/databricks/applications/mlflow/model-serving)
