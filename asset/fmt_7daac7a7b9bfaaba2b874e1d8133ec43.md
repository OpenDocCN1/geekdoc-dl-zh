
在我们向你展示创建`my_family_hair`和`my_family_weights`的Python代码之前，让我们进一步探索`my_family_ages`。我们现在知道`my_family_ages`是一个变量，并且是一个列表；具体来说，它是一个数字列表。就像我们在上一章所做的那样，我们可以使用方括号`[`和`]`来单独访问每个数字。例如，如果我们只想输出`my_family_ages`中的第三个元素，我们可以这样做：

```
my_family_ages[2]
12
```

以下是那两个额外的命令，用于定义`my_family_hair`和`my_family_weights`，以防你需要它们：

```
my_family_hair = ["Black","Blonde","Brown","Brown","White"]
my_family_weights = [188,136,83,61,44]
```

注意！我们开始遇到足够长的命令，以至于它们会换行显示。当这种情况发生时，你可以在行尾添加一个`\`，这样Python就知道你输入的代码尚未完成（这就是我们定义`my_family_hair`时所做的）。

现在我们准备好处理DataFrame了。在Python中，DataFrame是一种专门的数据结构，其中每一列就像一个命名的列表。每一列都有相同数量的条目，这就是我们获得漂亮的矩形行和列设置的方式，通常每一列也有自己唯一的名称。要使用DataFrame，我们需要使用一个名为`pandas`的库。如果你想知道为什么使用"pandas"这个名字，根据维基百科上关于pandas的页面，"panda"这个术语来自"panel data"（这是一个计量经济学术语，指多维结构化数据集）。对于任何使用pandas的笔记本（我们的大多数笔记本都会使用），你应该在笔记本开头执行这个`import pandas`命令：

```
import pandas as pd
```

大多数Python程序员使用`pd`作为pandas的首选缩写。之后，当我们想调用pandas为我们做某事时，我们将使用缩写，后跟一个点，再后跟我们想要的特定pandas函数。例如，要创建一个DataFrame，我们可以使用`DataFrame`函数：

```
my_family = pd.DataFrame(
    {'names': my_family_names,
     'ages': my_family_ages,
     'hair': my_family_hair,
     'weights': my_family_weights
    })
```

`pd.DataFrame()`函数根据我们提供的四个列表创建一个DataFrame。注意，我们还使用了赋值语句（即"="）来创建一个新的存储位置，Python将DataFrame放在那里。这个新的数据对象，称为`my_family`，指的是我们新创建的DataFrame。在一个新的代码单元格中，输入`my_family`并点击播放以显示DataFrame的内容。

```
my_family

   names  ages    hair  weights
0    Dad    43   Black      188
1    Mom    42  Blonde      136
2    Sis    12   Brown       83
3    Bro     8   Brown       61
4    Dog     5   White       44
```

注意pandas如何在我们的每一行数据前放置行号。这些是DataFrame的实际索引。稍后，我们可以使用像这样的行号从DataFrame中提取单行或一组行。

在我们开始探索DataFrame之前，让我们看看另一种创建DataFrame的方法。使用这种方法，我们先定义一个数据块，然后定义列名。

```
data = [ ['Dad', 43, 'Black', 188],
         ['Mom', 42, 'Blonde', 136],
         ['Sis', 12, 'Brown', 83],
         ['Bro', 8, 'Brown', 61],
         ['Dog', 5, 'White', 44]]

column_names = ['names', 'ages', 'hair', 'weights']

df = pd.DataFrame(data, columns=column_names)
```

### 探索DataFrame

对于像这样只有五行的小数据集，查看所有数据相当容易。但当我们遇到更大的数据集时，这就不切实际了。我们需要其他方法来总结我们拥有的数据。第一种方法揭示了Python用于在DataFrame中存储信息的数据类型。这行代码中的`.dtypes`部分要求Python揭示`my_family`的`dtypes`（数据类型）属性。

```
my_family.dtypes

names       Object
ages        int64
hair        object
weights     int64
dtype: object
```

在这种情况下，我们已经知道`my_family`的数据类型，因为我们在之前的命令中已经设置好了。然而，在未来，我们会遇到很多不确定Python如何创建数据对象的情况，因此了解如何使用`dtypes`以便让Python报告存储了什么类型的数据非常重要。在这种情况下，我们可以看到`names`和`hair`是对象（字符串），而`ages`和`weights`是整数。我们可以使用`describe`函数获取关于数值变量的更多信息：

```
my_family.describe()

           ages      weights
