
`plot_train_test_values(100, 50, y_train, y_test, y_predicted)`

图11-6将预测值与真实测试值进行了比较。

![](img/a1e5c5d79eba2ed48be421425cf1555d_322_0.png)

图11-6. 训练数据（后跟测试数据（虚线）和预测数据（细线）；垂直虚线代表测试期的开始。使用的模型是LSTM回归算法。

以下是模型的结果：

- 训练准确率 = 59.39 %
- 测试准确率 = 51.82 %
- 训练集RMSE = 0.0163232045
- 测试集RMSE = 0.0122093494
- 样本内预测/训练相关系数 = 0.255
- 样本外预测/测试相关系数 = 0.015

调整模型并观察如何改进是非常有趣的。由于这些是周度预测，在优化模型并确保其不过拟合¹的前提下，良好的准确率可能是塑造您波段交易的第一步。值得注意的是，由于该算法试图预测金融工具的收益，因此使用的是`calculate_accuracy()`函数，而非`calculate_directional_accuracy()`。

![img/a1e5c5d79eba2ed48be421425cf1555d_323_0.png](img/a1e5c5d79eba2ed48be421425cf1555d_323_0.png)

尝试在MPF模式下运行本节中的算法，并看看能从中提取什么。执行此操作时，请记住该算法的局限性。

## 使用深度学习预测比特币的波动性

*比特币*是一种去中心化的数字货币，由化名*中本聪*的未知个人或实体于2009年创建。它是第一个推出的加密货币，至今仍是最知名和交易最广泛的加密货币。考虑到过去几年围绕它的巨大炒作，您可能不需要对比特币的介绍，但多了解一些知识总没有坏处。

比特币基于一种名为*区块链*的技术运行，这是一个分布式账本系统。与由政府或央行发行和监管的传统货币不同，比特币不受任何中央机构控制。

相反，它依赖于一个称为节点的对等计算机网络来验证和记录交易。如今，比特币在加密货币交易所被大量交易，用于投机以及对冲操作。最常交易的交易对是BTCUSD，即1个比特币相对于美元的价值。

图11-7显示了BTCUSD（以美元计价的比特币价值）的演变。

![img/a1e5c5d79eba2ed48be421425cf1555d_324_0.png](img/a1e5c5d79eba2ed48be421425cf1555d_324_0.png)

图11-7。自2014年以来BTCUSD的历史演变（线性刻度）。

您可以使用以下代码生成**图11-7**：

```python
import pandas as pd

# Manually importing BTCUSD values
my_data = pd.read_excel('Bitcoin_Daily_Historical_Data.xlsx')

# Renaming the columns
my_data.columns = ['Date', 'Open', 'High', 'Low', 'Close']

# Setting the date column
my_data['Date'] = pd.to_datetime(my_data['Date'])

# Charting
plt.plot(my_data['Date'], my_data['Close'], label = 'BTCUSD',
         color = 'black')
plt.legend()
plt.grid()
```

