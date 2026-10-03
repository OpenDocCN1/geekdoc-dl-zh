
最后一点突出了通过 SQL 或其他数据库系统访问数据的典型动机：即在远程服务器上存在一个大型数据库。我们无需维护自己的数据文件副本，从而不必将整个数据集读入 Python 内存来拥有自己的完整副本，而是可以创建一个引擎，然后查询 SQL 数据库。SQL 查询可以指定要返回给我们的数据子集，可以通过排序和其他操作对数据进行预处理，还可以计算数据的摘要。SQL 还特别适合将来自多个表的数据连接起来，形成新的组合。在本例中，我们只使用了一个表，它是一个小表，并且是我们自己在 Python 中从 Excel 源创建的，因此这些都不是将数据存储在 SQL 中的好理由，但这只是一个演示。最终，你可能会参与涉及 SQL 编码的项目，并且可能需要重用他人编写的 SQL 代码。在这些情况下，使用`sqlalchemy`或其他数据库库在 Python 中运行 SQL 命令，可以为你提供 SQL 所提供的所有灵活性和强大功能。

## 访问 JSON 数据

我们将探讨的下一个策略是使用应用程序编程接口（API）与另一个应用程序或数据库系统进行通信。API 本质上是关于如何使用服务器门户的规范，包括该门户的地址：当 Python 程序使用 API 时，它通过网络连接到服务器系统，并使用一组命令来控制该服务器或从中请求信息。

在本节中，我们将探讨如何使用 JSON 通过 API 进行通信。JSON 是一种流行的通过网络发送和接收数据的格式。JSON 是一种结构化但人类可读的方式来表示分层组织的数据集。虽然 JSON 数据集可以像 CSV 或 Excel 文件一样存储在文件中，但更常见的用途是网站使用 JSON 来提供最新信息。尽管 JSON 最初源自 JavaScript 脚本语言，但它是语言无关的，几乎适用于所有编程语言，包括 Python！

我们将从探索如何获取货币汇率信息开始。由于这些信息变化频繁，使用包含汇率的 Excel 电子表格可能会导致问题，因为存储在电子表格中的汇率很快就会过时。我们可能还想要过去特定日期的汇率。让我们使用一个提供 JSON 接口来获取汇率数据的网站。有许多网站提供此功能（你可以搜索“foreign exchange rates JSON”来查看许多提供此数据的可能网站）。我们将在代码中使用`openexchangerates.org`。与大多数获取汇率的网站一样，`openexchangerates.org`要求我们拥有凭据才能进行 JSON 查询。网站使用这种策略，以便如果个人或企业想要进行大量查询，网站可以跟踪并为此服务收费。我们不会使用那么多 JSON 请求，因此可以轻松地在其网站上注册以获取免费的 app ID 密钥。这是一个简单的过程：首先，你在`https://openexchangerates.org/signup/free`创建一个免费账户。获得账户后，下一步是获取一个 app ID，我们将在 JSON 请求中使用它。请注意，免费级别每月最多提供 1,000 次 JSON 查询。

open exchange rates API 允许用户（程序或人）提供一个请求。该网站将返回一个汇率列表。你可以使用不同的请求来获取过去特定日期的汇率。你可以通过所谓的 HTTP GET 请求通过网络访问 API。HTTP 是超文本传输协议，它是请求和接收网页数据的标准方法。GET 请求由包含在 URL 字符串中的信息组成，以指定关于我们希望从请求中获取的信息的一些详细信息。以下是一个针对 open exchange rates API 的 GET 请求示例：

```
https://openexchangerates.org/api/latest.json?app_id=yourKeyGoesHere
```

你可以将此请求作为网址输入到网络浏览器中；但是，你需要将`"yourKeyGoesHere"`替换为你从`openexchangerates.org`获取的密钥。网址的第一部分应该看起来很熟悉：URL 中的`http://openexchangerates.org`部分指定了域名，就像普通网页一样。URL 的下一部分`api/latest.json?app_id=`告诉`openexchangerates`我们想要使用哪个 API，而`json`表示我们希望以 JavaScript 对象表示法接收结果。最后，最后一部分指定了我们的 app_id。

如前所述，你可以将整个 URL 输入到任何网络浏览器的地址栏中，你应该会得到一个合理的结果。JSON 表示法是为效率而非可读性设计的，但你会看到它是有意义的，并提供了各个数据项的名称及其值。以下是一个小摘录，显示了我们试图检索的数据对象的关键元素：

```json
{
    "disclaimer": "Usage subject to terms...",
    "license": "https://openexchangerates.org/license",
    "timestamp": 1590159600,
    "base": "USD",
    "rates": {
        "AED": 3.6732,
        "AFN": 76.699995,
        "ALL": 113.65
    }
}
```

你可以看到这是一块纯文本，其中字段名称用引号括起来，例如`"timestamp"`，然后每个字段都有一个对应的值。我们可以使用 Python 的`json`库从结构中提取我们需要的数据，而无需自己解析 JSON 字符串。首先，让我们创建一个新的辅助函数，将地址字段转换为我们需要的 URL：

