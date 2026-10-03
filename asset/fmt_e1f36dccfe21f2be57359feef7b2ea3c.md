
`Flickr_8k.devImages.txt`：此文件包含开发或验证集的图像标识符列表。与训练集文件类似，每一行对应 `Flickr8k_Dataset` 文件夹中的一个图像标识符。此集合中的图像通常用于在开发阶段对模型进行微调和超参数调优。

`Flickr_8k.testImages.txt`：此文件包含测试集的图像标识符列表。此集合中的图像用于评估训练后图像描述模型的性能和泛化能力。每一行对应 `Flickr8k_Dataset` 文件夹中存在的图像标识符。

请注意，实际的图像文件（JPEG）位于 `Flickr8k_Dataset` 文件夹中，而标题文件（文本）以 `Flickr8k.token.txt`、`Flickr_8k.trainImages.txt`、`Flickr_8k.devImages.txt` 和 `Flickr_8k.testImages.txt` 的形式存在。这些文件共同为 Flickr8k 数据集上图像描述模型的训练、验证和测试提供了必要的数据。标题文件中提供的图像标识符可用于将标题与其在 `Flickr8k_Dataset` 文件夹中的相应图像文件关联起来。

## 准备数据

在将数据输入 AI 模型之前，我们需要对图像和文本数据进行预处理。让我们打开一个 Google Colab 笔记本，首先使用以下代码下载数据：

```
!wget https://github.com/jbrownlee/Datasets/releases/download/Flickr8k/Flickr8k_Dataset.zip
!wget https://github.com/jbrownlee/Datasets/releases/download/Flickr8k/Flickr8k_text.zip
```

压缩文件下载到 Colab 后，我们需要解压它们。参考以下代码：

```
!unzip -q Flickr8k_Dataset.zip
!unzip -q Flickr8k_text.zip
```

获取所需的文件和文件夹后，我们可以删除压缩文件，因为它们不再需要了。参考以下代码：

```
!rm Flickr8k_Dataset.zip Flickr8k_text.zip
```

我们现在需要导入必要的库，如下所示：

```python
import numpy as np
import pandas as pd
import tensorflow as tf
from PIL import Image
import os
import joblib
import matplotlib.pyplot as plt
from tqdm.notebook import tqdm
from google.colab import drive

drive.mount('/gdrive')
```

在第 6 行，我们导入了 `joblib` 库。它是一个 Python 库，提供了用于高级函数和对象序列化的工具。它有助于高效地将 Python 对象存储到磁盘或从磁盘加载，以便后续使用或分发。我们将使用 `joblib` 将昂贵计算的结果存储在磁盘上，避免每次重新计算。这在处理机器学习模型或大型数据集时尤其有益，因为它可以通过消除冗余计算显著加快开发和实验速度。

我们还在第 9 行导入了 `tqdm` 库。它是一个 Python 库，提供了一种简单直观的方式来为循环或耗时任务创建进度条。该库旨在通过显示进度条和预计剩余完成时间来增强循环迭代过程。

我们将 Google Drive 挂载到 Colab 笔记本，用于存储和加载可序列化的对象。

我们将使用 Pandas 库来读取文本文件。Pandas 库提供了 `read_csv()` 函数，可以读取各种文件格式，包括 `.txt` 文件，并将其解析为 pandas DataFrame。让我们按照以下代码读取 `Flickr8k.token.txt` 文件：

```python
cap_df = pd.read_csv("Flickr8k.token.txt", sep="\t", header=None)
cap_df.columns = ["file_name", "caption"]
```

我们在上述代码中使用 `read_csv()` 读取 `Flickr8k.token.txt` 文件。`sep` 参数设置为 `\t`，以指定文件为制表符分隔。文件读取后，`cap_df` 成为一个包含 `Flickr8k.token.txt` 文件内容的 pandas DataFrame。由于文本文件中没有标题，我们为 DataFrame 定义了列名。让我们使用 `head()` 命令查看数据，如下图所示：

![](img/Figure_12.1.png)

图 12.1：标题 DataFrame

现在我们可以使用 pandas 的功能对此 DataFrame 执行各种数据操作和分析操作。

如上所述，`Flickr8k.token.txt` 文件包含每个图像文件的五个标题。我们可以在上图中看到 `file_name` 列包含图像的实际文件名和标题 ID。我们需要实际的文件名来从 `Flickr8k_Dataset` 文件夹中读取图像。因此，我们需要从文件名中移除 `#` 字符和标题 ID。我们还将把 `./Flicker8k_Dataset/` 附加到实际文件名上，以保持完整的路径名作为文件名。参考以下代码：

