
## 属性

> 该块有 2 个分支

* 第一个分支是身份分支，它接受输入并将其作为输出，即残差。
* 第二个分支有这些层：
  * `batch norm` -> `relu` -> `conv_1x1` -> `batch norm` -> `relu` -> `conv_3x3` -> `batch norm` -> `relu` -> `conv_1x1`。

分支是按元素添加的，因此两个分支需要具有相同大小的输出。

这个块的最后一层是 `Relu`。

> 瓶颈

* 第一和中间卷积中的 `num` 个特征是 `input_features/4`
* 最终卷积具有 `features = input_features`。

## ResNet 块 — 2

![](img/2e0a1957bb372fa56495e98853995531.png)

## 属性

该块有两个起始元素：

* `batchnorm` -> `Relu`

发布起始元素后，该块有 2 个分支：

> 第一个分支有这些层

* `conv_1x1`

> 第二个分支有这些层

* `conv_1x1` -> `batch norm` -> `Relu` -> `conv_3x3` -> `batch norm` -> `Relu` -> `conv_1x1`。

分支是按元素添加的，因此两个分支需要具有相同大小的输出。

```
#Set project and experiment
$ gtf = prototype(verbose=1)
$ gtf.Prototype("Pneumonia_Classification", "Experiment_1")
#Load data and model
$ gtf.Default(dataset_path="chest_xray/train",
              model_name="resnet50_v2",
              freeze_base_network=False,
              num_epochs=5)
# Train
$ gtf.Train()
```

# 使用 Densenet121 训练分类器

![](img/c482e90bb2769f4914e0cde2a3c9f9ea.png)

**密集块**

## DenseNet 上的读数

