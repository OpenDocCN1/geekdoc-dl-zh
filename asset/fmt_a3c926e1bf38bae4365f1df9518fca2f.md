
```python
def build_model(hp):
    model = tf.keras.Sequential()
    # Node count for next layer as hyperparameter
    hp_node_count = hp.Int('units', min_value=16, max_value=32,
                          step=8)
    model.add(tf.keras.layers.Conv2D(filters = hp_node_count,
                                     kernel_size=(3, 3),
                                     activation='relu',
                                     name = 'conv_1',
                                     kernel_initializer='glorot_uniform',
                                     padding='same', input_shape = (32,32,3)))
    model.add(tf.keras.layers.MaxPooling2D(pool_size=(2, 2)))
    model.add(tf.keras.layers.Flatten(name = 'flat_1'))
    # Activation function for next layer as hyperparameter
    hp_AF = hp.Choice('dense_activation',
                      values = ['relu', 'tanh'])
    model.add(tf.keras.layers.Dense(256, activation=hp_AF,
                                    kernel_initializer='glorot_uniform',
                                    name = 'dense_1'))
    model.add(tf.keras.layers.Dense(10,
                                    activation='softmax',
                                    name = 'custom_class'))

    model.build([None, 32, 32, 3])
    # Compile model with optimizer
    # Learning rate as hyperparameter
    hp_LR = hp.Float('learning_rate', 1e-2, 1e-4)

    model.compile(
        loss=tf.keras.losses.SparseCategoricalCrossentropy(
            from_logits=True),
        optimizer=tf.keras.optimizers.Adam(
            learning_rate=hp_LR),
        metrics=['accuracy'])

    return model
```

这个函数与你在第9章看到的函数有一些主要区别。该函数现在期望一个输入对象`hp`。这意味着该函数将由一个名为`hp`的超参数调优对象调用。

在模型架构中，第一层`conv_1`的节点数通过使用`hp_node_count`声明为超参数搜索。层`dense_1`的激活函数也通过使用`hp_AF`声明为超参数搜索。最后，优化器中的学习率通过`hp_LR`声明为超参数搜索。此函数返回声明了超参数的模型。

接下来，定义一个使用`kt.Hyperband`的对象（tuner），它以`build_model`函数作为输入：

```python
tuner = kt.Hyperband(hypermodel = build_model,
                     objective='val_accuracy',
                     max_epochs=10,
                     factor=3,
                     directory='hp_dir',
                     project_name='hp_kt')
```

你传递以下输入来定义tuner对象：

**hypermodel**

定义模型架构和优化器的函数。

**objective**

用于评估模型性能的训练指标。

**max_epochs**

模型训练的最大轮次数。

**factor**

轮次数和每个对阵组中模型数量的缩减因子。排名在前`1/factor`的模型被选中并进入下一轮训练。如果因子为2，则前一半将进入下一轮。如果因子为4，则前四分之一将进入下一轮。

**directory**

写入结果的目标目录，例如每个模型的检查点。

**project_name**

目标目录中所有保存文件的前缀。

在这里，你可以定义一个早停机制，如果验证准确率在五个轮次内没有改善，则停止训练：

```python
early_stop = tf.keras.callbacks.EarlyStopping(
    monitor='val_accuracy',
    patience=5)
```

现在你已准备好通过Hyperband算法启动搜索。搜索完成后，它将打印出最佳超参数：

```python
tuner.search(train_dataset,
             steps_per_epoch = STEPS_PER_EPOCH,
             validation_data = validation_dataset,
             validation_steps = VALIDATION_STEPS,
             epochs = 15,
             callbacks = [early_stop]
             )
```

### 获取最优超参数

```python
best_hps = tuner.get_best_hyperparameters(num_trials=1)[0]

print(f"""

超参数搜索已完成。conv_1层的最优单元数为{best_hps.get('units')}，优化器的最优学习率为{best_hps.get('learning_rate')}，dense_1层的最优激活函数为{best_hps.get('dense_activation')}。

""")
```

如你所见，搜索完成后，`best_hps`包含了所有关于最优超参数值的信息。

