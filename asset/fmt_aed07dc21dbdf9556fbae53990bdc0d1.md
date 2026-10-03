
我们现在将探讨一个使用 NLTK 进行统计机器翻译的例子。我们将使用来自`https://wit3.fbk.eu/mt.php?release=2015-01`的 TED 演讲翻译作为我们的训练和测试数据集。该数据包含一些从法语翻译成英语的 TED 演讲。本例的完整代码和数据可在本书代码仓库的`Chapter10/`目录下找到。我们将使用 IBM 词法对齐模型，这是一种简单的统计翻译模型。这些模型接受源语言和目标语言之间的对齐对集合，并计算它们关联或对齐的概率。我们将使用基本的 IBM 模型 1，它执行源句子和目标句子之间的一对一对齐。因此，该模型为每个源单词生成一个目标单词，不考虑任何重排序或将一个源单词翻译成多个单词或省略单词的情况。

`nltk.translate`包提供了 IBM 对齐模型的实现。我们将首先导入这些模型，并定义一个函数来读取英语和相应的法语翻译数据：

```python
from nltk.translate.ibm1 import IBMModel1
from nltk.translate.api import AlignedSent
import dill as pickle
import random

def read_sents(filename):
    sents = []
    c=0
    with open(filename,'r') as fi:
        for li in fi:
            sents.append(li.split())
    return sents
```

`AlignedSent`类将用于在训练期间提供法语-英语对齐数据。`read_sents()`从输入文件中读取每一行，并将其转换为每个句子的标记列表。我们现在将创建对齐数据并训练模型：

```python
max_count=5000
eng_sents_all = read_sents('data/train_en_lines.txt')
fr_sents_all = read_sents('data/train_fr_lines.txt')
eng_sents = eng_sents_all[:max_count]
fr_sents = fr_sents_all[:max_count]
print("Size of english sentences: ", len(eng_sents))
print("Size of french sentences: ", len(fr_sents))
aligned_text = []
```

```python
for i in range(len(eng_sents)):
    al_sent = AlignedSent(fr_sents[i], eng_sents[i])
    aligned_text.append(al_sent)
    print("Training smt model")
ibm_model = IBMModel1(aligned_text, 5)
print("Training complete")
```

我们使用大约 5,000 个句子（`max_count`）作为训练数据以加快收敛速度，尽管你可以更改此设置以在完整数据上进行训练。然后，我们将使用`AlignedSent`创建法语-英语句子对列表，用于模型训练。训练完成后，我们将查看模型在翻译任务中的表现：

```python
n_random = random.randint(0, max_count)
fr_sent = fr_sents_all[n_random]
eng_sent_actual_tr = eng_sents_all[n_random]
tr_sent = []
for w in fr_sent:
    probs = ibm_model.translation_table[w]
    if(len(probs) == 0):
        continue
    sorted_words = sorted([(k, v) for k, v in probs.items()], key=lambda x: x[1], reverse=True)
    top_word = sorted_words[1][0]
    if top_word is not None:
        tr_sent.append(top_word)
print("French sentence: ", " ".join(fr_sent))
print("Translated Eng sentence: ", " ".join(tr_sent))
print("Original translation: ", " ".join(eng_sent_actual_tr))
```

我们可以从法语句子列表中随机选取一个句子，并使用`translation_table`查找对应的英语单词。该表存储了给定法语单词与对应英语单词之间对齐的概率。我们使用这些对齐概率，选择更可能是给定法语单词翻译的英语单词。对原始句子中的所有法语单词执行此查找，以获得对应的英语短语`tr_sent`。最后，我们打印法语句子、SMT 翻译的句子和正确的翻译：

```
French sentence: On appelle ça l'accessibilit é financi ère.
Translated Eng sentence: suggests affordability. works. called called
Original translation: And it's called affordability.
```

