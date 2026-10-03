
```python
Umbrella2p = DecisionVariable("Umbrella", ["Take", "Leave"], {Forecast,
    Weather}, position=(0.5,0))
umb_utility2p = UtilityTable([Weather, Umbrella2p], {"NoRain":{"Take":20,
    "Leave":100},
    "Rain":{"Take":70,
    "Leave":0}},
    position=(1,0.4))

umbrella_dn2p = DecisionNetwork("Umbrella Decision Network (extra arc)",
    {Weather, Forecast, Umbrella2p},
    {p_weather, p_forecast, umb_utility2p})

# umbrella_dn2p.show()
# umbrella_dn2p.show(fontsize=15)
```

### 火灾决策网络

图 12.2 的火灾决策网络（显示 `fire_dn.show()` 的结果）表示如下：

```python
boolean = [False, True]
Alarm = Variable("Alarm", boolean, position=(0.25,0.633))
Fire = Variable("Fire", boolean, position=(0.5,0.9))
Leaving = Variable("Leaving", boolean, position=(0.25,0.366))
Report = Variable("Report", boolean, position=(0.25,0.1))
Smoke = Variable("Smoke", boolean, position=(0.75,0.633))
Tamper = Variable("Tamper", boolean, position=(0,0.9))

See_Sm = Variable("See_Sm", boolean, position=(0.75,0.366) )
Chk_Sm = DecisionVariable("Chk_Sm", boolean, {Report}, position=(0.5, 0.366))
Call = DecisionVariable("Call", boolean, {See_Sm,Chk_Sm,Report}, position=(0.75,0.1))

f_ta = Prob(Tamper,[],[0.98,0.02])
f_fi = Prob(Fire,[],[0.99,0.01])
f_sm = Prob(Smoke,[Fire],[[0.99,0.01],[0.1,0.9]])
f_al = Prob(Alarm,[Fire,Tamper], [[[0.9999, 0.0001], [0.15, 0.85]], [[0.01, 0.99], [0.5, 0.5]]])
f_lv = Prob(Leaving,[Alarm],[[0.999, 0.001], [0.12, 0.88]])
f_re = Prob(Report,[Leaving],[[0.99, 0.01], [0.25, 0.75]])
f_ss = Prob(See_Sm,[Chk_Sm,Smoke], [[[1,0],[1,0]],[[1,0],[0,1]]])

ut = UtilityTable([Chk_Sm,Fire,Call],
                  [[[0,-200],[-5000,-200]],[[-20,-220],[-5020,-220]]],
                  position=(1,0.633))

fire_dn = DecisionNetwork("Fire Decision Network",
                          {Tamper,Fire,Alarm,Leaving,Smoke,Call,See_Sm,Chk_Sm,Report},
                          {f_ta,f_fi,f_sm,f_al,f_lv,f_re,f_ss,ut})
# print(ut.to_table())
# fire_dn.show()
# fire_dn.show(fontsize=15)
```

### 作弊决策网络

以下是图 12.3 作弊决策的表示。请注意，我们保持变量名称简短（少于 8 个字符），以便打印时表格看起来美观。

```python
grades = ['A','B','C','F']
Watched = Variable("Watched", boolean, position=(0,0.9))
Caught1 = Variable("Caught1", boolean, position=(0.2,0.7))
Caught2 = Variable("Caught2", boolean, position=(0.6,0.7))
Punish = Variable("Punish", ["None","Suspension","Recorded"],
                  position=(0.8,0.9))
Grade_1 = Variable("Grade_1", grades, position=(0.2,0.3))
Grade_2 = Variable("Grade_2", grades, position=(0.6,0.3))
Fin_Grd = Variable("Fin_Grd", grades, position=(0.8,0.1))
Cheat_1 = DecisionVariable("Cheat_1", boolean, set(), position=(0,0.5))
#no parents
Cheat_2 = DecisionVariable("Cheat_2", boolean, {Cheat_1,Caught1},
                           position=(0.4,0.5))

p_wa = Prob(Watched,[],[0.7, 0.3])
p_cc1 = Prob(Caught1,[Watched,Cheat_1],[[[1.0, 0.0], [0.9, 0.1]], [[1.0, 0.0], [0.5, 0.5]]])
p_cc2 = Prob(Caught2,[Watched,Cheat_2],[[[1.0, 0.0], [0.9, 0.1]], [[1.0, 0.0], [0.5, 0.5]]])
p_pun = Prob(Punish,[Caught1,Caught2],
             [{"None":0,"Suspension":0,"Recorded":0},
              {"None":0.5,"Suspension":0.4,"Recorded":0.1}],
             [{"None":0.6,"Suspension":0.2,"Recorded":0.2},
              {"None":0.8,"Suspension":0.1,"Recorded":0.1}])
```

#### 作弊决策

![](img/4876dd46faf0697561fe235299a6bed6_280_0.png)

图 12.3：作弊决策网络

