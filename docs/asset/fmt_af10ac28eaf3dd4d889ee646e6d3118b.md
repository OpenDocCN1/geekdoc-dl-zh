
本节将向你介绍四个关键的 PyTorch 库：`TorchVision`、`TorchAudio`、`TorchText` 和 `PyTorch Geometric`，每个库都旨在简化和加速你在深度学习特定领域的工作。

## TorchVision：赋能计算机视觉

`TorchVision` 是 PyTorch 中计算机视觉任务的首选库。它提供：

- **预训练模型：** 大量预训练的 CNN 架构，如 `ResNet`、`AlexNet`、`VGGNet` 和 `EfficientNet`，可直接用于迁移学习或特征提取。
- **数据集：** 便捷访问流行的图像数据集，如 `MNIST`、`CIFAR-10` 和 `ImageNet`。
- **图像变换：** 全面的图像变换集，如调整大小、裁剪、归一化和数据增强技术。

使用我们目前构建的代码，你现在只需插入预训练架构，用一个函数即可对图像进行分类。

常用方法：

- `torchvision.transforms`：这是用于变换的代码。
- `torchvision.datasets`：这是用于加载正确的、已有的训练模型。

以下是一个示例：

```python
import torch
import torchvision.models as models
import torchvision.transforms as transforms
from PIL import Image

# 加载预训练的 ResNet-18 模型
resnet18 = models.resnet18(pretrained=True)

# 设置为评估模式。
resnet18.eval()

# 定义变换过程
transform = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(
        mean=[0.485, 0.456, 0.406], # 预训练的数值
        std=[0.229, 0.224, 0.225] # 预训练的数值
    ),
])

# 导入图像并进行测试
img = Image.open("./imagePath.jpg") # 设置你的路径
img_t = transform(img)
batch_t = torch.unsqueeze(img_t, 0)

# 使其输出。
resnet18.eval()
out = resnet18(batch_t) # 获取其输出。

# 获取文件并输出！
with open('imagenet1000_clsidx_to_labels.txt') as f: # 根据图像标签映射什么
    data = f.readlines() # 获取数据
labels = [i.split(",")[1] for i in data] # 拆分
# 打印图像和这些文件！
print('它加载了图像。')
print(len(labels))
print('数据的结果是！ = ', labels[torch.max(out,1)[1][0]].strip()) # 为文件清理。
```

## TorchAudio：声音的深度学习

`TorchAudio` 有助于执行涉及语音处理的多项任务。神经网络处理语音的应用已经存在，以减少不同设备所需的处理量。

```python
import torch
import torchaudio

# 1. 加载音频
filepath = 'audio.wav' # 你保存文件夹的位置。
waveform, sample_rate = torchaudio.load(filepath) # 加载音频、采样率等所有信息。

# 2. 重采样（如果需要）- 它需要遵循特定的维度！
new_sample_rate = 16000 # 使用什么采样率
resampler = torchaudio.transforms.Resample(sample_rate, new_sample_rate) # 设置该参数以用于所有相关设备，并使所有这些都有意义！
waveform = resampler(waveform)

# 3. 特征提取
mel_spectrogram_transform = torchaudio.transforms.MelSpectrogram(sample_rate=new_sample_rate, n_fft=400, hop_length=160) # 频谱图

mel_spectrogram = mel_spectrogram_transform(waveform) # 频谱图，使用之前的参数。
```

## TorchText：街头智慧

处理文本数据带来了独特的问题。所有这些单词被处理然后从头到尾传递 - 每个句子都可能不同！这些独特的问题也需要自己的时间来处理，然而，通过许多步骤，可以产生强大的结果。

```python
from torchtext.datasets import AG_NEWS
from torch.utils.data import DataLoader

train_iter = AG_NEWS(split='train') # 训练集划分
test_iter = AG_NEWS(split='test') # 测试集划分
```

一切都来自于加载和设置迭代器，并执行适当的步骤。

## 紧跟 PyTorch 发展动态

你已经探索了 PyTorch 生态系统的核心概念和必备库。但深度学习的世界在不断演进，新技术、新架构和最佳实践正以惊人的速度涌现。本节将介绍如何最好地跟上最新动态，始终站在所有神经网络技术的前沿。不过，这些内容未必都完美或实用。

### 日新月异的格局：拥抱持续学习

紧跟 PyTorch 发展动态，不仅仅是被动地阅读文章或关注社交媒体账号。它需要你致力于持续学习，并积极参与 PyTorch 社区。通过主动寻找新信息并尝试新技术，你可以保持领先优势，充分利用该领域的最新进展。

### 获取信息的宝贵资源

