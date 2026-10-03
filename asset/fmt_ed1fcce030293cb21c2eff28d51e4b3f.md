
- `player`：它是一个在`{-1, +1}`范围内的整数值，其中`+1`是黑方玩家（定义为常量`boardgame2.BLACK`），`-1`是白方玩家（定义为常量`boardgame2.WHITE`）。这里我们将两个玩家分别赋值为`+1`和`-1`，以便更容易地反转棋盘。

- `board`：它是一个`np.array`对象，其元素是`{-1, 0, +1}`范围内的整数值。`0`表示该位置为空，`+1`和`-1`表示该位置有对应玩家的棋子。

- `winner`：它要么是`{-1, 0, +1}`范围内的一个整数值，要么是`None`。对于胜者已定的游戏，`winner`是`{-1, 0, +1}`中的一个值，其中`-1`表示白方玩家获胜，`0`表示游戏平局，`+1`表示黑方玩家获胜。如果游戏的胜者尚未确定，则`winner`为`None`。

- `location`：它是一个形状为`(2,)`的`np.array`对象。它是棋盘上交叉点的索引。

- `valid`：它是一个`np.array`对象，其元素是`{0, 1}`范围内的整数值。`0`表示玩家不能在该位置放置棋子，而`1`表示玩家可以放置棋子。

基于上述概念，`boardgame2`将状态和动作定义如下：

状态：定义为一个由棋盘`board`和下一个玩家`player`组成的元组。

动作：它是一个类似`location`的位置。然而，它也可以是常量`env.PASS`或常量`env.RESIGN`，其中`env.PASS`表示玩家想跳过这一步，`env.RESIGN`表示玩家想认输。

现在我们已经确定了状态空间和动作空间。我们可以实现环境类了。`boardgame2`使用类`BoardGameEnv`作为所有环境类的基类。

代码14.1实现了该类的构造函数。构造函数的参数包括：

参数`board_shape`用于控制棋盘的形状。它的类型是`int`或`tuple[int, int]`。如果其类型是`int`，则棋盘是一个边长为`board_shape`的正方形棋盘；如果其类型是`tuple[int, int]`，则棋盘是一个宽度为`board_shape[0]`、高度为`board_shape[1]`的矩形棋盘。

参数`illegal_action_model`用于控制当输入非法动作时环境将如何反应。它的类型是`str`。默认值`'resign'`表示输入非法动作等同于认输。

参数`render_characters`用于控制可视化。它是一个长度为`3`的字符串。这三个字符分别代表空闲空间、黑方玩家和白方玩家的字符。

参数`allow_pass`用于控制是否允许玩家跳过一步。它的类型是`bool`。默认值`True`表示允许跳过。

构造函数还定义了观察空间和动作空间。观察空间是`spaces.Tuple`类型，包含两个组件。第一个组件是棋盘状况，第二个组件是当前要行动的玩家。对于某些棋盘游戏（如井字棋），这样的观察可以完全确定状态。动作空间是`spaces.Box`类型，具有两个维度。动作是二维棋盘中的坐标。

## 代码 14.1 类 `BoardGameEnv` 的构造函数。

https://github.com/ZhiqingXiao/boardgame2/blob/master/boardgame2/env.py

```python
def __init__(self, board_shape: int | tuple[int, int],
    illegal_action_mode: str='resign',
    render_characters: str='+ox', allow_pass: bool=True):
    self.allow_pass = allow_pass

    if illegal_action_mode == 'resign':
        self.illegal_equivalent_action = self.RESIGN
    elif illegal_action_mode == 'pass':
        self.illegal_equivalent_action = self.PASS
    else:
        raise ValueError()

    self.render_characters = {player : render_characters[player] for player
                              in [EMPTY, BLACK, WHITE]}

    if isinstance(board_shape, int):
        board_shape = (board_shape, board_shape)
    self.board = np.zeros(board_shape)

    observation_spaces = [
        spaces.Box(low=-1, high=1, shape=board_shape, dtype=np.int8),
        spaces.Box(low=-1, high=1, shape=(), dtype=np.int8)]
    self.observation_space = spaces.Tuple(observation_spaces)
    self.action_space = spaces.Box(low=-np.ones((2,)),
        high=np.array(board_shape)-1, dtype=np.int8)
```

`boardgame2`还需要提供环境动态的API，以便需要环境动态的算法能够工作。回顾那些MCTS算法，算法需要知道状态$s$是否是终止状态。此外，算法需要知道如果游戏终止，谁是赢家；如果游戏未终止，动作空间$\mathcal{A}(s)$是什么，以及每个动作$a \in \mathcal{A}(s)$之后的下一个状态是什么。表14.1列出了获取这些信息的API。

## 表 14.6 环境动态的 API。

| 成员函数 | 描述 | 参数 | 返回值 |
| :--- | :--- | :--- | :--- |
| `get_winner()` | 判断一个状态是否是终止状态，如果是终止状态，谁是赢家。 | `state`（但不使用当前玩家的信息） | `winner`（可以是`None`） |
| `get_valid()` | 获取一个状态的所有可能动作。 | `state` | 显示有效动作的棋盘`valid` |
| `next_step()` | 获取一个状态-动作对之后的下一个状态。 | 状态-动作对 | 下一个状态、奖励、是否终止以及信息（一个字典） |

接下来，我们考虑这些API的实现。

代码14.2提供了与判断动作是否有效相关的函数。这些函数包括：

- `is_valid(state, action) -> bool`：给定一个状态$s$和一个动作$a$，检查动作$a$是否属于$\mathcal{A}(s)$。对于包括井字棋在内的大多数棋盘游戏，我们只需要检查索引是否在特定范围内以及位置是否为空。前者检查由辅助函数`boardgame2.is_index(board, action)`实现。

