
```
17
88
ValueError: invalid literal for int() with base 10: '3.45'
'17.0'
-4.0
```

布尔值 `True` 和 `False` 可以分别转换为整数 `1` 和 `0`，因为 `1` 和 `0` 通常用于表示 `True` 和 `False`。虽然浮点数 `17.0` 和字符串变量 `"88"` 可以转换为整数，但字符串变量 `"3.45"` 不能转换为整数，因为它的小数点后有值。

你几乎可以将任何内容转换为字符串变量；例如，浮点数 `17.0` 可以转换为字符串变量 `"17.0"`。你也可以将任何整数转换为浮点数：例如，整数 `-4` 可以转换为浮点数 `-4.0`。

## 变量命名规则

变量命名存在某些规则，并非所有内容都可以用作变量名。变量名必须以字母（大写或小写）或下划线（`_`）开头。例如，你不能使用 `8python` 作为变量名，因为它以数字开头。

变量名可以包含的唯一特殊字符是下划线，因此不允许使用 `@` 或 `&` 等特殊字符。请参阅 Python 命名约定 https://www.python.org/dev/peps/pep-0008/#id34/。

变量名不能是 Python 关键字或 Python 内置函数。要获取所有关键字的列表，请在 Spyder 编辑器中运行以下两行代码：

```
from keyword import kwlist
print(kwlist)
```

输出是 Python 关键字的完整列表：

```
['False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break',
'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally',
'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal',
'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']
```

但是，变量名可以*包含*关键字。例如，`first_break` 和 `class1` 是有效的变量名，即使 `break` 和 `class` 不是。

变量名不应是 Python 内置函数。图 2-1 列出了这些函数，可以在 Python 文档 https://docs.python.org/3/library/functions.html 中找到。你最好熟悉该列表，并避免使用这些术语作为变量名。

> **注意** 关于 Python 内置函数及其定义的更多信息可以在 Python 文档中找到。

| | | 内置函数 | | |
|---|---|---|---|---|
| `abs()` | `delattr()` | `hash()` | `memoryview()` | `set()` |
| `all()` | `dict()` | `help()` | `min()` | `setattr()` |
| `any()` | `dir()` | `hex()` | `next()` | `slice()` |
| `ascii()` | `divmod()` | `id()` | `object()` | `sorted()` |
| `bin()` | `enumerate()` | `input()` | `oct()` | `staticmethod()` |
| `bool()` | `eval()` | `int()` | `open()` | `str()` |
| `breakpoint()` | `exec()` | `isinstance()` | `ord()` | `sum()` |
| `bytearray()` | `filter()` | `issubclass()` | `pow()` | `super()` |
| `bytes()` | `float()` | `iter()` | `print()` | `tuple()` |
| `callable()` | `format()` | `len()` | `property()` | `type()` |
| `chr()` | `frozenset()` | `list()` | `range()` | `vars()` |
| `classmethod()` | `getattr()` | `locals()` | `repr()` | `zip()` |
| `compile()` | `globals()` | `map()` | `reversed()` | `__import__()` |
| `complex()` | `hasattr()` | `max()` | `round()` | |

图 2-1：Python 内置函数列表

## 循环和条件执行

循环和条件语句让你在代码中做出决策，以便在特定事件发生时运行某些代码。

### 条件执行

`if` 语句允许你的代码根据条件是否满足来采取特定操作。考虑以下代码行：

```
x = 5
if x > 0:
    print('x is positive')
else:
    print('x is nonpositive')
```

这里，`x > 0` 是条件。如果 `x` 的值大于 0，则条件满足，脚本打印消息 `x is positive`。Python 中的条件语句总是在条件语句后需要一个冒号（`:`）。如果条件不满足，脚本将转到 `else` 分支并打印 `x is nonpositive`。

我们也可以使用 `elif` 关键字来设置多个条件。考虑以下代码：

```
x = 5
if x > 0:
    print('x is positive')
elif x == 0:
    print('x is zero')
else:
    print('x is negative')
```

Python 使用双等号（`==`）作为比较运算符，以区别于我们使用单等号（`=`）时的值赋值。此脚本有三种可能的结果，具体取决于满足哪个条件：`x is positive`、`x is zero` 或 `x is negative`。

如果我们需要超过三个条件，第一个条件必须跟在 `if` 语句之后，最后一个条件必须跟在 `else` 语句之后，所有中间条件都应使用 `elif` 关键字：

```
score = 88
if score >= 90:
    print('grade is A')
elif score >= 80:
    print('grade is B')
elif score >= 70:
    print('grade is C')
elif score >= 60:
    print('grade is D')
else:
    print('grade is F')
```

脚本根据分数值打印出字母等级：如果分数大于或等于 90，则为 A；如果不是，则如果分数高于 80，则为 B，依此类推。

### 循环

