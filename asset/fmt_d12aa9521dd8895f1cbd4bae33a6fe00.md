
让我们从 Keras 示例开始。我们只包含代码的相关部分，而不是完整示例，正如我们在*第 5 章*中讨论的那样。更具体地说，我们将重点关注`train_model(model, epochs=5)`函数，该函数接受预训练模型和训练轮数作为参数。以下是函数体（请注意，实际实现有缩进）：

> **初始化 TensorBoard**

此示例假设 TB 已初始化并正在运行（即使不可用，代码也能运行）。我们不会包含 TB 的初始化，因为它因环境而异。但是，它包含在此示例的 Jupyter Notebook 中。

请按照以下步骤操作：

1. 首先，我们将使用 Adam 优化器、二元交叉熵损失和准确率跟踪来配置预训练 Keras 模型的训练：

```python
model.compile(
    optimizer=tf.keras.optimizers.Adam(
        learning_rate=0.0001),
    loss='categorical_crossentropy',
    metrics=['accuracy'])
```

2. 接下来，我们将添加特殊的`tensorboard_callback`，它实现了 TB 连接：

```python
tensorboard_callback = tf.keras.callbacks.TensorBoard(
    log_dir='logs/tb/' + datetime.datetime.now().
    strftime('%Y%m%d-%H%M%S'),
    update_freq='epoch',
    histogram_freq=1,
    write_graph=True,
    write_images=True,
    write_steps_per_second=True,
    profile_batch=0,
    embeddings_freq=0)
```

回调参数如下：

- `log_dir`：这指示`tensorboard_callback`将日志文件写入一个带有唯一时间戳的文件夹，即`'logs/tb/' + datetime.datetime.now().strftime('%Y%m%d-%H%M%S')`，位于主`'logs/tb/'`文件夹中。TB 将同时选取`'logs/tb/'`下的所有训练文件夹，并在其 UI 中将它们显示为唯一的训练实例。

- `update_freq=1`：每个轮次更新一次日志文件。

- `histogram_freq=1`：每个轮次计算一次权重直方图。

- `write_graph=True`：生成神经网络架构的图可视化。

- `write_images=True`：将模型权重可视化为图像。

- `write_steps_per_second=True`：记录每秒的训练步数。

- `profile_batch=1`：分析第一个批次以采样其计算特性。

- `embeddings_freq=0`：嵌入层可视化的频率（以轮次为单位）（我们没有嵌入层，因此默认禁用）。

3. 最后，我们将使用`model.fit`方法运行训练：

```python
steps_per_epoch=metadata.splits['train'].num_examples // BATCH_SIZE
validation_steps=metadata.splits['test'].num_examples // BATCH_SIZE

model.fit(
    train_batches,
    epochs=epochs,
    validation_data=test_batches,
    callbacks=[tensorboard_callback],
    steps_per_epoch=steps_per_epoch,
    validation_steps=validation_steps)
```

我们将`tensorboard_callback`添加到模型回调列表中。训练过程会为各种训练事件通知每个回调：训练开始、训练结束、测试开始、测试结束、轮次开始、轮次结束、批次开始和批次结束。反过来，`tensorboard_callback`根据其配置和当前事件更新日志文件。

TB UI 显示日志文件中的所有信息。虽然它太复杂无法在此包含，但我们仍然可以展示一个包含准确率的片段：

![](img/5f071b2e626bf363c4b0bd4a6b06a2f5_330_0.png)

| 名称 | 平滑值 | 值 | 步数 | 时间 | 相对时间 |
|---|---|---|---|---|---|
| 20230924-022836/train | 0.774 | 0.774 | 4 | 2023年9月24日，05:31:03 | 1分50秒 |
| 20230924-022836/validation | 0.8229 | 0.8229 | 4 | 2023年9月24日，05:31:03 | 1分50秒 |
| 20230924-023106/train | 0.9352 | 0.9352 | 4 | 2023年9月24日，05:34:06 | 2分10秒 |
| 20230924-023106/validation | 0.9181 | 0.9181 | 4 | 2023年9月24日，05:34:06 | 2分10秒 |

图 10.3 – TB UI 中的准确率

这里，TB 显示了四个不同实验的准确率——特征工程的训练/测试和微调的训练/测试。