- **PyTorch 官方网站：** PyTorch 网站（[https://pytorch.org/](https://pytorch.org/)）是获取 PyTorch 官方信息的主要来源。
- **PyTorch 博客：** PyTorch 博客（[https://pytorch.org/blog/](https://pytorch.org/blog/)）发布关于 PyTorch 新功能、研究和应用的文章。这里通常有专家和开发者本人撰写的高层次摘要，以及代码示例。
- **PyTorch 社区论坛：** PyTorch 论坛（[https://discuss.pytorch.org/](https://discuss.pytorch.org/)）是提问、分享知识和与其他用户交流的宝贵资源。这里也有社区成员参与——这意味着如果你遇到困难，他们很可能也遇到过。
- **在社交媒体上关注 PyTorch：** 在 Twitter 上关注 PyTorch（[https://twitter.com/PyTorch](https://twitter.com/PyTorch)）是了解最新消息、公告、研究和社区活动的绝佳方式。你还可以找到链接和新项目来关注，并找到与其他开发者交流的领域！
- **HuggingFace 博客** 提供了关于最近更新中许多内容的精彩、高层次、可读性强的综述。它技术性不那么强，因此如果你需要理解某个算法背后的理论以及你想整合的一些代码，它会很有用。

## 专家点评：批判性眼光

这个领域发展迅速——因此不要假设所有推荐、研究或工具都会持续有效。

**个人见解：** 我常常会因为发布的东西太多而感到不知所措！然而，我记住绝大多数东西并不实用——因此专注于一个工具会为我节省大量时间，而不是学习所有东西并浪费时间！

## 总结

本书到此结束！希望你现在拥有了到达终点所需的所有工具和知识，并能继续推进和尝试更多！

## 附录

本附录提供了一些可能对本书读者有帮助的补充信息。它包括数学基础的简要回顾、常见数据科学数据集和资源列表，以及常见 PyTorch 错误的故障排除指南。

## A. 数学基础（线性代数、微积分、概率论 - 简要回顾）

扎实的数学理解有助于在机器学习领域取得成功。这不是任何一门学科的完整课程，但这里有一些提示。

- **线性代数：** 对于理解矩阵运算、向量空间和线性变换至关重要。关键概念包括：
  - *向量和矩阵：* 它们是什么以及如何操作它们。
  - *矩阵乘法：* 作为核心组成部分，要熟悉。
  - *特征值和特征向量：* 最难掌握，所以你可以随时尝试！

- **微积分：** 对于理解神经网络如何通过梯度下降学习至关重要。关键概念包括：
  - *导数：* 变化率，理解和使用它们。
  - *链式法则：* 这会非常困难，所以最好回头再看。

- **概率论：** 有助于理解分布、似然和贝叶斯推断等概念。关键概念包括：
  - 分布
  - 贝叶斯逻辑

### A.1 练习题

练习这些将加深理解。

1. `[1, 2, 3]` 和 `[4, 5, 6]` 的点积是多少？
2. 用代码写出 `ReLU` 函数。
3. 这段特定代码中使用了哪些函数？

这些答案将有助于你定义对整体数学概念的理解！

## B. 常见数据科学数据集和资源

拥有数据是最重要的功能之一。有了大量数据，你可以做更多事情！同样重要的是要注意其背后的合法使用。所有规则都不同！

- **Kaggle 数据集（[https://www.kaggle.com/datasets](https://www.kaggle.com/datasets)）：** 所有最重要事项的绝佳数据来源。
- **UCI 机器学习库（[http://archive.ics.uci.edu/](http://archive.ics.uci.edu/)）：** 用于分类、回归和其他机器学习任务的数据集集合。
- **TensorFlow 数据集（[https://www.tensorflow.org/datasets](https://www.tensorflow.org/datasets)）：** 可快速使用。

### B.1 数据集组织

数据通常可以按特定方式组织以便更好地使用。两件事包括组织到子文件夹中（如图像和数据标签所用），以及为你试图寻找的内容创建单独的数据集。

## C. 常见 PyTorch 错误的故障排除

调试是任何深度学习从业者必备的技能。以下是一些常见的 PyTorch 错误及其修复方法：

- **形状错误：** 张量和矩阵不匹配——检查所有参数和文档。也有许多函数可以提供帮助。
- **设备错误：** 在某些情况下，某些内容可能无法移动到你认为的计算设备上！测试代码，周围有很多帮助。
- **CUDA 内存错误：** 总是发生的内存问题！只需将其视为审查所有代码的事项。
- **梯度问题：** 如果梯度停止变化，这可能是一个需要考虑的问题。

在所有这些情况下，采取小步前进。如果步子太大，会太困难。

### C.1 帮助解决问题的具体代码示例

以下是人们经常卡住的几个地方以及一些可以提供帮助的工具。

- 我如何从训练数据中提取结果？

因此，来自训练循环的模型和所有相关权重如下：

`model.parameters()` 显示权重，然后可以有 `.weight`、`.bias` 等，并可以检查和打印出来。

记住有时打印就是不起作用。如果是这种情况，可能有什么代码可以解决这个问题！

## 结语

希望你能将所有这些很好地利用——祝你一路顺风！
