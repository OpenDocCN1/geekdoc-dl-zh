
# 13.6 带特征的强化学习

## 13.6.1 特征函数

以下代码定义了怪物游戏环境中使用的特征函数。这些函数将状态-动作对转换为特征值列表，供线性函数近似器使用。

```python
def monster_features(state, action):
    """返回状态-动作对的特征值列表
    """
    assert action in Monster_game_env.actions, f"Monster game, unknown action: {action}"
    (x, y, d, p) = state
    # f1: 将会遇到怪物
    f1 = monster_ahead(x, y, action)
    # f2: 将会撞墙
    f2 = wall_ahead(x, y, action)
    # f3: 动作朝向奖品
    f3 = towards_prize(x, y, action, p)
    # f4: 受损且动作朝向维修站
    f4 = towards_repair(x, y, action) if d else 0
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
    features = [1, f1, f2, f3, f4, f5, f6, f7, f8, f9]
    # 接下来的20个特征对应5个奖品位置
    # 和所有方向的外部4个距离
    for pr in Monster_game_env.prize_locs + [None]:
        if p == pr:
            features += [x, 4 - x, y, 4 - y]
        else:
            features += [0, 0, 0, 0]
    # fp04 奖品位于(0,4)时的y值特征
    # 这考虑到了奖品右侧的墙壁
    if p == (0, 4):
        if x == 0:
            fp04 = y
        elif y < 3:
            fp04 = y
        else:
            fp04 = 4 - y
    else:
        fp04 = 0
    features.append(fp04)
    return features


def monster_ahead(x, y, action):
    """如果从(x,y)执行动作预期到达的位置可能包含怪物，则返回1。
    """
    if action == "right" and (x + 1, y) in Monster_game_env.monster_locs:
        return 1
    elif action == "left" and (x - 1, y) in Monster_game_env.monster_locs:
        return 1
    elif action == "up" and (x, y + 1) in Monster_game_env.monster_locs:
        return 1
    elif action == "down" and (x, y - 1) in Monster_game_env.monster_locs:
        return 1
    else:
        return 0


def wall_ahead(x, y, action):
    """如果从(x,y)朝动作方向有墙，则返回1。
    由于内部墙壁的存在，此函数较复杂。
    """
    if action == "right" and (x == Monster_game_env.x_dim - 1 or (x, y) in
                              Monster_game_env.vwalls):
        return 1
    elif action == "left" and (x == 0 or (x - 1, y) in Monster_game_env.vwalls):
        return 1
    elif action == "up" and y == Monster_game_env.y_dim - 1:
        return 1
    elif action == "down" and y == 0:
        return 1
    else:
        return 0


def towards_prize(x, y, action, p):
    """动作从(x,y)朝向奖品的方向"""
    if p is None:
        return 0
    elif p == (0, 4):  # 考虑左上角奖品附近的墙壁
        if action == "left" and (x > 1 or x == 1 and y < 3):
            return 1
        elif action == "down" and (x > 0 and y > 2):
            return 1
        elif action == "up" and (x == 0 or y < 2):
            return 1
        else:
            return 0
    else:
        px, py = p
        if p == (4, 4) and x == 0:
            if (action == "right" and y < 3) or (action == "down" and y > 2) or (action == "up" and y < 2):
                return 1
            else:
                return 0
        if (action == "up" and y < py) or (action == "down" and py < y):
            return 1
        elif (action == "left" and px < x) or (action == "right" and x < px):
            return 1
        else:
            return 0


def towards_repair(x, y, action):
    """如果动作朝向维修站，则返回1。
    """
    if action == "up" and (x > 0 and y < 4 or x == 0 and y < 2):
        return 1
    elif action == "left" and x > 1:
        return 1
    elif action == "right" and x == 0 and y < 3:
        return 1
    elif action == "down" and x == 0 and y > 2:
        return 1
    else:
        return 0
```

以下使用了更简单的特征集。特别是，它只考虑了动作是否最可能导致遇到怪物或撞墙，以及动作是否朝向当前奖品。

```python
def simp_features(state, action):
    """返回状态-动作对的特征值列表
    """
    assert action in Monster_game_env.actions
    (x, y, d, p) = state
    # f1: 将会遇到怪物
    f1 = monster_ahead(x, y, action)
    # f2: 将会撞墙
    f2 = wall_ahead(x, y, action)
    # f3: 动作朝向奖品
    f3 = towards_prize(x, y, action, p)
    return [1, f1, f2, f3]
```

## 13.6.2 基于特征的强化学习器

该学习器学习Q值的线性函数近似。它需要一个函数 `get_features`，该函数给定一个状态和一个动作，返回所有特征值的列表。每个环境都需要提供这个函数。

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
        get_features是一个函数 get_features(state, action) -> 特征值列表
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

### 练习 13.3

如果每一步只进行一次更新，算法可以变得更简单并使用更少的空间。解释如何实现。这是否使其更高效？对于这里实现的游戏，每步进行多次更新是否值得？

### 练习 13.4

有可能通过用单个字典替换 `Q`、`R`、`T`、访问次数、结果状态来实现基于模型的强化学习器，该字典给定一个状态和动作，返回一个对应于这些数据结构的元组。这是否使算法更容易理解？这是否使算法更高效？

### 练习 13.5

如果状态和动作被映射为整数，字典或许可以更高效地实现为数组。代码需要如何改变？为怪物游戏实现这一点。它是否更高效？

### 练习 13.6

在 `select_action` 的更新中，`random_choice` 使得所有状态-动作对被选中的机会相同。按访问次数比例选择状态-动作对是否比当前实现的效果更好？为你的答案提供证据。

```python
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
                                            {a: self.q(next_state, a)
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
```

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
# Simulate(pa3, party).start().go(300).plot()
pa4 = SARSA_LFA_learner(party.name, party.actions, 0.9,
                        rlGameFeature.party_features4)
# Simulate(pa4, party).start().go(300).plot()

mon_env = Monster_game_env()
fa1 = SARSA_LFA_learner(mon_env.name, mon_env.actions, 0.9,
                        rlGameFeature.monster_features)
# Simulate(fa1, mon_env).start().go(100000).plot()
fas1 = SARSA_LFA_learner(mon_env.name, mon_env.actions, 0.9,
                         rlGameFeature.simp_features, method="LFA (simp features)")
# Simulate(fas1, mon_env).start().go(100000).plot()
# rlGUI(mon_env, SARSA_LFA_learner(mon_env.name, mon_env.actions, 0.9,
#     rlGameFeature.monster_features))

from rlQLearner import test_RL

if __name__ == "__main__":
    test_RL(SARSA_LFA_learner, es_kwargs={'epsilon': 1})  # 随机探索
```

### 练习 13.8

步长如何影响性能？尝试不同的步长（例如，0.1, 0.001，以及中间的其他值）。解释你观察到的行为。哪个步长在此示例中效果最好。解释你基于何种证据做出此预测。

### 练习 13.9

增加额外特征是否总是有益？是否有时有益？其效果是否取决于步长？请为你的主张提供证据。

### 练习 13.10

对于以下每种情况，请先预测，然后绘图，最后解释你观察到的行为：
