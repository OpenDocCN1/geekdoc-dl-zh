

## YOLO v8 开发入门

从 YOLO v8 的基础用法到实现应用

边做边学！掌握实用技能！

![](img/527da0a1d869095819c703160cfdec4a_0_0.png)

作者：Joe

## 引言

感谢你选择这本书。

在本书中，我们将通过实际使用 YOLOv8 来学习。从基础开始，我们将逐步深入，学习如何使用 YOLOv8 构建实时目标检测应用。

通过深入体验和理解 YOLOv8，我希望能激发你创造出自己独特的应用。

![](img/527da0a1d869095819c703160cfdec4a_1_0.png)

将 YOLOv8 应用于免费素材

## 目录

引言

## 第 1 章：概述

- 1.1 前言
- 1.2 什么是 YOLO？
- 1.3 YOLOv8 许可证
- 1.4 本书要点

## 第 2 章：实现准备

- 2.1 环境
- 2.2 实现工作流程

## 第 3 章：实现步骤

- 第 3-1 章：设置 Python 虚拟环境
- 第 3-2 章：如何运行 YOLOv8
- 第 3-3 章：YOLOv8 的模式
- 第 3-4 章：YOLOv8 模型
- 第 3-5 章：使用 YOLOv8 进行预测
- 第 3-6 章：使用 YOLOv8 实现应用

### 第 4 章：总结

## 第 1 章：概述

### 1.1 前言

在本书中，你将学习 YOLOv8 的基础用法，并实现一个简单的 Python 应用，该应用利用 YOLOv8 实时检测的结果。

虽然市面上有大量讲解 YOLOv8 的指南，但深入探讨如何使用 YOLOv8 检测结果的却寥寥无几。然而，在商业场景中应用 YOLOv8 时，不仅执行目标检测至关重要，理解如何将这些检测结果集成到自定义应用中也被认为是关键所在。

在学习了 YOLOv8 的基本命令和用法后，本书将指导你如何检测网络摄像头捕获的实时视频中的目标，并实现一个利用这些检测结果的 Python 应用。

### 1.2 什么是 YOLO？

YOLO（You Only Look Once）是一种基于深度学习的算法，专为检测图像中的目标而设计。目标检测任务的目标是识别图像中的目标并确定其位置。YOLO 通过仅检查一次图像来完成此任务，使其能够快速高效地执行。这使其非常适合实时应用和视频处理。

![](img/527da0a1d869095819c703160cfdec4a_6_0.png)

#### YOLO 的特点

- 速度与精度的平衡
  YOLO 以极高的速度运行，使其能够实时进行目标检测。持续改进以在不牺牲速度的情况下实现高精度。
- 集成框架
  传统的目标检测系统通过多个步骤检测目标，先识别目标的候选区域，然后对每个区域应用分类器。YOLO 通过在单个网络中执行此过程，简化并加速了这一流程。
- 泛化能力
  YOLO 对背景错误具有鲁棒性，并且具有泛化能力，这意味着无论目标在图像中如何呈现，它都能进行检测。这得益于其同时执行目标检测和分类的集成方法。

#### YOLO 的工作原理

YOLO 将图像划分为网格，当网格单元包含目标的中心时，便检测该目标。每个单元预测目标类别和边界框（一个表示目标位置和大小的矩形）。此过程使用单个卷积神经网络（CNN）一次性完成，为每张图像预测类别概率、边界框坐标和目标性分数（边界框包含目标的概率）。

#### YOLO v8 的特点

“v8”版本于 2023 年 1 月发布，在撰写本书时（2024 年 2 月）是最新模型，与前代相比提供了增强的速度和精度。除了目标检测，它还可用于分割和图像分类。

![](img/527da0a1d869095819c703160cfdec4a_8_0.png)

