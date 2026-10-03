
# 特征工程

## 1. 特征构造

特征构造涉及从现有数据创建新特征，以帮助机器学习模型捕获数据中的潜在模式。

* **多项式特征**：生成现有特征的多项式和交互项，以捕获非线性关系。

示例：

```python
import pandas as pd
from sklearn.preprocessing import PolynomialFeatures

### Sample dataset
data = {'Temperature': [30, 45, 25, 50, 40], 'Humidity': [70, 65, 80, 60, 75]}
df = pd.DataFrame(data)

### Polynomial features
poly = PolynomialFeatures(degree=2)
df_poly = pd.DataFrame(poly.fit_transform(df[['Temperature', 'Humidity']]), columns=poly.get_feature_names_out(['Temperature', 'Humidity']))

print('Polynomial Features:\n', df_poly)
```

* **对数变换**：对具有偏态分布的特征应用对数变换以使其归一化。

示例：

```python
import numpy as np

### Sample dataset
data = {'Income': [30000, 45000, 25000, 50000, 40000]}
df = pd.DataFrame(data)

### Log transform
df['Log_Income'] = np.log(df['Income'])

print('Log Transformed Feature:\n', df)
```

* **分箱**：将连续特征转换为分类箱，以捕获非线性关系并减少异常值的影响。

示例：

```python
### Sample dataset
data = {'Age': [25, 30, 35, 40, 45, 50, 55, 60, 65, 70]}
df = pd.DataFrame(data)

### Binning
df['Age_Bin'] = pd.cut(df['Age'], bins=[20, 30, 40, 50, 60, 70], labels=['20-30', '30-40', '40-50', '50-60', '60-70'])

print('Binned Feature:\n', df)
```

## 2. 特征转换

转换特征涉及修改现有特征以改善其表示并使其更适合机器学习模型。

* **缩放**：归一化或标准化特征以确保它们处于相同的尺度。

示例：

```python
from sklearn.preprocessing import MinMaxScaler, StandardScaler

### Sample dataset
data = {'Height': [1.75, 1.8, 1.65, 1.9], 'Weight': [72, 85, 60, 78]}
df = pd.DataFrame(data)

### Normalize data
normalizer = MinMaxScaler()
df_normalized = pd.DataFrame(normalizer.fit_transform(df), columns=df.columns)

### Standardize data
scaler = StandardScaler()
df_standardized = pd.DataFrame(scaler.fit_transform(df), columns=df.columns)

print('Normalized Data:\n', df_normalized)
print('Standardized Data:\n', df_standardized)
```

* **编码分类变量**：使用独热编码或标签编码等技术将分类变量转换为数值格式。

示例：

```python
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

### Sample dataset with categorical variables
data = {'Color': ['Red', 'Blue', 'Green', 'Blue', 'Red']}
df = pd.DataFrame(data)

### Label encoding
label_encoder = LabelEncoder()
df['Color_Label'] = label_encoder.fit_transform(df['Color'])

### One-hot encoding
one_hot_encoder = OneHotEncoder()
df_one_hot = pd.DataFrame(one_hot_encoder.fit_transform(df[['Color']]).toarray(), columns=one_hot_encoder.categories_[0])

print('Label Encoded Data:\n', df)
print('One-Hot Encoded Data:\n', df_one_hot)
```

## 3. 特征选择

特征选择涉及识别对模型预测能力贡献最大的最相关特征。这有助于降低数据的维度、提高模型性能并防止过拟合。

* **过滤方法**：使用统计技术独立评估每个特征的相关性。常用技术包括相关性分析和卡方检验。

示例：

```python
from sklearn.datasets import load_iris
from sklearn.feature_selection import SelectKBest, chi2

### Load dataset
data = load_iris()
X, y = data.data, data.target

### Select top 2 features using chi-squared test
selector = SelectKBest(score_func=chi2, k=2)
X_new = selector.fit_transform(X, y)

print('Selected Features:\n', X_new)
```

