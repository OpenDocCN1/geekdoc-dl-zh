
# 使用字符级 CNN 训练重复问题检测模型

## 训练函数

定义训练函数 `train()`，其参数包括训练数据、验证数据、最大句子长度、字符映射表、训练轮数、批次大小和类别数：

```python
def train(train_x1, train_x2, train_y, val_x1, val_x2, val_y, max_sent_len, char_map, epochs=2, batch_size=1024, num_classes=2):
    with tf.name_scope('Placeholders'):

        x1_pls = tf.placeholder(tf.int32, shape=[None, max_sent_len])
        x2_pls = tf.placeholder(tf.int32, shape=[None, max_sent_len])
        y_pls = tf.placeholder(tf.int64, [None])

        keep_prob = tf.placeholder(tf.float32) # Dropout
```

接下来，创建模型并计算 `logit`。计算 `logit` 与标签的 one-hot 编码之间的损失。使用学习率为 `0.001` 的 `Adam` 优化器优化损失。计算正确预测和准确率，如下所示：

```python
    predict = model(x1_pls, x2_pls, char_map, keep_prob)

    with tf.name_scope('loss'):

        mean_loss = tf.losses.softmax_cross_entropy(logits=predict,

                                                    onehot_labels=tf.one_hot(y_pls, num_classes))

    with tf.name_scope('optimizer'):

        optimizer = tf.train.AdamOptimizer(learning_rate=0.001)
        train_step = optimizer.minimize(mean_loss)

    with tf.name_scope('accuracy'):

        correct_prediction = tf.equal(tf.argmax(predict, 1), y_pls)
        accuracy = tf.reduce_mean(tf.cast(correct_prediction, tf.float32))

    saver = tf.train.Saver()
```

初始化所有权重的会话。对于每个 `epoch`，编码后的数据被打乱并输入模型。验证数据也遵循相同的流程：

```python
    with tf.Session() as sess:

        sess.run(tf.global_variables_initializer())

        train_indicies = np.arange(train_x1.shape[0])

        variables = [mean_loss, correct_prediction, train_step]
```

接下来，迭代 `epoch`，并在每个 `epoch` 内打乱训练数据，以提供稳健的训练：

```python
        iter_cnt = 0

        for e in range(epochs):

            np.random.shuffle(train_indicies)

            losses = []

            correct = 0
```

接下来，迭代并切分数据批次，如下所示。然后使用这些数据来训练和验证模型：

```python
            for i in range(int(math.ceil(train_x1.shape[0] / batch_size))):
                start_idx = (i * batch_size) % train_x1.shape[0]
                idx = train_indicies[start_idx:start_idx + batch_size]
```

接下来，组装 `feed` 字典并传递给会话，如下所示：

```python
                feed_dict = {x1_pls: train_x1[idx, :],

                             x2_pls: train_x2[idx, :],

                             y_pls: train_y[idx],

                             keep_prob: 0.95}

                actual_batch_size = train_y[idx].shape[0]

                loss, corr, _ = sess.run(variables, feed_dict=feed_dict)
```

接下来，使用计算出的损失和正确预测数来计算准确率：

```python
                corr = np.array(corr).astype(np.float32)

                losses.append(loss * actual_batch_size)

                correct += np.sum(corr)

                if iter_cnt % 10 == 0:

                    print("Minibatch {0}: with training loss = {1:.3g} and accuracy of {2:.2g}" \

                          .format(iter_cnt, loss, np.sum(corr) / actual_batch_size))

                iter_cnt += 1

            total_correct = correct / train_x1.shape[0]
            total_loss = np.sum(losses) / train_x1.shape[0]
            print("Epoch {2}, Overall loss = {0:.5g} and accuracy of

            {1:.3g}" \

                  .format(total_loss, total_correct, e + 1))
```

每五次迭代，准备验证数据并计算验证准确率，如下所示：

```python
            if (e + 1) % 5 == 0:

                val_losses = []

                val_correct = 0

                for i in range(int(math.ceil(val_x1.shape[0] /

                                             batch_size))):
                    start_idx = (i * batch_size) % val_x1.shape[0]

                    feed_dict = {x1_pls: val_x1[start_idx:start_idx + batch_size, :], x2_pls: val_x2[start_idx:start_idx + batch_size, :],

                                 batch_size], keep_prob: 1}

                    print(y_pls)

                    actual_batch_size = val_y[start_idx:start_idx +

                                             batch_size].shape[0]

                    loss, corr, _ = sess.run(variables,

                                             feed_dict=feed_dict)

                    y_pls: val_y[start_idx:start_idx +

                    corr = np.array(corr).astype(np.float32)
                    val_losses.append(loss * actual_batch_size)
                    val_correct += np.sum(corr)
```

接下来，计算匹配的准确率：

```python
                total_correct = val_correct / val_x1.shape[0]
                total_loss = np.sum(val_losses) / val_x1.shape[0]
                print("Validation Epoch {2}, Overall loss = {0:.5g} and

                accuracy of {1:.3g}" \

                      .format(total_loss, total_correct, e + 1))
                if (e+1) % 10 == 0:

                    save_path = saver.save(sess, './model_{}.ckpt'.format(e))
                    print("Model saved in path:{}".format(save_path))
```

模型被保存，可以用于后续的推理，如下一节所示。

## 推理

接下来，创建一个函数来对测试数据执行推理。模型在上一步中已存储为检查点，此处用于推理。定义了输入数据的占位符，并定义了一个 `saver` 对象，如下所示：

```python
def inference(test_x1, max_sent_len, batch_size=1024):

    with tf.name_scope('Placeholders'):

        x_pls1 = tf.placeholder(tf.int32, shape=[None, max_sent_len])
        keep_prob = tf.placeholder(tf.float32) # Dropout

    predict = model(x_pls1, keep_prob)

    saver = tf.train.Saver()

    ckpt_path = tf.train.latest_checkpoint('.')
```

