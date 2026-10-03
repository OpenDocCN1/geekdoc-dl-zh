
当我们使用这个模型时，我们以非差分时间序列和模型顺序传递它。当我们想对时间序列数据进行一次差分，然后应用`ARMA(2，1)`模型时，这是通过使用`ARIMA(2，1，1)`模型实现的。在我们声明了差分参数之后，我们就不再需要担心差分了。我们像以前一样拟合模型并做出预测。差分和集成步骤都由模型对象负责。对于非平稳时间序列，这是一种更简单的预测方法！

> 我们仍然必须小心选择合适的差异量。请记住，我们只对数据进行差分，直到它稳定为止。我们将在应用我们的模型之前解决这个问题，使用增强的`Dicky-Fuller`测试来决定差序。因此，当我们开始应用一个模型时，我们已经知道我们应该应用的差异程度。

让我们将此应用于真实数据。将要使用的数据是[**亚马逊股票价格数据**](https://github.com/youssefHosni/Time-Series-With-Python/blob/main/Arima%20Models%20in%20Python/amazon_close.csv) **。我们将应用这两种方法。首先对具有差异的数据使用`ARMA`模型，并使用具有内置差异的`ARIMA`模型。**

首先，数据将被上传和绘制。

![](img/8bdb77e3b21be25ad97df8dea40d3e32.png)

亚马逊股价随时间变化。

首先，我们将应用`Adfuller-Dickey`检验来了解时间序列是否是平稳的。

这样做的结果如下：

![](img/b62cc2a08581a04f86a97c144fcb48b7.png)

`p`值大于`0.05`，因此我们不能拒绝零假设，时间序列被认为是非平稳的。因此，我们将取第一个差值，并用`Adfuller-Dickey`检验来检验它是否是稳定的。

![](img/4cc1c18b63310cb0af91e1841dbe6011.png)

对亚马逊股价时间序列进行一阶差分后的`p`值小于`0.05`，因此我们可以拒绝零假设，现在的数据被认为是平稳的。对于建模步骤，我们可以遵循上面提到的两条路径之一。首先，使用`ARMA`模型，应用于一阶差分的数据。然后`np.cumsum`函数将用于预测实际数据，而不是有差异的数据。

第二种方法是使用`ARIMA`模型，使用实际数据，并使用`ARIMA`函数中的差异参数。

在本文的第 2 部分，我们将讨论如何使用自相关函数（`ACF`）和偏自相关函数（`PACF`）图选择最佳模型参数，并使用阿凯克信息标准（`AIC`）和贝叶斯信息标准（`BIC`）来缩小我们的选择范围。之后，我们将讨论`Box-Jenkins`方法，该方法将帮助您从原始时间序列转换为可用于生产的模型。然后我们将讨论如何将此应用于季节性时间序列。

# 3.参考

[1].[https://app.data.camp.com/learn/courses/ARIMA-models-in-python](https://app.datacamp.com/learn/courses/arima-models-in-python)

[2].https://www.statsmodels.org/devel/generated/statsmodels.TSA.ARIMA.model.ARIMA.html

[](https://youssefraafat57.medium.com/membership) [## 加入我的介绍链接媒体-优素福胡斯尼

### 阅读 Youssef Hosni(以及媒体上成千上万的其他作家)的每一个故事。您的会员费直接支持…

youssefraafat57.medium.com](https://youssefraafat57.medium.com/membership) 

*感谢阅读！如果你喜欢这篇文章，一定要鼓掌（高达 50！）并在* [*LinkedIn*](https://www.linkedin.com/in/youssef-hosni-b2960b135/) *上与我联系，并在*[*Medium*](https://youssefraafat57.medium.com/)*上关注我的新文章*
