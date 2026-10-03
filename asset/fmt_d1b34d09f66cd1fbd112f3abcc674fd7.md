
`turtle`模块有几个内置形状，包括常用的`dot()`函数，用于创建一个点。你还将学习如何创建基本形状，如三角形、正方形和网格线。

## 使用`dot()`函数

`dot()`函数创建一个具有指定直径和颜色的点。例如，命令`dot(30, 'red')`创建一个直径为30像素的红点。我们将在井字棋和四子棋游戏中使用它来创建游戏棋子。

清单9-5，`dots.py`，展示了`dot()`函数的工作原理。

```python
import turtle as t

t.Screen()
t.setup(600,500,100,200)
t.bgcolor('lightgreen')
t.title('Python Turtle Graphics')
❶ t.up()
❷ t.goto(150,100)
❸ t.dot(120, 'red')
t.goto(-150,100)
t.dot(135, 'yellow')
❹ t.goto(150,-100)
t.dot(125, 'blue')
t.goto(-150,-100)
t.dot(140, 'green')
t.hideturtle()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-5：`dots.py`的Python代码

首先我们抬起笔❶。然后我们移动到点(150, 100)❷。我们告诉海龟在点(150, 100)周围放置一个直径为120像素的红点❸。

接下来，我们将海龟移动到(−150, 100)并绘制一个直径为135像素的黄点。请注意，由于笔已经抬起，你不需要再次使用`up()`。即使笔抬起，海龟仍然可以绘制点。

从❶开始，海龟移动到(150, −100)并绘制一个直径为125像素的蓝点。然后它移动到(−150, −100)并绘制一个直径为140像素的绿点。图9-5展示了结果。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_107_0.png)

图9-5：在`turtle`模块中创建点。

## 绘制你自己的形状

你也可以在`turtle`模块中绘制自己的形状。我们将在这里看一些基本形状。

### 三角形

创建三角形最简单的方法是使用`goto()`。清单9-6，`triangle.py`，绘制了一个顶点在(−50, −50)、(50, −50)和(0, 100)的三角形。

```python
from turtle import *

Screen()
setup(600,500,100,200)
bgcolor('springgreen3')
title('Python Turtle Graphics')
hideturtle()
tracer(False)
❶ pencolor('blue')
pensize(5)
up()
❷ goto(-50,-50)
❸ down()
❹ goto(50,-50)
❺ goto(0,100)
❻ goto(-50,-50)
update()
done()
try:
    bye()
except Terminator:
    pass
```

清单9-6：`triangle.py`的Python代码

`tracer()`函数告诉脚本是否追踪海龟的移动。默认值是`tracer(True)`，这意味着脚本会逐步向你展示海龟的移动。当海龟笔绘制东西时，你会看到绘画过程，一笔接一笔。如果我们使用`tracer(False)`，则会直接打印最终的绘图，但脚本不会显示中间步骤。

我们将笔的颜色更改为蓝色❶，大小设置为5。我们抬起笔并移动到点(-50, -50)❷，然后放下笔❸并移动到点(50, -50)❹。这形成了三角形的第一条边。笔放下后，我们让海龟移动到点(0, 100)❺，形成第二条边。当我们将它送回点(-50, -50)❻以完成三角形时，底边就绘制好了。

请注意，由于我们使用了命令`tracer(False)`来不显示每个渐进的绘图步骤（从而节省时间），我们需要在脚本末尾放置`update()`来显示最终的绘图。图9-6展示了完成的图片。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_108_0.png)

> 动手试试

运行`triangle.py`，并添加另一个三角形，其三个顶点分别为：(−100, −100)、(100, 100)和(0, 150)。

### 矩形

我们可以像绘制三角形一样使用`goto()`来绘制矩形，但也可以使用`forward()`和`left()`。在许多情况下，使用`goto()`函数或`forward()`和`left()`函数可以达到相同的目标。如果你知道目标的坐标，`goto()`更容易；如果你知道两点之间的距离，方向函数更容易。

在这里，我们将使用`forward()`和`left()`。你将在第xx页的“章末练习”中通过使用`goto()`达到相同的结果。

我们将绘制一个顶点为(0, 0)、(200, 0)、(200, 100)和(0, 100)的矩形。输入清单9-7中所示的脚本`rectangle.py`。

```python
import turtle as t

## Set up the screen
t.Screen()
t.setup(600,500,100,200)
t.bgcolor('green')
t.title('Python Turtle Graphics')
t.hideturtle()
t.tracer(False)
t.pensize(6)
## Draw the first side
t.forward(200)
t.left(90)
## Draw the second side
t.forward(100)
t.left(90)
## Draw the third side
t.forward(200)
t.left(90)
## Finish the rectangle
t.forward(100)
t.update()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-7：`rectangle.py`的Python代码

