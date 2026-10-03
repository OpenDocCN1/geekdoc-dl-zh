
我们将使用一个名为 Pandas 的 Python 库来读取和处理 CSV 文件。我们将简要讨论 Pandas 库，然后再回到如何使用它处理我们的数据集。

### 使用 Python Pandas 进行数据操作

在数据分析和处理领域，Python Pandas 是一个强大的库，已成为数据科学家、分析师和研究人员的首选工具。Pandas 提供了一种高效且直观的方式来处理、清洗、转换和分析结构化数据，使其成为 Python 生态系统中不可或缺的资产。

Pandas 引入了两种主要的数据结构 `Series` 和 `DataFrame`，它们构成了该库数据操作的核心。`Series` 是一种一维标记数组，能够容纳各种数据类型；而 `DataFrame` 是一种二维表格数据结构，具有标记的轴（行和列）。这些灵活的数据结构实现了高效的数据存储和操作，使复杂的数据运算变得简单直接。

Pandas 提供了众多函数来从各种来源读取数据，如 CSV、Excel、SQL 数据库等。我们只需一行代码就能将数据加载到 `DataFrame` 中并进行探索。Pandas 提供了丰富的方法来汇总、筛选、排序和切片数据，使我们能够获得有价值的洞察并深入理解数据集。

真实世界的数据集通常很混乱，包含缺失值、不一致的格式和异常值。Pandas 提供了许多工具来清洗和预处理数据，包括处理缺失值、删除重复项、处理异常值和转换数据类型的函数。借助 Pandas，我们可以在分析前高效地清洗数据并确保其质量。

Pandas 提供了数据转换功能。我们可以应用数学和统计运算、基于现有列计算新列、重塑数据、合并和连接多个数据集，以及执行分组操作来聚合和汇总数据。这些转换使我们能够根据特定的分析需求来重塑和重构数据。

Pandas 构建在 NumPy 库之上，后者在 Python 中提供了高效的数值运算。这种集成实现了 Pandas 与其他科学计算库之间的无缝互操作。此外，Pandas 与 Scikit-learn（一种流行的机器学习库）集成良好，使我们能够为机器学习模型预处理和准备数据。

Python Pandas 彻底改变了我们处理和分析数据的方式。其直观的语法、强大的数据结构和丰富的功能使其成为必备工具。通过利用 Pandas 的功能，我们可以解锁有价值的洞察并做出数据驱动的决策。

在这个项目中，我们将使用 Pandas 读取 CSV 数据，并对数据集进行清洗和操作，以便进一步用序列模型进行分析。我们不需要安装 Pandas，因为 Google Colab 已预装了 Pandas。

## 数据清洗和预处理

我们的 Google Drive 中已经有了包含 CFPB 投诉的 CSV 文件。我们还将 Google Drive 挂载到了 Colab 笔记本。假设该 CSV 文件名为 `complaints.csv`。在 Pandas 中读取 CSV 文件非常简单。我们需要导入 Pandas 库并使用其 `read_csv()` 函数。该函数以 CSV 文件的路径作为输入，并从此文件创建一个 Pandas `DataFrame` 对象。请参考以下代码：

```
1. import pandas as pd
2. df = pd.read_csv("complaints.csv")
```

我们知道 `DataFrame` 对象用于保存二维表格数据。在上面的代码中，我们创建了名为 `df` 的 `DataFrame` 对象。我们可以通过使用 `DataFrame` 对象的 `head()` 函数来查看数据的片段，如下所示：

![](img/Figure_10.5.png)

图 10.5：Pandas `head()` 函数

`DataFrame` 的 `shape` 属性返回行数和列数的元组，如下图所示：

![](img/Figure_10.6.png)

图 10.6：`DataFrame` 的 `shape`

我们可以看到数据集中有 76696 行和 18 列。我们不需要处理这全部 18 列。我们将只从数据集中选择名为 `'Product'`、`'Issue'`、`'Sub-issue'` 和 `'Consumer complaint narrative'` 的四列。`'Product'` 列包含投诉所涉及的金融产品名称。`'Issue'` 和 `'Sub-issue'` 列包含消费者在提交投诉时识别出的问题类型和子问题类型。`'Consumer complaint narrative'` 是消费者提交的投诉描述。该文本分类应用的目标是从给定的问题、子问题和消费者投诉描述中预测目标产品。

在 Pandas 中，我们可以通过传递要保留的列列表来获取列的子集。请参考以下代码：

```
1. df = df[['Product', 'Issue', 'Sub-issue', 'Consumer complaint narrative']]
```

我们的 `DataFrame` `df` 现在只包含四列，但行数与之前相同。如下图所示，我们可以通过从 `DataFrame` `df` 中仅选择 `"Consumer complaint narrative"` 列来查看样本投诉文本。请参考下图：

![](img/Figure_10.7.png)

图 10.7：样本投诉文本

