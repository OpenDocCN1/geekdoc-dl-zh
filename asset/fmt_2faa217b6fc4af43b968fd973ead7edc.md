
```python
import requests
import json

API_KEY = "YOUR_DEEPSEEK_API_KEY"  # 替换为你的实际 API 密钥
API_URL = "YOUR_DEEPSEEK_API_ENDPOINT"  # 替换为你的 API 端点

headers = {
    'Authorization': f'Bearer {API_KEY}',
    'Content-Type': 'application/json'
}

def extract_key_phrases(text):
    """
    从给定文本中提取关键短语。

    参数:
    text (str): 要从中提取短语的文本。

    返回:
    str: 提取的关键短语或错误信息。
    """
    prompt = f"从以下文本中提取关键短语: {text}."

    data = {
        'prompt': prompt,
        'max_tokens': 200,
        'temperature': 0.5
    }

    try:
        response = requests.post(API_URL, headers=headers, data=json.dumps(data))
        response.raise_for_status() # 对于错误响应（4xx 或 5xx）引发 HTTPError
        response_data = response.json()
        if 'text' in response_data:
            return response_data['text']
        else:
            return "错误：API 响应中未找到 'text' 键。"
    except requests.exceptions.RequestException as e:
        return f"发起 API 请求时出错: {e}"
    except json.JSONDecodeError as e:
        return f"解码 JSON 响应时出错: {e}"

# 示例用法：
text_to_analyze = """
```

# 敏捷的棕色狐狸跃过了懒狗。这是一个包含字母表中所有字母的经典句子示例。

它常用于排版领域，但也可用作键盘测试。

```python
key_phrases = extract_key_phrases(text_to_analyze)

print("Text:\n", text_to_analyze)

print("Key Phrases:\n", key_phrases)
```

## 代码的逐步解释

1. **导入库**：导入`requests`库用于发起 API 调用，`json`库用于处理 JSON 数据。

2. **API 凭证**：`API_KEY`和`API_URL`是占位符，应替换为你的 API 凭证。

3. **请求头**：`headers`变量包含授权令牌和请求的内容类型。

4. **`extract_key_phrases`函数**：此函数接受一个包含源文本的参数。

5. **提示词工程**：代码创建了一个特定的提示词，用于从提供的文本中提取关键短语。

6. **数据负载**：`data`变量保存了发送给 API 的指令。负载包含提示词以及其他参数，如`max_tokens`和`temperature`。

7. **API 调用**：使用`requests.post()`方法，携带请求头和数据，调用 API 端点。

8. **响应处理**：将 API 调用返回的响应转换为 JSON 对象。然后检查确保`text`键存在，之后提取并打印数据，同时也包含了错误处理以捕获潜在的错误。

9. **使用示例**：提供了一个示例文本，并使用该示例文本调用了`extract_key_phrases`函数。

## 实体提取的实际示例

让我们看另一个代码示例，用于实体提取。在这个例子中，我们将提取诸如姓名、地点等实体。

```python
import requests

import json

API_KEY = "YOUR_DEEPSEEK_API_KEY"  # 替换为你的实际 API 密钥

API_URL = "YOUR_DEEPSEEK_API_ENDPOINT"  # 替换为你的 API 端点

headers = {

'Authorization': f'Bearer {API_KEY}',

'Content-Type': 'application/json'

}

def extract_entities(text):

"""

从给定文本中提取实体。

参数:

text (str): 要从中提取实体的文本。

返回:

str: 提取的实体或错误消息。

"""

prompt = f"从以下文本中提取实体（姓名、地点、组织）：{text}。"

data = {

'prompt': prompt,

'max_tokens': 250,

'temperature': 0.6

}

try:

response = requests.post(API_URL, headers=headers, data=json.dumps(data))

response.raise_for_status()

response_data = response.json()

if 'text' in response_data:

return response_data['text']

else:

return "错误：API 响应中未找到 'text' 键。"

except requests.exceptions.RequestException as e:

return f"发起 API 请求时出错：{e}"

except json.JSONDecodeError as e:

return f"解码 JSON 响应时出错：{e}"

# 使用示例：

text_to_analyze = """

苹果公司是一家总部位于加利福尼亚州库比蒂诺的美国跨国科技公司。

史蒂夫·乔布斯是联合创始人之一。

"""

extracted_entities = extract_entities(text_to_analyze)

print("Text:\n", text_to_analyze)

print("Entities:\n", extracted_entities)
```

### 实体提取代码的解释

