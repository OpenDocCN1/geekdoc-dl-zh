
![](img/image_rsrc3K.jpg)

# 引言

- 什么是 AI 聊天机器人？
- 为何要从零开始构建 AI 聊天机器人？
- 项目概述
- 项目目标
- 目标受众

## 第 1 节：项目设置

- 安装必要的库（`NumPy`、`TensorFlow`、`NLTK`、`Flask`）
- 创建 `intents.json` 文件
- 解释 `intents.json` 文件结构（意图、模式、响应）
- 提供一个 `intents.json` 文件示例

## 第 2 节：模型训练

- 加载 `intents.json` 文件
- 数据预处理（分词、词形还原）
- 创建词袋模型
- 训练神经网络模型
- 保存训练好的模型

## 第 3 节：Flask 后端

- 创建 Flask 应用
- 加载训练好的模型
- 定义用于聊天机器人交互的 API 端点
- 实现聊天机器人逻辑（预处理输入、进行预测、返回响应）

## 第 4 节：前端开发

- 创建聊天界面的 HTML 结构
- 实现处理用户输入并将其发送到后端的 JavaScript 逻辑
- 在聊天界面中显示聊天机器人响应
- 添加样式（可选）

# 结论

- 项目回顾
- 潜在的改进与未来方向
- 鼓励进一步探索

**作者：ALI JAHANI**

# 书籍结构提案

## 第 1 章：Python 与 Flask 入门

- Python 编程语言概述
- Flask 框架介绍及其优势
- 搭建开发环境

## 第 2 章：设置 Flask 项目

- 创建并配置 Flask 项目
- 文件与文件夹结构（严格遵循提案结构）
- 编写你的第一个简单 Flask 应用（`app.py`）

## 第 3 章：设计与构建聊天机器人模型

- 解释聊天机器人模型及其组成部分
- 创建 `intents.json` 和 `classes.pkl` 文件
- 使用 Keras 实现模型（`chatbot_model.keras`）
- 保存与加载训练好的模型（`words.pkl` 和 `classes.pkl`）

## 第 4 章：将模型与 Flask 集成

- 将聊天机器人模型连接到 Flask 应用
- 编写 Flask 与模型交互所需的代码（`utils.py`）
- 在 Flask 中实现聊天机器人相关端点

## 第 5 章：设计用户界面

- 设计并实现聊天机器人的 HTML 模板（`index.html`）
- 介绍在 Flask 中使用模板的 Jinja2
- 在项目中使用 CSS 和 JavaScript 进行样式设计

## 第 6 章：测试与调试项目

- 测试与调试 Flask 项目的方法
- 识别并解决常见错误
- 优化代码与模型

## 第 7 章：部署项目

- 在各种服务器上部署 Flask 项目的方法
- 介绍 Docker 及其在部署中的使用

# 章节：创建 `intents.json` 文件

在本节中，我们将讨论如何构建和创建 `intents.json` 文件，该文件对于定义聊天机器人的行为至关重要。此文件包含一个意图列表，每个意图包括若干模式（可能的用户输入）和聊天机器人可以提供的相应响应。

## 理解 `intents.json` 文件

`intents.json` 文件是一个 JSON 格式的文档，它组织了聊天机器人用于理解和响应用户输入的信息。以下是你的 `intents.json` 文件可能的样子示例：

```json
{
  "intents": [
    {
      "tag": "greeting",
      "patterns": ["Hi", "How are you", "Is anyone there?", "Hello", "Good day", "Whats up", "Hey", "greetings"],
      "responses": ["Hello!", "Good to see you again!", "Hi there, how can I help?"],
      "context_set": ""
    },
    {
      "tag": "goodbye",
      "patterns": ["cya", "See you later", "Goodbye", "I am Leaving", "Have a Good day", "bye", "cao", "see ya"],
      "responses": ["Sad to see you go :(", "Talk to you later", "Goodbye!"],
      "context_set": ""
    },
    {
      "tag": "programming",
      "patterns": ["What is progamming?", "What is coding?", "Tell me about programming", "Tell me about coding", "What is software development?"],
      "responses": ["Programming, coding or software development, means writing computer code to automate tasks."],
      "context_set": ""
    },
    {
      "tag": "how",
      "patterns": ["How are you?", "How is your day?", "How do you feel?", "Are you good?"],
      "responses": ["I am fine, thanks for asking!", "I feel great!"],
      "context_set": ""
    },
    {
      "tag": "flask",
      "patterns": ["What is Flask?", "Do you know about Flask?", "Can you tell me something about Flask?", "Explain Flask to me!"],
      "responses": ["Flask is a Python web development framework, which is very simple and minimalistic."],
      "context_set": ""
    }
  ]
}
```

