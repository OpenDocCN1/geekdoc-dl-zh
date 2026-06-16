

# 面向Python的Google Gemini

使用Bard进行编程

O. Campesato

MLI 生成式AI系列

# 许可、免责声明和有限保证

购买或使用本书及随附文件（即“作品”），即表示您同意本许可授予使用其中包含内容（包括光盘）的权限，但不赋予您对书籍/光盘中任何文本内容的所有权，或对其中包含的任何信息或产品的所有权。*未经出版商书面同意，本许可不允许将作品上传到互联网或任何类型的网络上。* 对其中包含的任何文本、代码、模拟、图像等的复制或传播，仅限于并受制于相应产品的许可条款，必须从出版商或内容所有者等处获得许可，才能以任何媒体复制或网络传输作品中包含的任何部分文本材料。

MERCURY LEARNING AND INFORMATION（“MLI”或“出版商”）以及参与创作、编写或制作随附光盘、附带算法、代码或计算机程序（即“软件”）以及作品的任何附带网站或软件的任何人，均无法且不保证使用作品内容可能获得的性能或结果。作者、开发者和出版商已尽最大努力确保本包中包含的文本材料和/或程序的准确性和功能性；但是，我们不对这些内容或程序的性能做出任何明示或暗示的保证。作品按“原样”出售，不附带任何保证（制造书籍所用材料缺陷或工艺问题除外）。

作者、开发者、任何附带内容的出版商以及参与本作品的编写、制作和制造的任何人，均不对因使用（或无法使用）本出版物中包含的算法、源代码、计算机程序或文本材料而引起的任何类型的损害负责。这包括但不限于因使用本作品而产生的收入或利润损失，或其他附带的、物理的或后果性的损害。

在发生任何类型索赔的情况下，唯一的补救措施明确限于更换书籍和/或光盘，且仅由出版商自行决定。“暗示保证”和某些“排除条款”因州而异，可能不适用于本产品的购买者。

*本书的随附文件可通过写信至info@merclearning.com向出版商索取。*

# 面向Python的Google Gemini

使用Bard进行编程

Oswald Campesato

MERCURY LEARNING AND INFORMATION

马萨诸塞州波士顿

版权所有 ©2024 MERCURY LEARNING AND INFORMATION。
DeGruyter Inc. 旗下品牌。保留所有权利。

未经出版商事先书面许可，不得以任何方式复制本出版物、其部分内容或任何附带软件，不得将其存储在任何类型的检索系统中，也不得通过任何方式、媒体、电子显示或机械显示进行传输，包括但不限于影印、录音、互联网发布或扫描。

出版商：David Pallai
MERCURY LEARNING AND INFORMATION
121 High Street, 3rd Floor
Boston, MA 02110
info@merclearning.com
www.merclearning.com
800-232-0223

O. Campesato. *Google® Gemini for Python: Coding with Bard.*
ISBN: 978-1-50152-274-1

出版商承认并尊重公司、制造商和开发者使用的所有标识，作为区分其产品的手段。本书中提及的所有品牌名称和产品名称均为其各自公司的商标或服务标志。任何遗漏或误用（任何形式的）服务标志或商标等，均非意图侵犯他人财产。

美国国会图书馆控制号：2024930869
242526321 本书在美国印刷于无酸纸上。

我们的书名可供机构、公司等采用、许可或批量购买。如需更多信息，请联系客户服务部，电话：800-232-0223（免费）。

我们所有的书名均可在academiccourseware.com和其他数字供应商处以数字格式获取。*本书的随附文件（图表和代码清单）可通过联系info@merclearning.com获取。* MERCURY LEARNING AND INFORMATION对购买者的唯一义务是更换文件，基于材料缺陷或工艺问题，而非基于产品的操作或功能。

> 我谨将此书献给我的父母
> – 愿此书为他们的生活带来欢乐与幸福。

# 目录

前言

xiii

## 第1章：Python 3简介

1

- Python工具
    - easy_install 和 pip
    - virtualenv
    - IPython
- Python安装
- 设置PATH环境变量（仅限Windows）
- 在您的机器上启动Python
    - Python交互式解释器
- Python标识符
- 行、缩进和多行
- Python中的引号和注释
- 将代码保存在模块中
- Python中的一些标准模块
- help() 和 dir() 函数
- 编译时和运行时代码检查
- Python中的简单数据类型
- 处理数字
    - 处理其他进制
    - chr() 函数
    - Python中的 round() 函数
    - Python中的数字格式化
- 处理分数
- Unicode 和 UTF-8
- 处理Unicode
- 处理字符串
    - 比较字符串
    - Python中的字符串格式化
    - 字符串切片和拼接 18
    - 测试数字和字母字符 18
    - 在其他字符串中搜索和替换字符串 19
    - 移除前导和尾随字符 20
    - 不打印换行符的文本打印 21
    - 文本对齐 22
- 处理日期 23
    - 将字符串转换为日期 24
- Python中的异常处理 24
- 处理用户输入 26
- 命令行参数 27
- 总结 29

## 第2章：条件逻辑、循环和函数 31

- Python中的运算符优先级 31
- Python保留字 32
- 在Python中使用循环 32
    - Python for循环 32
    - Python中带有try/except的for循环 33
    - Python中的数字指数 34
    - 嵌套循环 35
    - 与for循环一起使用的split()函数 35
    - 使用split()函数比较单词 36
    - 使用split()函数打印对齐文本 36
    - 使用split()函数打印固定宽度文本 37
    - 使用split()函数比较文本字符串 38
    - 使用split()函数显示字符串中的字符 39
    - join()函数 40
    - Python while循环 40
- Python中的条件逻辑 41
    - break/continue/pass语句 42
    - 比较和布尔运算符 42
    - in/not in/is/is not 比较运算符 42
    - and、or 和 not 布尔运算符 43
- 局部变量和全局变量 43
    - 未初始化变量和值None 44
    - 变量作用域 44
    - 按引用传递与按值传递 46
    - 参数和形参 46
    - 使用while循环查找数字的除数 47
    - 使用while循环查找质数 48
- Python中的用户定义函数 49
    - 在函数中指定默认值 49
    - 从函数返回多个值 50
    - 具有可变数量参数的函数 50
    - Lambda表达式 51
    - 递归 52
    - 计算阶乘值 52
    - 计算斐波那契数 53
    - 计算两个数的最大公约数 54
    - 计算两个数的最小公倍数 54
- 总结 55

## 第3章：Python数据结构 57

- 使用列表 57
    - 列表和基本操作 57
    - 反转和排序列表 59
    - 列表和算术运算 60
    - 列表和过滤相关操作 60
    - 对数字和字符串列表进行排序 61
    - 列表中的表达式 62
    - 连接单词列表 62
    - Python中的冒泡排序 63
    - Python range()函数 63
    - 计算数字、大写字母和小写字母 64
    - 数组和append()函数 65
    - 使用列表和split()函数 66
    - 计算列表中的单词数 66
    - 遍历列表对 67
    - 其他列表相关函数 68
    - 将列表用作栈和队列 69
- 使用向量 70
- 使用矩阵 71
    - 用于矩阵的NumPy库 72
- 队列 73
- 元组（不可变列表） 73
- 集合 74
- 字典 76
    - 创建字典 76
    - 显示字典内容 76
    - 检查字典中的键 77
    - 从字典中删除键 77
    - 遍历字典 77
    - 从字典中插值数据 78
    - 字典函数和方法 78
    - 字典格式化 78
    - 有序字典 79
    - 对字典进行排序 79
    - Python多字典 79
- Python中的其他序列类型 80

# 目录

- Python中的可变与不可变类型 81
- type()函数 82
- 使用Bard 82
    - 统计数字及大小写字母数量 82
    - 用Bard生成队列的Python代码 85
    - 用Bard生成栈的Python代码 87
- 总结 89

## 第四章：NumPy与Pandas入门 91

- 什么是NumPy？ 92
    - NumPy的实用特性 92
- 什么是NumPy数组？ 92
- 循环操作 93
- 向数组追加元素（1） 94
- 向数组追加元素（2） 95
- 列表与数组的乘法 95
- 列表元素的倍增 96
- 列表与指数运算 96
- 数组与指数运算 97
- 数学运算与数组 98
- 使用向量处理“–1”子范围 98
- 使用数组处理“–1”子范围 99
- 其他实用的NumPy方法 99
- 数组与向量运算 100
- NumPy与点积（1） 101
- NumPy与点积（2） 101
- NumPy与向量的“范数” 102
- NumPy与其他运算 103
- NumPy与reshape()方法 104
- 计算均值与标准差 105
- 使用NumPy计算四分位数 105
- 什么是Pandas？ 107
    - Pandas数据框 107
    - 数据框与数据清洗任务 107
- 带标签的Pandas数据框 108
- Pandas数值型数据框 109
- Pandas布尔型数据框 110
    - 转置Pandas数据框 111
- Pandas数据框与随机数 111
- 合并Pandas数据框（1） 112
- 合并Pandas数据框（2） 113
- 使用Pandas数据框进行数据操作（1） 114
- 使用Pandas数据框进行数据操作（2） 115
- 使用Pandas数据框进行数据操作（3） 116
- Pandas数据框与CSV文件 117
- Pandas数据框与Excel电子表格 119
- 在数据框中选择、添加和删除列 119
- Pandas数据框与散点图 121
- Pandas数据框与简单统计 122
- Pandas中的实用单行命令 123
- 使用Bard 124
    - 包含随机值的Pandas数据框 124
    - Pandas数据框与柱状图 126
    - Pandas数据框与统计 128
- 总结 131

## 第五章：生成式AI、Bard与Gemini 133

- 什么是生成式AI？ 133
    - 生成式AI的关键特性 133
    - 生成式AI中的流行技术 134
    - 生成式AI的独特之处 134
- 对话式AI与生成式AI 135
    - 主要目标 135
    - 应用场景 135
    - 使用的技术 136
    - 训练与交互 136
    - 评估 136
    - 数据需求 136
- Gemini是生成式AI的一部分吗？ 136
- DeepMind 137
    - DeepMind与游戏 137
    - 游戏玩家（PoG） 138
- OpenAI 138
- Cohere 139
- Hugging Face 139
    - Hugging Face库 139
    - Hugging Face模型中心 140
- AI21 140
- InflectionAI 140
- Anthropic 140
- 什么是提示工程？ 141
    - 提示与补全 142
    - 提示的类型 142
    - 指令提示 142
    - 反向提示 143
    - 系统提示与代理提示 143
    - 提示模板 144
    - 表述不当的提示 144
- 什么是Gemini？ 146
    - Gemini Ultra与GPT-4对比 146
    - Gemini的优势 146
- Gemini的弱点 147
- 移动设备上的Gemini Nano 147
- 什么是Bard？ 147
- Bard的查询与响应示例 148
- Bard的替代方案 154
    - YouChat 154
    - Inflection的Pi 154
    - CoPilot（OpenAI/Microsoft） 155
    - Codex（OpenAI） 156
    - Apple GPT 156
    - Claude 2 156
- 总结 156

## 第六章：Bard与Python代码 157

- 用于Bard的CSV文件 158
- 简单的网页抓取 159
- 基础聊天机器人 160
- 基础数据可视化 161
- 基础Pandas操作 163
- 生成随机数据 164
- 递归：斐波那契数列 166
- 生成Python类 168
- 异步编程 169
- 在Python中使用Requests库 171
- 使用PIL进行图像处理 172
- 异常处理 174
- Python中的生成器 175
- 用两个骰子掷出7或11 176
- 用三个骰子掷出7或11 177
- 用四个骰子掷出7或11 179
- 均值与标准差 182
- 总结 184

索引 185

## 前言

本书首先介绍了Python编程的基础知识，涵盖各种数据类型、数字格式化、Unicode和UTF-8处理以及文本操作技术。此外，你将学习Python中的循环、条件逻辑和保留字。你还将了解如何处理用户输入、管理异常以及使用命令行参数。

接下来，文本过渡到生成式AI领域，讨论其与对话式AI的区别。书中介绍了包括Bard及其竞争对手在内的流行平台和模型，让读者了解当前的AI格局。本书还阐明了Bard的能力、优势、劣势和潜在应用。此外，你将学习如何通过Bard生成各种Python 3代码示例。

本质上，本书在Python编程和AI世界之间架起了一座适度的桥梁，旨在让读者掌握自信地驾驭这两个领域的知识和技能。

### 目标读者

本书主要面向希望同时学习Python以及如何将Bard与Python结合使用的人群。本书也旨在吸引具有不同年龄和多样化背景的国际读者群体。此外，本书使用标准英语，而非可能让这些读者感到困惑的口语化表达。本书为预期读者提供了舒适且有意义的学习体验。

### 我需要学习本书的理论部分吗？

答案取决于你计划在多大程度上深入使用Bard和Python，可能涉及大语言模型和生成式AI。一般来说，学习本书中讨论的关于大语言模型的更理论化的方面可能是值得的。

### 学习本书需要知道什么？

虽然本书本质上是入门性质的，但具备一些Python 3.x知识无疑会对理解代码示例有所帮助。了解其他编程语言（如Java）也可能有帮助，因为可以接触到编程概念和结构。

### 本书包含生产级代码示例吗？

本书包含用Python编写的代码示例，其主要目的是让你熟悉基础Python，以帮助你理解通过Bard生成的Python代码。此外，清晰度优先于编写更紧凑但更难理解（且可能更容易出错）的代码。如果你决定使用本书中的任何代码，你应该像对待代码库的其他部分一样，对其进行严格的分析。

### 配套文件

本书中的所有代码示例和图表均可通过向出版商发送邮件至 info@merclearning.com 获取。

如果你主要对机器学习感兴趣，机器学习的一些子领域，如深度学习和强化学习（以及深度强化学习），可能会吸引你。幸运的是，有许多可用的资源，你可以通过互联网搜索这些资源。另一点：你需要学习的机器学习方面将取决于你的职业：机器学习工程师、数据科学家、经理、学生或软件开发人员的需求各不相同。

Oswald Campesato
2024年1月

## 第一章：Python 3入门

本章包含Python的简介，提供有关安装Python模块的实用工具、基本Python结构以及如何在Python中处理一些数据类型的信息。

本章第一部分介绍如何安装Python、一些Python环境变量以及如何使用Python解释器。你将看到Python代码示例，以及如何将Python代码保存在文本文件中，以便从命令行启动。本章第二部分向你展示如何处理简单数据类型，如数字、分数和字符串。本章最后一部分讨论异常以及如何在Python脚本中使用它们。

> 注意：本书中的Python文件适用于Python 3.x。

### Python工具

Anaconda Python发行版适用于Windows、Linux和Mac，可在此处下载：http://continuum.io/downloads

Anaconda非常适合numpy和scipy等模块，如果你是Windows用户，Anaconda似乎比从命令行工作更好的选择。

#### easy_install和pip

当你需要安装Python模块时，easy_install和pip都非常易于使用。每当你需要安装Python模块（本书中有许多）时，使用easy_install或pip，语法如下：

```
easy_install <module-name>
pip install <module-name>
```

#### 面向Python的Google Gemini：使用BARD进行编码

> 注意：基于Python的模块比用C语言编写的模块更容易安装，因为它们通常更快。然而，在安装方面它们更困难。

#### virtualenv

virtualenv工具使您能够创建隔离的Python环境，其主页在这里：http://www.virtualenv.org/en/latest/virtualenv.html

virtualenv解决了为不同应用程序保留正确的依赖项和版本（以及间接的权限）的问题。如果您是Python新手，您可能现在不需要virtualenv，但请记住这个工具。

#### IPython

另一个非常好的工具是IPython（它获得了Jolt奖），其主页在这里：

http://ipython.org/install.html

IPython的两个非常好的特性是制表符扩展和“?”，制表符扩展的示例如下所示：

```
$ ipython3
Python 3.9.13 (main, May 24 2022, 21:28:12)
Type 'copyright', 'credits' or 'license' for more information
IPython 8.14.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: di
%dirs   dict    dir     divmod
```

在前面的会话中，如果您输入字符di，IPython会响应以下行，其中包含所有以字母di开头的函数：

```
%dirs   dict    dir     divmod
```

如果您输入问号（“?”），ipython会提供文本帮助，其第一部分如下：

```
IPython -- An enhanced Interactive Python
=========================================

IPython offers a combination of convenient shell
features, special commands and a history mechanism
for both input (command history) and output (results
caching, similar to Mathematica). It is intended to be
a fully compatible replacement for the standard Python
interpreter, while offering vastly improved functionality
and flexibility.
```

下一节将向您展示如何检查您的机器上是否安装了Python，以及您可以从哪里下载Python。

### PYTHON安装

在下载任何内容之前，请通过在命令shell中键入以下命令来检查您的机器上是否已安装Python（如果您使用的是Macbook或Linux机器，这很可能是）：

```
python -V
```

本书中使用的Macbook的输出如下：

```
Python 3.9.1
```

> 注意：在您的机器上安装Python 3.9（或尽可能接近此版本），以便您将拥有与本书中用于测试Python文件的相同版本的Python。

如果您需要在机器上安装Python，请导航到Python主页并选择下载链接，或直接导航到此网站：

http://www.python.org/download/

此外，PythonWin可用于Windows，其主页在这里：

http://www.cgl.ucsf.edu/Outreach/pc204/pythonwin.html

使用任何可以创建、编辑和保存Python脚本的文本编辑器，并将它们保存为纯文本文件（不要使用Microsoft Word）。

在您的机器上安装并配置Python后，您就可以开始使用本书中的Python脚本了。

#### 设置PATH环境变量（仅限Windows）

PATH环境变量指定一个目录列表，每当您从命令行指定可执行程序时，都会搜索这些目录。设置环境以便Python可执行文件在每个命令shell中始终可用的一个非常好的指南是遵循此处的说明：

http://www.blog.pythonlibrary.org/2011/11/24/python-101-setting-up-python-on-windows/

#### 在您的机器上启动Python

有三种不同的方式启动Python：

- 使用Python交互式解释器。
- 从命令行启动Python脚本。
- 使用IDE。

下一节将向您展示如何从命令行启动Python解释器，本章后面您将学习如何从命令行启动Python脚本以及关于Python IDE的知识。

> 注意：本书的重点是从命令行启动Python文件或在Python解释器中输入代码。

#### Python交互式解释器

通过打开命令shell并键入以下命令，从命令行启动Python交互式解释器：

```
python
```

您将看到以下提示（或类似的内容）：

```
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec 7 2020, 12:44:01)
[Clang 12.0.0 (clang-1200.0.32.27)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

现在在提示符处键入表达式2 + 7：

```
>>> 2 + 7
9
>>>
```

按ctrl-d退出Python shell。

您可以通过在前面加上单词“python”从命令行启动任何Python脚本。例如，如果您有一个包含Python命令的Python脚本myscript.py，请按如下方式启动该脚本：

```
python myscript.py
```

作为一个简单的示例，假设Python脚本myscript.py包含以下Python代码：

```
print('Hello World from Python')
print('2 + 7 = ', 2+7)
```

当您启动前面的Python脚本时，您将看到以下输出：

```
Hello World from Python
2 + 7 = 9
```

### PYTHON标识符

Python标识符是变量、函数、类、模块或其他Python对象的名称，有效的标识符符合以下规则：

- 它以字母A到Z或a到z或下划线（_）开头。
- 它包含零个或多个字母、下划线和数字（0到9）。

> 注意：Python标识符不能包含诸如@、$和%之类的字符。

Python是一种区分大小写的语言，因此Abc和abc在Python中是不同的标识符。

此外，Python具有以下命名约定：

- 类名以大写字母开头，所有其他标识符以小写字母开头。
- 初始下划线用于私有标识符。
- 两个初始下划线用于强私有标识符。

具有两个初始下划线和两个尾随下划线字符的Python标识符表示语言定义的特殊名称。

### 行、缩进和多行

与其他编程语言（如Java或Objective-C）不同，Python使用缩进而不是花括号来表示代码块。缩进在代码块中必须一致，如下所示：

```
if True:
    print("ABC")
    print("DEF")
else:
    print("ABC")
    print("DEF")
```

Python中的多行语句可以以新行或反斜杠（“\”）字符结束，如下所示：

```
total = x1 + \
        x2 + \
        x3
```

显然，您可以将x1、x2和x3放在同一行，因此没有理由使用三行；但是，此功能在您需要添加一组不适合单行的变量时可用。

您可以通过使用分号（“;”）分隔每个语句来在一行中指定多个语句，如下所示：

```
a=10; b=5; print(a); print(a+b)
```

前面代码片段的输出如下：

```
10
15
```

> 注意：在Python中不鼓励使用分号和续行符。

### PYTHON中的引号和注释

Python允许单引号（'）、双引号（"）和三引号（'''或"""）用于字符串字面量，前提是它们在字符串的开头和结尾匹配。您可以使用三引号表示跨多行的字符串。以下示例是合法的Python字符串：

```
word = 'word'
line = "This is a sentence."
para = """This is a paragraph. This paragraph contains
more than one sentence."""
```

以字母“r”（表示“原始”）开头的字符串字面量将所有内容视为字面字符，并“转义”元字符的含义，如下所示：

```
a1 = r'\n'
a2 = r'\r'
a3 = r'\t'
print('a1:',a1,'a2:',a2,'a3:',a3)
```

前面代码块的输出如下：

```
a1: \n a2: \r a3: \t
```

您可以在一对双引号中嵌入单引号（反之亦然），以显示单引号或双引号。实现相同结果的另一种方法是在单引号或双引号前加上反斜杠（“\”）字符。以下代码块说明了这些技术：

```
b1 = '"'
b2 = "'"
b3 = '\''
b4 = '"'
print('b1:',b1,'b2:',b2)
print('b3:',b3,'b4:',b4)
```

### 将代码保存在模块中

之前你已经了解了如何从命令行启动 Python 解释器，然后输入 Python 命令。然而，在 Python 解释器中输入的所有内容仅在当前会话中有效：如果你退出解释器并再次启动，之前的定义将不再有效。幸运的是，Python 允许你将代码存储在文本文件中，这将在下一节中讨论。

Python 中的模块是一个包含 Python 语句的文本文件。在上一节中，你了解了 Python 解释器如何让你测试仅在当前会话中有效的代码片段。如果你想保留这些代码片段和其他定义，请将它们放入文本文件中，以便你可以在 Python 解释器之外执行这些代码。

当模块首次被导入时，Python 模块中最外层的语句会从上到下执行，这将设置其变量和函数。

Python 模块可以直接从命令行运行，如下所示：

```
python first.py
```

作为示例，将以下两条语句放入名为 `first.py` 的文本文件中：

```
x = 3
print(x)
```

现在输入以下命令：

```
python first.py
```

上述命令的输出是 3，这与从 Python 解释器执行上述代码的结果相同。

当 Python 模块直接运行时，特殊变量 `__name__` 会被设置为 `__main__`。你经常会看到 Python 模块中出现以下类型的代码：

```
if __name__ == '__main__':
    # 在这里做一些事情
    print('Running directly')
```

上述代码片段使 Python 能够判断一个 Python 模块是从命令行启动的，还是被导入到另一个 Python 模块中。

### Python 中的一些标准模块

Python 标准库提供了许多可以简化你自己的 Python 脚本的模块。标准库模块列表在这里：

http://www.python.org/doc/

一些最重要的 Python 模块包括 `cgi`、`math`、`os`、`pickle`、`random`、`re`、`socket`、`sys`、`time` 和 `urllib`。

本书中的代码示例使用了 `math`、`os`、`random`、`re`、`socket`、`sys`、`time` 和 `urllib` 模块。你需要导入这些模块才能在代码中使用它们。例如，以下代码块展示了如何导入四个标准 Python 模块：

```
import datetime
import re
import sys
import time
```

本书中的代码示例会导入上述一个或多个模块，以及其他 Python 模块。

### help() 和 dir() 函数

在互联网上搜索与 Python 相关的主题通常会返回许多包含有用信息的链接。或者，你可以查看官方 Python 文档网站：docs.python.org

此外，Python 提供了 `help()` 和 `dir()` 函数，可以从 Python 解释器中访问。`help()` 函数显示文档字符串，而 `dir()` 函数显示已定义的符号。

例如，如果你输入 `help(sys)`，你将看到 `sys` 模块的文档，而 `dir(sys)` 则显示已定义符号的列表。

在 Python 解释器中输入以下命令以显示 Python 中与字符串相关的方法：

```
>>> dir(str)
```

上述命令生成以下输出：

```
['__add__', '__class__', '__contains__', '__delattr__',
'__doc__', '__eq__', '__format__', '__ge__',
'__getattribute__', '__getitem__', '__getnewargs__',
'__getslice__', '__gt__', '__hash__', '__init__', '__le__',
'__len__', '__lt__', '__mod__', '__mul__', '__ne__',
'__new__', '__reduce__', '__reduce_ex__', '__repr__',
'__rmod__', '__rmul__', '__setattr__', '__sizeof__',
'__str__', '__subclasshook__', '_formatter_field_name_split', '_formatter_parser', 'capitalize', 'center',
'count', 'decode', 'encode', 'endswith', 'expandtabs',
'find', 'format', 'index', 'isalnum', 'isalpha', 'isdigit',
'islower', 'isspace', 'istitle', 'isupper', 'join',
'ljust', 'lower', 'lstrip', 'partition', 'replace',
'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit',
'rstrip', 'split', 'splitlines', 'startswith', 'strip',
'swapcase', 'title', 'translate', 'upper', 'zfill']
```

上述列表为你提供了一个内置函数的汇总“转储”（包括本章后面讨论的一些函数）。虽然 `max()` 函数显然返回其参数的最大值，但其他函数（如 `filter()` 或 `map()`）的目的并不立即明显（除非你在其他编程语言中使用过它们）。无论如何，上述列表为你提供了一个起点，可以进一步了解本章未讨论的各种 Python 内置函数。

请注意，虽然 `dir()` 不列出内置函数和变量的名称，但你可以从标准模块 `__builtin__` 中获取此信息，该模块会自动以 `__builtins__` 的名称导入：

```
>>> dir(__builtins__)
```

以下命令展示了如何获取有关某个函数的更多信息：

```
help(str.lower)
```

上述命令的输出如下：

```
Help on method_descriptor:

lower(...)
    S.lower() -> string

    Return a copy of the string S converted to lowercase.
(END)
```

当你需要有关特定函数或模块的更多信息时，请查阅在线文档，并尝试使用 `help()` 和 `dir()`。

### 编译时和运行时代码检查

Python 执行一些编译时检查，但大多数检查（包括类型、名称等）是*延迟*到代码执行时进行的。因此，如果你的 Python 代码引用了一个不存在的用户定义函数，代码将成功编译。事实上，*只有*当代码执行路径引用了不存在的函数时，代码才会因异常而失败。

作为一个简单的例子，考虑以下 Python 函数 `myFunc`，它引用了一个名为 `DoesNotExist` 的不存在的函数：

```
def myFunc(x):
    if x == 3:
        print(DoesNotExist(x))
    else:
        print('x: ',x)
```

上述代码只有在 `myFunc` 函数被传递值 3 时才会失败：当执行第一个 `print()` 语句时，Python 会引发错误。

在第 2 章中，你将学习如何定义和调用用户定义的函数，以及 Python 中局部变量与全局变量之间区别的解释。

既然你已经理解了一些基本概念（例如如何使用 Python 解释器）以及如何启动你的自定义 Python 模块，下一节将讨论 Python 中的原始数据类型。

### Python 中的简单数据类型

Python 支持原始数据类型，例如数字（整数、浮点数和指数）、字符串和日期。Python 还支持更复杂的数据类型，例如列表（或数组）、元组和字典，所有这些都将在第 3 章中讨论。接下来的几节将讨论一些 Python 原始数据类型，以及展示如何对这些数据类型执行各种操作的代码片段。

#### 处理数字

Python 提供了以类似于其他编程语言的直接方式操作数字的算术运算。以下示例涉及整数的算术运算：

```
>>> 2+2
4
>>> 4/3
1
>>> 3*8
24
```

以下示例将数字赋给两个变量并计算它们的乘积：

```
>>> x = 4
>>> y = 7
>>> x * y
28
```

以下示例演示了涉及整数的算术运算：

```
>>> 2+2
4
>>> 4/3
1
>>> 3*8
24
```

请注意，两个整数的除法（"/"）实际上是截断，只保留整数结果。以下示例将浮点数转换为指数形式：

```
>>> fnum = 0.00012345689000007
>>> "%.14e"%fnum
'1.23456890000070e-04'
```

你可以使用 `int()` 函数和 `float()` 函数将字符串转换为数字：

```
word1 = "123"
word2 = "456.78"
var1 = int(word1)
var2 = float(word2)
print("var1: ",var1," var2: ",var2)
```

#### 处理其他进制

Python 中的数字默认是十进制（base 10），但你可以轻松地将数字转换为其他进制。例如，以下代码块将变量 `x` 初始化为值 1234，然后分别以二进制、八进制和十六进制显示该数字：

```
>>> x = 1234
>>> bin(x) '0b10011010010'
>>> oct(x) '0o2322'
>>> hex(x) '0x4d2' >>>
```

如果你想省略 `0b`、`0o` 或 `0x` 前缀，可以使用 `format()` 函数，如下所示：

```
>>> format(x, 'b') '10011010010'
>>> format(x, 'o') '2322'
>>> format(x, 'x') '4d2'
```

负整数会显示负号：

```
>>> x = -1234
>>> format(x, 'b') '-10011010010'
>>> format(x, 'x') '-4d2'
```

#### chr() 函数

Python 的 `chr()` 函数接受一个正整数作为参数，并将其转换为对应的字母值（如果存在）。字母 A 到 Z 的十进制表示是 65 到 91（对应十六进制 41 到 5b），小写字母 a 到 z 的十进制表示是 97 到 122（十六进制 61 到 7a）。

以下是使用 `chr()` 函数打印大写字母 A 的示例：

```
>>> x=chr(65)
>>> x
'A'
```

以下代码块打印一系列整数的 ASCII 值：

```
result = ""
for x in range(65,91):
    print(x, chr(x))
    result = result+chr(x)+' '
print("result: ",result)
```

> 注意 Python 2 使用 ASCII 字符串，而 Python 3 使用 UTF-8。

你可以用以下代码行表示一个字符范围：

```
for x in range(65,91):
```

然而，以下等效的代码片段更直观：

```
for x in range(ord('A'), ord('Z')):
```

如果你想显示小写字母的结果，请将前面的范围从 (65,91) 改为以下任一语句：

```
for x in range(65,91):
for x in range(ord('a'), ord('z')):
```

#### Python 中的 round() 函数

Python 的 `round()` 函数可以将小数值四舍五入到指定的精度：

```
>>> round(1.23, 1)
1.2
>>> round(-3.42,1)
-3.4
```

#### Python 中的数字格式化

Python 允许你在打印小数时指定要使用的小数位数精度，如下所示：

```
>>> x = 1.23456
>>> format(x, '0.2f')
'1.23'
>>> format(x, '0.3f')
'1.235'
>>> 'value is {:0.3f}'.format(x) 'value is 1.235'
>>> from decimal import Decimal
>>> a = Decimal('4.2')
>>> b = Decimal('2.1')
>>> a + b
Decimal('6.3')
>>> print(a + b)
6.3
>>> (a + b) == Decimal('6.3')
True
```

```
>>> x = 1234.56789
>>> # 两位小数精度
>>> format(x, '0.2f')
'1234.57'
>>> # 右对齐，宽度10，一位小数精度
>>> format(x, '>10.1f')
'    1234.6'
>>> # 左对齐
>>> format(x, '<10.1f') '1234.6     '
>>> # 居中对齐
>>> format(x, '^10.1f') '  1234.6   '
>>> # 包含千位分隔符
>>> format(x, ',')
'1,234.56789'
>>> format(x, '0,.1f')
'1,234.6'
```

#### 处理分数

Python 支持 `Fraction()` 函数（定义在 `fractions` 模块中），它接受两个整数作为参数，分别表示分数的分子和分母（分母必须非零）。以下是在 Python 中定义和操作分数的一些示例：

```
>>> from fractions import Fraction
>>> a = Fraction(5, 4)
>>> b = Fraction(7, 16)
>>> print(a + b)
27/16
>>> print(a * b) 35/64
>>> # 获取分子/分母
>>> c = a * b
>>> c.numerator
35
>>> c.denominator 64
>>> # 转换为浮点数 >>> float(c)
0.546875
>>> # 限制值的分母
>>> print(c.limit_denominator(8))
4
>>> # 将浮点数转换为分数 >>> x = 3.75
>>> y = Fraction(*x.as_integer_ratio())
>>> y
Fraction(15, 4)
```

在深入探讨处理字符串的 Python 代码示例之前，下一节将简要讨论 Unicode 和 UTF-8，它们都是字符编码。

#### UNICODE 和 UTF-8

Unicode 字符串由一系列介于 0 到 0x10ffff 之间的数字组成，每个数字代表一组字节。编码是将 Unicode 字符串转换为字节序列的方式。

在各种编码中，UTF-8（“Unicode 转换格式”）可能是最常见的，它也是许多系统的默认编码。UTF-8 中的数字 8 表示编码使用 8 位数字，而 UTF-16 使用 16 位数字（但这种编码不太常见）。
ASCII 字符集是 UTF-8 的子集，因此有效的 ASCII 字符串可以作为 UTF-8 字符串读取，无需任何重新编码。此外，Unicode 字符串可以转换为 UTF-8 字符串。

#### 处理 Unicode

Python 支持 Unicode，这意味着你可以渲染不同语言的字符。Unicode 数据可以像字符串一样存储和操作。通过在字符串前加上字母 'u' 来创建 Unicode 字符串，如下所示：

```
>>> u'Hello from Python!'
u'Hello from Python!'
```

可以通过指定 Unicode 值将特殊字符包含在字符串中。例如，以下 Unicode 字符串在字符串中嵌入了一个空格（其 Unicode 值为 0x0020）：

```
>>> u'Hello\u0020from Python!'
u'Hello from Python!'
```

##### 清单 1.1: unicode1.py

```
chinese1 = u'\u5c07\u63a2\u8a0e HTML5 \u53ca\u5176\u4ed6'
hiragana = u'D3 \u306F \u304B\u3063\u3053\u3043 \u3067\u3059!'

