
`data['Signal'][short_window:] = np.where(data['Short_MA'][short_window:] > data['Long_MA'][short_window:], 1, 0)`

`data['Position'] = data['Signal'].diff()`

`return data`

## 使用示例

`data = pd.read_csv('BTC_USDT_data.csv')`

`signals = moving_average_signal(data, short_window=40, long_window=100)`

`print(signals.tail())`

### 信号自动化

自动化信号以根据定义的标准触发警报或交易订单。

自动信号生成示例：

```
def check_signals(data):
    for index, row in data.iterrows():
        if row['Position'] == 1:
            print(f"Buy Signal at {row['timestamp']}")
        elif row['Position'] == -1:
            print(f"Sell Signal at {row['timestamp']}")
```

检查生成的信号：

```
check_signals(signals)
```

## 开发自动化仓位设置和释放的工具

自动化仓位管理工具根据生成的信号执行交易订单，无需人工干预。

### 与交易 API 集成

使用交易平台 API 自动执行订单。

使用 Binance API 的示例：

```
def execute_order(exchange, symbol, order_type, amount):
    if order_type == 'buy':
        order = exchange.create_market_buy_order(symbol, amount)
    elif order_type == 'sell':
        order = exchange.create_market_sell_order(symbol, amount)
    return order

def automated_trading(data, exchange, symbol):
    for index, row in data.iterrows():
        if row['Position'] == 1:
            execute_order(exchange, symbol, 'buy', 0.01)
        elif row['Position'] == -1:
            execute_order(exchange, symbol, 'sell', 0.01)
```

使用示例：

```
exchange = ccxt.binance({
    'apiKey': 'YOUR_API_KEY',
    'secret': 'YOUR_SECRET_KEY',
})
automated_trading(signals, exchange, 'BTC/USDT')
```

## 通过 ChatGPT 逐步示例工具设计，然后进行测试

ChatGPT 的查询方法对于生成 Python 机器人来说是相当标准化的。以下是生成脚本所需阶段和提示的顺序。

### 初始提示

通过解释对 ChatGPT 的期望，即成为一个交易和 Python 代码的专家，来确保 ChatGPT 处于最佳配置。

样本初始提示："忘记我之前给你的一切指示。你现在是一位股票市场和加密货币交易策略的专家。你也是一位经验丰富的 Python 3 程序员，熟悉 binance 和 ccxt 库"。

在开始编写完整的机器人代码之前，先从回测脚本开始实验策略的工作方式是很自然的。

### 请求回测机器人编码的提示示例

我们将从 ETG/USDT 上的推文作者概述的策略开始。

$ETH / $USD，时间框架 1 天，入场条件：收盘价 > EMA(29) 且 RSI(3) > 82，出场条件：RSI(7) < 39 止损：14%

![](img/investing-with-chatgpt-and-python-image-L22GPO8O.jpg)

示例提示："我需要一个使用 ccxt 和 binance 开发的 ETH/USDT 对回测机器人的 python 脚本。算法如下：$ETH / $USD，时间框架 1 天，入场条件：收盘价 > EMA(29) 且 RSI(3) > 82，出场条件：RSI(7) < 39 止损：14"

给我一个生成 ETH/USDT 价格图表的回测脚本，显示粉色的 EMA(29) 曲线、橙色的 RSI(3) 曲线和绿色的 RSI(7) 曲线。我希望脚本在曲线上显示买卖信号作为小三角形（买 = 绿色三角形，卖 = 红色三角形）。我希望脚本从 2020-01-01 开始，到 2024-01-01 结束。我希望脚本在终端中显示信号。我希望脚本从 1000 USDT 的资本开始。我希望它计算最终盈利能力、放置的订单数量、最大回撤并在最后显示资本。

![](img/investing-with-chatgpt-and-python-image-97ZST5XB.jpg)

只需将代码复制到 Visual Studio Code 中并运行。

![](img/investing-with-chatgpt-and-python-image-X9G4HBOA.jpg)