```
cap_df["file_name"] = cap_df["file_name"].apply(lambda x: x.split("#")[0])
cap_df["file_name"] = cap_df["file_name"].apply(lambda x: "./Flicker8k_Dataset/"+x)
```

在上面的代码第 1 行中，我们应用了一个 lambda 函数，将 DataFrame 中 `file_name` 列的值按 `#` 字符分割，并仅保留分割后的第一部分。然后将修改后的值重新赋值给 `file_name` 列。第 2 行的代码将字符串 `./Flicker8k_Dataset/` 添加到 DataFrame 中 `file_name` 列的每个值前面。然后将修改后的值重新赋值给 `file_name` 列。

我们现在可以对 `caption` 列中的数据进行预处理。请参考下面的代码：

```
cap_df["caption"] = cap_df["caption"].str.replace('[^\w\s]','', regex=True)
cap_df["caption"] = cap_df["caption"].apply(lambda x: x.lower().strip())
cap_df["caption"] = cap_df["caption"].apply(lambda x: "[START] "+x+" [END]")
```

上面代码的第一行使用正则表达式（regex）从 DataFrame 中 `caption` 列的值里移除非字母数字和非空白字符。第二行将 `caption` 列中的值转换为小写，并移除每个值的首尾空白字符。最后一行分别在 `caption` 列每个值的开头和结尾添加字符串 `[START] ` 和 ` [END]`。然后将修改后的值重新赋值给 `caption` 列。

我们将简要讨论为什么需要在标题的开头和结尾添加字符串 `[START] ` 和 ` [END]`。在这个应用中，我们将为图像生成标题或序列。在使用序列到序列（Seq2Seq）模型时，通常会在输入和输出序列中添加特殊的开始和结束序列符号。开始符号标记序列的起点，它向模型发出新序列开始的信号，并作为生成后续单词或标记的初始输入。结束符号表示序列的结束，它帮助模型理解何时停止生成输出标记，并作为终止条件。

我们现在可以显示修改后的 DataFrame `cap_df` 的前五行，以检查先前操作所做的更改：

![](img/Figure_12.2.png)

图 12.2：预处理后的标题 DataFrame

有些标题的单词数量很少，有些则很多。让我们首先从 `cap_df` 中找出单词数小于等于 5 个和大于 30 个的行。请参考以下代码：

```
MIN_SEQ_LENGTH = 5
MAX_SEQ_LENGTH = 30
images_to_remove = cap_df[cap_df["caption"].apply(lambda x: len(x.split())<=MIN_SEQ_LENGTH or len(x.split())>MAX_SEQ_LENGTH)]
```

上面的代码定义了两个变量 `MIN_SEQ_LENGTH` 和 `MAX_SEQ_LENGTH`，分别表示允许的最小和最大序列长度。然后它过滤 DataFrame `cap_df`，以识别标题长度超出指定范围的图像。上面的第 3 行对 DataFrame 中 `caption` 列的每个值应用 lambda 函数，并创建一个名为 `images_to_remove` 的新 DataFrame，其中包含标题长度（以单词数计）小于等于 `MIN_SEQ_LENGTH` 或大于 `MAX_SEQ_LENGTH` 的行。让我们看看新 DataFrame `images_to_remove` 的片段，如下图所示：

![](img/Figure_12.3.png)

图 12.3：要移除的图像

我们现在将从 `images_to_remove` DataFrame 的 `file_name` 列中检索值，并将它们转换为同名的 Python 列表，即 `images_to_remove`。接下来，我们将根据 `images_to_remove` 列表中的值过滤 `cap_df` DataFrame。请参考以下代码：

```
images_to_remove = images_to_remove["file_name"].to_list()
cap_df = cap_df[~cap_df["file_name"].isin(images_to_remove)]
```

在第 1 行中，我们创建了 `images_to_remove` 列表。在第 2 行中，`isin()` 方法检查 `cap_df` 中 `file_name` 列的值是否存在于 `images_to_remove` 列表中。波浪号（`~`）运算符对条件取反，选择 `file_name` 值**不在** `images_to_remove` 列表中的行。我们将此操作的结果重新赋值给 `cap_df`，从而有效地从 `cap_df` 中移除 `file_name` 与 `images_to_remove` 中任何文件名匹配的行。

我们现在得到了 `cap_df` DataFrame，其中所有图像文件名对应的标题都多于 5 个单词且少于等于 30 个单词。`images_to_remove` 列表不再需要，我们可以使用以下代码将其删除：

```
del images_to_remove
```

