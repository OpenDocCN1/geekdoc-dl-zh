# 信息通信技术教育：i世代的AI与Python（教师指南）






![](img/a9395c68cea5d0e57dd4d9cd66171147_0_0.png)



# 人工智能时代

建议课时：80分钟

教学演示文稿：AI&Python_PPT_Ch1_en

- 理解人工智能在日常生活中的应用
- 复习如何使用可视化编程工具
- 理解库的概念
- 使用Python编写你的第一个应用人工智能的程序

## 1.1 人工智能无处不在

人工智能是机器的智能，也是人类的产物。广义上说，它意味着机器可以通过计算机程序模拟人类的思维和认知功能，并从经验中学习，从而像人类一样做出决策。人工智能潜力巨大，现已广泛应用于各个领域。以下是一些示例：

![](img/a9395c68cea5d0e57dd4d9cd66171147_6_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_6_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_6_2.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_6_3.png)

语音助手：它们能理解各种人类语言，并执行回答问题和执行任务等功能。例如 Siri 和 Google Assistant。

机器翻译：它能自动将文本从一种语言翻译成另一种语言。例如 Google Translate 和 Baidu Translate。

### 活动 1.1
你能列举一些人工智能在日常生活中的应用例子吗？请提出更多例子并分享到 iClass。

推荐系统：它们能根据用户过去的行为和偏好，自动向其推荐产品或服务。例如 Netflix、Spotify 和 Amazon。

人脸识别：它能识别人类的面部特征，以实现包括身份验证和安全在内的多种目的。应用示例包括人脸登录和刷脸支付。

## 1.2 人工智能如何改变世界

根据牛津大学2013年发布的一份报告，未来计算机化之后，大约47%的美国工人将面临失业风险。人工智能和自动化可能会逐渐取代一些包含简单、重复性任务且不需要创造力的职业，例如服务员、司机、收银员，甚至会计和翻译。你是否注意到许多超市和服装连锁店已经引入了自助结账机？观看这些讨论人工智能和人类未来的视频。观看后，与同学讨论你是否会因此改变人生目标。

URL Humans Need Not Apply

在未来几十年里，可能会有更多任务不再需要人类来执行。然而，无论人工智能变得多么聪明和高效，我们目前仍然可以通过创造性思维和同理心超越它。此外，人工智能也能为人类带来新的职业机会，例如人工智能工程师。

### 2025年十大技能
1. 分析思维与创新
2. 主动学习与学习策略
3. 复杂问题解决
4. 批判性思维与分析
5. 创造力、原创性与主动性
6. 领导力与社会影响力
7. 技术使用、监控与控制
8. 技术设计与编程
9. 韧性、抗压能力与灵活性
10. 推理、问题解决与构思

人工智能素养 (AI literacy) 广义上指我们对人工智能技术的理解与知识，以及我们应用人工智能的能力和态度。教师可以向学生解释，我们并非要用人工智能取代人类，相反，我们应该确保自身具备与人工智能协作的能力，以提高生产效率并降低人力成本。因此，我们需要培养自身的人工智能素养，学习如何恰当地运用人工智能解决问题和创造价值。

技能类型
1. 问题解决技能：1, 3, 4, 5, 10
2. 自我管理：2, 9
3. 协作技能：6
4. 技术的使用与发展：7, 8

## 1.3 从Blockly到Python

你可能已经对 MakeCode 或 Scratch 等可视化编程语言有基本了解。可视化编程允许我们通过排列视觉元素（例如积木或流程图）来编写程序，这使得读写程序更加容易。

### 练习 1.1
micro:bit 是一款可编程微控制器。微软提供的 MakeCode 编辑器允许我们使用积木或 Python 为 micro:bit 编写程序。它自带模拟器，可以帮助我们在编写程序后快速进行测试。

1. 前往 URL MakeCode for micro:bit 网站。
2. 点击“Basic”类别。
3. 将“show icon”积木拖到“on start”积木上。

![](img/a9395c68cea5d0e57dd4d9cd66171147_8_0.png)

4. 将另一个“show icon”积木拖到“on start”积木上。
5. 点击“show icon”积木上的心形图标，将其更改为一个更小的心形图标。

![](img/a9395c68cea5d0e57dd4d9cd66171147_8_1.png)



观察左侧区块分类中的模拟器。修改程序后，它将在模拟器上运行。你在模拟器上看到了什么？

*一个心形图案出现在LED显示屏上，然后变成一个更小的心形。*

*之后，它停止了变化。*

### 修改

点击并拖动第一个“显示图标”区块。你会发现它下方的区块也被一起拖动了。将它们放入“重复执行”区块中。

![](img/a9395c68cea5d0e57dd4d9cd66171147_9_0.png)

这次你在模拟器上看到了什么？

*一个心形图案出现在LED显示屏上，然后变成一个更小的心形。*

*整个动画会循环播放。*

### 理解

| “当启动时”区块内的代码会运行多少次？ | 1 |
|---|---|
| “重复执行”区块内的代码会运行多少次？ | 无限次 |

### 活动 1.2

### 理解可视化编程语言

即使我们不知道如何使用这些区块，我们也能轻松猜测程序的功能。研究右侧的程序，并圈出正确答案。

1. 模拟器上显示文字的顺序是什么？

- A. 3 → 2 → 1 → Hello!
- B. Hello! → 1 → 2 → 3
- C. 随机显示

```
on start
  show string "3"
  show string "2"
  show string "1"
  show string "Hello!"
```

2. 当温度高于30时，模拟器上显示什么？

- A. So hot (太热了)
- B. Very cold (非常冷)
- C. 什么都不显示

```
forever
  if temperature (°C) > 30 then
    show string "So hot"
  if temperature (°C) < 12 then
    show string "Very cold"
```

3. 接上题，当温度等于30时，模拟器上显示什么？

- A. So hot (太热了)
- B. Very cold (非常冷)
- C. 什么都不显示

4. 在什么情况下，“Very cold”（非常冷）会显示在模拟器上？

当温度低于12时。

## AI 与 Python

可视化编程主要让编程初学者专注于编程的基本概念和逻辑，而不是花时间学习复杂的语法。

你可能会想，既然可视化编程如此简单，我们只需拖放即可，为什么还要有**文本编程**呢？以下面的micro:bit程序为例。左边的用积木编写，右边的用Python编写。它们都让micro:bit循环显示一个大心形图标和一个小心形图标。

![](img/a9395c68cea5d0e57dd4d9cd66171147_11_0.png)

```
1  def on_forever():
2      basic.show_icon(IconNames.HEART)
3      basic.show_icon(IconNames.SMALL_HEART)
4  basic.forever(on_forever)

图6 “Python”版本
```

下面的活动主要突出了文本编程的优势。起初，我们可能会被晦涩的字符串困扰，但一旦掌握了编程，我们就能更灵活地使用各种强大的功能，这有助于我们解决更复杂的问题和定制更有效的解决方案。

虽然使用积木编写更具可读性，但它为编程提供的灵活性较少。例如，用于显示图标的两个积木默认显示时间为600毫秒，你无法改变心跳动画的速度。虽然你可以添加一个“暂停”积木来延长持续时间，但没有任何积木可以缩短持续时间。如果你切换到使用Python，你可以通过向函数添加参数来指定图标的显示时长。按照以下步骤操作，看看你能否让心跳加快！

- 1. 点击“⌄”，将编程方式更改为“Python”。

![](img/a9395c68cea5d0e57dd4d9cd66171147_11_1.png)

- 2. 根据下图，为函数添加一个参数以指定显示图标的时长（以毫秒为单位）。

![](img/a9395c68cea5d0e57dd4d9cd66171147_11_2.png)

## 1.4 Python 开发环境

### 使用 Google Colab

*建议学生使用 Google Chrome 网页浏览器。*

Colab (Colaboratory) 是 Google 提供的 Python 程序编辑器。使用 Colab，我们可以在网页浏览器上编写和执行 Python 程序。它还允许我们无需经过复杂的程序就能使用广泛的 Python 库。

- 1. 前往 Colab notebook。
- 2. 登录你的 Google 帐户。*学生必须提前注册一个 Google 帐户。*
- 3. Colab notebook 由单元格组成。一个单元格可以存储代码及其输出，或解释代码的文本。

![](img/a9395c68cea5d0e57dd4d9cd66171147_12_0.png)

*图7 Colab notebook 界面*

- 4. 你的 Colab notebook 会自动保存在你的 Google Drive 中。

![](img/a9395c68cea5d0e57dd4d9cd66171147_12_1.png)

## 从 Hello World! 开始学习 Python！

“Hello World!” 是最基本和简单的程序。通过编写它，编程初学者可以开始学习编程语言的语法。这个程序的唯一目的就是打印文本 “Hello World!”。

### 练习 1.2

#### 编写

- 1. 将 notebook 的名称改为 “hello world”。

![](img/a9395c68cea5d0e57dd4d9cd66171147_13_0.png)

- 2. 根据下图编写程序。

```
print("Hello World!")
```

- 3. 点击单元格中的 ▶ 运行程序。在下图的单元格中写下输出结果。

![](img/a9395c68cea5d0e57dd4d9cd66171147_13_1.png)

### 修改

- 1. 点击 “+ Code” 添加一个单元格。

![](img/a9395c68cea5d0e57dd4d9cd66171147_14_0.png)

- 2. 将 “Hello World!” 改为你选择的另一个字符串，然后点击新单元格中的 ▶ 运行该代码。

![](img/a9395c68cea5d0e57dd4d9cd66171147_14_1.png)

- 3. 尝试显示多行不同的字符串。

![](img/a9395c68cea5d0e57dd4d9cd66171147_14_2.png)

### 理解

在 Python 中，字符串可以放在双引号或单引号内，但引号必须成对出现。

从以上结果我们知道，在 Python 中，`print()` 会输出/打印双引号内的内容。

> 工作纸：AI&Python_Worksheet_1.1_en
> 本工作纸包含更多关于 print 函数的输出格式和练习。

## AI 与 Python

教师可以提醒学生，有时即使顺序错误程序也能运行，但会输出非预期的结果。

### 顺序

在计算思维中，程序中的执行顺序称为**顺序**。程序的顺序在编程中非常重要。在编写复杂程序时，我们必须格外注意，并反复检查程序的顺序是否正确，以避免出现**错误**。

![](img/a9395c68cea5d0e57dd4d9cd66171147_15_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_15_1.png)

#### 调试

你是否遇到过程序无法运行的以下情况？说明以下程序无法运行的原因。注意单元格中显示的错误信息。

| Python 代码和错误信息 | 错误原因 |
| :--- | :--- |
| ![Code 1](image_2.png) | Python 区分大小写，因此在 Python 中 “Print” 和 “print” 是不同的。注意：print() 只是打印引号内的文本。内容不影响程序的执行。 |
| ![Code 2](image_3.png) | 缺少引号。 |

sequence 序列 bug 錯誤 debug 除錯

