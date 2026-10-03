
## 图表与训练趋势

两个图表绘制了训练和验证损失及准确率的趋势。验证损失曲线呈上升趋势，而训练损失点表示下降趋势。验证准确率曲线显示几乎恒定的趋势，而训练准确率曲线呈上升趋势。

**图 14.8** 使用嵌入输入的 RNN 网络。训练损失和准确率随 epoch 的变化

## 14.8.3 LSTM

正如我们所看到的，简单的 RNN 使用前一个输出作为输入。因此，它们的特征上下文非常有限。尽管我们可以双向运行它们，但它们无法记忆大的词窗口并建模长距离依赖关系。

长短期记忆单元（LSTM）（Hochreiter 和 Schmidhuber 1997）是 RNN 的一种扩展，可以记忆（可能遗忘）来自更长或更远序列的信息。这使得它们成为词性标注的一种流行技术。

给定索引 `t` 处的输入 `x_t`，一个 LSTM 单元产生：

*   一个短期状态，称为 `h_t`，以及
*   一个长期状态，称为 `c_t` 或记忆单元。

我们使用短期状态 `h_t` 来预测单元输出，即 `y_t`；长期和短期状态都作为下一个单元的输入。

LSTM 单元从一个与 RNN 相同的核心方程开始。它使用两个矩阵，分别与输入 `x_t` 和前一个输出 `h_{t-1}` 计算点积。结果通过一个双曲正切激活函数：

```
\begin{aligned}
\begin{array}{lcl}
{\mathbf{g}}_t & = & \tanh({W}_{g} {\mathbf{x}}_t + {U}_{g} {\mathbf{h}}_{t-1} + {\mathbf{b}}_g).
\end{array}
\end{aligned}
```

根据前一个输出和当前输入，我们计算三种过滤器或门，它们将控制多少信息通过 LSTM 单元。每个门使用两个矩阵、一个偏置，并具有 RNN 方程的形式。前两个门 `i` 和 `f` 定义为：

```
\begin{aligned}
\begin{array}{lcl}
{\mathbf{i}}_t & = & \text{activation}({W}_{i} {\mathbf{x}}_t + {U}_{i} {\mathbf{h}}_{t-1} + {\mathbf{b}}_i), \\
{\mathbf{f}}_t & = & \text{activation}({W}_{f} {\mathbf{x}}_t + {U}_{f} {\mathbf{h}}_{t-1} + {\mathbf{b}}_f),
\end{array}
\end{aligned}
```

分别模拟我们将从基础方程中保留多少信息，以及将从长期状态中遗忘多少信息。

为了实现这种选择性记忆，我们将这两个门应用于基础方程和前一个长期状态，使用逐元素乘积（Hadamard 积），记为 `\odot`，并将结果项相加以获得当前长期状态：

```
\begin{aligned}
\begin{array}{lcl}
{\mathbf{c}}_t & = & {\mathbf{i}}_t \odot {\mathbf{g}}_{t} + {\mathbf{f}}_t \odot {\mathbf{c}}_{t-1}.
\end{array}
\end{aligned}
```

第三个门：

```
\begin{aligned}
\begin{array}{lcl}
{\mathbf{o}}_t & = & \text{activation}({W}_{o} {\mathbf{x}}_t + {U}_{o} {\mathbf{h}}_{t-1} + {\mathbf{b}}_o)
\end{array}
\end{aligned}
```

调节当前长期状态以产生输出：

```
\begin{aligned}
\begin{array}{lcl}
{\mathbf{h}}_t & = & {\mathbf{o}}_t \odot \tanh ({\mathbf{c}}_t).\\
\end{array}
\end{aligned}
```

图 14.9 显示了输入 `c_{t-1}` 和 `h_{t-1}` 与输出 `c_t` 和 `h_t` 之间的数据流。与其他形式的神经网络一样，LSTM 参数由梯度下降确定。

![](img/116925_3_En_14_Fig9_HTML.png)

一个示意图包括输入 `c_t` 减 1 和 `h_t` 减 1，在每个分支中求和后得到 `g_t`、`f_t` 和 `i_t`，用于另一轮求和。接收到的输出是 `y_t`、`c_t`、`h_t` 和 `x_t`。

**图 14.9** 一个显示数据流的 LSTM 单元，其中 `g_t` 是单元输入，`i_t` 是输入门，`f_t` 是遗忘门，`o_t` 是输出门。激活函数已被省略

## 14.8.4 使用 LSTM 进行词性标注

使用 PyTorch 实现 LSTM 标注器与 RNN 标注器相同。我们只需在模型定义中将 RNN 类替换为 LSTM。图 14.10 显示了训练和验证曲线。在 3 个 epoch 后，我们在英语网络树库的测试集上达到了 94.35% 的准确率。这比使用简单的 RNN 好了约 0.75%。

