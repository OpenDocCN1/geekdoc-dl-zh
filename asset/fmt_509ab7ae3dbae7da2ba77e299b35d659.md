
## IndexError

当引用超出当前数组或数据框范围的索引时，就会引发此错误。假设有一个包含300个值（行）的数组。如果你想遍历它们，并在每次循环中将数字1输入到下一个单元格（时间步长+1），解释器将引发`IndexError`，因为在最后一次循环中没有下一个单元格。

## ValueError

当你尝试使用无效参数调用函数时，就会引发此错误。例如，在调用函数时尝试将整数元素作为字符串传递。

## KeyError

当尝试访问数据框中不存在的元素时，就会发生此错误。例如，如果你的数据框中有三列，而你引用了一列不存在的列（可能是由于语法问题），你很可能会遇到`KeyError`。

## ZeroDivisionError

这个错误很直观，当尝试将一个数除以零时就会发生。

你可能还会遇到其他类型的错误。理解它们指的是什么很重要，这样你才能修复它们并让代码重新运行。

异常是可能不会对代码造成致命影响的错误，因为它们只显示警告，但不一定会终止代码。因此，异常发生在代码执行期间（与错误相反，错误是因为解释器无法执行代码而发生的）。要忽略某些异常（和错误），使用`try`和`except`关键字。当你确定处理异常不会改变代码的输出时，这很有用。

让我们举一个例子，创建一个函数，将时间序列的第一列除以第二列的下一个值。第一步是将时间序列定义为数据框或数组（或任何其他数据收集结构）：

```python
# Importing the required library to create an array
import numpy as np
# Creating a two-column list with 8 rows
my_time_series = [(1, 3),
                  (1, 4),
                  (1, 4),
                  (1, 6),
                  (1, 4),
                  (0, 2),
                  (1, 1),
                  (0, 6)]
# Transforming the list into an array
my_time_series = np.array(my_time_series)
```

现在，我们来编写一个除法函数，该函数将获取第一列中的任意值，并将其除以第二列中的下一个值：

```python
# 定义函数
def division(first_column, second_column):
    # 遍历已创建数组的长度
    for i in range(len(my_time_series)):
        # 除法运算并将结果存储在变量 x 中
        x = my_time_series[i, first_column] /
            my_time_series[i + 1, second_column]
        # 输出结果
        print(x)
# 调用函数
division(0, 1)
```

运行前面两个代码块将产生一个`IndexError`，因为在最后一次循环中，函数无法找到第二列的下一个值，因为它不存在：

```
IndexError: index 8 is out of bounds for axis 0 with size 8
```

通过`try`和`except`来修复这个问题，将忽略导致问题的最后一次计算，并返回预期的结果：

```python
# 定义函数
def division(first_column, second_column):
    # 遍历已创建数组的长度
    for i in range(len(my_time_series)):
        # 异常处理的第一部分
        try:
            # 除法运算并将结果存储在变量 x 中
            x = my_time_series[i, first_column] /
                my_time_series[i + 1, second_column]
            # 输出结果
            print(x)
        # 特定错误的异常处理
        except IndexError:
            # 忽略（跳过）错误
            pass
# 调用函数
division(0, 1)
```

输出如下：

```
0.25
0.25
0.16
0.25
0.50
0.00
0.16
```

## numpy 和 pandas 中的数据结构

你现在了解了什么是库，并且知道`numpy`和`pandas`是Python中用于操作、处理和导入数据的首选库。本节将讨论两者之间的区别，以及一些绝对能增强你数据分析工具箱的关键函数。但首先，让我们定义这两个库：

### numpy

`numpy`是numerical Python的缩写，它是一个Python库，允许处理多维数组和矩阵。它提供了一个强大的接口，用于对数组和矩阵执行各种操作。

### pandas

`pandas`是panel data的缩写，它是一个Python库，允许处理数据框（一种表格数据类型）。它提供两种主要的数据结构：序列和数据框。*序列*是一个一维的类数组对象，可以容纳任何数据类型。*数据框*是一个二维的表格状结构，由行和列组成（类似于电子表格）。

这两个库在分析时间序列数据时都非常有用。数组只保存数值类型的数据，因此实际上不保存日期类型的数据。这可能是使用`pandas`而非`numpy`的一个优势，但两者都有其优势和相对的劣势。最终，这是一个选择问题。本书将优先使用`numpy`，因为它简单，并且下一章中的机器学习模型使用的是`sklearn`库，该库应用于数组。

> 在`numpy`和`pandas`之间切换需要转换时间序列类型。这是一个相对容易的任务，但有时可能会导致某些类型的数据（例如，日期数据）丢失。

