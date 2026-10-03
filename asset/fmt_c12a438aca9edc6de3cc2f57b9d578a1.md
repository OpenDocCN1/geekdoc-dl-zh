
正如我们已经提到的，Shapley 值在博弈论中有深厚的理论基础，这是许多其他解释方法所缺乏的。在 Scott Lundberg 等人的原始基础论文和后续工作中（Lundberg & Lee, 2016; Lundberg & Lee, 2017），Shapley 解释具有两个重要特性：

(s.1) 它们是**可加的**，因此我们可以将待解释的量分配到各个特征上

$$g(\mathbf{x}) = \phi_0 + \sum_{i=1}^M \phi_i = \text{一个常数贡献 + 每个特征重要性的总和}$$

其中 $\phi_i$ 是模型每个特征的贡献，$\phi_0$ 与特征无关。

(s.2) 它们是**一致的**，或者我们可以说*单调的*，即如果特征 $x_i$ 对模型的影响大于另一个特征 $x_j$，那么 $\phi_i > \phi_j$。

已经证明，Shapley 值是唯一的，即它们是唯一可能同时具有特性 (s.1) 和 (s.2) 的解释。这赋予了该方法巨大的吸引力。

那么，它们是如何实现的呢？Shapley 值的公式是：

$$\phi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{(M - |S| - 1)! |S|!}{M!} \left[ f_X(S \cup \{i\}) - f_X(S) \right] \quad (4.1)$$

这里我们对所有不包含我们正在研究的特征 $i$ 的可能特征子集 $S$ 求和。因此 $f_X(S)$ 是给定特征子集 $S$ 的期望输出，而 $f_X(S \cup i) - f_X(S)$ 就是添加特征 $i$ 所带来的贡献。

组合数是一个权重因子，它考虑了创建特征子集的多种方式。

#### 4.3.2 如何计算 Shapley 值

等等！我们如何在不使用某些特征的情况下评估 f？我们必须使用一些背景信息，用虚构的值来评估 f，以替代我们正在研究的特征。这不是一件小事，通常，我们会使用一些数据分布，或者给方法提供一个背景数据集以进行随机采样。

不包括特征 i 的可能特征子集数量是 $2^{N-1}$，其中 $N$ 是特征总数，因此它随着特征数量的增加而快速增长。

对于大量特征，标准计算实际上过于耗时，因此我们只能考虑通过蒙特卡洛（随机）方法进行近似估计。

Lundberg 的工作，在 SHAP 库中实现，为我们展示了其他有吸引力的解决方案（和加速方法）。

**KernelShap** 我们在上一节中使用过，它是一个模型无关的**近似**线性近似，适用于你可能训练的任何模型。

**TreeShap** 不是模型无关的，因为它只适用于基于树的模型（包括提升树），但它以*线性*时间运行，甚至是对 Shapley 值的**精确**计算，而非近似。

还有一些针对**深度神经网络**的特定方法，我们将在下一章中看到它们。

#### 4.3.3 局部线性代理模型 (LIME)

KernelShap 背后的思想是为解释模型 $g$ 构建一个局部代理模型。代理模型是模型的有效近似：一个可以给出与模型近似相同结果的模型重构。局部代理模型将在给定样本附近的值上近似真实模型。

正如我们已经看到的，局部解释模型比全局模型更强大。它可以回答客户的问题“为什么我的贷款被拒绝？”，通过探测模型对客户数据微小变化给出的所有答案。从技术上讲，它为模型的每个实例提供不同的解释。

上一小节中的可加性要求 (s.1) 迫使我们使用局部线性模型。这实际上是一个极好的主意，因为我们知道线性模型本质上是可解释的。因此，KernelShap 与另一种著名的模型无关技术 LIME 并没有太大区别。

Ribeiro 等人（2016）提出的原始 LIME 的想法（如我们所说，LIME 代表局部可解释模型无关解释）是通过重复调用训练好的模型 $f$ 来找到一个代理线性模型。假设 $f$ 是一个分类器：值 $f(x)$ 是实例 $x$ 属于某个类别的概率（图 4.9）。

为了构建线性模型 $g$，我们向 $x$ 添加一些高斯噪声以获得一些新的扰动点，比如 $z_1, z_2, z_3, \dots$ 我们在这些新实例上调用模型 $f$ 以获得新的类别概率 $f(z_1), f(z_2), f(z_3)\dots$ 最后，我们在这些新实例上训练一个线性模型 $g$，要求是距离较远的点权重较低，使用权重随距离指数衰减。

这个过程可以用一个关于 $g$ 参数的损失函数来描述，包含两项：

$$\text{Loss}(g) = L(f, \pi, g) + \Omega(g)$$

$L(f, \pi, g)$ 是通常的实例值 $f(z_i)$ 与代理模型 $g$ 之间平方差的总和，这是损失函数所期望的。但在这里，它乘以了一个正权重因子 $\pi$，该因子随与原始实例 x 的距离增加而减小。

