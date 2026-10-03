
## 代码示例

```
if occupied[x+dif][y-dif] == turn \
and occupied[x+dif+1][y-dif-1] == turn \
and occupied[x+dif+2][y-dif-2] == turn \
and occupied[x+dif+3][y-dif-3] == turn \
and x+dif >= 0 and y-dif-3 >= 0:
    win = True
except IndexError:
    pass
return win
```

## 定义 `win_game()` 函数

```
def win_game(col, row, turn):
    win = False
    # 将列号和行号转换为 occupied 列表中的索引
    x = col-1
    y = row-1
    # 检查所有获胜的可能性
    if vertical4(x, y, turn) == True:
        win = True
    if horizontal4(x, y, turn) == True:
        win = True
    if forward4(x, y, turn) == True:
        win = True
    if back4(x, y, turn) == True:
        win = True
    # 返回存储在 win 中的值
    return win
```

--snip--

*清单 11-4：脚本的前半部分，用于禁止无效移动并宣布获胜与平局*

我们从 `tkinter` 包中导入 `messagebox` 模块，以便显示关于获胜、平局和无效移动的消息。

在❶处，我们创建了列表 `validinputs` 来跟踪有效的移动。最初，所有七列都是有效的。如果一列已经包含六个棋子，它将从列表中移除。