来源：[YOLOv8 - GitHub](https://github.com/ultralytics/ultralytics)

### 1.3 YOLOv8 许可证

YOLOv8 的许可证是“GNU Affero 通用公共许可证 v3.0”。它允许免费商业使用，前提是满足某些条件，例如公开许可证、版权和来源。其作为开源软件的可用性也是其受欢迎的原因之一。

![](img/527da0a1d869095819c703160cfdec4a_9_0.png)

来源：[YOLOv8 许可证](https://github.com/ultralytics/ultralytics/blob/main/LICENSE)

### 1.4 本书要点

#### 从本书中你能学到什么

- YOLOv8 的基础用法
- 如何使用 YOLOv8 进行实时目标检测
- 如何利用实时检测结果
- 等等

#### 实际应用（示例）

- 检测特定物体以充当机械臂的“眼睛”
- 使用特定物体的检测作为加密密钥
- 利用特定物体的检测来触发解谜机制
- 等等

## 第 2 章：实现准备

### 2.1 环境

在本书中，我们将使用以下开发环境和工具：

#### 开发环境

操作系统：Windows 或 Mac
编辑器：任何你选择的文本编辑器（如 Sakura Editor、Visual Studio Code、CotEditor 等）
其他：网络摄像头（PC 内置或外接摄像头均可）

#### 工具

- Python（版本 3.7 或更高）
- ultralytics

#### 环境设置

如果尚未安装 Python（版本 3.7 或更高），你需要进行安装。
（如果已安装，可以跳过此步骤。）
（其他要求将在实现步骤中说明。）

- Python
  从 [Python 官方网站](https://www.python.org/downloads/) 的“Downloads”部分下载并安装该模块。

### 2.2 实现工作流程

在本书中，我们将按照以下顺序通过实现来学习：

1. 设置 Python 虚拟环境
2. 如何运行 YOLOv8
3. YOLOv8 的模式
4. YOLOv8 模型
5. 使用 YOLOv8 进行预测
6. 使用 YOLOv8 实现应用

“1”为你进行实现做好准备。

从“2”到“5”，你将通过执行 YOLO 命令来学习 YOLO 的基础用法。

在“6”中，你将使用 YOLO 实现一个应用。

*关于实现，我们推荐“抄写编码”，即手动输入代码而不是复制粘贴。动手并积极输入有助于加深理解，因此如果有时间，请进行抄写编码。

## 第 3 章：实现步骤

### 第 3-1 章：设置 Python 虚拟环境

我们将设置一个 Python 虚拟环境。

这次，我们将使用 Python 3.5 及更高版本自带的“venv”命令。如果你更喜欢其他环境，如“Anaconda”，请相应调整说明。

#### 对于 Windows 用户：

(1) 在任意位置创建一个用于开发的空文件夹。
（作者在桌面上创建了一个名为“yolo_study”的文件夹。）
（这将被称为“项目文件夹”。）

(2) 打开命令提示符。

(3) 使用以下命令移动到步骤 (1) 中创建的项目文件夹。
（方括号 [ ] 仅用于说明，执行命令时不需要。）

```
cd [在 (1) 中创建的项目文件夹的目录]
```

(4) 使用以下命令创建一个名为“env”的虚拟环境。

```
python -m venv env
```

将创建一个“env”文件夹。

(5) 使用以下命令激活虚拟环境。

```
.\env\Scripts\activate
```

(6) 使用以下命令安装本书中使用的包。

```
pip install ultralytics
```

“Ultralytics”是一个包含 YOLO 的 Python 库。

安装完成后，“yolo”命令将可用。

尝试运行“yolo”命令，看看是否有效。

```
yolo
```

如果你看到类似以下的命令描述，则表示成功。

```
Arguments received: ['yolo']. Ultralytics 'yolo' commands use the following syntax:

yolo TASK MODE ARGS

Where   TASK (optional) is one of ('detect', 'segment', 'classify', 'pose')
        MODE (required) is one of ('train', 'val', 'predict', 'export', 'track', 'benchmark')
        ARGS (optional) are any number of custom 'arg=value' pairs like 'imgsz=320'
```

## 第3-1章：环境设置

> 320' 覆盖默认值。
所有参数请参阅 https://docs.ultralytics.com/usage/cfg 或使用 'yolo cfg'
~ 已省略 ~

如果出现错误，可能是安装不正确。请检查错误信息，如有安装问题请重新安装。

*请保持命令提示符打开，因为我们将继续使用它。如果已关闭，请使用步骤(5)中的命令重新激活虚拟环境。

### 对于 Mac：

(1) 在任意位置创建一个空文件夹用于开发。
（作者在桌面上创建了一个名为 "yolo_study" 的文件夹。）
（这将被称为 "项目文件夹"。）

(2) 打开终端。

(3) 使用以下命令移动到步骤(1)中创建的项目文件夹。
（方括号 [ ] 仅用于说明，执行命令时不需要。）

```
cd [在(1)中创建的项目文件夹的目录]
```

(4) 使用以下命令创建一个名为 "env" 的虚拟环境。

```
python -m venv env
```

将创建一个 "env" 文件夹。

(5) 使用以下命令激活虚拟环境。

```
source env/bin/activate
```

(6) 使用以下命令安装本书中使用的包。

```
pip install ultralytics
```

"Ultralytics" 是一个包含 YOLO 的 Python 库。

安装完成后，"yolo" 命令将变得可用。

尝试运行 "yolo" 命令以查看是否正常工作。

```
yolo
```

如果看到如下所示的命令描述，则表示成功。

```
接收到的参数: ['yolo']。Ultralytics 'yolo' 命令使用以下语法：

yolo TASK MODE ARGS

其中   TASK（可选）是 ('detect', 'segment', 'classify', 'pose') 之一
        MODE（必需）是 ('train', 'val', 'predict', 'export', 'track', 'benchmark') 之一
        ARGS（可选）是任意数量的自定义 'arg=value' 对，如 'imgsz=320'，用于覆盖默认值。
        所有参数请参阅 https://docs.ultralytics.com/usage/cfg 或使用 'yolo cfg'
~ 已省略 ~
```

如果出现错误，可能是安装不正确。请检查错误信息，如有安装问题请重新安装。

*请保持终端打开，因为我们将继续使用它。如果已关闭，请使用步骤(5)中的命令重新激活虚拟环境。

### （补充）什么是 "pip" 命令？

"pip" 是 Python 的包管理系统，用于从 Python 包索引 (PyPI) 安装、卸载和管理包。pip 默认包含在 Python 3.4 及更高版本中。使用 pip，开发者可以轻松找到并安装世界各地人们创建的 Python 库和工具，从而简化项目依赖的管理。

#### 基本命令

```
pip install <package>
```

安装指定的包。依赖项也会自动解析并安装。

```
pip uninstall <package>
```

卸载指定的包。

```
pip list
```

显示已安装包的列表。

```
pip show <package>
```

显示指定包的信息。

```
pip install --upgrade pip
```

将 pip 本身升级到最新版本。

本章到此结束。

接下来，我们将开始讲解 YOLO。

## 第3-2章：如何运行 YOLOv8

从本章到第3-5章，我们将学习 YOLOv8 的基本用法及其功能。

本讲解基于以下官方文档：

（参考）
[ultralytics - GitHub](https://github.com/ultralytics/ultralytics)
[YOLOv8 文档](https://docs.ultralytics.com/)

在本章中，我们将学习如何执行 YOLOv8。

运行 YOLOv8 有两种方式：通过命令行界面 (CLI) 和使用 Python。CLI 方法涉及直接使用 "yolo" 命令，而 Python 方法涉及通过 Python 程序执行 YOLO。

让我们尝试以两种格式执行一个简单的对象检测。

首先，对于 CLI 格式，在项目文件夹（“项目文件夹”是第3-1章(1)中创建的文件夹）的命令提示符（终端）中输入并执行以下命令：

```
yolo predict model=yolov8n.pt source='https://ultralytics.com/images/bus.jpg'
```

*我们将在第3-5章解释每个参数。

第一次运行可能需要一些时间，因为需要下载模型等。执行完成后，原始文件 "bus.jpg" 将直接保存在项目文件夹下，预测结果将保存在 "runs/detect/predict/bus.jpg" 中，如下所示。

![](img/527da0a1d869095819c703160cfdec4a_26_0.png)

接下来，让我们也尝试一下 Python 格式。

在项目文件夹下创建一个名为 "yolo_test.py" 的文件。

+   - yolo_test.py

```
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n.pt")

#### 执行预测
results = model.predict(source="https://ultralytics.com/images/bus.jpg", save=True)
```

从命令提示符（终端）执行 "yolo_test.py"。

```
python yolo_test.py
```

与通过 CLI 获得的预测结果类似的结果将保存在 "runs/detect/predict2/bus.jpg" 中（"predict2" 中的 "2" 随每次运行而增加）。

![](img/527da0a1d869095819c703160cfdec4a_28_0.png)

因此，有两种执行模式：通过命令行 (CLI) 和通过 Python。

CLI 模式允许方便地执行，而 Python 模式可以集成到 Python 程序中以实现更复杂的用途。

CLI 和 Python 模式都可以使用类似的参数，因此使用任一方法可以利用的 YOLOv8 功能没有差异。

但是，在操作使用 YOLOv8 执行结果的程序时，Python 模式（允许通过 "results =" 直接接收结果）被认为更可取。（在 CLI 模式下，结果输出到标准输出，与 Python 模式相比提供的信息较少。）

假设要集成到应用程序中，本书将从这里开始重点讲解特定于 Python 模式的内容。

## 第3-3章：YOLOv8 的模式

在本章中，我们将学习 YOLOv8 的模式。

YOLOv8 有六种可用的执行模式。

| 编号 | 模式 | 描述 |
|---|---|---|
| 1 | 训练 (Train) | 使用原始数据集训练 YOLOv8 模型 |
| 2 | 验证 (Val) | 训练后验证 YOLOv8 模型 |
| 3 | 预测 (Predict) | 使用 YOLOv8 模型对图像和视频进行预测 |
| 4 | 导出 (Export) | 将 YOLOv8 模型转换为不同的格式 |
| 5 | 追踪 (Track) | 使用 YOLOv8 模型实时追踪对象 |
| 6 | 基准测试 (Benchmark) | 测量 YOLOv8 模型的速度和准确性 |

下面，我们将为每种模式提供具体的解释和示例代码。

请注意，本章中的示例代码仅供参考，最好只有有空闲时间的人尝试运行它们。

### 1 . 训练模式 (Train Mode)

此模式用于使用自定义数据训练 YOLOv8。

如果您有业务或研究中想要检测的特定对象，可以准备训练数据并使用此模式训练 YOLOv8。

例如，要使用 COCO 数据集进行训练，您将使用如下所示的 Python 程序。（注意：以下命令可能需要相当长的时间，具体取决于您的机器规格。）

```
from ultralytics import YOLO

#### 加载模型
model = YOLO('yolov8n.pt')

#### 训练模型
model.train(data='coco128.yaml', epochs=100, imgsz=640)
```

### 2 . 验证模式 (Val Mode)

此模式用于在训练后验证 YOLOv8 模型。

例如，要验证 "yolov8n.pt" 模型，您将使用如下所示的 Python 程序。（注意：此命令也可能需要相当长的时间，具体取决于您的机器规格。）

```
from ultralytics import YOLO

#### 加载模型
model = YOLO('yolov8n.pt')

#### 评估模型
metrics = model.val()
```

### 3 . 预测模式 (Predict Mode)

这本质上是 YOLO 的主要功能，您输入图像或视频并使用 YOLOv8 模型执行对象检测。详细信息将在“第3-5步”中解释。

作为示例程序，也在“第3-2步”中介绍过，如下所示：

```
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n.pt")

#### 执行预测
results = model.predict(source="https://ultralytics.com/images/bus.jpg", save=True)
```

顺便说一下，"model.predict" 中的 ".predict" 可以省略。但是，为了清晰起见，本书将不会省略 ".predict"。

### 4. 导出模式

此模式将 YOLOv8 模型转换为其他格式。

YOLOv8 模型以 ".pt" 文件格式提供，该格式由 PyTorch 库使用。虽然在 Python 中使用它没有问题，但将其转换为更通用的格式（如 ".onnx"）可以更轻松地在其他编程语言或环境中使用。

例如，要将 "yolov8n.pt" 文件转换为 ".onnx" 格式，您需要使用以下 Python 程序：

```
from ultralytics import YOLO

#### 加载模型
model = YOLO('yolov8n.pt')

#### 转换模型
model.export(format='onnx')
```

### 5. 追踪模式

此模式用于追踪对象。

它识别 YOLO 检测到的对象的位置和类别，并分配一个唯一的 ID 来追踪它们。

例如，要将其应用于 "Ultralytics" 的 YouTube 视频，您需要使用以下 Python 程序：

```
from ultralytics import YOLO

#### 加载模型
model = YOLO('yolov8n.pt')  # 加载官方检测模型

#### 使用模型进行追踪
results = model.track(source="https://youtu.be/Zgi9g1ksQHc", show=True)
```

检测到的对象会被分配一个 "id"，这样您就可以看到同一个 ID 在对象移动时保持不变。（似乎当画面变化时，同一个人可能会被分配不同的 ID。）

![](img/527da0a1d869095819c703160cfdec4a_36_0.png)

（补充）

如果出现指示 "lap" 未安装的错误，请在命令提示符（终端）中输入并执行以下命令以安装 "lap"：

```
pip install lap
```

如果上述命令导致错误，请从 PyPI 下载 "lap" 并安装。

- 下载和安装 "lap" 的步骤：
  1. 打开从 PyPI [下载 lap 文件](https://pypi.org/project/lap/) 的页面。
  2. 点击下载 "lap-0.4.0.tar.gz"。
  3. 将 "lap-0.4.0.tar.gz" 移动到项目文件夹下的 "env" 文件夹。
  4. 在命令提示符（终端）中输入并执行以下命令以安装 "lap"：

```
python -m pip install ./env/lap-0.4.0.tar.gz
```

### 6. 基准测试模式

此模式测量 YOLOv8 模型的速度和准确性。

例如，要在 CPU 上验证 "yolov8n.pt" 模型，您需要使用以下 Python 程序。（注意：根据您的机器规格，此命令也可能需要相当长的时间。）

```
from ultralytics.yolo.utils.benchmarks import benchmark

#### 基准测试
benchmark(model='yolov8n.pt', imgsz=640, device='cpu')
```

一个 "benchmarks.log" 文件将直接保存在项目文件夹下，其中包含测量结果。如果指定了无效格式，执行期间将显示错误，并且日志文件将显示 "Status" 为 "×"。

## 第 3-4 章：YOLOv8 模型

在本章中，我们将了解 YOLOv8 的模型。

YOLOv8 提供四种主要类型的模型。

| 编号 | 模型 | 描述 |
|---|---|---|
| 1 | 检测 | 目标检测。识别对象的位置。 |
| 2 | 分割 | 实例分割。识别对象的形状。 |
| 3 | 分类 | 图像分类。将图像内容分类为单一类别。 |
| 4 | 姿态 | 姿态估计。识别人的姿势。 |

我们将依次用示例程序进行解释。

请注意，如果您想运行任何示例程序，您应该修改 "yolo_test.py" 文件并在命令提示符（终端）中执行以下命令：

```
python yolo_test.py
```

### 1. 检测模型

此模型检测对象并用框将其包围，以指示对象的大小。

作为示例程序（在第 3-2 章中也已介绍），它将是这样的：

- yolo_test.py

```
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n.pt")

#### 执行预测
results = model.predict(source="https://ultralytics.com/images/bus.jpg", save=True)
```

结果将保存在项目文件夹下的 "runs/detect/predict[n]/bus.jpg" 中。（[n] 根据执行次数而变化。对于第三次执行，它将是 "3"。）

![](img/527da0a1d869095819c703160cfdec4a_41_0.png)

### 2. 分割模型

此模型比检测模型更详细地检测对象，识别对象的形状。作为示例程序，它将是这样的：

- yolo_test.py

```
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n-seg.pt")

#### 执行预测
results = model.predict(source="https://ultralytics.com/images/bus.jpg", save=True)
```

结果将保存在项目文件夹下的 "runs/segment/predict/bus.jpg" 中，每个对象根据其形状进行颜色编码。

![](img/527da0a1d869095819c703160cfdec4a_43_0.png)

### 3. 分类模型

这是一种更简单的识别方法，将图像内容分类为单一类别。

作为示例程序，它将是这样的：

- yolo_test.py

```
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n-cls.pt")

#### 执行预测
results = model.predict(source="https://ultralytics.com/images/bus.jpg", save=True)
```

结果将保存在项目文件夹下的 "runs/classify/predict/bus.jpg" 中，标签和分数显示在图像顶部，用于拍摄到的主要对象。

![](img/527da0a1d869095819c703160cfdec4a_45_0.png)

### 4. 姿态模型

此模型有点不同；它识别人的姿势。检测关节、地标和其他特征点以理解人的姿势。

作为示例程序，它将是这样的：

- yolo_test.py

```
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n-pose.pt")

#### 执行预测
results = model.predict(source="https://ultralytics.com/images/bus.jpg", save=True)
```

结果将保存在项目文件夹下的 "runs/pose/predict/bus.jpg" 中，点和线绘制在人身上，显示识别出的姿势。身体部位用颜色编码以示清晰：头部为绿色，手臂为蓝色，躯干为粉色，腿部为橙色，识别准确。

![](img/527da0a1d869095819c703160cfdec4a_47_0.png)

到目前为止，我们一直在使用 "yolov8n....pt" 模型，但根据识别速度和准确性，有不同的模型文件可供选择。

| 模型 | 尺寸（像素） | mAPval 50-95 | 速度 CPU ONNX (ms) | 速度 A100 TensorRT (ms) | 参数量 (M) | FLOPs (B) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| YOLOv8n | 640 | 37.3 | 80.4 | 0.99 | 3.2 | 8.7 |
| YOLOv8s | 640 | 44.9 | 128.4 | 1.20 | 11.2 | 28.6 |
| YOLOv8m | 640 | 50.2 | 234.7 | 1.83 | 25.9 | 78.9 |
| YOLOv8l | 640 | 52.9 | 375.2 | 2.39 | 43.7 | 165.2 |
| YOLOv8x | 640 | 53.9 | 479.1 | 3.53 | 68.2 | 257.8 |

来源：[ultralytics - GitHub - 模型](https://github.com/ultralytics/ultralytics)

"yolov8n....pt" 模型是最快和最轻量的。

根据您的机器规格以及您的业务或研究所需的检测精度和速度，选择最佳模型。

## 第 3-5 章：YOLOv8 的预测

在本章中，我们将深入探讨 YOLOv8 的 "预测" 模式。

### 参数

在 YOLOv8 的 "预测" 模式中，可以通过更改参数进行各种调整。可用的参数范围很广，如下所列。

| 编号 | 参数 | 默认值 | 描述 |
|---|---|---|---|
| 1 | source | 'ultralytics/assets' | 指定图像或视频的目录，或摄像头等。 |
| 2 | conf | 0.25 | 目标检测置信度分数的阈值 |
| 3 | iou | 0.7 | 非极大值抑制 (NMS) 的 IoU 阈值 |
| 4 | half | False | 使用半精度 (FP16) |
| 5 | device | None | 执行设备（例如，cpu） |
| 6 | show | False | 如果可能，显示结果 |
| 7 | save | False | 保存包含结果的图像 |
| 8 | save_txt | False | 将结果保存为 .txt 文件 |
| 9 | save_conf | False | 保存带有置信度分数的结果 |
| 10 | save_crop | False | 保存带有结果的裁剪图像 |
| 11 | hide_labels | False | 隐藏标签 |
| 12 | hide_conf | False | 隐藏置信度分数 |
| 13 | max_det | 300 | 每张图像的最大检测数 |
| 14 | vid_stride | False | 视频帧率步长 |
| 15 | line_width | None | 边界框的线宽（如果为 None，则根据图像大小调整） |
| 16 | visualize | False | 可视化模型特征 |
| 17 | augment | False | 对预测源应用图像增强 |
| 18 | agnostic_nms | False | 类别无关的 NMS |
| 19 | retina_masks | False | 使用高分辨率分割掩码 |
| 20 | classes | None | 按类别过滤结果 |
| 21 | boxes | True | 在分割预测中显示框 |
| 22 | stream | False | 执行流式传输 |

参考：[ultralytics - Predict - Arguments](https://github.com/ultralytics/ultralytics/blob/main/docs/en/modes/predict.md#arguments)

由于参数数量众多，我们将挑选并解释一些具有代表性的参数。

### 1. source

指定 YOLOv8 要识别的图像、视频或摄像头。

到目前为止，我们已经指定了图像文件和 YouTube 视频的 URL，但正如这里提到的，可以输入各种格式，例如视频文件、截图和 OpenCV（一个开源图像处理库）。

例如，使用网络摄像头时，代码如下：

- yolo_test.py

```python
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n.pt")

#### 执行预测
results = model.predict(source=0, show=True)
```

※ "source=0" 中的 "0" 可能因环境而异，因此如果 "0" 不起作用，请尝试将数字更改为 "1"、"2" 等，以检查网络摄像头是否工作。
※ 如果出现询问摄像头权限的对话框，请授予权限。
※ 在 "source=0" 中可以省略 "source="，但为了清晰起见，本书将不会省略 "source="。

![](img/527da0a1d869095819c703160cfdec4a_53_0.png)

使用网络摄像头进行实时目标检测的图像

按 "q" 键停止。

通过将 "yolov8n.pt" 更改为 "yolov8n-seg.pt"，可以使用网络摄像头执行实时分割。

![](img/527da0a1d869095819c703160cfdec4a_53_1.png)

使用网络摄像头进行实时分割的图像

### 2. conf

设置显示检测到的目标的边界框的置信度分数阈值（置信度分数是显示在框顶部的数字）。默认值为 "0.25"，意味着如果分数高于 "0.25"，则认为目标被检测到。让我们尝试将其更改为 "0.5" 并执行。

- yolo_test.py

```python
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n.pt")

#### 执行预测
results = model.predict(source="https://ultralytics.com/images/bus.jpg", save=True, conf=0.5)
```

结果将保存在项目文件夹下的 "runs/detect/predict[n]/bus.jpg" 中。左下角的 "person" 和左上角的 "stop sign"，其分数低于 "0.5"，将不再显示。

![](img/527da0a1d869095819c703160cfdec4a_55_0.png)

### 6. show

使用网络摄像头等设备时，设置 "show=True" 会在屏幕上显示目标检测过程。例如，使用 "show=False" 执行 "1. source" 中显示的源代码，将运行网络摄像头，但屏幕上不会显示任何内容。

### 7. save

设置 "save=True" 会将预测结果作为图像或视频文件保存在 "runs" 文件夹中。到目前为止，我们已经使用 "save=True" 执行了多个命令。

### 11. hide_labels

设置 "hide_labels=True" 将隐藏标签。执行此操作将只显示边界框，不显示任何标签。

![](img/527da0a1d869095819c703160cfdec4a_57_0.png)

### 12. hide_conf

设置 "hide_conf=True" 将隐藏置信度分数。执行此操作将只显示标签和边界框，不显示置信度分数。

![](img/527da0a1d869095819c703160cfdec4a_58_0.png)

### 13. max_det

指定每张图像的最大检测数量。默认值为 "300"，允许同时检测最多 300 个目标。如果需要一次性检测大量目标，例如在人群检测中，请增加此值。

### 15. line_width

调整边界框线条的宽度。例如，设置 "line_width=1" 将使线条更细。

![](img/527da0a1d869095819c703160cfdec4a_60_0.png)

### 21. boxes

设置 "boxes=False" 将隐藏边界框。这用于例如，当您希望保持屏幕上的显示不变，同时仅获取预测结果时。

![](img/527da0a1d869095819c703160cfdec4a_61_0.png)

### 2.2. stream

设置 "stream=True" 启用流式传输。这用于您希望实时处理并获取预测结果时。

### • 预测结果

接下来，让我们检查可以获得哪些预测结果。

总结一下，可以获得以下信息：

| 编号 | 预测结果 | 模型 | 描述 |
|---|---|---|---|
| 1 | Results.boxes | 检测 | 与边界框相关 |
| 2 | Results.masks | 分割 | 与掩码相关 |
| 3 | Results.probs | 分类 | 与类别概率相关 |
| 4 | Results.orig_img | 所有 | 加载到内存中的原始图像 |
| 5 | Results.path | 所有 | 输入图像的路径 |

参考：[ultralytics - Predict - Working with Results](https://docs.ultralytics.com/modes/predict/#working-with-results)

对于 1-3，可以为每个模型获取预测结果，而 4 和 5 是通用项。

让我们更详细地分解典型的 "Results.boxes"。

从 "Results.boxes" 中，可以具体获取以下值：

| 编号 | Results.boxes | 描述 |
|---|---|---|
| 1 | boxes.xyxy | xyxy 格式的边界框坐标 |
| 2 | boxes.xywh | xywh 格式的边界框坐标 |
| 3 | boxes.xyxyn | xyxyn 格式的边界框坐标 |
| 4 | boxes.xywhn | xywhn 格式的边界框坐标 |
| 5 | boxes.conf | 置信度分数 |
| 6 | boxes.cls | 类别 |
| 7 | boxes.data | 边界框数据（第 1、5、6 项的张量） |

参考：[ultralytics - Predict - Properties and conversions](https://docs.ultralytics.com/modes/predict/#boxes)

可以看到，获取了边界框的坐标和预测结果的值。

关于 "class"，由于 YOLOv8 是在 COCO 数据集上训练的，它对应于 COCO 数据集的 "# Classes" 中列出的 80 种类型。

现在，让我们实际运行并检查。目前，让我们转储 "Results.boxes" 中的所有内容。

- yolo_test.py

```python
from ultralytics import YOLO

#### 加载模型
model = YOLO("yolov8n.pt")

#### 执行预测
results = model.predict(source="https://ultralytics.com/images/bus.jpg", save=True)

for result in results:
    print(result.boxes)
```

以下输出将显示在命令提示符（终端）中。由于检测到六个对象，因此输出为六个元素的张量。

```
~ 省略 ~

cls: tensor([ 5., 0., 0., 0., 11., 0.])
conf: tensor([0.8705, 0.8690, 0.8536, 0.8193, 0.3461, 0.3013])
data: tensor([[1.7286e+01, 2.3059e+02, 8.0152e+02, 7.6841e+02, 8.7055e-01, 5.0000e+00],
        [4.8739e+01, 3.9926e+02, 2.4450e+02, 9.0250e+02, 8.6898e-01, 0.0000e+00],
        [6.7027e+02, 3.8028e+02, 8.0986e+02, 8.7569e+02, 8.5360e-01, 0.0000e+00],
        [2.2139e+02, 4.0579e+02, 3.4472e+02, 8.5739e+02, 8.1931e-01, 0.0000e+00],
        [6.4347e-02, 2.5464e+02, 3.2288e+01, 3.2504e+02, 3.4607e-01, 1.1000e+01],
        [0.0000e+00, 5.5101e+02, 6.7105e+01, 8.7394e+02, 3.0129e-01, 0.0000e+00]])
```

~ 省略 ~

```
xywh: tensor([[409.4020, 499.4990, 784.2325, 537.8136],
       [146.6206, 650.8826, 195.7623, 503.2372],
       [740.0637, 627.9874, 139.5888, 495.4068],
       [283.0555, 631.5919, 123.3234, 451.6003],
       [ 16.1764, 289.8419, 32.2241, 70.3949],
       [ 33.5525, 712.4718, 67.1049, 322.9276]])
```

```
xywhn: tensor([[0.5054, 0.4625, 0.9682, 0.4980],
       [0.1810, 0.6027, 0.2417, 0.4660],
       [0.9137, 0.5815, 0.1723, 0.4587],
       [0.3495, 0.5848, 0.1523, 0.4181],
       [0.0200, 0.2684, 0.0398, 0.0652],
       [0.0414, 0.6597, 0.0828, 0.2990]])
```

```
xyxy: tensor([[1.7286e+01, 2.3059e+02, 8.0152e+02, 7.6841e+02],
       [4.8739e+01, 3.9926e+02, 2.4450e+02, 9.0250e+02],
       [6.7027e+02, 3.8028e+02, 8.0986e+02, 8.7569e+02],
       [2.2139e+02, 4.0579e+02, 3.4472e+02, 8.5739e+02],
       [6.4347e-02, 2.5464e+02, 3.2288e+01, 3.2504e+02],
       [0.0000e+00, 5.5101e+02, 6.7105e+01, 8.7394e+02]])
```

```
xyxyn: tensor([[2.1340e-02, 2.1351e-01, 9.8953e-01, 7.1149e-01],
       [6.0172e-02, 3.6969e-01, 3.0185e-01, 8.3565e-01],
       [8.2749e-01, 3.5211e-01, 9.9982e-01, 8.1082e-01],
       [2.7333e-01, 3.7573e-01, 4.2558e-01, 7.9388e-01],
       [7.9441e-05, 2.3578e-01, 3.9862e-02, 3.0096e-01],
       [0.0000e+00, 5.1019e-01, 8.2846e-02, 8.0920e-01]])
```

"cls: tensor([ 5., 0., 0., 0., 11., 0.])" 对应于前面提到的 COCO 数据集中的 "# Classes"，其中 "5" 是 "bus"，"0" 是 "person"，"11" 是 "stop sign"。

"conf: tensor([0.8705, 0.8690, 0.8536, 0.8193, 0.3461, 0.3013])" 表示每个检测的置信度分数。

输出了其他信息，例如坐标。

因此，我们可以看到 YOLOv8 的预测结果可以全面获取。

当将预测结果集成到应用程序中时，例如，可以创建诸如“当使用 'cls' 检测到公交车时执行 xx”或“当根据 'xyxy' 坐标在左上角检测到目标时执行 yy”之类的流程。它似乎非常通用。

## 第3-6章：使用YOLOv8实现应用程序

在本章中，我们将实现一个利用YOLOv8预测结果的简单Python应用程序。这里，我们将创建一个当YOLOv8检测到“杯子”时显示消息的应用。由于我们希望修改摄像头图像，我们将使用OpenCV（一个开源图像处理库）进行实时图像处理。（OpenCV 4.5及更高版本的许可证是Apache License 2.0。）现在，让我们开始吧。

(1) 如果尚未安装OpenCV，请安装它。（通常随“ultralytics”一起安装。）

- 要检查安装情况，请在命令提示符（终端）中执行以下命令：

```
pip list
```

→ 如果列出了“opencv-python”，则表示已安装。

- 如果未安装，请执行以下命令进行安装：

```
pip install opencv-python
```

(2) 在项目文件夹下添加一个空的“yolo_app.py”文件。

(3) 创建一个使用OpenCV操作网络摄像头的过程。在“yolo_app.py”文件中写入以下内容：

- yolo_app.py（新建）

```python
import cv2

### Start capturing from the camera
cap = cv2.VideoCapture(0) # "0" may need to be changed depending on the environment

while True:
    # Read image from the camera
    ret, frame = cap.read()

    # Display the image
    cv2.imshow('frame',frame)

    # Wait for key input
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

### Release the capture
cap.release()

### Close all windows
cv2.destroyAllWindows()
```

“cap = cv2.VideoCapture(0)” - “0”可能因环境而异，因此如果“0”不起作用，请尝试将数字更改为“1”、“2”等，以检查网络摄像头是否工作。

(4) 尝试执行它。

在命令提示符（终端）中输入以下内容并执行：

```
python yolo_app.py
```

如果显示了网络摄像头图像，则表示成功。

按“q”键停止。

(5) 修改它以使用YOLOv8检测对象。

按如下方式更改“yolo_app.py”。（更改处标有“ ★★ 已添加 ★★ ”和“ ★★ 已更改 ★★ ”。）

- yolo_app.py（已修改）

```python
import cv2
from ultralytics import YOLO # ★★ 已添加 ★★

### Start capturing from the camera
cap = cv2.VideoCapture(0) # "0" may need to be changed depending on the environment

### Load the model ★★ 已添加 ★★
model = YOLO("yolov8n.pt")

while True:
    # Read image from the camera
    ret, frame = cap.read()

    # Execute the prediction ★★ 已添加 ★★
    results = model.predict(source=frame, show=True)

    # Display the image ★★ 已更改 ★★
    # cv2.imshow( ‘frame',frame)

    # Wait for key input
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

### Release the capture
cap.release()

### Close all windows
cv2.destroyAllWindows()
```

“results = model.predict(source=frame, show=True)” - 这里，使用OpenCV获取的摄像头捕获被传递给YOLOv8。

(6) 再次尝试执行。

确保“cap = cv2.VideoCapture(0)”已根据您的环境正确修改，然后在命令提示符（终端）中输入以下内容并执行：

```
python yolo_app.py
```

如果YOLOv8的目标检测框显示在网络摄像头图像上，则表示成功。

![](img/527da0a1d869095819c703160cfdec4a_75_0.png)

使用网络摄像头进行实时目标检测的图像

(7) 添加一个在摄像头图像中显示消息的过程。

按如下方式修改“yolo_app.py”。（更改处标有“ ★★ 已添加 ★★ ”。）

- yolo_app.py（已修改）

```python
import cv2
from ultralytics import YOLO

### Start capturing from the camera
cap = cv2.VideoCapture(0) # "0" may need to be changed depending on the environment

### Load the model
model = YOLO("yolov8n.pt")

### Set a message ★★ 已添加 ★★
message = "Please give me a cup."

while True:
    # Read image from the camera
    ret, frame = cap.read()

    # Display the message ★★ 已添加 ★★
    cv2.putText(frame, message, (50, 50), cv2.FONT_HERSHEY_SIMPLEX, 2, (0, 255, 0), 3)

    # Display the image
    # cv2.imshow('frame',frame)

    # Execute the prediction
    results = model.predict(source=frame, show=True)

    # Wait for key input
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

### Release the capture
cap.release()

### Close all windows
cv2.destroyAllWindows()
```

消息“Please give me a cup.”将显示在摄像头图像的左上角。“cv2.putText(frame, message, (50, 50), cv2.FONT_HERSHEY_SIMPLEX, 2, (0, 255, 0), 3)” - 参数含义如下：

- (50, 50)：显示的位置坐标
- cv2.FONT_HERSHEY_SIMPLEX：字体
- 2：字体大小
- (0, 255, 0)：字体颜色
- 3：字体粗细

如果由于您的环境导致文本溢出等问题，请调整上述值。

(8) 添加一个当检测到“杯子”时显示新消息的过程。

按如下方式修改“yolo_app.py”。（更改处标有“ ★★ 已添加 ★★ ”。）

- yolo_app.py（已修改）

```python
import cv2
from ultralytics import YOLO

### Start capturing from the camera
cap = cv2.VideoCapture(0) # "0" may need to be changed depending on the environment

### Load the model
model = YOLO("yolov8n.pt")

### Set a message
message = "Please give me a cup."

### Cup detection flag ★★ 已添加 ★★
cup_flg = False

### Cup ID ★★ 已添加 ★★
CUP_ID = 41

while True:
    # Read image from the camera
    ret, frame = cap.read()

    # Display the message
    cv2.putText(frame, message, (50, 50), cv2.FONT_HERSHEY_SIMPLEX, 2, (0, 255, 0), 3)

    # If a cup is detected, display the message ★★ 已添加 ★★
    if cup_flg:
        cv2.putText(frame, 'Thank you!', (50, 120), cv2.FONT_HERSHEY_SIMPLEX, 2, (0, 0, 255), 3)

    # Display the image
    # cv2.imshow('frame',frame)

    # Execute the prediction
    results = model.predict(source=frame, show=True)

    # Get prediction results ★★ 已添加 ★★
    for result in results:
        for cls in result.boxes.cls:
            cls_num = int(cls.item())
            print(cls_num)

            # If a cup is detected, set the flag to True ★★ 已添加 ★★
            if (cls_num == CUP_ID):
                cup_flg = True

    # Wait for key input
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

### Release the capture
cap.release()

### Close all windows
cv2.destroyAllWindows()
```

当检测到“杯子”时，“cup_flg”被设置为“True”，并显示消息“Thank you!”。很简单。

“CUP_ID”设置为“41”，因为在COCO数据集中“杯子”是“41”。

(9) 完成了。让我们执行它。

在命令提示符（终端）中输入以下内容并执行：

```
python yolo_app.py
```

尝试将杯子举到网络摄像头前。如果检测到杯子时显示消息“Thank you!”（屏幕左上角的红色文本），则表示成功。

![](img/527da0a1d869095819c703160cfdec4a_81_0.png)

↓ 检测到“杯子”

![](img/527da0a1d869095819c703160cfdec4a_82_0.png)

屏幕左上角的红色文本“Thank you!”

这次，我们简单地创建了一个当检测到“杯子”时显示消息的应用程序。

虽然这次我们只使用了特定对象的检测结果，但将其与坐标信息结合或使用多个对象的检测结果，可以使其适用于各种场景。

例如，可以考虑以下情况：

## 实际应用（示例）（重申）

- 使用检测到的特定对象作为机械臂的眼睛
- 使用特定对象的检测作为加密密钥的密钥
- 使用特定对象的检测来触发解谜机制

等等

本章到此结束。

## 第4章：总结

做得好。

我希望这能成为所有读者使用YOLOv8创建自己应用程序的起点。

此外，如果您有任何问题或反馈，我将非常感激您能留下评论。

## YOLO v8 开发入门

从 YOLO v8 的基础用法到实现应用

第一版发布于 2024 年 3 月 1 日

作者：Joe