
```py
shap_values = explainer.shap_values(vectorized_train_text.toarray(), check_additivity=False)
```

现在，代码中的索引，以及情节本身，似乎有点令人不知所措。让我们一步一步地分解它。

与“患者”类相关的值出现在`expected_value`和`shap_values`的第一个索引处，因此该图是从“患者”类的角度绘制的。

```py
shap.initjs()
shap.force_plot(explainer.expected_value[1], shap_values = shap_values[1][689], features = vectorized_train_text.toarray()[0:][689], feature_names = vect.get_feature_names())
```

关于剧情：

所有特征值的预测得分为 0.74，以粗体显示。

基值 = 0.206 是训练模型的所有输出值的平均值。

显示为粉红色（红色）的特征值会影响对类别 1（患者）的预测，而显示为蓝色的特征值会将结果拉向类别 0（非患者）。

- 彩色块的大小表示特征重要性的大小。
- 由于我们的预测得分（0.74）> 基础值（0.206），该数据点已被积极分类，即类别 = 患者。
- 如果我们从另一个类的角度来看这个实例，会发生什么？
- 我们很容易理解这里发生了什么：
- 我们将`expected_value`和`shap_values`的索引从 1 切换到 0，因为我们希望视角从“患者”反转到“非患者”。

因此，所有出现在粉红色（红色）中的特征已经切换到蓝色，并且现在对“非患者”类别的预测产生负面影响。

```py
shap.initjs()
shap.force_plot(explainer.expected_value[1], shap_values = shap_values[1][689], features = vectorized_train_text.toarray()[0:][689], feature_names = vect.get_feature_names())
```

尽管预测得分（0.27）

- 现在让我们检查真正的否定实例。
- 剧情出来是这样的。
- 由于预测分数小于基础值，因此被归类为“没有耐心”。

除了局部解释，SHAP 还可以通过全局解释来解释模型的一般行为。

```py
shap.initjs()
shap.force_plot(explainer.expected_value[1], shap_values = shap_values[1][120], features = vectorized_train_text.toarray()[0:][120], feature_names = vect.get_feature_names())
```

从代码中可以明显看出，我们是从“患者”类别的角度绘制的，我们可以看到“充血性心脏”、“充血性心力衰竭”和“麻烦”等特征向红色光谱延伸，因此对“患者”类别起着必不可少的作用。

一开始，SHAP 提供的一系列功能可能会让你有些不知所措，但是一旦你掌握了它，没有什么比这更直观的了。

我们将查看另一个解释库，MLXTEND。

```py
shap.summary_plot(shap_values = shap_values[1], features = vectorized_train_text.toarray(), feature_names = vect.get_feature_names())
```

## 4. MLXTEND

MLxtend 或机器学习扩展是一个用于日常数据科学和机器学习任务的有用工具库。它提供了广泛的功能。