在讨论它们的一些潜在功能之前，让我们先导入这两个库：

```python
import numpy as np
import pandas as pd
```

以下代码创建了两个具有两列和三行的时间序列。第一个时间序列名为`my_data_frame`，使用`pandas`库函数`pd.DataFrame`创建。第二个时间序列名为`my_array`，使用`numpy`库函数`np.array`创建：

```python
# 创建一个数据框
my_data_frame = pd.DataFrame({'first_column' : [1, 2, 3],
                             'second_column' : [4, 5, 6]})

# 创建一个数组
my_array = np.array([[1, 4], [2, 5], [3, 6]])
```

如图6-2所示，数据框具有真实的索引，并且可以有列名。数组只能保存一种类型的数据。

![](img/a1e5c5d79eba2ed48be421425cf1555d_182_0.png)

要在两种数据类型之间切换，你将使用与前面代码块中相同的两个函数：

```python
# 将 my_data_frame 转换为 my_new_array
my_new_array = np.array(my_data_frame)
# 将 my_array 转换为 my_new_data_frame
my_new_data_frame = pd.DataFrame(my_array)
```

现在，让我们来看一些在处理模型时会派上用场的实用函数。切片和连接是你必须掌握的过程，以便顺利进行数据分析。考虑以下数组：

```python
first_array = np.array([1, 2, 3, 5, 8, 13])
second_array = np.array([21, 34, 55, 89, 144, 233])
```

连接是将两个数据集通过行（`axis = 0`）或列（`axis = 1`）融合在一起的行为。让我们两种方式都做一下：

```python
# 重塑数组，使其在维度上兼容
first_array = np.reshape(first_array, (-1, 1))
second_array = np.reshape(second_array, (-1, 1))
# 按列连接两个数组
combined_array = np.concatenate((first_array, second_array), axis = 1)
# 按行连接两个数组
combined_array = np.concatenate((first_array, second_array), axis = 0)
```

现在让我们对数据框做同样的事情。考虑以下数据框：

```python
first_data_frame = pd.DataFrame({'first_column': [1, 2, 3],
                                'second_column': [4, 5, 6]})
second_data_frame = pd.DataFrame({'first_column': [7, 8, 9],
                                 'second_column': [10, 11, 12]})
```

当你想将数据组合成一个结构时，连接非常有用。以下是使用数据框完成此操作的方法（注意，这只是语法和函数来源的改变）：

```python
# 按列连接两个数据框
combined_data_frame = pd.concat([first_data_frame, second_data_frame],
                                axis = 1)
# 按行连接两个数据框
combined_data_frame = pd.concat([first_data_frame, second_data_frame],
                                axis = 0)
```

请记住，对于时间序列，*行*（水平单元格）代表一个时间步长（例如，每小时），其中包含所有数据，而*列*代表不同类型的数据（例如，金融工具的开盘价和收盘价）。现在让我们看看数组的切片技术：

```python
# 定义一个一维数组
my_array = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
# 引用数组的第一个值
my_array[0] # 输出 1
# 引用数组的最后一个值
my_array[-1] # 输出 10
# 引用数组的第六个值
my_array[6] # 输出 7
# 引用数组的前三个值
my_array[0:3] # 输出 array([1, 2, 3])
my_array[:3]  # 输出 array([1, 2, 3])
# 引用数组的最后三个值
my_array[-3:] # 输出 array([8, 9, 10])
# 引用从第二个值开始的所有值
my_array[1:] # 输出 array([2, 3, 4, 5, 6, 7, 8, 9, 10])
# 定义一个多维数组
my_array = np.array([[ 1,  2,  3,  4,  5],
                     [ 6,  7,  8,  9, 10],
                     [11, 12, 13, 14, 15]])
# 引用数组的第一个值和第二列
my_array[0, 1] # 输出 2
# 引用数组的最后一个值和最后一列
my_array[-1, -1] # 输出 15
# 引用数组的第三个值和倒数第二列
my_array[2, -2] # 输出 14
# 引用数组的前三个值和第四列
my_array[:, 2:4] # 输出 array([[3, 4], [8, 9], [13, 14]])
# 引用数组的最后两个值和第五列
my_array[-2:, 4] # 输出 array([10, 15])
# 引用所有值和所有列，直到第二行
my_array[:2, ] # 输出 array([[ 1, 2, 3, 4, 5], [6, 7, 8, 9, 10]])
# 引用最后一行和所有列
my_array[-1:, :] # 输出 array([[11, 12, 13, 14, 15]])
```

![](img/a1e5c5d79eba2ed48be421425cf1555d_184_0.png)

