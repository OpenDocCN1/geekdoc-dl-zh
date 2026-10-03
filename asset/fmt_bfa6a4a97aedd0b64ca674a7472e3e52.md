
# `_probExamples.py` — 信念网络示例

## 概述

本文件包含多个信念网络示例，均出自 Poole 和 Mackworth 的《人工智能》（2023），网址为 http://artint.info。以下示例展示了不同结构的信念网络及其 Python 实现。

## 示例 9.13：离开报告

该示例对应书中图 9.3，展示了“离开报告”场景的信念网络。

```python
# _probExamples.py — (续)
# 信念网络“离开报告”示例（示例 9.13，如图 9.3 所示），出自
# Poole 和 Mackworth 的《人工智能》，2023 http://artint.info
boolean = [False, True]

Alarm = Variable("Alarm", boolean, position=(0.366,0.5))
Fire = Variable("Fire", boolean, position=(0.633,0.75))
Leaving = Variable("Leaving", boolean, position=(0.366,0.25))
Report = Variable("Report", boolean, position=(0.366,0.0))
Smoke = Variable("Smoke", boolean, position=(0.9,0.5))
Tamper = Variable("Tamper", boolean, position=(0.1,0.75))

f_ta = Prob(Tamper,[],[0.98,0.02])
f_fi = Prob(Fire,[],[0.99,0.01])
f_sm = Prob(Smoke,[Fire],[[0.99,0.01],[0.1,0.9]])
f_al = Prob(Alarm,[Fire,Tamper],[[[0.9999, 0.0001], [0.15, 0.85]], [[0.01, 0.99], [0.5, 0.5]]])
f_lv = Prob(Leaving,[Alarm],[[0.999, 0.001], [0.12, 0.88]])
f_re = Prob(Report,[Leaving],[[0.99, 0.01], [0.25, 0.75]])

bn_report = BeliefNetwork("Report-of-leaving",
    {Tamper,Fire,Smoke,Alarm,Leaving,Report},
    {f_ta,f_fi,f_sm,f_al,f_lv,f_re})
```

### 简单诊断示例

![](img/4876dd46faf0697561fe235299a6bed6_211_0.png)

图 9.3：简单诊断示例；`simple_diagnosis.show()`

这是 Poole 和 Mackworth [2023] 习题 9.1 中的“简单诊断示例”，此处复制为图 9.3。

```python
# 信念网络简单诊断示例（习题 9.3，如图 9.39 所示），出自
# Poole 和 Mackworth 的《人工智能》，2023 http://artint.info

Influenza = Variable("Influenza", boolean, position=(0.4,0.8))
Smokes =    Variable("Smokes", boolean, position=(0.8,0.8))
SoreThroat = Variable("Sore Throat", boolean, position=(0.2,0.5))
HasFever =   Variable("Fever", boolean, position=(0.4,0.5))
Bronchitis = Variable("Bronchitis", boolean, position=(0.6,0.5))
Coughing =   Variable("Coughing", boolean, position=(0.4,0.2))
Wheezing =   Variable("Wheezing", boolean, position=(0.8,0.2))

p_infl = Prob(Influenza,[],[0.95,0.05])
p_smokes = Prob(Smokes,[],[0.8,0.2])
p_sth = Prob(SoreThroat,[Influenza],[[0.999,0.001],[0.7,0.3]])
p_fever = Prob(HasFever,[Influenza],[[0.99,0.05],[0.9,0.1]])
p_bronc = Prob(Bronchitis,[Influenza,Smokes],[[[0.9999, 0.0001], [0.3,
    0.7]], [[0.1, 0.9], [0.01, 0.99]]])
p_cough = Prob(Coughing,[Bronchitis],[[0.93,0.07],[0.2,0.8]])
p_wheeze = Prob(Wheezing,[Bronchitis],[[0.999,0.001],[0.4,0.6]])

simple_diagnosis = BeliefNetwork("Simple Diagnosis",
    {Influenza, Smokes, SoreThroat, HasFever, Bronchitis,
        Coughing, Wheezing},
    {p_infl, p_smokes, p_sth, p_fever, p_bronc, p_cough, p_wheeze})
```

