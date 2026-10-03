
6. `doc = nlp(pathlib.Path(input_file).read_text(encoding="utf-8"))`

7. 

8. `vocab = []`

9. `for token in doc:`

10.   `if token.is_alpha:`

11.     `vocab.append(token.text.lower())`

12. `vocab = list(set(vocab))`

我们从给定的文本文件中提取了分词。我们只选择由字母组成的分词，并将其文本转换为小写。我们获得了唯一的分词集合，并创建了词汇表列表。

我们需要从词汇表列表创建一个 TensorFlow 数据集。然后，我们将从 Keras 的`TextVectorization`层创建一个向量化器。`TextVectorization`层可以将单词（字符串）转换为其相应的词汇索引。请参考以下代码：

```
1. import tensorflow as tf
2. 
3. dataset = tf.data.Dataset.from_tensor_slices(vocab)
4. 
5. vectorizer = tf.keras.layers.TextVectorization(
6.   max_tokens=len(vocab),
7.   output_mode='int',
8.   output_sequence_length=10)
```

我们提供了向量化器要使用的最大分词数，即词汇表长度。输出序列将具有固定的长度 10。如果输入中没有 10 个单词，输出将被零填充以使长度为 10。

向量化器通过使用`adapt`函数来学习词汇表。批处理值用于处理大型数据集，如下代码所示：

```
1. vectorizer.adapt(dataset.batch(64))
```

接下来，我们将使用向量化器创建一个模型。模型的输入层应具有长度`(1,)`，以确保每次恰好传递一个字符串作为输入。让我们使用 TensorFlow 的 Sequential API 创建模型，如下所示：

```
1. model = tf.keras.models.Sequential()
2. model.add(tf.keras.Input(shape=(1,), dtype=tf.string))
3. model.add(vectorizer)
```

该模型只是将输入单词（字符串）映射为整数，即词汇索引。我们不需要显式地训练模型。我们现在可以使用这个向量化器模型来预测任何输入字符串的向量化形式，如下图所示：

![](img/Figure_8.34.png)

图 8.34：使用向量化器进行预测

给定的输入句子中有六个单词。模型通过获取每个单词的词汇索引来预测该句子的向量。由于有 6 个单词，而模型的输出序列长度定义为 10，因此输出中填充了 4 个零。如果我们运行一个 for 循环来获取词汇表中这些索引位置的值，将会找到相同的单词。

我们可以使用嵌入层将这些整数映射到学习到的嵌入。TensorFlow 提供了一个名为`Embedding`的层来执行此操作。该层接受输入参数`input_dim`，即要使用的词汇表大小。参数`output_dim`取密集嵌入输出的维度值。参数`input_length`是输入序列的长度，在我们的例子中是 10。请参考下图：

![](img/Figure_8.35.png)

图 8.35：嵌入层

`Embedding`层接收前面定义的向量化器模型的输出。我们使用了相同的输入句子。我们已经看到，向量化器模型的输出是一个大小为 10 的向量。`Embedding`层的输出形状为`(1x10x16)`，其中 1 是单个句子的批量大小，10 是输入中存在的单词（索引）数量，16 是为每个单词生成的向量大小。通过这种方式，我们可以将文本数据转换为向量嵌入，并进一步用于 NLP 相关任务。

### 使用 GloVe 进行嵌入

我们之前已经了解了用于词嵌入的全局向量（GloVe）。它是一种将单词转换为向量的无监督技术。GloVe 由斯坦福大学创建，其中一个 GloVe 模型为英语语法中约 60 亿个单词预定义了密集向量。其他预训练模型还有 420 亿和 8400 亿个分词。

我们需要先从其主页^(5)下载预训练的 GloVe 模型并解压。请参考以下代码：

```
1. !wget "http://nlp.stanford.edu/data/glove.6B.zip"
2. !unzip "glove.6B.zip"
```