![](img/116925_3_En_14_Fig10_HTML.png)

两个图表绘制了训练和验证损失以及训练和验证准确率的趋势。验证损失曲线呈上升趋势，而训练损失点表示下降趋势。训练准确率曲线呈上升趋势，而验证准确率曲线保持不变。

**图 14.10** 具有嵌入输入的 LSTM 网络。训练损失和准确率随 epoch 的变化

## 14.8.5 进一步改进

在我们的实验中，从准确率为 86.4% 的基线技术开始，经过不同的架构，我们逐步提高了标注性能，最终使用 LSTM 达到了 94.35% 的数字。

然而，这并不是终点。有许多方法可以进一步优化我们描述的系统。一种技术是通过调整批大小、节点数、丢弃率、优化器、其学习率等来寻找更好的超参数。这是一项繁琐的任务，但它可以带来性能的显著提升。另一种策略是通过添加更多层来修改架构：ReLU、丢弃、线性或循环层。

我们还可以尝试减少训练和推断时间。我们过去为了获得矩形矩阵而使用的一个捷径是填充整个数据集。这远非最优，因为矩阵随后包含许多无用的符号。这肯定会减慢训练和评估速度。此外，它在这里有效只是因为数据集相对较小，我们没有非常长的句子。一个更好的程序是将相同长度的句子收集到箱中，从这些箱中创建批次，从而避免填充或将其保持在最低限度。

最后，我们可以添加一个层来检查输出序列的一致性。条件随机场是一种可以让我们做到这一点的技术。我们将在第 14.12 节中描述它。

## 14.9 命名实体识别和组块分析

在第 14.8 节中，我们看到 LSTM 网络使我们能够在词性标注中获得最佳结果。事实上，这些技术可以应用于任何符号序列，无论是作为输入还是输出。在本节中，我们将描述部分句法组和命名实体的应用示例，并从一些定义开始。

### 14.9.1 名词组和动词组

我们在第 `12.1.3` 节中看到，两个主要的词性是名词和动词。在句子中，名词和动词通常与其他修饰其意义的词相连，例如名词的形容词或限定词；动词的助动词。这些紧密相连的词对应于部分句法结构或词组，当结构中最重要的词是名词时，称为`名词词组`；当它是动词时，称为`动词词组`。术语`名词块`和`动块`也被广泛使用，它们在句子中的识别过程称为`分块`。

更正式地说，名词词组（表 `14.5`）和动词词组（表 `14.6`）对应于动词和名词及其直接依存词。这通常被理解为（尽管并非总是如此）从成分开头延伸到中心名词或中心动词的词。也就是说，这些词组包括中心词及其左侧的依存词。它们不包括后置修饰语。对于名词词组，这意味着修饰性的介词短语，或者在法语中，名词右侧的形容词，不属于词组的一部分。

**表 14.5** 名词词组

| 英语 | 法语 | 德语 |
| --- | --- | --- |
| ***The waiter**is bringing**the very big dish**to**the table*** | ***Le serveur**apporte**le très grand plat**sur**la table*** | ***Der Ober**bringt**die sehr große Speise**an**den Tisch*** |
| ***Charlotte**has eaten**the meal**of**the day*** | ***Charlotte**a mangé**le plat**du**jour*** | ***Charlotte**hat**die Tagesspeise**gegessen* |

**表 14.6** 动词词组

| 英语 | 法语 | 德语 |
| --- | --- | --- |
| *The waiter**is bringing**the very big dish to the table* | *Le serveur**apporte**le très grand plat sur la table* | *Der Ober**bringt**die sehr große Speise an den Tisch* |
| *Charlotte**has eaten**the meal of the day* | *Charlotte**a mangé**le plat du jour* | *Charlotte**hat**die Tagesspeise**gegessen*** |

我们上面阐述的原则非常普遍，词组的确切定义在文献中可能有所不同。它们反映了可能共存或竞争的不同语言学观点。然而，精确的定义至关重要。与词性标注一样，手工标注的语料库将解决这个问题。大多数语料库都附有标注指南。它们通常在手工标注过程之前编写。由于定义通常很难第一次就表述清楚，因此在标注过程中经常被修改或补充。指南通常包含词组的定义和示例。它们应该足够精确，以使标注者能够一致地识别词组。然后，标注后的文本将封装关于词组的语言知识，并使其可供机器学习技术使用。

### 14.9.2 命名实体

在自然语言处理文献中，命名实体是一个与专有名词密切相关的术语。实体一词大致是对象、事物的同义词，命名实体是指其在文本中的名称指代唯一的人、地点、对象等的实体，如短语中的 *William Shakespeare* 或 *Stratford-upon-Avon*：