在上图中，方括号内的值 `0` 表示索引为 `0` 的行的 `"Consumer complaint narrative"` 值。投诉文本中的个人身份信息已使用字母 `"x"` 进行掩码处理。

我们可以使用 `isna()` 函数检查 `DataFrame` 的每一列中是否存在缺失值。我们将在 `isna()` 后添加 `sum()` 函数，以获取每列缺失值的总数，如下图所示：

![](img/Figure_10.8.png)

图 10.8：`DataFrame` 中的缺失值

我们可以看到，在名为 `'Consumer complaint narrative'` 的列中有 43233 个缺失值。如果消费者投诉描述缺失，我们将无法进行任何文本分析。因此，我们将从数据框中删除这些缺失值。我们可以使用 Pandas 的 `dropna()` 函数来实现此目的，如下所示：

```
1. df = df.dropna()
```

我们将合并 Issue、Sub-issue 和 Consumer complaint narrative 列，创建一个名为 `"Complaints"` 的新列，如下所示：

```
1. df["Complaints"] = df["Issue"].map(str) + ". " + df["Sub-issue"].map(str) + ". " + df["Consumer complaint narrative"].map(str)
```

我们可以看到，我们将这三列像 Python 字符串一样进行了拼接。因此，我们必须将每列的值映射为字符串类型，然后进行拼接，并在它们之间保留句点和空格。我们现在可以删除这三列，如下所示：

```
1. df = df.drop(["Issue", "Sub-issue", "Consumer complaint narrative"], axis=1)
```

在 `drop()` 函数中，参数 `axis` 决定是按行还是按列删除给定的标签。值 `1` 表示按列删除标签。

我们现在可以开始对投诉文本进行一些基础清洗。首先，我们将使用 `lower()` 函数将文本转换为小写，如下图所示：

![](img/Figure_10.9.png)

图 10.9：将文本转换为小写

为了进一步分析，我们需要在投诉文本中仅保留字母和空格。任何其他字符，如标点符号、数字等，都将被移除。投诉文本中还有一些使用字符 `"x"` 掩码的个人信息实例。由于这些实例不包含有效信息，我们将把连续的 `"x"` 实例替换为空字符串。在 Pandas 中，我们可以将列值转换为字符串并使用 `replace()` 函数。我们可以使用正则表达式来查找和替换字符串中的字符。Python 正则表达式（简称 regex）是一种强大的模式匹配和文本处理工具。它允许我们基于特定模式来搜索、匹配和操作字符串。请参考以下代码：

```
1. df["Complaints"] = df["Complaints"].str.replace("[^a-z ]", " ", regex=True)
2. df["Complaints"] = df["Complaints"].str.replace("[x+]", " ", regex=True)
```

如上述代码所示，我们将 `"Complaints"` 列转换为字符串并使用了 `replace()` 函数。我们向 `replace()` 函数提供了 3 个参数。第一个参数是要替换的字符串或正则表达式模式，第二个是用于替换的空格字符串。第三个参数 `regex` 是一个布尔变量，用于确定第一个参数是否为正则表达式。

上述代码第 1 行中的第一个正则表达式模式是 `"[^a-z ]"`。方括号指定了要匹配的字符集。我们在方括号内列出了要匹配的字符范围。这里，我们指定匹配仅包含小写字符 `"a"` 到 `"z"` 和空格的文本。插入符号（`"^"`）对字符集取补。插入符号出现在字符集开头意味着我们要匹配并选择所有除小写 `a` 到 `z` 字母和空格之外的字符。一旦选中，这些字符就会被替换为第二个参数中提到的空格。因此，我们在投诉文本中仅保留小写字母和空格。回想一下，我们之前已经将所有字符转换为小写了。

上述代码第 1 行中的第一个正则表达式模式是 `"[x+]"`。加号 `"+"` 指定前面的字符出现一次或多次。这里，我们要将文本中出现一次或多次的字符 `"x"` 替换为空字符串。

我们还将只考虑文本中单词的词干形式。我们将使用 NLTK 的 Porter 词干提取器来实现这一点。让我们首先导入 NLTK 并下载必要的语料库，如下面的代码所示：

```
1. import nltk
2. nltk.download('stopwords')
3. nltk.download('punkt')
4. 
5. from nltk.stem import PorterStemmer
6. ps = PorterStemmer()
```

我们需要定义一个函数来获取每个单词的词干版本。我们还将维护一个数据集中所有可用唯一单词的列表。请参考以下代码：

```
1. all_words = []
2. 
3. def get_clean_text(text):
4.     words = text.split()
5.     if len(words)>10 and len(words)<=1000:
6.         clean_word_list = [ps.stem(word.strip()) for word in words]
7.         all_words.extend(clean_word_list)
8.         return " ".join(clean_word_list)
9.     else:
10.        return None
```

