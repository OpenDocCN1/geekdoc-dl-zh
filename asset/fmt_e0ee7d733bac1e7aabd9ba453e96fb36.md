
```python
RandomForestClassifier(bootstrap=True, class_weight=None, criterion='gini',
            max_depth=4, max_features='auto', max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, n_estimators=500, n_jobs=-1,
            oob_score=False, random_state=42, verbose=0, warm_start=False)
```

```python
##### 计算随机森林分类器的概率
y_prob_rf4 = rnd_clf4.predict_proba(X_test)
```

```python
##### 使用测试集预测输出
y_pred_rf4 = rnd_clf4.predict(X_test)
```

```python
##### 确定随机森林分类器的准确率分数
print(accuracy_score(y_test, y_pred_rf4))
```

`0.9527272727272728`

```python
##### 分数与概率相同
y_score_rf4 = y_prob_rf4[:,1]
```

```python
##### 计算ROC的假阳性率、真阳性率和阈值
fpr_rf4, tpr_rf4, threshold_rf4 = roc_curve(y_test, y_score_rf4)
```

##### 最大深度为5的随机森林分类器对象实例化

```python
rnd_clf5 = RandomForestClassifier(n_estimators=500, max_depth=5, n_jobs=-1, random_state=42)
```

```python
##### 使用训练集拟合数据
rnd_clf5.fit(X_train, y_train)
```

```python
RandomForestClassifier(bootstrap=True, class_weight=None, criterion='gini',
            max_depth=5, max_features='auto', max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, n_estimators=500, n_jobs=-1,
            oob_score=False, random_state=42, verbose=0, warm_start=False)
```

```python
##### 计算随机森林分类器的概率
y_prob_rf5 = rnd_clf5.predict_proba(X_test)
```

```python
##### 使用测试集预测输出
y_pred_rf5 = rnd_clf5.predict(X_test)
```

```python
##### 确定随机森林分类器的准确率分数
print(accuracy_score(y_test, y_pred_rf5))
```

`0.9745454545454545`

```python
##### 分数与概率相同
y_score_rf5 = y_prob_rf5[:, 1]
```

```python
##### 计算ROC的假阳性率、真阳性率和阈值
fpr_rf5, tpr_rf5, threshold_rf5 = roc_curve(y_test, y_score_rf5)
```

##### 最大深度为6的随机森林分类器对象实例化

```python
rnd_clf6 = RandomForestClassifier(n_estimators=500, max_depth=6, n_jobs=-1, random_state=42)
```

```python
##### 使用训练集拟合数据
rnd_clf6.fit(X_train, y_train)
```

```python
RandomForestClassifier(bootstrap=True, class_weight=None, criterion='gini',
            max_depth=6, max_features='auto', max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, n_estimators=500, n_jobs=-1,
            oob_score=False, random_state=42, verbose=0, warm_start=False)
```

```python
##### 计算随机森林分类器的概率
y_prob_rf6 = rnd_clf6.predict_proba(X_test)
```

```python
##### 使用测试集预测输出
y_pred_rf6 = rnd_clf6.predict(X_test)
```

```python
##### 确定随机森林分类器的准确率分数
print(accuracy_score(y_test, y_pred_rf6))
```

`0.9818181818181818`

```python
##### 分数与概率相同
y_score_rf6 = y_prob_rf6[:, 1]
```

```python
##### 计算ROC的假阳性率、真阳性率和阈值
fpr_rf6, tpr_rf6, threshold_rf6 = roc_curve(y_test, y_score_rf6)
```

##### 最大深度为7的随机森林分类器对象实例化

```python
rnd_clf7 = RandomForestClassifier(n_estimators=500, max_depth=7, n_jobs=-1, random_state=42)
```

```python
##### 使用训练集拟合数据
rnd_clf7.fit(X_train, y_train)
```

```python
RandomForestClassifier(bootstrap=True, class_weight=None, criterion='gini',
            max_depth=7, max_features='auto', max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, n_estimators=500, n_jobs=-1,
            oob_score=False, random_state=42, verbose=0, warm_start=False)
```

```python
##### 计算随机森林分类器的概率
y_prob_rf7 = rnd_clf7.predict_proba(X_test)
```

```python
##### 使用测试集预测输出
y_pred_rf7 = rnd_clf7.predict(X_test)
```

```python
##### 确定随机森林分类器的准确率分数
print(accuracy_score(y_test, y_pred_rf7))
```

`0.9890909090909091`

```python
##### 分数与概率相同
y_score_rf7 = y_prob_rf7[:, 1]
```

```python
##### 计算ROC的假阳性率、真阳性率和阈值
fpr_rf7, tpr_rf7, threshold_rf7 = roc_curve(y_test, y_score_rf7)
```

**分析：**

根据改变树深度对性能影响的结果，我发现通过增加深度，准确率会更高。在深度为7时，我们可以看到准确率达到了1，这非常棒。

##### P.6.2 绘图部分

```python
fig, ax = plt.subplots()
ax.plot([0, 1], [0, 1], 'k--')
plt.axis([0, 1, 0, 1])
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
```

`Text(0, 0.5, 'True Positive Rate')`

![](img/44f066e928a7d9cff8007e131e1a172e_1160_0.png)

##### ROC曲线