| Python 代码和错误信息 | 错误原因 |
| :--- | :--- |
| 1 print("Hello World!"<br>File "<ipython-input-5-fcaaff42c0db>", line 1<br>print("Hello World!"<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;^<br>SyntaxError: EOL while scanning string literal<br>SEARCH STACK OVERFLOW | 引号必须成对出现。 |
| 1 print"Hello World!"<br>File "<ipython-input-6-c8e2e1e4ab75>", line 1<br>print"Hello World!"<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;^<br>SyntaxError: invalid syntax<br>SEARCH STACK OVERFLOW | 缺少括号。 |

### 语法的重要性

编写代码时，我们必须遵循严格的**语法**，否则程序无法在计算机上运行。例如，如果我们将 “print” 改为 “Print” 或将 “" ” 改为 “" ”，计算机将无法运行程序，因为它无法理解代码。

### 为什么选择 Python？

Python 是由荷兰程序员 Guido van Rossum 在 1980 年代末期创建的。它的设计重点是使代码简洁易读，以便于学习和理解。Python 还拥有一个功能丰富的函数库，例如 graph-tool。随着人工智能的普及和广泛应用，Python 已经成为程序开发者和数据科学家们青睐的语言。

![](img/a9395c68cea5d0e57dd4d9cd66171147_16_0.png)



## 1.5 文本转语音

**文本转语音（TTS）** 是一项利用人工智能的技术。它可以将文本转换成自然流畅的语音，听起来就像真人在说话一样。如今，许多应用程序和系统都提供了文本转语音功能，因此我们可以在日常生活中随时随地使用这项便捷的技术。

*图 11* 语音导航
*图 12* 报号排队系统

### 练习 1.3

编写

- 1. 前往 [URL] 示例 Colab 笔记本
- 2. 打开笔记本文件 "ch 1 text-to-speech.ipynb"。
- 3. 点击 "Copy to Drive"。
- 4. 输入你的学校 ID，并点击此单元格中的 [播放图标] 以下载认证文件和所需的库。
   *有关如何获取学校 ID 的信息，请联系出版商。*
   **视频演示** [URL] 下载认证并安装库
- 我们应在输出单元格显示 "Installation done" 后再进行下一步。
- 5. 根据下图编写程序。点击单元格中的 [播放图标] 运行程序。
   [图标] 示例程序：练习 1.3

```
import tts
tts.say("Hello World")
```

> ⚠️ **常见错误：**
如果库无法导入，请点击 "Restart runtime"。然后，再次完成步骤 4 以下载认证文件和所需的库。

### 修改

1. 将 “Hello World!” 更改为另一个你选择的字符串，并在新单元格中点击 ▶ 运行该代码。

> **提示** ⚠️ **常见错误：**
输入的字符串不能太短。
请注意，输入的字符串必须有一定长度（应避免单音节词）。这可以防止转换后的语音过短而无法自动播放。

### 理解

从上述结果中，我们知道 `say()`：

将双引号内的文本转换为语音。

在上述练习中，我们使用代码 “`import tts`” 将一个名为 `tts` 的**库**导入程序，这使我们能够使用 Google Cloud Platform 上的文本转语音服务。如果在**使用函数**（即 `say()` 函数）之前没有导入库，程序将无法执行。

编程中的库是什么？
库就像一个工具箱，里面包含各种各样的工具。

### 练习 1.4

但是，库实际上包含什么？你说的那些“工具”是什么？
这些“工具”被称为“函数”。它们与三角函数相同。想象一下我们在没有计算器的情况下计算正弦值。以下是获得正弦值近似值的一种方法。

$\sin x = \frac{x^1}{1!} - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \frac{x^9}{9!} - \frac{x^{11}}{11!} + ...$

那会非常繁琐！我甚至不知道这个公式是什么意思！
正是如此。库为我们省去了这些麻烦，使编程变得更容易。

修改
尝试播放多行字符串。示例程序：练习 1.4.1

```
import tts
tts.say("Hello! How are you?")
tts.say("It is a pleasure to meet you.")
tts.say("What is you name?")
```

等等！我能一句一句地听吗？
你可以在每句话之间添加停顿。

2. 根据下图编写程序。点击单元格中的 ▶ 运行程序。

```
import tts
import time
tts.say("Hello! How are you?")
time.sleep(2)
tts.say("It is a pleasure to meet you.")
time.sleep(2)
tts.say("What is you name?")
```

示例程序：练习 1.4.2

### 理解

哪一行代码使程序暂停两秒？ `time.sleep(2)`
哪一行代码让我们能够使用该函数？ `import time`

#### 调试

说明以下程序无法运行的原因。

| Python 代码和错误消息 | 错误原因 |
| --- | --- |
| <pre>1 print("Start")
2 tts.say("testing testing. Can you hear me?")

Start
--------------------------------------------------
NameError Traceback (most recent call last)
<ipython-input-1-372c6438681d> in <module>
1 print("Start")
----> 2 tts.say("testing testing. Can you hear me?")

NameError: name 'tts' is not defined</pre> | 库尚未被导入。 |
| <pre>1 tts.say("testing again. Can you hear me now?")
2 import tts

NameError Traceback (most recent call last)
<ipython-input-2-c8b7b5f2f90c> in <module>
----> 1 tts.say("testing again. Can you hear me now?")
2 import tts

NameError: name 'tts' is not defined</pre> | 库是在相关函数被使用之后才导入的。 |

## 函数与库

在 `say()` 函数中输入一个字符串可以将该字符串转换为语音。
在 `sleep()` 函数中输入一个数字可以使程序暂停该数字对应的秒数。
我们在编写程序时使用了许多**函数**。每个函数代表一系列代码，但我们不需要理解所有函数的原理。要使用一个函数，我们只需要知道它的输入**参数**、**返回值**和用法。例如，在使用 `print()` 函数时，我们只需要知道应该在括号中输入一个字符串，然后这个字符串就会被打印出来。

**图 13** *Python 程序中的函数使用*
**图 14** *micro:bit 积木程序中的函数使用*

一个**库**是由许多功能相关的函数组成的。将库导入我们的程序中，我们就可以使用那些函数。

**图 15** *MakeCode micro:bit 中的库*

## 英语课程

### 任务 1：发音

初级

我总是忘记一些英语单词的发音。
让我们用 Colab 制作我们自己的英语老师吧！
使用文本转语音库编写一个程序，使其依次读出以下单词中的四个。
参考方案：任务 1.1.1

| | | | |
| --- | --- | --- | --- |
| algorithm | equivalent | intelligent | synthesis |
| entrepreneurship | judicious | intrinsic | monstrous |
| admonish | anaesthesia | eradicate | prodigious |

### 任务 2：字幕

初级

等等！我怎么知道程序在读哪个单词？
重写程序，使其能够逐一显示并读出单词。示例输出如下：
参考方案：任务 1.1.2

### 任务 3：语调

此任务的目的是让学生学会为函数输入多个参数。

> 你知道吗？一个函数可以有多个参数。你可以在函数 `say()` 中输入不同的参数来改变语音效果。以下是设置语音输出音高和语速的一个示例。自己试试吧！

```
tts.say("Hello, how are you? Nice to meet you!",
    pitch=-5,
    speaking_rate=0.5)
```

> 常见错误：
如果输入文本很短（例如，仅一个单词）且选择的语速过快，转换后的语音将会非常短，导致程序无法自动播放。

- 参数 `pitch` 的有效范围是 -20.00 到 20.00；
- 参数 `speaking_rate` 的有效范围是 0.25 到 4.00。

### 任务 4：双文三语

> 除了英语，程序还能说其他语言吗？
> 当然可以！你只需在函数 `say()` 中添加一个 `lang` 参数即可设置语言。以下是一些常见语言的 `lang` 值。

| 语言 | lang |
| :--- | :--- |
| 英语 | "en-uk" |
| 粤语 | "yue-HK" |
| 普通话 | "cmn-CN" |

```
import tts
import time
tts.say("How are you")
time.sleep(2)
tts.say("你好嗎", lang="yue-HK")
time.sleep(2)
tts.say("你好嗎", lang="cmn-CN")
time.sleep(2)
```



## 检查点 1.1

此检查点可在 iClass 活动中完成。教师可提醒学生在平台上提交答案。

1.  以下哪段代码可以执行？

    - (A) `print("something")`
    - B. `print(something)`
    - C. `Print("something")`
    - D. `PRINT(something)`

    缺少引号。
    大小写错误。

2.  以下哪段代码可以执行？

    ```
    A. `print("1 minute left")`
       `time.sleep(60)`
       `print("Time's up")`

    B. `print("1 minute left")`
       `sleep(60)`
       `print("Time's up")`

    (C) `import time`
        `print("1 minute left")`
        `time.sleep(60)`
        `print("Time's up")`

    D. `import time`
       `print("1 minute left")`
       `sleep(60)`
       `print("Time's up")`
    ```

    未导入库。
    未导入库。
    语法错误。
    语法错误。

3.  以下哪段代码**不能**执行？

    - A. `print("can you see 'me'?")`
    - B. `print('can you see "me"?')`
    - C. `print("can u c me?")`
    - (D) `print("can you see "me"?")`

    要在字符串中添加引号，我们可以将字符串用一对双引号括起来，并在字符串中使用单引号，反之亦然。

题库：AI&Python_QuestionBank_Ch1_en

# 2 一个超级翻译工具

建议课时：80 分钟

教学课件：AI&Python_PPT_Ch2_en

## 学习目标

- 理解变量的概念
- 学习 Python 中的赋值和输入语句
- 使用 Python 编写一个交互式翻译应用

## 2.1 翻译工具

![](img/a9395c68cea5d0e57dd4d9cd66171147_26_0.png)

# 人工智能与 Python

你在旅行时是否曾遇到与当地人交流的困难？语言问题无疑是旅行者关注的主要问题之一！在本章中，我们将编写一个 Python 程序，利用人工智能进行即时翻译，以打破语言障碍。

![](img/a9395c68cea5d0e57dd4d9cd66171147_27_0.png)

### 练习 2.1

#### 编写

1.  进入 Google 云端硬盘中的“与我共享”。
2.  打开文件夹“示例 Colab 笔记本”。
3.  打开笔记本“第 2 章 翻译器.ipynb”。
4.  点击“复制到云端硬盘”。
5.  输入你的学校 ID 并点击此单元格中的 ▶ 以下载认证文件和所需的库。

![](img/a9395c68cea5d0e57dd4d9cd66171147_27_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_27_2.png)

6.  根据下图编写程序。点击单元格中的 ▶ 运行程序。

    <img src='icon_sample_program.png' /> 示例程序：练习 2.1

    ```
    1 import cloudtranslation
    2 cloudtranslation.translate("how are you")
    '你好嗎'
    ```

    <img src='icon_modify.png' /> 修改

    1.  尝试翻译不同的字符串。

        ```
        1 import cloudtranslation
        2 cloudtranslation.translate("keep on going never give up")
        '繼續前進永不放棄'
        ```

    <img src='icon_understand.png' /> 理解

    从上述结果中，我们了解到 `translate()`：
    将双引号中的文本翻译成中文。

    每当我们想要翻译新内容时，都必须重写程序。然而，大多数用户难以独自编写此程序。我们可以参考一些常见的翻译工具，它们使用相同的程序来处理用户输入的不同文本。当用户要翻译新内容时，只需将输入栏中的文本更改为该新内容即可。这种设计可以为用户提供流畅舒适的体验。为了实现这一点，我们将学习如何向我们的 Python 程序添加交互元素，以便在用户界面中将输入文本翻译成其他语言。

    ![](img/a9395c68cea5d0e57dd4d9cd66171147_28_0.png)

    **图 16** *Google 翻译的用户界面*

## 2.2 变量

我们的程序必须记住我们输入了什么，才能对我们做出响应。因此，我们将输入内容记录在变量中。现在，让我们首先了解什么是**变量**。

### 练习 2.2

#### 编写

1.  点击“+ Code”添加一个单元格。

2.  根据下图编写程序。点击单元格中的 ▶ 运行程序。在下方单元格中写下输出结果。

    ```
    1  x = "Hello World"
    2  print("x")
    3  print(x)
    ```

    ```
    x
    Hello World
    ```

### 修改

1.  根据下图编写程序。点击单元格中的 ▶ 运行程序。在下方单元格中写下输出结果。

    ```
    1  x = "Hello"
    2  name = "Apple"
    3  print(x)
    4  print(name)
    ```

    ```
    Hello
    Apple
    ```

### 理解

在上面的程序中，`x` 和 `name` 都是变量。
代码 `x = "Hello"` 将变量 `x` 的值设置为 `"Hello"`；
而代码 `name = "Apple"` 将变量 `name` 的值设置为 `"Apple"`。

变量与我们在数学中学过的代数非常相似。每个变量存储一个值。当程序显示一个变量时，它显示的是该变量的值，而不是变量的名称。

```
print(name)
```

如果你想显示单词 `name` 而不是变量 `name` 的值，你应该将该单词放在一对双引号内，即 "name"，就像你在前一章中所做的那样。

```
print("name")
```

### 关键概念

## 变量与赋值

在 Python 中，计算过程中变量的数据类型可以改变。

变量就像我们日常生活中用来存放物品的盒子。每个盒子上都贴有标签以识别内容。变量可以存储各种类型的数据，例如数字或文本。不同的数据类型将在后面详细解释。

![](img/a9395c68cea5d0e57dd4d9cd66171147_30_0.png)

将数据放入指定变量的过程称为**赋值**。Python 使用 "=" 作为赋值运算符，将数据放入指定变量。

![](img/a9395c68cea5d0e57dd4d9cd66171147_30_1.png)

工作表：AI&Python_Worksheet_2.1_en
本工作表包含更多关于变量的练习。

总之，变量是数据的容器：
- 变量可以存储值；
- 存储的值可以在不同的操作中被读取和使用；
- 存储的值可以被更改。

## 变量的声明

在 Python 中，我们必须 `声明` 我们将要使用的任何变量的名称。就像香港公民的名字不能包含标点符号或容易引起误解的词语（例如“陈 ! 仁”或“陈博士”）一样，Python 中对变量命名也有一些限制。我们应注意以下变量命名规则：

- 变量名只能以英文字母 (A-Z, a-z) 或下划线 (_) 开头，不能以数字 (0-9) 开头。
- 变量名中只能使用英文字母、数字和下划线 (_)。不得包含“空格”或其他符号（例如 !, #, $）。
- 我们不能使用“关键字/保留字”作为变量名。这些关键字被编程语言保留并具有预定义的含义，因此不可使用。例如 “import”、“if”、“class” 以及已定义函数的名称。Colab 会以不同颜色显示这些保留字以提醒我们。

> **提示**
> 1.  Python 区分大小写，因此 “name” 和 “NAME” 代表两个不同的变量。
> 2.  为了使程序更容易理解，变量名应反映其实际用途。
> 3.  当变量名包含多个单词时，为了便于阅读，可以用下划线或字母大小写来分隔这些单词。例如，“sumofprices”可以改为 “sum_of_prices” 或 “sumOfPrices”。

### 练习 2.3

### 修改

1.  修改以下程序，使翻译结果存储在一个变量中，然后打印该变量的内容。

    ```
    import cloudtranslation
    translated_text = cloudtranslation.translate("Hello")
    print(translated_text)
    ```

    变量名可以是任何合理且符合变量命名规则的名称。

#### 调试

说明以下程序无法运行的原因。

| Python 代码和错误消息 | 错误原因 |
| :--- | :--- |
| `1 "language" = "python"`<br>`2 print(language)`<br><br>`File "<ipython-input-10-e3f943edc97a>", line 1`<br>`    "language" = "python"`<br>`            ^`<br>`SyntaxError: cannot assign to literal` | 变量名不能包含符号（双引号）。 |
| `1 B = "banana"`<br>`2 print(C)`<br>`3 C = "cat"`<br>`4 print(B)`<br><br>`NameErrorTraceback (most recent call last)`<br>`<ipython-input-12-3abfd5976005> in <module>`<br>`      1 B = "banana"`<br>`----> 2 print(C)`<br>`      3 C = "cat"`<br>`      4 print(B)`<br><br>`NameError: name 'C' is not defined` | 变量在声明之前不能使用。 |
| `1 import = "book"`<br>`2 print(import)`<br><br>`File "<ipython-input-8-b1ea2c66752d>", line 1`<br>`    import = "book"`<br>`          ^`<br>`SyntaxError: invalid syntax` | “import” 是一个关键字，因此不能用作变量名。 |



## 任务 2.1

## 算术天才

我已经做完数学作业了，现在可以玩电子游戏了！

Ken，看来你的答案算错了。

让我来教你一些算术运算符吧！你可以用程序制作一个计算器来检查答案。

| 运算 | 算术运算符 |
| --- | --- |
| 加法 | + |
| 减法 | - |
| 乘法 | * |
| 除法 | / |

### 任务 1：正方形的面积

初学者

建议解决方案：任务 2.1.1

假设变量 `len` 存储正方形的边长，编写一个 Python 程序来计算并输出正方形的面积。

```
len = 19
area = len * len
print(area)
```

正方形的面积 = 边长 × 边长

### 任务 2：圆的周长

初学者

建议解决方案：任务 2.1.2

假设变量 `r` 存储圆的半径，编写一个 Python 程序来计算并输出周长。

```
PI = 3.14159
r = 8
perimeter = 2 * PI * r
print(perimeter)
```

周长 = 2 × π × 半径

### 任务 3：梯形的面积

编写一个 Python 程序来计算并输出梯形的面积。

```
a = 26
b = 31
h = 23
area = ((a + b) * h) / 2
print(area)
```

梯形的面积 = $$\frac{(上底 + 下底) \times 高}{2}$$

### 提示

就像我们进行算术运算一样，程序在处理算术表达式时，会从括号内的表达式开始，并遵循 PEMDAS（先乘除，后加减）规则。

### 任务 4：球体的体积

令 π 的值为 3.14159，编写一个 Python 程序来计算并输出球体的体积。

```
PI = 3.14159
r = 24
vol = (4/3) * PI * r * r * r
print(vol)
```

球体的体积 = $$\frac{4}{3} \times \pi \times 半径^3$$

工作表：AI&Python_Worksheet_2.2_en
本工作表包含更多关于算术运算符的练习。

## 2.3 键盘输入

许多程序需要用户自己输入变量的值，就像计算器的用户需要输入数字和不同的运算符一样。

### 练习 2.4

#### 编写

**1** 根据下图编写程序。点击单元格中的 ▶ 运行程序。

```
1 name = input("What is your name? ")
2 print("Hello", name)
```

**2** 程序运行时，在文本输入框中输入“Peter”并按“Enter”。在下面图中的单元格写下输出。

### 修改

**1** 你可以在一个程序中多次使用 `input()`。根据下图编写程序。点击单元格中的 ▶ 运行程序。在下面图中的单元格写下输出。

```
1 lastname = input("What is your lastname? ")
2 nickname = input("What is your nickname? ")
3 print("Hello", nickname, lastname)
```

### 理解

函数 `input()` 等待用户输入。一旦用户按下“Enter”，程序就会读取用户在文本输入框中输入的字符串，并将该字符串分配给一个变量。Python 通过 `input()` 函数接收的输入数据存储为变量中的字符串。要更改其数据类型，你可以使用 `int()` 或 `float()` 函数。

在接收用户输入之前打印指令，可以让他们知道需要输入什么。如果我们向 `input()` 函数添加一个字符串，程序会在同一行的文本输入框之前打印一条消息。

例如，`lastname = input("What is your lastname? ")`。

我们已经学过 `print()` 函数打印括号内的内容。打印的内容可以是字符串、变量或表达式。此函数按顺序打印输入参数；我们可以用 ", " 分隔不同类型的参数，以便在打印参数时自动添加空格。

```
print("Hello", name)
// String   Variable
```

## 任务 2.2

## 一个超级翻译小工具

任务 1：交互式翻译
初学者

> 现在，你可以使用 Python 中的输入语句，让用户自己输入要翻译的内容！

使用文本翻译库编写程序，以便将用户输入的文本翻译成繁体中文。

```
建议解决方案：任务 2.2.1
import cloudtranslation
text = input("Please input your text here: ")
translated_text = cloudtranslation.translate(text)
print(translated_text)
```

### 任务 2：多语言翻译

除了繁体中文，翻译设备还支持哪些语言？

Google Cloud 平台的翻译服务支持超过 100 种语言。你只需在 `translate()` 函数中添加一个参数 `lang` 即可轻松设置语言。我们可以使用 `list_languages()` 函数查看所有支持的语言。括号中的字母是该语言的代码。

```
1 import cloudtranslation
2 cloudtranslation.list_languages()

Afrikaans (af)
Akan (ak)
Albanian (sq)
Amharic (am)
Arabic (ar)
Armenian (hy)
```

重写程序，使程序能够将用户输入的文本翻译成中文和英文以外的语言。

### 任务 3：切换语言

重写程序，以便用户可以输入要翻译的文本以及选择要翻译成的语言。以下是示例输出：

```
... Please input your text here: thank you
... Please input your text here: thank you
    What language do you want to translate: ja
Please input your text here: thank you
What language do you want to translate: ja
ありがとうございます
```

### 任务 4：让你的设备开口说话

使用你在前一章学到的文本转语音库，编写一个程序来朗读翻译后的文本。

建议解决方案：任务 2.2.4

逆向工程 URL 让你的设备开口说话

本任务的目的是指导学生通过整合本章和前一章的库，将翻译和文本转语音功能结合起来。

## 检查点 2.1

此检查点可以在 iClass 活动中完成。教师可以提醒学生在平台上提交答案。

1. 研究以下 Python 程序：

```
name = "Peter"
```

以下哪段代码可以输出 "My name is Peter"？

A. print("My", name , "is", name) 输出为 "My Peter is Peter"。

B. print("My", "name" , "is", name)

C. print("My", name , "is", "name") 输出为 "My Peter is name"。

D. print("My", "name" , "is", "name") 输出为 "My name is name"。

2. 研究以下 Python 程序：示例程序：检查点 2.1.2

```
surname = input()
nickname = input()
print("My name is", nickname, surname)
```

如果依次输入 "Fung" 和 "Michael"，此程序的输出是什么？

My name is Michael Fung

3. 在 Python 中，以下哪些词可以用作变量名？正确答案打 ✓，错误答案打 X。

( ✓ ) class2A ( X ) first@u ( ✓ ) IloveU

( X ) 2B_mark ( X ) print ( ✓ ) _final_final

4. 研究以下 Python 程序：示例程序：检查点 2.1.4

```
region = "Hong Kong"
district = region
district = "Kowloon"
print(region, district)
```

此程序的输出是什么？

Hong Kong Kowloon

## AI 与 Python

# 3 智能助手

建议课时：120 分钟

教学 PPT：AI&Python_PPT_Ch3_en

## 学习目标

- 使用语音转文字云服务
- 理解条件语句的概念
- 使用 Python 制作一个虚拟个人助手

## 3.1 虚拟助手

**AI 关注点**

**虚拟助手**是一种 AI 软件，为用户提供不同的服务和支持。用户只需用自然语言向虚拟助手发出指令，它就会根据用户的需求完成各种任务，例如查看天气、设置手机日历和闹钟。有了虚拟助手，我们不必自己处理许多杂务，这使我们的生活轻松了许多。

AI 也推动了众多**聊天机器人**的发展。它们使用对话模型来执行任务，如回答用户的问题、提供建议和推销产品。它们应用于各行各业，例如客户服务、销售和教育。

virtual assistant 虚拟助理 chatbot 聊天机器人



### 活动 3.1

IL论坛
人工智能与版权问题

## 你听说过ChatGPT吗？

ChatGPT是一款人工智能聊天机器人，它能像真人一样与人类进行自然语言对话交互。用户只需输入问题或指令，ChatGPT就会给出流畅详细的回答。ChatGPT之所以具备这种能力，是因为它通过分析上下文来预测句子中下一个合适的词，并在过程中不断改进和修正其回答。

![](img/a9395c68cea5d0e57dd4d9cd66171147_40_0.png)
网址 Poe AI 聊天机器人 Poe的在线版本可使用谷歌账户登录。

除了回答问题，ChatGPT还有许多其他用途，例如撰写论文和创作剧本。它还懂得编写程序。如果你将已完成的代码输入ChatGPT，它甚至可以调试并修正你的程序！教师可以使用以下问题引导讨论：

![](img/a9395c68cea5d0e57dd4d9cd66171147_40_1.png)

人工智能的产出不限于文字内容。一些人工智能工具可用于生成艺术品，如绘画、音乐和动画。这项技术引发了与版权相关的争议。阅读以下新闻报道，并与同学讨论你的观点！

网址 新闻 “人工智能赢得艺术比赛，艺术家们愤怒了”

1. 如果你是比赛的评委，你会将一等奖颁给这位使用AI绘画工具的参赛者吗？为什么？
2. 你认为通过人工智能生成图像是否存在版权问题？简要说明。

这些应用通常使用语音识别和自然语言处理技术。语音识别技术用于识别用户的语音。然后，语音通过自然语言处理技术进行分析，以理解其结构和含义。经过以上过程，计算机就能按照用户的指令完成任务。以下是人工智能聊天机器人与基于规则的聊天机器人之间的一些区别：

| | 人工智能聊天机器人 | 基于规则的聊天机器人 |
|---|---|---|
| 技术 | 自然语言处理、机器学习 | 预定义规则 |
| 回复 | 根据用户意图和反馈进行调整，产生更像人类的回复 | 只能根据预定义的语句进行固定回复 |
| 应用 | 虚拟助手、智能家居等 | 简单的客户服务等 |

> 基于规则的聊天机器人通常根据包含一系列问答的预定义数据库运行。聊天机器人将用户的问题与数据库中的问题进行匹配，并返回相应的答案。

语音识别 自然语言处理技术

基于规则的聊天机器人可以快速回答常见问题。但是，必须预先为其编写许多规则。由于它无法很好地回答复杂问题，正逐渐被人工智能聊天机器人所取代。

## 3.2 语音识别

人工智能焦点

> 教师可以提醒学生，语音输入是语音识别的基本应用之一。我们可以在智能手机上使用语音输入代替键盘输入，以提高输入效率。

我们能识别不同人的声音，是因为人的声音会产生不同的音高（频率）和音量（振幅），形成独特的波形。这种特征可以通过**数字化**被机器捕捉。经过训练和学习，机器可以识别每个单词的数字波形，因此它可以检测模式并识别相应的单词。因此，这项技术也被称为**语音转文字**。

![](img/a9395c68cea5d0e57dd4d9cd66171147_41_0.png)

### 活动 3.2

1. 在Google云端硬盘上，转到“与我共享 > 示例 Colab 笔记本”。
2. 打开并复制笔记本“**第3章 活动 声波.ipynb**”。
3. 输入你的学校ID，然后点击此单元格中的 ⏵ 以下载证书和所需的库。

![](img/a9395c68cea5d0e57dd4d9cd66171147_41_1.png)

4. 点击第二个单元格中的 ⏵ 运行程序。在显示“Recording...”后对着麦克风说话。点击“允许”授权你的网络浏览器访问麦克风。

```
1 import cloudspeech, display
2 print("Recording...")
3 cloudspeech.record(5)
4 print("Stop recording")
5 display.showWaveform()

Recording...
```

数字化 语音转文字

### 语音识别用于通过将语音转换为文本来输入数据。
### 声音识别用于通过识别声纹的所有者进行生物特征认证。

由于我们的声波是模拟数据，计算机通过**离散化**和**量化**这两个步骤将此模拟数据转换为数字数据。

![](img/a9395c68cea5d0e57dd4d9cd66171147_42_0.png)

**为DSE ICT做好准备**
在必修部分A信息处理中，学生应能够区分模拟数据和数字数据，并说明模拟数据与数字数据之间转换的应用或场景。

### 练习 3.1

#### 编写

1. 在Google云端硬盘上，转到“与我共享 > 示例 Colab 笔记本”。
2. 打开并复制笔记本“第3章 语音转文字.ipynb”。
3. 输入你的学校ID，然后点击此单元格中的 ▶ 以下载证书和所需的库。

![](img/a9395c68cea5d0e57dd4d9cd66171147_42_1.png)

4. 根据下图编写程序。点击单元格中的 ▶ 运行程序。在显示“Say something…”后对着麦克风说话。

```
1 import cloudspeech
2 print("Say something...")
3 text = cloudspeech.recognise()
4 print("You said:", text)

... Say something...
```

示例程序：练习 3.1.1

语音识别功能默认识别英语。我们可以使用参数 `lang` 来更改识别语言，即：
`text = cloudspeech.recognise(lang="yue-HK")`

离散化 量化

### 修改

哇，它知道我在说什么。太神奇了！但为什么即使我不说话，程序也有输出？

我们可以为识别结果添加数据验证！如果没有识别结果，程序将输出另一个字符串。

1. 根据下图修改程序。点击单元格中的 ▶ 运行程序。看看当你不对着麦克风说话时会发生什么。

```
1 import cloudspeech
2 print("Say something...")
3 text = cloudspeech.recognise()
4 if text == None:
5     print("Sorry I can't hear you.")
6 else:
7     print("You said:", text)

Say something...
0:00
Sorry I can't hear you.
```

### 理解

由于云语音服务没有收到任何语音，它无法返回任何字符串，变量 `text` 的最终值为 `None`（注意 `None` 不是字符串）。在显示变量值之前，必须执行**数据验证**。因此，我们需要条件语句。

**为DSE ICT做好准备**
在必修部分A信息处理中，学生应能解释如何通过数据验证来检测和防止错误。

## 条件语句

教师可以提前告诉学生，True和False的数据类型称为布尔（布尔）。

**条件语句**让程序根据指定的**条件**进行评估。逻辑结果将决定程序应执行哪些语句。条件评估只有两种可能的结果：`True` 或 `False`。

### "if" 条件语句

只有当条件满足（即条件的评估结果为 `True`）时，"if" 体内的代码才会被执行；否则，代码将被忽略，该条件语句结束。

示例程序：example_if

```
condition
if name == "Liz":
    print("Hello Liz")
result
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_44_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_44_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_44_2.png)

> **提示**
> 在Python中，每个分支的开头都必须有一个冒号 ":"。

> **提示**
> 算法是按指定顺序解决问题的一组步骤。在设计程序的**算法**时，用**流程图**表达算法有助于你有效地展示代码的执行顺序。请参阅附录了解流程图中使用的具体形状。



### **"if-else" 条件语句**

同样，“if” 语句块中的代码仅在条件满足时才会执行；否则，当条件评估结果为 False 时，“if” 语句块中的代码将被忽略，而 “else” 语句块中的代码将在该条件语句结束前执行。

```python
if name == "Liz":
    print("Hello Liz")
else:
    print("Who are you?")
```

**图 26** Python 程序中的 “if-else” 条件语句

### 关系运算符

当我们使用条件语句时，可以配合**关系运算符**来比较两边的值并评估条件（即其值为真还是假）。除了 “==” 之外，还有一些其他的关系运算符。请参阅下表：

| 关系运算符 | 含义 |
| --- | --- |
| == | 等于 |
| != | 不等于 |

你可能已经学过许多不同的关系运算符，例如 “大于 (>)”、“小于 (<)”、“大于或等于 (>=)” 或 “小于或等于 (<=)”，但这些运算符通常用于比较数值。

**切勿将关系运算符 `"=="` 与赋值运算符 `"="` 混淆！**

### 提示

我们使用关系运算符 `"=="` 来创建一个条件，其评估结果为 `True` 或 `False`。例如：

`text == "hello"` **比较**变量 `text` 的值是否等于字符串 `hello`

另一方面，我们使用赋值运算符 `"="` 来创建一个赋值语句，它将运算符左侧变量的原始值替换为运算符右侧的值。例如：

`text = "hello"` **将**变量 `text` 的值**设置为**字符串 `hello`

请记住，赋值运算符右侧的变量值保持不变。例如：

`new = text` **将**变量 `text` 的值**复制到**变量 `new`

> **常见错误：**
> 变量 `text` 的值是被 “复制” 到变量 `new`，而不是 “移动” 到变量 `new`。

### 关键概念

### 缩进

**缩进**是 Python 中非常重要的语法。它通过指明语句所属的分支来展示程序的逻辑结构。请注意，使用缩进时，“else” 关键字必须与相应的 “if” 关键字对齐。在 Colab 中，按 “Tab” 或 “Shift + Tab” 可以为选中的代码分别添加或移除缩进。

示例程序：example_indent

```python
if name == "Liz":
    print("Hello Liz")
    print("How are you?")
else:
    print("Who are you?")
    print("What is your name")
```

**图 33** *Python 程序中的缩进*

练习册：AI&Python_Worksheet_3.2_en
本练习册包含更多关于条件语句的练习。

## 3.3 智能灯

“嘿 Siri，帮我开灯！” 如今，我们只需拿起智能手机，点击屏幕上的按钮或发出简单的语音指令，就能控制家中的照明。这是利用技术打造智能家居的一个例子。

### 练习 3.2

#### 编写

- 1. 在练习 3.1 的笔记本中，点击 “+Code” 添加一个单元格。
- 2. 根据下图编写程序。点击单元格中的 ▶ 运行程序。

### 理解

要获得上图所示的输出，我们应该在文本输入框中输入什么？

on

### 修改

我要睡觉了。如何关掉灯泡？

你可以在程序中添加一个条件语句，使得灯泡在接收到 “off” 后关闭。

完成以下程序，然后点击单元格中的 ⏵ 运行程序。看看在你输入 "off" 后灯是否熄灭。⚙ 建议方案：exercise 3.2.2

```python
import display
text = input("Turn your light: ")
if text == "on":
    display.showImage("light_bulb_on.png")
if text == "off":
    display.showImage("light_bulb_off.png")
```

思考一下为什么我们不使用 “if-else” 条件语句。

用户可能会输入错误的指令，即除了 “on” 和 “off” 以外的字符串。如果使用 “if-else” 条件语句，当用户输入除了 “on” 以外的字符串时，灯泡就会被关闭。

说明以下程序无法正常运行的原因。

| Python 代码及错误信息 | 错误原因 |
|---|---|
| 1 import display<br>2 text = input("Turn your light: ")<br>3 if text = "on":<br>4     display.showImage("light_bulb_on.png")<br>File "<ipython-input-6-477c1de02c31>", line 3<br>    if text = "on":<br>      ^<br>SyntaxError: invalid syntax | 条件中应使用关系运算符 “==”，而不是赋值运算符 “=”。 |
| 1 import display<br>2 text = input("Turn your light: ")<br>3 if text == "on":<br>4 display.showImage("light_bulb_on.png")<br>File "<ipython-input-7-29bd4aeb7f57>", line 4<br>    display.showImage("light_bulb_on.png")<br>      ^<br>IndentationError: expected an indented block | 第 4 行应添加缩进。 |

| Python 代码及错误信息 | 错误原因 |
|---|---|
| **1** `import display`<br>**2** `text = input("Turn your light: ")`<br>**3** `if text == "on":`<br>**4** `    display.showImage("light_bulb_on.png")`<br>**5** `    print("Turned on")`<br>**6** `if text == "off":`<br>**7** `    display.showImage("light_bulb_on.png")`<br>**8** `    print("Turned off")`<br><br>File "<ipython-input-8-7c002cff619a>", line 5<br>    print("Turned on")<br>    ^<br>IndentationError: unexpected indent | 不能随意添加缩进。<br>第 5 行的缩进应移除。 |
| **1** `import display`<br>**2** `text = input("Turn your light: ")`<br>**3** `if text == "on"`<br>**4** `    display.showImage("light_bulb_on.png")`<br><br>File "<ipython-input-9-94cdc65e74b7>", line 3<br>    if text == "on"<br>                 ^<br>SyntaxError: invalid syntax | 语法错误。<br>应在条件后添加冒号 ":"。 |

#### AB AC 修改

> 我们已经学习了如何让程序识别语音。让我们应用这些知识来制作一个声控灯泡吧！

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

⚙ 建议方案：exercise 3.2.3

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

示例程序：checkpoint 3.1.1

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

示例程序：checkpoint 3.1.2

如果 x 的值为 50，程序将输出什么？

- A. Excellent
- B. Good
- C. Fair
- D. Fail

3. 继上一题，如果 x 的值为 100，程序将输出什么？

- Excellent
- Good
- Fair

## 在线评测

以下练习可在 Online Judge 中自动评分。平台上还有额外练习。

4. 完成以下 Python 程序，该程序用于判断变量 x 的值是否为正数。

建议方案：checkpoint 3.1.4

```python
if x > 0 :
    print("This is a positive number.")
else:
    print("This is not a positive number.")
```

5. 阅读以下程序：

示例程序：checkpoint 3.1.5

```python
print("What is the first letter in English alphabet?")
answer = input()
if answer == "A":
    print("Correct")
else:
    print("Incorrect")
```

(a) 为什么上述程序无法执行？

条件中使用了 “=” 而不是 “==”。

(b) 找出并修改包含错误的行，使程序能正确运行。

将第 3 行的条件改为 `answer == "A"`。

6. Edwin 正在编写一个 Python 程序。他将三个数字分别存储在变量 a、b 和 c 中。为他完成以下程序以找出最大值。

建议方案：checkpoint 3.1.6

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

人类语言中有各种语法规则和结构。此外，一个词可能有多种解释和含义。借助NLP，计算机可以执行不同类型的文本处理，例如文本分析、信息提取和情感分析。这些操作通过解决语言的多样性和模糊性，帮助计算机更好地理解文本。

NLP不仅用于语音识别，也用于我们在上一章学过的人工智能翻译。

那么，我是否应该用完整的句子来说？但是，下达一个开灯指令的方式有数百种，例如：

- 打开LED
- 请打开LED
- 我想开灯
- 开灯
- 保持灯亮着
- 灯会亮起来
- 打开LED
- 请打开LED

解决方案并不像你想象的那么复杂。我们只需要检查句子中是否包含一个给定的词。

### 练习 3.3

#### 编写

1. 在练习3.2的笔记本中，点击“+ Code”添加一个单元格。

2. 根据下图编写程序。点击单元格中的 ▶ 运行程序。

```
1 import display
2 text = input("Turn your light: ")
3 if "on" in text:
4     display.showImage("light_bulb_on.png")

Turn your light: [Input Box]
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_54_0.png)

- 当你在文本输入框中输入“keep on”时，灯泡会显示吗？是 / 否
- 当你在文本输入框中输入“Turn It On”时，灯泡会显示吗？否
- 当你在文本输入框中输入“ON and ON”时，灯泡会显示吗？否
- 当你在文本输入框中输入“moon”时，灯泡会显示吗？是

### 理解

要检查一个字符串是否在另一个字符串中，我们可以使用关键字`in`。例如，`"on" in text`会检查字符串`on`是否在字符串`text`中。

![](img/a9395c68cea5d0e57dd4d9cd66171147_54_1.png)

### 修改

1. 补全以下程序，使得用户在输入“on”或“off”后，程序能够控制灯泡。

```
import display
text = input("Turn your light: ")
if ________ "on" in text ________:
    display.showImage("light_bulb_on.png")
if ________ "off" in text ________:
    display.showImage("light_bulb_off.png")
```

当在文本输入框中输入“switch off”时，哪个灯泡会显示？on / off

当在文本输入框中输入“turn off and on”时，哪个灯泡会显示？both

![](img/a9395c68cea5d0e57dd4d9cd66171147_55_0.png)

> 哇，它在闪烁！我怎样才能确保每次只显示一个灯泡？

> 让我们来改变条件语句的结构。

2. 根据下图修改程序，将第二个条件语句中的“if”改为“elif”。点击单元格中的[播放图标]运行程序。

```
1 import display
2 text = input("Turn your light: ")
3 if "on" in text:
4   display.showImage("light_bulb_on.png")
5 elif "off" in text:
6   display.showImage("light_bulb_off.png")
```

这次在文本输入框中输入“turn off and on”时，哪个灯泡会显示？

on

### 理解

通过使用“if-elif”条件语句，我们可以设置具有多个条件的用例，并确保一次只执行一组指令。以上面的代码为例：

- 当条件1为真时，执行指令1。
- 当条件1为假且条件2为真时，执行指令2。
- 当条件1和条件2都为假时，此条件语句结束。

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

### 提示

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

**图 36** Python程序中的嵌套条件语句

**图 37** micro:bit积木程序中的嵌套条件语句

- **“if-elif”条件语句**
  此条件语句仅嵌套在“else”分支中。程序按顺序检查每个条件，直到找到第一个为真的条件。然后执行相应的语句，之后程序结束。如果没有任何条件为真，程序将执行“else”体（如果有的话）。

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

**图 38** Python程序中的“if-elif”条件语句

**图 39** micro:bit积木程序中的“if-elif”条件语句

![](img/a9395c68cea5d0e57dd4d9cd66171147_58_0.png)

### 提示

![](img/a9395c68cea5d0e57dd4d9cd66171147_58_1.png)

工作表：AI&Python_Worksheet_3.4_en
本工作表包含更多关于逻辑错误的练习。

在编写程序时，可能会发生各种错误，这些错误会阻止代码正确执行，甚至可能导致错误的结果。理解不同程序错误的原因可以让我们有效地进行调试。下表列出了两种常见类型的错误：

| | 语法错误 | 逻辑错误 |
|---|---|---|
| 定义 | 代码因违反编程语言的规则而无法编译和执行。 | 程序功能异常或产生错误结果，原因是逻辑流程不正确。 |
| 示例 | - 缺少冒号<br>- 关键字拼写错误<br>- 大小写错误<br>- 缺少缩进或括号 | - 顺序错误<br>- 条件语句的控制结构错误 |

集成开发环境（IDE）通常可以帮助我们检测**语法错误**，并通过错误信息指出它们。然而，我们必须反复测试程序的逻辑流程，才能纠正**逻辑错误**。

第三种错误是运行时错误。
这意味着在执行过程中，程序遇到一个问题导致意外终止。此类问题的例子包括：除以零、计算负数的平方根以及访问超出列表索引范围的项目。

## 任务 3.1

### 语音控制虚拟助手

#### 任务 1：灯光秀

**初级**

建议方案：mission 3.1.1

编写一个程序，使灯泡根据用户输入改变颜色。让灯泡显示尽可能多的颜色。以下是一些可以使用的灯泡：

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_2.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_3.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_4.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_5.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_6.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_7.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_8.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_9.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_10.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_11.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_12.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_13.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_14.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_15.png)