了解Python索引从零开始非常重要。这意味着要引用数据结构中的第一个元素，你需要将其索引引用为`index = 0`。同样值得注意的是，在范围中，最后一个元素是被排除的，这意味着数据结构中的前三个元素被引用为`[0, 3]`，这将给出索引为0、1和2的元素。

让我们看看数据框的相同操作，以便本节成为你想要操作数据结构时的迷你参考：

```python
# 定义一个一维数据框
my_df= pd.DataFrame({'first_column': [1, 2, 3, 4, 5,
                                      6, 7, 8, 9, 10]})

# 引用数据框的第一个值
my_df.iloc[0]['first_column'] # 输出 1

# 引用数据框的最后一个值
my_df.iloc[-1]['first_column'] # 输出 10

# 引用数据框的第六个值
my_df.iloc[6]['first_column'] # 输出 7

# 引用数据框的前三个值
my_df.iloc[0:3]['first_column'] # 输出 ([1, 2, 3])

# 引用数据框的最后三个值
my_df.iloc[-3:]['first_column'] # 输出 ([8, 9, 10])

# 引用从第二个值开始的所有值
my_df.iloc[1:]['first_column'] # 输出 ([2, 3, 4, 5, 6, 7, 8, 9, 10])

# 定义一个多维数据框
my_df  = pd.DataFrame({'first_column'  : [ 1,  6,  11],
                        'second_column' : [ 2,  7,  12],
                        'third_column'  : [ 3,  8,  13],
                        'fourth_column' : [ 4,  9,  14],
                        'fifth_column'  : [ 5, 10, 15]})

# 引用数据框的第一个值和第二列
my_df.iloc[0]['second_column'] # 输出 2

# 引用数据框的最后一个值和最后一列
my_df.iloc[-1]['fifth_column'] # 输出 15

# 引用数据框的第三个值和倒数第二列
my_df.iloc[2]['fourth_column'] # 输出 14

# 引用数据框的前三个值和第四列
my_df.iloc[:][['third_column', 'fourth_column']]

# 引用数据框的最后两个值和第五列
my_df.iloc[-2:]['fifth_column'] # 输出 ([10, 15])

# 引用所有值和所有列，直到第二行
my_df.iloc[:2,] # 输出 ([[ 1, 2, 3, 4, 5], [6, 7, 8, 9, 10]])

# 引用最后一行和所有列
my_df.iloc[-1:,]  # 输出 ([[11, 12, 13, 14, 15]])
```

![](img/a1e5c5d79eba2ed48be421425cf1555d_184_1.png)

尝试回到前面的章节，执行那里给出的代码。你现在应该有更扎实的理解了。

## 在Python中导入金融时间序列

本节讨论部署机器学习和深度学习算法的一个关键方面。它涉及运行模型和评估其性能所需的历史OHLC数据。

第一步是准备环境以及算法成功所需的一切。为此，你需要两个程序：

- 一个用于编写和执行代码的Python解释器。你已经完成了这一步。
- 一个用作数据库的图表和金融软件。本节将涵盖这部分内容。

对于图表基准，我使用MetaTrader 5，这是一个全球许多交易者使用的程序。MetaTrader 5与Spyder兼容，因此你应该从下载Spyder并熟悉其工作方式开始。

从官方网站下载并安装MetaTrader 5。你需要创建一个模拟账户，这只是一个使用虚拟资金的虚拟账户。*模拟*一词并非指使用期限有限，而是指它不使用真实资金。

要开设账户，请选择“文件” > “开设账户”，选择MetaQuotes Software Corp，然后单击“下一步”。然后选择第一个选项开设模拟账户；这将允许你交易虚拟资金。最后，输入一些基本信息，如你的姓名、电子邮件和账户类型。你不会收到验证请求或任何类型的确认，因为模拟账户应直接启动，让你可以看到图表。

图6-3显示了该平台的界面。默认情况下，MetaTrader 5不会显示其涵盖的所有市场，因此你需要使它们可访问以便导入和可视化（如有必要）。单击“查看”，单击“市场报价”，然后在新标签页中显示的任何符号上单击右键并选择“显示全部”。这样，你就可以看到包含更多市场的扩展列表。

在开始编码之前，你需要安装MetaTrader 5 Python集成库，以便稍后在Spyder中使用它。这很简单，只需一步。打开Anaconda提示符并输入：

```
pip install MetaTrader5
```

安装是允许你在解释器中使用为MetaTrader 5设计的Python模块和函数的桥梁。

![](img/a1e5c5d79eba2ed48be421425cf1555d_186_0.png)

图6-3. MetaTrader 5界面
