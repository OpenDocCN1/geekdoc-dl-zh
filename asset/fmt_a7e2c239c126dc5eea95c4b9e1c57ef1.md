
# 数据预览

```
9996 -0.021760 -0.040991 0.081487 -0.017605 0.275468 -0.040571 0

9997 -0.009408 -0.038734 -0.250595 -0.005232 -0.463932 -0.040395 0

9998 -0.005170 -0.022103 -0.298745 -0.013596 -0.194810 -0.043671 0

9999 -0.023124 -0.015060 -0.029375 -0.018460 0.503620 -0.017615 0
```

[10000 行 x 65 列]

```python
{i.split("\xa0- ")[0]:i.split("\xa0- ")[1] for i in fields["Data fields"].tolist()}
```

```python
{'attr1': '净利润 / 总资产',
 'attr2': '总负债 / 总资产',
 'attr3': '营运资本 / 总资产',
 'attr4': '流动资产 / 短期负债',
 'attr5': '[(现金 + 短期证券 + 应收账款 - 短期负债) / (营业费用 - 折旧)] * 365',
 'attr6': '留存收益 / 总资产',
 'attr7': '息税前利润 / 总资产',
 'attr8': '股权账面价值 / 总负债',
 'attr9': '销售额 / 总资产',
 'attr10': '股权 / 总资产',
 'attr11': '(毛利润 + 非经常性项目 + 财务费用) / 总资产',
 'attr12': '毛利润 / 短期负债',
 'attr13': '(毛利润 + 折旧) / 销售额',
 'attr14': '(毛利润 + 利息) / 总资产',
 'attr15': '(总负债 * 365) / (毛利润 + 折旧)',
 'attr16': '(毛利润 + 折旧) / 总负债',
 'attr17': '总资产 / 总负债',
 'attr18': '毛利润 / 总资产',
 'attr19': '毛利润 / 销售额',
 'attr20': '(存货 * 365) / 销售额',
 'attr21': '销售额 (n) / 销售额 (n-1)',
 'attr22': '营业活动利润 / 总资产',
 'attr23': '净利润 / 销售额',
 'attr24': '毛利润 (3年) / 总资产',
 'attr25': '(股权 - 股本) / 总资产',
 'attr26': '(净利润 + 折旧) / 总负债',
 'attr27': '营业活动利润 / 财务费用',
 'attr28': '营运资本 / 固定资产',
 'attr29': '总资产的对数',
 'attr30': '(总负债 - 现金) / 销售额',
 'attr31': '(毛利润 + 利息) / 销售额',
 'attr32': '(流动负债 * 365) / 产品销售成本',
 'attr33': '营业费用 / 短期负债',
 'attr34': '营业费用 / 总负债',
 'attr35': '销售利润 / 总资产',
 'attr36': '总销售额 / 总资产',
 'attr37': '(流动资产 - 存货) / 长期负债',
 'attr38': '固定资本 / 总资产',
 'attr39': '销售利润 / 销售额',
 'attr40': '(流动资产 - 存货 - 应收账款) / 短期负债',
 'attr41': '总负债 / ((营业活动利润 + 折旧) * (12/365))',
 'attr42': '营业活动利润 / 销售额',
 'attr43': '应收账款周转天数 + 存货周转天数',
 'attr44': '(应收账款 * 365) / 销售额',
 'attr45': '净利润 / 存货',
 'attr46': '(流动资产 - 存货) / 短期负债',
 'attr47': '(存货 * 365) / 产品销售成本',
 'attr48': 'EBITDA (营业活动利润 - 折旧) / 总资产',
 'attr49': 'EBITDA (营业活动利润 - 折旧) / 销售额',
 'attr50': '流动资产 / 总负债',
 'attr51': '短期负债 / 总资产',
 'attr52': '(短期负债 * 365) / 产品销售成本)',
 'attr53': '股权 / 固定资产',
 'attr54': '固定资本 / 固定资产',
 'attr55': '营运资本',
 'attr56': '(销售额 - 产品销售成本) / 销售额',
 'attr57': '(流动资产 - 存货 - 短期负债) / (销售额 - 毛利润 - 折旧)',
 'attr58': '总成本 / 总销售额',
 'attr59': '长期负债 / 股权',
 'attr60': '销售额 / 存货',
 'attr61': '销售额 / 应收账款',
 'attr62': '(短期负债 * 365) / 销售额',
 'attr63': '销售额 / 短期负债',
 'attr64': '销售额 / 固定资产',
 'class': '响应变量 Y: 0 = 未破产; 1 = 破产'}
```

