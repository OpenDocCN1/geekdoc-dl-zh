
```python
if x > 10:
    print("X is greater than 10")
else:
    print("X is 10 or less")
```

**注意：** Python 使用空格（或制表符）进行缩进。标准是每个缩进级别使用 4 个空格。缩进的一致性至关重要，因为 Python 依赖它来确定语句的分组。

## 1.2 变量与数据类型

在 Python 中，变量用于存储数据。Python 是动态类型的，这意味着你在创建变量时不需要声明其类型。

```python
x = 10          # 一个整数
name = "John"   # 一个字符串
pi = 3.14       # 一个浮点数
is_active = True # 一个布尔值
```

Python 支持多种内置数据类型，包括：

## 1.3 运算符

Python 包含多种运算符，用于对变量和值执行操作：

- **算术运算符**：`+`、`-`、`*`、`/`、`//`（整除）、`%`（取模）、`**`（幂运算）。
- **比较运算符**：`==`、`!=`、`<`、`>`、`<=`、`>=`。
- **逻辑运算符**：`and`、`or`、`not`。
- **赋值运算符**：`=`、`+=`、`-=`、`*=`、`/=`、`%=` 等。
- **身份运算符**：`is`、`is not`。
- **成员运算符**：`in`、`not in`。

## 1.4 控制流

Python 中的控制流通过条件语句和循环来处理。

- **条件语句**（`if`、`elif`、`else`）：用于根据条件执行操作。

```python
x = 5
if x > 10:
    print("Greater than 10")
elif x == 5:
    print("Equal to 5")
else:
    print("Less than 5")
```

**循环：** Python 支持两种主要的循环类型：`for` 和 `while`。

- **For 循环：** 用于遍历序列（如列表、元组或字符串）。

```python
for i in range(5):  # Will iterate over numbers from 0 to 4
    print(i)
```

- **While 循环：** 只要给定条件为 `True`，就会重复执行。

```python
count = 0
while count < 5:
    print(count)
    count += 1
```

## 1.5 函数

Python 中的函数允许你重用代码并使程序模块化。函数使用 `def` 关键字定义。

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")
```

函数也可以使用 `return` 关键字返回值：

```python
def add(a, b):
    return a + b

result = add(5, 10)
print(result)  # Output will be 15
```

## 2. 函数与模块

### 2.1 函数详解

函数有助于将复杂的程序分解为更小、更易于管理的部分。它们接收输入（称为参数），并可以返回输出（值）。

#### 函数参数与实参

你可以定义带有多个参数的函数，并在调用时传递实参。

```python
def multiply(a, b):
    return a * b

result = multiply(3, 4)  # Passing arguments 3 and 4
print(result)  # Output will be 12
```

#### 默认参数

Python 允许你为函数参数定义默认值，这样在调用函数时就不需要指定它们。

```python
def greet(name="Guest"):
    print(f"Hello, {name}!")

greet()        # Output: Hello, Guest!
greet("Bob")   # Output: Hello, Bob!
```

#### 可变长度参数

你可以使用 `*args` 表示位置参数，`**kwargs` 表示关键字参数，来创建接受可变数量参数的函数。

```python
def print_args(*args):
    for arg in args:
        print(arg)

print_args(1, 2, 3, 4)  # Output: 1, 2, 3, 4

