
`env = Env_from_ProblemDomain(MDPtiny())`

```
# env = Env_from_ProblemDomain(Monster_game())
# env = Monster_game_env()
# gui = rlGUI(env, Q_learner("Q", env.actions, 0.9)); gui.go()
# gui = rlGUI(env, SARSA("Q", env.actions, 0.9)); gui.go()
# gui = rlGUI(env, SARSA("Q", env.actions, 0.9, alpha_fun=lambda
          k: 10 / (9 + k))); gui.go()
# gui = rlGUI(env, SARSA("SARSA-UCB", env.actions, 0.9,
          exploration_strategy=ucb, es_kwargs={'c': 0.1})); gui.go()
# gui = rlGUI(env, StochasticPIAgent("Q", env.actions, 0.9,
          alpha_fun=lambda k: 10 / (9 + k))); gui.go()
```

## 第 14 章

## 多智能体系统

### 14.1 极小极大（Minimax）

这里我们考虑两人零和博弈。在此类博弈中，一名玩家获胜当且仅当另一名玩家失败。这可以建模为：存在一个单一的效用值，其中一个智能体（最大化智能体）试图最大化它，而另一个智能体（最小化智能体）试图最小化它。

#### 14.1.1 创建两人博弈

```python
from display import Displayable

class Node(Displayable):
    """搜索树中的一个节点。它具有以下属性：
    name，一个字符串
    isMax，若为 True 则是最大化节点，否则是最小化节点
    children，子节点列表
    value，如果是叶节点，则为其评估值。
    """
    def __init__(self, name, isMax, value, children):
        self.name = name
        self.isMax = isMax
        self.value = value
        self.allchildren = children

    def isLeaf(self):
        """如果这是一个叶节点，则返回 true"""
        return self.allchildren is None

    def children(self):
        """返回所有子节点的列表。"""
        return self.allchildren

    def evaluate(self):
        """如果是叶节点，则返回该节点的评估值"""
        return self.value
```

以下展示了书中图 11.5 的搜索树。注意这里的 `888` 被用作一个值，但从未出现在追踪过程中。

```python
fig10_5 = Node("a", True, None, [
    Node("b", False, None, [
        Node("d", True, None, [
            Node("h", False, None, [
                Node("h1", True, 7, None),
                Node("h2", True, 9, None)]),
            Node("i", False, None, [
                Node("i1", True, 6, None),
                Node("i2", True, 888, None)])]),
        Node("e", True, None, [
            Node("j", False, None, [
                Node("j1", True, 11, None),
                Node("j2", True, 12, None)]),
            Node("k", False, None, [
                Node("k1", True, 888, None),
                Node("k2", True, 888, None)])])]),
    Node("c", False, None, [
        Node("f", True, None, [
            Node("l", False, None, [
                Node("l1", True, 5, None),
                Node("l2", True, 888, None)]),
            Node("m", False, None, [
                Node("m1", True, 4, None),
                Node("m2", True, 888, None)])]),
        Node("g", True, None, [
            Node("n", False, None, [
                Node("n1", True, 888, None),
                Node("n2", True, 888, None)]),
            Node("o", False, None, [
                Node("o1", True, 888, None),
                Node("o2", True, 888, None)])])])
```

以下是一个“幻和”（magic-sum）博弈的表示。玩家轮流从 `[1,9]` 的范围内选择一个数字，最先集齐三个和为 `15` 的数字的玩家获胜。注意，这是井字棋（tic-tac-toe 或 naughts and crosses）的一个语法变体。要理解这一点，请考虑一个幻方（图 14.1）上的数字；和为 `15` 的三个数字正好对应于获胜位置。

| 6 | 1 | 8 |
|---|---|---|
| 7 | 5 | 3 |
| 2 | 9 | 4 |

##### 图 14.1：幻方

在幻方上进行的井字棋游戏。

请注意，我们并未移除对称性。（对称性是什么？井字棋的对称性如何在此处体现？）

