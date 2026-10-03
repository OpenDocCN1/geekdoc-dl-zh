

# jumbled Word—使用 Python 和 Jupyter IPyWidget 的游戏

> 原文：<https://pub.towardsai.net/jumbled-word-game-3fc416829fe4?source=collection_archive---------4----------------------->

## 编程

![](img/7f1631f967cccf4b815b3b883f8184b4.png)

冗杂的文字游戏 | 来源：图片由作者提供。

## 介绍

这个游戏可以由单个用户玩，它涉及到字典中的一个随机单词，这个单词是杂乱无章的。用户必须猜测并在定时器控制的游戏环境中输入相同的内容。

## 规则

玩家可以从下拉菜单中选择一个级别，即初级、中级和高级。当玩家单击开始按钮时，会出现以下结果：

*   基于所选择的级别，根据所选择的级别，随机弹出长度为 4、5、6 的单词。
*   一个计时器在底部启动，根据选择的级别，启动时间为 80、100 和 120 秒。
*   “继续”和“暂停”按钮已启用。
*   提示按钮根据所选的级别启用。
*   如果选择的级别是初学者，则提示按钮被禁用。
*   如果选择的级别是中级或高级，则提示按钮将启用默认提示文本。
*   单击开始按钮后，下拉菜单被禁用。

当玩家单击暂停按钮时，会出现以下结果：

*   提示按钮被禁用。
*   暂停按钮被禁用，以防止多次点击。
*   用户输入答案的文本框被禁用。
*   无论等级如何，分数都会减少 1。但是，当它为 0 时，它不会减少。
*   底部的计时器会暂停。

当玩家单击“继续”按钮时，会出现以下结果：

*   用户输入答案的文本框被启用。
*   暂停按钮已启用。
*   提示按钮基于以下约束被启用。
*   如果选择的级别是初级，则禁用该级别。
*   如果选择的等级是中级或高级，如果玩家使用了所有的提示，那么它将被禁用。
*   否则它被启用。
*   底部的计时器从暂停的地方继续计时。

当玩家单击退出按钮时，会出现以下结果：

*   开始、暂停、继续和退出按钮被禁用。
*   下拉菜单、文本框和提示按钮被禁用。
*   基本上，它会使所有相关的控件失效，用户必须重新运行游戏。

分数是根据所选的级别决定的。内容如下：

*   如果选择的级别是初级，分数会增加 1。
*   如果选择的级别是中级，分数会增加 2。
*   如果选择的级别是高级，分数会增加 4。

提示的数量取决于所选的级别。内容如下：

*   如果选择的级别是初学者，则为 0。
*   如果选择的级别是中级，则为 1。
*   如果选择的级别是高级，则为 2。

要猜测的随机单词的长度是根据所选的级别决定的。内容如下：

*   如果选择的级别是初级，则为 4 级。
*   如果选择的级别是中级，则为 5。
*   如果选择的级别是高级，则为 6。

定时器值根据所选的级别决定。内容如下：

*   如果选择的等级是初级，则为 80 秒。
*   如果选择的级别是中级，则为 100 秒。
*   如果选择的级别是高级，则为 120 秒。

## 游戏部分

混乱的单词是小写的，玩家必须用小写输入文本。根据输入的文本，如果它匹配随机词，那么计时器停止，在底部的“右”的消息生成，分数得到更新。否则游戏继续进行，直到计时器倒计时结束。如果玩家尝试了一次，但是不正确，那么在底部会产生一个“错误”的信息。在没有尝试的情况下，完成后仅显示计时器倒计时值。

## 密码




# 单词拼图游戏（Word Jumble Game）

## 环境准备

安装必要的依赖库：

```python
!pip install ipywidgets
!pip install requests
```

导入所需的模块：

```python
import copy
import random
import threading
import time
import ipywidgets
import requests
from IPython.display import display
```

## 全局变量初始化

```python
random_word = ''
score = 0
random_word_length = 0
no_of_hints = 0
data = []
hint_letter = ''
```

## UI 组件定义

创建游戏界面所需的各个组件：

```python
jumbled_text = ipywidgets.Label(value='Jumbled Text : ')
text_entered = ipywidgets.Label(value='Text Entered : ')
text = ipywidgets.Text(description="Text", disabled=True)
score_label = ipywidgets.Label(value='Score : ')
hint_text = ipywidgets.Label(value='Hint Text : ')
hint_remaining = ipywidgets.Label(value='Hints Remaining : ')
btn_hint = ipywidgets.Button(description='Hint', disabled=True)
high_score_label = ipywidgets.Label(value='High Score : ')
time_remaining = 0
```

## 文本输入事件处理

```python
def text_change(change):
    """
    当用户通过文本框输入文本时，更新"文本已输入"标签的值。
    当输入的文本等于随机单词时，文本框内容被清空。
    :param change: 处理文本框的变更事件。
    """
    if change["new"] == "Expected":
        text.value = ""
    text_entered.value = "Text Entered : " + change["new"]

text.observe(text_change, names='value')
```

