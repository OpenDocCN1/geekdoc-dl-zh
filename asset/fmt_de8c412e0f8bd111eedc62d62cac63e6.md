
```r
convnet <- nn_module(
 initialize = function() {
 self$model <- model_resnet18(pretrained = TRUE)
 for (par in self$parameters) {
 par$requires_grad_(FALSE)
 }
 self$model$fc <- nn_sequential(
 nn_linear(self$model$fc$in_features, 1024),
 nn_relu(),
 nn_linear(1024, 1024),
 nn_relu(),
 nn_linear(1024, 200)
 )
 },
 forward = function(x) {
 self$model(x)
 }
)
```

一如既往，我们运行了学习率查找器（fig. 18.3）。

```r
model <- convnet %>%
 setup(
 loss = nn_cross_entropy_loss(),
 optimizer = optim_adam,
 metrics = list(
 luz_metric_accuracy()
 )
 ) 

rates_and_losses <- model %>% lr_finder(train_dl)
rates_and_losses %>% plot()
```

![一条曲线，从左到右，最初保持平坦（直到大约 x=0.01），然后开始急剧上升，同时显示出很高的变异性。](img/5302967a65ea3a1846403411ee0307e1.png)

图 18.3：学习率查找器，在 Tiny Imagenet 上运行。具有迁移学习的卷积网络（ResNet）。

0.01 的最大速率看起来可能处于边缘，但我决定试一试。

```r
fitted <- model %>%
 fit(train_dl, epochs = 50, valid_data = valid_dl,
 callbacks = list(
 luz_callback_early_stopping(patience = 2),
 luz_callback_lr_scheduler(
 lr_one_cycle,
 max_lr = 0.01,
 epochs = 50,
 steps_per_epoch = length(train_dl),
 call_on = "on_batch_end"),
 luz_callback_model_checkpoint(path = "cpt_resnet/"),
 luz_callback_csv_logger("logs_resnet.csv")
 ),
 verbose = TRUE)
```

对我来说，这种配置在九个 epoch 后就已经提前停止，并且取得了迄今为止最好的结果：验证集上的最终准确率为 0.48。有趣的是，在这个设置中，准确率在训练集上最终比在验证集上还要差。

```r
Epoch 1/50
Train metrics: Loss: 3.4036 - Acc: 0.2322                                     
Valid metrics: Loss: 2.5491 - Acc: 0.3884
Epoch 2/50
Train metrics: Loss: 2.7911 - Acc: 0.3436                                     
Valid metrics: Loss: 2.417 - Acc: 0.4233
Epoch 3/50
Train metrics: Loss: 2.6423 - Acc: 0.3726                                     
Valid metrics: Loss: 2.3492 - Acc: 0.4431
...
...
Valid metrics: Loss: 2.1822 - Acc: 0.4868
Epoch 7/50
Train metrics: Loss: 2.4031 - Acc: 0.4198                                     
Valid metrics: Loss: 2.1413 - Acc: 0.4889
Epoch 8/50
Train metrics: Loss: 2.3759 - Acc: 0.4252                                     
Valid metrics: Loss: 2.149 - Acc: 0.4958
Epoch 9/50
Train metrics: Loss: 2.3447 - Acc: 0.433                                      
Valid metrics: Loss: 2.1888 - Acc: 0.484
Early stopping at epoch 9 of 50
```

在下一章中，我们继续探讨领域——图像——但改变任务：我们从分类转向分割。
