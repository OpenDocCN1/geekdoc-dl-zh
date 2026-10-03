
# 语音激活在线直播电台

## 代码实现

将网页驱动程序放在此脚本所在的同一文件夹中，并从`selenium`导入网页驱动函数。

```python
## 将网页驱动程序放在此脚本所在的同一文件夹中
## 从selenium导入网页驱动函数
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

## 从本地包导入函数
from mtpkg import voice_to_text, print_say

def live_radio():
    global button
    chrome_options = Options()
    chrome_options.add_argument("-headless")
    browser = webdriver.Chrome(executable_path='./chromedriver', chrome_options=chrome_options)
    browser.get("https://onlineradiobox.com/us/")
    button = browser.find_element_by_xpath('//*[@id="b_top_play"]')
    button.click()

    while True:
        print_say("how may I help you?")
        inp = voice_to_text().lower()
        print_say(f'you just said {inp}')
        if inp == "stop listening":
            print_say('Goodbye!')
            break
        elif "radio" in inp:
            print_say('OK, play live radio online for you!')
            live_radio()
            while True:
                background = voice_to_text().lower()
                if "stop playing" in background:
                    button.click()
                    break
                else:
                    continue
```

清单6-11：用于语音激活在线直播电台的Python代码

## 代码解析

我们首先导入所有需要的模块。由于我们需要语音识别和文本转语音功能，我们从本地`mysr`模块导入`voice_to_text()`将语音转换为文本。我们还从本地`mysay`模块导入`print_say()`将文本转换为人类语音。

然后我们定义`live_radio()`函数，以实现`play_live_radio.py`的功能，并进行了一些修改❶。当该函数被激活时，脚本将访问在线直播电台并点击播放按钮，从而开始播放直播电台。我们还使用了无头选项，这样你就不会看到浏览器弹出。我们还将变量`button`设为全局变量，以便在脚本后续部分使用该变量。

第2行开始一个无限循环。在每次迭代中，脚本会询问：“我能为你做些什么？”当你对着麦克风说话后，`voice_to_text()`会将你的语音转换为文本，并将其保存为字符串变量`inp`。`lower()`函数将所有字符转换为小写，以避免因字母大小写不匹配而导致的问题3。

当你说“停止收听”时，代码的`if`分支被激活4。脚本打印“再见”，循环中断，脚本结束。当你的语音命令中包含“radio”一词时，代码的`elif`分支被激活5。因此，`live_radio()`被调用，在线直播电台开始播放。当电台播放时，脚本会在后台静默监听你。如果在电台播放时你任何时候说“停止播放”，按钮将再次被点击，电台将从“播放”状态切换到“停止”状态。之后，脚本退出电台模式，返回主菜单。

> **自己试试看**

Magic 106.7 FM是波士顿的一个电台（https://www.radio.com/magic1067/listen）。

编写一个类似于`voice_live_radio.py`的脚本，以语音激活该网站上的直播电台。

## 语音激活视频

你可以将上一节学到的方法应用于语音激活预录制的在线视频，甚至是在线直播电视。

NBC Nightly News with Lester Holt在https://www.nbcnews.com/nightly-news-full-episodes/提供预录制的视频，如图6-7所示。

![](img/5c4d6d980b79c0d1c6e3676f3057f7ea_60_0.png)

我们将使用Python与网页浏览器交互，点击播放按钮以激活在线视频。你可以在视频画面上看到一个三角形的播放按钮。按照第XX页“控制网页”中的步骤找到该按钮的XPath。

清单6-12中的脚本`voice_online_video.py`展示了如何语音激活在线音乐视频。

```python
## 从本地包导入函数
from mtpkg import voice_to_text, print_say

## 从selenium导入网页驱动函数
from selenium import webdriver

def online_video():
    browser = webdriver.Chrome(executable_path='./chromedriver')
    browser.get("https://www.nbcnews.com/nightly-news-full-episodes")
    button = browser.find_element_by_xpath(
        '//*[@id="content"]/div/div[5]/div/div/div[3]/div/section[1]'
        '/div/article/div[1]/h2/a[2]/span')
    button.click()
    while True:
        print_say("how may I help you?")
        inp = voice_to_text().lower()
        print_say(f'you just said {inp}')
        if inp == "stop listening":
            print('Goodbye!')
            break
        elif "video" in inp:
            print_say('OK, play online video for you!')
            online_video()
            break
```

清单6-12：用于语音激活在线视频的脚本