> William Shakespeare was born and brought up in Stratford-upon-Avon.

我们也可以说 *William Shakespeare* 或 *Stratford-upon-Avon* 是句子中命名实体的提及。

这与指代没有名称的实体的短语形成对比，如：

> meeting with this person in a street nearby,

中的 *this person* 或 *a street*。

这再次总体上反映了普通名词和专有名词之间的区别；参见图 `14.11`。

![Fig. 14.11](img/116925_3_En_14_Fig11_HTML.png)

一个包含条目及其对应照片的表格，展示了威廉·莎士比亚和斯特拉特福-埃文河畔的地图。一个笑脸表示我们的客人，一张带有楼梯的地板照片表示着陆面。

**图 14.11** 命名实体：我们可以通过其名称识别的实体。肖像：来源维基百科。地图：Samuel Lewis, *Atlas to the topographical dictionaries of England and Wales*, 1848, 来源：archive.org

人名或组织名称在新闻和媒体中很常见，它们经常出现并迅速消失。在任何进一步处理之前的第一步是识别对应于人名、组织或地点名称的短语（表 `14.7`）。这样的短语可以是单个专有名词或一组词。

**表 14.7** 英语和法语中的命名实体

| 类型 | 英语 | 法语 |
| --- | --- | --- |
| 公司名称 | *British Gas plc.* | *Compagnie générale d’électricité SA* |
| 人名 | *Mr. Smith* | *M. Dupont* |
| 头衔 | *The President of the United States* | *Le président de la République* |

命名实体识别通常也扩展到描述时间和日期的时间表达式，以及数值和数量表达式，即使这些不是实体。

## 14.10 使用标签进行词组标注

标记词组（名词词组、动词词组或命名实体）最直观的方法是用开括号和闭括号将它们括起来。Ramshaw 和 Marcus (`1995`) 在下面给出了名词词组括号标注的例子，他们在适当的位置在单词之间插入括号：

> ![$${ }_{NG }$$ The government ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq54.png)] has ![$${ }_{NG }$$ other agencies and instruments ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq56.png)] for pursuing ![$${ }_{NG }$$ these other objectives ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq58.png)] .

> Even ![$${ }_{NG }$$ Mao Tse-tung ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq60.png)] ![$${ }_{NG }$$ ’s China ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq62.png)] began in ![$${ }_{NG }$$ 1949 ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq64.png)] with ![$${ }_{NG }$$ a partnership ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq66.png)] between ![$${ }_{NG }$$ the communists ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq68.png)] and ![$${ }_{NG }$$ a number ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq70.png)] of ![$${ }_{NG }$$ smaller, non-communists parties ![$${ }_{NG}$$](img/116925_3_En_14_Chapter_TeX_IEq72.png)] .

我们可以将这种括号标注过程重新表述为序列标注。使用标签后，词组标注将与词性标注非常相似，我们将能够使用相同的技术和算法。

为了简单起见，我们首先介绍名词词组的标注方案。然后我们将它们推广到动词词组和其他词组。

### 14.10.1 IOB 标签集

Ramshaw 和 Marcus (1995) 定义了一个包含三个元素的标签集 `{I, O, B}`，其中 `I` 表示该词位于名词组内部，`O` 表示该词位于名词组外部，而 `B`（between，之间）表示该词位于紧接另一个名词组之后的名词组的开头。使用这种标注方案，上述句子的等效标注如下：

> The/I government/I has/O other/I agencies/I and/I instruments/I for/O pursuing/O these/I other/I objectives/I ./O

> Even/O Mao/I Tse-tung/I ’s/B China/I began/O in/O 1949/I with/O a/I partnership/I between/O the/I communists/I and/O a/I number/I of/O smaller/I ,/I non-communists/I parties/I ./O

某些标签序列是不一致的，例如序列 `O B`。自动标注器可以拒绝此类序列，并将其映射到合理的标注。也就是说，在上面的例子中，将 `B` 标签更改为 `I` 标签。

### 14.10.2 IOB2 标签集

在其原始定义的基础上，Tjong Kim Sang 和 Veenstra (1999) 对 IOB 格式提出了轻微的修改。最广泛使用的变体称为 IOB2 或 BIO，其中组内的第一个词获得 `B` 标签（begin，开始），后续的词获得 `I` 标签。至于 IOB，组外的词用 `O` 标签标注。使用 BIO，上述两个例子将被标注为：

> The/B government/I has/O other/B agencies/I and/I instruments/I for/O pursuing/O these/B other/I objectives/I ./O

> Even/O Mao/B Tse-tung/I ’s/B China/I began/O in/O 1949/B with/O a/B partnership/I between/O the/B communists/I and/O a/B number/I of/O smaller/B ,/I non-communists/I parties/I ./O
