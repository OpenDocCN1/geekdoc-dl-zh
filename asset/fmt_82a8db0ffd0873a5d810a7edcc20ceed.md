
## 3. 乘法表矩阵

编写一个程序，生成从 1 到 10 的乘法表矩阵。使用嵌套循环遍历行和列并计算乘积。

示例：

```
输出:
乘法表矩阵:
1  2  3  4  5  6  7  8  9  10
2  4  6  8  10 12 14 16 18 20
3  6  9  12 15 18 21 24 27 30
...
10 20 30 40 50 60 70 80 90 100
```

## 4. 成绩计算器

创建一个程序，计算一个班级的平均成绩。提示用户输入学生人数和科目数量。使用嵌套循环输入和计算成绩，然后显示平均成绩。

示例：

```
输出:
输入学生人数: 3
输入科目数量: 4

输入学生1的成绩:
科目1: 85
科目2: 90
科目3: 80
科目4: 95

输入学生2的成绩:
科目1: 75
科目2: 70
科目3: 85
科目4: 80

输入学生3的成绩:
科目1: 95
科目2: 90
科目3: 92
科目4: 88

平均成绩: 85.83
```

## 5. 字母赛跑

创建一个程序，模拟两个用户定义的字母在 5 个连续移动中的赛跑。每个参赛者在每次移动中可以向右移动最多 5 个随机步数。程序应在每次移动后显示字母的位置，并在最后一次移动结束时使用三元运算符确定获胜者。你可以使用嵌套循环分别控制比赛移动和参赛者步数。

示例：

```
输入: A, Z
输出:
[移动 1]
..A
....Z

[移动 2]
......A
.....Z

[移动 3]
.........A
..........Z

[移动 4]
...........A
............Z

[移动 5]
..............A
...............Z

平局！
```

## 6. FizzBuzz 游戏

编写一个程序，打印从 1 到 100 的数字。对于 3 的倍数，打印 `"Fizz"` 代替数字。对于 5 的倍数，打印 `"Buzz"`。对于同时是 3 和 5 的倍数的数字，打印 `"FizzBuzz"`。使用嵌套的 `for/if/else` 结构来检查条件。

示例：

```
输出:
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
```

# 容器区域 5

> 用友好易懂的语言解释什么是容器结构，然后列出 Python 中所有可用的容器结构，并为每种结构提供简要说明，使用现实生活中的类比。

Python 中的容器结构是一种能够容纳多个值或对象的数据结构。它允许你以结构化的方式组织和存储数据。每种容器结构都有其独特的特点，适用于不同的用途。

1. **列表：** 想象一个购物袋，你可以把各种物品放进去。它是一个有序的元素集合，元素可以是不同类型。

2. **元组：** 想象一个密封的信封，里面装着多条信息。元组类似于列表，但它是不可变的，意味着一旦创建就不能修改。

3. **集合：** 想象一个抽屉，里面装满了独特的物品。集合是一个无序的唯一元素集合。

4. **字符串：** 将字符串视为一个句子或一个字符序列。它是一个不可变的容器，容纳着一个字符集合。

5. **字典：** 想象一本现实中的字典，里面存储着单词及其定义。字典是一种键值对数据结构。

这些容器结构为你根据特定需求组织和操作数据提供了灵活性。通过选择合适的容器结构，你可以在 Python 程序中高效地存储和处理数据。

那么，让我们更仔细地了解每一种。

## 5.1 列表

> 用有趣且富有创意的方式解释关于 Python 列表我需要知道的一切，使用生动的例子。

当然！让我们开启一段进入 Python 列表世界的趣味冒险吧！想象你是一个巫师，拥有一个可以装下各种奇妙物品的魔法背包。在 Python 中，列表就像你的魔法背包，你可以随时方便地存放、添加、删除和取回物品！

1. **创建列表：** 要创建一个列表，可以把它想象成你的魔法背包。你可以把任何你想要的东西放进去，比如闪亮的宝石、强大的药水或附魔的卷轴。只需使用方括号 `[]` 并用逗号分隔物品即可。

2. **索引：** 你魔法背包里的每件物品都有一个特殊的编号，称为索引。它就像一个标签，帮助你快速找到东西。记住，巫师是从 0 开始计数的！所以，第一件物品在索引 0，第二件在索引 1，以此类推。你可以使用这些索引来访问列表中的物品。

3. **更新和添加物品：** 你的魔法背包是多功能的！你可以随时添加新物品或更改现有物品。想象一下，在冒险中发现了一件稀有物品，并用一件更强大的物品替换它。你可以使用索引来更新列表中的物品。

