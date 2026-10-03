
```python
var_differential.get(v,0)+1
            self.variable_pq.update_each_priority(var_differential)
            self.display(2,"Number of conflicts",len(self.conflicts))
        if not self.conflicts: # no conflicts, so solution found
            self.display(1,"Solution found:",
                self.current_assignment,"in",
                self.number_of_steps,"steps")
            return self.number_of_steps
        self.display(1,"No solution in",self.number_of_steps,"steps",
                len(self.conflicts),"conflicts remain")
        return None
```

`create_pq` 创建一个可更新的变量优先队列，按照变量参与的冲突数量排序。该优先队列仅包含处于冲突中的变量，变量的值为其所处冲突数量的负值。这确保了优先队列（选择最小值）会挑选出冲突最多的变量。

```python
def create_pq(self):
    """Create the variable to number-of-conflicts priority queue.
    This is needed to select the variable in the most conflicts.
    
    The value of a variable in the priority queue is the negative of the
    number of conflicts the variable appears in.
    """
    self.variable_pq = Updatable_priority_queue()
    var_to_number_conflicts = {}
    for con in self.conflicts:
        for var in con.scope:
            var_to_number_conflicts[var] = \
                var_to_number_conflicts.get(var,0)+1
    for var,num in var_to_number_conflicts.items():
        if num>0:
            self.variable_pq.add(var,-num)
```

```python
def random_choice(st):
    """selects a random element from set st.
    It would be more efficient to convert to a tuple or list only once
    (left as exercise)."""
    return random.choice(tuple(st))
```

**练习 4.15** 这些实现总是为所选变量选择一个与其当前值不同的值（如果可能的话）。修改代码，使其没有此限制（即可以保持值不变）。你认为这段代码会更快吗？它的表现会变差（或变好）吗？

## 4.5.3 可更新优先队列

**可更新优先队列**是一种可以存储键值对的优先队列，能够快速找到并移除具有最小键值的键值对，并且键值可以更新。此实现遵循了 http://docs.python.org/3.9/library/heapq.html 中的思路，其中被更新的元素被标记为已移除。这意味着优先队列可以原封不动地使用。然而，如果更新比弹出操作更频繁（例如，当选择最优值的概率接近零时），这种方法可能会比较耗时。

在此实现中，相等的键值会随机排序。这是通过让堆的元素为 `[val, rand, elt]` 三元组来实现的，其中第二个元素是一个随机数。注意，Python要求这是列表，而不是元组，因为元组不能被修改。

```python
class Updatable_priority_queue(object):
    """A priority queue where the values can be updated.
    Elements with the same value are ordered randomly.

    This code is based on the ideas described in
    http://docs.python.org/3.3/library/heapq.html
    It could probably be done more efficiently by
    shuffling the modified element in the heap.
    """
    def __init__(self):
        self.pq = [] # priority queue of [val,rand,elt] triples
        self.elt_map = {} # map from elt to [val,rand,elt] triple in pq
        self.REMOVED = "*removed*" # a string that won't be a legal element
        self.max_size=0

    def add(self,elt,val):
        """adds elt to the priority queue with priority=val.
        """
        assert val <= 0,val
        assert elt not in self.elt_map, elt
        new_triple = [val, random.random(),elt]
        heapq.heappush(self.pq, new_triple)
        self.elt_map[elt] = new_triple

    def remove(self,elt):
        """remove the element from the priority queue"""
        if elt in self.elt_map:
            self.elt_map[elt][2] = self.REMOVED
            del self.elt_map[elt]

    def update_each_priority(self,update_dict):
        """update values in the priority queue by subtracting the values in
        update_dict from the priority of those elements in priority queue.
        """
        for elt,incr in update_dict.items():
            if incr != 0:
                newval = self.elt_map.get(elt,[0])[0] - incr
                assert newval <= 0, f"{elt}:{newval+incr}-{incr}"
                self.remove(elt)
                if newval != 0:
                    self.add(elt,newval)

    def pop(self):
        """Removes and returns the (elt,value) pair with minimal value.
        If the priority queue is empty, IndexError is raised.
        """
        self.max_size = max(self.max_size, len(self.pq)) # keep statistics
        triple = heapq.heappop(self.pq)
        while triple[2] == self.REMOVED:
            triple = heapq.heappop(self.pq)
        del self.elt_map[triple[2]]
        return triple[2], triple[0] # elt, value

    def top(self):
        """Returns the (elt,value) pair with minimal value, without
        removing it.
        If the priority queue is empty, IndexError is raised.
        """
        self.max_size = max(self.max_size, len(self.pq)) # keep statistics
        triple = self.pq[0]
        while triple[2] == self.REMOVED:
            heapq.heappop(self.pq)
            triple = self.pq[0]
        return triple[2], triple[0] # elt, value

    def empty(self):
        """returns True iff the priority queue is empty"""
        return all(triple[2] == self.REMOVED for triple in self.pq)
```

