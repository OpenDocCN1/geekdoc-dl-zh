
尽管准确率是直观的，但梯度下降仅试图最小化损失。对于一个观测值 `({\mathbf {x}}_i, {\mathbf {y}}_i)`，其中 `{\mathbf {y}}_i` 是表示为独热向量的类别，这对应于点积：

`-\mathbf{y}_i \cdot \ln\hat{\mathbf{y}}_i`

正如我们在第 8.6 节所见。对于第一行，我们用以下代码计算其值：

`-[1, 0, 0] @ np.log([0.692, 0.075, 0.233])   # 0.368`

对于整个数据集，我们提取观测值真实类别的概率，计算它们的对数并求均值：

`np.mean(np.log(Y_pred_proba[range(0, len(y)), y]))`

我们得到一个 0.32 的损失。我们也可以用以下代码计算损失和准确率：

`model.evaluate(X_scaled, Y_cat)`

## 8.8 使用 PyTorch 进行多类别分类

数据集的创建和标准化与 Keras 相同。不过，我们需要将数据转换为 PyTorch 张量：

`X_scaled = torch.from_numpy(X_scaled).float()`

`y = torch.from_numpy(y).long()`

我们将 `\mathbf {y}` 向量表示为一个长整数的一维张量：

`tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,        1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,        2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2])`

复制逻辑回归或具有一个隐藏层的前馈架构与第 8.5.3 节中的类似。我们在最后一层有三个类别的输出，并且没有激活函数。原因是 PyTorch 的交叉熵损失会自动从 logits（最后一个矩阵输出）计算它。

逻辑回归模型由一个线性层组成：

`input_dim = X_scaled.size(dim=1)`

`model = nn.Sequential(nn.Linear(input_dim, 3))`

我们通过添加一个线性模块后跟一个 `reLU` 激活来创建一个具有五个节点隐藏层的模型：

`from collections import OrderedDict`

`model = nn.Sequential(OrderedDict([    ('W1', nn.Linear(input_dim, 5)),    ('reLU', nn.ReLU()),    ('W2', nn.Linear(5, 3))]))`

与第 8.5.3 节一样，我们定义一个损失函数，这次是 `nn.CrossEntropyLoss()`，以及一个优化器：

`loss_fn = nn.CrossEntropyLoss(reduction='sum')`

`optimizer = torch.optim.SGD(model.parameters(), lr=0.01)`

默认情况下，PyTorch 交叉熵使用均值来减少每个小批量的损失。在接下来的步骤中，我们将计算整个数据集的损失均值。因此，最好将每个小批量的损失求和，然后对所有小批量求和，最后计算均值。

数据加载器与第 8.5.3 节相同：

`BATCH_SIZE = 4`

`dataset = TensorDataset(X_scaled, y)`

`dataloader = DataLoader(dataset, batch_size=BATCH_SIZE, shuffle=True)`

拟合循环也类似，我们记录损失。参见图 8.7。

`model.train()`

`ce_loss = []`

`for epoch in range(150):    loss_train = 0    for X_scaled_batch, y_batch in dataloader:        y_batch_pred = model(X_scaled_batch)        loss = loss_fn(y_batch_pred, y_batch)        loss_train += loss.item()        optimizer.zero_grad()        loss.backward()        optimizer.step()    ce_loss += [loss_train/len(y)]`

![](img/116925_3_En_8_Fig7_HTML.png)

交叉熵与轮次关系的散点图。数据点从 (0, 1.4) 到 (150, 0.35) 呈下降趋势。数据为估计值。

图 8.7

逻辑回归模型在训练轮次中的损失

我们将模型应用于数据集以查看预测值：

`model.eval()`

`with torch.no_grad():    Y_pred_logits = model(X_scaled)`

对于逻辑回归模型，我们得到以下结果。由于最后一层没有激活函数，结果未归一化：

`tensor([[ 1.2929, -1.4799,  0.4301],        [ 0.9736,  0.2044, -0.9725],        [ 0.9331,  0.4184, -1.1506],        ...]])`

Logits 难以解释，我们对行应用 softmax 函数：

`with torch.no_grad():    Y_pred_proba = torch.softmax(model(X_scaled), dim=-1)`

从而得到概率：

`tensor([[0.6736, 0.0421, 0.2843],        [0.6226, 0.2885, 0.0889],        [0.5807, 0.3471, 0.0723],        ...]])`

最后，我们用 `argmax` 提取预测类别：

`y_pred = torch.argmax(Y_pred_proba, dim=-1)`

结果与 Keras 相同：

`tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,        1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,        2, 2, 2, 2, 0, 2, 2, 2, 0, 2, 2, 2, 0, 2, 2])`

再次请注意，严肃的评估会使用单独的数据集。

## 8.9 PyTorch 中的反向传播

