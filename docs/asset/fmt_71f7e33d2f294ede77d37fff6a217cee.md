
```py
from bs4 import BeautifulSoup

import re
import requests

URL = "https://www.yahoo.com"
page = requests.get(URL)
soup = BeautifulSoup(page.content, 'html.parser')

print("------------------------")
print("page before:")
print(page.text)
print("------------------------")
print()

divs = soup.find('div')
print("------------------------")
print("<div> elements:")
print(divs)
print("------------------------")
print()

tables = soup.find('tables')
print("------------------------")
print("table elements:")
print(tables)
print("------------------------")
print()

#links = soup.find('html/head/links')
links = soup.find('links')
print("------------------------")
print("link elements:")
print(links)
print("------------------------")
print() 
```

列表 4.38 从导入语句开始，然后初始化变量`content`，包含指定 URL 的 HTML 网页内容。在变量`page`中的文本打印后，下一个代码块将变量`divs`填充为网页中的`<div>`元素集合。以类似的方式，接下来的两个代码块显示了网页中的表格和链接元素。现在运行列表 4.38 中的代码，你将看到以下输出：

```py
row_items:
------------------------
page before:
<!DOCTYPE html>
<html id="atomic" lang="en-US" class="atomic   l-out Pos-r https fp fp-default dt-default mini-uh-on uh-topbar-on ltr desktop Desktop bkt201">
<head>
    <meta http-equiv="X-UA-Compatible" content="IE=edge">

    <title>Yahoo | Mail, Weather, Search, Politics, News,
Finance, Sports & Videos</title><meta http-equiv="x
-dns-prefetch-control" content="on"><link rel="dns-
prefetch" href="//s.yimg.com"><link rel="preconnect" 
href="//s.yimg.com"><link rel="dns-prefetch" href="//
search.yahoo.com"><link rel="preconnect" href="//
search.yahoo.com"><link rel="dns-prefetch" 
href="//11.at.atwola.com"><link rel="preconnect" 
href="//11.at.atwola.com"><link rel="dns-prefetch" 
href="//geo.yahoo.com"><link rel="preconnect" href="//
geo.yahoo.com"><link rel="dns-prefetch" href="//
video-api.yql.yahoo.com"><link rel="preconnect" href="//
video-api.yql.yahoo.com">
// detail omitted for brevity
</div>
------------------------

------------------------
table elements:
None
------------------------

------------------------
link elements:
None
------------------------ 
```

这就结束了关于 Beautiful Soup 的简要部分。以下网页包含文档和代码片段，展示了如何使用 Beautiful Soup 的各种功能：