#### 任务 2：语音控制的多彩灯泡

**中级**

编写一个程序，允许你通过说一句完整的指令来改变灯泡的颜色。

建议方案：mission 3.1.2

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_16.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_59_17.png)

#### 任务 3：持续改进

**中级**

建议方案：mission 3.1.3

云端语音服务会自动将专有名词的首字母改为大写。请注意，Python是区分大小写的。如果你的颜色名称的首字母变成了大写，当前程序将无法识别这种颜色。

```
"Green" ≠ "green"
```



为了解决这个问题，你可以使用字符串函数 `lower()` 将所有字符转换为小写字母。尝试执行下面的 Python 程序，看看其效果。

```
text = "Give me a Green Tea"
text = text.lower()
print(text)
```

### 任务 4：关键词

我们可能会不小心说出开灯或关灯的指令。修改程序，使得虚拟助手只有在我们说出像“OK”或“Hey”这样的关键词时才开始监听并执行我们的下一条指令。

逆向工程 [URL] 关键词

![](img/a9395c68cea5d0e57dd4d9cd66171147_60_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_60_1.png)

### 任务 5：个人助手

基于规则的聊天机器人可以根据预定义的关键词提供固定的回答。它们能够这样做，是因为有一个包含一系列问答的预设数据库。当用户提问时，聊天机器人会将其与数据库中的问题进行匹配，以便找到并返回相应的答案。