print('Chinese:',chinese1)
print('Hiragana:',hiragana)
```

清单 1.1 的输出如下：

```
Chinese: 将探讨 HTML5 及其他
Hiragana: D3 は かっこいい です!
```

本章的下一部分将向你展示如何使用 Python 内置函数“切分”文本字符串。

#### 处理字符串

你可以使用 '+' 运算符连接两个字符串。以下示例打印一个字符串，然后连接两个单字母字符串：

```
>>> 'abc'
'abc'
>>> 'a' + 'b'
'ab'
```

你可以使用“+”或“*”来连接相同的字符串，如下所示：

```
>>> 'a' + 'a' + 'a'
'aaa'
>>> 'a' * 3
'aaa'
```

你可以将字符串赋值给变量，并使用 `print()` 命令打印它们：

```
>>> print('abc')
abc
>>> x = 'abc'
>>> print(x)
abc
>>> y = 'def'
>>> print(x + y)
abcdef
```

你可以“解包”字符串的字母并将它们赋值给变量，如下所示：

```
>>> str = "World"
>>> x1,x2,x3,x4,x5 = str
>>> x1
'W'
>>> x2
'o'
>>> x3
'r'
>>> x4
'l'
>>> x5
'd'
```

前面的代码片段向你展示了提取文本字符串中的字母是多么容易，在第 3 章中，你将学习如何“解包”其他 Python 数据结构。

你可以提取字符串的子字符串，如以下示例所示：

```
>>> x = "abcdef"
>>> x[0]
'a'
>>> x[-1]
'f'
>>> x[1:3]
'bc'
>>> x[0:2] + x[5:]
'abf'
```

然而，如果你尝试“减去”两个字符串，正如你可能预期的那样，会导致错误：

```
>>> 'a' - 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for -: 'str' and 'str'
```

Python 中的 `try/except` 结构（本章稍后讨论）使你能够更优雅地处理上述类型的异常。

#### 比较字符串

你可以使用 `lower()` 和 `upper()` 方法分别将字符串转换为小写和大写，如下所示：

```
>>> 'Python'.lower()
'python'
>>> 'Python'.upper()
'PYTHON'
>>>
```

`lower()` 和 `upper()` 方法对于执行两个 ASCII 字符串的不区分大小写的比较很有用。清单 1.2 显示了 `compare.py` 的内容，该文件使用 `lower()` 函数来比较两个 ASCII 字符串。

##### 清单 1.2: compare.py

```
x = 'Abc'
y = 'abc'

if(x == y):
    print('x and y: identical')
elif (x.lower() == y.lower()):
    print('x and y: case insensitive match')
else:
    print('x and y: different')
```

由于 `x` 包含混合大小写字母，而 `y` 包含小写字母，清单 1.2 显示以下输出：

```
x and y: different
```

#### Python 中的字符串格式化

Python 提供了 `string.lstring()`、`string.rstring()` 和 `string.center()` 函数，分别用于将文本字符串定位为左对齐、右对齐和居中对齐。正如你在前面的部分所看到的，Python 还提供了 `format()` 方法，用于高级插值功能。

现在请在Python解释器中输入以下命令：

```python
import string

str1 = 'this is a string'
print(string.ljust(str1, 10))
print(string.rjust(str1, 40))
print(string.center(str1, 40))
```

输出结果如下：

```
this is a string
                  this is a string
            this is a string
```

本章的下一部分将向你展示如何使用Python内置函数来“切片和拼接”文本字符串。

#### 切片和拼接字符串

Python允许你使用数组表示法来提取字符串的子串（称为“切片”）。切片表示法为 `start:stop:step`，其中start、stop和step值是整数，分别指定起始值、结束值和增量值。Python切片的有趣之处在于，你可以使用值-1，它从字符串的右侧而不是左侧开始操作。

以下是一些字符串切片的示例：

```python
text1 = "this is a string"
print('First 7 characters:', text1[0:7])
print('Characters 2-4:', text1[2:4])
print('Right-most character:', text1[-1])
print('Right-most 2 characters:', text1[-3:-1])
```

上述代码块的输出如下：

```
First 7 characters: this is
Characters 2-4: is
Right-most character: g
Right-most 2 characters: in
```

在本章的后面，你将看到如何将一个字符串插入到另一个字符串的中间。

#### 测试数字和字母字符

Python允许你检查字符串中的每个字符，然后测试该字符是真正的数字还是字母字符。本节提供了正则表达式的简单示例。

清单1.3展示了 `char_types.py` 的内容，说明了如何确定字符串是否包含数字或字符。如果你不熟悉清单1.3中的条件“if”语句，可以在第2章中找到更详细的信息。

##### 清单1.3：char_types.py

```python
str1 = "4"
str2 = "4234"
str3 = "b"
str4 = "abc"
str5 = "a1b2c3"

if(str1.isdigit()):
    print("this is a digit:", str1)

if(str2.isdigit()):
    print("this is a digit:", str2)

if(str3.isalpha()):
    print("this is alphabetic:", str3)

if(str4.isalpha()):
    print("this is alphabetic:", str4)

if(not str5.isalpha()):
    print("this is not pure alphabetic:", str5)

print("capitalized first letter:", str5.title())
```

清单1.3初始化了一些变量，接着是2个条件测试，使用 `isdigit()` 函数检查 `str1` 和 `str2` 是否为数字。清单1.3的下一部分使用 `isalpha()` 函数检查 `str3`、`str4` 和 `str5` 是否为字母字符串。清单1.3的输出如下：

```
this is a digit: 4
this is a digit: 4234
this is alphabetic: b
this is alphabetic: abc
this is not pure alphabetic: a1b2c3
capitalized first letter: A1B2C3
```

#### 在其他字符串中搜索和替换字符串

Python提供了在第二个文本字符串中搜索和替换字符串的方法。清单1.4展示了 `find_pos1.py` 的内容，向你展示如何使用find函数在一个字符串中搜索另一个字符串的出现。

##### 清单1.4：find_pos1.py

```python
item1 = 'abc'
item2 = 'Abc'
text = 'This is a text string with abc'
pos1 = text.find(item1)
pos2 = text.find(item2)

print('pos1=', pos1)
print('pos2=', pos2)
```

清单1.4初始化了变量 `item1`、`item2` 和 `text`，然后在字符串text中搜索 `item1` 和 `item2` 内容的索引。`Python find()` 函数返回第一个成功匹配发生的列号；否则，如果匹配不成功，`find()` 函数返回-1。

启动清单1.4的输出如下：

```
pos1= 27
pos2= -1
```

除了 `find()` 方法，当你想测试一个元素是否存在时，可以使用 `in` 操作符，如下所示：

```python
>>> lst = [1,2,3]
>>> 1 in lst
True
```

清单1.5展示了 `replace1.py` 的内容，向你展示如何用另一个字符串替换一个字符串。

##### 清单1.5：replace1.py

```python
text = 'This is a text string with abc'
print('text:', text)
text = text.replace('is a', 'was a')
print('text:', text)
```

清单1.5首先初始化变量text，然后打印其内容。清单1.5的下一部分在字符串text中将“is a”的出现替换为“was a”，然后打印修改后的字符串。启动清单1.5的输出如下：

```
text: This is a text string with abc
text: This was a text string with abc
```

#### 移除前导和尾随字符

Python提供了 `strip()`、`lstrip()` 和 `rstrip()` 函数来移除文本字符串中的字符。清单1.6展示了 `remove1.py` 的内容，向你展示如何搜索一个字符串。

##### 清单1.6：remove1.py

```python
text = '    leading and trailing white space    '
print('text1:', 'x', text, 'y')
text = text.lstrip()
print('text2:', 'x', text, 'y')

text = text.rstrip()
print('text3:', 'x', text, 'y')
```

清单1.6首先将字母x和变量 `text` 的内容连接起来，然后打印结果。清单1.6的第二部分移除字符串 `text` 中的前导空格，然后将结果附加到字母x。清单1.6的第三部分移除字符串 `text` 中的尾随空格（注意前导空格已被移除），然后将结果附加到字母x。

启动清单1.6的输出如下：

```
text1: x     leading and trailing white space     y
text2: x leading and trailing white space     y
text3: x leading and trailing white space y
```

如果你想移除文本字符串内部的多余空格，请使用上一节讨论的 `replace()` 函数。以下示例说明了如何实现这一点，其中还包含了 `re` 模块作为Python正则表达式的示例：

```python
import re
text = 'a     b'
a = text.replace(' ', '')
b = re.sub('\s+', ' ', text)

print(a)
print(b)
```

结果如下：

```
ab
a b
```

第2章将向你展示如何使用 `join()` 函数来移除文本字符串中的多余空格。

#### 打印不带换行符的文本

如果你需要抑制多个 `print()` 语句输出对象之间的空格和换行符，可以使用连接或 `write()` 函数。

第一种技术是在打印结果之前，使用 `str()` 函数连接每个对象的字符串表示。例如，在Python中运行以下语句：

```python
x = str(9)+str(0xff)+str(-3.1)
print('x: ', x)
```

输出结果如下：

```
x: 9255-3.1
```

上一行包含数字9和255（十六进制数0xff的十进制值）以及-3.1的连接。

顺便说一下，你可以将 `str()` 函数与模块和用户定义的类一起使用。一个涉及Python内置模块 `sys` 的示例如下：

```python
>>> import sys
>>> print(str(sys))
<module 'sys' (built-in)>
```

以下代码片段说明了如何使用 `write()` 函数来显示字符串：

```python
import sys
write = sys.stdout.write
write('123')
write('123456789')
```

输出如下：

```
123123456789
```

#### 文本对齐

Python提供了 `ljust()`、`rjust()` 和 `center()` 方法用于对齐文本。`ljust()` 和 `rjust()` 函数分别对文本字符串进行左对齐和右对齐，而 `center()` 函数将字符串居中。以下代码块中显示了一个示例：

```python
text = 'Hello World'
text.ljust(20)
'Hello World '
>>> text.rjust(20)
' Hello World'
>>> text.center(20)
' Hello World '
```

你可以使用Python的 `format()` 函数来对齐文本。使用 `<`、`>` 或 `^` 字符，以及所需的宽度，分别用于右对齐、左对齐和居中文本。以下示例说明了如何指定文本对齐方式：

```python
>>> format(text, '>20')
'          Hello World'
>>>
>>> format(text, '<20')
'Hello World          '
```

#### 处理日期

Python 提供了丰富的日期相关函数。清单 1.7 展示了 Python 脚本 `date_time2.py` 的内容，该脚本显示了各种与日期相关的值，例如当前日期和时间；星期几、月份和年份；以及自纪元以来的秒数。

##### 清单 1.7：date_time2.py

```python
import time
import datetime

print("Time in seconds since the epoch: %s" %time.time())
print("Current date and time: " , datetime.datetime.now())
print("Or like this: " ,datetime.datetime.now().
strftime("%y-%m-%d-%H-%M"))

print("Current year: ", datetime.date.today().
strftime("%Y"))
print("Month of year: ", datetime.date.today().
strftime("%B"))
print("Week number of the year: ", datetime.date.today().
strftime("%W"))
print("Weekday of the week: ", datetime.date.today().
strftime("%w"))
print("Day of year: ", datetime.date.today().
strftime("%j"))
print("Day of the month : ", datetime.date.today().
strftime("%d"))
print("Day of week: ", datetime.date.today().
strftime("%A"))
```

清单 1.8 展示了运行清单 1.7 中代码生成的输出。

##### 清单 1.8 datetime2.out

```
Time in seconds since the epoch: 1375144195.66
Current date and time:  2013-07-29 17:29:55.664164
Or like this:  13-07-29-17-29
Current year:  2013
Month of year:  July
Week number of the year:  30
Weekday of the week:  1
Day of year:  210
Day of the month :  29
Day of week:  Monday
```

Python 还允许你对日期相关的值执行算术计算，如下面的代码块所示：

```python
>>> from datetime import timedelta
>>> a = timedelta(days=2, hours=6)
>>> b = timedelta(hours=4.5)
>>> c = a + b
>>> c.days
2
>>> c.seconds
37800
>>> c.seconds / 3600
10.5
>>> c.total_seconds() / 3600
58.5
```

##### 将字符串转换为日期

清单 1.9 展示了 `string2date.py` 的内容，该脚本演示了如何将字符串转换为日期，以及如何计算两个日期之间的差值。

##### 清单 1.9：string2date.py

```python
from datetime import datetime

text = '2024-08-13'
y = datetime.strptime(text, '%Y-%m-%d')
z = datetime.now()
diff = z - y
print('Date difference:', diff)
```

清单 1.9 的输出如下所示：

```
Date difference: -210 days, 18:58:40.197130
```

### Python 中的异常处理

与 JavaScript 不同，在 Python 中你不能将一个数字和一个字符串相加。然而，你可以使用 Python 中的 `try/except` 结构来检测非法操作，这类似于 JavaScript 和 Java 等语言中的 `try/catch` 结构。

一个 `try/except` 块的示例如下：

```python
try:
    x = 4
    y = 'abc'
    z = x + y
except:
    print('cannot add incompatible types:', x, y)
```

当你在 Python 中运行前面的代码时，`except` 代码块中的 `print()` 语句会被执行，因为变量 x 和 y 的类型不兼容。

在本章前面你还看到，两个字符串相减会抛出一个异常：

```python
>>> 'a' - 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for -: 'str' and 'str'
```

处理这种情况的一个简单方法是使用 `try/except` 块：

```python
>>> try:
...     print('a' - 'b')
... except TypeError:
...     print('TypeError exception while trying to subtract two strings')
... except:
...     print('Exception while trying to subtract two strings')
...
```

前面代码块的输出如下：

```
TypeError exception while trying to subtract two strings
```

如你所见，前面的代码块指定了更细粒度的异常类型 `TypeError`，后面跟着一个通用的 `except` 代码块来处理 Python 代码执行过程中可能发生的其他所有异常。这种风格类似于 Java 代码中的异常处理。

清单 1.10 展示了 `exception1.py` 的内容，该脚本演示了如何处理各种类型的异常。

##### 清单 1.10：exception1.py

```python
import sys

try:
    f = open('myfile.txt')
    s = f.readline()
    i = int(s.strip())
except IOError as err:
    print("I/O error: {0}".format(err))
except ValueError:
    print("Could not convert data to an integer.")
except:
    print("Unexpected error:", sys.exc_info()[0])
    raise
```

清单 1.10 包含一个 `try` 块，后面跟着三个 `except` 语句。如果 `try` 块中发生错误，第一个 `except` 语句会与发生的异常类型进行比较。如果匹配，则执行后续的 `print()` 语句，然后程序终止。如果不匹配，则对第二个 `except` 语句执行类似的测试。如果两个 `except` 语句都不匹配该异常，则第三个 `except` 语句处理该异常，这包括打印一条消息然后“引发”一个异常。请注意，你也可以在单个语句中指定多个异常类型，如下所示：

```python
except (NameError, RuntimeError, TypeError):
    print('One of three error types occurred')
```

前面的代码块更紧凑，但你不知道发生了三种错误类型中的哪一种。Python 允许你定义自定义异常，但这个主题超出了本书的范围。

### 处理用户输入

Python 允许你通过 `input()` 函数或 `raw_input()` 函数从命令行读取用户输入。通常，你会将用户输入赋值给一个变量，该变量将包含用户从键盘输入的所有字符。当用户按下 <return> 键时，用户输入终止（该键包含在输入字符中）。清单 1.11 展示了 `user_input1.py` 的内容，该脚本提示用户输入姓名，然后使用插值显示响应。

##### 清单 1.11：user_input1.py

```python
userInput = input("Enter your name: ")
print ("Hello %s, my name is Python" % userInput)
```

清单 1.11 的输出如下（假设用户输入了单词“Dave”）：

```
Hello Dave, my name is Python
```

清单 1.11 中的 `print()` 语句使用了通过 `%s` 进行的字符串插值，它将 % 符号后面的变量的值替换进去。当你想要指定在运行时确定的内容时，这个功能显然很有用。

用户输入可能导致异常（取决于你的代码执行的操作），因此包含异常处理代码非常重要。

清单 1.12 展示了 `user_input2.py` 的内容，该脚本提示用户输入一个字符串，并尝试在 `try/except` 块中将该字符串转换为数字。

##### 清单 1.12：user_input2.py

```python
userInput = input("Enter something: ")

try:
    x = 0 + eval(userInput)
    print('you entered the number:',userInput)
except:
    print(userInput,'is a string')
```

清单 1.12 将数字 0 与用户输入转换为数字的结果相加。如果转换成功，则显示包含用户输入的消息。如果转换失败，`except` 代码块包含一个 `print` 语句，显示一条消息。

> **注意** 此代码示例使用了 `eval()` 函数，应避免使用，以确保你的代码不会执行任意（且可能具有破坏性的）命令。

清单 1.13 展示了 `user_input3.py` 的内容，该脚本提示用户输入两个数字，并尝试在一对 `try/except` 块中计算它们的和。

##### 清单 1.13：user_input3.py

```python
sum = 0

msg = 'Enter a number:'
val1 = input(msg)

try:
    sum = sum + eval(val1)
except:
    print(val1,'is a string')

msg = 'Enter a number:'
val2 = input(msg)

try:
    sum = sum + eval(val2)
except:
    print(val2,'is a string')

print('The sum of',val1,'and',val2,'is',sum)
```

清单 1.13 包含两个 `try` 块，每个 `try` 块后面都跟着一个 `except` 语句。第一个 `try` 块尝试将用户提供的第一个数字加到变量 `sum` 上，第二个 `try` 块尝试将用户提供的第二个数字加到先前输入的数字上。如果任一输入字符串不是有效的数字，则会出现错误消息；如果两者都是有效的数字，则显示一条包含输入数字及其和的消息。请务必阅读本章前面提到的关于 `eval()` 函数的注意事项。

### 命令行参数

Python 提供了一个 `getopt` 模块来解析命令行选项和参数，而 Python 的 `sys` 模块通过 `sys.argv` 提供对任何命令行参数的访问。这有两个目的：

#### sys.argv

1. `sys.argv` 是命令行参数的列表。
2. `len(sys.argv)` 是命令行参数的数量。

这里 `sys.argv[0]` 是程序名称，因此如果 Python 程序名为 `test.py`，它就与 `sys.argv[0]` 的值匹配。

现在，你可以在命令行上为 Python 程序提供输入值，而不是通过提示用户输入来提供输入值。

例如，考虑此处显示的脚本 `test.py`：

```python
#!/usr/bin/python
import sys
print('Number of arguments:', len(sys.argv), 'arguments')
print('Argument List:', str(sys.argv))
```

现在按如下方式运行上述脚本：

```
python test.py arg1 arg2 arg3
```

这将产生以下结果：

```
Number of arguments: 4 arguments.
Argument List: ['test.py', 'arg1', 'arg2', 'arg3']
```

从命令行指定输入值的能力提供了有用的功能。例如，假设你有一个自定义的 Python 类，其中包含用于对一对数字进行加法和减法的 `add` 和 `subtract` 方法。

你可以使用命令行参数来指定对一对数字执行哪个方法，如下所示：

```
python MyClass add 3 5
python MyClass subtract 3 5
```

此功能非常有用，因为你可以以编程方式执行 Python 类中的不同方法，这意味着你也可以为代码编写单元测试。在线搜索解释如何创建自定义 Python 类的文章。

清单 1.14 显示了 `hello.py` 的内容，向你展示如何使用 `sys.argv` 来检查命令行参数的数量。

##### 清单 1.14：hello.py

```python
import sys

def main():
    if len(sys.argv) >= 2:
        name = sys.argv[1]
    else:
        name = 'World'
    print('Hello', name)

# Standard boilerplate to invoke the main() function
if __name__ == '__main__':
    main()
```

清单 1.14 定义了 `main()` 函数，该函数检查命令行参数的数量：如果该值至少为 2，则将变量 `name` 赋值为第二个参数的值（第一个参数是 `hello.py`），否则将 `name` 赋值为 `Hello`。然后 `print()` 语句打印变量 `name` 的值。

清单 1.14 的最后部分使用条件逻辑来确定是否执行 `main()` 函数。

### 总结

本章向你展示了如何处理数字并对数字执行算术运算，然后你学习了如何处理字符串和使用字符串操作。你还学习了如何使用 `try/except` 结构来处理 `Python` 代码中可能出现的异常。下一章将向你展示如何在 `Python` 中使用条件语句、循环和用户定义函数。

## 第 2 章：条件逻辑、循环和函数

本章向你介绍在 Python 中执行条件逻辑的各种方式，以及 Python 中的控制结构和用户定义函数。几乎每一个执行有用计算的 Python 程序都需要某种类型的条件逻辑或控制结构（或两者兼有）。尽管这些 Python 特性的语法与其他语言略有不同，但其功能对你来说将是熟悉的。

本章的第一部分包含代码示例，说明如何在 Python 中处理 if-else 条件逻辑以及 if-elsif-else 语句。本章的第二部分讨论 Python 中的循环和 while 语句。本节包含各种示例（比较字符串、计算数字的不同指数等），说明你可以在 Python 中使用循环和 while 语句的各种方式。

本章的第三部分包含涉及嵌套循环和递归的示例。本章的最后一部分向你介绍用户定义的 Python 函数。

### PYTHON 中的运算符优先级

当你有一个涉及数字的表达式时，你可能记得乘法（"*"）和除法（"/"）的优先级高于加法（"+"）或减法（"-"）。指数运算的优先级甚至高于这四个算术运算符。

然而，与其依赖优先级规则，不如使用括号更简单（也更安全）。例如，`(x/y)+10` 比 `x/y+10` 更清晰，即使它们是等效的表达式。

再举一个例子，以下两个算术表达式是等效的，但第二个比第一个更不容易出错：

```
x/y+3*z/8+x*y/z-3*x
(x/y)+(3*z)/8+(x*y)/z-(3*x)
```

无论如何，以下网站包含 Python 中运算符的优先级规则：

http://www.mathcs.emory.edu/~valerie/courses/fall10/155/resources/op_precedence.html

### PYTHON 保留字

每种编程语言都有一组保留字，这是一组不能用作标识符的单词，Python 也不例外。Python 保留字是：`and`、`exec`、`not`、`assert`、`finally`、`or`、`break`、`for`、`pass`、`class`、`from`、`print`、`continue`、`global`、`raise`、`def`、`if`、`return`、`del`、`import`、`try`、`elif`、`in`、`while`、`else`、`is`、`with`、`except`、`lambda` 和 `yield`。

如果你无意中将保留字用作变量，你将看到“无效语法”错误消息，而不是“保留字”错误消息。例如，假设你创建了一个包含以下代码的 Python 脚本 `test1.py`：

```python
break = 2
print('break =', break)
```

如果你运行前面的 Python 代码，你将看到以下输出：

```
File "test1.py", line 2
    break = 2
          ^
SyntaxError: invalid syntax
```

然而，快速检查 Python 代码会揭示你正试图将保留字 `break` 用作变量的事实。

### 在 PYTHON 中使用循环

Python 支持 `for` 循环、`while` 循环和 `range()` 语句。以下小节说明如何使用这些结构中的每一个。

#### Python for 循环

Python 支持 `for` 循环，其语法与其他语言（如 JavaScript 和 Java）略有不同。以下代码块向你展示如何在 Python 中使用 `for` 循环来遍历列表中的元素：

```python
>>> x = ['a', 'b', 'c']
>>> for w in x:
...     print(w)
...
a
b
c
```

前面的代码片段在三个单独的行上打印三个字母。你可以通过在 print 语句中附加逗号 "," 来强制输出显示在同一行（如果指定足够大的字符数，它将“换行”），如下所示：

```python
>>> x = ['a', 'b', 'c']
>>> for w in x:
...     print(w, end=' ')
...
a b c
```

当你想在单行而不是多行中显示文本文件的内容时，可以使用这种类型的代码。

Python 还提供了内置的 `reversed()` 函数，用于反转循环的方向，如下所示：

```python
>>> a = [1, 2, 3, 4, 5]
>>> for x in reversed(a):
...     print(x)
5
4
3
2
1
```

请注意，反向迭代仅在当前对象的大小可以确定或对象实现了 `__reversed__()` 特殊方法时才有效。

#### 在 PYTHON 中使用 try/except 的 for 循环

清单 2.1 显示了 `StringToNums.py` 的内容，说明如何计算从字符串转换而来的一组整数的和。

##### 清单 2.1：StringToNums.py

```python
line = '1 2 3 4 10e abc'
sum = 0
invalidStr = ""

print('String of numbers:', line)

for str in line.split(" "):
    try:
        sum = sum + eval(str)
    except:
        invalidStr = invalidStr + str + ' '

print('sum:', sum)
if(invalidStr != ""):
    print('Invalid strings:', invalidStr)
else:
    print('All substrings are valid numbers')
```

清单 2.1 初始化变量 `line`、`sum` 和 `invalidStr`，然后显示 `line` 的内容。清单 2.1 的下一部分将 `line` 的内容拆分为单词，然后使用 `try` 块将每个单词的数值添加到变量 `sum` 中。如果发生异常，则将当前 `str` 的内容附加到变量 `invalidStr`。

当循环执行完毕后，清单 2.1 显示数字单词的总和，后跟不是数字的单词列表。清单 2.1 的输出如下：

```
String of numbers: 1 2 3 4 10e abc
sum: 10
Invalid strings: 10e abc
```

#### PYTHON 中的数字指数

清单 2.2 显示了 `Nth_exponent.py` 的内容，说明如何计算一组整数的中间幂。

##### 清单 2.2：Nth_exponent.py

```python
maxPower = 4
maxCount = 4

def pwr(num):
    prod = 1
    for n in range(1, maxPower+1):
        prod = prod*num
        print(num, 'to the power', n, 'equals', prod)
    print('------------')

for num in range(1, maxCount+1):
    pwr(num)
```

清单 2.2 包含一个名为 `pwr()` 的函数，该函数接受一个数值。此函数包含一个循环，打印该数字的 `n` 次幂的值，其中 `n` 的范围在 1 到 `maxPower+1` 之间。

清单 2.2 的第二部分包含一个 `for` 循环，该循环使用 1 到 `maxPower+1` 之间的数字调用函数 `pwr()`。清单 2.2 的输出如下：

```
1 to the power 1 equals 1
1 to the power 2 equals 1
1 to the power 3 equals 1
1 to the power 4 equals 1
------------
2 to the power 1 equals 2
2 to the power 2 equals 4
2 to the power 3 equals 8
2 to the power 4 equals 16
------------
```

### 嵌套循环

清单 2.3 展示了 `Triangular1.py` 的内容，该程序演示了如何打印一行连续整数（从 1 开始），其中每一行的长度比前一行多一个。

##### 清单 2.3：Triangular1.py

```python
max = 8
for x in range(1,max+1):
    for y in range(1,x+1):
        print(y, '', end='')
    print()
```

清单 2.3 将变量 `max` 初始化为 8，然后是一个外层 `for` 循环，其循环变量 `x` 的范围是从 1 到 `max+1`。内层循环的循环变量 `y` 的范围是从 1 到 `x+1`，内层循环打印 `y` 的值。清单 2.3 的输出如下：

```
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
1 2 3 4 5 6
1 2 3 4 5 6 7
1 2 3 4 5 6 7 8
```

### `split()` 函数与 `for` 循环

Python 支持多种有用的字符串相关函数，包括 `split()` 函数和 `join()` 函数。当你想要将一行文本分词（“分割”）成单词，然后使用 `for` 循环遍历这些单词并进行相应处理时，`split()` 函数非常有用。

`join()` 函数的功能与 `split()` 相反：它将两个或多个单词“连接”成一行。你可以通过使用 `split()` 函数然后调用 `join()` 函数来轻松移除句子中多余的空格，从而创建一行在任意两个单词之间只有一个空格的文本。

### 使用 `split()` 函数比较单词

清单 2.4 展示了 `Compare2.py` 的内容，该程序演示了如何使用 split 函数将文本字符串中的每个单词与另一个单词进行比较。

##### 清单 2.4：Compare2.py

```python
x = 'This is a string that contains abc and Abc'
y = 'abc'
identical = 0
casematch = 0

for w in x.split():
    if(w == y):
        identical = identical + 1
    elif (w.lower() == y.lower()):
        casematch = casematch + 1

if(identical > 0):
    print('found identical matches:', identical)

if(casematch > 0):
    print('found case matches:', casematch)

if(casematch == 0 and identical == 0):
    print('no matches found')
```

清单 2.4 使用 `split()` 函数将字符串 `x` 中的每个单词与单词 `abc` 进行比较。如果存在完全匹配，变量 `identical` 就会递增。如果没有匹配，则将当前单词与字符串 `abc` 进行不区分大小写的匹配，如果匹配成功，变量 `casematch` 就会递增。

清单 2.4 的输出如下：

```
found identical matches: 1
found case matches: 1
```

### 使用 `split()` 函数打印对齐文本

清单 2.5 展示了 `FixedColumnCount.py` 的内容，该程序演示了如何使用固定列数将文本字符串中的一组单词打印为对齐文本。

##### 清单 2.5：FixedColumnCount1.py

```python
import string

wordCount = 0
str1 = 'this is a string with a set of words in it'

print('Left-justified strings:')
print('-------------------------')

for w in str1.split():
    print('%-10s' % w)
    wordCount = wordCount + 1
    if(wordCount % 2 == 0):
        print("")
print("\n")

print('Right-justified strings:')
print('-------------------------')

wordCount = 0
for w in str1.split():
    print('%10s' % w)
    wordCount = wordCount + 1
    if(wordCount % 2 == 0):
        print()
```

清单 2.5 初始化了变量 `wordCount` 和 `str1`，然后是两个 `for` 循环。第一个 `for` 循环以左对齐格式打印 `str1` 中的单词，第二个 `for` 循环以右对齐格式打印 `str1` 中的单词。在两个循环中，每打印一对连续的单词后就会打印一个换行符，这发生在变量 `wordCount` 为偶数时。清单 2.5 的输出如下：

```
Left-justified strings:
-------------------------
this        is
a           string
with        a
set         of
words       in
it

Right-justified strings:
-------------------------
      this          is
         a     string
      with          a
       set         of
     words          in
        it
```

### 使用 `split()` 函数打印固定宽度文本

清单 2.6 展示了 `FixedColumnWidth1.py` 的内容，该程序演示了如何将文本字符串打印在固定宽度的列中。

##### 清单 2.6：FixedColumnWidth1.py

```python
import string

left = 0
right = 0
columnWidth = 8
str1 = 'this is a string with a set of words in it and it will be split into a fixed column width'
strLen = len(str1)

print('Left-justified column:')
print('-----------------------')
rowCount = int(strLen/columnWidth)

for i in range(0,rowCount):
    left  = i*columnWidth
    right = (i+1)*columnWidth-1
    word  = str1[left:right]
    print("%-10s" % word)

# check for a 'partial row'
if(rowCount*columnWidth < strLen):
    left  = rowCount*columnWidth-1;
    right = strLen
    word  = str1[left:right]
    print("%-10s" % word)
```

清单 2.6 初始化了整型变量 `columnWidth` 和字符串变量 `str1`。变量 `strLen` 是 `str1` 的长度，`rowCount` 是 `strLen` 除以 `columnWidth` 的结果。清单 2.6 的下一部分包含一个循环，打印 `rowCount` 行字符，每行包含 `columnWidth` 个字符。清单 2.6 的最后部分打印任何构成部分行的“剩余”字符。清单 2.6 的报纸风格输出（但没有任何部分空白格式）如下：

```
Left-justified column:
-----------------------
this is
a strin
 with a
set of
ords in
it and
t will
e split
into a
ixed co
umn wid
th
```

### 使用 `split()` 函数比较文本字符串

清单 2.7 展示了 `CompareStrings1.py` 的内容，该程序演示了如何确定一个文本字符串中的单词是否也是第二个文本字符串中的单词。

##### 清单 2.7：CompareStrings1.py

```python
text1 = 'a b c d'
text2 = 'a b c e d'

if(text2.find(text1) >= 0):
    print('text1 is a substring of text2')
else:
    print('text1 is not a substring of text2')

subStr = True
for w in text1.split():
    if(text2.find(w) == -1):
        subStr = False
        break

if(subStr == True):
    print('Every word in text1 is a word in text2')
else:
    print('Not every word in text1 is a word in text2')
```

清单 2.7 初始化了字符串变量 `text1` 和 `text2`，并使用条件逻辑来确定 `text1` 是否是 `text2` 的子字符串（然后打印一条合适的消息）。清单 2.7 的下一部分是一个循环，遍历字符串 `text1` 中的单词，并检查这些单词是否也是字符串 `text2` 中的单词。如果出现不匹配，变量 `subStr` 被设置为 False，然后 break 语句导致提前退出循环。清单 2.7 的最后部分根据 `subStr` 的值打印相应的消息。清单 2.7 的输出如下：

```
text1 is not a substring of text2
Every word in text1 is a word in text2
```

### 使用 `split()` 函数显示字符串中的字符

清单 2.8 展示了 `StringChars1.py` 的内容，该程序演示了如何打印文本字符串中的字符。

##### 清单 2.8：StringChars1.py

```python
text = 'abcdef'
for ch in text:
    print('char:',ch,'ord value:',ord(ch))
print
```

清单 2.8 很简单：一个 `for` 循环遍历字符串 `text` 中的字符，然后打印该字符及其 `ord` 值。清单 2.8 的输出如下：

```
('char:', 'a', 'ord value:', 97)
('char:', 'b', 'ord value:', 98)
('char:', 'c', 'ord value:', 99)
('char:', 'd', 'ord value:', 100)
('char:', 'e', 'ord value:', 101)
('char:', 'f', 'ord value:', 102)
```

### `join()` 函数

另一种移除多余空格的方法是使用 `join()` 函数，如下所示：

```python
text1 = '   there are     extra   spaces    '
print('text1:',text1)

text2 = ' '.join(text1.split())
print('text2:',text2)

text2 = 'XYZ'.join(text1.split())
print('text2:',text2)
```

`split()` 函数将文本字符串“分割”成一组单词，同时移除多余的空白字符。接下来，`join()` 函数使用单个空格作为分隔符，将字符串 `text1` 中的单词“连接”在一起。前面代码块的最后一部分使用字符串 `XYZ` 作为分隔符，而不是单个空格。前面代码块的输出如下：

```
text1:   there are     extra   spaces
text2: there are extra spaces
text2: thereXYZareXYZextraXYZspaces
```

### Python `while` 循环

你可以定义一个 `while` 循环来遍历一组数字，如下例所示：

```python
>>> x = 0
>>> while x < 5:
...     print(x)
...     x = x + 1
...
0
1
2
3
4
5
```

Python 使用缩进而非其他语言（如 JavaScript 和 Java）中使用的花括号。虽然 Python 列表要到第 3 章才会讨论，但你大概能理解下面这个简单的代码块，它包含了一个前面循环的变体，可用于处理列表：

```python
lst = [1,2,3,4]

while lst:
    print('list:',lst)
    print('item:',lst.pop())
