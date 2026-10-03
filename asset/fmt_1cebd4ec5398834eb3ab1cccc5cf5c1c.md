
# 清单 4.26 至 4.33：Pandas 数据框操作详解

## 使用 Pandas 数据框进行数据操作 (1)

清单 4.26 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的硬编码季度信息。通常，这些硬编码值会被来自其他来源（如 CSV 文件）的数据所取代，因此请将此代码示例视为一种简单的方式，用以说明 Pandas 数据框中可用的一些功能。

变量 `df` 是一个基于 `summary` 变量中数据的 Pandas 数据框。三个 `print` 语句分别显示了季度、每个季度的成本和每个季度的收入。

清单 4.26 的输出如下：

```
Entire Dataset:
  Cost Quarter  Revenue
0  23500      Q1    40000
1  34000      Q2    60000
2  57000      Q3    50000
3  32000      Q4    30000
Quarter:
0    Q1
1    Q2
2    Q3
3    Q4
Name: Quarter, dtype: object
Cost:
0    23500
1    34000
2    57000
3    32000
Name: Cost, dtype: int64
Revenue:
0    40000
1    60000
2    50000
3    30000
Name: Revenue, dtype: int64
```

## 使用 Pandas 数据框进行数据操作 (2)

在本节中，让我们假设我们有一个两人公司，按季度跟踪收入和支出，我们想计算每个季度的利润/亏损，以及总的利润/亏损。

清单 4.27 展示了 `pandas_quarterly_df2.py` 的内容，该示例演示了如何定义一个包含收入相关值的 Pandas 数据框。

**清单 4.27：`pandas_quarterly_df2.py`**

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [23500, 34000, 57000, 32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)
print("First Dataset:\n",df)

df['Total'] = df.sum(axis=1)
print("Second Dataset:\n",df)
```

清单 4.27 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的季度信息。变量 `df` 是一个基于 `summary` 变量中数据的 Pandas 数据框。三个 `print` 语句分别显示了季度、每个季度的成本和每个季度的收入。清单 4.27 的输出如下：

```
First Dataset:
   Cost Quarter  Revenue
0 -23500      Q1    40000
1 -34000      Q2    60000
2 -57000      Q3    50000
3 -32000      Q4    30000
Second Dataset:
   Cost Quarter  Revenue  Total
0 -23500      Q1    40000  16500
1 -34000      Q2    60000  26000
2 -57000      Q3    50000  -7000
3 -32000      Q4    30000  -2000
```

## 使用 Pandas 数据框进行数据操作 (3)

让我们从与上一节相同的假设开始：我们有一个两人公司，按季度跟踪收入和支出，我们想计算每个季度的利润/亏损，以及总的利润/亏损。此外，我们还想计算列总计和行总计。

清单 4.28 展示了 `pandas_quarterly_df3.py` 的内容，该示例演示了如何定义一个包含收入相关值的 Pandas 数据框。

**清单 4.28：`pandas_quarterly_df3.py`**

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [-23500, -34000, -57000, -32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)
print("First Dataset:\n",df)

df['Total'] = df.sum(axis=1)
df.loc['Sum'] = df.sum()
print("Second Dataset:\n",df)

# or df.loc['avg'] / 3
#df.loc['avg'] = df[:3].mean()
#print("Third Dataset:\n",df)
```

清单 4.28 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的季度信息。变量 `df` 是一个基于 `summary` 变量中数据的 Pandas 数据框。三个 `print` 语句分别显示了季度、每个季度的成本和每个季度的收入。清单 4.28 的输出如下：

```
First Dataset:
    Cost Quarter  Revenue
0 -23500      Q1    40000
1 -34000      Q2    60000
2 -57000      Q3    50000
3 -32000      Q4    30000
Second Dataset:
    Cost Quarter  Revenue  Total
0 -23500      Q1    40000  16500
1 -34000      Q2    60000  26000
2 -57000      Q3    50000  -7000
3 -32000      Q4    30000  -2000
Sum -146500 Q1Q2Q3Q4  180000  33500
```

## Pandas 数据框与 CSV 文件

前面几个章节中的代码示例在 Python 脚本中包含了硬编码的数据。然而，从 CSV 文件中读取数据也非常常见。你可以使用 Python 的 `csv.reader()` 函数、NumPy 的 `loadtxt()` 函数，或者本节所示的 Pandas 函数 `read_csv()` 来读取 CSV 文件的内容。

清单 4.29 展示了 `weather_data.py` 的内容，该示例演示了如何读取 CSV 文件，使用该 CSV 文件的内容初始化一个 Pandas 数据框，并显示 Pandas 数据框中数据的各种子集。

**清单 4.29：`weather_data.py`**

```python
import pandas as pd

df = pd.read_csv("weather-data.csv")

print(df)
print(df.shape)   # rows, columns
print(df.head())  # df.head(3)
print(df.tail())
print(df[1:3])
print(df.columns)
print(type(df['day']))
print(df[['day','temperature']])
print(df['temperature'].max())
```

清单 4.29 调用 Pandas 的 `read_csv()` 函数来读取 CSV 文件 `weather-data.csv` 的内容，随后是一系列 Python `print()` 语句，用于显示 CSV 文件的各个部分。清单 4.29 的输出如下：

```
day,temperature,windspeed,event
7/1/2018,42,16,Rain
7/2/2018,45,3,Sunny
7/3/2018,78,12,Snow
7/4/2018,74,9,Snow
7/5/2018,42,24,Rain
7/6/2018,51,32,Sunny
```

在某些情况下，你可能需要应用布尔条件逻辑来“过滤掉”一些数据行，这是基于应用于列值的条件判断。

