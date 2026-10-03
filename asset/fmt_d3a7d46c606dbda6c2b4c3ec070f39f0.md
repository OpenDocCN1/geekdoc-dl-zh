
```python
"Python's strings"     # "Python's strings"
```

Python 会插值某些反斜杠序列，如`\n`或`\t`。例如，`\n`被解释为换行符，`\t`被解释为制表符。表 2.1 展示了转义序列及其含义的列表。

**表 2.1 Python 中的转义序列**

| 序列 | 描述 | 序列 | 描述 |
| --- | --- | --- | --- |
| `\t` | 制表符 | `\100` | 八进制 ASCII，三位数字，此处为 @ |
| `\n` | 换行符 | `\x40` | 十六进制 ASCII，两位数字，此处为 @ |
| `\r` | 回车符 | `\N{COMMERCIAL AT}` | Unicode 名称，此处为 @ |
| `\f` | 换页符 | `\u0152` | Unicode 码点，16 位，此处为 Œ |
| `\b` | 退格符 | `\U00000152` | Unicode 码点，32 位，此处为 Œ |
| `\a` | 响铃符 |   |   |
| `\'` | 单引号 |   |   |
| `\"` | 双引号 |   |   |
| `\\` | 反斜杠 |   |   |

表 2.1 的右列列出了使用 ASCII 和 Unicode 标准表示字符的数值。`\N{name}`名称以及`\uxxxx`和`\Uxxxxxxxx`序列使我们能够通过 Unicode 名称（如*Ö*和*Œ*，分别为`\N{LATIN CAPITAL LETTER O WITH DIAERESIS}`和`\N{LATIN CAPITAL LIGATURE OE}`）或其码点（`\u00D6`和`\u0152`）来指定任何字符。我们将在第 4 章*编码与注解方案*中回顾 ASCII 和 Unicode 方案。我们也可以使用`\ooo`八进制和`\xhh`十六进制序列：

```
'\N{COMMERCIAL AT}'    # '@''\x40'                 # '@''\100'                 # '@''\u0152'               # 'Œ'
```

如果我们想将反斜杠视为普通字符，可以在字符串前添加`r`前缀（原始字符串），如下所示：

```
r'\N{COMMERCIAL AT}'    # '\\N{COMMERCIAL AT}'r'\x40'                 # '\\x40'r'\100'                 # '\\100'r'\u0152'               # '\\u0152'
```

这些原始字符串对于编写正则表达式很有用；参见第 3.​4 节。

### 2.4.5 格式化字符串

Python 可以在字符串内插值变量。这个过程称为格式化，使用`str.format()`函数。变量在字符串中的位置由花括号`{}`给出，它们将被`format()`中的参数按相同顺序替换，如下所示：

```
begin = 'my''{} string {}'.format(begin, 'is empty')                                     # 'my string is empty'
```

`format()`有许多选项，例如通过索引重新排序参数：

```
begin = 'my''{1} string {0}'.format('is empty', begin)                                     # 'my string is empty'
```

如果输入字符串包含花括号，我们通过加倍来转义它们：`{{`表示字面量`{`，`}}`表示`}`。

## 2.5 数据标识与类型

Python 使用对象来建模数据。这意味着我们到目前为止使用的所有变量都引用对象。每个 Python 对象都有一个标识、一个值和一个类型来对其进行分类。标识是一个在运行时创建对象时分配给对象的唯一编号，因此没有歧义。类型定义了我们可以对这个对象应用什么操作。

我们使用`id()`函数返回对象标识，使用`type()`返回其类型。`12`的相应值、标识和类型是：

```
12              # 12id(12)          # 140390267284112type(12)        # <class 'int'>
```

当我们把对象赋值给`a`（或将 Python 对象`12`命名为`a`）时，我们有相同的标识：

```
a = 12id(a)           # 140390267284112type(a)         # <class 'int'>
```

标识值是唯一的，但它将取决于程序运行的机器。

除了整数`int`，原始类型还包括：

*   浮点数`float`。
*   布尔类型`bool`，其值为`True`和`False`；
*   `None`类型，其唯一成员是`None`值，等同于 C 或 Java 中的`null`；

一些例子：

```
type(12.0)          # <class 'float'>type(True)         # <class 'bool'>type(1 < 2)        # <class 'bool'>type(None)         # <class 'NoneType'>
```