```python
fig, ax = plt.subplots()
ax.plot([0, 1], [0, 1], 'k--')
plt.axis([0, 1, 0, 1])
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')

##### 绘制Bagging的ROC
ax.plot(fpr_bag, tpr_bag, linewidth=2, label='Bagging')

##### 绘制标准决策树分类器的ROC
ax.plot(fpr_tree, tpr_tree, linewidth=2, label='Decision Tree')

##### 绘制默认设置的随机森林ROC
ax.plot(fpr_rf, tpr_rf, linewidth=2, label='Random Forest')

##### 绘制默认设置的随机森林ROC
ax.plot(fpr_rf2, tpr_rf2, linewidth=2, label='RF2')

##### 绘制默认设置的随机森林ROC
ax.plot(fpr_rf3, tpr_rf3, linewidth=2, label='RF3')

##### 绘制默认设置的随机森林ROC
ax.plot(fpr_rf4, tpr_rf4, linewidth=2, label='RF4')

##### 绘制默认设置的随机森林ROC
ax.plot(fpr_rf5, tpr_rf5, linewidth=2, label='RF5')

##### 绘制默认设置的随机森林ROC
ax.plot(fpr_rf6, tpr_rf6, linewidth=2, label='RF6')

##### 绘制默认设置的随机森林ROC
ax.plot(fpr_rf7, tpr_rf7, linewidth=2, label='RF7')

##### 绘制Ada Boost的ROC
ax.plot(fpr_ada, tpr_ada, linewidth=2, label='Ada Boost')

plt.title('Comparison of Classifier Performance, ROC')
plt.legend(loc="best")
plt.show()
```

![](img/44f066e928a7d9cff8007e131e1a172e_1161_0.png)

### P.7 Python复习-7：使用Scikit-learn的支持向量机分类器

1. 使用葡萄酒数据集，并添加一个支持向量分类器（`SVC`）、一个深度为2的随机森林分类器和一个`Adaboost`分类器，并使用$k = 10$的k折交叉验证对它们进行比较。

```python
##### 导入库
import pandas as pd
from pandas import read_csv
from matplotlib import pyplot
from sklearn.model_selection import KFold
from sklearn.model_selection import cross_val_score
from sklearn.svm import SVC
from sklearn.svm import LinearSVC
from sklearn.ensemble import AdaBoostClassifier
from matplotlib import pyplot
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier

##### 加载葡萄酒数据集
wine = pd.read_csv('C:/Users/miria/OneDrive/Desktop/Wine.txt', delimiter='\t')
```

```python
wine.head()
```

| | Class | Alcohol | Malic acid | Ash | Alcalinity of ash | Magnesium | Total phenols | Flavanoids | Nonflavanoid phenols | Proanthocyanins | Color intensity | Hue | OD280/OD315 of diluted wines | Proline |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 14.23 | 1.71 | 2.43 | 15.6 | 127 | 2.80 | 3.06 | 0.28 | 2.29 | 5.64 | 1.04 | 3.92 | 1065 |
| 1 | 1 | 13.20 | 1.78 | 2.14 | 11.2 | 100 | 2.65 | 2.76 | 0.26 | 1.28 | 4.38 | 1.05 | 3.40 | 1050 |
| 2 | 1 | 13.16 | 2.36 | 2.67 | 18.6 | 101 | 2.80 | 3.24 | 0.30 | 2.81 | 5.68 | 1.03 | 3.17 | 1185 |
| 3 | 1 | 14.37 | 1.95 | 2.50 | 16.8 | 113 | 3.85 | 3.49 | 0.24 | 2.18 | 7.80 | 0.86 | 3.45 | 1480 |
| 4 | 1 | 13.24 | 2.59 | 2.87 | 21.0 | 118 | 2.80 | 2.69 | 0.39 | 1.82 | 4.32 | 1.04 | 2.93 | 735 |

##### 识别响应变量和自变量

```python
array = wine.values
X = array[:, 1:13]
Y = array[:, 0]
```

##### 准备模型

```python
##### 准备模型
models = []
models.append(('Linear SVC', LinearSVC(C=1, loss='hinge', random_state=1)))
models.append(('Kernel SVC', SVC(kernel='rbf', degree=2, C=1.0, random_state=1)))
models.append(('Adaboost', AdaBoostClassifier()))
models.append(('RF2', RandomForestClassifier(max_depth=2, random_state=0)))
```

##### 依次评估每个模型

```python
##### 依次评估每个模型
results = []
names = []
scoring = 'accuracy'
for name, model in models:
    kfold = KFold(n_splits=10, random_state=7)
    cv_results = cross_val_score(model, X, y, cv=kfold, scoring=scoring)
    results.append(cv_results)
    names.append(name)
    msg = "%s: %f (%f)" % (name, cv_results.mean(), cv_results.std())
    print(msg)
```

`Linear SVC: 0.788889 (0.204577)`
`Kernel SVC: 0.433333 (0.274199)`
`Adaboost: 0.686928 (0.295847)`
`RF2: 0.900000 (0.101835)`

##### 2. 绘制所有模型的准确率结果（x轴为模型类型，y轴为准确率）。

```python
##### 绘制所有模型的准确率结果
##### 算法比较箱线图
fig = pyplot.figure()
fig.suptitle('Algorithm Comparison')
ax = fig.add_subplot(111)
```
