
在执行拟合代码块之后，我们将有一个标记为`checkpoint1.h5`的保存的检查点，使用它我们可以直接加载我们的模型的最佳权重，并开始用它直接进行预测。没有必要再次重新训练整个模型。

我们现在将再次参考工作环境，注意我们可以找到一个新创建的名为`logs1`的目录。`logs1`目录包含培训和验证事件，我们将利用这些事件来理解和分析培训和验证组件。生成的图表将为我们提供一个简短的描述，并让我们了解随着时代的增加，损失和验证损失的表现。要访问这些图形，请在各自的工作区中打开命令提示符，并在激活各自的虚拟环境后键入以下命令：`tensorboard - logdir= "。/logs1 "`。

在执行以下内容之后，您应该能够从您的 web 浏览器访问您的本地主机，这应该会将您引导到您可以查看的张量板图形。现在让我们继续分析训练和验证损失图。

```py
from IPython.display import Image 

pil_img = Image(filename='image1.png')
display(pil_img)
```

![](img/d3e231714c6fe2669b95124993d2c0f0.png)

Image By Author

由于张量板图在第一幅图像中似乎没有给出精确的所需值，所以让我们放大一点，放大一点，以便更仔细地分析这些值。

```py
pil_img = Image(filename='image2.png')
display(pil_img)
```

![](img/1c47f2f2d1322e3481a26b705671ba2e.png)

Image By Author

从第二幅图像中，可以清楚地看到，训练损失和验证损失都随着时期的增加而减少。因此，我们可以确定模型的拟合过程工作得相当好，因为模型随着时代数量的增加而不断改进。

## 预测和评估

在接下来的几个代码块中，我们将使用模型中的预测函数对定型和测试数据分别进行预测。需要注意的是，我们之前已经将训练和测试数据的值范围从 0 转换为 1，以便更快、更有效地进行计算。因此，现在应该使用`scaler`函数的逆变换属性来返回所需的值。通过使用这种程序方法，我们将获得我们需要达到的结果，因为获得的值被按比例缩小到它们的原始数字。

我们还将分析训练和测试数据的均方误差(MSE)参数。执行这项任务的方法相当简单。我们将需要两个额外的库，即`math`和`sklearn.metrics`。从`metrics`模块中，我们将导入均方误差函数，该函数将帮助我们有效地计算训练值和测试值与其各自预测值之间的均方误差。一旦我们计算、计算并获得了所需的 MSE 值，我们就可以确定这些 MSE 值的根并不太差，并且能够产生有效的结果。它们与所建立的模型相兼容，并可用于做出适当的预测。

```py
train_predict = model.predict(X_train_data)
test_predict = model.predict(X_test_data)

# Transform back to original form
train_predict = scaler.inverse_transform(train_predict)
test_predict = scaler.inverse_transform(test_predict)
```

```py
# Calculate RMSE performance metrics for train and test data

import math
from sklearn.metrics import mean_squared_error

print("Train MSE = ", math.sqrt(mean_squared_error(Y_train_data, train_predict)))
print("Test MSE = ", math.sqrt(mean_squared_error(Y_test_data, test_predict)))
```

最后，我们将评估我们的模型并分析众多参数。这里考虑从[到](https://machinelearningmastery.com/time-series-prediction-with-deep-learning-in-python-with-keras/)的小代码引用。我建议查看以下网站，以获得更多关于这个主题的信息。关于如何建立预测系统来评估和测试你的模型的更多细节，你可以查看这个[链接](https://github.com/krishnaik06/Stock-MArket-Forecasting)。下面的图形结构是一个例子，是我们在尝试进行相应预测时将获得的图形类型的简要表示。您可以根据提供的参考资料自行尝试这些方法。我不会在本文中涉及它们，因为我的目的只是提供一个关于这些概念的教育视角和观点。

![](img/77cdf74d910db3988feb353710515265.png)

Image By Author

由此，我们在 LSTMs 和深度学习的帮助下，成功构建了我们的股市预测模型。

## 结论

我们已经完成了堆叠 LSTM 深度学习模型的构建，该模型可用于股票市场价格预测、加密货币挖掘和趋势以及日常生活的许多其他方面。你甚至可以建立类似的模型来理解每天的天气模式等等。利用深度学习进行时间序列预测的领域非常难以探索。它为我们提供了各种各样的机会，让我们致力于许多不同类型的独特项目，并构建深度学习模型。这些建立的深度学习模型将为我们思考许多时间序列问题的工作创造一种惊人的方法。

上一篇文章讨论了与时间序列预测相关的大多数常见主题。请阅读本系列的第 1 部分，以便更直观地理解大多数概念。第一部分从概念上概述了时间序列预测的一些基本主题所需的知识，并包括对第二部分内容的一些理论解释。在本文提供的 Jupyter 笔记本的帮助下，您可以随意探索和尝试各种集成来提高模型的性能并创建更多的创新项目。

感谢大家阅读这个由两部分组成的系列。在以后的文章中，我们将涉及更多关于 GANs、预测、NLP 模型等主题。在那之前，享受编码并坚持练习！
