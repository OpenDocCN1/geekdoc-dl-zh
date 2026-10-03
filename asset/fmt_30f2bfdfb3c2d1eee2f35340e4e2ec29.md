
# 非线性回归模型拟合与评估

## 数据准备与模型拟合

首先，我们使用`numpy`生成一组从1960年到2015年的数据点，并对其进行归一化处理：

```python
x = np.linspace(1960, 2015, 55)
# Normalize x
x = x / max(x)
plt.figure(figsize=(8,5))
y = sigmoid(x, popt[0], popt[1])
# Plotting the original data points
plt.plot(xdata, ydata, 'ro', label='data')
# Plotting the fitted prediction line
plt.plot(x, y, linewidth=3.0, label='fit')
plt.legend(loc='best')
plt.ylabel('GDP', color='r', fontsize=18)
plt.xlabel('Year', color='r', fontsize=18)
plt.xticks(color = 'y')
plt.yticks(color = 'y')
plt.show()
```

![拟合曲线](img/557ca97aa844c015f2917f41335cf87c.png)

曲线数据点上拟合的模型蓝线…

正如我们所看到的，它看起来非常适合，但是让我们来评估一下我们的模型…

![模型评估](img/a9418a2ff023a09f2b5f06b474c078f4.png)

## 模型评估

首先，让我们将数据分成训练和测试数据集。

```python
msk = np.random.rand(len(df)) < 0.8 
train_x = xdata[msk] 
test_x = xdata[~msk] 
train_y = ydata[msk]
test_y = ydata[~msk]
```

接下来，我们使用训练集来构建模型，以提取理想参数：

```python
popt, pcov = curve_fit(sigmoid, train_x, train_y)
# Remember popt saves the ideal parameters from curve_fit method
# While pcov stores the covariance
print('Ideal params are: ', popt)
>>
Ideal params are:  [670.91888462   0.99708276]
```

现在，我们使用测试集进行预测：

```python
y_hat = sigmoid(test_x, *popt)
# *popt means unpack popt into popt[0] and popt[1]
```

## 评估指标

```python
mean_abs_error = np.mean(np.absolute(y_hat - test_y))
mean_squ_error = np.mean(np.absolute((y_hat - test_y) **2))
print("Mean absolute error: %.2f" % mean_abs_error)
print("Residual sum of squares (MSE): %.2f" % mean_squ_error)
# Next let's check the R2 score, The coefficient of determination
from sklearn.metrics import r2_score
r_score = r2_score(y_hat, test_y)
print("R2-score: %.2f" % r_score)
>>
Mean absolute error: 0.04 
Residual sum of squares (MSE): 0.00 
R2-score: 0.95
```

**MAE = 0.4，MSE = 0.0，R2得分 = 0.95 (95%)**

## 总结

这需要大量的实践，但是很明显，正如我们在这个小数据集上看到的，通过曲线数据集拟合非线性回归线实际上是可能的。Python 有丰富的模块来帮助我们拟合一个模型来预测一个连续的甚至是分类的变量。

请随意浏览 Github 上的[笔记本](https://github.com/Blackman9t/Machine_Learning/blob/master/Non_LinearRegression.ipynb)了解更多细节，尤其是我们之前绘制的 NLR 图表。

干杯！

## 关于我

劳伦斯是技术层的数据专家，对公平和可解释的人工智能和数据科学充满热情。我持有 IBM 的**数据科学专业**和**高级数据科学专业**证书。我已经使用 ML 和 DL 库进行了几个项目，我喜欢尽可能多地编写函数代码，即使现有的库比比皆是。最后，我从未停止学习和实验，是的，我拥有几个数据科学和人工智能认证，并且我已经写了几篇强烈推荐的文章。

请随时在以下网址找到我：

- [Github](https://github.com/Lawrence-Krukrubo)
- [领英](https://www.linkedin.com/in/lawrencekrukrubo/)
- [推特](https://twitter.com/LKrukrubo)
