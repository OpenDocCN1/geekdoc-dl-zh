
### 表 3.10 一些预定义字符类及其在 Perl 中的定义（引自 Wall 等人，2000 年）

这些类在 Python 的正则表达式模块中也可用。但请注意，`\w` 类的内容在 Python 中有所不同，因为它包含了带重音的字符。始终优先使用带有 `\p{...}` 表示法的 Unicode 类，我们将在第 4 章《编码与标注方案》中看到。

| 表达式 | 描述 | 等价形式 |
| :--- | :--- | :--- |
| `\w` | 任何单词字符：字母、数字或下划线 | `[a-zA-Z0-9_]` |
| `\W` | 任何非单词字符 | `[^\w]` |
| `\s` | 任何空白字符：空格、制表符、换行符、回车符或换页符 | `[ \t\n\r\f]` |
| `\S` | 任何非空白字符 | `[^\s]` |
| `\d` | 任何数字 | `[0-9]` |
| `\D` | 任何非数字 | `[^0-9]` |
| `\p{L}` | 任何 Unicode 字母。包括带重音的字母 | |
| `\P{L}` | 任何 Unicode 非字母 | |
| `\p{Ll}` | 任何 Unicode 小写字母。包括带重音的字母 | |
| `\p{Lu}` | 任何 Unicode 大写字母。包括带重音的字母 | |
| `\p{N}` | 任何 Unicode 数字 | |
| `\p{P}` | 任何 Unicode 标点符号 | |

### 表 3.11 Python 中匹配不可打印字符的一些元字符

| 元字符 | 描述 | 示例 |
| :--- | :--- | :--- |
| `^` | 匹配字符串的开头 | `^ab*c` 匹配 `ac`、`abc`、`abbc`、`abbbc` 等，当它们位于字符串开头时 |
| `$` | 匹配字符串的结尾 | `ab?c$` 匹配 `ac` 和 `abc`，当它们位于字符串结尾时 |
| `\b` | 匹配单词边界 | `\babc` 匹配 `abcd` 但不匹配 `dabc`；`bcd\b` 匹配 `abcd` 但不匹配 `abcde` |

#### 3.3.6 不可打印符号或位置

一些元字符匹配位置和不可打印符号。位置或**锚点**允许我们搜索具有特定位置的模式。它们分别使用脱字符 `^` 和美元符号 `$` 来编码字符串的开始和结束。

表达式 `^Chapter` 匹配以 *Chapter* 开头的字符串，`[0-9]+$` 匹配以数字结尾的字符串。我们可以将两者组合成 `^Chapter [0-9]+$`，它匹配仅由 *Chapter* 一词和一个数字组成的字符串，例如 *Chapter 3*。

命令行逐行读取文件：

```
egrep '^[aeiou]+$' file
```

并匹配 *file* 中仅包含元音的行。

类似地，在 Python 中，锚点 `\b` 匹配单词边界。表达式 `\bace` 匹配 *aces* 和 *acetylene* 但不匹配 *place*。相反，`ace\b` 匹配 *place* 但不匹配 *aces* 或 *acetylene*。表达式 `\bact\b` 精确匹配单词 *act*，而不匹配 *react* 或 *acted*。表 3.11 总结了锚点和一些不可打印字符。

从表 3.11 和 2.1 中，你可能已经注意到元字符 `\b` 有两种不同的含义：在正则表达式中表示单词边界，或在 Python 字符串中表示退格符。事实上，它的解释取决于上下文：在字符类中它是退格符；否则，它匹配单词边界。

#### 3.3.7 并集与布尔运算符

我们已经回顾了编写正则表达式的基本结构。一个强大的特性是，我们还可以像处理自动机一样，使用运算符组合表达式。用数学术语来说，我们说它们定义了一种代数。用一个更简单的类比来说，这意味着我们可以像处理算术表达式一样排列正则表达式。例如，这意味着重复元字符 `*` 或 `+` 不仅可以应用于前一个字符，还可以应用于前一个正则表达式。这极大地简化了复杂表达式的设计，使其非常灵活。