逆向工程 [URL] 个人助手

![](img/a9395c68cea5d0e57dd4d9cd66171147_60_2.png)

设计一个基于规则的问答机器人。用户可以使用键盘或语音输入提出问题，然后机器人将根据问题中的关键词返回相应的答案给用户。

![](img/a9395c68cea5d0e57dd4d9cd66171147_61_0.png)

这个检查点可以在 iClass 活动中完成。老师可以提醒学生在平台上提交答案。

## 检查点 3.2

1.  一位歌手正在录制专辑。他使用麦克风将他的歌声输入计算机，并将其保存为 WAV 文件。在此过程中涉及以下哪种数据转换？
    - A. 模拟数据到模拟数据
    - B. 数字数据到数字数据
    - C. 模拟数据到数字数据
    - D. 数字数据到模拟数据

2.  研究以下 Python 程序：

```
if a < 10:
    print("Class 1")
elif a < 30:
    print("Class 2")
elif a < 50:
    print("Class 3")
else:
    print("Class 4")
```

示例程序：检查点 3.2.2

如果变量 a 的值为 20，程序的输出是什么？
    - A. Class 1
    - B. Class 2
    - C. Class 3
    - D. Class 4

在线评测
以下练习可以在在线评测系统中自动评分。
平台上也有额外的练习。

3.  一家超市创建了会员计划。顾客根据其消费获得的奖励积分被分为不同的会员类别，如下所示：

| 奖励积分 | 会员类别 |
|---|---|
| 2000 分及以上 | VIP |
| 1000 至 1999 分 | Premium |
| 500 至 999 分 | Basic |

假设变量 point 存储了一位顾客的奖励积分。编写一个 Python 程序来确定该顾客的会员类别。

```
if point >= 2000:
    print("VIP")
elif point >= 1000:
    print("Premium")
elif point >= 500:
    print("Basic")
else:
    print("You are not our member")
```

4.  一家商店为持有优惠券的会员提供不同的折扣。编写一个 Python 程序来确定会员可以享受的折扣。如果变量 member 的值为 1，则表示顾客是会员；变量 coupon 存储优惠券号码。
    - 如果优惠券号码为 1，则输出“10% off”；
    - 如果优惠券号码为 2，则输出“20% off”。
    - 如果顾客无法获得折扣，则输出“No discount”。

