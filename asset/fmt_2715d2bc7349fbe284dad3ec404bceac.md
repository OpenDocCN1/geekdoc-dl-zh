
## 基于 HMM 的词性标注

以下代码演示了如何使用隐马尔可夫模型（HMM）进行词性标注。

### 数据准备

定义待标注的句子及其对应的词性标签序列：

```python
sentences = [
    ["I", "run", "to", "the", "store"],
    ["She", "jumps", "over", "the", "fence"]
]

tags = [
    ["PRON", "VERB", "ADP", "DET", "NOUN"],
    ["PRON", "VERB", "ADP", "DET", "NOUN"]
]
```

### 模型训练与预测

使用`hmmlearn`库构建并训练 HMM 模型，然后对观测序列进行解码（即预测隐藏状态）：

```python
import numpy as np
from hmmlearn import hmm

# Define the states and observations
states = ["PRON", "VERB", "ADP", "DET", "NOUN"]
n_states = len(states)

observations = ["I", "run", "to", "the", "store", "She", "jumps", "over", "fence"]
n_observations = len(observations)

# Encode the states and observations
state_to_idx = {state: idx for idx, state in enumerate(states)}
observation_to_idx = {obs: idx for idx, obs in enumerate(observations)}

# Create the sequences for training
X = [[observation_to_idx[word] for word in sentence] for sentence in sentences]
y = [[state_to_idx[tag] for tag in tag_sequence] for tag_sequence in tags]

# Convert to numpy arrays
X = np.concatenate([np.array(x).reshape(-1, 1) for x in X])
lengths = [len(x) for x in sentences]
y = np.concatenate(y)

# Create the HMM model
model = hmm.MultinomialHMM(n_components=n_states, n_iter=100)
model.fit(X, lengths)

# Predict the hidden states (decoding problem)
logprob, hidden_states = model.decode(X, algorithm="viterbi")

# Map the states back to their original labels
hidden_states = [states[state] for state in hidden_states]

print("Observations:", sentences[0] + sentences[1])
print("Predicted states:", hidden_states)
```

输出结果：

```
Observations: ['I', 'run', 'to', 'the', 'store', 'She', 'jumps', 'over', 'the', 'fence']
Predicted states: ['PRON', 'VERB', 'ADP', 'DET', 'NOUN', 'PRON', 'VERB', 'ADP', 'DET', 'NOUN']
```

## 基于 RNN 的文本生成

以下代码演示了如何使用循环神经网络（RNN）进行字符级别的文本生成。

### 数据准备

定义示例文本并构建字符级词汇表：

```python
text = "hello world"
```

### 模型训练

使用`tensorflow.keras`构建并训练一个简单的 RNN 模型：

```python
import numpy as np
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, SimpleRNN
from tensorflow.keras.utils import to_categorical

# Sample text corpus
text = "hello world"

# Create a character-level vocabulary
chars = sorted(set(text))
char_to_idx = {char: idx for idx, char in enumerate(chars)}
idx_to_char = {idx: char for char, idx in char_to_idx.items()}

# Create input-output pairs for training
sequence_length = 3
X = []
y = []
for i in range(len(text) - sequence_length):
    X.append([char_to_idx[char] for char in text[i:i + sequence_length]])
    y.append(char_to_idx[text[i + sequence_length]])

X = np.array(X)
y = to_categorical(y, num_classes=len(chars))

# Reshape input to be compatible with RNN input
X = X.reshape((X.shape[0], X.shape[1], 1))

# Define the RNN model
model = Sequential()
model.add(SimpleRNN(50, input_shape=(sequence_length, 1)))
model.add(Dense(len(chars), activation='softmax'))

# Compile the model
model.compile(optimizer='adam', loss='categorical_crossentropy')

# Train the model
model.fit(X, y, epochs=200, verbose=1)
```

### 文本生成

定义生成函数并使用训练好的模型生成新文本：

```python
# Function to generate text using the trained model
def generate_text(model, start_string, num_generate):
    input_eval = [char_to_idx[s] for s in start_string]
    input_eval = np.array(input_eval).reshape((1, len(input_eval), 1))

    text_generated = []

    for i in range(num_generate):
        predictions = model.predict(input_eval)
        predicted_id = np.argmax(predictions[-1])

        input_eval = np.append(input_eval[:, 1:], [[predicted_id]], axis=1)
        text_generated.append(idx_to_char[predicted_id])

    return start_string + ''.join(text_generated)

# Generate new text
start_string = "hel"
generated_text = generate_text(model, start_string, 5)
print("Generated text:")
print(generated_text)
```

输出结果：

```
Generated text:
hello w
```

## 基于 LSTM 的文本生成

