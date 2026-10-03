
# 15.2 统一

```python
unifdisp = Var(None) # 用于显示

def unify(t1,t2):
    e = [(t1,t2)]
    s = {} # 空字典
    while e:
        (a,b) = e.pop()
        unifdisp.display(2,f"统一 {(a,b)}, e={e},s={s}")
        if a != b:
            if isinstance(a,Var):
                e = apply(e,{a:b})
                s = apply(s,{a:b})
                s[a]=b
            elif isinstance(b,Var):
                e = apply(e,{b:a})
                s = apply(s,{b:a})
                s[b]=a
            elif isinstance(a,Atom) and isinstance(b,Atom) and \
                    a.name==b.name and len(a.args)==len(b.args):
                e += zip(a.args,b.args)
            elif isinstance(a,(list,tuple)) and isinstance(b,(list,tuple)) \
                    and len(a)==len(b):
                e += zip(a,b)
            else:
                return False
    return s

def apply(e,sub):
    """e 是一个表达式
    sub 是一个 {var:val} 字典
    返回 e，其中所有 var 的出现都被 val 替换"""
    if isinstance(e,Var) and e in sub:
        return sub[e]
    if isinstance(e,Atom):
        return Atom(e.name, apply(e.args,sub))
    if isinstance(e,list):
        return [apply(a,sub) for a in e]
    if isinstance(e,tuple):
        return tuple(apply(a,sub) for a in e)
    if isinstance(e,dict):
        return {k:apply(v,sub) for (k,v) in e.items()}
    else:
        return e
```

## 测试用例

```python
# unidisp.max_display_level = 2 # 显示跟踪
e1 = Atom('p',[Var('X'),Var('Y'),Var('Y')])
e2 = Atom('p',['a',Var('Z'),'b'])
# apply(e1,{Var('Y'):'b'})
# unify(e1,e2)
e3 = Atom('p',['a',Var('Y'),Var('Y')])
e4 = Atom('p',[Var('Z'),Var('Z'),'b'])
# unify(e3,e4)
```

# 15.3 知识库

以下内容修改了第5.1节的`KB`，使得子句索引仅基于子句头部的谓词符号。

```python
class KB(logicProblem.KB):
    """一阶知识库。
    唯一改变的是索引，改为基于头部的名称进行索引。"""

    def add_clause(self, c):
        """将子句 c 添加到子句字典中"""
        if c.head.name in self.atom_to_clauses:
            self.atom_to_clauses[c.head.name].append(c)
        else:
            self.atom_to_clauses[c.head.name] = [c]
```

`simp_KB` 是 Poole 和 Mackworth [2023] 第15.1图的简单知识库。

```python
from logicRelation import Var, Atom, Clause, KB

simp_KB = KB([
    Clause(Atom('in',['kim','r123'])),
    Clause(Atom('part_of',['r123','cs_building'])),
    Clause(Atom('in',[Var('X'),Var('Y')]),
              [Atom('part_of',[Var('Z'),Var('Y')]),
              Atom('in',[Var('X'),Var('Z')])])
])
```

`elect_KB` 是 Poole 和 Mackworth [2023] 第15.11例中描述的家庭电气系统的知识库的关系版本。

