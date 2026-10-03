
# 定义玩家在一次移动中可以取走的最大硬币数

```
self.num_coins = 15
```

```
self.max_coins = 4
```

现在有一些特定的事情需要定义，如以下代码所示。定义可能的移动。

```
def possible_moves(self):
    return [str(a) for a in range(1, self.max_coins + 1)]
```

定义硬币的移除。

```
def make_move(self, move):
    self.num_coins -= int(move)
```

定义谁取走了最后一枚硬币。

```
def win_game(self):
    return self.num_coins <= 0
```

定义何时停止游戏，即当有人获胜时。

```
def is_over(self):
    return self.win()
```

定义如何计算分数。

```
def score(self):
    return 100 if self.win_game() else 0
```

定义堆中剩余的硬币数量。

```
def show(self):
    print(self.num_coins, 'coins left in the pile')
```

```
if __name__ == "__main__":
    tt = TT()
    LastCoin_game.ttentry = lambda self: self.num_coins
```

使用以下代码块解决游戏：

```
r, d, m = id_solve(LastCoin_game,
    range(2, 20), win_score=100, tt=tt)
print(r, d, m)
```

决定谁将开始游戏。

```
game = LastCoin_game([AI_Player(tt), Human_Player()])
game.play()
```

你可以找到以下输出以及这个游戏的简单玩法：

```
d:2, a:0, m:1
d:3, a:0, m:1
d:4, a:0, m:1
d:5, a:0, m:1
d:6, a:100, m:4
1 6 4
15 coins left in the pile
Move #1: player 1 plays 4 :
11 coins left in the pile
Player 2 what do you play ? 2
Move #2: player 2 plays 2 :
9 coins left in the pile
Move #3: player 1 plays 3 :
6 coins left in the pile
Player 2 what do you play ? 1
Move #4: player 2 plays 1 :
5 coins left in the pile
Move #5: player 1 plays 4 :
1 coins left in the pile
Player 2 what do you play ? 1
Move #6: player 2 plays 1 :
0 coins left in the pile
```

# 一个玩井字棋的机器人

井字棋非常熟悉，也是最受欢迎的游戏之一。让我们使用 Python 中的 **easyAI** 库来创建这个游戏。以下代码是这个游戏的 Python 代码：

如图所示导入包：

```
from easyAI import TwoPlayersGame, AI_Player, Negamax
from easyAI.Player import Human_Player
```

从 **TwoPlayerGame** 类继承类以处理游戏的所有操作：

```
class TicTacToe_game(TwoPlayersGame):
    def __init__(self, players):
```

现在，定义玩家和将要开始游戏的玩家：

```
self.players = players
self.nplayer = 1
```

定义棋盘类型：

```
self.board = [0] * 9
```

现在需要定义以下一些确定的内容：

定义可能的移动。

```
def possible_moves(self):
    return [x + 1 for x, y in enumerate(self.board) if y == 0]
```

定义玩家的移动：

```
def make_move(self, move):
    self.board[int(move) - 1] = self.nplayer
```

为了增强 AI，定义玩家移动后的操作：

```
def umake_move(self, move):
    self.board[int(move) - 1] = 0
```

定义输掉游戏的条件，即对手三子成一线。

```
def condition_for_lose(self):
    possible_combinations = [[1,2,3], [4,5,6], [7,8,9],
        [1,4,7], [2,5,8], [3,6,9], [1,5,9], [3,5,7]]
    return any([all([(self.board[z-1] == self.nopponent)
        for z in combination]) for combination in
        possible_combinations])
```

定义游戏结束的检查。

```
def is_over(self):
    return (self.possible_moves() == []) or
    self.condition_for_lose()
```

显示游戏中玩家的当前位置。

```
def show(self):
    print('\n'+'\n'.join([' '.join([['.', 'O',
'X'][self.board[3*j + i]]
        for i in range(3)]) for j in range(3)]))
```

计算分数。

```
def scoring(self):
    return -100 if self.condition_for_lose() else 0
```

定义主方法以确定算法并开始游戏：

```
if __name__ == "__main__":
    algo = Negamax(7)
    TicTacToe_game([Human_Player(),
AI_Player(algo)]).play()
```

你可以看到以下输出以及这个游戏的简单玩法：

