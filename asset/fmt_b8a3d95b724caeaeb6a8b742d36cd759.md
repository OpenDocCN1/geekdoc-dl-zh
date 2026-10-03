
**全连接部分**接收来自 RNN 或 CNN 的深度表示，并将其转换为最终的输出类别或类别分数。该组件由全连接层以及批归一化层和可选的 dropout 层（用于正则化）组成。

我们现在了解了深度学习文本分类器的通用元架构。在接下来的章节中，我们将深入探讨文本分类器的实践示例，并在过程中融入这一架构。具体来说，我们将研究识别 YouTube 视频评论中的垃圾邮件和对新闻文章进行分类。

### 使用 RNN 识别 YouTube 视频评论中的垃圾邮件

作为第一个示例，我们将探讨识别 YouTube 视频评论中垃圾邮件的问题。此示例的完整 Jupyter Notebook 可在本书代码仓库的`Chapter05/02_example.ipynb`目录下找到。数据包含带有二元标签的评论，指定评论是真实评论还是垃圾邮件。以下代码将 CSV 格式的评论加载到 pandas DataFrame 中：

```python
comments_df_list = []

comments_df_list = []

comments_df_list = []

comments_df_list = []

Shakira.csv'] for f in comments_file:

df = pd.read_csv(f,header=0)

comments_df_list.append(df)

comments_df = pd.concat(comments_df_list)

comments_df = comments_df.sample(frac=1.0)

print(comments_df.shape)

comments_df.head(5)
```

以下输出显示了 YouTube 评论的样本及其各个字段：

```
COMMENT_ID

102z12dfr5irwr5chwm3232gvnq2laqcdezn04

117z133ibkihkmaj3bfq22rilaxmp2yt54nb

331_2viQ_Qnc68Qq98m0mmx4rlprYiD6aYgMb2x3bdupEM

322z13cedgolkfvw3xey22kcnzrfm3egjj0z

133 LneaDw26bFugQanw0UtVOqzEgWt6mBD0k6SsEV7u968 AUTHOR DATE CONTENT ^(**CLASS**) Carlos I am going to blow Rueda 2015-05-22T15:04:20.310000 my mind 0 Debora

Favacho 2015-05-21T14:08:41.338000 BEST SONG EVER 0 (Debora X3333333333

Sparkle)

Hidden 2013-08-01T09:19:56.654000 Hi. Check out and 1 Love share our songs. Rafael 2015-01-25T20:57:46.039000 Check out this 1 Diaz Jr video on YouTube:

You guys should Jacob

Johnson NaN

check out this

EXTRAORDINARY 1 w...
```

在这里，我们从五个流行的 YouTube 视频中加载`.csv`文件，并将它们加载到 pandas DataFrame 中。从输出中我们可以看到，它显示了有效评论和垃圾邮件。`CONTENT`列包含评论文本，`CLASS`列对于垃圾邮件设置为 1，否则为 0。我们将使用以下代码，将所有评论大小的平均值作为每条评论的最大大小。任何词数超过此值的评论将被截断，以保持训练数据长度固定：

```python
average_comments_size = int(sum([len(c) for c

in comments_df.CONTENT])/comments_df.shape[0])

print(average_comments_size)
```

我们利用`vocabulary_processor`来预处理所有评论，并将数据按 80%到 20%的比例分割为训练集和测试集，如以下代码所示：

```python
vocabulary_processor =

tf.contrib.learn.preprocessing.VocabularyProcessor(average_comments_size) X_transform = vocabulary_processor.fit_transform(comments_df.CONTENT) X_transform = np.array(list(X_transform))

y = comments_df.CLASS.values

X_train, X_test, y_train, y_test =

model_selection.train_test_split(X_transform,

y, test_size=0.2, random_state=42)

n_words = len(vocabulary_processor.vocabulary_)
```

在本示例和本章后续示例中，我们将利用 TensorFlow estimator API 来创建、训练和测试模型。TensorFlow 中的 Estimators 提供了一个易于使用的接口，用于构建图、初始化变量、创建检查点文件以及保存摘要以供 TensorBoard 查看。我们将使用以下代码来创建`estimator`：

