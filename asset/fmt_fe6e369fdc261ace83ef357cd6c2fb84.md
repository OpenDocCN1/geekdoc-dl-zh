
# 使用 DeepSeek R1 进行文本摘要与客户评论分析

## 第一部分：文本摘要基础

### 1.1 使用 DeepSeek R1 API 进行文本摘要

以下是一个使用 `requests` 库调用 DeepSeek R1 API 进行文本摘要的完整示例：

```python
import requests
import json

API_KEY = "YOUR_DEEPSEEK_API_KEY"  # 替换为你的实际 API 密钥
API_URL = "YOUR_DEEPSEEK_API_ENDPOINT"  # 替换为你的 API 端点

headers = {
    'Authorization': f'Bearer {API_KEY}',
    'Content-Type': 'application/json'
}

def summarize_text(text):
    """
    总结给定的文本文档。

    参数：
    text (str)：要总结的文本。

    返回：
    str：总结后的文本或错误消息。
    """
    prompt = f"Summarize the following text: {text}"
    data = {
        'prompt': prompt,
        'max_tokens': 400,
        'temperature': 0.4
    }

    try:
        response = requests.post(API_URL, headers=headers, data=json.dumps(data))
        response.raise_for_status()  # 对于错误响应（4xx 或 5xx）引发 HTTPError
        response_data = response.json()
        if 'text' in response_data:
            return response_data['text']
        else:
            return "Error: 'text' key not found in the API response."
    except requests.exceptions.RequestException as e:
        return f"Error making API request: {e}"
    except json.JSONDecodeError as e:
        return f"Error decoding JSON response: {e}"

# 示例用法：
large_text = """
Artificial intelligence (AI) is rapidly transforming various aspects of our lives. From automating simple tasks to creating complex algorithms, AI's impact is undeniable.

One of the most promising applications of AI is in healthcare, where it can assist doctors in diagnosing diseases and developing personalized treatment plans.

Another significant area is in education, where AI can personalize the learning experience for students and provide them with the necessary resources based on their needs.

However, there are also concerns about the ethical implications of AI and the potential for job displacement. As AI continues to evolve, these concerns need to be addressed.
"""

summary = summarize_text(large_text)
print("Original Text:\n", large_text)
print("Summary:\n", summary)
```

#### 代码的逐步解释

1. **导入库**：导入 `requests` 库用于进行 HTTP 调用，导入 `json` 库用于处理 JSON 数据。

2. **API 凭据**：提供了 API 密钥和 URL 占位符。你需要用你的凭据更新这些变量。

3. **请求头**：`headers` 变量包含请求的授权令牌和内容类型。

4. **`summarize_text` 函数**：此函数接收需要总结的源文本。

5. **提示词工程**：代码生成一个包含摘要指令的提示词。

6. **数据负载**：数据负载包含提示词以及模型特定参数，如 `max_tokens` 和 `temperature`。

7. **API 调用**：使用 `requests.post()` 进行 API 调用，并使用 `response.raise_for_status()` 捕获任何 HTTP 请求错误。

8. **响应处理**：响应被转换为 JSON，然后检查以确保 `text` 字段存在。它还包括使用 `try-except` 块进行错误处理。

9. **示例用法**：还提供了示例用法，它接受一些示例文本，调用 `summarize_text` 函数，并打印原始文本和摘要。

#### 关于使用大语言模型进行摘要的个人见解

我在自己的工作中经常使用摘要功能，尤其是在处理大型文档时，它使我能够在很短的时间内从文档中提取关键信息。这极大地提高了我的效率。

#### 过渡到更高级的摘要技术

此代码提供了一个基本框架，你可以尝试不同的参数以及不同类型的提示词，以实现更具体的结果。你可以尝试不同的 `temperature` 和 `max_tokens` 值，或者尝试不同的提示词，来微调输出。

#### 以实用指导结束并过渡到下一节

现在你对如何使用 DeepSeek R1 来总结文本文档有了基本的了解。

## 7.3：项目：构建一个分析客户评论和反馈的工具

好了，让我们通过构建一个实际项目来巩固我们对数据分析和摘要的理解：一个分析客户评论和反馈的工具。我们已经探讨了情感分析、主题提取、实体识别和摘要，现在是时候将所有这些知识整合到一个单一的、有用的应用程序中了。将本节视为我们将所有技能整合到一个能产生实际影响并解决现实世界问题的项目中的方式。