count  5.000000     5.000000
mean  22.000000   102.400000
std   18.881208    59.070297
min    5.000000    44.000000
25%    8.000000    61.000000
50%   12.000000    83.000000
75%   42.000000   136.000000
max   43.000000   188.000000
```

我们可以看到`describe()`方法提供了关于DataFrame中两个整数列表的详细信息。在输出的第一行，我们看到列名。在随后的输出行中，我们得到七个不同的计算量，有助于总结每个变量。现在正是开始了解这些是什么的好时机，所以让我们开始：

- `count`：显示观测值的数量（我们确认每个列有五个观测值/案例）。
- `mean`：所有值的算术平均值。例如，家庭的平均年龄报告为22。
- `std`：标准差，衡量数据集相对于其均值的离散程度（即数据的分散程度）。
- `min`：指所有案例中的最小值或最低值。对于这个DataFrame，五是Dog的年龄，是所有家庭成员中最低的年龄。
- `25%`：第一四分位数顶部的分界线。如果我们把所有案例按年龄（或体重）排序并排成一排，然后我们可以将整体分成四组，每组包含相同数量的观测值。就像数轴一样，最小的案例会在左边，最大的在右边。最左边的组包含所有案例的四分之一，低端从五开始（Dog），高端是八（Bro）。所以第一四分位数是将前四分之一案例与其他四分之三案例分开的年龄（或任何其他变量）的值。注意，如果案例数量不能被四整除，该值是近似的。
- `50%`：将整个组分成两半的案例的中位数值，一半案例的值较高，一半较低。如果你仔细想想，中位数也是将第二四分位数与第三四分位数分开的分界线。
- `75%`：第三四分位数。这是将所有案例分成四个相等部分的第三条也是最后一条分界线。你可能想知道这些四分位数是什么以及它们有什么用。统计学家喜欢它们，因为它们能快速了解分布的形状。每个人都有分类和划分东西的经验——披萨片、扑克牌按花色分类、一盒饼干分装到盘子里——大多数人很容易想象出四个相等的组。
- `max`：最大值。正如你所料，`max`显示所有可用案例中的最高值。例如，在这个DataFrame中，Dad的体重最高：188。

对于一个小型简单数据集来说，这似乎包含了很多信息。然而，退一步讲，这些统计量提供了描述数值数据的强大方法，当你拥有包含数百或数千个案例的数据集时，它们非常有用。特别是，当我们有一个数值变量时，我们几乎总是希望至少有两个该数字集的摘要：一个集中趋势的度量和一个离散程度的度量。最常见的集中趋势度量是均值、中位数和众数。常见的离散程度度量是方差、标准差和四分位数——每一个都表示分布的伸展或压缩程度。正如你所看到的，在Python中，我们可以使用`describe`函数来获得前两个集中趋势度量（均值和中位数）以及作为离散程度度量的标准差和四分位数。我们将在本书后面更详细地探讨标准差。

虽然`dtype`和`describe`函数都很有用，但有时我们只想预览DataFrame中的几行。之前，我们输入`my_family`并看到了DataFrame中的所有行。然而，如果DataFrame有很多行，另一种方法是使用`head()`方法。我们提供一个参数，在本例中是2，来控制我们想要预览的行数。

### 访问DataFrame中的列

既然我们已经能够创建和排序DataFrame，那么如何访问其中存储的每个变量呢？我们可以使用DataFrame的名称加上列的名称来引用该列，如下所示：

```python
my_family['ages']

0    43
1    42
2    12
3     8
4     5
Name: ages, dtype: int64
```

如果你足够敏锐，可能会想：既然我们可以直接使用原始的`my_family_ages`变量，为什么还要费事把所有信息放入pandas DataFrame并使用这种方法来访问列呢？这是一个很好的问题，其答案也很重要。当我们创建`my_family` DataFrame时，我们*复制*了之前各个列表中的所有信息到一个全新的存储空间。因此，现在我们创建了`my_family` DataFrame，`ages`列实际上引用的是一个完全独立（但目前内容相同）的值向量。你可以通过向原始向量`my_family_ages`添加一个新数据点来轻松证明这一点：

```python
my_family_ages.append(11)
my_family_ages

[43, 42, 12, 8, 5, 11]
```

在第一行，我们使用`append()`方法将值11附加到存储在`my_family_ages`中的原始年龄列表末尾（也许我们家收养了一只年龄较大的猫）。在第二行，我们让Python报告列表`my_family_ages`现在包含的内容。我们可以看到Python报告`ages`现在包含原始的五个值以及列表末尾的新值11。

接下来，让我们重新检查DataFrame中的`ages`列：

```python
my_family['ages']