```python
def get_estimator_spec(input_logits, out_lb, train_predict_m): preds_cls = tf.argmax(input_logits, 1)

if train_predict_m == tf.estimator.ModeKeys.PREDICT:

return tf.estimator.EstimatorSpec(

mode=train_predict_m,

predictions={

'pred_class': preds_cls,

'pred_prob': tf.nn.softmax(input_logits)

})

tr_l = tf.losses.sparse_softmax_cross_entropy(labels=out_lb, logits=input_logits)

if train_predict_m == tf.estimator.ModeKeys.TRAIN:

adm_opt = tf.train.AdamOptimizer(learning_rate=0.01) tr_op = adm_opt.minimize(tr_l,

global_step=tf.train.get_global_step())

return tf.estimator.EstimatorSpec(train_predict_m, loss=tr_l, train_op=tr_op)

eval_metric_ops = {'accuracy':

tf.metrics.accuracy(labels=out_lb, predictions=preds_cls)}

return tf.estimator.EstimatorSpec(train_predict_m, loss=tr_l, train_op=tr_op)
```

`AdamOptimizer`用于优化损失函数，我们使用`tf.losses.sparse_softmax_cross_entropy`函数。该函数根据两个类别的 logits 概率分布和真实标签计算交叉熵：

```python
def rnn_model_fn(features, labels, mode):

comments_wd_vec = tf.contrib.layers.embed_sequence(

features[COMMENTS_FT], vocab_size=n_words, embed_dim=EMBED_DIMENSION)

comments_word_list = tf.unstack(comments_wd_vec, axis=1) rnn_cell = tf.nn.rnn_cell.GRUCell(average_comments_size) _, comments_encoding = tf.nn.static_rnn(rnn_cell,

comments_word_list, dtype=tf.float32)

logits = tf.layers.dense(inputs=comments_encoding,

units=2, activation=None)

return get_estimator_spec(input_logits=logits,

out_lb=labels, train_predict_m=mode)
```

如前一节所述，关于模型的文本分类元架构，我们使用了一个嵌入层后接一个`GRUCell`。GRU 的输出被送入一个全连接层以计算`logits`。`logits`输出随后被传递到 softmax 层以计算类别预测。本示例中使用的 GRU 单元与 LSTM 类似，不同之处在于它输出隐藏状态而没有控制门。因此，LSTM 比 GRU 多一个门。此外，与 LSTM 不同，GRU 可能无法记住长期的词语关联。然而，对于这个特定任务，这些差异可能并不显著。你也可以在代码中尝试用 LSTM 替换 GRU 单元，如下所示：

```python
run_config = tf.contrib.learn.RunConfig()
run_config = run_config.replace(model_dir='/tmp/models/', save_summary_steps=10, log_step_count_steps=10)
classifier = tf.estimator.Estimator(model_fn=rnn_model_fn, config=run_config)
```

我们使用`RunConfig`将模型检查点文件存储在`/tmp/models`目录下。日志和摘要步骤频率也从其默认值 100 修改为 10，以便在 TensorBoard 中更好地可视化。你也可以在代码中相应地修改这些值。最后，我们使用以下代码训练模型 200 步：

```python
train_input_fn = tf.estimator.inputs.numpy_input_fn(
    x={COMMENTS_FT: X_train},
    y=y_train,
    batch_size=128,
    num_epochs=None,
    shuffle=True)
classifier.train(input_fn=train_input_fn, steps=200)
```

输出

```
INFO:tensorflow:Saving checkpoints for 200 into /tmp/models/model.ckpt.
INFO:tensorflow:Loss for final step: 0.000836024.
```

模型在测试数据上进行评估，我们获得了 94%的准确率，如以下代码所示：

```python
test_input_fn = tf.estimator.inputs.numpy_input_fn(
    x={COMMENTS_FT: X_test},
    y=y_test,
    num_epochs=1,
    shuffle=False)
preds = classifier.predict(input_fn=test_input_fn)
y_predicted = np.array(list(p['pred_class'] for p in preds))
y_predicted = y_predicted.reshape(np.array(y_test).shape)
acc = metrics.accuracy_score(y_test, y_predicted)
print('Accuracy: {0:f}'.format(acc))
```

