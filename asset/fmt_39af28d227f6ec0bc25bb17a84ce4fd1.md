
# 导入历史数据

既然你已经准备好了时间和资产变量，你只需要创建导入算法的结构。`get_quotes()` 函数就完成了这个任务：

```python
def get_quotes(time_frame, year = 2005, month = 1, day = 1,
                asset = "EURUSD"):
    if not mt5.initialize():
        print("initialize() failed, error code =", mt5.last_error())
        quit()
    timezone = pytz.timezone("Europe/Paris")
    time_from = datetime.datetime(year, month, day, tzinfo = timezone)
    time_to = datetime.datetime.now(timezone) + datetime.timedelta(days=1)
    rates = mt5.copy_rates_range(asset, time_frame, time_from, time_to)
    rates_frame = pd.DataFrame(rates)
    return rates_frame
```

注意，在 `get_quotes()` 函数中，你使用了 `pytz` 和 `pandas` 库。该函数首先定义了 Olson 时区²，你可以自行设置。以下是一个简短且不全面的列表，你可以根据自己的时区输入相应内容：

² 以其创建者 Arthur David Olson 命名，Olson 时区解决了与时区数据和夏令时规则相关的问题。它已成为开发人员和计算机系统准确处理时间相关功能和转换的重要资源。

- `America/New_York`
- `Europe/London`
- `Europe/Paris`
- `Asia/Tokyo`
- `Australia/Sydney`

接下来定义两个名为 `time_from` 和 `time_to` 的变量：

- `time_from` 变量包含导入数据起始日期的日期时间（例如，2020年1月1日）。
- `time_to` 变量包含导入数据结束日期的日期时间，它使用 `now` 变量来表示当前日期和时间。

下一步是创建一个变量，使用你指定的时间段导入金融数据。这是通过 `rates` 变量使用 `mt5.copy_rates_range()` 函数完成的。最后，使用 `pandas` 将数据转换为数据框。导入过程所需的最后一个函数是 `mass_import()` 函数。它让你能够使用变量选择时间框架，然后使用 `get_quotes()` 函数导入数据并将其格式化为数组。以下代码片段定义了 `mass_import()` 函数：

```python
def mass_import(asset, time_frame):
    if time_frame == 'H1':
        data = get_quotes(frame_H1, 2013, 1, 1, asset = assets[asset])
        data = data.iloc[:, 1:5].values
        data = data.round(decimals = 5)
    return data
```

`mass_import()` 函数会自动将数据框转换为数组，因此使用自动导入时你无需担心转换问题。

> 如果你得到一个空数组，你可能需要将 `year` 参数调得更高以获取数据。例如，如果你使用 `mass_import()` 函数得到一个空数组，可以尝试在 `get_quotes()` 函数中使用更近的年份（例如用“2014”代替“2013”）。

要从 2014 年初至今导入历史小时 EURUSD 数据，你可以输入以下内容（假设 `get_quotes()`、`now`、`frames` 和库已经定义）：

```python
# 定义货币对范围
assets = ['EURUSD', 'USDCHF', 'GBPUSD', 'USDCAD']
# 重新定义 mass_import 函数以切换到默认的 2014 年
def mass_import(asset, time_frame):
    if time_frame == 'H1':
        data = get_quotes(frame_H1, 2014, 1, 1, asset = assets[asset])
        data = data.iloc[:, 1:5].values
        data = data.round(decimals = 5)
# 调用 mass_import 函数并将其存储在一个变量中
eurusd_data = mass_import(0, 'H1')
```

![](img/a1e5c5d79eba2ed48be421425cf1555d_189_0.png)

注意 `mass_import` 函数中如何使用 `return` 语句将历史数据存储在选定的变量中。

尽管 MetaTrader 5 有 macOS 版本，但 Python 库仅适用于 Windows。在 macOS 上需要使用 Windows 模拟器。对于 macOS 或 Linux 用户，你可能需要尝试手动导入方法（或使用名为 `pandas-datareader` 的库的第 7 章提出的替代方法）。

自动导入节省了大量时间，但即使是 Windows 用户也可能遇到令人沮丧的错误。因此，我将向你展示手动导入方法，你可以将其作为一种解决方案。在本书的 Github 页面上，你会找到一个名为 `Historical Data` 的文件夹。文件夹内有一些 Excel 格式的历史金融时间序列可供下载。

手动导入需要一个包含 OHLC 数据的 Excel 文件，该文件需要你从第三方下载（例如本书 GitHub 仓库提供的 Excel 文件）。在这种情况下，你可以使用 `pandas` 库导入它并将其转换为数组。

让我们以 `Daily_GBPUSD_Historical_Data.xlsx` 为例。从仓库（位于 `Historical Data` 中）下载该文件并将其存储在你的桌面上。Spyder 目录必须与该文件位于同一位置。简单来说，这意味着 Spyder 必须在你的桌面上查找 Excel 文件。要选择正确的目录，请单击箭头旁边的文件夹按钮。“目录”选项卡应如图 6-4 所示。

