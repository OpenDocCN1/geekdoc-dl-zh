
```py
import numpy as np
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/distances", methods=["POST"])
def calculate_distance():
    a, b, dist_type = parse_request_parameters(request)
    dist_func = {"L1": get_manhattan_dist, "L2": get_euclidean_dist}.get(dist_type)
    dist = dist_func(a, b)
    return jsonify({"distance": dist})

def parse_request_parameters(request):
    data = request.get_json()
    a = np.array(data.get("df1",))
    b = np.array(data.get("df2",))
    dist_type = data.get("distance")
    return a, b, dist_type

def get_manhattan_dist(a: np.ndarray, b: np.ndarray) -> float:
    return np.sum(np.abs(a - b))

def get_euclidean_dist(a: np.ndarray, b: np.ndarray) -> float:
    return np.sum((a - b) ** 2)
```

本节介绍了一种指导 GenAI 编写文档字符串的方法。下一节将提供其他方法。

# 使用 GenAI 编写文档字符串

本节描述了为单个方法以及整个 Python 文件创建文档字符串的不同技术。文档字符串可以提高代码的可读性，并且通常作为组织**持续集成/持续开发**（**CI/CD**）流程的一部分而被要求。使用 GenAI 创建文档字符串可以加快软件开发过程的速度。

## 单个方法的文档字符串

在 VS Code 中生成文档字符串的最简单方法是在方法签名之后的空白行上简单地输入三个双引号`"""`或等效的单引号，如图*图 12.4*所示，结果在下面的代码块中显示，可以通过按 tab 键接受：

![图 12.4：使用三个单引号或双引号发起对文档字符串的请求](img/supercharged-coding-with-genai-B31534_12_4.png)

图 12.4：使用三个单引号或双引号发起对文档字符串的请求

```py
def get_euclidean_dist(a: np.ndarray, b: np.ndarray) -> float:
    '''Calculates the squared Euclidean distance between two arrays.'''
    return np.sum((a - b) ** 2)
```

如我们所见，它描述了该方法，但这是 **PEP 257** 风格的最简单形式，只有一行字符串，没有参数或返回值。

如果我们想要不同的文档字符串风格，可以使用 Copilot 编辑器内联聊天（`/doc Google style`）或任何其他指定的风格请求。*图 12.5* 展示了 Google 风格的结果。

![图 12.5：使用内联 /doc Google style 的 Google 风格文档字符串](img/supercharged-coding-with-genai-B31534_12_5.png)

图 12.5：使用内联 `/doc Google style` 的 Google 风格文档字符串

这种使用在线编辑器内联聊天的方法不会为文件中的所有方法创建文档字符串。接下来将讨论在文件级别工作的其他技术。

类似地，使用 GitHub Copilot 聊天功能，我们可以突出显示单个方法，例如`get_euclidean_dist`，并使用`/doc Google style`命令请求 Google 风格的文档字符串。如图 12.6 左侧所示，原始（上方）和新（下方）的文档字符串展示了保留或撤销更改的选项。

![图 12.6：使用 GitHub Copilot 聊天在单个方法上更改到 Google 风格](img/supercharged-coding-with-genai-B31534_12_6.png)

图 12.6：使用 GitHub Copilot 聊天在单个方法上更改到 Google 风格

## 整个文件的文档字符串

GitHub Copilot 和 ChatGPT 可以通过聊天模式一次性为单个文件中的所有方法生成文档字符串，这非常有用。这取决于你使用的 VS Code 或 PyCharm 版本，可能不适用于内联聊天，因此生成的代码可能需要在聊天窗口中复制并粘贴回代码库。我们发现在截止日期前尝试提交代码时，这种方法很有用。然而，在实践中，我们建议与代码一起编写文档字符串，因为生成式 AI 应该经过验证，这最好在编写代码时完成。稍后的部分，“使用 GitHub Copilot、ChatGPT 和 OpenAI API 查找过时的文档字符串”将描述策略。

