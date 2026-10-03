
```python
>>> import numpy as np
>>> m = np.matrix([[1, -2, 3], [0, 4, 5], [7, 8, -9]])
>>> m
matrix([[ 1, -2,  3],
        [ 0,  4,  5],
        [ 7,  8, -9]])
```

下一个代码片段返回矩阵 `m` 的转置：

```python
>>> m.T
matrix([[ 1,  0,  7],
        [-2,  4,  8],
        [ 3,  5, -9]])
```

下一个代码片段返回矩阵 `m` 的逆矩阵（如果存在）：

```python
>>> m.I
matrix([[ 0.33043478, -0.02608696,  0.09565217],
       [-0.15217391,  0.13043478,  0.02173913],
       [ 0.12173913,  0.09565217, -0.0173913 ]])
```

下一个代码片段定义了一个向量 `v`，然后计算乘积 `m*v`：

```python
>>> v = np.matrix([[2], [3], [4]])
>>> v
matrix([[2], [3], [4]])
>>> m * v
matrix([[ 8], [32], [ 2]])
```

下一个代码片段导入 `numpy.linalg` 子包，然后计算矩阵 `m` 的行列式：

```python
>>> import numpy.linalg
>>> numpy.linalg.det(m)
-229.99999999999983
```

下一个代码片段查找矩阵 `m` 的特征值：

```python
>>> numpy.linalg.eigvals(m)
array([-13.11474312,  2.75956154,  6.35518158])
```

下一个代码片段查找方程 `m*x = v` 的解：

```python
>>> x = numpy.linalg.solve(m, v)
>>> x
matrix([[0.96521739],
       [0.17391304],
       [0.46086957]])
```

除了前面的示例之外，`NumPy` 包还提供了额外的功能，你可以通过在互联网上搜索文章和教程来找到它们。

### 队列

队列是一种 FIFO（先进先出）数据结构。因此，当一个新项目被添加到已满的队列时，队列中最旧的项目将被移除。

在本章前面，你学习了如何使用 `Python` 列表来模拟队列。但是，`Python` 中也有一个队列对象。以下代码片段说明了如何在 `Python` 中使用队列。

```python
>>> from collections import deque
>>> q = deque('', maxlen=10)
>>> for i in range(10, 20):
...     q.append(i)
...
>>> print(q)
deque([10, 11, 12, 13, 14, 15, 16, 17, 18, 19], maxlen=10)
```

下一节将向你展示如何在 `Python` 中使用元组。

### 元组（不可变列表）

`Python` 支持一种称为 *元组* 的数据类型，它由逗号分隔的值组成，没有括号（方括号用于列表，圆括号用于数组，花括号用于字典）。`Python` 元组的各种示例如下：

https://docs.python.org/3.6/tutorial/datastructures.html#tuples-and-sequences

以下代码块说明了如何在 `Python` 中创建元组以及如何从现有类型创建新元组。

定义一个 `Python` 元组 `t`，如下所示：

```python
>>> t = 1, 'a', 2, 'hello', 3
>>> t
(1, 'a', 2, 'hello', 3)
```

显示 `t` 的第一个元素：

```python
>>> t[0]
1
```

创建一个包含 10、11 和 `t` 的元组 `v`：

```python
>>> v = 10, 11, t
>>> v
(10, 11, (1, 'a', 2, 'hello', 3))
```

尝试修改 `t` 的一个元素（它是不可变的）：

