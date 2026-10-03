
# Python 字典

在 Python 中，可以通过将一系列条目放在花括号中并用逗号分隔来创建字典。字典存储值对，其中一个是键，另一个是键值对元素。字典的值可以是任何数据类型，并且可以重复，但键不能被复制，必须是不可变的。

字典键区分大小写；相同名称但不同键大小写将被视为不同。

```python
# Creating a Dictionary
# with Integer Keys
Dict = {1: 'micks', 2: 'For', 3: 'micks'}
print("\nDictionary with the use of Integer Keys: ")
print(Dict)

# Creating a Dictionary
# with Mixed keys
Dict = {'Name': 'micks', 1: [1, 2, 3, 4]}
print("\nDictionary with the use of Mixed Keys: ")
print(Dict)
```

输出：

```
Dictionary with the use of Integer Keys:
{1: 'micks', 2: 'For', 3: 'micks'}

Dictionary with the use of Mixed Keys:
{'Name': 'micks', 1: [1, 2, 3, 4]}
```

字典也可以通过内置函数 `dict()` 创建。一个空字典可以通过只放置两个花括号 `{}` 来创建。

```python
# Creating an empty Dictionary
Dict = {}
print("Empty Dictionary: ")
print(Dict)

# Creating a Dictionary
# with dict() method
Dict = dict({1: 'micks', 2: 'For', 3: 'micks'})
print("\nDictionary with the use of dict(): ")
print(Dict)

# Creating a Dictionary
# with each item as a Pair
Dict = dict([(1, 'micks'), (2, 'For')])
print("\nDictionary with each item as a pair: ")
print(Dict)
```

输出：

```
Empty Dictionary:
{}

Dictionary with the use of dict():
{1: 'micks', 2: 'For', 3: 'micks'}

Dictionary with each item as a pair:
{1: 'micks', 2: 'For'}
```

创建字典的复杂度：

- 时间复杂度：`O(len(dict))`
- 空间复杂度：`O(n)`

## 嵌套字典

```python
# Creating a Nested Dictionary
# as shown in the below image
Dict = {1: 'micks', 2: 'For',
        3: {'A': 'Welcome', 'B': 'To', 'C': 'micks'}}
print(Dict)
```

输出：

```
{1: 'micks', 2: 'For', 3: {'A': 'Welcome', 'B': 'To', 'C': 'micks'}}
```

## 向字典添加元素

可以通过多种方式添加元素。例如，通过声明键和值一起，如 `Dict[Key] = 'Value'`，可以一次向字典添加一个值。可以使用内置的 `update()` 函数来更新字典中的现有值。也可以向现有字典添加嵌套键值。

注意：如果键值对已存在，则更改值；否则，将具有该值的新键添加到字典中。

```python
# Creating an empty Dictionary
Dict = {}
print("Empty Dictionary: ")
print(Dict)

# Adding elements one at a time
Dict[0] = 'micks'
Dict[2] = 'For'
Dict[3] = 1
print("\nDictionary after adding 3 elements: ")
print(Dict)

# Adding set of values
# to a single Key
Dict['Value_set'] = 2, 3, 4
print("\nDictionary after adding 3 elements: ")
print(Dict)

# Updating existing Key's Value
Dict[2] = 'Welcome'
print("\nUpdated key value: ")
print(Dict)

# Adding Nested Key value to Dictionary
Dict[5] = {'Nested': {'1': 'Life', '2': 'micks'}}
print("\nAdding a Nested Key: ")
print(Dict)
```

输出：

```
Empty Dictionary:
{}

Dictionary after adding 3 elements:
{0: 'micks', 2: 'For', 3: 1}

Dictionary after adding 3 elements:
{0: 'micks', 2: 'For', 3: 1, 'Value_set': (2, 3, 4)}

Updated key value:
{0: 'micks', 2: 'Welcome', 3: 1, 'Value_set': (2, 3, 4)}

Adding a Nested Key:
{0: 'micks', 2: 'Welcome', 3: 1, 'Value_set': (2, 3, 4), 5: {'Nested': {'1': 'Life', '2': 'micks'}}}
```

向字典添加元素的复杂度：

- 时间复杂度：`O(1)`/`O(n)`
- 空间复杂度：`O(1)`

## 访问字典的元素

通过引用字典的键名来访问其元素。键可以在方括号内使用。