## 4.5.4 绘制运行时间分布

`Runtime_distribution` 使用 matplotlib 来绘制运行时间分布。这里“运行时间”用词不太准确，因为我们实际绘制的是步数，而非时间。计算运行时间比较复杂，因为许多运行的运行时间非常短。要精确计算时间，需要使用相同的随机种子多次运行相同的代码，以获得良好的估计值。这留作练习。

```python
import matplotlib.pyplot as plt
# plt.style.use('grayscale')

class Runtime_distribution(object):
    def __init__(self, csp, xscale='log'):
        """Sets up plotting for csp
        xscale is either 'linear' or 'log'
        """
        self.csp = csp
        plt.ion()
        plt.xlabel("Number of Steps")
        plt.ylabel("Cumulative Number of Runs")
        plt.xscale(xscale) # Makes a 'log' or 'linear' scale

    def plot_runs(self, num_runs=100, max_steps=1000, prob_best=1.0,
                  prob_anycon=1.0):
        """Plots num_runs of SLS for the given settings.
        """
        stats = []
        SLSearcher.max_display_level, temp_mdl = 0, \
             SLSearcher.max_display_level # no display
        for i in range(num_runs):
            searcher = SLSearcher(self.csp)
            num_steps = searcher.search(max_steps, prob_best, prob_anycon)
            if num_steps:
                stats.append(num_steps)
        stats.sort()
        if prob_best >= 1.0:
            label = "P(best)=1.0"
        else:
            p_ac = min(prob_anycon, 1-prob_best)
            label = "P(best)=%.2f, P(ac)=%.2f" % (prob_best, p_ac)
        plt.plot(stats, range(len(stats)), label=label)
        plt.legend(loc="upper left")
        SLSearcher.max_display_level= temp_mdl #restore display
```

图 4.9 展示了三种算法的运行时间分布。比较相同算法和设置下不同运行的分布也很有用。

## 4.5.5 测试

```python
import cspExamples
def sls_solver(csp, prob_best=0.7):
    """stochastic local searcher (prob_best=0.7)"""
    se0 = SLSearcher(csp)
    se0.search(1000, prob_best)
    return se0.current_assignment
def any_conflict_solver(csp):
    """stochastic local searcher (any-conflict)"""
    return sls_solver(csp, 0)
```

## 4.6 离散优化

软约束是一种约束，但其条件是一个实值函数。由于约束类的定义并未强制条件必须是布尔值，因此你也可以使用约束类来表示软约束。

```python
# cspSoft.py — 软约束的表示
from cspProblem import Variable, Constraint, CSP

class SoftConstraint(Constraint):
    """一个约束包含
    * 作用域：一个变量元组
    * 函数：一个可应用于值元组的实值函数
    * 字符串：用于打印约束的字符串。所有字符串必须唯一。
    """
    def __init__(self, scope, function, string=None, position=None):
        Constraint.__init__(self, scope, function, string, position)

    def value(self, assignment):
        return self.holds(assignment)
```
