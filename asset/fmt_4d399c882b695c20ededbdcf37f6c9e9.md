
> 有关 Tk 和 tkinter 的更多信息，请访问 https://docs.python.org/3/library/tkinter.html。

`tkinter` 包位于 Python 标准库中，无需安装。如果你使用 Linux 并在导入 `tkinter` 时遇到 `ModuleNotFoundError`，请在终端中执行以下命令行来安装它：

```bash
sudo apt-get install python3-tk
```

我将向你介绍 `tkinter` 的基础知识，包括如何设置屏幕和创建标签控件。脚本 `tk_label.py`（如清单 15-3 所示）设置了一个屏幕并为其添加了一个标签。

```python
import tkinter as tk

# Create the root window
root = tk.Tk()
# Specify the title and size of the root window
root.title("A Label Inside a Root Window")
root.geometry("800x200")
# Create a label inside the root window
label = tk.Label(text="this is a label", fg="Red", font=("Helvetica", 80))
label.pack()
# Run the game loop
root.mainloop()
```

*清单 15-3：在 tkinter 包中创建标签*

我们导入 `tkinter` 包。我们设置一个根窗口，用于容纳我们将添加到脚本中的所有控件。我们使用 `Tk()` 命令并将根窗口命名为 `root`。

标签是一种简单的控件形式，用于显示消息或图像以提供信息。我们给根窗口一个标题“A Label Inside a Root Window”，它将出现在标题栏中。我们调用 `geometry()` 方法将根窗口的宽度和高度指定为 800 乘 200 像素。

我们使用 `Label()` 来初始化一个标签，它接受你想要显示的文本（或图像）。你也可以选择指定颜色和字体。我们使用红色并将字体设置为 `("Helvetica", 80)`。

通过 `pack()` 方法，我们指定将标签放置在哪里。默认是从根窗口的顶部中心开始排列控件。最后，`mainLoop()` 启动游戏循环，使窗口显示并保持在你的计算机屏幕上。

运行脚本，你应该会看到图 15-2。

![](img/84aa44d699727ba5c0a63ecc5d8353c5_324_0.png)

## 图形化比特币观察器

现在我们将使用 `tkinter` 包创建一个图形化的比特币观察器。打开你的 Spyder 编辑器，并将清单 15-4 中的代码保存为 `bitcoin_tk.py` 到你的章节文件夹中。

```python
import tkinter as tk
import requests

import arrow

# Specify the url to find the Bitcoin price
url = 'https://api.coindesk.com/v1/bpi/currentprice.json'
# Create a root window to hold all widgets
root = tk.Tk()
# Specify the title and size of the root window
root.title("Bitcoin Watch")
root.geometry("1000x400")
# Create a first label using the Label() function
label = tk.Label(text="", fg="Blue", font=("Helvetica", 80))
label.pack()
# Create a second label
label2 = tk.Label(text="", fg="Red", font=("Helvetica", 60))
label2.pack()

# Define the bitcoin_watch() function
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

# Call the bitcoin_watch() function
bitcoin_watch()

# Run the game loop
root.mainloop()
```

*清单 15-4：创建图形化比特币价格观察器*

我们导入必要的函数和模块，包括用于显示当前时间和日期的 `arrow` 模块❶。然后，我们使用 `Tk()` 方法创建一个顶层根窗口，并指定标题和大小❷。

我们使用 `Label()` 创建两个标签❸。我们首先将两个标签中的消息留为空字符串，因为这些信息将从比特币观察器中填充。在❹处，我们定义了 `bitcoin_watch()` 函数。该函数首先使用 `requests` 模块从我们提供的 URL 获取比特币价格信息。我们还获取当前日期和时间，并将它们分别保存在变量 `tdate` 和 `tm` 中。

在❺处，我们将当前日期和时间信息放入第一个标签，使用转义字符 `\n` 来分隔行。我们将实时比特币价格放入第二个标签。

接下来我们设置动画效果❻。我们使用 `after()` 在指定时间后调用另一个函数。命令 `after(1000, bitcoin_watch)` 在 1000 毫秒后调用 `bitcoin_watch()` 函数。在 `bitcoin_watch()` 函数内部调用该命令会创建一个无限循环，其中 `bitcoin_watch()` 内的所有命令行将每 1000 毫秒执行一次。结果是时间不断更新，你可以看到时间值每秒都在变化。如果你保持屏幕运行足够长的时间，你也会看到比特币价格大约每分钟变化一次。

