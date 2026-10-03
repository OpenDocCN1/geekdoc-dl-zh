
首先，我们将创建一个本地的井字棋模块。脚本 `myttt.py` 基于第10章的脚本 `ttt_hs.py` 和 `ttt_think.py`（后者是第13章章末练习第5题的答案，可在本书资源网站上找到）。我在清单17-7中重点介绍了 `myttt.py` 的关键部分。

```python
--snip--
def ttt():
    t.setup(600,600,100,200)
--snip--
    # 定义 smart_computer() 函数
    def smart_computer():
        if turn == "blue":
            nonturn = "white"
        else:
            nonturn = "blue"
        # 第一步选择中心
        if "5" in validinputs:
            return "5"
--snip--
        for move in valids:
            tooccupy = deepcopy(occupied)
            tooccupy[turn].append(move)
            if win_game(tooccupy,turn) == True:
                winner.append(move)
--snip--
    # 从人类玩家处获取走步
    def person():
        print_say(f"玩家 {turn}，你的走步是？")
        return voice_to_text().lower()
    # 从简单计算机处获取走步
    def simple_computer():
        return choice(validinputs)
    # 询问你选择的对手
    while True:
        print_say('''你希望对手是人类、
        简单计算机还是智能计算机？''')
        which_player = voice_to_text().lower()
        print_say(f"你说的是 {which_player}。")
        if 'person' in which_player:
            player = person
            break
        elif 'simple' in which_player:
            player = simple_computer
            break
        elif 'smart' in which_player:
            player = smart_computer
            break
    # 询问你是否想先手或后手
    while True:
        print_say("你想先手还是后手？")
        preference = voice_to_text().lower()
        print_say(f"你说的是 {preference}。")
        if 'first' in preference:
            preference = 1
            break
        elif 'second' in preference:
            preference = 2
            break
--snip--
    # 添加一个用于替换的单词字典
    to_replace = {'number ':"", 'cell ':"", 'column ':"",
                  'one':'1', 'two':'2', 'three':'3',
                  'four':'4', 'for':'4', 'five':'5',
                  'six':'6', 'seven':'7', 'eight':'8', 'nine':'9'}
    # 开始游戏循环
    while True:
        # 看看轮到谁走步
        if (preference+rounds)%2 == 0:
            print_say(f"玩家 {turn}，你的走步是？")
            inp = voice_to_text().lower()
        else:
            inp = player()
            if inp == None:
                inp = choice(validinputs)
        print_say(f"玩家 {turn} 选择了 {inp}。")
--snip--
        # 如果走步无效，则提醒
        if inp not in validinputs:
            print_say("抱歉，这是无效的走步！")
        # 如果走步有效，则继续
        else:
            # 移动到该单元格并放置玩家颜色的点
--snip--
try:
    bye()
except Terminator:
    print('exit turtle')
```

*清单17-7：用于创建井字棋功能的脚本*

与之前的井字棋版本不同，这里我们不使用 `messagebox` 模块来提醒我们获胜、平局和无效走步，因为我们无法使用语音命令从屏幕上移除消息框。你需要物理点击该框才能使其消失。相反，我们只会打印并宣布获胜、平局和无效走步。

我们定义了 `ttt()` 函数，我们将从VPA脚本中调用它来绘制游戏棋盘，并询问你是想与人类、简单计算机还是智能计算机对战。之后，脚本会询问你是想先手还是后手。游戏结束后，棋盘会从屏幕上消失，脚本会自动返回VPA的主菜单。

在 `ttt()` 函数中，我们使用了 `smart_computer()` 函数❶，它基于 `ttt_think.py` 中的 `best_move()` 函数，但为你提供了选择先手或后手的选项。我们将 `blue` 和 `white` 分别改为 `turn` 和 `nonturn`，这样如果计算机后手，它可以作为白方玩家。我们还允许智能计算机在后手时占据单元格5（如果它是空的），因为这样做会增加它赢得游戏的机会。

然后我们定义了 `person()` 函数❷，它允许人类玩家通过语音命令走步。类似地，`simple_computer()` 函数允许计算机随机走步❸。

### 启用井字棋功能

现在让我们将井字棋功能添加到最终的语音助手（VPA）中。以下是脚本 `vpa_final.py` 的相关部分：

```
--snip--
from mptpkg import ttt
--snip--
    # 启用井字棋游戏
    elif "tic" in inp and "tac" in inp and "toe" in inp:
        ttt()
        continue
--snip--
```

我们从本地的 `mptpkg` 包中导入了你刚刚创建的 `ttt()` 函数。要启用井字棋游戏，你需要在语音指令中包含 `tic`、`tac` 和 `toe`。游戏结束后，游戏棋盘会消失，你将返回主菜单。

以下是一次交互的示例，我的语音输入以粗体显示：

```
--snip--
How may I help you?
You just said play tic-tac-toe.

Do you want your opponent to be a person, a simple computer, or a smart computer?
You said simple computer.

Do you want to play first or second?
You said first.

Player blue, what's your move?
Player blue chooses 5.
Player white chooses 9.

Player blue, what's your move?
Player blue chooses number 7.
Player white chooses 6.

Player blue, what's your move?
Player blue chooses number three.
Congrats player blue, you won!

How may I help you?
--snip--
```

我通过说“Play tic-tac-toe”激活了游戏。然后我选择先手，对手是简单电脑。我通过占据5、7和3号格子赢得了游戏。

> **试一试**
> 运行 `vpa_final.py` 并启用井字棋功能。与智能电脑玩一局，让电脑先手。

