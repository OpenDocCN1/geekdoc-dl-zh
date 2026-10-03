
#### 4. 大逃杀

结合循环和条件结构可以让你编写更复杂的逻辑，例如超级英雄大逃杀。在大逃杀程序中，用户从钢铁侠、美国队长或黑寡妇中输入两个英雄。程序为每个英雄分配 1 到 100 之间的随机战斗力，并模拟一场战斗，英雄们轮流攻击对方，每次攻击使对方的战斗力减少最多 10 点。战斗持续进行，直到一个英雄的战斗力达到或低于 0。程序允许用户在想要继续时重复战斗：

```python
import random

heroes = "iron-man/captain america/black widow"
while True:
    hero1 = input("\nEnter the name of the first hero (or 'exit' to quit): ")
    if hero1 == "exit":
        break

    hero2 = input("Enter the name of the second hero (or 'exit' to quit): ")
    if hero2 == "exit":
        break

    if hero1.lower() not in heroes or hero2.lower() not in heroes:
        print('Invalid hero names. Only "Iron-man", "Captain America" or "Black Widow" are allowed. Please try again.')
        continue

    power1 = random.randint(1, 100)
    power2 = random.randint(1, 100)

    print(f"\nLet the battle begin between {hero1} (power level: {power1}) and {hero2} (power level: {power2})!")

    while power1 > 0 and power2 > 0:
        hit1 = random.randint(1, 10)
        hit2 = random.randint(1, 10)
        power1 -= hit2
        power2 -= hit1

        print(f"\n{hero1} hits {hero2} with power {hit1}! {hero2}'s power level: {power2}")
        print(f"{hero2} counters and hits {hero1} with power {hit2}! {hero1}'s power level: {power1}")

    if power1 <= 0 and power2 <= 0:
        print("\nIt's a draw! Both heroes are knocked out.")
    elif power1 <= 0:
        print(f"\n{hero2} is the winner!")
    elif power2 <= 0:
        print(f"\n{hero1} is the winner!")

print("\nThank you for playing Superhero Battle Royale. See you next time!")
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/2p8z9yap

观察此代码中，嵌套循环用于控制战斗的进程和战斗之间的重复。外层循环允许用户继续或退出程序，而内层循环模拟战斗本身，英雄们轮流攻击并减少对方的战斗力。嵌套条件语句用于验证用户输入、确定战斗的胜者/败者以及控制程序的终止。它们确保当用户输入 `"exit"` 时程序结束，并确定判断战斗结果的逻辑。以下是此程序的输出示例：

```
Enter the name of the first hero (or 'exit' to quit): Black Widow
Enter the name of the second hero (or 'exit' to quit): Captain America

Let the battle begin between Black Widow (power level: 95) and Captain America (power level: 72)!

Black Widow hits Captain America with power 9! Captain America's power level: 63
Captain America counters and hits Black Widow with power 8! Black Widow's power level: 87

Black Widow hits Captain America with power 5! Captain America's power level: 58
Captain America counters and hits Black Widow with power 8! Black Widow's power level: 79

Black Widow hits Captain America with power 8! Captain America's power level: 50
Captain America counters and hits Black Widow with power 7! Black Widow's power level: 72

Black Widow hits Captain America with power 10! Captain America's power level: 40
Captain America counters and hits Black Widow with power 7! Black Widow's power level: 65

Black Widow hits Captain America with power 6! Captain America's power level: 34
Captain America counters and hits Black Widow with power 5! Black Widow's power level: 60

Black Widow hits Captain America with power 4! Captain America's power level: 30
Captain America counters and hits Black Widow with power 5! Black Widow's power level: 55

Black Widow hits Captain America with power 3! Captain America's power level: 27
Captain America counters and hits Black Widow with power 9! Black Widow's power level: 46

Black Widow hits Captain America with power 9! Captain America's power level: 18
Captain America counters and hits Black Widow with power 3! Black Widow's power level: 43

Black Widow hits Captain America with power 8! Captain America's power level: 10
Captain America counters and hits Black Widow with power 5! Black Widow's power level: 38

Black Widow hits Captain America with power 7! Captain America's power level: 3
Captain America counters and hits Black Widow with power 10! Black Widow's power level: 28

Black Widow hits Captain America with power 3! Captain America's power level: 0
Captain America counters and hits Black Widow with power 10! Black Widow's power level: 18

Black Widow is the winner!