```
if member == 1:
    if coupon == 1:
        print("10% off")
    elif coupon == 2:
        print("20% off")
else:
    print("No discount")
```

人工智能与 Python

# 4 计算机的“眼睛”

建议课时：120 分钟

## 学习目标

教学演示文稿：AI&Python_PPT_Ch4_en

- 解释数字图像的概念
- 识别二维数组的应用
- 解释并应用 for 循环的控制结构
- 识别图像识别的应用

## 4.1 计算机视觉

人工智能聚焦

你是否在 iPhone 上使用过 Face ID，或者在 Google 上使用过“以图搜图”功能？你知道智能手机和计算机是如何“看到”你的脸或你上传的图像的吗？

![](img/a9395c68cea5d0e57dd4d9cd66171147_63_0.png)

**计算机视觉**是人工智能的一个分支。它利用图像处理、模式识别和机器学习等各个领域的技术，从图像中提取有意义的信息。通过分析大量的图像数据，计算机学会了如何识别图像中的元素。经过反复训练，计算机最终能够“看到”图像是什么。

![](img/a9395c68cea5d0e57dd4d9cd66171147_63_1.png)

**图 41** *计算机视觉中使用的简化卷积神经网络 (CNNs)*

computer vision 计算机视觉

## 4.2 数字图像

数字图像是存储在计算机上，或由数码相机或扫描仪捕获的图像。这些逼真的数字照片通常是**位图图像**。位图图像将原始图像的颜色样本存储为一系列称为**像素**的小方块，并将这些像素按照**二维数组**的格式排列。

![](img/a9395c68cea5d0e57dd4d9cd66171147_64_0.png)

### STEAM

#### 光波

颜色是不同波长的光波。当一束白光通过棱镜时，它会分散成一条色带，称为可见光光谱或色谱。这解释了彩虹是如何形成的。

![](img/a9395c68cea5d0e57dd4d9cd66171147_64_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_64_2.png)

#### RGB 颜色模型

RGB 颜色模型是一种加色模型，其中三种原色（即红色、绿色和蓝色）的光以不同比例混合，形成不同颜色的光。你知道混合了所有波长的光波是什么颜色吗？

![](img/a9395c68cea5d0e57dd4d9cd66171147_65_0.png)

> 白色

位图图像中的每个像素都被分配了一个值（通常以 RGB 表示）来指示其颜色。一个 RGB 值包含三个值，分别代表红色、绿色和蓝色这三种原色的光强度，范围从 0 到 255。

URL RGB 颜色计算器

![](img/a9395c68cea5d0e57dd4d9cd66171147_65_1.png)

根据下面的 RGB 值，回答每组值会产生什么颜色。

| R (红) | G (绿) | B (蓝) | 颜色 |
|---|---|---|---|
| 255 | 255 | 255 | 白色 |
| 100 | 100 | 100 | 白色 |
| 255 | 255 | 0 | 黄色 |
| 0 | 150 | 150 | 青色 |
| 130 | 0 | 130 | 青色 |
| 200 | 0 | 200 | 紫色 |

#### 二维数组

二维数组（2D 数组）是一种**数据结构**。它以表格的形式呈现数据，这有助于我们组织数据。二维数组中的每个项目都由其行号和列号组成的一组唯一索引来标识。

![](img/a9395c68cea5d0e57dd4d9cd66171147_66_0.png)

Python **列表**是实现**数组**的一种数据结构。列表就像一个橱柜：橱柜有几个抽屉用于存放不同的物品。每个抽屉上都写有一个名称，以便用户可以识别里面存放的物品。

二维数组在我们的日常生活中随处可见。例如，电子表格和传统教室的座位安排都以类似于二维数组的格式存储数据。*数学中的二维直角坐标系也类似于二维数组。*

![](img/a9395c68cea5d0e57dd4d9cd66171147_66_1.png)

### 活动 4.1

1.  前往 Google 云端硬盘的“与我共享 > 示例 Colab 笔记本”。
2.  打开并复制笔记本“ch 4 activity image processing.ipynb”。
3.  输入你的学校 ID，并点击此单元格中的以下载所需的库。

![](img/a9395c68cea5d0e57dd4d9cd66171147_67_0.png)

4.  点击第二个单元格中的以运行程序。

![](img/a9395c68cea5d0e57dd4d9cd66171147_67_1.png)

`getDimension(image)` 函数返回二维列表 `image` 的大小，即图像中的总像素数，格式为“(高度, 宽度)”。图像“orangebitmap.png”的大小是多少？

高度：**12**；宽度：**11**

5.  点击第三个单元格中的以运行程序。

![](img/a9395c68cea5d0e57dd4d9cd66171147_67_2.png)

`image[3][6]` 访问二维列表 `image` 中第 3 行第 6 列的项目。该项目的值是什么？

[ 76 177 34 ]

![](img/a9395c68cea5d0e57dd4d9cd66171147_68_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_68_1.png)

### 提示

此BGR值的颜色顺序为“蓝色、绿色、红色”。

6 点击第四个单元格中的 ▶ 运行程序。

```
1 image[6][3] = [0,0,255]
2 opencv.showBitmap(image)
```

`image[6][3] = [0,0,255]` 将BGR值 (0,0,255) 赋给了 `image[6][3]` 这个元素。这个像素变成了什么颜色？红色

7 完成以下代码，将第10行第7列的像素变为黑色。
`image[10][7] = [0,0,0]`

8 编写代码，将位图图像修改为下图所示的样子。

![](img/a9395c68cea5d0e57dd4d9cd66171147_68_2.png)

## 4.3 照相亭

网络摄像头是计算机的图像输入设备，用于创建数字图像文件。

![](img/a9395c68cea5d0e57dd4d9cd66171147_69_0.png)

### 练习 4.1

#### 编写

- 1. 前往 Google Drive 的“与我共享 > 示例 Colab 笔记本”。
- 2. 打开并复制笔记本“ch 4 camera.ipynb”。
- 3. 输入你的学号并点击此单元格中的内容以下载证书和所需的库。

![](img/a9395c68cea5d0e57dd4d9cd66171147_69_1.png)

- 4. 根据下图编写程序。点击单元格中的内容运行程序。

![](img/a9395c68cea5d0e57dd4d9cd66171147_69_2.png)

```
1  import cloudvision
2  cloudvision.take_photo("photo1.jpg")
```

- 5. 点击“允许”以授权你的网络浏览器访问摄像头。

![](img/a9395c68cea5d0e57dd4d9cd66171147_69_3.png)

### 理解

根据上述结果，`take_photo()` 的意思是：`拍照`，而 `"photo1.jpg"` 是其文件名和文件扩展名。

### 修改

我想自拍。然而，在我准备好之前，摄像头已经拍了照片。

![](img/a9395c68cea5d0e57dd4d9cd66171147_70_0.png)

让我们添加一个计时器。

- 1. 通过将照片的文件名改为 "`photo2`" 并为 `take_photo()` 函数添加一个 `sec` 参数来重写代码。

示例程序：练习 4.1.2

```
1  import cloudvision
2  cloudvision.take_photo("photo2.jpg", sec=3)
```

此程序在拍照前会等待三秒钟。在等待期间，屏幕上会出现一个预览窗口，以便你对准摄像头。

我的照片在哪里？

- 2. 点击右侧导航栏上的“文件”。你拍摄的所有照片都将保存在“myPhoto”文件夹中。

![](img/a9395c68cea5d0e57dd4d9cd66171147_70_1.png)

思考一下，如果我们不更改照片的文件名会发生什么？

如果文件夹中存在同名文件，新照片将替换之前拍摄的照片。

程序一次只能拍一张照片。为了再拍一张，我必须重命名并重新运行程序。如果我想连续拍10张照片，我需要这样写程序吗？

```
cloudvision.take_photo("photo1.jpg", sec=3)
cloudvision.take_photo("photo2.jpg")
cloudvision.take_photo("photo3.jpg")
...
cloudvision.take_photo("photo10.jpg")
```

> 当然不！我们可以使用循环控制结构。

老师可以说明，循环控制结构为我们节省了重复编写相似程序命令的精力，并防止我们的程序变得过于冗长和重复。

根据下图编写程序。点击单元格中的 ▶ 运行程序。

示例程序：练习 4.1.3

```
1  import cloudvision
2  for i in range(5):
3      print(i)
4      cloudvision.take_photo("photo.jpg")
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_71_0.png)

### 理解

上述程序总共拍了多少张照片？5

你是否注意到每张照片的左上角都有一个数字？这是代码 `print (i)` 的输出。按顺序写下所有数字。0, 1, 2, 3, 4

上面的 `for` 循环将变量 `i` 从 0 增加到 4，每次增加 1，这意味着它执行了该代码五次。

```
for i in range(5):    ->    for i in 0, 1, 2, 3, 4:
    print(i)               print(i)
```

将 0 到 4 的值代入变量 `i`，如下所示，然后执行代码。

![](img/a9395c68cea5d0e57dd4d9cd66171147_72_0.png)

## 核心概念

### `for` 循环

循环控制结构，也称为迭代控制结构，意味着重复执行某些语句。要重复的语句被称为“循环体”。`for` 循环是一种循环控制结构。它使用一个变量作为循环计数器来指定循环体重复的次数。

在 Python 中，`range()` 函数返回一系列数字作为循环计数器的值。它默认从 0 递增到指定数字（不包括该数字），步长为 1。以下是其语法和参数的示例：

![](img/a9395c68cea5d0e57dd4d9cd66171147_72_1.png)

在 Colab 中编写以下代码并写下它们的输出：

- 1. `list(range(10))` --> [0,1,2,3,4,5,6,7,8,9]
- 2. `list(range(0, 10))` --> [0,1,2,3,4,5,6,7,8,9]
- 3. `list(range(1, 11))` --> [1,2,3,4,5,6,7,8,9,10]
- 4. `list(range(20, 30, 2))` --> [20,22,24,26,28]

# 人工智能与 Python

![](img/a9395c68cea5d0e57dd4d9cd66171147_73_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_73_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_73_2.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_73_3.png)

练习纸：AI&Python_Worksheet_4.1_en
这张练习纸包含更多关于 `for` 循环的练习。

### 练习 4.2

我们可以通过将变量 `i` 添加到照片的文件名中，将其用作 `for` 循环中的标识符。

我知道了！让我展示一下我的编程天赋！

#### 编写

根据下图重写第3行的代码。点击单元格中的 ▶ 运行程序。

```
1  import cloudvision
2  for i in range(5):
3    name = "photo" + i + ".jpg"
4    cloudvision.take_photo(name)
```

#### 调试

哦...似乎出现了一些技术问题...

说明以下程序无法运行的原因。

| Python 代码和错误信息 | 错误原因 |
| :--- | :--- |
| `TypeError <ipython-input-1-daf72f1d9728> in <module>`<br>`1 import cloudvision`<br>`2 for i in range(5):`<br>`----> 3   name = "photo" + i + ".jpg"`<br>`4   cloudvision.take_photo(name)`<br><br>`TypeError: can only concatenate str (not "int") to str` | 数字无法与字符串连接 |

你能告诉我如何防止这种错误吗？

当然可以。只需将数字转换为字符串即可。

根据下图重写第3行的代码。点击单元格中的 ▶ 运行程序。

![](img/a9395c68cea5d0e57dd4d9cd66171147_74_0.png)

### 理解

在 Python 中，存储在变量中的数据可以分为不同的数据类型，例如整数、字符串或布尔值。我们可以在每种数据类型上执行的操作也是不同的。如果错误地使用了数据类型，程序就会出错。

存储在变量 $\mathbf{i}$ 中的数据属于哪种数据类型？**整数** / 字符串

"`photo`" 属于哪种数据类型？**字符串**

因此，我们不能使用 "+" 来连接两种不同的数据类型。相反，我们必须使用 `str()` 函数将变量 $\mathbf{i}$ 的数据类型更改为字符串。

```
name = "photo" + str(0) + ".jpg"
name = "photo" + "0" + ".jpg"
name = "photo0.jpg"
```

常见错误：
函数 `str(i)` 只是以字符串形式返回 $\mathbf{i}$ 的值，
它**不会**影响输入参数 $\mathbf{i}$ 原始的数据类型。

## 核心概念

### 数据类型

以下是 Python 中四种常见的数据类型：

| 数据类型 | 数据 | 示例 |
| :--- | :--- | :--- |
| 整数 | 整数（正负均可） | 10、-5 |
| 浮点数 | 整数和小数（正负均可） | 5.5、9.0、-2.3 |
| 字符串 | 所有字母、数字和特殊符号 | "A"、"hello"、"@" |
| 布尔值 | 只能是 True 或 False | 1 (True)、0 (False) |

如果两段数据都是字符串，我们可以使用运算符 "+" 来连接它们。

```
"10" + "10" -> "1010"
```

如果两段数据都是数字（可以是整数或浮点数），我们也可以使用运算符 "+" 作为算术运算符将两个数值相加。

```
10 + 10 -> 20
```

将变量想象成储存不同液体的容器。以水瓶为例，我们可以把水、茶、牛奶或橙汁倒入水瓶中。

![](img/a9395c68cea5d0e57dd4d9cd66171147_75_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_75_1.png)

我们可以用水瓶装同一种饮料。但是，我们不应该将不同的饮料混合在一起，否则我们将无法识别瓶中的饮料。正如这个例子所示，我们绝不能将数字和字符串相加；这种操作方式就像把茶和橙汁混合在一起，意味着计算机无法理解它。



# 摄影大师

> 我想为我们所有人拍一张合影。怎样才能让相机在我们准备好之后才拍照呢？

本任务的目的是让学生了解如何将输入的字符串转换为其他数据类型。

## 任务 1：预备，3、2、1！

编写一个 Python 程序，允许用户输入相机的等待时间（以秒为单位）。程序将在这段时间结束后才拍照。

**常见错误：**
函数 `int(y)` 只返回 y 的整数值，它**不会**改变输入参数 y 的原始数据类型。

Python 通过 `input()` 函数接收到的输入数据会以**字符串**形式存储在变量中。我们可以使用 `int()` 或 `float()` 函数将数据类型更改为整数或浮点数。

**常见错误：**
如果字符串包含数字（0 到 9）以外的字符，则无法通过 `int()` 将其转换为整数。这意味着向程序输入带有小数点的数字会导致程序出错。

总之，如果我们希望程序处理小数，应使用 `float()` 而不是 `int()`。

## 任务 2：连拍模式

修改上述 Python 程序，使用户可以使用相机按他们指定的数量连续拍照。如果用户在连拍模式下添加了倒计时功能，程序将在这段时间结束后才拍摄第一张照片。

## 任务 3：自定义照片名称

修改上述 Python 程序，使用户可以为照片指定一个自选的文件名。注意，照片的文件扩展名应默认为 ".jpg"，无需用户自己输入。如果使用连拍模式，程序将为每张照片标注一个数字，例如，拍摄的第一张照片编号为 "1"，第二张编号为 "2"，依此类推。

# 明智理财

## 任务 1：压岁钱

今年我收到了很多压岁钱！我想把它存入银行账户作为定期存款。一年后账户余额会是多少？

让我们来制作一个定期存款利息计算器！计算利息的基本公式是：
利息 = 本金 × 年利率 × 存期（以年为单位）

编写一个 Python 程序来制作定期存款利息计算器。该程序将要求你输入以下两条数据：

- 1. 你的存款金额
- 2. 存期（以年为单位）

> 常见错误：
在 Python 中，百分比符号 "%" 用于计算除法的余数，而不是表示百分比。

假设年利率为 2.5%。当你输入了这两条数据后，程序会计算并输出到期时的总金额和你获得的利息。

> 学生需要“除以 100”才能计算百分比。

## 任务 2：存款优惠

银行现在提供优惠利率。我们存得越多，就能享受越高的利率！

| 存款金额 | 年利率 |
|---|---|
| 低于 1,000 港元 | 0.25% |
| 1,000 至 4,999 港元 | 0.4% |
| 5,000 至 9,999 港元 | 0.6% |
| 10,000 港元或以上 | 0.9% |

假设存期为 12 个月。当你输入存款金额后，程序会计算并输出年利率，以及到期时的总金额和你获得的利息。

工作表：AI&Python_Worksheet_4.2_en

本工作表包含更多关于数据类型转换的练习。

# 检查点 4.1

本检查点可在 iClass 活动中完成。教师可提醒学生在平台上提交答案。

1. 数字图像中的色彩样本被称为：
   - A. bixels
   - B. dixels
   - C. pixels（像素）
   - D. pixols

2. 以下 Python 程序的输出是什么？

```python
sum = 0
for i in range(5):
    sum = sum + i
