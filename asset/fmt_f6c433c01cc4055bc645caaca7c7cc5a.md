
`text = "hello"` **将**变量 `text` 的值**设置为**字符串 `hello`

请记住，赋值运算符右侧的变量值保持不变。例如：

`new = text` **将**变量 `text` 的值**复制到**变量 `new`

> **常见错误：**
>
> 变量 `text` 的值是被 “复制” 到变量 `new`，而不是 “移动” 到变量 `new`。

## 关键概念

### 缩进

**缩进**是 Python 中非常重要的语法。它通过指明语句所属的分支来展示程序的逻辑结构。请注意，使用缩进时，`else` 关键字必须与相应的 `if` 关键字对齐。在 Colab 中，按 `Tab` 或 `Shift + Tab` 可以为选中的代码分别添加或移除缩进。

示例程序：`example_indent`

```python
if name == "Liz":
    print("Hello Liz")
    print("How are you?")
else:
    print("Who are you?")
    print("What is your name")
```

**图 33** *Python 程序中的缩进*

练习册：`AI&Python_Worksheet_3.2_en`

本练习册包含更多关于条件语句的练习。

## 3.3 智能灯

“嘿 Siri，帮我开灯！” 如今，我们只需拿起智能手机，点击屏幕上的按钮或发出简单的语音指令，就能控制家中的照明。这是利用技术打造智能家居的一个例子。

### 练习 3.2

#### 编写

1. 在练习 3.1 的笔记本中，点击 `+Code` 添加一个单元格。
2. 根据下图编写程序。点击单元格中的 ▶ 运行程序。

#### 理解

要获得上图所示的输出，我们应该在文本输入框中输入什么？

`on`

#### 修改

我要睡觉了。如何关掉灯泡？

你可以在程序中添加一个条件语句，使得灯泡在接收到 `off` 后关闭。

完成以下程序，然后点击单元格中的 ⏵ 运行程序。看看在你输入 `off` 后灯是否熄灭。⚙ 建议方案：`exercise 3.2.2`

```python
import display
text = input("Turn your light: ")
if text == "on":
    display.showImage("light_bulb_on.png")
if text == "off":
    display.showImage("light_bulb_off.png")
```

思考一下为什么我们不使用 `if-else` 条件语句。

用户可能会输入错误的指令，即除了 `on` 和 `off` 以外的字符串。如果使用 `if-else` 条件语句，当用户输入除了 `on` 以外的字符串时，灯泡就会被关闭。

说明以下程序无法正常运行的原因。

| Python 代码及错误信息 | 错误原因 |
|---|---|
| `1 import display`<br>`2 text = input("Turn your light: ")`<br>`3 if text = "on":`<br>`4     display.showImage("light_bulb_on.png")`<br>`File "<ipython-input-6-477c1de02c31>", line 3`<br>`    if text = "on":`<br>`      ^`<br>`SyntaxError: invalid syntax` | 条件中应使用关系运算符 `==`，而不是赋值运算符 `=`。 |
| `1 import display`<br>`2 text = input("Turn your light: ")`<br>`3 if text == "on":`<br>`4 display.showImage("light_bulb_on.png")`<br>`File "<ipython-input-7-29bd4aeb7f57>", line 4`<br>`    display.showImage("light_bulb_on.png")`<br>`      ^`<br>`IndentationError: expected an indented block` | 第 4 行应添加缩进。 |
| `1 import display`<br>`2 text = input("Turn your light: ")`<br>`3 if text == "on":`<br>`4     display.showImage("light_bulb_on.png")`<br>`5     print("Turned on")`<br>`6 if text == "off":`<br>`7     display.showImage("light_bulb_on.png")`<br>`8     print("Turned off")`<br><br>`File "<ipython-input-8-7c002cff619a>", line 5`<br>`    print("Turned on")`<br>`    ^`<br>`IndentationError: unexpected indent` | 不能随意添加缩进。<br>第 5 行的缩进应移除。 |
| `1 import display`<br>`2 text = input("Turn your light: ")`<br>`3 if text == "on"`<br>`4     display.showImage("light_bulb_on.png")`<br><br>`File "<ipython-input-9-94cdc65e74b7>", line 3`<br>`    if text == "on"`<br>`                 ^`<br>`SyntaxError: invalid syntax` | 语法错误。<br>应在条件后添加冒号 `:`。 |

#### AB AC 修改