第一步是请求 GitHub Copilot 为你的当前 Python 文件编写文档字符串，如图 12.7 所示。我们将使用之前相同的代码，使用基于 Flask 的距离计算。

![图 12.7：GitHub Copilot 聊天请求生成整个文件的文档字符串](img/supercharged-coding-with-genai-B31534_12_7.jpg)

图 12.7：GitHub Copilot 聊天请求生成整个文件的文档字符串

上传或粘贴文件后，结果将在以下代码块中显示。结果出现在聊天中，必须从其中复制到代码开发窗口。我们没有指定文档字符串的类型，它可能默认为 Google 风格或`/doc Google style`的等效风格。通过将提示修改为`/doc single line style`，代码将生成相应的单行文档字符串。这两种版本都包含在这本书的 GitHub 仓库中。

```py
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/distances", methods=["POST"])
def calculate_distance():
    """Calculate distance between two vectors."""
    a, b, dist_type = parse_request_parameters(request)
    dist_func = {"L1": get_manhattan_dist, "L2": get_euclidean_dist}.get(dist_type)
    dist = dist_func(a, b)
    return jsonify({"distance": dist})

def parse_request_parameters(request):
    """Parse and validate request parameters."""
    data = request.get_json()
    a = np.array(data.get("df1",))
    b = np.array(data.get("df2",))
    dist_type = data.get("distance")
    return a, b, dist_type

def get_manhattan_dist(a: np.ndarray, b: np.ndarray) -> float:
    """Calculate Manhattan distance."""
    return np.sum(np.abs(a - b))

def get_euclidean_dist(a: np.ndarray, b: np.ndarray) -> float:
    """Calculate Euclidean distance."""
    return np.sum((a - b) ** 2)
```

![](img/supercharged-coding-with-genai-3.png)**快速提示**：使用 **AI 代码解释器** 和 **快速复制** 功能增强你的编码体验。在下一代 Packt Reader 中打开这本书。点击 **复制** 按钮

（**1**）快速将代码复制到您的编码环境，或点击**解释**按钮

（**2**）让 AI 助手为您解释一段代码。

![白色背景，黑色文字的 AI 生成内容可能不正确。](img/supercharged-coding-with-genai-image_%282%29.png)

**![](img/supercharged-coding-with-genai-4.png)** **新一代 Packt 阅读器**随本书免费赠送。扫描二维码或访问 packtpub.com/unlock，然后使用搜索栏通过名称查找此书。请仔细核对显示的版本，以确保您获得正确的版本。

![白色背景上的二维码，AI 生成内容可能不正确。](img/supercharged-coding-with-genai-Split-B-PEN-Unlock-QR.png)

使用这些方法，我们可以为单个方法或整个文件创建文档。重构代码经常导致代码和 docstrings 不同步的问题。下一节将讨论克服这个问题的策略。

# 使用 GitHub Copilot、ChatGPT 和 OpenAI API 查找过时的 docstrings

软件工程师之间常见的辩论之一是，在编写代码时还是在代码稳定后编写文档。一种观点是，docstring（以及测试用例）应该同时编写。主要论点是，当开发者正在处理代码的逻辑并理解其目的时，代码的意图最为清晰。问题是，随着代码的常规重构，docstring 注释和测试用例必须进行适应，使得原始版本变得过时。另一种观点是，文档可以也应该在代码稳定后编写，以最大限度地减少注释的重写。

新一代 GenAI 技术使得辩论变得无关紧要，因为它提供了两种解决方案。第一种解决方案简单来说就是重新生成和更新方法或文件级别的所有注释。上一节描述了这种策略。我们可以使用 GitHub Copilot 或 ChatGPT 为整个文件编写 docstrings，这将更新或重新编写所有 docstrings。

第二种策略更为具体，因为它可以检测过时或**陈旧**的注释，以便手动或自动调整这些注释。这种方法的优点是，可以更新个别方法，而不会改变之前生成或验证的注释。如果我们已经单独编写、验证或以其他方式投入精力在 docstrings 上，我们不希望它们被覆盖。