然后让我们可视化类别计数。

```python
pd.value_counts(df["class"]).plot.bar()
```

![](img/7fe4c7494eebae2dfeaabc0a979afc60_291_0.png)

将数据拆分为训练集和测试集。

```python
train = df[:int(0.8*(len(df)))]
test = df[int(0.8*(len(df))):]
```

分别可视化训练集和测试集的类别计数。

```python
pd.value_counts(train["class"]).plot.bar()
```

![](img/7fe4c7494eebae2dfeaabc0a979afc60_292_0.png)

```python
pd.value_counts(test["class"]).plot.bar()
```

![](img/7fe4c7494eebae2dfeaabc0a979afc60_292_1.png)

```python
pd.value_counts(df["class"])[1] / pd.value_counts(df["class"])[0]
```

0.020720628763907317

让我们将数据拆分为特征 (X) 和标签 (Y)。

```python
from collections import Counter
train_X, train_Y = train.drop("class", axis = 1), train["class"]
test_X, test_Y = test.drop("class", axis = 1), test["class"]
# 总结类别分布
counter = Counter(train_Y)
print(counter)
```

```
Counter({0: 7838, 1: 162})
```

如你所见，类别分布高度不平衡。债券违约仅占数据集的大约 2%。在此类数据集上训练分类器会产生糟糕的结果，因为模型会简单地将所有交易预测为不太可能违约，因为这样可以达到 98% 的准确率。

例如，让我们尝试使用当前不平衡数据的逻辑回归分类器。

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import balanced_accuracy_score, recall_score, confusion_matrix

model = LogisticRegression(max_iter = 1000)
model.fit(train_X, train_Y)
prediction = model.predict(test_X)

confusion_matrix(test_Y, prediction)
```

```
array([[1956,     3],
       [  41,     0]], dtype=int64)
```

```python
balanced_accuracy_score(test_Y, prediction)
```

```
0.4992343032159265
```

```python
recall_score(test_Y, prediction, average = None)
```

```
array([0.99846861, 0.        ])
```

从混淆矩阵和召回率分数可以看出，由于类别不平衡，模型预测没有人会破产，因为此类情况非常罕见。为了应对不平衡的数据集，我们可以使用 SMOTE 来生成更多的少数类样本。

SMOTE 的工作原理是选择特征空间中两个相近的样本，计算它们在特征空间中的一条线，并通过沿该线采样一个新点来生成一个新点。

具体来说，首先从少数类中随机选择一个样本。然后我们为该样本搜索其 k 个最近邻。从这些选定的邻居中选择一个，并在特征空间中两个样本之间的选定点上随机创建一个新样本。

让我们看看它是如何工作的。

```python
from imblearn.over_sampling import SMOTE
from sklearn.decomposition import PCA
pca = PCA(n_components=2)
pca.fit(train_X)
pca_train = pca.transform(train_X)
```

这是 SMOTE 之前少数类的图。

```python
import matplotlib.pyplot as plt
plt.scatter(pca_train[train_Y==1][:,0], pca_train[train_Y==1][:,1])
```

![](img/7fe4c7494eebae2dfeaabc0a979afc60_294_0.png)

```python
oversample = SMOTE(random_state=0)
train_X, train_Y = oversample.fit_resample(train_X, train_Y)
```

```python
# 总结新的类别分布
counter = Counter(train_Y)
print(counter)
```

```
Counter({0: 7838, 1: 7838})
```

```python
pca_train = pca.transform(train_X)
```

这是 SMOTE 之后少数类样本的图。

```python
plt.scatter(pca_train[train_Y==1][:,0], pca_train[train_Y==1][:,1])
```

![](img/7fe4c7494eebae2dfeaabc0a979afc60_295_0.png)

现在训练集中类别相等了，让我们再次训练逻辑回归分类器。

```python
model = LogisticRegression(max_iter = 1000, random_state=0)
model.fit(train_X, train_Y)
prediction = model.predict(test_X)
```

```python
confusion_matrix(test_Y, prediction)
```

## 14.3.2 预测信用卡欺诈

拒付欺诈是指个人通过发卡行或支付处理商不诚实地对支付交易提出争议，最终导致拒付[4]。购买者的基本目标是在保留商品所有权的同时获得退款。客户故意发起拒付，而不是联系其购买商品的商家。通过这个过程，他们能够通过拒付流程从公司窃取资金。

每次拒付都会给企业带来成本。如果企业想要对拒付提出争议，通常需要经历一个漫长的争议过程。如果消费者在争议过程中胜诉，公司有义务退还最初向客户收取的金额。企业每年因拒付损失数十亿美元，而其中快速增长的部分归因于欺诈性拒付。

企业必须保持较低的拒付率，以避免产生过高的成本并维持其接受主要信用卡的能力。随着拒付欺诈和“友好欺诈”的普遍性不断上升，企业越来越难以保持较低的拒付率。

在这个示例中，我们将开发一个能够准确检测欺诈性信用卡交易的模型[5]。这个问题很重要，因为错误的正面欺诈检测可能会给客户带来不便，而错误的负面检测则可能导致信用卡公司蒙受经济损失。

该数据集包含2013年9月欧洲信用卡持卡人进行的交易。除了“时间”和“金额”特征外，交易已通过主成分分析（PCA）进行转换。“类别”特征表示交易是否为欺诈（1）或非欺诈（0）。该数据集高度不平衡，只有0.172%的交易是欺诈性的。

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.linear_model import LogisticRegression
from imblearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import cross_val_predict
from sklearn.metrics import confusion_matrix, balanced_accuracy_score, accuracy_score, recall_score
import matplotlib.pyplot as plt
from imblearn.over_sampling import SMOTE
```