4. **切片：** 有时你想向其他巫师展示你的魔法物品收藏。切片允许你取出列表的一个子集并自豪地展示它。就像让他们一瞥你非凡的库存。

5. **长度和成员关系：** 你的魔法背包能做的更多！它可以使用 `len()` 函数告诉你有多少件物品。你也可以使用 `in` 关键字询问某个特定物品是否在你的列表中。就像检查某个特定的魔法神器是否在你手中。

6. **列表操作：** 你可以对列表执行魔法操作！想合并两个列表吗？只需使用 `+` 运算符将它们合并成一个强大的超级列表。你甚至可以乘以你的列表来创建其内容的多个副本。就像复制你的魔法物品来创造一支神器大军！

7. **列表方法：** 你的魔法背包附带了称为方法的便捷咒语。这些方法可以帮助你对物品排序、添加新物品、移除不需要的物品，甚至反转列表的顺序。它们就像特殊能力，让你的列表管理更容易。

所以，拿起你的魔法背包（即 Python 列表），开始用各种奇妙物品填满它吧！记住，你越有创意，就会越有趣！

> 好的。给我一个代码示例，说明上面列出的每一项。在每个代码块中包含注释来解释其目的。欢迎使用超级英雄与反派的主题。

当然！以下是使用超级英雄与反派主题说明上面列出每一项的代码示例。每个代码块都附有解释相应项目的注释，以及控制台输出。

```
### 创建列表
superheroes = []  # 从一个空列表开始
print("你的超级英雄魔法背包已准备好！")
print(f"超级英雄列表: {superheroes}")
```

你的超级英雄魔法背包已准备好！

超级英雄列表: []

```
### 填充列表
superheroes = ["蜘蛛侠", "钢铁侠", "美国队长"]
print("\n现在你的超级英雄魔法背包已装满！")
print(f"超级英雄列表: {superheroes}")
```

现在你的超级英雄魔法背包已装满！

超级英雄列表: ['蜘蛛侠', '钢铁侠', '美国队长']

```
### 索引
print("\n索引示例:")
print(f"第一个超级英雄是: {superheroes[0]}")
print(f"第二个超级英雄是: {superheroes[1]}")
print(f"最后一个超级英雄是: {superheroes[-1]}")
```

索引示例:

第一个超级英雄是: 蜘蛛侠

第二个超级英雄是: 钢铁侠

最后一个超级英雄是: 美国队长

```
### 更新和添加物品
print("\n更新和添加物品示例:")
superheroes[1] = "黑寡妇"  # 更新索引 1 处的物品
print("更新后的超级英雄列表:", superheroes)

superheroes.append("绿巨人")  # 在列表末尾添加新物品
print("扩展后的超级英雄列表:", superheroes)
```

更新和添加物品示例:

更新后的超级英雄列表: ['蜘蛛侠', '黑寡妇', '美国队长']

扩展后的超级英雄列表: ['蜘蛛侠', '黑寡妇', '美国队长', '绿巨人']

```
### 切片
print("\n切片示例:")
villains = ["绿魔", "洛基", "红骷髅", "灭霸", "毒液"]
print("反派列表: ", villains)
print("前三个反派是:", villains[:3])
print("最后两个反派是:", villains[-2:])
```

切片示例:

反派列表: ['绿魔', '洛基', '红骷髅', '灭霸', '毒液']

前三个反派是: ['绿魔', '洛基', '红骷髅']

最后两个反派是: ['灭霸', '毒液']

```
### 长度和成员关系
print("\n长度和成员关系示例:")
print("超级英雄数量:", len(superheroes))
print("反派数量:", len(villains))

hero = input("输入一个超级英雄名字来检查它是否在列表中: ")

if hero in superheroes:
    print(f"是的，{hero} 在你的魔法背包里！")
else:
    print(f"抱歉，{hero} 不在你的魔法背包里。")
```

长度和成员关系示例:

超级英雄数量: 4

反派数量: 5

输入一个超级英雄名字来检查它是否在列表中: 超人

抱歉，超人不在你的魔法背包里。

```
### 列表操作
print("\n列表操作示例:")
all_characters = superheroes + villains  # 合并两个列表
print("超级英雄宇宙中的所有角色:", all_characters)

duplicate_villains = villains * 2  # 创建列表的多个副本
print("重复的反派:", duplicate_villains)
```

列表操作示例:

超级英雄宇宙中的所有角色: ['蜘蛛侠', '黑寡妇', '美国队长', '绿巨人', '绿魔', '洛基', '红骷髅', '灭霸', '毒液']

重复的反派: ['绿魔', '洛基', '红骷髅', '灭霸', '毒液', '绿魔', '洛基', '红骷髅', '灭霸', '毒液']

