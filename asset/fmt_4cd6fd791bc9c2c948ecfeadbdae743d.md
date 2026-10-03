
# Python 程序演示

## 从列表中访问元素

```python
# 导入 array 模块
import array as arr

# 整数类型的数组
a = arr.array('i', [1, 2, 3, 4, 5, 6])

# 访问数组元素
print("访问的元素是: ", a[0])
print("访问的元素是: ", a[3])

# 浮点类型的数组
b = arr.array('d', [2.5, 3.2, 3.3])

# 访问数组元素
print("访问的元素是: ", b[1])
print("访问的元素是: ", b[2])
```

输出：

```
访问的元素是: 1
访问的元素是: 4
访问的元素是: 3.2
访问的元素是: 3.3
```

访问数组中元素的复杂度：

- 时间复杂度：`O(1)`
- 辅助空间：`O(1)`

## 从数组中移除元素

可以使用内置的 `remove()` 方法删除数组中的元素，但如果该元素在集合中不存在，则会发生错误。`remove()` 函数一次只能移除一个元素；若要移除一系列元素，则需要使用迭代器。

`pop()` 函数也可用于移除并返回数组中的一个元素，但默认情况下它只移除数组的最后一个元素；若要从数组的指定位置移除元素，请将该元素的索引作为参数提供给 `pop()` 方法。

请记住，列表中的 `delete` 函数只会删除搜索到的第一个匹配元素。

```python
# Python program to demonstrate
# Removal of elements in an Array

# importing "array" for array operations
import array

# initializing array with array values
# initializes array with signed integers
arr = array.array('i', [1, 2, 3, 1, 5])

# printing original array
print("The new created array is : ", end="")
for i in range(0, 5):
    print(arr[i], end=" ")
print("\r")

# using pop() to remove element at 2nd position
print("The popped element is : ", end="")
print(arr.pop(2))

# printing array after popping
print("The array after popping is : ", end="")
for i in range(0, 4):
    print(arr[i], end=" ")
print("\r")

# using remove() to remove 1st occurrence of 1
arr.remove(1)

# printing array after removing
print("The array after removing is : ", end="")
for i in range(0, 3):
    print(arr[i], end=" ")
```

输出：

```
The new created array is : 1 2 3 1 5
The popped element is : 3
The array after popping is : 1 2 1 5
The array after removing is : 2 1 5
```

数组中移除元素的复杂度：

- 时间复杂度：`O(1)`/`O(n)`（`O(1)` – 用于移除数组末尾的元素，`O(n)` – 用于移除数组开头的元素以及整个数组）
- 辅助空间：`O(1)`

## 数组的切片

在 Python 中，还有其他方法可以打印包含所有元素的整个数组，但我们使用切片操作来显示数组中选定范围内的元素。切片操作使用冒号 `(:)` 在数组上进行。要打印从范围开头到结尾的项目，使用 `[:Index]`；要打印从范围开头到结尾的元素，使用 `[:-Index]`；要打印从特定索引到结尾的元素，使用 `[Index:]`；要打印范围内的元素，使用 `[Start Index:End Index]`；要使用切片操作打印整个列表，使用 `[:]`。使用 `[::-1]` 可以逆序打印整个数组。

```python
# Python program to demonstrate
# slicing of elements in an Array

# importing array module
import array as arr

# creating a list
l = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
a = arr.array('i', l)
print("Initial Array: ")
for i in (a):
    print(i, end=" ")

# Print elements of a range
# using Slice operation
Sliced_array = a[3:8]
print("\nSlicing elements in a range 3-8: ")
print(Sliced_array)

# Print elements from a
# pre-defined point to end
Sliced_array = a[5:]
print("\nElements sliced from 5th "
      "element till the end: ")
print(Sliced_array)

# Printing elements from
# beginning till end
Sliced_array = a[:]
print("\nPrinting all elements using slice operation: ")
print(Sliced_array)
```

输出：

```
Initial Array:
1 2 3 4 5 6 7 8 9 10
Slicing elements in a range 3-8:
array('i', [4, 5, 6, 7, 8])
Elements sliced from 5th element till the end:
array('i', [6, 7, 8, 9, 10])
Printing all elements using slice operation:
array('i', [1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
```

## 在数组中搜索元素

要在数组中查找一个条目，我们使用 Python 内置的 `index()` 函数。此函数返回参数中指定值的第一个实例的索引。

```python
# Python code to demonstrate
# searching an element in array

# importing array module
import array

# initializing array with array values
# initializes array with signed integers
arr = array.array('i', [1, 2, 3, 1, 2, 5])

# printing original array
print("The new created array is : ", end="")
for i in range(0, 6):
    print(arr[i], end=" ")
print("\r")

# using index() to print index of 1st occurrence of 2
print("The index of 1st occurrence of 2 is : ", end="")
print(arr.index(2))

# using index() to print index of 1st occurrence of 1
print("The index of 1st occurrence of 1 is : ", end="")
print(arr.index(1))
```

输出：

```
The new created array is : 1 2 3 1 2 5
The index of 1st occurrence of 2 is : 1
The index of 1st occurrence of 1 is : 0
```

数组中搜索元素的复杂度：

- 时间复杂度：`O(n)`
- 辅助空间：`O(1)`

## 更新数组中的元素

要更新数组元素，只需将新值赋给需要更新的索引即可。