接下来，让我们看看 PyTorch 如何与 TB 集成。它提供了一个特殊的`torch.utils.tensorboard.SummaryWriter`类，该类直接将条目写入`log_dir`文件夹中的事件日志文件，供 TB 使用。它遵循与 Keras 相同的原则。`SummaryWriter`的高级 API 允许我们在`log_dir`中创建一个事件文件，并异步向其添加内容。与 Keras 的主要区别在于，我们负责添加内容，而不是由自动化的事件监听器来完成。让我们看看这在实践中是如何工作的。与 Keras 一样，我们将使用*第 5 章*中的计算机视觉迁移学习示例。我们只关注相关部分，但您可以在本书 GitHub 仓库的 Jupyter Notebook 中看到完整示例。

首先，我们将为特征提取器微调模式初始化两个`SummaryWriter`实例。我们在哪里执行此操作并不重要，只要在开始使用它们之前完成即可。与 Keras 一样，每个训练实例在`'logs/tb/'`下都有一个带有唯一时间戳的文件夹（我们只显示一个初始化，因为它们是相同的）：

```python
import datetime
from torch.utils.tensorboard import SummaryWriter
writer = SummaryWriter(
    log_dir='logs/tb/' + datetime.datetime.now().strftime('%Y%m%d-%H%M%S'))
```

为了清晰起见，我们将包含 MobileNetV3 预训练模型的初始化：

```python
from torchvision.models import (
    MobileNet_V3_Small_Weights, mobilenet_v3_small)
model = mobilenet_v3_small(
    weights=MobileNet_V3_Small_Weights.IMAGENET1K_V1)
```

接下来，我们将跳到训练（或测试）循环，其中`train_loader`（`torch.utils.data.DataLoader`的一个实例）产生`inputs`和`labels`的小批量对：

```python
for i, (inputs, labels) in enumerate(data_loader):
    # 训练循环在此处
```

在循环内，我们可以将模型图添加到日志文件中。它接受模型和输入张量作为参数来生成可视化（因此需要在训练循环中调用`add_graph`）：

```python
writer.add_graph(model, inputs)
```

最后，在训练循环结束时，我们将当前轮次的损失和准确率作为标量值添加：

```python
writer.add_scalar(
    tag='train/accuracy',
    scalar_value=total_acc,
    global_step=epoch)
writer.add_scalar(
    tag='train/loss',
    scalar_value=total_loss,
    global_step=epoch)
```

每个标量值都有一个唯一的标签（除了代码中的两个标签，我们还有`tag='validation/loss'`）。请注意，`global_step`（等于轮次）将`scalar_value`作为序列存储在同一个标签下。除了图和标量，`SummaryWriter`还可以添加图像、张量、直方图和嵌入等。

这结束了我们对 TB 的介绍。接下来，我们将学习如何为边缘设备开发神经网络模型。

## 使用 TF Lite 为边缘设备开发神经网络模型

TF Lite 是一套源自 TF 的工具集，允许我们在移动、嵌入式和边缘设备上运行模型。它的多功能性是 TF 在工业应用中吸引力的一部分（与研究应用相反，PyTorch 在研究应用中占主导地位）。TF Lite 的关键范式是模型在设备上运行，这与客户端-服务器架构相反，在客户端-服务器架构中，模型部署在远程、更强大的硬件上。这种组织方式有以下含义（好坏参半）：

- **低延迟执行**：缺少服务器往返显著减少了模型推理时间，并允许我们运行实时应用程序。

- **隐私**：用户数据永远不会离开设备。

- **互联网连接**：不需要互联网连接。

