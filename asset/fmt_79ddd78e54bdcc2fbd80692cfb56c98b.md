
# [batch_size, sequence_length]
`y_data = tf.constant([[1, 1, 1]])`

# [batch_size, sequence_length, emb_dim]
`prediction1 = tf.constant([[[0.3, 0.7], [0.3, 0.7], [0.3, 0.7]]], dtype=tf.float32)`
`prediction2 = tf.constant([[[0.1, 0.9], [0.1, 0.9], [0.1, 0.9]]], dtype=tf.float32)`

`prediction3 = tf.constant([[[1, 0], [1, 0], [1, 0]]], dtype=tf.float32)`
`prediction4 = tf.constant([[[0, 1], [1, 0], [0, 1]]], dtype=tf.float32)`

# [batch_size * sequence_length]
`weights = tf.constant([[1, 1, 1]], dtype=tf.float32)`

`sequence_loss1 = tf.contrib.seq2seq.sequence_loss(prediction1, y_data, weights)`
`sequence_loss2 = tf.contrib.seq2seq.sequence_loss(prediction2, y_data, weights)`
`sequence_loss3 = tf.contrib.seq2seq.sequence_loss(prediction3, y_data, weights)`
`sequence_loss4 = tf.contrib.seq2seq.sequence_loss(prediction3, y_data, weights)`

`sess.run(tf.global_variables_initializer())`
`print("Loss1: ", sequence_loss1.eval(), "Loss2: ", sequence_loss2.eval(), "Loss3: ", sequence_loss3.eval(), "Loss4: ", sequence_loss4.eval())`

```
Loss1:  0.513015 Loss2:  0.371101 Loss3:  1.31326 Loss4:  1.31326
```
