
| 模型 | `gpt-4` |

### 交易范围

我们只对交易`TSLA`股票感兴趣，无论是持有还是做空。

### 投资组合构建

| 模型训练时间 | 在研究笔记本中按需重新计算。 |
| --- | --- |
| 投资组合再平衡时间 | 每小时。 |
| 投资组合权重 | <br> - 如果情绪分数正在上升且我们尚未持有`TSLA`多头头寸，则投资组合的 100% 持有`TSLA`多头头寸。<br> - 如果情绪为负面且正在下降，并且我们尚未做空`TSLA`，则投资组合的 100% 持有空头头寸。 |

### 交易逻辑

研究笔记本为每个日期生成一个包含三列的 CSV 文件：

*   `hour`（索引）— 每行对应一个特定小时。
*   `sentiment`—该列保存了该小时内所有已审阅新闻文章的聚合情感分数。情感分数范围从−10（极度负面）到+10（极度正面），0 表示中性情感。
*   `volume`—该小时内已审阅的新闻文章数量。

交易算法会监控对象存储中对应的 CSV 文件，并在每次更新后（市场开盘后）检查以下条件：

*   如果情感持平/上升且尚未做多，则做多。我们特意不检查情感是否非负，因为如果情感为负，考虑到情感趋势，我们预期情感会反转，从而从价格上涨趋势中获益。
*   如果情感为负、下降且尚未做空，则做空。

```
if self._roc.current.value >= 0 and not self._tsla.holdings.is_long:
    self.set_holdings(self._tsla.symbol, 1)
elif (sentiment < 0 and
    self._roc.current.value < 0 and
    not self._tsla.holdings.is_short):
    self.set_holdings(self._tsla.symbol, -1)
```

### 回测报告

该策略在风险调整后收益方面优于基准 TSLA（买入并持有 TSLA）：

*   该算法实现了 1.695 的夏普比率。
*   相比之下，基准（买入并持有 TSLA）的夏普比率为−0.06。
*   参见图 6.51。

![四条折线图展示了一个金融策略示例的权益曲线、回撤、风险敞口水平和情感概率。](img/c06f050.png)

图 6.50 示例 16 的权益曲线、绩效图和自定义图。

![柱状图比较了各时期的月度回报，用绿色和红色柱子突出显示了正负表现。](img/c06f051.png)

图 6.51 示例 16 的月度回报。

### 实现要点

我们从`研究环境 (research.ipynb)`开始，收集所需数据、训练模型，并将其结果存储在 QuantConnect 的对象存储中。

**步骤 1：订阅感兴趣资产的新闻文章。**

我们订阅`TSLA`的`TiingoNews`数据，即包含`TSLA`的新闻文章，回测时间窗口为 2023 年 11 月 1 日至 2024 年 3 月 1 日。

```
qb = QuantBook()
symbol = qb.add_equity("TSLA").symbol

dataset_symbols = qb.add_data(TiingoNews, symbol).symbol

news_articles = qb.historyTiingoNews, datetime(2024, 3, 1),
    Resolution.DAILY
)
```

**步骤 2：按日期对文章分组，移除重复文章。**

我们的目标是为每小时生成情感分数，因此首先按日期分组，移除重复文章，并将结果存储在字典`deduplicated_articles_by_date`中。

**步骤 3：从 OpenAI 获取每小时的情感值。**

我们按小时对文章分组，原因如下：

1.  每小时的情感分数更稳定。
2.  减少对 OpenAI API 的调用次数。

我们将每小时内的所有文章传递给 ChatGPT，并使用以下提示词要求其提供每小时的情感分数：

```
Article <i> title: <title>
Article <i> description: <Description>
   . . .
Review the news titles and descriptions above and then create an aggregated sentiment score which represents the emotional positivity towards TSLA after seeing all of the news articles. –10 represents extreme negative sentiment, +10 represents extreme positive sentiment, and 0 represents neutral sentiment. Reply ONLY with the numerical value in JSON format. For example, `{ “sentiment-score”: 0 }`
```