- **小模型尺寸**：设备的计算能力有限，因此需要小巧且计算高效的模型。更具体地说，TF Lite 模型存储在 FlatBuffers (https://flatbuffers.dev/) 这种特殊的高效可移植格式中，文件扩展名为`.tflite`。除了体积小之外，它还允许我们直接访问数据，而无需先解析/解包。

TF Lite 模型支持 TF Core 操作的一个子集，并允许我们定义自定义操作：

- **低功耗**：设备通常由电池供电。

- **训练和推理的差异**：与推理相比，神经网络训练的计算密集度要高得多。因此，模型训练在与实际设备不同的、更强大的硬件上运行，而模型将在实际设备上进行推理。

此外，TF Lite 具有以下关键特性：

- 支持多平台和多语言，包括 Android（Java）、iOS（Objective-C 和 Swift）设备、Web（JavaScript）以及适用于所有其他环境的 Python。Google 提供了一个名为 **MediaPipe Solutions**（https://developers.google.com/mediapipe, https://github.com/google/mediapipe/）的 TF Lite 封装 API，它取代了之前的 TF Lite API。

- 针对性能进行了优化。

- 拥有端到端的解决方案流水线。TF Lite 面向实际应用，而非研究。因此，它包含了针对常见机器学习任务（如图像分类、目标检测、文本分类和问答等）的不同流水线。计算机视觉流水线使用 EfficientNet 或 MobileNet（*第 4 章*）的改进版本，而自然语言处理流水线则使用基于 BERT（*第 7 章*）的模型。

那么，TF Lite 模型开发是如何工作的呢？首先，我们将通过以下方式之一选择一个模型：

- 一个现有的预训练`.tflite`模型（https://tfhub.dev/s?deployment-format=lite）。

- 使用 **MediaPipe Model Maker**（https://developers.google.com/mediapipe/solutions/model_maker）在现有的`.tflite`模型上，使用自定义训练数据集应用特征工程迁移学习。Model Maker 仅适用于 Python。

- 将一个完整的 TF 模型转换为`.tflite`格式。

> **TFLite 模型元数据**

> `.tflite`模型可能包含可选的元数据，由三个部分组成：

> - **人类可读部分**：为模型提供附加信息。

> - **输入信息**：描述输入数据格式和必要的预处理步骤。

> - **输出信息**：描述输出数据格式和必要的后处理步骤。

> 后两个部分可以被代码生成器（例如，Android 代码生成器）利用，以在目标平台上创建开箱即用的模型封装器。

接下来，让我们看看如何使用 Model Maker 训练一个`.tflite`模型，然后用它来对图像进行分类。我们只展示代码的相关部分，但完整的示例可在本书的 GitHub 仓库中以 Jupyter Notebook 的形式获取。让我们开始吧：

1. 首先，我们将创建训练集和验证集：

```
from mediapipe_model_maker import image_classifier
dataset = image_classifier.Dataset.from_folder(dataset_path)
train_data, validation_data = dataset.split(0.9)
```

这里，`dataset_path`是指向 Flowers 数据集（https://www.tensorflow.org/datasets/catalog/tf_flowers）的路径，该数据集包含 3,670 张低分辨率的 RGB 花卉图像，分布在五个类别中（每个类别一个子文件夹）。`data.split(0.9)`将数据集（`image_classifier.Dataset`的实例）分割为`train_data`（90% 的图像）和`validation_data`（10% 的图像）两部分。

2. 接下来，我们将定义训练超参数——训练 3 个周期，小批量大小为 16，并将训练好的模型导出到`export_dir`文件夹（还有其他参数可用）：

```
hparams = image_classifier.HParams(
    export_dir='tflite_model',
    epochs=3,
    batch_size=16)
```

3. 然后，我们将定义模型参数（我们将使用 EfficientNet）：

```
options = image_classifier.ImageClassifierOptions(
    supported_model=image_classifier.SupportedModels.EFFICIENTNET_LITE4,
    hparams=hparams)
```

4. 最后，我们将创建一个新模型并运行训练：

```
model = image_classifier.ImageClassifier.create(
    train_data=train_data,
    validation_data=validation_data,
    options=options,
)
```

这个模型在三个周期内达到了约 92% 的准确率。训练过程会创建一个 TB 兼容的日志文件，因此我们可以使用 TB（在 Jupyter Notebook 中可用）来跟踪进度。

5. 接下来，我们将模型导出为`.tflite`格式，用于我们示例的下一阶段：

```
model.export_model('model.tflite')
```

6. 现在我们有了一个训练好的模型，可以用它来对图像进行分类。我们将使用 MediaPipe Python API（它与 Model Maker 不同）：

```
import mediapipe as mp
from mediapipe.tasks import python
from mediapipe.tasks.python import vision

generic_options = python.BaseOptions(
    model_asset_path='/content/tflite_model/model.tflite')

cls_options = vision.ImageClassifierOptions(
    base_options=generic_options)

classifier = vision.ImageClassifier.create_from_options(cls_options)
```

这里，`classifier`是预训练模型，`generic_options`包含`.tflite`模型的文件路径，`cls_options`包含分类特定的选项（我们使用默认值）。

7. 我们将加载五张随机的花卉图像（每个花卉类别一张，列在`labels`中）到一个名为`image_paths`的列表中（此处未显示）。我们将对每张图像进行分类，并将其预测标签与真实标签进行比较：

```
for image_path, label in zip(image_paths, labels):
    image = mp.Image.create_from_file(image_path)
    result = classifier.classify(image)
    top_1 = result.classifications[0].categories[0]
    print(f'Label: {label}; Prediction: {top_1.category_name}')
```

可以预见，模型正确地分类了所有图像。

接下来，我们将学习如何使用混合精度计算来优化训练。

## 使用 PyTorch 进行混合精度训练