```python
# Python program to demonstrate
# accessing a element from a Dictionary
# Creating a Dictionary
Dict = {1: 'micks', 'name': 'For', 3: 'micks'}

# accessing a element using key
print("Accessing a element using key:")
print(Dict['name'])

# accessing a element using key
print("Accessing a element using key:")
print(Dict[1])
```

输出：

```
Accessing a element using key:
For

Accessing a element using key:
micks
```

还有一个名为 `get()` 的函数，可用于从字典中获取元素。此方法接受一个键作为输入并返回一个值。

访问字典元素的复杂度：

- 时间复杂度：`O(1)`
- 空间复杂度：`O(1)`

```python
# Creating a Dictionary
Dict = {1: 'micks', 'name': 'For', 3: 'micks'}

# accessing a element using get()
# method
print("Accessing an element using get:")
print(Dict.get(3))
```

输出：

```
Accessing an element using get:
micks
```

## 访问嵌套字典中的元素

使用索引 `[]` 语法来获取嵌套字典中任意键的值。

```python
# 创建一个字典
Dict = {'Dict1': {1: 'micks'},
        'Dict2': {'Name': 'For'}}

# 使用键访问元素
print(Dict['Dict1'])
print(Dict['Dict1'][1])
print(Dict['Dict2']['Name'])
```

输出：

```
{1: 'micks'}
micks
For
```

## 使用 `del` 关键字删除元素

可以使用 `del` 关键字删除字典中的元素，如下所示。

```python
# Python 程序演示
# 使用 del 关键字删除元素
# 创建一个字典
Dict = {1: 'micks', 'name': 'For', 3: 'micks'}
print("字典 =")
print(Dict)

# 删除字典中的部分数据
del(Dict[1])
print("删除后的字典数据 =")
print(Dict)
```

输出：

```
字典 ={1: 'micks', 'name': 'For', 3: 'micks'}
删除后的字典数据 ={'name': 'For', 3: 'micks'}
```

## 字典方法

| 方法 | 描述 |
|---|---|
| `dic.clear()` | 移除字典中的所有元素 |
| `dict.copy()` | 返回字典的一个副本 |
| `dict.get(key, default = "None")` | 返回指定键的值 |
| `dict.items()` | 返回一个包含每个键值对元组的列表 |
| `dict.keys()` | 返回一个包含字典键的列表 |
| `dict.update(dict2)` | 用指定的键值对更新字典 |
| `dict.values()` | 返回字典所有值的列表 |
| `pop()` | 移除指定键的元素 |
| `popItem()` | 移除最后插入的键值对 |
| `dict.setdefault(key, default= "None")` | 如果字典中未指定该键，则将键设置为默认值 |
| `dict.has_key(key)` | 如果字典包含指定的键则返回 true |
| `dict.get(key, default = "None")` | 用于获取为传递的键指定的值 |

```python
# 所有字典方法的演示
dict1 = {1: "Python", 2: "Java", 3: "Ruby", 4: "Scala"}

# copy() 方法
dict2 = dict1.copy()
print(dict2)

# clear() 方法
dict1.clear()
print(dict1)

# get() 方法
print(dict2.get(1))

# items() 方法
print(dict2.items())

# keys() 方法
print(dict2.keys())

# pop() 方法
dict2.pop(4)
print(dict2)

# popitem() 方法
dict2.popitem()
print(dict2)

# update() 方法
dict2.update({3: "Scala"})
print(dict2)

# values() 方法
print(dict2.values())
```

输出：

```
{1: 'Python', 2: 'Java', 3: 'Ruby', 4: 'Scala'}
{}
Python
dict_items([(1, 'Python'), (2, 'Java'), (3, 'Ruby'), (4, 'Scala')])
dict_keys([1, 2, 3, 4])
{1: 'Python', 2: 'Java', 3: 'Ruby'}
{1: 'Python', 2: 'Java'}
{1: 'Python', 2: 'Java', 3: 'Scala'}
dict_values(['Python', 'Java', 'Scala'])
```

# Python 数组

数组是一种迷人的数据结构，它将一系列项目整齐地排列在连续的内存槽中。其精妙之处在于以一种内聚的方式组织多个相同性质的元素，从而简化了确定每个元素确切位置的过程。实现这一壮举就像向一个基值（恰好是数组第一个元素的内存地址，通常由数组名称表示）添加一个计算出的偏移量一样轻松。让我们花点时间将数组想象成一个充满活力的、生机勃勃的楼梯。想象每一步都容纳一个独特的值，也许象征着你珍视的一位朋友。现在，仅仅通过知道步数，你就能毫不费力地确定任何一位亲爱朋友的所在位置，这难道不令人惊叹吗？这就是数组的力量。

