
```py
sns.lineplot(y=log_dict_2['training_accuracy_per_epoch'], x=range(len(log_dict_2['training_accuracy_per_epoch'])), label='training')

sns.lineplot(y=log_dict_2['validation_accuracy_per_epoch'], x=range(len(log_dict_2['validation_accuracy_per_epoch'])), label='validation')

plt.xlabel('epoch')
plt.ylabel('accuracy')
```

![](img/c6b58cf5a602c71c5784f2df5a8be5c1.png)

#### 比较模型

比较这两个模型，很明显，具有批量归一化卷积层的 LeNet-5 模型优于没有批量归一化卷积层的常规模型。因此，可以肯定地说，在这种情况下，批处理规范化有助于提高性能。

![](img/f28ea397e2d2fa7a8ea9c439fe06893c.png)

比较常规和批量标准化 LeNet-5 模型之间的训练和验证损失还表明，批量标准化模型比常规模型更快地获得更低的损失值。这是一个指向批处理规范化的指针，它提高了模型在正确方向上优化其权重的速率，换句话说，批处理规范化提高了 convnet 学习的速率。

![](img/d9c2cbe9572b2d37a868d0f994989d69.png)

Training & validation losses.

### 结束语

在这篇文章中，我们探索了在机器学习/深度学习环境中规范化意味着什么。我们还探讨了作为数据预处理步骤的归一化过程，以及如何在预处理之外进行归一化，并通过批量归一化过程进入卷积层。

随后，我们在评估其效果之前检查了批处理规范化本身的过程，方法是在 MNIST 数据集上对 LeNet-5 convnets 的两个变体（一个没有批处理规范，另一个有批处理规范）进行基准测试。从结果中，我们推断批处理规范化有助于提高性能和权重优化速度。也有一些建议认为，它可以防止内部协变量的变化，但在这一点上还没有达成共识。