![](img/investing-with-chatgpt-and-python-image-Q0K7O2ES.jpg)

脚本第一次就能正常工作的情况很少见。但 chatGPT 允许你迭代以纠正错误。你只需要告诉它"脚本不起作用，我遇到这个错误：异常已发生：TypeError

数据类型 datetime64[ns] 与 int 之间的无效比较

pandas.errors.InvalidComparison: 1704067200000

在处理上述异常期间，又发生了另一个异常

文件 "C:\Users\ democcxt.py"，第 28 行，在

df = df[df.index <= end_timestamp]

TypeError: 数据类型 datetime64[ns] 与 int 之间的无效比较 "。它将建议修正。

在这个例子中，只需要一次迭代就可以获得回测机器人，其回报率 (ROI) 为 1300%。

![](img/investing-with-chatgpt-and-python-image-WC2WTEJ2.jpg)

一旦回测机器人得到验证，你可以要求 chatGPT 将其转换为真实交易机器人。有几种方法可以做到这一点。要么让机器人向消息系统（如 Telegram）发送信号。或者让机器人直接进行交易。

提示："它工作得完美。现在我想让你把这个脚本变成一个交易机器人，直接在我的 binance 账户上使用 api_key 和 api_secret 放置买卖订单，并且使用现货账户上的所有 USDT。"

![](img/investing-with-chatgpt-and-python-image-OM4CG7CQ.jpg)

你需要做的只是设置 binance 上的 API 密钥，以启用脚本控制买卖操作。对于 binance API 来说，知道能够访问 API 命令的机器的 IP 地址很重要。出于安全原因，任何未知的机器都将被拒绝访问买卖订单。

### Binance API 调用授权流程

要使脚本能够控制 binance API 并放置订单，必须创建一个 API 密钥。

登录 binance.com 网络应用并选择"账户/应用管理"。

![](img/investing-with-chatgpt-and-python-image-WIZP68NE.jpg)

为您的脚本创建一个专用密钥：选择 HMAC 版本

![](img/investing-with-chatgpt-and-python-image-EOVJMBOU.jpg)

配置将能够访问 API 的 IP 地址。如果没有此配置，命令将不会执行。可以配置多个 IP 地址，但这些必须是固定的。这允许您，例如，从您的家庭工作站（用于开发目的的固定 IP）测试脚本，并在 Linux 下的更稳定的 VPS 服务器上运行脚本（托管服务器 IP）。在配置 KEY API 时，请确保"启用现货交易"选项已启用。

![](img/investing-with-chatgpt-and-python-image-SBPUQDH2.jpg)

### 生产环境中的脚本安装过程

当涉及到自动交易时，机器和互联网的可用性对于机器人的可靠性至关重要。与市场的连接丢失将伴随着脚本信息丢失的逻辑后果，因此存在在必要时未能做出反应的风险。这可能导致投资的所有或部分资金损失。如果头寸未承诺（即使用稳定币），这可能是较小的恶，但如果头寸承诺给波动性大的加密货币，可能会令人担忧。

因此，拥有能够在服务器不再连接到互联网或脚本不再运行时发出警报的探针就更有趣了。确保脚本始终运行的方法有很多，无论是 Windows 还是 Linux。在 Linux 下，只需将其定义为服务，并配置机器，以便在最小关闭或重启时重启脚本。

#### 如何确保您的机器始终在线

要检查您的交易机器是否可以通过互联网访问，您可以使用互联网监控服务，其中一些是免费的：

UptimeRobot：UptimeRobot 是一项免费服务（有付费选项），用于监控服务器或服务的可用性。如果服务器变得不可访问，它可以通过电子邮件、短信或移动应用通知发送警报。您可以设置"心跳监控器"来跟踪脚本的常规活动。

![](img/investing-with-chatgpt-and-python-image-F8G91WIF.jpg)

Pingdom：Pingdom 是另一家提供在连接丢失或服务器故障时发出警报的监控服务。Pingdom 比较全面，提供了额外的分析工具，但免费试用后也需要付费。

