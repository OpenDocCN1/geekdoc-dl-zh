
以下代码产生完全相同的结果，但展示了我们如何将过滤“掩码”（我们的`True`和`False`列表）存储在变量中：

```python
just_kids = [False, False, True, True, False, False]
my_family[ just_kids ]
```

我们可以通过将条件评估直接放在方括号内，扩展使用条件列表获取`DataFrame`子集的想法，这基于数据本身的条件测试。在接下来的示例中，我们测试哪些家庭成员年龄大于21岁。

表达式`ages > 21`将该条件测试应用于`my_family` DataFrame中`ages`列的每个元素，并生成一个与`ages`长度完全相同的`True`和`False`列表。首先，让我们单独展示条件评估的工作方式：

```
my_family.ages > 21

0          True
1          True
2         False
3         False
4         False
5         False
Name: ages, dtype: bool
```

接下来，我们将该条件表达式放入方括号中，用作行选择器：

```
my_family.names[my_family.ages > 21]

0    Dad
1    Mom
Name: names, dtype: object
```

请注意，我们使用了`ages`作为条件选择变量，但整个表达式报告的是符合该条件的家庭成员的姓名。这表明我们可以使用一个变量上的过滤器来影响任何其他变量的显示内容。花时间清楚地理解使用条件评估时此逻辑的工作原理，因为这是一个强大的功能，我们将在转换和修复数据集时反复使用。

我们还可以识别所有不满足特定条件的家庭成员，并且这些测试可以包括对字符串变量的评估。在下面的示例中，请注意在`Python`中，感叹号提供了条件的否定（即，在逻辑测试中表示“非”）：

```
my_family.names[my_family.hair != "Brown"]

0    Dad
1    Mom
4    Dog
5    Cat
Name: names, dtype: object
```

最后，我们还可以构建一个同时执行多个条件测试的表达式，例如所有年龄大于6岁但小于20岁的家庭成员：

```
my_family[ (my_family.ages > 6) &
           (my_family.ages < 20)]
```

| names | ages | hair | weights |
|---|---|---|---|
| Sis | 12 | Brown | 83 |
| Bro | 8 | Brown | 61 |
| Cat | 11 | Yellow | 18 |

顺便说一下，你可能想知道为什么我们能够将一段代码分成两行而无需使用行继续字符（反斜杠）。在这种情况下，`Python`读取`&`符号并知道后面必须还有另一个逻辑表达式，因此它会继续读取下一行。你可以在第一行的末尾添加反斜杠，得到相同的结果（并且没有语法错误）。

最后，确保条件正确工作或在条件不正确时找出问题的一种方法是，只复制条件表达式，单独运行它，并查看它产生的`True`和`False`值的掩码。

### 快速回顾

那么，到目前为止我们掌握了哪些新技能和知识？以下是本章的一些关键点：

- 统计学家、数据库专家和其他人喜欢处理矩形数据集，其中行是案例或实例，列是变量或属性。

- 在`Python`中，存储这些矩形结构的一种典型方式是使用称为`DataFrame`的对象（使用`pandas`包）。从技术上讲，`DataFrame`是一个列列表，其中每个列与其他所有列具有完全相同的元素数量（形成一个漂亮的矩形），并且一个列在给定列中只包含一种数据类型。

- `dtype`和`describe()`方法可用于揭示`DataFrame`的结构和内容。使用`dtype`显示数据对象的结构，而`describe()`提供数值变量的摘要。

- `head()`和`tail()`方法可用于显示`DataFrame`的前几行或后几行。

- `Min`和`max`通常用作`minimum`和`maximum`的缩写；这些是用于列表中最高和最低值的术语。

- 均值与大多数人认为的平均值相同。均值和中位数都是统计学家所称的“集中趋势”的度量。中位数与第50百分位数相同。

- 四分位数是将排序后的向量分成四个大小相等的组。第一四分位数包含最低值的元素，例如最轻的体重，而第四四分位数包含最高值的项目。因为有四个组，所以有三条分隔线将它们分开。“第一四分位数”一词通常指中位数左侧的分隔线，它将下两个四分位数分开。第三四分位数是相同的概念，但在中位数的右侧，将两个较高的四分位数分开。

- `DataFrame`的变量/列可以使用方括号表示法或点表示法来访问，指定`DataFrame`的名称以及变量/列的名称。我们可以使用逻辑列和行名称和/或行和列索引来查看行、列或两者的子集。

### 案例研究：使用DataFrame计算NPS

让我们通过设置少量的调查响应来练习使用`DataFrame`，具体来说，是六项调查，其`ltr`（推荐可能性）值为9、9、7、6、8、7，旅行类型也定义如下`["Business travel", "Business travel", "Business travel", "Mileage tickets", "Personal Travel", "Personal Travel"]`。鉴于此，比较所有调查响应与仅商务旅行，NPS是否存在差异？

要进行此分析，我们首先需要创建一个表示这六项调查的`DataFrame`。