其逻辑与处理直播电台时相同。我们首先定义`online_video()`函数，以便稍后调用❶。当该函数被激活时，脚本将访问该网站，定位播放按钮的XPath❷并点击它❸，从而开始播放视频。

第❹行开始一个无限循环。在每次迭代中，脚本会询问：“我能为你做些什么？”当你对着麦克风说话后，`voice_to_text()`会将你的语音转换为文本，并将其保存为全小写的字符串变量`inp`。

当你说“停止收听”时，代码的`if`分支被激活。脚本打印“再见”，循环中断，脚本结束。当你的语音命令中包含“video”一词时，代码的`elif`分支被激活❺。因此，`online_video()`被调用，在线视频开始播放。

> **自己试试看**

Vimeo在https://vimeo.com/160883302提供了一个Katy Perry的音乐视频。

编写一个脚本，以语音激活该在线音乐视频（如果定位有困难，可以尝试XPath `//*[@id="160883302"]/div[7]/div[3]/button`）。

## 总结

在本章中，你学习了网络抓取的基础知识：HTML的工作原理，包括HTML标签的不同类型和用途，以及如何使用Beautiful Soup库解析HTML文件并抓取所需信息。

掌握了这些技术后，你学习了如何解析在线播客`NPR News Now`的源文件并定位其MP3文件。然后你使用了`webbrowser`模块播放在线MP3。你还学习了如何语音激活在线播客，使用`pygame`模块播放音频文件，以便你可以随时通过语音命令停止播放。

接着你学习了语音激活Online Radio Box电台。具体来说，你学习了如何使用Selenium网页驱动程序与网页浏览器交互。你学习了如何指导Python点击播放按钮以激活直播电台广播。你还学习了使用语音控制来完成这些任务。

最后，你将同样的想法应用于在线视频，例如`NBC Nightly News with Lester Holt`。

## 章末练习

1. 修改`parse_local.py`，打印出肯塔基大学图书馆的`<a>`标签的class属性值和网址。

2. 修改`scrape_live_web.py`，打印出如图6-3所示的网站区域“All Other Questions & Comments”的信息。

3. 此URL指向一个由Gwyneth Paltrow和Oprah Winfrey主持的播客：https://goop.com/the-goop-podcast/gwyneth-x-oprah-power-perception-soul-purpose/。编写一个脚本，以语音激活该在线播客。

# 构建虚拟个人助手

在本章和下一章中，你将学习如何创建自己的虚拟个人助手（VPA），类似于亚马逊的Alexa。你将首先概览你的VPA及其功能。然后你将一次性导入所有需要的模块，以便立即开始运行你的VPA。你将创建一个脚本，使你的VPA全天候待命而不打扰你。每当你需要帮助时，你可以说“Hello Python”来唤醒它；当你希望它再次待命时，你可以使用语音命令将其置于待机模式。

之后，你将研究可以添加到VPA的各种功能。前两个是计时器和闹钟。

第三个功能使你的VPA能够讲笑话。当你说“给我讲个笑话”时，脚本将从列表中随机选择一个笑话并大声讲给你听。

第四项功能是发送电子邮件。如果你说“给杰西卡发一封邮件”，脚本将激活邮件功能，从你的收件人列表中检索杰西卡的电子邮件地址，并询问你邮件的主题和内容，你可以在告诉虚拟个人助理发送之前口述这些内容。

在第8章中，你将学习如何让你的VPA能够回答（几乎）任何问题。在开始之前，请为本章设置文件夹`/mpt/ch07/`。一如既往，本章的所有脚本都可在本书的资源页面找到：https://www.nostarch.com/makepythontalk/。

## 新技能

- 创建待机模式，全天候静默等待你的命令
- 使用语音识别模块中的超时选项使其响应更灵敏
- 设置计时器或闹钟
- 语音激活讲笑话功能
- 使用`smtplib`模块让Python发送电子邮件

## VPA概览

在了解VPA的功能之前，让我们先探索它的结构。你将从下载所需文件并安装第三方模块开始。

### 下载VPA文件

让我们下载所需的文件。访问本书的资源网站 https://www.nostarch.com/makepythontalk ，从`/mpt/mptpkg/`目录下载以下文件：`mywakeup.py`、`mytimer.py`、`myalarm.py`、`myjoke.py`和`myemail.py`。将它们放在你计算机上存放自制本地包文件的同一目录中。具体说明请参考第6章。我将在本章后面解释这些文件的用途。

> **注意** 文件`mywakeup.py`、`mytimer.py`等是本地模块文件，应放入本地包`mptpkg`中。因此，它们应放在包文件夹`/mpt/mptpkg/`中，而不是章节文件夹`/mpt/ch07/`中。