```python
def compose_rate_URL(my_app_id):
    rURL = "https://openexchangerates.org/api/latest"
    secondPart = ".json?app_id="
    url = rURL + secondPart + my_app_id
    return url
```

这里有三个简单的步骤。在`def`语句之后的行中，下一行将 URL 的开头部分放入一个名为`"rURL"`的字符串中。接下来我们初始化 URL 的第二部分，然后将各个部分与`my_app_id`组合。这创建了一个完整的 URL 字符串，你可以将其输入到浏览器中。让我们用一个假的 app ID 测试我们的新函数：

```python
url = compose_rate_URL('id1234')
url
```

```
https://openexchangerates.org/api/latest.json?app_id=id1234
```

看起来不错！你可以看到这看起来像一个你会输入到浏览器地址栏中的常规 URL，但它也包含了我们提供的假 app ID。如果我们将此输入到浏览器中，我们会从网站收到一条错误消息，因为`"id1234"`不是有效的 app ID。但现在我们知道 URL 构建器可以工作，我们可以使用我们的新函数来实际请求数据。Pandas 有一个函数调用，它为我们处理所有细节，并返回一个包含 API 请求结果的 DataFrame：

```python
appID = 'a4e249a7b00241e2ab5dda91e2999a86'

#get the URL
url = compose_rate_URL(appID)

try:
    fx_df = pd.read_json(url)
    print(fx_df['rates']['EUR'])
except:
    print("Get an appID from the openexchangerates site to get this \n    code block to run.")
```

```
0.91805
```

在运行此代码之前，请确保访问该网站并获取你自己的免费 app ID。在代码中使用该值替换`appID`的字符串。此代码首先将我们的字符串传递给`compose_rate_URL()`。然后代码使用 pandas 的`read_json()`函数从 URL 检索 JSON 文件，解析 JSON 文件，并将结果存储在 DataFrame 中。从 DataFrame 中，我们可以提取欧元兑换率。当我们运行此示例时，汇率为`0.91805`，这意味着一美元可以兑换`0.92`欧元。如果你在本章的笔记本中运行此示例，你可能会得到不同的汇率。这就是 API 的价值所在：当信息动态变化时，我们可以使用 API 获取最新的更新。

现在我们可以将 JSON 用于另一个重要的用例：读取结构化数据集。我们将解析的下一个示例是关于纽约市 Citi Bike 项目的。许多城市都有类似的项目。基本思想是，一个人可以从一个自行车站租一辆自行车，然后骑到城市中的另一个车站。例如，也许你骑自行车上班，把它锁在工作地点附近的车站，但晚上如果下雨，你决定坐火车回家。第二天，你可以骑另一辆自行车去上班。当然，如果连续一周每天下午都下雨，而且每个人都这样做，最终，一些车站会没有自行车，而另一些车站则会有太多自行车。Citi Bike 提供了关于其每个站点有多少自行车和空位的数据。Citi Bike 提供这些数据的方式之一是通过 JSON。首先，我们需要获取 API 入口点列表，以定位我们需要获取可用自行车信息的 URL：

```python
feed_list_URL = "http://gbfs.citibikenyc.com/gbfs/gbfs.json"

results = pd.read_json(feed_list_URL)

station_info_url = ''

for entry in results.data.en['feeds']:
    if entry['name'] == 'station_status':
        station_info_url = entry['url']

station_info_url
```

```
https://gbfs.citibikenyc.com/gbfs/en/station_status.json
```

作为对 API 调用的响应，我们收到了一个 JSON 结构，pandas 已经方便地将其组织成一个 DataFrame。该 DataFrame 包含一个名为`"data"`的列，该列又包含一个具有三种语言选项的结构：英语、西班牙语和法语。选择英语后，我们运行一个`"for 循环"`，允许我们搜索名为`"station_status"`的 feed。循环结束后，我们将打印出将为我们提供每个站点状态的 feed 名称。到目前为止，我们所做的只是找到正确的 URL 来调用以获取站点信息；接下来我们将实际请求该信息：`results = pd.read_json(station_info_url)`

`results.columns`

```
Index(['data', 'last_updated', 'ttl'], dtype='object')
```

Pandas 从该 URL 接收了 JSON 数据，并将其格式化为一个包含三列的 DataFrame。我们感兴趣的是`'data'`列——另外两列包含时间信息，以便我们判断数据的新鲜程度。`data`列包含一个字典列表，每个字典都包含我们可以检查以获取有用信息的字段。仔细检查整个数据结构后发现，前几个站点不是活跃的——可能用于测试——所以让我们跳到第十个列表条目：

`results.data[0][10]`

```
{'is_renting': 1,

 'is_installed': 1,

 'num_bikes_available': 7,

 'eightd_has_available_keys': False,

 'num_docks_disabled': 0,

 'station_status': 'active',

 'station_id': 'b4b5824b-3c23-44b7-92a3-cec6a54583a0',

 'num_scooters_available': 0,

 'is_returning': 1,

 'num_docks_available': 14,

 'num_scooters_unavailable': 0,

 'num_ebikes_available': 0,

 'legacy_id': '4169',

 'num_bikes_disabled': 0,

 'last_reported': 1688654954}
```

