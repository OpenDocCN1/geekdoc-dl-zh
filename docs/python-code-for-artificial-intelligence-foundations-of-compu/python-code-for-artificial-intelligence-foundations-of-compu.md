

# 人工智能的Python代码
### 计算智能体基础

David L. Poole 和 Alan K. Mackworth

版本 0.9.12，2024年1月18日。

https://aipython.org https://artint.info
©David L Poole 和 Alan K Mackworth 2017-2023。
所有代码均根据知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议授权。详见：https://creativecommons.org/licenses/
by-nc-sa/4.0/deed.en
本文档及所有代码可从以下地址下载：
https://artint.info/AIPython/ 或 https://aipython.org

本书的作者和出版商在编写本书时已尽最大努力。这些努力包括理论和程序的开发、研究和测试，以确定其有效性。作者和出版商对本书中包含的这些程序或文档不作任何明示或暗示的保证。作者和出版商在任何情况下均不对因提供、执行或使用这些程序而引起的或与之相关的附带或后果性损害负责。

## 目录

## 1 用于人工智能的Python
- 1.1 为什么选择Python？
- 1.2 获取Python
- 1.3 运行Python
- 1.4 常见陷阱
- 1.5 Python的特性
  - 1.5.1 f-字符串
  - 1.5.2 列表、元组、集合、字典和推导式
  - 1.5.3 函数作为一等对象
  - 1.5.4 生成器
- 1.6 有用的库
  - 1.6.1 代码计时
  - 1.6.2 绘图：Matplotlib
- 1.7 实用工具
  - 1.7.1 显示
  - 1.7.2 Argmax
  - 1.7.3 概率
- 1.8 测试代码

## 2 智能体架构与分层控制
- 2.1 表示智能体与环境
- 2.2 购纸智能体与环境
  - 2.2.1 环境
  - 2.2.2 智能体
  - 2.2.3 绘图
- 2.3 分层控制器
  - 2.3.1 环境
  - 2.3.2 身体
  - 2.3.3 中间层
  - 2.3.4 顶层
  - 2.3.5 绘图

## 3 搜索解决方案
- 3.1 表示搜索问题
  - 3.1.1 搜索图的显式表示
  - 3.1.2 路径
  - 3.1.3 示例搜索问题
- 3.2 通用搜索器及其变体
  - 3.2.1 搜索器
  - 3.2.2 用于跟踪搜索的GUI
  - 3.2.3 作为优先队列的前沿
  - 3.2.4 A*搜索
  - 3.2.5 多路径剪枝
- 3.3 分支定界搜索

## 4 约束推理
- 4.1 约束满足问题
  - 4.1.1 变量
  - 4.1.2 约束
  - 4.1.3 CSPs
  - 4.1.4 示例
- 4.2 一个简单的深度优先求解器
- 4.3 将CSPs转换为搜索问题
- 4.4 一致性算法
  - 4.4.1 域分割的直接实现
  - 4.4.2 一致性GUI
  - 4.4.3 作为图搜索接口的域分割
- 4.5 使用随机局部搜索求解CSPs
  - 4.5.1 任意冲突
  - 4.5.2 两阶段选择
  - 4.5.3 可更新的优先队列
  - 4.5.4 绘制运行时间分布
  - 4.5.5 测试
- 4.6 离散优化
  - 4.6.1 分支定界搜索

## 5 命题与推理
- 5.1 表示知识库
- 5.2 自底向上的证明（带可询问项）
- 5.3 自顶向下的证明（带可询问项）
- 5.4 调试与解释
- 5.5 可假设项
- 5.6 否定即失败

## 6 确定性规划
- 6.1 表示动作与规划问题
  - 6.1.1 机器人配送领域
  - 6.1.2 积木世界
- 6.2 前向规划
  - 6.2.1 为规划器定义启发式
- 6.3 回归规划
  - 6.3.1 为回归规划器定义启发式
- 6.4 作为CSP的规划
- 6.5 偏序规划

## 7 监督机器学习
- 7.1 数据与预测的表示
  - 7.1.1 从特征创建布尔条件
  - 7.1.2 评估预测
  - 7.1.3 创建测试集和训练集
  - 7.1.4 从文件导入数据
  - 7.1.5 增强特征
- 7.2 通用学习器接口
- 7.3 无输入特征的学习
  - 7.3.1 评估
- 7.4 决策树学习
- 7.5 交叉验证与参数调优
- 7.6 线性回归与分类
- 7.7 提升
  - 7.7.1 梯度树提升

## 8 神经网络与深度学习
- 8.1 层
  - 8.1.1 线性层
  - 8.1.2 ReLU层
  - 8.1.3 Sigmoid层
- 8.2 前馈网络
- 8.3 改进的优化
  - 8.3.1 动量
  - 8.3.2 RMS-Prop
- 8.4 Dropout
  - 8.4.1 示例

## 9 不确定性推理

## 目录

### 9.1 概率模型的表示

### 9.2 模型的参数学习

### 9.3 最大似然估计

### 9.4 贝叶斯估计

### 9.5 高斯混合模型

### 9.6 期望最大化算法

### 9.7 潜变量模型

### 9.8 概率图模型

### 9.9 图模型中的推理

### 9.10 图模型中的学习

## 第1章：用于人工智能的Python

AIPython 包含了《*Artificial Intelligence, foundations of computational agents, 3rd Edition*》[Poole and Mackworth, 2023] 一书的可运行代码。其设计目标如下：

-   可读性比效率更重要，尽管渐进复杂度并未被妥协。AIPython 并非用于替代精心设计的库或优化工具。可以将其想象成由玻璃制成的发动机模型，这样你就能看到其内部运作；不要指望它能驱动一辆大卡车，但它能让你了解金属发动机如何驱动卡车。
-   它尽可能少地使用库。读者只需要理解 Python。库会隐藏我们使其明确化的细节。唯一使用的库是用于绘图的 matplotlib。

### 1.1 为什么选择 Python？

我们使用 Python 是因为 Python 程序可以非常接近伪代码。它是为人类阅读而设计的。
Python 具有相当的效率。对于小型示例，效率通常不是问题。如果你的 Python 代码效率不够高，一个通用的改进过程是找出耗时最多的部分，然后用某种更底层的语言更高效地实现该部分。大多数这些底层语言与 Python 都能很好地交互。与用底层语言编写所有内容相比，这将导致更少的编程量和更高效的代码（因为你将有更多时间进行优化）。如果你将这些代码用于较大的项目，就不必这样做。

### 1.2 获取 Python

你需要 Python 3.9 或更高版本（https://python.org/）以及兼容版本的 matplotlib（https://matplotlib.org/）。此代码与 Python 2（例如 Python 2.7）*不兼容*。
从 https://python.org/ 或 https://www.anaconda.com/download 下载并安装最新的 Python 3 版本。这应该也会安装 pip3。你可以使用以下命令安装 matplotlib：

```
pip3 install matplotlib
```

在终端 shell 中（而不是在 Python 中）执行。这应该“直接生效”。如果不行，请尝试使用 pip 而不是 pip3。
然后，命令 `python` 或 `python3` 应该会启动交互式 Python shell。你可以用 `Ctrl-D` 或 `quit()` 退出 Python。
要将 matplotlib 升级到最新版本（如果你安装了新版本的 Python 就应该这样做），请执行：

```
pip3 install --upgrade matplotlib
```

我们推荐使用增强型交互式 Python **ipython**（https://ipython.org/）[Pérez and Granger, 2007]。在安装 Python 之后安装 ipython：

```
pip3 install ipython
```

### 1.3 运行 Python

我们假设所有操作都通过交互式 Python shell 完成。你可以使用 IDE，例如标准 Python 发行版附带的 IDLE，或者直接从 shell 运行 `ipython3` 或 `python3`（或者可能只是 `ipython` 或 `python`）。
这里我们描述最简单、不使用 IDE 的版本。如果你下载 zip 文件并 `cd` 到包含 `.py` 文件的 “aipython” 文件夹，你应该能够执行以下操作，用户输入部分以粗体显示。第一条 `python` 命令是在操作系统 shell 中；`-i` 参数对于进入交互模式很重要。

```
python -i searchGeneric.py
Testing problem 1:
7 paths have been expanded and 4 paths remain in the frontier
Path found: A --> C --> B --> D --> G
Passed unit test
>>> searcher2 = AStarSearcher(searchProblem.acyclic_delivery_problem) #A*
>>> searcher2.search() # find first path
16 paths have been expanded and 5 paths remain in the frontier
o103 --> o109 --> o119 --> o123 --> r123
>>> searcher2.search() # find next path
21 paths have been expanded and 6 paths remain in the frontier
o103 --> b3 --> b4 --> o109 --> o119 --> o123 --> r123
>>> searcher2.search() # find next path
28 paths have been expanded and 5 paths remain in the frontier
o103 --> b3 --> b1 --> b2 --> b4 --> o109 --> o119 --> o123 --> r123
>>> searcher2.search() # find next path
No (more) solutions. Total of 33 paths expanded.
>>>
```

然后你可以在最后的提示符下进行交互。

有许多 Python 教科书。关于 Python 的最佳信息来源是 https://www.python.org/。文档在 https://docs.python.org/3/。

本章的其余部分将介绍 AI 工具代码的特殊之处。我们将只使用标准 Python 库和 matplotlib。所有练习都可以（并且应该）在不使用其他库的情况下完成；目的是让你花时间思考如何解决问题，而不是去寻找现成的解决方案。

### 1.4 陷阱

了解副作用何时发生很重要。AI 程序通常考虑在给定某些条件下会发生/可能发生什么。在许多此类情况下，我们不希望有副作用。当智能体在世界中行动时，副作用是合适的。

在 Python 中，你需要谨慎理解副作用。例如，向列表添加元素的廉价操作 `append`，会改变列表。在像 Haskell 或 Lisp 这样的函数式语言中，向列表添加一个新元素而不改变原始列表是一个廉价的操作。例如，如果 `x` 是一个包含 n 个元素的列表，在 Python 中（使用 `append`）添加一个额外的元素很快，但它有改变列表 `x` 的副作用。要构造一个包含 `x` 的元素加上一个新元素的新列表，而不改变 `x` 的值，则需要复制列表，或使用不同的列表表示。在搜索代码中，我们将使用不同的列表表示来达到这个目的。

### 1.5 Python 的特性

#### 1.5.1 f-strings

Python 可以使用匹配的 `'`, `"`, `'''` 或 `"""`，后两者会保留字符串中的换行符。我们约定，当字符串表示一个唯一的符号时，我们使用单引号；当它旨在用于打印时，我们使用双引号。

- 12.1 决策网络 275
  - 12.1.1 决策网络示例 277
  - 12.1.2 决策函数 283
  - 12.1.3 决策网络的递归条件 284
  - 12.1.4 决策网络的变量消除 287
- 12.2 马尔可夫决策过程 289
  - 12.2.1 问题领域 291
  - 12.2.2 值迭代 299
  - 12.2.3 网格领域的值迭代 GUI 300
  - 12.2.4 异步值迭代 302
- 13 强化学习 307
  - 13.1 表示智能体与环境 307
    - 13.1.1 环境 307
    - 13.1.2 智能体 308
    - 13.1.3 模拟环境-智能体交互 309
    - 13.1.4 派对环境 310
    - 13.1.5 来自问题领域的环境 311
    - 13.1.6 怪物游戏环境 312
  - 13.2 Q学习 315
    - 13.2.1 探索策略 317
    - 13.2.2 测试Q学习 318
  - 13.3 带经验回放的Q学习 320
  - 13.4 随机策略学习智能体 322
  - 13.5 基于模型的强化学习器 324
  - 13.6 带特征的强化学习 327
    - 13.6.1 表示特征 328
    - 13.6.2 基于特征的RL学习器 331
  - 13.7 强化学习的GUI 334
- 14 多智能体系统 339
  - 14.1 极小极大法 339
    - 14.1.1 创建双人游戏 339
    - 14.1.2 极小极大与α-β剪枝 342
  - 14.2 多智能体学习 344
    - 14.2.1 模拟与环境的交互 344
    - 14.2.2 示例游戏 346
    - 14.2.3 测试游戏与环境 347
- 15 个体与关系 349
  - 15.1 表示Datalog与逻辑程序 349
  - 15.2 合一 351
  - 15.3 知识库 352
  - 15.4 自顶向下证明过程 354
  - 15.5 逻辑程序示例 356
- 16 知识图谱与本体 359
  - 16.1 三元组存储 359
  - 16.2 集成Datalog与三元组存储 362
- 17 关系学习 365
  - 17.1 协同过滤 365
    - 17.1.1 绘图 369
    - 17.1.2 从文件和网站加载评分集 372
    - 17.1.3 热门项目和用户的评分 373
  - 17.2 关系概率模型 375
- 18 版本历史 381
- 参考文献 383
- 索引 385

我们广泛使用f-字符串 https://docs.python.org/3/tutorial/inputoutput.html。其最简单的形式是

f"str1{e1}str2{e2}str3"

其中 e1 和 e2 是表达式，它是以下形式的简写：

"str1"+str(e1)+"str2"+str(e2)+"str3"

其中 + 是字符串连接运算符，str 是返回其表达式参数的字符串表示的函数。

#### 1.5.2 列表、元组、集合、字典与推导式

我们广泛使用列表、元组、集合和字典（dicts）。参见 https://docs.python.org/3/library/stdtypes.html

Python 的一个优良特性是使用**推导式**<sup>1</sup>（以及列表、元组、集合和字典推导式）。生成器表达式的形式为

_(fe for e in iter if cond)_

它枚举了 _iter_ 中每个满足 _cond_ 为真的 _e_ 所对应的 _fe_ 值。其中的“if _cond_”部分是可选的，但“for”和“in”是必须的。这里 _e_ 是一个变量（或一个可以出现在 = 左侧的模式），_iter_ 是一个迭代器，它可以生成一个数据流，例如列表、集合、范围对象（用于枚举指定范围内的整数）或文件。_cond_ 是一个对每个 _e_ 求值后结果为 True 或 False 的表达式，_fe_ 是一个对每个满足 _cond_ 返回 True 的 _e_ 值进行求值的表达式。

结果可以放在一个列表中，或在另一次迭代中使用，也可以使用 next 直接调用。next 函数接受一个迭代器并返回下一个元素（使迭代器前进）；如果没有下一个元素，它会引发 StopIteration 异常。下面展示了一个简单的例子，用户输入以 >>> 开头：

```
>>> [e*e for e in range(20) if e%2==0]
[0, 4, 16, 36, 64, 100, 144, 196, 256, 324]
>>> a = (e*e for e in range(20) if e%2==0)
>>> next(a)
0
>>> next(a)
4
>>> next(a)
16
>>> list(a)
[36, 64, 100, 144, 196, 256, 324]
```

<sup>1</sup>https://docs.python.org/3/reference/expressions.html#displays-for-lists-sets-and-dictionaries

### 1.5. Python 的特性

```
>>> next(a)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
```

请注意 list(a) 是如何继续之前的枚举并达到末尾的。

推导式也可以用于字典。以下代码为列表 a 创建了一个索引：

```
>>> a = ["a", "f", "bar", "b", "a", "aaaaa"]
>>> ind = {a[i]:i for i in range(len(a))}
>>> ind
{'a': 4, 'f': 1, 'bar': 2, 'b': 3, 'aaaaa': 5}
>>> ind['b']
3
```

这意味着 'b' 是列表的第 3 个元素。

ind 的赋值也可以写成：

```
>>> ind = {val:i for (i,val) in enumerate(a)}
```

其中 enumerate 是一个内置函数，它给定一个可迭代对象，返回一个 (索引, 值) 对的迭代器。

#### 1.5.3 函数作为一等对象

Python 可以创建包含函数的列表和其他数据结构。有一个问题会困扰许多 Python 新手。对于函数内的局部变量，函数使用的是该变量在函数被调用时的最后一个值，而不是该变量在函数定义时的值（这被称为“后期绑定”）。这意味着，如果你想使用一个变量在函数创建时的值，你需要保存该变量当前的值。虽然 Python 默认使用“后期绑定”，但新手们通常期望的是“早期绑定”，即函数使用该变量在函数定义时的值。以下示例展示了如何实现早期绑定。

考虑以下程序，旨在创建一个包含 5 个函数的列表，其中第 i 个函数的功能是将其参数加上 i：²

```
11 | fun_list1 = []
12 | for i in range(5):
13 |     def fun1(e):
14 |         return e+i
15 |     fun_list1.append(fun1)
```

²带编号的行是位于代码目录 aipython 中的 Python 代码。文件名在代码清单上方的灰色文本中给出。数字对应于该文件中的行号。

```
fun_list2 = []
for i in range(5):
    def fun2(e,iv=i):
        return e+iv
    fun_list2.append(fun2)

fun_list3 = [lambda e: e+i for i in range(5)]

fun_list4 = [lambda e,iv=i: e+iv for i in range(5)]

i=56
```

尝试预测，然后测试以下调用的输出结果，记住函数使用的是任何未在函数调用中绑定的变量的最新值：

```
# in Shell do
## ipython -i pythonDemo.py
# Try these (copy text after the comment symbol and paste in the Python prompt):
# print([f(10) for f in fun_list1])
# print([f(10) for f in fun_list2])
# print([f(10) for f in fun_list3])
# print([f(10) for f in fun_list4])
```

在第一个 for 循环中，函数 fun1 使用 i，其值是 i 被赋予的最后一个值。在第二个循环中，函数 fun2 使用 iv。每个函数都有一个独立的 iv 变量，其值是 i 在函数被定义时的值。因此 fun1 使用后期绑定，而 fun2 使用早期绑定。fun_list3 和 fun_list4 等价于前两个列表（只是 fun_list4 使用了一个不同的 i 变量）。

使用内嵌定义（如上面的 fun1 和 fun2）相对于 lambda 的一个优点是，可以为内嵌定义添加一个 __doc__ 字符串，这是 Python 中记录函数的标准方式。

#### 1.5.4 生成器

Python 有生成器，可用于实现一种延迟求值——仅在需要时才计算值。

yield 命令返回一个可通过 next 获取的值。它通常用于在 for 循环或生成器中枚举值。（yield 命令也可用于协程，但 AIPython 仅将其用于生成器。）

具有 2 或 3 个参数（且步长为正）的内置 range 的一个实现可以是：

### 1.5. Python 的特性

```
def myrange(start, stop, step=1):
    """enumerates the values from start in steps of size step that are
    less than stop.
    """
    assert step>0, f"only positive steps implemented in myrange: {step}"
    i = start
    while i<stop:
        yield i
        i += step

print("list(myrange(2,30,3)):",list(myrange(2,30,3)))
```

请注意，内置 range 在处理单个参数时是不寻常的，因为单个参数充当了函数的第二个参数。还要注意内置 range 也允许索引（例如 range(2,30,3)[2] 返回 8），但上述实现不支持。然而 myrange 也适用于浮点数，而内置 range 则不行。

**练习 1.1** 实现一个 myrange 版本，当只有一个参数时，其行为与内置版本相同。（提示：将第二个参数设置为一个默认值，以便在函数中识别。）不需要实现索引功能。

yield 可用于生成与第 1.5.2 节示例相同的值序列：

```
def ga(n):
    """generates square of even nonnegative integers less than n"""
    for e in range(n):
        if e%2==0:
            yield e*e
a = ga(20)
```

next(a) 的序列和 list(a) 的结果与第 1.5.2 节中推导式的结果完全相同。

编写一个内置 enumerate 函数的版本 myenumerate 是很直接的：

```
def myenumerate(enum):
    for i in range(len(enum)):
        yield i,enum[i]
```

**练习 1.2** 编写一个 enumerate 版本，其中唯一的迭代是“for val in enum”。提示：跟踪索引。

### 1.6 实用库

#### 1.6.1 代码计时

为了比较算法，我们经常想计算一个程序的运行时间；这被称为程序的**运行时间**。计算运行时间最直接的方法是使用 `time.perf_counter()`，如：

```python
import time
start_time = time.perf_counter()
compute_for_a_while()
end_time = time.perf_counter()
print("Time:", end_time - start_time, "seconds")
```

请注意 `time.perf_counter()` 测量的是时钟时间；因此应在两次调用之间避免用户交互。在交互式 Python shell 中，你应该这样做：

```python
start_time = time.perf_counter(); compute_for_a_while(); end_time = time.perf_counter()
```

如果这个时间非常短（比如小于 0.2 秒），它可能很不准确，此时多次运行代码以获得更准确的计数可能更好。为此你可以使用 `timeit`（[https://docs.python.org/3/library/timeit.html](https://docs.python.org/3/library/timeit.html)）。要使用 `timeit` 对 `foo.bar(aaa)` 的调用进行计时，请使用：

```python
import timeit
time = timeit.timeit("foo.bar(aaa)",
                   setup="from __main__ import foo,aaa", number=100)
```

需要 setup 是为了让 Python 能够找到在字符串中被调用的名称的含义。这将返回执行 `foo.bar(aaa)` 100 次所需的秒数。变量 `number` 应设置为使运行时间至少为 0.2 秒。

你不应该相信单次测量，因为它可能会受到其他进程干扰的影响。`timeit.repeat` 可用于运行 `timeit` 几次（比如 3 次）。在报告任何计算的时间时，你应该明确说明你报告的是什么。通常应该报告最小时间。

#### 1.6.2 绘图：Matplotlib

Python 的标准绘图库是 `matplotlib`（[https://matplotlib.org/](https://matplotlib.org/)）。我们将使用 `pyplot` 接口进行最基础的绘图。

这里有一个使用我们将要用到的所有功能的简单示例。输出如图 1.1 所示。

```python
pythonDemo.py - (continued)
import matplotlib.pyplot as plt
```![](img/4876dd46faf0697561fe235299a6bed6_16_0.png)

```python
def myplot(minv,maxv,step,fun1,fun2):
    plt.ion() # make it interactive
    plt.xlabel("The x axis")
    plt.ylabel("The y axis")
    plt.xscale('linear') # Makes a 'log' or 'linear' scale
    xvalues = range(minv,maxv,step)
    plt.plot(xvalues,[fun1(x) for x in xvalues],
             label="The first fun")
    plt.plot(xvalues,[fun2(x) for x in xvalues], linestyle='--',color='k',
             label=fun2.__doc__) # use the doc string of the function
    plt.legend(loc="upper right") # display the legend

def slin(x):
    """y=2x+7"""
    return 2*x+7
def sqfun(x):
    """y=(x-40)^2/10-20"""
    return (x-40)**2/10-20

# Try the following:
# from pythonDemo import myplot, slin, sqfun
# import matplotlib.pyplot as plt
# myplot(0,100,1,slin,sqfun)
# plt.legend(loc="best")
# import math
# plt.plot([41+40*math.cos(th/10) for th in range(50)],
#          [100+100*math.sin(th/10) for th in range(50)])
```

```python
# plt.text(40,100,"ellipse?")
# plt.xscale('log')
```

代码末尾有一些被注释掉的命令，你应该在交互模式下尝试它们。从文件中剪切并粘贴到Python中（记得移除注释符号和前导空格）。

### 1.7 工具函数

#### 1.7.1 显示

在此发行版中，为保持简单，仅使用标准Python，我们采用基于文本的代码跟踪方式。代码的图形化描述可以覆盖显示的定义（例如，参见第3.2.2节的SearcherGUI和第4.4.2节的ConsistencyGUI）。

方法`self.display`用于跟踪程序。任何调用`self.display(level, to_print...)`，只要level小于或等于max_display_level的值，就会被打印出来。to_print...可以是内置print函数接受的任何内容（包括任何关键字参数）。

display的定义如下：

```python
__display.py — A simple way to trace the intermediate steps of algorithms. __________________________
class Displayable(object):
    """Class that uses 'display'.
    The amount of detail is controlled by max_display_level
    """
    max_display_level = 1 # can be overridden in subclasses or instances

    def display(self,level,*args,**nargs):
        """print the arguments if level is less than or equal to the
        current max_display_level.
        level is an integer.
        the other arguments are whatever arguments print can take.
        """
        if level <= self.max_display_level:
            print(*args, **nargs) #if error you are using Python2 not
```

（注意，args接收位置参数的元组，nargs接收关键字参数的字典）。这在Python 2中将无法工作，并会给出错误。

任何想要使用display的类都可以成为Displayable的子类。要将一个类的最大显示级别更改为3，可以这样做：

```python
Classname.max_display_level = 3
```

这将使该类中对display的调用在level值小于或等于3时打印。默认显示级别为1。它也可以为单个对象更改（对象值会覆盖类值）。

max_display_level的值按惯例为：

- 0 不显示任何内容
- 1 显示解决方案（不显示重复发生的内容）
- 2 同时显示值的变化（循环中的少量细节）
- 3 同时显示更多细节
- 4 及以上 显示更多细节

#### 1.7.2 Argmax

Python有一个内置的max函数，它接受一个生成器（或列表或集合并返回最大值。argmax方法返回具有最大值的元素的索引。如果有多个元素具有最大值，则会随机返回其中一个索引。argmaxe假设一个枚举；一个（元素，值）对的生成器，例如由内置的enumerate(list)为列表或dict.items()为字典生成的。

```python
import random
import math

def argmaxall(gen):
    """gen is a generator of (element,value) pairs, where value is a real.
    argmaxall returns a list of all of the elements with maximal value.
    """
    maxv = -math.inf  # negative infinity
    maxvals = []  # list of maximal elements
    for (e,v) in gen:
        if v>maxv:
            maxvals,maxv = [e], v
        elif v==maxv:
            maxvals.append(e)
    return maxvals

def argmaxe(gen):
    """gen is a generator of (element,value) pairs, where value is a real.
    argmaxe returns an element with maximal value.
    If there are multiple elements with the max value, one is returned at random.
    """
    return random.choice(argmaxall(gen))

def argmax(lst):
    """returns maximum index in a list"""
    return argmaxe(enumerate(lst))
# Try:
# argmax([1,6,3,77,3,55,23])

def argmaxd(dct):
    """returns the arg max of a dictionary dct"""
    return argmaxe(dct.items())
# Try:
# argmaxd({2:5,5:9,7:7})
```

**练习 1.3** 修改argmaxall，使其有一个可选参数，用于指定你是想要返回最大值的“第一个”、“最后一个”还是“随机”索引。如果你想要第一个或最后一个，你不需要维护一个最大元素的列表。使其他方法也具有这个可选参数。

#### 1.7.3 概率

对于许多模拟，我们希望以某种概率使一个变量为True。flip(p)以概率p返回True，否则返回False。

```python
def flip(prob):
    """return true with probability prob"""
    return random.random() < prob
```

select_from_dist方法接受一个*项目 : 概率*字典，并按其概率比例返回其中一个项目。概率总和应为1或更多。如果总和大于1，则忽略多余部分。

```python
def select_from_dist(item_prob_dist):
    """ returns a value from a distribution.
    item_prob_dist is an item:probability dictionary, where the
        probabilities sum to 1.
    returns an item chosen in proportion to its probability
    """
    ranreal = random.random()
    for (it,prob) in item_prob_dist.items():
        if ranreal < prob:
            return it
        else:
            ranreal -= prob
    raise RuntimeError(f"{item_prob_dist} is not a probability distribution")
```

### 1.8 测试代码

尽早并经常测试代码非常重要。我们包含了一个简单的单元测试形式。当前模块的值在__name__中，如果模块在顶层运行，其值为"__main__"。参见 https://docs.python.org/3/library/__main__.html。

以下代码测试argmax和dict_union，但仅在utilities在顶层加载时运行。如果它在模块中加载，则测试代码不会运行。

在你的代码中，你应该进行比这里更实质性的测试。特别是，你还应该测试边界情况。

```python
________utilities.py — (continued) ________
def test():
    """Test part of utilities"""
    assert argmax([1,6,55,3,55,23]) in [2,4]
    print("Passed unit test in utilities")
    print("run test_aipython() to test (almost) everything")

if __name__ == "__main__":
    test()
```

以下是对所有具有自动检查功能的AIPython的简单检查。如果你开发了新的算法或测试，请将它们添加到这里！

```python
________utilities.py — (continued) ________
def test_aipython():
    # Agents: currently no tests
    # Search:
    print("***** testing Search *****")
    import searchGeneric, searchBranchAndBound, searchExample, searchTest
    searchGeneric.test(searchGeneric.AStarSearcher)
    searchBranchAndBound.test(searchBranchAndBound.DF_branch_and_bound)
    searchTest.run(searchExample.problem1,"Problem 1")
    # CSP
    print("\n***** testing CSP *****")
    import cspExamples, cspDFS, cspSearch, cspConsistency, cspSLS
    cspExamples.test_csp(cspDFS.dfs_solve1)
    cspExamples.test_csp(cspSearch.solver_from_searcher)
    cspExamples.test_csp(cspConsistency.ac_solver)
    cspExamples.test_csp(cspConsistency.ac_search_solver)
    cspExamples.test_csp(cspSLS.sls_solver)
    cspExamples.test_csp(cspSLS.any_conflict_solver)
    # Propositions
    print("\n***** testing Propositional Logic *****")
    import logicBottomUp, logicTopDown, logicExplain, logicNegation
    logicBottomUp.test()
    logicTopDown.test()
    logicExplain.test()
    logicNegation.test()
    # Planning
```## 1.8. 测试代码

```python
# 多智能体系统：目前没有测试
# 个体与关系
print("\n***** 测试 Datalog 和逻辑编程 *****")
import relnExamples
relnExamples.test_ask_all()
# 知识图谱与本体
print("\n***** 测试知识图谱与本体 *****")
import knowledgeGraph
knowledgeGraph.test_kg()
# 关系学习：目前没有测试
```

## 智能体架构与分层控制

本节实现了 Poole 和 Mackworth [2023] 第 2 章中描述的控制器。

这些控制器提供了控制的顺序实现。更复杂的版本可能会让它们并发运行（作为协程或并行执行）。

在此版本中，高层级调用低层级。在模拟环境中，当只有一个智能体，且低层级被编写为确保返回（不会无限运行），而高层级不会耗时过长（因为低层级会等待再次被调用）时，高层级调用低层级的方式是有效的。

### 2.1 表示智能体与环境

在初始实现中，智能体和环境都被视为面向对象程序意义上的对象：它们可以维护内部状态，并可以评估能够提供答案的方法。这与强化学习算法（第 13 章）使用的表示方法相同。

**环境**接收智能体的动作，更新其内部状态，并使用 `do` 方法返回下一个感知。

**智能体**接收感知，更新其内部状态，并输出其下一个动作。智能体实现了 `select_action` 方法，该方法接收感知并返回其下一个动作。

`do` 和 `select_action` 方法被链接在一起以构建模拟器。为了启动模拟，我们需要一个动作或一个感知。使用了两种变体：

- 智能体实现了 `initial_action()` 方法，该方法最初被使用。这是强化学习章节（第 307 页）中使用的方法。
- 环境实现了 `initial_percept()` 方法，该方法给出初始感知。这是本章中使用的方法。

在此实现中，智能体的状态和环境的状态使用标准的 Python 变量表示，这些变量随着状态的变化而更新。感知和动作表示为变量-值字典。当智能体只有有限数量的动作时，动作可以是单个值。

在以下代码中，`raise NotImplementedError()` 是一种指定抽象方法的方式，该方法需要在任何实现的智能体或环境中被重写。

```python
from display import Displayable

class Agent(Displayable):

    def initial_action(self, percept):
        """返回初始动作。"""
        return self.select_action(percept) # 与 select_action 相同

    def select_action(self, percept):
        """给定感知，返回下一个动作（并更新内部状态）
        感知是变量:值字典
        """
        raise NotImplementedError("go") # 抽象方法
```

环境实现了 `do(action)` 方法，其中 `action` 是一个变量-值字典。该方法返回一个感知，也是一个变量-值字典。使用字典允许结构化的动作和感知。

请注意，`Environment` 是 `Displayable` 的子类，因此它可以使用第 1.7.1 节中描述的 `display` 方法。

```python
class Environment(Displayable):
    def initial_percept(self):
        """返回智能体的初始感知"""
        raise NotImplementedError("initial_percept") # 抽象方法

    def do(self, action):
        """在环境中执行动作
        返回下一个感知"""
        raise NotImplementedError("Environment.do") # 抽象方法
```

模拟器让智能体和环境轮流更新它们的状态并返回动作和感知。

第一个实现是一个简单的程序，用于执行 `n` 步模拟，并在结束时返回智能体状态和环境状态。

_agents.py — （续）

```python
class Simulate(Displayable):
    """模拟智能体与环境之间的交互
    持续 n 个时间步。
    返回智能体状态和环境状态的一对值。
    """
    def __init__(self,agent, environment):
        self.agent = agent
        self.env = environment
        self.percept = self.env.initial_percept()
        self.percept_history = [self.percept]
        self.action_history = []

    def go(self, n):
        for i in range(n):
            action = self.agent.select_action(self.percept)
            self.display(2,f"i={i} action={action}")
            self.percept = self.env.do(action)
            self.display(2,f"   percept={self.percept}")
```

### 2.2 购纸智能体与环境

> 要运行演示，在 "aipython" 文件夹中，加载 "agents.py"，例如使用 `ipython -i agentBuying.py`，并复制粘贴该文件底部的注释掉的命令。

这是 Poole 和 Mackworth [2023] 示例 2.1 的一个实现。由于环境中存在随机性，你可能会得到与图 2.2 和图 2.3 不同的图表。

#### 2.2.1 环境

环境状态由时间和库存纸张数量给出。它还记录了库存历史和价格历史。感知由价格和库存纸张数量组成。智能体的动作是购买的数量。

这里我们假设价格是从价格列表（循环使用）加上一个范围在 [0, max_price_addon) 内的随机整数，再加上一个线性的“库存-”获得的。

## 2. 智能体架构与分层控制

“智能体无法访问价格模型；它只能观察价格和库存数量。

```python
import random
from agents import Agent, Environment, Simulate
from utilities import select_from_dist

class TP_env(Environment):
    price_delta = [0, 0, 0, 21, 0, 20, 0, -64, 0, 0, 23, 0, 0, 0, -35,
                   0, 76, 0, -41, 0, 0, 0, 21, 0, 5, 0, 0, 0, 0, 0, 0, -15, 0, 5,
                   0, 5, 0, -115, 0, 115, 0, 5, 0, -15, 0, 5, 0, 5, 0, 0, 0, 5, 0,
                   -59, 0, 44, 0, 5, 0, 5, 0, 0, 0, 5, 0, -65, 50, 0, 5, 0, 5, 0, 0,
                   0, 5, 0]
    sd = 5 # 噪声标准差

    def __init__(self):
        """纸张购买智能体"""
        self.time=0
        self.stock=20
        self.stock_history = [] # 库存历史记录
        self.price_history = [] # 价格历史记录

    def initial_percept(self):
        """返回初始感知"""
        self.stock_history.append(self.stock)
        self.price = round(234+self.sd*random.gauss(0,1))
        self.price_history.append(self.price)
        return {'price': self.price,
                'instock': self.stock}

    def do(self, action):
        """执行动作（购买）并返回包含价格和库存的感知"""
        used = select_from_dist({6:0.1, 5:0.1, 4:0.1, 3:0.3, 2:0.2, 1:0.2})
        # used = select_from_dist({7:0.1, 6:0.2, 5:0.2, 4:0.3, 3:0.1,
        # 2:0.1}) # 使用更多纸张
        bought = action['buy']
        self.stock = self.stock+bought-used
        self.stock_history.append(self.stock)
        self.time += 1
        self.price = round(self.price
                           + self.price_delta[self.time%len(self.price_delta)] # 重复模式
                           + self.sd*random.gauss(0,1)) # 加上随机性
        self.price_history.append(self.price)
        return {'price': self.price,
                'instock': self.stock}
```

#### 2.2.2 智能体

智能体无法访问价格模型，只能观察当前价格和库存数量。它必须决定购买多少。智能体的信念状态是对纸张平均价格的估计，以及智能体已花费的总金额。

```python
class TP_agent(Agent):
    def __init__(self):
        self.spent = 0
        percept = env.initial_percept()
        self.ave = self.last_price = percept['price']
        self.instock = percept['instock']
        self.buy_history = []

    def select_action(self, percept):
        """返回要执行的下一个动作
        """
        self.last_price = percept['price']
        self.ave = self.ave+(self.last_price-self.ave)*0.05
        self.instock = percept['instock']
        if self.last_price < 0.9*self.ave and self.instock < 60:
            tobuy = 48
        elif self.instock < 12:
            tobuy = 12
        else:
            tobuy = 0
        self.spent += tobuy*self.last_price
        self.buy_history.append(tobuy)
        return {'buy': tobuy}
```

设置一个环境和一个智能体。取消注释最后几行以运行智能体90个步骤，并确定平均花费金额。

```python
env = TP_env()
ag = TP_agent()
sim = Simulate(ag,env)
#sim.go(90)
#ag.spent/env.time ## 每个时间段的平均花费
```

#### 2.2.3 绘图

以下绘制价格和库存数量的历史记录：

```python
import matplotlib.pyplot as plt

class Plot_history(object):
    """设置价格和库存数量历史记录的绘图"""
    def __init__(self, ag, env):
        self.ag = ag
        self.env = env
        plt.ion()
        plt.xlabel("时间")
        plt.ylabel("数值")

    def plot_env_hist(self):
        """绘制价格和库存的历史记录"""
        num = len(env.stock_history)
        plt.plot(range(num),env.price_history,label="价格")
        plt.plot(range(num),env.stock_history,label="库存")
        plt.legend()
        #plt.draw()

    def plot_agent_hist(self):
        """绘制购买历史记录"""
        num = len(ag.buy_history)
        plt.bar(range(1,num+1), ag.buy_history, label="已购买")
        plt.legend()
        #plt.draw()

# sim.go(100); print(f"agent spent ${ag.spent/100}")
# pl = Plot_history(ag,env); pl.plot_env_hist(); pl.plot_agent_hist()
```

图2.1显示了前面代码中绘图的结果。

![img/4876dd46faf0697561fe235299a6bed6_29_0.png](img/4876dd46faf0697561fe235299a6bed6_29_0.png)

**图 2.1：** 纸张购买智能体的感知和命令轨迹。

#### 练习 2.1
为纸张购买智能体设计一个更好的控制器。
- 论证一个作为公平比较的性能度量。注意，最小化总花费金额对于已经建立库存的智能体可能不公平，并且有利于最终没有纸张的智能体。
- 提供一个可以适用于许多不同价格历史的控制器。智能体可以使用其他局部状态变量，但无法访问环境模型。
- 尝试推断家庭使用的纸张数量是否值得？（使用在 `TP_env.do` 中注释掉的不同纸张消耗量来测试你的控制器。）

### 2.3 分层控制器

要运行分层控制器，在文件夹 "aipython" 中，加载 "agentTop.py"，例如使用 `ipython -i agentTop.py`，然后复制并粘贴该文件底部附近的命令。

在此实现中，每一层，包括顶层，都实现了环境类，因为每一层都被上层视为一个环境。

我们任意划分环境和身体，使得环境只定义墙壁，而身体包含与智能体相关的一切。请注意，命名的位置是（顶层的）智能体的一部分，而不是环境的一部分，尽管它们本可以是环境的一部分。

#### 2.3.1 环境

环境定义了墙壁。

```python
# agentEnv.py — 智能体环境
import math
from display import Displayable
from agents import Environment

class Rob_env(Environment):
    def __init__(self,walls = {}):
        """墙壁是一组线段
            每条线段的形式为 ((x0,y0),(x1,y1))
        """
        self.walls = walls
```

#### 2.3.2 身体

身体定义了关于智能体身体的一切。

```python
# agentEnv.py — （续）
import math
from agents import Environment
import matplotlib.pyplot as plt
import time

class Rob_body(Environment):
    def __init__(self, env, init_pos=(0,0,90)):
        """ env 是当前环境
        init_pos 是一个三元组 (x位置, y位置, 方向)
            方向以度为单位；0 是向右，90 是正上方，等等
        """
        self.env = env
        self.rob_x, self.rob_y, self.rob_dir = init_pos
        self.turning_angle = 18 # 左转的角度
        self.whisker_length = 6 # 触须的长度
        self.whisker_angle = 30 # 触须相对于机器人的角度
        self.crashed = False
        # 以下控制绘图方式
        self.plotting = True   # 是否正在绘制轨迹
        self.sleep_time = 0.05  # 动作之间的时间（用于实时绘图）
        # 以下是维护的数据结构：
        self.history = [(self.rob_x, self.rob_y)] # (x,y) 位置的历史记录
        self.wall_history = []  # 撞墙的历史记录

    def percept(self):
        return {'rob_x_pos':self.rob_x, 'rob_y_pos':self.rob_y,
                'rob_dir':self.rob_dir, 'whisker':self.whisker(),
                'crashed':self.crashed}
    initial_percept = percept # 初始感知也使用感知函数

    def do(self,action):
        """ action 是 {'steer':方向}
        方向是 'left'、'right' 或 'straight'
        """
        if self.crashed:
            return self.percept()
        direction = action['steer']
        compass_deriv = \
            {'left':1,'straight':0,'right':-1}[direction]*self.turning_angle
        self.rob_dir = (self.rob_dir + compass_deriv +360)%360 # 使其在 [0,360) 范围内
        rob_x_new = self.rob_x + math.cos(self.rob_dir*math.pi/180)
        rob_y_new = self.rob_y + math.sin(self.rob_dir*math.pi/180)
        path = ((self.rob_x,self.rob_y),(rob_x_new,rob_y_new))
```

## 2.3. 分层控制器

```
63 | if any(line_segments_intersect(path,wall) for wall in
64 |     self.env.walls):
65 |     self.crashed = True
66 |     if self.plotting:
67 |         plt.plot([self.rob_x],[self.rob_y],"r*",markersize=20.0)
68 |         plt.draw()
69 | self.rob_x, self.rob_y = rob_x_new, rob_y_new
70 | self.history.append((self.rob_x, self.rob_y))
71 | if self.plotting and not self.crashed:
72 |     plt.plot([self.rob_x],[self.rob_y],"go")
73 |     plt.draw()
74 |     plt.pause(self.sleep_time)
75 | return self.percept()
```

布尔触须法在触须与墙壁相交时返回真（True）。

```
76 | def whisker(self):
77 |     """returns true whenever the whisker sensor intersects with a wall
78 |     """
79 |     whisk_ang_world = (self.rob_dir-self.whisker_angle)*math.pi/180
80 |         # angle in radians in world coordinates
81 |     wx = self.rob_x + self.whisker_length * math.cos(whisk_ang_world)
82 |     wy = self.rob_y + self.whisker_length * math.sin(whisk_ang_world)
83 |     whisker_line = ((self.rob_x,self.rob_y),(wx,wy))
84 |     hit = any(line_segments_intersect(whisker_line,wall)
85 |               for wall in self.env.walls)
86 |     if hit:
87 |         self.wall_history.append((self.rob_x, self.rob_y))
88 |         if self.plotting:
89 |             plt.plot([self.rob_x],[self.rob_y],"ro")
90 |             plt.draw()
91 |     return hit
92 | 
93 | def line_segments_intersect(linea,lineb):
94 |     """returns true if the line segments, linea and lineb intersect.
95 |     A line segment is represented as a pair of points.
96 |     A point is represented as a (x,y) pair.
97 |     """
98 |     ((x0a,y0a),(x1a,y1a)) = linea
99 |     ((x0b,y0b),(x1b,y1b)) = lineb
100 | da, db = x1a-x0a, x1b-x0b
101 | ea, eb = y1a-y0a, y1b-y0b
102 | denom = db*ea-eb*da
103 | if denom==0:  # line segments are parallel
104 |     return False
105 | cb = (da*(y0b-y0a)-ea*(x0b-x0a))/denom # position along line b
106 | if cb<0 or cb>1:
107 |     return False
108 | ca = (db*(y0b-y0a)-eb*(x0b-x0a))/denom # position along line a
109 | return 0<=ca<=1

# 测试用例：
# assert line_segments_intersect(((0,0),(1,1)),((1,0),(0,1)))
# assert not line_segments_intersect(((0,0),(1,1)),((1,0),(0.6,0.4)))
# assert line_segments_intersect(((0,0),(1,1)),((1,0),(0.4,0.6)))
```

#### 2.3.3 中间层

中间层既充当一个控制器（对环境层而言），也充当上层的一个环境。它必须告诉环境如何转向，因此它会调用 `env.do(·)`。同时，它也会被告知需要前往的位置以及超时限制。因此，它自身也需要实现 `do(·)` 方法。

```
from agents import Environment
import math

class Rob_middle_layer(Environment):
    def __init__(self,env):
        self.env=env
        self.percept = env.initial_percept()
        self.straight_angle = 11 # angle that is close enough to straight ahead
        self.close_threshold = 2 # distance that is close enough to arrived
        self.close_threshold_squared = self.close_threshold**2 # just compute it once

    def initial_percept(self):
        return {}

    def do(self, action):
        """action is {'go_to':target_pos,'timeout':timeout}
        target_pos is (x,y) pair
        timeout is the number of steps to try
        returns {'arrived':True} when arrived is true
               or {'arrived':False} if it reached the timeout
        """
        if 'timeout' in action:
            remaining = action['timeout']
        else:
            remaining = -1  # will never reach 0
        target_pos = action['go_to']
        arrived = self.close_enough(target_pos)
        while not arrived and remaining != 0:
            self.percept = self.env.do({"steer":self.steer(target_pos)})
            remaining -= 1
            arrived = self.close_enough(target_pos)
        return {'arrived':arrived}
```

以下方法根据目标位置相对于机器人朝向的左方或右方，来决定如何转向。

agentMiddle.py — （续）
```
44 def steer(self,target_pos):
45     if self.percept['whisker']:
46         self.display(3,'whisker on', self.percept)
47         return "left"
48     else:
49         return self.head_towards(target_pos)
50 
51 def head_towards(self,target_pos):
52     """ given a target position, return the action that heads
53     towards that position
54     """
55     gx,gy = target_pos
56     rx,ry = self.percept['rob_x_pos'],self.percept['rob_y_pos']
57     goal_dir = math.acos((gx-rx)/math.sqrt((gx-rx)*(gx-rx)
58                          +(gy-ry)*(gy-ry)))*180/math.pi
59     if ry>gy:
60         goal_dir = -goal_dir
61     goal_from_rob = (goal_dir - self.percept['rob_dir']+540)%360-180
62     assert -180 < goal_from_rob <= 180
63     if goal_from_rob > self.straight_angle:
64         return "left"
65     elif goal_from_rob < -self.straight_angle:
66         return "right"
67     else:
68         return "straight"
69 
70 def close_enough(self,target_pos):
71     gx,gy = target_pos
72     rx,ry = self.percept['rob_x_pos'],self.percept['rob_y_pos']
73     return (gx-rx)**2 + (gy-ry)**2 <= self.close_threshold_squared
```

#### 2.3.4 顶层

顶层将中间层视为其环境。请注意，顶层本身也是一个环境，我们通过它来告知需要访问哪些位置。

```
agentTop.py — 顶层
11 from display import Displayable
12 from agentMiddle import Rob_middle_layer
13 from agents import Environment
14 
15 class Rob_top_layer(Environment):
16     def __init__(self, middle, timeout=200, locations = {'mail':(-5,10),
17                 'o103':(50,10), 'o109':(100,10),'storage':(101,51)}
18                 ):
19         """middle is the middle layer
20         timeout is the number of steps the middle layer goes before giving up
21         locations is a loc:pos dictionary
22             where loc is a named location, and pos is an (x,y) position.
23         """
24         self.middle = middle
25         self.timeout = timeout # number of steps before the middle layer should give up
26         self.locations = locations
27 
28     def do(self,plan):
29         """carry out actions.
30         actions is of the form {'visit':list_of_locations}
31         It visits the locations in turn.
32         """
33         to_do = plan['visit']
34         for loc in to_do:
35             position = self.locations[loc]
36             arrived = self.middle.do({'go_to':position,
37                 'timeout':self.timeout})
38             self.display(1,"Arrived at",loc,arrived)
```

#### 2.3.5 绘图

以下代码用于绘制位置、墙壁以及（最终）机器人的移动轨迹。它可以选择在机器人移动时绘制轨迹（默认 `env.plotting = True`），或者不实时绘制（设置 `env.plotting = False`；在这种情况下，可以使用 `pl.plot_run()` 来绘制轨迹）。

```
import matplotlib.pyplot as plt

class Plot_env(Displayable):
    def __init__(self, body,top):
        """sets up the plot
        """
        self.body = body
        self.top = top
        plt.ion()
        plt.axes().set_aspect('equal')
        self.redraw()

    def redraw(self):
        plt.clf()
        for wall in body.env.walls:
            ((x0,y0),(x1,y1)) = wall
            plt.plot([x0,x1],[y0,y1],"-k",linewidth=3)
        for loc in top.locations:
            (x,y) = top.locations[loc]
            plt.plot([x],[y],"k<")
            plt.text(x+1.0,y+0.5,loc) # print the label above and to the right
        plt.plot([body.rob_x],[body.rob_y],"go")
        plt.gca().figure.canvas.draw()
        if self.body.history or self.body.wall_history:
            self.plot_run()

    def plot_run(self):
        """plots the history after the agent has finished.
        This is typically only used if body.plotting==False
        """
        if self.body.history:
            xs,ys = zip(*self.body.history)
            plt.plot(xs,ys,"go")
        if self.body.wall_history:
            wxs,wys = zip(*self.body.wall_history)
            plt.plot(wxs,wys,"ro")
```

以下代码用于在智能体于世界中行动时进行绘图。图2.2展示了 `top.do` 的结果。

```
75 from agentEnv import Rob_body, Rob_env
76
77 env = Rob_env({((20,0),(30,20)), ((70,-5),(70,25))})
78 body = Rob_body(env)
79 middle = Rob_middle_layer(body)
80 top = Rob_top_layer(middle)
81
82 # try:
```## 2.3. 分层控制器

![](img/4876dd46faf0697561fe235299a6bed6_37_0.png)

图 2.3：机器人陷阱

```python
# pl=Plot_env(body,top)
# top.do({'visit':['o109','storage','o109','o103']})
# You can directly control the middle layer:
# middle.do({'go_to':(30,-10), 'timeout':200})
# Can you make it crash?
```

**练习 2.2** 下列代码实现了一个机器人陷阱（图 2.3）。编写一个能够逃离“陷阱”并到达目标的控制器。提示请参见教科书中的练习 2.4。

```python
# Robot Trap for which the current controller cannot escape:
trap_env = Rob_env({((10,-21),(10,0)), ((10,10),(10,31)),
    ((30,-10),(30,0)),
    ((30,10),(30,20)), ((50,-21),(50,31)),
    ((10,-21),(50,-21)),
    ((10,0),(30,0)), ((10,10),(30,10)), ((10,31),(50,31))})
trap_body = Rob_body(trap_env,init_pos=(-1,0,90))
trap_middle = Rob_middle_layer(trap_body)
trap_top = Rob_top_layer(trap_middle,locations={'goal':(71,0)})

# Robot trap exercise:
# pl=Plot_env(trap_body,trap_top)
# trap_top.do({'visit':['goal']})
```

#### 运动目标的绘图

练习 2.5 涉及可以移动的目标。以下代码实现了可由用户（使用鼠标）移动的目标。

```python
import matplotlib.pyplot as plt
from agentTop import Plot_env, body, top

class Plot_follow(Plot_env):
    def __init__(self, body, top, epsilon=2.5):
        """plot the agent in the environment.
        epsilon is the threshold how close someone needs to click to
        select a location.
        """
        Plot_env.__init__(self, body, top)
        self.epsilon = epsilon
        self.canvas = plt.gca().figure.canvas
        self.canvas.mpl_connect('button_press_event', self.on_press)
        self.canvas.mpl_connect('button_release_event', self.on_release)
        self.canvas.mpl_connect('motion_notify_event', self.on_move)
        self.pressloc = None
        self.pressevent = None
        for loc in self.top.locations:
            self.display(2,f"  loc {loc} at {self.top.locations[loc]}")

    def on_press(self, event):
        self.display(2,'v',end="")
        self.display(2,f"Press at ({event.xdata},{event.ydata}")
        for loc in self.top.locations:
            lx,ly = self.top.locations[loc]
            if abs(event.xdata- lx) <= self.epsilon and abs(event.ydata-
                ly) <= self.epsilon :
                self.pressloc = loc
                self.pressevent = event
                self.display(2,"moving",loc)

    def on_release(self, event):
        self.display(2,'^',end="")
        if self.pressloc is not None and event.inaxes == \
            self.pressevent.inaxes:
            self.top.locations[self.pressloc] = (event.xdata, event.ydata)
            self.display(1,f"Placing {self.pressloc} at ({(event.xdata,
                event.ydata)})")
        self.pressloc = None
        self.pressevent = None

    def on_move(self, event):
        if self.pressloc is not None and event.inaxes == \
            self.pressevent.inaxes:
            self.display(2,'-',end="")
            self.top.locations[self.pressloc] = (event.xdata, event.ydata)
            self.redraw()
        else:
            self.display(2,'.',end="")

# try:
# pl=Plot_follow(body,top)
```

**练习 2.3** 修改代码，以允许墙壁也能移动。

# 第 3 章

## 搜索解决方案

### 3.1 表示搜索问题

一个搜索问题包括：

- 一个起始节点
- 一个*邻接*函数，给定一个节点，返回从该节点出发的弧的枚举
- 一个目标规范，即一个布尔函数，接受一个节点并在该节点是目标时返回 true
- 一个（可选的）启发式函数，接受一个节点并返回一个非负实数。启发式函数默认值为零。

对搜索器而言，节点可以是任何事物。如果使用了多路径剪枝，则节点必须是可哈希的。在简单的例子中，它是一个字符串，但在更复杂的例子（后续章节）中，它可以是元组、冻结集或 Python 对象。

在下面的代码中，“raise NotImplementedError()” 是一种方式，表明这是一个抽象方法，需要被重写以定义实际的搜索问题。

```python
# searchProblem.py — representations of search problems

from display import Displayable
import matplotlib.pyplot as plt
import random

class Search_problem(Displayable):
    """A search problem consists of:
    - a start node
    - a neighbors function that gives the neighbors of a node
    - a specification of a goal
    - a (optional) heuristic function.
    The methods must be overridden to define a search problem."""

    def start_node(self):
        """returns start node"""
        raise NotImplementedError("start_node") # abstract method

    def is_goal(self,node):
        """is True if node is a goal"""
        raise NotImplementedError("is_goal") # abstract method

    def neighbors(self,node):
        """returns a list (or enumeration) of the arcs for the neighbors of
            node"""
        raise NotImplementedError("neighbors") # abstract method

    def heuristic(self,n):
        """Gives the heuristic value of node n.
        Returns 0 if not overridden."""
        return 0
```

邻接函数返回一个弧列表。（有向）弧由一个起始节点（from_node）和一个目标节点（to_node）组成。弧是 (from_node, to_node) 这个对，但也可以包含一个非负成本（默认值为 1），并可以被一个动作标记。

```python
class Arc(object):
    """An arc has a from_node and a to_node node and a (non-negative)
        cost"""
    def __init__(self, from_node, to_node, cost=1, action=None):
        self.from_node = from_node
        self.to_node = to_node
        self.action = action
        self.cost = cost
        assert cost >= 0, (f"Cost cannot be negative: {self}, cost={cost}")

    def __repr__(self):
        """string representation of an arc"""
        if self.action:
            return f"{self.from_node} --{self.action}--> {self.to_node}"
        else:
            return f"{self.from_node} --> {self.to_node}"
```

#### 3.1.1 搜索图的显式表示

搜索问题的第一种表示来自一个显式的图（与按需生成的图相对）。

一个**显式图**由以下部分组成：

- 一个节点列表或集合
- 一个弧列表或集合
- 一个起始节点
- 一个目标节点列表或集合
- （可选地）一个字典，将节点映射到该节点的启发式值。

要定义一个搜索问题，我们需要定义起始节点、目标谓词、邻接函数和启发式函数。

```python
class Search_problem_from_explicit_graph(Search_problem):
    """A search problem from an explicit graph.
    """

    def __init__(self, title, nodes, arcs, start=None, goals=set(), hmap={},
                 positions=None, show_costs = True):
        """ A search problem consists of:
        * list or set of nodes
        * list or set of arcs
        * start node
        * list or set of goal nodes
        * hmap: dictionary that maps each node into its heuristic value.
        * positions: dictionary that maps each node into its (x,y) position
        * show_costs is used for show()
        """
        self.title = title
        self.neighs = {}
        self.nodes = nodes
        for node in nodes:
            self.neighs[node]=[]
        self.arcs = arcs
        for arc in arcs:
            self.neighs[arc.from_node].append(arc)
        self.start = start
        self.goals = goals
        self.hmap = hmap
        if positions is None:
            self.positions = {node:(random.random(),random.random()) for
                              node in nodes}
        else:
            self.positions = positions
        self.show_costs = show_costs

    def start_node(self):
        """returns start node"""
        return self.start

    def is_goal(self,node):
        """is True if node is a goal"""
        return node in self.goals

    def neighbors(self,node):
        """returns the neighbors of node (a list of arcs)"""
        return self.neighs[node]

    def heuristic(self,node):
        """Gives the heuristic value of node n.
        Returns 0 if not overridden in the hmap."""
        if node in self.hmap:
            return self.hmap[node]
        else:
            return 0

    def __repr__(self):
        """returns a string representation of the search problem"""
        res=""
        for arc in self.arcs:
            res += f"{arc}. "
        return res
```

#### 搜索图的图形显示

```python
def show(self, fontsize=10, node_color='orange', show_costs = None):
    """Show the graph as a figure
    """
    self.fontsize = fontsize
    if show_costs is not None: # override default definition
        self.show_costs = show_costs
    plt.ion() # interactive
    ax = plt.figure().gca()
    ax.set_axis_off()
    plt.title(self.title, fontsize=fontsize)
    self.show_graph(ax, node_color)

def show_graph(self, ax, node_color='orange'):
    bbox = dict(boxstyle="round4,pad=1.0,rounding_size=0.5",facecolor=node_color)
```## 3.1.2 路径

搜索器将返回从起始节点到目标节点的一条路径。Python 的列表（list）并不适合作为路径的表示方式，因为许多搜索算法会同时考虑多条路径，而这些路径应该共享初始部分。如果使用 Python 列表来实现，我们就需要不断复制列表，当列表很长时，开销会很大。这里采用了一种基于递归数据结构的替代表示方法，它可以共享子部分。一条路径要么是：

- 一个节点（表示长度为 0 的路径），要么
- 一条初始路径和一条弧，其中弧的`from_node`是该初始路径末尾的节点。

在下面的代码中，通过将弧设为`None`（此时路径长度为 0，且`initial`是路径的节点）来区分这两种情况。请注意，我们只使用了 Python 中`yield`用于枚举（第 1.5.4 节）的最基本形式。

```python
130  for arc in self.arcs:
131      self.show_arc(ax, arc)
132  for node in self.nodes:
133          self.show_node(ax, node, node_color = node_color)
134
135  def show_node(self, ax, node, node_color):
136          x,y = self.positions[node]
137          ax.text(x,y,node,bbox=dict(boxstyle="round4,pad=1.0,rounding_size=0.5",
138                                      facecolor=node_color),
139                          ha='center',va='center',
140                          fontsize=self.fontsize)
141
142  def show_arc(self, ax, arc, arc_color='black', node_color='white'):
143          from_pos = self.positions[arc.from_node]
144          to_pos = self.positions[arc.to_node]
145          ax.annotate(arc.to_node, from_pos, xytext=to_pos,
146                          # arrowprops=dict(facecolor='black',
147                          shrink=0.1, width=2),
148                          arrowprops={'arrowstyle':'<-', 'linewidth':2,
149                          'color':arc_color},
150                          bbox=dict(boxstyle="round4,pad=1.0,rounding_size=0.5",
151                                      facecolor=node_color),
152                          ha='center',va='center',
153                          fontsize=self.fontsize)
154          # Add costs to middle of arcs:
155          if self.show_costs:
156                  ax.text((from_pos[0]+to_pos[0])/2, (from_pos[1]+to_pos[1])/2,
157                          arc.cost, bbox=dict(pad=1,fc='w',ec='w'),
158                          ha='center',va='center',fontsize=self.fontsize)
```

3. 求解搜索

searchProblem.py —（续）

```python
class Path(object):
    """A path is either a node or a path followed by an arc"""

    def __init__(self,initial,arc=None):
        """initial is either a node (in which case arc is None) or
        a path (in which case arc is an object of type Arc)"""
        self.initial = initial
        self.arc=arc
        if arc is None:
            self.cost=0
        else:
            self.cost = initial.cost+arc.cost

    def end(self):
        """returns the node at the end of the path"""
        if self.arc is None:
            return self.initial
        else:
            return self.arc.to_node

    def nodes(self):
        """enumerates the nodes for the path.
        This enumerates the nodes in the path from the last elements
        backwards.
        """
        current = self
        while current.arc is not None:
            yield current.arc.to_node
            current = current.initial
        yield current.initial

    def initial_nodes(self):
        """enumerates the nodes for the path before the end node.
        This calls nodes() for the initial part of the path.
        """
        if self.arc is not None:
            yield from self.initial.nodes()

    def __repr__(self):
        """returns a string representation of a path"""
        if self.arc is None:
            return str(self.initial)
        elif self.arc.action:
            return f"{self.initial}\n --{self.arc.action}--> \n                    {self.arc.to_node}"
        else:
            return f"{self.initial} --> {self.arc.to_node}"
```

## 3.1.3 搜索问题示例

第一个搜索问题包含 5 个节点，其中最小代价路径包含多条弧。参见图 3.1。请注意，此示例用于单元测试，因此如果更改此示例，测试（位于 searchGeneric 中）也需要相应更改。

```python
from searchProblem import Arc, Search_problem_from_explicit_graph, Search_problem

problem1 = Search_problem_from_explicit_graph('Problem 1',
    {'A','B','C','D','G'},
    [Arc('A','B',3), Arc('A','C',1), Arc('B','D',1), Arc('B','G',3),
        Arc('C','B',1), Arc('C','D',3), Arc('D','G',1)],
    start = 'A',
    goals = {'G'},
    positions={'A': (0, 1), 'B': (0.5, 0.5), 'C': (0,0.5), 'D': (0.5,0),
        'G': (1,0)}))
```

第二个搜索问题包含 8 个节点，其中许多路径无法通向目标。参见图 3.2。

```python
problem2 = Search_problem_from_explicit_graph('Problem 2',
    {'A','B','C','D','E','G','H','J'},
    [Arc('A','B',1), Arc('B','C',3), Arc('B','D',1), Arc('D','E',3),
        Arc('D','G',1), Arc('A','H',3), Arc('H','J',1)],
    start = 'A',
    goals = {'G'},
    positions={'A': (0, 1), 'B': (0, 3/4), 'C': (0,0), 'D': (1/4,3/4), 'E':
        (1/4,0),
        'G': (2/4,3/4), 'H': (3/4,1), 'J': (3/4,3/4)}))
```

第三个搜索问题是一个不连通的图（不含任何弧），其中起始节点本身就是目标节点。这是一个边界情况，用于确保特殊场景能正常工作。

simp_delivery_graph 是图 3.3 所示的图。这是图 3.3，采用了图 3.1 的启发式值，如 Poole 和 Mackworth [2023] 的图 3.13 所示。

```python
problem3 = Search_problem_from_explicit_graph('Problem 3',
    {'a','b','c','d','e','g','h','j'},
    [],
    start = 'g',
    goals = {'k','g'})
```

```python
simp_delivery_graph = Search_problem_from_explicit_graph("Acyclic Delivery Graph",
    {'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'J'},
    [
        Arc('A', 'B', 2),
        Arc('A', 'C', 3),
        Arc('A', 'D', 4),
        Arc('B', 'E', 2),
        Arc('B', 'F', 3),
        Arc('C', 'J', 7),
        Arc('D', 'H', 4),
        Arc('F', 'D', 2),
        Arc('H', 'G', 3),
        Arc('J', 'G', 4)],
    start = 'A',
    goals = {'G'},
    hmap = {
        'A': 7,
        'B': 5,
        'C': 9,
        'D': 6,
        'E': 3,
        'F': 5,
        'G': 0,
        'H': 3,
        'J': 4,
    },
    positions = {
        'A': (0.4,0.1),
        'B': (0.4,0.4),
        'C': (0.1,0.1),
        'D': (0.7,0.1),
        'E': (0.6,0.7),
        'F': (0.7,0.4),
        'G': (0.7,0.9),
        'H': (0.9,0.6),
        'J': (0.3,0.9)
    }
)
```

cyclic_simp_delivery_graph 是图 3.4 所示的图。这是 [Poole and Mackworth, 2023] 中图 3.10 的图。启发式值与 simp_delivery_graph 相同。

3. 求解搜索

searchExample.py —（续）

```python
cyclic_simp_delivery_graph = Search_problem_from_explicit_graph("Cyclic Delivery Graph",
    {'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'J'},
    [   Arc('A', 'B', 2),
        Arc('A', 'C', 3),
        Arc('A', 'D', 4),
        Arc('B', 'E', 2),
        Arc('B', 'F', 3),
        Arc('C', 'A', 3),
        Arc('C', 'J', 6),
        Arc('D', 'A', 4),
        Arc('D', 'H', 4),
        Arc('F', 'B', 3),
        Arc('F', 'D', 2),
        Arc('G', 'H', 3),
        Arc('G', 'J', 4),
        Arc('H', 'D', 4),
        Arc('H', 'G', 3),
        Arc('J', 'C', 6),
        Arc('J', 'G', 4)],
    start = 'A',
    goals = {'G'},
    hmap = {
        'A': 7,
        'B': 5,
        'C': 9,
        'D': 6,
        'E': 3,
        'F': 5,
        'G': 0,
        'H': 3,
        'J': 4,
    },
    positions = {
        'A': (0.4,0.1),
        'B': (0.4,0.4),
        'C': (0.1,0.1),
        'D': (0.7,0.1),
        'E': (0.6,0.7),
        'F': (0.7,0.4),
        'G': (0.7,0.9),
        'H': (0.9,0.6),
        'J': (0.3,0.9)
    }))
```

下一个问题是图 3.6 所示的树形图，即 Poole 和 Mackworth [2023] 中的图 3.15。

searchExample.py —（续）

```python
tree_graph = Search_problem_from_explicit_graph("Tree Graph",
```

https://aipython.org

版本 0.9.12

2024 年 1 月 18 日# # 树形图

![](img/4876dd46faf0697561fe235299a6bed6_50_0.png)

图 3.5：tree_graph.show(show_costs = False)

```
118 {'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N',
119    'O',
120    'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'AA', 'BB',
121    'CC',
122    'DD', 'EE', 'FF', 'GG', 'HH', 'II', 'JJ', 'KK'},
123 [ Arc('A', 'B', 1),
124    Arc('A', 'C', 1),
125    Arc('B', 'D', 1),
126    Arc('B', 'E', 1),
127    Arc('C', 'F', 1),
128    Arc('C', 'G', 1),
129    Arc('D', 'H', 1),
130    Arc('D', 'I', 1),
131    Arc('E', 'J', 1),
132    Arc('E', 'K', 1),
133    Arc('F', 'L', 1),
134    Arc('H', 'O', 1),
135    Arc('H', 'P', 1),
136    Arc('J', 'Q', 1),
137    Arc('J', 'R', 1),
138    Arc('L', 'S', 1),
139    Arc('L', 'T', 1),
140    Arc('N', 'U', 1),
141    Arc('N', 'V', 1),
142    Arc('O', 'W', 1),
143    Arc('P', 'X', 1),
144    Arc('P', 'Y', 1),
145    Arc('R', 'Z', 1),
146    Arc('R', 'AA', 1),
147    Arc('T', 'BB', 1),
148    Arc('T', 'CC', 1),
149    Arc('V', 'DD', 1),
150    Arc('V', 'EE', 1),
151    Arc('W', 'FF', 1),
152    Arc('X', 'GG', 1),
153    Arc('Y', 'HH', 1),
154    Arc('AA', 'II', 1),
155    Arc('CC', 'JJ', 1),
156    Arc('CC', 'KK', 1)
157   ],
158   start = 'A',
159   goals = {'K', 'M', 'T', 'X', 'Z', 'HH'},
160   positions = {
161     'A': (0.5,0.95),
162     'B': (0.3,0.8),
163     'C': (0.7,0.8),
164     'D': (0.2,0.65),
165     'E': (0.4,0.65),
166     'F': (0.6,0.65),
167     'G': (0.8,0.65),
168     'H': (0.2,0.5),
169     'I': (0.3,0.5),
170     'J': (0.4,0.5),
171     'K': (0.5,0.5),
172     'L': (0.6,0.5),
173     'M': (0.7,0.5),
174     'N': (0.8,0.5),
175     'O': (0.1,0.35),
176     'P': (0.2,0.35),
177     'Q': (0.3,0.35),
178     'R': (0.4,0.35),
179     'S': (0.5,0.35),
180     'T': (0.6,0.35),
181     'U': (0.7,0.35),
182     'V': (0.8,0.35),
183     'W': (0.1,0.2),
184     'X': (0.2,0.2),
185     'Y': (0.3,0.2),
186     'Z': (0.4,0.2),
187     'AA': (0.5,0.2),
188     'BB': (0.6,0.2),
189     'CC': (0.7,0.2),
190     'DD': (0.8,0.2),
191     'EE': (0.9,0.2),
192     'FF': (0.1,0.05),
193     'GG': (0.2,0.05),
194     'HH': (0.3,0.05),
195     'II': (0.5,0.05),
196     'JJ': (0.7,0.05),
197     'KK': (0.8,0.05)
198     },
199   show_costs = False
200   )

# tree_graph.show(show_costs = False)
```

## 3. 寻找解决方案

> 要运行搜索演示，请在文件夹 “aipython” 中，使用例如 `ipython -i searchGeneric.py` 的命令加载 “searchGeneric.py”，然后将该文件底部的示例查询复制并粘贴到命令行中。

### 3.2 通用搜索器及其变体

#### 3.2.1 搜索器

一个问题的搜索器可以被反复询问以获取下一条路径。要解决问题，你可以为该问题构造一个搜索器对象，然后反复使用 `search` 方法请求下一条路径。如果没有更多路径，将返回 `None`。

```
from display import Displayable

class Searcher(Displayable):
    """returns a searcher for a problem.
    Paths can be found by repeatedly calling search().
    This does depth-first search unless overridden
    """
    def __init__(self, problem):
        """creates a searcher from a problem
        """
        self.problem = problem
        self.initialize_frontier()
        self.num_expanded = 0
        self.add_to_frontier(Path(problem.start_node()))
        super().__init__()
    
    def initialize_frontier(self):
        self.frontier = []
    
    def empty_frontier(self):
        return self.frontier == []
    
    def add_to_frontier(self,path):
        self.frontier.append(path)
    
    def search(self):
        """returns (next) path from the problem's start node
        to a goal node.
        Returns None if no path exists.
        """
        while not self.empty_frontier():
            self.path = self.frontier.pop()
            self.num_expanded += 1
            if self.problem.is_goal(self.path.end()): # solution found
                self.solution = self.path # store the solution found
                self.display(1, f"Solution: {self.path} (cost: {self.path.cost})\n",
                    self.num_expanded, "paths have been expanded and",
                    len(self.frontier), "paths remain in the frontier")
                return self.path
            else:
                self.display(4,f"Expanding: {self.path} (cost: {self.path.cost})")
                neighs = self.problem.neighbors(self.path.end())
                self.display(2,f"Expanding: {self.path} with neighbors {neighs}")
                for arc in reversed(list(neighs)):
                    self.add_to_frontier(Path(self.path,arc))
                self.display(3, f"New frontier: {[p.end() for p in self.frontier]}")
            
        self.display(0,"No (more) solutions. Total of",
                     self.num_expanded,"paths expanded.")
```

请注意，这里反转了邻居节点列表，以便以直观的方式实现深度优先搜索（首先扩展第一个邻居）。调用 *list* 是考虑到邻居节点可能是生成的（而不在列表中）。对于其他方法，可能不需要反转邻居列表。可以移除对 *reversed* 和 *list* 的调用，算法仍然会实现深度优先搜索。

要使用深度优先搜索为 `problem1` 和 `simp_delivery_graph` 寻找多条路径，请将以下内容复制并粘贴到 Python 的读取-执行-打印循环中；持续寻找下一个解，直到没有更多解为止：

![](img/4876dd46faf0697561fe235299a6bed6_54_0.png)

```
python
# 对 problem1 进行深度优先搜索；执行以下操作：
# searcher1 = Searcher(searchExample.problem1)
# searcher1.search() # 寻找第一个解
# searcher1.search() # 寻找下一个解（重复直到没有解）
# searcher_sdg = Searcher(searchExample.simp_delivery_graph)
# searcher_sdg.search() # 寻找第一个或下一个解
```

**练习 3.1** 实现广度优先搜索。只需要修改 *add_to_frontier* 和/或 *pop* 方法来实现一个先进先出队列。

#### 3.2.2 用于跟踪搜索的图形用户界面

此图形用户界面实现了 AISpace.org 搜索应用的大部分功能。
图 3.6 显示了用于逐步执行各种算法的 GUI。这里路径 $A \rightarrow B$ 正在被扩展，其邻居节点为 $E$ 和 $F$。搜索队列中其他路径末端的节点是 $C$ 和 $D$。因此，搜索队列包含指向 $C$ 和 $D$ 的路径，之前还包含 $A \rightarrow B$，现在将包含 $A \rightarrow B \rightarrow E$ 和 $A \rightarrow B \rightarrow F$。
`SearcherGUI` 接受一个搜索类和一个问题，并在调用 `go()` 后允许用户探索搜索空间。一个 GUI 只能用于一次搜索；在搜索结束时，循环终止，按钮将不再起作用。

这是通过重新定义 `display` 方法实现的。搜索算法本身不需要修改。如果你修改了它们（或创建了自己的算法），只需注意在 `display` 方法中使用适当的编号参数。`display` 的第一个参数具有以下含义：

1.  找到了一个解。
2.  在 GUI 的“步骤”中显示的内容；这里假定显示的是路径、路径末端的邻居节点，以及搜索队列中其他路径末端的节点。
3.  （在“精细步骤”中显示，但在“步骤”中不显示）搜索队列和被选中的路径。
4.  （在“精细步骤”中显示，但在“步骤”中不显示）搜索队列。

查看 Python 控制台也很有用，因为显示信息会打印在那里。

```
import matplotlib.pyplot as plt
from matplotlib.widgets import Button
import time

class SearcherGUI(object):
    def __init__(self, SearchClass, problem, fontsize=10,
                 colors = {'selected':'red', 'neighbors':'blue',
                           'frontier':'green', 'goal':'yellow'}):
        self.problem = problem
        self.searcher = SearchClass(problem)
        self.problem.fontsize = fontsize
        self.colors = colors
        #self.go()

    def go(self):
        fig, self.ax = plt.subplots()
        plt.ion()  # 交互模式
        self.ax.set_axis_off()
        plt.subplots_adjust(bottom=0.15)
        step_butt = Button(plt.axes([0.05,0.02,0.15,0.05]), "step")
        step_butt.on_clicked(self.step)
        fine_butt = Button(plt.axes([0.25,0.02,0.15,0.05]), "fine step")
        fine_butt.on_clicked(self.finestep)
        auto_butt = Button(plt.axes([0.45,0.02,0.15,0.05]), "auto search")
        auto_butt.on_clicked(self.auto)
        quit_butt = Button(plt.axes([0.65,0.02,0.15,0.05]), "quit")
        quit_butt.on_clicked(self.quit)
        self.ax.text(0.85,0, '\n'.join(self.colors[a]+": "+a for a in
            self.colors))
        self.problem.show_graph(self.ax, node_color='white')
```

## 3.2. 通用搜索器及其变体

```python
39         self.problem.show_node(self.ax, self.problem.start,
40             self.colors['frontier'])
41         for node in self.problem.nodes:
42             if self.problem.is_goal(node):
43                 self.problem.show_node(self.ax, node,self.colors['goal'])
44         plt.show()
45         self.click = 7 # bigger than any display!
46         #while self.click == 0:
47         #    plt.pause(0.1)
48         self.searcher.display = self.display
49         try:
50             while self.searcher.frontier:
51                 path = self.searcher.search()
52         except ExitToPython:
53             print("Exited")
54         else:
55             print("No more solutions")
56
57     def display(self, level,*args,**nargs):
58         if level <= self.click: #step
59             print(*args, **nargs)
60             self.ax.set_title(f"Expanding:
61                 {self.searcher.path}",fontsize=self.problem.fontsize)
62             if level == 1:
63                 self.show_frontier(self.colors['frontier'])
64                 self.show_path(self.colors['selected'])
65                 self.ax.set_title(f"Solution Found:
66                     {self.searcher.path}",fontsize=self.problem.fontsize)
67             elif level == 2: # what should be shown if a node is in all
68                 three?
69                 self.show_frontier(self.colors['frontier'])
70                 self.show_path(self.colors['selected'])
71                 self.show_neighbors(self.colors['neighbors'])
72             elif level == 3:
73                 self.show_frontier(self.colors['frontier'])
74                 self.show_path(self.colors['selected'])
75             elif level == 4:
76                 self.show_frontier(self.colors['frontier'])
77
78
79         # wait for a button click
80         self.click = 0
81         plt.draw()
82         while self.click == 0:
83             plt.pause(0.1)
84         # undo coloring:
85         self.ax.set_title("")
86         self.show_frontier('white')
87         self.show_neighbors('white')
88         path_show = self.searcher.path
```

```python
while path_show.arc:
    self.problem.show_arc(self.ax, path_show.arc, 'black')
    self.problem.show_node(self.ax, path_show.end(), 'white')
    path_show = path_show.initial
self.problem.show_node(self.ax, path_show.end(), 'white')
if self.problem.is_goal(self.searcher.path.end()):
    self.problem.show_node(self.ax, self.searcher.path.end(), self.colors['goal'])
plt.draw()
```

```python
def show_frontier(self, color):
    for path in self.searcher.frontier:
        self.problem.show_node(self.ax, path.end(), color)

def show_path(self, color):
    """color selected path"""
    path_show = self.searcher.path
    while path_show.arc:
        self.problem.show_arc(self.ax, path_show.arc, color)
        self.problem.show_node(self.ax, path_show.end(), color)
        path_show = path_show.initial
    self.problem.show_node(self.ax, path_show.end(), color)

def show_neighbors(self, color):
    for neigh in self.problem.neighbors(self.searcher.path.end()):
        self.problem.show_node(self.ax, neigh.to_node, color)

def auto(self, event):
    self.click = 1
def step(self, event):
    self.click = 2
def finestep(self, event):
    self.click = 3
def quit(self, event):
    quit()
```

```python
class ExitToPython(Exception):
    pass
```

```python
from searchGeneric import Searcher, AStarSearcher
from searchMPP import SearcherMPP
import searchExample
from searchBranchAndBound import DF_branch_and_bound

# to demonstrate depth-first search:
# sdfs = SearcherGUI(Searcher, searchExample.tree_graph); sdfs.go()

# delivery graph examples:
# sh = SearcherGUI(Searcher, searchExample.simp_delivery_graph); sh.go()
# sha = SearcherGUI(AStarSearcher, searchExample.simp_delivery_graph);
# sha.go()
# shac = SearcherGUI(AStarSearcher,
#     searchExample.cyclic_simp_delivery_graph); shac.go()
# shm = SearcherGUI(SearcherMPP,
#     searchExample.cyclic_simp_delivery_graph); shm.go()
# shb = SearcherGUI(DF_branch_and_bound,
#     searchExample.simp_delivery_graph); shb.go()

# The following is AI:FCA figure 3.15, and is useful to show branch&bound:
# shbt = SearcherGUI(DF_branch_and_bound, searchExample.tree_graph);
# shbt.go()
```

#### 3.2.3 作为优先队列的前沿

在许多搜索算法中，例如 *A* 和其他最佳优先搜索器，前沿被实现为优先队列。以下代码使用了 Python 内置的优先队列实现 `heapq`。

遵循 Python 文档 `https://docs.python.org/3/library/heapq.html` 的指引，前沿是一个三元组列表。每个三元组的第一个元素是要最小化的值。第二个元素是一个唯一索引，指定元素添加到队列的顺序，第三个元素是队列中的路径。使用唯一索引确保优先队列实现不会比较路径；一条路径是否小于另一条是未定义的。它也让我们能够控制当最小化的值没有给出唯一的下一条路径时，执行何种搜索（例如，深度优先或广度优先）。

变量 `frontier_index` 是已创建的前沿元素总数。除了用作唯一索引外，它对统计也很有用，特别是结合前沿的当前大小。

```
____________searchGeneric.py --- (续) ____________
import heapq   # part of the Python standard library
from searchProblem import Path

class FrontierPQ(object):
    """A frontier consists of a priority queue (heap), frontierpq, of
        (value, index, path) triples, where
        * value is the value we want to minimize (e.g., path cost + h).
        * index is a unique index for each element
        * path is the path on the queue
        Note that the priority queue always returns the smallest element.
    """

    def __init__(self):
        """constructs the frontier, initially an empty priority queue
        """
        self.frontier_index = 0 # the number of items added to the frontier
        self.frontierpq = [] # the frontier priority queue

    def empty(self):
        """is True if the priority queue is empty"""
        return self.frontierpq == []

    def add(self, path, value):
        """add a path to the priority queue
        value is the value to be minimized"""
        self.frontier_index += 1 # get a new unique index
        heapq.heappush(self.frontierpq,(value, -self.frontier_index, path))

    def pop(self):
        """returns and removes the path of the frontier with minimum value.
        """
        (_,_,path) = heapq.heappop(self.frontierpq)
        return path
```

以下方法用于查找和打印关于前沿的信息。

```python
def count(self,val):
    """returns the number of elements of the frontier with value=val"""
    return sum(1 for e in self.frontierpq if e[0]==val)

def __repr__(self):
    """string representation of the frontier"""
    return str([(n,c,str(p)) for (n,c,p) in self.frontierpq])

def __len__(self):
    """length of the frontier"""
    return len(self.frontierpq)

def __iter__(self):
    """iterate through the paths in the frontier"""
    for (_,_,path) in self.frontierpq:
        yield path
```

#### 3.2.4 A* 搜索

对于 A* 搜索，前沿使用 FrontierPQ 类实现。

```python
class AStarSearcher(Searcher):
    """returns a searcher for a problem.
    Paths can be found by repeatedly calling search().
    """
    def __init__(self, problem):
        super().__init__(problem)

    def initialize_frontier(self):
        self.frontier = FrontierPQ()

    def empty_frontier(self):
        return self.frontier.empty()

    def add_to_frontier(self,path):
        """add path to the frontier with the appropriate cost"""
        value = path.cost+self.problem.heuristic(path.end())
        self.frontier.add(path, value)
```

代码应始终经过测试。以下提供了一个简单的 **单元测试**，使用 problem1 作为默认问题。

```python
import searchExample

def test(SearchClass, problem=searchExample.problem1,
    solutions=[['G','D','B','C','A']] ):
    """Unit test for aipython searching algorithms.
    SearchClass is a class that takes a problem and implements search()
    problem is a search problem
    solutions is a list of optimal solutions
    """
    print("Testing problem 1:")
    schr1 = SearchClass(problem)
    path1 = schr1.search()
    print("Path found:",path1)
    assert path1 is not None, "No path is found in problem1"
    assert list(path1.nodes()) in solutions, "Shortest path not found in problem1"
    print("Passed unit test")

if __name__ == "__main__":
    #test(Searcher)   # what needs to be changed to make this succeed?
    test(AStarSearcher)
```

```python
# example queries:
# searcher1 = Searcher(searchExample.simp_delivery_graph) # DFS
# searcher1.search() # find first path
# searcher1.search() # find next path
# searcher2 = AStarSearcher(searchExample.simp_delivery_graph) # A*
# searcher2.search() # find first path
# searcher2.search() # find next path
# searcher3 = Searcher(searchExample.cyclic_simp_delivery_graph) # DFS
# searcher3.search() # find first path with DFS. What do you expect to
# happen?
# searcher4 = AStarSearcher(searchExample.cyclic_simp_delivery_graph) # A*
# searcher4.search() # find first path
```

#### 3.2.5 多路径剪枝

要运行多路径剪枝演示程序，请在文件夹 "aipython" 中，使用例如 `ipython -i searchMPP.py` 的方式加载 "searchMPP.py"，并复制粘贴该文件底部的示例查询。

以下代码实现了带多路径剪枝的A*算法。它重写了 `Searcher` 中的 `search()` 方法。

```python
from searchGeneric import AStarSearcher
from searchProblem import Path

class SearcherMPP(AStarSearcher):
    """returns a searcher for a problem.
    Paths can be found by repeatedly calling search().
    """
    def __init__(self, problem):
        super().__init__(problem)
        self.explored = set()

    def search(self):
        """returns next path from an element of problem's start nodes
        to a goal node.
        Returns None if no path exists.
        """
        while not self.empty_frontier():
            self.path = self.frontier.pop()
            if self.path.end() not in self.explored:
                self.explored.add(self.path.end())
                self.num_expanded += 1
                if self.problem.is_goal(self.path.end()):
                    self.solution = self.path # store the solution found
                    self.display(1, f"Solution: {self.path} (cost: {self.path.cost})\n",
                            self.num_expanded, "paths have been expanded and",
                            len(self.frontier), "paths remain in the frontier")
                    return self.path
            else:
                self.display(4,f"Expanding: {self.path} (cost: {self.path.cost})")
                neighs = self.problem.neighbors(self.path.end())
                self.display(2,f"Expanding: {self.path} with neighbors {neighs}")
                for arc in neighs:
                    self.add_to_frontier(Path(self.path,arc))
                self.display(3, f"New frontier: {[p.end() for p in self.frontier]}")
        self.display(0,"No (more) solutions. Total of", self.num_expanded,"paths expanded.")

from searchGeneric import test
if __name__ == "__main__":
    test(SearcherMPP)

import searchExample
# searcherMPPcdp = SearcherMPP(searchExample.cyclic_simp_delivery_graph)
# searcherMPPcdp.search() # find first path
```

#### 练习 3.4

Chris 对 `searchGeneric.py` 中 `FrontierPQ` 的 `add` 方法里，添加到堆的元组的第二个元素中为何有一个减号（“-”）感到非常困惑。

Sam 建议用下面的例子来说明这个减号的重要性。考虑一个无限的整数网格，其中状态是一对整数，起点是 (0,0)，终点是 (10,10)。(i,j) 的邻居是 (i+1,j) 和 (i,j+1)。考虑启发式函数 `h((i,j)) = |10−i| + |10−j|`。Sam 建议你比较使用减号和不使用减号时分别扩展了多少条路径。`searchGrid` 是 Sam 的图形的一种表示。如果某些操作耗时过长，你可能需要考虑改变大小。

```python
# searchGrid.py — A grid problem to demonstrate A*
from searchProblem import Search_problem, Arc

class GridProblem(Search_problem):
    """a node is a pair (x,y)"""
    def __init__(self, size=10):
        self.size = size

    def start_node(self):
        """returns the start node"""
        return (0,0)

    def is_goal(self,node):
        """returns True when node is a goal node"""
        return node == (self.size,self.size)

    def neighbors(self,node):
        """returns a list of the neighbors of node"""
        (x,y) = node
        return [Arc(node,(x+1,y)), Arc(node,(x,y+1))]

    def heuristic(self,node):
        (x,y) = node
        return abs(x-self.size)+abs(y-self.size)

class GridProblemNH(GridProblem):
    """Grid problem with a heuristic of 0"""
    def heuristic(self,node):
        return 0

from searchGeneric import Searcher, AStarSearcher
from searchMPP import SearcherMPP
from searchBranchAndBound import DF_branch_and_bound

def testGrid(size = 10):
    print("\nWith MPP")
    gridsearchermpp = SearcherMPP(GridProblem(size))
    print(gridsearchermpp.search())
    print("\nWithout MPP")
    gridsearchera = AStarSearcher(GridProblem(size))
    print(gridsearchera.search())
    print("\nWith MPP and a heuristic = 0 (Dijkstra's algorithm)")
    gridsearchermppnh = SearcherMPP(GridProblemNH(size))
    print(gridsearchermppnh.search())
```

向 Chris 解释这个减号的作用以及它为何存在。为你的主张提供证据。在你的解释中，参考其他搜索策略可能会有所帮助。作为解释的一部分，请说明 Sam 的例子有何特殊之处。

### 3.3 分支定界搜索

要运行演示程序，请在文件夹 "aipython" 中，加载 "searchBranchAndBound.py"，并复制粘贴该文件底部的示例查询。

深度优先搜索方法不需要优先队列，可以使用列表作为栈。在这个分支定界搜索的实现中，我们调用 `search` 来寻找一个代价小于界限的最优解。它使用深度优先搜索来找到一条通向目标的路径，该路径扩展的代价小于界限。一旦找到一条通向目标的路径，该路径就被记录为 `best_path`，界限被降低，然后搜索继续进行。

```python
from searchProblem import Path
from searchGeneric import Searcher
from display import Displayable

class DF_branch_and_bound(Searcher):
    """returns a branch and bound searcher for a problem.
    An optimal path with cost less than bound can be found by calling
        search()
    """
    def __init__(self, problem, bound=float("inf")):
        """creates a searcher than can be used with search() to find an
            optimal path.
        bound gives the initial bound. By default this is infinite -
        meaning there
        is no initial pruning due to depth bound
        """
        super().__init__(problem)
        self.best_path = None
        self.bound = bound

    def search(self):
        """returns an optimal solution to a problem with cost less than
            bound.
        returns None if there is no solution with cost less than bound."""
        self.frontier = [Path(self.problem.start_node())]
        self.num_expanded = 0
        while self.frontier:
            self.path = self.frontier.pop()
            if self.path.cost+self.problem.heuristic(self.path.end()) <
                self.bound:
                # if self.path.end() not in self.path.initial_nodes(): # for
                #     cycle pruning
                self.display(2,"Expanding:",self.path,"cost:",self.path.cost)
                self.num_expanded += 1
                if self.problem.is_goal(self.path.end()):
                    self.best_path = self.path
                    self.bound = self.path.cost
                    self.display(1,"New best path:",self.path,"
                        cost:",self.path.cost)
                else:
                    neighs = self.problem.neighbors(self.path.end())
                    self.display(4,"Neighbors are", neighs)
                    for arc in reversed(list(neighs)):
                        self.add_to_frontier(Path(self.path, arc))
                    self.display(3, f"New frontier: {[p.end() for p in
                        self.frontier]}")
        self.path = self.best_path
```

## 3. 寻找解决方案

```python
self.solution = self.best_path
self.display(1, f"Optimal solution is {self.best_path}." if
    self.best_path
    else "No solution found.",
    f"Number of paths expanded: {self.num_expanded}.")
return self.best_path
```

请注意，这段代码使用了 `reversed`，以便按照人们可能期望的从左到右的顺序扩展节点的邻居。它这样做是因为 `pop()` 会移除列表最右边的元素。调用 `list` 是因为 `reversed` 只对列表和元组有效，但邻居可以是生成器。

以下是一个单元测试和一些查询：

```python
from searchGeneric import test
if __name__ == "__main__":
    test(DF_branch_and_bound)

# Example queries:
import searchExample
# searcherb1 = DF_branch_and_bound(searchExample.simp_delivery_graph)
# searcherb1.search()    # find optimal path
# searcherb2 = DF_branch_and_bound(searchExample.cyclic_simp_delivery_graph, bound=100)
# searcherb2.search()    # find optimal path
```

**练习 3.6** 在上面的代码中，对于 `searcherb2`，如果 bound 更小，比如 10，会发生什么？如果 bound 更大，比如 1000 呢？

**练习 3.7** 使用递归实现一个分支定界搜索。提示：你不需要一个显式的边界，但可以对子节点进行递归调用。

**练习 3.8** 在分支定界搜索找到一个解之后，Sam 再次运行搜索，并注意到一个不同的计数。Sam 假设这个计数与 A* 搜索会使用的节点数量（无论是扩展还是添加到边界）有关。或者 Sam 认为，当 bound 略高于最优路径情况时的节点计数可能与 A* 的工作方式有关。这些计数之间是否存在关系？是否存在不同的计数方式使它们相关？尝试找到最具体的正确陈述，并解释其原因。

为了验证这个假设，Sam 编写了以下代码，但不确定它是否有帮助：

```python
from searchGeneric import Searcher, AStarSearcher
from searchBranchAndBound import DF_branch_and_bound
from searchMPP import SearcherMPP

DF_branch_and_bound.max_display_level = 1
Searcher.max_display_level = 1
```

## 3.3. 分支定界搜索

```python
17
18 def run(problem,name):
19     print("\n\n********",name)
20
21     print("\nA*:")
22     asearcher = AStarSearcher(problem)
23     print("Path found:",asearcher.search()," cost=",asearcher.solution.cost)
24     print("there are",asearcher.frontier.count(asearcher.solution.cost),
25           "elements remaining on the queue with f-value=",asearcher.solution.cost)
26
27     print("\nA* with MPP:")
28     msearcher = SearcherMPP(problem)
29     print("Path found:",msearcher.search()," cost=",msearcher.solution.cost)
30     print("there are",msearcher.frontier.count(msearcher.solution.cost),
31           "elements remaining on the queue with f-value=",msearcher.solution.cost)
32
33     bound = asearcher.solution.cost+0.01
34     print("\nBranch and bound (with too-good initial bound of", bound,")")
35     tbb = DF_branch_and_bound(problem,bound) # cheating!!!!
36     print("Path found:",tbb.search()," cost=",tbb.solution.cost)
37     print("Rerunning B&B")
38     print("Path found:",tbb.search())
39
40     bbound = asearcher.solution.cost*2+10
41     print("\nBranch and bound (with not-very-good initial bound of", bbound, ")")
42     tbb2 = DF_branch_and_bound(problem,bbound)
43     print("Path found:",tbb2.search()," cost=",tbb2.solution.cost)
44     print("Rerunning B&B")
45     print("Path found:",tbb2.search())
46
47     print("\nDepth-first search: (Use ^C if it goes on forever)")
48     tsearcher = Searcher(problem)
49     print("Path found:",tsearcher.search()," cost=",tsearcher.solution.cost)
50
51
52 import searchExample
53 from searchTest import run
54 if __name__ == "__main__":
55     run(searchExample.problem1,"Problem 1")
56 #     run(searchExample.simp_delivery_graph,"Acyclic Delivery")
57 #     run(searchExample.cyclic_simp_delivery_graph,"Cyclic Delivery")
58 # also test some graphs with cycles, and some with multiple least-cost paths
```

## 第 4 章

## 约束推理

### 4.1 约束满足问题

#### 4.1.1 变量

一个变量由一个名称、一个定义域和一个可选的 (x,y) 位置（用于显示）组成。变量的定义域是一个列表或元组，因为顺序在约束表示中很重要。

```python
# variable.py — Representations of a variable in CSPs and probabilistic models

11 import random
12
13 class Variable(object):
14     """A random variable.
15
16     name (string) - name of the variable
17     domain (list) - a list of the values for the variable.
18     Variables are ordered according to their name.
19     """
20
21     def __init__(self, name, domain, position=None):
22         """Variable
23         name a string
24         domain a list of printable values
25         position of form (x,y)
26         """
27         self.name = name # string
28         self.domain = domain # list of values
29         self.position = position if position else (random.random(),
30             random.random())
31         self.size = len(domain)
32
33     def __str__(self):
```

```python
32 │        return self.name
33 │
34 │    def __repr__(self):
35 │        return self.name # f"Variable({self.name})"
```

#### 4.1.2 约束

一个约束包含：

-   一个变量的元组（或列表），称为作用域。
-   一个条件，一个布尔函数，其参数数量与作用域中的变量数量相同。该条件必须有一个 `__name__` 属性，该属性给出函数的可打印名称；内置函数和使用 `def` 定义的函数具有此属性；对于其他函数，你可能需要定义此属性。
-   一个可选的名称
-   一个可选的 (x,y) 位置

```python
11 from variable import Variable
12
13 # for showing csps:
14 import matplotlib.pyplot as plt
15 import matplotlib.lines as lines
16
17 class Constraint(object):
18     """A Constraint consists of
19        * scope: a tuple of variables
20        * condition: a Boolean function that can applied to a tuple of values
21            for variables in scope
22        * string: a string for printing the constraints. All of the strings
23            must be unique.
24        for the variables
25        """
26     def __init__(self, scope, condition, string=None, position=None):
27         self.scope = scope
28         self.condition = condition
29         if string is None:
30             self.string = f"{self.condition.__name__}({self.scope})"
31         else:
32             self.string = string
33         self.position = position
34
35     def __repr__(self):
36         return self.string
```

一个**赋值**是一个*变量:值*字典。

如果 *con* 是一个约束，*con.holds(assignment)* 根据该赋值下条件是否为真返回 True 或 False。赋值 *assignment* 必须为约束 *con* 作用域中的每个变量赋值（也可以为其他变量赋值）；如果 *con* 作用域中的所有变量在赋值中都未被赋值，*con.holds* 会给出错误。它忽略 *assignment* 中不在约束作用域内的变量。

在 Python 中，`*` 符号用于解包元组。例如，`F(*(1,2,3))` 等同于 `F(1,2,3)`。因此，如果 `t` 的值为 `(1,2,3)`，那么 `F(*t)` 等同于 `F(1,2,3)`。

```python
def can_evaluate(self, assignment):
    """
    assignment is a variable:value dictionary
    returns True if the constraint can be evaluated given assignment
    """
    return all(v in assignment for v in self.scope)

def holds(self, assignment):
    """returns the value of Constraint con evaluated in assignment.
    
    precondition: all variables are assigned in assignment, ie
        self.can_evaluate(assignment) is true
    """
    return self.condition(*tuple(assignment[v] for v in self.scope))
```

#### 4.1.3 约束满足问题

一个约束满足问题（CSP）需要：

-   *variables*：一个变量列表或集合
-   *constraints*：一个约束集合或列表。

其他属性从这些推断得出：

-   *var_to_const* 是一个从变量到约束集合的映射，使得 *var_to_const[var]* 是包含 *var* 在作用域中的约束集合。

```python
class CSP(object):
    """A CSP consists of
    * a title (a string)
    * variables, a set of variables
    * constraints, a list of constraints
    * var_to_const, a variable to set of constraints dictionary
    """
```

def __init__(self, title, variables, constraints):
    """title是一个字符串
    variables是变量的集合
    constraints是约束的列表
    """
    self.title = title
    self.variables = variables
    self.constraints = constraints
    self.var_to_const = {var:set() for var in self.variables}
    for con in constraints:
        for var in con.scope:
            self.var_to_const[var].add(con)

def __str__(self):
    """CSP的字符串表示"""
    return str(self.title)

def __repr__(self):
    """CSP的更详细字符串表示"""
    return f"CSP({self.title}, {self.variables}, {[str(c) for c in self.constraints]})"

csp.consistent(assignment) 在赋值与csp中每个约束都一致时返回 true（即，所有可被评估的约束都评估为true）。注意，这是针对每个约束的局部一致性；它并不意味着该CSP是全局一致的或一定有解。

def consistent(self,assignment):
    """assignment是一个变量:值的字典
    如果所有可被评估的约束在给定赋值下
                都评估为True，则返回True。
    """
    return all(con.holds(assignment)
               for con in self.constraints
               if con.can_evaluate(assignment))

show方法使用matplotlib显示约束网络的图形结构。如果未指定节点位置，每次运行会给出不同的位置；如果你不喜欢该图，可以再试一次。

def show(self, linewidth=3, showDomains=False, showAutoAC = False):
    self.linewidth = linewidth
    self.picked = None
    plt.ion()  # 交互模式
    self.arcs = {} # 弧: (约束,变量)字典
    self.thelines = {} # (约束,变量):弧字典
    self.nodes = {} # 节点:变量字典
    self.fig, self.ax= plt.subplots(1, 1)
    self.ax.set_axis_off()

## 4.1. 约束满足问题

for var in self.variables:
    if var.position is None:
        var.position = (random.random(), random.random())
self.showAutoAC = showAutoAC # 用于一致性图形用户界面
self.autoAC = False
domains = {var:var.domain for var in self.variables} if showDomains
    else {}
self.draw_graph(domains=domains)

def draw_graph(self, domains={}, to_do = {}, title=None, fontsize=10):
    self.ax.clear()
    self.ax.set_axis_off()
    if title:
        plt.title(title, fontsize=fontsize)
    else:
        plt.title(self.title, fontsize=fontsize)
    var_bbox = dict(boxstyle="round4,pad=1.0,rounding_size=0.5")
    con_bbox = dict(boxstyle="square,pad=1.0",color="green")
    self.autoACtext = plt.text(0,0,"Auto AC" if self.showAutoAC else "",
                                bbox={'boxstyle':'square','color':'yellow'},
                                picker=True, fontsize=fontsize)
    for con in self.constraints:
        if con.position is None:
            con.position = tuple(sum(var.position[i] for var in con.scope)/len(con.scope)
                                  for i in range(2))
        cx,cy = con.position
        bbox = dict(boxstyle="square,pad=1.0",color="green")
        for var in con.scope:
            vx,vy = var.position
            if (var,con) in to_do:
                color = 'blue'
            else:
                color = 'limegreen'
            line = lines.Line2D([cx,vx], [cy,vy], axes=self.ax,
                            color=color,
                            picker=True, pickradius=10,
                            linewidth=self.linewidth)
            self.arcs[line]= (var,con)
            self.thelines[(var,con)] = line
            self.ax.add_line(line)
    plt.text(cx,cy,con.string,
              bbox=con_bbox,
              ha='center',va='center', fontsize=fontsize)
    for var in self.variables:
        x,y = var.position
        if domains:
            node_label = f"{var.name}\n{domains[var]}"
        else:
            node_label = var.name

node = plt.text(x, y, node_label, bbox=var_bbox, ha='center',
              va='center',
              picker=True, fontsize=fontsize)
self.nodes[node] = var
self.fig.canvas.mpl_connect('pick_event', self.pick_handler)

def pick_handler(self,event):
    mouseevent = event.mouseevent
    self.last_artist = artist = event.artist
    #print('***picker handler:',artist, 'mouseevent:', mouseevent)
    if artist in self.arcs:
        #print('### selected arc',self.arcs[artist])
        self.picked = self.arcs[artist]
    elif artist in self.nodes:
        #print('### selected node',self.nodes[artist])
        self.picked = self.nodes[artist]
    elif artist==self.autoACtext:
        self.autoAC = True
        #print("*** autoAC")
    else:
        print("### unknown click")

#### 4.1.4 示例

在下面的代码中，ne_ 在给定一个数字时，返回一个函数，该函数在其参数不等于该数字时为真。例如，如果 f = ne_(3)，那么 f(2) 为 True，而 f(3) 为 False。也就是说，ne_(x)(y) 在 x ≠ y 时为真。允许一个多参数函数一次使用其一个参数的做法被称为**柯里化**，以逻辑学家 Haskell Curry 的名字命名。在约束中用作条件的函数需要命名（以便可以打印出来）。

from cspProblem import Variable, CSP, Constraint
from operator import lt,ne,eq,gt

def ne_(val):
    """不等于某个值"""
    # nev = lambda x: x != val # 替代定义
    # nev = partial(neq,val) # 另一个替代定义
    def nev(x):
        return val != x
    nev.__name__ = f"{val} != " # 函数的名称
    return nev

类似地，is_(x)(y) 在 x = y 时为真。

def is_(val):
    """是某个值"""
    # isv = lambda x: x == val # 替代定义

# csp1

![](img/4876dd46faf0697561fe235299a6bed6_74_0.png)

图 4.1：csp1.show()

# isv = partial(eq,val)  # 另一个替代定义
def isv(x):
    return val == x
isv.__name__ = f"{val} == "
return isv

CSP，*csp0* 拥有变量 *X*、*Y* 和 *Z*，每个变量的取值范围都是 {1,2,3}。约束条件是 *X* < *Y* 和 *Y* < *Z*。

# cspExamples.py — (续)
X = Variable('X', {1,2,3})
Y = Variable('Y', {1,2,3})
Z = Variable('Z', {1,2,3})
csp0 = CSP("csp0", {X,Y,Z},
           [ Constraint([X,Y],lt),
             Constraint([Y,Z],lt)])

CSP，*csp1* 拥有变量 *A*、*B* 和 *C*，每个变量的取值范围都是 {1,2,3,4}。约束条件是 *A* < *B*，*B* ≠ 2，以及 *B* < *C*。这比 *csp0* 稍微有趣一些，因为它有更多的解。此示例用于单元测试，因此如果更改它，单元测试也需要更改。CSP *csp1s* 是相同的，但只包含约束 *A* < *B* 和 *B* < *C*。

# cspExamples.py — (续)
A = Variable('A', {1,2,3,4}, position=(0.2,0.9))
B = Variable('B', {1,2,3,4}, position=(0.8,0.9))
C = Variable('C', {1,2,3,4}, position=(1,0.4))
C0 = Constraint([A,B], lt, "A < B", position=(0.4,0.3))
C1 = Constraint([B], ne_(2), "B != 2", position=(1,0.9))
C2 = Constraint([B,C], lt, "B < C", position=(0.6,0.1))

![](img/4876dd46faf0697561fe235299a6bed6_75_0.png)

# 图 4.2：csp2.show()

csp1 = CSP("csp1", {A, B, C},
           [C0, C1, C2])

csp1s = CSP("csp1s", {A, B, C},
           [C0, C2]) # A<B, B<C

下一个CSP，csp2是Poole和Mackworth [2023]的示例4.9；应用一元约束后的域一致网络如图4.2所示。注意，我们使用与前面示例相同的变量，并添加了两个新变量。

D = Variable('D', {1,2,3,4}, position=(0,0.4))
E = Variable('E', {1,2,3,4}, position=(0.5,0))
csp2 = CSP("csp2", {A,B,C,D,E},
          [ Constraint([B], ne_(3), "B != 3", position=(1,0.9)),
            Constraint([C], ne_(2), "C != 2", position=(1,0.2)),
            Constraint([A,B], ne, "A != B"),
            Constraint([B,C], ne, "A != C"),
            Constraint([C,D], lt, "C < D"),
            Constraint([A,D], eq, "A = D"),
            Constraint([E,A], lt, "E < A"),
            Constraint([E,B], lt, "E < B"),
            Constraint([E,C], lt, "E < C"),
            Constraint([E,D], lt, "E < D"),![](img/4876dd46faf0697561fe235299a6bed6_76_0.png)

图 4.3：csp3.show()

```
Constraint([B,D], ne, "B != D")])
```

以下示例是另一个调度问题（但有多个解）。这与 AIspace.org 原始一致性应用中的“调度2”相同。

```
csp3 = CSP("csp3", {A,B,C,D,E},
    [Constraint([A,B], ne, "A != B"),
     Constraint([A,D], lt, "A < D"),
     Constraint([A,E], lambda a,e: (a-e)%2 == 1, "A-E is odd"),
     Constraint([B,E], lt, "B < E"),
     Constraint([D,C], lt, "D < C"),
     Constraint([C,E], ne, "C != E"),
     Constraint([D,E], ne, "D != E")])
```

以下示例是另一个抽象的调度问题。解决方案是什么？

```
def adjacent(x,y):
    """True when x and y are adjacent numbers"""
    return abs(x-y) == 1
```

![](img/4876dd46faf0697561fe235299a6bed6_77_0.png)

```
csp4 = CSP("csp4", {A,B,C,D},
    [Constraint([A,B], adjacent, "adjacent(A,B)"),
     Constraint([B,C], adjacent, "adjacent(B,C)"),
     Constraint([C,D], adjacent, "adjacent(C,D)"),
     Constraint([A,C], ne, "A != C"),
     Constraint([B,D], ne, "B != D" )])
```

以下示例表示图 4.5 中显示的填字游戏。
在第一种表示中，变量代表单词。填字游戏施加的约束是，在两个单词相交的位置，交点处的字母必须相同。使用 `meet_at` 方法来测试两个单词是否在相同的字母处相交。例如，约束 `meet_at(2,0)` 意味着第一个参数的第三个字母（位于位置 2）与第二个参数的第一个字母相同。这在图 4.6 中显示。

```
def meet_at(p1,p2):
    """returns a function of two words that is true
           when the words intersect at positions p1, p2.
    The positions are relative to the words; starting at position 0.
    meet_at(p1,p2)(w1,w2) is true if the same letter is at position p1 of
        word w1
        and at position p2 of word w2.
    """
    def meets(w1,w2):
        return w1[p1] == w2[p2]
    meets.__name__ = f"meet_at({p1},{p2})"
    return meets
```

## 4.1. 约束满足问题

![](img/4876dd46faf0697561fe235299a6bed6_78_0.png)

**单词：**
ant, big, bus, car, has,
book, buys, hold, lane,
year, ginger, search,
symbol, syntax.

图 4.5：crossword1：一个待解决的填字游戏

![](img/4876dd46faf0697561fe235299a6bed6_78_1.png)

图 4.6：crossword1.show()

```
one_across = Variable('one_across', {'ant', 'big', 'bus', 'car', 'has'}, position=(0.3,0.9))
one_down = Variable('one_down', {'book', 'buys', 'hold', 'lane', 'year'}, position=(0.1,0.7))
two_down = Variable('two_down', {'ginger', 'search', 'symbol', 'syntax'}, position=(0.9,0.8))
three_across = Variable('three_across', {'book', 'buys', 'hold', 'land', 'year'}, position=(0.1,0.3))
four_across = Variable('four_across', {'ant', 'big', 'bus', 'car', 'has'}, position=(0.7,0.0))
crossword1 = CSP("crossword1",
              {one_across, one_down, two_down, three_across, four_across},
              [Constraint([one_across,one_down], meet_at(0,0)),
               Constraint([one_across,two_down], meet_at(2,0)),
               Constraint([three_across,two_down], meet_at(2,2)),
               Constraint([three_across,one_down], meet_at(0,2)),
               Constraint([four_across,two_down], meet_at(0,4))])
```

在填字游戏的另一种表示（“对偶”表示）中，变量代表字母，约束是相邻的字母序列构成单词。这在图 4.7 中显示。

```
words = {'ant', 'big', 'bus', 'car', 'has', 'book', 'buys', 'hold',
         'lane', 'year', 'ginger', 'search', 'symbol', 'syntax'}

def is_word(*letters, words=words):
    """is true if the letters concatenated form a word in words"""
    return "".join(letters) in words

letters = {"a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l",
          "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y",
          "z"}

# pij is the variable representing the letter i from the left and j down
#     (starting from 0)
p00 = Variable('p00', letters, position=(0.1,0.85))
p10 = Variable('p10', letters, position=(0.3,0.85))
p20 = Variable('p20', letters, position=(0.5,0.85))
p01 = Variable('p01', letters, position=(0.1,0.7))
p21 = Variable('p21', letters, position=(0.5,0.7))
p02 = Variable('p02', letters, position=(0.1,0.55))
p12 = Variable('p12', letters, position=(0.3,0.55))
p22 = Variable('p22', letters, position=(0.5,0.55))
p32 = Variable('p32', letters, position=(0.7,0.55))
p03 = Variable('p03', letters, position=(0.1,0.4))
p23 = Variable('p23', letters, position=(0.5,0.4))
p24 = Variable('p24', letters, position=(0.5,0.25))
p34 = Variable('p34', letters, position=(0.7,0.25))
p44 = Variable('p44', letters, position=(0.9,0.25))
p25 = Variable('p25', letters, position=(0.5,0.1))

crossword1d = CSP("crossword1d",
    {p00, p10, p20, # first row
     p01, p21, # second row
     p02, p12, p22, p32, # third row
     p03, p23, #fourth row
     p24, p34, p44, # fifth row
     p25 # sixth row
    },
    [Constraint([p00, p10, p20], is_word,
        position=(0.3,0.95)), #1-across
    Constraint([p00, p01, p02, p03], is_word,
        position=(0,0.625)), # 1-down
    Constraint([p02, p12, p22, p32], is_word,
        position=(0.3,0.625)), # 3-across
    Constraint([p20, p21, p22, p23, p24, p25], is_word,
        position=(0.45,0.475)), # 2-down
    Constraint([p24, p34, p44], is_word,
        position=(0.7,0.325)) # 4-across
    ])
```

![](img/4876dd46faf0697561fe235299a6bed6_80_0.png)

图 4.7：crossword1d.show()

### **练习 4.1** 对于上述填字游戏的每种表示，每个变量赋值有多少种可能？你认为穷举枚举对于其中任一种表示都有效吗？

皇后问题是棋盘上的一个谜题，其思路是在每列放置一个皇后，使得皇后之间不能互相攻击：任何两个皇后都不在同一行、同一列或同一对角线上。**n-皇后问题**是其推广，其中棋盘大小为 \(n \times n\)，需要放置 \(n\) 个皇后。

以下是 n-皇后问题的一种表示，其中变量是列，值是皇后所在的行。标准（8 × 8）棋盘上的原始皇后问题是 `n_queens(8)`。

```
def queens(ri,rj):
    """ri and rj are different rows, return the condition that the queens
        cannot take each other"""
    def no_take(ci,cj):
        """is true if queen at (ri,ci) cannot take a queen at (rj,cj)"""
        return ci != cj and abs(ri-ci) != abs(rj-cj)
    return no_take

def n_queens(n):
    """returns a CSP for n-queens"""
    columns = list(range(n))
    variables = [Variable(f"R{i}",columns) for i in range(n)]
    return CSP("n-queens",
               variables,
               [Constraint([variables[i], variables[j]], queens(i,j))
                    for i in range(n) for j in range(n) if i != j)])

# try the CSP n_queens(8) in one of the solvers.
# What is the smallest n for which there is a solution?
```

### **练习 4.2** 这种 n-皇后问题表示产生了多少个约束？能否用更少的约束实现？请解释为什么不能用更少的约束实现，或者给出一个使用更少约束的解决方案。

#### 单元测试

以下为 CSP 求解器定义了一个**单元测试**，默认使用示例 `csp1`。

```
def test_csp(CSP_solver, csp=csp1,
        solutions=[{A: 1, B: 3, C: 4}, {A: 2, B: 3, C: 4}]):
    """CSP_solver is a solver that takes a csp and returns a solution
    csp is a constraint satisfaction problem
    solutions is the list of all solutions to csp
```## 4.2 一个简单的深度优先求解器

第一个求解器在部分赋值的空间中执行深度优先搜索。它接受一个CSP问题和一个可选的变量顺序（CSP中的变量列表）。它返回一个解的生成器（关于枚举的`yield`请参见第1.5.4节）。

```python
# 11  import cspExamples
# 12
# 13  def dfs_solver(constraints, context, var_order):
# 14      """生成器，用于求解csp的所有解。
# 15      context是将值赋给部分变量的赋值。
# 16      var_order是csp中尚未在context中赋值的变量列表。
# 17      """
# 18      to_eval = {c for c in constraints if c.can_evaluate(context)}
# 19      if all(c.holds(context) for c in to_eval):
# 20          if var_order == []:
# 21              yield context
# 22          else:
# 23              rem_cons = [c for c in constraints if c not in to_eval]
# 24              var = var_order[0]
# 25              for val in var.domain:
# 26                  yield from dfs_solver(rem_cons, context|{var:val},
# 27                      var_order[1:])
# 28  def dfs_solve_all(csp, var_order=None):
# 29      """深度优先CSP求解器，返回csp所有解的列表。
# 30      """
# 31      if var_order == None: # 使用任意的变量顺序
# 32          var_order = list(csp.variables)
# 33     return list( dfs_solver(csp.constraints, {}, var_order))
# 34
# 35 def dfs_solve1(csp, var_order=None):
# 36     """深度优先CSP求解器"""
# 37     if var_order == None:  # 使用任意的变量顺序
# 38         var_order = list(csp.variables)
# 39     for sol in dfs_solver(csp.constraints, {}, var_order):
# 40         return sol #返回第一个解
# 41
# 42 if __name__ == "__main__":
# 43     cspExamples.test_csp(dfs_solve1)
# 44
# 45 #尝试：
# 46 # dfs_solve_all(cspExamples.csp1)
# 47 # dfs_solve_all(cspExamples.csp2)
# 48 # dfs_solve_all(cspExamples.crossword1)
# 49 # dfs_solve_all(cspExamples.crossword1d) # 警告：可能需要*非常*长的时间！
```

**练习 4.6** 不要在每个节点都测试所有约束，而是修改为：只有当一个约束的所有变量都被赋值后才测试该约束。给定一个消除顺序，可以确定每个约束何时需要被测试。请实现它。提示：创建一个约束集合的并行列表，其中在列表的每个位置 `i`，当位置 `i` 的变量被赋值后，位置 `i` 的约束就可以被评估了。

**练习 4.7** 估算 `dfs_solve_all(crossword1d)` 在你的计算机上需要多长时间。为此，减少需要赋值的变量数量，使得简化后的问题可以在合理时间内（0.1秒到10秒之间）求解。这可以通过减少 `var_order` 中的变量数量来实现，因为程序只在这些变量上进行分支。如果变量数量增加1，需要多长时间？（试试看！）然后外推到所有变量。关于如何计时你的代码，请参见第1.6.1节。将代码速度提高100倍或使用速度快100倍的计算机会有帮助吗？

## 4.3 将CSP转换为搜索问题

> 要运行演示，请在文件夹“aipython”中加载“cspSearch.py”，并复制粘贴该文件底部的示例查询。

下一个求解器构建一个搜索空间，该空间可以使用上一章的搜索方法来求解。它接受一个CSP问题和一个可选的变量顺序（CSP中的变量列表）。在这个搜索空间中：

-   一个节点是一个不违反任何约束的变量：值的字典（因此违反任何约束的字典不会被添加）。
-   一条弧对应于为下一个变量赋值。这假定了一个静态顺序；选择下一个进行分支的变量不依赖于当前上下文。如果未给定变量顺序，则不会尝试选择一个好的顺序。

```python
# cspSearch.py — 将搜索问题表示为CSP。
#
# 11 from cspProblem import CSP, Constraint
# 12 from searchProblem import Arc, Search_problem
# 13 
# 14 class Search_from_CSP(Search_problem):
# 15     """直接从CSP构建的搜索问题。
# 16
# 17     一个节点是一个变量:值的字典"""
# 18     def __init__(self, csp, variable_order=None):
# 19         self.csp=csp
# 20         if variable_order:
# 21             assert set(variable_order) == set(csp.variables)
# 22             assert len(variable_order) == len(csp.variables)
# 23             self.variables = variable_order
# 24         else:
# 25             self.variables = list(csp.variables)
# 26 
# 27     def is_goal(self, node):
# 28         """返回当前节点是否为搜索的目标节点
# 29         """
# 30         return len(node)==len(self.csp.variables)
# 31 
# 32     def start_node(self):
# 33         """返回搜索的起始节点
# 34         """
# 35         return {}
# 36
# 37 def neighbors(self, node):
# 38     """返回节点的相邻节点列表。
# 39     """
# 40     var = self.variables[len(node)] # 下一个变量
# 41     res = []
# 42     for val in var.domain:
# 43         new_env = node|{var:val} # 字典合并
# 44         if self.csp.consistent(new_env):
# 45             res.append(Arc(node,new_env))
# 46     return res
```

`neighbors(node)` 方法利用了节点的长度（即已赋值的变量数量）就是下一个要进行分支的变量的索引这一事实。注意我们不需要检查是否还有变量可以分支，因为根据构造，所有节点都是一致的，所以当没有更多变量时，我们得到了一个解，因此不需要邻居节点。

单元测试依赖于一个求解器。以下过程创建了一个使用搜索方法的、可以被测试的求解器。

```python
# cspSearch.py — (续)
#
# import cspExamples
# from searchGeneric import Searcher
#
# def solver_from_searcher(csp):
#     """深度优先搜索求解器"""
#     path = Searcher(Search_from_CSP(csp)).search()
#     if path is not None:
#         return path.end()
#     else:
#         return None
#
# if __name__ == "__main__":
#     test_csp(solver_from_searcher)
#
# ## 测试用搜索求解CSP:
# searcher1 = Searcher(Search_from_CSP(cspExamples.csp1))
# #print(searcher1.search()) # 获取下一个解
# searcher2 = Searcher(Search_from_CSP(cspExamples.csp2))
# #print(searcher2.search()) # 获取下一个解
# searcher3 = Searcher(Search_from_CSP(cspExamples.crossword1))
# #print(searcher3.search()) # 获取下一个解
# searcher4 = Searcher(Search_from_CSP(cspExamples.crossword1d))
# #print(searcher4.search()) # 获取下一个解 (警告：较慢)
```

**练习 4.8** 如果我们通过赋值 `node[var] = val`（带有副作用）来构建新赋值，而不是使用字典合并，会发生什么？给出一个这可能导致错误答案的例子。如何修改算法以使用副作用？（提示：思考节点中需要包含哪些信息）。

**练习 4.9** 修改 `neighbors`，使其返回一个值的迭代器，而不是一个列表。（提示：使用 `yield`。）

## 4.4 一致性算法

> 要运行演示，请在文件夹“aipython”中加载“cspConsistency.py”，并复制粘贴该文件底部被注释掉的示例查询。

一个 *一致性求解器* 用于使用弧相容性简化CSP。

```python
# cspConsistency.py — 用弧相容性和域分裂求解CSP
#
# from display import Displayable
#
# class Con_solver(Displayable):
```

## 4.4. 一致性算法

```python
"""使用弧相容和域分割求解CSP
"""
def __init__(self, csp):
    """一个使用弧相容的CSP求解器
    * csp是要被求解的CSP
    """
    self.csp = csp
    super().__init__()  # 或 Displayable.__init__(self)
```

以下弧相容性的实现维护了一个待检查的(变量，约束)对集合 *to_do*。它接受一个域字典并返回一个新的域字典。需要小心避免副作用（通过复制 *domains* 字典和 *to_do* 集合）。

```python
# _cspConsistency.py — (续)

def make_arc_consistent(self, domains=None, to_do=None):
    """使用广义弧相容性使该CSP弧相容
    domains是一个 域:变量 字典
    to_do是一组(变量，约束)对
    返回缩减后的域（一个弧相容的变量:域字典）
    """
    if domains is None:
        self.domains = {var:var.domain for var in self.csp.variables}
    else:
        self.domains = domains.copy() # 使用domains的副本
    if to_do is None:
        to_do = {(var, const) for const in self.csp.constraints
                 for var in const.scope}
    else:
        to_do = to_do.copy() # 使用to_do的副本
    self.display(5,"使用域执行弧相容性：", self.domains)
    while to_do:
        self.arc_selected = (var, const) = self.select_arc(to_do)
        self.display(5, "处理弧 (", var, ", ", const, ")")
        other_vars = [ov for ov in const.scope if ov != var]
        new_domain = {val for val in self.domains[var]
                      if self.any_holds(self.domains, const, {var: val}, other_vars)}
        if new_domain != self.domains[var]:
            self.add_to_do = self.new_to_do(var, const) - to_do
            self.display(3, f"弧: ({var}, {const}) 不相容\n"
                          f"域被修剪，由于 {const}，dom({var}) ={new_domain}")
            self.domains[var] = new_domain
            self.display(4, " 向 to_do 添加", self.add_to_do if self.add_to_do
                         else "无")
            to_do |= self.add_to_do  # 集合并集
            self.display(5, f"弧: ({var},{const}) 现在相容")
    self.display(5, "弧相容性完成。缩减后的域：", self.domains)
    return self.domains
```

```python
def new_to_do(self, var, const):
    """返回在约束const中给变量var赋值后，需要添加到to_do的新元素。
    """
    return {(nvar, nconst) for nconst in self.csp.var_to_const[var]
            if nconst != const
            for nvar in nconst.scope
            if nvar != var}
```

以下函数选择一个弧。*to_do* 中的任何元素都可以被选中。选中的元素需要从 *to_do* 中移除。默认实现只是选择集合的 *pop* 方法返回的元素。下面的图形用户界面允许用户选择一个弧。或者，也可以采用更复杂的选择策略。

```python
def select_arc(self, to_do):
    """从to_do中选择要取出的弧。
    * to_do是一个弧的集合，其中弧是（变量，约束）
      对
    选中的元素必须从to_do中移除。
    """
    return to_do.pop()
```

*new_domain* 的值是 *var* 的域中，与其它变量赋值相一致的子集。为了更容易理解，以下将一元约束（约束中没有其他变量）和二元约束（约束中有一个其他变量）作为特例处理。这些情况并非绝对必要；最后一种情况涵盖了前两种情况，但如果不先看前两种情况，则更难理解。请注意，此情况分析不在代码分发中，但可以替换上面对 *new_domain* 的赋值。

```python
if len(other_vars)==0:    # 一元约束
    new_domain = {val for val in self.domains[var]
                  if const.holds({var:val})}
elif len(other_vars)==1:  # 二元约束
    other = other_vars[0]
    new_domain = {val for val in self.domains[var]
                  if any(const.holds({var: val,other:other_val})
                         for other_val in self.domains[other])}
else:                     # 一般情况
    new_domain = {val for val in self.domains[var]
                  if self.any_holds(self.domains, const, {var: val}, other_vars)}
```

*any_holds* 是一个递归函数，它试图在给定 *env* 中赋值的情况下，找到对其他变量（*other_vars*）的一个满足约束 *const* 的赋值。整数变量 *ind* 指定接下来需要检查 *other_vars* 的哪个索引。一旦某个赋值返回 True，算法就返回 True。

```python
def any_holds(self, domains, const, env, other_vars, ind=0):
    """如果对于扩展了env并使用了other_vars[ind:]中变量的某个赋值，
    约束const成立，则返回True
    env是一个字典
    """
    if ind == len(other_vars):
        return const.holds(env)
    else:
        var = other_vars[ind]
        for val in domains[var]:
            if self.any_holds(domains, const, env|{var:val}, other_vars, ind + 1):
                return True
    return False
```

### 4.4.1 域分割的直接实现

以下是使用弧相容性进行域分割的直接实现。它实现了Python的生成器接口（参见第1.5.4节）。当找到一个解时，它产出结果；否则，它递归地分割一个域（使用 `yield from`）。

```python
def generate_sols(self, domains=None, to_do=None, context=dict()):
    """返回当前CSP所有解的列表
    to_do是要检查的弧列表
    context是已进行分割的字典（用于显示）
    """
    new_domains = self.make_arc_consistent(domains, to_do)
    if any(len(new_domains[var]) == 0 for var in new_domains):
        self.display(1,f"对于上下文 {context} 无解")
    elif all(len(new_domains[var]) == 1 for var in new_domains):
        self.display(1, "解：", str({var: select(
            new_domains[var]) for var in new_domains}))
        yield {var: select(new_domains[var]) for var in new_domains}
    else:
        var = self.select_var(x for x in self.csp.variables if
            len(new_domains[x]) > 1)
        dom1, dom2 = partition_domain(new_domains[var])
        self.display(5, "...将", var, "分割为", dom1, "和", dom2)
        new_doms1 = new_domains | {var:dom1}
        new_doms2 = new_domains | {var:dom2}
        to_do = self.new_to_do(var, None)
        self.display(4, " 向 to_do 添加", to_do if to_do else "无")
        yield from self.generate_sols(new_doms1, to_do,
                              context|{var:dom1})
        yield from self.generate_sols(new_doms2, to_do,
                              context|{var:dom2})

def solve_all(self, domains=None, to_do=None):
    return list(self.generate_sols())

def solve_one(self, domains=None, to_do=None):
    return select(self.generate_sols())

def select_var(self, iter_vars):
    """返回下一个要分割的变量"""
    return select(iter_vars)

def partition_domain(dom):
    """将域dom分割成两部分。
    """
    split = len(dom) // 2
    dom1 = set(list(dom)[:split])
    dom2 = dom - dom1
    return dom1, dom2
```

```python
def select(iterable):
    """从可迭代对象中选择一个元素。如果没有这样的元素，返回None。

    此实现只选择第一个元素。
    在许多用途中，选择哪个元素不影响正确性，
    但可能影响效率。
    """
    for e in iterable:
        return e # 返回找到的第一个元素
```

练习 4.10 实现一个 `solve_all`，它不使用 `yield` 返回所有解的集合。提示：它可以像 `generate_sols` 但返回一个解的集合；递归调用可以联合起来；`|` 是Python的并集运算符。

练习 4.11 实现一个 `solve_one`，它返回一个解（如果存在），否则返回 `False`，且不使用 `yield`。提示：Python的 "or" 有以下行为：`A or B` 会返回 `A` 的值，除非 `A` 是 `None` 或 `False`，在这种情况下会返回 `B` 的值。

单元测试：

```python
import cspExamples
def ac_solver(csp):
    "弧相容性求解器 (ac_solver)"
```

## 4.4.2 弧相容图形用户界面

弧相容图形用户界面允许学生逐步执行算法，选择接下来要处理的弧以及要分割的变量。

图4.8显示了两条弧已实现弧相容后的GUI状态。待处理列表（`to_do`）中的弧显示为蓝色。绿色的弧是已实现弧相容的弧。用户可以点击蓝色弧来处理该弧。如果选中的弧不满足弧相容，它会变为红色，其定义域被缩减，然后该弧会变为绿色。如果该弧原本已是弧相容的，则会直接变为绿色。

这通过重写 `select_arc` 和 `select_var` 方法以允许用户选择弧和变量，并重写 `display` 方法以支持动画显示来实现。请注意，代码中 `display` 方法的第一个参数（数字）会被GUI赋予特殊含义，应谨慎更改。

点击“自动弧相容”（AutoAC）按钮，将自动进行弧的选择，直到整个网络达到弧相容状态。

```python
from cspConsistency import Con_solver
import matplotlib.pyplot as plt

class ConsistencyGUI(Con_solver):
    def __init__(self, csp, fontsize=10, speed=1, **kwargs):
        """
        csp是要显示的约束满足问题
        fontsize是文本大小
        speed是每秒动画数（控制delay_time）
            1（慢速）和4（快速）似乎是不错的值
        """
        self.fontsize = fontsize
        self.delay_time = 1/speed
        Con_solver.__init__(self, csp, **kwargs)
        csp.show(showAutoAC = True)

    def go(self):
        res = self.solve_all()
        self.csp.draw_graph(domains=self.domains,
                            title="无更多解。GUI已完成。",
                            fontsize=self.fontsize)
        return res

    def select_arc(self, to_do):
        while True:
            self.csp.draw_graph(domains=self.domains, to_do=to_do,
                                title="点击待处理（蓝色）弧",
                                fontsize=self.fontsize)
            while self.csp.picked == None and not self.csp.autoAC:
                plt.pause(0.01) # 控制GUI反应时间
            if self.csp.autoAC:
                break
            picked = self.csp.picked
            self.csp.picked = None
            if picked in to_do:
                to_do.remove(picked)
                print(f"已选择 {picked}")
                return picked
            else:
                print(f"{picked} 不在待处理列表中")
        if self.csp.autoAC:
            self.csp.draw_graph(domains=self.domains, to_do=to_do,
                                title="自动弧相容", fontsize=self.fontsize)
            plt.pause(self.delay_time)
            return to_do.pop()

    def select_var(self, iter_vars):
        vars = list(iter_vars)
        while True:
            self.csp.draw_graph(domains=self.domains,
                                title="弧相容。点击节点进行分割",
                                fontsize=self.fontsize)
            while self.csp.picked == None:
                plt.pause(0.01) # 控制GUI反应时间
            picked = self.csp.picked
            self.csp.picked = None
            self.csp.autoAC = False
            if picked in vars:
                #print("正在分割",picked)
                return picked
            else:
                print(picked,"不在",vars)

    def display(self,n,*args,**nargs):
        if n <= self.max_display_level: # 默认显示
            print(*args, **nargs)
        if n==1: # 找到解或无解"
            self.csp.draw_graph(domains=self.domains, to_do=set(),
                                 title=' '.join(args)+": 点击任意节点或弧继续",
                                 fontsize=self.fontsize)
            self.csp.autoAC = False
            while self.csp.picked == None and not self.csp.autoAC:
                plt.pause(0.01) # 控制GUI反应时间
            self.csp.picked = None
        elif n==2: # 回溯
            plt.title("回溯: 点击任意节点或弧继续")
            self.csp.autoAC = False
            while self.csp.picked == None and not self.csp.autoAC:
                plt.pause(0.01)
            self.csp.picked = None
        elif n==3: # 不相容弧
            line = self.csp.thelines[self.arc_selected]
            line.set_color('red')
            line.set_linewidth(10)
            plt.pause(self.delay_time)
            line.set_color('limegreen')
            line.set_linewidth(self.csp.linewidth)
        #elif n==4 and self.add_to_do: # 添加到待处理列表
        #    print("添加到待处理列表",self.add_to_do) ## 高亮这些弧

import cspExamples
# 尝试:
# ConsistencyGUI(cspExamples.csp1).go()
# ConsistencyGUI(cspExamples.csp3).go()
# ConsistencyGUI(cspExamples.csp3, speed=4, fontsize=15).go()
```

## 4.4.3 域分割作为图搜索的接口

另一种实现方式是，基于第3章的搜索抽象来实现域分割。

一个节点是一个字典，将变量映射到其（剪枝后的）定义域。

```python
# cspConsistency.py — （续）

from searchProblem import Arc, Search_problem

class Search_with_AC_from_CSP(Search_problem,Displayable):
    """具有弧相容和域分割的搜索问题

    一个节点是一个CSP"""
    def __init__(self, csp):
        self.cons = Con_solver(csp) # CSP的副本
        self.domains = self.cons.make_arc_consistent()

    def is_goal(self, node):
        """如果所有定义域都只有一个元素，则节点为目标"""
        return all(len(node[var])==1 for var in node)

    def start_node(self):
        return self.domains

    def neighbors(self,node):
        """返回节点node的邻接节点。
        """
        neighs = []
        var = select(x for x in node if len(node[x])>1)
        if var:
            dom1, dom2 = partition_domain(node[var])
            self.display(2,"正在分割", var, "为", dom1, "和", dom2)
            to_do = self.cons.new_to_do(var,None)
            for dom in [dom1,dom2]:
                newdoms = node | {var:dom}
                cons_doms = self.cons.make_arc_consistent(newdoms,to_do)
                if all(len(cons_doms[v])>0 for v in cons_doms):
                    # 所有定义域非空
                    neighs.append(Arc(node,cons_doms))
                else:
                    self.display(2,"...",var,"在",dom,"中无解")
        return neighs
```

#### 练习 4.12
在分割定义域时，此代码将定义域大致平分为两半（未做任何明智的选择）。将定义域分割为一个元素和其余元素会更好吗？

单元测试：

```python
# cspConsistency.py — （续）

import cspExamples
from searchGeneric import Searcher

def ac_search_solver(csp):
    """弧相容（搜索接口）"""
    sol = Searcher(Search_with_AC_from_CSP(csp)).search()
    if sol:
        return {v:select(d) for (v,d) in sol.end().items()}

if __name__ == "__main__":
    cspExamples.test_csp(ac_search_solver)

# 测试:

## 测试使用弧相容和域分割求解CSP：
#Con_solver.max_display_level = 4 # 显示弧相容的详细信息（0表示关闭）
#Con_solver(cspExamples.csp1).solve_all()
#searcher1d = Searcher(Search_with_AC_from_CSP(cspExamples.csp1))
#print(searcher1d.search())
#Searcher.max_display_level = 2 # 显示搜索轨迹（0表示关闭）
#searcher2c = Searcher(Search_with_AC_from_CSP(cspExamples.csp2))
#print(searcher2c.search())
#searcher3c = Searcher(Search_with_AC_from_CSP(cspExamples.crossword1))
#print(searcher3c.search())
#searcher4c = Searcher(Search_with_AC_from_CSP(cspExamples.crossword1d))
#print(searcher4c.search())
```

## 4.5 使用随机局部搜索求解CSP

> 要运行演示，在"aipython"文件夹中，加载"cspSLS.py"，并将文件底部注释掉的示例查询复制粘贴执行。此操作假定使用Python 3。部分查询需要matplotlib。

以下代码实现了两阶段选择（选择一个涉及最多被违反约束的变量，然后选择值）、任意冲突算法（选择一个参与了被违反约束的变量）以及随机变量选择，还包括了这三种方式的概率性混合。

给定一个CSP，随机局部搜索器（*SLSearcher*）会创建以下数据结构：

- *variables_to_select* 是所有定义域大小大于一的变量集合。对于不在此集合中的变量，我们无法再为其选择另一个值。
- *var_to_constraints* 将变量映射到它所参与的约束集合。请注意，从约束到变量的逆映射是约束定义的一部分。

```python
from cspProblem import CSP, Constraint
```from searchProblem import Arc, Search_problem
from display import Displayable
import random
import heapq

class SLSearcher(Displayable):
    """一个直接源自CSP的搜索问题。
    节点是一个变量:值的字典"""
    def __init__(self, csp):
        self.csp = csp
        self.variables_to_select = {var for var in self.csp.variables
                                    if len(var.domain) > 1}
        # 创建赋值和冲突集
        self.current_assignment = None # 这将触发随机重启
        self.number_of_steps = 0 # 初始化后的步数

重启会创建一个新的完全赋值，并构建冲突集（在此赋值中为假的约束）。

```
def restart(self):
    """创建一个新的完全赋值和冲突集
    """
    self.current_assignment = {var:random_choice(var.domain) for
                                var in self.csp.variables}
    self.display(2,"Initial assignment",self.current_assignment)
    self.conflicts = set()
    for con in self.csp.constraints:
        if not con.holds(self.current_assignment):
            self.conflicts.add(con)
    self.display(2,"Number of conflicts",len(self.conflicts))
    self.variable_pq = None
```

搜索方法是顶层的搜索算法。它既可以用于开始搜索，也可以用于继续搜索。如果没有当前的赋值，它必须创建一个。注意，在计算步数时，一次重启被计为一步，这对于变量很多的CSP来说并不合适，因为对于这些情况，这是一个相对昂贵的操作。
此方法选择两种实现之一。参数 `prob_best` 是选择最佳变量（涉及最多冲突的变量）的概率。当 `prob_best` 的值为正时，算法需要维护一个变量及其冲突数的优先队列（使用 `search_with_var_pq`）。如果选择最佳变量的概率为零，则不需要维护此优先队列（如 `search_with_any_conflict` 中实现的那样）。
参数 `prob_anycon` 是使用任意冲突策略（随机选择一个处于冲突中的变量）的概率，假设它没有选择最佳变量。注意，对于概率参数，任何小于零的值都视为概率零，任何大于1的值都视为概率1。这意味着当 `prob_anycon = 1.0` 时，以概率 `prob_best` 选择一个最佳变量，否则选择一个处于任意冲突中的变量。只要 $1 − prob\_anycon − prob\_best$ 为正，就以该概率随机选择一个变量。

此方法返回找到解决方案所需的步数，如果未找到解决方案则返回 `None`。如果有解决方案，它将位于 `self.current_assignment` 中。

```
def search(self,max_steps, prob_best=0, prob_anycon=1.0):
    """
    返回步数，如果没有解决方案则返回 None。
    如果有解决方案，可以在 self.current_assignment 中找到。

    max_steps 是放弃前将尝试的最大步数
    prob_best 是选择最佳变量（冲突最多的变量）的概率
    prob_anycon 是选择任意冲突中的变量的概率
    （否则随机选择一个变量）
    """
    if self.current_assignment is None:
        self.restart()
        self.number_of_steps += 1
        if not self.conflicts:
            self.display(1,"Solution found:", self.current_assignment,
            "after restart")
            return self.number_of_steps
    if prob_best > 0: # 我们需要维护一个变量优先队列
        return self.search_with_var_pq(max_steps, prob_best,
            prob_anycon)
    else:
        return self.search_with_any_conflict(max_steps, prob_anycon)
```

**练习 4.13** 这执行了初始随机赋值，但没有进行任何随机重启。实现一个搜索器，它接受最大行走步数（对应于现有的 `max_steps`）和最大重启次数，并返回找到第一个解决方案的总步数。（与 `search` 中一样，找到的解决方案可以从变量 `self.current_assignment` 中提取）。

### 4.5.1 任意冲突

在任意冲突启发式方法中，随机选择一个参与违反约束的变量。实现需要跟踪哪些变量处于冲突中。这可以避免在选择最佳变量的概率大于零时所需的优先队列。

```
def search_with_any_conflict(self, max_steps, prob_anycon=1.0):
```

```
"""使用任意冲突启发式方法进行搜索。
这仅依赖于维护冲突集；
它不维护优先队列
"""
self.variable_pq = None # 我们不维护优先队列。
                        # 这确保了如果
                        #  我们调用 search_with_var_pq，它会被重新生成。
for i in range(max_steps):
    self.number_of_steps +=1
    if random.random() < prob_anycon:
        con = random_choice(self.conflicts) # 随机选择一个冲突
        var = random_choice(con.scope) # 选择冲突中的变量
    else:
        var = random_choice(self.variables_to_select)
    if len(var.domain) > 1:
        val = random_choice([val for val in var.domain
                             if val is not
                             self.current_assignment[var]])
        self.display(2, self.number_of_steps, "Assigning", var, "=", val)
        self.current_assignment[var]=val
        for varcon in self.csp.var_to_const[var]:
            if varcon.holds(self.current_assignment):
                if varcon in self.conflicts:
                    self.conflicts.remove(varcon)
            else:
                if varcon not in self.conflicts:
                    self.conflicts.add(varcon)
        self.display(2, "Number of conflicts", len(self.conflicts))
    if not self.conflicts:
        self.display(1, "Solution found:", self.current_assignment,
                    "in", self.number_of_steps, "steps")
        return self.number_of_steps
self.display(1, "No solution in", self.number_of_steps, "steps",
            len(self.conflicts), "conflicts remain")
return None
```

**练习 4.14** 这没有尝试为所选变量找到最佳值。修改代码以包含一个选项，为所选变量选择一个能最大程度减少冲突数量的值。有一个参数指定选择最佳值的概率，否则随机选择一个值。

### 4.5.2 两阶段选择

这是维护一个按冲突数排序的变量优先队列的顶层搜索算法，以便首先选择冲突最多的变量。如果没有当前的变量优先队列，则创建一个。

## 4.5. 使用随机局部搜索解决CSP

这里的主要复杂性是维护优先队列。当变量 `var` 被赋值为 `val` 时，对于每个变得满足或不满足的约束，参与该约束的每个变量都需要更新其计数。更改记录在字典 `var_differential` 中，用于更新优先队列（参见第4.5.3节）。

```
cspSLS.py — （续）
def search_with_var_pq(self, max_steps, prob_best=1.0, prob_anycon=1.0):
    """使用变量优先队列进行搜索。
    这用于选择冲突最多的变量。
    """
    if not self.variable_pq:
        self.create_pq()
    pick_best_or_con = prob_best + prob_anycon
    for i in range(max_steps):
        self.number_of_steps +=1
        randnum = random.random()
        ## 选择一个变量
        if randnum < prob_best: # 选择最佳变量
            var,oldval = self.variable_pq.top()
        elif randnum < pick_best_or_con: # 选择一个冲突中的变量
            con = random_choice(self.conflicts)
            var = random_choice(con.scope)
        else: # 选择任何可以被选择的变量
            var = random_choice(self.variables_to_select)
        if len(var.domain) > 1: # var 有其他值
            ## 选择一个值
            val = random_choice([val for val in var.domain if val is not
                                self.current_assignment[var]])
        self.display(2, "Assigning", var, val)
        ## 更新优先队列
        var_differential = {}
        self.current_assignment[var]=val
        for varcon in self.csp.var_to_const[var]:
            self.display(3, "Checking", varcon)
            if varcon.holds(self.current_assignment):
                if varcon in self.conflicts: # 之前不一致，现在一致
                    self.display(3, "Became consistent", varcon)
                    self.conflicts.remove(varcon)
                    for v in varcon.scope: # v 处于一个更少的冲突中
                        var_differential[v] =
            else:
                if varcon not in self.conflicts: # 之前一致，现在不一致
                    self.display(3, "Became inconsistent", varcon)
                    self.conflicts.add(varcon)
                    for v in varcon.scope: # v 处于一个更多的冲突中
                        var_differential[v] =
```

## 4. 约束推理

```python
var_differential.get(v,0)+1
            self.variable_pq.update_each_priority(var_differential)
            self.display(2,"Number of conflicts",len(self.conflicts))
        if not self.conflicts: # no conflicts, so solution found
            self.display(1,"Solution found:",
                self.current_assignment,"in",
                self.number_of_steps,"steps")
            return self.number_of_steps
        self.display(1,"No solution in",self.number_of_steps,"steps",
                len(self.conflicts),"conflicts remain")
        return None
```

`create_pq` 创建一个可更新的变量优先队列，按照变量参与的冲突数量排序。该优先队列仅包含处于冲突中的变量，变量的值为其所处冲突数量的负值。这确保了优先队列（选择最小值）会挑选出冲突最多的变量。

```python
def create_pq(self):
    """Create the variable to number-of-conflicts priority queue.
    This is needed to select the variable in the most conflicts.
    
    The value of a variable in the priority queue is the negative of the
    number of conflicts the variable appears in.
    """
    self.variable_pq = Updatable_priority_queue()
    var_to_number_conflicts = {}
    for con in self.conflicts:
        for var in con.scope:
            var_to_number_conflicts[var] = \
                var_to_number_conflicts.get(var,0)+1
    for var,num in var_to_number_conflicts.items():
        if num>0:
            self.variable_pq.add(var,-num)
```

```python
def random_choice(st):
    """selects a random element from set st.
    It would be more efficient to convert to a tuple or list only once
    (left as exercise)."""
    return random.choice(tuple(st))
```

**练习 4.15** 这些实现总是为所选变量选择一个与其当前值不同的值（如果可能的话）。修改代码，使其没有此限制（即可以保持值不变）。你认为这段代码会更快吗？它的表现会变差（或变好）吗？

## 4.5.3 可更新优先队列

**可更新优先队列**是一种可以存储键值对的优先队列，能够快速找到并移除具有最小键值的键值对，并且键值可以更新。此实现遵循了 http://docs.python.org/3.9/library/heapq.html 中的思路，其中被更新的元素被标记为已移除。这意味着优先队列可以原封不动地使用。然而，如果更新比弹出操作更频繁（例如，当选择最优值的概率接近零时），这种方法可能会比较耗时。

在此实现中，相等的键值会随机排序。这是通过让堆的元素为 `[val, rand, elt]` 三元组来实现的，其中第二个元素是一个随机数。注意，Python要求这是列表，而不是元组，因为元组不能被修改。

```python
class Updatable_priority_queue(object):
    """A priority queue where the values can be updated.
    Elements with the same value are ordered randomly.

    This code is based on the ideas described in
    http://docs.python.org/3.3/library/heapq.html
    It could probably be done more efficiently by
    shuffling the modified element in the heap.
    """
    def __init__(self):
        self.pq = [] # priority queue of [val,rand,elt] triples
        self.elt_map = {} # map from elt to [val,rand,elt] triple in pq
        self.REMOVED = "*removed*" # a string that won't be a legal element
        self.max_size=0

    def add(self,elt,val):
        """adds elt to the priority queue with priority=val.
        """
        assert val <= 0,val
        assert elt not in self.elt_map, elt
        new_triple = [val, random.random(),elt]
        heapq.heappush(self.pq, new_triple)
        self.elt_map[elt] = new_triple

    def remove(self,elt):
        """remove the element from the priority queue"""
        if elt in self.elt_map:
            self.elt_map[elt][2] = self.REMOVED
            del self.elt_map[elt]

    def update_each_priority(self,update_dict):
        """update values in the priority queue by subtracting the values in
        update_dict from the priority of those elements in priority queue.
        """
        for elt,incr in update_dict.items():
            if incr != 0:
                newval = self.elt_map.get(elt,[0])[0] - incr
                assert newval <= 0, f"{elt}:{newval+incr}-{incr}"
                self.remove(elt)
                if newval != 0:
                    self.add(elt,newval)

    def pop(self):
        """Removes and returns the (elt,value) pair with minimal value.
        If the priority queue is empty, IndexError is raised.
        """
        self.max_size = max(self.max_size, len(self.pq)) # keep statistics
        triple = heapq.heappop(self.pq)
        while triple[2] == self.REMOVED:
            triple = heapq.heappop(self.pq)
        del self.elt_map[triple[2]]
        return triple[2], triple[0] # elt, value

    def top(self):
        """Returns the (elt,value) pair with minimal value, without
        removing it.
        If the priority queue is empty, IndexError is raised.
        """
        self.max_size = max(self.max_size, len(self.pq)) # keep statistics
        triple = self.pq[0]
        while triple[2] == self.REMOVED:
            heapq.heappop(self.pq)
            triple = self.pq[0]
        return triple[2], triple[0] # elt, value

    def empty(self):
        """returns True iff the priority queue is empty"""
        return all(triple[2] == self.REMOVED for triple in self.pq)
```

## 4.5.4 绘制运行时间分布

`Runtime_distribution` 使用 matplotlib 来绘制运行时间分布。这里“运行时间”用词不太准确，因为我们实际绘制的是步数，而非时间。计算运行时间比较复杂，因为许多运行的运行时间非常短。要精确计算时间，需要使用相同的随机种子多次运行相同的代码，以获得良好的估计值。这留作练习。

```python
import matplotlib.pyplot as plt
# plt.style.use('grayscale')

class Runtime_distribution(object):
    def __init__(self, csp, xscale='log'):
        """Sets up plotting for csp
        xscale is either 'linear' or 'log'
        """
        self.csp = csp
        plt.ion()
        plt.xlabel("Number of Steps")
        plt.ylabel("Cumulative Number of Runs")
        plt.xscale(xscale) # Makes a 'log' or 'linear' scale

    def plot_runs(self, num_runs=100, max_steps=1000, prob_best=1.0,
                  prob_anycon=1.0):
        """Plots num_runs of SLS for the given settings.
        """
        stats = []
        SLSearcher.max_display_level, temp_mdl = 0, \
             SLSearcher.max_display_level # no display
        for i in range(num_runs):
            searcher = SLSearcher(self.csp)
            num_steps = searcher.search(max_steps, prob_best, prob_anycon)
            if num_steps:
                stats.append(num_steps)
        stats.sort()
        if prob_best >= 1.0:
            label = "P(best)=1.0"
        else:
            p_ac = min(prob_anycon, 1-prob_best)
            label = "P(best)=%.2f, P(ac)=%.2f" % (prob_best, p_ac)
        plt.plot(stats, range(len(stats)), label=label)
        plt.legend(loc="upper left")
        SLSearcher.max_display_level= temp_mdl #restore display
```

图 4.9 展示了三种算法的运行时间分布。比较相同算法和设置下不同运行的分布也很有用。

## 4.5.5 测试

```python
import cspExamples
def sls_solver(csp, prob_best=0.7):
    """stochastic local searcher (prob_best=0.7)"""
    se0 = SLSearcher(csp)
    se0.search(1000, prob_best)
    return se0.current_assignment
def any_conflict_solver(csp):
    """stochastic local searcher (any-conflict)"""
    return sls_solver(csp, 0)
```

## 4.6 离散优化

软约束是一种约束，但其条件是一个实值函数。由于约束类的定义并未强制条件必须是布尔值，因此你也可以使用约束类来表示软约束。

```python
# cspSoft.py — 软约束的表示
from cspProblem import Variable, Constraint, CSP

class SoftConstraint(Constraint):
    """一个约束包含
    * 作用域：一个变量元组
    * 函数：一个可应用于值元组的实值函数
    * 字符串：用于打印约束的字符串。所有字符串必须唯一。
    """
    def __init__(self, scope, function, string=None, position=None):
        Constraint.__init__(self, scope, function, string, position)

    def value(self, assignment):
        return self.holds(assignment)
```

```python
# cspSoft.py — （续）
A = Variable('A', {1,2}, position=(0.2, 0.9))
B = Variable('B', {1,2,3}, position=(0.8, 0.9))
C = Variable('C', {1,2}, position=(0.5, 0.5))
D = Variable('D', {1,2}, position=(0.8, 0.1))

def c1fun(a,b):
    if a==1: return (5 if b==1 else 2)
    else: return (0 if b==1 else 4 if b==2 else 3)
c1 = SoftConstraint([A,B],c1fun,"c1")

def c2fun(b,c):
    if b==1: return (5 if c==1 else 2)
    elif b==2: return (0 if c==1 else 4)
    else: return (2 if c==1 else 0)
c2 = SoftConstraint([B,C],c2fun,"c2")

def c3fun(b,d):
    if b==1: return (3 if d==1 else 0)
    elif b==2: return 2
    else: return (2 if d==1 else 4)
c3 = SoftConstraint([B,D],c3fun,"c3")

def penalty_if_same(pen):
    "返回一个函数，当参数相同时给出pen的惩罚值"
    return lambda x,y: (pen if (x==y) else 0)

c4 = SoftConstraint([C,A],penalty_if_same(3),"c4")

scsp1 = CSP("scsp1", {A,B,C,D}, [c1,c2,c3,c4])

### 第二个软CSP有一个额外的变量和2个约束
E = Variable('E', {1,2}, position=(0.1,0.1))

c5 = SoftConstraint([C,E],penalty_if_same(3),"c5")
c6 = SoftConstraint([D,E],penalty_if_same(2),"c6")
scsp2 = CSP("scsp1", {A,B,C,D,E}, [c1,c2,c3,c4,c5,c6])
```

### 4.6.1 分支定界搜索

这里我们将分支定界算法（第3.3节，第64页）专门用于解决软CSP问题。

```python
# cspSoft.py — （续）
from display import Displayable, visualize
import math

class DF_branch_and_bound_opt(Displayable):
    """返回问题的分支定界搜索器。
    通过调用search()可以找到成本小于bound的最优赋值。
    """
    def __init__(self, csp, bound=math.inf):
        """创建一个搜索器，可与search()一起使用以找到最优路径。
        bound给出初始界限。默认为无穷大——意味着没有因深度界限而进行的初始剪枝。
        """
        super().__init__()
        self.csp = csp
        self.best_asst = None
        self.bound = bound

    def optimize(self):
        """返回成本小于bound的问题的最优解。
        如果没有成本小于bound的解，则返回None。"""
        self.num_expanded=0
        self.cbsearch({}, 0, self.csp.constraints)
        self.display(1,"Number of paths expanded:",self.num_expanded)
        return self.best_asst, self.bound

    def cbsearch(self, asst, cost, constraints):
        """找到扩展路径且小于bound的最优解"""
        self.display(2,"cbsearch:",asst,cost,constraints)
        can_eval = [c for c in constraints if c.can_evaluate(asst)]
        rem_cons = [c for c in constraints if c not in can_eval]
        newcost = cost + sum(c.value(asst) for c in can_eval)
        self.display(2,"Evaluating:",can_eval,"cost:",newcost)
        if newcost < self.bound:
            self.num_expanded += 1
            if rem_cons==[]:
                self.best_asst = asst
                self.bound = newcost
                self.display(1,"New best assignment:",asst," cost:",newcost)
            else:
                var = next(var for var in self.csp.variables if var not in
                asst)
                for val in var.domain:
                    self.cbsearch({var:val}|asst, newcost, rem_cons)
# bnb = DF_branch_and_bound_opt(scsp1)
# bnb.max_display_level=3 # 显示更多细节
# bnb.optimize()
```

练习 4.17 修改随机局部搜索算法以适用于软约束。提示：冲突的类比是未达到其最低值的软约束。考虑变量的变化对目标函数的影响程度，而不是违反的约束数量。返回找到的最佳赋值，而不是返回一个解。

# 第5章

## 命题与推理

### 5.1 知识库的表示

子句由一个头（一个原子）和一个体组成。体表示为原子列表。原子表示为字符串。

```python
class Clause(object):
    """一个确定子句"""

    def __init__(self,head,body=[]):
        """包含原子头和原子列表体的子句"""
        self.head=head
        self.body = body

    def __repr__(self):
        """返回子句的字符串表示。"""
        if self.body:
            return f"{self.head} <- {' & '.join(str(a) for a in self.body)}."
        else:
            return f"{self.head}."
```

可询问原子可以向用户提问。用户可以用英语、法语或简单的“y”来回答。

```python
class Askable(object):
    """一个可询问原子"""

    def __init__(self,atom):
        """包含原子头和原子列表体的子句"""
        self.atom=atom

    def __str__(self):
        """返回子句的字符串表示。"""
        return "askable " + self.atom + "."

    def yes(ans):
        """如果答案是肯定的（某种形式），则返回true"""
        return ans.lower() in ['yes', 'oui', 'y'] # 双语
```

知识库是子句和可询问原子的列表。为了加快自顶向下推理的速度，这里创建了一个字典，将每个原子映射到以该原子为头的子句集合。

```python
from display import Displayable

class KB(Displayable):
    """知识库由一组子句组成。
    这还创建了一个字典，以便快速访问以原子为头的子句。
    """
    def __init__(self, statements=[]):
        self.statements = statements
        self.clauses = [c for c in statements if isinstance(c, Clause)]
        self.askables = [c.atom for c in statements if isinstance(c, Askable)]
        self.atom_to_clauses = {} # 字典，给出以原子为头的子句
        for c in self.clauses:
            self.add_clause(c)

    def add_clause(self, c):
        if c.head in self.atom_to_clauses:
            self.atom_to_clauses[c.head].append(c)
        else:
            self.atom_to_clauses[c.head] = [c]

    def clauses_for_atom(self,a):
        """返回以原子a为头的子句列表"""
        if a in self.atom_to_clauses:
            return self.atom_to_clauses[a]
        else:
            return []

    def __str__(self):
        """返回此知识库的字符串表示。"""
        return '\n'.join([str(c) for c in self.statements])
```

## 5.1. 表示知识库

以下是单元测试中使用的一个简单例子（“我思故我在”）：

```
triv_KB = KB([
    Clause('i_am', ['i_think']),
    Clause('i_think'),
    Clause('i_smell', ['i_exist'])
])
```

以下是教科书所述电路领域的知识表示：

```
elect = KB([
    Clause('light_l1'),
    Clause('light_l2'),
    Clause('ok_l1'),
    Clause('ok_l2'),
    Clause('ok_cb1'),
    Clause('ok_cb2'),
    Clause('live_outside'),
    Clause('live_l1', ['live_w0']),
    Clause('live_w0', ['up_s2','live_w1']),
    Clause('live_w0', ['down_s2','live_w2']),
    Clause('live_w1', ['up_s1', 'live_w3']),
    Clause('live_w2', ['down_s1','live_w3' ]),
    Clause('live_l2', ['live_w4']),
    Clause('live_w4', ['up_s3','live_w3' ]),
    Clause('live_p_1', ['live_w3']),
    Clause('live_w3', ['live_w5', 'ok_cb1']),
    Clause('live_p_2', ['live_w6']),
    Clause('live_w6', ['live_w5', 'ok_cb2']),
    Clause('live_w5', ['live_outside']),
    Clause('lit_l1', ['light_l1', 'live_l1', 'ok_l1']),
    Clause('lit_l2', ['light_l2', 'live_l2', 'ok_l2']),
    Askable('up_s1'),
    Askable('down_s1'),
    Askable('up_s2'),
    Askable('down_s2'),
    Askable('up_s3'),
    Askable('down_s2')
])
# print(kb)
```

以下知识库在其预期解释中为假。其中一个子句有误；你能看出是哪一个吗？我们将展示如何调试它。

```
elect_bug = KB([
    Clause('light_l2'),
    Clause('ok_l1'),
    Clause('ok_l2'),
    Clause('ok_cb1'),
    Clause('ok_cb2'),
    Clause('live_outside'),
    Clause('live_p_2', ['live_w6']),
    Clause('live_w6', ['live_w5', 'ok_cb2']),
    Clause('light_l1'),
    Clause('live_w5', ['live_outside']),
    Clause('lit_l1', ['light_l1', 'live_l1', 'ok_l1']),
    Clause('lit_l2', ['light_l2', 'live_l2', 'ok_l2']),
    Clause('live_l1', ['live_w0']),
    Clause('live_w0', ['up_s2', 'live_w1']),
    Clause('live_w0', ['down_s2', 'live_w2']),
    Clause('live_w1', ['up_s3', 'live_w3']),
    Clause('live_w2', ['down_s1', 'live_w3']),
    Clause('live_l2', ['live_w4']),
    Clause('live_w4', ['up_s3', 'live_w3']),
    Clause('live_p_1', ['live_w3']),
    Clause('live_w3', ['live_w5', 'ok_cb1']),
    Askable('up_s1'),
    Askable('down_s1'),
    Askable('up_s2'),
    Clause('light_l2'),
    Clause('ok_l1'),
    Clause('light_l2'),
    Clause('ok_l1'),
    Clause('ok_l2'),
    Clause('ok_cb1'),
    Clause('ok_cb2'),
    Clause('live_outside'),
    Clause('live_p_2', ['live_w6']),
    Clause('live_w6', ['live_w5', 'ok_cb2']),
    Askable('down_s2'),
    Askable('up_s3'),
    Askable('down_s2')
])
# print(kb)
```

### 5.2 自底向上证明（含可询问项）

`fixed_point` 函数计算知识库 `kb` 的不动点。

```
from logicProblem import yes

def fixed_point(kb):
    """返回知识库 kb 的不动点。
    """
    fp = ask_askables(kb)
    added = True
    while added:
        added = False # 本轮迭代中有原子被添加到 fp 时为真
        for c in kb.clauses:
            if c.head not in fp and all(b in fp for b in c.body):
                fp.add(c.head)
                added = True
                kb.display(2,c.head,"因子句而添加到 fp",c)
    return fp

def ask_askables(kb):
    return {at for at in kb.askables if yes(input("Is "+at+" true? "))}
```

以下提供了一个简单的**单元测试**，默认使用知识库 `triv_KB`：

```
from logicProblem import triv_KB
def test(kb=triv_KB, fixedpt = {'i_am','i_think'}):
    fp = fixed_point(kb)
    assert fp == fixedpt, f"kb 给出结果 {fp}"
    print("通过单元测试")
if __name__ == "__main__":
    test()

from logicProblem import elect
# elect.max_display_level=3 # 提供详细跟踪
# fixed_point(elect)
```

**练习 5.1** 事先询问所有可询问项不太友好。实现一个“按需询问用户”的机制，使得只有在问题有用时才进行询问，并且不重复询问。例如，若有子句 $h \leftarrow a \wedge b \wedge c \wedge d \wedge e$，其中 $c$ 和 $e$ 是可询问项，则只有在 $a,b,d$ 都在不动点 $fp$ 中且它们之前未被询问过时，才需要询问 $c$ 和 $e$。只有当用户对 $c$ 回答“是”时，才需要询问可询问项 $e$。如果用户之前对 $e$ 的回答是“否”，则不需要询问可询问项 $c$。

这种形式的按需询问用户可能与遇到问题即询问的自顶向下解释器产生不同的问题集。请举出一个例子，说明它们询问的问题不同（两组问题都不互为子集）。

**练习 5.2** 此算法运行时间为 $O(n^2)$，其中 $n$ 是子句数量，并假设子句体的元素数量有界；每次迭代遍历所有子句，最坏情况下，每个子句都会进行一次迭代。可以通过创建一个索引（将原子映射到包含该原子作为体的子句集合）来实现 $O(n)$ 时间复杂度。请实现它。其复杂度作为 $n$ 和 $b$（子句体中原子的最大数量）的函数是什么？

**练习 5.3** 通过注意到子句体的每个元素只需要检查一次，可以实现比前一个问题中方法在渐进意义上（关于体中元素数量）更高效的算法。例如，子句 $a \leftarrow b \wedge c \wedge d$，只在 $b$ 被添加到 $fp$ 时才需要考虑。一旦 $b$ 被添加到 $fp$，如果 $c$ 已经在 $fp$ 中，我们知道只要 $d$ 被添加，就可以添加 $a$。请实现它。其复杂度作为 $n$ 和 $b$（子句体中原子的最大数量）的函数是什么？

### 5.3 自顶向下证明（含可询问项）

以下实现了命题确定性子句的自顶向下证明过程，如 Poole 和 Mackworth [2023] 第 5.3.2 节和图 5.4 所述。它通过遍历备选方案（使用 Python 的 `any`）实现“选择”，如果任一选择能导向证明则返回真。$prove(kb, goal)$ 用于从知识库 $kb$ 证明 $goal$，其中 $goal$ 是一个原子列表。如果 $kb \models goal$，则返回 $True$。$indent$ 用于显示代码（最初调用时无需使用非默认值）。

```
from logicProblem import yes

def prove(kb, ans_body, indent=""):
    """如果 kb |- ans_body 则返回 True
    ans_body 是待证明的原子列表
    """
    kb.display(2,indent,'yes <-',' & '.join(ans_body))
    if ans_body:
        selected = ans_body[0] # 从 ans_body 中选择第一个原子
        if selected in kb.askables:
            return (yes(input("Is "+selected+" true? "))
                    and prove(kb,ans_body[1:],indent+" "))
        else:
            return any(prove(kb,cl.body+ans_body[1:],indent+" ")
                       for cl in kb.clauses_for_atom(selected))
    else:
        return True  # 空体为真
```

以下提供了一个简单的**单元测试**，硬编码用于 `triv_KB`：

```
from logicProblem import triv_KB
def test():
    a1 = prove(triv_KB,['i_am'])
    assert a1, f"triv_KB 证明 i_am 得到 {a1}"
    a2 = prove(triv_KB,['i_smell'])
    assert not a2, f"triv_KB 证明 i_smell 得到 {a2}"
    print("通过单元测试")
if __name__ == "__main__":
    test()
# 尝试
from logicProblem import elect
# elect.max_display_level=3 # 提供详细跟踪
# prove(elect,['live_w6'])
# prove(elect,['lit_l1'])
```

**练习 5.4** 这段代码可能会多次重新询问同一问题。修改代码使其只询问一次问题并记住答案。同时实现一个函数来“忘记”答案。

**练习 5.5** 这里使用的是什么搜索方法？实现搜索接口，以便可以使用 *A** 等搜索算法。定义一个可采纳启发式函数，使其不总是为 0。

### 5.4 调试与解释

在此，我们修改自顶向下过程以构建一个证明树，该树可以被遍历用于解释和调试。
`prove_atom(kb,atom)` 返回从知识库 *kb* 证明 *atom* 的一个证明，其中证明是一个原子对，包含该原子和用于证明该原子的子句体中各元素的证明列表。`prove_body(kb,body)` 返回从知识库 *kb* 证明列表 *body* 的证明列表。*indent* 用于显示代码（最初无需使用非默认值）。

```
# logicExplain.py — 确定性子句的解释性证明过程
from logicProblem import yes # 用于询问用户

def prove_atom(kb, atom, indent=""):
   """返回一个 (atom, proofs) 对，其中 proofs 是用于证明 atom 的子句体各元素的证明列表。
   """
   kb.display(2,indent, 'proving',atom)
   if atom in kb.askables:
       if yes(input("Is "+atom+" true? ")):
           return (atom,"answered")
       else:
           return "fail"
   else:
       for cl in kb.clauses_for_atom(atom):
           kb.display(2,indent,"trying",atom,'<-', ' & '.join(cl.body))
           pr_body = prove_body(kb, cl.body, indent)
           if pr_body != "fail":
               return (atom, pr_body)
       return "fail"

def prove_body(kb, ans_body, indent=""):
```## 5. 命题与推理

```python
"""返回证明树，如果知识库 `kb` 能推导出 `ans_body`；如果无法证明，则返回 "fail"。
`ans_body` 是一个原子列表，代表需要被证明的子句体。
"""
proofs = []
for atom in ans_body:
    proof_at = prove_atom(kb, atom, indent+" ")
    if proof_at == "fail":
        return "fail" # 如果任何证明失败，则整体失败
    else:
        proofs.append(proof_at)
return proofs
```

以下提供了一个简单的单元测试，它针对 `triv_KB` 是硬编码的：

交互函数 `interact(kb)` 为一个知识库 `kb` 提供了交互式界面来探索其证明。用户可以请求证明某个原子，也可以询问一个原子是如何被证明的。

要询问证明过程，必须有一个当前存在证明的原子。初始时，该原子是用户询问的那个原子。当用户输入 “how n” 时，当前原子会变为用于证明（之前的）当前原子的子句体中的第 n 个元素。命令 “up” 会使当前原子变回包含（之前的）当前原子的规则的头部原子。因此，“how n” 命令在证明树中向下移动，而 “up” 命令向上移动，允许用户探索完整的证明过程。

```python
from logicProblem import triv_KB
def test():
    a1 = prove_atom(triv_KB,'i_am')
    assert a1, f"triv_KB 证明 i_am 返回了 {a1}"
    a2 = prove_atom(triv_KB,'i_smell')
    assert a2=="fail", "triv_KB 证明 i_smell 返回了 {a2}"
    print("通过单元测试")

if __name__ == "__main__":
    test()

# 试运行
from logicProblem import elect, elect_bug
# elect.max_display_level=3 # 提供详细跟踪
# prove_atom(elect, 'live_w6')
# prove_atom(elect, 'lit_l1')
```

```python
helptext = """命令如下：
ask atom  询问某个原子是否有证明（原子名不加引号）
how       显示用于证明当前原子的子句
how n     显示用于证明子句体中第 n 个元素的子句
up        在证明树中向上移动，探索证明的其他部分
kb        打印知识库
quit      退出本次交互（并返回 Python 环境）
help      显示此帮助文本
"""
```

## 5.4. 调试与解释

```python
def interact(kb):
    going = True
    ups = []   # 用于向上移动的栈
    proof="fail" # 初始时没有证明
    while going:
        inp = input("logicExplain: ")
        inps = inp.split(" ")
        try:
            command = inps[0]
            if command == "quit":
                going = False
            elif command == "ask":
                proof = prove_atom(kb, inps[1])
                if proof == "fail":
                    print("失败")
                else:
                    print("是的")
            elif command == "how":
                if proof=="fail":
                    print("没有证明")
                elif len(inps)==1:
                    print_rule(proof)
                else:
                    try:
                        ups.append(proof)
                        proof = proof[1][int(inps[1])] # 规则中的第 n 个参数
                        print_rule(proof)
                    except:
                        print('在 "how n" 中，n 必须是 0 到',len(proof[1])-1,"之间的数字。")
            elif command == "up":
                if ups:
                    proof = ups.pop()
                else:
                    print("没有规则可以向上返回。")
                print_rule(proof)
            elif command == "kb":
                print(kb)
            elif command == "help":
                print(helptext)
            else:
                print("未知命令：", inp)
                print("输入 help 查看帮助")
        except:
            print("未知命令：", inp)
            print("输入 help 查看帮助")
```

```python
def print_rule(proof):
    (head,body) = proof
    if body == "answered":
        print(head,"被回答为是")
    elif body == []:
        print(head,"是一个事实")
    else:
        print(head,"<-")
        for i,a in enumerate(body):
            print(i,":",a[0])

# 试运行
# interact(elect)
# elect_bug 中哪个子句是错误的？试试：
# interact(elect_bug)
# logicExplain: ask lit_l1
```

以下展示了知识库 `elect` 的一次交互过程：

```
>>> interact(elect)
logicExplain: ask lit_l1
Is up_s2 true? no
Is down_s2 true? yes
Is down_s1 true? yes
yes
logicExplain: how
lit_l1 <-
0 : light_l1
1 : live_l1
2 : ok_l1
logicExplain: how 1
live_l1 <-
0 : live_w0
logicExplain: how 0
live_w0 <-
0 : down_s2
1 : live_w2
logicExplain: how 0
down_s2 was answered yes
logicExplain: up
live_w0 <-
0 : down_s2
1 : live_w2
logicExplain: how 1
live_w2 <-
0 : down_s1
1 : live_w3
```

```
python
logicExplain: quit
>>>
```

### 练习 5.6
上述代码仅探索一个证明——找到的第一个证明。请修改代码以列举所有证明树（通过返回所有证明树的列表，或者更好的是，使用 `yield`）。在用户界面中添加 “retry” 命令，以尝试另一个证明。

### 5.5 可假设原子
原子 *a* 可以通过在知识库中包含 *Assumable(a)* 来使其成为可假设的。一个可以包含可假设原子的知识库使用 *KBA* 声明。

```python
from logicProblem import Clause, Askable, KB, yes

class Assumable(object):
    """一个可询问的原子"""

    def __init__(self,atom):
        """子句，头部为 atom，体部为原子列表"""
        self.atom = atom

    def __str__(self):
        """返回子句的字符串表示。
        """
        return "可假设的 " + self.atom + "。"

class KBA(KB):
    """一个可以包含可假设原子的知识库"""
    def __init__(self,statements):
        self.assumables = [c.atom for c in statements if isinstance(c, Assumable)]
        KB.__init__(self,statements)
```

自顶向下 Horn 子句解释器 `prove_all_ass` 返回一个可假设原子集合的列表，这些集合蕴含着 `ans_body`。该列表将包含所有最小的可假设原子集合，但如果通过不同的证明能够生成，也可能包含非最小集合和重复集合。集合 `assumed` 是已假设的可假设原子集合。

```python
def prove_all_ass(self, ans_body, assumed=set()):
    """返回一个可假设原子集合的列表，该列表扩展了 `assumed`，
    并能从 `self` 中蕴含 `ans_body`。
    `ans_body` 是一个原子列表（它是答案子句的体）。
    `assumed` 是已假设的可假设原子集合
    """
    if ans_body:
        selected = ans_body[0] # 从 ans_body 中选择第一个原子
        if selected in self.askables:
            if yes(input("Is "+selected+" true? ")):
                return self.prove_all_ass(ans_body[1:],assumed)
            else:
                return [] # 没有答案
        elif selected in self.assumables:
            return self.prove_all_ass(ans_body[1:],assumed|{selected})
        else:
            return [ass
                    for cl in self.clauses_for_atom(selected)
                    for ass in
                        self.prove_all_ass(cl.body+ans_body[1:],assumed)
                    ] # 为每个头部为 selected 的子句返回的答案取并集
    else: # 空体
        return [assumed] # 一个答案

def conflicts(self):
    """返回一个最小冲突的列表"""
    return minsets(self.prove_all_ass(['false']))
```

给定一个集合列表，`minsets` 返回该列表中的最小集合列表。例如，`minsets([{2,3,4}, {2,3}, {6,2,3}, {2,3}, {2,4,5}])` 返回 `[{2,3}, {2,4,5}]`。

```python
def minsets(ls):
    """`ls` 是一个集合列表
    返回 `ls` 中的最小集合列表
    """
    ans = [] # 已知为最小的元素
    for c in ls:
        if not any(c1<c for c1 in ls) and not any(c1 <= c for c1 in ans):
            ans.append(c)
    return ans
```

```python
# minsets([{2, 3, 4}, {2, 3}, {6, 2, 3}, {2, 3}, {2, 4, 5}])
```

警告：`minsets` 适用于集合列表或（冻结）集合的集合，但它不适用于集合的生成器（因为 `ls` 在循环中被引用）。例如，尝试预测然后测试：

`minsets(e for e in [{2, 3, 4}, {2, 3}, {6, 2, 3}, {2, 3}, {2, 4, 5}])`

诊断可以从（最小的）冲突构造出来。即使存在非最小冲突，此方法也适用，但效率较低。

```python
def diagnoses(cons):
    """`cons` 是一个（最小的）冲突列表。
    返回一个诊断列表。"""
    if cons == []:
        return [[]]
    ...
```

https://aipython.org

版本 0.9.12

2024年1月18日

#### 练习 5.8
实现 `explanals(self,body)`，其中 `body` 是一个原子列表，它返回 `body` 的最小解释列表。这不需要修改 `prove_all_ass`。

#### 练习 5.9
实现 `explanals`，如前一题所述，使其永远不会生成非最小的解释。提示：修改 `prove_all_ass`，以实现对假设数量的迭代加深，同时生成冲突和解释，并尽可能早地进行剪枝。

### 5.6 失败即否定
原子 `a` 的否定在 `body` 中写作 `Not(a)`。

```
logicNegation.py — 命题逻辑的失败即否定
from logicProblem import KB, Clause, Askable, yes

class Not(object):
    def __init__(self, atom):
        self.theatom = atom

    def atom(self):
        return self.theatom

    def __repr__(self):
        return f"Not({self.theatom})"
```

使用失败即否定进行证明 (`prove_naf`) 类似于 `prove`，但有一个额外情况来处理 `Not`：

```
logicNegation.py — (续)
def prove_naf(kb, ans_body, indent=""):
    """ 使用失败即否定和可询问项进行证明
    如果 kb |- ans_body 则返回 True
    ans_body 是要被证明的原子列表
    """
    kb.display(2,indent,'yes <-', '& '.join(str(e) for e in ans_body))
    if ans_body:
        selected = ans_body[0] # 从 ans_body 中选择第一个原子
        if isinstance(selected, Not):
            kb.display(2,indent,f"正在证明 {selected.atom()}")
            if prove_naf(kb, [selected.atom()], indent):
                kb.display(2,indent,f"{selected.atom()} 成功，因此 Not({selected.atom()}) 失败")
                return False
            else:
                kb.display(2,indent,f"{selected.atom()} 失败，因此 Not({selected.atom()}) 成功")
                return prove_naf(kb, ans_body[1:],indent+" ")
        if selected in kb.askables:
            return (yes(input("Is "+selected+" true? "))
                    and prove_naf(kb,ans_body[1:],indent+" "))
        else:
            return any(prove_naf(kb,cl.body+ans_body[1:],indent+" ")
                       for cl in kb.clauses_for_atom(selected))
    else:
        return True  # 空体为真
```

测试用例：

```
triv_KB_naf = KB([
    Clause('i_am', ['i_think']),
    Clause('i_think'),
    Clause('i_smell', ['i_am', Not('dead')]),
    Clause('i_bad', ['i_am', Not('i_think')])
    ])

triv_KB_naf.max_display_level = 4
def test():
    a1 = prove_naf(triv_KB_naf,['i_smell'])
    assert a1, f"triv_KB_naf 证明 i_smell 的结果为 {a1}"
    a2 = prove_naf(triv_KB_naf,['i_bad'])
    assert not a2, f"triv_KB_naf 证明 i_bad 的结果为 {a2}"
    print("单元测试通过")
if __name__ == "__main__":
    test()
```

关于度假海滩的默认推理（来自 Poole 和 Mackworth [2023] 的示例 5.28）：

```
beach_KB = KB([
    Clause('away_from_beach', [Not('on_beach')]),
    Clause('beach_access', ['on_beach', Not('ab_beach_access')]),
    Clause('swim_at_beach', ['beach_access', Not('ab_swim_at_beach')]),
    Clause('ab_swim_at_beach', ['enclosed_bay', 'big_city',
        Not('ab_no_swimming_near_city')]),
    Clause('ab_no_swimming_near_city', ['in_BC', Not('ab_BC_beaches')])
    ])

# prove_naf(beach_KB, ['away_from_beach'])
# prove_naf(beach_KB, ['beach_access'])
# beach_KB.add_clause(Clause('on_beach',[]))
# prove_naf(beach_KB, ['away_from_beach'])
# prove_naf(beach_KB, ['swim_at_beach'])
# beach_KB.add_clause(Clause('enclosed_bay',[]))
# prove_naf(beach_KB, ['swim_at_beach'])
# beach_KB.add_clause(Clause('big_city',[]))
# prove_naf(beach_KB, ['swim_at_beach'])
# beach_KB.add_clause(Clause('in_BC',[]))
# prove_naf(beach_KB, ['swim_at_beach'])
```

# ## 确定性规划

### ## 6.1 表示动作和规划问题

一个动作的 STRIPS 表示包含：

- 动作的名称
- 前提条件：一个 *特征:值* 对的字典，指定了要使该动作可行，特征必须具有该值。
- 效果：一个 *特征:值* 对的字典，这些对由该动作变为真。具体来说，字典中的特征在动作之后具有相应的值（而不是其先前的值），而不在字典中的特征保留其旧值。

具体来说，字典中的特征在动作之后具有相应的值（而不是其先前的值），而不在字典中的特征保留其旧值。

```
python
# stripsProblem.py — 动作的 STRIPS 表示
class Strips(object):
    def __init__(self, name, preconds, effects, cost=1):
        """
        定义动作的 STRIPS 表示：
        * name 是动作的名称
        * preconds（前提条件）是一个特征:值字典，该字典必须满足
          动作才能被执行
        * effects 是一个特征:值映射，该动作使其为真。该动作更改此处指定的任何特征的值，
          并保持其他特征不变。
        * cost 是动作的成本
        """
        self.name = name
        self.preconds = preconds
        self.effects = effects
        self.cost = cost

    def __repr__(self):
        return self.name
```

一个 STRIPS 域包含：

- 一个字典，将每个特征映射到该特征的一组可能值。
- 一组动作，每个动作使用 `Strips` 类表示。

```
python
stripsProblem.py — (续)
class STRIPS_domain(object):
    def __init__(self, feature_domain_dict, actions):
        """问题域
        feature_domain_dict 是一个特征:域字典，
        将每个特征映射到其定义域
        actions
        """
        self.feature_domain_dict = feature_domain_dict
        self.actions = actions
```

一个规划问题包含一个规划域、一个初始状态和一个目标。目标不需要完全指定最终状态。

```
python
stripsProblem.py — (续)
class Planning_problem(object):
    def __init__(self, prob_domain, initial_state, goal):
        """
        一个规划问题包含
        * 一个规划域
        * 初始状态
        * 一个目标
        """
        self.prob_domain = prob_domain
        self.initial_state = initial_state
        self.goal = goal
```

### ## 6.1.1 机器人配送域

以下指定了第 6.1 节（如图 6.1 所示）的机器人配送域。

```
python
stripsProblem.py — (续)
boolean = {False, True}
delivery_domain = STRIPS_domain(
```

#### 6.1.2 积木世界

积木世界由积木和一张桌子组成。每个积木可以放在桌子上或另一个积木上。一个积木上只能放一个其他积木。图6.2展示了3个状态以及它们之间的一些动作。一个状态由两个特征定义：

-   `on`，其中 \( on(x) = y \) 表示积木 \( x \) 在积木或桌子 \( y \) 上
-   `clear`，其中 \( clear(x) = True \) 表示积木 \( x \) 上面没有任何东西。

有一个带参数的动作：

-   \( move(x,y,z) \) 将积木 \( x \) 从 \( y \) 移动到 \( z \)，其中 \( y \) 和 \( z \) 可以是积木或桌子。
桌子是特例，因为积木需要是空闲的（`clear`），但桌子总有空间再放一个积木。

```python
### blocks world
def move(x,y,z):
    """string for the 'move' action"""
    return 'move_'+x+'_from_'+y+'_to_'+z
def on(x):
    """string for the 'on' feature"""
    return x+'_is_on'
def clear(x):
    """string for the 'clear' feature"""
    return 'clear_'+x
def create_blocks_world(blocks = {'a','b','c','d'}):
    blocks_and_table = blocks | {'table'}
    stmap = {Strips(move(x,y,z),{on(x):y, clear(x):True, clear(z):True},
                         {on(x):z, clear(y):True, clear(z):False)})
             for x in blocks
             for y in blocks_and_table
            for z in blocks
            if x!=y and y!=z and z!=x}
    stmap.update({Strips(move(x,y,'table'), {on(x):y, clear(x):True},
                         {on(x):'table', clear(y):True)})
             for x in blocks
             for y in blocks
            if x!=y})
    feature_domain_dict = {on(x):blocks_and_table-{x} for x in blocks}
    feature_domain_dict.update({clear(x):boolean for x in blocks_and_table})
    return STRIPS_domain(feature_domain_dict, stmap)
```

问题 *blocks1* 是一个经典例子，有3个积木，目标包含两个条件。参见图6.3。这个例子很有挑战性，因为你不能先实现一个目标再实现另一个；无论你先实现哪一个，都必须撤销它才能实现第二个目标。

```python
blocks1dom = create_blocks_world({'a','b','c'})
blocks1 = Planning_problem(blocks1dom,
    {on('a'):'table', clear('a'):True,
     on('b'):'c', clear('b'):True,
     on('c'):'table', clear('c'):False}, # initial state
    {on('a'):'b', on('c'):'a'}) #goal
```

问题 *blocks2* 是反转一个4层高的塔。

```python
blocks2dom = create_blocks_world({'a','b','c','d'})
tower4 = {clear('a'):True, on('a'):'b',
          clear('b'):False, on('b'):'c',
          clear('c'):False, on('c'):'d',
          clear('d'):False, on('d'):'table',
          clear('table'):True}
blocks2 = Planning_problem(blocks2dom, tower4,
           {on('d'):'a', on('c'):'d',
            on('b'):'c', on('a'):'b'})
```

图6.3：积木问题 blocks1

```python
clear('d'):False, on('d'):'table'}
blocks2 = Planning_problem(blocks2dom,
    tower4, # initial state
    {on('d'):'c',on('c'):'b',on('b'):'a'}) #goal
```

问题 blocks3 是将一个4层塔底部的积木移到顶部。

```python
blocks3 = Planning_problem(blocks2dom,
    tower4, # initial state
    {on('d'):'a', on('a'):'b', on('b'):'c'}) #goal
```

练习6.1 用以下问题建模：给定一个由4个积木组成的塔（a在b上，b在c上，c在d上，d在桌子上），目标是得到一个新的塔，原来的顶部积木在最底部（b在c上，c在d上，d在a上）。不要将桌子包含在你的目标中（目标不关心a是否在桌子上）。[在运行程序之前，估计解决这个问题需要多少步。] 最优规划器需要多少步？

练习6.2 将领域建模，使 on(x,y) 成为一个布尔特征，当x在y上时为True。状态的表示需要包含“on”为假的事实吗？为什么需要或不需要？（注意，这可能取决于规划器；请针对特定规划器写出你的答案。）

练习6.3 是否可以不使用 `clear` 来表示问题，其中 `clear(x)` 意味着x上没有任何东西。更改积木世界的定义，使其不使用 `clear`，而是使用 `on` 为假来替代。这对于任何规划器来说是否效果更好？

### 6.2 前向规划

> 要运行此演示，在 "aipython" 文件夹中，加载 "stripsForwardPlanner.py"，然后将文件底部注释掉的示例查询复制并粘贴。

在前向规划器中，节点是一个状态。状态由一个赋值（一个变量:值的字典）组成。为了能够进行多路径剪枝，我们需要定义一个哈希函数和状态之间的相等性判断。

### 6.2. 前向规划

```python
stripsForwardPlanner.py — Forward Planner with STRIPS actions

from searchProblem import Arc, Search_problem
from stripsProblem import Strips, STRIPS_domain

class State(object):
    def __init__(self,assignment):
        self.assignment = assignment
        self.hash_value = None
    def __hash__(self):
        if self.hash_value is None:
            self.hash_value = hash(frozenset(self.assignment.items()))
        return self.hash_value
    def __eq__(self,st):
        return self.assignment == st.assignment
    def __str__(self):
        return str(self.assignment)
```

为了定义一个搜索问题（第41页），我们需要定义目标条件、起始节点、相邻节点和（可选的）一个启发式函数。这里 *零* 是默认的启发式函数。

```python
stripsForwardPlanner.py — (continued)

def zero(*args,**nargs):
    """always returns 0"""
    return 0

class Forward_STRIPS(Search_problem):
    """A search problem from a planning problem where:
    * a node is a state object.
    * the dynamics are specified by the STRIPS representation of actions
    """
    def __init__(self, planning_problem, heur=zero):
        """creates a forward search space from a planning problem.
        heur(state,goal) is a heuristic function,
            an underestimate of the cost from state to goal, where
            both state and goals are feature:value dictionaries.
        """
        self.prob_domain = planning_problem.prob_domain
        self.initial_state = State(planning_problem.initial_state)
        self.goal = planning_problem.goal
        self.heur = heur

    def is_goal(self, state):
        """is True if node is a goal.

        Every goal feature has the same value in the state and the goal."""
        return all(state.assignment[prop]==self.goal[prop]
                   for prop in self.goal)

    def start_node(self):
        """returns start node"""
``````
def dist(loc1, loc2):
    """返回从地点 loc1 到 loc2 的距离
    """
    if loc1==loc2:
        return 0
    if {loc1,loc2} in [{'cs','lab'},{'mr','off'}]:
        return 2
    else:
        return 1

def h1(state,goal):
    """ 到目标地点的距离，如果存在的话"""
    if 'RLoc' in goal:
        return dist(state['RLoc'], goal['RLoc'])
    else:
        return 0

def h2(state,goal):
    """ 到咖啡店的距离加上取咖啡和送达咖啡的距离
    """
    if ('SWC' in goal and goal['SWC']==False
        and state['SWC']==True
        and state['RHC']==False):
        return dist(state['RLoc'],'cs')+3
    else:
        return 0

def maxh(*heuristics):
    """返回一个新的启发式函数，该函数是传入的启发式函数值中的最大值。
    heuristics 是必须为启发式函数的参数列表。
    """
    # return lambda state,goal: max(h(state,goal) for h in heuristics)
    def newh(state,goal):
        return max(h(state,goal) for h in heuristics)
    return newh
```

以下展示了使用启发式函数和不使用启发式函数运行该示例的情况。

```
##### 前向规划器 #####
from searchMPP import SearcherMPP
from stripsForwardPlanner import Forward_STRIPS
import stripsProblem

def test_forward_heuristic(thisproblem=stripsProblem.problem1):
    print("\n****** 无启发式的前向搜索")
    print(SearcherMPP(Forward_STRIPS(thisproblem)).search())

    print("\n****** 使用启发式 h1 的前向搜索")
    print(SearcherMPP(Forward_STRIPS(thisproblem,h1)).search())

    print("\n****** 使用启发式 h2 的前向搜索")
    print(SearcherMPP(Forward_STRIPS(thisproblem,h2)).search())

    print("\n****** 同时使用启发式 h1 和 h2 的前向搜索")
    print(SearcherMPP(Forward_STRIPS(thisproblem,maxh(h1,h2))).search())

if __name__ == "__main__":
    test_forward_heuristic()
```

以下是一些可供尝试的测试用例。

```
# SearcherMPP(Forward_STRIPS(stripsProblem.problem1)).search() #使用 MPP 的 A* 算法
# DF_branch_and_bound(Forward_STRIPS(stripsProblem.problem1),10).search()
#    #分支定界法
# 要找到多个计划：
# s1 = SearcherMPP(Forward_STRIPS(stripsProblem.problem1)) #A* 算法
# s1.search() #找到另一个计划
```

## 6.2. 前向规划

#### 6.2.1 为规划器定义启发式函数

每个规划领域都需要其自己的启发式函数。如果你改变了动作，就需要重新考虑启发式函数，因为可能存在成本更低的路径，这可能会使启发式函数变得不可接受。

以下是为咖啡配送规划领域定义启发式函数的示例。首先我们定义两个地点之间的距离，这被用于启发式函数。

注意，当前状态是一个完整的描述；每个特征都有一个值。然而，目标状态不必完整；它不需要为每个特征定义值。在检查目标中某个特征的值之前，启发式函数需要定义该特征是否在目标中被定义。

一组可接受启发式函数的最大值也是一个可接受的启发式函数。函数 `maxh` 以多个启发式函数作为参数，并返回一个新的启发式函数，该函数取这些启发式函数值中的最大值。例如，`h1` 和 `h2` 是启发式函数，因此 `maxh(h1,h2)` 也是。`maxh` 可以接受任意数量的参数。

练习 6.4： 对于多种不同的初始状态/目标组合，分别测试仅使用启发式函数 `h1`、仅使用 `h2` 以及同时使用两者的前向规划器。解释为什么每一种情况会剪枝搜索空间，或者为什么不会剪枝。

练习 6.5： 创建一个比 `maxh(h1,h2)` 更好的启发式函数。在多种不同的问题上测试它。特别地，尝试包含以下成本：

-   i) `h3` 与 `h2` 类似，但也考虑了 `Rloc` 在目标中的情况。
-   ii) `h4` 使用到邮件室的距离，加上取邮件和送达邮件的距离（如果机器人需要取送邮件）。
-   iii) `h5` 用于目标是机器人拥有邮件的情况，然后到达目标目的地（如果存在）。

练习 6.6： 为积木世界（blocks world）创建一个可接受的启发式函数。

## 6.3. 回归规划

> 要运行演示程序，请在 “aipython” 文件夹中，加载 “stripsRegressionPlanner.py”，并复制粘贴该文件底部的注释掉的示例查询。

在回归规划器中，节点是一个需要实现的子目标。一个 `Subgoal` 对象由一个赋值（assignment）组成，赋值是一个变量:值字典。我们使其可哈希，以便多路径剪枝能够工作。哈希值仅在必要时计算（且仅计算一次）。

```python
from searchProblem import Arc, Search_problem

class Subgoal(object):
    def __init__(self,assignment):
        self.assignment = assignment
        self.hash_value = None
    def __hash__(self):
        if self.hash_value is None:
            self.hash_value = hash(frozenset(self.assignment.items()))
        return self.hash_value
    def __eq__(self,st):
        return self.assignment == st.assignment
    def __str__(self):
        return str(self.assignment)
```

回归搜索以子目标作为节点。初始节点是规划器的顶层目标。搜索的目标（搜索可以停止的地方）是一个在初始状态中成立的子目标。

```python
from stripsForwardPlanner import zero

class Regression_STRIPS(Search_problem):
    """一个搜索问题，其中：
    * 节点是一个需要实现的目标，由一组命题表示。
    * 动力学由动作的 STRIPS 表示指定
    """

    def __init__(self, planning_problem, heur=zero):
        """从规划问题创建一个回归搜索空间。
        heur(state,goal) 是一个启发式函数；
            是从 state 到 goal 成本的低估，其中
            state 和 goals 都是特征:值字典
        """
        self.prob_domain = planning_problem.prob_domain
        self.top_goal = Subgoal(planning_problem.goal)
        self.initial_state = planning_problem.initial_state
        self.heur = heur

    def is_goal(self, subgoal):
        """如果子目标在初始状态中为真，则找到了一条路径"""
        goal_asst = subgoal.assignment
        return all(self.initial_state[g]==goal_asst[g]
                   for g in goal_asst)

    def start_node(self):
        """起始节点是顶层目标"""
        return self.top_goal

    def neighbors(self,subgoal):
        """返回此问题中子目标邻居的弧列表"""
        goal_asst = subgoal.assignment
        return [ Arc(subgoal, self.weakest_precond(act,goal_asst),
                     act.cost, act)
                 for act in self.prob_domain.actions
                 if self.possible(act,goal_asst)]

    def possible(self,act,goal_asst):
        """如果动作 act 有可能实现 goal_asst，则返回 True。
        该动作实现了效果集中的一个元素，
        并且该动作没有删除需要实现的任何内容，
        并且前提条件与需要实现的其它子目标一致
        """
        return ( any(goal_asst[prop] == act.effects[prop]
                    for prop in act.effects if prop in goal_asst)
               and all(goal_asst[prop] == act.effects[prop]
                       for prop in act.effects if prop in goal_asst)
               and all(goal_asst[prop]== act.preconds[prop]
                       for prop in act.preconds if prop not in act.effects
                       and prop in goal_asst)
               )

    def weakest_precond(self,act,goal_asst):
        """返回必须为真以使 goal_asst 在动作 act 执行后成立的子目标。
        应该是：act.preconds | (goal_asst - act.effects)
        """
        new_asst = act.preconds.copy()
        for g in goal_asst:
            if g not in act.effects:
                new_asst[g] = goal_asst[g]
        return Subgoal(new_asst)

    def heuristic(self,subgoal):
        """在回归规划器中，节点是一个子目标。
```

该启发式是对从初始状态到子目标所需成本的（下）估计。

```
return self.heur(self.initial_state, subgoal.assignment)
```

```
from searchBranchAndBound import DF_branch_and_bound
from searchMPP import SearcherMPP
import stripsProblem

# SearcherMPP(Regression_STRIPS(stripsProblem.problem1)).search() #A* with MPP
#
DF_branch_and_bound(Regression_STRIPS(stripsProblem.problem1),10).search() #B&B
```

**练习 6.7** 多重路径剪枝可以用于剪枝不止当前节点。具体来说，如果当前节点包含的条件比一个先前访问过的节点更多，那么它可以被剪枝。例如，如果已经访问过 $\{a : True, b : False\}$，那么任何是其超集的节点，例如 $\{a : True, b : False, d : True\}$，就不需要再扩展。如果更简单的子目标无法导致解决方案，那么更复杂的子目标也无法导致。实现这个更严格的剪枝。（提示：这可能需要对搜索器进行修改。）

**练习 6.8** 根据对领域的了解，某些变量赋值可能是永远无法实现的。例如，当有邮件等待时，机器人不可能正拿着邮件（假设它最初没有拿邮件）。如果没有任何可能的（可达的）状态能包含某个（部分）变量的赋值，那么该赋值就是不兼容的。例如，$\{'MW' : True, 'RHM' : True\}$ 就是一个不兼容的赋值。这些信息对规划器来说可能很有用；试图同时实现这些不兼容的赋值是没有意义的。定义一个 *STRIPS_domain* 的子类，使其能接受一个不兼容赋值列表。修改回归规划器代码以使用这样一个不兼容赋值列表。给出一个搜索空间因此变小的例子。

**练习 6.9** 在完成上一个练习后，为积木世界设计不兼容赋值。（这应该会带来显著的搜索改进。）

#### 6.3.1 为回归规划器定义启发式

回归规划器可以使用与前向规划器相同的启发式函数。然而，一个启发式对前向规划器有用并不意味着它对回归规划器也有用，反之亦然。你应该通过实验来验证相同的启发式是否同时适用于回归规划器和前向规划器。

以下代码使用与前向规划器相同的示例，分别测试有和无前向规划器启发式的回归规划器：

```
##### Regression Planner
from stripsRegressionPlanner import Regression_STRIPS

def test_regression_heuristic(thisproblem=stripsProblem.problem1):
    print("\n***** REGRESSION NO HEURISTIC")
    print(SearcherMPP(Regression_STRIPS(thisproblem)).search())

    print("\n***** REGRESSION WITH HEURISTICs h1 and h2")
    print(SearcherMPP(Regression_STRIPS(thisproblem,maxh(h1,h2))).search())

if __name__ == "__main__":
    test_regression_heuristic()
```

**练习 6.10** 尝试分别使用仅 *h1* 和仅 *h2*（定义在 6.2.1 节）的启发式函数的回归规划器。解释每个启发式如何剪枝搜索空间或不剪枝。

**练习 6.11** 创建一个比 6.2.1 节定义的 *heuristic_fun* 更好的启发式函数。

### 6.4 将规划作为约束满足问题（CSP）解决

> 要运行该演示，在文件夹 "aipython" 中，加载 "stripsCSPPlanner.py"，然后将文件底部注释掉的示例查询复制粘贴。这假设你使用 Python 3。

这里我们实现 CSP 规划器，假设每一步只有一个动作。这会创建一个 CSP，可以使用任何 CSP 算法来求解（例如，随机局部搜索或带域分割的弧一致性）。
这假设与之前相同的动作表示；我们不考虑分解的动作（动作特征），也不实现状态约束。

```
____________________stripsCSPPlanner.py — CSP planner where actions are represented using STRIPS ____________________
from cspProblem import Variable, CSP, Constraint

class CSP_from_STRIPS(CSP):
    """A CSP where:
    * CSP variables are constructed for each feature and time, and each
        action and time
    * the dynamics are specified by the STRIPS representation of actions
    """

    def __init__(self, planning_problem, number_stages=2):
        prob_domain = planning_problem.prob_domain
        initial_state = planning_problem.initial_state
        goal = planning_problem.goal
        # self.action_vars[t] is the action variable for time t
        self.action_vars = [Variable(f"Action{t}", prob_domain.actions)
                            for t in range(number_stages)]
        # feat_time_var[f][t] is the variable for feature f at time t
        feat_time_var = {feat: [Variable(f"{feat}_{t}",dom)
                                for t in range(number_stages+1)]
                         for (feat,dom) in
                         prob_domain.feature_domain_dict.items()}

        # initial state constraints:
        constraints = [Constraint((feat_time_var[feat][0],), is_(val))
                       for (feat,val) in initial_state.items()]

        # goal constraints on the final state:
        constraints += [Constraint((feat_time_var[feat][number_stages],),
                                   is_(val))
                        for (feat,val) in goal.items()]

        # precondition constraints:
        constraints += [Constraint((feat_time_var[feat][t],
                                    self.action_vars[t]),
                                   if_(val,act)) # feat@t==val if action@t==act
                        for act in prob_domain.actions
                        for (feat,val) in act.preconds.items()
                        for t in range(number_stages)]

        # effect constraints:
        constraints += [Constraint((feat_time_var[feat][t+1],
                                    self.action_vars[t]),
                                   if_(val,act)) # feat@t+1==val if
                                                  # action@t==act
                        for act in prob_domain.actions
                        for feat,val in act.effects.items()
                        for t in range(number_stages)]
        # frame constraints:
        constraints += [Constraint((feat_time_var[feat][t],
                                    self.action_vars[t],
                                    feat_time_var[feat][t+1]),
                                   eq_if_not_in_({act for act in
                                                  prob_domain.actions
                                                  if feat in act.effects}))
                        for feat in prob_domain.feature_domain_dict
                        for t in range(number_stages) ]
        variables = set(self.action_vars) | {feat_time_var[feat][t]
                                             for feat in
                                             prob_domain.feature_domain_dict
                                             for t in range(number_stages+1)}
        CSP.__init__(self, "CSP_from_Strips", variables, constraints)

    def extract_plan(self,soln):
        return [soln[a] for a in self.action_vars]
```

以下方法返回可以应用于特定环境的函数。

例如，is_(3) 返回一个函数，当将其应用于 3 时返回 True，当应用于任何其他值时返回 False。因此 *is\_(3)(3)* 返回 *True*，而 *is\_(3)(7)* 返回 *False*。
注意下划线（"_"）是函数名的一部分；这里我们使用一个约定，即它是一个返回函数的函数。这里用两种不同风格定义了 *is\_* 和 *if\_*；返回由 *lambda* 定义的函数等同于返回内嵌函数，只不过内嵌函数有一个名字。内嵌函数也可以有文档字符串。

```
python
# stripsCSPlanner.py — (continued)
def is_(val):
    """returns a function that is true when it is it applied to val."""
    #return lambda x: x == val
    def is_fun(x):
        return x == val
    is_fun.__name__ = f"value_is_{val}"
    return is_fun

def if_(v1,v2):
    """if the second argument is v2, the first argument must be v1"""
    #return lambda x1,x2: x1==v1 if x2==v2 else True
    def if_fun(x1,x2):
        return x1==v1 if x2==v2 else True
    if_fun.__name__ = f"if x2 is {v2} then x1 is {v1}"
    return if_fun

def eq_if_not_in_(actset):
    """first and third arguments are equal if action is not in actset"""
    # return lambda x1, a, x2: x1==x2 if a not in actset else True
    def eq_if_not_fun(x1, a, x2):
        return x1==x2 if a not in actset else True
    eq_if_not_fun.__name__ = f"first and third arguments are equal if action is not in {actset}"
    return eq_if_not_fun
```

综合起来，该函数返回一个动作列表，该列表在给定规划水平（horizon）下为问题 *prob* 提供了一个解决方案。如果你想要的不仅仅是返回动作列表，你可能希望它返回完整的解决方案。或者甚至枚举所有解决方案（通过使用 *Search\_with\_AC\_from\_CSP*）。

```
python
# stripsCSPlanner.py — (continued)
def con_plan(prob,horizon):
    """finds a plan for problem prob given horizon."""
    csp = CSP_from_STRIPS(prob, horizon)
    sol = Con_solver(csp).solve_one()
    return csp.extract_plan(sol) if sol else sol
```

```python
from searchGeneric import Searcher
from cspConsistency import Search_with_AC_from_CSP, Con_solver
from stripsProblem import Planning_problem
import stripsProblem

# 问题 0
# con_plan(stripsProblem.problem0,1) # 应该会成功吗？
# con_plan(stripsProblem.problem0,2) # 应该会成功吗？
# con_plan(stripsProblem.problem0,3) # 应该会成功吗？
# 要使用搜索来列举所有解
#searcher0a = 
    Searcher(Search_with_AC_from_CSP(CSP_from_STRIPS(stripsProblem.problem0, 
    1)))
#print(searcher0a.search()) # 返回通往解的路径

## 问题 1
# con_plan(stripsProblem.problem1,5) # 应该会成功吗？
# con_plan(stripsProblem.problem1,4) # 应该会成功吗？
## 要使用搜索来列举所有解：
#searcher15a = 
    Searcher(Search_with_AC_from_CSP(CSP_from_STRIPS(stripsProblem.problem1, 
    5)))
#print(searcher15a.search()) # 返回通往解的路径

## 问题 2
#con_plan(stripsProblem.problem2, 6) # 应该会失败？？
#con_plan(stripsProblem.problem2, 7) # 应该会成功？？？

## 示例 6.13
problem3 = Planning_problem(stripsProblem.delivery_domain, 
    {'SWC':True, 'RHC':False}, {'SWC':False})
#con_plan(problem3,2) # 搜索范围为 2
#con_plan(problem3,3) # 搜索范围为 3

problem4 = Planning_problem(stripsProblem.delivery_domain, {'SWC':True}, 
    {'SWC':False, 'MW':False, 'RHM':False})

# 用于随机局部搜索：
#from cspSLS import SLSearcher, Runtime_distribution
# cspplanning15 = CSP_from_STRIPS(stripsProblem.problem1, 5) # 应该会成功
#se0 = SLSearcher(cspplanning15); print(se0.search(100000,0.5))
#p = Runtime_distribution(cspplanning15)
#p.plot_runs(1000,1000,0.7) # 警告：这将花费几分钟时间

### 6.5 偏序规划

> 要运行此演示，请在 “aipython” 文件夹中加载 “stripsPOP.py”，然后将该文件底部注释掉的示例查询复制并粘贴执行。

偏序规划器维护动作实例的偏序关系。一个动作实例由一个名称和一个索引组成。我们需要动作实例，因为同一个动作可以在不同时间被多次执行。

```python
from searchProblem import Arc, Search_problem
import random

class Action_instance(object):
    next_index = 0
    def __init__(self,action,index=None):
        if index is None:
            index = Action_instance.next_index
            Action_instance.next_index += 1
        self.action = action
        self.index = index

    def __str__(self):
        return f"{self.action}#{self.index}"

__repr__ = __str__ # __repr__ 函数与 __str__ 函数相同
```

偏序规划器中的节点（即搜索空间的抽象）包含以下部分：

- *动作*：一组动作实例。
- *约束*：一组 (a1, a2) 对，其中 a1 和 a2 是动作实例，表示在偏序关系中 a1 必须在 a2 之前执行。这种约束可以通过多种方式表示。这里我们用一组处于 *before* 关系的传递闭包中的对来表示。这使我们能快速判断某个 *before* 关系是否与当前约束集一致。
- *议程*：一组 (s, a) 对，其中 s 是一个 (变量, 值) 对，a 是一个动作实例。这意味着在动作 a 执行之前，变量 var 必须取值 val。
- *因果链接*：一组 (a0, g, a1) 三元组，其中 a1 和 a2 是动作实例，g 是一个 (变量, 值) 对。当动作 a0 为动作 a1 实现了目标 g 时，此链接成立。

```python
class POP_node(object):
    """一个（部分的）偏序计划。这是搜索空间中的一个节点。"""
    def __init__(self, actions, constraints, agenda, causal_links):
        """
        * actions 是一组动作实例
        * constraints 是一组 (a0,a1) 对，表示 a0<a1，且在传递关系下封闭
        * agenda 是待实现的 (子目标,动作) 对列表，其中子目标是一个 (变量,值) 对
        * causal_links 是一组 (a0,g,a1) 三元组，其中 ai 是动作实例，g 是一个 (变量,值) 对
        """
        self.actions = actions # 一组动作实例
        self.constraints = constraints # 一组 (a0,a1) 对
        self.agenda = agenda # 待实现的 (子目标,动作) 对列表
        self.causal_links = causal_links # 一组 (a0,g,a1) 三元组

    def __str__(self):
        return ("actions: "+str({str(a) for a in self.actions})+
                "\nconstraints: "+
                str({(str(a1),str(a2)) for (a1,a2) in self.constraints})+
                "\nagenda: "+
                str([(str(s),str(a)) for (s,a) in self.agenda])+
                "\ncausal_links:"+
                str({(str(a0),str(g),str(a2)) for (a0,g,a2) in
                     self.causal_links}) )
```

`extract_plan` 方法构造一个与偏序关系一致的动作实例全序排列。

```python
def extract_plan(self):
    """返回一个与约束一致的动作实例全序排列。
    如果没有可选项，则引发 IndexError。
    """
    sorted_acts = []
    other_acts = set(self.actions)
    while other_acts:
        a = random.choice([a for a in other_acts if
                          all(((a1,a) not in self.constraints) for a1 in
                              other_acts)])
        sorted_acts.append(a)
        other_acts.remove(a)
    return sorted_acts
```

`POP_search_from_STRIPS` 是一个搜索问题实例。因此，我们需要定义起始节点、目标和节点的邻居。

```python
from display import Displayable

class POP_search_from_STRIPS(Search_problem, Displayable):
    def __init__(self,planning_problem):
        Search_problem.__init__(self)
        self.planning_problem = planning_problem
        self.start = Action_instance("start")
        self.finish = Action_instance("finish")

    def is_goal(self, node):
        return node.agenda == []

    def start_node(self):
        constraints = {(self.start, self.finish)}
        agenda = [(g, self.finish) for g in
            self.planning_problem.goal.items()]
        return POP_node([self.start,self.finish], constraints, agenda, [] )
```

`neighbors` 方法是一个协程，用于枚举给定节点的所有邻居。

```python
def neighbors(self, node):
    """枚举 node 的所有邻居"""
    self.display(3,"正在寻找\n的邻居",node)
    if node.agenda:
        subgoal,act1 = node.agenda[0]
        self.display(2,"正在为",act1,"选择子目标",subgoal)
        new_agenda = node.agenda[1:]
        for act0 in node.actions:
            if (self.achieves(act0, subgoal) and
                self.possible((act0,act1),node.constraints)):
                self.display(2," 正在重用",act0)
                consts1 = \
                    self.add_constraint((act0,act1),node.constraints)
                new_clink = (act0,subgoal,act1)
                new_cls = node.causal_links + [new_clink]
                for consts2 in
                    self.protect_cl_for_actions(node.actions,consts1,new_clink):
                    yield Arc(node,
                        POP_node(node.actions,consts2,new_agenda,new_cls),
                        cost=0)
    for a0 in self.planning_problem.prob_domain.actions: # a0 是一个动作
        if self.achieves(a0, subgoal):
            # a0 实现了子目标 subgoal
            new_a = Action_instance(a0)
            self.display(2," 使用新动作",new_a)
            new_actions = node.actions + [new_a]
            consts1 = \
                self.add_constraint((self.start,new_a),node.constraints)
            consts2 = self.add_constraint((new_a,act1),consts1)
            new_agenda1 = new_agenda + [(pre,new_a) for pre in
                a0.preconds.items()]
            new_clink = (new_a,subgoal,act1)
            new_cls = node.causal_links + [new_clink]
            for consts3 in
                self.protect_all_cls(node.causal_links,new_a,consts2):
                for consts4 in
                    self.protect_cl_for_actions(node.actions,consts3,new_clink):
                    yield Arc(node,
                        POP_node(new_actions,consts4,new_agenda1,new_cls),
                        cost=1)
```

给定一个因果链接 (a0, subgoal, a1)，下面的方法保护该因果链接免受 `actions` 集合中每个动作的影响。每当一个动作删除 `subgoal` 时，该动作必须被安排在 `a0` 之前或 `a1` 之后。此方法枚举出保护因果链接不受所有动作影响所产生的所有约束。

```python
def protect_cl_for_actions(self, actions, constrs, clink):
    """生成扩展 constrs 并保护因果链接 (a0, subgoal, a1)
    免受 actions 中每个动作影响的约束。
    """
    if actions:
        a = actions[0]
        rem_actions = actions[1:]
        a0, subgoal, a1 = clink
        if a != a0 and a != a1 and self.deletes(a,subgoal):
            if self.possible((a,a0),constrs):
                new_const = self.add_constraint((a,a0),constrs)
                for e in
                    self.protect_cl_for_actions(rem_actions,new_const,clink):
                    yield e # 可以写成 "yield from"
            if self.possible((a1,a),constrs):
                new_const = self.add_constraint((a1,a),constrs)
                for e in
                    self.protect_cl_for_actions(rem_actions,new_const,clink):
                    yield e
        else:
            for e in
                self.protect_cl_for_actions(rem_actions,constrs,clink):
                yield e
    else:
        yield constrs
```

给定一个动作 `act`，下面的方法保护 `clinks` 中所有因果链接免受 `act` 的影响。每当 `act` 从某个因果链接 (a0, subgoal, a1) 中删除子目标 `subgoal` 时，该动作需要被安排在 `a0` 之前或 `a1` 之后。

# 6. 确定性规划

动作 `act` 需要位于 `a0` 之前或 `a1` 之后。此方法枚举了所有因保护来自 `act` 的因果链接而产生的约束。

```python
141 def protect_all_cls(self, clinks, act, constrs):
142     """yields constraints that protect all causal links from act"""
143     if clinks:
144         (a0,cond,a1) = clinks[0] # select a causal link
145         rem_clinks = clinks[1:] # remaining causal links
146         if act != a0 and act != a1 and self.deletes(act,cond):
147             if self.possible((act,a0),constrs):
148                 new_const = self.add_constraint((act,a0),constrs)
149                 for e in self.protect_all_cls(rem_clinks,act,new_const):
150                     yield e
151             if self.possible((a1,act),constrs):
152                 new_const = self.add_constraint((a1,act),constrs)
153                 for e in self.protect_all_cls(rem_clinks,act,new_const):
154                     yield e
155         else:
156             for e in self.protect_all_cls(rem_clinks,act,constrs):
157                 yield e
158     else:
159         yield constrs
```

以下方法检查一个动作（或动作实例）是否实现或删除了某个子目标。

```python
158 def achieves(self,action,subgoal):
159     var,val = subgoal
160     return var in self.effects(action) and self.effects(action)[var] == val
161 
162 def deletes(self,action,subgoal):
163     var,val = subgoal
164     return var in self.effects(action) and self.effects(action)[var] != val
165 
166 def effects(self,action):
167     """returns the variable:value dictionary of the effects of action.
168     works for both actions and action instances"""
169     if isinstance(action, Action_instance):
170         action = action.action
171     if action == "start":
172         return self.planning_problem.initial_state
173     elif action == "finish":
174         return {}
175     else:
176         return action.effects
```

约束被表示为一个在传递性下封闭的配对集合。因此，如果 `(a,b)` 和 `(b,c)` 在列表中，那么 `(a,c)` 也必须在列表中。这意味着添加一个新约束意味着添加隐含的配对，但查询某个顺序是否一致是快速的。

```python
def add_constraint(self, pair, const):
    if pair in const:
        return const
    todo = [pair]
    newconst = const.copy()
    while todo:
        x0,x1 = todo.pop()
        newconst.add((x0,x1))
        for x,y in newconst:
            if x==x1 and (x0,y) not in newconst:
                todo.append((x0,y))
            if y==x0 and (x,x1) not in newconst:
                todo.append((x,x1))
    return newconst

def possible(self,pair,constraint):
    (x,y) = pair
    return (y,x) not in constraint
```

```python
from searchBranchAndBound import DF_branch_and_bound
from searchMPP import SearcherMPP
import stripsProblem

rplanning0 = POP_search_from_STRIPS(stripsProblem.problem0)
rplanning1 = POP_search_from_STRIPS(stripsProblem.problem1)
rplanning2 = POP_search_from_STRIPS(stripsProblem.problem2)
searcher0 = DF_branch_and_bound(rplanning0,5)
searcher0a = SearcherMPP(rplanning0)
searcher1 = DF_branch_and_bound(rplanning1,10)
searcher1a = SearcherMPP(rplanning1)
searcher2 = DF_branch_and_bound(rplanning2,10)
searcher2a = SearcherMPP(rplanning2)
# Try one of the following searchers
# a = searcher0.search()
# a = searcher0a.search()
# a.end().extract_plan() # print a plan found
# a.end().constraints # print the constraints
# SearcherMPP.max_display_level = 0 # less detailed display
# DF_branch_and_bound.max_display_level = 0 # less detailed display
# a = searcher1.search()
# a = searcher1a.search()
# a = searcher2.search()
# a = searcher2a.search()
```

# 监督式机器学习

本章是关于机器学习的第一章。它涵盖以下主题：

- 数据：如何加载数据，训练集和测试集
- 特征：许多特征直接来自数据。有时构建特征很有用，例如，$height > 1.9m$ 可能是从实数值特征 $height$ 构建的布尔特征。下一章是关于神经网络以及如何学习特征；在本章中，我们显式地构建它们，这通常被称为**特征工程**。
- 无输入特征的学习：这是许多方法的基础情况。如果我们没有输入特征，我们应该预测什么？这为许多算法（例如，决策树算法）提供了基础情况，以及更复杂算法需要超越的基线。它还提供了测试各种预测器的方法。
- 决策树学习：经典且最简单的学习算法之一，是许多其他算法的基础。
- 交叉验证和参数调优：防止过拟合的方法。
- 线性回归和分类：其他经典且简单的技术，通常效果良好（特别是与特征学习或工程相结合时）。
- 提升：结合更简单的学习方法以构建更好的学习器。

经典数据集的一个很好的来源是 UCI 机器学习库 [Lichman, 2013] [Dua and Graff, 2017]。SPECT、IRIS 和 car 数据集（carbool 是 car 数据集的布尔版本）来自该库。

| 数据集 | 示例数 | 列数 | 输入类型 | 目标类型 |
|---|---|---|---|---|
| SPECT | 267 | 23 | 布尔型 | 布尔型 |
| IRIS | 150 | 5 | 数值型 | 分类型 |
| carbool | 1728 | 7 | 分类型/数值型 | 数值型 |
| holiday | 32 | 6 | 布尔型 | 布尔型 |
| mail_reading | 28 | 5 | 布尔型 | 布尔型 |
| tv_likes | 12 | 5 | 布尔型 | 布尔型 |
| simp_regr | 7 | 2 | 数值型 | 数值型 |

图 7.1：此处使用的一些数据集。

### 7.1 数据和预测的表示

代码使用以下定义和约定：

- **数据集**是示例的枚举。
- **示例**是值的列表（或元组）。值可以是数字或字符串。
- **特征**是从示例到特征值域的函数。每个特征 `f` 还具有以下属性：
    - `f.ftype`，`f` 的类型，可以是："boolean"、"categorical"、"numeric" 之一
    - `f.frange`，在数据集中看到的 `f` 的值集，表示为列表。如果未明确给出，则从 `frange` 推断 `ftype`。
    - `f.__doc__`，文档字符串，`f` 的字符串描述（用于打印）。
    - 因此，例如，**布尔特征**是从示例到 `{False, True}` 的函数。所以，如果 `f` 是布尔特征，`f.frange == [False, True]`，并且如果 `e` 是示例，`f(e)` 要么是 `True` 要么是 `False`。

```python
# learnProblem.py -- A Learning Problem
import math, random, statistics
import csv
from display import Displayable
from utilities import argmax

boolean = [False, True]
```

创建数据集时，我们将数据划分为训练集（`train`）和测试集（`test`）。目标特征是我们要预测的特征。数据集 `ds` 具有以下属性：

- `ds.train` 训练示例的列表
- `ds.test` 测试示例的列表
- `ds.target_index` 目标的索引
- `ds.target` 对应于目标的特征（如上所述的函数）
- `ds.input_features` 输入特征的列表

```python
18 class Data_set(Displayable):
19     """ A dataset consists of a list of training data and a list of test
20     data.
21     """
22     def __init__(self, train, test=None, prob_test=0.20, target_index=0,
23                 header=None, target_type= None, seed=None): #12345):
24         """A dataset for learning.
25         train is a list of tuples representing the training examples
26         test is the list of tuples representing the test examples
27         if test is None, a test set is created by selecting each
28             example with probability prob_test
29         target_index is the index of the target.
30             If negative, it counts from right.
31             If target_index is larger than the number of properties,
32             there is no target (for unsupervised learning)
33         header is a list of names for the features
34         target_type is either None for automatic detection of target type
35             or one of "numeric", "boolean", "categorical"
36         seed is for random number; None gives a different test set each time
37         """
38         if seed: # given seed makes partition consistent from run-to-run
39             random.seed(seed)
40         if test is None:
41             train,test = partition_data(train, prob_test)
42         self.train = train
43         self.test = test
44         self.display(1,"Training set has",len(train),"examples. Number of
45             columns: ",{len(e) for e in train})
46         self.display(1,"Test set has",len(test),"examples. Number of
47             columns: ",{len(e) for e in test})
48         self.prob_test = prob_test
49         self.num_properties = len(self.train[0])
50         if target_index < 0: #allows for -1, -2, etc.
51             self.target_index = self.num_properties + target_index
52         else:
53             self.target_index = target_index
54         self.header = header
55         self.domains = [set() for i in range(self.num_properties)]
56         for example in self.train:
57             for ind,val in enumerate(example):
```

def conditions(self, max_num_cuts=8, categorical_only = False):
    """从输入特征中返回一组布尔条件。
    max_num_cuts 是数值特征的最大分割数。
    categorical_only 为真时，仅对分类特征进行二值化。
    """
    if (max_num_cuts, categorical_only) in self.conditions_cache:
        return self.conditions_cache[(max_num_cuts, categorical_only)]
    conds = []
    for ind,frange in enumerate(self.domains):
        if ind != self.target_index and len(frange)>1:
            if len(frange) == 2:
                # 两个值，特征等于其中之一。
                true_val = list(frange)[1] # 选择一个作为真值
                def feat(e, i=ind, tv=true_val):
                    return e[i]==tv
                if self.header:
                    feat.__doc__ = f"{self.header[ind]}=={true_val}"
                else:
                    feat.__doc__ = f"e[{ind}]=={true_val}"
                feat.frange = boolean
                feat.ftype = "boolean"
                conds.append(feat)
            elif all(isinstance(val,(int,float)) for val in frange):
                if categorical_only: # 数值型，不进行分割
                    def feat(e, i=ind):
                        return e[i]
                    feat.__doc__ = f"e[{ind}]"
                    conds.append(feat)
                else:
                    # 全部为数值型，创建数据分割点
                    sorted_frange = sorted(frange)
                    num_cuts = min(max_num_cuts,len(frange))
                    cut_positions = [len(frange)*i//num_cuts for i in
                                      range(1,num_cuts)]
                    for cut in cut_positions:
                        cutat = sorted_frange[cut]
                        def feat(e, ind_=ind, cutat=cutat):
                            return e[ind_] < cutat
                        if self.header:
                            feat.__doc__ = self.header[ind]+"<"+str(cutat)
                        else:
                            feat.__doc__ = "e["+str(ind)+"]<"+str(cutat)
                        feat.frange = boolean
                        feat.ftype = "boolean"
                        conds.append(feat)
            else:
                # 为每个值创建一个指示函数
                for val in frange:
                    def feat(e, ind_=ind, val_=val):
                        return e[ind_] == val_
                    if self.header:
                        feat.__doc__ = self.header[ind]+"=="+str(val)
                    else:
                        feat.__doc__ = "e["+str(ind)+"]=="+str(val)
                    feat.frange = boolean
                    feat.ftype = "boolean"
                    conds.append(feat)
    self.conditions_cache[(max_num_cuts, categorical_only)] = conds
    return conds

**练习 7.1** 修改代码，使其使用 $e[ind] \le cut$ 而不是 $e[ind] < cut$ 进行分割。检查边界情况，例如3个元素使用2个分割点。作为测试用例，确保当范围是从100到129的30个整数，并且需要2个分割点时，生成的布尔特征应为 $e[ind] \leq 109$ 和 $e[ind] \leq 119$，以确保每个生成的域大小相等。

**练习 7.2** 这是基于特征是否小于训练集中的某个值进行分割。Sam建议在训练集的值之间进行分割可能更好，并建议使用

$$cutat = (sorted\_frange[cut] + sorted\_frange[cut - 1])/2$$

为什么Sam会这样建议？这样效果会更好吗？（在几个数据集上尝试一下）。

## 7.1.2 评估预测

**预测器**是一个函数，它接收一个样本并预测目标特征的值。

**损失函数**接收一个预测值和一个实际值，并返回一个非负实数；值越小越好。数据集的**误差**通常是平均损失，有时是损失之和。报告结果时通常使用平均值。如果是求和，会明确说明。

函数 $evaluate\_dataset$ 返回每个样本的平均误差，其中每个样本的误差取决于评估标准。这里我们考虑三种评估标准：平方误差（实际值与预测值之差的平方的平均值）、绝对误差（实际值与预测值之差的绝对值的平均值）和对数损失（负对数似然的平均值，可以解释为使用基于预测（视为概率）的代码描述一个样本所需的比特数）。

```python
def evaluate_dataset(self, data, predictor, error_measure):
    """根据 error_measure 在数据上评估预测器。
    predictor 是一个函数，接收一个样本并返回目标特征的预测值。
    error_measure(prediction,actual) -> 非负实数
    """
    if data:
        try:
            value = statistics.mean(error_measure(predictor(e),
                                              self.target(e))
                              for e in data)
        except ValueError: # 如果 error_measure 出错
            return float("inf") # 无穷大
        return value
    else:
        return math.nan # 非数字
```

定义了以下评估标准。这是使用 Evaluate 类定义的，但不会创建实例。直接使用 Evaluate.squared_loss 等即可。

（请保持 __doc__ 字符串长度一致，因为它们在表格中使用。）
预测值可以是一个实数值，或一个 {值 : 概率} 的字典，或一个列表。
实际值可以是一个实数，或预测值的一个键。

```python
class Evaluate(object):
    """A container for the evaluation measures"""

    def squared_loss(prediction, actual):
        "squared loss "
        if isinstance(prediction, (list,dict)):
            return (1-prediction[actual])**2 # the correct value is 1
        else:
            return (prediction-actual)**2

    def absolute_loss(prediction, actual):
        "absolute loss "
        if isinstance(prediction, (list,dict)):
            return abs(1-prediction[actual]) # the correct value is 1
        else:
            return abs(prediction-actual)

    def log_loss(prediction, actual):
        "log loss (bits)"
        try:
            if isinstance(prediction, (list,dict)):
                return -math.log2(prediction[actual])
            else:
                return -math.log2(prediction) if actual==1 else \
                       -math.log2(1-prediction)
        except ValueError:
            return float("inf") # infinity

    def accuracy(prediction, actual):
        "accuracy    "
        if isinstance(prediction, dict):
            prev_val = prediction[actual]
            return 1 if all(prev_val >= v for v in prediction.values()) \
                   else 0
        if isinstance(prediction, list):
            prev_val = prediction[actual]
            return 1 if all(prev_val >= v for v in prediction) else 0
        else:
            return 1 if abs(actual-prediction) <= 0.5 else 0

all_criteria = [accuracy, absolute_loss, squared_loss, log_loss]
```

## 7.1.3 创建测试集和训练集

以下方法将数据划分为训练集和测试集。请注意，这并不能保证测试集恰好包含数据中等于 *prob_test* 的比例。

> [另一种方法是使用 *random.sample()*，它可以保证测试集恰好包含特定比例的数据。但这需要知道数据集中有多少元素，而我们可能不知道，因为 *data* 可能只是一个数据生成器（例如，从文件中读取数据时）。]

```python
def partition_data(data, prob_test=0.30):
    """partitions the data into a training set and a test set, where
    prob_test is the probability of each example being in the test set.
    """
    train = []
    test = []
    for example in data:
        if random.random() < prob_test:
            test.append(example)
        else:
            train.append(example)
    return train, test
```

## 7.1.4 从文件导入数据

数据集通常从文件加载。这里的默认方式是从 CSV（逗号分隔值）文件加载，尽管分隔符可以更改。这假定所有包含分隔符的行都是有效数据（因此我们只包含那些包含多个元素的数据项）。这允许存在不包含分隔符的空行和注释行。然而，这意味着此方法不适用于只有一个特征的情况。

注意，*data_all* 和 *data_tuples* 是生成器。*data_all* 是一个字符串列表的列表生成器。此版本假定 CSV 文件是简单的。允许带引号参数的标准 *csv* 包可以通过取消 *data_all* 注释行并注释掉下一行来使用。*data_tuples* 仅包含包含分隔符的行（其他行被视为空行或注释），并尝试将元素转换为数字（如果可能）。

这允许包含部分列；由 *include_only* 指定。注意，如果指定了 *include_only*，目标索引将是所包含列的索引，而不是原始列的索引。

```python
class Data_from_file(Data_set):
    def __init__(self, file_name, separator=',', num_train=None,
                 prob_test=0.3,
                 has_header=False, target_index=0, boolean_features=True,
                 categorical=[], target_type= None, include_only=None,
                 seed=None): #seed=12345):
        """create a dataset from a file
        separator is the character that separates the attributes
        num_train is a number specifying the first num_train tuples are
            training, or None
        prob_test is the probability an example should in the test set (if
            num_train is None)
        has_header is True if the first line of file is a header
        target_index specifies which feature is the target
        boolean_features specifies whether we want to create Boolean
            features
            (if False, it uses the original features).
        categorical is a set (or list) of features that should be treated
            as categorical
        target_type is either None for automatic detection of target type
            or one of "numeric", "boolean", "categorical"
        include_only is a list or set of indexes of columns to include
        """
        self.boolean_features = boolean_features
        with open(file_name,'r',newline='') as csvfile:
            self.display(1,"Loading",file_name)
            # data_all = csv.reader(csvfile,delimiter=separator) # for more
            # complicated CSV files
            data_all = (line.strip().split(separator) for line in csvfile)
            if include_only is not None:
                data_all = ([v for (i,v) in enumerate(line) if i in
                    include_only]
                    for line in data_all)
            if has_header:
                header = next(data_all)
            else:
                header = None
            data_tuples = (interpret_elements(d) for d in data_all if
                len(d)>1)
            if num_train is not None:
                # training set is divided into training then text examples
                # the file is only read once, and the data is placed in
                # appropriate list
                train = []
                for i in range(num_train):  # will give an error if
                    # insufficient examples
                    train.append(next(data_tuples))
                test = list(data_tuples)
                Data_set.__init__(self,train, test=test,
                    target_index=target_index,header=header)
            else:   # randomly assign training and test examples
                Data_set.__init__(self,data_tuples, test=None,
                    prob_test=prob_test,
```

## 7.1. 数据和预测的表示

以下类用于训练集和测试集在不同文件中的数据集

```python
________________learnProblem.py — (continued)________________
class Data_from_files(Data_set):
    def __init__(self, train_file_name, test_file_name, separator=',',
                 has_header=False, target_index=0, boolean_features=True,
                 categorical=[], target_type= None, include_only=None):
        """create a dataset from separate training and file
        separator is the character that separates the attributes
        num_train is a number specifying the first num_train tuples are
            training, or None
        prob_test is the probability an example should in the test set (if
            num_train is None)
        has_header is True if the first line of file is a header
        target_index specifies which feature is the target
        boolean_features specifies whether we want to create Boolean
            features
            (if False, it uses the original features).
        categorical is a set (or list) of features that should be treated
            as categorical
        target_type is either None for automatic detection of target type
            or one of "numeric", "boolean", "categorical"
        include_only is a list or set of indexes of columns to include
        """
        self.boolean_features = boolean_features
        with open(train_file_name,'r',newline='') as train_file:
            with open(test_file_name,'r',newline='') as test_file:
                # data_all = csv.reader(csvfile,delimiter=separator) # for more
                # complicated CSV files
                train_data = (line.strip().split(separator) for line in
                              train_file)
                test_data = (line.strip().split(separator) for line in
                              test_file)
                if include_only is not None:
                    train_data = ([v for (i,v) in enumerate(line) if i in
                                   include_only]
                                  for line in train_data)
                    test_data = ([v for (i,v) in enumerate(line) if i in
                                  include_only]
                                 for line in test_data)
                if has_header: # this assumes the training file has a header
                               # and the test file doesn't
                    header = next(train_data)
                else:
                    header = None
                train_tuples = [interpret_elements(d) for d in train_data if
                                len(d)>1]
```

test_tuples = [interpret_elements(d) for d in test_data if len(d)>1]
Data_set.__init__(self,train_tuples, test_tuples, target_index=target_index, header=header)

从文件读取时，所有值都是字符串。接下来的这个方法尝试将每个值转换为数字（整数或浮点数）或布尔值（如果可能的话）。

```python
learnProblem.py — (续)
def interpret_elements(str_list):
    """尽可能将字符串列表 str_list 的元素转换为数值。
    否则，去除首尾空格。
    """
    res = []
    for e in str_list:
        try:
            res.append(int(e))
        except ValueError:
            try:
                res.append(float(e))
            except ValueError:
                se = e.strip()
                if se in ["True","true","TRUE"]:
                    res.append(True)
                elif se in ["False","false","FALSE"]:
                    res.append(False)
                else:
                    res.append(e.strip())
    return res
```

## 7.1.5 增强特征

有时我们希望用从旧特征计算出的新特征来增强特征（例如，特征的乘积）。这里我们允许从旧数据集创建一个具有新特征的新数据集。注意，这些的特例是核函数；将原始特征空间映射到新空间，这为许多映射提供了一种在增强空间中进行学习的简洁方法（“核技巧”）。这超出了 AIPython 的范围；感兴趣者应阅读关于支持向量机的内容。

特征是样本的函数。一元特征构造器接受一个特征并返回一个新特征。二元特征组合器接受两个特征并返回一个新特征。

```python
learnProblem.py — (续)
class Data_set_augmented(Data_set):
    def __init__(self, dataset, unary_functions=[], binary_functions=[],
                include_orig=True):
        """创建一个类似于 dataset 的数据集，但具有新特征。
        unary_function 是一元特征构造器的列表。
        binary_functions 是二元特征组合器的列表。
        include_orig 指定是否应包含原始特征。
        """
        self.orig_dataset = dataset
        self.unary_functions = unary_functions
        self.binary_functions = binary_functions
        self.include_orig = include_orig
        self.target = dataset.target
        Data_set.__init__(self,dataset.train, test=dataset.test,
                         target_index = dataset.target_index)

    def create_features(self):
        if self.include_orig:
            self.input_features = self.orig_dataset.input_features.copy()
        else:
            self.input_features = []
        for u in self.unary_functions:
            for f in self.orig_dataset.input_features:
                self.input_features.append(u(f))
        for b in self.binary_functions:
            for f1 in self.orig_dataset.input_features:
                for f2 in self.orig_dataset.input_features:
                    if f1 != f2:
                        self.input_features.append(b(f1,f2))
```

以下是一些有用的一元特征构造器和二元特征组合器。

```python
def square(f):
    """一个一元特征构造器，用于构造特征的平方。
    """
    def sq(e):
        return f(e)**2
    sq.__doc__ = f.__doc__+"**2"
    return sq

def power_feat(n):
    """给定 n，返回一个一元特征构造器，用于构造特征的 n 次幂。
    例如，power_feat(2) 与上面定义的 square 相同。
    """
    def fn(f,n=n):
        def pow(e,n=n):
            return f(e)**n
        pow.__doc__ = f.__doc__+"**"+str(n)
        return pow
    return fn

def prod_feat(f1,f2):
    """一个新特征，它是特征 f1 和 f2 的乘积。
    """
    def feat(e):
        return f1(e)*f2(e)
    feat.__doc__ = f1.__doc__+"*"+f2.__doc__
    return feat

def eq_feat(f1,f2):
    """一个新特征，如果 f1 和 f2 给出相同的值，则为 1。
    """
    def feat(e):
        return 1 if f1(e)==f2(e) else 0
    feat.__doc__ = f1.__doc__+"=="+f2.__doc__
    return feat

def neq_feat(f1,f2):
    """一个新特征，如果 f1 和 f2 给出不同的值，则为 1。
    """
    def feat(e):
        return 1 if f1(e)!=f2(e) else 0
    feat.__doc__ = f1.__doc__+"!="+f2.__doc__
    return feat
```

```python
# from learnProblem import Data_set_augmented,prod_feat
# data = Data_from_file('data/holiday.csv', has_header=True, num_train=19,
# target_index=-1)
# data = Data_from_file('data/iris.data', prob_test=1/3, target_index=-1)
## Data = Data_from_file('data/SPECT.csv', prob_test=0.5, target_index=0)
# dataplus = Data_set_augmented(data,[],[prod_feat])
# dataplus = Data_set_augmented(data,[],[prod_feat,neq_feat])
```

练习 7.3 对于对称属性，例如乘积，我们不需要同时将 $f1*f2$ 和 $f2*f1$ 作为额外属性。允许用户能够将特征构造器声明为对称的（通过将一个布尔特征与之关联）。修改 `construct_features`，使其不为对称组合器创建两个版本。

### 7.2 通用学习器接口

一个 `learner` 接受一个数据集（可能还有特定于该方法的其他参数）。要让它学习，我们调用 `learn()` 方法。这实现了 `Displayable`，以便我们可以在多个详细级别显示跟踪信息（可能带有 GUI）。

```python
from display import Displayable

class Learner(Displayable):
    def __init__(self, dataset):
        raise NotImplementedError("Learner.__init__") # 抽象方法

    def learn(self):
        """返回一个预测器，一个从元组到目标特征值的函数。
        """
        raise NotImplementedError("learn") # 抽象方法
```

### 7.3 无输入特征的学习

如果我们对每个样本做出相同的预测，我们应该做出什么预测？这可以用作一个简单的基线；如果一个更复杂的方法没有比这做得更好，那它就没有用。这也为某些方法（如决策树学习）提供了基本情况。

> 要运行演示以比较不同预测方法在各种评估标准上的表现，在文件夹 "aipython" 中，加载 "learnNoInputs.py"，例如使用 `ipython -i learnNoInputs.py`，它会打印一些测试结果。

关于预测中允许的内容，有几种选择：

-   点预测，我们只允许预测特征的值之一。例如，如果特征的值是 {0,1}，我们只允许预测 0 或 1；或者如果值是 {1,2,3,4,5} 中的评分，我们只能预测这些整数之一。
-   点预测，我们被允许预测任何值。例如，如果特征的值是 {0,1}，我们可能被允许预测 0.3、1，甚至 1.7。对于我们可以想象的所有标准，预测大于 1 或小于 0 的值是没有意义的（但这并不意味着我们不能），但预测 0 到 1 之间的值通常很有用。如果值是 {1,2,3,4,5} 中的评分，我们可能想预测 3.4。
-   特征值上的概率分布。对于每个值 $v$，我们预测一个非负数 $p_v$，使得所有预测的总和为 1。

对于回归，我们做第一种。对于分类，我们做第二种。第三种可以通过为目标拥有多个指示函数来实现。

以下是一些预测函数，它们接受一个值的枚举、一个定义域，并返回一个值或 {值 : 预测} 的字典。注意，cmedian 在样本数量为偶数时返回中间值之一，而 median 给出它们的平均值（因此 cmedian 适用于不能被视为基数的序数）。类似地，当多个值具有最大元素数量时，cmode 选择其中一个值。

```python
learnNoInputs.py — 忽略所有输入特征的学习

from learnProblem import Evaluate
import math, random, collections, statistics
import utilities # 用于 (element,value) 对的 argmax

class Predict(object):
    """用于值列表的预测方法类。
    请使文档字符串长度相同，因为它们用于表格。
    注意，我们不需要 self 参数，因为我们创建的是 Predict 对象。
    使用时调用 Predict.laplace(data) 等。"""

    ### 以下返回值的分布（用于分类）
    def empirical(data, domain=[0,1], icount=0):
        "经验分布 "
        # 返回值的分布
        counts = {v:icount for v in domain}
        for e in data:
            counts[e] += 1
        s = sum(counts.values())
        return {k:v/s for (k,v) in counts.items()}

    def bounded_empirical(data, domain=[0,1], bound=0.01):
        "有界经验分布"
        return {k:min(max(v,bound),1-bound) for (k,v) in
            Predict.empirical(data, domain).items()}

    def laplace(data, domain=[0,1]):
        "拉普拉斯       " # 用于分类数据
        return Predict.empirical(data, domain, icount=1)

    def cmode(data, domain=[0,1]):
        "众数          " # 用于分类数据
        md = statistics.mode(data)
        return {v: 1 if v==md else 0 for v in domain}

    def cmedian(data, domain=[0,1]):
        "中位数        " # 用于分类数据
        md = statistics.median_low(data) # 总是返回值之一
        return {v: 1 if v==md else 0 for v in domain}

    ### 以下返回单个预测（用于回归）。忽略 domain。
```

## 7.3. 无输入特征的学习

```
def mean(data, domain=[0,1]):
    "mean"
    # returns a real number
    return statistics.mean(data)

def rmean(data, domain=[0,1], mean0=0, pseudo_count=1):
    "regularized mean"
    # returns a real number.
    # mean0 is the mean to be used for 0 data points
    # With mean0=0.5, pseudo_count=2, same as laplace for [0,1] data
    # this works for enumerations as well as lists
    sum = mean0 * pseudo_count
    count = pseudo_count
    for e in data:
        sum += e
        count += 1
    return sum/count

def mode(data, domain=[0,1]):
    "mode"
    return statistics.mode(data)

def median(data, domain=[0,1]):
    "median"
    return statistics.median(data)

all = [empirical, mean, rmean, bounded_empirical, laplace, cmode, mode,
        median,cmedian]

# The following suggests appropriate predictions as a function of the
    target type
select = {"boolean": [empirical, bounded_empirical, laplace, cmode,
        cmedian],
        "categorical": [empirical, bounded_empirical, laplace, cmode,
        cmedian],
        "numeric": [mean, rmean, mode, median]}
```

#### 7.3.1 评估

要评估一个点预测，我们首先从一个简单的（伯努利）分布中生成一些数据，其中目标特征有两个可能的值：0和1。给定 *prob*（一个介于0和1之间的数字），我们生成一些训练数据和测试数据，其中 *prob* 是每个示例为1的概率。要以概率 *prob* 生成1，我们生成一个介于0和1之间的随机数，如果该数字小于 *prob*，则返回1。预测是通过对训练数据应用预测器来计算的，然后在测试集上进行评估。这个过程重复 `num_samples` 次。

让我们根据不同的评估标准，评估不同训练规模下可能选择的预测器。

```
def test_no_inputs(error_measures = Evaluate.all_criteria,
    num_samples=10000,
    test_size=10, training_sizes=
        [1,2,3,4,5,10,20,100,1000]):
    for train_size in training_sizes:
        results = {predictor: {error_measure: 0 for error_measure in
            error_measures}
            for predictor in Predict.all}
        for sample in range(num_samples):
            prob = random.random()
            training = [1 if random.random()<prob else 0 for i in
                range(train_size)]
            test = [1 if random.random()<prob else 0 for i in
                range(test_size)]
            for predictor in Predict.all:
                prediction = predictor(training)
                for error_measure in error_measures:
                    results[predictor][error_measure] += sum(
                        error_measure(prediction,actual) for actual in
                        test)/test_size
        print(f"For training size {train_size}:")
        print(" Predictor\t","\t".join(error_measure.__doc__ for
            error_measure in
            error_measures),sep="\t")

        for predictor in Predict.all:
            print(f" {predictor.__doc__}",
                "\t".join("{:.7f}".format(results[predictor][error_measure]/num_samples)
                    for error_measure in
                    error_measures),sep="\t")

if __name__ == "__main__":
    test_no_inputs()
```

**练习 7.4** 当误差为下列哪种时，哪个预测器在样本量较少的情况下表现最佳？

- (a) 平方误差
- (b) 绝对误差
- (c) 对数损失

你可能需要尝试几次以确保你的答案有证据支持。随着示例数量的增加，与其他方法的差异是变大还是变小？

**练习 7.5** 提出一些只使用训练数据的其他预测方法。你的方法是否比给定的方法更好？获得其他预测器的一个简单方法是改变有界平均法的阈值，或者改变拉普拉斯方法的伪计数（使用其他数字代替1和2）。

> 要运行决策树学习演示，请在文件夹 "aipython" 中加载 "learnDT.py"，例如使用 `ipython -i learnDT.py`，它会打印一些测试结果。要尝试更多示例，可以复制并粘贴该文件底部注释掉的命令。这需要带有 matplotlib 的 Python 3。

决策树算法进行二元分割，并假设所有输入特征都是示例的二元函数。如果没有输入特征、示例数量少于指定数量，或者所有示例在目标特征上达成一致，则停止分割。

```
from learnProblem import Learner, Evaluate
from learnNoInputs import Predict
import math

class DT_learner(Learner):
    def __init__(self,
                 dataset,
                 split_to_optimize=Evaluate.log_loss, # to minimize for at each split
                 leaf_prediction=Predict.empirical, # what to use for value at leaves
                 train=None, # used for cross validation
                 max_num_cuts=8, # maximum number of conditions to split a numeric feature into
                 gamma=1e-7, # minimum improvement needed to expand a node
                 min_child_weight=10):
        self.dataset = dataset
        self.target = dataset.target
        self.split_to_optimize = split_to_optimize
        self.leaf_prediction = leaf_prediction
        self.max_num_cuts = max_num_cuts
        self.gamma = gamma
        self.min_child_weight = min_child_weight
        if train is None:
            self.train = self.dataset.train
        else:
            self.train = train
    def learn(self, max_num_cuts=8):
        """learn a decision tree"""
        return self.learn_tree(self.dataset.conditions(self.max_num_cuts),
                               self.train)
```

主要的递归算法接收一组输入特征和一组训练数据。它首先决定是否分割。如果不进行分割，它会忽略输入特征并进行点预测。

它只在最佳分割能将误差降低至少 `gamma` 时才进行分割。这意味着在以下情况下它不会分割：

- 没有更多的输入特征
- 示例数量少于最小示例数 (`min_number_examples`)
- 所有示例在目标特征的值上达成一致，或
- 最佳分割将所有示例放入同一个分区。

如果进行分割，它根据评估标准选择最佳分割（假设这是它唯一会做的分割），并返回用于分割的条件（在变量 `split` 中）以及示例的相应分区。

```
def learn_tree(self, conditions, data_subset):
    """returns a decision tree
    conditions is a set of possible conditions
    data_subset is a subset of the data used to build this (sub)tree

    where a decision tree is a function that takes an example and
    makes a prediction on the target feature
    """
    self.display(2,f"learn_tree with {len(conditions)} features and 
        {len(data_subset)} examples")
    split, partn = self.select_split(conditions, data_subset)
    if split is None: # no split; return a point prediction
        prediction = self.leaf_value(data_subset, self.target.frange)
        self.display(2,f"leaf prediction for {len(data_subset)} 
            examples is {prediction}")
        def leaf_fun(e):
            return prediction
        leaf_fun.__doc__ = str(prediction)
        leaf_fun.num_leaves = 1
        return leaf_fun
    else:  # a split succeeded
        false_examples, true_examples = partn
        rem_features = [fe for fe in conditions if fe != split]
        self.display(2,"Splitting on",split.__doc__,"with examples 
            split",
            ",",len(true_examples),":",len(false_examples))
        true_tree = self.learn_tree(rem_features,true_examples)
        false_tree = self.learn_tree(rem_features,false_examples)
        def fun(e):
            if split(e):
                return true_tree(e)
            else:
                return false_tree(e)
        #fun = lambda e: true_tree(e) if split(e) else false_tree(e)
        fun.__doc__ = (f"(if {split.__doc__} then {true_tree.__doc__}"
```

## 7.4. 决策树学习

```python
72 |             f" else {false_tree.__doc__})")
73 |         fun.num_leaves = true_tree.num_leaves + false_tree.num_leaves
74 |         return fun
```

```python
76 |     def leaf_value(self, egs, domain):
77 |         return self.leaf_prediction((self.target(e) for e in egs), domain)
78 | 
79 |     def select_split(self, conditions, data_subset):
80 |         """找到最佳的分裂特征。
81 | 
82 |         conditions 是一个非空的特征列表。
83 |         返回 feature, partition
84 |         其中 feature 是一个输入特征，其误差最小（由
85 |             split_to_optimize 判断），
86 |             如果没有任何分裂能改善误差，则 feature==None
87 |         如果 feature 不是 None，
88 |             partition 是一个二元组 (false_examples, true_examples)
89 |         """
90 |         best_feat = None # 最佳特征
91 |         # best_error = float("inf") # 无穷大 - 大于任何误差
92 |         best_error = self.sum_losses(data_subset) - self.gamma
93 |         self.display(3," 无分裂，误差=",best_error,"条件数:",len(conditions))
94 |         best_partition = None
95 |         for feat in conditions:
96 |             false_examples, true_examples = partition(data_subset,feat)
97 |             if min(len(false_examples),len(true_examples))>=self.min_child_weight:
98 |                 err = (self.sum_losses(false_examples)
99 |                        + self.sum_losses(true_examples))
100 |                 self.display(3," 按",feat.__doc__,"分裂，误差=",err,
101 |                             "分裂为",len(true_examples),":",len(false_examples),"gamma=",self.gamma)
102 |                 if err < best_error:
103 |                     best_feat = feat
104 |                     best_error=err
105 |                     best_partition = false_examples, true_examples
106 |         self.display(2,"最佳分裂特征:",best_feat.__doc__,
107 |                         "误差=",best_error)
108 |         return best_feat, best_partition
109 | 
110 |     def sum_losses(self, data_subset):
111 |         """返回数据集（不再分裂）的损失总和。
112 |         使用 leaf_prediction 对所有叶子进行单一预测。
113 |         使用 split_to_optimize 进行评估。
114 |         """
115 |         prediction = self.leaf_value(data_subset, self.target.frange)
116 |         error = sum(self.split_to_optimize(prediction, self.target(e))
117 |                    for e in data_subset)
118 |         return error
```

```python
119 def partition(data_subset,feature):
120 |     """根据特征划分 data_subset"""
121 |     true_examples = []
122 |     false_examples = []
123 |     for example in data_subset:
124 |         if feature(example):
125 |             true_examples.append(example)
126 |         else:
127 |             false_examples.append(example)
128 |     return false_examples, true_examples
```

测试用例：

```python
131 from learnProblem import Data_set, Data_from_file
132
133 def testDT(data, print_tree=True, selections = None, **tree_args):
134 |     """打印不同评估标准和叶子选择方式的误差和树结构。
135 |     """
136 |     if selections == None: # 使用适合目标类型的选择方式
137 |         selections = Predict.select[data.target.ftype]
138 |     evaluation_criteria = Evaluate.all_criteria
139 |     print("分裂选择","叶子选择\t","#leaves",'\t'.join(eccrit.__doc__
140 |                                     for eccrit in
141 |                                     evaluation_criteria),sep="\t")
142
143 |     for crit in evaluation_criteria:
144 |         for leaf in selections:
145 |             tree = DT_learner(data, split_to_optimize=crit,
146 |                             leaf_prediction=leaf,
147 |                             **tree_args).learn()
148 |             print(crit.__doc__, leaf.__doc__, tree.num_leaves,
149 |                     "\t".join("{:.7f}".format(data.evaluate_dataset(data.test,
150 |                                             tree, eccrit))
151 |                             for eccrit in evaluation_criteria),sep="\t")
152 |         if print_tree:
153 |             print(tree.__doc__)
154
155 #DT_learner.max_display_level = 4
156 if __name__ == "__main__":
157 |     # 选择一个数据文件
158 |     #data=Data_from_file('data/SPECT.csv', target_index=0);
159 |         print("SPECT.csv")
160 |     #data=Data_from_file('data/iris.data', target_index=-1);
161 |         print("iris.data")
162 |     data = Data_from_file('data/carbool.csv', target_index=-1, seed=123)
163 |     #data = Data_from_file('data/mail_reading.csv', target_index=-1);
164 |         print("mail_reading.csv")
165 |     #data = Data_from_file('data/holiday.csv', has_header=True,
166 |     #    num_train=19, target_index=-1); print("holiday.csv")
167 |     testDT(data, print_tree=False)
```

请注意，不同的运行可能会产生不同的值，因为它们对训练集和测试集的划分方式不同。因此，如果你对哪种方法更有效有一个假设，请确保它在不同的运行中都成立。

**练习 7.6** 当前算法没有非常复杂的停止准则。当前的停止准则是什么？（提示：你需要查看 *learn_tree* 和 *select_split* 两个函数。）

**练习 7.7** 扩展当前算法，在停止准则中加入以下内容：

- (a) 最小子节点大小；如果某个子节点的元素少于此值，则不使用该分裂。
- (b) 树深度的深度限制。
- (c) 改进界限，即只有当分裂后的误差比不分裂的误差至少好一个改进界限时，才进行分裂。

这些参数取什么值能使测试集上的预测误差最小？请在多个数据集上尝试。

**练习 7.8** 在没有任何输入特征的情况下，通常最好加入一个伪计数，将其加到训练数据的计数中。修改代码，使其在预测中包含伪计数。在评估分裂时，包含伪计数可能会使分裂比不分裂更差。使用改进界限和伪计数进行剪枝，是否比单独使用改进界限能使算法表现更好？

**练习 7.9** 有人建议使用信息增益（相当于对数损失的贪心优化）作为构建树时的改进度量，即使他们希望在最终树中得到非概率预测。这是否比短视地选择对我们用于判断最终预测的评估标准最佳的分裂效果更好？

### 7.5 交叉验证与参数调优

> 要运行交叉验证演示，请在 "aipython" 文件夹中加载 "learnCrossValidation.py"，例如使用 `ipython -i learnCrossValidation.py`。运行末尾的示例以生成类似图 7.15 的图表。请注意，不同的运行会产生不同的图表，因此你的图表不会与教科书中的完全相同。要尝试更多示例，请复制并粘贴该文件底部被注释掉的命令。这需要安装了 matplotlib 的 Python 3。

上述决策树对数据存在过拟合。确定预测是否过拟合的一种方法是交叉验证。下面的代码实现了 $k$-折交叉验证，可用于选择参数值以最好地拟合训练数据。如果我们想使用参数调优来改善特定数据集上的预测，我们只能使用训练数据（而不是测试数据）来调整参数。

在 $k$-折交叉验证中，我们将训练集划分为 $k$ 个大小大致相等的折（每个折是示例的一个枚举）。对于每一折，我们在其他示例上进行训练，并确定在该折上的预测误差。例如，如果有 10 折，我们使用 90% 的数据进行训练，然后在剩余的 10% 数据上进行测试。我们这样做 10 次，使得每个示例都被用作一次测试集，并在训练集中出现 9 次。

```python
# learnCrossValidation.py — 用于参数调优的交叉验证
from learnProblem import Data_set, Data_from_file, Evaluate
from learnNoInputs import Predict
from learnDT import DT_learner
import matplotlib.pyplot as plt
import random
class K_fold_dataset(object):
    def __init__(self, training_set, num_folds):
        self.data = training_set.train.copy()
        self.target = training_set.target
        self.input_features = training_set.input_features
        self.num_folds = num_folds
        self.conditions = training_set.conditions

        random.shuffle(self.data)
        self.fold_boundaries = [(len(self.data)*i)//num_folds
                                for i in range(0,num_folds+1)]

    def fold(self, fold_num):
        for i in range(self.fold_boundaries[fold_num],
                       self.fold_boundaries[fold_num+1]):
            yield self.data[i]

    def fold_complement(self, fold_num):
        for i in range(0,self.fold_boundaries[fold_num]):
            yield self.data[i]
        for i in range(self.fold_boundaries[fold_num+1],len(self.data)):
            yield self.data[i]
```

验证误差是每个示例的平均误差，我们在每一折上进行测试，并在其他折上进行学习。

def validation_error(self, learner, error_measure, **other_params):
    error = 0
    try:
        for i in range(self.num_folds):
            predictor = learner(self,
                train=list(self.fold_complement(i)),
                **other_params).learn()
            error += sum(error_measure(predictor(e), self.target(e))
                         for e in self.fold(i))
    except ValueError:
        return float("inf") # 无穷大
    return error/len(self.data)

plot_error 方法绘制平均误差随决策树搜索中最小样本数变化的函数图像，分别针对验证集和测试集。验证集上的误差可用于调整参数——选择使误差最小化的参数值。测试集上的误差则不能用于调整参数；如果这样使用，它就无法用于测试该方法在未见样本上的表现。

def plot_error(data, criterion=Evaluate.squared_loss,
    leaf_prediction=Predict.empirical,
    num_folds=5, maxx=None, xscale='linear'):
    """绘制验证集和测试集上的误差随最小样本数设置变化的图像。
    xscale 应为 'log' 或 'linear'
    """
    plt.ion()
    plt.xscale(xscale) # 在对数和线性刻度之间切换
    plt.xlabel("min_child_weight")
    plt.ylabel("average "+criterion.__doc__)
    folded_data = K_fold_dataset(data, num_folds)
    if maxx == None:
        maxx = len(data.train)//2+1
    verrors = [] # 验证误差
    terrors = [] # 测试集误差
    for mcw in range(1,maxx):
        verrors.append(folded_data.validation_error(DT_learner,criterion,leaf_prediction=leaf_prediction,
                                              min_child_weight=mcw))
        tree = DT_learner(data, criterion, leaf_prediction=leaf_prediction,
                         min_child_weight=mcw).learn()
        terrors.append(data.evaluate_dataset(data.test,tree,criterion))
    plt.plot(range(1,maxx), verrors, ls='-',color='k',
             label="validation for "+criterion.__doc__)
    plt.plot(range(1,maxx), terrors, ls='--',color='k',
             label="test set for "+criterion.__doc__)
    plt.legend()
    plt.draw()

![](img/4876dd46faf0697561fe235299a6bed6_173_0.png)

# 以下代码生成 Poole 和 Mackworth [2023] 图 7.18 的图表
# data = Data_from_file('data/SPECT.csv',target_index=0, seed=123)
# plot_error(data, criterion=Evaluate.log_loss,
#            leaf_prediction=Predict.laplace)
# 也可以尝试：
# plot_error(data)
# data = Data_from_file('data/carbool.csv', target_index=-1, seed=123)

图 7.2 显示了验证集和测试集上的平均平方损失随决策树学习算法中 min_child_weight 变化的函数关系。（使用种子 12345 的 SPECT 数据，随后调用 plot_error(data)）。不同的种子会产生不同的图表。交叉验证背后的假设是，使验证集损失最小化的参数，也将是测试集的良好参数。

请注意，对于相同数据的不同运行将具有相同的测试误差，但验证误差不同。如果你使用不同的种子重新运行 Data_from_file，你将获得新的测试集和训练集，因此图表也会改变。

## 练习 7.10 修改误差图，使其能够评估第 7.6 节练习中的停止标准。哪个标准影响最大？

### 7.6 线性回归与分类

这是一个用于线性回归和分类的随机梯度下降搜索器。

learnLinear.py — 线性回归与分类

11 from learnProblem import Learner
12 import random, math
13
14 class Linear_learner(Learner):
15     def __init__(self, dataset, train=None,
16                 learning_rate=0.1, max_init = 0.2,
17                 squashed=True, batch_size=10):
18         """创建一个用于线性分类器的梯度下降搜索器。
19         主要学习过程由 learn() 执行。
20
21         dataset 提供目标和输入特征
22         train 提供要使用的训练数据子集
23         number_iterations 是梯度下降的默认步数
24         learning_rate 是梯度下降的步长
25         max_init 是初始权重的最大绝对值
25         squashed 指定输出是否为压缩的线性函数
27         """
28         self.dataset = dataset
29         self.target = dataset.target
30         if train==None:
31             self.train = self.dataset.train
32         else:
33             self.train = train
34         self.learning_rate = learning_rate
35         self.squashed = squashed
36         self.batch_size = batch_size
37         self.input_features = [one]+dataset.input_features # one 在下面定义
38                                     below
39         self.weights = {feat:random.uniform(-max_init,max_init)
40                                     for feat in self.input_features}

predictor 根据当前参数设置预测一个样本的值。
predictor_string 给出预测器的字符串表示。

learnLinear.py — (续)

41
42     def predictor(self,e):
43         """返回学习器对样本 e 的预测"""
44         linpred = sum(w*f(e) for f,w in self.weights.items())
45         if self.squashed:
46             return sigmoid(linpred)
47         else:
48             return linpred
49
50     def predictor_string(self, sig_dig=3):

python
"""返回当前预测函数的文档字符串
sig_dig 是数字的有效位数"""
doc = "+".join(str(round(val,sig_dig))+"*"+feat.__doc__
            for feat,val in self.weights.items())
if self.squashed:
    return "sigmoid("+ doc+")"
else:
    return doc

learn 是学习器的主要算法。它执行 num_iter 步随机梯度下降。只指定了迭代次数；其他参数从类中获取。

python
def learn(self,num_iter=100):
    batch_size = min(self.batch_size, len(self.train))
    d = {feat:0 for feat in self.weights}
    for it in range(num_iter):
        self.display(2,"prediction=",self.predictor_string())
        for e in random.sample(self.train, batch_size):
            error = self.predictor(e) - self.target(e)
            update = self.learning_rate*error
            for feat in self.weights:
                d[feat] += update*feat(e)
        for feat in self.weights:
            self.weights[feat] -= d[feat]
            d[feat]=0
    return self.predictor

one 是一个始终返回 1 的函数。这用于其中一个输入属性。

python
def one(e):
    "1"
    return 1

sigmoid(x) 是函数 $$\frac{1}{1 + e^{-x}}$$

sigmoid 的反函数是 logit 函数

python
def sigmoid(x):
    return 1/(1+math.exp(-x))

def logit(x):
    return -math.log(1/x-1)

$sigmoid([x_0, v_2, \dots])$ 返回 $[v_0, v_2, \dots]$，其中

$$ v_i = \frac{exp(x_i)}{\sum_j exp(x_j)} $$

sigmoid 的反函数是 logit 函数

python
def softmax(xs,domain=None):
    """xs 是一个值列表，
    domain 是定义域（一个列表），如果列表应被返回则为 None
    返回定义域上的分布（一个字典）
    """
    m = max(xs) # 使用 m 防止溢出（以及所有值下溢）
    exps = [math.exp(x-m) for x in xs]
    s = sum(exps)
    if domain:
        return {d:v/s for (d,v) in zip(domain,exps)}
    else:
        return [v/s for v in exps]

def indicator(v, domain):
    return [1 if v==dv else 0 for dv in domain]

以下在数据集上测试学习器。取消注释其他数据集以获取不同的示例。

python
from learnProblem import Data_set, Data_from_file, Evaluate
from learnProblem import Evaluate
import matplotlib.pyplot as plt

def test(**args):
    data = Data_from_file('data/SPECT.csv', target_index=0)
    # data = Data_from_file('data/mail_reading.csv', target_index=-1)
    # data = Data_from_file('data/carbool.csv', target_index=-1)
    learner = Linear_learner(data,**args)
    learner.learn()
    print("function learned is", learner.predictor_string())
    for ecrit in Evaluate.all_criteria:
        test_error = data.evaluate_dataset(data.test, learner.predictor, ecrit)
        print(" Average", ecrit.__doc__, "is", test_error)

以下绘制训练集和测试集上的误差随梯度下降步数变化的图像。

python
def plot_steps(learner=None,
               data = None,
               criterion=Evaluate.squared_loss,## 7.6 学习曲线

```python
def plot_steps(data,
               learner=None,
               criterion=Evaluate.squared_loss,
               step=1,
               num_steps=1000,
               log_scale=True,
               legend_label=""):
    """
    绘制学习器的训练误差和测试误差曲线。
    data 是要使用的数据集。
    learner_class 是学习算法的类。
    criterion 是在 y 轴上绘制的评估准则。
    step 指定图表上每个点之间运行的步数。
    num_steps 是要绘制的点数。
    """
    if legend_label != "":
        legend_label += " "
    plt.ion()
    plt.xlabel("step")
    plt.ylabel("平均 " + criterion.__doc__)
    if log_scale:
        plt.xscale('log')
    else:
        plt.xscale('linear')
    if data is None:
        data = Data_from_file('data/holiday.csv', has_header=True,
                              num_train=19, target_index=-1)
        #data = Data_from_file('data/SPECT.csv', target_index=0)
        #data = Data_from_file('data/mail_reading.csv', target_index=-1)
        #data = Data_from_file('data/carbool.csv', target_index=-1)
    #random.seed(None)  # reset seed
    if learner is None:
        learner = Linear_learner(data)
    train_errors = []
    test_errors = []
    for i in range(1, num_steps+1, step):
        test_errors.append(data.evaluate_dataset(data.test,
                                                 learner.predictor, criterion))
        train_errors.append(data.evaluate_dataset(data.train,
                                                  learner.predictor, criterion))
        learner.display(2, "训练误差:", train_errors[-1],
                        "测试误差:", test_errors[-1])
        learner.learn(num_iter=step)
    plt.plot(range(1, num_steps+1, step), train_errors, ls='-', label=legend_label+"训练")
    plt.plot(range(1, num_steps+1, step), test_errors, ls='--', label=legend_label+"测试")
    plt.legend()
    plt.draw()
    learner.display(1, "训练误差:", train_errors[-1],
                    "测试误差:", test_errors[-1])

if __name__ == "__main__":
    test()
```

![](img/4876dd46faf0697561fe235299a6bed6_178_0.png)

图 7.3：在 SPECT 数据集上运行 `plot_steps` 的结果

```python
# 这段代码生成图 7.3
#from learnProblem import Data_set_augmented, prod_feat
#data = Data_from_file('data/SPECT.csv', prob_test=0.5, target_index=0, seed=123)
#dataplus = Data_set_augmented(data, [], [prod_feat])
#plot_steps(data=data, num_steps=1000)
#plot_steps(data=dataplus, num_steps=1000) # 警告：非常慢
```

图 7.3 展示了上述代码中 `plot_steps(data=data, num_steps=1000)` 的运行结果。你认为使用增强后的数据（具有额外特征）会发生什么？提示：思考欠拟合和过拟合问题。

**练习 7.11** 压缩学习器只在 (0,1) 范围内进行预测。如果输出值为 {1,2,3,4}，则预测值小于 1 或大于 4 没有意义。修改压缩学习器，使其能够学习 (1,4) 范围内的值。在文件 'data/car.csv' 上测试它。

以下代码绘制了预测值随梯度下降步数变化的曲线。我们首先定义一个允许实数（整数和浮点数）的 *range* 版本。

```python
def arange(start, stop, step):
    """返回 [start,stop) 区间内、以 step 为间隔的值的枚举，类似于内置的 range(start,stop,step) 但允许整数和浮点数。注意实数运算可能出现舍入误差。（或使用 numpy.arange）"""
    while start < stop:
        yield start
        start += step

def plot_prediction(data,
    learner=None,
    minx=0,
    maxx=5,
    step_size=0.01,  # 用于绘图
    label="函数"):
    plt.ion()
    plt.xlabel("x")
    plt.ylabel("y")
    if learner is None:
        learner = Linear_learner(data, squashed=False)
    learner.learning_rate=0.001
    learner.learn(100)
    learner.learning_rate=0.0001
    learner.learn(1000)
    learner.learning_rate=0.00001
    learner.learn(10000)
    learner.display(1,"学习到的函数是", learner.predictor_string(),
        "误差=",data.evaluate_dataset(data.train, learner.predictor, Evaluate.squared_loss))
    plt.plot([e[0] for e in data.train],[e[-1] for e in data.train],"bo",label="数据")
    plt.plot(list(arange(minx,maxx,step_size)),[learner.predictor([x])
        for x in arange(minx,maxx,step_size)],
        label=label)
    plt.legend()
    plt.draw()

# learnLinear.py — (续)
from learnProblem import Data_set_augmented, power_feat
def plot_polynomials(data,
    learner_class=Linear_learner,
    max_degree=5,
    minx=0,
    maxx=5,
    num_iter=1000000,
    learning_rate=0.00001,
    step_size=0.01, # 用于绘图
    ):
    plt.ion()
    plt.xlabel("x")
    plt.ylabel("y")
    plt.plot([e[0] for e in data.train],[e[-1] for e in data.train],"ko",label="数据")
    x_values = list(arange(minx,maxx,step_size))
    line_styles = ['-','--','-.',':']
    colors = ['0.5','k','k','k','k']
    for degree in range(max_degree):
        data_aug = Data_set_augmented(data,[power_feat(n) for n in range(1,degree+1)],
                                      include_orig=False)
        learner = learner_class(data_aug,squashed=False)
        learner.learning_rate = learning_rate
        learner.learn(num_iter)
        learner.display(1,"对于阶数",degree,
                        "学习到的函数是", learner.predictor_string(),
                        "误差=",data.evaluate_dataset(data.train,
                                                       learner.predictor, Evaluate.squared_loss))
        ls = line_styles[degree % len(line_styles)]
        col = colors[degree % len(colors)]
        plt.plot(x_values,[learner.predictor([x]) for x in x_values],
                 linestyle=ls, color=col,
                 label="阶数="+str(degree))
    plt.legend(loc='upper left')
    plt.draw()

# 尝试：
#data0 = Data_from_file('data/simp_regr.csv', prob_test=0,
#                       boolean_features=False, target_index=-1)
#plot_prediction(data0)
#plot_polynomials(data0)
#如果步长更大些会怎样？
#datam = Data_from_file('data/mail_reading.csv', target_index=-1)
#plot_prediction(datam)
```

### 7.7 提升（Boosting）

以下代码实现了用于回归的功能梯度提升。通过从基础数据集中每个样本的目标值中减去偏移函数的预测值，可以创建一个提升后的数据集。这不会保存新数据集，而是按需生成。所使用的空间大小是恒定的，与数据集的大小无关。

```python
# learnBoosting.py — 功能梯度提升
from learnProblem import Data_set, Learner, Evaluate
from learnNoInputs import Predict
from learnLinear import sigmoid
import statistics
import random

class Boosted_dataset(Data_set):
    def __init__(self, base_dataset, offset_fun, subsample=1.0):
        """新的数据集，类似于 base_dataset，
            但从每个样本 e 的目标值中减去了 offset_fun(e)。
        """
        self.base_dataset = base_dataset
        self.offset_fun = offset_fun
        self.train = \
            random.sample(base_dataset.train,int(subsample*len(base_dataset.train)))
        self.test = base_dataset.test
        #Data_set.__init__(self, base_dataset.train, base_dataset.test,
        #                   base_dataset.prob_test, base_dataset.target_index)

    #def create_features(self):
        """创建新特征 - 在 Data_set.init() 结束时调用
        定义一个新的目标值。
        """
        self.input_features = self.base_dataset.input_features
        def newout(e):
            return self.base_dataset.target(e) - self.offset_fun(e)
        newout.frange = self.base_dataset.target.frange
        newout.ftype = self.infer_type(newout.frange)
        self.target = newout

    def conditions(self, *args, colsample_bytree=0.5, **nargs):
        conds = self.base_dataset.conditions(*args, **nargs)
        return random.sample(conds, int(colsample_bytree*len(conds)))
```

提升学习器接收一个数据集和一个基础学习器，并返回一个新的预测器。基础学习器接收一个数据集，并返回一个 Learner 对象。

```python
# learnBoosting.py — (续)
class Boosting_learner(Learner):
    def __init__(self, dataset, base_learner_class, subsample=0.8):
        self.dataset = dataset
        self.base_learner_class = base_learner_class
        self.subsample = subsample
        mean = sum(self.dataset.target(e)
                   for e in self.dataset.train)/len(self.dataset.train)
        self.predictor = lambda e:mean # 对每个样本返回均值的函数
        self.predictor.__doc__ = "lambda e:"+str(mean)
        self.offsets = [self.predictor] # 基础学习器列表
        self.predictors = [self.predictor] # 预测器列表
        self.errors = [data.evaluate_dataset(data.test, self.predictor,
            Evaluate.squared_loss)]
        self.display(1,"预测均值，测试集平均平方误差=",
            self.errors[0] )
```

https://aipython.org

版本 0.9.12

2024年1月18日

def learn(self, num_ensembles=10):
    """向集成中添加 num_ensemble 个学习器。
    返回一个新的预测器。
    """
    for i in range(num_ensembles):
        train_subset = Boosted_dataset(self.dataset, self.predictor,
                                      subsample=self.subsample)
        learner = self.base_learner_class(train_subset)
        new_offset = learner.learn()
        self.offsets.append(new_offset)
        def new_pred(e, old_pred=self.predictor, off=new_offset):
            return old_pred(e)+off(e)
        self.predictor = new_pred
        self.predictors.append(new_pred)
        self.errors.append(data.evaluate_dataset(data.test,
                                self.predictor, Evaluate.squared_loss))
        self.display(1,f"迭代次数 {len(self.offsets)-1}, 树大小 = "
                                f"{new_offset.num_leaves}. 均方损失="
                                f"{self.errors[-1]}")
    return self.predictor

为了测试，`sp_DT_learner` 返回一个学习器，该学习器在叶节点预测均值并使用平方损失进行评估。它也可以接受参数来改变树的默认参数。

# 测试

from learnDT import DT_learner
from learnProblem import Data_set, Data_from_file

def sp_DT_learner(split_to_optimize=Evaluate.squared_loss,
                  leaf_prediction=Predict.mean,**nargs):
    """创建一个学习器，其默认参数被 **nargs 替换。
    """
    def new_learner(dataset):
        return DT_learner(dataset,split_to_optimize=split_to_optimize,
                         leaf_prediction=leaf_prediction, **nargs)
    return new_learner

#data = Data_from_file('data/car.csv', target_index=-1) 回归
data = Data_from_file('data/student/student-mat-nq.csv',
    separator=';',has_header=True,target_index=-1,seed=13,include_only=list(range(30))+[32])
    #2.0537973790924946
#data = Data_from_file('data/SPECT.csv', target_index=0, seed=62) #123)
#data = Data_from_file('data/mail_reading.csv', target_index=-1)
#data = Data_from_file('data/holiday.csv', has_header=True, num_train=19,
                       target_index=-1)
#learner10 = Boosting_learner(data,
                            sp_DT_learner(split_to_optimize=Evaluate.squared_loss,
#learner7 = Boosting_learner(data, sp_DT_learner(0.7))
#learner5 = Boosting_learner(data, sp_DT_learner(0.5))
#predictor9 =learner9.learn(10)
#for i in learner9.offsets: print(i.__doc__)
import matplotlib.pyplot as plt

def plot_boosting_trees(data, steps=10, mcws=[30,20,20,10], gammas=[100,200,300,500]):
    # 为减少杂乱，取消以下两行之一的注释
    #mcws=[10]
    #gammas=[200]
    learners = [(mcw, gamma, Boosting_learner(data,
        sp_DT_learner(min_child_weight=mcw, gamma=gamma)))
        for gamma in gammas for mcw in mcws
        ]
    plt.ion()
    plt.xscale('linear') # 在对数和线性刻度之间切换
    plt.xlabel("树的数量")
    plt.ylabel("均方损失")
    markers = (m+c for c in ['k','g','r','b','m','c','y'] for m in ['-','--','-.',':'])
    for (mcw,gamma,learner) in learners:
        data.display(1,f"min_child_weight={mcw}, gamma={gamma}")
        learner.learn(steps)
        plt.plot(range(steps+1), learner.errors, next(markers),
                 label=f"min_child_weight={mcw}, gamma={gamma}")
    plt.legend()
    plt.draw()

# plot_boosting_trees(data)

#### 7.7.1 梯度树提升

以下实现了用于分类的梯度提升树。如果你想将此梯度树提升用于实际问题，我们推荐使用 XGBoost [Chen and Guestrin, 2016] 或 LightGBM [Ke, Meng, Finley, Wang, Chen, Ma, Ye, and Liu, 2017]。

GTB_learner 是 DT_learner 的子类。learn_tree 方法未被修改。DT_learner 假设叶节点的值就是该叶节点的预测值，因此需要重写 leaf_value。它还假设一个叶节点中的所有节点具有相同的预测值，但在 GBT 中，一个叶节点中的元素可能具有不同的值，取决于之前的树。因此，也需要重写 sum_losses。

```python
class GTB_learner(DT_learner):
    def __init__(self, dataset, number_trees, lambda_reg=1, gamma=0,
        **dtargs):
        DT_learner.__init__(self, dataset,
            split_to_optimize=Evaluate.log_loss, **dtargs)
        self.number_trees = number_trees
        self.lambda_reg = lambda_reg
        self.gamma = gamma
        self.trees = []

    def learn(self):
        for i in range(self.number_trees):
            tree =
                self.learn_tree(self.dataset.conditions(self.max_num_cuts),
                    self.train)
            self.trees.append(tree)
            self.display(1,f"""迭代次数 {i} 树大小 = {tree.num_leaves}
            训练集对数损失={
                self.dataset.evaluate_dataset(self.dataset.train,
                    self.gtb_predictor, Evaluate.log_loss)
            } 测试集对数损失={
                self.dataset.evaluate_dataset(self.dataset.test,
                    self.gtb_predictor, Evaluate.log_loss)}""")
        return self.gtb_predictor

    def gtb_predictor(self, example, extra=0):
        """对示例的预测，
        extra 是针对此示例的额外贡献
        """
        return sigmoid(sum(t(example) for t in self.trees)+extra)

    def leaf_value(self, egs, domain=[0,1]):
        """叶节点对于示例 egs 的值
        domain 参数被忽略"""
        pred_acts = [(self.gtb_predictor(e),self.target(e)) for e in egs]
        return sum(a-p for (p,a) in pred_acts) /(sum(p*(1-p) for (p,a) in pred_acts)+self.lambda_reg)

    def sum_losses(self, data_subset):
        """返回数据集的损失总和（假设一个叶节点形成且不再进行分裂）
        """
        leaf_val = self.leaf_value(data_subset)
        error = sum(Evaluate.log_loss(self.gtb_predictor(e,leaf_val),
                    self.target(e))
                for e in data_subset) + self.gamma
        return error
```

# 测试

```python
# data = Data_from_file('data/carbool.csv', target_index=-1, seed=123)
# gtb_learner = GTB_learner(data, 10)
# gtb_learner.learn()
```

## 7. 监督机器学习

## 第 8 章

# 神经网络和深度学习

警告：这并非旨在成为深度学习的高效实现。如果你想在中等规模或大规模数据上进行严肃的机器学习，我们推荐 Keras (https://keras.io) [Chollet, 2021] 或 PyTorch (https://pytorch.org)，它们非常高效，尤其是在 GPU 上。然而，它们是黑盒子。AIPython 的神经网络代码应该被看作是一个由玻璃制成的汽车发动机；你可以准确地看到它的工作原理，即使它不快。

与 Keras 相同的参数具有相同的名称。在 AIPython 中，激活函数被视为单独的层，这使得它们更具模块化和可读性。

### 8.1 层

神经网络由层构建而成。这提供了层的模块化实现。层可以轻松地以多种配置堆叠。一层需要实现一个函数来根据输入计算输出值，一种反向传播误差的方法，也许还要更新其参数。

```python
from learnProblem import Learner, Data_set, Data_from_file, Data_from_files, Evaluate
from learnLinear import sigmoid, one, softmax, indicator
import random, math, time
class Layer(object):
    def __init__(self, nn, num_outputs=None):
        """给定输入列表，输出将产生长度为 num_outputs 的列表。

        nn 是此层所属的神经网络
        num_outputs 是此层的输出数量。
        """
        self.nn = nn
        self.num_inputs = nn.num_outputs # nn 的输出是此层的输入
        if num_outputs:
            self.num_outputs = num_outputs
        else:
            self.num_outputs = nn.num_outputs # 与输入相同
    def output_values(self,input_values, training=False):
        """返回此层对于给定输入值的输出。
        input_values 是输入到此层的列表（长度为 num_inputs）
        返回长度为 self.num_outputs 的列表。
        它在训练和预测时可以有不同的行为。
        """
        raise NotImplementedError("output_values") # 抽象方法
    def backprop(self,errors):
        """反向传播输出上的误差
        errors 是输出的误差列表（长度为 self.num_outputs）。
        返回此层输入的误差（长度为 self.num_inputs）。

        你可以假设这只是在相应的 output_values 之后调用，
        它可以记住反向传播所需的信息。
        """
        raise NotImplementedError("backprop") # 抽象方法
    def update(self):
        """在一批数据后更新参数。
        由有参数的层重写
        """
        pass
```

#### 8.1.1 线性层

线性层维护一个权重数组。`self.weights[0][i]` 是输入 `i` 和输出 `o` 之间的权重。输入末尾会添加一个 1。默认初始化是 Glorot 均匀初始化器 [Glorot and Bengio, 2010]，这也是 Keras 中的默认设置。另一种方式是提供一个限制值，在这种情况下## 8.1. 层

权重值在范围 `[−limit, limit]` 内均匀随机选择。Keras 单独处理偏置项，并默认初始化为零。

```python
class Linear_complete_layer(Layer):
    """a completely connected layer"""
    def __init__(self, nn, num_outputs, limit=None):
        """A completely connected linear layer.
        nn is a neural network that the inputs come from
        num_outputs is the number of outputs
        the random initialization of parameters is in range [-limit,limit]
        """
        Layer.__init__(self, nn, num_outputs)
        if limit is None:
            limit = math.sqrt(6/(self.num_inputs+self.num_outputs))
        # self.weights[o][i] is the weight between input i and output o
        self.weights = [[random.uniform(-limit, limit) if inf <
                self.num_inputs else 0
                       for inf in range(self.num_inputs+1)]
                      for outf in range(self.num_outputs)]
        self.delta = [[0 for inf in range(self.num_inputs+1)]
                      for outf in range(self.num_outputs)]

    def output_values(self, input_values, training=False):
        """Returns the outputs for the input values.
        It remembers the values for the backprop.

        Note in self.weights there is a weight list for every output,
        so wts in self.weights loops over the outputs.
        The bias is the *last* value of each list in self.weights.
        """
        self.inputs = input_values + [1]
        return [sum(w*val for (w,val) in zip(wts,self.inputs))
                for wts in self.weights]

    def backprop(self, errors):
        """Backpropagate the errors, updating the weights and returning the
        error in its inputs.
        """
        input_errors = [0]*(self.num_inputs+1)
        for out in range(self.num_outputs):
            for inp in range(self.num_inputs+1):
                input_errors[inp] += self.weights[out][inp] * errors[out]
                self.delta[out][inp] += self.inputs[inp] * errors[out]
        return input_errors[:-1] # remove the error for the "1"

    def update(self):
        """updates parameters after a batch"""
        batch_step_size = self.nn.learning_rate / self.nn.batch_size
        for out in range(self.num_outputs):
            for inp in range(self.num_inputs+1):
                self.weights[out][inp] -= batch_step_size * self.delta[out][inp]
                self.delta[out][inp] = 0
```

#### 8.1.2 ReLU 层

隐藏节点的标准激活函数是 **ReLU**。

```python
class ReLU_layer(Layer):
    """Rectified linear unit (ReLU) f(z) = max(0, z).
    The number of outputs is equal to the number of inputs.
    """
    def __init__(self, nn):
        Layer.__init__(self, nn)

    def output_values(self, input_values, training=False):
        """Returns the outputs for the input values.
        It remembers the input values for the backprop.
        """
        self.input_values = input_values
        self.outputs = [max(0,inp) for inp in input_values]
        return self.outputs

    def backprop(self, errors):
        """Returns the derivative of the errors"""
        return [e if inp>0 else 0 for e,inp in zip(errors,
                       self.input_values)]
```

#### 8.1.3 Sigmoid 层

隐藏层激活函数的传统标准之一是 **sigmoid**。这里包含它用于实验。

```python
class Sigmoid_layer(Layer):
    """sigmoids of the inputs.
    The number of outputs is equal to the number of inputs.
    Each output is the sigmoid of its corresponding input.
    """
    def __init__(self, nn):
        Layer.__init__(self, nn)

    def output_values(self, input_values, training=False):
        """Returns the outputs for the input values.
        It remembers the output values for the backprop.
        """
        self.outputs = [sigmoid(inp) for inp in input_values]
        return self.outputs

    def backprop(self, errors):
        """Returns the derivative of the errors"""
        return [e*out*(1-out) for e,out in zip(errors, self.outputs)]
```

### 8.2 前馈网络

```python
class NN(Learner):
    def __init__(self, dataset, validation_proportion=0.1,
        learning_rate=0.001):
        """Creates a neural network for a dataset,
        layers is the list of layers
        """
        self.dataset = dataset
        self.output_type = dataset.target.ftype
        self.learning_rate = learning_rate
        self.input_features = dataset.input_features
        self.num_outputs = len(self.input_features)
        validation_num = int(len(self.dataset.train)*validation_proportion)
        if validation_num > 0:
            random.shuffle(self.dataset.train)
            self.validation_set = self.dataset.train[-validation_num:]
            self.training_set = self.dataset.train[:-validation_num]
        else:
            self.validation_set = []
            self.training_set = self.dataset.train
        self.layers = []
        self.bn = 0 # number of batches run

    def add_layer(self, layer):
        """add a layer to the network.
        Each layer gets number of inputs from the previous layers outputs.
        """
        self.layers.append(layer)
        self.num_outputs = layer.num_outputs

    def predictor(self, ex):
        """Predicts the value of the first output for example ex.
        """
        values = [f(ex) for f in self.input_features]
        for layer in self.layers:
            values = layer.output_values(values)
        return sigmoid(values[0]) if self.output_type == "boolean" \
               else softmax(values, self.dataset.target.frange) if self.output_type == "categorical" \
               else values[0]

    def predictor_string(self):
        return "not implemented"

    def learn(self, epochs=5, batch_size=32, num_iter=None, report_each=10):
        """Learns parameters for a neural network using stochastic gradient decent.
        epochs is the number of times through the data (on average)
        batch_size is the maximum size of each batch
        num_iter is the number of iterations over the batches
            - overrides epochs if provided (allows for fractions of epochs)
        report_each means give the errors after each multiple of that iterations
        """
        self.batch_size = min(batch_size, len(self.training_set)) # don't have batches bigger than training size
        if num_iter is None:
            num_iter = (epochs * len(self.training_set)) // self.batch_size
        #self.display(0,"Batch\t","\t".join(criterion.__doc__ for criterion in Evaluate.all_criteria))
        for i in range(num_iter):
            batch = random.sample(self.training_set, self.batch_size)
            for e in batch:
                # compute all outputs
                values = [f(e) for f in self.input_features]
                for layer in self.layers:
                    values = layer.output_values(values, training=True)
                # backpropagate
                predicted = [sigmoid(v) for v in values] if self.output_type == "boolean"\
                    else softmax(values) if self.output_type == "categorical"\
                    else values
                actuals = indicator(self.dataset.target(e), self.dataset.target.frange) \
                    if self.output_type == "categorical"\
                    else [self.dataset.target(e)]
                errors = [pred-obsd for (obsd,pred) in zip(actuals,predicted)]
                for layer in reversed(self.layers):
                    errors = layer.backprop(errors)
            # Update all parameters in batch
            for layer in self.layers:
                layer.update()
            self.bn += 1
            if (i+1) % report_each == 0:
                self.display(0, self.bn, "\t",
                        "\t\t".join("{:.4f}".format(
```

### 8.3 改进的优化方法

#### 8.3.1 动量法

```python
class Linear_complete_layer_momentum(Linear_complete_layer):
    """a completely connected layer"""
    def __init__(self, nn, num_outputs, limit=None, alpha=0.9, epsilon=1e-07, vel0=0):
        """A completely connected linear layer.
        nn is a neural network that the inputs come from
        num_outputs is the number of outputs
        max_init is the maximum value for random initialization of
            parameters
        vel0 is the initial velocity for each parameter
        """
        Linear_complete_layer.__init__(self, nn, num_outputs, limit=limit)
        # self.weights[o][i] is the weight between input i and output o
        self.velocity = [[vel0 for inf in range(self.num_inputs+1)]
                    for outf in range(self.num_outputs)]
        self.alpha = alpha
        self.epsilon = epsilon

    def update(self):
        """updates parameters after a batch"""
        batch_step_size = self.nn.learning_rate / self.nn.batch_size
        for out in range(self.num_outputs):
            for inp in range(self.num_inputs+1):
                self.velocity[out][inp] = self.alpha*self.velocity[out][inp] \
                        - batch_step_size * self.delta[out][inp]
                self.weights[out][inp] += self.velocity[out][inp]
                self.delta[out][inp] = 0
```

#### 8.3.2 RMS-Prop

```python
class Linear_complete_layer_RMS_Prop(Linear_complete_layer):
    """a completely connected layer"""
    def __init__(self, nn, num_outputs, limit=None, rho=0.9, epsilon=1e-07):
        """A completely connected linear layer.
        nn is a neural network that the inputs come from
        num_outputs is the number of outputs
```

### 8.4 丢弃层

丢弃层作为一个层来实现。

```python
from utilities import flip
class Dropout_layer(Layer):
    """Dropout layer
    """
    def __init__(self, nn, rate=0):
        """
        rate is fraction of the input units to drop. 0 =< rate < 1
        """
        self.rate = rate
        Layer.__init__(self, nn)

    def output_values(self, input_values, training=False):
        """Returns the outputs for the input values.
        It remembers the input values for the backprop.
        """
        if training:
            scaling = 1/(1-self.rate)
            self.mask = [0 if flip(self.rate) else 1
                         for _ in input_values]
            return [x*y*scaling for (x,y) in zip(input_values, self.mask)]
        else:
            return input_values

    def backprop(self,errors):
        """Returns the derivative of the errors"""
        return [x*y for (x,y) in zip(errors, self.mask)]

class Dropout_layer_0(Layer):
    """Dropout layer
    """

    def __init__(self, nn, rate=0):
        """
        rate is fraction of the input units to drop. 0 =< rate < 1
        """
        self.rate = rate
        Layer.__init__(self, nn)

    def output_values(self, input_values, training=False):
        """Returns the outputs for the input values.
        It remembers the input values for the backprop.
        """
        if training:
            scaling = 1/(1-self.rate)
            self.outputs= [0 if flip(self.rate) else inp*scaling # make 0
                with probability rate
                for inp in input_values]
            return self.outputs
        else:
            return input_values

    def backprop(self,errors):
        """Returns the derivative of the errors"""
        return errors
```

#### 8.4.1 示例

以下代码构建了一个具有一个隐藏层的神经网络。假设输出为布尔型或实数型。如果是分类型，最终层的输出数量应与类别数相同（以便使用softmax）。

```python
#data = Data_from_file('data/mail_reading.csv', target_index=-1)
#data = Data_from_file('data/mail_reading_consis.csv', target_index=-1)
data = Data_from_file('data/SPECT.csv', prob_test=0.3, target_index=0,
                    seed=12345)
#data = Data_from_file('data/iris.data', prob_test=0.2, target_index=-1) #
                    150 examples approx 120 test + 30 test
#data = Data_from_file('data/if_x_then_y_else_z.csv', num_train=8,
                    target_index=-1) # not linearly sep
#data = Data_from_file('data/holiday.csv', target_index=-1) #, num_train=19)
#data = Data_from_file('data/processed.cleveland.data', target_index=-1)
#random.seed(None)

# nn3 是一个宽度为3的单隐藏层神经网络
nn3 = NN(data, validation_proportion = 0)
nn3.add_layer(Linear_complete_layer(nn3,3))
#nn3.add_layer(Sigmoid_layer(nn3))
nn3.add_layer(ReLU_layer(nn3))
nn3.add_layer(Linear_complete_layer(nn3,1)) # 当使用 output_type="boolean" 时
#nn3.learn(epochs = 100)

# nn3do 与 nn3 类似，但在隐藏层上使用了丢弃
nn3do = NN(data, validation_proportion = 0)
nn3do.add_layer(Linear_complete_layer(nn3do,3))
#nn3.add_layer(Sigmoid_layer(nn3)) # 注释掉这行或下一行
nn3do.add_layer(ReLU_layer(nn3do))
nn3do.add_layer(Dropout_layer(nn3do, rate=0.5))
nn3do.add_layer(Linear_complete_layer(nn3do,1))
#nn3do.learn(epochs = 100)

# nn3_rmsp 与 nn3 类似，但使用 RMS prop
nn3_rmsp = NN(data, validation_proportion = 0)
nn3_rmsp.add_layer(Linear_complete_layer_RMS_Prop(nn3_rmsp,3))
#nn3_rmsp.add_layer(Sigmoid_layer(nn3_rmsp)) # 注释掉这行或下一行
nn3_rmsp.add_layer(ReLU_layer(nn3_rmsp))
nn3_rmsp.add_layer(Linear_complete_layer_RMS_Prop(nn3_rmsp,1))
#nn3_rmsp.learn(epochs = 100)

# nn3_m 与 nn3 类似，但使用动量
mm1_m = NN(data, validation_proportion = 0)
mm1_m.add_layer(Linear_complete_layer_momentum(mm1_m,3))
#mm1_m.add_layer(Sigmoid_layer(mm1_m)) # 注释掉这行或下一行
mm1_m.add_layer(ReLU_layer(mm1_m))
mm1_m.add_layer(Linear_complete_layer_momentum(mm1_m,1))
#mm1_m.learn(epochs = 100)

# nn2 有一个宽度为2的单隐藏层
nn2 = NN(data, validation_proportion = 0)
nn2.add_layer(Linear_complete_layer_RMS_Prop(nn2,2))
nn2.add_layer(ReLU_layer(nn2))
nn2.add_layer(Linear_complete_layer_RMS_Prop(nn2,1))

# nn5 有一个宽度为5的单隐藏层
nn5 = NN(data, validation_proportion = 0)
nn5.add_layer(Linear_complete_layer_RMS_Prop(nn5,5))
nn5.add_layer(ReLU_layer(nn5))
nn5.add_layer(Linear_complete_layer_RMS_Prop(nn5,1))
```

![](img/4876dd46faf0697561fe235299a6bed6_196_0.png)

图 8.1：SPECT 数据集上不同算法的训练和测试对数损失图

```python
# nn0 没有隐藏层，因此只是逻辑回归：
nn0 = NN(data, validation_proportion = 0) #learning_rate=0.05)
nn0.add_layer(Linear_complete_layer(nn0,1))
# 或尝试 RMS-Prop：
#nn0.add_layer(Linear_complete_layer_RMS_Prop(nn0,1))
```

绘图。图 8.1 显示了上述架构在 SPECT 数据集上的训练和测试性能。请注意，nn5 在测试集上的测试在大约 45,000 步后出现了无限的对数损失。预测的噪声可能表明步长过大。该图由以下代码生成：

```python
from learnLinear import plot_steps
from learnProblem import Evaluate

# 要显示图表，首先选择一个标准
# crit = Evaluate.log_loss
# crit = Evaluate.accuracy
# plot_steps(learner = nn0, data = data, criterion=crit, num_steps=10000,
    log_scale=False, legend_label="nn0")
# plot_steps(learner = nn2, data = data, criterion=crit, num_steps=10000, log_scale=False, legend_label="nn2")
# plot_steps(learner = nn3, data = data, criterion=crit, num_steps=10000, log_scale=False, legend_label="nn3")
# plot_steps(learner = nn5, data = data, criterion=crit, num_steps=10000, log_scale=False, legend_label="nn5")

# for (nn,nnname) in [(nn0,"nn0"),(nn2,"nn2"),(nn3,"nn3"),(nn5,"nn5")]:
    plot_steps(learner = nn, data = data, criterion=crit,
    num_steps=100000, log_scale=False, legend_label=nnname)

# 打印一些训练样本
#for eg in random.sample(data.train,10): print(eg,nn3.predictor(eg))

# 打印一些测试样本
#for eg in random.sample(data.test,10): print(eg,nn3.predictor(eg))

# 查看线性层中学习到的权重
# nn3.layers[0].weights
# nn3.layers[2].weights

# 打印测试结果：
# for e in data.train: print(e,nn0.predictor(e))

def test(data, hidden_widths = [5], epochs=100,
         optimizers = [Linear_complete_layer,
                       Linear_complete_layer_momentum,
                       Linear_complete_layer_RMS_Prop]):
    data.display(0,"Batch\t","\t".join(criterion.__doc__ for criterion in Evaluate.all_criteria))
    for optimizer in optimizers:
        nn = NN(data)
        for width in hidden_widths:
            nn.add_layer(optimizer(nn,width))
            nn.add_layer(ReLU_layer(nn))
        if data.target.ftype == "boolean":
            nn.add_layer(optimizer(nn,1))
        else:
            error(f"Not implemented: {data.output_type}")
        nn.learn(epochs)
```

以下测试在 MNIST 上进行。原始文件来自 http://yann.lecun.com/exdb/mnist/。此代码假定您使用来自 https://pjreddie.com/projects/mnist-in-csv/ 的 csv 文件，并将它们放在目录 .../MNIST/ 中。请注意，这**非常**低效；使用 Keras 或 Pytorch 会更好。有 28 * 28 = 784 个输入单元和 512 个隐藏单元，这使得最低的线性层有 401,408 个参数。因此，当它在 AIPython 中花费数小时时（即使在 Keras 中只花几秒钟），不要感到惊讶。

## 8.4. Dropout

```
423 # 简化版本：（6000个训练实例）
424 # data_mnist = Data_from_file('../MNIST/mnist_train.csv', prob_test=0.9,
    target_index=0, boolean_features=False, target_type="categorical")
425
426 # 完整版本：
427 # data_mnist = Data_from_files('../MNIST/mnist_train.csv',
    '../MNIST/mnist_test.csv', target_index=0, boolean_features=False,
    target_type="categorical")
428
429 # nn_mnist = NN(data_mnist, validation_proportion = 0.02,
    learning_rate=0.001) #验证集 = 1200
430 # nn_mnist.add_layer(Linear_complete_layer_RMS_Prop(nn_mnist,512));
    nn_mnist.add_layer(ReLU_layer(nn_mnist));
    nn_mnist.add_layer(Linear_complete_layer_RMS_Prop(nn_mnist,10))
431 # start_time = time.perf_counter();nn_mnist.learn(epochs=1,
    batch_size=128);end_time = time.perf_counter();print("Time:", end_time
    - start_time, "seconds") #1个epoch
432 # 确定测试误差：
433 # data_mnist.evaluate_dataset(data_mnist.test, nn_mnist.predictor,
    Evaluate.accuracy)
434 # 打印一些随机预测：
435 # for eg in random.sample(data_mnist.test,10):
    print(data_mnist.target(eg),nn_mnist.predictor(eg),nn_mnist.predictor(eg)[data_mnist.target(eg)])
```

**练习 8.1** 在上面*nn3*的定义中，对于以下每种情况，首先假设会发生什么，然后测试你的假设，最后解释你的测试是否证实了你的假设。请在多个数据集上进行测试，并且对每个数据集使用多次运行。

- (a) 在第一个线性层之后，使用sigmoid层还是ReLU层能更好地拟合数据？
- (b) 在第一个线性层之后，使用sigmoid层还是ReLU层更快？
- (c) 如果在第一个线性层之后、第二个线性层之前，同时使用sigmoid层和ReLU层会发生什么？
- (d) 如果在第一个线性层之后、第二个线性层之前，先使用ReLU层再使用sigmoid层会发生什么？
- (e) 如果在第一个线性层之后，既不使用sigmoid层也不使用ReLU层会发生什么？

**练习 8.2** 进行一些

## 第9章 不确定性推理

### 9.1 表示概率模型

概率模型使用与CSP（第4.1.1节，第69页）相同的变量定义。一个变量由一个名称、一个定义域和一个可选的（x,y）位置（用于显示）组成。变量的定义域是一个列表或元组，因为顺序在因子的表示中很重要。

### 9.2 表示因子

**因子**在数学上是一个从变量到数字的函数；即给定其每个变量的值，它返回一个数字。因子用于条件概率、下一章中的效用，并且由某些算法（特别是变量消元法）显式构建。
变量赋值，或简称**赋值**，表示为一个`{变量 : 值}`字典。当所有变量都被赋值时，可以对因子进行求值。方法`get_value`对一个赋值求因子的值。赋值可以包含不在因子中的额外变量。每个子类都需要定义此方法。

```
probFactors.py — 图形模型的因子
11 from display import Displayable
12 import math
13 
14 class Factor(Displayable):
15     nextid=0 # 每个因子都有一个唯一的标识符；用于打印
16 
17     def __init__(self, variables, name=None):
18         self.variables = variables # 变量列表
19         if name:
20             self.name = name
21         else:
22             self.name = f"f{Factor.nextid}"
23             Factor.nextid += 1
24 
25     def can_evaluate(self,assignment):
26         """当因子可以在赋值中求值时返回True
27         assignment是一个{变量:值}字典
28         """
29         return all(v in assignment for v in self.variables)
30 
31     def get_value(self,assignment):
32         """给定变量的赋值，返回因子的值。
33         每个子类都需要定义此方法。
34         """
35         assert self.can_evaluate(assignment)
36         raise NotImplementedError("get_value") # 抽象方法
37 
38     def __str__(self):
39         """返回表示因子摘要的字符串"""
40         return f"{self.name}({','.join(str(var) for var in
41                self.variables)})"
42 
43     def to_table(self, variables=None, given={}):
45         """返回因子的字符串表示。
46         允许任意的变量顺序。
47         variables是因子中的变量列表
48         （可以包含其他变量）"""
49         if variables==None:
50             variables = [v for v in self.variables if v not in given]
51         else: #强制顺序并允许顺序中有额外变量
52             variables = [v for v in variables if v in self.variables and v
53                         not in given]
54         head = "\t".join(str(v) for v in variables)+"\t"+self.name
55         return head+"\n"+self.ass_to_str(variables, given, variables)
56 
57     def ass_to_str(self, vars, asst, allvars):
58         #print(f"ass_to_str({vars}, {asst}, {allvars})")
59         if vars:
60             return "\n".join(self.ass_to_str(vars[1:], {**asst,
61                             vars[0]:val}, allvars)
62                            for val in vars[0].domain)
63         else:
64             val = self.get_value(asst)
65             val_st = "{:.6f}".format(val) if isinstance(val,float) else
66                 str(val)
67             return ("\t".join(str(asst[var]) for var in allvars)
68                     + "\t"+val_st)
69 
70     __repr__ = __str__
```

方法`__str__`返回一个简短的定义（如“f7(X,Y,Z)”）。方法`to_table`返回一个表格的字符串表示，显示所有变量赋值及其对应的值。

### 9.3 条件概率分布

条件概率分布（CPD）是一种表示条件概率的因子类型。表示$P(X \mid Y_1 \dots Y_k)$的CPD是一种因子类型，给定X和每个$Y_i$的值，它返回一个数字。

```
67 class CPD(Factor):
68     def __init__(self, child, parents):
69         """表示P(变量 | 父节点)
70         """
71         self.parents = parents
72         self.child = child
73         Factor.__init__(self, parents+[child], name=f"Probability")
74 
75     def __str__(self):
76         """用于跟踪的因子简短描述"""
77         if self.parents:
78             return f"P({self.child}|{','.join(str(p) for p in
79                     self.parents)})"
80         else:
81             return f"P({self.child})"
82 
83     __repr__ = __str__
```

常量CPD没有父节点，当变量具有指定值时概率为1，当变量具有不同值时概率为0。

```
84 class ConstantCPD(CPD):
85     def __init__(self, variable, value):
86         CPD.__init__(self, variable, [])
87         self.value = value
88     def get_value(self, assignment):
89         return 1 if self.value==assignment[self.child] else 0
```

### 9.3.1 逻辑回归

逻辑回归CPD用于布尔变量X，表示$P(X=True \mid Y_1 \dots Y_k)$，使用$k+1$个实数值权重，因此

$P(X=True \mid Y_1 \dots Y_k) = sigmoid(w_0 + \sum_i w_i Y_i)$

其中对于布尔变量$Y_i$，True表示为1，False表示为0。

```
from learnLinear import sigmoid, logit

class LogisticRegression(CPD):
    def __init__(self, child, parents, weights):
        """条件概率的逻辑回归表示。
        child是正在定义其CPD的布尔（或0/1）变量
        parents是父节点列表
        weights是参数列表，其中weights[i+1]是
            parents[i]的权重
        """
        assert len(weights) == 1+len(parents)
        CPD.__init__(self, child, parents)
        self.weights = weights

    def get_value(self,assignment):
        assert self.can_evaluate(assignment)
        prob = sigmoid(self.weights[0]
                       + sum(self.weights[i+1]*assignment[self.parents[i]]
                             for i in range(len(self.parents))))
        if assignment[self.child]: #子节点为真
            return prob
        else:
            return (1-prob)
```

### 9.3.2 Noisy-or

**Noisy-or**用于布尔变量$X$，其布尔父节点为$Y_1 \dots Y_k$，由$k + 1$个参数$p_0, p_1, \dots, p_k$参数化，其中每个$0 \le p_i \le 1$。其语义定义为存在$k + 1$个隐藏变量$Z_0, Z_1 \dots Z_k$，其中$P(Z_0) = p_0$，对于$i \ge 1$，$P(Z_i \mid Y_i) = p_i$，并且$X$为真当且仅当$Z_0 \lor Z_1 \lor \dots \lor Z_k$（其中$\lor$表示“或”）。因此，如果所有$Z_i$都为假，则$X$为假。直观地说，$Z_0$是所有$Y_i$为假时$X$为真的概率，每个$Z_i$是$Y_i$使$X$为真的一个有噪声（概率性）的度量，而$X$只需要其中一个为真即可。

```
class NoisyOR(CPD):
    def __init__(self, child, parents, weights):
        """条件概率的有噪声表示。
        variable是正在定义其CPD的布尔（或0/1）子变量
        parents是布尔（或0/1）父节点列表
        weights是参数列表，其中weights[i+1]是
            parents[i]的权重
        """
        assert len(weights) == 1+len(parents)
```python
122 |     CPD.__init__(self, child, parents, )
123 |     self.weights = weights
124 |
125 | def get_value(self,assignment):
126 |     assert self.can_evaluate(assignment)
127 |     probfalse = (1-self.weights[0])*math.prod(1-self.weights[i+1]
128 |                                        for i in
129 |                                        range(len(self.parents))
130 |                                        if
131 |                                        assignment[self.parents[i]])
132 |     if assignment[self.child]:
133 |         return 1-probfalse
134 |     else:
135 |         return probfalse

## 9.3.3 表格因子与概率

一个**表格因子**是一个将变量的每种赋值分开表示的因子。它由一个Python数组（或Python字典）表示。如果变量是 $V_1, V_2, \dots, V_k$，那么 $f(V_1 = v_1, V_2 = v_1, \dots, V_k = v_k)$ 的值存储在 $f[v_1][v_2] \dots [v_k]$ 中。

如果 $V_i$ 的定义域是 $[0, \dots, n_i - 1]$，这可以表示为一个数组。否则，我们可以使用字典。Python的优点在于，它不关心使用的是数组还是字典，**除了在枚举值的时候**；枚举一个字典会得到键（变量），而枚举一个数组会得到值。所以我们必须小心不要这样做。

```python
# probFactors.py — (续)
135 | class TabFactor(Factor):
136 |
137 |     def __init__(self, variables, values, name=None):
138 |         Factor.__init__(self, variables, name=name)
139 |         self.values = values
140 |
141 |     def get_value(self, assignment):
142 |         return self.get_val_rec(self.values, self.variables, assignment)
143 |
144 |     def get_val_rec(self, value, variables, assignment):
145 |         if variables == []:
146 |             return value
147 |         else:
148 |             return self.get_val_rec(value[assignment[variables[0]]],
149 |                                    variables[1:],assignment)
```

*概率*是一个通过枚举所有值来表示条件概率的因子。

```python
# probFactors.py — (续)
151 | class Prob(CPD,TabFactor):
152 |     """一个由条件概率表定义的因子"""
153 |     def __init__(self, var, pars, cpt, name=None):
154 |         """从条件概率表cpt创建一个因子
155 |         cpt的值被假定为对应于顺序 par+[var]
156 |         """
157 |         TabFactor.__init__(self, pars+[var], cpt, name)
158 |         self.child = var
159 |         self.parents = pars
```

## 9.3.4 因子的决策树表示

条件概率的决策树表示要么是：

- IFeq(var, val, true_cond, false_cond)，其中 true_cond 和 false_cond 是决策树。如果变量 var 在赋值中具有值 val，则使用 true_cond；如果 var 具有不同的值，则使用 false_cond。
- 子变量上的一个分布

请注意，并非所有父变量都需要被赋值才能评估决策树；你只需要沿着树向下找到给出分布的分支。

```python
class ProbDT(CPD):
    def __init__(self, child, parents, dt):
        CPD.__init__(self, child, parents)
        self.dt = dt

    def get_value(self, assignment):
        return self.dt.get_value(assignment, self.child)

    def can_evaluate(self, assignment):
        return self.child in assignment and self.dt.can_evaluate(assignment)
```

决策树由条件组成；这里是值与变量的相等性：

```python
class IFeq:
    def __init__(self, var, val, true_cond, false_cond):
        self.var = var
        self.val = val
        self.true_cond = true_cond
        self.false_cond = false_cond

    def get_value(self, assignment, child):
        if assignment[self.var] == self.val:
            return self.true_cond.get_value(assignment, child)
        else:
            return self.false_cond.get_value(assignment,child)

    def can_evaluate(self, assignment):
        if self.var not in assignment:
            return False
        elif assignment[self.var] == self.val:
            return self.true_cond.can_evaluate(assignment)
        else:
            return self.false_cond.can_evaluate(assignment)
```

叶子节点是子变量上的分布。

```python
# probFactors.py — (续)
class Dist:
    def __init__(self, dist):
        """Dist是一个由当前子变量的值索引的数组或字典"""
        self.dist = dist

    def get_value(self, assignment, child):
        return self.dist[assignment[child]]

    def can_evaluate(self, assignment):
        return True
```

下图展示了Poole和Mackworth [2023] 示例9.18的决策树表示。当动作是外出时，概率是雨的函数；否则，它是杯子是否满的函数。

```python
# probFactors.py — (续)
##### 示例9.18的决策树表示，来自AIFCA 3e
from variable import Variable

boolean = [False, True]

action = Variable('Action', ['go_out', 'get_coffee'], position=(0.5,0.8))
rain = Variable('Rain', boolean, position=(0.2,0.8))
full = Variable('Cup Full', boolean, position=(0.8,0.8))

wet = Variable('Wet', boolean, position=(0.5,0.2))
p_wet = ProbDT(wet,[action,rain,full],
               IFeq(action, 'go_out',
                   IFeq(rain, True, Dist([0.2,0.8]),
                       Dist([0.9,0.1]))),
                   IFeq(full, True, Dist([0.4,0.6]),
                       Dist([0.7,0.3]))))
# 参见 probRC 中的 wetBN，它将此示例扩展为一个完整的网络
```

## 9.4 图模型

一个图模型由一组变量和一组因子组成。一个信念网络是一个图模型，其中所有因子都表示条件概率。有一些操作（例如剪枝变量）适用于信念网络，但不适用于更通用的模型。目前，我们将它们视为相同。

```python
from display import Displayable
from probFactors import CPD
import matplotlib.pyplot as plt

class GraphicalModel(Displayable):
    """图模型的类。
    一个图模型由一个标题、一组变量和一组因子组成。
    
    vars 是一组变量
    factors 是一组因子
    """
    def __init__(self, title, variables=None, factors=None):
        self.title = title
        self.variables = variables
        self.factors = factors
```

一个**信念网络**（也称为**贝叶斯网络**）是一个图模型，其中所有因子都是条件概率，并且每个变量都有一个给定其父变量的条件概率。这里只检查第一个条件，并构建一些有用的数据结构。

```python
class BeliefNetwork(GraphicalModel):
    """信念网络的类。"""
    
    def __init__(self, title, variables, factors):
        """vars 是一组变量
        factors 是一组因子。所有因子都是CPD的实例（例如，Prob）。
        """
        GraphicalModel.__init__(self, title, variables, factors)
        assert all(isinstance(f,CPD) for f in factors), factors
        self.var2cpt = {f.child:f for f in factors}
        self.var2parents = {f.child:f.parents for f in factors}
        self.children = {n:[] for n in self.variables}
        for v in self.var2parents:
            for par in self.var2parents[v]:
                self.children[par].append(v)
        self.topological_sort_saved = None
```

以下代码创建节点的拓扑排序，其中节点的父节点在最终顺序中位于该节点之前。这基于Kahn在1962年提出的算法。

```python
    def topological_sort(self):
        """创建变量的拓扑排序，使得节点的父节点在节点之前。
        """
        if self.topological_sort_saved:
            return self.topological_sort_saved
        next_vars = {n for n in self.var2parents if not self.var2parents[n]
        }
        self.display(3,'topological_sort: next_vars',next_vars)
        top_order=[]
        while next_vars:
            var = next_vars.pop()
            self.display(3,'select variable',var)
            top_order.append(var)
            next_vars |= {ch for ch in self.children[var]
                           if all(p in top_order for p in
                                  self.var2parents[ch])}
            self.display(3,'var_with_no_parents_left',next_vars)
        self.display(3,"top_order",top_order)
        assert set(top_order)==set(self.var2parents),(top_order,self.var2parents)
        self.topologicalsort_saved=top_order
        return top_order
```

### 9.4.1 显示信念网络

**show** 方法使用matplotlib来显示信念网络的图形结构。

```python
    def show(self, fontsize=10, facecolor='orange'):
        plt.ion()  # 交互模式
        ax = plt.figure().gca()
        ax.set_axis_off()
        plt.title(self.title, fontsize=fontsize)
        bbox = dict(boxstyle="round4,pad=1.0,rounding_size=0.5",facecolor=facecolor)
        for var in self.variables: #reversed(self.topological_sort()):
            for par in self.var2parents[var]:
                ax.annotate(var.name, par.position, xytext=var.position,
                            arrowprops={'arrowstyle':'<-'},bbox=bbox,
                            ha='center', va='center',
                            fontsize=fontsize)
```

## 4-chain

![](img/4876dd46faf0697561fe235299a6bed6_209_0.png)

图 9.1：bn_4ch.show()

```python
for var in self.variables:
    x,y = var.position
    plt.text(x,y,var.name,bbox=bbox,ha='center', va='center', fontsize=fontsize)
```

## 9.4.2 示例信念网络

### 一个由4个变量构成的链

第一个示例信念网络是一个简单的链 $A \longrightarrow B \longrightarrow C \longrightarrow D$，如图9.1所示。请不要修改此部分，因为这是用于测试的示例。

```python
# probExamples.py — 示例信念网络
from variable import Variable
from probFactors import CPD, Prob, LogisticRegression, NoisyOR, ConstantCPD
from probGraphicalModels import BeliefNetwork

#### 用于单元测试的简单示例 ####
boolean = [False, True]
A = Variable("A", boolean, position=(0,0.8))
B = Variable("B", boolean, position=(0.333,0.7))
C = Variable("C", boolean, position=(0.666,0.6))
D = Variable("D", boolean, position=(1,0.5))

f_a = Prob(A,[],[0.4,0.6])
f_b = Prob(B,[A],[[0.9,0.1],[0.2,0.8]])
f_c = Prob(C,[B],[[0.6,0.4],[0.3,0.7]])
f_d = Prob(D,[C],[[0.1,0.9],[0.75,0.25]])

bn_4ch = BeliefNetwork("4-chain", {A,B,C,D}, {f_a,f_b,f_c,f_d})
```

![](img/4876dd46faf0697561fe235299a6bed6_210_0.png)

图 9.2：离开报告信念网络

### 离开报告示例

第二个信念网络 `bn_report` 是 Poole 和 Mackworth [2023] (http://artint.info) 中的示例 9.13。`bn_report.show()` 的输出显示在本文档的图 9.2 中。

```python
# _probExamples.py — (续)
# 信念网络“离开报告”示例（示例 9.13，如图 9.3 所示），出自
# Poole 和 Mackworth 的《人工智能》，2023 http://artint.info
boolean = [False, True]

Alarm = Variable("Alarm", boolean, position=(0.366,0.5))
Fire = Variable("Fire", boolean, position=(0.633,0.75))
Leaving = Variable("Leaving", boolean, position=(0.366,0.25))
Report = Variable("Report", boolean, position=(0.366,0.0))
Smoke = Variable("Smoke", boolean, position=(0.9,0.5))
Tamper = Variable("Tamper", boolean, position=(0.1,0.75))

f_ta = Prob(Tamper,[],[0.98,0.02])
f_fi = Prob(Fire,[],[0.99,0.01])
f_sm = Prob(Smoke,[Fire],[[0.99,0.01],[0.1,0.9]])
f_al = Prob(Alarm,[Fire,Tamper],[[[0.9999, 0.0001], [0.15, 0.85]], [[0.01, 0.99], [0.5, 0.5]]])
f_lv = Prob(Leaving,[Alarm],[[0.999, 0.001], [0.12, 0.88]])
f_re = Prob(Report,[Leaving],[[0.99, 0.01], [0.25, 0.75]])

bn_report = BeliefNetwork("Report-of-leaving",
    {Tamper,Fire,Smoke,Alarm,Leaving,Report},
    {f_ta,f_fi,f_sm,f_al,f_lv,f_re})
```

### 简单诊断示例

![](img/4876dd46faf0697561fe235299a6bed6_211_0.png)

图 9.3：简单诊断示例；simple_diagnosis.show()

这是 Poole 和 Mackworth [2023] 习题 9.1 中的“简单诊断示例”，此处复制为图 9.3。

```python
# 信念网络简单诊断示例（习题 9.3，如图 9.39 所示），出自
# Poole 和 Mackworth 的《人工智能》，2023 http://artint.info

Influenza = Variable("Influenza", boolean, position=(0.4,0.8))
Smokes =    Variable("Smokes", boolean, position=(0.8,0.8))
SoreThroat = Variable("Sore Throat", boolean, position=(0.2,0.5))
HasFever =   Variable("Fever", boolean, position=(0.4,0.5))
Bronchitis = Variable("Bronchitis", boolean, position=(0.6,0.5))
Coughing =   Variable("Coughing", boolean, position=(0.4,0.2))
Wheezing =   Variable("Wheezing", boolean, position=(0.8,0.2))

p_infl = Prob(Influenza,[],[0.95,0.05])
p_smokes = Prob(Smokes,[],[0.8,0.2])
p_sth = Prob(SoreThroat,[Influenza],[[0.999,0.001],[0.7,0.3]])
p_fever = Prob(HasFever,[Influenza],[[0.99,0.05],[0.9,0.1]])
p_bronc = Prob(Bronchitis,[Influenza,Smokes],[[[0.9999, 0.0001], [0.3,
    0.7]], [[0.1, 0.9], [0.01, 0.99]]])
p_cough = Prob(Coughing,[Bronchitis],[[0.93,0.07],[0.2,0.8]])
p_wheeze = Prob(Wheezing,[Bronchitis],[[0.999,0.001],[0.4,0.6]])

simple_diagnosis = BeliefNetwork("Simple Diagnosis",
    {Influenza, Smokes, SoreThroat, HasFever, Bronchitis,
        Coughing, Wheezing},
    {p_infl, p_smokes, p_sth, p_fever, p_bronc, p_cough, p_wheeze})
```

### Pearl 的洒水器示例

![](img/4876dd46faf0697561fe235299a6bed6_212_0.png)

第三个信念网络是 Pearl 的洒水器示例。`bn_sprinkler.show()` 的输出显示在本文档的图 9.4 中。

```python
Season = Variable("Season", ["dry_season","wet_season"],
    position=(0.5,0.9))
Sprinkler = Variable("Sprinkler", ["on","off"], position=(0.9,0.6))
Rained = Variable("Rained", boolean, position=(0.1,0.6))
Grass_wet = Variable("Grass wet", boolean, position=(0.5,0.3))
Grass_shiny = Variable("Grass shiny", boolean, position=(0.1,0))
Shoes_wet = Variable("Shoes wet", boolean, position=(0.9,0))

f_season = Prob(Season,[],{'dry_season':0.5, 'wet_season':0.5})
f_sprinkler = Prob(Sprinkler,[Season],{'dry_season':{'on':0.4,'off':0.6},
                                    'wet_season':{'on':0.01,'off':0.99}})
f_rained = Prob(Rained,[Season],{'dry_season':[0.9,0.1], 'wet_season':
                                 [0.2,0.8]})
f_wet = Prob(Grass_wet,[Sprinkler,Rained], {'on': [[0.1,0.9],[0.01,0.99]],
                                            'off':[[0.99,0.01],[0.3,0.7]]})
f_shiny = Prob(Grass_shiny, [Grass_wet], [[0.95,0.05], [0.3,0.7]])
f_shoes = Prob(Shoes_wet, [Grass_wet], [[0.98,0.02], [0.35,0.65]])

bn_sprinkler = BeliefNetwork("Pearl's Sprinkler Example",
                             {Season, Sprinkler, Rained, Grass_wet, Grass_shiny,
                              Shoes_wet},
                             {f_season, f_sprinkler, f_rained, f_wet, f_shiny,
                              f_shoes})
```

### 二分诊断网络（噪或门）

![](img/4876dd46faf0697561fe235299a6bed6_213_0.png)

图 9.5：一个二分诊断网络

信念网络 `bn_no1` 是一个二分诊断模型，其中疾病是独立的，而症状依赖于疾病，其条件概率分布使用噪或门定义。“二分”意味着它分为两部分；疾病只连接到症状，症状也只连接到疾病。`bn_no1.show()` 的输出显示在本文档的图 9.5 中。

```python
#### 二分诊断网络 ###
Cough = Variable("Cough", boolean, (0.1,0.1))
Fever = Variable("Fever", boolean, (0.5,0.1))
Sneeze = Variable("Sneeze", boolean, (0.9,0.1))
Cold = Variable("Cold",boolean, (0.1,0.9))
Flu = Variable("Flu",boolean, (0.5,0.9))
Covid = Variable("Covid",boolean, (0.9,0.9))

p_cold_no = Prob(Cold,[],[0.9,0.1])
p_flu_no = Prob(Flu,[],[0.95,0.05])
p_covid_no = Prob(Covid,[],[0.99,0.01])

p_cough_no = NoisyOR(Cough, [Cold,Flu,Covid], [0.1, 0.3, 0.2, 0.7])
p_fever_no = NoisyOR(Fever, [ Flu,Covid], [0.01,    0.6, 0.7])
p_sneeze_no = NoisyOR(Sneeze, [Cold,Flu ], [0.05, 0.5, 0.2   ])

bn_no1 = BeliefNetwork("Bipartite Diagnostic Network (noisy-or)",
                       {Cough, Fever, Sneeze, Cold, Flu, Covid},
                       {p_cold_no, p_flu_no, p_covid_no, p_cough_no,
                        p_fever_no, p_sneeze_no})

# 要查看噪或门的条件概率，可以执行：
# print(p_cough_no.to_table())

# 来自“噪或门与逻辑回归对比”框中的示例
# X = Variable("X",boolean)
# w0 = 0.01
# print(NoisyOR(X,[A,B,C,D],[w0, 1-(1-0.05)/(1-w0), 1-(1-0.1)/(1-w0),
#     1-(1-0.2)/(1-w0), 1-(1-0.2)/(1-w0), ]).to_table(given={X:True}))
```

### 使用逻辑回归的二分诊断模型

信念网络 `bn_lr1` 是一个二分诊断模型，其中疾病是独立的，而症状依赖于疾病，其条件概率分布使用逻辑回归定义。它与前一个示例具有相同的图结构（参见图9.5）。当存在零个或一个疾病时，它与前一个示例具有（近似）相同的条件概率。注意，$\text{sigmoid}(-2.2) \approx 0.1$。

```python
p_cold_lr = Prob(Cold,[],[0.9,0.1])
p_flu_lr = Prob(Flu,[],[0.95,0.05])
p_covid_lr = Prob(Covid,[],[0.99,0.01])

p_cough_lr = LogisticRegression(Cough, [Cold,Flu,Covid], [-2.2, 1.67,
    1.26, 3.19])
```

## 9.5 推理方法

每种推理方法都实现了查询方法，该方法根据一组 {变量 : 值} 的观测字典，计算一个变量的后验概率。这些方法是可显示的（Displayable），因为它们实现了当前基于文本的显示方法。

```python
from display import Displayable
from probExamples import bn_4ch, B, D

class InferenceMethod(Displayable):
    """The abstract class of graphical model inference methods"""
    method_name = "unnamed" # each method should have a method name

    def __init__(self,gm=None):
        self.gm = gm

    def query(self, qvar, obs={}):
        """returns a {value:prob} dictionary for the query variable"""
        raise NotImplementedError("InferenceMethod query") # abstract method
```

我们使用 `bn_4ch` 作为测试用例，特别是计算 P(B | D = true)。这需要一个错误阈值，尤其是对于近似方法，默认阈值可能过于精确。

```python
def testIM(self, threshold=0.0000000001):
    solver = self(bn_4ch)
    res = solver.query(B, {D:True})
    correct_answer = 0.429632380245
    assert correct_answer-threshold < res[True] < \
        correct_answer+threshold, \
        f"value {res[True]} not in desired range for \
        {self.method_name}"
    print(f"Unit test passed for {self.method_name}.")
```

## 9.5.1 显示后验分布

`show_post` 方法绘制所有变量的后验分布。图 9.6 展示了在加载 `probRC.py`（见下文）后运行 `bn_reportRC.show_post({Report:True})` 的结果。

```python
def show_post(self, obs={}, num_format="{:.3f}", fontsize=10,
    facecolor='orange'):
    """draws the graphical model conditioned on observations obs
    num_format is number format (allows for more or less precision)
    fontsize gives size of the text
    facecolor gives the color of the nodes
    """
    plt.ion()  # interactive
    ax = plt.figure().gca()
    ax.set_axis_off()
    plt.title(self.gm.title+" observed: "+str(obs), fontsize=fontsize)
    bbox = dict(boxstyle="round4,pad=1.0,roundning_size=0.5",
            facecolor=facecolor)
    vartext = {} # variable:text dictionary
    for var in self.gm.variables: #reversed(self.gm.topological_sort()):
        if var in obs:
            text = var.name + "=" + str(obs[var])
        else:
            distn = self.query(var, obs=obs)
            text = var.name + "\n" + "\n".join(str(d)+":\n"+num_format.format(v) for (d,v) in distn.items())
        vartext[var] = text
    # Draw arcs
    for par in self.gm.var2parents[var]:
        ax.annotate(text, par.position, xytext=var.position,
                arrowprops={'arrowstyle':'<-'},bbox=bbox,
                ha='center', va='center',
                fontsize=fontsize)
    for var in self.gm.variables:
        x,y = var.position
```

## 9.6 朴素搜索

一个 `ProbSearch` 对象的实例接收一个概率图模型。其查询方法使用朴素搜索，根据其他变量的观测值来计算查询变量的概率。参见 Poole 和 Mackworth [2023] 的图 9.9。

```python
import math
from probGraphicalModels import GraphicalModel, InferenceMethod
from probFactors import Factor

class ProbSearch(InferenceMethod):
    """The class that queries graphical models using recursive conditioning
    
    gm is graphical model to query
    """
    method_name = "naive search"

    def __init__(self,gm=None):
        InferenceMethod.__init__(self, gm)

    def query(self, qvar, obs={}, split_order=None):
        """computes P(qvar | obs) where
        qvar is the query variable
        obs is a variable:value dictionary
        split_order is a list of the non-observed non-query variables in gm
        """
        if qvar in obs:
            return {val:(1 if val == obs[qvar] else 0)
                    for val in qvar.domain}
        else:
            if split_order == None:
                split_order = [v for v in self.gm.variables
                                if (v not in obs) and v != qvar]
            unnorm = [self.prob_search({qvar:val}|obs, self.gm.factors,
                                    split_order)
                     for val in qvar.domain]
            p_obs = sum(unnorm)
            return {val:pr/p_obs for val,pr in zip(qvar.domain, unnorm)}
```

以下是基于朴素搜索的算法。它在变量数量上呈指数复杂度，因此不太实用。然而，它很简单，在了解子类中使用的更复杂算法之前很有用。

```python
# probRC.py — (continued)
def prob_search(self, context, factors, split_order):
    """simple search algorithm
    context: a variable:value dictionary
    factors: a set of factors
    split_order: list of variables not assigned in context
    returns sum over variable assignments to variables in split order
        of product of factors"""
    self.display(2,"calling prob_search,",(context,factors,split_order))
    if not factors:
        return 1
    elif to_eval := {fac for fac in factors
                     if fac.can_evaluate(context)}:
        # evaluate factors when all variables are assigned
        self.display(3,"prob_search evaluating factors",to_eval)
        val = math.prod(fac.get_value(context) for fac in to_eval)
        return val * self.prob_search(context, factors-to_eval,
                                     split_order)
    else:
        total = 0
        var = split_order[0]
        self.display(3, "prob_search branching on", var)
        for val in var.domain:
            total += self.prob_search({var:val}|context, factors,
                                     split_order[1:])
        self.display(3, "prob_search branching on", var, "returning",
                     total)
        return total
```

## 9.7 递归条件判断

**递归条件判断**算法在朴素搜索的基础上增加了遗忘、缓存和识别断开分量的功能。我们通过添加缓存并重新定义递归搜索算法来实现这一点。它继承了查询方法。参见 Poole 和 Mackworth [2023] 的图 9.12。

```python
# probRC.py — (continued)
class ProbRC(ProbSearch):
    method_name = "recursive conditioning"

    def __init__(self, gm=None):
        self.cache = {(frozenset(), frozenset()): 1}
        ProbSearch.__init__(self, gm)

    def prob_search(self, context, factors, split_order):
        """ returns \sum_{split_order} \prod_{factors} given assignment in context
        context is a variable:value dictionary
        factors is a set of factors
        split_order: list of variables in factors that are not in context
        """
        self.display(3, "calling rc,", (context, factors))
        ce = (frozenset(context.items()), frozenset(factors)) # key for the
        if ce in self.cache:
            self.display(3, "rc cache lookup", (context, factors))
            return self.cache[ce]
        # if not factors: #no factors; not needed with forgetting and caching
        #     return 1
        elif vars_not_in_factors := {var for var in context
                                     if not any(var in fac.variables
                                                for fac in factors)}:
            # forget variables not in any factor
            self.display(3, "rc forgetting variables", vars_not_in_factors)
            return self.prob_search({key: val for (key, val) in
                                     context.items()
                                     if key not in vars_not_in_factors},
                                    factors, split_order)
        elif to_eval := {fac for fac in factors
                         if fac.can_evaluate(context)}:
            # evaluate factors when all variables are assigned
            self.display(3, "rc evaluating factors", to_eval)
            val = math.prod(fac.get_value(context) for fac in to_eval)
            if val == 0:
```

## 9.7. 递归条件化

```
102         return 0
103     else:
104         return val * self.prob_search(context,
105                                     {fac for fac in factors
106                                      if fac not in to_eval},
107                                     split_order)
108     elif len(comp := connected_components(context, factors,
109                                          split_order)) > 1:
110         # there are disconnected components
111         self.display(3,"splitting into connected components",comp,"in
112                         context",context)
113         return(math.prod(self.prob_search(context,f,eo) for (f,eo) in
114                          comp))
115     else:
116         assert split_order, "split_order should not be empty to get
117                             here"
118         total = 0
119         var = split_order[0]
120         self.display(3, "rc branching on", var)
121         for val in var.domain:
122             total += self.prob_search({var:val}|context, factors,
123                                      split_order[1:])
124         self.cache[ce] = total
125         self.display(2, "rc branching on", var,"returning", total)
126         return total
```

`connected_components` 返回一个连通分量的列表，其中每个连通分量是一组因子和一组变量，连接这些变量及涉及它们的因子的图是连通的。连通分量是一次构建一个；有一个当前的连通分量。在任何时候，`factors` 被划分为三个不相交的集合：

- `component_factors`：包含当前连通分量中的因子，其中所有共享变量的因子都已经在分量中
- `factors_to_check`：包含当前连通分量中的因子，其中可能有一些共享变量的因子不在分量中；这些需要检查
- `other_factors`：不在（尚未在）连通分量中的其他因子

```
123 def connected_components(context, factors, split_order):
124     """returns a list of (f,e) where f is a subset of factors and e is a
125         subset of split_order
126         such that each element shares the same variables that are disjoint from
127         other elements.
128     """
129     other_factors = set(factors) #copies factors
130     factors_to_check = {other_factors.pop()} # factors in connected
131         component still to be checked
132     component_factors = set() # factors in first connected component
133         already checked
134     component_variables = set() # variables in first connected component
135     while factors_to_check:
136         next_fac = factors_to_check.pop()
137         component_factors.add(next_fac)
138         new_vars = set(next_fac.variables) - component_variables -
139             context.keys()
140         component_variables |= new_vars
141         for var in new_vars:
142             factors_to_check |= {f for f in other_factors
143                         if var in f.variables}
144             other_factors -= factors_to_check # set difference
145     if other_factors:
146         return ( [(component_factors,[e for e in split_order
147                             if e in component_variables])]
148             + connected_components(context, other_factors,
149                             [e for e in split_order
150                             if e not in component_variables)] )
151     else:
152         return [(component_factors, split_order)]
```

测试：

```
python
149 from prob_examples import bn_4ch, A,B,C,D,f_a,f_b,f_c,f_d
150 bn_4chv = ProbRC(bn_4ch)
151 ## bn_4chv.query(A,{})
152 ## bn_4chv.query(D,{})
153 ## InferenceMethod.max_display_level = 3 # show more detail in displaying
154 ## InferenceMethod.max_display_level = 1 # show less detail in displaying
155 ## bn_4chv.query(A,{D:True},[C,B])
156 ## bn_4chv.query(B,{A:True,D:False})
157
158 from prob_examples import bn_report,Alarm,Fire,Leaving,Report,Smoke,Tamper
159 bn_reportRC = ProbRC(bn_report) # answers queries using recursive conditioning
160 ## bn_reportRC.query(Tamper,{})
161 ## InferenceMethod.max_display_level = 0 # show no detail in displaying
162 ## bn_reportRC.query(Leaving,{})
163 ## bn_reportRC.query(Tamper,{},
164     split_order=[Smoke,Fire,Alarm,Leaving,Report])
165 ## bn_reportRC.query(Tamper,{Report:True})
166 ## bn_reportRC.query(Tamper,{Report:True,Smoke:False})
167
168 ## To display resulting posteriors try:
169 # bn_reportRC.show_post({})
170 # bn_reportRC.show_post({Smoke:False})
171 # bn_reportRC.show_post({Report:True})
```

```
python
# bn_reportRC.show_post({Report:True, Smoke:False})
# bn_reportRC.query(Tamper,{Report:True},
#   split_order=[Smoke,Fire,Alarm,Leaving])
# bn_reportRC.query(Smoke,{Report:True},
#   split_order=[Tamper,Fire,Alarm,Leaving])
# from prob_examples import bn_sprinkler, Season, Sprinkler, Rained,
#   Grass_wet, Grass_shiny, Shoes_wet
# bn_sprinklerv = ProbRC(bn_sprinkler)
# bn_sprinklerv.query(Shoes_wet,{})
# bn_sprinklerv.query(Shoes_wet,{Rained:True})
# bn_sprinklerv.query(Shoes_wet,{Grass_shiny:True})
# bn_sprinklerv.query(Shoes_wet,{Grass_shiny:False,Rained:True})
# from prob_examples import bn_no1, bn_lr1, Cough, Fever, Sneeze, Cold, Flu,
#   Covid
# bn_no1v = ProbRC(bn_no1)
# bn_lr1v = ProbRC(bn_lr1)
# bn_no1v.query(Flu, {Fever:1, Sneeze:1})
# bn_lr1v.query(Flu, {Fever:1, Sneeze:1})
# bn_lr1v.query(Cough,{})
# bn_lr1v.query(Cold,{Cough:1,Sneeze:0,Fever:1})
# bn_lr1v.query(Flu,{Cough:0,Sneeze:1,Fever:1})
# bn_lr1v.query(Covid,{Cough:1,Sneeze:0,Fever:1})
# bn_lr1v.query(Covid,{Cough:1,Sneeze:0,Fever:1,Flu:0})
# bn_lr1v.query(Covid,{Cough:1,Sneeze:0,Fever:1,Flu:1})
# if __name__ == "__main__":
#   InferenceMethod.testIM(ProbSearch)
#   InferenceMethod.testIM(ProbRC)
```

以下示例使用了第9.3.4节（第207页）的决策树表示。对于下面注释掉的查询，递归条件化是否在变量 `full` 上进行拆分？可以采取什么措施来保证它不会？

```
python
probRC.py — (continued)
from prob_factors import Prob, action, rain, full, wet, p_wet
from prob_graphical_models import BeliefNetwork
p_action = Prob(action,[],{'go_out':0.3, 'get_coffee':0.7})
p_rain = Prob(rain,[],[0.4,0.6])
p_full = Prob(full,[],[0.1,0.9])
wetBN = BeliefNetwork("Wet (decision tree CPD)", {action, rain, full, wet},
{p_action, p_rain, p_full, p_wet})
wetRC = ProbRC(wetBN)
# wetRC.query(wet, {action:'go_out', rain:True})
# wetRC.show_post({action:'go_out', rain:True})
# wetRC.show_post({action:'go_out', wet:True})
```

## 9.8. 变量消除

一个 *VE* 对象的实例接受一个图模型。查询方法使用变量消除来计算给定某些其他变量的观测值下，一个变量的概率。

```
from prob_factors import Factor, FactorObserved, FactorSum, factor_times
from prob_graphical_models import GraphicalModel, InferenceMethod

class VE(InferenceMethod):
    """The class that queries Graphical Models using variable elimination.

    gm is graphical model to query
    """
    method_name = "variable elimination"

    def __init__(self,gm=None):
        InferenceMethod.__init__(self, gm)

    def query(self,var,obs={},elim_order=None):
        """computes P(var|obs) where
        var is a variable
        obs is a {variable:value} dictionary"""
        if var in obs:
            return {var:1 if val == obs[var] else 0 for val in var.domain}
        else:
            if elim_order == None:
                elim_order = self.gm.variables
            projFactors = [self.project_observations(fact,obs)
                           for fact in self.gm.factors]
            for v in elim_order:
                if v != var and v not in obs:
                    projFactors = self.eliminate_var(projFactors,v)
            unnorm = factor_times(var,projFactors)
            p_obs=sum(unnorm)
            self.display(1,"Unnormalized probs:",unnorm,"Prob obs:",p_obs)
            return {val:pr/p_obs for val,pr in zip(var.domain, unnorm)}
```

一个 *FactorObserved* 是在另一个因子上进行某些观测后得到的因子。我们不会将值存储在列表中；我们只是在需要时查找它们。观测可以包含不在列表中的变量，但应与因子中的变量有某些交集。

```
class FactorObserved(Factor):
    def __init__(self,factor,obs):
        Factor.__init__(self, [v for v in factor.variables if v not in obs])
        self.observed = obs
        self.orig_factor = factor
```

## 9.8. 变量消除

```python
def get_value(self, assignment):
    return self.orig_factor.get_value(assignment | self.observed)
```

一个 *因子和 (FactorSum)* 是通过对其他因子的乘积求和（消除一个变量）后得到的因子。即，它构建了以下表达式的表示：

$$\sum_{var} \prod_{f \in factors} f.$$

我们以惰性方式将值存储在列表中：如果已经计算过，则使用存储的值；如果尚未计算，则可以进行计算并存储。

```python
class FactorSum(Factor):
    def __init__(self, var, factors):
        self.var_summed_out = var
        self.factors = factors
        vars = list({v for fac in factors
                     for v in fac.variables if v is not var})
        #for fac in factors:
        #    for v in fac.variables:
        #        if v is not var and v not in vars:
        #            vars.append(v)
        Factor.__init__(self, vars)
        self.values = {}

    def get_value(self, assignment):
        """惰性实现：若未保存，则计算并返回保存的值"""
        asst = frozenset(assignment.items())
        if asst in self.values:
            return self.values[asst]
        else:
            total = 0
            new_asst = assignment.copy()
            for val in self.var_summed_out.domain:
                new_asst[self.var_summed_out] = val
                total += math.prod(fac.get_value(new_asst) for fac in
                                   self.factors)
            self.values[asst] = total
            return total
```

方法 *因子相乘 (factor_times)* 对一组因子进行相乘，这些因子都是关于同一个变量（或没有变量）的因子。这是变量消除中归一化前的最后一步。它返回一个数组，给出*变量*每个值的乘积。

```python
def factor_times(variable, factors):
    """当因子仅为关于 variable 的因子（或无变量因子）时"""
    prods = []
    facs = [f for f in factors if variable in f.variables]
    for val in variable.domain:
        ast = {variable: val}
        prods.append(math.prod(f.get_value(ast) for f in facs))
    return prods
```

要将观测投影到因子上，对于因子中每个被观测的变量，我们构建一个新因子，即该因子投影到该变量上的结果。*Factor_observed* 创建一个新因子，其结果是为单个变量赋值。

```python
def project_observations(self, factor, obs):
    """返回观测 obs 后得到的因子。
    obs 是一个 {变量:值} 对的字典。
    """
    if any((var in obs) for var in factor.variables):
        # 因子中的某个变量被观测
        return FactorObserved(factor, obs)
    else:
        return factor
```

```python
def eliminate_var(self, factors, var):
    """从因子列表中消除变量 var。
    返回一个新的因子集合，其中 var 已被求和消除。
    """
    self.display(2, "正在消除 ", str(var))
    contains_var = []
    not_contains_var = []
    for fac in factors:
        if var in fac.variables:
            contains_var.append(fac)
        else:
            not_contains_var.append(fac)
    if contains_var == []:
        return factors
    else:
        newFactor = FactorSum(var, contains_var)
        self.display(2, "相乘：", [str(f) for f in contains_var])
        self.display(2, "创建因子：", newFactor)
        self.display(3, newFactor.to_table()) # 因子的详细信息
        not_contains_var.append(newFactor)
        return not_contains_var
```

```python
from probExamples import bn_4ch, A, B, C, D
bn_4chv = VE(bn_4ch)
## bn_4chv.query(A, {})
## bn_4chv.query(D, {})
## InferenceMethod.max_display_level = 3 # 显示更多详细信息
## InferenceMethod.max_display_level = 1 # 显示较少详细信息
## bn_4chv.query(A, {D:True})
## bn_4chv.query(B, {A:True, D:False})
```

```python
from probExamples import bn_report, Alarm, Fire, Leaving, Report, Smoke, Tamper
bn_reportv = VE(bn_report) # 使用变量消除回答查询
## bn_reportv.query(Tamper, {})
## InferenceMethod.max_display_level = 0 # 显示无详细信息
## bn_reportv.query(Leaving, {})
## bn_reportv.query(Tamper, {}, elim_order=[Smoke, Report, Leaving, Alarm, Fire])
## bn_reportv.query(Tamper, {Report:True})
## bn_reportv.query(Tamper, {Report:True, Smoke:False})
```

```python
from probExamples import bn_sprinkler, Season, Sprinkler, Rained,
       Grass_wet, Grass_shiny, Shoes_wet
bn_sprinklerv = VE(bn_sprinkler)
## bn_sprinklerv.query(Shoes_wet, {})
## bn_sprinklerv.query(Shoes_wet, {Rained:True})
## bn_sprinklerv.query(Shoes_wet, {Grass_shiny:True})
## bn_sprinklerv.query(Shoes_wet, {Grass_shiny:False, Rained:True})
```

```python
from probExamples import bn_lr1, Cough, Fever, Sneeze, Cold, Flu, Covid
vediag = VE(bn_lr1)
## vediag.query(Cough, {})
## vediag.query(Cold, {Cough:1, Sneeze:0, Fever:1})
## vediag.query(Flu, {Cough:0, Sneeze:1, Fever:1})
## vediag.query(Covid, {Cough:1, Sneeze:0, Fever:1})
## vediag.query(Covid, {Cough:1, Sneeze:0, Fever:1, Flu:0})
## vediag.query(Covid, {Cough:1, Sneeze:0, Fever:1, Flu:1})
```

```python
if __name__ == "__main__":
   InferenceMethod.testIM(VE)
```

## 9.9 随机模拟

### 9.9.1 从离散分布中采样

方法 `sample_one` 从一个（可能未归一化的）分布中生成单个样本。`dist` 是一个 `{值 : 权重}` 的字典，其中权重 ≥ 0。它返回一个值，其概率与其权重成正比。

```python
import random
from probGraphicalModels import InferenceMethod
def sample_one(dist):
    """从归一化分布 dist 中返回单个样本的索引。"""
    rand = random.random() * sum(dist.values())
    cum = 0  # 累积权重
    for v in dist:
        cum += dist[v]
        if cum > rand:
            return v
```

如果我们想生成多个样本，重复调用 `sample_one` 可能效率不高。如果想生成 *n* 个样本，且分布定义在 *m* 个值上，`sample_one` 的时间复杂度为 *O(mn)*。如果 *m* 和 *n* 的量级相近，我们可以做得更好。

方法 `sample_multiple` 从 `dist` 定义的分布中生成多个样本，其中 `dist` 是一个 `{值 : 权重}` 的字典，其中 *权重* ≥ 0 且权重不全为零。它返回一个长度为 `num_samples` 的值列表，每个样本根据其权重成比例地被选中。

该方法生成所有随机数，对它们进行排序，然后遍历分布一次，保存选中的样本。

```python
def sample_multiple(dist, num_samples):
    """返回使用分布 dist 选出的 num_samples 个值的列表。
    dist 是一个 {值:权重} 字典，无需归一化。
    """
    total = sum(dist.values())
    rands = sorted(random.random() * total for i in range(num_samples))
    result = []
    dist_items = list(dist.items())
    cum = dist_items[0][1] # 累积和
    index = 0
    for r in rands:
        while r > cum:
            index += 1
            cum += dist_items[index][1]
        result.append(dist_items[index][0])
    return result
```

## 练习 9.1

以下 4 种生成 *n* 个样本的方法的时间和空间复杂度是多少，其中 *m* 是 `dist` 的长度：

- (a) 调用 `sample_one` *n* 次
- (b) `sample_multiple`
- (c) 创建累积分布（选择如何表示它），并对每个随机数执行二分搜索以确定与之关联的样本。
- (d) 对每个 *i* ∈ *range(n)*，在范围 [*i/n*, (*i* + 1)/*n*) 内选择一个随机数，其中 *n* 是样本数。使用这些作为选择粒子的随机数。（这会得到随机样本吗？）

对于每种方法，建议在何种情况下它可能是最佳方法。

`test_sampling` 方法可用于从多个样本中生成统计数据。了解变异性如何随样本数量变化很有用。尝试用于少量样本和大量样本。

```python
def test_sampling(dist, num_samples):
    """给定一个分布 dist，抽取 num_samples 个样本并返回生成的计数结果。"""
    result = {v:0 for v in dist}
    for v in sample_multiple(dist, num_samples):
        result[v] += 1
    return result

# 多次尝试以下查询：
# test_sampling({1:1, 2:2, 3:3, 4:4}, 100)
# test_sampling({1:1, 2:2, 3:3, 4:4}, 100000)
```

### 9.9.2 信念网络推理的采样方法

*采样推理方法 (SamplingInferenceMethod)* 是一种*推理方法 (InferenceMethod)*，但其查询方法还接受样本数量和样本顺序（因子的排序）作为参数。最初的方法假设是信念网络（而非无向图模型）。

```python
class SamplingInferenceMethod(InferenceMethod):
    """基于采样的信念网络推理方法的抽象类"""

    def __init__(self, gm=None):
        InferenceMethod.__init__(self, gm)

    def query(self, qvar, obs={}, number_samples=1000, sample_order=None):
        raise NotImplementedError("SamplingInferenceMethod query") # 抽象方法
```

### 9.9.3 拒绝采样

```python
class RejectionSampling(SamplingInferenceMethod):
    """使用拒绝采样查询图模型的类。
    gm 是要查询的信念网络。
    """
    method_name = "拒绝采样"
```

```python
def __init__(self, gm=None):
    SamplingInferenceMethod.__init__(self, gm)

def query(self, qvar, obs={}, number_samples=1000, sample_order=None):
    """计算 P(qvar | obs)，其中
    qvar 是一个变量。
    obs 是一个 {变量:值} 的字典。
    sample_order 是一个变量列表，其中父变量排在子变量之前。
    """
    if sample_order is None:
        sample_order = self.gm.topological_sort()
    self.display(2, *sample_order, sep="\t")
    counts = {val: 0 for val in qvar.domain}
    for i in range(number_samples):
        rejected = False
        sample = {}
        for nvar in sample_order:
            fac = self.gm.var2cpt[nvar]  # 包含 nvar 作为子变量的因子
            val = sample_one({v: fac.get_value({**sample, nvar: v}) for v
                              in nvar.domain})
            self.display(2, val, end="\t")
            if nvar in obs and obs[nvar] != val:
                rejected = True
                self.display(2, "Rejected")
                break
            sample[nvar] = val
        if not rejected:
            counts[sample[qvar]] += 1
            self.display(2, "Accepted")
    tot = sum(counts.values())
    # 除了分布，我们还包括原始计数
    dist = {c: v/tot if tot > 0 else 1/len(qvar.domain) for (c, v) in
            counts.items()}
    dist["raw_counts"] = counts
    return dist
```

### 9.9.4 似然加权

似然加权为每个样本包含一个权重。它不基于观测拒绝样本，而是根据观测的概率成比例地改变样本的权重。这个权重成为了变量本应被拒绝的概率。

```python
class LikelihoodWeighting(SamplingInferenceMethod):
    """使用似然加权查询图模型的类。

    gm 是要查询的信念网络
    """
    method_name = "likelihood weighting"

    def __init__(self, gm=None):
        SamplingInferenceMethod.__init__(self, gm)

    def query(self, qvar, obs={}, number_samples=1000, sample_order=None):
        """计算 P(qvar | obs)，其中
        qvar 是一个变量。
        obs 是一个 {变量:值} 的字典。
        sample_order 是一个因子列表，其中定义父变量的因子排在子变量因子之前。
        """
        if sample_order is None:
            sample_order = self.gm.topological_sort()
        self.display(2, *[v for v in sample_order
                         if v not in obs], sep="\t")
        counts = {val: 0 for val in qvar.domain}
        for i in range(number_samples):
            sample = {}
            weight = 1.0
            for nvar in sample_order:
                fac = self.gm.var2cpt[nvar]
                if nvar in obs:
                    sample[nvar] = obs[nvar]
                    weight *= fac.get_value(sample)
                else:
                    val = sample_one({v: fac.get_value({**sample, nvar: v}) for
                                      v in nvar.domain})
                    self.display(2, val, end="\t")
                    sample[nvar] = val
            counts[sample[qvar]] += weight
            self.display(2, weight)
        tot = sum(counts.values())
        # 除了分布，我们还包括原始计数
        dist = {c: v/tot for (c, v) in counts.items()}
        dist["raw_counts"] = counts
        return dist
```

- **练习 9.2** 修改这个算法，使其使用建议分布进行**重要性采样**。它需要使用一个不同的分布来采样 `sample_one`，然后更新当前样本的权重。为测试，使用一个仅对部分变量指定概率的建议分布（算法在其他情况下使用网络的概率）。

### 9.9.5 粒子滤波

在此实现中，一个粒子是一个 `{变量 : 值}` 的字典。因为向字典添加新值涉及副作用，所以在重采样期间需要复制字典。

## 9. 不确定性推理

```python
# probStochSim.py — (续)
class ParticleFiltering(SamplingInferenceMethod):
    """使用粒子滤波查询图模型的类。
    
    gm 是要查询的信念网络
    """
    method_name = "particle filtering"
    
    def __init__(self, gm=None):
        SamplingInferenceMethod.__init__(self, gm)
    
    def query(self, qvar, obs={}, number_samples=1000, sample_order=None):
        """计算 P(qvar | obs)，其中
        qvar 是一个变量。
        obs 是一个 {变量:值} 的字典。
        sample_order 是一个因子列表，其中定义父变量的因子排在子变量因子之前。
        """
        if sample_order is None:
            sample_order = self.gm.topological_sort()
        self.display(2, *[v for v in sample_order
                         if v not in obs], sep="\t")
        particles = [{} for i in range(number_samples)]
        for nvar in sample_order:
            fac = self.gm.var2cpt[nvar]
            if nvar in obs:
                weights = [fac.get_value({**part, nvar: obs[nvar]})
                           for part in particles]
                particles = [{**p, nvar: obs[nvar]}
                             for p in resample(particles, weights,
                                              number_samples)]
            else:
                for part in particles:
                    part[nvar] = sample_one({v: fac.get_value({**part,
                                                               nvar: v})
                                            for v in nvar.domain})
                    self.display(2, part[nvar], end="\t")
        counts = {val: 0 for val in qvar.domain}
        for part in particles:
            counts[part[qvar]] += 1
        tot = sum(counts.values())
        # 除了分布，我们还包括原始计数
        dist = {c: v/tot for (c, v) in counts.items()}
        dist["raw_counts"] = counts
        return dist
```

##### 重采样

重采样基于 *sample_multiple*，但适用于粒子数组。（旁注：Python 不允许我们直接使用 *sample_multiple*，因为它使用字典，而表示为字典的粒子不能作为字典的键）。

```python
# probStochSim.py — (续)
def resample(particles, weights, num_samples):
    """返回根据权重重采样的 num_samples 个粒子副本。
    particles 是一个粒子列表
    weights 是一个正数列表，长度与 particles 相同
    num_samples 是一个整数
    """
    total = sum(weights)
    rands = sorted(random.random()*total for i in range(num_samples))
    result = []
    cum = weights[0]  # 累积和
    index = 0
    for r in rands:
        while r > cum:
            index += 1
            cum += weights[index]
        result.append(particles[index])
    return result
```

### 9.9.6 示例

```python
# probStochSim.py — (续)
from probExamples import bn_4ch, A, B, C, D
bn_4chr = RejectionSampling(bn_4ch)
bn_4chL = LikelihoodWeighting(bn_4ch)
## InferenceMethod.max_display_level = 2  # 为所有方法提供详细追踪
## bn_4chr.query(A, {})
## bn_4chr.query(C, {})
## bn_4chr.query(A, {C: True})
## bn_4chr.query(B, {A: True, C: False})

from probExamples import bn_report, Alarm, Fire, Leaving, Report, Smoke, Tamper
bn_reportr = RejectionSampling(bn_report)  # 使用拒绝采样回答查询
## bn_reportr.query(Tamper, {})
## bn_reportr.query(Tamper, {})
## bn_reportr.query(Tamper, {Report: True})
## InferenceMethod.max_display_level = 0  # 所有推理方法都不提供详细追踪
## bn_reportr.query(Tamper, {Report: True}, number_samples=100000)
## bn_reportr.query(Tamper, {Report: True, Smoke: False})

## bn_reportr.query(Tamper, {Report: True, Smoke: False}, number_samples=100)
## bn_reportL.query(Tamper, {Report: True, Smoke: False}, number_samples=100)
## bn_reportL.query(Tamper, {Report: True, Smoke: False}, number_samples=100)

from probExamples import bn_sprinkler, Season, Sprinkler
from probExamples import Rained, Grass_wet, Grass_shiny, Shoes_wet
bn_sprinklerr = RejectionSampling(bn_sprinkler)  # 使用拒绝采样回答查询
bn_sprinklerL = LikelihoodWeighting(bn_sprinkler)  # 使用拒绝采样回答查询
bn_sprinklerp = ParticleFiltering(bn_sprinkler)  # 使用粒子滤波回答查询
#bn_sprinklerr.query(Shoes_wet, {Grass_shiny: True, Rained: True})
#bn_sprinklerL.query(Shoes_wet, {Grass_shiny: True, Rained: True})
#bn_sprinklerp.query(Shoes_wet, {Grass_shiny: True, Rained: True})

if __name__ == "__main__":
    InferenceMethod.testIM(RejectionSampling, threshold=0.1)
    InferenceMethod.testIM(LikelihoodWeighting, threshold=0.1)
    InferenceMethod.testIM(ParticleFiltering, threshold=0.1)
```

- **练习 9.3** 这段代码不断重新生成给定其父变量的变量分布。实现以下一项或两项，并将其与原始方法进行比较。让 `cond_dist` 返回一个对应于分布的切片，然后使用切片而不是字典（列表切片不会生成新的数据结构）。让 `cond_dist` 记住它已经计算过的值，并只返回这些值。

### 9.9.7 吉布斯采样

以下实现了**吉布斯采样**，这是一种**马尔可夫链蒙特卡洛（MCMC）** 方法。

```python
import random
from probGraphicalModels import InferenceMethod
from probStochSim import sample_one, SamplingInferenceMethod

class GibbsSampling(SamplingInferenceMethod):
    """使用吉布斯采样查询图模型的类。

    bn 是要查询的图模型（例如，信念网络）
    """
    method_name = "Gibbs sampling"

    def __init__(self, gm=None):
        SamplingInferenceMethod.__init__(self, gm)
        self.gm = gm
```## 9.9. 随机模拟

```python
def query(self, qvar, obs={}, number_samples=1000, burn_in=100,
          sample_order=None):
    """computes P(qvar | obs) where
    qvar is a variable.
    obs is a {variable:value} dictionary.
    sample_order is a list of non-observed variables in order, or
    if sample_order None, an arbitrary ordering is used
    """
    counts = {val:0 for val in qvar.domain}
    if sample_order is not None:
        variables = sample_order
    else:
        variables = [v for v in self.gm.variables if v not in obs]
        random.shuffle(variables)
    var_to_factors = {v:set() for v in self.gm.variables}
    for fac in self.gm.factors:
        for var in fac.variables:
            var_to_factors[var].add(fac)
    sample = {var:random.choice(var.domain) for var in variables}
    self.display(3,"Sample:",sample)
    sample.update(obs)
    for i in range(burn_in + number_samples):
        for var in variables:
            # get unnormalized probability distribution of var given its
            # neighbors
            vardist = {val:1 for val in var.domain}
            for val in var.domain:
                sample[var] = val
                for fac in var_to_factors[var]: # Markov blanket
                    vardist[val] *= fac.get_value(sample)
            sample[var] = sample_one(vardist)
        if i >= burn_in:
            counts[sample[qvar]] +=1
            self.display(3,"     ",sample)
    tot = sum(counts.values())
    # as well as the computed distribution, we also include raw counts
    dist = {c:v/tot for (c,v) in counts.items()}
    dist["raw_counts"] = counts
    self.display(2, f"Gibbs sampling P({qvar}|{obs}) = {dist}")
    return dist
```

```python
#from probExamples import bn_4ch, A,B,C,D
bn_4chg = GibbsSampling(bn_4ch)
## InferenceMethod.max_display_level = 2 # detailed tracing for all
#    inference methods
bn_4chg.query(A,{})
## bn_4chg.query(D,{})
## bn_4chg.query(B,{D:True})
## bn_4chg.query(B,{A:True,C:False})
```

```python
from probExamples import bn_report,Alarm,Fire,Leaving,Report,Smoke,Tamper
bn_reportg = GibbsSampling(bn_report)
## bn_reportg.query(Tamper,{Report:True},number_samples=1000)

if __name__ == "__main__":
    InferenceMethod.testIM(GibbsSampling, threshold=0.1)
```

**练习 9.4** 修改代码，使其能够处理多个查询变量。将查询变量列表作为算法的输入，使其默认值为所有未观测变量的列表。

**练习 9.5** 在此算法中，解释它在哪里计算了给定其马尔可夫毯的变量的概率。除了返回查询变量的样本平均值外，也可以返回给定其马尔可夫毯的查询变量概率的平均估计值。这会收敛到与给定代码相同的结果吗？它的收敛速度是更快、更慢还是相同？

## 9.9.8 绘制随机模拟器的行为

随机模拟运行每次执行都可能给出不同的答案。对于那些在样本数量趋于无穷大时极限答案相同的算法（所有这些算法都是如此），可以通过比较多次运行的准确性来比较算法。像方差这样的汇总统计量可能提供一些信息，但方差适用的假设（即分布近似为高斯分布）对于预测值有界且通常偏斜的情况可能不成立。

绘制多次运行的预测分布更为合适。*plot_stats* 方法绘制特定变量（或对于配分函数）在多次相同算法运行中的预测值。*x* 轴是算法的预测值。*y* 轴是预测值小于或等于 *x* 值的运行次数。因此，这类似于预测值的累积分布，但 *y* 轴是计数。

请注意，对于没有与观测一致的样本的运行（例如拒绝采样可能发生的情况），概率的预测值为 1.0（作为 0/0 的约定）。

变量 *what* 包含查询变量，或者 *what* 是 "prob_ev"，即证据的概率。

```python
import matplotlib.pyplot as plt

def plot_stats(method, qvar, qval, obs, number_runs=1000, **queryargs):
    """Plots a cumulative distribution of the prediction of the model.
    method is a InferenceMethod (that implements appropriate query(..))
    plots P(qvar=qval | obs)
    qvar is the query variable, qval is corresponding value
    obs is the {variable:value} dictionary representing the observations
    number_iterations is the number of runs that are plotted
    **queryargs is the arguments to query (often number_samples for sampling methods)
    """
    plt.ion()
    plt.xlabel("value")
    plt.ylabel("Cumulative Number")
    method.max_display_level, prev_mdl = 0, method.max_display_level #no
            display
    answers = [method.query(qvar,obs,**queryargs)
                for i in range(number_runs)]
    values = [ans[qval] for ans in answers]
    label = f"""{method.method_name}
        P({qvar}={qval}|{','.join(f'{var}={val}'
                for (var,val) in obs.items())}"""
    values.sort()
    plt.plot(values,range(number_runs),label=label)
    plt.legend() #loc="upper left"
    plt.draw()
    method.max_display_level = prev_mdl # restore display level

# Try:
# plot_stats(bn_reportr,Tamper,True,{Report:True,Smoke:True},
#            number_samples=1000, number_runs=1000)
# plot_stats(bn_reportL,Tamper,True,{Report:True,Smoke:True},
#            number_samples=1000, number_runs=1000)
# plot_stats(bn_reportp,Tamper,True,{Report:True,Smoke:True},
#            number_samples=1000, number_runs=1000)
# plot_stats(bn_reportr,Tamper,True,{Report:True,Smoke:True},
#            number_samples=100, number_runs=1000)
# plot_stats(bn_reportL,Tamper,True,{Report:True,Smoke:True},
#            number_samples=100, number_runs=1000)
# plot_stats(bn_reportg,Tamper,True,{Report:True,Smoke:True},
#            number_samples=1000, number_runs=1000)

def plot_mult(methods, example, qvar, qval, obs, number_samples=1000,
              number_runs=1000):
    for method in methods:
        solver = method(example)
        if isinstance(method,SamplingInferenceMethod):
            plot_stats(solver, qvar, qval, obs,
                       number_samples=number_samples, number_runs=number_runs)
        else:
            plot_stats(solver, qvar, qval, obs, number_runs=number_runs)

from probRC import ProbRC
# Try following (but it takes a while..)
methods =
[ProbRC,RejectionSampling,LikelihoodWeighting,ParticleFiltering,GibbsSampling]
#plot_mult(methods,bn_report,Tamper,True,{Report:True,Smoke:False},number_samples=100,
    number_runs=1000)
#
    plot_mult(methods,bn_report,Tamper,True,{Report:False,Smoke:True},number_samples=100,
    number_runs=1000)
#
# Sprinkler Example:
#
    plot_stats(bn_sprinklerr,Shoes_wet,True,{Grass_shiny:True,Rained:True},number_samples=1000)
#
    plot_stats(bn_sprinklerL,Shoes_wet,True,{Grass_shiny:True,Rained:True},number_samples=1000)
```

## 9.10 隐马尔可夫模型

此隐马尔可夫模型的代码独立于图形模型代码，以保持简单。第 9.11 节提供了使用图形模型代码对隐马尔可夫模型以及更一般的动态信念网络进行建模的代码。

此 HMM 代码假设有多个布尔观测变量，这些变量依赖于当前状态，并且在给定状态的情况下彼此独立。

```python
import random
from probStochSim import sample_one, sample_multiple

class HMM(object):
    def __init__(self, states, obsvars, pobs, trans, indist):
        """A hidden Markov model.
        states - set of states
        obsvars - set of observation variables
        pobs - probability of observations, pobs[i][s] is P(Obs_i=True | State=s)
        trans - transition probability - trans[i][j] gives P(State=j | State=i)
        indist - initial distribution - indist[s] is P(State_0 = s)
        """
        self.states = states
        self.obsvars = obsvars
        self.pobs = pobs
        self.trans = trans
        self.indist = indist
```

考虑以下示例。假设你想使用声音在不引人注意的情况下跟踪三角形围栏中的动物。假设你有 3 个麦克风，它们在每个时间步提供不可靠（有噪声的）二进制信息。

## probHMM.py — (续)

```python
29 | # 状态
30 | #       0=中间，1,2,3 是角落
31 | states1 = {'middle', 'c1', 'c2', 'c3'} # 状态
32 | obs1 = {'m1', 'm2', 'm3'} # 麦克风
```

观测模型如下：如果动物在某个角落，该角落的麦克风以概率0.6检测到它，而其他每个麦克风独立检测到它的概率为0.1。如果动物在中间，每个麦克风检测到它的概率为0.4。

## probHMM.py — (续)

```python
34 | # pobs 给出了观测模型：
35 | #pobs[mi][state] 是 P(mi=开启 | state)
36 | closeMic=0.6; farMic=0.1; midMic=0.4
37 | pobs1 = {'m1':{'middle':midMic, 'c1':closeMic, 'c2':farMic, 'c3':farMic},
38 |          'm2':{'middle':midMic, 'c1':farMic, 'c2':closeMic, 'c3':farMic}, # 麦克风 1
39 |         'm3':{'middle':midMic, 'c1':farMic, 'c2':farMic, 'c3':closeMic}} # 麦克风 3
```

转移模型如下：如果动物在某个角落，它以概率0.80留在同一个角落，以概率0.1去到中间，或以各0.05的概率去到其他两个角落之一。如果在中间，它以概率0.7留在中间，否则移动到某个角落，每个角落的概率为0.1。

## probHMM.py — (续)

```python
41 | # trans 指定了动力学
42 | # trans[i] 是从状态 i 转移后的状态分布
43 | # trans[i][j] 给出 P(S=j | S=i)
44 | sm=0.7; mmc=0.1      # 在中间时的转移概率
45 | sc=0.8; mcm=0.1; mcc=0.05 # 在角落时的转移概率
46 | trans1 = {'middle':{'middle':sm, 'c1':mmc, 'c2':mmc, 'c3':mmc}, # 曾经在
47 |              'c1':{'middle':mcm, 'c1':sc, 'c2':mcc, 'c3':mcc}, # 曾经在角落 1
48 |              'c2':{'middle':mcm, 'c1':mcc, 'c2':sc, 'c3':mcc}, # 曾经在角落 2
49 |              'c3':{'middle':mcm, 'c1':mcc, 'c2':mcc, 'c3':sc}} # 曾经在角落 3
```

最初，动物处于四个状态之一，概率相等。

## probHMM.py — (续)

```python
51 | # 初始时，我们对动物状态有一个均匀分布
52 | indist1 = {st:1.0/len(states1) for st in states1}
53 |
54 | hmm1 = HMM(states1, obs1, pobs1, trans1, indist1)
```

## 9.10.1 HMM的精确滤波

一个*HMMVE滤波器*拥有一个当前状态分布，该分布可通过观测或推进到下一时间步进行更新。

```python
from display import Displayable

class HMMVEFilter(Displayable):
    def __init__(self,hmm):
        self.hmm = hmm
        self.state_dist = hmm.indist

    def filter(self, obsseq):
        """使用变量消元法，根据 obsseq 中的观测序列更新并返回状态分布。
            注意，它首先推进时间。
            如果是顺序调用，这是必需的。
            如果初始时不需要这样做，请先进行一次观测。
        """
        for obs in obsseq:
            self.advance()    # 推进时间
            self.observe(obs) # 观测
        return self.state_dist

    def observe(self, obs):
        """根据观测更新状态。
        obs 是每个观测变量值的列表"""
        for i in self.hmm.obsvars:
            self.state_dist = {st:self.state_dist[st]*(self.hmm.pobs[i][st]
                                        if obs[i] else
                                        (1-self.hmm.pobs[i][st]))
                                for st in self.hmm.states}
        norm = sum(self.state_dist.values()) # 归一化常数
        self.state_dist = {st:self.state_dist[st]/norm for st in
                                self.hmm.states}
        self.display(2,"After observing",obs,"state distribution:",self.state_dist)

    def advance(self):
        """推进到下一个时间步"""
        nextstate = {st:0.0 for st in self.hmm.states} # 下一个状态上的分布
        for j in self.hmm.states:     # j 遍历下一个状态
            for i in self.hmm.states: # i 遍历上一个状态
                nextstate[j] += self.hmm.trans[i][j]*self.state_dist[i]
        self.state_dist = nextstate
        self.display(2,"After advancing state distribution:",self.state_dist)
```

## 9.10. 隐马尔可夫模型

以下是对 hmm1 的一些查询。

```python
96 hmm1f1 = HMMVEfilter(hmm1)
97 # hmm1f1.filter([{'m1':0, 'm2':1, 'm3':1}, {'m1':1, 'm2':0, 'm3':1}])
98 ## HMMVEfilter.max_display_level = 2 # 在显示中展示更多细节
99 # hmm1f2 = HMMVEfilter(hmm1)
100 # hmm1f2.filter([{'m1':1, 'm2':0, 'm3':0}, {'m1':0, 'm2':1, 'm3':0},
101 #     {'m1':1, 'm2':0, 'm3':0},
102 #     {'m1':0, 'm2':0, 'm3':0}, {'m1':0, 'm2':0, 'm3':0},
103 #     {'m1':0, 'm2':0, 'm3':0}, {'m1':0, 'm2':0, 'm3':1},
104 #     {'m1':0, 'm2':0, 'm3':1}])
105 # hmm1f3 = HMMVEfilter(hmm1)
106 # hmm1f3.filter([{'m1':1, 'm2':0, 'm3':0}, {'m1':0, 'm2':0, 'm3':0},
107 #     {'m1':1, 'm2':0, 'm3':0}, {'m1':1, 'm2':0, 'm3':1}])
108 # 以下内容在结果状态分布上有何不同？
109 # 注意它们起始相同，但初始观测不同。
110 ## HMMVEfilter.max_display_level = 1 # 在显示中展示较少细节
111 # for i in range(100): hmm1f1.advance()
112 # hmm1f1.state_dist
113 # for i in range(100): hmm1f3.advance()
114 # hmm1f3.state_dist
```

**练习 9.6** 该表示假设有一组布尔型观测。扩展该表示，使每个观测变量可以有多个离散值。你需要为模型选择一种表示，并修改算法。

## 9.10.2 定位

书中的定位示例是一个受控HMM，其中每个时间步有一个给定的动作，且转移依赖于该动作。

```python
11 from probHMM import HMMVEfilter, HMM
12 from display import Displayable
13 import matplotlib.pyplot as plt
14 from matplotlib.widgets import Button, CheckButtons
15
16 class HMM_Controlled(HMM):
17     """一个受控HMM，其中转移概率依赖于
18         动作。
19     """
20     def __init__(self, states, obsvars, pobs, act2trans, indist):
21         self.act2trans = act2trans
22         HMM.__init__(self, states, obsvars, pobs, None, indist)
```

它没有转移概率，而是有一个从动作到转移概率的函数 `act2trans`。任何算法都需要根据动作选择转移概率。

```python
local_states = list(range(16))
door_positions = {2,4,7,11}
def prob_door(loc): return 0.8 if loc in door_positions else 0.1
local_obs = {'door':[prob_door(i) for i in range(16)]}
act2trans = {'right': [[0.1 if next == current
                        else 0.8 if next == (current+1)%16
                        else 0.074 if next == (current+2)%16
                        else 0.002 for next in range(16)]
                       for current in range(16)],
            'left': [[0.1 if next == current
                      else 0.8 if next == (current-1)%16
                      else 0.074 if next == (current-2)%16
                      else 0.002 for next in range(16)]
                     for current in range(16)]}
hmm_16pos = HMM_Controlled(local_states, {'door'}, local_obs,
                           act2trans, [1/16 for i in range(16)])
```

要修改VE定位代码以支持受控HMM，注意到动作会选择使用哪个转移概率。

```python
class HMM_Local(HMMVEfilter):
    """用于受控HMM的VE滤波器
    """
    def __init__(self, hmm):
        HMMVEfilter.__init__(self, hmm)

    def go(self, action):
        self.hmm.trans = self.hmm.act2trans[action]
        self.advance()

loc_filt = HMM_Local(hmm_16pos)
# loc_filt.observe({'door':True}); loc_filt.go("right");
    loc_filt.observe({'door':False}); loc_filt.go("right");
    loc_filt.observe({'door':True})
# loc_filt.state_dist
```

以下代码允许我们交互式地移动智能体并提供观测。它显示位置上的分布。

```python
class Show_Localization(Displayable):
```

## 9.10. 隐马尔可夫模型

```python
def __init__(self,hmm, fontsize=10):
    self.hmm = hmm
    self.fontsize = fontsize
    self.loc_filt = HMM_Local(hmm)
    fig,(self.ax) = plt.subplots()
    plt.subplots_adjust(bottom=0.2)
    ## 设置按钮：
    left_butt = Button(plt.axes([0.05,0.02,0.1,0.05]), "left")
    left_butt.label.set_fontsize(self.fontsize)
    left_butt.on_clicked(self.left)
    right_butt = Button(plt.axes([0.25,0.02,0.1,0.05]), "right")
    right_butt.label.set_fontsize(self.fontsize)
    right_butt.on_clicked(self.right)
    door_butt = Button(plt.axes([0.45,0.02,0.1,0.05]), "door")
    door_butt.label.set_fontsize(self.fontsize)
    door_butt.on_clicked(self.door)
    nogo_butt = Button(plt.axes([0.65,0.02,0.1,0.05]), "no door")
    nogo_butt.label.set_fontsize(self.fontsize)
    nogo_butt.on_clicked(self.nodoor)
    reset_butt = Button(plt.axes([0.85,0.02,0.1,0.05]), "reset")
    reset_butt.label.set_fontsize(self.fontsize)
    reset_butt.on_clicked(self.reset)
    ## 绘制分布
    plt.subplot(1, 1, 1)
    self.draw_dist()
    plt.show()

def draw_dist(self):
    self.ax.clear()
    plt.ylim(0,1)
    plt.ylabel("Probability", fontsize=self.fontsize)
    plt.xlabel("Location", fontsize=self.fontsize)
    plt.title("Location Probability Distribution",
              fontsize=self.fontsize)
    plt.xticks(self.hmm.states,fontsize=self.fontsize)
    plt.yticks(fontsize=self.fontsize)
    vals = [self.loc_filt.state_dist[i] for i in self.hmm.states]
    self.bars = self.ax.bar(self.hmm.states, vals, color='black')
    self.ax.bar_label(self.bars,[f"{v:.2f}".format(v=v) for v in vals],
                      padding = 1, fontsize=self.fontsize)
    plt.draw()

def left(self,event):
    self.loc_filt.go("left")
    self.draw_dist()

def right(self,event):
    self.loc_filt.go("right")
    self.draw_dist()

def door(self,event):
    self.loc_filt.observe({'door':True})
    self.draw_dist()

def nodoor(self,event):
    self.loc_filt.observe({'door':False})
    self.draw_dist()

def reset(self,event):
    self.loc_filt.state_dist = {i:1/16 for i in range(16)}
    self.draw_dist()

# sl = Show_Localization(hmm_16pos)
# sl = Show_Localization(hmm_16pos, fontsize=15) # 用于演示 - 扩大窗口
```

## 9.10.3 面向隐马尔可夫模型的粒子滤波

在这个实现中，粒子只是一个状态。如果你想做某种形式的平滑，粒子可能应该是一个状态历史。这维护了 *粒子*（一个状态数组）和 *权重*（一个（非负）实数数组），其中 *权重[i]* 是 *粒子[i]* 的权重。

```python
from display import Displayable
from probStochSim import resample

class HMMparticleFilter(Displayable):
    def __init__(self,hmm,number_particles=1000):
        self.hmm = hmm
        self.particles = [sample_one(hmm.indist)
                         for i in range(number_particles)]
        self.weights = [1 for i in range(number_particles)]

    def filter(self, obsseq):
        """使用粒子滤波，根据 obsseq 中的观测序列返回状态分布。
        注意它会先推进时间。
        如果它是在之前的滤波之后被调用，这正是所需的。
        如果这不是你最初想要的，请先进行观测。
        """
        for obs in obsseq:
            self.advance()   # 推进时间
            self.observe(obs) # 观测
            self.resample_particles()
            self.display(2,"After observing", str(obs),
                         "state distribution:",
                         self.histogram(self.particles))
        self.display(1,"Final state distribution:",
                     self.histogram(self.particles))
        return self.histogram(self.particles)

    def advance(self):
        """推进到下一个时间步。
        这假设所有权重都是1。"""
        self.particles = [sample_one(self.hmm.trans[st])
                          for st in self.particles]

    def observe(self, obs):
        """重新加权粒子以融入观测 obs"""
        for i in range(len(self.particles)):
            for obv in obs:
                if obs[obv]:
                    self.weights[i] *= self.hmm.pobs[obv][self.particles[i]]
                else:
                    self.weights[i] *= 1-self.hmm.pobs[obv][self.particles[i]]

    def histogram(self, particles):
        """返回由粒子表示的每个状态的概率列表"""
        tot=0
        hist = {st: 0.0 for st in self.hmm.states}
        for (st,wt) in zip(self.particles,self.weights):
            hist[st]+=wt
            tot += wt
        return {st:hist[st]/tot for st in hist}

    def resample_particles(self):
        """重采样以得到一组新的粒子。"""
        self.particles = resample(self.particles, self.weights,
            len(self.particles))
        self.weights = [1] * len(self.particles)
```

以下是一些针对 hmm1 的查询。

```python
hmm1pf1 = HMMParticleFilter(hmm1)
# HMMParticleFilter.max_display_level = 2 # 显示每一步
# hmm1pf1.filter([{'m1':0, 'm2':1, 'm3':1}, {'m1':1, 'm2':0, 'm3':1}])
# hmm1pf2 = HMMParticleFilter(hmm1)
# hmm1pf2.filter([{'m1':1, 'm2':0, 'm3':0}, {'m1':0, 'm2':1, 'm3':0},
#             {'m1':1, 'm2':0, 'm3':0},
#             {'m1':0, 'm2':0, 'm3':0}, {'m1':0, 'm2':0, 'm3':0},
#             {'m1':0, 'm2':0, 'm3':0}, {'m1':0, 'm2':0, 'm3':1},
#             {'m1':0, 'm2':0, 'm3':1}, {'m1':0, 'm2':0, 'm3':1}])
# hmm1pf3 = HMMParticleFilter(hmm1)
# hmm1pf3.filter([{'m1':1, 'm2':0, 'm3':0}, {'m1':0, 'm2':0, 'm3':0},
#             {'m1':1, 'm2':0, 'm3':0}, {'m1':1, 'm2':0, 'm3':1}])
```

**练习 9.7** 一种重要性采样的形式可以通过不进行重采样来获得。它比粒子滤波更好还是更差？提示：你需要思考如何比较它们。如果状态比粒子多，比较结果会不同吗？

**练习 9.8** 扩展粒子滤波代码以处理连续变量和观测。具体来说，假设状态转移是带有高斯噪声的先前状态的线性函数，观测是带有高斯噪声的状态的线性函数。你可能需要研究如何从高斯分布中采样。

## 9.10.4 生成示例

以下代码对生成示例很有用。

```python
def simulate(hmm,horizon):
    """返回长度为 horizon 的（状态序列，观测序列）对。
    对于每个时间步 t，智能体处于状态序列[状态序列(t)]并
    观测到观测序列[观测序列(t)]
    """
    state = sample_one(hmm.indist)
    obsseq=[]
    stateseq=[]
    for time in range(horizon):
        stateseq.append(state)
        newobs = {obs:sample_one({0:1-hmm.pobs[obs][state],1:hmm.pobs[obs][state]}) for obs in hmm.obsvars}
        obsseq.append(newobs)
        state = sample_one(hmm.trans[state])
    return stateseq,obsseq

def simobs(hmm,stateseq):
    """为状态序列返回观测序列"""
    obsseq=[]
    for state in stateseq:
        newobs = {obs:sample_one({0:1-hmm.pobs[obs][state],1:hmm.pobs[obs][state]}) for obs in hmm.obsvars}
        obsseq.append(newobs)
    return obsseq

def create_eg(hmm,n):
    """为 horizon n 创建带标注的示例"""
    seq,obs = simulate(hmm,n)
    print("真实状态序列:",seq)
    print("观测序列:\n",obs)
    hmmfilter = HMMEfilter(hmm)
    dist = hmmfilter.filter(obs)
    print("得到的状态分布:\n",dist)
```

## 9.11 动态信念网络

**动态信念网络（DBN）** 是一种在时间上延伸的信念网络。在 DBN 中可以采用多种方式进行推理，包括：

- 将 DBN 展开一段时间，并使用标准的信念网络推理。需要在网络展开中最晚的时间是最新观测的时间或查询的时间（取较晚者）。这允许我们在任何时间观测任何变量，并在任何时间查询任何变量。这在第 9.11.2 节中介绍。
- 展开的信念网络可能非常大，而我们可能只对询问“当前”感兴趣。在这种情况下，我们可以只表示“当前”的变量。在这种方法中，我们可以观测和查询当前变量。然后我们可以移动到下一个时间步。这不允许任意的历史查询（关于过去或未来），但可以简单得多。这在第 9.11.3 节中介绍。

## 9.11.1 表示动态信念网络

要指定一个 DBN，请考虑“当前”的分布。“当前”将表示为时间 1。每个变量都有一个对应的前一变量；这些变量将一起创建。动态信念网络由以下部分组成：

- 一组特征。变量是一个特征-时间对。
- 关于“当前”（时间 1）特征的初始分布。这是一个所有变量都是时间 1 变量的信念网络。
- 动态性的规范。我们定义“当前”（时间 1）的变量如何依赖于“当前”和前一时间（时间 0）的变量，使得图是无环的。

```python
from variable import Variable
from probGraphicalModels import GraphicalModel, BeliefNetwork
from probFactors import Prob, Factor, CPD
from probVE import VE
from display import Displayable

class DBNvariable(Variable):
    """一个包含阶段（时间）的随机变量
```

## 9. 基于不确定性的推理

一个变量可以同时拥有名称和索引。索引默认值为 1。 """

```
def __init__(self,name,domain=[False,True],index=1):
    Variable.__init__(self,f"{name}_{index}",domain)
    self.basename = name
    self.domain = domain
    self.index = index
    self.previous = None

def __lt__(self,other):
    if self.name != other.name:
        return self.name<other.name
    else:
        return self.index<other.index

def __gt__(self,other):
    return other<self
```

```
def variable_pair(name,domain=[False,True]):
    """返回一个变量及其前驱。用于定义
    2阶段动态贝叶斯网络。
    如果名称是 X，则返回变量对 X_prev, X_now。"""
    var_now = DBNvariable(name,domain,index='now')
    var_prev = DBNvariable(name,domain,index='prev')
    var_now.previous = var_prev
    return var_prev, var_now
```

**因子重命名 (FactorRename)** 是一个因子，是将原因子中的变量重命名后得到的结果。它接受一个因子 *fac* 和一个 {新名 : 旧名} 的字典，其中 *新名* 是结果因子中变量的名称，*旧名* 是 *fac* 中对应的名称。此操作假定所有变量都被重命名。

```
class FactorRename(Factor):
    def __init__(self,fac,renaming):
        """一个重命名后的因子。
        fac 是一个因子
        renaming 是一个 {new:old} 形式的字典，其中 old 和 new
        是变量，
        并且 fac 中的变量在 renaming 中恰好出现一次。
        """
        Factor.__init__(self,[n for (n,o) in renaming.items() if o in
                             fac.variables])
        self.orig_fac = fac
        self.renaming = renaming

    def get_value(self,assignment):
        return self.orig_fac.get_value({self.renaming[var]:val
                                        for (var,val) in assignment.items()})
```

以下类重命名了条件概率分布的变量。它用于模板模型（例如，动态决策网络或关系模型）。

```
_probDBN.py — (续)
class CPDrename(FactorRename, CPD):
    def __init__(self, cpd, renaming):
        renaming_inverse = {old:new for (new,old) in renaming.items()}
        CPD.__init__(self,renaming_inverse[cpd.child],[renaming_inverse[p]
                         for p in cpd.parents])
        self.orig_fac = cpd
        self.renaming = renaming
```

```
_probDBN.py — (续)
class DBN(Displayable):
    """平稳动态信念网络的类。
    * name 是动态信念网络的名称。
    * vars_now 是当前变量列表（每个变量必须有前驱变量）。
    * transition_factors 是 P(X|parents) 的因子列表，其中 X
    是当前变量，parents 是当前或前驱变量的列表。
    * init_factors 是 P(X|parents) 的因子列表，其中 X 是当前变量，
    parents 只能包含当前变量。
    转移因子图 + 初始因子图必须是无环的。
    """
    def __init__(self, title, vars_now, transition_factors=None,
                init_factors=None):
        self.title = title
        self.vars_now = vars_now
        self.vars_prev = [v.previous for v in vars_now]
        self.transition_factors = transition_factors
        self.init_factors = init_factors
        self.var_index = {}  # var_index[v] 是变量 v 的索引
        for i,v in enumerate(vars_now):
            self.var_index[v]=i
```

这是一个包含 3 个变量的动态贝叶斯网络示例：

```
_probDBN.py — (续)
A0,A1 = variable_pair("A", domain=[False,True])
B0,B1 = variable_pair("B", domain=[False,True])
C0,C1 = variable_pair("C", domain=[False,True])

# 动态过程
pc = Prob(C1,[B1,C0],[[[0.03,0.97],[0.38,0.62]],[[0.23,0.77],[0.78,0.22]]])
pb = Prob(B1,[A0,A1],[[[0.5,0.5],[0.77,0.23]],[[0.4,0.6],[0.83,0.17]]])
pa = Prob(A1,[A0,B0],[[[0.1,0.9],[0.65,0.35]],[[0.3,0.7],[0.8,0.2]]])
```

```
# 初始分布
pa0 = Prob(A1,[],[0.9,0.1])
pb0 = Prob(B1,[A1],[[0.3,0.7],[0.8,0.2]])
pc0 = Prob(C1,[],[0.2,0.8])

dbn1 = DBN("Simple DBN",[A1,B1,C1],[pa,pb,pc],[pa0,pb0,pc0])
```

以下是动物位置识别示例：

```
from probHMM import closeMic, farMic, midMic, sm, mmc, sc, mcm, mcc

Pos_0,Pos_1 = variable_pair("Position",domain=[0,1,2,3])
Mic1_0,Mic1_1 = variable_pair("Mic1")
Mic2_0,Mic2_1 = variable_pair("Mic2")
Mic3_0,Mic3_1 = variable_pair("Mic3")

# 条件概率 - sm, mmc 等值请参见 hmm 模块
ppos = Prob(Pos_1, [Pos_0],
[[sm, mmc, mmc, mmc], #之前在中间
[mcm, sc, mcc, mcc], #之前在角落 1
[mcm, mcc, sc, mcc], #之前在角落 2
[mcm, mcc, mcc, sc]]) #之前在角落 3
pm1 = Prob(Mic1_1, [Pos_1], [[1-midMic, midMic], [1-closeMic, closeMic],
[1-farMic, farMic], [1-farMic, farMic]])
pm2 = Prob(Mic2_1, [Pos_1], [[1-midMic, midMic], [1-farMic, farMic],
[1-closeMic, closeMic], [1-farMic, farMic]])
pm3 = Prob(Mic3_1, [Pos_1], [[1-midMic, midMic], [1-farMic, farMic],
[1-farMic, farMic], [1-closeMic, closeMic]])
ipos = Prob(Pos_1,[], [0.25, 0.25, 0.25, 0.25])
dbn_an =DBN("Animal DBN",[Pos_1,Mic1_1,Mic2_1,Mic3_1],
[ppos, pm1, pm2, pm3],
[ipos, pm1, pm2, pm3])
```

### 9.11.2 展开动态信念网络

```
class BNfromDBN(BeliefNetwork):
    """从动态信念网络展开得到的信念网络
    """

    def __init__(self,dbn,horizon):
        """dbn 是要展开的动态信念网络。
        horizon>0 是步数（因此每个动态信念网络变量将会有 horizon+1
        个时间步的变量）。
        """
        self.name2var = {var.basename:
        [DBNvariable(var.basename,var.domain,index) for index in
        range(horizon+1)]
        for var in dbn.vars_now}
        self.display(1,f"name2var={self.name2var}")
        variables = {v for vs in self.name2var.values() for v in vs}
        self.display(1,f"variables={variables}")
        bnfactors = {CPDrename(fac,{self.name2var[var.basename][0]:var
                                    for var in fac.variables})
                    for fac in dbn.init_factors}
        bnfactors |= {CPDrename(fac,{self.name2var[var.basename][i]:var
                                    for var in fac.variables if
                                    var.index=='prev'}
                               | {self.name2var[var.basename][i+1]:var
                                  for var in fac.variables if
                                  var.index=='now'})
                    for fac in dbn.transition_factors
                    for i in range(horizon)}
        self.display(1,f"bnfactors={bnfactors}")
        BeliefNetwork.__init__(self, dbn.title, variables, bnfactors)
```

以下是两个示例。请注意，我们需要使用 `bn.name2var['B'][2]` 来获取变量 `B2`（时间步为 2 的 B）。

```
python
# 尝试
#from probRC import ProbRC
#bn = BNfromDBN(dbn,2) # 构建信念网络
#drc = ProbRC(bn)       # 初始化递归条件推理
#B2 = bn.name2var['B'][2]
#drc.query(B2) #P(B2)
#drc.query(bn.name2var['B'][1],{bn.name2var['B'][0]:True,bn.name2var['C'][1]:False})
#P(B1|B0,C1)
```

### 9.11.3 动态信念网络滤波

如果我们只想询问当前状态的问题，可以通过遗忘历史变量来节省空间。

```
python
class DBNVFilter(VE):
    def __init__(self,dbn):
        self.dbn = dbn
        self.current_factors = dbn.init_factors
        self.current_obs = {}
    
    def observe(self, obs):
        """用新的观测 obs 更新当前的观测。
        obs 是一个 变量:值 的字典，其中变量是当前变量。
        """
        assert all(self.current_obs[var]==obs[var] for var in obs
                   if var in self.current_obs),"不一致的当前观测"
        self.current_obs.update(obs) # 注意 'update' 是字典方法
    
    def query(self,var):
        """返回当前变量 var 的后验概率"""
        return VE(GraphicalModel(self.dbn.title,self.dbn.vars_now,self.current_factors)).query(var,self.current_obs)
    
    def advance(self):
        """推进到下一个时间步"""
        prev_factors = [self.make_previous(fac) for fac in
            self.current_factors]
        prev_obs = {var.previous:val for var,val in
            self.current_obs.items()}
        two_stage_factors = prev_factors + self.dbn.transition_factors
        self.current_factors = self.elim_vars(two_stage_factors,self.dbn.vars_prev,prev_obs)
        self.current_obs = {}
    
    def make_previous(self,fac):
        """从 fac 创建新因子，其中 fac 中的当前变量
        被重命名为前驱变量。
        """
        return FactorRename(fac, {var.previous:var for var in
            fac.variables})
    
    def elim_vars(self,factors, vars, obs):
        for var in vars:
            if var in obs:
                factors = [self.project_observations(fac,obs) for fac in
                    factors]
            else:
                factors = self.eliminate_var(factors, var)
        return factors
```

查询示例：

```
probDBN.py — (续)
#df = DBNVFilter(dbn1)
#df.observe({B1:True}); df.advance(); df.observe({C1:False})
#df.query(B1)  #P(B1|B0,C1)
#df.advance(); df.query(B1)
#dfa = DBNVFilter(dbn_an)
# dfa.observe({Mic1_1:0, Mic2_1:1, Mic3_1:1})
# dfa.advance()
# dfa.observe({Mic1_1:1, Mic2_1:0, Mic3_1:1})
# dfa.query(Pos_1)
```

https://aipython.org

版本 0.9.12

2024 年 1 月 18 日

## 带不确定性的学习

### 10.1 贝叶斯学习

本节包含（离散化的）贝塔分布的两个实现。第一个将贝叶斯学习表示为一个信念网络。第二个是一个理解贝塔分布的交互式工具。

以下内容使用上一章的信念网络表示来学习（离散化的）概率。图10.1展示了在观察到*正面、正面、反面*之后的输出。请注意对未来投掷结果的预测。

```python
from variable import Variable
from probFactors import Prob
from probGraphicalModels import BeliefNetwork
from probRC import ProbRC

### Coin Toss ###
# multiple coin tosses:
toss = ['tails', 'heads']
tosses = [ Variable(f"Toss#{i}", toss,
                    (0.8, 0.9-i/10) if i<10 else (0.4, 0.2))
            for i in range(11)]

def coinTossBN(num_bins = 10):
    prob_bins = [x/num_bins for x in range(num_bins+1)]
    PH = Variable("P_heads", prob_bins, (0.1, 0.9))
    p_PH = Prob(PH,[],{x:0.5/num_bins if x in [0,1] else 1/num_bins for x
                        in prob_bins})
    p_tosses = [ Prob(tosses[i],[PH], {x:{'tails':1-x,'heads':x} for x in
                                prob_bins})
             for i in range(11)]
    return BeliefNetwork("Coin Tosses",
                       [PH]+tosses,
                       [p_PH]+p_tosses)

#
# coinRC = ProbRC(coinTossBN(20))
# coinRC.query(tosses[10],{tosses[0]: 'heads'})
# coinRC.show_post({})
# coinRC.show_post({tosses[0]: 'heads'})
# coinRC.show_post({tosses[0]: 'heads',tosses[1]: 'heads'})
# coinRC.show_post({tosses[0]: 'heads',tosses[1]: 'heads',tosses[2]: 'tails'})
```

图10.2展示了在给定一些观测集合下贝塔分布（即上一个信念网络中的*P.head*变量）的图示。

这是一个由以下交互式工具生成的图示。

```python
from display import Displayable
import matplotlib.pyplot as plt
from matplotlib.widgets import Button, CheckButtons

class Show_Beta(Displayable):
    def __init__(self,num=100, fontsize=10):
        self.num = num
        self.dist = [1 for i in range(num)]
        self.vals = [i/num for i in range(num)]
        self.fontsize = fontsize
        self.saves = []
        self.num_heads = 0
        self.num_tails = 0
        plt.ioff()
        fig,(self.ax) = plt.subplots()
        plt.subplots_adjust(bottom=0.2)
        ## Set up buttons:
        heads_butt = Button(plt.axes([0.05,0.02,0.1,0.05]), "heads")
        heads_butt.label.set_fontsize(self.fontsize)
        heads_butt.on_clicked(self.heads)
        tails_butt = Button(plt.axes([0.25,0.02,0.1,0.05]), "tails")
        tails_butt.label.set_fontsize(self.fontsize)
        tails_butt.on_clicked(self.tails)
        save_butt = Button(plt.axes([0.45,0.02,0.1,0.05]), "save")
        save_butt.label.set_fontsize(self.fontsize)
        save_butt.on_clicked(self.save)
        reset_butt = Button(plt.axes([0.85,0.02,0.1,0.05]), "reset")
        reset_butt.label.set_fontsize(self.fontsize)
        reset_butt.on_clicked(self.reset)
        ## draw the distribution
        plt.subplot(1, 1, 1)
        self.draw_dist()
        plt.show()

    def draw_dist(self):
        sv = self.num/sum(self.dist)
        self.dist = [v*sv for v in self.dist]
        #print(self.dist)
        self.ax.clear()
        plt.ylabel("Probability", fontsize=self.fontsize)
        plt.xlabel("P(Heads)", fontsize=self.fontsize)
        plt.title("Beta Distribution", fontsize=self.fontsize)
        plt.xticks(fontsize=self.fontsize)
        plt.yticks(fontsize=self.fontsize)
        self.ax.plot(self.vals, self.dist, color='black', label =
            f"{self.num_heads} heads; {self.num_tails} tails")
        for (nh,nt,d) in self.saves:
            self.ax.plot(self.vals, d, label = f"{nh} heads; {nt} tails")
        self.ax.legend()
        plt.draw()

    def heads(self,event):
        self.num_heads += 1
        self.dist = [self.dist[i]*self.vals[i] for i in range(self.num)]
        self.draw_dist()

    def tails(self,event):
        self.num_tails += 1
        self.dist = [self.dist[i]*(1-self.vals[i]) for i in range(self.num)]
        self.draw_dist()

    def save(self,event):
        self.saves.append((self.num_heads,self.num_tails,self.dist))
        self.draw_dist()

    def reset(self,event):
        self.num_tails = 0
        self.num_heads = 0
        self.dist = [1/self.num for i in range(self.num)]
        self.draw_dist()

# s1 = Show_Beta(100)
# s1 = Show_Beta(100, fontsize=15) # for demos - enlarge window
```

### 10.2 K均值聚类

K均值学习器维护两个列表，这两个列表作为足够的统计量，用于对样本进行分类和学习分类规则：

- class_counts是一个列表，其中class_counts[c]是训练集中类别为c的样本数量。
- feature_sum是一个列表，其中feature_sum[i][c]是类别c的成员在第i个特征上的值之和。第i个特征在类别c中的平均值为

该类通过随机将样本分配到各个类别来初始化，并更新class_counts和feature_sum的统计量。

```python
from learnProblem import Data_set, Learner, Data_from_file
import random
import matplotlib.pyplot as plt

class K_means_learner(Learner):
    def __init__(self,dataset, num_classes):
        self.dataset = dataset
        self.num_classes = num_classes
        self.random_initialize()

    def random_initialize(self):
        # class_counts[c] is the number of examples with class=c
        self.class_counts = [0]*self.num_classes
        # feature_sum[i][c] is the sum of the values of feature i for class c
        self.feature_sum = [[0]*self.num_classes
                           for feat in self.dataset.input_features]
        for eg in self.dataset.train:
            cl = random.randrange(self.num_classes) # assign eg to random class
            self.class_counts[cl] += 1
            for (ind,feat) in enumerate(self.dataset.input_features):
                self.feature_sum[ind][cl] += feat(eg)
        self.num_iterations = 0
        self.display(1,"Initial class counts: ",self.class_counts)
```

一个类别（的均值）与一个样本之间的距离，是所有特征上该类别均值与样本值之差的平方和。

```python
    def distance(self,cl,eg):
        """distance of the eg from the mean of the class"""
        return sum( (self.class_prediction(ind,cl)-feat(eg))**2
                    for (ind,feat) in
                    enumerate(self.dataset.input_features))

    def class_prediction(self,feat_ind,cl):
        """prediction of the class cl on the feature with index feat_ind"""
        if self.class_counts[cl] == 0:
            return 0 # there are no examples so we can choose any value
        else:
            return self.feature_sum[feat_ind][cl]/self.class_counts[cl]

    def class_of_eg(self,eg):
        """class to which eg is assigned"""
        return (min((self.distance(cl,eg),cl)
                    for cl in range(self.num_classes)))[1]
        # second element of tuple, which is a class with minimum distance
```

K均值算法的一步更新会修改*class_counts*和*feature_sum*。它使用旧值来确定类别，从而计算出*class_counts*和*feature_sum*的新值。最后，它判断这些值是否发生变化，然后用新值替换旧值。它返回一个指示值，表明这些值是否稳定（未改变）。

```python
    def k_means_step(self):
        """Updates the model with one step of k-means.
        Returns whether the assignment is stable.
        """
        new_class_counts = [0]*self.num_classes
```python
# feature_sum[i][c] 是特征i在类别c中的值的总和。
c
new_feature_sum = [[0]*self.num_classes
for feat in self.dataset.input_features]
for eg in self.dataset.train:
    cl = self.class_of_eg(eg)
    new_class_counts[cl] += 1
    for (ind,feat) in enumerate(self.dataset.input_features):
        new_feature_sum[ind][cl] += feat(eg)
stable = (new_class_counts == self.class_counts) and
    (self.feature_sum == new_feature_sum)
self.class_counts = new_class_counts
self.feature_sum = new_feature_sum
self.num_iterations += 1
return stable

```python
def learn(self,n=100):
    """do n steps of k-means, or until convergence"""
    i=0
    stable = False
    while i<n and not stable:
        stable = self.k_means_step()
        i += 1
        self.display(1,"Iteration",self.num_iterations,
                    "class counts: ",self.class_counts,"
                    Stable=",stable)
    return stable
```

```python
def show_classes(self):
    """sorts the data by the class and prints in order.
    For visualizing small data sets
    """
    class_examples = [[] for i in range(self.num_classes)]
    for eg in self.dataset.train:
        class_examples[self.class_of_eg(eg)].append(eg)
    print("Class","Example",sep='\t')
    for cl in range(self.num_classes):
        for eg in class_examples[cl]:
            print(cl,*eg,sep='\t')
```

```python
def plot_error(self, maxstep=20):
    """Plots the sum-of-squares error as a function of the number of
    steps"""
    plt.ion()
    plt.xlabel("step")
    plt.ylabel("Ave sum-of-squares error")
    train_errors = []
    if self.dataset.test:
        test_errors = []
for i in range(maxstep):
    self.learn(1)
    train_errors.append( sum(self.distance(self.class_of_eg(eg),eg)
                            for eg in self.dataset.train)
                        /len(self.dataset.train))
    if self.dataset.test:
        test_errors.append(
            sum(self.distance(self.class_of_eg(eg),eg)
                for eg in self.dataset.test)
                /len(self.dataset.test))
    plt.plot(range(1,maxstep+1),train_errors,
             label=str(self.num_classes)+" classes. Training set")
    if self.dataset.test:
        plt.plot(range(1,maxstep+1),test_errors,
                 label=str(self.num_classes)+" classes. Test set")
plt.legend()
plt.draw()
```

```python
data = Data_from_file('data/emdata1.csv', num_train=10,
    target_index=2000) # trivial example
data = Data_from_file('data/emdata2.csv', num_train=10, target_index=2000)
# data = Data_from_file('data/emdata0.csv', num_train=14,
#     target_index=2000) # example from textbook
kml = K_means_learner(data,2)
num_iter=4
print("Class assignment after",num_iter,"iterations:")
kml.learn(num_iter); kml.show_classes()
```

```python
# Plot the error
# km2=K_means_learner(data,2); km2.plot_error(20) # 2 classes
# km3=K_means_learner(data,3); km3.plot_error(20) # 3 classes
# km13=K_means_learner(data,13); km13.plot_error(20) # 13 classes
```

```python
# data = Data_from_file('data/carbool.csv',
#     target_index=2000,boolean_features=True)
# kml = K_means_learner(data,3)
# kml.learn(20); kml.show_classes()
# km3=K_means_learner(data,3); km3.plot_error(20) # 3 classes
# km3=K_means_learner(data,30); km3.plot_error(20) # 30 classes
```

**练习 10.1** 修改 *boolean features = True* 标志以支持数值特征。K-means 假设特征是数值型的，因此我们希望将非数值特征转换为数值特征（使用特征函数），但我们可能不希望将数值特征转换为布尔型。

**练习 10.2** 如果类别很多，某些类别可能会变为空（例如，尝试用 carbool.csv 设置 100 个类别）。实现一种方法，在可能的情况下将一些样本放入一个类别中。两个想法是：

- (a) 用实际的样本来初始化类别，这样类别就不会一开始就是空的。（类别会变为空吗？）
- (b) 在 *class\_prediction* 中，我们测试类别是否为空，并为空类别预测为0。可以做出不同的预测来“窃取”一个样本（但你应该确保一个类别在循环中对于每个特征具有一致的值）。

提出你自己的建议，并与原始方法进行比较，看看你认为哪种可能更有效。

## 10.3. EM

在以下定义中，一个类别，$c$，是范围 $[0, num\_classes)$ 内的一个整数。$i$ 是一个特征的索引，因此 $feat[i]$ 是第 $i$ 个特征，而特征是一个从元组到值的函数。$val$ 是一个特征的值。

一个模型由两个列表组成，它们构成了充分统计量：

- $class\_counts$ 是一个列表，其中 $class\_counts[c]$ 是类别 $class = c$ 的元组数量，每个元组按其概率加权，即，
$$ class\_counts[c] = \sum_{t:class(t)=c} P(t) $$
- $feature\_counts$ 是一个列表，其中 $feature\_counts[i][val][c]$ 是满足 $feat[i](t) = val$ 且 $class(t) = c$ 的元组 $t$ 的加权计数，每个元组按其概率加权，即，
$$ feature\_counts[i][val][c] = \sum_{t:feat[i](t)=val \text{ and } class(t)=c} P(t) $$

```python
# learnEM.py — EM Learning
from learnProblem import Data_set, Learner, Data_from_file
import random
import math
import matplotlib.pyplot as plt

class EM_learner(Learner):
    def __init__(self,dataset, num_classes):
        self.dataset = dataset
        self.num_classes = num_classes
        self.class_counts = None
        self.feature_counts = None
```

函数 *em\_step* 遍历训练样本并更新这些计数。第一次运行时（尚无模型），它使用随机分布。

```python
# learnEM.py — (continued)
    def em_step(self, orig_class_counts, orig_feature_counts):
        """updates the model."""
        class_counts = [0]*self.num_classes
        feature_counts = [{val:[0]*self.num_classes
                           for val in feat.frange}
                          for feat in self.dataset.input_features]
        for tple in self.dataset.train:
            if orig_class_counts: # a model exists
                tpl_class_dist = self.prob(tple, orig_class_counts,
                                           orig_feature_counts)
            else:           # initially, with no model, return a random
                distribution
                tpl_class_dist = random_dist(self.num_classes)
            for cl in range(self.num_classes):
                class_counts[cl] += tpl_class_dist[cl]
                for (ind,feat) in enumerate(self.dataset.input_features):
                    feature_counts[ind][feat(tple)][cl] += tpl_class_dist[cl]
        return class_counts, feature_counts
```

*prob* 在给定当前统计量的情况下，计算元组 $tpl$ 属于类别 $c$ 的概率。

$$P(c \mid tple) \propto P(c) * \prod_i P(X_i=tpl(i) \mid c)$$
$$= \frac{class\_counts[c]}{len(self.dataset)} * \prod_i \frac{feature\_counts[i][feat_i(tpl)][c]}{class\_counts[c]}$$
$$\propto \frac{\prod_i feature\_counts[i][feat_i(tpl)][c]}{class\_counts[c]^{|feats|-1}}$$

最后一步是因为 $len(self.dataset)$ 是一个常数（与 $c$ 无关）。$class\_counts[c]$ 可以从乘积中提出，但需要提升到特征数的幂次，其中一个会抵消。

```python
def prob(self, tple, class_counts, feature_counts):
    """returns a distribution over the classes for tuple tple in the
        model defined by the counts
    """
    feats = self.dataset.input_features
    unnorm = [prod(feature_counts[i][feat(tple)][c]
                   for (i,feat) in enumerate(feats))
              /(class_counts[c]**(len(feats)-1))
              for c in range(self.num_classes)]
    thesum = sum(unnorm)
    return [un/thesum for un in unnorm]
```

*learn* 执行 $n$ 步 EM：

```python
def learn(self,n):
    """do n steps of em"""
    for i in range(n):
        self.class_counts,self.feature_counts =
            self.em_step(self.class_counts,
                        self.feature_counts)
```

以下用于可视化类别。它按类别c的概率对数据集进行排序并打印。

```python
learnEM.py — (continued)
def show_class(self,c):
    """sorts the data by the class and prints in order.
    For visualizing small data sets
    """
    sorted_data =
        sorted((self.prob(tpl,self.class_counts,self.feature_counts)[c],
                ind,  # preserve ordering for equal
                probabilities
                tpl)
                for (ind,tpl) in enumerate(self.dataset.train))
    for cc,r,tpl in sorted_data:
        print(cc,*tpl,sep='\t')
```

以下用于评估类别。
一个元组的概率可以通过对类别进行边缘化来计算：

$P(tple) = \sum_c P(c) * \prod_i P(X_i=tp(i) | c)$
$= \sum_c \frac{cc[c]}{len(self.dataset)} * \prod_i \frac{fc[i][feat_i(tple)][c]}{cc[c]}$

其中 $cc$ 是类别计数，$fc$ 是特征计数。$len(self.dataset)$ 可以从求和中提出，$cc[c]$ 可以从乘积中提出：

$= \frac{1}{len(self.dataset)} \sum_c \frac{1}{cc[c]^{\#feats-1}} * \prod_i fc[i][feat_i(tple)][c]$

给定每个元组的概率，我们可以通过取对数概率的负值来评估对数损失：

```python
learnEM.py — (continued)
def logloss(self,tple):
    """returns the logloss of the prediction on tple, which is
    -log(P(tple))
    based on the current class counts and feature counts
    """
    feats = self.dataset.input_features
    res = 0
    cc = self.class_counts
    fc = self.feature_counts
    for c in range(self.num_classes):
        res += prod(fc[i][feat(tple)][c])
```

https://aipython.org

版本 0.9.12

2024年1月18日for (i,feat) in
    enumerate(feats))/(cc[c]**(len(feats)-1))
if res>0:
    return -math.log2(res/len(self.dataset.train))
else:
    return float("inf") #无穷大

def plot_error(self, maxstep=20):
    """绘制对数损失误差随步数变化的函数图"""
    plt.ion()
    plt.xlabel("步数")
    plt.ylabel("平均对数损失 (比特)")
    train_errors = []
    if self.dataset.test:
        test_errors = []
    for i in range(maxstep):
        self.learn(1)
        train_errors.append( sum(self.logloss(tple) for tple in
            self.dataset.train)
            /len(self.dataset.train))
        if self.dataset.test:
            test_errors.append( sum(self.logloss(tple) for tple in
                self.dataset.test)
                /len(self.dataset.test))
    plt.plot(range(1,maxstep+1),train_errors,
        label=str(self.num_classes)+" 类. 训练集")
    if self.dataset.test:
        plt.plot(range(1,maxstep+1),test_errors,
            label=str(self.num_classes)+" 类. 测试集")
    plt.legend()
    plt.draw()

def prod(L):
    """返回 L 中元素的乘积"""
    res = 1
    for e in L:
        res *= e
    return res

def random_dist(k):
    """生成 k 个和为 1 的随机数"""
    res = [random.random() for i in range(k)]
    s = sum(res)
    return [v/s for v in res]

data = Data_from_file('data/emdata2.csv', num_train=10, target_index=2000)
eml = EM_learner(data,2)
num_iter=2
print("Class assignment after",num_iter,"iterations:")
eml.learn(num_iter); eml.show_class(0)

125 |
126 | # 绘制误差图
127 | # em2=EM_learner(data,2); em2.plot_error(40) # 2 类
128 | # em3=EM_learner(data,3); em3.plot_error(40) # 3 类
129 | # em13=EM_learner(data,13); em13.plot_error(40) # 13 类
130 |
131 | # data = Data_from_file('data/carbool.csv',
132 | #     target_index=2000,boolean_features=False)
133 | # [f.frange for f in data.input_features]
134 | # em1 = EM_learner(data,3)
135 | # em1.learn(20); em1.show_class(0)
136 | # em3=EM_learner(data,3); em3.plot_error(60) # 3 类
137 | # em3=EM_learner(data,30); em3.plot_error(60) # 30 类

**练习 10.3** 对于 EM 数据，其自然类别为 2 类，一段时间后，3 类模型在训练集上的表现优于 2 类模型，但在测试集上表现更差。请解释原因。提示：观察 3 类模型学习到的类别是什么。对每个类别 $i \in [0,3]$ 使用 "em3.show_class(i)" 命令。

**练习 10.4** 编写代码，绘制在固定迭代次数下，对数损失随类别数（从 1 到例如 15）变化的函数图。（基于现有代码的经验，思考多少次迭代是合适的。）

# 第 11 章

# 因果关系

### 11.1 “Do”查询

因果模型可以回答“干预”（“do”）问题。
`intervene` 函数接收一个信念网络和一个指定要“干预”什么的变量:值字典，并返回通过干预将字典中每个变量设置为其指定值而得到的新信念网络。它将每个条件概率表（CPD）替换为一个常数 CPD。

```
probDo.py — 使用 do 算子的概率推理
11 from probGraphicalModels import InferenceMethod, BeliefNetwork
12 from probFactors import CPD, ConstantCPD
13
14 def intervene(bn, do={}):
15     assert isinstance(bn, BeliefNetwork), f"Do only applies to belief networks ({bn.title})"
16     if do=={}:
17         return bn
18     else:
19         newfacs = ({f for (ch,f) in bn.var2cpt.items() if ch not in do} |
20                   {ConstantCPD(v,c) for (v,c) in do.items()})
21         return BeliefNetwork(f"{bn.title}(do={do})", bn.variables, newfacs)
```

下面的代码将 `queryDo` 方法添加到 `InferenceMethod` 类中，以便它可以与任何推理方法一起使用。它将推理模型替换为修改后的模型，运行推理算法，然后恢复初始的信念网络。

```
probDo.py — (续)
23 def queryDo(self, qvar, obs={}, do={}):
24     """扩展 query 方法，以允许干预操作。
25     """
26 | oldBN, self.gm = self.gm, intervene(self.gm, do)
27 | result = self.query(qvar, obs)
28 | self.gm = oldBN # 恢复原始网络
29 | return result
30 | 
31 | # 为所有推理方法启用 queryDo
32 | InferenceMethod.queryDo = queryDo
```

测试用例：

```
34 | from probRC import ProbRC
35 | 
36 | from probExamples import bn_sprinkler, Season, Sprinkler, Rained,
37 |      Grass_wet, Grass_shiny, Shoes_wet
37 | bn_sprinklerv = ProbRC(bn_sprinkler)
38 | ## bn_sprinklerv.queryDo(Shoes_wet)
39 | ## bn_sprinklerv.queryDo(Shoes_wet,obs={Sprinkler:"on"})
40 | ## bn_sprinklerv.queryDo(Shoes_wet,do={Sprinkler:"on"})
41 | ## bn_sprinklerv.queryDo(Season, obs={Sprinkler:"on"})
42 | ## bn_sprinklerv.queryDo(Season, do={Sprinkler:"on"})
43 | 
44 | ### 显示后验分布：
45 | # bn_sprinklerv.show_post({})
46 | # bn_sprinklerv.show_post({Sprinkler:"on"})
47 | # spon = intervene(bn_sprinkler, do={Sprinkler:"on"})
48 | # ProbRC(spon).show_post({})
```

以下是一个可能的模型表示，其中大麻是通向更硬毒品的入门毒品（或者不是）。请尝试末尾的查询。

```
50 | from variable import Variable
51 | from probFactors import Prob
52 | from probGraphicalModels import BeliefNetwork
53 | boolean = [False, True]
54 | 
55 | Drug_Prone = Variable("Drug_Prone", boolean, position=(0.1,0.5)) #
56 |      (0.5,0.9))
56 | Side_Effects = Variable("Side_Effects", boolean, position=(0.1,0.5)) #
57 |      (0.5,0.1))
57 | Takes_Marijuana = Variable("\nTakes_Marijuana\n", boolean,
58 |      position=(0.1,0.5))
58 | Takes_Hard_Drugs = Variable("Takes_Hard_Drugs", boolean,
59 |      position=(0.9,0.5))
60 | 
60 | p_dp = Prob(Drug_Prone, [], [0.8, 0.2])
61 | p_be = Prob(Side_Effects, [Takes_Marijuana], [[1, 0], [0.4, 0.6]])
62 | p_tm = Prob(Takes_Marijuana, [Drug_Prone], [[0.98, 0.02], [0.2, 0.8]])
63 | p_thd = Prob(Takes_Hard_Drugs, [Side_Effects, Drug_Prone],
64 |          # Drug_Prone=False  Drug_Prone=True
65 |          [[[0.999, 0.001],  [0.6, 0.4]], # Side_Effects=False
66 | [[0.99999, 0.00001], [0.995, 0.005]]) # Side_Effects=True
67 | 
68 | 
69 | drugs = BeliefNetwork("Gateway Drug?",
70 |                       [Drug_Prone, Side_Effects, Takes_Marijuana,
71 |                        Takes_Hard_Drugs],
72 |                       [p_tm, p_dp, p_be, p_thd])
73 | 
74 | drugsq = ProbRC(drugs)
75 | # drugsq.queryDo(Takes_Hard_Drugs)
76 | # drugsq.queryDo(Takes_Hard_Drugs, obs = {Takes_Marijuana: True})
77 | # drugsq.queryDo(Takes_Hard_Drugs, obs = {Takes_Marijuana: False})
78 | # drugsq.queryDo(Takes_Hard_Drugs, do = {Takes_Marijuana: True})
79 | # drugsq.queryDo(Takes_Hard_Drugs, do = {Takes_Marijuana: False})
80 | 
81 | 
82 | # ProbRC(drugs).show_post({})
83 | # ProbRC(drugs).show_post({Takes_Marijuana: True})
84 | # ProbRC(drugs).show_post({Takes_Marijuana: False})
85 | # ProbRC(intervene(drugs, do={Takes_Marijuana: True})).show_post({})
86 | # ProbRC(intervene(drugs, do={Takes_Marijuana: False})).show_post({})
87 | # 为什么是那样？尝试以下操作，然后重复：
88 | # Drug_Prone.position=(0.5,0.9); Side_Effects.position=(0.5,0.1)
```

### 11.2 反事实示例

考虑链式结构 $A \rightarrow B \rightarrow C$，你想知道“如果 $A$ 为真会怎样”或“如果 $A$ 为假会怎样”。例如，假设观测到 $A=true, C=true$，你想知道如果 $A$ 为假，$C$ 的概率是多少。参见图 11.1。

```
python
#____________________________probCounterfactual.py — 反事实查询示例________________________

from variable import Variable
from probFactors import Prob, ProbDT, IFeq, Dist
from probGraphicalModels import BeliefNetwork
from probRC import ProbRC
from probDo import queryDo

boolean = [False, True]
```

以下是一个简单的链 $Ap \rightarrow Bp \rightarrow Cp$。根据概率，$Bp$ 与 $Ap$ 独立。这通常不会引起问题；通常包含父节点是因为它们可能相关。

```
python
#____________________________probCounterfactual.py — (续)________________________

# 没有确定性系统
Ap = Variable("Ap", boolean, position=(0.2,0.8))
Bp = Variable("Bp", boolean, position=(0.2,0.4))
Cp = Variable("Cp", boolean, position=(0.2,0.0))
p_Ap = Prob(Ap, [], [0.5,0.5])
p_Bp = Prob(Bp, [Ap], [[0.6,0.4], [0.6,0.4]]) # 不依赖于 A！
```

## ABC 反事实示例

![](img/4876dd46faf0697561fe235299a6bed6_269_0.png)

图 11.1：用于“如果 $A$ 会怎样”的 $A \rightarrow B \rightarrow C$ 信念网络

```python
25 | p_Cp = Prob(Cp, [Bp], [[0.2,0.8], [0.9,0.1]])
26 | abcSimple = BeliefNetwork("ABC Simple",
27 |                            [Ap,Bp,Cp],
28 |                            [p_Ap, p_Bp, p_Cp])
29 | ABCsimpq = ProbRC(abcSimple)
30 | # ABCsimpq.show_post(obs = {Ap:True, Cp:True})
```

这是同一个网络，但表示为带有噪声变量的确定性系统。带撇的变量对应于“如果 $A$ 为真会怎样”或“如果 $A$ 为假会怎样”。在此场景中，应以 Aprime 为条件。以 Aprime 为条件不应影响不带撇的变量。（你应该验证这一点）。

probCounterfactual.py — （续）

```python
32 | # as a deterministic system with independent noise
33 | A = Variable("A", boolean, position=(0.2,0.8))
34 | B = Variable("B", boolean, position=(0.2,0.4))
35 | C = Variable("C", boolean, position=(0.2,0.0))
36 | Aprime = Variable("A'", boolean, position=(0.8,0.8))
37 | Bprime = Variable("B'", boolean, position=(0.8,0.4))
38 | Cprime = Variable("C'", boolean, position=(0.8,0.0))
39 | BifA = Variable("B if a", boolean, position=(0.4,0.8))
40 | BifnA = Variable("B if not a", boolean, position=(0.6,0.8))
41 | CifB = Variable("C if b", boolean, position=(0.4,0.4))
42 | CifnB = Variable("C if not b", boolean, position=(0.6,0.4))
43 |
```

### 11.2. 反事实示例

```python
# if1then2else3 is a probability table
# if1then2else3[x][y][z] is the deterministic probability that
# is the value of y if x is 1 otherwise it is the value of z
if1then2else3 = [[[1,0],[0,1]], [[1,0],[0,1]],
                  [[1,0],[1,0]], [[0,1],[0,1]]]

p_A = Prob(A, [], [0.5,0.5])
p_B = Prob(B, [A, BifA, BifnA], if1then2else3)
p_C = Prob(C, [B, CifB, CifnB], if1then2else3)
p_Aprime = Prob(Aprime, [], [0.5,0.5])
p_Bprime = Prob(Bprime, [Aprime, BifA, BifnA], if1then2else3)
p_Cprime = Prob(Cprime, [Bprime, CifB, CifnB], if1then2else3)
p_bifa = Prob(BifA, [], [0.6,0.4])
p_bifna = Prob(BifnA, [], [0.6,0.4])
p_cifb = Prob(CifB, [], [0.9,0.1])
p_cifnb = Prob(CifnB, [], [0.2,0.8])

abcCounter = BeliefNetwork("ABC Counterfactual Example",
                           [A,B,C,Aprime,Bprime,Cprime,BifA, BifnA, CifB, CifnB],
                           [p_A,p_B,p_C,p_Aprime,p_Bprime, p_Cprime, p_bifa,
                            p_bifna, p_cifb, p_cifnb])

# abcq = ProbRC(abcCounter)
# abcq.queryDo(Cprime, obs = {Aprime:False, A:True})
# abcq.queryDo(Cprime, obs = {C:True, Aprime:False})
# abcq.queryDo(Cprime, obs = {A:True, C:True, Aprime:False})
# abcq.queryDo(Cprime, obs = {A:True, C:True, Aprime:False})
# abcq.queryDo(Cprime, obs = {A:False, C:True, Aprime:False})
# abcq.queryDo(CifB, obs = {C:True,Aprime:False})
# abcq.queryDo(CifnB, obs = {C:True,Aprime:False})

# abcq.show_post(obs = {})
# abcq.show_post(obs = {Aprime:False, A:True})
# abcq.show_post(obs = {A:True, C:True, Aprime:False})
# abcq.show_post(obs = {A:True, C:True, Aprime:True})
```

以下是一些你可能想尝试的查询。如果你有足够的空间显示多个查询，`show_post` 查询可能最有用。

练习 11.1 上述内容合理吗？这有什么令人惊讶的地方？如果 \( B \) 确实依赖于 \( A \)，但依赖程度不大（例如 \( P(B \mid A) = 0.41 \)）会怎样？那时的答案合理吗？是否有指导原则来判断何时可以期望得到合理的反事实概率？

#### 11.2.1 行刑队示例

以下是 Pearl 的行刑队示例，表示为一个确定性系统。参见图 11.2。

行刑队观测结果：{}

![](img/4876dd46faf0697561fe235299a6bed6_271_0.png)

图 11.2：行刑队信念网络

```python
80 Order = Variable("Order", boolean, position=(0.4,0.8))
81 S1 = Variable("S1", boolean, position=(0.3,0.4))
82 S1o = Variable("S1o", boolean, position=(0.1,0.8))
83 S1n = Variable("S1n", boolean, position=(0.0,0.6))
84 S2 = Variable("S2", boolean, position=(0.5,0.4))
85 S2o = Variable("S2o", boolean, position=(0.7,0.8))
86 S2n = Variable("S2n", boolean, position=(0.8,0.6))
87 Dead = Variable("Dead", boolean, position=(0.4,0.0))
88
89 def eqto(var):
90     return IFeq(var,True,Dist([0,1]), Dist([1,0]))
91
92 p_S1 = ProbDT(S1, [Order, S1o, S1n],
93              IFeq(Order,True, eqto(S1o), eqto(S1n)))
94 p_S2 = ProbDT(S2, [Order, S2o, S2n],
95              IFeq(Order,True, eqto(S2o), eqto(S2n)))
96 p_dead = Prob(Dead, [S1,S2], [[[1,0],[0,1]],[[0,1],[0,1]]])
97 p_order = Prob(Order, [], [0.9, 0.1])
98 p_s1o = Prob(S1o, [], [0.01, 0.99])
99 p_s1n = Prob(S1n, [], [0.99, 0.01])
100 p_s2o = Prob(S2o, [], [0.01, 0.99])
101 p_s2n = Prob(S2n, [], [0.99, 0.01])
```

```python
103 firing_squad = BeliefNetwork("Firing squad",
104                    [Order, S1, S1o, S1n, S2, S2o, S2n, Dead],
105                    [p_order, p_dead, p_S1, p_s1o, p_s1n, p_S2, p_s2o,
106                     p_s2n])
107 fsq = ProbRC(firing_squad)
108 # fsq.queryDo(Dead)
109 # fsq.queryDo(Order, obs={Dead:True})
110 # fsq.queryDo(Dead, obs={Order:True})
111 # fsq.show_post({})
112 # fsq.show_post({Dead:True})
113 # fsq.show_post({Order:True})
```

#### 练习 11.2

创建“如果射手 2 开枪或不开枪会怎样”的网络。给出以下反事实的概率：

- (a) 囚犯已死亡；如果射手 2 没有开枪，囚犯死亡的概率是多少？
- (b) 射手 2 开枪了；如果射手 2 没有开枪，囚犯死亡的概率是多少？
- (c) 没有下达命令，但囚犯已死亡；如果射手 2 没有开枪，囚犯死亡的概率是多少？

#### 练习 11.3

创建“如果下达了命令或没有下达命令会怎样”的网络。给出以下反事实的概率：

- (a) 囚犯已死亡；如果没有下达命令，囚犯死亡的概率是多少？
- (b) 囚犯未死亡；如果没有下达命令，囚犯死亡的概率是多少？（这与囚犯死亡的先验概率，或给定未下达命令时囚犯死亡的后验概率是否不同？）
- (c) 射手 2 开枪了；如果没有下达命令，囚犯死亡的概率是多少？
- (d) 射手 2 没有开枪；如果下达了命令，囚犯死亡的概率是多少？（这与在没有反事实观测的情况下，下达命令时囚犯死亡的概率是否不同？）

## 使用指南

### 系统更新

版本号：V2.3.0_2024040501

更新日期：2024年4月5日

![](img/4876dd46faf0697561fe235299a6bed6_273_0.png)

| 项目 | 规格 |
| --- | --- |
| 设备型号 | Xiaomi Smart Home Hub 2 |
| 系统版本 | V2.3.0 |
| 更新类型 | 功能更新 |
| 更新大小 | 约15.2MB |

本次更新优化了设备连接稳定性，提升了响应速度，并修复了若干已知问题。

建议用户及时更新以获得最佳体验。

## 第 12 章

## 不确定性下的规划

### 12.1 决策网络

决策网络的代码建立在第 9 章信念网络表示的基础上。

我们首先允许定义效用的因子。这里的**效用**是 *vars* 中变量的函数。在**效用表**中，效用通过表格因子（一个枚举值的列表）来定义，如第 9.3.3 节所述。

```python
from probGraphicalModels import GraphicalModel, BeliefNetwork
from probFactors import Factor, CPD, TabFactor, factor_times, Prob
from variable import Variable
import matplotlib.pyplot as plt

class Utility(Factor):
    """A factor defining a utility"""
    pass

class UtilityTable(TabFactor, Utility):
    """A factor defining a utility using a table"""
    def __init__(self, vars, table, position=None):
        """Creates a factor on vars from the table.
        The table is ordered according to vars.
        """
        TabFactor.__init__(self, vars, table, name="Utility")
        self.position = position
```

**决策变量**类似于随机变量，有一个字符串名称和一个定义域（可能值的列表）。决策变量还包括父节点列表，即在做出决策时其值已知的变量列表。它还包括一个位置（position），仅用于绘图。

## 12. 不确定性下的规划

#### 12.1.1 示例决策网络

##### 雨伞决策网络

这是一个简单的“雨伞”决策网络。`umbrella_dn.show()` 的输出如图 12.1 所示。

```python
Weather = Variable("Weather", ["NoRain", "Rain"], position=(0.5,0.8))
Forecast = Variable("Forecast", ["Sunny", "Cloudy", "Rainy"],
                    position=(0,0.4))
# Each variant uses one of the following:
Umbrella = DecisionVariable("Umbrella", ["Take", "Leave"], {Forecast},
                            position=(0.5,0))

p_weather = Prob(Weather, [], {"NoRain":0.7, "Rain":0.3})
p_forecast = Prob(Forecast, [Weather], {"NoRain":{"Sunny":0.7,
    "Cloudy":0.2, "Rainy":0.1},
    "Rain":{"Sunny":0.15,
    "Cloudy":0.2, "Rainy":0.65}})
umb_utility = UtilityTable([Weather, Umbrella], {"NoRain":{"Take":20,
    "Leave":100},
    "Rain":{"Take":70,
    "Leave":0}},
    position=(1,0.4))

umbrella_dn = DecisionNetwork("Umbrella Decision Network",
    {Weather, Forecast, Umbrella},
    {p_weather, p_forecast, umb_utility})

# umbrella_dn.show()
# umbrella_dn.show(fontsize=15)
```

以下是雨伞决策有 2 个父节点的变体；其他内容没有变化。这很有趣，因为其中一个父节点是不必要的；如果智能体知道天气，它可以忽略预报。

```python
Umbrella2p = DecisionVariable("Umbrella", ["Take", "Leave"], {Forecast,
    Weather}, position=(0.5,0))
umb_utility2p = UtilityTable([Weather, Umbrella2p], {"NoRain":{"Take":20,
    "Leave":100},
    "Rain":{"Take":70,
    "Leave":0}},
    position=(1,0.4))

umbrella_dn2p = DecisionNetwork("Umbrella Decision Network (extra arc)",
    {Weather, Forecast, Umbrella2p},
    {p_weather, p_forecast, umb_utility2p})

# umbrella_dn2p.show()
# umbrella_dn2p.show(fontsize=15)
```

##### 火灾决策网络

图 12.2 的火灾决策网络（显示 `fire_dn.show()` 的结果）表示如下：

```python
boolean = [False, True]
Alarm = Variable("Alarm", boolean, position=(0.25,0.633))
Fire = Variable("Fire", boolean, position=(0.5,0.9))
Leaving = Variable("Leaving", boolean, position=(0.25,0.366))
Report = Variable("Report", boolean, position=(0.25,0.1))
Smoke = Variable("Smoke", boolean, position=(0.75,0.633))
Tamper = Variable("Tamper", boolean, position=(0,0.9))

See_Sm = Variable("See_Sm", boolean, position=(0.75,0.366) )
Chk_Sm = DecisionVariable("Chk_Sm", boolean, {Report}, position=(0.5, 0.366))
Call = DecisionVariable("Call", boolean, {See_Sm,Chk_Sm,Report}, position=(0.75,0.1))

f_ta = Prob(Tamper,[],[0.98,0.02])
f_fi = Prob(Fire,[],[0.99,0.01])
f_sm = Prob(Smoke,[Fire],[[0.99,0.01],[0.1,0.9]])
f_al = Prob(Alarm,[Fire,Tamper], [[[0.9999, 0.0001], [0.15, 0.85]], [[0.01, 0.99], [0.5, 0.5]]])
f_lv = Prob(Leaving,[Alarm],[[0.999, 0.001], [0.12, 0.88]])
f_re = Prob(Report,[Leaving],[[0.99, 0.01], [0.25, 0.75]])
f_ss = Prob(See_Sm,[Chk_Sm,Smoke], [[[1,0],[1,0]],[[1,0],[0,1]]])

ut = UtilityTable([Chk_Sm,Fire,Call],
                  [[[0,-200],[-5000,-200]],[[-20,-220],[-5020,-220]]],
                  position=(1,0.633))

fire_dn = DecisionNetwork("Fire Decision Network",
                          {Tamper,Fire,Alarm,Leaving,Smoke,Call,See_Sm,Chk_Sm,Report},
                          {f_ta,f_fi,f_sm,f_al,f_lv,f_re,f_ss,ut})
# print(ut.to_table())
# fire_dn.show()
# fire_dn.show(fontsize=15)
```

##### 作弊决策网络

以下是图 12.3 作弊决策的表示。请注意，我们保持变量名称简短（少于 8 个字符），以便打印时表格看起来美观。

```python
grades = ['A','B','C','F']
Watched = Variable("Watched", boolean, position=(0,0.9))
Caught1 = Variable("Caught1", boolean, position=(0.2,0.7))
Caught2 = Variable("Caught2", boolean, position=(0.6,0.7))
Punish = Variable("Punish", ["None","Suspension","Recorded"],
                  position=(0.8,0.9))
Grade_1 = Variable("Grade_1", grades, position=(0.2,0.3))
Grade_2 = Variable("Grade_2", grades, position=(0.6,0.3))
Fin_Grd = Variable("Fin_Grd", grades, position=(0.8,0.1))
Cheat_1 = DecisionVariable("Cheat_1", boolean, set(), position=(0,0.5))
#no parents
Cheat_2 = DecisionVariable("Cheat_2", boolean, {Cheat_1,Caught1},
                           position=(0.4,0.5))

p_wa = Prob(Watched,[],[0.7, 0.3])
p_cc1 = Prob(Caught1,[Watched,Cheat_1],[[[1.0, 0.0], [0.9, 0.1]], [[1.0, 0.0], [0.5, 0.5]]])
p_cc2 = Prob(Caught2,[Watched,Cheat_2],[[[1.0, 0.0], [0.9, 0.1]], [[1.0, 0.0], [0.5, 0.5]]])
p_pun = Prob(Punish,[Caught1,Caught2],
             [{"None":0,"Suspension":0,"Recorded":0},
              {"None":0.5,"Suspension":0.4,"Recorded":0.1}],
             [{"None":0.6,"Suspension":0.2,"Recorded":0.2},
              {"None":0.8,"Suspension":0.1,"Recorded":0.1}])
```

# 作弊决策

![](img/4876dd46faf0697561fe235299a6bed6_280_0.png)

图 12.3：作弊决策网络

```python
{"None":0.2,"Suspension":0.3,"Recorded":0.3}])
p_gr1 = Prob(Grade_1,[Cheat_1], [{'A':0.2, 'B':0.3, 'C':0.3, 'F': 0.2},
                                   {'A':0.5, 'B':0.3, 'C':0.2, 'F':0.0}])
p_gr2 = Prob(Grade_2,[Cheat_2], [{'A':0.2, 'B':0.3, 'C':0.3, 'F': 0.2},
                                   {'A':0.5, 'B':0.3, 'C':0.2, 'F':0.0}])
p_fg = Prob(Fin_Grd,[Grade_1,Grade_2],
         {'A':{'A':{'A':1.0, 'B':0.0, 'C': 0.0, 'F':0.0},
               'B': {'A':0.5, 'B':0.5, 'C': 0.0, 'F':0.0},
               'C':{'A':0.25, 'B':0.5, 'C': 0.25, 'F':0.0},
               'F':{'A':0.25, 'B':0.25, 'C': 0.25, 'F':0.25}},
          'B':{'A':{'A':0.5, 'B':0.5, 'C': 0.0, 'F':0.0},
               'B': {'A':0.0, 'B':1, 'C': 0.0, 'F':0.0},
               'C':{'A':0.0, 'B':0.5, 'C': 0.5, 'F':0.0},
               'F':{'A':0.0, 'B':0.25, 'C': 0.5, 'F':0.25}},
          'C':{'A':{'A':0.25, 'B':0.5, 'C': 0.25, 'F':0.0},
               'B': {'A':0.0, 'B':0.5, 'C': 0.5, 'F':0.0},
               'C':{'A':0.0, 'B':0.0, 'C': 1, 'F':0.0},
               'F':{'A':0.0, 'B':0.0, 'C': 0.5, 'F':0.5}},
          'F':{'A':{'A':0.25, 'B':0.25, 'C': 0.25, 'F':0.25},
               'B': {'A':0.0, 'B':0.25, 'C': 0.5, 'F':0.25},
               'C':{'A':0.0, 'B':0.0, 'C': 0.5, 'F':0.5},
               'F':{'A':0.0, 'B':0.0, 'C': 0, 'F':1.0}}})
utc = UtilityTable([Punish,Fin_Grd],
```

![](img/4876dd46faf0697561fe235299a6bed6_281_0.png)

```python
{'None':{'A':100, 'B':90, 'C': 70, 'F':50},
 'Suspension':{'A':40, 'B':20, 'C': 10, 'F':0},
 'Recorded':{'A':70, 'B':60, 'C': 40, 'F':20}},
position=(1,0.5))

cheating_dn = DecisionNetwork("Cheating Decision Network",
        {Punish,Caught2,Watched,Fin_Grd,Grade_2,Grade_1,Cheat_2,Caught1,Cheat_1},
        {p_wa, p_cc1, p_cc2, p_pun, p_gr1, p_gr2,p_fg,utc})

# cheating_dn.show()
# cheating_dn.show(fontsize=15)
```

3 步决策链

以下示例是一个有限阶段的完全可观测马尔可夫决策过程，仅在结束时获得单一奖励（效用）。它之所以有趣，是因为其父节点并未包含所有前驱节点。我们使用的方法在此场景下无需修改即可适用，即使智能体并不依据其所有先前的观测和行动进行决策。`ch3.show()` 的输出如图 12.4 所示。

```python
S0 = Variable('S0', boolean, position=(0,0.5))
D0 = DecisionVariable('D0', boolean, {S0}, position=(1/7,0.1))
S1 = Variable('S1', boolean, position=(2/7,0.5))
```

## 12.1. 决策网络

```python
205 D1 = DecisionVariable('D1', boolean, {S1}, position=(3/7,0.1))
206 S2 = Variable('S2', boolean, position=(4/7,0.5))
207 D2 = DecisionVariable('D2', boolean, {S2}, position=(5/7,0.1))
208 S3 = Variable('S3', boolean, position=(6/7,0.5))
209
210 p_s0 = Prob(S0, [], [0.5,0.5])
211 tr = [[[0.1, 0.9], [0.9, 0.1]], [[0.2, 0.8], [0.8, 0.2]]] # 0 is flip, 1 is keep value
212 p_s1 = Prob(S1, [D0,S0], tr)
213 p_s2 = Prob(S2, [D1,S1], tr)
214 p_s3 = Prob(S3, [D2,S2], tr)
215
216 ch3U = UtilityTable([S3],[0,1], position=(7/7,0.9))
217
218 ch3 = DecisionNetwork("3-chain",
219     {S0,D0,S1,D1,S2,D2,S3},{p_s0,p_s1,p_s2,p_s3,ch3U})
220
221 # ch3.show()
222 # ch3.show(fontsize=15)
```

#### 12.1.2 决策函数

优化函数的输出是一个最优策略、一个决策函数列表，以及该最优策略的期望值。决策函数是针对每个决策变量，根据其父节点所确定的行动。

```python
223 class DictFactor(Factor):
224     """A factor the represents the values using a dictionary"""
225     def __init__(self, *pargs, **kwargs):
226         self.values = {}
227         Factor.__init__(self, *pargs, **kwargs)
228
229     def assign(self, assignment, value):
230         self.values[frozenset(assignment.items())] = value
231
232     def get_value(self, assignment):
233         ass = frozenset(assignment.items())
234         assert ass in self.values, f"assignment {assignment} cannot be evaluated"
235         return self.values[ass]
236
237 class DecisionFunction(DictFactor):
238     def __init__(self, decision, parents):
239         """ A decision function
240         decision is a decision variable
241         parents is a set of variables
242         """
243         self.decision = decision
244         self.parent = parents
```

```python
DictFactor.__init__(self, parents, name=decision.name)
```

#### 12.1.3 决策网络的递归条件算法

一个 `RC_DN` 对象的实例接收一个决策网络。其 `query` 方法使用递归条件算法来计算最优策略的期望效用。`self.opt_policy` 最终会成为最优策略。

```python
# decnNetworks.py — (continued)

import math
from probGraphicalModels import GraphicalModel, InferenceMethod
from probFactors import Factor
from probRC import connected_components

class RC_DN(InferenceMethod):
    """The class that queries graphical models using recursive conditioning
    
    gm is graphical model to query
    """
    
    def __init__(self,gm=None):
        self.gm = gm
        self.cache = {(frozenset(), frozenset()):1}
        ## self.max_display_level = 3
    
    def optimize(self, split_order=None, algorithm=None):
        """computes expected utility, and creates optimal decision
            functions, where
            elim_order is a list of the non-observed non-query variables in gm
            algorithm is the (search algrithm to use). Default is self.rc
        """
        if algorithm is None:
            algorithm = self.rc
        if split_order == None:
            split_order = self.gm.split_order()
        self.opt_policy = {v:DecisionFunction(v, v.parents)
                           for v in self.gm.variables
                           if isinstance(v,DecisionVariable)}
        return algorithm({}, self.gm.factors, split_order)
        
    def show_policy(self):
        print('\n'.join(df.to_table() for df in self.opt_policy.values()))
```

以下是最简单的基于搜索的算法。其时间复杂度与变量数量呈指数关系，因此并非非常实用。然而，它很简单，在学习更复杂的算法之前有助于理解。注意，上述代码并未调用 `rc0`；你需要在上述代码中将 `self.rc` 改为 `self.rc0` 才能使用它。

## 12.1. 决策网络

```python
280    def rc0(self, context, factors, split_order):
281        """simplest search algorithm
282        context is a variable:value dictionary
283        factors is a set of factors
284        split_order is a list of variables in factors that are not in
285            context
286        """
287        self.display(3,"calling rc0,",(context,factors),"with
288            SO",split_order)
289        if not factors:
290            return 1
291        elif to_eval := {fac for fac in factors if
292                fac.can_evaluate(context)}:
293            self.display(3,"rc0 evaluating factors",to_eval)
294            val = math.prod(fac.get_value(context) for fac in to_eval)
295            return val * self.rc0(context, factors-to_eval, split_order)
296        else:
297            var = split_order[0]
298            self.display(3, "rc0 branching on", var)
299            if isinstance(var,DecisionVariable):
300                assert set(context) <= set(var.parents), f"cannot optimize
301                    {var} in context {context}"
302                maxres = -math.inf
303                for val in var.domain:
304                    self.display(3,"In rc0, branching on",var,"=",val)
305                    newres = self.rc0({var:val}|context, factors,
306                        split_order[1:])
307                    if newres > maxres:
308                        maxres = newres
309                        theval = val
310                self.opt_policy[var].assign(context,theval)
311                return maxres
312            else:
313                total = 0
314                for val in var.domain:
315                    total += self.rc0({var:val}|context, factors,
316                        split_order[1:])
317                self.display(3, "rc0 branching on", var,"returning", total)
318                return total
```

我们可以将上述决策网络的优化，与为图模型使用的递归条件算法的改进（第 9.7 节，第 220 页）结合起来。

```python
314    def rc(self, context, factors, split_order):
315        """ returns the number \sum_{split_order} \prod_{factors} given
316            assignments in context
317        context is a variable:value dictionary
318        factors is a set of factors
``````python
split_order 是因子列表中不在上下文中的变量列表
    """
    self.display(3,"calling rc",(context,factors))
    ce = (frozenset(context.items()), frozenset(factors)) # 缓存条目的
        键值
    if ce in self.cache:
        self.display(2,"rc cache lookup",(context,factors))
        return self.cache[ce]
#   if not factors: # 没有因子；在你不使用遗忘和缓存时需要
#   和缓存
    #       return 1
    elif vars_not_in_factors := {var for var in context
                                if not any(var in fac.variables for
                                           fac in factors)}:
        # 遗忘不在任何因子中的变量
        self.display(3,"rc forgetting variables", vars_not_in_factors)
        return self.rc({key:val for (key,val) in context.items()
                        if key not in vars_not_in_factors},
                       factors, split_order)
    elif to_eval := {fac for fac in factors if
                     fac.can_evaluate(context)}:
        # 当所有变量都被赋值时评估因子
        self.display(3,"rc evaluating factors",to_eval)
        val = math.prod(fac.get_value(context) for fac in to_eval)
        if val == 0:
            return 0
        else:
            return val * self.rc(context, {fac for fac in factors if fac
                                          not in to_eval}, split_order)
    elif len(comp := connected_components(context, factors,
                                          split_order)) > 1:
        # 存在不连通的分量
        self.display(2,"splitting into connected components",comp)
        return(math.prod(self.rc(context,f,eo) for (f,eo) in comp))
    else:
        assert split_order, f"split_order为空 rc({context},{factors})"
        var = split_order[0]
        self.display(3, "rc branching on", var)
        if isinstance(var,DecisionVariable):
            assert set(context) <= set(var.parents), f"无法在上下文 {context}
                中优化 {var}"
            maxres = -math.inf
            for val in var.domain:
                self.display(3,"In rc, branching on",var,"=",val)
                newres = self.rc({var:val}|context, factors,
                                 split_order[1:])
                if newres > maxres:
                    maxres = newres
                    theval = val
            self.opt_policy[var].assign(context, theval)
            self.cache[ce] = maxres
            return maxres
        else:
            total = 0
            for val in var.domain:
                total += self.rc({var:val}|context, factors,
                        split_order[1:])
            self.display(3, "rc branching on", var,"returning", total)
            self.cache[ce] = total
            return total
```

以下是运行和优化决策网络的方法：

```
##### 雨伞决策网络
#urc = RC_DN(umbrella_dn)
#urc.optimize(algorithm=urc.rc0) #RC0
#urc.optimize()  #RC
#urc.show_policy()
#rc_fire = RC_DN(fire_dn)
#rc_fire.optimize()
#rc_fire.show_policy()
#rc_cheat = RC_DN(cheating_dn)
#rc_cheat.optimize()
#rc_cheat.show_policy()
#rc_ch3 = RC_DN(ch3)
#rc_ch3.optimize()
#rc_ch3.show_policy()
# rc_ch3.optimize(algorithm=rc_ch3.rc0) # 为什么会发生这种情况？
```

#### 12.1.4 决策网络的变量消除

VE_DN 是用于决策网络的变量消除。*optimize* 方法用于优化所有决策。请注意，*optimize* 需要随机变量和决策变量的合法消除顺序，否则会引发异常。（只有当一个决策节点的所有非父变量都已被消除时，才能对其进行最大化。）

```
from probVE import VE

class VE_DN(VE):
    """决策网络的变量消除"""
    def __init__(self,dn=None):
        """dn 是一个决策网络"""
        VE.__init__(self,dn)
        self.dn = dn

    def optimize(self,elim_order=None,obs={}):
        if elim_order == None:
            elim_order = reversed(self.gm.split_order())
        self.opt_policy = {}
        proj_factors = [self.project_observations(fact,obs)
                        for fact in self.dn.factors]
        for v in elim_order:
            if isinstance(v,DecisionVariable):
                to_max = [fac for fac in proj_factors
                          if v in fac.variables and set(fac.variables) <=
                             v.all_vars]
                assert len(to_max)==1, "非法变量顺序 \
                      "+str(elim_order)+" 在 "+str(v)
                newFac = FactorMax(v, to_max[0])
                self.opt_policy[v]=newFac.decision_fun
                proj_factors = [fac for fac in proj_factors if fac is not
                    to_max[0]]+[newFac]
                self.display(2,"maximizing",v )
                self.display(3,newFac)
            else:
                proj_factors = self.eliminate_var(proj_factors, v)
        assert len(proj_factors)==1,"proj_factors 应该只有一个元素？"
        return proj_factors[0].get_value({})

    def show_policy(self):
        print('\n'.join(df.to_table() for df in self.opt_policy.values()))
```

```python
class FactorMax(TabFactor):
    """通过对因子中的一个变量进行最大化而获得的因子。
    同时构建一个决策函数。这基于 FactorSum。
    """

    def __init__(self, dvar, factor):
        """dvar 是一个决策变量。
        factor 是一个包含 dvar 且仅包含 dvar 的父变量的因子
        """
        self.dvar = dvar
        self.factor = factor
        vars = [v for v in factor.variables if v is not dvar]
        Factor.__init__(self,vars)
        self.values = {}
        self.decision_fun = DecisionFunction(dvar, dvar.parents)

    def get_value(self,assignment):
        """惰性实现：如果已保存，返回保存的值；否则计算它"""
        new_asst = {x:v for (x,v) in assignment.items() if x in self.variables}
        asst = frozenset(new_asst.items())
        if asst in self.values:
            return self.values[asst]
        else:
            max_val = float("-inf") # 负无穷大
            for elt in self.dvar.domain:
                fac_val = self.factor.get_value(assignment|{self.dvar:elt})
                if fac_val>max_val:
                    max_val = fac_val
                    best_elt = elt
            self.values[asst] = max_val
            self.decision_fun.assign(assignment, best_elt)
            return max_val
```

以下是一些示例查询：

```
# 示例查询：
# vf = VE_DN(fire_dn)
# vf.optimize()
# vf.show_policy()

# VE_DN.max_display_level = 3 # 如果你想显示大量细节
# vc = VE_DN(cheating_dn)
# vc.optimize()
# vc.show_policy()

def test(dn):
    rc0dn = RC_DN(dn)
    rc0v = rc0dn.optimize(algorithm=rc0dn.rc0)
    rcdn = RC_DN(dn)
    rcv = rcdn.optimize()
    assert abs(rc0v-rcv)<1e-10, f"rc0 产生 {rc0v}；rc 产生 {rcv}"
    vedn = VE_DN(dn)
    vev = vedn.optimize()
    assert abs(vev-rcv)<1e-10, f"VE_DN 产生 {vev}；RC 产生 {rcv}"
    print(f"单元测试通过。rc0, rc 和 VE 为 {dn} 给出了相同的结果")

if __name__ == "__main__":
    test(fire_dn)
```

### 12.2 马尔可夫决策过程

以下直接表示 **马尔可夫决策过程（MDP）**，而不是像决策网络那样使用递归条件或变量消除代码。

两状态聚会示例（Poole and Mackworth [2023] 中的示例 12.29）：

```
mdpProblem.py — 马尔可夫决策过程的表示
11| import random
12| from display import Displayable
13| from utilities import argmaxd
14|
15| class MDP(Displayable):
16|    """一个马尔可夫决策过程。必须定义：
17|       title 给出 MDP 标题的字符串
18|       states 状态集合（或列表）
19|       actions 动作集合（或列表）
20|       discount 实数值折扣因子
21|    """
22|
23|    def __init__(self, title, states, actions, discount, init=0):
24|        self.title = title
25|        self.states = states
26|        self.actions = actions
27|        self.discount = discount
28|        self.initv = self.V = {s:init for s in self.states}
29|        self.initq = self.Q = {s: {a: init for a in self.actions} for s in
30|                                  self.states}
31|
32|    def P(self,s,a):
33|        """转移概率函数
34|           返回一个字典 {s1:p1}，使得 P(s1 | s,a)=p1。其他概率为零。
35|        """
36|        raise NotImplementedError("P") # 抽象方法
37|
38|    def R(self,s,a):
39|        """奖励函数 R(s,a)
40|           返回在状态 s 执行动作 a 的期望奖励。
41|        """
42|        raise NotImplementedError("R") # 抽象方法
```

```
mdpExamples.py — MDP 示例
11| from mdpProblem import MDP, ProblemDomain, distribution
12| from mdpGUI import GridDomain
13| import matplotlib.pyplot as plt
14|
15| class partyMDP(MDP):
16|    """简单的两状态、两动作聚会 MDP 示例"""
17|    def __init__(self, discount=0.9):
18|        states = {'healthy', 'sick'}
19|        actions = {'relax', 'party'}
20|        MDP.__init__(self, "party MDP", states, actions, discount)
21|
22|    def R(self,s,a):
```

## 12.2. 马尔可夫决策过程

```python
def R(self, s, a):
    """R(s,a)"""
    return {'healthy': {'relax': 7, 'party': 10},
            'sick': {'relax': 0, 'party': 2}}[s][a]

def P(self, s, a):
    """返回一个 {s1:p1} 的字典，使得 P(s1 | s,a)=p1。其他概率为零。"""
    phealthy = {  # P('healthy' | s, a)
        'healthy': {'relax': 0.95, 'party': 0.7},
        'sick': {'relax': 0.5, 'party': 0.1}}[s][a]
    return {'healthy': phealthy, 'sick': 1 - phealthy}
```

`distribution` 类用于表示正在构建的概率分布。概率分布表示为 item:value 字典。在构建时，向字典添加 item:value 需要根据 item 是否已存在于字典中而采取不同的操作。`add_prob` 方法无论 item 是否在字典中都能正常工作。

```python
class distribution(dict):
    """分布是一个 item:prob 字典。
    唯一的新部分是，当添加新的 item:pr 且 item 已存在时，
    值会被累加。
    """
    def __init__(self, d):
        dict.__init__(self, d)

    def add_prob(self, item, pr):
        if item in self:
            self[item] += pr
        else:
            self[item] = pr
        return self
```

#### 12.2.1 问题域

MDP 不包含足够的信息来模拟一个领域，因为

- (a) 奖励和结果状态可能是相关的（例如，在下面的网格领域中，撞墙会导致负奖励和智能体无法移动），并且
- (b) 它表示的是期望奖励（例如，奖励为 1 的期望值与奖励为 100 但概率为 1/100、否则为 0 的期望值相同，但在模拟中它们是不同的）。

问题域将问题表示为从状态和动作到 (state, reward) 对分布的函数结果。这可以是 MDP 的子类，因为它实现了 R 和 P。问题域还指定了初始状态和图形用户界面使用的坐标信息。

```python
class ProblemDomain(MDP):
    """ProblemDomain 实现
    self.result(state, action) -> {(reward, state):probability}。
    其他对的概率为零。
    概率之和必须为 1。
    """
    def __init__(self, title, states, actions, discount,
                 initial_state=None, x_dim=0, y_dim=0,
                 vinit=0, offsets={}):
        """一个领域
        * title 是标题列表
        * states 是状态列表
        * actions 是动作列表
        * discount 是折扣因子
        * initial_state 是智能体开始的状态（用于模拟），如果已知
        * x_dim 和 y_dim 是 GUI 用于在二维中显示状态的维度
        * vinit 是初始值
        * offsets 是一个 {action:(x,y)} 映射，指定动作在 GUI 中的显示方式
        """
        MDP.__init__(self, title, states, actions, discount)
        if initial_state is not None:
            self.state = initial_state
        else:
            self.state = random.choice(states)
        self.vinit = vinit  # 用于重置 v,q 的值
        # 以下用于 GUI：
        self.x_dim = x_dim
        self.y_dim = y_dim
        self.offsets = offsets

    def state2pos(self, state):
        """当显示为网格时，这指定了状态如何映射到 (x,y) 位置。
        默认用于 (x,y) 位置就是状态的领域。
        """
        return state

    def state2goal(self, state):
        """当显示为网格时，这指定了状态如何映射到目标位置。
        默认用于没有目标的领域。
        """
        return None

    def pos2state(self, pos):
        """当显示为网格时，这指定了位置如何映射到状态。
        默认用于 (x,y) 位置就是状态的领域。
        """
        return pos

    def P(self, state, action):
        """转移概率函数
        返回一个 {s1:p1} 的字典，使得 P(s1 | state,action)=p1。
        其他概率为零。
        """
        res = self.result(state, action)
        acc = 1e-6  # 相等性测试的精度
        assert 1 - acc < sum(res.values()) < 1 + acc, f"result({state},{action}) 不是分布，和={sum(res.values())}"
        dist = distribution({})
        for ((r, s), p) in res.items():
            dist.add_prob(s, p)
        return dist

    def R(self, state, action):
        """奖励函数 R(s,a)
        返回在状态 s 下执行动作 a 的期望奖励。
        """
        return sum(r * p for ((r, s), p) in self.result(state, action).items())
```

##### 微型游戏

下一个例子是 Poole 和 Mackworth [2023] 的示例 13.1 和图 13.1 中的微型游戏。状态表示为 (x,y)，其中 x 从左边开始从零计数，y 从底部开始从零向上计数，因此状态 (0,0) 是左下角的状态。动作有 upC（小心向上）、upR（冒险向上）、left（向左）和 right（向右）。（注意，GridDomain 意味着它可以用第 12.2.3 节中的 MDP GUI 显示）。

```python
# mdpExamples.py --- (续)
class MDPtiny(ProblemDomain, GridDomain):
    def __init__(self, discount=0.9):
        x_dim = 2  # x 维度
        y_dim = 3
        ProblemDomain.__init__(self,
            "Tiny MDP",  # 标题
            [(x, y) for x in range(x_dim) for y in range(y_dim)],  # 状态
            ['right', 'upC', 'left', 'upR'],  # 动作
            discount,
            x_dim=x_dim, y_dim=y_dim,
            offsets={'right': (0.25, 0), 'upC': (0, -0.25), 'left': (-0.25, 0),
                     'upR': (0, 0.25)}
            )

    def result(self, state, action):
        """返回一个 {(r,s):p} 的字典，其中 p 是奖励 r、状态 s 的概率。
        状态是一个 (x,y) 对。
        """
        (x, y) = state
        right = (-x, (1, y))  # 如果 x 是 1，则奖励为 -1
        left = (0, (0, y)) if x == 1 else [(-1, (0, 0)), (-100, (0, 1)),
                (10, (0, 0))][y]
        up = (0, (x, y + 1)) if y < 2 else (-1, (x, y))
        if action == 'right':
            return {right: 1}
        elif action == 'upC':
            (r, s) = up
            return {(r - 1, s): 1}
        elif action == 'left':
            return {left: 1}
        elif action == 'upR':
            return distribution({left:
                0.1}).add_prob(right, 0.1).add_prob(up, 0.8)
            # 练习：return {left: 0.1, right: 0.1,
            #     up: 0.8} 有什么问题？

# 要显示 GUI，请执行
# MDPtiny().viGUI()
```

##### 网格世界

这是 Poole 和 Mackworth [2023] 示例 12.30 的领域，如图 12.5 所示。状态表示为 $(x,y)$，其中 $x$ 从左边开始从零计数，$y$ 从底部开始从零向上计数，因此状态 $(0,0)$ 是左下角。

```python
class grid(ProblemDomain, GridDomain):
    """ x_dim * y_dim 网格，带有奖励状态"""
    def __init__(self, discount=0.9, x_dim=10, y_dim=10):
        ProblemDomain.__init__(self,
            "Grid World",
            [(x, y) for x in range(y_dim) for y in range(y_dim)],  # 状态
            ['up', 'down', 'right', 'left'],  # 动作
            discount,
            x_dim=x_dim, y_dim=y_dim,
            offsets={'right': (0.25, 0), 'up': (0, 0.25), 'left': (-0.25, 0),
                     'down': (0, -0.25)})
        self.rewarding_states = {(3, 2): -10, (3, 5): -5, (8, 2): 10, (7, 7): 3}
        self.fling_states = {(8, 2), (7, 7)}  # 假设是
            # rewarding_states 的子集

    def intended_next(self, s, a):
        """返回方向 a 上的 (reward, state)。
        这是智能体如果按照其 intended_direction（它以概率 0.7 这样做）行动时最终会到达的位置。
        """
        (x, y) = s
        if a == 'up':
            return (0, (x, y + 1)) if y + 1 < self.y_dim else (-1, (x, y))
        if a == 'down':
            return (0, (x, y - 1)) if y > 0 else (-1, (x, y))
        if a == 'right':
            return (0, (x + 1, y)) if x + 1 < self.x_dim else (-1, (x, y))
        if a == 'left':
            return (0, (x - 1, y)) if x > 0 else (-1, (x, y))

    def result(self, s, a):
        """返回一个 {(r,s):p} 的字典，其中 p 是奖励 r、状态 s 的概率。
        状态是一个 (x,y) 对。
        """
        r0 = self.rewarding_states[s] if s in self.rewarding_states else 0
        if s in self.fling_states:
            return {(r0, (0, 0)): 0.25, (r0, (self.x_dim - 1, 0)): 0.25,
                    (r0, (0, self.y_dim - 1)): 0.25,
                    (r0, (self.x_dim - 1, self.y_dim - 1)): 0.25}
        dist = distribution({})
        for a1 in self.actions:
            (r1, s1) = self.intended_next(s, a1)
            rs = (r1 + r0, s1)
            p = 0.7 if a1 == a else 0.1
```## 怪物游戏

这是针对图13.1（来自Poole和Mackworth [2023]的示例13.2）中所示游戏的描述。

```python
class Monster_game(ProblemDomain, GridDomain):

    vwalls = [(0,3), (0,4), (1,4)] # 这些位置右侧的垂直墙壁
    crash_reward = -1

    prize_locs = [(0,0), (0,4), (4,0), (4,4)]
    prize_apears_prob = 0.3
    prize_reward = 10

    monster_locs = [(0,1), (1,1), (2,3), (3,1), (4,2)]
    monster_appears_prob = 0.4
    monster_reward_when_damaged = -10
    repair_stations = [(1,4)]

    def __init__(self, discount=0.9):
        x_dim = 5
        y_dim = 5
        # 显示哪些损坏和奖品状态
        ProblemDomain.__init__(self,
            "Monster Game",
            [(x,y,damaged,prize)
             for x in range(x_dim)
             for y in range(y_dim)
             for damaged in [False,True]
             for prize in [None]+self.prize_locs], #状态
            ['up', 'down', 'right', 'left'], #动作
            discount,
            x_dim = x_dim, y_dim = y_dim,
            offsets = {'right':(0.25,0), 'up':(0,0.25), 'left':(-0.25,0),
                       'down':(0,-0.25)})
        self.state = (2,2,False,None)

    def intended_next(self,xy,a):
        """返回在方向a上的（奖励，(x,y)）。
        这是智能体若按预期方向移动（它以0.7的概率这样做）将最终到达的位置。
        """
        (x,y) = xy # 原始x-y位置
        if a=='up':
            return (0, (x,y+1)) if y+1 < self.y_dim else \
                   (self.crash_reward, (x,y))
        if a=='down':
            return (0, (x,y-1)) if y > 0 else (self.crash_reward, (x,y))
        if a=='right':
            if (x,y) in self.vwalls or x+1==self.x_dim: # 撞墙
                return (self.crash_reward, (x,y))
            else:
                return (0, (x+1,y))
        if a=='left':
            if (x-1,y) in self.vwalls or x==0: # 撞墙
                return (self.crash_reward, (x,y))
            else:
                return (0, (x-1,y))

    def result(self,s,a):
        """返回一个字典 {(r,s):p}，其中 p 是奖励 r 和状态 s 的概率。
        状态是一个 (x,y) 对。
        """
        (x,y,damaged,prize) = s
        dist = distribution({})
        for a1 in self.actions: # 可能的结果
            mp = 0.7 if a1==a else 0.1
            mr,(xn,yn) = self.intended_next((x,y),a1)
            if (xn,yn) in self.monster_locs:
                if damaged:
                    dist.add_prob((mr+self.monster_reward_when_damaged,(xn,yn,True,prize)),
                        mp*self.monster_appears_prob)
                dist.add_prob((mr,(xn,yn,True,prize)),
                    mp*(1-self.monster_appears_prob))
            else:
                dist.add_prob((mr,(xn,yn,True,prize)),
                    mp*self.monster_appears_prob)
                dist.add_prob((mr,(xn,yn,False,prize)),
                    mp*(1-self.monster_appears_prob))
            elif (xn,yn) == prize:
                dist.add_prob((mr+self.prize_reward,(xn,yn,damaged,None)),
                    mp)
            elif (xn,yn) in self.repair_stations:
                dist.add_prob((mr,(xn,yn,False,prize)), mp)
            else:
                dist.add_prob((mr,(xn,yn,damaged,prize)), mp)
        if prize is None:
            res = distribution({})
            for (r,(x2,y2,d,p2)),p in dist.items():
                res.add_prob((r,(x2,y2,d,None)),
                    p*(1-self.prize_apears_prob))
                for pz in self.prize_locs:
                    res.add_prob((r,(x2,y2,d,pz)),
                        p*self.prize_apears_prob/len(self.prize_locs))
            return res
        else:
            return dist

    def state2pos(self, state):
        """当显示为网格时，此方法指定如何将状态映射到 (x,y) 位置。
        默认用于状态就是 (x,y) 位置的领域。
        """
        (x,y,d,p) = state
        return (x,y)

    def pos2state(self, pos):
        """当显示为网格时，此方法指定如何将状态映射到 (x,y) 位置。
        """
        (x,y) = pos
        (xs, ys, damaged, prize) = self.state
        return (x, y, damaged, prize)

    def state2goal(self,state):
        """目标的位置 (x,y)
        """
        (x, y, damaged, prize) = state
        return prize

# 查看价值迭代：
# mg = Monster_game()
# mg.viGUI() # 然后运行 vi 几次
# 要查看其他状态，退出 GUI
# mg.state = (2,2,True,(4,4)) # 或其他损坏/奖品状态
# mg.viGUI()
```

## 12.2. 马尔可夫决策过程

#### 12.2.2 价值迭代

以下实现了马尔可夫决策过程的价值迭代。
Q函数表示为一个字典，因此 Q[s][a] 是在状态 s 下执行动作 a 的值。值函数表示为一个字典，因此 V[s] 是状态 s 的值。策略 π 表示为一个字典，其中 pi[s]（s 是一个状态）返回该动作。
注意，以下定义将 vi 作为 MDP 的一个方法。

```python
def vi(self, n):
    """执行 n 次价值迭代，更新值函数 self.V。
    返回一个 Q函数、值函数、策略。
    """
    self.display(3,f"calling vi({n})")
    for i in range(n):
        self.Q = {s: {a: self.R(s,a)
                      +self.discount*sum(p1*self.V[s1]
                                        for (s1,p1) in
                                        self.P(s,a).items())
                   for a in self.actions}
                 for s in self.states}
        self.V = {s: max(self.Q[s][a] for a in self.actions)
                  for s in self.states}
        self.pi = {s: argmaxd(self.Q[s])
                   for s in self.states}
    return self.Q, self.V, self.pi

MDP.vi = vi
```

以下展示如何使用它。

```python
## 测试价值迭代
# 尝试以下操作：
# pt = partyMDP(discount=0.9)
# pt.vi(1)
# pt.vi(100)
# partyMDP(discount=0.99).vi(100)
# partyMDP(discount=0.4).vi(100)

# gr = grid(discount=0.9)
# gr.viGUI()
# q,v,pi = gr.vi(100)
# q[(7,2)]
```

#### 12.2.3 网格域的价值迭代图形用户界面

网格域（GridDomain）是一种状态可以映射到 (x,y) 位置，动作可以映射到上、下、左、右的域。它们很特殊，因为有 viGUI() 方法可以与它们交互。这要求定义以下值/方法：

- self.x_dim 和 self.y_dim 定义网格的尺寸（因此状态是 (x,y)，其中 0 ≤ x < self.x_dim 且 0 ≤ y < self.y_dim）。
- self.state2pos(state) 给出状态的 (x,y) 位置。默认情况下，状态就是 (x,y) 位置。
- self.state2goal(state) 给出状态中目标的 (x,y) 位置。默认是 None。
- self.pos2state(pos)，其中 pos 是一个 (x,y) 对，给出显示在 (x,y) 位置的状态。当状态包含比 (x,y) 对更多的信息时，额外信息取自 self.state。
- self.offsets[a] 定义显示动作 a 的位置，作为显示 Q 值时动作 a 的 (x,y) 偏移量。

```python
import matplotlib.pyplot as plt
from matplotlib.widgets import Button, CheckButtons, TextBox
from mdpProblem import MDP

class GridDomain(object):

    def viGUI(self):
        #plt.ion()  # 交互模式
        fig,self.ax = plt.subplots()
        plt.subplots_adjust(bottom=0.2)
        stepB = Button(plt.axes([0.8,0.05,0.1,0.075]), "步进")
        stepB.on_clicked(self.on_step)
        resetB = Button(plt.axes([0.65,0.05,0.1,0.075]), "重置")
        resetB.on_clicked(self.on_reset)
        self.qcheck = CheckButtons(plt.axes([0.2,0.05,0.35,0.075]),
                                   ["显示 Q 值","显示策略"])
        self.qcheck.on_clicked(self.show_vals)
        self.font_box = TextBox(plt.axes([0.1,0.05,0.05,0.075]),"字体:",
                               textalignment="center")
        self.font_box.on_submit(self.set_font_size)
        self.font_box.set_val(str(plt.rcParams['font.size']))
        self.show_vals(None)
        plt.show()

    def set_font_size(self, s):
        plt.rcParams.update({'font.size': eval(s)})
``````python
def show_vals(self,event):
    self.ax.cla() # 清除坐标轴

    array = [[self.V[self.pos2state((x,y))] for x in range(self.x_dim)]
                for y in range(self.y_dim)]
    self.ax.pcolormesh([x-0.5 for x in range(self.x_dim+1)],
                        [y-0.5 for y in range(self.y_dim+1)],
                        array, edgecolors='black',cmap='summer')
        # 关于 cmap 参见
        https://matplotlib.org/stable/tutorials/colors/colormaps.html
    if self.qcheck.get_status()[1]: # "显示策略"
        for x in range(self.x_dim):
            for y in range(self.y_dim):
                state = self.pos2state((x,y))
                maxv = max(self.Q[state][a] for a in self.actions)
                for a in self.actions:
                    if self.Q[state][a] == maxv:
                        # 在适当方向绘制箭头
                        xoff, yoff = self.offsets[a]
                        self.ax.arrow(x,y,xoff*2,yoff*2,
                                    color='red',width=0.05, head_width=0.2,
                                    length_includes_head=True)
    if self.qcheck.get_status()[0]: # "显示 Q 值"
        self.show_q(event)
    else:
        self.show_v(event)
    self.ax.set_xticks(range(self.x_dim))
    self.ax.set_xticklabels(range(self.x_dim))
    self.ax.set_yticks(range(self.y_dim))
    self.ax.set_yticklabels(range(self.y_dim))
    plt.draw()

def on_step(self,event):
    self.step()
    self.show_vals(event)

def step(self):
    """默认步骤是值迭代的一个步骤"""
    self.vi(1)

def show_v(self,event):
    """显示值函数"""
    for x in range(self.x_dim):
        for y in range(self.y_dim):
            state = self.pos2state((x,y))
            self.ax.text(x,y,"{:.2f}".format(val=self.V[state]),ha='center')

def show_q(self,event):
    """显示 Q 值"""
    for x in range(self.x_dim):
        for y in range(self.y_dim):
            state = self.pos2state((x,y))
            for a in self.actions:
                xoff, yoff = self.offsets[a]
                self.ax.text(x+xoff,y+yoff,
                        "{val:.2f}".format(val=self.Q[state][a]),ha='center')

def on_reset(self,event):
    self.V = {s:self.vinit for s in self.states}
    self.Q = {s:{a: self.vinit for a in self.actions} for s in
              self.states}
    self.show_vals(event)

# 要使用 GUI 可执行以下部分操作：
# python -i mdpExamples.py
# MDPTiny(discount=0.9).viGUI()
# grid(discount=0.9).viGUI()
# Monster_game(discount=0.9).viGUI()
```

图 12.7 展示了微型域的用户界面，该界面可通过 `MDPTiny(discount=0.9).viGUI()` 获得，调整其大小，勾选“显示 Q 值”和“显示策略”，并多次点击“步进”。

```
要在课堂上运行演示，请执行：
% python -i mdpExamples.py
MDPTiny(discount=0.9).viGUI()
```

图 12.8 展示了网格域的用户界面，该界面可通过 `grid(discount=0.9).viGUI()` 获得，调整其大小，勾选“显示 Q 值”和“显示策略”，并多次点击“步进”。

练习 12.1 先计算 $q$ 再计算 $v$ 可能看起来浪费空间，因为我们不需要存储 $q$ 来计算值函数或策略。修改算法，使其在每次迭代中遍历一次状态和动作，并且只存储值函数和策略。请注意，为了获得与之前相同的结果，你需要确保在计算中使用 $v$ 的先前值而非当前值。使用 $v$ 的当前值会损害算法还是使其更好（在趋近真实值函数方面）？

#### 12.2.4 异步值迭代

此实现异步值迭代，存储 Q 值。

![](img/4876dd46faf0697561fe235299a6bed6_302_0.png)

图 12.7：微型示例的界面，经过若干步后。每个矩形代表一个状态。每个矩形内包含该状态的 4 个 Q 值。最左边的数字对应向左动作；最右边的数字对应向右动作；最上方的数字对应向上风险动作；最下方的数字对应向上保守动作。箭头指向具有最大 Q 值的动作。加载 `mdpExamples.py` 后使用 `MDPtiny().viGUI()`

# 12. 不确定性下的规划

![](img/4876dd46faf0697561fe235299a6bed6_303_0.png)

- 显示 Q 值
- 显示策略
- 重置
- 步进

图 12.8：网格示例的界面，经过若干步后。每个矩形代表一个状态。每个矩形内包含该状态的 4 个 Q 值。最左边的数字对应向左动作；最右边的数字对应向右动作；最上方的数字对应向上动作；最下方的数字对应向下动作。箭头指向具有最大 Q 值的动作。来自 `grid(discount=0.9).viGUI()`

Q 函数表示为 `q[s][a]`，即执行索引为 `a` 的动作在状态索引 `s` 时的值。

注意以下代码定义了 `avi` 作为 `MDP` 的一个方法。

```python
def avi(self,n):
        states = list(self.states)
        actions = list(self.actions)
        for i in range(n):
            s = random.choice(states)
            a = random.choice(actions)
            self.Q[s][a] = (self.R(s,a) + self.discount *
                            sum(p1 * max(self.Q[s1][a1]
                                        for a1 in self.actions)
                            for (s1,p1) in self.P(s,a).items())))
        return self.Q

MDP.avi = avi
```

以下展示了如何使用 `avi`。

```python
## 测试异步值迭代
# 尝试以下操作：
# pt = partyMDP(discount=0.9)
# pt.avi(10)
# pt.vi(1000)

# gr = grid(discount=0.9)
# q = gr.avi(100000)
# q[(7,2)]

def test_MDP(mdp, discount=0.9, eps=0.01):
    """测试 MDP 类 mdp 的 vi 和 avi 是否给出相同答案
    """
    mdp1 = mdp(discount=discount)
    q1,v1,pi1 = mdp1.vi(100)
    mdp2 = mdp(discount=discount)
    q2 = mdp2.avi(1000)
    same = all(abs(q1[s][a]-q2[s][a]) < eps
               for s in mdp1.states
               for a in mdp1.actions)
    assert same, "vi 和 avi 不同：\n{q1}\n{q2}"
    print(f"通过单元测试。对于 {mdp1.title}，vi 和 avi 得到相同结果")

if __name__ == "__main__":
    test_MDP(partyMDP)
```

> 练习 12.2 实现存储 V 值而非 Q 值的值迭代。它是否比存储 Q 值效果更好？（“更好”可能意味着什么？）

**练习 12.3** 在异步值迭代中，尝试多种不同的方式来选择要更新的状态和动作（例如，遍历状态-动作对，随机选择它们）。注意最佳方式可能是确定哪些状态的 Q 值变化最大，然后更新前面的状态，但这实现起来并不那么直接，因为你需要找到那些前面的状态。

# 第 13 章

## 强化学习

### 13.1 表示智能体与环境

强化学习智能体和环境是第 2.1 节通用智能体架构的实例，其中感知是奖励-状态对。*状态*是世界状态；这是完全可观察的假设。具体而言：

- 智能体实现 `select_action` 方法，该方法接受奖励（和环境状态）并返回下一个动作（并更新智能体的状态）。
- 环境实现 `do` 方法，该方法接受动作并返回奖励和所得环境状态的对。

这些被链接在一起以模拟系统。
这遵循第 2.1 节的架构；这里的感知是状态。模拟通过调用智能体方法 `initial_action(state)` 开始，该方法通常是记住状态并返回一个随机动作。

#### 13.1.1 环境

环境有参与智能体角色的名称。在本章中，我们假设是单个智能体，这用作环境的名称。

```python
import random
import math
from display import Displayable
```from agents import Agent, Environment
from utilities import select_from_dist, argmaxe, argmaxd, flip

class RL_env(Environment):
    def __init__(self, name, actions, state):
        """根据给定的名称、动作列表和初始状态创建一个环境"""
        self.name = name     # 智能体扮演的角色
        self.actions = actions # 所有动作的列表
        self.state = state     # 初始状态
        self.reward = None     # 上一次获得的奖励

    # 必须实现 do(action)->(reward,state)

#### 13.1.2 智能体

class RL_agent(Agent):
    """一个强化学习智能体
    具有感知(s, r)，其中s是某个状态，r是真实的奖励
    """
    def __init__(self, actions):
        self.actions = actions

    def initial_action(self, env_state):
        """返回初始动作，并记住状态和动作。
        初始时随机行动。
        可以被重写以初始化数据结构（因为此时智能体已经知道了一个状态）。
        """
        self.state = env_state
        self.action = random.choice(self.actions)
        return self.action

    def select_action(self, reward, state):
        """
        根据奖励和下一个状态选择动作。
        将动作记录在 self.action 中。
        此方法实现了"随机行动"，应该被重写！
        """
        self.reward = reward
        self.action = random.choice(self.actions)
        return self.action

    def v(self, state):
        "v 用于图形用户界面；智能体也必须实现 q() 方法"
        return max(self.q(state,a) for a in self.actions)

#### 13.1.3 模拟环境-智能体交互

智能体与环境之间的交互由一个模拟器调解，该模拟器轮流调用它们。下面的 `Simulate` 类类似于第 2.1 节的 `Simulate`，区别在于它由 `agent.initial_action(state)` 初始化。

import matplotlib.pyplot as plt

class Simulate(Displayable):
    """模拟智能体与环境之间在 n 个时间步长内的交互。
    返回一个由智能体状态和环境状态组成的元组。
    """
    def __init__(self, agent, environment):
        self.agent = agent
        self.env = environment
        self.reward_history = [] # 用于绘图
        self.step = 0
        self.sum_rewards = 0

    def start(self):
        self.action = self.agent.initial_action(self.env.state)
        return self

    def go(self, n):
        for i in range(n):
            self.step += 1
            (reward,state) = self.env.do(self.action)
            self.display(2,f"step={self.step} reward={reward}, state={state}")
            self.sum_rewards += reward
            self.reward_history.append(reward)
            self.action = self.agent.select_action(reward,state)
            self.display(2,f"    action={self.action}")
        return self

以下图表绘制了模拟过程中累计奖励随时间步变化的函数。

    def plot(self, label=None, step_size=None, xscale='linear'):
        """
        绘制模拟中的奖励历史。
        label 是图表的标签。
        step_size 是每个绘制点之间的时间步数。
        xscale 是 'log' 或 'linear'。

        返回累计奖励总和。
        """
        if step_size is None: # 对于长时间模拟（> 999），仅绘制部分点
            step_size = max(1,len(self.reward_history)//500)
        if label is None:
            label = self.agent.method
        plt.ion()
        plt.xscale(xscale)
        plt.xlabel("step")
        plt.ylabel("Sum of rewards")
        sum_history, sum_rewards = acc_rews(self.reward_history, step_size)
        plt.plot(range(0,len(self.reward_history),step_size), sum_history,
                 label=label)
        plt.legend()
        plt.draw()
        return sum_rewards

def acc_rews(rews,step_size):
    """返回对值进行滚动求和的结果，每隔 step_size 采样一次，以及总和"""
    acc = []
    sumr = 0; i=0
    for e in rews:
        sumr += e
        i += 1
        if (i%step_size == 0): acc.append(sumr)
        return acc, sumr

#### 13.1.4 派对环境

这是一个简单的 2 状态、2 动作决策定义，决定是去派对还是放松（出自 Poole 和 Mackworth [2023] 的例 12.29）。（与第 290 页的 MDP 表示法比较）

#_________________rlExamples.py — 一些强化学习环境示例________________
from rlProblem import RL_env
class Party_env(RL_env):
    def __init__(self):
        RL_env.__init__(self, "Party Decision", ["party", "relax"],
                        "healthy")

    def do(self, action):
        """根据智能体执行的动作更新状态。
        返回奖励, 状态。
        """
        if self.state=="healthy":
            if action=="party":
                self.state = "healthy" if flip(0.7) else "sick"
                self.reward = 10
            else: # action=="relax"
                self.state = "healthy" if flip(0.95) else "sick"
                self.reward = 7
        else: # self.state=="sick"
            if action=="party":
                self.state = "healthy" if flip(0.1) else "sick"
                self.reward = 2
            else:
                self.state = "healthy" if flip(0.5) else "sick"
                self.reward = 0
        return self.reward, self.state

#### 13.1.5 基于问题领域的环境

`Env_from_ProblemDomain` 接收一个 ProblemDomain（第 291 页），并构建一个可用于强化学习者的环境。

如第 12.2.1 节所述，MDP 的表示法不包含足够信息来模拟系统，因为它丢失了奖励与结果状态之间的任何依赖关系（例如，撞墙和获得负奖励可能是相关的），并且只表示奖励的期望值，而不是它们的分布方式。`ProblemDomain` 类定义了 `result` 方法，将状态和动作映射到（奖励，状态）对上的分布。

class Env_from_ProblemDomain(RL_env):
    def __init__(self, prob_dom):
        RL_env.__init__(self, prob_dom.title, prob_dom.actions,
                        prob_dom.state)
        self.problem_domain = prob_dom
        self.state = prob_dom.state
        self.x_dim = prob_dom.x_dim
        self.y_dim = prob_dom.y_dim
        self.offsets = prob_dom.offsets
        self.state2pos = self.problem_domain.state2pos
        self.state2goal = self.problem_domain.state2goal
        self.pos2state = self.problem_domain.pos2state

    def do(self, action):
        """根据智能体执行的动作更新状态。
        返回状态, 奖励。
        """
        (self.reward, self.state) = \
            select_from_dist(self.problem_domain.result(self.state, action))
        self.problem_domain.state = self.state
        self.display(2,f"do({action} -> ({self.reward}, {self.state})")
        return (self.reward,self.state)

![](img/4876dd46faf0697561fe235299a6bed6_311_0.png)

图 13.1：怪物游戏

#### 13.1.6 怪物游戏环境

此环境用于图 13.1 所示的游戏（Poole 和 Mackworth [2023] 的例 13.2）。这是对第 12.2.1 节表示法（定义了奖励-状态对的分布）的一种替代表示。它直接构建了一个模拟器，可能更容易理解或适应新环境。

import random
from utilities import flip
from rlProblem import RL_env

class Monster_game_env(RL_env):
    x_dim = 5
    y_dim = 5
    
    vwalls = [(0,3), (0,4), (1,4)] # 这些位置右侧的垂直墙
    hwalls = [] # 未实现
    crashed_reward = -1
    
    prize_locs = [(0,0), (0,4), (4,0), (4,4)]
    prize_apears_prob = 0.3
    prize_reward = 10
    
    monster_locs = [(0,1), (1,1), (2,3), (3,1), (4,2)]
    monster_appears_prob = 0.4
    monster_reward_when_damaged = -10
    repair_stations = [(1,4)]
    
    actions = ["up","down","left","right"]

    def __init__(self):
        # 状态：
        self.x = 2
        self.y = 2
        self.damaged = False
        self.prize = None
        # 统计信息
        self.number_steps = 0
        self.accumulated_rewards = 0 # 已获得奖励的总和
        self.min_accumulated_rewards = 0
        self.min_step = 0
        self.zero_crossing = 0
        RL_env.__init__(self, "Monster Game", self.actions, (self.x,
            self.y, self.damaged, self.prize))
        self.display(2,"","Step","Tot Rew","Ave Rew",sep="\t")

    def do(self,action):
        """根据智能体执行的动作更新状态。
        返回奖励, 状态。
        """
        assert action in self.actions, f"Monster game, unknown action: {action}"
        self.reward = 0.0
        # 奖励可能出现：
        if self.prize is None and flip(self.prize_apears_prob):
            self.prize = random.choice(self.prize_locs)
        # 动作可能有噪声
        if flip(0.4):
            actual_direction = random.choice(self.actions)
        else:
            actual_direction = action
        # 根据实际方向建模动作
        if actual_direction == "right":
            if self.x==self.x_dim-1 or (self.x,self.y) in self.vwalls:
                self.reward += self.crashed_reward
            else:
                self.x += 1
        elif actual_direction == "left":
            if self.x==0 or (self.x-1,self.y) in self.vwalls:
                self.reward += self.crashed_reward
            else:
                self.x += -1
        elif actual_direction == "up":
            if self.y==self.y_dim-1:
                self.reward += self.crashed_reward
            else:
                self.y += 1
        elif actual_direction == "down":
            if self.y==0:```python
self.reward += self.crashed_reward
        else:
            self.y += -1
    else:
        raise RuntimeError(f"unknown_direction: {actual_direction}")

    # 怪物
    if (self.x,self.y) in self.monster_locs and \
        flip(self.monster_appears_prob):
        if self.damaged:
            self.reward += self.monster_reward_when_damaged
        else:
            self.damaged = True
    if (self.x,self.y) in self.repair_stations:
        self.damaged = False

    # 奖励
    if (self.x,self.y) == self.prize:
        self.reward += self.prize_reward
        self.prize = None

    # 统计信息
    self.number_steps += 1
    self.accumulated_rewards += self.reward
    if self.accumulated_rewards < self.min_accumulated_rewards:
        self.min_accumulated_rewards = self.accumulated_rewards
        self.min_step = self.number_steps
    if self.accumulated_rewards > 0 and \
        self.reward > self.accumulated_rewards:
        self.zero_crossing = self.number_steps
    self.display(2, "", self.number_steps, self.accumulated_rewards,
                 self.accumulated_rewards / self.number_steps, sep="\t")

    return self.reward, (self.x, self.y, self.damaged, self.prize)
```

以下方法被GUI（第13.7节，第334页）使用，以便显示状态。

```python
##### 用于GUI
def state2pos(self, state):
    """状态对应的(x,y)位置
    """
    (x, y, damaged, prize) = state
    return (x,y)

def state2goal(self, state):
    """目标对应的(x,y)位置
    """
    (x, y, damaged, prize) = state
    return prize

def pos2state(self, pos):
    """(x,y)位置对应的状态。
    GUI中不显示损坏状态和奖品信息。
    """
    (x,y) = pos
    return (x, y, self.damaged, self.prize)
```

### 13.2 Q学习

> 要运行Q学习演示，请在“aipython”文件夹中加载“rlQLearner.py”，并将该文件底部的示例查询复制粘贴到命令行运行。

```python
import random
import math
from display import Displayable
from utilities import argmaxe, argmaxd, flip
from rlProblem import RL_agent, epsilon_greedy, ucb

class Q_learner(RL_agent):
    """一个Q学习智能体，其
    信念状态包含：
        state 是上一个状态（由RL_agent初始化）
        q 是一个 {(state,action):value} 字典
        visits 是一个 {(state,action):n} 字典，n是动作在该状态执行的次数
        acc_rewards 是累积奖励
    """

    def __init__(self, role, actions, discount,
                 exploration_strategy=epsilon_greedy, es_kwargs={},
                 alpha_fun=lambda _:0.2,
                 Qinit=0, method="Q_learner"):
        """
        role 是智能体的角色（例如，在游戏中）
        actions 是智能体可以执行的动作集合
        discount 是折扣因子
        exploration_strategy 是探索函数，默认是
            "epsilon_greedy"
        es_kwargs 是探索函数的额外参数
        alpha_fun 是一个根据访问次数计算alpha值的函数
        Qinit 是初始Q值
        method 是实现该角色所使用的方法（用于绘图）
        """
        RL_agent.__init__(self, actions)
        self.role = role
        self.discount = discount
        self.exploration_strategy = exploration_strategy
        self.es_kwargs = es_kwargs
        self.alpha_fun = alpha_fun
        self.Qinit = Qinit
        self.method = method
        self.acc_rewards = 0
        self.Q = {}
        self.visits = {}

    def initial_action(self, state):
        """ 返回初始动作；随机选择
        初始化数据结构
        """
        self.state = state
        self.Q[state] = {act:self.Qinit for act in self.actions}
        self.visits[state] = {act:0 for act in self.actions}
        self.action = self.exploration_strategy(state, self.Q[state],
                                                self.visits[state],**self.es_kwargs)
        self.display(2, f"初始状态: {state} 动作 {self.action}")
        self.display(2,"s\ta\tr\ts\'\tQ")
        return self.action

    def select_action(self, reward, next_state):
        """根据奖励和下一个状态，选择下一个要执行的动作"""
        if next_state not in self.visits: # 下一个状态从未见过
            self.Q[next_state] = {act:self.Qinit for act in self.actions}
            self.visits[next_state] = {act:0 for act in self.actions}
        self.visits[self.state][self.action] +=1
        alpha = self.alpha_fun(self.visits[self.state][self.action])
        self.Q[self.state][self.action] += alpha*(
            reward
            + self.discount * max(self.Q[next_state].values())
            - self.Q[self.state][self.action])
        self.display(2,self.state, self.action, reward, next_state,
                     self.Q[self.state][self.action], sep='\t')
        self.action = self.exploration_strategy(next_state,
            self.Q[next_state],
            self.visits[next_state],**self.es_kwargs)
        self.state = next_state
        self.display(3,f"智能体 {self.role} 在状态 {self.state} 执行动作 {self.action}")
        return self.action
```

GUI假设了 $q(s,a)$ 和 $v(s)$ 函数：

```python
# rlQLearner.py — （续）

def q(self, s, a):
    if s in self.Q and a in self.Q[s]:
        return self.Q[s][a]
    else:
        return self.Qinit

def v(self, s):
    if s in self.Q:
        return max(self.Q[s].values())
    else:
        return self.Qinit
```

SARSA与Q学习的唯一区别在于动作选择。SARSA更改了3行代码：

```python
# rlQLearner.py — （续）

class SARSA(Q_learner):
    def __init__(self, *args, **nargs):
        Q_learner.__init__(self, *args, **nargs)
        self.method = "SARSA"

    def select_action(self, reward, next_state):
        """根据奖励和下一个状态，选择下一个要执行的动作"""
        if next_state not in self.visits: # 下一个状态从未见过
            self.Q[next_state] = {act:self.Qinit for act in self.actions}
            self.visits[next_state] = {act:0 for act in self.actions}
        self.visits[self.state][self.action] +=1
        alpha = self.alpha_fun(self.visits[self.state][self.action])
        next_action = self.exploration_strategy(next_state,
            self.Q[next_state],
            self.visits[next_state],**self.es_kwargs)
        self.Q[self.state][self.action] += alpha*(
            reward
            + self.discount * self.Q[next_state][next_action]
            - self.Q[self.state][self.action])
        self.display(2,self.state, self.action, reward, next_state,
            self.Q[self.state][self.action], sep='\t')
        self.state = next_state
        self.action = next_action
        self.display(3,f"智能体 {self.role} 在状态 {self.state} 执行动作 {self.action}")
        return self.action
```

#### 13.2.1 探索策略

定义了两种探索策略：ε-贪心和UCB。

通常，一个探索策略接受两个参数，以及一些根据策略而定的可选参数。

- *state* 是选择动作所处的状态
- *Qs* 是一个为该状态提供的{动作 : *q值*}字典
- *Vs* 是一个为当前状态提供的{动作 : *访问次数*}字典；其中*访问次数*是该动作在当前状态被执行的次数。

```python
def epsilon_greedy(state, Qs, Vs={}, epsilon=0.2):
    """根据ε-贪心策略选择动作
    Qs 是当前状态的{动作:Q值}字典
    Vs 被忽略
    epsilon 是随机行动的概率
    """
    if flip(epsilon):
        return random.choice(list(Qs.keys())) # 随机行动
    else:
        return argmaxd(Qs) # 选择具有最大Q值的动作

def ucb(state, Qs, Vs, c=1.4):
    """根据上置信界选择动作
    Qs 是当前状态的{动作:Q值}字典
    Vs 是当前状态的{动作:访问次数}字典

    0.01是为了防止当Vs[a]==0时除零错误
    """
    Ns = sum(Vs.values())
    ucb1 = {a:Qs[a]+c*math.sqrt(Ns/(0.01+Vs[a]))
            for a in Qs.keys()}
    action = argmaxd(ucb1)
    return action
```

练习 13.1 实现一个Softmax动作选择。为该领域选择一个效果良好的温度参数。解释你如何选择这个温度。比较ε-贪心、Softmax和面对不确定性的乐观主义。

#### 13.2.2 测试Q学习

首先的测试是针对2动作2状态的关于是否放松或参加派对的决策（Poole and Mackworth [2023]的示例12.29）。

```python
###### 测试用例 ######
from rlProblem import Simulate, epsilon_greedy, ucb, Env_from_ProblemDomain
from rlExamples import Party_env, Monster_game_env
from rlQLearner import Q_learner
``````python
from mdpExamples import MDPtiny, partyMDP

def test_RL(learnerClass, mdp=partyMDP, env=Party_env(), discount=0.9,
    eps=2, **kwargs):
    """测试在env上的强化学习是否能获得与在mdp上值迭代相同的Q值（误差在eps内）"""
    mdp1 = mdp(discount=discount)
    q1,v1,pi1 = mdp1.vi(1000)
    ag = learnerClass(env.name, env.actions, discount, **kwargs)
    sim = Simulate(ag,env).start()
    sim.go(100000)
    same = all(abs(ag.q(s,a)-q1[s][a]) < eps
            for s in mdp1.states
            for a in mdp1.actions)
    assert same, (f"""单元测试未通过，环境为 {env.name}，
        {ag.method} 方法得到的 Q="""+str({(s,a):ag.q(s,a) for s in mdp1.states for
        a in mdp1.actions})+f"""
        值迭代得到的 Q={q1}""")
    print(f"单元测试通过。对于环境 {env.name}，{ag.method} 方法得到的Q值与值迭代相同")
if __name__ == "__main__":
    test_RL(Q_learner, alpha_fun=lambda k:10/(9+k))
    # test_RL(SARSA) # 这个测试应该通过吗？为什么？

#env = Party_env()
env = Env_from_ProblemDomain(MDPtiny())
# 一些参数不同的强化学习智能体：
ag = Q_learner(env.name, env.actions, 0.7, method="eps (0.1) greedy" )
ag_ucb = Q_learner(env.name, env.actions, 0.7, exploration_strategy = ucb,
    es_kwargs={'c':0.1}, method="ucb")
ag_opt = Q_learner(env.name, env.actions, 0.7, Qinit=100,
    es_kwargs={'epsilon':0}, method="optimistic" )
ag_exp_m = Q_learner(env.name, env.actions, 0.7,
    es_kwargs={'epsilon':0.5}, method="more explore")
ag_greedy = Q_learner(env.name, env.actions, 0.1, Qinit=100, method="disc
    0.1")
sa = SARSA(env.name, env.actions, 0.9, method="SARSA")
sucb = SARSA(env.name, env.actions, 0.9, exploration_strategy = ucb,
    es_kwargs={'c':1}, method="SARSA ucb")

sim_ag = Simulate(ag,env).start()

# sim_ag.go(1000)
# ag.Q   # 获取学到的Q值
# sim_ag.plot()
# sim_ucb = Simulate(ag_ucb,env).start(); sim_ucb.go(1000); sim_ucb.plot()
# Simulate(ag_opt,env).start().go(1000).plot()
# Simulate(ag_exp_m,env).start().go(1000).plot()
# Simulate(ag_greedy,env).start().go(1000).plot()
# Simulate(sa,env).start().go(1000).plot()
# Simulate(sucb,env).start().go(1000).plot()

from mdpExamples import MDPtiny
envt = Env_from_ProblemDomain(MDPtiny())
agt = Q_learner(envt.name, envt.actions, 0.8)
#Simulate(agt, envt).start().go(1000).plot()

##### 怪物游戏 ####
mon_env = Monster_game_env()
mag1 = Q_learner(mon_env.name, mon_env.actions, 0.9,
                 method="alpha=0.2")
#Simulate(mag1,mon_env).start().go(100000).plot()
mag_ucb = Q_learner(mon_env.name, mon_env.actions, 0.9,
                    exploration_strategy = ucb, es_kwargs={'c':0.1},
                    method="UCB(0.1),alpha=0.2")
#Simulate(mag_ucb,mon_env).start().go(100000).plot()

mag2 = Q_learner(mon_env.name, mon_env.actions, 0.9,
                 alpha_fun=lambda k:1/k,method="alpha=1/k")
#Simulate(mag2,mon_env).start().go(100000).plot()
mag3 = Q_learner(mon_env.name, mon_env.actions, 0.9,
                 alpha_fun=lambda k:10/(9+k), method="alpha=10/(9+k)")
#Simulate(mag3,mon_env).start().go(100000).plot()

mag4 = Q_learner(mon_env.name, mon_env.actions, 0.9,
                 alpha_fun=lambda k:10/(9+k),
                 exploration_strategy = ucb, es_kwargs={'c':0.1},
                 method="ucb & alpha=10/(9+k)")
#Simulate(mag4,mon_env).start().go(100000).plot()

### 13.3 使用经验回放的Q学习

一个有界缓冲区（bounded buffer）可存储最多 `buffer_size` 条经验。一旦存满，所有历史经验都有同等机会留在缓冲区中。

```python
from rlQLearner import Q_learner
from utilities import flip
import random

class BoundedBuffer(object):
    def __init__(self, buffer_size=1000):
        self.buffer_size = buffer_size
        self.buffer = [0]*buffer_size
        self.number_added = 0

    def add(self,experience):
        if self.number_added < self.buffer_size:
            self.buffer[self.number_added] = experience
        else:
            if flip(self.buffer_size/self.number_added):
                position = random.randrange(self.buffer_size)
                self.buffer[position] = experience
        self.number_added += 1

    def get(self):
        return self.buffer[random.randrange(min(self.number_added,
            self.buffer_size))]
```

`Q_ER_Learner` 类实现了使用经验回放的Q学习。它在经历 `burn_in` 个步骤后才开始使用历史经验。

```python
class Q_ER_learner(Q_learner):
    def __init__(self, role, actions, discount,
                max_buffer_size=10000,
                num_updates_per_action=5, burn_in=1000,
                method="Q_ER_learner", **q_kwargs):
        """带经验回放的Q学习器
        role 是智能体的角色（例如在游戏中的角色）
        actions 是智能体可执行的动作集合
        discount 是折扣因子
        max_buffer_size 是记忆的最大历史经验数量
        burn_in 是开始使用历史经验前的步数
        num_updates_per_action 是每个动作对历史经验进行的Q值更新次数
        q_kwargs 是传递给Q_learner的任何额外参数
        """
        Q_learner.__init__(self, role, actions, discount, method=method, **q_kwargs)
        self.experience_buffer = BoundedBuffer(max_buffer_size)
        self.num_updates_per_action = num_updates_per_action
        self.burn_in = burn_in

    def select_action(self, reward, next_state):
        """给定奖励和新状态，选择下一个要执行的动作"""
        self.experience_buffer.add((self.state,self.action,reward,next_state))
            #记录经验
        if next_state not in self.Q: # Q值和访问次数定义在相同的状态集上
            self.Q[next_state] = {act:self.Qinit for act in self.actions}
            self.visits[next_state] = {act:0 for act in self.actions}
        self.visits[self.state][self.action] +=1
        alpha = self.alpha_fun(self.visits[self.state][self.action])
        self.Q[self.state][self.action] += alpha*(
            reward
            + self.discount * max(self.Q[next_state].values())
            - self.Q[self.state][self.action])
        self.display(2,self.state, self.action, reward, next_state,
                    self.Q[self.state][self.action], sep='\t')
        self.state = next_state
        # 从经验缓冲区中进行一些更新
        if self.experience_buffer.number_added > self.burn_in:
            for i in range(self.num_updates_per_action):
                (s,a,r,ns) = self.experience_buffer.get()
                self.visits[s][a] +=1 # 这样正确吗？
                alpha = self.alpha_fun(self.visits[s][a])
                self.Q[s][a] += alpha * (r +
                            self.discount* max(self.Q[ns][na]
                                for na in self.actions)
                            -self.Q[s][a] )
        ### 选择下一个动作 ###
        self.action = self.exploration_strategy(next_state,
                    self.Q[next_state],
                    self.visits[next_state],**self.es_kwargs)
        self.display(3,f"智能体 {self.role} 在状态 {self.state} 中执行动作 {self.action}")
        return self.action
```

```python
from rlProblem import Simulate
from rlExamples import Monster_game_env
from rlQLearner import mag1, mag2, mag3

mon_env = Monster_game_env()
mag1ar = Q_ER_learner(mon_env.name, mon_env.actions,0.9,method="Q_ER")
# Simulate(mag1ar,mon_env).start().go(100000).plot()

mag3ar = Q_ER_learner(mon_env.name, mon_env.actions, 0.9, alpha_fun=lambda
    k:10/(9+k),method="Q_ER alpha=10/(9+k)")
# Simulate(mag3ar,mon_env).start().go(100000).plot()

from rlQLearner import test_RL
if __name__ == "__main__":
    test_RL(Q_ER_learner)
```

### 13.4 随机策略学习智能体

以下智能体类似于Q学习智能体，但它维护一个随机策略。该策略以每个动作在状态中的未归一化计数来表示（类似于狄利克雷分布）。这是Poole和Mackworth [2023] 第14.7.2节和图14.10中描述的代码。

```python
from display import Displayable
import utilities # argmaxall用于处理 (元素, 值) 对
```

## 13.4. 随机策略学习智能体

```python
import matplotlib.pyplot as plt
import random
from rlQLearner import Q_learner

class StochasticPIAgent(Q_learner):
    """This agent maintains the Q-function for each state.
    Chooses the best action using empirical distribution over actions
    """
    def __init__(self, role, actions, discount=0, pi_init=1,
                 method="Stochastic Q_learner", **nargs):
        """
        role is the role of the agent (e.g., in a game)
        actions is the set of actions the agent can do.
        discount is the discount factor (0 is appropriate if there is a
                                      single state)
        pi_init gives the prior counts (Dirichlet prior) for the policy
        (must be >0)
        """
        #self.max_display_level = 3
        Q_learner.__init__(self, role, actions, discount,
                           exploration_strategy=self.action_from_stochastic_policy,
                           method=method, **nargs)
        self.pi_init = pi_init
        self.pi = {}

    def initial_action(self, state):
        """ update policy pi then do initial action from Q_learner
        """
        self.pi[state] = {act:self.pi_init for act in self.actions}
        return Q_learner.initial_action(self, state)

    def action_from_stochastic_policy(self, next_state, qs, vs):
        a_best = utilities.argmaxd(self.Q[self.state])
        self.pi[self.state][a_best] +=1
        if next_state not in self.pi:
            self.pi[next_state] = {act:self.pi_init for act in
            self.actions}
        return select_from_dist(self.pi[next_state])

def normalize(dist):
    """dict is a {value:number} dictionary, where the numbers are all
    non-negative
    returns dict where the numbers sum to one
    """
    tot = sum(dist.values())
    return {var:val/tot for (var,val) in dist.items()}

def select_from_dist(dist):
    rand = random.random()
    for (act,prob) in normalize(dist).items():
        rand -= prob
        if rand < 0:
            return act
```

该智能体可以在强化学习基准测试上进行测试：

```python
#### Testing on RL benchmarks #####
from rlProblem import Simulate
import rlExamples
mon_env = rlExamples.Monster_game_env()
magspi = StochasticPIAgent(mon_env.name, mon_env.actions, 0.9)
#Simulate(magspi,mon_env).start().go(100000).plot()
magspi10 = StochasticPIAgent(mon_env.name, mon_env.actions, 0.9,
    alpha_fun=lambda k:10/(9+k), method="stoch 10/(9+k)")
#Simulate(magspi10,mon_env).start().go(100000).plot()

from rlQlearner import test_RL
if __name__ == "__main__":
    test_RL(StochasticPIAgent, alpha_fun=lambda k:10/(9+k))
```

**练习 13.2** 测试其他确定 `StochasticPIAgent` 中随机策略概率的方法。（当前方法可视为使用狄利克雷分布，其中概率代表每个动作最优的次数比例加上伪计数）。

将 `self.pi[self.state][a_best] +=1` 替换为类似 `self.pi[self.state][a_best] *= c` 的形式，其中 `c > 1`。例如，`c = 1.1` 使得选择该动作的概率独立于尝试次数而增加10%。（尽量少地修改代码；使其能够在不修改代码的情况下运行原始值或不同的 `c` 值。注意：小心溢出。）

-   (a) 尝试多个 `c` 值；对于怪物游戏，哪个值效果最好？
-   (b) 提出一种替代方法来更新策略中的概率（例如，向策略中添加 δ 然后归一化，或其他方法）。效果如何？

## 13.5. 基于模型的强化学习器

> 要运行该演示，请在 "aipython" 文件夹中加载 "rlModelLearner.py"，并复制粘贴该文件底部的示例查询。此过程假设使用 Python 3。

基于模型的强化学习器为领域构建一个马尔可夫决策过程模型，同时学习该模型并使用该模型进行规划。

基于模型的强化学习器使用了以下数据结构：

-   $Q[s][a]$ 是一个字典，给定状态 $s$ 和动作 $a$ 返回 Q 值，即对处于状态 $s$ 并执行动作 $a$ 所带来的未来（折扣）价值的估计。
-   $R[s][a]$ 是一个字典，给定状态-动作对 $(s,a)$，返回在状态 $s$ 执行动作 $a$ 所获得的平均奖励。
-   $T[s][a][s']$ 是一个字典，给定状态 $s$、$s'$ 和动作 $a$，返回在状态 $s$ 执行动作 $a$ 并得到结果状态 $s'$ 的次数。注意，$s'$ 只有当它曾是在 $s$ 中执行 $a$ 的结果时才会作为键出现；未记录 0 次计数。
-   $visits[s][a]$ 是一个字典，给定状态 $s$ 和动作 $a$，返回在状态 $s$ 执行动作 $a$ 的次数。这是 Poole 和 Mackworth [2023] 图 13.6 中的 $C$。

注意 $visits[s][a] = \sum_{s'} T[s][a][s']$，但单独存储是为了保持代码更清晰。

与 Poole 和 Mackworth [2023] 图 13.6 的主要区别是，下面的代码在每一步执行固定次数的异步值迭代更新。

```python
# rlModelLearner.py — Model-based Reinforcement Learner

import random
from rlProblem import RL_agent, Simulate, epsilon_greedy, ucb
from display import Displayable
from utilities import argmaxe, flip

class Model_based_reinforcement_learner(RL_agent):
    """A Model-based reinforcement learner
    """

    def __init__(self, role, actions, discount,
                exploration_strategy=epsilon_greedy, es_kwargs={},
                Qinit=0,
                updates_per_step=10, method="MBR_learner"):
        """role is the role of the agent (e.g., in a game)
        actions is the list of actions the agent can do
        discount is the discount factor
        explore is the proportion of time the agent will explore
        Qinit is the initial value of the Q's
        updates_per_step is the number of AVI updates per action
        label is the label for plotting
        """
        RL_agent.__init__(self, actions)
        self.role = role
        self.actions = actions
        self.discount = discount
        self.exploration_strategy = exploration_strategy
        self.es_kwargs = es_kwargs
        self.Qinit = Qinit
        self.updates_per_step = updates_per_step
        self.method = method

    def initial_action(self, state):
        """ Returns the initial action; selected at random
        Initialize Data Structures
        """
        self.action = RL_agent.initial_action(self, state)
        self.T = {self.state: {a: {} for a in self.actions}}
        self.visits = {self.state: {a: 0 for a in self.actions}}
        self.Q = {self.state: {a: self.Qinit for a in self.actions}}
        self.R = {self.state: {a: 0 for a in self.actions}}
        self.states_list = [self.state] # list of states encountered
        self.display(2, f"Initial State: {state} Action {self.action}")
        self.display(2,"s\\ta\\tr\\ts\\tQ")
        return self.action

    def select_action(self, reward, next_state):
        """do num_steps of interaction with the environment
        for each action, do updates_per_step iterations of asynchronous
            value iteration
        """
        if next_state not in self.visits: # has not been encountered before
            self.states_list.append(next_state)
            self.visits[next_state] = {a:0 for a in self.actions}
            self.T[next_state] = {a:{} for a in self.actions}
            self.Q[next_state] = {a:self.Qinit for a in self.actions}
            self.R[next_state] = {a:0 for a in self.actions}
        if next_state in self.T[self.state][self.action]:
            self.T[self.state][self.action][next_state] += 1
        else:
            self.T[self.state][self.action][next_state] = 1
        self.visits[self.state][self.action] += 1
        self.R[self.state][self.action] +=
            (reward-self.R[self.state][self.action])/self.visits[self.state][self.action]
        st,act = self.state,self.action #initial state-action pair for AVI
        for update in range(self.updates_per_step):
            self.Q[st][act] = self.R[st][act]+self.discount*(
                sum(self.T[st][act][nst]/self.visits[st][act]*self.v(nst)
                    for nst in self.T[st][act].keys()))
            st = random.choice(self.states_list)
            act = random.choice(self.actions)
        self.state = next_state
        self.action = self.exploration_strategy(next_state,
            self.Q[next_state],
            self.visits[next_state],**self.es_kwargs)
        return self.action

    def q(self, state, action):
        if state in self.Q and action in self.Q[state]:
```## 13.6 基于特征的强化学习

> 要运行演示程序，请在“aipython”文件夹中加载“rlFeatures.py”，并复制粘贴该文件底部的示例查询。这假设使用 Python 3。

#### 13.6.1 表示特征

特征是从状态和动作到某个值的函数。为了构建某个领域的特征，我们构建一个函数，该函数接受一个状态和一个动作，并返回该状态-动作对应的所有特征值的列表。特征集是为每个问题重新设计的。

`party_features3` 和 `party_features4` 返回关于派对决策的特征值列表。`party_features4` 多了一个特征。

```python
from rlExamples import Monster_game_env
from rlProblem import RL_env

def party_features3(state,action):
    return [1, state=="sick", action=="party"]

def party_features4(state,action):
    return [1, state=="sick", action=="party", state=="sick" and action=="party"]
```

**练习 13.7** 使用 `party_features3`，可以发现哪些策略？假设一个动作在某个状态下是最优的，在其他状态下会发生什么。

`monster_features` 定义了给定状态和动作的特征值向量。

```python
def monster_features(state,action):
    """返回状态-动作对的特征值列表
    """
    assert action in Monster_game_env.actions, f"Monster game, unknown action: {action}"
    (x,y,d,p) = state
    # f1: 将会遇到怪物
    f1 = monster_ahead(x,y,action)
    # f2: 将会撞墙
    f2 = wall_ahead(x,y,action)
    # f3: 动作朝向奖品
    f3 = towards_prize(x,y,action,p)
    # f4: 受损且动作朝向维修站
    f4 = towards_repair(x,y,action) if d else 0
    # f5: 受损且朝向怪物
    f5 = 1 if d and f1 else 0
    # f6: 受损
    f6 = 1 if d else 0
    # f7: 未受损
    f7 = 1 - f6
    # f8: 受损且前方有奖品
    f8 = 1 if d and f3 else 0
    # f9: 未受损且前方有奖品
    f9 = 1 if not d and f3 else 0
    features = [1,f1,f2,f3,f4,f5,f6,f7,f8,f9]
    # 接下来的20个特征对应5个奖品位置
    # 和所有方向的外部4个距离
    for pr in Monster_game_env.prize_locs+[None]:
        if p==pr:
            features += [x, 4-x, y, 4-y]
        else:
            features += [0, 0, 0, 0]
    # fp04 奖品位于(0,4)时的y值特征
    # 这考虑到了奖品右侧的墙壁
    if p==(0,4):
        if x==0:
            fp04 = y
        elif y<3:
            fp04 = y
        else:
            fp04 = 4-y
    else:
        fp04 = 0
    features.append(fp04)
    return features

def monster_ahead(x,y,action):
    """如果从(x,y)执行动作预期到达的位置可能包含怪物，则返回1。
    """
    if action == "right" and (x+1,y) in Monster_game_env.monster_locs:
        return 1
    elif action == "left" and (x-1,y) in Monster_game_env.monster_locs:
        return 1
    elif action == "up" and (x,y+1) in Monster_game_env.monster_locs:
        return 1
    elif action == "down" and (x,y-1) in Monster_game_env.monster_locs:
        return 1
    else:
        return 0

def wall_ahead(x,y,action):
    """如果从(x,y)朝动作方向有墙，则返回1。
    由于内部墙壁的存在，此函数较复杂。
    """
    if action == "right" and (x==Monster_game_env.x_dim-1 or (x,y) in
        Monster_game_env.vwalls):
        return 1
    elif action == "left" and (x==0 or (x-1,y) in Monster_game_env.vwalls):
        return 1
    elif action == "up" and y==Monster_game_env.y_dim-1:
        return 1
    elif action == "down" and y==0:
        return 1
    else:
        return 0

def towards_prize(x,y,action,p):
    """动作从(x,y)朝向奖品的方向"""
    if p is None:
        return 0
    elif p==(0,4): # 考虑左上角奖品附近的墙壁
       if action == "left" and (x>1 or x==1 and y<3):
           return 1
       elif action == "down" and (x>0 and y>2):
           return 1
       elif action == "up" and (x==0 or y<2):
           return 1
       else:
           return 0
   else:
       px,py = p
       if p==(4,4) and x==0:
           if (action=="right" and y<3) or (action=="down" and y>2) or (action=="up" and y<2):
               return 1
           else:
               return 0
       if (action == "up" and y<py) or (action == "down" and py<y):
           return 1
       elif (action == "left" and px<x) or (action == "right" and x<px):
           return 1
       else:
           return 0

def towards_repair(x,y,action):
    """如果动作朝向维修站，则返回1。
    """
    if action == "up" and (x>0 and y<4 or x==0 and y<2):
        return 1
    elif action == "left" and x>1:
        return 1
    elif action == "right" and x==0 and y<3:
        return 1
    elif action == "down" and x==0 and y>2:
        return 1
    else:
        return 0
```

以下使用了更简单的特征集。特别是，它只考虑了动作是否最可能导致遇到怪物或撞墙，以及动作是否朝向当前奖品。

```python
def simp_features(state,action):
    """返回状态-动作对的特征值列表
    """
    assert action in Monster_game_env.actions
    (x,y,d,p) = state
    # f1: 将会遇到怪物
    f1 = monster_ahead(x,y,action)
    # f2: 将会撞墙
    f2 = wall_ahead(x,y,action)
    # f3: 动作朝向奖品
    f3 = towards_prize(x,y,action,p)
    return [1,f1,f2,f3]
```

#### 13.6.2 基于特征的强化学习器

该学习器学习Q值的线性函数近似。它需要一个函数 *get_features*，该函数给定一个状态和一个动作，返回所有特征值的列表。每个环境都需要提供这个函数。

```python
import random
from rlProblem import RL_agent, epsilon_greedy, ucb
from display import Displayable
from utilities import argmaxe, flip
import rlGameFeature

class SARSA_LFA_learner(RL_agent):
    """一个使用线性函数近似（LFA）的SARSA学习智能体
    """
    def __init__(self, role, actions, discount,
                 get_features=rlGameFeature.party_features4,
                 exploration_strategy=epsilon_greedy, es_kwargs={},
                 step_size=0.01, winit=0, method="SARSA_LFA"):
        """role是智能体的角色（例如，在游戏中）
        actions是智能体可以执行的动作集合
        discount是折扣因子
        get_features是一个函数 get_features(state,action) -> 特征值列表
        exploration_strategy是探索策略，默认为"epsilon_greedy"
        es_kwargs是探索策略的额外关键字参数
        step_size是梯度下降步长
        winit是权重的初始值
        method是用于实现角色的方法（用于绘图）
        """
        RL_agent.__init__(self, actions)
        self.role = role
        self.discount = discount
        self.exploration_strategy = exploration_strategy
        self.es_kwargs = es_kwargs
        self.get_features = get_features
```

---

练习 13.3 如果每一步只进行一次更新，算法可以变得更简单并使用更少的空间。解释如何实现。这是否使其更高效？对于这里实现的游戏，每步进行多次更新是否值得？

练习 13.4 有可能通过用单个字典替换 Q、R、T、访问次数、结果状态来实现基于模型的强化学习器，该字典给定一个状态和动作，返回一个对应于这些数据结构的元组。这是否使算法更容易理解？这是否使算法更高效？

练习 13.5 如果状态和动作被映射为整数，字典或许可以更高效地实现为数组。代码需要如何改变？为怪物游戏实现这一点。它是否更高效？

练习 13.6 在 `select_action` 的更新中，`random_choice` 使得所有状态-动作对被选中的机会相同。按访问次数比例选择状态-动作对是否比当前实现的效果更好？为你的答案提供证据。

def initial_action(self, state):
    """ 返回初始动作；随机选择
    初始化数据结构
    """
    self.action = RL_agent.initial_action(self, state)
    self.features = self.get_features(state, self.action)
    self.weights = [self.winit for f in self.features]
    self.display(2, f"初始状态：{state} 动作 {self.action}")
    self.display(2, "s\ta\tr\ts\'tQ")
    return self.action

def q(self, state, action):
    """返回给定当前权重下，状态和动作的Q值
    """
    return dot_product(self.weights, self.get_features(state, action))

def v(self, state):
    return max(self.q(state, a) for a in self.actions)

def select_action(self, reward, next_state):
    """与环境进行 num_steps 步交互"""
    feature_values = self.get_features(self.state, self.action)
    oldQ = self.q(self.state, self.action)
    next_action = self.exploration_strategy(next_state,
        {a:self.q(next_state, a)
                            for a in self.actions}, {})
    nextQ = self.q(next_state, next_action)
    delta = reward + self.discount * nextQ - oldQ
    for i in range(len(self.weights)):
        self.weights[i] += self.step_size * delta * feature_values[i]
    self.display(2, self.state, self.action, reward, next_state,
                self.q(self.state, self.action), delta, sep='\t')
    self.state = next_state
    self.action = next_action
    return self.action

def show_actions(self, state=None):
    """打印给定状态下每个动作的值。
    这对于调试可能很有用。
    """
    if state is None:
        state = self.state
    for next_act in self.actions:
        print(next_act, dot_product(self.weights,
            self.get_features(state, next_act)))

def dot_product(l1, l2):
    return sum(e1 * e2 for (e1, e2) in zip(l1, l2))

### 13.6 带特征的强化学习

测试代码：
```python
from rlProblem import Simulate
from rlExamples import Party_env, Monster_game_env
import rlGameFeature
from rlGUI import rlGUI

party = Party_env()
pa3 = SARSA_LFA_learner(party.name, party.actions, 0.9,
    rlGameFeature.party_features3)
# Simulate(pa3,party).start().go(300).plot()
pa4 = SARSA_LFA_learner(party.name, party.actions, 0.9,
    rlGameFeature.party_features4)
# Simulate(pa4,party).start().go(300).plot()

mon_env = Monster_game_env()
fa1 = SARSA_LFA_learner(mon_env.name, mon_env.actions, 0.9,
    rlGameFeature.monster_features)
# Simulate(fa1,mon_env).start().go(100000).plot()
fas1 = SARSA_LFA_learner(mon_env.name, mon_env.actions, 0.9,
    rlGameFeature.simp_features, method="LFA (simp features)")
# Simulate(fas1,mon_env).start().go(100000).plot()
# rlGUI(mon_env, SARSA_LFA_learner(mon_env.name, mon_env.actions, 0.9,
#     rlGameFeature.monster_features))

from rlQLearner import test_RL
if __name__ == "__main__":
    test_RL(SARSA_LFA_learner, es_kwargs={'epsilon':1}) # 随机探索
```

**练习 13.8** 步长如何影响性能？尝试不同的步长（例如，0.1, 0.001，以及中间的其他值）。解释你观察到的行为。哪个步长在此示例中效果最好。解释你基于何种证据做出此预测。

**练习 13.9** 增加额外特征是否总是有益？是否有时有益？其效果是否取决于步长？请为你的主张提供证据。

**练习 13.10** 对于以下每种情况，请先预测，然后绘图，最后解释你观察到的行为：
- (a) SARSA_LFA、基于模型的学习（每步更新1次）和 Q-learning，运行10,000步（20%探索），随后运行10,000步（100%利用）
- (b) SARSA_LFA、基于模型的学习和 Q-learning，分别运行：
    i) 100,000步（20%探索）后接100,000步（100%利用）
    ii) 10,000步（20%探索）后接190,000步（100%利用）
- (c) 假设你的目标是在200,000步后获得最佳累积奖励。你可以在固定的步数处改变探索率。对于每种方法，在哪个位置开始增加利用是最佳的？哪种方法更好？如果你想要在10,000或1,000步后获得最佳奖励呢？

基于这些证据，解释何时更倾向于使用 SARSA_LFA、基于模型的学习者或 Q-learning。

重要提示：你需要多次运行每个算法。你的解释应包括结果的变化性以及典型行为。

**练习 13.11** 在调用 `self.exploration_strategy` 时，计数（counts）应该是什么？（上面的代码对于 ucb 方法会失败。）思考状态过多的情况。假设我们只学习当前状态邻域（例如，距离当前状态固定步数内）；算法如何修改以确保它至少探索了当前状态的近邻？

### 13.7 强化学习的图形用户界面

本节为强化学习器实现了一个交互式图形用户界面。它允许用户选择动作并可视化价值函数和/或Q函数。

警告：退出功能无效，因为它仅中断了一个线程。
```python
import matplotlib.pyplot as plt
from matplotlib.widgets import Button, CheckButtons, TextBox
from rlProblem import Simulate

class rlGUI(object):
    def __init__(self, env, agent):
        self.env = env
        self.agent = agent
        self.state = self.env.state
        self.x_dim = env.x_dim
        self.y_dim = env.y_dim
        if 'offsets' in vars(env): # 'offsets' 在环境中定义
            self.offsets = env.offsets
        else: # 应更通用
            self.offsets = {'right':(0.25,0), 'up':(0,0.25),
                'left':(-0.25,0), 'down':(0,-0.25)}
        # 用GUI替换探索策略
        self.orig_exp_strategy = self.agent.exploration_strategy
        self.agent.exploration_strategy = self.actionFromGUI
        self.do_steps = 0
        self.quit = False
        self.action = None

    def go(self):
        self.q = self.agent.q
        self.v = self.agent.v
        try:
            self.fig, self.ax = plt.subplots()
            plt.subplots_adjust(bottom=0.2)
            self.actButtons = \
                {self.fig.text(0.8+self.offsets[a][0]*0.4, 0.1+self.offsets[a][1]*0.1, a,
                                bbox={'boxstyle':'square', 'color':'yellow', 'ec':'black'},
                                picker=True):a #, fontsize=fontsize):a
                for a in self.env.actions}
            self.fig.canvas.mpl_connect('pick_event', self.sel_action)
            self.sim = Simulate(self.agent, self.env)
            self.show()
            self.sim.start()
            self.sim.go(10000000000000) # 永久运行
        except ExitGUI:
            plt.close()

    def show(self):
        #plt.ion()  # 交互式（为什么这不工作？）
        self.qcheck = CheckButtons(plt.axes([0.2, 0.05, 0.25, 0.075]),
                        ["显示 q值", "显示策略", "显示访问次数"])
        self.qcheck.on_clicked(self.show_vals)
        self.font_box = TextBox(plt.axes([0.125, 0.05, 0.05, 0.05]), "字体:",
                            textalignment="center")
        self.font_box.on_submit(self.set_font_size)
        self.font_box.set_val(str(plt.rcParams['font.size']))
        self.step_box = TextBox(plt.axes([0.5, 0.05, 0.1, 0.05]), "",
                            textalignment="center")
        self.step_box.set_val("100")
        self.stepsButton = Button(plt.axes([0.6, 0.05, 0.075, 0.05]), "步数",
                            color='yellow')
        self.stepsButton.on_clicked(self.steps)
        self.exitButton = Button(plt.axes([0.0, 0.05, 0.05, 0.05]), "退出",
                            color='yellow')
        self.exitButton.on_clicked(self.exit)
        self.show_vals(None)

    def set_font_size(self, s):
        plt.rcParams.update({'font.size': eval(s)})
```plt.draw()

def exit(self, s):
    self.quit = True
    raise ExitGUI

def show_vals(self, event):
    self.ax.cla()
    self.ax.set_title(f"{self.sim.step}: 状态: {self.state} 奖励: {self.env.reward} 累计奖励: {self.sim.sum_rewards}")
    array = [[self.v(self.env.pos2state((x, y))) for x in range(self.x_dim)]
             for y in range(self.y_dim)]
    self.ax.pcolormesh([x - 0.5 for x in range(self.x_dim + 1)],
                       [x - 0.5 for x in range(self.y_dim + 1)],
                       array, edgecolors='black', cmap='summer')
    # 有关颜色映射，请参见
    # https://matplotlib.org/stable/tutorials/colors/colormaps.html
    if self.qcheck.get_status()[1]:  # “显示策略”
        for x in range(self.x_dim):
            for y in range(self.y_dim):
                state = self.env.pos2state((x, y))
                maxv = max(self.agent.q(state, a) for a in
                           self.env.actions)
                for a in self.env.actions:
                    xoff, yoff = self.offsets[a]
                    if self.agent.q(state, a) == maxv:
                        # 在适当方向绘制箭头
                        self.ax.arrow(x, y, xoff * 2, yoff * 2,
                                      color='red', width=0.05, head_width=0.2,
                                      length_includes_head=True)

    if goal := self.env.state2goal(self.state):
        self.ax.add_patch(plt.Circle(goal, 0.1, color='lime'))
    self.ax.add_patch(plt.Circle(self.env.state2pos(self.state), 0.1,
                                 color='w'))
    if self.qcheck.get_status()[0]:  # “显示 Q 值”
        self.show_q(event)
    elif self.qcheck.get_status()[2] and 'visits' in vars(self.agent):
        # “显示访问次数”
        self.show_visits(event)
    else:
        self.show_v(event)
    self.ax.set_xticks(range(self.x_dim))
    self.ax.set_xticklabels(range(self.x_dim))
    self.ax.set_yticks(range(self.y_dim))
    self.ax.set_yticklabels(range(self.y_dim))
    plt.draw()

def sel_action(self, event):
    self.action = self.actButtons[event.artist]

def show_v(self, event):
    """显示值函数"""
    for x in range(self.x_dim):
        for y in range(self.y_dim):
            state = self.env.pos2state((x, y))
            self.ax.text(x, y, "{val:.2f}".format(val=self.agent.v(state)), ha='center')

def show_q(self, event):
    """显示 Q 值"""
    for x in range(self.x_dim):
        for y in range(self.y_dim):
            state = self.env.pos2state((x, y))
            for a in self.env.actions:
                xoff, yoff = self.offsets[a]
                self.ax.text(x + xoff, y + yoff,
                            "{val:.2f}".format(val=self.agent.q(state, a)), ha='center')

def show_visits(self, event):
    """显示访问次数"""
    for x in range(self.x_dim):
        for y in range(self.y_dim):
            state = self.env.pos2state((x, y))
            for a in self.env.actions:
                xoff, yoff = self.offsets[a]
                if state in self.agent.visits and a in \
                    self.agent.visits[state]:
                    num_visits = self.agent.visits[state][a]
                else:
                    num_visits = 0
                self.ax.text(x + xoff, y + yoff,
                            str(num_visits), ha='center')

def steps(self, event):
    """执行步长输入框中给出的步数"""
    num_steps = int(self.step_box.text)
    if num_steps > 0:
        self.do_steps = num_steps - 1
        self.action = self.action_from_orig_exp_strategy()

def action_from_orig_exp_strategy(self):
    """从原始探索策略中返回动作"""
    visits = self.agent.visits[self.state] if 'visits' in \
        vars(self.agent) else {}
    return \
        self.orig_exp_strategy(self.state, {a: self.agent.q(self.state, a)
                                for a in self.agent.actions},
                                visits, **self.agent.es_kwargs)

python
def actionFromGUI(self, state, *args, **kwargs):
    """作为 RL 智能体的探索策略被调用。
               返回一个动作，来自 GUI 或原始探索策略"""
    self.state = state
    if self.do_steps > 0:  # 使用原始策略
        self.do_steps -= 1
        return self.action_from_orig_exp_strategy()
    else:  # 从用户获取动作
        self.show_vals(None)
        while self.action == None and not self.quit:  # 等待用户
            action
            plt.pause(0.05)  # 控制 GUI 的响应时间
        act = self.action
        self.action = None
        return act

class ExitGUI(Exception):
    pass

from rlExamples import Monster_game_env
from mdpExamples import MDPtiny, Monster_game
from rlQLearner import Q_learner, SARSA
from rlStochasticPolicy import StochasticPIAgent
from rlProblem import Env_from_ProblemDomain, epsilon_greedy, ucb

env = Env_from_ProblemDomain(MDPtiny())
# env = Env_from_ProblemDomain(Monster_game())
# env = Monster_game_env()
# gui = rlGUI(env, Q_learner("Q", env.actions, 0.9)); gui.go()
# gui = rlGUI(env, SARSA("Q", env.actions, 0.9)); gui.go()
# gui = rlGUI(env, SARSA("Q", env.actions, 0.9, alpha_fun=lambda
          k: 10 / (9 + k))); gui.go()
# gui = rlGUI(env, SARSA("SARSA-UCB", env.actions, 0.9,
          exploration_strategy=ucb, es_kwargs={'c': 0.1})); gui.go()
# gui = rlGUI(env, StochasticPIAgent("Q", env.actions, 0.9,
          alpha_fun=lambda k: 10 / (9 + k))); gui.go()

## 第 14 章

## 多智能体系统

### 14.1 极小极大（Minimax）

这里我们考虑两人零和博弈。在此类博弈中，一名玩家获胜当且仅当另一名玩家失败。这可以建模为：存在一个单一的效用值，其中一个智能体（最大化智能体）试图最大化它，而另一个智能体（最小化智能体）试图最小化它。

#### 14.1.1 创建两人博弈

python
from display import Displayable

class Node(Displayable):
    """搜索树中的一个节点。它具有以下属性：
    name，一个字符串
    isMax，若为 True 则是最大化节点，否则是最小化节点
    children，子节点列表
    value，如果是叶节点，则为其评估值。
    """
    def __init__(self, name, isMax, value, children):
        self.name = name
        self.isMax = isMax
        self.value = value
        self.allchildren = children

    def isLeaf(self):
        """如果这是一个叶节点，则返回 true"""
        return self.allchildren is None

def children(self):
    """返回所有子节点的列表。"""
    return self.allchildren

def evaluate(self):
    """如果是叶节点，则返回该节点的评估值"""
    return self.value

以下展示了书中图 11.5 的搜索树。注意这里的 888 被用作一个值，但从未出现在追踪过程中。

fig10_5 = Node("a", True, None, [
    Node("b", False, None, [
        Node("d", True, None, [
            Node("h", False, None, [
                Node("h1", True, 7, None),
                Node("h2", True, 9, None)]),
            Node("i", False, None, [
                Node("i1", True, 6, None),
                Node("i2", True, 888, None)])]),
        Node("e", True, None, [
            Node("j", False, None, [
                Node("j1", True, 11, None),
                Node("j2", True, 12, None)]),
            Node("k", False, None, [
                Node("k1", True, 888, None),
                Node("k2", True, 888, None)])])]),
    Node("c", False, None, [
        Node("f", True, None, [
            Node("l", False, None, [
                Node("l1", True, 5, None),
                Node("l2", True, 888, None)]),
            Node("m", False, None, [
                Node("m1", True, 4, None),
                Node("m2", True, 888, None)])]),
        Node("g", True, None, [
            Node("n", False, None, [
                Node("n1", True, 888, None),
                Node("n2", True, 888, None)]),
            Node("o", False, None, [
                Node("o1", True, 888, None),
                Node("o2", True, 888, None)])])])

以下是一个“幻和”（magic-sum）博弈的表示。玩家轮流从 [1,9] 的范围内选择一个数字，最先集齐三个和为 15 的数字的玩家获胜。注意，这是井字棋（tic-tac-toe 或 naughts and crosses）的一个语法变体。要理解这一点，请考虑一个幻方（图 14.1）上的数字；和为 15 的三个数字正好对应于获胜位置。

| 6 | 1 | 8 |
|---|---|---|
| 7 | 5 | 3 |
| 2 | 9 | 4 |

##### 图 14.1：幻方

在幻方上进行的井字棋游戏。

请注意，我们并未移除对称性。（对称性是什么？井字棋的对称性如何在此处体现？）

```
# masProblem.py -- (续)
class Magic_sum(Node):
    def __init__(self, xmove=True, last_move=None,
                 available=[1,2,3,4,5,6,7,8,9], x=[], o=[]):
        """这是在幻方和游戏中搜索的一个节点。
        如果下一步轮到 X 走，则 xmove 为 True。
        last_move 是上一步选择的数字
        available 是可供选择的数字列表
        x 是 X 已经选择的数字列表
        o 是 O 已经选择的数字列表
        """
        self.isMax = self.xmove = xmove
        self.last_move = last_move
        self.available = available
        self.x = x
        self.o = o
        self.allchildren = None # 按需计算
        lm = str(last_move)
        self.name = "start" if not last_move else "o="+lm if xmove else "x="+lm

    def children(self):
        if self.allchildren is None:
            if self.xmove:
                self.allchildren = [
                    Magic_sum(xmove = not self.xmove,
                              last_move = sel,
                              available = [e for e in self.available if e is not sel],
                              x = self.x+[sel],
                              o = self.o)
                    for sel in self.available]
            else:
                self.allchildren = [
                    Magic_sum(xmove = not self.xmove,
                              last_move = sel,
                              available = [e for e in self.available if e is not sel],
                              x = self.x,
                              o = self.o+[sel])
                    for sel in self.available]
        return self.allchildren

    def isLeaf(self):
        """叶子节点没有可用数字，或者某位玩家获胜。
        我们只需要在轮到 X 走时检查 O 是否获胜，
        以及在轮到 O 走时检查 X 是否获胜（否则之前就该是获胜状态了）。
        """
        return (self.available == [] or
                (sum_to_15(self.last_move,self.o)
                 if self.xmove
                 else sum_to_15(self.last_move,self.x)))

    def evaluate(self):
        if self.xmove and sum_to_15(self.last_move,self.o):
            return -1
        elif not self.xmove and sum_to_15(self.last_move,self.x):
            return 1
        else:
            return 0

def sum_to_15(last,selected):
    """如果 last 与 selected 中的另外两个元素之和为 15，则返回真。
    """
    return any(last+a+b == 15
               for a in selected if a != last
               for b in selected if b != last and b != a)
```

#### 14.1.2 极小极大算法与 α-β 剪枝

这是一个朴素的深度优先**极小极大**算法：

```
# python
def minimax(node,depth):
    """返回节点的值，以及智能体的最佳路径
    """
    if node.isLeaf():
        return node.evaluate(),None
    elif node.isMax:
        max_score = float("-inf")
        max_path = None
        for C in node.children():
            score,path = minimax(C,depth+1)
            if score > max_score:
                max_score = score
                max_path = C.name,path
        return max_score,max_path
    else:
        min_score = float("inf")
        min_path = None
        for C in node.children():
            score,path = minimax(C,depth+1)
            if score < min_score:
                min_score = score
                min_path = C.name,path
        return min_score,min_path
```

以下是带有 α-β 剪枝的深度优先极小极大算法。它返回节点的值以及智能体的最佳路径。

```
def minimax_alpha_beta(node,alpha,beta,depth=0):
    """node 是一个节点，alpha 和 beta 是截断值，depth 是深度
    返回值，路径
    其中路径是导致该值的节点序列
    """
    node.display(2," "*depth,"minimax_alpha_beta(",node.name,", ",alpha, ",
                  ", beta,")")
    best=None     # 仅在将被剪枝时使用
    if node.isLeaf():
        node.display(2," "*depth,"returning leaf value",node.evaluate())
        return node.evaluate(),None
    elif node.isMax:
        for C in node.children():
            score,path = minimax_alpha_beta(C,alpha,beta,depth+1)
            if score >= beta:  # beta 剪枝
                node.display(2," "*depth,"pruned due to
                              beta=",beta,"C=",C.name)
                return score, None
            if score > alpha:
                alpha = score
                best = C.name, path
        node.display(2," "*depth,"returning max alpha",alpha,"best",best)
        return alpha,best
    else:
        for C in node.children():
            score,path = minimax_alpha_beta(C,alpha,beta,depth+1)
            if score <= alpha:  # alpha 剪枝
                node.display(2," "*depth,"pruned due to
                              alpha=",alpha,"C=",C.name)
                return score, None
            if score < beta:
                beta=score
                best = C.name,path
        node.display(2," "*depth,"returning min beta",beta,"best=",best)
        return beta,best
```

-   测试：

```
# ___masMiniMax.py — (续)___
from masProblem import fig10_5, Magic_sum, Node

# Node.max_display_level=2 # 打印详细跟踪信息
# minimax_alpha_beta(fig10_5, -9999, 9999,0)
# minimax_alpha_beta(Magic_sum(), -9999, 9999,0)

# 要查看 α-β 剪枝相比极小极大算法能节省多少时间，请取消注释
# 以下内容：
## import timeit
## timeit.Timer("minimax(Magic_sum(),0)",setup="from __main__ import minimax, Magic_sum"
##             ).timeit(number=1)
## trace=False
## timeit.Timer("minimax_alpha_beta(Magic_sum(), -9999, 9999,0)",
##             setup="from __main__ import minimax_alpha_beta, Magic_sum"
##             ).timeit(number=1)
```

### 14.2 多智能体学习

接下来的代码用于多个智能体在与其他智能体交互时进行学习。与上一章的模拟器的主要区别在于，游戏会接收所有智能体的动作，并为每个智能体提供单独的奖励。上一章中的任何强化学习智能体都可以使用。

#### 14.2.1 模拟多智能体与环境的交互

游戏的模拟将所有智能体的联合动作传递给环境，环境返回一个奖励元组——每个智能体一个——以及下一个状态。

```
# ___masLearn.py — 多智能体学习___
from display import Displayable
import matplotlib.pyplot as plt
from rlProblem import RL_agent

class SimulateGame(Displayable):
    def __init__(self, game, agent_types):
        #self.max_display_level = 3
        self.game = game
        self.agents = [agent_types[i](game.players[i], game.actions[i], 0)
                       for i in range(game.num_agents)] # 智能体列表
        self.action_dists = [{act:0 for act in game.actions[i]} for i in
                             range(game.num_agents)]
        self.action_history = []
        self.state_history = []
        self.reward_history = []
        self.dist = {}
        self.dist_history = []
        self.actions = tuple(ag.initial_action(game.initial_state) for ag
                in self.agents)
        self.num_steps = 0

    def go(self, steps):
        for i in range(steps):
            self.num_steps += 1
            (self.rewards, state) = self.game.play(self.actions)
            self.display(3, f"In go rewards={self.rewards}, state={state}")
            self.reward_history.append(self.rewards)
            self.state_history.append(state)
            self.actions = tuple(agent.select_action(reward, state)
                                for (agent,reward) in
                                    zip(self.agents,self.rewards))
            self.action_history.append(self.actions)
            for i in range(self.game.num_agents):
                self.action_dists[i][self.actions[i]] += 1
            self.dist_history.append([{a:i for (a,i) in elt.items()} for
                                        elt in self.action_dists]) # 深拷贝
        #print("Scores:", ' '.join(f"{self.agents[i].role} average
        #                           reward={ag.total_score/self.num_steps}" for ag in self.agents))
        print("Distributions:", '
               '.join(str({a:self.dist_history[-1][i][a]/sum(self.dist_history[-1][i].values())
                           for a in self.game.actions[i]})
                      for i in
                           range(self.game.num_agents)))
        #return self.reward_history, self.action_history

    def action_dist(self,which_actions=[1,1]):
        """ which_actions 是 [a0,a1]
        返回智能体动作的经验分布，
            其中 ai 指定智能体 i 的动作索引
        要移除这个吗？？？
        """
        return [sum(1 for a in sim.action_history
                    if
                        a[i]==gm.actions[i][which_actions[i]])/len(sim.action_history)
                for i in range(2)]
```

绘图显示了前两个智能体的经验分布如何随着学习的持续而变化。

```
    def plot_dynamics(self, x_action=0, y_action=0):
        plt.ion() # 使其交互式
        agents = self.agents
        x_act = self.game.actions[0][x_action]
        y_act = self.game.actions[1][y_action]
```

plt.xlabel(f"概率 {self.game.players[0]} {self.agents[0].actions[x_action]}")
plt.ylabel(f"概率 {self.game.players[1]} {self.agents[1].actions[y_action]}")
plt.plot([self.dist_history[i][0][x_act]/sum(self.dist_history[i][0].values())
        for i in range(len(self.dist_history))],
        [self.dist_history[i][1][y_act]/sum(self.dist_history[i][1].values())
        for i in range(len(self.dist_history))])
#plt.legend()
#plt.savefig('soccerplot.pdf') # 如果你想保存绘图
plt.show()

#### 14.2.2 示例游戏

以下是来自 Poole 和 Mackworth [2023] 的游戏。

```
masLearn.py — (续)
class ShoppingGame(Displayable):
    def __init__(self):
        self.num_agents = 2
        self.states = ['s']
        self.initial_state = 's'
        self.actions = [['shopping', 'football']]*2
        self.players = ['football-preferrer goes to', 'shopping-preferrer goes to']

    def play(self, actions):
        """给定 (action1,action2) 返回 (resulting_state, (reward1, reward2))
        """
        return ({'football', 'football'): (2, 1),
                ('football', 'shopping'): (0, 0),
                ('shopping', 'football'): (0, 0),
                ('shopping', 'shopping'): (1, 2)
                }[actions], 's')

class SoccerGame(Displayable):
    def __init__(self):
        self.num_agents = 2
        self.states = ['s']
        self.initial_state = 's'
        self.initial_state = 's'
        self.actions = [['right', 'left']]*2
        self.players = ['goalkeeper', 'kicker']

    def play(self, actions):
        """给定 (action1,action2) 返回 (resulting_state, (reward1, reward2))
        resulting state is 's'
        """
        return ({('left', 'left'): (0.6, 0.4),
                ('left', 'right'): (0.3, 0.7),
                ('right', 'left'): (0.2, 0.8),
                ('right', 'right'): (0.9,0.1)
                }[actions], 's')

class GameShow(Displayable):
    def __init__(self):
        self.num_agents = 2
        self.states = ['s']
        self.initial_state = 's'
        self.actions = [['takes', 'gives']]*2
        self.players = ['Agent 1', 'Agent 2']

    def play(self, actions):
        return ({('takes', 'takes'): (1, 1),
                ('takes', 'gives'): (11, 0),
                ('gives', 'takes'): (0, 11),
                ('gives', 'gives'): (10, 10)
                }[actions], 's')

class UniqueNEGameExample(Displayable):
    def __init__(self):
        self.num_agents = 2
        self.states = ['s']
        self.initial_state = 's'
        self.actions = [['a1', 'b1', 'c1'],['d2', 'e2', 'f2']]
        self.players = ['agent 1 does', 'agent 2 does']

    def play(self, actions):
        return ({('a1', 'd2'): (3, 5),
                ('a1', 'e2'): (5, 1),
                ('a1', 'f2'): (1, 2),
                ('b1', 'd2'): (1, 1),
                ('b1', 'e2'): (2, 9),
                ('b1', 'f2'): (6, 4),
                ('c1', 'd2'): (2, 6),
                ('c1', 'e2'): (4, 7),
                ('c1', 'f2'): (0, 8)
                }[actions], 's')
```

#### 14.2.3 测试游戏与环境

```
# 选择一个游戏：
# gm = ShoppingGame()
# gm = SoccerGame()
# gm = GameShow()
# gm = UniqueNEGameExample()

from rlQLearner import Q_learner
from rlProblem import RL_agent
from rlStochasticPolicy import StochasticPIAgent
# 选择一种学习者组合：
# sim=SimulateGame(gm,[StochasticPIAgent, StochasticPIAgent]); sim.go(10000)
# sim= SimulateGame(gm,[Q_learner, Q_learner]); sim.go(10000)
# sim=SimulateGame(gm,[Q_learner, StochasticPIAgent]); sim.go(10000)

# sim.plot_dynamics()

# 智能体执行索引为1的动作的经验比例：
# sim.action_dist([1,1])

# 智能体0的（未归一化）经验分布
# sim.agents[0].dist
```

**练习 14.1** 考虑第13.2题中实现随机策略迭代的替代方法。

(a) 对于足球游戏，c 会收敛到什么值？解释你的结果。
(b) 提出另一种方法，使其在足球游戏、其他游戏以及其他强化学习环境中都能很好地工作。

**练习 14.2** 对于足球游戏，如何能经常击败一个 Q_learner？假设随机数生成器是保密的。（提示：你能预测它会做什么吗？）当它与一个知道其学习方式的对手对战时会发生什么？当两个这样的智能体相互对战时会发生什么？StochasticPIAgent 是否会以同样的方式被击败？

**练习 14.3** 尝试用两个 StochasticPIAgent 智能体和 alpha_fun=lambda k:0.1 来玩综艺节目游戏（囚徒困境）。也尝试使用0.01。为什么这在本质上会产生不同的效果？这样更好吗？

# 第15章

# 个体与关系

本章我们将为数据逻辑（datalog）和逻辑编程实现自顶向下的证明。这比 Prolog 的效率低得多，后者通常通过编译成抽象机来实现。如果你想做严肃的工作，我们建议使用 Prolog；SWI Prolog (https://www.swi-prolog.org) 是一个不错的选择。

### 15.1 表示 Datalog 和逻辑程序

以下内容扩展了第5章的知识库以包含逻辑变量。在第5章中，原子没有结构，表示为字符串。这里的原子可以包含参数，包括变量（下文定义）和常量（由字符串表示）。函数符号与原子的表示方式相同。为使统一过程更简单，并在我们将子句视为数据时方便处理，Func 被定义为 Atom 的简称。

```
python
from display import Displayable
import logicProblem

class Var(Displayable):
    """一个逻辑变量"""
    def __init__(self, name):
        """name"""
        self.name = name

    def __str__(self):
        return self.name
    __repr__ = __str__

    def __eq__(self, other):
        return isinstance(other, Var) and self.name == other.name
    def __hash__(self):
        return hash(self.name)

class Atom(object):
    """一个原子"""
    def __init__(self, name, args):
        self.name = name
        self.args = args

    def __str__(self):
        return f"{self.name}({', '.join(str(a) for a in self.args)})"
    __repr__ = __str__

Func = Atom # 函数符号使用相同的语法
```

以下内容扩展了第5.1节的子句（Clause），使其也包含子句中的一组逻辑变量。它还允许原子是字符串（如第5章所示），并将它们转化为原子。

```
logicRelation.py — (续)
class Clause(logicProblem.Clause):
    next_index=0
    def __init__(self, head, *args, **nargs):
        if not isinstance(head, Atom):
            head = Atom(head)
        logicProblem.Clause.__init__(self, head, *args, **nargs)
        self.logical_variables = log_vars([self.head,self.body],set())

    def rename(self):
        """创建子句的唯一副本"""
        if self.logical_variables:
            sub = {v:Var(f"{v.name}_{Clause.next_index}") for v in
                        self.logical_variables}
            Clause.next_index += 1
            return Clause(apply(self.head,sub),apply(self.body,sub))
        else:
            return self

def log_vars(exp, vs):
    """exp 中的逻辑变量与集合 vs 的并集"""
    if isinstance(exp,Var):
        return {exp}|vs
    elif isinstance(exp,Atom):
        return log_vars(exp.name, log_vars(exp.args, vs))
    elif isinstance(exp,(list,tuple)):
        for e in exp:
            vs = log_vars(e, vs)
    return vs
```

### 15.2 统一

```
python
unifdisp = Var(None) # 用于显示

def unify(t1,t2):
    e = [(t1,t2)]
    s = {} # 空字典
    while e:
        (a,b) = e.pop()
        unifdisp.display(2,f"统一 {(a,b)}, e={e},s={s}")
        if a != b:
            if isinstance(a,Var):
                e = apply(e,{a:b})
                s = apply(s,{a:b})
                s[a]=b
            elif isinstance(b,Var):
                e = apply(e,{b:a})
                s = apply(s,{b:a})
                s[b]=a
            elif isinstance(a,Atom) and isinstance(b,Atom) and \
                    a.name==b.name and len(a.args)==len(b.args):
                e += zip(a.args,b.args)
            elif isinstance(a,(list,tuple)) and isinstance(b,(list,tuple)) \
                    and len(a)==len(b):
                e += zip(a,b)
            else:
                return False
    return s

def apply(e,sub):
    """e 是一个表达式
    sub 是一个 {var:val} 字典
    返回 e，其中所有 var 的出现都被 val 替换"""
    if isinstance(e,Var) and e in sub:
        return sub[e]
    if isinstance(e,Atom):
        return Atom(e.name, apply(e.args,sub))
    if isinstance(e,list):
        return [apply(a,sub) for a in e]
    if isinstance(e,tuple):
        return tuple(apply(a,sub) for a in e)
    if isinstance(e,dict):
        return {k:apply(v,sub) for (k,v) in e.items()}
    else:
        return e
```

测试用例：### 测试用例：

```python
# unidisp.max_display_level = 2 # 显示跟踪
e1 = Atom('p',[Var('X'),Var('Y'),Var('Y')])
e2 = Atom('p',['a',Var('Z'),'b'])
# apply(e1,{Var('Y'):'b'})
# unify(e1,e2)
e3 = Atom('p',['a',Var('Y'),Var('Y')])
e4 = Atom('p',[Var('Z'),Var('Z'),'b'])
# unify(e3,e4)
```

### 15.3 知识库

以下内容修改了第5.1节的KB，使得子句索引仅基于子句头部的谓词符号。

```python
class KB(logicProblem.KB):
    """一阶知识库。
    唯一改变的是索引，改为基于头部的名称进行索引。"""

    def add_clause(self, c):
        """将子句 c 添加到子句字典中"""
        if c.head.name in self.atom_to_clauses:
            self.atom_to_clauses[c.head.name].append(c)
        else:
            self.atom_to_clauses[c.head.name] = [c]
```

simp_KB 是 Poole 和 Mackworth [2023] 第15.1图的简单知识库。

```python
from logicRelation import Var, Atom, Clause, KB

simp_KB = KB([
    Clause(Atom('in',['kim','r123'])),
    Clause(Atom('part_of',['r123','cs_building'])),
    Clause(Atom('in',[Var('X'),Var('Y')]),
              [Atom('part_of',[Var('Z'),Var('Y')]),
              Atom('in',[Var('X'),Var('Z')])])
])
```

elect_KB 是 Poole 和 Mackworth [2023] 第15.11例中描述的家庭电气系统的知识库的关系版本。

```python
# 定义缩写以使子句更易读：
def lit(x): return Atom('lit',[x])
def light(x): return Atom('light',[x])
def ok(x): return Atom('ok',[x])
def live(x): return Atom('live',[x])
def connected_to(x,y): return Atom('connected_to',[x,y])
def up(x): return Atom('up',[x])
def down(x): return Atom('down',[x])

L = Var('L')
W = Var('W')
W1 = Var('W1')

elect_KB = KB([
    # lit(L) 在灯 L 点亮时为真。
    Clause(lit(L),
           [light(L),
            ok(L),
            live(L)]),

    # live(W) 在 W 是带电（即电流将流过它）时为真。
    Clause(live(W),
           [connected_to(W,W1),
            live(W1)]),

    Clause(live('outside')),

    # light(L) 在 L 是一盏灯时为真。
    Clause(light('l1')),
    Clause(light('l2')),

    # connected_to(W0,W1) 在 W0 与 W1 连接使得电流将从 W1 流向 W0 时为真。
    Clause(connected_to('l1','w0')),
    Clause(connected_to('w0','w1'),
           [ up('s2'), ok('s2')]),
    Clause(connected_to('w0','w2'),
           [ down('s2'), ok('s2')]),
    Clause(connected_to('w1','w3'),
           [ up('s1'), ok('s1')]),
    Clause(connected_to('w2','w3'),
           [ down('s1'), ok('s1')]),
    Clause(connected_to('l2','w4')),
    Clause(connected_to('w4','w3'),
           [ up('s3'), ok('s3')]),
    Clause(connected_to('p1','w3')),
    Clause(connected_to('w3','w5'),
           [ ok('cb1')]),
    Clause(connected_to('p2','w6')),
    Clause(connected_to('w6','w5'),
           [ ok('cb2')]),
    Clause(connected_to('w5','outside'),
           [ ok('outside_connection')]),

    # up(S) 在开关 S 向上时为真。
    # down(S) 在开关 S 向下时为真。
    Clause(down('s1')),
    Clause(up('s2')),
    Clause(up('s3')),

    # ok(L) 在 K 工作正常时为真。所有组件均正常：
    Clause(ok(L)),
])
```

### 15.4 自顶向下证明过程

自顶向下证明过程定义在 Poole 和 Mackworth [2023] 第15.5.4节，并在图15.5中展示。它类似于第5.3节中定义的 `prove`。它实现了迭代器接口，以便答案可以逐个生成（或放入列表），并返回答案。为了实现“选择”，它会循环遍历所有备选方案，并*逐个产生*（返回）成功的证明。

```python
_logicRelation.py — (续)

def ask(self, query):
    """self 是当前的 KB
    query 是需要证明的原子列表
    生成 {variable:value} 字典"""

    qvars = list(log_vars(query, set()))
    for ans in self.prove(qvars, query):
        yield {x:v for (x,v) in zip(qvars,ans)}

def ask_all(self, query):
    """返回给定 KB 对查询的所有答案列表"""
    return list(self.ask(query))

def ask_one(self, query):
    """返回给定 KB 对查询的一个答案，如果没有答案则返回 None"""
    for ans in self.ask(query):
        return ans

def prove(self, ans, ans_body, indent=""):
    """枚举 ans_body 的证明
    ans_body 是需要证明的原子列表
    ans 是查询变量的值列表
    """
    self.display(2,indent,f"(yes({ans}) <-"," & ".join(str(a) for a in ans_body))
    if ans_body==[]:
        yield ans
    else:
        selected, remaining = self.select_atom(ans_body)
        if self.built_in(selected):
            yield from self.eval_built_in(ans, selected, remaining,
                                           indent)
        else:
            for chosen_clause in self.atom_to_clauses[selected.name]:
                clause = chosen_clause.rename() # 重命名变量
                sub = unify(selected, clause.head)
                if sub is not False:
                    self.display(3,indent,"KB.prove: selected=",
                               selected, "clause=",clause,"sub=", sub)
                    resans = apply(ans,sub)
                    new_ans_body = apply(clause.body+remaining, sub)
                    yield from self.prove(resans, new_ans_body, indent+"")

def select_atom(self,lst):
    """给定原子列表，返回 (选中的原子, 剩余的原子)"""
    return lst[0],lst[1:]

def built_in(self,atom):
    return atom.name in ['lt','triple']

def eval_built_in(self,ans, selected, remaining, indent):
    if selected.name == 'lt': # 小于
        [a1,a2] = selected.args
        if a1 < a2:
            yield from self.prove(ans, remaining, indent+" ")
    if selected.name == 'triple': # 使用三元组存储 (AIFCA 第16章)
        yield from self.eval_triple(ans, selected, remaining, indent)
```

relnExamples.py — (续)

```python
# 示例查询：
# simp_KB.max_display_level = 2 # 显示跟踪
# ask_all(simp_KB, [Atom('in',[Var('A'),Var('B')])])

def test_ask_all(kb=simp_KB, query=[Atom('in',[Var('A'),Var('B')])],
                 res=[{ Var('A'):'kim',Var('B'):'r123'},
                      {Var('A'):'kim',Var('B'): 'cs_building'}]):
    ans= kb.ask_all(query)
    assert ans == res, f"ask_all({query}) 给出的答案是 {ans}"
    print("ask_all: 通过单元测试")

if __name__ == "__main__":
    test_ask_all()
```

```python
# elect_KB.max_display_level = 2 # 显示跟踪
# elect_KB.ask_all([light('l1')])
# elect_KB.ask_all([light('l2')])
# elect_KB.ask_all([up(Var('X'))])
# elect_KB.ask_all([connected_to('w0',W)])
# elect_KB.ask_all([connected_to('w1',W)])
# elect_KB.ask_all([connected_to(W,'w3')])
# elect_KB.ask_all([connected_to(W1,W)])
# elect_KB.ask_all([live('w6')])
# elect_KB.ask_all([live('p1')])
# elect_KB.ask_all([Atom('lit',[L])])
# elect_KB.ask_all([Atom('lit',['l2']), live('p1')])
# elect_KB.ask_all([live(L)])
```

**练习 15.1** 实现类似于第5.3节的“询问用户”功能。通过允许用户指定哪些实例满足某个实例来增强此功能。例如，询问用户“对于什么 X，w1 连接到 X？”；或者以更友好的方式提出。

### 15.5 逻辑程序示例

以下是 Poole 和 Mackworth [2023] 第15.30例的 append 程序和查询。

```
append(nil,W,W).
append(c(A,X),Y,c(A,Z)) <-
    append(X,Y,Z).
```

项 c(A,X) 使用 Atom 表示。
在 Prolog 语法中：

```
append(nil,W,W).
append([A|X],Y,[A|Z]) :-
    append(X,Y,Z).
```

lst 的值是 [l,i,s,t]。查询是

```
? append(F,[L],[l,i,s,t]).
```

我们首先定义一些常量和函数以使其更易读。

```python
A = Var('A')
W = Var('W')
X = Var('X')
Y = Var('Y')
Z = Var('Z')
def cons(h,t): return Atom('cons',[h,t])
def append(a,b,c): return Atom('append',[a,b,c])

app_KB = KB([
    Clause(append('nil',W,W)),
    Clause(append(cons(A,X), Y,cons(A,Z)),
             [append(X,Y,Z)]))
```## 15.5. 逻辑程序示例

```
200 | ])
201 | 
202 | F = Var('F')
203 | lst = cons('l',cons('i',cons('s',cons('t','nil'))))
204 | # app_KB.max_display_level = 2 #显示推导过程
205 | #ask_all(app_KB, [append(F,cons(A,'nil'), lst)])
206 | # 尝试前先思考预期答案：
207 | #ask_all(app_KB, [append(X, Y, lst)])
208 | #ask_all(app_KB, [append(lst, lst, L), append(X, cons('s',Y), L)])
```

## 第 16 章

## 知识图谱与本体

### 16.1 三元组存储

三元组存储为三元组提供高效的索引。对于给定或未给定的任何主语-谓语-宾语组合，它都能高效地检索出相应的三元组。其速度应与商业三元组存储相当，但由于未针对空间进行优化，可能处理的三元组数量较少。它还缺少一些额外功能（例如，可视化三元组和遍历图的方式）。

三元组存储实现了一个覆盖所有主语、谓语或宾语是否已给定情况的索引。未指定的部分使用 `Q`（值为 `'?'`）来表示。因此，例如，`index[(Q,vrb,Q)]` 是谓语为 `vrb` 的三元组列表。`index[(sub,Q,obj)]` 是主语为 `sub` 且宾语为 `obj` 的三元组列表。

```
from display import Displayable

class TripleStore(Displayable):
    Q = '?' # 查询位置

    def __init__(self):
        self.index = {}

    def add(self, triple):
        (sb,vb,ob) = triple
        Q = self.Q    # 便于阅读
        add_to_index(self.index, (Q,Q,Q), triple)
        add_to_index(self.index, (Q,Q,ob), triple)
        add_to_index(self.index, (Q,vb,Q), triple)
        add_to_index(self.index, (Q,vb,ob), triple)
        add_to_index(self.index, (sb,Q,Q), triple)
        add_to_index(self.index, (sb,Q,ob), triple)
        add_to_index(self.index, (sb,vb,Q), triple)
        add_to_index(self.index, triple, triple)

    def __len__(self):
        """三元组存储中的三元组数量"""
        return len(self.index[(Q,Q,Q)])
```

`lookup` 方法返回与模式匹配的三元组列表。模式是形如 `(i,j,k)` 的三元组，其中 `i`、`j` 和 `k` 每个都可以是 `"Q"` 或一个给定值；用于指定查询中是否提供了主语、谓语和宾语。`lookup((Q,Q,Q))` 返回所有三元组。`lookup((s,v,o))` 可用于检查三元组 `(s,v,o)` 是否存在于三元组存储中；如果三元组不在知识图中，它返回 `[]`，如果存在，则返回 `[(s,v,o)]`。

```
    def lookup(self, query):
        """模式是形如 (i,j,k) 的三元组，其中
            每个 i, j, k 分别是 Q 或代表
            主语、谓语和宾语的值。
            返回所有在对应位置具有指定非 Q 变量的三元组
        """
        if query in self.index:
            return self.index[query]
        else:
            return []

def add_to_index(dict, key, value):
    if key in dict:
        dict[key].append(value)
    else:
        dict[key] = [value]
```

这是一个简单的测试三元组存储。在 Wikidata 中，`Q262802` 表示足球运动员 Christine Sinclair，`P27` 是国籍，`Q16` 是加拿大。

```
# 测试用例：
sts = TripleStore() # 简单三元组存储
Q = TripleStore.Q # 便于阅读
sts.add(('/entity/Q262802','http://schema.org/name',"Christine Sinclair"))
sts.add(('/entity/Q262802', '/prop/direct/P27','/entity/Q16'))
sts.add(('/entity/Q16', 'http://schema.org/name', "Canada"))

# sts.lookup(('/entity/Q262802',Q,Q))
# sts.lookup((Q,'http://schema.org/name',Q))
# sts.lookup((Q,'http://schema.org/name',"Canada"))
# sts.lookup(('/entity/Q16', 'http://schema.org/name', "Canada"))
# sts.lookup(('/entity/Q262802', 'http://schema.org/name', "Canada"))
# sts.lookup((Q,Q,Q))

def test_kg(kg=sts, q=('/entity/Q262802',Q,Q),
    res=[('/entity/Q262802','http://schema.org/name',"Christine Sinclair"), ('/entity/Q262802', '/prop/direct/P27','/entity/Q16')]):
    """知识图谱单元测试"""
    ans = kg.lookup(q)
    assert res==ans, f"test_kg 答案 {ans}"
    print("知识图谱单元测试通过")

if __name__ == "__main__":
    test_kg()
```

要读取 rdf 文件，可以使用 rdflib (https://rdflib.readthedocs.io/en/stable/)。

`load_file` 的默认设置是只包含英文名称；可以在列表中包含多种语言。如果语言限制为 `None`，则包含所有元组。像这里这样做转换为字符串的操作会丢失信息，例如与字面量关联的语言信息。如果你不想丢失信息，可以使用 rdflib 对象。

```
# 使用前需执行：
# pip install rdflib

def load_file(ts, filename, language_restriction=['en']):
    import rdflib
    g = rdflib.Graph()
    g.parse(filename)
    for (s,v,o) in g:
        if language_restriction and isinstance(o,rdflib.term.Literal) and o._language and o._language not in language_restriction:
            pass
        else:
            ts.add((str(s),str(v),str(o)))
    print(f"已读取 {len(g)} 个三元组。三元组存储中有 {len(ts)} 个三元组。")

TripleStore.load_file = load_file

#### 测试用例 ####
ts = TripleStore()
#ts.load_file('http://www.wikidata.org/wiki/Special:EntityData/Q262802.nt')
q262802 ='http://www.wikidata.org/entity/Q262802'
#res=ts.lookup((q262802, 'http://www.wikidata.org/prop/P27',Q)) # 国籍
# 上述查询第一个答案中对象的属性：
#ts.lookup((res[0][2],Q,Q))
#ts.lookup((q262802, 'http://www.wikidata.org/prop/P54',Q)) # 所属运动队
#ts.lookup((q262802,'http://schema.org/name',Q))
```

### 16.2 整合 Datalog 与三元组存储

以下内容扩展了上一章的定子句推理器，以包含一个内置的 `triple` 谓词（一个名为 `triple` 且有三个参数的原子）。此谓词的实例从三元组存储中检索。这是使用 SWI Prolog 的 semweb 库 (https://www.swi-prolog.org/pldoc/doc_for?object=section(%27Packages/semweb.html%27)) 可以实现功能的简化版本。对于任何严肃的应用，我们建议你使用该库。请注意，semweb 库使用 `"rdf"` 作为谓词名称，而 Poole 和 Mackworth [2023] 在第 16.1.3 节中为同一谓词使用了 `"prop"` 来代替 `"triple"`。

```
knowledgeReasoning.py — 整合 Datalog 与三元组存储
from logicRelation import Var, Atom, Clause, KB, unify, apply
from knowledgeGraph import TripleStore, sts
import random

class KBT(KB):
    def __init__(self, triplestore, statements=[]):
        self.triplestore = triplestore
        KB.__init__(self, statements)

    def eval_triple(self, ans, selected, remaining, indent):
        query = selected.args
        Q = self.triplestore.Q
        pattern = tuple(Q if isinstance(e,Var) else e for e in query)
        retrieved = self.triplestore.lookup(pattern)
        self.display(3,indent,"eval_triple:",
                     "查询=",query,"模式=",pattern,"检索到的=",retrieved)
        for tr in random.sample(retrieved,len(retrieved)):
            sub = unify(tr, query)
            self.display(3,indent,"KB.prove:",
                         "选中的=",selected,"三元组=",tr,"替换=",sub)
            if sub is not False:
                yield from self.prove(apply(ans,sub), apply(remaining,sub),
                                    indent+" ")

# 简单测试用例：
kbt = KBT(sts) # sts 是来自 knowledgeGraph.py 的简单三元组存储
# kbt.ask_all([Atom('triple',('http://www.wikidata.org/entity/Q262802',
Var('P'),Var('O')))])
```

以下是来自 Wikidata 的一些较大示例。你必须运行 `load_file` 来加载与 Christine Sinclair (Q262802) 相关的三元组。否则查询将无法工作。

## 16.2. 整合 Datalog 与三元组存储

第一个查询是关于 Christine Sinclair (Q262802) 在知识图谱中与 Portland Thorns (Q1446672) 之间通过两跳的关系。它要求找到 $P$、$O$ 和 $P1$，使得

$(Q262802, P, O) \& (O, P1, Q1446672)$

```python
knowledgeReasoning.py — (continued)
36 O = Var('O'); O1 = Var('O1')
37 P = Var('P')
38 P1 = Var('P1')
39 T = Var('T')
40 N = Var('N')
41 def triple(s,v,o): return Atom('triple',[s,v,o])
42 def lt(a,b): return Atom('lt',[a,b])
43
44 ts = TripleStore()
45 kbts = KBT(ts)
46 #ts.load_file('http://www.wikidata.org/wiki/Special:EntityData/Q262802.nt')
47 q262802 ='http://www.wikidata.org/entity/Q262802'
48 # Christine Sinclair (Q262802) 如何与 Portland Thorns
49 # (Q1446672) 通过两跳相关联：
# kbts.ask_all([triple(q262802, P, O), triple(O, P1,
'http://www.wikidata.org/entity/Q1446672') ])
```

第二个查询是询问 Christine Sinclair (Q262802) 曾效力过的球队名称。它要求找到 $O$、$T$ 和 $N$，其中 $O$ 是表示关系的具化对象，$T$ 是球队，$N$ 是球队名称。非正式地（变量以大写字母开头，常量以小写字母开头）表示为

$(q262802, p54, O) \& (O, p54, T) \& (T, name, N)$

注意具化关系 'P54'（体育团队成员）是如何表示的：

```python
knowledgeReasoning.py — (continued)
51 # Christine Sinclair 曾效力过的球队名称是什么：
52 # kbts.ask_one([triple(q262802, 'http://www.wikidata.org/prop/P54',O),
triple(O,'http://www.wikidata.org/prop/statement/P54',T),
triple(T,'http://schema.org/name',N)])
```

第三个查询要求 Christine Sinclair (Q262802) 在两个不同开始时间效力过的球队名称。它要求找到 $N$、$D1$ 和 $D2$，其中 $N$ 是球队名称，$D1$ 和 $D2$ 是开始日期。在 Wikidata 中，P54 是“体育团队成员”，P580 是“开始时间”。

```python
knowledgeReasoning.py — (continued)
54 # Christine Sinclair 在两个不同时间效力过的球队名称
55 # 及相关日期
def playedtwice(s,n,d0,d1): return Atom('playedtwice',[s,n,d0,d1])
56 S = Var('S')
57 N = Var('N')
58 D0 = Var('D0')
59 D1 = Var('D1')
60
61 kbts.add_clause(Clause(playedtwice(S,N,D0,D1), [
62     triple(S, 'http://www.wikidata.org/prop/P54', O),
63     triple(O, 'http://www.wikidata.org/prop/statement/P54', T),
64     triple(S, 'http://www.wikidata.org/prop/P54', O1),
65     triple(O1,'http://www.wikidata.org/prop/statement/P54', T),
66     lt(O,O1), # 确保不同且仅生成一次
67     triple(T, 'http://schema.org/name', N),
68     triple(O, 'http://www.wikidata.org/prop/qualifier/P580', D0),
69     triple(O1, 'http://www.wikidata.org/prop/qualifier/P580', D1)
70     ]))
71
72 # kbts.ask_all([playedtwice(q262802,N,D0,D1)])
```

## 第 17 章

## 关系学习

### 17.1 协同过滤

此处的代码基于 Koren、Bell 和 Volinsky [2009] 的矩阵分解梯度下降算法。

一个评分集包含训练数据和测试数据，每项都是（用户，项目，评分）元组的列表。

```python
11 import random
12 import matplotlib.pyplot as plt
13 import urllib.request
14 from learnProblem import Learner
15 from display import Displayable
16
17 class Rating_set(Displayable):
18     """A rating contains:
19     training_data: list of (user, item, rating) triples
20     test_data: list of (user, item, rating) triples
21     """
22     def __init__(self, training_data, test_data):
23         self.training_data = training_data
24         self.test_data = test_data
```

以下是 Poole 和 Mackworth [2023] 中示例 17.5-17.7 的表示。这是一个比预期能有效工作的小得多的数据集。

```python
26 grades_rs = Rating_set( # 3='A', 2='B', 1='C'
27     [('s1','c1',3),  # 训练数据
28     ('s2','c1',1),
29     ('s1','c2',2),
30     ('s2','c3',2),
31     ('s3','c2',2),
32     ('s4','c3',2)],
33     [('s3','c4',3),  # 测试数据
34     ('s4','c4',1)])
```

CF_learner 执行随机梯度下降，以预测用户-项目对的评分。

```python
relnCollFilt.py — (continued)
36 class CF_learner(Learner):
37     def __init__(self,
38                 rating_set,            # 一个 Rating_set
39                 step_size = 0.01,       # 梯度下降步长
40                 regularization = 1.0, # 整个数据集的 L2 正则化
41                 num_properties = 10, # 隐藏属性的数量
42                 property_range = 0.02 # 属性初始化为
43                                       在
44                                     # -property_range 和 property_range 之间
45     ):
46         self.rating_set = rating_set
47         self.training_data = rating_set.training_data
48         self.test_data = self.rating_set.test_data
49         self.step_size = step_size
50         self.regularization = regularization
51         self.num_properties = num_properties
52         self.num_ratings = len(self.training_data)
53         self.ave_rating = (sum(r for (u,i,r) in self.training_data)
54                            /self.num_ratings)
55         self.users = {u for (u,i,r) in self.training_data}
56         self.items = {i for (u,i,r) in self.training_data}
57         self.user_bias = {u:0 for u in self.users}
58         self.item_bias = {i:0 for i in self.items}
59         self.user_prop = {u:[random.uniform(-property_range,property_range)
60                             for p in range(num_properties)]
61                             for u in self.users}
62         self.item_prop = {i:[random.uniform(-property_range,property_range)
63                             for p in range(num_properties)]
64                             for i in self.items}
65         # _delta 变量是批次内部的变化：
66         self.user_bias_delta = {u:0 for u in self.users}
67         self.item_bias_delta = {i:0 for i in self.items}
68         self.user_prop_delta = {u:[0 for p in range(num_properties)]
69                                 for u in self.users}
70         self.item_prop_delta = {i:[0 for p in range(num_properties)]
71                                 for i in self.items}
72         # zeros 用于训练集中不存在的用户和项目
73         self.zeros = [0 for p in range(num_properties)]
74         self.epoch = 0
75         self.display(1, "Predict mean:" "(Ave Abs,AveSumSq)",
76         "training =",self.eval2string(self.training_data,
77             useMean=True),
78         "test =",self.eval2string(self.test_data, useMean=True))
```

prediction 返回当前用户对项目的预测值。

```python
def prediction(self,user,item):
    """Returns prediction for this user on this item.
    The use of .get() is to handle users or items in test set but not
    in the training set.
    """
    if user in self.user_bias: # 用户在训练集中
        if item in self.item_bias: # 项目在训练集中
            return (self.ave_rating
                    + self.user_bias[user]
                    + self.item_bias[item]
                    + sum([self.user_prop[user][p]*self.item_prop[item][p]
                           for p in range(self.num_properties)]))
        else: # 训练集包含用户但不包含项目
            return (self.ave_rating + self.user_bias[user])
    elif item in self.item_bias: # 训练集包含项目但不包含
        用户
        return self.ave_rating + self.item_bias[item]
    else:
        return self.ave_rating
```

learn 执行 num_epochs 个周期的随机梯度下降，batch_size 给出每个批次中的训练样本数。周期数大约是每个训练数据点被使用的平均次数。它是近似的，因为它处理的是批次大小的整数倍。

```python
def learn(self, num_epochs = 50, batch_size=1000):
    """ do (approximately) num_epochs iterations through the dataset
    batch_size is the size of each batch of stochastic gradient
    gradient descent.
    """
    batch_size = min(batch_size, len(self.training_data))
    batch_per_epoch = len(self.training_data) // batch_size #
        近似值
    num_iter = batch_per_epoch*num_epochs
    reglz =
        self.step_size*self.regularization*batch_size/len(self.training_data)
        #每个批次的正则化
    for i in range(num_iter):
        if i % batch_per_epoch == 0:
            self.epoch += 1
            self.display(1,"Epoch", self.epoch, "(Ave Abs,AveSumSq)",
```

## 17.1. 协同过滤

```
"training =",self.eval2string(self.training_data),
"test =",self.eval2string(self.test_data))
# determine errors for a batch
for (user,item,rating) in random.sample(self.training_data,
 batch_size):
 error = self.prediction(user,item) - rating
 self.user_bias_delta[user] += error
 self.item_bias_delta[item] += error
 for p in range(self.num_properties):
 self.user_prop_delta[user][p] += error*self.item_prop[item][p]
 self.item_prop_delta[item][p] += error*self.user_prop[user][p]
# Update all parameters
for user in self.users:
 self.user_bias[user] -= (self.step_size*self.user_bias_delta[user]
 +reglz*self.user_bias[user])
 self.user_bias_delta[user] = 0
 for p in range(self.num_properties):
 self.user_prop[user][p] -= (self.step_size*self.user_prop_delta[user][p]
 + reglz*self.user_prop[user][p])
 self.user_prop_delta[user][p] = 0
for item in self.items:
 self.item_bias[item] -= (self.step_size*self.item_bias_delta[item]
 + reglz*self.item_bias[item])
 self.item_bias_delta[item] = 0
 for p in range(self.num_properties):
 self.item_prop[item][p] -= (self.step_size*self.item_prop_delta[item][p]
 + reglz*self.item_prop[item][p])
 self.item_prop_delta[item][p] = 0
```

evaluate方法在评分集上评估当前的预测：

```
# relInCollFilt.py — (continued)
def evaluate(self, ratings, useMean=False):
 """returns (average_absolute_error, average_sum_squares_error) for
 ratings
 """
 abs_error = 0
 sumsq_error = 0
 if not ratings: return (0,0)
 for (user,item,rating) in ratings:
 prediction = self.ave_rating if useMean else self.prediction(user,item)
 error = prediction - rating
 abs_error += abs(error)
 sumsq_error += error * error
 return abs_error/len(ratings), sumsq_error/len(ratings)
    
    def eval2string(self, *args, **nargs):
        """returns a string form of evaluate, with fewer digits
        """
        (abs,ssq) = self.evaluate(*args, **nargs)
        return f"({abs:.4f}, {ssq:.4f})"
```

让我们在grades评分集上测试代码：

```
#lg = CF_learner(grades_rs,step_size = 0.1, regularization = 0.01,
#    num_properties = 1)
#lg.learn(num_epochs = 500)
# lg.item_bias
# lg.user_bias
# lg.plot_property(0,plot_all=True) # can you explain why?
```

- 练习 17.1：在使用`grades_rs`的`CF_learner`时，使用0个属性是否效果更好？它是否过拟合了数据？如何调整过拟合？
- 练习 17.2：修改代码，使得`self.ave_rating`也被学习。它应该从平均评分开始。应该对它进行正则化吗？它会从初始值改变吗？效果是变好还是变差？
- 练习 17.3：使用Movielens 100K数据集，当批处理大小为整个训练集时，误差会趋向无穷大吗？如何修正这个问题？
- 练习 17.4：正则化能否避免在每批处理后迭代所有用户和项目的参数？考虑那些出现在许多批次中的项目与只出现在少数或根本没有出现在批次中的项目。（警告：要正确实现具有挑战性。）

#### 17.1.1 绘图

`plot_predictions`方法绘制每个真实评分的累积分布。图17.1展示了Movielens 100K数据集的绘图。考虑评分=1的线条。x轴的值是当真实评分为1时，预测值≤x的预测的比例。其他线条同理。图17.1是在训练数据上运行一次的结果。你期望测试数据看起来会是什么样子？

```
def plot_predictions(self, examples="test"):
    """
    examples is either "test" or "training" or the actual examples
    """
    if examples == "test":
        examples = self.test_data
    elif examples == "training":
        examples = self.training_data
    plt.ion()
    plt.xlabel("prediction")
    plt.ylabel("cumulative proportion")
    self.actuals = [[] for r in range(0,6)]
    for (user,item,rating) in examples:
        self.actuals[rating].append(self.prediction(user,item))
    for rating in range(1,6):
        self.actuals[rating].sort()
        numrat=len(self.actuals[rating])
        yvals = [i/numrat for i in range(numrat)]
        plt.plot(self.actuals[rating], yvals,
            label="rating="+str(rating))
    plt.legend()
    plt.draw()
```

`plot_property`方法绘制单个潜在属性；参见图17.2。每个`(user, item, rating)`都被绘制出来，其中x轴值是用户在该属性上的值，y轴值是项目在该属性上的值，而评分则被绘制在这个(x, y)位置。也就是说，评分被绘制在`(x, y)`位置`(p(user), p(item))`处。

因为评分太多无法全部显示，`plot_property`会随机选择一些点进行绘制。这让人很难看清发生了什么；`create_top_subset`方法被创建出来，用于显示被评分最多的项目以及对这些项目评分最多的用户。这应该有助于可视化潜在属性的作用。

## 17.1. 协同过滤

![](img/4876dd46faf0697561fe235299a6bed6_370_0.png)

图17.2：`learner1.plot_property(0)`绘制了200个随机评分点。评分 `(u, i, r)` 的 `r` 被绘制在位置 `(p(u), p(i))`，其中 `p` 是所选的潜在属性。

```
def plot_property(self,
    p, # property
    plot_all=False, # true if all points should be plotted
    num_points=200 # number of random points plotted if not all
):
    """plot some of the user-movie ratings,
    if plot_all is true
    num_points is the number of points selected at random plotted.

    the plot has the users on the x-axis sorted by their value on
    property p and
    with the items on the y-axis sorted by their value on property p and
    the ratings plotted at the corresponding x-y position.
    """
    plt.ion()
    plt.xlabel("users")
    plt.ylabel("items")
    user_vals = [self.user_prop[u][p]
                 for u in self.users]
    item_vals = [self.item_prop[i][p]
            for i in self.items]
    plt.axis([min(user_vals)-0.02,
              max(user_vals)+0.05,
              min(item_vals)-0.02,
              max(item_vals)+0.05])
    if plot_all:
        for (u,i,r) in self.training_data:
            plt.text(self.user_prop[u][p],
                     self.item_prop[i][p],
                     str(r))
    else:
        for i in range(num_points):
            (u,i,r) = random.choice(self.training_data)
            plt.text(self.user_prop[u][p],
                     self.item_prop[i][p],
                     str(r))
    plt.show()
```

#### 17.1.2 从文件和网站加载评分集

此处假设使用Movielens数据集的格式，该数据集由Harper和Konstan [2015]提供，可从http://grouplens.org/datasets/movielens/获取。

Movielens数据集由`(user, movie, rating, timestamp)`元组组成。这里的目标是根据过去预测未来。`data_split`之前的元组构成训练集，之后的构成测试集。

评分集可以从互联网读取，也可以从本地文件读取。默认是从互联网读取Movielens 100K数据集。将数据集保存为本地文件，然后设置`local_file = True`会更高效，因为这样就不需要在每次程序运行时都下载数据集。

```
reltnCollFilt.py — (continued)
221 class Rating_set_from_file(Rating_set):
222     def __init__(self,
223                 date_split=892000000,
224                 local_file=False,
225                 url="http://files.grouplens.org/datasets/movielens/ml-100k/u.data",
226                 file_name="u.data"):
227         self.display(1,"reading...")
228         if local_file:
229             lines = open(file_name,'r')
230         else:
231             lines = (line.decode('utf-8') for line in
232                      urllib.request.urlopen(url))
233             all_ratings = (tuple(int(e) for e in line.strip().split('\t'))
234                          for line in lines)
235         self.training_data = []
236         self.training_stats = {1:0, 2:0, 3:0, 4:0 ,5:0}
237         self.test_data = []
```for (user,item,rating,timestamp) in all_ratings:
    if timestamp < date_split: # rate[3] is timestamp
        self.training_data.append((user,item,rating))
        self.training_stats[rating] += 1
    else:
        self.test_data.append((user,item,rating))
        self.test_stats[rating] += 1
self.display(1,"...read:", len(self.training_data),"training ratings and",
             len(self.test_data),"test ratings")
tr_users = {user for (user,item,rating) in self.training_data}
test_users = {user for (user,item,rating) in self.test_data}
self.display(1,"users:",len(tr_users),"training,",len(test_users),"test,",
             len(tr_users & test_users),"in common")
tr_items = {item for (user,item,rating) in self.training_data}
test_items = {item for (user,item,rating) in self.test_data}
self.display(1,"items:",len(tr_items),"training,",len(test_items),"test,",
             len(tr_items & test_items),"in common")
self.display(1,"Rating statistics for training set: ",
             self.training_stats)
self.display(1,"Rating statistics for test set: ",self.test_stats)

#### 17.1.3 顶级项目和用户的评分

有时，为所有（用户，项目，评分）三元组绘制某个属性是有用的。数据集中这样的三元组太多了。`create_top_subset` 方法创建了一个更小的数据集，使得这种绘制变得有意义。它选取评分最多的项目，然后选取在这些项目上评分最多的用户。该方法旨在描绘属性的含义，可能对其他目的没有用处。生成的图表如图 17.3 所示。

```
class Rating_set_top_subset(Rating_set):

    def __init__(self, rating_set, num_items = (20,40), num_users =
                  (20,24)):
        """Returns a subset of the ratings by picking the most rated items,
        and then the users that have most ratings on these, and then all of
        the
        ratings that involve these users and items.
        num_items is (ni,si) which selects ni users at random from the top
            si users
        num_users is (nu,su) which selects nu items at random from the top
            su items
        """
        (ni, si) = num_items
        (nu, su) = num_users
        items = {item for (user,item,rating) in rating_set.training_data}
        item_counts = {i:0 for i in items}
```

# 374

## 17. 关系学习

![](img/4876dd46faf0697561fe235299a6bed6_373_0.png)

图 17.3：针对 20 个评分最多的项目和 20 个在这些项目上评分最多的用户，执行 `learner1.plot_property(0)` 的结果。具有相似属性值的用户和项目会相互覆盖。

```
python
271    for (user,item,rating) in rating_set.training_data:
272        item_counts[item] += 1
273
274    items_sorted = sorted((item_counts[i],i) for i in items)
275    top_items = random.sample([item for (count, item) in items_sorted[-si:]], ni)
276    set_top_items = set(top_items)
277
278    users = {user for (user,item,rating) in rating_set.training_data}
279    user_counts = {u:0 for u in users}
280    for (user,item,rating) in rating_set.training_data:
281        if item in set_top_items:
282            user_counts[user] += 1
283
284    users_sorted = sorted((user_counts[u],u) for u in users)
285    top_users = random.sample([user for (count, user) in users_sorted[-su:]], nu)
286    set_top_users = set(top_users)
287
288    self.training_data = [ (user,item,rating)
289                           for (user,item,rating) in rating_set.training_data
290                           if user in set_top_users and item in set_top_items]
```

```
291 |         self.test_data = []
292 | 
293 | movielens = Rating_set_from_file()
294 | learner1 = CF_learner(movielens, num_properties = 1)
295 | # learner10 = CF_learner(movielens, num_properties = 10)
296 | # learner1.learn(50)
297 | # learner1.plot_predictions(examples = "training")
298 | # learner1.plot_predictions(examples = "test")
299 | # learner1.plot_property(0)
300 | # movielens_subset = Rating_set_top_subset(movielens,num_items = (20,40),
301 |     num_users = (20,40))
302 | # learner_s = CF_learner(movielens_subset, num_properties=1)
303 | # learner_s.learn(1000)
304 | # learner_s.plot_property(0,plot_all=True)
```

### 17.2 关系概率模型

以下实现了关系信念网络——带有板块的信念网络。板块对应于逻辑变量。

```
11 | from display import Displayable
12 | from probGraphicalModels import BeliefNetwork
13 | from variable import Variable
14 | from probRC import ProbRC
15 | from probFactors import Prob
16 | import random
17 | 
18 | boolean = [False, True]
```

`ParVar` 是一个参数化随机变量，由名称、逻辑变量列表（板块）、定义域和位置组成。对于每个逻辑变量的每个实体赋值，在基化中都有一个随机变量。

```
20 | class ParVar(object):
21 |     """Parametrized random variable"""
22 |     def __init__(self, name, log_vars, domain, position=None):
23 |         self.name = name # string
24 |         self.log_vars = log_vars
25 |         self.domain = domain # list of values
26 |         self.position = position if position else (random.random(),
27 |             random.random())
28 |         self.size = len(domain)
```

`RBN` 类是关系信念网络。关系信念网络由一个标题、一组参数化变量和一组参数化因子组成。

```
29 | class RBN(Displayable):
```

```
python
def __init__(self, title, parvars, parfactors):
    self.title = title
    self.parvars = parvars
    self.parfactors = parfactors
    self.log_vars = {V for PV in parvars for V in PV.log_vars}
```

信念网络的基化，为每个逻辑变量提供一个群体，结果是一个信念网络，任何信念网络推理算法都适用。

```
python
def ground(self, populations, offsets=None):
    """Ground the belief network with the populations of the logical variables.
    populations is a dictionary that maps each logical variable to the list of individuals.
    Returns a belief network representation of the grounding.
    """
    assert all(lv in populations for lv in self.log_vars), f"{[lv for lv in self.log_vars if lv not in populations]} have no population"
    self.cps = []  # conditional probabilities in the grounding
    self.var_dict = {}  # ground variables created
    for pp in self.parfactors:
        self.ground_parfactor(pp, list(self.log_vars), populations, {}, offsets)
    return BeliefNetwork(self.title+"_grounded",
                         self.var_dict.values(), self.cps)
```

```
python
def ground_parfactor(self, parfactor, lvs, populations, context, offsets):
    """
    parfactor is the parfactor to get instances of
    lvs is a list of the logical variables in parfactor not assigned in context
    populations is {logical_variable: population} dictionary
    context is a {logical_variable:value} dictionary for logical_variable in parfactor
    offsets a {loc_var:(x_offset,y_offset)} dictionary or None
    """
    if lvs == []:
        if isinstance(parfactor, Prob):
            self.cps.append(Prob(self.ground_pvr(parfactor.child,context,offsets),
                                [self.ground_pvr(p,context,offsets)
                                 for p in parfactor.parents],
                                parfactor.values))
        else:
            print("Parfactor not implemented for",parfactor,"of type",type(parfactor))
    else:
        for val in populations[lvs[0]]:
```

```
65             self.ground_parfactor(parfactor, lvs[1:], populations,
66                                 {lvs[0]:val}|context, offsets)
67 
68     def ground_pvr(self, prv, context, offsets):
69         """grounds a parametrized random variable with respect to a context
70         prv is a parametrized random variable
71         context is a logical_variable:value dictionary that assigns all
72             logical variables in prv
73         offsets a {loc_var:(x_offset,y_offset)} dictionary or None
74         """
75         if isinstance(prv,ParVar):
76             args = tuple(context[lv] for lv in prv.log_vars)
77             if (prv,args) in self.var_dict:
78                 return self.var_dict[(prv,args)]
79             else:
80                 new_gv = GrVar(prv, args, offsets)
81                 self.var_dict[(prv,args)] = new_gv
82                 return new_gv
83         else: # allows for non-parametrized random variables
84             return prv
```

`GrVar` 是通过将参数化随机变量与逻辑变量的值元组进行基化而构造的变量。

```
84 class GrVar(Variable):
85     """Grounded Variable"""
86     def __init__(self, parvar, args, offsets = None):
87         """A grounded variable
88         parvar is the parametrized variable
89         args is a tuple of a value for each random variable
90         offsets is a map between the value and the (x,y) offsets
91         """
92         if offsets:
93             pos = sum_positions([parvar.position]+[offsets[a] for a in
94                                 args])
95         else:
96             pos = sum_positions([parvar.position,
97                                 (random.uniform(-0.2,0.2),random.uniform(-0.2,0.2))])
98         Variable.__init__(self,parvar.name+"("+",".join(args)+")",
99                          parvar.domain, pos)
100        self.parvar= parvar
101        self.args = tuple(args)
102        self.hash_value = None
103 
104    def __hash__(self):
105        if self.hash_value is None: # only hash once
106            self.hash_value = hash((self.parvar, self.args))
107        return self.hash_value
108 
109    def __eq__(self, other):
```

## 17.2. 关系概率模型

以下是对 Poole 和 Mackworth [2023] 中示例 17.5-17.7 的一种表示。此处使用“成绩”表示的盘模型（Plate Model）如图 17.4 所示。`obs` 中的观察值对应于图 17.3 的数据集。`grades_gr` 中的接地（grounding）对应于图 17.5，但也包含了回答查询所需的所有成绩变量（见下方练习）。

请在 Python shell 中尝试被注释掉的查询：

```python
Int = ParVar("Intelligent", ["St"], boolean, position=(0.0,0.7))
Grade = ParVar("Grade", ["St","Co"], ["A", "B", "C"], position=(0.2,0.6))
Diff = ParVar("Difficult", ["Co"], boolean, position=(0.3,0.9))

pg = Prob(Grade, [Int, Diff],
          [[{"A": 0.1, "B":0.4, "C":0.5},
            {"A": 0.01, "B":0.09, "C":0.9}],
           [{"A": 0.9, "B":0.09, "C":0.01},
            {"A": 0.5, "B":0.4, "C":0.1}]])
pi = Prob( Int, [], [0.5, 0.5])
pd = Prob( Diff, [], [0.5, 0.5])
grades = RBN("Grades RBN", {Int, Grade, Diff}, {pg,pi,pd})

students = ["s1", "s2", "s3", "s4"]
st_offsets = {st:(0,-0.2*i) for (i,st) in enumerate(students)}
courses = ["c1", "c2", "c3", "c4"]
co_offsets = {co:(0.2*i,0) for (i,co) in enumerate(courses)}
grades_gr = grades.ground({"St": students, "Co": courses},
                          offsets= st_offsets | co_offsets)

obs = {GrVar(Grade,["s1","c1"]):"A", GrVar(Grade,["s2","c1"]):"C",
       GrVar(Grade,["s1","c2"]):"B",
       GrVar(Grade,["s2","c3"]):"B", GrVar(Grade,["s3","c2"]):"B",
       GrVar(Grade,["s4","c3"]):"B"}

# grades_rc = ProbRC(grades_gr)
# grades_rc.show_post({GrVar(Grade,["s1","c1"]):"A"},fontsize=10)
#
# grades_rc.show_post({GrVar(Grade,["s1","c1"]):"A",GrVar(Grade,["s2","c1"]):"C"})
#
# grades_rc.show_post({GrVar(Grade,["s1","c1"]):"A",GrVar(Grade,["s2","c1"]):"C",
# GrVar(Grade,["s1","c2"]):"B"})
# grades_rc.show_post(obs,fontsize=10)
```

![](img/4876dd46faf0697561fe235299a6bed6_378_0.png)

图 17.4：具有三个观察值的接地网络

```python
# grades_rc.query(GrVar(Grade,["s3","c4"]), obs)
# grades_rc.query(GrVar(Grade,["s4","c4"]), obs)
# grades_rc.query(GrVar(Int,["s3"]), obs)
# grades_rc.query(GrVar(Int,["s4"]), obs)
```

图 17.4 展示了在上面代码中执行第3次 `show_post` 后（观察到3个成绩），接地变量上的分布。

**练习 17.5** 与使用带有 `grades_rs` 的 `CF_learner` 相比，使用此公式有何优缺点？请思考过拟合问题，以及参数从何而来。

**练习 17.6** 上述接地过程为总体中个体的每一种可能组合的每个元素都创建了一个随机变量。请修改它，使其只为回答查询创建所需数量的随机变量。例如，对于上述观察和查询，只需要创建 Poole 和 Mackworth [2023] 图 17.5 中的变量。

## 第 18 章

## 版本历史

-   2023-12-06 版本 0.9.12: Datalog (第 15 章) 和三元组存储 (第 16 章) 的自顶向下证明
-   2023-11-21 版本 0.9.11 更新并简化了关系学习，展示关系信念网络
-   2023-11-07 版本 0.9.10 改进了决策论规划 (MDP) 和强化学习的图形用户界面和测试用例。
-   2023-10-6 版本 0.9.8 用于搜索、贝叶斯学习、因果关系的图形用户界面以及许多小改动。
-   2023-07-31 版本 0.9.7 包含关系概率模型及一些小改动
-   2023-06-06 版本 0.9.6 控制器更加一致。许多小改动。
-   2022-08-13 版本 0.9.5 主要修订，包括用于因果关系和深度学习的额外代码
-   2021-07-08 版本 0.9.1 更新了 CSP 代码，使其与概率代码使用的变量表示法一致
-   2021-05-13 版本 0.9.0 对第 8 章和第 9 章进行了重大修订。引入递归条件化，简化了大量代码。新增多智能体强化学习章节。
-   2020-11-04 版本 0.8.6 简化了用于 MDP 的值迭代。
-   2020-10-20 版本 0.8.4 简化了规划并修复了弧代价问题。
-   2020-07-21 版本 0.8.2 在约束中添加了位置和字符串属性
-   2019-09-17 版本 0.8.0 由于 Donato Meoli 发现的错误，重新表示了积木世界 (第 6.1.2 节)。

## 参考文献

Chen, T. and Guestrin, C. (2016), Xgboost: A scalable tree boosting system. In *KDD '16: 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, pages 785–794, URL https://doi.org/10.1145/2939672.2939785. 184

Chollet, F. (2021), *Deep Learning with Python*. Manning. 187

Dua, D. and Graff, C. (2017), UCI machine learning repository. URL http://archive.ics.uci.edu/ml. 149

Glorot, X. and Bengio, Y. (2010), Understanding the difficulty of training deep feedforward neural networks. In *Thirteenth International Conference on Artificial Intelligence and Statistics*, pages 249–256, URL https://proceedings.mlr.press/v9/glorot10a.html. 188

Harper, F. M. and Konstan, J. A. (2015), The MovieLens datasets: History and context. *ACM Transactions on Interactive Intelligent Systems*, 5(4). 372

Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., and Liu, T.-Y. (2017), LightGBM: A highly efficient gradient boosting decision tree. In *Advances in Neural Information Processing Systems 30*. 184

Koren, Y., Bell, R., and Volinsky, C. (2009), Matrix factorization techniques for recommender systems. *IEEE Computer*, 42(8):30–37. 365

Lichman, M. (2013), UCI machine learning repository. URL http://archive.ics.uci.edu/ml. 149

Pérez, F. and Granger, B. E. (2007), IPython: a system for interactive scientific computing. *Computing in Science and Engineering*, 9(3):21–29, URL https://ipython.org. 10

Poole, D. L. and Mackworth, A. K. (2023), *Artificial Intelligence: foundations of computational agents*. Cambridge University Press, 3rd edition, URL https://artint.info. 9, 25, 27, 48, 49, 50, 76, 114, 123, 207, 211, 212, 218, 220, 290, 293, 294, 296, 310, 312, 318, 322, 325, 346, 352, 354, 356, 362, 365, 378, 379

## 索引

-   α-β 剪枝, 343
-   A* 搜索, 53
-   A* Search, 60
-   动作, 125
-   智能体, 25, 307
-   最大值参数, 19
-   赋值, 71, 201
-   可假设的, 119
-   异步值迭代, 302
-   增强特征, 160
-   贝叶斯网络, 208
-   信念网络, 208
-   积木世界, 128
-   布尔特征, 150
-   自底向上证明, 112
-   分支定界搜索, 64
-   类
    -   Action_instance, 142
    -   Agent, 26
    -   Arc, 42
    -   Askable, 109
    -   Assumable, 119
    -   BNfromDBN, 250
    -   BeliefNetwork, 208
    -   Boosted_dataset, 181
    -   Boosting_learner, 182
    -   Branch_and_bound, 106
    -   CF_learner, 365
    -   CPD, 203
    -   CPDrename, 249
    -   CSP, 71
    -   CSP_from_STRIPS, 138
    -   Clause, 109, 350
    -   Con_solver, 86
    -   ConstantCPD, 203
    -   Constraint, 70
    -   DBN, 249
    -   DBNVEfilter, 251
    -   DBNvariable, 247
    -   DF_Branch_and_bound, 65
    -   DT_learner, 167
    -   Data_from_file, 157
    -   Data_from_files, 159
    -   Data_set, 151
    -   Data_set_augmented, 160
    -   DecisionFunction, 283
    -   DecisionNetwork, 276
    -   DecisionVariable, 275
    -   Displayable, 18
    -   Dist, 207
    -   Dropout_layer, 194
    -   EM_learner, 261
    -   Env_from_MDP, 311
    -   Environment, 26
    -   Evaluate, 156
    -   Factor, 201
    -   FactorMax, 288
    -   FactorObserved, 224
    -   FactorRename, 248
    -   FactorSum, 225
    -   Forward_STRIPS, 131
    -   FrontierPQ, 59
    -   GTB_learner, 184
    -   GibbsSampling, 234
    -   GrVar, 377
    -   GraphicalModel, 208
    -   GridDomain, 300
    -   HMM, 238
    -   HMMVEfilter, 240
    -   HMM_Controlled, 241
    -   HMM_Local, 242
    -   HMMparticleFilter, 244
    -   IFeq, 206
    -   InferenceMethod, 216, 267
    -   KB, 110, 352
    -   KBA, 119
    -   KBT, 362
    -   K_fold_dataset, 172
    -   K_means_learner, 257
    -   Layer, 187
    -   Learner, 162
    -   LikelihoodWeighting, 230
    -   Linear_complete_layer, 189
    -   Linear_complete_layer_RMS_Prop, 193
    -   Linear_complete_layer_momentum, 193
    -   Linear_learner, 175
    -   LogisticRegression, 204
    -   MDP, 289
    -   MDPtiny, 293
    -   Magic_sum, 341
    -   Model_based_reinforcement_learner, 325
    -   Monster_game_env, 296, 312
    -   NN, 191
    -   Node, 339
    -   NoisyOR, 204
    -   POP_node, 142
    -   POP_search_from_STRIPS, 143
    -   ParVar, 375
    -   ParticleFiltering, 231
    -   Partyenv, 310
    -   Path, 45
    -   Planning_problem, 126
    -   Plot_env, 36
    -   Plot_prices, 29
    -   Predict, 164
    -   Prob, 205
    -   ProbDT, 206
    -   ProbRC, 220
    -   ProbSearch, 218
    -   Q_learner, 315
    -   RBN, 375
    -   RC_DN, 284
    -   RL_agent, 308
    -   RL_env, 307
    -   Rating_set, 372
    -   ReLU_layer, 190
    -   Regression_STRIPS, 135
    -   RejectionSampling, 229
    -   Rob_body, 32
    -   Rob_env, 31
    -   Rob_middle_layer, 34
    -   Rob_top_layer, 35
    -   Runtime_distribution, 102
    -   SARSA, 317
    -   SARSA_LFA_learner, 331
    -   SLSearcher, 95
    -   STRIPS_domain, 126
    -   SamplingInferenceMethod, 229
    -   Search_from_CSP, 83, 85
    -   Search_problem, 41
    -   Search_problem_from_explicit_graph, 43
    -   Search_with_AC_from_CSP, 94
    -   Searcher, 53
    -   SearcherGUI, 56
    -   SearcherMPP, 62
    -   Show_Localization, 242

https://aipython.org

版本 0.9.12

2024年1月18日

## 索引

- Sigmoid层, 190
- 软约束 (SoftConstraint), 105
- 状态 (State), 130
- 条件动作规划 (Strips), 125
- 子目标 (Subgoal), 135
- TP智能体 (TP_agent), 29
- TP环境 (TP_env), 28
- 表格化因子 (TabFactor), 205
- 三元组存储 (TripleStore), 359
- 可更新优先队列 (Updatable_priority_queue), 101
- 效用 (Utility), 275
- 效用表 (UtilityTable), 275
- 变量消除 (VE), 224
- 决策网络变量消除 (VE_DN), 287
- 变量 (Variable), 69
- 子句 (clause), 109
- 协同过滤 (collaborative filtering), 365
- 推导式 (comprehensions), 12
- 条件 (condition), 70
- 条件概率分布 (conditional probability distribution, CPD), 203
- 一致性算法 (consistency algorithms), 86
- 约束 (constraint), 70
- 约束满足问题 (constraint satisfaction problem), 69
- CPD (条件概率分布), 203
- 交叉验证 (cross validation), 171
- CSP (约束满足问题), 69
  - 一致性 (consistency), 86
  - 域分裂 (domain splitting), 89, 93
  - 搜索 (search), 84
  - 随机局部搜索 (stochastic local search), 95
- 柯里化 (currying), 74
- 数据日志 (datalog), 349
- 数据集 (dataset), 150
- DBN (动态贝叶斯网络)
  - 滤波 (filtering), 251
  - 展开 (unrolling), 250
- DBN (动态贝叶斯网络), 247
- 调试 (debugging), 115
- 决策网络 (decision network), 275
- 决策树学习 (decision tree learning), 167
- 决策树因子 (decision tree factors), 206
- 深度学习 (deep learning), 187
- 显示 (display), 19
- 可显示类 (Displayable), 18
- 域分裂 (domain splitting), 89, 93
- Dropout, 194
- 动态贝叶斯网络 (dynamic belief network, DBN), 247
  - 表示 (representation), 247
- 期望最大化 (EM), 261
- 环境 (environment), 25, 26, 307
- 误差 (error), 155
- 示例 (example), 150
- 解释 (explanation), 115
- 显式图 (explicit graph), 43
- 因子 (factor), 201, 205
- factor_times, 225
- 特征 (feature), 150, 152
- 特征工程 (feature engineering), 149
- 文件
  - agentBuying.py, 28
  - agentEnv.py, 31
  - agentFollowTarget.py, 38
  - agentMiddle.py, 34
  - agentTop.py, 35
  - agents.py, 26
  - cspConsistency.py, 86
  - cspConsistencyGUI.py, 91
  - cspDFS.py, 83
  - cspExamples.py, 74
  - cspProblem.py, 70
  - cspSLS.py, 95
  - cspSearch.py, 85
  - cspSoft.py, 105
  - decnNetworks.py, 275
  - display.py, 18
  - knowledgeGraph.py, 359
  - knowledgeReasoning.py, 362
  - learnBayesian.py, 253
  - learnBoosting.py, 181
  - learnCrossValidation.py, 172
  - learnDT.py, 167
  - learnEM.py, 261
  - learnKMeans.py, 257
  - learnLinear.py, 175
  - learnNN.py, 187
  - learnNoInputs.py, 164
  - learnProblem.py, 150
  - logicAssumables.py, 119
  - logicBottomUp.py, 112
  - logicExplain.py, 115
  - logicNegation.py, 122
  - logicProblem.py, 109
  - logicRelation.py, 349
  - logicTopDown.py, 114
  - masLearn.py, 344
  - masMiniMax.py, 342
  - masProblem.py, 339
  - mdpExamples.py, 290
  - mdpGUI.py, 300
  - mdpProblem.py, 289
  - probCounterfactual.py, 269
  - probDBN.py, 247
  - probDo.py, 267
  - probExamples.py, 210
  - probFactors.py, 201
  - probGraphicalModels.py, 208
  - probHMM.py, 238
  - probLocalization.py, 241
  - probRC.py, 218
  - probStochSim.py, 227
  - probVE.py, 224
  - pythonDemo.py, 13
  - relnCollFilt.py, 365
  - relnExamples.py, 352
  - relnProbModels.py, 375
  - rlExamples.py, 310
  - rlFeatures.py, 331
  - rlGUI.py, 334
  - rlGameFeature.py, 328
  - rlModelLearner.py, 325
  - rlProblem.py, 307
  - rlQExperienceReplay.py, 320
  - rlQLearner.py, 315
  - rlStochasticPolicy.py, 322
  - searchBranchAndBound.py, 65
  - searchExample.py, 47
  - searchGUI.py, 56
  - searchGeneric.py, 53
  - searchGrid.py, 63
  - searchMPP.py, 62
  - searchProblem.py, 41
  - searchTest.py, 66
  - stripsCSPPlanner.py, 138
  - stripsForwardPlanner.py, 130
  - stripsHeuristic.py, 133
  - stripsPOP.py, 142
  - stripsProblem.py, 125
  - stripsRegressionPlanner.py, 135
  - utilities.py, 19
  - variable.py, 69
- 滤波 (filtering), 240, 244
  - DBN, 251
- 翻转 (flip), 20
- 前向规划 (forward planning), 130
- frange, 152
- ftype, 152
- 游戏 (game), 339
- 吉布斯采样 (Gibbs sampling), 234
- 图模型 (graphical model), 208
- 启发式规划 (heuristic planning), 132, 137
- 隐马尔可夫模型 (hidden Markov model), 238
- 分层控制器 (hierarchical controller), 31
- HMM (隐马尔可夫模型)
  - 精确滤波 (exact filtering), 240
  - 粒子滤波 (particle filtering), 244
- HMM (隐马尔可夫模型), 238
- 重要性采样 (importance sampling), 231
- 交互
  - 证明 (proofs), 116
- ipython, 10
- k均值聚类 (k-means), 257
- 核 (kernel), 160
- 知识库 (knowledge base), 110
- 知识图谱 (knowledge graph), 359
- 学习器 (learner), 162
- 学习 (learning), 149–199, 253–265, 307–338, 365–375
  - 交叉验证 (cross validation), 171
  - 决策树 (decision tree), 167
  - 深度 (deep), 187–199
  - 深度学习 (deep learning), 187
  - 期望最大化 (EM), 261
  - k均值聚类 (k-means), 257
  - 线性回归 (linear regression), 175
  - 线性分类 (linear classification), 175
  - 神经网络 (neural network), 187
  - 无输入 (no inputs), 163
  - 强化 (reinforcement), 307–338
  - 关系型 (relational), 365
  - 监督 (supervised), 149–186
  - 不确定性 (with uncertainty), 253–265
- LightGBM, 184
- 似然加权 (likelihood weighting), 230
- 线性回归 (linear regression), 175
- 线性分类 (linear classification), 175
- 定位 (localization), 241
- 逻辑程序 (logic program), 349
- 逻辑回归 (logistic regression), 203
- logit, 176, 177
- 损失 (loss), 155
- 魔方 (magic square), 340
- 魔术和游戏 (magic-sum game), 340
- 马尔可夫链蒙特卡洛 (Markov Chain Monte Carlo), 234
- 马尔可夫决策过程 (Markov decision process), 289
- max_display_level, 19
- MCMC (马尔可夫链蒙特卡洛), 234
- MDP (马尔可夫决策过程), 289, 311
  - GUI, 300
- 方法
  - *consistent*, 72
  - *holds*, 71
  - *maxh*, 133
  - *zero*, 131
- 极小极大 (minimax), 339
- 极小极大算法 (minimax algorithm), 342
- 最小集 (minsets), 120
- 基于模型的强化学习器 (model-based reinforcement learner), 324
- 多智能体系统 (multiagent system), 339
- 多路径剪枝 (multiple path pruning), 62
- 井字棋 (naughts and crosses), 340
- n皇后问题 (n-queens problem), 82
- 朴素搜索概率推理 (naive search probabilistic inference), 218
- 神经网络 (neural network), 187
- 噪声或 (noisy-or), 204
- NotImplementedError, 26
- 偏序规划器 (partial-order planner), 142
- 粒子滤波 (particle filtering), 231
  - HMM (隐马尔可夫模型), 244
- 规划 (planning), 125–147, 275–306
  - CSP (约束满足问题), 138
  - 决策网络 (decision network), 275
  - 前向 (forward), 130
  - MDP (马尔可夫决策过程), 289
  - 偏序 (partial order), 142
  - 回归 (regression), 135
  - 确定性 (with certainty), 125–147
  - 带学习 (with learning), 324
  - 不确定性 (with uncertainty), 275–306
- 绘图
  - 按时间的智能体 (agents in time), 29
  - 强化学习 (reinforcement learning), 309
  - 机器人环境 (robot environment), 36
  - 运行时分布 (run-time distribution), 102
  - 随机模拟 (stochastic simulation), 236
- 预测器 (predictor), 155
- Prob, 205
- 概率推理方法 (probabilistic inference methods), 216
- 概率 (probability), 201
- 证明
  - 自底向上 (bottom-up), 112
  - 解释 (explanation), 115
  - 自顶向下 (top-down), 114, 354
- 命题 (proposition), 109
- Python, 9
- Q学习 (Q learning), 315
- 查询 (query), 216
- queryD0, 267
- RC (递归条件化), 220, 284
- 递归条件化 (recursive conditioning), 220
- 递归条件化 (recursive conditioning, RC), 220
- 决策网络的递归条件化 (recursive conditioning for decision networks), 284
- 回归规划 (regression planning), 135
- 强化学习 (reinforcement learning), 307–338
  - 环境 (environment), 307
  - 基于特征 (feature-based), 327
  - 基于模型 (model-based), 324
  - Q学习 (Q-learning), 315
- 拒绝采样 (rejection sampling), 229
- 关系学习 (relational learning), 365
- 关系 (relations), 349
- ReLU, 190
- 重采样 (resampling), 232
- 机器人
  - 身体 (body), 32
  - 环境 (environment), 31
  - 中间层 (middle layer), 34
  - 绘图 (plotting), 36
  - 顶层 (top layer), 35
- 机器人配送领域 (robot delivery domain), 126
- 运行时 (run time), 16
- 运行时分布 (runtime distribution), 102
- 采样 (sampling), 227
  - 重要性采样 (importance sampling), 231
  - 信念网络 (belief networks), 229
  - 似然加权 (likelihood weighting), 230
  - 粒子滤波 (particle filtering), 231
  - 拒绝 (rejection), 229
- SARSA, 317
- 作用域 (scope), 70
- 搜索 (search), 41
  - A*, 53
  - 分支定界 (branch-and-bound), 64
  - 多路径剪枝 (multiple path pruning), 62
- search_with_any_conflict, 97
- search_with_var_pq, 99
- 显示 (show), 72, 209
- sigmoid, 176
- softmax, 177
- 随机局部搜索 (stochastic local search), 95
  - 任意冲突 (any-conflict), 97
  - 两阶段选择 (two-stage choice), 98
- 随机模拟 (stochastic simulation), 227
- 表格化因子 (tabular factor), 205
- 测试
  - SLS, 103
- 井字棋 (tic-tac-toe), 340
- 自顶向下证明 (top-down proof), 114, 354
- 三元组存储 (triple store), 359, 362
- 不确定性 (uncertainty), 201
- 统一 (unification), 351, 352
- 单元测试 (unit test), 21, 61, 82, 113, 114, 116
- 展开
  - DBN (动态贝叶斯网络), 250
- 可更新优先队列 (updatable priority queue), 101
- 效用 (utility), 275
- 效用表 (utility table), 275
- 值迭代 (value iteration), 299
- 变量 (variable), 69
- 变量消除 (variable elimination, VE), 224
- 决策网络的变量消除 (variable elimination for decision networks), 287
- VE (变量消除), 224
- XGBoost, 184
- 产生式 (yield), 14