接下来，打开你计算机上包目录`/mpt/mptpkg/`中的脚本`__init__.py`。你可能还记得，在第6章中，你已经将以下两行代码放入其中：

```python
from .mysr import voice_to_text
from .mysay import print_say
```

将清单7-1中的五行代码添加到`__init__.py`的末尾。

```python
from .mywakeup import wakeup
from .mytimer import timer
from .myalarm import alarm
from .myjoke import joke
from .myemail import email
```

清单7-1：将函数从本地模块导入本地包

这段代码将五个函数`wakeup()`、`timer()`、`alarm()`、`joke()`和`email()`从五个模块导入到本地包中，以便你稍后可以在包级别导入它们。关于这一点，稍后会详细说明。

接下来，访问本书的资源网站，从章节目录`/mpt/ch07/`下载`vpa.py`。将其保存在你计算机上存放本章Python脚本的位置。`vpa.py`的代码如清单7-2所示。

```python
## 从本地包导入函数
from mptpkg import voice_to_text, print_say, wakeup, timer, alarm, joke, email

## 将脚本置于待机状态
while True:
    # 在待机状态下静默捕获你的语音命令
    wake_up = wakeup()
    # 你可以说“你好，Python”来唤醒VPA
    while wake_up == "Activated":
        print_say("How may I help you?")
        inp=voice_to_text().lower()
        print_say(f'You just said {inp}.')
        if "back" in inp and "stand" in inp:
            print_say('OK, back to standby, let me know if you need help!')
            break
        # 激活计时器
        elif "timer for" in inp and ("hour" in inp or "minute" in inp):
            timer(inp)
            continue
        # 激活闹钟
        elif "alarm for" in inp and ("a.m." in inp or "p.m." in inp):
            alarm(inp)
            continue
        # 激活讲笑话功能
        elif "joke" in inp and "tell" in inp:
            joke()
            continue
        # 激活发送邮件功能
        elif "send" in inp and "email" in inp:
            email()
            continue
        else:
            continue
    # 通过语音输入“停止”来结束脚本
    if wake_up == "ToQuit":
        print_say("OK, exit the script, goodbye!")
        break
```

清单7-2：VPA的Python代码

我们首先从本地包`mptpkg`导入七个函数（`voice_to_text()`、`print_say()`、`wakeup()`等）❶。清单7-1中的代码已经将五个函数（`wakeup()`、`timer()`等）从本地模块导入到`mptpkg`，因此这里我们直接在包级别导入函数。

我们通过创建一个无限循环来启动脚本❷。在每次迭代中，VPA在后台静默监听你的语音命令❸。你可以说“你好，Python”来唤醒VPA❹。唤醒后，VPA会问“我能帮你什么？”并接收你的语音命令❺。你可以激活VPA的四项功能之一❻：设置计时器、设置闹钟、讲笑话或发送电子邮件。

当你完成操作时，可以通过在语音输入中包含“返回”和“待机”将VPA重新置于待机状态。当脚本处于待机状态时，你可以说“停止脚本”或“停止监听”来终止脚本❼。

在运行`vpa.py`之前，你需要安装一个第三方模块。

### 安装arrow模块

我们将首先安装`arrow`模块，用于VPA中计时器和闹钟功能的时间和日期显示。

Python标准库有几个可以显示时间和日期的模块，包括著名的`time`和`datetime`。然而，它们的格式化比较复杂，用户友好性不高。此外，你需要使用Python标准库中的多个模块来实现我们在本章中试图完成的功能。因此，我们将使用第三方模块`arrow`，它提供了更便捷的时间处理方式。

你可以在Anaconda提示符（Windows）或终端（Mac或Linux）中使用以下命令安装`arrow`，前提是已激活虚拟环境`chatting`：

```bash
conda install arrow
```

### 管理待机模式

在这里，你将为VPA设置待机模式。在本节结束时，你将能够通过说“你好，Python”来激活VPA。VPA会回应“我能帮你什么？”

如果你接着说“返回待机”，脚本将返回待机模式并保持静默。在待机状态下，你甚至可以通过在语音命令中包含“停止”来选择结束脚本。

### 创建本地模块mywakeup

首先，你将设置脚本以识别特定命令。在Spyder编辑器中打开你刚刚下载的`mywakeup.py`。这个脚本基于第3章的`mysr.py`，但进行了一些重大修改。清单7-3突出了这些差异。
