
以下命令序列展示了如何启动 `sqlite` 并创建一个名为 `test.db` 的数据库：

```py
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> .help
.auth ON|OFF             Show authorizer callbacks
.backup ?DB? FILE        Backup DB (default "main") to FILE
.bail on|off             Stop after hitting an error. Default OFF
.binary on|off           Turn binary output on or off. Default OFF
.cd DIRECTORY            Change the working directory to DIRECTORY
.changes on|off          Show number of rows changed by SQL
// details omitted for brevity
.trace ?OPTIONS?         Output each SQL statement as it is run
.vfsinfo ?AUX?           Information about the top-level VFS
.vfslist                 List all available VFSes
.vfsname ?AUX?           Print the name of the VFS stack
.width NUM1 NUM2 ...     Set column widths for "column" mode
sqlite> .databases
main: /tmp/test.db
sqlite> .quit
```

列出当前目录中的文件，您将看到以下内容：

```py
-rw-r--r--   1 oswaldcampesato  staff        0 Aug  5 10:36 test.db
```

现在通过执行以下命令序列在 `sqlite3` 中创建一个名为 `books` 的表：

```py
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> CREATE TABLE books(author text, title text, year integer, price real);
sqlite> .tables
books
sqlite> select * from books;
sqlite> # insert data later
sqlite> .quit
```

## 插入、选择和删除表数据

以下命令序列展示了如何在名为 `test.db` 的数据库中与 `books` 表进行数据相关操作：

```py
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> INSERT INTO books(author, title, year, price)
VALUES ("John Doe", "Unix Tips", "2020", "34.95");
sqlite> select * from books;
John Doe|Unix Tips|2020|34.95
sqlite> delete from books;
sqlite> select * from books;
sqlite> .tables
books
sqlite> drop table books;
sqlite> .quit
```

## 启动 SQL 文件

列表 4.22 显示了 `create_table.sql` 的内容，列表 4.23 显示了 `insert_data.sql` 的内容。

**列表 4.22：`create_table.sql`**

```py
CREATE TABLE books2(author text, title text, year integer, price real);
```

**列表 4.23：`insert_data.sql`**

```py
INSERT INTO books2(author, title, year, price)
VALUES ("Oswald Campesato", "C Programming", "2018", "35.95");
```

按以下方式启动前面的 SQL 文件：

```py
sqlite3 test.db < create_table.sql
sqlite3 test.db < insert_data.sql
```

让我们回到 `sqlite3` 提示符，检查 `books2` 表的结构及其内容：

```py
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> .schema books2
CREATE TABLE books2(author text, title text, year integer, price real);
sqlite> select * from books2;
Oswald Campesato|C Programming|2018|35.95
```

## 删除表和数据库

```py
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> drop table books2;
sqlite> .tables
sqlite> .quit
```

```py
$ sqlite3 test.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> .tables
sqlite> .quit
```

现在通过 `bash` 的 `rm` 命令删除数据库 `test.db`，如下所示：

```py
rm test.db
```

## 将 CSV 数据加载到 sqlite 表中

列表 4.24 展示了包含 65 行数据的 `rainfall.csv` 的内容，列表 4.25 展示了 `load_rainfall.sql` 的内容。

**列表 4.24：`rainfall.csv`**

```py
CREATE
2023-01-02,0
2023-01-03,1
2023-01-04,0
2023-01-05,2
2023-01-06,3
// details omitted for brevity
2023-03-27,60
2023-03-28,29
2023-03-29,26
2023-03-30,44
2023-03-31,8
```

**列表 4.25：`load_rainfall.sql`**

```py
DROP TABLE IF EXISTS rainfall;
CREATE TABLE rainfall ( "day" TEXT, "centimeters" REAL);

.mode csv
.import rainfall.csv rainfall
```

列表 4.25 如果 `rainfall` 表已存在，则删除该表，然后创建具有文本列和名为 `day` 和 `centimeters` 的实值列的 `rainfall` 表。现在运行列表 4.25 中的代码，然后导航到 `sqlite3` 提示符以检查 `rainfall` 表中的行数：

```py
sqlite3 mytools.db
SQLite version 3.28.0 2019-04-15 14:49:49
Enter ".help" for usage hints.
sqlite> select count(*) from rainfall;
65
sqlite> .quit
```

在下一节中，您将学习如何编写用于管理 `sqlite3` 中数据的 Python 代码，并学习如何从 `rainfall` 表中提取数据以使用 Pandas 生成直方图。

## PYTHON 和 SQLITE

本节包含了一系列 Python 文件，展示了如何在 `sqlite3` 中执行各种操作，这些操作是对您从 `sqlite3` 提示符中学到的示例的补充。请注意，Python 代码示例使用 `mytools.db` 数据库而不是 `test.db` 数据库。

### 连接到 sqlite3 数据库

列表 4.26 展示了 `connect_db.py` 的内容，该文件展示了如何在 Python 中连接到 `sqlite3` 数据库。

**列表 4.26：`connect_db.py`**

```py
import sqlite3

con = sqlite3.connect("mytools.db")
cursor = con.cursor()
con.commit()
con.close()
```

列表 4.26 是一个“什么也不做”的 Python 代码示例，它只是简单地连接到 `mytools.db` 数据库。

### 在 sqlite3 数据库中创建表

列表 4.27 展示了 `create_table.py` 的内容，该文件展示了如何在 Python 中连接到 `sqlite3` 数据库。