```
### 列表方法
print("\n列表方法示例:")
print("原始超级英雄列表:", superheroes)
superheroes.sort()  # 按字母顺序排序列表
print("排序后的超级英雄列表:", superheroes)

superheroes.remove("美国队长")  # 从列表中移除特定物品
print("更新后的超级英雄列表:", superheroes)
superheroes.reverse()  # 反转列表顺序
print("反转后的超级英雄列表:", superheroes)
```

列表方法示例:

原始超级英雄列表: ['蜘蛛侠', '黑寡妇', '美国队长', '绿巨人']

排序后的超级英雄列表: ['黑寡妇', '美国队长', '绿巨人', '蜘蛛侠']

更新后的超级英雄列表: ['黑寡妇', '绿巨人', '蜘蛛侠']

反转后的超级英雄列表: ['蜘蛛侠', '绿巨人', '黑寡妇']

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/2s4bz4sy

> 有趣。现在演示如何在列表上使用循环和条件语句。这次，使用与食物相关的创意示例，利用 Python 的随机特性。

当然！这是一个如何将循环和条件语句与列表一起使用的示例，使用了一个有趣的、与食物相关的主题，并融入了 Python 的随机特性。该代码演示了遍历食物列表并为各种与食物相关的场景应用条件语句的不同方式。享受这些美味的示例吧！

```
import random
foods = ["披萨", "汉堡", "寿司", "墨西哥卷饼", "意面"]
### 遍历列表
print("=== 菜单 ===")
for food in foods:
    print(food)
```

=== 菜单 ===

披萨

汉堡

寿司

墨西哥卷饼

意面

### 带条件的循环

```python
print("\n=== Vegetarian Options ===")
for food in foods:
    if food != "burger":
        print(food)
```

```
=== Vegetarian Options ===
pizza
sushi
taco
pasta
```

```python
### Randomly selecting a food
print("\n=== Random Food ===")
random_food = random.choice(foods)
print("Enjoy your", random_food)
```

```
=== Random Food ===
Enjoy your sushi
```

```python
### Looping with a random twist
print("\n=== Food Roulette ===")
for i in range(3):
    random_food = random.choice(foods)
    if random_food == "sushi":
        print(f"Round {i+1}: It's your lucky day! You got sushi!")
    else:
        print(f"Round {i+1}: Better luck next time. You got {random_food}")
```

```
=== Food Roulette ===
Round 1: Better luck next time. You got taco
Round 2: It's your lucky day! You got sushi!
Round 3: Better luck next time. You got pasta
```

```python
### Random prices with list comprehensions
prices = [random.randint(2, 20) for _ in range(len(food))]
print("\n=== Price list ===")
for food, price in zip(foods, prices):
    print(f"{food}\t${price}")
```

```
=== Price list ===
pizza $7
burger   $15
sushi $5
taco  $10
pasta $14
```

### 嵌套列表与嵌套循环

```python
deals = [["sandwich", "crisps", "juice"], ["burger", "fries", "soda"], ["taco", "fruit", "beer"]]

print("\n=== Meal deals ===")
for deal in deals:
    print(f"\nItems in the {deal[0].upper()} meal deal:")
    for i, item in enumerate(deal):
        print(f"Item {i+1}: {item}")
```

```
=== Meal deals ===

Items in the SANDWICH meal deal:
Item 1: sandwich
Item 2: crisps
Item 3: juice

Items in the BURGER meal deal:
Item 1: burger
Item 2: fries
Item 3: soda

Items in the TACO meal deal:
Item 1: taco
Item 2: fruit
Item 3: beer
```

### 列表方法与操作

```python
beverages = ["soda", "juice", "beer"]

print("\n=== Beverages ===")
print("Original list of beverages:", beverages)
beverages.insert(1, "water")
print("Updated list of beverages:", beverages)
```

```python
all_together = foods + beverages
print("\n=== All together ===")
print("Combined list of foods and beverages:", all_together)
```

```
=== Beverages ===
Original list of beverages: ['soda', 'juice', 'beer']
Updated list of beverages: ['soda', 'water', 'juice', 'beer']

=== All together ===
Combined list of foods and beverages: ['pizza', 'burger', 'sushi', 'taco', 'pasta',
'soda', 'water', 'juice', 'beer']
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/mumh24r8

> 等一下。在上面的例子中，你使用了一些我不知道的巧妙技巧，比如：`random.choice()`、`zip()`、`enumerate()` 和 `insert()`。你能给我解释一下吗？

当然可以！让我们逐一了解代码示例中使用的这些巧妙技巧。

- **`random.choice()`**：
  - 这是 Python 标准库中 `random` 模块的一个函数。
  - 它允许你从给定的列表中随机选择一个元素。
