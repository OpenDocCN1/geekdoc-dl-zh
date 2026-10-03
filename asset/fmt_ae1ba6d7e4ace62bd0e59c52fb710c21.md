
## 第 17 章 关系学习

### 17.1 协同过滤

此处的代码基于 Koren、Bell 和 Volinsky [2009] 的矩阵分解梯度下降算法。

一个评分集包含训练数据和测试数据，每项都是（用户，项目，评分）元组的列表。

```python
11 import random
12 import matplotlib.pyplot as plt
13 import urllib.request
14 from learnProblem import Learner
15 from display import Displayable
16
17 class Rating_set(Displayable):
18     """A rating contains:
19     training_data: list of (user, item, rating) triples
20     test_data: list of (user, item, rating) triples
21     """
22     def __init__(self, training_data, test_data):
23         self.training_data = training_data
24         self.test_data = test_data
```

以下是 Poole 和 Mackworth [2023] 中示例 17.5-17.7 的表示。这是一个比预期能有效工作的小得多的数据集。

```python
26 grades_rs = Rating_set( # 3='A', 2='B', 1='C'
27     [('s1','c1',3),  # 训练数据
28     ('s2','c1',1),
29     ('s1','c2',2),
30     ('s2','c3',2),
31     ('s3','c2',2),
32     ('s4','c3',2)],
33     [('s3','c4',3),  # 测试数据
34     ('s4','c4',1)])
```

`CF_learner` 执行随机梯度下降，以预测用户-项目对的评分。

```python
relnCollFilt.py — (continued)
36 class CF_learner(Learner):
37     def __init__(self,
38                 rating_set,            # 一个 Rating_set
39                 step_size = 0.01,       # 梯度下降步长
40                 regularization = 1.0, # 整个数据集的 L2 正则化
41                 num_properties = 10, # 隐藏属性的数量
42                 property_range = 0.02 # 属性初始化为
43                                       在
44                                     # -property_range 和 property_range 之间
45     ):
46         self.rating_set = rating_set
47         self.training_data = rating_set.training_data
48         self.test_data = self.rating_set.test_data
49         self.step_size = step_size
50         self.regularization = regularization
51         self.num_properties = num_properties
52         self.num_ratings = len(self.training_data)
53         self.ave_rating = (sum(r for (u,i,r) in self.training_data)
54                            /self.num_ratings)
55         self.users = {u for (u,i,r) in self.training_data}
56         self.items = {i for (u,i,r) in self.training_data}
57         self.user_bias = {u:0 for u in self.users}
58         self.item_bias = {i:0 for i in self.items}
59         self.user_prop = {u:[random.uniform(-property_range,property_range)
60                             for p in range(num_properties)]
61                             for u in self.users}
62         self.item_prop = {i:[random.uniform(-property_range,property_range)
63                             for p in range(num_properties)]
64                             for i in self.items}
65         # _delta 变量是批次内部的变化：
66         self.user_bias_delta = {u:0 for u in self.users}
67         self.item_bias_delta = {i:0 for i in self.items}
68         self.user_prop_delta = {u:[0 for p in range(num_properties)]
69                                 for u in self.users}
70         self.item_prop_delta = {i:[0 for p in range(num_properties)]
71                                 for i in self.items}
72         # zeros 用于训练集中不存在的用户和项目
73         self.zeros = [0 for p in range(num_properties)]
74         self.epoch = 0
75         self.display(1, "Predict mean:" "(Ave Abs,AveSumSq)",
76         "training =",self.eval2string(self.training_data,
77             useMean=True),
78         "test =",self.eval2string(self.test_data, useMean=True))
```

`prediction` 返回当前用户对项目的预测值。

```python
def prediction(self,user,item):
    """Returns prediction for this user on this item.
    The use of .get() is to handle users or items in test set but not
    in the training set.
    """
    if user in self.user_bias: # 用户在训练集中
        if item in self.item_bias: # 项目在训练集中
            return (self.ave_rating
                    + self.user_bias[user]
                    + self.item_bias[item]
                    + sum([self.user_prop[user][p]*self.item_prop[item][p]
                           for p in range(self.num_properties)]))
        else: # 训练集包含用户但不包含项目
            return (self.ave_rating + self.user_bias[user])
    elif item in self.item_bias: # 训练集包含项目但不包含用户
        return self.ave_rating + self.item_bias[item]
    else:
        return self.ave_rating
```

