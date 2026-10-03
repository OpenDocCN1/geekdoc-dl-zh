
# TensorFlow 对象检测 API：培训、评估和部署的最佳实践

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/tensorflow-object-detection-api-best-practices-to-training-evaluation-deployment>

本文是学习 TensorFlow 对象检测及其 API 的端到端工作流系列的第二部分。在第一篇文章中，您学习了[如何从头开始创建一个定制的对象检测器](/web/20221203101213/https://neptune.ai/blog/how-to-train-your-own-object-detector-using-tensorflow-object-detection-api)，但是仍然有很多事情需要您的注意才能真正精通。

我们将探索与我们已经经历过的模型创建过程同样重要的主题。以下是我们将要回答的一些问题：

- 如何评估我的模型，并对其性能进行评估？
- 我可以使用哪些工具来跟踪模型性能并比较多个实验的结果？
- 如何导出我的模型以在推理模式中使用它？
- 有没有一种方法可以进一步提升模型性能？

## 模型评估

很想知道我们的模特在野外会有怎样的表现。为了了解我们的模型在真实数据上的表现，我们需要做一些事情：

1. 选择一组评估指标，
2. 获取单独的数据集来验证和测试您的模型，
3. 使用一组适当的参数启动评估流程。

### 评估，步骤 1：指标

让我们从一组评估指标开始。你可能还记得在第一篇文章中，我们安装了一个名为 COCO API 的依赖项。

我们需要它来访问一组用于对象检测的有用指标：[平均精度和召回率](https://web.archive.org/web/20221203101213/https://towardsdatascience.com/breaking-down-mean-average-precision-map-ae462f623a52)。如果您不记得这些指标，您一定要阅读一下。计算机视觉工程师经常使用它们。

要使用平均精度和召回率，您应该配置 `pipeline.config` 文件。`eval_config` 块中的 `metrics_set` 参数应设置为 `"coco_detection_metrics"`。

这是该参数的默认选项，因此您很可能已经有了它。检查您的 `eval_config` 行是否像这样：

```
To use mean average precision and recall, you should configure your pipeline.config file. The `metrics_set` parameter in the `eval_config` block should be set to "coco_detection_metrics".
```

当我们使用 `metrics_set` 中设置的 `"coco_detection_metrics"` 时，以下是可用的内容：

![](img/dd54454a20d9f9517891bc5e80141c3e.png)

*这是 `pipeline.config` 文件中指定我们想要用于评估的指标的位置*

您对这组指标的选择不限于精度和召回率。TensorFlow API 中还有一些其他选项。花点时间选择您想要的选项来跟踪您的特定模型。

![Mean average precision](img/f349e593d483ae8d5f83a2ff62018d07.png)

*平均精度（`mAP`）在我们为模型验证启用它后显示为绘图。请注意，`mAP` 是针对不同的 [IOU](https://web.archive.org/web/20221203101213/https://towardsdatascience.com/intersection-over-union-iou-calculation-for-evaluating-an-image-segmentation-model-8b22e2e84686) 值计算的。平均召回率未显示，但也可用。*

### 评估，步骤 2：数据集

如果您仔细遵循了第一篇文章中的说明，那么数据集准备应该听起来很熟悉。

作为提醒，我们准备了模型评估需要的两个文件（`validation.record` 和 `test.record`）放在 `Tensorflow/workspace/data` 中。如果您的数据文件夹中的文件数量与下面的相同，那么您就可以开始下一步了！

以防你错过了。将文件记录在您的数据文件夹中，但仍想进行评估，以下是一些需要考虑的事项：

- `validation.record` 需要在培训期间评估您的模型；
- 需要使用 `test.record` 来检查已经训练过的最终模型的性能。

```py
Tensorflow/
└─ cocoapi/
└─ ...
└─ workspace/
   └─ data/
      ├─ train.record 
      ├─ validation.record 
      ├─ test.record 
```

机器学习的传统方法需要 3 个独立的集合：用于训练、评估和测试。我强烈建议你遵循它，但是如果你有充分的理由避免这些，那么就只准备这些。记录与你的目的相关的文件。

### 评估，步骤 3：流程启动

如前所述，您可以在两个不同的时间戳进行模型评估：在训练期间或者在模型被训练之后。

培训期间的模型评估称为验证。TensorFlow 对象检测 API 的验证作业被视为一个独立的过程，应与培训作业并行启动。

并行启动时，验证作业将等待训练作业在模型训练过程中生成的检查点，并逐个使用这些检查点在单独的数据集上验证模型。

`validation.record` 表示模型用于验证的独立数据集。`eval_config` 块中的 `metrics_set` 参数定义了一组评估指标。

为了启动验证作业，打开一个新的*终端*窗口，导航到 `Tensorflow/workspace/`，并启动以下命令：

```py
python model_main_tf2.py
  --pipeline_config_path=<path to your config file>
  --model_dir=<path to a directory with your model>
  --checkpoint_dir=<path to a directory with checkpoints>
  --num_workers=<int for the number of workers to use>
  --sample_1_of_n_eval_examples=1
```

其中：

- `<配置文件的路径>` 是用于训练您想要评估的模型的配置文件的路径。应该是来自的配置文件：`./models/<文件夹中放着您选择的车型>/v1/`，
- `<模型目录路径>` 是评估作业写入日志（评估结果）的目录路径。我的建议是使用以下路径：`./models/<文件夹中放着您选择的型号>/v1/`。鉴于此，您的评估结果将放在培训日志旁边，
- `<带有检查点的目录路径>` 是您的培训作业写入检查点的目录。也应该是下面的：`./models/<文件夹中放着您选择的车型>/v1/`，
- `<int 表示要使用的工作线程数量>` 如果您有一个多核 CPU，该参数定义了可用于评估作业的内核数量。请记住，您的培训作业已经占用了您为其分配的内核数量。考虑到这一点，适当地设置用于评估的内核数量。

在执行上述命令后，您的评估工作将立即开始。与我们对培训作业所做的类似，如果您想要在 GPU 上进行评估，请在启动评估作业之前通过执行以下命令**来启用它**：

```py
export CUDA_VISIBLE_DEVICES= <GPU number>
```

其中 `<gpu number>` 定义了您想要使用的 GPU 的订单编号。请注意，订单计数从零开始。对于 CPU 上的验证，使用 `-1`，如下面的命令所示：

```py
export CUDA_VISIBLE_DEVICES=-1
```

## 模型性能跟踪

### 模型性能跟踪简介

在机器学习中，对于给定的任务，很难事先告诉你哪个模型会给你最好的结果。开发人员通常使用试错法来测试多个假设。

您可以检查不同的模型架构，或者坚持使用一种架构，但尝试不同的参数设置。每一个配置都应该通过单独的培训工作启动来测试，因此跟踪和比较多个实验的工具就派上了用场。

TensorFlow API 使用 `tfevents` 格式写入与模型性能相关的日志和优化器状态。您需要跟踪的 TF 事件主要有两个：**与培训相关的**和**与评估相关的**。

培训 `tfevent` 仅限于损失和学习率跟踪。它记录每个时期的步数，所以你可以看到你的训练工作进行得有多快。

当您为模型启动训练作业时，会自动记录此类实验元数据。日志存储在 `tensorflow/workspace/models/<folder with the model of your choice>/v1/train`。当使用 [Tensorboard](https://web.archive.org/web/20221203101213/https://www.tensorflow.org/tensorboard)（我们马上会谈到）可视化时，它看起来是这样的：

![Training tf-event](img/f6e7eb820fa3bca3ed334410a793fa40.png)

*使用 Tensorboard 可视化的训练 tf-event（日志）*

请注意，您可以看到组件级别分解的损失（分别针对**分类**和**本地化**），也可以看到**总计**值。当您面临一个问题，并且想要检查您的模型以找到问题的根本原因时，它变得特别有用。

如前所述，我们还可以跟踪**学习率**如何随时间变化，以及你的训练工作每秒完成多少**步**。

与培训 `tfevent` 类似，评估 `tfevent` 也包含一个具有相同细分的损失部分。除此之外，它还跟踪我们在之前谈到的 [**评估指标**](https://web.archive.org/web/20221203101213/https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/evaluation_protocols.md)。

### 跟踪工具

有多种工具可以帮助您跟踪和比较与模型相关的日志。TensorFlow API 中已经内置的是 [Tensorboard](https://web.archive.org/web/20221203101213/https://www.tensorflow.org/tensorboard)。

Tensorboard 比较好用。为了启动您的 TensorBoard，请打开一个*终端*窗口，导航至 `tensorflow/workspace/models/<文件夹，其中包含您选择的型号>/` 目录。

在那里，使用以下命令启动 Tensorboard：

```py
tensorboard --logdir=<path to a directory with your experiment / experiments>
```

您可以向 `--logdir` 传递一个文件夹路径，该文件夹包含多个实验的日志（例如：`Tensorflow/workspace/models/`）。

您还可以通过提供特定实验的日志路径来限制可访问的数据（例如：`tensorflow/workspace/models/<folder with the model of your choice>/`）。

在任何情况下，Tensorboard 都会自动找到所有包含日志的目录，并使用这些数据来构建绘图。你可以在[官方指南](https://web.archive.org/web/20221203101213/https://www.tensorflow.org/tensorboard/get_started)中了解更多 Tensorboard 可以做的事情。

[Neptune.ai](https://web.archive.org/web/20221203101213/https://neptune.ai/) 是一款可供你考虑的替代追踪工具。与 Tensorboard 相比，它提供了更广泛的功能。以下是我发现特别方便的：

- Neptune 完全兼容 `tfevent`（TensorBoard）格式。你所需要做的就是在你的*终端*窗口中启动一个[单命令行](https://web.archive.org/web/20221203101213/https://github.com/neptune-ai/neptune-tensorboard#overview)，
- 您可以只导入那些您认为重要的实验。它允许您过滤掉那些您想要从比较中排除的启动。考虑到这一点，您最终的仪表板将保持整洁，不会因为过多的实验而过载，
- 你的作品（笔记本、实验结果）可以通过一种非常简单的方式[与他人分享](https://web.archive.org/web/20221203101213/https://docs.neptune.ai/you-should-know/sharing-results-and-models-with-the-team)（只需发送一个链接），
- 你可以追踪任何你想追踪的东西。当您还想要跟踪模型参数和/或它的工件时，它变得特别方便。您的硬件利用率也是可见的，所有这些都可以获得在一个位置。

## 模型导出

好了，你的模型现在已经训练好了，你对它的性能很满意，现在想用它来进行推理。让我告诉你怎么做。这将是一个两步走的过程：

### 1. 第一步——模型导出

为此，您应该：

- 将导出脚本从 `tensorflow/models/research/object_detection/exporter_main_v2.py` 复制粘贴到 `tensorflow/workspace/exporter_main_v2.py`，
- 在 `Tensorflow/workspace` 中，创建一个名为 `exported_models` 的新文件夹。这将是您放置所有导出模型的地方，
- 在 `tensorflow/workspace/exported_models` 中创建一个子文件夹，用于存储特定的导出模型。将此文件夹命名为您在 `tensorflow/workspace/models/<folder with the model of your choice>` 中使用的名称，
- 打开一个新的*终端*窗口，将 `Tensorflow/workspace` 作为当前工作目录，启动以下命令：

```py
python exporter_main_v2.py
  --pipeline_config_path=<path to a config file>
  --trained_checkpoint_dir=<path to a directory with your trained model>
  --output_directory=<path to a directory where to export a model>
  --input_type=image_tensor
```

其中：

- `<配置文件路径>` 是您想要导出的模式的配置文件路径。应该是来自的配置文件：`./models/<文件夹中有您选择的型号>/v1/`
- `<训练模型目录路径>` 是训练过程中放置模型检查点的目录路径。也应该是下面的：`./models/<文件夹中有您选择的型号>/v1/`
- `<导出模型的目录路径>` 是保存导出模型的路径。应该是：`./exported_models/<文件夹中有您选择的车型>`

### 2. 第二步——在推理模式下运行您的模型

为了方便你，我做了一个 [jupyter 笔记本](https://web.archive.org/web/20221203101213/https://ui.neptune.ai/anton-morgunov/tf-test/n/model-for-inference-36c9b0c4-8d20-4d5a-aa54-5240cc8ce764/6f67c0e3-283c-45de-ae56-405aecd736c0)，里面有你做推理所需的所有代码。你的目标是检查它，并为 **TODO** 填充所有缺失的值。

在 jupyter 笔记本中，你会发现两个可以根据你的目标使用的推理函数：`inference_with_plot` 和 `inference_as_raw_output`。

- 当您只想将模型输出可视化为绘制在输入图像对象上的边界框时，使用 `inference_with_plot`。在这种情况下，函数输出将是如下图所示的图形：
- 或者，您可以使用 `inference_as_raw_output` 而不是绘图，返回一个包含 3 个键的*字典*：
  - 在 `detection_classes` 键下，有一个包含所有被检测到的类的数组。类作为整数返回，
  - 使用 `detection_scores`（数组）查看每个检测类的检测置信度得分。
