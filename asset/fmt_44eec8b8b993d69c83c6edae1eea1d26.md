
# 逻辑回归与分类模型评估

## 逻辑回归

### Python 示例

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import confusion_matrix, classification_report, roc_curve, auc

# Generate Sample Data
np.random.seed(0)
X = np.random.rand(100, 10)  # Features: Random values with 10 features
true_coeffs = np.array([2.5, –1.5, 0, 0, 3, 0, 0, 0, 1, 0])
logits = X @ true_coeffs + np.random.randn(100) * 2
y = (logits > np.median(logits)).astype(int)  # Target: Binary outcome based on logits

# Split the data into training and test datasets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=0)

# Standardize the features
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Use Logistic Regression
model = LogisticRegression()
model.fit(X_train_scaled, y_train)

# Plot the sample chart with the training and test data and the fitted model
# For binary classification, we plot the ROC curve
y_pred_prob = model.predict_proba(X_test_scaled)[:, 1]
fpr, tpr, _ = roc_curve(y_test, y_pred_prob)
roc_auc = auc(fpr, tpr)

plt.figure(figsize=(10, 6))
plt.plot(fpr, tpr, color='blue', label=f'ROC curve (area = {roc_auc:.2f})')
plt.plot([0, 1], [0, 1], color='red', linestyle='--')
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('ROC Curve')
plt.legend()
plt.show()

# Retrieve model fit statistics
print("Classification Report")
print(classification_report(y_test, model.predict(X_test_scaled)))
print("Confusion Matrix")
print(confusion_matrix(y_test, model.predict(X_test_scaled)))

# Interpretation of the results
# The classification report and confusion matrix provide detailed metrics on the model's performance.
# A higher AUC indicates better model performance. Adjust regularization parameters to control overfitting.
```

输出结果（图 5.15）

```
Classification Report
              precision    recall  f1-score   support

           0       0.55      0.75      0.63         8
           1       0.78      0.58      0.67        12

    accuracy                           0.65        20
   macro avg       0.66      0.67      0.65        20
weighted avg       0.68      0.65      0.65        20

Confusion Matrix
[[6 2]
 [5 7]]
```

![图表绘制了面积为 0.74 的 ROC 曲线，通过比较真阳性和假阳性值，呈现出阶梯状的上升趋势。](img/c05f016.png)

图 5.15 ROC 曲线示例。

### 混淆矩阵

对于分类模型，`混淆矩阵`是一个通过比较预测标签与实际标签来描述模型性能的表格。对于二元分类，它是一个 2×2 的矩阵：

- 真正例（TP）：被正确预测为正类的实例数量。
- 真负例（TN）：被正确预测为负类的实例数量。
- 假正例（FP）：被错误预测为正类的实例数量（第一类错误）。
- 假负例（FN）：被错误预测为负类的实例数量（第二类错误）。

混淆矩阵如下所示：

| | 预测为正 | 预测为负 |
| --- | --- | --- |
| 实际为正 | TP | FN |
| 实际为负 | FP | TN |

以下关键指标由混淆矩阵推导得出：

1. **准确率：** 正确预测的实例（包括正例和负例）与总样本数的比率。

$$Accuracy = \frac{TP + TN}{TP + TN + FP + FN}$$

2. **精确率（阳性预测值）：** 正确预测的正例实例与所有预测为正例的总数的比率。

$$Precision = \frac{TP}{TP + FP}$$

3. **召回率（灵敏度或真阳性率）：** 正确预测的正例实例与所有实际正例总数的比率。

$$Recall = \frac{TP}{TP + FN}$$

4. **F1 分数：** 精确率和召回率的调和平均数，提供了两者之间的平衡。

$$F1\, Score = \frac{2 \times Precision \times Recall\ }{\ Precision + Recall\ }$$

`受试者工作特征 (ROC) 曲线`在不同阈值水平下绘制真阳性率（灵敏度）与假阳性率（1 – 特异度）的关系图，使你能够评估模型区分正负类的能力；曲线下面积 (AUC) 值越高，表示模型的整体性能越好，数值越接近 1 代表性能越优异。

## 隐马尔可夫模型

| 描述 | 隐马尔可夫模型为建模具有隐藏状态的时间序列数据提供了稳健的框架，能够捕捉市场状态的转换。 |
| --- | --- |
| 金融领域关键用例 | 建模市场状态、时间序列数据中的模式识别、预测经济周期以及改进交易策略。 |
| 是否需要特征归一化/标准化 | 非必需但推荐。 |
| Python 库安装 | `pip install numpy pandas matplotlib hmmlearn` |

隐马尔可夫模型 (HMM) 是一种统计模型，它表示具有隐藏状态的系统，并提供概率性的状态预测。然而，它们的训练可能很复杂，需要仔细的参数估计。

在金融领域，HMM 被用于建模市场状态、检测时间序列数据中的模式，并通过捕捉状态之间的概率性转换来改进预测。

归一化或标准化可以提高模型的收敛性和可解释性，尤其是在处理多个特征时。

HMM 将状态数量（“状态”）作为输入。要找到正确的状态数量，可以从两个开始，然后根据结果增加。

### Python 示例

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from hmmlearn import hmm

# Generate Sample Data
np.random.seed(0)
n = 200
X = np.linspace(0, 20, n)
state_1 = 2.5 * np.sin(X[:n//2]) + np.random.randn(n//2) * 0.5
state_2 = –1.5 * np.sin(X[n//2:]) + 2 + np.random.randn(n//2) * 0.5
y = np.concatenate([state_1, state_2])

# Fit Hidden Markov Model
model = hmm.GaussianHMM(n_components=2, covariance_type="full", n_iter=100)
model.fit(y.reshape(–1, 1))

# Predict hidden states
hidden_states = model.predict(y.reshape(–1, 1))

# Plot the sample chart with the hidden states
plt.figure(figsize=(10, 6))
plt.plot(X, y, label='Observed', color='blue')
plt.plot(X[hidden_states == 0], y[hidden_states == 0], 'ro', label='State 1')
plt.plot(X[hidden_states == 1], y[hidden_states == 1], 'go', label='State 2')
plt.xlabel('Feature')
plt.ylabel('Target')
plt.title('Hidden Markov Model')
plt.legend()
plt.show()

# Retrieve model fit statistics
print('Transition Matrix')
print(model.transmat_)
print('Means and Variances of Each State')
print(model.means_)
print(model.covars_)

# Interpretation of the results
# The transition matrix shows the probabilities of moving from one state to another.
# The means and variances provide insights into the characteristics of each hidden state.
```

