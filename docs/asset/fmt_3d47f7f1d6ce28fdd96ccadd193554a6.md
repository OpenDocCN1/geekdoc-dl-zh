
嗯，它几乎给出了正确答案（当然是AGI的照片）。玩笑归玩笑，`CLIP`通过允许我们通过文本定义类别，而不是将类别硬编码在模型架构中，使得图像分类非常灵活。这结束了我们对多模态Transformer模型的探索，但我们希望这激发了你的兴趣。

## 下一步去哪里？

好了，旅程到此结束；感谢你加入我们穿越Transformer领域的旅程！在整本书中，我们探讨了Transformer如何处理广泛的任务并取得最先进的结果。在本章中，我们看到了当前一代模型如何通过扩展被推向极限，以及它们如何扩展到新的领域和模态。

如果你想巩固你在本书中学到的概念和技能，这里有一些后续建议：

- 加入Hugging Face社区活动

Hugging Face举办专注于改进生态系统中库的短期冲刺活动，这些活动是结识社区和体验开源软件开发的好方法。迄今为止，已经有关于向🤗 Datasets添加600多个数据集、微调300多种不同语言的ASR模型，以及在JAX/Flax中实现数百个项目的冲刺活动。

- 构建你自己的项目

测试你在机器学习中知识的一个非常有效的方法是构建一个项目来解决你感兴趣的问题。你可以重新实现一篇Transformer论文，或者将Transformer应用于一个新领域。

- 向🤗 Transformers贡献模型

如果你在寻找更高级的内容，那么向🤗 Transformers贡献一个新发布的架构是深入了解该库内部机制的好方法。🤗 Transformers文档中有一个详细的指南帮助你入门。

- 撰写你所学内容的博客

将你所学的知识教授给他人是你自身知识的一个有力检验，从某种意义上说，这也是我们撰写本书的主要动力之一！有一些很好的工具可以帮助你开始技术博客写作；我们推荐`fastpages`，因为你可以轻松地使用Jupyter笔记本完成所有事情。

1. J. Kaplan et al., "Scaling Laws for Neural Language Models", (2020).

2. 数据集大小以token数量衡量，而模型大小不包括嵌入层的参数。

3. T. Henighan et al., "Scaling Laws for Autoregressive Generative Modeling", (2020).

4. 然而，最近提出了一个分布式深度学习框架，使较小的团队能够汇集他们的计算资源并以协作方式预训练模型。参见 M. Diskin et al., "Distributed Deep Learning in Open Collaborations", (2021).

尽管标准自注意力实现具有`O(n²)`的时间和内存复杂度，但谷歌研究人员最近的一篇论文表明，通过简单地重新排列操作，可以将内存复杂度降低到`O(log n)`。

Yi Tay 等人，《Efficient Transformers: A Survey》，(2020)。

T. Lin 等人，《A Survey of Transformers》，(2021)。

A. Katharopoulos 等人，《Transformers Are RNNs: Fast Autoregressive Transformers with Linear Attention》，(2020)；K. Choromanski 等人，《Rethinking Attention with Performers》，(2020)。

J. Gordon 和 B. Van Durme，《Reporting Bias and Knowledge Extraction》，(2013)。

M. Chen 等人，《Generative Pretraining from Pixels》，*Proceedings of the 37th International Conference on Machine Learning* 119 (2020):1691–1703, https://proceedings.mlr.press/v119/chen20s.html。

A. Dosovitskiy 等人，《An Image Is Worth 16x16 Words: Transformers for Image Recognition at Scale》，(2020)。

G. Bertasius, H. Wang, 和 L. Torresani，《Is Space-Time Attention All You Need for Video Understanding?》，(2021)。

J. Herzig 等人，《TAPAS: Weakly Supervised Table Parsing via Pre-Training》，(2020)。

A. Baevski 等人，《wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations》，(2020)。

A. Baevski 等人，《Unsupervised Speech Recognition》，(2021)。

Y. Goyal 等人，《Making the V in VQA Matter: Elevating the Role of Image Understanding in Visual Question Answering》，(2016)。

H. Tan 和 M. Bansal，《LXMERT: Learning Cross-Modality Encoder Representations from Transformers》，(2019)；L.H. Li 等人，《VisualBERT: A Simple and Performant Baseline for Vision and Language》，(2019)。

A. Ramesh 等人，《Zero-Shot Text-to-Image Generation》，(2021)。

A. Radford 等人，《Learning Transferable Visual Models from Natural Language Supervision》，(2021)。

# 索引

## A

绝对位置表示，[位置嵌入](Positional Embeddings)

抽象式问答，[超越抽取式问答](Going Beyond Extractive QA)

抽象式摘要，[CNN/DailyMail 数据集](The CNN/DailyMail Dataset)

### Accelerate 库

- 关于，[Hugging Face Accelerate](Hugging Face Accelerate)
- 作为 Hugging Face 生态系统的一部分，[Hugging Face 生态系统](The Hugging Face Ecosystem)
- 对训练循环的更改，[定义训练循环](Defining the Training Loop)
- 与 Trainer 的比较，[定义训练循环](Defining the Training Loop)
- 基础设施配置，[训练运行](The Training Run)
- 启动训练任务，[训练运行](The Training Run)

### Accelerator

- `is_main_process`，[定义训练循环](Defining the Training Loop)
- `prepare()`，[定义训练循环](Defining the Training Loop)
- `process_index`，[定义训练循环](Defining the Training Loop)

准确率指标，[定义性能指标](Defining the performance metrics)，[结论](Conclusion)，[创建性能基准](Creating a Performance Benchmark)

ADAPET 方法，[使用提示的上下文学习和少样本学习](In-Context and Few-Shot Learning with Prompts)

AI Dungeon，[文本生成](Text Generation)

ALBERT 模型，编码器分支，跨度分类

Amazon ASIN，初始化检索器

Ameisen, Emmanuel，创建性能基准

分析，预训练运行，结果与分析-结果与分析

Apache Arrow，初识 Hugging Face Datasets，内存映射

`argmax`，加载自定义模型，贪心搜索解码，为问答分词文本，为问答分词文本，使用 ONNX 和 ONNX Runtime 优化推理

ASR（自动语音识别），语音转文本

### 注意力

- 块局部，稀疏注意力
- 因果，Transformer 架构
- 膨胀，稀疏注意力
- 编码器-解码器，解码器
- 全局，稀疏注意力
- 线性化，线性化注意力
- 掩码多头自注意力，解码器
- 多头，多头注意力
- 缩放点积，缩放点积注意力
- 自注意力，注意力机制，请注意！
- 稀疏，稀疏注意力

"Attention Is All You Need"，前言

注意力头，多头注意力

注意力机制，注意力机制

注意力分数，缩放点积注意力

注意力权重，自注意力

自动类，使用预训练模型

### AutoConfig

- 定义，缩放点积注意力
- `from_pretrained()`，选择良好的学生初始化
- 覆盖默认值，加载自定义模型，选择良好的学生初始化，初始化模型

### AutoModel

- 关于，使用预训练模型
- `from_pretrained()`，使用预训练模型
- `output_attentions`，多头注意力
- TensorFlow 类，使用预训练模型

### AutoModelForCausalLM

- `from_config()`，初始化模型
- `from_pretrained()`，贪心搜索解码，初始化模型
- `gradient_checkpointing`，定义训练循环

`AutoModelForMaskedLM`，微调语言模型

`AutoModelForQuestionAnswering`，为问答分词文本

`AutoModelForSeq2SeqLM`，在 CNN/DailyMail 数据集上评估 PEGASUS

