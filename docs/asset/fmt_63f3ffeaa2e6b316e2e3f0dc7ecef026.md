
# 第三章：高级 Excel 公式与函数

## 引言

假设您想根据员工的职位计算 HRA。如果职位是经理，HRA 要么是 1000，要么是 500。在这种情况下，函数代码如下：

```
=if (C2="Manager", 1000, 500)
```

参考图 3.4。

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.4.jpg)

图 3.4 IF 函数

如图 3.4 所示，上述函数计算经理的 HRA 为 1000，其他人为 500。

## Nested IF

嵌套 IF 函数用于在第一个 IF 函数内部放置第二个 IF 函数，以便测试额外的条件。

嵌套 IF 函数的语法是：

```
If (logical_test, [Value_if_true], If (logical_test, [Value_if_true], [Value_if_false]))
```

示例：

您可以使用嵌套 IF 函数来评估复杂条件。例如，如果工资小于 5000，则税率为 5%。如果工资在 5000 到 10000 之间，则税率为 10% 或 15%。由于我们已经给工资列命名为 `sal`，我们也可以使用 `sal` 而不是 `h2`：

```
=if (sal<5000, salary*.05, if (sal<10000, salary*.10, sal*.15))
```

参考图 3.5：

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.5.jpg)

图 3.5 使用嵌套 IF 函数

假设您想根据名为平均分的名称给数字分配字母等级，如表 3.1 所示：

表 3.1：分配字母等级

| 如果平均分大于 | 返回 |
| --- | --- |
| 大于 89 | A |
| 从 80 到 89 | B |
| 从 70 到 79 | C |
| 从 60 到 69 | D |
| 小于 60 | F |

您可以使用以下嵌套 IF 函数：

```
IF (AverageScore>89,"A", IF (AverageScore>79,"B", IF (AverageScore>69,"C", IF (AverageScore>59,"D","F"))))
```

注意：您可以在单个公式中嵌套最多 64 级 IF 函数。

## IF With AND

在 Excel 中，`OR` 是一个逻辑函数，如果任何参数返回假，则返回假。

语法：

```
AND (logical1, logical2...)
```

如果存在一个场景，其中有两个条件，它们的组合真值将决定 IF 函数的输出，我们可以使用 `AND` 与 `IF`。

语法：

```
If (and (Condition1, condition2….), True, False)
```

示例：

如果我们需要给在北方销售部门的每位员工发放基本工资的 10% 作为激励，我们会使用以下公式：

```
=IF (AND (Department=”sales”, Region=”north”), 10%*Basic Salary, 0)
```

## IF With OR

`OR` 是 Excel 中的一个逻辑函数，如果任何参数返回假，则返回 `False`。

语法：

```
OR (logical1, logical2...)
```

如果存在一个场景，其中有两个条件，其中任何一个条件为假，并且 IF 应返回假参数中的值，我们可以使用 `OR` 与 `IF`。

使用 `OR` 与 `IF` 的语法：

```
If (OR (Condition1, condition2….), True, False)
```

示例：

如果员工在销售、市场或人力资源部，则 HRA 为基本工资的 50%。否则，为基本工资的 30%。

```
If (or (Department=”Mktg”, Department =”Sales”, Department=”Hrd”), Basic salary*.5, Basic salary*.3)
```

## IF With NOT

这是一个用于否定参数的逻辑函数。

语法：

```
NOT (逻辑)
```

如果有一个条件，当不满足时，需要我们应用公式，我们可以使用 `NOT` 与 `IF` 结合。

使用 `NOT` 与 `IF` 结合的语法：

```
If (NOT (Condition), True, False)
```

示例：

如果我们需要给除了市场营销部门外的所有人提供激励，我们可以使用以下公式：

```
IF (NOT (Department=”MT”), 10%*salary, 0)
```

注意：`AND`/`OR` 函数可以传递的最大条件数为 255 个，而 `NOT` 只能传递一个条件。

我们也可以在 IF 语句中使用多个 `NOT` 语句。

示例：

如果您需要给除了销售和行政部门的人之外的所有人提供激励，您可以使用以下函数：

