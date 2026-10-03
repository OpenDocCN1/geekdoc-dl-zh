
```
for i in range(1, 11)
    if(i%2!=0):
        pass
    else:
        print(i)
print("Done")#output:
2
4
6
8
10
```

# 第六节

## 排列

- **数组对于保存许多值的变量来说很方便。**
- **数组没有固定的大小。扩大它，缩小它。**
- **我们必须导入一个数组来在程序中使用它们。**

```
import array import *
num = array()
```

- **星号`*`用于从数组导入所有函数。**

**示例:**

```
import array import *
num = array('i', [1,2,3,4,5])
print(num)#output: array('i',[1,2,3,4,5])
```

- **在数组值中，代码`'i'`仅代表列表中的整数值。**
- **如何检查缓冲区（地址和类型代码）。**

```
import array import *
num = array('i', [1,2,3,4,5])
print(num.buffer_info())
print(num.typecode)#output:(85049343, 5)
i
```

- **缓冲区给出了数组的地址和大小。**
- **我们也可以使用字符类型码来处理字符。**

```
import array import *
num = array('i', ['a','b','c'])
for i in num:
    print(i)#output:a
b
c
```

- **获取数组中值的索引号。**

```
import array import *
num = array('i', [1,2,3,4,5])
num1 = int(input("value for search: ")
print(num.index(num1))#output:value for search: 3
2      #it is index number
```

## 创建数组的方式

- **`array()`**

```
import array import *
num = array([1,2])
print(num)
print(num.dtype)#output:[1,2]
int32
```

- **`linspace()`**

```
num = linspace(1,5,6)
print(num)#here 6 means breaking range 1 to 5 into 6 parts
#output: [0., 1., 2., 3., 4., 5.]
```

- **`arange()`**

```
num = arange(1, 10, 3)
print(num)#output: [1 4 7 10]
```

**还有许多其他功能。**

## 增加两个数组

```
ar1 = array([1,2,3])
ar2 = array([4,5,6])
ar3 = ar1 + ar2
print(ar3)#output: [5 7 9]
```

## 连接两个数组

```
ar1 = array([1,2,3])
ar2 = array([4,5,6])
print(concatenate([ar1, ar2])#output: [1 2 3 4 5 6]
```

## 浅层和深层复制

**浅拷贝**: 两个数组仍然相互依赖。

**示例:**

```
ar1 = array([1,2,3])
ar2 = ar1.view()
ar1[0] = 5
print(ar1)
print(ar2)#output:[5 2 3]
[5 2 3]
```

当我们使用浅拷贝时，它也改变了第二个数组中的值。

**深度复制**: 两个没有任何关联的数组使用函数`copy()`代替`view()`。

```
ar1 = array([1,2,3])
ar2 = ar1.copy()
ar1[0] = 5
print(ar1)
print(ar2)#output:[5 2 3]
[1 2 3]
```

## 矩阵

- **矩阵是数据结构中的一种特殊数据类型，在这种数据结构中，数据以多维数组的形式排列。**
- **数组不支持多维数组，这就是使用第三个包 NumPy 的原因。**

**示例:**

```
from numpy import *
ar1 = array([
             []
             []
            ])
print(ar1)
print(ar1.dtype)#output:[[1 2 3]
 [4 5 6]]int32
```

要知道数组的维数，请使用`ndim`。

```
print(ar1.ndim)
print(ar1.shape)#output:2
(2,3)     # row and columnprint(ar1.size)#output:  6
```

## 三维阵列

```
ar1 = array([
             [1,2,3,4,5,6], 
             [2,5,2,7,9,10]
           ])
ar2 = ar1.flatten()
ar3 = ar2.reshape(3,4)
print(ar3)#output:[[1 2 3 4]
 [5 6 2 5]
 [2 7 9 10]]
```

# 第七节

## 功能

- **当我们在做一个大项目时，我们可以分解成更小的任务，然后使用函数。**
- **我们必须知道两件主要的事情。**

1. 定义函数
2. 调用函数

**语法**

```
def function_name():
```

我们使用一个`def`字来定义一个函数。

**示例:**

```
def hello():                         # Defining a function
    print("This is the first statement")
hello()                              # Calling a function
```

- **我们可以将一项任务分配给一个功能。**
- **我们可以多次调用这个函数。**

```
#adding two numbers
def add(a,b)
    x = a+b
    print(x)add(2,3)     # passing two arguments when we call a function#output: 5
```

## 争论的类型

- **形式参数**: 在函数中定义的。
- **实际参数**: 在调用函数中定义。

在实际的争论中，有四种类型:

1. **位置**

**示例:**

```
def person(name, age):
    print(name)
    print(age)
person('Amit', 25)#output:
Amit
25
```

在位置论证中，我们怎么知道`Amit`去`name`，`25`去`age`？这就是位置发挥作用的地方。

2. **关键词**

- **如果我们不知道序列，我们使用关键字。**

```
person(age = 25, name = 'Amit')
```

3. **默认**

