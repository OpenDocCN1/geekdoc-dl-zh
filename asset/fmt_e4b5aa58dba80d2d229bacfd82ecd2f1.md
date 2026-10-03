
## 通过语音控制计算股票阿尔法和贝塔系数

```python
from datetime import date, timedelta
import statsmodels.api as sm
from pandas_datareader import data as pdr
import requests

from mptpkg import voice_to_text, printSay

❶ def alpha_beta(firm):
    try:
        # Extract the source code from the website
        url = 'https://query1.finance.yahoo.com/v1/finance/search?q='+firm
        response = requests.get(url)
        # Read the JSON data
        response_json = response.json()
        # Obtain the value corresponding to "quotes"
        quotes = response_json['quotes']
        # Get the ticker symbol
        ❷ ticker = quotes[0]['symbol']
--snip--
        # Speak the values of alpha and beta
        ❸ printSay(f'The alpha of the stock of {firm} is {alpha} percent.')
        printSay(f'The beta of the stock of {firm} is {beta}.')

## Start an infinite loop
❹ while True:
    # Obtain voice input from you
    printSay("How may I help you?")
    ❺ inp=voice_to_text()
    printSay(f"You said {inp}.")
    # If you want to stop, say "stop listening"
    ❻ if inp =="stop listening":
        printSay("Nice talking to you, goodbye!")
        break
    # If keywords in command, go to the stock report functionality
    ❼ elif "stock report for" in inp:
        # Locate the company name
        pos=inp.find('stock report for ')
        ❽ firm=inp[pos+len('stock report for '):]
        alpha_beta(firm)
        continue
    # Otherwise, go to the next iteration
    else:
        continue
```

清单14-11：通过语音控制计算股票阿尔法和贝塔系数

我们导入模块，包括`requests`模块以及`print_say()`和`voice_to_text()`函数。

在❶处，我们开始定义`alpha_beta()`函数，使用公司名称作为其参数。与之前一样，我们使用加号将单词连接起来，作为在雅虎财经上搜索股票代码的搜索词❷。我们使用`try`和`except`来防止程序崩溃，并在输入无效时通知用户。然后脚本计算公司的阿尔法和贝塔系数，其计算方式与`alpha_beta.py`中相同，然后打印并语音播报阿尔法和贝塔系数❸。

在❹处，我们开始一个无限循环，用于获取你的语音输入❺。要退出程序，请说“Stop listening”❻。否则，你说“Stock report for”后跟公司名称，以激活股票报告功能❼。脚本从你的语音命令中提取公司名称，并为你准备报告❽。

以下是我的示例交互：

> How may I help you?

You said **stock report for alibaba.**

The alpha of the stock alibaba is 0.059 percent.

The beta of the stock alibaba is 0.61.

How may I help you?

You said **stop listening.**

Nice talking to you, goodbye!

我请求了“stock report for Alibaba”，脚本为我获取了报告，并语音播报：“The alpha of Alibaba is 0.059%; the beta of the stock Alibaba is 0.61.”

> **动手试试**

使用`alpha_beta_hs.py`获取英国石油公司的股票报告。

### 总结

在本章中，你将语音识别和文本转语音技术应用于金融市场。这些技能——抓取信息、构建可用于URL的搜索词、以及获取实时和近期每日股票价格信息——可以应用于各种各样的网络应用。你还学习了一些数据分析和可视化技能，这些技能在许多应用中也很方便。

在下一章中，你将创建一个图形化的、会说话的应用程序，用于实时监控金融市场，如美国股市或外汇市场。

### 章末练习

1. 修改`price_plot.py`，使起始日期和结束日期分别为2021年3月1日和2021年6月1日，并将绘图颜色设置为红色。

2. 修改`candle_stick.py`，使x轴上的日期格式为01-01-2021（而不是01/01/2021或January 1, 2021），并旋转15度。

## 股票市场监控

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_222_0.png)

在本章中，你将创建一个图形化的、会说话的应用程序，用于实时监控美国股市。当你在交易时间运行脚本时，你将看到主要股票指数和你选择的几只股票的图形显示。该应用还会通过人声告知你指数的数值和股票价格。

为了建立必要的技能，你将首先使用Python `tkinter`包创建一个图形化的比特币监控器，以显示实时价格信息。你可以将这些技术推广到其他金融市场，如世界股市或美国国债市场。

一如既往，所有脚本都可通过本书的资源页面 https://www.nostarch.com/makepythontalk/ 获取，你应该为本章创建文件夹`/mpt/ch15/`。

### 新技能

- 获取实时比特币价格
- 使用和处理JSON数据
- 使用`tkinter`包制作控件和动画
- 将这些技术推广到其他金融市场

### 比特币监控

我们将从比特币开始，因为比特币价格是全天候（24/7）更新的，不像股市只在开盘时提供实时价格更新。在创建比特币监控器的过程中，你将学习在其他金融市场构建市场监控器所需的技能。每当比特币价格发生变化，或价格超出预设的上限或下限时，脚本都会通知你。

你将首先学习如何读取JSON数据以及`tkinter`包的一些基础知识。

#### 如何读取JSON数据

比特币价格可在网上免费获取，并且全天候每分钟左右更新一次。我们将通过Python使用API https://api.coindesk.com/v1/bpi/currentprice.json 来访问比特币价格。用网络浏览器打开该URL，你应该会看到类似图15-1的价格信息。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_223_0.png)

图15-1：关于比特币价格的实时在线信息

这些数据以JSON格式呈现，难以阅读。嵌套的字典太多，很难分辨一个字典从哪里开始、到哪里结束。我们在第14章讨论了如何使用在线JSON数据格式化工具使数据更易于理解。

