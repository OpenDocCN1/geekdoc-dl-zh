
## 9. 不确定性推理

### 9.9 随机模拟

#### 9.9.1 从离散分布中采样

方法`sample_one`从一个（可能未归一化的）分布中生成单个样本。`dist`是一个`{值 : 权重}`的字典，其中权重 ≥ 0。它返回一个值，其概率与其权重成正比。

```python
import random
from probGraphicalModels import InferenceMethod
def sample_one(dist):
    """从归一化分布 dist 中返回单个样本的索引。"""
    rand = random.random() * sum(dist.values())
    cum = 0  # 累积权重
    for v in dist:
        cum += dist[v]
        if cum > rand:
            return v
```

如果我们想生成多个样本，重复调用`sample_one`可能效率不高。如果想生成*n*个样本，且分布定义在*m*个值上，`sample_one`的时间复杂度为*O(mn)*。如果*m*和*n*的量级相近，我们可以做得更好。

方法`sample_multiple`从`dist`定义的分布中生成多个样本，其中`dist`是一个`{值 : 权重}`的字典，其中*权重* ≥ 0且权重不全为零。它返回一个长度为`num_samples`的值列表，每个样本根据其权重成比例地被选中。

该方法生成所有随机数，对它们进行排序，然后遍历分布一次，保存选中的样本。

```python
def sample_multiple(dist, num_samples):
    """返回使用分布 dist 选出的 num_samples 个值的列表。
    dist 是一个 {值:权重} 字典，无需归一化。
    """
    total = sum(dist.values())
    rands = sorted(random.random() * total for i in range(num_samples))
    result = []
    dist_items = list(dist.items())
    cum = dist_items[0][1] # 累积和
    index = 0
    for r in rands:
        while r > cum:
            index += 1
            cum += dist_items[index][1]
        result.append(dist_items[index][0])
    return result
```

#### 练习 9.1

以下 4 种生成*n*个样本的方法的时间和空间复杂度是多少，其中*m*是`dist`的长度：

