
# 模型架构

```python
model = Sequential()
# Block 1
model.add(Conv2D(32, kernel_size=3, kernel_initializer='he_uniform', kernel_regularizer=l2(0.0005), padding='same', input_shape=(64, 64, 3)))
model.add(Activation('elu'))
model.add(BatchNormalization())
model.add(MaxPooling2D(2, 2))

# Block 2
model.add(Conv2D(64, kernel_size=3, kernel_initializer='he_uniform', kernel_regularizer=l2(0.0005), padding='same'))
model.add(Activation('elu'))
model.add(BatchNormalization())
# model.add(MaxPooling2D(2, 2))

# Block 3
model.add(Conv2D(128, kernel_size=3, kernel_initializer='he_uniform', kernel_regularizer=l2(0.0005), padding='same'))
model.add(Activation('elu'))
model.add(BatchNormalization())
model.add(MaxPooling2D(2, 2))

# Block 4
model.add(Conv2D(256, kernel_size=3, kernel_initializer='he_uniform', kernel_regularizer=l2(0.0005), padding='same'))
model.add(Activation('elu'))
model.add(BatchNormalization())
# model.add(MaxPooling2D(2, 2))

# Block 5
model.add(Conv2D(512, kernel_size=3, kernel_initializer='he_uniform', kernel_regularizer=l2(0.0005), padding='same'))
model.add(Activation('elu'))
model.add(BatchNormalization())
model.add(MaxPooling2D(2, 2))

# Block 6
model.add(Conv2D(1024, kernel_size=3, kernel_initializer='he_uniform', kernel_regularizer=l2(0.0005), padding='same'))
model.add(Activation('elu'))
model.add(BatchNormalization())
# model.add(MaxPooling2D(2, 2))

model.add(Flatten())

# Dense 1
model.add(Dense(1400, kernel_regularizer=l2(0.0005)))
model.add(Activation('relu'))
model.add(BatchNormalization())

# Dense 2
model.add(Dense(7, kernel_regularizer=l2(0.0005), activation='softmax'))

# Visualize Model
model.summary()
```

# 超级参数设置

> 在机器学习中，**超参数**优化或调优就是为一个学习算法选择一个**集合**的最优超参数的问题。一个**超参数**是一个**参数**，其值用于控制学习过程。相比之下，学习其他**参数**（通常为节点权重）的值。[3]

我使用了一个定制的学习率修改函数：`initial_lr = 1e-2`

```python
def lr_scheduler(epoch):
    if epoch < 20:
        return initial_lr
    elif epoch < 40:
        return initial_lr / 20
    elif epoch < 50:
        return initial_lr / 40
    elif epoch < 60:
        return initial_lr / 80
    elif epoch < 70:
        return initial_lr / 160
    elif epoch < 80:
        return initial_lr / 320
    elif epoch < 90:
        return initial_lr / 640
    else:
        return initial_lr / 1280

model.compile(
    loss = 'categorical_crossentropy',
    optimizer = Adam(initial_lr),
    metrics = ['accuracy']
)
```

参数：

* [损失函数](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi1h4DPmP_qAhVlyoUKHYa3DGIQFjAAegQIAxAB&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FLoss_function&usg=AOvVaw3ExpvDmdNsYsL2BHwgxNrI)：[分类交叉熵](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi5msTomP_qAhXoxoUKHYQADVsQFjACegQIAxAB&url=https%3A%2F%2Fpeltarion.com%2Fknowledge-center%2Fdocumentation%2Fmodeling-view%2Fbuild-an-ai-model%2Floss-functions%2Fcategorical-crossentropy&usg=AOvVaw2Jn0FaQesQ8uuPWqlUrhHU)
* [优化器](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjXwoGow__qAhU98uAKHVJLDxwQFjABegQIARAB&url=https%3A%2F%2Fkeras.io%2Fapi%2Foptimizers%2F&usg=AOvVaw0FAGroezYYk-tZ5VFEZDDa)：[亚当](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjzrfC1w__qAhVN4eAKHaGkDu8QFjAQegQICxAR&url=https%3A%2F%2Fmachinelearningmastery.com%2Fadam-optimization-algorithm-for-deep-learning%2F&usg=AOvVaw3DyIH6zRqOJ31iqVVAy1z-)
* 度量 = ['准确性']

# 训练

所以，我训练了 300 个纪元的网络。

```python
history = model.fit(
    x_train, y_train,
    epochs=300,
    verbose=1,
    validation_data=(x_test, y_test),
    callbacks=[keras.callbacks.LearningRateScheduler(lr_scheduler)],
    shuffle=True
)
```

# 评估

```python
score = model.evaluate(x_test, y_test, verbose=0)
print(f'Test loss: {score[0]} / Test accuracy: {score[1]*100}')

# Visualize history
# Plot history: Loss
plt.plot(history.history['val_loss'])
plt.title('Validation loss history')
plt.ylabel('Loss value')
plt.xlabel('No. epoch')
plt.show()

# Plot history: Accuracy
plt.plot(history.history['val_accuracy'])
plt.title('Validation accuracy history')
plt.ylabel('Accuracy value (%)')
plt.xlabel('No. epoch')
plt.show()
```

![](img/04b20362781e83046f9c9c0c38911358.png)

验证损失

很明显，该模型在第一个 `<50` epochs 中迅速将损失值降低到几乎为零。

![](img/5d2af584aa4932725def1c5da55dfcd1.png)

验证准确率

但在准确率方面，我们看到了不同的趋势。在这里，模型在后面的 70–80 个 epoch 中开始达到 90%。

# 结果与结论

所以，在这一切之后，我们达到了 94.52% 的准确度，老实说，因为有 7 个不同的类别，但训练图像的数量很少，该模型做得相当好。

# 可以做出的改进

我试图用一个较低的学习率来训练这个模型，但是一无所获。我得出的结论是，数据集比得到合理结果所需的要少得多。

好了，我希望这篇文章能帮助你。我们上 [Linkedin](https://www.linkedin.com/in/d3ni/) 连线吧！

# 进一步阅读

[](https://medium.com/towards-artificial-intelligence/deep-learning-for-dog-breed-classification-7a6752e02f23) [## 用于狗品种分类的深度学习

### 一步一步的指南来分类 115 个品种的狗图片！

medium.com](https://medium.com/towards-artificial-intelligence/deep-learning-for-dog-breed-classification-7a6752e02f23) [](https://medium.com/@D3nii/convolution-neural-network-9320fa32fe9c) [## 卷积神经网络？

### 欢迎大家！这是我在一个月内完成深度学习 Nanodegree 的旅程中的第六篇写作！我已经…

medium.com](https://medium.com/@D3nii/convolution-neural-network-9320fa32fe9c) [](https://medium.com/@D3nii/tackling-common-neural-network-problems-e08b30775100) [## 解决常见的神经网络问题

### 大家好！这是我开始攻读纳米学位并完成第一个学位后的第四篇文章

medium.com](https://medium.com/@D3nii/tackling-common-neural-network-problems-e08b30775100)

# 联系方式

如果你想了解我最新的文章和项目，请关注我的[媒体](https://medium.com/@D3nii)。以下是我的一些联系人详细信息：

* [领英](https://www.linkedin.com/in/d3ni/)
* [GitHub](https://github.com/D3nii?tab=repositories)
* [推特](https://twitter.com/danyal0_o)

> 快乐学习。:)