```python
>>> t[0] = 1000
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

`Python` 的“去重”很有用，因为你可以从集合中移除重复项并获得一个列表，如下所示：

```python
>>> lst = list(set(lst))
```

> 在列表上使用 `"in"` 运算符进行搜索的时间复杂度是 `O(n)`，而在集合上使用 `"in"` 运算符的时间复杂度是 `O(1)`。

下一节讨论 `Python` 集合。

### 集合

`Python` 集合是一个不包含重复元素的无序集合。使用花括号或 `set()` 函数来创建集合。集合对象支持集合理论运算，如并集、交集和差集。

> 注意：需要使用 `set()` 来创建空集合，因为 `{}` 会创建一个空字典。

以下代码块说明了如何使用 `Python` 集合。创建一个元素列表：

```python
>>> l = ['a', 'b', 'a', 'c']
```

从前面的列表创建一个集合：

```python
>>> s = set(l)
>>> s
set(['a', 'c', 'b'])
```

测试一个元素是否在集合中：

```python
>>> 'a' in s
True
>>> 'd' in s
False
>>>
```

从字符串创建一个集合：

```python
>>> n = set('abacad')
>>> n
set(['a', 'c', 'b', 'd'])
>>>
```

从 `s` 中减去 `n`：

```python
>>> s - n
set([])
```

从 `n` 中减去 `s`：

```python
>>> n - s
set(['d'])
>>>
```

`s` 和 `n` 的并集：

```python
>>> s | n
set(['a', 'c', 'b', 'd'])
```

`s` 和 `n` 的交集：

```python
>>> s & n
set(['a', 'c', 'b'])
```

`s` 和 `n` 的对称差集：

```python
>>> s ^ n
set(['d'])
```

下一节将向你展示如何使用 `Python` 字典。

### 字典

`Python` 有一种称为“字典”的键/值结构，它是一个哈希表。`Python` 字典（以及一般的哈希表）可以在常数时间内检索键的值，无论字典中有多少条目（集合也是如此）。你可以将集合本质上视为字典实现的键（而不是值）。

字典的内容可以写成一系列键:值对，如下所示：

```python
dict1 = {key1: value1, key2: value2, ... }
```

“空字典”只是一对空的花括号 `{}`。

#### 创建字典

`Python` 字典（或哈希表）包含一对花括号内的冒号分隔的键/值绑定，如下所示：

```python
dict1 = {}
dict1 = {'x': 1, 'y': 2}
```

前面的代码片段将 `dict1` 定义为空字典，然后添加了两个键/值绑定。

#### 显示字典的内容

你可以使用以下代码显示 `dict1` 的内容：

```python
>>> dict1 = {'x': 1, 'y': 2}
>>> dict1
{'y': 2, 'x': 1}
>>> dict1['x']
1
>>> dict1['y']
2
>>> dict1['z']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'z'
```

> 注意 字典和集合的键/值绑定不一定按照你定义它们的顺序存储。

`Python` 字典还提供了 `get` 方法，用于检索键值：

```python
>>> dict1.get('x')
1
>>> dict1.get('y')
2
>>> dict1.get('z')
```

如你所见，当引用字典中未定义的键时，`Python` 的 `get()` 方法返回 `None`（显示为空字符串）而不是错误。你也可以使用字典推导式从表达式创建字典，如下所示：

```python
>>> {x: x**3 for x in (1, 2, 3)}
{1: 1, 2: 8, 3: 37}
```

#### 检查字典中的键

你可以轻松检查 `Python` 字典中是否存在某个键，如下所示：

```python
>>> 'x' in dict1
True
>>> 'z' in dict1
False
```

使用方括号来查找或设置字典中的值。例如，`dict['abc']` 查找与键 `'abc'` 关联的值。你可以使用字符串、数字和元组作为键值，并且可以使用任何类型作为值。

如果你访问字典中不存在的值，`Python` 会抛出 `KeyError`。因此，使用 `"in"` 运算符来检查键是否在字典中。或者，使用 `dict.get(key)`，它返回值，如果键不存在则返回 `None`。你甚至可以使用表达式 `get(key, not-found-string)` 来指定键未找到时返回的值。

#### 从字典中删除键

启动 `Python` 解释器并输入以下命令：

```python
>>> MyDict = {'x' : 5, 'y' : 7}
>>> MyDict['z'] = 13
>>> MyDict
{'y': 7, 'x': 5, 'z': 13}
>>> del MyDict['x']
>>> MyDict
{'y': 7, 'z': 13}
>>> MyDict.keys()
['y', 'z']
>>> MyDict.values()
[13, 7]
>>> 'z' in MyDict
True
```

#### 遍历字典

以下代码片段展示了如何遍历字典：

```python
MyDict = {'x' : 5, 'y' : 7, 'z' : 13}

for key, value in MyDict.iteritems():
    print key, value
```

上述代码块的输出如下：

```python
y 7
x 5
z 13
```

#### 从字典中插值数据

`%` 运算符通过名称将 `Python` 字典中的值替换到字符串中。清单 3.8 包含一个示例。

##### 清单 3.8: InterpolateDict1.py

```python
hash = {}
hash['beverage'] = 'coffee'
hash['count'] = 3

