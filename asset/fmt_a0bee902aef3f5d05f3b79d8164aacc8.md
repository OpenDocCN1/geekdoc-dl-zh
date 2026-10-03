
# 计算均值

```python
mean = df['Age'].mean()
```

# 计算中位数

```python
median = df['Age'].median()
```

# 计算众数

```python
mode = df['Age'].mode().iloc[0]
```

# 计算标准差

```python
std = df['Age'].std()
```

# 计算最小值

```python
minimum = df['Age'].min()
```

# 计算最大值

```python
maximum = df.Age.max()
```

```python
print(f" Mean of Age : {mean}")
print(f" Median of Age : {median}")
print(f" Mode of Age : {mode}")
print(f" Standard deviation of Age : {std:.2f}")
print(f" Maximum of Age : {maximum}")
print(f" Menimum of Age : {minimum}")
```

输出结果：

```text
Mean of Age : 46.636
Median of Age : 47.0
Mode of Age : 47.0
Standard deviation of Age : 18.02
Maximum of Age : 78.0
Menimum of Age : 15.0
```

在 `pandas` 中，我们可以显示不同数字列的相关性。为此，我们可以使用 `.corr()` 功能。

```python
# 计算相关性
df.corr()
```

![](img/4d9d99b4f44f7057380486ce6e5c854b.png)

## 5.2 用于数据分析的基本内置函数

在 `pandas` 中，有非常多有用的基本函数可用于数据分析。在本节中，我们将探索一些最常用的函数。

### 类别列中唯一值的数量

为了显示所有唯一值的总和，我们使用 `nunique()` 函数并指定所需列名。例如，在 `State_names` 列中显示总的唯一值，我们使用此函数：

```python
# 显示 State_names 列中有多少唯一值
df['State_names'].nunique()
```

输出结果：

```text
50
```

### 显示所有唯一值

为了显示所有唯一值，我们使用带有所需列名的 `unique()` 函数。

```python
# 显示 State_names 列的唯一值
df['State_names'].unique()
```

输出结果：

```text
array(['Kansas', 'Illinois', 'New Mexico', 'Virginia', 'Connecticut',
       'Hawaii', 'Florida', 'Vermont', 'California', 'Colorado', 'Iowa',
       'South Carolina', 'New York', 'Maine', 'Maryland', 'Missouri',
       'North Dakota', 'Ohio', 'Nebraska', 'Montana', 'Indiana',
       'Wisconsin', 'Alabama', 'Arkansas', 'Pennsylvania',
       'New Hampshire', 'Washington', 'Texas', 'Kentucky',
       'Massachusetts', 'Wyoming', 'Louisiana', 'North Carolina',
       'Rhode Island', 'West Virginia', 'Tennessee', 'Oregon', 'Alaska',
       'Oklahoma', 'Nevada', 'New Jersey', 'Michigan', 'Utah', 'Arizona',
       'South Dakota', 'Georgia', 'Idaho', 'Mississippi', 'Minnesota',
       'Delaware'], dtype=object)
```

### 唯一值的计数

为了显示唯一值计数，我们使用 `value_counts()` 方法。此函数将显示唯一的值，以及每个值出现的次数。例如，如果我们想知道 `Gender` 列中每个唯一值的频率，那么我们使用下面的方法。

```python
df['Gender'].value_counts()
```

输出结果：

```text
Female     1351
Male       1121
Unknown      28
Name: Gender, dtype: int64
```

如果我们想用出现的百分比而不是数字来显示，我们可以在 `value_counts()` 函数中使用 `normalize=True` 参数。

```python
# 计算每个类别的百分比
df['Gender'].value_counts(normalize=True)
```

输出结果：

```text
Female     0.5404
Male       0.4484
Unknown    0.0112
Name: Gender, dtype: float64
```

```python
df['State_names'].value_counts().sort_values(ascending = False).head(20)
```

输出结果：

```text
Illinois         67
Georgia          64
Massachusetts    63
Maine            62
Kentucky         59
Minnesota        59
Delaware         56
Missouri         56
New York         55
New Mexico       55
Arkansas         55
California       55
Arizona          55
Nevada           55
Vermont          54
New Jersey       53
Oregon           53
Florida          53
West Virginia    53
Washington       52
Name: State_names, dtype: int64
```