```
ltr = [9, 9, 7, 6, 8, 7]
type_of_travel = ["Business travel", "Business travel", "Business \ntravel", "Mileage", "Personal Travel", "Personal Travel"]

survey = pd.DataFrame({'ltr': ltr,
                       'type_of_travel': type_of_travel})

survey.head()

   ltr    type_of_travel
0    9  Business travel
1    9  Business travel
2    7  Business travel
3    6          Mileage
4    8  Personal Travel
```

接下来，我们可以计算推广者和贬损者的数量：

```
num_p = sum(survey.ltr > 8)
num_d = sum(survey.ltr < 7)
print('Number of promoters:', num_p)
print('Number of detractors:', num_d)

Number of promoters: 2
Number of detractors: 1
```

`sum()`函数的这种用法依赖于一个小技巧：当我们评估逻辑表达式时，`True`表示为1，`False`表示为0。因此，我们只需使用`sum()`函数即可轻松计算`True`值的数量。

现在我们已经将推广者的数量存储在`num_p`中，将贬损者的数量存储在`num_d`中，我们可以使用这些值来计算总体NPS：

```
total=len(survey)
nps = float(num_p - num_d)/total*100
nps

16.666666666666664
```

接下来，我们将使用`pandas`创建一个数据子集，其中`type_of_travel`仅限于商务旅行票：

```
bus_travel_df = survey[survey.type_of_travel=="Business travel"]

len(bus_travel_df)

3
```

前两行使用了我们在本章前面演示的逻辑过滤。第三行代码有助于确认生成的`DataFrame`仅包含符合逻辑条件的三行。接下来，我们可以仅计算此数据子集的NPS。我们不打印推广者和贬损者的中间计数，但你可以轻松地在新的代码单元格中添加该代码。

```
bus_num_p=sum(bus_travel_df.ltr>8)
bus_num_d = sum(bus_travel_df.ltr < 7)

bus_total = len(bus_travel_df)
bus_nps = float(bus_num_p - bus_num_d)/bus_total * 100
bus_nps

66.66666666666666
```

从输出中我们可以看到，在此数据集中，当比较组是所有乘客时，乘坐商务舱机票的人具有更高的NPS。这是一个小数据集，因此很难从中得出概括性结论，因此我们希望在尝试得出任何确切结论之前拥有更多数据。此外，与主题专家（SME）交谈以了解为什么商务舱客户可能比普通航空乘客包含更高比例的推广者将是有帮助的。当然，如果你自己乘坐过航班，并看到商务舱的座位有多舒适，也许你已经是SME了！

### 章节挑战

1. 使用列表表示法（方括号）创建一个新变量，包含每个家庭成员最喜欢的食物。例如，你的列表可以包含条目“Pizza”。确保你的新变量正好包含五个值。将新变量命名为`my_foods`。

2. 将你的新变量添加到`my_family` DataFrame中。如果你在阅读本章时运行了代码，你将已经拥有`my_family_names`、`my_family_ages`、`my_family_hair`和`my_family_weights`。否则，你需要按照本章所示输入这些变量的数据。

3. 在`my_family`上重新运行`describe()`函数。输出是否改变？为什么或为什么不？如何查看新列的数据类型？

4. 创建一个表达式，根据每个家庭成员的年龄显示`True`和`False`值的列表。如果`my_family['ages']`小于40，则变量应为`True`。换句话说，你的索引对于孩子将是`True`，对于成人将是`False`。将表达式的结果分配给一个名为`my_index`的新变量。

5. 使用上一个问题中的`my_index`来显示家庭中每个孩子最喜欢的食物。

6. 正如本章中提到的，你使用感叹号通过将每个`True`更改为`False`，反之亦然来否定一组布尔值。调整上一个问题中的表达式，以显示家庭中每个成人最喜欢的食物。

## 3 数据清洗

| 学习目标 |
|---|
| 描述什么是数据清洗。 |
| 描述如何读取 CSV 数据文件。 |
| 练习使用 pandas Python 库来选择、筛选、删除和重命名行与列。 |
| 评估数据科学家为何需要具备数据清洗能力。 |

专业数据科学家在开始分析过程之前，经常需要准备、清理、重塑和修复数据集。事实上，经验丰富的专业人士知道，这些活动往往比分析本身花费更多时间。1960年，麻省理工学院的一群学生为这些必要但繁琐的初步操作起了一个略带讽刺意味的术语：“munging”（数据清洗）。Munging 是一个首字母缩略词，最初意为“捣碎直到无用”。然而，我们将要捣碎我们的数据，直到它变得更好，以确保我们得出的结论尽可能有意义，并且不受错误、偏差或异常的影响。

在本章中，我们将数据清洗定义为将一堆垃圾数据转化为一个干净整洁的数据集的过程。为什么需要数据清洗？为什么它很重要？我们收集、发现或接收的数据上存在着各种混乱因素：日期可能存储格式错误，文件开头或结尾可能出现无关材料，数据记录可能被截断，数值字段可能超出范围，或者表示缺失数据的代码可能被误解。从数据被收集的那一刻起，一直到你试图将其输入统计分析，都可能出现大量问题。

