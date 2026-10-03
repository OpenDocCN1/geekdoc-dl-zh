

# 如何思考 GPU

> 原文：[`jax-ml.github.io/scaling-book/gpus`](https://jax-ml.github.io/scaling-book/gpus)

第十二部分 如何扩展您的模型 (第十一部分：结论 | 结束)

我们在 Google 爱 TPU，但 GPU 也很好。本章深入探讨 GPU 的世界——每个芯片如何工作，它们如何相互连接，以及这对 LLM 意味着什么，特别是与 TPU 相比。虽然 NVIDIA、AMD、Intel 等公司有众多 GPU 架构，但在这里我们将专注于 NVIDIA GPU。本节基于 [第二章](https://jax-ml.github.io/scaling-book/tpus/) 和 [第五章](https://jax-ml.github.io/scaling-book/training)，因此鼓励您先阅读它们。

### 内容

什么是 GPU？

+   内存
+   GPU 规格摘要
+   芯片级别的 GPU 与 TPU 对比
+   测验 1：GPU 硬件

网络

+   节点级别
+   测验 2：GPU 节点
+   超越节点级别
+   测验 3：超越节点级别

GPU 上的集体操作如何工作？

+   节点内集体操作
+   跨节点集体操作
+   测验 4：集体操作

GPU 上 LLM 扩展的屋脊线

+   数据并行
+   张量并行
+   专家并行
+   管道并行
+   示例
+   LLM 在 GPU 上的扩展 TLDR
+   测验 5：LLM 屋脊线

致谢和进一步阅读附录

+   附录 A：与 GB200 的变化
+   附录 B：更多网络细节

## 什么是 GPU？

现代机器学习 GPU（例如 H100、B200）基本上是一组专门进行矩阵乘法（称为 **流式多处理器** 或 **SM**）的计算核心，连接到一块快速内存（称为 **HBM**）。以下是示意图：

图片

**图示：** 展示 H100 或 B200 GPU 抽象布局的图。H100 有 132 个 SM，而 B200 有 148 个。我们使用“Warp Scheduler”这个术语比较宽泛，来描述一组 32 个 CUDA SIMD 核心和调度器，它们将工作分配给这些核心。注意这多么像 TPU！

每个 SM，就像 TPU 的 Tensor Core 一样，都有一个专门的矩阵乘法核心（不幸的是也被称为 **Tensor Core**GPU Tensor Core 是 SM 的矩阵乘法子单元，而 TPU TensorCore 是包含 MXU、VPU 和其他组件的伞形单元。），一个向量算术单元（称为 **Warp Scheduler**NVIDIA 对此没有好的名称，所以我们只将其用作几个糟糕选项中最好的一个。Warp Scheduler 主要是指派工作到一组 CUDA 核心的单元，但在这里我们用它来描述控制单元及其控制的核集。），以及一个快速的片上缓存（称为 **SMEM**）。与最多有 2 个独立“Tensor Core”的 TPU 不同，现代 GPU 有超过 100 个 SM（H100 上有 132 个）。这些 SM 中每一个都比 TPU Tensor Core 弱得多，但整体系统更加灵活。每个 SM 大概上是完全独立的，因此 GPU 可以同时执行数百个不同的任务。尽管 SM 是独立的，但它们通常被迫协调以实现峰值性能，因为它们都共享一个容量有限的 L2 缓存。

让我们更详细地看看 H100 SM：

<picture>![</picture>](img/blackwell-sm.png)

**图**：一个 H100 SM 的示意图 ([来源](https://wccftech.com/nvidia-hopper-gh100-gpu-official-5nm-process-worlds-fastest-hpc-chip-80-billion-transistors-hbm3-memory/))，显示了 4 个 *子分区*，每个子分区包含一个 Tensor Core、Warp Scheduler、寄存器文件和不同精度的 CUDA 核心集。底部的 'L1 数据缓存' 是 256kB 的 SMEM 单元。B200 的外观类似，但增加了大量的 Tensor Memory (TMEM) 以供应庞大的 Tensor Core。

每个 SM 被划分为 4 个相同的象限，NVIDIA 称之为 **SM 子分区**，每个子分区包含一个 Tensor Core、16k 32 位寄存器，以及一个 SIMD/SIMT 向量算术单元，称为 Warp Scheduler，其通道（ALU）NVIDIA 称为 **CUDA 核心数**。每个分区的核心组件可以说是 Tensor Core，它执行矩阵乘法并构成了其 FLOPs/s 的绝大多数，但它并不是唯一值得注意的组件。

+   **CUDA Cores:** 每个子分区包含一组称为 CUDA Cores 的 ALU，它们执行 SIMD/SIMT 向量运算。每个 ALU 通常每周期可以执行 1 次算术运算，例如 `f32.add`。较新的 GPU 支持 FMA（融合乘加）指令，技术上每周期执行两次 FLOPs，这是 NVIDIA 毫不犹豫地将其报告规格翻倍的事实。每个子分区包含 32 个 fp32 核心（以及更少的 int32 和 fp64 核心），它们在每个周期执行相同的指令。像 TPU 的 VPU 一样，CUDA 核心负责 ReLU、逐点向量运算和归约（求和）。在 Tensor Core 引入之前，CUDA 核心是 GPU 的主要组件，用于渲染，包括光线-三角形交点和着色。在今天的游戏 GPU 上，它们仍然承担大量的渲染工作，而 Tensor Core 用于上采样（DLSS），这允许 GPU 以较低的分辨率（更少的像素=更少的工作）渲染，并使用 ML 进行上采样。

+   **Tensor Core (TC):** 每个子分区都有自己的 Tensor Core，这是一个像 TPU MXU 一样的专用矩阵乘法单元。Tensor Core 代表了 GPU FLOPs/s 的大部分（例如，在 H100 上，我们有 990 bf16 TC TFLOP/s，而 CUDA 核心仅为 66 TFLOPs/s）。

    +   [990 bf16 TFLOPs/s](https://www.nvidia.com/en-us/data-center/h100/)，配备 132 个运行在 1.76GHz 的 SM，意味着每个 H100 TC 每周期可以执行`7.5e12 / 1.76e9 / 4 ~ 1024` bf16 FLOPs，大约是一个 8x8x8 的矩阵乘法。NVIDIA 没有分享很多 TC 硬件细节，所以这更多是一个猜测而不是确凿的事实——当然，它并没有说明 TC 是如何实现的。我们知道 V100 每周期可以执行 256 FLOPs/TC。A100 可以做到 512，H100 可以做到 1024，而 B200 的细节尚未公布，但似乎大约是 2048 FLOPs/TC/cycle，因为`2250e12 / (148 * 4 * 1.86e9)`大约是 2048。更多细节已在[这里](https://forums.developer.nvidia.com/t/how-to-calculate-the-tensor-core-fp16-performance-of-h100/244727)确认。

    +   与 TPU 一样，GPU 可以在更高的吞吐量下执行低精度矩阵乘法（例如，H100 有 2x fp8 FLOPs/s，而 fp16 为）。低精度训练或服务可以显著更快。

    +   自 Volta 以来的每一代 GPU 都增加了 TC 的大小，超过了上一代([关于这一点的良好文章](https://semianalysis.com/2025/06/23/nvidia-tensor-core-evolution-from-volta-to-blackwell/))。随着 B200 的 TC 变得如此之大，它无法再将其输入放入 SMEM，因此 B200 引入了一个新的内存空间，称为 TMEM。在 Ampere 中，Tensor Core 可以从单个 warp 中获取数据，而在 Hopper 中则需要一个完整的 SM（warpgroup），在 Blackwell 中则从 2 个 SM 中获取数据。在 Blackwell 中，矩阵乘法变得如此之大，以至于参数（特别是累加器）不再适合寄存器内存/SMEM，因此 Blackwell 添加了 TMEM 来解决这个问题。

**CUDA 核心比 TPU 的 VPU 更灵活：** 自 V100 以来，GPU CUDA 核心使用所谓的 SIMT（单指令多线程）编程模型，与 TPU 的 SIMD（单指令多数据）模型相比。与 TPU 的 VPU 中的 ALU 一样，子分区内的 CUDA 核心必须在每个周期执行相同的操作（例如，如果一个核心正在添加两个浮点数，那么子分区中的每个其他 CUDA 核心也必须这样做）。然而，与 VPU 不同的是，每个 CUDA 核心（或 CUDA 编程模型中的“线程”）都有自己的指令指针，并且可以独立编程。当同一 warp 中的两个线程被指令执行不同的操作时，你实际上会执行*两个*操作，屏蔽掉不需要执行发散操作的内核。

![图片](img/d24bdd8f50f09d9639655281e072c268.png)

**图：** 线程集中 warp 发散的示例（[来源](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)）。空白区域表示至少部分物理 CUDA 核心的停顿。

这使得在线程级别上进行灵活编程成为可能，但代价是如果 warp 过于频繁地发散，性能会无声地降低。线程还可以更灵活地访问它们可以访问的内存；虽然 VPU 只能操作连续的内存块，但 CUDA 核心可以访问共享寄存器中的单个浮点数并维护每个线程的状态。

**CUDA 核心调度也更加灵活：** SMs 运行方式类似于多线程 CPU，从某种意义上说，它们可以“调度”许多程序（**warp**）并发执行（每个 SM 最多 64 个），但每个*Warp Scheduler*在每个时钟周期中只执行一个程序。在给定 SM 上调度的 warp 被称为“驻留”。 Warp Scheduler 会自动在活动 warp 之间切换，以隐藏 I/O 操作，如内存加载。相比之下，TPU 通常是单线程的。

### 内存

在计算单元之外，GPU 有一系列内存层次结构，最大的内存是 HBM（主 GPU 内存），然后是一系列较小的缓存（L2，L1/SMEM，TMEM，寄存器内存）。

+   **寄存器：** 每个子分区都有自己的寄存器文件，包含 16,384 个 32 位字（在 H100/B200 上，每个 SM 有`4 * 16384 * 4 = 256kiB`），这些寄存器可以通过 CUDA 核心访问。

    +   每个 CUDA 核心一次只能访问最多 256 个寄存器，因此尽管我们可以为每个 SM 调度多达 64 个“驻留 warp”，但如果每个线程使用 256 个寄存器，一次只能适配 8 个（`256 * 1024 / (4 * 32 * 256)`）。

+   **SMEM（L1 缓存）：** 每个 SM 都有自己的 256kB 片上缓存，称为 SMEM，它可以由程序员控制作为“共享内存”，或者由硬件用作片上缓存。SMEM 用于存储激活和输入到 TC 矩阵乘法。

+   **L2 缓存:** 所有 SM 共享<脚注>技术上，L2 缓存分为两部分，因此一半的 SM 可以访问 H100 上的 25MB。两个部分之间有一个连接，但带宽较低。</脚注>一个相对较大的约 50MB L2 缓存，用于减少对主内存的访问。

    +   这与 TPU 的 VMEM 大小相似，但速度**慢得多**，并且不是由程序员控制的。这导致了一种“遥远的幽灵行动”，程序员需要修改内存访问模式以确保 L2 缓存得到充分利用。<脚注>由于 L2 缓存是在所有 SM 之间共享的，这实际上迫使程序员以相当协调的方式运行 SM，尽管在原则上它们是独立的单元。</脚注>

    +   NVIDIA 没有发布其芯片的 L2 带宽，但据[测量](https://chipsandcheese.com/p/nvidias-h100-funny-l2-and-tons-of-bandwidth)约为 5.5TB/s。这大约是 HBM 带宽的 1.6 倍，但它是全双工的，因此有效双向带宽更接近 3 倍。相比之下，TPU 的 VMEM 大两倍，并且具有更多的带宽（大约 40TB/s）。

+   **HBM:** 主要的 GPU 内存，用于存储模型权重、梯度、激活等。

    +   HBM 的大小从 Volta 的 32GB 增加到 Blackwell（B200）的 192GB。

    +   HBM 到 CUDA Tensor Core 的带宽被称为 HBM 带宽或内存带宽，在 H100 上约为 3.35TB/s，在 B200 上约为 9TB/s。

### GPU 规格总结

这里是最近型号 GPU 规格的总结。给定 GPU 的不同版本之间，SM 数量、时钟速度和 FLOPs 有所不同。以下是内存容量数据：

| GPU | Generation | Clock Speed | SMs/chip | SMEM capacity/SM | L2 capacity/chip | HBM capacity/chip |
| --- | --- | --- | --- | --- | --- | --- |
| V100 | Volta | 1.25GHz/1.38GHz | 80 | 96kB | 6MB | 32GB |
| A100 | Ampere | 1.10GHz/1.41GHz | 108 | 192kB | 40MB | 80GB |
| H100 | Hopper | 1.59GHz/1.98GHz | 132 | 256kB | 50MB | 80GB |
| H200 | Hopper | 1.59GHz/1.98GHz | 132 | 256kB | 50MB | 141GB |
| B200 | Blackwell | ? | 148 | 256kB | 126MB | 192GB |

所有代数都有每个 SM 256kB 的寄存器内存。Blackwell 还为每个 SM 增加了 256kB 的 TMEM。以下是每个芯片的 FLOPs 和带宽数据：

| GPU | Generation | HBM BW/chip | FLOPs/s/chip (bf16/fp16) | FLOPs/s/chip (fp8/int8) | FLOPs/s/chip (fp4) |
| --- | --- | --- | --- | --- | --- |
| V100 | Volta | 9.0e11 | — | — | — |
| A100 | Ampere | 2.0e12 | 3.1e14 | 6.2e14 | — |
| H100 | Hopper | 3.4e12 | 9.9e14 | 2.0e15 | — |
| H200 | Hopper | 4.8e12 | 9.9e14 | 2.0e15 | — |
| B200 | Blackwell | 8.0e12 | 2.3e15 | 4.5e15 | 9.0e15 |

我们排除了 B100，因为它没有大规模生产。虽然 NVIDIA 生产了 B100 系列，但它们只短暂销售和生产，据称是由于设计缺陷，导致它们无法接近其声称的规格运行。由于热量和电力问题，它们在达到峰值 FLOPs 时遇到了瓶颈。一些规格略取决于 GPU 的确切版本，因为 NVIDIA 的 GPU 不像 TPU 那样标准化。

这里有一份有用的速查表，比较了 GPU 和 TPU 组件：

| GPU | TPU | 它是什么？ |
| --- | --- | --- |
| 流式多处理器（SM） | 张量核心 | 包含其他单元的核心“单元” |
| Warp 调度器 | VPU | SIMD 向量算术单元 |
| CUDA 核心 | VPU ALU | SIMD ALU |
| SMEM（L1 缓存） | VMEM | 片上高速缓存内存 |
| 张量核心 | MXU | 矩阵乘法单元 |
| HBM（即 GMEM） | HBM | 高带宽高容量内存 |

### 芯片级别的 GPU 与 TPU 比较

GPU 最初用于渲染视频游戏，但自从 2010 年代深度学习兴起以来，它们开始更像专门的矩阵乘法机器——换句话说，更像 TPU。在深度学习热潮之前，GPU（“图形处理单元”）主要做图形处理——主要是视频游戏。视频游戏用数百万个小三角形来表示对象，游戏渲染（或“光栅化”）这些三角形，每秒在屏幕上显示 30-60 次（这个频率称为帧率）。光栅化涉及将这些三角形投影到摄像机的坐标系中，并计算每秒数十亿次哪些三角形重叠哪些像素。正如你可以想象的那样，这是非常昂贵的，这只是开始。然后你必须通过组合可能相交的几个半透明三角形的颜色来为每个像素着色。GPU 被设计成以极高的速度执行这些操作，着眼于多功能性；你需要同时运行许多不同的 GPU 工作负载（称为“着色器”），没有单一操作占主导地位。因此，以图形为重点的消费级 GPU 可以进行矩阵乘法，但这不是它们的主要功能。在一定程度上，这段历史解释了为什么现代 GPU 看起来是这个样子。它们不是为了 LLM 或 ML 模型而设计的，而是作为通用加速器，硬件追求的是“通用性”的水平，这既是祝福也是诅咒。GPU 在应用于新任务时往往“只需工作”，并且比 TPU 更少依赖于良好的编译器。但这也使得它们更难进行推理或从屋顶线性能中获得，因为如此多的编译器功能可能导致瓶颈。

**GPU 更模块化。** TPUs 有 1-2 个大的 Tensor Core，而 GPU 有成百上千个小 SM。同样，每个 Tensor Core 有 4 个大的 VPU，每个 VPU 有 1024 个 ALU，而 H100 有 132 * 4 = 528 个小独立 SIMD 单元。以下是 GPU 与 TPU 的 1:1 比较，突出了这一点：

| GPU | TPU | H100 # | TPU v5p # |
| --- | --- | --- | --- |

