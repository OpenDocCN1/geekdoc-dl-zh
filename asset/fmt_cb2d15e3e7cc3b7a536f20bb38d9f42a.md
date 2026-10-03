
在这个例子中，电脑应该避免某个特定的走法，以免对手在下一回合获胜。

在图13-2的左侧，轮到红方玩家走棋。如果红方玩家选择第6列作为下一步，对手就可以在接下来的回合获胜，如图右侧所示。因此，红方玩家应该避免这个走法。

![](img/84aa44d699727ba5c0a63ecc5d8353c5_272_0.png)

![](img/84aa44d699727ba5c0a63ecc5d8353c5_272_1.png)

图13-2：在这个例子中，红方玩家应该避免第6列。

这里，红方玩家走了一步棋，让黄方得以获胜。我们可以用这个规则来避免这种失败：如果你下一步走`x`，而你的对手在两步之后在同一列`x`放置棋子并赢得游戏，你就应该在下一步避免走`x`。

## 需要阻止的走法

在下一种情况下，电脑应该阻止某个特定的走法，以免对手在两步之内获胜。

在图13-3的左侧，轮到红方玩家走棋。如果红方玩家下一步不选择第3列，对手就可以选择第3列并在接下来的回合获胜。因此，红方玩家应该阻止这个走法。

![](img/84aa44d699727ba5c0a63ecc5d8353c5_272_2.png)

![](img/84aa44d699727ba5c0a63ecc5d8353c5_272_3.png)

图13-3：红方玩家应该阻止第3列。

这里，红方玩家走了不同的一步——第6列——并输掉了游戏。所以规则如下：如果红方走下一步`x`，而黄方对手能在两步之内走不同的一步`y`并获胜，红方就应该在下一步阻止黄方的走法`y`。

## 实现提前思考两步的策略

让我们通过使用刚才讨论的三种技巧（一种用于思考一步，两种用于思考两步）来让电脑最多提前思考两步。

打开`conn_think1.py`，用清单13-2中定义的新`best_move()`函数替换原来的`best_move()`，并将新脚本保存为`conn_think2.py`放在你的章节文件夹中（或者你可以从本书资源中下载它）。

```
--snip--
# 定义 best_move() 函数
def best_move():
    # 第一步走第4列
    if len(occupied[3]) == 0:
        return 4
    # 如果只有一列有空位，就走那一列
    if len(validinputs) == 1:
        return validinputs[0]
    # 否则，假设性地看看下一步会发生什么
    winner = []
    # 遍历所有可能的走法，看看是否有能获胜的走法
    ❶ for move in validinputs:
        tooccupy = deepcopy(occupied)
        tooccupy[move-1].append('red')
        if win_game(move, 'red', tooccupy) == True:
            winner.append(move)
    # 如果有能获胜的走法，就走它
    if len(winner) > 0:
        return winner[0]
    # 如果没有能获胜的走法，就提前看两步
    ❷ if len(winner) == 0 and len(validinputs) >= 2:
        loser = []
        # 检查你的对手是否有能获胜的走法
        for m1 in validinputs:
            for m2 in validinputs:
                if m2 != m1:
                    tooccupy = deepcopy(occupied)
                    tooccupy[m1-1].append('red')
                    tooccupy[m2-1].append('yellow')
                    if win_game(m2, 'yellow', tooccupy) == True:
                        winner.append(m2)
                if m2 == m1 and len(occupied[m1-1]) <= 4:
                    tooccupy2 = deepcopy(occupied)
                    tooccupy2[m1-1].append('red')
                    tooccupy2[m2-1].append('yellow')
                    if win_game(m2, 'yellow', tooccupy2) == True:
                        loser.append(m2)
        # 如果你的对手有能获胜的走法，就阻止它
        if len(winner) > 0:
            return winner[0]
        # 如果你能走一步帮助对手获胜，就避免它
        if len(loser) > 0:
            myvalids = deepcopy(validinputs)
            for i in range(len(loser)):
                myvalids.remove(loser[i])
            if len(myvalids) > 0:
                return choice(myvalids)
--snip--
```

清单13-2：让电脑最多提前思考两步。

