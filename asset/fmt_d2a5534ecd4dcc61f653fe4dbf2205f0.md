
## 第7章

1. 参见`scrape_live_web2.py`，如下所示：

```python
from bs4 import BeautifulSoup
import requests
url = 'http://libraries.uky.edu'
page = requests.get(url)
soup = BeautifulSoup(page.text, "html.parser")
div = soup.find('div', class_="sf-middle")
contact = div.find("div", class_="dashing-li-last")
area = contact.find('span', class_="featured_area")
print(area.text)
atag = contact.find('span', class_="featured_email")
print(atag.text)
```

2. 参见`voice_podcast.py`，如下所示：

```python
from io import BytesIO
import requests
import bs4
from pygame import mixer
# Import functions from the local package
from mtpkg import voice_to_text, print_say
def podcast():
    # Break a long url into multiple lines
    url = ('https://goop.com/the-goop-podcast/'
           'gwyneth-x-oprah-power-perception-soul-purpose/')
    # Convert the source code to a soup string
    response=requests.get(url)
    soup = bs4.BeautifulSoup(response.text, 'lxml')
    casts = soup.findAll('audio', {'class':'podcast-episode__audio-player'})
    casts = str(casts)
    start = casts.find("https")
    end = casts.find(".mp3")
    cast= casts[start:end+4]
    # Play the mp3 using the pygame module
    mymp3 = requests.get(cast)
    voice = BytesIO()
    voice.write(mymp3.content)
    voice.seek(0)
    mixer.init()
    mixer.music.load(voice)
    mixer.music.play()
while True:
    print_say('Python is listening...')
    inp = voice_to_text().lower()
    print_say(f'you just said: {inp}')
    if inp == "stop listening":
        print_say('Goodbye!')
        break
    # If "podcast" in your voice command, play podcast
    elif "podcast" in inp:
        podcast()
        # Python listens in the background
        while True:
            background = voice_to_text().lower()
            # Stops playing if you say "stop playing"
            if "stop playing" in background:
                mixer.music.stop()
                break
```

### 第7章

1. 这是一个脚本：

```python
import arrow
from mtpkg import print_say
dt = arrow.now().format('MMMM D, YYYY')
tm = arrow.now().format('hh:mm:ss A')
print_say(f'today is {dt}, and the time now is {tm}.')
```

2. 将

```python
elif "stop" in voice_input:
```

改为

```python
elif "quit the script" in voice_input:
```

### 第9章

1. 更改如下：

```python
import turtle as t

t.Screen()
t.setup(500,400,100,200)
t.bgcolor('blue')
t.title('Modified Screen')
t.done()
t.bye()
```

2. 将

```python
t.forward(200)
t.backward(300)
```

改为

```python
t.backward(100)
t.forward(250):
```

3. 更改如下：

```python
import turtle as t

t.Screen()
t.setup(600,500,100,200)
t.title('Python Turtle Graphics')
t.hideturtle()
t.up()
t.goto(100,100)
t.dot(60,'lightgreen')
t.goto(-100,-100)
t.dot(60,'lightgreen')
t.done()
try:
    t.bye()
except Terminator:
    pass
```

4. 将

```python
t.pencolor('blue')
t.pensize(5)
```

改为

```python
t.pencolor('red')
t.pensize(3)
```

5. 代码如下：

```python
import turtle as t
t.Screen()
t.setup(600,500,100,200)
t.bgcolor('green')
t.title('Python Turtle Graphics')
t.hideturtle()
t.tracer(False)
t.pensize(6)
t.goto(200,0)
t.goto(200,100)
t.goto(0,100)
t.goto(0,0)
t.update()
t.done()
try:
    t.bye()
except Terminator:
    pass
```

### 第10章

1. 将

```python
t.goto(center)
t.write(cell,font = ('Arial',20,'normal'))
```

改为

```python
t.goto((center[0]-80, center[1]-80))
t.write(cell,font = ('Arial',15,'normal'))
```

2. 将

```python
print(f'(x, y) is ({x}, {y})')
```

改为

```python
print(f'(x, y) is ({x}, {y})')
print('x+y is ', x+y)
```

3. 将

```python
print('row number is ', row)
```

改为

```python
print(f'you clicked on the point ({x}, {y})')
print('row number is ', row)
```

4. 将

```python
# The blue player moves first
turn = "blue"
```

改为

```python
# The white player moves first
turn = "white"
```

5. 从脚本中删除以下内容：

```python
if '1' in occupied[turn] and '5' in occupied[turn] and '9' in
occupied[turn]:
    win = True
if '3' in occupied[turn] and '5' in occupied[turn] and '7' in
occupied[turn]:
    win = True
```

### 第11章

1. 将

```python
done()
```

改为

```python
rownum = 1
for y in range(-250, 300, 100):
    goto(325,y)
    write(rownum,font=('Arial',20,'normal'))
    rownum += 1
done()
```

2. 将

```python
sleep(0.05)
```

改为

```python
sleep(0.025)
```

3. 删除`vertical4()`函数的定义，并从脚本中删除以下内容：

```python
if vertical4(x, y, turn) == True:
    win = True
```

4. 将以下内容添加到字典`to_replace`中：

```python
'column ':'',
```

5. 参见`https://nostarch.com/make-python-talk/`上的`conn_hs_2player.py`。

### 第12章

1. 将

```python
coins[i].goto(-100 + 50 * i, 0)
```

