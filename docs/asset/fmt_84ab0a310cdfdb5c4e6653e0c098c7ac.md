
Pay: 807.5

## P.1 Python 基础回顾-1

- 7. 编写一个函数，该函数接受一个数字成绩作为输入参数，并返回与该数字成绩对应的字母等级。多次运行程序并观察输出。

```python
#7: 编写一个函数，该函数接受一个数字成绩作为输入参数，并返回与该数字成绩对应的字母等级

grade=float(input("enter the grade:"))

if grade >= 90 and grade<100:
    print("A")
elif grade >=80 and grade<90:
    print("B")
elif grade >=70 and grade<80:
    print("C")
elif grade >= 65 and grade<70:
    print("D")
else:
    print("Failing grade")

enter the grade:88
B
```

- 8. 使用之前的 `sum` 函数，并将其放在 f-string 格式化运算符内，通过更改输入参数来改变求和结果。首先使用 `1, 2`，然后使用 `10, 20`。你应该会看到使用 f-string 格式化而无需更改格式语句就能得到不同的打印输出。

```python
#8: 使用之前的 sum 函数，并将其放在 f-string 格式化运算符内，通过更改输入参数来改变求和结果。首先使用 1, 2，然后使用 10, 20。你应该

num1 =1,2
sum(num1)
3
f"{sum(num1)}"
'3'

#8:
num2 =10,20
sum(num2)
30
f"{sum(num2)}"
'30'
```

- 9. 重写程序，提示用户输入一个数字列表，并在用户输入“done”后打印出数字的最大值和最小值。编写程序将用户输入的数字存储在列表中，并在循环完成后使用 `max()` 和 `min()` 函数计算最大值和最小值。

```python
#9: 重写程序，提示用户输入一个数字列表，并在用户输入“done”后打印出数字的最大值和最小值

lst=[]
while True:
    numbers=input('Enter the Input : ')
    if numbers == 'done':
        break
    else:
        lst.append(numbers)

print(lst)
print('The maximum number of list is ',max(lst))
print('The minimum number of list is ',min(lst))

Enter the Input : 30
Enter the Input : 56
Enter the Input : 33
Enter the Input : 77
Enter the Input : done
['30', '56', '33', '77']
The maximum number of list is 77
The minimum number of list is 30
```

### P.2 Python 基础回顾-2

本节提供了一些更复杂的 Python 编程，具有一定程度的难度，可用于解决更复杂的问题，这些问题是通过编写 Python 算法来解决的。

- 1. 设计一个名为 `Stock` 的类来表示一家公司的股票，该类包含：
  - 一个名为 `symbol` 的私有字符串数据字段，用于存储股票代码。
  - 一个名为 `name` 的私有字符串数据字段，用于存储股票名称。
  - 一个名为 `previousClosingPrice` 的私有浮点数数据字段，用于存储前一天的股票价格。
  - 一个名为 `currentPrice` 的私有浮点数据字段，用于存储当前时间的股票价格。
  - 一个构造函数，用于创建具有指定代码、名称、前一价格和当前价格的股票。
  - 一个获取股票名称的 get 方法。
  - 一个获取股票代码的 get 方法。
  - 用于获取/设置股票前一价格的 get 和 set 方法。
  - 用于获取/设置股票当前价格的 get 和 set 方法。
  - 一个名为 `getChangePercent()` 的方法，返回从 `previousClosingPrice` 到 `currentPrice` 的变化百分比。

```python
class Stock:
    # 构造一个股票对象
    def __init__(self, name, symbol, previousPrice, currentPrice):
        self.name = name
        self.__symbol = symbol
        self.__previousPrice = previousPrice
```

### P.3 Python 基础复习-3

本次 Python 复习需要用到 Pandas、Numpy 和 Matplotlib 库。

1. 使用棒球薪水数据集，通过 Pandas 的 `read_csv()` 加载数据集。

```python
#加载数据
data = read_csv(dir_path + filename)
data.head(5)

#检查变量类型以及行数和列数
data.shapes
data.dtypes
data.info()

#### 移除第0列或列标签为 'Unnamed:' 的列
data1 = data.drop(['Unnamed: 0'], axis = 1)
```

2. 移除所有包含文本数据（字符串）的列，例如 League。

