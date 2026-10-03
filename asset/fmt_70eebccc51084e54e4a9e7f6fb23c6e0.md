
如果大多数调用都使用具有特定值的参数，我们可以使用以下表示法将其设置为默认值：

```python
def count_letters(text, lc=True):
```

在这种情况下，使用单个参数调用`count_letters(iliad_opening)`将等同于：

```python
count_letters(iliad_opening, True)
```

函数具有`function`类型：

```python
type(count_letters)       # <class 'function'>
```

## 2.9 函数文档

### 2.9.1 文档字符串

编写大型程序时，用注释记录代码至关重要。对于函数，Python 有一个特定的文档字符串，称为*docstring*：位于函数名下方的一个字符串，通常包含函数的描述、其参数以及函数返回的内容，例如：

```python
def count_letters(text, lc=True):
    """
    统计文本中的字母数量
    参数：
        text：输入文本
        lc：小写。若为真，则将字符转换为小写
    返回：字母计数结果
    """
    ...
```

运行`help(function_name)`并传入函数名会打印其文档字符串：

```python
>>> help(count_letters)
Count the letters in a text...
```

### 2.9.2 类型注解

文档化函数的第二种方式是为其添加*签名*，即像 Java 或 C 语言那样，为参数和返回值添加类型注解。然而，与这些语言不同的是，解释器不会检查类型。它们是可选的，仅用于帮助程序员更轻松地理解和使用函数。我们在函数的第一行添加此注解。

对于`count_letter()`函数，有两个参数`text`和`lc`。我们用冒号后跟类型来注解它们，分别是字符串和布尔值：`str`和`bool`。函数返回`letter_count`，一个以字符串为键、整数为值的字典。该类型的语法是`dict[str, int]`。我们在参数列表和冒号之间插入此注解，并在前面加上箭头：

```python
def count_letters(text: str, lc=True: bool) -> dict[str, int]:
    """
    统计文本中的字母数量
    参数：
        text：输入文本
        lc：小写。若为真，则将字符转换为小写
    返回：字母计数结果
    """
    ...
```

类型注解在 Python 中相对较新，仍是一个不断发展的特性。我们不会详尽地描述它，因为其阐述可能冗长且复杂。相反，我们将在示例中使用它，当它能阐明代码时。

类型注解以及文档字符串也适用于我们将在本章后面看到的类和模块。

## 2.10 推导式与生成器

### 2.10.1 推导式

推导式是循环的一种替代方案，是一种简洁的语法表示法，用于创建列表、集合或字典。

Norvig (2007) 给出了一个优雅使用列表推导式的例子，他用 21 行 Python 代码编写了一个出色的拼写检查器。为了验证一个单词是否拼写正确，拼写检查器会在字典中查找它。如果一个单词不在字典中，并且可能是拼写错误，拼写检查器会通过例如删除该单词的一个字符来生成候选更正，希望能在字典中找到匹配项。详见本书第 3.7 节。

给定一个输入单词，我们可以通过两个步骤生成所有单字符删除的结果：首先，我们将单词分成两部分；然后删除第二部分的第一个字母。我们可以用两个推导式来编写这个操作，其语法接近集合论中的集合推导式。首先，我们生成分割：

```python
splits = [(word[:i], word[i:]) for i in range(len(word) + 1)]
```

其中我们遍历字符索引序列，并创建由前缀和剩余部分组成的对。

如果输入单词是*acress*，`splits`中的结果列表是：

```python
[('', 'acress'), ('a', 'cress'), ('ac', 'ress'),
 ('acr', 'ess'), ('acre', 'ss'), ('acres', 's'), ('acress', '')]
```

然后，我们应用删除操作，将前缀与去掉第一个字符的剩余部分连接起来。我们检查剩余部分是否为空列表：

```python
deletes = [a + b[1:] for a, b in splits if b]
```

`deletes`中的结果是：

```python
['cress', 'aress', 'acess', 'acrss', 'acres', 'acres']
```

其中*cress*和*acres*是字典中的单词。

推导式等同于循环。第一个推导式等同于：

```python
splits = []
for i in range(len(word) + 1):
    splits.append((word[:i], word[i:]))
```

第二个推导式等同于：

```python
deletes = []
for a, b in splits:
    if b:
        deletes.append(a + b[1:])
```

我们可以通过将外层方括号替换为花括号`{}`来以相同的方式创建集合和字典推导式。

### 2.10.2 生成器

列表推导式存储在内存中。如果列表很大，可能会超出计算机容量。生成器按需生成元素，因此可以处理更长的序列。

生成器的语法与列表推导式相同，只是我们将方括号替换为圆括号：

```python
splits_generator = ((word[:i], word[i:])
                    for i in range(len(word) + 1))
```

