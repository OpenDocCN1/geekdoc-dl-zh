
# Torchvision 函数式操作

| `resized_crop(img: torch.Tensor, top: int, left: int, height: int, width: int, size: List[int], interpolation: int = 2)` |
| `rgb_to_grayscale(img: torch.Tensor, num_output_channels: int = 1)` |
| `rotate(img: torch.Tensor, angle: float, resample: int = 0, expand: bool = False, center: Optional[List[int]] = None, fill: Optional[int] = None)` |
| `ten_crop(img: torch.Tensor, size: List[int], vertical_flip: bool = False)` |
| `to_grayscale(img, num_output_channels=1)` |
| `to_pil_image(pic, mode=None)` |
| `to_tensor(pic)` |
| `vflip(img: torch.Tensor)` |
| `utils.save_image(tensor: Union[torch.Tensor, List[torch.Tensor]], fp: Union[str, pathlib.Path, BinaryIO], nrow: int = 8, padding: int = 2, normalize: bool = False, range: Optional[Tuple[int, int]] = None, scale_each: bool = False, pad_value: int = 0, format: Optional[str] = None)` |
| `utils.make_grid(tensor: Union[torch.Tensor, List[torch.Tensor]], nrow: int = 8, padding: int = 2, normalize: bool = False, range: Optional[Tuple[int, int]] = None, scale_each: bool = False, pad_value: int = 0)` |

如上表所示，Torchvision 提供了一套强大的函数式操作，你可以用来处理图像数据。每个操作都有自己的一组参数，用于精细控制。

此外，Torchvision 还提供了便于 I/O 和操作的函数。表 8-16 列出了其中一些函数。

## 表 8-16. Torchvision 用于 I/O 和操作的函数

| 函数 |
|---|
| **视频** |
| `io.read_video(filename: str, start_pts: int = 0, end_pts: Optional[float] = None, pts_unit: str = pts)` |
| `io.read_video_timestamps(filename: str, pts_unit: str = pts)` |
| `io.write_video(filename: str, video_array: torch.Tensor, fps: float, video_codec: str = libx264, options: Optional[Dict[str, Any]] = None)` |
| **细粒度视频** |
| `io.VideoReader(path, stream=video)` |

### 函数

#### 图像

```
io.decode_image(input: torch.Tensor)
io.encode_jpeg(input: torch.Tensor, quality: int = 75)
io.read_image(path: str)
io.write_jpeg(input: torch.Tensor, filename: str, quality: int = 75)
io.encode_png(input: torch.Tensor, compression_level: int = 6)
io.write_png(input: torch.Tensor, filename: str, compression_level: int = 6)
```

提供上述函数是为了让你能够快速读写多种格式的视频和图像文件。它们允许你加速图像和视频处理，而无需从头编写这些函数。

如你所见，Torchvision 是一个功能丰富、支持良好且成熟的 PyTorch 包。本节提供了 Torchvision API 的快速参考。在下一节中，我们将探索另一个用于 NLP 和文本应用的流行 PyTorch 包，名为 Torchtext。

## 用于 NLP 的 Torchtext

Torchtext 包包含一系列用于 NLP 的数据处理工具和流行数据集。Torchtext API 与 Torchvision API 略有不同，但整体方法是相同的。

### 创建数据集对象

首先，你需要创建一个数据集并描述一个预处理流程，就像我们使用 Torchvision transforms 所做的那样。Torchtext 提供了一组开箱即用的知名数据集。例如，我们可以按照以下代码加载 IMDb 数据集：

```
from torchtext.datasets import IMDB

train_iter, test_iter = IMDB(split=('train', 'test'))

next(train_iter)
# out:
# ('neg',
# 'I rented I AM CURIOUS-YELLOW ...')
```

我们自动创建一个迭代器，并可以使用 `next()` 访问数据。

> **警告**
>
> Torchtext 在 PyTorch 1.8 中显著更改了其 API。如果本节中的代码返回错误，你可能需要升级你的 PyTorch 版本。

### 预处理数据

Torchtext 还提供了预处理文本和创建数据管道的功能。预处理任务可能包括定义分词器、词汇表和数值嵌入。