```python
#删除包含文本数据的列
data1=data.drop(baseball.columns[[14, 15, 20]], axis=1)
print(data1)
```

3. 计算数据集的描述性统计量

```python
#### 描述性统计：均值、最大值、最小值、计数、25%分位数、50%分位数、75%分位数
data1.describe()

#### 相关性热力图，注意所有预测变量/特征之间以及每个预测变量之间的相关性
plt.figure() # 新图表
corMat = data1.corr(method='pearson')
print(corMat)

#### 将相关矩阵绘制为热力图
sns.heatmap(corMat, square=True)
plt.yticks(rotation=0)
plt.xticks(rotation=90)
plt.title("使用热力图的相关性矩阵")
plt.show()
```

4. 将薪水作为输出数据（Y），其余列作为输入数据（X）

##### 多元线性回归

要在 Python 中进行回归分析，你需要导入以下两个库：

```python
from sklearn.linear_model import LinearRegression
from sklearn import linear_model
```

我们需要如下定义 `y`（响应变量）和 `X`（自变量）：

```python
X = data1[['Assists', 'Errors', 'PutOuts', 'CWalks', 'CRBI', 'CRuns', 'CHmRun', 'CHits', 'CAtBat', 'Years', 'RBI', 'Runs', 'Hits', 'AtBat']]
y = data1['Salary']
```

```python
regr = linear_model.LinearRegression()
regr.fit(X, y)
print(regr.coef)
```

```python
from statsmodels.formula.api import ols

#拟合过程
model=ols('y~x',data=baseball_new).fit()
```

```python
model.summary()
```

OLS 回归结果

| 因变量: | y | R-squared: | 0.506 |
| 模型: | OLS | 调整后 R-squared: | 0.478 |
| 方法: | 最小二乘法 | F-statistic: | 18.14 |
| 日期: | Sat, 10 Oct 2020 | Prob (F-statistic): | 1.12e-30 |
| 时间: | 16:34:40 | Log-Likelihood: | -1887.3 |
| 观测值数量: | 263 | AIC: | 3805. |
| 残差自由度: | 248 | BIC: | 3858. |
| 模型自由度: | 14 | | |
| 协方差类型: | nonrobust | | |

| | 系数 | 标准误 | t | P>|t| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| 截距 | 133.7865 | 85.172 | 1.571 | 0.118 | -33.967 | 301.540 |
| x[0] | 0.4167 | 0.226 | 1.846 | 0.066 | -0.028 | 0.861 |
| x[1] | -3.9887 | 4.492 | -0.888 | 0.375 | -12.836 | 4.858 |
| x[2] | 0.3187 | 0.079 | 4.016 | 0.000 | 0.162 | 0.475 |
| x[3] | -0.1163 | 0.268 | -0.435 | 0.664 | -0.643 | 0.411 |
| x[4] | 0.6812 | 0.653 | 1.043 | 0.298 | -0.605 | 1.968 |
| x[5] | 1.0531 | 0.722 | 1.459 | 0.146 | -0.368 | 2.475 |
| x[6] | 0.1185 | 1.487 | 0.080 | 0.937 | -2.810 | 3.047 |
| x[7] | 0.5286 | 0.662 | 0.799 | 0.425 | -0.775 | 1.832 |
| x[8] | -0.2837 | 0.135 | -2.094 | 0.037 | -0.550 | -0.017 |
| x[9] | -2.2397 | 12.688 | -0.177 | 0.860 | -27.230 | 22.751 |
| x[10] | 0.6469 | 1.704 | 0.380 | 0.705 | -2.709 | 4.003 |
| x[11] | 1.8599 | 2.551 | 0.729 | 0.467 | -3.164 | 6.883 |
| x[12] | 5.5730 | 2.225 | 2.505 | 0.013 | 1.191 | 9.955 |
| x[13] | -1.5772 | 0.620 | -2.543 | 0.012 | -2.798 | -0.356 |

---

2. 使用 Python 资源中关于描述性统计的程序，熟悉描述性统计的计算方法，并观察 `pima-indians-diabetes.data.csv` 的结果（基本上运行给定的程序，确保它们能运行，并且你可以加载数据）。然后使用 `boston.csv` 数据集回答以下问题：

i. 使用 Pandas 的 `read_csv` 函数加载 `Boston.csv` 数据。

