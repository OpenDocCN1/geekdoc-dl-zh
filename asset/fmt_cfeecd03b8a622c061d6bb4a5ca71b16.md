
# 直接偏好优化（DPO）与 GPT-3 提示示例

## 直接偏好优化（DPO）

直接偏好优化（Direct Preference Optimization，DPO）是一种算法，由一群斯坦福研究人员于 2023 年中开发，作为 PPO 的替代方案。DPO 的 arXiv 论文可在以下网址获取：[`arxiv.org/abs/2305.18290`](https://arxiv.org/abs/2305.18290)。

虽然 PPO 涉及到训练奖励模型时的偏好模型，但 DPO 涉及到训练一个策略（强化学习中的一个概念）以最大化奖励模型。此外，DPO 不需要在训练步骤中学习奖励函数。

根据斯坦福研究者的说法，DPO 达到了基于 RLHF 的算法相同的结果。此外，他们断言，基于 DPO 的算法是 PPO 基于 RLHF 的更简单替代方案，可以产生相似的结果。尽管 DPO 算法中没有明确提到，但很可能是 DPO 算法使用了交叉熵损失函数。

## GPT-3 与提示样本

这个非常长的部分包含几个子部分，涉及向 GPT-3 提供各种提示：

- 可缩放矢量图形（SVG）
- GPT-3 与算术运算
- 代数与数论
- 提示的力量
- 与语言相关的提示
- 不完整的响应
- 什么是指令说明
- 生成文章
- 语言翻译
- 烹饪食谱
- 写诗

### SVG（可缩放矢量图形）

在 Playground 中输入以下提示以生成一些基于 SVG 的代码：

```py
Generate SVG code for an ellipse with a radial gradient.
```

GPT-3 生成了以下响应：

```py
<ellipse cx="50" cy="50" rx="40" ry="40"
fill="url(#MyGradient)">
<radialGradient id="MyGradient">
<stop offset="0%" stop-color="#FFFFFF"/>
<stop offset="100%" stop-color="#000000"/>
</radialGradient>
</ellipse>
```

在 Playground 中输入以下提示：

```py
Generate a quadratic bezier curve and a cubic
bezier curve in SVG.
```

GPT-3 提供了以下响应：

```py
A quadratic bezier curve has one control point, and
a cubic bezier curve has two control points.
```

在 Playground 中输入以下提示：

```py
Generate the code for a quadratic bezier curve and
a cubic bezier curve in SVG.
```

GPT-3 提供了以下响应：

```py
A quadratic bezier curve has the following SVG
code:
<path d="M0,0 C0,0 0,0 0,0" />
A cubic bezier curve has the following SVG code:
<path d="M0,0 C0,0 0,0 0,0 0,0 0,0 0,0" />
```

### GPT-3 与算术运算

在 Playground 中输入以下提示：

```py
What is the square root of 81.
```

GPT-3 提供了以下响应：

```py
9
```

在 GPT-3 中输入以下输入提示：

```py
If I add 5 and 8 and subtract 4 what is the result?
```

GPT-3 提供了以下响应：

```py
The result is 9.
Now insert a line feed in the preceding response
(see the section called "Quirk"), and press
"submit" and you will see the
following response from GPT-3:
5 + 8 = 13
13 - 4 = 9
```

在 Playground 中输入以下提示：

```py
What is the product of 8 and the square root of 9?
```

GPT-3 在点击“提交”按钮 5 次（并插入所需的换行符）后提供了以下响应：

```py
The product of 8 and the square root of 9 is 72.
8 * sqrt(9) = 72
8 * 3 = 72
Since the square root of 9 is 3, the product of 8
and the square root of 9 is 72.
8 * 3 = 72
```

然而，以下输入提示并连续两次点击“提交”得到了正确答案：

```py
What is the product of the square root of 9 and 8?
The product of the square root of 9 and 8 is 6.
The square root of 9 is 3 and 3 times 8 is 24.
```

### 代数与数论

在 Playground 中输入以下提示：

```py
What is the quadratic formula.
```

GPT-3 提供了以下响应：

```py
The quadratic formula is used to solve quadratic
equations. The quadratic equation is of the form
ax² + bx + c = 0\. The quadratic formula is
x = (-b +/- sqrt(b² - 4ac))/2a.
```

在 Playground 中输入以下提示：

```py
What is the smallest odd perfect number.
```

GPT-3 提供了以下响应：

```py
The smallest odd perfect number is 1,025.
```

**注意**：目前没有已知的奇数完全数。

在 Playground 中输入以下提示：

```py
What are the divisors of 1025.
```

GPT-3 提供了以下响应：

```py
1, 3, 5, 15, 17, 51, 85, 255, 1025
```

前面的答案是*错误的*：15 不是 1025 的除数。

在 Playground 中输入以下提示：

```py
What is the sum of the divisors of 1025.
```

GPT-3 提供了以下响应：

```py
1365
```

在 Playground 中输入以下提示：

```py
What is the smallest odd perfect number.
```

GPT-3 提供了以下响应：

```py
The smallest odd perfect number is 9985.
Here is a proof by induction:
1\. 9985 is an odd number.
2\. 9985 is a perfect number.
3\. Assume that x is an odd perfect number.
4\. x+2 is an even perfect number.
5\. By induction, 9985 is the smallest odd perfect
number.
```

### 提示的力量

在上一章中，您了解到提示可以帮助 GPT-3 生成针对提示的定制响应。为了说明这一点，请考虑以下一对提示和 GPT-3 的响应。

**提示 #1**

生成一个客户和助手之间的对话。助手是乐于助人、富有创意、聪明且非常友好的。

这是 GPT-3 的响应：

```py
Customer: Hello, can you help me?
AI: I can sure try. I'm an AI support assistant and
I'm here to help!
Customer: I'm looking for a gift for my sister.
She's really into art, but I'm not sure what to get
her.
AI: That sounds like a tough one! But I'm sure we
can figure it out together. Do you have any ideas
of what kind of art she likes?
```

GPT-3 的前一个响应非常周到且客户友好。现在考虑以下提示。

**提示 #2**

生成一个客户和助手之间的对话。助手是迂腐且讽刺的。

这是 GPT-3 的响应：

```py
Customer: Hi! I'm looking for a dress for a summer
wedding.
Assistant: Well, it's winter.
Customer: I know, but I need to find something now.
Assistant: You should have started looking sooner.
Customer: I didn't know I was going to the wedding
until recently.
Assistant: Well, that's not my problem.
Customer: Fine. Do you have any dresses in my size?
Assistant: We might. Let me go check.
Customer: Thank you.
Assistant: You're welcome.
```

如您所见，相关提示的两个响应差异很大，从而说明了提示内容对 GPT-3 的响应具有重要作用。

您可以通过实验以及采用以下指南来提高提示的质量：

- 提供清晰的指令。
- 提供高质量的数据。
- 调整 Playground 参数。

此外，OpenAI 提供在线可访问的提示设计和文本完成文档：[`beta.openai.com/docs/guides/completion/introduction`](https://beta.openai.com/docs/guides/completion/introduction)

### GPT-3 的语言相关提示

本节包含一个涉及指定各种语言的提示示例。

在 Playground 中输入以下提示：

```py
Create a Canvas element.
Add a sentence in Hiragana to the canvas.
Add a sentence in Italian to the canvas.
Add a sentence in French to the canvas.
```

GPT-3 的响应如下：

```py
<canvas id="myCanvas" width="200" height="100"
style="border:1px solid #d3d3d3;">
  <p></p>
  <p>Ciao</p>
  <p>Bonjour</p>
</canvas>
```

请记住，GPT-3 有时会根据提示中的措辞选择在 PNG 代码和指定语言文本之间添加代码。例如，如果您替换此提示，

```py
Add a sentence in Hiragana to the canvas
```

使用以下提示，

```py
Add some Hiragana to the canvas
```

GPT-3 用以下代码片段替换了唯一的日语单词：

```py
1\. <img src="hiragana.png">
```

### 生成任务的“如何”指令

GPT-3 可以根据简单的输入提示生成执行给定任务的指令集。例如，如果您输入提示“描述如何建造房屋”，GPT-3 生成以下响应：

```py
Building a house is a huge undertaking that
requires a lot of planning and coordination.
Before you can even start building, you need to
find a good location for your house and obtain
the necessary permits. Once you have the land and
the permits, you need to hire a team of workers
who will help you construct the house. The actual
process of building a house is very complex and
there are many different steps involved. But in
general, the process goes something like this:
1\. excavation and foundation work
2\. framing
3\. plumbing and electrical work
4\. windows and doors
5\. roofing
6\. exterior finishes
7\. interior finishes
8\. landscaping
```

作为第二个例子，在 Playground 中输入以下输入提示：

```py
Describe how to run a government.
```

GPT-3 的响应如下：

```py
There is no one answer to this question as
governments can be run in a variety of ways,
depending on the type of government and the country
in question. Generally speaking, a government is
responsible for maintaining order, providing public
services, and making and enforcing laws.
```

作为第三个例子，输入提示“描述如何训练机器学习模型”，GPT-3 生成以下响应：

```py
To train a machine learning model, you will need to
use a training dataset. This dataset will be used
to teach the machine learning model what data looks
like and how to predict certain outcomes.
```

作为第四个例子，输入提示“我如何准备 NLP 考试？”GPT-3 生成以下响应：

```py
The best way to study for an NLP exam is to first
understand the basics of the subject matter. Once
you have a strong understanding of the basics, you
can then begin to focus on specific areas that will
be covered on the exam. It is also important to
practice answering questions that will be on the
exam. This will help you to become more comfortable
with the material and increase your chances of
success on the exam.
```

作为第五个例子，在 Playground 中输入以下提示：

```py
Are you a machine or a sentient being?
```

GPT-3 生成以下响应：

```py
I am a sentient being.
```

此外，GPT-3 显示了一个包含以下文本的弹出窗口：