我们首先设置屏幕。在❶处，我们将笔的大小设置为6。我们没有指定笔的颜色，因此将使用默认的黑色。在❷处，海龟从初始位置(0, 0)向前移动200像素，形成矩形的第一条边。

在❸处，海龟向左转90度，使其朝上，然后向前移动100像素❹形成第二条边。然后我们让海龟向左转90度❺，使其朝西，并向前移动200像素绘制第三条边❻。矩形的最后一条边以类似方式形成。

输出如图9-7所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_110_0.png)

图9-7：在`turtle`模块中绘制矩形。

我们将使用这个矩形绘制技巧来为即将到来的游戏创建一个棋盘。

### 绘制网格线

像井字棋和四子棋这样的游戏使用网格。我们可以通过绘制正方形来简单地制作一个网格。在这里，我们将绘制一个有六行七列的游戏板；水平线将比垂直线更细、更浅，以匹配我们在四子棋游戏中将要做的。输入清单9-8中`grid_lines.py`的代码。

```python
import turtle as t

## Set up the screen
t.Screen()
```

### 动画

在本节中，你将学习如何使用`clear()`和`update()`来清除当前图像并替换为下一帧，从而创建动画。

#### 动画的工作原理

`clear()`函数会擦除海龟在屏幕上绘制的所有内容。然后你可以重新绘制对象，并使用`update()`将它们显示在屏幕上。如果你重复执行此操作，图像的快速替换将产生动画效果。

我们将通过制作一个简单的时钟来探索动画，如清单9-9中的`turtle_clock.py`所示。

```python
import turtle as t
import time

import arrow

## Set up the screen.
t.setup(800,600, 10, 70)
t.tracer(False)
t.bgcolor('lightgreen')
t.hideturtle()
## Put the script in an infinite loop
while True:
    # Clear the screen
    t.clear()
    # Obtain the current time
    current_time = arrow.utcnow().format('hh:mm:ss A')
    t.color('blue')
    t.up()
    t.goto(-300,50)
    # Write the first line of text
    t.write('The Current Time Is\n',font=('Arial',50,'normal'))
    t.color('red')
    t.goto(-300,-100)
    # Write what time it is
    t.write(current_time,font=('Arial',80,'normal'))
    time.sleep(1)
    # Put everything on screen
    t.update()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-9：`turtle_clock.py`的Python代码

我们导入模块并设置屏幕。在❶处，我们开始一个无限循环。在每次迭代中，脚本首先使用`clear()`❷擦除屏幕上的所有内容。然后我们使用`arrow`模块获取当前时间，并将值存储在变量`CurrentTime`❸中。

`turtle`模块中的`write()`函数在屏幕上书写文本。它接受要显示的文本作为第一个参数，要使用的字体作为第二个参数。在❹处，我们用蓝色将"The Current Time Is"写到屏幕上。在❺处，脚本用红色书写当前时间。

脚本随后暂停一秒，并使用`update()`❻确保所有新绘制的内容都已更新。如果你运行该脚本，你会注意到时间每秒都在变化（图9-9）。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_113_0.png)

图9-9：在`turtle`模块中创建动画。

我们将经常使用这种方法在各种游戏中创建动画。

> **动手试试**

运行`turtle_clock.py`。然后修改脚本，将"The Current Time Is"替换为从`arrow`模块获取的当前日期，格式为"January 01, 2021"。

### 使用多个海龟

现在我们将看看如何同时使用两个海龟——相当于使用两支笔。在第12章中，当我们创建猜单词游戏时，我们将使用一个海龟在游戏板上创建金币，另一个海龟来计算玩家剩余的次数。每当玩家猜错一个字母时，我们将擦除之前的数字并更改为新数字。如果我们只使用一个海龟，所有内容，包括金币图像，都将被擦除。如果我们使用第二个海龟，我们可以保持其他所有内容在屏幕上，只更改第二个海龟绘制的内容。

在清单9-10`two_turtles.py`中，我们将使用一个海龟绘制一个正方形，另一个在它下方书写内容。

```python
import turtle as t

## Set up the screen
t.setup(810,710, 10, 70)
t.tracer(False)
t.hideturtle()
t.bgcolor('lightgreen')
t.color('blue')
t.pensize(5)
t.up()
t.goto(-200,-100)
t.down()
t.forward(400)
t.left(90)
t.forward(400)
t.left(90)
t.forward(400)
t.left(90)
t.forward(400)
## Create a second turtle
msg = t.Turtle()
msg.hideturtle()
msg.up()
msg.color('red')
msg.goto(-300,-200)
msg.write('this is written by the second turtle',font=('Arial',30,'normal'))
t.update()
t.done()
try:
    t.bye()