在某些情况下，贪婪策略并不合适。为了在网页中显示句子：

They match **as early** and **as many** characters as they can.

并将两个短语设置为粗体，我们需要特定的标签，我们将它们插入源文件中。使用网页语言 HTML，该句子可能被标注为：

```
They match <b>as early</b> and <b>as many</b> characters as
they can.
```

其中 `<b>` 和 `</b>` 分别标记粗体短语的开始和结束。（我们将在第 4 章《编码与标注方案》中更详细地了解标注框架。）

一个用于搜索和提取粗体短语的正则表达式可能是：

```
<b>.*</b>
```

不幸的是，将此正则表达式应用于该句子将匹配一个单一的字符串：

```
<b>as early</b> and <b>as many</b>
```

这不是我们想要的。事实上，这并不奇怪。正如我们所看到的，正则表达式引擎会尽可能早地匹配，即从第一个 `<b>` 开始，并尽可能多地匹配字符直到第二个 `</b>`。

一个可能的解决方案是修改重复元字符的行为，使其变得“懒惰”。它们将随后消耗尽可能少的字符。我们通过在重复元字符后附加一个问号来创建其懒惰变体（表 3.9）。正则表达式：

```
<b>.*?</b>
```

将匹配两个预期的字符串：

```
<b>as early</b> and <b>as many</b>.
```

**表 3.9** 懒惰元字符。

| 元字符 | 描述 |
| :--- | :--- |
| `*?` | 匹配前一个字符的任意次出现——零次或多次 |
| `??` | 匹配前一个字符的至多一次出现——零次或一次 |
| `+?` | 匹配前一个字符的一次或多次出现 |
| `{n}?` | 精确匹配前一个字符的 *n* 次出现 |
| `{n,}?` | 匹配前一个字符的 *n* 次或更多次出现 |
| `{n,m}?` | 匹配前一个字符的 *n* 到 *m* 次出现 |

正则表达式语言使用三种主要运算符。其中两种我们已经熟悉。第一种是克林星号或闭包，用 `*` 表示。第二种是连接运算，通常不显式表示。它隐含在像 `abc` 这样的字符串中，即字符 `a`、`b` 和 `c` 的连接。要连接单词 `computer`、一个空格符号和 `science`，我们只需将它们写成一行：`computer science`。

第三种运算是并集，用 `|` 表示。表达式 `a|b` 表示 `a` 或 `b`。我们看到正则表达式 `[Cc]omputer [Ss]cience` 可以匹配四个字符串。我们可以使用并集运算符重写一个等价的表达式：`Computer Science|Computer science|computer Science|computer science`。并集也称为交替，因为相应的表达式可以匹配其中任何一个选项，这里是四个。

#### 3.3.8 运算符组合与优先级

正则表达式和运算符使用括号进行分组。如果我们省略括号，表达式将遵循优先级和结合性规则。表达式 `a|bc` 匹配字符串 `a` 和 `bc`，因为连接运算符的优先级高于并集。换句话说，连接比并集更紧密地绑定字符。如果我们想要一个匹配字符串 `ac` 和 `bc` 的表达式，我们需要括号 `(a|b)c`。

让我们检查另一个优先级的例子。我们使用四个字符串的并集重写了表达式 `[Cc]omputer [Ss]cience`。由于表达式之间的差异仅在于首字母，我们可以尝试将这个并集修改为更紧凑的形式。字符类 `[Cc]` 等同于交替 `C|c`，匹配 `C` 或 `c`。一个尝试性的表达式可能是 `C|c omputer S|science`。但它不会匹配所需的字符串；由于运算符优先级，它会找到 `C`、`computer S` 或 `science` 的出现。我们需要括号来分组交替 `(C|c)omputer (S|s)ciene`，从而匹配四个预期的字符串。

三种主要运算符并集、连接和闭包的优先级顺序如下：