如上所示，我们定义了函数 `get_clean_text()`，它接收一个文本作为输入并将其拆分。拆分后，我们从给定文本中获得一个单词列表。通过上面第 5 行的 `if` 语句块，我们筛选出包含超过 10 个且少于等于 1000 个单词的投诉文本。任何少于 10 个单词的文本不包含太多信息，而超过 1000 个单词的文本则太长，难以分析。如果不满足此条件，函数将返回空值 `None`。在上面第 6 行中，我们使用了列表推导式。对于单词列表中的每个单词，我们首先使用 `strip` 函数去除前导和尾随空格。然后，我们使用 Porter 词干提取器提取词干。所有唯一的词干都存储在一个名为 `all_words` 的列表中，以生成我们数据集的词汇表。在将它们重新拼接后，函数使用 `join()` 函数返回清洗后的单词。

现在，我们可以将函数 `get_clean_text()` 应用于名为 `"Complaints"` 的 DataFrame 列，并在另一列名为 `"clean_text"` 的列中获得清洗后的文本，如下面的代码所示。此过程可能需要一些时间来运行：

```
1. df['clean_text'] = df['Complaints'].apply(get_clean_text)
```

由于函数 `get_clean_text()` 在文本中的单词数量少于 10 个或大于 1000 个时返回空值，我们将在 `"clean_text"` 列中得到一些空值。让我们从数据框中删除这些空值，如下面的代码所示：

```
1. df = df.dropna()
```

我们现在将处理 DataFrame 中的目标列 `"Product"`。`"Product"` 列中的值只是文本值。此列中只有三个可能的值，如下图所示：

![](img/Figure_10.10.png)

图 10.10：唯一的产品

我们需要使用 Scikit Learn 库中的 `LabelEncoder` 将这些字符串值转换为数值标签。我们还需要将整个数据集拆分为训练集和测试集。请参考以下代码：

```
1. from sklearn.preprocessing import LabelEncoder
2. from sklearn.model_selection import train_test_split
3. 
4. le = LabelEncoder()
5. df["target"] = le.fit_transform(df["Product"])
6. 
7. X_train, X_test, y_train, y_test = train_test_split(df["clean_text"], df["target"], test_size=0.3)
```

如上述代码所示，我们创建了一个 `LabelEncoder` 实例 `le`，并使用其 `fit_transform()` 函数将 DataFrame `df` 的 `"Product"` 列转换为整数编码标签。我们还使用了 `train_test_split()` 函数将数据集拆分为训练集和测试集，其中 30% 的数据保留在测试集中。

| 注意：为简单起见，我们这里仅使用了一次拆分来获取训练数据和测试数据。学习者理想情况下应该使用 `train_test_split()` 函数对训练数据进行另一次拆分，以获取训练集和验证集。在训练期间，验证集应传递给模型 `fit()` 函数的 `validation_data` 参数，而测试集应仅用于模型评估。 |

我们可以使用 `head()` 函数检查 DataFrame `df` 的 `"product"` 和 `"target"` 列的样本值，如下图所示：

![](img/Figure_10.11.png)

图 10.11：产品和目标值的样本

如上所示，`"Product"` 列中的文本值现在已编码为 `"target"` 列中的整数标签。Checking or Savings account 的值被编码为 0，Credit card or prepaid card 的值被编码为 1，Debt collection 的值被编码为 2。

此外，我们将从 `all_words` 列表中创建数据集的唯一单词集合或词汇表，如下面的代码所示：

```
1. all_words = list(set(all_words))
```

我们将导入 TensorFlow 并将训练集和测试集转换为 TensorFlow 张量。然后，我们将使用这两个张量创建 TensorFlow 数据集，并设置预定义的批次大小和 `AUTOTUNE`。请参考以下代码：

```
1. X_train = tf.convert_to_tensor(X_train)
2. X_test = tf.convert_to_tensor(X_test)
3. BATCH_SIZE = 64
4. 
5. train_ds = tf.data.Dataset.from_tensor_slices((X_train, y_train)).batch(BATCH_SIZE).prefetch(tf.data.AUTOTUNE)
6. test_ds = tf.data.Dataset.from_tensor_slices((X_test, y_test)).batch(BATCH_SIZE).prefetch(tf.data.AUTOTUNE)
```

我们现在将定义要用这些数据集训练的模型架构。

## 构建和训练序列模型

我们将使用 TensorFlow 的 `TextVectorization` 层创建一个用于将文本数据向量化的编码器。我们在第 8 章《探索 NLP 高级文本分析》中学习了 `TextVectorization` 层。训练数据集将传递给编码器，以使用 `adapt()` 函数从标记中学习或适应词汇表。通过 `adapt()` 函数，该层会分析数据集并创建一个词汇表。除了使用 `adapt()`，我们还可以使用 `TextVectorization()` 类的名为 `vocabulary` 的参数，并将 `all_words` 列表传递给它。参考以下代码：

```
1. VOCAB_SIZE = len(all_words)
2. 
3. encoder = tf.keras.layers.TextVectorization(
4.     max_tokens=VOCAB_SIZE)
5. 
6. encoder.adapt(train_ds.map(lambda text, label: text))
```
