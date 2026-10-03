
# 列表 8.1

从一个导入语句开始，然后定义了`plot_line()`函数，该函数用于渲染线图。`Matplotlib`的`plot()`函数提供了一个创建线图的直接方法。在这个函数中，我们可视化`x`轴和`y`轴上的趋势。

代码的下一部分初始化了`Python`列表`x`和`y`，然后使用三个字符串调用`plot_line()`，这三个字符串分别是标题、横轴和纵轴的值。图 8.1 显示了在列表 8.1 中启动代码的输出。

![图片](img/python-3-data-visualization-using-chatgpt-f0262-01.jpg)

**图 8.1** 使用`Matplotlib`的线图

## 使用 Matplotlib 的饼图

饼图非常适合显示类别之间的比例数据。`Matplotlib`的饼图函数提供了一个简单的方法来实现这一点。列表 8.2 显示了`ChatGPT`生成的用于使用`Matplotlib`绘制饼图的`pie_chart1.py`的内容。`ChatGPT`的提示如下：

*“请生成用于使用`Matplotlib`绘制饼图的`Python`代码。”*

**列表 8.2: pie_chart1.py**

```py
import matplotlib.pyplot as plt

def plot_pie(labels, sizes, title):
    plt.pie(sizes, labels=labels, autopct='%1.1f%%', startangle=140)
    plt.title(title)
    plt.axis('equal')  # Equal aspect ratio ensures the pie is drawn as a circle.
    plt.show()

# Usage
labels = ['A', 'B', 'C']
sizes = [215, 130, 245]
plot_pie(labels, sizes, 'Sample Pie Chart')
```

列表 8.2 以与列表 8.1 类似的方式开始，除了生成了用于生成饼图的`plot_pie()`函数。列表 8.2 的下一部分初始化`Python`列表的标签和大小，并使用这些列表以及作为饼图标题显示的字符串调用`plot_pie()`函数。图 8.2 显示了通过在列表 8.2 中启动代码生成的饼图。

![图片](img/python-3-data-visualization-using-chatgpt-f0263-01.jpg)

**图 8.2** 使用`Matplotlib`创建的饼图

## 使用 Matplotlib 进行箱线和须线图

箱线图，或箱线图，提供了数据分布的总结，突出了中心趋势、变异性和异常值的存在。它们在比较不同组之间的分布时特别有用。它们可以根据最小值、第一四分位数、中位数、第三四分位数和最大值显示数据的分布。

列表 8.3 显示了`ChatGPT`生成的用于使用`Seaborn`绘制箱线图的`boxplot1.py`的内容。`ChatGPT`的提示如下：

*“请生成用于使用`Matplotlib`绘制箱线图的`Python`代码。”*

**列表 8.3: boxplot1.py**

```py
import matplotlib.pyplot as plt
import seaborn as sns

def plot_box(data, column):
    plt.boxplot(data[column])
    plt.show()

# Usage
data = sns.load_dataset("iris")
plot_box(data, "sepal_length")
```

列表 8.3 包含三个导入语句，随后是生成箱线图的`plot_box()`函数。列表 8.3 的下一部分初始化变量`data`为`Seaborn`内置的`iris`数据集的内容，然后使用`data`和一个指定在绘制箱线图时使用的特征（列）的字符串调用`plot_box()`。图 8.3 显示了通过在列表 8.3 中启动代码生成的箱线图。

![图片](img/python-3-data-visualization-using-chatgpt-f0264-01.jpg)

**图 8.3** 使用`Matplotlib`创建的箱线图

## 使用 Matplotlib 进行时间序列可视化

时间序列数据，其中观察值是在固定时间间隔内进行的，可以使用线图进行可视化。这使分析师能够辨别趋势、模式和异常。

让我们绘制时间序列数据，以了解随时间的变化趋势。列表 8.4 显示了`ChatGPT`生成的用于使用`Matplotlib`绘制时间序列的`time_series.py`的内容。

**列表 8.4: time_series.py**

