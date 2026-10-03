

# 熊猫 2022 年完成数据科学教程

> 原文：<https://pub.towardsai.net/pandas-complete-tutorial-for-data-science-in-2022-685a4c6df347?source=collection_archive---------1----------------------->

## [编程](https://towardsai.net/p/category/programming)

## 熊猫初级到高级指南

![](img/b4d68195f7710a0d0aa328b93479f14a.png)

照片由[拉格斯技术人员](https://unsplash.com/@heylagostechie?utm_source=medium&utm_medium=referral)在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上拍摄

Pandas 是数据科学家、数据分析和机器学习工程师中最受欢迎的 python 框架之一。这个框架是数据加载、预处理和分析的基本工具。

> 在学习熊猫之前，你必须了解什么是数据帧？数据框是一种二维数据结构，类似于 2d 数组，或者类似于具有行和列的表。

对于本文，我使用我的虚拟在线商店数据集，它位于我的 [Kaggle](https://www.kaggle.com/mountboy/online-store-customer-data) 帐户和 [GitHub](https://github.com/norochalise/pandas-tutorial-article-2022/blob/main/dataset/online_store_customer_data.csv) 中。你可以从这两个网站下载。还有，我会在我的 GitHub 账号上给你提供所有这些练习笔记本，你可以随意使用。

在开始这篇文章之前，这里是我们涉及的主题。

## 目录

1.  设置

2.  加载不同的数据格式

3.  数据预处理

4.  内存管理

5.  数据分析

6.  数据可视化

7.  最终想法

8.  参考

*随时查看本教程的*[*GitHub*](https://github.com/norochalise/pandas-tutorial-article-2022)*repo。*

## 1.设置

## 导入

在继续学习熊猫之前，我们首先需要安装并导入它们。如果你在你的本地机器上安装了 [Anaconda 发行版](https://www.anaconda.com/)或者使用 [Google Colab](https://research.google.com/colaboratory) 那么熊猫就已经可以在那里使用了，否则，你可以从[熊猫官方网站](https://pandas.pydata.org/docs/getting_started/install.html)按照这个安装过程。

```
# Importing libraries
import numpy as np
import pandas as pd
```

## 设置显示选项

熊猫显示选项的默认设置有列和行显示的限制。当我们需要显示更多的行或列时，我们可以使用`set_option()`函数来显示大量的行或列。对于这个函数，我们可以设置任意数量的行和列值。

```
# we can set numbers for how many rows and columns will be displayed
pd.set_option('display.min_rows', 10) #default will be 10 
pd.set_option('display.max_columns', 20)
```

## 2.将不同的数据格式加载到熊猫数据框中

熊猫是一个简单的工具，用于读写不同类型的文件格式。使用这些工具，我们可以轻松加载 CSV、Excel、Pdf、JSON、HTML、HDF5、SQL、Google BigQuery 等文件。

这里有一些方法，我会告诉你我们如何使用文件格式最频繁地读写。

## 正在读取 CSV 文件

CSV(逗号分隔文件)是最流行的文件格式。读取这个文件时，我们使用了简单的`read.csv()`函数。

```
# read csv file

df = pd.read_csv('dataset/online_store_customer_data.csv')
df.head(3)
```

![](img/aeb8b256453a11f5c13518ec19d421bf.png)

我们可以添加一些公共参数来调整这个函数。如果我们需要跳过数据框中的一些第一行，那么我们可以使用关键字参数`skiprows`。例如，如果我们想跳过第一行，那么我们使用`skiprows=2`。类似地，如果我们不想持续 2 行，那么我们可以简单地使用`skipfooter=2`。如果我们不想加载列标题，那么我们可以使用`header=None`。

```
# Loading csv file with skip first 2 rows without header
df_csv = pd.read_csv('dataset/online_store_customer_data.csv', skiprows=2, header=None)
df_csv.head(3)
```

![](img/186408f236baa42f06297bc2efd5abe9.png)

## 从 URL 读取 CSV 文件

对于读取 CSV 文件形式的 URL，可以直接传递链接。

```
# Read csv file from url
url="[https://raw.githubusercontent.com/norochalise/pandas-tutorial-article-2022/main/dataset/online_store_customer_data.csv](https://raw.githubusercontent.com/norochalise/pandas-tutorial-article-2022/main/dataset/online_store_customer_data.csv)"
df_url = pd.read_csv(url)
df_url.head(3) 
```

![](img/aeb8b256453a11f5c13518ec19d421bf.png)

## 写入 CSV 文件

当您想要将数据帧保存在 CSV 文件中时，您可以简单地使用`to.csv()`功能。您还需要传递文件名，它将保存该文件。

```
# saving df_url dataframe to csv file
df_url.to_csv('dataset/csv_from_url.csv')
df_url.to_csv('dataset/demo_text.txt')
```

## 读取文本文件

读取一个纯文本文件，我们可以使用`read_csv()`这个函数。在这个函数中，你需要传递 `*.txt*`文件名。

```
# read plain text file
df_txt = pd.read_csv("dataset/demo_text.txt")
```

## 读取 Excel 文件

要读取一个 Excel 文件，我们应该使用`read_excel()`pandas 包的功能。如果我们有多个工作表名称，那么我们可以用这个函数传递工作表名称参数。

```
# read excel file
df_excel = pd.read_excel('dataset/excel_file.xlsx', sheet_name='Sheet1')
df_excel
```

![](img/9bcd00ee69e4751fb2af419ecbd879ba.png)

## 编写 Excel 文件

我们可以将数据框保存为与 CSV 文件相同的 excel 文件。可以使用带有文件名和位置的`to_excel()`功能。

```
# save dataframe to the excel file
df_url.to_csv('demo.xlsx')
```

## 3.数据预处理

数据预处理是将原始数据加工成干净数据的过程。这是数据科学最关键的部分。在这一节中，我们将首先浏览数据，然后删除不需要的列，删除重复项，处理丢失的数据等。在这一步之后，我们从原始数据中获得干净的数据。

## 3.1 数据探索

## 从数据框中检索行。

加载数据后，我们做的第一件事是查看我们的数据。为此，我们使用`head()`和`tail()`功能。head 函数将显示第一行，tail 函数将显示最后一行。默认情况下，它显示 5 行。假设我们想显示前 3 行和后 6 行。我们可以这样做。

```
# display first 3 rows
df.head(3)
```

![](img/aeb8b256453a11f5c13518ec19d421bf.png)

```
# display last 6 rows
df.tail(6)
```

![](img/72b77465870b3d3bb25af131df018b96.png)

## 从数据框中检索样本行。

如果我们想要显示样本数据，那么我们可以使用`sample()`一个具有期望行数的函数。它将显示所需的随机行数。如果我们想要取 7 个样本，我们需要在`sample(7)`函数中传递 7 个。

```
# Display random 7 sample rows
df.sample(7)
```

![](img/f212faf454a127374a57ae2a99ad3d80.png)

## 检索关于数据框的信息

要显示数据帧信息我们可以使用`info()`的方法。它将显示列数据类型，计算每列的非空值总数及其内存空间。

```
df.info()<class 'pandas.core.frame.DataFrame'>
RangeIndex: 2512 entries, 0 to 2511
Data columns (total 11 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Transaction_date  2512 non-null   object 
 1   Transaction_ID    2512 non-null   int64  
 2   Gender            2484 non-null   object 
 3   Age               2470 non-null   float64
 4   Marital_status    2512 non-null   object 
 5   State_names       2512 non-null   object 
 6   Segment           2512 non-null   object 
 7   Employees_status  2486 non-null   object 
 8   Payment_method    2512 non-null   object 
 9   Referal           2357 non-null   float64
 10  Amount_spent      2270 non-null   float64
dtypes: float64(3), int64(1), object(7)
memory usage: 216.0+ KB
```

显示每一列的数据类型我们可以使用`dtypes`属性。我们可以在`dtypes`中添加`value_counts()`方法来显示所有数据类型的值计数。

```
# display datatypes
df.dtypesTransaction_date     object
Transaction_ID        int64
Gender               object
Age                 float64
Marital_status       object
State_names          object
Segment              object
Employees_status     object
Payment_method       object
Referal             float64
Amount_spent        float64
dtype: objectdf.dtypes.value_counts()object     7
float64    3
int64      1
dtype: int64
```

## 显示行数和列数。

为了显示行数和列数，我们使用了`shape`属性。第一个数字和最后一个数字分别显示行数和列数。

```
df.shape(2512, 11)
```

## 显示列名和数据

为了显示数据框的列名，我们使用了`columns`属性。

```
df.columnsIndex(['Transaction_date', 'Transaction_ID', 'Gender', 'Age', 'Marital_status',
       'State_names', 'Segment', 'Employees_status', 'Payment_method',
       'Referal', 'Amount_spent'],
      dtype='object')
```

如果我们想显示单个或多个列的数据，只需用数据框传递列名。为了显示多列数据信息，我们需要传递列名列表。

```
# display Age columns first 3 rows data
df['Age'].head(3)0    19.0
1    49.0
2    63.0
Name: Age, dtype: float64# display first 4 rows of Age, Transaction_date and Gender columns
df[['Age', 'Transaction_date', 'Gender']].head(4)
```

![](img/4309b1f07acf84a72120d54ad650d69e.png)

## 检索一系列行

如果我们想显示特定范围的行，我们可以使用切片。例如，如果我们想得到第 2 到第 6 行，我们可以简单地使用`df[2:7]`。

```
# for display 2nd to 6th rows
df[2:7]

# for display starting to 10th
df[:11]

# for display last two rows
df[-2:]
```

![](img/ca067d67faea6e486e3da46ad8b59ea3.png)

## 3.2 数据清理

探索后，我们的数据集可能需要清理它们，以便更好地分析。数据来自多个来源，因此某些值可能有错误。这就是数据清理变得极其重要的地方。在本节中，我们将删除不需要的列、重命名列、更正适当的数据类型等。

## 删除列名

我们可以使用`drop`函数从数据框中删除不需要的列。别忘了加上`inplace = True`和`axis=1`。它将更改数据框中的值。

```
# Drop unwanted columns
df.drop(['Transaction_ID'], axis=1, inplace=True)
```

## 更改列名

要更改列名，我们可以使用`rename()`函数传递列字典。在字典中，我们将像旧的列名那样传递键，并将值作为新的所需列名。比如现在我们要把`Transaction_date`和`Gender`改成`Date`和`Sex`。

```
# create new df_col dataframe from df.copy() method. 
df_col = df.copy()

# rename columns name
df_col.rename(columns={"Transaction_date": "Date", "Gender": "Sex"}, inplace=True)
df_col.head(3)
```

![](img/761666a0d02bd1b0c675040308d3533b.png)

## 向数据框添加新列

您可以向现有的 pandas 数据框中添加一个新列，只需为新列名赋值即可。例如，以下代码在`df_col`数据帧中创建了名为`new_col`的第三列:

```
# Add a new_col column which value will be amount_spent * 100
df_col['new_col'] = df_col['Amount_spent'] * 100df_col.head(3)
```

![](img/9e8ffca49087d39f3b1efa9ab074f804.png)

## 字符串值更改或替换

我们可以用旧值替换新值，用`.loc()`这个方法借助条件。比如现在我们在性别一栏里把女的改成女的，男的改成男的。

```
df_col.head(3)
```

![](img/9e8ffca49087d39f3b1efa9ab074f804.png)

```
# changing Female to Woman and Male to Man in Sex column.
#first argument in loc function is condition and second one is columns name. 
df_col.loc[df_col.Sex == "Female", 'Sex'] = 'Woman' 
df_col.loc[df_col.Sex == "Male", 'Sex'] = 'Man'df_col.head(3)
```

![](img/386c9662af6a4afbc4275234759af493.png)

现在性别栏的值由女性改为女性，由男性改为男性。

## 数据类型更改

