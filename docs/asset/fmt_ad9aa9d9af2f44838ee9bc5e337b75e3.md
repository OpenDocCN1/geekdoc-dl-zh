
# 图形化比特币价格观察器

```python
import tkinter as tk
import requests

import arrow

## Specify the url to find the Bitcoin price
url = 'https://api.coindesk.com/v1/bpi/currentprice.json'
## Create a root window hold all widgets
root = tk.Tk()
## Specify the title and size of the root window
root.title("Bitcoin Watch")
root.geometry("1000x400")
## Create a first label using the Label() function
label = tk.Label(text="", fg="Blue", font=("Helvetica", 80))
label.pack()
## Create a second label
label2 = tk.Label(text="", fg="Red", font=("Helvetica", 60))
label2.pack()

## Define the bitcoin_watch() function
def bitcoin_watch():
    # Get the live information from Bitcoin url
    response = requests.get(url)
    response_json = response.json()
    price = response_json['bpi']['USD']['rate_float']
    # Obtain current date and time information
    tdate = arrow.now().format('MMMM DD, YYYY')
    tm = arrow.now().format('hh:mm:ss A')
    # Put the date and time information in the first label
    label.configure(text=tdate + "\n" + tm)
    # Put price info in the second label
    label2.configure(text=f'Bitcoin: {price}', justify=tk.LEFT)
    # Call the bitcoin_watch() function after 1000 milliseconds
    root.after(1000, bitcoin_watch)

## Call the bitcoin_watch() function
bitcoin_watch()

## Run the game loop
root.mainloop()
```

*清单15-4：创建图形化比特币价格观察器*

我们导入必要的函数和模块，包括用于显示当前时间和日期的`arrow`模块❶。然后，我们使用`Tk()`方法创建一个顶层根窗口，并指定标题和大小❷。

我们使用`Label()`创建两个标签❸。我们首先将两个标签中的消息留为空字符串，因为这些信息将从比特币观察器中填充。在❹处，我们定义了`bitcoin_watch()`函数。该函数首先使用`requests`模块从我们提供的URL获取比特币价格信息❺。我们还获取当前日期和时间，并分别将它们保存在变量`tdate`和`tm`中❻。

在❼处，我们将当前日期和时间信息放入第一个标签，使用转义字符`\n`来分隔行。我们将实时比特币价格放入第二个标签。

接下来，我们设置动画效果。我们使用`after()`在指定时间后调用另一个函数。命令`after(1000, bitcoin_watch)`在1000毫秒后调用`bitcoin_watch()`函数❽。在`bitcoin_watch()`函数内部调用该命令会创建一个无限循环，其中`bitcoin_watch()`内的所有命令行将每1000毫秒执行一次。结果是时间不断更新，你可以看到时间值每秒都在变化。如果你保持屏幕足够长的实时状态，你也会看到比特币价格大约每分钟变化一次。

运行时，脚本应类似于图15-3。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_228_0.png)

图15-3：使用`after()`函数创建动画比特币观察器

> **动手试试**

运行`bitcoin_tk.py`并观察大约三分钟，看看价格更新的频率。

## 语音比特币观察器

接下来，我们将添加语音功能。每当价格更新时，脚本会用语音通知你。我们还添加了一个警报系统。当比特币价格超出预设的上下限时，脚本会大声警报。

打开你章节文件夹中的`bitcoin_watch.py`。它与`bitcoin_tk.py`的不同之处在清单15-5中突出显示。