```py
import matplotlib.pyplot as plt
import pandas as pd

def plot_time_series(dates, values, title):
    plt.figure(figsize=(10, 5))
    plt.plot(dates, values)
    plt.title(title)
    plt.xlabel('Date')
    plt.ylabel('Value')
    plt.tight_layout()
    plt.show()

# Usage
dates = pd.date_range(start="2021-01-01", periods=10, freq='D')
values = [x**1.5 for x in range(10)]
plot_time_series(dates, values, 'Sample Time Series Data')
```

图 8.4 显示了通过在列表 8.10 中启动代码生成的时间序列。

![图片](img/python-3-data-visualization-using-chatgpt-f0265-01.jpg)

**图 8.4** 使用`Matplotlib`创建的时间序列

## 使用 Matplotlib 制作堆叠条形图

堆叠条形图允许在每个类别中表示子组，给人一种在类别中的总大小以及子组分布的感觉。

列表 8.5 显示了`ChatGPT`生成的`stacked_bar_charts.py`的内容，用于使用`Matplotlib`渲染堆叠条形图。

**列表 8.5: stacked_bar_charts.py**

```py
import matplotlib.pyplot as plt
import numpy as np

def plot_stacked_bar(data, labels, categories):
    cum_size = np.zeros(len(categories))

    for i, label in enumerate(labels):
        plt.bar(categories, data[label], bottom=cum_size, label=label)
        cum_size += data[label]

    plt.legend()
    plt.show()

# Usage
data = {
    'A': [10, 15, 20],
    'B': [5, 10, 5]
}
labels = ['A', 'B']
categories = ['Category 1', 'Category 2', 'Category 3']
plot_stacked_bar(data, labels, categories)
```

图 8.5 显示了通过运行列表 8.5 中的代码生成的堆叠条形图。

![图片](img/python-3-data-visualization-using-chatgpt-f0266-01.jpg)

**图 8.5** 使用`Matplotlib`创建的堆叠条形图

## 使用 Matplotlib 制作环形图

饼图的一种变体是环形图。空心中心可以用于额外的注释或只是提供不同的美学。我们可以使用它们在类别之间按比例表示数据，类似于饼图，但具有空心中心。列表 8.6 显示了`ChatGPT`生成的`donut_charts.py`的内容，用于使用`Matplotlib`渲染环形图。

**列表 8.6: donut_charts.py**

```py
import matplotlib.pyplot as plt

def plot_donut_chart(sizes, labels, title, hole_size=0.3):
    fig, ax = plt.subplots()
    ax.pie(sizes, labels=labels, autopct='%1.1f%%', startangle=90, wedgeprops=dict(width=hole_size))
    ax.axis('equal')
    plt.title(title)
    plt.show()

# Usage
labels = ['A', 'B', 'C']
sizes = [215, 130, 245]
plot_donut_chart(sizes, labels, 'Sample Donut Chart')
```

图 8.6 显示了通过运行列表 8.13 中的代码生成的环形图。

![图片](img/python-3-data-visualization-using-chatgpt-f0267-01.jpg)

**图 8.6** 使用`Matplotlib`创建的环形图

## 使用 Matplotlib 制作 3D 表面图

3D 表面图用于可视化具有两个变量的函数。它们可以揭示数据中的复杂模式和关系。列表 8.7 显示了`ChatGPT`生成的`3d_surface.py`的内容，用于使用`mpl_toolkits`渲染 3D 表面。

顺便说一句，如果你遇到`mpl_toolkits`的问题，请阅读以下包含有用信息的帖子：