![](img/a1e5c5d79eba2ed48be421425cf1555d_189_1.png)

图 6-4. 选择正确文件夹后的“目录”选项卡

你应该会得到一个单独的窗口，你可以在其中选择桌面位置，然后确认选择。完成此操作后，选项卡应如图 6-5 所示。

![](img/a1e5c5d79eba2ed48be421425cf1555d_189_2.png)

图 6-5. 选择正确桌面位置后的“目录”选项卡

你使用 `read_excel()` 函数（`pandas` 内置函数，导入后即可访问）来获取 Excel 文件中的值。请遵循以下语法：

```python
# 将 Excel 文件导入 Python 解释器
my_data = pd.read_excel('Daily_GBPUSD_Historical_Data.xlsx.xlsx')
```

你应该会得到一个名为 `Daily_GBPUSD_Historical_Data.xlsx` 的数据框，它有五列不同的列，分别代表开盘价、最高价、最低价和收盘价。通常，在使用属于某个库的函数之前，你必须输入该库的名称；这就是为什么 `read_excel()` 前面有 `pd`。

> 由于兼容性问题，我建议 Windows 用户使用自动导入，macOS 用户使用手动导入。

## 总结

Python 是编程语言中的主要明星，深受开发者社区的广泛采用。掌握它是释放数据科学领域巨大潜力的关键。

下一章将讨论机器学习和不同的预测算法。主要目标是能够对算法进行编码并在金融数据上运行回测。你会看到，一旦你开始理解这个过程，它就变成了一种移除一个算法并插入另一个算法（如果它们具有相同的假设）的事情。热身章节已经结束，是时候开始编码了。

# 第7章

## 用于时间序列预测的机器学习模型

机器学习是人工智能的一个分支，专注于开发能够使计算机在没有明确编程的情况下学习并做出预测或决策的算法和模型，因此得名*学习*。机器学习涉及设计和构建能够自动从经验中学习和改进的系统，通常是通过分析和从大量数据中提取模式来实现。

本章介绍了使用机器学习模型进行时间序列预测的框架，并讨论了一些已知的算法。

## 框架

*框架*非常重要，因为它组织了整个研究过程的进行方式（从数据收集到性能评估）。拥有一个合适的框架可以确保回测的一致性，从而允许对不同的机器学习模型进行适当的比较。框架可以遵循以下按时间顺序的步骤：

1. 导入和预处理历史数据，这些数据必须包含足够多的数值以确保良好的回测和评估。
2. 执行*训练-测试*分割，将数据分成两部分，其中第一部分数据（例如，从2000年到2020年）保留用于训练算法，以便算法理解预测未来值的数学公式；第二部分数据（例如，从2020年到2023年）保留用于测试算法在从未见过的数据上的性能。
3. 使用算法拟合（训练）和预测（测试）数据。
4. 运行性能评估算法，以了解模型过去的性能。

> *训练集*也称为*样本内数据*，而*测试集*也称为*样本外数据*。

框架的第一步在第6章中讨论过。你现在应该已经能够使用Python轻松导入历史数据了。训练-测试分割将历史数据分为一个训练（样本内）集和一个测试（样本外）集。模型在训练集上被拟合（训练）以找到一个隐含的预测函数；而在测试集上，则应用并在训练集上计算得到的预测函数并对其进行评估。理论上，如果模型在测试集上表现良好，那么它很可能成为交易策略的一个潜在候选者，但这仅仅是第一步，现实情况比这要复杂得多。

为了确保一切顺利进行，请从GitHub仓库下载`master_function.py`，然后将Python解释器（例如，Spyder）的目录设置为与下载文件相同的位置，这样你就可以将其作为库导入并使用其函数。例如，如果你将文件下载到桌面，你可能需要按照第6章图6-5所示设置目录。目录的选择通常位于Spyder的右上角（在变量资源管理器的上方）。

> 如果你不想导入`master_function.py`，你也可以在解释器中将其作为普通文件打开并执行，这样Python就会定义其中的函数。然而，每次重启内核时你都必须这样做。

现在，预处理（转换）时间序列并将其分割成四个不同的数组（或者如果你愿意的话，数据框），每个数组都有其用途：

- *数组 `x_train`*：样本内的特征集（即自变量），用于解释你想要预测的变量的变动。它们是预测因子。
- *数组 `y_train`*：样本内的因变量集（即正确答案），你希望模型基于这些数据来校准其预测函数。
- *数组 `x_test`*：样本外的特征集，将用作模型的测试，以查看其在这种从未见过的数据上的表现。
- *数组 `y_test`*：包含模型必须逼近的真实值。换句话说，这些是将与模型预测进行比较的正确答案。

在分割之前，了解正在预测什么以及用什么来预测它非常重要。在本章中，将使用滞后价格差异（收益率）进行预测。通常，在执行此操作之前必须进行一些测试，但为了简单起见，我们省略这些测试，并假设过去500个每日欧元/美元收益率对当前收益率具有预测能力，这意味着你可以找到一个预测公式，使用过去的500个观测值来预测下一个值：

