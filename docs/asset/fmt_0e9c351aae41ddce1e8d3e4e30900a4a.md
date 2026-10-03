
这将防止不必要的警告充斥控制台，让你专注于问答过程。

### 步骤 2，创建问答管道

要构建问答管道，我们使用一个在问答数据集上微调过的预训练模型。在这种情况下，我们选择一个大型 BERT 模型（`bert-large-uncased-whole-word-masking-finetuned-squad`），它专门针对此任务进行了优化。该模型旨在从提供的上下文中识别和提取答案。请注意，这是一个大型模型（> 1GB）。

```
from transformers import pipeline
model_name = "bert-large-uncased-whole-word-masking-finetuned-squad"
question_answering_model = pipeline('question-answering',
model=model_name, tokenizer=model_name)
```

此步骤创建了管道，它集成了模型和分词器来处理问答任务。

### 步骤 3，准备上下文和问题

接下来，你需要定义上下文（一段文本，答案可能在其中）和你想问的问题。在这个例子中，上下文是关于 Hugging Face 的一句话，问题是关于该公司正在创造什么。

```
# 定义上下文和问题
context = "Hugging Face is creating a tool that democratizes AI."
question = "What is Hugging Face creating?"
```

如果需要，上下文可以是更长的段落，问题也可以根据你的具体用例进行调整。

### 步骤 4，提出问题并获取答案

一旦上下文和问题准备就绪，将它们传递给问答模型。模型将分析上下文并返回问题最可能的答案。

```
# 获取答案
result = question_answering_model({'context': context, 'question':
question})
```

该模型使用先进的基于 Transformer 的技术来识别回答问题的最相关文本部分。

### 步骤 5，解释并显示结果

结果将是一个字典，包含答案和一个置信度分数，该分数表示模型对答案的确定程度。你可以提取并显示答案和置信度分数。

```
# 解释并显示结果
answer = result['answer']
confidence = result['score']
```

```
print(f"The answer is: {answer} (confidence: {confidence})")
```

例如，输出可能是：

**答案是：一个使AI民主化的工具（置信度：0.846）**

这个分数提供了模型对其答案确定性的洞察，这在判断是否需要进一步验证时很有用。

## 总结

本示例展示了如何使用Hugging Face的Transformers库，通过预训练模型执行问答任务。通过创建问答管道、提供上下文和问题，并解读结果，你可以快速从文本中提取相关信息。虽然GPT模型常用于文本生成，但像BERT这样专门为问答任务微调过的模型则更适合此任务。

这种方法可以应用于广泛的应用场景，从虚拟助手到客户支持自动化以及研究。根据你的需求，你可以从Hugging Face模型中心选择不同的预训练模型，这为各种语言和领域提供了灵活性。

## 36. 文本摘要

文本摘要允许你将冗长的文档或段落浓缩成简洁的摘要，同时保留关键信息。虽然GPT模型通过适当的微调可以执行摘要任务，但像BART这样专门为摘要任务训练的模型往往能产生更好的结果。本示例展示了如何使用Hugging Face库中的预训练模型进行文本摘要。

问题陈述：将给定的文本或文档总结成一个简洁连贯的摘要，同时保留关键信息。

步骤如下：

1. 安装所需的库

2. 创建摘要管道

3. 准备要摘要的文本

4. 生成摘要

5. 解读并显示结果

让我们详细地逐步进行。

### 步骤1，安装所需的库

首先，确保你已安装必要的库。Hugging Face Transformers库提供了对各种NLP任务（包括摘要）的预训练模型的访问。

```
! pip install transformers
```

此命令安装运行文本摘要模型所需的库。

### 步骤2，创建摘要管道

接下来，我们使用Hugging Face的`pipeline`方法设置一个摘要管道。在本例中，我们将使用`bart-large-cnn`模型，该模型专门为摘要任务进行了微调。请注意，该模型大小为1.63 GB。

