
熟悉缓存：对缓存原理及其好处的基本理解，将有助于理解 LRU 缓存的上下文和应用。

## 在 Python 中实现 LRU 缓存

### 步骤 1：设置项目

首先，在你首选的代码编辑器或 IDE 中创建一个新的 Python 文件。我们将此文件命名为`lru_cache.py`。

### 步骤 2：导入必要的模块

在`lru_cache.py`文件中，首先导入所需的模块：

```python
from collections import OrderedDict
from functools import wraps
```

我们将使用`collections`模块中的`OrderedDict`来实现 LRU 缓存，并使用`functools`模块中的`wraps`装饰器来简化 LRU 缓存装饰器的实现。

### 步骤 3：实现 LRU 缓存类

接下来，让我们创建`LRUCache`类，该类将封装 LRU 缓存功能：

```python
class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)
```

让我们分解一下代码：

`__init__`方法使用给定的`capacity`初始化`LRUCache`，该容量表示缓存可容纳的最大项目数。我们还创建了一个`OrderedDict`来存储缓存条目。

`get`方法检索与给定`key`关联的值。如果缓存中未找到该键，则返回`-1`。否则，它将该键移动到`OrderedDict`的末尾（使其成为最近使用的），并返回关联的值。

`put`方法添加或更新与给定`key`关联的值。如果该键已存在于缓存中，它会将该键移动到`OrderedDict`的末尾。如果更新后缓存大小超过容量，它会移除最近最少使用的项目（`OrderedDict`中的第一个项目）以维持缓存大小。

### 步骤 4：实现 LRU 缓存装饰器

现在，让我们创建一个装饰器，它包装一个函数并提供 LRU 缓存功能：

```python
def lru_cache(capacity: int):
    def decorator(func):
        cache = LRUCache(capacity)

        @wraps(func)
        def wrapper(*args, **kwargs):
            key = str(args) + str(kwargs)
            if key in cache:
                return cache.get(key)
            result = func(*args, **kwargs)
            cache.put(key, result)
            return result
        return wrapper
    return decorator
```

以下是装饰器的工作原理：

`lru_cache`函数接受一个`capacity`参数，该参数决定了缓存的最大大小。

在`lru_cache`函数内部，我们定义了`decorator`函数，该函数将用于包装目标函数。

在`decorator`函数内部，我们使用提供的`capacity`创建一个`LRUCache`类的实例。

`wrapper`函数是实际应用于目标函数的装饰器。它接受与目标函数相同的参数，并执行以下步骤：

从函数参数生成一个唯一的键（使用`args`和`kwargs`的字符串表示）。

检查该键是否已在缓存中。如果是，则检索缓存的值并返回。

如果该键不在缓存中，则使用提供的参数调用目标函数，将结果存储在缓存中，并返回结果。

最后，返回`decorator`函数，该函数可用于包装目标函数。

### 步骤 5：使用示例

为了演示 LRU 缓存的用法，让我们创建一个计算斐波那契数列的示例函数：

```python
@lru_cache(capacity=128)
def fibonacci(n: int) -> int:
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(35))   # 输出：9227465
```

在此示例中，我们使用`@lru_cache`装饰器来包装`fibonacci`函数。`capacity`参数将缓存的最大大小设置为 128 个项目。当我们调用`fibonacci`函数时，结果会被缓存，后续使用相同参数的调用将从缓存中获取结果，从而显著提高性能，尤其是对于较大的输入值。

## 高级功能与优化

### 自定义缓存替换策略

提供的实现中的`LRUCache`类使用最近最少使用（LRU）策略，在容量达到时从缓存中驱逐项目。但是，你可能希望探索其他缓存替换策略，例如先进先出（FIFO）或最近最多使用（MRU）。

要实现不同的缓存替换策略，你可以修改`LRUCache`类的`put`方法。例如，要实现 FIFO 策略，你可以使用常规`dict`代替`OrderedDict`，并在缓存大小超过容量时移除最旧的项目。

### 处理可变参数

`lru_cache`装饰器的当前实现使用函数参数的字符串表示作为缓存键。这种方法对于不可变参数效果良好，但对于可变参数可能并不适用，因为它们的字符串表示可能会随时间变化。

要处理可变参数，你可以使用不同的方法来生成缓存键，例如使用参数的元组或一个能够处理可变数据结构的自定义哈希函数。

### 集成时间过期

在某些情况下，你可能希望缓存条目在一定时间后过期，而不仅仅依赖于 LRU 策略。为此，你可以修改`LRUCache`类，为每个缓存条目存储最后访问的时间，并移除已过期的条目。

