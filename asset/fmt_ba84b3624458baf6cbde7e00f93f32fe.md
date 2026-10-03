
`labels.append(label)`

`accuracy = accuracy_score.compute(predictions=preds, references=labels)`

`print(f"Accuracy on test set - {accuracy['accuracy']:.3f}")`

`return accuracy`

`PerformanceBenchmark.compute_accuracy = compute_accuracy`

接下来，让我们使用PyTorch的`torch.save()`函数将模型序列化到磁盘，以计算模型的大小。在底层，`torch.save()`使用Python的pickle模块，可以用于保存从模型、张量到普通Python对象的任何内容。在PyTorch中，保存模型的推荐方式是使用其`state_dict`，这是一个Python字典，将模型中的每一层映射到其可学习参数（即权重和偏置）。让我们看看基线模型的`state_dict`中存储了什么：

```python
list(pipe.model.state_dict().items())[42]
```

```python
('bert.encoder.layer.2.attention.self.value.weight',
 tensor([[-1.0526e-02, -3.2215e-02,  2.2097e-02,  ..., -6.0953e-03,
           4.6521e-03,  2.9844e-02],
         [-1.4964e-02, -1.0915e-02,  5.2396e-04,  ...,  3.2047e-05,
          -2.6890e-02, -2.1943e-02],
         [-2.9640e-02, -3.7842e-03, -1.2582e-02,  ..., -1.0917e-02,
           3.1152e-02, -9.7786e-03],
         ...,
         [-1.5116e-02, -3.3226e-02,  4.2063e-02,  ..., -5.2652e-03,
           1.1093e-02,  2.9703e-03],
         [-3.6809e-02,  5.6848e-02, -2.6544e-02,  ..., -4.0114e-02,
           6.7487e-03,  1.0511e-03],
         [-2.4961e-02,  1.4747e-03, -5.4271e-02,  ...,  2.0004e-02,
           2.3981e-02, -4.2880e-02]]))
```

我们可以清楚地看到，每个键值对对应于BERT中的一个特定层和张量。因此，如果我们用以下方式保存模型：

```python
torch.save(pipe.model.state_dict(), "model.pt")
```

然后我们可以使用Python `pathlib`模块中的`Path.stat()`函数来获取底层文件的信息。特别是，`Path("model.pt").stat().st_size`将以字节为单位给出模型大小。让我们将所有这些整合到`compute_size()`函数中，并将其添加到`PerformanceBenchmark`：

```python
import torch
from pathlib import Path

def compute_size(self):
    """This overrides the PerformanceBenchmark.compute_size() method"""
    state_dict = self.pipeline.model.state_dict()
    tmp_path = Path("model.pt")
    torch.save(state_dict, tmp_path)
    # Calculate size in megabytes
    size_mb = Path(tmp_path).stat().st_size / (1024 * 1024)
    # Delete temporary file
    tmp_path.unlink()
    print(f"Model size (MB) - {size_mb:.2f}")
    return {"size_mb": size_mb}

PerformanceBenchmark.compute_size = compute_size
```

最后，让我们实现`time_pipeline()`函数，以便我们可以测量每个查询的平均延迟。对于此应用，延迟指的是将文本查询输入到管道并从模型返回预测意图所需的时间。在底层，管道也会对文本进行分词，但这比生成预测快约一千倍，因此对总延迟的贡献可以忽略不计。测量代码片段执行时间的一种简单方法是使用Python `time`模块中的`perf_counter()`函数。该函数比`time.time()`函数具有更好的时间分辨率，非常适合获得精确结果。

我们可以使用`perf_counter()`来计时我们的管道，方法是传入测试查询并计算开始和结束之间的时间差（以毫秒为单位）：

```python
from time import perf_counter

for _ in range(3):
    start_time = perf_counter()
    _ = pipe(query)
    latency = perf_counter() - start_time
    print(f"Latency (ms) - {1000 * latency:.3f}")
```

```
Latency (ms) - 85.367
Latency (ms) - 85.241
Latency (ms) - 87.275
```

这些结果显示延迟存在相当大的波动，并表明每次运行代码时，对管道进行单次计时可能会得到截然不同的结果。因此，我们将收集多次运行的延迟，然后使用所得分布来计算均值和标准差，这将使我们了解数值的离散程度。以下代码实现了我们需要的功能，并包含一个在执行实际计时运行之前预热CPU的阶段：