print(sum)
```

示例程序：checkpoint 4.1.2

   - A. 4
   - B. 5
   - C. 10
   - D. 15

3. 以下 Python 程序输出了多少个 "X"？

```python
for i in range(1, 10):
    if i % 2 == 0:
        print("X")
```

示例程序：checkpoint 4.1.3

4. 变量 a、b 和 c 的值分别属于什么数据类型？

```python
a = 10
b = 4.3
c = str(a*b)
print("The result is " + c)
```

示例程序：checkpoint 4.1.4

| 变量 a | 变量 b | 变量 c |
| :--- | :--- | :--- |
| A. 整数 | 浮点数 | 字符串 |
| B. 字符串 | 浮点数 | 整数 |
| C. 浮点数 | 整数 | 浮点数 |
| D. 整数 | 整数 | 字符串 |

在线判题系统 以下练习可在在线判题系统中自动批改。平台上还有额外练习。

5. 根据以下程序输出完成 Python 代码。

1
2
3
4

建议解答：checkpoint 4.1.5

```python
for i in range(1, 5):
    print(i)
```

6. 根据以下程序输出完成 Python 代码。

4
3
2
1

建议解答：checkpoint 4.1.6

```python
for i in range(4, 0, -1):
    print(i)
```

7. Ken 正在编写一个带有倒计时功能的 Python 程序。当用户输入一个整数后，程序开始从该数字倒数至零。假设输入的数字是 3，以下是程序的输出：

3
2
1
0
Happy New Year!

完成以下 Python 代码。建议解答：checkpoint 4.1.7

```python
n = int(input())
for i in range(n, -1, -1):
    print(i)
print("Happy New Year!")
```

# 4.4 图像识别

图像识别是一项使计算机能够识别图像或视频中物体、人脸和文本等元素的技术。以下是图像识别的应用。

## 自动驾驶汽车

借助图像识别功能，自动驾驶汽车可以根据行人、车辆和障碍物的位置以及交通状况来确定行动的时机和目的地。这不仅能缩短出行时间，还能遵守交通规则，避免因人为错误导致的交通事故。

## 视频监控

在图像识别的支持下，监控摄像头可以识别任何未经授权出现在限制区域的人员或车辆，并在特定情况下通知保安人员。这些设备不会分心，因此比人类保安更可靠。它们还有助于降低人力成本。

## 医疗诊断

图像识别帮助医生解读医学图像，如超声图像、X光图像和核磁共振成像图像，这极大地提高了医疗系统的效率。

## 如何保护我们的信息隐私和网络安全？

虽然人工智能给我们带来了很多便利和益处，但它也带来了一些风险和伦理问题。许多人工智能应用使用摄像头和麦克风，这涉及个人隐私和网络安全的问题与责任。因此，在开发新技术时，我们必须考虑其安全性，并确保它符合道德标准。

# 练习 4.3

#### 编写

- 1. 前往 Google Drive 的“与我共享 > 示例 Colab 笔记本”。
- 2. 打开并复制笔记本 “ch 4 image recognition.ipynb”。
- 3. 输入你的学校 ID，并点击此单元格中的 [播放图标] 以下载认证文件、所需的库和照片。
- 4. 根据下图编写程序。点击单元格中的 [播放图标] 运行程序。

示例程序：exercise 4.3.1

```python
import cloudvision
cloudvision.recognise("faces01.jpg", "FACE")
```

```
{'no_of_faces': 1,
 'faces': [{'detection_confidence': '0.920',
  'joy_likelihood': 'LIKELY',
  'anger_likelihood': 'VERY_UNLIKELY',
  'surprise_likelihood': 'VERY_UNLIKELY'}]}
```

### 理解

我们使用库 `cloudvision` 中的 `recognise()` 函数来执行图像识别。该函数总共需要两个参数：第一个参数是照片的文件名（包括文件扩展名），第二个是图像识别的类型。

> 库 `cloudspeech` 中的 `recognise()` 函数和库 `cloudvision` 中的 `recognise()` 函数是两个不同的函数。



### 修改

程序是否只能检测单张人脸？

当然不是！程序可以检测家庭合照中的所有面孔。

**1** 修改程序以识别照片"faces02.jpg"中的人脸。

```
cloudvision.recognise("faces02.jpg", "FACE")
```

除了人脸，程序还能识别什么？

下表列出了一些常见的识别类型。

| 识别类型 | 用途 |
| :--- | :--- |
| "OBJECT" | 识别图像中的物体。 |
| "TEXT" | 识别图像中的文本。 |
| "LANDMARK" | 识别图像中的地标及其地理位置。 |
| "LABEL" | 识别图像中的一般物体、地点、活动、动物种类、产品等信息。 |

### 修改

修改程序以识别照片"faces01.jpg"的拍摄地点。

```
cloudvision.recognise("faces01.jpg", "LANDMARK")
```

```
[{'detected_landmark': 'Shek O', 'location': {'latitude': 22.228805, 'longitude': 114.255682}}]
```

## 任务 4.3

### AI 侦探

建议解决方案：任务 4.3.1

#### 任务 1：物体识别

初级

编写一个程序来识别以下照片中的物体。

#### 任务 2：文本分析

初级

建议解决方案：任务 4.3.2

编写一个程序来识别以下照片中的文本。

光学字符识别 (OCR, 光符識別) 主要用于识别图像中的文本。

#### 任务 3：智能相机

编写一个程序，制作一个具有图像识别功能的 AI 相机。拍照后，程序会识别照片中的标签或物体。

此任务整合了拍照和图像识别的程序。

建议解决方案：任务 4.3.3

### 提示

所有拍摄的照片都保存在"myPhoto"文件夹中。因此，调用 `recognise()` 函数时，必须在输入参数中包含完整的文件路径，例如：

```
cloudvision.recognise("myPhoto/photo1.jpg", "FACE")
```

#### 任务 4：物体扬声器

修改程序，为程序添加语音功能，朗读识别结果。

**逆向工程** 网址 Thing Speaker

此任务整合了拍照、图像识别和文本转语音的程序。

建议解决方案：任务 4.3.4

> 如何获取单个识别结果？

下表列出了一些可以满足您需求的函数。

| 函数 | 用途 |
| --- | --- |
| `getFaces(result)` | 返回图像中的人脸数量。 |
| `getObjects(result)` | 返回图像中识别出的物体名称。 |
| `getTexts(result)` | 返回图像中识别出的文本。 |
| `getLandmarks(result)` | 返回图像中识别出的地标。 |
| `getLabels(result)` | 返回图像中识别出的标签。 |

### 提示

上述函数属于 `cloudvision` 库；而参数 `result` 是图像识别的结果。示例如下：

```
result = cloudvision.recognise("faces01.jpg", "FACE")
print(cloudvision.getFaces(result))
```

#### 任务 5：共情机器人

设计一个能够观察他人情绪的机器人。该机器人可以通过分析用户的面部表情来估计用户的情绪；情绪分为“喜悦”、“愤怒”和“惊讶”。机器人可以根据用户的情绪显示不同的文本消息。

> 利用 `cloudvision` 库中的这些函数，我们可以了解用户此刻拥有每种情绪的可能性。

| 函数 | 用途 |
| --- | --- |
| `isJoy(result, id)` | 返回 ID 为 `id` 的面部的喜悦程度。 |
| `isAnger(result, id)` | 返回 ID 为 `id` 的面部的愤怒程度。 |
| `isSurprise(result, id)` | 返回 ID 为 `id` 的面部的惊讶程度。 |

```
示例：
result = cloudvision.recognise("faces01.jpg", "FACE")
if cloudvision.isJoy(result, 0) == "LIKELY":
    print("祝您有愉快的一天")
