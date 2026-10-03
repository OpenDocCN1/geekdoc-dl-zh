
# 编码器

```py
class Encoder(keras.models.Model):
    def __init__(self, vocab_size, num_hidden=256, num_embedding=256, batch_size=16):
        super(Encoder, self).__init__()
        self.batch_size = batch_size
        self.num_hidden = num_hidden
        self.num_embedding = num_embedding
        self.embedding = keras.layers.Embedding(vocab_size, num_embedding)
        self.gru = keras.layers.GRU(num_hidden, return_sequences=True,
                                    recurrent_initializer='glorot_uniform',
                                   return_state=True)

    def call(self, x, hidden):
        embedded = self.embedding(x) #converts integer tokens into a dense representation
        rnn_out, hidden = self.gru(embedded, initial_state=hidden)
        return rnn_out, hidden
    def init_hidden(self):
        return tf.zeros(shape=(self.batch_size, self.num_hidden))
```

读者应该注意 GRU 实现中的两个非常重要的参数：`return_sequences` 和 `return_state`。`return_sequences` 确保 GRU 输出每个时间步的隐藏状态。请记住，我们需要这些信息来访问输入序列中每个单词的信息。`return_state` 返回最后一个时间步长的隐藏状态。我们需要这个张量作为解码器的初始隐藏状态。

![](img/d2279e3aa6c52a0b2f7fa1e1452f097e.png)

在实现我们的网络的前向传播的 `call` 功能中。我们首先将输入张量通过嵌入层，然后通过 GRU 层。这将返回形状 `(批量大小, 最大序列长度, 隐藏大小)` 的 RNN 输出（`rnn_out`）和形状的隐藏状态 `(批量大小, 隐藏大小)`。

# 解码器

与编码器不同，解码器有点复杂。除了嵌入和门控循环网络层之外，它还具有关注层和全连接层。我们先来看看如何实现关注层。

```py
class BahdanauAttention(keras.models.Model):
    def __init__(self, units):
        super(BahdanauAttention, self).__init__()

        self.W1 = keras.layers.Dense(units)
        self.W2 = keras.layers.Dense(units)
        self.V = keras.layers.Dense(1)

    def call(self, encoder_out, hidden):
        #shape of encoder_out : batch_size, seq_length, hidden_dim (16, 10, 1024)
        #shape of encoder_hidden : batch_size, hidden_dim (16, 1024)

        hidden = tf.expand_dims(hidden, axis=1) #out: (16, 1, 1024)

        score = self.V(tf.nn.tanh(self.W1(encoder_out) + \
                                  self.W2(hidden))) #out: (16, 10, 1)

        attn_weights = tf.nn.softmax(score, axis=1)

        context =  attn_weights * encoder_out #out: ((16,10,1) * (16,10,1024))=16, 10, 1024
        context = tf.reduce_sum(context, axis=1) #out: 16, 1024
        return context, attn_weights
```

实现起来似乎很简单，但是当数据在管道中移动时，您真的需要注意维度。发生前向传播的 `call` 函数有两个参数；`encoder_out` 表示编码器中每个时间步的所有隐藏状态，`hidden` 表示当前时间步之前的隐藏状态，在当前时间步之前，我们生成正确的字。

由于 `hidden` 是解码器中时间步长的隐藏状态，我们添加了大小为 1 的维度来表示时间步长，因此 `hidden` 的形状变为 `(batch_size, time_step, hidden_size)`。前面我提到过，确定特定单词注意力的权重是解码器中紧接该时间步长之前的 `hidden_state` 和编码器的所有 `hidden_state`（`encoder_out`）的函数。这正是我们在上面的代码中实现并分配给 `score` 的内容。然后，我们应用 `softmax` 在 `axis=1` 的 `max_length` 维度上进行评分。我们来看一个直观的解释。

![](img/0546ba92d15797f4bfeee37d801c3674.png)

从上图可以看出，`hi` 和 `zj` 分别代表编码器的所有隐藏状态和解码器中紧接时间步长之前的隐藏状态。`softmax` 函数的最终乘积给出了权重，我们将该权重与来自编码器的所有隐藏状态相乘。在特定时间步长上具有较大权重值的隐藏状态意味着在该时间步长上对单词给予了更多关注。您可能已经注意到，我们执行了一个 `reduce_sum` 来生成上下文向量。在将每个 `hidden_state` 乘以其相应的权重之后，我们通过求和来组合所有的结果值。注意力层到此为止。它返回上下文向量和注意力权重。

```py
class Decoder(keras.models.Model):
    def __init__(self, vocab_size, dec_dim=256, embedding_dim=256):
        super(Decoder, self).__init__()

        self.attn = BahdanauAttention(dec_dim)
        self.embedding = keras.layers.Embedding(vocab_size, embedding_dim)
        self.gru = keras.layers.GRU(dec_dim, recurrent_initializer='glorot_uniform',
                                   return_sequences=True, return_state=True)
        self.fc = keras.layers.Dense(vocab_size)

    def call(self, x, hidden, enc_out):
        #x.shape = (16, 1)
        #enc_out.shape = (16, 10, 256)
        #enc_hidden.shape = (16, 256)
        x = self.embedding(x)
        #x.shape = (16, 1, 256)
        context, attn_weights = self.attn(enc_out, hidden)
        #context.shape = (16, 256)
        x = tf.concat((tf.expand_dims(context, 1), x), -1)
        #x.shape = (16, 1, e_c_hidden_size + d_c_embedding_size)
        r_out, hidden = self.gru(x, initial_state=hidden)
        out = tf.reshape(r_out,shape=(-1, r_out.shape[2]))
        # out.shape = (16, 256)
        return self.fc(out), hidden, attn_weights
```