对于注释，我们已根据之前的示例创建了两个版本的欧几里得距离，通过复制并修改代码来实现。新代码在此处显示。如您所见，第一种方法返回欧几里得距离，第二种方法返回欧几里得距离的平方，但 docstrings 尚未更新，实际上由于我们的复制粘贴方法，它们是相同的。

```py
def get_euclidean_dist(a: np.ndarray, b: np.ndarray) -> float:
    """Return the squared Euclidean (L2) distance between two arrays."""
    return np.sqrt(np.sum((a - b) ** 2))

def get_euclidean_squared_dist(a: np.ndarray, b: np.ndarray) -> float:
    """Return the squared Euclidean (L2) distance between two arrays."""
    return np.sum((a - b) ** 2)
```

使用 GitHub Copilot 或 ChatGPT，我们可以简单地询问是否有任何 docstrings 不同步，如图*12.8*所示。这种方法巧妙地识别了`get_euclidean_dist`中的平方根函数调用，并建议更新 docstring：

![图 12.8：使用 GitHub Copilot 识别过时的 docstrings](img/supercharged-coding-with-genai-B31534_12_8.png)

图 12.8：使用 GitHub Copilot 识别过时的 docstrings

更好的方法是使用 OpenAI API 在文件中单独比较代码和 docstrings。示例代码可以在本章名为`openai_docstring_review.py`的存储库中找到，该代码在`distance_versions.py`文件上运行。下面显示了每个方法的输出结果。

输出解释了逻辑，并提供了 docstring 是否正确对应代码实现的答案。它正确地识别出`get_euclidean_dist`方法不匹配。

```py
Function: calculate_distance
Docstring: Calculate distance between two arrays from a POST request.
Source:
@app.route("/distances", methods=["POST"])
def calculate_distance():
<…code deleted for space…>
Matches: The docstring matches the implementation. Both the docstring and the function's purpose convey that the function is designed to calculate the distance between two arrays based on parameters received from a POST request. Therefore, the conclusion is:
MATCHES: Yes

Function: get_euclidean_dist
Docstring: Return the squared Euclidean (L2) distance between two arrays.
Source:
def get_euclidean_dist(a: np.ndarray, b: np.ndarray) -> float:
<…code deleted for space…>
Matches: The provided docstring states that the function returns the "squared Euclidean (L2) distance between two arrays," but the implementation actually returns the Euclidean distance (not squared) by taking the square root of the sum of squared differences. Therefore, the docstring does not accurately describe the implementation. Thus, the conclusion is that the docstring does NOT match the implementation.

Function: get_euclidean_squared_dist
Docstring: Return the squared Euclidean (L2) distance between two arrays.
Source:
def get_euclidean_squared_dist(a: np.ndarray, b: np.ndarray) -> float:
<…code deleted for space…>
Matches: The docstring and the function implementation match. The function `get_euclidean_squared_dist` computes the squared Euclidean distance (also known as the L2 distance) between two numpy arrays `a` and `b`, and the docstring accurately describes this functionality. Therefore, the answer is:
MATCHES

Function: get_manhattan_dist
Docstring: Return the Manhattan (L1) distance between two arrays.
Source:
def get_manhattan_dist(a: np.ndarray, b: np.ndarray) -> float:
<…code deleted for space…>
Matches: MATCHES: Yes
```

本章介绍了创建 docstrings 的几种技术。它还介绍了寻找过时注释问题的不同策略。在下一节中，我们将根据我们如何使用 GenAI 编写 docstrings 提供建议。

# 实用见解

在 GitHub Copilot、ChatGPT 和 OpenAI API 的选择中，我们发现 Copilot 在编写 docstrings 方面最为方便。在集成环境中进行配对编程的便利性使得请求文档变得简单，而不是在其他地方复制粘贴代码。Copilot 聊天通常可以自行准确定位过时的注释。我们遇到的一个问题是，发送代码到 Copilot 的上下文不可见。如果你复制代码并询问注释是否最新，可能会错过一些未包含在上下文中的方法。这个问题可以通过在原地复制粘贴代码来更新上下文来解决。