这段代码与关键短语提取代码非常相似。关键区别在于提示词和代码的目的。提示词现在要求模型提取实体，而代码的其余结构保持不变。

### 使用信息提取的个人经验

我经常发现，从大型文档中手动提取信息既耗时又容易出错。使用大语言模型进行信息提取使这个过程更加精简和准确，从而节省了大量的时间和资源。

### 提取信息的实际用途

提取的信息随后可用于各种应用，例如构建数据库、创建索引或总结文档。这也可以用于许多用例，例如改进搜索功能以及构建知识库。

### 指导与过渡

现在，你已经深入理解了如何使用 DeepSeek R1 进行信息提取，这可以为许多不同类型的项目节省大量时间和资源。

## 5.3：项目：创建一个具有简单问答功能的聊天机器人

好了，是时候将我们学到的关于问答和信息提取的所有知识整合起来，构建一个简单的聊天机器人了。我们已经探索了如何从文本中获取答案，以及如何从文本中提取特定信息，现在是时候将所有这些不同的概念结合起来，构建一个完全可工作的聊天机器人了。本节将把我们所有的理论学习转化为一个实用的、可工作的应用。

### 项目的实际价值

这不仅仅是另一个代码示例；它展示了如何构建一个能够以对话格式与用户交互的工具。该项目将展示从正确提示模型到有效解析响应的所有步骤，并为未来构建更复杂的聊天机器人奠定基础。

### 聊天机器人的功能和范围

我们的聊天机器人将是一个简单的基于文本的应用程序，它将接收上下文和用户的问题，然后使用 DeepSeek R1 基于该上下文提供响应。我们将专注于创建一个既简单又健壮的系统，并允许用户以对话方式与其交互。我们还将专注于错误处理，以确保应用程序在特定情况下不会轻易崩溃。

### 代码实现

让我们开始构建。这是我们简单聊天机器人的完整代码实现：

```python
import requests

import json

API_KEY = "YOUR_DEEPSEEK_API_KEY"  # 替换为你的实际 API 密钥

API_URL = "YOUR_DEEPSEEK_API_ENDPOINT"  # 替换为你的 API 端点

headers = {

'Authorization': f'Bearer {API_KEY}',

'Content-Type': 'application/json'

}

def answer_question(context, question):

"""基于提供的上下文回答问题。"""

prompt = f"""使用以下上下文来回答问题。

上下文：{context}

问题：{question}

回答："""

data = {

'prompt': prompt,

'max_tokens': 250,

'temperature': 0.5

}

try:

response = requests.post(API_URL, headers=headers, data=json.dumps(data))

response.raise_for_status()

response_data = response.json()

if 'text' in response_data:

return response_data['text']

else:

return "错误：API 响应中未找到 'text' 键。"

except requests.exceptions.RequestException as e:

return f"发起 API 请求时出错：{e}"

except json.JSONDecodeError as e:

return f"解码 JSON 响应时出错：{e}"

def main()

"""运行聊天机器人的主函数。"""

context = input("输入聊天机器人的上下文：")

while True:

question = input("问我一个问题（或输入 'exit' 退出）：")

if question.lower() == 'exit':

break

answer = answer_question(context, question)

print("回答：", answer)

if __name__ == "__main__":

main()
```

### 代码的逐步解释

1. **导入库**：导入`requests`和`json`库。

2. **API 凭证**：你的 API 密钥和端点的占位符，你需要更新它们。

3. **请求头**：`headers`变量保存了你的 API 密钥和请求的内容类型。

4. **`answer_question`函数**：此函数包含聊天机器人的核心逻辑，它接受`context`和`question`，并向 DeepSeek R1 发起请求。

5. **数据负载**：数据负载保存了提示词以及模型的参数，如`max_tokens`和`temperature`。

6. **API 调用**：然后代码使用`requests.post()`方法调用 API 端点，并处理响应。它包含`try` `except`块来处理任何错误。

7. **`main`函数**：主函数是程序开始的地方。它首先提示用户输入上下文，然后进入一个无限`while`循环，只有当用户输入`exit`时才会中断。接着，它会询问用户一个问题，然后通过调用`answer_question`来提供响应。

8. **主入口点**：代码包含一个`if __name__ == '__main__':`代码块，这是程序开始的地方。

### 构建聊天机器人的个人见解

我一直对聊天机器人及其能力着迷。它们代表了一种与用户互动的绝佳方式，也能以易于使用的方式提供支持和信息。构建这类应用程序的能力是一项宝贵的技能。

