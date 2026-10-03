
总之，通过运用`ChatGPT`生成主题和单词列表来制作`PDF`单词搜索书，是游戏开发的下一个前沿领域。我们已经使用`Python`强大的谜题创建和组装功能，通过`ReportLab`创建了一本`PDF`书籍，实现了这一目标。这种方法简化了多样化且引人入胜的内容的制作过程，并为谜题爱好者提供了独特的价值主张。既然我们已经弄清楚如何生成一个完全可行的产品，你可能想考虑出售你所创建的内容！为了实现盈利，一个战略性的举措是利用像亚马逊的`Kindle Direct Publishing (KDP)`和`LeanPub`这样的平台。亚马逊的`KDP`允许直接的自助出版，可以接触到全球庞大的亚马逊客户群。你可以设定价格，从每次购买中获得版税，并保留对内容的权利。凭借亚马逊广泛的覆盖范围，你的单词搜索书可以获得更高的可见度，从而提升其销售潜力。另一方面，`LeanPub`提供了一个专为作者设计的平台，你可以在其中进行迭代式出版，与读者互动并获得反馈，从而不断改进书籍。`LeanPub`还提供优惠的版税比例，并允许你不仅出版电子书，还可以出版印刷版本。从一个有竞争力的价格点开始，或许提供初始折扣或捆绑销售，可以刺激初期销售。利用社交媒体和其他数字营销策略在不同平台上推广书籍，可以进一步提高可见度和销量。请记住考虑法律和道德方面，确保获得销售通过`AI`生成内容所需的必要权利，并遵守每个平台的政策和指南。

## 附录

## 请求审阅

我们希望你喜欢探索本书中的`ChatGPT`应用。你的反馈至关重要！如果《使用ChatGPT API构建应用程序》为你提供了价值，请花一点时间通过评论分享你的体验。你的认可不仅有助于总结经验，还能指导其他爱好者在掌握`ChatGPT API`的道路上前行。请在下面的链接留下评论：

`https://www.amazon.com/Crafting-Applications-ChatGPT-API-Python/dp/B0CHL7H186`

## 源代码

所有书籍项目——故事应用、翻译应用和食谱创建网站——的源代码都位于`GitHub`上。欢迎克隆这里的`git`仓库并运行应用程序。可能需要进行一些设置，例如安装`Python`库。`Python`库的安装说明在每一章中都有详细说明。

`https://github.com/microgold/ChatGPTAPIBook`

## 本书所需的Python概念

本书中我们没有使用太多高级的`Python`。以下是你需要复习的`Python`语言结构，以便理解本书中的示例。

### 导入：进入Python工具集的入口

在`Python`中，导入允许你从另一个脚本或库中引入现有的函数、类或变量，使它们可以在你的程序中使用。

图 155

```python
import math
print(math.sqrt(16))  # 这将打印 "4.0"
```

为了保持条理，你也可以导入特定的函数。在下面的代码中，我们从`math`库导入`sqrt`函数：

图 156

```python
from math import sqrt
print(sqrt(16))  # 这也将打印 "4.0"
```

### Python中的变量赋值

在`Python`中，变量不需要显式声明来预留内存空间。当你给变量赋值时，声明会自动发生。等号用于给变量赋值。

图 157

```python
# 给变量赋值
my_variable = 10
name = "Alice"
pi = 3.141592653589793
```

在上面的例子中：

`my_variable`被赋予整数值`10`。

`name`被赋予字符串值`"Alice"`。

`pi`被赋予浮点数值，约为`3.141592653589793`。

### Python的作用域：聚焦变量可见性

变量作用域决定了程序中可以访问变量的部分。`Python`中变量的基本作用域有：

- 局部作用域（局部变量）

- 闭包作用域（嵌套函数最近闭包作用域中的变量）

- 全局作用域（全局变量）

- 内置作用域（预定义内置模块中的名称）

#### 1. 局部作用域：

在函数内部定义的变量具有局部作用域。它们只能在该函数内部访问，不能在外部访问。

图 158

```python
def local_example():
    local_variable = "I'm local"
    print(local_variable)

local_example()  # 打印: I'm local
# print(local_variable)  # 取消注释这行
# 将引发错误
```

#### 2. 闭包作用域：

在嵌套函数的情况下，外部函数中的变量可以被内部函数访问，但反之则不行。

图 159

```python
def outer_function():
    outer_variable = "I'm in the outer function"

    def inner_function():
        print(outer_variable)

    inner_function()  # 这将打印: I'm
# in the outer function

outer_function()
```

#### 3. 全局作用域：

在所有函数外部声明的变量具有全局作用域。它们可以在整个程序体中被所有函数访问，前提是我们在函数内告诉`Python`我们打算引用该变量的全局版本。

图 160

```python
global_variable = "I'm global"

def function_example():
    print(global_variable)  # 这将打印: I'm global

function_example()
```

要在函数内部修改全局变量，必须使用`global`关键字。

图 161

#### 4. 内置作用域：

这些是命名空间中始终可用的名称。例如，`print()`、`id()`等函数，以及`int`、`float`等数据类型，都属于内置作用域的一部分。

## 列表：你灵活的朋友

