
# 输出：

![输出图片](img/img-f11.11.html)

**图 11.11** 代码清单 11.7 的输出

关于 `category_encoders` 库不同变体的更多信息，可以在以下文档页面找到：[`contrib.scikit-learn.org/category_encoders`](http://contrib.scikit-learn.org/category_encoders)。

## 数值特征

即使是数值特征，如果它们仍然被编辑，也可能是一个优势。数值可以来自多种来源，例如用户访问计数、传感器测量值，或来自人员或对象的地理位置。

在处理这些值时，我们训练数据集的数值特征的大小和分布至关重要。然而，特征工程不仅涉及我们的输入变量，编辑目标变量 ![内联图片](img/equ-0395.png) 也可能带来优势。

我们将向您介绍两种方法：分箱和特征缩放。分箱意味着将数值转换为类别。现在你可能想知道为什么要这样做。到目前为止，我们一直在讨论将分类特征转换为数值。

然而，有些例子表明，精确的值过于精确。假设我们正在处理一个涉及人们购买行为的经济问题。那么，年龄特征是一个基本要素，但过于精确。在这里，我们宁愿将其划分为与收入大致相关的年龄组。

另一个例子是用户访问或对音乐、书籍、电影等的评分。机器人或用户的异常行为可能导致数值相差几个数量级。代码清单 11.8 中的以下示例展示了如何在这种情况下使用分箱。

```python
import numpy as np
import matplotlib.pyplot as plt

# 生成 150 个介于 0 到 99 之间的随机年龄值
counter = np.random.randint(0,100,150)

# 将数值分配到箱中，间隔为 10（即 0-9, 10-19 等）
np.floor_divide(counter,10)

# 以图形方式输出
plt.hist(counter, bins=10)
plt.ylabel('频率')
plt.xlabel('年龄范围')
plt.show()

# 显示前 10 个值
print(counter[:10]) 
```

```
# 输出：
[65 85  0 41 44 85 51 18 50 43] 
```

**代码清单 11.8** 使用固定范围长度对年龄进行分箱

![输出图片](img/img-f11.12.html)

**图 11.12** 代码清单 11.8 的输出

大型数据集也可能在数字范围中存在间隙，因此有许多箱没有任何内容。然而，目标应该是获得元素数量均匀的箱。在这种情况下，最好使用分位数分箱。当使用固定范围长度的箱限进行分箱时，你使用的是输入值数值范围的固定划分，而分位数分箱则基于出现频率。使用 10 部分分箱（百分位数分箱）的工作方式是，第一个箱汇总所有出现数据的前 10%，第二个箱汇总接下来的 10%，依此类推。根据代码清单 11.9，第一个百分位数的界限在 0.99 到 998.2 之间，第二个百分位数的界限在 998.2 到 2315.0 之间，依此类推。

```python
import pandas as pd
# 生成任意数字
rand_elems = np.random.randint(0,10000,100)

# pandas 函数 qcut 帮助我们确定百分位数界限
perc_limits = pd.qcut(rand_elems, 10)
perc_limits 
```

```
# 输出：
[(5835.0, 6820.3], (998.2, 2315.0], (6820.3, 7949.4], (998.2, 2315.0], (5835.0, 6820.3], ..., (5835.0, 6820.3], (7949.4, 8530.6], (998.2, 2315.0], (8530.6, 9358.0], (5099.0, 5835.0]]
Length: 100
Categories (10, interval[float64]): [(0.999, 998.2] < (998.2, 2315.0] < (2315.0, 3483.6] < (3483.6, 4222.2] ... (5835.0, 6820.3] < (6820.3, 7949.4] < (7949.4, 8530.6] < (8530.6, 9358.0]] 
```

**代码清单 11.9** 分位数分箱

但是，如果数值相差几个数量级该怎么办？这里使用了固定范围长度的对数分箱（参见清单 11.10），其中数字组由 10 的幂（或任意整数的任意幂）决定：0–9、10–99、100–999、1000–9999，依此类推。

```python
import numpy as np
import matplotlib.pyplot as plt

# Generate 150 numbers with large numerical differences that are supposed to 
# simulate web accesses
webaccesses = np.random.randint(0,1000000,150)

# Output of the logarithmic binning, in which the limits of the bins 
# are logarithms of 10
plt.hist(webaccesses,bins=np.logspace(np.log10(0.1),np.log10(1000000.0),50))
plt.gca().set_xscale("log")
plt.ylabel('Frequency')
plt.xlabel('Web accesses')
plt.show()

print(webaccesses[:10]) 
```

```
# Output:
[3671012 2205678 9276288 3960628 8983584 4708590 7067269 9354739 6834788
 6917483] 
```

**清单 11.10** 对数分箱

![图像输出](img/img-f11.13.html)

**图 11.13** 清单 11.10 的图像输出

图 11.13 中直方图的形状很容易解释：我们随机选择的网页访问数字是使用 `np.random.randint` 函数生成的。在我们的示例中，这会生成在数字范围 0 到 1000000 上均匀分布的随机数。然而，由于对数分箱的箱边界变得越来越大（0–9、10–99、100–999 等），甚至是指数级增长，因此每个箱包含的值越来越多。网页访问数字越大，进入箱的值就越多，这就在右侧形成了更大的箱。

现在让我们看看缩放。某些特征的值范围是有限的，例如体温、体重、经度和纬度。像决策树这样的模型对特征的值范围不敏感，但神经网络对此反应非常强烈。特征缩放（也称为特征归一化）允许将原始数据转换到特定的值范围，通常是 0 到 1 之间的值范围，如图 11.14 所示。

[![在 [0,1] 值范围内缩放的示意图](bilderklein/klein11_014.png)](img-f11.14.html)

**图 11.14** 在 [0,1] 值范围内缩放的示意图

缩放值 ![inline image](img/equ-0396.png) 的最简单方法是 min-max 缩放，其中所有数据的最小值通过以下公式映射到 ![inline image](img/equ-0397.png)，最大值映射到 ![inline image](img/equ-0398.png)：

![formula](img/equ-0399.png)

此公式用于所有元素 ![inline image](img/equ-0400.png)，其中 ![inline image](img/equ-0401.png)。

然而，缺点是，在存在极端最小值或最大值（在统计学中也称为异常值）的情况下，数据会被压缩到一个非常小的值范围内，从而减少了差异。你可以通过不使用最小值或最大值，而是使用 95% 分位数限制来防止这种情况。所有小于下分位数值的值都映射到 0；所有大于上分位数值的值都映射到 1。

另一种缩放选项是方差缩放，使用以下公式执行：

![formula](img/equ-0402.png)

以这种方式转换的特征，其均值为 0，方差为 1。

当然，已经有执行这些缩放的函数。我们首先引入一个随机向量 `rand_elems`，然后相应地重塑它，如清单 11.11 所示。

```python
from sklearn.preprocessing import scale, minmax_scale
import matplotlib.pyplot as plt
import numpy as np

rand_elems = np.random.randint(0,10000,100).astype(np.float64)

x_minmax_sc = minmax_scale(rand_elems)
x_var_sc = scale(rand_elems,with_mean=True, with_std=True) 
```

**清单 11.11** 使用 sklearn 进行 Min-Max 和方差缩放

## 时间特征

包含时间信息的特征可能非常繁琐。一方面，你需要考虑时区，例如，对于网站的用户访问数据。然而，你必须记住，重要的往往不是绝对时间，而是其在一天中的位置。

为此使用了时间分箱，其中时间信息被划分为每日时段，如表 11.2 所示。

| 一天中的时间（小时） | 类别 ID | 类别描述 |
| --- | --- | --- |
| [5, 8] | 1 | 清晨 |
| [8, 11] | 2 | 上午 |
| [11, 14] | 3 | 中午 |
| [14, 19] | 4 | 下午 |
| 19, 22) | 5 | 晚上 |
| [22, 24) 和 [0, 5) | 6 | 夜间 |