在新的 Torchtext API 中，你可以使用 `data.get_tokenizer()` 函数访问不同的分词器，如以下代码所示：

```
from torchtext.data.utils import get_tokenizer

tokenizer = get_tokenizer('basic_english')
```

在新 API 中创建词汇表也很灵活。你可以直接使用 `Vocab` 类构建词汇表，如以下代码所示：

```
from collections import Counter
from torchtext.vocab import Vocab

train_iter = IMDB(split='train')
counter = Counter()
for (label, line) in train_iter:
    counter.update(tokenizer(line))
vocab = Vocabulary(counter,
                   min_freq=10,
                   specials=('<unk>',
                             '<bos>',
                             '<eos>',
                             '<pad>'))
```

如你所见，我们可以设置 `min_freq` 来指定词汇表中的截止频率。我们还可以将标记分配给特殊符号，如 `<bos>` 和 `<eos>`，如 `Vocab` 类的构造函数所示。

另一个有用的功能是为文本和标签定义转换，如以下代码所示：

```
text_transform = lambda x: [vocab['<bos>']] \
    + [vocab[token] \
        for token in tokenizer(x)] + [vocab['<eos>']]

label_transform = lambda x: 1 \
    if x == 'pos' else 0

print(text_transform("programming is awesome"))
# out: [1, 8320, 12, 1156, 2]
```

我们将文本字符串传递给转换函数，并使用词汇表和分词器来预处理数据。

### 创建用于批处理的 Dataloader

现在我们已经加载并预处理了数据，最后一步是创建一个 dataloader 来从数据集中采样和批处理数据。我们可以使用以下代码创建一个 dataloader：

```
from torch.utils.data import DataLoader

train_iter = IMDB(split='train')
train_dataloader = DataLoader(
    list(train_iter),
    batch_size=8,
    shuffle=True)

# for text, label in train_dataloader
```

你可能注意到这段代码与我们在 Torchvision 中创建 dataloader 的代码相似。我们不是传入数据集对象，而是将 `train_iter` 转换为 `list()` 后传入。`DataLoader()` 构造函数还接受 `batch_sampler` 和 `collate_fcn` 参数（未在前面的代码中显示；请参阅文档），因此你可以自定义数据集的采样和整理方式。创建 dataloader 后，使用它来训练你的模型，如前面的代码注释所示。

Torchtext 有许多有用的功能。让我们探索一下 API 中可用的内容。

### 数据 (torchtext.data)

`torchtext.data` API 提供了在 PyTorch 中创建基于文本的数据集对象的函数。表 8-17 列出了 `torchtext.data` 中可用的函数。

#### 表 8-17. Torchtext 数据

| 函数 | 描述 |
|---|---|
| **torchtext.data.utils** | |
| `get_tokenizer(tokenizer, language=en)` | 为字符串句子生成分词器函数 |
| `ngrams_iterator(token_list, ngrams)` | 返回一个迭代器，该迭代器生成给定的标记及其 n-gram |
| **torchtext.data.functional** | |
| `generate_sp_model(filename, vocab_size=20000, model_type=unigram, model_prefix=m_user)` | 训练一个 SentencePiece 分词器 |
| `load_sp_model(spm)` | 从文件加载 SentencePiece 模型 |
| `sentencepiece_numericalizer(sp_model)` | 创建一个生成器，该生成器接收一个文本句子，并根据 SentencePiece 模型输出相应的标识符 |
| `sentencepiece_tokenizer(sp_model)` | 创建一个生成器，该生成器接收一个文本句子，并根据 SentencePiece 模型输出相应的标记 |
| `custom_replace(replace_pattern)` | 作为转换函数来转换文本字符串 |
| `simple_space_split(iterator)` | 作为转换函数，按空格分割文本字符串 |
| `numericalize_tokens_from_iterator(vocab, iterator, removed_tokens=None)` | 从带有词汇表的标记迭代器中生成标识符列表 |
| **torchtext.data.metrics** | |
| `bleu_score(candidate_corpus, references_corpus, max_n=4, weights=[0.25, 0.25, 0.25, 0.25])` | 计算候选翻译语料库和参考翻译语料库之间的 BLEU 分数 |