当你在带有GPU的Colab笔记本中运行此示例时，通常需要大约10分钟才能完成。预期会看到类似这样的输出：

```
Trial 42 Complete [00h 01m 14s]
val_accuracy: 0.593999981880188

Best val_accuracy So Far: 0.6579999923706055
Total elapsed time: 00h 28m 53s
INFO:tensorflow:Oracle triggered exit
```

超参数搜索已完成。`conv_1`层的最优单元数为24，优化器的最优学习率为0.0013005004751682134，`dense_1`层的最优激活函数为`relu`。

此输出告诉我们，最优超参数如下：

- `conv_1`层的最优节点数为24。
- 优化器的最优学习率为0.0013005004751682134。
- `dense_1`层的最优激活函数选择为`"relu"`。

既然你已经获得了最优超参数，就需要使用这些值正式训练模型。Keras Tuner有一个名为`hypermodel.build`的高级函数，可以将此过程简化为单命令操作：

```python
best_hp_model = tuner.hypermodel.build(best_hps)
```

之后，像第9章那样设置检查点目录：

```python
MODEL_NAME = 'myCIFAR10-{}'.format(datetime.datetime.now().strftime("%Y%m%d-%H%M%S"))
print(MODEL_NAME)
checkpoint_dir = './' + MODEL_NAME
checkpoint_prefix = os.path.join(
    checkpoint_dir, "ckpt-{epoch}")
print(checkpoint_prefix)
```

你还需要像第9章那样设置检查点：

```python
myCheckPoint = tf.keras.callbacks.ModelCheckpoint(
    filepath=checkpoint_prefix,
    monitor='val_accuracy',
    mode='max',
    save_weights_only=True,
    save_best_only=True
)
```

现在是时候使用`best_hp_model`对象启动模型训练过程了：

```python
best_hp_model.fit(train_dataset,
                  steps_per_epoch=STEPS_PER_EPOCH,
                  validation_data=validation_dataset,
                  validation_steps=VALIDATION_STEPS,
                  epochs=15,
                  callbacks=[early_stop, myCheckPoint])
```

训练完成后，加载具有最高验证准确率的模型。由于`save_best_only`设置为`True`，最佳模型将是最新检查点中的那个：

```python
best_hp_model.load_weights(tf.train.latest_checkpoint(
    checkpoint_dir))
```

现在`best_hp_model`已准备好用于服务。它使用最优超参数进行训练，并且权重和偏置是从产生最高验证准确率的最佳训练周期加载的。

## 总结

在本章中，你学习了如何改进模型构建和质量保证流程。

ML模型最常见且最重要的质量保证问题之一是公平性。公平性指标是一个工具，可以帮助你调查许多不同特征交互和组合中的模型偏差。在评估模型公平性时，你必须在训练数据中寻找模型偏差。在制定假设以调查任何模型偏差时，你还需要依赖领域专家获取上下文信息。在*泰坦尼克号*示例中，这个过程相当直接，因为很明显性别和阶级在决定每个人的生存机会方面发挥了重要作用。然而，在实践中，还有许多其他因素使事情复杂化，包括数据是如何收集的，以及数据收集的背景或条件是否有利于样本来源中的某个群体。

在模型构建过程中，超参数调整非常耗时。过去，你必须遍历每个潜在超参数值的组合来搜索最佳组合。然而，使用Keras Tuner库，一种相对先进的搜索算法——Hyperband，使用锦标赛括号式框架高效地进行搜索。在这个框架中，使用较弱超参数训练的模型会在训练周期完成之前被终止和移除。这减少了总搜索时间，最优超参数作为胜者出现。你所需要做的就是使用获胜组合正式训练相同的模型。

掌握了这些知识，你现在准备好将你的TensorFlow模型开发和测试技能提升到一个新的水平。

## 索引

A

AI公平性（Mahoney, Varshney 和 Hind），204

allreduce算法，157

API（应用程序编程接口），1

（另见Horovod API）

选择，120

feature_column，6

Keras，3，80

模型子类化，117-120

RESTful（表述性状态转移），184

tf.keras，3，7，98

tf.saved_model，9

异步参数服务器，155