我们可以像遍历列表一样遍历这个生成器。语句：

```python
for i in splits_generator: print(i)
```

打印：

```python
('', 'acress')
('a', 'cress')
('ac', 'ress')
('acr', 'ess')
('acre', 'ss')
('acres', 's')
('acress', '')
```

然而，这种迭代只能进行一次。我们需要重新创建生成器才能再次遍历序列。

最后，我们也可以使用函数来创建生成器。为此，我们将`return`关键字替换为`yield`，如函数：

```python
def splits_generator_function():
    for i in range(len(word) + 1):
        yield (word[:i], word[i:])
```

该函数返回一个与前一个相同的生成器：

```python
splits_generator = splits_generator_function()
```

### 2.10.3 迭代器

我们刚刚看到，生成器只能迭代一次。Python 中具有此特性的对象称为迭代器。我们可以将迭代器想象为一个打开的文件（数据流），我们按顺序读取元素，直到到达文件末尾且没有更多数据可用。

我们可以使用`iter()`函数从某些现有对象（如字符串、列表或元组）创建迭代器，并使用`next()`函数返回下一个项目，如：

```python
my_iterator = iter('abc')
next(my_iterator)     # a
next(my_iterator)     # b
next(my_iterator)     # c
```

这个`next()`函数序列等同于一个`for`循环。当我们到达末尾且没有更多项目时，Python 会引发`StopIteration`异常：

```python
next(my_iterator)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
```

如果我们想再次使用这个迭代器，必须重新创建它。

迭代器是非常高效的设备，因为`next()`只在内存中加载一个项目，同时，对于初学者来说可能不如列表直观。

### 2.10.4 zip

现在让我们研究一个有用的迭代器：`zip()`。首先，我们创建三个字符串，分别包含拉丁字母、希腊字母和俄语西里尔字母：

```python
latin_alphabet = 'abcdefghijklmnopqrstuvwxyz'
len(latin_alphabet)         # 26
greek_alphabet = 'abgdezhjikl*μ*nxoprstufqyw'
len(greek_alphabet)         # 24
cyrillic_alphabet = 'абвгдеёжзийклмнопрстуфхцчшщъыьэюя'
len(cyrillic_alphabet)      # 33
```

`zip()`将字符串、列表或元组编织在一起，并创建一个元组迭代器，其中每个元组包含相同索引的项目：`latin_alphabet[0]`和`greek_alphabet[0]`，`latin_alphabet[1]`和`greek_alphabet[1]`，依此类推。如果字符串大小不同，`zip()`将在最短的字符串处停止。

以下代码将`zip()`应用于我们字母表的前三个字母：

```python
la_gr = zip(latin_alphabet[:3], greek_alphabet[:3])
la_gr_cy = zip(latin_alphabet[:3], greek_alphabet[:3],
               cyrillic_alphabet[:3])
```

并创建两个包含元组的迭代器：

```python
la_gr  # ('a', 'a'), ('b', 'b'), ('c', 'g')
la_gr_cy  # ('a', 'a', 'а'), ('b', 'b', 'б'), ('c', 'g', 'в')
```

创建后，我们像第一个示例中那样使用`next()`访问项目：

```python
next(la_gr)   # ('a', 'a')
next(la_gr)   # ('b', 'b')
next(la_gr)   # ('c', 'g')
```

直到到达末尾：

```python
...
next(la_gr)   # StopIteration
```

要多次遍历迭代器，要么每次重新创建它，要么将其转换为列表，如：

```python
la_gr_cy_list = list(la_gr_cy)
la_gr_cy_list       # [('a', 'a', 'а'), ('b', 'b', 'б'), ('c', 'g', 'в')]
la_gr_cy_list       # [('a', 'a', 'а'), ('b', 'b', 'б'), ('c', 'g', 'в')]
```

我们必须意识到，列表转换会遍历迭代器序列，如果我们尝试第二次转换`la_gr_cy`，我们只会得到一个空列表：

```python
list(la_gr_cy)   # []
```

要恢复原始的字母表列表，我们可以使用`zip(*)`反函数：

```python
la_gr_cy = zip(latin_alphabet[:3], greek_alphabet[:3], cyrillic_alphabet[:3])  # ('a', 'a', 'а'), ('b', 'b', 'б'), ('c', 'g', 'в')
zip(*la_gr_cy)  # ('a', 'b', 'c'), ('a', 'b', 'g'), ('а', 'б', 'в')
```

我们可以使用这个`zip(*)`迭代器来高效地转置一个列表的列表，即将输入中索引为`[i][j]`的每个项移动到输出中的索引`[j][i]`。这个操作类似于我们将在第 5.5.8 节中看到的矩阵转置。