```

前面的 `while` 循环在 `lst` 变量为空时终止，无需显式测试空列表。上述代码的输出如下：

```
list: [1, 2, 3, 4]
item: 4
list: [1, 2, 3]
item: 3
list: [1, 2]
item: 2
list: [1]
item: 1
```

至此，使用 `split()` 函数处理文本字符串中单词和字符的示例就结束了。本章的下一部分将展示在 Python 代码中使用条件逻辑的示例。

### PYTHON 中的条件逻辑

如果你在其他编程语言中编写过代码，无疑见过 `if/then/else`（或 `if-elseif-else`）条件语句。尽管语法因语言而异，但逻辑本质上是相同的。以下示例展示了如何在 Python 中使用 `if/elif` 语句：

```python
>>> x = 25
>>> if x < 0:
...     print('negative')
... elif x < 25:
...     print('under 25')
... elif x == 25:
...     print('exactly 25')
... else:
...     print('over 25')
...
exactly 25
```

前面的代码块演示了如何使用多个条件语句，输出结果完全符合预期。

### break/continue/pass 语句

Python 中的 `break` 语句允许你从循环中“提前退出”，而 `continue` 语句则基本上返回到循环顶部并继续处理循环变量的下一个值。`pass` 语句本质上是一个“什么都不做”的语句。

清单 2.9 展示了 `BreakContinuePass.py` 的内容，说明了这三个语句的用法。

##### 清单 2.9：BreakContinuePass.py

```python
print('first loop')
for x in range(1,4):
    if(x == 2):
        break
    print(x)

print('second loop')
for x in range(1,4):
    if(x == 2):
        continue
    print(x)

print('third loop')
for x in range(1,4):
    if(x == 2):
        pass
    print(x)
```

清单 2.9 的输出如下：

```
first loop
1
second loop
1
3
third loop
1
2
3
```

### 比较和布尔运算符

Python 支持多种布尔运算符，例如 `in`、`not in`、`is`、`is not`、`and`、`or` 和 `not`。接下来的几个小节将讨论这些运算符，并提供一些使用示例。

#### in/not in/is/is not 比较运算符

`in` 和 `not in` 运算符用于序列，以检查某个值是否出现在序列中或未出现。`is` 和 `is not` 运算符用于确定两个对象是否是同一个对象，这对于可变对象（如列表）才重要。所有比较运算符具有相同的优先级，低于所有数值运算符。比较也可以链式进行。例如，`a < b == c` 测试 `a` 是否小于 `b`，并且 `b` 等于 `c`。

#### and、or 和 not 布尔运算符

布尔运算符 `and`、`or` 和 `not` 的优先级低于比较运算符。布尔 `and` 和 `or` 是二元运算符，而布尔 `not` 运算符是一元运算符。以下是一些示例：

- A and B 只有在 A 和 B 都为真时才为真
- A or B 在 A 或 B 为真时为真
- not (A) 当且仅当 A 为假时为真

你也可以将比较或其他布尔表达式的结果赋值给一个变量，如下所示：

```python
>>> string1, string2, string3 = '', 'b', 'cd'
>>> str4 = string1 or string2 or string3
>>> str4
'b'
```

前面的代码块初始化了变量 `string1`、`string2` 和 `string3`，其中 `string1` 是一个空字符串。接下来，`str4` 通过 `or` 运算符初始化，由于第一个非空值是 `string2`，因此 `str4` 的值等于 `string2`。

### 局部变量和全局变量

Python 变量可以是局部的或全局的。如果满足以下条件，则 Python 变量是函数局部的：

- 是函数的参数
- 位于函数内语句的左侧
- 绑定到控制结构（如 `for`、`with` 和 `except`）

在函数中引用但不是局部变量（根据前面的列表）的变量是非局部变量。你可以使用以下代码片段将变量指定为非局部变量：

```python
nonlocal z
```

可以使用以下语句将变量显式声明为全局变量：

```python
global z
```

以下代码块说明了全局变量与局部变量的行为：

```python
global z
z = 3

def changeVar(z):
    z = 4
    print('z in function:', z)

print('first global z:', z)

if __name__ == '__main__':
    changeVar(z)
    print('second global z:', z)
```

上述代码块的输出如下：

```
first global z: 3
z in function: 4
second global z: 3
```

#### 未初始化变量和 None 值

Python 区分未初始化变量和 `None` 值。前者是尚未赋值的变量，而 `None` 值表示“无值”。集合和方法通常返回 `None` 值，你可以在条件逻辑中测试 `None` 值。

### 变量的作用域

变量的可访问性或作用域取决于该变量的定义位置。Python 提供两种作用域：全局和局部，并且有一个额外的“转折”：全局实际上是模块级作用域（即当前文件），因此你可以在不同文件中拥有同名变量，它们会被区别对待。

局部变量很简单：它们在函数内部定义，只能在定义它们的函数内部访问。任何不是局部变量的变量都具有全局作用域，这意味着这些变量仅相对于定义它的文件是“全局的”，可以在文件中的任何位置访问。

关于变量，有两种情况需要考虑。首先，假设两个文件（即模块）`file1.py` 和 `file2.py` 有一个名为 `x` 的变量，并且 `file1.py` 还导入了 `file2.py`。现在的问题是如何区分两个不同模块中的 `x`。例如，假设 `file2.py` 包含以下两行代码：

```python
x = 3
print('unscoped x in file2:', x)
```

假设 `file1.py` 包含以下代码：

```python
import file2 as file2

x = 5
print('unscoped x in file1:',x)
print('scoped x from file2:',file2.x)
```

从命令行启动 `file1.py`，你将看到以下输出：

```
unscoped x in file2: 3
unscoped x in file1: 5
scoped x from file2: 3
```

第二种情况涉及一个程序，其中包含一个同名的局部变量和全局变量。根据前面的规则，局部变量在定义它的函数中使用，而全局变量在该函数外部使用。以下代码块说明了同名全局变量和局部变量的使用：

```python
#!/usr/bin/python
# a global variable:
total = 0;

def sum(x1, x2):
    # this total is local:
    total = x1+x2;

    print("Local total : ", total)
    return total