- `has_valid(state) -> bool`：给定一个状态$s$，检查$\mathcal{A}(s)$是否为空。

- `get_valid(state)`：给定一个状态$s$，获取$\mathcal{A}(s)$。返回值`valid`的类型是`np.array`，其元素表示位置是否是有效动作。

函数`has_valid()`和函数`get_valid()`通过重复调用函数`is_valid()`来实现。

## 代码 14.2 类 `BoardGameEnv` 中的成员函数 `is_valid()`、`has_valid()` 和 `get_valid()`。

https://github.com/ZhiqingXiao/boardgame2/blob/master/boardgame2/env.py

```python
def is_valid(self, state, action) -> bool:
    board, _ = state
    if not is_index(board, action):
        return False
    x, y = action
    return board[x, y] == EMPTY

def get_valid(self, state):
    board, _ = state
    valid = np.zeros_like(board, dtype=np.int8)
    for x in range(board.shape[0]):
        for y in range(board.shape[1]):
            valid[x, y] = self.is_valid(state, np.array([x, y]))
    return valid

def has_valid(self, state) -> bool:
    board = state[0]
    for x in range(board.shape[0]):
        for y in range(board.shape[1]):
            if self.is_valid(state, np.array([x, y])):
                return True
    return False
```

代码14.3实现了函数`get_winner()`，用于判断游戏是否结束。用于k-in-a-row游戏（如井字棋）的类`KInARowEnv`重写了基类`BoardGameEnv`的函数。对于k-in-a-row游戏，它检查是否有多个棋子在同一条线上。`get_winner()`的参数是观察状态。它包含棋盘和玩家两个组件，但此函数只使用第一个组件。返回值`winner`可以是`None`或一个整数值。如前所述，如果游戏结束，它是一个表示谁赢得游戏的整数值。

## 代码 14.3 类 `KInARowEnv` 中的成员函数 `get_winner()`。

https://github.com/ZhiqingXiao/boardgame2/blob/master/boardgame2/kinarow.py

```python
def get_winner(self, state):
    board, _ = state
    for player in [BLACK, WHITE]:
        for x in range(board.shape[0]):
            for y in range(board.shape[1]):
                for dx, dy in [(1, -1), (1, 0), (1, 1), (0, 1)]:
                    # 8 directions here
                    xx, yy = x, y
                    for count in itertools.count():
                        if not is_index(board, (xx, yy)) or \
                                board[xx, yy] != player:
                            break
```

## 代码 14.4 类 `BoardGameEnv` 中的成员函数 `next_step()` 和 `get_next_state()`。

https://github.com/ZhiqingXiao/boardgame2/blob/master/boardgame2/env.py

```python
def get_next_state(self, state, action):
    board, player = state
    x, y = action
    if self.is_valid(state, action):
        board = copy.deepcopy(board)
        board[x, y] = player
    return board, -player

def next_step(self, state, action):
    if not self.is_valid(state, action):
        action = self.illegal_equivalent_action
    if np.array_equal(action, self.RESIGN):
        return state, -state[1], True, {}
    while True:
        state = self.get_next_state(state, action)
        winner = self.get_winner(state)
        if winner is not None:
            return state, winner, True, {}
        if self.has_valid(state):
            break
        action = self.PASS
    return state, 0., False, {}
```

代码14.4实现了函数`next_step()`以获取下一个状态，以及其辅助函数`get_next_state()`。函数`get_next_state()`返回当前玩家落子后的状态。如果动作不对应棋盘上的有效位置，它将引发错误。函数`next_step()`相应地进行了封装。它的参数仍然是状态和动作，但其返回值是下一个观察值`next_state`、奖励`reward`、终止指示符`terminated`以及关于有效动作的额外信息`info`。这会调用`next_step()`来获取对手的下一个状态。如果对手没有任何有效动作，对手必须使用动作`PASS`，并进一步进入下一步。

为了通过Gym API访问环境类，代码14.5重写了函数`reset()`、函数`step()`和函数`render()`。函数`reset()`初始化一个空棋盘，并决定先手玩家。函数`step()`调用环境动态函数`next_step()`。函数`render()`有一个参数`mode`，可以是`'ansi'`或`'human'`。当模式为`'ansi'`时，函数返回一个字符串；当模式为`'human'`时，字符串被打印到标准输出。可能的参数值存储在成员`metadata`中。将棋盘格式化为字符串的核心逻辑在函数`boardgame2.strfboard()`中实现。

## 代码 14.5 类 `BoardGameEnv` 中的成员函数 `reset()`、`step()` 和 `render()`。

https://github.com/ZhiqingXiao/boardgame2/blob/master/boardgame2/env.py

```python
def reset(self, *, seed=None, options=None):
    super().reset(seed=seed)
    self.board = np.zeros_like(self.board, dtype=np.int8)
    self.player = BLACK
    return self.board, self.player

def step(self, action):
    state = (self.board, self.player)
    next_state, reward, terminated, info = self.next_step(state, action)
    self.board, self.player = next_state
    return next_state, reward, terminated, truncated, info

metadata = {"render_modes": ["ansi", "human"]}

def render(self):
    mode = self.render_mode
    outfile = StringIO() if mode == 'ansi' else sys.stdout
    s = strfboard(self.board, self.render_characters)
    outfile.write(s)
    if mode != 'human':
        return outfile
```

现在我们已经了解了井字棋在`boardgame2`包中是如何实现的。`boardgame2`还实现了其他棋盘游戏，例如黑白棋。所有完整实现都可以在GitHub仓库中找到。

### 14.3.2 穷举搜索

本节使用穷举搜索来解决井字棋任务。井字棋任务的规模很小，因此穷举搜索是可行的。
