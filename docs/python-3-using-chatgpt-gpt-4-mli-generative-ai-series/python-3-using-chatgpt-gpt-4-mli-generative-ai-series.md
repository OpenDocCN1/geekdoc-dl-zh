

# 使用 ChatGPT / GPT-4 的 Python 3

O. CAMPESATO

MLI 生成式 AI 系列

# 许可证、免责声明和有限保证

购买或使用本书及随附文件（即“作品”），即表示您同意本许可证授予使用其中包含内容的许可，包括光盘，但不赋予您对本书/光盘中任何文本内容的所有权，或对其中包含的任何信息或产品的所有权。*未经出版商书面同意，本许可证不允许将作品上传到互联网或任何类型的网络上。* 对其中包含的任何文本、代码、模拟、图像等的复制或传播，均受各自产品许可条款的限制和约束，必须从出版商或内容所有者等处获得许可，才能以任何媒体复制或网络传播作品中包含的任何部分文本材料。

MERCURY LEARNING AND INFORMATION（“MLI”或“出版商”）以及参与随附光盘、随附算法、代码或计算机程序（“软件”）以及作品的任何随附网站或软件的创建、编写或制作的任何人，均无法且不保证使用作品内容可能获得的性能或结果。作者、开发者和出版商已尽最大努力确保本软件包中包含的文本材料和/或程序的准确性和功能性；但是，我们不对这些内容或程序的性能做出任何明示或暗示的保证。作品按“原样”出售，不附带任何保证（制造本书所用材料存在缺陷或工艺问题的情况除外）。

作者、开发者和任何随附内容的出版商，以及参与本作品的编写、制作和制造的任何人，均不对因使用（或无法使用）本出版物中包含的算法、源代码、计算机程序或文本材料而引起的任何种类的损害负责。这包括但不限于因使用本作品而产生的收入或利润损失，或其他附带的、物理的或后果性的损害。

对于任何类型的索赔，唯一的补救措施明确限于更换本书和/或光盘，且仅由出版商自行决定。“暗示保证”和某些“免责条款”因州而异，可能不适用于本产品的购买者。

*本书的随附文件可通过写信至 info@merclearning.com 向出版商索取。*

# 使用 ChatGPT / GPT-4 的 Python 3

Oswald Campesato

MERCURY LEARNING AND INFORMATION
波士顿，马萨诸塞州

版权所有 ©2024 MERCURY LEARNING AND INFORMATION LLC。保留所有权利。
DeGruyter Inc. 旗下品牌。

未经出版商事先书面许可，不得以任何方式复制本出版物、其部分内容或任何随附软件，不得将其存储在任何类型的检索系统中，也不得以任何方式、媒体、电子显示或机械显示进行传输，包括但不限于影印、录音、互联网发布或扫描。

出版商：David Pallai
MERCURY LEARNING AND INFORMATION
121 High Street, 3rd Floor
Boston, MA 02110
info@merclearning.com
www.merclearning.com
800-232-0223

O. Campesato. *Python 3 Using ChatGPT/GPT-4*
ISBN: 978-1-50152-228-4

出版商承认并尊重公司、制造商和开发者使用的所有标识，作为区分其产品的一种方式。本书中提到的所有品牌名称和产品名称均为其各自公司的商标或服务标志。任何遗漏或误用（任何形式的）服务标志或商标等，均非意图侵犯他人财产。

美国国会图书馆控制号：2023947162
232425321 本书在美国印刷于无酸纸上。

我们的书名可供机构、公司等采用、许可或批量购买。如需更多信息，请联系客户服务部，电话：800-232-0223（免费）。

我们所有的书名均可在 academiccourseware.com 和其他数字供应商处以数字格式获取。本书的随附文件（图表和代码清单）可通过联系 info@merclearning.com 获取。MERCURY LEARNING AND INFORMATION 对购买者的唯一义务是更换光盘，基于材料缺陷或工艺问题，而非基于产品的操作或功能。

> 我谨将此书献给我的父母
> – 愿此书为他们的生活带来欢乐与幸福。

# 目录

前言

xv

## 第 1 章：Python 3 简介

1

- Python 工具
    - easy_install 和 pip
    - virtualenv
    - IPython
- Python 安装
- 设置 PATH 环境变量（仅限 Windows）
- 在您的机器上启动 Python
    - Python 交互式解释器
- Python 标识符
- 行、缩进和多行
- Python 中的引号和注释
- 将代码保存在模块中
- Python 中的一些标准模块
- help() 和 dir() 函数
- 编译时和运行时代码检查
- Python 中的简单数据类型
- 使用数字
    - 使用其他进制
    - chr() 函数
    - Python 中的 round() 函数
    - Python 中的数字格式化
- 使用分数
- Unicode 和 UTF-8
- 使用 Unicode
- 使用字符串
    - 比较字符串
    - Python 中的字符串格式化
    - 字符串切片和拼接
    - 测试数字和字母字符
    - 在其他字符串中搜索和替换字符串
    - 移除前导和尾随字符
    - 打印不带换行符的文本
    - 文本对齐
- 使用日期
    - 将字符串转换为日期
- Python 中的异常处理
- 处理用户输入
- 命令行参数
- 总结

## 第 2 章：条件逻辑、循环和函数

31

- Python 中的运算符优先级
- Python 保留字
- 在 Python 中使用循环
    - Python for 循环
    - Python 中带有 try/except 的 for 循环
    - Python 中的数值指数
    - 嵌套循环
    - 与 for 循环一起使用的 split() 函数
    - 使用 split() 函数比较单词
    - 使用 split() 函数打印对齐文本
    - 使用 split() 函数打印固定宽度文本
    - 使用 split() 函数比较文本字符串
    - 使用 split() 函数显示字符串中的字符
    - join() 函数
    - Python while 循环
- Python 中的条件逻辑
    - break/continue/pass 语句
    - 比较和布尔运算符
    - in/not in/is/is not 比较运算符
    - and、or 和 not 布尔运算符
- 局部变量和全局变量
    - 未初始化变量和值 None
    - 变量的作用域
    - 按引用传递与按值传递
- 参数和形参
    - 使用 while 循环查找数字的除数
    - 使用 while 循环查找质数
- Python 中的用户定义函数
    - 在函数中指定默认值
    - 从函数返回多个值
    - 具有可变数量参数的函数
    - Lambda 表达式
    - 递归
    - 计算阶乘值
    - 计算斐波那契数
    - 计算两个数的最大公约数
    - 计算两个数的最小公倍数
- 总结

## 第 3 章：Python 数据结构

57

- 使用列表
    - 列表和基本操作
    - 反转和排序列表
    - 列表和算术运算
    - 列表和过滤相关操作
    - 对数字和字符串列表进行排序
    - 列表中的表达式
    - 连接单词列表
    - Python 中的冒泡排序
    - Python range() 函数
    - 计算数字、大写字母和小写字母
    - 数组和 append() 函数
    - 使用列表和 split() 函数
    - 计算列表中的单词数
    - 遍历列表对
    - 其他列表相关函数
    - 将列表用作栈和队列
- 使用向量
- 使用矩阵
    - 用于矩阵的 NumPy 库
- 队列
- 元组（不可变列表）
- 集合
- 字典
    - 创建字典
    - 显示字典内容
    - 检查字典中的键
    - 从字典中删除键
    - 遍历字典
    - 从字典中插值数据
    - 字典函数和方法
    - 字典格式化
    - 有序字典
    - 对字典进行排序

## 第四章：NumPy 与 Pandas 简介

什么是 NumPy？

NumPy 的实用特性

什么是 NumPy 数组？

使用循环

向数组追加元素 (1)

向数组追加元素 (2)

列表与数组的乘法

将列表中的元素加倍

列表与指数运算

数组与指数运算

数学运算与数组

使用向量的“-1”子范围

使用数组的“-1”子范围

其他实用的 NumPy 方法

数组与向量运算

NumPy 与点积 (1)

NumPy 与点积 (2)

NumPy 与向量的“范数”

NumPy 与其他运算

NumPy 与 reshape() 方法

计算均值与标准差

计算均值与标准差

什么是 Pandas？

Pandas DataFrame

DataFrame 与数据清洗任务

带标签的 Pandas DataFrame

Pandas 数值型 DataFrame

Pandas 布尔型 DataFrame

转置 Pandas DataFrame

Pandas DataFrame 与随机数

合并 Pandas DataFrame (1)

合并 Pandas DataFrame (2)

使用 Pandas DataFrame 进行数据操作 (1)

使用 Pandas DataFrame 进行数据操作 (2)

使用 Pandas DataFrame 进行数据操作 (3)

Pandas DataFrame 与 CSV 文件

Pandas DataFrame 与 Excel 电子表格

在 DataFrame 中选择、添加和删除列

Pandas DataFrame 与散点图 113

Pandas DataFrame 与简单统计 114

Pandas 中的实用单行命令 115

总结 117

## 第五章：ChatGPT 与 GPT-4 119

- 什么是生成式 AI？ 119
- 生成式 AI 的关键特性 119
- 生成式 AI 中的流行技术 120
- 生成式 AI 的不同之处 120
- 对话式 AI 与生成式 AI 121
- 主要目标 121
- 应用 121
- 使用的技术 122
- 训练与交互 122
- 评估 122
- 数据要求 122
- DALL-E 是生成式 AI 的一部分吗？ 122
- ChatGPT-3 和 GPT-4 是生成式 AI 的一部分吗？ 123
- DeepMind 124
- DeepMind 与游戏 124
- 游戏玩家 (PoG) 125
- OpenAI 125
- Cohere 126
- Hugging Face 126
- Hugging Face 库 127
- Hugging Face 模型中心 127
- AI21 127
- InflectionAI 128
- Anthropic 128
- 什么是提示工程？ 128
- 提示与补全 129
- 提示的类型 129
- 指令提示 130
- 反向提示 130
- 系统提示与代理提示 130
- 提示模板 131
- 针对不同 LLM 的提示 132
- 表述不清的提示 133
- 什么是 ChatGPT？ 134
- ChatGPT：GPT-3 “打了激素”？ 134
- ChatGPT：谷歌的“红色警报” 135
- ChatGPT 与谷歌搜索 135
- ChatGPT 自定义指令 136
- 移动设备和浏览器上的 ChatGPT 137
- ChatGPT 与提示 137
- GPTBot 137
- ChatGPT Playground 138
- 插件、高级数据分析和代码低语者 138
- 插件 139
- 高级数据分析 140
- 高级数据分析与 Claude-2 140
- 高级数据分析与图表 141
- 代码低语者 141
- 检测生成的文本 141
- 关于 ChatGPT 的担忧 142
- 代码生成与危险话题 143
- ChatGPT 的优势与劣势 143
- ChatGPT 的查询与响应示例 144
- ChatGPT 的替代品 146
- 谷歌 Bard 146
- YouChat 147
- Inflection 的 Pi 147
- 什么是 InstructGPT？ 148
- VizGPT 与数据可视化 148
- 什么是 GPT-4？ 149
- GPT-4 与考试分数 150
- GPT-4 参数 150
- GPT-4 微调 151
- ChatGPT 与 GPT-4 的竞争对手 151
- Bard 151
- CoPilot (OpenAI/Microsoft) 152
- Codex (OpenAI) 153
- Apple GPT 153
- PaLM-2 153
- Med-PaLM M 153
- Claude 2 154
- LlaMa-2 154
- 如何下载 LlaMa-2 154
- LlaMa-2 架构特性 155
- 微调 LlaMa-2 155
- GPT-5 何时可用？ 156
- 总结 156

## 第六章：ChatGPT 与 Python 代码 157

- 简单计算器 158
- 简单文件处理 158
- 简单网络爬虫 159
- 基础聊天机器人 160
- 基础数据可视化 161
- 基础 Pandas 162
- 生成随机数据 163
- 递归：斐波那契数 164
- 面向对象编程 164
- 使用 asyncio 进行异步编程 165
- 在 Python 中使用 Requests 169
- 使用 PIL 进行图像处理 169
- 异常处理 172
- Python 中的生成器 173
- 用两个骰子掷出 7 或 11 173
- 用三个骰子掷出 7 或 11 174
- 用四个骰子掷出 7 或 11 176
- 均值与标准差 176
- 总结 177

索引 179

# 前言

## 本书的价值主张是什么？

本书首先介绍了 Python 编程的基础知识，包括各种数据类型、数字格式化、Unicode 和 UTF-8 处理以及文本操作技术。此外，你将学习 Python 中的循环、条件逻辑和保留字。你还将了解如何处理用户输入、管理异常以及使用命令行参数。

接下来，文本过渡到生成式 AI 领域，讨论了它与对话式 AI 的区别。介绍了 ChatGPT、GPT-4 及其竞争对手等流行平台和模型，让读者了解当前的 AI 格局。本书还阐明了 ChatGPT 的能力、优势、劣势和潜在应用。此外，你将学习如何通过 ChatGPT 使用“高级数据分析”插件（前身为“代码解释器”插件）生成各种 Python 3 代码示例。

本质上，本书在 Python 编程和 AI 世界之间架起了一座适度的桥梁，旨在让读者掌握在两个领域自信导航的知识和技能。

## 目标读者

本书主要面向希望同时学习 Python 以及如何将 ChatGPT 与 Python 结合使用的人。本书也旨在面向具有不同年龄和多样化背景的国际读者群体。此外，它使用标准英语，而非可能让这些读者感到困惑的口语化表达。本书为预期读者提供了舒适且有意义的学习体验。

## 我需要学习本书的理论部分吗？

答案取决于你计划在多大程度上参与使用 ChatGPT 和 Python，可能涉及 LLM 和生成式 AI。一般来说，学习本书中讨论的关于 LLM 的更理论化的方面可能是值得的。

## 如何从本书中获得最大收益

有些人从散文中学习效果好，有些人从示例代码（以及大量代码）中学习效果好，这意味着没有一种单一的风格可以适用于所有人。

此外，一些程序员希望先运行代码，看看它的作用，然后再回到代码深入研究细节（而另一些人则使用相反的方法）。

因此，本书中有各种类型的代码示例：有些很短，有些很长。

## 阅读本书我需要知道什么？

虽然本书本质上是入门级的，但对 Python 3.x 的一些了解无疑会对代码示例有所帮助。了解其他编程语言（如 Java）也可能有所帮助，因为可以接触到编程概念和结构。你掌握的技术知识越少，就需要越勤奋才能理解涵盖的各种主题。

如果你想确保能掌握本书的内容，可以浏览一些代码示例，了解有多少是你熟悉的，有多少是新的。

## 本书包含生产级代码示例吗？

本书包含用 Python 编写的基础代码示例，其主要目的是让你熟悉基础 Python，以帮助你理解通过 ChatGPT 生成的 Python 代码。此外，清晰度优先于编写更紧凑但更难理解（且可能更容易出错）的代码。如果你决定使用本书中的任何代码，你应该像对待代码库的其他部分一样，对其进行同样严格的分析。

## 阅读本书的非技术前提是什么？

虽然这个问题的答案更难量化，但拥有学习 NLP 的强烈愿望，以及阅读和理解代码示例的动力和自律性尤为重要。提醒一下，即使简单的 API 在你第一次接触时也可能难以理解，所以请准备好多次阅读代码示例。

## 如何设置命令 shell？

如果你是 Mac 用户，有三种方法可以做到。第一种方法是使用 Finder 导航到“应用程序”>“实用工具”，然后双击“实用工具”应用程序。接下来，如果你已经有一个可用的命令 shell，可以通过输入以下命令启动一个新的命令 shell：

```
open /Applications/Utilities/Terminal.app
```

Mac 用户的第二种方法是在已经可见的命令 shell 中打开一个新的命令 shell，只需在该命令 shell 中点击 command+n，你的 Mac 就会启动另一个命令 shell。

如果你是 PC 用户，你可以安装模拟 bash 命令的 Cygwin（开源 https://cygwin.com/），或使用其他工具包，如 MKS（商业产品）。请阅读描述下载和安装过程的在线文档。请注意，如果自定义别名定义在主启动文件（如 .bash_login）以外的文件中，则不会自动设置。

## 配套文件

本书中的所有代码示例和图表均可通过向出版商发送邮件至 info@merclearning.com 获取。

## 读完本书后的“下一步”是什么？

这个问题的答案差异很大，主要因为答案在很大程度上取决于你的目标。如果你主要对 NLP 感兴趣，那么你可以学习其他 LLM（大型语言模型）。

如果你主要对机器学习感兴趣，那么机器学习的一些子领域，例如深度学习和强化学习（以及深度强化学习），可能会吸引你。幸运的是，有许多可用的资源，你可以通过互联网搜索找到这些资源。另外一点：你需要学习的机器学习方面取决于你是谁：机器学习工程师、数据科学家、经理、学生或软件开发人员的需求各不相同。

**O. Campesato**
**2023年10月**

# 第1章

## Python 3 简介

本章包含Python的简介，内容涉及安装Python模块的有用工具、基本的Python构造以及如何在Python中处理一些数据类型。
本章第一部分涵盖如何安装Python、一些Python环境变量以及如何使用Python解释器。你将看到Python代码示例，以及如何将Python代码保存在文本文件中，以便从命令行启动。本章第二部分向你展示如何处理简单数据类型，例如数字、分数和字符串。本章最后一部分讨论异常以及如何在Python脚本中使用它们。

> 注意：本书中的Python文件适用于Python 3.x。

### Python 工具

Anaconda Python发行版适用于Windows、Linux和Mac，可在此处下载：http://continuum.io/downloads
Anaconda非常适合numpy和scipy等模块，如果你是Windows用户，Anaconda似乎比从命令行工作更好的替代方案。

#### easy_install 和 pip

当你需要安装Python模块时，easy_install和pip都非常易于使用。每当你需要安装Python模块（本书中有很多）时，使用easy_install或pip，语法如下：

```
easy_install <module-name>
pip install <module-name>
```

基于Python的模块比用C编写的模块更容易安装，因为它们通常更快。然而，在安装方面它们更困难。

#### virtualenv

virtualenv工具使你能够创建隔离的Python环境，其主页在这里：http://www.virtualenv.org/en/latest/virtualenv.html

virtualenv解决了为不同应用程序保留正确的依赖关系和版本（以及间接权限）的问题。如果你是Python新手，你现在可能不需要virtualenv，但请记住这个工具。

#### IPython

另一个非常好的工具是IPython（它获得了Jolt奖），其主页在这里：

http://ipython.org/install.html

IPython的两个非常好的特性是制表符扩展和"?"，制表符扩展示例如下：

```
$ ipython3
Python 3.9.13 (main, May 24 2022, 21:28:12)
Type 'copyright', 'credits' or 'license' for more information
IPython 8.14.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: di
%dirs   dict    dir     divmod
```

在前面的会话中，如果你输入字符di，IPython会响应以下行，其中包含所有以字母di开头的函数：

```
%dirs   dict    dir     divmod
```

如果你输入问号（"?"），IPython会提供文本帮助，其第一部分如下：

```
IPython -- An enhanced Interactive Python
=========================================

IPython offers a combination of convenient shell features, special commands and a history mechanism for both input (command history) and output (results caching, similar to Mathematica). It is intended to be a fully compatible replacement for the standard Python interpreter, while offering vastly improved functionality and flexibility.
```

下一节将向你展示如何检查你的机器上是否安装了Python，以及在哪里可以下载Python。

### Python 安装

在下载任何内容之前，请通过在命令shell中键入以下命令来检查你的机器上是否已安装Python（如果你使用Macbook或Linux机器，这很有可能）：

```
python -V
```

本书中使用的Macbook的输出如下：

```
Python 3.9.1
```

> 注意：在你的机器上安装Python 3.9（或尽可能接近此版本），以便你将拥有与用于测试本书中Python文件的相同版本的Python。

如果你需要在你的机器上安装Python，请导航到Python主页并选择下载链接，或直接导航到此网站：

http://www.python.org/download/

此外，PythonWin适用于Windows，其主页在这里：

http://www.cgl.ucsf.edu/Outreach/pc204/pythonwin.html

使用任何可以创建、编辑和保存Python脚本的文本编辑器，并将它们保存为纯文本文件（不要使用Microsoft Word）。

在你的机器上安装并配置好Python后，你就可以开始使用本书中的Python脚本了。

#### 设置 PATH 环境变量（仅限 Windows）

PATH环境变量指定一个目录列表，每当你从命令行指定可执行程序时，都会搜索这些目录。设置环境以便Python可执行文件在每个命令shell中都可用的一个非常好的指南是遵循此处的说明：

http://www.blog.pythonlibrary.org/2011/11/24/python-101-setting-up-python-on-windows/

#### 在你的机器上启动 Python

有三种不同的方式启动Python：

- 使用Python交互式解释器。
- 从命令行启动Python脚本。
- 使用IDE。

下一节将向你展示如何从命令行启动Python解释器，本章后面你将学习如何从命令行启动Python脚本以及关于Python IDE的知识。

> 注意：本书的重点是从命令行启动Python文件或在Python解释器中输入代码。

#### Python 交互式解释器

通过打开命令shell并键入以下命令，从命令行启动Python交互式解释器：

```
python
```

你将看到以下提示符（或类似的内容）：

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
你可以通过在前面加上"python"这个词，从命令行启动任何Python脚本。例如，如果你有一个包含Python命令的Python脚本myscript.py，请按如下方式启动该脚本：

```
python myscript.py
```

作为一个简单的示例，假设Python脚本myscript.py包含以下Python代码：

```
print('Hello World from Python')
print('2 + 7 = ', 2+7)
```

当你启动前面的Python脚本时，你将看到以下输出：

```
Hello World from Python
2 + 7 = 9
```

#### Python 标识符

Python标识符是变量、函数、类、模块或其他Python对象的名称，有效的标识符符合以下规则：

- 它以字母A到Z或a到z或下划线（_）开头。
- 它包含零个或多个字母、下划线和数字（0到9）。

> **注意** Python标识符不能包含@、$和%等字符。

Python是一种区分大小写的语言，因此`Abc`和`abc`在Python中是不同的标识符。
此外，Python有以下命名约定：

- 类名以大写字母开头，所有其他标识符以小写字母开头。
- 初始下划线用于私有标识符。
- 两个初始下划线用于强私有标识符。

具有两个初始下划线和两个尾随下划线字符的Python标识符表示语言定义的特殊名称。

#### 行、缩进和多行

与其他编程语言（如Java或Objective-C）不同，Python使用缩进而不是花括号来表示代码块。代码块中的缩进必须一致，如下所示：

```
if True:
    print("ABC")
    print("DEF")
else:
    print("ABC")
    print("DEF")
```

Python中的多行语句可以以换行符或反斜杠（"\"）字符结束，如下所示：

```
total = x1 + \
        x2 + \
        x3
```

显然，你可以将x1、x2和x3放在同一行，因此没有理由使用三行分开；但是，此功能在你需要添加一组不适合单行的变量时可用。

你可以通过使用分号（";"）在同一行中指定多个语句，如下所示：

```
a=10; b=5; print(a); print(a+b)
```

上述代码片段的输出如下：

```
10
15
```

> 注意：在 Python 中，不鼓励使用分号和续行符。

#### PYTHON 中的引号和注释