```

# 5 计算机训练营

建议课时：100 分钟

教学 PPT：AI&Python_PPT_Ch5_en

## 学习目标

-   解释机器学习的原理
-   区分监督学习、无监督学习、半监督学习和强化学习
-   解释拥有充足数据输入的重要性
-   解释并应用 while 循环的控制结构

## 5.1 宝可梦图鉴

你听说过一种设备，扫描后可以识别近 400 种宝可梦吗？你知道它是如何做到的吗？

网址 宝可梦图鉴

该设备最初无法准确识别不同的宝可梦。只有在进行**机器学习**后，它才获得了这种能力。该设备被输入大量数据进行自我训练。然后，它将根据这些特征识别共同特征，并将目标分为不同的类别。例如，宝可梦是黄色还是蓝色？它有尖尾巴还是圆尾巴？它的耳朵是长还是短？

分类完成后，设备就可以在扫描宝可梦后进行预测。该设备将扫描到的宝可梦与已学习的类别进行比较，并将最可能的结果告知用户。

## 5.2 机器学习

Teachable Machine 是谷歌推出的一个无需编码的机器学习平台。用户只需几个简单的步骤，就可以在网络浏览器上训练一个 AI 模型；训练后，该模型可以识别图像、声音或姿势的类别。以下练习将介绍如何使用 Teachable Machine。

**网址** Teachable Machine 简介

### 练习 5.1

#### 编写

此练习的目的是训练一个能够识别手势的 AI 模型。使用你的网络摄像头分别拍摄“石头”、“剪刀”和“布”的手势照片。这些是用于训练模型的图像样本。

#### 收集样本

1.  前往**网址** Teachable Machine 网站。
2.  点击“Get Started”。
3.  选择“Image Project”。
4.  选择“Standard image model”。
5.  我们将从第一种手势“布”开始。将图像类别“Class 1”重命名为“paper”。
6.  然后，点击“Webcam”。
7.  在镜头前做出“布”的手势。接下来，点击“Hold to Record”拍摄新照片，以添加此类别的图像样本。

#### 训练模型

8.  接下来，处理第二种图像。这些是背景图像，意味着没有任何手势。将图像类别“Class 2”重命名为“background”，然后点击“Webcam”。
9.  点击“Hold to Record”拍摄背景照片，以添加此类别的图像样本。
10. 点击“Train Model”开始训练 AI 模型。
11. 在训练过程中，必须保持此网页标签页可见。请勿切换到其他标签页，否则训练将停止。

#### 测试模型

训练完成后，预览窗口可以让您测试识别结果。

### 修改

添加“剪刀”和“石头”类别，然后重新训练模型以识别所有三种手势。

### 理解

如何提高模型的准确性：

1.  **清晰的目标**
    目标物体应是图像中最大的部分。



# 人工智能与 Python

## 简洁背景
背景应使用纯色，以突出目标项目。
✅ **简洁** | ❌ **杂乱**

## 独特特征
强调该类别与其他类别之间的区别。
✅ **独特** | ❌ **模糊**

## 保存模型
*此模型将在练习 5.2 中使用。*

1. 点击左侧菜单。
2. 点击 “Save project to Drive”。
3. 登录您的云盘并允许访问您的 Google 帐户。
4. 点击 “Next” 将模型保存到您的云盘。

![](img/a9395c68cea5d0e57dd4d9cd66171147_91_0.png)

### 活动 5.1

垃圾分类（废纸、铝罐和塑料瓶）
硬币分类
颜色分类

你能给出更多 Teachable Machine 应用的例子吗？

![](img/a9395c68cea5d0e57dd4d9cd66171147_91_1.png)

# 监督式、非监督式、半监督式和强化学习

机器学习是人工智能“学习”的方式之一。它指的是机器通过读取样本数据来自我训练的过程。训练后生成的模型可以对未知数据进行预测。

![](img/a9395c68cea5d0e57dd4d9cd66171147_92_0.png)

机器学习大致可分为四种类型：监督式学习、非监督式学习、半监督式学习和强化学习。

**监督式学习**是指人类使用**带标签的**数据集来训练计算机，以便计算机能够自行识别模式并学习如何对数据进行分类。

![](img/a9395c68cea5d0e57dd4d9cd66171147_92_1.png)

**非监督式学习**是指计算机不需要人类的指导。人类只需向计算机提供样本数据，计算机就能自行识别未标记数据集中的模式以进行分类。

![](img/a9395c68cea5d0e57dd4d9cd66171147_92_2.png)

监督式学习 監督式學習 标签 標籤 非监督式学习 非監督式學習

**半监督式学习**是指人类只需为部分样本数据提供标签。然后，计算机可以从带标签的数据中识别模式，并对剩余的未标记数据进行分类。

![](img/a9395c68cea5d0e57dd4d9cd66171147_93_0.png)

**强化学习**是指计算机通过反复尝试并获得正面或负面**奖励**来自主学习。用于动作游戏和棋类游戏的人工智能通常使用这种训练模式。

你玩过《恐龙快跑》或《像素鸟》吗？人工智能会根据情境因素，例如与障碍物的距离或障碍物的高度和宽度，来计算下一步要采取的行动。当执行正确的动作时，计算机获得正面奖励；当获得负面奖励时，它会从错误中学习。通过反复试错，计算机将逐渐识别产生正面奖励的动作，并改进执行正确动作的能力，从而延长其在游戏中的生命。这说明了强化学习的训练模式。

![](img/a9395c68cea5d0e57dd4d9cd66171147_93_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_93_2.png)

> Teachable Machine 属于哪种机器学习？

我们向模型提供带标签的数据以训练它。因此，Teachable Machine 可以被视为监督式学习。

# 5.3 大数据

上一节提到我们需要大量数据来训练机器。你知道这些数据来自哪里吗？

**大数据**是训练机器的关键要素。顾名思义，大数据是从不同来源收集的大量数据，其特征可以用“5V”来描述：

- Volume（数据量），即海量数据；
- Variety（多样性），即从各种来源收集的数据；
- Value（价值），即信息价值较高的数据；
- Velocity（速度），即高速生成的数据；以及
- Veracity（准确性），即准确、真实和可靠的数据。

![](img/a9395c68cea5d0e57dd4d9cd66171147_94_0.png)

大数据在我们日常生活中无处不在。你在 Twitter 上发布的帖子或在 Instagram 上点击的“赞”都属于大数据。通过收集和分析这些数据，我们可以生成非常有用的信息。

![](img/a9395c68cea5d0e57dd4d9cd66171147_94_1.png)

工作纸：AI&Python_Worksheet_5.1_en
这份工作纸包含更多关于人工智能、机器学习和大数据的练习。

# 练习 5.2

现在，我们将导出训练好的 Teachable Machine AI 模型。接下来，我们将把它导入 Colab 并在 Colab 中编写一个用于图像分类的 Python 程序。

1. 转到 Google Drive。打开文件 “My image model.tm”。

![](img/a9395c68cea5d0e57dd4d9cd66171147_95_0.png)

2. 点击 “Open with Teachable Machine”。

![](img/a9395c68cea5d0e57dd4d9cd66171147_95_1.png)

## 导出模型

3. 点击 “Export Model”。
4. 选择 “Tensorflow”。
5. 点击 “Download my model”。

![](img/a9395c68cea5d0e57dd4d9cd66171147_95_2.png)

6. 点击 “Save”。
文件名 “converted_keras” 不能更改，否则文件将无法上传到 Colab。

![](img/a9395c68cea5d0e57dd4d9cd66171147_95_3.png)

#### 编写

1. 在 Google Drive 上转到 “Shared with me > Sample Colab Notebooks”。
2. 打开并复制笔记本 “ch 5 teachable machine.ipynb”。
3. 在第一个单元格中输入你的学校 ID，然后点击此单元格中的 ▶ 下载证书和所需的库。
4. 点击第二个单元格中的 ▶ 运行程序。
5. 点击 “Choose Files”。
6. 选择 “converted_keras.zip”。
7. 点击 “Open” 上传模型。
8. 根据下图编写程序。点击单元格中的 ▶ 运行程序。在摄像头前做出 “石头” 的手势。

![](img/a9395c68cea5d0e57dd4d9cd66171147_96_0.png)

> **常见错误：**
为确保文件可以上传到 Colab，文件名必须完全为 “converted_keras.zip”。如果文件名中包含数字（例如 “converted_keras (1).zip”），则必须删除该数字。

![](img/a9395c68cea5d0e57dd4d9cd66171147_96_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_96_2.png)

### 理解

我们已经将在 Teachable Machine 中训练的 AI 模型导入到了 Colab 程序中，并使用 `cloudvision` 库中的 `predict()` 函数执行了图像分类。此函数总共返回两个值：

- 变量 `class_name` 存储最可能的类别的名称；
- 变量 `score` 存储图像属于此类别的概率。

### 修改

每次我想识别下一张图像时，都必须重新运行程序。太麻烦了！

你不记得可以使用 `for` 循环来重复运行程序吗？

5 次？10 次？15 次？20 次？使用 `for` 循环，我需要预先知道迭代次数。是否可以让我自己决定程序是应该继续运行还是停止？

让我用一个例子来回答你的问题。

1. 根据下图编写程序。点击单元格中的 ▶ 运行程序。

```python
start = input("Input 'y' to start: ")
while start == "y":
    start = input("Input 'y' to continue: ")
print("Stopped")
```

2. 测试程序，找出在文本输入框中应输入什么才能得到以下输出。在下方空白处，写下每次迭代所需的输入。

```
Input 'y' to start: y
Input 'y' to continue: y
Input 'y' to continue: y
Input 'y' to continue: y
Input 'y' to continue: y
Input 'y' to continue: y
Input 'y' to continue: any input other than y
Stopped
```

### 理解

上述程序使用了 `while` 循环的控制结构。当条件（`start == "y"`）的求值结果为 **True** 时，程序执行一次循环体并再次进行求值，直到发现条件为假。

> 现在你明白了如何使用 `while` 循环重写程序，以便用户可以决定程序是否继续识别下一张图像！

建议解决方案：exercise 5.2.3

## 核心概念

### while 循环

在 `while` 循环中，首先对条件进行求值。如果条件为真，程序运行循环体并再次对条件求值。因此，只要条件保持为真，循环体就会持续执行；一旦发现条件为假，while 循环就停止。

```python
# 循环条件
while start == "y":
    start = input()
# 循环体
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_98_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_98_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_98_2.png)



## 在 Colab 中写下以下代码并记录程序的输出：

```
i = 0
while i < 10:
    print(i)
    i = i + 1
```

示例程序：while-1

使用 for 循环重写上述程序，使其输出结果保持不变。

```
for i in range(0, 10):
    print(i)
```

参考解法：while2for

在 Python 中，有两种循环控制结构：for 循环和 while 循环。

-   for 循环通常用于指定**已知次数的循环体重复执行**。
-   while 循环通常用于指定**未知次数的循环体重复执行**。只要条件保持为真，循环体就会持续执行。

### 提示

我们可以通过直接使用 “True” 作为 while 循环的条件来刻意制造一个无限循环。这与 micro:bit 积木程序中的 “forever” 块相同。

```
while True:
    print("Hello!")
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_99_0.png)

练习册：AI&Python_Worksheet_5.2_en

本练习册包含更多关于 while 循环的练习。

## 任务 5.1

### 扑满储蓄罐

### 任务 1：纸币分类

使用 Teachable Machine 训练一个 AI 模型来识别不同面值的港币纸币。

### 任务 2：货币识别器

在 Colab 中编写一个 Python 程序，使用上述模型识别纸币并输出其面值。启动此货币识别器后，用户每次只能检测一张纸币，并决定是否识别下一张纸币。

### 任务 3：快速存款

扩展上述程序，要求用户在存入纸币时检查识别的面值是否正确。用户确认面值正确后，程序将其加到总金额中。如果识别的值不正确，则该次存款无效。一旦用户停止存入纸币，程序输出本次存款的总金额。

### 任务 4：打印存款凭条

用户存款完毕后，程序列出已接受的纸币数量和价值（按面值分组），以及本次存款的总金额。

| 您已存入以下金额 |
| --- |
| HKD 20 × 0 = 0 |
| HKD 50 × 1 = 50 |
| HKD 100 × 3 = 300 |
| HKD 500 × 1 = 500 |
| **合计 850** |

### 任务 5：安全查看器

**挑战**

参考解法：mission 5.1.5

重新训练任务 1 中的 AI 模型，使其也能识别用户的人脸。然后，修改 Colab 程序，以确定尝试使用此程序的人是否为注册用户。只有身份确认后，他们才能进行存款。

![](img/a9395c68cea5d0e57dd4d9cd66171147_101_0.png)

修改任务 1 中的 AI 模型，使其能够同时识别人脸和不同面值的港币纸币。

## 检查点 5.1

本检查点可以在 iClass 活动中完成。教师可以提醒学生在平台上提交答案。

1. 以下 Python 程序输出了多少个 “A”？

```
n = 5
while n > 0:
    print("A")
    n = n - 1
```

示例程序：checkpoint 5.1.1

-   A. 1
-   B. 4
-   C. 5
-   D. 6

2. 执行以下 Python 程序后，哪个输入值能使程序输出 “The end”？

```
num = int(input())
while num > 0:
    num = int(input())
print("The end")
```

示例程序：checkpoint 5.1.2

-   A. -1
-   B. 1
-   C. 5
-   D. 10

## 3. 以下 Python 程序的输出是什么？

```
x = 4
y = 1
while x > y:
    x = x + 1
    y = y + 3
print(x, y)
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_102_0.png)

-   A. 5 4
-   B. 6 7
-   C. 7 10
-   D. 8 13

## 在线评判

以下练习可以在 Online Judge 中自动评分。平台上还有额外的练习。

## 4. 在线账户通常要求用户输入正确的密码才能登录。假设登录密码是 “mypassword”。完成以下用于登录账户的 Python 程序：

```
pw = input("Please enter your password: ")
while pw != "mypassword":
    pw = input("Please enter your password again: ")
print("Welcome")
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_102_1.png)

## 5. 研究以下 Python 程序：

```
sum = 0
for i in range(0, 5):
    sum = sum + i
    print(i)
print(sum)
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_102_2.png)

使用 while 循环重写上述程序。

```
sum = 0
i = 0
while i < 5:
    sum = sum + i
    print(i)
    i = i + 1
print(sum)
```

# 6 保持连接

-   解释开放数据的概念及其数据集
-   解释什么是应用程序编程接口
-   识别并应用 Python 的数据结构：列表和字典

## 6.1 开放数据

您是否曾使用应用程序查看巴士路线的预计到达时间（ETA），或收到特别天气提示通知？您知道为什么这些应用程序能为我们提供实时信息吗？

![](img/a9395c68cea5d0e57dd4d9cd66171147_103_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_103_1.png)

由香港特区政府统筹的网站 “DATA.GOV.HK” 提供了有关该城市的各类数据，例如实时交通数据、天气数据和统计数据。市民可以免费访问这些数据，用途包括应用程序开发、学术研究或其他分析。这就是**开放数据**的一个例子。

![](img/a9395c68cea5d0e57dd4d9cd66171147_104_0.png)

图 51 *DATA.GOV.HK 网站*

### 提示

### 数据 vs 信息

**数据**是一组未经组织的事实。单独看时，它通常毫无意义；如果不先处理，我们很难用它来获得准确且有意义的结论。

数据经过处理并置于上下文中后，可以转化为**信息**。符合用户需求的信息可以帮助他们做出适当的决策。

![](img/a9395c68cea5d0e57dd4d9cd66171147_104_1.png)

### 活动 6.1

除了查看天气或交通数据，您还能想到开放数据的其他应用吗？浏览 DATA.GOV.HK 并查看网站提供的数据集。然后，设计一个利用这些数据的简单应用程序。

如果您没有头绪，可以参考其他开发者的应用程序。[URL] DATA.GOV.HK 的应用

例如：
-   提供用户位置附近的电动汽车充电站位置
-   提供实时路况供用户规划行程

![](img/a9395c68cea5d0e57dd4d9cd66171147_104_2.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_104_3.png)

eb1218

data 数据 information 信息

105

## 6.2 应用程序编程接口

> 现在我知道互联网上有很多公共数据供我们下载！但我如何获取这些数据呢？

> 想象一下，您获得了一台新的电器：要做的第一件事就是阅读用户手册。开放数据也是如此。尝试下面的练习！

![](img/a9395c68cea5d0e57dd4d9cd66171147_105_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_105_1.png)

### 练习 6.1

#### 编写

-   1. 前往 URL 香港天文台开放数据 API 文档。
-   2. 找到 “API URL”。
    **API URL**
    https://data.weather.gov.hk/weatherAPI/opendata/weather.php
-   3. 查看此 API 请求的 “有效参数”。

![](img/a9395c68cea5d0e57dd4d9cd66171147_105_2.png)

| 参数 | 接受的值 | 描述 |
| --- | --- | --- |
| dataType | flw | flw：本地天气预报 |
| | fnd | fnd：九日天气预报 |
| | rhrread | rhrread：现时天气报告 |
| | warnsum | warnsum：天气警告摘要 |
| | warningInfo | warningInfo：天气警告信息 |
| | swt | swt：特别天气提示 |
| lang | en | en：英文 |
| | tc | tc：繁体中文 |
| | sc | sc：简体中文 |
| | | 默认语言：en |

-   4. 此请求的 “返回类型” 是什么？................................ JSON

我们已经获得了所需的一切。现在，让我们编写一个 Python 程序来获取数据。

-   1. 在 Google Drive 上，前往 “与我共享 > 示例 Colab 笔记本”。
-   2. 打开并复制笔记本 “ch 6 open data_HKO.ipynb”。
-   3. 在第 3 行的代码中，将变量 api 的值设置为文档中的 “API URL”。
    `api = "https://data.weather.gov.hk/weatherAPI/opendata/weather.php"`
-   4. 在第 4 行的代码中，将变量 para1 的值设置为 “dataType=flw”。
    `para1 = "dataType=flw"`
-   5. 在第 5 行的代码中，将变量 para2 的值设置为 “lang=en”。
    `para2 = "lang=en"`
-   6. 点击单元格中的 ▶ 运行程序。示例程序：exercise 6.1.1

```
import requests
import json
api = "https://data.weather.gov.hk/weatherAPI/opendata/weather.php"
para1 = "dataType=flw"
para2 = "lang=en"
url = api + "?" + para1 + "&" + para2
requests.get(url).json()
```

### 理解

