
以下小节包含基于 Python 的代码示例，执行各种任务以从 OpenAI 获取响应。如果你还没有这样做，请导航到你的账户，并遵循创建密钥的说明，该密钥将用作环境变量`OPENAI_API_KEY`的值。

## `OPENAI_API_KEY`环境变量

OpenAI API 端点需要身份验证，这涉及到指定与你 OpenAI 账户关联的 API 密钥的值。具体来说，确保你在运行 Python 代码的命令行中导出变量`OPENAI_API_KEY`的值，如下所示：

```py
export OPENAI_API_KEY="your-api-key"
```

如果你没有执行前面的步骤，当你运行 Python 代码时，你将看到以下错误：

```py
'Authorization': 'Bearer ' + apiKey
TypeError: can only concatenate str (not
"NoneType") to str
```

## OpenAI 中可用的引擎列表

列表 8.1 显示了`engine_list.py`的内容，该内容显示了 GPT-3 中可用的引擎列表。

*列表 8.1: engine_list.py*

```py
import requests
import os

# export OPENAI_API_KEY in the environment:
open_apikey = os.environ.get("OPENAI_API_KEY")
headers     = { 'Authorization': 'Bearer ' + open_
apikey }
openai_url  = "https://api.openai.com/v1/engines"
api_result  = requests.get(openai_url,
headers=headers)
data_str = api_result.json()
data_dict = dict(data_str)
data_list = data_dict['data']

for item in data_list:
  print("Item type:",item['object'], " engine_
id:",item['id'])
```

列表 8.1 以两个导入语句开始，然后使用环境变量`OPENAI_API_KEY`的值初始化`open_apikey`，该值指定了你创建在 OpenAI 账户中的密钥值。

接下来，变量`headers`被初始化为一个包含你的密钥字符串，随后是分配给`openai_url`变量的 OpenAI URL 的字符串。然后，变量`api_result`使用`headers`变量的结果初始化，该结果是通过调用`requests.get()`得到的。

列表 8.1 的下一部分初始化了变量`data_str`、`data_dict`和`data_list`，分别使用 JSON 字符串、字典和字典键的值。列表 8.1 的最后一部分是一个循环，它遍历`data_list`中的项目，并显示每个项目的`object`和`id`属性的值。运行列表 8.1 中的代码，你将看到类似于以下内容的输出：

```py
Item type: engine engine_id: text-davinci-
insert-001
Item type: engine  engine_id: babbage-similarity
Item type: engine  engine_id: babbage-search-
document
Item type: engine  engine_id: ada-similarity
Item type: engine  engine_id: text-ada-001
Item type: engine  engine_id: curie-search-document
Item type: engine  engine_id: text-davinci-edit-001
Item type: engine  engine_id: code-search-babbage-
code-001
Item type: engine  engine_id: code-davinci-edit-001
Item type: engine  engine_id: text-babbage-001
Item type: engine  engine_id: text-search-davinci-
doc-001
Item type: engine  engine_id: code-search-ada-
text-001
Item type: engine  engine_id: text-search-curie-
query-001
Item type: engine  engine_id: text-similarity-
davinci-001
Item type: engine  engine_id: text-curie-001
Item type: engine  engine_id: curie-similarity
Item type: engine  engine_id: text-search-curie-
doc-001
Item type: engine  engine_id: ada-code-search-text
Item type: engine  engine_id: text-search-ada-
query-001
Item type: engine  engine_id: ada-search-document
Item type: engine  engine_id: text-search-davinci-
query-001
Item type: engine  engine_id: davinci-search-query
Item type: engine  engine_id: curie-search-query
Item type: engine  engine_id: babbage-code-search-
code
Item type: engine  engine_id: text-similarity-
ada-001
Item type: engine  engine_id: text-similarity-
babbage-001
Item type: engine  engine_id: curie
Item type: engine  engine_id: code-search-babbage-
text-001
Item type: engine  engine_id: text-search-babbage-
query-001
Item type: engine  engine_id: text-davinci-001
Item type: engine  engine_id: davinci-instruct-beta
Item type: engine  engine_id: babbage-code-search-
text
Item type: engine  engine_id: text-similarity-
curie-001
Item type: engine  engine_id: davinci
Item type: engine  engine_id: ada
Item type: engine  engine_id: code-search-ada-
code-001
Item type: engine  engine_id: davinci-search-
document
Item type: engine  engine_id: babbage
Item type: engine  engine_id: text-search-babbage-
doc-001
Item type: engine  engine_id: text-davinci-002
Item type: engine  engine_id: text-search-ada-
doc-001
Item type: engine  engine_id: ada-search-query
Item type: engine  engine_id: ada-code-search-code
Item type: engine  engine_id: curie-instruct-beta
Item type: engine  engine_id: text-davinci-
insert-002
Item type: engine  engine_id: davinci-similarity
Item type: engine  engine_id: babbage-search-query
Item type: engine  engine_id: curie-similarity-fast
```

## 语言检测

列表 8.2 显示了`language_detection.py`的内容，该内容用于检测输入字符串的语言。