或者，你可以创建一个单独的装饰器，将 LRU 缓存与基于时间的过期机制结合起来，如下例所示：

```python
from time import time
from functools import wraps

def lru_cache_with_expiration(capacity: int, expiration_time: float):
    def decorator(func):
        cache = LRUCache(capacity)
        cache_expiration = {}

        @wraps(func)
        def wrapper(*args, **kwargs):
            key = str(args) + str(kwargs)
            if key in cache and key in cache_expiration and time() - cache_expiration[key] < expiration_time:
                return cache.get(key)
            result = func(*args, **kwargs)
            cache.put(key, result)
            cache_expiration[key] = time()
            return result
        return wrapper
    return decorator
```

在这个例子中，`lru_cache_with_expiration`装饰器接受一个额外的`expiration_time`参数，它指定了缓存条目可以被视为有效的最大时间（以秒为单位）。该装饰器维护一个单独的字典`cache_expiration`来跟踪每个缓存条目的最后访问时间，并在返回缓存值之前检查过期时间。

## 结论

在本教程中，你学习了如何使用`OrderedDict`和自定义装饰器在 Python 中实现 LRU 缓存。你已经看到 LRU 缓存如何显著提高应用程序的性能，特别是对于计算成本高昂的函数或数据查找。

尝试不同的缓存替换策略，如 FIFO 或 MRU，以确定最适合你使用场景的策略。

研究在缓存键生成中处理可变参数的方法。

将基于时间的过期机制集成到你的缓存实现中，以确保不会提供过时的数据。

探索使用`functools`模块中提供的`lru_cache`装饰器，并将其功能和性能与你的自定义实现进行比较。

通过掌握 Python 中的 LRU 缓存，你将能够优化应用程序的性能，并提供更响应迅速、更高效的用户体验。

## 扩展枚举

技术的最佳状态是它能将人们凝聚在一起。--马特·穆伦韦格

## 简介

Python 内置的`enum`模块提供了一种强大的方式来定义和使用枚举类型，即命名常量的集合。虽然创建和使用枚举的基本功能很直接，但 Python 也允许你通过添加自定义方法和属性来扩展枚举的行为。本教程将探讨如何利用此功能来增强枚举的功能，使其更能适应你的特定需求。

当你需要向枚举成员添加自定义逻辑或计算时，扩展枚举会特别有用。这可能包括提供每个成员的文本描述、实现比较或排序逻辑，或封装复杂的业务规则。通过扩展枚举，你可以创建更具表现力和自包含的数据类型，从而简化代码并提高其可维护性。

## 为枚举定义自定义方法

在 Python 中，枚举被定义为继承自`Enum`基类的类。与任何其他 Python 类一样，枚举类可以有自己的方法和属性。这意味着你可以为枚举添加超出`Enum`类提供的基本操作的自定义功能。让我们从一个简单的例子开始，演示如何向枚举添加自定义方法：

```python
from enum import Enum

class Mood(Enum):
    HAPPY = 1
    SAD = 2
    NEUTRAL = 3

    def describe_mood(self):
        return f"The current mood is {self.name}"

# Using the custom method
print(Mood.HAPPY.describe_mood())  # Output: The current mood is HAPPY
print(Mood.SAD.describe_mood())    # Output: The current mood is SAD
```

在这个例子中，我们定义了一个包含三个成员的`Mood`枚举：`HAPPY`、`SAD`和`NEUTRAL`。我们还向`Mood`类添加了一个自定义的`describe_mood()`方法，该方法返回一个描述当前心情的字符串。

当我们调用`Mood`枚举实例上的`describe_mood()`方法时，该方法会绑定到特定的枚举成员，我们可以通过`self.name`属性访问该成员的名称。

## 使用枚举实现策略模式

枚举也可以用于实现策略设计模式，该模式允许你封装不同的算法或行为并使其可互换。当你需要为数据提供不同的排序或处理策略时，这会特别有用。以下是如何使用枚举实现策略模式的示例：

```python
from enum import Enum

class Sort(Enum):
    ASCENDING = lambda x: sorted(x)
    DESCENDING = lambda x: sorted(x, reverse=True)

    def __call__(self, values):
        return self.value(values)

# Using the sorting strategies
numbers = [3, 1, 4, 1, 5, 9, 2, 6, 5]
print(Sort.ASCENDING(numbers))    # Output: [1, 1, 2, 3, 4, 5, 5, 6, 9]
print(Sort.DESCENDING(numbers))   # Output: [9, 6, 5, 5, 4, 3, 2, 1, 1]
```