`Flickr_8k.trainImages.txt` 文件包含 6000 张训练图像的名称。我们需要读取该文件以生成训练数据集。请参考以下代码：

```
train_df = pd.read_csv("Flickr_8k.trainImages.txt", header=None)
train_df.columns = ["file_name"]
```

如上所示，DataFrame 中只有一列，我们将其命名为 `file_name`。类似地，我们读取 `Flickr_8k.testImages.txt` 文件来构建 1000 张图像的测试集。请参考以下代码：

```
test_df = pd.read_csv("Flickr_8k.testImages.txt", header=None)
test_df.columns = ["file_name"]
```

与之前在 `cap_df` DataFrame 上执行的操作一样，我们将在 `train_df` 和 `test_df` DataFrame 中的实际文件名前追加 `./Flicker8k_Dataset/`，以将完整路径名作为文件名：

```
train_df["file_name"] = train_df["file_name"].apply(lambda x: "./Flicker8k_Dataset/"+x)
test_df["file_name"] = test_df["file_name"].apply(lambda x: "./Flicker8k_Dataset/"+x)
```

我们现在可以根据 `train_df` 和 `test_df` 中各自的 `file_name` 列的值来过滤 `cap_df` DataFrame。我们将过滤后的训练和测试数据分别重新赋值给 `train_df` 和 `test_df`。请参考以下代码：

```
train_df = cap_df[cap_df["file_name"].isin(train_df["file_name"])]
test_df = cap_df[cap_df["file_name"].isin(test_df["file_name"])]
```

### 构建图像处理模型

为了从图像数据中提取有意义的特征，我们将使用预训练模型。在将图像数据输入模型之前，我们需要读取图像并对它们进行预处理。在这种情况下，我们将使用 `tf.keras.applications.xception.Xception` 中可用的 Xception 模型架构。Xception 是对卷积神经网络中 inception 模块的一种诠释。我们还将编写一个名为 `extract_image_features` 的函数，该函数接收预训练模型和图像文件名来读取和预处理图像。请参考以下代码：

```python
image_model = tf.keras.applications.xception.Xception(include_top=False, pooling='avg')

def extract_image_features(model, files):
    features = {}
    for filename in tqdm(files):
        image = Image.open(filename)
        image = image.resize((299,299))
        image = np.expand_dims(image, axis=0)
        image = image/255.0
        feature = model.predict(image, verbose=0)
        features[filename] = feature
    return features
```

如上面的代码所示，我们创建了一个 `tf.keras.applications.xception.Xception` 的实例，命名为 `image_model`。我们没有包含预训练 Xception 架构顶部的全连接层。该模型使用 "imagenet" 权重进行预训练。在 `extract_image_features` 函数中，我们遍历所有输入图像文件名，并使用 PIL 库中 `Image` 类的 `open()` 函数读取图像。我们将图像大小调整为 (299x299)，因为这是 Xception 模型的默认输入图像大小。在第 8 行，我们使用 NumPy 库的 `expand_dims` 函数为图像数组添加了一个额外的维度。`expand_dims` 函数接收原始数组，并在指定的轴上插入一个新维度，有效地将其转换为三维数组。添加的维度大小为 1，而其他维度则保持与原始图像数组相同。在第 8 行，我们对像素值进行了归一化处理。

我们将预处理后的图像输入到 Xception 模型实例中。然后将预测的图像特征存储在一个字典中，其中键是图像文件名，值是对应的特征向量。

请理解，使用 Xception 模型为整个训练数据集预测图像特征是非常耗时的。运行可能需要一个小时。因此，一旦训练图像的特征向量创建完成，将包含所有向量的整个字典保存到磁盘是安全的。请参考下图：

```python
features = extract_image_features(image_model, train_df["file_name"])
joblib.dump(features, "train_features.p")
```

如上面的代码所示，我们调用了 `extract_image_features` 函数，传入 Xception 模型实例和 `train_df` DataFrame 作为参数。然后使用 `joblib` 的 `dump()` 函数将生成的名为 `features` 的字典保存到文件 `train_features.p` 中。我们现在可以下载 `train_features.p` 文件或将其保存到 Google Drive 以备将来使用。

### 构建图像描述模型

除了图像数据，我们还需要处理用于图像描述的文本数据。我们需要一个文本向量化器来将文本特征映射为整数序列。让我们创建一个文本向量化器来处理描述文本，如下面的代码所示：

```python
vectorizer = tf.keras.layers.TextVectorization(
    standardize=None, ragged=True
)
vectorizer.adapt(list(cap_df["caption"]))
```