## 难度选择下拉菜单

```python
w = ipywidgets.Dropdown(
    options=['Beginner', 'Intermediate', 'Advanced'],
    value='Beginner',
    description='Choose Level:',
)
```

## 核心功能函数

### 设置提示文本

```python
def set_hint_text():
    """
    为中级和高级难度设置默认提示文本。
    默认提示文本为基于所选难度生成的'__'*{word_length}。
    """
    initial_hint_text = ''
    if random_word_length > 4:
        for i in range(random_word_length):
            initial_hint_text += '__'
            if i < random_word_length - 1:
                initial_hint_text += " "

    hint_text.value = 'Hint Text : ' + initial_hint_text
```

### 打乱随机单词

```python
def jumble_random_word():
    """
    根据所选难度打乱指定长度的随机单词。
    random.shuffle() 方法有时会返回相同的字符串，因此使用 while 循环重新迭代。
    此外，上述生成的随机单词可能是从 json 获取的数据中的一个单词，因此也需要重新迭代。
    :return: 打乱后的单词。
    """
    set_word_length_on_level()
    set_random_word()
    temp_word = random_word
    random_word_list = list(random_word)
    temp = copy.deepcopy(random_word_list)
    while temp == random_word_list or temp_word in data:
        random.shuffle(random_word_list)
        temp_word = ''.join(random_word_list)
    jumbled_word = ''.join(random_word_list)
    return jumbled_word
```

### 设置随机单词

```python
def set_random_word():
    """
    根据用户选择的难度设置随机单词。
    """
    global data
    global random_word
    words_with_length_k = []
    response = requests.get("http://raw.githubusercontent.com/sindresorhus/mnemonic-words/master/words.json")
    data = response.json()
    for _, value in enumerate(data):
        if len(value) == random_word_length:
            words_with_length_k.append(value)
    random_word = random.choice(words_with_length_k)
```

### 根据难度设置单词长度

```python
def set_word_length_on_level():
    """
    根据所选难度设置随机单词长度。
    """
    global random_word_length
    if w.value == 'Beginner':
        random_word_length = 4
    elif w.value == 'Intermediate':
        random_word_length = 5
    elif w.value == 'Advanced':
        random_word_length = 6
```

## 界面显示

```python
display(w)
display(score_label)
display(jumbled_text)
b = ipywidgets.HBox([hint_text, btn_hint, hint_remaining])
display(b)
display(text_entered, text)
```

## 控制按钮

```python
btn_start = ipywidgets.Button(description='Start')
btn_pause = ipywidgets.Button(description='Pause', disabled=True)
btn_resume = ipywidgets.Button(description='Resume', disabled=True)
btn_exit = ipywidgets.Button(description='Exit')
left_box = ipywidgets.VBox([btn_start, btn_pause])
right_box = ipywidgets.VBox([btn_resume, btn_exit])
a = ipywidgets.HBox([left_box, right_box])
display(a)
```

## 按钮事件处理

### 暂停按钮点击事件

```python
def on_pause_button_clicked(b):
    """
    暂停按钮的点击事件。
    通过 threading 通知计时器线程停止。
    禁用文本框和提示按钮。
    禁用暂停按钮。
    根据约束条件扣减分数。
    :param b: 暂停按钮。
    """
    global score
    e.clear()
    b.disabled = True
    text.disabled = True
    btn_hint.disabled = True
    if score > 0:
        score -= 1
        score_label.value = 'Score : ' + str(score)

btn_pause.on_click(on_pause_button_clicked)
```

### 退出按钮点击事件

```python
def on_exit_button_clicked(b):
    """
    退出按钮的点击事件。
    通知计时器线程停止。
    使所有控件失效。
    :param b: 退出按钮。
    """
    e.clear()
    text.disabled = True
    btn_start.disabled = True
    btn_resume.disabled = True
    btn_pause.disabled = True
    b.disabled = True
    w.disabled = True
    btn_hint.disabled = True

btn_exit.on_click(on_exit_button_clicked)
```

### 提示按钮点击事件

```python
def on_hint_button_clicked(b):
    """
    提示按钮的点击事件。
    根据所选难度更新提示文本。
    更新剩余提示次数标签的值。
    根据剩余提示次数禁用提示按钮。
    :param b: 提示按钮。
    """
    global no_of_hints
    global hint_letter
    s_upd = ''

    if no_of_hints == 0:
        s_upd += random_word[0]
        hint_letter = random_word[0]
        s_upd += " "
        for i in range(random_word_length - 1):
            s_upd += '__'
            if i < random_word_length - 2:
                s_upd += " "
    elif no_of_hints == 1:
        for i in range(random_word_length):
            if i > 0:
                if i == 3:
                    s_upd += random_word[3]
                else:
                    s_upd += '__'
            else:
                s_upd += hint_letter
            if i < random_word_length - 1:
                s_upd += " "

    hint_text.value = 'Hint Text : ' + s_upd
    no_of_hints += 1
    set_hint_remaining()
    btn_hint.disabled = disable_hint_button_based_on_hints()

btn_hint.on_click(on_hint_button_clicked)
```