### Pearl 的洒水器示例

![](img/4876dd46faf0697561fe235299a6bed6_212_0.png)

第三个信念网络是 Pearl 的洒水器示例。`bn_sprinkler.show()` 的输出显示在本文档的图 9.4 中。

```python
Season = Variable("Season", ["dry_season","wet_season"],
    position=(0.5,0.9))
Sprinkler = Variable("Sprinkler", ["on","off"], position=(0.9,0.6))
Rained = Variable("Rained", boolean, position=(0.1,0.6))
Grass_wet = Variable("Grass wet", boolean, position=(0.5,0.3))
Grass_shiny = Variable("Grass shiny", boolean, position=(0.1,0))
Shoes_wet = Variable("Shoes wet", boolean, position=(0.9,0))

f_season = Prob(Season,[],{'dry_season':0.5, 'wet_season':0.5})
f_sprinkler = Prob(Sprinkler,[Season],{'dry_season':{'on':0.4,'off':0.6},
                                    'wet_season':{'on':0.01,'off':0.99}})
f_rained = Prob(Rained,[Season],{'dry_season':[0.9,0.1], 'wet_season':
                                 [0.2,0.8]})
f_wet = Prob(Grass_wet,[Sprinkler,Rained], {'on': [[0.1,0.9],[0.01,0.99]],
                                            'off':[[0.99,0.01],[0.3,0.7]]})
f_shiny = Prob(Grass_shiny, [Grass_wet], [[0.95,0.05], [0.3,0.7]])
f_shoes = Prob(Shoes_wet, [Grass_wet], [[0.98,0.02], [0.35,0.65]])

bn_sprinkler = BeliefNetwork("Pearl's Sprinkler Example",
                             {Season, Sprinkler, Rained, Grass_wet, Grass_shiny,
                              Shoes_wet},
                             {f_season, f_sprinkler, f_rained, f_wet, f_shiny,
                              f_shoes})
```

### 二分诊断网络（噪或门）

![](img/4876dd46faf0697561fe235299a6bed6_213_0.png)

图 9.5：一个二分诊断网络

信念网络 `bn_no1` 是一个二分诊断模型，其中疾病是独立的，而症状依赖于疾病，其条件概率分布使用噪或门定义。“二分”意味着它分为两部分；疾病只连接到症状，症状也只连接到疾病。`bn_no1.show()` 的输出显示在本文档的图 9.5 中。

```python
#### 二分诊断网络 ###
Cough = Variable("Cough", boolean, (0.1,0.1))
Fever = Variable("Fever", boolean, (0.5,0.1))
Sneeze = Variable("Sneeze", boolean, (0.9,0.1))
Cold = Variable("Cold",boolean, (0.1,0.9))
Flu = Variable("Flu",boolean, (0.5,0.9))
Covid = Variable("Covid",boolean, (0.9,0.9))

p_cold_no = Prob(Cold,[],[0.9,0.1])
p_flu_no = Prob(Flu,[],[0.95,0.05])
p_covid_no = Prob(Covid,[],[0.99,0.01])

p_cough_no = NoisyOR(Cough, [Cold,Flu,Covid], [0.1, 0.3, 0.2, 0.7])
p_fever_no = NoisyOR(Fever, [ Flu,Covid], [0.01,    0.6, 0.7])
p_sneeze_no = NoisyOR(Sneeze, [Cold,Flu ], [0.05, 0.5, 0.2   ])

bn_no1 = BeliefNetwork("Bipartite Diagnostic Network (noisy-or)",
                       {Cough, Fever, Sneeze, Cold, Flu, Covid},
                       {p_cold_no, p_flu_no, p_covid_no, p_cough_no,
                        p_fever_no, p_sneeze_no})

# 要查看噪或门的条件概率，可以执行：
# print(p_cough_no.to_table())

# 来自“噪或门与逻辑回归对比”框中的示例
# X = Variable("X",boolean)
# w0 = 0.01
# print(NoisyOR(X,[A,B,C,D],[w0, 1-(1-0.05)/(1-w0), 1-(1-0.1)/(1-w0),
#     1-(1-0.2)/(1-w0), 1-(1-0.2)/(1-w0), ]).to_table(given={X:True}))
```