计算机的一大优势是能够以快速率重复执行相同任务。这在编程中被称为*循环*或*迭代*。Python 有两种循环类型：*while* 循环和 *for* 循环。

#### while 循环

*while* 循环用于在满足特定条件时执行一段代码块。这里我们使用 *while* 语句创建一个循环，每次循环时将变量 *n* 加 1，直到 *n* 达到 3。然后循环退出，脚本打印 *finished*。将其保存为 *whileloop.py*：

```
n = 0
while n < 3:
    n = n+1
    print(n)
print('finished')
```

我们首先将 *n* 赋值为 0。然后，脚本以条件 *n < 3* 开始 *while* 循环。只要条件满足，循环就会持续运行。注意冒号，它告诉 Python 将后续的缩进行作为循环的一部分。这些行将在每次循环运行时执行。最后一行没有缩进，仅在循环退出后运行。

在第一次迭代中，*n* 的值从 0 增加到 1，并打印出更新后的 *n* 值。在第二次迭代中，*n* 的值增加到 2，并打印出更新后的 *n* 值。在第三次迭代中，*n* 的值增加到 3，并打印出 3。当脚本进行到第四次迭代时，条件 `n < 3` 不再满足，循环停止。之后，执行最后一行。因此，我们从 `whileloop.py` 看到以下输出：

```
1
2
3
finished
```

当我们事先不知道需要多少次迭代时，`while` 循环最有用，尽管它也可以用于执行与 `for` 循环相同的任务。在本书后面，我们经常使用 `while True` 语句来创建一个无限循环，使脚本处于待机模式。

#### for 循环

`for` 循环通常用于你想执行一段代码固定次数的情况。以下脚本 `forloop.py` 是一个 `for` 循环的示例，它执行与我们刚刚创建的 `while` 循环相同的操作，将变量 `n` 加 1 直到 `n` 达到 3：

```
for n in range(3):
    n = n + 1
    print(n)
print('finished')
```

我们首先使用 `range()`，这是 Python 中的一个内置函数，来生成从 0 到 2 的值范围（Python 总是从 0 开始计数）。这行代码告诉脚本遍历这三个值，每次循环一个值，并为每个值执行接下来的两行代码，每次循环将 `n` 加 1。当 `range` 用完时，循环退出，我们打印 `finished`。

`forloop.py` 中的代码产生与 `whileloop.py` 相同的输出。

#### 嵌套循环

你可以将一个循环放在另一个循环内部。这被称为嵌套。当对于外层循环的每次迭代，你需要为内层循环的每次迭代重复某些任务时，嵌套循环非常有用。示例脚本 `loop_in_loop.py` 遍历一个列表和一个元组，打印列表的每个成员与元组的每个成员，每次迭代一对：

```
for letter in ["A", "B", "C"]:
    for num in (1, 2):
        print(f"this is {letter}{num}")
```

首先，我们用 `for` 开始外层循环，然后第一个缩进行开始内层循环。脚本获取外层循环的第一个值，遍历内层循环的所有迭代，并在每次迭代时打印一条消息。然后它对外层循环的第二个值重复此过程。

我们需要将内层循环的内容缩进两次，这样脚本才能知道哪些行属于哪个循环。`loop_in_loop.py` 的最终输出如下所示：

```
this is A1
this is A2
this is B1
this is B2
this is C1
this is C2
```

请注意，我们使用了 `f"{}"` 字符串格式化方法。字符串 `f"this is {letter}{num}"` 告诉 Python 将花括号中的内容替换为所提及变量的实际值。

> **注意** *使用 f-string 进行字符串格式化仅在 Python 3.6 或更高版本中有效。如果你使用的是较旧版本的 Python，请改用语法 `"this is {0}{1}".format(letter, num)`。*

你可以几乎无限地嵌套循环，脚本将为中层和外层循环的每个值组合遍历最内层循环中的所有值。然而，嵌套过多的循环会使你的代码难以阅读，通常不推荐这样做。

## 循环命令

循环有一些命令可用于控制循环的行为方式——即 `continue`、`break` 和 `pass`。这些命令允许你通过使用 `if` 语句在循环内做出决策。

### continue

`continue` 命令告诉 Python 停止执行当前迭代的其余命令，并进入下一次迭代。当你想在循环中满足某些条件时跳过某些操作时，可以使用 `continue`。例如，脚本 `forloop1.py` 使用 `continue` 命令跳过打印数字 2 并进入下一次迭代：

```
for n in (1, 2, 3):
    if n == 2:
        continue
    print(n)
print('finished')
```

当 `n` 的值为 2 时，第 ❶ 行将不会执行，因为 `continue` 命令告诉脚本跳过它并进入下一次迭代。此脚本的输出如下：

```
1
3
finished
```

### break

`break` 命令告诉 Python 中断循环并跳过所有剩余的迭代。当你想退出循环时，可以使用 `break`。示例脚本 *forloop2.py* 使用 `break` 命令在数字达到值 2 时退出 `for` 循环：

