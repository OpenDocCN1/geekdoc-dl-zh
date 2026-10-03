
如上面的代码所示，我们使用 TensorFlow 的`TextVectorization`层创建了一个文本向量化器，将文本数据转换为数值向量。由于我们已经将描述文本转换为小写并移除了标点符号，因此将`standardize`参数设置为`None`。`ragged`参数表示输入数据是否可以具有不同的长度（不规则张量）。将其设置为`True`后，`TextVectorization`层可以处理不同长度的序列。

在第 4 行，我们在`vectorizer`对象上调用了`adapt`方法，使其从给定数据中学习词汇表。在适应过程中，`TextVectorization`层对文本进行分词，基于数据中的唯一标记构建词汇表，并为每个标记分配唯一的整数索引。适应完成后，`vectorizer`对象将准备好使用学习到的词汇表和分词方案将新文本数据转换为数值向量。

我们可以使用以下代码获取`vectorizer`对象的词汇表长度：

```
vocab_size = len(vectorizer.get_vocabulary())
```

让我们打印词汇表的前 10 个单词，如下图所示：

![](img/Figure_12.4.png)

图 12.4：向量化器词汇表示例

如上所示，除了从描述文本中提取的单词外，向量化器还添加了两个额外的标记。一个用于空字符串，另一个用于未知单词。

我们可以在示例句子上应用向量化器，获取文本的向量化形式，如下图所示：

![](img/Figure_12.5.png)

图 12.5：示例文本向量化

对于图像描述模型，我们必须将图像和文本一起作为输入传递。文本输入应该像下一个词预测应用那样构建。这里，我们需要传递一组单词，让模型预测下一个词。我们将对每个描述文本进行分块，使得每个词都由模型根据给定的前面连续词来预测。例如，如果描述文本是`"[START] a girl going into a wooden building [END]"`，我们将对该文本进行如下分块：

| 输入文本 | 要预测的词 |
| [START] | a |
| [START] a | girl |
| [START] a girl | going |
| [START] a girl going | into |
| [START] a girl going into | a |
| [START] a girl going into a | wooden |
| [START] a girl going into a wooden | building |
| [START] a girl going into a wooden building | [END] |

表 12.1：文本数据

首先，我们将确定给定数据集中描述的最大长度或词数。请参考以下代码：

```
max_length = max(cap_df["caption"].apply(lambda x:len(x.split())))
```

如上面的代码所示，我们对 DataFrame`cap_df`中`"caption"`列的每个元素应用了一个 lambda 函数。该 lambda 函数将每个描述拆分为单词，并返回结果单词列表的长度。`max(...)`函数计算`"caption"`列中所有描述长度的最大值，并将最大值赋给`max_length`变量。我们将在进一步处理描述时使用这个最大长度来将序列填充到固定长度。

如上所示，我们将编写一个函数来对描述文本进行分块。该函数还将生成模型的输入，其中图像输入和文本输入将被组合。描述中的下一个词将作为输出，从给定的图像输入和前面的词预测得到。请参考以下代码：

```
def get_data(df, features, vectorizer):

    while 1:

        for i, row in df.iterrows():

            image_feature = features[row["file_name"]][0]

            input_image, input_sequence, output_word = get_sequences(vectorizer, row["caption"], image_feature)

            yield [[input_image, input_sequence], output_word]

def get_sequences(vectorizer, caption, image_feature):

    input_image, input_sequence, output_sequence = list(), list(), list()

    word_sequence = vectorizer(caption).numpy()

    for i in range(1, len(word_sequence)):

        input_image.append(image_feature)

        input_sequence.append(tf.keras.utils.pad_sequences([word_sequence[:i]], maxlen=max_length)[0])

        output_sequence.append(word_sequence[i])

    return np.array(input_image), np.array(input_sequence), np.array(output_sequence)
```

上面的代码显示，`get_data()`函数创建了一个生成器，持续为字幕模型训练循环生成数据样本。该函数接收训练用的`DataFrame`、之前由`image_model`创建的特征字典以及`vectorizer`作为输入。在函数内部，`while`循环无限运行（`while 1`），使生成器能够持续生成数据样本。在循环内部，我们使用`for`循环遍历训练`DataFrame`中的每一行。该函数调用`get_sequences()`函数，传入`vectorizer`、`DataFrame`行中的字幕文本以及图像文件名。`get_sequences()`函数使用`vectorizer`将字幕文本转换为整数序列。然后，函数从第二个词（整数）开始遍历该序列，将向量化后的字幕文本转换为类似于上文表 12.1 所示的块。由于`vectorizer`会创建不规则张量，我们需要使用`tf.keras.utils.pad_sequences`将序列填充到相同长度（`max_length`）。`get_sequences()`函数返回三个 numpy 数组组成的元组。`get_data()`函数使用`yield`语句为给定`DataFrame`中的每一行生成包含`[[input_image, input_sequence], output_word]`的列表。这意味着每次生成器迭代将产生一对输入数据（`input_image`和`input_sequence`）以及相应的输出数据（`output_word`）。

我们可以通过传入`train_df` `DataFrame`来测试`get_data()`函数。由于该函数是一个生成器，我们将使用`next()`函数获取第一个单一输出。请参考下图：

![](img/Figure_12.6.png)

图 12.6：数据的形状

如上图所示，输出`x1`是图像向量，`x2`是输入文本，`y`是输出文本。对于此处使用的 Xception 架构，2048 是模型生成的图像向量的大小。此处的字幕文本是"[START] a child in a pink dress is climbing up a set of stairs in an entry way [END"。由于从开头（"[START]'）到倒数第二个词（'way'）共有 18 个标记或词，因此上述`x2`形状的第一维是 18。我们使用`vectorizer`和`pad_sequences`将每个输入文本块转换为 30 个整数的序列。因此，`x2`的第二维是 30。对于`y`，它只是 18 个单个词（整数），类似于上文表 12.1 所示的"要预测的词"列。