**列表 4.27：`create_table.py`**

```py
import sqlite3

con = sqlite3.connect("mytools.db")
cursor = con.cursor()

cursor.execute(
  CREATE TABLE books(author text, title text, year integer, price real);
)

con.commit()
con.close()
```

列表 4.27 创建了一个游标并执行了 SQL 创建语句，以便在 `mytools.db` 数据库中创建名为 `books` 的表。

### 在 sqlite3 表中插入数据

列表 4.28 展示了 `insert_data.py` 的内容，该文件展示了如何在 Python 中向 `sqlite3` 表中插入数据。

**列表 4.28：`insert_data.py`**

```py
import sqlite3

con = sqlite3.connect("mytools.db")
cursor = con.cursor()

sql = """ INSERT INTO books(author, title, year, price)
          VALUES ("Tom Smith", "Intro to TypeScript", "2022", "39.95") """

cursor.execute(sql)

con.commit()
con.close()
```

列表 4.28 创建了一个游标并执行了 SQL 插入语句，以便在 `mytools.db` 数据库中的 `books` 表中插入数据。

### 从 sqlite3 表中选择数据

列表 4.29 展示了 `select_data.py` 的内容，该文件展示了如何在 Python 中向 `sqlite3` 表中插入数据。

**列表 4.29：`select_data.py`**

```py
import sqlite3

con = sqlite3.connect("mytools.db")
cursor = con.cursor()

sql = """ SELECT * FROM books; """

cursor.execute(sql)

row_count = 0
all_rows = cursor.fetchall()

print("Contents of table books:")
for row in all_rows:
  row_count += 1
  print("row:",row)

con.commit()
con.close()

print("row count:",row_count)
print()
```

列表 4.29 创建了一个游标并执行了 SQL 选择语句，以便从 `mytools.db` 数据库中的 `books` 表中选择数据。在列表 4.29 的下一部分中，初始化变量 `all_rows` 作为 `books` 表中数据的引用，然后是一个循环，遍历 `all_rows` 中的元素并打印它们的内容。请注意，最后的代码片段显示了 `books` 表中的行数。

### 从 sqlite3 表中填充 Pandas 数据框

列表 4.30 显示了 `read_sqlite3_into_pandas.py` 的内容，展示了如何在 Python 中使用 `sqlite3` 表的数据填充 Pandas DataFrame。

**列表 4.30：`read_sqlite3_into_pandas.py`**

```py
import sqlite3
import pandas as pd

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query("SELECT * FROM books;", con)
con.close()

print("=> Contents of book table:")
print(df)
```

列表 4.30 创建了一个游标，然后执行 SQL select 语句以从 `mytools.db` 数据库中的 `books` 表中选择数据。列表 4.30 的下一部分通过调用 Pandas 方法 `read_sql_query()` 初始化 `df`，其中包含 `books` 表的内容。列表 4.30 中的下一代码片段显示了 Pandas DataFrame `df` 的内容。运行列表 4.30 中的代码，你将看到以下输出：

```py
=> Contents of book table:
      author                title  year  price
0   John Doe            Unix Tips  2020  34.95
1   Oswald C        C Programming  2018  35.95
2  Tom Smith  Intro to TypeScript  2022  39.95
```

虽然你可以像使用 MySQL 一样从命令行执行 SQL 操作，但使用 IDE 与 SQLite 一起工作可能更容易。事实上，一个非常强大的 IDE 是 SQLiteStudio，它将在下一节中讨论。

### 基于 sqlite3 表数据的直方图（1）

列表 4.31 显示了 `rainfall_hist1.py` 的内容，展示了如何定义一个简单的 SQL 查询以根据降雨表的数据创建直方图。

**列表 4.31：`rainfall_hist1.py`**

```py
import sqlite3
import pandas as pd

sql = """
  SELECT
  cast(centimeters/10.00 as int)*10 as cent_floor,
  count(*) as count FROM rainfall
GROUP by 1
ORDER by 1;
"""

con = sqlite3.connect("mytools.db")
df = pd.read_sql_query(sql, con)
con.close()

print("=> Histogram of Rainfall:")
print(df)
```

列表 4.31 以两个导入语句开始，然后初始化字符串变量 `sql`，其中包含涉及 `rainfall` 表的 SQL 语句。接下来，变量 `con` 被初始化为连接到 `mytools.db` 数据库的数据库连接。

列表 4.31 的下一部分调用 `read_sql_query()` 方法读取降雨表的全部内容，并将该数据填充到 DataFrame `df` 中。最后，关闭连接并打印 `df` 的内容。现在运行列表 4.31 中的代码，你将看到以下输出：

```py
=> Histogram of Rainfall:
   cent_floor  count
0           0     27
1          10     14
2          20      9
3          30      9
4          40      3
5          50      2
6          60      1
```

如果你想用一个变量替换值 `10.00`，可以使用以下代码片段：

```py
factor = 10.00
sql = "SELECT cast(centimeters/"+str(factor)+" as
int)*"+str(factor)+" as cent_floor, count(*) as count FROM
rainfall GROUP by 1 ORDER by 1;"
```

然而，前面的样式对于更长和更复杂的 SQL 语句可能会很快变得繁琐。

### 基于 sqlite3 表数据的直方图（2）

列表 4.32 显示了 `rainfall_hist2.py` 的内容，展示了如何定义一个简单的 SQL 查询以根据降雨表的数据创建直方图。

**列表 4.32：`rainfall_hist2.py`**
