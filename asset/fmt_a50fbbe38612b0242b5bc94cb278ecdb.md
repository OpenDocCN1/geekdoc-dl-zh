
# 374

## 17. 关系学习

![](img/4876dd46faf0697561fe235299a6bed6_373_0.png)

图 17.3：针对 20 个评分最多的项目和 20 个在这些项目上评分最多的用户，执行 `learner1.plot_property(0)` 的结果。具有相似属性值的用户和项目会相互覆盖。

```python
class Rating_set_top_subset(Rating_set):

    def __init__(self, rating_set, num_items = (20,40), num_users =
                  (20,24)):
        """Returns a subset of the ratings by picking the most rated items,
        and then the users that have most ratings on these, and then all of
        the
        ratings that involve these users and items.
        num_items is (ni,si) which selects ni users at random from the top
            si users
        num_users is (nu,su) which selects nu items at random from the top
            su items
        """
        (ni, si) = num_items
        (nu, su) = num_users
        items = {item for (user,item,rating) in rating_set.training_data}
        item_counts = {i:0 for i in items}
```

```python
271    for (user,item,rating) in rating_set.training_data:
272        item_counts[item] += 1
273
274    items_sorted = sorted((item_counts[i],i) for i in items)
275    top_items = random.sample([item for (count, item) in items_sorted[-si:]], ni)
276    set_top_items = set(top_items)
277
278    users = {user for (user,item,rating) in rating_set.training_data}
279    user_counts = {u:0 for u in users}
280    for (user,item,rating) in rating_set.training_data:
281        if item in set_top_items:
282            user_counts[user] += 1
283
284    users_sorted = sorted((user_counts[u],u) for u in users)
285    top_users = random.sample([user for (count, user) in users_sorted[-su:]], nu)
286    set_top_users = set(top_users)
287
288    self.training_data = [ (user,item,rating)
289                           for (user,item,rating) in rating_set.training_data
290                           if user in set_top_users and item in set_top_items]
```

```python
291 |         self.test_data = []
292 | 
293 | movielens = Rating_set_from_file()
294 | learner1 = CF_learner(movielens, num_properties = 1)
295 | # learner10 = CF_learner(movielens, num_properties = 10)
296 | # learner1.learn(50)
297 | # learner1.plot_predictions(examples = "training")
298 | # learner1.plot_predictions(examples = "test")
299 | # learner1.plot_property(0)
300 | # movielens_subset = Rating_set_top_subset(movielens,num_items = (20,40),
301 |     num_users = (20,40))
302 | # learner_s = CF_learner(movielens_subset, num_properties=1)
303 | # learner_s.learn(1000)
304 | # learner_s.plot_property(0,plot_all=True)
```

### 17.2 关系概率模型

以下实现了关系信念网络——带有板块的信念网络。板块对应于逻辑变量。

```python
11 | from display import Displayable
12 | from probGraphicalModels import BeliefNetwork
13 | from variable import Variable
14 | from probRC import ProbRC
15 | from probFactors import Prob
16 | import random
17 | 
18 | boolean = [False, True]
```

`ParVar` 是一个参数化随机变量，由名称、逻辑变量列表（板块）、定义域和位置组成。对于每个逻辑变量的每个实体赋值，在基化中都有一个随机变量。

```python
20 | class ParVar(object):
21 |     """Parametrized random variable"""
22 |     def __init__(self, name, log_vars, domain, position=None):
23 |         self.name = name # string
24 |         self.log_vars = log_vars
25 |         self.domain = domain # list of values
26 |         self.position = position if position else (random.random(),
27 |             random.random())
28 |         self.size = len(domain)
```

`RBN` 类是关系信念网络。关系信念网络由一个标题、一组参数化变量和一组参数化因子组成。

```python
29 | class RBN(Displayable):
```

```python
def __init__(self, title, parvars, parfactors):
    self.title = title
    self.parvars = parvars
    self.parfactors = parfactors
    self.log_vars = {V for PV in parvars for V in PV.log_vars}
```