请确保您从[GitHub仓库](https://github.com)下载了历史BTCUSD数据，并将解释器的目录设置为与下载文件相同的文件夹。

**图11-7**是使用线性刻度绘制的，这意味着数据是在一个直线且均匀间隔的轴上表示的（10和20之间的间距与1230和1240之间的间距相同）。也可以使用所谓的对数刻度来绘制经历大幅跳跃的时间序列。

## 对数刻度还是线性刻度

*对数刻度*是一种在制图中使用的刻度，它通过对数变换来表示数据。在对数刻度中，数值之间的间距基于实际数值的对数，而不是它们的线性刻度。这意味着，在对数刻度上，例如1和10之间的距离与10和100之间的距离相同，而不是像线性刻度那样大10倍。

在绘制金融时间序列时使用对数刻度的重要性源于金融数据的性质及其呈现指数增长或衰减（如BTCUSD所示）的趋势。

金融市场经常经历价格或收益的大幅波动，使用对数刻度可以帮助更好地可视化和理解这些变化。在交易术语中，线性刻度图表通常称为*lin图表*，对数刻度图表则称为*log图表*。

在绘制金融时间序列时使用对数刻度有助于提供更准确的数据表示，便于分析增长率，并增强识别金融市场趋势和模式的能力。

**图11-8**显示了BTCUSD（以美元计价的比特币价值）在对数刻度上的演变。

![img/a1e5c5d79eba2ed48be421425cf1555d_325_0.png](img/a1e5c5d79eba2ed48be421425cf1555d_325_0.png)

使用以下代码，通过`plt.semilogy()`函数生成图11-8：

```python
plt.semilogy(my_data['Date'], my_data['Close'], label = 'BTCUSD',
            color = 'black')
plt.legend()
plt.grid()
```

![img/a1e5c5d79eba2ed48be421425cf1555d_326_0.png](img/a1e5c5d79eba2ed48be421425cf1555d_326_0.png)

单词*semilog*指的是将两个轴中的一个转换为对数刻度，而单词*log*指的是将两个轴都转换为对数刻度。

由于时间是线性的，您只需要转换*y*轴（这意味着数值），因此，从技术上讲，您使用的是半对数图表。这就是为什么`matplotlib()`函数被称为`plt.semilogy()`。

如果您更喜欢使用Python脚本导入BTCUSD值，请使用以下代码：

```python
import requests
import json
import pandas as pd
import numpy as np
import datetime as dt

# Selecting the time frame
frequency = '1h'

# Defining the import function
def import_crypto(symbol, interval = frequency):
    # Getting the original link from Binance
    url = 'https://api.binance.com/api/v1/klines'
    # Linking the link with the cryptocurrency and the time frame
    link = url + '?symbol=' + symbol + '&interval=' + interval
    # Requesting the data in the form of text
    data = json.loads(requests.get(link).text)
    # Converting the text data to a dataframe
    data = np.array(data)
    data = data.astype(np.float)
    data = data[:, 1:5]
    return data

# Importing hourly BTCUSD data
data = import_crypto('BTCUSDT')
```

让我们看看深度学习是否能利用其滞后值来帮助预测BTCUSD的波动性。

但首先，有两个问题亟待解答：

- 预测比特币的波动性有什么用？
- 如何计算比特币的波动性？

回答第一个问题，通过预测比特币的波动性，交易者有可能识别出价格波动加剧的时期并从中获利。同样，波动性预测也能提供市场情绪的见解。当投资者预期不确定或动荡的市场状况时，可能表明缺乏信心，导致市场动态发生潜在变化。

回答第二个问题，您可以对收盘价使用滚动标准差度量。这使您能够创建一个反映比特币历史波动性的新时间序列。

![img/a1e5c5d79eba2ed48be421425cf1555d_327_0.png](img/a1e5c5d79eba2ed48be421425cf1555d_327_0.png)

通常，波动性增加是市场压力和恐惧的迹象，这转化为看跌基调。相比之下，波动性减少是市场健康稳定的标志，这转化为看涨市场。这种关系并非完美，其他变量也可能影响它。例如，如果您计算比特币每日收盘价与10日滚动波动性的相关系数，您会发现它是正的（在某些时期，它是极端正的）。比特币以狂热的资产而闻名，其上涨伴随着一种称为FOMO（害怕错过）的现象。这种心理偏见是市场泡沫的基石之一，每个人都持续买入，希望能从行情中获利。

预测分析的第一步是了解您正在处理的数据。提醒一下，波动性是指金融工具（如股票、债券、商品或货币）在特定时间段内价格变化或波动的程度。它是该特定资产离散程度的统计度量。

**图11-9**显示了通过滚动标准差计算得出的比特币10日波动性的最新值。最新值表明，最近价格变动大部分时间在10日均值附近约500美元范围内波动（关于标准差的更深入理解，请参阅**第3章**）。

![](img/a1e5c5d79eba2ed48be421425cf1555d_328_0.png)

图11-9. 比特币滚动10日标准差作为波动率的代理指标。

让我们开始吧。对于这个任务，让我们手动将BTCUSD导入解释器。首先，导入所需的库：

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
from keras.models import Sequential
from keras.layers import Dense, LSTM
from master_function import add_column, delete_row, volatility
from master_function import data_preprocessing, plot_train_test_values
from master_function import calculate_directional_accuracy
from sklearn.metrics import mean_squared_error
from statsmodels.tsa.stattools import adfuller
```

接下来，使用*pandas*导入数据：

```python
data = pd.read_excel('Bitcoin_Daily_Historical_Data.xlsx').values
```

下一步是计算波动率。其函数定义在`master_function`中，由于你已经导入了它，应该可以直接使用：

```python
data = volatility(data, 10, 0, 1)
data = data[:, -1]
```

你需要检查平稳性。如果数据是平稳的，那么就可以用于训练。否则，你可能需要对其进行转换。以下代码对比特币10日波动率应用ADF检验：

```python
print('p-value: %f' % adfuller(data)[1])
```

输出如下：

```
p-value: 0.120516
```

看起来波动率值是非平稳的。让我们尝试差分：

```python
data = np.diff(data)
```

![](img/a1e5c5d79eba2ed48be421425cf1555d_329_0.png)

你也可以应用分数差分来保留一点记忆性。

图11-10显示了比特币10日差分波动率的最新值。

![](img/a1e5c5d79eba2ed48be421425cf1555d_329_1.png)

图11-10. 比特币滚动10日标准差（差分后）。

下一步是设置超参数并像往常一样准备数组：

```python
num_lags = 300
train_test_split = 0.80
neurons = 80
num_epochs = 100
batch_size = 500

# Prepare the arrays
x_train, y_train, x_test, y_test = direct_mpf(data,
                                            num_lags,
                                            train_test_split,
                                            forecast_horizon)
```

为了符合LSTM架构，自变量必须转换为三维数组。这是通过以下代码完成的：

```python
x_train = x_train.reshape((-1, num_lags, 1))
x_test = x_test.reshape((-1, num_lags, 1))
```

创建深度神经网络架构，包含几个额外层：

```python
# Create the LSTM model
model = Sequential()

# Adding a first layer
model.add(LSTM(units = neurons, input_shape = (num_lags, 1)))

# Adding a second layer
model.add(Dense(neurons, activation = 'relu'))

# Adding a third layer
model.add(Dense(neurons, activation = 'relu'))

# Adding a fourth layer
model.add(Dense(neurons, activation = 'relu'))

# Adding the output layer
model.add(Dense(units = forecast_horizon))

# Compiling the model
model.compile(loss = 'mean_squared_error', optimizer = 'adam')
```

现在，拟合数据并进行预测：

```python
model.fit(x_train, y_train, epochs = num_epochs, batch_size = batch_size)
y_predicted = model.predict(x_test)
```

**图11-11** 比较了预测值与测试值。

![](img/a1e5c5d79eba2ed48be421425cf1555d_330_0.png)

*图11-11. 预测比特币波动率；所用模型是LSTM回归算法。*

以下是模型的结果：

```
Accuracy Train = 66.56 %
Accuracy Test = 63.59 %
RMSE Train = 95.6086778521
RMSE Test = 186.1401365824
Correlation In-Sample Predicted/Train = 0.807
Correlation Out-of-Sample Predicted/Test = 0.56
```

请记住，由于回测期间、时间粒度、交易成本、不同经纪商的报价、不同的超参数和不同的随机化，回测结果可能会有显著差异。优化是一个关键组成部分，在对算法形成看法之前必须对结果进行验证。因此，你的任务是改进结果并获得更好的波动率预测。

你可能还想知道，你是否能以比随机猜测更好的精度直接预测比特币的回报。答案是肯定的，如果你需要一些可能有助于预测比特币回报的输入想法，请查看以下非详尽的列表：

- *历史价格数据及其衍生品*：使用历史价格数据是预测回报的一个基本方面。你可以包括诸如每日、每周或每月的价格变化、移动平均线和价格波动率等特征。
- *交易量*：比特币的交易量提供了关于市场活动水平和流动性的宝贵信息。更高的交易量通常伴随着显著的价格变动。
- *市场情绪指标*：来自社交媒体平台、新闻文章或论坛的情绪分析可以帮助评估市场对比特币的整体情绪。比特币的恐惧与贪婪指数是一个很好的候选指标，因为它每天发布，并使用许多基础变量来计算其值。²
- *网络指标*：比特币的区块链数据提供了有用的指标，例如交易数量、哈希率和难度水平。这些指标反映了比特币网络的活动和健康状况，这会影响价格。
- *市场指标*：考虑使用通用市场指标，如标普500指数或VIX作为外部变量。加密货币，包括比特币，有时会与传统金融市场表现出相关性。
- *加密货币特定指标*：其他特定于加密货币领域的指标，如所有加密货币的总市值和比特币的主导比率，可以提供对更广泛市场状况的见解。
- *技术指标*：各种技术分析指标，如RSI和波动率，可以提供对潜在价格趋势和反转的见解。
- *谷歌趋势*：监控谷歌趋势上与比特币相关的搜索词的受欢迎程度，可以提供对公众兴趣和潜在价格走势的见解。
- *加密货币交易所数据*：来自加密货币交易所的数据，如未平仓合约、资金费率和清算数据，可以提供对市场动态和潜在价格变动的见解。

> 2 该指数用于衡量加密货币市场投资者的情绪和感受。它提供一个0到100的数值，数值越低表示极度恐惧，数值越高表示极度贪婪。该指数旨在帮助交易者和投资者根据当前情绪识别潜在的市场转折点。

## 训练的实时可视化

训练过程中会发生什么？当然，当你查看每个epoch的进度条时，可以看到训练正在进行：

```
Epoch 1/100
9/9 [==============================] - 3s 77ms/step - loss: 0.0052
Epoch 2/100
```