在 `call` 函数中，我们传入三个参数，`x` 表示单个单词的张量，`hidden` 表示前一时间步的隐藏状态，`enc_out` 表示编码器的所有隐藏状态，我们将 `x` 通过嵌入层，该嵌入层将单个整数标记映射为密集的 256 维向量，并将其与关注层生成的上下文向量连接起来。对于单个时间步长，结果张量成为门控递归网络的输入。最后，我们将 GRU 的输出通过一个完全连接的层，该层输出一个大小为 `(batch_size, 英语单词数)` 的向量。我们还返回隐藏状态，以供下一个时间步使用，并为以后的可视化返回注意力权重。我们的完整模型现在可以开始训练了。下一个议程是培训渠道。我们从损失函数开始。

```py
 def loss_fn(real, pred):
        criterion = keras.losses.SparseCategoricalCrossentropy(from_logits=True,
                                                               reduction='none')
        mask = tf.math.logical_not(tf.math.equal(real, 0))
        _loss = criterion(real, pred)
        mask = tf.cast(mask, dtype=_loss.dtype)
        _loss *= mask
        return tf.reduce_mean(_loss) 
```

我们使用 `keras` 的稀疏分类交叉熵模块，因为我们有大量的类别（英语单词的数量）。我们创建一个掩码，声明填充标记不包括在损失计算中。现在，让我们开始我们的培训课程。

```py
def train_step(input_tensor, target_tensor, enc_hidden):
    optimizer = tf.keras.optimizer.Adam()
    loss = 0.0
    with tf.GradientTape() as tape:

        batch_size = input_tensor.shape[0]
        enc_output, enc_hidden = encoder(input_tensor, enc_hidden)

        SOS_tensor = np.array([SOS_token])
        dec_input = tf.squeeze(tf.expand_dims([SOS_tensor]*batch_size, 1), -1)
        dec_hidden = enc_hidden

        for tx in range(target_tensor.shape[1]-1):
            dec_out, dec_hidden, _ = decoder(dec_input, dec_hidden,
                                            enc_output)
            loss += loss_fn(target_tensor[:, tx], dec_out)
            dec_input = tf.expand_dims(target_tensor[:, tx], 1)

    batch_loss = loss / target_tensor.shape[1]
    t_variables = encoder.trainable_variables + decoder.trainable_variables
    gradients = tape.gradient(loss, t_variables)
    optimizer.apply_gradients(zip(gradients, t_variables))
    return batch_loss
```

上面的代码片段实现了一个单独的训练步骤。在我们的单个训练步骤中，我们通过编码器的前向传播管道传递表示输入句子的输入张量。这将返回 `enc_output`（所有时间步长的隐藏状态）和 `enc_hidden`（最后一个隐藏状态）。注意，编码器的最后隐藏状态被用作解码器的初始隐藏状态。在解码部分，我们使用一种称为教师强制的技术，其中我们使用实际的单词，而不是使用预测的单词作为下一时间步的输入。在解码开始时，我们输入句子开始标记作为输入，并最大化解码器在输出时预测输出序列中第一个单词的概率。然后，我们将实际的第一个字送入第二个时间步长，并最大化解码器在输出序列中预测第二个字的概率。这连续地继续，直到我们到达句子结束标记 `<eos>`。我们累积所有的损耗，导出梯度，并用梯度对两个网络进行端到端的训练。这就是完成一个训练步骤所需的全部内容。让我们实现一个助手函数，在训练过程中的某些时候保存我们的模型。

```py
def checkpoint(model, name=None):
    if name is not None:
        model.save_weights('/content/gdrive/My Drive/{}.h5'.format(name))
    else:
        raise NotImplementedError
```

我们培训管道的最后一部分是培训循环。这很容易理解。我们所做的就是运行一些历元，在每个历元，我们迭代我们的数据集，并在每批数据集上调用 `train_step` 函数。有一些 `if-else` 语句只是为了在屏幕上记录我们的训练统计数据。让我们看看怎么做。

```py
EPOCHS = 10
log_every = 50
steps_per_epoch = len(pairs) // BATCH_SIZE

for e in range(1, EPOCHS):

    total_loss = 0.0
    enc_hidden = encoder.init_hidden()

    for idx, (input_tensor, target_tensor) in enumerate(dataset.take(steps_per_epoch)):
        batch_loss = train_step(input_tensor, target_tensor, hidden)
        total_loss += batch_loss

        if idx % log_every == 0:
            print("Epochs: {} batch_loss: {:.4f}".format(e, batch_loss))
            checkpoint(encoder, 'encoder')
            checkpoint(decoder, 'decoder')

    if e % 2 == 0:
        print("Epochs: {}/{} total_loss: {:.4f}".format(
        e, EPOCHS, total_loss / steps_per_epoch))
```

运行这个片段训练我们的模型。如果您打算在本地计算机的 CPU 上训练模型，这可能需要一些时间。我建议你使用 Google Colab 或 Kaggle 内核，或者更好的 Paperspace Gradient 笔记本，它们具有支持 GPU 的环境，可以加快训练速度。我已经完成了训练，所以我将加载我的模型的重量，并向您展示我们建立的模型有多好。

```py
encoder.load_weights('/content/gdrive/My Drive/encoder.h5')
decoder.load_weights('/content/gdrive/My Drive/decoder.h5')
```

为了执行翻译，我们需要编写一个函数，就像我们在 `train_step` 函数中所做的那样，但是我们不是在特定的时间步长将实际的单词输入到下一个时间步长，而是输入由我们的网络预测的单词。这种算法被称为**贪婪搜索**。

![](img/17f1c8edb0a2d55a45b2983ce5d04160.png)

让我们深入代码，看看发生了什么。