```
from transformers import pipeline
# 创建摘要管道
model_name = "facebook/bart-large-cnn"
summarizer = pipeline('summarization', model=model_name, tokenizer=model_name)
```

BART模型是一个强大的基于Transformer的模型，以其文本摘要能力而闻名。它在大量数据上进行了预训练，并针对摘要任务进行了微调，使其非常适合从长文档中生成摘要。

### 步骤3，准备要摘要的文本

定义你想要摘要的文本。在本例中，我们使用一段描述Hugging Face Transformers库及其功能的段落。

```
# 定义用于摘要的文本
text_to_summarize = """
Hugging Face Transformers库是一个前沿的预训练模型、工具和资源集合，旨在促进自然语言处理（NLP）的研究和生产。植根于研究界，该库已成为机器学习领域学者和专业人士的标准。
该库提供了广泛的模型，如BERT、GPT-2、GPT-3等，支持从文本分类、情感分析、问答到机器翻译、文本摘要等多种任务。
Transformers库的独特之处在于其用户友好的设计，使新手和经验丰富的专家都能使用最先进的模型。其架构在复杂的深度学习框架之上提供了一个抽象层，确保研究人员和实践者可以专注于构建应用程序，而不会陷入实现细节的泥潭。
此外，Transformers库培养了一个充满活力和协作的社区，鼓励用户贡献和分享模型、训练脚本和其他资源。
Hugging Face模型中心是一个开放平台，托管着数千个针对特定任务和语言微调过的预训练模型，提供了一种无缝的方式来发现和加载模型，只需几行代码即可。
与PyTorch和TensorFlow等流行的深度学习框架的集成确保了该库保持灵活和可扩展。
持续的更新、社区的贡献以及对最佳实践的遵守，使该库始终处于AI领域创新的前沿。
可访问性、全面的文档、广泛的模型选择、协作机会以及持续开发的结合，使Hugging Face Transformers库成为任何在快速发展的NLP领域工作的人的重要工具。其通过使前沿模型对所有人可用从而实现AI民主化的使命，与全球用户产生共鸣，巩固了其作为现代自然语言处理首选资源的地位。
"""
```

文本可以根据任何内容进行定制，无论是文章、报告还是任何其他需要摘要的文档类型。

### 步骤4，生成摘要

定义文本后，将其传递给摘要管道以生成摘要。你可以通过设置`min_length`和`max_length`等参数来控制摘要的长度。

```
# 生成摘要
summary = summarizer(text_to_summarize, min_length=18, max_length=50)
```

在本例中，`min_length`确保摘要至少有18个标记长，而`max_length`将其限制为50个标记。这些参数有助于控制生成摘要的长度，以确保其在提供足够细节的同时保持简洁。

### 步骤5，解读并显示结果

摘要管道返回的结果将是一个包含摘要文本字典的列表。你可以如下提取并显示摘要：

```
# 提取并显示摘要文本
summary_text = summary[0]['summary_text']
print(f"The summarized text is: {summary_text}")
```

例如，输出可能是：

**摘要文本是：Hugging Face Transformers库是一个前沿的预训练模型和资源集合，旨在促进自然语言处理的研究和生产。**

这个简洁的摘要抓住了原始段落的关键点，同时去除了不必要的细节。

## 总结

文本摘要是从大量文本中提取关键信息并以简洁易读的形式呈现的强大工具。通过利用Hugging Face的Transformers库并选择合适的预训练模型，你可以将此技术应用于各种应用，例如总结新闻文章、学术论文或冗长的报告。

虽然本例中使用了BART模型，但值得探索那些专门为你的领域或语言微调过的模型，甚至在与特定用例匹配的摘要数据集上微调像GPT这样的模型。

请记住考虑`min_length`和`max_length`参数，根据你的需要控制摘要的长度。如果被摘要的文本非常短，如提供的示例所示，设置一个比输入文本更短的`max_length`可能是合理的。这可以引导模型生成更精炼的摘要。

