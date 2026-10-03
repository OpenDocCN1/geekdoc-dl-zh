
当涉及到程序输出的呈现时，有多种方法可供选择。数据可以以易于人类阅读的格式显示，也可以写入文件以供将来参考，甚至可以按照要求以特定格式呈现。通常，用户希望对输出格式有更大的控制权，而不仅仅是打印以空格分隔的值。为此，有几种技术和方法可以根据特定要求格式化输出。

- 要使用格式化字符串字面量，请在字符串的开头引号或三引号前加上 `f` 或 `F`。
- 字符串的 `str.format()` 方法有助于用户创建更美观的输出。
- 用户可以使用字符串切片和连接操作来完成所有字符串处理，以创建用户想要的任何布局。字符串类型有一些方法可以执行有用的操作，将字符串填充到给定的列宽。

## 使用字符串取模运算符（%）格式化输出

Python 中的 `%` 运算符可用于字符串格式化。它的操作类似于 C 语言中的 `printf()` 风格格式，其中格式在左侧参数中指定，并应用于右侧参数。虽然 Python 没有 `printf()` 函数，但它包含了传统打印的功能。为了实现这一点，字符串类重载了取模运算符（`%`），使其能够执行字符串格式化。因此，它通常被称为字符串取模运算符或模运算符。字符串取模运算符（`%`）在 Python（3.x）中仍然可用，并且仍然被广泛使用。然而，旧式的格式化已从语言中逐步淘汰。

```python
# Python program showing how to use
# string modulo operator(%) to print
# fancier output

# print integer and float value
print("Geeks : %2d, Portal : %5.2f" % (1, 05.333))

# print integer value
print("Total students : %3d, Boys : %2d" % (240, 120))

# print octal value
print("%7.3o" % (25))

# print exponential value
print("%10.3E" % (356.08977))
```

输出：

```
Geeks : 1, Portal : 5.33
Total students : 240, Boys : 120
031
3.561E+02
```

在我们的示例中有两个这样的占位符：`%2d` 和 `%5.2f`。格式占位符的一般语法是：

`%[flags][width][.precision]type`

让我们看看示例中的占位符。

- 第一个占位符 `%2d` 用于我们元组的第一个组件，即整数 1。该数字将用 2 个字符打印。由于 1 只有一位数字，输出前会填充 1 个前导空格。
- 第二个 `%5.2f` 是浮点数的格式描述。与其他占位符一样，它以 `%` 字符开头。后面是字符串应包含的总位数。这个数字包括小数点和所有数字，即小数点前和小数点后的数字。
- 我们的浮点数 05.333 必须格式化为 5 个字符。数字的小数部分或精度设置为 2，即我们占位符中 `.` 后面的数字。最后，我们占位符的最后一个字符 `f` 代表 `float`。

## 使用 `format()` 方法格式化输出

```python
# Python program showing
# use of format() method

# using format() method
print('I love {} for "{}!"'.format('micheal', 'micheal'))

# using format() method and referring
# a position of the object
print('{0} and {1}'.format('micheal', 'Portal'))

print('{1} and {0}'.format('micheal', 'Portal'))

# the above formatting can also be done by using f-Strings
# Although, this features work only with python 3.6 or above.

print(f"I love {'micheal'} for "{'micheal'}!")

# using format() method and referring
# a position of the object
print(f"{'micheal'} and {'Portal'}")
```

`format()` 方法在 Python 2.6 中引入。它提供了一种替代的字符串格式化方法，需要更多的手动操作。在 `format()` 方法中，用户使用花括号 `{}` 来指示变量将被替换的位置，他们还可以提供额外的格式化指令。然而，用户必须提供必要的信息才能进行格式化。此方法允许使用位置格式化在输出中连接元素。

例如：

代码 1：

输出：

```
I love micheal for " micheal!"
micheal and Portal
Portal and micheal
I love micheal for "micheal!"
micheal and Portal
```

由花括号 `{}` 表示的格式字段及其内部的字符，将被传递给 `format()` 方法的对象替换。这些对象根据其位置被替换到相应的格式字段中。通过在括号内使用数字，可以引用传递给 `format()` 方法的对象的位置，从而实现精确的替换和格式化。

```python
# Python program showing
# a use of format() method

# combining positional and keyword arguments
print('Number one portal is {0}, {1}, and {other}.'
      .format('micheal', 'For', other='micheal'))

# using format() method with number
print("micheal :{0:2d}, Portal :{1:8.2f}".
      format(12, 00.546))

# Changing positional argument
print("Second argument: {1:3d}, first one: {0:7.2f}".
      format(47.42, 11))

print("micheal: {a:5d}, Portal: {p:8.2f}".
      format(a=453, p=59.058))
```

代码 2：

输出：

```
Number one portal is micheal, For, and micheal.
Micheal :12, Portal :  0.55
Second argument: 11, first one:  47.42
```

```python
# Python program to
# show format() is
# used in dictionary

tab = {'micheal': 4127, 'for': 4098, 'micheal': 8637678}

# using format() in dictionary
print('micheal: {0[micheal]:d}; For: {0[for]:d}; '
      'micheal: {0[micheal]:d}'.format(tab))

data = dict(fun="michealmick", adj="Portal")

# using format() in dictionary
print("I love {fun} computer {adj}".format(**data))
```

输出：

```
micheal: 453,
Portal: 59.06
```

代码 3：

输出：

```
Micheal: 4127; For: 4098; micheal: 8637678
I love michealmick computer Portal
```

## 使用字符串方法格式化输出

