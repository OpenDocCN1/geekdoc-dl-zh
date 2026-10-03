
`Epoch: 700, loss:3.4417, mae:1.2700, mse:3.4417, val_loss:8.0492, val_mae:2.1486, val_mse:8.0492,`

`....................................................................................................`

`Epoch: 800, loss:2.8846, mae:1.0541, mse:2.8846, val_loss:8.2829, val_mae:2.1932, val_mse:8.2829,`

`....................................................................................................`

`Epoch: 900, loss:2.8237, mae:1.0353, mse:2.8237, val_loss:8.0768, val_mae:2.1924, val_mse:8.0768,`

`....................................................................................................`

使用存储在`history`对象中的统计数据来可视化模型的训练进度。

```
hist = pd.DataFrame(history.history)
hist['epoch'] = history.epoch
hist.tail()
```

| | loss | mae | mse | val_loss | val_mae | val_mse | epoch |
|---|---|---|---|---|---|---|---|
| 995 | 2.385883 | 0.943200 | 2.385883 | 8.485072 | 2.205178 | 8.485072 | 995 |

```
plotter = tfdocs.plots.HistoryPlotter(smoothing_std=2)
```

```
plotter.plot({'Basic': history}, metric = "mae")
plt.ylim([0, 10])
plt.ylabel('MAE [MPG]')
```

`Text(0, 0.5, 'MAE [MPG]')`

![](img/44f066e928a7d9cff8007e131e1a172e_1120_0.png)

```
plotter.plot({'Basic': history}, metric = "mse")
plt.ylim([0, 20])
plt.ylabel('MSE [MPG^2]')
```

`Text(0, 0.5, 'MAE [MPG]')`

![](img/44f066e928a7d9cff8007e131e1a172e_1121_0.png)

该图显示，在大约100个周期后，验证误差几乎没有改善，甚至有所恶化。让我们更新`model.fit`调用，以便在验证分数没有改善时自动停止训练。我们将使用一个`EarlyStopping`回调，它会在每个周期检查训练条件。如果经过一定数量的周期后仍未显示改善，则自动停止训练。你可以在此处了解更多关于此回调的信息。⁶

```
model = build_model()
# The patience parameter is the amount of epochs to check for improvement
early_stop = keras.callbacks.EarlyStopping(monitor='val_loss', patience=10)
early_history = model.fit(normed_train_data, train_labels,
                         epochs=EPOCHS, validation_split = 0.2, verbose=0,
                         callbacks=[early_stop, tfdocs.modeling.EpochDots()])
```

`Epoch: 0, loss:558.2405, mae:22.3958, mse:558.2405, val_loss:542.6919, val_mae:22.0385, val_mse:542.6919,`

`...................................................`

```
plotter.plot({'Early Stopping': early_history}, metric = "mae")
plt.ylim([0, 10])
plt.ylabel('MAE [MPG]')
```

`Text(0, 0.5, 'MAE [MPG]')`

![](img/44f066e928a7d9cff8007e131e1a172e_1122_0.png)

该图显示，在验证集上，平均误差通常在+/- 2 MPG左右。这好吗？我们将这个决定留给你。让我们看看模型在**测试**集上的泛化能力如何，我们在训练模型时没有使用这个测试集。这告诉我们，当我们在现实世界中使用该模型时，可以预期它的预测效果如何。

```
loss, mae, mse = model.evaluate(normed_test_data, test_labels, verbose=2)
print("Testing set Mean Abs Error: {:5.2f} MPG".format(mae))
```

```
3/3 - 0s - loss: 6.4735 - mae: 2.0304 - mse: 6.4735
Testing set Mean Abs Error:  2.03 MPG
```

##### 进行预测

最后，使用测试中心的数据预测MPG值。

```
test_predictions = model.predict(normed_test_data).flatten()
a = plt.axes(aspect='equal')
plt.scatter(test_labels, test_predictions)
plt.xlabel('True Values [MPG]')
plt.ylabel('Predictions [MPG]')
lims = [0, 50]
plt.xlim(lims)
plt.ylim(lims)
_ = plt.plot(lims, lims)
```

![](img/44f066e928a7d9cff8007e131e1a172e_1123_0.png)

看起来我们的模型预测得相当好。让我们看看误差分布。

```
error = test_predictions - test_labels
plt.hist(error, bins = 25)
plt.xlabel("Prediction Error [MPG]")
_ = plt.ylabel("Count")
```

![](img/44f066e928a7d9cff8007e131e1a172e_1123_1.png)

它不完全是高斯分布，但考虑到样本数量非常少，我们可能会预期到这一点。

### O.5 结论

本笔记本介绍了一些处理回归问题的技术。

- 均方误差（MSE）是回归问题中常用的损失函数（分类问题使用不同的损失函数）。
- 同样，用于回归的评估指标与分类不同。一个常见的回归指标是平均绝对误差（MAE）。
- 当数值输入数据特征的值具有不同的范围时，每个特征应独立缩放到相同的范围。
- 如果训练数据不多，一种技术是优先使用具有少量隐藏层的小型网络，以避免过拟合。
- 早停是一种防止过拟合的有用技术。

