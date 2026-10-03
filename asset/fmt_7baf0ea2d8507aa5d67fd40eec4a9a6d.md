
```py
def get_accuracy(pred_arr,original_arr):
    pred_arr = pred_arr.detach().numpy()
    original_arr = original_arr.numpy()
    final_pred= []

    for i in range(len(pred_arr)):
        final_pred.append(np.argmax(pred_arr[i]))
    final_pred = np.array(final_pred)
    count = 0

    for i in range(len(original_arr)):
        if final_pred[i] == original_arr[i]:
            count+=1
    return count/len(final_pred)*100

def train_network(model, optimizer, criterion, X_train, y_train, X_test, y_test, num_epochs):
    train_loss=[]
    train_accuracy=[]
    test_accuracy=[]

    for epoch in range(num_epochs):

        output_train = model(X_train)

        train_accuracy.append(get_accuracy(output_train, y_train))

        loss = criterion(output_train, y_train)
        train_loss.append(loss.item())

        optimizer.zero_grad()

        loss.backward()

        optimizer.step()

        with torch.no_grad():
            output_test = model(X_test)
            test_accuracy.append(get_accuracy(output_test, y_test))

        if (epoch + 1) % 5 == 0:
            print(f"Epoch {epoch+1}/{num_epochs}, Train Loss: {loss.item():.4f}, Train Accuracy: {sum(train_accuracy)/len(train_accuracy):.2f}, Test Accuracy: {sum(test_accuracy)/len(test_accuracy):.2f}")

    return train_loss, train_accuracy, test_accuracy

```

创建模型、优化器和损失函数对象。

```py
input_dim  = 4
output_dim = 3
learning_rate = 0.01

model = PyTorch_NN(input_dim, output_dim)
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=learning_rate)

```

### 1. 监视笔记本电脑中 PyTorch 的丢失

现在，您一定注意到了 `train_network` 函数中的打印语句，用于监控损失和准确性。这是做这件事的一种方法。

```py
X_train = torch.FloatTensor(X_train)
X_test = torch.FloatTensor(X_test)
y_train = torch.LongTensor(y_train)
y_test = torch.LongTensor(y_test)

train_loss, train_accuracy, test_accuracy = train_network(model=model, optimizer=optimizer, criterion=criterion, X_train=X_train, y_train=y_train, X_test=X_test, y_test=y_test, num_epochs=100)

```

我们得到这样的输出。

如果需要，我们也可以使用 Matplotlib 绘制这些值。

```py
fig, (ax1, ax2, ax3) = plt.subplots(3, figsize=(12, 6), sharex=True)

ax1.plot(train_accuracy)
ax1.set_ylabel("training accuracy")

ax2.plot(train_loss)
ax2.set_ylabel("training loss")

ax3.plot(test_accuracy)
ax3.set_ylabel("test accuracy")

ax3.set_xlabel("epochs")

```

我们会看到这样一个图表，表明损失和准确性之间的相关性。

这个方法不错，而且行之有效。但是我们必须记住，我们的问题陈述和模型越复杂，就需要越复杂的监控技术。

### 2. 使用 neptune.ai 监控 PyTorch 损失

监控度量标准的一个更简单的方法是将它们记录在一个类似 Neptune 的服务中，并专注于更重要的任务，比如构建和训练模型。

为此，我们只需要遵循几个小步骤。

*注：最新的代码示例请参考 [Neptune-PyTorch 集成文档](https://web.archive.org/web/20230304142301/https://docs.neptune.ai/integrations/pytorch/)。*

首先，让我们[安装需要的东西](https://web.archive.org/web/20230304142301/https://docs.neptune.ai/setup/installation/)。

```py
pip install neptune-client
```

现在让我们[初始化一次海王星运行](https://web.archive.org/web/20230304142301/https://docs.neptune.ai/logging/new_run/)。

```py
import neptune.new as neptune

run = neptune.init_run()
```

我们还可以分配配置变量，例如：

```py
run["config/model"] = type(model).__name__
run["config/criterion"] = type(criterion).__name__
run["config/optimizer"] = type(optimizer).__name__
```

这是它在用户界面上的样子。

最后，我们可以通过在 `train_network` 函数中添加几行来记录我们的损失。请注意与“运行”相关的行。

```py
def train_network(model, optimizer, criterion, X_train, y_train, X_test, y_test, num_epochs):
    train_loss=[]
    train_accuracy=[]
    test_accuracy=[]

    for epoch in range(num_epochs):

        output_train = model(X_train)

        acc = get_accuracy(output_train, y_train)
        train_accuracy.append(acc)
        run["training/epoch/accuracy"].log(acc)

        loss = criterion(output_train, y_train)
        run["training/epoch/loss"].log(loss)

        train_loss.append(loss.item())

        optimizer.zero_grad()

        loss.backward()

        optimizer.step()

        with torch.no_grad():
            output_test = model(X_test)
            test_acc = get_accuracy(output_test, y_test)
            test_accuracy.append(test_acc)

            run["test/epoch/accuracy"].log(test_acc)

        if (epoch + 1) % 5 == 0:
            print(f"Epoch {epoch+1}/{num_epochs}, Train Loss: {loss.item():.4f}, Train Accuracy: {sum(train_accuracy)/len(train_accuracy):.2f}, Test Accuracy: {sum(test_accuracy)/len(test_accuracy):.2f}")

    return train_loss, train_accuracy, test_accuracy

```

这是我们在仪表盘上看到的。绝对无缝。

你可以在 Neptune 应用程序中查看这次运行[。不用说，你可以用任何损失函数做到这一点。](https://web.archive.org/web/20230304142301/https://app.neptune.ai/jhabhishek3797/PyTorch-loss-functions/experiments?split=bth&dash=charts&viewId=standard-view)

*注：最新的代码示例请参考 [Neptune-PyTorch 集成文档](https://web.archive.org/web/20230304142301/https://docs.neptune.ai/integrations/pytorch/)。*

## 最后的想法

我们研究了 PyTorch 中最常见的损失函数。您可以选择适合您项目的任何函数，或者创建您自己的自定义函数。

希望这篇文章可以作为你在机器学习任务中使用 PyTorch 损失函数的快速入门指南。

如果你想更深入地了解这个主题或了解其他损失函数，可以访问 [PyTorch 官方文档](https://web.archive.org/web/20230304142301/https://pytorch.org/docs/stable/nn.html#loss-functions)。