与你在那一章所做的类似，访问在线JSON数据格式化网站 https://jsonformatter.curiousconcept.com/，将图15-1中的数据粘贴到指定区域，然后点击“Process”按钮。格式化工具会将数据转换成更易读的格式，如清单15-1所示。

```json
{
  ❶ "time":{
    "updated":"Mar 3, 2021 09:58:00 UTC",
    "updatedISO":"2021-03-03T09:58:00+00:00",
    "updateduk":"Mar 3, 2021 at 09:58 GMT"
  },
  ❷ "disclaimer":"This data was produced from the CoinDesk
    Bitcoin Price Index (USD). Non-USD currency data converted
    using hourly conversion rate from openexchangerates.org",
  ❸ "chartName":"Bitcoin",
  ❹ "bpi":{
    ❺ "USD":{
      "code":"USD",
      "symbol":"&#36;",
      "rate":"51,462.6831",
      "description":"United States Dollar",
      "rate_float":51462.6831
    },
    ❻ "GBP":{
      "code":"GBP",
      "symbol":"&pound;",
      "rate":"36,859.0146",
      "description":"British Pound Sterling",
      "rate_float":36859.0146
    },
    ❼ "EUR":{
      "code":"EUR",
      "symbol":"&euro;",
      "rate":"42,617.8433",
      "description":"Euro",
      "rate_float":42617.8433
    }
  }
}
```

清单15-1：格式化后的比特币价格JSON数据

该数据集是一个包含四个元素的大字典，键值为`time`❶、`disclaimer`❷、`chartName`❸和`bpi`❹。`bpi`键的值本身又是一个包含三个键的字典：`USD`❺、`GBP`❻和`EUR`❼。它们分别代表以美元、英镑和欧元计价的比特币价格。

我们希望获取以美元计价的比特币价格。脚本`bitcoin_price.py`（如清单15-2所示）会检索比特币价格并将其打印出来。

```python
import requests

## Specify the url to find the bitcoin price
url = 'https://api.coindesk.com/v1/bpi/currentprice.json'
## Retrieve the live information from bitcoin url
response = requests.get(url)
## Read the JSON data
response_json = response.json()
## Obtain the USD dictionary
usd = response_json['bpi']['USD']
## Get the price
price = usd['rate_float']
print(f"The Bitcoin price is {price} dollars.")
```

清单15-2：检索比特币价格的脚本

我们导入`requests`模块并指定获取实时比特币价格的URL。然后，我们使用`requests`模块中的`get()`方法从API拉取数据❶。`requests`模块中的`json()`方法将信息读取为JSON格式❷。接着，我们提取包含所有美元计价比特币价格信息的`USD`字典❸。我们需要从字典中获取的值是价格，我们使用`rate_float`键来检索它❹。

最后，我们打印出比特币价格❺。输出结果应类似于：

The Bitcoin price is 51462.6831 dollars.

> **动手试试**

运行`bitcoin_price.py`，并将结果与在Google上搜索当前比特币价格的结果进行比较。

#### tkinter包简介

`tkinter`，即*Tk interface*的缩写，是Python用于构建图形用户界面（GUI）的默认标准包。`tkinter`包包含各种*控件*，即按钮、标签、输入框和消息框等不同工具。控件以不同类型的小窗口形式出现在顶层根窗口内，但它们也可以是独立的实体。我们将重点关注标签，因为它们将在市场观察项目中使用。

> **注意**

有关*Tk*和`tkinter`的更多信息，请访问 https://docs.python.org/3/library/tkinter.html。

`tkinter`包位于Python标准库中，无需安装。如果你使用Linux系统，在导入`tkinter`时遇到`ModuleNotFoundError`，请在终端中执行以下命令进行安装：

```
sudo apt-get install python3-tk
```

我将向你介绍`tkinter`的基础知识，包括如何设置屏幕和创建标签控件。脚本`tk_label.py`（如清单15-3所示）设置了一个屏幕并为其添加了一个标签。

```python
import tkinter as tk

## Create the root window
❶ root = tk.Tk()
## Specify the title and size of the root window
❷ root.title("A Label Inside a Root Window")
❸ root.geometry("800x200")
## Create a label inside the root window
❹ label = tk.Label(text="this is a label", fg="Red", font=("Helvetica", 80))
❺ label.pack()
## Run the game loop
root.mainloop()
```

清单15-3：在`tkinter`包中创建标签

我们导入`tkinter`包。我们设置一个根窗口，用于容纳我们将添加到脚本中的所有控件。我们使用`Tk()`命令并将根窗口命名为`root`❶。

标签是一种简单的控件形式，用于显示消息或图像以提供信息。在❷处，我们为根窗口设置标题“A Label Inside a Root Window”，该标题将出现在标题栏中。我们调用`geometry()`方法将根窗口的宽度和高度指定为800乘200像素❸。

我们使用`Label()`来初始化一个标签❹，它接受你想要显示的文本（或图像）。你也可以选择指定颜色和字体。我们使用红色并将字体设置为`("Helvetica", 80)`。

通过`pack()`方法，我们指定将标签放置在哪里❺。默认情况下，控件从根窗口的顶部中心开始排列。最后，`mainloop()`启动游戏循环，使窗口显示并保持在你的计算机屏幕上。

运行脚本，你应该会看到图15-2。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_226_0.png)

图15-2：`tkinter`根窗口内的标签

### 图形化比特币观察器

现在，我们将使用`tkinter`包创建一个图形化的比特币观察器。打开你的Spyder编辑器，并将清单15-4中的代码保存到你的章节文件夹中，命名为`bitcoin_tk.py`。
