
关于变量，有两种情况需要考虑。首先，假设两个文件（即模块）`file1.py` 和 `file2.py` 有一个名为 `x` 的变量，并且 `file1.py` 还导入了 `file2.py`。现在的问题是如何区分两个不同模块中的 `x`。例如，假设 `file2.py` 包含以下两行代码：

```python
x = 3
print('unscoped x in file2:', x)
```

假设 `file1.py` 包含以下代码：

```python
import file2 as file2

x = 5
print('unscoped x in file1:',x)
print('scoped x from file2:',file2.x)
```

从命令行启动 `file1.py`，你将看到以下输出：

```
unscoped x in file2: 3
unscoped x in file1: 5
scoped x from file2: 3
```

第二种情况涉及一个程序，其中包含一个同名的局部变量和全局变量。根据前面的规则，局部变量在定义它的函数中使用，而全局变量在该函数外部使用。以下代码块说明了同名全局变量和局部变量的使用：

```python
#!/usr/bin/python
# a global variable:
total = 0;

def sum(x1, x2):
    # this total is local:
    total = x1+x2;

    print("Local total : ", total)
    return total

# invoke the sum function
sum(2,3);
print("Global total : ", total)
```

执行上述代码时，会产生以下结果：

```
Local total :  5
Global total :  0
```

那么未指定模块前缀的未指定作用域变量（例如变量 `x`）呢？答案包括 Python 将执行的以下步骤序列：

1. 在局部作用域中检查该名称。
2. 向上遍历封闭作用域并检查该名称。
3. 重复步骤 2，直到找到全局作用域（即模块级别）。
4. 如果 `x` 仍未找到，Python 会检查 `__builtins__`。

作为说明，在命令行中输入 `python`，然后输入以三个角括号（`">>>"`）开头的语句：

```
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec  7 2020, 12:44:01)
[Clang 12.0.0 (clang-1200.0.32.27)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> x = 1
>>> g = globals()
>>> g
{'__name__': '__main__', '__doc__': None, '__package__':
None, '__loader__': <class 'frozen_importlib.BuiltinImporter'>, '__spec__': None, '__annotations__': {},
'__builtins__': <module 'builtins' (built-in)>, 'x': 1,
'g': {...}}
>>> g.pop('x')
1
>>> x
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'x' is not defined
```

> 注意：你可以通过分别调用 `locals()` 和 `globals()` 来访问 Python 用于跟踪局部和全局作用域的字典。

### 按引用传递与按值传递

Python 语言中的所有参数（实参）都是按引用传递的。因此，如果你在函数内更改参数所引用的内容，更改会反映在调用函数中。例如：

```python
def changeme(mylist):
   #This changes a passed list into this function
   mylist.append([1,2,3,4])
   print("Values inside the function: ", mylist)
   return

# Now you can call changeme function
mylist = [10,20,30]
changeme(mylist)
print("Values outside the function: ", mylist)
```

这里我们维护传递对象的引用并在同一对象中追加值，结果显示如下：

```
Values inside the function:  [10, 20, 30, [1, 2, 3, 4]]
Values outside the function:  [10, 20, 30, [1, 2, 3, 4]]
```

值按引用传递的事实引出了第 3 章讨论的可变性与不可变性的概念。

### 实参和形参

值）。这个概念很重要，因为 Python 有用于打包和解包这类参数的运算符。

Python 从可迭代对象中解包位置参数，如下所示：

```
>>> def foo(x, y):
...     return x - y
...
>>> data = 4,5
>>> foo(data) # only passed one arg
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: foo() takes exactly 2 arguments (1 given)
>>> foo(*data) # passed however many args are in tuple
-1
```

### 使用 while 循环查找一个数的约数

清单 2.10 包含一个 `while` 循环、条件逻辑和 `%`（取模）运算符，用于查找任何大于 1 的整数的因数。

##### 清单 2.10：Divisors.py

```
def divisors(num):
    div = 2

    while(num > 1):
        if(num % div == 0):
            print("divisor: ", div)
            num = num / div
        else:
            div = div + 1
    print("** finished **")

divisors(12)
```

