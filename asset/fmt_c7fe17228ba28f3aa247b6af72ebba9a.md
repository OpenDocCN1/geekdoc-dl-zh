
```python
import numpy as np
from sklearn.metrics import mean_squared_error, r2_score
from sklearn.model_selection import train_test_split, GridSearchCV
from sklearn.svm import SVR
from sklearn.preprocessing import StandardScaler
import pywt

# 生成样本数据
np.random.seed(0)
n = 200
X = np.linspace(0, 20, n).reshape(-1, 1)
y = 2.5 * np.sin(X).ravel() + np.random.randn(n) * 0.5  # 目标：带噪声的非线性关系

# 应用小波变换
coeffs = pywt.wavedec(y, 'db1', level=2)
y_wavelet = pywt.waverec(coeffs, 'db1')

# 将数据划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y_wavelet, test_size=0.2, random_state=0)

# 标准化特征
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# 使用 SVM 回归
model = SVR(kernel='rbf')
param_grid = {
    'C': [0.1, 1, 10, 100],
    'epsilon': [0.01, 0.1, 0.5, 1],
    'gamma': ['scale', 'auto', 0.01, 0.1, 1, 10]
}

grid_search = GridSearchCV(estimator=model, param_grid=param_grid, cv=5, scoring='r2')

# 拟合模型
grid_search.fit(X_train_scaled, y_train)

# 获取最佳参数和最佳分数
best_params = grid_search.best_params_
best_score = grid_search.best_score_

print(f'最佳参数: {best_params}')
print(f'最佳 R² 分数: {best_score}')

# 使用最佳模型
best_model = grid_search.best_estimator_

# 在测试集上评估最佳模型
y_pred = best_model.predict(X_test_scaled)
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print(f'测试集均方误差: {mse}')
print(f'测试集 R² 分数: {r2}')
```

输出结果

```
最佳参数: {'C': 10, 'epsilon': 0.5, 'gamma': 10}
最佳 R² 分数: 0.9192064453967035
测试集均方误差: 0.2655530910167665
测试集 R² 分数: 0.9202644693735217
```

## 分类

### 多类随机森林模型

| 描述 | 一种集成学习方法，通过构建多个决策树将数据分类到两个以上的类别中。 |
| :--- | :--- |
| 在金融领域的关键用例 | 欺诈检测、客户细分和信用风险评估。 |
| 是否需要特征归一化/标准化 | 不需要。 |
| Python 库设置 | `pip install numpy lightgbm scikit-learn matplotlib seaborn` |

多类随机森林模型是一种集成学习方法，它构建多个决策树将数据分类到两个以上的类别中。通过聚合多个决策树的预测结果，与使用单个决策树相比，该模型提高了准确性并减少了过拟合。

#### 关键概念

*   **集成学习**：集成学习是一种结合多个机器学习模型的预测以产生单一、更准确预测的技术，其动机是通过整合各种模型的优势，集成模型可以超越任何单个模型。标准的集成方法包括 bagging、boosting 和 stacking。

*   **决策树**：决策树是一种简单但强大的预测模型，它根据输入特征的值将数据划分为子集。树中的每个节点代表一个特征，每个分支代表一个决策规则，每个叶节点代表一个类别标签。决策树易于解释，可以处理数值和分类数据，但容易过拟合。

*   **随机森林**：随机森林是一种集成学习方法，它在训练过程中构建多个决策树，并合并它们的预测以提高准确性并控制过拟合。它使用诸如自助法（有放回的随机抽样）和特征随机性等技术，确保树具有多样性和不相关性，从而产生一个更稳健的模型，对未见数据具有更好的泛化能力。

*   **Bagging**：Bagging 是 bootstrap aggregating 的缩写，是一种集成学习技术，它在数据的不同随机子集上训练多个模型，然后平均它们的预测结果。

#### Python 示例

我们选择了 LightGBM Python 库，因为它在大型数据集分类方面表现出色。其超参数包括：

*   `boosting_type`：要使用的提升算法。在此示例中，我们使用 '`rf`' 提升类型（随机森林），这是一个配置为多类分类的 LightGBM 模型，使用多棵树组合，通过最小化多类对数损失来增强模型性能。

*   `num_leaves`：一棵树中的最大叶子数。数量越大，模型越容易过拟合。

*   `learning_rate`：用于改变权重的步长缩减量。数值越小，模型越稳健，但需要更多的树。

*   `feature_fraction`：在树构建的每次分裂中考虑的特征比例。

*   `bagging_fraction`：每次提升迭代要使用的数据比例。

*   `bagging_freq`：执行 bagging 的迭代频率。

我们使用 sklearn 的 `make_classification` 方法生成样本数据。我们使用 `GridSearchCV` 来寻找最佳的超参数值。

