
在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/y55mdy6n

上述代码对一系列书名执行了多个字符串操作：

1. 它使用`find()`方法在每个书名中定位子字符串`Oz`的位置。
2. `startswith()`方法检查书名是否以子字符串`The`开头。
3. `endswith()`方法验证书名是否以子字符串`Book`结尾。
4. 通过切片书名的一部分，它使用`isalpha()`确定该部分是否由字母字符组成，或使用`isdigit()`确定是否由数字组成。
5. `strip()`方法从书名中移除双引号。

这些操作提供了对书名的洞察，例如查找特定子字符串、检查前缀和后缀、检查部分字符组成以及移除不必要的字符。所以，继续探索更多示例吧，尽情发现字符串及其所有神奇工具所构成的奇妙而充满活力的世界！

## 5.5 字典

> 用有趣和创造性的方式解释我在 Python 中需要知道的关于字典的一切，使用俏皮的例子。

当然！让我们踏上一段激动人心的旅程，进入 Python 字典的领域。想象你有一个超级英雄宇宙，每个英雄都拥有独特的能力、盟友和死敌。你想为这个超级宇宙创建一部百科全书，捕捉每个英雄的迷人细节。每个英雄都可以在这部百科全书中拥有自己的页面，一份独特的传记，充满了他们的特征和联系。这正是字典派上用场的地方！

1. **键值对：** 字典由键值对组成，就像密码及其对应的含义一样。每个英雄的身份作为键，而他们的细节，如能力、盟友和敌人，是与该键关联的值。这就像拥有一个强大的索引系统，将英雄与其自身属性连接起来。
2. **超快查找：** 字典擅长回答诸如“这个英雄的能力是什么？”之类的问题。它们可以根据英雄的身份执行闪电般的查找。这就像拥有一个超级数据库，可以快速检索特定英雄的细节。
3. **无重复项：** 字典确保每个英雄都是独一无二的。就像在超级宇宙中一样，没有两个英雄可以拥有相同的身份。如果你尝试添加一个具有现有身份的英雄，字典将只保留一个实例，从而保持每个英雄的独特性。
4. **动态且多功能：** 字典是动态且多功能的。你可以随时修改它们，更新他们的能力或盟友，添加新英雄或移除现有英雄。它们提供了一个灵活的结构来适应不断演变的超级英雄世界。
5. **交叉引用：** 字典允许你解开复杂的英雄-反派关系，并将英雄与其盟友联系起来。你可以根据英雄搜索反派，反之亦然，发现英雄宇宙中的史诗级战斗和竞争。字典还使你能够探索英雄之间错综复杂的关系网，创建一个相互关联的超级英雄社区。

记住，字典是你构建动态容器的门户，这些容器充满了独特的项目及其关联属性。它们使你能够以灵活和多功能的方式创建、操作和探索其内容。因此，我鼓励你解锁 Python 字典的秘密，并利用它们的力量来释放你的创造力！

> 很好。现在让我们看一些代码示例，看看字典的实际应用！让我们坚持超级英雄主题来说明你之前列出的项目。

当然！以下是一些代码示例，展示了字典在超级英雄领域中的强大功能：

```python
### 创建一个超级英雄字典
spiderman = {
    "powers": ["superhuman strength", "wall-crawling", "web-slinging"],
    "allies": ["Iron Man", "Captain America", "Black Widow"],
    "enemies": ["Green Goblin", "Venom", "Doc Octopus"]
}

### 键值对
print("\n=== 键值对 ===")
print("\n蜘蛛侠字典中的键:")
for key in spiderman.keys():
    print(f"\t{key}")

print("\n蜘蛛侠字典中的值:")
for value in spiderman.values():
    print(f"\t{value}")

print("\n蜘蛛侠字典中的键值对:")
for key, value in spiderman.items():
    print(f"{key} -> {value}")
```

```
=== 键值对 ===
蜘蛛侠字典中的键:
    powers
    allies
    enemies

蜘蛛侠字典中的值:
    ['superhuman strength', 'wall-crawling', 'web-slinging']
    ['Iron Man', 'Captain America', 'Black Widow']
    ['Green Goblin', 'Venom', 'Doc Octopus']

蜘蛛侠字典中的键值对:
powers -> ['superhuman strength', 'wall-crawling', 'web-slinging']
allies -> ['Iron Man', 'Captain America', 'Black Widow']
enemies -> ['Green Goblin', 'Venom', 'Doc Octopus']
```

```python
### 超快查找
print("\n=== 超快查找 ===")

### 属性通过键索引
print("蜘蛛侠的能力:", spiderman["powers"])
print("蜘蛛侠的盟友:", spiderman["allies"])
print("蜘蛛侠的敌人:", spiderman["enemies"])
```

```
=== 超快查找 ===
蜘蛛侠的能力: ['superhuman strength', 'wall-crawling', 'web-slinging']
蜘蛛侠的盟友: ['Iron Man', 'Captain America', 'Black Widow']
蜘蛛侠的敌人: ['Green Goblin', 'Venom', 'Doc Octopus']
```

```python
### 无重复项
print("\n=== 无重复项 ===")
print("蜘蛛侠的能力:\t", spiderman["powers"])

### 重复的键，覆盖
spiderman.update({"powers" : ["stamina", "fancy custome"]})
print("蜘蛛侠更新后的能力:", spiderman["powers"])
```

```
=== 无重复项 ===
蜘蛛侠的能力:  ['superhuman strength', 'wall-crawling', 'web-slinging']
蜘蛛侠更新后的能力: ['stamina', 'fancy custome']
```

### 动态与多功能