```python
# Python code to demonstrate
# how to update an element in array

# importing array module
import array

# initializing array with array values
# initializes array with signed integers
arr = array.array('i', [1, 2, 3, 1, 2, 5])

# printing original array
print("Array before updation : ", end="")
for i in range(0, 6):
    print(arr[i], end=" ")
print("\r")

# updating an element in an array
arr[2] = 6
print("Array after updation : ", end="")
for i in range(0, 6):
    print(arr[i], end=" ")
print()

# updating an element in an array
arr[4] = 8
print("Array after updation : ", end="")
for i in range(0, 6):
    print(arr[i], end=" ")
```

输出：

```
Array before updation : 1 2 3 1 2 5
Array after updation : 1 2 6 1 2 5
Array after updation : 1 2 6 1 8 5
```

数组中更新元素的复杂度：

- 时间复杂度：`O(n)`
- 辅助空间：`O(1)`

## 统计数组中的元素

要统计数组中的项目数量，我们必须使用 `count` 方法。

```python
import array

# Create an array of integers
my_array = array.array('i', [1, 2, 3, 4, 2, 5, 2])

# Count the number of occurrences of the element 2 in the array
count = my_array.count(2)

# Print the result
print("Number of occurrences of 2:", count)
```

输出：

```
Number of occurrences of 2: 3
```

数组中统计元素的复杂度：

- 时间复杂度：`O(n)`
- 辅助空间：`O(1)`

## 反转数组中的元素

要反转数组中的项目，我们只需使用 `reverse` 方法。

```python
import array

# Create an array of integers
my_array = array.array('i', [1, 2, 3, 4, 5])

# Print the original array
print("Original array:", *my_array)

# Reverse the array in place
my_array.reverse()

# Print the reversed array
print("Reversed array:", *my_array)
```

输出：

```
Original array: 1 2 3 4 5
Reversed array: 5 4 3 2 1
```

数组中反转元素的复杂度：

- 时间复杂度：`O(n)`
- 空间复杂度：`O(1)`

## 扩展数组中的元素

我们将探讨 Python 列表的 `extend()` 函数，并尝试理解它。

### 什么是扩展数组中的元素？

Python 使用数组作为在单个变量中保留多个共享相同数据类型值或元素的手段。`extend()` 函数本质上用于将一个可迭代对象中的项目附加到数组的末尾。简而言之，此方法允许将一个充满值的数组添加到已建立或预先存在的数组中，从而增加其大小。

列表 `extend()` 的语法：

`list.extend(iterable)`

这里，`iterable` 的所有元素都被添加到 `list1` 的末尾。

示例 1：

```python
# Python program to demonstrate
# Adding Elements to an Array

# importing "array" for array creations
import array as arr

# array with int type
a = arr.array('i', [1, 2, 3, 4, 5])

# printing original array
print("The before array extend : ", end=" ")
for i in range(0, 5):
    print(a[i], end=" ")
print()

# creating an array with using extend method
a.extend([6, 7, 8, 9, 10])

# printing original array
print("\nThe array after extend :", end=" ")
for i in range(0, 10):
    print(a[i], end=" ")
print()
```

输出：

```
The before array extend : 1 2 3 4 5
The array after extend : 1 2 3 4 5 6 7 8 9 10
```

示例 2：

```python
# Python program to demonstrate
# Creation of Array

# importing "array" for array creations
import array as arr

# creating an array with integer type
a = arr.array('i', [1, 2, 3, 4, 5, 6])

# printing original array
print("The Before extend array is :", end=" ")
for i in range(0, 6):
    print(a[i], end=" ")
print()
```

## 第十章：类与对象

Python 是一种面向对象的计算机语言。在 Python 中，几乎所有东西都是具有属性和函数的对象。类的作用类似于对象构造函数或构建事物的“蓝图”。

## 创建类

要创建一个类，请使用关键字 `class`：

示例

创建一个名为 `MyClass` 的类，其中包含一个名为 `x` 的属性：

```python
class MyClass:
    x = 5
```

## 创建对象

现在我们可以使用名为 `MyClass` 的类来创建对象：

示例

创建一个名为 `p1` 的对象，并打印 `x` 的值：

```python
p1 = MyClass()
print(p1.x)
```

## `__init__()` 函数

上面的示例是最基本形式的类和对象，因此在实际应用中用处不大。要理解类的概念，我们必须首先理解内置的 `__init__()` 方法。每个类都有一个名为 `__init__()` 的过程，它总是在类启动时被调用。使用 `__init__()` 方法为对象属性赋值或在创建对象时执行其他必要的活动：

示例

创建一个 `Person` 类，并使用 `__init__()` 方法为 `name` 和 `age` 赋值：

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

p1 = Person("John", 36)
print(p1.name)
print(p1.age)
```

## `__str__()` 函数

当类对象被表示为字符串时，`__str__()` 方法决定了应该返回什么。如果未设置 `__str__()` 函数，则返回对象的字符串表示：

示例

没有 `__str__()` 函数的对象的字符串表示：

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

p1 = Person("John", 36)
print(p1)
```

示例

有 `__str__()` 函数的对象的字符串表示：

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"{self.name}({self.age})"

p1 = Person("John", 36)
print(p1)
```

## 对象方法

对象中也可以找到方法。对象方法是属于对象的函数。

让我们为 `Person` 类添加一个函数：

示例

在 `p1` 对象上插入并运行以下函数以打印问候语：