我们还看到了由 Unicode 字符序列组成的`str`字符串数据类型：

```
id('12')           # 140388663362928type('12')         # <class 'str'>alphabet           # 'abcdefghijklmnopqrstuvwxyz'id(alphabet)       # 140389733251552type(alphabet)     # <class 'str'>
```

Python 支持使用类型名称作为函数（如`int()`或`str()`）进行类型转换。当转换不可能时，Python 会抛出错误：

```
int('12')          # 12str(12)            # '12'int('12.0')        # ValueErrorint(alphabet)      # ValueErrorint(True)          # 1int(False)         # 0bool(7)            # Truebool(0)            # Falsebool(None)         # False
```

与其他编程语言一样，布尔值`True`和`False`在其他类型中有同义词：

**False**：

`int`：`0`，`float`：`0.0`，在 none 类型中，`None`。空数据结构通常是`False`的同义词，如空字符串（`str`）`''`和空列表`[]`；

**True**：

其余所有。

## 2.6 数据结构

### 2.6.1 列表

Python 中的列表是可以容纳任意数量、任意类型元素的数据结构。与字符串一样，每个元素都有一个位置，我们可以通过位置索引读取数据。我们也可以将数据写入特定索引，当元素被追加、插入或删除时，列表会自动增长或收缩。Python 在没有任何程序员干预的情况下管理内存。

以下是一些列表示例：

```
list1 = []         # An empty listlist1 = list()     # Another way to create an empty listlist2 = [1, 2, 3]  # List containing 1, 2, and 3
```

及其 Python 类型：

```
type(list2)        # <class 'list'>
```

读取或写入列表位置的值是通过方括号内的索引完成的，从`0`开始。如果读取或赋值给一个不存在的位置，Python 会返回索引错误：

```
list2[1]           # 2list2[1] = 8list2              # [1, 8, 3]list2[4]           # Index error
```

列表可以包含不同类型的元素：

```
var1 = 3.14var2 = 'my string'list3 = [1, var1, 'Prolog', var2]list3              # [1, 3.14, 'Prolog', 'my string']
```

与字符串一样，我们可以使用切片从列表中提取子列表。语法相同，但与字符串不同，我们也可以将列表赋值给切片：

```
list3[1:3]        # [3.14, 'Prolog']list3[1:3] = [2.72, 'Perl', 'Python']list3             # [1, 2.72, 'Perl', 'Python', 'my string']
```

我们可以创建列表的列表：

```
list4 = [list2, list3]    # [[1, 8, 3], [1, 2.72, 'Perl', 'Python', 'my string']]
```

其中我们通过方括号内的一系列索引访问内部列表的元素：

```
list4[0][1]     # 8list4[1][3]     # 'Python'
```

我们也可以将完整列表赋值给变量，或将列表赋值给变量列表，如下所示：

```
list5 = list2[v1, v2, v3] = list5
```

其中`list5`和`list2`引用同一个列表，而`v1`、`v2`、`v3`分别包含`1`、`8`和`3`。

### 2.6.2 列表复制

语句`list5 = list2`创建了一个引用与`list2`相同列表的变量。实际上，`list5`和`list2`是同一对象的两个名称。要创建列表的新浅拷贝，我们需要使用`list.copy()`。例如

```
list6 = list2.copy()
```

创建了一个与`list2`具有相同初始内容的新列表。

我们可以通过这个简单的例子看到`copy()`是如何工作的：

```
list2                     # [1, 8, 3]list5                     # [1, 8, 3]  same as list2id(list2)                 # 140388791294656id(list5)                 # 140388791294656  same as list2list6 = list2.copy()      # [1, 8, 3]  initialized with                          #  the content of list2id(list6)                 # 140389740778688  new identity
```

此时，`list2`和`list6`只是相等，而`list2`和`list5`是相同的。我们使用`==`检查相等性，使用`is`检查同一性：

```
list2 == list5            # Truelist2 == list6            # Truelist2 is list5            # Truelist2 is list6            # False
```

在后续影响`list2`的操作中，`list6`将完全独立：

```
list2[1] = 2              # [1, 2, 3]list2                     # [1, 2, 3]list5                     # [1, 2, 3]  same as list2list6                     # [1, 8, 3]  independent list
```

