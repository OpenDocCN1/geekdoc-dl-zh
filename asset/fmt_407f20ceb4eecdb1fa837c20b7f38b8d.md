
```
Welcome to the calculator app!
Please enter the first number: 10
Please enter the second number: 5
----- Menu of operations -----
    1. Addition
    2. Subtraction
    3. Multiplication
    4. Division
Enter operation number: 3
10 * 5 = 50
```

（注：同样，更多关于这些和其他数学运算符的内容将在第3章中介绍）。

# 操作室 3

> 列出所有Python运算符并为每个运算符提供简要描述。42

以下是不同类型的Python运算符及其定义：

1. **算术运算符**：用于执行数学运算，如加法、减法、乘法、除法等。
2. **比较运算符**：用于比较值并返回布尔值（`True`或`False`），如等于、不等于、大于、小于等。
3. **逻辑运算符**：用于组合多个条件并返回布尔值，如`and`、`or`、`not`。
4. **位运算符**：用于对二进制数的各个位执行操作，如`AND`、`OR`、`XOR`等。
5. **赋值运算符**：用于为变量赋值，如`=`、`+=`、`-=`、`*=`、`/=`等。
6. **身份运算符**：用于比较两个对象的内存位置，如`is`、`is not`。
7. **成员运算符**：用于检查值是否存在于序列中，如`in`、`not in`。
8. **幂运算符**：用于将数字提升到某个幂，用`**`表示。

那么，让我们更仔细地看看每一个。

## 3.1 算术运算符

> 以生动的语调解释Python中算术运算符的细节，并包含一个代码示例来说明所有运算符的使用。该示例应比较关于漫威与X战警电影和票房的有趣统计数据。43

在Python中，算术运算符用于执行基本的数学运算，如加法、减法、乘法和除法。这些运算符用于操作数值数据类型，如整数和浮点数。

以下是Python中的关键算术运算符：

- **加法**：加号（`+`）用于加法。它将两个值相加。例如，`2 + 2`等于`4`。
- **减法**：减号（`-`）用于减法。它从第一个值中减去第二个值。例如，`5 - 2`等于`3`。
- **乘法**：星号（`*`）用于乘法。它将两个值相乘。例如，`3 * 4`等于`12`。
- **除法**：正斜杠（`/`）用于除法。它将第一个值除以第二个值。例如，`8 / 2`等于`4`。
- **整数除法**：双正斜杠（`//`）用于整数除法。它将第一个值除以第二个值，但结果向下取整为最接近的整数。例如，`8 // 3`等于`2`。
- **取模**：百分号（`%`）用于取模。它返回第一个值除以第二个值的余数。例如，`7 % 3`等于`1`。

让我们用这些运算符来玩点有趣的。下面是一个比较漫威与X战警电影及票房一些统计数据的例子：

```python
### 漫威和X战警电影统计数据
marvel_movies = 28
xmen_movies = 13
marvel_box_office = 22.55e9  # 单位：美元
xmen_box_office = 6.01e9     # 单位：美元
single_ticket = 15           # 单位：美元

### 加法
total_movies = marvel_movies + xmen_movies
print("两个系列电影总数:", total_movies)

### 减法
difference_movies = marvel_movies - xmen_movies
print("漫威比X战警多", difference_movies, "部电影")

### 乘法
money_needed = single_ticket * total_movies
print("在影院观看所有电影的总费用: US$", money_needed)

### 除法
total_box_office = marvel_box_office + xmen_box_office
average_box_office = total_box_office / total_movies
print(f"每部电影平均票房收入: US$ {average_box_office:,.2f}")

### 整数除法
years_needed = total_movies // 12  # 假设每月看1部电影

### 取模
plus_months_needed = total_movies % 12   # 假设每月看1部电影

print(f"观看所有电影所需时间（每月一部）: {years_needed}年零{plus_months_needed}个月。")
```

这段代码不言自明，产生以下输出：

```
两个系列电影总数: 41
漫威比X战警多 15 部电影
在影院观看所有电影的总费用: US$ 615
每部电影平均票房收入: US$ 696,585,365.85
观看所有电影所需时间（每月一部）: 3年零5个月。
```

> 那些票房变量中的数字`22.55e9`和`6.01e9`是什么意思？⁴⁴

数字`22.55e9`和`6.01e9`采用科学计数法，这是一种使用10的幂来表示非常大或非常小的数字的方式。在这种情况下，“`e9`”表示“乘以10的9次方”，即十亿。因此，`22.55e9`表示`225.5亿`，`6.01e9`表示`60.1亿`。这些数字很可能分别代表漫威和X战警电影的票房收入（以美元计）。

## 3.2 比较运算符

> 用生动的语调解释Python中比较运算符的细节，并包含一个代码示例来说明它们的用法，可以使用关于足球队的趣闻。⁴⁵

比较运算符，也称为关系运算符，用于在Python中比较值。比较的结果始终是一个布尔值：要么是`True`，要么是`False`。

以下是Python中的比较运算符列表：

