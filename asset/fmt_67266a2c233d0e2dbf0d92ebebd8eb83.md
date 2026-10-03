
```python
classics_url = {
    'iliad': 'http://classics.mit.edu/Homer/iliad.mb.txt',
    'odyssey': 'http://classics.mit.edu/Homer/odyssey.mb.txt',
    'eclogue': 'http://classics.mit.edu/Virgil/eclogue.mb.txt',
    'georgics': 'http://classics.mit.edu/Virgil/georgics.mb.txt',
    'aeneid': 'http://classics.mit.edu/Virgil/aeneid.mb.txt'
}
```

然后我们使用`requests`模块和`get()`方法下载文本。我们使用`text`变量访问文本内容。我们将语料库存储在一个字典中，其中键是标题，值是文本：

```python
import requests
classics = {}
for key in classics_url:
    classics[key] = requests.get(classics_url[key]).text
```

MIT 的所有文本在开头和结尾都包含不应成为统计一部分的许可证信息。文本本身包含在两条虚线之间。我们使用正则表达式和`re.search()`函数提取它。我们将在第 3 章《语料库处理工具》中详细描述它们。现在，我们只需运行此代码：

```python
import regex as re
for key in classics:
    classics[key] = re.search(r'^-+$(.+)^-+$',
                              classics[key],
                              re.M | re.S).group(1)
classics['iliad'][:50]  # '\n\nBOOK II\n\nNow the other gods and the armed warrio'
```

我们现在可以将语料库保存在我们的机器上。一种可能性是将内容写入文本文件：

```python
with open('iliad.txt', 'w') as f_il, \
        open('odyssey.txt', 'w') as f_od:
    f_il.write(classics['iliad'])
    f_od.write(classics['odyssey'])
```

然而，这不会保留字典结构，更好的方法是使用 JavaScript 对象表示法（JSON），这是一种方便的数据格式，接近 Python 字典的结构，将保留结构。这里，我们将语料库输出到`classics.json`文件：

```python
import json
with open('classics.json', 'w') as f:
    json.dump(classics, f)
```

我们可以随后使用以下指令重新加载此文件：

```python
with open('classics.json', 'r') as f:
    classics = json.loads(f.read())
```

## 2.15 记忆函数和装饰器

### 2.15.1 记忆函数

记忆函数是记住结果而不是计算它的函数。这个过程也称为*记忆化*。斐波那契数列是一个案例，其中记忆函数提供了显著的执行速度提升。

斐波那契数列由以下关系定义：

$$F(n) = F(n - 1) + F(n - 2)$$

其中 $F(1) = F(2) = 1$。

Python 中的一个朴素实现很简单：

```python
def fibonacci(n):
    if n == 1:
        return 1
    elif n == 2:
        return 1
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)
```

然而，这个函数存在昂贵的双重递归，我们可以通过将结果存储在字典中来极大地改进它。这个存储结构`f_numbers`将节省指数级的重复计算：

```python
f_numbers = {}
def fibonacci2(n):
    if n == 1:
        return 1
    elif n == 2:
        return 1
    elif n in f_numbers:
        return f_numbers[n]
    else:
        f_numbers[n] = fibonacci2(n - 1) + fibonacci2(n - 2)
        return f_numbers[n]
```

### 2.15.2 装饰器

Python 装饰器是一种语法符号，用于简化记忆函数的编写（它们也可用于其他目的）。

装饰器需要一个通用的记忆函数来缓存已经计算过的结果。让我们定义它：

```python
def memo_function(f):
    cache = {}
    def memo(x):
        if x in cache:
            return cache[x]
        else:
            cache[x] = f(x)
            return cache[x]
    return memo
```

使用这个记忆函数，我们可以通过以下语句重新定义`fibonacci()`：

```python
fibonacci = memo_function(fibonacci)
```

