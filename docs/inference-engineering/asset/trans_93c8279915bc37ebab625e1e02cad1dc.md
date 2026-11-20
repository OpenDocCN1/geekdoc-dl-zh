

![](img/33add9f32208616fd06537275917082d_102_0.png)

图 4.2：核融合减少了 GPU 内存与计算之间的读写。

核融合可以是自动过程，也可以是手动过程。编译器可以识别简单的融合机会并自动创建融合核。但像 FlashAttention 这样更复杂的算法需要手写融合核，这些核在推理过程中通过插件使用。

## 4.2 深度学习框架和库

深度学习框架和库是直接使用 CUDA 与使用开箱即用的推理引擎（如 vLLM）之间的桥梁。这些库在训练和推理中都会使用到。

在过去几年中，PyTorch 已成为该技术栈层面的明确领导者。还有另外两个框架，为了简洁起见，我只简要提及：

- TensorFlow：由 Google 官方支持的端到端机器学习平台，TensorFlow 在 2010 年代的 ML 时代非常突出，但如今已失去青睐。
- JAX：一个与 Google 非正式关联的研究项目，JAX 提供了一个更简单的界面，没有那么多遗留特性和操作。不过，正如文档所警告的，需要注意其中的棘手之处。

本节剩余部分将重点介绍 PyTorch 以及技术栈中围绕它和位于其之上的技术。

### 4.2.1 PyTorch

PyTorch 是一个用于描述张量操作的 Python 包。它最初在 Meta 开发，现在是 Linux Foundation 的一部分，PyTorch 是生成式 AI 模型训练和推理的底层行业标准技术。

就我个人而言，我整个职业生涯都是 Python 程序员，觉得编写底层 C++ 很困难。使用 PyTorch，我可以为 CPU 和 GPU 编写高性能的 Python 推理代码，但必要时，我始终可以通过插入特定核来降级到 CUDA。

PyTorch 可以训练任何类型的神经网络。PyTorch 文档展示了一个基本的神经网络示例：

```
class NeuralNetwork(nn.Module):
    def __init__(self):
        super().__init__()
        self.flatten = nn.Flatten()
        self.linear_relu_stack = nn.Sequential(
            nn.Linear(28*28, 512),
            nn.ReLU(),
            nn.Linear(512, 512),
            nn.ReLU(),
            nn.Linear(512, 10),
        )

    def forward(self, x):
        x = self.flatten(x)
        logits = self.linear_relu_stack(x)
        return logits
```

图 4.3：PyTorch 中的基本神经网络，改编自 PyTorch 文档。

虽然这是一个非常简单的示例，但你可能会认出第 2 章中讨论的线性层和 ReLU 激活函数是神经网络的关键组件。

PyTorch 通过其 autograd 模块自动计算任何可微函数的梯度。这正是 PyTorch 在训练中如此强大的原因——你定义一个计算图，然后获得一个用于训练的梯度。

但 PyTorch 之所以特别，是因为它不仅适合训练，对推理也很强大。PyTorch 在内置函数和自动性能优化与你需要时的手动控制之间取得了平衡。

将模型从训练转换为推理的步骤是编译。PyTorch 编译（`torch.compile`）针对特定 GPU 进行优化，并执行自动核选择和核融合，以确保最佳性能。

`torch.compile` 无法融合 DeepGEMM、FlashAttention 或自定义核等插件核。这限制了它在 LLM 推理中的实用性，因为大多数核都是自定义的。不过，PyTorch 编译对于优化不常见的模型架构和编译长序列的轻量级核很有用。当你优化具有自定义或罕见架构的模型时，可能需要重写函数以使其更抽象——尤其是关于 Python 特定的语言特性——才能使编译成功。

仅 PyTorch 就是一个用于构建高性能推理服务的强大灵活工具。但 PyTorch 之上有一个丰富的生态系统，使得为常见模型架构实现、编译和执行优化代码更快速。