在 LIME 中，$\pi$ 通常是一个递减的指数函数。

新项 $\Omega(g)$ 是 Lasso 正则化，以获得稀疏表示。我们可以改变 $\Omega(g)$ 来减少解释的维度，例如只保留 K 个非零特征。

当我们只限制在少数几个非零特征上（而不失去解释的保真度）时，我们增加了简洁性，从而提高了可解释性。

事实上，在文献中，我们通常将实例 $x$（它像模型 $f$ 的所有特征一样）与其可解释的类比 $x'$ 区分开来，其中只考虑有意义的特征。

回想一下我们在第一章已经看到的狼的图片。在这种情况下，$x$ 是一个包含所有像素值（三种颜色）的矩阵，而 $x'$ 只是选定的有雪的区域（图 4.10）。

#### 4.3.4 KernelSHAP 是 LIME 的一种独特形式

现在我们已经了解了线性代理模型是如何构建的。

我们可以陈述以下显著特性：KernelShap 是唯一能给出 Shapley 值的初始模型 f 的局部线性代理解释模型 g。

在 KernelShap 中，我们使用 LIME 损失，但使用权重“距离” $\pi$，该距离计算我们在 Shapley 公式 (4.1) 中使用的特征子集数量。

因此，事实上，KernelShap 是 LIME 的一种特殊类型。

我们最后展示并强调 SHAP 的一个优势。

Shapley 值都具有相同的维度（例如美元），即使相应的特征不是。因此，我们可以有效地将 Shapley 值本身用作另一个模型的新特征，而无需使用归一化。或者我们可以分组

图 4.10 为什么你说这是一只狼？因为我们有雪！（Ribeiro 等人，2016）

表 4.6 SHAP 的解释特性评估

| 特性 | 评估 |
| :--- | :--- |
| 完整性 | 我们专注于解释单个预测，我们无法洞察 ML 模型的内部机制 |
| 表达能力 | 对单个预测具有强大的表达能力，这正是可解释人工智能（XAI）通常所要求的 |
| 透明度 | 低，我们无法洞察模型内部 |
| 可移植性 | 高，该方法不依赖于 ML 模型的规格来解释预测。 |
| 算法复杂度 | 中等，SHAP 易于实现，但要完全理解其底层概念并不那么容易。 |
| 可理解性 | 人类可理解的解释水平良好，生成的图表非常强大。 |

在快速、实用的方法之后，我们将深入理解 Shapley 值的数学基础，并了解 SHAP 库及其为我们提供的各种算法。

利用样本的Shapley解释相似性将不同的样本组合在一起。从技术上讲，Shapley值是优美的特征提取器。SHAP库甚至包含了两个专门用于解释深度神经网络的模型，我们将在下一章中看到它们。

### 4.4 KernelSHAP与交互作用

#### 4.4.1 纽约出租车场景

让我们从处理Kaggle纽约出租车数据集（Kaggle, 2020）的场景开始。目标是根据上车地点和下车地点预测纽约出租车的车费。这个估算非常基础，仅考虑了两个位置之间的距离。我们将更深入地重新审视SHAP，重点关注特征交互作用。此外，我们将假设一个对及时解释至关重要的要求，为了帮助达到这个性能目标，我们将记录预测时间。

#### 4.4.2 初步分析与模型训练

让我们打开文件

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from lightgbm import LGBMRegressor  #A
from sklearn.model_selection import train_test_split
from sklearn.metrics import r2_score

from sklearn.inspection import permutation_importance #A

# Data preprocessing.
data =  pd.read_csv("./smalltrain.csv", nrows=50000)

#A We will use Sklearn
```

现在我们过滤异常值并训练一个梯度提升模型

```python
data = data.query('pickup_latitude > 40.7 and pickup_latitude < 40.8 and ' +
'dropoff_latitude > 40.7 and dropoff_latitude < 40.8 and ' +
'pickup_longitude > -74 and pickup_longitude < -73.9 and ' +
'dropoff_longitude > -74 and dropoff_longitude < -73.9 and ' +
'fare_amount > 0'
)

y = data.fare_amount

base_features = ['pickup_longitude',
                 'pickup_latitude',
                 'dropoff_longitude',
                 'dropoff_latitude',
                 'passenger_count']

X = data[base_features]

X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.5, random_state=1111)

# Train with LGBM Regressor
reg = LGBMRegressor( importance_type='split', random_state=42, num_leaves=120) #B