### 项目的实际方面

这不仅仅是另一个理论练习；它展示了如何使用 DeepSeek R1 处理现实世界的数据，这将帮助你了解你的客户，并根据他们的反馈改进你的产品。该项目还将展示构建一个功能齐全的数据分析应用程序的所有不同组件。

### 项目的功能和范围

我们将构建的工具将接受客户评论作为输入，然后使用 DeepSeek R1 API 分析文本。它将提取整体情感，识别关键短语，并提供反馈摘要，以便我们能够快速理解潜在的主题以及客户的意见。它将是一个命令行应用程序，旨在易于使用，并且非常适用于现实世界的用例。

### 代码实现

让我们直接进入代码。这是一个使用 `requests` 库的完整可运行示例：

```python
import requests
import json

API_KEY = "YOUR_DEEPSEEK_API_KEY"  # 替换为你的实际 API 密钥
API_URL = "YOUR_DEEPSEEK_API_ENDPOINT"  # 替换为你的 API 端点

headers = {
    'Authorization': f'Bearer {API_KEY}',
    'Content-Type': 'application/json'
}

def analyze_text_data(text):
    """
    分析文本的情感、关键主题和实体。

    参数：
    text (str)：要分析的文本。

    返回：
    str：分析结果或错误消息。
    """
    prompt = f"Analyze the following text for sentiment, key topics and entities: {text}"
    data = {
        'prompt': prompt,
        'max_tokens': 400,
        'temperature': 0.5
    }

    try:
        response = requests.post(API_URL, headers=headers, data=json.dumps(data))
        response.raise_for_status()
        response_data = response.json()
        if 'text' in response_data:
            return response_data['text']
        else:
            return "Error: 'text' key not found in the API response."
    except requests.exceptions.RequestException as e:
        return f"Error making API request: {e}"
    except json.JSONDecodeError as e:
        return f"Error decoding JSON response: {e}"

def summarize_text(text):
    """
    总结给定的文本文档。

    参数：
    text (str)：要总结的文本。

    返回：
    str：总结后的文本或错误消息。
    """
    prompt = f"Summarize the following text: {text}"
    data = {
        'prompt': prompt,
        'max_tokens': 300,
        'temperature': 0.4
    }

    try:
        response = requests.post(API_URL, headers=headers, data=json.dumps(data))
        response.raise_for_status()
        response_data = response.json()
        if 'text' in response_data:
            return response_data['text']
        else:
            return "错误：在 API 响应中未找到 'text' 键。"
    except requests.exceptions.RequestException as e:
        return f"发起 API 请求时出错：{e}"
    except json.JSONDecodeError as e:
        return f"解码 JSON 响应时出错：{e}"

def main():
    """运行评论分析器的主函数。"""
    while True:
        review = input("请输入一条客户评论（或输入 'exit' 退出）：")
        if review.lower() == 'exit':
            break

        analysis_results = analyze_text_data(review)
        summary = summarize_text(review)

        print("分析结果：\n", analysis_results)
        print("摘要：\n", summary)

if __name__ == "__main__":
    main()
```

#### 代码的逐步解释

1. **导入库**：代码首先导入 `requests` 和 `json` 库。
2. **API 凭证**：提供了 `API_KEY` 和 `API_URL` 占位符，你需要负责用实际值更新它们。
3. **请求头**：`headers` 变量用于指定 API 请求的授权令牌和内容类型。
4. **`analyze_text_data` 函数**：此函数对给定文本执行情感分析、主题提取和实体提取。
5. **`summarize_text` 函数**：此函数对文本进行摘要。
6. **`main` 函数**：`main` 函数是程序的入口点。它包含一个无限 `while` 循环，只有当用户输入 `exit` 时才会终止。然后它接收用户输入（预期是一条评论），并调用 `analyze_text_data` 和 `summarize_text` 函数，最后显示结果。
7. **主入口点**：`if __name__ == "__main__":` 代码块用于启动程序。

#### 关于此项目实用性的个人经验

我发现构建这类工具是深入理解如何将大语言模型的不同方面结合使用的绝佳方式。在一个工具中使用 DeepSeek R1 进行情感分析、主题提取和摘要生成，是一次非常有收获的体验。