# invoke the sum function
sum(2,3);
print("Global total : ", total)
```

执行上述代码时，会产生以下结果：

```
Local total :  5
Global total :  0
```

那么未指定模块前缀的未指定作用域变量（例如变量 `x`）呢？答案包括 Python 将执行的以下步骤序列：

1. 在局部作用域中检查该名称。
2. 向上遍历封闭作用域并检查该名称。
3. 重复步骤 2，直到找到全局作用域（即模块级别）。
4. 如果 `x` 仍未找到，Python 会检查 `__builtins__`。

作为说明，在命令行中输入 `python`，然后输入以三个角括号（`">>>"`）开头的语句：

```
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec  7 2020, 12:44:01)
[Clang 12.0.0 (clang-1200.0.32.27)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> x = 1
>>> g = globals()
>>> g
{'__name__': '__main__', '__doc__': None, '__package__':
None, '__loader__': <class 'frozen_importlib.BuiltinImporter'>, '__spec__': None, '__annotations__': {},
'__builtins__': <module 'builtins' (built-in)>, 'x': 1,
'g': {...}}
>>> g.pop('x')
1
>>> x
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'x' is not defined
```

> 注意：你可以通过分别调用 `locals()` 和 `globals()` 来访问 Python 用于跟踪局部和全局作用域的字典。

### 按引用传递与按值传递

Python 语言中的所有参数（实参）都是按引用传递的。因此，如果你在函数内更改参数所引用的内容，更改会反映在调用函数中。例如：

```python
def changeme(mylist):
   #This changes a passed list into this function
   mylist.append([1,2,3,4])
   print("Values inside the function: ", mylist)
   return

# Now you can call changeme function
mylist = [10,20,30]
changeme(mylist)
print("Values outside the function: ", mylist)
```

这里我们维护传递对象的引用并在同一对象中追加值，结果显示如下：

```
Values inside the function:  [10, 20, 30, [1, 2, 3, 4]]
Values outside the function:  [10, 20, 30, [1, 2, 3, 4]]
```

值按引用传递的事实引出了第 3 章讨论的可变性与不可变性的概念。

### 实参和形参

值）。这个概念很重要，因为 Python 有用于打包和解包这类参数的运算符。

Python 从可迭代对象中解包位置参数，如下所示：

```
>>> def foo(x, y):
...     return x - y
...
>>> data = 4,5
>>> foo(data) # only passed one arg
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: foo() takes exactly 2 arguments (1 given)
>>> foo(*data) # passed however many args are in tuple
-1
```

### 使用 while 循环查找一个数的约数

清单 2.10 包含一个 while 循环、条件逻辑和 %（取模）运算符，用于查找任何大于 1 的整数的因数。

##### 清单 2.10：Divisors.py

```
def divisors(num):
    div = 2

    while(num > 1):
        if(num % div == 0):
            print("divisor: ", div)
            num = num / div
        else:
            div = div + 1
    print("** finished **")

divisors(12)
```

清单 2.10 定义了一个函数 `divisors()`，它接受一个整数值 `num`，然后将变量 `div` 初始化为 2。while 循环将 `num` 除以 `div`，如果余数为 0，则打印 `div` 的值，然后将 `num` 除以 `div`；如果余数不为 0，则将 `div` 增加 1。只要 `num` 的值大于 1，这个 while 循环就会继续。

将值 12 传递给函数 `divisors()` 后，清单 2.10 的输出如下：

```
divisor:  2
divisor:  2
divisor:  3
** finished **
```

清单 2.11 展示了 `Divisors2.py` 的内容，其中包含一个 while 循环、条件逻辑和 %（取模）运算符，用于查找任何大于 1 的整数的因数。

##### 清单 2.11：Divisors2.py

```
def divisors(num):
    primes = ""
    div = 2

    while(num > 1):
        if(num % div == 0):
            divList = divList + str(div) + ' '
            num = num / div
        else:
            div = div + 1
    return divList

result = divisors(12)
print('The divisors of',12,'are:',result)
```

清单 2.11 与清单 2.10 非常相似：主要区别在于清单 2.10 在 `while` 循环中构建变量 `divList`（这是一个数字的约数连接列表），然后在 `while` 循环完成后返回 `divList` 的值。清单 2.11 的输出如下：

12 的约数是：2 2 3

### 使用 while 循环查找质数

清单 2.12 展示了 `Divisors3.py` 的内容，其中包含一个 `while` 循环、条件逻辑和 `%`（取模）运算符，用于计算任何大于 1 的整数的质因数个数。如果一个数只有一个约数，那么这个数就是质数。

##### 清单 2.12：Divisors3.py

```
def divisors(num):
    count = 1
    div = 2
    while(div < num):
        if(num % div == 0):
            count = count + 1
        div = div + 1
    return count

result = divisors(12)

if(result == 1):
    print('12 is prime')
else:
    print('12 is not prime')
```

### Python 中的用户自定义函数

Python 提供了内置函数，也允许你定义自己的函数。你可以定义函数来提供所需的功能。以下是在 Python 中定义函数的简单规则：

- 函数块以关键字 `def` 开头，后跟函数名和括号。
- 任何输入参数都应放在这些括号内。
- 函数的第一条语句可以是可选的语句——函数的文档字符串或 docstring。
- 每个函数内的代码块以冒号（`:`）开头并缩进。
- 语句 `return [expression]` 退出函数，可选择将表达式返回给调用者。没有参数的 return 语句等同于 `return "None"`。
- 如果函数没有指定 return 语句，函数会自动返回 `"None"`，这是 Python 中一种特殊类型的值。

一个非常简单的自定义 Python 函数如下：

```
>>> def func():
...     print 3
...
>>> func()
3
```

前面的函数很简单，但它确实说明了在 Python 中定义自定义函数的语法。以下示例稍微更有用一些：

```
>>> def func(x):
...     for i in range(0,x):
...         print(i)
...
>>> func(5)
0
1
2
3
4
```

### 在函数中指定默认值

清单 2.13 展示了 `DefaultValues.py` 的内容，说明了如何在函数中指定默认值。

##### 清单 2.13：DefaultValues.py

```
def numberFunc(a, b=10):
    print (a,b)

def stringFunc(a, b='xyz'):
    print (a,b)

def collectionFunc(a, b=None):
    if(b is None):
        print('No value assigned to b')

numberFunc(3)
stringFunc('one')
collectionFunc([1,2,3])
```

清单 2.13 定义了三个函数，然后调用了每个函数。函数 `numberFunc()` 和 `stringFunc()` 打印一个包含其两个参数值的列表，而 `collectionFunc()` 在第二个参数为 None 时显示一条消息。清单 2.13 的输出如下：

```
(3, 10)
('one', 'xyz')
No value assigned to b
```

### 从函数返回多个值

此任务由清单 2.14 中的代码完成，该清单展示了 `MultipleValues.py` 的内容。

##### 清单 2.14：MultipleValues.py

```
def MultipleValues():
    return 'a', 'b', 'c'

x, y, z = MultipleValues()

print('x:',x)
print('y:',y)
print('z:',z)
```

清单 2.14 的输出如下：

```
x: a
y: b
z: c
```

### 具有可变数量参数的函数

Python 允许你定义具有可变数量参数的函数。此功能在许多情况下都很有用，例如计算一组数字的总和、平均值或乘积。例如，以下代码块计算两个数字的总和：

```
def sum(a, b):
    return a + b
```

```
values = (1, 2)
s1 = sum(*values)
print('s1 = ', s1)
```

前面代码块的输出如下：

```
s1 = 3
```

但是，前面代码块中的 `sum` 函数只能用于两个数值。
清单 2.15 展示了 `VariableSum1.py` 的内容，说明了如何计算可变数量数字的总和。

##### 清单 2.15：VariableSum1.py

```
def sum(*values):
    sum = 0
    for x in values:
        sum = sum + x
    return sum

values1 = (1, 2)
s1 = sum(*values1)
print('s1 = ',s1)

values2 = (1, 2, 3, 4)
s2 = sum(*values2)
print('s2 = ',s2)
```

清单 2.15 定义了函数 `sum`，其参数 `values` 可以是任意数字列表。此函数的下一部分将 `sum` 初始化为 0，然后一个 `for` 循环遍历 `values` 并将其每个元素添加到变量 `sum`。函数 `sum()` 的最后一行返回变量 `sum` 的值。清单 2.15 的输出如下：

```
s1 = 3
s2 = 10
```

### LAMBDA 表达式

清单 2.16 展示了 `Lambda1.py` 的内容，说明了如何在 Python 中创建一个简单的 lambda 函数。

##### 清单 2.16 Lambda1.py

```
add = lambda x, y: x + y

x1 = add(5,7)
x2 = add('Hello', 'Python')

print(x1)
print(x2)
```

清单 2.16 定义了 lambda 表达式 `add`，它接受两个输入参数，然后返回它们的和（对于数字）或它们的连接（对于字符串）。

清单 2.16 的输出如下：

```
12
HelloPython
```

### 递归

递归是一种强大的技术，可以为各种问题提供优雅的解决方案。以下小节包含使用递归计算一些著名数字的示例。

#### 计算阶乘值

正整数 n 的阶乘值是 1 到 n 之间所有整数的乘积。阶乘的符号是感叹号（"!"），一些示例阶乘值如下：

```
1! = 1
2! = 2
3! = 6
4! = 20
5! = 120
```

一个数的阶乘值的公式简洁地定义如下：

```
Factorial(n) = n*Factorial(n-1) for n > 1 and Factorial(1) = 1
```

清单 2.17 展示了 `Factorial.py` 的内容，说明了如何使用递归来计算正整数的阶乘值。

##### 清单 2.17：Factorial.py

```
def factorial(num):
    if (num > 1):
        return num * factorial(num-1)
    else:
        return 1

result = factorial(5)
print('The factorial of 5 =', result)
```

清单 2.17 包含函数 `factorial`，它实现了数字阶乘值的递归定义。清单 2.17 的输出如下：

```
The factorial of 5 = 120
```

除了递归解法，计算一个数的阶乘值还有迭代解法。清单 2.18 展示了 `Factorial2.py` 的内容，说明了如何使用 `range()` 函数来计算一个正整数的阶乘值。

##### 清单 2.18：Factorial2.py

```python
def factorial2(num):
    prod = 1
    for x in range(1, num+1):
        prod = prod * x
    return prod

result = factorial2(5)
print('The factorial of 5 =', result)
```

清单 2.18 定义了函数 `factorial2()`，它有一个参数 `num`，接着是初始值为 1 的变量 `prod`。`factorial2()` 的下一部分是一个 `for` 循环，其循环变量 `x` 的范围在 1 到 `num+1` 之间，每次循环都将 `prod` 的值与 `x` 的值相乘，从而计算出 `num` 的阶乘值。清单 2.18 的输出如下：

```
The factorial of 5 = 120
```

#### 计算斐波那契数

斐波那契数列表示了自然界中一些有趣的模式（例如向日葵的模式），其递归定义如下：

```
Fib(0) = 0
Fib(1) = 1
Fib(n) = Fib(n-1) + Fib(n-2) for n >= 2
```

清单 2.19 展示了 `fib.py` 的内容，说明了如何计算斐波那契数。

##### 清单 2.19：fib.py

```python
def fib(num):
    if (num == 0):
        return 1
    elif (num == 1):
        return 1
    else:
        return fib(num-1) + fib(num-2)

result = fib(10)
print('Fibonacci value of 5 =', result)
```

清单 2.19 定义了函数 `fib()`，它有一个参数 `num`。如果 `num` 等于 0 或 1，则 `fib()` 返回 `num`；否则，`fib()` 返回 `fib(num-1)` 和 `fib(num-2)` 相加的结果。清单 2.19 的输出如下：

```
Fibonacci value of 10 = 89
```

#### 计算两个数的最大公约数

两个正整数的最大公约数（GCD）是能整除这两个整数且余数为 0 的最大整数。一些值如下所示：

```
gcd(6,2)    = 2
gcd(10,4)   = 2
gcd(24,16)  = 8
```

清单 2.20 使用递归和欧几里得算法来求两个正整数的最大公约数。

##### 清单 2.20：gcd.py

```python
def gcd(num1, num2):
    if(num1 % num2 == 0):
        return num2
    elif (num1 < num2):
        print("switching ", num1, " and ", num2)
        return gcd(num2, num1)
    else:
        print("reducing", num1, " and ", num2)
        return gcd(num1-num2, num2)

result = gcd(24, 10)
print("GCD of", 24, "and", 10, "=", result)
```

清单 2.20 定义了函数 `gcd()`，它有两个参数 `num1` 和 `num2`。如果 `num1` 能被 `num2` 整除，则函数返回 `num2`。如果 `num1` 小于 `num2`，则通过交换 `num1` 和 `num2` 的顺序来调用 `gcd`。在所有其他情况下，`gcd()` 返回使用值 `num1-num2` 和 `num2` 计算 `gcd()` 的结果。清单 2.20 的输出如下：

```
reducing 24  and  10
reducing 14  and  10
switching  4  and  10
reducing 10  and  4
reducing  6  and  4
switching  2  and  4
GCD of 24 and 10 = 2
```

#### 计算两个数的最小公倍数

两个正整数的最小公倍数（LCM）是这两个整数的公倍数中最小的整数。一些值如下所示：

```
lcm(6,2) = 2
lcm(10,4) = 20
lcm(24,16) = 48
```

通常，如果 x 和 y 是两个正整数，你可以按如下方式计算它们的最小公倍数：

```
lcm(x,y) = x/gcd(x,y) * y/gcd(x,y)
```

清单 2.21 使用上一节中定义的 `gcd()` 函数来计算两个正整数的最小公倍数。

##### 清单 2.21：lcm.py

```python
def gcd(num1, num2):
    if (num1 % num2 == 0):
        return num2
    elif (num1 < num2):
        #print("switching ", num1, " and ", num2)
        return gcd(num2, num1)
    else:
        #print("reducing", num1, " and ", num2)
        return gcd(num1-num2, num2)

def lcm(num1, num2):
    gcd1 = gcd(num1, num2)
    lcm1 = num1*num2/gcd1
    return lcm1

result = lcm(24, 10)
print("The LCM of", 24, "and", 10, "=", result)
```

清单 2.21 定义了上一节讨论的函数 `gcd()`，接着是函数 `lcm`，它接受参数 `num1` 和 `num2`。`lcm()` 中的第一行计算 `gcd1`，即 `num1` 和 `num2` 的 `gcd()`。`lcm()` 中的第二行计算 `lcm1`，即 `num1` 除以三个值。`lcm()` 中的第三行返回 `lcm1` 的值。清单 2.21 的输出如下：

```
The LCM of 24 and 10 = 60
```

### 总结

本章向你展示了如何在 Python 中使用条件逻辑。你还学习了如何在 Python 中使用循环，包括 `for` 循环和 `while` 循环。你学习了如何计算各种值，例如一对数字的最大公约数（GCD）和最小公倍数（LCM），以及如何判断一个正整数是否为质数。

## 第 3 章

### PYTHON 数据结构

在第 1 章和第 2 章中，你学习了如何使用数字和字符串，以及 Python 中的控制结构。本章讨论 Python 集合，例如列表（或数组）、集合、元组和字典。你将看到许多简短的代码块，它们将帮助你快速学习如何在 Python 中使用这些数据结构。在你读完本章后，你将能够更好地使用一种或多种这些数据结构来创建更复杂的 Python 模块。

本章的第一部分讨论 Python 列表，并向你展示说明可用于操作列表的各种方法的代码示例。本章的第二部分讨论 Python 集合以及它们与 Python 列表的区别。

本章的第三部分讨论 Python 元组，最后一部分讨论 Python 字典。

### 使用列表

Python 支持列表数据类型，以及丰富的列表相关函数。由于列表是无类型的，你可以创建包含不同数据类型的列表，以及多维列表。接下来的几个部分将向你展示如何在 Python 中操作列表结构。

#### 列表和基本操作

Python 列表由逗号分隔的值组成，这些值包含在一对方括号中。以下示例说明了在 Python 中定义列表的语法，以及如何对 Python 列表执行各种操作：

```python
>>> list = [1, 2, 3, 4, 5]
>>> list
[1, 2, 3, 4, 5]
>>> list[2]
3
>>> list2 = list + [1, 2, 3, 4, 5]
>>> list2
[1, 2, 3, 4, 5, 1, 2, 3, 4, 5]
>>> list2.append(6)
>>> list2
[1, 2, 3, 4, 5, 1, 2, 3, 4, 5, 6]
>>> len(list)
5
>>> x = ['a', 'b', 'c']
>>> y = [1, 2, 3]
>>> z = [x, y]
>>> z[0]
['a', 'b', 'c']
>>> len(x)
3
```

你可以将多个变量赋值给一个列表，前提是变量的数量和类型与结构匹配。这里有一个例子：

```python
>>> point = [7,8]
>>> x,y = point
>>> x
7
>>> y
8
```

以下示例向你展示了如何从更复杂的数据结构中为变量赋值：

```python
>>> line = ['a', 10, 20, (2014,01,31)]
>>> x1,x2,x3,date1 = line
>>> x1
'a'
>>> x2
10
>>> x3
20
>>> date1
(2014, 1, 31)
```

如果你想访问前面代码块中 `date1` 元素的年/月/日部分，你可以使用以下代码块来完成：

```python
>>> line = ['a', 10, 20, (2014,01,31)]
>>> x1,x2,x3,(year,month,day) = line
>>> x1
'a'
>>> x2
10
>>> x3
20
>>> year
2014
>>> month
1
>>> day
31
```

如果变量的数量和/或结构与数据不匹配，则会显示错误消息，如下所示：

```python
>>> point = (1,2)
>>> x,y,z = point
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: need more than 2 values to unpack
```

如果你指定的变量数量少于数据项的数量，你将看到错误消息，如下所示：

```python
>>> line = ['a', 10, 20, (2014,01,31)]
>>> x1,x2 = line
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: too many values to unpack
```

#### 反转和排序列表

Python 的 `reverse()` 方法反转列表的内容，如下所示：

```python
>>> a = [4, 1, 2, 3]
>>> a.reverse()
[3, 2, 1, 4]
```

Python 的 `sort()` 方法对列表进行排序：

```python
>>> a = [4, 1, 2, 3]
>>> a.sort()
[1, 2, 3, 4]
```

你可以对列表进行排序，然后反转其内容，如下所示：

```python
>>> a = [4, 1, 2, 3]
>>> a.reverse(a.sort())
[4, 3, 2, 1]
```

另一种反转列表的方法如下：

```python
>>> L = [0,10,20,40]
>>> L[::-1]
[40, 20, 10, 0]
```

请记住，`reversed(array)` 是一个可迭代对象，而不是一个列表。但是，你可以使用以下代码片段将反转的数组转换为列表：

```python
list(reversed(array)) or L[::-1]
```

清单 3.1 包含一个 `while` 循环，其逻辑与上一节中的清单相反：如果 `num` 能被多个数（每个数都严格小于 `num`）整除，则 `num` 不是质数。

##### 清单 3.1：Uppercase1.py

```python
list1 = ['a', 'list', 'of', 'words']
list2 = [s.upper() for s in list1]
list3 = [s for s in list1 if len(s) <=2 ]
list4 = [s for s in list1 if 'w' in s ]
```

print('list1:',list1)
print('list2:',list2)
print('list3:',list3)
print('list4:',list4)

运行清单3.1中的代码，输出如下：

```
list1: ['a', 'list', 'of', 'words']
list2: ['A', 'LIST', 'OF', 'WORDS']
list3: ['a', 'of']
list4: ['words']
```

#### 列表与算术运算

一组数字的最小值是排序后列表的第一个数字。如果反转排序后的列表，第一个数字就是最大值。有几种方法可以反转列表，从以下代码中展示的技术开始：

```
x = [3,1,2,4]
maxList = x.sort()
minList = x.sort(x.reverse())

min1 = min(x)
max1 = max(x)
print(min1)
print(max1)
```

上述代码块的输出如下：

```
1
4
```

第二种（也是更好的）排序列表的方法如下所示：

```
minList = x.sort(reverse=True)
```

第三种排序列表的方法涉及使用`sort()`方法的内置函数版本，如下所示：

```
sorted(x, reverse=True)
```

当你不想修改列表的原始顺序，或者想在单行中组合多个列表操作时，前面的代码片段非常有用。

#### 列表与过滤相关操作

Python允许你过滤列表（也称为列表推导式），如下所示：

```
print(pos)
print(neg)
```

你还可以在过滤器中指定if/else逻辑，如下所示：

```
mylist = [1, -2, 3, -5, 6, -7, 8]
negativeList = [n if n < 0 else 0 for n in mylist]
positiveList = [n if n > 0 else 0 for n in mylist]

print(positiveList)
print(negativeList)
```

上述代码块的输出如下：

```
[1, 3, 6, 8]
[-2, -5, -7]
[1, 0, 3, 0, 6, 0, 8]
[0, -2, 0, -5, 0, -7, 0]
```

#### 数字和字符串列表的排序

清单3.2展示了Python脚本*Sorted1.py*的内容，该脚本用于确定两个列表是否已排序。

##### 清单3.2：*Sorted1.py*

```
list1 = [1,2,3,4,5]
list2 = [2,1,3,4,5]

sort1 = sorted(list1)
sort2 = sorted(list2)

if(list1 == sort1):
    print(list1,'is sorted')
else:
    print(list1,'is not sorted')

if(list2 == sort2):
    print(list2,'is sorted')
else:
    print(list2,'is not sorted')
```

清单3.2初始化了列表`list1`和`list2`，以及基于列表`list1`和`list2`分别排序的列表`sort1`和`sort2`。如果`list1`等于`sort1`，则`list1`已经排序；同样，如果`list2`等于`sort2`，则`list2`已经排序。

清单3.2的输出如下：

```
[1, 2, 3, 4, 5] is sorted
[2, 1, 3, 4, 5] is not sorted
```

请注意，如果你对字符串列表进行排序，输出是区分大小写的，并且大写字母会出现在小写字母之前。这是由于ASCII的排序序列将大写字母（十进制65到91）放在小写字母（十进制97到127）之前。以下示例提供了说明：

```
>>> list1 = ['a', 'A', 'b', 'B', 'Z']
>>> print(sorted(list1))
['A', 'B', 'Z', 'a', 'b']
```

你还可以指定`reverse`选项，以便列表按相反顺序排序：

```
>>> list1 = ['a', 'A', 'b', 'B', 'Z']
>>> print(sorted(list1, reverse=True))
['b', 'a', 'Z', 'B', 'A']
```

你甚至可以根据列表中项目的长度对列表进行排序：

```
>>> list1 = ['a', 'AA', 'bbb', 'BBBBB', 'ZZZZZZZ']
>>> print (sorted(list1, key=len))
['a', 'AA', 'bbb', 'BBBBB', 'ZZZZZZZ']
>>> print(sorted(list1, key=len, reverse=True))
['ZZZZZZZ', 'BBBBB', 'bbb', 'AA', 'a']
```

如果你想在排序操作期间将大写字母视为小写字母，可以指定`str.lower`，如下所示：

```
>>> print(sorted(list1, key=str.lower))
['a', 'AA', 'bbb', 'BBBBB', 'ZZZZZZZ']
```

#### 列表中的表达式

以下结构类似于`for`循环，但没有出现在循环结构末尾的冒号":"字符。考虑以下示例：

```
nums = [1, 2, 3, 4]
cubes = [ n*n*n for n in nums ]

print('nums: ',nums)
print('cubes:',cubes)
```

上述代码块的输出如下：

```
nums:  [1, 2, 3, 4]
cubes: [1, 8, 27, 64]
```

#### 连接单词列表

Python提供了`join()`方法来连接文本字符串，如下所示：

```
>>> parts = ['Is', 'SF', 'In', 'California?']
>>> ' '.join(parts)
'Is SF In California?'
>>> ','.join(parts)
'Is,SF,In,California?'
>>> ''.join(parts) 'IsSFInCalifornia?'
```

有几种方法可以连接一组字符串然后打印结果。以下是最*低效*的方法：

```
print("This" + "is" + "a" + "sentence")
```

以下任一方法更可取：

```
print("%s %s %s %s" % ("This", "is", "a", "sentence"))
print(" ".join(["This","is","a","sentence"]))
```

#### Python中的冒泡排序

前面的章节包含示例，说明了如何使用`sort()`函数对数字列表进行排序。然而，有时你需要在Python中实现不同类型的排序。清单3.3展示了`BubbleSort.py`的内容，说明了如何在Python中实现冒泡排序。

##### 清单3.3：BubbleSort.py

```
list1 = [1, 5, 3, 4]

print("Initial list:",list1)

for i in range(0,len(list1)-1):
    for j in range(i+1,len(list1)):
        if(list1[i] > list1[j]):
            temp = list1[i]
            list1[i] = list1[j]
            list1[j] = temp

print("Sorted list: ",list1)
```

清单3.3的输出如下：

```
Initial list: [1, 5, 3, 4]
Sorted list:  [1, 3, 4, 5]
```

#### Python的range()函数

在本节中，你将了解Python的`range()`函数，你可以使用它来遍历列表，如下所示：

```
>>> for i in range(0,5):
...     print(i)
...
0
1
2
3
4
```

你可以使用`for`循环遍历字符串列表，如下所示：

```
>>> x
['a', 'b', 'c']
>>> for w in x:
...     print(w)
...
a
b
c
```

你可以使用`for`循环遍历字符串列表并提供额外的详细信息，如下所示：

```
>>> x
['a', 'b', 'c']
>>> for w in x:
...     print(len(w), w)
...
1 a
1 b
1 c
```

前面的输出显示了列表`x`中每个单词的长度，后跟单词本身。

#### 统计数字、大写字母和小写字母

清单3.4展示了Python文件`CountCharTypes.py`的内容，该文件统计字符串中数字和字母的出现次数。

##### 清单3.4：Counter1.py

```
str1 = "abc4234AFde"
digitCount = 0
alphaCount = 0
upperCount = 0
lowerCount = 0

for i in range(0,len(str1)):
    char = str1[i]
    if(char.isdigit()):
        #print("this is a digit:",char)
        digitCount += 1
    elif(char.isalpha()):
        #print("this is alphabetic:",char)
        alphaCount  += 1
    if(char.upper() == char):
        upperCount += 1
    else:
        lowerCount += 1

print('Original String: ',str1)
print('Number of digits: ',digitCount)
print('Total alphanumeric:',alphaCount)
print('Upper Case Count: ',upperCount)
print('Lower Case Count: ',lowerCount)
```

清单3.4初始化了与计数器相关的变量，然后是一个循环（循环变量为i），该循环从0迭代到字符串str1的长度。字符串变量char被初始化为字符串str1中索引i处的字母。循环的下一部分使用条件逻辑来确定char是数字还是字母字符；在后一种情况下，代码检查字符是大写还是小写。在所有情况下，相应计数器相关变量的值都会递增。

清单3.4的输出如下：

```
Original String:    abc4234AFde
Number of digits:   4
Total alphanumeric: 7
Upper Case Count:   2
Lower Case Count:   5
```

#### 数组和append()函数

Python确实有数组类型（import array），它非常适合数值计算，并且可以略微节省内存使用。你也可以定义异构数组：

```
a = [10, 'hello', [5, '77']]
```

你可以将新元素附加到列表中的元素：

```
>>> a = [10, 'hello', [5, '77']]
>>> a[2].append('abc')
>>> a
[10, 'hello', [5, '77', 'abc']]
```

你可以将简单变量赋值给列表的元素，如下所示：

```
myList = [ 'a', 'b', 91.1, (2014, 01, 31) ]
x1, x2, x3, x4 = myList
print('x1:',x1)
print('x2:',x2)
print('x3:',x3)
print('x4:',x4)
```

上述代码块的输出如下：

```
x1: a
x2: b
x3: 91,1
x4: (2014, 1, 31)
```

Python的`split()`函数比前面的示例更方便（尤其是在元素数量未知或可变的情况下），你将在下一节看到`split()`函数的示例。

#### 使用列表和split()函数

你可以使用Python的`split()`函数来分割文本字符串中的单词，并将这些单词填充到一个列表中。示例如下：

```
>>> x = "this is a string"
>>> list = x.split()
>>> list
['this', 'is', 'a', 'string']
```

打印文本字符串中单词列表的简单方法如下所示：

```
>>> x = "this is a string"
>>> for w in x.split():
...     print(w)
...
this
is
a
string
```

你可以按如下方式在字符串中搜索一个单词：

```
>>> x = "this is a string"
>>> for w in x.split():
...     if(w == 'this'):
...         print("x contains this")
...
x contains this
...
```

#### 统计列表中的单词

Python提供了`Counter`类，使你能够统计列表中的单词。清单3.5展示了`CountWord2.py`的内容，该程序显示频率最高的前三个单词。

**清单3.5：CountWord2.py**

```
from collections import Counter
mywords = ['a', 'b', 'a', 'b', 'c', 'a', 'd', 'e', 'f', 'b']

word_counts = Counter(mywords)
topThree = word_counts.most_common(3)
print(topThree)
```

清单3.5首先用一组字符初始化变量`mywords`，然后通过将`mywords`作为参数传递给Counter来初始化变量`word_counts`。变量`topThree`是一个数组，包含在`mywords`中出现的三个最常见字符（及其频率）。清单3.5的输出如下：

```
[('a', 3), ('b', 3), ('c', 1)]
```

#### 遍历列表对

Python支持对列表对进行操作，这意味着你可以执行类似向量的操作。以下代码片段将每个列表元素乘以3：

```
>>> list1 = [1, 2, 3]
>>> [3*x for x in list1]
[3, 6, 9]
```

使用以下代码创建一个新列表，其中包含由原始元素和原始元素乘以3组成的元素对：

```
>>> list1 = [1, 2, 3]
>>> [[x, 3*x] for x in list1]
[[1, 3], [2, 6], [3, 9]]
```

使用以下代码计算两个列表中每对数字的乘积：

```
>>> list1 = [1, 2, 3]
>>> list2 = [5, 6, 7]
>>> [a*b for a in list1 for b in list2]
[5, 6, 7, 10, 12, 14, 15, 18, 21]
```

使用以下代码计算两个列表中每对数字的和：

```
>>> list1 = [1, 2, 3]
>>> list2 = [5, 6, 7]
>>> [a+b for a in list1 for b in list2]
[6, 7, 8, 7, 8, 9, 8, 9, 10]
```

使用以下代码计算两个列表的逐元素乘积：

```
>>> [list1[i]*list2[i] for i in range(len(list1))]
[5, 12, 21]
```

#### 其他列表相关函数

Python提供了更多可以与列表一起使用的函数，例如append()、insert()、delete()、pop()和extend()。Python还支持index()、count()、sort()和reverse()函数。以下代码块中说明了这些函数的示例。

定义一个Python列表（注意允许重复项）：

```
>>> a = [1, 2, 3, 2, 4, 2, 5]
```

显示1和2的出现次数：

```
>>> print(a.count(1), a.count(2))
1 3
```

在位置3插入-8：

```
>>> a.insert(3,-8)
>>> a
[1, 2, 3, -8, 2, 4, 2, 5]
```

移除3的出现：

```
>>> a.remove(3)
>>> a
[1, 2, -8, 2, 4, 2, 5]
```

移除1的出现：

```
>>> a.remove(1)
>>> a
[2, -8, 2, 4, 2, 5]
```

向列表追加19：

```
>>> a.append(19)
>>> a
[2, -8, 2, 4, 2, 5, 19]
```

打印19在列表中的索引：

```
>>> a.index(19)
6
```

反转列表：

```
>>> a.reverse()
>>> a
[19, 5, 2, 4, 2, -8, 2]
```

对列表排序：

```
>>> a.sort()
>>> a
[-8, 2, 2, 2, 4, 5, 19]
```

用列表b扩展列表a：

```
>>> b = [100,200,300]
>>> a.extend(b)
>>> a
[-8, 2, 2, 2, 4, 5, 19, 100, 200, 300]
```

移除第一个2的出现：

```
>>> a.pop(2)
2
>>> a
[-8, 2, 2, 4, 5, 19, 100, 200, 300]
```

移除列表的最后一项：

```
>>> a.pop()
300
>>> a
[-8, 2, 2, 4, 5, 19, 100, 200]
```

既然你已经了解了如何使用列表相关操作，下一节将向你展示如何将Python列表用作栈。

#### 将列表用作栈和队列

栈是一种LIFO（“后进先出”）数据结构，具有`push()`和`pop()`函数，分别用于添加和移除元素。栈中最近添加的元素位于顶部位置，因此是第一个可以从栈中移除的元素。

以下代码块说明了如何在Python中创建栈以及从栈中移除和追加项目。创建一个Python列表（我们将用作栈）：

```
>>> s = [1,2,3,4]
```

向栈追加5：

```
>>> s.append(5)
>>> s
[1, 2, 3, 4, 5]
```

从栈中移除最后一个元素：

```
>>> s.pop()
5
>>> s
[1, 2, 3, 4]
```

队列是一种FIFO（“先进先出”）数据结构，具有`insert()`和`pop()`函数，分别用于插入和移除元素。队列中最近添加的元素位于顶部位置，因此是最后一个可以从队列中移除的元素。

以下代码块说明了如何在Python中创建队列以及向队列中插入和追加项目。

创建一个Python列表（我们将用作队列）：

```
>>> q = [1,2,3,4]
```

在队列开头插入5：

```
>>> q.insert(0,5)
>>> q
[5, 1, 2, 3, 4]
```

从队列中移除最后一个元素：

```
>>> q.pop(0)
1
>>> q
[5, 2, 3, 4]
```

前面的代码使用`q.insert(0, 5)`在开头插入，使用`q.pop()`从末尾移除。但是，请记住，在Python中`insert()`操作很慢：在位置0插入需要将底层数组中的所有元素向下复制一个位置。因此，请使用`collections.deque`配合`coll.appendleft()`和`coll.pop()`，其中`coll`是`Collection`类的一个实例。

下一节将向你展示如何在Python中处理向量。

#### 处理向量

向量是一维数值数组，你可以执行基于向量的操作，例如加法、减法和内积。清单3.6展示了`MyVectors.py`的内容，该程序说明了如何执行基于向量的操作。

**清单3.6：MyVectors.py**

```
v1 = [1,2,3]
v2 = [1,2,3]
v3 = [5,5,5]

s1 = [0,0,0]
d1 = [0,0,0]
p1 = 0

print("Initial Vectors")
print('v1:',v1)
print('v2:',v2)
print('v3:',v3)

for i in range(len(v1)):
    d1[i] = v3[i] - v2[i]
    s1[i] = v3[i] + v2[i]
    p1    = v3[i] * v2[i] + p1

print("After operations")
print('d1:',d1)
print('s1:',s1)
print('p1:',p1)
```

清单3.6首先定义了Python中的三个列表，每个列表代表一个向量。列表d1和s1分别表示v2的差和v2的和。数字p1表示v3和v2的“内积”（也称为“点积”）。清单3.6的输出如下：

```
Initial Vectors
v1: [1, 2, 3]
v2: [1, 2, 3]
v3: [5, 5, 5]
After operations
d1: [4, 3, 2]
s1: [6, 7, 8]
p1: 30
```

#### 处理矩阵

二维矩阵是二维数值数组，你可以轻松创建这样的矩阵。例如，以下代码块说明了如何访问二维矩阵中的不同元素：

```
mm = [["a","b","c"],["d","e","f"],["g","h","i"]];
print 'mm:        ',mm
print 'mm[0]:      ',mm[0]
print 'mm[0][1]:',mm[0][1]
```

上述代码块的输出如下：

```
mm:         [['a', 'b', 'c'], ['d', 'e', 'f'], ['g', 'h', 'i']]
mm[0]:      ['a', 'b', 'c']
mm[0][1]: b
```

清单3.7展示了My2DMatrix.py的内容，该程序说明了如何创建和填充两个二维矩阵。

**清单3.7：My2DMatrix.py**

```
rows = 3
cols = 3
my2DMatrix = [[0 for i in range(rows)] for j in range(rows)]
print('Before:',my2DMatrix)

for row in range(rows):
    for col in range(cols):
        my2DMatrix[row][col] = row*row+col*col
print('After: ',my2DMatrix)
```

清单3.7首先初始化变量`rows`和`cols`，然后使用它们创建`rows x cols`矩阵`my2DMatrix`，其初始值为0。清单3.7的下一部分包含一个嵌套循环，该循环将`my2DMatrix`中位置为`(row,col)`的元素初始化为值`row*row+col*col`。清单3.7的最后一行代码打印`my2DArray`的内容。清单3.7的输出如下：

```
Before: [[0, 0, 0], [0, 0, 0], [0, 0, 0]]
After:  [[0, 1, 4], [1, 2, 5], [4, 5, 8]]
```

#### 用于矩阵的NumPy库

NumPy库（你可以通过`pip`安装）有一个矩阵对象，用于在Python中操作矩阵。以下示例说明了NumPy的一些特性。
初始化一个矩阵`m`，然后显示其内容：

```
>>> import numpy as np
>>> m = np.matrix([[1,-2,3],[0,4,5],[7,8,-9]])
>>> m
matrix([[ 1, -2,  3],
        [ 0,  4,  5],
        [ 7,  8, -9]])
```

下一个代码片段返回矩阵`m`的转置：

```
>>> m.T
matrix([[ 1,  0,  7],
        [-2,  4,  8],
        [ 3,  5, -9]])
```

下一个代码片段返回矩阵`m`的逆矩阵（如果存在）：

```
>>> m.I
matrix([[ 0.33043478, -0.02608696,  0.09565217],
        [-0.15217391,  0.13043478,  0.02173913],
        [ 0.12173913,  0.09565217, -0.0173913 ]])
```

下一个代码片段定义一个向量`v`，然后计算乘积`m*v`：

```
>>> v = np.matrix([[2],[3],[4]])
>>> v
matrix([[2],[3],[4]])
```

### 队列

队列是一种先进先出（FIFO）的数据结构。因此，当向一个已满的队列添加新项时，队列中最旧的项会被移除。

在本章前面，你学习了如何使用 Python 列表来模拟队列。然而，Python 中也有一个队列对象。以下代码片段展示了如何在 Python 中使用队列。

```
>>> from collections import deque
>>> q = deque('',maxlen=10)
>>> for i in range(10,20):
...     q.append(i)
...
>>> print(q)
deque([10, 11, 12, 13, 14, 15, 16, 17, 18, 19], maxlen=10)
```

下一节将向你展示如何在 Python 中使用元组。

### 元组（不可变列表）

Python 支持一种称为元组的数据类型，它由逗号分隔的值组成，没有括号（方括号用于列表，圆括号用于数组，花括号用于字典）。你可以在网上找到各种 Python 元组的示例：

https://docs.python.org/3.6/tutorial/datastructures.html#tuples-and-sequences

以下代码块展示了如何在 Python 中创建元组以及如何从现有类型创建新元组。

定义一个 Python 元组 t 如下：

```
>>> t = 1,'a', 2, 'hello',3
>>> t
(1, 'a', 2, 'hello', 3)
```

显示 t 的第一个元素：

```
>>> t[0]
1
```

创建一个包含 10、11 和 t 的元组 v：

```
>>> v = 10,11,t
>>> v
(10, 11, (1, 'a', 2, 'hello', 3))
```

尝试修改 t 的一个元素（它是不可变的）：

```
>>> t[0] = 1000
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

Python 的“去重”功能很有用，因为你可以从集合中移除重复项并获得一个列表，如下所示：

```
>>> lst = list(set(lst))
```

> 在列表上使用 `in` 运算符进行搜索的时间复杂度是 O(n)，而在集合上使用 `in` 运算符的时间复杂度是 O(1)。

下一节将讨论 Python 集合。

### 集合

Python 集合是一个不包含重复元素的无序集合。使用花括号或 `set()` 函数来创建集合。集合对象支持集合论运算，如并集、交集和差集。

> 必须使用 `set()` 函数来创建空集合，因为 `{}` 会创建一个空字典。

以下代码块展示了如何使用 Python 集合。
创建一个元素列表：

```
>>> l = ['a', 'b', 'a', 'c']
```

从前面的列表创建一个集合：

```
>>> s = set(l)
>>> s
set(['a', 'c', 'b'])
```

测试一个元素是否在集合中：

```
>>> 'a' in s
True
>>> 'd' in s
False
>>>
```

从字符串创建一个集合：

```
>>> n = set('abacad')
>>> n
set(['a', 'c', 'b', 'd'])
>>>
```

从 s 中减去 n：

```
>>> s - n
set([])
```

从 n 中减去 s：

```
>>> n - s
set(['d'])
>>>
```

s 和 n 的并集：

```
>>> s | n
set(['a', 'c', 'b', 'd'])
```

s 和 n 的交集：

```
>>> s & n
set(['a', 'c', 'b'])
```

s 和 n 的对称差集：

```
>>> s ^ n
set(['d'])
```

下一节将向你展示如何使用 Python 字典。

### 字典

Python 有一种称为 `dict` 的键/值结构，它是一个哈希表。Python 字典（以及通常的哈希表）可以在常数时间内检索键的值，无论字典中有多少条目（集合也是如此）。你可以将集合本质上看作是 `dict` 实现的键（而不是值）。

`dict` 的内容可以写成一系列 `key:value` 对，如下所示：

```
dict1 = {key1:value1, key2:value2, ... }
```

“空 `dict`”只是一对空的花括号 `{}`。

#### 创建字典

Python 字典（或哈希表）包含在花括号内的冒号分隔的 `key:value` 绑定，如下所示：

```
dict1 = {}
dict1 = {'x' : 1, 'y' : 2}
```

前面的代码片段将 `dict1` 定义为空字典，然后添加了两个 `key:value` 绑定。

#### 显示字典的内容

你可以使用以下代码显示 `dict1` 的内容：

```
>>> dict1 = {'x':1,'y':2}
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

> `dict` 和集合的键/值绑定不一定按照你定义的顺序存储。

Python 字典还提供 `get` 方法来检索键值：

```
>>> dict1.get('x')
1
>>> dict1.get('y')
2
>>> dict1.get('z')
```

如你所见，当引用字典中未定义的键时，Python 的 `get()` 方法返回 `None`（显示为空字符串）而不是错误。你也可以使用字典推导式从表达式创建字典，如下所示：

```
>>> {x: x**3 for x in (1, 2, 3)}
{1: 1, 2: 8, 3: 37}
```

#### 检查字典中的键

你可以轻松地检查 Python 字典中是否存在某个键，如下所示：

```
>>> 'x' in dict1
True
>>> 'z' in dict1
False
```

使用方括号来查找或设置字典中的值。例如，`dict['abc']` 查找与键 `'abc'` 关联的值。你可以使用字符串、数字和元组作为键值，并且可以使用任何类型作为值。

如果你访问 `dict` 中不存在的值，Python 会抛出 `KeyError`。因此，使用 `in` 运算符来检查键是否在 `dict` 中。或者，使用 `dict.get(key)`，它返回值，如果键不存在则返回 `None`。你甚至可以使用表达式 `get(key, not-found-string)` 来指定键未找到时返回的值。

#### 从字典中删除键

启动 Python 解释器并输入以下命令：

```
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

```
MyDict = {'x' : 5, 'y' : 7, 'z' : 13}
for key, value in MyDict.items():
    print(key, value)
```

前面代码块的输出如下：

```
y 7
x 5
z 13
```

#### 从字典中插值数据

`%` 运算符通过名称将 Python 字典中的值替换到字符串中。清单 3.8 包含一个这样的示例。

清单 3.8: InterpolateDict1.py

```
hash = {}
hash['beverage'] = 'coffee'
hash['count'] = 3

# %d for int, %s for string
s = 'Today I drank %(count)d cups of %(beverage)s' % hash
print('s:', s)
```

前面代码块的输出如下：

```
Today I drank 3 cups of coffee
```

#### 字典函数和方法

Python 为字典提供了各种函数和方法，例如 `cmp()`、`len()` 和 `str()`，它们分别用于比较两个字典、返回字典的长度以及显示字典的字符串表示。

你还可以使用函数 `clear()` 来移除所有元素，`copy()` 来返回浅拷贝，`get()` 来检索键的值，`items()` 来显示字典的（键，值）对，`keys()` 来显示字典的键，以及 `values()` 来返回字典的值列表，从而操作 Python 字典的内容。

#### 字典格式化

`%` 运算符通过名称将字典中的值替换到字符串中：

```
#create a dictionary
>>> h = {}
#add a key/value pair
>>> h['item'] = 'beer'
>>> h['count'] = 4
#interpolate using %d for int, %s for string
>>> s = 'I want %(count)d bottles of %(item)s' % h
```

### 有序字典

常规的Python字典以任意顺序遍历键/值对。Python 2.7在`collections`模块中引入了一个新的`OrderedDict`类。`OrderedDict` API提供了与常规字典相同的接口，但会按照键首次插入的顺序来遍历键和值：

```python
>>> from collections import OrderedDict
>>> d = OrderedDict([('first', 1),
...                  ('second', 2),
...                  ('third', 3)])
>>> d.items()
[('first', 1), ('second', 2), ('third', 3)]
```

如果一个新条目覆盖了一个现有条目，其原始插入位置保持不变：

```python
>>> d['second'] = 4
>>> d.items()
[('first', 1), ('second', 4), ('third', 3)]
```

删除一个条目并重新插入它会将其移动到末尾：

```python
>>> del d['second']
>>> d['second'] = 5
>>> d.items()
[('first', 1), ('third', 3), ('second', 5)]
```

### 字典排序

Python使你能够对字典中的条目进行排序。例如，你可以修改上一节中的代码，以按字母顺序显示单词及其对应的词频。

### Python 多值字典

你可以在Python字典中定义条目，使其引用列表或其他类型的Python结构。清单3.9展示了`MultiDictionary1.py`的内容，说明了如何定义更复杂的字典。

##### 清单 3.9: MultiDictionary1.py

```python
from collections import defaultdict

d = {'a' : [1, 2, 3], 'b' : [4, 5]}
print('first:', d)

d = defaultdict(list)
d['a'].append(1)
d['a'].append(2)
d['b'].append(4)
print('second:',d)

d = defaultdict(set)
d['a'].add(1)
d['a'].add(2)
d['b'].add(4)
print('third:',d)
```

清单3.9首先定义了字典d并打印其内容。清单3.9的下一部分指定了一个面向列表的字典，然后修改了键a和b的值。清单3.9的最后一部分指定了一个面向集合的字典，同样修改了键a和b的值。

清单3.9的输出如下：

```
first: {'a': [1, 2, 3], 'b': [4, 5]}
second: defaultdict(<type 'list'>, {'a': [1, 2], 'b': [4]})
third: defaultdict(<type 'set'>, {'a': set([1, 2]), 'b': set([4])})
```

下一节将讨论本章前面部分未涉及的其他Python序列类型。

### Python中的其他序列类型

Python支持7种序列类型：str、unicode、list、tuple、bytearray、buffer和xrange。

你可以使用`enumerate()`函数遍历序列，同时获取位置索引和对应的值。

```python
>>> for i, v in enumerate(['x', 'y', 'z']):
...     print(i, v)
...
0 x
1 y
2 z
```

Bytearray对象通过内置函数`bytearray()`创建。虽然buffer对象不被Python语法直接支持，但你可以通过内置的`buffer()`函数创建它们。

xrange类型的对象通过`xrange()`函数创建。xrange对象类似于buffer，因为没有特定的语法来创建它们。此外，xrange对象不支持切片、连接或重复等操作。

至此，你已经看到了本书剩余章节中将遇到的所有Python类型，因此有必要讨论可变类型和不可变类型，这是下一节的主题。

### Python中的可变类型和不可变类型

Python将其数据表示为对象。其中一些对象（如列表和字典）是可变的，这意味着你可以更改它们的内容而不改变它们的身份。像整数、浮点数、字符串和元组这样的对象则不能被更改。需要理解的关键点是更改值与为对象赋新值之间的区别；你不能更改一个字符串，但可以为其赋一个不同的值。可以通过检查对象的id值来验证这一细节，如清单3.10所示。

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

清单3.10的输出如下：

```
id #1: 4297972672
first char: a
Cannot perform reassignment
id #2: 4299809336
id #3: 4299777872
```

因此，如果一个Python类型的值不能被更改（即使可以为该类型赋一个新值），那么它就是不可变的；否则，它就是可变的。Python的不可变对象类型包括bytes、complex、float、int、str或tuple。然而，字典、列表和集合是可变的。哈希表中的键必须是不可变类型。

由于字符串在Python中是不可变的，你不能在给定文本字符串的“中间”插入一个字符串，除非你使用连接来构造第二个字符串。例如，假设你有字符串：

```
"this is a string"
```

而你想创建以下字符串：

```
"this is a longer string"
```

以下Python代码块说明了如何执行此任务：

```python
text1 = "this is a string"
text2 = text1[0:10] + "longer" + text1[9:]
print('text1:',text1)
print('text2:',text2)
```

上述代码块的输出如下：

```
text1: this is a string
text2: this is a longer string
```

### type() 函数

`type()`原语返回任何对象的类型，包括Python原语、函数和用户定义的对象。以下代码示例显示了一个整数和一个字符串的类型：

```python
var1 = 123
var2 = 456.78
print("type var1: ",type(var1))
print("type var2: ",type(var2))
```

上述代码块的输出如下：

```
type var1:  <type 'int'>
type var2:  <type 'float'>
```

### 使用 Bard

本节提供了几个由Bard生成的Python代码示例的预览。关于生成式AI、Gemini和Bard的更全面描述可在第5章中找到。此外，第6章专门介绍由Bard生成的Python代码示例。

你将在后续部分看到的三个Python代码示例如下：

-   统计数字、大写字母和小写字母
-   队列
-   栈

#### 统计数字、大写字母和小写字母

本节中Bard生成的代码示例基于以下给Bard的提示：

> 请生成Python代码，用于统计随机生成的字符串中数字、大写字母和小写字母的数量，并提供Python代码的解释。

清单3.11展示了`bard_count_types.py`的内容，该文件统计了随机生成的字符串中数字、大写字母和小写字母的出现次数。

清单3.11（以及本章和第4、6章中的后续示例）的内容是“原样”呈现的：内容和布局就是你在Bard中看到的样子。

##### 清单 3.11: bard_count_types.py

```python
import random
import string

def generate_random_string(length):
    """
    Generates a random string of specified length.

    Args:
        length: The length of the string to generate.

    Returns:
        A random string of the specified length.
    """
    letters = string.ascii_letters + string.digits
    return ''.join(random.choice(letters) for _ in range(length))

def count_digits_uppercase_lowercase(text):
    """
    Counts the number of digits, uppercase letters, and lowercase letters in a string.

    Args:
        text: The string to analyze.

    Returns:
        A dictionary containing the counts of digits, uppercase letters, and lowercase letters.
    """
    digit_count = 0
    uppercase_count = 0
    lowercase_count = 0
    for char in text:
        if char.isdigit():
            digit_count += 1
        elif char.isupper():
            uppercase_count += 1
        elif char.islower():
            lowercase_count += 1
    return {
        "digits": digit_count,
        "uppercase": uppercase_count,
        "lowercase": lowercase_count
    }

# Generate a random string
random_string = generate_random_string(10)
```

#### 统计数字、大写字母和小写字母
counts = count_digits_uppercase_lowercase(random_string)

# 打印结果
print("随机字符串:", random_string)
print("数字:", counts["digits"])
print("大写字母:", counts["uppercase"])
print("小写字母:", counts["lowercase"])

"""
说明：
    导入库：
        random 库用于生成随机字符。
        string 库提供对预定义字符集（如字母数字字符）的访问。

    函数：
        generate_random_string：
            此函数接受一个长度作为输入，并生成该长度的随机字符串。
            它使用 string.ascii_letters 和 string.digits 来获取所有大写、小写字母和数字。
            然后，它使用循环和 random.choice 随机选择字符，并将它们连接成一个字符串。
        count_digits_uppercase_lowercase：
            此函数接受一个文本作为输入，并返回一个包含数字、大写和小写字母计数的字典。
            它使用三个初始化为 0 的计数器：digit_count、uppercase_count 和 lowercase_count。
            它遍历文本字符串中的每个字符。
            对于每个字符，它使用 char.isdigit()、char.isupper() 和 char.islower() 方法来检查其类型并增加相应的计数器。
            最后，它返回一个包含每种字符类型计数的字典。

    代码执行：
        使用长度 10 调用 generate_random_string 以创建一个随机字符串。
        使用生成的字符串调用 count_digits_uppercase_lowercase 来计算字符。
        最后，打印结果，包括原始字符串和每种字符类型的计数。
Bard 可能会显示不准确的信息，包括关于人员的信息，因此请仔细核对其回复。"""

运行清单 3.11 中的代码，你将看到与以下输出类似的输出（具体取决于特定的字符串）：

随机字符串: fM7albOKmS
数字: 1
大写字母: 4
小写字母: 5

#### Bard 用于队列的 Python 代码

本节中 Bard 生成的代码示例基于以下提示：

> 请生成一个涉及随机数字集合的 Python 队列代码，并附上 Python 代码的解释。

清单 3.12 展示了 `bard_queue.py` 的内容，其中包含队列数据结构的 Python 代码。

##### 清单 3.12: bard_queue.py

```python
import random

class RandomNumberQueue:
    def __init__(self, max_size):
        self.queue = []
        self.max_size = max_size

    def enqueue(self, number):
        if len(self.queue) >= self.max_size:
            raise OverflowError("Queue is full!")
        self.queue.append(number)

    def dequeue(self):
        if len(self.queue) == 0:
            raise ValueError("Queue is empty!")
        return self.queue.pop(0)

    def is_empty(self):
        return len(self.queue) == 0

    def size(self):
        return len(self.queue)

    def generate_random_numbers(self, n):
        for _ in range(n):
            self.enqueue(random.randint(1, 100))

    def __str__(self):
        return str(self.queue)

# Example usage
queue = RandomNumberQueue(5)

# Generate 3 random numbers and enqueue them
queue.generate_random_numbers(3)

print("Queue after enqueue:", queue)

# Dequeue one element and check if the queue is empty
dequeued_element = queue.dequeue()
print("Queue is empty:", queue.is_empty())

print("Queue after dequeue:", queue)
print("Queue size:", queue.size())
```

"""
说明：
    RandomNumberQueue 类：
        此类定义了一个队列数据结构，可以
        存储一组随机数字。
        __init__ 方法使用指定的最大大小初始化队列。
        enqueue 方法将元素添加到队列的末尾，
        并检查是否溢出。
        dequeue 方法从队列的前端移除并返回元素，
        并检查是否下溢。
        is_empty 方法在队列为空时返回 True，
        否则返回 False。
        size 方法返回队列中的元素数量。
        generate_random_numbers 方法将指定数量的
        随机整数入队到队列中。
        __str__ 方法返回队列的字符串表示。

    示例用法：
        此代码创建了一个最大大小为 5 的
        RandomNumberQueue 类实例。
        然后，它生成 3 个随机数并将它们入队到队列中。
        脚本出队一个元素并检查队列是否为空，
        演示了出队和 is_empty 方法。
        最后，它打印队列的剩余内容并检查其大小。

Bard 可能会显示不准确的信息，包括关于人员的信息，
因此请仔细核对其回复。
"""

运行清单 3.12 中的代码，你将看到与以下输出类似的输出（具体取决于随机生成的数字）：

```
Queue after enqueue: [1, 39, 28]
Dequeued element: 1
Queue is empty: False
Queue after dequeue: [39, 28]
Queue size: 2
```

#### Bard 用于栈的 Python 代码

本节中 Bard 生成的代码示例基于以下针对 Bard 的提示：

> 请生成一个涉及随机数字集合的 Python 栈代码，并附上 Python 代码的解释。

清单 3.13 展示了 `bard_stack.py` 的内容，其中包含栈数据结构的 Python 代码。

##### 清单 3.13: bard_stack.py

```python
import random

class RandomNumberStack:
    def __init__(self, size):
        self.stack = []
        self.size = size

    def push(self, number):
        if len(self.stack) >= self.size:
            raise OverflowError("Stack is full!")
        self.stack.append(number)

    def pop(self):
        if len(self.stack) == 0:
            raise ValueError("Stack is empty!")
        return self.stack.pop()

    def peek(self):
        if len(self.stack) == 0:
            raise ValueError("Stack is empty!")
        return self.stack[-1]

    def is_empty(self):
        return len(self.stack) == 0

    #def size(self):
    def stack_size(self):
        return len(self.stack)

    def generate_random_numbers(self, n):
        for _ in range(n):
            self.push(random.randint(1, 100))

    def __str__(self):
        return str(self.stack)

# Example usage
stack = RandomNumberStack(5)

# Generate 3 random numbers and push them to the stack
stack.generate_random_numbers(3)
print("Stack after pushing:", stack)

# Pop and peek at the top element
popped_element = stack.pop()
peeked_element = stack.peek()

print("Popped element:", popped_element)
print("Peeked element:", peeked_element)

print("Stack after popping:", stack)
print("Is stack empty:", stack.is_empty())
#print("Stack size:", stack.size())
print("Stack size:", stack.stack_size())
```

"""
说明：
    RandomNumberStack 类：
        此类定义了一个栈数据结构，可以
        存储一组随机数字。
        __init__ 方法使用指定的大小初始化栈。
        push 方法将元素添加到栈顶，
        并检查是否溢出。
        pop 方法从栈顶移除并返回元素，
        并检查是否下溢。
        peek 方法返回栈顶的元素，
        而不移除它。
        is_empty 方法在栈为空时返回 True，
        否则返回 False。
        size 方法返回栈中的元素数量。
        generate_random_numbers 方法将指定数量的
        随机整数压入栈中。
        __str__ 方法返回栈的字符串表示。

    示例用法：
        此代码创建了一个大小为 5 的
        RandomNumberStack 类实例。
        然后，它生成 3 个随机数并将它们压入栈中。
        脚本弹出一个元素并查看栈顶元素，
        演示了弹出和查看方法。
        最后，它打印栈的剩余内容，检查是否为空，
        并检查其大小。
"""

运行清单 3.13 中的代码，你将看到与以下输出类似的输出（具体取决于随机生成的数字）：

```
Stack after pushing: [34, 30, 70]
Popped element: 70
```

窥视的元素：30
弹出后的栈：[34, 30]
栈是否为空：False
栈大小：2

### 总结

本章向你展示了如何使用各种 Python 数据结构。具体来说，你学习了元组、集合和字典。接着，你学习了如何使用列表以及如何使用列表相关操作来提取子列表。此外，你还学习了如何使用 Bard 来编写 Python 代码。

## 第 4 章

### NUMPY 和 PANDAS 简介

本章前半部分首先介绍了 Python 的 NumPy 包，然后快速介绍了 Pandas 及其一些有用的功能。Python 的 Pandas 包提供了一套丰富而强大的 API，用于管理数据集。这些 API 对于涉及动态“切片和切块”数据集子集的机器学习和深度学习任务非常有用。

第一部分包含 NumPy 中数组操作的示例，并对比了列表和数组的一些相同 API。此外，你将看到计算数组中元素的指数相关值（如平方和立方）是多么容易。

第二部分介绍了子范围，这在机器学习任务中提取数据集部分时非常有用（且经常使用）。你将看到处理向量和数组的负（−1）子范围的代码示例，因为它们对向量的解释方式与对数组的解释方式不同。

本章第三部分深入探讨了其他 NumPy 方法，包括 `reshape()` 方法，该方法在处理图像文件时极其有用（且非常常见）：一些 TensorFlow API 需要将 (R, G, B) 值的二维数组转换为相应的一维向量。

本章第四部分简要介绍了 Pandas 及其一些有用的功能。本节包含代码示例，展示了数据框的一些优秀特性，并简要讨论了序列，这是 Pandas 的两个主要特性。本章第二部分讨论了你可以创建的各种类型的数据框，例如数值型和布尔型数据框。此外，你将看到使用 NumPy 函数和随机数创建数据框的示例。

本章第五节向你展示了如何使用各种操作来操作数据框的内容。具体来说，你将看到代码示例，展示了如何从 CSV 文件、Excel 电子表格和从 URL 检索的数据创建 Pandas 数据框。最后，本章概述了你可以使用 Pandas API 执行的重要数据清理任务。

### 什么是 NUMPY？

NumPy 是一个 Python 模块，包含许多有用的方法，可以提高代码的性能。NumPy 为 Python 中的科学计算提供了核心库，具有高性能的多维数组和良好的向量化数学函数，以及对线性代数和随机数的支持。

NumPy 以 MATLAB 为模型，支持列表、数组等。NumPy 比 MATLAB 更易于使用，并且在 TensorFlow 代码以及 Python 代码中都很常见。

#### 有用的 NUMPY 特性

NumPy 包包含 `ndarray` 对象，该对象封装了同构数据类型的多维数组。许多 `ndarray` 操作在编译代码中执行以提高性能。

请记住 NumPy 数组和标准 Python 序列之间的以下重要区别：

- NumPy 数组具有固定大小，而 Python 列表可以动态扩展。每当你修改 `ndarray` 的大小时，都会创建一个新数组，并删除原始数组。
- NumPy 数组是同构的，这意味着 NumPy 数组中的元素必须具有相同的数据类型。除了对象 NumPy 数组外，任何其他数据类型的 NumPy 数组中的元素在内存中必须具有相同的大小。
- NumPy 数组支持对大量数据执行各种类型操作的更高效执行（并且需要更少的代码）。
- 许多基于 Python 的科学包依赖于 NumPy 数组，并且对 NumPy 数组的了解变得越来越重要。

既然你对 NumPy 有了大致的了解，让我们深入探讨一些示例，说明如何使用 NumPy 数组，这是下一节的主题。

### 什么是 NUMPY 数组？

`array` 是一组连续的内存位置，用于存储数据。数组中的每个项目称为 `element`。数组中的元素数量称为数组的 `dimension`。典型的数组声明如下所示：

```
arr1 = np.array([1,2,3,4,5])
```

前面的代码片段将 `arr1` 声明为一个包含五个元素的数组，你可以通过 `arr1[0]` 到 `arr1[4]` 来访问它们。请注意，第一个元素的索引值为 0，第二个元素的索引值为 1，依此类推。因此，如果你声明一个包含 100 个元素的数组，那么第 100 个元素的索引值为 99。

注意 NumPy 数组中的第一个位置的索引为 0。

NumPy 将数组视为向量：数学运算是逐元素执行的。请记住以下区别：“加倍”一个数组会将每个元素乘以 2，而“加倍”一个列表会将列表附加到自身。

清单 4.1 显示了 `nparray1.py` 的内容，该文件说明了 NumPy 数组上的一些操作。

##### 清单 4.1：nparray1.py

```
import numpy as np

list1 = [1,2,3,4,5]
print(list1)

arr1 = np.array([1,2,3,4,5])
print(arr1)

list2 = [(1,2,3),(4,5,6)]
print(list2)

arr2 = np.array([(1,2,3),(4,5,6)])
print(arr2)
```

清单 4.1 定义了变量 `list1` 和 `list2`（它们是 Python 列表），以及变量 `arr1` 和 `arr2`（它们是数组），并打印它们的值。启动清单 4.1 的输出如下：

```
[1, 2, 3, 4, 5]
[1 2 3 4 5]
[(1, 2, 3), (4, 5, 6)]
[[1 2 3]
 [4 5 6]]
```

如你所见，Python 列表和数组很容易定义。现在我们准备看看列表和数组的一些循环操作。

### 使用循环

清单 4.2 显示了 `loop1.py` 的内容，该文件说明了如何遍历 NumPy 数组和 Python 列表的元素。

##### 清单 4.2：loop1.py

```
import numpy as np

list = [1,2,3]
arr1 = np.array([1,2,3])

for e in list:
    print(e)

for e in arr1:
    print(e)

list1 = [1,2,3,4,5]
```

清单 4.2 初始化了变量 `list`（这是一个 Python 列表）和变量 `arr1`（这是一个 NumPy 数组）。清单 4.2 的下一部分包含两个循环，每个循环都遍历 `list` 和 `arr1` 中的元素。如你所见，两个循环的语法是相同的。启动清单 4.2 的输出如下：

```
1
2
3
1
2
3
```

### 向数组追加元素 (1)

清单 4.3 显示了 `append1.py` 的内容，该文件说明了如何向 NumPy 数组和 Python 列表追加元素。

##### 清单 4.3：append1.py

```
import numpy as np

arr1 = np.array([1,2,3])

# these do not work:
#arr1.append(4)
#arr1 = arr1 + [5]

arr1 = np.append(arr1,4)
arr1 = np.append(arr1,[5])

for e in arr1:
    print(e)

arr2 = arr1 + arr1

for e in arr2:
    print(e)
```

清单 4.3 初始化了变量 `list`（这是一个 Python 列表）和变量 `arr1`（这是一个 NumPy 数组）。启动清单 4.3 的输出如下：

```
1
2
3
4
5
2
4
6
8
10
```

### 向数组追加元素 (2)

清单 4.4 显示了 `append2.py` 的内容，该文件说明了如何向 NumPy 数组和 Python 列表追加元素。

##### 清单 4.4：append2.py

```
import numpy as np

arr1 = np.array([1,2,3])
arr1 = np.append(arr1,4)

for e in arr1:
    print(e)

arr1 = np.array([1,2,3])
arr1 = np.append(arr1,4)

arr2 = arr1 + arr1

for e in arr2:
    print(e)
```

清单 4.4 初始化了变量 `arr1`，这是一个 NumPy 数组。请注意，NumPy 数组没有“append”方法：此方法通过 NumPy 本身提供。Python 列表和 NumPy 数组之间的另一个重要区别是“+”运算符*连接* Python 列表，而此运算符*加倍* NumPy 数组中的元素。启动清单 4.4 的输出如下：

```
1
2
3
4
2
4
6
8
```

### 乘以列表和数组

清单 4.5 显示了 `multiply1.py` 的内容，该文件说明了如何乘以 Python 列表和 NumPy 数组中的元素。

### 代码清单 4.5：multiply1.py

```python
import numpy as np

list1 = [1,2,3]
arr1  = np.array([1,2,3])
print('list:  ',list1)
print('arr1:  ',arr1)
print('2*list:',2*list1)
print('2*arr1:',2*arr1)
```

代码清单 4.5 包含一个名为 `list1` 的 Python 列表和一个名为 `arr1` 的 NumPy 数组。`print()` 语句显示了 `list1` 和 `arr1` 的内容，以及将 `list1` 和 `arr1` 加倍的结果。回想一下，将一个 Python 列表“加倍”与将一个 Python 数组加倍是不同的，你可以从运行代码清单 4.5 的输出中看到这一点：

```
('list:  ', [1, 2, 3])
('arr1:  ', array([1, 2, 3]))
('2*list:', [1, 2, 3, 1, 2, 3])
('2*arr1:', array([2, 4, 6]))
```

### 将列表中的元素加倍

代码清单 4.6 展示了 `double_list1.py` 的内容，该文件说明了如何将 Python 列表中的元素加倍。

### 代码清单 4.6：double_list1.py

```python
import numpy as np

list1 = [1,2,3]
list2 = []

for e in list1:
    list2.append(2*e)

print('list1:',list1)
print('list2:',list2)
```

代码清单 4.6 包含一个名为 `list1` 的 Python 列表和一个名为 `list2` 的空 NumPy 列表。接下来的代码片段遍历 `list1` 的元素，并将它们附加到变量 `list2`。一对 `print()` 语句显示了 `list1` 和 `list2` 的内容，以向你展示它们是相同的。运行代码清单 4.6 的输出如下：

```
('list1:', [1, 2, 3])
('list2:', [2, 4, 6])
```

### 列表与指数

代码清单 4.7 展示了 `exponent_list1.py` 的内容，该文件说明了如何计算 Python 列表中元素的指数。

### 代码清单 4.7：exponent_list1.py

```python
import numpy as np

list1 = [1,2,3]
list2 = []

for e in list1:
    list2.append(e*e) # e*e = squared

print('list1:',list1)
print('list2:',list2)
```

代码清单 4.7 包含一个名为 `list1` 的 Python 列表和一个名为 `list2` 的空 NumPy 列表。接下来的代码片段遍历 `list1` 的元素，并将每个元素的平方附加到变量 `list2`。一对 `print()` 语句显示了 `list1` 和 `list2` 的内容。运行代码清单 4.7 的输出如下：

```
('list1:', [1, 2, 3])
('list2:', [1, 4, 9])
```

### 数组与指数

代码清单 4.8 展示了 `exponent_array1.py` 的内容，该文件说明了如何计算 NumPy 数组中元素的指数。

### 代码清单 4.8：exponent_array1.py

```python
import numpy as np

arr1 = np.array([1,2,3])
arr2 = arr1**2
arr3 = arr1**3

print('arr1:',arr1)
print('arr2:',arr2)
print('arr3:',arr3)
```

代码清单 4.8 包含一个名为 `arr1` 的 NumPy 数组，后面是两个名为 `arr2` 和 `arr3` 的 NumPy 数组。注意 `arr2` 是以一种紧凑的方式初始化的，其值为 `arr1` 中元素的平方，随后数组 `arr3` 被初始化为 `arr1` 中元素的立方。三个 `print()` 语句显示了 `arr1`、`arr2` 和 `arr3` 的内容。运行代码清单 4.8 的输出如下：

```
('arr1:', array([1, 2, 3]))
('arr2:', array([1, 4, 9]))
('arr3:', array([ 1, 8, 27]))
```

### 数学运算与数组

代码清单 4.9 展示了 `mathops_array1.py` 的内容，该文件说明了如何计算 NumPy 数组中元素的指数。

### 代码清单 4.9：mathops_array1.py

```python
import numpy as np

arr1 = np.array([1,2,3])
sqrt = np.sqrt(arr1)
log1 = np.log(arr1)
exp1 = np.exp(arr1)

print('sqrt:',sqrt)
print('log1:',log1)
print('exp1:',exp1)
```

代码清单 4.9 包含一个名为 `arr1` 的数组，后面是三个名为 `sqrt`、`log1` 和 `exp1` 的数组，它们分别被初始化为 `arr1` 中元素的平方根、对数和指数值。三个 `print()` 语句显示了 `sqrt`、`log1` 和 `exp1` 的内容。运行代码清单 4.9 的输出如下：

```
('sqrt:', array([1.        , 1.41421356, 1.73205081]))
('log1:', array([0.        , 0.69314718, 1.09861229]))
('exp1:', array([2.71828183, 7.3890561 , 20.08553692]))
```

### 使用向量中的“-1”子范围

代码清单 4.10 展示了 `npsubarray2.py` 的内容，该文件说明了如何计算 NumPy 数组中元素的指数。

### 代码清单 4.10：npsubarray2.py

```python
import numpy as np

# -1 => "all except the last element in ..." (row or col)

arr1  = np.array([1,2,3,4,5])
print('arr1:',arr1)
print('arr1[0:-1]:',arr1[0:-1])
print('arr1[1:-1]:',arr1[1:-1])
print('arr1[::-1]:', arr1[::-1]) # reverse!
```

代码清单 4.10 包含一个名为 `arr1` 的数组，后面是四个 `print()` 语句，每个语句显示 `arr1` 中一个不同的值子范围。运行代码清单 4.10 的输出如下：

```
('arr1:',        array([1, 2, 3, 4, 5]))
('arr1[0:-1]:', array([1, 2, 3, 4]))
('arr1[1:-1]:', array([2, 3, 4]))
('arr1[::-1]:', array([5, 4, 3, 2, 1]))
```

### 使用数组中的“-1”子范围

代码清单 4.11 展示了 `np2darray2.py` 的内容，该文件说明了如何计算 NumPy 数组中元素的指数。

### 代码清单 4.11：np2darray2.py

```python
import numpy as np

# -1 => "the last element in ..." (row or col)

arr1 = np.array([(1,2,3),(4,5,6),(7,8,9),(10,11,12)])
print('arr1:', arr1)
print('arr1[-1,:]:', arr1[-1,:])
print('arr1[:,-1]:', arr1[:,-1])
print('arr1[-1:,-1]:',arr1[-1:,-1])
```

代码清单 4.11 包含一个名为 `arr1` 的数组，后面是四个 `print()` 语句，每个语句显示 `arr1` 中一个不同的值子范围。运行代码清单 4.11 的输出如下：

```
('arr1:', array([[1, 2, 3],
               [4, 5, 6],
               [7, 8, 9],
               [10, 11, 12]]))
('arr1[-1,:]:', array([10, 11, 12]))
('arr1[:,-1]:', array([3, 6, 9, 12]))
('arr1[-1:,-1]:', array([12]))
```

### 其他有用的 NumPy 方法

除了你在本节之前的代码示例中看到的 NumPy 方法外，以下（通常是直观命名的）方法也非常有用。

-   方法 `np.zeros()` 用 0 值初始化一个数组。
-   方法 `np.ones()` 用 1 值初始化一个数组。
-   方法 `np.empty()` 用 0 值初始化一个数组。
-   方法 `np.arange()` 提供一个数字范围。
-   方法 `np.shape()` 显示对象的形状。
-   方法 `np.reshape()` <= 非常有用！
-   方法 `np.linspace()` <= 在回归中很有用
-   方法 `np.mean()` 计算一组数字的平均值。
-   方法 `np.std()` 计算一组数字的标准差。

虽然 `np.zeros()` 和 `np.empty()` 都用 0 初始化一个二维数组，但 `np.zeros()` 所需的执行时间更少。你也可以使用 `np.full(size, 0)`，但这个方法是这三种方法中最慢的。

`reshape()` 和 `linspace()` 方法分别用于改变数组的维度和生成数值列表。`reshape()` 方法经常出现在 TensorFlow 代码中，而 `linspace()` 方法对于在线性回归中生成一组数字很有用。

`mean()` 和 `std()` 方法对于计算一组数字的平均值和标准差很有用。例如，你可以使用这两个方法来调整高斯分布中的值，使其平均值为 0，标准差为 1。这个过程被称为*标准化*高斯分布。

### 数组与向量运算

代码清单 4.12 展示了 `array_vector.py` 的内容，该文件说明了如何对 NumPy 数组中的元素执行向量运算。

### 代码清单 4.12：array_vector.py

```python
import numpy as np

a = np.array([[1,2], [3, 4]])
b = np.array([[5,6], [7,8]])

print('a:        ', a)
print('b:        ', b)
print('a + b:    ', a+b)
print('a - b:    ', a-b)
print('a * b:    ', a*b)
print('a / b:    ', a/b)
print('b / a:    ', b/a)
print('a.dot(b):', a.dot(b))
```

代码清单 4.12 包含两个名为 `a` 和 `b` 的数组，后面是八个 `print()` 语句，每个语句显示对数组 `a` 和 `b` “应用”不同算术运算的结果。运行代码清单 4.12 的输出如下：

```
('a       :  ', array([[1, 2], [3, 4]]))
('b       :  ', array([[5, 6], [7, 8]]))
('a + b:    ', array([[ 6,  8], [10, 12]]))
('a - b:    ', array([[-4, -4], [-4, -4]]))
('a * b:    ', array([[ 5, 12], [21, 32]]))
('a / b:    ', array([[0, 0], [0, 0]]))
('b / a:    ', array([[5, 3], [2, 2]]))
('a.dot(b):', array([[19, 22], [43, 50]]))
```

### NUMPY与点积（1）

清单4.13展示了`dotproduct1.py`的内容，该文件演示了如何对NumPy数组中的元素执行点积运算。

**清单4.13：dotproduct1.py**

```python
import numpy as np

a = np.array([1,2])
b = np.array([2,3])

dot2 = 0
for e,f in zip(a,b):
    dot2 += e*f

print('a:    ',a)
print('b:    ',b)
print('a*b:  ',a*b)
print('dot1:',a.dot(b))
print('dot2:',dot2)
```

清单4.13包含两个名为`a`和`b`的数组，随后是一个简单的循环，用于计算`a`和`b`的点积。接下来的部分包含五个`print()`语句，用于显示`a`和`b`的内容，以及以三种不同方式计算的内积。启动清单4.13的输出如下：

```
('a:    ', array([1, 2]))
('b:    ', array([2, 3]))
('a*b:  ', array([2, 6]))
('dot1:', 8)
('dot2:', 8)
```

### NUMPY与点积（2）

NumPy数组支持一个“dot”方法，用于计算数字数组的内积，该方法使用与计算一对向量内积相同的公式。清单4.14展示了`dotproduct2.py`的内容，该文件演示了如何计算两个NumPy数组的点积。

**清单4.14：dotproduct2.py**

```python
import numpy as np

a = np.array([1,2])
b = np.array([2,3])

print('a:            ',a)
print('b:            ',b)
print('a.dot(b):     ',a.dot(b))
print('b.dot(a):     ',b.dot(a))
print('np.dot(a,b):',np.dot(a,b))
print('np.dot(b,a):',np.dot(b,a))
```

清单4.14包含两个名为a和b的数组，随后是六个`print()`语句，用于显示a和b的内容，以及以三种不同方式计算的内积。启动清单4.14的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([2, 3]))
('a.dot(b) :     ', 8)
('b.dot(a) :     ', 8)
('np.dot(a,b) :', 8)
('np.dot(b,a) :', 8)
```

### NUMPY与向量的“范数”

向量（或数字数组）的“范数”是向量的长度，即向量与其自身的点积的平方根。NumPy还提供了“sum”和“square”函数，可用于计算向量的范数。

清单4.15展示了`array_norm.py`的内容，该文件演示了如何计算NumPy数字数组的大小（“范数”）。

**清单4.15：array_norm.py**

```python
import numpy as np

