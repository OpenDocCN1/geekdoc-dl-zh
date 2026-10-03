
# 预测 mRNA 降解的深度学习模型

> 原文：<https://pub.towardsai.net/deep-learning-model-to-predict-mrna-degradation-1533a7f32ad4?source=collection_archive---------0----------------------->

## 深度学习

设计一个深度学习模型，该模型将使用包含 3000 多个 RNA 分子的 Eterna 数据集来预测 RNA 分子每个碱基的降解率。

![](img/e0b90f9bc193248c8770e9b4e406e510.png)

图片 1

mRNA 疫苗处于抗击新冠肺炎疫情病毒的最前沿，但它们也有局限性。信使 RNA (mRNA)分子的稳定性问题限制了我们将其包装在一次性注射器中，并使用制冷系统将其分发到世界各地。主要的挑战是设计一种稳定的 mRNA 疫苗，这种疫苗可以在全球范围内运输，因为一次切割可以使整个疫苗失效。研究人员还发现，mRNA 分子往往会快速降解，在这个项目中，我们将设计一个模型来预测降解率，这可以帮助科学家和研究人员在未来设计更稳定的疫苗。目前，为了克服这一问题，我们将这些疫苗冷藏，但这也是有限的，因为这些疫苗在世界上可供更少的人使用。*OpenVaccine:新冠肺炎 mRNA 疫苗降解预测*

![](img/f191fee23e9ffee959d333f89cd975eb.png)

图片 2

## 项目目标

在这个项目中，我们将探索我们的数据集，然后预处理序列、结构和预测循环类型特征，以便它们可以用于训练我们的深度学习 GRU 模型。最后预测公共数据集和测试数据集上的退化记录。

## 做好准备

我们将使用 `TensorFlow` 作为我们的主库来构建和训练我们的模型，并使用 `JSON`/`Pandas` 来接收数据。为了可视化，我们将使用 `Plotly` 和 `Numpy` 进行数据操作。

```
# Dataframe
import json
import pandas as pd
import numpy as np

# Visualization
import plotly.express as px

# Deeplearning
import tensorflow.keras.layers as L
import tensorflow as tf

# Sklearn
from sklearn.model_selection import train_test_split

# Setting seeds
tf.random.set_seed(2021)
np.random.seed(2021)
```

## 训练参数

- 目标列：`reactivity`，`deg_Mg_pH10`，`deg_Mg_50C`，`deg_pH10`，`deg_50C`
- `Model_Train`：如果要训练一个需要 1 小时训练的模型，则为 `True`。

```
# This will tell us the columns we are predicting
target_cols = ['reactivity', 'deg_Mg_pH10', 'deg_Mg_50C', 'deg_pH10', 'deg_50C']
Model_Train = True # True if you want to Train model which take 1 hour to train.
```

我们的模型性能度量是 `MCRMSE` (平均列式均方根误差)，它采用所有目标列的真实值的均方根误差。

![](img/aeb8e98b1e36850ff507d921843f43f3.png)

其中，和分别是实际值和预测值。

```
def MCRMSE(y_true, y_pred):
    ## Monte Carlo root mean squared errors 
    colwise_mse = tf.reduce_mean(tf.square(y_true - y_pred), axis=1)
    return tf.reduce_mean(tf.sqrt(colwise_mse), axis=1)
```

mRNA 降解数据可在 Kaggle 上获得。

## 列详细说明

- **id** — 样本的唯一标识符。
- **seq_scored** — 这应该与 `reactivity`、`deg_*` 和 `*_error_*` 栏的长度相匹配。
- **序列长度** — 序列的长度。
- **序列** — 描述 RNA 序列，每个样本的 A、G、U 和 C 的组合。
- **结构** — 由 `(`、`)` 和 `.` 组成的数组。捐献给基地的人物是成对的还是不成对的。
- **反应性** — 这些数字是用于确定 RNA 样品可能的二级结构的前 68 个碱基的反应性值。
- **deg_pH10** — pH10 在碱基或连接处无镁孵育后降解的可能性。
- **deg_Mg_pH10** — 在碱基或连接处与 pH10 的镁孵育后降解的可能性。
- **deg_50C** — 底座或连杆在 50 摄氏度下无镁培养后的降解可能性。
- **deg_Mg_50C** — 在底座或连杆处与镁在 50 摄氏度下孵育后降解的可能性。
- ***_error_*** — 反应性和 `deg_*` 栏中获得的实验值的计算误差。
- **predicted_loop_type** — 维也纳 bpRNA 指定的环类型，建议 S：成对茎，M：多环，I：内环，B：凸起，H：发夹环，E：悬空端，X：外环

## 观察数据

```
data_dir = "stanford-covid-vaccine/"
train = pd.read_json(data_dir + "train.json", lines=True)
test = pd.read_json(data_dir + "test.json", lines=True)
sample_df = pd.read_csv(data_dir + "sample_submission.csv")
```

我们有文本格式的序列、结构和预测循环类型。我们将把它们转换成数字符号，以便它们可以用于训练深度学习模型。然后，我们在从 `reactivity_error` 到 `deg_50C` 的列中有数组，我们将使用它们作为目标。

```
train.head(2)

print('Train shapes: ', train.shape)
print('Test shapes: ', test.shape)
```

```
Train shapes:  (2400, 19)
Test shapes:  (3634, 7)
```

测试数据集只有序列、结构、预测循环类型、序列长度、序列得分和 id。我们将使用一个测试数据集来预测公共排行榜分数的下降率。

## 信噪比分布

我们可以看到信噪比分布在 0 到 15 之间，大多数样本位于 0 到 6 之间。我们也有需要摆脱的负面价值观。

