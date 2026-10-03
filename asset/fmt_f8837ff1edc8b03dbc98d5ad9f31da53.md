
# BIO 标注方案

BIO 标注方案在计算自然语言学习会议（CoNLL 2000，参见第 14.14 节）上被采纳并获得了认可，它变得非常流行，以至于许多人现在使用“IOB 方案”一词时，实际上指的是 BIO。

## 14.10.3 BIOES 标签集

BIOES 标签集是第三种方案，其中 `B` 标签代表组的开始，`I` 代表组的内部，`E` 代表组的结束，`S` 代表由单个词组成的组，最后 `O` 代表外部。使用 BIOES，上述两个例子被标注为：

> The/B government/E has/O other/B agencies/I and/I instruments/E for/O pursuing/O these/B other/I objectives/E ./O

> Even/O Mao/B Tse-tung/E ’s/B China/E began/O in/O 1949/S with/O a/B partnership/E between/O the/B communists/E and/O a/B number/E of/O smaller/B ,/I non-communists/I parties/E ./O

## 14.10.4 将 BIO 扩展到两个或更多组

我们可以将 BIO 方案扩展到标注两个或更多组类别。这很简单：我们只需要使用带有类型后缀的标签，例如标签集 `{B-Type1, I-Type1, B-Type2, I-Type2, O}` 来标记两种不同的组类型，`Type1` 和 `Type2`。

CoNLL 2000 (Tjong Kim Sang & Buchholz 2000) 再次是这种标注扩展的一个例子。组织者使用了 11 种不同的组类型：名词短语 (`NP`)、动词短语 (`VP`)、介词短语 (`PP`)、副词短语 (`ADVP`)、从属子句 (`SBAR`)、形容词短语 (`ADJP`)、小品词 (`PRT`)、连词短语 (`CONJ`)、感叹词 (`INTJ`)、列表标记 (`LST`) 和不一致的并列短语 (`UPC`)。^(⁴⁸)

名词短语、动词短语和介词短语构成了 CoNLL 2000 语料库中所有组的 90% 以上。

## 14.10.5 CoNLL 2000、2002 和 2003 的标注示例

正如我们所看到的，CoNLL 2000 共享任务使用 BIO (IOB2) 标签集来标注句法组。图 14.12 展示了一个使用该方案的句子示例：

![](img/116925_3_En_14_Fig12_HTML.png)

一个表格列出了 15 个词 he, reckons, the, current, account, deficit, will, narrow, to, only, Euro, 1.8, billion, in, and September 的词性（POS）和组。对应的组是 `B N P`、`B V P`、`I N P` 和 `O`。

图 14.12

使用 CoNLL 2000 扩展 BIO 方案的句法组标注示例。词性使用 Brill 的标注器预测，而组则从宾夕法尼亚树库中提取。名词组和动词组分别用*浅蓝色*和*浅绿色*突出显示。数据由 Tjong Kim Sang 和 Buchholz (2000) 提供

> He reckons the current account deficit will narrow to only £1.8 billion in September.

其标注为：

> ![$${ }_{NG}$$ He ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq74.png)] ![$${ }_{VG}$$ reckons ![$${ }_{VG}$$](img/116925_3_En_14_Chapter_TeX_IEq76.png)] ![$${ }_{NG}$$ the current account deficit ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq78.png)] ![$${ }_{VG}$$ will narrow ![$${ }_{VG}$$](img/116925_3_En_14_Chapter_TeX_IEq80.png)] ![$${ }_{PG}$$ to ![$${ }_{PG}$$](img/116925_3_En_14_Chapter_TeX_IEq82.png)] ![$${ }_{NG}$$ only £1.8 billion ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq84.png)] ![$${ }_{PG}$$ in ![$${ }_{PG}$$](img/116925_3_En_14_Chapter_TeX_IEq86.png)] ![$${ }_{NG}$$ September ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq88.png)] .

其中介词组仅限于介词本身，以避免递归组。数据集格式是 CoNLL-U（第 12.​3 节）的一个旧变体，包含的信息较少。它仅由三列组成：

1. 第一列包含句子中的词，每行一个词，每个句子后有一个空行。
2. 第二列包含词的预测词性。CoNLL 2000 组织者使用 Brill 的标注器 (Brill 1995)，该标注器在宾夕法尼亚树库 (Marcus et al. 1993) 上训练，以分配这些词性 (Tjong Kim Sang & Buchholz 2000)。POS 标签源自宾夕法尼亚树库，现在被认为是遗留的。在多语言语料库中，它们被通用词性所取代，参见第 12.​2 节；
3. 第三列包含带有手动分配标签的组。

CoNLL 2002 和 2003 共享任务的主题是标注命名实体。这些任务重用了 CoNLL 2001 中提出的 BIO (IOB2) 和 IOB 标签集的思想：

