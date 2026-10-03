
# 可视化数值变量与分类变量之间的关系

`sns.boxplot(x="Gender", y="Income", data=data)`

`plt.xlabel("Gender")`

`plt.ylabel("Income")`

`plt.title("Income by Gender")`

# 显示图表

`plt.show()`

## 9.5 数据可视化最佳实践

在创建数据可视化时，遵循最佳实践至关重要，以确保可视化清晰、信息丰富且易于理解：

- **选择正确的图表类型：** 选择最能代表数据和您想要传达信息的图表类型。
- **标注坐标轴并添加标题：** 清晰地标注坐标轴，并为可视化添加信息丰富的标题。
- **明智地使用颜色：** 使用颜色来突出重要信息，但避免使用过多可能使观众困惑的颜色。
- **避免图表垃圾：** 消除图表中不传递信息的多余元素。
- **提供上下文：** 提供上下文和解释，以帮助观众理解可视化。
- **确保可访问性：** 确保可视化对所有人都是可访问的，包括有视觉障碍的人。

## 9.6 结论

在本章中，我们探讨了使用 Python 进行数据分析和可视化。我们学习了如何使用 `NumPy` 和 `Pandas` 等库进行数据操作和分析。此外，我们还探索了 `Matplotlib` 和 `Seaborn` 等数据可视化库，以创建富有洞察力和信息丰富的图表。

数据分析和可视化是强大的工具，使我们能够理解数据、得出有意义的结论并有效地传达发现。通过利用 Python 的数据分析和可视化能力，我们可以释放数据的潜力，并在各个领域做出明智的决策。

# 第 10 章：在 Python 中使用数据库和 SQL

在本章中，我们将探讨在 Python 中使用数据库和 SQL。数据库对于数据存储和检索至关重要，而 SQL（结构化查询语言）是管理和操作关系数据库中数据的强大工具。Python 提供了多个库，如 `SQLite3`、`MySQL Connector` 和 `SQLAlchemy`，使我们能够与数据库交互并无缝执行 SQL 操作。通过利用这些库，我们可以高效地存储和检索数据，使我们的应用程序更加健壮和数据驱动。

## 10.1 数据库和 SQL 简介

### 10.1.1 什么是数据库？

数据库是数据的结构化集合，其组织方式允许高效地存储、检索和操作数据。数据库广泛应用于应用程序中以存储和管理数据。

### 10.1.2 什么是 SQL？

SQL（结构化查询语言）是用于管理关系数据库的标准语言。它允许我们通过执行各种操作（如创建、修改和查询数据）与数据库进行交互。

## 10.2 Python 中的 SQLite 数据库

SQLite 是一个轻量级、无服务器的数据库引擎，易于使用，不需要任何额外的设置或配置。Python 内置支持 `sqlite3`，使其成为中小型应用程序的理想选择。

### 10.2.1 连接到 SQLite 数据库

要在 Python 中使用 SQLite 数据库，我们需要导入 `sqlite3` 模块并建立与数据库的连接。

```python
import sqlite3

# Establishing a connection to the database (creates a new database if it doesn't exist)
connection = sqlite3.connect("example.db")

# Creating a cursor object to execute SQL commands
cursor = connection.cursor()
```

### 10.2.2 创建表

我们可以使用 SQL 的 `CREATE TABLE` 命令在数据库中创建表。

```python
# Creating a table
cursor.execute('''CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER NOT NULL)''')

# Committing the changes and closing the connection
connection.commit()
connection.close()
```

### 10.2.3 插入数据

我们可以使用 SQL 的 `INSERT INTO` 命令将数据插入表中。

```python
# Inserting data into the table
cursor.execute("INSERT INTO students (name, age) VALUES (?, ?)", ("John", 25))
cursor.execute("INSERT INTO students (name, age) VALUES (?, ?)", ("Alice", 22))

# Committing the changes and closing the connection
connection.commit()
connection.close()
```

### 10.2.4 查询数据

我们可以使用 SQL 的 `SELECT` 命令从表中检索数据。

```python
# Querying data from the table
cursor.execute("SELECT * FROM students")
rows = cursor.fetchall()

# Displaying the retrieved data
for row in rows:
    print(row)

# Closing the connection
connection.close()
```