```
#
# Copyright (c) 2017 François Chollet
#
# Permission is hereby granted, free of charge, to any person obtaining a
# copy of this software and associated documentation files (the "Software"),
# to deal in the Software without restriction, including without limitation
# the rights to use, copy, modify, merge, publish, distribute, sublicense,
# and/or sell copies of the Software, and to permit persons to whom the
# Software is furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice shall be included in
# all copies or substantial portions of the Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL
# THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
# FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
# DEALINGS IN THE SOFTWARE.
```

有关使用TensorFlow核心进行时间序列预测的更多示例以及其他示例，请查看以下链接：

时间序列预测：

1. https://www.tensorflow.org/tutorials/structured_data/time_series

了解你的TensorFlow模型如何进行预测：

2. https://towardsdatascience.com/understand-how-your-tensorflow-model-is-making-predictions-d0b3c7e88500?gi=25db1e34e3f1

## 附录 P：Python 编程驱动人工智能与机器学习示例

本附录涵盖了供本卷读者回顾的示例，并展示了 Python 编程如何作为人工智能（AI）的驱动元素，以及与机器学习（ML）和深度学习（DL）的整合。

### P.1 Python 基础回顾-1

本节为本系列丛书的读者介绍一些简单的 Python 编程示例，以供复习。

1. 编写一个程序，使用`input()`提示用户输入姓名，然后向他们表示欢迎。

```python
#1:编写一个程序，使用 input() 提示用户输入姓名，然后向他们表示欢迎。
name=input("enter your name:")
"Hello and welcome to the class 326,%s."%name
```

`enter your name:Farah and Dinesh`

`'Hello and welcome to the class 326,Farah and Dinesh.'`

2. 编写一个程序，提示用户输入摄氏温度，将温度转换为华氏温度，并打印出转换后的温度。

```python
#2:编写一个程序，提示用户输入摄氏温度，将温度转换为华氏温度。
celsius=float(input("Enter the temperature in celsius:"))
fahrenheit=(celsius*1.8)+32
print("Temperature in fahrenheit is:",fahrenheit)
```

`Enter the temperature in celsius:44.4`

`Temperature in fahrenheit is: 111.92`

3. 编写一个程序，提示用户输入工作小时数和每小时费率以计算总工资。如果工作小时数超过 40，超出 40 的部分应按正常费率的 1.5 倍计算。

```python
#3:编写一个程序，提示用户输入工作小时数和每小时费率以计算总工资。
hrs = float(input("Enter Hours:"))
rate =float(input("Enter the Rate:"))
if hrs <= 40:
    print( hrs  * rate)
elif hrs > 40:
    print(40* rate + (hrs-40)*1.5*rate)
```

`Enter Hours:40`

`Enter the Rate:15`

`600.0`

4. 编写一个程序，重复读取数字，直到用户输入“done”。一旦输入“done”，就打印出数字的总和、计数和平均值。

```python
#4: 编写一个程序，重复读取数字，直到用户输入“done”。计算总和、计数和平均值。
total = 0
count = 0
average = 0
while True:
    number = input("Enter a number:")
    if number == "done":
        break
    total += float(number)
    count += 1
    average = total / count
print (total, count, average)
```

`Enter a number:20`

`Enter a number:30`

`Enter a number:50`

`Enter a number:done`

`100.0 3 33.333333333333336`

5. 修改以下程序以在给定列表中找到最小值：`largest = None` `print(‘Before:’, largest)` `for itervar in [3, 41, 12, 9, 74, 15]:` `if largest is None or itervar > largest:` `largest = itervar` `print(‘Loop:’, itervar, largest)` `print(‘Largest:’, largest)`.

```python
largest = None
print ('Before:', largest)
for itervar in [3, 41, 12, 9, 74, 15]:
    if largest is None or itervar > largest:
        largest = itervar
    print ('Loop:', itervar, largest)
print ('Largest:', largest)
```

```python
#5: 在给定列表中找到最小值：
smallest = None
print('Before:', smallest)
for itervar in [3, 41, 12, 9, 74, 15]:
    if smallest is None or itervar < smallest :
        smallest = itervar
    print('Loop:', itervar, smallest)
print('Smallest:', smallest)
```

`Before: None`

`Loop: 3 3`

`Loop: 41 3`

`Loop: 12 3`

`Loop: 9 3`

`Loop: 74 3`

`Loop: 15 3`

`Smallest: 3`

6. 重写工资计算程序，对加班时间按 1.5 倍费率计算，并创建一个名为`compute pay`的函数，该函数接受两个参数（小时数和费率）并返回工资。

```python
#6: 重写工资计算程序，对加班时间按 1.5 倍费率计算，并创建一个名为 computepay 的函数，该函数接受
两个参数（小时数和费率）并返回工资。
hours = input("Enter Hours:")
rate = input("Enter Rate:")
if float(hours) <= 40:
    def computepay(hours, rate):
        wages = float(hours) * float(rate)
        return wages
    x = computepay(hours, rate)
    print("Pay: ",x)
else:
    overhours = float(hours) - 40
    def computepay(overhours, rate):
        wages = (float(overhours) * float(rate) * 1.5) + (40 * float(rate))
        return wages
    x = computepay(overhours, rate)
    print("Pay: ",x)
```

`Enter Hours:45`

`Enter Rate:17`