```
If (and (not (department=”Sales”), not (department=”admin”)), 10%* salary, 0)
```

## 查找函数

有时我们需要使用查找值在数据库中搜索一个值。例如，给定员工 ID，我们如何从其他工作表或其他文件中查找激励值？在这种情况下，根据源数据库，我们可能使用以下查找函数之一：

- `VLOOKUP`（如果数据库是纵向的）。参考图 3.6：
- `HLOOKUP`（如果数据库是横向的）。参考图 3.7：

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.6.jpg)

图 3.6 VLOOKUP

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.7.jpg)

图 3.7 HLOOKUP

### VLOOKUP

如果我们需要根据公共字段从其他文件或工作表获取列值，可以使用 `VLOOKUP`。`VLOOKUP` 是一个函数，它在一个给定数据库（`table_array`）的最左侧列中搜索一个值（查找值），并从您指定的列返回同一行的值。

语法：

```
VLOOKUP (lookup_value, table_array, col_index_num, range_lookup)
```

您可以通过使用内置函数参数对话框来编写此函数。点击“公式”选项卡，在查找与引用类别中搜索 `VLOOKUP`。您将获得一个函数参数对话框，如图 3.8 所示：

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.8.jpg)

图 3.8 VLOOKUP 函数参数

这里可以选择的不同值如下：

- `Lookup_value`：在表的第一个列中要查找的值。它是您正在寻找的值。`Lookup_value` 可以是值、引用或文本字符串。
- `Table_array`：查找数据的信息表。它是源数据库。使用对范围或范围名称的引用。
- `Col_index_num`：在 `table_array` 中必须返回匹配值的列号。
- `范围查找`：指定是否希望 `VLOOKUP` 查找精确匹配或近似匹配的逻辑值。如果范围查找设置为 `FALSE` 或 `0`，`VLOOKUP` 将查找精确匹配。如果未找到精确匹配，则返回错误值 `#N/A`。如果设置为 `TRUE` 或非零，则查找小于查找值的最近值。

### HLOOKUP

`HLOOKUP` 函数在表的顶部行中搜索一个值，然后从您指定的行返回同一列的值。

语法：

```
HLOOKUP（查找值，表格数组，行索引号，范围查找）
```

`HLOOKUP` 与 `VLOOKUP` 的工作方式相同。然而，在这种情况下，我们需要指定行索引号，而不是列索引号。

注意：你也可以通过以下方式获取函数参数框。输入 `=VLOOKUP`（或 `=HLOOKUP`（视情况而定）并按 `Ctrl + A`。

### VLOOKUP 与范围 0（False）的示例：

假设你想要根据激励表添加工资表中的激励，该表的范围在激励工作表的 `A1:B12`。按照以下步骤操作：

1. 选择你想要结果所在的单元格。
2. 点击插入函数。从查找和引用类别中选择 `VLOOKUP()` 函数。
3. 查找值：选择 `A2`（员工代码）。
4. 表格数组：选择激励表，并选择从 `$A$1:$B$12`（员工代码和激励列）的范围。
5. 列索引：输入 `2`（激励表中的第二列是激励列）。
6. 范围查找：输入 `False`。（这意味着我们正在从表中搜索查找值的精确匹配）。

要移除 `#NA`（不可用）错误，你可以使用 `iferror` 函数。`iferror` 的语法如下：

```
= iferror (vlookup…,"")
```

### VLOOKUP 与范围非零（True）的示例

假设你想要根据工资档次添加激励。在这种情况下，除了使用 IF 条件外，你还可以使用具有 `True` 范围的 `VLOOKUP`。在这种情况下，我们会创建一个表格，例如表 3.2。在表格数组中，选择此表格，并在范围查找字段中输入“True”而不是“False”。

表 3.2 示例示例表

| 0 | 2% |
| --- | --- |
| 5000 | 5% |
| 10000 | 10% |
| 15000 | 15% |

注意：在这种情况下，表格将按第一列的升序排序。

示例：

在名为“emp_inf sheet”的 Excel 高级作业文件中，我们需要根据员工 ID 检索员工信息。为此，我们可以使用 `VLOOKUP`，如图 3.9 所示。