## 10.3 Python 中的 MySQL 数据库

MySQL 是一个流行的开源关系数据库管理系统。要在 Python 中使用 MySQL 数据库，我们需要安装 `mysql-connector-python` 库。

### 10.3.1 连接到 MySQL 数据库

要连接到 MySQL 数据库，我们需要导入 `mysql.connector` 模块并使用适当的凭据建立连接。

```python
import mysql.connector

# Establishing a connection to the MySQL database
connection = mysql.connector.connect(
    host="localhost",
    user="username",
    password="password",
    database="database_name"
)

# Creating a cursor object to execute SQL commands
cursor = connection.cursor()
```

### 10.3.2 创建表

我们可以使用 SQL 的 `CREATE TABLE` 命令在 MySQL 数据库中创建表，类似于 SQLite。

```python
# Creating a table
cursor.execute('''CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    age INT NOT NULL)''')

# Committing the changes and closing the connection
connection.commit()
connection.close()
```

### 10.3.3 插入数据

我们可以使用 SQL 的 `INSERT INTO` 命令将数据插入 MySQL 表中，类似于 SQLite。

```python
# Inserting data into the table
cursor.execute("INSERT INTO employees (name, age) VALUES (%s, %s)", ("John", 25))
cursor.execute("INSERT INTO employees (name, age) VALUES (%s, %s)", ("Alice", 22))

# Committing the changes and closing the connection
connection.commit()
connection.close()
```

### 10.3.4 查询数据

我们可以使用 SQL 的 `SELECT` 命令从 MySQL 表中检索数据，类似于 SQLite。

```python
# Querying data from the table
cursor.execute("SELECT * FROM employees")
rows = cursor.fetchall()

# Displaying the retrieved data
for row in rows:
    print(row)

# Closing the connection
connection.close()
```

## 10.4 用于数据库交互的 SQLAlchemy

SQLAlchemy 是一个流行的 Python SQL 工具包和对象关系映射（ORM）库。它提供了一个高级的、符合 Python 风格的接口来与数据库交互，允许我们使用 Python 类和对象而不是原始 SQL 来与数据库交互。

### 10.4.1 安装 SQLAlchemy

要使用 SQLAlchemy，我们首先需要安装该库。

```bash
pip install sqlalchemy
```

### 10.4.2 使用 SQLAlchemy 连接到数据库

要使用 SQLAlchemy 连接到数据库，我们需要创建一个管理数据库连接的 `Engine` 对象。

```python
from sqlalchemy import create_engine

# Creating an engine to connect to the database
engine = create_engine("sqlite:///example.db")
```

### 10.4.3 使用 SQLAlchemy 创建表

使用 SQLAlchemy，我们可以使用 Python 类定义数据库表，并使用 `create_all()` 方法创建它们。

```python
from sqlalchemy import Column, Integer, String, create_engine
from sqlalchemy.ext.declarative import declarative_base

# Creating a base class for declarative class definitions
Base = declarative_base()

# Defining the Employee class to represent the 'employees' table
class Employee(Base):
    __tablename__ = 'employees'
    id = Column(Integer, primary_key=True, autoincrement=True)
    name = Column(String(255), nullable=False)
    age = Column(Integer, nullable=False)

# Creating the 'employees' table
Base.metadata.create_all(engine)
```

### 10.4.4 使用 SQLAlchemy 插入数据

我们可以使用 SQLAlchemy 的 `Session` 对象将数据插入表中。

```python
from sqlalchemy.orm import sessionmaker

# Creating a session
Session = sessionmaker(bind=engine)
session = Session()

# Creating a new employee record
new_employee = Employee(name="John Doe", age=30)

# Adding the record to the session and committing
session.add(new_employee)
session.commit()
```

### 10.4.5 使用 SQLAlchemy 查询数据

我们可以使用 SQLAlchemy 的 `Session` 对象和查询 API 从表中检索数据。

```python
# Querying data from the table
employees = session.query(Employee).all()

# Displaying the retrieved data
for employee in employees:
    print(employee.name, employee.age)

# Closing the session
session.close()
```

## 10.5 总结