### 使用逻辑回归的二分诊断模型

信念网络 `bn_lr1` 是一个二分诊断模型，其中疾病是独立的，而症状依赖于疾病，其条件概率分布使用逻辑回归定义。它与前一个示例具有相同的图结构（参见图9.5）。当存在零个或一个疾病时，它与前一个示例具有（近似）相同的条件概率。注意，$\text{sigmoid}(-2.2) \approx 0.1$。

```python
p_cold_lr = Prob(Cold,[],[0.9,0.1])
p_flu_lr = Prob(Flu,[],[0.95,0.05])
p_covid_lr = Prob(Covid,[],[0.99,0.01])

p_cough_lr = LogisticRegression(Cough, [Cold,Flu,Covid], [-2.2, 1.67,
    1.26, 3.19])
```

## 9.5 推理方法

每种推理方法都实现了查询方法，该方法根据一组 {变量 : 值} 的观测字典，计算一个变量的后验概率。这些方法是可显示的（`Displayable`），因为它们实现了当前基于文本的显示方法。

```python
from display import Displayable
from probExamples import bn_4ch, B, D

class InferenceMethod(Displayable):
    """The abstract class of graphical model inference methods"""
    method_name = "unnamed" # each method should have a method name

    def __init__(self,gm=None):
        self.gm = gm

    def query(self, qvar, obs={}):
        """returns a {value:prob} dictionary for the query variable"""
        raise NotImplementedError("InferenceMethod query") # abstract method
```

我们使用 `bn_4ch` 作为测试用例，特别是计算 `P(B | D = true)`。这需要一个错误阈值，尤其是对于近似方法，默认阈值可能过于精确。

```python
def testIM(self, threshold=0.0000000001):
    solver = self(bn_4ch)
    res = solver.query(B, {D:True})
    correct_answer = 0.429632380245
    assert correct_answer-threshold < res[True] < \
        correct_answer+threshold, \
        f"value {res[True]} not in desired range for \
        {self.method_name}"
    print(f"Unit test passed for {self.method_name}.")
```

## 9.5.1 显示后验分布

`show_post` 方法绘制所有变量的后验分布。图 9.6 展示了在加载 `probRC.py`（见下文）后运行 `bn_reportRC.show_post({Report:True})` 的结果。

```python
def show_post(self, obs={}, num_format="{:.3f}", fontsize=10,
    facecolor='orange'):
    """draws the graphical model conditioned on observations obs
    num_format is number format (allows for more or less precision)
    fontsize gives size of the text
    facecolor gives the color of the nodes
    """
    plt.ion()  # interactive
    ax = plt.figure().gca()
    ax.set_axis_off()
    plt.title(self.gm.title+" observed: "+str(obs), fontsize=fontsize)
    bbox = dict(boxstyle="round4,pad=1.0,roundning_size=0.5",
            facecolor=facecolor)
    vartext = {} # variable:text dictionary
    for var in self.gm.variables: #reversed(self.gm.topological_sort()):
        if var in obs:
            text = var.name + "=" + str(obs[var])
        else:
            distn = self.query(var, obs=obs)
            text = var.name + "\n" + "\n".join(str(d)+":\n"+num_format.format(v) for (d,v) in distn.items())
        vartext[var] = text
    # Draw arcs
    for par in self.gm.var2parents[var]:
        ax.annotate(text, par.position, xytext=var.position,
                arrowprops={'arrowstyle':'<-'},bbox=bbox,
                ha='center', va='center',
                fontsize=fontsize)
    for var in self.gm.variables:
        x,y = var.position
```

## 9.6 朴素搜索