接下来，创建一个会话并恢复模型：

```python
    with tf.Session() as sess:

        sess.run(tf.global_variables_initializer())
        saver.restore(sess, ckpt_path)

        print("Model restored.")
```

模型加载到会话后，分批输入数据，并存储预测结果：

```python
    prediction = []

    for i in range(int(math.ceil(test_x1.shape[0] / batch_size))):
        start_idx = (i * batch_size) % test_x1.shape[0]
        prediction

        += sess.run([tf.argmax(predict, 1)],

                    feed_dict={x_pls1:

                               test_x[start_idx:start_idx + batch_size, :], keep_prob:1})[0].tolist()
        print(prediction)
```

接下来，按顺序调用所有函数，以预处理数据、训练模型，并对测试数据执行推理：

```python
train_x1, train_x2, train_y, val_x1, val_x2, val_y, test_x1, test_x2, max_sent_len, char_map = pre_process()

train(train_x1, train_x2, train_y, val_x1, val_x1, val_y, max_sent_len, char_map, 100, 1024)

inference(test_x1, test_x2, max_sent_len)
```

一旦训练开始，你将看到训练过程和结果，如下所示：

验证轮次 25，总损失 = 0.51399，准确率为 1  

验证轮次 26，总损失 = 0.19037，准确率为 0.889  

验证轮次 27，总损失 = 0.15886，准确率为 1  

验证轮次 28，总损失 = 0.15363，准确率为 1  

验证轮次 29，总损失 = 0.098042，准确率为 1  

验证轮次 30，总损失 = 0.10002，准确率为 1  

`Tensor("Placeholders/Placeholder_2:0", shape=(?,), dtype=int64)`

经过 30 个轮次的训练后，模型在验证数据上能够达到 100% 的准确率。我们需要进一步研究如何训练一个模型来检测重复项，这里以 Quora 问题对为例。

### 总结

在本章中，我们学习了如何使用基于字符的 CNN，通过训练一个模型来搜索重复对。字符 CNN 为我们提供了灵活性，可以训练包含未知字符的模型，并且它比词级嵌入更具通用性。类似的网络可以用于搜索、匹配和去重。

在下一章中，我们将学习如何使用 LSTM 训练一个用于**命名实体识别**（**NER**）的模型。

### 使用字符 LSTM 进行命名实体识别

人类在处理重复性任务时，由于肌肉记忆和注意力分散，容易出错。注意力分散通常被称为**大脑疲劳**，在这种状态下，大脑倾向于以自动驾驶模式运行，无需思考行动和反应。因此，迫切需要改进传统的用户界面，从根本上改变我们与机器交互的方式，以确保在回答问题时不会丢失信息或出错。这类用户界面也是一个非常重要的研究领域，因为它们对客户服务、搜索界面和人机交互等多个应用领域都有重要影响。

为了开发这样的界面，一项基本任务是理解和解释用户输入的句子。这样的界面应该能够识别句子中的单词，以及它们对阅读句子的用户所传达的含义。这个过程被称为**命名实体识别**（**NER**），其目标是在文本中找到（并分类）命名实体。NER 属于信息检索的更广泛领域，通常也被称为**实体识别**、**实体分块**和**实体抽取**。

在 NER 中，实体是预定义的类别，例如人名、组织名、地点名、时间等。NER 允许计算机程序将句子 *I will meet you at Burj Khalifa for a cup of coffee at 7:30 PM tomorrow* 解释为 *I will meet you at (Burj Khalifa)[Location] for a cup of (coffee)[Food] at (7:30 PM)[Time] (tomorrow)[Date]*。在这个例子中，算法检测并分类了一个双标记的位置、一个单标记的食物项、一个时间表达式和一个日期。

NER 通常被认为是一个序列标注问题，使用的方法包括**隐马尔可夫模型**（**HMM**）、**决策树**、**最大熵**（**ME**）模型、**支持向量机**（**SVMs**）和**条件随机场**（**CRFs**）。然而，在最近的文献中，深度学习已被广泛用于识别命名实体。由于有大量数据可用于构建算法，深度学习已经证明它可以超越传统方法，同时在泛化其学习能力方面也表现出鲁棒性。

需要注意的是，最先进的英语 NER 系统已经达到了接近人类的性能。例如，最好的系统得分为 93.39% 的 F 值，而人类标注者大约为 97%。

### 使用深度学习进行 NER

深度学习提供了一个很好的机会，可以利用大量数据来提取 NER 的最佳特征。通常，NER 的深度学习方法使用**循环神经网络**（**RNN**），因为该问题被设定为一个序列标注任务。RNN 不仅能够处理可变长度的输入；这种神经网络的变体，称为**长短期记忆**（**LSTM**），具有长期记忆，这对于理解给定句子中单词之间非平凡的依赖关系非常有用。LSTM 的变体，称为**双向 LSTM**，不仅能够理解长期依赖关系，还能从句子的两侧理解句子中单词之间的关系。

在本章中，我们将使用深度学习和 LSTM 构建一个 NER 系统。然而，在我们尝试理解如何构建这样的系统之前，我们将先看看将用于我们深度学习模型的数据（以及我们将处理数据的格式）。

### 数据

最常用于测试和基准测试 NER 的数据是 CoNLL2003 数据集，这是一个与语言无关的 NER 共享任务。该数据集包含训练集、开发集和测试集文件，以及一个大型未标注数据文件。开发集文件用于调整学习方法的参数，而训练数据用于使用调整后的参数训练模型，并在测试集上进行测试。