> 分自 [Medium](https://medium.com/the-advantages-of-densenet/the-advantages-of-densenet-98de3019cdac)

* “这种体系结构源于改进正在开发的更高层体系结构的愿望。特别是改善高层网络中许多层在某种意义上是冗余的问题。”

> 指向数据科学

* 每一层都从所有前面的层接收“集体知识”。（见上图）。

```
#Set project and experiment
$ gtf = prototype(verbose=1)
$ gtf.Prototype("Pneumonia_Classification", "Experiment_2")
#Load data and model
$ gtf.Default(dataset_path="chest_xray/train",
              model_name="densenet121",
              freeze_base_network=False,
              num_epochs=5)
# Train
$ gtf.Train()
```

# 对比实验

```
# Invoke the comparison class
$ from compare_prototype import compare
```

## 创建和管理比较实验

* 提供项目名称

```
# Create a project
$ gtf = compare(verbose=1);
$ gtf.Comparison("Exp_1_vs_2")
```

输出

```
Comparison: - Exp_1_vs_2
```

## 添加实验

* 第一个参数 — 项目名称
* 第二个参数 — 实验名称

```
$ gtf.Add_Experiment("Pneumonia_Classification", "Experiment_1")
$ gtf.Add_Experiment("Pneumonia_Classification", "Experiment_2")
```

输出

```
Project - Pneumonia_Classification, Experiment - Experiment_1 added
Project - Pneumonia_Classification, Experiment - Experiment_2 added
```

## 运行分析

```
$ gtf.Generate_Statistics()
```

**这将按照以下结构创建文件和目录**

```
workspace
    |
    |--------comparison
                    |
                    |
                    |-----Exp_1_vs_2
                                |
                                |------stats_best_val_acc.png
                                |------stats_max_gpu_usage.png
                                |------stats_training_time.png
                                |------train_accuracy.png
                                |------train_loss.png
                                |------val_accuracy.png
                                |------val_loss.png
                    |-----comparison.csv (Contains necessary details of all experiments)
```

## 训练准确度曲线

![](img/df61f9df6f72572a03d3bf816f3cab91.png)

训练准确度曲线

## 训练损失曲线

![](img/86d0ee66d6545dd3177d91ff91055b34.png)

训练损失曲线

## 验证准确度曲线

![](img/c1b4d2e67cf27178435c3cbf549bd63f.png)

验证准确度曲线

## 验证损失曲线

![](img/316a849339fd704f6d3652b69863b883.png)

验证损失曲线

## 训练时间曲线

![](img/968cac26276ac0c01a6f4e44c7c0729d.png)

训练时间曲线

## 最大 GPU 使用量

![](img/ff2152bbb745ce5f0782f626497f80c7.png)

最大 GPU 使用量

## 最佳验证准确度

![](img/99f58029e41d4ebe5bc941bfacfb3211.png)

最佳验证准确度

> 两者在验证数据上工作得一样好

## 让我们检查一下测试设备的性能

**ResNet**

```
gtf = prototype(verbose=1);
gtf.Prototype("Pneumonia_Classification", "Experiment_1", eval_infer=True);

# Load test data
gtf.Dataset_Params(dataset_path="chest_xray/test");
gtf.Dataset();

# Test for accuracy
accuracy, class_based_accuracy = gtf.Evaluate();
```

输出

```
Mxnet Version: 1.5.0

Model Details
    Loading model - workspace/Pneumonia_Classification/Experiment_1/output/models/final-symbol.json
    Model loaded!

Experiment Details
    Project: Pneumonia_Classification
    Experiment: Experiment_1
    Dir: /home/abhi/Downloads/webinar_2/workspace/Pneumonia_Classification/Experiment_1/

Dataset Details
    Test path:      chest_xray/test
    CSV test path:  None

Dataset Params
    Input Size:  224
    Processors:   4

Pre-Composed Test Transforms
[{'Normalize': {'mean': [0.485, 0.456, 0.406], 'std': [0.229, 0.224, 0.225]}}]

Dataset Numbers
    Num test images: 624
    Num classes:      2

TestingHBox(children=(IntProgress(value=0, max=624), HTML(value='')))
Result
        class based accuracies
            0. NORMAL - 55.55555555555556 %
            1. PNEUMONIA - 98.2051282051282 %
        total images:            624
        num correct predictions: 513
        Average accuracy (%):    82.21153846153845
```

**DenseNet**

```
$ gtf = prototype(verbose=1);
$ gtf.Prototype("Pneumonia_Classification", "Experiment_2", eval_infer=True);

# Load test data
$ gtf.Dataset_Params(dataset_path="chest_xray/test");
$ gtf.Dataset();

# Test for accuracy
$ accuracy, class_based_accuracy = gtf.Evaluate()
```

输出

```
Mxnet Version: 1.5.0

Model Details
    Loading model - workspace/Pneumonia_Classification/Experiment_2/output/models/final-symbol.json
    Model loaded!

Experiment Details
    Project: Pneumonia_Classification
    Experiment: Experiment_2
    Dir: /home/abhi/Downloads/webinar_2/workspace/Pneumonia_Classification/Experiment_2/

Dataset Details
    Test path:      chest_xray/test
    CSV test path:  None

Dataset Params
    Input Size:  224
    Processors:   4

Pre-Composed Test Transforms
[{'Normalize': {'mean': [0.485, 0.456, 0.406], 'std': [0.229, 0.224, 0.225]}}]

Dataset Numbers
    Num test images: 624
    Num classes:      2

TestingHBox(children=(IntProgress(value=0, max=624), HTML(value='')))
Result
        class based accuracies
            0. NORMAL - 62.39316239316239 %
            1. PNEUMONIA - 98.71794871794873 %
        total images:            624
        num correct predictions: 531
        Average accuracy (%):    85.09615384615384
```

> 在这种情况下，`Densenet` 在测试集上表现更好

你可以在 [Github](https://github.com/Tessellate-Imaging/monk_v1/blob/master/study_roadmaps/4_image_classification_zoo/Chest%20X-Ray%20based%20Pneumonia%20Classification%20-%20Infected%20Vs%20Normal%20X-rays.ipynb) 上找到完整的 jupyter 笔记本。如果你喜欢蒙克，给我们 GitHub 回购⭐️。

有问题可以联系 [Abhishek](https://www.linkedin.com/in/abhishek-kumar-annamraju/) 和 [Akash](https://www.linkedin.com/in/akashdeepsingh01/) 。请随意联系他们。

我对计算机视觉和深度学习充满热情。我是 [Monk](https://github.com/Tessellate-Imaging/Monk_Object_Detection) 库的开源贡献者。

你也可以在以下网址看到我的其他作品：

[阿库拉·赫曼思·库马尔培养基](https://medium.com/@akulahemanth)

> 阅读阿库拉·赫曼思·库马尔在媒介上的作品。计算机视觉爱好者|Linkedin…

![](img/294569d6bb44d7c754a1441e49917a07.png)

安妮·斯普拉特在 [Unsplash](https://unsplash.com/s/photos/cough?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) 上拍摄的照片