您知道变量 url 的值是多少吗？这是一个完整的 API 请求，包括 API URL 和请求参数。请求必须以下列格式发送：

![](img/a9395c68cea5d0e57dd4d9cd66171147_106_0.png)



## AI 与 Python

1 哪个字符将 API URL 与请求参数分隔开来？`?`
2 如果有多个请求参数，哪个字符将各参数彼此分隔开来？`&`
3 哪个字符将参数名与其值分隔开来？`=`

建议解决方案：练习 6.1.2
**修改** 检查香港天文台开放数据 API 所要求的“有效参数”。

1. 为了获取天气警告信息的繁体中文版本，变量 `para1` 和 `para2` 的值应该是什么？

```
api = "https://data.weather.gov.hk/weatherAPI/opendata/weather.php"
para1 = "dataType=warningInfo"
para2 = "lang=tc"
url = api + "?" + para1 + "&" + para2
```

什么是“应用程序编程接口”？

![](img/a9395c68cea5d0e57dd4d9cd66171147_107_0.png)

**应用程序编程接口 (API)** 是应用程序之间的桥梁，允许它们通过**协议**相互通信。组织通过 API 以数字格式发布其数据，以便第三方可以使用程序获取数据。当使用 API 获取数据时，我们不需要知道服务器中的程序是如何运行的。只要我们遵循协议向服务器发出有效的**请求**，它就会通过以特定格式返回我们想要的数据来给出**响应**。

![](img/a9395c68cea5d0e57dd4d9cd66171147_107_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_107_2.png)

**URL** 什么是“应用程序编程接口”？

> 为了简单起见，我们可以将 API 的运作方式比作餐厅里服务员送餐。

想象一下我们在餐厅如何点餐：API 就是服务员，而服务器就是厨房。当顾客下单后，服务员将所点的食物通知厨房（即请求），以便厨房制作。顾客不需要知道厨房是如何烹饪食物的；他们可以坐下来，让服务员将热腾腾的食物（即响应）送到他们的餐桌。

![](img/a9395c68cea5d0e57dd4d9cd66171147_108_0.png)

## 6.3 Python 数据结构

> 数据如此之多，而且大多数都不相关。我如何提取我需要的那条数据？

> 不用担心！我们可以一层一层地分解数据。首先，我们需要了解 Python 如何组织和表示数据。

![](img/a9395c68cea5d0e57dd4d9cd66171147_108_1.png)

### Python 列表和字典

Python 的 `list` 是一种简单的线性数据结构，它将一组数据按顺序存储在连续的变量中。下面是一个将数据排列成一行的列表：

![](img/a9395c68cea5d0e57dd4d9cd66171147_109_0.png)

列表通过 `index`（索引）和 `item`（项目）的组合来存储数据。我们可以使用索引来访问对应项目的值。列表的索引从 0 开始。因此在这个例子中，`mark[0]`（列表中的第一个项目）的值是 98。我们可以使用以下赋值语句将一组数据按顺序放入列表 `mark` 中：

```
mark = [98, 70, 85, 66]
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_109_1.png)

1 执行代码 `print(mark[2])` 的输出是什么？ ........................................... **85**

2 执行以下代码的输出是什么？ ........................................... **80**

```
mark[1] = mark[1] + 10
print(mark[1])
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_109_2.png)

除了列表，Python 中还有一种称为 `dictionary`（字典）的数据结构。字典通过 `key`（键）和 `value`（值）的组合来存储数据。我们只需提供一个键就可以获取相应的值，这使我们能够轻松查找信息。因此，对于下面的例子，`mark["Betty"]` 返回 98。如果字典中存在重复的键，程序将返回最后一个对应的值。

![](img/a9395c68cea5d0e57dd4d9cd66171147_109_3.png)

在 Python 中，字典用花括号表示，项目之间用逗号分隔。每个项目中的键和值用冒号分隔。以下是字典的一个赋值语句：

```
mark = {"Betty": 98,
        "Kim": 70,
        "Louis": 85,
        "Tracy": 66}
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_110_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_110_1.png)

3 执行代码 `print(mark["Tracy"])` 的输出是什么？ **66**

4 执行以下代码的输出是什么？ **60**

```
mark["Louis"] = mark["Kim"] - 10
print(mark["Louis"])
```

> # 提示
如果我们访问的项目超出了列表索引的范围，或者访问了字典中不存在的键，程序在执行时会意外终止。这种错误称为运行时错误。

### 练习 6.2

#### 编写

1 以下是练习 6.1 中的输出：

```
{'generalSituation': 'A fresh to strong easterly airstream is affecting the coast of Guangdong...',
 'tcInfo': '',
 'fireDangerWarning': '',
 'forecastPeriod': 'Weather forecast for today',
 'forecastDesc': 'Mainly cloudy with one or two showers. Bright periods during the day tomorrow.',
 'outlook': 'Mainly cloudy in the next few days. Windier on Wednesday. The weather will become fine gradually later in the week.',
 'updateTime': '2023-05-09T09:45:00+08:00'}
```

2 根据下图编写程序。点击单元格中的 ▶ 运行程序。

```
1 response = requests.get(url).json()
2 print(type(response))
3 print(response["generalSituation"])

<class 'dict'>
A fresh to strong easterly airstream is affecting the coast of Guangdong...
```

![](img/a9395c68cea5d0e57dd4d9cd66171147_110_2.png)

## AI 与 Python

### 理解

`type()` 函数返回变量的数据类型或结构。从上面的结果看，变量 `response` 的数据结构是什么？字典

因此，我们可以输入一个键来获取对应的值。

建议解决方案：练习 6.2.2

### 修改

检查香港天文台开放数据 API 所要求的“有效参数”。

1. 要获取9天天气预报的英文版本，变量 `para1` 和 `para2` 的值应该是什么？

```
api = "https://data.weather.gov.hk/weatherAPI/opendata/weather.php"
para1 = "dataType=fnd"
para2 = "lang=en"
url = api + "?" + para1 + "&" + para2
requests.get(url).json()
```

2. 运行程序后的输出如下：

```
{
    'generalSituation': '...'
    'weatherForecast': [...]
    'updateTime':'...'
    'seaTemp':{...}
    'soilTemp':[...]
}
```

3. 要获取天气预报，字典 `response` 中应该使用哪个键？

```
response = requests.get(url).json()
forecast = response["weatherForecast"]
print(forecast)
print(type(forecast))
```

4. 变量 `forecast` 的数据结构是什么？列表

| forecast | {} | {} | {} | {} | {} | {} | {} | {} | {} |
|---|---|---|---|---|---|---|---|---|---|
| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

**5** 9天天气预报按顺序存储在列表 `forecast` 中。要获取第二天的天气预报，列表中的索引应该是什么？

```
nextday = forecast[0]
print(nextday)
print(type(nextday))
```

**6** 字典 `nextday` 的格式如下：

```
{
  'forecastDate': '...',
  'week': '...',
  'forecastWind': '...',
  'forecastWeather': '...',
  'forecastMaxtemp': {...},
  'forecastMintemp': {...},
  'forecastMaxrh': {...},
  'forecastMinrh': {...},
  'ForecastIcon': ..., 'PSR': '...'
}
```

**7** 要获取预报天气，字典 `nextday` 中应该使用哪个键？

```
nextweather = nextday["forecastWeather"]
print(nextweather)
```

有一些在线工具可以帮助我们快速分解数据。

![](img/a9395c68cea5d0e57dd4d9cd66171147_112_0.png)

## AI 与 Python

检查香港天文台开放数据 API 所要求的“有效参数”。

8 要获取当前天气报告的英文版本，变量 `para1` 和 `para2` 的值应该是什么？

```
api = "https://data.weather.gov.hk/weatherAPI/opendata/weather.php"
para1 = "dataType=rhrread"
para2 = "lang=en"
url = api + "?" + para1 + "&" + para2
requests.get(url).json()
```

建议解决方案：练习 6.2.3

9 复制获取的数据。访问 URL JSON 编辑器并粘贴数据。
视频演示 URL 分解 JSON 格式的值

![](img/a9395c68cea5d0e57dd4d9cd66171147_113_0.png)

10 完成以下代码以获取香港天文台的实时温度。

```
response = requests.get(url).json()
temp = response["temperature"]["data"][1]["value"]
print(temp)
```

## 任务 6.1

### 天气先生

任务 1：天气预报

使用“香港天文台开放数据 API”，获取未来三天的预报最高和最低气温。

建议解决方案：任务 6.1.1

![](img/a9395c68cea5d0e57dd4d9cd66171147_113_1.png)



### 任务二：天气预警与信号

在极端寒冷或炎热天气下，我们容易感到不适。编写一个程序，当预报温度超过或低于指定水平时，发出天气预警，以便市民可以采取保暖或降温措施。以下是一些可供使用的天气预警和信号：

建议解决方案：任务 6.1.2

![](img/a9395c68cea5d0e57dd4d9cd66171147_114_0.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_114_1.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_114_2.png)

![](img/a9395c68cea5d0e57dd4d9cd66171147_114_3.png)

### 提示

你可以下载并使用 `display` 库中的函数来显示图标：

```
import display
display.showImage("very_hot.png")
```

## 任务 6.2

### 下一站是...

### 任务一：列车即将到站

使用港铁的“下一班列车” API，获取接下来四班列车的到站时间。

![](img/a9395c68cea5d0e57dd4d9cd66171147_114_4.png)

网址 实时港铁列车信息

![](img/a9395c68cea5d0e57dd4d9cd66171147_114_5.png)

## AI 与 PYTHON

假设我们正在查询开往金钟方向的**东铁线**列车何时到达**旺角东站**。示例输出如下：

```
2023-02-22 09:51:49 1. 线路代码 (line)
2023-02-22 09:55:49 2. 车站代码 (sta)
2023-02-22 09:59:49 3. 语言 (lang)
2023-02-22 10:03:49
```

我们需要从获取的数据中找出开往指定方向列车的到站时间。

### 任务二：选择车站

修改程序，使用户可以自行输入线路代码、车站代码和方向。示例输出如下：

```
请输入线路: EAL
请输入车站: MKK
请输入目的地 (UP 或 DOWN): UP
2023-02-22 10:19:24 目的地: LOW
2023-02-22 10:23:24 目的地: LOW
2023-02-22 10:26:24 目的地: LMC
2023-02-22 10:30:24 目的地: LOW
```

### 任务三：倒计时

修改程序，以剩余分钟数的形式显示预计到站时间。示例输出如下：

```
请输入线路: EAL
请输入车站: MKK
请输入目的地 (UP 或 DOWN): UP
1 分钟后到达 目的地: LOW
5 分钟后到达 目的地: LOW
9 分钟后到达 目的地: LMC
13 分钟后到达 目的地: LOW
```

### 提示

参考以下示例程序进行时间差计算：

```
from datetime import datetime
start = datetime.strptime("2023-02-21 17:44:21", "%Y-%m-%d %H:%M:%S")
end = datetime.strptime("2023-02-21 17:45:23", "%Y-%m-%d %H:%M:%S")
diff = (end - start)
print(diff.seconds)
```

这个检查点可以在 iClass 活动中完成。教师可以提醒学生在平台上提交答案。

## 检查点 6.1

1.  以下 Python 程序的输出是什么？
```
drinks = ["water", "tea", "coffee", "matcha"]
print(drinks[3])
```
A. drinks[3]
B. drinks["coffee"]
C. coffee
D. matcha

2.  以下 Python 程序的输出是什么？
```
menu = {"water":10, "tea":23, "coffee":39, "matcha":38}
print(menu["coffee"])
```
A. coffee
B. 39
C. {"coffee":39}
D. None

3.  以下 Python 程序的输出是什么？
```
num = [2, 6, 2, 3]
out = 0
for i in range(0, 4):
    out = out + num[i]
print(out)
```
13

4.  根据上题，该程序的目的是什么？
A. 打印列表中的所有项目
B. 计算列表中的总项目数
C. 计算列表各项的和
D. 打印列表中最后一个项目的值

## 在线判题系统

以下练习可以在在线判题系统中自动评分。平台上还有额外的练习。

5.  下表列出了字典 `mark` 中的键及其对应的值：

| mark | 76 | 88 | 65 | 92 |
|:---:|:---:|:---:|:---:|:---:|
| "Cathy" | "Daisy" | "Jay" | "Leo" | |
| key | ← value | ← value | ← value | ← value |

建议解决方案：检查点 6.1.5

编写一行 Python 代码来创建这个字典。

```
mark = {"Cathy":76, "Daisy":88, "Jay":65, "Leo":92}
```

6.  参考字典 `lunch`：

```
{"sets": [{"starter": "salad", "main_course": "carbonara"},
        {"starter": "soup", "main_course": "hawaiian pizza"}],
"specials": "swiss wing",
"drinks": ["coke", "latte", "water"],
"dessert": ["cheese cake", "chocolate ice cream"]
}
```

Ken 点了以下餐品：
- 汤
- 夏威夷披萨
- 可乐

建议解决方案：检查点 6.1.6

编写 Python 代码输出 Ken 点的餐品。

```
print(lunch["sets"][1]["starter"])
```

```
print(lunch["sets"][1]["main_course"])
```

```
print(lunch["drinks"][0])
```

题库：AI&Python_QuestionBank_Ch6_en

## 附录

**流程图**使用特定形状并将其连接起来以表示算法。以下是流程图中常用的一些形状：

| 用途 | 流程图形状 |
|---|---|
| 开始 / 结束 | ![开始/结束形状](image_placeholder_1) |
| 处理 / 赋值 | ![处理形状](image_placeholder_2) |
| 输入 / 输出 | ![输入/输出形状](image_placeholder_3) |
| 判断 | ![判断形状](image_placeholder_4) |
| 模块 | ![模块形状](image_placeholder_5) |

| | Python | 流程图 |
|---|---|---|
| if 条件语句 | `if <条件>: <结果>` | ![If 流程图](image_placeholder_6) |
| if-else 条件语句 | `if <条件>: <结果 1> else: <结果 2>` | ![If-Else 流程图](image_placeholder_7) |
| if-elif 条件语句 | `if <条件 1>: <结果 1> elif <条件 2>: <结果 2> else: <结果 3>` | ![If-Elif 流程图](image_placeholder_8) |

## 笔记 Notes

![](img/a9395c68cea5d0e57dd4d9cd66171147_119_0.png)