我们现在可以继续构建用于生成字幕的模型。

## 训练和评估字幕生成模型

从图像数据生成文本字幕是多模态学习的一个例子。由于在这种情况下我们同时处理图像和文本类型的数据，最终的模型不会完全是顺序的。我们将使用 TensorFlow 的函数式 API 来构建字幕生成模型。让我们首先尝试使用 LSTM 层处理文本数据的模型架构。

### 创建基于 LSTM 的模型

字幕生成模型将有三个主要组成部分：图像特征提取器、文本特征提取器和生成最终字幕的解码器。让我们定义一个函数来创建模型，如以下代码所示：

```
def create_model(vocab_size, max_length):

    img_input = tf.keras.Input(shape=(2048,))

    x = tf.keras.layers.Dropout(0.5)(img_input)

    img_feature = tf.keras.layers.Dense(256, activation='relu')(x)

    txt_input = tf.keras.Input(shape=(max_length,))

    x = tf.keras.layers.Embedding(vocab_size, 256, mask_zero=True)(txt_input)

    x = tf.keras.layers.Dropout(0.5)(x)

    txt_feature = tf.keras.layers.LSTM(256)(x)

    x = tf.keras.layers.Add()([img_feature, txt_feature])

    x = tf.keras.layers.Dense(256, activation='relu')(x)

    outputs = tf.keras.layers.Dense(vocab_size)(x)

    model = tf.keras.Model(inputs=[img_input, txt_input], outputs=outputs)

    sparse_cat_loss = tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True)

    model.compile(loss=sparse_cat_loss, optimizer='adam')

    return model
```

如上面的代码所示，`create_model()`函数接收词汇表大小和输入序列的最大长度作为输入。我们在这里定义了两个输入。首先，我们为图像数据定义了一个输入层，形状为`(2048,)`，表示每个输入图像有 2048 个特征。我们知道 Xception 模型生成的特征向量大小为 2048。我们应用了一个 dropout 层进行正则化，并应用了一个具有 256 个单元的密集层，将图像特征从 2048 压缩到 256。

我们为文本数据定义了另一个输入层，表示每个输入文本序列的最大长度为`max_length`。我们应用了一个嵌入层，将输入序列中的每个标记映射到密集向量表示。`vocab_size`参数指定词汇表中唯一标记的数量，嵌入大小设置为 256。我们应用了一个具有 256 个单元的 LSTM 层来处理输入的顺序文本数据。在第 11 行，图像和文本特征通过加法操作按元素组合。然后我们将组合后的特征输入到密集层。添加了具有`vocab_size`单元的最终输出层。该层产生模型的预测，每个单元代表词汇表中特定标记的概率。我们使用`tf.keras.losses.SparseCategoricalCrossentropy`损失函数编译模型，将`from_logits`参数设置为`True`，因为我们在最终层中没有使用任何 softmax 激活。

我们可以使用`tf.keras.utils.plot_model`工具创建和绘制模型，如以下代码所示：

```
captioner_model = create_model(vocab_size, max_length)

tf.keras.utils.plot_model(captioner_model)
```

模型的绘图如下图所示：

![](img/Figure_12.7.png)

图 12.7：基于 LSTM 的模型架构

如上图所示，该模型有两个输入：一个用于图像数据，另一个用于文本数据。我们现在可以正常开始训练过程。请参考以下代码：

```
generator = get_data(train_df, train_features, vectorizer)

captioner_model.fit(generator, epochs=20, steps_per_epoch=1000, verbose=1)
```

如上面的代码所示，我们首先调用`get_data()`函数生成输入数据，然后将生成器实例输入模型进行训练。

> 注意：我们可以尝试不同的模型，通过添加更多 LSTM/GRU 和 Dense 层、双向序列层（包装器）、每层更多单元、不同的预训练图像模型、更多轮数、不同的学习率、数据增强等。在使用不同的预训练图像模型时，我们必须检查其输入形状并相应地调整图像大小。这里，对于 Xception 模型，我们将每个输入图像调整为`(299, 299)`。对于某些其他模型（例如，`MobileNetV3Large`、`DenseNet201`等），可能是`(224, 224)`。字幕模型`Input`层中的图像数据形状也应根据所使用的模型架构进行更改。

模型训练完成后，我们可以使用该模型为给定图像生成字幕。我们将创建两个函数。第一个函数将以与训练前预处理相同的方式预处理给定图像。然后该函数将使用图像模型生成给定图像的特征向量。第二个函数将从图像的特征向量生成字幕。请参考以下代码：

```
img_path = './Flicker8k_Dataset/3385593926_d3e9c21170.jpg'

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

```
def generate_desc(model, vectorizer, image_feature, max_length):

    caption = "[START]"

    for i in range(max_length):

        sequence = vectorizer(caption).numpy()

        sequence = tf.keras.utils.pad_sequences([sequence], maxlen=max_length)

        pred = model.predict([image_feature,sequence], verbose=0)

        pred_index = np.argmax(pred)

        word = vectorizer.get_vocabulary()[pred_index]

        if word is None:

            break

        if word == "[END]":

            caption = caption + " " + word

            break

        caption = caption + " " + word

    return caption

features = extract_image_features(image_model, [img_path])

description = generate_desc(captioner_model, vectorizer, features[img_path], max_length)

test_img = Image.open(img_path)

plt.imshow(test_img)

print(description)
```