```python
--snip--
from mptpkg import print_say

## Specify the url to find the Bitcoin price
url = 'https://api.coindesk.com/v1/bpi/currentprice.json'
--snip--
## Create a second label
label2 = tk.Label(text="", fg="Red", font=("Helvetica", 60))
label2.pack()
## Set up the price bounds
response = requests.get(url)
response_json = response.json()
❶ oldprice = response_json['bpi']['USD']['rate_float']
❷ maxprice = oldprice * 1.05
minprice = oldprice * 0.95
❸ print_say(f'The Bitcoin price is now {oldprice}!')

## Define the bitcoin_watch() function
def bitcoin_watch():
    ❹ global oldprice
    # Get the live information from Bitcoin url
    response = requests.get(url)
    response_json = response.json()
    price = response_json['bpi']['USD']['rate_float']
    # If there is update in price, announce it
    ❺ if price != oldprice:
        oldprice = price
        print_say(f'The Bitcoin price is now {oldprice}!')
    # If price goes out of bounds, announce it
    ❻ if price > maxprice:
        print_say('The Bitcoin price has gone above the upper bound!')
    ❼ if price < minprice:
        print_say('The Bitcoin price has gone below the lower bound!')
    # Obtain current date and time information
    tdate = arrow.now().format('MMMM DD, YYYY')
    tm = arrow.now().format('hh:mm:ss A')
--snip--
```

*清单15-5：创建语音图形化比特币价格观察器的脚本*

我们导入模块，包括来自本地`mptpkg`包的`print_say()`函数。

我们检索一个比特币价格作为起始价格，并将其保存为`oldprice`❶。我们将上下限设置为`oldprice`值的上下浮动5%，并分别将它们保存为`maxprice`和`minprice`❷。脚本用语音宣布当时的比特币价格❸。

我们声明`oldprice`为全局变量，以便在函数`bitcoin_watch()`内外都能识别它❹。每次`bitcoin_watch()`当函数被调用时，它会获取最新的比特币价格，并将其与存储在`oldprice`中的值进行比较。如果两者不同，则将`oldprice`的值更新为新价格，并宣布更新后的价格⑤。

在⑥处，脚本检查价格是否已超过上限；如果是，则进行宣布。同样，脚本检查价格是否低于下限⑦，如果低于则进行宣布。

以下是运行脚本几分钟后的输出：

```
The Bitcoin price is now 51418.8064!
The Bitcoin price is now 51377.4967!
The Bitcoin price is now 51419.3027!
```

## 一个会说话的股市观察器

现在，我们将运用这些技能来构建一个会说话的、图形化的、实时的美国股市观察器。我们将对比特币版本进行几项重大修改。

首先，我们不再只显示一种资产，而是涵盖市场上的三大主要参与者：苹果、亚马逊和特斯拉。同时，我们还将显示我们主要关注的资产：道琼斯工业平均指数和标准普尔500指数。

其次，我们不再每千毫秒更新一次，而是要求脚本每两分钟更新一次。脚本需要检索五条信息，而不仅仅是一条，更新过于频繁会导致信息过载，可能导致脚本冻结。更重要的是，在交易时段内，市场指数和前三只股票的价格每隔几秒就会更新一次。更新过于频繁意味着宣布会不间断且令人分心。你可以根据自己的喜好调整脚本中的更新频率。

将清单15-6中的脚本保存为`stock_watch.py`到你的章节文件夹中，或从本书的资源页面下载。