我们可以看到，SMT 翻译可以正确翻译一些单词，例如`affordability`，但与原始翻译相比，其翻译结果并不通顺。这可以通过在整个数据集上运行训练并增加迭代次数来改进。但也应注意，我们使用了一个简单的模型，它没有考虑目标语言中的词序。更复杂的 IBM 模型，如 3、4 和 5，可以捕捉词序以及生育率（源语言单词与目标语言单词并非总是一一对应）。模型 5 使用`隐马尔可夫模型`（`HMM`）以及对齐信息来提供更好的翻译。

### 神经机器翻译

`神经机器翻译`（`NMT`）使用神经网络学习将文本从源语言翻译成目标语言。与 SMT 不同，NMT 的一个关键优势是它只需要一个模型就能端到端地将源语言翻译成目标语言。更重要的是，NMT 处理的是源文本的整个片段，而不是像 SMT 那样的块或短语。这是通过词嵌入学习上下文来实现的。因此，NMT 在翻译的同时也保留了原始文本的上下文。现在，我们将了解 NMT 中常用的一些深度学习架构。

#### 编码器-解码器网络

最常见的架构类型是编码器-解码器网络。这与我们在文本摘要章节中使用的网络类似。事实上，模型架构与我们之前使用的没有太大不同。源文本短语首先被输入编码器，编码器将其转换为一个表示该短语含义的思维向量。这个密集表示随后被输入解码器，在训练期间，还会输入目标语言中的原始翻译。它作为解码器的预处理条件，解码器根据训练时输入的原始翻译学习相应的翻译。

下图展示了 Luong 等人在论文《*Effective Approaches to Attention-Based Neural Machine Translation*》中描述的编码器-解码器网络。

在此图中，翻译是从源语言文本（英语）到目标语言文本（法语）：

![](img/Image00094.jpg)

编码器和解码器的常见选择是 RNN，因为输入和输出都具有序列特性。通常使用 LSTM 或 GRU，它们可以捕捉源文本和目标文本中的长期关联。编码器 RNN 逐词读取源语言短语并生成最终状态。这个最终状态以压缩向量表示的形式封装了短语的含义。通过将这个向量表示作为解码器的初始状态与目标短语一起输入，解码器学习翻译。

在推理过程中，编码器使用从源语言短语获得的解码器最终状态的压缩表示，逐词输出目标语言中的短语。在上图中，嵌入层将单词转换为密集表示，然后由解码器将其转换为目标词汇表中所有单词的投影。最终的翻译单词根据 softmax 概率从投影中选取。

#### 带注意力的编码器-解码器

上一节描述的编码器-解码器架构有一个主要缺点。由于编码器的最终状态是固定长度的，这可能导致信息丢失。虽然这对于短语来说可能不是问题，但对于较长的源语言输入，编码器可能无法捕捉长期依赖关系。这导致解码器无法输出良好的翻译。为了克服这个问题，Bahdanau 等人在其论文《*Neural Machine Translation by Jointly Learning to Align and Translate*》中引入了注意力机制。下图是该论文中架构的示意图：

![](img/Image00095.jpg)

注意力背后的主要思想是在学习翻译时，关注或聚焦于输入源文本的重要部分。注意力机制实际上通过训练过程中学习到的权重，在输入源文本和目标文本之间建立了快捷连接。这些连接增强了解码器翻译输入中较长短语的能力，从而带来更准确的翻译。

#### 使用注意力的法语到英语 NMT

在本节中，我们将使用与 SMT 中相同的数据集。我们将基于注意力机制构建网络。你还会发现，该网络与文本摘要章节中描述的架构相似。此示例的完整 Python 笔记本可在本书代码仓库的`Chapter10/02_example.ipynb`中找到。

### 数据准备

首先，我们将读取源文本和目标文本，它们分别是法语和英语：

```python
frdata = []
endata = []
with open('data/train_fr_lines.txt') as frfile:
    for li in frfile:
        frdata.append(li)
with open('data/train_en_lines.txt') as enfile:
    for li in enfile:
        endata.append(li)
mtdata = pd.DataFrame({'FR': frdata, 'EN': endata})
mtdata['FR_len'] = mtdata['FR'].apply(lambda x: len(x.split(' ')))
mtdata['EN_len'] = mtdata['EN'].apply(lambda x: len(x.split(' ')))
print(mtdata['FR'].head(2).values)
print(mtdata['EN'].head(2).values)
```

