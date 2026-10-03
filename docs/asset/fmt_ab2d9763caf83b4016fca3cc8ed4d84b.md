
## ROUGE 指标

2. `ROUGE-2`：这衡量系统生成的摘要与参考摘要之间二元组（两个词的序列）的重叠。同样提供了此指标的 F1、精确率和召回率分数。

3. `ROUGE-L`（或 `ROUGE-Lsum`）：此指标基于系统生成的摘要与参考摘要之间的最长公共子序列（LCS）。LCS 是两个摘要共享的最长词序列（不一定连续，但顺序相同）。提供了此指标的 F1、精确率和召回率分数。

### 输出数字含义

以下是每个输出数字含义的分解：

1. `F1 分数`：F1 分数是精确率和召回率的调和平均值。它提供了一个单一指标，在一个数字中平衡了精确率和召回率的关注点。F1 分数越高越好。

2. `精确率`：精确率是正确正向结果数量除以模型返回的所有正向结果数量的度量。

3. `召回率`：召回率是正确正向结果数量除以所有相关样本数量的度量。

输出显示，在每个指标上，T5-Small 模型都优于 GPT-2 模型。这意味着，根据这些指标和特定的测试集，T5-Small 在生成与参考摘要相似的摘要方面表现更好。

请记住，这些指标并非模型性能的绝对衡量标准。它们只是比较模型的一种方式，"最佳"模型可能取决于手头的具体任务和要求。例如，在某些情况下，你可能更关心精确率（你只想要非常准确的摘要，即使错过一些信息），而在其他情况下，你可能更关心召回率（你想要所有信息，即使其中一些不太准确）。

![](img/Figure-10.25.jpg)

**图 10.25：** 摘要生成的输出分数

## 在 Colab 上使用量化技术进行微调

本实现专注于微调 `NousResearch/Llama-2-7b-chat-hf` 模型，该模型属于 Meta 的 Llama 2 大语言模型家族。Llama 2 模型参数量从 70 亿到 700 亿不等，针对对话导向的应用进行了优化。微调后的变体 `NousResearch/Llama-2-7b-chat-hf` 专为聊天应用量身定制，而预训练的 Llama 2 模型则适用于各种自然语言生成任务。

Llama-2-Chat 模型在基准评估中表现出色，在人类评估中与 ChatGPT 和 PaLM 等专有模型相媲美，尤其是在有用性和安全性方面。

该脚本首先安装必要的软件包，如 PyTorch 和 Hugging Face 的 Transformers，以及其他机器学习库。它重点在于加载数据集、初始化分词器和模型，并使用自定义例程和配置训练模型。遵循了梯度累积和学习率调度等最佳实践，并具备健壮的错误处理和日志记录功能，便于调试和监控。

训练完成后，该脚本为模型推理做准备，展示从提示生成文本的过程，并保存训练好的模型以供将来使用。它还集成了 TensorBoard 来可视化训练进度，提供对模型性能的洞察。

总之，该脚本提供了一种全面的微调大语言模型的方法，强调效率、模块化和可访问性，同时结合了先进的技术和最佳实践，以实现有效的训练和文本生成。

### 前提条件

1. 登录 Google Colab 并将运行时选择为 T4 GPU。

![](img/Figure-10.26.jpg)

**图 10.26：** Google Colab 运行时设置

## 实现详解