```python
la_gr_cy_list  # [('a', 'a', 'а'), ('b', 'b', 'б'), ('c', 'g', 'в')]
list(zip(*la_gr_cy_list))  # [('a', 'b', 'c'), ('a', 'b', 'g'), ('а', 'б', 'в')]
```

## 2.11 模块

Python 附带了一组非常庞大的库，称为模块，例如包含一组数学函数的`math`模块。我们使用`import`关键字加载模块，并使用模块名作为前缀后跟一个点来使用其函数：

```python
import math
math.sqrt(2)          # 1.4142135623730951
math.sin(math.pi/2)   # 1.0
math.log(8, 2)        # 3.0
type(math)            # <class 'module'>
```

我们可以使用`as`关键字为模块创建别名：

```python
import statistics as stats
stats.mean([1, 2, 3, 4, 5])    # 3.0
stats.stdev([1, 2, 3, 4, 5])   # 1.5811388300841898
```

模块只是文件，其名称是模块名加上`.py`后缀。要导入文件，Python 首先搜索标准库、当前文件夹中的文件，然后是`PYTHONPATH`中的文件。

当 Python 导入模块时，它会执行其语句，就像我们运行：

```bash
$ python module.py
```

如果我们希望在从命令行运行程序和导入程序时有不同的执行方式，我们需要包含这个条件：

```python
if __name__ == '__main__':
    print("Running the program")
    # 其他语句
else:
    print("Importing the program")
    # 其他语句
```

第一个成员在程序从命令行运行时执行，第二个成员在导入时执行。

## 2.12 安装模块

Python 附带了一个标准模块库，如`math`。虽然很全面，但我们将在接下来的章节中使用不属于标准发行版的外部库，例如第 4 章《编码和注释方案》中的`regex`模块。我们可以使用 Python 包管理器`pip`来安装我们需要的模块。`pip`将从 Python 包索引（PyPI）检索它们并为我们获取。

要安装`regex`，我们只需运行命令：

```bash
$ pip install regex
```

或

```bash
$ python -m pip install regex
```

如果我们想升级已安装的模块，我们运行：

```bash
$ python -m pip install --upgrade regex
```

另一个选择是使用预装了包的 Python 发行版，如 Anaconda（[`www.anaconda.com/products/individual`](https://www.anaconda.com/products/individual)）。尽管如此，即使 Anaconda 有许多包，它也可能不包括某些特定程序所需的模块。那时我们将不得不安装它们。

## 2.13 基本文件输入/输出

Python 有一组内置的输入/输出函数来读写文件：`open()`、`read()`、`write()`和`close()`。在运行下面的代码之前，你需要一个文件。要遵循示例，请从麻省理工学院（MIT）古典学系下载荷马的《伊利亚特》和《奥德赛》：[`classics.mit.edu/`](https://classics.mit.edu/) 并将它们存储在你的计算机上。

以下几行打开并读取包含荷马《伊利亚特》的`iliad.txt`文件：

```python
try:
    f_iliad = open('iliad.mb.txt', 'r', encoding='utf-8')
    iliad_txt = f_iliad.read()
    f_iliad.close()
except:
    pass
```

其中`open()`以只读模式`r`打开文件并返回一个文件对象；`read()`读取文件的全部内容并返回一个字符串；`close()`关闭文件对象；在上面的代码中，我们使用了`try-except`块，以防文件不存在或我们无法读取它。

很容易忘记关闭文件。`with`语句是在块结束后自动关闭它的简写。在下面的代码中，我们使用`count_letter()`计算文本中的字母，并将结果存储在`iliad_stats.txt`文件中：`open()`使用写入模式`w`创建一个新文件，`write()`将结果作为字符串写入。

```python
iliad_stats = count_letters(iliad_txt)
with open('iliad_stats.txt', 'w') as f:
    f.write(str(iliad_stats))
    # 我们自动关闭文件
```

除了这些基本函数外，Python 还有用于读写各种文件格式的模块。

## 2.14 从互联网收集语料库

在上一节中，我们使用了荷马的《伊利亚特》，我们从 MIT 古典学系手动下载并将其存储在本地的`iliad.txt`文件中。实际上，使用 Python 的`requests`模块自动完成要容易得多。古典时期的文本很容易获得。例如，除了荷马，MIT 还维护了一个包含 400 多部希腊和拉丁作家作品的语料库，这些作品被翻译成英语。使用下面的代码，我们将从这个语料库中收集五个文本：荷马的《伊利亚特》和《奥德赛》，以及维吉尔的《牧歌集》、《农事诗》和《埃涅阿斯纪》，并将它们存储在我们的计算机上。

为此，我们首先创建一个包含其互联网地址的字典：
