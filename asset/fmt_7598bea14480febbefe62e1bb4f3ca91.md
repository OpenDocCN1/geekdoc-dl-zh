
# 17.4 电影对话数据预处理与模型构建

## 17.4.1 数据预处理

设置最大训练对话数并预处理所有话语：

```python
# Set the maximum number of training conversation
MAX_CONV = 50000

# Preprocess all utterances
def pp_utterance(utterance):
    utterance = utterance.lower().strip()
    # Add a space to the following special characters
    utterance = re.sub(r"([?.!,])", r" \1 ", utterance)
    # Delete extra spaces
    utterance = re.sub(r'[" "]+', " ", utterance)
    # Other than below characters, the other character
    # replace by spaces
    utterance = re.sub(r"[^a-zA-Z-Z.,!]+", " ",
    utterance)
    utterance = utterance.strip()
    return utterance

def get_dialogs():
    # Create the dialog object (dlogs)
    id2dlogs = {}
    # Open the movie_lines text file
    with open('data/movie_lines.txt', encoding = 'utf-8',
    errors = 'ignore') as f_dlogs:
        dlogs = f_dlogs.readlines()
    for dlog in dlogs:
        sections = dlog.replace('\n', '').split(' +++$+++'
        ')
        id2dlogs[sections[0]] = sections[4]
    query, ans = [], []
    with open('data/movie_conversations.txt',
            encoding = 'utf-8', errors = 'ignore') as
    f_conv:
        convs = f_conv.readlines()
    for conv in convs:
        sections = conv.replace('\n', '').split(' +++$+++'
        ')
        # Create movie conservation object m_conv as a list
        m_conv = [conv[1:-1] for conv in sections[3][1:-1].
        split(', ')]
        for i in range(len(m_conv) - 1):
            query.append(pp_utterance(id2dlogs[m_conv[i]]))
            ans.append(pp_utterance(id2dlogs[m_conv[i + 1]]))
            if len(query) >= MAX_CONV:
                return query, ans
    return query, ans

queries, responses = get_dialogs()
```

选择第 13 组查询并验证响应：

```python
print('Query 13: {}'.format(queries[13]))
print('Response 13: {}'.format(responses[13]))
```

```
Query 13: that s because it s such a nice one.
Response 13: forget french.
```

选择第 100 组查询并验证响应：

```python
print('Query 100: {}'.format(queries[100]))
print('Response 100: {}'.format(responses[100]))
```

```
Query 100: you set me up.
Response 100: i just wanted
```

验证查询（响应）的数量，查看其是否在 `MAX_CONV` 范围内：

```python
len(queries)
```

```
50000
```

```python
len(responses)
```

```
50000
```

1. 获取最多 50,000 组电影对话并进行基本预处理后，已足够用于模型训练。
2. 执行分词过程，使用以下命令添加 `START` 和 `END` 标记。

## 17.4.3 电影对话的分词

```python
# Define the Movie Token object
m_token = tflowDS.deprecated.text.SubwordTextEncoder.build_from_corpus(
    queries + responses, target_vocab_size = 2**13)

# Define the Start and End tokens
START_TOKEN, END_TOKEN = [m_token.vocab_size], [m_token.vocab_size + 1]

# Define the size of Vocab (SVCAB)
SVCAB = m_token.vocab_size + 2
```

验证第 13 组和第 100 组对话的电影标记列表：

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

## 17.4.4 过滤与填充过程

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
    m_token_qq = tflow.keras.preprocessing.sequence.pad_sequences(m_token_qq, maxlen=MLEN, padding='post')
    m_token_aa = tflow.keras.preprocessing.sequence.pad_sequences(m_token_aa, maxlen=MLEN, padding='post')
    return m_token_qq, m_token_aa

queries, responses = filter_pad (queries, responses)
```

查看电影词汇表大小 (`SVCAB`) 和对话总数 (`conv`)：

```python
print('Size of vocab: {}'.format(SVCAB))
print('Total number of conv: {}'.format(len(queries)))
```

```
Size of vocab: 8333
Total number of conv: 44095
```

1. 注意，过滤和填充过程后的对话总数为 44,095，少于之前的最大对话数 50,000，因为一些对话被过滤掉了。
2. `SVCAB` 大小约为 8000，这是合理的，因为对话总数约为 44,000 行，使用的词汇量在 5000 到 10,000 之间。

## 17.4.5 创建 TensorFlow 电影数据集对象 (`mDS`)

使用 TensorFlow Data 类的 `Dataset.from_tensor_slices()` 方法创建 TensorFlow 数据集对象，如下所示：

```python
tflow.data.Dataset.from_tensor_slices?
```

```python
# Define the Batch and Buffer size
sBatch = 64
sBuffer = 20000