### 恢复按钮点击事件

```python
def on_resume_button_clicked(b):
    """
    恢复按钮的点击事件。
    通知计时器线程恢复运行。
    启用文本框。
    如果暂停按钮被禁用，则启用它。
    根据剩余提示次数启用/禁用提示按钮。
    :param b: 恢复按钮。
    """
    e.set()
    text.disabled = False
    if(btn_pause.disabled):
        btn_pause.disabled = False
    btn_hint.disabled = disable_hint_button_based_on_hints()
```

### 根据提示次数禁用提示按钮

```python
def disable_hint_button_based_on_hints():
    """
    根据游戏难度的约束条件禁用提示按钮。
    :return: True 表示按钮可以被禁用，否则返回 False。
    """
    return (random_word_length == 4) or (random_word_length == 5 and no_of_hints == 1) or (random_word_length == 6 and no_of_hints == 2)

btn_resume.on_click(on_resume_button_clicked)
```

## 计时器相关函数

### 根据难度设置计时器

```python
def set_timer_based_on_level():
    """
    根据游戏难度设置计时器。
    """
    global time_remaining
    if w.value == 'Beginner':
        time_remaining = 80
    elif w.value == 'Intermediate':
        time_remaining = 100
    elif w.value == 'Advanced':
        time_remaining = 120
```

### 设置剩余提示次数

```python
def set_hint_remaining():
    """
    根据每个游戏难度的提示次数设置剩余提示标签的值。
    """
    value = 0
    if random_word_length == 5:
        value = 1 - no_of_hints
    elif random_word_length == 6:
        value = 2 - no_of_hints

    hint_remaining.value = 'Hints Remaining : ' + str(value)
```

### 开始按钮点击事件

```python
def on_start_button_clicked(b):
    """
    开始按钮的点击事件。
    调用基于难度设置计时器的函数。
    调用打乱随机单词的函数。
    调用设置提示文本和剩余提示次数的函数。
    调用 threading 机制启动倒计时器。
    禁用开始按钮，同时启用暂停和恢复按钮。
    启用文本框并禁用下拉菜单。
    根据随机单词长度禁用提示按钮。

    :param b: 开始按钮。
    """
    set_timer_based_on_level()
    jumbled_word = jumble_random_word()
    jumbled_text.value = "Jumbled Text : " + jumbled_word
    set_hint_text()
    set_hint_remaining()
    thread = threading.Thread(target=countdown, args=(e,))
    thread.start()
    e.set()
    btn_start.disabled = True
    text.disabled = False
    btn_pause.disabled = False
    btn_resume.disabled = False
    w.disabled = True
    if random_word_length > 4:
        btn_hint.disabled = False

btn_start.on_click(on_start_button_clicked)
```

## 分数更新与结果输出

### 根据难度更新分数

```python
def update_score_on_level():
    """
    根据所选游戏难度更新游戏分数。
    """
    global score
    if w.value == 'Beginner':
        score += 1
    elif w.value == 'Intermediate':
        score += 2
    else:
        score += 4
```

### 在控制台输出结果

```python
def print_result_on_console(result):
    """
    游戏结束后打印结果。
    :param result: 游戏结束后要打印在控制台上的消息，即 Right/Wrong。
    """
    print(result, end='\r')
    text.value = ""
```

## 倒计时线程函数

```python
def countdown(event):
    """
    基于游戏难度运行计时器，并处理线程通知以根据用户操作启动/停止计时器。
    用户操作指的是点击恢复/暂停按钮。
    调用在控制台打印结果消息的函数。
    调用更新分数的函数。
    在屏幕底部打印倒计时。
    游戏完成后启用下拉菜单，同时使其他控件失效。
    启用开始按钮。
    :param event: 表示作为 threading 的目标函数。
    """
    global time_remaining
    global no_of_hints
    global data
    event_is_set = True

    while time_remaining >= 0 and event_is_set:
        event_is_set = e.wait()
        if text.value == random_word:
            print_result_on_console("Right")
            time_remaining = 0
            update_score_on_level()
            break

        minutes, secs = divmod(time_remaining, 60)
        time_format = '{:02d}:{:02d}'.format(minutes, secs)
        print(time_format, end='\r')
        time.sleep(1)
        time_remaining -= 1

    if text.value != "" and text.value != random_word:
        print_result_on_console("Wrong")

    score_label.value = 'Score : ' + str(score)
    hint_remaining.value = 'Hints Remaining : '
    jumbled_text.value = "Jumbled Text : "
    btn_start.disabled = False
    w.disabled = False
    text.disabled = True
    hint_text.value = 'Hint Text : '
    btn_hint.disabled = True
    btn_pause.disabled = True
    btn_resume.disabled = True
    no_of_hints = 0
    data = []

e = threading.Event()
```