## `intents.json` 文件的关键组成部分

1.  **意图**：每个意图代表一类特定的用户输入及其相应的响应。例如，“greeting”意图处理用户可能说“hello”的各种方式，机器人则相应地做出回应。
2.  **标签**：`tag` 是每个意图的唯一标识符。模型使用它将用户输入（模式）与正确的响应关联起来。
3.  **模式**：`patterns` 列表包含用户可能说的各种短语。这些是聊天机器人模型经过训练以识别的输入。例如，“greeting”意图包括“Hi”、“Hello”和“Good day”等模式。
4.  **响应**：`responses` 列表包含当识别出某个模式时机器人可能给出的回复。聊天机器人会随机选择其中一个响应，以保持交互的多样性和自然性。
5.  **上下文设置**：`context_set` 用于基于上下文的对话处理，机器人的响应可能取决于先前交互的上下文。在此示例中，`context_set` 留空，意味着机器人不跟踪这些意图的上下文。

## `intents.json` 文件在模型中的使用方式

`intents.json` 文件作为聊天机器人模型的训练数据。当模型被训练时，它学习将模式与其各自的标签关联起来。当用户输入一个短语时，模型预测最可能的标签，并从与该标签关联的 `responses` 列表中选择一个合适的响应。

# 章节：编写 Flask 与模型交互所需的代码（`utils.py`）

在本节中，我们将探讨如何创建实用函数，使你的 Flask 应用能够与聊天机器人模型交互。`utils.py` 文件是处理用户输入并根据训练好的模型生成适当响应的核心。

## `utils.py` 的逐步解析

```python
import os
os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'

import random
import json
import pickle
import numpy as np
import nltk
from nltk.stem import WordNetLemmatizer
from tensorflow.keras.models import load_model
```

**解释：**

- **设置 TensorFlow 日志级别**：`os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'` 这行代码抑制了 TensorFlow 的警告信息，确保控制台输出保持简洁并专注于重要信息。
- **导入必要的库**：核心库包括用于自然语言处理的 `nltk`、用于加载序列化 Python 对象的 `pickle`，以及用于加载训练好的聊天机器人模型的 `tensorflow.keras`。此外，脚本中还使用了 `random`、`json` 和 `numpy` 进行各种操作。

## 清理用户输入

```python
def clean_up_sentence(sentence):
    lemmatizer = WordNetLemmatizer()
    sentence_words = nltk.word_tokenize(sentence)
    sentence_words = [lemmatizer.lemmatize(word) for word in sentence_words]
    return sentence_words
```

**解释：**

- **分词与词形还原**：`clean_up_sentence` 函数将用户输入分词为单个单词，然后将每个单词词形还原为其词根形式。词形还原有助于将单词还原为其基本形式或词典形式，从而更好地与训练好的模型进行匹配。

## 将句子转换为词袋

```python
def bag_of_words(sentence):
    words = pickle.load(open('model/words.pkl', 'rb'))
    sentence_words = clean_up_sentence(sentence)
    bag = [0] * len(words)
    for w in sentence_words:
        for i, word in enumerate(words):
            if word == w:
                bag[i] = 1
```




返回 `np.array(bag)`

解释：

● 词袋表示：

`bag_of_words` 函数将清理后的句子转换为词袋（BOW）表示。BOW 是一个包含二进制值（0 或 1）的向量，用于指示训练集中的特定单词是否出现在用户的输入中。

预测意图：