回调对象

关于，130

EarlyStopping回调对象，138

模型检查点作为回调，175

ModelCheckpoint类，130-138

回调，8

子类，114

Chollet, Francois，3

CIFAR-10图像，105，131，140，147，173，176，184，195，220

类继承，117

类，将模型定义为类，117-120

分类阈值，205

CNTK（微软认知工具包），3

代码模式，用于实现Horovod API，171

列，37-42

命令终端，通过本地调用TensorBoard，146

COMPAS（矫正罪犯管理替代制裁分析）框架，204

B

批量大小，72

用于训练的批处理数据集，110

偏差分布，148

build_model函数，186

内置训练循环，122

C

__call__函数，115，119

混淆矩阵，78

容器，194

交叉验证

    准确率，147

    创建数据集，44

    流式数据，29

交叉列，42

CSV数据集，流式数据，23

CSV文件，将单个文件拆分为多个，19

自定义训练循环，创建和使用，123-127

D

数据

    封装分离，172

    摄取，11

    输入处理和转换，71-74

    加载，220-226

    流式传输，6，11

    使用Python生成器进行流式传输，12

数据增强，203

数据工程，6

数据不平衡，216

数据摄取管道，92

数据并行

    关于，154

    异步参数服务器，155

    同步allreduce，156

数据管道，85-102

    关于，85

    构建，109

    为NumPy数据构建输入管道，100

    构建tf.keras模型，96

    创建，88

    创建数据摄取管道，92

    下载图像，91

    下载文本数据，87

数据预处理，35-63

    关于，35

    创建交叉验证数据集，44

    创建字典，60

    创建反向字典，60

    编码列交互，42

    标记列，37-42

    准备图像数据进行处理，47-56

    准备表格数据进行训练，35-46

    准备文本数据进行处理，56-62

    启动模型训练过程，45

    对文本进行分词，57-59

    训练模型，53

    将图像转换为固定规格，51-53

数据存储和摄取，11-33

    关于，11

    使用tf.io创建文件模式对象，20

    创建流式数据集对象，21

    检查调整大小后的图像，30

JSON数据结构，17

组织图像数据，24

为文件名设置模式，18

将单个CSV文件拆分为多个CSV文件，19

流式交叉验证图像，29

流式CSV数据集，23

使用Python生成器进行流式数据传输，12

使用生成器流式传输文件内容，14-16

使用TensorFlow图像生成器，26

数据结构，JSON（JavaScript对象表示法），17

Databricks，160，171

数据集

    用于训练的批处理，110

    定义，6

    分布式，5

    检查，89，95

    结构，5

决策阈值，205

派生类，114

字典

    创建，60

    解包，28

目录

    定义，224

    设置，87，91

分布式数据集，5

分布式优化器，用于梯度聚合，175

分布式训练，153-182

    关于，8，153

    异步参数服务器，155

    用于实现Horovod API的代码模式，171

    数据并行，154-158

    用于梯度聚合的分布式优化器，175

    封装数据分离和分片过程，172

    封装模型架构，171

    Horovod API，169-181

    模型检查点作为回调，175

    工作节点之间的参数同步，174

    设置，160-163

    同步allreduce，156

    tf.distribute.MirroredStrategy类，158-169

    使用带有tf.distribute.MirroredStrategy的GPU集群，164-169

    使用Horovod API，176-181

Docker镜像，使用Docker运行TensorFlow Serving，194-200

双冒号（::）表示法，173

双斜杠（//），111

下载

    图像，91

    文本数据，87

E

即时执行，2

EarlyStopping回调对象，138

封装

    数据分离过程，172

    模型架构，171

    分片过程，172

编码列交互，42

enumerate函数，60

周期，8

示例数据/库，加载，98

感叹号（!），218

扩展，121

## F

factor, 224

fairness (参见 model fairness)

Fairness Indicators, 9

false positive, 211

feature cross, 216

feature_column API, 6

file content, streaming with generators, 14-16

file lists, streaming images with, using flow_from_dataframe method, 90-97

file pattern objects, creating using tf.io, 20

filenames, setting up patterns for, 18
