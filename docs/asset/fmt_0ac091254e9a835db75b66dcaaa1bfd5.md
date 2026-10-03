
# 搜索问题与路径

## 3.1.1 显式图搜索问题

`Search_problem_from_explicit_graph` 类用于定义显式图上的搜索问题。其构造函数接受以下参数：

- `title`：问题标题
- `nodes`：节点列表或集合
- `arcs`：弧列表或集合
- `start`：起始节点
- `goals`：目标节点集合
- `hmap`：将每个节点映射到其启发式值的字典
- `positions`：将每个节点映射到其 `(x,y)` 坐标的字典
- `show_costs`：用于 `show()` 方法的布尔值

```python
class Search_problem_from_explicit_graph(Search_problem):
    """A search problem from an explicit graph.
    """

    def __init__(self, title, nodes, arcs, start=None, goals=set(), hmap={},
                 positions=None, show_costs = True):
        """ A search problem consists of:
        * list or set of nodes
        * list or set of arcs
        * start node
        * list or set of goal nodes
        * hmap: dictionary that maps each node into its heuristic value.
        * positions: dictionary that maps each node into its (x,y) position
        * show_costs is used for show()
        """
        self.title = title
        self.neighs = {}
        self.nodes = nodes
        for node in nodes:
            self.neighs[node]=[]
        self.arcs = arcs
        for arc in arcs:
            self.neighs[arc.from_node].append(arc)
        self.start = start
        self.goals = goals
        self.hmap = hmap
        if positions is None:
            self.positions = {node:(random.random(),random.random()) for
                              node in nodes}
        else:
            self.positions = positions
        self.show_costs = show_costs

    def start_node(self):
        """returns start node"""
        return self.start

    def is_goal(self,node):
        """is True if node is a goal"""
        return node in self.goals

    def neighbors(self,node):
        """returns the neighbors of node (a list of arcs)"""
        return self.neighs[node]

    def heuristic(self,node):
        """Gives the heuristic value of node n.
        Returns 0 if not overridden in the hmap."""
        if node in self.hmap:
            return self.hmap[node]
        else:
            return 0

    def __repr__(self):
        """returns a string representation of the search problem"""
        res=""
        for arc in self.arcs:
            res += f"{arc}. "
        return res
```

### 搜索图的图形显示

`show()` 方法用于将搜索图以图形方式显示出来，`show_graph()` 方法负责具体的绘制工作。

```python
def show(self, fontsize=10, node_color='orange', show_costs = None):
    """Show the graph as a figure
    """
    self.fontsize = fontsize
    if show_costs is not None: # override default definition
        self.show_costs = show_costs
    plt.ion() # interactive
    ax = plt.figure().gca()
    ax.set_axis_off()
    plt.title(self.title, fontsize=fontsize)
    self.show_graph(ax, node_color)

def show_graph(self, ax, node_color='orange'):
    bbox = dict(boxstyle="round4,pad=1.0,rounding_size=0.5",facecolor=node_color)
```

## 3.1.2 路径

搜索器将返回从起始节点到目标节点的一条路径。Python 的列表（`list`）并不适合作为路径的表示方式，因为许多搜索算法会同时考虑多条路径，而这些路径应该共享初始部分。如果使用 Python 列表来实现，我们就需要不断复制列表，当列表很长时，开销会很大。这里采用了一种基于递归数据结构的替代表示方法，它可以共享子部分。一条路径要么是：

- 一个节点（表示长度为 0 的路径），要么
- 一条初始路径和一条弧，其中弧的`from_node`是该初始路径末尾的节点。

在下面的代码中，通过将弧设为`None`（此时路径长度为 0，且`initial`是路径的节点）来区分这两种情况。请注意，我们只使用了 Python 中`yield`用于枚举（第 1.5.4 节）的最基本形式。