```python
# 定义缩写以使子句更易读：
def lit(x): return Atom('lit',[x])
def light(x): return Atom('light',[x])
def ok(x): return Atom('ok',[x])
def live(x): return Atom('live',[x])
def connected_to(x,y): return Atom('connected_to',[x,y])
def up(x): return Atom('up',[x])
def down(x): return Atom('down',[x])

L = Var('L')
W = Var('W')
W1 = Var('W1')

elect_KB = KB([
    # lit(L) 在灯 L 点亮时为真。
    Clause(lit(L),
           [light(L),
            ok(L),
            live(L)]),

    # live(W) 在 W 是带电（即电流将流过它）时为真。
    Clause(live(W),
           [connected_to(W,W1),
            live(W1)]),

    Clause(live('outside')),

    # light(L) 在 L 是一盏灯时为真。
    Clause(light('l1')),
    Clause(light('l2')),

    # connected_to(W0,W1) 在 W0 与 W1 连接使得电流将从 W1 流向 W0 时为真。
    Clause(connected_to('l1','w0')),
    Clause(connected_to('w0','w1'),
           [ up('s2'), ok('s2')]),
    Clause(connected_to('w0','w2'),
           [ down('s2'), ok('s2')]),
    Clause(connected_to('w1','w3'),
           [ up('s1'), ok('s1')]),
    Clause(connected_to('w2','w3'),
           [ down('s1'), ok('s1')]),
    Clause(connected_to('l2','w4')),
    Clause(connected_to('w4','w3'),
           [ up('s3'), ok('s3')]),
    Clause(connected_to('p1','w3')),
    Clause(connected_to('w3','w5'),
           [ ok('cb1')]),
    Clause(connected_to('p2','w6')),
    Clause(connected_to('w6','w5'),
           [ ok('cb2')]),
    Clause(connected_to('w5','outside'),
           [ ok('outside_connection')]),

    # up(S) 在开关 S 向上时为真。
    # down(S) 在开关 S 向下时为真。
    Clause(down('s1')),
    Clause(up('s2')),
    Clause(up('s3')),

    # ok(L) 在 K 工作正常时为真。所有组件均正常：
    Clause(ok(L)),
])
```

# 15.4 自顶向下证明过程

自顶向下证明过程定义在 Poole 和 Mackworth [2023] 第15.5.4节，并在图15.5中展示。它类似于第5.3节中定义的`prove`。它实现了迭代器接口，以便答案可以逐个生成（或放入列表），并返回答案。为了实现“选择”，它会循环遍历所有备选方案，并*逐个产生*（返回）成功的证明。

```python
_logicRelation.py — (续)

def ask(self, query):
    """self 是当前的 KB
    query 是需要证明的原子列表
    生成 {variable:value} 字典"""

    qvars = list(log_vars(query, set()))
    for ans in self.prove(qvars, query):
        yield {x:v for (x,v) in zip(qvars,ans)}

def ask_all(self, query):
    """返回给定 KB 对查询的所有答案列表"""
    return list(self.ask(query))

def ask_one(self, query):
    """返回给定 KB 对查询的一个答案，如果没有答案则返回 None"""
    for ans in self.ask(query):
        return ans

def prove(self, ans, ans_body, indent=""):
    """枚举 ans_body 的证明
    ans_body 是需要证明的原子列表
    ans 是查询变量的值列表
    """
    self.display(2,indent,f"(yes({ans}) <-"," & ".join(str(a) for a in ans_body))
    if ans_body==[]:
        yield ans
    else:
        selected, remaining = self.select_atom(ans_body)
        if self.built_in(selected):
            yield from self.eval_built_in(ans, selected, remaining,
                                           indent)
        else:
            for chosen_clause in self.atom_to_clauses[selected.name]:
                clause = chosen_clause.rename() # 重命名变量
                sub = unify(selected, clause.head)
                if sub is not False:
                    self.display(3,indent,"KB.prove: selected=",
                               selected, "clause=",clause,"sub=", sub)
                    resans = apply(ans,sub)
                    new_ans_body = apply(clause.body+remaining, sub)
                    yield from self.prove(resans, new_ans_body, indent+"")

def select_atom(self,lst):
    """给定原子列表，返回 (选中的原子, 剩余的原子)"""
    return lst[0],lst[1:]

def built_in(self,atom):
    return atom.name in ['lt','triple']

def eval_built_in(self,ans, selected, remaining, indent):
    if selected.name == 'lt': # 小于
        [a1,a2] = selected.args
        if a1 < a2:
            yield from self.prove(ans, remaining, indent+" ")
    if selected.name == 'triple': # 使用三元组存储 (AIFCA 第16章)
        yield from self.eval_triple(ans, selected, remaining, indent)
```

`relnExamples.py` — (续)