1. 闭包和其他重复运算符（最高）；
2. 连接、行和词边界；
3. 并集（最低）。

这意味着 `abc*` 描述集合 `ab`、`abc`、`abcc`、`abccc` 等。要重复模式 `abc`，我们需要括号；表达式 `(abc)*` 对应于 `abc`、`abcabc`、`abcabcabc` 等。

### 3.4 使用正则表达式编程

我们看到正则表达式是定义和搜索文本中模式的工具。如果我们想用它们进行更精细的文本处理，如翻译字符、替换单词或计数，我们需要将它们整合到一个成熟的编程语言中。我们现在以及下一章将描述 Python 中的正则表达式实现。

两个主要的正则表达式操作是匹配和替换。它们通常使用 Perl 正则表达式表示法进行简写，其中：

- `m/pattern/` 结构表示使用正则表达式 `pattern` 进行匹配操作。
- `s/pattern/replacement/` 结构是替换操作。此语句匹配 `pattern` 的第一次出现，并将其替换为 `replacement` 字符串。
- 我们可以在 `m//` 和 `s///` 结构的最后一个 `/` 之后添加一系列修饰符。例如，如果我们想替换模式的所有出现，我们使用 `g` 修饰符，其中 `g` 代表全局：`s/pattern/replacement/g`。

Python 有两个由 `re` 和 `regex` 模块提供的正则表达式引擎。第一个是标准引擎，而第二个具有扩展的 Unicode 功能。在 Unicode 之外，它们具有相似的属性，并且大致可以互换。由于 Unicode 在自然语言处理中无处不在，我们将使用 `regex`，语句如下：

```
import regex as re
```

#### 3.4.1 匹配

##### `m/pattern/` 运算符

匹配操作 `m/pattern/` 使用 `re.search()` 函数执行，该函数有两个参数：要搜索的模式 `pattern` 和一个字符串。它返回字符串中第一个匹配的对象，如果没有匹配则返回 `None`。

下一个程序将 `m/ac*e/` 应用于字符串 *The aerial acceleration alerted the ace pilot*，如图 3.10 所示：

```
import regex as re

line = 'The aerial acceleration alerted the ace pilot'
match = re.search('ac*e', line)
match    # <regex.Match object; span=(4, 6), match='ae'>
```

并找到一个从索引 4 到 6 的匹配对象，值为 `ae`。

我们使用 `group()` 方法访问匹配的模式：

`match.group()` # ae

##### `m/pattern/g` 运算符

`re.search()` 函数在第一次匹配后停止。如果我们想实现 `m/pattern/g`，找到所有匹配并将其作为字符串列表返回，我们使用 `findall()` 代替：

`match_list = re.findall('ac*e', line)` # ['ae', 'acce', 'ace']

或者使用 `finditer()` 迭代器返回所有匹配对象：

`match_iter = re.finditer('ac*e', line)`

`list(match_iter)`

# [<regex.Match object; span=(4, 6), match='ae'>,

# <regex.Match object; span=(11, 15), match='acce'>,

# <regex.Match object; span=(36, 39), match='ace'>]

#### 3.4.2 一个简化的 grep 程序

在第 3.3 节中，我们使用 `grep` 命令读取文件、搜索表达式并打印找到它的行。我们现在将编写一个 minigrep 程序，使用作为参数给出的模式（例如 `ac*e`）来复制此功能。从 Unix 终端，我们将使用以下命令运行 Python 程序：

`python 03_minigrep.py 'ac*e' <file_name`

我们使用循环读取行，并使用 `re.search()` 函数实现 `m/pattern/`：

```
import regex as re
import sys

pattern = sys.argv[1]

for line in sys.stdin:
    if re.search(pattern, line): # m/pattern/
        print('-> ' + line, end='')
```

该程序首先从命令行参数 `sys.argv[1]` 中提取要匹配的模式。然后循环从标准输入 `sys.stdin` 读取，并将输入中的当前行分配给 `line` 变量。`for` 语句读取所有行，直到遇到文件结束。`re.search()` 在 `line` 中搜索模式并返回第一个匹配的对象，如果没有匹配则返回 `None`。`if` 语句告诉程序在输入包含模式时打印输入。