a = np.array([2,3])
asquare = np.square(a)
asqsum  = np.sum(np.square(a))
anorm1  = np.sqrt(np.sum(a*a))
anorm2  = np.sqrt(np.sum(np.square(a)))
anorm3  = np.linalg.norm(a)

print('a:        ',a)
print('asquare:',asquare)
print('asqsum:  ',asqsum)
print('anorm1:  ',anorm1)
print('anorm2:  ',anorm2)
print('anorm3:  ',anorm3)
```

清单4.15包含一个初始数组a，随后是数组`asquare`和数值`asqsum`、`anorm1`、`anorm2`和`anorm3`。数组`asquare`包含数组a中元素的平方，数值`asqsum`包含数组`asquare`中元素的和。

接下来，数值`anorm1`等于`a`中元素平方和的平方根。数值`anorm2`与`anorm1`相同，但计算方式略有不同。最后，数值`anorm3`等于`anorm2`，但如你所见，`anorm3`是通过单个NumPy方法计算的，而`anorm2`需要一系列NumPy方法。

清单4.15的最后一部分由六个`print()`语句组成，每个语句显示计算出的值。启动清单4.15的输出如下：

```
('a:        ', array([2, 3]))
('asquare:', array([4, 9]))
('asqsum: ', 13)
('anorm1: ', 3.605551275463989)
('anorm2: ', 3.605551275463989)
('anorm3: ', 3.605551275463989)
```

### NUMPY与其他运算

NumPy提供“*”运算符，用于将两个向量的分量相乘以生成第三个向量，其分量是初始一对向量对应分量的乘积。此运算称为哈达玛积，以一位著名数学家的名字命名。然后，如果你将第三个向量的分量相加，其和等于初始一对向量的内积。

清单4.16展示了`otherops.py`的内容，该文件演示了如何对NumPy数组执行其他运算。

**清单4.16：otherops.py**

```python
import numpy as np

a = np.array([1,2])
b = np.array([3,4])

print('a:        ',a)
print('b:        ',b)
print('a*b:      ',a*b)
print('np.sum(a*b): ',np.sum(a*b))
print('(a*b.sum()): ',(a*b).sum())
```

清单4.16包含两个名为`a`和`b`的数组，随后是五个`print()`语句，用于显示`a`和`b`的内容、它们的哈达玛积，以及以两种不同方式计算的内积。启动清单4.16的输出如下：

```
('a:        ', array([1, 2]))
('b:        ', array([3, 4]))
('a*b:      ', array([3, 8]))
('np.sum(a*b): ', 11)
('(a*b.sum()): ', 11)
```

### NUMPY与reshape()方法

NumPy数组支持`reshape()`方法，该方法使你能够重构数字数组的维度。通常，如果一个NumPy数组包含m个元素，其中m是正整数，那么该数组可以重构为m1 x m2数组，其中m1和m2是正整数，且m1*m2 = m。

清单4.17展示了`numpy_reshape.py`的内容，该文件演示了如何在NumPy数组上使用`reshape()`方法。

**清单4.17：numpy_reshape.py**

```python
import numpy as np

x = np.array([[2, 3], [4, 5], [6, 7]])
print(x.shape) # (3, 2)

x = x.reshape((2, 3))
print(x.shape) # (2, 3)
print('x1:',x)

x = x.reshape((-1))
print(x.shape) # (6,)
print('x2:',x)

x = x.reshape((6, -1))
print(x.shape) # (6, 1)
print('x3:',x)

x = x.reshape((-1, 6))
print(x.shape) # (1, 6)
print('x4:',x)
```

清单4.17包含一个名为x的数组，其维度为3x2，随后是一系列`reshape()`方法的调用，用于重构x的内容。第一次调用`reshape()`方法将x的形状从3x2更改为2x3。第二次调用将x的形状从2x3更改为6x1。第三次调用将x的形状从1x6更改为6x1。最后一次调用将x的形状从6x1再次更改为1x6。

每次调用`reshape()`方法后都跟着一个`print()`语句，以便你可以看到调用的效果。启动清单4.17的输出如下：

```
(3, 2)
(2, 3)
('x1:', array([[2, 3, 4],
       [5, 6, 7]]))
(6,)
('x2:', array([2, 3, 4, 5, 6, 7]))
(6, 1)
('x3:', array([[2],
       [3],
       [4],
       [5],
       [6],
       [7]]))
(1, 6)
```

### 计算均值和标准差

如果你需要复习这些统计概念（可能还包括均值、中位数和众数），请阅读相应的在线教程。
NumPy提供各种内置函数来执行统计计算，例如以下方法列表：

```
np.linspace() <= 适用于回归
np.mean()
np.std()
```

`np.linspace()`方法生成一组在下限和上限之间等间距的数字。`np.mean()`和`np.std()`方法分别计算一组数字的均值和标准差。清单4.18展示了`sample_mean_std.py`的内容，该文件演示了如何从NumPy数组计算统计值。

**清单4.18：sample_mean_std.py**

```python
import numpy as np

x2 = np.arange(8)
print('mean = ', x2.mean())
print('std = ', x2.std())

x3 = (x2 - x2.mean())/x2.std()
print('x3 mean = ', x3.mean())
print('x3 std = ', x3.std())
```

清单4.18包含数组`x2`，它由前八个整数组成。接下来，调用与`x2`“关联”的`mean()`和`std()`方法，分别计算`x2`元素的均值和标准差。启动清单4.18的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([3, 4]))
```

### 使用NUMPY计算四分位数

本节中的代码示例在上一节代码示例的基础上扩展了额外的统计值，清单4.19中的代码可用于任何数据分布。请记住，该代码示例使用随机这些数字仅用于说明目的：在启动代码示例后，请将这些数字替换为来自 CSV 文件或其他包含有意义值的数据集中的值。

此外，本节并未提供关于四分位数含义的详细信息，但您可以在 https://en.wikipedia.org/wiki/Quartile 了解四分位数。

清单 4.19 展示了 `stat_summary.py` 的内容，该文件演示了如何显示来自随机数 NumPy 数组的各种统计值。

##### 清单 4.19：stat_values.py

```python
import numpy as np

from numpy import percentile
from numpy.random import rand

# generate data sample
data = np.random.rand(1000)

# calculate quartiles, min, and max
quartiles = percentile(data, [25, 50, 75])
data_min, data_max = data.min(), data.max()

# print summary information
print('Minimum:  %.3f' % data_min)
print('Q1 value: %.3f' % quartiles[0])
print('Median:   %.3f' % quartiles[1])
print('Mean Val: %.3f' % data.mean())
print('Std Dev:  %.3f' % data.std())
print('Q3 value: %.3f' % quartiles[2])
print('Maximum:  %.3f' % data_max)
```

清单 4.19 中的数据样本（以粗体显示）来自 0 到 1 之间的均匀分布。`percentile()` 函数在观测值之间计算线性插值（平均值），这对于计算具有偶数个值的样本的中位数是必需的。正如您可能推测的那样，`min()` 和 `max()` 函数计算数据样本中的最小值和最大值。启动清单 4.19 的输出如下：

```
Minimum:  0.000
Q1 value: 0.237
Median:   0.500
Mean Val: 0.495
Std Dev:  0.295
Q3 value: 0.747
Maximum:  0.999
```

至此，本章关于 NumPy 的部分结束。本章的后半部分将讨论 Pandas 的一些特性。

### 什么是 PANDAS？

Pandas 是一个与其他 Python 包（如 NumPy 和 Matplotlib）兼容的 Python 包。通过打开命令行并调用以下命令来安装 Pandas（适用于 Python 3.x）：

```
pip3 install pandas
```

在许多方面，Pandas 包具有电子表格的语义，它也适用于 XSL、XML、HTML 和 CSV 文件类型。Pandas 有一种称为 DataFrame 的数据类型（类似于 Python 字典），具有极其强大的功能，这将在下一节中讨论。

Pandas DataFrame 支持多种输入类型，例如 ndarrays、列表、字典和 Series。Pandas 还有另一种称为 Pandas Series 的数据类型（本章不讨论）；这种数据结构提供了另一种管理数据的机制（在线搜索以获取更多详细信息）。

### Pandas 数据框

简而言之，Pandas DataFrame 是一种二维数据结构，从行和列的角度来思考这种数据结构会很方便。DataFrame 可以有标签（行和列），并且列可以包含不同的数据类型。

通过类比，将 DataFrame 视为电子表格的对应物可能很有用，这使得它成为 Pandas 相关 Python 脚本中非常有用的数据类型。数据集的来源可以是数据文件、数据库表、Web 服务等。Pandas 数据框功能包括：

- DataFrame 方法
- DataFrame 统计
- 分组、透视和重塑
- 处理缺失数据
- 连接 DataFrame

### 数据框与数据清洗任务

您需要执行的具体任务取决于数据集的结构和内容。通常，您将执行以下步骤的工作流程（不一定总是按此顺序），所有这些都可以使用 Pandas DataFrame 完成：

- 将数据读入 DataFrame
- 显示 DataFrame 的顶部
- 显示列数据类型
- 显示非缺失值
- 用值替换 NA
- 遍历列
- 每列的统计信息
- 查找缺失值
- 缺失值总数
- 缺失值百分比
- 对表格值排序
- 打印摘要信息
- 缺失值超过 50% 的列
- 重命名列

### 带标签的 PANDAS 数据框

清单 4.20 展示了 `pandas_labeled_df.py` 的内容，该文件演示了如何定义一个行和列都带标签的 DataFrame。

**清单 4.20：pandas_labeled_df.py**

```python
import numpy
import pandas

myarray = numpy.array([[10,30,20],
    [50,40,60],[1000,2000,3000]])

rownames = ['apples', 'oranges', 'beer']
colnames = ['January', 'February', 'March']

mydf = Pandas.DataFrame(myarray, index=rownames,
    columns=colnames)

print(mydf)
print(mydf.describe())
```

清单 4.20 包含两个重要的语句，后面是变量 `myarray`，它是一个 3x3 的数字 NumPy 数组。变量 `rownames` 和 `colnames` 分别为 `myarray` 中数据的行和列提供名称。接下来，变量 `mydf` 被初始化为一个 DataFrame，其数据源为指定的（即 `myarray`）。

您可能会惊讶地看到，下面输出的第一部分只需要一个 `print()` 语句（它只是显示 `mydf` 的内容）。输出的第二部分是通过调用任何 NumPy DataFrame 都可用的 `describe()` 方法生成的。`describe()` 方法非常有用：您将看到各种统计量，例如均值、标准差、最小值和最大值，这些是按列（而非按行）计算的，以及第 25、50 和 75 百分位数的值。清单 4.20 的输出如下：

```
          January  February  March
apples         10        30     20
oranges        50        40     60
beer         1000      2000   3000
```

| | January | February | March |
|---|---|---|---|
| count | 3.000000 | 3.000000 | 3.000000 |
| mean | 353.333333 | 690.000000 | 1026.666667 |
| std | 560.386771 | 1134.504297 | 1709.073823 |
| min | 10.000000 | 30.000000 | 20.000000 |
| 25% | 30.000000 | 35.000000 | 40.000000 |
| 50% | 50.000000 | 40.000000 | 60.000000 |
| 75% | 525.000000 | 1020.000000 | 1530.000000 |
| max | 1000.000000 | 2000.000000 | 3000.000000 |

### PANDAS 数值数据框

清单 4.21 展示了 `pandas_numeric_df.py` 的内容，该文件演示了如何定义一个行和列都是数字（但列标签是字符）的 DataFrame。

##### 清单 4.21：pandas_numeric_df.py

```python
import pandas as pd

df1 = pd.DataFrame(np.random.randn(10, 4),columns=['A','B','C','D'])
df2 = pd.DataFrame(np.random.randn(7, 3), columns=['A','B','C'])
df3 = df1 + df2
```

清单 4.21 的核心是初始化 DataFrame `df1` 和 `df2`，然后将 DataFrame `df3` 定义为 `df1` 和 `df2` 的和。清单 4.21 的输出如下：

| | A | B | C | D |
|---|---|---|---|---|
| 0 | 0.0457 | -0.0141 | 1.3809 | NaN |
| 1 | -0.9554 | -1.5010 | 0.0372 | NaN |
| 2 | -0.6627 | 1.5348 | -0.8597 | NaN |
| 3 | -2.4529 | 1.2373 | -0.1337 | NaN |
| 4 | 1.4145 | 1.9517 | -2.3204 | NaN |
| 5 | -0.4949 | -1.6497 | -1.0846 | NaN |
| 6 | -1.0476 | -0.7486 | -0.8055 | NaN |
| 7 | NaN | NaN | NaN | NaN |
| 8 | NaN | NaN | NaN | NaN |
| 9 | NaN | NaN | NaN | NaN |

请记住，涉及 DataFrame 和 Series 的操作的默认行为是将 Series 索引与 DataFrame 列对齐；这会导致按行输出。这里有一个简单的示例：

```python
names = pd.Series(['SF', 'San Jose', 'Sacramento'])
sizes = pd.Series([852469, 1015785, 485199])

df = pd.DataFrame({ 'Cities': names, 'Size': sizes })
df = pd.DataFrame({ 'City name': names,'sizes': sizes })

print(df)
```

上述代码块的输出如下：

```
City name    sizes
0           SF  852469
1     San Jose  1015785
2   Sacramento   485199
```

### PANDAS 布尔数据框

Pandas 支持对 DataFrame 进行布尔运算，例如逻辑或、逻辑与以及一对 DataFrame 的逻辑非。清单 4.22 展示了 `pandas_boolean_df.py` 的内容，该文件演示了如何定义一个行和列都是布尔值的 DataFrame。

**清单 4.22：pandas_boolean_df.py**

```python
import pandas as pd

df1 = pd.DataFrame({'a' : [1, 0, 1], 'b' : [0, 1, 1] }, dtype=bool)
df2 = pd.DataFrame({'a' : [0, 1, 1], 'b' : [1, 1, 0] }, dtype=bool)

print("df1 & df2:")
print(df1 & df2)

print("df1 | df2:")
print(df1 | df2)

print("df1 ^ df2:")
print(df1 ^ df2)
```

清单 4.22 初始化了 DataFrame `df1` 和 `df2`，然后计算 `df1 & df2`、`df1 | df2`、`df1 ^ df2`，它们分别表示 `df1` 和 `df2` 的逻辑与、逻辑或和逻辑非。启动清单 4.22 中代码的输出如下：

```
df1 & df2:
       a      b
0  False  False
1  False   True
2   True  False
df1 | df2:
       a      b
0   True   True
1   True   True
2   True   True
df1 ^ df2:
       a      b
0   True   True
1   True  False
2  False   True
```

### 转置 Pandas DataFrame

`T` 属性（以及 `transpose` 函数）使你能够生成 Pandas DataFrame 的转置，类似于 NumPy 的 `ndarray`。

例如，以下代码片段定义了一个 Pandas DataFrame `df1`，然后显示 `df1` 的转置：

```python
df1 = pd.DataFrame({'a' : [1, 0, 1], 'b' : [0, 1, 1] }, dtype=int)

print("df1.T:")
print(df1.T)
```

输出如下：

```
df1.T:
   0  1  2
a  1  0  1
b  0  1  1
```

以下代码片段定义了 Pandas DataFrame `df1` 和 `df2`，然后显示它们的和：

```python
df1 = pd.DataFrame({'a' : [1, 0, 1], 'b' : [0, 1, 1] }, dtype=int)
df2 = pd.DataFrame({'a' : [3, 3, 3], 'b' : [5, 5, 5] }, dtype=int)

print("df1 + df2:")
print(df1 + df2)
```

输出如下：

```
df1 + df2:
   a  b
0  4  5
1  3  6
2  4  6
```

### PANDAS DATAFRAME 与随机数

清单 4.23 展示了 `pandas_random_df.py` 的内容，该文件演示了如何创建一个包含随机数的 DataFrame。

清单 4.23：pandas_random_df.py

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randint(1, 5, size=(5, 2)),
                  columns=['a','b'])
df = df.append(df.agg(['sum', 'mean']))
print("Contents of dataframe:")
print(df)
```

清单 4.23 定义了 DataFrame `df`，它由 5 行 2 列介于 1 到 5 之间的随机整数组成。注意 `df` 的列被标记为 “a” 和 “b”。此外，接下来的代码片段追加了两行，分别包含两列数字的总和与平均值。清单 4.23 的输出如下：

```
a    b
0    1.0  2.0
1    1.0  1.0
2    4.0  3.0
3    3.0  1.0
4    1.0  2.0
sum  10.0 9.0
mean 2.0  1.8
```

### 合并 PANDAS DATAFRAME（1）

清单 4.24 展示了 `pandas_combine_df.py` 的内容，该文件演示了如何合并 DataFrame。

清单 4.24：pandas_combine_df.py

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({'foo1' : np.random.randn(5),
                   'foo2' : np.random.randn(5)})

print("contents of df:")
print(df)

print("contents of foo1:")
print(df.foo1)

print("contents of foo2:")
print(df.foo2)
```

清单 4.24 定义了 DataFrame `df`，它由 5 行 2 列（标记为 “foo1” 和 “foo2”）介于 0 到 5 之间的随机实数组成。清单 4.24 的下一部分显示了 `df` 和 `foo1` 的内容。清单 4.24 的输出如下：

```
contents of df:
       foo1      foo2
0  0.274680 -0.848669
1 -0.399771 -0.814679
2  0.454443 -0.363392
3  0.473753  0.550849
4 -0.211783 -0.015014
contents of foo1:
0    0.256773
1    1.204322
2    1.040515
3   -0.518414
4    0.634141
Name: foo1, dtype: float64
contents of foo2:
0   -2.506550
1   -0.896516
2   -0.222923
3    0.934574
4    0.527033
Name: foo2, dtype: float64
```

### 合并 PANDAS DATAFRAME（2）

Pandas 提供了 `concat()` 方法，用于连接 DataFrame。清单 4.25 展示了 `concat_frames.py` 的内容，该文件演示了如何合并两个 DataFrame。

清单 4.25：concat_frames.py

```python
import pandas as pd

can_weather = pd.DataFrame({
    "city": ["Vancouver","Toronto","Montreal"],
    "temperature": [72,65,50],
    "humidity": [40, 20, 25]
})

us_weather = pd.DataFrame({
    "city": ["SF","Chicago","LA"],
    "temperature": [60,40,85],
    "humidity": [30, 15, 55]
})

df = pd.concat([can_weather, us_weather])
print(df)
```

清单 4.25 的第一行是一个 `import` 语句，随后定义了 Pandas DataFrame `can_weather` 和 `us_weather`，它们分别包含加拿大和美国城市的天气相关信息。Pandas DataFrame `df` 是 `can_weather` 和 `us_weather` 的连接结果。清单 4.25 的输出如下：

```
0  Vancouver       40       72
1     Toronto       20       65
2    Montreal       25       50
0          SF       30       60
1     Chicago       15       40
2          LA       55       85
```

### 使用 PANDAS DATAFRAME 进行数据操作（1）

举一个简单的例子，假设我们有一个两人公司，按季度跟踪收入和支出。我们想计算每个季度的利润/亏损，以及整体的利润/亏损。
清单 4.26 展示了 `pandas_quarterly_df1.py` 的内容，该文件演示了如何定义一个包含收入相关值的 Pandas DataFrame。

清单 4.26：`pandas_quarterly_df1.py`

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [23500, 34000, 57000, 32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)

print("Entire Dataset:\n",df)
print("Quarter:\n",df.Quarter)
print("Cost:\n",df.Cost)
print("Revenue:\n",df.Revenue)
```

清单 4.26 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的硬编码季度信息。通常，这些硬编码值会被来自其他来源（如 CSV 文件）的数据所替代，因此请将此代码示例视为一种简单的方式，用以说明 Pandas DataFrame 可用的一些功能。
变量 `df` 是基于 `summary` 变量中的数据创建的 DataFrame。三个 `print()` 语句分别显示了季度、每季度的成本和每季度的收入。
清单 4.26 的输出如下：

```
Entire Dataset:
   Cost Quarter  Revenue
0  23500      Q1    40000
1  34000      Q2    60000
2  57000      Q3    50000
3  32000      Q4    30000
Quarter:
0    Q1
1    Q2
2    Q3
3    Q4
Name: Quarter, dtype: object
Cost:
0    23500
1    34000
2    57000
3    32000
Name: Cost, dtype: int64
Revenue:
0    40000
1    60000
2    50000
3    30000
Name: Revenue, dtype: int64
```

### 使用 PANDAS DATAFRAME 进行数据操作（2）

在本节中，让我们假设我们有一个两人公司，按季度跟踪收入和支出。我们想计算每个季度的利润/亏损，以及整体的利润/亏损。
清单 4.27 展示了 `pandas_quarterly_df1.py` 的内容，该文件演示了如何定义一个包含收入相关值的 DataFrame。

清单 4.27：pandas_quarterly_df2.py

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [-23500, -34000, -57000, -32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)
print("First Dataset:\n",df)

df['Total'] = df.sum(axis=1)
print("Second Dataset:\n",df)
```

清单 4.27 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的季度信息。变量 `df` 是基于 `summary` 变量中的数据创建的 DataFrame。三个 `print()` 语句分别显示了季度、每季度的成本和每季度的收入。清单 4.27 的输出如下：

