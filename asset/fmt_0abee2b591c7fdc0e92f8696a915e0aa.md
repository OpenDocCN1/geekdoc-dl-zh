
如果我们使用编辑器内联聊天功能重复添加类似形式的邮政编码`12345-6789`的过程，结果会更加令人鼓舞，如*图 13.5*所示。它不仅正确地产生了测试，还添加了几个额外的测试。然而，作为一个注意事项，内联聊天并不总是产生准确的测试，有时会错误地包含数字。

![图 13.5：编辑器内联聊天产生的正确测试以及其他测试](img/supercharged-coding-with-genai-B31534_13_5.png)

图 13.5：编辑器内联聊天产生的正确测试以及其他测试

本节描述了 GitHub Copilot 如何从实现代码中创建单元测试，无论是针对单个方法还是整个文件。下一节将描述 ChatGPT 如何实现类似的结果。

## 用于测试的 ChatGPT

ChatGPT 也可以用来编写单元测试。以下是一个编写 Python 单元测试的示例提示：

```py
You are a Python testing assistant. Given Python code enclosed within {{{ }}}, generate unit tests using the unittest framework. For each function or method in the code:
1.Create a corresponding test method within a unittest.TestCase subclass. 2.Use meaningful test method names that reflect the function being tested. 3.Include appropriate assertions based on the function's logic and expected behavior. 4.Use mock objects or patching where necessary (e.g., for I/O, APIs, or external dependencies). 5.If a function has multiple logical branches or edge cases, include test cases for them. 6.Do not include the original code in the output—only the test code. 7.Import any modules or classes necessary for the tests to run. 8.Format your output as a complete, valid Python test file using the unittest module. ________________________________________
Input:
python
{{{
# Paste Python code here
}}}
________________________________________
Output: 
```

将此模板应用于`ngrams.py`代码产生了七个不同的测试，无需进一步说明。该文件列在 GitHub 仓库中的`test_ngrams_chatgpt.py`文件中。创建的测试之一是错误的，并随后失败，如*图 13.6*所示。测试错误地建议`$`和`s`是等效的，而不是用空格替换美元符号。

![图 13.6：ChatGPT 在 ngrams.py 中产生了七个测试中的一个错误测试](img/supercharged-coding-with-genai-B31534_13_6.png)

图 13.6：ChatGPT 在 ngrams.py 中产生了七个测试中的一个错误测试

当被提示“是否应该包含额外的测试？”时，ChatGPT 产生了一组额外的测试，如*图 13.7*所示，每个测试都包含代码，并提供了将它们转换为代码库的选项：

![图 13.7：当被提示时 ChatGPT 建议的附加测试](img/supercharged-coding-with-genai-B31534_13_7.png)

图 13.7：当被提示时 ChatGPT 建议的附加测试

作为单元测试的补充，也可以直接在 ChatGPT 中运行额外的测试，并将其包含在整体测试套件中。GitHub 仓库中的`test_ngrams_chatgpt_extra.py`文件显示了生成的测试。除了在 ChatGPT 中运行测试外，该平台还解释了测试失败的原因。*图 13.8*展示了对测试失败和制表符及换行符处理的宝贵讨论，这可能是失败的测试或原始代码的问题。这种对代码的洞察将有助于提高整体质量。ChatGPT 提出了更改测试并重新运行它们的建议：

![图 13.8：ChatGPT 失败文本的解释](img/supercharged-coding-with-genai-B31534_13_8.png)

图 13.8：ChatGPT 失败文本的解释

即使需要多次请求，ChatGPT 在编写单元测试方面显然是有效的。它还可以编写其他类型的测试，例如数据驱动测试，这是下一节的主题。

# 数据驱动测试

GitHub Copilot 或 ChatGPT 提示可以启用数据驱动或随机测试，以补充单元测试覆盖率。使用 Copilot 的`Generate data driven tests for lowercase_remove_punct_numbers`提示生成了以下代码：

