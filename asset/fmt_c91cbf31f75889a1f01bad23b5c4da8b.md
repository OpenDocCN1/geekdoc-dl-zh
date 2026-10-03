
# 什么是 Ignite？

Ignite 是在 PyTorch 基础上开发的另一个高级库。它有助于神经网络训练。和闪电一样，它也是为研究人员创造的。它需要更少的纯 PyTorch 代码，这增加了界面的灵活性和简单性。

## 为什么点燃？

Ignite 为用户提供了一个界面，将架构、标准和损耗整合到一个函数中，用于培训和评估（可选）。这个特性使 Ignite 基于 Pytorch 的基础，同时也使用户意识到从工程术语中分离出来的高级抽象（可以稍后在培训之前配置）。这给了用户很大的灵活性。

## 关键特征

Ignite 提供了三个高级功能：

- **引擎**：这允许用户构造不同的配置用于训练和评估；
- **现成的指标**：允许用户轻松评估模型；
- **内置处理程序**：这允许用户创建训练管道、记录，或者简单地说——与引擎交互。

## 使用 PyTorch Ignite 的好处

## Ignite API

### 引擎

引擎让用户在每一批数据集上运行给定的抽象，在它经历时期、日志记录等时发出事件。

让我们看看发动机是如何工作的：

正如你所看到的，用于训练深度学习模型的抽象或基础被包含在函数`update_model`中，然后被传递到引擎中。这只是包含反向传播的训练函数。没有定义额外的参数或事件。

```py
def update_model(engine, batch):
    inputs, targets = batch
    optimizer.zero_grad()
    outputs = model(inputs)
    loss = criterion(outputs, targets)
    loss.backward()
    optimizer.step()
    return loss.item()

trainer = Engine(update_model)
```

要开始训练，您只需调用`trainer.run`方法，根据要求定义`max_epochs`。

```py
trainer.run(data_loader, max_epochs=5)
```

### 事件和处理程序

事件和处理程序帮助用户在训练期间与引擎进行交互。基本上，它让用户监控模型。我们将看到两种与模型互动的方式：借助装饰者，和`add_event_handler`的帮助。

下面的函数使用`@trainer.on`装饰器打印评估器在训练数据集上运行的结果。

如您所见，函数中的主要元素是`train_evaluator`，它主要对训练数据执行评估并返回指标。可以使用相同的度量来发现准确性、损失等。您所要做的就是给出一个打印件或一个 return 语句，以便获得值。

```py
@trainer.on(Events.EPOCH_COMPLETED)
def log_training_results(trainer):
    train_evaluator.run(train_loader)
    metrics = train_evaluator.state.metrics
    accuracy = metrics['accuracy']*100
    loss = metrics['nll']
    last_epoch.append(0)
    training_history['accuracy'].append(accuracy)
    training_history['loss'].append(loss)
    print("Training Results - Epoch: {}  Avg accuracy: {:.2f} Avg loss: {:.2f}"
          .format(trainer.state.epoch, accuracy, loss))
```

另一种方法是使用`trainer.add_event_handler`。

上面的代码使用验证数据集来操作指标。这个和上一个一模一样。唯一的区别是我们在`trainer.add_event_handler`方法中传递这个函数，它将像前面的函数一样工作。

```py
def log_validation_results(trainer):
    val_evaluator.run(val_loader)
    metrics = val_evaluator.state.metrics
    accuracy = metrics['accuracy']*100
    loss = metrics['nll']
    validation_history['accuracy'].append(accuracy)
    validation_history['loss'].append(loss)
    print("Validation Results - Epoch: {}  Avg accuracy: {:.2f} Avg loss: {:.2f}"
          .format(trainer.state.epoch, accuracy, loss))

trainer.add_event_handler(Events.EPOCH_COMPLETED, log_validation_results)
```

有相当多的内置事件可以让你在训练期间或训练结束后与教练互动。

例如，`Events.EPOCH_COMPLETED`会在 EPOCH 完成后执行某个功能。`Events.COMPLETED`另一方面，将在训练完成后执行。

### 韵律学

Ignite 提供准确度、精确度、召回率或混淆矩阵等指标，以计算各种质量。

例如，下面我们计算训练数据集的准确度。

从上面的代码中，您可以看到用户必须将度量实例连接到引擎。然后使用引擎的`process_function`的输出来计算度量值。

```py
from ignite.metrics import Accuracy

def predict_on_batch(engine, batch)
    model.eval()
    with torch.no_grad():
        x, y = prepare_batch(batch, device=device, non_blocking=non_blocking)
        y_pred = model(x)

    return y_pred, y

evaluator = Engine(predict_on_batch)
Accuracy().attach(evaluator, "val_acc")
evaluator.run(val_dataloader)
```

Ignite 还允许用户通过算术运算创建自己的指标。