这导致`memo()`被赋值给`fibonacci()`函数。当我们调用`fibonacci()`时，我们实际上调用的是`memo()`，它会查找缓存或调用原始的`fibonacci()`函数。

一个细节可能令人困惑：新函数是如何知道`cache()`变量及其初始化，以及`f`参数（即原始的`fibonacci()`函数）的值的？这是因为 Python 实现了一种闭包机制，使内部函数能够访问其外部函数的局部变量。

现在来看装饰器：Python 为记忆函数提供了一种简写符号；我们不必写：

```python
fibonacci = memo_function(fibonacci)
```

我们只需在`fibonacci()`之前用`@memo_function`行来装饰它：

```python
@memo_function
def fibonacci(n):
    ...
```

## 2.16 面向对象编程

尽管初看并不明显，Python 是一种面向对象的语言，其中所有的语言实体都是从类继承而来的对象：例如，字符串的`str`类。每个类都有一组方法，我们使用`object.method()`符号来调用它们。

### 2.16.1 类和对象

我们使用`class`关键字定义自己的类。在第 2.8 节中，我们编写了一个`count_letters()`函数，它基本上应用于文本。让我们用一个`Text`类来反映这一点，并将这个函数封装为该类的一个方法。此外，我们给`Text`类四个变量：内容、其长度和字母计数，这些将特定于每个对象，以及一个将被所有对象共享的字母表字符串。我们说`alphabet`是一个类变量，而`content`、`length`和`letter_count`是实例变量。

我们通过将函数作为代码块插入类中来封装它。在这些方法中，有一个是**构造函数**，它在创建对象时被调用。它的名字是`__init()__`。不幸的是，Python 中的这种表示法不像语言的其他部分那样直观，我们需要在方法以及实例变量中添加一个额外的`self`参数。这个`self`关键字表示对象本身。我们使用`__init()__`为`content`、`length`和`letter_count`变量赋初始值。

最终，我们得到了这个类：

```python
class Text:
    """Text class to hold and process text"""
    alphabet = 'abcdefghijklmnopqrstuvwxyz'
    def __init__(self, text: str = None):
        """The constructor called when an object
        is created"""
        self.content = text
        self.length = len(text)
        self.letter_counts = {}
    def count_letters(self, lc: bool = True) -> dict[str, int]:
        """Function to count the letters of a text"""
        letter_counts = {}
        if lc:
            text = self.content.lower()
        else:
            text = self.content
        for letter in text:
            if letter.lower() in self.alphabet:
                if letter in letter_counts:
                    letter_counts[letter] += 1
                else:
                    letter_counts[letter] = 1
        self.letter_counts = letter_counts
        return letter_counts
```

类的类型是`type`：

```python
type(Text)          # <class 'type'>
```

我们使用`Text(init_value)`语法创建新对象：

```python
txt = Text(iliad_opening)
```

对象的类型是其类：

```python
type(txt)           # <class '__main__.Text'>
```

我们使用以下符号访问实例变量：

```python
txt.length          # 100
```

我们以相同的方式创建和赋值新的实例变量：

```python
txt.my_var = 'a'    # 一个值为 'a' 的新实例变量
txt.content = classics['iliad']                    # txt.content 现在是字典的值
```

我们以相同的符号调用方法：

```python
txt.count_letters() # 返回 txt.content 的字母计数
```

最后，我们为类及其方法添加了**文档字符串**和签名。我们使用`.__doc__`变量访问文档字符串，如：

```python
Text.__doc__    # 'Text class to hold and process text'
Text.count_letters.__doc__                # 'Function to count the letters of a text'
```

或者使用`help()`函数。

### 2.16.2 子类化

使用类，我们可以构建一个层次结构，其中子类将从其父类继承方法。

让我们创建一个`Word`类，将其定义为`Text`的子类。每个单词都有一个类型，称为词性，如动词、名词、代词、形容词等。让我们将这个词性作为实例变量`part_of_speech`添加，并添加一个`annotate()`函数来为单词分配其词性。我们得到新的类：