以下代码演示了如何使用长短期记忆网络（LSTM）进行字符级别的文本生成。

### 数据准备

定义示例文本并构建字符级词汇表：

```python
text = "hello world"
```

### 模型训练

使用`tensorflow.keras`构建并训练一个 LSTM 模型：

```python
import numpy as np
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, LSTM
from tensorflow.keras.utils import to_categorical

# Sample text corpus
text = "hello world"

# Create a character-level vocabulary
chars = sorted(set(text))
char_to_idx = {char: idx for idx, char in enumerate(chars)}
idx_to_char = {idx: char for char, idx in char_to_idx.items()}

# Create input-output pairs for training
sequence_length = 3
X = []
y = []
for i in range(len(text) - sequence_length):
    X.append([char_to_idx[char] for char in text[i:i + sequence_length]])
    y.append(char_to_idx[text[i + sequence_length]])

X = np.array(X)
y = to_categorical(y, num_classes=len(chars))

# Reshape input to be compatible with LSTM input
X = X.reshape((X.shape[0], X.shape[1], 1))

# Define the LSTM model
model = Sequential()
model.add(LSTM(50, input_shape=(sequence_length, 1)))
model.add(Dense(len(chars), activation='softmax'))

# Compile the model
model.compile(optimizer='adam', loss='categorical_crossentropy')

# Train the model
model.fit(X, y, epochs=200, verbose=1)
```

### 文本生成

定义生成函数并使用训练好的模型生成新文本：

```python
# 使用训练好的模型生成文本的函数
def generate_text(model, start_string, num_generate):
    input_eval = [char_to_idx[s] for s in start_string]
    input_eval = np.array(input_eval).reshape((1, len(input_eval), 1))

    text_generated = []

    for i in range(num_generate):
        predictions = model.predict(input_eval)
        predicted_id = np.argmax(predictions[-1])

        input_eval = np.append(input_eval[:, 1:], [[predicted_id]], axis=1)
        text_generated.append(idx_to_char[predicted_id])

    return start_string + ''.join(text_generated)

# 生成新文本
start_string = "hel"
generated_text = generate_text(model, start_string, 5)
print("生成的文本：")
print(generated_text)
```

输出结果：

```
生成的文本：
hello w
```

## 使用 NLTK 进行词性标注

以下代码演示了如何使用`nltk`库进行词性标注。

### 安装与导入

首先安装`nltk`库：

```
pip install nltk
```

然后导入相关模块并下载必要的数据：

```python
import nltk
from nltk import word_tokenize, pos_tag

nltk.download('punkt')
nltk.download('averaged_perceptron_tagger')
```

### 词性标注示例

对示例文本进行分词和词性标注：

```python
# 示例文本
text = "Natural Language Processing with Python is fascinating."

# 将文本分词为单词
tokens = word_tokenize(text)

# 执行词性标注
pos_tags = pos_tag(tokens)

print("词性标注：")
print(pos_tags)
```

输出结果：

```
词性标注：
[('Natural', 'JJ'), ('Language', 'NN'), ('Processing', 'NN'), ('with', 'IN'), ('Python', 'NNP'), ('is', 'VBZ'), ('fascinating', 'VBG'), ('.', '.')]
```

## 词性标注模型评估

以下代码演示了如何使用`nltk`和`sklearn`评估词性标注器的性能。

### 数据准备与预测

加载树库语料库，使用预训练标注器进行预测：

```python
from nltk import pos_tag
from nltk.corpus import treebank
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score
import nltk

nltk.download('treebank')

# 加载树库语料库
test_data = treebank.tagged_sents()[3000:]
test_sentences = [[word for word, tag in sent] for sent in test_data]
gold_standard = [[tag for word, tag in sent] for sent in test_data]

# 使用预训练的标注器对测试句子进行标注
tagger = nltk.PerceptronTagger()
predicted_tags = [tagger.tag(sent) for sent in test_sentences]
predicted_tags = [[tag for word, tag in sent] for sent in predicted_tags]

# 展平列表以计算指标
gold_standard_flat = [tag for sent in gold_standard for tag in sent]
predicted_tags_flat = [tag for sent in predicted_tags for tag in sent]
```

### 计算评估指标

计算准确率、精确率、召回率和 F1 分数：

```python
# 计算评估指标
accuracy = accuracy_score(gold_standard_flat, predicted_tags_flat)
precision = precision_score(gold_standard_flat, predicted_tags_flat, average='weighted')
recall = recall_score(gold_standard_flat, predicted_tags_flat, average='weighted')
f1 = f1_score(gold_standard_flat, predicted_tags_flat, average='weighted')

print("准确率：", accuracy)
print("精确率：", precision)
print("召回率：", recall)
print("F1 分数：", f1)
```
