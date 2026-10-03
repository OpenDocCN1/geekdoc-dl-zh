
```py
from sklearn.linear_model import LogisticRegression
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier
from sklearn.tree import DecisionTreeClassifier
from sklearn.naive_bayes import GaussianNB

from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score

from sklearn.model_selection import train_test_split
X = data_df.drop('Churn', axis=1)
y = data_df['Churn']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=50)

def modeling(alg, alg_name, params={}):
    model = alg(**params) 
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)

    def print_scores(alg, y_true, y_pred):
        print(alg_name)
        acc_score = accuracy_score(y_true, y_pred)
        print("accuracy: ",acc_score)
        pre_score = precision_score(y_true, y_pred)
        print("precision: ",pre_score)
        rec_score = recall_score(y_true, y_pred)
        print("recall: ",rec_score)
        f_score = f1_score(y_true, y_pred, average='weighted')
        print("f1_score: ",f_score)

    print_scores(alg, y_test, y_pred)
    return model

log_model = modeling(LogisticRegression, 'Logistic Regression')

```

![](img/b60fb8813a13d8491835945865e71025.png)

**接下来，我们进行特征选择**以使机器学习算法能够更快地训练，降低模型复杂性，增加可解释性，并且如果选择了正确的特征子集，则提高模型准确性。

```py
from sklearn.feature_selection import RFECV
from sklearn.model_selection import StratifiedKFold
log = LogisticRegression()
rfecv = RFECV(estimator=log, cv=StratifiedKFold(10, random_state=50, shuffle=True), scoring="accuracy")
rfecv.fit(X, y)

```

![](img/7ec08799fe1384f9243c5ece55871076.png)

```py
plt.figure(figsize=(8, 6))
plt.plot(range(1, len(rfecv.grid_scores_)+1), rfecv.grid_scores_)
plt.grid()
plt.xticks(range(1, X.shape[1]+1))
plt.xlabel("Number of Selected Features")
plt.ylabel("CV Score")
plt.title("Recursive Feature Elimination (RFE)")
plt.show()

print("The optimal number of features: {}".format(rfecv.n_features_))

```

```py
X_rfe = X.iloc[:, rfecv.support_]

print(""X" dimension: {}".format(X.shape))
print(""X" column list:", X.columns.tolist())
print(""X_rfe" dimension: {}".format(X_rfe.shape))
print(""X_rfe" column list:", X_rfe.columns.tolist())

```

![](img/e6f6614e7daa66aa00cbdcee408911b2.png)

```py
# Splitting data with optimal features
X_train, X_test, y_train, y_test = train_test_split(X_rfe, y, test_size=0.3, random_state=50)

# Running logistic regression model
log_model = modeling(LogisticRegression, 'Logistic Regression Classification')
```

![](img/42f501062309caf82c53de830b974e5c.png)

```py
svc_model = modeling(SVC, 'SVC Classification')

```

![](img/2df16d9dd49a8db58da151f9c72ffa64.png)

```py
rf_model = modeling(RandomForestClassifier, "Random Forest Classification")

```

![](img/e7b89daa24f46b694ef7c1e69570bd09.png)

```py
dt_model = modeling(DecisionTreeClassifier, "Decision Tree Classification")

```

![](img/0f3d870abac22860d7305695fa88a0d9.png)

```py
nb_model = modeling(GaussianNB, "Naive Bayes Classification")

```

![](img/59c3c6d3559978b1e89fe8a88456bb82.png)

**在选定的绩效指标中，**逻辑回归算法在所有选定的指标中得分最高。它可以通过各种技术来改进，但是我们将通过超参数调整(随机搜索)来快速改进它。

```py
model = LogisticRegression()

from sklearn.model_selection import RepeatedStratifiedKFold
cv = RepeatedStratifiedKFold(n_splits=10, n_repeats=3, random_state=1)

from scipy.stats import loguniform
space = dict()
space['solver'] = ['newton-cg', 'lbfgs', 'liblinear']
space['penalty'] = ['none', 'l1', 'l2', 'elasticnet']
space['C'] = loguniform(1e-5, 1000)

from sklearn.model_selection import RandomizedSearchCV
search = RandomizedSearchCV(model, space, n_iter=500, scoring='accuracy', n_jobs=-1, cv=cv, random_state=1)

result = search.fit(X_rfe, y)

params = result.best_params_

log_model = modeling(LogisticRegression, 'Logistic Regression Classification', params=params)

```

![](img/12dfae888b40629db4183a660abdfe39.png)

模型略有改进。让我们保存这个模型，并使用这个模型开始部署我们的客户流失预测应用程序。

```py
import joblib

filename = 'model.sav'
joblib.dump(log_model, filename)

```

### 部署

重要的是部署你的模型，以便可以从其他人(无论是用户、管理人员还是其他系统)可以使用的经过训练的 ML 模型中做出预测。在本节中，我们将使用 [Streamlit](https://web.archive.org/web/20230227045312/https://docs.streamlit.io/en/stable/#:~:text=Streamlit%20is%20an%20open%2Dsource,Python%203.6%20%2D%20Python%203.8%20installed.) 。这是**，一个开源的 Python 库**，它使得为机器学习和数据科学创建和分享漂亮的、定制的 web 应用变得容易。

要部署的应用程序将通过操作用例运行:

1.  **在线预测**:这个用例为每个数据点(在本文中是一个客户)逐个生成预测。

2.  **批量预测**:该用途用于即时生成一组观察值的预测。

部署脚本如下所示:
