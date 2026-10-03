
# 综合项目：监督学习 - 分类技术

## 项目标题：使用多种分类算法对手写数字进行分类

### 项目概述

在本项目中，你将构建并评估多种分类算法，对来自 MNIST 数据集的手写数字进行分类。你将探索不同的技术，如逻辑回归、决策树、随机森林、支持向量机和 k-近邻。本项目将引导你完成数据预处理、模型构建、评估以及处理不平衡数据集。

### 分步说明

#### 第一步：设置你的 Python 环境

1. 安装 Python：确保你已安装最新版本的 Python。你可以从 Python 官方网站下载。
2. 安装集成开发环境（IDE）：选择一个 IDE，如 Jupyter Notebook、PyCharm 或 VSCode。
3. 安装必要的库：打开终端或命令提示符，使用 `pip` 安装以下库：

```sh
pip install numpy pandas matplotlib seaborn scikit-learn
```

#### 第二步：加载和预处理数据集

1. 加载 MNIST 数据集：MNIST 数据集可以直接从 `scikit-learn` 库加载。

```python
from sklearn.datasets import fetch_openml
import numpy as np

# 加载 MNIST 数据集
mnist = fetch_openml('mnist_784', version=1)
X, y = mnist["data"], mnist["target"]

# 将目标转换为整数
y = y.astype(np.int)

# 显示数据集的形状
print(f'Dataset shape: {X.shape}')
```

2. 归一化数据：

```python
# 将像素值归一化到 0 和 1 之间
X = X / 255.0
```

#### 第三步：划分数据

1. 将数据划分为训练集和测试集：

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

#### 第四步：构建和评估分类模型

1. 逻辑回归：

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix

# 初始化并训练逻辑回归模型
log_reg = LogisticRegression(max_iter=1000, solver='lbfgs', multi_class='auto')
log_reg.fit(X_train, y_train)

# 在测试集上进行预测
y_pred_log_reg = log_reg.predict(X_test)

# 评估模型性能
print(f'Logistic Regression Accuracy: {accuracy_score(y_test, y_pred_log_reg):.2f}')
print('Classification Report:', classification_report(y_test, y_pred_log_reg))
```

2. 决策树：

```python
from sklearn.tree import DecisionTreeClassifier

# 初始化并训练决策树模型
tree_clf = DecisionTreeClassifier(random_state=42)
tree_clf.fit(X_train, y_train)

# 在测试集上进行预测
y_pred_tree = tree_clf.predict(X_test)

# 评估模型性能
print(f'Decision Tree Accuracy: {accuracy_score(y_test, y_pred_tree):.2f}')
print('Classification Report:', classification_report(y_test, y_pred_tree))
```

3. 随机森林：

```python
from sklearn.ensemble import RandomForestClassifier

# 初始化并训练随机森林模型
forest_clf = RandomForestClassifier(n_estimators=100, random_state=42)
forest_clf.fit(X_train, y_train)

# 在测试集上进行预测
y_pred_forest = forest_clf.predict(X_test)

# 评估模型性能
print(f'Random Forest Accuracy: {accuracy_score(y_test, y_pred_forest):.2f}')
print('Classification Report:', classification_report(y_test, y_pred_forest))
```

4. 支持向量机（SVM）：

```python
from sklearn.svm import SVC

# 初始化并训练 SVM 模型
svm_clf = SVC(kernel='rbf', gamma='scale', random_state=42)
svm_clf.fit(X_train, y_train)

# 在测试集上进行预测
y_pred_svm = svm_clf.predict(X_test)

# 评估模型性能
print(f'Support Vector Machine Accuracy: {accuracy_score(y_test, y_pred_svm):.2f}')
print('Classification Report:', classification_report(y_test, y_pred_svm))
```

5. k-近邻（k-NN）：

```python
from sklearn.neighbors import KNeighborsClassifier

# 初始化并训练 k-NN 模型
knn_clf = KNeighborsClassifier(n_neighbors=3)
knn_clf.fit(X_train, y_train)

# 在测试集上进行预测
y_pred_knn = knn_clf.predict(X_test)

# 评估模型性能
print(f'k-Nearest Neighbors Accuracy: {accuracy_score(y_test, y_pred_knn):.2f}')
print('Classification Report:', classification_report(y_test, y_pred_knn))
```

#### 第五步：处理不平衡数据集

#### 第六步：结论与洞察

##### 研究发现总结

1. 在 MNIST 数据集上训练了多种分类算法，用于对手写数字进行分类。
2. 各模型的初始准确率如下：
   - 逻辑回归：X.XX
   - 决策树：Y.YY
   - 随机森林：Z.ZZ
   - 支持向量机：A.AA
   - k-近邻算法：B.BB
3. 使用 SMOTE 处理不平衡数据集改善了类别分布。

##### 洞察

1. 不同算法的性能因数据集的性质而异。
2. 随机森林和支持向量机相比其他模型表现出更高的准确率。
3. 处理不平衡数据集对于提升模型性能至关重要，尤其是对于少数类。
4. 算法的选择应基于问题的具体要求和约束条件来决定。

恭喜！你已成功构建并评估了多个分类模型，用于对 MNIST 数据集中的手写数字进行分类。本项目引导你完成了数据预处理、模型训练、评估以及处理不平衡数据集的全过程。这些步骤是任何分类项目的基础，将在你继续人工智能和机器学习之旅时发挥宝贵作用。

请随意尝试不同的模型、特征和技术，以进一步提升模型性能。编码愉快！

# 综合项目：监督学习 - 回归技术

## 项目标题：使用回归模型预测房价

### 项目概述

在本项目中，你将构建并评估多个回归模型，使用诸如波士顿房价数据集来预测房价。你将探索不同的技术，包括线性回归、多项式回归、岭回归和 Lasso 回归。本项目将引导你完成数据预处理、模型构建、评估以及识别特征重要性的全过程。

### 分步操作指南

#### 第一步：设置 Python 环境

1. 安装 Python：确保你已安装最新版本的 Python。你可以从 Python 官方网站下载。
2. 安装集成开发环境（IDE）：选择一个 IDE，如 Jupyter Notebook、PyCharm 或 VSCode。
3. 安装必要的库：打开终端或命令提示符，使用 `pip` 安装以下库：

```sh
pip install numpy pandas matplotlib seaborn scikit-learn
```

#### 第二步：加载和预处理数据集

1. 加载波士顿房价数据集：波士顿房价数据集可以直接从 `scikit-learn` 库加载。

```python
from sklearn.datasets import load_boston
import pandas as pd

# 加载波士顿房价数据集
boston = load_boston()
X = pd.DataFrame(boston.data, columns=boston.feature_names)
y = boston.target

# 显示数据集的前几行
print(X.head())
print(y[:5])
```

2. 探索数据集：

```python
import seaborn as sns
import matplotlib.pyplot as plt

# 使用成对图可视化变量之间的关系
sns.pairplot(X)
plt.show()

# 检查缺失值
print(X.isnull().sum())
```

3. 标准化数据（如果需要）：

```python
from sklearn.preprocessing import StandardScaler

# 标准化特征
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

#### 第三步：划分数据

1. 将数据划分为训练集和测试集：

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2, random_state=42)
```

#### 第四步：构建和评估回归模型

1. 线性回归：

```python
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# 初始化并训练线性回归模型
lin_reg = LinearRegression()
lin_reg.fit(X_train, y_train)

# 在测试集上进行预测
y_pred_lin_reg = lin_reg.predict(X_test)

# 评估模型性能
print(f'线性回归 RMSE: {mean_squared_error(y_test, y_pred_lin_reg, squared=False):.2f}')
print(f'R^2 分数: {r2_score(y_test, y_pred_lin_reg):.2f}')
```

2. 多项式回归：

```python
from sklearn.preprocessing import PolynomialFeatures

