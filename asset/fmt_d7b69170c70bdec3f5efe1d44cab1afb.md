
# 使用 `luz` 进行模型训练与设备管理

## 14.3.1 配置训练流程

以下代码展示了如何使用 `luz` 配置模型训练，包括损失函数、优化器、评估指标以及回调函数：

```r
fitted <- net %>%
 setup(
   loss = nn_mse_loss(),
   optimizer = optim_adam,
   metrics = list(luz_metric_mae())
 ) %>%
 set_hparams(d_in = d_in,
             d_hidden = d_hidden,
             d_out = d_out) %>%
 fit(
   train_dl,
   epochs = 200,
   valid_data = valid_dl,
   callbacks = list(
     luz_callback_model_checkpoint(path = "./models/",
                                   save_best_only = TRUE),
     luz_callback_early_stopping(patience = 10)
   )
 )
```

使用这种配置，权重将被保存，但仅当验证损失下降时。如果十次 epoch 内没有改进（再次，在验证损失上），训练将停止。使用这两个回调，你可以选择任何其他指标作为决策依据，相关的指标也可能指的是训练集。

这里，我们看到在 111 个 epoch 后发生了早期停止：

```r
Epoch 1/200
Train metrics: Loss: 2.5803 - MAE: 1.2547
Valid metrics: Loss: 3.3763 - MAE: 1.4232
Epoch 2/200
Train metrics: Loss: 2.4767 - MAE: 1.229
Valid metrics: Loss: 3.2334 - MAE: 1.3909
...
...
Epoch 110/200
Train metrics: Loss: 1.011 - MAE: 0.8034
Valid metrics: Loss: 1.1673 - MAE: 0.8578
Epoch 111/200
Train metrics: Loss: 1.0108 - MAE: 0.8032
Valid metrics: Loss: 1.167 - MAE: 0.8578
Early stopping at epoch 111 of 200
```

## 14.3.2 `luz` 如何帮助设备

最后，让我们简要提及`luz`如何帮助进行设备放置。在通常的环境中，设备是 CPU，也许如果可用，还有 GPU。对于训练，数据和模型权重需要位于同一设备上。这可能会引入复杂性，并且至少需要额外的代码来保持所有组件同步。

使用`luz`，相关动作对用户来说是透明的。让我们以上面的预测步骤为例：

```r
fitted %>% predict(test_dl)
```

如果这段代码是在具有 GPU 的机器上执行的，`luz`将检测到这一点，并且模型的权重张量已经移动到那里。现在，对于上面的`predict()`调用，“幕后”发生的情况如下：

- `luz`将模型置于评估模式，确保权重不会被更新。
- `luz`将测试数据逐批次移动到 GPU 上，并获取模型预测。
- 这些预测随后被移回 CPU，以便调用者可以使用 R 进一步处理它们。（如`as.numeric()`、`as.matrix()`等转换函数只能作用于 CPU 上的张量。）

在下面的附录中，您可以找到如何手动实现训练-验证-测试工作流程的完整指南。您可能会发现这比我们上面所做的方法要复杂得多——而且它甚至没有涉及到指标，或者`luz`回调提供的任何功能。

在下一章中，我们将讨论现代深度学习的基本要素，这些要素我们尚未涉及；随后，我们将探讨专门用于处理不同任务和领域的特定架构。

## 14.3.3 基础准备：数据加载与模型定义

为了清晰起见，我们在此重复两件不依赖于您是否使用`luz`的事情：`dataloader()`准备和模型定义。

```r
# input dimensionality (number of input features)
d_in <- 3
# number of observations in training set
n <- 1000

x <- torch_randn(n, d_in)
coefs <- c(0.2, -1.3, -0.5)
y <- x$matmul(coefs)$unsqueeze(2) + torch_randn(n, 1)

ds <- tensor_dataset(x, y)

dl <- dataloader(ds, batch_size = 100, shuffle = TRUE)

train_ids <- sample(1:length(ds), size = 0.6 * length(ds))
valid_ids <- sample(setdiff(
  1:length(ds),
  train_ids
), size = 0.2 * length(ds))
test_ids <- setdiff(1:length(ds), union(train_ids, valid_ids))

train_ds <- dataset_subset(ds, indices = train_ids)
valid_ds <- dataset_subset(ds, indices = valid_ids)
test_ds <- dataset_subset(ds, indices = test_ids)

train_dl <- dataloader(train_ds,
                       batch_size = 100,
                       shuffle = TRUE
)
valid_dl <- dataloader(valid_ds, batch_size = 100)
test_dl <- dataloader(test_ds, batch_size = 100)

# dimensionality of hidden layer
d_hidden <- 32
# output dimensionality (number of predicted features)
d_out <- 1

net <- nn_module(
  initialize = function(d_in, d_hidden, d_out) {
    self$net <- nn_sequential(
      nn_linear(d_in, d_hidden),
      nn_relu(),
      nn_linear(d_hidden, d_out)
    )
  },
  forward = function(x) {
    self$net(x)
  }
)
```

