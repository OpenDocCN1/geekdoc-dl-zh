
```
from transformers import AutoTokenizer, AutoModelForTokenClassification
from transformers import pipeline
from pprint import pprint 
```

我们将在以下代码中加载`tokenizer`和`model`。使用`from_pretrained`方法，并将模型名称传递给`AutoTokenizer`和`AutoModelForTokenClassification`。你将在第 3 章中了解更多关于分词的内容。

```python
#%% model and tokenizer
tokenizer = AutoTokenizer.from_pretrained("dslim/bert-base-NER")
model = AutoModelForTokenClassification.from_pretrained("dslim/bert-base-NER") 
```

现在，你可以设置`pipeline`，并在实例化对象`nlp`时传递`task`、`model`和`tokenizer`，如下所示：

```python
#%% pipeline
nlp = pipeline(task="ner", model=model, tokenizer=tokenizer) 
```

太好了！你已经创建了运行模型所需的所有对象。让我们处理一个句子，并尝试检测其中的不同实体，如代码清单 2.7 所示。

```python
example = "My name is Bert and I live in Hamburg"

ner_results = nlp(example)
pprint(ner_results)

[{'end': 15, 
  'entity': 'B-PER', 
  'index': 4, 
  'score': 0.9952625, 
  'start': 11, 
  'word': 'Bert'}, 
{'end': 34, 
 'entity': 'B-LOC', 
 'index': 9, 
 'score': 0.9977075, 
 'start': 27, 
 'word': 'Hamburg'}] 
```

**代码清单 2.7** 命名实体识别：推理（来源：`02_PreTrainedNetworks\60_ner.py`）

该模型成功地将名字“Bert”检测为人名（`B-PER`），并将他居住的城市检测为地点（`B-LOC`）。你可以在模型卡片中找到不同实体名称的描述。

一类流行的预训练模型涉及根据文本提示创建图像。围绕文本到图像模型和提供商的整个生态系统已经发展起来。在下一节中，你将学习如何在本地使用此类模型。

## 2.8 编码：文本到图像