输出结果（图 5.16）

```
Transition Matrix
[[0.98722454 0.01277546]
 [0.05087947 0.94912053]]
Means and Variances of Each State
[[ 2.05014575]
 [–1.43768284]]
[[[1.13209908]]
 [[1.05456691]]]
```

![图表绘制了观测数据的数据点和回归线，状态转换显示了随时间变化的两个不同状态。](img/c05f017.png)

图 5.16 隐马尔可夫模型示例。

## 高斯朴素贝叶斯

| 描述 | 高斯朴素贝叶斯将概率方法应用于分类，这在高维数据集中特别有用。 |
| --- | --- |
| 金融领域关键用例 | 信用风险分类、市场趋势预测、交易数据异常检测、欺诈检测。 |
| 是否需要特征归一化/标准化 | 非必需但推荐。 |
| Python 库安装 | `pip install numpy pandas matplotlib scikit-learn` |

高斯朴素贝叶斯算法是一种分类方法，可用于垃圾邮件检测、疾病诊断或欺诈检测。该技术使用贝叶斯定理，假设特征具有正态（高斯）分布。它从训练数据中学习特征的均值和方差，并用它们来估计每个类别的概率。然后，它为新数据选择概率最高的类别。

高斯朴素贝叶斯对于特征呈正态分布的分类任务非常有效。它实现和解释简单，但如果特征分布显著偏离正态性或特征独立性假设不成立，其性能可能会下降。

它在金融领域有助于分类金融风险、预测市场走势以及检测交易模式中的异常。

归一化或标准化可以提高模型性能，尤其是在特征具有不同尺度或非正态分布时。

### Python 示例

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import confusion_matrix, classification_report, roc_curve, auc

# 生成示例数据
np.random.seed(0)
X = np.random.rand(100, 10)  # 特征：具有 10 个特征的随机值
true_coeffs = np.array([2.5, –1.5, 0, 0, 3, 0, 0, 0, 1, 0])
logits = X @ true_coeffs + np.random.randn(100) * 2
y = (logits > np.median(logits)).astype(int)  # 目标变量：基于 logits 的二元结果

# 将数据划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=0)

# 标准化特征
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# 使用高斯朴素贝叶斯
model = GaussianNB()
model.fit(X_train_scaled, y_train)

# 绘制包含训练集、测试集和拟合模型的示例图表
# 对于二元分类，我们绘制 ROC 曲线
y_pred_prob = model.predict_proba(X_test_scaled)[:, 1]
fpr, tpr, _ = roc_curve(y_test, y_pred_prob)
roc_auc = auc(fpr, tpr)

plt.figure(figsize=(10, 6))
plt.plot(fpr, tpr, color='blue', label=f'ROC curve (area = {roc_auc:.2f})')
plt.plot([0, 1], [0, 1], color='red', linestyle='--')
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('ROC Curve')
plt.legend()
plt.show()

# 获取模型拟合统计信息
print("Classification Report:")
print(classification_report(y_test, model.predict(X_test_scaled)))
print("Confusion Matrix:")
print(confusion_matrix(y_test, model.predict(X_test_scaled)))

# 结果解读
# 分类报告和混淆矩阵提供了模型性能的详细指标。AUC 值越高，表明模型性能越好。可以通过调整特征工程和预处理来改进结果。
```

输出结果（图 5.17）

```
Classification Report:
              precision    recall  f1-score   support

           0       0.64      0.88      0.74         8
           1       0.89      0.67      0.76        12

    accuracy                           0.75        20
   macro avg       0.76      0.77      0.75        20
weighted avg       0.79      0.75      0.75        20

Confusion Matrix:
[[7 1]
 [4 8]]
```

![图表通过比较真阳性和假阳性值，以阶梯状上升趋势绘制了面积为 0.84 的 ROC 曲线。](img/c05f018.png)

图 5.17 高斯朴素贝叶斯的 ROC 曲线。

## 卷积神经网络

| 描述 | 卷积神经网络（CNN）传统上用于图像处理，此处被调整用于金融时间序列，以捕捉复杂的模式和趋势。 |