如你所见，`torchtext.data` 子模块支持基于字段创建数据集对象以及加载、预处理和迭代批处理的函数。接下来，让我们看看 Torchtext 库中提供了哪些 NLP 数据集。

### 数据集 (torchtext.datasets)

Torchtext 支持从流行论文和研究中加载数据集。你可以找到用于语言建模、情感分析、文本分类、问题分类、蕴含、机器翻译、序列标注、问答和无监督学习的数据集。

表 8-18 提供了 Torchtext 中包含的数据集的全面列表。

#### 表 8-18. Torchtext 数据集

| 函数 | 描述 |
|---|---|
| **文本分类** | |
| `TextClassificationDataset(vocab, data, labels)` | 通用文本分类数据集 |
| `IMDB(root=.data, split=(train, test))` | 二元情感分析数据集，包含来自 IMDb 的 50,000 条标记为正面或负面的评论 |
| `AG_NEWS(root=.data, split=(train, test))` | 标记有四个主题的新闻文章数据集 |
| `SogouNews(root=.data, split=(train, test))` | 标记有五个主题的新闻文章数据集 |
| `DBpedia(root=.data, split=(train, test))` | 标记有 14 个类别的新闻文章数据集 |
| `YelpReviewPolarity(root=.data, split=(train, test))` | 包含 500,000 条 Yelp 评论的二元分类数据集 |
| `YelpReviewFull(root=.data, split=(train, test))` | 包含 500,000 条 Yelp 评论的细粒度（五类）分类数据集 |
| `YahooAnswers(root=.data, split=(train, test))` | 标记为 10 个不同类别的 Yahoo 答案数据集 |
| `AmazonReviewPolarity(root=.data, split=(train, test))` | 二元分类的 Amazon 评论数据集 |
| `AmazonReviewFull(root=.data, split=(train, test))` | 细粒度（五类）分类的 Amazon 评论数据集 |
| **语言建模** | |
| `LanguageModelingDataset(path, text_field, newline_eos=True, encoding=utf-8, **kwargs)` | 通用语言建模数据集类 |
| `WikiText2(root=.data, split=(train, valid, test))` | WikiText 长期依赖语言建模数据集，包含从维基百科中经过验证的“良好”和“特色”文章集中提取的超过 1 亿个标记 |
| `WikiText103(root=.data, split=(train, valid, test))` | 更大的 WikiText 数据集 |
| `PennTreebank(root=.data, split=(train, valid, test))` | 一个相对较小的数据集，最初为词性标注创建 |
| **机器翻译** | |
| `TranslationDataset(path, exts, fields, **kwargs)` | 通用翻译数据集类 |
| `IWSLT2016(root=.data, split=(train, valid, test), language_pair=(de, en), valid_set=tst2013, test_set=tst2014)` | 国际口语翻译会议 (IWSLT) 2016 TED 演讲翻译任务 |
| `IWSLT2017(root=.data, split=(train, valid, test), language_pair=(de, en))` | 国际口语翻译会议 (IWSLT) 2017 TED 演讲翻译任务 |
| **序列标注** | |
| `SequenceTaggingDataset(path, fields, encoding=utf-8, separator=t, **kwargs)` | 通用序列标注数据集类 |
| `UDPOS(root=.data, split=(train, valid, test))` | 通用依赖关系版本2词性标注数据 |
| `CoNLL2000Chunking(root=.data, split=(train, test))` | 下载并加载计算语言学习会议（CoNLL）2000分块数据集的命令 |
| **问答** | |
| `SQuAD1(root=.data, split=(train, dev))` | 创建斯坦福问答数据集（SQuAD）1.0，这是一个由众包工作者针对一组维基百科文章提出问题的阅读理解数据集 |
| `SQuAD2(root=.data, split=(train, dev))` | 创建斯坦福问答数据集（SQuAD）2.0，该数据集通过添加超过50,000个无法回答的问题扩展了1.0数据集 |

Torchtext的开发者们一直在添加新的数据集。要获取最新的列表，请访问[Torchtext数据集文档](https://pytorch.org/text/stable/datasets.html)。
