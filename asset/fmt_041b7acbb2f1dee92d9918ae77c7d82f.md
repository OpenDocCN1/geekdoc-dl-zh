
一个`ProbSearch`对象的实例接收一个概率图模型。其查询方法使用朴素搜索，根据其他变量的观测值来计算查询变量的概率。参见 Poole 和 Mackworth [2023] 的图 9.9。

```python
import math
from probGraphicalModels import GraphicalModel, InferenceMethod
from probFactors import Factor

class ProbSearch(InferenceMethod):
    """The class that queries graphical models using recursive conditioning
    
    gm is graphical model to query
    """
    method_name = "naive search"

    def __init__(self,gm=None):
        InferenceMethod.__init__(self, gm)

    def query(self, qvar, obs={}, split_order=None):
        """computes P(qvar | obs) where
        qvar is the query variable
        obs is a variable:value dictionary
        split_order is a list of the non-observed non-query variables in gm
        """
        if qvar in obs:
            return {val:(1 if val == obs[qvar] else 0)
                    for val in qvar.domain}
        else:
            if split_order == None:
                split_order = [v for v in self.gm.variables
                                if (v not in obs) and v != qvar]
            unnorm = [self.prob_search({qvar:val}|obs, self.gm.factors,
                                    split_order)
                     for val in qvar.domain]
            p_obs = sum(unnorm)
            return {val:pr/p_obs for val,pr in zip(qvar.domain, unnorm)}
```

以下是基于朴素搜索的算法。它在变量数量上呈指数复杂度，因此不太实用。然而，它很简单，在了解子类中使用的更复杂算法之前很有用。

```python
# probRC.py — (continued)
def prob_search(self, context, factors, split_order):
    """simple search algorithm
    context: a variable:value dictionary
    factors: a set of factors
    split_order: list of variables not assigned in context
    returns sum over variable assignments to variables in split order
        of product of factors"""
    self.display(2,"calling prob_search,",(context,factors,split_order))
    if not factors:
        return 1
    elif to_eval := {fac for fac in factors
                     if fac.can_evaluate(context)}:
        # evaluate factors when all variables are assigned
        self.display(3,"prob_search evaluating factors",to_eval)
        val = math.prod(fac.get_value(context) for fac in to_eval)
        return val * self.prob_search(context, factors-to_eval,
                                     split_order)
    else:
        total = 0
        var = split_order[0]
        self.display(3, "prob_search branching on", var)
        for val in var.domain:
            total += self.prob_search({var:val}|context, factors,
                                     split_order[1:])
        self.display(3, "prob_search branching on", var, "returning",
                     total)
        return total
```

## 9.7 递归条件判断

**递归条件判断**算法在朴素搜索的基础上增加了遗忘、缓存和识别断开分量的功能。我们通过添加缓存并重新定义递归搜索算法来实现这一点。它继承了查询方法。参见 Poole 和 Mackworth [2023] 的图 9.12。

```python
# probRC.py — (continued)
class ProbRC(ProbSearch):
    method_name = "recursive conditioning"

    def __init__(self, gm=None):
        self.cache = {(frozenset(), frozenset()): 1}
        ProbSearch.__init__(self, gm)

    def prob_search(self, context, factors, split_order):
        """ returns \sum_{split_order} \prod_{factors} given assignment in context
        context is a variable:value dictionary
        factors is a set of factors
        split_order: list of variables in factors that are not in context
        """
        self.display(3, "calling rc,", (context, factors))
        ce = (frozenset(context.items()), frozenset(factors)) # key for the
        if ce in self.cache:
            self.display(3, "rc cache lookup", (context, factors))
            return self.cache[ce]
        # if not factors: #no factors; not needed with forgetting and caching
        #     return 1
        elif vars_not_in_factors := {var for var in context
                                     if not any(var in fac.variables
                                                for fac in factors)}:
            # forget variables not in any factor
            self.display(3, "rc forgetting variables", vars_not_in_factors)
            return self.prob_search({key: val for (key, val) in
                                     context.items()
                                     if key not in vars_not_in_factors},
                                    factors, split_order)
        elif to_eval := {fac for fac in factors
                         if fac.can_evaluate(context)}:
            # evaluate factors when all variables are assigned
            self.display(3, "rc evaluating factors", to_eval)
            val = math.prod(fac.get_value(context) for fac in to_eval)
            if val == 0:
```

## 9.7. 递归条件化

```python
102         return 0
103     else:
104         return val * self.prob_search(context,
105                                     {fac for fac in factors
106                                      if fac not in to_eval},
107                                     split_order)
108     elif len(comp := connected_components(context, factors,
109                                          split_order)) > 1:
110         # there are disconnected components
111         self.display(3,"splitting into connected components",comp,"in
112                         context",context)
113         return(math.prod(self.prob_search(context,f,eo) for (f,eo) in
114                          comp))
115     else:
116         assert split_order, "split_order should not be empty to get
117                             here"
118         total = 0
119         var = split_order[0]
120         self.display(3, "rc branching on", var)
121         for val in var.domain:
122             total += self.prob_search({var:val}|context, factors,
123                                      split_order[1:])
124         self.cache[ce] = total
125         self.display(2, "rc branching on", var,"returning", total)
126         return total
```

`connected_components` 返回一个连通分量的列表，其中每个连通分量是一组因子和一组变量，连接这些变量及涉及它们的因子的图是连通的。连通分量是一次构建一个；有一个当前的连通分量。在任何时候，`factors` 被划分为三个不相交的集合：

- `component_factors`：包含当前连通分量中的因子，其中所有共享变量的因子都已经在分量中

- `factors_to_check`：包含当前连通分量中的因子，其中可能有一些共享变量的因子不在分量中；这些需要检查

- `other_factors`：不在（尚未在）连通分量中的其他因子

```python
123 def connected_components(context, factors, split_order):
124     """returns a list of (f,e) where f is a subset of factors and e is a
125         subset of split_order
126         such that each element shares the same variables that are disjoint from
127         other elements.
128     """
129     other_factors = set(factors) #copies factors
130     factors_to_check = {other_factors.pop()} # factors in connected
131         component still to be checked
132     component_factors = set() # factors in first connected component
133         already checked
134     component_variables = set() # variables in first connected component
135     while factors_to_check:
136         next_fac = factors_to_check.pop()
137         component_factors.add(next_fac)
138         new_vars = set(next_fac.variables) - component_variables -
139             context.keys()
140         component_variables |= new_vars
141         for var in new_vars:
142             factors_to_check |= {f for f in other_factors
143                         if var in f.variables}
144             other_factors -= factors_to_check # set difference
145     if other_factors:
146         return ( [(component_factors,[e for e in split_order
147                             if e in component_variables])]
148             + connected_components(context, other_factors,
149                             [e for e in split_order
150                             if e not in component_variables)] )
151     else:
152         return [(component_factors, split_order)]
```

测试：