* CoNLL 2002 标注 (Tjong Kim Sang 2002) 包含两列，第一列是词，第二列是命名实体，包含四个类别：人物 (`PER`)、组织 (`ORG`)、地点 (`LOC`) 和其他 (`MISC`)。CoNLL 2002 使用 BIO (IOB2)。图 14.13 左侧部分展示了句子的标注：

  ![](img/116925_3_En_14_Fig13_HTML.png)

  两个表格列出了命名实体、词性和词组，例如 Wolff, currently, a, journalist, in, Argentina, played, with, Del, Bosque, in, the, final, years, of, the, the seventies, in, Real, Madrid, U N, official, Ekeus, heads, for, and Baghdad。

  图 14.13

  使用 CoNLL 2002（*左*）和 CoNLL 2003（*右*）IOB 方案的命名实体标注示例。CoNLL 2002 有两列，使用 BIO（IOB2）。CoNLL 2003 有四列，对组和命名实体使用 IOB。数据由 Tjong Kim Sang（2002）和 Tjong Kim Sang 与 De Meulder（2003）提供。

  > ![$${ }_{PER}$$ Wolff ![$${ }_{PER}$$](img/116925_3_En_14_Chapter_TeX_IEq90.png)]，一位目前在![$${ }_{LOC}$$ Argentina ![$${ }_{LOC}$$](img/116925_3_En_14_Chapter_TeX_IEq92.png)]的记者，在七十年代末期与![$${ }_{PER}$$ Del Bosque ![$${ }_{PER}$$](img/116925_3_En_14_Chapter_TeX_IEq94.png)]在![$${ }_{ORG}$$ Real Madrid ![$${ }_{ORG}$$](img/116925_3_En_14_Chapter_TeX_IEq96.png)]共事。

* CoNLL 2003 标注（Tjong Kim Sang 和 De Meulder 2003）有四列：单词、词性、句法组和命名实体。句法组和命名实体都使用原始的 IOB 方案。图 14.13 右侧部分展示了该句子的标注：

  > ![$${ }_{ORG}$$ U.N. ![$${ }_{ORG}$$](img/116925_3_En_14_Chapter_TeX_IEq98.png)] official ![$${ }_{PER}$$ Ekeus ![$${ }_{PER}$$](img/116925_3_En_14_Chapter_TeX_IEq100.png)] heads for ![$${ }_{LOC}$$ Baghdad ![$${ }_{LOC}$$](img/116925_3_En_14_Chapter_TeX_IEq102.png)].

## 14.11 用于命名实体识别的循环网络

在第 14.8 节中，我们使用循环网络为单词序列标注词性序列。我们可以将它们应用于识别组或命名实体（NER）。我们保留单词作为输入，但使用组或命名实体标签作为输出。除此之外，架构完全相同。

为了说明这一点，让我们将 LSTM 架构应用于 CoNLL 2003 英文数据集的 NER 标注。与之前的实验一样，我们在训练集上训练模型，在验证集上监控准确率，并在测试集上评估性能。

一个简单的架构包括一个嵌入层、一些 dropout、一个循环层和一个线性层用于决策。作为参数，我们使用了冻结的 GloVe 100 嵌入、两个双向 LSTM 层、20%的 dropout、128 的隐藏大小、32 的批大小，以及学习率为 0.001 的 nadam 优化器。我们使用 CoNLL 2003 脚本测量性能，该脚本计算所有类型命名实体的 F1 分数并返回宏平均值。

图 14.14 显示了损失和准确率随训练周期的变化。我们可以看到，准确率和损失在第 6 或第 7 个训练周期达到最优值。我们使用 7 个训练周期重新运行模型，在测试集上获得了 85.30%的 CoNLL 分数。

![](img/116925_3_En_14_Fig14_HTML.png)

2 个图表绘制了训练和验证损失及准确率的趋势。验证损失曲线呈现轻微上升趋势，而训练损失点表示下降趋势。训练准确率曲线呈现上升趋势，而验证准确率曲线显示几乎恒定的趋势。

图 14.14

用于命名实体识别的 LSTM 训练曲线。损失和准确率随训练周期的变化

## 14.12 条件随机场

命名实体标注器产生一个标签序列，其中给定标签显然依赖于前面的标签并对后续标签施加约束：例如，在 BIOES 标注中，一个 End 标签只能由 Inside 或 Begin 标签前置，反之，一个 Inside 标签只能由 Inside 或 End 标签后置。

在第 10.​8 节中，我们使用贝叶斯规则对单词转移概率进行建模。在本节中，我们将使用逻辑回归来估计标签概率。这种技术称为**条件随机场**（CRF）（Lafferty 等人 2001）。条件随机场有许多变体。这里我们将考虑一个简单的形式：**线性链**。

用 ![$$\mathbf {y}$$](img/116925_3_En_14_Chapter_TeX_IEq103.png) 表示输出，这里是一个标签序列，用 ![$$\mathbf {x}$$](img/116925_3_En_14_Chapter_TeX_IEq104.png) 表示输入序列，例如由单词和字符组成，我们将尝试最大化 ![$$P(\mathbf {y}|\mathbf {x})$$](img/116925_3_En_14_Chapter_TeX_IEq105.png)，即 ![$$\hat {\mathbf {y}} = \operatorname *{\arg \max }_{\mathbf {y}} P(\mathbf {y}|\mathbf {x})$$](img/116925_3_En_14_Chapter_TeX_IEq106.png)。

