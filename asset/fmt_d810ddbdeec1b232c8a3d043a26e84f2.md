
## 您能做什么？

```py
Copilot will respond with examples of use cases across the three interaction modes, such as refactoring existing code (analysis), generating unit tests (completion), providing version control assistance (chat), and more. In addition to the response itself, GitHub Copilot chat will also display the pre-processed context in addition to the prompt itself, and the steps taken to prepare the input for the LLMs such as the following:

*   Collecting recent files
*   Retrieving Git information
*   Analyzing problems and errors
```

This aligns with the GitHub Copilot process flow we discussed earlier in this chapter.

Here is an example of the prompt, `What can you do?`, output in PyCharm:

```py
我可以帮助您处理各种编程任务，例如：

- 编写和调试代码
- 解释代码片段和概念
- 提供代码示例和模板
- 协助版本控制（例如，Git）
- 帮助配置和设置开发环境
- 提供最佳实践和优化技巧

如果您有具体问题或需要帮助解决特定的代码片段，请随时提问！
```

Here is an example of the prompt, `What can you do?`, output in VS Code:

```py
我可以帮助处理各种编程任务，包括：

* 回答一般编程问题
* 解释您活动编辑器中的代码如何工作
* 审查您活动编辑器中的选定代码
* 为选定的代码生成单元测试
* 为选定的代码中的问题提出修复方案
* 为您的工作区中的新文件或项目搭建代码框架
* 创建一个新的 Jupyter Notebook
* 找到与您的查询相关的代码
* 提出测试失败的修复方案
* 回答关于 VS Code 的问题
* 生成工作区搜索的查询参数
* 运行命令
* 解释终端输出
* 为终端任务提供逐步指导

今天我能帮您做什么？
```

The PyCharm plugin and the VS Code extension may produce different outputs for the same prompt. This occurs because the GitHub Copilot application handles files in PyCharm and VS Code slightly differently, offers distinct features in each, and incorporates an element of randomness. Keep in mind that, like any GenAI output, suggestions may not always be accurate or complete, as we will observe later in this chapter.

Next, we will explore how the chat window can enhance code completion tasks within our IDE, even when further exploration of a topic is needed (such as an explanation of the geometric mean).

## Lab 3.1 – calculating geometric mean with chat completion

In *Lab 3.1*, we will explore the geometric mean through the chat interaction mode. The geometric mean is a way of averaging numbers that are multiplicative in nature, such as financial portfolio growth rates, population growth rates, or drug concentrations that vary exponentially over time. Unlike the arithmetic mean, which calculates the sum of a sequence of numbers divided by its length, the geometric mean is the *n*-th root of the product of the numbers:

![@holatex \begin{document} $$ \text{Arithmetic Mean} = \dfrac{1}{n} \sum_{i=1}^n x_i $$ \end{document}](img/supercharged-coding-with-genai-B31534_03_001.png)![@holatex \begin{document} $$ \text{Geometric Mean} = \left( \prod_{i=1}^n x_i \right ) ^{\frac{1}{n}} $$ \end{document}](img/supercharged-coding-with-genai-B31534_03_002.png)

For example, the geometric mean of 5 and 20 is 10, because of the following:

![@holatex \begin{document} $$ (20 \cdot 5)^{\frac{1}{2}} = (100)^{\frac{1}{2}} = \sqrt{100} = 10 $$ \end{document}](img/supercharged-coding-with-genai-B31534_03_003.png)

Similarly, the geometric mean of 5, 20, and 10 is also 10, because of the following:

![@holatex \begin{document} $$ (20 \cdot 5 \cdot 10)^{\frac{1}{3}} = (1000)^{\frac{1}{3}} = \sqrt[3]{1000} = 10 $$ \end{document}](../Images/B31534_03_004.png)

In this lab, we will use the chat window along with code completion. First, we will obtain an explanation of the geometric mean using the chat window. Next, we will utilize Copilot to complete an implementation based on a function signature, including the name, parameters, type hints, and return values. Finally, we will print the function’s output by defining sample call parameters.

### Lab 3.1 guided walk-through

Open *Lab 3.1* in the book’s repository at `ch3/labs/lab31.py` and ensure that you have a stable internet connection, and that GitHub Copilot is ready.

The starter code consists of three parts:

```py
# 第一部分：打开聊天窗口并要求解释几何平均数。
# 第二部分：实现两个浮点数的几何平均数函数。
# 第三部分：调用
```

`Part 1` is for practice only, `Part 2` requires specifying the function signature for code completion, and `Part 3` involves adding sample parameters and printing their response.

For `Part 1`, delete the comment, open the Copilot chat window and enter the following prompt:

```py
解释几何平均数。
```

This prompt will provide an explanation of the geometric mean. Note that the explanation may be truncated due to the `max_tokens` limit of Copilot, which we have no control over, or contain raw mathematical formatting, such as LaTeX code instead of compiled equations. Despite this, it should still provide enough information for us to understand the topic.

For `Part 2`, delete the comment and type the function signature to calculate the geometric mean of two floating-point numbers:

```py
def get_geometric_mean_of_two_numbers(
    a: float,
    b: float,
) -> float:
```

This function signature, with its name, parameters, type hints, and return type, is considered a complete prompt to Copilot that should yield a desirable implementation.

In `Part 3`, delete the comment and add a sample call that tests the implementation. Enter the following prompt:

```py
num1: float = 5.0
num2: float = 20.0

print
```

The `print` statement acts as the cue for Copilot, which will likely suggest a call to the `get_geometric_mean` function using `num1` and `num2` as arguments.

If you followed all the steps correctly, your code should look like this:

```py
def get_geometric_mean_of_two_numbers(
    a: float,
    b: float,
) -> float:
    return pow(a * b, 1 / 2)

num1: float = 5.0
num2: float = 20.0

print(get_geometric_mean_of_two_numbers(num1, num2))
```

*Lab 3.1* is now ready to run and will print the geometric mean of 5 and 20, which is as follows:

```py
10.0
```

### Lab 3.1 analysis

In this lab, we used Copilot chat to learn about the geometric mean. We also leveraged code completion based on either a function signature as a starter code or a print call as a cue.

For your reference, here is the Copilot chat response to the prompt, `Explain the geometric mean`. We generated it using the VS Code chat window with the *GPT-4o* model. The response includes raw LaTeX code and is truncated before the full output:

```py
>> 几何平均数是一种中心趋势度量，特别适用于那些数值需要相乘或具有指数性质的数字集合。它定义为 n 个数的乘积的 n 次方根。公式

对于一组（n）正数（x_1, x_2, ..., x_n），几何平均数（G）由以下公式给出：

[ G = \left( \prod_{i=1}^{n} x_i \right)^{\frac{1}{n}} ]

计算步骤

将所有数字相乘以得到乘积。取乘积的 n 次方根，其中（n）是值的总数。示例

考虑数字 2, 8 和 4：

将数字相乘：（2 × 8 × 4 = 64）

由于有 3 个数字，取立方根：（√[3]{64} =）
```