### 4.2.2 模型文件格式

序列化模型权重的主流文件格式是由 Hugging Face 创建的 safetensors。

Safetensors 是专门用于存储模型权重而设计的 bin 等通用格式的替代方案。safetensors 的安全性来自这样一个事实：与反序列化期间可以执行任意 Python 代码的通用格式不同，safetensors 只保存张量数据，不包含可执行代码。

生成式 AI 模型有数百 GB 的权重。这些权重分布在数十个 safetensors 文件中。safetensors 格式使用内存映射来确保文件可以加载而无需分配完整内存，这使得加载模型权重更快且更安全。

另一种主流格式 ONNX（Open Neural Network Exchange）存储模型权重及其执行图。与将权重与架构分开的 safetensors 格式不同，ONNX 将两者捆绑在一起。

ONNX 文件具有高度可移植性。凭借与 PyTorch 的深度集成以及对多种硬件选项的支持，当你想要存储模型图而不仅仅是权重时，ONNX 是 safetensors 的绝佳替代方案。

### 4.2.3 ONNX Runtime 和 TensorRT

ONNX Runtime 和 TensorRT 是高性能推理运行时。PyTorch 模型可以导出到 ONNX 格式，ONNX Runtime 可以直接执行该格式，或 TensorRT 可以将其编译为高度优化的引擎。

| ONNX Runtime | TensorRT |
|---|---|
| 开源，与 Linux Foundation 关联 | 专有与开源组件的混合体，由 NVIDIA 构建 |
| PyTorch 生态系统中的一流导出器 | 通过 Torch-TensorRT 与 PyTorch 集成 |
| 支持多种 GPU 类型 | 仅支持 NVIDIA GPU |

ONNX Runtime 是开放社区标准，而 TensorRT 特定于 NVIDIA GPU。

导出过程与 Torch 编译有些类似。然而，这些标准不支持 PyTorch 中的每种数据结构、类型和操作。导出过程可以识别 PyTorch 代码中的这些问题，但对于更复杂的模型，这变得棘手。

一个例子是 DeepSeek V3，它引入了多头潜在注意力（MLA）。PyTorch 中实现的 MLA 难以导出，但 transformers 架构整体足够简单，手动融合核是可行的。

如今，对于这些引擎支持的模型，直接从 PyTorch 跳转到 vLLM 或 TensorRT-LLM 等推理引擎越来越流行，绕过中间表示步骤，仅将权重导出为 safetensors。ONNX Runtime 和 TensorRT 仍然被广泛使用——尤其是 TensorRT，因其针对图像和视频模型提供强大的开箱即用运行时——但行业正在分化为手写 PyTorch 代码的控制力与预构建推理引擎的便利性之间的两极。

### 4.2.4 Transformers 和 Diffusers

Hugging Face 的 `transformers` 和 `diffusers` 库基于 PyTorch 构建，但并非为运行大规模生产推理而设计。相反，这些库为推理工程师提供了可供学习和改造的模型参考实现。

虽然这些库是供摸索的工具箱，但它们确实包含关于模型的基本信息以及构建模型推理服务的有用实用工具。随 `transformers` 和 `diffusers` 模型提供的 `config.json` 文件包含基本信息，这些库用于 Hugging Face 操作（例如下载模型权重）的实用工具也被广泛使用。

你会在 Hugging Face 上大多数热门开放模型的模型卡片中找到 `transformers` 或 `diffusers` 示例代码。这些示例代码非常适合了解模型的确切输入和输出规范，或运行本地推理和笔记本。但对于生产环境，你要么直接编写和编译 PyTorch 代码，要么使用可用于生产的推理引擎。

## 4.3 推理引擎

市场上有三款竞争性推理引擎：vLLM、SGLang 和 TensorRT-LLM。

这些框架为 LLM 和其他具有相似架构的模态（第 6 章）提供了良好的开箱即用性能。