* **包装方法**：使用机器学习模型通过使用不同特征子集多次训练模型来评估每个特征的重要性。常用技术包括递归特征消除和前向选择。

示例：

```python
from sklearn.feature_selection import RFE
from sklearn.linear_model import LogisticRegression

### Load dataset
data = load_iris()
X, y = data.data, data.target

### Recursive feature elimination
model = LogisticRegression()
selector = RFE(model, n_features_to_select=2)
X_new = selector.fit_transform(X, y)

print('Selected Features:\n', X_new)
```

* **嵌入方法**：将特征选择集成到模型训练过程中。常用技术包括正则化方法，如`Lasso`和`Ridge`回归。

示例：

```python
from sklearn.linear_model import Lasso

### Load dataset
data = load_iris()
X, y = data.data, data.target

### Lasso for feature selection
```

# 第五章：探索性数据分析

## 描述性统计

描述性统计涉及对数据集的主要特征进行定量总结和描述。它提供了对数据集中趋势、离散程度和分布形态的洞察，有助于理解潜在模式并为后续分析提供信息。关键的描述性统计量包括集中趋势度量、离散程度度量和分布形态。

### 1. 集中趋势度量

集中趋势度量提供一个单一值，代表数据集的中心或典型值。

* **均值**：所有数据点的平均值。通过将所有值相加然后除以值的数量来计算。

示例：

```python
import numpy as np

# 示例数据
data = [1, 2, 3, 4, 5]
mean = np.mean(data)
print('Mean:', mean)
```

* **中位数**：数据集排序后的中间值。如果数据集有偶数个观测值，则中位数是两个中间值的平均值。

示例：

```python
# 示例数据
data = [1, 2, 3, 4, 5]
median = np.median(data)
print('Median:', median)
```

* **众数**：数据集中出现频率最高的值。一个数据集可能有一个众数、多个众数，或者根本没有众数。

示例：

```python
from scipy import stats

# 示例数据
data = [1, 2, 2, 3, 4, 5, 5, 5]
mode = stats.mode(data)
print('Mode:', mode.mode[0])
```

### 2. 离散程度度量

离散程度度量描述数据点围绕中心值的分布范围或变异性。

* **极差**：数据集中最大值与最小值之间的差值。

示例：

```python
# 示例数据
data = [1, 2, 3, 4, 5]
data_range = np.ptp(data)
print('Range:', data_range)
```

* **方差**：每个数据点与均值之差的平方的平均值。它提供了数据点偏离均值的程度的度量。

示例：

```python
# 示例数据
data = [1, 2, 3, 4, 5]
variance = np.var(data)
print('Variance:', variance)
```

* **标准差**：方差的平方根。它提供了每个数据点与均值之间平均距离的度量。

示例：

```python
# 示例数据
data = [1, 2, 3, 4, 5]
std_dev = np.std(data)
print('Standard Deviation:', std_dev)
```

* **四分位距 (IQR)**：第一四分位数（第 25 百分位数）与第三四分位数（第 75 百分位数）之间的范围。它衡量了中间 50%数据的分布范围。

示例：

```python
# 示例数据
data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Q1 = np.percentile(data, 25)
Q3 = np.percentile(data, 75)
IQR = Q3 - Q1
print('Interquartile Range (IQR):', IQR)
```

### 3. 分布形态

分布形态描述了数据分布的对称性和峰度。

* **偏度**：衡量数据分布的不对称性。正偏度表示分布右侧的尾部较长，而负偏度表示左侧的尾部较长。

示例：

```python
# 示例数据
data = [1, 2, 3, 4, 5, 6, 7, 8, 20]
skewness = stats.skew(data)
print('Skewness:', skewness)
```

* **峰度**：衡量数据分布的峰度。高峰度表示分布具有厚尾和尖峰，而低峰度表示分布具有轻尾和平缓的峰。

示例：