```python
def predict_class(sentence):
    classes = pickle.load(open('model/classes.pkl', 'rb'))
    model = load_model('model/chatbot_model.keras')
    bow = bag_of_words(sentence)
    res = model.predict(np.array([bow]))[0]
    ERROR_THRESHOLD = 0.25
    results = [[i, r] for i, r in enumerate(res) if r > ERROR_THRESHOLD]
    results.sort(key=lambda x: x[1], reverse=True)
    return_list = []
    for r in results:
        return_list.append({'intent': classes[r[0]], 'probability': str(r[1])})
    return return_list
```

解释：

● 加载模型和类别：

`predict_class` 函数加载训练好的聊天机器人模型（`chatbot_model.keras`）和相应的类别标签（`classes.pkl`）。

● 进行预测：

模型根据输入的 BOW 向量预测所有可能类别（意图）的概率分布。只有置信度高于特定阈值（`ERROR_THRESHOLD = 0.25`）的预测才会被考虑，以确保机器人不会给出低置信度的结果。

生成响应：

```python
def get_response(intents_list):
    intents_json = json.load(open('model/intents.json'))
    tag = intents_list[0]['intent']
    list_of_intents = intents_json['intents']
    for i in list_of_intents:
        if i['tag'] == tag:
            result = random.choice(i['responses'])
            break
    return result
```

解释：

● 选择合适的响应：

`get_response` 函数从预测意图对应的可能响应列表中选择一个响应。这是通过将意图标签与 `intents.json` 文件中定义的意图进行匹配来完成的。

● 随机响应：

为了使机器人的行为不那么可预测，会从已识别意图的潜在响应列表中随机选择一个响应。

# 章节：将聊天机器人模型连接到 Flask 应用程序（`app.py`）

在本节中，我们将探讨如何将聊天机器人模型连接到 Flask 应用程序。`app.py` 文件作为 Flask Web 应用程序的主入口点，处理用户请求并提供由聊天机器人模型生成的响应。

### `app.py` 的逐步分解：

```python
from flask import Flask, request, jsonify, render_template
from utils import get_response, predict_class

app = Flask(__name__, template_folder='templates')
```

解释：

● 导入必要的库：

导入 Flask 的 `Flask`、`request`、`jsonify` 和 `render_template` 函数，用于处理路由、HTTP 请求和渲染 HTML 模板。从 `utils.py` 文件导入 `get_response` 和 `predict_class` 函数，以便与聊天机器人模型交互。

● 初始化 Flask 应用程序：

Flask 应用程序使用 `template_folder` 参数初始化为 `templates`，这是存储 HTML 文件（如 `index.html`）的位置。

### 处理主页路由：

```python
@app.route('/')
def index():
    return render_template('index.html')
```

解释：

● 渲染主页：

`/` 路由通过渲染 `templates` 文件夹中的 `index.html` 文件来提供 Web 应用程序的主页。此文件是用户可以与聊天机器人交互的前端界面。

### 处理聊天机器人消息：

```python
@app.route('/handle_message', methods=['POST'])
def handle_message():
    message = request.json['message']
    intents_list = predict_class(message)
    response = get_response(intents_list)
    return jsonify({'response': response})
```

解释：

● 处理 POST 请求：

`/handle_message` 路由设置为处理 POST 请求。当用户向聊天机器人发送消息时，消息作为带有 `message` 键的 JSON 对象发送。

● 预测意图：

使用用户的消息调用 `predict_class` 函数来预测意图。然后将预测的意图传递给 `get_response` 函数，该函数生成适当的响应。

● 返回响应：

聊天机器人生成的响应使用 `jsonify` 作为 JSON 对象返回。然后将此 JSON 响应发送回前端，以便显示给用户。

### 运行 Flask 应用程序：

```python
if __name__ == '__main__':
    app.run(host='0.0.0.0', debug=True)
```

解释：

● 启动 Flask 服务器：

`app.run()` 函数启动 Flask Web 服务器。`host='0.0.0.0'` 参数使服务器可以从任何 IP 地址访问，`debug=True` 参数启用调试模式，该模式提供详细的错误信息，并在检测到代码更改时自动重启服务器。

## 你的项目最终结构可能如下所示

![](img/image_rsrc3M.jpg)

感谢阅读本书，如果你对每个章节有任何问题，可以通过我的 Telegram 账户 @satreyek 用户名告诉我。

