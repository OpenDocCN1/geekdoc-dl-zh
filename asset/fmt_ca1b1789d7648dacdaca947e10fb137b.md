
# 完成实验后的清理

完成实验后，你可以返回仪表板进行清理。在左侧面板选择 `Fine-tuning`，在右侧选择 `STATUS`，然后点击 `Delete Model`。这将在不再需要时移除模型。

![](img/Figure-10.16.jpg)

**图 10.16：** 模型清理

## 在 Kaggle GPU 上微调 T5 模型以进行 IMDB 评论文本分类

在本实现中，我们将微调 T5 模型，包括不使用 DeepSpeed 和使用 DeepSpeed 的情况。我们还将通过与不同版本的 T5 进行比较来介绍评估指标。

本实现的代码可从 [`github.com/ava-orange-education/Hands-On-Large-Language-Models-for-Enterprise/blob/main/chapter10/t5-finetuning-with-deepspeed.ipynb`](https://github.com/ava-orange-education/Hands-On-Large-Language-Models-for-Enterprise/blob/main/chapter10/t5-finetuning-with-deepspeed.ipynb) 获取。

DeepSpeed 是一个为 PyTorch 设计的创新性开源深度学习优化库。其主要目标是大幅减少计算和内存需求，从而能够在现有硬件上训练大型分布式模型。一个突出特点是零冗余优化器（ZeRO），它支持超过 1 万亿参数的训练。它支持从单 GPU 到多 GPU 和多节点设置的各种训练场景，具有混合精度训练和强大的自定义模型并行性。

DeepSpeed 由微软开发，它简化了分布式训练的复杂性，同时最大化效率。它通过涵盖计算、通信、内存和 I/O 的效率优化，实现了卓越的性能和快速的模型收敛。关键技术包括 ZeRO、3D 并行、混合精度训练以及通信与计算的重叠。这提升了深度学习模型的性能，使研究人员能够用更少的资源训练更大的模型。

DeepSpeed 与 PyTorch 模型无缝集成，并支持模型并行性，可适应 CNN、RNN 和 Transformer 等多种模型类型。它已成功优化了 BERT 和 GPT-2 等模型，甚至能够在单个 GPU 上训练超过 130 亿参数的模型。其多功能性涵盖自然语言处理、计算机视觉、语音识别等多个领域。

将 DeepSpeed 集成到 PyTorch 代码中只需极少的调整，使其易于研究人员和实践者用于高效的深度学习模型训练。

总之，DeepSpeed 的优化套件和特性与使用 PyTorch 开发的各种规模和类型的深度学习模型具有广泛的兼容性。它是一个强大的工具，可以加速和扩展几乎任何模型的训练过程。

### 先决条件

Kaggle 是数据科学和人工智能领域著名的在线平台和社区。成立于 2010 年，现为谷歌子公司，总部位于旧金山。Kaggle 以其庞大的数据集中心和基于 Web 的数据科学环境而闻名，用于协作创建模型。它举办由主要公司赞助的比赛，并提供丰厚的奖金。

登录 [`www.kaggle.com/account/login`](https://www.kaggle.com/account/login)，点击左侧面板的 `+` 图标并选择新建笔记本。

![](img/Figure-10.17.jpg)

**图 10.17：** Kaggle 笔记本

在右侧面板的 `Notebook Options` 下，打开 `internal`。这将启用为内核选择加速器，即 GPU。在本练习中选择 `GPU 100`。

![](img/Figure-10.18.jpg)

**图 10.18：** 启用 GPU

也可以通过选择文件下的 `upload notebook` 选项来上传练习笔记本。

![](img/Figure-10.19.jpg)

**图 10.19：** 上传笔记本

### 实现演练

好了。基础已就绪。让我们开始编码！

#### 步骤 1：初始化：日志设置

代码首先设置日志以捕获事件和错误。这对于调试和监控至关重要。日志级别设置为 `INFO`，这意味着它将捕获所有重要事件并将其显示在控制台上。这是使用 Python 的内置日志库完成的。

```python
import os
import logging
import pandas as pd
import transformers as tr
from datasets import load_dataset
import sys

### Initialize logging
logging.basicConfig(level=logging.INFO)

### Create a stream handler and set it to display log messages on the console
console_handler = logging.StreamHandler(sys.stdout)
logging.getLogger().addHandler(console_handler)
```

#### 步骤 2：环境设置

`setup_environment()` 函数负责准备计算环境。它更新系统的包列表，修复任何损坏的依赖项，并安装必要的库。这确保了运行机器学习模型的所有先决条件都得到满足。如果任何步骤失败，将记录错误消息。

```python
def setup_environment():
    """
    Sets up the environment by installing necessary packages and libraries.
    """
    ...
```

#### 步骤 3：数据加载和分词

此函数的目标是加载并分词 IMDB 数据集，使其为后续处理做好准备。它接受一个输入，即预训练模型的名称（`model_checkpoint`），其输出是分词后的数据集。为实现此目标，该函数利用了 `datasets` 库中的 `load_dataset` 函数来加载 IMDB 数据集。它还初始化了一个与指定预训练模型相匹配的分词器。函数内部定义了一个名为 `to_tokens()` 的嵌套函数，负责对数据集中的各个数据点进行实际的分词操作。最终，函数返回完全分词后的数据集，确保其为后续操作做好了准备。

```python
def load_and_tokenize_data(model_checkpoint):
    """
    加载并分词 IMDB 数据集。

    参数:
    model_checkpoint (str): 模型检查点名称。

    返回:
    tokenized_dataset: 分词后的数据集。
    """
    ...
```

#### 步骤 4：模型训练

此函数的主要目的是使用分词后的 IMDB 数据集对语言模型进行微调。它接受三个输入：模型检查点（`model_checkpoint`）、分词后的数据集，以及用于存储微调模型的 `local_training_root` 目录。该函数不返回任何输出，但它会将微调后的模型保存在指定目录中。

为实现此目标，该函数首先配置各种训练参数，如训练轮数、批大小和优化器类型。然后，它初始化模型和用于训练过程的 `Trainer` 对象。模型使用提供的分词数据集进行训练。训练完成后，微调后的模型被保存在指定目录中，使其为后续使用做好了准备。

```python
def train_model(model_checkpoint, tokenized_dataset, local_training_root):
    """
    在分词后的数据集上训练模型。

    参数:
    model_checkpoint (str): 模型检查点名称。
    tokenized_dataset: 分词后的数据集。
    local_training_root (str): 用于训练的本地目录。
    """
```

#### 步骤 5：进行预测

此函数的目的是利用微调后的模型对给定数据集（在此例中是作为输入提供的评论列表）生成预测。虽然该函数不产生任何正式输出，但其主要功能在于以结构化的 `DataFrame` 格式显示结果。这种展示包括原始评论和模型预测的标签。为实现此目标，该函数首先加载预训练和微调后的模型，然后对输入的评论列表进行分词，为模型处理做好准备。随后，它使用模型的 `generate` 方法基于分词后的评论进行预测。这些预测随后被解码为人类可读的格式。最后，该函数将评论及其对应的预测标签编译成一个 `DataFrame`，使用户能够方便地查看和分析结果。

```python
def predict_and_display(reviews, model_checkpoint):
    """
    对样本评论进行预测并显示结果。

    参数:
    model_checkpoint (str): 模型检查点名称。
    reviews (list): 用于预测的评论列表。
    """
    ...
```

#### 步骤 6：主执行块

`if __name__ == "__main__":` 代码块是驱动代码，它按顺序调用所有这些函数。它设置一些常量，然后继续设置环境、加载和分词数据、训练模型，最后对样本评论进行预测。

通过将代码分解为这些模块化函数，它变得更容易理解、调试和扩展。每个函数都有单一的职责，使代码符合整洁代码原则。

```python
if __name__ == "__main__":
    # 定义常量
    local_training_root = "/kaggle/temp/"
    model_checkpoint = "t5-small"
    ...
```

#### 输出

以下输出显示了模型训练过程中不同步骤或迭代的训练损失。让我们分解一下这个输出的含义：

1. **步骤**：此列代表训练步骤或迭代次数。一个训练步骤是完整遍历整个训练数据集一次。这些步骤用于更新模型的参数（权重和偏置）以提高其性能。

2. **训练损失**：此列代表每一步训练损失函数的值。训练损失是衡量模型在训练数据上表现如何的一个指标。它量化了模型预测与训练数据集中实际目标值之间的差异。训练期间的目标是最小化此损失，因为较低的损失表示模型预测与真实值之间具有更好的一致性。

   - 在第 500 步，训练损失为 `0.614800`。这意味着经过 500 次训练迭代后，模型的性能（由损失函数衡量）仍然相对较高。
   - 在第 1000 步，训练损失降至 `0.137100`。这表明模型有了显著改进，其预测变得更接近实际的训练数据。
   - 在第 1500 步，训练损失进一步降至 `0.127100`。这表明模型的性能持续改进，尽管改进速度可能正在放缓。

总的来说，在训练过程中，你希望看到训练损失随时间推移而降低，因为这表明模型正在学习并变得擅长其任务。然而，监控其他指标（如验证损失或在单独数据集上的准确率）非常重要，以确保模型没有过拟合训练数据，并且其性能能够很好地泛化到未见过的数据。

![训练进度](img/Figure-10.20.jpg)

**图 10.20：** 训练进度

以下输出显示了我们收到的预测结果，这些结果被捕获在评论的分类列中。

![输出推断](img/Figure-10.21.jpg)

**图 10.21：** 输出推断

现在让我们看看如何将 DeepSpeed 优化应用于相同的实现。大部分代码保持不变，除了 DeepSpeed 的配置以及将其插入 `Trainer`。

#### DeepSpeed 的环境准备

此设置是必需的，因为即使只使用一个进程，DeepSpeed 也使用分布式训练。这意味着模型训练被设计为分布在多个 GPU 甚至多个机器（节点）上，而此设置模拟了一个分布式环境。

```python
os.environ["MASTER_ADDR"] = "localhost"
os.environ["MASTER_PORT"] = "9994" # 如果出现 RuntimeError: Address already in use 则修改
os.environ["RANK"] = "0"
os.environ["LOCAL_RANK"] = "0"
os.environ["WORLD_SIZE"] = "1"
```

以下是每个环境变量含义的分解：

- `MASTER_ADDR`：此变量指定主节点的地址。在此本地训练设置中，我们使用 `localhost` 作为主地址。

- `MASTER_PORT`：此变量定义主节点监听的端口号。选择系统上可用的端口以避免冲突（例如 `RuntimeError: Address already in use`）至关重要。如果出现冲突，您应该选择另一个未使用的端口。

- `RANK`：`RANK` 变量表示当前进程在分布式训练设置中的排名。它作为所有参与进程中每个进程的唯一标识符。

- `LOCAL_RANK`：`LOCAL_RANK` 表示进程在当前节点上的排名。当在配备多个 GPU 的机器上进行训练时，此排名特别有用，因为它有助于识别进程应使用哪个 GPU。

- `WORLD_SIZE`：`WORLD_SIZE` 指定了参与分布式训练的进程总数。在单机设置中，它通常被设置为 1。然而，在多 GPU 配置中，你需要调整此变量以匹配系统中的 GPU 数量。

这些环境变量在高效管理使用 `DeepSpeed` 的分布式训练中起着至关重要的作用。例如，在双 GPU 设置中，你会设置 `WORLD_SIZE=2`，将 `RANK=0` 分配给第一个进程，将 `RANK=1` 分配给第二个进程。此配置使 DeepSpeed 能够在两个 GPU 之间无缝地进行通信。

在 DeepSpeed 无法准确检测系统上 GPU 数量的情况下，可能需要手动调整这些环境变量。如果你遇到此问题，建议验证你的 GPU 配置，并确保 DeepSpeed 与你的硬件和软件环境兼容。

接下来，将 `deepspeed-config.json` 上传到工作区，如右侧面板“Notebook”部分下“Data”的上传图标所示。该文件可从以下地址获取：

[`github.com/ava-orange-education/Hands-On-Large-Language-Models-for-Enterprise/blob/main/chapter10`](https://github.com/ava-orange-education/Hands-On-Large-Language-Models-for-Enterprise/blob/main/chapter10)

![](img/Figure-10.22.jpg)

**图 10.22：** DeepSpeed 配置文件上传

此 DeepSpeed 配置专为微调大型语言模型（LLMs）而设计。让我们分解其主要组成部分：

```
{
“train_batch_size”: 8,
“train_micro_batch_size_per_gpu”: 8,
“gradient_accumulation_steps”: 1,
“optimizer”: {
“type”: “AdamW”,
…
```

1. `train_batch_size`：这是训练的总批大小。此处设置为 8。批大小对模型在训练期间的性能有显著影响。较大的批大小可以加快训练速度，但也会占用更多内存。

2. `train_micro_batch_size_per_gpu`：这是每个 GPU 的批大小。在此配置中也设置为 8。在梯度累积（见下文）的背景下，这将是“`micro-batch`”大小。

3. `gradient_accumulation_steps`：这是在执行优化步骤之前累积梯度的步数。它设置为 1，意味着在每个批次后执行一次优化步骤。如果你的 GPU 内存有限，增加梯度累积步数可以让你有效地使用更大的批大小进行训练。

4. `optimizer`：此部分配置用于训练的优化器。优化器类型是 `AdamW`，它是 `Adam` 优化器的一个变体，包含权重衰减。优化器的参数（`learning rate`、`betas`、`epsilon` 和 `weight decay`）也在此处指定。

5. `scheduler`：此部分配置学习率调度器。调度器类型是 `WarmupLR`，它从一个低学习率（`warmup_min_lr`）开始，在一定数量的步骤（`warmup_num_steps`）内逐渐增加到最大学习率（`warmup_max_lr`）。在此情况下，由于 `warmup_num_steps` 设置为 0，学习率应从一开始就是 `warmup_max_lr`。

6. `fp16`：此部分控制是否使用混合精度训练。此处设置为禁用（`false`）。混合精度训练可以通过以半精度格式执行操作来显著减少内存使用并提高训练速度。

7. `zero_optimization`：此部分配置 ZeRO（零冗余优化器）设置。ZeRO 是一种内存优化策略，允许你在相同内存量下训练更大的模型和批大小。

   - `stage`：ZeRO 有三个阶段（1、2 和 3），每个阶段的内存优化级别和计算开销递增。此处设置为阶段 2。
   - `offload_optimizer`：这指定是否以及将优化器状态卸载到何处。此处，优化器状态被卸载到 CPU（`device: cpu`），`pin_memory` 为 `true` 意味着优化器将使用固定（或页面锁定）内存，这可以加速 CPU 到 GPU 的传输。
   - `allgather_partitions` 和 `allgather_bucket_size`：这些控制在每个步骤后从所有 GPU 收集更新后的参数。
   - `overlap_comm`：设置为 `true` 时，这允许在反向传播期间重叠通信与计算，从而可能带来加速。
   - `reduce_scatter`：如果为 `true`，使用 reduce/scatter 而不是 reduce 进行通信。这有时会更快。
   - `reduce_bucket_size`：用于归约的桶大小。
   - `contiguous_gradients`：如果为 `true`，使梯度的内存布局连续，这可以提高速度。

### 插入 DeepSpeed 优化器
