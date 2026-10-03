
`sampled_word = target_tokenizer.index_word[sampled_token_index]`

`decoded_sentence += ' ' + sampled_word`

退出条件：达到最大长度或找到停止标记。

```
if (sampled_word == '.' or
    len(decoded_sentence) > target_maxlen):
    stop_condition = True
```

更新目标序列（长度为1）。

```
target_seq = np.zeros((1, 1))
target_seq[0, 0] = sampled_token_index
```

更新状态

```
states_value = [h, c]
```

`return decoded_sentence`

## 测试模型

```
for seq_index in range(5):
    input_seq = input_sequences[seq_index: seq_index + 1]
    decoded_sentence = decode_sequence(input_seq)
    print('-')
    print('输入句子:', input_texts[seq_index])
    print('解码句子:', decoded_sentence)
```

- 输入句子: Hello.
  解码句子: hola .
- 输入句子: How are you?
  解码句子: ¿cómo estás ?
- 输入句子: What is your name?
  解码句子: ¿cuál es tu nombre ?
- 输入句子: Good morning.
  解码句子: buenos días .
- 输入句子: Good night.
  解码句子: buenas noches .

```
import numpy as np
import tensorflow as tf
from tensorflow.keras.models import Model
from tensorflow.keras.layers import Input, LSTM, Dense, Embedding, Concatenate, TimeDistributed
from tensorflow.keras.preprocessing.text import Tokenizer
from tensorflow.keras.preprocessing.sequence import pad_sequences
```

## 示例数据

```
input_texts = ["Hello.", "How are you?", "What is your name?", "Good morning.", "Good night."]
target_texts = ["Hola.", "¿Cómo estás?", "¿Cuál es tu nombre?", "Buenos días.", "Buenas noches."]
```

## 对数据进行分词

```
input_tokenizer = Tokenizer()
input_tokenizer.fit_on_texts(input_texts)
input_sequences = input_tokenizer.texts_to_sequences(input_texts)
input_maxlen = max(len(seq) for seq in input_sequences)
input_vocab_size = len(input_tokenizer.word_index) + 1

target_tokenizer = Tokenizer()
target_tokenizer.fit_on_texts(target_texts)
target_sequences = target_tokenizer.texts_to_sequences(target_texts)
target_maxlen = max(len(seq) for seq in target_sequences)
target_vocab_size = len(target_tokenizer.word_index) + 1
```

## 填充序列

```
input_sequences = pad_sequences(input_sequences, maxlen=input_maxlen, padding='post')
target_sequences = pad_sequences(target_sequences, maxlen=target_maxlen, padding='post')
```

## 将目标序列拆分为输入序列和输出序列

```
target_input_sequences = target_sequences[:, :-1]
target_output_sequences = target_sequences[:, 1:]
```

## 定义带有注意力机制的 Seq2Seq 模型

```
latent_dim = 256
```

### 编码器

```
encoder_inputs = Input(shape=(input_maxlen,))
encoder_embedding = Embedding(input_vocab_size, latent_dim)(encoder_inputs)
encoder_lstm = LSTM(latent_dim, return_sequences=True, return_state=True)
encoder_outputs, state_h, state_c = encoder_lstm(encoder_embedding)
encoder_states = [state_h, state_c]
```

### 解码器

```
decoder_inputs = Input(shape=(None,))
decoder_embedding = Embedding(target_vocab_size, latent_dim)(decoder_inputs)
decoder_lstm = LSTM(latent_dim, return_sequences=True, return_state=True)
decoder_outputs, _, _ = decoder_lstm(decoder_embedding, initial_state=encoder_states)
```

### 注意力机制

```
attention = tf.keras.layers.Attention()([decoder_outputs, encoder_outputs])
decoder_concat_input = Concatenate(axis=-1)([decoder_outputs, attention])
```

### 用于生成预测的密集层

```
decoder_dense = TimeDistributed(Dense(target_vocab_size, activation='softmax'))
decoder_outputs = decoder_dense(decoder_concat_input)
```

### 定义模型

```
model = Model([encoder_inputs, decoder_inputs], decoder_outputs)
```

### 编译模型

```
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy')
```

### 训练模型

```
model.fit([input_sequences, target_input_sequences], target_output_sequences,
          batch_size=64, epochs=100, validation_split=0.2)
```

## 用于翻译的推理模型

### 编码器模型

```
encoder_model = Model(encoder_inputs, [encoder_outputs] + encoder_states)
```

### 解码器模型

