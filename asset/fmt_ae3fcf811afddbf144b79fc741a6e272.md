
```py
model = Net()
train_loader, val_loader = get_data_loaders(train_batch_size, val_batch_size)
optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.8)
criterion = torch.nn.NLLLoss()

max_epochs = 10
validate_every = 100
checkpoint_every = 100

trainer = create_supervised_trainer(model, optimizer, criterion)
evaluator = create_supervised_evaluator(model, metrics={'accuracy': Accuracy()})

@trainer.on(Events.ITERATION_COMPLETED(every=validate_every))
def validate(trainer):
    evaluator.run(val_loader)
    metrics = evaluator.state.metrics
    print("After {} iterations, binary accuracy = {:.2f}"
          .format(trainer.state.iteration, metrics['accuracy']))

checkpointer = ModelCheckpoint(checkpoint_dir, n_saved=3, create_dir=True)
trainer.add_event_handler(Events.ITERATION_COMPLETED(every=checkpoint_every),
                          checkpointer, {'mymodel': model})

trainer.run(train_loader, max_epochs=max_epochs)
```

如您所见，`Ignite` 压缩了 `pytorch` 代码，使您在研究领域更加高效，您可以在跟踪和操作工程方面（即模型训练）的同时练习不同的技术。

## 结论

`Lightning` 和 `Ignite` 各有各的好处。如果您正在寻找灵活性，那么 `Ignite` 是不错的选择，因为您可以使用传统的 `Pytorch` 来设计您的架构、优化器和整体实验。`Ignite` 将帮助您组装特定功能的不同组件。

如果你正在为一个新的设计寻找快速原型，或者研究最先进的 ML 方法，那么就用闪电吧。这将有助于你专注于研究方面，并有助于你更快地扩大模型，从而减少误差。此外，它还提供 `TPU` 和并行分布。

我希望你喜欢这篇文章。如果您想尝试一些实际的例子，请访问 `Lightning` 和 `Ignite` 的笔记本链接（在本文开头的比较表中）。

感谢阅读！

## 资源

### [闪电文件](https://web.archive.org/web/20221206042755/https://pytorch-lightning.readthedocs.io/en/latest/index.html)

1. [点燃文档](https://web.archive.org/web/20221206042755/https://pytorch.org/ignite/)
2. [Neptune 记录器文档](https://web.archive.org/web/20221206042755/https://docs.neptune.ai/integrations/)
3. [8 位创作者和核心贡献者谈论他们来自 PyTorch 生态系统的模型训练库](/web/20221206042755/https://neptune.ai/blog/model-training-libraries-pytorch-ecosystem)
4. [8 Creators and Core Contributors Talk About Their Model Training Libraries From PyTorch Ecosystem](/web/20221206042755/https://neptune.ai/blog/model-training-libraries-pytorch-ecosystem)