然后，我们将分数保存到 QuantConnect 对象存储中的 CSV 文件：

```
from openai import OpenAI
client = OpenAI(api_key="<your_api_key>")

# Iterate through each day.
For date, articles in deduplicated_articles_by_date.items():
print(date)
# Group this day’s articles into hourly buckets.
Articles_by_hour = {}
for article in articles:
        hour = article.end_time.hour
        if hour not in articles_by_hour:
            articles_by_hour[hour] = []
        articles_by_hour[hour].append(article)

# Create a series to hold the sentiment scores for the hours in this
# day.
Sentiment_by_hour = pd.DataFrame(dtype=float)
for hour, articles in articles_by_hour.items():
        # Create a prompt for OpenAI.
        Prompt = ""
        for I, article in enumerate(articles):
            prompt += (
                f"Article {i+1} title: {article.title}\n"
                + f"Article {i+1} description: {article.description}\n\n"
            )
        prompt += (
            "Review the news titles and descriptions above and then create an "
            + "aggregated sentiment score which represents the emotional "
            + "positivity towards TSLA after seeing all of the news articles. "
            + "-10 represents extreme negative sentiment, +10 represents "
            + "extreme positive sentiment, and 0 represents neutral sentiment."
            + " Reply ONLY with the numerical value in JSON format. For "
            + 'example, `{ "sentiment-score": 0 }`'
        )

        # Call the OpenAI API to get the sentiment.
        chat_completion = client.chat.completions.create(
            messages=[{"role": "user", "content": prompt}],
            model="gpt-4"
        )
        sentiment = json.loads(
            chat_completion.choices[0].message.content
        )['sentiment-score']

        # Save the factors.
        sentiment_by_hour.loc[hour, 'sentiment'] = sentiment
        sentiment_by_hour.loc[hour, 'volume'] = len(articles)

    # Save the dataset file to the Object Store.
    file_path = qb.object_store.get_file_path(
        f"tiingo-{date.strftime('%Y-%m-%d')}.csv"
    )
    sentiment_by_hour.to_csv(file_path)
```

现在，我们已准备好在 QuantConnect 的回测环境中处理生成的 CSV 文件。

**步骤 4：在回测算法中应用训练结果。**

现在，我们切换到回测环境，构建一个使用 ChatGPT 情感值的算法。在`main.py`文件中，我们定义了一个自定义数据类，用于从对象存储读取 CSV 数据并将其注入算法。

```
class TiingoNewsSentiment(PythonData):

    def get_source(self, config, date, is_live):
        return SubscriptionDataSource(
            f"tiingo-{date.strftime('%Y-%m-%d')}.csv",
            SubscriptionTransportMedium.OBJECT_STORE,
            FileFormat.CSV
        )

    def reader(self, config, line, date, is_live):
        # Skip the header line.
        if line[0] == ",":
            return None

        # Parse the CSV line into a list.
        data = line.split(',')

        # Construct the new sentiment data point.
        t = TiingoNewsSentiment()
        t.symbol = config.symbol
        t.time = date.replace(hour=int(data[0]), minute=0, second=0)
        t.end_time = t.time + timedelta(hours=1)
        t.value = float(data[1])
        t["sentiment"] = t.value
        t["volume"] = float(data[2])

        return t
```

我们对数据集应用`变化率`指标，以观察情感变化的方向。

```
def initialize(self):
        self.set_start_date(2023, 11, 1)
        self.set_end_date(2024, 3, 1)
        self.set_cash(100_000)
        self._tsla = self.add_equity("TSLA")
        self._dataset_symbol = self.add_data(
            TiingoNewsSentiment, "TiingoNewsSentiment", Resolution.HOUR
        ).symbol
        self._roc = self.roc(self._dataset_symbol, 2)

        self.set_benchmark(self._tsla.symbol)
```

交易逻辑如下：

*   如果情感持平/上升且我们尚未做多，则做多。
*   如果情感为负且正在下降，且我们尚未做空，则做空。