我们在第 8.5.3 节首次介绍的 PyTorch 训练循环比 Keras 和 scikit-learn 的拟合函数更复杂，也更难理解。此外，它与梯度下降（第 7.5 节）和反向传播的数学方程（第 8.3 节）的联系初看并不明显。我们将使用上一节中具有 5 个隐藏节点的网络（学习率为 0.01）来逐步讲解这个循环，并看看 PyTorch 是如何实现这一切的。

让我们检查一下在运行训练轮次后的模型，并假设我们处于第 *k* 步。我们将重点关注由五个节点组成的第一层 `W^{(1)}`。所有其他参数将表现出相同的行为。我们使用以下命令打印其权重矩阵：

```python
model.W1.weight
```

输出：

```
tensor([[-0.8995,  0.3332],
        [ 0.9948, -1.4310],
        [-0.2389,  0.5856],
        [-1.9805,  2.0227],
        [-0.6628,  0.2297]], requires_grad=True)
```

这代表了模型在某个迭代（此处为第 *k* 步）的状态。使用此模型，我们可以预测目标值，并使用交叉熵损失（此处简化为求和）来衡量与真实值的差异。这对应于以下语句：

```python
loss = loss_fn(model(X_scaled), y)     # tensor(10.3754, grad_fn=<NllLossBackward0>)
```

当 `requires_grad` 为真时，张量会存储梯度。我们使用以下命令打印 `W^{1}` 的梯度：

```python
model.W1.weight.grad
```

输出：

```
tensor([[-0.0000,  0.0000],
        [-0.0000,  0.0000],
        [ 0.0028, -0.0114],
        [-0.0000,  0.0000],
        [ 0.0039, -0.0158]])
```

这个梯度来自之前的操作。我们看到 PyTorch 会累积它们。在反向传播当前损失的梯度之前，我们需要使用以下命令清除旧的梯度：

```python
optimizer.zero_grad()
```

再次调用

```python
model.W1.weight.grad
```

将不打印任何内容。我们现在可以安全地从最后一层开始，将梯度反向传播到所有层：

```python
loss.backward()
```

`W^{(1)}` 有了一个对应于当前损失的新梯度

```python
>>> model.W1.weight.grad
tensor([[ 0.1993, -0.1766],
        [-0.0467,  0.0465],
        [ 0.0617, -0.0510],
        [ 0.5730, -0.4875],
        [ 0.0860, -0.0710]])
```

我们现在可以使用关系式更新权重参数：

`w_{k + 1} = w_{k} - \alpha_{k} \nabla f(w_{k})`

以获得它们在第 `k+1` 步的值。这对应于以下语句：

```python
>>> model.W1.weight - 0.01 * model.W1.weight.grad
tensor([[-0.9015,  0.3350],
        [ 0.9953, -1.4314],
        [-0.2395,  0.5861],
        [-1.9862,  2.0276],
        [-0.6636,  0.2304]], grad_fn=<SubBackward0>)
```

在训练循环中，我们使用以下语句应用更新：

```python
>>> optimizer.step()
```

这产生的权重值与我们手动计算的结果完全相同

```python
>>> model.W1.weight
tensor([[-0.9015,  0.3350],
        [ 0.9953, -1.4314],
        [-0.2395,  0.5861],
        [-1.9862,  2.0276],
        [-0.6636,  0.2304]], requires_grad=True)
```

## 8.10 延伸阅读

神经网络和梯度下降在无数书籍中都有描述。与前一章一样，Murphy (2022)、James 等人 (2021) 和 Goodfellow 等人 (2016) 是很好的起点。在许多应用中，梯度下降的参数值对于训练过程的成功至关重要。在这些参数中，优化器对结果有相当大的影响。Ruder (2017) 是对可用梯度下降算法的一个很好的综述。

互联网上提供了许多机器学习工具包。Scikit-learn^(²⁹) (Pedregosa 等人 2011) 是一个全面的机器学习和数据分析算法集合，具有 Python API。Keras^(³⁰) (Chollet 2021) 是一个同样用 Python 编写的神经网络库。PyTorch^(³¹) 是另一个，它是用 Python 对用 Lua 编写的旧库 Torch 的转换。R^(³²) 是另一组具有脚本语言的统计和机器学习函数。

我们在本章中使用了 scikit-learn、Keras 和 PyTorch。Chollet (2021) 是关于 Keras 和一般机器学习的优秀且具有教学意义的教程。Stevens 等人 (2020) 是一本由参与 PyTorch 开发的程序员编写的书。Raschka 等人 (2022) 是第三本涵盖 PyTorch 和 scikit-learn 的书。

