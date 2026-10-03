
# 定义模型函数

```python
def get_model(num_classes):
    from tensorflow.keras import models
    from tensorflow.keras import layers
    model = tf.keras.Sequential([
        tf.keras.layers.Conv2D(32,
            kernel_size=(3, 3),
            activation='relu',
            name = 'conv_1',
            kernel_initializer='glorot_uniform',
            padding='same',
            input_shape = (32,32,3)),
        tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
        tf.keras.layers.Conv2D(64, kernel_size=(3, 3),
            activation='relu',
            name = 'conv_2',
            kernel_initializer='glorot_uniform',
            padding='same'),
        tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
        tf.keras.layers.Flatten(name = 'flat_1'),
        tf.keras.layers.Dense(256, activation='relu',
            kernel_initializer='glorot_uniform',
            name = 'dense_64'),
        tf.keras.layers.Dense(num_classes,
            activation='softmax',
            name = 'custom_class')
    ])
    model.build([None, 32, 32, 3])
    return model
```

接下来是主训练函数`train_hvd`，它调用刚刚展示的两个函数。这个函数相当长，所以我将分块解释它。

在`train_hvd`内部，创建一个Horovod对象并使用命令`hvd.init`进行初始化。此函数接受`checkpoint_path`和`learning_rate`作为输入，用于分布式训练流程，以便在每个周期存储模型并在反向传播过程中设置梯度下降的速率。首先，导入所有库：

```python
def train_hvd(checkpoint_path, learning_rate=1.0):

    # Import tensorflow modules to each worker
    from tensorflow.keras import backend as K
    from tensorflow.keras.models import Sequential
    import tensorflow as tf
    from tensorflow import keras
    import horovod.tensorflow.keras as hvd
    import numpy as np
```

然后你创建并初始化一个Horovod对象，并使用它来访问工作节点的配置，以便稍后可以正确地分片数据：

```python
    # Initialize Horovod
    hvd.init()

    # Pin GPU to be used to process local rank (one GPU per process)
    # These steps are skipped on a CPU cluster
    gpus = tf.config.experimental.list_physical_devices('GPU')
    for gpu in gpus:
        tf.config.experimental.set_memory_growth(gpu, True)
    if gpus:
        tf.config.experimental.set_visible_devices(
            gpus[hvd.local_rank()], 'GPU')

    print(' Horovod size (processes): ', hvd.size())
```

现在你已经创建了`hvd`对象，使用它向`get_dataset`函数提供工作节点标识（`hvd.rank`）和并行进程数（`hvd.size`），该函数将返回分片后的训练和验证数据。

一旦你有了这些分片，将它们转换为数据集，这样你就可以流式传输训练数据，就像你在“使用带有`tf.distribute.MirroredStrategy`的GPU集群”（第164页）中所做的那样：

```python
    # Call the get_dataset function you created, this time with the
    # Horovod rank and size
    num_classes = 10
    train_images, train_labels, test_images, test_labels = get_dataset(
        num_classes, hvd.rank(), hvd.size())

    validation_dataset = tf.data.Dataset.from_tensor_slices(
        (test_images, test_labels))
    train_dataset = tf.data.Dataset.from_tensor_slices(
        (train_images, train_labels))
```

对训练和验证数据集进行洗牌和批处理：

```python
    NUM_CLASSES = len(np.unique(train_labels))
    BUFFER_SIZE = 10000
    BATCH_SIZE_PER_REPLICA = 64
    validation_dataset_size = len(test_labels)
    BATCH_SIZE = BATCH_SIZE_PER_REPLICA * hvd.size()
    train_dataset = train_dataset.repeat().shuffle(BUFFER_SIZE).\
        batch(BATCH_SIZE)
    validation_dataset = validation_dataset.\
        repeat().shuffle(BUFFER_SIZE).\
        batch(BATCH_SIZE, drop_remainder = True)

    train_dataset_size = len(train_labels)

    print('Training data sample size: ', train_dataset_size)

    validation_dataset_size = len(test_labels)
    print('Validation data sample size: ', validation_dataset_size)
```

现在定义批处理大小、训练步数和训练周期：

```python
    TRAIN_DATASET_SIZE = len(train_labels)
    STEPS_PER_EPOCH = TRAIN_DATASET_SIZE // BATCH_SIZE_PER_REPLICA
    VALIDATION_STEPS = validation_dataset_size // \
        BATCH_SIZE_PER_REPLICA
    EPOCHS = 20
```

使用`get_model`函数创建一个模型，设置优化器，指定学习率，然后使用适合此分类任务的损失函数编译模型。注意，优化器被`DistributedOptimizer`封装以用于分布式训练：