### 潜在的改进和定制

这是一个非常基础的聊天机器人，但你可以为它添加更多功能。以下是一些增强聊天机器人的想法：

* 添加上下文持久化：聊天机器人不记得上下文，你可以添加持久化功能来跟踪上下文。
* 添加对话记忆：通过添加先前交互的记忆，这将使聊天机器人能够进行适当的对话。
* 使用向量数据库：你可以添加向量数据库来检索相关文档和信息，而不是手动提供上下文。
* 添加不同类型的响应：聊天机器人目前只回答问题，你可以添加更多功能，如摘要、翻译和其他能力。

### 实用指导与后续步骤

你现在已经成功使用 DeepSeek R1 构建了一个功能性的聊天机器人，这为你创建更复杂的对话式 AI 奠定了非常好的基础。

# 第 6 章：代码生成与辅助

欢迎回来，代码爱好者们！我们已经探讨了文本生成、问答和信息提取。现在，让我们深入探讨一个对开发者来说特别令人兴奋的话题：代码生成与辅助。将本章视为解锁 DeepSeek R1 成为你的编码伙伴的能力，它能够编写代码、补全你的函数，甚至帮助你调试。我们现在将探索如何使用 DeepSeek R1 使你的代码编写过程更加高效。

## 6.1：在 Python 中生成代码片段和函数

好了，让我们深入探讨大语言模型对开发者来说最令人兴奋的应用之一：代码生成。忘掉过去从头开始编写一切的日子；有了 DeepSeek R1，你现在只需一个简单的提示就能生成代码片段甚至整个函数。本节将向你展示如何将 DeepSeek R1 用作你的个人编码助手，能够按需创建 Python 代码。

### 代码生成的实际应用

使用 LLM 生成文本是一回事，但生成代码则完全是另一回事。在本节中，我们将探讨如何使用 DeepSeek R1 生成 Python 代码。你将看到如何获得非常具体的结果，以及如何确保生成的代码正确并遵循良好的编码实践。我们将专注于确保你适应这种新的编码方式。

### 代码生成的过程

生成代码的过程与我们之前所做的非常相似，即你向模型提供一个提示。在这种情况下，你的提示将是编写特定代码的指令。你的提示应该清晰、简洁，并详细说明代码的目的、应使用的编程语言以及任何其他相关指令，以确保模型返回你期望的代码。除了提示之外，你还应该指定`max_tokens`等参数来控制输出长度，以及`temperature`来控制创造性水平。

### 代码生成提示的关键组成部分

你的提示应包含以下关键元素：

* 编程语言：始终明确说明所选的编程语言，例如 Python、JavaScript 或任何其他语言。
* 代码类型：指定你需要的代码类型：是函数、类、特定代码片段、循环等。
* 功能：详细描述你希望代码执行的功能。
* 具体指令：添加你可能有的任何具体指令，例如错误处理、特定变量名或编码风格。

### 实际代码示例

让我们看看实际操作。这是一个使用`requests`库生成简单函数的完整工作代码示例：

```python
import requests
import json

API_KEY = "YOUR_DEEPSEEK_API_KEY"  # 替换为你的实际 API 密钥
API_URL = "YOUR_DEEPSEEK_API_ENDPOINT"  # 替换为你的 API 端点

headers = {
    'Authorization': f'Bearer {API_KEY}',
    'Content-Type': 'application/json'
}

def generate_python_function(prompt):
    """
    根据提供的提示生成 Python 代码。

    参数：
    prompt (str)：发送给 DeepSeek R1 的提示。

    返回：
    str：生成的代码或错误消息。
    """
    data = {
        'prompt': prompt,
        'max_tokens': 250,
        'temperature': 0.6
    }

    try:
        response = requests.post(API_URL, headers=headers, data=json.dumps(data))
        response.raise_for_status()  # 对于错误响应（4xx 或 5xx）引发 HTTPError
        response_data = response.json()
        if 'text' in response_data:
            return response_data['text']
        else:
            return "错误：API 响应中未找到 'text' 键。"
    except requests.exceptions.RequestException as e:
        return f"发起 API 请求时出错：{e}"
    except json.JSONDecodeError as e:
        return f"解码 JSON 响应时出错：{e}"

# 示例用法：
prompt = "编写一个 Python 函数来计算圆的面积，以半径作为参数。"
generated_code = generate_python_function(prompt)
print("生成的代码：\n", generated_code)
```

### 代码的逐步解释

1. **导入库**：导入了`requests`和`json`库。
