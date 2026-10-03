
| Out[29] | ![](img/533412_1_En_15_Figay_HTML.gif) |

上述输出中有五个元素：词片段、输入 ID、注意力掩码、长度和 token 类型 ID。

词片段是由 WordPiece 算法生成的子词。这个句子的词片段如下：

![](img/533412_1_En_15_Figaz_HTML.png)

第一个和最后一个 token 是用于句子开头和结尾的特殊 token。单词 `unwillingly` 被分为三个子词——`unw`、`ill` 和 `ingly`。字符 `G` 用于标记单词边界。没有 `G` 的 token 是子词，例如前面词片段列表中的 `ill` 和 `ingly`，但句子中由 `<s>` 标记的第一个单词除外。

输入 ID 具有相同的含义，即由 Transformer 的分词器分配的子词 ID。

注意力掩码是一个由 0 和 1 组成的列表，用于指示 Transformer 应该注意哪些 token。0 对应于 PAD token，而所有其他 token 应该有对应的 1。

长度是指将句子分成子词后的长度。这里是 9，但请注意 `len(doc)` 输出的是 5，而 spaCy 始终基于语言单词进行操作。

`token_type_ids` 被 Transformer 分词器用于标记两个句子输入任务（如问答）的句子边界。由于只提供了一个文本，此特征不适用。

Token 向量由 Transformer 生成，`doc._.trf_data.tensors` 包含 Transformer 输出、每个单词的词向量序列以及池化输出向量。如有需要，请参阅获取 BERT 词向量部分。

| In[30] | ![](img/533412_1_En_15_Figba_HTML.gif) | ```python
utt8._.trf_data.tensors[0].shape
``` |

| Out[30] | (1, 9, 768) |

| In[31] | ![](img/533412_1_En_15_Figbb_HTML.gif) | ```python
utt8._.trf_data.tensors[1].shape
``` |

| Out[31] | (1, 768) |

| ![](img/533412_1_En_15_Figbc_HTML.gif) | 元组的第一个元素是 token 的向量。每个向量是 768 维的，因此 9 个单词产生 9 x 768 维的向量。元组的第二个元素是池化输出向量，它是输入句子的聚合表示，形状为 1 x 768。 |

