
# 人类 VS ChatGPT：美容产品广告中的广告语言

> 原文：[Human vs ChatGPT – Language of Advertising in Beauty Products Advertisements](https://annas-archive.org/md5/1e75f52d1c47fee804fa5e861ac2f2e6)
> 译者：[飞龙](https://github.com/wizardforcel)
> 协议：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-cover.jpg)

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-halftitleimg.jpg)

## 前言

本书旨在弥合 Python 编程、机器学习和在数据科学中创新使用 ChatGPT 领域中理论与实践之间的差距。它旨在为那些希望深化对这些快速发展的领域理解和技能的人提供全面指南。

这种动机源于对实用、深入的资源日益增长的需求，这些资源满足学生、数据科学家和希望利用高级技术和工具的人工智能研究人员的需求。随着这些领域在重要性和影响力上的持续增长，熟练地操作数据、理解机器学习算法以及应用人工智能的最新进展变得至关重要。

本书结构旨在促进对几个核心主题的深入理解：

- **Pandas 简介**：我们首先详细介绍 Pandas，这是数据操作和分析的基石 Python 库。本节旨在帮助您掌握数据框并高效地执行复杂的数据清理和准备任务。
- **机器学习分类器**：接下来，我们将探索各种机器学习分类器，为您提供选择和实施适合您项目正确算法的知识。从 kNN 到 SVMs，您将通过实际示例了解每种方法的细节。
- **GPT-4 和线性回归**：当我们探索 GPT-4 的能力时，我们讨论了其在增强传统线性回归分析中的应用。本节展示了 GPT-4 如何以推动传统数据分析边界的方式执行和解释回归。
- **使用 ChatGPT 进行数据可视化**：最后，本书涵盖了 ChatGPT 在数据可视化方面的创新应用。本部分重点介绍 AI 如何将数据转化为引人入胜的视觉故事，使复杂的结果易于理解和访问。它包括材料 AI 应用、GANs 和 DALL-E。

每一章都是基于前几节的知识构建的，确保了连贯和全面的学习体验。为了满足广泛的学习风格，本书包括逐步教程、现实世界应用，以及基于实际示例的理论概念部分。这种方法不仅巩固了理解，还增强了您在实际场景中应用这些技术的能力。

## 本书特色

- **涵盖最新的 Python 库**：您将掌握使用现代数据科学家必需的尖端库的技能。
- **现实世界问题解决**：这本书挑战您将技能应用于真实数据，为您在专业成功方面做好准备。
- **与源代码、数据集和图表配套的文件**：可通过向出版社（需提供购买证明）发送电子邮件至 `info@merclearning.com` 下载。

这本书不仅仅是一个学习工具；它是一本您在职业生涯中会反复查阅的参考书。无论您是希望在学习编程和数据科学方面有一个稳固起步的初学者，还是希望探索 AI 新进展的资深专业人士，"Python 3 和 ChatGPT/GPT-4 机器学习"都是一项宝贵的资产。

我们希望您会发现这本书是一个有价值的资源，它能激发您进一步探索并应用您的知识来解决复杂问题。生成式 AI 的未来既令人兴奋又充满可能性。

O. Campesato

2024 年 4 月

## 第一章 PANDAS 简介

本章向您介绍 Pandas，并提供了一些代码示例，展示了其一些有用的功能。如果您熟悉这些主题，可以快速浏览材料并查看代码示例，以防它们包含您未知的信息。

第一部分简要介绍了 Pandas。本节包含了一些代码示例，展示了 Pandas DataFrame 的一些功能，并对序列进行了简要讨论，这两者都是 Pandas 的主要功能。

本章的第二部分讨论了您可以创建的各种数据框类型，例如数值型和布尔型数据框。此外，我们还讨论了使用 NumPy 函数和随机数创建数据框的示例。

> **注意**：本章中的几个代码示例引用了 NumPy 库来处理数组和生成随机数，您可以从在线文章中学习这些内容。

### 什么是 Pandas？

Pandas 是一个与 NumPy 和 Matplotlib 等其他 Python 库兼容的 Python 库。通过打开命令行并调用以下命令安装 Pandas（适用于 Python 3.x）：

```
pip3 install pandas
```

在许多方面，Pandas 库中 API 的语义类似于电子表格，同时支持 XSL、XML、HTML 和 CSV 文件类型。Pandas 提供了一个名为数据框的数据类型（类似于 Python 字典），具有极其强大的功能。