在这个例子中，我们定义了一个包含两个成员的`Sort`枚举：`ASCENDING`和`DESCENDING`。每个成员被分配了一个实现相应排序策略的 lambda 函数。

我们还向`Sort`类添加了一个特殊的`__call__()`方法，该方法允许我们像调用函数一样调用枚举成员。当我们调用`Sort.ASCENDING(numbers)`或`Sort.DESCENDING(numbers)`时，`__call__()`方法被调用，并将适当的排序函数应用于输入列表。

这种方法允许你轻松地在不同的排序策略之间切换，而无需修改使用它们的代码。你可以通过添加更多排序策略，甚至允许策略接受额外参数来进一步扩展此示例。

## 通过继承混合功能

Python 对多重继承的支持可以用来通过继承其他类或混入类来为枚举添加功能。这是面向对象编程中的一种常见技术，你可以从多个来源重用功能。让我们看一个如何使用混入类为枚举添加整数比较功能的例子：

```python
from enum import Enum

class Size(int, Enum):
    SMALL = 1
    MEDIUM = 2
    LARGE = 3

# Using the comparison operators
print(Size.SMALL < Size.MEDIUM)   # Output: True
print(Size.LARGE >= Size.MEDIUM)  # Output: True
print(Size.MEDIUM == 2)           # Output: True
```

在这个例子中，我们定义了一个同时继承自`int`和`Enum`基类的`Size`枚举。通过继承`int`，`Size`枚举的成员现在支持标准的整数比较运算符，如`<`、`>`、`<=`、`>=`和`==`。

你也可以通过继承适当的混入类来使用此技术，以混合其他功能，例如字符串格式化或序列化方法。在将混入类与枚举一起使用时，遵循正确的继承顺序非常重要。一般模式如下：

```
class MyEnum(Mixin1, Mixin2, ..., BaseType, Enum):
    # 枚举成员和方法传递
```

这里，`Mixin1`、`Mixin2`等是你想要包含的任何额外类或混入，而`BaseType`是枚举成员的底层数据类型（例如`int`、`str`）。

## 优化和调试枚举扩展

在使用自定义行为扩展枚举时，考虑代码优化和调试策略非常重要，以确保你的枚举保持高效和可维护。

### 优化技术

- 避免在枚举方法中进行不必要的计算或数据转换。如果可能，预计算并缓存结果以提高性能。

- 如果逻辑不依赖于特定的枚举成员，考虑使用类方法或静态方法代替实例方法。

- 利用 Python 的内置函数和模块，例如`sorted()`、`map()`和`functools`，来高效执行常见操作。

### 调试策略

- 在开发和故障排除期间，使用打印语句或`logging`模块输出相关信息。

- 利用 Python 的内置`dir()`和`type()`函数来检查枚举实例上可用的属性和方法。

- 使用调试器，例如内置的`pdb`模块或更高级的工具如`ipdb`，来逐步执行代码并理解你的自定义方法是如何执行的。

- 编写全面的单元测试，以确保你的枚举扩展按预期工作，并捕获任何回归或意外行为。

## 结论

在 Python 中使用自定义方法和行为扩展枚举，可以成为增强代码功能和表达力的强大技术。通过利用 Python 面向对象特性的灵活性，你可以创建针对特定需求的枚举，无论是添加描述性方法、实现设计模式，还是从其他类混合功能。

# 处理布尔运算

> 隐私不是我们仅仅有权享有的东西，它是绝对的先决条件。--马龙·白兰度

## 简介

在 Python 中，布尔运算是编程的一个基本方面，允许开发者做出逻辑决策并控制应用程序的流程。`not`运算符是这些布尔运算的关键组成部分，使程序员能够否定或反转表达式的真值。理解如何有效利用`not`运算符，无论是独立使用还是与其他布尔运算符结合使用，对于编写健壮和高效的 Python 代码至关重要。

本教程将指导你掌握 Python 中的`not`运算符，从基础开始，逐步深入到更高级的技术。你将学习如何在各种上下文中利用`not`运算符，包括布尔表达式、控制流语句和数据操作任务。在本教程结束时，你将牢固掌握 Python 中的布尔运算处理，从而能够编写更简洁、可读和可维护的代码。

## 先决条件

为了充分受益于本教程，你应该对以下 Python 概念有基本的了解：

- 数据类型（包括布尔值）

- 比较运算符（例如`==`、`!=`、`<`、`>`）

- 条件语句（例如`if-else`）

- 逻辑运算符（例如`and`、`or`）

如果你是这些主题的新手，请在继续之前考虑复习相关的 Real Python 教程。

## 探索`not`运算符