```
decoder_state_input_h = Input(shape=(latent_dim,))
decoder_state_input_c = Input(shape=(latent_dim,))
decoder_states_inputs = [decoder_state_input_h, decoder_state_input_c]
decoder_hidden_state_input = Input(shape=(input_maxlen, latent_dim))

decoder_outputs, state_h, state_c = decoder_lstm(
    decoder_embedding, initial_state=decoder_states_inputs)
attention_output = attention([decoder_outputs, decoder_hidden_state_input])
decoder_concat_input = Concatenate(axis=-1)([decoder_outputs, attention_output])
decoder_outputs = decoder_dense(decoder_concat_input)

decoder_model = Model(
    [decoder_inputs] + [decoder_hidden_state_input] + decoder_states_inputs,
    [decoder_outputs] + [state_h, state_c])
```

## 解码序列的函数

```
def decode_sequence(input_seq):
    # 将输入编码为状态向量。
    encoder_outputs, state_h, state_c = encoder_model.predict(input_seq)
    states_value = [state_h, state_c]

    # 生成长度为1的空目标序列。
    target_seq = np.zeros((1, 1))

    # 用起始标记填充目标序列的第一个标记。
    target_seq[0, 0] = target_tokenizer.word_index['hola']

    # 批量序列的采样循环
    stop_condition = False
    decoded_sentence = ''

    while not stop_condition:
        output_tokens, h, c = decoder_model.predict(
            [target_seq] + [encoder_outputs] + states_value)

        # 采样一个标记
        sampled_token_index = np.argmax(output_tokens[0, -1, :])
        sampled_word = target_tokenizer.index_word[sampled_token_index]
        decoded_sentence += ' ' + sampled_word

        # 退出条件：达到最大长度或找到停止标记。
        if (sampled_word == '.' or
            len(decoded_sentence) > target_maxlen):
            stop_condition = True

        # 更新目标序列（长度为1）。
        target_seq = np.zeros((1, 1))
        target_seq[0, 0] = sampled_token_index

        # 更新状态
        states_value = [h, c]

    return decoded_sentence
```

## 测试模型

```
for seq_index in range(5):
    input_seq = input_sequences[seq_index: seq_index + 1]
    decoded_sentence = decode_sequence(input_seq)
    print('-')
print('输入句子:', input_texts[seq_index])
print('解码句子:', decoded_sentence)
```

- 输入句子: Hello.
  解码句子: hola .
- 输入句子: How are you?
  解码句子: ¿cómo estás ?
- 输入句子: What is your name?
  解码句子: ¿cuál es tu nombre ?
- 输入句子: Good morning.
  解码句子: buenos días .
- 输入句子: Good night.
  解码句子: buenas noches .

```
from transformers import T5ForConditionalGeneration, T5Tokenizer
```

## 加载预训练的T5模型和分词器

```
model_name = "t5-small"
model = T5ForConditionalGeneration.from_pretrained(model_name)
tokenizer = T5Tokenizer.from_pretrained(model_name)
```

## 示例文本

```
text = """translate English to Spanish: Machine learning is a subset of artificial intelligence.
It involves algorithms and statistical models to perform tasks without explicit instructions.
Machine learning is widely used in various applications such as image recognition,
natural language processing, and autonomous driving.
It relies on patterns and inference instead of predefined rules."""
```

## 对文本进行分词和编码

```
inputs = tokenizer.encode(text, return_tensors="pt", max_length=512, truncation=True)
```

## 生成翻译

```
output_ids = model.generate(inputs, max_length=150, num_beams=4, early_stopping=True)
translation = tokenizer.decode(output_ids[0], skip_special_tokens=True)
print("翻译结果:")
print(translation)
```

翻译结果:

```
El aprendizaje automático es un subconjunto de la inteligencia artificial.
Implica algoritmos y modelos estadísticos para realizar tareas sin instrucciones explícitas.
El aprendizaje automático se utiliza ampliamente en diversas aplicaciones como el reconocimiento de imágenes,
el procesamiento del lenguaje natural y la conducción autónoma.
Se basa en patrones e inferencias en lugar de reglas predefinidas.
```

```
import matplotlib.pyplot as plt
import seaborn as sns
```

## 可视化注意力分数的函数

```
def visualize_attention(model, tokenizer, text):
    inputs = tokenizer.encode(text, return_tensors="pt", max_length=512, truncation=True)
    outputs = model.generate(inputs, output_attentions=True)
    attentions = outputs[-1]  # 获取注意力分数

    # 转换为numpy数组以便可视化
    attention_matrix = attentions[-1][0][0].detach().numpy()

    # 绘制注意力分数热图
    plt.figure(figsize=(10, 8))
    sns.heatmap(attention_matrix, cmap="viridis")
    plt.title("自注意力分数")
    plt.xlabel("输入词元")
    plt.ylabel("输出词元")
    plt.show()
```

## 可视化示例句子的注意力分数

```
sample_text = "translate English to Spanish: How are you?"
visualize_attention(model, tokenizer, sample_text)
```
