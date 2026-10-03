
Neptune 允许我们选择多个实验，并在仪表板上进行比较：

我们可以并排观察这两个实验，并比较每个列实验中的参数实际上如何影响训练集、测试集和验证集的损失。

## 版本化您的模型

Neptune 的一个有趣特性是能够对模型二进制文件进行版本控制，这样我们就可以在进行实验时跟踪不同的版本。

```py
neptune.log_artifact('xgb_classifier.pkl')
```

但是，在训练过程中调用`neptune_callback()`时，最后一次 boosting 迭代会毫不费力地自动记录到 Neptune。

## 结论

本教程的主要目标是帮助您快速开始使用 Neptune。工具非常容易，很难在 UI 中迷失。

我希望这篇教程对你有用，因为我设计它是为了涵盖真实数据科学用例的不同方面。我给你留一些参考资料，看看你是否觉得自己的求知欲还需要淬火：

此外，不要忘了查看 Neptune 文档网站和他们的 Youtube 频道，那里有你开始更有效工作所需的所有工具的深度报道：

别忘了查看我的 Github repo 获取本教程的完整代码：[海王星-零售](https://web.archive.org/web/20221206091240/https://github.com/aymanehachcham/Neptune-Retail)
