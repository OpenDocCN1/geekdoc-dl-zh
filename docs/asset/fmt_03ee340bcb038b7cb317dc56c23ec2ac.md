
在获取了最多 50,000 条电影对话并执行基本预处理后，这对于模型训练来说已经足够。

执行分词过程，使用以下命令添加 `START` 和 `END` 标记。

### 16.4.3 电影对话的分词

```python
# Define the Movie Token object
m_token = tflowDS.deprecated.text.SubwordTextEncoder.build_from_corpus(queries + responses, target_vocab_size = 2**13)

# Define the Start and End tokens
START_TOKEN, END_TOKEN = [m_token.vocab_size], [m_token.vocab_size + 1]

# Define the size of Vocab (SVCAB)
SVCAB = m_token.vocab_size + 2
```

验证第 13 条和第 100 条对话的电影标记列表：

```python
print('The movie token of conv 13: {}'.format(m_token.encode(queries[13])))
```

```
The movie token of conv 13: [15, 8, 151, 12, 8, 354, 10, 347, 188, 1]
```

```python
print('The movie token of conv 100: {}'.format(m_token.encode(queries[100])))
```

```
The movie token of conv 100: [5, 539, 36, 119, 1]
```

### 16.4.4 过滤与填充过程

将话语最大长度 (`MLEN`) 限制为 40，执行过滤和填充：

```python
# Set the maximum length of each utterance MLEN to 40
MLEN = 40

# Performs the filtering and padding of each utterance
def filter_pad (qq, aa):
    m_token_qq, m_token_aa = [], []
    for (utterance1, utterance2) in zip(qq, aa):
        utterance1 = START_TOKEN + m_token.encode(utterance1) + END_TOKEN
        utterance2 = START_TOKEN + m_token.encode(utterance2) + END_TOKEN
        if len(utterance1) <= MLEN and len(utterance2) <= MLEN:
            m_token_qq.append(utterance1)
            m_token_aa.append(utterance2)
    # pad tokenized sentences
    m_token_qq = tflow.keras.preprocessing.sequence.pad_sequences(m_token_qq, maxlen=MLEN, padding = 'post')
    m_token_aa = tflow.keras.preprocessing.sequence.pad_sequences(m_token_aa, maxlen=MLEN, padding = 'post')
    return m_token_qq, m_token_aa

queries, responses = filter_pad (queries, responses)
```

检查电影词汇表大小 (`SVCAB`) 和对话总数：

```python
print('Size of vocab: {}'.format(SVCAB))
print('Total number of conv: {}'.format(len(queries)))
```

```
Size of vocab: 8333
Total number of conv: 44095
```

1. 注意，过滤和填充过程后的对话总数为 44,095，少于之前的最大对话数 50,000，因为一些对话被过滤掉了。
2. `SVCAB` 大小约为 8000，这是合理的，因为对话总数约为 44,000 行，使用的词汇量在 5,000 到 10,000 之间。

### 16.4.5 创建 TensorFlow 电影数据集对象 (`mDS`)

TensorFlow 数据集对象通过使用 TensorFlow Data 类的 `Dataset.from_tensor_slices()` 方法创建，如下所示：

```python
tflow.data.Dataset.from_tensor_slices?
```

```python
# Define the Batch and Buffer size
sBatch = 64
sBuffer = 20000

# Create mDS object from TensorFlow class
mDS = tflow.data.Dataset.from_tensor_slices(({'inNodes':queries, 'decNodes':responses[:, :-1]},
                                             {'outNodes':responses[:, 1:]}))
mDS = mDS.cache()
mDS = mDS.shuffle(sBuffer)
mDS = mDS.batch(sBatch)
mDS = mDS.prefetch(tflow.data.experimental.AUTOTUNE)
```