清单 2.10 定义了一个函数 `divisors()`，它接受一个整数值 `num`，然后将变量 `div` 初始化为 2。`while` 循环将 `num` 除以 `div`，如果余数为 0，则打印 `div` 的值，然后将 `num` 除以 `div`；如果余数不为 0，则将 `div` 增加 1。只要 `num` 的值大于 1，这个 `while` 循环就会继续。

将值 12 传递给函数 `divisors()` 后，清单 2.10 的输出如下：

```
divisor:  2
divisor:  2
divisor:  3
** finished **
```

清单 2.11 展示了 `Divisors2.py` 的内容，其中包含一个 `while` 循环、条件逻辑和 `%`（取模）运算符，用于查找任何大于 1 的整数的因数。

##### 清单 2.11：Divisors2.py

```
def divisors(num):
    primes = ""
    div = 2

    while(num > 1):
        if(num % div == 0):
            divList = divList + str(div) + ' '
            num = num / div
        else:
            div = div + 1
    return divList

result = divisors(12)
print('The divisors of',12,'are:',result)
```

清单 2.11 与清单 2.10 非常相似：主要区别在于清单 2.10 在 `while` 循环中构建变量 `divList`（这是一个数字的约数连接列表），然后在 `while` 循环完成后返回 `divList` 的值。清单 2.11 的输出如下：

12 的约数是：2 2 3

### 使用 while 循环查找质数

清单 2.12 展示了 `Divisors3.py` 的内容，其中包含一个 `while` 循环、条件逻辑和 `%`（取模）运算符，用于计算任何大于 1 的整数的质因数个数。如果一个数只有一个约数，那么这个数就是质数。

##### 清单 2.12：Divisors3.py

```
def divisors(num):
    count = 1
    div = 2
    while(div < num):
        if(num % div == 0):
            count = count + 1
        div = div + 1
    return count

result = divisors(12)

if(result == 1):
    print('12 is prime')
else:
    print('12 is not prime')
```

### Python 中的用户自定义函数

Python 提供了内置函数，也允许你定义自己的函数。你可以定义函数来提供所需的功能。以下是在 Python 中定义函数的简单规则：

- 函数块以关键字 `def` 开头，后跟函数名和括号。
- 任何输入参数都应放在这些括号内。
- 函数的第一条语句可以是可选的语句——函数的文档字符串或 docstring。
- 每个函数内的代码块以冒号（`:`）开头并缩进。
- 语句 `return [expression]` 退出函数，可选择将表达式返回给调用者。没有参数的 `return` 语句等同于 `return "None"`。
- 如果函数没有指定 `return` 语句，函数会自动返回 `"None"`，这是 Python 中一种特殊类型的值。

一个非常简单的自定义 Python 函数如下：

```
>>> def func():
...     print 3
...
>>> func()
3
```

前面的函数很简单，但它确实说明了在 Python 中定义自定义函数的语法。以下示例稍微更有用一些：

```
>>> def func(x):
...     for i in range(0,x):
...         print(i)
...
>>> func(5)
0
1
2
3
4
```

### 在函数中指定默认值

清单 2.13 展示了 `DefaultValues.py` 的内容，说明了如何在函数中指定默认值。

##### 清单 2.13：DefaultValues.py

```
def numberFunc(a, b=10):
    print (a,b)

def stringFunc(a, b='xyz'):
    print (a,b)

def collectionFunc(a, b=None):
    if(b is None):
        print('No value assigned to b')

numberFunc(3)
stringFunc('one')
collectionFunc([1,2,3])
```

清单 2.13 定义了三个函数，然后调用了每个函数。函数 `numberFunc()` 和 `stringFunc()` 打印一个包含其两个参数值的列表，而 `collectionFunc()` 在第二个参数为 `None` 时显示一条消息。清单 2.13 的输出如下：

```
(3, 10)
('one', 'xyz')
No value assigned to b
```

### 从函数返回多个值

此任务由清单 2.14 中的代码完成，该清单展示了 `MultipleValues.py` 的内容。

##### 清单 2.14：MultipleValues.py

```
def MultipleValues():
    return 'a', 'b', 'c'

x, y, z = MultipleValues()

print('x:',x)
print('y:',y)
print('z:',z)
```

清单 2.14 的输出如下：

```
x: a
y: b
z: c
```

