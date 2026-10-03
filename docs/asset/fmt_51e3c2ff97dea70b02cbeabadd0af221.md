
### 使用`pyplot.boxplot()`绘制箱线图

```python
pyplot.boxplot(results)
ax.set_xticklabels(names)
pyplot.show()
```

![](img/44f066e928a7d9cff8007e131e1a172e_1164_0.png)

#### 3. 尝试使用多项式核函数

设置`kernel = 'poly'`，并将核函数的阶数从2改为5。

```python
# 尝试使用多项式核函数，设置 kernel = 'poly'，并将核函数的阶数从2改为5。
# 将结果与RBF核函数在相同C=1.0值下的结果进行比较

models = []
models.append(('Linear SVC', LinearSVC(C=1, loss='hinge', random_state=1)))
models.append(('Kernel SVC', SVC(kernel='rbf', degree=2, C=1.0, random_state=1)))
models.append(('Adaboost', AdaBoostClassifier()))
models.append(('RF2', RandomForestClassifier(max_depth=2, random_state=0)))
models.append(('poly kernel', SVC(kernel='poly', degree=5)))

# 评估使用多项式核函数的模型
# 依次评估每个模型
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

输出结果：

```
Linear SVC: 0.788889 (0.204577)
Kernel SVC: 0.433333 (0.274199)
Adaboost: 0.686928 (0.295847)
RF2: 0.900000 (0.101835)
poly kernel: 0.558170 (0.315585)
```

#### 4. 将结果与RBF核函数在相同`C = 1.0`值下的结果进行比较

随机森林分类器在此表现最佳，得分最高，为90%。第二好的分类器是线性SVC，准确率为78.8%。

对于SVC模型，如果我们比较RBF核和多项式核，会发现多项式核的表现略好，给出了0.55的更高准确率得分，而RBF核的准确率为0.44。

#### 5. 绘制多类别ROC曲线，并使用`roc_auc_score`函数计算ROC分数

```python
# 导入库
import matplotlib.pyplot as plt
plt.style.use('seaborn')
from sklearn.preprocessing import label_binarize
from sklearn.metrics import auc
import numpy as np
import matplotlib.pyplot as plt
from itertools import cycle
from sklearn.metrics import roc_curve, auc
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import label_binarize
from sklearn.multiclass import OneVsRestClassifier
from scipy import interp
from sklearn.metrics import roc_auc_score
```

```python
# 绘制多类别ROC曲线，并使用roc_auc_score函数计算ROC分数。
# 将输出二值化
y = label_binarize(y, classes=[1, 2, 3])
n_classes = y.shape[1]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=.2, random_state=0)
classifier = OneVsRestClassifier(DecisionTreeClassifier(random_state=0))
y_score = classifier.fit(X_train, y_train).predict_proba(X_test)

fpr = dict()
tpr = dict()
roc_auc = dict()

for i in range(n_classes):
    fpr[i], tpr[i], _ = roc_curve(y_test[:, i], y_score[:, i])
    roc_auc[i] = auc(fpr[i], tpr[i])

colors = cycle(['blue', 'red', 'green'])
for i, color in zip(range(n_classes), colors):
    plt.plot(fpr[i], tpr[i], color=color,
             label='ROC curve of class {0} (area = {1:0.2f})'
             ''.format(i, roc_auc[i]))

plt.plot([0, 1], [0, 1], 'k--')
plt.xlim([-0.05, 1.0])
plt.ylim([0.0, 1.05])
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('Receiver operating characteristic for multi-class data')
plt.legend(loc="lower right")
plt.show()
```

##### 多类别数据的受试者工作特征曲线

![](img/44f066e928a7d9cff8007e131e1a172e_1167_0.png)

需要注意的是，图中的类别0对应数据集中的类别1葡萄酒。同样，图中的类别1和2对应数据集中的类别2和3葡萄酒。类别1和3葡萄酒的ROC分数最高，为98%，类别2最低，为88%。

##### 计算ROC分数

```python
# 使用roc_auc_score函数计算ROC分数。
y_prob = classifier.predict_proba(X_test)

macro_roc_auc_ovo = roc_auc_score(y_test, y_prob, multi_class="ovo",
                                    average="macro")
weighted_roc_auc_ovo = roc_auc_score(y_test, y_prob, multi_class="ovo",
                                      average="weighted")
macro_roc_auc_ovr = roc_auc_score(y_test, y_prob, multi_class="ovr",
                                    average="macro")
weighted_roc_auc_ovr = roc_auc_score(y_test, y_prob, multi_class="ovr",
                                      average="weighted")

print("One-vs-One ROC AUC scores:\n{:.6f} (macro),\n{:.6f} "
      "(weighted by prevalence)"
      .format(macro_roc_auc_ovo, weighted_roc_auc_ovo))
print("One-vs-Rest ROC AUC scores:\n{:.6f} (macro),\n{:.6f} "
      "(weighted by prevalence)"
      .format(macro_roc_auc_ovr, weighted_roc_auc_ovr))
```

输出结果：

```
One-vs-One ROC AUC scores:
0.947285 (macro),
0.935606 (weighted by prevalence)
One-vs-Rest ROC AUC scores:
0.947285 (macro),
0.935606 (weighted by prevalence)
```

### P.8 Python复习-8：使用scikit-learn进行PCA

#### 1. 使用葡萄酒数据集，并使用SVC执行多标签分类（由于SVC是二元分类器，请使用一对多策略）

```python
# 导入库
import pandas as pd
from pandas import read_csv
from matplotlib import pyplot
from sklearn.model_selection import cross_val_score
from sklearn.multiclass import OneVsRestClassifier
from sklearn.svm import SVC
from sklearn.model_selection import KFold
from sklearn.metrics import accuracy_score, classification_report
from sklearn.model_selection import train_test_split
from sklearn.svm import LinearSVC
import numpy as np
```

##### 加载葡萄酒数据集

```python
# 加载数据
wine = pd.read_csv('C:/Users/miria/OneDrive/Desktop/Wine.txt', delimiter='\t')
```

##### 准备数据

```python
# 数据准备
array = wine.values
X = array[:,1:13]
y = array[:,0]
```

##### 使用SVC执行多标签分类（由于SVC是二元分类器，请使用一对多策略）
##### 使用“RBF”分类器作为你的核函数

```python
from sklearn.multiclass import OneVsRestClassifier
from sklearn.datasets import make_multilabel_classification
from sklearn.svm import SVC
import numpy as np

np.random.seed(42)
X, y = make_multilabel_classification(n_classes=2, n_labels=1, allow_unlabeled=True, random_state=1)
clf = OneVsRestClassifier(SVC(kernel='rbf'))
clf.fit(X, y)
y_pred = clf.predict(X)
```

```python
# 检查未使用PCA的简单分类器的准确率
from sklearn.metrics import accuracy_score
accuracy_score(y, y_pred)
```

输出结果：`0.97`

#### 2. 首先对X值（仅输入特征）应用PCA，然后使用`oneVsRestClassifier()`

```python
# 首先对X值（仅输入特征）应用PCA
from sklearn.decomposition import PCA
trans = PCA(n_components=2)
X_trans = trans.fit_transform(X)
```

```python
# 然后使用oneVsRestClassifier()。
clf = OneVsRestClassifier(SVC())
clf.fit(X, y)
y_pred = clf.predict(X)
```

```python
# 检查使用PCA后的准确率
accuracy_score(y, y_pred)
```