清单 4.30 展示了 CSV 文件 `people.csv` 的内容，清单 4.31 展示了 `people_pandas.py` 的内容，该文件演示了如何定义一个读取 CSV 文件并操作数据的 Pandas DataFrame。

**清单 4.30：`people.csv`**

```
fname,lname,age,gender,country
john,smith,30,m,usa
jane,smith,31,f,france
jack,jones,32,f,france
dave,stone,33,f,france
sara,stein,34,f,france
eddy,bower,35,f,france
```

**清单 4.31：`people_pandas.py`**

```
import pandas as pd

df = pd.read_csv('people.csv')
df.info()
print('fname:')
print(df['fname'])
print('________________')
print('age over 33:')
print(df['age'] > 33)
print('________________')
print('age over 33:')
myfilter = df['age'] > 33
print(df[myfilter])
```

清单 4.31 用 CSV 文件 `people.csv` 的内容填充了 Pandas DataFrame `df`。清单 4.31 的下一部分显示了 `df` 的结构，接着是所有人的名字。清单 4.31 的下一部分显示了一个包含六行的表格列表，其中包含 `True` 或 `False`，具体取决于一个人的年龄是大于 33 岁还是最多 33 岁。

清单 4.31 的最后部分显示了一个包含两行的表格列表，其中包含所有年龄超过 33 岁的人的详细信息。清单 4.31 的输出如下：

```
myfilter = df['age'] > 33
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 5 columns):
fname        6 non-null object
lname        6 non-null object
age          6 non-null int64
gender       6 non-null object
country      6 non-null object
dtypes: int64(1), object(4)
memory usage: 320.0+ bytes
fname:
0    john
1    jane
2    jack
3    dave
4    sara
5    eddy
Name: fname, dtype: object

age over 33:
0    False
1    False
2    False
3    False
4     True
5     True
Name: age, dtype: bool

age over 33:
  fname  lname  age gender country
4  sara  stein   34      f  france
5  eddy  bower   35      m  france
```

## Pandas DataFrames 与 Excel 电子表格

清单 4.32 展示了 `people_xlsx.py` 的内容，该文件演示了如何从 Excel 电子表格读取数据并使用该数据创建一个 Pandas DataFrame。

**清单 4.32：`people_xlsx.py`**

```
import pandas as pd

df = pd.read_excel("people.xlsx")
print("Contents of Excel spreadsheet:")
print(df)
```

清单 4.32 很直接：Pandas DataFrame `df` 通过 Pandas 函数 `read_excel()` 用电子表格 `people.xlsx`（其内容与 `people.csv` 相同）的内容初始化。清单 4.32 的输出如下：

```
  fname  lname  age gender country
0  john  smith   30      m     usa
1  jane  smith   31      f  france
2  jack  jones   32      f  france
3  dave  stone   33      f  france
4  sara  stein   34      f  france
5  eddy  bower   35      m  france
```

## 在 DataFrames 中选择、添加和删除列

本节包含一些简短的代码块，演示如何在 DataFrame 上执行类似于 Python 字典的操作。例如，获取、设置和删除列的语法与类似的 Python 字典操作相同，如下所示：

```
df = pd.DataFrame.from_dict(dict([('A',[1,2,3]), ('B',[4,5,6])]),
                          orient='index', columns=['one', 'two', 'three'])

print(df)
```

上述代码片段的输出如下：

```
   one  two  three
A    1    2      3
B    4    5      6
```

现在看看对 DataFrame `df` 内容执行的以下操作序列：

```
df['three'] = df['one'] * df['two']
df['flag'] = df['one'] > 2
print(df)
```

上述代码块的输出如下：

```
   one  two  three   flag
a  1.0  1.0    1.0  False
b  2.0  2.0    4.0  False
c  3.0  3.0    9.0   True
d  NaN  4.0    NaN  False
```

列可以像 Python 字典一样被删除或弹出，如下代码片段所示：

```
del df['two']
three = df.pop('three')
print(df)
```

上述代码块的输出如下：

```
   one   flag
a  1.0  False
b  2.0  False
c  3.0   True
d  NaN  False
```

当插入一个标量值时，它自然会传播以填充整个列：

```
df['foo'] = 'bar'
print(df)
```

上述代码片段的输出如下：

```
   one  flag  foo
a  1.0  False  bar
b  2.0  False  bar
c  3.0   True  bar
d  NaN  False  bar
```

当插入一个与 DataFrame 索引不同的 Series 时，它将被“调整”以匹配 DataFrame 的索引：

```
df['one_trunc'] = df['one'][:2]
print(df)
```

上述代码片段的输出如下：

```
   one  flag  foo  one_trunc
a  1.0  False  bar        1.0
b  2.0  False  bar        2.0
c  3.0   True  bar        NaN
d  NaN  False  bar        NaN
```

你可以插入原始的 ndarray，但它们的长度必须与 DataFrame 索引的长度匹配。

## Pandas DataFrames 与散点图

清单 4.33 展示了 `pandas_scatter_df.py` 的内容，该文件演示了如何从 Pandas DataFrame 生成散点图。

**清单 4.33：`pandas_scatter_df.py`**

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from pandas import read_csv
from pandas.plotting import scatter_matrix

myarray = np.array([[10,30,20], [50,40,60],[1000,2000,3000]])

rownames = ['apples', 'oranges', 'beer']
colnames = ['January', 'February', 'March']

mydf = pd.DataFrame(myarray, index=rownames,
    columns=colnames)

print(mydf)
print(mydf.describe())

scatter_matrix(mydf)
plt.show()
```

清单 4.33 以各种导入语句开始，接着是 NumPy 数组 `myarray` 的定义。接下来，变量 `myarray` 和 `colnames` 分别用行和列的值初始化。清单 4.33 的下一部分初始化了 Pandas DataFrame `mydf`，以便在输出中为行和列添加标签，如下所示：
