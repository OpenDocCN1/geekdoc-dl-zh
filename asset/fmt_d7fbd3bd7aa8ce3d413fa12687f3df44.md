
# 数据清洗与特征工程

## 票号（Ticket）清洗

首先定义`cleanTicket()`函数，用于从票号中提取前缀信息：

```python
def cleanTicket(ticket):
    ticket = ticket.replace('.', '')
    ticket = ticket.replace('/', '')
    ticket = ticket.split()
    ticket = map(lambda t : t.strip(), ticket)
    ticket = list(filter(lambda t : not t.isdigit(), ticket))
    if len(ticket) > 0:
        return ticket[0]
    else: 
        return 'XXX'

tickets = set()
for t in combined['Ticket']:
    tickets.add(cleanTicket(t))

print(len(tickets))
#37
```

接下来定义`process_ticket()`函数，将票号前缀转换为虚拟变量：

```python
def process_ticket():

    global combined

    # a function that extracts each prefix of the ticket, returns 'XXX' if no prefix (i.e the ticket is a digit)
    def cleanTicket(ticket):
        ticket = ticket.replace('.','')
        ticket = ticket.replace('/','')
        ticket = ticket.split()
        ticket = map(lambda t : t.strip(), ticket)
        ticket = filter(lambda t : not t.isdigit(), ticket)
        if len(ticket) > 0:
            return ticket[0]
        else: 
            return 'XXX'

    # Extracting dummy variables from tickets:

    combined['Ticket'] = combined['Ticket'].map(cleanTicket)
    tickets_dummies = pd.get_dummies(combined['Ticket'], prefix='Ticket')
    combined = pd.concat([combined, tickets_dummies], axis=1)
    combined.drop('Ticket', inplace=True, axis=1)

    status('Ticket')
    return combined

combined = process_ticket()
```

## 家庭特征加工

这一部分包括根据家庭的大小创建新的变量（顺便说一下，大小是我们创建的另一个变量）。

这种新变量的创造是在一个现实的假设下完成的：大家庭聚集在一起，因此他们比独自旅行的人更有可能获救。

```python
def process_family():

    global combined
    # introducing a new feature : the size of families (including the passenger)
    combined['FamilySize'] = combined['Parch'] + combined['SibSp'] + 1

    # introducing other features based on the family size
    combined['Singleton'] = combined['FamilySize'].map(lambda s: 1 if s == 1 else 0)
    combined['SmallFamily'] = combined['FamilySize'].map(lambda s: 1 if 2 <= s <= 4 else 0)
    combined['LargeFamily'] = combined['FamilySize'].map(lambda s: 1 if 5 <= s else 0)

    status('family')
    return combined
```

该功能引入了 4 项新功能：

- `FamilySize`：包括乘客本人在内的亲属总数。
- `Singleton`：描述大小为 1 的家族的布尔变量
- `SmallFamily`：描述 `2 <= size <= 4` 的家庭的布尔变量
- `LargeFamily`：描述 `size >= 5` 的家庭的布尔变量

```python
combined = process_family()
print(combined.shape)
# (1309, 67)
```

我们最终总共有 67 个特征。

```python
combined.head()
```

# 三——建模

在这一部分，我们根据我们创建的特征使用我们对乘客的了解，然后建立一个统计模型。你可以把这个模型想象成一个盒子，它处理任何新乘客的信息，并决定他是否幸存。

有各种各样的模型可以使用，从逻辑回归到决策树和更复杂的模型，如随机森林和梯度推进树。

我们将使用随机森林。随机森林在纸牌游戏中证明了巨大的效率。

回到我们的问题，我们现在必须：

1. 断开训练集和测试集中的组合数据集。
2. 使用训练集建立预测模型。
3. 使用训练集评估模型。
4. 使用测试集测试模型，并为提交生成一个输出文件。

请记住，我们将不得不重申 2、3 步骤，直到达到可接受的评估分数。

让我们从导入有用的库开始。

```python
from sklearn.pipeline import make_pipeline
from sklearn.ensemble import RandomForestClassifier
from sklearn.ensemble.gradient_boosting import GradientBoostingClassifier
from sklearn.feature_selection import SelectKBest
from sklearn.model_selection import StratifiedKFold
from sklearn.model_selection import GridSearchCV
from sklearn.model_selection import cross_val_score
from sklearn.feature_selection import SelectFromModel
from sklearn.linear_model import LogisticRegression, LogisticRegressionCV
```

为了评估我们的模型，我们将使用五重交叉验证，因为它是竞争对手在排行榜中使用的指标。

为此，我们将定义一个小的评分函数。

```python
def compute_score(clf, X, y, scoring='accuracy'):
    xval = cross_val_score(clf, X, y, cv = 5, scoring=scoring)
    return np.mean(xval)
```

从组合的数据集中恢复训练集和测试集是一项简单的任务。

```python
def recover_train_test_target():
    global combined

    targets = pd.read_csv('./data/train.csv', usecols=['Survived'])['Survived'].values
    train = combined.iloc[:891]
    test = combined.iloc[891:]

    return train, test, targets

train, test, targets = recover_train_test_target()
```

# 特征选择

到目前为止，我们已经开发了 30 多个功能。这个数字相当大。

当特征工程完成后，我们通常倾向于通过选择“正确的”数量的捕捉本质的特征来降低维度。