一个参数已经在一个形式参数中定义了，只需要传递一个参数。

```
def person(name, age = 25):
    print(name)
    print(age)
person('Amit')
```

4. **可变长度变元**

- **这种类型的参数用于传递多个值。**

**示例:**

```
def sum(x, *y)
    a = x+y
    print(a)
sum(5,6,7,2)
```

- **这里的提示是，当我们传递多个值时，第一个值传递给第一个形参，与第二个形参一起使用的星号是接受其中的所有其他值。**
- **`x`得到`5`，而`*y`得到`(6，7，2)`。**

## 范围

- **它基于函数中的全局和局部变量。**

```
x = 5                #this is Global Variable
def hello():
    x = 10           #this is Local Variable
    print(x)
hello(x)
```

如果我们想把一个局部变量变成一个全局变量，我们需要显式地写`global`。

```
x = 5                #this is Global Variable
def hello():
    global x
    x = 10           #this is Local Variable
    print(x)
hello(x)
```

# 第八节

## 具有过滤、映射和减少的 Lambda 函数

`Lambda`是一个函数，在这个函数中，我们在一条语句中完成所有的函数任务。有时，我们会处理大数据，并将其分成小块，我们会过滤数据，绘制数据图，并减少数据。

**示例:**

```
func = lambda x:x*x
result = func(x)
print(result)#output:
25
```

## 过滤功能

**句法**

```
filter(function, iterable)
```

该功能是自定义功能。它只返回一个值。在这种情况下，使用`lambda`。

```
def is_even(x):
    return x%2 == 0
num = [2,6,7,4,9,10]even = list(filter(lambda x:x%2==0, num)
print(even)#output:
[2,6,4,10]
```

## 地图功能

**句法**

```
map(function, iteration)
```

过滤后，我们需要映射数据。

```
num = [2,6,7,4,9,10]even = list(filter(lambda x:x%2==0, num)
add = list(map(lambda x: x+2, even))print(add)#output:
[4,12,8,20]
```

## 减少功能

- **`Reduce`函数属于一个名为`functools`的模块。**

```
from functools import reducenum = [2,6,7,4,9,10]
even = list(filter(lambda x:x%2==0, num)
add = list(map(lambda x: x+2, even))
sum = reduce(lambda a,b: a+b, add)print(sum)#output:
44
```

[Python 中的继承及其类型](https://medium.com/towards-artificial-intelligence/inheritance-and-its-type-with-python-f35b993d712e)

## 结论

几乎每个领域都在用 python 进行业务开发。本文为新手提供了一些 python 的基本概念。我希望你坚持到最后。如果你忘了什么，再上去读。

我希望你喜欢这篇文章。通过我的 [LinkedIn](https://www.linkedin.com/in/data-scientist-95040a1ab/) 和 [twitter](https://twitter.com/amitprius) 联系我。

# 推荐文章

1. [Python 最有用的 15 种 NumPy 方法](/15-most-usable-numpy-methods-with-python-4d20eb93e149?sk=911d2bebf042b148be8f366b907af158)
2. [NumPy: 图像上的线性代数](/numpy-linear-algebra-on-images-ed3180978cdb?source=friends_link&sk=d9afa4a1206971f9b1f64862f6291ac0)
3. [Python 中的异常处理概念](/exception-handling-concepts-in-python-4d5116decac3?source=friends_link&sk=a0ed49d9fdeaa67925eac34ecb55ea30)
4. [熊猫: 处理分类数据](/pandas-dealing-with-categorical-data-7547305582ff?source=friends_link&sk=11c6809f6623dd4f6dd74d43727297cf)
5. [超参数: 机器学习中的 RandomSeachCV 和 GridSearchCV](/hyper-parameters-randomseachcv-and-gridsearchcv-in-machine-learning-b7d091cf56f4?source=friends_link&sk=cab337083fb09601114a6e466ec59689)
6. [用 Python 全面讲解了线性回归](https://medium.com/towards-artificial-intelligence/fully-explained-linear-regression-with-python-fe2b313f32f3?source=friends_link&sk=53c91a2a51347ec2d93f8222c0e06402)
7. [用 Python 充分解释了 Logistic 回归](https://medium.com/towards-artificial-intelligence/fully-explained-logistic-regression-with-python-f4a16413ddcd?source=friends_link&sk=528181f15a44e48ea38fdd9579241a78)
8. [数据分发使用 Numpy 与 Python](/data-distribution-using-numpy-with-python-3b64aae6f9d6?source=friends_link&sk=809e75802cbd25ddceb5f0f6496c9803)
9. [40 种 Python 中最疯狂可用的方法](https://medium.com/pythoneers/40-most-insanely-usable-methods-in-python-a983c78f5bfd?sk=07df9058ea3e8c2fce4318a73cd8fce9)
10. [Python 中最常用的 20 种熊猫快捷方式](https://medium.com/pythoneers/20-most-usable-pandas-shortcut-methods-in-python-c9bc065ce11e?sk=1faf673d0cdfb46234975cbdeed12beb)
