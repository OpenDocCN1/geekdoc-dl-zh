
# 使用 Kaggle API 下载数据集

首先，使用 Kaggle API 搜索数据集：

```py
!kaggle datasets list -s {KEYWORD}
```

然后使用以下命令下载数据集：

```py
!kaggle datasets download -d {DATASET NAME} -p /content/kaggle/
```

数据集将被下载，并在指定的路径中可用（在本例中为`/content/kaggle/`）。

# 从 Google Colab 访问 MySQL 数据库

1. 您需要导入预先安装的`sqlalchemy`库来使用关系数据库：

```py
import sqlalchemy
```

2. 输入连接详细信息并创建引擎：

```py
HOSTNAME = 'ENTER_HOSTNAME'
USER = 'ENTER_USERNAME'
PASSWORD = 'ENTER_PASSWORD'
DATABASE = 'ENTER_DATABASE_NAME'

connection_string = f'mysql+pymysql://{MYSQL_USER}:{MYSQL_PASSWORD}@{MYSQL_HOSTNAME}/{MYSQL_DATABASE}'

engine = sqlalchemy.create_engine(connection_string)
```

3. 最后，只需创建 SQL 查询，并使用`pd.read_sql_query()`将查询结果加载到 dataframe 中：

```py
query = f"SELECT * FROM {DATABASE}.{TABLE}"

import pandas as pd
df = pd.read_sql_query(query, engine)
```

# Google Colab 在处理文件时的局限性

使用 Colab 时要记住的一个重要警告是，你上传到它的文件不会永远可用。Colab 是一个临时环境，空闲超时为 90 分钟，绝对超时为 12 小时。这意味着，如果运行时已经空闲了 90 分钟，或者已经使用了 12 个小时，它将断开连接。断开连接时，您会丢失所有的变量、状态、已安装的软件包和文件，并在重新连接时连接到一个全新的干净的环境。

此外，Colab 的磁盘空间限制为 108 GB，其中只有 77 GB 可供用户使用。虽然这对于大多数任务来说应该足够了，但是在处理像图像或视频数据这样的大型数据集时，请记住这一点。

# 结论

对于那些想要利用 GPU 等高端计算资源的能力，而不受价格限制的个人来说，Google Colab 是一个很好的工具。

在本文中，我们已经介绍了通过在 Google Colab 中读取外部文件或数据以及从 Google Colab 向这些外部数据源写入数据来增强 Google Colab 体验的大多数方法。

根据您的用例，或者您的数据架构是如何建立的，您可以很容易地应用上述方法将您的数据源直接连接到 Colab，并开始编码！

## 其他资源