> 我们已经学习了如何让程序识别语音。让我们应用这些知识来制作一个声控灯泡吧！
>
> 让我们把键盘输入改为语音输入！

**1** 为以下声控灯泡完成程序：

```python
import cloudspeech
import display
print("Say something...")
text = cloudspeech.recognise()
if text == None :
    print("Sorry I can't hear you.")
if text == "on" :
    display.showImage("light_bulb_on.png")
if text == "off" :
    display.showImage("light_bulb_off.png")
```

⚙ 建议方案：`exercise 3.2.3`

## AI 与 PYTHON

## 检查点 3.1

本检查点可在 iClass 活动中完成。教师可提醒学生在平台上提交答案。

1. 研究以下 Python 程序：

```python
x = 5
y = 5
if x == y:
    print("They are equal.")
if x != y:
    print("They are not equal.")
```

示例程序：`checkpoint 3.1.1`

该程序的输出是什么？

- A. They are equal.
- B. They are not equal.
- C. They are equal.
  They are not equal.
- D. 无输出

2. 阅读以下程序：

```python
if x == 100:
    print("Excellent")
if x > 75:
    print("Good")
if x > 50:
    print("Fair")
else:
    print("Fail")
```

示例程序：`checkpoint 3.1.2`

如果 `x` 的值为 50，程序将输出什么？

- A. Excellent
- B. Good
- C. Fair
- D. Fail

3. 继上一题，如果 `x` 的值为 100，程序将输出什么？

- Excellent
- Good
- Fair

## 在线评测

以下练习可在 Online Judge 中自动评分。平台上还有额外练习。

4. 完成以下 Python 程序，该程序用于判断变量 `x` 的值是否为正数。

建议方案：`checkpoint 3.1.4`

```python
if x > 0 :
    print("This is a positive number.")
else:
    print("This is not a positive number.")
```

5. 阅读以下程序：

示例程序：`checkpoint 3.1.5`

```python
print("What is the first letter in English alphabet?")
answer = input()
if answer == "A":
    print("Correct")
else:
    print("Incorrect")
```

(a) 为什么上述程序无法执行？

条件中使用了 `=` 而不是 `==`。

(b) 找出并修改包含错误的行，使程序能正确运行。

将第 3 行的条件改为 `answer == "A"`。

6. Edwin 正在编写一个 Python 程序。他将三个数字分别存储在变量 `a`、`b` 和 `c` 中。为他完成以下程序以找出最大值。

建议方案：`checkpoint 3.1.6`

```python
a = float(input())
b = float(input())
c = float(input())
if a > b:
    max = a
else:
    max = b
if c > max:
    max = c
print("The maximum value is", max)
```

## 3.4 自然语言处理技术

“开”，“开”？“开”！“开”……

为什么灯泡总是忽视我，仿佛我不在这里？

这是正常的！云端语音服务设计用于识别完整的句子，而不是单个词语。

自然语言处理（NLP）是一种人工智能技术，它将语言学和机器学习结合起来，用于分析、处理和生成自然语言。这项技术使计算机能够理解人类的语言。

![](img/a9395c68cea5d0e57dd4d9cd66171147_53_0.png)

人类语言中有各种语法规则和结构。此外，一个词可能有多种解释和含义。借助 NLP，计算机可以执行不同类型的文本处理，例如文本分析、信息提取和情感分析。这些操作通过解决语言的多样性和模糊性，帮助计算机更好地理解文本。

NLP 不仅用于语音识别，也用于我们在上一章学过的人工智能翻译。

那么，我是否应该用完整的句子来说？但是，下达一个开灯指令的方式有数百种，例如：

- 打开 LED
- 请打开 LED
- 我想开灯
- 开灯
- 保持灯亮着
- 灯会亮起来
- 打开 LED
- 请打开 LED

解决方案并不像你想象的那么复杂。我们只需要检查句子中是否包含一个给定的词。

### 练习 3.3

#### 编写

1. 在练习 3.2 的笔记本中，点击 `+ Code` 添加一个单元格。
2. 根据下图编写程序。点击单元格中的 ▶ 运行程序。