```python
print("\n=== Dynamic and Versatile ===")
print("Spider-Man's enemies:\t", spiderman["enemies"])

spiderman["enemies"].remove("Green Goblin")
spiderman["enemies"].append("Carnage")
print("Spider-Man's updated enemies:", spiderman["enemies"])
```

```
=== Dynamic and Versatile ===
Spider-Man's enemies:    ['Green Goblin', 'Venom', 'Doc Octopus']
Spider-Man's updated enemies: ['Venom', 'Doc Octopus', 'Carnage']
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/epvbefcm

> 那么，如何构建一个超级英雄百科全书呢？我能用字典的字典来实现吗？某种嵌套字典？请用代码示例说明。

当然可以！你可以使用嵌套字典结构来创建超级英雄百科全书。每个超级英雄可以作为外层字典的键，其对应的值是一个内层字典，用于存储该超级英雄的详细信息。以下是一个示例代码片段及其相应的执行输出：

```python
### 创建超级英雄百科全书
superheroes = {
    "Wonder Woman": {
        "powers": ["Superhuman strength", "Lasso of Truth", "Flight"],
        "allies": ["Superman", "Batman"],
        "enemies": ["Cheetah", "Ares"],
        "debut": 1941
    },
    "Black Widow": {
        "powers": ["Master spy", "Hand-to-hand combat", "Espionage"],
        "allies": ["Captain America", "Hawkeye"],
        "enemies": ["Taskmaster", "Red Guardian"],
        "debut": 1964
    },
    "Captain Marvel": {
        "powers": ["Superhuman strength", "Energy projection", "Flight"],
        "allies": ["Iron Man", "Thor"],
        "enemies": ["Thanos", "Yon-Rogg"],
        "debut": 1968
    },
    "Storm": {
        "powers": ["Weather manipulation", "Flight", "Energy absorption"],
        "allies": ["Wolverine", "Cyclops"],
        "enemies": ["Magneto", "Apocalypse"],
        "debut": 1975
    },
    "Superman": {
        "powers": ["Superhuman strength", "Flight", "Heat vision"],
        "allies": ["Batman", "Wonder Woman"],
        "enemies": ["Lex Luthor", "Doomsday"],
        "debut": 1938
    },
    "Spider-Man": {
        "powers": ["Wall-crawling", "Spider-sense", "Web-slinging"],
        "allies": ["Iron Man", "Captain America"],
        "enemies": ["Green Goblin", "Venom", "Doc Octopus"],
        "debut": 1962
    },
    "Hulk": {
        "powers": ["Superhuman strength", "Invulnerability", "Regeneration"],
        "allies": ["Thor", "Black Widow"],
        "enemies": ["Abomination", "Red Hulk"],
        "debut": 1962
    },
    "Batman": {
        "powers": ["Intelligence", "Riches", "Martial arts"],
        "allies": ["Superman", "Wonder Woman"],
        "enemies": ["Joker", "Bane"],
        "debut": 1939
    },
    "Wolverine": {
        "powers": ["regeneration", "adamantium claws", "heightened senses"],
        "allies": ["Professor X", "Cyclops", "Storm"],
        "enemies": ["Sabretooth", "Magneto", "Mystique"],
        "debut": 1974
    }
}
print(superheroes.keys())
```

```
dict_keys(['Wonder Woman', 'Black Widow', 'Captain Marvel', 'Storm', 'Superman',
          'Spider-Man', 'Hulk', 'Batman', 'Wolverine'])
```

```python
### 根据百科全书中给定的名字打印超级英雄的详细信息
name = input("\nEnter a name to search for in the superhero encyclopedia:  ")
name = name.title() # 将名字中每个单词的首字母大写

if name in superheroes:
    superhero = superheroes[name]
    print("-------------------")
    print(f"{name:^20}")
    print("-------------------")
    print(f"Powers: {', '.join(superhero['powers'])}")
    print(f"Allies: {', '.join(superhero['allies'])}")
    print(f"Enemies: {', '.join(superhero['enemies'])}")
    print(f"Debut Year: {superhero['debut']}")
else:
    print("Sorry, superhero not found in the encyclopedia.")
```

```
Enter a name to search for in the superhero encyclopedia:  Thor
Sorry, superhero not found in the encyclopedia.

Enter a name to search for in the superhero encyclopedia:  black widow
-------------------
      Black Widow      
-------------------
Powers: Master spy, Hand-to-hand combat, Espionage
Allies: Captain America, Hawkeye
Enemies: Taskmaster, Red Guardian
Debut Year: 1964
```

```python
### 添加新的超级英雄
superheroes["Captain America"] = {
    "powers": ["Superhuman strength", "Shield throwing", "Leadership"],
    "allies": ["Iron Man", "Thor"],
    "enemies": ["Red Skull", "Winter Soldier"],
    "debut": 1941
}
### 移除一个超级英雄
del superheroes["Hulk"]
### 更新超级英雄的详细信息
superheroes["Wolverine"]["allies"].append("Jean Grey")
superheroes["Spider-Man"]["enemies"].remove("Doc Octopus")
```

```python
### 打印更新后的超级英雄百科全书
value = input("\nWhich attribute (powers/allies/enemies/debut) would you like to see? ")
value = value.lower() # 将属性转换为小写
print("----------------------------------------")
print(f"{'Superhero Encyclopedia':^50}")
print("----------------------------------------")

for key in superheroes.keys():
    if value in superheroes[key]:
        print(f"{key:^20} -> {superheroes[key][value]}")
    else:
        print(f"Sorry, no {value} found for superhero {key}")
```