到目前为止，我们只分析了文本特征，其他特征仍然是局外人。这一次，让我们使用 [MLXTEND](https://web.archive.org/web/20221206010752/http://rasbt.github.io/mlxtend/) 来看看其余的特性。

### 如何安装 MLXTEND

它可以用一个简单的 `pip` 命令安装。

或者，您可以从 [https://pypi.python.org/pypi/mlxtend](https://web.archive.org/web/20221206010752/https://pypi.python.org/pypi/mlxtend) 手动下载这个包，解压缩它，导航到这个包，并使用命令：

#### 在我们的模型上使用 MLXTEND

导入所需的依赖项：

```py
pip install mlxtend
```

MLXTEND 提供不同的功能，例如：

```py
python setup.py install
```

#### 1. PCA 相关圆

一种有趣的观察结果的方式是通过主成分分析。

```py
Import mlxtend
```

MLXTEND 允许您使用`plot_pca_correlation_graph`函数绘制 PCA 相关圆。

我们基本上计算我们的特征和主成分之间的相关性。

- 然后这些相关性被绘制成单位圆上的向量，其轴是主分量。
- 特定的主成分可以作为元组传递给`dimensions`函数参数。
- 相关圆轴显示了相应主成分解释的方差百分比。
- 让我们为剩下的特征画出这个相关圆，看看我们会得到什么。
- 第一主成分解释了总方差的 31.7%，而第二主成分解释了 25.8%
- `Text_num_words` & `Source` 更符合第一台电脑，而 `hour` 和 `weekday` 更符合第二台电脑。

#### 2. 偏差-方差分解

```py
from mlxtend.plotting import plot_pca_correlation_graph
from sklearn.preprocessing import StandardScaler
X = StandardScaler().fit_transform(train[['text_num_words', 'weekday','hour','Source']].values)
fig, corr_matrix = plot_pca_correlation_graph(
    X,
    ['text_num_words', 'weekday','hour','Source'],
    dimensions=(1, 2),
    figure_axis_size=6
)
```

- 大家都知道偏差-方差权衡，这个问题困扰着所有的机器学习项目。
- 通常目标是在两者之间找到一个最佳点，通过保持低偏差来避免欠拟合，通过保持低方差来避免过拟合。

很难获得任何预测模型的偏差-方差分数，但 MLXTEND 可以将模型的泛化误差分解为偏差、方差和误差分数。

- 让我们尝试为我们的随机森林分类器计算这个分数。
- 为了进行这种计算，必须将我们的数据集分成训练和测试。
- 这就是结果。

在这个练习中，我们根据文本特征来训练模型。

```py
from mlxtend.evaluate import bias_variance_decomp
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(vectorized_train_text, y,test_size=0.25,
random_state=1,shuffle=True,stratify=y)
```

根据我们得到的分数，我们可以推断我们的模型可能擅长泛化，也就是说，它没有过度拟合。

```py
avg_expected_loss, avg_bias, avg_var = bias_variance_decomp(
        clf2, X_train, y_train, X_test, y_test,
        loss='mse',
        num_rounds=50,
        random_seed=1
)
print(f"Average expected loss: {avg_expected_loss.round(3)}")
print(f"Average bias: {avg_bias.round(3)}")
print(f"Average variance: {avg_var.round(3)}")
```

由于它具有相对较高的偏差，这可能意味着它在某种程度上不适合我们的数据集。

![](img/e7cacfd259b87cfa2713c0a1dc616918.png)

#### 3. 绘制决策边界 & 模型区域

- 使用 MLXTEND，我们还可以查看模型的二维决策边界，并了解模型如何区分不同类别的数据点。
- 然而，这种解释技术有一个缺点。对于这种可视化，一次只能使用两个特征，因此我们将在这里两个一组地使用我们的非文本特征。

让我们看看我们在这里得到了什么样的决策边界。

- 进行所需的进口：
- 实例化模型：

现在，绘制：

这是我们得到的结果：

```py
from mlxtend.plotting import plot_decision_regions
from mlxtend.classifier import EnsembleVoteClassifier
import matplotlib.gridspec as gridspec
import itertools
import matplotlib.pyplot as plt
```

我们可以清楚地看到，这是一个非常糟糕的决策边界。输入要素不是很好的区分因素，因此巩固了我们用其他工具获得的结果。

```py
Clf = RandomForestClassifier(random_state=1)
value=1.5
width=0.75
gs = gridspec.GridSpec(1,2)
fig = plt.figure(figsize=(15,8))
labels = ['Random Forest']
```

包扎

```py
for clf, lab, grd in zip([clf2], labels, itertools.product([0],[0])):
    clf.fit(train[['Source', 'weekday']].values, y)
    ax = plt.subplot(gs[grd[0], grd[1]])
    fig = plot_decision_regions(X=train[['Source', 'weekday']].values,
                                y=y, clf=clf)
    plt.title(lab)
```

随着越来越复杂的架构，模型解释是你现在必须做的事情。我希望现在你已经知道如何去做了。

我们在本文中探索的工具并不是唯一可用的工具，还有许多方法可以理解模型预测。其中一些方法可能包含工具或框架，而另一些可能不包含，我鼓励您探索所有这些方法。

## 未来方向

如果你喜欢你读到的内容，并想更深入地研究这个主题，你可以查看这个 [链接](https://web.archive.org/web/20221206010752/https://wiki.pathmind.com/python-ai) 下的模型解释部分。它包含了许多你可能想要的解释模型的方法的信息。

暂时就这样了。敬请关注更多内容！

## Future directions

If you liked what you read and want to dig deeper into this topic, you can check out the Model Explanation section under this [link](https://web.archive.org/web/20221206010752/https://wiki.pathmind.com/python-ai). It contains information about many of the approaches you might want in your arsenal for interpreting your model.

That’s it for now. Stay tuned for more!