# %d 用于整数，%s 用于字符串
s = 'Today I drank %(count)d cups of %(beverage)s' % hash
print('s:', s)
```

上述代码块的输出如下：

```python
Today I drank 3 cups of coffee
```

### 字典函数和方法

`Python` 为字典提供了各种函数和方法，例如 `cmp()`、`len()` 和 `str()`，它们分别用于比较两个字典、返回字典的长度以及显示字典的字符串表示。

你还可以使用函数操作 `Python` 字典的内容：`clear()` 移除所有元素，`copy()` 返回浅拷贝，`get()` 检索键的值，`items()` 显示字典的 (键, 值) 对，`keys()` 显示字典的键，`values()` 返回字典的值列表。

### 字典格式化

`%` 运算符可以方便地通过名称将 `dict` 中的值替换到字符串中：

```python
# 创建一个字典
>>> h = {}
# 添加一个键/值对
>>> h['item'] = 'beer'
>>> h['count'] = 4
# 使用 %d 用于整数，%s 用于字符串进行插值
>>> s = 'I want %(count)d bottles of %(item)s' % h
>>> s
'I want 4 bottles of beer'
```

下一节将向你展示如何创建有序的 `Python` 字典。

### 有序字典

常规的 `Python` 字典以任意顺序遍历键/值对。`Python 2.7` 在 `collections` 模块中引入了一个新的 `OrderedDict` 类。`OrderedDict` API 提供了与常规字典相同的接口，但根据键首次插入的顺序，以保证的顺序遍历键和值：

```python
>>> from collections import OrderedDict
>>> d = OrderedDict([('first', 1),
...                   ('second', 2),
...                   ('third', 3)])
>>> d.items()
[('first', 1), ('second', 2), ('third', 3)]
```

如果新条目覆盖了现有条目，原始插入位置保持不变：

```python
>>> d['second'] = 4
>>> d.items()
[('first', 1), ('second', 4), ('third', 3)]
```

删除条目并重新插入会将其移动到末尾：

```python
>>> del d['second']
>>> d['second'] = 5
>>> d.items()
[('first', 1), ('third', 3), ('second', 5)]
```

### 字典排序

`Python` 允许你对字典中的条目进行排序。例如，你可以修改上一节中的代码，以显示按字母顺序排序的单词及其相关的单词计数。

### Python 多重字典

你可以定义 `Python` 字典中的条目，使其引用列表或其他类型的 `Python` 结构。清单 3.9 展示了 `MultiDictionary1.py` 的内容，说明了如何定义更复杂的字典。

##### 清单 3.9: MultiDictionary1.py

```python
from collections import defaultdict

d = {'a' : [1, 2, 3], 'b' : [4, 5]}
print 'firsts:',d

d = defaultdict(list)
d['a'].append(1)
d['a'].append(2)
d['b'].append(4)
print 'second:',d

d = defaultdict(set)
d['a'].add(1)
d['a'].add(2)
d['b'].add(4)
print 'third:',d
```

清单 3.9 首先定义了字典 `d` 并打印其内容。清单 3.9 的下一部分指定了一个面向列表的字典，然后修改了键 `a` 和 `b` 的值。清单 3.9 的最后一部分指定了一个面向集合的字典，然后也修改了键 `a` 和 `b` 的值。

清单 3.9 的输出如下：

```python
first: {'a': [1, 2, 3], 'b': [4, 5]}
second: defaultdict(<type 'list'>, {'a': [1, 2], 'b': [4]})
third: defaultdict(<type 'set'>, {'a': set([1, 2]), 'b': set([4])})
```

下一节讨论本章前面部分未讨论的其他 `Python` 序列类型。

### Python 中的其他序列类型

`Python` 支持 7 种序列类型：`str`、`unicode`、`list`、`tuple`、`bytearray`、`buffer` 和 `xrange`。

你可以使用 `enumerate()` 函数遍历序列，同时检索位置索引和相应的值。

```python
>>> for i, v in enumerate(['x', 'y', 'z']):
...     print i, v
...
0 x
1 y
2 z
```

`bytearray` 对象通过内置函数 `bytearray()` 创建。虽然 `buffer` 对象不被 `Python` 语法直接支持，但你可以通过内置的 `buffer()` 函数创建它们。

`xrange` 类型的对象通过 `xrange()` 函数创建。`xrange` 对象类似于 `buffer`，因为没有特定的语法来创建它们。此外，`xrange` 对象不支持切片、连接或重复等操作。

至此，你已经看到了本书剩余章节中将遇到的所有 `Python` 类型，因此讨论 `Python` 中的可变和不可变类型是合理的，这是下一节的主题。

### Python 中的可变和不可变类型

`Python` 将其数据表示为对象。其中一些对象（如列表和字典）是可变的，这意味着你可以更改它们的内容而不更改它们的身份。像整数、浮点数、字符串和元组这样的对象是不可更改的。要理解的关键点是更改值与为对象分配新值之间的区别；你不能更改字符串，但可以为其分配一个不同的值。可以通过检查对象的 `id` 值来验证此细节，如清单 3.10 所示。

##### 清单 3.10: Mutability.py

```python
s = "abc"
print('id #1:', id(s))
print('first char:', s[0])

try:
    s[0] = "o"
except:
    print('Cannot perform reassignment')

s = "xyz"
print('id #2:',id(s))
s += "uvw"
print('id #3:',id(s))
```

清单 3.10 的输出如下：

```python
id #1: 4297972672
first char: a
Cannot perform reassignment
id #2: 4299809336
id #3: 4299777872
```
