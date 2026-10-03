
```python
import numpy as np
from sklearn.metrics import confusion_matrix

# Example data for fairness assessment
preds_group_a = np.array([0, 1, 1, 0, 1])  # Predictions for Group A
actual_group_a = np.array([0, 1, 0, 0, 1])  # Actual labels for Group A
preds_group_b = np.array([1, 1, 0, 0, 1])  # Predictions for Group B
actual_group_b = np.array([1, 0, 0, 0, 1])  # Actual labels for Group B

# Calculate confusion matrices for each group
cm_a = confusion_matrix(actual_group_a, preds_group_a)
cm_b = confusion_matrix(actual_group_b, preds_group_b)

# Suppose fairness metric is equality of opportunity, compare true positive rates (TPR)
tpr_a = cm_a[1, 1] / (cm_a[1, 1] + cm_a[1, 0])
tpr_b = cm_b[1, 1] / (cm_b[1, 1] + cm_b[1, 0])

print(f"TPR for Group A: {tpr_a:.2f}")
print(f"TPR for Group B: {tpr_b:.2f}")
```

输出结果：

- A 组的真阳性率：0.67
- B 组的真阳性率：1.00

虽然机器学习公平性工具提供了可量化的指标，但合乎伦理的模型设计需要在数据收集、特征选择和算法选择阶段做出上游决策，以确保公平的表示和输出。

## 透明度

机器学习中的透明度要求模型为其预测提供可理解的依据。不透明性，尤其是在复杂的深度学习模型中，使透明度复杂化，挑战用户排查问题、纠正偏见或理解决策标准的能力。模型可解释性技术，如 SHAP（SHapley Additive exPlanations）值，旨在通过计算单个预测的特征贡献来揭示模型功能。

```python
import shap
from sklearn.ensemble import RandomForestClassifier

# 示例数据集
X_example = np.random.rand(10, 4)
y_example = np.random.randint(2, size=10)

# 训练模型
model = RandomForestClassifier().fit(X_example, y_example)

# 初始化 SHAP 解释器
explainer = shap.Explainer(model, X_example)
shap_values = explainer(X_example)

# 可视化第一个实例的解释
shap.plots.waterfall(shap_values[0])
```

模型透明度在医疗保健和金融等受监管的领域尤为重要，在这些领域，财务决策或医疗诊断的理由必须经得起法律审查。

问责制强调在设计和部署机器学习模型的利益相关者之间分配责任。开发者、实践者和组织需要确保模型的可靠性和伦理合规性，在创新速度与审慎检查之间取得平衡，以减轻意外后果。

机器学习中的隐私引发了关于数据安全以及算法可能无意中泄露敏感信息的担忧。隐私保护技术，如差分隐私，确保任何个人的数据都不会显著影响模型的输出，从而保护其匿名性。

```python
import numpy as np

def add_noise(data, epsilon=1.0):
    # 计算拉普拉斯噪声
    scale = 1.0 / epsilon
    noise = np.random.laplace(0, scale, size=data.shape)
    return data + noise

# 示例数据输入，并应用差分隐私噪声
data = np.array([1.0, 2.0, 3.0])
private_data = add_noise(data)
print("添加噪声后的数据:", private_data)
```

添加噪声后的数据: [0.89 2.05 3.11]

机器学习系统的安全性同样至关重要。模型，特别是那些负责敏感决策的模型，必须加强防御以抵御对抗性攻击——旨在误导模型的故意扰动。对抗鲁棒性源于广泛的威胁建模和在模型架构中整合防御策略。

做出重大决策的自动化系统需要人工智能伦理治理框架，该框架规定了关于透明度、问责制、偏差修正和负责任的人工智能部署的政策。此类框架将伦理考量嵌入组织的工作流程和文化中，指导符合伦理的产品设计和数据实践。

最终，在机器学习中培育伦理环境需要跨学科的共同努力，超越技术领域延伸到社会文化领域。伦理学家、政策制定者和受影响社区的积极参与，带来了多样化的视角，通过包容性和公平性丰富了模型开发。

将伦理考量融入机器学习增强技术，有助于培育可持续的技术，加强社会信任，并与人类的集体福祉保持一致。关于伦理的广泛对话，将机器学习重新定位为不仅仅是一种计算能力，而是一种深思熟虑、关注其社会印记的进步。

# 第 7 章 Python 中的监督学习技术