```python
# 示例数据
data = [1, 2, 3, 4, 5, 6, 7, 8, 20]
kurtosis = stats.kurtosis(data)
print('Kurtosis:', kurtosis)
```

### 4. 汇总统计

快速总结数据集主要描述性统计量的一种方法是使用 Pandas 中的`describe`方法，它提供了数据集中趋势、离散程度和分布形态的摘要。

示例：

```python
import pandas as pd

#### 示例数据集
data = {'Age': [25, 30, 35, 40, 45, 50, 55, 60]}
df = pd.DataFrame(data)

#### 汇总统计
summary = df.describe()
print('Summary Statistics:\n', summary)
```

## 数据可视化技术

数据可视化是探索和理解数据的强大工具。它使你能够看到原始数据中可能不明显的模式、趋势和关系。有效的可视化可以清晰简洁地传达洞察，使数据驱动的决策更容易。以下是一些常见的数据可视化技术以及如何使用 Python 实现它们。

### 1. 直方图

直方图通过将数据划分为区间并计算每个区间内的观测值数量来显示单个数值变量的分布。它们有助于理解数据的频率分布。

示例：

```python
import matplotlib.pyplot as plt

### 示例数据
data = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4, 5, 5, 5, 5, 5]

#### 创建直方图
plt.hist(data, bins=5, edgecolor='black')
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.title('Histogram of Data')
plt.show()
```

### 2. 箱线图

箱线图（或箱须图）基于五个汇总统计量显示数据集的分布：最小值、第一四分位数 (Q1)、中位数、第三四分位数 (Q3) 和最大值。它们有助于识别异常值并理解数据的分布范围和偏度。

示例：

```python
### 示例数据
data = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4, 5, 5, 5, 5, 5, 20]

#### 创建箱线图
plt.boxplot(data)
plt.ylabel('Value')
plt.title('Box Plot of Data')
plt.show()
```

### 3. 散点图

散点图通过绘制单个数据点来显示两个数值变量之间的关系。它们有助于识别变量之间的相关性和模式。

示例：

```python
### 示例数据
x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
y = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]

#### 创建散点图
plt.scatter(x, y)
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.title('Scatter Plot of X vs. Y')
plt.show()
```

### 4. 折线图

折线图显示由线连接的数据点，适用于显示随时间变化的趋势或连续数据。

示例：

```python
### 示例数据
x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
y = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]

#### 创建折线图
plt.plot(x, y, marker='o')
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.title('Line Plot of X vs. Y')
plt.show()
```

### 5. 条形图

条形图使用矩形条显示分类数据，每个条代表一个类别的频率或值。它们有助于比较不同的类别。

示例：

```python
### 示例数据
categories = ['A', 'B', 'C', 'D']
values = [10, 20, 15, 5]

#### 创建条形图
plt.bar(categories, values)
plt.xlabel('Category')
plt.ylabel('Value')
plt.title('Bar Chart of Categories')
plt.show()
```

### 6. 热力图

热力图以矩阵格式表示数据，其中值由颜色表示。它们有助于可视化值的强度并识别数据矩阵中的模式。

示例：

```python
import seaborn as sns

### 示例数据
data = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

#### 创建热力图
sns.heatmap(data, annot=True, cmap='coolwarm')
plt.title('Heatmap of Data')
plt.show()
```

### 7. 成对图

成对图显示数据集中数值特征之间的成对关系。它们有助于理解多个变量之间的交互作用。

示例：

```python
import seaborn as sns
import pandas as pd

#### 示例数据集
data = {'Feature1': [1, 2, 3, 4, 5], 'Feature2': [2, 3, 5, 7, 11], 'Feature3': [1, 4, 9, 16, 25]}
df = pd.DataFrame(data)

#### 创建成对图
sns.pairplot(df)
plt.show()
```

### 8. 相关矩阵

相关矩阵显示多个变量之间的相关系数，有助于识别它们之间的关系。

示例：