所示输出使用字符串切片和连接操作进行格式化。字符串数据类型提供了几种有助于实现更复杂输出格式化的方法。其中一些方法包括 `str.ljust()`、`str.rjust()` 和 `str.center()`，它们分别有助于将文本对齐到给定宽度的左侧、右侧或中心。通过利用这些方法，可以增强输出的视觉呈现和格式化。

```python
# Python program to
# format a output using
# string() method

cstr = "I love michealmick"

# Printing the center aligned
# string with fillchr
print("Center aligned string with fillchr: ")
print(cstr.center(40, '#'))

# Printing the left aligned
# string with "-" padding
print("The left aligned string is : ")
print(cstr.ljust(40, '-'))

# Printing the right aligned string
# with "-" padding
print("The right aligned string is : ")
print(cstr.rjust(40, '-'))
```

输出：

```
Center aligned string with fillchr:
############I love michealmick############
The left aligned string is :
I love michealmick------------------------
The right aligned string is :
------------------------I love michealmick
```

# 第三章：理解数据类型

数据类型是数据项的基本分类或归类，概述了值的具体性质以及可以对每个数据实体执行的允许操作。在 Python 编程中，由于其面向对象的特性，数据类型本质上表示为类，而变量则充当从这些类派生的实例或对象。Python 包含一系列标准或内置数据类型，包括以下内容：

- 数值类型
- 序列类型
- 布尔类型
- 集合
- 字典
- 二进制类型（`memoryview`、`bytearray`、`bytes`）

## `type()` 函数

`type()` 方法用于声明各种数据类型的值并检查其数据类型。考虑以下场景。

```python
# DataType Output: str
x = "Hello World"
# DataType Output: int
x = 50
# DataType Output: float
x = 60.5
# DataType Output: complex
x = 3j
# DataType Output: list
x = ["micheal", "for", "micheal"]
# DataType Output: tuple
x = ("micheal", "for", "micheal")
# DataType Output: range
x = range(10)
# DataType Output: dict
x = {"name": "Suraj", "age": 24}
# DataType Output: set
x = {"micheal", "for", "micheal"}
# DataType Output: frozenset
x = frozenset({"micheal", "for", "micheal"})
# DataType Output: bool
x = True
# DataType Output: bytes
x = b"micheal"
# DataType Output: bytearray
x = bytearray(4)
# DataType Output: memoryview
x = memoryview(bytes(6))
# DataType Output: NoneType
x = None
```

## Python 中的数值数据类型

在 Python 中，数值数据类型表示具有数值的数据。整数、浮点数甚至复数都可以用来表示数值。在 Python 中，这些值被定义为 `Python int`、`Python float` 和 `Python complex` 类。

- 整数 – `int` 类表示此值。它包含正或负的整数（没有分数或小数）。在 Python 中，整数的长度没有限制。
- 浮点数 – `float` 类表示此值。它是实数的浮点表示。使用小数点来指定它。要表示科学计数法，可以插入字母 `e` 或 `E`，后跟正数或负数。
- 复数 – `complex` 类表示复数。公式为（实部）+（虚部）`j`。例如，`2+3j`。

注意 – `type()` 函数用于确定数据类型。

```python
# Python program to
# demonstrate numeric value

a = 5
print("Type of a: ", type(a))

b = 5.0
print("\nType of b: ", type(b))

c = 2 + 4j
print("\nType of c: ", type(c))
```

输出：

```
Type of a: <class 'int'>
Type of b: <class 'float'>
Type of c: <class 'complex'>
```

## Python 中的序列数据类型

在 Python 中，序列数据类型是相关或不相关数据类型的有序集合。序列能够以结构化和高效的方式存储多个变量。Python 有几种类型：

- Python 列表
- Python 字符串
- Python 元组

### 字符串数据类型

Python 中的字符串是表示 Unicode 字符的字节数组。字符串是用单引号、双引号或三引号括起来的一个或多个字符的组合。Python 中没有字符数据类型；字符是长度为 1 的字符串。`str` 类表示它。

### 创建字符串

Python 中的字符串可以使用单引号、双引号甚至三引号来构造。

```python
# Python Program for
# Creation of String
# Creating a String
# with single Quotes
String1 = 'Welcome to the micheal World'
print("String with the use of Single Quotes: ")
print(String1)
# Creating a String
# with double Quotes
String1 = "I'm a micheal"
print("\nString with the use of Double Quotes: ")
print(String1)
print(type(String1))
# Creating a String
# with triple Quotes
String1 = """I'm a micheal and I live in a world of "micheal""" 
print("\nString with the use of Triple Quotes: ")
print(String1)
print(type(String1))
# Creating String with triple
# Quotes allows multiple lines
String1 = """micheal
    For
    Life"""
print("\nCreating a multiline String: ")
print(String1)
```

输出：

```
String with the use of Single Quotes:
Welcome to the micheal World
String with the use of Double Quotes:
I'm a micheal
<class 'str'>
String with the use of Triple Quotes:
I'm a micheal and I live in a world of "Geeks"
<class 'str'>
Creating a multiline String:
Micheal
    For
    Life
```

#### 访问字符串的元素

在 Python 中，可以使用索引函数获取字符串的各个字符。负索引允许使用负地址引用来从字符串的末尾访问字符，例如，`-1` 对应最后一个字符，`-2` 指倒数第二个字符，依此类推。

```python
# Python Program to Access
# characters of String

String1 = "michealmick"
print("Initial String: ")
print(String1)

# Printing First character
print("\nFirst character of String is: ")
print(String1[0])

# Printing Last character
print("\nLast character of String is: ")
print(String1[-1])
```

输出：

```
Initial String:
michealmick
First character of String is:
G
Last character of String is:
S
```

### 列表数据类型

列表是数据的有序集合，类似于其他语言中的数组。它非常灵活，因为列表中的元素不必是相同的类型。

#### 创建列表