### LightGBM 分类示例

```python
import numpy as np
import lightgbm as lgb
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split, GridSearchCV
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix
import matplotlib.pyplot as plt
import seaborn as sns

# Generate sensible sample data using make_classification
n_samples = 1000
n_features = 5
n_classes = 3

X, y = make_classification(n_samples=n_samples, n_features=n_features, n_informative=int(n_features * 0.6), n_redundant=n_features - int(n_features * 0.6), n_classes=n_classes, random_state=0)

# Split the data into training and test datasets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Visualize the distribution of the classes in the dataset
plt.figure(figsize=(10, 6))
sns.countplot(x=y)
plt.title("Distribution of Classes in the Dataset")
plt.xlabel("Class")
plt.ylabel("Frequency")
plt.show()

# Define the parameter grid for hyperparameter tuning
param_grid = {
    'num_leaves': [30, 50, 70],
    'learning_rate': [0.01, 0.05, 0.1, 0.2],
    'feature_fraction': [0.5, 0.6, 0.7, 0.8, 0.9],
    'bagging_fraction': [0.5, 0.6, 0.7, 0.8, 0.9],
    'bagging_freq': [1, 5, 10]
}

# Create a LightGBM model
lgb_estimator = lgb.LGBMClassifier(boosting_type='rf', objective='multiclass', num_class=n_classes, metric='multi_logloss')

# Perform Grid Search
grid_search = GridSearchCV(estimator=lgb_estimator, param_grid=param_grid, scoring='accuracy', cv=3, verbose=1)
grid_search.fit(X_train, y_train)

# Get the best parameters and accuracy from the grid search
best_params = grid_search.best_params_
best_accuracy = grid_search.best_score_
print("Best Parameters:", best_params)
print("Best Accuracy:", best_accuracy)

# Train the model with the best parameters
model = lgb.LGBMClassifier(boosting_type='rf', objective='multiclass', num_class=n_classes, **best_params)
model.fit(X_train, y_train, eval_set=[(X_test, y_test)])

# Predict and evaluate the model
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print("Accuracy after tuning:", accuracy)
print("Classification Report:\n", classification_report(y_test, y_pred))

# Confusion Matrix
conf_matrix = confusion_matrix(y_test, y_pred)
plt.figure(figsize=(10, 6))
sns.heatmap(conf_matrix, annot=True, fmt="d", cmap="Blues", xticklabels=range(n_classes), yticklabels=range(n_classes))
plt.title("Confusion Matrix")
plt.xlabel("Predicted Class")
plt.ylabel("True Class")
plt.show()

# Plot feature importance
plt.figure(figsize=(10, 6))
lgb.plot_importance(model, max_num_features=10, importance_type="gain")
plt.title("Feature Importance")
plt.show()
```

输出结果（图 5.12、5.13 和 5.14）

```
Accuracy after tuning: 0.875
Classification Report:
               precision    recall  f1-score   support

           0       0.88      0.89      0.88        56
           1       0.90      0.81      0.85        74
           2       0.86      0.93      0.89        70

    accuracy                           0.88       200
   macro avg       0.88      0.88      0.88       200
weighted avg       0.88      0.88      0.87       200
```

请注意，分类类别大致是平衡的。

![柱状图描绘了数据集中两个类别的分布，每个类别的样本数量几乎相等。](img/c05f013.png)

图 5.12 数据集中类别分布示例。

![混淆矩阵的热力图，描绘了分类模型的性能，显示了真阳性和假阴性的值。](img/c05f014.png)

图 5.13 混淆矩阵示例。

![水平条形图描绘了机器学习模型中不同特征的重要性，显示了多个特征列的值。](img/c05f015.png)

图 5.14 特征重要性示例。

### 逻辑回归

| 描述 | 逻辑回归对于分类任务至关重要，例如预测市场事件的可能性。 |
| --- | --- |
| 在金融领域的关键用例 | 预测信用违约、欺诈检测、贷款审批决策、买入/卖出建议。 |
| 是否需要特征归一化/标准化 | 推荐。 |
| Python 库设置 | `pip install numpy pandas matplotlib scikit-learn` |

逻辑回归广泛应用于金融领域的二元分类问题（例如，违约/不违约，买入/卖出）。它提供概率，并且可以扩展到多类分类。然而，它假设预测变量与结果的对数几率之间存在线性关系，这在所有情况下可能并不成立。

在金融领域，逻辑回归可以预测贷款申请人是否会违约、交易是否是欺诈性的，或者客户是否会购买金融产品。通过估计不同结果的几率，逻辑回归帮助金融机构做出明智的决策、管理风险并制定有针对性的营销策略。

建议进行归一化或标准化，特别是当预测变量具有不同的尺度时，以确保模型适当收敛并提高可解释性。

#### Python 示例