reg.fit(X_train, y_train)
print(r2_score(y_train,reg.predict(X_train)))
print(r2_score(y_test,reg.predict(X_test)))
```

#A 我们将训练一个LGBM回归器。注意LGBM是一个基于树的模型。

#B 这里我们训练LGBM回归器

**我们得到的准确度为**

```
0.6872889587581943 train
0.4777749929850299 test
```

这不是一个好模型，因为R2分数相当低，而且我们可以说它甚至过拟合了，因为训练集上的分数明显大于测试集上的分数。

我们可以计算通常的排列重要性

```python
# Getting permutation importance.
result = permutation_importance(reg, X_test, y_test, n_repeats=10, random_state=42)
perm_sorted_idx = result.importances_mean.argsort()

# Visualize two variable importance plots.
fig, ax1= plt.subplots(1, 1, figsize=(12, 5))

ax1.title.set_text('Permutation Importance')
ax1.boxplot(result.importances[perm_sorted_idx].T, vert=False,
            labels=X_test.columns[perm_sorted_idx])

fig.tight_layout()
plt.show()
```

正如我们已经看到的，排列重要性向我们展示了对损失函数有重大影响的特征，如图4.11的y轴所示。

现在我们在两个最重要的特征（根据排列重要性）之间制作一个“交互PDP”图

```python
print('Computing partial dependence plots...')
from sklearn.inspection import plot_partial_dependence
import time

tic = time.time()
fig, ax = plt.subplots(figsize=(5, 5))
plot_partial_dependence(reg, X_test, [(X_test.columns[0],X_test.columns[3])],
n_jobs=3, grid_resolution=20,ax=ax)
print("done in {:.3f}s".format(time.time() - tic))
ax.set_title('Partial dependence of NY taxi fare data - 2D')
plt.show()
```

输出为

```
Computing partial dependence plots...
done in 21.406s
```

同样，图4.12可以向我们展示这两个特征是如何协同作用的。

当两个特征不交互时，我们可以写成 $f(x) = f_j(x_j) + f_i(x_i)$，因此每个特征独立于其他特征做出贡献。而这张图向我们展示了一种复杂的交互行为，类似于“全场最佳球员”场景。

#### 4.4.3 使用KernelShap使模型可解释

现在我们使用SHAP库寻找局部解释

```python
import shap
tic = time.time()
background=shap.kmeans(X_train, 10) #A

explainer = shap.KernelExplainer(reg.predict, background) #B
shap_values = explainer.shap_values(X_test, nsamples=20)
print("done in {:.3f}s".format(time.time() - tic))
```

#A 我们需要背景信息。为了速度，我们将背景总结为K=10个样本

#B 使用KernelSHAP

为了加速模型创建，我们使用了一个小技巧，而不是传递一大组样本作为背景，我们使用k-means将示例集减少到只有十个有意义的质心。尽管如此，模型创建在我们的机器上仍然花费了**115.090秒**。

正如本节开头所介绍的，在这个场景中，我们假设解释应该尽可能快地可用。KernelShap计算对于速度至关重要的任务来说太慢了。我们稍后将看到如何提高性能。

#### 4.4.4 特征交互作用

现在，作为参考，使用我们训练好的SHAP模型，我们可以使用SHAP进行特征重要性和部分依赖图分析（图4.13）。

```python
# Variable importance-like plot.
shap.summary_plot(shap_values, X_test, plot_type="bar")

shap.dependence_plot("pickup_latitude", shap_values, X_test) #A
```

#A 让我们用SHAP制作一个类似PDP的图

这里每个点都是一个不同的样本（图4.14）。在左侧垂直轴上，我们有该样本对于特征pickup_latitude的SHAP值，在水平轴上是pickup_latitude的值。模型自动找到最可能与“pickup_latitude”交互的特征，并使用这些特征为点着色。在右侧垂直轴上，我们读到交互特征是dropoff_latitude。

如果这两个特征不交互，整体着色将是均匀分布的，或者不同颜色的阴影不会相交。

相反，我们看到一个明确的模式，其中的交集向我们展示了一个相关的交互作用。这张图大致显示的是，当dropoff_latitude较低（纽约市的下城区）时，pickup_latitude对预测的贡献（即pickup_latitude的Shap值）会增加费用。而当dropoff_latitude较高时，pickup_latitude对费用的贡献似乎随着pickup_latitude变量的增加而减少。事实上，特征dropoff_latitude正在改变pickup_latitude特征对费用的贡献方式。

### 4.5 用于提升树的更快SHAP

如前所述，TreeSHAP包含一个用于基于树模型的更快算法，包括上一节使用的LightGBM模型。除了速度之外，TreeSHAP还提供精确的Shapley值计算。

#### 4.5.1 使用TreeShap

这里的想法是在每个节点计算Shapley值，作为分支Shapley贡献的加权平均值。该算法巧妙地重用先前的值来收集结果，甚至可以从树结构中估计背景贡献。

显然，TreeShap不再像KernelShap那样是模型无关的，因为它使用了模型的内部结构，但我们在计算速度和精度方面都有了一个极好的权衡。

因此，让我们在之前的同一个提升模型上重新训练，使用TreeShap而不是KernelShap，以满足缩短提供解释时间的要求。