```python
import numpy as np

def time_pipeline(self, query="What is the pin number for my account?"):
    """This overrides the PerformanceBenchmark.time_pipeline() method"""
    latencies = []
    # Warmup
    for _ in range(10):
        _ = self.pipeline(query)
    # Timed run
    for _ in range(100):
        start_time = perf_counter()
        _ = self.pipeline(query)
        latency = perf_counter() - start_time
        latencies.append(latency)
    # Compute run statistics
    time_avg_ms = 1000 * np.mean(latencies)
    time_std_ms = 1000 * np.std(latencies)
    print(f"Average latency (ms) - {time_avg_ms:.2f} +/- {time_std_ms:.2f}")
    return {"time_avg_ms": time_avg_ms, "time_std_ms": time_std_ms}

PerformanceBenchmark.time_pipeline = time_pipeline
```

为了简单起见，我们将对所有模型使用相同的查询值进行基准测试。通常，延迟将取决于查询长度，一个好的做法是使用模型在生产环境中可能遇到的查询来对模型进行基准测试。

现在我们的`PerformanceBenchmark`类已经完成，让我们来试用一下！首先，让我们对我们的BERT基线进行基准测试。对于基线模型，我们只需要传入管道和我们希望执行基准测试的数据集。我们将结果收集在`perf_metrics`字典中，以跟踪每个模型的性能：

```python
pb = PerformanceBenchmark(pipe, clinc["test"])
perf_metrics = pb.run_benchmark()
```

```
Model size (MB) - 418.16
Average latency (ms) - 54.20 +/- 1.91
Accuracy on test set - 0.867
```

现在我们有了一个参考点，让我们来看看我们的第一种压缩技术：知识蒸馏。

> **注意**
> 平均延迟值将因您运行的硬件类型而异。例如，通过在GPU上运行推理通常可以获得更好的性能，因为它支持批处理。对于本章而言，重要的是模型之间延迟的相对差异。一旦我们确定了性能最佳的模型，我们就可以探索不同的后端来减少绝对延迟（如果需要的话）。

由于学生模型也会产生自己的软化概率 $q_i(x)$，我们可以使用 KL 散度来衡量两个概率分布之间的差异：

$$D_{KL}(p, q) = \sum_i p_i(x) \log \frac{p_i(x)}{q_i(x)}$$

通过 KL 散度，我们可以计算出用学生模型近似教师模型的概率分布时损失了多少信息。这使我们能够定义一个知识蒸馏损失：

$$L_{KD} = T^2 D_{KL}$$

其中 $T^2$ 是一个归一化因子，用于解释由软标签产生的梯度大小按 $1/T^2$ 缩放的事实。对于分类任务，学生损失是蒸馏损失与真实标签的常规交叉熵损失 $L_{CE}$ 的加权平均：

$$L_{student} = \alpha L_{CE} + (1 - \alpha) L_{KD}$$

其中 $\alpha$ 是一个控制每个损失相对强度的超参数。整个过程的示意图如图 8-4 所示；在推理时，温度被设置为 1 以恢复标准的 softmax 概率。

图 8-4. 知识蒸馏过程

## 用于预训练的知识蒸馏

知识蒸馏也可以在预训练期间使用，以创建一个通用的学生模型，该模型随后可以在下游任务上进行微调。在这种情况下，教师是一个像 BERT 这样的预训练语言模型，它将其关于掩码语言建模的知识转移给学生。例如，在 DistilBERT 论文^8 中，掩码语言建模损失 $L_{mlm}$ 增加了一个来自知识蒸馏的项和一个余弦嵌入损失 $L_{cos} = 1 - \cos(h_s, h_t)$，以对齐教师和学生之间隐藏状态向量的方向：

$$L_{DistilBERT} = \alpha L_{mlm} + \beta L_{KD} + \gamma L_{cos}$$

既然我们已经有了一个微调过的 BERT-base 模型，让我们看看如何使用知识蒸馏来微调一个更小、更快的模型。为此，我们需要一种方法来用 $L_{KD}$ 项增强交叉熵损失。幸运的是，我们可以通过创建自己的训练器来实现这一点！

## 创建知识蒸馏训练器