#### 3.4.3 匹配修饰符

`re.search()` 函数支持一组标志作为第三个参数，用于修改匹配操作。这些标志等同于 Perl 的 `m/pattern/modifiers`。查找模式所有出现的 `re.findall()` 和 `re.finditer()` 具有与 `re.search()` 相同的标志。我们看到它们等同于 PCRE 框架中的 `m/pattern/g`（全局）修饰符。

有用的修饰符包括：

- 不区分大小写：`i`。指令 `m/pattern/i` 在目标字符串中搜索 `pattern`，无论其大小写。在 Python 中，这对应于标志：`re.I`。
- 多行：`m`（Python 中为 `re.M`）。默认情况下，锚点 `^` 和 `$` 匹配输入字符串的开头和结尾。指令 `m/pattern/m` 将输入字符串视为由换行符分隔的多行，其中锚点 `^` 和 `$` 匹配字符串中任何行的开头和结尾。
- 单行：`s`（Python 中为 `re.S`）。通常，点符号 `.` 不匹配换行符。`s` 修饰符使指令 `m/pattern/s` 中的点匹配任何字符，包括换行符。

修饰符可以按任何顺序分组，例如 `m/pattern/im`，或 `m/pattern/sm`，其中 `pattern` 中的点匹配任何字符，锚点 `^` 和 `$` 仅匹配换行符之后和之前。

在 Python 中，修饰符（称为标志）指定为由竖线 `|` 分隔的序列。

下一个程序将模式 `m/^S/g` 和 `m/^s/g` 应用于文本：如果 `S` 或 `s` 开始一个字符串，则打印它们。

```
iliad_opening = """Sing, O goddess, the anger of Achilles
son of Peleus, that brought countless ills upon the Achaeans.
""".strip()

re.findall('^S', iliad_opening)  # m/^S/g
                          # ['S']
re.findall('^s', iliad_opening)  # m/^s/g
                          # []
```

只有 `S` 开始字符串。第二个 `findall()` 返回一个空列表。我们现在添加不区分大小写的修饰符：

```
re.findall('^s', iliad_opening, re.I)  # m/^s/ig
                          # ['S']
```

我们再次匹配 `S`，但不是 `s`，因为它开始一行，而不是字符串。为了同时匹配两者，我们添加多行修饰符：

```
re.findall('^s', iliad_opening, re.I | re.M)  # m/^s/img
                          # ['S', 's']
```

我们现在匹配 `S` 和 `s`。

我们可以使用 `finditer()` 迭代器来替代 `findall()`：

```
match_list = re.finditer('s', iliad_opening, re.I | re.M)
list(match_list)
# [<regex.Match object; span=(0, 1), match='S'>,
#  <regex.Match object; span=(40, 41), match='s'>]
```

#### 3.4.4 替换

Python 使用 `re.sub()` 函数来替换模式。它有三个参数：`pattern`（模式）、`replacement`（替换内容）和 `string`（要进行替换的字符串）。它返回一个新字符串，默认情况下，它会将 `string` 中所有匹配 `pattern` 的内容替换为 `replacement`。此外，第四个参数 `count` 指定最大替换次数，第五个参数 `flags` 指定匹配修饰符。

我们将编写一个程序，将 `iliad_opening` 中所有出现的 `es+` 替换为 `EZ`。这对应于 `s/es+/EZ/g` 操作：

```
re.sub('es+', 'EZ', iliad_opening)
# Sing, O goddEZ, the anger of AchillEZ
# son of Peleus, that brought countlEZ ills upon ...
```

如果我们只想替换第一次出现的内容，则使用以下语句：

```
# 替换第一次出现的内容
line = re.sub('es+', 'EZ', iliad_opening, 1) # s/es+/EZ/
```

#### 3.4.5 反向引用
