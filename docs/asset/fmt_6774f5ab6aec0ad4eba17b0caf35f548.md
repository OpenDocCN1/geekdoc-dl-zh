
为了使用 Gym API 访问环境类，代码 14.5 重写了函数 `reset()`、函数 `step()` 和函数 `render()`。函数 `reset()` 初始化一个空棋盘，并确定先手的玩家。函数 `step()` 调用环境动态函数 `next_step()`。函数 `render()` 有一个参数 `mode`，可以是 `'ansi'` 或 `'human'`。当 `mode` 是 `'ansi'` 时，函数返回一个字符串；当 `mode` 是 `'human'` 时，字符串被打印到标准输出。可能的参数值存储在成员 `metadata` 中。将棋盘格式化为字符串的核心逻辑在函数 `boardgame2.strfboard()` 中实现。

### 代码 14.5 类 `BoardGameEnv` 中的成员函数 `reset()`、`step()` 和 `render()`

https://github.com/ZhiqingXiao/boardgame2/blob/master/boardgame2/env.py

```python
1 def reset(self, *, seed=None, options=None):
2     super().reset(seed=seed)
3     self.board = np.zeros_like(self.board, dtype=np.int8)
4     self.player = BLACK
5     return self.board, self.player
6
7 def step(self, action):
8     state = (self.board, self.player)
9     next_state, reward, terminated, info = self.next_step(state, action)
10    self.board, self.player = next_state
11    return next_state, reward, terminated, truncated, info
12
13 metadata = {"render_modes": ["ansi", "human"]}
14
15 def render(self):
16     mode = self.render_mode
17     outfile = StringIO() if mode == 'ansi' else sys.stdout
18     s = strfboard(self.board, self.render_characters)
19     outfile.write(s)
20     if mode != 'human':
21         return outfile
```

现在我们已经知道井字棋在 `boardgame2` 包中是如何实现的。`boardgame2` 还实现了其他棋盘游戏，例如黑白棋。所有完整实现都可以在 GitHub 仓库中找到。

成员 `search()` 递归地进行树搜索。成员 `search()` 有一个参数 `state`，表示要搜索的状态。它首先判断该状态是否已被搜索过。如果已被搜索过，结果将存储在 `self.winner` 中，因此我们可以直接使用结果而无需进一步搜索。如果该状态尚未被搜索，我们可以先检查它是否为终端状态。如果该状态是终端状态，则将获胜者信息保存到 `self.winner`。如果该状态不是终端状态，我们需要找出所有可用的有效动作，获取它们的下一个状态，并递归地进行搜索。在获得这些递归搜索的结果后，它会结合搜索结果来确定该状态的获胜者和动作，并分别将它们保存在 `self.winner` 和 `self.policy` 中。

## 代码 14.6 穷举搜索智能体

`TicTacToe-v0_ExhaustiveSearch.ipynb`

```
class ExhaustiveSearchAgent:
    def __init__(self, env):
        self.env = env
        self.learn()

    def learn(self):
        self.winner = {}  # str(state) -> player
        self.policy = {}  # str(state) -> action
        init_state = np.zeros_like(env.board, dtype=np.int8), BLACK
        self.search(init_state)

    def search(self, state):  # Tree Search: recursive implementation
        s = str(state)
        if s not in self.winner:  # the node has not been calculated
            self.winner[s] = self.env.get_winner(state)
            if self.winner[s] is None:  # do not have immediate winner
                # try all next valid actions
                valid = self.env.get_valid(state)
                winner_actions = {}
                for x in range(valid.shape[0]):
                    for y in range(valid.shape[1]):
                        if valid[x, y]:
                            action = np.array([x, y])
                            next_state = self.env.get_next_state(state, action)
                            winner = self.search(next_state)
                            winner_actions[winner] = action

                # choose the best action
                _, player = state
                for winner in [player, EMPTY, -player]:
                    if winner in winner_actions:
                        action = winner_actions[winner]
                        self.policy[s] = action
                        self.winner[s] = winner
                        break
        return self.winner[s]

    def reset(self, mode=None):
        pass

    def step(self, observation, reward, terminated):
        s = str(observation)
        action = self.policy[s]
        return action

    def close(self):
        pass
```

```
agent = ExhaustiveSearchAgent(env=env)
```

代码 14.7 实现了自我对弈。它与代码 1.3 类似。其显示部分打印棋盘。其返回值是获胜者和已用步数。

## 代码 14.7 自我对弈

`TicTacToe-v0_ExhaustiveSearch.ipynb`