本章探讨在 Python 中实现的各种监督学习技术，重点关注用于基于标记数据预测结果的模型。它涵盖了分别用于回归和分类任务的线性回归和逻辑回归，以及决策树和集成方法（如随机森林）。本章还重点介绍了用于分类的支持向量机和 k 近邻算法。本章进一步解释了模型评估指标和超参数调整方法，为读者提供了有效优化和评估监督学习模型的工具。

## 7.1 线性回归模型

线性回归是一种基础的统计方法，被广泛应用于包括机器学习在内的各个领域，用于建模因变量与一个或多个自变量之间的关系。本节深入介绍了线性回归，使用 Python 实现了简单和多元线性回归模型，并深入探讨了如何实现连续结果的预测。

线性回归模型假设因变量 `Y` 和自变量 `X` 之间存在线性关系。在最简单的形式中，这种关系可以用以下方程描述：

![](img/image-89BTHI3G.png)

其中，`β0` 是截距，`β1` 是 `X` 的斜率或系数，`𝜖` 是误差项，它解释了 `Y` 中无法由线性关系解释的变异性。在多元线性回归的情况下，存在多个自变量，模型扩展为：

![](img/image-RFXNDO0W.png)

在 Python 中，我们可以利用 `NumPy`、`pandas` 和 `scikit-learn` 等库进行线性回归分析。下一节首先深入探讨实现简单线性回归模型，然后介绍多元线性回归方法。

### 在 Python 中实现简单线性回归

我们将首先使用著名的波士顿房价数据集，通过一个实际例子来说明简单线性回归，该数据集将波士顿郊区的房价与各种特征（如人均犯罪率、每个城镇非零售商业用地比例等）联系起来。由于其简单性和可解释性，简单线性回归被用作常见的教学模型。

首先，让我们导入必要的库并加载数据集：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error

# 加载数据集
from sklearn.datasets import load_boston
boston = load_boston()
X = boston.data[:, np.newaxis, 5]  # 使用 'RM' 特征
Y = boston.target
```

在这里，我们选择使用每个住宅的平均房间数（`RM`）来预测自住房屋的中位数价值（`target`）。

在进行模型拟合之前，明智的做法是将数据集分为训练集和测试集，以评估模型在未见数据上的性能：

```python
# 将数据分为训练集和测试集
X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.2, random_state=42)
```

建立数据集后，我们现在初始化并拟合一个线性回归模型。这涉及通过最小化数据集中观测目标与线性近似预测目标之间的残差平方和来估计系数 `β0` 和 `β1`。

```python
# 初始化并拟合线性回归模型
lin_reg = LinearRegression()
lin_reg.fit(X_train, Y_train)
```

检查模型的系数可以揭示每个额外房间对房价的影响权重：

```python
# 系数
print(f'系数: {lin_reg.coef_}')
print(f'截距: {lin_reg.intercept_}')
```

拟合模型后，使用均方误差（`MSE`）等指标评估其性能至关重要，该指标衡量误差平方的平均值，提供了模型未能捕获的方差的见解：

```python
# 进行预测并评估模型
Y_pred = lin_reg.predict(X_test)
mse = mean_squared_error(Y_test, Y_pred)
print(f'均方误差: {mse}')
```

可视化回归线和测试数据有助于解释模型的性能：

```python
# 绘制回归线
plt.scatter(X_test, Y_test, color='gray')
plt.plot(X_test, Y_pred, color='red', linewidth=2)
plt.title('线性回归: 预测值 vs 实际值')
plt.xlabel('每个住宅的平均房间数 (RM)')
plt.ylabel('中位数价值 (1000s)')
plt.show()
```

该图可视化了模型对测试数据的拟合情况，提供了对准确性和任何过拟合问题的更直观把握。

### 在 Python 中实现多元线性回归

现在转向多元线性回归，我们引入波士顿房价数据集中的更多特征来增强预测模型。这种方法利用了所有相关预测变量与目标变量之间的关系：

```python
# Incorporate multiple features
X_multi = boston.data
Y_multi = boston.target

# Splitting the data into train and test sets
X_train_multi, X_test_multi, Y_train_multi, Y_test_multi = train_test_split(
    X_multi, Y_multi, test_size=0.2, random_state=42
)