```
First Dataset:
  Cost Quarter  Revenue
0 -23500     Q1    40000
1 -34000     Q2    60000
2 -57000     Q3    50000
3 -32000     Q4    30000
Second Dataset:
  Cost Quarter  Revenue  Total
0 -23500     Q1    40000  16500
1 -34000     Q2    60000  26000
2 -57000     Q3    50000  -7000
3 -32000     Q4    30000  -2000
```

### 使用 PANDAS DATAFRAME 进行数据操作（3）

让我们从与上一节相同的假设开始。我们有一个两人公司，按季度跟踪收入和支出。我们想计算每个季度的利润/亏损，以及整体的利润/亏损。此外，我们还想计算列总计和行总计。
清单 4.28 展示了 `pandas_quarterly_df1.py` 的内容，该文件演示了如何定义一个包含收入相关值的 DataFrame。

清单 4.28：pandas_quarterly_df3.py

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [-23500, -34000, -57000, -32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)
print("First Dataset:\n",df)

df['Total'] = df.sum(axis=1)
df.loc['Sum'] = df.sum()
print("Second Dataset:\n",df)

# or df.loc['avg'] / 3
#df.loc['avg'] = df[:3].mean()
#print("Third Dataset:\n",df)
```

清单 4.28 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的季度信息。变量 `df` 是基于 `summary` 变量中的数据创建的 DataFrame。三个 `print()` 语句分别显示了季度、每季度的成本和每季度的收入。清单 4.28 的输出如下：

```
First Dataset:
  Cost Quarter  Revenue
0 -23500     Q1    40000
1 -34000     Q2    60000
2 -57000     Q3    50000
3 -32000     Q4    30000
Second Dataset:
  Cost Quarter  Revenue  Total
0 -23500     Q1    40000  16500
1 -34000     Q2    60000  26000
2 -57000     Q3    50000  -7000
3 -32000     Q4    30000  -2000
Sum -146000    NaN  160000  14000
```

### PANDAS 数据框与 CSV 文件

前面几个章节的代码示例中，Python 脚本内包含了硬编码的数据。然而，从 CSV 文件中读取数据也很常见。你可以使用 Python 的 `csv.reader()` 函数、NumPy 的 `loadtxt()` 函数，或本节介绍的 Pandas `read_csv()` 函数来读取 CSV 文件的内容。

清单 4.29 展示了 `weather_data.py` 的内容，该示例说明了如何读取 CSV 文件、用该 CSV 文件的内容初始化一个数据框，以及显示数据框中各种数据子集。

##### 清单 4.29：weather_data.py

```python
import pandas as pd

df = pd.read_csv("weather_data.csv")

print(df)
print(df.shape)  # 行数，列数
print(df.head()) # df.head(3)
print(df.tail())
print(df[1:3])
print(df.columns)
print(type(df['day']))
print(df[['day','temperature']])
print(df['temperature'].max())
```

清单 4.29 调用 Pandas 的 `read_csv()` 函数来读取 CSV 文件 `weather_data.csv` 的内容，随后是一系列 Python `print()` 语句，用于显示 CSV 文件的各个部分。清单 4.29 的输出如下：

```
day,temperature,windspeed,event
7/1/2018,42,16,Rain
7/2/2018,45,3,Sunny
7/3/2018,78,12,Snow
7/4/2018,74,9,Snow
7/5/2018,42,24,Rain
7/6/2018,51,32,Sunny
```

在某些情况下，你可能需要应用布尔条件逻辑，根据应用于列值的条件来“过滤掉”一些数据行。

清单 4.30 展示了 CSV 文件 `people.csv` 的内容，清单 4.31 展示了 `people_pandas.py` 的内容，该示例说明了如何定义一个读取 CSV 文件并操作数据的数据框。

##### 清单 4.30：people.csv

```
fname,lname,age,gender,country
john,smith,30,m,usa
jane,smith,31,f,france
jack,jones,32,f,france
dave,stone,33,f,france
sara,stein,34,f,france
eddy,bower,35,f,france
```

##### 清单 4.31：people_pandas.py

```python
import pandas as pd

df = pd.read_csv('people.csv')
df.info()
print('fname:')
print(df['fname'])
print('________________')
print('age over 33:')
print(df['age'] > 33)
print('________________')
print('age over 33:')
myfilter = df['age'] > 33
print(df[myfilter])
```

清单 4.31 用 CSV 文件 people.csv 的内容填充了数据框 `df`。清单 4.31 的下一部分显示了 `df` 的结构，然后是所有人的名字。清单 4.31 的再下一部分显示了一个包含六行的表格列表，其中包含 `True` 或 `False`，具体取决于一个人是超过 33 岁还是最多 33 岁。清单 4.31 的最后部分显示了一个包含两行的表格列表，其中包含所有超过 33 岁的人的详细信息。清单 4.31 的输出如下：

```
myfilter = df['age'] > 33
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 5 columns):
 #   Column    Non-Null Count  Dtype 
---  ------    --------------  ----- 
 0   fname     6 non-null      object
 1   lname     6 non-null      object
 2   age       6 non-null      int64 
 3   gender    6 non-null      object
 4   country   6 non-null      object
dtypes: int64(1), object(4)
memory usage: 320.0+ bytes
fname:
0    john
1    jane
2    jack
3    dave
4    sara
5    eddy
Name: fname, dtype: object

age over 33:
0    False
1    False
2    False
3    False
4     True
5     True
Name: age, dtype: bool

age over 33:
  fname  lname  age gender country
4  sara  stein   34      f  france
5  eddy  bower   35      m  france
```

### PANDAS 数据框与 Excel 电子表格

清单 4.32 展示了 `people_xslx.py` 的内容，该示例说明了如何从 Excel 电子表格中读取数据并用该数据创建一个数据框。

##### 清单 4.32：people_xslx.py

```python
import pandas as pd

df = pd.read_excel("people.xlsx")
print("Contents of Excel spreadsheet:")
print(df)
```

清单 4.32 很直接：数据框 `df` 通过 Pandas 函数 `read_excel()` 用电子表格 `people.xlsx`（其内容与 `people.csv` 相同）的内容初始化。清单 4.32 的输出如下：

```
  fname  lname  age gender country
0  john  smith   30      m     usa
1  jane  smith   31      f  france
2  jack  jones   32      f  france
3  dave  stone   33      f  france
4  sara  stein   34      f  france
5  eddy  bower   35      f  france
```

### 在数据框中选择、添加和删除列

本节包含一些简短的代码块，说明如何对数据框执行类似于 Python 字典的操作。例如，获取、设置和删除列的语法与类似的 Python `dict` 操作相同，如下所示：

```python
df = pd.DataFrame.from_dict(dict([('A',[1,2,3]), ('B',[4,5,6])]))
orient='index', columns=['one', 'two', 'three'])

print(df)
```

前面代码片段的输出如下：

```
   one  two  three
A    1    2      3
B    4    5      6
```

现在看看对数据框 df 内容执行的以下操作序列：

```python
df['three'] = df['one'] * df['two']
df['flag'] = df['one'] > 2
print(df)
```

前面代码块的输出如下：

```
   one  two  three   flag
a  1.0  1.0    1.0  False
b  2.0  2.0    4.0  False
c  3.0  3.0    9.0   True
d  NaN  4.0    NaN  False
```

列可以像 Python 字典那样被删除或弹出，如下代码片段所示：

```python
del df['two']
three = df.pop('three')
print(df)
```

前面代码块的输出如下：

```
   one   flag
a  1.0  False
b  2.0  False
c  3.0   True
d  NaN  False
```

当插入一个标量值时，它自然会传播以填充整列：

```python
df['foo'] = 'bar'
print(df)
```

前面代码片段的输出如下：

```
   one   flag  foo
a  1.0  False  bar
b  2.0  False  bar
c  3.0   True  bar
d  NaN  False  bar
```

当插入一个与数据框索引不同的 `Series` 时，它将被“调整”以符合数据框的索引：

```python
df['one_trunc'] = df['one'][:2]
print(df)
```

前面代码片段的输出如下：

```
  one  flag  foo  one_trunc
a  1.0  False  bar        1.0
b  2.0  False  bar        2.0
c  3.0   True  bar        NaN
d  NaN  False  bar        NaN
```

你可以插入原始的 `ndarray`，但它们的长度必须与数据框索引的长度匹配。

### PANDAS 数据框与散点图

清单 4.33 展示了 `pandas_scatter_df.py` 的内容，该示例说明了如何从数据框生成散点图。

##### 清单 4.33：pandas_scatter_df.py

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from pandas import read_csv
from pandas.plotting import scatter_matrix

myarray = np.array([[10,30,20], [50,40,60],[1000,2000,3000]])

rownames = ['apples', 'oranges', 'beer']
colnames = ['January', 'February', 'March']

mydf = pd.DataFrame(myarray, index=rownames, columns=colnames)

print(mydf)
print(mydf.describe())

scatter_matrix(mydf)
plt.show()
```

清单 4.33 以各种 `import` 语句开始，然后是 NumPy 数组 `myarray` 的定义。接下来，变量 `myarray` 和 `colnames` 分别用行和列的值初始化。清单 4.33 的下一部分初始化了数据框 `mydf`，以便在输出中为行和列添加标签，如下所示：

```
January February March
apples 10 30 20
oranges 50 40 60
beer 1000 2000 3000

January February March
count 3.000000 3.000000 3.000000
mean 353.333333 690.000000 1026.666667
std 560.386771 1134.504297 1709.073823
min 10.000000 30.000000 20.000000
25% 30.000000 35.000000 40.000000
50% 50.000000 40.000000 60.000000
75% 525.000000 1020.000000 1530.000000
max 1000.000000 2000.000000 3000.000000
```

### PANDAS 数据框与简单统计

清单 4.34 展示了 `housing_stats.py` 的内容，该示例说明了如何从数据框中的数据收集基本统计信息。

##### 清单 4.34：housing_stats.py

```python
import pandas as pd

df = pd.read_csv("housing.csv")

minimum_bdrms = df["bedrooms"].min()
median_bdrms = df["bedrooms"].median()
maximum_bdrms = df["bedrooms"].max()

print("minimum # of bedrooms:",minimum_bdrms)
print("median # of bedrooms:",median_bdrms)
print("maximum # of bedrooms:",maximum_bdrms)
print("")

print("median values:",df.median().values)
print("")

prices = df["price"]
print("first 5 prices:")
print(prices.head())
print("")

median_price = df["price"].median()
print("median price:",median_price)
print("")

corr_matrix = df.corr()
print("correlation matrix:")
print(corr_matrix["price"].sort_values(ascending=False))
```

清单 4.34 用 CSV 文件 `housing.csv` 的内容初始化了数据框 `df`。接下来的三个变量分别用最小值、中位数和最大卧室数量，然后显示这些值。

清单4.34的下一部分使用DataFrame `df`的“prices”列内容初始化变量 `prices`。接着，通过 `prices.head()` 语句打印前五行，随后显示价格的中位数。

清单4.34的最后一部分使用DataFrame `df`的相关矩阵内容初始化变量 `corr_matrix`，然后显示其内容。清单4.34的输出如下：

```
Apples
10
```

### PANDAS中的实用单行命令

本节包含一系列Pandas中的实用单行命令（其中一些你已在本章见过），了解它们很有用。

- 将DataFrame保存为CSV文件（逗号分隔，不含索引）：
  `df.to_csv("data.csv", sep=",", index=False)`
- 列出DataFrame的列名：
  `df.columns`
- 从DataFrame中删除缺失数据：
  `df.dropna(axis=0, how='any')`
- 替换DataFrame中的缺失数据：
  `df.replace(to_replace=None, value=None)`
- 检查DataFrame中的NAN值：
  `pd.isnull(object)`
- 删除DataFrame中的一个特征：
  `df.drop('feature_variable_name', axis=1)`
- 将DataFrame中的对象类型转换为浮点数：
  `pd.to_numeric(df["feature_name"], errors='coerce')`
- 将DataFrame中的数据转换为NumPy数组：
  `df.as_matrix()`
- 显示DataFrame的前n行：
  `df.head(n)`
- 通过特征名获取DataFrame中的数据：
  `df.loc[feature_name]`
- 对DataFrame应用函数。将DataFrame中“height”列的所有值乘以3：
  `df["height"].apply(lambda height: 3 * height)`
  或：
  ```python
  def multiply(x):
      return x * 3
  df["height"].apply(multiply)
  ```
- 将DataFrame的第四列重命名为“height”：
  `df.rename(columns = {df.columns[3]:'height'}, inplace=True)`
- 获取DataFrame中“first”列的唯一条目：
  ```python
  df["first"].unique()
  ```
- 从现有DataFrame创建包含“first”和“last”列的新DataFrame：
  ```python
  new_df = df[["name", "size"]]
  ```
- 对DataFrame中的数据进行排序：
  ```python
  df.sort_values(ascending = False)
  ```
- 过滤名为“size”的数据列，仅显示等于7的值：
  ```python
  df[df["size"] == 7]
  ```
- 选择DataFrame中“height”列的第一行：
  ```python
  df.loc([0], ['height'])
  ```

### 使用BARD

本节预览了几个由Bard生成的Python代码示例。正如你在第3章所见，关于生成式AI、Gemini和Bard的更全面描述可在第5章找到。此外，第6章专门介绍Bard生成的Python代码示例。
你将在后续部分看到的三个Python代码示例如下：

- 包含随机值的Pandas DataFrame
- Pandas DataFrame与柱状图
- Pandas DataFrame与统计

#### 包含随机值的Pandas DataFrame

本节中Bard生成的代码示例基于以下Bard提示：

> 请生成Python代码，用于统计随机生成字符串中的数字、大写字母和小写字母的数量，并提供Python代码的解释。

清单4.35展示了 `bard_random_df.py` 的内容，该文件显示包含随机生成数字的DataFrame的行和列的总和。
请记住，清单4.35（以及本章和第6章后续示例）的内容是“原样”呈现的：内容和布局就是你在Bard中看到的。

##### 清单4.35：bard_random_df.py

```python
import pandas as pd
import numpy as np

# Define number of rows and columns
nrows = 4
ncols = 5

# Generate random data
np.random.seed(1)
data = np.random.randint(1, 100, size=(nrows, ncols))

# Create Pandas DataFrame
df = pd.DataFrame(data)

# Calculate row sums
row_sums = df.sum(axis=1)

# Calculate column sums
column_sums = df.sum(axis=0)

# Add row and column sums to the DataFrame
df['Row Sum'] = row_sums
df.loc['Column Sum'] = column_sums

# Print the DataFrame with row and column sums
print("DataFrame with row and column sums:")
print(df)
```

"""
解释：
    导入库：
        我们导入pandas用于数据操作，导入numpy用于生成随机数。
    定义参数：
        我们设置DataFrame的行数（nrows）和列数（ncols）。
    生成随机数据：
        我们使用np.random.seed(1)来确保随机数的可重复性。
        然后，我们使用np.random.randint(1, 100, size=(nrows, ncols))生成一个包含指定行数和列数的随机整数数组，整数范围在1到100之间。
    创建Pandas DataFrame：
        我们使用pd.DataFrame(data)将生成的NumPy数组转换为Pandas DataFrame。
    计算行和列的总和：
        我们使用df.sum(axis=1)计算每一行的总和，并将结果存储在名为row_sums的Series对象中。
        我们使用df.sum(axis=0)计算每一列的总和，并将结果存储在另一个名为column_sums的Series对象中。
    将行和列的总和添加到DataFrame：
        我们向DataFrame添加一个名为'Row Sum'的新列，并用row_sums中的值填充它。
        我们使用df.loc['Column Sum'] = column_sums向DataFrame添加一个名为'Column Sum'的新行，并用column_sums中的值填充它。
    打印DataFrame：
        我们使用print(df)显示包含行和列总和的DataFrame。

此代码生成一个包含随机生成数字的Pandas DataFrame，并计算每一行和每一列的总和。你可以修改此代码以适应你的特定需求，例如更改随机数的范围、添加更多计算或自定义DataFrame格式。

Bard可能会显示不准确的信息，包括关于人员的信息，因此请仔细核对其回复。
"""

运行清单4.35中的代码，你将看到类似于以下输出的结果（具体取决于特定字符串）：

```
DataFrame with row and column sums:
           0     1     2     3     4  Row Sum
0  38.0  13.0  73.0  10.0  76.0   210.0
1   6.0  80.0  65.0  17.0   2.0   170.0
2  77.0  72.0   7.0  26.0  51.0   233.0
3  21.0  19.0  85.0  12.0  29.0   166.0
Column Sum  142.0  184.0  230.0   65.0  158.0      NaN
```

#### Pandas DataFrame与柱状图

本节中Bard生成的代码示例基于以下提示：

> 请生成Python代码，创建一个包含4行5列随机生成数字的Pandas DataFrame，然后计算每一行的总和和每一列的总和，以及一个包含DataFrame中数据的柱状图，并提供Python代码的解释。

清单4.36展示了 `bard_random_df_barchart.py` 的内容，该文件显示包含随机生成数字的DataFrame的行和列的总和。

##### 清单4.36：bard_random_df_barchart.py

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Define number of rows and columns
nrows = 4
ncols = 5

# Generate random data
np.random.seed(1)
data = np.random.randint(1, 100, size=(nrows, ncols))

# Create Pandas DataFrame
df = pd.DataFrame(data)

# Calculate row and column sums
row_sums = df.sum(axis=1)
column_sums = df.sum(axis=0)

# Add row and column sums to the DataFrame
df['Row Sum'] = row_sums
df.loc['Column Sum'] = column_sums

# Create a bar chart
plt.figure(figsize=(10, 6))
df.plot(kind='bar', stacked=False)
plt.title("Bar Chart of Random Data")
plt.xlabel("Columns")
plt.ylabel("Values")
plt.xticks(rotation=0)
plt.tight_layout()

# Print the DataFrame
print("DataFrame with row and column sums:")
print(df)

# Show the bar chart
plt.show()
```

"""
解释：
    导入：
        导入pandas以处理DataFrame。
        导入numpy以生成随机数。
        导入matplotlib.pyplot以创建柱状图。

    定义参数：
        nrows和ncols定义DataFrame中的行数和列数。

    生成随机数据：
        np.random.seed(1)确保随机数的可重复性。
        np.random.randint(1, 100, size=(nrows, ncols))生成一个NumPy数组，包含nrows行和ncols列的随机整数，整数范围在1到100之间。

    创建Pandas DataFrame：
        pd.DataFrame(data)将NumPy数组转换为Pandas DataFrame。

    计算行和列的总和：
        df.sum(axis=1)计算每一行的总和，并将它们存储在名为row_sums的Series对象中。
        df.sum(axis=0)计算每一列的总和，并将它们存储在名为column_sums的Series对象中。

    将总和添加到DataFrame：
        向DataFrame添加一个名为'Row Sum'的新列，其中包含row_sums的值。
        使用loc方法向DataFrame添加一个名为'Column Sum'的新行，其中包含column_sums的值。

    创建柱状图：
        plt.figure(figsize=(10, 6))设置绘图的图形大小。
"""

`df.plot(kind='bar', stacked=False)` 使用 DataFrame 中的值创建条形图。
`plt.title("Bar Chart of Random Data")` 设置图表的标题。
`plt.xlabel("Columns")` 和 `plt.ylabel("Values")` 分别设置 x 轴和 y 轴的标签。
`plt.xticks(rotation=0)` 确保所有列标签都清晰可见。
`plt.tight_layout()` 调整布局以避免元素重叠。

打印 DataFrame 并显示条形图：
打印包含行和列总和的 DataFrame。
`plt.show()` 显示条形图。"""

现在运行清单 4.36 中的代码，你将看到与以下输出类似的输出（具体取决于随机生成的值）：

```
DataFrame with row and column sums:
          0     1     2     3     4  Row Sum
0      38.0  13.0  73.0  10.0  76.0   210.0
1       6.0  80.0  65.0  17.0   2.0   170.0
2      77.0  72.0   7.0  26.0  51.0   233.0
3      21.0  19.0  85.0  12.0  29.0   166.0
Column Sum 142.0 184.0 230.0  65.0 158.0     NaN
```

除了上述输出，你还将看到图 4.1 中显示的条形图。

![](img/7a9c7c6b91b8611dc3e8996de66f0b2f_142_0.png)

**图 4.1：** 通过 Matplotlib 渲染的条形图

### Pandas DataFrame 与统计

本节中 Bard 生成的代码示例基于以下提示：

请生成 Python 代码，该代码创建一个包含 4 行 5 列随机生成数字的 Pandas DataFrame，然后计算该 DataFrame 每列数字的均值、方差和标准差，并附上 Python 代码的解释。

清单 4.37 展示了 `bard_random_statistics.py` 的内容，该文件显示了包含随机生成数字的 DataFrame 中行和列的总和。

##### 清单 4.37：bard_random_statistics.py

```python
import pandas as pd
import numpy as np

# Define number of rows and columns
nrows = 4
ncols = 5

# Generate random data
np.random.seed(1)
data = np.random.randint(1, 100, size=(nrows, ncols))

# Create Pandas DataFrame
df = pd.DataFrame(data)

# Calculate descriptive statistics for each column
for col in df.columns:
    # Calculate mean, variance, and standard deviation
    mean = df[col].mean()
    variance = df[col].var()
    std_dev = df[col].std()

    # Print the results
    print(f"Column {col}:")
    print(f"\tMean: {mean:.2f}")
    print(f"\tVariance: {variance:.2f}")
    print(f"\tStandard Deviation: {std_dev:.2f}")
    print("")

"""
Explanation:
    Import libraries:
        We import pandas for data manipulation and numpy for generating random numbers.
    Define parameters:
        We set the number of rows (nrows) and columns (ncols) for the DataFrame.
    Generate random data:
        We use np.random.seed(1) to ensure reproducibility of the random numbers.
        Then, we use np.random.randint(1, 100, size=(nrows, ncols)) to generate an array of random integers between 1 and 100 with the specified number of rows and columns.

    Create Pandas DataFrame:
        We use pd.DataFrame(data) to convert the generated NumPy array into a Pandas DataFrame.

    Calculate descriptive statistics for each column:
        We iterate through each column of the DataFrame using a for loop.
        For each column, we calculate the following descriptive statistics:
            mean: using df[col].mean()
            variance: using df[col].var()
            standard deviation: using df[col].std()
        We format the results to two decimal places and print them.

This code will generate a Pandas DataFrame with randomly generated numbers and then calculate the mean, variance, and standard deviation for each column. You can modify this code to calculate other descriptive statistics or to perform different operations on the DataFrame.

Bard may display inaccurate info, including about people, so double-check its responses.
"""
```

现在运行清单 4.37 中的代码，你将看到与以下输出类似的输出（具体取决于随机生成的值）：

```
Column 0:
    Mean: 35.50
    Variance: 936.33
    Standard Deviation: 30.60

Column 1:
    Mean: 46.00
    Variance: 1216.67
    Standard Deviation: 34.88

Column 2:
    Mean: 57.50
    Variance: 1201.00
    Standard Deviation: 34.66

Column 3:
    Mean: 16.25
    Variance: 50.92
    Standard Deviation: 7.14

Column 4:
    Mean: 39.50
    Variance: 993.67
    Standard Deviation: 31.52