spaCy 为复杂模型（如 Transformer）提供了用户友好的 API 和封装。Transformer 的集成验证了使用 spaCy 进行 NLP 的可行性。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2024 年。R. S. T. Lee《自然语言处理》[`doi.org/10.1007/978-981-99-1999-4_16`](https://doi.org/10.1007/978-981-99-1999-4_16)

# 16. 研讨会#7 使用 TensorFlow 和 Transformer 技术构建聊天机器人（第 13-14 小时）

Raymond S. T. Lee^(1  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 16.1 引言

在之前的 6 个 NLP 研讨会中，我们研究了 NLP 实现工具和技术，范围从分词、N-gram 生成到语义和情感分析，涉及各种关键的 NLP Python 支持技术：NLTK、spaCy、TensorFlow 和当代的 Transformer 技术。这最后一个研讨会将探讨如何将它们整合起来，在电影领域设计和实现一个实时的基于领域的聊天机器人系统。

本研讨会将探讨：

1. 聊天机器人的技术要求。
2. 知识领域——Cornell 大型电影对话数据集是一个著名的对话数据集，包含超过 200,000 个电影对话，涉及 10,000 多个电影角色（Cornell 2022; Cornell_Movie_Corpus 2022）。
3. 逐步实现电影聊天机器人系统，涉及电影对话预处理、模型构建、注意力学习、与 spaCy、TensorFlow、Keras 和 Transformer 技术的系统集成，这是 NLP 系统实现中的一个重要工具（Bansal 2021; Devlin et al. 2019; Géron 2019; Rothman 2022; Tunstall et al. 2022; Yıldırım and Asgari-Chenaghlu 2021）。
4. 评估指标和实时聊天示例。

## 16.2 技术要求

Transformers、Tensorflow、spaCy 以及 Python 模块（包括 numpy 和 scikit-learn）需要安装在机器上。

使用 `pip install` 命令进行安装：

* `pip install spacy`
* `pip install tensorflow`（注意：版本需为 2.2 或更高）
* `pip install transformers`
* `pip install scikit-learn`
* `pip install numpy`

本研讨会使用的数据文件可在 JupyterHub 服务器的 `NLPWorkshop7` 目录下的 `DATA` 子目录中找到（NLPWorkshop7 2022）。

## 16.3 AI 聊天机器人概述

### 16.3.1 什么是聊天机器人？

对话式人工智能（conversational AI）是机器学习的一个领域，旨在创建使用户能够与机器进行基于文本或语音交互的技术。聊天机器人、虚拟助手和语音助手是典型的对话式 AI 产品（Batish 2018；Freed 2021；Janarthanam 2017；Raj 2018）。

聊天机器人是一种旨在与人类进行对话的软件应用程序。

聊天机器人广泛应用于人力资源、市场营销与销售、银行、医疗保健以及个人对话等非商业领域。它们包括：

* Amazon Alexa 是一款基于语音的虚拟助手，可根据用户请求或查询执行任务，例如播放音乐、播客，设置闹钟，朗读有声读物，提供实时天气、交通及其他信息。Alexa Home 可以连接智能家居设备，以监控房屋和电器。
* Facebook Messenger 和 Telegram 即时消息服务为开发者提供了连接机器人的接口和 API 文档（Facebook 2022；Telegram 2022）。
* Google Assistant 提供实时天气、航班、交通信息，收发短信、电子邮件服务，设备信息，设置闹钟以及与智能家居设备集成等功能，可在 Google Maps、Google Search 以及独立的 Android 和 iOS 应用程序上使用。
* IKEA 提供名为 Anna 的客户服务聊天机器人、AccuWeather 聊天机器人以及常见问题解答聊天机器人。
* Sephora 在 Facebook messenger 上拥有虚拟化妆师和客户服务聊天机器人。
* Siri 与 iPhone、iPad、iPad 和 macOS 集成，可在 iPhone 上发起和接听电话，收发短信和 WhatsApp 消息。

其他虚拟助手包括 AllGenie、Bixby、Celia、Cortana、Duer 和 Xiaowei。

### 16.3.2 聊天机器人中的唤醒词是什么？

唤醒词是用户与用户的数字助手/聊天机器人之间的门户。像 Alexa 和 Siri 这样的语音助手由 AI 驱动，具备词语检测能力，以响应查询和命令。

常见的唤醒词包括 Hey, Google、Alexa 和 Hey Siri。

当今的唤醒词性能和语音识别由机器学习或 AI 通过云处理来操作。

Sensory 的唤醒词和短语识别引擎使用深度神经网络，提供嵌入式或设备端唤醒词和短语识别引擎（图 16.1）。

![images/533412_1_En_16_Chapter/533412_1_En_16_Fig1_HTML.png](img/533412_1_En_16_Fig1_HTML.png)

图 16.1 唤醒词以调用聊天机器人（Tuchong 2022）

#### 16.3.2.1 定制唤醒词

像 Alexa、Siri 和 Google 这样的唤醒词与高价值和技术产品体验相关联，其他公司则为其产品创建了定制唤醒词和独特性，例如 Hi Toyota 开启了语音用户界面的大门，以加强客户与品牌之间的关系。

#### 16.3.2.2 为什么需要嵌入式词语检测？

唤醒词技术已应用于移动应用之外的场景。一些电池供电的设备，如蓝牙耳机、智能手表、相机和紧急警报设备。

聊天机器人允许用户自然地发出命令。像 `what time is it?` 或 `how many steps have I taken?` 这样的查询是聊天机器人可以零延迟、高精度处理的短语示例。

唤醒词技术可以与语音识别应用程序集成，例如触摸屏点餐、语音控制微波炉，或电视或车辆中的用户识别设置。

### 16.3.3 聊天机器人中的 NLP 组件

一个典型的聊天机器人由以下主要组件构成：

1. 语音转文本将用户语音转换为文本。输入是 wav/mp3 文件，输出是包含用户话语的文本文件。
2. 对话式 NLU 对用户话语文本执行意图识别和实体提取。输出是用户的意图及实体列表。解析当前话语中对先前话语的引用由该组件处理。
3. 对话管理器保留对话记忆，以生成有意义且连贯的聊天。该组件被视为对话状态中的对话记忆，记录了迄今为止出现的实体和意图。因此，输入是先前的对话状态，用于解析当前用户的意图和实体，以生成新的对话状态输出。
4. 答案生成器接收来自前几个阶段的所有输入，以生成对用户话语的回答。
5. 文本转语音从系统答案生成语音文件（WAV 或 mp3）。

这些组件中的每一个都经过单独的训练和评估，例如，语音转文本训练是通过语音文件和相应的转录在标注的语音语料库上进行的。

## 16.4 使用 TensorFlow 和 Transformer 技术构建电影聊天机器人

本研讨会将整合所学技术，包括：TensorFlow（Bansal 2021；Ekman 2021；TensorFlow 2022）、Keras（Géron 2019；Keras 2022a）、带有注意力学习方案的 Transformer 技术（Ekman 2021；Kedia and Rasu 2020；Rothman 2022；Tunstall et al. 2022；Vaswani et al. 2017；Yıldırım and Asgari-Chenaghlu 2021），以构建一个实时的基于领域的聊天机器人系统。Cornell 大型电影对话语料库（Cornell 2022）将用作系统训练的对话数据集。电影数据集可以从 Cornell 数据库（2022）或 Kaggle 的 Cornell 电影语料库存档（2022）下载。

使用 `pip install` 命令调用 TensorFlow 包并安装其数据集：

| In[1] | ![](img/533412_1_En_16_Figa_HTML.gif) | `import tensorflow as tflow`<br>`tflow.random.set_seed(1234)`<br>`# !pip install tensorflow-datasets==1.2.0`<br>`import tensorflow_datasets as tflowDS`<br>`import re`<br>`import matplotlib.pyplot as pyplt` |
| :--- | :--- | :--- |
| ![](img/533412_1_En_16_Figb_HTML.gif) | 1. 除了 TensorFlow 包外，还需安装并导入 `tensorflow-datasets`。如果尚未安装，请使用 `pip install` 命令作为脚本<br>2. 使用 `random.set_seed()` 方法设置复制 TensorFlow 代码所需的所有随机种子 |

### 16.4.1 聊天机器人数据集

本项目使用 Cornell 电影对话语料库。该数据集 `movie_conversations.txt` 包含对话 ID 列表，`movie_lines.txt` 包含关联的对话 ID。它已生成 220,579 段对话和 10,292 个电影角色。

### 16.4.2 电影对话预处理

系统训练设置的最大对话数（`MAX_CONV`）和最大话语长度（`MLEN`）分别为 50,000 和 40。

预处理数据过程（PP）涉及以下步骤：

1. 从数据集中获取 50,000 对电影对话。

### 16.4.2 电影对话的预处理

1. 通过移除特殊字符和控制字符来预处理每条话语。
2. 构建分词器。
3. 对每条话语进行分词。
4. 将最大话语长度限制为 `MLEN`。
5. 过滤并填充话语。

```python
# Set the maximum number of training conversation
MAX_CONV = 50000

# Preprocess all utterances
def pp_utterance(utterance):
    utterance = utterance.lower().strip()
    # Add a space to the following special characters
    utterance = re.sub(r"([?.!,])", r" \1 ", utterance)
    # Delete extrac spaces
    utterance = re.sub(r'[" "]+', " ", utterance)
    # Other than below characters, the other character replace by spaces
    utterance = re.sub(r"[^a-zA-Z?.,!]+", " ", utterance)
    utterance = utterance.strip()
    return utterance

def get_dialogs():
    # Create the dialog object (dlogs)
    id2dlogs = {}
    # Open the movie_lines text file
    with open('data/movie_lines.txt', encoding = 'utf-8', errors = 'ignore') as f_dlogs:
        dlogs = f_dlogs.readlines()
    for dlog in dlogs:
        sections = dlog.replace('\n', '').split(' +++$+++ ')
        id2dlogs[sections[0]] = sections[4]
    query, ans = [], []
    with open('data/movie_conversations.txt',
              encoding = 'utf-8', errors = 'ignore') as f_conv:
        convs = f_conv.readlines()
    for conv in convs:
        sections = conv.replace('\n', '').split(' +++$+++ ')
        # Create movie conservation object m_conv as a list
        m_conv = [conv[1:-1] for conv in sections[3][1:-1].split(', ')]
        for i in range(len(m_conv) - 1):
            query.append(pp_utterance(id2dlogs[m_conv[i]]))
            ans.append(pp_utterance(id2dlogs[m_conv[i + 1]]))
            if len(query) >= MAX_CONV:
                return query, ans
    return query, ans

queries, responses = get_dialogs()
```

选择第 13 条查询并验证响应：

```python
print('Query 13: {}'.format(queries[13]))
print('Response 13: {}'.format(responses[13]))
```

```
Query 13: that s because it s such a nice one .
Response 13: forget french .
```

选择第 100 条查询并验证响应：

```python
print('Query 100: {}'.format(queries[100]))
print('Response 100: {}'.format(responses[100]))
```

```
Query 100: you set me up .
Response 100: i just wanted
```

验证查询（响应）的数量，看其是否在 `MAX_CONV` 范围内：

```python
len(queries)
```

```
50000
```

```python
Len(responses)
```

```
50000
```