你可以从各种文本到图像模型中进行选择，但请记住这些模型相当耗费资源。如果你没有好的 GPU，我们建议使用一个相当小的文本到图像模型。因此，我们推荐使用`amused/amused-256`，可在[`huggingface.co/amused/amused-256`](https://huggingface.co/amused/amused-256)获取。

以下代码创建一个 256 × 256 像素的图像。在 CPU 上运行时，创建过程花了半小时。该模型创建了一张狗的图像，并将该图像存储在当前工作文件夹中。代码清单 2.8 显示了使用此文本到图像模型所需的代码。图 2.6 显示了结果。

```python
import torch
from diffusers import AmusedPipeline
#%%
pipe = AmusedPipeline.from_pretrained(
    "amused/amused-256", variant="fp16", torch_dtype=torch.float16
)
pipe.vqvae.to(torch.float32)  # vqvae is producing nans in fp16
#%%
# pipe = pipe.to("cuda")

prompt = "dog"
image = pipe(prompt, generator=torch.Generator().manual_seed(8)).images[0]
image.save('text2image_256.png') 
```

**代码清单 2.8** 文本到图像代码（来源：`02_PreTrainedNetworks\30_text_to_image.py`）

![文本到图像模型的示例输出](img/img-f2.6.html)

**图 2.6** 文本到图像模型的示例输出

请注意，我们使用了一个名为`diffusers`的新包，它是围绕稳定扩散模型构建的。这个模型家族可以根据文本提示创建图像。`pipe`接收用户`prompt`并返回一张图像，我们使用`image.save`将其保存，如图 2.6 所示。大部分代码直接取自模型卡片，因为开发者通过向我们展示如何使用他们的成果，让我们的生活更轻松。

诚然，输出的图像不是最好的，算法在正确处理右眼方面有些困难。但除此之外，它看起来相当像一只狗。

现在，又到了你大展身手、进行实践的时候了。你将在下一个练习中创作一些音乐。

## 2.9 练习：文本到音频

生成像人声或音乐这样的音频相当令人印象深刻。通过一段音乐的文字描述，你可以轻松地创建它。你可以依赖在线服务，如[`suno.com/`](https://suno.com/)，但在本节中，我们希望在我们的系统上本地运行一个模型。

### 2.9.1 任务

在这个练习中，找到并选择一个模型来创建音乐曲目，然后在本地运行该模型。如果你没有强大的 GPU，我们建议搜索名称中带有“small”的模型。在查看我们的解决方案之前，请尝试独立解决这个问题。

### 2.9.2 解决方案

对于我们的解决方案，我们将使用 Facebook 的一个名为`facebook/musicgen-small`的模型（[`huggingface.co/facebook/musicgen-small`](https://huggingface.co/facebook/musicgen-small)）。

你可以在`02_PreTrainedNetworks\40_text_to_audio.py`找到代码。它反映了模型卡片的描述。在这种情况下，你将创建一个`pipeline`实例。通过基于文本提示运行此实例，你将获得一些音乐，最后需要使用`scipy`将其转换为 WAV 文件。代码清单 2.9 显示了基于文本到音频模型创建音乐的代码。

```python
#%% packages
from transformers import pipeline
import scipy

#%% model selection
task = "text-to-audio"
model = "facebook/musicgen-small"

# %%
synthesiser = pipeline(task, model)

music = synthesiser("lo-fi music with a soothing melody", forward_params={"do_sample": True})

scipy.io.wavfile.write("musicgen_out.wav", rate=music["sampling_rate"], data=music["audio"]) 
```

**代码清单 2.9** 文本到音频源代码（来源：`02_PreTrainedNetworks\40_text_to_audio.py`）

这个任务遵循了已知的`pipeline`结合`task`和`model`的模式。剩下的部分是用描述音乐的`prompt`调用`synthesizer`对象，然后用`scipy`将音乐保存为 WAV 文件。

结果，你会在工作文件夹中找到 WAV 文件。听听它，但我们必须说，我们认为效果不错。但你需要有耐心：创建音乐可能需要几分钟。

我们已经接近本章的尾声，你现在具备了在顶石项目中处理更大任务的知识。

## 2.10 顶石项目：客户反馈分析

在这个顶石项目中，你将使用多个不同的预训练模型独立完成一项任务。

创建一个系统，分析以产品评论形式呈现的客户反馈。该系统应理解客户的情绪，并将反馈分类为不同的类别，如“缺陷”、“配送”或“界面”。

考虑到客户评论可能是多语言的。输出应该是一个字典，包含反馈及其相应的情绪和类别。你可以在`02_PreTrainedNetworks\90_capstone_start.py`找到起始代码。

你的任务如下：

*   导入必要的包
*   搜索一个返回多语言星级评分的情绪分析模型
*   实现情绪分析模型
*   搜索一个零样本分类模型
*   实现情绪分析模型
*   将逻辑封装在一个函数中
*   使用给定的`feedback`对象测试该函数
*   结果应该是一个字典，包含每条反馈、其情感以及它最可能属于的类别。

图 2.7 展示了代码的工作流程。输入将被传递给两个不同的模型，输出将与反馈结合。在实际场景中，可能会触发后续的管道。在右侧，你可以看到一些示例输入和输出文本。

![Capstone Project Workflow](img/img-f2.7.html)

**图 2.7** Capstone Project 工作流程

起始脚本如清单 2.11 所示。你可以在 `02_PreTrainedNetworks\90_capstone_start.py` 下找到它。用你自己的代码填补空白。祝你好运，玩得开心！

```python
#%% packages
# TODO: import the necessary packages

#%% data
feedback = [
    "I recently bought the EcoSmart Kettle, and while I love its design, the heating element broke after just two weeks. Customer service was friendly, but I had to wait over a week for a response. It's frustrating, especially given the high price I paid.",
    "Die Lieferung war super schnell, und die Verpackung war großartig! Die Galaxy Wireless Headphones kamen in perfektem Zustand an. Ich benutze sie jetzt seit einer Woche, und die Klangqualität ist erstaunlich. Vielen Dank für ein tolles Einkaufserlebnis!",
    "Je ne suis pas satisfait de la dernière mise à jour de l'application EasyHome. L'interface est devenue encombrée et le chargement des pages prend plus de temps. J'utilise cette application quotidiennement et cela affecte ma productivité. J'espère que ces problèmes seront bientôt résolus."
]

# %% function
# TODO: define the function process_feedback

#%% Test
# TODO: test the function process_feedback 
```

**清单 2.10** Capstone Project 起始脚本（来源：`02_PreTrainedNetworks\90_capstone_start.py`）

它运行得怎么样？你能为这些任务找到模型吗？实现起来困难吗？

作为对比，让我们看看我们的解决方案，它也可以在 `02_PreTrainedNetworks\91_capstone_end.py` 中找到。

对于零样本模型，我们选择了 `facebook/bart-large-mnli`，对于情感分析，选择了 `nlptown/bert-base-multilingual-uncased-sentiment`，如清单 2.11 所示。选择另一个模型也完全没问题！