*列表 8.2: language_detection.py*

```py
import requests
import os
import json

headers = {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer ' + os.environ.
get("OPENAI_API_KEY")
}

openai_url = "https://api.openai.com/v1/
classifications"

sample_strings = [
    ["Hello, explain the antideluvian effluvium",
"English"],
    ["", "Japanese"],
    ["Bonjour, il faut fatiguer la salade, n'est-ce
pas?","French"]
]

params = {
    "query": "Qu'est-ce qu'il se passe
maintenant?",
    "examples": sample_strings,
    "model": "curie"
}

result = requests.post(openai_url, headers=headers,
data=json.dumps(params))

print("QUERY:   ",params["query"])
print('LANGUAGE: '+result.json()["label"])
```

列表 8.2 以几个导入语句开始，然后使用环境变量`OPENAI_API_KEY`的值初始化变量`headers`，其中包含`OPENAI_API_KEY`的值。

列表 8.2 的下一部分初始化变量`openai_url`以引用 OpenAI 的`curie`引擎，然后初始化变量`sample_strings`，包含三个英文、日语和法语的句子。此外，变量`params`使用查询、示例和模型及其给定值初始化。

现在，变量`result`使用调用`post()`方法返回的数据初始化，之后两个`print()`语句显示查询和语言。运行列表 8.2 中的代码，你将看到类似于以下输出的结果：

```py
QUERY:    Qu'est-ce qu'il se passe maintenant?
LANGUAGE: French
```

## 开放 AI 的文本生成

列表 8.3 显示了`completions.py`的内容，该文件展示了给定提示的 GPT-3 的响应。

*列表 8.3: completion.py*

```py
import requests
import os
import json

apiKey = os.environ.get("OPENAI_API_KEY")

headers = {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer ' + apiKey
}

data = json.dumps({
    "prompt": "Before the antideluvian effluvium",
    "max_tokens": 100
})

url = 'https://api.openai.com/v1/engines/davinci/
completions'
result = requests.post(url, headers=headers,
data=data)

the_prompt = json.loads(data)["prompt"]
completion = result.json()["choices"][0]["text"]
print("PROMPT:  ",the_prompt)
print("RESPONSE:",the_prompt,completion)
```

列表 8.3 以几个导入语句开始，然后使用环境变量`OPENAI_API_KEY`的值初始化`apiKey`，该值指定了你创建在 OpenAI 账户中的密钥值。接下来，变量`headers`初始化为包含`apiKey`的值，然后是初始化为基于 JSON 字符串的变量`data`。

列表 8.3 的下一段代码初始化变量`url`以引用 OpenAI 的 Davinci 引擎，然后使用`post()`方法的返回结果初始化变量`result`。此外，变量`the_prompt`和`completion`使用以下代码块初始化：

```py
the_prompt = json.loads(data)["prompt"]
completion = result.json()["choices"][0]["text"]
```

列表 8.3 的最后一部分打印了变量`the_prompt`和`completion`的值。运行列表 8.3，你将看到类似于以下输出（注意，它是不完整的）：

```py
PROMPT: Before the antideluvian effluvium
RESPONSE: Before the antideluvian effluvium , eons
upon eons ago, vampires, werewolves, and shifters
cohabited the earth with witches, humans, elves
and the Faerie. Their paradigm dictated that human
was prey and vampire, werewolf, and shifter were
predator.

But their paradigm had shifted. Vampires, shifters,
and werewolves, once the rock-solid leaders of the
group, were now the dilapidated remnants of once
majestic empires. In their place, witches and elves
took the
```

## 开放 AI 的`Completion()` API

前一节向你展示了如何通过提示获得补全内容，本节将展示如何通过 OpenAI 的`Completion` API 来实现。

列表 8.4 显示了`gpt3_comments.py`的内容，该文件从一组输入单词生成回复。

*列表 8.4: gpt3_comments.py*

```py
import os
import openai

words = ["pizza", "beer", "squid", "pineapples"]
for input in words:
  result = openai.Completion.create(
    engine="text-davinci-002",
    prompt=f"Write something interesting that
contains the words '{input}'",
    max_tokens=50, temperature = 0.3, n = 1,
echo = True
  )

  qna = result.to_dict()['choices'][0]['text']
  print("input:",input)
  print("prompt and answer:")
  print(qna)
  print("-------------------------------\n")
```

列表 8.2 以一个导入语句开始，然后初始化 Python 列表`words`为一个单词列表。列表 8.2 的下一段代码是一个循环，通过指定引擎、提示、最大令牌数、温度、`n`和`echo`参数来调用`openai.Completion.create()`方法。尝试调整它们的值，例如引擎，它访问四个引擎之一，以及温度，它决定了下一个令牌选择的随机性（较小的值随机性较低，较大的值随机性较高）。

在每次调用`openai.Completion.create()`之后，循环初始化变量`qna`为一个基于`choices`和`text`属性的 Python 字典。循环的底部部分显示了变量`input`和`qna`的值。运行列表 8.4 中的代码，你将看到类似于以下输出的结果：