Enter the name of the first hero (or 'exit' to quit): exit
Thank you for playing Superhero Battle Royale. See you next time!
```

### 4.6 动手实践时间！

> 建议一些有趣且引人入胜的编码练习，用于练习 `if/else`、`if/elif/else` 和 `match/case` 语句，以及三元运算符，包括问题描述和预期输出示例。⁷²

1. **表情符号翻译器：** 编写一个程序，将给定的字符表情符号翻译成其对应的含义。使用 `match/case` 语句来确定含义。

   示例：

   ```
   输入: ":)"
   输出: "微笑"
   ```

2. **成绩计算器：** 创建一个程序，根据给定的数值成绩计算并显示字母等级。使用 `if/elif/else` 语句分配适当的字母等级。

   示例：

   ```
   输入: 85
   输出: B
   ```

3. **披萨订单：** 编写一个程序，获取用户输入的披萨尺寸和配料，并计算总成本。使用 `if/elif/else` 语句和 `in` 运算符根据尺寸和配料确定成本。

   示例：

   ```
   输入: 尺寸 - 中号, 配料 - 意大利辣香肠, 蘑菇
   输出: 总成本: $12.50
   ```

4. **石头、剪刀、布游戏：** 实现一个简单的基于文本的石头、剪刀、布游戏。使用 `match/case` 语句根据玩家的选择确定获胜者。

   示例：

   ```
   输入: 玩家 1 - 石头, 玩家 2 - 剪刀
   输出: 玩家 1 获胜！
   ```

5. **天气着装顾问：** 创建一个程序，根据天气状况建议用户穿什么衣服。使用 `match/case` 语句提供适当的着装建议。

   示例：

   ```
   输入：天气 - 晴，温度 - 28°C
   输出：今天晴朗！穿T恤和短裤吧。
   ```

6. **年龄段音乐推荐器**：编写一个程序，根据年龄将人分类到不同的年龄段，并推荐相应的音乐乐队。使用 `if/elif/else` 语句来划分年龄段。

   示例：

   ```
   输入：年龄 - 45
   输出：收听以下乐队的音乐：Nirvana, R.E.M
   ```

7. **年龄比较**：创建一个程序，比较三个年龄以确定谁最年长、谁最年幼。使用 `if/elif/else` 语句进行比较。

   示例：

   ```
   输入：年龄 - 10, 5, 8
   输出：最年长：10，最年幼：5
   ```

这些练习提供了实际场景，可以在其中应用 `if/else`、`if/elif/else`、`match/case` 语句以及三元运算符。它们有助于加深对编程中条件语句和决策过程的理解。

> 提供一些有趣且引人入胜的编码练习，用于练习 `for` 和 `while` 循环，包括问题描述和预期输出示例。⁷³

1. **倒计时器**：创建一个程序，接受一个输入数字，并从该数字倒数到一，每个数字打印在新行上，每个数字之间暂停一秒。

   示例：

   ```
   输入：5
   输出：
   5（等待一秒...）
   4（等待一秒...）
   3（等待一秒...）
   2（等待一秒...）
   1（等待一秒...）
   完成！
   ```

2. **重复表**：创建一个程序，为给定数字生成重复表。程序应显示从1到10的表格。

   示例：

   ```
   输入：7
   输出：
   7 x 1 = 7
   7 x 2 = 77
   7 x 3 = 777
   ...
   7 x 10 = 7777777777
   ```

3. **阶乘计算器**：编写一个程序，使用 `while` 循环计算给定数字的阶乘。一个数字的阶乘是所有小于或等于该数字的正整数的乘积。程序应显示整个乘法序列。

   示例：

   ```
   输入：5
   输出：5! = 5 x 4 x 3 x 2 x 1 = 120
   ```

4. **猜数字游戏**：创建一个程序，生成一个1到100之间的随机数。用户应猜测该数字，程序应提供反馈（更高或更低），直到猜中正确数字。使用嵌套的 `while/if` 语句，并显示一条消息，包含所用的尝试次数。

   示例：

   ```
   输出：
   猜一个1到100之间的数字：50
   太高了！
   猜一个1到100之间的数字：25
   太低了！
   猜一个1到100之间的数字：40
   恭喜！你在3次尝试中猜中了数字。
   ```

5. **数字之和**：编写一个程序，使用 `while` 循环计算给定数字的各位数字之和。

   示例：

   ```
   输入：1234
   输出：10（因为 1 + 2 + 3 + 4 = 10）
   ```

6. **石头、剪刀、布 vs 电脑（三局两胜）**：实现一个基于文本的三局两胜制石头、剪刀、布游戏（更准确地说，是先赢两局者胜，因为平局可以无限次）。在循环中使用嵌套的 `match/case` 语句和 `break` 子句，根据玩家在整体运行中的选择来决定获胜者。

   示例：

   ```
   输出：
   请做出选择：石头。
   电脑出：剪刀
   结果：玩家1获胜！

   请做出选择：剪刀。
   电脑出：剪刀
   结果：平局！

   请做出选择：布。
   电脑出：石头
   结果：玩家1获胜！

   获胜者：玩家1是最终赢家！
   ```

7. **猜测用户年龄**：创建一个程序，通过询问一系列是/否问题来猜测用户的年龄。程序应通过每个问题缩小可能的年龄范围，直到达到正确的年龄。程序应根据用户对问题的回答做出有根据的猜测。

   示例：

   ```
   输出：
   你是否大于50岁（是/否）：否
   你是否大于25岁（是/否）：是
   你是否大于37岁（是/否）：否
   你是否大于31岁（是/否）：是
   你是否大于34岁（是/否）：否
   你是否大于32岁（是/否）：是
   你是否大于33岁（是/否）：是

   我知道了！你34岁！
   ```

> 提供一些有趣且引人入胜的编码练习，用于练习嵌套循环结构，包括问题描述和预期输出示例。⁷⁴

1. **质数**：编写一个程序，使用嵌套的 `while/for` 循环生成给定限制内的质数。质数是只能被1和自身整除的数字。

   示例：

   ```
   输入：20
   输出：2, 3, 5, 7, 11, 13, 17, 19
   ```

2. **图案打印**：创建一个程序，使用嵌套循环打印各种图案。例如，你可以打印三角形、正方形甚至菱形图案。使用嵌套循环来控制行数和列数。

   示例：

   ```
   输出：
   三角形图案：
   *
   * *
   * * *
   * * * *
   * * * * *

   正方形图案：
   * * * * *
   * * * * *
   * * * * *
   * * * * *
   * * * * *

   菱形图案：
       *
      * *
     * * * *
    * * * * *
   * * * * * *
    * * * * *
     * * * *
      * *
       *
   ```

3. **乘法表矩阵**：编写一个程序，生成从1到10的乘法表矩阵。使用嵌套循环遍历行和列并计算乘积。

   示例：

   ```
   输出：
   乘法表矩阵：
   1  2  3  4  5  6  7  8  9  10
   2  4  6  8  10 12 14 16 18 20
   3  6  9  12 15 18 21 24 27 30
   ...
   10 20 30 40 50 60 70 80 90 100
   ```

4. **成绩计算器**：创建一个程序，计算一个班级的平均成绩。提示用户输入学生人数和科目数量。使用嵌套循环输入和计算成绩，然后显示平均成绩。

   示例：

   ```
   输出：
   输入学生人数：3
   输入科目数量：4

   输入学生1的成绩：
   科目1：85
   科目2：90
   科目3：80
   科目4：95

   输入学生2的成绩：
   科目1：75
   科目2：70
   科目3：85
   科目4：80

   输入学生3的成绩：
   科目1：95
   科目2：90
   科目3：92
   科目4：88

   平均成绩：85.83
   ```

5. **字母竞赛**：创建一个程序，模拟两个用户定义的字母在连续5步中的竞赛。每个参赛者在每一步可以向右移动最多5个随机步数。程序应显示每一步后字母的位置，并在最后一步结束时使用三元运算符确定获胜者。你可以使用嵌套循环分别控制竞赛步数和参赛者步数。

   示例：

   ```
   输入：A, Z
   输出：
   [第1步]
   ..A
   ....Z

   [第2步]
   ......A
   .....Z

   [第3步]
   .........A
   ..........Z

   [第4步]
   ...........A
   ............Z

   [第5步]
   ..............A
   ...............Z

   平局！
   ```

6. **FizzBuzz游戏**：编写一个程序，打印从1到100的数字。对于3的倍数，打印"Fizz"代替数字。对于5的倍数，打印"Buzz"。对于同时是3和5的倍数的数字，打印"FizzBuzz"。使用嵌套的 `for/if/else` 结构来检查条件。

   示例：

   ```
   输出：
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

> 提出编写一个基于控制台的计算器程序的问题，该程序接受两个数字和一个从菜单（用边框装饰）中选择的操作，计算并显示结果，并询问用户是否要继续。包括预期输出的示例。⁷⁵

### 基于控制台的科学计算器：

编写一个基于控制台的计算器程序，允许用户执行算术运算。计算器应提供一个菜单，包含以下操作选项：