Pandas 数据框支持多种输入类型，如 `ndarray`、列表、字典或序列。

数据类型序列是另一种管理数据的方式。除了在线搜索更多关于序列的详细信息外，以下文章包含了一个很好的介绍：

[`towardsdatascience.com/20-examples-to-master-pandas-series-bc4c68200324`](https://towardsdatascience.com/20-examples-to-master-pandas-series-bc4c68200324)

### Pandas 选项和设置

您可以更改环境变量的默认值，以下是一个示例：

```
import pandas as pd

display_settings = {
    'max_columns': 8,
    'expand_frame_repr': True, # Wrap to multiple pages
    'max_rows': 20,
    'precision': 3,
    'show_dimensions': True
}

for op, value in display_settings.items():
    pd.set_option("display.{}".format(op), value)
```

如果您想让 Pandas 显示最多 20 行和 8 列，并且浮点数以三位小数显示，请在自己的代码中包含前面的代码块。如果要将输出"环绕"到多页，请将 `expand_frame_rep` 设置为 `True`。前面的 `for` 循环遍历 `display_settings`，并将选项设置为相应的值。

此外，以下代码片段显示您代码中的所有 Pandas 选项及其当前值：

```
print(pd.describe_option())
```

您可以使用选项及其值执行各种其他操作（例如，使用 `pd.reset()` 方法重置值），如 Pandas 用户指南中所述：

[`pandas.pydata.org/pandas-docs/stable/user_guide/options.html`](https://pandas.pydata.org/pandas-docs/stable/user_guide/options.html)

### Pandas 数据框

简而言之，Pandas 数据框是一个二维数据结构，并且方便将数据结构视为行和列。数据框可以进行标记（包括行和列），并且列可以包含不同的数据类型。Pandas 数据框的数据集来源可以是数据文件、数据库表或 Web 服务。数据框的功能包括：

- 数据框方法
- 数据框统计信息
- 分组、交叉和重塑
- 处理缺失数据
- 连接数据框

本章中的代码示例几乎展示了上述列表中的所有功能。

### 数据框和数据清洗任务

你需要执行的具体任务取决于数据集的结构和内容。通常，你将按照以下步骤执行工作流程，不一定总是按照这个顺序（某些步骤可能是可选的）。以下所有步骤都可以使用 Pandas 数据框完成：

- 将数据读入数据框
- 显示数据框的顶部
- 显示列数据类型
- 显示缺失值
- 用一个值替换 NA
- 遍历列
- 每列的统计信息
- 查找缺失值
- 总缺失值
- 缺失值的百分比
- 排序表格值
- 打印摘要信息
- 缺失值超过 50% 的列
- 重命名列

本章包含说明如何执行上述列表中许多步骤的章节。

### Pandas 的替代方案

在深入研究代码示例之前，有一些提供非常有用功能的 Pandas 替代方案，其中一些如下所示：

- PySpark（用于大型数据集）
- Dask（用于分布式处理）
- Modin（更快性能）
- Datatable（Python 中的 R data.table）

包含这些替代方案的目的不是要贬低 Pandas。实际上，你可能不需要上述列表中的任何功能。然而，如果你将来需要此类功能，那么现在了解这些替代方案是值得的（未来可能还有更强大的替代方案）。

### 一个使用 NUMPY 的 PANDAS 数据框示例

列表 1.1 展示了 `pandas_df.py` 的内容，说明了如何定义几个数据框并显示其内容。

**列表 1.1：`pandas_df.py`**

```
import pandas as pd
import numpy as np

myvector1 = np.array([1,2,3,4,5])
print("myvector1:")
print(myvector1)
print()

mydf1 = pd.DataFrame(myvector1)
print("mydf1:")
print(mydf1)
print()

myvector2 = np.array([i for i in range(1,6)])
print("myvector2:")
print(myvector2)
print()

mydf2 = pd.DataFrame(myvector2)
print("mydf2:")
print(mydf2)
print()

myarray = np.array([[10,30,20], [50,40,60],[1000,2000,3000]])
print("myarray:")
print(myarray)
print()

mydf3 = pd.DataFrame(myarray)
print("mydf3:")
print(mydf3)
print()
```

列表 1.1 从 Pandas 和 NumPy 的标准导入语句开始，接着是定义两个一维 NumPy 数组和二维 NumPy 数组。每个 NumPy 变量后面都跟着一个相应的 Pandas 数据框（`mydf1`、`mydf2` 和 `mydf3`）。现在运行列表 1.1 中的代码，以查看以下输出，并比较 NumPy 数组与 Pandas 数据框：

```
myvector1:
[1 2 3 4 5]

mydf1:
   0
0  1
1  2
2  3
3  4
4  5

myvector2:
[1 2 3 4 5]

mydf2:
   0
0  1
1  2
2  3
3  4
4  5

myarray:
```

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-img_5a.jpg)

```
mydf3:
```

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-img_5.jpg)