# 创建多项式特征
poly = PolynomialFeatures(degree=2)
X_poly = poly.fit_transform(X_scaled)

# 将多项式特征划分为训练集和测试集
X_train_poly, X_test_poly, y_train_poly, y_test_poly = train_test_split(X_poly, y, test_size=0.2, random_state=42)

# 初始化并训练多项式回归模型
lin_reg_poly = LinearRegression()
lin_reg_poly.fit(X_train_poly, y_train_poly)

# 在测试集上进行预测
y_pred_poly = lin_reg_poly.predict(X_test_poly)

# 评估模型性能
print(f'多项式回归 RMSE: {mean_squared_error(y_test_poly, y_pred_poly, squared=False):.2f}')
print(f'R^2 分数: {r2_score(y_test_poly, y_pred_poly):.2f}')
```

3. 岭回归：

```python
from sklearn.linear_model import Ridge

# 初始化并训练岭回归模型
ridge_reg = Ridge(alpha=1.0)
ridge_reg.fit(X_train, y_train)

# 在测试集上进行预测
y_pred_ridge = ridge_reg.predict(X_test)

# 评估模型性能
print(f'岭回归 RMSE: {mean_squared_error(y_test, y_pred_ridge, squared=False):.2f}')
print(f'R^2 分数: {r2_score(y_test, y_pred_ridge):.2f}')
```

4. Lasso 回归：

```python
from sklearn.linear_model import Lasso

# 初始化并训练Lasso回归模型
lasso_reg = Lasso(alpha=0.1)
lasso_reg.fit(X_train, y_train)

# 在测试集上进行预测
y_pred_lasso = lasso_reg.predict(X_test)

# 评估模型性能
print(f'Lasso回归 RMSE: {mean_squared_error(y_test, y_pred_lasso, squared=False):.2f}')
print(f'R^2 分数: {r2_score(y_test, y_pred_lasso):.2f}')
```

#### 第五步：识别特征重要性

1. 线性模型中的特征重要性：

```python
# 从线性回归模型中提取特征重要性
feature_importance = lin_reg.coef_

# 绘制特征重要性图
plt.figure(figsize=(10, 6))
sns.barplot(x=feature_importance, y=boston.feature_names)
plt.title('线性回归中的特征重要性')
plt.show()
```

2. Lasso 回归中的特征重要性：

```python
# 从Lasso回归模型中提取特征重要性
feature_importance_lasso = lasso_reg.coef_

# 绘制特征重要性图
plt.figure(figsize=(10, 6))
sns.barplot(x=feature_importance_lasso, y=boston.feature_names)
plt.title('Lasso回归中的特征重要性')
plt.show()
```

#### 第六步：结论与洞察

##### 研究发现总结

1. 在波士顿房价数据集上训练了多个回归模型来预测房价。
2. 各模型的初始 RMSE 如下：
   - 线性回归：X.XX
   - 多项式回归：Y.YY
   - 岭回归：Z.ZZ
   - Lasso 回归：A.AA
3. 对预测最重要的特征是：[列出最重要的特征]。

##### 洞察

1. 生存率因性别、舱位等级和家庭规模而有显著差异。
2. 女性的生存率高于男性。
3. 头等舱乘客的生存率高于二等舱和三等舱乘客。
4. 家庭规模较大的乘客生存率较低，可能是因为集体逃生存在困难。

恭喜！你已成功构建并评估了一个用于预测泰坦尼克号生存情况的机器学习模型。本项目引导你完成了数据预处理、模型训练、评估和超参数调优。这些步骤是任何机器学习项目的基础，在你继续人工智能和机器学习之旅时将非常宝贵。

请随意尝试不同的模型、特征和超参数，以进一步提升模型性能。编码愉快！