在新定义的函数`best_move()`中，脚本根据棋盘上当前的棋子来搜索最佳走法。如果这是游戏的第一步，函数会选择中间的列。如果只剩一步可走，函数就将最佳走法定义为唯一剩下的那一步。

如果还有多步可走，函数会检查每一种可能的走法，看看是否有任何走法能立即让红方玩家（电脑）获胜❶。如果有，函数会将该走法作为最佳走法返回，并将其存储在`winner`中。如果没有，函数将提前看两步，看看对手是否能在两步之内获胜❷。

函数检查两种不同的情况：如果红方玩家的走法`m1`（第一步）和黄方玩家的走法`m2`（第二步）导致黄方玩家在两步之内获胜，我们就将走法`m2`添加到列表`winner`中。如果红方玩家的走法`m1`和黄方玩家的走法`m2=m1`导致黄方玩家在两步之内获胜，我们就将走法`m2`添加到列表`loser`中。

脚本检查`winner`是否为空。如果不为空，电脑将选择对手的获胜走法来阻止对手获胜。否则，电脑将检查列表`loser`是否为空。如果不为空，电脑将避免所有`loser`中的元素，以免帮助对手获胜❸。

运行`conn_think2.py`并与电脑对战几次。你会注意到游戏有所改进，因为电脑现在可以提前思考两步，并试图阻止你在下一回合获胜。

> **动手试试**

运行`conn_think2.py`，尝试自己赢得游戏。注意电脑是否在出现机会时阻止你获胜。

## 提前思考三步

下一节将让电脑在走棋前提前三步思考。如果电脑在下一步没有获胜走法，且对手在两步之内没有获胜走法，电脑将提前三步思考。

电脑将选择最有可能在三步之内获胜的下一步。特别是，如果存在一步能保证电脑在三步之内获胜，电脑就会将该步选为最佳走法。让我们用一个例子来演示。

### 三步获胜的例子

脚本`conn_think2.py`比`conn_think1.py`更难击败，但并非不可能。一个老练的玩家会注意到电脑错过了一些本可以在三步之内获胜的走法。

这是一个例子。在图13-4的左侧，轮到电脑（红方玩家）走棋。如果电脑在第3列放置一枚棋子，电脑就能保证在下一步获胜，因为对手（黄方玩家）只能阻止第1列或第5列中的一列。然后电脑可以在第三步占据另一列（第5列或第1列）并赢得游戏。

但相反，电脑选择了第6列，如图13-4右侧所示，错过了一个确保获胜的机会。

![](img/84aa44d699727ba5c0a63ecc5d8353c5_275_0.png)

因此，我们应该对游戏进行进一步改进。你将构建一个能提前三步思考的游戏。

### 实现提前三步思考的策略

让我们允许电脑最多提前三步思考。

打开`conn_think2.py`，将新定义的`validmoves()`函数和清单13-3中高亮显示的部分添加到`best_move()`函数中，并将新脚本保存为`conn_think.py`放在你的章节文件夹中。或者，你可以从本书资源中下载它。这是我们提前三步思考策略的完整脚本。

```
--snip--
# 定义 validmoves() 函数，以确保未来的三步走法
# 不会导致任何一列的棋子超过六个
def validmoves(m1,m2,m3,occupied):
    validmove = False
    if m1 == m2 == m3 and len(occupied[m1-1]) <= 3:
        validmove = True
    if m1 == m2 and m2 != m3 and len(occupied[m1-1]) <= 4:
        validmove = True
    if m1 == m3 and m2 != m3 and len(occupied[m1-1]) <= 4:
        validmove = True
    if m3 == m2 and m2 != m1 and len(occupied[m3-1]) <= 4:
        validmove = True
    return validmove

# 定义 best_move() 函数
def best_move():
    # 第一步选择第4列
    --snip--
    # 否则，向前看3步
    ❶ if len(winner) == 0 and len(loser) == 0:
        # 查看所有可能的3步组合
        for m1 in validinputs:
            for m2 in validinputs:
                for m3 in validinputs:
                    if validmoves(m1,m2,m3,occupied) == True:
                        tooccupy3 = deepcopy(occupied)
                        tooccupy3[m1-1].append('red')
                        tooccupy3[m2-1].append('yellow')
                        tooccupy3[m3-1].append('red')
                        if win_game(m3, 'red', tooccupy3) == True:
                            winner.append(m1)
        # 查看当前是否有一步棋能在3步后获胜
        if len(winner)>0:
            ❷ cnt = {winner.count(x):x for x in winner}
            maxcnt = sorted(cnt.keys())[-1]
            return cnt[maxcnt]
    --snip--
```