在本章中，我们探讨了如何在 Python 中使用数据库和 SQL。我们学习了如何连接 SQLite 和 MySQL 数据库、执行 SQL 操作，以及使用原始 SQL 查询与数据库交互。此外，我们还探索了 SQLAlchemy 库，它提供了一个用于数据库操作的高级接口，允许我们使用 Python 类和对象与数据库无缝交互。

在 Python 中使用数据库和 SQL 使我们能够高效地存储和检索数据，使我们的应用程序更加健壮和数据驱动。通过利用数据库和 SQL 的强大功能，我们可以构建能够有效处理数据并做出明智决策的数据驱动型应用程序。

# 第 11 章：使用 Python 的机器学习技术

在本章中，我们将探讨使用 Python 的各种机器学习技术。机器学习是人工智能的一个子集，它使计算机能够从数据中学习模式并进行预测，而无需进行显式编程。Python 提供了丰富的库生态系统，包括 Scikit-learn、TensorFlow 和 Keras，这些库使得实现机器学习算法和构建智能模型变得容易。通过利用这些库，我们可以处理各种机器学习任务并创建强大的预测模型。

## 11.1 机器学习简介

### 11.1.1 什么是机器学习？

机器学习是一个使计算机能够从数据中学习并随着时间的推移提高其性能的研究领域。它涉及构建能够从数据中学习模式，并根据新的、未见过的数据进行预测或决策的算法和模型。

### 11.1.2 机器学习的类型

机器学习主要有三种类型：

1. **监督学习：** 模型在标记的数据集上进行训练，其中输入和相应的输出都是已知的。目标是学习输入和输出之间的映射关系，以便对新的、未见过的数据进行预测。
2. **无监督学习：** 模型在未标记的数据集上进行训练，其中只有输入数据可用。目标是发现数据中的模式、关系或结构。
3. **强化学习：** 模型通过与环境的交互进行学习，并根据其行为接收以奖励或惩罚形式的反馈。

## 11.2 使用 Scikit-learn 进行监督学习

Scikit-learn 是 Python 中一个流行的机器学习库，提供了广泛的监督学习算法。让我们通过示例来探讨一些常见的监督学习算法。

### 11.2.1 线性回归

线性回归是一种用于回归任务的简单算法，其目标是预测连续的数值。让我们看一个使用 Scikit-learn 进行线性回归的示例：

```python
import numpy as np
from sklearn.linear_model import LinearRegression

# 示例数据
X = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)
y = np.array([2, 4, 5, 4, 5])

# 创建线性回归模型
model = LinearRegression()

# 将模型拟合到数据
model.fit(X, y)

# 对新数据进行预测
new_data = np.array([6, 7, 8]).reshape(-1, 1)
predictions = model.predict(new_data)

print("Predictions:", predictions)
```

### 11.2.2 决策树

决策树是一种通用的算法，可用于分类和回归任务。它们根据特征值将数据划分为更小的子集以进行预测。让我们看一个使用 Scikit-learn 进行决策树分类的示例：

```python
import numpy as np
from sklearn.datasets import load_iris
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# 加载鸢尾花数据集
data = load_iris()
X, y = data.data, data.target

# 将数据划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 创建决策树分类器
classifier = DecisionTreeClassifier()

# 将模型拟合到训练数据
classifier.fit(X_train, y_train)

# 对测试数据进行预测
predictions = classifier.predict(X_test)

# 计算模型的准确率
accuracy = accuracy_score(y_test, predictions)

print("Accuracy:", accuracy)
```

### 11.2.3 支持向量机 (SVM)

支持向量机是一种强大的算法，可用于分类和回归任务。它们找到一个能最好地将数据分隔成不同类别的超平面。让我们看一个使用 Scikit-learn 进行 SVM 分类的示例：

```python
import numpy as np
from sklearn.datasets import load_iris
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# 加载鸢尾花数据集
data = load_iris()
X, y = data.data, data.target

# 将数据划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 创建 SVM 分类器
classifier = SVC()

# 将模型拟合到训练数据
classifier.fit(X_train, y_train)

# 对测试数据进行预测
predictions = classifier.predict(X_test)

# 计算模型的准确率
accuracy = accuracy_score(y_test, predictions)

print("Accuracy:", accuracy)
```