```
fig = px.histogram(
    train, 
    "signal_to_noise", 
    nbins=25, 
    title='signal_to_noise distribution', 
    width=800,
    height=400
)
fig.show()
```

![](img/d50f2b808378b966780685169b8ef076.png)

```
train = train.query("signal_to_noise >= 1")
```

## 序列测试长度

在观察序列长度分布后，我们知道我们有两个不同的序列长度，一个在 107，另一个在 130。

```
fig = px.histogram(
    test, 
    "seq_length", 
    nbins=25, 
    title='sequence_length distribution', 
    width=800,
    height=400
)
fig.show()
```

![](img/42a221c83f4e84f7ff940349483bbdf4.png)

## 将测试分为公共和私有数据帧

让我们根据序列长度分割我们的测试数据集。这样做将提高我们的 GRU 模型的整体性能。

```
public_df = test.query("seq_length == 107")
private_df = test.query("seq_length == 130")
```

创建一个字符到整数的字典，我们将使用它来转换我们的 RNA 序列，结构和预测循环类型为整数。

```
token2int = {x: i for i, x in enumerate("().ACGUBEHIMSX")}
token2int
```

```
{'(': 0, ')': 1, '.': 2, 'A': 3, 'C': 4, 'G': 5, 'U': 6, 'B': 7, 'E': 8, 'H': 9, 'I': 10, 'M': 11, 'S': 12, 'X': 13}
```

## 将数据帧转换为 3D 数组

下面的函数获取 Pandas 数据框并将其转换为 3D NumPy 数组。我们将使用它来转换培训功能和目标。

```
def dataframe_to_array(df):
    return np.transpose(np.array(df.values.tolist()), (0, 2, 1))
```

## 序列的符号化

下面的函数使用我们之前创建的字符串到整数字典，将训练特征转换为包含整数的数组。然后，我们将使用 `dataframe_to_array` 将数据集转换为 3D NumPy 数组。

```
def dataframe_label_encoding(
    df, token2int, cols=["sequence", "structure", "predicted_loop_type"]
):
    return dataframe_to_array(
        df[cols].applymap(lambda seq: [token2int[x] for x in seq])
    ) ## tokenization of Sequence, Structure, Predicted loop
```

## 预处理要素和标签

- 在我们的培训功能上使用标签认可功能。
- 将目标数据帧转换为 3D 数组。

```
train_inputs = dataframe_label_encoding(train, token2int) ## Label encoding
train_labels = dataframe_to_array(train[target_cols]) ## dataframe to 3D array to
```

## 培训和验证分离

将我们的训练数据分成训练集和验证集。我们使用信噪比过滤器来平均分配我们的数据集。

```
x_train, x_val, y_train, y_val = train_test_split(
    train_inputs, train_labels, test_size=0.1, random_state=34, stratify=train.SN_filter
)
```

## 预处理公共和私有数据帧

之前，我们根据序列长度将测试数据集分为公共数据集和私有数据集，现在我们将使用 `dataframe_label_encoding` 对其进行标记化和整形，使其成为 NumPy 数组，就像我们对训练数据集所做的一样。

```
public_inputs = dataframe_label_encoding(public_df, token2int)
private_inputs = dataframe_label_encoding(private_df, token2int)
```

## 培训/评估模型

### 建立模型

在直接进入深度学习模型之前，我们已经测试了其他梯度增强，如 Light GBM 和 CatBoost。当我们处理这个序列时，我用 BiLSTM 模型进行了实验，但是与线性激活的三重 GRU 模型相比，它们的表现都是最差的。

这个模型受到了最初模型的影响，我惊讶地发现，在不使用数据增强或特征工程的情况下，简单的 GRU 图层可以产生尽可能好的结果。

要了解更多关于 RNNs、LSTM 和 GRU 的信息，请参见[这篇博文](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)。

```
def build_model(
    embed_size, # Length of unique tokens 
    seq_len=107, # public dataset seq_len
    pred_len=68, # pred_len for public data
    dropout=0.5, # trying best dropout (general)
    sp_dropout=0.2, # Spatial Dropout
    embed_dim=200, # embedding dimension
    hidden_dim=256, # hidden layer units
):
    inputs = L.Input(shape=(seq_len, 3)) 
    embed = L.Embedding(input_dim=embed_size, output_dim=embed_dim)(inputs)
    reshaped = tf.reshape(
        embed, shape=(-1, embed.shape[1], embed.shape[2] * embed.shape[3])
    )
    hidden = L.SpatialDropout1D(sp_dropout)(reshaped)
    # 3X BiGRU layers
    hidden = L.Bidirectional(
        L.GRU(
            hidden_dim,
            dropout=dropout,
            return_sequences=True,
            kernel_initializer="orthogonal",
        )
    )(hidden)
    hidden = L.Bidirectional(
        L.GRU(
            hidden_dim,
            dropout=dropout,
            return_sequences=True,
            kernel_initializer="orthogonal",
        )
    )(hidden)
    hidden = L.Bidirectional(
        L.GRU(
            hidden_dim,
            dropout=dropout,
            return_sequences=True,
            kernel_initializer="orthogonal",
        )
    )(hidden)
    # Since we are only making predictions on the first part of each sequence,
    # we have to truncate it
    truncated = hidden[:, :pred_len]
    out = L.Dense(5, activation="linear")(truncated)
    model = tf.keras.Model(inputs=inputs, outputs=out)
    model.compile(optimizer="Adam", loss=MCRMSE) # loss function as of Eval Metric
    return model
```

## 建筑模型

通过添加嵌入大小(14)来构建我们的模型，我们将使用其他参数的默认值。

- 序列长度：107
- 预测长度：68
- 退学率：0.5
- 空间落差：0.2
- 嵌入尺寸：200
- 隐藏层尺寸：256