清单 13-3：让计算机思考最多三步。

我们首先定义`validmoves(m1,m2,m3,occupied)`函数，以确保未来假设的三步棋`m1`、`m2`和`m3`（由列表的列表`occupied`表示的游戏棋盘）不会导致任何列拥有超过六个棋子。如果这三步棋导致七列中的任何一列包含超过六个棋子，该函数返回`False`；否则，返回`True`。

与`conn_think2.py`类似，计算机首先检查是否可以立即走出一步致胜的棋。如果可以，它就会走那一步。如果不行，它会检查对手是否能在两步后走出致胜的棋。如果可以，计算机就会试图阻止。

如果对手在两步内没有致胜的棋，计算机就会向前看三步❶。它检查所有三步棋的组合：计算机的下一步`m1`；对手的第二步`m2`；以及计算机的第三步`m3`。如果某个组合能让玩家获胜，那么下一步`m1`就会被添加到列表`winner`中。

然而，仅仅因为一个移动`x`在`winner`中，并不意味着这步棋能保证计算机在三步内获胜，因为它无法保证对手会在第二步选择`m2`。此外，`winner`可能包含多个值。因此，`best_move()`函数会寻找`winner`中出现频率最高的值，因为那步棋最有可能让计算机在三步内获胜。

与Python中的大多数事情一样，有很多方法可以找到列表中出现频率最高的值。我们利用一种称为*列表推导式*的技巧来创建一个内联字典`cnt`。在这个字典中，键是移动在`winner`中出现的次数，值是该移动❷。例如，如果`winner`有六个元素`[7, 6, 6, 5, 5, 5]`，字典`cnt`将是`{1:7, 2:6, 3:5}`。然后我们对`cnt`的键进行排序，找到最高频率并将其称为`maxcnt`。这里，`maxcnt`的值为3，因为一个值出现的最高次数是三次。最后，我们使用`maxcnt`来检索具有最高频率的字典元素。这里，移动5在`winner`中出现最频繁。

如果你运行`conn_think.py`并玩游戏，你会发现计算机几乎不可能被击败。如果你每一步都走对了，你可以打成平手。一旦你走错一步，计算机就会抓住机会赢得比赛。

> **动手试试**

运行`conn_think.py`五次，并尽力赢得每场比赛。看看你能赢多少场。

## 机器学习策略

让四子棋变聪明的另一种方法是让计算机从实际的游戏结果中学习。你将生成一百万局双方都使用随机移动的游戏。你将记录每局游戏的中间步骤和结果。计算机将使用游戏结果数据来设计最佳策略。

在每一步，计算机都会查看所有与当前游戏棋盘具有相同游戏历史的游戏。它计算每个可能的下一步的平均结果，并选择最有可能带来有利结果的那一步。

### 创建模拟游戏数据集

机器学习策略的第一步是生成可供学习的数据。我们将模拟两名玩家选择随机移动，并记录结果以及达到该结果所采取的步骤。尽管两名玩家的移动都是随机的，但我们会重复游戏很多次。所有这些游戏中的随机性会被大数定律所抵消。因此，结果数据将有助于计算机预测一步棋的结果。

> 在统计学中，大数定律指出，如果你多次进行相同的实验，平均结果应该接近期望值。参见 https://en.wikipedia.org/wiki/Law_of_large_numbers 上的例子。在我们的设定中，如果在大量试验中，走`A`步的平均结果优于走`B`步的平均结果，那么就应该选择`A`步而不是`B`步。

从本书资源中下载`conn_simulation.py`。我在清单 13-4 中解释了这个脚本。