脚注 12345© 作者，根据 Springer Nature Switzerland AG 2024 的独家许可 P. M. NuguesPython 用于自然语言处理认知技术[`doi.org/10.1007/978-3-031-57549-5_9`](https://doi.org/10.1007/978-3-031-57549-5_9)

# 9. 词频统计与索引

Pierre M. Nugues^(1  )(1)计算机科学系，隆德大学，隆德，瑞典

## 9.1 文本分段

许多语言处理技术依赖于单词和句子。当输入数据是字符流时，我们必须首先对其进行分段，即识别其中的单词和句子，然后才能对文本应用任何进一步的操作。我们称这一步为**文本分段**或**分词**。分词器之前可能还有一个或包含一个清理步骤，以删除格式指令（例如 XML 标签，如果有的话），以及使用 NFC 或 NFKC 进行规范化，参见第 4.​1.​3 节。

最初，早期的欧洲文字没有标记文本内部段落边界的符号。古希腊人和罗马人将他们的铭文写成从左到右和从右到左流动的连续字符字符串，没有标点符号或空格。*lapis niger*（黑石）是拉丁语最古老的遗迹之一，是这种书写风格的一个例子，也称为**牛耕式转行书写法**（图 9.1）。

![](img/116925_3_En_9_Fig1_HTML.png)

一张照片描绘了两个带有雕刻符号和字母的古代铭文片段，让我们得以一窥历史上的交流和语言。

图 9.1

*lapis niger* 上的拉丁铭文。*Corpus inscriptionum latinarum*, CIL I, 1. 图片来自维基百科

由于缺乏分段标记使得文本难以阅读，尤其是在石头上雕刻时，罗马人插入点来分隔单词，从而提高其可读性。这个过程创造了我们所知的图形词：两个特定符号之间的字母序列。后来，空格取代了点作为单词边界，中世纪学者引入了一套标点符号：逗号、句号、问号和感叹号、冒号和分号，以分隔短语和句子。

### 9.1.1 什么是词？

什么是词的定义，虽然表面上显而易见，但实际上却出奇地困难。一个朴素的描述可以从其历史起源开始：由两个空格分隔的字母字符序列。这是一种近似。除了空格，单词还可以以逗号、问号、句号等结尾。单词也可以包括破折号和撇号，根据上下文的不同，它们具有不同的含义。

词边界因语言和正字法惯例而异。比较以下不同的拼写形式：*news stand*、*news-stand* 和 *newsstand*。尽管后者被认为更正确，但其他两种形式也很常见。再比较德语中将相邻名词连接在一起的惯例，如 *Gesundheitsreform*，而英语则更常将它们分开，如 *health reform*。最后比较标点符号的歧义性，例如法语单词 *aujourd'hui*（意为“今天”）构成一个单词，而 *l'article*（意为“该文章”）中冠词和名词的序列在进一步处理前必须分开。

在语料库处理中，文本元素通常被称为 **标记**。标记包括单词，也包括标点符号、数字、缩写或任何其他类似类型的字符串。标记可以混合字符和符号，例如：

*   数字：9,812.345（英语和十八至十九世纪的法语）、9 812,345（现代法语和德语）、9.812,345（十九世纪至二十世纪初的法语）；

*   日期：01/02/2003（法语和英式英语）、02/01/2003（美式英语）、2003/02/01（瑞典语）；

*   缩写和首字母缩略词：km/h、m.p.h.、S.N.C.F.；

*   命名规范：A1-B45、`/home/pierre/book.tex`；

*   目的地：Paris–New York、Las Palmas–Stockholm、Rio de Janeiro–Frankfurt am Main；

*   电话号码：(0046) 46 222 96 40；

*   表格；

*   公式：E = mc![$${ }^{2}$$](img/116925_3_En_9_Chapter_TeX_IEq1.png)。

至于单词，句子的定义也很棘手。一个朴素的定义是以句号结尾的单词序列。不幸的是，句号也具有歧义性。它们出现在数字中并终止缩写，如 *etc*. 或 *Mr*.，这使得句子隔离同样复杂。在接下来的章节中，我们将研究将文本分解为单词和句子以及计算单词数量的技术。

### 9.1.2 将文本分解为单词和句子

分词将字符流（即文本文件或键盘输入）分解为标记——分隔的单词——和句子。在 Python 中，它产生一个字符串列表。对于本段，这样的列表如下所示：

```
[[’Tokenization’, ’breaks’, ’a’, ’character’, ’stream’, ’,’ ,’that’, ’is’, ’,’ , ’a’, ’text’, ’file’, ’or’, ’a’, ’keyboard’,’input’, ’,’ , ’into’, ’tokens’, ’-’, ’separated’, ’words’, ’-’,’and’, ’sentences’, ’.’], [’In’, ’Python’, ’,’ , ’it’, ’results’,’in’, ’a’, ’list’, ’of’, ’strings’, ’.’], [’For’, ’this’,’paragraph’, ’,’ , ’such’, ’a’, ’list’, ’looks’, ’like’, ’:’]]
```

输出或存储分词文本的一种基本格式是每行打印一个单词，并用空行分隔句子，如下所示：

```
InPython,itresultsinalistofatoms.Forthisparagraph,suchalistlookslike:
```

## 9.2 分词

我们现在介绍两种互补的分词技术：

1.  第一种技术匹配分隔符之间的标记内容；

2.  第二种技术识别边界，并在边界处分割输入字符串。