```python
boston=pd.read_csv('/Users/farahiiiiii/Downloads/boston.csv',header=0)
```

ii. 识别 Boston 数据的列标签。（由于它们是缩写，请使用 Google 查明其含义。）

属性信息：

1. `CRIM`：城镇人均犯罪率
2. `ZN`：住宅用地中超过 25,000 平方英尺的地块所占比例。
3. `INDUS`：城镇非零售商业用地比例
4. `CHAS`：查尔斯河虚拟变量（= 1 如果地块与河流接壤；= 0 否则）
5. `NOX`：一氧化氮浓度（千万分之一）
6. `RM`：每栋住宅的平均房间数
7. `AGE`：1940年之前建造的自住单位比例
8. `DIS`：到波士顿五个就业中心的加权距离
9. `RAD`：径向公路可达性指数
10. `TAX`：每 10,000 美元的全额财产税率
11. `PTRATIO`：城镇师生比
12. `B`：`1000(Bk-0.63)²`，其中 `Bk` 是城镇黑人比例
13. `LSTAT`：低收入人群比例
14. `MEDV`：自住房屋的中位数价值（单位：千美元）

iii. 评估数据集的描述性统计量，并比较每列/特征的均值和标准差。

```python
#数据摘要
boston.describe()
```

| | Unnamed: 0 | crim | zn | indus | chas | nox | rm | age | dis | rad | tax | ptratio |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 计数 | 506.000000 | 506.000000 | 506.000000 | 506.000000 | 506.000000 | 506.000000 | 506.000000 | 506.000000 | 506.000000 | 506.000000 | 506.000000 | 506.000000 |
| 均值 | 253.500000 | 3.613524 | 11.363636 | 11.136779 | 0.069170 | 0.554695 | 6.284634 | 68.574901 | 3.795043 | 9.549407 | 408.237154 | 18.455534 |
| 标准差 | 146.213884 | 8.601545 | 23.322453 | 6.860353 | 0.253994 | 0.115876 | 0.702617 | 28.14861 | 2.105710 | 8.707259 | 168.537116 | 2.164946 |
| 最小值 | 1.000000 | 0.006320 | 0.000000 | 0.460000 | 0.000000 | 0.385000 | 3.561000 | 2.900000 | 1.129600 | 1.000000 | 187.000000 | 12.600000 |
| 25% | 127.250000 | 0.082045 | 0.000000 | 5.190000 | 0.000000 | 0.449000 | 5.885500 | 45.025000 | 2.100175 | 4.000000 | 279.000000 | 17.400000 |
| 50% | 253.500000 | 0.256510 | 0.000000 | 9.690000 | 0.000000 | 0.538000 | 6.208500 | 77.500000 | 3.207450 | 5.000000 | 330.000000 | 19.050000 |
| 75% | 379.750000 | 3.677082 | 12.500000 | 18.100000 | 0.000000 | 0.624000 | 6.623500 | 94.075000 | 5.188425 | 24.000000 | 666.000000 | 20.200000 |
| 最大值 | 506.000000 | 88.976200 | 100.000000 | 27.740000 | 1.000000 | 0.871000 | 8.780000 | 100.000000 | 12.126500 | 24.000000 | 711.000000 | 22.000000 |

```python
#均值
boston.mean()
```

```
Unnamed: 0    253.500000
crim            3.613524
zn             11.363636
indus          11.136779
chas            0.069170
nox             0.554695
rm              6.284634
age            68.574901
dis             3.795043
rad             9.549407
tax           408.237154
ptratio        18.455534
black         356.674032
lstat          12.653063
medv           22.532806
dtype: float64
```

```python
corr_matrix = boston.corr()
plt.figure(figsize=(12,8))
sns.heatmap(corr_matrix,
            annot=True,
            linewidths=0.5,
            fmt='.2f',
            cmap='Blues');
```

iv. 绘制每个特征的直方图，并评论分布情况以及我们是否应该对数据进行任何预处理。

为每个变量绘图：

```python
hist1 = boston.dropna(subset=['crim'])
plt.figure(figsize=(8,8))
sns.distplot(hist1['crim'], kde=False)
```

```python
hist1 = boston.dropna(subset=['indus'])
plt.figure(figsize=(8,8))
sns.distplot(hist1['indus'], kde=False)
```

所有变量的直方图：

```python
boston.hist()
```