except t.Terminator:
    print('exit turtle')
```

清单9-10：`two_turtles.py`的Python代码

我们从`turtle`模块导入所有函数，并设置一个大小为810 x 710像素的屏幕。从❶开始，我们在屏幕中央绘制一个蓝色正方形，类似于我们绘制矩形的方式，但所有边的长度相同。

在❷处，我们使用`Turtle()`创建第二个海龟并将其命名为`msg`。我们告诉脚本隐藏第二个海龟❸。

第二个海龟`msg`抬起画笔❹，将颜色更改为红色❺，移动到(0, -200)，并书写消息"Written by the second turtle"❻。`update()`函数刷新屏幕以绘制两个海龟创建的所有内容，如图9-10所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_115_0.png)

图9-10：使用两个海龟创建的屏幕

> **动手试试**

运行`two_turtles.py`，然后修改它以添加第三个海龟。使用新的海龟在屏幕底部书写一条消息。

## 总结

在本章中，你学习了`turtle`模块的基础知识。你首先学习了如何设置海龟屏幕，然后进行了基本的移动，如前进、后退、左转和右转。你使用内置函数和基本移动命令创建了各种形状。

最后，你学习了如何在`turtle`模块中使用`clear()`和`update()`函数创建动画效果。在接下来的几章中，你将学习如何使用这些技能创建语音控制的图形游戏。

## 章节练习

1. 修改`set_up_screen.py`，使屏幕宽度为500像素，高度为400像素，背景颜色为蓝色，标题为`Modified Screen`。

2. 修改`forward_backward.py`，使海龟先向后移动100像素，然后向前移动250像素。

3. 修改`dots.py`，使其仅在点(-100, -100)和(100, 100)处有两个直径为60的浅绿色圆点。

4. 修改`triangle.py`，使三角形的三条边为红色，粗细为3。

5. 使用`goto()`复制`rectangle.py`中的结果。不允许使用`forward()`、`backward()`、`left()`或`right()`函数。

## 10

### 井字棋

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_118_0.png)

在本章中，你将构建一个语音控制的井字棋游戏，以实践你所有的新技能。你将绘制一个带有蓝色和白色游戏棋子的游戏板，禁止无效移动，并检测玩家是否获胜。然后你将添加语音识别和文本转语音功能，并设置游戏，让你与自己的电脑对战。

像往常一样，本章的所有脚本都可在本书的资源页面www.nostarch.com/makepythontalk/上找到。开始之前，请为本章设置文件夹`/mpt/ch10/`。

#### 新技能

- 在`turtle`模块中使用鼠标点击

- 将坐标转换为游戏板上的单元格编号

- 编写游戏规则

- 使用`tkinter`显示弹出消息框

- 语音控制游戏

### 游戏规则

井字棋可能是世界上最知名的游戏之一，但为了确保，在创建游戏板之前，我将回顾一下规则。在井字棋中，两名玩家轮流在三乘三的网格中标记一个单元格为X或O。第一个在水平、垂直或对角线上连接三个X或O的玩家获胜。如果在所有单元格填满之前没有人连接三个，则游戏平局。我们将使用蓝色和白色的圆点作为游戏棋子，而不是X和O。

### 绘制游戏板

我们将在屏幕上绘制一个三乘三的网格，并为每个单元格分配一个编号，以便我们可以告诉脚本在哪里放置每个游戏棋子。打开你的Spyder编辑器，复制清单10-1中的代码，并将脚本保存为章节文件夹中的`ttt_board.py`。

```python
import turtle as t

## Set up the screen
t.setup(600,600, 10, 70)
t.tracer(False)
t.bgcolor("red")
t.hideturtle()
t.title("Tic-Tac-Toe in Turtle Graphics")
## Draw horizontal lines and vertical lines to form grid
t.pensize(5)
for i in (-100,100):
    t.up()
    t.goto(i, -300)
    t.down()
    t.goto(i, 300)
    t.up()
    t.goto(-300,i)
    t.down()
```

### 绘制井字棋游戏棋盘

我们导入`turtle`模块中的所有函数，并将屏幕设置为600×600像素。由于我们有一个三乘三的网格，每个单元格为200×200像素。我们将背景色设置为红色，并将标题设置为"Turtle Graphics中的井字棋"。