- (a) 调用`sample_one`*n*次
- (b) `sample_multiple`
- (c) 创建累积分布（选择如何表示它），并对每个随机数执行二分搜索以确定与之关联的样本。
- (d) 对每个*i* ∈ *range(n)*，在范围 [*i/n*, (*i* + 1)/*n*) 内选择一个随机数，其中*n*是样本数。使用这些作为选择粒子的随机数。（这会得到随机样本吗？）

对于每种方法，建议在何种情况下它可能是最佳方法。

`test_sampling`方法可用于从多个样本中生成统计数据。了解变异性如何随样本数量变化很有用。尝试用于少量样本和大量样本。

```python
def test_sampling(dist, num_samples):
    """给定一个分布 dist，抽取 num_samples 个样本并返回生成的计数结果。"""
    result = {v:0 for v in dist}
    for v in sample_multiple(dist, num_samples):
        result[v] += 1
    return result

# 多次尝试以下查询：
# test_sampling({1:1, 2:2, 3:3, 4:4}, 100)
# test_sampling({1:1, 2:2, 3:3, 4:4}, 100000)
```

#### 9.9.2 信念网络推理的采样方法

*采样推理方法 (SamplingInferenceMethod)* 是一种*推理方法 (InferenceMethod)*，但其查询方法还接受样本数量和样本顺序（因子的排序）作为参数。最初的方法假设是信念网络（而非无向图模型）。

```python
class SamplingInferenceMethod(InferenceMethod):
    """基于采样的信念网络推理方法的抽象类"""

    def __init__(self, gm=None):
        InferenceMethod.__init__(self, gm)

    def query(self, qvar, obs={}, number_samples=1000, sample_order=None):
        raise NotImplementedError("SamplingInferenceMethod query") # 抽象方法
```

#### 9.9.3 拒绝采样

```python
class RejectionSampling(SamplingInferenceMethod):
    """使用拒绝采样查询图模型的类。
    gm 是要查询的信念网络。
    """
    method_name = "拒绝采样"
```

```python
def __init__(self, gm=None):
    SamplingInferenceMethod.__init__(self, gm)

def query(self, qvar, obs={}, number_samples=1000, sample_order=None):
    """计算 P(qvar | obs)，其中
    qvar 是一个变量。
    obs 是一个 {变量:值} 的字典。
    sample_order 是一个变量列表，其中父变量排在子变量之前。
    """
    if sample_order is None:
        sample_order = self.gm.topological_sort()
    self.display(2, *sample_order, sep="\t")
    counts = {val: 0 for val in qvar.domain}
    for i in range(number_samples):
        rejected = False
        sample = {}
        for nvar in sample_order:
            fac = self.gm.var2cpt[nvar]  # 包含 nvar 作为子变量的因子
            val = sample_one({v: fac.get_value({**sample, nvar: v}) for v
                              in nvar.domain})
            self.display(2, val, end="\t")
            if nvar in obs and obs[nvar] != val:
                rejected = True
                self.display(2, "Rejected")
                break
            sample[nvar] = val
        if not rejected:
            counts[sample[qvar]] += 1
            self.display(2, "Accepted")
    tot = sum(counts.values())
    # 除了分布，我们还包括原始计数
    dist = {c: v/tot if tot > 0 else 1/len(qvar.domain) for (c, v) in
            counts.items()}
    dist["raw_counts"] = counts
    return dist
```

#### 9.9.4 似然加权

似然加权为每个样本包含一个权重。它不基于观测拒绝样本，而是根据观测的概率成比例地改变样本的权重。这个权重成为了变量本应被拒绝的概率。

```python
class LikelihoodWeighting(SamplingInferenceMethod):
    """使用似然加权查询图模型的类。

    gm 是要查询的信念网络
    """
    method_name = "likelihood weighting"

    def __init__(self, gm=None):
        SamplingInferenceMethod.__init__(self, gm)

    def query(self, qvar, obs={}, number_samples=1000, sample_order=None):
        """计算 P(qvar | obs)，其中
        qvar 是一个变量。
        obs 是一个 {变量:值} 的字典。
        sample_order 是一个因子列表，其中定义父变量的因子排在子变量因子之前。
        """
        if sample_order is None:
            sample_order = self.gm.topological_sort()
        self.display(2, *[v for v in sample_order
                         if v not in obs], sep="\t")
        counts = {val: 0 for val in qvar.domain}
        for i in range(number_samples):
            sample = {}
            weight = 1.0
            for nvar in sample_order:
                fac = self.gm.var2cpt[nvar]
                if nvar in obs:
                    sample[nvar] = obs[nvar]
                    weight *= fac.get_value(sample)
                else:
                    val = sample_one({v: fac.get_value({**sample, nvar: v}) for
                                      v in nvar.domain})
                    self.display(2, val, end="\t")
                    sample[nvar] = val
            counts[sample[qvar]] += weight
            self.display(2, weight)
        tot = sum(counts.values())
        # 除了分布，我们还包括原始计数
        dist = {c: v/tot for (c, v) in counts.items()}
        dist["raw_counts"] = counts
        return dist
```

**练习 9.2** 修改这个算法，使其使用建议分布进行**重要性采样**。它需要使用一个不同的分布来采样`sample_one`，然后更新当前样本的权重。为测试，使用一个仅对部分变量指定概率的建议分布（算法在其他情况下使用网络的概率）。

#### 9.9.5 粒子滤波

在此实现中，一个粒子是一个`{变量 : 值}`的字典。因为向字典添加新值涉及副作用，所以在重采样期间需要复制字典。

```python
from probExamples import bn_report, Alarm, Fire, Leaving, Report, Smoke, Tamper
bn_reportv = VE(bn_report) # 使用变量消除回答查询
## bn_reportv.query(Tamper, {})
## InferenceMethod.max_display_level = 0 # 显示无详细信息
## bn_reportv.query(Leaving, {})
## bn_reportv.query(Tamper, {}, elim_order=[Smoke, Report, Leaving, Alarm, Fire])
## bn_reportv.query(Tamper, {Report:True})
## bn_reportv.query(Tamper, {Report:True, Smoke:False})
```

```python
from probExamples import bn_sprinkler, Season, Sprinkler, Rained,
       Grass_wet, Grass_shiny, Shoes_wet
bn_sprinklerv = VE(bn_sprinkler)
## bn_sprinklerv.query(Shoes_wet, {})
## bn_sprinklerv.query(Shoes_wet, {Rained:True})
## bn_sprinklerv.query(Shoes_wet, {Grass_shiny:True})
## bn_sprinklerv.query(Shoes_wet, {Grass_shiny:False, Rained:True})
```

```python
from probExamples import bn_lr1, Cough, Fever, Sneeze, Cold, Flu, Covid
vediag = VE(bn_lr1)
## vediag.query(Cough, {})
## vediag.query(Cold, {Cough:1, Sneeze:0, Fever:1})
## vediag.query(Flu, {Cough:0, Sneeze:1, Fever:1})
## vediag.query(Covid, {Cough:1, Sneeze:0, Fever:1})
## vediag.query(Covid, {Cough:1, Sneeze:0, Fever:1, Flu:0})
## vediag.query(Covid, {Cough:1, Sneeze:0, Fever:1, Flu:1})
```

```python
if __name__ == "__main__":
   InferenceMethod.testIM(VE)
```