**表 11.2** 一天中时间的时间分箱

当然，你也可以使用更大的分箱周期，例如日历周、月、季度或年。

不直接使用时间值本身，而是使用到某些事件的距离也可能很有用。在确定消费行为时，假期开始、圣诞节和重大体育赛事之间的时间，或者发薪日的时间，比时间特征本身更重要。

## 空间特征

提供位置信息的特征可能非常有用。想想在一小时内相距很远的两个地方使用信用卡的情况，由于不可能的高速旅行，这是欺诈检测的一个重要指标。基于空间距离识别对游客有吸引力的地方也能提供有价值的信息。

在某些数据集中，位置描述以地址形式提供，当然不能直接用于任何机器学习项目。使用 Python 库 `geopy` 可以轻松转换为经纬度。这个库需要单独安装，如清单 11.12 所示。

```python
# Import the correct library
from geopy.geocoders import Nominatim

# Use of the Nominatim geocoder for OpenStreetMap data
# Nominatim needs a user_agent, 
# which can have any name
geolocator = Nominatim(user_agent="My application")

# Enter the written address
location = geolocator.geocode("Rheinwerkallee 4, 52227 Bonn")
print("Address:", location.address)
print("LatLon:", location.latitude, location.longitude) 
```

```
# Output:
Address Rheinwerkallee, Ramersdorf, Bonn-Beuel, Bonn, Regierungsbezirk Köln, North Rhine-Westphalia, 53227, Germany
Longitude and latitude: 50.7172803 7.1538127 
```

**清单 11.12** 将地址转换为经纬度

## 目标特征