![图片](img/advanced-excel-365-including-chatgpt-tips-Figure_3.9.jpg)

图 3.9 VLOOKUP 与范围非零的示例

要查找其他详细信息，你可以使用相同的公式并相应地更改列索引号。

### 使 VLOOKUP 动态化

当我们有一个动态数据库，数据库中经常添加新列时，当前列的位置也可能发生变化。然而，`VLOOKUP` 的列索引号不会随着数据库的增长而自动更新。这就是为什么我们需要使 `VLOOKUP` 动态化的原因：为了获取列索引号。为此，我们可以使用以下函数之一来动态检索列索引号：

- `列`
- `匹配`

#### 在 VLOOKUP 中使用列函数

要使 `VLOOKUP` 动态化，我们可以使用列标题作为指示器，它会动态地获取存在所需值的特定列的索引号。在 `VLOOKUP` 中使用列函数的语法如下：

```
= vlookup (查找值，表格数组，COLUMN (参考)，范围查找）
```

列函数的引用参数将包含原始数据库中列标题的单元格引用。

示例：

在前面的 `VLOOKUP` 示例中，如果我们需要动态地找到列索引号，我们可以使用列函数，如图 3.10 所示。

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.10.jpg)

图 3.10 在 VLOOKUP 中使用列函数

`B1` 是“Salary”工作表中“First Name”列标题的引用。

#### 在 VLOOKUP 中使用匹配函数

如前所述，我们需要访问原始数据库，或者至少了解列的当前位置。然而，这种信息并不总是对我们有用。在这种情况下，我们需要使用一个可以按名称检索列标题位置的函数。

匹配函数执行相同的操作。匹配函数返回字符串在范围内的位置。

匹配函数的语法如下：

```
MATCH(lookup_value, lookup_array, [match_type])
```

可选的选项如下：

- `查找值`：这是我们正在寻找的字符串。它可以是字符串（例如，“Salary”）或存储字符串的单元格引用。
- `查找数组`：这是我们需要知道查找值位置的数组。
- `匹配类型`：这是一个可选参数，用于指定所需的匹配类型。我们使用 `0` 进行精确匹配，`1` 进行小于匹配，`-1` 进行大于匹配。

示例：

如果我们需要找出字符串“salary”在薪酬表第一行的位置，我们将编写：

```
=match("salary", salary!$1:$1, 0)
```

我们可以使用匹配函数而不是列索引号来动态获取列索引号。

在 `VLOOKUP` 中使用匹配函数的语法如下：

```
=vlookup(lookup_value, table_array, match(label, firstrow of source-database, 0), Range_lookup)
```

在 `emp_inf` 示例中，如果我们需要通过列标题使 `VLOOKUP` 更加动态，我们可以使用匹配函数与 `VLOOKUP` 一起使用，如图 3.11 所示。在这里，匹配函数查找薪酬数据库标题中每个字段的标签，并动态返回列的位置。

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.11.jpg)

图 3.11 VLOOKUP 中的匹配函数

## 索引

有时，我们需要根据行号和列号查找数据。索引函数帮助我们完成这项任务。

```
INDEX(array, row_number, [column_number])
```

`index` 函数的语法如下：

如您所见，有两种方式可以使用索引函数。第一种语法用于在单个数据库中查找数据，第二种语法用于涉及多个数据库的情况。

示例：

假设我们需要找到数据库中行号为 3 和列号为 4 的数据。在这种情况下，我们可以使用以下函数：

```
=index(database, 3, 4)
```

## 索引-匹配

如我们之前所研究的，`VLOOKUP` 基于数据库第一列的值来查找数据。如果我们有一个数据库，我们的查找值位于中间，并且我们需要向左搜索，然而，在使用 `VLOOKUP` 之前，我们必须将列移动到最左侧。当与 `match` 一起使用时，`index` 函数帮助我们即使在查找值不在最左侧列中时也能搜索数据。

```
INDEX (数组, [MATCH (查找值, 查找数组, [匹配类型])], [Match (查找值, 查找数组, [匹配类型])])
```

`Index-Match` 的语法如下：

在这里，您可以使用 `match` 函数进行行号、列号或两者的匹配。