def print_kwargs(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_kwargs(name="Alice", age=25)  # Output: name: Alice, age: 25
```

### 2.2 Python 中的模块

Python 中的模块是包含 Python 定义和语句的文件。它们有助于组织代码，并允许在不同的项目中重用。

#### 导入模块

你可以使用 `import` 关键字导入模块。例如，`math` 模块提供了数学函数：

```python
import math
print(math.sqrt(16))  # Output: 4.0
```

#### 导入特定函数

你可以从模块中导入特定的函数：

```python
from math import pi
```

#### 创建模块

你也可以通过在 `.py` 文件中编写 Python 代码并将其导入到另一个脚本中来创建自己的模块。

例如，如果你有一个名为 `mymodule.py` 的文件，其中包含一个函数：

```python
# mymodule.py
def say_hello(name):
    return f"Hello, {name}!"
```

你可以在另一个文件中导入并使用这个模块：

```python
import mymodule

print(mymodule.say_hello("Alice"))
```

## 3. 面向对象编程（OOP）基础

### 3.1 OOP 简介

面向对象编程是一种使用对象和类的编程范式。它是构建程序的一种强大方式，使其更易于管理和扩展。OOP 的关键概念包括：

- **类**：创建对象的蓝图（类定义了对象的属性和方法）。
- **对象**：类的实例。对象是根据类定义创建的。
- **方法**：在类内部定义的函数，用于操作对象中包含的数据。
- **属性**：在类内部定义的变量，表示与对象关联的数据。

### 3.2 创建类

Python 中的类使用 `class` 关键字创建。让我们定义一个简单的 `Car` 类：

```python
class Car:
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year

    def display_info(self):
        print(f"{self.year} {self.make} {self.model}")

# Creating an object of the Car class
my_car = Car("Toyota", "Corolla", 2020)
my_car.display_info()  # Output: 2020 Toyota Corolla
```

#### `__init__` 方法

在 Python 中，`__init__` 方法是一个特殊的方法，称为构造函数。它用于在创建对象时初始化对象的属性。当你创建一个新对象时，此方法会自动调用。

### 3.3 访问属性和方法

你可以使用点表示法访问对象的属性和方法：

```python
print(my_car.make)  # Output: Toyota
my_car.display_info()  # Output: 2020 Toyota Corolla
```

### 3.4 继承

继承是从现有类创建新类的一种方式。新类继承父类的所有属性和方法，并且可以添加或修改它们。

```python
class ElectricCar(Car):
    def __init__(self, make, model, year, battery_size):
        super().__init__(make, model, year)
        self.battery_size = battery_size

    def display_battery_info(self):
        print(f"Battery size: {self.battery_size} kWh")

# Creating an object of the ElectricCar class
my_electric_car = ElectricCar("Tesla", "Model S", 2022, 100)
my_electric_car.display_info()  # Output: 2022 Tesla Model S
my_electric_car.display_battery_info()  # Output: Battery size: 100 kWh
```

#### `super()` 函数

`super()` 函数用于调用父类的方法。在上面的例子中，我们使用 `super()` 调用了 `Car` 类的 `__init__` 方法。

### 3.5 多态

多态允许不同的类使用同名但实现不同的方法。例如，我们可以在子类中重写一个方法，使其具有不同的行为：

```python
class Dog:
    def speak(self):
        print("Woof!")

class Cat:
    def speak(self):
        print("Meow!")

def animal_sound(animal):
    animal.speak()

# Creating instances of Dog and Cat
dog = Dog()
cat = Cat()

animal_sound(dog)  # Output: Woof!
animal_sound(cat)  # Output: Meow!
```

在本指南中，我们涵盖了 Python 的基本构建块，包括基本语法、函数、模块和面向对象编程原则。这些概念构成了学习 Python 更高级主题的基础，例如使用库、数据科学和 Web 开发。

随着你继续学习 Python，定期练习编码、尝试不同的项目，并探索 Python 社区中庞大的库和框架生态系统非常重要。你编写的代码越多，你在这门强大而灵活的语言中就会变得越熟练。

## 第四章：理解自然语言处理（NLP）

- NLP 基础
- 分词与嵌入
- 文本数据预处理

### 理解自然语言处理（NLP）

自然语言处理（NLP）是人工智能（AI）中的一个领域，专注于使机器能够理解、解释和生成人类语言。它弥合了人类交流与机器理解之间的鸿沟，释放了构建聊天机器人、语言翻译系统、情感分析工具等应用程序的潜力。在本文中，我们将深入探讨 NLP 的基础知识，探索分词和嵌入等基础概念，并讨论处理文本数据所必需的预处理步骤。

## 自然语言处理基础

### 什么是自然语言处理？

自然语言处理结合了计算语言学、机器学习和深度学习，用于处理和分析自然语言数据。它涉及创建算法，使机器能够：

1. **理解语言：** 从文本或语音中提取含义和上下文。
2. **生成语言：** 创建类似人类的文本或语音回复。
3. **分析语言：** 对语言数据进行分类和组织，用于情感分析或主题建模等任务。

### 自然语言处理的关键应用

1. **机器翻译：** 将文本从一种语言转换为另一种语言（例如，谷歌翻译）。
2. **聊天机器人和虚拟助手：** Siri、Alexa 和 ChatGPT 等应用程序严重依赖自然语言处理。
3. **情感分析：** 确定文本的情感基调，常用于评论和社交媒体分析。
4. **文本摘要：** 自动生成较长文本的简洁摘要。
5. **命名实体识别：** 识别文本中的实体，如名称、日期和地点。
6. **语音识别：** 将口语转换为文本（例如，听写软件）。

### 自然语言处理的挑战

自然语言处理面临若干挑战，包括：

1. **歧义性：** 单词或句子可能根据上下文有多种解释。
2. **句法和语法：** 语言具有复杂且差异显著的规则。
3. **语义：** 理解上下文中单词和短语的含义。
4. **习语表达：** 其含义无法从单个单词推断的短语。
5. **多语言性：** 处理具有独特结构和习语的多种语言。

### 自然语言处理流程

典型的自然语言处理流程涉及以下步骤：

1. **文本获取：** 从文档、社交媒体或 API 等来源收集文本数据。
2. **文本预处理：** 清理和准备文本以供分析（例如，分词、规范化）。
3. **特征提取：** 将文本转换为数值表示（例如，嵌入向量）。
4. **模型训练：** 在处理后的数据上训练机器学习模型。
5. **评估：** 使用准确率或 F1 分数等指标评估模型性能。

## 分词与嵌入向量

### 分词

分词是将文本分解为称为标记的较小单元的过程。这些标记可以是单词、字符或子词，具体取决于分词策略。

1. **单词分词：**
   - 将文本拆分为单个单词。
   - 示例：
     - 输入："NLP is fascinating."
     - 输出：["NLP", "is", "fascinating", "."]

2. **子词分词：**
   - 将单词拆分为更小的有意义单元，常用于 BERT 和 GPT 等模型。
   - 示例：
     - 输入："unbelievable"
     - 输出：["un", "##believable"]

3. **字符分词：**
   - 将文本分解为单个字符。
   - 示例：
     - 输入："NLP"
     - 输出：["N", "L", "P"]

### 分词的重要性

- **促进文本分析：** 分词后的文本更易于处理和分析。
- **提高模型性能：** 适当的分词可确保更好的上下文理解。
- **降低维度：** 子词或字符分词减少了词汇表大小，使模型更高效。

### 词嵌入

词嵌入是捕获单词语义含义的数值表示。它们将文本数据转换为密集向量，这对于机器学习模型处理文本信息至关重要。

1. **独热编码：**
   - 将单词表示为二进制向量，词汇表中的每个单词对应一个维度。
   - 局限性：维度高且缺乏语义关系。

2. **Word2Vec：**
   - 由 Google 推出，它使用两种模型创建嵌入向量：
     - 连续词袋模型：根据上下文词预测目标词。
     - Skip-Gram 模型：根据目标词预测上下文词。

3. **GloVe：**
   - 结合了矩阵分解和基于上下文学习的优点。
   - 基于单词共现统计生成嵌入向量。

4. **FastText：**
   - 由 Facebook 开发，它为子词创建嵌入向量，捕获更详细的关系。

5. **Transformer 与上下文嵌入：**
   - BERT 和 GPT 等模型生成基于上下文捕获单词含义的嵌入向量。
   - 示例："river bank" 中的 "bank" 与 "financial bank" 中的 "bank" 具有不同的嵌入向量。

## 文本数据预处理

文本预处理是自然语言处理流程中的关键步骤。它涉及清理和准备文本数据，以提高下游模型的准确性和效率。

### 常见预处理步骤

1. **小写化：**
   - 将所有文本转换为小写以确保一致性。
   - 示例：
     - 输入："NLP is Powerful."
     - 输出："nlp is powerful."

2. **移除标点符号：**
   - 除非标点符号具有语义意义，否则将其移除。
   - 示例：
     - 输入："Hello, world!"
     - 输出："Hello world"

3. **停用词移除：**
   - 移除常用词（例如，"is"、"the"、"and"），这些词对语义意义贡献不大。

4. **词干提取与词形还原：**
   - **词干提取**：通过移除后缀将单词还原为词干形式。
     - 示例：
       - 输入："running, runs"
       - 输出："run"
   - **词形还原**：将单词转换为其基本词典形式。
     - 示例：
       - 输入："better"
       - 输出："good"

5. **分词：**
   - 将文本拆分为单词、子词或字符（如上所述）。

6. **处理数字：**
   - 用占位符（例如，`<NUM>`）替换数值或对其进行规范化。

7. **移除特殊字符：**
   - 移除非字母数字字符，除非它们相关（例如，社交媒体数据中的标签）。

### 高级预处理技术

1. **文本规范化：**
   - 通过移除重音符号、将 Unicode 转换为 ASCII 等方式标准化文本。

2. **处理缺失数据：**
   - 用占位符替换缺失或空值，或将其丢弃。

3. **拼写纠正：**
   - 使用 TextBlob 或 SymSpell 等库纠正拼写错误的单词。

4. **命名实体识别：**