输出：

```
['Voici Bill Lange. Je suis Dave Gallo.\n'
 'Nous allons vous raconter quelques histoires de la mer en
vid éo.\n']
["This is Bill Lange. I'm Dave Gallo.\n"
 "And we're going to tell you some stories from the sea here in video.\n"]
```

由于我们将使用预训练的嵌入向量，我们将首先加载它们以创建一个单词到嵌入的字典索引，该索引将用于准备训练的输入文本数据：

```python
def build_word_vector_matrix(vector_file):
    embedding_index = {}
    with codecs.open(vector_file, 'r', 'utf-8') as f:
        for i, line in enumerate(f):
            sr = line.split()
            word = sr[0]
            embedding = np.asarray(sr[1:], dtype='float32')
            embedding_index[word] = embedding
    return embedding_index

embeddings_index = build_word_vector_matrix('glove.6B.50d.txt')
```

由于编码器和解码器的输入是单词标识符，我们将创建单词到 ID 和 ID 到单词的映射，这些映射将在后续的训练和推理过程中使用。在训练时，我们将使用单词到 ID 的映射。ID 到单词的映射则用于在推理过程中获取翻译后的文本：

```python
def build_word2id_mapping(word_counts_dict):
    word2int = {}
    count_threshold = 20
    value = 0
    for word, count in word_counts_dict.items():
        if count >= count_threshold or word in embeddings_index:
            word2int[word] = value
            value += 1
    special_codes = [TOKEN_UNK, TOKEN_PAD, TOKEN_EOS, TOKEN_GO]
    for code in special_codes:
        word2int[code] = len(word2int)
    int2word = {}
    for word, value in word2int.items():
        int2word[value] = word
    return word2int, int2word
```

这将把输入单词和特殊标记 `TOKEN_UNK`、`TOKEN_PAD`、`TOKEN_EOS` 和 `TOKEN_GO` 转换为相应的数字标识符。它们分别被定义为字符串 `UNK`、`PAD`、`EOS` 和 `GO`。我们将对英文和法文文本都应用 `build_word2id_mapping()` 和 `build_embeddings()` 函数。请注意，我们只使用出现频率超过 `count_threshold` 的单词，该阈值在前面的代码中设置为 20：

```python
fr_word2int, fr_int2word = build_word2id_mapping(word_counts_dict_fr)
en_word2int, en_int2word = build_word2id_mapping(word_counts_dict_en)
fr_embeddings_matrix = build_embeddings(fr_word2int)
en_embeddings_matrix = build_embeddings(en_word2int)

print("Length of french word embeddings: ", len(fr_embeddings_matrix))
print("Length of english word embeddings: ", len(en_embeddings_matrix))
```

输出：

```
Length of french word embeddings: 19708
Length of english word embeddings: 39614
```

接下来，我们将定义一个函数，将源语言和目标语言的短语转换为数字标识符：

```python
def convert_sentence_to_ids(text, word2int, eos=False):
    wordints = []
    word_count = 0
    for sentence in text:
        sentence2ints = []
        for word in sentence.split():
            word_count += 1
            if word in word2int:
                sentence2ints.append(word2int[word])
            else:
                sentence2ints.append(word2int[TOKEN_UNK])
        if eos:
            sentence2ints.append(word2int[TOKEN_EOS])
        wordints.append(sentence2ints)
    return wordints, word_count
```

像之前一样，我们将对源文本和目标文本应用 `convert_sentence_to_ids()` 函数：

```python
id_fr, word_count_fr = convert_sentence_to_ids(mtdata_fr, fr_word2int)
id_en, word_count_en = convert_sentence_to_ids(mtdata_en, en_word2int, eos=True)
```

由于包含许多未知单词或标记的句子/短语对训练没有用处，我们将它们从数据集中移除：