```
. . .
. . .
. . .
玩家1，你下哪里？ 1
第1步：玩家1下在1：
O . .
. . .
. . .
第2步：玩家2下在5：
O . .
. X .
. . .
玩家1，你下哪里？ 3
第3步：玩家1下在3：
O . O
. X .
. . .
第4步：玩家2下在2：
O X O
. X .
. . .
玩家1，你下哪里？ 4
第5步：玩家1下在4：
O X O
O X .
. . .
第6步：玩家2下在8：
O X O
O X .
. X .
```

# Python 与 AI – 神经网络

神经网络是并行计算设备，旨在建立大脑的计算机模型。其主要目标是开发一个比传统系统更快执行各种计算任务的系统。这些任务包括模式识别与分类、近似、优化和数据聚类。

## 什么是人工神经网络（ANN）

人工神经网络（ANN）是一种高效的计算系统，其核心主题借鉴了生物神经网络的类比。ANN 也被称为人工神经系统、并行分布式处理系统和连接主义系统。ANN 包含大量单元，这些单元以某种模式互连，以允许它们之间的通信。这些单元也称为**节点**或**神经元**，是并行运行的简单处理器。

每个神经元通过**连接链路**与其他神经元相连。每个连接链路都关联一个权重，其中包含有关输入信号的信息。这是神经元解决特定问题最有用的信息，因为**权重**通常会激发或抑制正在传输的信号。每个神经元都有其内部状态，称为**激活信号**。在组合输入信号和激活规则后产生的输出信号，可以发送到其他单元。