# Initialize and fit the Linear Regression model
lin_reg_multi = LinearRegression()
lin_reg_multi.fit(X_train_multi, Y_train_multi)
```

要理解增加的复杂性如何改变模型预测房价的能力，需要检查系数并解释其意义：

```python
# Coefficients and intercept
print(f'Coefficients: {lin_reg_multi.coef_}')
print(f'Intercept: {lin_reg_multi.intercept_}')
```

在测试数据上评估预测准确性，并计算模型的均方误差：

```python
# Make predictions and evaluate the model
Y_pred_multi = lin_reg_multi.predict(X_test_multi)
mse_multi = mean_squared_error(Y_test_multi, Y_pred_multi)
print(f'Mean Squared Error for multiple linear regression: {mse_multi}')
```

处理多个输入的复杂任务扩展了模型的预测能力；然而，这也可能导致过拟合，即模型为了适应训练数据而过度调整，牺牲了对未见数据的泛化能力。仔细检查不同指标下的测试性能有助于识别此类陷阱。

## 深入分析

线性回归模型的一个关键方面是系数的解释，它代表在其他因素保持不变的情况下，自变量每变化一个单位，因变量的变化量。统计显著性水平也至关重要，可以通过此处尚未讨论的方法（如 `p` 值）来衡量。

拟合多元线性回归模型后，自变量之间的多重共线性可能会扭曲系数的解释。方差膨胀因子（`VIF`）是衡量多重共线性程度的稳健工具，如果 `VIF` 值较高，则表明线性方程可能稳定但难以解释。

如果存在多重共线性问题，建议使用正则化技术，如 `Lasso` 或 `Ridge` 回归，通过添加约束来缓解过拟合，并使模型更具可解释性。

此外，必须仔细检查残差，观察关于同方差性（即误差的方差相等）、线性关系、误差正态分布以及多重共线性影响的假设。绘制残差直方图或进行正态性检验（如 `Shapiro-Wilk` 检验）可以提供关于模型充分性的必要信息。

## 高级考量

采用交叉验证技术可以进一步增强模型验证，确保结果是模型对不同数据集的泛化能力，而非特定数据划分的结果。例如，重复 `K` 折交叉验证可以提供更稳定的估计。

异常值检测是另一个值得关注的领域；有影响力的数据点可能会显著扭曲模型输出。库克距离是识别此类数据点的常用方法。

机器学习的持续发展通过多项式回归扩展了线性模型，应用非线性变换或整合交互项来捕捉变量之间的动态关系。

本节涵盖了使用 Python 的线性回归技术的理论和实践实现，展示了简单和多元输入模型。整合统计评估、代码解释和进一步探索性数据分析的见解，可以完善线性回归在现实世界应用中的利用，发挥其简单性、清晰性和计算效率。

## 7.2 用于分类的逻辑回归

逻辑回归是一种预测分析技术，在统计学和机器学习中广泛用于二元分类问题。与线性回归不同，逻辑回归预测的是分类结果（通常是二元的），利用一个或多个预测变量。本节将全面阐述逻辑回归，包括其理论基础、Python 实现以及综合示例分析。

逻辑回归模型使用逻辑函数估计概率，该函数将任何实数值映射到区间 `(0, 1)`。这种输出概率的能力使其适用于二元分类，从而将逻辑回归与用于预测连续结果的线性回归区分开来。

![](img/image-AZJFI8T4.png)

在逻辑回归中，结果为 `1` 的概率`p`的对数几率（`logit(p)`）被建模为自变量的线性组合。其表达式为：

![](img/image-XFYP38ZT.png)

这里，`βi`代表使用最大似然估计（`MLE`）从数据中估计的系数，这区别于线性回归中使用的最小二乘估计。

### 在 Python 中实现逻辑回归

本节将使用著名的鸢尾花数据集作为实现示例，该数据集常用于理解和演示各种分类算法。我们将专注于一个二元分类问题，将变色鸢尾花与其他物种进行分类。

首先导入必要的库并加载数据集：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn import datasets
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import confusion_matrix, classification_report

# Load the dataset
iris = datasets.load_iris()
X = iris.data[:, :2]  # Use sepal length and width for simplicity
Y = (iris.target == 1).astype(int)  # Binary classification: Versicolor vs not
```

在模型拟合之前，将数据集划分为训练集和测试集有助于验证模型的泛化能力：

```python
# Splitting the dataset
X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.2, random_state=42)

# Feature scaling for better performance
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

在`scikit-learn`中拟合逻辑回归模型时，我们利用其`LogisticRegression`类，该类原生支持二元分类：

```python
# Initialize and fit the Logistic Regression model
log_reg = LogisticRegression()
log_reg.fit(X_train_scaled, Y_train)

# Output model coefficients
print(f'Coefficients: {log_reg.coef_}')
print(f'Intercept: {log_reg.intercept_}')
```

模型评估至关重要，使用混淆矩阵、精确率、召回率和 `f1` 分数等指标来评估分类预测与实际结果的匹配程度：