#### 潜在的增强和自定义选项

此工具为你提供了一个评论分析工具的基础，你可以根据需要进一步自定义。你可以探索的一些增强功能包括：

- **绘制情感分数图**：使用 `matplotlib` 等库绘制不同评论的情感分数。
- **对评论进行分类**：根据文本中出现的主题对评论进行分组。
- **存储评论和分析结果**：将评论和结果保存到数据库或文件中以供进一步分析。
- **添加用户界面**：使用 `Flask` 或 `Django` 等工具添加 UI，使应用程序更易于使用。

#### 实用指导

现在你有了一个可以进一步自定义的客户评论分析工具。这个项目很好地展示了如何将不同的大语言模型技术（如数据分析和摘要生成）结合成一个完整的应用程序。

## 第三部分：高级技术与优化

# 第八章：掌握提示工程

欢迎回来，提示工程师们！我们已经探索了 DeepSeek R1 的广泛应用，现在是时候专注于一项关键技能了，它将显著提升你的结果质量：提示工程。将本章视为学习如何构建有效提示的艺术与科学，从而从 DeepSeek R1 获得你需要的响应。

## 8.1：提示策略：零样本、少样本、思维链

好了，让我们深入探讨提示工程的核心：理解构建有效提示的不同策略。我们已经知道提示有多重要，现在我们将探索你可以采取的不同方法，以便从 DeepSeek R1 获得最佳结果。本节将探讨三种最重要的提示策略：零样本、少样本和思维链提示。

### 提示策略的核心概念

知道必须写提示是一回事，知道哪种策略能给你带来最佳结果是另一回事。在本节中，我们将分解零样本、少样本和思维链提示技术，并向你展示如何使用每种策略，以及每种策略在何种情况下最为合适。在本节结束时，你应该能够为你的用例选择最佳策略。

### 零样本提示

让我们从零样本提示开始。零样本提示是最简单也是最基本的提示工程方法。在这种方法中，你提供一个包含任务的提示，并期望模型在没有任何先前示例或提示的情况下执行该任务。它被称为零样本，因为我们没有提供任何关于如何执行任务的示例或演示。在这种情况下，模型完全依赖其内部训练数据以及它从提示中对任务的理解。零样本提示通常用于模型在训练数据中见过很多次的任务，以及更容易理解的任务。

### 少样本提示

现在让我们转向少样本提示。在这种策略中，你提供一个提示以及几个预期的输入-输出对示例。提供这些示例的目的是向模型展示如何执行你希望它完成的任务。模型将从这几个示例中学习模式，然后使用该模式为用户提供的输入生成结果。这种提示方法用于更复杂的场景，在这些场景中，你需要引导模型采用特定的风格或特定类型的输出。

### 思维链提示

然后是思维链提示，它用于复杂的推理任务。这种方法鼓励模型将复杂问题分解为一系列较小的步骤，并鼓励详细解释每个步骤。通过强制模型遵循这种思维链，它提供了一种透明且逻辑化的问题解决方法，并产生具有更高准确性和更好推理能力的输出。在这种场景下的提示包含“让我们一步一步思考”这句话，以强制模型开始使用这种策略。

### 实际代码示例

让我们通过 Python 实际演示这三种方法来巩固你的理解。

```python
import requests
import json

API_KEY = "YOUR_DEEPSEEK_API_KEY"  # 替换为你的实际 API 密钥
API_URL = "YOUR_DEEPSEEK_API_ENDPOINT"  # 替换为你的 API 端点

headers = {
    'Authorization': f'Bearer {API_KEY}',
    'Content-Type': 'application/json'
}

def generate_response(prompt):
    """
    根据提供的提示生成响应。

    参数：
    prompt (str): 发送给 DeepSeek R1 的提示。

    返回：
    str: 响应或错误消息。
    """
    data = {
        'prompt': prompt,
        'max_tokens': 300,
        'temperature': 0.5
    }

    try:
        response = requests.post(API_URL, headers=headers, data=json.dumps(data))
        response.raise_for_status()
        response_data = response.json()
        if 'text' in response_data:
            return response_data['text']
        else:
            return "Error: 'text' key not found in the API response."
    except requests.exceptions.RequestException as e:
        return f"Error making API request: {e}"
    except json.JSONDecodeError as e:
        return f"Error decoding JSON response: {e}"
```