### 具有可变数量参数的函数

Python 允许你定义具有可变数量参数的函数。此功能在许多情况下都很有用，例如计算一组数字的总和、平均值或乘积。例如，以下代码块计算两个数字的总和：

```
def sum(a, b):
    return a + b
```

```
values = (1, 2)
s1 = sum(*values)
print('s1 = ', s1)
```

前面代码块的输出如下：

```
s1 = 3
```

但是，前面代码块中的 `sum` 函数只能用于两个数值。

清单 2.15 展示了 `VariableSum1.py` 的内容，说明了如何计算可变数量数字的总和。

##### 清单 2.15：VariableSum1.py

```
def sum(*values):
    sum = 0
    for x in values:
        sum = sum + x
    return sum

values1 = (1, 2)
s1 = sum(*values1)
print('s1 = ',s1)

values2 = (1, 2, 3, 4)
s2 = sum(*values2)
print('s2 = ',s2)
```

清单 2.15 定义了函数 `sum`，其参数 `values` 可以是任意数字列表。此函数的下一部分将 `sum` 初始化为 0，然后一个 `for` 循环遍历 `values` 并将其每个元素添加到变量 `sum`。函数 `sum()` 的最后一行返回变量 `sum` 的值。清单 2.15 的输出如下：

```
s1 = 3
s2 = 10
```

### LAMBDA 表达式

清单 2.16 展示了 `Lambda1.py` 的内容，说明了如何在 Python 中创建一个简单的 lambda 函数。

##### 清单 2.16 Lambda1.py

```
add = lambda x, y: x + y

x1 = add(5,7)
x2 = add('Hello', 'Python')

print(x1)
print(x2)
```

清单 2.16 定义了 lambda 表达式 `add`，它接受两个输入参数，然后返回它们的和（对于数字）或它们的连接（对于字符串）。

清单 2.16 的输出如下：

```
12
HelloPython
```

### 递归

递归是一种强大的技术，可以为各种问题提供优雅的解决方案。以下小节包含使用递归计算一些著名数字的示例。

#### 计算阶乘值

正整数 `n` 的阶乘值是 1 到 `n` 之间所有整数的乘积。阶乘的符号是感叹号（`"!"`），一些示例阶乘值如下：

```
1! = 1
2! = 2
3! = 6
4! = 20
5! = 120
```

一个数的阶乘值的公式简洁地定义如下：

```
Factorial(n) = n*Factorial(n-1) for n > 1 and Factorial(1) = 1
```

清单 2.17 展示了 `Factorial.py` 的内容，说明了如何使用递归来计算正整数的阶乘值。

##### 清单 2.17：Factorial.py

```
def factorial(num):
    if (num > 1):
        return num * factorial(num-1)
    else:
        return 1

result = factorial(5)
print('The factorial of 5 =', result)
```

清单 2.17 包含函数 `factorial`，它实现了数字阶乘值的递归定义。清单 2.17 的输出如下：

```
The factorial of 5 = 120
```

除了递归解法，计算一个数的阶乘值还有迭代解法。清单 2.18 展示了 `Factorial2.py` 的内容，说明了如何使用 `range()` 函数来计算一个正整数的阶乘值。

##### 清单 2.18：Factorial2.py

```python
def factorial2(num):
    prod = 1
    for x in range(1, num+1):
        prod = prod * x
    return prod

result = factorial2(5)
print('The factorial of 5 =', result)
```

清单 2.18 定义了函数 `factorial2()`，它有一个参数 `num`，接着是初始值为 1 的变量 `prod`。`factorial2()` 的下一部分是一个 `for` 循环，其循环变量 `x` 的范围在 1 到 `num+1` 之间，每次循环都将 `prod` 的值与 `x` 的值相乘，从而计算出 `num` 的阶乘值。清单 2.18 的输出如下：

```
The factorial of 5 = 120
```

#### 计算斐波那契数

斐波那契数列表示了自然界中一些有趣的模式（例如向日葵的模式），其递归定义如下：

```
Fib(0) = 0
Fib(1) = 1
Fib(n) = Fib(n-1) + Fib(n-2) for n >= 2
```

清单 2.19 展示了 `fib.py` 的内容，说明了如何计算斐波那契数。