请记住，摘要模型通常在各种文本长度的数据上进行训练，在非常短或非标准输入上的表现可能并不总是如预期。`max_length`和`min_length`参数提供了一种引导模型的方法，但它们并不能保证特定的行为。

此外，将`max_length`设置得太低可能会导致摘要过于简短或遗漏重要信息。最好尝试不同的设置，并可能进行定性评估（例如，人工审查），以找到适合你的应用和文本类型的最佳值。

## 37. 语言翻译

语言翻译通常使用像Transformers这样的序列到序列模型来完成，这些模型旨在将输入序列映射到输出序列。虽然GPT模型可以针对翻译任务进行微调，但它们并非开箱即用为此目的而优化。相反，像MarianMT这样专门为翻译训练的Transformer模型更适合此任务。

这个五步示例展示了如何使用Hugging Face的MarianMT模型，利用Hugging Face模型中心提供的预训练模型，将文本从一种语言翻译成另一种语言。

1. **安装所需的库：** 确保已安装必要的库（`sentencepiece`和`sacremoses`），并从Hugging Face导入所需的模块。

## 第一步，安装所需库并导入依赖

在运行翻译脚本之前，请确保已安装必要的库。在使用MarianMT等模型时，`sentencepiece`和`sacremoses`通常都是预处理和分词任务所必需的。

```
! pip install sentencepiece sacremoses
```

然后从Hugging Face导入所需的模块。这些导入对于加载分词器、模型以及处理文本至关重要。

```
from transformers import MarianMTModel, MarianTokenizer
```

## 第二步，选择源语言和目标语言

接下来，定义翻译任务的源语言和目标语言。例如，如果你要将英语翻译成德语，模型名称将遵循`Helsinki-NLP/opus-mt-en-de`的格式，这指的是一个专门在这些语言之间进行翻译的预训练MarianMT模型。该模型大小约为300M。

```
src_lang = 'en'
tgt_lang = 'de'
model_name = f'Helsinki-NLP/opus-mt-{src_lang}-{tgt_lang}'
```

## 第三步，加载分词器和模型

从Hugging Face的模型中心加载MarianMT分词器和模型。分词器会将输入文本转换为模型可以处理的标记（tokens），而模型将生成翻译后的输出。

```
tokenizer = MarianTokenizer.from_pretrained(model_name)
model = MarianMTModel.from_pretrained(model_name)
```

## 第四步，准备待翻译文本

定义你想要翻译的文本。在本例中，我们将使用句子：*Hugging Face正在让AI民主化。*

```
text_to_translate = "Hugging Face is democratizing AI."
```

## 第五步，对文本进行分词和翻译

使用MarianMT分词器对输入文本进行分词，然后将分词后的输入传递给MarianMT模型以生成翻译后的文本。`generate`方法用于生成输出，然后将其解码回可读文本：

```
inputs = tokenizer(
    [text_to_translate],
    return_tensors='pt',
    truncation=True,
    padding='max_length'
)
translated = model.generate(**inputs, max_new_tokens=50)
translated_text = [tokenizer.decode(t, skip_special_tokens=True) for t in translated]
print(f"Translated text: {translated_text[0]}")
```

运行上述代码的输出可能是：

**Translated text: Hugging Face ist Demokratisierung der KI.**

## 总结

本指南提供了一种利用Transformer模型进行语言翻译任务的简单方法。通过从Hugging Face模型中心选择合适的预训练模型，你可以在不同语言之间进行翻译，而无需从头训练模型。

同样，虽然GPT-4理论上可以进行微调以用于翻译，但像MarianMT这样专门为翻译任务训练的开箱即用模型可能更有效、更高效。Hugging Face模型中心提供了针对不同语言对的广泛预训练翻译模型选择，本指南可以轻松地根据你的具体需求进行调整。在使用Transformer模型进行翻译等任务时，需要非常仔细地处理分词，以确保模型能够理解输入数据。`SentencePiece`和`sacremoses`都为此提供了至关重要的工具，具体讨论如下：

