
还有其他Shapley值的开源实现，您可能会觉得有用。`Captum`是Meta的一个开源框架，用于在PyTorch模型中使用可解释AI。`Captum`提供了广泛的可解释性算法，其灵活的方法使得只需更改几行代码即可轻松切换不同的特征归因技术。

`Captum`支持许多特征归因技术，包括采样Shapley、DeepLIFT、DeepLiftSHAP（基于DeepLIFT的SHAP，类似于SHAP的Deep Explainer）、特征消融、特征置换、积分梯度、SmoothGrad、KernelSHAP和GradientSHAP。关于这些实现之间的差异及其局限性，请参阅`Captum`出色的[算法比较矩阵](https://captum.ai/docs/introduction#algorithm-comparison-matrix)。

`Captum`没有任何内置功能来可视化结构化数据的特征归因。相反，归因以张量（或如果提供了多个数据样本，则为多个张量）的形式返回，这些张量映射到模型输入的原始组织结构（例如，张量中的第一个值对应于第一个特征）。

接下来，我们将看到如何使用SHAP库再次为在加利福尼亚住房数据集上训练的模型计算Shapley值。以下代码块创建并训练了一个XGBoost模型，然后创建了一个`Explainer`对象，使用SHAP计算特征归因。向`Explainer`提供单个预测，将返回该样本的计算出的Shapley值：

```
model = xgboost.XGBRegressor(objective='reg:squarederror',
                            n_estimators=500)
model.fit(X_train, y_train)

explainer = shap.Explainer(model)
shap_values = explainer(X_test)
```

这种通过调用`shap.Explainer(model)`创建解释器的方法，无论使用何种模型架构或机器学习框架都适用。有关此示例的完整代码，请参阅本书GitHub仓库中的[SHAP笔记本](https://github.com/interpretml/interpretable-ai-book/blob/main/shap.ipynb)。那里还有一个使用TensorFlow模型的示例。

`shap_values`是一个可枚举对象，对应于提供给解释器进行预测的所有数据样本。在前面的代码片段中，我们将测试集`X_test`中的所有样本传递给了解释器。以下代码块获取`shap_values`中的单个值（即第一个值），并提取该样本的模型预测值、基线值以及数据集中每个特征的Shapley值：

```
first_row_shap = shap_values[0]
shapley_values = first_row_shap.values

print(f'Predicted Value: {first_row_shap.base_values + sum(shapley_values)}\n')
print(f'Baseline: {first_row_shap.base_values}\n')

print('Shapley values for features:')
for i, shapley_value in enumerate(shapley_values):
    print(f'{shap_values.feature_names[i]}: {shapley_value}')

print('\nMost to least influential features:')
most_influential_ordering = np.argsort(-np.abs(shapley_values))
for i in range(len(shapley_values)):
    print(f'{shap_values.feature_names[most_influential_ordering[i]]}: '
          f'{shapley_values[most_influential_ordering[i]]}')
```

对于加利福尼亚住房数据集，此代码块返回：

```
Predicted Value: 1.889114398509264

Baseline: 2.063443660736084

Shapley values for features:
MedInc: 0.370290607213974
HouseAge: 0.03518122434616089
AveRooms: 0.15876026451587677
AveBedrms: 0.036185089498758316
Population: -0.06795859336853027
AveOccup: -0.10934144258499146
Latitude: -1.0922733545303345
Longitude: 0.49482694268226624

Most to least influential features:
Latitude: -1.0922733545303345
Longitude: 0.49482694268226624
MedInc: 0.370290607213974
AveRooms: 0.15876026451587677
AveOccup: -0.10934144258499146
Population: -0.06795859336853027
AveBedrms: 0.036185089498758316
HouseAge: 0.03518122434616089
```

让我们稍微解析一下，看看应该如何解释这个输出。对于这个示例实例，即测试集的第一个样本，其特征值为：

```
MedInc: 3.5625
HouseAge: 43.0
AveRooms: 5.64741641337386
AveBedrms: 1.0486322188449848
Population: 1054.0
AveOccup: 3.2036474164133737
Latitude: 34.11
Longitude: -118.01
```

模型预测值为1.889，即中位数房屋价值为1,889,000美元。我们还看到，我们模型的基线预测值为2.06，即中位数房屋价值2,060,000美元。基线预测只是模型输出的期望值；也就是说，模型在测试集所有值上的预测平均值。Shapley值的一个基本性质是，所有输入特征的SHAP值之和等于基线模型输出与该样本模型预测值之间的差值。这也在下一节使用瀑布图进行了可视化演示。事实上，这正是我们在前面示例中看到的。如果我们计算`np.mean(xgb_reg.predict(X_test))`，我们会看到模型的平均预测值是2.06。而将基线值与该示例中每个特征的Shapley值相加，正好得到模型预测值1.889。输出的其余部分列出了该示例实例中每个特征的单个Shapley值，并简单地按升序排列。

## 可视化局部特征归因

为了可视化这些特征归因，我们可以使用SHAP的众多绘图方法之一。如图3-1所示的瀑布图是最受欢迎的方法之一。请注意，所有输入特征的SHAP值之和等于基线模型输出（此处为2.063）与模型对该样本的预测值（此处为1.889）之间的差值：

```
shap.plots.waterfall(shap_values[0])
```

![](img/5017d758635d952e1cc9d9281d993eae_69_0.png)

*图3-1. 使用SHAP瀑布可视化对加利福尼亚住房数据集中单个预测的特征归因。*

瀑布可视化包含许多信息，为特征归因提供上下文。y轴列出了所有特征，特征值位于特征标签的左侧（例如，此示例中`AveRooms = 6.401`）。每个特征归因在瀑布图中表示为一行，用颜色编码和箭头表示该特征对最终预测值是正贡献还是负贡献。指向右侧的红色条表示正贡献，而指向左侧的蓝色条表示负贡献。可视化中的行按对预测分数的贡献从大到小从上到下排序。

可以想象，如果您的模型有超过八个特征，这种可视化可能会变得相当笨重且难以阅读，并且不太重要的特征可能非常小的归因值。Shapley特征归因是*可加的*，这意味着我们可以将它们相加来表示一组特征的总体贡献。为了使图表更易读，SHAP会将影响力最低的特征聚合到一个单独的条形中（例如，标签为“其他4个特征”）。

> 请记住，正负特征归因仅仅表示该特征如何影响了预测的数值结果，仅此而已。特征归因的影响大小是其归因的绝对值。

可视化图表还通过标签 $f(x)=\dots$ 以及一条贯穿所有行的灰色线，清晰地显示了预测值。同样，基线预测值显示在x轴上，标签为 $E[f(X)] = \dots$（$E$ 用于表示这是预测的期望值，尽管SHAP内部使用的是基线分数）。

有两种方式来解读瀑布图。从顶部开始，可以告诉你哪些特征对模型的预测影响最大。从底部开始向顶部阅读，则可以展示每个特征的贡献是如何从基线值向预测值移动（或远离）的。

> 小心不要从Shapley值的显示方式推断因果关系，并提醒你的利益相关者避免犯同样的错误。这比初看起来要容易得多，我们甚至在撰写本书时也发现自己会做出这些关联。

大多数显示Shapley值的解决方案都会使用条形来表示特征影响的大小，并将这些条形堆叠在一起，使图表更易于理解。然而，在使这些可视化更易于理解的同时，也很容易陷入构建“因为特征A，所以特征B的归因是……”或“特征A首先对预测分数做出贡献，然后特征B在此基础上……”的叙事。然而，Shapley值仅仅表示特征的相对影响，而不是特征之间的因果关系。关于显示和理解XAI的进一步讨论，请参见第7章。

力图，如图3-2所示，类似于瀑布图，但将所有特征归因显示在单个轴上。它只是相同信息的不同视觉表示，但可以与瀑布图结合使用，以说明特征如何将预测值推向（或推离）基线预测。以下代码片段展示了如何生成这样的图表：

```
shap.initjs()
shap.plots.force(shap_values[0])
```

![](img/5017d758635d952e1cc9d9281d993eae_71_0.png)

图3-2。单个预测的SHAP力图，左侧显示正贡献，右侧显示负贡献。

这些图表的x轴是特征值的范围（x轴上方有一个浅灰色的直方图显示值的分布），而左侧y轴是该特征对数据集中每个单独预测的Shapley值。SHAP在这些可视化中还包含第二个度量，它基于SHAP确定的与你可视化的主要特征具有最强交叉交互的特征。这个次要特征的值使用热力图显示，根据次要特征的值为图表中的每个点着色。

![](img/5017d758635d952e1cc9d9281d993eae_71_1.png)

SHAP的可视化中红色和蓝色的使用是随意的，并不一定代表特征对预测的影响。用于单个预测的SHAP可视化使用红色和蓝色表示正或负的Shapley值，但SHAP中的其他可视化会将红色和蓝色用于其他目的，例如区分两个特征值。例如，在图3-4中，红色和蓝色用于表示整个数据集中`AveOccup`特征的值，而在图3-1中，颜色表示特定特征的SHAP值是正还是负。

## 可视化全局特征归因

SHAP还有其他方式来可视化Shapley值。在我们看来，对于解释分析最有用的方法之一是散点图。通过散点图，SHAP也可以用来生成可视化，观察当数据集中某个特征的值变化时，该特征贡献的影响。

要生成散点图，我们向SHAP提供我们想要可视化的数据列。在下面的代码片段中，我们将查看中位数收入的Shapley值：

```
shap.plots.scatter(shap_values[:,"MedInc"])
```

图3-3左侧的图表显示了特征`MedInc`的Shapley值。我们看到随着`MedInc`值的增加，特征影响呈现上升趋势。这表明，中位数收入较高的普查区块更可能对中位数房价的预测产生正向贡献，使其偏离基线，而较小的`MedInc`值则使模型更倾向于基线预测分数。将此与图中右侧的图表进行比较。`HouseAge`的Shapley值没有显示出如此明显的趋势。图表底部是一个浅灰色的直方图，显示数据值的分布。

![](img/5017d758635d952e1cc9d9281d993eae_72_0.png)

图3-3。SHAP散点图显示所有Shapley值与给定特征值的关系。左侧是特征`MedInc`（普查区块中家庭的中位数收入），右侧是`HouseAge`（普查区块中房屋的中位数年龄）的散点图。

观察图3-3中`HouseAge`的散点图，注意对于任何给定的中位数房屋年龄值，点的垂直分散度都相当大。这表明`HouseAge`与其他模型特征之间必然存在强烈的非线性效应。否则，我们会看到更类似于`MedInc`的趋势。

通过将整个`Explanation`对象传递给散点图，我们可以显示哪个特征最驱动这种交互效应。以下代码片段演示了这一点，生成的图形如图3-4所示。SHAP挑选出与`HouseAge`具有最强交互作用的特征，在这个模型中，是`AveOccup`（普查区块中的平均家庭数），并将这两个特征一起绘制。点代表`HouseAge`，点的颜色表示`AveOccup`的Shapley值。如果这两个特征之间存在交互作用，它应该在视觉上显现出来，并可能表明这些特征在我们的数据集中存在共线性，从而影响模型：

```
shap.plots.scatter(shap_values[:,"HouseAge"], color=shap_values)
```

![](img/5017d758635d952e1cc9d9281d993eae_73_0.png)

图3-4。加利福尼亚州住房数据集中*HouseAge*和*AveOccup*所有Shapley值的SHAP散点图。（印刷版读者可以在[https://oreil.ly/xai-fig-3-4](https://oreil.ly/xai-fig-3-4)查看彩色图像。）

图3-5所示的散点图是针对区块人口特征的，在数据集中表示为`Population`。在大多数情况下，该特征的Shapley值在0.2和-0.2之间波动。

![](img/5017d758635d952e1cc9d9281d993eae_73_1.png)

图3-5。加利福尼亚州住房数据集中*Population*特征所有Shapley值的SHAP散点图。

然而，仔细观察会发现模型有两个有趣的方面：

- 人口值小于约250时，可能对模型的预测产生大得多的影响。

- 当人口值接近零时，Shapley值的分布范围很大。

对于第一个观察，我们可以假设模型学到了一个边缘情况，即普查区块内非常低的人口对预测非常有信息量。

![](img/5017d758635d952e1cc9d9281d993eae_74_0.png)

## 解读SHAP散点图

回想一下，Shapley值是可加的，因此我们需要在其他特征的Shapley值的背景下来看待它们，以理解它们对整体预测的相对贡献。例如，在图3-5的散点图中，可能只是整体预测值要大得多，甚至大到`Population`在较低值时的相对影响更小！

我们的第二个观察揭示了一个区域，其中`Population`特征可能没有可靠地对模型做出贡献，或者可能是由于其他特征导致整体预测分数变化很大。一个有用的技术是将预测中所有特征的Shapley值归一化到-1到1的范围（相对于预测分数），这允许人们可靠地理解单个特征的影响，而无需不断参考其他特征。归一化的一个重要注意事项是，由于使用了采样的Shapley值，你的Shapley值可能无法精确地加总到整体预测分数，因此请确保编写的任何处理这些归一化值的代码不要假设严格的范围或求和为零。在撰写本章时，SHAP尚不支持跨预测归一化Shapley值的功能。

SHAP也可以显示全局特征归因。当向`force()`绘图函数提供所有预测时（即 `shap.plots.force(shap_values)`），SHAP将渲染一个交互式图表（如图3-6所示），显示所有预测中的所有属性。这初看起来可能相当令人生畏。

![](img/5017d758635d952e1cc9d9281d993eae_75_0.png)

图 3-6. 测试数据集所有特征和预测的 Shapley 值交互式图。（印刷版读者可在 https://oreil.ly/xai-fig-3-6 查看彩色图像。）

然而，此可视化的真正威力在于探索单个特征的全局特征归因值（如图 3-7 所示），或比较两个特征（如图 3-8 所示）。对于图 3-7，我们选择 `MedInc` 作为顶部的样本选择器，并在 y 轴上指定 `MedInc` 的影响。这显示了中位数收入的各种值如何将模型预测推向（或推离）基线。

![](img/5017d758635d952e1cc9d9281d993eae_75_1.png)

图 3-7. 整个测试数据集 `MedInc` 特征的 Shapley 值，显示了当特征值变化时，该特征如何影响模型的预测。

在图 3-8 中，我们将左侧的输出 `MedInc` 替换为 `Population`，以查看这两个特征的比较。

![](img/5017d758635d952e1cc9d9281d993eae_76_0.png)

图 3-8. 比较 `MedInc` 与 `Population` 特征的 Shapley 值，显示中位数收入对模型的影响不会随着人口的变化而发生有意义的变化。

为了可视化特征的全局归因，使用 SHAP 的蜂群图（如图 3-9 所示）可能更易于接受。这些特征被分成单独的行，每行沿 x 轴绘制该特征所有值的单个 Shapley 值。特征的每个值都渲染为一个点，因此较大的点簇（蜂群）显示了许多特征值具有相似 Shapley 值的位置。SHAP 还使用从特征最低值到最高值的归一化热力图为每个点着色：

```
shap.plots.beeswarm(shap_values)
```

![](img/5017d758635d952e1cc9d9281d993eae_76_1.png)

图 3-9. 数据集中所有特征所有值的 Shapley 值蜂群图。请注意，x 轴是 Shapley 值，而点的热力图颜色与数据集中的值相关。（印刷版读者可在 https://oreil.ly/xai-fig-3-9 查看彩色图像。）

最后，SHAP 还可以使用条形图显示每个特征的平均 Shapley 值，如图 3-10 所示，使用命令 `shap.plots.bar(shap_values)`。这通常被称为全局特征归因，因为它提供了对模型中最具影响力特征的洞察，而不管具体的输入值如何。