相比之下，以下代码块说明了如何定义两个 Pandas Series，这两个 Series 是 Pandas 数据框定义的一部分：

```
names = pd.Series(['SF', 'San Jose', 'Sacramento'])
sizes = pd.Series([852469, 1015785, 485199])
df = pd.DataFrame({ 'Cities': names, 'Size': sizes })
print(df)
```

使用前面的代码（以及所需的导入语句）创建一个 Python 文件，当你运行该代码时，你会看到以下输出：

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-img_6.jpg)

### 描述 PANDAS 数据框

列表 1.2 展示了 `pandas_df_describe.py` 的内容，它说明了如何定义一个包含 3x3 整数值 NumPy 数组的 Pandas 数据框，其中数据框的行和列都有标签。数据框的其他方面也显示了出来。

**列表 1.2：`pandas_df_describe.py`**

```
import numpy as np
import pandas as pd

myarray = np.array([[10,30,20], [50,40,60],[1000,2000,3000]])
rownames = ['apples', 'oranges', 'beer']
colnames = ['January', 'February', 'March']
mydf = pd.DataFrame(myarray, index=rownames, columns=colnames)

print("contents of df:")
print(mydf)
print()

print("January 的内容:")
print(mydf['January'])
print()

print("行数：")
print(mydf.shape[0])
print()

print("列数：")
print(mydf.shape[1])
print()

print("Number of Rows and Columns:")
print(mydf.shape)
print()

print("Column Names:")
print(mydf.columns)
print()

print("Column types:")
print(mydf.dtypes)
print()

print("Description:")
print(mydf.describe())
print()
```

列表 1.2 从两个标准的导入语句开始，接着是变量 `myarray`，它是一个 3x3 的数字 NumPy 数组。变量 `rownames` 和 `colnames` 分别为 Pandas 数据框 `mydf` 的行和列提供名称，`mydf` 是初始化为包含指定数据源（即 `myarray`）的 Pandas 数据框。

下面的输出第一部分需要一个单独的 `print()` 语句（它只是显示 `mydf` 的内容）。输出第二部分是通过调用任何 Pandas 数据框都有的 `describe()` 方法生成的。`describe()` 方法很有用：你会看到各种统计量，如均值、标准差、最小值和最大值，这些统计量是针对列（而不是行）进行的，还包括 25^(th)、50^(th) 和 75^(th) 分位数。列表 1.2 的输出如下：

```
df 的内容：
```

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-img_7.jpg)

```
January 的内容：
```

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-img_7a.jpg)

```
Name: January, dtype: int64

行数：
3

列数：
3

行数和列数：
(3, 3)

Column Names:
Index(['January', 'February', 'March'], dtype='object')

列类型：
```

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-img_7b.jpg)

```
dtype: object

描述：
```

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-img_8.jpg)

### PANDAS 布尔数据框

Pandas 支持数据框上的布尔运算，例如逻辑或、逻辑与和一对数据框的逻辑否定。列表 1.3 展示了 `pandas_boolean_df.py` 的内容，该内容说明了如何定义一个 Pandas 数据框，其行和列是布尔值。

**列表 1.3：`pandas_boolean_df.py`**

```
import pandas as pd

df1 = pd.DataFrame({'a': [1, 0, 1], 'b': [0, 1, 1]}, dtype=bool)
df2 = pd.DataFrame({'a': [0, 1, 1], 'b': [1, 1, 0]}, dtype=bool)

print("df1 & df2:")
print(df1 & df2)

print("df1 | df2:")
print(df1 | df2)

print("df1 ^ df2:")
print(df1 ^ df2)
```

列表 1.3 初始化数据框 `df1` 和 `df2`，然后计算 `df1 & df2`、`df1 | df2` 和 `df1 ^ df2`，分别代表 `df1` 和 `df2` 的逻辑与、逻辑或和逻辑否定。启动列表 1.3 中的代码的输出如下：

```
df1 & df2:
```

![image](img/human-vs-chatgpt-language-of-advertising-in-beauty-products-advertisements-img_8a.jpg)

### Pandas 数据框的转置
