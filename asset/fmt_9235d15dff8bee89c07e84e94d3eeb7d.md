
# 使用 Python 进行数据可视化

## 列表 5.13：散点图

```py
import numpy as np
import matplotlib.pyplot as plt

trX = np.linspace(-1, 1, 101) # Linear space of 101 and [-1,1]

#Create the y function based on the x axis
trY = 2*trX + np.random.randn(*trX.shape)*0.4+0.2

#create figure and scatter plot of the random points
plt.figure()
plt.scatter(trX,trY)

# Draw one line with the line function plt.plot (trX, .2 + 2 * trX)
plt.show()
```

列表 5.13 定义了 NumPy 变量 `trX`，它包含 101 个在 -1 和 1（包含）之间等间隔的数字。变量 `trY` 定义为两部分：第一部分是 `2*trX`，第二部分是基于一维数组 `trX` 长度的随机值。变量 `trY` 是这两部分的总和，从而创建了一个“模糊”的线段。

列表 5.13 的下一部分基于 `trX` 和 `trY` 中的值创建了一个散点图，随后是 Pyplot API 的 `plot()` 函数，它渲染了一条线段。图 5.10 显示了基于列表 5.13 代码的随机点集。

![图像](img/python-3-data-visualization-using-chatgpt-f0172-01.jpg)

**图 5.10** 基于列表 5.13 代码的随机点集

## Matplotlib 中的线段集

列表 5.14 显示了 `line_segments.py` 的内容，该内容说明了如何在 Matplotlib 中绘制一组连接的线段。

**列表 5.14: `line_segments.py`**

```py
import numpy as np
import matplotlib.pyplot as plt

x = [7,11,13,15,17,19,23,29,31,37]

plt.plot(x) # OR: plt.plot(x, 'ro-') or bo
plt.ylabel('Height')
plt.xlabel('Weight')
plt.show()
```

列表 5.14 定义了包含一组硬编码值的数组 `x`。Pyplot API 的 `plot()` 使用变量 `x` 来显示一组连接的线段。图 5.11 显示了运行列表 5.14 中的代码的结果。

![图片](img/python-3-data-visualization-using-chatgpt-f0173-01.jpg)

**图 5.11** 一组连接的线段

## Matplotlib 中绘制多条线

列表 5.15 展示了 `plt_array2.py` 的内容，该文件说明了你可以在 Matplotlib 中轻松绘制多条线。

**列表 5.15: `plt_array2.py`**

```py
import matplotlib.pyplot as plt

x = [7,11,13,15,17,19,23,29,31,37]
data = [[8, 4, 1], [5, 3, 3], [6, 0, 2], [1, 7, 9]]
plt.plot(data, 'd-')
plt.show()
```

列表 5.15 定义了包含一组硬编码值的数组 `data`。Pyplot API 的 `plot()` 使用变量 `data` 来显示一个线段。图 5.12 显示了基于列表 5.15 中的代码的多条线。

![图片](img/python-3-data-visualization-using-chatgpt-f0173-02.jpg)

**图 5.12** Matplotlib 中的多行

## Matplotlib 中的三角函数

你可以像渲染“常规”图一样轻松地显示三角函数的图形。列表 5.16 展示了 `sincos.py` 的内容，该文件说明了如何在 Matplotlib 中绘制正弦函数和余弦函数。

**列表 5.16: `sincos.py`**

```py
import numpy as np
import math

x = np.linspace(0, 2*math.pi, 101)
s = np.sin(x)
c = np.cos(x)

import matplotlib.pyplot as plt
plt.plot (s)
plt.plot (c)
plt.show()
```

列表 5.16 使用 NumPy API 的 `linspace()`、`sin()` 和 `cos()` 分别定义了 NumPy 变量 `x`、`s` 和 `c`。接下来，Pyplot API 的 `plot()` 使用这些变量来显示正弦函数和余弦函数。

图 5.13 展示了基于列表 5.16 中的代码的两个三角函数的图形。

![图片](img/python-3-data-visualization-using-chatgpt-f0174-01.jpg)

**图 5.13** 正弦和余弦三角函数

现在，让我们看看一个由离散数据点组成的简单数据集，这是下一节的主题。

## Matplotlib 中的直方图

列表 5.17 展示了 `histogram1.py` 的内容，该文件说明了如何使用 Matplotlib 绘制直方图。

**列表 5.17: `histogram1.py`**

```py
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5, 6, 7, 4]

plt.hist(x, bins = [1, 2, 3, 4, 5, 6, 7])
plt.title("Histogram")
plt.legend(["bar"])
plt.show()
```