[`beautiful-soup-4.readthedocs.io/en/latest/`](https://beautiful-soup-4.readthedocs.io/en/latest/)

## 总结

本章开始时提供了一些代码示例，展示了如何在 Pandas 中执行数据可视化，例如条形图、面积图和折线图。接下来，你看到了如何编写包含 MySQL 命令的 Python 代码。

接下来，你学习了 XML 文档和 JSON 数据，以及如何在 Pandas DataFrame 中读取此类数据。

此外，你还学习了如何结合 Python 和 SQLite 执行数据库相关操作，例如在 sqlite3 数据库中创建一个表，然后向该表中插入数据。此外，你还看到了如何从该表中选择数据，并将这些数据填充到 Pandas DataFrame 中。

最后，你学习了 Beautiful Soup，以及一些代码示例，展示了如何使用 Beautiful Soup 来解析 HTML 网页。

# 第五章

## MATPLOTLIB AND VISUALIZATION

本章介绍了数据可视化，以及一系列基于 Python 的代码示例，这些示例使用 Matplotlib 来渲染图表和图形。此外，本章还包含结合 Pandas 和 Matplotlib 的可视化代码示例。

本章的第一部分简要介绍了数据可视化，列出了部分数据可视化工具，以及各种可视化类型（条形图、饼图等等）。一些入门信息可以在网上找到：

[`medium.datadriveninvestor.com/dont-beat-the-bush-use-chatgpt-to-visualize-your-data-94cee442cc29`](https://medium.datadriveninvestor.com/dont-beat-the-bush-use-chatgpt-to-visualize-your-data-94cee442cc29)

[`medium.datadriveninvestor.com/stop-wasting-times-to-learn-machine-learning-read-this-instead-5abfab230279`](https://medium.datadriveninvestor.com/stop-wasting-times-to-learn-machine-learning-read-this-instead-5abfab230279)

本章的第一部分简要介绍了 Matplotlib，随后是显示 Matplotlib 中可用颜色的代码示例。

本章的第二部分包含了一系列 Python 代码示例，展示了如何绘制水平线、斜线和平行线。本节还包含了一系列代码示例，展示了如何以多种方式绘制点阵。

本章的第三部分展示了如何在 Matplotlib 中加载图像、显示棋盘图案和绘制三角函数图。第四部分包含了在 Matplotlib 中渲染图表和图形的示例，包括直方图、柱状图、饼图和热图。

最后一部分包含了渲染 3D 图表、财务数据和 sqlite3 数据库数据的代码示例。

### 什么是数据可视化？

*数据可视化*指的是以图形方式呈现数据，例如柱状图、折线图和热图。正如你可能所知，大数据包含大量数据，它利用数据可视化工具来辅助做出更好的决策。

数据可视化是数据分析的一个关键方面，它提供了对潜在模式和关系的直观理解。借助 Matplotlib 和 Seaborn 等工具，Python 已成为制作引人入胜视觉的有效平台。一如既往，关键在于实践和探索。

数据的视觉表示使观众能够快速把握复杂的数据洞察。Python 凭借其丰富的可视化库生态系统，提供了以有意义的方式呈现数据的方法。本章重点介绍使用 Matplotlib 和 Seaborn 等库的各种可视化任务。

Python 是一种多才多艺且功能强大的编程语言，可用于从 Web 开发到数据分析的各种应用。在本章中，我们将探讨使用 Python 解决常见编程任务的解决方案。每个任务都将有详细的解释和解决方案。

高级可视化技术提供了从数据中获得更深层次的洞察和更全面的叙述。像 Matplotlib 和 Seaborn 这样的工具使这些任务更容易实现。虽然这些视觉工具很强大，但确保清晰并避免误述是至关重要的。继续实验和改进你的可视化技能，以讲述更吸引人的数据故事。

在数据可视化的领域，从新手到专家的旅程是通过采用能够从数据中提取和描绘更深层次洞察的高级技术来标记的。在本章中，我们将探讨一些这些高级可视化技术，并了解它们如何应用于各种数据场景。

有效的数据可视化是关于以直观的方式传达复杂的数据叙事。随着我们继续探索，本章将展开更高级的可视化技术，使我们能够以多种有洞察力的方式表示数据。

良好的数据可视化讲述了一个有意义的叙事，关注数据集中包含的有用信息（即，可能包含许多数据点的数据集）。数据可视化的另一个方面是其有效性：它传达数据集中可能存在的趋势有多好？

有许多开源的数据可视化工具可用，其中一些在此列出（还有许多其他工具）：

+   Matplotlib

+   Seaborn

+   Bokeh

+   YellowBrick

+   Tableau

+   D3.js (JavaScript 和 SVG)

如果您尚未这样做，建议在您的计算机上安装以下 Python 库（使用 pip3），以便您可以运行本章中的代码示例：

```py
pip3 install matplotlib
pip3 install seaborn
pip3 install bokeh 
```

#### 数据可视化类型

柱状图、折线图和饼图是常见的展示数据的方式，但还有许多其他类型，其中一些在此列出：

+   2D/3D 面积图

+   柱状图

+   甘特图

+   热图

+   直方图

+   极坐标面积图

+   散点图（2D 或 3D）

+   时间线

在接下来的几节中，Python 代码示例展示了如何通过 Matplotlib 的基本 API 进行可视化。

### 什么是 Matplotlib？

Matplotlib 是一个支持 NumPy、SciPy 以及 wxPython 等工具包的绘图库。Matplotlib 仅支持 Python 3 版本：Python 2 版本的支持仅到 2020 年。Matplotlib 是一个基于 NumPy 数组的跨平台库。

本章中与绘图相关的代码示例使用 pyplot，这是一个提供类似 MATLAB 接口的 Matplotlib 模块。以下是一个使用 pyplot 基于欧拉常数 e 的负幂次绘制平滑曲线的示例：

```py
import matplotlib.pyplot as plt
import numpy as np

a = np.linspace(0, 10, 100)
b = np.exp(-a)
plt.plot(a, b)
plt.show() 
```

请记住，绘制线段的代码示例假设您熟悉平面中（非垂直）线的方程：`y = m*x + b`，其中`m`是斜率，`b`是 y 轴截距。

此外，一些代码示例使用了 NumPy API，如`np.linspace()`、`np.array()`、`np.random.rand()`和`np.ones()`，这些在第三章中有讨论，因此您可以刷新对这些 API 的记忆。

### MATPLOTLIB 风格

列表 5.1 展示了`mpl_styles.py`的内容，该内容说明了如何在 Matplotlib 中绘制饼图。

**列表 5.1: mpl_styles.py**

```py
import matplotlib.pyplot as plt

print("plt.style.available:")
styles = plt.style.available

for style in styles:
  print("style:",style) 
```

列表 5.1 包含一个导入语句，后面跟着变量`styles`，它被初始化为 Matplotlib 中可用的风格集。列表 5.1 的最后部分包含一个循环，该循环遍历`styles`变量中的值。运行列表 5.1 中的代码，您将看到以下输出：

```py
plt.style.available:
style: Solarize_Light2
style: _classic_test_patch
style: bmh
style: classic
style: dark_background
style: fast
style: fivethirtyeight
style: ggplot
style: grayscale
style: seaborn
style: seaborn-bright
style: seaborn-colorblind
style: seaborn-dark
style: seaborn-dark-palette
style: seaborn-darkgrid
style: seaborn-deep
style: seaborn-muted
style: seaborn-notebook
style: seaborn-paper
style: seaborn-pastel
style: seaborn-poster
style: seaborn-talk
style: seaborn-ticks
style: sea born-white
style: seaborn-whitegrid
style: tableau-colorblind10 
```

### 显示属性值

列表 5.2 显示了`mat_attrib_values.py`的内容，该内容显示了 Matplotlib 中对象的属性值（subplot 在本章后面讨论）。

**列表 5.2：mat_attrib_values.py**

```py
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

print("=> attribute values:")
print(plt.getp(fig)) 
```

列表 5.2 包含一个导入语句，随后是`fig`和`ax`变量，它们通过调用`plt`类的`subplots()`方法进行初始化。下一块代码通过调用`plt.getp()`方法打印`fig`的属性值。运行列表 5.2 中的代码，你将看到以下输出：

```py
=> attribute values:
    agg_filter = None
    alpha = None
    animated = False
    axes = [<AxesSubplot:>]
    children = [<matplotlib.patches.Rectangle object at 0x11c34f0... clip_box = None
    clip_on = True
    clip_path = None
    constrained_layout = False
    constrained_layout_pads = (0.04167, 0.04167, 0.02, 0.02)
    contains = None
    default_bbox_extra_artists = [<AxesSubplot:>, <matplotlib.spines.Spine object a... dpi = 100.0
    edgecolor = (1.0, 1.0, 1.0, 1.0)
    facecolor = (1.0, 1.0, 1.0, 1.0)
    figheight = 4.8
    figure = None
    figwidth = 6.4
    frameon = True
    gid = None
    in_layout = True
    label =
    path_effects = []
    picker = None
    rasterized = None
    size_inches = [6.4 4.8]
    sketch_params = None
    snap = None
    tight_layout = False
    transform = IdentityTransform()
    transformed_clip_path_and_affine = (None, None) url = None
    visible = True
    window_extent = TransformedBbox(     Bbox(x0=0.0, y0=0.0, x1=6.4, ... zorder = 0
None 
```

### MATPLOTLIB 中的颜色值

列表 5.3 显示了`mat_colors.py`的内容，该内容显示了 Matplotlib 中可用的颜色。

**列表 5.3：heatmap1.py**