```python
class Word(Text):
    def __init__(self, word: str = None):
        super().__init__(word)
        self.part_of_speech = None
    def annotate(self, part_of_speech: str):
        self.part_of_speech = part_of_speech
```

其中`super().__init__(word)`函数将调用`Text`的构造函数。

然后我们可以创建一个新单词：

```python
word = Word('Muse')
```

它继承了`Text`的实例变量：

```python
word.length         # 4
```

和方法：

```python
word.count_letters(lc=False)                    # {'M': 1, 'u': 1, 's': 1, 'e': 1}
```

我们也可以调用`Word`特有的方法：

```python
word.annotate('Noun')
```

并得到：

```python
word.part_of_speech # Noun
```

### 2.16.3 使用 Counter 类进行计数

我们创建的`Text`类在 Python 中有一个内置的等价物：`Counter`。它是`dict`的一个子类，具有计数功能，可以应用于任何可迭代对象：字符串、列表、元组等。我们通过传递可迭代对象作为参数来创建一个计数器：

```python
from collections import Counter
char_cnts = Counter(odyssey_opening)
char_cnts
# Counter({' ': 15,
# 'e': 9,
# 's': 9,
# ...
# '.': 1})
```

它返回一个`Counter`对象，这里是`char_cnts`，其中键是字符串的字符或列表的项，值是计数。`Counter`拥有字典的所有方法以及一些其他方法。我们特别有`most_common(n)`返回`n`个最常见的项，以及`total()`返回值的总和：

```python
char_cnt.most_common(3)  # [(' ', 15), ('e', 9), ('s', 9)]
char_cnt.total()         # 100
```

访问一个不存在的键会返回`0`，但是，与`defaultdict`不同，它不会创建该键：

```python
char_cnts['z']    # 0
'z' in char_cnts  # False
```

## 2.17 函数式编程

Python 通过`map`和`reduce`函数提供了一些函数式编程机制。

### 2.17.1 map()

`map()`使我们能够将一个函数应用于可迭代对象的所有元素，例如一个列表。`map()`的第一个参数是要应用的函数，第二个参数是可迭代对象。`map()`返回一个迭代器。

让我们使用`map()`来计算一系列文本的长度，在我们的例子中，是《*伊利亚特*》和《*奥德赛*》的开头句子。我们将`len()`应用于字符串列表，并将结果迭代器转换为列表以打印它。

```python
odyssey_opening = """Tell me, O Muse, of that many-sided hero who traveled far and wide after he had sacked the famous town of Troy."""

text_lengths = map(len, [iliad_opening, odyssey_opening])

list(text_lengths)     # [100, 111]
```

### 2.17.2 Lambda 表达式

现在，假设我们有一个文件列表而不是字符串列表，这里指的是`iliad.txt`和`odyssey.txt`。为了处理这个列表，我们可以将`map()`中的`len()`替换为一个读取文件并计算其长度的函数：

```python
def file_length(file: str) -> int:
    return len(open(file).read())
```

对于如此简短的函数，使用 lambda 表达式可以更紧凑地完成任务。Lambda 是一个匿名函数，用`lambda`关键字表示，后跟函数参数、冒号和返回的表达式。要计算文件的长度，我们编写如下 lambda：

```python
lambda file: len(open(file).read())
```

然后将其应用于我们的文件列表：

```python
files = ['iliad.txt', 'odyssey.txt']
text_lengths = map(lambda x: len(open(x).read()), files)
list(text_lengths)                  # [807485, 610483]
```

我们可以使用元组返回多个值。如果我们想同时保留文本及其长度，形成一个配对：`($text, length$)`，我们只需编写：

```python
text_lengths = (
    map(lambda x: (open(x).read(), len(open(x).read())),
        files))
text_lengths = list(text_lengths)
[text_lengths[0][1], text_lengths[1][1]]  # [807485, 610483]
```
