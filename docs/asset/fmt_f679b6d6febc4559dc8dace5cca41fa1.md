
# 自定义层构建

为我们模型中需要的定制层构建一个`tf.keras.layers.Layer`总是更好。`PositionalEmbedding`就是这样一层。我们在**第 33 行**定义自定义图层。

## 位置嵌入层

我们用一个`Embedding`和一个`positional_encoding`层初始化这个层，就像在**第 44-51 行**上所做的那样。我们还在**线 54** 上定义了模型的尺寸。

Keras 让我们为定制层公开一个`compute_mask`方法。我们在第 56 行定义了这个方法。有关填充和遮罩的更多信息，可以阅读官方 TensorFlow 指南。

`call`方法接受`x`作为它的输入(**行 60** )。输入首先被嵌入(**行 65** )，然后位置编码被添加到嵌入的输入(**行 69** )，最后在**行 72** 返回。

```py
class PositionalEmbedding(Layer):
    def __init__(self, vocabSize, dModel, maximumPositionEncoding, **kwargs):
        """
        Args:
            vocabSize: The vocabulary size of the target or source dataset
            dModel: The dimension of the transformer model
            maximumPositionEncoding: The maximum length of a sentence in the dataset
        """
        super().__init__(**kwargs)

        # initialize an embedding layer
        self.embedding = Embedding(
            input_dim=vocabSize, output_dim=dModel, mask_zero=True
        )

        # initialize the positional encoding function
        self.posEncoding = positional_encoding(
            length=maximumPositionEncoding, depth=dModel
        )

        # define the dimensions of the model
        self.dModel = dModel

    def compute_mask(self, *args, **kwargs):
        # return the padding mask from the inputs
        return self.embedding.compute_mask(*args, **kwargs)

    def call(self, x):
        # get the length of the input sequence
        seqLen = tf.shape(x)[1]

        # embed the input and scale the embeddings
        x = self.embedding(x)
        x *= tf.math.sqrt(tf.cast(self.dModel, tf.float32))

        # add the positional encoding with the scaled embeddings
        x += self.posEncoding[tf.newaxis, :seqLen, :]

        # return the encoded input
        return x
```

---

## 前馈网络

为了构建前馈网络模块，如前一篇博文所示，我们打开了`pyimagesearch`目录中的`feed_forward.py`。

```py
# import the necessary packages
from tensorflow.keras import Sequential
from tensorflow.keras.layers import Add, Dense, Dropout, Layer, LayerNormalization
```

在**行 2 和 3** 上，我们导入必要的包。

```py
class FeedForward(Layer):
    def __init__(self, dff, dModel, dropoutRate=0.1, **kwargs):
        """
        Args:
            dff: Intermediate dimension for the feed forward network
            dModel: The dimension of the transformer model
            dropOutRate: Rate for dropout layer
        """
        super().__init__(**kwargs)

        # initialize the sequential model of dense layers
        self.seq = Sequential(
            [
                Dense(units=dff, activation="relu"),
                Dense(units=dModel),
                Dropout(rate=dropoutRate),
            ]
        )

        # initialize the addition layer and layer normalization layer
        self.add = Add()
        self.layernorm = LayerNormalization()

    def call(self, x):
        # add the processed input and original input
        x = self.add([x, self.seq(x)])

        # apply layer norm on the residual and return it
        x = self.layernorm(x)
        return x
```

在**第 6 行**，我们定义了自定义图层`FeedForward`。该层由一个`tf.keras.Sequential`模块(**行 17-23** )、一个`Add`层(**行 26** )和一个`LayerNormalization`层(**行 27** )初始化。顺序模型有一个密集层和漏失层的堆栈。这就是我们进入变压器子层的前馈网络。

`call`方法(**第 29 行**)接受`x`作为其输入。输入通过顺序模型并与原始输入相加，作为**线 31** 上的剩余连接。处理后的子层输出然后通过**线 34** 上的`layernorm`层。

然后输出在**线 35** 上返回。

---

## 费率明细表

为了构建学习率调度模块，我们打开了`pyimagesearch`目录中的`rate_schedule.py`文件。

```py
# import the necessary packages
import tensorflow as tf
from tensorflow.keras.optimizers.schedules import LearningRateSchedule
```

在**第 2 行和第 3 行**，我们导入对费率表重要的必要包。

```py
class CustomSchedule(LearningRateSchedule):
    def __init__(self, dModel, warmupSteps=4000):
        super().__init__()

        # define the dmodel and warmup steps
        self.dModel = dModel
        self.dModel = tf.cast(self.dModel, tf.float32)
        self.warmupSteps = warmupSteps

    def __call__(self, step):
        # build the custom schedule logic
        step = tf.cast(step, dtype=tf.float32)
        arg1 = tf.math.rsqrt(step)
        arg2 = step * (self.warmupSteps**-1.5)

        return tf.math.rsqrt(self.dModel) * tf.math.minimum(arg1, arg2)
```