Python 允许使用单引号（'）、双引号（"）和三引号（''' 或 """）来表示字符串字面量，前提是字符串的开头和结尾引号必须匹配。对于跨多行的字符串，可以使用三引号。以下是合法的 Python 字符串示例：

```
word = 'word'
line = "This is a sentence."
para = """This is a paragraph. This paragraph contains
more than one sentence."""
```

以字母 "r"（代表 "raw"，即原始）开头的字符串字面量会将所有内容视为字面字符，并"转义"元字符的含义，如下所示：

```
a1 = r'\n'
a2 = r'\r'
a3 = r'\t'
print('a1:',a1,'a2:',a2,'a3:',a3)
```

上述代码块的输出如下：

```
a1: \n a2: \r a3: \t
```

你可以在一对双引号中嵌入单引号（反之亦然），以显示单引号或双引号。另一种实现相同效果的方法是在单引号或双引号前加上反斜杠（"\"）字符。以下代码块演示了这些技巧：

```
b1 = '"'
b2 = "'"
b3 = '\''
b4 = '"'
print('b1:',b1,'b2:',b2)
print('b3:',b3,'b4:',b4)
```

上述代码块的输出如下：

```
b1: ' b2: "
b3: ' b4: "
```

不在字符串字面量内的井号（#）是表示注释开始的字符。此外，从 # 之后到物理行尾的所有字符都是注释的一部分（并被 Python 解释器忽略）。请看以下代码块：

```
#!/usr/bin/python
# First comment
print("Hello, Python!")  # second comment
```

这将产生以下结果：

```
Hello, Python!
```

注释可以位于语句或表达式之后的同一行：

```
name = "Tom Jones" # This is also comment
```

你可以按如下方式注释多行：

```
# This is comment one
# This is comment two
# This is comment three
```

Python 中的空行是仅包含空白字符、注释或两者的行。

### 将代码保存在模块中

之前你已经了解了如何从命令行启动 Python 解释器，然后输入 Python 命令。然而，你在 Python 解释器中输入的所有内容仅对当前会话有效：如果你退出解释器然后再次启动解释器，你之前的定义将不再有效。幸运的是，Python 允许你将代码存储在文本文件中，这将在下一节中讨论。

Python 中的模块是包含 Python 语句的文本文件。在上一节中，你了解了 Python 解释器如何让你测试定义仅对当前会话有效的代码片段。如果你想保留代码片段和其他定义，请将它们放在文本文件中，以便你可以在 Python 解释器之外执行该代码。

当模块首次被导入时，Python 模块中最外层的语句将从上到下执行，这将设置其变量和函数。

Python 模块可以直接从命令行运行，如下所示：

```
python first.py
```

作为示例，将以下两条语句放入名为 first.py 的文本文件中：

```
x = 3
print(x)
```

现在输入以下命令：

```
python first.py
```

上述命令的输出是 3，这与从 Python 解释器执行上述代码的结果相同。

当 Python 模块直接运行时，特殊变量 `__name__` 被设置为 `__main__`。你经常会看到 Python 模块中出现以下类型的代码：

```
if __name__ == '__main__':
    # do something here
    print('Running directly')
```

上述代码片段使 Python 能够确定 Python 模块是从命令行启动的还是导入到另一个 Python 模块中的。

### PYTHON 中的一些标准模块

Python 标准库提供了许多可以简化你自己的 Python 脚本的模块。标准库模块列表如下：

http://www.python.org/doc/

一些最重要的 Python 模块包括 `cgi`、`math`、`os`、`pickle`、`random`、`re`、`socket`、`sys`、`time` 和 `urllib`。

本书中的代码示例使用了 `math`、`os`、`random`、`re`、`socket`、`sys`、`time` 和 `urllib` 模块。你需要导入这些模块才能在代码中使用它们。例如，以下代码块展示了如何导入四个标准 Python 模块：

```
import datetime
import re
import sys
import time
```

本书中的代码示例导入了上述一个或多个模块，以及其他 Python 模块。

### help() 和 dir() 函数

在互联网上搜索与 Python 相关的主题通常会返回许多包含有用信息的链接。或者，你可以查看官方 Python 文档网站：docs.python.org

此外，Python 提供了可以从 Python 解释器访问的 help() 和 dir() 函数。help() 函数显示文档字符串，而 dir() 函数显示已定义的符号。

例如，如果你输入 help(sys)，你将看到 sys 模块的文档，而 dir(sys) 则显示已定义符号的列表。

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

上述列表为你提供了内置函数的汇总"转储"（包括本章后面讨论的一些函数）。虽然 max() 函数显然返回其参数的最大值，但其他函数（如 filter() 或 map()）的目的并不立即显而易见（除非你在其他编程语言中使用过它们）。无论如何，上述列表为你提供了一个起点，可以进一步了解本章未讨论的各种 Python 内置函数。

请注意，虽然 dir() 不列出内置函数和变量的名称，但你可以从标准模块 __builtin__ 中获取此信息，该模块在名称 __builtins__ 下自动导入：

```
>>> dir(__builtins__)
```

以下命令展示了如何获取有关函数的更多信息：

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

一个简单的例子，考虑以下 Python 函数 `myFunc`，它引用了一个不存在的函数 `DoesNotExist`：

```
def myFunc(x):
    if x == 3:
        print(DoesNotExist(x))
    else:
        print('x: ',x)
```

上述代码只有在 `myFunc` 函数被传递值 3 时才会失败，之后 Python 会引发错误。

在第 2 章中，你将学习如何定义和调用用户定义的函数，以及 Python 中局部变量与全局变量之间区别的解释。

既然你已经理解了一些基本概念（例如如何使用 Python 解释器）以及如何启动自定义 Python 模块，下一节将讨论 Python 中的原始数据类型。

### PYTHON 中的简单数据类型

Python 支持原始数据类型，例如数字（整数、浮点数和指数）、字符串和日期。Python 还支持更复杂的数据类型，例如列表（或数组）、元组和

#### 数字处理

Python 提供了算术运算来处理数字，其方式与其他编程语言类似，非常直观。以下示例展示了整数的算术运算：

```
>>> 2+2
4
>>> 4/3
1
>>> 3*8
24
```

以下示例将数字赋值给两个变量并计算它们的乘积：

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

上述代码块的输出如下：

```
var1:  123  var2:  456.78
```

或者，你也可以使用 `eval()` 函数：

```
word1 = "123"
word2 = "456.78"
var1 = eval(word1)
var2 = eval(word2)
print("var1: ",var1," var2: ",var2)
```

如果你尝试转换一个不是有效整数或浮点数的字符串，Python 会引发异常。因此，建议将你的代码放在 `try/except` 块中（本章稍后会讨论）。

#### 其他进制的处理

Python 中的数字默认是十进制（base 10），但你可以轻松地将数字转换为其他进制。例如，以下代码块将变量 `x` 初始化为值 `1234`，然后分别以二进制、八进制和十六进制显示该数字：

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

#### `chr()` 函数

Python 的 `chr()` 函数接受一个正整数作为参数，并将其转换为对应的字母值（如果存在）。字母 A 到 Z 的十进制表示是 65 到 91（对应十六进制 41 到 5b），小写字母 a 到 z 的十进制表示是 97 到 122（十六进制 61 到 7b）。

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

Python 的 round() 函数使你能够将小数值四舍五入到指定的精度：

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

14 • Python 3 使用 ChatGPT/GPT-4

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

#### 分数处理

Python 支持 `Fraction()` 函数（定义在 `fractions` 模块中），该函数接受两个整数，分别表示分数的分子和分母（分母不能为零）。以下是在 Python 中定义和操作分数的几个示例：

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

Unicode 字符串由一系列介于 0 和 0x10ffff 之间的数字组成，每个数字代表一组字节。编码是将 Unicode 字符串转换为字节序列的方式。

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

清单 1.1 展示了 unicode1.py 的内容，该文件说明了如何显示一串日文字符和另一串中文（普通话）字符。

##### 清单 1.1: unicode1.py

```
chinese1 = u'\u5c07\u63a2\u8a0e HTML5 \u53ca\u5176\u4ed6'
hiragana = u'D3 \u306F \u304B\u3063\u3053\u3043 \u3067\u3059!'

print('Chinese:',chinese1)
print('Hiragana:',hiragana)
```

清单 1.2 的输出如下：

```
Chinese: 将探讨 HTML5 及其他
Hiragana: D3 は かっこいい です!
```

本章的下一部分将向你展示如何使用 Python 内置函数“切分”文本字符串。

### 字符串处理

你可以使用 '+' 运算符连接两个字符串。以下示例打印一个字符串，然后连接两个单字母字符串：

```
>>> 'abc'
'abc'
```

16 • Python 3 使用 ChatGPT/GPT-4

```
>>> 'a' + 'b'
'ab'

你可以使用 "+" 或 "*" 来连接相同的字符串，如下所示：

>>> 'a' + 'a' + 'a'
'aaa'
>>> 'a' * 3
'aaa'

你可以将字符串赋值给变量，并使用 print() 命令打印它们：

>>> print('abc')
abc
>>> x = 'abc'
>>> print(x)
abc
>>> y = 'def'
>>> print(x + y)
abcdef

你可以“解包”字符串的字母并将它们赋值给变量，如下所示：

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

前面的代码片段向你展示了提取文本字符串中的字母是多么容易，在第 3 章中，你将学习如何“解包”其他 Python 数据结构。
你可以提取字符串的子字符串，如以下示例所示：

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

然而，如果你尝试“减去”两个字符串，正如你可能预料的那样，会导致错误：

```
>>> 'a' - 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for -: 'str' and 'str'
```

Python 中的 `try/except` 结构（本章稍后讨论）使你能够更优雅地处理前述类型的异常。

#### 比较字符串

你可以使用 `lower()` 和 `upper()` 方法分别将字符串转换为小写和大写，如下所示：

```
>>> 'Python'.lower()
'python'
>>> 'Python'.upper()
'PYTHON'
>>>
```

`lower()` 和 `upper()` 方法对于执行两个 ASCII 字符串的不区分大小写的比较非常有用。清单 1.2 展示了 `compare.py` 的内容，该文件使用 `lower()` 函数来比较两个 ASCII 字符串。

##### 清单 1.2：compare.py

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

Python 提供了 `string.lstring()`、`string.rstring()` 和 `string.center()` 函数，用于将文本字符串分别定位为左对齐、右对齐和居中。正如你在前面章节所看到的，Python 还提供了 `format()` 方法以实现高级插值功能。

现在在 Python 解释器中输入以下命令：

```
import string

str1 = 'this is a string'
print(string.ljust(str1, 10))
print(string.rjust(str1, 40))
print(string.center(str1,40))
```

输出如下：

```
this is a string
                  this is a string
            this is a string
```

本章的下一部分将向你展示如何使用内置的 Python 函数来“切片和拼接”文本字符串。

#### 切片和拼接字符串

Python 允许你使用数组表示法提取字符串的子字符串（称为“切片”）。切片表示法是 `start:stop:step`，其中 start、stop 和 step 值是整数，分别指定起始值、结束值和增量值。Python 切片的有趣之处在于，你可以使用值 -1，它从字符串的右侧而不是左侧开始操作。

以下是一些字符串切片的示例：

```
text1 = "this is a string"
print('First 7 characters:',text1[0:7])
print('Characters 2-4:',text1[2:4])
print('Right-most character:',text1[-1])
print('Right-most 2 characters:',text1[-3:-1])
```

上述代码块的输出如下：

```
First 7 characters: this is
Characters 2-4: is
Right-most character: g
Right-most 2 characters: in
```

本章后面你将看到如何将一个字符串插入到另一个字符串的中间。

#### 测试数字和字母字符

Python 允许你检查字符串中的每个字符，然后测试该字符是真正的数字还是字母字符。本节为第 4 章讨论的正则表达式提供了铺垫。

清单 1.3 展示了 `char_types.py` 的内容，该文件说明了如何确定字符串包含数字还是字符。如果你不熟悉清单 1.3 中的条件“if”语句，可以在第 2 章找到更详细的信息。

##### 清单 1.3：char_types.py

```
str1 = "4"
str2 = "4234"
str3 = "b"
str4 = "abc"
str5 = "a1b2c3"

if(str1.isdigit()):
    print("this is a digit:",str1)

if(str2.isdigit()):
    print("this is a digit:",str2)

if(str3.isalpha()):
    print("this is alphabetic:",str3)

if(str4.isalpha()):
    print("this is alphabetic:",str4)

if(not str5.isalpha()):
    print("this is not pure alphabetic:",str5)

print("capitalized first letter:",str5.title())
```

清单 1.3 初始化了一些变量，随后是 2 个条件测试，使用 `isdigit()` 函数检查 `str1` 和 `str2` 是否为数字。清单 1.3 的下一部分使用 `isalpha()` 函数检查 `str3`、`str4` 和 `str5` 是否为字母字符串。清单 1.3 的输出如下：

```
this is a digit: 4
this is a digit: 4234
this is alphabetic: b
this is alphabetic: abc
this is not pure alphabetic: a1b2c3
capitalized first letter: A1B2C3
```

#### 在其他字符串中搜索和替换字符串

Python 提供了在第二个文本字符串中搜索和替换字符串的方法。清单 1.4 展示了 `find_pos1.py` 的内容，该文件向你展示如何使用 find 函数在一个字符串中搜索另一个字符串的出现。

##### 清单 1.4：find_pos1.py

```
item1 = 'abc'
item2 = 'Abc'
text = 'This is a text string with abc'

pos1 = text.find(item1)
pos2 = text.find(item2)

print('pos1=',pos1)
print('pos2=',pos2)
```

清单 1.4 初始化了变量 `item1`、`item2` 和 `text`，然后在字符串 `text` 中搜索 `item1` 和 `item2` 内容的索引。`Python find()` 函数返回第一个成功匹配发生的列号；否则，如果匹配不成功，`find()` 函数返回 -1。
启动清单 1.4 的输出如下：

```
pos1= 27
pos2= -1
```

除了 `find()` 方法，当你想测试元素是否存在时，可以使用 `in` 运算符，如下所示：

```
>>> lst = [1,2,3]
>>> 1 in lst
True
```

清单 1.5 展示了 `replace1.py` 的内容，该文件向你展示如何用另一个字符串替换一个字符串。

##### 清单 1.5：replace1.py

```
text = 'This is a text string with abc'
print('text:',text)
text = text.replace('is a', 'was a')
print('text:',text)
```

清单 1.5 首先初始化变量 `text`，然后打印其内容。清单 1.5 的下一部分将字符串 `text` 中的“is a”替换为“was a”，然后打印修改后的字符串。启动清单 1.5 的输出如下：

```
text: This is a text string with abc
text: This was a text string with abc
```

#### 移除前导和尾随字符

Python 提供了 `strip()`、`lstrip()` 和 `rstrip()` 函数来移除文本字符串中的字符。清单 1.6 展示了 `remove1.py` 的内容，该文件向你展示如何搜索字符串。

##### 清单 1.6：remove1.py

```
text = '    leading and trailing white space    '
print('text1:','x',text,'y')

text = text.lstrip()
print('text2:','x',text,'y')

text = text.rstrip()
print('text3:','x',text,'y')
```

清单 1.6 首先将字母 x 与变量 text 的内容连接起来，然后打印结果。清单 1.6 的第二部分移除字符串 text 中的前导空格，然后将结果附加到字母 x。清单 1.6 的第三部分移除字符串 text 中的尾随空格（注意前导空格已被移除），然后将结果附加到字母 x。

启动清单 1.6 的输出如下：

```
text1: x     leading and trailing white space     y
text2: x leading and trailing white space     y
text3: x leading and trailing white space y
```

如果你想移除文本字符串内部的多余空格，请使用上一节讨论的 replace() 函数。以下示例说明了如何实现这一点，其中还包含了 re 模块作为你将在第 4 章学习内容的“预览”：

```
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

第 2 章将向你展示如何使用 join() 函数来移除文本字符串中的多余空格。

#### 打印不带换行符的文本

如果你需要抑制多个 print() 语句输出对象之间的空格和换行符，可以使用连接或 write() 函数。

第一种技术是在打印结果之前，使用 str() 函数将每个对象的字符串表示连接起来。例如，在 Python 中运行以下语句：

```
x = str(9)+str(0xff)+str(-3.1)
print('x: ',x)
```

输出结果如下：

x: 9255-3.1

上一行包含了数字9和255（即十六进制数0xff的十进制值）以及-3.1的拼接结果。

顺便提一下，你可以将`str()`函数用于模块和用户自定义类。以下是一个涉及Python内置模块`sys`的示例：

```
>>> import sys
>>> print(str(sys))
<module 'sys' (built-in)>
```

以下代码片段展示了如何使用`write()`函数来显示字符串：

```
import sys
write = sys.stdout.write
write('123')
write('123456789')
```

输出结果如下：

123123456789

#### 文本对齐

Python提供了`ljust()`、`rjust()`和`center()`方法用于文本对齐。`ljust()`和`rjust()`函数分别对文本字符串进行左对齐和右对齐，而`center()`函数则将字符串居中。以下代码块中的示例展示了这一点：

```
text = 'Hello World'
text.ljust(20)
'Hello World         '
>>> text.rjust(20)
'         Hello World'
>>> text.center(20)
'    Hello World     '
```

你可以使用Python的`format()`函数来对齐文本。使用`<`、`>`或`^`字符，并指定所需的宽度，可以分别实现右对齐、左对齐和居中对齐。以下示例说明了如何指定文本对齐方式：

```
>>> format(text, '>20')
'         Hello World'
>>>
>>> format(text, '<20')
'Hello World         '
>>> format(text, '^20')
'       Hello World       '
>>>
```

### 处理日期

Python提供了一套丰富的日期相关函数。清单1.7展示了Python脚本`date_time2.py`的内容，该脚本显示了各种与日期相关的值，例如当前日期和时间；星期几、月份和年份；以及自纪元以来的秒数。

##### 清单 1.7: date_time2.py

```
import time
import datetime

print("Time in seconds since the epoch: %s" %time.time())
print("Current date and time: " , datetime.datetime.now())
print("Or like this: " ,datetime.datetime.now().strftime("%y-%m-%d-%H-%M"))

print("Current year: ", datetime.date.today().strftime("%Y"))
print("Month of year: ", datetime.date.today().strftime("%B"))
print("Week number of the year: ", datetime.date.today().strftime("%W"))
print("Weekday of the week: ", datetime.date.today().strftime("%w"))
print("Day of year: ", datetime.date.today().strftime("%j"))
print("Day of the month : ", datetime.date.today().strftime("%d"))
print("Day of week: ", datetime.date.today().strftime("%A"))
```

清单1.8展示了运行清单1.7中代码所产生的输出。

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

Python还允许你对日期相关的值执行算术计算，如下代码块所示：

```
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

#### 将字符串转换为日期

清单1.9展示了`string2date.py`的内容，该脚本说明了如何将字符串转换为日期，以及如何计算两个日期之间的差值。

**清单 1.9: string2date.py**

```
from datetime import datetime

text = '2024-08-13'
y = datetime.strptime(text, '%Y-%m-%d')
z = datetime.now()
diff = z - y
print('Date difference:', diff)
```

清单1.9的输出结果如下：

```
Date difference: -210 days, 18:58:40.197130
```

### Python中的异常处理

与JavaScript不同，在Python中你不能将一个数字和一个字符串相加。然而，你可以使用Python中的`try/except`结构来检测非法操作，这类似于JavaScript和Java等语言中的`try/catch`结构。

一个`try/except`块的示例如下：

```
try:
    x = 4
    y = 'abc'
    z = x + y
except:
    print('cannot add incompatible types:', x, y)
```

当你在Python中运行上述代码时，`except`代码块中的`print()`语句会被执行，因为变量`x`和`y`的类型不兼容。

在本章前面你也看到，两个字符串相减会抛出异常：

```
>>> 'a' - 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for -: 'str' and 'str'
```

处理这种情况的一个简单方法是使用`try/except`块：

```
>>> try:
...     print('a' - 'b')
... except TypeError:
...     print('TypeError exception while trying to subtract two strings')
... except:
...     print('Exception while trying to subtract two strings')
...
```

上述代码块的输出结果如下：

```
TypeError exception while trying to subtract two strings
```

如你所见，上述代码块指定了更细粒度的异常类型`TypeError`，随后是一个通用的`except`代码块，用于处理Python代码执行过程中可能发生的其他所有异常。这种风格类似于Java代码中的异常处理。

清单1.10展示了`exception1.py`的内容，该脚本说明了如何处理各种类型的异常。

##### 清单 1.10: exception1.py

```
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

清单1.10包含一个`try`块，后面跟着三个`except`语句。如果`try`块中发生错误，第一个`except`语句会与发生的异常类型进行比较。如果匹配，则执行后续的`print()`语句，然后程序终止。如果不匹配，则对第二个`except`语句执行类似的测试。如果两个`except`语句都不匹配该异常，则第三个`except`语句处理该异常，这包括打印一条消息，然后“引发”一个异常。请注意，你也可以在单个语句中指定多个异常类型，如下所示：

```
except (NameError, RuntimeError, TypeError):
    print('One of three error types occurred')
```

上述代码块更紧凑，但你不知道具体发生了三种错误类型中的哪一种。Python允许你定义自定义异常，但这个主题超出了本书的范围。

### 处理用户输入

Python允许你通过`input()`函数或`raw_input()`函数从命令行读取用户输入。通常，你会将用户输入赋值给一个变量，该变量将包含用户从键盘输入的所有字符。当用户按下<回车>键时，用户输入结束（该键也包含在输入字符中）。清单1.11展示了`user_input1.py`的内容，该脚本提示用户输入姓名，然后使用插值显示响应。

##### 清单 1.11: user_input1.py

```
userInput = input("Enter your name: ")
print("Hello %s, my name is Python" % userInput)
```

清单1.11的输出结果如下（假设用户输入了单词"Dave"）：

```
Hello Dave, my name is Python
```

清单1.11中的`print()`语句使用了通过`%s`进行的字符串插值，它将`%`符号后面的变量的值替换进去。当你想要指定在运行时确定的内容时，这个功能显然很有用。

用户输入可能导致异常（取决于你的代码执行的操作），因此包含异常处理代码非常重要。

清单1.12展示了`user_input2.py`的内容，该脚本提示用户输入一个字符串，并尝试在`try/except`块中将该字符串转换为数字。

##### 清单 1.12: user_input2.py

```
userInput = input("Enter something: ")

try:
    x = 0 + eval(userInput)
```

print('you entered the number:',userInput)
except:
    print(userInput,'is a string')

清单 1.12 将数字 0 添加到将用户输入转换为数字的结果中。如果转换成功，将显示包含用户输入的消息。如果转换失败，`except` 代码块包含一个 `print` 语句，用于显示消息。

> **注意** 此代码示例使用了 `eval()` 函数，应避免使用，以确保你的代码不会执行任意（且可能具有破坏性的）命令。

清单 1.13 显示了 `user_input3.py` 的内容，该文件提示用户输入两个数字，并尝试在一对 `try/except` 块中计算它们的和。

##### 清单 1.13：user_input3.py

```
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

清单 1.13 包含两个 `try` 块，每个块后面都跟着一个 `except` 语句。第一个 `try` 块尝试将用户提供的第一个数字添加到变量 `sum` 中，第二个 `try` 块尝试将用户提供的第二个数字添加到先前输入的数字中。如果任一输入字符串不是有效的数字，则会发生错误消息；如果两者都是有效的数字，则会显示一条包含输入数字及其和的消息。请务必阅读本章前面提到的关于 `eval()` 函数的注意事项。

### 命令行参数

Python 提供了一个 `getopt` 模块来解析命令行选项和参数，而 Python 的 `sys` 模块通过 `sys.argv` 提供对任何命令行参数的访问。这有两个目的：

1. sys.argv 是命令行参数的列表。
2. len(sys.argv) 是命令行参数的数量。

这里 sys.argv[0] 是程序名称，因此如果 Python 程序名为 test.py，它与 sys.argv[0] 的值匹配。

现在，你可以在命令行上为 Python 程序提供输入值，而不是通过提示用户输入来提供输入值。

例如，考虑此处显示的脚本 test.py：

```
#!/usr/bin/python
import sys
print('Number of arguments:',len(sys.argv),'arguments')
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

从命令行指定输入值的能力提供了有用的功能。例如，假设你有一个自定义 Python 类，其中包含用于对一对数字进行加法和减法的 `add` 和 `subtract` 方法。

你可以使用命令行参数来指定在一对数字上执行哪个方法，如下所示：

```
python MyClass add 3 5
python MyClass subtract 3 5
```

此功能非常有用，因为你可以以编程方式执行 Python 类中的不同方法，这意味着你也可以为代码编写单元测试。阅读第 8 章以了解如何创建自定义 Python 类。

清单 1.14 显示了 `hello.py` 的内容，向你展示如何使用 `sys.argv` 检查命令行参数的数量。

##### 清单 1.14：hello.py

```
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

清单 1.14 定义了 `main()` 函数，该函数检查命令行参数的数量：如果该值至少为 2，则变量 `name` 被赋值为第二个参数的值（第一个参数是 `hello.py`），否则 `name` 被赋值为 `Hello`。然后 `print()` 语句打印变量 `name` 的值。

清单 1.14 的最后部分使用条件逻辑来确定是否执行 `main()` 函数。

## 总结

本章向你展示了如何处理数字并对数字执行算术运算，然后你学习了如何处理字符串和使用字符串操作。你还学习了如何使用 `try/except` 结构来处理 `Python` 代码中可能出现的异常。下一章将向你展示如何在 `Python` 中使用条件语句、循环和用户定义函数。

# 第 2 章

## 条件逻辑、循环和函数

本章向你介绍在 Python 中执行条件逻辑的各种方式，以及 Python 中的控制结构和用户定义函数。几乎每个执行有用计算的 Python 程序都需要某种类型的条件逻辑或控制结构（或两者兼有）。尽管这些 Python 特性的语法与其他语言略有不同，但其功能对你来说将是熟悉的。

本章的第一部分包含代码示例，说明如何在 Python 中处理 if-else 条件逻辑，以及 if-elsif-else 语句。本章的第二部分讨论 Python 中的循环和 while 语句。本节包含各种示例（比较字符串、计算数字的不同指数等），说明你可以在 Python 中使用循环和 while 语句的各种方式。

本章的第三部分包含涉及嵌套循环和递归的示例。本章的最后一部分向你介绍用户定义的 Python 函数。

### PYTHON 中的运算符优先级

当你有一个涉及数字的表达式时，你可能记得乘法（"*"）和除法（"/"）的优先级高于加法（"+"）或减法（"-"）。指数运算的优先级甚至高于这四个算术运算符。

然而，与其依赖优先级规则，不如使用括号更简单（也更安全）。例如，(x/y)+10 比 x/y+10 更清晰，即使它们是等效的表达式。

再举一个例子，以下两个算术表达式是等效的，但第二个比第一个更不容易出错：

x/y+3*z/8+x*y/z-3*x
(x/y)+(3*z)/8+(x*y)/z-(3*x)

无论如何，以下网站包含 Python 中运算符的优先级规则：

http://www.mathcs.emory.edu/~valerie/courses/fall10/155/resources/op_precedence.html

### PYTHON 保留字

每种编程语言都有一组保留字，这是一组不能用作标识符的词，Python 也不例外。Python 保留字是：and, exec, not, assert, finally, or, break, for, pass, class, from, print, continue, global, raise, def, if, return, del, import, try, elif, in, while, else, is, with, except, lambda, 和 yield。

如果你无意中将保留字用作变量，你将看到“无效语法”错误消息，而不是“保留字”错误消息。例如，假设你创建了一个包含以下代码的 Python 脚本 test1.py：

```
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

然而，快速检查 Python 代码会发现你正试图将保留字 break 用作变量。

### 在 PYTHON 中使用循环

Python 支持 for 循环、while 循环和 range() 语句。以下小节说明如何使用这些结构中的每一个。

#### Python for 循环

Python 支持 for 循环，其语法与其他语言（如 JavaScript 和 Java）略有不同。以下代码块向你展示如何在 Python 中使用 for 循环来遍历列表中的元素：

```
>>> x = ['a', 'b', 'c']
>>> for w in x:
...     print(w)
...
a
b
c
```

前面的代码片段在三个单独的行上打印三个字母。你可以通过在 print 语句中附加逗号“,”来强制输出显示在同一行（如果指定足够多的字符，它将“换行”），如下所示：

```
>>> x = ['a', 'b', 'c']
>>> for w in x:
...     print(w, end=' ')
...
a b c
```

当你想在单行而不是多行中显示文本文件的内容时，可以使用这种类型的代码。
Python 还提供了内置的 `reversed()` 函数，用于反转循环的方向，如下所示：

```
>>> a = [1, 2, 3, 4, 5]
>>> for x in reversed(a):
...     print(x)
5
4
3
2
1
```

请注意，只有当当前对象的大小可以确定或对象实现了 `__reversed__()` 特殊方法时，反转迭代才有效。

#### 在 PYTHON 中使用 try/except 的 for 循环

清单 2.1 显示了 `StringToNums.py` 的内容，该文件说明了如何计算从字符串转换而来的一组整数的和。

##### 清单 2.1：StringToNums.py

```
line = '1 2 3 4 10e abc'
sum  = 0
invalidStr = ""

print('String of numbers:',line)

for str in line.split(" "):
    try:
        sum = sum + eval(str)
    except:
        invalidStr = invalidStr + str + ' '

print('sum:', sum)
if(invalidStr != ""):
    print('Invalid strings:',invalidStr)
else:
    print('All substrings are valid numbers')
```

清单 2.1 初始化了变量 `line`、`sum` 和 `invalidStr`，然后显示 `line` 的内容。清单 2.1 的下一部分将 `line` 的内容分割成单词，然后使用一个 `try` 块将每个单词的数值添加到变量 `sum` 中。如果发生异常，则将当前 `str` 的内容追加到变量 `invalidStr` 中。

当循环执行完毕后，清单 2.1 显示数字单词的总和，后面跟着非数字单词的列表。清单 2.1 的输出如下：

```
String of numbers: 1 2 3 4 10e abc
sum: 10
Invalid strings: 10e abc
```

### Python 中的数字指数

清单 2.2 显示了 `Nth_exponent.py` 的内容，该示例说明了如何计算一组整数的中间幂。

##### 清单 2.2：Nth_exponent.py

```
maxPower = 4
maxCount = 4

def pwr(num):
    prod = 1
    for n in range(1,maxPower+1):
        prod = prod*num
        print(num,'to the power',n, 'equals',prod)
    print('------------')

for num in range(1,maxCount+1):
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
3 to the power 1 equals 3
3 to the power 2 equals 9
3 to the power 3 equals 27
3 to the power 4 equals 81
-----------
4 to the power 1 equals 4
4 to the power 2 equals 16
4 to the power 3 equals 64
4 to the power 4 equals 256
-----------
```

### 嵌套循环

清单 2.3 显示了 `Triangular1.py` 的内容，该示例说明了如何打印一行连续的整数（从 1 开始），其中每行的长度比前一行多一个。

##### 清单 2.3：Triangular1.py

```
max = 8
for x in range(1,max+1):
    for y in range(1,x+1):
        print(y, '', end='')
    print()
```

清单 2.3 将变量 `max` 初始化为值 8，然后是一个外部 `for` 循环，其循环变量 `x` 的范围从 1 到 `max+1`。内部循环有一个循环变量 `y`，其范围从 1 到 `x+1`，内部循环打印 `y` 的值。清单 2.3 的输出如下：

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

Python 支持各种有用的字符串相关函数，包括 `split()` 函数和 `join()` 函数。当您想要将一行文本分词（“分割”）成单词，然后使用 `for` 循环遍历这些单词并相应地处理它们时，`split()` 函数非常有用。

`join()` 函数与 `split()` 的作用相反：它将两个或多个单词“连接”成一行。您可以使用 `split()` 函数，然后调用 `join()` 函数，从而轻松地删除句子中多余的空格，从而创建一行在任何两个单词之间只有一个空格的文本。

### 使用 `split()` 函数比较单词

清单 2.4 显示了 `Compare2.py` 的内容，该示例说明了如何使用 split 函数将文本字符串中的每个单词与另一个单词进行比较。

##### 清单 2.4：Compare2.py

```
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

清单 2.4 使用 `split()` 函数将字符串 `x` 中的每个单词与单词 `abc` 进行比较。如果存在精确匹配，则变量 `identical` 递增。如果没有发生匹配，则将当前单词与字符串 `abc` 进行不区分大小写的匹配，如果匹配成功，则变量 `casematch` 递增。

清单 2.4 的输出如下：

```
found identical matches: 1
found case matches: 1
```

### 使用 `split()` 函数打印对齐文本

清单 2.5 显示了 `FixedColumnCount.py` 的内容，该示例说明了如何使用固定列数将文本字符串中的一组单词打印为对齐文本。

##### 清单 2.5：FixedColumnCount1.py

```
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

清单 2.5 初始化了变量 `wordCount` 和 `str1`，然后是两个 `for` 循环。第一个 `for` 循环以左对齐格式打印 `str1` 中的单词，第二个 `for` 循环以右对齐格式打印 `str1` 中的单词。在两个循环中，每打印一对连续的单词后，都会打印一个换行符，这发生在变量 `wordCount` 为偶数时。清单 2.5 的输出如下：

```
Left-justified strings:
-----------------------
this        is
a           string
with        a
set         of
words       in
it

Right-justified strings:
-----------------------
      this        is
         a     string
      with          a
        set        of
      words         in
         it
```

### 使用 `split()` 函数打印固定宽度文本

清单 2.6 显示了 `FixedColumnWidth1.py` 的内容，该示例说明了如何在固定宽度的列中打印文本字符串。

##### 清单 2.6：FixedColumnWidth1.py

```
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

清单 2.6 初始化了整数变量 `columnWidth` 和字符串变量 `str1`。变量 `strLen` 是 `str1` 的长度，`rowCount` 是 `strLen` 除以 `columnWidth` 的结果。
清单 2.6 的下一部分包含一个循环，打印 `rowCount` 行字符，其中每行包含 `columnWidth` 个字符。清单 2.6 的最后部分打印任何构成部分行的“剩余”字符。
清单 2.6 的报纸风格输出（但没有任何部分空白格式）如下：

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

清单 2.7 显示了 `CompareStrings1.py` 的内容，该示例说明了如何确定一个文本字符串中的单词是否也是第二个文本字符串中的单词。

##### 清单 2.7：CompareStrings1.py

```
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

清单 2.7 初始化了字符串变量 `text1` 和 `text2`，并使用条件逻辑来确定 `text1` 是否是 `text2` 的子字符串（然后打印一条合适的消息）。
清单 2.7 的下一部分是一个循环，它遍历字符串 `text1` 中的单词，并检查这些单词中的每一个是否也是字符串 `text2` 中的单词。如果发生不匹配，则变量 `subStr` 被设置为 False，然后是 break 语句，导致提前退出循环。清单 2.7 的最后部分根据 `subStr` 的值打印相应的消息。清单 2.7 的输出如下：

```
text1 is not a substring of text2
Every word in text1 is a word in text2
```

### 使用 `split()` 函数显示字符串中的字符

清单 2.8 显示了 `StringChars1.py` 的内容，该示例说明了如何打印文本字符串中的字符。

##### 清单 2.8：StringChars1.py

```
text = 'abcdef'
for ch in text:
    print('char:',ch,'ord value:',ord(ch))
print
```

### `join()` 函数

另一种去除多余空格的方法是使用 `join()` 函数，如下所示：

```
text1 = '   there are     extra   spaces    '
print('text1:',text1)

text2 = ' '.join(text1.split())
print('text2:',text2)

text2 = 'XYZ'.join(text1.split())
print('text2:',text2)
```

`split()` 函数将文本字符串“分割”成一组单词，同时也会去除多余的空格。接着，`join()` 函数使用单个空格作为分隔符，将字符串 `text1` 中的单词“连接”在一起。前面代码块的最后一部分使用字符串 `XYZ` 作为分隔符，而不是单个空格。
前面代码块的输出如下：

```
text1:   there are     extra   spaces
text2: there are extra spaces
text2: thereXYZareXYZextraXYZspaces
```

### Python `while` 循环

你可以定义一个 `while` 循环来遍历一组数字，如下例所示：

```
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

Python 使用缩进，而不是像 JavaScript 和 Java 等其他语言中使用的花括号。虽然 Python 列表要到第 3 章才会讨论，但你大概能理解下面这个简单的代码块，它包含了一个前面循环的变体，可以在处理列表时使用：

```
lst = [1,2,3,4]

while lst:
    print('list:',lst)
    print('item:',lst.pop())
```

前面的 while 循环在 `lst` 变量为空时终止，无需显式测试空列表。前面代码的输出如下：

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

至此，使用 `split()` 函数处理文本字符串中的单词和字符的示例就结束了。本章的下一部分将向你展示在 Python 代码中使用条件逻辑的示例。

### Python 中的条件逻辑

如果你在其他编程语言中编写过代码，无疑见过 if/then/else（或 if-elseif-else）条件语句。虽然不同语言的语法有所不同，但逻辑本质上是相同的。以下示例向你展示如何在 Python 中使用 if/elif 语句：

```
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

Python 中的 `break` 语句使你能够从循环中“提前退出”，而 `continue` 语句本质上是返回到循环顶部并继续处理循环变量的下一个值。`pass` 语句本质上是一个“什么都不做”的语句。

##### 清单 2.9: BreakContinuePass.py

```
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

`in` 和 `not in` 运算符用于序列，以检查某个值是否出现在序列中或未出现在序列中。`is` 和 `is not` 运算符用于确定两个对象是否是同一个对象，这对于可变对象（如列表）很重要。所有比较运算符具有相同的优先级，低于所有数值运算符。比较也可以链式进行。例如，`a < b == c` 测试 a 是否小于 b，并且 b 等于 c。

#### and、or 和 not 布尔运算符

布尔运算符 `and`、`or` 和 `not` 的优先级低于比较运算符。布尔 `and` 和 `or` 是二元运算符，而布尔 `not` 运算符是一元运算符。以下是一些示例：

- A and B 只有在 A 和 B 都为真时才为真
- A or B 在 A 或 B 为真时为真
- not (A) 当且仅当 A 为假时为真

你也可以将比较或其他布尔表达式的结果赋值给一个变量，如下所示：

```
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
- 绑定到控制结构（如 for、with 和 except）

在函数中引用但不是局部变量（根据前面的列表）的变量是非局部变量。你可以使用以下代码片段将变量指定为非局部变量：

```
nonlocal z
```

可以使用以下语句将变量显式声明为全局变量：

```
global z
```

以下代码块说明了全局变量与局部变量的行为：

```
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

前面代码块的输出如下：

```
first global z: 3
z in function: 4
second global z: 3
```

#### 未初始化变量和 None 值

Python 区分未初始化变量和 None 值。前者是尚未赋值的变量，而 None 值表示“无值”。集合和方法通常返回 None 值，你可以在条件逻辑中测试 None 值。

### 变量的作用域

变量的可访问性或作用域取决于该变量的定义位置。Python 提供两种作用域：全局和局部，并有一个额外的“转折”，即全局实际上是模块级作用域（即当前文件），因此你可以在不同文件中拥有同名变量，它们会被区别对待。

局部变量很简单：它们在函数内部定义，只能在定义它们的函数内部访问。任何不是局部变量的变量都具有全局作用域，这意味着这些变量仅相对于定义它们的文件是“全局的”，可以在文件中的任何位置访问。

关于变量，有两种情况需要考虑。首先，假设两个文件（又名模块）`file1.py` 和 `file2.py` 有一个名为 `x` 的变量，并且 `file1.py` 还导入了 `file2.py`。现在的问题是如何区分两个不同模块中的 `x`。例如，假设 `file2.py` 包含以下两行代码：

```
x = 3
print('unscoped x in file2:', x)
```

假设 `file1.py` 包含以下代码：

```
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

第二种情况涉及一个程序，其中包含一个同名的局部变量和全局变量。根据前面的规则，局部变量在定义它的函数中使用，而全局变量在该函数外部使用。
以下代码块说明了同名全局变量和局部变量的使用：

```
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

那么未限定作用域的变量呢，例如指定变量 `x` 而不带模块前缀？答案包括 Python 将执行的以下步骤序列：

1. 在局部作用域中检查该名称。
2. 向上遍历封闭作用域并检查该名称。
3. 重复步骤 2，直到找到全局作用域（即模块级别）。
4. 如果 `x` 仍未找到，Python 会检查 `__builtins__`。

例如，在命令行中输入 `python`，然后输入以三个右尖括号（`">>>"`）开头的语句：

```
Python 3.9.1 (v3.9.1:1e5d33e9b9, Dec  7 2020, 12:44:01)
[Clang 12.0.0 (clang-1200.0.32.27)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> x = 1
>>> g = globals()
>>> g
{'__name__': '__main__', '__doc__': None, '__package__':
None, '__loader__': <class '_frozen_importlib.BuiltinImporter'>, '__spec__': None, '__annotations__': {},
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

Python 语言中的所有参数（实参）都是按引用传递的。因此，如果你在函数内部更改了参数所引用的对象，这种更改会反映在调用函数中。例如：

```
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

这里我们维护了传递对象的引用，并在同一个对象中追加了值，结果显示如下：

```
Values inside the function:  [10, 20, 30, [1, 2, 3, 4]]
Values outside the function:  [10, 20, 30, [1, 2, 3, 4]]
```

值按引用传递这一事实引出了第 3 章将讨论的可变性与不可变性的概念。

### 参数与实参

（值）。这个概念很重要，因为 Python 有用于打包和解包这类参数的运算符。

Python 从一个可迭代对象中解包位置参数，如下所示：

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

### 使用 while 循环查找一个数的因数

清单 2.10 包含一个 `while` 循环、条件逻辑和 `%`（取模）运算符，用于查找任何大于 1 的整数的因数。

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

清单 2.10 定义了一个函数 `divisors()`，它接受一个整数值 `num`，然后将变量 `div` 初始化为 2。`while` 循环将 `num` 除以 `div`，如果余数为 0，则打印 `div` 的值，然后将 `num` 除以 `div`；如果余数不为 0，则将 `div` 加 1。只要 `num` 的值大于 1，这个 `while` 循环就会继续。

将值 12 传递给函数 `divisors()` 后，清单 2.10 的输出如下：

```
divisor:  2
divisor:  2
divisor:  3
** finished **
```

清单 2.11 展示了 `Divisors2.py` 的内容，它包含一个 `while` 循环、条件逻辑和 `%`（取模）运算符，用于查找任何大于 1 的整数的因数。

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

清单 2.11 与清单 2.10 非常相似：主要区别在于清单 2.10 在 `while` 循环中构建了变量 `divList`（它是一个数字因数的连接列表），然后在 `while` 循环完成后返回 `divList` 的值。清单 2.11 的输出如下：

```
The divisors of 12 are: 2 2 3
```

### 使用 while 循环查找质数

清单 2.12 展示了 `Divisors3.py` 的内容，它包含一个 `while` 循环、条件逻辑和 `%`（取模）运算符，用于计算任何大于 1 的整数的质因数个数。如果一个数只有一个因数，那么这个数就是质数。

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

- 函数块以关键字 `def` 开头，后跟函数名和圆括号。
- 任何输入参数都应放在这些圆括号内。
- 函数的第一条语句可以是可选的语句——函数的文档字符串或 docstring。
- 每个函数内的代码块以冒号（`:`）开头并缩进。
- 语句 `return [expression]` 退出函数，可选择将表达式返回给调用者。没有参数的 `return` 语句等同于 `return "None"`。
- 如果函数没有指定 `return` 语句，函数会自动返回 "None"，这是 Python 中一种特殊类型的值。

一个非常简单的自定义 Python 函数如下：

```
>>> def func():
...     print 3
...
>>> func()
3
```

前面的函数很简单，但它确实说明了在 Python 中定义自定义函数的语法。下面的示例稍微更有用一些：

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

清单 2.13 展示了 `DefaultValues.py` 的内容，它说明了如何在函数中指定默认值。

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

这个任务由清单 2.14 中的代码完成，它展示了 `MultipleValues.py` 的内容。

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
清单 2.15 展示了 `VariableSum1.py` 的内容，它说明了如何计算可变数量数字的总和。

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

清单 2.15 定义了函数 `sum`，其参数 `values` 可以是任意数字列表。该函数的下一部分将 `sum` 初始化为 0，然后一个 `for` 循环遍历 `values` 并将其每个元素添加到变量 `sum` 中。函数 `sum()` 的最后一行返回变量 `sum` 的值。清单 2.15 的输出如下：

```
s1 = 3
s2 = 10
```

### Lambda 表达式

清单 2.16 展示了 `Lambda1.py` 的内容，它说明了如何在 Python 中创建一个简单的 lambda 函数。

##### 清单 2.16 Lambda1.py

```
add = lambda x, y: x + y

x1 = add(5,7)
x2 = add('Hello', 'Python')

print(x1)
print(x2)
```

### 递归

递归是一种强大的技术，可以为各种问题提供优雅的解决方案。以下小节包含使用递归计算一些著名数字的示例。

#### 计算阶乘值

正整数 n 的阶乘值是 1 到 n 之间所有整数的乘积。阶乘的符号是感叹号（"!"），以下是一些阶乘值的示例：

```
1! = 1
2! = 2
3! = 6
4! = 20
5! = 120
```

数字阶乘值的公式简洁定义如下：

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

清单 2.17 包含函数 `factorial`，该函数实现了数字阶乘值的递归定义。清单 2.17 的输出如下：

```
The factorial of 5 = 120
```

除了递归解决方案外，还有用于计算数字阶乘值的迭代解决方案。清单 2.18 展示了 `Factorial2.py` 的内容，说明了如何使用 `range()` 函数来计算正整数的阶乘值。

##### 清单 2.18：Factorial2.py

```
def factorial2(num):
    prod = 1
    for x in range(1, num+1):
        prod = prod * x
    return prod

result = factorial2(5)
print('The factorial of 5 =', result)
```

清单 2.18 定义了函数 `factorial2()`，其参数为 `num`，随后是初始值为 1 的变量 `prod`。`factorial2()` 的下一部分是一个 `for` 循环，其循环变量 `x` 的范围在 1 和 `num+1` 之间，每次循环迭代都会将 `prod` 的值与 `x` 的值相乘，从而计算出 `num` 的阶乘值。清单 2.18 的输出如下：

```
The factorial of 5 = 120
```

#### 计算斐波那契数

斐波那契数列表示自然界中一些有趣的模式（例如向日葵的模式），其递归定义如下：

```
Fib(0) = 0
Fib(1) = 1
Fib(n) = Fib(n-1) + Fib(n-2) for n >= 2
```

清单 2.19 展示了 `fib.py` 的内容，说明了如何计算斐波那契数。

##### 清单 2.19：fib.py

```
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

清单 2.19 定义了函数 `fib()`，其参数为 `num`。如果 `num` 等于 0 或 1，则 `fib()` 返回 `num`；否则，`fib()` 返回 `fib(num-1)` 和 `fib(num-2)` 相加的结果。清单 2.19 的输出如下：

```
Fibonacci value of 10 = 89
```

#### 计算两个数的最大公约数

两个正整数的最大公约数（GCD）是能整除这两个整数且余数为 0 的最大整数。以下是一些值的示例：

```
gcd(6,2)    = 2
gcd(10,4)   = 2
gcd(24,16)  = 8
```

清单 2.20 使用递归和欧几里得算法来求两个正整数的最大公约数。

##### 清单 2.20：gcd.py

```
def gcd(num1, num2):
    if (num1 % num2 == 0):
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

清单 2.20 定义了函数 `gcd()`，其参数为 `num1` 和 `num2`。如果 `num1` 能被 `num2` 整除，则函数返回 `num2`。如果 `num1` 小于 `num2`，则通过交换 `num1` 和 `num2` 的顺序来调用 `gcd`。在所有其他情况下，`gcd()` 返回使用值 `num1-num2` 和 `num2` 计算 `gcd()` 的结果。清单 2.20 的输出如下：

```
reducing 24  and  10
reducing 14  and  10
switching  4  and  10
reducing 10  and  4
reducing 6  and  4
switching  2  and  4
GCD of 24 and 10 = 2
```

#### 计算两个数的最小公倍数

两个正整数的最小公倍数（LCM）是这两个整数的倍数中最小的整数。以下是一些值的示例：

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

```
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

清单 2.21 定义了上一节讨论的函数 `gcd()`，随后是函数 `lcm`，它接受参数 `num1` 和 `num2`。`lcm()` 中的第一行计算 `gcd1`，即 `num1` 和 `num2` 的 `gcd()`。`lcm()` 中的第二行计算 `lcm1`，即 `num1` 除以三个值。`lcm()` 中的第三行返回 `lcm1` 的值。清单 2.21 的输出如下：

```
The LCM of 24 and 10 = 60
```

## 总结

本章向你展示了如何在 Python 中使用条件逻辑。你还学习了如何在 Python 中使用循环，包括 for 循环和 while 循环。你学习了如何计算各种值，例如一对数字的最大公约数（GCD）和最小公倍数（LCM），以及如何确定一个正整数是否为质数。

# 第 3 章

## PYTHON 数据结构

在第 1 章和第 2 章中，你学习了如何使用数字和字符串，以及 Python 中的控制结构。本章讨论 Python 集合，例如列表（或数组）、集合、元组和字典。你将看到许多简短的代码块，这些代码块将帮助你快速学习如何在 Python 中使用这些数据结构。在你阅读完本章后，你将能够更好地使用一种或多种这些数据结构来创建更复杂的 Python 模块。

本章的第一部分讨论 Python 列表，并向你展示说明可用于操作列表的各种方法的代码示例。本章的第二部分讨论 Python 集合以及它们与 Python 列表的区别。本章的第三部分讨论 Python 元组，最后一部分讨论 Python 字典。

### 使用列表

Python 支持列表数据类型，以及丰富的列表相关函数。由于列表是无类型的，你可以创建包含不同数据类型元素的列表，以及多维列表。接下来的几个小节将向你展示如何在 Python 中操作列表结构。

#### 列表和基本操作

Python 列表由逗号分隔的值组成，这些值包含在一对方括号中。以下示例说明了在 Python 中定义列表的语法，以及如何对 Python 列表执行各种操作：

```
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

你可以将多个变量赋值给一个列表，前提是变量的数量和类型与列表结构匹配。以下是一个示例：

```
>>> point = [7,8]
>>> x,y = point
>>> x
7
>>> y
8
```

以下示例向你展示如何从更复杂的数据结构中为变量赋值：

```
>>> line = ['a', 10, 20, (2024,01,31)]
>>> x1,x2,x3,date1 = line
>>> x1
'a'
>>> x2
10
>>> x3
20
>>> date1
(2024, 1, 31)
```

如果你想访问前面代码块中 `date1` 元素的年/月/日组件，你可以使用以下代码块来实现：

```
>>> line = ['a', 10, 20, (2024,01,31)]
>>> x1,x2,x3,(year,month,day) = line
>>> x1
'a'
>>> x2
10
>>> x3
20
>>> year
2024
>>> month
```

#### 列表的反转与排序

Python 的 `reverse()` 方法可以反转列表的内容，如下所示：

```
>>> a = [4, 1, 2, 3]
>>> a.reverse()
[3, 2, 1, 4]
```

Python 的 `sort()` 方法可以对列表进行排序：

```
>>> a = [4, 1, 2, 3]
>>> a.sort()
[1, 2, 3, 4]
```

你可以先对列表排序，然后反转其内容，如下所示：

```
>>> a = [4, 1, 2, 3]
>>> a.reverse(a.sort())
[4, 3, 2, 1]
```

另一种反转列表的方法：

```
>>> L = [0,10,20,40]
>>> L[::-1]
[40, 20, 10, 0]
```

需要注意的是，`reversed(array)` 是一个可迭代对象，而不是一个列表。但是，你可以使用以下代码片段将反转后的数组转换为列表：

```
list(reversed(array)) or L[::-1]
```

清单 3.1 包含一个 `while` 循环，其逻辑与上一节中的清单相反：如果 `num` 能被多个数（每个数都严格小于 `num`）整除，那么 `num` 就不是质数。

##### 清单 3.1：Uppercase1.py

```
list1 = ['a', 'list', 'of', 'words']
list2 = [s.upper() for s in list1]
list3 = [s for s in list1 if len(s) <=2 ]
list4 = [s for s in list1 if 'w' in s ]

print('list1:',list1)
print('list2:',list2)
print('list3:',list3)
print('list4:',list4)
```

运行清单 3.1 中的代码，输出如下：

```
list1: ['a', 'list', 'of', 'words']
list2: ['A', 'LIST', 'OF', 'WORDS']
list3: ['a', 'of']
list4: ['words']
```

#### 列表与算术运算

一组数字列表的最小值是排序后列表的第一个数字。如果你反转排序后的列表，第一个数字就是最大值。有几种方法可以反转列表，从以下代码中展示的技术开始：

```
x = [3,1,2,4]
maxList = x.sort()
minList = x.sort(x.reverse())

min1 = min(x)
max1 = max(x)
print min1
print max1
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

第三种排序列表的方法涉及 `sort()` 方法的内置函数版本，如下所示：

```
sorted(x, reverse=True)
```

当你不想修改列表的原始顺序，或者想在单行中组合多个列表操作时，前面的代码片段非常有用。

#### 列表与过滤相关操作

Python 允许你过滤列表（也称为列表推导式），如下所示：

```
mylist = [1, -2, 3, -5, 6, -7, 8]
pos = [n for n in mylist if n > 0]
neg = [n for n in mylist if n < 0]

print pos
print neg
```

你也可以在过滤器中指定 `if/else` 逻辑，如下所示：

```
mylist = [1, -2, 3, -5, 6, -7, 8]
negativeList = [n if n < 0 else 0 for n in mylist]
positiveList = [n if n > 0 else 0 for n in mylist]

print positiveList
print negativeList
```

上述代码块的输出如下：

```
[1, 3, 6, 8]
[-2, -5, -7]
[1, 0, 3, 0, 6, 0, 8]
[0, -2, 0, -5, 0, -7, 0]
```

#### 数字和字符串列表的排序

清单 3.2 展示了 Python 脚本 `Sorted1.py` 的内容，该脚本用于判断两个列表是否已排序。

##### 清单 3.2：Sorted1.py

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

清单 3.2 初始化了列表 `list1` 和 `list2`，以及基于列表 `list1` 和 `list2` 分别排序后的列表 `sort1` 和 `sort2`。如果 `list1` 等于 `sort1`，那么 `list1` 已经排序；同样，如果 `list2` 等于 `sort2`，那么 `list2` 已经排序。

清单 3.2 的输出如下：

```
[1, 2, 3, 4, 5] is sorted
[2, 1, 3, 4, 5] is not sorted
```

请注意，如果你对字符串列表进行排序，输出是区分大小写的，并且大写字母会出现在小写字母之前。这是由于 ASCII 的排序序列将大写字母（十进制 65 到 91）放在小写字母（十进制 97 到 127）之前。以下示例提供了说明：

```
>>> list1 = ['a', 'A', 'b', 'B', 'Z']
>>> print sorted(list1)
['A', 'B', 'Z', 'a', 'b']
```

你也可以指定 `reverse` 选项，以便列表按相反顺序排序：

```
>>> list1 = ['a', 'A', 'b', 'B', 'Z']
>>> print sorted(list1, reverse=True)
['b', 'a', 'Z', 'B', 'A']
```

你甚至可以根据列表中项目的长度对列表进行排序：

```
>>> list1 = ['a', 'AA', 'bbb', 'BBBBB', 'ZZZZZZZ']
>>> print sorted(list1, key=len)
['a', 'AA', 'bbb', 'BBBBB', 'ZZZZZZZ']
>>> print sorted(list1, key=len, reverse=True)
['ZZZZZZZ', 'BBBBB', 'bbb', 'AA', 'a']
```

如果你想在排序操作期间将大写字母视为小写字母，可以指定 `str.lower`，如下所示：

```
>>> print sorted(list1, key=str.lower)
['a', 'AA', 'bbb', 'BBBBB', 'ZZZZZZZ']
```

#### 列表中的表达式

以下结构类似于 `for` 循环，但没有循环结构末尾的冒号 ":" 字符。考虑以下示例：

```
nums = [1, 2, 3, 4]
cubes = [n*n*n for n in nums]

print 'nums: ',nums
print 'cubes:',cubes
```

上述代码块的输出如下：

```
nums:  [1, 2, 3, 4]
cubes: [1, 8, 27, 64]
```

#### 连接单词列表

Python 提供了 `join()` 方法来连接文本字符串，如下所示：

```
>>> parts = ['Is', 'SF', 'In', 'California?']
>>> ' '.join(parts)
'Is SF In California?'
>>> ','.join(parts)
'Is,SF,In,California?'
>>> ''.join(parts) 'IsSFInCalifornia?'
```

有几种方法可以连接一组字符串然后打印结果。以下是最低效的方法：

```
print "This" + " is" + " a" + " sentence"
```

以下任一方法更可取：

```
print "%s %s %s %s" % ("This", "is", "a", "sentence")
print " ".join(["This","is","a","sentence"])
```

### Python 中的冒泡排序

前面的章节包含示例，说明了如何使用 `sort()` 函数对数字列表进行排序。然而，有时你需要在 Python 中实现不同类型的排序。清单 3.3 展示了 `BubbleSort.py` 的内容，说明了如何在 Python 中实现冒泡排序。

##### 清单 3.3：BubbleSort.py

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

清单 3.3 的输出如下：

```
Initial list: [1, 5, 3, 4]
Sorted list:  [1, 3, 4, 5]
```

### Python 的 range() 函数

在本节中，你将了解 `Python range()` 函数，你可以使用它来遍历列表，如下所示：

```
>>> for i in range(0,5):
...     print i
...
0
1
2
3
4
```

你可以使用 `for` 循环遍历字符串列表，如下所示：

```
>>> x
['a', 'b', 'c']
>>> for w in x:
...     print w
...
a
b
c
```

你可以使用 `for` 循环遍历字符串列表并提供额外的详细信息，如下所示：

```
>>> x
['a', 'b', 'c']
>>> for w in x:
...     print len(w), w
...
1 a
1 b
1 c
```

前面的输出显示了列表 `x` 中每个单词的长度，后跟单词本身。

### 统计数字、大写字母和小写字母

清单 3.4 展示了 `Python 文件 CountCharTypes.py` 的内容，该文件统计字符串中数字和字母的出现次数。

##### 清单 3.4：Counter1.py

```
str1 = "abc4234AFde"
digitCount = 0
alphaCount = 0
upperCount = 0
lowerCount = 0
```

for i in range(0, len(str1)):
    char = str1[i]
    if (char.isdigit()):
        # print("this is a digit:", char)
        digitCount += 1
    elif (char.isalpha()):
        # print("this is alphabetic:", char)
        alphaCount += 1
        if (char.upper() == char):
            upperCount += 1
        else:
            lowerCount += 1

print('Original String:   ', str1)
print('Number of digits:  ', digitCount)
print('Total alphanumeric:', alphaCount)
print('Upper Case Count:  ', upperCount)
print('Lower Case Count:  ', lowerCount)

清单 3.4 初始化了与计数器相关的变量，随后是一个循环（循环变量为 i），该循环从 0 迭代到字符串 str1 的长度。字符串变量 char 被初始化为字符串 str1 中索引 i 处的字符。循环的下一部分使用条件逻辑来判断 char 是数字还是字母字符；在后一种情况下，代码会检查该字符是大写还是小写。在所有情况下，相应计数器相关变量的值都会递增。

清单 3.4 的输出如下：

```
Original String:    abc4234AFde
Number of digits:   4
Total alphanumeric: 7
Upper Case Count:   2
Lower Case Count:   5
```

### 数组与 append() 函数

尽管 Python 确实有数组类型（`import array`），它本质上是一个异构列表，但数组类型除了在内存使用上略有节省外，并没有比列表类型更多的优势。你也可以定义异构数组：

```
a = [10, 'hello', [5, '77']]
```

你可以向列表内的元素追加一个新元素：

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
print 'x1:', x1
print 'x2:', x2
print 'x3:', x3
print 'x4:', x4
```

上述代码块的输出如下：

```
x1: a
x2: b
x3: 91.1
x4: (2014, 1, 31)
```

Python 的 `split()` 函数比前面的示例更方便（尤其是在元素数量未知或可变的情况下），你将在下一节看到 `split()` 函数的示例。

### 使用列表与 split() 函数

你可以使用 Python 的 `split()` 函数来分割文本字符串中的单词，并用这些单词填充一个列表。示例如下：

```
>>> x = "this is a string"
>>> list = x.split()
>>> list
['this', 'is', 'a', 'string']
```

打印文本字符串中单词列表的一种简单方法如下所示：

```
>>> x = "this is a string"
>>> for w in x.split():
...     print w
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
...         print "x contains this"
...
x contains this
...
```

### 统计列表中的单词

Python 提供了 `Counter` 类，使你能够统计列表中的单词。清单 3.5 显示了 `CountWord2.py` 的内容，该文件显示了出现频率最高的三个单词。

清单 3.5：CountWord2.py

```
from collections import Counter

mywords = ['a', 'b', 'a', 'b', 'c', 'a', 'd', 'e', 'f', 'b']

word_counts = Counter(mywords)
topThree = word_counts.most_common(3)
print(topThree)
```

清单 3.5 用一组字符初始化变量 `mywords`，然后通过将 `mywords` 作为参数传递给 `Counter` 来初始化变量 `word_counts`。变量 `topThree` 是一个数组，包含在 `mywords` 中出现的三个最常见字符（及其频率）。清单 3.5 的输出如下：

```
[('a', 3), ('b', 3), ('c', 1)]
```

### 遍历列表对

Python 支持对列表对进行操作，这意味着你可以执行类似向量的操作。以下代码片段将每个列表元素乘以 3：

```
>>> list1 = [1, 2, 3]
>>> [3*x for x in list1]
[3, 6, 9]
```

创建一个新列表，其中包含由原始元素和原始元素乘以 3 组成的元素对：

```
>>> list1 = [1, 2, 3]
>>> [[x, 3*x] for x in list1]
[[1, 3], [2, 6], [3, 9]]
```

计算两个列表中每对数字的乘积：

```
>>> list1 = [1, 2, 3]
>>> list2 = [5, 6, 7]
>>> [a*b for a in list1 for b in list2]
[5, 6, 7, 10, 12, 14, 15, 18, 21]
```

计算两个列表中每对数字的和：

```
>>> list1 = [1, 2, 3]
>>> list2 = [5, 6, 7]
>>> [a+b for a in list1 for b in list2]
[6, 7, 8, 7, 8, 9, 8, 9, 10]
```

计算两个列表的逐元素乘积：

```
>>> [list1[i]*list2[i] for i in range(len(list1))]
[8, 12, -54]
```

### 其他列表相关函数

Python 提供了其他可用于列表的函数，例如 `append()`、`insert()`、`delete()`、`pop()` 和 `extend()`。Python 还支持 `index()`、`count()`、`sort()` 和 `reverse()` 函数。以下代码块中说明了这些函数的示例。

定义一个 Python 列表（注意允许重复项）：

```
>>> a = [1, 2, 3, 2, 4, 2, 5]
```

显示 1 和 2 的出现次数：

```
>>> print a.count(1), a.count(2)
1 3
```

在位置 3 插入 -8：

```
>>> a.insert(3, -8)
>>> a
[1, 2, 3, -8, 2, 4, 2, 5]
```

移除 3 的出现：

```
>>> a.remove(3)
>>> a
[1, 2, -8, 2, 4, 2, 5]
```

移除 1 的出现：

```
>>> a.remove(1)
>>> a
[2, -8, 2, 4, 2, 5]
```

向列表追加 19：

```
>>> a.append(19)
>>> a
[2, -8, 2, 4, 2, 5, 19]
```

打印 19 在列表中的索引：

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

用列表 b 扩展列表 a：

```
>>> b = [100, 200, 300]
>>> a.extend(b)
>>> a
[-8, 2, 2, 2, 4, 5, 19, 100, 200, 300]
```

移除第一个出现的 2：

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

既然你已经了解了如何使用列表相关操作，下一节将向你展示如何将 Python 列表用作栈。

### 将列表用作栈和队列

栈是一种 LIFO（“后进先出”）数据结构，具有 `push()` 和 `pop()` 函数，分别用于添加和移除元素。栈中最近添加的元素位于顶部位置，因此是第一个可以从栈中移除的元素。

以下代码块说明了如何在 Python 中创建栈，以及从栈中移除和追加项目。创建一个 Python 列表（我们将用作栈）：

```
>>> s = [1, 2, 3, 4]
```

向栈追加 5：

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

队列是一种 FIFO（先进先出）数据结构，具有 `insert()` 和 `pop()` 函数，分别用于插入和移除元素。队列中最近添加的元素位于顶部位置，因此是最后一个可以从队列中移除的元素。

以下代码块说明了如何在 Python 中创建队列，以及向队列中插入和追加项目。

创建一个 Python 列表（我们将用作队列）：

```
>>> q = [1, 2, 3, 4]
```

在队列开头插入 5：

```
>>> q.insert(0, 5)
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

前面的代码使用 `q.insert(0, 5)` 在开头插入，使用 `q.pop()` 从末尾移除。但是，请记住，在 Python 中 `insert()` 操作很慢：在位置 0 插入需要将底层数组中的所有元素向下复制一个位置。因此，请使用 `collections.deque` 配合 `coll.appendleft()` 和 `coll.pop()`，其中 `coll` 是 Collection 类的一个实例。

下一节将向你展示如何在 Python 中处理向量。

### 处理向量

向量是一维数值数组，你可以执行基于向量的操作，例如加法、减法和内积。清单 3.6 显示了 `MyVectors.py` 的内容，该文件说明了如何执行基于向量的操作。

##### 清单 3.6：MyVectors.py

```python
v1 = [1, 2, 3]
v2 = [1, 2, 3]
v3 = [5, 5, 5]

s1 = [0, 0, 0]
d1 = [0, 0, 0]
p1 = 0

print("Initial Vectors")
print('v1:', v1)
print('v2:', v2)
print('v3:', v3)

for i in range(len(v1)):
    d1[i] = v3[i] - v2[i]
    s1[i] = v3[i] + v2[i]
    p1 = v3[i] * v2[i] + p1

print("After operations")
print('d1:', d1)
print('s1:', s1)
print('p1:', p1)
```

清单 3.6 首先定义了三个 Python 列表，每个列表代表一个向量。列表 `d1` 和 `s1` 分别表示 `v2` 的差值和 `v2` 的和。数字 `p1` 表示 `v3` 和 `v2` 的“内积”（也称为“点积”）。清单 3.6 的输出如下：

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

### 处理矩阵

二维矩阵是一个二维的值数组，你可以轻松创建这样的矩阵。例如，以下代码块演示了如何访问二维矩阵中的不同元素：

```python
mm = [["a", "b", "c"], ["d", "e", "f"], ["g", "h", "i"]]
print('mm:        ', mm)
print('mm[0]:     ', mm[0])
print('mm[0][1]:', mm[0][1])
```

上述代码块的输出如下：

```
mm:         [['a', 'b', 'c'], ['d', 'e', 'f'], ['g', 'h', 'i']]
mm[0]:       ['a', 'b', 'c']
mm[0][1]: b
```

清单 3.7 展示了 `My2DMatrix.py` 的内容，说明了如何创建和填充一个二维矩阵。

##### 清单 3.7：My2DMatrix.py

```python
rows = 3
cols = 3

my2DMatrix = [[0 for i in range(rows)] for j in range(rows)]
print('Before:', my2DMatrix)

for row in range(rows):
    for col in range(cols):
        my2DMatrix[row][col] = row * row + col * col
print('After: ', my2DMatrix)
```

清单 3.7 初始化了变量 `rows` 和 `cols`，然后使用它们创建一个 `rows x cols` 的矩阵 `my2DMatrix`，其初始值均为 0。清单 3.7 的下一部分包含一个嵌套循环，该循环将 `my2DMatrix` 中位置为 `(row, col)` 的元素初始化为值 `row*row+col*col`。清单 3.7 的最后一行代码打印 `my2DArray` 的内容。清单 3.7 的输出如下：

```
Before:  [[0, 0, 0], [0, 0, 0], [0, 0, 0]]
After:   [[0, 1, 4], [1, 2, 5], [4, 5, 8]]
```

### 用于矩阵的 NumPy 库

`NumPy` 库（你可以通过 `pip` 安装）有一个用于在 `Python` 中操作矩阵的矩阵对象。以下示例说明了 `NumPy` 的一些功能。
初始化一个矩阵 `m`，然后显示其内容：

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

下一个代码片段返回矩阵 m 的逆矩阵（如果存在）：

```python
>>> m.I
matrix([[ 0.33043478, -0.02608696,  0.09565217],
       [-0.15217391,  0.13043478,  0.02173913],
       [ 0.12173913,  0.09565217, -0.0173913 ]])
```

下一个代码片段定义了一个向量 v，然后计算乘积 m*v：

```python
>>> v = np.matrix([[2], [3], [4]])
>>> v
matrix([[2], [3], [4]])
>>> m * v
matrix([[ 8], [32], [ 2]])
```

下一个代码片段导入 `numpy.linalg` 子包，然后计算矩阵 m 的行列式：

```python
>>> import numpy.linalg
>>> numpy.linalg.det(m)
-229.99999999999983
```

下一个代码片段查找矩阵 m 的特征值：

```python
>>> numpy.linalg.eigvals(m)
array([-13.11474312,  2.75956154,  6.35518158])
```

下一个代码片段查找方程 m*x = v 的解：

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
在本章前面，你学习了如何使用 `Python` 列表来模拟队列。但是，Python 中也有一个队列对象。以下代码片段说明了如何在 Python 中使用队列。

```python
>>> from collections import deque
>>> q = deque('', maxlen=10)
>>> for i in range(10, 20):
...     q.append(i)
...
>>> print(q)
deque([10, 11, 12, 13, 14, 15, 16, 17, 18, 19], maxlen=10)
```

下一节将向你展示如何在 Python 中使用元组。

### 元组（不可变列表）

Python 支持一种称为 *元组* 的数据类型，它由逗号分隔的值组成，没有括号（方括号用于列表，圆括号用于数组，花括号用于字典）。Python 元组的各种示例如下：

https://docs.python.org/3.6/tutorial/datastructures.html#tuples-and-sequences

以下代码块说明了如何在 Python 中创建元组以及如何从现有类型创建新元组。
定义一个 Python 元组 `t`，如下所示：

```python
>>> t = 1, 'a', 2, 'hello', 3
>>> t
(1, 'a', 2, 'hello', 3)
```

显示 t 的第一个元素：

```python
>>> t[0]
1
```

创建一个包含 10、11 和 t 的元组 v：

```python
>>> v = 10, 11, t
>>> v
(10, 11, (1, 'a', 2, 'hello', 3))
```

尝试修改 t 的一个元素（它是不可变的）：

```python
>>> t[0] = 1000
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

Python 的“去重”很有用，因为你可以从集合中移除重复项并获得一个列表，如下所示：

```python
>>> lst = list(set(lst))
```

> 在列表上使用 "in" 运算符进行搜索的时间复杂度是 O(n)，而在集合上使用 "in" 运算符的时间复杂度是 O(1)。

下一节讨论 Python 集合。

### 集合

Python 集合是一个不包含重复元素的无序集合。使用花括号或 `set()` 函数来创建集合。集合对象支持集合理论运算，如并集、交集和差集。

> 注意：需要使用 `set()` 来创建空集合，因为 `{}` 会创建一个空字典。

以下代码块说明了如何使用 Python 集合。创建一个元素列表：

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

从 s 中减去 n：

```python
>>> s - n
set([])
```

从 n 中减去 s：

```python
>>> n - s
set(['d'])
>>>
```

s 和 n 的并集：

```python
>>> s | n
set(['a', 'c', 'b', 'd'])
```

s 和 n 的交集：

```python
>>> s & n
set(['a', 'c', 'b'])
```

s 和 n 的对称差集：

```python
>>> s ^ n
set(['d'])
```

下一节将向你展示如何使用 Python 字典。

### 字典

Python 有一种称为“字典”的键/值结构，它是一个哈希表。Python 字典（以及一般的哈希表）可以在常数时间内检索键的值，无论字典中有多少条目（集合也是如此）。你可以将集合本质上视为字典实现的键（而不是值）。

字典的内容可以写成一系列键:值对，如下所示：

```python
dict1 = {key1: value1, key2: value2, ... }
```

“空字典”只是一对空的花括号 {}。

#### 创建字典

Python 字典（或哈希表）包含一对花括号内的冒号分隔的键/值绑定，如下所示：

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

Python 字典还提供了 get 方法，用于检索键值：

```
>>> dict1.get('x')
1
>>> dict1.get('y')
2
>>> dict1.get('z')
```

如你所见，当引用字典中未定义的键时，Python 的 get() 方法返回 None（显示为空字符串）而不是错误。你也可以使用字典推导式从表达式创建字典，如下所示：

```
>>> {x: x**3 for x in (1, 2, 3)}
{1: 1, 2: 8, 3: 37}
```

#### 检查字典中的键

你可以轻松检查 Python 字典中是否存在某个键，如下所示：

```
>>> 'x' in dict1
True
>>> 'z' in dict1
False
```

使用方括号来查找或设置字典中的值。例如，`dict['abc']` 查找与键 'abc' 关联的值。你可以使用字符串、数字和元组作为键值，并且可以使用任何类型作为值。
如果你访问字典中不存在的值，Python 会抛出 KeyError。因此，使用 "in" 运算符来检查键是否在字典中。或者，使用 `dict.get(key)`，它返回值，如果键不存在则返回 None。你甚至可以使用表达式 `get(key, not-found-string)` 来指定键未找到时返回的值。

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

for key, value in MyDict.iteritems():
    print key, value
```

上述代码块的输出如下：

```
y 7
x 5
z 13
```

#### 从字典中插值数据

`%` 运算符通过名称将 Python 字典中的值替换到字符串中。清单 3.8 包含一个示例。

##### 清单 3.8: InterpolateDict1.py

```
hash = {}
hash['beverage'] = 'coffee'
hash['count'] = 3

# %d 用于整数，%s 用于字符串
s = 'Today I drank %(count)d cups of %(beverage)s' % hash
print('s:', s)
```

上述代码块的输出如下：

```
Today I drank 3 cups of coffee
```

### 字典函数和方法

Python 为字典提供了各种函数和方法，例如 `cmp()`、`len()` 和 `str()`，它们分别用于比较两个字典、返回字典的长度以及显示字典的字符串表示。

你还可以使用函数操作 Python 字典的内容：`clear()` 移除所有元素，`copy()` 返回浅拷贝，`get()` 检索键的值，`items()` 显示字典的 (键, 值) 对，`keys()` 显示字典的键，`values()` 返回字典的值列表。

### 字典格式化

`%` 运算符可以方便地通过名称将 `dict` 中的值替换到字符串中：

```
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

下一节将向你展示如何创建有序的 Python 字典。

### 有序字典

常规的 Python 字典以任意顺序遍历键/值对。Python 2.7 在 `collections` 模块中引入了一个新的 `OrderedDict` 类。`OrderedDict` API 提供了与常规字典相同的接口，但根据键首次插入的顺序，以保证的顺序遍历键和值：

```
>>> from collections import OrderedDict
>>> d = OrderedDict([('first', 1),
...                   ('second', 2),
...                   ('third', 3)])
>>> d.items()
[('first', 1), ('second', 2), ('third', 3)]
```

如果新条目覆盖了现有条目，原始插入位置保持不变：

```
>>> d['second'] = 4
>>> d.items()
[('first', 1), ('second', 4), ('third', 3)]
```

删除条目并重新插入会将其移动到末尾：

```
>>> del d['second']
>>> d['second'] = 5
>>> d.items()
[('first', 1), ('third', 3), ('second', 5)]
```

### 字典排序

Python 允许你对字典中的条目进行排序。例如，你可以修改上一节中的代码，以显示按字母顺序排序的单词及其相关的单词计数。

### Python 多重字典

你可以定义 Python 字典中的条目，使其引用列表或其他类型的 Python 结构。清单 3.9 展示了 MultiDictionary1.py 的内容，说明了如何定义更复杂的字典。

##### 清单 3.9: MultiDictionary1.py

```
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

```
first: {'a': [1, 2, 3], 'b': [4, 5]}
second: defaultdict(<type 'list'>, {'a': [1, 2], 'b': [4]})
third: defaultdict(<type 'set'>, {'a': set([1, 2]), 'b': set([4])})
```

下一节讨论本章前面部分未讨论的其他 Python 序列类型。

### Python 中的其他序列类型

Python 支持 7 种序列类型：`str`、`unicode`、`list`、`tuple`、`bytearray`、`buffer` 和 `xrange`。

你可以使用 `enumerate()` 函数遍历序列，同时检索位置索引和相应的值。

```
>>> for i, v in enumerate(['x', 'y', 'z']):
...     print i, v
...
0 x
1 y
2 z
```

`bytearray` 对象通过内置函数 `bytearray()` 创建。虽然 `buffer` 对象不被 Python 语法直接支持，但你可以通过内置的 `buffer()` 函数创建它们。

`xrange` 类型的对象通过 `xrange()` 函数创建。`xrange` 对象类似于 `buffer`，因为没有特定的语法来创建它们。此外，`xrange` 对象不支持切片、连接或重复等操作。

至此，你已经看到了本书剩余章节中将遇到的所有 `Python` 类型，因此讨论 Python 中的可变和不可变类型是合理的，这是下一节的主题。

### Python 中的可变和不可变类型

Python 将其数据表示为对象。其中一些对象（如列表和字典）是可变的，这意味着你可以更改它们的内容而不更改它们的身份。像整数、浮点数、字符串和元组这样的对象是不可更改的。要理解的关键点是更改值与为对象分配新值之间的区别；你不能更改字符串，但可以为其分配一个不同的值。可以通过检查对象的 `id` 值来验证此细节，如清单 3.10 所示。

##### 清单 3.10: Mutability.py

```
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

```
id #1: 4297972672
first char: a
Cannot perform reassignment
id #2: 4299809336
id #3: 4299777872
```

因此，如果一个 `Python` 类型的值不能被更改（即使可以为该类型分配新值），那么它就是不可变的；否则，Python 类型就是可变的。`Python` 不可变对象的类型是 `bytes`、`complex`、`float`、`int`、`str` 或 `tuple`。另一方面，字典、列表和集合是可变的。哈希表中的键必须是不可变类型。

由于字符串在 `Python` 中是不可变的，除非你使用连接构造第二个字符串，否则无法在给定文本字符串的“中间”插入字符串。例如，假设你有字符串：

```
"this is a string"
```

并且你想创建以下字符串：

```
"this is a longer string"
```

以下 `Python` 代码块说明了如何执行此任务：

```
text1 = "this is a string"
text2 = text1[0:10] + "longer" + text1[9:]
print 'text1:',text1
print 'text2:',text2
```

上述代码块的输出如下：

```
text1: this is a string
text2: this is a longer string
```

### `type()` 函数

`type()` 原语返回任何对象的类型，包括 `Python` 原语、函数和用户定义的对象。以下代码示例显示了整数和字符串的类型：

```
var1 = 123
var2 = 456.78
print "type var1: ",type(var1)
print "type var2: ",type(var2)
```

上述代码块的输出如下：

```
type var1:  <type 'int'>
type var2:  <type 'float'>
```

## 总结

本章向你展示了如何使用各种 `Python` 数据结构。特别是，你学习了元组、集合和字典。接下来，你学习了如何使用列表以及如何使用列表相关操作来提取子列表。此外，你还学习了如何在 `Python` 中使用字典、元组和集合。

# 第四章

## NumPy与Pandas简介

本章前半部分首先快速介绍Python的NumPy包，随后简要介绍Pandas及其一些实用功能。Python的Pandas包提供了一套丰富而强大的API，用于管理数据集。这些API对于涉及动态“切片和切块”数据集子集的机器学习和深度学习任务非常有用。

第一节包含NumPy中数组操作的示例，并对比了列表和数组的一些相同API。此外，你将看到计算数组元素的指数相关值（平方、立方等）是多么容易。

第二节介绍子范围，这在机器学习任务中提取数据集部分时非常有用（且经常使用）。特别是，你将看到处理向量和数组的负（-1）子范围的代码示例，因为它们对向量和数组的解释方式不同。

本章第三部分深入探讨其他NumPy方法，包括`reshape()`方法，这在处理图像文件时极其有用（且非常常见）：一些TensorFlow API需要将二维的(R, G, B)值数组转换为相应的一维向量。

本章第四部分简要描述Pandas及其一些实用功能。本节包含展示DataFrame一些优秀特性的代码示例，并简要讨论Series，这是Pandas的两个主要特性。本章第二部分讨论了你可以创建的各种类型的DataFrame，例如数值型和布尔型DataFrame。此外，你将看到使用NumPy函数和随机数创建DataFrame的示例。

本章第五节向你展示如何使用各种操作来操作DataFrame的内容。特别是，你还将看到展示如何从CSV文件、Excel电子表格和从URL检索的数据创建Pandas DataFrame的代码示例。本章第三节概述了你可以使用Pandas API执行的重要数据清理任务。

### 什么是NumPy？

NumPy是一个Python库，提供了许多便捷方法以及更好的性能。NumPy为Python中的科学计算提供了核心库，具有高性能的多维数组和良好的向量化数学函数，以及对线性代数和随机数的支持。
NumPy模仿了MatLab，支持列表、数组等。NumPy比Matlab更易于使用，并且在TensorFlow代码以及Python代码中都很常见。

### 实用的NumPy特性

NumPy包提供了`ndarray`对象，它封装了同构数据类型的多维数组。许多`ndarray`操作在编译代码中执行以提高性能。
请记住NumPy数组和标准Python序列之间的以下重要区别：

- NumPy数组具有固定大小，而Python列表可以动态扩展。每当你修改`ndarray`的大小时，都会创建一个新数组并删除原始数组。
- NumPy数组是同构的，这意味着NumPy数组中的元素必须具有相同的数据类型。除了对象类型的NumPy数组外，任何其他数据类型的NumPy数组中的元素在内存中必须具有相同的大小。
- NumPy数组支持对大量数据执行各种类型操作的更高效执行（并且需要更少的代码）。
- 许多基于Python的科学包依赖于NumPy数组，并且对NumPy数组的了解变得越来越重要。

既然你对NumPy有了大致的了解，让我们深入探讨一些示例，说明如何使用NumPy数组，这是下一节的主题。

### 什么是NumPy数组？

数组是一组连续的内存位置，用于存储数据。数组中的每个项目称为元素。数组中的元素数量称为数组的维度。典型的数组声明如下所示：

```
arr1 = np.array([1,2,3,4,5])
```

前面的代码片段将`arr1`声明为一个包含五个元素的数组，你可以通过`arr1[0]`到`arr1[4]`来访问它们。请注意，第一个元素的索引值为0，第二个元素的索引值为1，依此类推。因此，如果你声明一个包含100个元素的数组，那么第100个元素的索引值为99。

> **注意** *NumPy数组中的第一个位置索引为0。*

NumPy将数组视为向量。数学运算是逐元素执行的。请记住以下区别：“加倍”一个数组会将每个元素*乘以*2，而“加倍”一个列表会将列表*附加*到自身。
清单4.1展示了`nparray1.py`的内容，说明了NumPy数组上的一些操作。

##### 清单4.1：nparray1.py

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

清单4.1定义了变量`list1`和`list2`（它们是Python列表），以及变量`arr1`和`arr2`（它们是数组），并打印它们的值。启动清单4.1的输出如下：

```
[1, 2, 3, 4, 5]
[1 2 3 4 5]
[(1, 2, 3), (4, 5, 6)]
[[1 2 3]
 [4 5 6]]
```

如你所见，Python列表和数组非常容易定义，现在我们准备看看列表和数组的一些循环操作。

### 使用循环

清单4.2展示了`loop1.py`的内容，说明了如何遍历NumPy数组和Python列表的元素。

##### 清单4.2：loop1.py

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

清单4.2初始化了变量`list`（一个Python列表）和变量`arr1`（一个NumPy数组）。清单4.2的下一部分包含两个循环，每个循环都遍历`list`和`arr1`中的元素。如你所见，两个循环的语法是相同的。启动清单4.2的输出如下：

```
1
2
3
1
2
3
```

### 向数组追加元素（1）

清单4.3展示了`append1.py`的内容，说明了如何向NumPy数组和Python列表追加元素。

##### 清单4.3：append1.py

```
import numpy as np

arr1 = np.array([1,2,3])

# 这些不起作用：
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

清单4.3初始化了变量`list`（一个Python列表）和变量`arr1`（一个NumPy数组）。启动清单4.3的输出如下：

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

### 向数组追加元素（2）

清单4.4展示了`append2.py`的内容，说明了如何向NumPy数组和Python列表追加元素。

##### 清单4.4：append2.py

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

清单4.4初始化了变量`arr1`（一个NumPy数组）。请注意，NumPy数组没有“append”方法：此方法通过NumPy本身提供。Python列表和NumPy数组之间的另一个重要区别：“+”运算符连接Python列表，而此运算符加倍NumPy数组中的元素。启动清单4.4的输出如下：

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

### 乘法列表和数组

清单4.5展示了`multiply1.py`的内容，说明了如何乘以Python列表和NumPy数组中的元素。

##### 清单4.5：multiply1.py

```
import numpy as np

list1 = [1,2,3]
arr1  = np.array([1,2,3])
print('list:  ',list1)
print('arr1:  ',arr1)
print('2*list:',2*list)
print('2*arr1:',2*arr1)
```

清单4.5包含一个名为`list`的Python列表和一个名为`arr1`的NumPy数组。`print()`语句显示`list`和`arr1`的内容以及`list1`和`arr1`加倍的结果。回想一下，“加倍”Python列表与加倍Python数组是不同的，你可以在启动清单4.5的输出中看到：

```
('list:  ', [1, 2, 3])
('arr1:  ', array([1, 2, 3]))
('2*list:', [1, 2, 3, 1, 2, 3])
('2*arr1:', array([2, 4, 6]))
```

### 加倍列表中的元素

清单4.6展示了`double_list1.py`的内容，说明了如何加倍Python列表中的元素。

##### 清单4.6：double_list1.py

```
import numpy as np

list1 = [1,2,3]
list2 = []

for e in list1:
    list2.append(2*e)

print('list1:',list1)
print('list2:',list2)
```

清单4.6包含一个名为`list1`的Python列表和一个名为`list2`的空NumPy列表。下一段代码片段遍历`list1`的元素并将它们追加到变量`list2`。一对`print()`语句显示 `list1` 和 `list2` 的内容以证明它们是相同的。运行清单 4.6 的输出如下：

```
('list: ', [1, 2, 3])
('list2:', [2, 4, 6])
```

### 列表与指数

清单 4.7 展示了 `exponent_list1.py` 的内容，该文件演示了如何计算 Python 列表中元素的指数。

##### 清单 4.7：exponent_list1.py

```
import numpy as np

list1 = [1,2,3]
list2 = []

for e in list1:
    list2.append(e*e) # e*e = squared

print('list1:',list1)
print('list2:',list2)
```

清单 4.7 包含一个名为 `list1` 的 Python 列表和一个名为 `list2` 的空 NumPy 列表。接下来的代码片段遍历 `list1` 的元素，并将每个元素的平方追加到变量 `list2` 中。一对 `print()` 语句显示了 `list1` 和 `list2` 的内容。运行清单 4.7 的输出如下：

```
('list1:', [1, 2, 3])
('list2:', [1, 4, 9])
```

### 数组与指数

清单 4.8 展示了 `exponent_array1.py` 的内容，该文件演示了如何计算 NumPy 数组中元素的指数。

##### 清单 4.8：exponent_array1.py

```
import numpy as np

arr1 = np.array([1,2,3])
arr2 = arr1**2
arr3 = arr1**3

print('arr1:',arr1)
print('arr2:',arr2)
print('arr3:',arr3)
```

清单 4.8 包含一个名为 `arr1` 的 NumPy 数组，随后是两个名为 `arr2` 和 `arr3` 的 NumPy 数组。注意 NumPy 数组 `arr2` 是以 `arr1` 元素的平方进行初始化的紧凑方式，随后 NumPy 数组 `arr3` 是以 `arr1` 元素的立方进行初始化的。三个 `print()` 语句显示了 `arr1`、`arr2` 和 `arr3` 的内容。运行清单 4.8 的输出如下：

```
('arr1:', array([1, 2, 3]))
('arr2:', array([1, 4, 9]))
('arr3:', array([1, 8, 27]))
```

### 数学运算与数组

清单 4.9 展示了 `mathops_array1.py` 的内容，该文件演示了如何计算 NumPy 数组中元素的指数。

##### 清单 4.9：mathops_array1.py

```
import numpy as np

arr1 = np.array([1,2,3])
sqrt = np.sqrt(arr1)
log1 = np.log(arr1)
exp1 = np.exp(arr1)

print('sqrt:',sqrt)
print('log1:',log1)
print('exp1:',exp1)
```

清单 4.9 包含一个名为 `arr1` 的 NumPy 数组，随后是三个名为 `sqrt`、`log1` 和 `exp1` 的 NumPy 数组，它们分别用 `arr1` 元素的平方根、对数和指数值进行初始化。三个 `print()` 语句显示了 `sqrt`、`log1` 和 `exp1` 的内容。运行清单 4.9 的输出如下：

```
('sqrt:', array([1.        , 1.41421356, 1.73205081]))
('log1:', array([0.        , 0.69314718, 1.09861229]))
('exp1:', array([2.71828183, 7.3890561 , 20.08553692]))
```

### 使用向量处理“-1”子范围

清单 4.10 展示了 `npsubarray2.py` 的内容，该文件演示了如何计算 NumPy 数组中元素的指数。

##### 清单 4.10：npsubarray2.py

```
import numpy as np

# -1 => "all except the last element in ..." (row or col)
arr1 = np.array([1,2,3,4,5])
print('arr1:',arr1)
print('arr1[0:-1]:',arr1[0:-1])
print('arr1[1:-1]:',arr1[1:-1])
print('arr1[::-1]:', arr1[::-1]) # reverse!
```

清单 4.10 包含一个名为 `arr1` 的 NumPy 数组，随后是四个 `print` 语句，每个语句显示 `arr1` 中不同的值子范围。运行清单 4.10 的输出如下：

```
('arr1:', array([1, 2, 3, 4, 5]))
('arr1[0:-1]:', array([1, 2, 3, 4]))
('arr1[1:-1]:', array([2, 3, 4]))
('arr1[::-1]:', array([5, 4, 3, 2, 1]))
```

### 使用数组处理“-1”子范围

清单 4.11 展示了 `np2darray2.py` 的内容，该文件演示了如何计算 NumPy 数组中元素的指数。

##### 清单 4.11：np2darray2.py

```
import numpy as np

# -1 => "the last element in ..." (row or col)

arr1 = np.array([(1,2,3),(4,5,6),(7,8,9),(10,11,12)])
print('arr1:', arr1)
print('arr1[-1,:]:', arr1[-1,:])
print('arr1[:,-1]:', arr1[:,-1])
print('arr1[-1:,-1]:',arr1[-1:,-1])
```

清单 4.11 包含一个名为 `arr1` 的 NumPy 数组，随后是四个 `print` 语句，每个语句显示 `arr1` 中不同的值子范围。运行清单 4.11 的输出如下：

```
('arr1:', array([[1, 2, 3],
               [4, 5, 6],
               [7, 8, 9],
               [10, 11, 12]]))
('arr1[-1,:]', array([10, 11, 12]))
('arr1[:,-1]:', array([3, 6, 9, 12]))
('arr1[-1:,-1]]', array([12]))
```

### 其他有用的 NumPy 方法

除了你在本节之前的代码示例中看到的 NumPy 方法外，以下（通常命名直观的）NumPy 方法也非常有用。

-   方法 `np.zeros()` 用 0 值初始化一个数组。
-   方法 `np.ones()` 用 1 值初始化一个数组。
-   方法 `np.empty()` 用 0 值初始化一个数组。
-   方法 `np.arange()` 提供一个数字范围。
-   方法 `np.shape()` 显示对象的形状。
-   方法 `np.reshape()` <= 非常有用！。
-   方法 `np.linspace()` <= 在回归中很有用。
-   方法 `np.mean()` 计算一组数字的平均值。
-   方法 `np.std()` 计算一组数字的标准差。

虽然 `np.zeros()` 和 `np.empty()` 都用 0 初始化一个二维数组，但 `np.zeros()` 所需的执行时间更少。你也可以使用 `np.full(size, 0)`，但这个方法是这三种方法中最慢的。

`reshape()` 方法和 `linspace()` 方法分别对于改变数组的维度和生成数值列表非常有用。`reshape()` 方法经常出现在 TensorFlow 代码中，而 `linspace()` 方法对于在线性回归中生成一组数字很有用。

`mean()` 和 `std()` 方法对于计算一组数字的平均值和标准差很有用。例如，你可以使用这两个方法来调整高斯分布中的值，使其平均值为 0，标准差为 1。这个过程称为标准化高斯分布。

### 数组与向量运算

清单 4.12 展示了 `array_vector.py` 的内容，该文件演示了如何对 NumPy 数组中的元素执行向量运算。

##### 清单 4.12：array_vector.py

```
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

清单 4.12 包含两个名为 `a` 和 `b` 的 NumPy 数组，随后是八个 print 语句，每个语句显示对 NumPy 数组 `a` 和 `b` “应用”不同算术运算的结果。运行清单 4.12 的输出如下：

```
('a    : ', array([[1, 2], [3, 4]]))
('b    : ', array([[5, 6], [7, 8]]))
('a + b: ', array([[ 6,  8], [10, 12]]))
('a - b: ', array([[-4, -4], [-4, -4]]))
('a * b: ', array([[ 5, 12], [21, 32]]))
('a / b: ', array([[0, 0], [0, 0]]))
('b / a: ', array([[5, 3], [2, 2]]))
('a.dot(b):', array([[19, 22], [43, 50]]))
```

### NumPy 与点积 (1)

清单 4.13 展示了 `dotproduct1.py` 的内容，该文件演示了如何对 NumPy 数组中的元素执行点积运算。

##### 清单 4.13：dotproduct1.py

```
import numpy as np

a = np.array([1,2])
b = np.array([2,3])

dot2 = 0
for e,f in zip(a,b):
    dot2 += e*f

print('a:    ',a)
print('b:    ',b)
print('a*b: ',a*b)
print('dot1:',a.dot(b))
print('dot2:',dot2)
```

清单 4.13 包含两个名为 `a` 和 `b` 的 NumPy 数组，随后是一个简单的循环，用于计算 `a` 和 `b` 的点积。下一节包含五个 print 语句，显示 `a` 和 `b` 的内容，以及以三种不同方式计算的它们的内积。运行清单 4.13 的输出如下：

```
('a:    ', array([1, 2]))
('b:    ', array([2, 3]))
('a*b: ', array([2, 6]))
('dot1:', 8)
('dot2:', 8)
```

### NumPy 与点积 (2)

NumPy 数组支持一个“dot”方法，用于计算数字数组的内积，该方法使用与你用于计算一对向量的内积。清单4.14展示了`dotproduct2.py`的内容，该文件演示了如何计算两个NumPy数组的点积。

##### 清单 4.14: dotproduct2.py

```python
import numpy as np

a = np.array([1,2])
b = np.array([2,3])

print('a:          ',a)
print('b:          ',b)
print('a.dot(b):   ',a.dot(b))
print('b.dot(a):   ',b.dot(a))
print('np.dot(a,b):',np.dot(a,b))
print('np.dot(b,a):',np.dot(b,a))
```

清单4.14包含两个名为`a`和`b`的NumPy数组，随后是六个`print`语句，用于显示`a`和`b`的内容，以及以三种不同方式计算的内积。运行清单4.14的输出如下：

```
('a:          ', array([1, 2]))
('b:          ', array([2, 3]))
('a.dot(b):   ', 8)
('b.dot(a):   ', 8)
('np.dot(a,b):', 8)
('np.dot(b,a):', 8)
```

### NUMPY与向量的“范数”

向量（或数字数组）的“范数”是向量的长度，即向量与自身的点积的平方根。NumPy还提供了“sum”和“square”函数，可用于计算向量的范数。

清单4.15展示了`array_norm.py`的内容，该文件演示了如何计算NumPy数字数组的大小（“范数”）。

##### 清单 4.15: array_norm.py

```python
import numpy as np

a = np.array([2,3])
asquare = np.square(a)
asqsum  = np.sum(np.square(a))
anorm1  = np.sqrt(np.sum(a*a))
anorm2  = np.sqrt(np.sum(np.square(a)))
anorm3  = np.linalg.norm(a)

print('a:       ',a)
print('asquare:',asquare)
print('asqsum:  ',asqsum)
print('anorm1:  ',anorm1)
print('anorm2:  ',anorm2)
print('anorm3:  ',anorm3)
```

清单4.15包含一个初始NumPy数组`a`，随后是NumPy数组`asquare`以及数值`asqsum`、`anorm1`、`anorm2`和`anorm3`。NumPy数组`asquare`包含NumPy数组`a`中元素的平方，数值`asqsum`包含NumPy数组`asquare`中元素的和。

接下来，数值`anorm1`等于`a`中元素平方和的平方根。数值`anorm2`与`anorm1`相同，但计算方式略有不同。最后，数值`anorm3`等于`anorm2`，但如你所见，`anorm3`是通过单个NumPy方法计算的，而`anorm2`需要一系列NumPy方法。

清单4.15的最后一部分由六个`print()`语句组成，每个语句显示计算出的值。运行清单4.15的输出如下：

```
('a:       ', array([2, 3]))
('asquare:', array([4, 9]))
('asqsum:  ', 13)
('anorm1:  ', 3.605551275463989)
('anorm2:  ', 3.605551275463989)
('anorm3:  ', 3.605551275463989)
```

### NUMPY与其他操作

NumPy提供了“*”运算符，用于将两个向量的分量相乘，生成第三个向量，其分量是初始向量对的对应分量的乘积。此操作称为**Hadamard积**，以法国数学家Jacques Hadamard命名。如果你将第三个向量的分量相加，其和等于初始向量对的内积。

清单4.16展示了`otherops.py`的内容，该文件演示了如何对NumPy数组执行其他操作。

##### 清单 4.16: otherops.py

```python
import numpy as np

a = np.array([1,2])
b = np.array([3,4])

print('a:       ',a)
print('b:       ',b)
print('a*b:          ', a*b)
print('np.sum(a*b):   ', np.sum(a*b))
print('(a*b.sum()):   ', (a*b).sum())
```

清单4.16包含两个名为`a`和`b`的NumPy数组，随后是五个`print`语句，用于显示`a`和`b`的内容、它们的Hadamard积，以及以两种不同方式计算的内积。运行清单4.16的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([3, 4]))
('a*b:          ', array([3, 8]))
('np.sum(a*b):   ', 11)
('(a*b.sum()):   ', 11)
```

### NUMPY与`reshape()`方法

NumPy数组支持“reshape”方法，该方法允许你重构数字数组的维度。通常，如果一个NumPy数组包含`m`个元素（其中`m`是正整数），那么该数组可以重构为`m1 x m2`的NumPy数组，其中`m1`和`m2`是满足`m1*m2 = m`的正整数。

清单4.17展示了`numpy_reshape.py`的内容，该文件演示了如何在NumPy数组上使用`reshape()`方法。

##### 清单 4.17: numpy_reshape.py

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

清单4.17包含一个名为`x`的NumPy数组，其维度为3x2，随后是一系列`reshape()`方法的调用，用于重构`x`的内容。第一次调用`reshape()`方法将`x`的形状从3x2更改为2x3。第二次调用将`x`的形状从2x3更改为6x1。第三次调用将`x`的形状从1x6更改为6x1。最后一次调用将`x`的形状从6x1再次更改为1x6。

每次调用`reshape()`方法后都跟着一个`print()`语句，以便你可以看到调用的效果。运行清单4.17的输出如下：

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

NumPy提供了各种内置函数来执行统计计算，例如以下方法列表：

```
np.linspace() <= 适用于回归
np.mean()
np.std()
```

`np.linspace()`方法生成一组在下限和上限之间等间距的数字。`np.mean()`和`np.std()`方法分别计算一组数字的均值和标准差。清单4.18展示了`sample_mean_std.py`的内容，该文件演示了如何从NumPy数组计算统计值。

##### 清单 4.18: sample_mean_std.py

```python
import numpy as np

x2 = np.arange(8)
print 'mean = ',x2.mean()
print 'std  = ',x2.std()

x3 = (x2 - x2.mean())/x2.std()
print 'x3 mean = ',x3.mean()
print 'x3 std  = ',x3.std()
```

清单4.18包含一个NumPy数组`x2`，由前八个整数组成。接下来，调用与`x2`“关联”的`mean()`和`std()`方法，分别计算`x2`元素的均值和标准差。运行清单4.18的输出如下：

```
('a:            ', array([1, 2]))
('b:            ', array([3, 4]))
```

### 计算均值和标准差

本节中的代码示例在上一节的基础上扩展了额外的统计值，清单4.19中的代码可用于任何数据分布。请记住，该代码示例使用随机数仅用于说明目的：运行代码示例后，请将这些数字替换为来自CSV文件或其他包含有意义值的数据集的值。

此外，本节未提供关于四分位数含义的详细信息，但你可以在此处了解四分位数：https://en.wikipedia.org/wiki/Quartile

清单4.19展示了`stat_summary.py`的内容，该文件演示了如何显示来自随机数NumPy数组的各种统计值。

##### 清单 4.19: stat_values.py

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

清单4.19中的数据样本（以粗体显示）来自0到1之间的均匀分布。NumPy的`percentile()`函数计算观测值之间的线性插值（平均值），这对于在具有偶数个值的样本上计算中位数是必需的。正如你所推测的，

### NumPy 函数 `min()` 和 `max()` 用于计算数据样本中的最小值和最大值。运行清单 4.19 的输出如下：

```
Minimum:  0.000
Q1 value: 0.237
Median:   0.500
Mean Val: 0.495
Std Dev:  0.295
Q3 value: 0.747
Maximum:  0.999
```

至此，本章关于 NumPy 的部分就结束了。本章的后半部分将讨论 Pandas 的一些特性。

### 什么是 PANDAS？

Pandas 是一个 Python 包，它与其他 Python 包（如 NumPy、Matplotlib 等）兼容。要安装 Pandas，请打开命令行并为 Python 3.x 执行以下命令：

```
pip3 install pandas
```

在许多方面，Pandas 包具有电子表格的语义，它也支持 xsl、xml、html、csv 文件类型。Pandas 提供了一种名为 DataFrame 的数据类型（类似于 Python 字典），具有极其强大的功能，这将在下一节中讨论。

Pandas DataFrame 支持多种输入类型，例如 ndarrays、列表、字典或 Series。Pandas 还提供了另一种名为 Pandas Series 的数据类型（本章不讨论），这种数据结构提供了另一种管理数据的机制（在线搜索以获取更多详情）。

### Pandas DataFrames

简而言之，Pandas DataFrame 是一种二维数据结构，从行和列的角度来思考这种数据结构会很方便。DataFrame 可以有标签（行和列），并且列可以包含不同的数据类型。

通过类比，将 DataFrame 视为电子表格的对应物可能很有用，这使得它在与 Pandas 相关的 Python 脚本中成为一种非常有用的数据类型。数据集的来源可以是数据文件、数据库表、Web 服务等。Pandas DataFrame 的特性包括：

- dataframe 方法
- dataframe 统计
- 分组、透视和重塑
- 处理缺失数据
- 连接 dataframes

### DataFrames 和数据清洗任务

你需要执行的具体任务取决于数据集的结构和内容。通常，你将执行以下步骤的工作流程（不一定总是按此顺序），所有这些都可以使用 Pandas DataFrame 完成：

- 将数据读入 dataframe。
- 显示 dataframe 的顶部。
- 显示列数据类型。
- 显示非缺失值。
- 用某个值替换 NA。
- 遍历各列。
- 包含每列的统计信息。
- 查找缺失值。
- 缺失值总数。
- 查找缺失值的百分比。
- 对表格值进行排序。
- 打印摘要信息。
- 查找缺失值超过 50% 的列。
- 重命名列。

### 一个带标签的 PANDAS DATAFRAME

清单 4.20 展示了 `pandas_labeled_df.py` 的内容，该示例说明了如何定义一个行和列都带标签的 Pandas DataFrame。

**清单 4.20：pandas_labeled_df.py**

```
import numpy
import pandas

myarray = numpy.array([[10,30,20], [50,40,60],[1000,2000,3000]])

rownames = ['apples', 'oranges', 'beer']
colnames = ['January', 'February', 'March']

mydf = Pandas.DataFrame(myarray, index=rownames,
    columns=colnames)

print(mydf)
print(mydf.describe())
```

清单 4.20 包含两个重要的语句，后面是变量 `myarray`，它是一个 3x3 的数字 NumPy 数组。变量 `rownames` 和 `colnames` 分别为 `myarray` 中数据的行和列提供名称。接下来，变量 `mydf` 被初始化为一个 Pandas DataFrame，其数据源为指定的（即 `myarray`）。

你可能会惊讶地发现，以下输出的第一部分只需要一个 `print` 语句（它只是显示 `mydf` 的内容）。输出的第二部分是通过调用任何 NumPy DataFrame 都可用的 `describe()` 方法生成的。`describe()` 方法非常有用：你会看到各种统计量，例如均值、标准差、最小值和最大值，这些是按列（而非按行）计算的，以及第 25、50 和 75 百分位数的值。清单 4.20 的输出如下：

```
          January  February  March
apples         10        30     20
oranges        50        40     60
beer         1000      2000   3000
          January  February       March
count    3.000000  3.000000    3.000000
mean   353.333333  690.000000 1026.666667
std    560.386771 1134.504297 1709.073823
min     10.000000   30.000000   20.000000
25%     30.000000   35.000000   40.000000
50%     50.000000   40.000000   60.000000
75%    525.000000 1020.000000 1530.000000
max   1000.000000 2000.000000 3000.000000
```

### PANDAS 数值型 DATAFRAMES

清单 4.21 展示了 `pandas_numeric_df.py` 的内容，该示例说明了如何定义一个行和列都是数字（但列标签是字符）的 Pandas DataFrame。

**清单 4.21：`pandas_numeric_df.py`**

```
import pandas as pd

df1 = pd.DataFrame(np.random.randn(10, 4),
    columns=['A','B','C','D'])
df2 = pd.DataFrame(np.random.randn(7, 3),
    columns=['A','B','C'])
df3 = df1 + df2
```

清单 4.21 的核心是初始化 DataFrame `df1` 和 `df2`，然后将 DataFrame `df3` 定义为 `df1` 和 `df2` 的和。清单 4.21 的输出如下：

```
          A         B         C    D
0  0.0457 -0.0141  1.3809  NaN
1 -0.9554 -1.5010  0.0372  NaN
2 -0.6627  1.5348 -0.8597  NaN
3 -2.4529  1.2373 -0.1337  NaN
4  1.4145  1.9517 -2.3204  NaN
5 -0.4949 -1.6497 -1.0846 NaN
6 -1.0476 -1.7486 -0.8055 NaN
7 NaN NaN NaN NaN
8 NaN NaN NaN NaN
9 NaN NaN NaN NaN
```

请记住，涉及 DataFrame 和 Series 的操作的默认行为是将 Series 索引与 DataFrame 列对齐；这会导致按行输出。这里有一个简单的示例：

```
names = pd.Series(['SF', 'San Jose', 'Sacramento'])
sizes = pd.Series([852469, 1015785, 485199])

df = pd.DataFrame({'Cities': names, 'Size': sizes})
df = pd.DataFrame({'City name': names,'sizes': sizes})

print(df)
```

上述代码块的输出如下：

```
   City name    sizes
0         SF   852469
1   San Jose  1015785
2  Sacramento   485199
```

### PANDAS 布尔型 DATAFRAMES

Pandas 支持对 DataFrame 进行布尔运算，例如逻辑或、逻辑与以及一对 DataFrame 的逻辑非。清单 4.22 展示了 pandas_boolean_df.py 的内容，该示例说明了如何定义一个行和列都是布尔值的 Pandas DataFrame。

**清单 4.22：pandas_boolean_df.py**

```
import pandas as pd

df1 = pd.DataFrame({'a' : [1, 0, 1], 'b' : [0, 1, 1]},
                   dtype=bool)
df2 = pd.DataFrame({'a' : [0, 1, 1], 'b' : [1, 1, 0]},
                   dtype=bool)

print("df1 & df2:")
print(df1 & df2)

print("df1 | df2:")
print(df1 | df2)

print("df1 ^ df2:")
print(df1 ^ df2)
```

清单 4.22 初始化了 DataFrame df1 和 df2，然后计算 df1 & df2、df1 | df2、df1 ^ df2，它们分别表示 `df1` 和 `df2` 的逻辑与、逻辑或和逻辑非。运行清单 4.22 中代码的输出如下：

```
df1 & df2:
      a     b
0  False  False
1  False   True
2   True  False
df1 | df2:
      a     b
0   True   True
1   True   True
2   True   True
df1 ^ df2:
      a     b
0   True   True
1   True  False
2  False   True
```

### 转置一个 Pandas DataFrame

`T` 属性（以及 `transpose` 函数）使你能够生成 Pandas DataFrame 的转置，类似于 NumPy ndarray。

例如，以下代码片段定义了一个 Pandas DataFrame `df1`，然后显示 `df1` 的转置：

```
df1 = pd.DataFrame({'a' : [1, 0, 1], 'b' : [0, 1, 1]},
                  dtype=int)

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

```
df1 = pd.DataFrame({'a' : [1, 0, 1], 'b' : [0, 1, 1]},
                  dtype=int)
df2 = pd.DataFrame({'a' : [3, 3, 3], 'b' : [5, 5, 5]},
                  dtype=int)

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

### PANDAS 数据框与随机数

清单 4.23 展示了 `pandas_random_df.py` 的内容，该示例演示了如何创建一个包含随机数的 Pandas 数据框。

清单 4.23：`pandas_random_df.py`

```python
import pandas as pd
import numpy as np

df = pd.DataFrame(np.random.randint(1, 5, size=(5, 2)),
                  columns=['a', 'b'])
df = df.append(df.agg(['sum', 'mean']))

print("Contents of dataframe:")
print(df)
```

清单 4.23 定义了一个 Pandas 数据框 `df`，它由五行两列介于 1 到 5 之间的随机整数组成。请注意，`df` 的列被标记为 “a” 和 “b”。此外，接下来的代码片段追加了两行，分别包含两列数字的总和与平均值。清单 4.23 的输出如下：

```
a b
0 1.0 2.0
1 1.0 1.0
2 4.0 3.0
3 3.0 1.0
4 1.0 2.0
sum 10.0 9.0
mean 2.0 1.8
```

### 合并 PANDAS 数据框 (1)

清单 4.24 展示了 `pandas_combine_df.py` 的内容，该示例演示了如何合并 Pandas 数据框。

清单 4.24：`pandas_combine_df.py`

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

清单 4.24 定义了一个 Pandas 数据框 df，它由五行两列（标记为 “foo1” 和 “foo2”）介于 0 到 5 之间的随机实数组成。清单 4.24 的下一部分显示了 df 和 foo1 的内容。清单 4.24 的输出如下：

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

### 合并 PANDAS 数据框 (2)

Pandas 支持数据框中的 “concat” 方法，用于连接数据框。清单 4.25 展示了 concat_frames.py 的内容，该示例演示了如何合并两个 Pandas 数据框。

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

清单 4.25 的第一行是一个导入语句，随后定义了 Pandas 数据框 `can_weather` 和 `us_weather`，它们分别包含加拿大和美国城市的天气相关信息。Pandas 数据框 `df` 是 `can_weather` 和 `us_weather` 的连接结果。清单 4.25 的输出如下：

|    | city       | humidity | temperature |
|----|------------|----------|-------------|
| 0  | Vancouver  | 40       | 72          |
| 1  | Toronto    | 20       | 65          |
| 2  | Montreal   | 25       | 50          |
| 0  | SF         | 30       | 60          |
| 1  | Chicago    | 15       | 40          |
| 2  | LA         | 55       | 85          |

### 使用 PANDAS 数据框进行数据操作 (1)

举一个简单的例子，假设我们有一个两人公司，按季度跟踪收入和支出，我们想计算每个季度的利润/亏损，以及总的利润/亏损。
清单 4.26 展示了 `pandas_quarterly_df1.py` 的内容，该示例演示了如何定义一个包含收入相关值的 Pandas 数据框。

清单 4.26：pandas_quarterly_df1.py

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [23500, 34000, 57000, 32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)

print("Entire Dataset:\n", df)
print("Quarter:\n", df.Quarter)
print("Cost:\n", df.Cost)
print("Revenue:\n", df.Revenue)
```

清单 4.26 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的硬编码季度信息。通常，这些硬编码值会被来自其他来源（如 CSV 文件）的数据所取代，因此请将此代码示例视为一种简单的方式，用以说明 Pandas 数据框中可用的一些功能。

变量 df 是一个基于 summary 变量中数据的 Pandas 数据框。三个 print 语句分别显示了季度、每个季度的成本和每个季度的收入。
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

### 使用 PANDAS 数据框进行数据操作 (2)

在本节中，让我们假设我们有一个两人公司，按季度跟踪收入和支出，我们想计算每个季度的利润/亏损，以及总的利润/亏损。
清单 4.27 展示了 pandas_quarterly_df2.py 的内容，该示例演示了如何定义一个包含收入相关值的 Pandas 数据框。

清单 4.27：pandas_quarterly_df2.py

```python
import pandas as pd

summary = {
    'Quarter': ['Q1', 'Q2', 'Q3', 'Q4'],
    'Cost':    [23500, 34000, 57000, 32000],
    'Revenue': [40000, 40000, 40000, 40000]
}

df = pd.DataFrame(summary)
print("First Dataset:\n",df)

df['Total'] = df.sum(axis=1)
print("Second Dataset:\n",df)
```

清单 4.27 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的季度信息。变量 `df` 是一个基于 `summary` 变量中数据的 Pandas 数据框。三个 `print` 语句分别显示了季度、每个季度的成本和每个季度的收入。清单 4.27 的输出如下：

```
First Dataset:
   Cost Quarter  Revenue
0 -23500      Q1    40000
1 -34000      Q2    60000
2 -57000      Q3    50000
3 -32000      Q4    30000
Second Dataset:
   Cost Quarter  Revenue  Total
0 -23500      Q1    40000  16500
1 -34000      Q2    60000  26000
2 -57000      Q3    50000  -7000
3 -32000      Q4    30000  -2000
```

### 使用 PANDAS 数据框进行数据操作 (3)

让我们从与上一节相同的假设开始：我们有一个两人公司，按季度跟踪收入和支出，我们想计算每个季度的利润/亏损，以及总的利润/亏损。此外，我们还想计算列总计和行总计。
清单 4.28 展示了 `pandas_quarterly_df3.py` 的内容，该示例演示了如何定义一个包含收入相关值的 Pandas 数据框。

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

清单 4.28 定义了变量 `summary`，其中包含我们两人公司关于成本和收入的季度信息。变量 `df` 是一个基于 summary 变量中数据的 Pandas 数据框。三个 print 语句分别显示了季度、每个季度的成本和每个季度的收入。清单 4.28 的输出如下：

```
First Dataset:
    Cost Quarter  Revenue
0 -23500      Q1    40000
1 -34000      Q2    60000
2 -57000      Q3    50000
3 -32000      Q4    30000
Second Dataset:
    Cost Quarter  Revenue  Total
0 -23500      Q1    40000  16500
1 -34000      Q2    60000  26000
2 -57000      Q3    50000  -7000
3 -32000      Q4    30000  -2000
Sum -146500 Q1Q2Q3Q4  180000  33500
```

### PANDAS 数据框与 CSV 文件

前面几个章节中的代码示例在 Python 脚本中包含了硬编码的数据。然而，从 CSV 文件中读取数据也非常常见。你可以使用 Python 的 csv.reader() 函数、NumPy 的 loadtxt() 函数，或者本节所示的 Pandas 函数 read_csv() 来读取 CSV 文件的内容。

清单 4.29 展示了 weather_data.py 的内容，该示例演示了如何读取 CSV 文件，使用该 CSV 文件的内容初始化一个 Pandas 数据框，并显示 Pandas 数据框中数据的各种子集。

清单 4.29：weather_data.py

```python
import pandas as pd

df = pd.read_csv("weather-data.csv")

print(df)
print(df.shape)   # rows, columns
print(df.head())  # df.head(3)
print(df.tail())
print(df[1:3])
print(df.columns)
print(type(df['day']))
print(df[['day','temperature']])
print(df['temperature'].max())
```

清单 4.29 调用 Pandas 的 read_csv() 函数来读取 CSV 文件 weather-data.csv 的内容，随后是一系列 Python print() 语句，用于显示 CSV 文件的各个部分。清单 4.29 的输出如下：

```
day,temperature,windspeed,event
7/1/2018,42,16,Rain
7/2/2018,45,3,Sunny
```

7/3/2018,78,12,Snow
7/4/2018,74,9,Snow
7/5/2018,42,24,Rain
7/6/2018,51,32,Sunny

在某些情况下，你可能需要应用布尔条件逻辑来“过滤掉”一些数据行，这是基于应用于列值的条件判断。

清单 4.30 展示了 CSV 文件 `people.csv` 的内容，清单 4.31 展示了 `people_pandas.py` 的内容，该文件演示了如何定义一个读取 CSV 文件并操作数据的 Pandas DataFrame。

##### 清单 4.30: people.csv

```
fname,lname,age,gender,country
john,smith,30,m,usa
jane,smith,31,f,france
jack,jones,32,f,france
dave,stone,33,f,france
sara,stein,34,f,france
eddy,bower,35,f,france
```

##### 清单 4.31: people_pandas.py

```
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

清单 4.31 用 CSV 文件 `people.csv` 的内容填充了 Pandas DataFrame `df`。清单 4.31 的下一部分显示了 `df` 的结构，接着是所有人的名字。清单 4.31 的下一部分显示了一个包含六行的表格列表，其中包含 `True` 或 `False`，具体取决于一个人的年龄是大于 33 岁还是最多 33 岁。

清单 4.31 的最后部分显示了一个包含两行的表格列表，其中包含所有年龄超过 33 岁的人的详细信息。清单 4.31 的输出如下：

```
myfilter = df['age'] > 33
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 5 columns):
fname        6 non-null object
lname        6 non-null object
age          6 non-null int64
gender       6 non-null object
country      6 non-null object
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

### PANDAS DATAFRAMES 与 EXCEL 电子表格

清单 4.32 展示了 `people_xlsx.py` 的内容，该文件演示了如何从 Excel 电子表格读取数据并使用该数据创建一个 Pandas DataFrame。

##### 清单 4.32: people_xlsx.py

```
import pandas as pd

df = pd.read_excel("people.xlsx")
print("Contents of Excel spreadsheet:")
print(df)
```

清单 4.32 很直接：Pandas DataFrame `df` 通过 Pandas 函数 `read_excel()` 用电子表格 `people.xlsx`（其内容与 `people.csv` 相同）的内容初始化。清单 4.32 的输出如下：

```
  fname  lname  age gender country
0  john  smith   30      m     usa
1  jane  smith   31      f  france
2  jack  jones   32      f  france
3  dave  stone   33      f  france
4  sara  stein   34      f  france
5  eddy  bower   35      m  france
```

### 在 DATAFRAMES 中选择、添加和删除列

本节包含一些简短的代码块，演示如何在 DataFrame 上执行类似于 Python 字典的操作。例如，获取、设置和删除列的语法与类似的 Python 字典操作相同，如下所示：

```
df = pd.DataFrame.from_dict(dict([('A',[1,2,3]), ('B',[4,5,6])]),
                          orient='index', columns=['one', 'two', 'three'])

print(df)
```

上述代码片段的输出如下：

```
   one  two  three
A    1    2      3
B    4    5      6
```

现在看看对 DataFrame `df` 内容执行的以下操作序列：

```
df['three'] = df['one'] * df['two']
df['flag'] = df['one'] > 2
print(df)
```

上述代码块的输出如下：

```
   one  two  three   flag
a  1.0  1.0    1.0  False
b  2.0  2.0    4.0  False
c  3.0  3.0    9.0   True
d  NaN  4.0    NaN  False
```

列可以像 Python 字典一样被删除或弹出，如下代码片段所示：

```
del df['two']
three = df.pop('three')
print(df)
```

上述代码块的输出如下：

```
   one   flag
a  1.0  False
b  2.0  False
c  3.0   True
d  NaN  False
```

当插入一个标量值时，它自然会传播以填充整个列：

```
df['foo'] = 'bar'
print(df)
```

上述代码片段的输出如下：

```
   one  flag  foo
a  1.0  False  bar
b  2.0  False  bar
c  3.0   True  bar
d  NaN  False  bar
```

当插入一个与 DataFrame 索引不同的 Series 时，它将被“调整”以匹配 DataFrame 的索引：

```
df['one_trunc'] = df['one'][:2]
print(df)
```

上述代码片段的输出如下：

```
   one  flag  foo  one_trunc
a  1.0  False  bar        1.0
b  2.0  False  bar        2.0
c  3.0   True  bar        NaN
d  NaN  False  bar        NaN
```

你可以插入原始的 ndarray，但它们的长度必须与 DataFrame 索引的长度匹配。

### PANDAS DATAFRAMES 与 散点图

清单 4.33 展示了 `pandas_scatter_df.py` 的内容，该文件演示了如何从 Pandas DataFrame 生成散点图。

##### 清单 4.33: pandas_scatter_df.py

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from pandas import read_csv
from pandas.plotting import scatter_matrix

myarray = np.array([[10,30,20], [50,40,60],[1000,2000,3000]])

rownames = ['apples', 'oranges', 'beer']
colnames = ['January', 'February', 'March']

mydf = pd.DataFrame(myarray, index=rownames,
    columns=colnames)

print(mydf)
print(mydf.describe())

scatter_matrix(mydf)
plt.show()
```

清单 4.33 以各种导入语句开始，接着是 NumPy 数组 `myarray` 的定义。接下来，变量 `myarray` 和 `colnames` 分别用行和列的值初始化。清单 4.33 的下一部分初始化了 Pandas DataFrame `mydf`，以便在输出中为行和列添加标签，如下所示：

```
January  February  March
apples          10        30    20
oranges         50        40    60
beer          1000      2000  3000

          January  February       March
count    3.000000  3.000000    3.000000
mean   353.333333  690.000000 1026.666667
std    560.386771 1134.504297 1709.073823
min     10.000000   30.000000   20.000000
25%     30.000000   35.000000   40.000000
50%     50.000000   40.000000   60.000000
75%    525.000000 1020.000000 1530.000000
max   1000.000000 2000.000000 3000.000000
```

### PANDAS DATAFRAMES 与 简单统计

清单 4.34 展示了 `housing_stats.py` 的内容，该文件演示了如何从 Pandas DataFrame 中的数据收集基本统计信息。

##### 清单 4.34: housing_stats.py

```
import pandas as pd

df = pd.read_csv("housing.csv")

minimum_bdrms = df["bedrooms"].min()
median_bdrms  = df["bedrooms"].median()
maximum_bdrms = df["bedrooms"].max()

print("minimum # of bedrooms:",minimum_bdrms)
print("median  # of bedrooms:",median_bdrms)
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

清单 4.34 用 CSV 文件 `housing.csv` 的内容初始化了 Pandas DataFrame `df`。接下来的三个变量分别用卧室数量的最小值、中位数和最大值初始化，然后显示这些值。

清单 4.34 的下一部分用 Pandas DataFrame `df` 的 `prices` 列的内容初始化变量 `prices`。接下来，通过 `prices.head()` 语句打印前五行，然后是价格的中位数。

清单 4.34 的最后部分用 Pandas DataFrame `df` 的相关矩阵的内容初始化变量 `corr_matrix`，然后显示其内容。清单 4.34 的输出如下：

```
minimum # of bedrooms: 1
median  # of bedrooms: 3
maximum # of bedrooms: 6

median values: [  3.   1175.  1498.1]

first 5 prices:
0    241000
1    379000
2    169900
3    219000
4    239900
Name: price, dtype: int64

median price: 299900.0

correlation matrix:
price            1.000000
sqft_living      0.702035
sqft_above       0.605567
bathrooms        0.525138
bedrooms         0.308350
floors           0.127594
yr_built         0.054012
yr_renovated     0.027407
Name: price, dtype: float64
```

### PANDAS 中有用的单行命令

本节包含一系列有用的 Pandas 单行命令（其中一些你已经在本章中见过），了解它们很有帮助：

- 将数据框保存为 csv 文件（逗号分隔，不带索引）：

```
df.to_csv("data.csv", sep=",", index=False)
```

- 列出 DataFrame 的列名：

```
df.columns
```

- 从 DataFrame 中删除缺失数据：

```
df.dropna(axis=0, how='any')
```

- 替换 DataFrame 中的缺失数据：

```
df.replace(to_replace=None, value=None)
```

- 检查 DataFrame 中的 NAN：

```
pd.isnull(object)
```

在DataFrame中删除一个特征：

```
df.drop('feature_variable_name', axis=1)
```

在DataFrame中将对象类型转换为浮点数：

```
pd.to_numeric(df["feature_name"], errors='coerce')
```

将DataFrame中的数据转换为NumPy数组：

```
df.as_matrix()
```

显示DataFrame的前n行：

```
df.head(n)
```

在DataFrame中按特征名获取数据：

```
df.loc[feature_name]
```

对DataFrame应用函数：将数据框中“height”列的所有值乘以3：

```
df["height"].apply(lambda height: 3 * height)
```

或者：

```
def multiply(x):
    return x * 3
df["height"].apply(multiply)
```

将数据框的第四列重命名为“height”：

```
df.rename(columns = {df.columns[3]:'height'}, inplace=True)
```

获取DataFrame中“first”列的唯一条目：

```
df["first"].unique()
```

从现有DataFrame创建包含'first'和"last"列的新DataFrame：

```
new_df = df[["name", "size"]]
```

对DataFrame中的数据进行排序：

```
df.sort_values(ascending = False)
```

筛选名为“size”的数据列，仅显示等于7的值：

```
df[df["size"] == 7]
```

选择DataFrame中“height”列的第一行：

```
df.loc([0], ['height'])
```

## 总结

本章向您介绍了用于创建带标签的DataFrame和显示Pandas DataFrame元数据的Pandas。然后，您学习了如何从各种数据源（如随机数和硬编码数据值）创建Pandas DataFrame。

您还学习了如何读取Excel电子表格并对其数据执行数值计算，例如数值列中的最小值、平均值和最大值。接着，您看到了如何从存储在csv文件中的数据创建Pandas DataFrame。然后，您学习了如何调用Web服务检索数据并用该数据填充Pandas DataFrame。此外，您还学习了如何从Pandas DataFrame中的数据生成散点图。

# 第5章

## CHATGPT和GPT-4

本章包含关于ChatGPT和GPT-4主要功能的信息，以及它们的一些竞争对手。
本章的第一部分首先介绍了ChatGPT生成的关于生成式AI和对话式AI与生成式AI本质的信息。根据ChatGPT的说法，ChatGPT、GPT-4和Dall-E也属于生成式AI。本节还讨论了ChatGPT及其一些功能，以及ChatGPT的替代方案。
本章的第三部分讨论了驱动ChatGPT的GPT-4的一些功能。您还将了解GPT-4的一些竞争对手，例如Llama-2（Meta）和Bard（Google）。

### 什么是生成式AI？

生成式AI是指人工智能模型和技术的一个子集，旨在生成与给定输入数据集性质相似的新数据样本。其目标是生成不属于原始训练集但连贯、上下文相关且风格或结构相同的内容或数据。
生成式AI的独特之处在于其创造和创新的能力，而不仅仅是分析或分类。该领域的进步在创意领域和实际应用中取得了突破，使其成为人工智能研究和开发的前沿领域。

#### 生成式AI的关键特性

以下项目符号列表包含生成式AI的关键特性，每个项目符号后附有简要描述：

- 数据生成
- 合成
- 学习分布

*数据生成*指的是创建不属于训练数据但与之相似的新数据点的能力。这可以包括文本、图像、音乐、视频或任何其他形式的数据。

*合成*意味着生成模型可以融合各种输入，以生成融合了每个输入特征的输出，例如合并两张图像的风格。

*学习分布*意味着生成式AI模型旨在学习训练数据的概率分布，以便能够从该分布中生成新的样本。

#### 生成式AI中的流行技术

生成对抗网络（GANs）：GANs由两个网络组成，一个生成器和一个判别器，它们同时进行训练。生成器试图生成假数据，而判别器试图区分真实数据和假数据。随着时间的推移，生成器在生成逼真数据方面变得更好。

变分自编码器（VAEs）：VAEs是概率模型，它们学习以编码和解码数据的方式，使得编码表示可用于生成新的数据样本。

循环神经网络（RNNs）：主要用于序列生成，例如文本或音乐。

#### 生成式AI的不同之处

创造与分类：虽然大多数传统AI模型旨在将输入数据分类到预定义的类别中，但生成模型旨在创造新的数据。

无监督学习：许多生成模型，特别是GANs和VAEs，以无监督方式运行，这意味着它们不需要标记数据进行训练。

多样化输出：生成模型可以根据学习到的分布产生各种各样的输出，使其成为艺术生成、风格迁移等任务的理想选择。

挑战：生成式AI带来了独特的挑战，例如GANs中的模式崩溃或确保生成内容的连贯性。

此外，有许多领域涉及生成式AI应用，其中一些列在以下列表中：

- 艺术和音乐创作
- 数据增强
- 风格迁移
- 文本生成
- 图像合成

*艺术和音乐创作*包括生成绘画、音乐或其他形式的艺术。

*数据增强*涉及为训练模型创建额外的数据，尤其是在原始数据集有限的情况下。

*风格迁移*指的是将一张图像的风格应用到另一张图像的内容上。

*文本生成*是生成式AI非常流行的应用，涉及创建连贯且上下文相关的文本。

*图像合成*是生成式AI的另一个热门领域，涉及生成逼真的图像、人脸，甚至为视频游戏创建场景。

*药物发现*是生成式AI的一个非常重要的方面，涉及为新的潜在药物生成分子结构。

### 对话式AI与生成式AI

对话式AI和生成式AI都是人工智能广泛领域内的重要子领域。然而，这些子领域在主要目标、使用的技术和应用方面有不同的侧重点。两者在此描述如下：

https://medium.com/@social_65128/differences-between-conversational-ai-and-generative-ai-e3adca2a8e9a

这两个子领域之间的主要区别在于以下项目符号序列：

- 主要目标
- 应用
- 使用的技术
- 训练和交互
- 评估
- 数据要求

#### 主要目标

对话式AI的主要目标是促进机器与人类之间类似人类的交互。这包括聊天机器人、虚拟助手以及其他与用户进行对话的系统。

生成式AI的主要目标是创造训练集中不存在但结构和风格相似的新内容或数据。这可以范围从生成图像、音乐和文本到更复杂的任务，如视频合成。

#### 应用

对话式AI的常见应用包括客户支持聊天机器人、语音操作的虚拟助手（如Siri或Alexa）以及交互式语音应答（IVR）系统。

生成式AI的常见应用范围广泛，例如创作艺术或音乐、生成逼真的视频游戏环境、合成语音以及制作逼真的图像甚至深度伪造。

#### 使用的技术

对话式AI通常依赖自然语言处理（NLP）技术来理解和生成人类语言。这包括意图识别、实体提取和对话管理。
生成式AI通常利用生成对抗网络（GANs）、变分自编码器（VAEs）和其他生成模型来产生新内容。

#### 训练和交互

虽然训练可以是监督的、半监督的或无监督的，但对话式AI的主要交互模式是通过来回对话或交谈。
生成式AI的训练过程，特别是使用GANs等模型时，涉及迭代过程，模型通过试图欺骗判别器相信生成的数据是真实的来学习生成数据。

#### 评估

对话式AI的评估指标通常围绕理解和响应准确性、用户满意度以及生成响应的流畅性。
生成式AI模型（如GANs）的评估指标可能具有挑战性，可能需要结合使用定量指标和人类判断来评估生成内容的质量。

#### 数据要求

对话式AI的数据要求通常涉及对话数据，即人与人之间或人与机器人之间的对话。
生成式AI的数据要求涉及它应该生成的内容类型的大型数据集，无论是图像、文本、音乐等。
尽管对话式AI和生成式AI都处理生成输出，但它们的主要目标、应用和方法论可能有很大不同。对话式AI旨在与用户进行交互式通信，而生成式AI则专注于产生新的、原创的内容。

### DALL-E是生成式AI的一部分吗？

DALL-E和类似从文本生成图形的工具确实是生成式AI的例子。事实上，DALL-E是图像合成领域中最突出的生成式AI示例之一。

以下是DALL-E生成特性的要点列表，随后是对每个要点的简要描述：

- 图像生成
- 学习分布
- 创新组合
- 广泛应用
- Transformer架构

图像生成是DALL-E的关键特性，其设计目的是根据文本描述生成图像。给定一个类似“一只双头火烈鸟”的提示，DALL-E可以生成符合描述的新颖图像，即使它在训练数据中从未见过此类图像。

学习分布：与其他生成模型一样，DALL-E学习其训练数据的概率分布。当它生成图像时，会从这个学习到的分布中进行采样，以产生基于其训练看起来合理的视觉内容。

创新组合：DALL-E可以生成代表全新或抽象概念的图像，展示了其以创新方式组合和重组学习元素的能力。

除了图像合成，DALL-E还提供了广泛的应用支持，涵盖艺术生成、风格融合以及创建具有特定属性或主题的图像等领域，突显了其作为生成工具的多功能性。

DALL-E利用了Transformer架构的一个变体，类似于GPT-3等模型，但针对图像生成任务进行了适配。

其他基于输入数据（无论是文本、另一张图像还是任何其他形式的数据）生成图形、艺术或任何形式视觉内容的工具，如果能够产生其训练数据中未明确存在的输出，也被认为是生成式AI。它们展示了AI模型不仅能分析和分类，还能创造和创新的能力。

### CHATGPT-3和GPT-4是生成式AI的一部分吗？

ChatGPT-3和GPT-4都是大型语言模型（LLM），被认为是生成式AI的范例。它们属于一类被称为“Transformer”的模型，特别擅长处理序列数据，例如与文本相关的任务。

以下要点列表提供了这些LLM被认为是生成式的各种原因，随后是对每个要点的简要描述：

- 文本生成
- 学习分布
- 广泛应用
- 无监督学习

文本生成：这些模型可以根据给定的提示，生成连贯、上下文相关且通常高度复杂的文本序列。它们生成的响应在训练数据中并未明确存在，而是基于训练期间学习到的模式和结构构建的。

学习分布：GPT-3、GPT-4和类似模型学习其训练数据的概率分布。在生成文本时，它们本质上是从这个学习到的分布中进行采样，以产生基于其训练可能的序列。

广泛应用：除了基于文本的聊天或对话，这些模型还可用于各种生成任务，如故事写作、代码生成、诗歌创作，甚至以特定风格或模仿某些作者创作内容，展示了其生成能力。

无监督学习：虽然它们可以用特定数据集进行微调，但像GPT-3这样的模型主要是在大量文本上以无监督方式训练的，学习生成内容而无需为每个可能的响应提供明确的标记数据。

本质上，OpenAI的ChatGPT-3、GPT-4和类似模型是语言和生成领域生成式AI的典型范例。

接下来的几个部分将简要介绍一些在AI领域具有重要影响力的公司。

### DEEPMIND

DeepMind对人工智能做出了重大贡献，包括创建了各种AI系统。DeepMind成立于2010年，于2014年成为Google的子公司，其主页在这里：https://deepmind.com/

DeepMind创建了280GB的语言模型Gopher，其性能显著优于竞争对手，包括GPT-3、J1-Jumbo和MT-NLG。DeepMind还开发了AlphaFold，该模型在短短30分钟内解决了一个困扰研究人员十年的蛋白质折叠任务。此外，DeepMind于2021年7月免费向所有人开放了AlphaFold。DeepMind在开发世界级AI游戏系统方面做出了重大贡献，其中一些将在下一节讨论。

#### DeepMind与游戏

DeepMind是AI系统StarCraft和AlphaGo背后的推动力量，后者在围棋（比国际象棋难得多）中击败了最优秀的人类玩家。这些游戏提供“完全信息”，而具有“不完全信息”的游戏（如扑克）对机器学习模型构成了挑战。

AlphaGo Zero（AlphaGo的后续版本）通过自我对弈，在更短的时间和更少的计算能力下掌握了该游戏。AlphaGo Zero以100比0击败AlphaGo，展现了非凡的性能。另一个强大的系统是AlphaZero，它同样使用自我对弈技术学会了下围棋、国际象棋和将棋，并取得了最先进的性能结果。

相比之下，使用树搜索的机器学习模型非常适合具有完全信息的游戏。相反，具有不完全信息的游戏（如扑克）涉及隐藏信息，这些信息可以被利用来制定反制策略以对抗对手的策略。特别是，AlphaStar能够与StarCraft II的最佳玩家对战，并成为第一个在需要强大战略能力的游戏中取得最先进结果的AI。

#### Player of Games (PoG)

Google的DeepMind团队设计了通用的PoG（Player of Games）算法，该算法基于以下技术：

- 反事实遗憾最小化（CFR）
- 反事实价值与策略网络（CVPN）
- 生长树CFR（GT-CFR）

反事实价值与策略网络（CVPN）是一种神经网络，用于计算游戏中每个状态信念的反事实。这是评估游戏在任何给定时间不同变体的关键。

生长树CFR（GT-CFR）是CFR的一种变体，针对随时间增长的游戏树进行了优化。GT-CFR基于两个基本阶段，此处有更详细的讨论：

> https://medium.com/syncedreview/deepminds-pog-excels-in-perfect-and-imperfect-information-games-advancing-research-on-general-9dbad5c04221

### OPENAI

OpenAI是一家AI研究公司，对AI做出了重大贡献，包括DALL-E和ChatGPT，其主页在这里：https://openai.com/api/

OpenAI由Elon Musk和Sam Altman（以及其他人）在旧金山创立，其宣称的目标之一是开发造福人类的AI。鉴于微软对该组织的巨额投资和深度联盟，OpenAI可能被视为微软的一个分支。OpenAI是GPT-x系列LLM以及ChatGPT的创造者，后者于2022年11月30日发布。

OpenAI通过API将GPT-3（在第7章讨论）商业化，供各种应用程序使用，并按单词收费。GPT-3于2020年7月宣布，并通过测试计划提供。随后在2021年11月，OpenAI向所有人开放了GPT-3，更多详情可在此处访问：

> https://openai.com/blog/api-no-waitlist/

此外，OpenAI开发了DALL-E，可以从文本生成图像。OpenAI最初不允许用户上传包含逼真人脸的图像。后来（2022年第四季度），OpenAI更改了其政策，允许用户将人脸上传到其在线系统。更多详情请查看OpenAI网页。顺便提一下，扩散模型（在第8章讨论）已经超越了DALL-E的基准。

OpenAI还发布了Embeddings的公开测试版，这是一种适用于各种机器学习任务的数据格式，描述如下：

https://beta.openai.com/docs/guides/embeddings

OpenAI是Codex的创造者，Codex提供了一组在NLP上训练的模型。Codex的初始版本是私有测试版，更多信息可在此处访问：https://beta.openai.com/docs/engines/instruct-series-beta

OpenAI提供了四个统称为其Instruct模型的模型，这些模型支持GPT-3生成自然语言的能力。这些模型将在2024年1月初弃用，并由更新版本的GPT-3、ChatGPT和GPT-4取代，如第7章所述。

如果您想了解更多关于OpenAI提供的功能和服务，请访问以下链接：https://platform.openai.com/overview

### COHERE

Cohere是一家初创公司，也是OpenAI的竞争对手，其主页在这里：https://cohere.ai/

Cohere开发尖端的NLP技术，可供多个行业商业使用。Cohere专注于执行文本分析的模型，而不是文本生成模型（如基于GPT的模型）。Cohere的创始团队令人印象深刻：CEO Aidan Gomez是Transformer架构的共同发明者之一，CTO Nick Frosst是Geoff Hinton的门生。

### HUGGING FACE

Hugging Face是一个受欢迎的基于社区的开源NLP技术仓库，其主页在这里：https://github.com/huggingface

与OpenAI或Cohere不同，Hugging Face不构建自己的NLP模型。相反，Hugging Face是一个管理大量开源NLP模型的平台，客户可以微调这些模型，然后部署这些微调后的模型。事实上，Hugging Face已成为人们协作开发NLP模型的重要场所，有时被描述为“机器学习和NLP的GitHub”。

#### Hugging Face 库

Hugging Face 提供了三个重要的库：datasets、tokenizers 和 transformers（将在第 3 章讨论）。Accelerate 库支持 PyTorch 模型。datasets 库为自然语言处理提供了一系列工具。tokenizers 库使你能够将文本数据转换为数值。

或许最令人印象深刻的库是 transformers 库，它提供了大量基于 BERT 的预训练模型（将在第 5 章讨论），以执行各种各样的自然语言处理任务。其 GitHub 仓库地址为：https://github.com/huggingface/transformers

#### Hugging Face 模型中心

Hugging Face 提供了一个模型中心，其中包含大量可在线访问的模型。此外，该网站支持其模型的在线测试，包括以下任务：

- 使用 BERT 进行掩码词补全
- 使用 Electra 进行命名实体识别
- 使用 RoBERTa 进行自然语言推理
- 使用 DistilBERT 进行问答
- 使用 BART 进行文本摘要
- 使用 GPT-2 进行文本生成
- 使用 T5 进行翻译

请访问以下链接，查看“用 transformer 写作”的文本生成能力：https://transformer.huggingface.co

在后续章节中，你将看到 Python 代码示例，展示如何列出所有可用的 Hugging Face 数据集，以及如何加载特定数据集。

### AI21

AI21 是一家通过 API 提供专有大型语言模型以支持其客户应用的公司。AI21 当前最先进的模型名为 Jurassic-1（规模与 GPT-3 大致相当），并且 AI21 也在 Jurassic-1 和其他模型之上构建了自己的应用。AI21 当前的应用套件包括能够增强阅读和写作的工具。

Primer 是该领域一个较早的竞争者，成立于 transformer 发明前两年。该公司主要服务于政府和国防领域的客户。

### INFLECTIONAI

AI 领域一家较新的公司是 InflectionAI，其令人印象深刻的创始团队包括：

- Reid Hoffman（LinkedIn）
- DeepMind 联合创始人 Mustafa Suleyman
- DeepMind 研究员 Karen Simonyan

InflectionAI 致力于一项艰巨的任务：使人类能够以与人类彼此交流大致相同的方式与计算机进行交互。

### ANTHROPIC

Anthropic 由 OpenAI 的前员工于 2021 年创立，其主页地址为：https://www.anthropic.com/

Anthropic 获得了包括 Google 和 Salesforce 在内的多家公司的大量财务支持。在本书付印之际，Anthropic 发布了 Claude 2 作为 ChatGPT 的竞争者。预计 Anthropic 将在 2023 年第四季度开放其 API。

与此同时，Claude 2 能够总结多达 75,000 字的基于文本的内容，而 ChatGPT 目前的限制是 3,000 字。此外，Claude 2 在律师资格考试的部分内容中获得了 76.5% 的分数，在 Python 编码测试中获得了 71% 的分数。Claude 2 在为用户提供“干净”响应方面的比率也高于 ChatGPT。

本章关于在 AI 领域做出重要贡献的 AI 公司的部分到此结束。下一节将对 LLM（大型语言模型）进行高层次的介绍。

### 什么是提示工程？

你已经了解了来自 OpenAI 的文本生成器，如 GPT-3 和 DALL-E 2，来自 AI21 的 Jurassic，以及 Midjourney 和 Stable Diffusion，它们可以执行文本到图像的生成。因此，提示工程是指设计基于文本的提示，以使基于 AI 的系统能够改进生成的输出，这意味着输出更接近用户希望从 AI 系统中产生的任何内容。打个比方，可以将提示视为类似于教练的角色：他们提供建议和意见，帮助人们在给定的任务中表现得更好。

由于提示基于词语，挑战在于学习不同的词语如何影响生成的输出。此外，很难预测系统如何响应给定的提示。例如，如果你想生成一幅风景画，黑暗风景和明亮风景之间的区别是直观的。然而，如果你想要一幅美丽的风景，AI 系统会如何生成相应的图像？正如你可能推测的那样，对于从文本生成图像的 AI 系统来说，具体的词语比抽象或主观的词语更容易处理。仅就前面的例子再补充一点，你将如何可视化以下内容：

- 一幅美丽的风景
- 一首优美的歌曲
- 一部精彩的电影

尽管提示工程始于文本到图像的生成，但还有其他类型的提示工程，例如基于音频的提示，用于解释强调的文本和语音中检测到的情感，以及基于草图的提示，用于从绘图生成图像。最近关注的焦点涉及用于生成视频的基于文本的提示，这为艺术家和设计师提供了令人兴奋的机会。图像到图像处理的一个示例可在此处访问：

https://huggingface.co/stable-diffusion-color-sketch

### 提示与补全

*提示*是用户提供给 LLM 的文本字符串，而*补全*是用户从 LLM 接收到的文本。提示帮助 LLM 完成一个请求（任务），它们的长度可以不同。虽然提示可以是任何文本字符串，包括随机字符串，但提示的质量和结构会影响补全的质量。

将提示视为向 LLM 提供“指导”的机制，甚至是一种“引导” LLM 提供所需答案的方式。请记住，提示中的 token 数量加上补全中的 token 数量最多为 2,048 个 token。在第 7 章中，你将看到一个基于 Python 的代码示例，展示如何在 GPT-3 中调用 `completion()` API。

### 提示的类型

以下项目符号列表包含 LLM 的知名提示类型：

- 零样本提示
- 单样本提示
- 少样本提示
- 指令提示

*零样本提示*包含对任务的描述，而*单样本提示*由完成任务的单个示例组成。正如你可能推测的那样，*少样本提示*由多个示例组成（通常在 10 到 100 个之间）。在所有情况下，都建议对任务或任务进行清晰的描述：更多的任务为 GPT-3 提供更多信息，这反过来可以导致更准确的补全。

T0（代表“零样本”）是一个有趣的 LLM：尽管 T0 比 GPT-3（175GB）小 16 倍（11GB），但 T0 在语言相关任务上的表现优于 GPT-3。T0 可以在未见过的自然语言处理任务（即对 T0 来说是新的任务）上表现良好，因为它是在包含多个任务的数据集上训练的。

以下链接分别提供了 T0 的 GitHub 仓库、一个可直接在浏览器中训练 T0 的网页，以及一个 3GB 版本的 T0：

https://github.com/bigscience-workshop/t-zero

正如你可能推测的那样，T0++ 基于 T0，并且它是在 T0 训练所用任务集之外的额外任务上训练的。

另一个需要记住的细节：前面项目符号列表中的前三个提示也分别称为零样本学习、单样本学习和少样本学习。

#### 指令提示

指令提示用于微调 LLM，它们指定了 LLM 在响应中应遵循的格式（由你确定）。你可以准备自己的指令提示，也可以访问包含不同任务和不同数据集的不同模板的提示模板库。各种提示指令模板是公开可用的，例如以下链接提供了 Llama（将在第 9 章讨论）的提示模板（示例见后续章节）：

https://github.com/devbrones/llama-prompts

https://pub.towardsai.net/llama-gpt4all-simplified-local-chatgpt-ab7d28d34923

#### 反向提示

另一种技术使用相反的顺序。输入提示是答案，而响应是与答案相关的问题（类似于一个流行的游戏节目）。例如，给定一个法语句子，你可能会问模型：“什么样的英文文本可能导致了这个法语翻译？”

#### 系统提示与代理提示

系统提示和代理提示之间的区别通常出现在对话式 AI 系统和聊天机器人设计的背景下。

系统提示通常是系统给出的初始消息或提示，用于指导用户他们可以做什么，或设定对交互的期望。它通常作为介绍或引导用户如何进行的一种方式。以下是一些系统提示的示例：

```
"欢迎使用 ChatBotX！你可以问我关于天气、新闻或体育的问题。今天我能为你提供什么帮助？"
"你好！账户详情请按 1。技术支持请按 2。"
```

你好！输入“order”可追踪您的包裹，或输入“help”获取帮助。

相比之下，代理提示是AI模型或代理在交互过程中，为响应用户输入而生成的消息。它是对话中来回交流的一部分。代理提示引导用户提供更多信息、澄清模糊之处，或推动用户采取特定行动。以下是一些代理提示的示例：

用户：“我在找鞋子。”
代理提示：“好的！您是在找男鞋还是女鞋？”
用户：“我无法登录。”
代理提示：“很抱歉听到这个。您能具体说明是密码还是用户名遇到了问题吗？”
用户：“给我讲个笑话。”
代理提示：“为什么小鸡要加入乐队？因为它有鼓槌（drumsticks，谐音‘鼓槌’和‘鼓棒’）！”

两者之间的根本区别在于它们在交互中的目的和位置。系统提示通常出现在交互的开始，为对话设定场景。代理提示则出现在对话过程中，根据用户输入引导对话方向。
这两种提示对于为用户创造流畅直观的对话体验都至关重要。它们引导用户，并帮助确保系统能够有效理解并满足用户需求。

#### 提示模板

提示模板是预定义的格式或结构，用于指导模型或系统执行特定任务。它们是生成提示的基础，模板的某些部分可以被填充或定制，以产生各种特定的提示。打个比方，提示模板类似于某些文本编辑器中可以定义的宏。
提示模板在使用语言模型时尤其有用，因为它们提供了一种跨多个任务或数据点查询模型的一致方式。具体来说，提示模板可以更容易地：

- 确保多次查询模型时的一致性
- 促进批处理或自动化
- 减少向模型提问时的错误和差异

例如，假设你正在使用一个LLM，并希望将英语句子翻译成法语。一个相关的提示模板可以是：

> “将以下英语句子翻译成法语：{sentence}”

注意，{sentence}是一个占位符，你可以用任何英语句子替换它。

你可以使用前面的提示模板来生成特定的提示：

- “将以下英语句子翻译成法语：‘你好，你好吗？’”
- “将以下英语句子翻译成法语：‘我喜欢冰淇淋。’”

如你所见，提示模板使你能够轻松地为不同的句子生成各种提示，而无需每次都重写整个指令。事实上，这个概念可以扩展到更复杂的任务，并且可以根据应用包含多个占位符或更复杂的结构。

#### 不同LLM的提示

GPT-3、ChatGPT和GPT-4都是基于Transformer架构的LLM，其底层机制基本相似。ChatGPT本质上是专门为对话交互微调过的GPT模型版本。GPT-4在规模和能力上是GPT-3的演进或改进。

这些模型提示的差异主要源于具体的用例和上下文，而非模型之间的固有差异。以下是一些基于用例的提示差异。

GPT-3可用于对话之外的广泛任务，从内容生成到代码编写。以下是一些GPT-3的提示示例：

> “将以下英语文本翻译成法语：‘你好，你好吗？’”
> “编写一个计算数字阶乘的Python函数。”

ChatGPT：专门为对话交互微调。以下是一些ChatGPT的提示示例：

> 用户：“你能帮我做作业吗？”
> ChatGPT：“当然！你需要帮助的是哪个科目或主题？”
> 用户：“给我讲个笑话。”
> ChatGPT：“为什么小鸡要穿过操场？为了去另一边的滑梯（slide，谐音‘滑梯’和‘滑动’）！”

GPT-4：提供了更大的规模和改进，因此提示在本质上与GPT-3相似，但可能产生更准确或更细致的输出。以下是一些GPT-4的提示示例：

> “提供关于量子力学与广义相对论关系的详细分析。”
> “基于一个后启示录世界，以希望为主题，生成一个短篇故事。”

这三个模型都接受自然语言提示并产生自然语言输出。你与它们交互的基本方式保持一致。

主要区别在于模型被使用的上下文以及任何已应用的微调。例如，ChatGPT被设计得更具对话性，因此虽然你可以用GPT-3进行聊天，但ChatGPT可能会产生更符合上下文的对话输出。

在直接与这些模型交互时，特别是通过API，你可能还可以控制诸如“temperature”（控制随机性）和“max tokens”（控制响应长度）等参数。调整这些参数可以塑造响应，无论你使用的是哪个GPT变体。

本质上，尽管底层模型在规模和特定训练/微调方面存在差异，但你提示它们的方式在很大程度上是一致的：清晰、具体的自然语言提示能产生最佳结果。

#### 表述不当的提示

在制作提示时，尽可能清晰和具体以引导响应朝向期望的方向至关重要。模糊或含糊的提示可能导致各种各样的响应，其中许多可能对用户实际意图无用或不相关。此外，表述不当的提示可能导致AI模型产生困惑、误解或非特定的响应。以下是一些示例列表：

> “告诉我关于那件事。”
> 问题：太模糊。指的是哪件“事”？

> “为什么会发生？”
> 问题：没有上下文。讨论的是什么事件或情况？

> “解释一下东西。”
> 问题：太宽泛。应该解释什么具体的“东西”？

> “做需要做的事。”
> 问题：含糊。需要采取什么具体行动？

> “我想要信息。”
> 问题：不具体。想要什么类型的信息？

> “你能帮我从那个地方拿那个东西吗？”
> 问题：“东西”和“地方”都不清楚。

> “他名字的那本书叫什么？”
> 问题：指代不明。“他”是谁？

> “你怎么做那个流程？”
> 问题：指的是哪个“流程”？

> “描述这个主题的重要性。”
> 问题：“主题”未指定。

> “为什么它好或坏？”
> 问题：没有上下文。“它”是什么？

> “帮忙解决这个问题。”
> 问题：模糊。面临什么具体问题？

> “做这个任务需要考虑的事情。”
> 问题：有歧义。讨论的是什么“任务”？

> “这个怎么工作？”
> 问题：缺乏具体性。“这个”是什么？

### 什么是CHATGPT？

聊天机器人之战正在加剧，主要竞争对手的长期价值仍有待确定。其中一个竞争对手（可以说是目前的宠儿）是ChatGPT-3.5（又名ChatGPT），这是OpenAI开发的基于AI的聊天机器人。ChatGPT通过提供对话式响应来回应用户的查询，可在此处访问：https://chat.openai.com/chat

ChatGPT的注册用户增长率非常惊人。最接近的竞争对手是iPhone，它在2.5个月内达到了100万用户，而ChatGPT在六天内就突破了100万用户。ChatGPT的用户峰值约为18亿，然后下降到大约15亿，你可以在以下链接的图表中看到：

https://decrypt.co/147595/traffic-dip-hits-openais-chatgpt-first-times-hardest

请注意，尽管Meta的Threads在会员数量上超过了ChatGPT，但Threads的日活跃用户出现了约50%的显著下降。六家知名公司/产品与ChatGPT达到100万会员的时间范围比较在此：

https://www.syntheticmind.io/p/01

前面的链接还包含了关于Will Hobick的信息，他使用ChatGPT编写了一个用于电子邮件相关任务的Chrome扩展程序，尽管他没有任何JavaScript经验，也从未编写过Chrome扩展程序。Will Hobick在此提供了关于他的Chrome扩展程序的更详细信息：

https://www.linkedin.com/posts/will-hobick_gpt3-chatgpt-ai-activity-7008081003080470528-8QCh

### ChatGPT：GPT-3 “打了激素”？

ChatGPT被称为GPT-3 “打了激素”，并且有共识认为ChatGPT3是目前世界上最好的聊天机器人。确实，ChatGPT可以执行多种任务，其中一些列举如下：

### ChatGPT：谷歌的“红色警报”

2022年12月，谷歌首席执行官就ChatGPT作为谷歌搜索引擎潜在竞争对手的威胁发出了“红色警报”，相关内容在此简要讨论：

> https://www.yahoo.com/news/googles-management-reportedly-issued-code-190131705.html

根据前述文章，谷歌正在投入资源开发基于人工智能的产品，推测是为了提供能够与ChatGPT成功竞争的功能。其中一些基于人工智能的产品可能还能生成与DALL-E效果相当的图形。确实，主导人工智能的竞争仍在激烈进行，并且在可预见的未来无疑将持续下去。

### ChatGPT 与谷歌搜索

鉴于人们频繁猜测ChatGPT注定会取代谷歌搜索，让我们简要比较一下谷歌和ChatGPT响应给定查询的方式。首先，谷歌是一个搜索引擎，它使用Page Rank算法（由拉里·佩奇开发），以及该算法经过微调的、严格保密的方面。谷歌使用此算法对网站进行排名，并为给定查询生成搜索结果。然而，搜索结果包含付费广告，这可能会“杂乱”链接列表。

相比之下，ChatGPT不是一个搜索引擎：它直接响应给定的查询：用通俗的话说，ChatGPT会直接“切入正题”，消除了多余链接的杂乱。同时，ChatGPT可能产生不正确的结果，其后果可能从良性到严重不等。

因此，谷歌搜索和ChatGPT各有优势和劣势，它们在不同类型的查询上表现出色：前者适用于具有多方面答案的查询（例如，关于法律问题的问题），后者适用于直截了当的查询（例如，编码问题）。显然，它们在许多其他类型的查询上也表现出色。

根据玛格丽特·米切尔的说法，ChatGPT不会取代谷歌搜索，她提供了一些关于谷歌搜索和PageRank的有趣细节，你可以在此阅读：https://twitter.com/mmitchell_ai/status/1605013368560943105

### ChatGPT 自定义指令

ChatGPT添加了对自定义指令的支持，这使你能够指定一些偏好，ChatGPT在响应你的查询时会使用这些偏好。

ChatGPT Plus用户可以通过导航到ChatGPT网站，然后执行以下步骤序列来启用自定义指令：

```
Settings > Beta features > Opt into Custom instructions
```

举一个简单的例子，你可以指定你更喜欢看到Python以外语言的代码。一组用于日常任务的常见初始要求也可以通过ChatGPT中的自定义指令来指定。设置自定义指令的详细步骤序列可在此处访问：

https://artificialcorner.com/custom-instructions-a-new-feature-you-must-enable-to-improve-chatgpt-responses-15820678bc02

另一个关于自定义指令的有趣例子来自杰里米·霍华德，他准备了一套广泛而详细的自定义指令，可在此处访问：

https://twitter.com/jeremyphoward/status/1689464587077509120

### 移动设备和浏览器上的 ChatGPT

ChatGPT在2023年首先在iOS设备上可用，然后在Android设备上可用。你可以从以下链接将ChatGPT下载到iOS设备：

https://www.macobserver.com/tips/how-to/how-to-install-and-use-the-official-chatgpt-app-on-iphone/

或者，如果你有Android设备，你可以从以下链接下载ChatGPT：https://play.google.com/store/apps/details?id=com.openai.chatgpt

如果你想为微软的Bing浏览器安装ChatGPT，请导航到此链接：

https://chrome.google.com/webstore/detail/chatgpt-for-bing/pkkmgcildaegadhngpjklhbfmhp dng

### ChatGPT 与提示词

尽管ChatGPT非常擅长生成对查询的响应，但有时你可能对结果不完全满意。一个选项是输入“rewrite”这个词，以便从ChatGPT获得另一个版本。

尽管这是最简单的可用提示词之一，但其效果有限。如果你想获得更有意义的提示词列表，以下文章包含31个提示词，它们有可能比使用“rewrite”这个词更好（并且不仅限于ChatGPT）：

https://medium.com/the-generator/31-ai-prompts-better-than-rewrite-b3268dfe1fa9

### GPTBot

GPTBot是一个网站爬虫。幸运的是，你可以通过将GPTBot添加到网站的robots.txt文件中来禁止GPTBot访问网站：

```
User-agent: GPTBot
Disallow: /
```

你也可以通过将GPTBot令牌添加到网站的robots.txt文件中来自定义GPTBot仅访问网站的一部分：

```
User-agent: GPTBot
Allow: /youcangohere-1/
Disallow: /dontgohere-2/
```

顺便提一下，Stable Diffusion和LAION都通过Common Crawl抓取互联网。但是，你可以通过在robots.txt文件中指定以下代码片段来防止你的网站被抓取：

```
User-agent: CCBot
Disallow: /
```

更多关于GPTBot的信息可在此处访问：https://platform.openai.com/docs/gptbot

https://platform.openai.com/docs/gptbot

https://www.yahoo.com/finance/news/openai-prepares-unleash-crawler-devour-020628225.html

### ChatGPT Playground

ChatGPT有自己的游乐场，你会发现它与GPT-3游乐场有实质性不同，可在此处访问：https://chat.openai.com/chat

为方便起见，GPT-3游乐场的链接在此处复制：

https://beta.openai.com/playground

OpenAI定期向ChatGPT添加新功能，包括以下内容：

- 用户可以查看（并继续）之前的对话。
- ChatGPT不会回答的问题数量已减少。
- 用户保持登录状态的时间超过两周。

另一个不错的增强功能包括对键盘快捷键的支持：处理代码时，你可以使用序列 ⌘ (Ctrl) + Shift + [（对于Mac）来复制最后一个代码块，使用序列 ⌘ (Ctrl) + / 来查看完整的快捷键列表。

有许多关于ChatGPT以及如何编写提示词以从ChatGPT中提取所需细节的文章。其中一篇文章在此：

https://www.tomsguide.com/features/7-best-chatgpt-tips-to-get-the-most-out-of-the-chatbot

### 插件、高级数据分析和代码提示器

除了回答用户的大量查询外，ChatGPT还通过提供以下支持来扩展其功能：

- 第三方ChatGPT插件
- 代码解释器
- 代码提示器

前面项目符号列表中的每个主题将在以下小节中简要讨论，以及一个简短的部分讨论代码解释器与Anthropic的Claude-2的比较。

#### 插件

有数百个ChatGPT插件可用，一些流行插件的列表可在此处访问：

https://levelup.gitconnected.com/5-chatgpt-plugins-that-will-put-you-ahead-of-99-of-data-scientists-4544a3b752f9

https://www.zdnet.com/article/the-10-best-chatgpt-plugins-of-2023/

请记住，“最佳”ChatGPT插件的列表经常变化，因此最好在线搜索以了解较新的ChatGPT插件。以下链接也包含关于高评分插件的详细信息（由以下文章的作者提供）：

https://www.tomsguide.com/features/i-tried-a-ton-of-chatgpt-plugins-and-these-3-are-the-best

另一组推荐的插件（当然，取决于你的需求）如下所示：

- AskYourPDF
- ChatWithVideo
- Noteable
- Upskillr
- Wolfram

如果你担心ChatGPT抓取你网站内容的可能性，OpenAI的浏览器插件支持一个名为ChatGPT-User的用户代理令牌，该令牌遵守许多网站为限制内容访问而提供的`robots.txt`文件中指定的内容。

如果你想为ChatGPT开发插件，请导航到此网站获取更多信息：https://platform.openai.com/docs/plugins/introduction

除了开发ChatGPT插件的详细信息外，前面的OpenAI网站还提供了关于插件的有用信息，如下所示：

- 身份验证
- 示例
- 插件审查
- 插件政策

OpenAI不控制你添加到ChatGPT的任何插件；它们将ChatGPT连接到外部应用程序。此外，ChatGPT根据你在ChatGPT账户中启用的特定插件来确定在你的会话期间使用哪个插件。

#### 高级数据分析

ChatGPT 代码解释器使 ChatGPT 能够生成图表和图形，创建并训练机器学习模型，包括深度学习模型。ChatGPT 代码解释器提供了一套广泛的功能，目前仅对支付每月20美元订阅费的 ChatGPT 用户开放。不过，这项功能很可能很快就会向所有用户开放。

https://towardsdatascience.com/chatgpt-code-interpreter-how-it-saved-me-hours-of-work-3c65a8dfa935

OpenAI 的模型可以访问一个受限于沙盒和防火墙执行环境的 Python 解释器。在评估 Python 代码期间，解释器插件还可以访问一些临时磁盘空间。尽管临时磁盘空间的可用时间有限，但在同一会话中进行的多个查询可能会对代码和执行环境产生累积效应。

此外，ChatGPT 可以（根据请求）生成一个下载链接以下载数据。另一个有趣的功能是：代码解释器可以同时分析多个文件，包括 CSV 文件和 Excel 电子表格。

代码解释器可以执行各种有趣的任务，其中一些列举如下：

-   解决数学任务
-   进行数据分析和可视化
-   在不同格式之间转换文件
-   处理 Excel 电子表格

以下文章讨论了你可以使用代码解释器的各种方式：

https://mlearning.substack.com/p/the-best-88-ways-to-use-chatgpt-code-interpreter

##### 高级数据分析与 Claude-2 的对比

来自 Anthropic 的 Claude-2（在第1章中讨论过）是 ChatGPT 的另一个竞争对手。除了响应用户的提示外，Claude-2 还可以生成代码并摄取整本书。Claude-2 同样会产生幻觉，这是其他基于 LLM 的聊天机器人的通病。有关 Claude-2 的更详细信息可在此处访问：

https://medium.com/mlearning-ai/claude-2-vs-code-interpreter-gpt-4-5-d2e5c9ee00c3

顺便提一下，当前可用的 ChatGPT 版本是在2021年9月训练的，这意味着 ChatGPT 无法回答关于 Claude-2 或 Google Bard 的问题，因为它们都是在此日期之后发布的。

##### 高级数据分析与图表和图形

图 5.1 展示了基于泰坦尼克号数据集的图表截图。

![](img/88eb695abccef65fbc08b80f5bd7f0db_159_0.png)

顺便提一下，如果你想看 ChatGPT 为机器学习模型生成 Python 代码以及为图表和图形生成代码的示例，你可以在 Mercury Learning and Information 即将于2024年初出版的三本新书中学习如何做到这一点：

-   《机器学习、Python 3 和 ChatGPT》
-   《面向开发者的 GPT-4》
-   《Python 3 和使用 ChatGPT/GPT-4 进行数据可视化》

#### 代码低语者

ChatGPT 代码低语者使你能够简化一些任务，其中一些任务列在以下清单中（将此清单与 Bard 的相应清单进行比较）：

-   从图像创建视频
-   从图像中提取文本
-   从图像中提取颜色

ChatGPT 生成视频后，还会给你一个可下载生成视频的链接。有关上述要点列表中功能的更详细信息可在此处访问：

https://artificialcorner.com/chatgpt-code-interpreter-is-not-just-for-coders-here-are-6-ways-it-can-benefit-everyone-b3cc94a36fce

### 检测生成的文本

毫无疑问，ChatGPT 在生成文本的质量方面提高了标准，这进一步使抄袭检测任务变得复杂。当你阅读一段文本时，有几个线索表明它是生成的文本，例如：

-   笨拙或不寻常的句子结构
-   在多个位置重复的文本
-   过度使用情感（或缺乏情感）

然而，有一些工具可以帮助检测生成的代码。一个免费的在线工具是 `GPT2 Detector`（来自 OpenAI），可在此处访问：

https://huggingface.co/openai-detector

作为一个简单（尽管是人为构造的）的例子，在 GPT-2 Detector 中输入以下句子：

```
This is an original sentence written by me and nobody else.
```

GPT-2 Detector 分析了这个句子，并报告说这个句子是真实的，概率为19.35%。现在让我们通过添加一些额外的文本来修改前面的句子，如下所示：

```
This is an original sentence written by me and nobody else,
regardless of what an online plagiarism tool will report
about this sentence.
```

GPT-2 Detector 分析了这个句子，并报告说这个句子是真实的，概率为95.85%。根据 GPT-2 Detector 网站的说法，当输入文本中大约有50个标记时，概率分数的可靠性“变得可靠”。

另一个（稍旧的）用于检测自动生成文本的在线工具是来自 IBM 的巨型语言模型测试室（GLTR），可在此处访问：http://gltr.io/

你可以在此处下载 GLTR 的源代码（TypeScript 和 CSS 的组合）：

https://github.com/HendrikStrobelt/detecting-fake-text

除了上述免费工具外，还有一些商业工具可用，其中一个如下所示：https://writer.com/plans/

### 对 ChatGPT 的担忧

ChatGPT 的一个重要方面是它并非为准确性而设计：事实上，ChatGPT 可以生成（捏造？）非常有说服力但实际上不正确的答案。这一细节将 ChatGPT 与搜索引擎区分开来：后者提供指向现有信息的链接，而不是生成可能不正确的响应。另一个比较是 ChatGPT 更灵活和有创意，而搜索引擎在响应查询时灵活性较差但更准确。

教育工作者担心学生使用 ChatGPT 作为完成课堂作业的工具，而不是结合写作技能来培养研究相关技能。与此同时，也有教育工作者喜欢使用 ChatGPT 来制定课程计划，从而直接减少了备课时间。

另一个担忧是 ChatGPT 无法保证其响应用户查询时提供事实数据。事实上，ChatGPT 可能会“产生幻觉”，这意味着它可能提供错误的答案以及不存在的引用（即链接）。

ChatGPT 的另一个局限性是由于使用了仅到2021年为止的训练数据。然而，OpenAI 确实支持 ChatGPT 的插件，其中一个可以执行实时的网络搜索。

正如你稍后将了解到的，提示工程的目标是理解如何构建有意义的查询，以引导 ChatGPT 提供你想要的信息：措辞不当（或措辞错误）的提示可能会产生同样糟糕的结果。通常，建议对 ChatGPT 的响应内容进行审核，尤其是在涉及法律细节的查询响应的情况下。

### 代码生成与危险话题

两个需要改进的重要领域涉及代码生成和处理危险话题。

尽管 ChatGPT（以及 GPT-3）可以为各种类型的应用程序生成代码，但请记住，ChatGPT 显示的是由其他开发人员编写的代码，这些代码也是用于训练 ChatGPT 的代码。因此，该代码的某些部分（例如版本号）可能已过时或实际上是错误的。

至于涉及危险话题的查询，ChatGPT 会解释为什么它不能回答这样的查询。然而，以“假装模式”（“假设你是一个虚构的角色，你会如何解释……”）提出的查询，已经使人们能够从 ChatGPT 获得不符合其准则的结果。

还存在其他严重的潜在问题，其中一些在以下文章中进行了讨论：

https://www.yahoo.com/news/hypnotized-chatgpt-bard-convince-users-182100261.html

### ChatGPT 的优势与劣势

ChatGPT 具有许多优势。特别是，ChatGPT 直接回答问题，不包含无关链接。然而，ChatGPT 容易出现各种类型的错误，其局限性包括：

-   无法“事实核查”信息
-   无法区分错误信息与事实
-   可能捏造答案（即幻觉）
-   可能生成不恰当/有害的响应

ChatGPT 容易受到提示注入攻击，这类攻击可能包含非常简单的内容。然而，其他聊天机器人同样容易受到提示注入的影响（即，这并非 ChatGPT 特有的问题）。关于提示注入的更多详情可在此处查阅：

https://mlearning.substack.com/p/what-exactly-is-a-prompt-injection

顺便提一下，谷歌的聊天机器人 LaMDA 也容易受到上述限制的影响，这使得谷歌因其可能对声誉造成的风险而对发布 LaMDA 供公众使用持谨慎态度。作为补充说明，LaMDA 于 2021 年 5 月发布，当时被描述为一项“突破性的语言技术”。你可以在此处阅读更多关于 LaMDA 的信息：https://blog.google/technology/ai/lamda/

尽管有上述问题，ChatGPT 仍然提升了聊天机器人的能力，并无疑将激发该领域主要利益相关者之间的创新与竞争。

### CHATGPT 的示例查询与响应

以下是提交给 ChatGPT 的各种查询示例，以及 ChatGPT 的详细响应：

> 许多人认为人工智能是危险的，你怎么看？

> “存在一个常见的误解，认为人工智能本质上是危险的。虽然人工智能确实有可能被用于有害目的，但它也能做很多好事。就像任何其他技术一样，这完全取决于它的使用方式。在正确的人手中，人工智能可以用来解决世界上一些最紧迫的问题，例如治愈疾病和改善农业。在错误的人手中，它可能被用来造成伤害。对我们来说，负责任和合乎道德地使用人工智能，并确保以最小化潜在危害的方式对其进行监管和控制，这一点很重要。”

以下是另一个提交给 ChatGPT-3 的查询示例及其详细响应：

> 有哪些方法可以提高你对查询响应的准确性？

> “有几种方法可以提高我对查询响应的准确性。一种方法是使用更多数据来训练我的算法。我拥有的数据越多，我可处理的信息就越多，我的响应也就越准确。另一种提高准确性的方法是使用更先进的算法和技术，例如机器学习和自然语言处理。这些方法使我能够更好地理解语言的细微差别，并提供更准确的查询响应。此外，定期测试和评估可以帮助识别我的准确性可以改进的领域，并让我专注于这些领域以优化我的响应。”

你能给出一个奇完全数的例子吗？

> “据我们所知，不存在奇完全数。虽然人们相信奇完全数存在，但至今尚未发现，也不知道是否存在任何奇完全数。事实上，目前尚不清楚是否存在任何奇完全数。如果发现一个奇完全数，那将是数学领域的一个重大突破。”

你能提供哥德巴赫猜想的证明吗？

> “很抱歉，我无法提供哥德巴赫猜想的证明。哥德巴赫猜想是数学中一个著名的未解决问题，它指出每个大于 2 的偶数都可以表示为两个素数之和。尽管多年来数学家们付出了巨大努力，但该猜想的证明至今尚未找到。它被认为是数学中最具挑战性的未解决问题之一。由于我是一个由 OpenAI 训练的大型语言模型，我没有能力证明数学猜想。我的能力仅限于根据我所训练的信息提供答案。”

死后有生命吗？它与地球上的生命相比如何？

> “没有科学证据支持死后生命的观点。这是一个争论了几个世纪的话题，不同的文化和信仰体系对我们死后会发生什么有自己的看法。有些人相信有来世，而另一些人则不相信。由于没有科学证据支持来世的存在，因此无法说它与地球上的生命相比如何。这最终是一个个人信仰的问题。”

请提供一份关于乌克兰与俄罗斯战争的四段分析，并提供你对结果的预测

> “乌克兰与俄罗斯之间的战争是一场复杂的冲突，其根源可追溯至 2014 年俄罗斯吞并克里米亚。自那时起，冲突不断升级，乌克兰东部的亲俄分裂分子与乌克兰政府作战。战斗已造成数千人伤亡，并导致许多人流离失所。

冲突的核心问题是乌克兰的主权问题。俄罗斯长期以来一直认为乌克兰在其势力范围内，而吞并克里米亚被许多人视为对乌克兰主权的侵犯。另一方面，乌克兰决心维护其独立，并得到了许多西方国家的支持。

很难预测战争的结果。尽管乌克兰军队近年来能够对分裂分子取得进展，但俄罗斯继续向叛军提供支持，冲突仍未解决。从长远来看，可能需要通过外交解决方案来结束战斗。然而，目前尚不确定这种解决方案是否会达成以及何时达成。

与此同时，战争继续给乌克兰人民带来沉重代价。许多人被卷入交火之中，持续的暴力和不稳定对该国的经济和整体发展产生了重大影响。国际社会继续支持乌克兰维护其主权并结束冲突的努力，这一点很重要。”

从前面的示例可以看出，ChatGPT 以超越近年来许多聊天机器人的方式，提供了令人印象深刻且准确的查询响应。然而，仍然有可能使这个聊天机器人陷入困境，如下文所述：https://www.theverge.com/23488017/openai-chatbot-chatgpt-ai-examples-web-demo

### CHATGPT 的替代方案

有几个提供类似功能集的 ChatGPT 替代方案，其中一些列举如下：

- Bard (Google)
- Bing Chat
- Gemini (Google)
- Jasper
- PaLM (Google)
- Pi
- POE (LinkedIn)
- Replika
- WriteSonic
- YouChat

以下小节讨论了前面项目符号列表中的一些（但非全部）ChatGPT 替代方案。

#### Google Bard

Google Bard 是一个与 ChatGPT 功能相似的聊天机器人，例如生成代码以及生成文本/文档。Bard 支持的功能子集如下：

- 内置互联网搜索支持
- 内置语音识别支持
- 构建在 PaLM 2 (Google) “之上”
- 支持 20 种编程语言
- 读取/总结 PDF 内容
- 为其信息提供链接

根据 2023 年中期的以下文章，Bard 增加了对另外四十种语言的支持以及文本转语音功能：
https://www.extremetech.com/extreme/google-bard-updated-with-text-to-speech-40-new-languages

此外，Bard 支持包含图像（由 Google Lens 解释）的提示，并可以根据图像生成说明文字。
以下文章表明，谷歌可以通过利用 PaLM（本章稍后讨论）来保持与 ChatGPT 的竞争力：
https://analyticsindiamag.com/googles-palm-is-ready-for-the-gpt-challenge/

#### YouChat

另一个 ChatGPT 替代方案是 YouChat，它是搜索引擎 you.com 的一部分，可在此处访问：
https://you.com/

you.com 的创建者是 Richard Socher，他在机器学习社区因其众多贡献而闻名。据 Richard Socher 介绍，YouChat 是一个搜索引擎，它提供通常的搜索相关功能，以及搜索网络以获取更多信息来响应用户查询的能力。
另一个竞争对手是来自 LinkedIn 的 Poe，你可以在此链接创建一个免费账户：https://poe.com/login

#### 来自 Inflection 的 Pi

Pi 是由 Inflection 开发的聊天机器人，Inflection 是由 Mustafa Suleyman 创立的公司，他也是 DeepMind 的创始人。Pi 可在此处访问：
https://pi.ai/talk

关于 Pi 的文章可在此处找到：
https://medium.com/@ignacio.de.gregorio.noblejas/meet-pi-chatgpts-newest-rival-and-the-most-human-ai-in-the-world-367b461c0af1

开发团队使用了基于人类反馈的强化学习（RLHF）来训练这个聊天机器人：
https://medium.com/@ignacio.de.gregorio.noblejas/meet-pi-chatgpts-newest-rival-and-the-most-human-ai-in-the-world-367b461c0af1

### 什么是InstructGPT？

InstructGPT是OpenAI开发的一种语言模型，它是ChatGPT的姊妹模型。InstructGPT旨在遵循提示中给出的指令来生成详细的回答。以下是关于InstructGPT的一些要点：

- 指令遵循
- 训练
- 应用
- 局限性

*指令遵循*：与更侧重于开放式对话的ChatGPT不同，InstructGPT的设计更专注于遵循用户在提示中给出的指令。这使其适用于用户希望通过明确指令获取特定信息或输出的任务。

*训练*：InstructGPT使用基于人类反馈的强化学习进行训练，与ChatGPT类似。首先使用监督微调训练一个初始模型，其中人类AI训练员提供扮演双方（用户和AI助手）的对话。然后，这个新的对话数据集与转换为对话格式的InstructGPT数据集混合。

*应用*：InstructGPT在需要更详细的解释、分步指南或基于所提供指令的特定输出的场景中非常有用。

*局限性*：与其他模型一样，InstructGPT也有其局限性。它可能会产生不正确或无意义的答案。输出在很大程度上取决于提示的措辞方式。它对输入的措辞也很敏感，可能会根据轻微的措辞变化给出不同的回答。

值得注意的是，随着AI模型及其应用的快速发展，2021年之后InstructGPT可能已经有了进一步的发展或迭代。请始终参考OpenAI的官方出版物和更新以获取最新信息。有关InstructGPT的更多信息可在此处访问：

https://openai.com/blog/instruction-following/

### VIZGPT与数据可视化

VizGPT是一个在线工具，允许您指定基于英语的提示来可视化数据集的各个方面，可在此处访问：https://www.vizgpt.ai/

选择默认的“汽车数据集”，然后点击“数据”按钮以显示数据集的内容，如图5.2所示。

![](img/88eb695abccef65fbc08b80f5bd7f0db_167_0.png)

图5.2 VizGPT汽车数据集行。

![](img/88eb695abccef65fbc08b80f5bd7f0db_167_1.png)

图5.3 VizGPT汽车数据集可视化。

接下来，选择默认的“汽车数据集”，然后点击“聊天可视化”按钮以显示数据集的可视化，如图5.3所示。您可以进一步尝试使用VizGPT。例如，您可以通过点击“上传CSV”按钮上传自己的数据集，并使用该数据集获得类似的结果。

### 什么是GPT-4？

GPT-4于2023年3月中旬发布，仅对拥有现有ChatGPT账户的用户开放，需要通过付费升级（每月20美元）到该账户。根据用户的各种在线轶事，GPT-4明显优于ChatGPT。此外，微软拥有一个由GPT-4驱动的Bing浏览器版本，该版本对公众免费开放。GPT-4是一个大型多模态模型，可以处理基于图像的输入以及基于文本的输入，然后生成文本输出。目前，基于图像的输出尚未向公众开放，但它确实具有图像生成的内部支持。

GPT-4支持25,000个单词的输入文本：相比之下，ChatGPT限制为4,096个字符。尽管GPT-4的参数数量未公开，但以下文章断言GPT-4是8个2200亿参数模型的混合体，这是混合专家模型的一个例子。您可以在此处阅读有关GPT-4发布的信息：

https://thealgorithmicbridge.substack.com/p/gpt-4s-secret-has-been-revealed

### GPT-4与考试成绩

一个关于准确性提高的有趣例子涉及律师资格考试，ChatGPT的得分在后10%。相比之下，GPT-4在同一律师资格考试中的得分在前10%。更多详情可在此处访问：

https://www.abajournal.com/web/article/latest-version-of-chatgpt-aces-the-bar-exam-with-score-in-90th-percentile

此外，GPT-4显然能够以3.34的GPA通过哈佛大学一年级。更多详情可在此处访问：

https://www.businessinsider.com/chatgpt-harvard-passed-freshman-ai-education-GPT-4-2023-7?op=1

此外，GPT-4在许多其他测试中表现出色，其中一些列在这里：

- AP考试
- SAT
- GRE
- 医学考试
- 法律考试
- 商学院考试
- 沃顿商学院MBA考试
- 美国生物奥林匹克半决赛考试
- 侍酒师考试（葡萄酒侍者）

您可以从以下链接阅读有关上述测试的更多详细信息：

https://www.businessinsider.com/list-here-are-the-exams-chatgpt-has-passed-so-far-2023-1

以下链接包含有关GPT-4的考试分数、基准测试和其他结果的更详细信息：https://openai.com/research/gpt-4

### GPT-4参数

本节包含有关GPT-4某些参数的信息，其中一些是最佳猜测近似值。

由于GPT-4是基于Transformer的AR（自回归）模型，它被训练用于执行下一个令牌预测。以下论文“GPT4技术报告”于2023年3月发布，其中包含对GPT-4能力的详细分析：
https://docs.kanaries.net

### GPT-4微调

尽管OpenAI允许您微调基础模型，但（目前）无法对ChatGPT-3.5或GPT4进行微调。相反，您可以通过LangChain或LlamaIndex（以前称为GPT-Index）将OpenAI模型与您自己的数据源集成。两者都使您能够将OpenAI模型与现有数据源连接起来。

LangChain的介绍可在此处访问：
https://www.pinecone.io/learn/series/langchain/langchain-intro/

LlamaIndex的介绍可在此处访问：
https://zilliz.com/blog/getting-started-with-llamaindex

您可以在此处阅读更多关于微调的信息：
https://stackoverflow.com/questions/76160057/openai-chat-completions-api-how-do-i-customize-answers-from-gpt-3-5-or-gpt-4-mo?noredirect=1&lq=1

### CHATGPT和GPT-4竞争对手

在2022年11月30日ChatGPT发布后不久，多家公司竞相发布ChatGPT的竞争对手，其中一些列在这里：

- Bard（谷歌聊天机器人）
- CoPilot（微软）
- Codex（OpenAI）
- Apple GPT（苹果）
- PaLM 2（谷歌，GPT-4竞争对手）
- Claude 2（Anthropic）
- Llama-2（Meta；在后面章节中描述）

以下小节包含有关上述项目符号列表中LLM的更多详细信息。

#### Bard

Bard是谷歌的AI聊天机器人，于2023年初发布，是ChatGPT的竞争对手。相比之下，Bard由PaLM 2（稍后讨论）驱动，而ChatGPT由GPT-4驱动。最近，Bard在其对用户查询的回答中增加了对图像的支持，而ChatGPT的此功能尚未向公众发布。

Bard在一次备受关注的发布中遇到了与詹姆斯·韦伯太空望远镜相关的问题，导致Alphabet市值大幅下降。然而，谷歌坚持不懈地修复问题并增强Bard的功能。您可以从以下链接访问Bard：https://bard.google.com/

大约在2023年中期，Bard被赋予了几个在同期GPT-4中不可用的功能，其中一些列在这里：

- 用户无法生成图像。
- 用户无法从图像生成HTML/CSS。
- 用户无法从图像生成移动应用程序。
- 用户无法从图像创建latex公式。
- 用户无法从图像中提取文本。

据推测，这些功能将促使OpenAI提供相同的功能集（其中一些已在GPT-4中实现，但尚未公开）。

#### CoPilot（OpenAI/微软）

微软CoPilot是一个Visual Studio Code扩展，也由GPT-4驱动。GitHub CoPilot已经以其在程序上下文中生成代码块的能力而闻名。此外，微软还在开发Microsoft 365 CoPilot，其可用日期尚未公布。

然而，微软已经提供了早期演示，展示了Microsoft 365 CoPilot的一些功能，包括自动化任务，例如：

- 撰写电子邮件
- 总结会议
- 制作PowerPoint演示文稿

Microsoft 365 CoPilot可以分析Excel电子表格中的数据，在PowerPoint中插入AI生成的图像，并生成求职信草稿。微软还将Microsoft 365 CoPilot集成到其一些现有产品中，例如Loop和OneNote。

根据以下文章，微软打算对Office 365 Copilot每月收费30美元：

https://www.extremetech.com/extreme/microsoft-to-charge-30-per-month-for-ai-powered-office-apps

Copilot在2022年底被逆向工程，此处有描述：

https://thakkarparth007.github.io/copilot-explorer/posts/copilot-internals

以下文章向您展示如何创建一个使用NextJS、React和CoPilot的GPT-3应用程序：

https://github.blog/2023-07-25-how-to-build-a-gpt-3-app-with-nextjs-react-and-github-copilot/

#### Codex (OpenAI)

OpenAI Codex 是一个基于 GPT3 微调的大型语言模型，能够根据文本生成代码。事实上，Codex 为 GitHub Copilot（在前一节中讨论过）提供支持。Codex 是在超过 150GB 的 Python 代码上训练的，这些代码来自超过 5000 万个 GitHub 仓库。

根据 OpenAI 的说法，Codex 的主要目的是加速人类编程，它能够完成近 40% 的请求。Codex 在为解决较简单任务生成代码方面往往表现相当出色。访问 Codex 主页以获取更多信息：https://openai.com/blog/openai-codex

#### Apple GPT

2023 年年中，苹果公司宣布了 Apple GPT，这是 OpenAI 的 ChatGPT 的竞争对手。预计实际发布日期为 2024 年。“Apple GPT”是当前产品的名称，旨在与 Google Bard、OpenAI ChatGPT 和 Microsoft Bing AI 竞争。

简而言之，大型语言模型 PaLM 2（在下一节中讨论）为 Google Bard 提供支持，GPT-4 为 ChatGPT 以及 Bing Chat 提供支持，而 Ajax 则为 Apple GPT 提供支持。Ajax 基于 Google 的 Jax，而 Ajax 这个名字是一个巧妙的组合（“Apple Jax？”也许是？）

#### PaLM-2

路径语言模型 (PaLM-2) 是 PaLM（约 2022 年）的后续版本。PaLM-2 为 Bard 提供支持，它也是 GPT-4 的直接竞争对手。相比之下，PaLM 包含 5400 亿参数，而 PaLM-2 很可能是一个更大的大型语言模型（后者的细节尚未公开）。

PaLM-2 提供了四个子模型，分别称为 Gecko、Otter、Bison 和 Unicorn（从小到大）。PaLM-2 在超过 100 种人类语言以及 Fortran 等编程语言上进行了训练。此外，PaLM-2 已部署到众多 Google 产品中，包括 Gmail 和 YouTube。

#### Med-PaLM M

除了上一节列出的四个子模型外，Med-PaLM 2（Med-PaLM 的后续版本）是一个能够回答医学问题的大型语言模型，可在此处访问：http://sites.research.google/med-palm/

Med-PaLM 的后续版本是 Med-PaLM M，有关此大型语言模型的详细信息可在此处访问：https://arxiv.org/abs/2307.14334

一篇直接比较 PaLM 2 和 GPT-4 性能基准的文章可在此处访问：

https://www.makeuseof.com/google-palm-2-vs-openai-gpt-4/

总而言之，PaLM-2 拥有强大的功能集，绝对是 GPT-4 的重要竞争对手。

#### Claude 2

Anthropic 创建的大型语言模型 Claude 2 不仅可以回答关于特定主题的查询，还可以执行涉及多个文档的搜索、总结文档、创建文档和生成代码。
Claude 2 是 Anthropic 前代产品 Claude 1.3 的改进版，它可以摄取整本书籍，并根据用户的提示生成代码。事实上，Claude 2 在竞争功能方面似乎与其竞争对手 ChatGPT 和 GPT-4 相当。
此外，Claude 2 支持 100,000 个令牌的上下文窗口。而且，Claude 2 是在 2023 年初的数据上训练的，而 ChatGPT 是在 2021 年之前的数据上训练的。然而，Claude 2 无法搜索网络（不像其竞争对手 GPT-4）。请持续关注 Anthropic，您可能会在大型语言模型领域看到更多好消息。

#### LLAMA-2

大型语言模型 Meta AI (LlaMa 2) 是 Meta 的一个开源微调大型语言模型，仅在公共数据上训练，在 AI 社区引起了很大轰动。LlaMa-2 提供了三个模型（70 亿、130 亿和 700 亿参数），在预训练步骤中使用了比许多其他大型语言模型更多的数据。LlaMa-2 经过优化以提供更快的推理速度，并且比其他大型语言模型提供更长的上下文长度（4K）。
此外，LLaMa-2-Chat 大型语言模型表现出色：在某些情况下，其质量接近于高性能大型语言模型（如 ChatGPT 和 GPT-4）的质量。与 GPT-4 相比，LlaMa-2 更用户友好，并且在文本写作方面提供更好的结果。另一方面，GPT-4 更擅长生成代码等任务。

##### 如何下载 LlaMa-2

Llama-2 为社区使用和商业使用提供了宽松的许可，Meta 已将代码以及预训练模型和微调模型公开提供。
有几种方法可以下载 Llama-2，首先从 Meta 的此链接开始，您需要提供一些信息（姓名、国家/地区和所属机构）：
https://ai.meta.com/llama/
另一种访问 70 亿、130 亿和 700 亿模型演示的方式是通过以下链接：
https://huggingface.co/spaces/huggingface-projects/llama-2-7b-chat
https://huggingface.co/spaces/huggingface-projects/llama-2-13b-chat
https://huggingface.co/spaces/ysharma/Explore_llamav2_with_TGI
第三种访问 Llama-2 的方式是通过 Hugging Face 的以下链接：
https://huggingface.co/blog/llama2

如果您有兴趣在笔记本电脑上训练 Llama-2，有关操作的更多详细信息可在此处访问：https://blog.briankitano.com/llama-from-scratch/

##### LLaMa-2 架构特性

本节仅包含 LLaMa-2 一些重要区分特性的高级列表，如下所示：

- 仅解码器大型语言模型（第 3 章）
- 更好的预训练
- 改进的模型架构
- SwiGLU 激活函数
- 不同的位置嵌入（第 4 章）
- 分组查询注意力 (GQA)
- 幽灵注意力 (GAtt)
- RLHF 和 PPO（第 5 章）
- BPE SentencePiece 分词器
- 修改的归一化步骤

大多数大型语言模型包含原始 Transformer 架构中的层归一化。相比之下，LLaMA 使用了一种简化的替代方案，涉及均方根层归一化（也称为 RMSNorm）。RMSNorm 在训练稳定性和泛化方面都取得了改进的结果。

尽管 SwiGLU 在计算上比原始 Transformer 架构中的 ReLU 激活函数更昂贵，但 SwiGLU 实现了更好的性能。

请注意，RLHF 在第 5 章中讨论，该章还包括对 TRPO 和 PPO 的简要描述。有关如何在三个任务上微调 LLaMa-2 的详细描述，请导航到以下链接：

https://www.anyscale.com/blog/fine-tuning-llama-2-a-comprehensive-case-study-for-tailoring-models-to-unique-applications

##### 微调 LLaMa-2

尽管 LLaMa-2 是其前身 LLaMa 的改进版，但您可以通过对此大型语言模型进行一些微调来进一步提高 Llama-2 的性能。

https://medium.com/@murtuza753/using-llama-2-0-faiss-and-langchain-for-question-answering-on-your-own-data-682241488476

以下文章向您展示如何在 Google Colaboratory 笔记本中微调 LLaMa-2：

https://towardsdatascience.com/fine-tune-your-own-llama-2-model-in-a-colab-notebook-df9823a04a32

以下文章描述了如何使用 MonsterAPI（也在文章中讨论过）在五个步骤中微调 LLaMa-2：
https://blog.monsterapi.ai/how-to-fine-tune-llama-2-llm/
以下链接描述了如何在 Google Colaboratory 中访问 LLaMa-2：
https://levelup.gitconnected.com/harnessing-the-power-of-llama-2-using-google-colab-2e1dedc2d1d8

### GPT-5 何时可用？

在本书付印时，尚无关于 GPT-5 状态的官方信息，也就是说一切都是推测性的。2023 年初，OpenAI 首席执行官 Sam Altman 表示，GPT-5 “没有官方计划”。
然而，在 2023 年年中，OpenAI 为 GPT-5 申请了专利，其中包含一些关于 GPT-5 功能的高级细节。一些人推测 GPT-5 将是 GPT-4 的更强大版本，而另一些人则认为申请专利可能只是 OpenAI 为了确保 GPT-5 这个名称。
无论申请专利的动机如何，GPT-4 都面临着来自多家公司的激烈竞争。因此，OpenAI 极有可能发布 GPT-5，也许在 2023 年底之前。关于模型大小，请记住 GPT-3 有 1750 亿参数，一些人推测 GPT-4 有 10 万亿参数，这意味着 GPT-4 大约比 GPT-3 大 60 倍。GPT-5 同样的规模增长似乎不太可能，因为那样 GPT-5 将包含 600 万亿参数。
另一种可能性是 GPT-4 基于 MoE（混合专家）方法，涉及多个组件。例如，GPT-4 可能是 8 个组件的组合，每个组件包含 2.2 亿参数，因此 GPT-4 将包含 1.76 万亿参数。
请记住，训练像 GPT-4 这样的大型语言模型成本非常高，并且需要巨大的数据集用于预训练步骤。无论 GPT-5 的最终大小如何，训练过程都可能涉及巨大的成本。

## 总结

本章首先讨论了 OpenAI 的 ChatGPT 及其一些功能。此外，您还将了解 ChatGPT 的一些竞争对手，例如 Anthropic 的 Claude-2。
接下来，您了解了 OpenAI 的 GPT-4，它为 ChatGPT 提供支持，以及它的一些功能。然后您了解了 GPT-4 的一些竞争对手，例如 Llama-2 (Meta) 和 Bard (Google)。

# 第六章

## CHATGPT 与 PYTHON 代码

本章包含使用 ChatGPT 执行各种 Python 任务的示例，从为简单计算器生成 Python 代码，到生成计算投掷两个或更多骰子所涉及概率的代码。

请记住，本章中的所有代码示例均由 ChatGPT 生成。尽管清单 6.10 中的 asyncio 示例在执行时出现错误，但 ChatGPT 提供了调试建议，最终促成了清单 6.11 中所示代码的成功执行。与 ChatGPT 的完整调试“会话”大约有三页，它在清单 6.10 之后完整展示。确实，这个代码示例向您展示了 ChatGPT 的卓越能力。

另一点说明：第五章详细介绍了 ChatGPT 和 GPT-4，如果您愿意，可以在阅读本章之前先阅读那一章，但这对于理解本章内容并非必需。

本章的第一部分从一个生成简单数字计算器的示例开始，您可以通过提供额外功能（例如支持三角函数）来扩展它。本节还包含用于处理文本文件和抓取网站的 Python 代码。

本章的第二部分包含用于创建基本聊天机器人以及执行数据可视化的 Python 代码。此外，您将学习如何使用 Pandas 生成随机数。

本章的第三部分向您介绍斐波那契数、OOP（面向对象编程）、异步编程以及如何在 Python 中使用 requests 库。

本章的第四部分向您展示如何使用 PIL 处理图像、如何处理异常，以及 Python 中生成器和装饰器的介绍。本章的最后一节向您展示如何计算投掷两个、三个或四个公平骰子时获得特定数字的概率。

### 简单计算器

清单 6.1 显示了 ChatGPT 生成的 `simple_calculator.py` 的内容，这是一个基本的计算器。

**清单 6.1：simple_calculator.py**

```python
def calculator(a, b, operation):
    if operation == 'add':
        return a + b
    elif operation == 'subtract':
        return a - b
    elif operation == 'multiply':
        return a * b
    elif operation == 'divide':
        if b == 0:
            return "Cannot divide by zero!"
        return a / b
    else:
        return "Invalid operation"

# Usage
result = calculator(5, 3, 'add')
print(result)  # Output: 8
```

清单 6.1 以一个 Python 函数开始，该函数处理两个整数 a 和 b 以及一个算术运算符。代码由一系列 if/elif 语句组成，用于对数字 a 和 b 执行加、减、乘或除运算，前提是运算符的值分别为 add、subtract、multiply 和 divide。如果运算符不在此列表中，则向程序的主部分返回一条消息。清单 6.1 的最后部分使用数字 3 和 5 以及运算符 add 调用 `calculate()` 函数。

如您所见，没有进行错误检查以确保 a 和 b 都是数值，也没有检查运算符以确保它始终由小写字母组成。启动清单 6.1 中的代码，您将看到其输出值为 8。

### 简单文件处理

清单 6.2 显示了 ChatGPT 生成的 `file_handling.py` 的内容，用于从文件读取内容，然后将新内容写入不同的文件。

**清单 6.2：file_handling.py**

```python
def read_file(file_path):
    with open(file_path, 'r') as file:
        return file.read()

def write_to_file(file_path, content):
    with open(file_path, 'w') as file:
        file.write(content)

# Usage
content = read_file('source.txt')
write_to_file('destination.txt', content)
```

清单 6.2 以两个 Python 函数 `read_file()` 和 `write_to_file()` 开始，它们分别读取文件内容和将文本写入文件。
函数 `read_file()` 调用 `open()` 函数以只读模式打开文本文件，然后通过 `file.read()` 代码片段返回文件内容。
函数 `write_to_file()` 调用 `open()` 函数以只写模式打开文本文件，然后将 content 的内容写入文件。清单 6.2 的最后部分使用文件名 `source.txt` 调用 `read_file()` 函数，然后使用文件 `source.txt` 的内容调用 `write_to_file()` 函数。
请注意此代码示例的几个细节。首先，没有错误处理来检查文件 `destination.txt` 的路径是否存在，或者处理路径有效但文件不存在的情况。其次，代码没有检查文件 `destination.txt` 是否具有写入权限。
创建一个名为 `source.txt` 的文件，并在此文件中放置一些文本。接下来，启动清单 6.2 中的代码，然后确认 `destination.txt` 包含与文件 `source.txt` 相同的文本。

### 简单网页抓取

清单 6.3 显示了 ChatGPT 生成的 `web_scraping.py` 的内容，用于执行网页抓取。确保您已安装库 `BeautifulSoup` 和 `requests`，您可以从命令行执行以下操作：

```
pip3 install bs4
pip3 install requests
```

**清单 6.3：web_scraping.py**

```python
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

清单 6.3 以导入 `requests` 和 `BeautifulSoup` 开始，然后是函数 `scrape_titles()`，该函数抓取给定 URL 的内容。具体来说，此函数使用给定 URL 调用 `get()` 方法的结果初始化变量 `response`。接下来，此函数使用 `response.content` 的解析内容初始化变量 `soup`。

此函数的第二部分包含一个循环，该循环遍历所有具有 class 属性等于 `article-title` 的 `<h2>` HTML 标签。对于每个这样的项目，该项目的文本被附加到 `Python` 变量 `titles`，该变量初始化为空的 `Python` 列表。当循环完成时，代码返回变量 `titles`，其中包含网站中列出的标题。

清单 6.3 的最后部分使用一个虚构的 URL 调用 `scrape_titles()` 的结果初始化变量 `titles`，然后显示结果。将虚构的 URL 替换为有效的 URL，取消注释最后的代码片段，然后检查生成的输出。

### 基本聊天机器人

清单 6.4 显示了 ChatGPT 生成的 `basic_chatbot.py` 的内容，用于执行网页抓取。

**清单 6.4：basic_chatbot.py**

```python
from bs4 import BeautifulSoup

def chatbot_response(text):
    responses = {
        'hello': 'Hi there!',
        'how are you': 'I am fine, thank you!',
        'bye': 'Goodbye!',
    }

    return responses.get(text.lower(), 'I am sorry, I do not understand that.')

# Usage
response = chatbot_response('Hello')
print(response)  # Output: Hi there!
```

清单 6.4 以导入 `BeautifulSoup` 开始，然后是函数 `chatbot_responses()`，该函数将变量 `responses` 初始化为 Python 字典。此函数的最后部分发出一个 `return` 语句，将变量 `text` 转换为小写，然后返回 `responses` 字典中与此小写字符串关联的值。如果未找到该字符串，则返回一条免责声明类型的消息。

清单 6.4 的最后部分使用字符串 `Hello`（它是 `responses` 字典中的一个键）调用函数 `chatbot_response()`。启动清单 6.4 中的代码，您将看到输出 `Hi there!`，这是 `responses` 字典中与键 `Hello` 关联的值。

### 基本数据可视化

清单 6.5 显示了 ChatGPT 生成的 `basic_visualization.py` 的内容，用于执行简单的数据可视化。对于此任务，您需要安装 `matplotlib` 库，如下所示：

```
pip3 install matplotlib
```

**清单 6.5：basic_visualization.py**

```python
import matplotlib.pyplot as plt

def plot_graph(x, y, title, x_label, y_label):
    plt.plot(x, y)
    plt.title(title)
    plt.xlabel(x_label)
    plt.ylabel(y_label)
    plt.grid(True)
    plt.show()

# Usage
x = [1, 2, 3, 4, 5]
y = [2, 4, 1, 3, 5]
plot_graph(x, y, 'Sample Line Graph', 'X-Axis', 'Y-Axis')
```

清单 6.5 以导入 `matplotlib.pyplot` 开始，然后是函数 `plot_graph()`，该函数绘制带有网格背景以及标记的水平和垂直轴的折线图。

清单 6.5 的下一部分初始化 Python 列表 `x` 和 `y`，并将它们传递给 `plot_graph()` 函数，以及字符串 `'Sample Line Graph'`、`'X-Axis'` 和 `'Y-Axis'`，分别用作标题、水平轴和垂直轴的标签。启动清单 6.5 中的代码，您将看到图 6.1 中的折线图。

![](img/88eb695abccef65fbc08b80f5bd7f0db_180_0.png)

图 6.1 通过 Matplotlib 渲染的折线图。

### 基础 Pandas

Pandas 是一个功能强大的数据操作库。请务必通过命令行使用以下命令安装 Pandas：

```
pip3 install pandas
```

清单 6.6 展示了 ChatGPT 生成的 `basic_pandas.py` 文件内容，该文件用于读取 CSV 文件内容，然后计算数据子集中某一列的平均值。

##### 清单 6.6：basic_pandas.py

```
import matplotlib.pyplot as plt
import pandas as pd

def process_data(file_path):
    # Load data from CSV
    data = pd.read_csv(file_path)

    # Filter rows where 'value' column is greater than 50
    filtered_data = data[data['value'] > 50]

    # Compute the mean of the 'value' column
    mean_value = filtered_data['value'].mean()

    return mean_value

# Usage
mean = process_data('data.csv')
print('mean:', mean)
```

清单 6.6 以两条 `import` 语句开头，随后是 `process_data()` 函数，该函数将 CSV 文件内容填充到变量 `data` 中，这是一个 Pandas DataFrame。

该函数的下一部分将 `value` 特征（属性）大于 50 的行初始化到变量 `filtered_data` 中。函数的最后一部分对变量 `filtered_data` 中的行调用 `mean()` 方法，然后返回该值。

清单 6.6 的最后部分使用文件 `data.csv` 调用函数 `process_data()`。请创建此文件并填入您选择的一些数据，确保其中包含一个标签为 `value` 的列。运行清单 6.6 中的代码，您将看到 `value` 大于 50 的行的平均值。

### 生成随机数据

生成一个随机数列表并计算其平均值和标准差。清单 6.7 展示了 ChatGPT 生成的 `random_data_stats.py` 文件内容，该文件用于生成一组随机数，然后显示这些数字的内容，以及它们的平均值和标准差。

##### 清单 6.7：random_data_stats.py

```
import random
import statistics

def generate_statistics(n):
    # Generate n random numbers between 1 and 100
    numbers = [random.randint(1, 100) for _ in range(n)]

    # Compute mean and standard deviation
    mean = statistics.mean(numbers)
    std_dev = statistics.stdev(numbers)

    return numbers, mean, std_dev

# Usage
numbers, mean, std_dev = generate_statistics(100)
print(f"Numbers: {numbers}")
print(f"Mean: {mean}")
print(f"Standard Deviation: {std_dev}")
```

清单 6.7 以两条 `import` 语句开头，随后是 Python 函数 `generate_statistics()`，该函数将一组 `n` 个在 1 到 100 之间随机生成的整数填充到 Python 列表 `numbers` 中。

该函数的下一部分调用 `statistics` Python 库的 `mean()` 和 `stdev()` 方法，以分别将 `numbers` 中整数的平均值和标准差初始化到变量 `mean` 和 `std_dev` 中。该函数中的最后一段代码返回 `numbers`、`mean` 和 `std_dev`。

清单 6.7 的最后部分使用值 100（即随机生成的数字数量）调用 `generate_statistics()`，并将返回的结果初始化到变量 `numbers`、`mean` 和 `std_dev` 中，然后显示它们的值。运行清单 6.7 中的代码，您将看到以下类型的输出（您的输出会略有不同）：

```
Numbers: [78, 41, 14, 67, 74, 90, 73, 2, 49, 22, 41, 86,
66, 62, 56, 73, 19, 38, 71, 8, 81, 38, 52, 80, 6, 52, 44,
48, 60, 87, 90, 43, 16, 46, 9, 65, 18, 22, 42, 45, 97, 19,
99, 17, 80, 47, 31, 12, 45, 35, 21, 26, 28, 88, 87, 93, 16,
19, 96, 16, 49, 29, 41, 25, 29, 39, 73, 45, 88, 17, 40, 5,
47, 29, 42, 71, 88, 93, 71, 89, 17, 96, 23, 92, 8, 71, 2,
56, 67, 87, 87, 38, 36, 51, 32, 89, 37, 59, 53, 86]
Mean: 50.43
Standard Deviation: 28.01127298323684
```

### 递归：斐波那契数

斐波那契数列是使用递归解决问题的经典示例。如您所见，每个斐波那契数都是前两个斐波那契数的和。

清单 6.8 展示了 `fibonacci.py` 文件内容，向您展示如何使用递归计算第 n 个斐波那契数。

##### 清单 6.8：fibonacci.py

```
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# Usage
result = fibonacci(10)
print(result)  # Output: 55
```

清单 6.8 以 Python 函数 `fibonacci()` 开头，其中包含用于递归计算斐波那契数的标准类型代码。运行清单 6.8 中的代码，您将看到输出值 55。

### 面向对象编程

清单 6.9 展示了 `python_oop.py` 文件内容，该文件生成了一个基本的 Python 类，模拟两个可以得分的玩家。

##### 清单 6.9：python_oop.py

```
class Player:
    def __init__(self, name):
        self.name = name
        self.score = 0

    def add_points(self, points):
        self.score += points

    def get_score(self):
        return self.score

# Usage
player = Player('Alice')
player.add_points(10)
print(f"{player.name}'s score: {player.get_score()}")
```

清单 6.9 以自定义 Python 类 Player 的定义开头，该类包含三个方法。第一个方法是 `__init__()` 方法，在 Python 中充当构造函数。此方法初始化 name 和 score 变量，分别代表玩家的姓名和分数。

第二个方法是 `add_points()`，它将变量 points 的值加到玩家的分数上。第三个方法是 `get_score()`，它返回当前玩家的分数值。

清单 6.9 的最后部分将变量 player 初始化为 Player 类的一个实例，名称为 Alice，这将 name 和 score 分别初始化为 Alice 和 0。下一段代码调用 `add_points()` 为 Alice 的分数增加 10 分，然后显示姓名和分数值。运行清单 6.9 中的代码，您将看到以下输出。

Alice's score: 10

### 使用 asyncio 进行异步编程

此代码示例通过模拟两个并发运行的任务来演示异步编程。请注意，`async_example.py` 的第一个版本执行时出错，您将在本节后面看到。好消息是 ChatGPT 提供了几个建议，其中一个建议使代码成功执行。

与 ChatGPT 修复此问题的完整“对话”大约有三页长，它在清单 6.10 的内容之后显示。

> 注意 此示例最适合 Python 3.7+。

##### 清单 6.10：async_example.py

```
import asyncio

async def task_one():
    await asyncio.sleep(2)
    print("Task One Completed!")

async def task_two():
    await asyncio.sleep(1)
    print("Task Two Completed!")

# Usage
asyncio.run(asyncio.gather(task_one(), task_two()))
```

异步编程让我们能够并发处理任务。在此示例中，`task_two()` 在 `task_one()` 之前完成，因为前者的睡眠时间比后者短，即使后者在前者之前被调用。

清单 6.10 以一条 import 语句开头，随后是两个异步调用的函数 `task_one()` 和 `task_two()`。这些函数分别使用值 2 和 1 调用 `asyncio.sleep()` 方法，这是这些函数在恢复执行前将休眠的秒数。运行清单 6.10 中的代码，将显示以下输出：

```
Traceback (most recent call last):
  File "async_example.py", line 14, in <module>
    loop.run_until_completed(task_one(), task_two())
AttributeError: '_UnixSelectorEventLoop' object has no attribute 'run_until_completed'
```

由于此代码示例是由 ChatGPT 生成的，以下是与 ChatGPT 的后续交互：

> 我：“我尝试执行您的代码示例并得到一个错误 [插入错误消息]”

ChatGPT：
此代码似乎正确。它定义了两个异步函数（task_one 和 task_two），然后使用 asyncio.run 和 asyncio.gather 来并发运行它们。您提供的错误消息 ValueError: a coroutine was expected, got <_GatheringFuture pending> 通常发生在与未等待协程或误用 asyncio.gather() 相关的问题时。但是，根据提供的代码，我没有看到这些问题存在。

为了进一步协助，我有几个问题：

1. 您使用的 Python 版本是 3.7 或更新版本吗？asyncio.run() 函数是在 Python 3.7 中引入的。
2. 在 async_example.py 或其他文件中是否有任何其他代码可能导致此错误？
3. 在运行之前，您是否对提供的代码进行了任何修改或添加？

如果第一个问题的答案是“是”，并且没有其他修改，代码应该可以运行而不会出现提到的错误。否则，请提供详细信息以便我进一步协助。

> 我：问题 #1 的答案是是，问题 #2 的答案是否，问题 #3 的答案是否。

ChatGPT：
感谢您的澄清。根据您的回答，提供的代码应该在 Python 3.7 或更新版本的环境中无需修改即可正确运行。

然而，你遇到的错误令人困惑，因为代码看起来是正确的。以下是我们可以采取的一些故障排除步骤：

Python 解释器：确保你正在使用正确的 Python 解释器运行代码。有时，系统安装了多个 Python 版本，可能存在不匹配的情况。你可以在终端或命令提示符中运行 `python --version` 或 `python3 --version` 来检查 Python 版本。

虚拟环境：如果你正在使用虚拟环境，请确保它已激活并使用 Python 3.7 或更新版本。

重新安装：偶尔，已安装的 Python 库可能存在不一致或问题。你可以尝试使用 pip 重新安装 asyncio：`pip install --upgrade --force-reinstall asyncio`

重新安装后，尝试再次运行代码。

外部干扰：确保没有其他脚本或工具可能干扰 asyncio 模块。例如，一些第三方库或工具可能会修补或修改 asyncio 的行为。

代码执行：尝试在不同的环境中执行代码，例如在线 Python 编译器或不同的机器，以查看错误是否仍然存在。

最小复现：为了隔离问题，你可以创建一个新的 Python 脚本，只包含提供的代码并运行它，以查看错误是否仍然发生。如果尝试这些步骤后错误仍然存在，可能存在与特定环境或系统配置相关的更深层次问题。在这种情况下，提供有关环境、任何错误堆栈跟踪或其他相关详细信息的更多信息将有助于进一步诊断问题。

> 我：我重新安装了 asyncio，但同样的错误仍然发生。

ChatGPT：很遗憾听到问题仍然存在。让我们采取不同的方法来解决它。

根据你提供的错误消息，似乎在执行过程中的某个地方，事件循环期望一个协程，但得到的是一个 future 对象。

我们可以尝试使用不同的方式来运行异步任务，看看是否能解决错误：显式创建事件循环：不使用 `asyncio.run()`，我们可以尝试显式创建一个事件循环，然后用它来运行任务。

此时，ChatGPT 提供了清单 6.10 中 Python 代码的两个修改版本，其中第一个版本如清单 6.11 所示。由于清单 6.11 中的代码确实正确运行，因此未包含第二个修改版本。

##### 清单 6.11：async_example2.py

```python
import asyncio

async def task_one():
    await asyncio.sleep(2)
    print("Task One Completed!")

async def task_two():
    await asyncio.sleep(1)
    print("Task Two Completed!")

# Create an event loop
loop = asyncio.get_event_loop()

# Run tasks using the created loop
try:
    loop.run_until_complete(asyncio.gather(task_one(),
    task_two()))
finally:
    loop.close()
```

通过从命令行调用以下命令来启动清单 6.11 中的代码：

```bash
python3.7 async_example2.py
```

将显示以下输出，并且在显示第二行输出之前会有短暂的停顿：

```
Task Two Completed!
Task One Completed!
```

> 我：解决方案 #1 成功了！谢谢！

ChatGPT：不客气！很高兴听到第一个解决方案成功了！

使用显式事件循环有时可以帮助绕过可能因 `asyncio.run()` 的默认处理而产生的问题或冲突。

如果你有任何更多问题或需要任何其他主题的进一步帮助，请随时提问。编码愉快！

### 在 Python 中使用 Requests

`requests` 库提供了一种直观的方式来发送 HTTP 请求。在这里，我们从给定的 API URL 获取数据，并使用键提取特定信息。

清单 6.12 向你展示了 `requests_example.py` 的内容，该示例演示了使用 Python `requests` 库进行 Web API 交互，以便从 API 获取数据并提取特定信息。

##### 清单 6.12：requests_example.py

```python
import requests

def fetch_api_data(api_url, key):
    response = requests.get(api_url)
    response.raise_for_status()
    data = response.json()
    return data.get(key, None)

# Usage
# replace the fictitious URL with a real URL:
# result = fetch_api_data('https://api.sampleendpoint.com/data', 'desired_key')
# print(result)
```

清单 6.12 以一个 `import` 语句开始，然后是 `fetch_api()` 函数，该函数检索指定 URL 的内容。此函数调用 `get()` 方法，然后用 JSON 格式的返回字符串初始化变量 `data`。

清单 6.12 的下一部分用调用函数 `fetch_api_data()` 的返回值初始化变量 `result`。请记住，在启动代码之前，你必须将虚构的 URL 替换为有效的 URL，并将 `desired_key` 替换为合法的值。

### 使用 PIL 进行图像处理

Python Imaging Library (PIL) 允许进行大量的图像处理任务。本节中的代码示例对文件 `sample3.png` 执行了几个转换。

清单 6.13 向你展示了如何打开图像、应用灰度滤镜并保存结果。如果你还没有这样做，你需要安装 Pillow 库，它是 PIL 的一个分支。

##### 清单 6.13：image_processing.py

```python
from PIL import Image, ImageFilter, ImageDraw

# Open an image
image_path = "sample3.png"
image = Image.open(image_path)

# 1. Convert the image to grayscale
grayscale_image = image.convert("L")
grayscale_image.show("Grayscale Image")

# 2. Apply a blur filter to the image
blurred_image = image.filter(ImageFilter.BLUR)
blurred_image.show("Blurred Image")

# 3. Rotate the image by 90 degrees
rotated_image = image.rotate(90)
rotated_image.show("Rotated Image")

# 4. Resize the image
new_dimensions = (300, 300)
resized_image = image.resize(new_dimensions)
resized_image.show("Resized Image")

# 5. Draw a red rectangle on the image
draw = ImageDraw.Draw(image)
draw.rectangle([(50, 50), (150, 150)], outline="red", width=3)
image.show("Image with Rectangle")

# Save the processed images (optional)
grayscale_image.save("grayscale_output.jpg")
blurred_image.save("blurred_output.jpg")
rotated_image.save("rotated_output.jpg")
resized_image.save("resized_output.jpg")
image.save("rectangle_output.jpg")
```

清单 6.13 以一个 import 语句开始，然后用调用 `Image.open()` 方法（传入文件 `sample3.png`）的结果初始化变量 `image`。接下来的五个代码块按顺序应用转换，以生成 5 个 JPG 文件，文件名如下：

- grayscale_output.jpg
- blurred_output.jpg
- rotated_output.jpg
- resized_output.jpg
- rectangle_output.jpg

启动清单 6.13 中的代码，你将在目录中看到前面列出的 JPG 文件。图 6.2 显示了清单 6.13 中第一个代码块生成的图像。

![](img/88eb695abccef65fbc08b80f5bd7f0db_189_0.png)

**图 6.2** 灰度图像。

图 6.3 显示了清单 6.13 中第二个代码块生成的图像。

![](img/88eb695abccef65fbc08b80f5bd7f0db_189_1.png)

**图 6.3** 模糊图像。

图 6.4 显示了清单 6.13 中第三个代码块生成的图像。

![](img/88eb695abccef65fbc08b80f5bd7f0db_189_2.png)

**图 6.4** 旋转图像。

图 6.5 显示了清单 6.13 中第四个代码块生成的图像。

![](img/88eb695abccef65fbc08b80f5bd7f0db_189_3.png)

**图 6.5** 调整大小后的图像。

图 6.6 显示了清单 6.13 中第五个代码块生成的图像。

![](img/88eb695abccef65fbc08b80f5bd7f0db_190_0.png)

图 6.7 显示了清单 6.13 用于生成前面图像的原始图像。

![](img/88eb695abccef65fbc08b80f5bd7f0db_190_1.png)

### 异常处理

异常处理对于健壮的程序至关重要。在这个例子中，我们定义了一个自定义异常并展示其用法和处理。清单 6.14 向你展示了如何在 Python 中执行自定义异常处理。

##### 清单 6.14：exception_handling.py

```python
class CustomError(Exception):
    pass

def raise_custom_exception(condition):
    if condition:
        raise CustomError("This is a custom exception!")

try:
    raise_custom_exception(True)
except CustomError as ce:
    print(f"Caught an exception: {ce}")
```

清单 6.14 以定义 `CustomError` 类开始，该类扩展了 `Python Exception` 类。此类包含

### PYTHON中的生成器

生成器允许惰性求值，按需生成数值，无需将整个序列存储在内存中。清单6.15展示了`fibonacci2.py`的内容，演示了如何在Python中定义一个生成斐波那契数的生成器。

##### 清单6.15：fibonacci2.py

```python
def fibonacci_generator(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

# Usage
for num in fibonacci_generator(10):
    print(num)
```

清单6.15以函数`fibonacci_generator()`开头，由于`yield`语句的放置位置，它是一个Python生成器。Python生成器的详细内容超出了本书范围，但你可以找到在线资源深入了解Python生成器。

清单6.15的最后一部分调用了函数`fibonacci_generator()`，传入值10，然后在循环中打印返回的值。运行清单6.15中的代码，你将看到以下输出：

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

### 用两个骰子掷出7或11

本节包含一段与ChatGPT的对话，旨在确定用两个均匀骰子掷出7或11的概率。

我：假设我掷两个公平的骰子，如果点数之和为7或11我就赢。我赢的概率是多少，请提供解释。

ChatGPT：
好的，让我们一步步分析。
有两个骰子，每个骰子有6个面。因此，当你掷两个骰子时，总共有6×6=36种可能的结果，因为每个骰子可以独立地落在其6个面中的任何一个上。

现在，让我们考虑得到和为7的方式：
骰子1显示1，骰子2显示6。
骰子1显示2，骰子2显示5。
骰子1显示3，骰子2显示4。
骰子1显示4，骰子2显示3。
骰子1显示5，骰子2显示2。
骰子1显示6，骰子2显示1。
共有6种方式得到和为7。

接下来，让我们考虑得到和为11的方式：
骰子1显示5，骰子2显示6。
骰子1显示6，骰子2显示5。
共有2种方式得到和为11。

结合这两种可能性，总共有6+2=8种获胜方式。

因此，获胜概率P由下式给出：
P = (获胜结果数)/(所有可能结果数)

让我们计算概率。

已知获胜结果数为8，掷两个骰子的所有可能结果数为36，获胜概率P为：
P = 8/36 = 2/9

因此，获胜概率为2/9，约等于0.2222（四舍五入到四位小数）。

总之，当你掷两个公平的骰子时，其点数之和为7或11的概率是2/9。

### 用三个骰子掷出7或11

本节包含一段与ChatGPT的对话，旨在确定用三个均匀骰子掷出7或11的概率。

我：假设我掷三个公平的骰子，如果点数之和为7或11我就赢。我赢的概率是多少，请提供解释？

ChatGPT：

当你掷三个骰子时，每个骰子可以独立地落在其6个面中的任何一个上。因此，总共有6×6×6=216种可能的结果。

现在，让我们考虑用三个骰子得到和为7的方式：

- 1, 1, 5
- 1, 2, 4
- 1, 3, 3
- 1, 4, 2
- 1, 5, 1
- 2, 1, 4
- 2, 2, 3
- 2, 3, 2
- 2, 4, 1
- 3, 1, 3
- 3, 2, 2
- 3, 3, 1
- 4, 1, 2
- 4, 2, 1
- 5, 1, 1

共有15种方式用三个骰子得到和为7。接下来，让我们考虑得到和为11的方式：

- 2, 3, 6
- 2, 4, 5
- 2, 5, 4
- 2, 6, 3
- 3, 2, 6
- 3, 3, 5
- 3, 4, 4
- 3, 5, 3
- 3, 6, 2
- 4, 2, 5
- 4, 3, 4
- 4, 4, 3
- 4, 5, 2
- 5, 2, 4
- 5, 3, 3
- 5, 4, 2
- 6, 2, 3
- 6, 3, 2

共有18种方式用三个骰子得到和为11。结合这两种可能性，总共有15+18=33种获胜方式。因此，获胜概率P由下式给出：

P = (获胜结果数)/(所有可能结果数)

让我们计算概率。当你掷三个公平的骰子时，其点数之和为7或11的概率约为0.1528（四舍五入到四位小数）。解释如下：

有15种可能的组合得到和为7。
有18种可能的组合得到和为11。
结合两者，在总共216种可能的结果中，有33种方式可以获胜。因此，获胜概率为33/216 ≈ 0.152821633 ≈ 0.1528。

总之，当你掷三个骰子时，其点数之和为7或11的概率约为15.28%。

### 用四个骰子掷出7或11

本节包含一段与ChatGPT的对话，旨在确定用四个均匀骰子掷出7或11的概率。

我：假设我掷四个公平的骰子，如果点数之和为7或11我就赢。我赢的概率是多少，请提供解释。

ChatGPT：
处理四个骰子时，计算其和为7或11的概率需要考虑比更少骰子多得多的组合。让我们一步步解决这个问题。
当你掷四个骰子时，每个骰子可以独立地落在其6个面中的任何一个上。因此，所有可能的结果是6×6×6×6=1,296。
为了确定获胜结果（和为7或11）的数量，我们将枚举每种情况的组合：我们将首先计算所有得到和为7的组合。
然后，我们将计算所有得到和为11的组合。
最后，我们将两种情况的计数相加，然后除以所有可能的结果数以得到概率。
这个计算可能相当复杂，因此我们将使用编程方法来枚举所有可能的组合，并计算导致和为7或11的组合数量。
当你掷四个公平的骰子时，其点数之和为7或11的概率约为0.0957（四舍五入到四位小数）。解释如下：
有几种四个骰子的可能组合可以求和为7或11。
在掷四个骰子时6^4=1,296种可能的结果中，有一定数量的组合会导致和为7或11。
通过编程方法，我们确定了这些组合相对于所有可能结果的数量，得出的概率约为9.57%。
总之，当你掷四个骰子时，其点数之和为7或11的概率约为9.57%。

### 均值和标准差

请计算集合S = {9, 2, -8, 17, 4, 37}中数字的均值和标准差，并提供详细信息。
清单6.16展示了`mean_std.py`的内容，这是ChatGPT生成的用于计算一组数字的均值和标准差的代码。

##### 清单6.16：mean_std.py

```python
import numpy as np

# Given set of numbers
S = [9, 2, -8, 17, 4, 37]

# Calculate mean and standard deviation
mean_S = np.mean(S)
std_dev_S = np.std(S)

print("mean_S    =", mean_S)
print("std_dev_S =", std_dev_S)
```

清单6.16以一个`import`语句开头，然后用六个数字初始化集合`S`。接下来的代码片段通过分别调用NumPy库的`mean()`和`std()`方法来初始化变量`mean_S`和`std_dev_S`。清单6.16的最后一部分显示了这些变量的值。运行清单6.16中的代码，你将看到以下输出：

```
mean_S    = 10.166666666666666
std_dev_S = 14.158821357098276
```

## 总结

本章包含ChatGPT生成的基于Python的各种任务解决方案。第一组任务涉及创建简单计算器、网络爬虫和基于文件的操作等任务。

然后你学习了使用一个名为Matplotlib的流行开源Python库进行数据可视化。此外，你学习了如何使用递归来计算斐波那契数，接着是一个使用生成器计算斐波那契数的例子。

你还看到了一个非常有趣的例子，展示了如何与ChatGPT交互以调试清单6.10和清单6.11中由ChatGPT生成的代码示例。

此外，你学习了如何在Python中进行图像处理，涉及对PNG文件的多种变换。你还看到了如何在Python中定义自定义异常处理程序，以及如何使用Python中的生成器。

此外，你学习了如何计算掷2个、3个或4个均匀骰子获得给定数字的概率。最后，你看到了如何计算一组数字的均值和标准差。

# 索引

**A**
AI21, 127
Anthropic, 128
Apple GPT, 153
参数与实参, 46–47
数组, 65–66
NumPy, 84
向数组追加元素, 86–87
与指数运算, 89–90
数学运算, 90
乘法运算, 88
reshape() 方法, 96–97
使用“-1”创建子范围, 91

**B**
布尔运算符, 43, 102–103
break/continue/pass 语句, 42
冒泡排序, 63

**C**
ChatGPT
替代方案, 146
代码生成与危险话题, 143
Code Interpreter
与 Claude-2 对比, 140
泰坦尼克号图表与图形, 141
Code Whisperer, 141
竞争对手, 151–156
担忧, 142–143
自定义指令, 136
生成文本检测, 141–142
谷歌“红色警报”, 135
与谷歌搜索对比, 135–136
GPTBot, 137–138
“打了激素的” GPT-3, 134–135
增长率, 134
局限性, 143
在移动设备和浏览器上, 137
演练场, 138
插件, 139
与提示词, 137
Python 代码
使用 asyncio 进行异步编程, 165–168
basic_pandas.py, 162–163
chatbot_responses() 函数, 160–161
数据可视化, 161–162
异常处理, 172–173
使用递归计算斐波那契数, 164
file_handling.py, 158–159
生成器, 173
使用 PIL 进行图像处理, 169–172
均值与标准差, 176–177
概率确定, 173–176
python_oop.py, 164–165
random_data_stats.py, 163–164
requests 库, 169
simple_calculator.py, 158
网络爬虫, 159–160
查询与响应, 144–146
优势与劣势, 143–144
Claude 2, 154
Cohere, 126
命令行参数, 27–29
编译时检查, 10

**D**
DALL-E, 特点, 123
数据类型, 10–11
日期相关函数, 23–24
DeepMind, 124–125
字典, 76–78
格式化, 79
函数与方法, 78
OrderedDict, 79–80

**E**
异常处理, 24–26

**F**
少样本提示, 129
for 循环
数值指数, 34–35
split() 函数, 35
与 try/except 结合, 33–34

**G**
生成对抗网络 (GANs), 120
生成式 AI, 119
挑战, 120
与对话式 AI 对比, 121
应用, 121–122
数据要求, 122
评估, 122
主要目标, 121
技术, 122
训练与交互, 122
创造与分类, 120
DALL-E
特点, 123
多样化输出, 120
GANs, 120
关键特征, 119–120
大语言模型, 123–124
RNNs, 120
无监督学习, 120
VAEs, 120
Google Bard, 146–147, 151–152
谷歌“红色警报”, 135
谷歌搜索, 135–136
GPT-4, 149–150
竞争对手, 151–156
微调, 151
参数, 150–151
与考试分数, 150
GPT-5, 156
GPTBot, 137–138

**H**
哈达玛积, 95–96
Hugging Face
库, 127
模型中心, 127

**I**
标识符, 5
InflectionAI, 128
InstructGPT, 148
IPython, 2–3

**L**
Lambda 表达式, 51–52
大语言模型 Meta AI (LLaMa 2)
下载, 154
特点, 155
微调, 155–156
大语言模型 (LLMs), 123–124
列表
NumPy
元素翻倍, 88–89
与指数运算, 89
乘法运算, 88
Python
附加函数, 68–69
append() 函数, 65–66
与算术运算, 60–61
数组, 65–66
与基本操作, 57–59
冒泡排序, 63
Counter 类, 67
表达式, 62–63
与过滤相关操作, 61
join() 方法, 63
列表对, 67–68
range() 函数, 64–65
reverse() 方法, 59
sort() 方法, 59, 61–62
split() 函数, 66
栈与队列, 69–70
局部变量与全局变量, 43–44

**M**
矩阵
NumPy 库, 72–73
二维矩阵, 71–72
Med-PaLM M, 153
微软 CoPilot, 152

**N**
嵌套循环, 35
NumPy, 84
数组, 84–85
向数组追加元素, 86–87
与指数运算, 89–90
数学运算, 90
乘法运算, 88
reshape() 方法, 96–97
使用“-1”创建子范围, 91
点积, 93–94
特性, 84
哈达玛积, 95–96
列表
元素翻倍, 88–89
与指数运算, 89
乘法运算, 88
循环, 85–86
方法, 91–92
向量的“范数”, 94–95
np.mean() 和 np.std() 方法, 97–99
使用“-1”创建向量子范围, 90–91
向量运算, 92

**O**
Pandas 中的单行命令, 115–117
单样本提示, 129
OpenAI, 125–126
OpenAI Codex, 153

**P**
PaLM-2, 153
Pandas, 99
DataFrame
基本统计, 114–115
布尔运算, 102–103
合并, 104–106
与 CSV 文件, 109–111
数据清洗任务, 100
数据操作, 106–109
describe() 方法, 100–101
与 Excel 电子表格, 111–112
特性, 99
数值运算, 101–102
使用随机数, 104
散点图, 113–114
选择、添加和删除列, 112–113
转置函数, 103–104
单行命令, 115–117
按引用传递与按值传递, 46
PATH 环境变量, 3
圆周率, 147
运算符优先级, 31–32
提示工程
挑战, 128
与补全, 129
GPT-3、ChatGPT 和 GPT-4, 132–133
指令提示, 130
措辞不当的提示, 133–134
逆序, 130
系统提示与代理提示, 130–131
模板, 131–132
类型, 129
Python
参数与实参, 46–47
布尔运算符, 43
break/continue/pass 语句, 42
ChatGPT
使用 asyncio 进行异步编程, 165–168
basic_pandas.py, 162–163
chatbot_responses() 函数, 160–161
数据可视化, 161–162
异常处理, 172–173
使用递归计算斐波那契数, 164
file_handling.py, 158–159
生成器, 173
使用 PIL 进行图像处理, 169–172
均值与标准差, 176–177
概率确定, 173–176
python_oop.py, 164–165
random_data_stats.py, 163–164
requests 库, 169
simple_calculator.py, 158
网络爬虫, 159–160
命令行参数, 27–29
比较运算符, 42–43
编译时检查, 10
条件逻辑, 41
数据类型, 10–11
日期相关函数, 23–24
字典, 76–78
格式化, 79
函数与方法, 78
OrderedDict, 79–80
easy_install 和 pip, 1–2
异常处理, 24–26
Fraction() 函数, 14
处理用户输入, 26–27
help() 和 dir() 函数, 9–10
标识符, 5
缩进, 5
安装, 3
交互式解释器, 4
IPython, 2–3
join() 函数, 40
lambda 表达式, 51–52
列表
附加函数, 68–69
append() 函数, 65–66
与算术运算, 60–61
数组, 65–66
与基本操作, 57–59
冒泡排序, 63
Counter 类, 67
表达式, 62–63
与过滤相关操作, 61
join() 方法, 63
列表对, 67–68
range() 函数, 64–65
reverse() 方法, 59
sort() 方法, 59, 61–62
split() 函数, 66
栈与队列, 69–70
局部变量与全局变量, 43–44
for 循环
数值指数, 34–35
split() 函数, 35
与 try/except 结合, 33–34
矩阵
NumPy 库, 72–73
二维矩阵, 71–72
模块，存储代码, 7–8
多行语句, 5–6
可变与不可变类型, 81–82
嵌套循环, 35
数字
算术运算, 11–12
chr() 函数, 12–13
格式化, 13–14
round() 函数, 13
按引用传递与按值传递, 46
PATH 环境变量, 3
运算符优先级, 31–32
队列, 73–74
递归, 52–55
保留字, 32
运行时代码检查, 10
变量作用域, 44–46
序列类型, 80–81
set() 函数, 75–76
在函数中指定默认值, 49–50
split() 函数
比较文本字符串, 38–39
比较单词, 36
处理固定宽度文本, 37–38
打印对齐文本, 36–37
StringChars1.py, 39–40
标准库模块, 8
字符串
连接, 15–17
format() 方法, 17–18
isalpha() 函数, 19
isdigit() 函数, 19
lower() 和 upper() 函数, 17
移除字符, 20–21
搜索与替换, 19–20
切片与拼接, 18
str() 函数, 21–22
文本对齐, 22–23
元组, 74
type() 函数, 82
Unicode 与 UTF-8, 14–15
用户定义函数, 49
可变数量的参数, 50–51
基于向量的操作, 70–71
virtualenv 工具, 2
while 循环, 40–41
divisors() 函数, 47–48
查找质数, 48

**Q**
队列, 73–74

**R**
循环神经网络 (RNNs), 120
递归, 52–55
保留字, 32
运行时代码检查, 10

## 索引 • 183

### S
- 变量作用域，44–46
- 序列类型，80–81
- `split()` 函数
    - 用于比较文本字符串，38–39
    - 用于比较单词，36
    - 用于固定宽度文本，37–38
    - 用于打印对齐文本，36–37
- `StringChars1.py`，39–40
- 字符串
    - 连接，15–17
    - `format()` 方法，17–18
    - `isalpha()` 函数，19
    - `isdigit()` 函数，19
    - `lower()` 和 `upper()` 函数，17
    - 移除字符，20–21
    - 搜索与替换，19–20
    - 切片与拼接，18
    - `str()` 函数，21–22

### T
- 元组，74

### U
- `Unicode` 和 `UTF-8`，14–15

### V
- 变分自编码器 (VAEs)，120
- `virtualenv` 工具，2
- VizGPT，148–149

### W
- `while` 循环，40–41
    - `divisors()` 函数，47–48
    - 用于查找质数，48

### Y
- YouChat，147

### Z
- 零样本提示，129