列表 5.17 非常直接：变量 `x` 被初始化为一组数字，随后是一段代码，根据变量 `x` 中的数据绘制直方图。运行列表 5.17 中的代码，你将看到图 5.14 中显示的直方图。

![图片](img/python-3-data-visualization-using-chatgpt-f0175-01.jpg)

**图 5.14** 基于随机值的直方图

## 使用 SQLite3 表中的数据创建直方图

列表 5.18 展示了 `rainfall_hist2.py` 的内容，该文件展示了如何定义一个简单的 SQL 查询，以基于降雨表中的数据创建直方图。

**列表 5.18: `rainfall_hist3.py`**

```py
import sqlite3
import pandas as pd
import matplotlib.pyplot as plt

sql = """
  SELECT
  cast(centimeters/5.00 as int)*5 as cent_floor,
  count(*) as count FROM rainfall
GROUP by 1
ORDER by 1;
"""

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query(sql, con)
con.close()

print("=> Histogram of Rainfall:")
print(df)

#df.hist(column='count', bins=7, grid=False, rwidth=1.0, color='red')
df.hist(column='count', bins=14, grid=False, rwidth=.8, color='red')
plt.show()
```

列表 5.18 以几个导入语句开始，然后初始化变量 `sql`，其中包含一个 SQL 语句，用于从降雨量表中选择数据。列表 5.18 的下一部分初始化变量 `con`，用于访问 `mytools.db` 数据库，然后使用包含在变量 `sql` 中的 SQL 语句的结果填充 Pandas 数据帧 `df`。现在运行列表 5.18 中的代码，你将看到以下输出：

```py
=> Histogram of Rainfall:
   bucket_floor    bucket_name  count
0             0   FROM 0 TO 10     27
1            10  FROM 10 TO 20     14
2            20  FROM 20 TO 30      9
3            30  FROM 30 TO 40      9
4            40  FROM 40 TO 50      3
5            50  FROM 50 TO 60      2
6            60  FROM 60 TO 70      1
```

图 5.15 中显示的直方图是由这些数据创建的。

![图片](img/python-3-data-visualization-using-chatgpt-f0176-01.jpg)

**图 5.15** 基于降雨数据的直方图

## 在 Matplotlib 中绘制条形图

列表 5.19 显示了 `barchart1.py` 的内容，该内容说明了如何在 Matplotlib 中绘制条形图。

**列表 5.19: `barchart1.py`**

```py
import matplotlib.pyplot as plt

x = [3, 1, 3, 12, 2, 4, 4]
y = [3, 2, 1, 4, 5, 6, 7]

plt.bar(x, y)

plt.title("Bar Chart")
plt.legend(["bar"])
plt.show()
```

列表 5.19 包含一个导入语句，然后是初始化为数字列表的变量 `x` 和 `y`。接下来，通过调用 `plt` 类的 `bar()` 方法生成条形图。代码的最后部分设置了条形图的标题和图例，然后显示了条形图。运行列表 5.19 中的代码，你将看到图 5.16 中显示的饼图。

![图片](img/python-3-data-visualization-using-chatgpt-f0177-01.jpg)

**图 5.16** 使用 Matplotlib 绘制的条形图

列表 5.20 显示了 `barchart2.py` 的内容，该内容说明了如何在 Matplotlib 中绘制条形图。

**列表 5.20: `barchart2.py`**

```py
import matplotlib.pyplot as plt

plt.bar([0.25,1.25,2.25,3.25,4.25],
        [50,40,70,80,20],
        label="GDP1",width=.5)
plt.bar([.75,1.75,2.75,3.75,4.75],
        [80,20,20,50,60],
        label="GDP2", color='r',width=.5)

plt.legend()
plt.xlabel('Months')
plt.ylabel('GDP (Billion Euross)')
plt.title('Bar Chart Comparison')
```

列表 5.20 包含一个导入语句，然后定义了两个并排显示的条形图。注意，每个条形图的定义都涉及指定 `x` 和 `y`（即使它们没有明确包含），然后是一个用于标签和宽度参数的值。代码的最后部分设置了图例和水平轴和垂直轴的标签。运行列表 5.20 中的代码，你将看到图 5.17 中所示的条形图。

![图片](img/python-3-data-visualization-using-chatgpt-f0178-01.jpg)

**图 5.17** 由列表 5.20 中的代码生成的两个条形图

## 在 Matplotlib 中绘制饼图

列表 5.21 显示了 `piechart1.py` 的内容，该内容说明了如何在 Matplotlib 中绘制饼图。

**列表 5.21: `piechart1.py`**