在**第 6 行**上，我们构建了本文中实现的自定义`LearningRateSchedule`。我们把它命名为`CustomSchedule`(很有创意)。

在**第 7-13 行**，我们用必要的参数初始化模块。我们分别在**线 11** **和 13** 定义模型的尺寸和预热步骤的数量。

自定义时间表的逻辑如图**图 2** 所示。我们已经在 TensorFlow 的`__call__`方法中实现了相同的逻辑(来自**第 15-21 行**)。

---

## 损失准确度

我们构建了在`pyimagesearch`目录下的`loss_accuracy.py`中定义指标的模块。

```py
# import the necessary packages
import tensorflow as tf
from tensorflow.keras.losses import SparseCategoricalCrossentropy
```

在**行 2 和 3** 上，我们导入必要的包。

```py
def masked_loss(label, prediction):
    # mask positions where the label is not equal to 0
    mask = label != 0

    # build the loss object and apply it to the labels
    lossObject = SparseCategoricalCrossentropy(from_logits=True, reduction="none")
    loss = lossObject(label, prediction)

    # mask the loss
    mask = tf.cast(mask, dtype=loss.dtype)
    loss *= mask

    # average the loss over the batch and return it
    loss = tf.reduce_sum(loss) / tf.reduce_sum(mask)
    return loss
```

在第 6 行的**上，我们构建了我们的`masked_loss`函数。它接受真实标签和来自我们模型的预测作为输入。**

我们首先在 8 号线的**上制作掩模。标签不等于 0 时，掩码无处不在。以`SparseCategoricalCrossentropy`作为我们的损失对象，我们计算不包括**线 11 和 12** 上的掩模的原始损失。**

然后将原始损耗与布尔掩码相乘，得到第 15 行**和第 16 行**的屏蔽损耗。在**第 19 行**上，我们对屏蔽损失进行平均，并在**第 20 行**上将其返还。

```py
def masked_accuracy(label, prediction):
    # mask positions where the label is not equal to 0
    mask = label != 0

    # get the argmax from the logits
    prediction = tf.argmax(prediction, axis=2)

    # cast the label into the prediction datatype
    label = tf.cast(label, dtype=prediction.dtype)

    # calculate the matches
    match = label == prediction
    match = match & mask

    # cast the match and masks
    match = tf.cast(match, dtype=tf.float32)
    mask = tf.cast(mask, dtype=tf.float32)

    # average the match over the batch and return it
    match = tf.reduce_sum(match) / tf.reduce_sum(mask)
    return match
```

在第 23 行的**上，我们定义了自定义的`masked_accuracy`函数。这将是我们训练 transformer 模型时的自定义指标。**

在第 25 行的**上，我们构建布尔掩码。然后掩码在第 31** 行被转换为**预测的数据类型。**

**第 34 行和第 35 行**计算匹配(计算准确度所需的)，然后应用掩码以获得被屏蔽的匹配。

第 38 行和第 39 行用打字机打出火柴和面具。在**第 42 行**上，我们对屏蔽的匹配进行平均，并在**第 43 行**上将其返回。

---

## 编码器

在**图 3** 中，我们可以看到变压器架构中突出显示的编码器。如图**图 3** 所示，**编码器**是 N 个相同层的堆叠。每层由*两个*子层组成。

第一个是**多头自我关注机制**，第二个是简单的**位置式全连接前馈网络**。

[Vaswani 等人(2017)](https://arxiv.org/abs/1706.03762) 也在两个子层周围使用剩余连接和归一化操作。

我们在`pyimagesearch`目录中构建编码器模块，并将其命名为`encoder.py`。

```py
# import the necessary packages
import tensorflow as tf
from tensorflow.keras.layers import Dropout, Layer

from .attention import GlobalSelfAttention
from .feed_forward import FeedForward
from .positional_encoding import PositionalEmbedding
```

在**第 2 行和第 7 行**，我们导入必要的包。

```py
class EncoderLayer(Layer):
    def __init__(self, dModel, numHeads, dff, dropOutRate=0.1, **kwargs):
        """
        Args:
            dModel: The dimension of the transformer module
            numHeads: Number of heads of the multi head attention module in the encoder layer
            dff: The intermediate dimension size in the feed forward network
            dropOutRate: The rate of dropout layer
        """
        super().__init__(**kwargs)

        # define the Global Self Attention layer
        self.globalSelfAttention = GlobalSelfAttention(
            num_heads=numHeads,
            key_dim=dModel // numHeads,
            dropout=dropOutRate,
        )

        # initialize the pointwise feed forward sublayer
        self.ffn = FeedForward(dff=dff, dModel=dModel, dropoutRate=dropOutRate)

    def call(self, x):
        # apply global self attention to the inputs
        x = self.globalSelfAttention(x)

        # apply feed forward network and return the outputs
        x = self.ffn(x)
        return x
```

编码器是编码器层的堆叠。在这里的**第 10 行**上，我们定义了保存两个子层的编码器层，即全局自关注(**第 22-26 行**)和前馈层(**第 29 行**)。