玩家可以通过在四种方向之一（水平、垂直、正斜杠方向（`/`）或反斜杠方向（`\`））上连成四个棋子来赢得游戏。因此，我们定义了四个函数来检查每种获胜方式。

在②处，我们定义了 `horizontal4()`，用于检查玩家是否通过水平成功连接四个棋子而赢得游戏。在该函数中，我们创建了变量 `win` 并赋予其默认值 `False`。然后，函数检查玩家是否水平连接了四个棋子。如果是，`win` 的值变为 `True`。当调用函数 `horizontal4()` 时，它返回存储在变量 `win` 中的值。让我们看看这个函数的细节。

我们将使用 `x = col-1` 和 `y = row-1` 将游戏板上的列号和行号转换为 `occupied` 列表中的索引。列号为 `col`、行号为 `row` 的单元格对应于 `occupied` 中的 `occupied[x][y]`。为简单起见，在本章的剩余部分，我们将称此单元格为 `[x][y]`。

玩家可以通过四种方式水平连接四个棋子：

- 单元格 `[x-3][y]`、`[x-2][y]` 和 `[x-1][y]` 都与单元格 `[x][y]` 颜色相同。
- 单元格 `[x-2][y]`、`[x-1][y]` 和 `[x+1][y]` 都与单元格 `[x][y]` 颜色相同。
- 单元格 `[x-1][y]`、`[x+1][y]` 和 `[x+2][y]` 都与单元格 `[x][y]` 颜色相同。
- 单元格 `[x+1][y]`、`[x+2][y]` 和 `[x+3][y]` 都与单元格 `[x][y]` 颜色相同。

因此，我们定义了一个变量 `dif` 来遍历四个值（`-3`, `-2`, `-1`, `0`）。对于 `dif` 的每个值，我们检查所有四个单元格——`[x+dif][y]`、`[x+dif+1][y]`、`[x+dif+2][y]` 和 `[x+dif+3][y]`——是否具有相同的颜色。如果是，我们将 `win` 的值更改为 `True`。

在此过程中，我们需要对 `IndexError` 进行异常处理，因为例如，`x+3` 的值可能是 `8`，但棋盘只有七列。如果我们不对 `IndexError` 进行异常处理，脚本在检查玩家是否获胜时会崩溃。

此外，我们确保没有索引为负值，因为负索引在 Python 中具有非常特定的含义。在 Python 中，负索引会绕回到列表的开头，而不是在末尾结束。例如，索引 `-1` 在 Python 中指的是列表中的最后一个元素，`-2` 指的是倒数第二个，依此类推。负索引不会引发 `IndexOutOfBounds` 错误，但其行为也不会如你所料。

让我们看一个具体的例子：对于 `x = 1` 和 `y = 2`，当脚本检查单元格 `[x-3][2]` 时，它会查看单元格 `[-2][2]`，这实际上是单元格 `[5][2]`，因为 `-2` 指的是 `x` 中的倒数值，即 `5`（即第六列，因为总共有七列）。因此，我们在函数中放入条件 `x+dif >= 0`，以确保任何地方都没有负索引。

最后，我们在水平连接四个棋子获胜的四种情况中的每一种都使用了 `try` 和 `except`。相反，如果我们只使用一组 `try` 和 `except` 来处理所有四种获胜情况，那么每当发生任何 `IndexError` 时，脚本将跳过所有剩余情况并直接转到 `except` 分支。这将导致脚本无法识别许多获胜情况。

类似地，我们定义了 `vertical4()` 来检查通过垂直连接四个棋子是否获胜❸。然后 `forward4()` 检查正斜杠对角线获胜，`back4()` 检查反斜杠对角线获胜。

在❹处，我们定义了 `win_game()`，用于检查 13 种获胜场景中的任何一种（四种水平、一种垂直、四种正斜杠对角线和四种反斜杠对角线）。在 `win_game()` 中，我们创建了变量 `win` 并赋予其默认值 `False`。函数首先将列号和行号 `col` 和 `row` 转换为 `occupied` 列表中的索引 `x` 和 `y`。然后，函数调用刚刚定义的四个函数，以查看玩家是否可能获胜。如果这四个函数中的任何一个返回 `True`，则 `win` 的值变为 `True`，并且当调用 `win_game()` 时，它将返回 `True`。

现在让我们检查脚本的后半部分（我们将其保存为 `conn_click.py`），如清单 11-5 所示。

```
--snip--
# 统计回合数
❶ rounds=1
# 定义一个 conn() 函数，用于在单元格中放置棋子
def conn(x,y):
    # 声明全局变量
    ❷ global turn, rounds, validinputs
    # 根据 x 和 y 值计算列号
    if -350<x<350 and -300<y<300:
        col = int((x+450)//100)
    else:
        print('You have clicked outside the game board!')
    # 检查是否为有效移动
    if col in validinputs:
        # 计算该列中最低的可用行号
        row = len(occupied[col-1])+1
--snip--
        # 前往该单元格并放置玩家颜色的点
        t.up()
        t.goto(xs[col-1],ys[row-1])
        t.dot(80,turn)
        t.update()
        # 将移动添加到 occupied 列表中以进行跟踪
        occupied[col-1].append(turn)
        # 检查玩家是否获胜
        ❸ if win_game(col, row, turn) == True:
            # 如果玩家获胜，则使所有移动无效，结束游戏
            validinputs = []
            messagebox.showinfo("End Game",f"Congrats player {turn}, you won!")
        # 如果所有单元格都被占据且没有赢家，则为平局
        elif rounds == 42:
            messagebox.showinfo("Tie Game","Game over, it's a tie!")
        # 统计回合数
        rounds += 1

        # 更新有效移动列表
        ❹ if len(occupied[col-1]) == 6:
            validinputs.remove(col)
        # 将回合交给另一位玩家
        if turn == "red":
            turn = "yellow"
        else:
            turn = "red"
    # 如果 col 不是有效移动，则显示错误消息
    else:
        messagebox.showerror("Error","Sorry, that's an invalid move!")

# 将鼠标点击绑定到 conn() 函数
t.onscreenclick(conn)
t.listen()
--snip--
```

*清单 11-5：脚本的后半部分，用于禁止无效移动并宣布获胜与平局*

在❶处，我们创建了变量 `rounds` 来跟踪已进行的回合数，对应于游戏板上的棋子数量，以便当数量达到 42 时我们可以宣布平局。

我们更改了 `conn()`❷ 以声明三个全局变量，以便它们的值可以在函数内部和外部都被识别。在❸处，我们调用 `win_game()` 来查看是否有人获胜。如果是，我们将 `validinputs` 更改为空列表，这样就不能再进行任何移动。将弹出一个消息框，显示“恭喜玩家 red，你赢了！”或“恭喜玩家 yellow，你赢了！”

图 11-3 显示了红方玩家赢得了一局游戏。

![](img/84aa44d699727ba5c0a63ecc5d8353c5_243_0.png)

*图 11-3：红方获胜！较深的棋子是红色，较浅的是黄色。*

如果没有人获胜但 `rounds` 达到 42，脚本将宣布平局（图 11-4）。

## 语音控制版本

现在我们准备好添加语音控制功能了！

首先，我们将计算机设置为游戏中的对手。当你作为红方玩家走完一步后，计算机会随机选择一个黄方走法，直到游戏结束。一旦你理解了与计算机对战的工作原理，那么与另一个人进行语音控制的游戏就非常简单了。我将其留作章末练习，脚本可在本书资源网站上获取。

> **注意**

为了节省空间并专注于创建语音控制的四子棋，我们仅讨论单人版本，其中你总是先走。在我们第17章的终极语音个人助理中，你将看到该游戏的通用版本，你可以选择与计算机或人类对战，并选择先手或后手。

从本书资源下载 `conn_hs.py` 并将其保存在你的章节目录中。清单11-6突出了 `conn_hs.py` 和 `conn_click.py` 之间的差异。