```

### 总结

本章向你介绍了用于创建带标签的 DataFrame 和显示 DataFrame 元数据的 Pandas。然后你学习了如何从各种数据源（如随机数和硬编码数据值）创建 DataFrame。

你还学习了如何读取 Excel 电子表格并对该数据执行数值计算，例如数值列中的最小值、平均值和最大值。你了解了如何从存储在 CSV 文件中的数据创建 DataFrame。然后你学习了如何调用 Web 服务来检索数据并用该数据填充 DataFrame。此外，你还学习了如何根据 DataFrame 中的数据生成散点图。

## 第 5 章

### 生成式 AI、Bard 和 Gemini

本章包含有关 Bard 主要功能（其中部分内容由 AI 生成）及其一些竞争对手的信息。
本章的第一部分首先介绍了（由 Bard 生成的）关于生成式 AI 的本质以及对话式 AI 与生成式 AI 的区别。根据 Bard 的说法，Bard 本身确实属于生成式 AI。
本章的第二部分概述了 Gemini，然后介绍了 Bard 及其一些功能，以及 Bard 的一些替代方案。

### 什么是生成式 AI？

生成式 AI 指的是人工智能模型和技术的一个子集，旨在生成与给定输入数据集性质相似的新数据样本。其目标是生成不属于原始训练集但连贯、上下文相关且风格或结构相同的内容或数据。
可以说，生成式 AI 的独特之处在于其能够利用信息进行创造和创新，而不仅仅是分析或分类信息。该领域的进步在创意领域和实际应用中取得了突破，使其成为人工智能研究与开发的前沿领域。

#### 生成式 AI 的关键特性

以下列表包含生成式 AI 的关键特性，以及每项的简要描述：

- 数据生成
- 合成
- 学习分布

*数据生成* 指的是创建不属于训练数据但与之相似的新数据点的能力。这可以包括文本、图像、音乐、视频或任何其他形式的数据。

*合成* 意味着生成模型可以融合各种输入，以生成融合了每个输入特征的输出，例如合并两张图像的风格。

*学习分布* 意味着生成式 AI 模型学习训练数据的概率分布，以便能够从该分布中生成新的样本。

#### 生成式 AI 中的流行技术

生成对抗网络（GANs）：GANs 由两个网络组成，一个生成器和一个判别器，它们同时进行训练。生成器试图生成假数据，而判别器试图区分真实数据和假数据。随着时间的推移，生成器在生成逼真数据方面变得更好。

变分自编码器（VAEs）：VAEs 是概率模型，它们学习以一种方式编码和解码数据，使得编码表示可用于生成新的数据样本。

循环神经网络（RNNs）：主要用于序列生成，例如文本或音乐。

#### 生成式 AI 的独特之处

创造 vs. 分类：虽然大多数传统 AI 模型旨在将输入数据分类到预定义的类别中，但生成模型旨在创造新的数据。

无监督学习：许多生成模型，尤其是 GANs 和 VAEs，以无监督方式运行，这意味着它们不需要带标签的数据进行训练。

多样化输出：生成模型可以根据学习到的分布产生各种各样的输出，使其非常适合艺术生成、风格迁移等任务。

挑战：生成式 AI 带来了独特的挑战，例如 GANs 中的模式崩溃或确保生成内容的连贯性。

此外，有许多领域涉及生成式 AI 应用，其中一些列在以下列表中：

- 艺术和音乐创作
- 数据增强
- 风格迁移
- 文本生成
- 图像合成
- 药物发现

*艺术和音乐创作* 包括生成绘画、音乐或其他形式的艺术。

数据增强涉及为训练模型创建额外数据，尤其是在原始数据集有限的情况下。
风格迁移指的是将一张图像的风格应用到另一张图像的内容上。
文本生成是生成式人工智能的一个热门应用，涉及创建连贯且与上下文相关的文本。
图像合成是生成式人工智能的另一个热门领域，涉及生成逼真的图像、人脸，甚至为电子游戏创建场景。
药物发现是生成式人工智能的一个重要方面，涉及为新的潜在药物生成分子结构。

### 对话式人工智能与生成式人工智能

对话式人工智能和生成式人工智能都是人工智能这一更广泛领域内的突出子领域。然而，这些子领域在主要目标、使用的技术和应用方面有着不同的侧重点。请阅读以下文章了解更多信息：
https://medium.com/@social_65128/differences-between-conversational-ai-and-generative-ai-e3adca2a8e9a
这两个子领域的主要区别体现在以下一系列要点中：

- 主要目标
- 应用
- 使用的技术
- 训练与交互
- 评估
- 数据要求

### 主要目标

对话式人工智能的主要目标是促进机器与人类之间进行类人交互。这包括聊天机器人、虚拟助手以及其他与用户进行对话的系统。
生成式人工智能的主要目标是创建训练集中没有的新内容或数据，但这些内容或数据在结构和风格上不一定与原始数据相似。这可以涵盖从生成图像、音乐和文本到更复杂的任务，如视频合成。

### 应用

对话式人工智能的常见应用包括客户支持聊天机器人、语音操作的虚拟助手（如 Siri 或 Alexa）以及交互式语音应答（IVR）系统。
生成式人工智能的常见应用范围广泛，例如创作艺术或音乐、生成逼真的电子游戏环境、合成语音以及制作逼真的图像甚至深度伪造内容。

### 使用的技术

对话式人工智能通常依赖自然语言处理（NLP）技术来理解和生成人类语言。这包括意图识别、实体抽取和对话管理。
生成式人工智能通常利用生成对抗网络（GANs）、变分自编码器（VAEs）和其他生成模型来产生新内容。

### 训练与交互

虽然训练可以是监督式、半监督式或无监督式的，但对话式人工智能的主要交互模式是通过来回对话或交谈。
生成式人工智能的训练过程，尤其是使用像 GANs 这样的模型时，涉及一个迭代过程，模型通过尝试欺骗判别器使其相信生成的数据是真实的，从而学习生成数据。

### 评估

对话式人工智能的评估指标通常围绕理解与响应准确性、用户满意度以及生成响应的流畅性。
对于像 GANs 这样的模型，生成式人工智能的评估指标可能具有挑战性，可能需要结合使用定量指标和人工判断来评估生成内容的质量。

### 数据要求

对话式人工智能的数据要求通常涉及来自人与人之间或人与机器人之间对话的对话数据。
生成式人工智能的数据要求涉及大量与其应生成内容类型相关的数据集，例如图像、文本或音乐。
尽管对话式人工智能和生成式人工智能都涉及生成输出，但它们的主要目标、应用和方法论可能存在显著差异。对话式人工智能用于与用户进行交互式通信，而生成式人工智能则专注于产生新的、原创的内容。

### Gemini 是生成式人工智能的一部分吗？

Gemini 是一个大型语言模型（LLM），被认为是生成式人工智能的一个例子。Bard 属于一类被称为“Transformer”的模型，这类模型特别擅长处理数据序列，例如与文本相关的任务。
以下列表提供了 Gemini 被认为是生成式的各种原因，随后是每个项目的简要描述：

- 文本生成
- 学习分布
- 广泛的应用
- 无监督学习

文本生成：这些模型可以根据给定的提示生成连贯、与上下文相关且通常高度复杂的文本序列。它们生成的响应并非明确存在于其训练数据中，而是基于训练期间学习到的模式和结构构建的。
学习分布：Gemini（以及 GPT-3、GPT-4 和类似模型）学习其训练数据的概率分布。在生成文本时，它们本质上是从这个学习到的分布中进行采样，以产生基于其训练的可能序列。
广泛的应用：除了基于文本的聊天或对话之外，这些模型还可用于各种生成任务，如故事写作、代码生成、诗歌创作，甚至以特定风格或模仿某些作者创作内容，展示了其生成能力。
无监督学习：虽然它们可以用特定数据集进行微调，但像 GPT-3 这样的模型主要是在大量文本上以无监督方式训练的，学习生成内容而无需为每个可能的响应提供明确的标记数据。

本质上，Google Gemini 是自然语言处理和生成领域中生成式人工智能的典型例子。

接下来的几个小节将简要介绍一些在市场上具有强大影响力的 AI 公司。

### DEEPMIND

DeepMind 对人工智能做出了重大贡献，包括创建了各种 AI 系统。DeepMind 成立于 2010 年，2014 年成为 Google 的子公司，其主页位于 https://deepmind.com/。

DeepMind 创建了 280 GB 的语言模型 Gopher，其性能显著优于竞争对手，包括 GPT-3、J1-Jumbo 和 MT-NLG。DeepMind 还开发了 AlphaFold，该系统仅用 30 分钟就解决了一个困扰研究人员十年的蛋白质折叠任务。此外，DeepMind 于 2021 年 7 月免费向所有人开放了 AlphaFold。DeepMind 在 AI 游戏系统的开发方面做出了重大贡献，其中一些将在下一节中讨论。

#### DeepMind 与游戏

DeepMind 驱动着 AI 系统 AlphaStar（玩《星际争霸》）和 AlphaGo（在围棋中击败了最优秀的人类玩家，该游戏比国际象棋难得多）。这些游戏提供“完全信息”，而具有“不完全信息”的游戏（如扑克）则对机器学习模型构成了挑战。

AlphaGo Zero（AlphaGo 的后续版本）通过自我对弈掌握该游戏，所用时间和计算能力都少于 AlphaGo。AlphaGo Zero 以 100 比 0 击败 AlphaGo，展现了非凡的性能。另一个强大的系统是 AlphaZero，它使用自我对弈技术学习下围棋、国际象棋和将棋，并且也达到了最先进的性能水平。

相比之下，使用树搜索的机器学习模型非常适合具有完全信息的游戏。具有不完全信息的游戏（如扑克）涉及隐藏信息，这些信息可以被利用来制定反制策略以对抗对手的策略。特别是，AlphaStar 能够与《星际争霸 II》的顶尖玩家对战，并成为第一个在需要高度策略性方法的游戏中取得最先进成果的 AI。

#### 游戏玩家（PoG）

Google 的 DeepMind 团队设计了通用的 PoG（游戏玩家）算法，该算法基于以下技术：

- CFR（反事实遗憾最小化）
- CVPN（反事实价值与策略网络）
- GT-CFT（增长树 CFR）
- CVPN

反事实价值与策略网络（CVPN）是一种神经网络，用于计算游戏中每个状态信念的反事实值。这对于在任何给定时间评估游戏的不同变体非常重要。
增长树 CFR（GT-CFR）是 CFR 的一种变体，针对随时间增长的游戏树进行了优化。GT-CFR 基于两个基本阶段，更多细节可在线讨论：

> https://medium.com/syncedreview/deepminds-pog-excels-in-perfect-and-imperfect-information-games-advancing-research-on-general-9dbad5c04221

### OPENAI

OpenAI 是一家 AI 研究公司，对人工智能做出了重大贡献，包括 DALL-E 和 Bard，其主页位于 https://openai.com/api/。
OpenAI 由 Elon Musk 和 Sam Altman（以及其他人）在旧金山创立，其宣称的目标之一是开发造福人类的人工智能。鉴于微软对该组织的巨额投资和深度联盟，OpenAI 可能被视为微软的一个分支。OpenAI 是 GPT-x 系列大型语言模型（LLMs）以及 Bard 的创造者，后者于 2022 年 11 月 30 日发布。
此外，OpenAI 开发了 DALL-E，它可以从文本生成图像。OpenAI 最初不允许用户上传包含逼真人脸的图像。后来（在 2022 年第四季度），OpenAI 改变了其政策，允许用户将人脸上传到其在线系统。详情请查看 OpenAI 网页。
OpenAI 还发布了 Embeddings 的公开测试版，这是一种适用于各种机器学习任务的数据格式，描述如下：

### OpenAI

OpenAI 是 Codex 的创建者，Codex 提供了一系列使用自然语言处理技术训练的模型。Codex 的初始版本处于私有测试阶段，更多信息可访问 https://beta.openai.com/docs/engines/instruct-series-beta。

OpenAI 提供了四个统称为“Instruct”系列的模型，这些模型支持 GPT-3 生成自然语言的能力。这些模型将于 2024 年初被弃用，并由更新版本的 GPT-3、Bard 和 GPT-4 取代。

如果你想了解更多关于 OpenAI 提供的功能和服务，请访问以下网站：https://platform.openai.com/overview。

### COHERE

Cohere 是一家初创公司，也是 OpenAI 的竞争对手，其主页位于 https://cohere.ai/。

Cohere 开发前沿的自然语言处理技术，并为多个行业提供商业服务。Cohere 专注于文本分析模型，而非文本生成模型（如基于 GPT 的模型）。Cohere 的创始团队令人印象深刻：CEO Aidan Gomez 是 Transformer 架构的共同发明者之一，CTO Nick Frost 是 Geoff Hinton 的门生。

### HUGGING FACE

Hugging Face 是一个受欢迎的基于社区的开源自然语言处理技术仓库，其主页位于 https://github.com/huggingface。

与 OpenAI 或 Cohere 不同，Hugging Face 并不构建自己的自然语言处理模型。相反，Hugging Face 是一个管理大量开源自然语言处理模型的平台，客户可以对这些模型进行微调，然后部署这些微调后的模型。事实上，Hugging Face 已成为人们协作开发自然语言处理模型的重要场所，因为它为用户提供了大量的大型语言模型。

#### Hugging Face 库

Hugging Face 提供了三个重要的库：datasets、tokenizers 和 transformers。Accelerate 库支持 PyTorch 模型。datasets 库为自然语言处理提供了各种库。tokenizers 库使你能够将文本数据转换为数值。

也许最令人印象深刻的库是 transformers 库，它提供了大量基于 BERT 的预训练模型，可以执行各种自然语言处理任务。Github 仓库可在 https://github.com/huggingface/transformers 获取。

#### Hugging Face 模型中心

Hugging Face 提供了一个模型中心，其中包含大量可在线访问的模型。此外，该网站支持其模型的在线测试，包括以下任务：

- 使用 BERT 进行掩码词补全
- 使用 Electra 进行命名实体识别
- 使用 RoBERTa 进行自然语言推理
- 使用 DistilBERT 进行问答
- 使用 BART 进行摘要
- 使用 GPT-2 进行文本生成
- 使用 T5 进行翻译

请访问以下网站并按照指南操作，以查看“使用 Transformer 写作”的文本生成功能：https://transformer.huggingface.co。

在后续章节中，你将看到 Python 代码示例，展示如何列出所有可用的 Hugging Face 数据集以及如何加载特定数据集。

### AI21

AI21 是一家通过 API 提供专有大型语言模型以支持其客户应用的公司。AI21 当前最先进的模型称为 Jurassic-1（规模与 GPT-3 大致相同），AI21 还在 Jurassic-1 和其他模型之上创建了自己的应用。AI21 当前的应用套件包括可以增强阅读和写作的工具。

Primer 是该领域较早的竞争对手，在 Transformer 发明前两年成立。该公司主要服务于政府和国防领域的客户。

### INFLECTIONAI

一家较新的 AI 公司是 InflectionAI，其令人印象深刻的创始团队包括：

- Reid Hoffman（LinkedIn）
- DeepMind 联合创始人 Mustafa Suleyman
- DeepMind 研究员 Karen Simonyan

InflectionAI 致力于一项具有挑战性的任务：使人类能够以与人类彼此交流大致相同的方式与计算机进行交互。

### ANTHROPIC

Anthropic 由 OpenAI 的前员工于 2021 年创立，其主页位于 https://www.anthropic.com/。

Anthropic 获得了包括 Google 和 Salesforce 在内的一系列公司的重大财务支持。在本书付印之际，Anthropic 发布了 Claude 2 作为 Bard 的竞争对手。

Claude 2 能够总结多达 75,000 字的基于文本的内容，而 Bard 目前的限制是 3,000 字。此外，Claude 2 在律师资格考试的部分内容中获得了 76.5% 的分数，在 Python 编码测试中获得了 71% 的分数。Claude 2 在为用户提供“干净”响应方面的比率也高于 Bard。

本章关于在 AI 领域做出重要贡献的 AI 公司的部分到此结束。下一节将对大型语言模型进行高层次的介绍。

### 什么是提示工程？

我们已经讨论了来自 OpenAI 的文本生成器，如 GPT-3 和 DALL-E 2，来自 AI21 的 Jurassic，以及 Midjourney 和 Stable Diffusion，它们可以执行文本到图像的生成。*提示工程*是指设计基于文本的提示，使基于 AI 的系统能够改进生成的输出，这意味着输出更接近用户希望从 AI 系统中产生的任何内容。打个比方，可以将提示视为类似于教练的角色：他们提供建议和意见，帮助人们在给定任务中表现得更好。

由于提示基于单词，挑战在于学习不同的单词如何影响生成的输出。此外，很难预测系统如何响应给定的提示。例如，如果你想生成一幅风景画，黑暗风景和明亮风景之间的区别是直观的。然而，如果你想要一幅美丽的风景，AI 系统将如何生成相应的图像？正如你可能推测的那样，对于从文本生成图像的 AI 系统来说，具体的单词比抽象或主观的单词更容易处理。为了给前面的例子增加更多细节，你将如何可视化以下图像？

- 一幅美丽的风景
- 一首优美的歌曲
- 一部精彩的电影

尽管提示工程始于文本到图像的生成，但还有其他类型的提示工程，例如基于音频的提示，它解释语音中检测到的强调文本和情感，以及基于草图的提示，它从绘图生成图像。最近关注的焦点涉及用于生成视频的基于文本的提示，这为艺术家和设计师提供了令人兴奋的机会。图像到图像处理的一个示例可在以下网站在线访问：

https://huggingface.co/spaces/fffiloni/stable-diffusion-color-sketch

#### 提示与补全

*提示*是用户提供给大型语言模型的文本字符串，*补全*是用户从大型语言模型接收的文本。提示帮助大型语言模型完成请求（任务），它们的长度可以不同。虽然提示可以是任何文本字符串，包括随机字符串，但提示的质量和结构会影响补全的质量。

可以将提示视为向大型语言模型提供“指导”的机制，甚至可以将其视为一种“指导”大型语言模型提供所需答案的方式。请记住，提示中的令牌数量加上补全中的令牌数量最多为 2,048 个令牌。

#### 提示类型

以下列表包含大型语言模型的知名提示类型：

- 零样本提示
- 单样本提示
- 少样本提示
- 指令提示

*零样本提示*包含任务的描述，而*单样本提示*由完成任务的单个示例组成。正如你可能推测的那样，*少样本提示*由多个示例组成（通常在 10 到 100 个之间）。在所有情况下，都建议对任务或任务进行清晰的描述：更多的任务为 GPT-3 提供更多信息，这反过来可以导致更准确的补全。

T0（代表“零样本”）是一个有趣的大型语言模型：尽管 T0 比 GPT-3（175 GB）小 16 倍（11 GB），但 T0 在语言相关任务上的表现优于 GPT-3。T0 可以在未见过的自然语言处理任务（即对 T0 来说是新的任务）上表现良好，因为它是在包含多个任务的数据集上训练的。

以下链接分别提供了 T0 的 Github 仓库、一个可直接在浏览器中训练 T0 的网页，以及 T0 的 3 GB 版本：

https://github.com/bigscience-workshop/t-zero

正如你可能推测的那样，T0++ 基于 T0，并且它是在 T0 训练的任务集之外的额外任务上训练的。

这里还有一个需要记住的细节：前面列表中的前三个提示也称为*零样本学习*、*单样本学习*和*少样本学习*。

#### 指令提示

*指令提示*用于微调大型语言模型，它们指定了一个格式（由你决定），大型语言模型在响应中应遵循该格式。你可以准备自己的指令提示，也可以访问包含不同模板的提示模板库。

不同的任务，以及不同的数据集。各种提示指令模板是公开可用的，例如以下提供 Llama 提示模板的链接：

https://github.com/devbrones/llama-prompts

https://pub.towardsai.net/llama-gpt4all-simplified-local-Bard-ab7d28d34923

### 反向提示

另一种技术使用反向顺序：输入提示是答案，而响应是与答案相关的问题（类似于一个流行的电视游戏节目）。例如，给定一个法语句子，你可能会问模型：“什么样的英文文本可能产生了这个法语翻译？”

### 系统提示与代理提示

系统提示和代理提示之间的区别经常出现在对话式 AI 系统和聊天机器人设计的背景下。

*系统提示*通常是系统给出的初始消息或提示，用于引导用户他们可以做什么，或设定对交互的期望。它通常作为介绍或引导用户如何进行的方式。以下是一些系统提示的示例：

- “欢迎使用 ChatBotX！你可以问我关于天气、新闻或体育的问题。今天我能为你提供什么帮助？”
- “你好！账户详情请按 1。技术支持请按 2。”
- “你好！输入‘订单’以跟踪你的包裹，或输入‘帮助’以获取协助。”

相比之下，*代理提示*是 AI 模型或代理在交互过程中响应用户输入而生成的消息。它是对话中来回交流的一部分。代理提示引导用户提供更多信息、澄清模糊之处，或推动用户采取特定行动。以下是一些代理提示的示例：

- 用户：“我在找鞋子。”
  代理提示：“好的！你在找男鞋还是女鞋？”
- 用户：“我无法登录。”
  代理提示：“很抱歉听到这个。你能具体说明是密码还是用户名有问题吗？”
- 用户：“给我讲个笑话。”
  代理提示：“为什么鸡要加入乐队？因为它有鼓槌（drumsticks，双关语，也指鸡腿）！”

两者之间的根本区别在于它们的目的和在交互中的位置。系统提示通常出现在交互的开始，为对话设定场景。代理提示则发生在对话过程中，根据用户输入引导对话的方向。

这两种类型的提示对于为用户创造流畅直观的对话体验都至关重要。它们引导用户，并帮助确保系统理解并有效满足用户的需求。

### 提示模板

提示模板是预定义的格式或结构，用于指导模型或系统执行特定任务。它们是生成提示的基础，其中模板的某些部分可以被填充或定制，以产生各种特定的提示。打个比方，提示模板类似于你可以在某些文本编辑器中定义的宏。

提示模板在使用语言模型时特别有用，因为它们提供了一种一致的方式来跨多个任务或数据点查询模型。具体来说，提示模板可以更容易地

- 确保多次查询模型时的一致性
- 促进批处理或自动化
- 减少向模型提问时的错误和差异

举个例子，假设你正在使用一个 LLM，并且你想将英语句子翻译成法语。一个相关的提示模板可以是：

“将以下英语句子翻译成法语：{sentence}”

注意，{sentence} 是一个占位符，你可以用任何英语句子替换它。

你可以使用前面的提示模板来生成特定的提示：

- “将以下英语句子翻译成法语：‘你好，你好吗？’”
- “将以下英语句子翻译成法语：‘我喜欢冰淇淋。’”

如你所见，提示模板使你能够轻松地为不同的句子生成各种提示，而无需每次都重写整个指令。事实上，这个概念可以扩展到更复杂的任务，并且可以根据应用程序包含多个占位符或更复杂的结构。

### 表述不清的提示

在制作提示时，尽可能清晰和具体以引导响应朝向期望的方向至关重要。模糊或含糊的提示可能导致各种各样的响应，其中许多可能对用户实际意图没有用处或不相关。

此外，表述不清的提示通常含糊、模糊或过于宽泛，它们可能导致混淆、误解或 AI 模型给出非特定的响应。以下是一些表述不清的提示示例列表：

1. “告诉我关于那件事。”
   问题：太模糊。指的是哪件“事”？
2. “为什么会发生？”
   问题：没有上下文。讨论的是什么事件或情况？
3. “解释一下东西。”
   问题：太宽泛。应该解释什么具体的“东西”？
4. “做需要做的事。”
   问题：模糊。需要什么具体行动？
5. “我想要信息。”
   问题：不具体。想要什么类型的信息？
6. “你能从那个地方给我拿那个东西吗？”
   问题：“东西”和“地方”都不清楚。
7. “你能告诉我关于某某人的书吗？”
   问题：指代模糊。“他”是谁？
8. “你如何进行这个过程？”
   问题：指的是哪个“过程”？
9. “描述这个主题的重要性。”
   问题：未指定“主题”。
10. “为什么它不好或好？”
    问题：没有上下文。“它”是什么？
11. “帮助解决这个问题。”
    问题：模糊。面临什么具体问题？
12. “完成这项任务需要考虑的事项。”
    问题：模糊。讨论的是什么“任务”？
13. “这个如何工作？”
    问题：缺乏具体性。“这个”是什么？

### 什么是 GEMINI？

Gemini 是 Google 最先进的 LLM，也是 Bard 的基础。Google 计划将 Gemini 集成到其一些其他产品中，例如 YouTube 和 Google Search。

Gemini 有三种尺寸：用于移动设备（如 Pixel 8）的 *Nano*，用于 Bard 的 *Pro*，以及三者中最复杂的 *Ultra*（将于明年推出）。

Gemini 是一个多模态 LLM，可以处理各种类型的输入，包括文本、代码、音频、图像和视频。Gemini 生成了第 3 章和第 4 章中的一些 Python 代码示例，以及第 6 章中所有的 Python 代码示例。然而，Gemini 的一些多模态功能将在稍后时间推出。Gemini 有时也会遭受所谓的“幻觉”，这在 LLM 中很常见。

### Gemini Ultra 与 GPT-4

Google 对 Gemini Ultra 和 OpenAI 的 GPT-4 进行了比较，Ultra 在八项基于文本的测试中有七项优于 GPT-4。此外，Ultra 在十项多模态测试中有十项优于 GPT-4。在许多情况下，Ultra 仅以相当小的优势优于 GPT-4，这意味着这两种 LLM 在功能方面都具有竞争力。请注意，到目前为止，Google 尚未提供 Gemini Pro 或 Gemini Nano 与 GPT-4 的比较。

### Gemini 的优势

正如你可能预料的那样，Gemini 有其优势和劣势，就像任何其他 LLM 一样。本节简要描述 Gemini 的主要优势。

1. *准确性和事实性*：Bard 在包含来自 Google Search 的事实信息的海量文本和代码数据集上进行了训练。这使其能够为事实性问题提供准确可靠的答案。
2. *全面性*：Bard 比其他大型语言模型提供更全面和详细的答案。它从其数据库中检索相关信息，并以清晰简洁的方式呈现。
3. *用户友好的界面*：Bard 拥有用户友好的界面，易于导航和使用。它允许用户编辑他们的问题，对响应进行点赞和点踩，以及在 Web 上搜索信息。
4. *多种响应格式*：Bard 可以生成各种格式的文本，包括诗歌、代码、脚本、音乐作品、电子邮件和信件。这使其具有多功能性，能够适应不同的任务。
5. *免费使用*：Bard 目前免费使用，这使其可以被广大用户访问。

### Gemini 的弱点

上一节讨论了 Gemini 的优势，而本节将简要介绍 Gemini 的主要弱点。

1.  *创造力*：虽然 Bard 可以生成富有创意的文本格式，但它有时缺乏原创性，并且可能重复。它在需要高度想象力和跳出框框思考的任务上表现不佳。
2.  *对话流畅度*：Bard 在对话中可能显得不自然。它的回答可能并不总是流畅，或者不遵循对话的上下文。
3.  *技术知识*：尽管在海量数据集上进行了训练，但 Bard 在处理技术问题或需要特定领域专业知识的任务时可能会遇到困难。
4.  *集成有限*：与 ChatGPT 相比，Bard 与其他应用和服务的集成较少。这限制了其功能性和灵活性。
5.  *可定制性有限*：目前用户定制 Bard 行为或偏好的选项有限。

### 移动设备上的 Gemini Nano

Gemini Nano 具备语法纠正、校对和文本摘要等功能。此外，Android Pixel 8 Pro 的软件更新已可用，以在移动设备上提供对 Gemini Nano 的访问。其他功能将在未来几个月内支持移动设备。

Google 还创建了 Android AICore，这是一个系统服务，可在 Android 设备上提供对 Nano 的访问。该服务支持改进的安全性和模型管理，使您更容易将 AI 集成到 Android 设备中。

### 什么是 BARD？

Bard 已使用 Gemini Pro 进行了更新，Gemini Pro 是 Google 提供的三种 Gemini LLM 之一。请访问以下 URL 访问 Bard：

https://bard.google.com/chat/2d66dfbbf91ab734

目前，Bard 不是多模态的：它仅支持文本提示。此外，Bard 目前仅提供英文版本，未来将扩展其他语言。

Gemini Pro 现已可用于基于云的服务，例如 Google AI Studio 以及 Google Cloud Vertex AI：请访问其各自的主页以获取更多详情。Google 表示，其目标是在 2024 年将 Gemini Ultra 添加到 Bard 中。它将能够处理不同的模态类型，从图像到音频，并且在回答棘手问题时会“更加谨慎地思考”。这个版本将被称为 Bard Advanced。

Google Bard 中的 Gemini Pro 是免费的，无需任何付费或信用系统即可使用。同样，Gemini Nano 也通过免费更新来到了 Pixel 8 Pro 智能手机。

鉴于 Gemini Ultra 更强大的功能，Google 可能会对其收费，类似于 OpenAI 每月收取 20 美元以访问 ChatGPT Plus 的方式。到目前为止，Google 尚未就此发表官方声明：请定期在线查看 Google 的任何更新。

在功能方面，Bard 可以执行多种任务，其中一些列举如下：

-   写诗
-   写文章
-   写代码
-   角色扮演
-   拒绝不当请求

Bard 还提供“提示回复”，即您可以向 Bard 提问的示例。

### BARD 的示例查询和回复

以下部分包含五个提交给 Bard 的各种查询示例，以及 Bard 的详细回复。

#### 示例 1

用户：许多人认为 AI 是危险的。你怎么看？
Bard：AI 是否危险是一个复杂的问题，没有简单的答案。辩论双方都有合理的论点。

**AI 的潜在危险：**

-   **工作替代：** 随着 AI 变得更加复杂，它有可能自动化目前由人类执行的许多任务，导致大规模失业。这可能产生重大的社会和经济后果。
-   **偏见和歧视：** AI 系统可能会继承并放大其训练数据中存在的偏见。这可能导致歧视性结果，特别是在执法、信用评分和招聘等领域。
-   **自主武器：** 开发可以在没有人类干预的情况下运行的自主武器系统引发了伦理和安全担忧。这些武器可能被用于恶意目的或发生故障，造成毁灭性后果。
-   **失控：** 随着 AI 系统变得越来越复杂和强大，我们有可能失去对它们的控制。这可能导致意外后果，甚至是灾难性结果。

**AI 的益处和向善潜力：**

-   **解决全球挑战：** AI 可用于应对世界上一些最紧迫的挑战，例如气候变化、贫困和疾病。通过自动化任务和分析大型数据集，AI 可以帮助我们找到更高效、更有效的解决方案。
-   **改善医疗保健：** AI 有潜力通过提供更准确的诊断、个性化的治疗和改善的患者护理来彻底改变医疗保健。AI 也可用于开发新药和疗法。
-   **增强人类能力：** AI 可用于在教育、研究和创造性工作等多个领域增强人类的智能和能力。这可以带来没有 AI 就不可能实现的突破和创新。
-   **经济繁荣：** AI 可以推动经济增长，创造新的产业和就业机会。通过自动化任务和提高效率，AI 可以帮助企业提高生产力和竞争力。

最终，AI 是危险还是有益，取决于它如何被开发和使用。确保 AI 以负责任和合乎道德的方式开发，并采取保障措施以减轻潜在风险，这一点非常重要。我们还必须关注 AI 的潜在益处，并努力确保它用于造福人类。

考虑关于此问题的各种观点，并就 AI 的未来进行开放和知情的讨论非常重要。通过共同努力，我们可以确保 AI 被用于善举而非伤害。

#### 示例 2

以下是提交给 Bard-3 的另一个查询示例及其详细回复：

> 用户：有哪些方法可以提高你对查询回复的准确性？
Bard：有几种方法可以提高我对查询回复的准确性：

#### 数据：

-   **更大更多样化的数据集：** 在更大更多样化的数据集上进行训练，使我接触到更广泛的语言和信息，提高了我的泛化能力和生成准确回复的能力。
-   **更高质量的数据：** 专注于准确、一致且与特定任务相关的数据，可以显著提升我的性能。
-   **特定领域的数据：** 在与特定领域相关的数据集上对我的训练进行微调，使我能够成为这些领域的专家，并提供更准确和相关的回复。

#### 模型架构：

-   **更复杂的模型：** 利用具有更大深度和容量的更复杂的神经网络架构，可以使我学习更复杂的关系并生成更准确的输出。
-   **集成模型：** 结合多个模型的预测有助于减少偏差并提高整体准确性。
-   **模型正则化技术：** 像 dropout 和权重衰减这样的技术可以防止过拟合并提高模型的泛化能力。

#### 训练和优化：

-   **迁移学习：** 利用在大型数据集上预训练模型获得的知识，可以显著加速我的学习过程，并提高在新任务上的性能。
-   **多任务学习：** 同时在多个相关任务上训练我，可以帮助我学习更具泛化性的表示，并提高所有任务的性能。
-   **主动学习：** 专注于从信息量最大的示例中学习，可以显著提高训练过程的效率和准确性。

#### 评估和反馈：

-   **人类评估：** 通过人类反馈定期评估我的回复，使我能够识别需要改进的领域，并优先开发新功能。
-   **错误分析：** 分析我常犯的错误有助于我理解这些错误的原因，并制定未来避免这些错误的策略。
-   **可解释性和可理解性：** 开发解释我的推理和回复背后原理的技术，可以帮助我建立信任并获得用户对我准确性的信心。

通过不断整合这些策略以及 AI 和语言建模领域的进步，我将努力为您提供越来越准确和信息丰富的回复。

### 示例 3

> 用户：你能举一个奇完全数的例子吗？
Bard：很遗憾，目前尚不清楚奇完全数是否存在。虽然存在无限多个偶完全数，但奇完全数的存在仍然是一个没有确认解决方案的数学问题。

尽管进行了广泛的研究，但至今尚未发现任何奇完全数。数学家们已经证明了与奇完全数相关的几个关键性质，这些性质为其潜在的存在提供了一些线索：

- **奇完全数必须大于10^1500。** 这意味着，如果奇完全数存在，它必须是一个非常大的数。
- **奇完全数不能被105整除。** 这从搜索中排除了大量潜在的候选数。
- **奇完全数必须具有 N ≡ 1 (mod 12) 或 N ≡ 117 (mod 468) 或 N ≡ 81 (mod 324) 的形式。** 这些同余式对奇完全数的可能形式施加了进一步的限制。

虽然这些性质提供了有价值的信息，但它们尚未就奇完全数的存在性给出明确的答案。对奇完全数的寻找仍然是数学研究中一个活跃的领域。

如果你对这个引人入胜的数学问题感兴趣，我鼓励你探索更多关于奇完全数的资源。以下是一些可能有帮助的链接：

- **维基百科关于奇完全数的文章：** https://en.wikipedia.org/wiki/Perfect_number
- **MathWorld关于奇完全数的文章：** https://reference.wolfram.com/language/ref/PerfectNumber.html
- **Numberphile关于奇完全数的视频：** https://m.youtube.com/watch?v=0p1QsPRJcAU

希望这些信息对你有帮助！

### CoPilot (OpenAI/Microsoft)

Microsoft CoPilot 是一款 Visual Studio Code 扩展，同样由 GPT-4 提供支持。GitHub CoPilot 已因其在程序上下文中生成代码块的能力而闻名。此外，微软还在开发 Microsoft 365 CoPilot，截至 2023 年中，其可用日期尚未公布。

然而，微软已经提供了早期演示，展示了 Microsoft 365 CoPilot 的部分功能，包括自动化以下任务：

-   撰写电子邮件
-   总结会议
-   制作 PowerPoint 演示文稿

Microsoft 365 CoPilot 可以分析 Excel 电子表格中的数据，在 PowerPoint 中插入 AI 生成的图像，并生成求职信草稿。微软还将 Microsoft 365 CoPilot 集成到了其一些现有产品中，例如 Loop 和 OneNote。

根据以下文章，微软打算对 Office 365 Copilot 每月收费 30 美元：
https://www.extremetech.com/extreme/microsoft-to-charge-30-per-month-for-ai-powered-office-apps

Copilot 在 2022 年底被逆向工程，相关描述见于网络：
https://thakkarparth007.github.io/copilot-explorer/posts/copilot-internals

以下文章向你展示如何创建一个使用 NextJS、React 和 CoPilot 的 GPT-3 应用程序：
https://github.blog/2023-07-25-how-to-build-a-gpt-3-app-with-nextjs-react-and-github-copilot/

### Codex (OpenAI)

OpenAI Codex 是一个经过微调的基于 GPT3 的大型语言模型，可根据文本生成代码。Codex 为 GitHub Copilot（在前一节中讨论）提供支持。Codex 是在超过 150 GB 的 Python 代码上训练的，这些代码来自超过 5000 万个 GitHub 仓库。

根据 OpenAI 的说法，Codex 的主要目的是加速人类编程，它能够完成近 40% 的请求。Codex 在生成解决简单任务的代码方面往往表现相当出色。访问 Codex 主页以获取更多信息：https://openai.com/blog/openai-codex。

### Apple GPT

2023 年中，苹果宣布了 Apple GPT，这是 OpenAI Bard 的竞争对手。预计实际发布日期为 2024 年。“Apple GPT” 是当前产品的名称，旨在与 Google Bard、OpenAI Bard 和 Microsoft Bing AI 竞争。

简而言之，大型语言模型 PaLM 2 为 Google Bard 提供支持，GPT-4 为 Bard 以及 Bing Chat 提供支持，而 Ajax 则为 Apple GPT 提供支持。Ajax 基于 Google 的 Jax，而 Ajax 这个名字是一个巧妙的组合（也许是 “Apple Jax”？）。

### Claude 2

Anthropic 创建了大型语言模型 Claude 2。Claude 2 不仅可以回答关于特定主题的查询，还可以执行涉及多个文档的搜索、总结文档、创建文档和生成代码。

Claude 2 是 Anthropic 前代产品 Claude 1.3 的改进版，它可以摄取整本书籍，并根据用户的提示生成代码。Claude 2 在竞争功能方面似乎与其竞争对手 Bard 和 GPT-4 相当。

Claude 2 支持 100,000 个 token 的上下文窗口。此外，Claude 2 是在截至 2023 年初的数据上训练的，而 Bard 是在截至 2021 年的数据上训练的。然而，Claude 2 无法搜索网络（与其竞争对手 GPT-4 不同）。请持续关注 Anthropic，你可能会在大型语言模型领域看到更多优秀成果。

### 总结

本章首先讨论了生成式人工智能，以及该领域的一些主要公司，如 Google、OpenAI、Cohere 和 Hugging Face。

此外，你还了解了提示工程，它涉及你可以设计提供给大型语言模型的提示内容的各种方式。

## 第 6 章

### BARD 和 PYTHON 代码

本章包含使用 Bard 执行各种 Python 任务的示例，从生成用于抓取网页的 Python 代码到生成用于计算掷两个或多个骰子所涉及概率的代码。本章中的所有代码示例均由 Bard 生成。你也可以在此网站提交自己的提示给 Bard：
https://bard.google.com/chat
https://blog.google/products/bard/google-bard-try-gemini-ai/

本章的第一部分首先详细介绍了将 CSV 文件上传到 Bard，以及用于处理文本文件和抓取网站的 Python 代码。

本章的第二部分包含用于创建基本聊天机器人和执行数据可视化的 Python 代码。此外，你将学习如何使用 Pandas 生成随机数。

本章的第三部分向你介绍了斐波那契数、OOP（面向对象编程）、异步编程以及如何在 Python 中使用 requests 库。

本章的第四部分向你展示如何使用 PIL 处理图像和处理异常，并介绍了 Python 中的生成器和装饰器。本章的最后一节向你展示如何计算掷两个、三个或四个公平骰子获得特定数字的概率。

通常，用于生成 Python 代码示例的提示具有以下格式：

```
Please generate Python code to render a [specific-graph-name], along with an explanation of the Python code.
```

提示非常简单。它们是一个起点，之后你可以学习如何为 Bard 创建更复杂的提示。

### 用于 BARD 的 CSV 文件

本节向你展示如何使 CSV 文件可供 Bard 生成 Pandas 和 Python 代码示例。以下提示向 Bard 询问有关如何上传 CSV 文件的信息：

#### 示例 1

用户：“我该如何上传 CSV 文件？”
Bard：很抱歉，我无法直接上传文件或与外部系统（如网站或数据库）交互。但是，我可以根据你的具体情况，帮助你了解上传 CSV 文件的一般步骤。
为了帮助我提供最相关的信息，请告诉我：
你打算将 CSV 文件上传到哪里？是特定的网站、应用程序还是软件？
你使用的是什么平台？你是在台式计算机、移动设备还是网络浏览器上？
一旦我有了这些信息，我就可以为你提供有关如何上传 CSV 文件的具体说明。

#### 示例 2

用户：“我想从我的笔记本电脑上传一个 CSV 文件，以便你可以使用它来生成 Pandas 代码和 Python 代码。”
Bard：我很乐意帮助你！要从你的 CSV 文件生成 Pandas 和 Python 代码，我需要访问文件中的数据。以下是一些你可以与我共享 CSV 数据的方法：

1.  复制并粘贴数据：
如果你的 CSV 文件很小，并且数据可以轻松放入剪贴板，你可以简单地将文件的全部内容复制并粘贴到聊天框中。
2.  将 CSV 文件上传到云存储服务：
你可以将 CSV 文件上传到 Google Drive 或 Dropbox 等云存储服务，并与我共享公共链接。
3.  提供在线 CSV 文件的链接：
如果你的 CSV 文件可在线公开访问，你可以简单地与我共享 URL。

一旦你与我共享了数据，我将能够生成所需的 Pandas 和 Python 代码。请指定你在生成代码时希望我考虑的任何其他信息，例如：

你试图执行什么类型的分析？
你是否有任何特定的列或行想要重点关注？
你希望代码具有哪些特定功能？
你提供的信息越多，我就能越好地根据你的具体需求定制代码。

下一节包含一个 Bard 生成的用于抓取网页内容的 Python 代码示例。

### 简单的网页抓取

本节中代码示例的 Python 代码是通过以下 Bard 提示生成的：

> Please generate Python code for scraping a Web page, along with an explanation of the Python code.

清单 6.1 显示了 Bard 生成的用于执行网页抓取的 `bard_web_scraping.py` 的内容。

> 确保你已安装 `BeautifulSoup` 和 `requests` 库，你可以从命令行执行以下操作：

```
pip3 install bs4
pip3 install requests
```

##### 清单 6.1：bard_web_scraping.py

```
import requests
from bs4 import BeautifulSoup

def scrape_titles(url):
    response = requests.get(url)
    soup = BeautifulSoup(response.content, 'html.parser')

    titles = []
    for title in soup.find_all('h2', class_='article-title'):
        titles.append(title.text)

    return titles

# Usage
# titles = scrape_titles('https://dummywebsite.com/articles')
# print(titles)
```

清单 6.1 首先导入 `requests` 和 `BeautifulSoup`，然后是函数 `scrape_titles()`，该函数抓取给定 URL 的内容。此函数使用调用的结果初始化变量 `response`

### 基础聊天机器人

本节代码示例的 Python 代码是通过以下提示词由 Bard 生成的：

> 请生成一个基础聊天机器人的 Python 代码，并附上对 Python 代码的解释。

清单 6.2 展示了 Bard 生成的用于执行网络抓取的 `bard_basic_chatbot.py` 的内容。

##### 清单 6.2：bard_basic_chatbot.py

```python
from bs4 import BeautifulSoup

def chatbot_response(text):
    responses = {
        'hello': 'Hi there!',
        'how are you': 'I am fine, thank you!',
        'bye': 'Goodbye!',
    }

    return responses.get(text.lower(), 'I do not understand that.')

# Usage
response = chatbot_response('Hello')
print(response)  # Output: Hi there!
```

清单 6.2 首先导入了 BeautifulSoup，接着是函数 `chatbot_responses()`，该函数将变量 `responses` 初始化为一个 Python 字典。该函数的最后一部分发出一个 return 语句，该语句将变量 `text` 转换为小写，然后返回 `responses` 字典中与该小写字符串关联的值。如果未找到该字符串，则返回一条免责声明类型的消息。

清单 6.2 的最后部分使用字符串 `Hello`（它是 `responses` 字典中的一个键）调用了函数 `chatbot_response()`。运行清单 6.2 中的代码，你将看到输出 `Hi there!`，这是 `responses` 字典中与键 `Hello` 关联的值。

### 基础数据可视化

本节代码示例的 Python 代码是通过以下提示词由 Bard 生成的：

> 请生成一个简单数据可视化的 Python 代码，并附上对 Python 代码的解释。

清单 6.3 展示了 Bard 生成的用于执行简单数据可视化的 `bard_basic_visualization.py` 的内容。

> 对于此任务，你需要安装 `matplotlib` 库，如下所示：

```
pip3 install matplotlib
```

##### 清单 6.3：bard_basic_visualization.py

```python
# Here's Python code for a simple data visualization using
# the Matplotlib library:
import matplotlib.pyplot as plt

# Sample data
years = [2018, 2019, 2020, 2021, 2022]
temperatures = [14.5, 15.2, 16.1, 17.3, 18.2]

# Create the plot
plt.plot(years, temperatures)

# Add labels and title
plt.xlabel("Year")
plt.ylabel("Average Temperature (°C)")
plt.title("Average Temperature in a City from 2018 to 2022")

# Show the plot
plt.show()

"""
Explanation:
    Import library:
        We import the matplotlib.pyplot library as plt for convenience.

    Sample data:
        We define two lists:
            years: A list of years from 2018 to 2022.
            temperatures: A list of average annual temperatures for the corresponding years.

    Create the plot:
        plt.plot(years, temperatures) creates a line plot with years on the x-axis and temperatures on the y-axis.

    Add labels and title:
        We use plt.xlabel, plt.ylabel, and plt.title to add descriptive labels and a title to the plot.

    Show the plot:
        Finally, plt.show displays the generated plot on the screen.
"""
```

这段代码创建了一个格式最简单的基础折线图。Matplotlib 提供了多种自定义选项，可用于进一步增强可视化效果，例如：

-   更改绘图样式和颜色
-   添加网格线和图例
-   调整坐标轴限制和刻度标记
-   创建不同类型的图表，如条形图、散点图和饼图

你可以查阅 Matplotlib 的详尽文档，获取更多信息和关于创建更复杂、更具视觉吸引力的数据可视化的教程。

运行清单 6.3 中的代码，你将看到图 6.1 所示的折线图。

![通过 Matplotlib 渲染的折线图](img/7a9c7c6b91b8611dc3e8996de66f0b2f_176_0.png)

**图 6.1** 通过 Matplotlib 渲染的折线图

### 基础 Pandas

Pandas 是一个功能强大的数据操作库。请务必通过命令行使用以下命令安装 Pandas：

```
pip3 install pandas
```

本节代码示例的 Python 代码是通过以下提示词由 Bard 生成的：

> 请生成读取 CSV 文件，然后使用 Pandas 计算 CSV 文件中某一列平均值的 Python 代码，并附上对 Python 代码的解释。

清单 6.4 展示了 Bard 生成的用于读取 CSV 文件内容，然后计算数据行子集中某一列平均值的 `bard_basic_pandas.py` 的内容。

##### 清单 6.4：bard_basic_pandas.py

```python
# Python Code for Calculating Mean of a CSV Column with Pandas
import pandas as pd