```py
import unittest from src.ngrams import lowercase_remove_punct_numbers class TestLowercaseRemovePunctNumbers(unittest.TestCase): def test_data_driven(self):
        test_cases = [ # (input, expected_output) ("Hello, World! 123", "hello world "),
            ("ABCdef", "abcdef"),
            ("1234!@#$", ""),
            ("A1! b2@ C3#", "a b c"),
            ("", ""),
            ("   ", "   "),
            ("Python3.8_is#awesome!", "pythonisawesome"),
            ("No PUNCTUATION", "no punctuation"),
            ("MiXeD CaSe &*^%", "mixed case "),
            ("newline\nTab\tSpace ", "newline\ttab\tspace "),
        ] for input_text, expected in test_cases: with self.subTest(input=input_text): self.assertEqual(lowercase_remove_punct_numbers(input_text), expected) if __name__ == "__main__":
    unittest.main() 
```

此文件可以在本书的 GitHub 仓库中找到，作为`test_data_driven_ngrams.py`。这个例子以及上一节中的单元测试展示了 GenAI 如何从实现代码中创建测试。GitHub Copilot 和 ChatGPT 使用此代码来识别有意义的测试用例，包括许多边缘情况。为了提高覆盖率，可以手动编写额外的测试，或使用 GenAI 半自动编写，或者简单地请求额外的测试。这些单元测试可以像其他类型的测试一样扩展，例如集成测试、性能测试和 A/B 测试。

如这两节所述，可以使用 GenAI 从实现代码中编写单元测试和数据驱动测试。虽然从实现代码中创建测试代码是可行的，但应该考虑先编写测试代码而不是实现代码。这种方法被称为测试驱动开发，将在下一节中描述。

# 测试驱动开发