```python
    model = get_model(10)

    # Adjust learning rate based on number of GPUs
    optimizer = tf.keras.optimizers.Adadelta(
            lr=learning_rate * hvd.size())

    # Use the Horovod Distributed Optimizer
    optimizer = hvd.DistributedOptimizer(optimizer)

    model.compile(optimizer=optimizer,
            loss=tf.keras.losses.SparseCategoricalCrossentropy(
                from_logits=True),
            metrics=['accuracy'])
```

在这里，你将创建一个回调列表，用于跨工作节点同步变量、聚合和平均梯度以进行同步更新，以及根据周期或训练性能调整学习率：

```python
    # Create a callback to broadcast the initial variable states from
    # rank 0 to all other processes.
    # This is required to ensure consistent initialization of all
    # workers when training starts with random weights or resumes from
    # a checkpoint.

    callbacks = [
        hvd.callbacks.BroadcastGlobalVariablesCallback(0),
        hvd.callbacks.MetricAverageCallback(),
        hvd.callbacks.LearningRateWarmupCallback(warmup_epochs=5,
                                                 verbose=1),
        tf.keras.callbacks.ReduceLROnPlateau(patience=10,
                                             verbose=1)
    ]
```

最后，这是每个周期保存模型检查点的回调。此回调仅在排名为0的工作者（`hvd.rank() == 0`）上执行：

```python
    # Save checkpoints only on worker 0 to prevent conflicts between
    # workers
    if hvd.rank() == 0:
        callbacks.append(keras.callbacks.ModelCheckpoint(
            filepath=checkpoint_path,
            monitor='val_accuracy',
            mode='max',
            save_best_only = True
        ))
```

现在是最终的拟合函数，它将启动模型训练流程：

```python
    model.fit(train_dataset,
              batch_size=BATCH_SIZE,
              epochs=EPOCHS,
              steps_per_epoch=STEPS_PER_EPOCH,
              callbacks=callbacks,
              validation_data=validation_dataset,
              validation_steps=VALIDATION_STEPS,
              verbose=1)
    print('DISTRIBUTED TRAINING DONE')
```

至此，`train_hvd`函数介绍完毕。

# 运行分布式训练

在你的Databricks笔记本的下一个单元格中，为每个训练周期指定一个检查点目录：

```python
# Create directory
checkpoint_dir = '/dbfs/ml/CIFAR10DistributedDemo/train/{}/'.\
    format(time.time())
os.makedirs(checkpoint_dir)
print(checkpoint_dir)
```

`checkpoint_dir`将类似于`/dbfs/ml/CIFAR10DistributedDemo/train/1615074200.2146788/`。

在下一个单元格中，继续启动分布式训练流程：

```python
from sparkdl import HorovodRunner

checkpoint_path = checkpoint_dir + '/checkpoint-{epoch}.ckpt'
learning_rate = 0.1
hr = HorovodRunner(np=2)
hr.run(train_hvd, checkpoint_path=checkpoint_path,
        learning_rate=learning_rate)
```

在运行器定义`HorovodRunner(np=2)`中，进程数被指定为每个设置两个（参见第160页的“设置分布式训练”），这将设置两个`Standard_NC12`工作者GPU。

一旦训练流程完成，使用以下命令查看检查点目录：

```bash
ls -lrt /dbfs/ml/CIFAR10DistributedDemo/train/1615074200.2146788/
```

你应该会看到类似这样的内容：

```
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-9.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-8.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-7.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-6.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-5.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-4.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-3.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-2.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-20.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-1.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-19.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-17.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-16.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-15.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-14.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-13.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-11.ckpt/
drwxrwxrwx 2 root root 4096 Mar 6 23:18 checkpoint-10.ckpt/
```

如果模型在之前的周期中没有改进，一些检查点会被跳过。最新的检查点代表具有最佳验证指标的模型。

# 总结

在本章中，你学习了在多工作者环境中进行分布式模型训练所需的条件。使用数据并行框架，分布式训练有两种主要模式：异步参数服务器和同步全归约。如今，同步全归约因其高性能加速器的普遍可用性而更受欢迎。

你学习了如何使用Databricks GPU集群执行两种类型的同步全归约API：TensorFlow自己的`tf.distribute` API和Uber的Horovod API。TensorFlow选项提供了最优雅和便捷的使用方式，并且需要最少的代码重构，而Horovod API要求用户手动处理数据分片、分发管道、梯度聚合和平均以及模型检查点。两种选项都通过确保每个工作者执行自己的训练，然后在每个训练步骤结束时在所有工作者之间同步且一致地更新梯度来执行分布式训练。这是分布式训练的标志。

恭喜——通过学习本章，你学会了如何使用云中的GPU集群，通过分布式数据管道和分布式训练流程来训练深度学习模型。在下一章中，你将学习如何提供TensorFlow模型进行推理。

# 第9章

## 提供TensorFlow模型