环境设置完成后，让我们开始实现。此实现的代码可从 [`github.com/ava-orange-education/Hands-On-Large-Language-Models-for-Enterprise/blob/main/chapter10/Quantization_Training_of_LLM.ipynb`](https://github.com/ava-orange-education/Hands-On-Large-Language-Models-for-Enterprise/blob/main/chapter10/Quantization_Training_of_LLM.ipynb) 获取

### 步骤 1：安装

该脚本首先使用 pip 安装必要的 Python 包，包括 PyTorch、Hugging Face Transformers 以及其他用于机器学习和优化的库。

```python
### # -*- coding: utf-8 -*-

"""Fine-tune Custom Large Language Model in Google Colab

Updated for best practices, modularity, and readability. Last update: 25 Sep 2023
"""

### Install required packages
!pip install -q torch torchvision torchaudio
!pip install -q accelerate peft bitsandbytes transformers trl xformers peft datasets pyngrok
!pip install -q optuna # For hyperparameter tuning
```

### 步骤 2：初始化

代码接着开始导入用于各种功能的核心库和模块。以下是导入的库及其用途的摘要：

- `os`：用于执行与操作系统相关的功能。
- `torch`：用于使用 PyTorch 的主要库，PyTorch 是一个流行的深度学习框架。
- `warnings`：用于抑制脚本执行期间可能生成的警告消息。
- `logging`：使脚本能够记录错误消息，提供执行期间发生的任何问题的记录。
- `optuna`：一个专门用于超参数调优的库，可用于优化模型参数。
- `datasets`：该库便于加载数据集，使处理各种数据源更加容易。
- `transformers`：一个专门设计用于处理预训练模型的库，包括为特定任务微调它们。
- `pipeline`：transformers 库中的一个模块，简化了文本生成任务。
- `tqdm`：一个用于创建进度条的基本库，增强了用户对长时间运行任务进度的可见性。

此外，代码还导入了训练和微调模型所需的特定模块，例如来自 `trl` 库的 `SFTTrainer` 和来自 peft 库的 `LoraConfig` 和 `get_peft_model`。这些模块分别在实现 TRL（文本响应学习）和 PEFT（微调中的规划与探索）方法中起着关键作用。

代码还配置了日志记录，将错误消息捕获到名为 `training_errors.log` 的日志文件中，这有助于在脚本执行期间进行故障排除。

此外，它还启用了 cuDNN 基准测试，这是 CUDA 深度神经网络库的一个特性，用于优化深度学习模型在 NVIDIA GPU 上的性能。

最后，代码采取措施抑制其执行期间可能生成的任何警告消息，以确保更流畅的体验。

```python
### Import libraries
import os
import torch
import warnings
import logging
import optuna # For hyperparameter tuning
from datasets import load_dataset
from transformers import (
    AutoModelForCausalLM,
    AutoTokenizer,
    BitsAndBytesConfig,
    TrainingArguments,
)
…
```

### 步骤 3：加载数据

函数 `load_training_dataset(dataset_name, split="train")` 接受两个参数。`dataset_name (str)`：要加载的数据集的名称。`split (str):` 要加载的数据集内的分割名称。默认值为 `"train"`。它使用 datasets 库中的 `load_dataset` 函数，并将 `dataset_name` 和 `split` 参数传递给 `load_dataset` 函数。此外，它还指定了一个值为 `CACHE_DIR` 的 `cache_dir` 参数。然后，该函数返回加载的数据集分割。

```python
### Function to load dataset
def load_training_dataset(dataset_name, split="train"):
    """
    Load and return a training dataset split.
    Args:
        dataset_name (str): Name of the dataset.
        split (str): Split name (e.g., "train").
    Returns:
        Dataset: The loaded dataset split.
    """
    return load_dataset(dataset_name, split=split, cache_dir=CACHE_DIR)
```

### 步骤 4：初始化分词器

此函数 `initialize_tokenizer` 为指定的语言模型创建并配置一个分词器。它接受 `model_name` 作为输入，初始化分词器，设置特定的分词器属性，将其保存到目录，然后返回初始化的分词器。

```python
### Function to initialize tokenizer
def initialize_tokenizer(model_name):
    """
    Initialize and return a tokenizer for a given model.
    Args:
        model_name (str): Name of the model.
    Returns:
        AutoTokenizer: The initialized tokenizer.
    """
    …
```

### 步骤 5：初始化模型

`initialize_model` 函数为微调准备并提供一个模型。它接受预训练模型的名称、量化配置和设备映射等输入。它初始化模型，配置量化，为训练分配设备，并返回初始化的模型。此函数简化了为微调设置模型的过程，同时允许在模型选择、量化和设备映射方面进行自定义。

```python
### Function to initialize model
def initialize_model(model_name, bnb_config, device_map={"": 0}):
    """
    Initialize and return a model for fine-tuning.
    Args:
        model_name (str): Name of the model.
        bnb_config (BitsAndBytesConfig): Configuration for quantization.
        device_map (dict): Mapping of devices for multi-GPU training.
    Returns:
        AutoModelForCausalLM: The initialized model.
    """
    …
```

### 步骤 6：量化过程

`shrink_model` 函数通过应用两种技术——梯度检查点和 LoRA（无损校正激活）压缩——来减少给定神经网络模型的内存占用。它接收输入模型，启用梯度检查点以减少训练期间的内存使用，使用特定参数（缩减因子、alpha 参数、目标模块、丢弃率、偏置处理和任务类型）配置 LoRA 压缩，并将 LoRA 压缩应用于模型。输出是经过缩减、内存占用更小的模型，使其在训练和推理中更具内存效率。

```python
def shrink_model(model):
    """
    使用梯度检查点和 LoRA（无损校正激活）压缩来缩减给定的神经网络模型。
    Args:
        model (nn.Module): 要缩减的模型。
    Returns:
        nn.Module: 内存占用减少的缩减后模型。
    """
    ...
```

### 步骤 7：打印工具

`print_trainable_parameters` 函数分析给定的神经网络模型。它以模型作为输入，并执行以下功能：通过遍历所有命名参数，计算模型中可训练参数的数量和总参数数量。然后，它计算可训练参数相对于总参数的百分比。最后，它打印结果，包括可训练参数数量、总参数数量和可训练百分比。

```python
### 打印可训练参数的函数
def print_trainable_parameters(model):
    """
    打印模型中可训练参数的数量。
    Args:
        model (nn.Module): 要分析的模型。
    """
    ...
```

### 步骤 8：训练

`train_model` 函数使用指定的训练数据和设置来训练语言模型。它接收要训练的模型、训练数据集、文本分词器和训练配置作为输入。该函数使用这些输入初始化一个训练器，并训练模型指定的轮数，同时显示进度条。如果在训练过程中发生错误，它会处理并记录错误，同时清除 GPU 缓存。该函数返回训练器对象，封装了语言模型的训练过程。

```python
### 训练模型的函数
def train_model(model, dataset, tokenizer, training_arguments):
    """
    使用指定的数据集和训练参数训练语言模型。
    Args:
        model (AutoModelForCausalLM): 要训练的模型。
        dataset (Dataset): 训练数据集。
        tokenizer (AutoTokenizer): 用于文本编码的分词器。
        training_arguments (TrainingArguments): 训练配置。
    """
    ...
```

### 步骤 9：推理

`prepare_for_inference` 函数负责配置训练好的语言模型以进行文本生成并演示其功能。它接收三个输入：模型训练器（`trainer`）、训练好的语言模型（`model`）和文本分词器（`tokenizer`）。

首先，它将训练好的模型保存到指定目录。然后，它从该目录加载无损校正激活（LoRA）压缩的配置，并使用此配置为推理准备模型。最后，该函数使用配置好的模型和分词器，根据给定的提示生成文本并打印生成的文本。

我们以以下格式提供输入：`"f"<s>[INST] {text} [/INST]""`，因为数据集是一个指令数据集，格式如下：

```
<s>[INST] How to own a plane in the United States? [/INST] To own a plane in the United States, you will need to follow these general steps: 1\. Obtain a pilot’s license: Before you can legally fly your own plane, you will need to obtain a pilot’s license. This involves completing flight training and passing both a written and…
```

```python
### 为推理做准备的函数
def prepare_for_inference(trainer, model, tokenizer):
    """
    为模型推理做准备并演示文本生成。
    Args:
        trainer (SFTTrainer): 模型训练器。
        model (AutoModelForCausalLM): 训练好的模型。
        tokenizer (AutoTokenizer): 用于文本编码的分词器。
    """
    ...
```

### 步骤 10：流程

此主代码段首先加载名为 "`mlabonne/guanaco-llama2-1k`" 的数据集。接下来，它为标识符为 "`NousResearch/Llama-2-7b-chat-hf`" 的语言模型初始化一个文本分词器。它还设置了具有特定量化配置的模型，并启用梯度检查点以减少内存使用。

然后，模型使用量化技术进一步缩减。之后，代码打印模型中可训练参数的数量。配置训练参数，例如训练轮数和批处理大小。

使用指定的数据集、分词器和训练参数训练模型。训练完成后，代码通过保存模型并加载无损校正激活（LoRA）压缩配置来为推理做准备。

该脚本使用训练和配置好的模型，根据给定的提示生成文本。如果在此过程中发生任何错误，该脚本会处理异常、记录错误消息并清除 GPU 缓存。

```python
### 主代码
if __name__ == "__main__":
    try:
        # 加载数据集
        dataset = load_training_dataset(dataset_name="mlabonne/guanaco-llama2-1k")
        # 初始化分词器
        tokenizer = initialize_tokenizer(model_name="NousResearch/Llama-2-7b-chat-hf")
        ...
```

### 资源消耗

从下图可以看出，微调过程在分配的 15 GB 免费层级中最多使用了 5.5 GB GPU 内存。

![资源利用情况](img/Figure-10.27.jpg)

**图 10.27：** 资源利用情况

### 输出

输出包含关于模型中可训练参数数量、特定步骤的训练损失以及推理期间生成的文本的关键观察和信息。

1. **可训练参数**：模型总共有 3,508,434,944 个参数，其中 8,022,016 个是可训练参数，仅占总参数的 0.23%。