请注意，`copy()`不会复制列表的内部对象，只复制标识：

```
id(list2)                 # 140388791294656id(list4.copy()[0])       # 140388791294656
```

这意味着如果我们修改`list2`的内容，`list4`的浅拷贝也会改变。

要创建列表的深拷贝或递归拷贝，我们需要使用`copy.deepcopy()`：

```
import copyid(copy.deepcopy(list4)[0])    # 140460465905280
```

现在深拷贝与原始对象完全独立，`list4`的第一个元素不再与`list2`相关。

### 2.6.3 内置列表操作和函数

列表有内置运算符和函数。与字符串一样，我们可以使用`+`和`*`运算符来连接和重复列表：

**列表操作**

`list2`                     # `[1, 2, 3]`

`list3[:-1]`                # `[1, 2.72, 'Perl', 'Python']`

`[1, 2, 3] + ['a', 'b']`    # `[1, 2, 3, 'a', 'b']`

`list2[:2] + list3[2:-1]`   # `[1, 2, 'Perl', 'Python']`

`list2 * 2`                 # `[1, 2, 3, 1, 2, 3]`

`[0.0] * 4`                 # 初始化一个包含四个 0.0 的列表

                            # `[0.0, 0.0, 0.0, 0.0]`

除了运算符，列表还包含以下函数：

*   `list.extend(elements)`：使用参数中传递的`elements`的元素扩展列表；
*   `list.append(element)`：将`element`追加到列表末尾；
*   `list.insert(idx, element)`：在索引`idx`处插入`element`；
*   `list.remove(value)`：删除`value`的第一次出现；
*   `list.pop(i)`：删除索引`i`处的元素并返回其值；如果没有索引，`list.pop()`取列表中的最后一个元素；
*   `del list[i]`：一条也删除索引`i`处元素的语句。此外，`del`可以删除切片、清空整个列表或删除列表变量；
*   `len()`：返回列表长度的函数；
*   `list.sort()`：对列表进行排序；
*   `sorted()`：返回已排序列表的函数。

一些示例：

`list2`                     # `[1, 2, 3]`

`len(list2)`                # `3`

`list2.extend([4, 5])`      # `[1, 2, 3, 4, 5]`

`list2.append(6)`           # `[1, 2, 3, 4, 5, 6]`

`list2.append([7, 8])`      # `[1, 2, 3, 4, 5, 6, [7, 8]]`

`list2.pop(-1)`             # `[1, 2, 3, 4, 5, 6]`

`list2.remove(1)`           # `[2, 3, 4, 5, 6]`

`list2.insert(0, 'a')`      # `['a', 2, 3, 4, 5, 6]`

要了解与类型相关的所有函数，我们可以使用`dir()`，如：

`dir(list)`

或

`dir(str)`

要获取特定类型或函数的帮助，我们可以使用`help`，如：

`help(list)`

和

`help(list.append)`

或阅读在线文档。

## 2.6.4 元组

元组是用括号括起来的序列。它们与列表非常相似，只是它们是不可变的。一旦创建，我们使用与列表相同的符号来访问元组的元素，包括切片。

```python
tuple1 = ()         # 一个空元组
tuple1 = tuple()    # 创建空元组的另一种方式
tuple2 = (1, 2, 3, 4)
tuple2[3]           # 4
tuple2[1:4]         # (2, 3, 4)
tuple2[3] = 8       # 类型错误：元组是不可变的
```

括号括起一个项目可能是有歧义的，例如`(1)`，因为它已经表示一个算术表达式。这就是为什么包含一个项目的元组需要一个尾随逗号：

```python
type((1))   # <class 'int'>            # 对应于整数 1 的算术表达式
type((1,))  # <class 'tuple'>          # 由一个项目组成的元组：整数 1
```

我们可以将列表转换为元组，将元组转换为列表：

```python
list7 = ['a', 'b', 'c']
tuple3 = tuple(list7) # 转换为元组：('a', 'b', 'c')
type(tuple3)          # <class 'tuple'>
list8 = list(tuple2)  # [1, 2, 3, 4]
tuple([1])            # (1,)                      # 转换为包含一个项目的元组
list((1,))            # [1]                       # 转换为包含一个项目的列表
```

元组可以包含不同类型的元素。如果内部元素是可变的，我们可以更改其值，如：