由于我们希望输出序列依赖于输入和先前预测的输出，我们将 ![$$P(\mathbf {y}|\mathbf {x})$$](img/116925_3_En_14_Chapter_TeX_IEq107.png) 重写为联合概率 ![$$P(\mathbf {y}, \mathbf {x})$$](img/116925_3_En_14_Chapter_TeX_IEq108.png)，更具体地表示为：

![$$\displaystyle \begin{aligned} P(\mathbf{y}|\mathbf{x}) = \frac{P(\mathbf{y}, \mathbf{x})}{\displaystyle{\sum_{\mathbf{y}' \in Y} P(\mathbf{y}', \mathbf{x})}}, \end{aligned}$$](img/116925_3_En_14_Chapter_TeX_Equj.png)

其中 ![$$\mathbf {y}'$$](img/116925_3_En_14_Chapter_TeX_IEq109.png) 表示一个序列，*Y* 是所有可能序列的集合，而 ![$$\sum _{\mathbf {y}' \in Y} P(\mathbf {y}', \mathbf {x})$$](img/116925_3_En_14_Chapter_TeX_IEq110.png) 是一个归一化因子，使得概率总和为 1（Sutton & McCallum 2011, p. 288）。

为了表示特征，条件随机场使用加权的**指示函数**，也称为特征函数。指示函数类似于我们在第 6.​3 节中看到的虚拟变量或独热编码。当满足某个条件时，该函数的值为一，否则为零。对于一个序列，它可能是某个位置索引 *j* 处的转移 ![$$(y_{j -1}, y_j)$$](img/116925_3_En_14_Chapter_TeX_IEq111.png)，例如给定句子 ![$$\mathbf {x}$$](img/116925_3_En_14_Chapter_TeX_IEq112.png) 中位置 5 处的（Begin, Inside）。

### 14.12.1 对 *y* 转移进行建模

如果我们限定 `y` 的可能转移仅限于使用 BIOES 标签集（参见第 14.10.3 节），并且假设 `$\mathcal {Y}$` 是完整的标签集，那么我们将有 `$|\mathcal {Y}|²$` 个指示函数。表 14.8 展示了一个不包含类别的命名实体识别标签集的函数集合。这里有五个标签，因此有 25 个指示函数。对于每一对标签，表 14.8 显示了在该转移时等于 1 的函数。例如，当发生 I `$\to$` E 的转移时，我们有 `$f_9(y_{j-1}, y_j) = 1$`，而对于所有其他转移，该函数值为 0。

表 14.8：BIOES 标签集的指示函数

| `$y_{i-1} \backslash y_i$` | B | I | O | E | S |
| --- | --- | --- | --- | --- | --- |
| B | `$f_1$` | `$f_2$` | `$f_3$` | `$f_4$` | `$f_5$` |
| I | `$f_6$` | `$f_7$` | `$f_8$` | `$f_9$` | `$f_{10}$` |
| O | `$f_{11}$` | `$f_{12}$` | `$f_{13}$` | `$f_{14}$` | `$f_{15}$` |
| E | `$f_{16}$` | `$f_{17}$` | `$f_{18}$` | `$f_{19}$` | `$f_{20}$` |
| S | `$f_{21}$` | `$f_{22}$` | `$f_{23}$` | `$f_{24}$` | `$f_{25}$` |

对于单个位置 `j`，条件随机场的概率定义为以下表达式的指数：

```math
\sum_{i = 1}^{|\mathcal{Y}|²} w_i f_i(y_{j-1}, y_{j})
```

而对于长度为 `N` 的整个序列，概率是所有位置概率的乘积：

```math
\prod_{j=1}^{N} \exp \sum_{i = 1}^{|\mathcal{Y}|²} w_i f_i(y_{j-1}, y_{j})
```

为了使概率之和等于 1，我们需要一个归一化因子，即对所有可能的 `$\mathbf {y}'$` 序列求和。因此我们有：

```math
P(\mathbf{y}|\mathbf{x})= \frac{\displaystyle{\prod_{j=1}^{N} \exp \sum_{i = 1}^{|\mathcal{Y}|²} w_i f_i(y_{j-1}, y_{j})}}{\displaystyle{\sum_{\mathbf{y}' \in Y} \prod_{j=1}^{N} \exp \sum_{i = 1}^{|\mathcal{Y}|²} w_i f_i(y^{\prime}_{j-1}, y^{\prime}_{j})}}
```

我们通过梯度下降法来求得权重 `$w_i$`。

### 14.12.2 添加 `$\mathbf {x}$` 输入

在我们之前的介绍中，我们省略了 `$\mathbf {x}$` 输入。当然，它在预测中扮演着角色，这就是为什么我们需要将其包含在概率中。为了将其考虑在内，我们将位置 `j` 的条件随机场概率重写为：

```math
\exp \sum_{i = 1}^{K} w_i f_i(y_{j-1}, y_{j}, {\mathbf{x}}_j)
```
