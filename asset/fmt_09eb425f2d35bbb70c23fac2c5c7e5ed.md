
# MIPS（最大内积搜索）

MIPS（最大内积搜索）是许多开放领域问答模型中的关键组件。在检索器 + 读者/生成器框架中，来自知识源的大量段落被编码并存储在内存中。检索模型能够查询内存以识别与问题嵌入具有最大内积的顶级相关段落。

我们需要快速的 MIPS，因为预先计算的段落表示数量可能是巨大的。在运行时实现快速 MIPS 有几种方法，例如[非对称 LSH](https://papers.nips.cc/paper/5329-asymmetric-lsh-alsh-for-sublinear-time-maximum-inner-product-search-mips.pdf)、[数据相关哈希](https://arxiv.org/abs/1501.01062)和[FAISS](https://github.com/facebookresearch/faiss)。

## 语言模型预训练

两个预训练任务对 QA 任务特别有帮助，正如我们上面所讨论的。

+ **逆向填空任务**（由 ORQA 提出）：[填空任务](https://en.wikipedia.org/wiki/Cloze_test)的目标是根据上下文预测被屏蔽的文本。逆向填空任务（ICT）的预测方向相反，旨在根据一个句子预测上下文。在 QA 任务的背景下，一个随机句子可以被视为伪问题，其上下文可以被视为伪证据。

+ **显著跨度屏蔽**（由 REALM 提出）：显著跨度屏蔽是语言模型训练中 MLM 任务的一个特殊情况。首先，我们通过使用标记器识别命名实体和正则表达式识别日期来找到*显著跨度*。然后选择并屏蔽检测到的一个显著跨度。任务是预测这个被屏蔽的显著跨度。

## 摘要

| 模型 | 检索器 | 读者 / 生成器 | 预训练 / 微调 | 端到端 |
| --- | --- | --- | --- | --- |
| DrQA | TF-IDF | 双向 LSTM | – | 否 |
| BERTserini | Aserini + BM25 | 没有 softmax 层的 BERT | 与 SQuAD 微调 | 否 |
| 多段 BERT | ElasticSearch + BM25 | 多段 BERT + 段落排序器 |  | 否 |
| R³ | 经典 IR + Match-LSTM | Match-LSTM |  | 是 |
| ORQA | BERT 嵌入的点积 | BERT-RC | 逆向填空任务 | 是 |
| REALM | BERT 嵌入的点积 | BERT-RC | 显著跨度屏蔽 | 是 |
| DPR | BERT 嵌入的点积 | BERT-RC | 通过 QA 对进行监督训练 | 是 |
| DenSPI | 经典 + 神经信息检索 | – |  | 是 |
| T5 + SSM | – | T5 | SSM 在[CommonCrawl](https://commoncrawl.org/the-data/get-started/)数据上 + 在 QA 数据上进行微调 | 是 |
| GPT3 | – | GPT3 | NSP 在[CommonCrawl](https://commoncrawl.org/the-data/get-started/)数据上 | 是 |
| RAG | DPR 检索器 | [BART](https://arxiv.org/abs/1910.13461) |  | 是 |
| Fusion-in-Decoder | BM25 / DPR 检索器 | Tranformer |  | 否 |

![](img/c272a31e9b28bd10d951b6e49a223503.png)

图 16. 几个问答模型在常见问答数据集上的性能比较。在 TriviaQA 上，报告了两列结果，分别是开放领域测试集（左）和隐藏测试集（右）。 (图片来源：[Izacard & Grave, 2020](https://arxiv.org/abs/2007.01282))。

## 引用

被引用为：

> Weng, Lilian. (2020 年 10 月). 如何构建一个开放领域的问答系统？Lil’Log. https://lilianweng.github.io/posts/2020-10-29-odqa/.

或

```py
@article{weng2020odqa,
  title   = "How to Build an Open-Domain Question Answering System?",
  author  = "Weng, Lilian",
  journal = "lilianweng.github.io",
  year    = "2020",
  month   = "Oct"
  url     = "https://lilianweng.github.io/posts/2020-10-29-odqa/"
} 
```

## 附录：问答数据集

+ [SQuAD 2.0](https://rajpurkar.github.io/SQuAD-explorer/)：斯坦福问答数据集。

+ [RACE](http://www.qizhexie.com/data/RACE_leaderboard)：从为中学和高中学生创建的英语考试中收集的阅读理解数据集。

+ [TREC 问答](https://trec.nist.gov/data/qa.html)：TREC 问答集合。

+ [MS MARCO](https://microsoft.github.io/msmarco/)：一个包含 10 万个真实必应问题和人工生成答案的问答数据集。

+ [CuratedTREC](https://github.com/brmson/dataset-factoid-curated)：基于 TREC 问答任务的基准，由[Baudis & Sedivy (2015)](https://link.springer.com/chapter/10.1007%2F978-3-319-24027-5_20)策划。

+ [Google 自然问题](https://ai.google.com/research/NaturalQuestions/dataset)：包含向 Google 搜索发出的真实用户问题，以及由注释者从维基百科找到的答案。

+ [WebQuestions](https://github.com/brmson/dataset-factoid-webquestions)：设计用于基于知识库的问答，答案限制在 Freebase 实体上。

+ [WikiQA](https://www.microsoft.com/en-us/research/publication/wikiqa-a-challenge-dataset-for-open-domain-question-answering/)：必应查询日志被用作问题的来源。然后将每个问题链接到潜在包含答案的维基百科页面。

+ [WikiMovies](https://research.fb.com/downloads/babi/)：包含来自 OMDb 和 MovieLens 数据库的与电影相关的问题，这些问题可以使用维基百科页面回答。

+ [WikiReading](https://github.com/google-research-datasets/wiki-reading)：通过阅读相应维基百科文章的文本来预测结构化知识库 Wikidata 中的文本值。

+ [TriviaQA](https://nlp.cs.washington.edu/triviaqa/)：一个包含 95K 问题-答案对的阅读理解数据集，由爱好者编写，并独立收集每个问题的多个证据文档。

+ [Jeopardy! 问题](https://www.kaggle.com/tunguz/200000-jeopardy-questions)：包含 200,000+ [Jeopardy!](https://en.wikipedia.org/wiki/Jeopardy!) 问题。

+ [DeepMind Q&A 数据集](https://cs.nyu.edu/~kcho/DMQA/)：来自 CNN 和 Daily Mail 文章的问题/答案对。

+ [bAbi](https://research.fb.com/downloads/babi/)：Facebook 用于文本理解的丰富数据集集合。

+ [FEVER](https://fever.ai/data.html)：用于事实提取和验证。

+ [SearchQA](https://github.com/nyu-dl/dl4ir-searchQA)：问题-答案对从 [J! Archive](https://j-archive.com/) 爬取，然后用 Google 的文本片段进行增强。

+ [Quasar-T](https://github.com/bdhingra/quasar)：从各种互联网来源获取的开放领域琐事问题及其答案的集合。

+ [Quiz bowl](https://people.cs.umass.edu/~miyyer/qblearn/index.html)：包含来自名为 quiz bowl 的琐事竞赛的数据。

+ [AmbigNQ](https://nlp.cs.washington.edu/ambigqa/)：从 NQ-OPEN 数据集中选出的模糊问题。

+ [QA-Overlap](https://github.com/facebookresearch/QA-Overlap)：自然问题、TriviaQA 和 WebQuestions 训练集和测试集之间重叠答案/问题的集合。

## 参考文献

[1] 陈丹琦和斯科特·伊。[“ACL2020 教程：开放领域问答”](https://github.com/danqi/acl2020-openqa-tutorial) 2020 年 7 月。

[2] 陈丹琦等人。[“阅读维基百科以回答开放领域问题”](https://arxiv.org/abs/1704.00051) ACL 2017。| [code](https://github.com/facebookresearch/DrQA)

[3] 王硕航等人。[“R³：强化排序-阅读器用于开放领域问答”](https://arxiv.org/abs/1709.00023) AAAI 2018。

[4] 吉米·林。[“神经炒作和与弱基线的比较。”](https://sigir.org/wp-content/uploads/2019/01/p040.pdf) ACM SIGIR 论坛。Vol. 52。No. 2。2019 年。

[5] 杨伟等人。[“使用 BERTserini 进行端到端开放领域问答”](https://arxiv.org/abs/1902.01718) NAACL 2019。

[6] 克里斯托弗·克拉克和马特·加德纳。[“简单而有效的多段阅读理解。”](https://arxiv.org/abs/1710.10723) arXiv:1710.10723 (2017)。

[7] Rodrigo Nogueira 和 Kyunghyun Cho。[“使用 BERT 进行段落重新排序。”](https://arxiv.org/abs/1901.04085) arXiv 预印本 arXiv:1901.04085 (2019)。| [code](https://github.com/nyu-dl/dl4marco-bert)

[8] 王志国等人。[“多段 BERT：用于开放领域问答的全局归一化 BERT 模型。”](https://arxiv.org/abs/1908.08167) EMNLP 2019。

[9] 徐敏俊等人。[“具有稠密-稀疏短语索引的实时开放领域问答。”](https://arxiv.org/abs/1906.05807) ACL 2019。

[10] Kenton Lee 等人。[“弱监督开放领域问答的潜在检索”](https://arxiv.org/abs/1906.00300) ACL 2019。

[11] Kelvin Guu 等人。[“REALM：检索增强语言模型预训练”](https://arxiv.org/abs/2002.08909) arXiv:2002.08909 (2020)。

[12] Vladimir Karpukhin 等人。[“用于开放领域问答的密集段落检索。”](https://arxiv.org/abs/2004.04906) EMNLP 2020。 | [代码](https://github.com/facebookresearch/DPR)

[13] Patrick Lewis 等人。[“用于知识密集型自然语言处理任务的检索增强生成”](https://arxiv.org/abs/2005.11401) arXiv:2005.11401 (2020)。

[14] Adam Roberts 等人。[“语言模型参数中可以包含多少知识？”](https://arxiv.org/abs/2002.08910) EMNLP 2020。

[15] Tom Brown 等人。[“语言模型是少样本学习者。”](https://arxiv.org/abs/2005.14165) arXiv:2005.14165 (2020)。

[16] Fabio Petroni 等人。[“上下文如何影响语言模型的事实预测”](https://arxiv.org/abs/2005.04611) AKBC 2020。

[17] Gautier Izacard 和 Edouard Grave。[“利用生成模型的段落检索进行开放领域问答。”](https://arxiv.org/abs/2007.01282) arXiv:2007.01282 (2020)。

[18] [“深入深度学习：波束搜索”](https://d2l.ai/chapter_recurrent-modern/beam-search.html)

[19] Patrick Lewis 等人。[“开放领域问答数据集中的问题和答案测试训练重叠”](https://arxiv.org/abs/2008.02637) arXiv:2008.02637 (2020)。 | [数据](https://github.com/facebookresearch/QA-Overlap)

[20] Hervé Jegou 等人。[“Faiss：高效相似性搜索的库”](https://engineering.fb.com/2017/03/29/data-infrastructure/faiss-a-library-for-efficient-similarity-search/) 2017 年 3 月。

[21] Vidhisha Balachandran 等人。[“改进 REALM 的简单有效方法。”](https://arxiv.org/abs/2104.08710) arXiv:2104.08710 (2021)。