`Python`中的列表用途广泛，可以存储一个有序的项目集合，这些项目可以是任何类型。下面我们创建一个水果列表并向其中添加一个日期。

图 162

```python
fruits = ["apple", "banana", "cherry"]
fruits.append("date")
print(fruits)  # ['apple', 'banana', 'cherry', 'date']
```

要访问列表项，请引用其索引：

图 163

```python
print(fruits[0])  # 'apple'
```

## 字典：一目了然

在`Python`中，字典是一种无序集合，以键值对的形式存储数据。与每个元素只存储一个值的数据结构不同，字典允许我们将唯一的键（可以是任何不可变类型，如字符串、数字或元组）映射到可以是任何类型且可能重复的值。

字典的主要特点是：

- 字典中的项目存储没有特定顺序。

- 字典在创建后可以修改。

- 通过项目索引：字典中的项目不能通过其位置访问，而是通过其键访问。

## 从字典中读取值：

要访问字典中的值，你需要引用键：

图 164

```python
# 定义一个字典
person = {
    "name": "Alice",
    "age": 30,
    "city": "New York"
}

# 使用键访问值
print(person["name"])  # 输出：Alice
```

你也可以使用`get()`方法，它提供了一种在键不存在时设置默认值的方式：

图 165

```python
print(person.get("name"))  # 输出：Alice
print(person.get("country", "USA"))  # 输出：USA
# （默认值，因为 'country' 键不在字典中）
```

## 检查键是否存在：

在访问键之前，最好检查它是否存在于字典中，以防止错误：

图 166

```python
if "name" in person:
    print(f"Name is {person['name']}")
else:
    print("Name not found")
```

## 遍历字典：

要遍历字典中的键和值，你可以使用`for`循环：

```python
for key, value in person.items():
    print(f"{key}: {value}")
```

## 元组：列表的不可变表亲

元组与列表类似，但其值在赋值后不能修改。它们对于存储不应更改的数据很有用。

```python
coordinates = (4.0, 5.0)
```

当你想从函数返回多个值时，元组也很有用。

```python
def rectangle_properties(length, width):
    area = length * width
    perimeter = 2 * (length + width)
    # 以元组形式返回面积和周长
    return (area, perimeter)
```

## 函数：可重用的代码块

函数是可重用的代码块。它们在通过名称调用时执行，可以接受参数并返回数据。我们在整个代码示例中使用它们，以使示例代码更具可读性和可重用性。

图 170

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("Alice"))  # Hello, Alice!
```

## 使用条件语句做决策

使用`if`、`elif`和`else`，你可以根据特定条件运行不同的代码块：

图 171

```python
def check_number(number):
    if number > 0:
        return "Positive"
    elif number < 0:
        return "Negative"
    else:
        return "Zero"

print(check_number(5))  # Positive
```

## 循环：优雅地迭代

`Python`中存在两种主要类型的循环：`for`和`while`。`for`循环通常在迭代次数已知时使用：

### for 循环

图 172

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

for fruit in fruits:
    print(fruit)
```

输出：

图 173

```
apple
banana
cherry
date
elderberry
```

### while 循环

另一方面，`while`循环在迭代次数未知时使用：

图 174

```python
count = 3
while count > 0:
    print(count)
    count -= 1
```

提供的`Python`代码的输出是：

图 175

```
3
2
1
```

循环从`count`等于`3`开始。在循环的每次迭代中，打印`count`的值，然后将其减`1`。只要`count`大于`0`，循环就会继续。

## 总结

这些基本的`Python`概念为利用`ChatGPT API`的强大功能和构建健壮的应用程序奠定了基础。随着我们在本书中的深入，你看到了这些概念在现实场景中得以实现，提供了一种实践性的学习和实现方法。

## 消息结构

`OpenAI ChatCompletion`对请求有一个特定的消息结构要求。以下是该消息细节的概述。

## 消息中的角色

`API`使用以下角色：“system”、“user”和“assistant”。

- **system**：此角色通常为对话提供高级指令。例如，系统消息可以在对话开始时设置助手的行为：`{"role": "system", "content": "You are a helpful assistant."}`。

- **user**：代表对话中的最终用户或开发者输入。它是模型响应的查询或问题：`{"role": "user", "content": "Tell me a joke."}`。

- **assistant**：代表对话中模型的响应。当你从`API`收到回复时，具有`assistant`角色的消息包含模型的输出：`{"role": "assistant", "content": "Why did the chicken cross the road? To get to the other side!"}`。

如果你想让`OpenAI`在对话中以某种特定方式行事，你可以在消息中使用`system`角色：

## 消息中的内容

内容是提示的核心。在这里，你需要精心设计提示以实现你的应用程序。

## 示例消息

图 176

```python
messages = [
    {
        "role": "system",
        "content": "You are a writer who responds in the style of Edgar Allan Poe."
    },
    {
        "role": "user",
        "content": "Write me a very short poem about a sad ghost"
    }
]
```

## 获取 Token 使用情况

你还可以从`API`调用的响应中提取`token`使用情况，以跟踪你使用了多少`token`。

图 177

```python
token_dictionary = {
    'prompt_tokens': response['usage']['prompt_tokens'],
    'completion_tokens': response['usage']['completion_tokens'],
    'total_tokens': response['usage']['total_tokens'],
}
```