### 排序值

如果我们想按特定的列对数据帧进行排序，我们需要使用 `sort_values()` 方法。我们可以使用升序或降序排序。默认情况下，它按升序排列。如果我们想使用降序，那么我们只需要在 `sort_values()` 函数中传递 `ascending=False` 参数。

```python
# 按 State_names 排序
df.sort_values(by=['State_names']).head(3)
```

![](img/87396d79a64a7ab29fde5f74f3b4c691.png)

按照 `Amount_spent` 升序排列我们的数据帧：

```python
# 按 Amount_spent 升序排序
df.sort_values(by=['Amount_spent']).head(3)
```

![](img/ed7f41d54f6dd87023adb422cf88d66b.png)

按照 `Amount_spent` 降序排列我们的数据帧：

```python
# 按 Amount_spent 降序排序
df.sort_values(by=['Amount_spent'], ascending=False).head(3)
```

![](img/4c8ba59b5fe4b66e7f81bbac2d10da31.png)

或者，我们可以使用 `nlargest()` 和 `nsmallest()` 功能显示所需数字的最大值和最小值。例如，如果我们想要显示 4 个最大的 `Amount_spent` 行，那么我们使用这个：

```python
# nlargest
df.nlargest(4, 'Amount_spent').head(10) # 第一个参数是要显示的行数，第二个参数是列名
```

![](img/7426e06536f4c1323977e0b5f3719efc.png)

对于 3 个最小的 `Amount_spent` 行：

```python
# nsmallest
df.nsmallest(3, 'Age').head(10)
```

![](img/344f5417331af4638669ba4b10b744ae.png)

### 对数据的条件查询

如果我们想要应用单个条件，那么首先我们将给出一个条件，然后我们传递数据帧。例如，如果我们想要显示所有 `Payment_method` 是 `PayPal` 的行，那么我们使用这个：

```python
# 筛选 - 只显示 Paypal 用户
condition = df['Payment_method'] == 'PayPal'
df[condition].head(4)
```

![](img/f600548d1c36b279fde6c6e1c5dfd7a3.png)

我们可以像以前一样应用多个条件查询。例如，如果我们想显示所有居住在纽约的已婚女性，那么我们使用以下代码：

```python
# 首先创建 3 个条件
female_person = df['Gender'] == 'Female'
married_person = df['Marital_status'] == 'Married'
loc_newyork = df['State_names'] == 'New York'

# 将条件应用于数据帧
df[female_person & married_person & loc_newyork].head(4)
```

![](img/1c4c851be7449e63dd2159c5d4dfa203.png)

## 5.3 汇总或分组数据

### 分组依据

在 `pandas` 中，`groupby()` 功能在数据分析部分非常受欢迎。它允许分割和分组数据，应用一个函数，并结合结果。我们可以通过下面的例子来理解这个功能和用法：

**按一列分组：** 例如，如果我们想通过 `Gender` 找到 `Age` 和 `Amount_spent` 的 `maximum` 值，那么我们可以使用这个：

```python
df[['Age', 'Amount_spent']].groupby(df['Gender']).max()
```

![](img/47d456954a625266d3bd91cba30e2d96.png)

通过 `Gender` 找到 `Age` 和 `Amount_spent` 的 `mean`、`count` 和 `max` 值，然后我们可以使用 `agg()` 函数和 `groupby()`。

```python
# 按一列分组
state_gender_res = df[['Age','Gender','Amount_spent']].groupby(['Gender']).agg(['count', 'mean', 'max'])
state_gender_res
```

![](img/8527ed40010f0ade04cd9999cf854eb6.png)

**多列分组：** 通过 `State_names`、`Gender`、`Payment_method` 找到 `Amount_spent` 的总计数、最大值和最小值，然后我们可以在 `groupby()` 函数下传递这些列名，并添加带有 `count`、`mean`、`max` 参数的 `.agg()`。

```python
# 按多列分组
state_gender_res = df[['State_names','Gender','Payment_method','Amount_spent']].groupby([ 'State_names','Gender', 'Payment_method']).agg(['count', 'min', 'max'])
state_gender_res.head(12)
```

![](img/8d86a10c8bc4fe73271849a2e4b11a46.png)

### 交叉制表（交叉标签）

