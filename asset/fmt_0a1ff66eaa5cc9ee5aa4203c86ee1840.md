

# Python 中随机森林的航班价格预测

> 原文：<https://pub.towardsai.net/data-analytics-425e3403bff7?source=collection_archive---------0----------------------->

## [数据分析](https://towardsai.net/p/category/data-analysis)

## 清理、EDA、特征选择和机器学习分类器

![](img/1619a9367f79aeb818d21e9c6052a32e.png)

由[塞巴斯蒂安·格罗乔维奇](https://unsplash.com/@sebastiangrochowicz?utm_source=medium&utm_medium=referral)在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上拍摄的照片

在本文中，我们将考虑一些特征来预测航班的价格，如航空公司、来源、目的地、路线、旅行日期、总停留次数和一些其他信息。

以下是所用数据集的链接：[航班票价预测 MH | Kaggle](https://www.kaggle.com/nikhilmittal/flight-fare-prediction-mh/)

让我们从导入库开始：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
sns.set()
```

**导入数据集：**

1. 使用 `pandas.read_excel` 读取数据，因为数据是 excel 格式的。
2. 检查所有与数据相关的信息，即空值的数量。
3. 如果存在空值，则可以执行以下操作：
   * 在 `sklearn` 中使用插补方法输入数据
   * `fillna()` 方法用于用中心值（即平均值、中值和众数）填充 `nan` 值。
4. 现在使用 `data.describe()` 描述数据。

```
train_data = pd.read_excel("Data_Train.xlsx")
pd.set_option('display.max_columns', None)
train_data.head()
```

![](img/4cc05a963d81e9f21578d53d77d60355.png)

飞行数据。作者的照片

检查数据信息

```
train_data.info()
#output:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 10683 entries, 0 to 10682
Data columns (total 11 columns):
#   Column           Non-Null Count  Dtype
---  ------           --------------  -----
0   Airline          10683 non-null  object
1   Date_of_Journey  10683 non-null  object
2   Source           10683 non-null  object
3   Destination      10683 non-null  object
4   Route            10682 non-null  object
5   Dep_Time         10683 non-null  object
6   Arrival_Time     10683 non-null  object
7   Duration         10683 non-null  object
8   Total_Stops      10682 non-null  object
9   Additional_Info  10683 non-null  object
10  Price            10683 non-null  int64
dtypes: int64(1), object(10)
memory usage: 918.2+ KB
```

检查持续时间的频率：

```
train_data["Duration"].value_counts()
#Output:
2h 50m    550
1h 30m    386
2h 45m    337
2h 55m    337
2h 35m    329
    …
42h 5m     1
28h 30m    1
36h 25m    1
40h 20m    1
30h 25m    1
Name: Duration, Length: 368, dtype: int64
train_data.dropna(inplace = True)
```

查找数据中存在的空值总数：

```
train_data.isnull().sum()
Airline            0
Date_of_Journey    0
Source             0
Destination        0
Route              0
Dep_Time           0
Arrival_Time       0
Duration           0
Total_Stops        0
Additional_Info    0
Price              0
dtype: int64
```

[](/bitcoin-price-prediction-with-rnn-and-lstm-in-python-f912d57c483e) [## 用 Python 实现 RNN 和 LSTM 的比特币价格预测

### 使用深度学习预测比特币价格

pub.towardsai.net](/bitcoin-price-prediction-with-rnn-and-lstm-in-python-f912d57c483e)

## **探索性数据分析**

这是一种通过总结数据的主要特征来分析数据的方法。

从信息来看，`行程日期` 特征是一个对象类型。为了在特性中使用这个列，我们必须将它转换成预测的时间戳。

我们需要 pandas 函数 `to_datetime` 将对象数据类型转换为时间戳类型。

* 分别用 `.dt.day` 和 `.dt.month` 方法从日期中提取日和月。

```
train_data["Journey_day"] = pd.to_datetime(train_data.Date_of_Journey, format="%d/%m/%Y").dt.day
train_data["Journey_month"] =
     pd.to_datetime(train_data["Date_of_Journey"], format = "%d/%m
     /%Y").dt.month
```

我们可以在转换为整数后删除 `date_of_journey` 列。

```
train_data.drop(["Date_of_Journey"], axis = 1, inplace = True)
```

当一架飞机离开登机口时，称为起飞时间。现在从 `Dep_Time` 中提取值，方法与 `Date_of_Journey` 相同。

```
#Extracting Hours
train_data["Dep_hour"] =
          pd.to_datetime(train_data["Dep_Time"]).dt.hour
#Extracting Minutes
train_data["Dep_min"] =
        pd.to_datetime(train_data["Dep_Time"]).dt.minute
#Dropping the extra column features like Dep_Time
train_data.drop(["Dep_Time"], axis = 1, inplace = True)
```

当飞机停在登机口时，那就是到达时间。现在，我们将从 `到达时间` 中提取 `旅程日期`。

```
#Extracting Hours
train_data["Arrival_hour"] = 
           pd.to_datetime(train_data.Arrival_Time).dt.hour
#Extracting Minutes
train_data["Arrival_min"] =
         pd.to_datetime(train_data.Arrival_Time).dt.minute
#Now we can drop Arrival_Time as it is of no use
train_data.drop(["Arrival_Time"], axis = 1, inplace = True)
```

出发时间和到达时间之间的差别是飞机到达目的地所需的时间。现在，`duration` 列将被赋值并转换为一个列表。

```
duration = list(train_data["Duration"])
for i in range(len(duration)):
    #Check if duration contains only hour or mins    
    if len(duration[i].split()) != 2:
        if "h" in duration[i]:
            # Adds 0 minute
            duration[i] = duration[i].strip() + " 0m"   
        else:
            # Adds 0 hour
            duration[i] = "0h " + duration[i]
duration_hours = []
duration_mins = []
for i in range(len(duration)):
    #Extract hours from duration
    duration_hours.append(int(duration[i].split(sep = "h")[0]))
    #Adding duration_hours and duration_mins list to train_data
    #dataframe
    duration_mins.append(int(duration[i].split(sep = "m")[0].split()
                                                             [-1]))
train_data["Duration_hours"] = duration_hours
train_data["Duration_mins"] = duration_mins
#Extracts only minutes from duration
train_data.drop(["Duration"], axis = 1, inplace = True)
```

## **处理分类数据**

有许多方法可以处理分类数据。一些分类数据如下。

1. **名义数据** — 没有任何顺序的数据：在这种情况下使用 `OneHotEncoder`。
2. **顺序数据** — 按顺序排列的数据：在这种情况下使用 `LabelEncoder`。

```
train_data["Airline"].value_counts()
#output:
Jet Airways                          3849
IndiGo                               2053
Air India                            1751
Multiple carriers                    1196
SpiceJet                              818
Vistara                               479
Air Asia                              319
GoAir                                 194
Multiple carriers Premium economy      13
Jet Airways Business                    6
Vistara Premium economy                 3
Trujet                                  1
Name: Airline, dtype: int64
```

从图上我们可以很容易地观察到 `jet_Airways_Business` 的价格最高。除了第一家航空公司之外，所有列功能都具有相同的介质。

```
#Airline vs Price
sns.catplot(y = "Price", x = "Airline", data =
          train_data.sort_values("Price", ascending = False),
                                 kind="boxen",
                                 aspect = 4, height = 8)
plt.show()
```

![](img/39daf2f11e98c037e552ddef566486c5.png)

作者的照片

由于航空公司是名义上的分类数据，我们将执行一次热编码。

```
Airline = train_data[["Airline"]]
Airline = pd.get_dummies(Airline, drop_first= True)
train_data["Source"].value_counts()
#output:
Delhi       4536
Kolkata     2871
Banglore    2197
Mumbai       697
Chennai      381
Name: Source, dtype: int64
#Source vs Price
sns.catplot(y = "Price", x = "Source", 
          data = train_data.sort_values("Price", ascending = False),
          kind="boxen", height = 4, aspect = 3)
plt.show()
```

![](img/20b030cfb26e1218edc255ba974ffaaf.png)

作者的照片

由于源是名义分类数据，我们将执行一次热编码。

```
Source = train_data[["Source"]]
Source = pd.get_dummies(Source, drop_first= True)
train_data["Destination"].value_counts()
#output:
Cochin       4536
Bangalore    2871
Delhi        1265
New Delhi     932
Hyderabad     697
Kolkata       381
Name: Destination, dtype: int64
```

由于目标是名义分类数据，我们将执行一次热编码。

```
Destination = train_data[["Destination"]]
Destination = pd.get_dummies(Destination, drop_first = True)
train_data["Route"]
#output:
0                    BLR → DEL
1        CCU → IXR → BBI → BLR
2        DEL → LKO → BOM → COK
3              CCU → NAG → BLR
4              BLR → NAG → DEL
             ...
10678                CCU → BLR
10679                CCU → BLR
10680                BLR → DEL
10681                BLR → DEL
10682    DEL → GOI → BOM → COK
Name: Route, Length: 10682, dtype: object
```

附加信息包含几乎 80% 的无信息。我们可以看到 `路线` 和 `Total_Stops` 列之间是有关联的，所以去掉其中一个。

```
train_data.drop(["Route", "Additional_Info"],axis=1, inplace = True)
```

我们将对分配有相应键的值进行标签编码。

```
train_data.replace({"non-stop": 0, "1 stop": 1, "2 stops": 2, 
                    "3 stops": 3, "4 stops": 4}, inplace = True)
```

连接数据帧 → 列车数据 + 航空公司 + 来源 + 目的地

```
data_train = pd.concat([train_data, Airline, Source, Destination], axis = 1)
data_train.drop(["Airline", "Source", "Destination"], axis = 1, inplace = True)
data_train.shape
#output:
(10682, 30)
```