- `SentencePiece`可能在预处理中使用，以确保训练和推理期间分词的一致性，并处理具有复杂词结构的语言。

- `Sacremoses`提供了处理不同语言书写系统复杂性的实用工具，确保文本处于模型可以处理的形式。

在使用Hugging Face Transformers等库中的特定模型时，这些工具可能在底层处理这些预处理任务，确保文本的分词和其他转换与模型训练时所做的一致。

在使用Transformer模型时，安装这些库是很常见的。在调用高级函数（如Hugging Face提供的函数）时，它们的功能可能会被直接或间接调用。

## 结论

在本章中，我们探讨了Hugging Face和OpenAI之间错综复杂的关系，阐明了塑造这两个关键AI实体如何影响自然语言处理领域的动态。我们更深入地了解了Hugging Face生态系统，包括其愿景、资源，以及它如何补充GPT模型以推动NLP解决方案的进步。通过实际指南和动手练习，我们提升了在数据预处理、模型微调以及利用Hugging Face模型中心预训练模型方面的技能。

展望未来，我们在本章中获得的知识使我们能够处理更高级的主题，例如GPT与向量数据库的交互，这将在下一章中介绍，届时我们将探讨如何将GPT模型与这些数据库集成，以构建用于数据存储、检索和分析的强大应用程序。本章奠定的基础将作为我们前进过程中遇到的更复杂应用和解决方案的垫脚石。

## 要点回顾

- **Hugging Face基础**：关于Hugging Face库的基础知识、其重要性及其广泛功能。Hugging Face充当了像GPT这样的尖端语言模型与开发者之间的桥梁，将复杂的任务简化为可操作和可重用的组件。

- **Hugging Face与OpenAI**：深入探讨Hugging Face与OpenAI之间的合作与共同愿景，这一伙伴关系加速了进步，并使AI更易于为世界所用。

- **实践应用指南**：一本动手指南，提供从简单文本生成到更复杂的任务（如情感分析、文本摘要和语言翻译）的各种实用技术。这些指南为你提供了在现实场景中利用GPT模型的可操作见解。

## 练习

1. **高级微调**：使用Hugging Face库，尝试在你选择的特定数据集上微调一个模型。比较微调前后的性能。

2. **多模态任务**：使用Hugging Face的模型中心探索超越文本的模型，如图像描述或音频处理。

3. **自定义训练循环**：虽然`Trainer`类提供了很多便利，但尝试创建自定义训练循环以获得更多对训练过程的控制。

## 延伸阅读

- 对于有兴趣深入了解Hugging Face生态系统的人，官方文档（[https://huggingface.co/docs](https://huggingface.co/docs)）是一个信息宝库。

- 更深入地探索OpenAI的研究论文和出版物，可以更深入地了解GPT等模型的内部工作原理。

- 有关于简单文本生成的示例，请参见第2章，你好NLP工具箱。

## 加入本书的Discord空间

加入本书的Discord工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[https://discord.bpbonline.com](https://discord.bpbonline.com)

![](img/056cfd40d338ab2d7367a8ae8e2388fc_249_0.png)

# 第七章

## 向量数据库

## 引言

欢迎来到《Python GPT Cookbook》的第七章，本章致力于探索向量数据库。向量数据库在优化GPT驱动的解决方案方面至关重要，尤其是在需要相似性搜索或信息检索任务的场景中。GPT模型的强大之处在于其处理海量文本数据、生成高质量嵌入和文本向量表示的能力。这些嵌入是执行众多自然语言处理任务的关键，例如文本分类、情感分析和问答。与前一章类似，本章从基础理解开始，逐步过渡到实用指南，作为有效使用向量数据库的实践手册。

## 结构

本章涵盖以下主题：

- 向量数据库的基本概念

- 工具和技术的探索

- 指南

    38. 安装Annoy

    39. 生成书籍描述的嵌入

## 目标