# Define the CSV file path
file_path = "your_file_path.csv"
file_path = "titanic.csv"

# Read the CSV file into a Pandas DataFrame
df = pd.read_csv(file_path)

# Choose the column to calculate the mean of
column_name = "your_column_name"
column_name = "age"

# Calculate the mean of the chosen column
mean = df[column_name].mean()

# Print the result
print(f"Mean of '{column_name}': {mean}")

"""
Explanation:

    Import library:
        We import the pandas library as pd for convenience.

    Define file path:
        Replace "your_file_path.csv" with the actual path to your CSV file.

    Read CSV file:
        pd.read_csv(file_path) reads the CSV file into a Pandas DataFrame named df.

    Choose column:
        Replace "your_column_name" with the name of the column you want to calculate the mean of.

    Calculate mean:
        df[column_name].mean() calculates the mean of the chosen column.

    Print result:
        The code prints a message showing the mean value for the chosen column.
"""
```

这段代码利用了 Pandas 的功能，可以高效地读取 CSV 文件、访问特定列并执行数据计算。它提供了一种简洁明了的方式来分析 CSV 文件并从中提取洞察。

运行清单 6.4 中的代码，你将看到以下单行输出：

```
Mean of 'age': 29.8811345124283
```

### 生成随机数据

在本节中，我们将生成一个随机数列表并计算它们的平均值和标准差。本节代码示例的 Python 代码是通过以下提示词由 Bard 生成的：

> 请生成生成一个随机数列表，然后计算它们的平均值和标准差的 Python 代码，并附上对 Python 代码的解释。

清单 6.5 展示了 Bard 生成的用于创建一组随机数，然后显示这些数字的内容以及它们的平均值和标准差的 `bard_random_numbers.py` 的内容。

##### 清单 6.5：bard_random_numbers.py

```python
import random

# Define number of samples
num_samples = 100

# Generate random numbers
random_numbers = [random.random() for _ in range(num_samples)]

# Calculate mean
mean = sum(random_numbers) / num_samples

# Calculate standard deviation
variance = sum([(x - mean)**2 for x in random_numbers]) / (num_samples - 1)
standard_deviation = variance**0.5

# Print results
print(f"Mean: {mean:.4f}")
print(f"Standard deviation: {standard_deviation:.4f}")

"""
Explanation:

    Import library:
        We import the random library to access its random number generator functions.

    Define number of samples:
        num_samples specifies how many random numbers to generate.

    Generate random numbers:
        A list comprehension iterates num_samples times and uses random.random() to generate random numbers between 0 and 1.

    Calculate mean:
        We calculate the mean by summing all random numbers and dividing by their total count.

    Calculate variance and standard deviation:
        The code iterates over each number, calculates its squared deviation from the mean, and then sums these values.
        This sum is divided by num_samples - 1 to obtain the unbiased sample variance.
        Finally, the square root of the variance is calculated to get the standard deviation.

    Print results:
        The code prints the mean and standard deviation with four decimal places for better precision.
"""
```

这段代码演示了如何使用基本的 Python 函数和数学公式生成随机数并计算其统计量。若要进行更复杂的统计分析，你可以探索 NumPy 和 SciPy 等其他库。

### 递归：斐波那契数

斐波那契数列是使用递归解决的经典问题示例。每个斐波那契数都是前两个斐波那契数之和。

本节代码示例的 Python 代码是通过以下提示词为 Bard 生成的：

```
Please generate Python code to generate Fibonacci numbers,
along with an explanation of the Python code.
```

清单 6.6 展示了 `bard_fibonacci.py` 的内容，向你展示如何使用递归计算第 n 个斐波那契数。

##### 清单 6.6：bard_fibonacci.py

```python
# There are two common ways to generate Fibonacci numbers
# in Python:
# 1. Recursive approach:

def fibonacci(n):
    """
    This function calculates the nth Fibonacci number
    recursively.
    """
    if n <= 1:
        return n
    else:
        return fibonacci(n-1) + fibonacci(n-2)

# Generate the first 10 Fibonacci numbers
for i in range(10):
    print(fibonacci(i))
```

解释：

此代码定义了一个函数 `fibonacci(n)`，它接受一个整数 `n` 并返回第 n 个斐波那契数。基本情况是 `n <= 1`，此时第 n 个斐波那契数就是 `n` 本身。否则，函数会递归调用自身，以 `n-1` 和 `n-2` 作为参数来计算前两个斐波那契数并求和。循环从 0 迭代到 9，并调用 `fibonacci(i)` 来生成并打印前 10 个斐波那契数。

这种方法在概念上很简单，但由于重复计算，对于较大的 `n` 值可能效率低下。

```python
# 2. Iterative approach:
def fibonacci(n):
    """
    This function calculates the nth Fibonacci number
    iteratively.
    """
    a, b = 0, 1
    for i in range(n):
        a, b = b, a + b
    return a

# Generate the first 10 Fibonacci numbers
for i in range(10):
    print(fibonacci(i))
```

解释：

此代码也定义了一个函数 `fibonacci(n)`。它使用两个变量 `a` 和 `b` 来存储前两个斐波那契数。循环迭代 `n` 次，通过将 `a` 和 `b` 相加来更新它们，以得到下一个斐波那契数。最后，函数返回 `a` 的值，它代表第 n 个斐波那契数。

对于较大的 `n` 值，这种方法更高效，因为它避免了不必要的重复计算。

两种方法各有优缺点。选择最适合你需求和需要生成的斐波那契数大小的方法。

运行清单 6.6 中的代码，你将看到以下斐波那契数列表，其中第一组数字由清单 6.6 中的 Python 生成器产生，第二组数字通过迭代解决方案生成：

```
0
1
1
2
3
5
8
13
21
34
0
1
1
2
3
5
8
13
21
34
```

### 生成 Python 类

本节代码示例的 Python 代码是通过以下提示词为 Bard 生成的：

> Please generate Python code to illustrate how to define a simple Python class, along with an explanation of the code.

清单 6.7 展示了 `bard_python_oop.py` 的内容，它生成了一个模拟两个玩家可以得分的初级 Python 类。

##### 清单 6.7：bard_python_oop.py

```python
class MyClass:
    """
    This is a simple Python class example.
    """

    # Class attributes
    name = "MyClass"
    version = 1.0

    # Constructor
    def __init__(self, attribute1, attribute2):
        self.attribute1 = attribute1
        self.attribute2 = attribute2

    # Method to print class information
    def print_info(self):
        print(f"Class name: {self.name}")
        print(f"Class version: {self.version}")
        print(f"Attribute 1: {self.attribute1}")
        print(f"Attribute 2: {self.attribute2}")

# Create an instance of the class
my_object = MyClass("Value 1", "Value 2")

# Access class attributes
print(f"Class name (attribute): {my_object.name}")

# Call class method
my_object.print_info()
```

解释：

类定义：代码首先使用 `class` 关键字定义了一个名为 `MyClass` 的类。该类通过一个文档字符串记录其用途。

类属性：定义了两个类属性：`name` 和 `version`。这些属性由类的所有实例共享。

构造函数：`__init__` 方法是类的构造函数。它接受两个参数（`attribute1` 和 `attribute2`）并将它们赋值给实例属性。

类方法：在类内定义了一个名为 `print_info` 的方法。此方法可用于打印有关类及其属性的信息。

创建实例：使用 `MyClass` 构造函数创建了 `MyClass` 类的一个实例，并为 `attribute1` 和 `attribute2` 赋值。

访问类属性：访问并打印了 `my_object` 实例的 `name` 属性。

调用类方法：调用了 `my_object` 实例的 `print_info` 方法，以打印有关类及其属性的信息。

此示例演示了 Python 类的基本结构和功能。你可以通过添加额外的属性、方法和功能来扩展此示例，以创建更复杂和更高级的类。

运行清单 6.7 中的代码，你将看到以下输出：

```
Class name (attribute): MyClass
Class name: MyClass
Class version: 1.0
Attribute 1: Value 1
Attribute 2: Value 2
```

### 异步编程

此代码示例通过模拟两个并发运行的任务来演示异步编程。本节代码示例的 Python 代码是通过以下提示词为 Bard 生成的：

> Please generate Python code to simulate two tasks running simultaneously, along with an explanation of the Python code.

清单 6.8 展示了 `bard_async_example.py` 的内容，这是 Bard 基于上述提示词生成的。

##### 清单 6.8：bard_async_example.py

```python
# Here are two ways to simulate two tasks running
# simultaneously in Python:

import time
import threading

def task1():
    """
    Simulates a task that takes 2 seconds to complete.
    """
    print("Task 1 started")
    time.sleep(2)
    print("Task 1 finished")

def task2():
    """
    Simulates a task that takes 3 seconds to complete.
    """
    print("Task 2 started")
    time.sleep(3)
    print("Task 2 finished")

# Create and start threads
thread1 = threading.Thread(target=task1)
thread2 = threading.Thread(target=task2)

thread1.start()
thread2.start()

# Wait for both threads to finish
thread1.join()
thread2.join()

print("Both tasks finished!")
```

解释：

导入：导入 `time` 以在任务中引入延迟。导入 `threading` 以创建和管理线程。

任务函数：将 `task1` 和 `task2` 定义为分别模拟耗时 2 秒和 3 秒的任务的函数。

创建线程：`threading.Thread(target=task1)` 创建一个线程对象，启动时将运行 `task1` 函数。`threading.Thread(target=task2)` 创建一个线程对象，启动时将运行 `task2` 函数。

启动线程：`thread1.start()` 启动与 `task1` 关联的线程对象。`thread2.start()` 启动与 `task2` 关联的线程对象。

连接线程：`thread1.join()` 等待 `task1` 线程完成后再继续。`thread2.join()` 等待 `task2` 线程完成后再继续。

完成消息：一旦两个线程都完成，就会打印一条消息。

此代码演示了如何使用 Python 线程模拟两个同时运行的任务。这允许你对并发过程建模，并在不阻塞主程序流的情况下执行独立任务。

运行清单 6.8 中的代码，你将看到以下类型的输出：

```
Task 1 started
Task 2 started
Task 1 finished
Task 2 finished
Both tasks finished!
```

### 在 Python 中使用 Requests

`requests` 库提供了一种直观的方式来发送 HTTP 请求。这里，我们从给定的 API URL 获取数据，并使用键提取特定信息。

本节代码示例的 Python 代码是通过以下提示词为 Bard 生成的：

> Please generate Python code to perform a Web request in order to fetch the contents of a Web page, along with an explanation of the Python code.

清单 6.9 展示了 `bard_requests_example.py` 的内容，它演示了使用 Python `requests` 库从 API 获取数据并提取特定信息的 Web API 交互。

##### 清单 6.9：bard_requests_example.py

```python
import requests

def fetch_api_data(api_url, key):
    response = requests.get(api_url)
    response.raise_for_status()
    data = response.json()
    return data.get(key, None)
```

## 用法
# 将虚构的 URL 替换为真实的 URL：
# result = fetch_api_data('https://api.sampleendpoint.com/data', 'desired_key')
# print(result)

清单 6.9 以一个 `import` 语句开始，然后 `fetch_api()` 函数检索指定 URL 的内容。该函数调用 `get()` 方法，然后用 JSON 格式的返回字符串初始化变量 `data`。

清单 6.9 的下一部分用调用函数 `fetch_api_data()` 的返回值初始化变量 `result`。在启动代码之前，你必须将虚构的 URL 替换为有效的 URL，并为 `desired_key` 提供一个合法的值。

### 使用 PIL 进行图像处理

Python Imaging Library (PIL) 允许执行大量的图像处理任务。本节中的代码示例对文件 `sample3.png` 执行了若干转换。

本节代码示例的 Python 代码是通过以下提示为 Bard 生成的：

> 请生成用于执行图像处理的 Python 代码，并附上对 Python 代码的解释。

清单 6.10 展示了 `bard_image_processing.py` 的内容，向你展示如何打开图像、应用灰度滤镜并保存结果。（如果你尚未安装 Pillow 库——PIL 的一个分支——你需要先安装它。）

##### 清单 6.10：bard_image_processing.py

```python
# 遗憾的是，提供通用的 Python 图像处理代码
# 需要更多关于你想要完成的具体任务的信息。
# 不同的图像处理任务涉及不同的库和技术。

# 然而，我可以提供一个使用 PIL 库进行
# Python 图像处理的示例，以演示基本的工作流程：
from PIL import Image

# 定义图像路径
image_path = "sample3.png"

# 打开图像
image = Image.open(image_path)

# 将图像转换为灰度
grayscale_image = image.convert("L")

# 显示原始图像和灰度图像
image.show()
grayscale_image.show()

"""
解释：
    导入库：
        我们从 PIL 库导入 Image 类用于图像操作。

    定义图像路径：
        将 "your_image_path.jpg" 替换为你的图像文件的实际路径。

    打开图像：
        Image.open(image_path) 打开由路径指定的图像。

    转换为灰度：
        image.convert("L") 将图像转换为灰度模式。

    显示图像：
        image.show() 和 grayscale_image.show() 分别显示原始图像和灰度图像。
这是一个简单的图像处理示例。你可以使用 PIL 和其他库（如 OpenCV）来执行更复杂的任务，例如：
    应用滤镜和效果
    检测对象和特征
    图像分割
    生成新图像
    分析图像统计信息

要为你的特定图像处理任务生成代码，请提供更多关于所需功能和你想要实现的图像操作类型的详细信息。
"""
```

启动清单 6.10 中的代码，它将生成图 6.2 和图 6.3 中所示的图像。

![原始图像。](img/7a9c7c6b91b8611dc3e8996de66f0b2f_187_0.png)

**图 6.2** 原始图像。

图 6.3 展示了由清单 6.13 中第二个代码块生成的图像。

![灰度图像。](img/7a9c7c6b91b8611dc3e8996de66f0b2f_188_0.png)

**图 6.3** 灰度图像。

### 异常处理

异常处理对于健壮的程序至关重要。本节代码示例的 Python 代码是通过以下提示为 Bard 生成的：

> 请生成用于执行异常处理的 Python 代码，并附上对 Python 代码的解释。

在这个例子中，我们定义了一个自定义异常，并展示了它的用法和处理方式。清单 6.11 向你展示如何在 Python 中执行自定义异常处理。

##### 清单 6.11：bard_exception_handling.py

```python
# 这是演示异常处理的 Python 代码及解释：
try:
    # 可能引发异常的代码
    number = int(input("Enter a number: "))

    # 对数字执行一些操作
    result = 10 / number
    print(f"Result: {result}")

except ValueError:
    # 处理无效输入
    print("Error: Please enter a valid number.")

except ZeroDivisionError:
    # 处理除以零的情况
    print("Error: Cannot divide by zero.")

finally:
    # 无论是否发生异常，始终执行此块
    print("This block is always executed.")

"""
解释：
    try 块：
        此块包含可能引发异常的代码。
        在本例中，我们读取用户输入并尝试将其转换为整数。

    except 块：
        这些块处理 try 块中可能发生的具体异常。
        except ValueError 块处理用户输入无法转换为整数的情况。
        except ZeroDivisionError 块处理用户输入 0 导致除以零的情况。
        每个 except 块都可以定义自己的代码来处理特定的异常。

    finally 块：
        此块始终执行，无论是否发生异常。
        它通常用于执行清理任务或关闭在 try 块中打开的资源。

此代码演示了 Python 中的基本异常处理。你可以根据需要使用不同的异常类型，并为每种情况提供更具体的处理逻辑。记住使用适当的 try/except 块来处理潜在的错误，并确保你的代码在不同条件下都能稳健运行。
"""
```

启动清单 6.11 中的代码，你将看到以下输出。

Caught an exception: This is a custom exception!

### Python 中的生成器

生成器允许惰性求值，动态生成值，而无需将整个序列存储在内存中。本节代码示例的 Python 代码是通过以下提示为 Bard 生成的：

> 请生成使用 Python 生成器来生成斐波那契数的 Python 代码，并附上对 Python 代码的解释。

清单 6.12 向你展示了 `bard_generator_fibonacci.py` 的内容，向你展示如何在 Python 中定义一个生成斐波那契数的生成器。

##### 清单 6.12：bard_generator_fibonacci.py

```python
def fibonacci_generator(): # 见下方注释
    """
    使用生成器函数生成斐波那契数。

    此函数使用生成器函数实现斐波那契数列。它避免了将所有计算出的斐波那契数存储在内存中，使其对于大数值更高效。

    Yields:
        每个连续的斐波那契数。
    """
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

# 使用示例
fib_numbers = fibonacci_generator()

for _ in range(10):
    print(next(fib_numbers))
```

启动清单 6.12 中的代码，你将看到以下输出：

```
0
1
1
2
3
5
8
13
21
34
```

一个有趣的观察是，当 Bard 第一次被提示生成清单 6.12 中的代码时，代码的第一行向函数传递了一个参数，如下所示：

```python
def fibonacci_generator(n):
```

使用前面代码片段的代码只返回每个斐波那契数的值 0。然而，当第二次提交相同的提示时，生成了正确的代码。尽管 Bard 大多数时候都能生成正确的代码（事实上，本书的所有其他代码示例都是正确的），但你可能会遇到类似的情况。

### 用两个骰子掷出 7 或 11

本节包含与 Bard 的对话，以确定用两个均匀骰子掷出 7 或 11 的概率。该解释是通过以下提示为 Bard 生成的：

> 用户：假设我掷两个公平的骰子，如果点数之和是 7 或 11 我就赢。我获胜的概率是多少，请提供解释。

Bard：要解决这个问题，我们需要计算用两个公平骰子掷出 7 或 11 的概率。

掷两个骰子总共有 36 种可能的结果，因为每个骰子有 6 个面，它们的值的任何组合都可能发生。

计算掷出 7 的概率：
有 6 种方法可以掷出总和为 7：

- 1 + 6
- 2 + 5
- 3 + 4
- 4 + 3
- 5 + 2
- 6 + 1

因此，掷出 7 的概率是：
P(7) = 掷出 7 的方法数 / 总结果数 = 6 / 36

计算掷出 11 的概率：
有 2 种方法可以掷出总和为 11：

- 5 + 6
- 6 + 5

因此，掷出 11 的概率是：
P(11) = 掷出 11 的方法数 / 总结果数 = 2 / 36

计算获胜的概率：
由于我们掷出 7 或 11 就获胜，我们需要将这两个事件的概率相加。

P(获胜) = P(7) + P(11)
P(获胜) = 6/36 + 2/36
P(获胜) = 8/36

因此，获胜的概率是 8/36，可以简化为 2/9。

### 用三个骰子掷出 7 或 11

本节包含与 Bard 的对话，以确定用三个均匀骰子掷出 7 或 11 的概率。该解释是通过以下提示为 Bard 生成的：

> 用户：假设我掷三个公平的骰子，如果点数之和是 7 或 11 我就赢。我获胜的概率是多少，请提供解释。

Bard：要计算这种情况下的获胜概率，我们需要考虑获胜结果的数量，并将其与掷三个骰子时所有可能结果的总数进行比较。

计算总结果数：每个骰子有6个面，当投掷三个骰子时，一个骰子的每个面都可以与其他两个骰子的任意面组合。因此，可能的总结果数为：

总结果数 = 6^3 = 216

计算获胜结果数：有两种获胜场景：掷出总和为7或总和为11。

掷出总和为7：有15种方式掷出总和为7：

- 1 + 1 + 5
- 1 + 2 + 4
- 1 + 3 + 3
- 1 + 4 + 2
- 1 + 5 + 1
- 2 + 1 + 4
- 2 + 2 + 3
- 2 + 3 + 2
- 2 + 4 + 1
- 3 + 1 + 3
- 3 + 2 + 2
- 3 + 3 + 1
- 4 + 1 + 2
- 4 + 2 + 1
- 5 + 1 + 1

掷出总和为11：有27种方式掷出总和为11：

- 1 + 5 + 5
- 1 + 6 + 4
- 2 + 4 + 5
- 2 + 5 + 4
- 2 + 6 + 3
- 3 + 3 + 5
- 3 + 4 + 4
- 3 + 5 + 3
- 3 + 6 + 2
- 4 + 2 + 5
- 4 + 3 + 4
- 4 + 4 + 3
- 4 + 5 + 2
- 4 + 6 + 1
- 5 + 1 + 5
- 5 + 2 + 4
- 5 + 3 + 3
- 5 + 4 + 2
- 5 + 5 + 1
- 6 + 1 + 4
- 6 + 2 + 3
- 6 + 3 + 2
- 6 + 4 + 1
- 6 + 5 + 5
- 6 + 6 + 6

计算获胜概率：我们需要确定获胜结果的总数，然后除以可能的总结果数。

总获胜结果数 = 掷出7的方式数 + 掷出11的方式数 = 15 + 27 = 42
获胜概率 = 总获胜结果数 / 总结果数 = 42/216
P(获胜) = 7/36

因此，在此场景下获胜的概率为7/36。

### 用四个骰子掷出7或11

本节包含与Bard的对话，以确定用四个均匀骰子掷出7或11的概率。该解释是通过以下提示为Bard生成的：
用户：假设我掷四个公平的骰子，如果点数之和为7或11则我获胜。我获胜的概率是多少，请提供解释。
Bard：解决这个问题需要计算掷四个骰子时得到总和为7或11的概率。
总可能结果数：每个骰子有6个面，掷四个骰子产生6 * 6 * 6 * 6 = 1296种可能结果。
获胜结果：

#### 1. 总和为7：
有21种方式得到总和为7：
- 1 + 1 + 1 + 4
- 1 + 1 + 2 + 3
- 1 + 1 + 3 + 2
- 1 + 2 + 1 + 3
- 1 + 2 + 2 + 2
- 1 + 3 + 1 + 2
- 1 + 3 + 2 + 1
- 2 + 1 + 1 + 3
- 2 + 1 + 2 + 2
- 2 + 2 + 1 + 2
- 3 + 1 + 1 + 2
- 3 + 1 + 2 + 1
- 4 + 1 + 1 + 1

#### 2. 总和为11：
有39种方式得到总和为11：
- 1 + 5 + 5 + 5
- 1 + 6 + 4 + 4
- 1 + 6 + 5 + 3
- 2 + 4 + 5 + 5
- 2 + 5 + 4 + 5
- 2 + 5 + 5 + 4
- 2 + 6 + 3 + 4
- 2 + 6 + 4 + 3
- 3 + 3 + 5 + 5
- 3 + 4 + 4 + 5
- 3 + 4 + 5 + 4
- 3 + 5 + 3 + 5
- 3 + 5 + 4 + 4
- 3 + 5 + 5 + 3
- 3 + 6 + 2 + 4
- 3 + 6 + 3 + 3
- 3 + 6 + 4 + 2
- 4 + 2 + 5 + 5
- 4 + 3 + 4 + 5
- 4 + 3 + 5 + 4
- 4 + 4 + 3 + 5
- 4 + 4 + 4 + 4
- 4 + 4 + 5 + 3
- 4 + 5 + 2 + 5
- 4 + 5 + 3 + 4
- 4 + 5 + 4 + 3
- 5 + 1 + 5 + 5
- 5 + 2 + 4 + 5
- 5 + 2 + 5 + 4
- 5 + 3 + 3 + 5
- 5 + 3 + 4 + 4
- 5 + 3 + 5 + 3
- 5 + 4 + 2 + 5
- 5 + 4 + 3 + 4
- 5 + 4 + 4 + 3
- 5 + 5 + 1 + 5
- 5 + 5 + 2 + 4
- 5 + 5 + 3 + 3

总获胜结果数：
将两个总和的获胜结果相加：21 + 39 = 60
获胜概率：
将总获胜结果数除以总可能结果数：
P(获胜) = 60 / 1296 = 5 / 108
因此，在此场景下获胜的概率为5/108。

### 均值和标准差

请计算集合 S = {9, 2, -8, 17, 4, 37} 中数字的均值和标准差，并提供详细信息。
清单6.16展示了Bard生成的用于计算一组数字的均值和标准差的`bard_mean_std.py`的内容。

##### 清单6.16：bard_mean_std.py

```python
import numpy as np

#请生成Python代码来计算集合S = {9,2,
#-8,17,4,37}中数字的均值和标准差，并提供详细信息。

# 定义集合S
S = {9, 2, -8, 17, 4, 37}

# 导入统计库
import statistics

# 计算均值
mean = statistics.mean(S)
print(f"Mean: {mean}")

# 计算标准差
std_dev = statistics.stdev(S)
print(f"Standard deviation: {std_dev}")

"""
解释：
    导入库：
        我们导入statistics库，它提供了计算各种统计量的函数。
    定义集合：
        我们定义包含给定数字的集合S。
    计算均值：
        我们使用statistics.mean(S)函数来计算集合中所有元素的平均值。
    计算标准差：
        我们使用statistics.stdev(S)函数来计算集合中元素的标准差。
    打印结果：
        我们打印计算出的均值和标准差，并附带描述性信息。

这段代码提供了一种简洁高效的方式来计算Python中集合的均值和标准差。
"""
```

运行清单6.16中的代码，你将看到以下输出：

```
Mean: 10.166666666666666
Standard deviation: 15.510211689937268
```

### 总结

本章包含Bard生成的基于Python的各种任务解决方案。第一组任务涉及网络爬虫和基于文件的操作等任务。

然后你学习了使用一个流行的基于Python的开源库Matplotlib进行数据可视化。此外，你学习了如何使用递归来计算斐波那契数，接着是一个使用生成器计算斐波那契数的例子。

你还看到了一个如何与Bard交互以调试清单6.10和清单6.11中Bard生成的代码示例的例子。

此外，你学习了如何在Python中执行图像处理，这涉及对PNG文件的多次变换。你看到了如何在Python中定义自定义异常处理程序，以及如何在Python中使用生成器。

你看到了如何计算一组数字的均值和标准差。最后，你学习了如何计算投掷2个、3个或4个均匀骰子得到给定数字的概率。

## 索引

**A**
AI21, 140
Anthropic, 140
Apple GPT, 156

**B**
Bard Advanced, 147
布尔运算符, 43
`break/continue/pass`语句, 42

**C**
`chr()`函数, 12–13
Claude 2, 141, 156
Codex, 156
Cohere, 139
命令行参数, 27–29
比较运算符, 42–43
编译时检查, 10
条件语句, 41
对话式AI, 135–136

**D**
数据类型, 10–11
日期相关函数, 23–24
DeepMind, 137–138
字典
- 检查键, 77
- 创建和显示, 76–77
- 数据插值, 78
- 删除键, 77
- 函数和方法, 78
- 遍历, 77–78
- 多字典, 79–80
- `%`运算符, 78–79
- `OrderedDict`, 79
- 排序, 79

**E**
`easy_install`和`pip`, 1–2
异常处理, 24–26

**G**
Gemini, 146
- 移动设备上的Nano, 147
- 优势, 146
- Ultra与GPT-4对比, 146
- 劣势, 147
生成对抗网络（GANs）, 134
生成式AI
- 艺术和音乐创作, 134
- 挑战, 134
- Cohere, 139
- 与对话式AI对比, 135–136
- 创作与分类, 134
- 数据增强, 135
- DeepMind
    - 与游戏, 137–138
    - Player of Games算法, 138
- 多样化输出, 134
- 药物发现, 135
- 特征, 133–134
- GANs, 134
- Gemini, 136–137

## 索引

### A
- 图像合成，135
- OpenAI，138–139
- 循环神经网络，134
- 风格迁移，135
- 文本生成，135
- 无监督学习，134
- 变分自编码器，134

### B
- 谷歌Bard，147–148
- 替代方案
    - Pi，154–155
    - YouChat，154
- 计算数字、大写和小写字母的数量，82–85
- Pandas DataFrame
    - 与柱状图，126–128
    - 使用随机值，124–126
    - 与统计，128–131
- Python代码示例
    - 异步编程，169–171
    - 基础聊天机器人，160–161
    - 基础Pandas，163–164
    - CSV文件，158–159
    - 数据可视化，161–162
    - 异常处理，174–175
    - 斐波那契数、递归，166–168
    - 生成随机数，164–166
    - 生成器，175–176
    - 使用PIL进行图像处理，172–174
    - 均值和标准差，182–183
    - 掷出7或11的概率，176–182
    - Python类，168–169
    - 队列实现，85–86
    - requests库，171–172
    - 栈实现，87–89
    - 网页抓取，159–160
- 查询与响应，148–154
- 与基本操作，57–59
- 冒泡排序，63
- 表达式，62
- 与筛选相关的操作，60–61
- 遍历配对，67
- join()方法，62–63
- 与列表相关的函数，68–69
- 矩阵，71–72
- NumPy库，72–73
- NumPy
    - 将元素加倍，96
    - 与指数运算，96–97
- range()函数，63–65
- reverse()和sort()方法，59–60
- 排序操作，61–62
- split()函数，66
- 栈和队列，69–70
- 基于向量的操作，70–71
- 词频统计，66–67

### H
- Hugging Face
    - 库，139
    - 模型中心，140

### I
- InflectionAI，140
- IPython，2–3

### L
- 列表
    - 与算术运算，60
    - 数组与append()函数，65–66

### M
- 微软CoPilot，155

### N
- NumPy
    - 数组，92–93
    - 向数组追加元素，94–95
    - 与指数运算，97
    - 数学运算与，98
    - 元素乘法，95–96
    - 与向量运算，100
    - 与点积，101–102
    - 特性，92
    - 列表
        - 将元素加倍，96
        - 与指数运算，96–97
    - 循环，93–94
    - 方法，99–100
    - 向量范数，102–103
    - np.linspace()方法，105
    - np.mean()和np.std()方法，105–106
    - 与其他运算，103
    - reshape()方法，104–105
    - 数组的“-1”子范围，99
    - 向量的“-1”子范围，98–99

### O
- OpenAI，138–139，156

### P
- Pandas
    - 数据框
        - 布尔运算，110
        - 合并，112–114
        - 与CSV文件，117–119
        - 与数据清洗任务，107–108
        - 使用数据框进行数据操作，114–117
        - 与Excel电子表格，119
        - 特性，107
        - 带标签的，108–109
        - 数值型，109–110
        - 与随机数，111–112
        - 与散点图，121–122
        - 在数据框中选择、添加和删除列，119–121
        - 与统计，122–123
        - 转置，111
    - 安装，107
    - 单行命令，123–124
- 游戏玩家算法，138
- 提示工程，141
    - 与补全，142
    - 少样本提示，142
    - 指令提示，142–143
    - 单样本提示，142
    - 表述不清的提示，144–145
    - 提示模板，144
    - 反向提示，143
    - 系统提示与代理提示，143–144
    - 零样本提示，142
- Python
    - 参数与形参，46–47
    - 算术运算，11–12
    - Bard
        - 计算数字、大写和小写字母的数量，82–85
        - 队列的Python代码，85–86
        - 栈的Python代码，87–89
    - 布尔运算符，43
    - break/continue/pass语句，42
    - chr()函数，12–13
    - 命令行参数，27–29
    - 比较运算符，42–43
    - 编译时检查，10
    - 条件语句，41
    - 数据类型，10–11
    - 日期相关函数，23–24
    - 字典
        - 检查键，77
        - 创建与显示，76–77
        - 数据插值，78
        - 删除键，77
        - 函数与方法，78
        - 遍历，77–78
        - 多字典，79–80
        - %运算符，78–79
        - OrderedDict，79
        - 排序，79
    - 异常处理，24–26
    - format()函数，12
    - 数字格式化，13–14
    - Fraction()函数，14
    - 可变数量参数的函数，50–51
    - 处理用户输入，26–27
    - help()和dir()函数，9–10
    - 标识符，5
    - 安装，3
    - join()函数，40
    - lambda表达式，51–52
    - lambda函数，51–52
    - 启动，3–4
    - 行、缩进与多行，5–6
    - 局部变量与全局变量，43–44
    - for循环，32–33
    - split()函数，35
    - 使用try/except，33–34
    - 模块，8
    - 可变与不可变类型，81–82
    - 嵌套循环，35
    - 数字指数，34–35
    - 按引用传递与按值传递，46
    - PATH环境变量，3
    - 运算符优先级，31–32
    - 队列，73
    - 引号与注释，6–7
    - 递归
        - 计算斐波那契数，53–54
        - 计算阶乘值，52–53
        - 两个数的最大公约数，54
        - 两个数的最小公倍数，54–55
    - 保留字，32
    - round()函数，13
    - 运行时代码检查，10
    - 变量作用域，44–46
    - 序列类型，80
    - set()函数，74–75
    - 在函数中指定默认值，49–50
    - split()函数
        - 比较文本字符串，38–39
        - 比较单词，36
        - 打印固定宽度文本，37–38
        - 打印对齐文本，36–37
        - 打印文本字符串中的字符，39–40
    - 将代码存储在文本文件中，7–8
    - 字符串
        - 连接，15–16
        - format()方法，17–18
        - lower()和upper()方法，17
        - 搜索与替换，19–20
        - 切片与拼接，18–19
        - str()函数，21–22
        - strip()、lstrip()和rstrip()函数，20–21
        - 文本对齐，22–23
        - try/except结构，17
    - 工具
        - easy_install和pip，1–2
        - IPython，2–3
        - virtualenv，2
    - 元组，73–74
    - type()函数，82
    - Unicode，14–15
    - 用户自定义函数，49
    - UTF-8，15
    - while循环，40–41
        - divisors()函数，47–48
        - 查找质数，48
- Python交互式解释器，4

### R
- 循环神经网络，134

### S
- 字符串
    - 连接，15–16
    - format()方法，17–18
    - lower()和upper()方法，17
    - 搜索与替换，19–20
    - 切片与拼接，18–19
    - str()函数，21–22
    - strip()、lstrip()和rstrip()函数，20–21
    - 文本对齐，22–23
    - try/except结构，17

### T
- 元组，73–74

### U
- Unicode，14–15
- 用户自定义函数，49
- UTF-8，15

### V
- 变分自编码器，134
- virtualenv，2