### AutoModelForSequenceClassification

- 关于，加载预训练模型
- `from_pretrained()`，加载预训练模型
- TensorFlow 类，训练模型

自回归注意力，Transformer 架构

自回归语言模型，生成连贯文本的挑战

### AutoTokenizer

- `add_special_tokens`，构建分词器
- `as_target_tokenizer()`，微调 PEGASUS
- `backend_tokenizer.normalizer`，Python 分词器
- `backend_tokenizer.pre_tokenizer`，Python 分词器
- `convert_ids_to_tokens()`，微调语言模型
- `convert_tokens_to_string()`，子词分词
- `decode()`，为命名实体识别分词文本，贪心搜索解码，为问答分词文本
- `from_pretrained()`，子词分词
- 从缓存加载，子词分词
- `padding`，为整个数据集分词，微调 PEGASUS
- `push_to_hub()`，在 Hub 上保存自定义分词器
- `return_special_tokens_mask`，微调语言模型
- `return_tensors`，在 CNN/DailyMail 数据集上评估 PEGASUS
- `truncation`，为整个数据集分词
- `vocab_size`，子词分词

## B

回译，数据增强

`balanced_split()` 函数，创建训练集

BALD（基于分歧的贝叶斯主动学习），不确定性感知自训练

带状注意力，稀疏注意力

BART 模型，编码器-解码器分支，BART

基线摘要，摘要基线

束搜索解码，束搜索解码-束搜索解码

束，束搜索解码

BERT 模型，你好 Transformers，NLP 中的迁移学习，编码器分支，意图检测案例研究，用于微调的知识蒸馏，用于预训练的知识蒸馏，选择良好的学生初始化，使用 ONNX 和 ONNX Runtime 优化推理，实现朴素贝叶斯基线，处理无标签数据

BertViz 库，缩放点积注意力

偏差，Transformer 的主要挑战，构建大规模语料库的挑战

双向注意力，Transformer 架构

BigBird 模型，编码器-解码器分支，稀疏注意力

BigQuery，使用 Google BigQuery 创建数据集

BigScience，扩展的挑战

BLEU 分数，BLEU-BLEU

（神经网络的）主体，主体与头部

玻尔兹曼分布，采样方法

BookCorpus 数据集，NLP 中的迁移学习，编码器分支，构建大规模语料库的挑战

BPE（字节对编码），分词器流水线，分词器模型，Python 分词器

字节级，Python 分词器

## C

C4 数据集，编码器-解码器分支，构建大规模语料库的挑战，构建分词器

CamemBERT 分词器，构建分词器

因果注意力，Transformer 架构

因果语言建模，生成连贯文本的挑战，因果语言建模

CCMatrix 语料库，使用嵌入作为查找表

字符分词，字符分词

Chaudhary, Amit，数据增强

类别分布，查看类别分布

分类头，添加分类头

分类器，微调，训练模型，微调分类器

### ClassLabel

- 关于，初识 Hugging Face Datasets
- `int2str()`，从数据集到数据框，数据集
- `names`，加载自定义模型

## D

- DALL-E 模型，DALL·E
- 数据
    - 数据增强，数据增强
    - 数据可用性，作为 Transformer 的挑战之一，Transformer 的主要挑战
    - 数据领域，数据集
    - 数据格式转换，从数据集到数据帧
- 数据整理器，对整个数据集进行分词，微调 XLM-RoBERTa，微调 PEGASUS，微调语言模型
- 数据并行，定义训练循环
- 数据帧，由数据集对象转换而来，从数据集到数据帧，错误分析，创建训练集
- 数据加载器，实现，实现数据加载器-实现数据加载器
- 数据集（对象）
    - 更改输出格式，从数据集到数据帧，从文本到词元，提取最后的隐藏状态
    - 创建 FAISS 索引，使用嵌入作为查找表
    - 由数据帧转换而来，从数据集到数据帧，错误分析，创建训练集
    - 特征，初识 Hugging Face 数据集
    - `flatten()`，数据集
    - 使用 `map()` 函数处理数据，对整个数据集进行分词，错误分析，为 NER 对文本进行分词-为 NER 对文本进行分词
    - `select()`，数据集
    - `shuffle()`，数据集