`learn` 执行 `num_epochs` 个周期的随机梯度下降，`batch_size` 给出每个批次中的训练样本数。周期数大约是每个训练数据点被使用的平均次数。它是近似的，因为它处理的是批次大小的整数倍。

```python
def learn(self, num_epochs = 50, batch_size=1000):
    """ do (approximately) num_epochs iterations through the dataset
    batch_size is the size of each batch of stochastic gradient
    gradient descent.
    """
    batch_size = min(batch_size, len(self.training_data))
    batch_per_epoch = len(self.training_data) // batch_size # 近似值
    num_iter = batch_per_epoch*num_epochs
    reglz = self.step_size*self.regularization*batch_size/len(self.training_data)
        # 每个批次的正则化
    for i in range(num_iter):
        if i % batch_per_epoch == 0:
            self.epoch += 1
            self.display(1,"Epoch", self.epoch, "(Ave Abs,AveSumSq)",
```

### 17.1.1 关系学习示例

以下代码展示了如何使用知识库推理（`knowledgeReasoning.py`）进行关系学习。第一个查询涉及 Christine Sinclair (Q262802) 如何与 Portland Thorns (Q1446672) 通过两跳相关联：

```python
knowledgeReasoning.py — (continued)
36 O = Var('O'); O1 = Var('O1')
37 P = Var('P')
38 P1 = Var('P1')
39 T = Var('T')
40 N = Var('N')
41 def triple(s,v,o): return Atom('triple',[s,v,o])
42 def lt(a,b): return Atom('lt',[a,b])
43
44 ts = TripleStore()
45 kbts = KBT(ts)
46 #ts.load_file('http://www.wikidata.org/wiki/Special:EntityData/Q262802.nt')
47 q262802 ='http://www.wikidata.org/entity/Q262802'
48 # Christine Sinclair (Q262802) 如何与 Portland Thorns
49 # (Q1446672) 通过两跳相关联：
# kbts.ask_all([triple(q262802, P, O), triple(O, P1,
'http://www.wikidata.org/entity/Q1446672') ])
```

第二个查询是询问 Christine Sinclair (Q262802) 曾效力过的球队名称。它要求找到 `O`、`T` 和 `N`，其中 `O` 是表示关系的具化对象，`T` 是球队，`N` 是球队名称。非正式地（变量以大写字母开头，常量以小写字母开头）表示为：

`(q262802, p54, O) & (O, p54, T) & (T, name, N)`

注意具化关系 `P54`（体育团队成员）是如何表示的：

```python
knowledgeReasoning.py — (continued)
51 # Christine Sinclair 曾效力过的球队名称是什么：
52 # kbts.ask_one([triple(q262802, 'http://www.wikidata.org/prop/P54',O),
triple(O,'http://www.wikidata.org/prop/statement/P54',T),
triple(T,'http://schema.org/name',N)])
```

第三个查询要求 Christine Sinclair (Q262802) 在两个不同开始时间效力过的球队名称。它要求找到 `N`、`D1` 和 `D2`，其中 `N` 是球队名称，`D1` 和 `D2` 是开始日期。在 Wikidata 中，`P54` 是“体育团队成员”，`P580` 是“开始时间”。

```python
knowledgeReasoning.py — (continued)
54 # Christine Sinclair 在两个不同时间效力过的球队名称
55 # 及相关日期
def playedtwice(s,n,d0,d1): return Atom('playedtwice',[s,n,d0,d1])
56 S = Var('S')
57 N = Var('N')
58 D0 = Var('D0')
59 D1 = Var('D1')
60
61 kbts.add_clause(Clause(playedtwice(S,N,D0,D1), [
62     triple(S, 'http://www.wikidata.org/prop/P54', O),
63     triple(O, 'http://www.wikidata.org/prop/statement/P54', T),
64     triple(S, 'http://www.wikidata.org/prop/P54', O1),
65     triple(O1,'http://www.wikidata.org/prop/statement/P54', T),
66     lt(O,O1), # 确保不同且仅生成一次
67     triple(T, 'http://schema.org/name', N),
68     triple(O, 'http://www.wikidata.org/prop/qualifier/P580', D0),
69     triple(O1, 'http://www.wikidata.org/prop/qualifier/P580', D1)
70     ]))
71
72 # kbts.ask_all([playedtwice(q262802,N,D0,D1)])
```