0    43
1    42
2    12
3     8
4     5
Name: ages, dtype: int64
```

当我们让Python报告DataFrame中的`ages`列时，你可以看到我们仍然只有原始的五个值的列表。这表明DataFrame及其组成部分列/列表现在是一个完全独立的数据对象。如果我们现在编写一行代码来更改其中一个原始变量，例如`my_family_names`，这将不会影响存储在DataFrame中的信息。

顺便说一下，如果我们确实想向DataFrame末尾添加一些数据，我们需要提供一整行数据，以便DataFrame的所有列都继续包含相同数量的观测值。下面是一个使用`loc()`方法将新行粘贴到现有`my_family` DataFrame末尾的示例：

```python
new_row = {'names': 'Cat', 'ages':11, 'hair':'Yellow', 'weights':18}
my_family.loc[len(my_family), : ] = new_row
my_family
```

| | names | ages | hair | weights |
|---|---|---|---|---|
| 0 | Dad | 43.0 | Black | 188.0 |
| 1 | Mom | 42.0 | Blonde | 136.0 |
| 2 | Sis | 12.0 | Brown | 83.0 |
| 3 | Bro | 8.0 | Brown | 61.0 |
| 4 | Dog | 5.0 | White | 44.0 |
| 5 | Cat | 11.0 | Yellow | 18.0 |

在第一行代码中（实际上在显示中分成了两行），我们创建了一个小的Python字典，其中包含列的名称和我们希望每个单元格具有的值。列名需要与`my_family` DataFrame中的完全匹配，并且新值需要与其各自列具有相同的数据类型。在第二行代码中，我们使用`loc[]`方法，它提供了一种切片`my_family` DataFrame的方式。在这种情况下，通过将行指定为`len(my_family)`，我们引用的是将跟随`my_family` DataFrame现有最后一行（即当前包含Dog的行）的新行的位置。逗号后的单个冒号表示我们希望同时访问`my_family`的所有列。从输出中你可以看到，我们已成功将包含Cat数据的`new_row`添加到了`my_family`的末尾。

对于Python中的许多不同类型的数据，包括列表和DataFrame，方括号允许切片数据的子集。例如，`my_list[3]`将给我们`my_list`的第四个元素。在pandas中使用方括号功能强大但也复杂，所以让我们看几个例子。以下所有方法都提供对DataFrame中一个特定单元格的访问，即Sis（第三行）的行，其索引为二，以及`ages`列，可以通过名称或其编号（它是DataFrame中的第二列，因此索引为一）来引用：

```python
print(my_family['ages'][2])
print(my_family.ages[2])
print(my_family.iloc[2, 1])
print(my_family.loc[2, 'ages'])

12
12
12
12
```

第一行命名列，然后提供切片索引2以访问Sis列。第二行使用我们之前未使用过的点表示法直接引用`ages`列。第三行使用`iloc`，意思是"整数位置"，并给出行然后列的索引。最后，第四行使用`loc`，我们在前面的示例中见过——在这种情况下，我们命名`ages`列以访问其第二个单元格。你应该随意使用这些方法中对你最有意义的任何一种。通过弄清楚如何访问此DataFrame中的不同单元格来练习至少一种技术将是一个好主意。

### 访问DataFrame中的特定行和列

记住DataFrame是一个矩形的二维结构，我们也可以访问单个行或列。根据我们之前使用`loc`和`iloc`的示例，以下是我们如何通过留空行索引来使用简写访问DataFrame的完整列：

```python
my_family.loc[ : , 'ages']

0       43
1       42
2       12
3        8
4        5
5       11
Name: ages, dtype: int64
```

同样，获取DataFrame整行的简写是留空列索引。例如，我们可以查看`my_family`的第二行：

```python
my_family.iloc[1, : ]
names              Mom
ages               42
hair           Blonde
weights           136
Name: 1, dtype: object
```

我们也可以提供一个行列表，而不仅仅是一行，如下所示：

```python
my_family.iloc[1:3,:]

      names  ages    hair  weights
1       Mom    53  Blonde      136
2       Sis    23   Brown       83
```

最后，我们可以同时子集化行和列：

```python
my_family.loc[1:3, ['ages', 'hair']]

   ages      hair
1   42    Blonde
2   12      Brown
3    8      Brown
```

如果你仔细观察用于选择列的符号，你会看到`'ages'`和`'hair'`被包含在使用方括号的列表中。提供列列表作为列选择器可以是一种方便的方法，用于并排检查两个或多个数据以寻找模式。我们也可以将像这个代码单元格中的表达式赋值给一个新变量：该新变量将提供对原始DataFrame的"视图"，而无需将`my_family`的选定部分复制到新位置。

### 使用条件评估生成DataFrame子集

处理数据时，我们经常需要过滤满足某些条件的行、列或单元格。例如，我们可能想要检查或处理某个年龄范围内的家庭成员子集。这种过滤策略使用逻辑条件来选择DataFrame的元素。因此，我们不必定义特定的索引从DataFrame中选择元素，我们也可以通过True和False的列表告诉Python包含或排除哪些元素。让我们看一些例子。首先通过提供True和False的列表来选择一些行：

```python
my_family[ [False, False, True, True, False, False] ]

   names  ages      hair  weights
2    Sis    12      Brown       83
3    Bro     8      Brown       61
```