```python
df=pd.read_csv("Finance/creditcard.csv")
```

```python
# 数据集的形状
print("数据集的形状:", df.shape)
```

数据集的形状: (284807, 31)

```python
# 数据概览
print("数据概览:" )
df.head()
```

数据概览:

| Time | V1 | V2 | V3 | V4 | V5 | V6 | V7 | V8 | V9 | ... | V21 | V22 | V23 | V24 | V25 | V26 | V27 | V28 | Amount | Class |

|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

| 0 | 0.0 | -1.359807 | -0.072781 | 2.536347 | 1.378155 | -0.338321 | 0.462388 | 0.239599 | 0.098698 | 0.363787 | ... | -0.018307 | 0.277838 | -0.110474 | 0.066928 | 0.128539 | -0.189115 | 0.133558 | -0.021053 | 149.62 | 0 |

| 1 | 0.0 | 1.191857 | 0.266151 | 0.166480 | 0.448154 | 0.060018 | -0.082361 | -0.078803 | 0.085102 | -0.255425 | ... | -0.225775 | -0.638672 | 0.101288 | -0.339846 | 0.167170 | 0.125895 | -0.008983 | 0.014724 | 2.69 | 0 |

| 2 | 1.0 | -1.358354 | -1.340163 | 1.773209 | 0.379780 | -0.503198 | 1.800499 | 0.791461 | 0.247676 | -1.514654 | ... | 0.247998 | 0.771679 | 0.909412 | -0.689281 | -0.327642 | -0.139097 | -0.055353 | -0.059752 | 378.66 | 0 |

| 3 | 1.0 | -0.966272 | -0.185226 | 1.792993 | -0.863291 | -0.010309 | 1.247203 | 0.237609 | 0.377436 | -1.387024 | ... | -0.108300 | 0.005274 | -0.190321 | -1.175575 | 0.647376 | -0.221929 | 0.062723 | 0.061458 | 123.50 | 0 |

| 4 | 2.0 | -1.158233 | 0.877737 | 1.548718 | 0.403034 | -0.407193 | 0.095921 | 0.592941 | -0.270533 | 0.817739 | ... | -0.009431 | 0.798278 | -0.137458 | 0.141267 | -0.206010 | 0.502292 | 0.219422 | 0.215153 | 69.99 | 0 |

[5 行 x 31 列]

```python
df.info()
```