## 四子棋模块

此时，添加四子棋模块应该很简单。我们可以修改井字棋模块，将游戏更改为四子棋。然后你将把本地模块导入到主脚本中。

### 创建四子棋模块

首先，我们将创建一个四子棋模块。脚本 `myconn.py` 基于第13章的 `conn_think_hs.py` 和你刚刚创建的 `myttt.py`。同样，我们不会使用 `messagebox` 来提醒我们关于胜利、平局和无效移动的信息。我们将定义一个 `conn()` 函数，以便在调用该函数时，游戏会出现在屏幕上，你可以开始玩。

与井字棋模块一样，你可以选择谁先手以及你的对手是谁。我们将红色和黄色分别更改为 `turn` 和 `nonturn`，这样如果电脑后手，它就可以成为黄色玩家。

为了节省空间，我不会在这里详细解释 `myconn.py`，但它可以在本书的资源文件夹 `/mpt/mptpkg` 中找到。现在打开它看看；然后返回到VPA的主脚本。

### 启用四子棋

将你刚刚创建的四子棋模块添加到最终的VPA中，如下所示的 `vpa_final.py`：

```
--snip--
from mptpkg import conn
--snip--
    # 启用四子棋
    elif "connect" in inp and ('4' in inp or 'four' in inp):
        conn()
        continue
--snip--
```

我们从本地的 `mptpkg` 包中导入了你刚刚创建的 `conn()` 函数。我们监听你语音指令中的激活短语 `Connect Four`。请注意，脚本可能会将你的语音转换为 `connect four` 或 `connect 4`。因此，我们需要使用 `'4' in inp` 或 `'four' in inp` 来涵盖这两种情况。

以下是游戏的一个示例输出：

```
--snip--
How may I help you?
You just said **play connect four**.

Do you want your opponent to be a person, a simple computer, or a smart computer?
You said **smart computer**.

Do you want to play first or second?
You said **second**.
Player red chooses 4.

Player yellow, what's your move?
Player yellow chooses **number three**.
Player red chooses 1.

Player yellow, what's your move?
Player yellow chooses **number three**.
Player red chooses 5.

Player yellow, what's your move?
Player yellow chooses **number three**.
Player red chooses 3.

Player yellow, what's your move?
Player yellow chooses **number two**.
Player red chooses 7.

Player yellow, what's your move?
Player yellow chooses **number two**.
Player red chooses 6.
Congrats player red, you won!

How may I help you?
--snip--
```

我选择后手，对手是智能电脑。通过在4、5、7和6列水平连接四个棋子，智能电脑赢得了游戏。

> **试一试**
> 运行 `vpa_final.py` 并启用四子棋功能。与简单电脑玩一局，让电脑后手。

## 股票价格模块

现在让我们为最终的VPA添加股票价格功能，先构建模块，然后导入它。

### 创建股市追踪模块

首先，我们将创建股票监控功能。脚本 `mystock.py` 包含如清单17-8所示的代码。

```
import requests
from yahoo_fin import stock_info as si

from mtpkg import print_say

# 定义stock_price()函数
def stock_price(v_inp):
    # 提取公司名称
    pos = v_inp.find("stock price of")
    myfirm = v_inp[pos+len("stock price of "):]
    # 从网站提取源代码
    # 防止在没有结果时崩溃
    try:
        # 从网站提取源代码
        url = 'https://query1.finance.yahoo.com/v1/finance/search?q='+myfirm
        response = requests.get(url)
        # 读取JSON数据
        response_json = response.json()
        # 获取对应于"quotes"的值
        quotes = response_json['quotes']
        # 获取股票代码
        ticker = quotes[0]['symbol']
        # 从Yahoo获取实时股票价格
        price = round(float(si.get_live_price(ticker)),2)
        # 说出股票价格
        print_say(f"the stock price for {myfirm} is {price} dollars")
        # 如果找不到价格，脚本会告诉你
    except:
        print_say("sorry, I cannot find what you are looking for!")

# 定义stock_market()函数
def stock_market():
    # 从Yahoo获取实时指数值
    dow = round(float(si.get_live_price('^DJI')),2)
    sp500 = round(float(si.get_live_price('^GSPC')),2)
    # 宣布指数值
    print_say(f"The Dow Jones Industry Average is {dow}.")
    print_say(f"The S&P 500 is {sp500}.")
```

清单17-8：用于创建股市追踪功能的脚本

在❶处，我们定义了 `stock_price()` 函数，将语音指令 `v_inp` 保存为参数。然后我们定位你语音指令中的公司名称，并用它来提取公司股票的股票代码❷。脚本访问雅虎财经，并根据股票代码获取股票价格❸。最后，脚本打印并播报股票价格。

我们还定义了 `stock_market()` ❹。当调用此函数时，它将检索道琼斯工业平均指数和标准普尔500指数的最新值。然后脚本打印并播报这两个数值。

### 启用股市追踪功能

现在将你刚刚创建的股票监控模块添加到最终的VPA中。以下是 `vpa_final.py` 的相关部分：

```
--snip--
from mptpkg import stock_market, stock_price
--snip--
    # 启用股票价格功能
    elif "stock price of" in inp:
        stock_price(inp)
        continue
    # 获取市场指数
```

## 语音翻译模块

我们最终将添加翻译功能，使你的语音助手能够将英文短语翻译成你选择的外语。

### 创建翻译模块

首先，我们将创建一个翻译模块。脚本 `mytranslate.py` 如清单 17-9 所示。