### 分布式培训

Ignite 支持分布式培训，但用户必须对其进行相应的配置，这可能需要很大的努力。用户需要正确设置分布式过程组、分布式采样器等。如果你不熟悉如何设置它，它会非常乏味。

### 再现性

Ignite 的可再现性在于：

- Ignite 自动处理随机状态的能力，这可以确保批处理在不同的运行时间具有相同的数据分布。
- Ignite 不仅允许集成 Neptune，还允许集成 MLflow、Polyaxon、TensorBoard 等等。

### 与海王星整合

这个[海王星整合](https://web.archive.org/web/20221206042755/https://docs.neptune.ai/integrations/ignite/)非常容易。你所需要做的就是 [pip 安装 neptune-client 库](https://web.archive.org/web/20221206042755/https://docs.neptune.ai/setup/installation/)，然后你只需从`ignite.contrib.handlers.neptune_logger`中调用`NeptuneLogger`。

有趣的是，您可以附加许多事件处理程序，这样所有数据都将显示在 Neptune 仪表盘中，这将有助于您监控训练。

```py
from ignite.contrib.handlers.neptune_logger import *

npt_logger = NeptuneLogger(api_token="ANONYMOUS",
                           project_name='shared/pytorch-ignite-integration',
                           name='ignite-mnist-example',
                           params={'train_batch_size': train_batch_size,
                                   'val_batch_size': val_batch_size,
                                   'epochs': epochs,
                                   'lr': lr,
                                   'momentum': momentum})

```

下面你会发现一些例子，说明如何用 Neptune 附加事件处理程序。

```py
npt_logger.attach(trainer,
                  log_handler=OutputHandler(tag="training",
                                            output_transform=lambda loss: {'batchloss': loss},
                                            metric_names='all'),
                  event_name=Events.ITERATION_COMPLETED(every=100))

npt_logger.attach(train_evaluator,
                  log_handler=OutputHandler(tag="training",
                                            metric_names=["loss", "accuracy"],
                                            another_engine=trainer),
                  event_name=Events.EPOCH_COMPLETED)

npt_logger.attach(validation_evaluator,
                  log_handler=OutputHandler(tag="validation",
                                            metric_names=["loss", "accuracy"],
                                            another_engine=trainer),
                  event_name=Events.EPOCH_COMPLETED)

```

### 社区

Ignite 社区正在成长；在撰写本文时，几乎有 **124 个贡献者**和超过 **391 个活跃用户**。

## 何时使用 PyTorch Ignite

具有优秀界面的高级库，具有根据需求定制 Ignite API 的附加属性。

- 当您想分解代码，但不想牺牲灵活性来支持复杂的训练策略时
- 提供了一个丰富的实用工具支持环境，如指标、处理程序和记录器，可用于轻松地评估/调试您的模型，它们可以单独配置。

## 何时不使用 PyTorch 点火

- 如果你不熟悉 Pytorch。
- 如果你不精通分布式培训，只是想轻松使用它。
- 如果你不想花很多时间去学习一个新的库。

## 代码比较：Pytorch 与 Ignite

### 纯 PyTorch

```py
model = Net()
train_loader, val_loader = get_data_loaders(train_batch_size, val_batch_size)
optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.8)
criterion = torch.nn.NLLLoss()

max_epochs = 10
validate_every = 100
checkpoint_every = 100

def validate(model, val_loader):
    model = model.eval()
    num_correct = 0
    num_examples = 0
    for batch in val_loader:
        input, target = batch
        output = model(input)
        correct = torch.eq(torch.round(output).type(target.type()), target).view(-1)
        num_correct += torch.sum(correct).item()
        num_examples += correct.shape[0]
    return num_correct / num_examples

def checkpoint(model, optimizer, checkpoint_dir):
    filepath = "{}/{}".format(checkpoint_dir, "checkpoint.pt")
    obj = {"model": model.state_dict(), "optimizer":optimizer.state_dict()}
    torch.save(obj, filepath)

iteration = 0

for epoch in range(max_epochs):
    for batch in train_loader:
        model = model.train()
        optimizer.zero_grad()
        input, target = batch
        output = model(input)
        loss = criterion(output, target)
        loss.backward()
        optimizer.step()

        if iteration % validate_every == 0:
            binary_accuracy = validate(model, val_loader)
            print("After {} iterations, binary accuracy = {:.2f}"
                  .format(iteration, binary_accuracy))

        if iteration % checkpoint_every == 0:
            checkpoint(model, optimizer, checkpoint_dir)
        iteration += 1
```

[*来源*](https://web.archive.org/web/20221206042755/https://colab.research.google.com/drive/1gFIPXmUX73HWlLSxFvvYEweQBD_OPx1t#scrollTo=FnUEHqN9lPcb)