**测试驱动开发**（**TDD**）是 20 世纪 90 年代由 Kent Beck 提出的**极限编程**（**XP**）敏捷软件开发方法的一个组成部分。他的两本书可以在*进一步阅读*部分找到。TDD 的主要概念是先编写单元测试，然后由于没有代码支持而失败。随后，软件工程师编写代码直到测试通过。普遍认为这种做法可以提高代码设计并增强可测试性。例如 Mäkinen & Jürgen Münch 的研究（[`link.springer.com/chapter/10.1007/978-3-319-03602-1_10`](https://link.springer.com/chapter/10.1007/978-3-319-03602-1_10)）等实证研究通常支持 TDD 的价值。这种方法也使软件工程师专注于通过测试而不是添加其他功能。

是否先编写测试用例还是最后编写，常常成为宗教般的辩论，双方都有虔诚的追随者。我们在此不尝试解决这个问题。如果我们相信通用人工智能（GenAI）总是编写出完美无缺的代码，这些代码精确且干净地满足所有要求，那么使用测试用例还是代码来编写另一个并不重要。Jiri 等人最近在 2024 年发表的一篇 IEEE 研究（[`ieeexplore.ieee.org/document/10685204`](https://ieeexplore.ieee.org/document/10685204)）表明，人类编写的单元测试比 GenAI 编写的单元测试错误更少，但技术正在快速发展，正在缩小这一差距。这让我们陷入了一个困境，即代码可能存在缺陷，测试可能并不完美，但我们仍然需要它们都是准确的。软件工程师更常见的做法是使用 GenAI 编写代码，然后使用 GenAI 编写测试，这反映了他们的开发实践。在测试驱动开发（TDD）中，有潜力使用 GenAI 编写完美的测试，也许使用 GenAI 来证明实现通过了测试和它们认为的要求。实际上，我们可以更进一步，使用 GenAI 迭代并编写满足这些要求的代码。

作为本节的示例，我们将使用两个矩形的交集问题，这个问题简单地识别两个矩形之间的重叠区域。为了简化问题，我们将矩形定义限制为使用两个点——矩形的左下角和右上角的 x 和 y 坐标。在我们的表示法中，矩形表示为(*xll*, *yll,* *xur*, *yur*)，如图*图 13.9*所示：

![图 13.9：相交矩形问题](img/supercharged-coding-with-genai-B31534_13_9.png)

图 13.9：相交矩形问题

而不是立即开始编写结果代码，我们将首先考虑各种测试用例，这些用例被分解为以下几类：

1.  相交矩形（*图 13.10*）：

![图 13.10：重叠矩形的示例测试用例](img/supercharged-coding-with-genai-B31534_13_10.jpg)

图 13.10：重叠矩形的示例测试用例

1.  非相交矩形（*图 13.11*）：

![图 13.11：非重叠矩形的示例测试用例](img/supercharged-coding-with-genai-B31534_13_11.jpg)

图 13.11：非重叠矩形的示例测试用例

1.  无效矩形（*图 13.12*）：

![图 13.12：无效矩形的示例测试用例，这些矩形不符合我们的定义](img/supercharged-coding-with-genai-B31534_13_12.png)

图 13.12：无效矩形的示例测试用例，这些矩形不符合我们的定义

作为 TDD 过程的一部分，我们首先使用 GenAI 编写单元测试。使用描述性的测试名称有助于准确创建测试代码。以下代码片段展示了几个测试用例，以说明这一想法（包含 21 个单元测试的完整文件可在本书的 GitHub 仓库中找到，文件名为`test_rectangle_intersection.py`）：

```py
import unittest from rectangle_intersection import rect_intersection_area class TestRectangleIntersectionArea(unittest.TestCase): def test_intersecting_rectangles(self):
        rect1 = (0, 0, 4, 4)
        rect2 = (2, 2, 6, 6) self.assertEqual(rect_intersection_area(rect1, rect2), 4) def test_intersecting_rectangles_swapped(self):
        rect1 = (2, 2, 6, 6)
        rect2 = (0, 0, 4, 4) self.assertEqual(rect_intersection_area(rect1, rect2), 4) def test_non_intersecting_rectangles(self):
        rect1 = (0, 0, 2, 2)
        rect2 = (3, 3, 5, 5) self.assertEqual(rect_intersection_area(rect1, rect2), 0) 
```

为了使测试在 TDD 流程的下一步中适当地失败，我们需要一个存根文件，`rectangle_intersection.py`，包含`rect_intersection_area(rect1, rect)`，它任意返回`None`。此代码的示例如下，并存储在同一文件夹中的`rectangle_intersection.py`。这些名称基于前面测试文件代码开头的`import`语句，如下所示：

```py
def rect_intersection_area(rect1, rect): return None 
```

使用 TDD 流程，我们将代码的要求编码为测试。唯一缺少的部分是实际实现。通常，我们会迭代编写实现和运行测试，以确保代码按预期工作。使用 GenAI，我们可以将这个过程替换为向 GenAI 发送请求，以迭代编写代码，直到所有测试通过。我们将讨论如何使用 GitHub Copilot 在 VS Code 和 PyCharm IDE 中实现这一点，然后展示使用 ChatGPT 的 TDD 方法。

## 在 VS Code 中使用 GitHub Copilot 进行 TDD

VS Code 中的 TDD 方法可以说是最直接的。首先，我们确保`rectangle_intersection.py`和`test_rectangle_intersection.py`都已打开，然后运行后者单元测试文件。然后，我们可以在 Copilot 聊天窗口中使用此命令：

```py
@terminal /fix rect_intersection_area according to the unit test failure 
```

这在相同的聊天窗口中产生了一组更新的代码，我们将其复制粘贴作为`rectangle_intersection.py`实现的替代。如下所示：

```py
def rect_intersection_area(rect1, rect2): """
 Calculate the area of intersection between two rectangles.
 Each rectangle is represented as a tuple (x1, y1, x2, y2):
 - (x1, y1): bottom-left corner
 - (x2, y2): top-right corner
 """
    # Calculate the overlapping region x_overlap = max(0, min(rect1[2], rect2[2]) - max(rect1[0], rect2[0]))
    y_overlap = max(0, min(rect1[3], rect2[3]) - max(rect1[1], rect2[1])) # If there is an overlap, calculate the area
    return x_overlap * y_overlap 
```

对新实现运行相同的单元测试将失败的测试数量从 21 减少到 9。大多数失败是由对无效矩形未抛出异常引起的。这些异常包含在测试中，但被 GenAI 忽略了。

我们使用相同的`/fix`命令重复了该过程，以产生代码实现的下一个迭代版本，但错误仍然存在。在某些情况下，运行该过程两三次可以解决错误。在其他情况下，我们需要手动修改`/fix`命令，以提供更明确的指示：

```py
@workspace /fix rectangle_intersection_area according to the unit test failure and be sure to raise ValueError for invalid rectangle dimensions 
```

生成的实现通过了所有单元测试，如下所示：