信念网络的基化，为每个逻辑变量提供一个群体，结果是一个信念网络，任何信念网络推理算法都适用。

```python
def ground(self, populations, offsets=None):
    """Ground the belief network with the populations of the logical variables.
    populations is a dictionary that maps each logical variable to the list of individuals.
    Returns a belief network representation of the grounding.
    """
    assert all(lv in populations for lv in self.log_vars), f"{[lv for lv in self.log_vars if lv not in populations]} have no population"
    self.cps = []  # conditional probabilities in the grounding
    self.var_dict = {}  # ground variables created
    for pp in self.parfactors:
        self.ground_parfactor(pp, list(self.log_vars), populations, {}, offsets)
    return BeliefNetwork(self.title+"_grounded",
                         self.var_dict.values(), self.cps)
```

```python
def ground_parfactor(self, parfactor, lvs, populations, context, offsets):
    """
    parfactor is the parfactor to get instances of
    lvs is a list of the logical variables in parfactor not assigned in context
    populations is {logical_variable: population} dictionary
    context is a {logical_variable:value} dictionary for logical_variable in parfactor
    offsets a {loc_var:(x_offset,y_offset)} dictionary or None
    """
    if lvs == []:
        if isinstance(parfactor, Prob):
            self.cps.append(Prob(self.ground_pvr(parfactor.child,context,offsets),
                                [self.ground_pvr(p,context,offsets)
                                 for p in parfactor.parents],
                                parfactor.values))
        else:
            print("Parfactor not implemented for",parfactor,"of type",type(parfactor))
    else:
        for val in populations[lvs[0]]:
```

```python
65             self.ground_parfactor(parfactor, lvs[1:], populations,
66                                 {lvs[0]:val}|context, offsets)
67 
68     def ground_pvr(self, prv, context, offsets):
69         """grounds a parametrized random variable with respect to a context
70         prv is a parametrized random variable
71         context is a logical_variable:value dictionary that assigns all
72             logical variables in prv
73         offsets a {loc_var:(x_offset,y_offset)} dictionary or None
74         """
75         if isinstance(prv,ParVar):
76             args = tuple(context[lv] for lv in prv.log_vars)
77             if (prv,args) in self.var_dict:
78                 return self.var_dict[(prv,args)]
79             else:
80                 new_gv = GrVar(prv, args, offsets)
81                 self.var_dict[(prv,args)] = new_gv
82                 return new_gv
83         else: # allows for non-parametrized random variables
84             return prv
```

`GrVar` 是通过将参数化随机变量与逻辑变量的值元组进行基化而构造的变量。

```python
84 class GrVar(Variable):
85     """Grounded Variable"""
86     def __init__(self, parvar, args, offsets = None):
87         """A grounded variable
88         parvar is the parametrized variable
89         args is a tuple of a value for each random variable
90         offsets is a map between the value and the (x,y) offsets
91         """
92         if offsets:
93             pos = sum_positions([parvar.position]+[offsets[a] for a in
94                                 args])
95         else:
96             pos = sum_positions([parvar.position,
97                                 (random.uniform(-0.2,0.2),random.uniform(-0.2,0.2))])
98         Variable.__init__(self,parvar.name+"("+",".join(args)+")",
99                          parvar.domain, pos)
100        self.parvar= parvar
101        self.args = tuple(args)
102        self.hash_value = None
103 
104    def __hash__(self):
105        if self.hash_value is None: # only hash once
106            self.hash_value = hash((self.parvar, self.args))
107        return self.hash_value
108 
109    def __eq__(self, other):
```

## 17.2. 关系概率模型

以下是对 Poole 和 Mackworth [2023] 中示例 17.5-17.7 的一种表示。此处使用“成绩”表示的盘模型（Plate Model）如图 17.4 所示。`obs` 中的观察值对应于图 17.3 的数据集。`grades_gr` 中的接地（grounding）对应于图 17.5，但也包含了回答查询所需的所有成绩变量（见下方练习）。

请在 Python shell 中尝试被注释掉的查询：
