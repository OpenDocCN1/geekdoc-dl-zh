
`bill.isna().sum()`

```
Variance    0
Skewness    0
Curtosis    0
Entropy     0
Class       0
dtype: int64
```

从上述结果可以看出，数据中没有空值。然后我们可以继续处理。

### P.6.1 Bagging 集成

我们需要定义`X`和`y`变量。响应（`y`）变量将是位于第四列的类别变量。因此，我们在下面的代码中定义`X`和`y`。此外，数据需要划分为 20% 的测试数据和 80% 的训练数据。

```python
bg_clf = BaggingClassifier(
    DecisionTreeClassifier(random_state=42), n_estimators=500,
    max_samples=100, bootstrap=True, n_jobs=1, random_state=42)
```

```python
array = bill.values
X = array[:,0:4]
y = array[:,4]
```

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.20)
```

#### 拟合数据

```python
# 将数据拟合到 bagging 分类器
bg_clf.fit(X_train, y_train)
```

```
BaggingClassifier(base_estimator=DecisionTreeClassifier(class_weight=None, criterion='gini', max_depth=None,
            max_features=None, max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, presort=False, random_state=42,
            splitter='best'),
    bootstrap=True, bootstrap_features=False, max_features=1.0,
    max_samples=100, n_estimators=500, n_jobs=1, oob_score=False,
    random_state=42, verbose=0, warm_start=False)
```

#### 测试集的预测与准确性检查

```python
# 预测测试集的输出
y_pred = bg_clf.predict(X_test)
```

```python
# 确定袋装法的准确率分数
print(accuracy_score(y_test, y_pred))
```

```
0.9527272727272728
```

#### 使用训练集拟合数据

```python
# 确定测试集的概率预测
y_prob_bag = bg_clf.predict_proba(X_test)
```

```python
# 分数与概率相同
y_score_bag = y_prob_bag[:,1]
```

```python
# 计算ROC的假阳性率、真阳性率和阈值
fpr_bag, tpr_bag, threshold_bag = roc_curve(y_test, y_score_bag)
```

### 标准决策树分类器

```python
# 现在使用标准决策树分类器
tree_clf = DecisionTreeClassifier(random_state=42)
```

```python
# 使用训练集拟合数据
tree_clf.fit(X_train, y_train)
```

```
DecisionTreeClassifier(class_weight=None, criterion='gini', max_depth=None,
                max_features=None, max_leaf_nodes=None,
                min_impurity_decrease=0.0, min_impurity_split=None,
                min_samples_leaf=1, min_samples_split=2,
                min_weight_fraction_leaf=0.0, presort=False, random_state=42,
                splitter='best')
```

#### 使用测试集预测输出

```python
# 使用测试集预测输出
y_pred_tree = tree_clf.predict(X_test)
```

```python
# 确定决策树分类器的准确率分数
print(accuracy_score(y_test, y_pred))
```

```
0.9527272727272728
```

### 标准决策树分类器

```python
# 现在使用标准决策树分类器
tree_clf = DecisionTreeClassifier(random_state=42)
```

```python
# 使用训练集拟合数据
tree_clf.fit(X_train, y_train)
```

```
DecisionTreeClassifier(class_weight=None, criterion='gini', max_depth=None,
                max_features=None, max_leaf_nodes=None,
                min_impurity_decrease=0.0, min_impurity_split=None,
                min_samples_leaf=1, min_samples_split=2,
                min_weight_fraction_leaf=0.0, presort=False, random_state=42,
                splitter='best')
```

```python
# 使用测试集预测输出
y_pred_tree = tree_clf.predict(X_test)
```

```python
# 确定决策树分类器的准确率分数
print(accuracy_score(y_test, y_pred))
```

```
0.9527272727272728
```

```python
# 计算决策树分类器的概率
y_prob_tree = tree_clf.predict_proba(X_test)
```

```python
# 分数与概率相同
y_score_tree = y_prob_tree[:,1]
```

```python
# 计算ROC的假阳性率、真阳性率和阈值
fpr_tree, tpr_tree, threshold_tree = roc_curve(y_test, y_score_tree)
```

### 随机森林

要进行随机森林，我们需要从`sklearn.ensemble`导入`RandomForestClassifier`库。

```python
from sklearn.ensemble import RandomForestClassifier
```

```python
rnd_clf = RandomForestClassifier(n_estimators=500, n_jobs=-1, random_state=42)
```

```python
# 使用训练集拟合数据
rnd_clf.fit(X_train, y_train)
```

```
RandomForestClassifier(bootstrap=True, class_weight=None, criterion='gini',
            max_depth=None, max_features='auto', max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, n_estimators=500, n_jobs=-1,
            oob_score=False, random_state=42, verbose=0, warm_start=False)
