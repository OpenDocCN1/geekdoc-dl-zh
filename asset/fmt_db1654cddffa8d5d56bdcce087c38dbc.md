
# 使用 SMOTE 平衡数据集

让我们继续使用 **SMOTE**（合成少数过采样技术）来平衡数据集。注：其他技术也可用于处理不平衡数据，详见这篇[丰富文章](https://towardsdatascience.com/handling-imbalanced-datasets-in-machine-learning-7a0e84220f28)。

SMOTE 将通过综合创建少数类的更多观察值来平衡数据集，以等同于优势类。在这种情况下，将创建额外的 5,000 个观察值并将其添加到糖尿病类，这样每个类就有 10,000 个观察值，总共有 20,000 个观察值。

```python
from imblearn.over_sampling import SMOTE
sm = SMOTE(sampling_strategy='minority', random_state=19, k_neighbors=5)
# Let's pass the features and label to the SMOTE object.
over_sampled_features, over_sampled_label = sm.fit_resample(feature_matrix, label)
# Let's print out the shape of the over_sampled object
print('Shape of resampled feature set is:', over_sampled_features.shape)
print('Shape of resampled target data is:', over_sampled_label.shape)
>>
Shape of resampled feature set is: (20000, 8) 
Shape of resampled target data is: (20000,)
# we now have 20,000 observations divided equally between classes Diabetics and Non-Diabetics
```

我们可以想象新的阶级分布。

![img](img/e8b7ac5faa98e1698b7a5efc40d967e0.png)

观测值的等类分布。这意味着我们现在有 20,000 个观察值。

好了，让我们导入所需的库来分割数据集。

```python
# we shall import train_test_split module to split the dataset
from sklearn.model_selection import train_test_split
```

现在，我们可以继续将数据集分为训练集和测试集，其中 70% 用于训练，30% 用于测试。通过设置参数 `test_size=0.3`。参见下面的代码：

```python
X_train, X_test, y_train, y_test = train_test_split(over_sampled_df.iloc[:,:-1], over_sampled_df.Diabetic, test_size=0.3, random_state=1234)
# let's print out the shapes of the training and testing datasets
print('X_train shape is', X_train.shape)
print('X_test shape is', X_test.shape)
print('y_train shape is', y_train.shape)
print('y_test shape is', y_test.shape)
>> This prints out
X_train shape is (14000, 8) 
X_test shape is (6000, 8) 
y_train shape is (14000,) 
y_test shape is (6000,)
```

所以我们有 14000 个训练观察和 6000 个测试观察。

## 定义混淆矩阵指标

如前所述，混淆矩阵产生了评估分类器模型的最理想的度量。它显示了真阴性（TN），这些是正确分类的病例，以及假阳性（FP）和假阴性（FN），这些是错误分类的病例。

![img](img/a218e3548d45ee64a576b2eb796d156b.png)

> 在[二元分类](https://en.wikipedia.org/wiki/Binary_classification)中，精度（也叫正向预测值）是相关实例在检索到的实例中所占的比例…

> 而 recall（也称为 sensitivity）是已经检索到的相关实例占相关实例总数的比例。

> 因此，精确度和召回率都基于对[相关性](https://en.wikipedia.org/wiki/Relevance)的理解和度量。参见[链接](https://en.wikipedia.org/wiki/Precision_and_recall)

## 1. 准确度

准确性仅仅是正确分类的案例的分数。例如，如果我们的模型正确地将 10,000 名糖尿病患者中的 7,000 人和 10,000 名非糖尿病患者中的 8,000 人分类，这意味着：

`TP = 7000，FN = 3,000，TN = 8,000，FP = 2000`。

这意味着我们的模型有一个 75% 的准确度。

`准确度 = (TP + TN) / (TP + TN + FP + FN)`

`精度 = (7000+8000)/(7000+8000+2000+3000) = 0.75`

![img](img/c45c4dae8e4edc58297206ba64e0c740.png)

通过混淆矩阵计算准确度

对于分类模型来说，准确性本身并不是一个可靠的衡量标准。原因很简单：使用我们的不平衡数据集，例如，想象该模型对所有的 10,000 个非糖尿病病例进行正确分类【100%】，并且仅对 5,000 个糖尿病病例中的 2,000 个进行正确分类（40%）。该模型的准确率将是：

`(10000+2000)/15000 = 80%准确`。

然而，这种模型在将糖尿病患者归类时几乎毫无用处，60% 的病例会被错误归类。

## 2. 召回或敏感度或真阳性率

召回仅仅是从数据集中真实阳性案例的总数中正确分类的阳性案例的分数。例如，如果有 10,000 个真实或真实阳性糖尿病病例，并且我们的模型正确地将 7,000 个归类为糖尿病患者，这意味着 3,000 个被错误地归类为非糖尿病患者（FN）。如果我们的模型也正确地将 8,000 个从 10,000 个非糖尿病人中分类，这就意味着 2,000 个非糖尿病人被错误地分类为（FP）。

因此 `TP = 7000，FN = 3,000，TN = 8,000，FP = 2000`。

这意味着我们的型号有 70% 的召回率。

`召回 = TP / (TP + FN)`

`召回 = 7000 / (7000 + 3000) = 0.7`

![img](img/1361c2539e883017c5222e8ef42aab42.png)

通过混淆矩阵计算召回率

## 3. 精度或正预测值

精确度只是模型识别为阳性的案例总数中正确分类的阳性案例的分数。例如，如果有 10,000 个真实或真实阳性的糖尿病病例，并且我们的模型正确地将 7,000 个归类为糖尿病患者【TP】，这意味着 3,000 个被错误地归类为（FN）。如果我们的模型也正确地将 8,000 个从 10,000 个非糖尿病人【TN】中分类出来，这就意味着 2,000 个非糖尿病人被错误地分类为（FP）。

因此 `TP = 7000，FN = 3,000，TN = 8,000，FP = 2000`。

这意味着我们的模型有一个 78% 的精度。

`精度 = TP / (TP + FP)`

`精度 = 7000 / (7000 + 2000) = 0.78`

![img](img/3d14d5757945a0dd28ec0bc38364fb04.png)

通过混淆矩阵计算精度

> 在分类任务中，对于糖尿病类来说，1.0 的完美精度分数意味着被标记为属于糖尿病类的每个项目确实属于糖尿病类。而 1.0 的召回意味着来自糖尿病类的每个项目都被标记为属于糖尿病类。

## 精确度和召回率之间的权衡

让我们暂时用脑癌代替糖尿病……

通常，精确度和召回率之间存在反比关系，有可能以降低另一个为代价来提高一个。

考虑一个脑外科医生，他的任务是从病人的大脑中移除一个癌症肿瘤。外科医生需要切除所有的肿瘤细胞，因为任何残留的癌细胞都会使肿瘤再生。

相反，外科医生不得移除健康的脑细胞，因为这会使患者的大脑功能受损。外科医生可能在他切除的大脑区域更加自由，以确保他已经提取了所有的癌细胞。这个决定增加了召回率，但降低了精确度。

另一方面，外科医生在切除大脑时可能会更加保守，以确保只提取癌细胞。这个决定增加了精确度，但是降低了召回率。

![img](img/7e5fc089f21f5c3cd5ff65cfa4996f7a.png)

精确度和召回率的权衡

> 也就是说，更大的召回增加了清除健康细胞（阴性结果）的几率，增加了清除所有癌细胞（阳性结果）的几率。

> 更高的精度会降低移除健康细胞的几率（阳性结果），但也会降低移除所有癌细胞的几率（阴性结果）。

## 4. F1-分数或调和平均值

通常，精度和召回分数被组合成一个单一的度量，它立即告诉我们，我们的模型执行得有多好。F1-Score（精确度和召回率的加权[调和平均值](https://en.wikipedia.org/wiki/Harmonic_mean)）就是这样一个度量。

> 完美的 F1 分数是 1.0 或 100%。越接近 1.0，模型越好。

从上面的例子中，我们得到了 0.78 的精确度和 0.7 的召回率

![img](img/9093315d254af77c94fccf06a674c3bf.png)

因此：`F1 = 2 * (0.78 * 0.7) / (0.78 + 0.7) = 0.74`

# 回到我们的分类任务…

有了上述指标，我们有望很好地解释，让我们继续我们的任务，将临床患者的 15,000 个观察结果分类为糖尿病（1）或非糖尿病（0）。我们刚刚完成了一个 SMOTE 数据平衡活动，创建了 5,000 个附加观察值，给我们一个总计 20,000 个观察值，平均分成两个类。

然后我们把数据拆分成 14,000 个训练集和 6,000 个测试集。

![img](img/a1acdb666ec50dc6389d9e93e34c0326.png)

让我们构建决策树分类器，并导入用于计算 F1 分数、混淆矩阵和 Log_loss 的模块

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn import metrics
from sklearn.metrics import f1_score
from sklearn.metrics import confusion_matrix
from sklearn.metrics import log_loss
```

## 我们将定义三种方法

1. 绘制混淆矩阵，并给它传递一些参数
2. 用于绘制 ROC 图
3. 用于创建最大深度范围从 1 到 100 的最佳决策树分类器或模型。

```python
1. plot_confusion_matrix(cm, classes,
                          normalize=False,
                          title='Confusion matrix',
                          cmap=plt.cm.Blues):
2. plot_roc_chart(model)
3. best_decision_tree_classifier(X_train, X_test, y_train, y_test)
```

为了避免冗长，我不会在这里完整地复制和粘贴这些方法。但是可以跟着笔记本上[Github](https://github.com/Blackman9t/Machine_Learning/blob/master/Understanding_Confusion_Matrix1.ipynb)。

## 混淆矩阵分析

### 1. 评估不平衡数据集

如果我们没有平衡数据集（10,000 class-0 和 5,000 class-1）并使用它为模型训练上述三种方法的确切参数，请参见下面的结果：

![img](img/ad720131c3f791765b9946513c2587c3.png)

不平衡数据集混淆矩阵

![img](img/086501aad70824be1f286747dbd5dbcf.png)

不平衡数据集指标得分

### 2. 评估平衡数据集

让我们也来看看平衡数据集的混淆矩阵，使用上面定义的与不平衡数据集完全相同的方法。

![img](img/1a569802d5e9b7fb46b5faf65a68eb5b.png)

平衡数据集混淆矩阵

![img](img/3fde3d46e926d3bbdd7a9ad156f9c7aa.png)

平衡数据集指标得分

我们可以清楚地看到，通过简单地平衡我们的数据集，该模型能够在对患者进行分类方面表现得更好。所有指标都比召回率、精确度、F1 分数和 AUC 分数有所提高。请参见下表：

![img](img/998d9006c8c4ac3b97a6f3ac2ddb2643.png)

比较不平衡数据集和平衡数据集的指标

该模型在平衡数据集方面做得很好。在所有关键指标中得分至少为 92%。这在涉及患者实际分类的真实场景中非常重要。

请记住，该模型不仅返回 0 或 1，它实际上还返回一个介于 0 和 1 之间的数字，显示每个患者的概率得分。

```python
# getting the probability of the predicted observations.
probs = model.predict_proba(X_test)
```

这意味着被分类为非糖尿病（0）的患者可能具有接近糖尿病阈值的概率得分。因此，使用好的分类器模型，医疗从业者将更好地被告知建议和管理这样的患者。

## 最后，让我们看看 ROC 曲线和 AUC-Score

![img](img/777b54099b368b3203c99f93d3199e59.png)

ROC 曲线和 AUC 测度 | [img_credit](https://www.google.com/url?sa=i&source=images&cd=&ved=2ahUKEwiw46_7qI_kAhVOJhoKHRV6CmgQjRx6BAgBEAQ&url=https%3A%2F%2Ftowardsdatascience.com%2Funderstanding-auc-roc-curve-68b2303cc9c5&psig=AOvVaw3NnO2RRX-xsk2sBTtYetJp&ust=1566317248928586)