```
for n in (1, 2, 3):
    if n == 2:
        break
    print(n)
print('finished')
```

当 `n` 的值为 2 时，整个循环停止，脚本直接跳到第 1 行。因此，输出如下：

```
1
finished
```

在本书后面，我们将经常使用 `break` 命令来告诉脚本停止由 `while True` 语句生成的无限循环。

### pass

`pass` 命令告诉 Python 什么都不做，它用于需要命令行但不需要采取任何操作的情况。我们经常将其与 `try` 和 `except` 一起使用，我们将在本书后面重新讨论这个命令。脚本 *forloop3.py* 使用 `pass` 命令告诉脚本在数字值为 2 时不采取任何操作：

```
for n in (1, 2, 3):
    if n == 2:
        pass
    print(n)
print('finished')
```

当 `n` 的值为 2 时，不需要采取任何操作。因此，上述脚本的输出如下：

```
1
2
3
finished
```

这与 *forloop.py* 的输出相同。

## 字符串

*字符串*是单引号或双引号内的字符序列。字符串中的字符可以是字母、数字、空格或特殊字符。我们将讨论字符串中的元素如何索引、如何切片以及如何将多个字符串连接在一起。

### 字符串索引

字符串中的字符从左到右索引，从 0 开始。这是因为 Python 使用*从零开始的索引*，因此第一个元素的索引始终是 0 而不是 1。

你可以使用方括号运算符和所需字符的索引来访问字符串中的字符：

```
msg = "hello"
print(msg[1])
```

由于 `e` 是字符串 `"hello"` 中的第二个字符，因此输出为：

```
e
```

Python 还使用*负索引*，它从字符串的末尾开始。字符串中的最后一个字符可以索引为 `[-1]`，倒数第二个字符索引为 `[-2]`，依此类推。当你有一个长字符串并想定位其末尾的字符时，这很有用。

要找到字符串 `msg` 的倒数第三个字符，你可以使用：

```
print(msg[-3])
```

输出如下：

```
l
```

### 字符串切片

*切片*字符串意味着取出字符的子集。我们再次使用方括号运算符：

```
msg = "hello"
print(msg[0:3])
```

这将输出以下内容：

```
hel
```

代码 `msg[a:b]` 给出字符串 `msg` 中从位置 *a* 到位置 *b* 的子字符串，其中位置 *a* 的字符包含在子字符串中，但位置 *b* 的字符不包含。因此，`msg[0:3]` 生成字符串 `msg` 中前三个字符的子字符串。

> **注意** 如果你在切片字符串时省略起始位置，默认起始位置是第一个字符。如果你省略结束位置，默认是最后一个字符。因此，`msg[:3]` 给出的结果与 `msg[0:3]` 相同，而 `msg[0:]` 等同于 `msg[:]`（两者都产生原始字符串）。

### 字符串方法

我将介绍一些我们将在本书中使用的常见字符串方法。

#### replace()

`replace()` 方法将字符串中的某些字符或子字符串替换为其他字符。它接受两个参数：要替换的字符和用于替换的字符。例如：

```
inp = "University of Kentucky"
inp1 = inp.replace(' ','+')
print(inp1)
```

我们使用 `replace()` 将所有空格替换为加号。上述脚本的输出如下：

```
University+of+Kentucky
```

此方法在本书后面处理语音识别功能时将很有用。我们将使用 `replace()` 将语音引擎的语音文本更改为适合脚本的格式。

#### lower()

`lower()` 方法将字符串中的所有大写字母转换为小写。由于 Python 字符串区分大小写，在匹配字符串时将所有字母转换为小写意味着我们不会错过应该匹配的大写子字符串。

假设我们想通过语音识别模块捕获口语短语 `"department of education"`。我们无法确定该短语是否会被捕获为 `"Department of Education"`。你可以使用 `lower()` 将短语转换为全小写字符串以避免不匹配，如下所示：

```
inp = "Department of Education"
inp1 = "department of education"
print(inp.lower() == inp1.lower())
```

该脚本测试当我们忽略大小写时，两个字符串 `inp` 和 `inp1` 是否相同。输出如下：

```
True
```

#### find()

你可以使用 `find()` 来定位字符串中字符的位置。该方法返回字符在字符串中的索引。

将以下代码行输入 Spyder 编辑器并将其保存为 `extract_last_name.py`；然后运行它：

```
email = "John.Smith@uky.edu"
pos1 = email.find(".")
print(pos1)
pos2 = email.find("@")
print(pos2)
last_name = email[(1+pos1):pos2]
print(last_name)
```

字符串变量 `email` 有一个模式：它由名字、点号和姓氏组成，后跟 `@uky.edu`。我们使用此模式来定位点号和 `@` 符号的位置，然后根据这两个位置检索姓氏。