- 数据集卡片，[Hugging Face Hub](https://huggingface.co/docs/datasets/index)，[将数据集添加到 Hugging Face Hub](https://huggingface.co/docs/datasets/add_dataset)
- 数据集
    - 添加到 Hugging Face Hub，[将数据集添加到 Hugging Face Hub](https://huggingface.co/docs/datasets/add_dataset)
    - `add_faiss_index()` 函数，[使用嵌入作为查找表](https://huggingface.co/docs/datasets/faiss)
    - `add_faiss_index_from_external_arrays()` 函数，[使用嵌入作为查找表](https://huggingface.co/docs/datasets/faiss)
    - BookCorpus，[NLP 中的迁移学习](https://huggingface.co/docs/datasets/transfer_learning)，[编码器分支](https://huggingface.co/docs/datasets/encoder)，[构建大规模语料库的挑战](https://huggingface.co/docs/datasets/large_scale)
    - 构建自定义代码，[构建自定义代码数据集-使用 Google BigQuery 创建数据集](https://huggingface.co/docs/datasets/custom_dataset)
    - C4，[编码器-解码器分支](https://huggingface.co/docs/datasets/encoder_decoder)，[构建大规模语料库的挑战](https://huggingface.co/docs/datasets/large_scale)，[构建分词器](https://huggingface.co/docs/datasets/tokenizer)
    - CLINC150，[创建性能基准](https://huggingface.co/docs/datasets/benchmark)
    - CNN/DailyMail，[CNN/DailyMail 数据集](https://huggingface.co/docs/datasets/cnn_dailymail)，[在 CNN/DailyMail 数据集上评估 PEGASUS](https://huggingface.co/docs/datasets/pegasus)
    - CodeParrot，[从头训练 Transformer](https://huggingface.co/docs/datasets/training)，[训练运行](https://huggingface.co/docs/datasets/training_run)，[结果与分析](https://huggingface.co/docs/datasets/results)
    - CodeSearchNet，[构建自定义代码数据集](https://huggingface.co/docs/datasets/custom_dataset)
    - CommonCrawl，[编码器分支](https://huggingface.co/docs/datasets/encoder)
    - CoNLL，[多语言 Transformer](https://huggingface.co/docs/datasets/multilingual)
    - 使用 Google BigQuery 创建，[使用 Google BigQuery 创建数据集](https://huggingface.co/docs/datasets/bigquery)
    - CSV，[初识 Hugging Face 数据集](https://huggingface.co/docs/datasets/first_look)
    - CUAD，数据集
    - 数据整理，作为扩展的挑战，扩展的挑战
    - 自定义，初识 Hugging Face 数据集
    - Emotion，初识 Hugging Face 数据集
    - 用于构建基于评论的问答系统，数据集-数据集
    - 用于多语言命名实体识别，数据集-数据集
    - GitHub，获取数据-准备数据
    - GLUE，初识 Hugging Face 数据集
    - ImageNet，NLP 中的迁移学习
    - JSON，初识 Hugging Face 数据集
    - 大型，大型数据集及其获取途径-将数据集添加到 Hugging Face Hub
    - 以各种格式加载，初识 Hugging Face 数据集
    - MNLI，使用无标签数据
    - NQ，数据集
    - OSCAR，构建分词器
    - PAN-X，数据集
    - 数据集的特殊性，错误分析
    - SAMSum，训练摘要模型
    - SQUAD，初识 Hugging Face 数据集，数据集
    - SubjQA，数据集-数据集
    - SUPERB，语音转文本
    - SuperGLUE，编码器分支，编码器-解码器分支
    - 文本，初识 Hugging Face 数据集
    - 对整个数据集进行分词，对整个数据集进行分词
    - VQA，VQA
    - WikiANN，数据集
    - Wikipedia，编码器分支
    - XTREME，数据集
- Datasets 库
    - 关于，Hugging Face 数据集
    - 作为 Hugging Face 生态系统的一部分，Hugging Face Hub
    - 检查所有数据集配置，数据集
    - 检查元数据，初识 Hugging Face 数据集
    - 列出 Hub 上的数据集，初识 Hugging Face 数据集
    - 从 Hub 加载数据集，初识 Hugging Face 数据集
    - 加载本地数据集，初识 Hugging Face 数据集
    - 从 Hub 加载指标，BLEU，ROUGE，创建性能基准
    - 加载远程数据集，初识 Hugging Face 数据集
- Davison, Joe，使用无标签数据
- DDP（数据分布式并行），定义训练循环
- DeBERTa 模型，编码器分支
- 解码器，Transformer 架构，解码器

- `str2int()`，创建性能基准
- CLINC150 数据集，创建性能基准
- CLIP 模型，CLIP
- 封闭域问答，数据集
- [CLS] 词元
    - 关于，子词分词
    - 从分词器中排除，缩放点积注意力
    - 在问答中的作用，处理长段落
    - 在文本分类中的作用，训练文本分类器
    - 特殊词元 ID，对整个数据集进行分词
- CNN（卷积神经网络），视觉
- CNN/DailyMail 数据集，CNN/DailyMail 数据集，在 CNN/DailyMail 数据集上评估 PEGASUS
- CodeParrot 模型，从头训练 Transformer，训练运行，结果与分析
- CodeSearchNet 数据集，构建自定义代码数据集
- Colab 笔记本，软件和硬件要求，结论
- Common Crawl 语料库，编码器分支，多语言 Transformer
- 常识局限性，文本与，超越文本
- 社区问答，问答
- `compile()` 方法，创建知识蒸馏训练器
- `compute()` 函数，BLEU
- `compute_accuracy()` 方法，创建性能基准，使用 ONNX 和 ONNX Runtime 优化推理
- `compute_loss()` 方法，创建知识蒸馏训练器
- `compute_metrics()` 函数，定义性能指标，错误分析，选择良好的学生初始化
- `compute_size()` 函数，创建性能基准，使用 ONNX 和 ONNX Runtime 优化推理
- `concatenate_datasets()` 函数，同时在多种语言上微调
- 条件文本生成，生成连贯文本的挑战
- CoNLL 数据集，多语言 Transformer
- 常量折叠，使用 ONNX 和 ONNX Runtime 优化推理
- 上下文，问答
- 上下文管理器，微调 PEGASUS
- 上下文大小，我们的推文有多长？，子词分词，编码器-解码器分支，训练分词器
- 上下文化嵌入，自注意力
- `convert_graph_to_onnx.convert()` 函数，使用 ONNX 和 ONNX Runtime 优化推理
- `convert_ids_to_tokens()` 方法，子词分词
- `convert_tokens_to_string()` 方法，子词分词
- 语料库，NLP 中的迁移学习，编码器分支，多语言 Transformer，使用嵌入作为查找表，构建大规模语料库的挑战-构建大规模语料库的挑战，构建分词器
- 成本，作为扩展的挑战，扩展的挑战
- 覆盖率指标，衡量分词器性能
- 交叉熵损失，为 NER 对文本进行分词，用于微调的知识蒸馏，无监督数据增强，缩放定律
- 跨语言迁移
    - 关于，跨语言迁移
    - 同时微调多种语言，同时在多种语言上微调-同时在多种语言上微调
    - 零样本迁移，零样本迁移何时有意义？
- CSV 数据集，初识 Hugging Face 数据集
- CTRL 模型，解码器分支
- CUAD 数据集，数据集
- 自定义数据集，初识 Hugging Face 数据集
- 自定义模型，为词元分类创建自定义模型-加载自定义模型，加载自定义模型
- 截断，Top-k 和核采样

### 解码器分支
解码器分支

### 解码器层
Transformer 架构

### 仅解码器模型
Transformer 架构

### 解码
- 束搜索解码，束搜索解码-束搜索解码
- 贪心搜索，贪心搜索解码-贪心搜索解码

### 解码方法
生成连贯文本的挑战，哪种解码方法最佳？

### 深度神经网络
深度神经网络中的稀疏性

### deepset
致谢，使用 Haystack 构建问答管道，初始化阅读器

### 部署
作为扩展的挑战，扩展的挑战

### 对话（会话）
摘要，训练摘要模型

### 对话摘要
生成，生成对话摘要

### 膨胀注意力
稀疏注意力

### 判别器
编码器分支

### DistilBERT 模型
文本分类，我们的推文有多长？，子词分词，训练文本分类器，编码器分支

### 文档长度
作为 Transformer 的挑战，Transformer 的主要挑战

### 文档存储
- 与 Haystack 检索器的兼容性，使用 Haystack 构建问答管道
- 定义，使用 Haystack 构建问答管道
- 使用 Elasticsearch 初始化，初始化文档存储
- 加载文档，初始化检索器
- 加载标签，评估检索器

### 领域
- 适应，NLP 中的迁移学习，领域适应-领域适应，利用未标记数据
- 数据的，数据集

### 领域适应
NLP 中的迁移学习，领域适应-领域适应，利用未标记数据

### 点积
缩放点积注意力-缩放点积注意力，解码器，线性化注意力，CLIP

### 下采样
数据集，零样本迁移何时有意义？

### DPR（密集段落检索）
密集段落检索

### 动态量化
使用量化使模型更快

## E

### 效率
使 Transformer 在生产中高效-移动剪枝
- 关于，使 Transformer 在生产中高效
- 量化模型基准测试，基准测试我们的量化模型
- 创建性能基准，创建性能基准-创建性能基准
- 意图检测，意图检测案例研究
- 知识蒸馏，通过知识蒸馏使模型更小-基准测试我们的蒸馏模型
- 使用 ONNX/ONNX Runtime 优化推理，使用 ONNX 和 ONNX Runtime 优化推理-使用 ONNX 和 ONNX Runtime 优化推理
- 量化，使用量化使模型更快-使用量化使模型更快
- 权重剪枝，使用权重剪枝使模型更稀疏-移动剪枝

### Elasticsearch
初始化文档存储，初始化检索器

### ElasticsearchRetriever.eval() 方法
评估检索器

### ELECTRA 模型
编码器分支

### EleutherAI
解码器分支，扩展的挑战

### ELMO 模型
NLP 中的迁移学习，自注意力

### EM（精确匹配）分数
评估阅读器

### 嵌入
- 上下文化的，自注意力
- 密集的，缩放点积注意力
- distilBERT，训练文本分类器
- 位置的，位置嵌入
- 词元的，Transformer 架构，Transformer 架构
- 用作查找表，使用嵌入作为查找表-使用嵌入作为查找表
- 词的，前言，NLP 中的迁移学习

### Emotion 数据集
初识 Hugging Face 数据集

### 编码器
- 关于，编码器
- 添加分类头，添加分类头
- 添加层归一化，添加层归一化
- 定义，Transformer 架构
- 前馈层，前馈层
- 位置嵌入，位置嵌入
- 自注意力，自注意力-多头注意力

### 编码器分支
编码器分支-编码器分支

### 编码器层
Transformer 架构

### 编码器-解码器注意力
解码器

### 编码器-解码器分支
编码器-解码器分支

### 编码器-解码器模型
编码器-解码器框架，Transformer 架构

### 仅编码器模型
Transformer 架构

### 端到端
训练文本分类器，微调 Transformer，处理长段落，整合所有内容，评估检索器，超越抽取式问答

### 英文维基百科数据集
编码器分支

### EOS（序列结束）词元
Transformer 架构

### 错误分析
错误分析-错误分析，错误分析-错误分析

### 指数
使用量化使模型更快

### 提取
- 从文本中提取答案，从文本中提取答案-处理长段落
- 最后隐藏状态，提取最后隐藏状态

### 抽取式问答
问答，问答

### 抽取式摘要
CNN/DailyMail 数据集

## F

### F.log_softmax() 函数
创建知识蒸馏训练器

### F1 分数
训练模型，性能度量，同时在多种语言上微调，BLEU，评估阅读器，实现朴素基线，微调普通 Transformer

### 事实局限性
文本与，超越文本

### FAISS
- 文档存储，初始化文档存储，密集段落检索
- 使用 FAISS 进行高效相似性搜索，使用嵌入作为查找表
- 索引，添加到数据集对象，使用嵌入作为查找表
- 库，密集段落检索，使用嵌入作为查找表

### 家谱
Transformer 的，认识 Transformer

### FARM 库
- 用于问答的阅读器，初始化阅读器
- 使用 FARM 训练模型，领域适应-领域适应

### FARMReader
- 关于，初始化阅读器
- 与 `pipeline()` 函数的比较，初始化阅读器
- 使用 FARMReader 加载模型，初始化阅读器
- `predict_on_texts()`，初始化阅读器
- `train()`，领域适应，领域适应

### Fast Forward QA 系列
结论

### fastdoc 库
致谢

### fastpages
接下来去哪里？

### 特征提取器
作为特征提取器的 Transformer-训练简单分类器，CLIP

### 特征矩阵
创建，创建特征矩阵

### 前馈层
前馈层

### 少样本学习
使用提示的上下文和少样本学习

### FF NNs（前馈神经网络）
注意力机制

### 过滤噪声
使用 Google BigQuery 创建数据集

### 微调
- 作为 ULMFiT 过程的一步，NLP 中的迁移学习
- 分类器，训练模型，微调分类器
- 用于微调的知识蒸馏，用于微调的知识蒸馏
- 语言模型，微调语言模型-微调语言模型

## G

- 多语言同时处理，多语言同时微调
- PEGASUS，微调 PEGASUS
- transformers，微调 Transformers-保存和共享模型
- 原生 transformers，微调原生 Transformer
- 使用 Keras，训练模型
- XLM-RoBERTa，微调 XLM-RoBERTa-错误分析

`fit()` 方法，训练模型

定点数，通过量化使模型更快

`flatten()` 方法，数据集

浮点数，通过量化使模型更快

`forward()` 函数，为标记分类创建自定义模型

框架，互操作性，使用预训练模型

`from_config()` 方法，初始化模型

`from_pandas()` 方法，创建训练集

`from_pretrained()` 方法，子词标记化，使用预训练模型，加载自定义模型，选择良好的学生初始化，初始化模型

融合操作，使用 ONNX 和 ONNX Runtime 优化推理

`generate()` 函数，贪心搜索解码，束搜索解码，采样方法，Top-k 和核采样，在 CNN/DailyMail 数据集上评估 PEGASUS

生成式问答，超越抽取式问答

生成任务，DALL·E

Geron, Aurelien，本书适合谁？

`getsizeof()` 函数，通过量化使模型更快

`get_all_labels_aggregated()` 方法，评估检索器

`get_dataset_config_names()` 函数，数据集

`get_dummies()` 函数，字符标记化

`get_nearest_examples()` 函数，使用嵌入作为查找表

`get_nearest_examples_batch()` 函数，使用嵌入作为查找表

`get_preds()` 函数，处理无标签数据

GitHub

- 构建问题标签器，构建 GitHub 问题标签器-创建训练切片
- 许可证 API，构建自定义代码数据集
- 仓库，获取数据，从头训练 Transformer
- 网站，处理少量或无标签数据

GitHub Copilot，从头训练 Transformer，构建自定义代码数据集

GitHub REST API，获取数据，构建自定义代码数据集

全局注意力，稀疏注意力

GLUE 数据集，初识 Hugging Face Datasets，编码器分支

Google Colaboratory (Colab)，软件和硬件要求，结论

Google 搜索，问答

Google 的 Meena，文本生成

GPT 模型，Hello Transformers，NLP 中的迁移学习，解码器分支，构建大规模语料库的挑战

GPT-2 模型，解码器分支，文本生成，贪心搜索解码，GPT-2，比较不同摘要，使用嵌入作为查找表，构建大规模语料库的挑战，Python 的标记器，训练标记器，定义训练循环

GPT-3 模型，解码器分支，使用嵌入作为查找表，扩展 Transformer

GPT-J 模型，解码器分支，扩展的挑战

GPT-Neo 模型，解码器分支，扩展的挑战

梯度累积，微调 PEGASUS，定义训练循环

梯度检查点，定义训练循环

贪心搜索编码，贪心搜索解码

Grid Dynamics，结论

真实答案，束搜索解码，比较不同摘要，微调 PEGASUS，评估检索器，评估阅读器，创建性能基准，用于微调的知识蒸馏，选择良好的学生初始化，使用 ONNX 和 ONNX Runtime 优化推理

Gugger, Sylvain，本书适合谁？

## H

硬件要求，软件和硬件要求

井号 (#)，命名实体识别

Haystack 库

- 使用其构建问答管道，使用 Haystack 构建问答管道-整合所有部分
- 评估阅读器，评估阅读器
- 评估检索器，评估检索器-稠密段落检索
- 评估整个管道，评估整个问答管道
- 初始化文档存储，初始化文档存储
- 初始化管道，整合所有部分
- 初始化阅读器，初始化阅读器
- 初始化检索器，初始化检索器
- 检索器-阅读器架构，使用 Haystack 构建问答管道
- 教程，稠密段落检索，结论
- 网站，使用 Haystack 构建问答管道

（神经网络的）头，主体和头

`head_view()` 函数，多头注意力

隐藏状态，编码器-解码器框架，训练文本分类器

Hinton, Geoff，用于微调的知识蒸馏

"我们如何将 Bert 扩展到在 CPU 上服务超过 10 亿日常请求"，在生产中使 Transformer 高效

Howard, Jeremy，本书适合谁？

Hub（参见 Hugging Face Hub）

Hugging Face

- Accelerate 库，Hugging Face Accelerate
- 社区活动，未来方向？
- Datasets 库，Hugging Face Datasets
- 生态系统，Hugging Face 生态系统
- Tokenizers 库，Hugging Face Tokenizers

Hugging Face Datasets，初识 Hugging Face Datasets

Hugging Face Hub

- 关于，Hugging Face Hub
- 向其添加数据集，向 Hugging Face Hub 添加数据集
- 在其上选择问答模型，数据集
- 在其上列出数据集，初识 Hugging Face Datasets
- 登录，定义性能指标
- 在其上保存自定义标记器，在 Hub 上保存自定义标记器
- 在其上保存模型，保存和共享模型
- 小部件，与模型小部件交互

Hugging Face Transformers，发布，Hugging Face Transformers：弥合差距

- （另见 transformers）

Hugging Face 课程，本书适合谁？

人类报告偏差限制，文本与，超越文本

超参数，使用 Optuna 寻找，使用 Optuna 寻找良好的超参数

`hyperparameter_search()` 方法，使用 Optuna 寻找良好的超参数

## I

iGPT 模型，iGPT

ImageNet 数据集，NLP 中的迁移学习

Imbalanced-learn 库，查看类别分布

IMDb，NLP 中的迁移学习

上下文学习，使用提示进行上下文和少样本学习

推理 API，结论，扩展的挑战

推理小部件，Hugging Face Hub

InferKit，文本生成

信息瓶颈，编码器-解码器框架

基础设施，作为扩展的挑战，扩展的挑战

初始化

- 文档存储，初始化文档存储
- 模型，初始化模型
- 阅读器，初始化阅读器
- 检索器，初始化检索器

`init_weights()` 方法，为标记分类创建自定义模型

`int2str()` 方法，从数据集到数据框

意图检测，意图检测案例研究

中间表示，使用 ONNX 和 ONNX Runtime 优化推理

互操作性，框架之间，使用预训练模型

ISO 639-1 语言代码，数据集

Issues 标签页，构建 GitHub 问题标签器

问题标签器，构建，构建 GitHub 问题标签器-创建训练切片

`iter()` 函数，实现数据加载器

`iterative_train_test_split()` 函数，创建训练集，创建训练切片

## J

JAX 库，Hugging Face Transformers：弥合差距

Jira，处理少量或无标签数据

JSON 数据集，初识 Hugging Face Datasets

Jupyter Notebook，训练模型，从头训练 Transformer，语音转文本

## K

Kaggle Notebooks，软件和硬件要求

Karpathy, Andrej，编码器-解码器框架，从数据集到数据框，解码器

### Keras 库、训练模型、创建知识蒸馏训练器

核函数、线性化注意力

键、缩放点积注意力

键/值对、创建性能基准

Kite、从头训练 Transformer

KL（Kullback-Leibler）散度、用于微调的知识蒸馏

知识蒸馏

-   关于、通过知识蒸馏使模型更小
-   模型基准测试、对我们的蒸馏模型进行基准测试
-   选择学生初始化、选择良好的学生初始化
-   创建训练器、创建知识蒸馏训练器
-   使用 Optuna 寻找超参数、使用 Optuna 寻找良好的超参数
-   用于微调、用于微调的知识蒸馏
-   用于预训练、用于预训练的知识蒸馏

## L

标签、处理少量或无标签数据

-   关于、处理少量或无标签数据
-   构建 GitHub Issues 标签器、构建 GitHub Issues 标签器
-   不正确的、错误分析
-   利用未标记数据、利用未标记数据
-   处理少量标签、处理少量标签
-   处理无标签数据、处理无标签数据

语言模型、微调、微调语言模型

语言、作为 Transformer 的挑战、Transformer 的主要挑战

最后隐藏状态、编码器-解码器框架、提取最后隐藏状态

延迟、作为性能基准、创建性能基准

层归一化、添加层归一化

LayoutLM 模型、LayoutLM

LCS（最长公共子串）、ROUGE

学习率预热、添加层归一化

Libraries.io、构建自定义代码数据集

线性化注意力、线性化注意力

`list_datasets()` 函数、初识 Hugging Face 数据集

加载

-   自定义数据集、初识 Hugging Face 数据集
-   自定义模型、加载自定义模型
-   预训练模型、加载预训练模型
-   分词器、子词分词

`load_dataset()` 函数

-   下载配置、内存映射
-   加载单个配置、数据集
-   加载特定版本、CNN/DailyMail 数据集
-   流式传输、流式传输

对数概率、束搜索解码

`logits`、添加分类头、加载自定义模型、生成连贯文本的挑战、束搜索解码、采样方法、为问答分词文本、初始化阅读器、用于微调的知识蒸馏、创建知识蒸馏训练器、使用 ONNX 和 ONNX Runtime 优化推理、微调原生 Transformer

长文本问答、问答

Longformer 模型、稀疏注意力

查找表、用作查找表的嵌入、用作查找表的嵌入

LSTM（长短期记忆）网络、Hello Transformers

Lucene、初始化检索器

LXMERT 模型、VQA

## M

M2M100 模型、编码器-解码器分支、数据增强、用作查找表的嵌入

MAD-X 库、结论

幅度剪枝、幅度剪枝

尾数、通过量化使模型更快

mAP（平均精度均值）、评估检索器

`map()` 方法、对整个数据集分词、提取最后隐藏状态、错误分析、为 NER 分词文本、实现朴素基线、处理无标签数据、数据增强

掩码矩阵、解码器、权重剪枝方法

掩码多头自注意力、解码器

矩阵、缩放点积注意力、通过量化使模型更快、权重剪枝方法

最大内容长度、我们的推文有多长？

平均池化、用作查找表的嵌入

Meena（Google）、文本生成

内存映射、Hugging Face 数据集、内存映射

内存、作为性能基准、创建性能基准

指标

-   准确率、定义性能指标、结论、创建性能基准
-   `add()` 函数、BLEU
-   `add_batch()` 函数、BLEU
-   BLEU、BLEU
-   `compute()`、BLEU
-   完全匹配、评估阅读器
-   F1 分数、训练模型、性能度量、同时在多语言上微调、BLEU、评估阅读器、实现朴素基线、微调原生 Transformer
-   对数概率、束搜索解码
-   平均精度均值、评估检索器
-   困惑度、定义训练循环
-   精确率、性能度量、BLEU
-   召回率、性能度量、BLEU、评估检索器
-   ROUGE、ROUGE
-   SacreBLEU、BLEU

minGPT 模型、解码器

MiniLM 模型、跨度分类

MLM（掩码语言建模）、NLP 中的迁移学习、编码器分支、掩码语言建模

MNLI 数据集、处理无标签数据

模态限制、文本与、超越文本

模型卡片、Hugging Face Hub

模型中心、前言

模型权重、Hugging Face Hub

模型小部件、与模型小部件交互、与模型小部件交互

模型

-   ALBERT、编码器分支、跨度分类
-   BART、编码器-解码器分支、BART
-   BERT、Hello Transformers、NLP 中的迁移学习、编码器分支、意图检测案例研究、用于微调的知识蒸馏、用于预训练的知识蒸馏、选择良好的学生初始化、使用 ONNX 和 ONNX Runtime 优化推理、实现朴素基线、处理无标签数据
-   BigBird、编码器-解码器分支、稀疏注意力
-   CamemBERT、构建分词器
-   CLIP、CLIP
-   CodeParrot、从头训练 Transformer、训练运行、结果与分析
-   CTRL、解码器分支
-   DALL-E、DALL·E
-   DeBERTa、编码器分支
-   DistilBERT、文本分类、我们的推文有多长？、子词分词、训练文本分类器、编码器分支
-   DPR、密集段落检索
-   ELECTRA、编码器分支
-   ELMO、NLP 中的迁移学习、自注意力
-   模型评估、作为扩展的挑战、扩展的挑战
-   GPT、Hello Transformers、NLP 中的迁移学习、解码器分支、构建大规模语料库的挑战
-   GPT-2、解码器分支、用作查找表的嵌入、构建大规模语料库的挑战、Python 分词器、训练分词器、定义训练循环
-   GPT-3、解码器分支、用作查找表的嵌入、扩展 Transformer
-   GPT-J、解码器分支、扩展的挑战
-   GPT-Neo、解码器分支、扩展的挑战
-   iGPT、iGPT
-   初始化、初始化模型
-   LayoutLM、LayoutLM
-   Longformer、稀疏注意力
-   LSTM、Hello Transformers
-   LXMERT、VQA
-   M2M100、编码器-解码器分支、数据增强、用作查找表的嵌入
-   Meena、文本生成
-   minGPT、解码器
-   miniLM、跨度分类
-   朴素贝叶斯、实现朴素基线
-   PEGASUS、PEGASUS、在 CNN/DailyMail 数据集上评估 PEGASUS、在 SAMSum 上评估 PEGASUS、微调 PEGASUS
-   模型性能、作为性能基准、创建性能基准
-   RAG、超越抽取式问答
-   Reformer、稀疏注意力
-   ResNet、NLP 中的迁移学习、VQA
-   RNN、编码器-解码器框架
-   RoBERTa、编码器分支、跨度分类
-   保存、保存和共享模型
-   共享、保存和共享模型
-   T5、编码器-解码器分支、T5、构建分词器
-   TAPAS、问答、表格
-   训练、训练模型
-   模型类型、创建知识蒸馏训练器
-   ULMFiT、Hello Transformers、NLP 中的迁移学习
-   VisualBERT、VQA
-   ViT、ViT
-   Wav2Vec2、语音转文本
-   XLM、编码器分支
-   XLM-RoBERTa、使用预训练模型、编码器分支、多语言 Transformer、微调 XLM-RoBERTa、跨度分类

`model_init()` 方法、微调 XLM-RoBERTa

移动剪枝、移动剪枝

多头注意力、多头注意力

多标签文本分类问题、构建 GitHub Issues 标签器

多语言命名实体识别，多语言命名实体识别-与模型组件交互

- 关于，多语言命名实体识别
- Transformer模型类剖析，Transformer模型类剖析
- 主体，主体与头部
- 为分词分类创建自定义模型，为分词分类创建自定义模型-加载自定义模型
- 跨语言迁移，跨语言迁移-同时在多种语言上微调
- 数据集，数据集-数据集
- 错误分析，错误分析-错误分析
- 同时在多种语言上微调，同时在多种语言上微调-同时在多种语言上微调
- 微调XLM-RoBERTa，微调XLM-RoBERTa-错误分析
- 头部，主体与头部
- 与模型组件交互，与模型组件交互
- 加载自定义模型，加载自定义模型-加载自定义模型
- 多语言Transformer，多语言Transformer
- 性能度量，性能度量
- SentencePiece分词器，SentencePiece分词器
- 分词，深入探讨分词-SentencePiece分词器
- 分词器流水线，分词器流水线
- 为NER分词文本，为NER分词文本-为NER分词文本
- 用于命名实体识别的Transformer，用于命名实体识别的Transformer
- XLM-RoBERTa，多语言Transformer
- 零样本迁移，零样本迁移何时有意义？

多语言Transformer，多语言Transformer
多模态Transformer，多模态Transformer-语音转文本

## N

n-gram惩罚，束搜索解码
n-gram，ROUGE
朴素基线，实现，实现朴素基线-实现朴素基线
朴素贝叶斯分类器，实现朴素基线
命名实体，命名实体识别
NER（命名实体识别）

- 对齐预测，性能度量
- 作为Transformer应用，命名实体识别
    - （另见多语言命名实体识别）
- 任务，多语言Transformer，错误分析，跨语言迁移
- 为NER分词文本，为NER分词文本-为NER分词文本
- 用于命名实体识别的Transformer，用于命名实体识别的Transformer

神经网络架构，前言，你好Transformer，编码器-解码器框架

Neural Networks Block Movement Pruning库，运动剪枝

下一个词元概率，束搜索解码

NLI（自然语言推理），使用无标签数据-使用无标签数据

NLP（自然语言处理），迁移学习，NLP中的迁移学习-Hugging Face Transformer：弥合差距

NlpAug库，数据增强

NLU（自然语言理解），编码器分支

噪声，过滤，使用Google BigQuery创建数据集

`nonlocal`关键字，训练分词器

归一化，添加层归一化，分词器流水线

`notebook_login()`函数，向Hugging Face Hub添加数据集

NQ数据集，数据集

NSP（下一句预测），编码器分支

核采样，Top-k和核采样-Top-k和核采样

数值化，字符分词

## O

`objective()`函数，使用Optuna寻找良好超参数

偏移量跟踪，Python分词器

独热编码，字符分词，缩放点积注意力

独热向量，字符分词，训练文本分类器

`one_hot()`函数，字符分词

ONNX-ML，使用ONNX和ONNX Runtime优化推理

ONNX/ONNX Runtime，优化推理，使用ONNX和ONNX Runtime优化推理-使用ONNX和ONNX Runtime优化推理

不透明性，作为Transformer的挑战，Transformer的主要挑战

开源，处理少量或无标签，构建自定义代码数据集，分词器模型，扩展的挑战，未来方向？

开放域问答，数据集

OpenAI，NLP中的迁移学习，解码器分支，文本生成，贪心搜索解码，使用嵌入作为查找表，扩展的挑战

OpenMP，使用ONNX和ONNX Runtime优化推理

算子集，使用ONNX和ONNX Runtime优化推理

"Optimal Brain Surgeon"论文，权重剪枝方法

Optuna，寻找超参数，使用Optuna寻找良好超参数

ORT（ONNX Runtime），使用ONNX和ONNX Runtime优化推理

OSCAR语料库，构建分词器

超出范围的查询，意图检测案例研究

## P

PAN-X数据集，数据集，错误分析

`pandas.Series.explode()`函数，错误分析

Paperspace Gradient Notebooks，软件和硬件要求

部分假设，束搜索解码

`Path.stat()`函数，创建性能基准

PEGASUS模型

- 关于，PEGASUS
- 在CNN/DailyMail数据集上评估，在CNN/DailyMail数据集上评估PEGASUS
- 在SAMSum上评估，在SAMSum上评估PEGASUS
- 微调，微调PEGASUS-微调PEGASUS

性能

- 创建基准，创建性能基准-创建性能基准
- 定义指标，定义性能指标
- 度量，性能度量
- 与规模的关系，缩放定律

`perf_counter()`函数，创建性能基准

置换等变，添加层归一化

`pip`，前言

流水线

- 使用Haystack构建，使用Haystack构建问答流水线-整合所有内容
- 分词器，分词器流水线，分词器模型
- Transformers库，文本分类

`pipeline()`函数

- `aggregation_strategy`，文本分类
- 定义，文本分类
- 命名实体识别，文本分类
- 问答，问答
- 摘要，摘要
- 文本分类，文本分类
- 文本生成，文本生成
- 翻译，翻译
- 使用Hub上的模型，摘要

`plot_metrics()`函数，基准测试我们的蒸馏模型

池化，使用嵌入作为查找表

`Popen()`函数，初始化文档存储

逐位置前馈层，前馈层

位置嵌入，Transformer架构，位置嵌入

后层归一化，添加层归一化

后处理，分词器流水线

前层归一化，添加层归一化

`predict()`方法，训练模型，跨语言迁移

`prepare()`函数，定义训练循环

预分词，分词器流水线

预训练模型，使用预训练模型，加载预训练模型

预训练

- 关于，NLP中的迁移学习
- 作为ULMFiT过程中的一步，NLP中的迁移学习
- 知识蒸馏，用于预训练的知识蒸馏
- 目标，预训练目标的故事

提示，使用提示进行上下文和少样本学习

比例，连续词，衡量分词器性能

伪标签，不确定性感知自训练

`push_to_hub()`方法，保存和共享模型，在Hub上保存自定义分词器

Python，分词器，Python分词器-Python分词器

PyTorch库

- 关于，Hugging Face Transformer：弥合差距
- 类和方法，缩放点积注意力
- Hub，Hugging Face Hub
- 互操作性，使用预训练模型

## Q

问答（QA），问答——超越抽取式问答

- 关于，问答
- 生成式，超越抽取式问答
- 作为Transformer应用，问答
- 使用Haystack构建流水线，使用Haystack构建问答流水线——整合所有组件
- 构建基于评论的系统，构建基于评论的问答系统——整合所有组件
- 封闭域，数据集
- 社区，问答
- 数据集，数据集——数据集
- 领域适应，领域适应——领域适应
- 评估阅读器，评估阅读器——评估阅读器
- 评估检索器，评估检索器——稠密段落检索
- 评估整个流水线，评估整个问答流水线
- 从文本中提取答案，从文本中提取答案——处理长段落
- 抽取式，问答，问答
- 生成式，超越抽取式问答
- 改进流水线，改进我们的问答流水线——评估阅读器
- 长段落，处理长段落
- 长文本，问答
- 开放域，数据集
- RAG（检索增强生成），超越抽取式问答
- 区间分类任务，区间分类
- SQuAD数据集，数据集
- 表格问答，表格
- 为问答分词文本，为问答分词文本——为问答分词文本

生成文本的质量，衡量生成文本的质量——ROUGE

量化

- 关于，通过量化使模型更快——通过量化使模型更快
- 基准测试模型，基准测试我们的量化模型
- 动态，通过量化使模型更快
- 量化感知训练，通过量化使模型更快
- 静态，通过量化使模型更快
- 策略，通过量化使模型更快

`quantize_dynamic()`函数，通过量化使模型更快，使用ONNX和ONNX Runtime优化推理

`quantize_per_tensor()`函数，通过量化使模型更快

查询，缩放点积注意力

问答对，问答，评估检索器，评估阅读器，领域适应

问题-上下文对，处理长段落

## R

小数点，通过量化使模型更快

RAG（检索增强生成），超越抽取式问答

RAG-Sequence模型，超越抽取式问答

RAG-Token模型，超越抽取式问答

随机注意力，稀疏注意力

阅读器

- 作为检索器-阅读器架构的组件，使用Haystack构建问答流水线
- 评估，评估阅读器——评估阅读器
- 初始化，初始化阅读器

阅读理解模型，问答

README卡片，将数据集添加到Hugging Face Hub

召回率，评估检索器

`recv`关键字，训练分词器

Reformer模型，稀疏注意力

相对位置表示，位置嵌入

ResNet模型，NLP中的迁移学习，VQA

`retrieve()`方法，初始化检索器

检索器

- 作为检索器-阅读器架构的组件，使用Haystack构建问答流水线
- 评估，评估检索器——稠密段落检索
- 初始化，初始化检索器

检索器-阅读器架构，使用Haystack构建问答流水线

基于评论的问答系统，构建，构建基于评论的问答系统——整合所有组件

RNN（循环神经网络），编码器-解码器框架

RoBERTa模型，编码器分支，区间分类

ROUGE分数，ROUGE

`run()`方法，整合所有组件，评估检索器

`run_benchmark()`方法，创建性能基准

Rust编程语言，Hugging Face分词器，Python的分词器

## S

SacreBLEU，BLEU

样本效率，缩放定律

`sample()`方法，数据集

采样方法，采样方法——Top-k和核采样

SAMSum数据集，训练摘要模型

三星，训练摘要模型

保存

- 在Hugging Face Hub上保存自定义分词器，在Hub上保存自定义分词器
- 模型，保存和共享模型

缩放点积注意力，缩放点积注意力——缩放点积注意力

缩放定律，缩放定律

缩放Transformer

- 关于，缩放Transformer
- 挑战，缩放的挑战
- 线性化注意力，线性化注意力
- 缩放定律，缩放定律
- 自注意力机制，请注意！
- 稀疏注意力，稀疏注意力

Scikit-learn格式，创建特征矩阵

Scikit-multilearn库，创建训练集

`select()`方法，数据集

自注意力，注意力机制，请注意！

自注意力层

- 关于，自注意力
- 多头注意力，多头注意力——多头注意力
- 缩放点积注意力，缩放点积注意力——缩放点积注意力

SentencePiece分词器，深入探讨分词，SentencePiece分词器

情感分析，Transformer应用之旅

`sent_tokenize()`函数，PEGASUS

[SEP]标记，子词分词，对整个数据集分词，缩放点积注意力，多头注意力，深入探讨分词，分词器流水线，为问答分词文本，处理长段落，微调语言模型

seq2seq（序列到序列），编码器-解码器框架，序列到序列训练

`seqeval`库，性能度量

Sequence类，数据集

`setup_logging()`方法，定义训练循环

`set_format()`方法，从数据集到DataFrame

共享模型，保存和共享模型

`shuffle()`方法，数据集，流式处理

符号，通过量化使模型更快

有效数字，通过量化使模型更快

银标准，错误分析

相似度函数，缩放点积注意力

跳跃连接，添加层归一化

平滑幂律，缩放定律

`softmax`，缩放点积注意力，缩放点积注意力，解码器，编码器分支，生成连贯文本的挑战，贪心搜索解码，采样方法，为问答分词文本，初始化阅读器，用于微调的知识蒸馏，创建知识蒸馏训练器

软件要求，软件和硬件要求

SoundFile库，语音转文本

区间分类任务，区间分类

稀疏注意力，缩放与，稀疏注意力

语音转文本，语音转文本——语音转文本

加速，使用嵌入作为查找表

`split()`函数，词分词

SQuAD（斯坦福问答数据集），初识Hugging Face数据集，数据集，评估阅读器，领域适应

Stack Overflow，问答，创建性能基准

最先进，使Transformer在生产中高效

静态量化，通过量化使模型更快

`str2int()`方法，创建性能基准

流式数据集，流式处理

主观性，数据集

SubjQA数据集，数据集——数据集

子层，编码器，前馈层，解码器

子词生育率，衡量分词器性能

子词分词，子词分词

摘要，摘要——生成对话摘要

## T

T5 模型，编码器-解码器分支，T5，构建分词器

表格问答，表格

TabNine，从头训练 Transformer

TAPAS 模型，问答，表格

任务无关蒸馏，选择良好的学生初始化

`Tensor.masked_fill()` 函数，解码器

`Tensor.storage()` 函数，通过量化使模型更快

TensorBoard，定义训练循环

TensorFlow

- 关于，Hugging Face Transformers：弥合差距
- 类和方法，缩放点积注意力
- 使用 Keras API 微调模型，训练模型
- Hub，Hugging Face Hub
- 网站，本书适合谁？

张量

- 批量矩阵乘积，缩放点积注意力
- 转换为 TensorFlow，训练模型
- 创建独热编码，字符分词
- 用掩码填充元素，解码器
- 整数表示，通过量化使模型更快
- 量化，通过量化使模型更快
- 在分词器中返回，提取最后隐藏状态
- 存储大小，通过量化使模型更快

`test_step()` 方法，创建知识蒸馏训练器

文本

- 从文本中提取答案，从文本中提取答案-处理长段落
- 超越文本，超越文本-接下来去哪里？
- 为问答分词，为问答分词文本-为问答分词文本
- 视觉与文本，视觉与文本-接下来去哪里？

文本分类，文本分类-结论

- 关于，文本分类
- 作为 Transformer 应用，文本分类
- 字符分词，字符分词
- 类别分布，查看类别分布
- DataFrames，从数据集到 DataFrames
- 数据集，数据集-Hugging Face 数据集初探
- Datasets 库，数据集-Hugging Face 数据集初探
- 微调 Transformer，微调 Transformer-保存和共享模型
- 推文长度，我们的推文有多长？
- 子词分词，子词分词
- 对整个数据集分词，对整个数据集分词
- 训练文本分类器，训练文本分类器-训练一个简单分类器
- Transformer 作为特征提取器，Transformer 作为特征提取器-训练一个简单分类器
- 词分词，词分词

文本数据集，Hugging Face 数据集初探

文本蕴含，使用无标签数据

文本生成，文本生成-哪种解码方法最佳？

- 关于，文本生成
- 作为 Transformer 应用，文本生成
- 束搜索解码，束搜索解码-束搜索解码
- 挑战，生成连贯文本的挑战
- 选择解码方法，哪种解码方法最佳？
- 贪心搜索解码，贪心搜索解码
- 采样方法，采样方法-Top-k 和核采样

文本摘要管道，文本摘要管道-PEGASUS

TextAttack 库，数据增强

TF-IDF（词频-逆文档频率）算法，初始化检索器

TimeSformer 模型，ViT

时间步，注意力机制，自注意力，解码器，生成连贯文本的挑战，束搜索解码，采样方法

`time_pipeline()` 函数，创建性能基准

TLM（翻译语言建模），编码器分支

令牌分类，为令牌分类创建自定义模型，为令牌分类创建自定义模型-加载自定义模型

令牌嵌入，Transformer 架构，自注意力

令牌扰动，数据增强

分词

- 关于，从文本到令牌，深入分词
- 字符，字符分词
- 整个数据集，对整个数据集分词
- 子词，子词分词
- 为问答分词文本，为问答分词文本-为问答分词文本
- 为 NER 分词文本，为 NER 分词文本-为 NER 分词文本
- 词，词分词

分词器模型，分词器管道，分词器模型

分词器管道，分词器管道

分词器

- 关于，命名实体识别
- 构建，构建分词器-训练分词器
- 用于 Python，用于 Python 的分词器-用于 Python 的分词器
- 测量性能，测量分词器性能
- 保存到 Hugging Face Hub，在 Hub 上保存自定义分词器
- 训练，训练分词器-训练分词器

Tokenizers 库

- 关于，Hugging Face Tokenizers
- 作为 Hugging Face 生态系统的一部分，Hugging Face 生态系统
- 自动类，使用预训练模型
- 从 Hub 加载分词器，使用预训练模型
- 对文本分词，使用预训练模型

Top-k 采样，Top-k 和核采样-Top-k 和核采样

Top-p 采样，Top-k 和核采样-Top-k 和核采样

`torch.bmm()` 函数，缩放点积注意力

`torch.save()` 函数，创建性能基准，使用 ONNX 和 ONNX Runtime 优化推理

`torch.tril()` 函数，解码器

`to_tf_dataset()` 方法，训练模型

`train()` 方法，领域适应，选择良好的学生初始化

### Trainer

- 关于，你将学到什么
- 计算自定义损失，创建知识蒸馏训练器
- 创建自定义 Trainer，创建知识蒸馏训练器
- 定义指标，定义性能指标，微调 XLM-RoBERTa，选择良好的学生初始化，微调一个普通 Transformer
- 微调模型，训练模型
- 生成预测，训练模型
- `hyperparameter_search()`，使用 Optuna 寻找良好超参数
- 知识蒸馏，创建知识蒸馏训练器
- 记录历史，微调语言模型
- `model_init()`，微调 XLM-RoBERTa

## U

- UDA（无监督数据增强），处理少量至无标签数据，无监督数据增强
- ULMFiT（通用语言模型微调），你好Transformer，NLP中的迁移学习
- UMAP算法，可视化训练集
- Unicode规范化，分词器流水线，Python分词器
- Unigram，分词器模型
- 无标签数据，利用，利用无标签数据-不确定性感知自训练
- 上采样，解码器分支
- UST（不确定性感知自训练），处理少量至无标签数据，不确定性感知自训练

## V

- 值，缩放点积注意力
- 原始Transformer，微调，微调原始Transformer
- 视觉，视觉-ViT，视觉与文本-未来走向何方？
- VisualBERT模型，VQA
- 可视化训练集，可视化训练集
- ViT模型，ViT
- VQA数据集，VQA

## W

- Wav2Vec2模型，语音转文本
- 网络文本，多语言命名实体识别，构建大规模语料库的挑战，扩展性挑战
- 权重剪枝
  - 关于，通过权重剪枝使模型更稀疏
  - 方法，权重剪枝方法-移动剪枝
  - 深度神经网络中的稀疏性，深度神经网络中的稀疏性
- 加权平均，自注意力
- Weights & Biases，定义训练循环
- WikiANN数据集，数据集
- 词分词，词分词
- WordPiece，子词分词，深入探讨分词，分词器模型
- `word_ids()`函数，为NER分词文本
- Write With Transformer，文本生成
- `write_documents()`方法，初始化文档存储

## X

- XLM模型，编码器分支
- XLM-RoBERTa模型，使用预训练模型，编码器分支，多语言Transformer，微调XLM-RoBERTa-错误分析，跨度分类
- XTREME基准测试，数据集

## Z

- 零点，通过量化使模型更快
- 零样本分类，处理无标签数据-处理无标签数据
- 零样本跨语言迁移，多语言命名实体识别
- 零样本学习，多语言命名实体识别
- 零样本迁移，多语言命名实体识别，零样本迁移何时有意义？

## 关于作者

**刘易斯·滕斯特尔**是Hugging Face的机器学习工程师。他曾在NLP、拓扑数据分析和时间序列领域为初创公司和企业构建机器学习应用。刘易斯拥有理论物理学博士学位，并在澳大利亚、美国和瑞士担任过研究职位。他目前的工作重点是为NLP社区开发工具并教授人们如何有效使用它们。

**莱安德罗·冯·韦拉**是Hugging Face开源团队的机器学习工程师。他拥有多年行业经验，通过在整个机器学习技术栈上工作将NLP项目投入生产，并且是一个名为TRL的流行Python库的创建者，该库将Transformer与强化学习相结合。

**托马斯·沃尔夫**是Hugging Face的首席科学官兼联合创始人。他的团队致力于催化和普及NLP研究。在联合创立Hugging Face之前，托马斯获得了物理学博士学位，后来又获得了法学学位。他曾担任物理学研究员和欧洲专利律师。

## 版权页

《*Natural Language Processing with Transformers*》封面上的鸟是椰子吸蜜鹦鹉（*Trichoglossus haematodus*），它是长尾鹦鹉和鹦鹉的近亲。它也被称为绿颈吸蜜鹦鹉，原产于大洋洲。

椰子吸蜜鹦鹉的羽毛与其色彩斑斓的热带和亚热带环境融为一体；它们的绿色颈背下方是黄色领圈，上方是深蓝色的头部，头部末端是橙红色的喙。它们的眼睛是橙色的，胸部羽毛是红色的。椰子吸蜜鹦鹉拥有七种吸蜜鹦鹉中最长、最尖的尾巴之一，尾巴上部为绿色，下部为黄色。这些鸟的体长为10到12英寸，体重为3.8到4.8盎司。

椰子吸蜜鹦鹉实行一夫一妻制，一次产下两枚哑光白色的卵。它们在桉树上建造超过80英尺高的巢穴，在野外可存活15到20年。该物种因栖息地丧失和宠物贸易捕捉而受到威胁。奥莱利封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由Karen Montgomery绘制，基于《*English Cyclopedia*》中的一幅黑白版画。封面字体为Gilroy Semibold和Guardian Sans。正文字体为Adobe Minion Pro；标题字体为Adobe Myriad Condensed；代码字体为Dalton Maag的Ubuntu Mono。