```python
130  for arc in self.arcs:
131      self.show_arc(ax, arc)
132  for node in self.nodes:
133          self.show_node(ax, node, node_color = node_color)
134
135  def show_node(self, ax, node, node_color):
136          x,y = self.positions[node]
137          ax.text(x,y,node,bbox=dict(boxstyle="round4,pad=1.0,rounding_size=0.5",
138                                      facecolor=node_color),
139                          ha='center',va='center',
140                          fontsize=self.fontsize)
141
142  def show_arc(self, ax, arc, arc_color='black', node_color='white'):
143          from_pos = self.positions[arc.from_node]
144          to_pos = self.positions[arc.to_node]
145          ax.annotate(arc.to_node, from_pos, xytext=to_pos,
146                          # arrowprops=dict(facecolor='black',
147                          shrink=0.1, width=2),
148                          arrowprops={'arrowstyle':'<-', 'linewidth':2,
149                          'color':arc_color},
150                          bbox=dict(boxstyle="round4,pad=1.0,rounding_size=0.5",
151                                      facecolor=node_color),
152                          ha='center',va='center',
153                          fontsize=self.fontsize)
154          # Add costs to middle of arcs:
155          if self.show_costs:
156                  ax.text((from_pos[0]+to_pos[0])/2, (from_pos[1]+to_pos[1])/2,
157                          arc.cost, bbox=dict(pad=1,fc='w',ec='w'),
158                          ha='center',va='center',fontsize=self.fontsize)
```

### 3. 求解搜索

`searchProblem.py` —（续）

```python
class Path(object):
    """A path is either a node or a path followed by an arc"""

    def __init__(self,initial,arc=None):
        """initial is either a node (in which case arc is None) or
        a path (in which case arc is an object of type Arc)"""
        self.initial = initial
        self.arc=arc
        if arc is None:
            self.cost=0
        else:
            self.cost = initial.cost+arc.cost

    def end(self):
        """returns the node at the end of the path"""
        if self.arc is None:
            return self.initial
        else:
            return self.arc.to_node

    def nodes(self):
        """enumerates the nodes for the path.
        This enumerates the nodes in the path from the last elements
        backwards.
        """
        current = self
        while current.arc is not None:
            yield current.arc.to_node
            current = current.initial
        yield current.initial

    def initial_nodes(self):
        """enumerates the nodes for the path before the end node.
        This calls nodes() for the initial part of the path.
        """
        if self.arc is not None:
            yield from self.initial.nodes()

    def __repr__(self):
        """returns a string representation of a path"""
        if self.arc is None:
            return str(self.initial)
        elif self.arc.action:
            return f"{self.initial}\n --{self.arc.action}--> \n                    {self.arc.to_node}"
        else:
            return f"{self.initial} --> {self.arc.to_node}"
```

## 3.1.3 搜索问题示例

第一个搜索问题包含 5 个节点，其中最小代价路径包含多条弧。参见图 3.1。请注意，此示例用于单元测试，因此如果更改此示例，测试（位于`searchGeneric`中）也需要相应更改。

```python
from searchProblem import Arc, Search_problem_from_explicit_graph, Search_problem

problem1 = Search_problem_from_explicit_graph('Problem 1',
    {'A','B','C','D','G'},
    [Arc('A','B',3), Arc('A','C',1), Arc('B','D',1), Arc('B','G',3),
        Arc('C','B',1), Arc('C','D',3), Arc('D','G',1)],
    start = 'A',
    goals = {'G'},
    positions={'A': (0, 1), 'B': (0.5, 0.5), 'C': (0,0.5), 'D': (0.5,0),
        'G': (1,0)}))
```

第二个搜索问题包含 8 个节点，其中许多路径无法通向目标。参见图 3.2。

```python
problem2 = Search_problem_from_explicit_graph('Problem 2',
    {'A','B','C','D','E','G','H','J'},
    [Arc('A','B',1), Arc('B','C',3), Arc('B','D',1), Arc('D','E',3),
        Arc('D','G',1), Arc('A','H',3), Arc('H','J',1)],
    start = 'A',
    goals = {'G'},
    positions={'A': (0, 1), 'B': (0, 3/4), 'C': (0,0), 'D': (1/4,3/4), 'E':
        (1/4,0),
        'G': (2/4,3/4), 'H': (3/4,1), 'J': (3/4,3/4)}))
```

第三个搜索问题是一个不连通的图（不含任何弧），其中起始节点本身就是目标节点。这是一个边界情况，用于确保特殊场景能正常工作。

`simp_delivery_graph` 是图 3.3 所示的图。这是图 3.3，采用了图 3.1 的启发式值，如 Poole 和 Mackworth [2023] 的图 3.13 所示。

```python
problem3 = Search_problem_from_explicit_graph('Problem 3',
    {'a','b','c','d','e','g','h','j'},
    [],
    start = 'g',
    goals = {'k','g'})
```