```

```python
# 计算随机森林分类器的概率
y_prob_rf = rnd_clf.predict_proba(X_test)
```

```python
# 使用测试集预测输出
y_pred_rf = rnd_clf.predict(X_test)
```

```python
# 分数与概率相同
y_score_rf = y_prob_rf[:,1]
```

```python
# 计算ROC的假阳性率、真阳性率和阈值
fpr_rf, tpr_rf, threshold_rf = roc_curve(y_test, y_score_rf)
```

### ADA提升分类器

```python
from sklearn.ensemble import AdaBoostClassifier
```

```python
# 自适应提升分类器对象实例化
ada_clf = AdaBoostClassifier(
    DecisionTreeClassifier(max_depth=1), n_estimators=200,
    algorithm="SAMME.R", learning_rate=0.5, random_state=42)
```

```python
# 使用训练集拟合数据
ada_clf.fit(X_train, y_train)
```

```
AdaBoostClassifier(algorithm='SAMME.R',
          base_estimator=DecisionTreeClassifier(class_weight=None, criterion='gini', max_depth=1,
            max_features=None, max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, presort=False, random_state=None,
            splitter='best'),
          learning_rate=0.5, n_estimators=200, random_state=42)
```

```python
# 使用测试集预测输出
y_pred_ada = ada_clf.predict(X_test)
```

```python
# 确定自适应提升分类器的准确率分数
print(accuracy_score(y_test, y_pred_ada))
```

```
0.9927272727272727
```

```python
# 计算自适应提升分类器的概率
y_prob_ada = ada_clf.predict_proba(X_test)
```

```python
# 分数与概率相同
y_score_ada = y_prob_ada[:,1]
```

```python
# 计算ROC的假阳性率、真阳性率和阈值
fpr_ada, tpr_ada, threshold_ada = roc_curve(y_test, y_score_ada)
```

### 2. 修改随机森林分类器树深度超参数，深度为2–7

```python
# 实例化随机森林分类器对象，max_depth=2
rnd_clf2 = RandomForestClassifier(n_estimators=500, max_depth=2, n_jobs=-1, random_state=42)
```

```python
# 使用训练集拟合数据
rnd_clf2.fit(X_train, y_train)
```

```
RandomForestClassifier(bootstrap=True, class_weight=None, criterion='gini',
            max_depth=2, max_features='auto', max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, n_estimators=500, n_jobs=-1,
            oob_score=False, random_state=42, verbose=0, warm_start=False)
```

```python
# 计算随机森林分类器的概率
y_prob_rf2 = rnd_clf2.predict_proba(X_test)
```

```python
# 使用测试集预测输出
y_pred_rf2 = rnd_clf2.predict(X_test)
```

```python
# 确定随机森林分类器的准确率分数
print(accuracy_score(y_test, y_pred_rf2))
```

```
0.9236363636363636
```

```python
# 分数与概率相同
y_score_rf2 = y_prob_rf2[:,1]
```

```python
# 计算ROC的假阳性率、真阳性率和阈值
fpr_rf2, tpr_rf2, threshold_rf2 = roc_curve(y_test, y_score_rf2)
```

```python
# 实例化随机森林分类器对象，max_depth=3
rnd_clf3 = RandomForestClassifier(n_estimators=500, max_depth=3, n_jobs=-1, random_state=42)
```

```python
# 使用训练集拟合数据
rnd_clf3.fit(X_train, y_train)
```

```
RandomForestClassifier(bootstrap=True, class_weight=None, criterion='gini',
            max_depth=3, max_features='auto', max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, n_estimators=500, n_jobs=-1,
            oob_score=False, random_state=42, verbose=0, warm_start=False)
```

```python
# 计算随机森林分类器的概率
y_prob_rf3 = rnd_clf3.predict_proba(X_test)
```

```python
# 使用测试集预测输出
y_pred_rf3 = rnd_clf3.predict(X_test)
```

```python
# 确定随机森林分类器的准确率分数
print(accuracy_score(y_test, y_pred_rf3))
```

```
0.9345454545454546
```

```python
# 分数与概率相同
y_score_rf3 = y_prob_rf3[:,1]
```

```python
# 计算ROC的假阳性率、真阳性率和阈值
fpr_rf3, tpr_rf3, threshold_rf3 = roc_curve(y_test, y_score_rf3)
```

```python
# 实例化随机森林分类器对象，max_depth=4
rnd_clf4 = RandomForestClassifier(n_estimators=500, max_depth=4, n_jobs=-1, random_state=42)
```

```python
# 使用训练集拟合数据
rnd_clf4.fit(X_train, y_train)
```