事实上，功能选择有很多好处：

- 它减少了数据间的冗余
- 它加快了训练过程
- 它减少了过度拟合

基于树的估计器可用于计算特征重要性，这又可用于丢弃不相关的特征。

```python
clf = RandomForestClassifier(n_estimators=50, max_features='sqrt')
clf = clf.fit(train, targets)
```

让我们来看看每个特性的重要性。

```python
features = pd.DataFrame()
features['feature'] = train.columns
features['importance'] = clf.feature_importances_
features.sort_values(by=['importance'], ascending=True, inplace=True)
features.set_index('feature', inplace=True)

features.plot(kind='barh', figsize=(25, 25))
```

![](img/ee117cefcd4cc1e93a00ace3db24aa56.png)

你可能注意到了，头衔、先生、年龄、费用和性别都很重要。

与 `PassengerId` 还有一个重要的关联。

现在，让我们将我们的训练集和测试集转换成一个更紧凑的数据集。

```python
model = SelectFromModel(clf, prefit=True)
train_reduced = model.transform(train)
print(train_reduced.shape)
# (891L, 14L)

test_reduced = model.transform(test)
print(test_reduced.shape)
# (418L, 14L)

logreg = LogisticRegression()
logreg_cv = LogisticRegressionCV()
rf = RandomForestClassifier()
gboost = GradientBoostingClassifier()

models = [logreg, logreg_cv, rf, gboost]

for model in models:
    print('Cross-validation of : {0}'.format(model.__class__))
    score = compute_score(clf=model, X=train_reduced, y=targets, scoring='accuracy')
    print('CV score = {0}'.format(score))
    print('****')
```

耶！现在我们减少了很多功能。

我们会看看我们是否会使用简化版或完整版的列车组。

# 让我们试试不同的基本型号

```python
logreg = LogisticRegression()
logreg_cv = LogisticRegressionCV()
rf = RandomForestClassifier()
gboost = GradientBoostingClassifier()

models = [logreg, logreg_cv, rf, gboost]

for model in models:
    print('Cross-validation of : {0}'.format(model.__class__))
    score = compute_score(clf=model, X=train_reduced, y=targets, scoring='accuracy')
    print('CV score = {0}'.format(score))
    print('****')
```

输出结果：

```
Cross-validation of : <class 'sklearn.linear_model.logistic.LogisticRegression'>
CV score = 0.817071431282
****
Cross-validation of : <class 'sklearn.linear_model.logistic.LogisticRegressionCV'>
CV score = 0.819318764148
****
Cross-validation of : <class 'sklearn.ensemble.forest.RandomForestClassifier'>
CV score = 0.805891969854
****
Cross-validation of : <class 'sklearn.ensemble.gradient_boosting.GradientBoostingClassifier'>
CV score = 0.830560996274
****
```

# 超参数调谐

正如建模部分开始时提到的，我们将使用随机森林模型。它可能不是这个任务的最佳模型，但是我们将展示如何调优。这项工作可以适用于不同的模型。

随机森林相当方便。然而，为了获得预测任务的最佳模型，它们确实带有一些要调整的参数。

要了解更多关于随机森林的信息，您可以参考此[链接](https://www.analyticsvidhya.com/blog/2015/06/tuning-random-forest-model/)：

此外，我们将使用全套列车。

```python
# turn run_gs to True if you want to run the gridsearch again.
run_gs = False

if run_gs:
    parameter_grid = {
                 'max_depth' : [4, 6, 8],
                 'n_estimators': [50, 10],
                 'max_features': ['sqrt', 'auto', 'log2'],
                 'min_samples_split': [2, 3, 10],
                 'min_samples_leaf': [1, 3, 10],
                 'bootstrap': [True, False],
                 }
    forest = RandomForestClassifier()
    cross_validation = StratifiedKFold(n_splits=5)

    grid_search = GridSearchCV(forest,
                               scoring='accuracy',
                               param_grid=parameter_grid,
                               cv=cross_validation,
                               verbose=1
                              )

    grid_search.fit(train, targets)
    model = grid_search
    parameters = grid_search.best_params_

    print('Best score: {}'.format(grid_search.best_score_))
    print('Best parameters: {}'.format(grid_search.best_params_))

else: 
    parameters = {'bootstrap': False, 'min_samples_leaf': 3, 'n_estimators': 50, 
                  'min_samples_split': 10, 'max_features': 'sqrt', 'max_depth': 6}

    model = RandomForestClassifier(**parameters)
    model.fit(train, targets)
```

既然模型是通过扫描超参数的几种组合构建的，我们可以生成一个输出文件提交到 Kaggle 上。

```python
output = model.predict(test).astype(int)
df_output = pd.DataFrame()
aux = pd.read_csv('./data/test.csv')
df_output['PassengerId'] = aux['PassengerId']
df_output['Survived'] = output
df_output[['PassengerId','Survived']].to_csv('./predictions/gridsearch_rf.csv', index=False)
```

# 四、结论

在本文中，我们探索了由 [Kaggle](http://kaggle.com/) 带给我们的一个有趣的数据集。

我们经历了数据科学管道的基本砖块：

- 数据探索和可视化：形成假设的第一步
- 数据清理
- 特征工程
- 特征选择
- 超参数调谐
- 提交
- 混合
