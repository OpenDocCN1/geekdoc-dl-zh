
另一个常见的情况是确定输入是否是有效的美国货币。

```
// 验证输入是否是美国货币
private currencyRegex = /^\$?(([1-9]\d{0,2}(,\d{3})*)|0)?(\.\d{2})?$/;
```

这个乍一看看起来不错。我尝试了一小部分字符串列表，我想像人们可能会在网页上输入的货币。让我们看看那个正则表达式的效果。

### 有效的货币

`$1`

`.22`

`$.25`

`0.79`

`1.49`

`$0.00`

`$0.43`

`$1,230,847,369.99`

### 无效的货币

`Mike`

`1.575`

`1.57$`

`2.25%`

`1 美元`

看起来对我来说相当不错。我会认为这是一个通过。

ChatGPT 给了我一个相似的正则表达式。

给我一个正则表达式，用来验证输入是否是美国货币

```
^\$[1-9]\d{0,2}(,\d{3})*(\.\d{2})?$
```

不幸的是，它没有通过所有测试值，除了第一个和最后一个有效值。我让它再试一次，允许一个可选的美元符号。它给我的正则表达式只能验证一种额外的测试值（`1.49`），但在剩下的上面仍然失败了。

再给它一次机会，我决定采取一种不同的方法。这是我整个对话及其回复。

给出一个可能的写法列表，写一个可以匹配所有这些的正则表达式：`$1` `.22` `$.25` `0.79` `1.49` `$0.00` `$0.43` `$1,230,847,369.99`

这里是一个可以匹配所有给出的美国货币值示例的正则表达式：

```
^(?:\$\s?)?(?:\d{1,3}(?:,\d{3})*|\d+)(?:\.\d{2})?$
```

让我们分解这个正则表达式：

`^` - 起始位置

`(?:\$\s?)?` - 可选择地匹配一个美元符号后面跟着一个可选的空白字符

`(?:\d{1,3}(?:,\d{3})*|\d+)` - 匹配 1-3 位数字序列，可选择地跟着逗号分隔的三位数字组，或一个或多个数字的单个序列。

`(?:\.\d{2})?` - 可选择地匹配一个小数点后面跟着精确两位数字

`$` - 行结束

此正则表达式匹配给定示例的美元金额，包括带有或不带有美元符号、小数点和逗号的金额。

请注意，此正则表达式不匹配负金额。此外，如果您有具有不寻常格式的货币值，例如负金额或小数点后超过两位的金额，则可能需要相应修改正则表达式。

你认为它表现如何？

它获取了所有内容，除了`$0.25`的值。还不错，但这表明 ChatGPT 并非万无一失。但是，我很欣赏给它示例并让它完成其余工作的力量。

### 美国社会安全号码

那么社会安全号码呢？在美国，这些都很简单，所以我对此并没有期望太高。

```
// 验证输入是否为有效的社会安全号码
private ssnRegex = /^\d{3}-?\d{2}-?\d{4}$/;
```

#### 有效的社会安全号码

`999–99–9999`

`012–34–5678`

`978–76–5432`

#### 无效的社会安全号码

`978 76 5432`

`97–876–5432`

`5432–76–978`

`xxx-yy-zzzz`

正如我所说，非常直接。ChatGPT 在回复中做得更多。

编写一个正则表达式，用于验证输入是否为有效的社会安全号码。

```
^(?!000)(?!666)[0-8]\d{2}[- ]?(?!00)\d{2}[- ]?(?!0000)\d{4}$
```

此正则表达式确保特定的社会安全号码被明确禁止。ChatGPT 还提供了这个警告，我觉得既有用又有趣。

请注意，此正则表达式仅检查 SSN 的格式，而不检查它是否是分配给特定人员的实际有效 SSN。值得注意的是，一些在 2011 年 6 月 25 日之前分配的 SSN 可能无效，因为社会安全管理局在该日期实施了新的随机化政策。

我不知道关于社会安全号码的这些琐事。

### 有效的信用卡号

我预计这个可能会更具挑战性。验证信用卡号是 Web 应用程序的常见任务。然而，仅依赖正则表达式（regex）来验证信用卡号可能是危险的。虽然正则表达式是用于模式匹配的强大工具，但它可能无法捕捉与信用卡号相关的所有潜在错误或安全风险。