```
def play_boardgame2_episode(env, agent, mode=None, verbose=False):
    observation, _ = env.reset()
    winner = 0
    terminated, truncated = False, False
    agent.reset(mode=mode)
    elapsed_steps = 0
    while True:
        if verbose:
            board, player = observation
            print(boardgame2.strfboard(board))
        action = agent.step(observation, winner, terminated)
        if verbose:
            logging.info('step %d: player %d, action %s', elapsed_steps,
                        player, action)
        observation, winner, terminated, truncated, _ = env.step(action)
        if terminated or truncated:
            if verbose:
                board, _ = observation
                print(boardgame2.strfboard(board))
            break
        elapsed_steps += 1
    agent.close()
    return winner, elapsed_steps

winner, elapsed_steps = play_boardgame2_episode(env, agent, mode='test',
                                                verbose=True)
logging.info('test episode: winner = %d, steps = %d', winner, elapsed_steps)
```

### 14.3.3 启发式搜索

本节使用 AlphaZero 算法来解决井字棋任务。

代码 14.8 实现了经验回放器。每条经验包含四个组成部分。前两个组成部分 `player` 和 `board` 共同存储状态；第三个组成部分 `prob` 存储策略，最后一个组成部分 `winner` 存储奖励。

## 代码 14.8 AlphaZero 智能体的回放缓冲区

`TicTacToe-v0_AlphaZero_tf.ipynb`

```
class AlphaZeroReplayer:
    def __init__(self):
        self.fields = ['player', 'board', 'prob', 'winner']
        self.memory = pd.DataFrame(columns=self.fields)

    def store(self, df):
        self.memory = pd.concat([self.memory, df[self.fields]],
                                ignore_index=True)

    def sample(self, size):
        indices = np.random.choice(self.memory.shape[0], size=size)
        return (np.stack(self.memory.loc[indices, field]) for field in
                self.fields)
```

由于动态模型是已知的，我们只需要预测网络。代码 14.9 和 14.10 实现了预测网络。网络结构从图 14.8 简化而来。公共部分有 1 个卷积层和 2 个 ResNet 层。概率部分有 2 个卷积层。价值部分也有一个额外的卷积层和一个全连接层。

## 代码 14.9 AlphaZero 智能体的网络（TensorFlow 版本）

`TicTacToe-v0_AlphaZero_tf.ipynb`

```
class AlphaZeroNet(keras.Model):
    def __init__(self, input_shape, regularizer=regularizers.l2(1e-4)):
        super().__init__()

        # common net
        self.input_net = keras.Sequential([
            layers.Reshape(input_shape + (1,)),
            layers.Conv2D(256, kernel_size=3, padding='same',
                         kernel_regularizer=regularizer, bias_regularizer=regularizer),
            layers.BatchNormalization(), layers.ReLU()])
        self.residual_nets = [keras.Sequential([
            layers.Conv2D(256, kernel_size=3, padding='same',
                         kernel_regularizer=regularizer, bias_regularizer=regularizer),
            layers.BatchNormalization()]) for _ in range(2)]

        # probability net
        self.prob_net = keras.Sequential([
            layers.Conv2D(256, kernel_size=3, padding='same',
                         kernel_regularizer=regularizer, bias_regularizer=regularizer),
            layers.BatchNormalization(), layers.ReLU(),
            layers.Conv2D(1, kernel_size=3, padding='same',
                         kernel_regularizer=regularizer, bias_regularizer=regularizer),
            layers.Flatten(), layers.Softmax(),
            layers.Reshape(input_shape)])

        # value net
        self.value_net = keras.Sequential([
            layers.Conv2D(1, kernel_size=3, padding='same',
                         kernel_regularizer=regularizer, bias_regularizer=regularizer),
            layers.BatchNormalization(), layers.ReLU(),
            layers.Flatten(),
            layers.Dense(1, activation=nn.tanh,
                        kernel_regularizer=regularizer, bias_regularizer=regularizer)
        ])

    def call(self, board_tensor):
        # common net
        x = self.input_net(board_tensor)
        for i_net, residual_net in enumerate(self.residual_nets):
            y = residual_net(x)
            if i_net == len(self.residual_nets) - 1:
                y = y + x
            x = nn.relu(y)
        common_feature_tensor = x

        # probability net
        prob_tensor = self.prob_net(common_feature_tensor)

        # value net
        v_tensor = self.value_net(common_feature_tensor)

        return prob_tensor, v_tensor
```

## 代码 14.10 AlphaZero 智能体的网络（PyTorch 版本）

`TicTacToe-v0_AlphaZero_torch.ipynb`