- 因变量（预测目标）：每日时间框架下欧元/美元的 t+1 收益率。这也称为 *y* 变量。
- 自变量（输入）：欧元/美元过去500个每日收益率。这些也称为 *x* 变量。

图7-1显示了欧元/美元在特定时间段内的每日收益率。注意其平稳的外观。根据ADF检验（在*第3章*中看到），收益率数据集似乎是平稳的，适用于回归分析。

在本章中，特征（$x$ 值）将是欧元/美元的滞后每日价格差异。$^1$ 在后续章节中，使用的特征将是滞后收益率或技术指标的值。请注意，你可以使用任何你认为值得考虑作为预测因子的特征。

选择每日时间框架对于希望获得日内视图以帮助他们在交易日内进行交易并在收盘前平仓的交易者来说是理想的。

让我们使用虚拟回归模型作为第一个基本示例。*虚拟回归*是一种比较机器学习算法，仅用作基准，因为它使用非常简单的规则进行预测，不太可能增加任何真正的预测价值。虚拟回归的真正效用是看看你的真实模型是否优于它。作为提醒，机器学习算法遵循以下步骤：

1. 导入数据。
2. 预处理和分割数据。
3. 训练算法。
4. 使用训练参数在测试数据上进行预测。同时，也在训练数据上进行预测以进行比较。
5. 绘制并评估结果。

首先导入本章所需的库：

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
from master_function import data_preprocessing, mass_import
from master_function import plot_train_test_values
from master_function import calculate_accuracy, model_bias
from sklearn.metrics import mean_squared_error
```

现在导入你将使用的算法的特定库：

```python
from sklearn.dummy import DummyRegressor
```

下一步是导入和转换收盘价数据。记住，你正在尝试预测每日收益率，这意味着你必须只选择收盘价列，然后对其应用差分函数，使价格变为差分价格：

> $^1$ 为简单起见，价格差异将被称为收益率。通常，收益率也可以表示时间序列的百分比收益。

```python
# Importing the differenced close price of EURUSD daily time frame
data = np.diff(mass_import(0, 'H1')[:, 3])
```

在金融领域，术语*收益率*通常指投资或特定资产产生的收益或损失，可以通过计算资产当前价值与其之前某个时间点的价值之间的差值来计算。这本质上是差分的一种形式，因为你正在计算资产价值的变动或差异。

在时间序列分析中，差分是一种常用的技术，用于使时间序列数据平稳化，这有助于各种分析。差分涉及将连续的观测值相互减去，以去除趋势或季节性，从而专注于数据中的变化。

接下来，设置算法的超参数。对于这些基础算法，超参数是滞后阶数（预测变量的数量）和数据的分割比例：

```python
# Setting the hyperparameters
num_lags = 500
train_test_split = 0.80
```

`train_test_split` 为 0.80 意味着 80% 的数据将用于训练，而剩下的 20% 将用于测试。

用于分割和定义回测所需四个数组的函数可以定义如下：

```python
def data_preprocessing(data, num_lags, train_test_split):
    # Prepare the data for training
    x = []
    y = []
    for i in range(len(data) - num_lags):
        x.append(data[i:i + num_lags])
        y.append(data[i + num_lags])
    # Convert the data to numpy arrays
    x = np.array(x)
    y = np.array(y)
    # Split the data into training and testing sets
    split_index = int(train_test_split * len(x))
    x_train = x[:split_index]
    y_train = y[:split_index]
    x_test = x[split_index:]
    y_test = y[split_index:]
    return x_train, y_train, x_test, y_test
```

## 创建训练集和测试集

```python
x_train, y_train, x_test, y_test = data_preprocessing(data, num_lags, train_test_split)
```

你现在应该能在变量浏览器中看到四个新数组。下一步是使用所选算法来训练数据：

```python
# 拟合模型
model = DummyRegressor(strategy='mean')
model.fit(x_train, y_train)
```

请注意，虚拟回归可以接受以下任一策略作为参数：

- **mean**：始终预测训练集的均值。
- **median**：始终预测训练集的中位数。
- **quantile**：始终预测训练集的指定分位数，需提供分位数参数。
- **constant**：始终预测用户提供的一个常数值。

从前面的代码可以看出，所选参数是均值。这自然意味着所有做出的预测都将是训练集（`y_train`）的均值。这就是为什么虚拟回归仅被用作基准，而不是一个严肃的机器学习模型。

下一步是在测试数据上进行预测，同时也在训练数据上进行预测以作比较。请注意，在训练数据上的预测没有价值，因为算法在训练期间已经见过这些数据，但了解算法在从未见过的数据上的表现是更差还是更好，还是很有意思的：

```python
### 样本内预测
y_predicted_train = np.reshape(model.predict(x_train), (-1, 1))
# 样本外预测
y_predicted = np.reshape(model.predict(x_test), (-1, 1))
```