```
def on_data(self, data):
    # 获取当前市场情绪。
    if self._dataset_symbol not in data:
        return
    sentiment = data[self._dataset_symbol].value

    # 如果市场当前未开盘，则不执行任何操作。
    if not self.is_market_open(self._tsla.symbol):
        return

    if self._roc.current.value >= 0 and not self._tsla.holdings.is_long:
        self.set_holdings(self._tsla.symbol, -1)
    elif (sentiment < 0 and
        self._roc.current.value < 0 and
        not self._tsla.holdings.is_short):
        self.set_holdings(self._tsla.symbol, -1)
```

## ![](img/Anchor-icon.png) 示例 17—使用 CNN 进行头肩形态匹配

| 预测目标 | 形态匹配 |
| --- | --- |
| 技术 | CNN |
| 资产类别 | 外汇 |
| 难度 | 困难 |
| 类型 | 研究笔记本 |
| 源代码 | [qnt.co/book-example17](http://qnt.co/book-example17) |

### 摘要

本示例介绍了一种用于检测技术分析中头肩（H&S）交易形态的一维 CNN。我们构建了一个合成训练集，然后训练一个 CNN 来检测外汇市场中类似的头肩形态。

### 动机

技术分析利用历史价格和成交量数据来预测未来的市场走势。它反映了市场心理和参与者的集体行为，为交易决策提供了基于规则的准则。

头肩形态是一种技术分析图表形态，用于预测即将到来的看涨到看跌的趋势反转。其特点是具有独特的形状，一个头部被两个肩膀包围：

*   左肩——价格上涨至峰值，随后下跌。
*   头部——在形成左肩后，价格达到峰值，然后再次下跌。
*   右肩——价格上涨，但涨幅不及头部，然后回落。
*   颈线作为支撑位，通过连接左右肩的低点绘制而成。

交易这种形态的通常方式是在价格于右肩形成后收盘于颈线下方时做空该资产，预期价格将上涨。参见图 6.52。

![折线图展示了头肩形态，标注了峰值和颈线，展示了一个典型的入场信号。](img/c06f052.png)

图 6.52 头肩形态及典型的入场时机。

检测并利用交易形态可以显著提升交易表现和盈利能力。该交易算法采用一维 CNN 来检测头肩形态。我们选择 CNN 是因为它们擅长识别数据中的复杂模式，能够自动学习、从原始价格数据中提取相关特征并过滤噪声。

通过专注于外汇市场——其价格波动连续且对全球事件高度敏感——该算法旨在利用该形态的频繁出现和高可靠性来获利。

### 模型

| 模型特征 | 25 个收盘价数据点。 |
| --- | --- |
| 预测标签 | 每个类别的概率：类别 0 = 无形态；类别 1 = 存在形态。 |
| 模型 | 一维 CNN。 |

顺序（我们按顺序逐层添加）CNN 的架构如下：

*   输入层接受 25 个数据点（特征），每个特征被视为一个独立的通道。
*   一维卷积层（32 个滤波器或卷积核，卷积核大小为 5）通过在滤波器上滑动来生成新特征的张量。ReLU 激活函数有助于网络学习数据中复杂的非线性模式。
*   最大池化层——我们将卷积层输出的维度降低到 2，并取每个池的最大值，以使识别具有尺度不变性并降低计算复杂度。
*   展平层，然后连接到输出层。
*   输出层使用 sigmoid 激活函数，这是二元分类问题的标准做法。

我们在 Keras 中实现：

```
Model = Sequential()
model.add(Input(shape=(X_train.shape[1], 1)))
model.add(Conv1D(filters=32, kernel_size=5, activation='relu'))
model.add(MaxPooling1D(pool_size=2))
model.add(Flatten())
model.add(Dense(1, activation='sigmoid'))
```

### 交易范围

我们仅关注 USD/CAD 货币对。

### 组合构建

| 模型训练时间 | 我们仅在研究笔记本中使用合成数据训练一次模型。 |
