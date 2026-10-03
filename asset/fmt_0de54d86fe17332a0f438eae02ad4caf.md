
# Duck DB 数据分析指南

> 原文：<https://pub.towardsai.net/the-guide-to-data-analysis-with-duck-db-93a79950a08f?source=collection_archive---------0----------------------->

## Duck DB 将帮助您在数据分析职业生涯中更上一层楼。该指南将帮助您理解 Python API 和使用 SQL 脚本读取 CSV 文件的各种方法

![](img/f13900ef24703e6b79f8c530c82bc22d.png)

作者图片

数据分析师的生活围绕着通过 SQL serve 加载数据，使用各种 Python 包分析数据，并最终创建技术报告。有时这些 SQL 查询可能需要更长的时间来处理，因为您的数据是以 TB 为单位的。在这个快节奏的世界中，这种策略失败得很惨，大多数分析正在脱离传统的数据分析方式。[DuckDB](https://duckdb.org/) 解决了上面提到的所有问题，它与 Python & R 集成。该数据库的工作方式类似于 SQLite，专注于提供更快的分析查询。

在本指南中，我们将深入学习运行 DuckDB SQL 查询的各种方式，并了解 Deepnote 集成。

## DuckDB

DuckDB 是一个面向关系表的数据库管理系统，支持 SQL 查询来生成分析结果。它还附带了各种对数据分析有用的功能。

### 快速分析查询

DuckDB 旨在运行更快的分析查询工作负载。它运行在一个列向量化的查询执行引擎上，该引擎可以一次性运行大量的流程。这使得运行[在线分析处理(OLAP)](https://en.wikipedia.org/wiki/Online_analytical_processing) 比 PostgreSQL 等传统系统更快，后者按顺序处理每一行。

### 简单操作

DuckDB 采用简单性和嵌入式操作。

*   没有外部依赖性的无服务器数据库
*   处理查询时不导入或复制数据
*   嵌入到宿主进程中
*   高速数据传输

### 功能丰富

DuckDB 允许用户流畅地运行复杂的 SQL 查询。它还支持二级索引，以在单文件数据库中提供快速查询。DuckDB 为 Python 和 R 提供了完全的集成，因此查询可以在同一个文件中执行。

### 免费和开源

DuckDB 可以免费使用，完整的代码可以在 GitHub 上获得。它带有麻省理工学院的许可证，这意味着你可以将它用于商业目的。

## 正在创建数据库

DuckDB 为您提供了连接数据库或使用类似命令`duckdb.connect(<db name>,read_only=False)`创建新数据库的 box 体验。正如您在下图中看到的，SampleDB 文件已经在您的目录中创建。

```
import duckdb
conn = duckdb.connect("SampleDB",read_only=False)
```

![](img/2a5388c043bd685b1d2e6d083b9a2910.png)

作者图片

运筹学

DuckDB 还允许您使用`duckdb.connect()`创建内存中的临时数据库。`conn.execute()`运行数据库中的所有查询请求。在本例中，我们将创建一个名为 *test_table* 的临时表，其中包含整数形式的 **i** 和字符串形式的 **j** 。如果你熟悉 SQL，理解查询请求不会有问题，但是如果你是 SQL 新手，我建议你看看这个神奇的备忘单。

```
conn = duckdb.connect()# run arbitrary SQL commands
conn.execute("CREATE TABLE test_table (i INTEGER, j STRING)")
```

### 插入值

您可以使用 SQL 命令插入单个或多个值。在这一部分，我们使用 execute 向 *test_table* 添加两个值。

```
conn.execute("INSERT INTO test_table VALUES (1, 'one'),(9,'nine')")
```

为了检查我们是否已经成功添加了值，我们将运行 SQL 来读取 **i** 的所有值。为了在[熊猫](https://pandas.pydata.org/)数据框架中显示查询结果，我们将添加`.fetchdf()`，如下所示。**干得好，**我们已经成功地添加了我们的菲力两个值。

```
conn.execute("SELECT i from test_table ").fetchdf()
```

![](img/d78be48f578eacf11d0ad4b4201f6a51.png)

我们还可以使用占位符作为参数，然后向 *test_table* 添加一个数组。如果您熟悉 Python 框架，您会发现这种方法很容易执行。我们也可以使用`.executemany()`一次执行多个值。正如您在下面看到的，我们已经成功地将值添加到了 *test_table* 中。

```
conn.execute("INSERT INTO test_table VALUES (?, ?)", [2, 'two'])conn.executemany("INSERT INTO test_table VALUES (?, ?)", [[3, 'three'], [4, 'four']])conn.execute("SELECT * from test_table ").fetchdf()
```

![](img/18b75d5e9f19c9d34dfc60d0cd5055ae.png)

使用`.fetchnumpy()`以一个 [NumPy](https://numpy.org/) 数组的形式显示你的结果。事情将变得非常有趣，因为我们将学习各种方法来执行复杂的 SQL 查询以进行数据分析

```
conn.execute("SELECT * FROM test_table").fetchnumpy()
{'i': array([1, 9, 2, 3, 4, 1, 9, 2, 3, 4, 1, 9, 2, 3, 4, 1, 9, 2, 3, 4, 1, 9,
        2, 3, 4, 1, 9, 2, 3, 4], dtype=int32),
 'j': array(['one', 'nine', 'two', 'three', 'four', 'one', 'nine', 'two',
        'three', 'four', 'one', 'nine', 'two', 'three', 'four', 'one',
        'nine', 'two', 'three', 'four', 'one', 'nine', 'two', 'three',
        'four', 'one', 'nine', 'two', 'three', 'four'], dtype=object)}
```

## 熊猫数据框架和 SQL

在这一节中，我们将使用 pandas dataframe 并学习读取`.csv`文件的各种方法。首先，我们将使用字典创建一个简单的熊猫数据帧，然后我们将它添加到一个名为 *test_df* 的新表中。

使用 SQL 脚本查找所有的值 **j** ，其中 **i** 大于 1。查询结果显示三个样本符合我们的条件。

```
import pandas as pdtest_df = pd.DataFrame.from_dict({"i":[1, 2, 3, 4], "j":["one", "two", "three", "four"]})conn.register("test_df", test_df)conn.execute("SELECT j FROM test_df WHERE i > 1").fetchdf()
```

![](img/7b86b9c9b2c4afaefbdc920654f27dd5.png)

下一步，我们将把`.csv`导入到 pandas dataframe 中，然后把它添加到新表 *bank_df* 中。本例中使用的数据集来自 [GPL2](http://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) 许可下的 [Kaggle](https://www.kaggle.com/kingabzpro/bank-debt-data) 。结果显示年龄大于 27 岁时的实际回收量。随着每一步的进行，我们复杂的查询变得越来越容易执行。

```
df = pd.read_csv("bank_data.csv")conn.register("bank_df", df)conn.execute("SELECT actual_recovery_amount FROM bank_df WHERE age > 27").fetchdf()
```

![](img/b68a891f6893d54b3e3574b5b1642916.png)

## 关系

关系 API 使用编程查询来评估关系命令链。简而言之，您可以对关系运行 python 函数并显示结果。结果包含经验树、列中的结果和预览中的结果。如果你现在感到困惑，那也没关系，因为我们将深入研究关系以及如何使用它们来获得分析结果。

### 装载关系

使用`conn.from_df(test_df)`从现有的 Pandas 数据帧 *test_df* 创建关系。通过打印`rel`，我们可以可视化整个数据帧。

```
rel = conn.from_df(test_df)
rel
---------------------
-- Expression Tree --
---------------------
pandas_scan(140194817412592)

---------------------
-- Result Columns  --
---------------------
- i (BIGINT)
- j (VARCHAR)

---------------------
-- Result Preview  --
---------------------
i	j	
BIGINT	VARCHAR	
[ Rows: 4]
1	one	
2	two	
3	three	
4	four
```

您也可以使用`duckdb.df()`获得类似的结果。

```
rel = duckdb.df(test_df)
```

使用`conn.table`从现有表格创建一个关系。在我们的例子中，我们使用的是 *test_table*。

```
rel = conn.table("test_table")
rel
---------------------
-- Expression Tree --
---------------------
Scan Table [test_table]

---------------------
-- Result Columns  --
---------------------
- i (INTEGER)
- j (VARCHAR)

---------------------
-- Result Preview  --
---------------------
i	j	
INTEGER	VARCHAR	
[ Rows: 5]
1	one	
9	nine	
2	two	
3	three	
4	four
```

使用`.from_csv_auto`直接从`.csv`文件创建关系。

```
rel = duckdb.from_csv_auto("bank_data.csv")
rel
---------------------
-- Expression Tree --
---------------------
read_csv_auto(bank_data.csv)

---------------------
-- Result Columns  --
---------------------
- id (INTEGER)
- expected_recovery_amount (INTEGER)
- actual_recovery_amount (DOUBLE)
- recovery_strategy (VARCHAR)
- age (INTEGER)
- sex (VARCHAR)

---------------------
-- Result Preview  --
---------------------
id	expected_recovery_amount	actual_recovery_amount	recovery_strategy	age	sex	
INTEGER	INTEGER	DOUBLE	VARCHAR	INTEGER	VARCHAR	
[ Rows: 10]
2030	194	263.540000	Level 0 Recovery	19	Male	
1150	486	416.090000	Level 0 Recovery	25	Female	
380	527	429.350000	Level 0 Recovery	27	Male	
1838	536	296.990000	Level 0 Recovery	25	Male	
1995	541	346.385000	Level 0 Recovery	34	Male	
731	548	520.710000	Level 0 Recovery	35	Male	
221	549	221.585000	Level 0 Recovery	33	Male	
1932	560	373.720000	Level 0 Recovery	19	Female	
1828	562	201.865000	Level 0 Recovery	22	Female	
2001	565	504.885000	Level 0 Recovery	27	Male
```

### 关系信息

使用`rel.alias`检查赋予关系的名称。在我们的例子中，它是 *bank_data.csv*。

```
rel.alias
'bank_data.csv'
```

我们可以通过使用`.set_alias`来改变当前的别名。这可能对加入类似的关系有用。

```
rel2 = rel.set_alias('bank_data')
rel2.alias
'bank_data'
```

我们在 *subquery_relation* 中的关系类型。

```
rel.type
'SUBQUERY_RELATION'
```

要检查关系的列名，只需使用`.columns`。

```
rel.columns
['id',
 'expected_recovery_amount',
 'actual_recovery_amount',
 'recovery_strategy',
 'age',
 'sex']
```

使用`.types` 检查色谱柱类型。

```
rel.types
['INTEGER', 'INTEGER', 'DOUBLE', 'VARCHAR', 'INTEGER', 'VARCHAR']
```

### 应用类似 python 的函数(单一函数)

现在有趣的部分来了。您可以使用该关系添加任何函数，它将显示增强的结果。在我们的例子中，我们使用了`rel.filter`，它显示年龄大于 18 岁的结果。它还显示了关于表达式树的附加信息，如果要运行一个很长的复杂查询，这将非常有用。

```
rel.filter('age > 18')
---------------------
-- Expression Tree --
---------------------
Filter [age>18]
  read_csv_auto(bank_data.csv)

---------------------
-- Result Columns  --
---------------------
- id (INTEGER)
- expected_recovery_amount (INTEGER)
- actual_recovery_amount (DOUBLE)
- recovery_strategy (VARCHAR)
- age (INTEGER)
- sex (VARCHAR)

---------------------
-- Result Preview  --
---------------------
id	expected_recovery_amount	actual_recovery_amount	recovery_strategy	age	sex	
INTEGER	INTEGER	DOUBLE	VARCHAR	INTEGER	VARCHAR	
[ Rows: 10]
2030	194	263.540000	Level 0 Recovery	19	Male	
1150	486	416.090000	Level 0 Recovery	25	Female	
380	527	429.350000	Level 0 Recovery	27	Male	
1838	536	296.990000	Level 0 Recovery	25	Male	
1995	541	346.385000	Level 0 Recovery	34	Male	
731	548	520.710000	Level 0 Recovery	35	Male	
221	549	221.585000	Level 0 Recovery	33	Male	
1932	560	373.720000	Level 0 Recovery	19	Female	
1828	562	201.865000	Level 0 Recovery	22	Female	
2001	565	504.885000	Level 0 Recovery	27	Male
```

使用`.project` 将显示提到的列，在我们的例子中显示的是 **id** 和 **年龄**。