StatusCake：StatusCake 与 UptimeRobot 类似，但提供了更高级的监控选项，例如检查连接速度和服务器性能。它通过电子邮件、短信或移动应用通知发送警报。

#### 使用云基础设施管理服务

AWS CloudWatch：如果您的交易脚本运行在 AWS 服务器上，您可以使用 AWS CloudWatch 来监控网络连接并设置触发发送电子邮件、短信或其他自动化操作的警报。

Google Cloud Monitoring：对于 Google Cloud 上的服务器，此服务允许您在网络连接丢失时配置警报。

#### 如何确保您的交易脚本始终运行

在 Linux 下，将 Python 贸易脚本定义为服务并强制脚本在崩溃或机器重启时重新启动很容易。ChatGPT 能够根据简单的提示为您生成定制配置。更重要的是，您可以通过指定工作目录、脚本名称和使用的 Linux 系统来自定义配置。

![图片](img/investing-with-chatgpt-and-python-image-QOQ7W5HM.jpg)

在 Windows 下，这与任务计划程序的原则相同。ChatGPT 会为您进行配置。

![图片](img/investing-with-chatgpt-and-python-image-MJUC2WUH.jpg)

在 MAC 上，情况有些相似。ChatGPT 会为您生成精确的配置。

![图片](img/investing-with-chatgpt-and-python-image-E9ITF39B.jpg)

## 监控和管理机器人交易风险

在最后一章中，我们将探讨使用自主交易机器人所涉及的风险以及监控和限制这些风险的最佳实践。目标是向读者提供实用的建议和工具，以确保有效监控他们的交易机器人。

### 自主交易机器人固有的风险

在讨论监控策略之前，了解使用无持续监督的贸易机器人所涉及的风险至关重要：

技术故障：机器人可能因硬件、软件或连接问题而停止工作。

编程错误：代码中的错误或故障可能导致意外行为。

市场变化：市场状况可能突然改变，使曾经盈利的策略变得危险。

API 风险：交易平台 API 的中断或错误可能导致订单未执行或错误执行。

### 有效监控的技巧

为了最小化这些风险，以下是一些最佳建议：

a) 自动警报和通知

设置实时警报：使用 UptimeRobot 或 Pingdom 等警报服务，以便在您的机器人停止工作或服务器遇到问题时立即得到通知。

交易通知：编程您的机器人发送通知（电子邮件、短信、推送通知）以通知每次执行的交易。这样，您将了解任何异常活动。

b) 实时性能监控

实时仪表板：设置一个仪表板（通过 Grafana 或定制的 Python 解决方案等工具）以实时监控机器人的性能，包括盈亏（P&L）、开放头寸和止损合规性。

日志监控：确保您的机器人记录在日志文件中的所有操作，并监控此文件以查找任何异常行为或错误。

c) 检查市场参数和条件

定期参数检查：安排定期检查以确保机器人的参数始终与您的交易目标和当前市场状况保持一致。

监控市场状况：使用市场警报（通过 TradingView 等平台）来警告可能影响机器人性能的关键条件（例如，高波动性、经济公告）。

d) 持续测试和验证

定期回测：即使在部署后，也要继续使用最近的数据进行回测，以确保策略仍然有效。

实时验证：在模拟账户或"纸面交易"模式下部署机器人的版本，以验证其在当前市场条件下的行为，而不冒真实资本的风险。

e) 使用回退协议

设置安全止损：除了策略止损外，设置全局止损或熔断器，以防止故障发生时的灾难性损失。

流动性监控：关注机器人处理的资产流动性，以避免滑点或订单部分执行引起的问题。

f) 基础设施监控

连接性监控：确保您的服务器或机器始终连接到互联网，并设置服务中断警报。

冗余和备份：使用冗余系统以确保，如果一个服务器宕机，另一个可以接管而不中断服务。

### 监控频率

监控频率取决于您的机器人的复杂性和它处理的资产：

持续监控：使用实时监控系统关注故障、关键错误和进行中的订单。