这是因为信用卡号具有多个规则和限制的复杂结构，正则表达式模式可能并不总是考虑到所有这些规则。信用卡号不仅仅是一组分组的数字模式，尽管乍一看可能是这样。我不认为正则表达式可以计算校验和（也称为[卢恩算法](https://www.creditcardvalidator.org/developer)），所以我认为我们可能只能“接近”。

```
// 验证信用卡号码
private creditCardRegex = /^((4\d{3})|(5[1-5]\d{2})|(6011))(-?\d{4}){3}$/;
```

那个正则表达式可能适用于首次客户端验证，但远非完美。

#### 有效的信用卡号

`4321567843215678`

`6011222233334444`

`4444333322221111`

`5432123456789999`

#### 无效的信用卡号

`4321 5678 4321 5678`

`6011 2222 3333 4444`

`4444 3333 2222 1111`

`5432 1234 5678 9999`

`378282246310005`（有效的 Amex）

最后一个是假阴性。显然，正则表达式无法匹配美国运通卡号。

我最后的想法是 Copilot 是否知道 Lunh 算法是什么。我上面链接的开发者页面上有 JavaScript 代码。

当我输入我的评论时，我得到了这个回复，这不是我预期的：

```
// 使用 Lunh 算法验证信用卡号
private creditCardLuhnRegex = /^(?:4[0-9]{12}(?:[0-9]{3})?|5[1-5][0-9]{14}|3[47][0-9]{13}|3(?:0[0-5]|[68][0-9])[0-9]{11}|6(?:011|5[0-9][0-9])[0-9]{12}|(?:2131|1800|35\d{3})\d{11})$/;
```

它实际上似乎没有实现该算法，但它确实匹配了第一个正则表达式错过的美国运通卡号。

在离开这一部分之前，我想知道对我的评论稍作修改是否会起作用。

```
// 使用 Lunh 算法验证信用卡号的函数
private validateCreditCardNumber(cardNumber: string): boolean {
    let sum = 0;
    let shouldDouble = false;
    for (let i = cardNumber.length - 1; i >= 0; i—) {
        let digit = parseInt(cardNumber.charAt(i), 10);
        if (shouldDouble) {
            if ((digit *= 2) > 9) digit -= 9;
        }
        sum += digit;
        shouldDouble = !shouldDouble;
    }
    return sum % 10 === 0;
} // 结束 validateCreditCardNumber
```

我没有运行它来测试，但这更接近我预期的结果。随时尝试一下。

我怀疑 ChatGPT 在这方面会更好，所以我给了它一个类似的提示，看看它会得出什么。

实现一个使用 Lunh 算法验证信用卡号的函数

当然，这里有一个使用 Luhn 算法验证信用卡号的 Python 函数：

```
def validate_credit_card_number(card_number):
    # 反转信用卡号并将每个数字转换为整数
    digits = [int(x) for x in str(card_number)][::-1]

    # 将每第二个数字的值加倍
    doubled_digits = []
    for i, digit in enumerate(digits):
        if i % 2 == 1:
            doubled_digits.append(digit * 2)
        else:
            doubled_digits.append(digit)

    # 将加倍值的数字和未加倍的数字相加
    total = 0
    for digit in doubled_digits:
        if digit > 9:
            total += digit - 9
        else:
            total += digit

    # 如果总和是 10 的倍数，则信用卡号有效
    return total % 10 == 0
```

它有效吗？我不太清楚。老实说，我没有测试过。我不会说 Python，但它让我一窥 ChatGPT（和可能是 Copilot）了解的一些语言。我从 Copilot 得到的 JavaScript 代码与网站上的 JavaScript 代码看起来不同。

如果你决定测试任一版本，请告诉我它是否有效。

### HTML 标签

Copilot 能识别合法的 HTML 标签吗？

```
// 识别输入文本中的所有 HTML 标签
private htmlTagRegex = /<[^>]*>/g;
```

我不会在这里展示匹配结果，但这个似乎有效。我唯一的抱怨是它也看到了闭合标签。

ChatGPT 认为我仍然想要 Python，基于我上次与它的对话。这是另一个提醒，你的对话有 ChatGPT 会记住的上下文。

编写一个正则表达式来识别输入文本中的所有 HTML 标签。

```
import re
模式 = r'<\/?[a-zA-Z]+\b(?:\s*[a-zA-Z]+=(?:"[^"]*"|\'[^\']*\'))*\s*\/?>'
tags = re.findall(pattern, input_text)
```

回到给我原始正则表达式，不要包裹在 Python 中

```
<\/?[a-zA-Z]+\b(?:\s*[a-zA-Z]+=(?:"[^"]*"|\'[^\']*\'))*\s*\/?>
```

它们似乎是相同的正则表达式，只是前者包含了 Python 语法。

### 检测重复单词

在一段文本中检测重复单词有多难？

```
// 在输入文本中查找重复的单词
private repeatedWordRegex = /\b(\w+)\b\s+\b\1\b/g;
```

我本以为这个会比实际复杂，但反思之后，这正是正则表达式擅长的事情。ChatGPT 给出的模式几乎完全相同，只是似乎考虑了被标点符号分隔的重复单词。

```
\b(\w+)\b(?=.*\b\1\b)
```

请注意，这个正则表达式不会匹配被非单词字符分隔的重复单词（例如，“hello, hello”不会匹配）。如果你想匹配无论分隔它们的字符是什么的重复单词，你可以在正则表达式中用空格字符`\s`替换单词边界`\b`。

#### 检测到重复单词

迈克曾在此处留下痕迹

敏捷的棕色狐狸跳过了懒狗

空格，最终的边界

#### 未检测到重复单词

迈克曾在此处

迈克曾在此处留下痕迹

空格，最终的边界

敏捷的棕色狐狸跳过了懒狗

你可能注意到正则表达式是区分大小写的。添加一个 `i` 应该可以解决这个问题。

### 有效的 JavaScript 标识符

在我看到它写的内容后，这个我才明白，但这不是我期望的（老实说，我不确定我期望什么）。

```
// 识别输入文本中的所有有效 JavaScript 关键字
private jsKeywordRegex = /\b(break|case|catch|continue|debugger|default|delete|do|else|finally|for|function|if|in|instanceof|new|return|switch|this|throw|try|typeof|var|void|while|with|class|const|enum|export|extends|import|super|implements|interface|let|package|private|protected|public|static|yield|abstract|boolean|byte|char|double|final|float|goto|int|long|native|short|synchronized|throws|transient|volatile)\b/g;
```

ChatGPT 给出的实际上是几乎相同的正则表达式。

```
\b(?:await|break|case|catch|class|const|continue|debugger|default|delete|do|else|enum|export|extends|false|finally|for|function|if|implements|import|in|instanceof|interface|let|new|null|package|private|protected|public|return|super|switch|this|throw|true|try|typeof|var|void|while|with|yield)\b
```

更仔细地查看这两个模式，我并不确信它们两者都是 100%正确的。

### 结论

在一些早期的失败之后，我认为可以肯定地说，ChatGPT 和 Copilot 都可以帮助处理正则表达式。然而，正如你所看到的，它们都远非完美。

就像任何由 AI（甚至其他开发人员）为你编写的代码一样，你不能简单地不加怀疑地接受所给出的代码。理解代码的功能是很重要的。

正如我之前所写的，我会在合适的情况下继续使用它们。不过，我不会盲目地使用由人工智能为我写的一切。

# 数据生成

![带有骰子、卡片和筹码的赌桌](img/pair-prog-image020.jpg)

图片由[Pixabay 的 Thorsten Frenzel](https://pixabay.com/users/thorstenf-7677369/?amp;utm_medium=referral&amp;utm_campaign=image&amp;utm_content=4178462)提供

## 永远不要缺少应用程序的样本数据

生成样本数据是应用程序开发的一个关键方面，因为它允许开发人员在受控环境中测试和完善他们的软件。在本章中，我们将探讨 Copilot 和 ChatGPT 在为应用程序生成样本数据方面的有效性。我们将从简单的示例开始，逐渐转向更复杂的想法，分享沿途的成功和失败。通过本章的结束，您将更好地了解这些工具的能力和局限性，以及如何利用它们来改进您的应用程序开发过程。

与以往一样，我将展示我的简单评论，然后是 AI 建议的内容，必要时附有评论。

## Lorem Ipsum 文本

首先，让我们看看 Copilot 为一般请求“lorem ipsum”文本提供了什么建议。

```
// 生成一段 lorem ipsum 文本
const text = require('lorem-ipsum').loremIpsum({count: 1, units: 'paragraphs'});
```

这根本不是我期望的。我希望它可以简单地为我构建一些。老实说，我从来没有听说过[lorem-ipsum npm 包](https://www.npmjs.com/package/lorem-ipsum/v/1.0.5)，所以我决定去找它。我安装了这个包并运行了我的代码，输出如下：

`Aliquip qui est officia tempor elit aliquip。Lorem culpa ea exercitation aliqua aliquip et aute。Eiusmod ad sunt labore proident id reprehenderit ullamco dolore laborum excepteur ad eiusmod laboris。Et duis consectetur culpa nulla velit adipisicing minim velit dolore deserunt commodo id occaecat。Mollit aliquip consectetur aliquip duis eu incididunt ut amet deserunt qui。`

再次，这不是我期望的，但它做对了。当它给我可用的代码时，我几乎不能抱怨。

ChatGPT 完全按照我的期望做了，没有任何额外提示。它就是有效的。

`Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed auctor, purus non ornare congue, magna magna porta velit, eget malesuada velit velit vel mi. Sed velit velit, suscipit vel dolor eu, malesuada ornare elit. Sed dictum id elit vel dictum. Donec malesuada risus vitae ipsum placerat, eget aliquam velit ullamcorper. Sed in eros vel velit blandit elementum. Sed nec tempor tellus. Sed non eros euismod, feugiat eros ut, gravida dolor. Nam auctor malesuada est, euismod euismod erat tempor id.`

## 美国学校列表

对于下一个实验，我想要一个可以在美国找到的学校列表。这个实验采用了与上面相同的模式，但结果不同。

```
// 美国的学校列表
const schools = require('us-schools').schools;
console.log(schools);
```

不幸的是，没有这样的 npm 包存在，至少我找不到。我开始对这个过程的信心比开始时更少。

另一方面，ChatGPT 再次成功。

给我一个美国学校的列表作为 JavaScript 数组

```
const schools = [
    { name: "哈佛大学", state: "马萨诸塞" },
    { name: "斯坦福大学", state: "加利福尼亚" },
    { name: "普林斯顿大学", state: "新泽西" },
    { name: "耶鲁大学", state: "康涅狄格" },
    { name: "哥伦比亚大学", state: "纽约" },
    { name: "布朗大学", state: "罗德岛" },
    { name: "宾夕法尼亚大学", state: "宾夕法尼亚" },
];
```
