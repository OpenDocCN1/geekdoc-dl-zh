
#### 12.2.3 网格域的价值迭代图形用户界面

网格域（`GridDomain`）是一种状态可以映射到 `(x,y)` 位置，动作可以映射到上、下、左、右的域。它们很特殊，因为有 `viGUI()` 方法可以与它们交互。这要求定义以下值/方法：

- `self.x_dim` 和 `self.y_dim` 定义网格的尺寸（因此状态是 `(x,y)`，其中 `0 ≤ x < self.x_dim` 且 `0 ≤ y < self.y_dim`）。
- `self.state2pos(state)` 给出状态的 `(x,y)` 位置。默认情况下，状态就是 `(x,y)` 位置。
- `self.state2goal(state)` 给出状态中目标的 `(x,y)` 位置。默认是 `None`。
- `self.pos2state(pos)`，其中 `pos` 是一个 `(x,y)` 对，给出显示在 `(x,y)` 位置的状态。当状态包含比 `(x,y)` 对更多的信息时，额外信息取自 `self.state`。
- `self.offsets[a]` 定义显示动作 `a` 的位置，作为显示 Q 值时动作 `a` 的 `(x,y)` 偏移量。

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
```

```python
def show_vals(self,event):
    self.ax.cla() # 清除坐标轴
    array = [[self.V[self.pos2state((x,y))] for x in range(self.x_dim)]
                for y in range(self.y_dim)]
    self.ax.pcolormesh([x-0.5 for x in range(self.x_dim+1)],
                        [y-0.5 for y in range(self.y_dim+1)],
                        array, edgecolors='black',cmap='summer')
        # 关于 cmap 参见
        # https://matplotlib.org/stable/tutorials/colors/colormaps.html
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

练习 12.1 先计算 `q` 再计算 `v` 可能看起来浪费空间，因为我们不需要存储 `q` 来计算值函数或策略。修改算法，使其在每次迭代中遍历一次状态和动作，并且只存储值函数和策略。请注意，为了获得与之前相同的结果，你需要确保在计算中使用 `v` 的先前值而非当前值。使用 `v` 的当前值会损害算法还是使其更好（在趋近真实值函数方面）？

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
from agents import Agent, Environment
from utilities import select_from_dist, argmaxe, argmaxd, flip

class RL_env(Environment):
    def __init__(self, name, actions, state):
        """根据给定的名称、动作列表和初始状态创建一个环境"""
        self.name = name     # 智能体扮演的角色
        self.actions = actions # 所有动作的列表
        self.state = state     # 初始状态
        self.reward = None     # 上一次获得的奖励

    # 必须实现 do(action)->(reward,state)
```

#### 13.1.2 智能体

```python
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
```