## 14.3.4 手动实现训练循环

回想一下，使用`luz`后，您与观察训练和验证损失演变的唯一区别就是一个这样的片段：

```r
fitted <- net %>%
 setup(
   loss = nn_mse_loss(),
   optimizer = optim_adam
 ) %>%
 set_hparams(
   d_in = d_in,
   d_hidden = d_hidden, d_out = d_out
 ) %>%
 fit(train_dl, epochs = 200, valid_data = valid_dl)
```

然而，没有`luz`，需要注意的事情可以分为三个不同的类别。

首先，实例化网络，如果已安装 CUDA，则将其权重移动到 GPU 上。

```r
device <- torch_device(if
(cuda_is_available()) {
  "cuda"
} else {
  "cpu"
})

model <- net(d_in = d_in, d_hidden = d_hidden, d_out = d_out)
model <- model$to(device = device)
```

其次，创建一个优化器。

```r
optimizer <- optim_adam(model$parameters)
```

第三，最大的部分：在每个 epoch 中，迭代训练批次以及验证批次，当处理前者时执行反向传播，而当处理后者时只是被动地报告损失。

为了清晰起见，我们将训练逻辑和验证逻辑各自封装到它们自己的函数中。`train_batch()`和`valid_batch()`将从遍历相应批次的循环内部调用。这些循环反过来将为每个 epoch 执行。

虽然`train_batch()`和`valid_batch()`本身会触发通常的按顺序执行的动作，但请注意设备放置调用：为了模型能够接收数据，它们必须位于同一设备上。然后，为了进行均方误差计算，目标张量也需要位于那里。

```r
train_batch <- function(b) {
  optimizer$zero_grad()
  output <- model(b[[1]]$to(device = device))
  target <- b[[2]]$to(device = device)

  loss <- nn_mse_loss(output, target)
  loss$backward()
  optimizer$step()

  loss$item()
}

valid_batch <- function(b) {
  output <- model(b[[1]]$to(device = device))
  target <- b[[2]]$to(device = device)

  loss <- nn_mse_loss(output, target)
  loss$item()
}
```

在遍历 epoch 的循环中，有两行值得特别注意：`model$train()`和`model$eval()`。前者指示`torch`将模型置于训练模式；后者则相反。在我们这里使用的简单模型中，如果你忘记了这些调用，可能不会有什么问题；然而，当我们稍后使用正则化层如`nn_dropout()`和`nn_batch_norm2d()`时，正确调用这些方法至关重要。这是因为这些层在评估和训练期间的行为不同。

```r
num_epochs <- 200

for (epoch in 1:num_epochs) {
  model$train()
  train_loss <- c()

  # use coro::loop() for stability and performance
  coro::loop(for (b in train_dl) {
    loss <- train_batch(b)
    train_loss <- c(train_loss, loss)
  })

  cat(sprintf(
    "\nEpoch %d, training: loss: %3.5f \n",
    epoch, mean(train_loss)
  ))

  model$eval()
  valid_loss <- c()

  # disable gradient tracking to reduce memory usage
  with_no_grad({ 
    coro::loop(for (b in valid_dl) {
      loss <- valid_batch(b)
      valid_loss <- c(valid_loss, loss)
    }) 
  })

  cat(sprintf(
    "\nEpoch %d, validation: loss: %3.5f \n",
    epoch, mean(valid_loss)
  ))
}
```

这完成了我们对手动训练的概述，并且应该使我的断言更加具体，即使用`luz`可以显著减少偶然（例如，复制粘贴）错误的可能性。