# Create mDS object from TensorFlow class
mDS = tflow.data.Dataset.from_tensor_slices(
    ({"inNodes": queries, "decNodes": responses[:, :-1]},
     {"outNodes": responses[:, 1:]}))

mDS = mDS.cache()
mDS = mDS.shuffle(sBuffer)
mDS = mDS.batch(sBatch)
mDS = mDS.prefetch(tflow.data.experimental.AUTOTUNE)
```

1. 首先创建一个 TensorFlow 数据集对象，以定义批处理大小和缓冲区大小。
2. 定义 Transformer 模型的三层结构：
   - 输入节点层 (`inNodes`) —— 查询
   - 解码器输入节点层 (`decNodes`) —— 响应
   - 输出节点层 (`outNodes`) —— 响应
3. 定义预取方案——在我们的项目中为 `AUTOTUNE`。

![图 17.2 使用 Transformer 技术的注意力学习](img/88d4660cb765070eb78d07634d6263a6_461_0.png)

## 17.4.6 计算注意力学习权重

Transformer 技术的主要概念是注意力学习技术，旨在使网络在循环网络学习过程中能够将注意力集中在训练序列的各个部分。AI 聊天机器人对应于电影对话的自注意力学习，其中网络具有对对话标记序列不同位置的注意力能力，以计算话语表示。图 17.2 展示了使用 Transformer 技术的注意力学习模型的系统架构。实现注意力方程以计算注意力权重如下：

$$Attention(Q,K,V) = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)$$ (17.1)

注意力方程是 Transformer 对象中查询 (`Q`)、键 (`K`) 和值 (`V`) 的典型缩放点积注意力函数。值和 Python 实现如下：

```python
# Calculate the Attention Weight, Query (q), Key (k),
# Value (v), Mask (m)
def calc_attention(q, k, v, m):
    qk = tflow.matmul(q, k, transpose_b = True)
    dep = tflow.cast(tflow.shape(k)[-1], tflow.float32)
    mlogs = qk / tflow.math.sqrt(dep)
    # Use the masking for padding
    if m is not None:
        mlogs += (m * -1e9)
    # Apply softmax on the final axis of the utterance sequence
    att_wts = tflow.nn.softmax(mlogs, axis = -1)
    # Apply matmul() operation
    out_wts = tflow.matmul(att_wts, v)
    return out_wts
```

## 17.4.7 多头注意力 (`MHAttention`)

多头注意力 (`MHAttention`) 包含以下步骤：

1. 构建线性层
2. 执行头部分割
3. 计算注意力权重
4. 合并头部
5. 压缩层

`MHAttention` 的实现如下：

```python
class MHAttention(tflow.keras.layers.Layer):
    def __init__(self, dm, nhd, name="MHAttention"):
        super(MHAttention, self).__init__(name=name)
        self.nhd = nhd
        self.dm = dm
        assert dm % self.nhd == 0
        self.dep = dm // self.nhd
        self.qdes = tflow.keras.layers.Dense(units=dm)
        self.kdes = tflow.keras.layers.Dense(units=dm)
        self.vdes = tflow.keras.layers.Dense(units=dm)
        self.des = tflow.keras.layers.Dense(units=dm)

    def sheads(self, inNodes, bsize):
        inNodes = tflow.reshape(
            inNodes, shape=(bsize, -1, self.nhd, self.dep))
        return tflow.transpose(inNodes, perm=[0, 2, 1, 3])

    def call(self, inNodes):
        q, k, v, m = inNodes['q'], inNodes['k'],
        inNodes['v'], inNodes['m']
        bsize = tflow.shape(q)[0]
        # 1. Construct Linear-layers
        q = self.qdes(q)
        k = self.kdes(k)
        v = self.vdes(v)
        # 2. Perform Head-splitting
        q = self.sheads(q, bsize)
        k = self.sheads(k, bsize)
        v = self.sheads(v, bsize)
        # 3. Calculate Attention Weights
        sattention = calc_attention(q, k, v, m)
        sattention = tflow.transpose(sattention, perm=[0, 2,
        1, 3])
        # 4. Head Combining
        cattention = tflow.reshape(sattention,
            (bsize, -1, self.dm))
        # 5. Layer Condensation
        outNodes = self.des(cattention)
        return outNodes
```

## 17.4.8 系统实现

### 步骤 1. 实现掩码

实现 (1) 填充掩码 和 (2) 前瞻掩码，以对词元序列进行掩蔽。

```python
# 生成填充掩码 (gen_pmask)
def gen_pmask(p):
    pmask = tflow.cast(tflow.math.equal(p, 0), tflow.float32)
    return pmask[:, tflow.newaxis, tflow.newaxis, :]
```
