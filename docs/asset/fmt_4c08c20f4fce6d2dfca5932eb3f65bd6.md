
# 使用 CoT 提示词优化 AI 编程助手

## 引言

本函数不包含任何实现细节，仅概述需要完成的功能或步骤。由于函数尚未实现，在 IDE 中键入其名称时可能会显示错误提示，如图 9.9 所示：

![Figure 9.9: Error underline in the CoT definition](img/supercharged-coding-with-genai-B31534_09_09.png)

图 9.9：CoT 定义中的错误下划线

这种错误提示是预期行为，当 Copilot 为当前函数生成实现后，该提示将自动消失。

这种推理方法有助于在与 AI 结对编程时生成准确且可预测的代码。随着每个函数（如`get_gross_returns`、`get_geometric_mean`等）的实现，Copilot 能够学习足够的上下文来正确编写提供的参数、返回值的使用方式以及预期的类型提示。

此外，我们可以预测 Copilot 完成代码的方式和顺序。实现将遵循`get_average_return`中的函数调用顺序。实际上，当我们按两次*Enter*并开始键入`def`时，Copilot 会建议`get_gross_returns`的实现，如图 9.10 所示：

![Figure 9.10: Copilot predicts the implementation of the first called function](img/supercharged-coding-with-genai-B31534_09_10.png)

图 9.10：Copilot 预测第一个被调用函数的实现

一旦我们接受该实现并再次按两次*Enter*，Copilot 将建议调用序列中的下一个函数`get_geometric_mean`，如图 9.11 所示：

![Figure 9.11: Copilot predicting the next function definition](img/supercharged-coding-with-genai-B31534_09_11.png)

图 9.11：Copilot 预测下一个函数定义

在此过程中，我们无需输入任何内容。仅需两次换行（类似于`get_average_return`和`get_gross_returns`之间的间隔），就足以触发该文件中完全可预测的实现。这展示了 Copilot 的最佳使用方式，真正发挥了 AI 结对编程的优势。供参考，以下是 Copilot 建议的完整实现：

```py
def get_gross_returns(
    net_returns: Dict[str, float],
) -> np.ndarray:
    gross_returns: np.ndarray = np.array(
        list(net_returns.values())
    ) + 1
    return gross_returns

def get_geometric_mean(
    gross_returns: np.ndarray,
) -> float:
    gross_average: float = np.prod(gross_returns) ** (
        1 / len(gross_returns)
    )
    return gross_average

def get_net_average(
    gross_average: float,
) -> float:
    net_average: float = gross_average - 1
    return net_average
```

该实现成功捕捉了预期逻辑，其在不同抽象层级上的结构设计优于通过 ChatGPT 和 OpenAI API 生成的最先进的 o3 模型。这有力地证明了有效的提示技术可以超越更强大且更昂贵的模型。

## 教育同事

下次您注意到同事在 GitHub Copilot 中尝试使用内联注释（如`# step 1: Compute the gross returns`）时，建议他们改用 CoT 方法。这种方法不仅更高效，能更好地利用 Copilot，还能帮助团队维护更高质量的代码。

接下来，我们将探讨如何使用 ChatGPT 和 OpenAI API 复现所需输出，即使使用 GPT-4o mini 等更经济的模型也能实现。

## 使用 ChatGPT 实现几何平均数的 CoT

相同的 CoT 方法可应用于编码任务，例如实现一个支持负收益的`get_average_return`函数。我们不提供函数签名，而是像使用 Copilot 时那样提供`get_average_return`的完整实现，并提示模型完成底层细节。提示词可能如下所示：

```text
CONTEXT: 你被提供了一个 Python 函数，该函数包含在{{{ FUNCTION }}}中，调用了一些需要完成的函数。
任务：实现缺失的函数。
函数：{{{def get_average_return(
    net_returns: Dict[str, float],
) -> float:
    gross_returns: np.ndarray = get_gross_returns(net_returns)
    gross_average: float = get_geometric_mean(gross_returns)
    net_average: float = get_net_average(gross_average)
    return net_average }}}
代码：
```

该提示概述了生成正确代码所需的推理步骤。供参考，以下是使用 GPT-4o mini 模型通过 ChatGPT 根据给定提示生成的输出：

```py
def get_gross_returns(net_returns: Dict[str, float]) -> np.ndarray:
    """ ... 省略以节省空间 ... """
    return np.array([1 + net_return for net_return in net_returns.values()])

def get_geometric_mean(values: np.ndarray) -> float:
    """ ... 省略以节省空间 ... """
    return np.prod(values) ** (1 / len(values))

def get_net_average(gross_average: float) -> float:
    """ ... 省略以节省空间 ... """
    return gross_average - 1

def get_average_return(net_returns: Dict[str, float]) -> float:
    gross_returns: np.ndarray = get_gross_returns(net_returns)
    gross_average: float = get_geometric_mean(gross_returns)
    net_average: float = get_net_average(gross_average)
    return net_average
```

该输出比基线结果更令人满意，尽管它是使用 GPT-4o 模型而非更先进的 O 系列生成的。它不再包含内联注释或输入验证，显著减少了手动编辑的工作量。在本章后续部分，我们将看到链式提示如何帮助生成更完善、可直接使用的结果。

接下来，我们将使用 OpenAI API 应用此方法。

## 使用 OpenAI API 实现 CoT

我们可以利用 CoT 提示，像使用 Copilot 和 ChatGPT 时那样提供`get_average_return`的完整实现。系统提示和用户提示可能如下所示：

```py
SURROUND = "你被提供了一个 Python 函数，该函数包含在{{{ FUNCTION }}}中，调用了一些需要完成的函数。"
SINGLE_TASK = "你的任务是实现缺失的函数。"

def get_user_prompt(func: callable) -> str:
    return f"""
    函数：{{{{{{ {inspect.getsource(func)} }}}}}}
    代码：
    """
```

我们将这些提示片段集成到 OpenAI API 调用中，包括系统提示、用户提示和 GPT-4o mini 模型，如下所示：

```py
if __name__ == '__main__':
    client: OpenAI = OpenAI()
    system_prompt = f"{SURROUND}  {SINGLE_TASK}"
    user_prompt = get_user_prompt(get_average_return)
    completion: ChatCompletion = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_prompt},
        ],
    )
    output = completion.choices[0].message.content
    print(output)
```

请注意，代码示例可在本书的仓库中找到，路径为`ch9/cot/cot_openai.py`。供参考，以下是该调用的示例输出：

```py
import numpy as np
from typing import Dict

def get_gross_returns(net_returns: Dict[str, float]) -> np.ndarray:
    """将净收益转换为毛收益。"""

def get_geometric_mean(gross_returns: np.ndarray) -> float:
    """计算一组净收益的几何平均值。返回值："""

def get_net_average(gross_average: float) -> float:
    """将毛平均收益转换回净平均收益。"""

def get_average_return(net_returns: Dict[str, float]) -> float:
    ... 省略以节省篇幅 ...
```