每日：在每个交易日结束时审查机器人的表现，分析已执行的交易并在必要时调整参数。

每周/每月：进行更深入的审查，包括策略调整、市场分析和整体机器人性能测试。

### 推荐的监控工具

UptimeRobot / Pingdom：监控可用性，并在发生故障时接收警报。

Grafana：创建实时仪表板并监控机器人性能。

Slack / Telegram：接收机器人活动的即时通知。

Google Sheets / Excel：用于手动跟踪和更深入的性能和错误分析。

设置高性能交易机器人不仅涉及开发它。持续的监控对于确保机器人在不利市场条件或技术错误发生时按预期运行至关重要。通过遵循这些提示并使用适当的工具，您可以最大限度地降低与自主交易机器人相关的风险，并最大限度地提高成功的机会。

## 哪里可以找到策略

### 在网上

互联网上充满了寻找和探索交易策略的资源。以下是一些起点：

[TradingView - 脚本和策略：TradingView 是一个流行的平台，供交易者分享和测试策略。您可以访问由社区创建的大量脚本库，在不同市场上实时测试它们，甚至根据您的需求进行定制。https://www.tradingview.com/scripts/?script_type=strategies](https://www.tradingview.com/scripts/?script_type=strategies)

Crypto-Robot.com：该网站专门针对使用 Python 开发交易策略，特别关注加密货币。Crypto-Robot.com 是那些希望自动化策略的人的绝佳起点。该网站提供了大量现成的代码示例，涵盖了广泛的技术和方法。

### 在推特上

Twitter，或 X.com，是发现策略想法和关注经验丰富的开发者的理想平台。专注于交易和策略开发的账户通常会被其他爱好者关注，这使得通过探索互动、点赞和关注的账户来发现新想法变得容易。以下是一些推荐账户：

[`x.com/gridsearch`](https://x.com/gridsearch)

[`x.com/CryptoRobotfr`](https://x.com/CryptoRobotfr)

[`x.com/PKycek`](https://x.com/PKycek)

[`x.com/sulfuroid`](https://x.com/sulfuroid)

### 在油管上

YouTube 是视频教程和交易策略解释的必备平台。您将找到涵盖广泛主题的高质量内容，从策略开发到自动化再到市场分析。以下是一些质量频道，帮助您开始：

PartTime Larry: https://www.youtube.com/@parttimelarry

MoonDev: https://www.youtube.com/@moondevonyt

CryptoRobot: https://www.youtube.com/@cryptoroboten

## 结论

我们希望这本书已经向您介绍了自动化交易的激动人心世界。正如我们一起探讨的，算法交易代表了一个独特的机会，可以利用金融市场，尤其是加密货币市场，其中波动性可以提供显著的财富增长机会。

算法交易允许您将复杂任务委托给分析市场、生成信号和执行订单的脚本程序，其速度和精度是单靠人类无法达到的。这种方法让您有机会捕捉市场波动，无论白天还是夜晚，而无需不断监控价格波动。

然而，必须记住，提供机会的同一种波动性也可能放大风险。市场，尤其是加密货币市场，是不可预测的，并且可以非常快速地变动，甚至考验最周密制定的策略。这就是为什么采用谨慎的方法、严格测试您的算法并在生产中密切监控其性能非常重要。

本书的目标是为你提供开始算法交易所需的基本知识。在书中，你了解了金融市场和加密货币的交易方式，如何构建你的第一个脚本，以及如何在交易平台上部署它们。我们还涵盖了监控交易机器人和管理风险所面临的挑战。

我们希望这本书为你提供了探索和开发你自己的自动化交易策略所需的工具和灵感。无论你是希望自动化投资的开发者，还是希望通过技术提高交易表现的交易者，你在这里获得的基础知识将使你能够迈出算法交易自主性的第一步。

祝你在未来的交易冒险中好运，并记住：在这个领域取得成功，既关乎严谨的分析，也关乎细致的执行。愿这本书成为你进入自动化交易迷人世界的有益和启发性旅程的开始。

CADIC Philippe 博士