```
1 import display
2 text = input("Turn your light: ")
3 if "on" in text:
4     display.showImage("light_bulb_on.png")

Turn your light: [Input Box]
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_54_0.png)

- 当你在文本输入框中输入 `keep on` 时，灯泡会显示吗？是 / 否
- 当你在文本输入框中输入 `Turn It On` 时，灯泡会显示吗？否
- 当你在文本输入框中输入 `ON and ON` 时，灯泡会显示吗？否
- 当你在文本输入框中输入 `moon` 时，灯泡会显示吗？是

#### 理解

要检查一个字符串是否在另一个字符串中，我们可以使用关键字 `in`。例如，`"on" in text` 会检查字符串 `on` 是否在字符串 `text` 中。

![](img/a9395c68cea5d0e57dd4d9cd66171147_54_1.png)

#### 修改

1. 补全以下程序，使得用户在输入 `on` 或 `off` 后，程序能够控制灯泡。

```
import display
text = input("Turn your light: ")
if ________ "on" in text ________:
    display.showImage("light_bulb_on.png")
if ________ "off" in text ________:
    display.showImage("light_bulb_off.png")
```

当在文本输入框中输入 `switch off` 时，哪个灯泡会显示？on / off

当在文本输入框中输入 `turn off and on` 时，哪个灯泡会显示？both

![](img/a9395c68cea5d0e57dd4d9cd66171147_55_0.png)

> 哇，它在闪烁！我怎样才能确保每次只显示一个灯泡？
>
> 让我们来改变条件语句的结构。

2. 根据下图修改程序，将第二个条件语句中的 `if` 改为 `elif`。点击单元格中的[播放图标]运行程序。

```
1 import display
2 text = input("Turn your light: ")
3 if "on" in text:
4   display.showImage("light_bulb_on.png")
5 elif "off" in text:
6   display.showImage("light_bulb_off.png")
```

这次在文本输入框中输入 `turn off and on` 时，哪个灯泡会显示？

on

#### 理解

通过使用 `if-elif` 条件语句，我们可以设置具有多个条件的用例，并确保一次只执行一组指令。以上面的代码为例：

- 当条件 1 为真时，执行指令 1。
- 当条件 1 为假且条件 2 为真时，执行指令 2。
- 当条件 1 和条件 2 都为假时，此条件语句结束。

```
condition 1
if "on" in text:
    display.showImage("light_bulb_on.png")        ] 指令 1
condition 2
elif "off" in text:
    display.showImage("light_bulb_off.png")       ] 指令 2
```

此代码的流程图如下：

![](img/a9395c68cea5d0e57dd4d9cd66171147_56_0.png)

#### 提示

以下代码的选择结构与上述代码相同：

```
if "on" in text:
    display.showImage("light_bulb_on.png")
else:
    if "off" in text:
        display.showImage("light_bulb_off.png")
```

## 嵌套条件语句

通过将一个或多个条件语句放入另一个条件语句的分支中，可以形成**嵌套条件语句**。嵌套条件语句根据前一个条件的结果来决定是否进入另一个条件语句。以下是嵌套条件结构的示例：

```
if name == "Peter":
    if lastname == "Chan":
        print("Hello Peter Chan")
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_57_0.png)

**图 36** Python 程序中的嵌套条件语句

**图 37** micro:bit 积木程序中的嵌套条件语句

- **`if-elif` 条件语句**

  此条件语句仅嵌套在 `else` 分支中。程序按顺序检查每个条件，直到找到第一个为真的条件。然后执行相应的语句，之后程序结束。如果没有任何条件为真，程序将执行 `else` 体（如果有的话）。

```
if condition == "1":
    print("block 1")
elif condition == "2":
    print("block 2")
elif condition == "3":
    print("block 3")
else:
    print("other block")
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_57_1.png)

**图 38** Python 程序中的 `if-elif` 条件语句

**图 39** micro:bit 积木程序中的 `if-elif` 条件语句

![](img/a9395c68cea5d0e57dd4d9cd66171147_58_0.png)

### 提示

![](img/a9395c68cea5d0e57dd4d9cd66171147_58_1.png)

工作表：`AI&Python_Worksheet_3.4_en`

本工作表包含更多关于逻辑错误的练习。

在编写程序时，可能会发生各种错误，这些错误会阻止代码正确执行，甚至可能导致错误的结果。理解不同程序错误的原因可以让我们有效地进行调试。下表列出了两种常见类型的错误：

| | 语法错误 | 逻辑错误 |
|---|---|---|
| 定义 | 代码因违反编程语言的规则而无法编译和执行。 | 程序功能异常或产生错误结果，原因是逻辑流程不正确。 |
| 示例 | - 缺少冒号<br>- 关键字拼写错误<br>- 大小写错误<br>- 缺少缩进或括号 | - 顺序错误<br>- 条件语句的控制结构错误 |