示例：

假设我们从图 3.12 中给出的数据中需要找到给定年份和季度的总销售额。然后我们可以使用以下函数：

```
=INDEX (数据库, MATCH (季度 3, 列标题, 0), MATCH (年份, 年份列, 0))
```

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.12.jpg)

图 3.12 Index-Match 函数

在图 3.13 中，`empcode` 是第三列。如果我们需要根据 `empcode` 查找 DA 或工资，我们通常会复制并粘贴该列到左侧并使用 `VLOOKUP`。相反，我们可以使用图 3.13 中给出的 `index match`：

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_3.13.jpg)

图 3.13 通过 Index Match 使用 empcode 查找 DA 或工资

## 结论

总之，在 Microsoft Excel 中使用公式和函数对于执行计算、数据分析以及自动化任务至关重要。公式允许用户组合值、单元格引用和运算符以执行数学计算，而函数为常见任务提供预定义的公式。通过有效地利用公式和函数，用户可以节省时间，减少错误，并在 Excel 中执行复杂的数据分析。理解和掌握这些工具对于任何在 Excel 中处理数据和电子表格的人来说都是至关重要的。

## 练习

1. 从高级 Excel 作业工作簿中复制工资工作表。计算以下激励方案：
   a. 激励措施 1：销售部门的每位员工将获得其工资的 10% 作为激励；其他所有员工获得 0%。
   b. 激励措施 2：销售或市场部门的每位员工将获得其工资的 5% 作为激励；其他所有员工获得 2%。
2. 使用 `VLOOKUP` 列计算 Q.1 中的激励方案。
3. 在工资列之后创建一个名为“报告经理”的列，并根据员工的员工编号将经理的员工代码应用于员工，如下所示，使用 `VLOOKUP`。

# 第四章：数据验证

## 简介

有时我们希望防止用户在单元格中输入非文本值。换句话说，您可以说您希望限制用户在单元格中输入某种类型的值。数据验证为您完成这项工作。

数据验证是一个过程，它防止用户为单个单元格或单元格范围输入无效数据。借助数据验证，你可以限制数据输入到特定数据类型，如整数、分数（小数）或文本。你还可以设置有效输入的限制。

## 结构

在本章中，我们将讨论以下主题：

- 跟踪 precedent
- 跟踪 dependent
- 设置数据验证规则
- 数据验证方法

## 目标

在学习本章后，学生将能够描述如何限制任何单元格或任何工作表中的数据输入，以及识别各种数据验证技术。

## 跟踪 precedent

跟踪 precedent 和跟踪 dependent 是 Excel 中的两个功能，允许你可视化并理解电子表格中单元格之间的关系。以下是每个功能的简要概述：

跟踪 precedent 允许你看到哪些单元格被选定的单元格引用。这对于理解数据如何通过你的电子表格流动以及识别任何潜在的错误或问题很有用。要使用跟踪 precedent，请选择要跟踪的单元格，然后在功能区公式审核部分单击跟踪 precedent 按钮。Excel 将绘制指向被选定单元格引用的单元格的箭头。

例如，假设你有一个电子表格，它根据销售单位和每单位价格计算公司的总收入。总收入的公式仅仅是销售单位和每单位价格的乘积。在这个例子中，单元格 `C2` 包含总收入的公式，即“`=A2*B2`”。单元格 `A2` 包含销售单位数，单元格 `B2` 包含每单位价格。

请参阅图 4.1：

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_4.1.jpg)

图 4.1 跟踪 precedent 示例

要使用跟踪 precedent 来查看哪些单元格被单元格 `C2` 引用，请按照以下步骤操作：

1. 选择单元格 `C2`，如图所示：

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_4.2.jpg)

图 4.2 应用总收入公式

2. 在功能区公式审核部分单击跟踪 precedent 按钮，如图所示：

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_4.3.jpg)

图 4.3 公式选项卡

Excel 将绘制指向单元格 `A2` 和 `B2` 的箭头，指示它们是单元格 `C2` 中公式的引用单元格，如图所示：

![image](img/advanced-excel-365-including-chatgpt-tips-Figure_4.4.jpg)