```python
{"None":0.2,"Suspension":0.3,"Recorded":0.3}])
p_gr1 = Prob(Grade_1,[Cheat_1], [{'A':0.2, 'B':0.3, 'C':0.3, 'F': 0.2},
                                   {'A':0.5, 'B':0.3, 'C':0.2, 'F':0.0}])
p_gr2 = Prob(Grade_2,[Cheat_2], [{'A':0.2, 'B':0.3, 'C':0.3, 'F': 0.2},
                                   {'A':0.5, 'B':0.3, 'C':0.2, 'F':0.0}])
p_fg = Prob(Fin_Grd,[Grade_1,Grade_2],
         {'A':{'A':{'A':1.0, 'B':0.0, 'C': 0.0, 'F':0.0},
               'B': {'A':0.5, 'B':0.5, 'C': 0.0, 'F':0.0},
               'C':{'A':0.25, 'B':0.5, 'C': 0.25, 'F':0.0},
               'F':{'A':0.25, 'B':0.25, 'C': 0.25, 'F':0.25}},
          'B':{'A':{'A':0.5, 'B':0.5, 'C': 0.0, 'F':0.0},
               'B': {'A':0.0, 'B':1, 'C': 0.0, 'F':0.0},
               'C':{'A':0.0, 'B':0.5, 'C': 0.5, 'F':0.0},
               'F':{'A':0.0, 'B':0.25, 'C': 0.5, 'F':0.25}},
          'C':{'A':{'A':0.25, 'B':0.5, 'C': 0.25, 'F':0.0},
               'B': {'A':0.0, 'B':0.5, 'C': 0.5, 'F':0.0},
               'C':{'A':0.0, 'B':0.0, 'C': 1, 'F':0.0},
               'F':{'A':0.0, 'B':0.0, 'C': 0.5, 'F':0.5}},
          'F':{'A':{'A':0.25, 'B':0.25, 'C': 0.25, 'F':0.25},
               'B': {'A':0.0, 'B':0.25, 'C': 0.5, 'F':0.25},
               'C':{'A':0.0, 'B':0.0, 'C': 0.5, 'F':0.5},
               'F':{'A':0.0, 'B':0.0, 'C': 0, 'F':1.0}}})
utc = UtilityTable([Punish,Fin_Grd],
```

![](img/4876dd46faf0697561fe235299a6bed6_281_0.png)

```python
{'None':{'A':100, 'B':90, 'C': 70, 'F':50},
 'Suspension':{'A':40, 'B':20, 'C': 10, 'F':0},
 'Recorded':{'A':70, 'B':60, 'C': 40, 'F':20}},
position=(1,0.5))

cheating_dn = DecisionNetwork("Cheating Decision Network",
        {Punish,Caught2,Watched,Fin_Grd,Grade_2,Grade_1,Cheat_2,Caught1,Cheat_1},
        {p_wa, p_cc1, p_cc2, p_pun, p_gr1, p_gr2,p_fg,utc})

# cheating_dn.show()
# cheating_dn.show(fontsize=15)
```

#### 3 步决策链

以下示例是一个有限阶段的完全可观测马尔可夫决策过程，仅在结束时获得单一奖励（效用）。它之所以有趣，是因为其父节点并未包含所有前驱节点。我们使用的方法在此场景下无需修改即可适用，即使智能体并不依据其所有先前的观测和行动进行决策。`ch3.show()` 的输出如图 12.4 所示。

```python
S0 = Variable('S0', boolean, position=(0,0.5))
D0 = DecisionVariable('D0', boolean, {S0}, position=(1/7,0.1))
S1 = Variable('S1', boolean, position=(2/7,0.5))
```

### 12.1. 决策网络

```python
205 D1 = DecisionVariable('D1', boolean, {S1}, position=(3/7,0.1))
206 S2 = Variable('S2', boolean, position=(4/7,0.5))
207 D2 = DecisionVariable('D2', boolean, {S2}, position=(5/7,0.1))
208 S3 = Variable('S3', boolean, position=(6/7,0.5))
209
210 p_s0 = Prob(S0, [], [0.5,0.5])
211 tr = [[[0.1, 0.9], [0.9, 0.1]], [[0.2, 0.8], [0.8, 0.2]]] # 0 is flip, 1 is keep value
212 p_s1 = Prob(S1, [D0,S0], tr)
213 p_s2 = Prob(S2, [D1,S1], tr)
214 p_s3 = Prob(S3, [D2,S2], tr)
215
216 ch3U = UtilityTable([S3],[0,1], position=(7/7,0.9))
217
218 ch3 = DecisionNetwork("3-chain",
219     {S0,D0,S1,D1,S2,D2,S3},{p_s0,p_s1,p_s2,p_s3,ch3U})
220
221 # ch3.show()
222 # ch3.show(fontsize=15)
```

#### 12.1.2 决策函数

优化函数的输出是一个最优策略、一个决策函数列表，以及该最优策略的期望值。决策函数是针对每个决策变量，根据其父节点所确定的行动。

```python
223 class DictFactor(Factor):
224     """A factor the represents the values using a dictionary"""
225     def __init__(self, *pargs, **kwargs):
226         self.values = {}
227         Factor.__init__(self, *pargs, **kwargs)
228
229     def assign(self, assignment, value):
230         self.values[frozenset(assignment.items())] = value
231
232     def get_value(self, assignment):
233         ass = frozenset(assignment.items())
234         assert ass in self.values, f"assignment {assignment} cannot be evaluated"
235         return self.values[ass]
236
237 class DecisionFunction(DictFactor):
238     def __init__(self, decision, parents):
239         """ A decision function
240         decision is a decision variable
241         parents is a set of variables
242         """
243         self.decision = decision
244         self.parent = parents
```

```python
DictFactor.__init__(self, parents, name=decision.name)
```

#### 12.1.3 决策网络的递归条件算法

一个 `RC_DN` 对象的实例接收一个决策网络。其 `query` 方法使用递归条件算法来计算最优策略的期望效用。`self.opt_policy` 最终会成为最优策略。