如果你想详细研究神经网络，可以访问以下链接：[人工神经网络](https://www.tutorialspoint.com/artificial_neural_network/index.htm)。

## 安装有用的包

要在 Python 中创建神经网络，我们可以使用一个强大的神经网络包，称为 **NeuroLab**。它是一个包含基本神经网络算法的库，具有灵活的网络配置和适用于 Python 的学习算法。你可以使用以下命令在命令提示符下安装此包：

```
pip install NeuroLab
```

如果你使用的是 Anaconda 环境，请使用以下命令安装 NeuroLab：

```
conda install -c labfabulous neurolab
```

## 构建神经网络

在本节中，让我们使用 NeuroLab 包在 Python 中构建一些神经网络。

## 基于感知器的分类器

感知器是 ANN 的构建模块。如果你想了解更多关于感知器的信息，可以访问以下链接：[artificial_neural_network](artificial_neural_network)

以下是构建简单神经网络感知器分类器的 Python 代码的逐步执行：

导入必要的包，如下所示：

```
import matplotlib.pyplot as plt
import neurolab as nl
```

输入值。请注意，这是一个监督学习的例子，因此你也必须提供目标值。

```
input = [[0, 0], [0, 1], [1, 0], [1, 1]]
target = [[0], [0], [0], [1]]
```

创建具有 2 个输入和 1 个神经元的网络：

```
net = nl.net.newp([[0, 1],[0, 1]], 1)
```

现在，训练网络。这里，我们使用 Delta 规则进行训练。

```
error_progress = net.train(input, target, epochs=100,
show=10, lr=0.1)
```

现在，可视化输出并绘制图形：

```
plt.figure()
plt.plot(error_progress)
plt.xlabel('Number of epochs')
plt.ylabel('Training error')
plt.grid()
plt.show()
```

你可以看到以下显示使用误差指标的训练进度的图形：

![](img/005cf0931d5d016c13cb097d61f0b6db_191_0.png)

## 单层神经网络

在这个例子中，我们创建一个单层神经网络，它由独立的神经元组成，作用于输入数据以产生输出。请注意，我们使用名为 `neural_simple.txt` 的文本文件作为输入。

导入有用的包，如下所示：

```
import numpy as np
import matplotlib.pyplot as plt
import neurolab as nl
```

加载数据集，如下所示：

```
input_data = np.loadtxt("/Users/admin/neural_simple.txt")
```

以下是我们将要使用的数据。请注意，在此数据中，前两列是特征，最后两列是标签。

```
array([[2. , 4. , 0. , 0. ],
       [1.5, 3.9, 0. , 0. ],
       [2.2, 4.1, 0. , 0. ],
       [1.9, 4.7, 0. , 0. ],
       [5.4, 2.2, 0. , 1. ],
       [4.3, 7.1, 0. , 1. ],
       [5.8, 4.9, 0. , 1. ],
       [6.5, 3.2, 0. , 1. ],
       [3. , 2. , 1. , 0. ],
       [2.5, 0.5, 1. , 0. ],
       [3.5, 2.1, 1. , 0. ],
       [2.9, 0.3, 1. , 0. ],
       [6.5, 8.3, 1. , 1. ],
       [3.2, 6.2, 1. , 1. ],
       [4.9, 7.8, 1. , 1. ],
       [2.1, 4.8, 1. , 1. ]])
```

现在，将这四列分为 2 个数据列和 2 个标签：

```
data = input_data[:, 0:2]
labels = input_data[:, 2:]
```

使用以下命令绘制输入数据：

```
plt.figure()
plt.scatter(data[:,0], data[:,1])
plt.xlabel('Dimension 1')
plt.ylabel('Dimension 2')
plt.title('Input data')
```

现在，为每个维度定义最小值和最大值，如下所示：

```
dim1_min, dim1_max = data[:,0].min(), data[:,0].max()
dim2_min, dim2_max = data[:,1].min(), data[:,1].max()
```

接下来，定义输出层中的神经元数量，如下所示：

```
nn_output_layer = labels.shape[1]
```

现在，定义一个单层神经网络：

```
dim1 = [dim1_min, dim1_max]
dim2 = [dim2_min, dim2_max]
neural_net = nl.net.newp([dim1, dim2], nn_output_layer)
```

使用如下的训练轮数和学习率训练神经网络：

```
error = neural_net.train(data, labels, epochs = 200,
show = 20, lr = 0.01)
```

现在，使用以下命令可视化和绘制训练进度：

```
plt.figure()
plt.plot(error)
plt.xlabel('Number of epochs')
plt.ylabel('Training error')
plt.title('Training error progress')
plt.grid()
plt.show()
```

现在，在上述分类器中使用测试数据点：

```
print('\nTest Results:')
data_test = [[1.5, 3.2], [3.6, 1.7], [3.6, 5.7],[1.6, 3.9]]
for item in data_test:
    print(item, '-->', neural_net.sim([item])[0])
```

你可以找到如下所示的测试结果：

```
[1.5, 3.2] --> [1. 0.]
[3.6, 1.7] --> [1. 0.]
[3.6, 5.7] --> [1. 1.]
[1.6, 3.9] --> [1. 0.]
```

你可以看到以下图形作为上述讨论代码的输出：

![](img/005cf0931d5d016c13cb097d61f0b6db_194_0.png)

## 多层神经网络

在本示例中，我们将创建一个多层神经网络，该网络包含多个层，用于提取训练数据中的潜在模式。这个多层神经网络将像一个回归器一样工作。我们将基于方程生成一些数据点：`y = 2x²+8`。

导入必要的包，如下所示：

```
import numpy as np
import matplotlib.pyplot as plt
import neurolab as nl
```

基于上述方程生成一些数据点：

```
min_val = -30
max_val = 30
num_points = 160
x = np.linspace(min_val, max_val, num_points)
y = 2 * np.square(x) + 8
y /= np.linalg.norm(y)
```

现在，按照以下方式重塑此数据集：

```
data = x.reshape(num_points, 1)
labels = y.reshape(num_points, 1)
```

使用以下命令可视化并绘制输入数据集：

```
plt.figure()
plt.scatter(data, labels)
plt.xlabel('Dimension 1')
plt.ylabel('Dimension 2')
plt.title('Data-points')
```

现在，使用 **neurolab** 构建具有两个隐藏层的神经网络，其中第一个隐藏层有**十**个神经元，第二个隐藏层有**六**个神经元，输出层有**一**个神经元。

```
neural_net = nl.net.newff([[min_val, max_val]], [10, 6, 1])
```

现在使用梯度训练算法：

```
neural_net.trainf = nl.train.train_gd
```

现在以学习上述生成的数据为目标训练网络：

```
error = neural_net.train(data, labels, epochs = 1000, show = 100, goal = 0.01)
```

现在，在训练数据点上运行神经网络：

```
output = neural_net.sim(data)
y_pred = output.reshape(num_points)
```

现在进行绘图和可视化任务：