- **`==`（等于）**：检查两个操作数的值是否相等。
- **`!=`（不等于）**：检查两个操作数的值是否不相等。
- **`<`（小于）**：检查左操作数的值是否小于右操作数的值。
- **`<=`（小于或等于）**：检查左操作数的值是否小于或等于右操作数的值。
- **`>`（大于）**：检查左操作数的值是否大于右操作数的值。
- **`>=`（大于或等于）**：检查左操作数的值是否大于或等于右操作数的值。

让我们用一个关于足球队的有趣例子来说明所有这些运算符的用法！假设我们有两支球队，皇家马德里和巴塞罗那，我们想比较它们的一些统计数据：

```python
### 皇家马德里统计数据
real_points = 70
real_goals_scored = 76
real_goals_conceded = 39
real_goal_difference = real_goals_scored - real_goals_conceded

### 巴塞罗那统计数据
barca_points = 65
barca_goals_scored = 85
barca_goals_conceded = 38
barca_goal_difference = barca_goals_scored - barca_goals_conceded

### 比较运算符
print(f"皇家马德里 ({real_points}) 和巴塞罗那 ({barca_points}) 积分相同:",
      real_points == barca_points)
print(f"皇家马德里 ({real_goals_scored}) 和巴塞罗那 ({barca_goals_scored}) 进球数不同:",
      real_goals_scored != barca_goals_scored)
print(f"皇家马德里 ({real_goals_conceded}) 失球数少于巴塞罗那 ({barca_goals_conceded}):",
      real_goals_conceded < barca_goals_conceded)
print(f"皇家马德里的净胜球 ({real_goal_difference}) 小于或等于巴塞罗那的净胜球 ({barca_goal_difference}):",
      real_goal_difference <= barca_goal_difference)
print(f"皇家马德里 ({real_points}) 积分多于巴塞罗那 ({barca_points}):",
      real_points > barca_points)
print(f"巴塞罗那 ({barca_goals_conceded}) 失球数多于皇家马德里 ({real_goals_conceded}):",
      barca_goals_conceded >= real_goals_conceded)
```

```
皇家马德里 (70) 和巴塞罗那 (65) 积分相同: False
皇家马德里 (76) 和巴塞罗那 (85) 进球数不同: True
皇家马德里 (39) 失球数少于巴塞罗那 (38): False
皇家马德里的净胜球 (37) 小于或等于巴塞罗那的净胜球 (47): True
皇家马德里 (70) 积分多于巴塞罗那 (65): True
巴塞罗那 (38) 失球数多于皇家马德里 (39): False
```

正如这个例子所示，这些比较运算符在Python编程中非常有用，因为它们允许我们检查不同值之间的关系，并基于这些关系做出决策。

## 3.3 逻辑运算符

> 用随意的语调解释Python中逻辑运算符的概念。在定义每个运算符后，包含一个代码示例来说明它们的用法。为此，使用一个快餐菜品表格，说明它们对素食者和纯素食者的适用性。⁴⁶

Python中的逻辑运算符是允许我们组合和操作表示真或假语句的布尔条件的工具。这些运算符主要与布尔变量一起使用，布尔变量只能是`True`或`False`。

Python中最常用的逻辑运算符是`and`、`or`和`not`。`and`运算符仅在两个操作数都为`True`时才返回`True`，而`or`运算符在至少一个操作数为`True`时返回`True`。`not`运算符用于反转其操作数的布尔值。

让我们考虑以下快餐菜品表格，说明它们对素食者和纯素食者的适用性：

| 菜品 | 素食者？ | 纯素食者？ |
|---|---|---|
| 芝士汉堡 | 否 | 否 |
| 玛格丽特披萨 | 是 | 否 |
| 花园沙拉 | 是 | 是 |
| 冰淇淋 | 是 | 否 |

我们可以使用逻辑运算符来回答诸如“哪些菜品同时适合素食者和纯素食者？”或“哪些菜品既不适合素食者也不适合纯素食者？”之类的问题。以下是一个示例代码，演示逻辑运算符的用法：

```python
### 定义布尔值
### (cb: 芝士汉堡, mp: 玛格丽特披萨, gs: 花园沙拉, ic: 冰淇淋)
cb_veg = False
cb_vegan = False
mp_veg = True
mp_vegan = False
gs_veg = True
gs_vegan = True
ic_veg = True
ic_vegan = False

### 打印逻辑运算符的结果
print("芝士汉堡同时适合素食者和纯素食者吗？ ", cb_veg and cb_vegan)
print("玛格丽特披萨同时适合素食者和纯素食者吗？ ", mp_veg and mp_vegan)
print("花园沙拉同时适合素食者和纯素食者吗？ ", gs_veg and gs_vegan)
print("冰淇淋同时适合素食者和纯素食者吗？ ", ic_veg and ic_vegan)
print("芝士汉堡适合素食者或纯素食者之一吗？ ", cb_veg or cb_vegan)
print("玛格丽特披萨适合素食者或纯素食者之一吗？ ", mp_veg or mp_vegan)
print("花园沙拉适合素食者或纯素食者之一吗？ ", gs_veg or gs_vegan)
print("冰淇淋适合素食者或纯素食者之一吗？ ", ic_veg or ic_vegan)
print("芝士汉堡不是素食者食品吗？ ", not cb_veg)
print("芝士汉堡不是纯素食者食品吗？ ", not cb_vegan)
```