运行时，脚本应类似于图 15-3。

![](img/84aa44d699727ba5c0a63ecc5d8353c5_326_0.png)

*图 15-3：使用 after() 函数创建动画比特币观察器*

> **动手试试**
>
> 运行 `bitcoin_tk.py` 并观察大约三分钟，看看价格更新的频率。

## 语音比特币观察器

接下来我们将添加语音功能。每当价格更新时，脚本会用语音通知你。我们还将添加一个警报系统：当比特币价格超出预设的上下限时，脚本会大声警报。

打开你章节文件夹中的 `bitcoin_watch.py`。它与 `bitcoin_tk.py` 的不同之处在清单 15-5 中突出显示。

```python
--snip--
from mptpkg import print_say

# Specify the url to find the Bitcoin price
url = 'https://api.coindesk.com/v1/bpi/currentprice.json'
--snip--
# Create a second label
label2 = tk.Label(text="", fg="Red", font=("Helvetica", 60))
label2.pack()
# Set up the price bounds
response = requests.get(url)
response_json = response.json()
❶ oldprice = response_json['bpi']['USD']['rate_float']
maxprice = oldprice * 1.05
minprice = oldprice * 0.95
❷ print_say(f'The Bitcoin price is now {oldprice}!')

# Define the bitcoin_watch() function
def bitcoin_watch():
    ❸ global oldprice
    # Get the live information from Bitcoin url
    response = requests.get(url)
    response_json = response.json()
    price = response_json['bpi']['USD']['rate_float']
    # If there is update in price, announce it
    ❹ if price != oldprice:
        oldprice = price
        print_say(f'The Bitcoin price is now {oldprice}!')
    # If price goes out of bounds, announce it
    ❺ if price > maxprice:
        print_say('The Bitcoin price has gone above the upper bound!')
    if price < minprice:
        print_say('The Bitcoin price has gone below the lower bound!')
    # Obtain current date and time information
    tdate = arrow.now().format('MMMM DD, YYYY')
    tm = arrow.now().format('hh:mm:ss A')
--snip--
```

*清单 15-5：创建语音图形化比特币价格观察器的脚本*

我们导入模块，包括来自本地 `mptpkg` 包的 `print_say()` 函数。

我们获取一个比特币价格作为起始价格，并将其保存为 `oldprice`❶。我们将上下限设置为比 `oldprice` 存储的值高 5% 和低 5% 的值，并分别将它们保存为 `maxprice` 和 `minprice`。脚本用语音宣布当时的比特币价格❷。

我们声明 `oldprice` 为全局变量，以便在 `bitcoin_watch()` 函数内外都能识别它❸。每次 `bitcoin_watch()` 函数被调用时，它会获取最新的比特币价格，并将其与存储在 `oldprice` 中的值进行比较。如果两者不同，则将 `oldprice` 的值更新为新价格，并宣布更新后的价格❹。

在❺处，脚本检查价格是否已超过上限；如果是，则发出通知。同样，脚本检查价格是否低于下限，如果低于则发出通知。

以下是运行脚本几分钟后的输出：

```
The Bitcoin price is now 51418.8064!
The Bitcoin price is now 51377.4967!
The Bitcoin price is now 51419.3027!
```

## 一个会说话的股票市场观察器

现在，我们将运用这些技能来构建一个会说话的、图形化的、实时的美国股票市场观察器。我们将对比特币版本进行几项重大修改。

首先，我们不再只显示一种资产，而是涵盖市场上的三大主要参与者：苹果、亚马逊和特斯拉。同时，我们还将显示我们感兴趣的主要指数：道琼斯工业平均指数和标准普尔 500 指数。

其次，我们不再每千毫秒更新一次，而是让脚本每两分钟更新一次。脚本需要检索五条信息，而不仅仅是一条，更新过于频繁会导致信息过载，可能使脚本冻结。更重要的是，在交易时段，市场指数和前三只股票的价格每几秒就会更新一次。更新过于频繁会使通知接连不断，令人分心。你可以根据自己的喜好调整脚本的更新频率。

将清单 15-6 中的脚本保存为 `stock_watch.py`，放在你的章节文件夹中，或从本书的资源页面下载。