在 Python 领域，数组通过一个恰如其分地命名为 "array" 的模块优雅地展现自己。这个便捷的工具充当管理数组的管道，并释放了它们的潜力。值得注意的是，当我们需要专门处理特定类型的数据时，数组最为出色。有趣的是，用户可以将列表视为数组，但遗憾的是，它们缺乏强制执行严格元素类型约束的能力。然而，不必担心，因为 `array` 模块就是一剂良药。有了这个神奇的模块，数组中的所有元素都必须和谐地遵循相同的数据类型，从而促进秩序与和谐。

## 创建数组

在 Python 中导入 `array` 模块允许你构建一个数组。`array(data_type, value_list)` 使用数据类型和值列表参数构造一个数组。

```python
# Python 程序演示
# 数组的创建
# 导入 "array" 用于创建数组
import array as arr

# 创建一个整数类型的数组
a = arr.array('i', [1, 2, 3])

# 打印原始数组
print("新创建的数组是 : ", end=" ")
for i in range(0, 3):
    print(a[i], end=" ")
print()

# 创建一个双精度浮点类型的数组
b = arr.array('d', [2.5, 3.2, 3.3])

# 打印原始数组
print("\n新创建的数组是 : ", end=" ")
for i in range(0, 3):
    print(b[i], end=" ")
```

输出：

```
新创建的数组是 : 1 2 3
新创建的数组是 : 2.5 3.2 3.3
```

创建数组的复杂度：

- 时间复杂度：`O(1)`
- 辅助空间：`O(n)`

下面列出了一些在生成不同数据类型的数组时有用的数据类型。

| 类型代码 | C 类型 | Python 类型 | 最小字节数 |
| :--- | :--- | :--- | :--- |
| `'b'` | signed char | int | 1 |
| `'B'` | unsigned char | int | 1 |
| `'u'` | Py_UNICODE | unicode 字符 | 2 |
| `'h'` | signed short | int | 2 |
| `'H'` | unsigned short | int | 2 |
| `'i'` | signed int | int | 2 |
| `'I'` | unsigned int | int | 2 |
| `'l'` | signed long | int | 4 |
| `'L'` | unsigned long | int | 4 |
| `'q'` | signed long long | int | 8 |
| `'Q'` | unsigned long long | int | 8 |
| `'f'` | float | float | 4 |
| `'d'` | double | float | 8 |

## 向数组添加元素

可以使用内置的 `insert()` 方法向数组添加元素。`insert()` 是一个用于将一个或多个数据元素插入数组的函数。根据需要，可以在数组的开头、结尾或任何提供的索引处插入新元素。也可以使用 `append()` 将其参数中指定的值附加到数组的末尾。

```python
# Python 程序演示
# 向数组添加元素
# 导入 "array" 用于创建数组
import array as arr

# 整数类型的数组
a = arr.array('i', [1, 2, 3])
print("插入前的数组 : ", end=" ")
for i in range(0, 3):
    print(a[i], end=" ")
print()

# 使用 insert() 函数插入数组
a.insert(1, 4)
print("插入后的数组 : ", end=" ")
for i in (a):
    print(i, end=" ")
print()

# 浮点类型的数组
b = arr.array('d', [2.5, 3.2, 3.3])
print("插入前的数组 : ", end=" ")
for i in range(0, 3):
    print(b[i], end=" ")
print()

# 使用 append() 添加一个元素
b.append(4.4)
print("插入后的数组 : ", end=" ")
for i in (b):
    print(i, end=" ")
print()
```

输出：

```
插入前的数组 : 1 2 3
插入后的数组 : 1 4 2 3
插入前的数组 : 2.5 3.2 3.3
插入后的数组 : 2.5 3.2 3.3 4.4
```

向数组添加元素的复杂度：

- 时间复杂度：`O(1)`/`O(n)`（`O(1)` – 在数组末尾插入元素，`O(n)` – 在数组开头和完整数组中插入元素）
- 辅助空间：`O(1)`

## 从数组中访问元素

通过索引号来访问数组条目。要检索数组中的项目，请使用索引运算符 `[]`。索引必须是正整数。