输出如下：

```
芝士汉堡同时适合素食者和纯素食者吗？  False
玛格丽特披萨同时适合素食者和纯素食者吗？  False
花园沙拉同时适合素食者和纯素食者吗？  True
冰淇淋同时适合素食者和纯素食者吗？  False
芝士汉堡适合素食者或纯素食者之一吗？  False
玛格丽特披萨适合素食者或纯素食者之一吗？  True
花园沙拉适合素食者或纯素食者之一吗？  True
冰淇淋适合素食者或纯素食者之一吗？  True
芝士汉堡不是素食者食品吗？  True
芝士汉堡不是纯素食者食品吗？  True
```

## 3.4 位运算符

> 用友好但专业的语调解释Python中位运算符的概念。在定义每个运算符后，包含一个代码示例来演示如何使用它们。显示操作的结果，包括操作数的位序列和整数。⁴⁷

Python中的位运算符用于操作整数的位或二进制数字。它们独立应用于整数的每个位位置，因此得名“位运算”。

Python中有六种位运算符：按位与（`&`）、按位或（`|`）、按位异或（`^`）、按位非（`~`）、左移（`<<`）和右移（`>>`）。

- 按位与运算符返回一个新的整数，其中每个位仅在原始整数的两个位都为`1`时才设置为`1`。否则，该位设置为`0`。

以下是一个例子：

## 3.5 赋值运算符

> 以一种有趣的方式解释Python中的算术赋值运算符概念。⁵⁰

Python中的算术赋值运算符，就是一种将数学运算与快捷方式结合起来的有趣方式。你是否有时想通过加上或减去另一个值来更新一个值？那么，算术赋值运算符就是来让编码变得更轻松的！

让我给你一些现实生活中的例子。想象你有一个装满糖果的罐子。你想记录每天吃了多少糖果。你一开始有`10`颗糖果，第一天吃了`3`颗。你不必手动更新数值，可以使用算术赋值运算符“`-=`”从罐子的当前值中减去`3`。所以，你不必写`jar = 7`，而是可以写`jar -= 3`。

同样，假设你有一个装满硬币的存钱罐。假设这个存钱罐是一个现代魔法装置，能让你每月存的钱获得`10%`的利息。所以你从`10`美元开始，月底变成了`11`美元。你不必手动给存钱罐赋最终值，而是使用算术赋值运算符“`*=`”在当前余额上加上`1`。你不必写`piggy_bank = 11`，而是可以写`piggy_bank *= 1.1`：

```
piggy_bank = 10
print("Money now in the piggy_bank:\t$ ", piggy_bank)
piggy_bank *= 1.1
print("Money one month later:\t\t$ ", piggy_bank)
```

```
Money now in the piggy_bank:  $  10
Money one month later:        $  11.0
```

以下是Python中算术赋值运算符的其他一些示例：

```
x = 10
x += 5  # equivalent to x = x + 5
print(x)  # Output: 15

y = 20
y -= 3  # equivalent to y = y - 3
print(y)  # Output: 17

z = 7
z *= 2  # equivalent to z = z * 2
print(z)  # Output: 14

a = 16
a /= 4  # equivalent to a = a / 4
print(a)  # Output: 4.0

b = 5
b %= 2  # equivalent to b = b % 2
print(b)  # Output: 1
```

如你所见，算术赋值运算符是在Python中更新变量值的一种有趣且高效的方式。

## 3.6 身份运算符

> 以一种有趣的方式解释Python中的身份运算符概念。⁵¹

基本上，身份运算符用于比较Python中两个变量的内存位置。它们返回一个布尔值`True`或`False`，表示这些变量在内存位置方面是相同还是不同。

为了更好地理解，想象你有两个外观完全相同的杯子。乍一看，它们可能一模一样，但如果你仔细观察，会发现它们上面有不同的指纹。在Python中，身份运算符就像是检查两个对象是否具有相同的指纹。

以下是Python中的两个身份运算符：

- **`is`**：如果两个变量指向内存中的同一个对象，则返回`True`，否则返回`False`。
- **`is not`**：如果两个变量不指向内存中的同一个对象，则返回`True`，否则返回`False`。

让我们看一个例子。在这段代码中，我们定义了以《*赛车总动员*》电影角色命名的变量。然后我们使用身份运算符来比较它们：

```
### Define the cars
mcqueen = "Lightning McQueen"
doc = "Doc Hudson"
mater = "Tow Mater"

### Use identity operators to compare the cars
print(f"{mcqueen} is {doc}: ", mcqueen is doc)
print(f"{mcqueen} is not {mater}: ", mcqueen is not mater)

### Assign one variable to the other
mcqueen = doc
print(f"After assigning, {mcqueen} is {doc}: ", mcqueen is doc)

### Check if a car is None
sally = None
print(f"{sally} is None: ", sally is None)

sally = "Sally Carrera"
print(f"After assigning, {sally} is None: ", sally is None)
```