你可以通过开头和结尾的花括号认出这是一个 Python 字典对象。我们可以查询这些字段中的任何一个来查找特定信息，例如可用自行车的数量：

`results.data[0][10]['num_bikes_available']`

```
7
```

既然能够从任何一个站点找到可用自行车的数量，我们就可以统计所有站点的可用性，并对结果进行一些统计分析：

```python
num_stations = len(results.data[0])

print("There are", num_stations, "stations in total.")

bike_avail_list = []

for i in range(num_stations):

    this_station = results.data[0][i]

    bike_avail_list.append(this_station['num_bikes_available'])

print("Across all stations there are", sum(bike_avail_list), "bikes available.")

print("Average bikes per station:", sum(bike_avail_list)/num_stations)
```

```
There are 1956 stations in total.

Across all stations there are 27442 bikes available.

Average bikes per station: 14.02965235173824
```

我们也可以绘制直方图，以获得每个站点空闲自行车数量的概览。此外，为了提供更准确的结果，我们应该过滤掉不活跃的站点。即便如此，通过几行代码，我们就获得了关于 Citi Bike 系统状态的最新信息。为了实现这一点，我们使用了从 API 入口点查询 JSON 数据的功能。得益于 pandas，这部分工作相当直接，尽管在嵌套数据结构中找到我们需要的数据仍然需要一些探索。作为数据科学家，你的职责之一就是理解像这样复杂的数据结构，并编写能够提取做出良好决策所需关键信息的代码。

## 案例研究：读取、清理和探索调查数据集

- 案例要点：

- 读取一个包含更完整调查数据的 JSON 文件

- 通过移除缺失值来清理数据集（调查），并确定通过清理移除了数据文件的百分比

- 创建一个属性，根据到达时间是否延迟超过 5 分钟，其值为 True/False。

- 创建另一个属性，根据该人是否为贬损者，其值为 True/False。

让我们探索一个可通过 JSON 获取的更完整的航空公司调查数据集。首先，我们可以读入新的 JSON 数据文件。

```python
survey_file = "https://zenodo.org/" + \

    "record/6366242/files/" + \

    "completeSurvey.json?download=1"

survey_with_NA = pd.read_json(survey_file)

survey_with_NA.shape
```

```
(88100, 32)
```

该数据集占用约 29 MB 的磁盘空间：根据你运行此代码的位置，第一行可能需要一两分钟才能运行完成。为了在 Google Colab 中使用，我们将数据托管在支持大文件的公共服务器上。完成后，你可以看到有 88,100 行和 32 列（属性）。以下是这些属性的描述：

1. **推荐可能性**——航空公司按 1 到 10 的等级进行评分，显示客户向朋友推荐该航空公司的可能性（10 表示非常可能，1 表示不太可能）。

2. **航空公司状态**——每位客户拥有不同类型的航空公司状态或套餐，包括白金、金、银和蓝。

3. **年龄**——这是特定客户的年龄，从 15 岁到 85 岁。

4. **性别**——这是一个二元变量，编码为“男性”或“女性”。请注意，较新的数据集可能会编码额外的选项。

5. **价格敏感度**——这是价格影响客户购买的程度。价格敏感度的范围从 0 到 5。

6. **首次飞行年份**——这是每位客户的首次飞行。每位客户首次飞行的年份范围从 2003 年到 2012 年。

7. **每年飞行次数**——这是每位客户在过去 12 个月内乘坐的航班次数。范围从 0 到 100。

8. **忠诚度**——这是一个忠诚度指数，范围从 -1 到 1，反映了在其他航空公司乘坐的航班与在该航空公司乘坐的航班的比例。指数越高，表示忠诚度越高。

9. **旅行类型**——这描述了每位消费者的三种旅行目的：商务旅行、基于常旅客卡的里程票以及个人旅行（例如，探亲或度假）。

10. **常旅客账户总数**——这是客户拥有的常旅客账户数量。

11. **机场购物金额**——这描述了客户在航班前、中或后所在的机场，在非食品或非饮料商品和服务上的美元支出。

12. **机场餐饮消费**——这描述了客户在航班前、中或后所在的机场，在食品和饮料商品和服务上的美元支出。

13. **舱位**——这包括三种不同的服务级别，如商务舱、超级经济舱和经济舱。此外，客户可以选择他们的座位。

14. **月份中的日期**——这表示每位客户的旅行日期。此属性显示月份中的 31 天。

15. **航班日期**——所有这些数据都是乘客航班旅行日期的缩写，自 2014 年以来，且仅在一月、二月和三月。

16. **合作伙伴代码**——该航空公司与全部或部分拥有的子公司合作提供区域航班，例如 AA、AS、B6 和 DL。

17. **合作伙伴名称**——这些是子公司航空公司的全名。已用化名替代了真实名称。

18. **出发城市**——这指的是客户实际出发的城市，例如，亚利桑那州尤马；德克萨斯州韦科；俄亥俄州托莱多。

19. **出发州**——这与出发城市相同，但指的是客户出发的州，例如，德克萨斯州、俄亥俄州、阿拉斯加州和犹他州。