改为

```python
coins[i].goto(-100 + 50 * i, -10)
```

2. 将

```python
coins[-(i+1)].hideturtle()
```

改为

```python
coins[i].hideturtle()
```

### 第13章

1. 将

```python
# The red player moves first
turn = "red"
```

改为

```python
# The yellow player moves first
turn = "yellow"
```

然后，删除

```python
# Computer moves first
computer_move()
```

同时，删除

```python
# Take column 4 in the first move
if len(occupied[3]) == 0:
    return 4
```

完整脚本位于`https://nostarch.com/make-python-talk/`上的`conn_think1_second.py`。

2. 参见书籍资源网站上的`ttt_think1.py`。

3. 参见书籍资源网站上的`ttt_think2.py`。

4. 值如下：

```python
cnt = {2:7, 1:5, 4:6}
```

请注意，由于值 4 和 5 都只出现一次，字典`cnt`中只显示其中一个，因为字典不能有两个相同键的元素：`maxcnt = 4`，且`cnt[maxcnt] = 6`。

5. 参见书籍资源网站上的`ttt_think.py`。

6. 参见书籍资源网站上的`ttt_simulation.py`和`ttt_ml.py`。

7. 参见书籍资源网站上的`outcome_ttt_think.py`和`outcome_ttt_ml.py`。

8. 黄色玩家赢得了第10局游戏。四个圆盘水平连接（在第2、3、4和5列）。

### 第14章

1. 将

```python
start_date = "2020-09-01"
end_date = "2021-02-28"
```

改为

```python
start_date = "2021-03-01"
end_date = "2021-06-01"
```

并将

```python
plt.plot(stock['Date'], stock['Adj Close'], c = 'blue')
```

改为

```python
plt.plot(stock['Date'], stock['Adj Close'], c = 'red')
```

2. 将

```python
formatter = mdates.DateFormatter('%m/%d/%Y')
```

改为

```python
formatter = mdates.DateFormatter('%m-%d-%Y')
```

并将

```python
plt.setp(fig.get_xticklabels(), rotation = 10)
```

改为

```python
plt.setp(fig.get_xticklabels(), rotation = 15)
```

### 第15章

1. 将

```python
usd = response_json['bpi']['USD']
# Get the price
price = usd['rate_float']
print(f"The Bitcoin price is {price} dollars.")
```

改为

```python
gbp = response_json['bpi']['GBP']
# Get the price
price = gbp['rate']
print(f"The Bitcoin price is {price} pounds.")
```

## 2. 修改

```
root.geometry("800x200")
# Create a label inside the root window
label=tk.Label(text="this is a label", fg="Red", font=("Helvetica", 80))
```

改为

```
root.geometry("850x160")
# Create a label inside the root window
label=tk.Label(text="here is your label", fg="Red", font=("Helvetica", 80))
```

## 3. 修改

```
root.after(1000, bitcoin_watch)
```

改为

```
root.after(800, bitcoin_watch)
```

## 4. 修改

```
maxprice = oldprice * 1.05
minprice = oldprice * 0.95
```

改为

```
maxprice = oldprice * 1.03
minprice = oldprice * 0.97
```

## 索引

### 符号

- `"""`（三引号），10，95

- `#`（井号），9

- `%`（取余）运算符，10

- `()`（圆括号）运算符，37

- `*`（星号）导入语句，43–44

- `*`（乘法）运算符，14–15，29–30

- `*args`参数，42

- `**`（幂）运算符，10，37

- `+`（加法）运算符，10，14–15，29–30

- `-`（减法）运算符，10

- `/`（正斜杠或除法）运算符，10，68

- `//`（整数除法）运算符，10

- `:`（冒号），19，40

- `<>`（标签）运算符，112–113

- `=`（赋值）运算符，14，20

- `==`（比较）运算符，20

- `\`（反斜杠），68

- `\n`（换行）字符，39

- `[]`（方括号）运算符，24，34

- `{}`（花括号）运算符，22，33

### A

- `<a>`标签，113，114，115

- `activate`命令，46–47

- 加法（`+`）运算符，10，29–30

- `adjust_for_ambient_noise()`函数，58，314

- 高级Linux声音架构（ALSA）消息，70

- `after()`函数，301

- 闹钟

    - 构建，144–146

    - 设置，146–147

- `alarm()`函数，146

- `alarm_clock.py`脚本，144–145

- 警报，301–303

- 别名，58，171

- alpha 和 beta 值，289，291

- `alpha_beta()`函数，293

- `alpha_beta_hs.py`脚本，292

- `alpha_beta.py`脚本，290

- ALSA（高级Linux声音架构）消息，70

- Anaconda 下载与安装，4–6

- Anaconda 导航器，4–5，6

- `append()`方法，30–31

- `area_hs.py`脚本，85

- 参数，40，41–42

- `arrow`模块，136，138–140，300

- 赋值（`=`）运算符，14，20

- 赋值语句，244–245

- 星号导入，43–44

- `AttributeError`消息，37

- `autofxt_xdate()`函数，281

### B

- `back4()`函数，217，245

- `backward()`函数，173

- 反斜杠（`\`），68

- Beautiful Soup 库，100，112，114–115，119

- `BeautifulSoup()`函数，115

- `best_move()`函数，245，249，252，256

- beta 和 alpha 值，289，291

- `bgcolor()`函数，171