要实现知识蒸馏，我们需要在 Trainer 基类中添加一些内容：

- 新的超参数 $\alpha$ 和 $T$，它们控制蒸馏损失的相对权重以及标签的概率分布应该被平滑的程度
- 微调过的教师模型，在我们的例子中是 BERT-base
- 一个将交叉熵损失与知识蒸馏损失结合起来的新损失函数

添加新的超参数相当简单，因为我们只需要继承 TrainingArguments 并将它们作为新属性包含进来：

```python
from transformers import TrainingArguments

class DistillationTrainingArguments(TrainingArguments):
    def __init__(self, *args, alpha=0.5, temperature=2.0, **kwargs):
        super().__init__(*args, **kwargs)
        self.alpha = alpha
        self.temperature = temperature
```

对于训练器本身，我们需要一个新的损失函数。实现这一点的方法是继承 Trainer 并重写 compute_loss() 方法，以包含知识蒸馏损失项 $L_{KD}$：

```python
import torch.nn as nn
import torch.nn.functional as F
from transformers import Trainer

class DistillationTrainer(Trainer):
    def __init__(self, *args, teacher_model=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.teacher_model = teacher_model

    def compute_loss(self, model, inputs, return_outputs=False):
        outputs_stu = model(**inputs)
        # Extract cross-entropy loss and logits from student
        loss_ce = outputs_stu.loss
        logits_stu = outputs_stu.logits
        # Extract logits from teacher
        with torch.no_grad():
            outputs_tea = self.teacher_model(**inputs)
            logits_tea = outputs_tea.logits
        # Soften probabilities and compute distillation loss
        loss_fct = nn.KLDivLoss(reduction="batchmean")
        loss_kd = self.args.temperature ** 2 * loss_fct(
            F.log_softmax(logits_stu / self.args.temperature, dim=-1),
            F.softmax(logits_tea / self.args.temperature, dim=-1))
        # Return weighted student loss
        loss = self.args.alpha * loss_ce + (1. - self.args.alpha) * loss_kd
        return (loss, outputs_stu) if return_outputs else loss
```

让我们稍微解析一下这段代码。当我们实例化 DistillationTrainer 时，我们传递一个 teacher_model 参数，该参数包含一个已经在我们的任务上微调过的教师模型。接下来，在 compute_loss() 方法中，我们从学生和教师模型中提取 logits，按温度进行缩放，然后用 softmax 进行归一化，之后再传递给 PyTorch 的 nn.KLDivLoss() 函数来计算 KL 散度。nn.KLDivLoss() 的一个特点是它期望输入是 log 概率的形式，而标签是普通概率。这就是为什么我们使用 F.log_softmax() 函数来归一化学生的 logits，而教师的 logits 则通过标准的 softmax 转换为概率。nn.KLDivLoss() 中的 reduction=batchmean 参数指定我们在批次维度上对损失取平均值。

> **提示**
> 你也可以使用 🤗 Transformers 库的 Keras API 来执行知识蒸馏。为此，你需要实现一个自定义的 Distiller 类，该类重写 tf.keras.Model() 的 train_step()、test_step() 和 compile() 方法。有关如何执行此操作的示例，请参阅 Keras 文档。

## 选择一个好的学生模型初始化

现在我们有了自定义训练器，你可能有的第一个问题是应该为学生选择哪个预训练语言模型？通常，我们应该为学生选择一个更小的模型，以减少延迟和内存占用。文献中的一个经验法则是，当教师和学生属于相同的*模型类型*时，知识蒸馏效果最佳。⁹ 一个可能的原因是，不同的模型类型，比如 BERT 和 RoBERTa，可能具有不同的输出嵌入空间，这阻碍了学生模仿教师的能力。在我们的案例研究中，教师是 BERT，因此 DistilBERT 是初始化学生的自然候选者，因为它减少了 40% 的参数，并且已被证明在下游任务上能取得强劲的结果。

首先，我们需要对查询进行分词和编码，所以让我们从 DistilBERT 实例化分词器，并创建一个简单的 tokenize_text() 函数来处理预处理：

```python
from transformers import AutoTokenizer

student_ckpt = "distilbert-base-uncased"
student_tokenizer = AutoTokenizer.from_pretrained(student_ckpt)
```