在本书前面，我们探索了在 Python 内部创建的简单数据集。显然，对于较大的数据集，将数据输入笔记本是不切实际的。我们需要能够读取大型数据集，并使用 Python 中的工具来清理它并为分析做好准备。这种工作可能并不光鲜，但它是数据科学的重要组成部分，并且正确完成非常重要。顺便说一句，如果你想要一个“数据清洗”咖啡杯——它可以是你的。访问网站 (http://www.cafepress.com/mf/17972553/i-love-munging_mugs)。销售咖啡杯的收入不会惠及本书的作者——我们只是喜欢这个杯子！

### 从 CSV 文本文件读取数据

在本章中，我们将探索如何读取存储为逗号分隔文本文件（称为 CSV 文件——代表逗号分隔值）的数据集，该文件需要清理。CSV 文件存储效率不高，但具有人类可读的优点，使得诊断和修复问题更容易。正如我们将在后续章节中看到的，为了将数据导入 Python，我们可能需要能够处理多种格式，但目前我们将专注于这种常见的文件格式。我们的第一个真实世界数据集将是美国人口普查数据。美国人口普查局在其网站的许多位置存储了人口数据，有许多有趣的数据集可供探索。我们将使用此页面上列出的文件之一中提供的按州划分的人口数据集：www2.census.gov/programs-surveys/popest/tables/2010-2011/state/totals/。

如果你想预览我们将要使用的文件，请将你的网页浏览器指向该页面，然后单击 nst-est2011-01.csv 的链接；你的浏览器将下载一个 CSV 文件，或者在屏幕上显示一堆文本信息，前几行如下所示：

table with row headers in column A and column headers in rows 3 through 4. (leading dots indicate sub-parts),,,,,,,,, "Table 1. Annual Estimates of the Population for the United States, Regions, States, and Puerto Rico: April 1, 2010 to July 1, 2011",,,,,,,,,, Geographic Area,"April 1, 2010",,Population Estimates (as of July 1),,,,,, ,Census,Estimates Base,2010,2011,,,, United States,"308,745,538","308,745,538","309,330,219","311,591,917",,,,, Northeast,"55,317,240","55,317,244","55,366,108","55,521,598",,,,, Midwest,"66,927,001","66,926,987","66,976,458","67,158,835",,,,, South,"114,555,744","114,555,757","114,857,529","116,046,736",,,,, West,"71,945,553","71,945,550","72,130,124","72,864,748",,,,, .Alabama,"4,779,736","4,779,735","4,785,401","4,802,740",,,,,

虽然预览数据集总是一个好主意，但在浏览器中显示数据并不能帮助我们转换或分析它，因此让我们创建一些 Python 代码，可以直接从人口普查网站将此数据集读取到我们的 Python 笔记本中。第一行代码使 pandas 库可用。不要忘记，当我们说“as pd”时，我们是在为库设置一个缩写，以便在后面的代码中使用，就像我们在这个代码块的最后一行所做的那样：

```python
import pandas as pd

url = ('http://www2.census.gov/programs-surveys'
       '/popest/tables/2010-2011/state/totals/'
       'nst-est2011-01.csv')

census_df = pd.read_csv(url)
```

如前一章所述，pandas 包提供了在 Python 中使用 DataFrame 的最佳方式。在这种情况下，我们使用一个名为 read_csv() 的 pandas 函数直接从网络读取 CSV 文件。接下来的三行指定了要加载的文件在网络上的位置。首字母缩略词 URL 指的是统一资源定位符，也称为网址。请注意，对于任何长字符串，如果我们在多行上创建字符串并使用括号来组合子字符串，可能更容易阅读。URL 最终必须是一个连续的字符串，每个子字符串的开头或结尾没有空格或换行符。最后一行代码读取文件。让我们看看我们得到了什么。我们可以查看 shape 属性来探索 census_df 的结构：

```python
census_df.shape

(66, 10)
```

整体结构是 66 个实例，每个实例有 10 个属性，表明原始人口普查电子表格包含 66 行和 10 列数据。

当我们调用 census_df.head(5) 后检查第一列名称时，我们看到的是：

```
table with row headers in column A and column headers in rows 3 through 4. (leading dots indicate sub-parts
```

这几乎肯定不是变量的名称。似乎 read_csv() 将它在文件中看到的第一段文本视为变量标签。它被这段文本是给电子表格的人类用户看的注释这一事实搞糊涂了。真正的变量标签似乎在下面几行。我们或许可以通过要求 read_csv() 在开始将数据放入 DataFrame 之前跳过几行来至少部分地解决这个问题。在下一个代码块中，我们重新执行前面的命令，但这次我们指定“skiprows=2”作为 read_csv() 的参数：

```python
census_df = pd.read_csv(url, skiprows=2)
census_df.shape

(64, 10)
```

现在当我们调用 census_df.head(7) 时，我们可以看到第一列名称是“Geographic Area”，并且至少其他一些列名称似乎更有意义了。因此，跳过几行似乎改善了我们的输入过程。我们也可以使用 dtypes 函数来探索 census_df 的结构：