```python
# masProblem.py -- (续)
class Magic_sum(Node):
    def __init__(self, xmove=True, last_move=None,
                 available=[1,2,3,4,5,6,7,8,9], x=[], o=[]):
        """这是在幻方和游戏中搜索的一个节点。
        如果下一步轮到 X 走，则 xmove 为 True。
        last_move 是上一步选择的数字
        available 是可供选择的数字列表
        x 是 X 已经选择的数字列表
        o 是 O 已经选择的数字列表
        """
        self.isMax = self.xmove = xmove
        self.last_move = last_move
        self.available = available
        self.x = x
        self.o = o
        self.allchildren = None # 按需计算
        lm = str(last_move)
        self.name = "start" if not last_move else "o="+lm if xmove else "x="+lm

    def children(self):
        if self.allchildren is None:
            if self.xmove:
                self.allchildren = [
                    Magic_sum(xmove = not self.xmove,
                              last_move = sel,
                              available = [e for e in self.available if e is not sel],
                              x = self.x+[sel],
                              o = self.o)
                    for sel in self.available]
            else:
                self.allchildren = [
                    Magic_sum(xmove = not self.xmove,
                              last_move = sel,
                              available = [e for e in self.available if e is not sel],
                              x = self.x,
                              o = self.o+[sel])
                    for sel in self.available]
        return self.allchildren

    def isLeaf(self):
        """叶子节点没有可用数字，或者某位玩家获胜。
        我们只需要在轮到 X 走时检查 O 是否获胜，
        以及在轮到 O 走时检查 X 是否获胜（否则之前就该是获胜状态了）。
        """
        return (self.available == [] or
                (sum_to_15(self.last_move,self.o)
                 if self.xmove
                 else sum_to_15(self.last_move,self.x)))

    def evaluate(self):
        if self.xmove and sum_to_15(self.last_move,self.o):
            return -1
        elif not self.xmove and sum_to_15(self.last_move,self.x):
            return 1
        else:
            return 0

def sum_to_15(last,selected):
    """如果 last 与 selected 中的另外两个元素之和为 15，则返回真。
    """
    return any(last+a+b == 15
               for a in selected if a != last
               for b in selected if b != last and b != a)
```

#### 14.1.2 极小极大算法与 α-β 剪枝

这是一个朴素的深度优先**极小极大**算法：

```python
def minimax(node,depth):
    """返回节点的值，以及智能体的最佳路径
    """
    if node.isLeaf():
        return node.evaluate(),None
    elif node.isMax:
        max_score = float("-inf")
        max_path = None
        for C in node.children():
            score,path = minimax(C,depth+1)
            if score > max_score:
                max_score = score
                max_path = C.name,path
        return max_score,max_path
    else:
        min_score = float("inf")
        min_path = None
        for C in node.children():
            score,path = minimax(C,depth+1)
            if score < min_score:
                min_score = score
                min_path = C.name,path
        return min_score,min_path
```

以下是带有 α-β 剪枝的深度优先极小极大算法。它返回节点的值以及智能体的最佳路径。

```python
def minimax_alpha_beta(node,alpha,beta,depth=0):
    """node 是一个节点，alpha 和 beta 是截断值，depth 是深度
    返回值，路径
    其中路径是导致该值的节点序列
    """
    node.display(2," "*depth,"minimax_alpha_beta(",node.name,", ",alpha, ",
                  ", beta,")")
    best=None     # 仅在将被剪枝时使用
    if node.isLeaf():
        node.display(2," "*depth,"returning leaf value",node.evaluate())
        return node.evaluate(),None
    elif node.isMax:
        for C in node.children():
            score,path = minimax_alpha_beta(C,alpha,beta,depth+1)
            if score >= beta:  # beta 剪枝
                node.display(2," "*depth,"pruned due to
                              beta=",beta,"C=",C.name)
                return score, None
            if score > alpha:
                alpha = score
                best = C.name, path
        node.display(2," "*depth,"returning max alpha",alpha,"best",best)
        return alpha,best
    else:
        for C in node.children():
            score,path = minimax_alpha_beta(C,alpha,beta,depth+1)
            if score <= alpha:  # alpha 剪枝
                node.display(2," "*depth,"pruned due to
                              alpha=",alpha,"C=",C.name)
                return score, None
            if score < beta:
                beta=score
                best = C.name,path
        node.display(2," "*depth,"returning min beta",beta,"best=",best)
        return beta,best
```

- 测试：