```py
import numpy as np

# data to display on plots
x = [1, 2, 3, 4]

# explode the first wedge:
e =(0.1, 0, 0, 0)
plt.pie(x, explode = e)
plt.title("Pie chart")
plt.show()
```

列表 5.21 包含一个导入语句，然后是初始化为数字列表的变量 `x` 和 `e`。`x` 的值用于计算饼图每个“切片”的相对大小，而 `e` 的值表示第一个饼图切片略微“爆炸”（由 `e` 中的值 0.1 表示）。运行列表 5.21 中的代码，你将看到图 5.18 中显示的饼图。

![图片](img/python-3-data-visualization-using-chatgpt-f0179-01.jpg)

**图 5.18** 由列表 5.21 中的代码生成的饼图

## Matplotlib 中的热图

列表 5.22 显示了 `heatmap1.py` 的内容，该内容说明了如何在 Matplotlib 中渲染热图。

**列表 5.22: `heatmap1.py`**

```py
import numpy as np

data = np.random.random((16, 16))
plt.imshow(data, cmap='tab20_r', interpolation='nearest')
plt.show()
```

列表 5.22 包含一个导入语句，接着是变量 `data`，它被初始化为一个 16x16 的随机值矩阵。下一个代码片段渲染热图，最后的代码片段显示热图。运行列表 5.22 中的代码，你将看到图 5.19 中所示的图像。

![图片](img/python-3-data-visualization-using-chatgpt-f0180-01.jpg)

**图 5.19** 由列表 5.22 中的代码生成的热图

## 将图表保存为 PNG 文件

列表 5.23 显示了 `matplot2png.py` 的内容，展示了如何将图形图像保存为 PNG 文件。

**列表 5.23: `matplot2png.py`**

```py
import matplotlib.pyplot as plt
import numpy as np

outfile="graph1.png"

plt.figure()
plt.plot(range(6))

fig, ax = plt.subplots()

ax.plot([2, 3, 4, 5, 5, 6, 6],
        [5, 7, 1, 3, 4, 6 ,8])

ax.plot([1, 2, 3, 4, 5],
        [2, 3, 4, 5, 6])

x = np.linspace(0, 12, 100)
plt.plot(np.sin(x))
plt.plot(np.linspace(-4,4,50))

plt.savefig(outfile, dpi=300)
```

列表 5.23 包含导入语句，接着是变量 `outfile`，它被初始化为要保存到文件系统中的 PNG 文件名。PNG 文件的内容包括一个正弦波和一组线段。运行列表 5.23 中的代码，你将看到图 5.20 中所示的图像。

![图片](img/python-3-data-visualization-using-chatgpt-f0181-01.jpg)

**图 5.20** 使用列表 5.23 中的代码生成的热图

## 使用 SweetViz

SweetViz 是一个开源的 Python 模块，基于五行 Python 代码生成非常详细的可视化，以 HTML 网页的形式呈现。

作为简单的示例，列表 5.24 展示了 `sweetviz1.py` 的内容，该内容生成了 Scikit-learn 中可用的 Iris 数据集的各个方面可视化。

**列表 5.24: `sweetviz1.py`**

```py
import sweetviz as sv
import seaborn as sns

df = sns.load_dataset('iris')
report = sv.analyze(df)
report.show_html()
```

列表 5.24 从两个导入语句开始，接着初始化变量 `df`，使其包含 Iris 数据集的内容。接下来的代码片段初始化变量 `report`，作为调用 SweetViz 中的 `analyze()` 方法的输出结果，随后是一个生成分析结果的 HTML 网页的代码片段。

在命令行中运行代码，你将在同一目录下看到一个名为 `SWEETVIZ_REPORT.html` 的新 HTML 网页。图 5.21 显示了 `SWEETVIZ_REPORT.html` 网页的内容。

![图片](img/python-3-data-visualization-using-chatgpt-f0182-01.jpg)

**图 5.21** 对 Iris 数据集的分析

## 使用 Skimpy

Skimpy 是一个开源的 Python 模块，可以直接从命令行生成数据集的分析：不需要 Python 代码。使用以下命令安装 Skimpy：

```py
pip3 install skimpy
```

运行以下命令来分析泰坦尼克号数据集（或你自己的数据集）并将输出重定向到文本文件（后者是可选的）：

```py
skimpy titanic.csv >titanic_out.txt
```

图 5.22 显示了前面命令生成的输出内容。

![图片](img/python-3-data-visualization-using-chatgpt-f0183-01.jpg)

**图 5.22** 对泰坦尼克号数据集的分析

## Matplotlib 中的 3D 图表