*[`stackoverflow.com/questions/37661119/python-mpl-toolkits-installation-issue`](https://stackoverflow.com/questions/37661119/python-mpl-toolkits-installation-issue)*

**列表 8.7: 3d_surface.py**

```py
import matplotlib.pyplot as plt
import numpy as np

def plot_3d_surface(x, y, z):
    fig = plt.figure()
    ax = fig.add_subplot(111, projection='3d')
    ax.plot_surface(x, y, z, cmap='viridis')
    plt.show()

# Usage
x = np.linspace(-5, 5, 50)
y = np.linspace(-5, 5, 50)
x, y = np.meshgrid(x, y)
z = np.sin(np.sqrt(x**2 + y**2))
plot_3d_surface(x, y, z)
```

列表 8.7 从两个导入语句开始，接着是`plot_3d_surface()`函数，用于渲染 3D 图。列表 8.7 的下半部分通过`NumPy`函数`linspace()`初始化变量`x`和`y`，该函数将区间划分为一组等大小的子区间。

例如，代码片段`np.linspace(-5, 5, 50)`将区间`[-5,5]`划分为 50 个等间距的点，这意味着有 49 个等宽的区间。你可以通过将 50 替换为 3 来证明这是真的：结果是左端点`-5`，中点，和右端点`5`，这创建了 2（=3-1）个区间。

下一个代码片段使用`NumPy`中的`meshgrid()`函数的结果更新`x`和`y`，之后定义`z`为从原点到点`(x,y)`的距离的正弦函数。尽管后者随着点`(x,y)`远离原点而单调增加，而`z`是那个距离的正弦值，它是一个周期函数：因此，你会看到一个滚动的波浪状效果。

列表 8.7 中的最后一个代码片段使用变量`x`、`y`和`z`中的值调用`plot_3d_surface()`函数。现在运行列表 8.7 中的代码，你将看到图 8.7 中显示的 3D 表面。

![图片](img/python-3-data-visualization-using-chatgpt-f0269-01.jpg)

**图 8.7** 使用`Matplotlib`创建的 3D 表面

## 使用 Matplotlib 的径向图或蜘蛛图

径向图或蜘蛛图用于以二维图表的形式可视化多变量数据，其中包含三个或更多定量变量。每个变量都表示在从图表中心开始的单独轴上。这些图表使我们能够比较多个定量变量。

列表 8.8 展示了`ChatGPT`生成的用于使用`Matplotlib`绘制径向图的`radial_charts.py`的内容。

**列表 8.8: radial_charts.py**

```py
import matplotlib.pyplot as plt
import numpy as np

def plot_spider_chart(values, categories, title):
    angles = np.linspace(0, 2 * np.pi, len(categories), endpoint=False).tolist()
    values += values[:1]
    angles += angles[:1]

    fig, ax = plt.subplots(figsize=(6, 6), subplot_kw=dict(polar=True))
    ax.fill(angles, values, color='blue', alpha=0.25)
    ax.set_yticklabels([])
    # the following snippet causes an error:
    # ax.set_xticks(angles)
    # the following snippet is correct:
    ax.set_xticks(angles[:-1])  # Exclude the last angle since it's cyclic
    ax.set_xticklabels(categories)

    plt.title(title, size=20, color="blue", y=1.1)
    plt.show()

# Usage
categories = ["A", "B", "C", "D"]
values = [50, 30, 60, 40]
plot_spider_chart(values, categories, 'Sample Spider Chart')
```

列表 8.8 从两个导入语句开始，接着是`plot_spider_chart()`函数，该函数用于绘制径向图。列表 8.8 的下一部分初始化了`categories`和`values`变量为两个`Python`列表，然后使用`categories`、`values`和用于图表标题的文本字符串调用`plot_spider_chart()`函数。图 8.8 显示了通过运行列表 8.8 中的代码生成的径向图。

![图片](img/python-3-data-visualization-using-chatgpt-f0270-01.jpg)

**图 8.8** 使用`Matplotlib`创建的径向图

一个额外的细节，这将帮助你调试`ChatGPT`为你生成的代码。让我们看看列表 8.8 中加粗的代码块：

```py
# the following snippet causes an error:
# ax.set_xticks(angles)
# the following snippet is correct:
ax.set_xticks(angles[:-1])  # Exclude the last angle since it's cyclic
```

如果你颠倒两个代码片段的顺序，代码将无法正确工作。以下是请求解决方案所需的与`ChatGPT`的“对话”。

*我：我上传了包含你为我编写的代码的`radial_charts.py`。然而，这段代码导致这个错误：`ValueError`：`FixedLocator`位置的数目（5），通常来自`set_ticks`的调用，与`ticklabels`的数目（4）不匹配。你能提供解决方案吗？*