以下是上述代码的输出：

```
INFO:tensorflow:Restoring parameters from /tmp/models/model.ckpt200
Accuracy: 0.905612
```

为了可视化图表和训练过程，启动 TensorBoard 时将`logdir`指向我们在`RunConfig`中使用的相同路径。将浏览器指向`localhost:6006`（默认）以查看图表和绘图。我们可以看到损失随着训练步骤稳步下降，如下图所示：

![训练损失和步骤/秒](img/Image00053.jpg)

模型图的可视化显示了输入、嵌入层、RNN 单元、全连接层和 softmax 输出：

![文本分类模型](img/Image00054.jpg)

在嵌入投影中，我们还可以看到词嵌入被清晰地分离成模型学习到的两个簇。以下截图显示了与垃圾邮件相关的词语和与真实评论相关的词语的示例。这表明模型如何将与这两个类别相关的词向量推入不同的簇：

![使用 PCA 的词向量可视化](img/Image00055.jpg)

我们已经了解了如何使用基于 RNN 的深度学习模型进行文本分类。如前所述，我们也可以使用 CNN 进行文本分类，接下来我们将探讨这一点。

### 使用 CNN 按主题分类新闻文章

在这个示例中，我们将使用由新闻聚合器收集的新闻网页引用数据集。数据集中有四个类别，分别属于科技、商业、娱乐和健康新闻。本示例的完整 Jupyter Notebook 可以在本书代码仓库的`Chapter05/03_example.ipynb`目录下找到。

我们将首先查看此数据集的数据样本：

```python
news_df = pd.read_csv('data/newsCorpora.csv', delimiter='\t', header=None, names=['ID','TITLE','URL','PUBLISHER','CATEGORY','STORY','HOSTNAME','TIMESTAMP'])
news_df = news_df.sample(frac=1.0)
news_df.head(5)
```

数据集以表格格式表示如下：

| ID | TITLE | CATEGORY |

|---|---|---|

| 225897 | Fed's Dudley sees *relatively slow* rate hike... | b |

| 26839 | L'Wren Scott's death officially ruled as suicide | e |

| 32332 | Idina Menzel Says She *Benefited* From John Tr... | e |

| 188058 | Weak earnings and the dark cloud of Ukraine co... | b |

| 22176 | Android Wear- Google's latest PLAY | t |

这里，我们只对`TITLE`和`CATEGORY`列感兴趣。`CATEGORY`列将被设置为新闻所属的四个类别之一。这由字符`t`、`b`、`e`和`m`分别表示科技、商业、娱乐和健康。与前面的示例一样，我们取`TITLE`的平均大小作为最大文档大小，以固定训练实例的长度。

TensorFlow 的`vocabulary_processor`用于将每个`TITLE`文本预处理为单词列表，列表长度固定为平均标题大小。如果单词数大于平均标题大小，则文本被截断。如果小于平均标题大小，则用零填充。这通过以下代码实现：

```python
lencoder = LabelEncoder()
voc_processor = tf.contrib.learn.preprocessing.VocabularyProcessor(average_title_size)
X_transform = voc_processor.fit_transform(news_df.TITLE)
X_transform = np.array(list(X_transform))
y = lencoder.fit_transform(news_df.CATEGORY.values)
X_train, X_test, y_train, y_test = model_selection.train_test_split(X_transform, y, test_size=0.2, random_state=42)
n_words = len(voc_processor.vocabulary_)
n_classes = len(lencoder.classes_)
```

与之前一样，使用带有稀疏 softmax 交叉熵的`AdamOptimizer`来训练模型。对于模型，我们将前一个示例中的`GRUCell`替换为一个卷积层后接最大池化层。过滤器数量设置为 5，过滤器高度设置为 3，宽度等于嵌入大小。因此，过滤器卷积每次处理三个单词，步长为 1，如步长参数中指定。卷积层数量设置为 1，以实现简单的架构和更快的训练。你可以尝试增加过滤器数量和卷积层数量。请注意，我们还将输入嵌入重塑为四维张量，最后一个通道维度为 1。以下代码展示了 CNN 模型的构建方式：