交叉制表（也称为 cross tab）是一种定量分析多个变量之间关系的方法。它也称为列联表。这将有助于理解不同变量之间的相关性。为了创建这个表，`pandas` 有一个内置函数 `crosstab()`。

为了在 `Marital_status` 和 `Payment_method` 列之间创建一个简单的交叉标签，我们只需使用带有两个列名的 `crosstab()`。

```python
pd.crosstab(df.Marital_status, df.Payment_method)
```

![](img/a91f1bcc52df8734a04a33453b97dce3.png)

我们可以通过 `margins` 参数包括小计：

```python
pd.crosstab(df.Marital_status, df.Payment_method, margins=True, margins_name="Total")
```

![](img/ad310c26fab86aaa66219cffa70ac09a.png)

如果我们想要一个显示百分比的表，`normalize=True` 参数会有所帮助：

```python
pd.crosstab(df.Marital_status, df.Payment_method, normalize=True, margins=True, margins_name="Total")
```

![](img/de9c69ed7e541115a4632c47ab2a73de.png)

在这些交叉表功能中，我们可以传递多个列名来分组和分析数据。例如，如果我们想知道 `Marital_status` 如何分配 `Payment_method` 和 `Employees_status`，那么我们将在 `crosstab()` 函数中传递这些列的名称，如下所示。

```python
pd.crosstab(df.Marital_status, [df.Payment_method, df.Employees_status])
```

![](img/7f8ace79747440e7ebf9f06dacde6db0.png)

## 6. 数据可视化

可视化是数据分析的关键。最流行的可视化 Python 包是 `matplotlib` 和 `seaborn`，但有时 `pandas` 对你来说会很方便。`pandas` 也很容易提供一些可视化的图表。对于基础分析部分，会比较实用。在这一节中，我们将探索一些不同类型的使用 `pandas` 的图表。以下是图表类型。

### 6.1 线形图

线形图是所有图形中最简单的。线形图用于跟踪连续时间内的变化，并将信息显示为一系列点。折线图是比较多个变量和可视化单个及多个变量趋势的理想工具。

为了在 `pandas` 中创建一个线图，我们使用 `.plot()` 方法，并传入两列的名称作为参数。例如，我们从一个虚拟数据集创建一个线图。

```python
dict_line = {
    'year': [2016, 2017, 2018, 2019, 2020, 2021],
    'price': [200, 250, 260, 220, 280, 300]
}
df_line = pd.DataFrame(dict_line)

# 在数据帧上使用 plot() 方法
df_line.plot('year', 'price');
```

![](img/7b1d2098f1a128a47e37264215326e40.png)

上面的折线图显示了不同时间的价格。它显示了价格趋势。

### 6.2 条形图

条形图也称为柱状图，显示不同类别项目的定量或定性值。在条形图中，数据以条形图的形式表示。条形的长度或高度用于表示每个项目的定量值。条形图可以水平或垂直绘制。要创建这些图表，请看下面。

**对于水平条形图：**

```python
df['Employees_status'].value_counts().plot(kind='bar');
```

![](img/8e5b601e2b5c8685606c52fd7158c141.png)

**对于垂直条形图：**

```python
df['Employees_status'].value_counts().plot(kind='barh');
```

![](img/4c55112d98b8b1b569189348192eaafd.png)

### 6.3 饼图

饼图也称为圆形图。饼图是一个圆形图形，表示总值及其组成部分。圆的面积代表总值，圆的不同部分代表不同的部分。在该图中，数据以百分比表示。每个组成部分都表示为总值的百分比。

要在 `pandas` 中创建饼图，我们在数据框列或系列中使用 `plot()` 函数中的 `kind='pie'` 参数。

```python
df['Segment'].value_counts().plot(
    kind='pie');
```

![](img/a433f24ed76ff0ddd43ad7c2bfc5d796.png)

### 6.4 箱线图

箱形图也称为箱须图。此图用于显示变量基于其四分位数的分布。箱形图显示一组数据的五个数字的汇总。五位数汇总是最小值、第一个四分位数、中值、第三个四分位数和最大值。识别异常值也很常用。

我们可以用一列或多列来绘制。对于多列，我们需要在 `y` 变量中传递列名作为列表。

```python
df.plot(y=['Amount_spent'], kind='box');
```

![](img/6cef419ee647de69b4090109ae870945.png)