到目前为止，我们一直在讨论特征，即输入向量 ![inline image](img/formel-11_10.png) 的所有值。然而，讨论的方法也可以影响目标向量 ![inline image](img/formel-11_11.png)，并以相同的方式应用。

## 特征提取

很难预测原始数据来自哪里，但本质上它来自以下来源：

- 数据库
- 文本文件
- 图像数据
- 音频数据

特征提取是指将原始数据转换为输入向量 ![inline image](img/formel-11_12.png) 的方法。关于这个主题本身就可以写一本单独的书，因此我们将专注于基本要素。

### 数据库

自然，大量数据存储在数据库中。对于关系型数据库，有一种用于定义、编辑和查询数据的标准化语言。这种称为结构化查询语言（SQL）的数据库语言基于关系代数，其结构相对简单，并基于英语口语。

## SQL

存在一个由国际标准化组织（ISO）和国际电工委员会（IEC）联合委员会在各国标准化机构参与下制定的国际标准。尽管大多数数据库都支持 SQL，但已经发展出一些略有不同的方言，这些方言通常无法覆盖整个语言范围。

关系型数据库本质上由相互关联的表组成；也就是说，它们彼此之间存在关系。这些表和关系可以在实体关系（ER）图中可视化，这在数据库领域很常见（参见图 11.15）。

![一个“简单”的 ER 图](img/img-f11.15.html)

**图 11.15** 一个“简单”的 ER 图

#### 实体关系图

ER 图是表示或建模逻辑数据库关系的一种方式。实体（对象）和关系（关系）在数据库中实现为表。在图 11.15 中，实体显示为矩形，关系显示为菱形。

图 11.15 中的 ER 图表示展示了一个小型零售公司订单系统数据库的数据模型。橙色框代表表。蓝色菱形和连接线代表表之间的关系。

这个数据模型当然是高度简化的，因为生产系统通常具有更复杂的数据模型。但即使这个简单的例子也表明，由于表的二维特性，创建数据库结构很快就会变得复杂。

然而，机器学习任务的训练数据必须以机器学习就绪的数据集形式提供，即单个表的形式。将 SQL 数据库转换为表的过程称为数据扁平化。图 11.16 展示了一个示例。

随着大数据的出现，越来越多的非关系型数据库（NoSQL）得以确立。这个名字意味着还有其他面向特定类型 NoSQL 数据库的访问语言。

![数据库的数据扁平化](img/img-f11.16.html)

**图 11.16** 数据库的数据扁平化

#### 大数据与 NoSQL

大数据通常用作对具有快速可用性和高数据类型多样性的高数据量技术的统称。传统的数据库系统无法处理数据量或数据的快速增长。NoSQL 数据库的一个特点是其简单的可扩展性。

在表 11.3 中，我们将一些典型的 SQL 查询与 NoSQL 查询语言进行了比较。

| SQL | NoSQL |
| --- | --- |
| `SELECT firstname, age FROM user` | `db.user.find({}, {firstname:1, age:2})` |
| `SELECT * FROM user WHERE age=25` | `db.user.find({age:25})` |
| `SELECT * FROM user WHERE age=30 ORDER BY firstname` | `db.user.find({age:30}).sort({firstname:1})` |

**表 11.3** SQL 与 NoSQL 查询示例

NoSQL 数据库灵活的数据模型常被引为相对于关系型数据库的优势。因此，目标是将复杂结构中可用的数据扁平化。为此，我们经常需要创建复杂的 SQL 查询来提供输入向量的数据，即我们的特征。

### 文本数据

为了使用神经网络分析文本，必须以某种方式将文本转换为向量。可以说，这些文本是预先进行预处理的。此预处理包括以下要素：

- 清洗
- 移除
- 词干提取、切分
- 分词

清理文本的方法有很多。通常，整个文本被转换为小写，数字和标点符号被移除，甚至使用语法检查器来纠正单词。这里很难给出一些通用的建议，因为这部分在很大程度上取决于要执行的具体任务。

我们将通过一个例子来研究这些不同的步骤。为此，我们使用一个名为 `nltk` 的 Python 库，如清单 11.13 所示。我们不再需要向您展示如何安装此库，但安装后您需要下载一些 `nltk` 数据。这些是文本语料库、语法等。

```python
import nltk

# nltk with GUI selection
nltk.download()

# nltk with direct download of popular text bodies
nltk.download("popular") 
```

**清单 11.13** 下载“nltk”数据的命令

不带参数的 `nltk.download()` 函数会打开一个交互式窗口（参见图 11.17）。在那里，您可以看到此库中所有可用的包，手动选择它们，然后单击“下载”按钮。更简单的方法当然是执行 `nltk.download('popular')` 命令来下载一些基础数据和模型。

![交互式“nltk”下载窗口](img/img-f11.17.html)

**图 11.17** 交互式“nltk”下载窗口

在第一步中，我们现在将输入文本分成各个部分，如清单 11.14 所示。