```python
import tkinter as tk

import arrow
from yahoo_fin import stock_info as si

from mptpkg import print_say

## 创建一个根窗口来容纳所有部件
❶ root = tk.Tk()
## 指定根窗口的标题和大小
root.title("U.S. Stock Market Watch")
root.geometry("1100x750")
## 使用 Label() 函数创建第一个标签
label = tk.Label(text="", fg="Blue", font=("Helvetica", 80))
label.pack()
## 创建第二个标签
label2 = tk.Label(text="", fg="Red", font=("Helvetica", 60))
label2.pack()
## 设置股票代码和名称
tickers = ['^DJI', '^GSPC', 'AAPL', 'AMZN', 'TSLA']
names = ['DOW JONES', 'S&P500', 'Apple', 'Amazon', 'Tesla']
## 设置 oldprice 值和价格边界
oldprice = []
maxprice = []
minprice = []
for i in range(5):
    p = round(float(si.get_live_price(tickers[i])), 2)
    oldprice.append(p)
    maxprice.append(p * 1.05)
    minprice.append(p * 0.95)
    if i <= 1:
        print_say(f'The latest value for {names[i]} is {p}!')
    else:
        print_say(f'The latest stock price for {names[i]} is {p} dollars!')

## 定义 stock_watch() 函数
def stock_watch():
    # 声明全局变量
    global oldprice, maxprice, minprice
    # 从雅虎获取道琼斯指数的实时信息
    p1 = round(float(si.get_live_price("^DJI")), 2)
    m1 = f'DOW JONES: {p1}'
    # 从雅虎获取标普500指数的实时信息
    p2 = round(float(si.get_live_price("^GSPC")), 2)
    m2 = f'S&P500: {p2}'
    # 从雅虎获取苹果股票的实时价格信息
    p3 = round(float(si.get_live_price("AAPL")), 2)
    m3 = f'Apple: {p3}'
    # 从雅虎获取亚马逊股票的实时价格信息
    p4 = round(float(si.get_live_price("AMZN")), 2)
    m4 = f'Amazon: {p4}'
    # 从雅虎获取特斯拉股票的实时价格信息
    p5 = round(float(si.get_live_price("TSLA")), 2)
    m5 = f'Tesla: {p5}'
    # 将五个价格放入列表 p
    p = [p1, p2, p3, p4, p5]
    # 获取当前日期和时间信息
    tdate = arrow.now().format('MMMM DD, YYYY')
    tm = arrow.now().format('hh:mm:ss A')
    # 将日期和时间信息放入第一个标签
    label.configure(text=tdate + "\n" + tm)
    # 将所有五条股市信息放入第二个标签
    label2.configure(text=m1 + "\n" + m2 + "\n" + m3 + "\n" + m4 + "\n" + m5, justify=tk.LEFT)
    # 如果市场有更新，则宣布
    for i in range(5):
        if p[i] != oldprice[i]:
            oldprice[i] = p[i]
            if i <= 1:
                print_say(f'The latest value for {names[i]} is {p[i]}!')
            else:
                print_say(f'The latest stock price for {names[i]} is {p[i]} dollars!')
    # 如果价格超出边界，则宣布
    ❽ for i in range(5):
        if p[i] > maxprice[i]:
            print_say(f'{names[i]} has moved above the upper bound!')
        if p[i] < minprice[i]:
            print_say(f'{names[i]} has moved below the lower bound!')
    # 调用 stock_watch() 函数
❾ root.after(120000, stock_watch)

## 调用 stock_watch() 函数
stock_watch()
## 运行游戏循环
root.mainloop()
```

清单15-6：创建会说话的图形化实时美国股市观察器的脚本

我们导入模块，包括用于显示时间和日期的`arrow`，以及用于获取股票价格信息的`yahoo_fin`。我们还从本地`mpltpkg`包中导入`print_say()`以进行宣布。

从❶开始，我们创建`tkinter`根窗口并在其中放置两个标签，就像我们在`bitcoin_watch.py`中所做的那样。然后我们创建三个列表：`oldprice`、`maxprice`和`minprice`❷。我们使用`oldprice`来跟踪脚本开始运行时两个指数和三只股票的价格值。列表`maxprice`存储五个上限，即`oldprice`中相应值的105%。类似地，我们在`minprice`中定义五个下限。

脚本随后宣布两个指数的值和三只股票的价格。请注意，我们在三只股票价格后加上了“美元”，但在两个指数值后没有，因为指数值不是以美元衡量的。

我们在❸处定义`stock_watch()`，它将`oldprice`声明为全局变量。每次调用该函数时，它都会检索我们感兴趣的值❹。我们为所有值保留小数点后两位，并将它们保存在列表`p`❺中。

我们获取时间和日期，并将它们放入第一个标签。我们将两个指数和三只股票的值放入第二个标签。在❻处，我们检查五个值中的每一个是否有更新❼，并打印和宣布任何更新。我们还相应地更新存储在`oldprice`中的值。

从❽开始，我们检查五个值中是否有任何一个超出边界。如果是，脚本会进行宣布。最后，我们使用`after()`来创建动画效果❾。`stock_watch()`函数每120,000毫秒（即两分钟）调用自身一次，每两分钟更新一次屏幕。

以下是与脚本交互一次的输出：
