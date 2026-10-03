
# 创建基于交互式命令行的助手

我们可以通过添加并试验`frequency_penalty`和`presence_penalty`参数来测试一些其他变体。

## 创建一个基于交互式命令行的助手

我们的目标是开发一个命令行工具，可以通过对话协助我们处理 Linux 命令。

让我们从这个示例开始：

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 messages = [
 6   {
 7     "role": "system",
 8     "content": 
 9       "你是一个智能助手。"
10   },
11   {
12     "role": "user",
13     "content": 
14       "列出当前目录中的所有文件。"
15   },
16   {
17     "role": "assistant",
18     "content": 
19       "ls -l"
20   },
21   {
22     "role": "user",
23     "content":       
24       "列出当前目录中的所有文件，包括隐藏文件。"
25   },
26   {
27     "role": "assistant",
28     "content": 
29       "ls -la"
30   },
31   {
32     "role": "user",
33     "content": 
34       "删除当前目录中的所有文件。"
35   },
36   {
37     "role": "assistant",
38     "content": 
39       "rm *"
40   },
41   {
42     "role": "user",
43     "content": 
44       "统计文件 'test.txt' 中单词 'sun' 出现的次数。"
45   },
46   {
47     "role": "assistant",
48     "content": 
49       "grep -o 'sun' test.txt | wc -l"
50   },
51   {
52     "role": "user",
53     "content": 
54       "统计当前目录中的文件数量。"
55   }
56 ]
57 
58 response = client.chat.completions.create(
59     model=model,
60     messages=messages,
61     max_tokens=200,
62     temperature=0,
63 )
64 
65 output = response.choices[0].message.content.strip()
66 print(output)
67 EOF
```

我们需要模型提供确定性的响应，这就是为什么我们使用值为 0 的`temperature`参数。我们还通过使用`max_tokens`参数为模型提供了足够的令牌来生成输出。

模型（对最新提示词“统计当前目录中的文件数量。”）提供的答案应该是：

```
1 ls -l | wc -l
```

我们将使用 [click](https://click.palletsprojects.com/)（CLI 创建工具包），这是一个用最少代码创建命令行界面的 Python 包。这将使我们的程序更具交互性。

首先，在激活虚拟开发环境后安装 Python 包：

```
1 workon openaigptforpythondevelopers
2 pip install click==8.1.3
```

现在让我们开始使用 click 来创建我们的 CLI。

```
cat > src/app.py << EOF
from api import client
import click

model = "gpt-4"

base_messages = [
  {
    "role": "system",
    "content": 
      "你是一个智能助手。"
  },
  {
    "role": "user",
    "content": 
      "列出当前目录下的所有文件。"
  },
  {
    "role": "assistant",
    "content": 
      "ls -l"
  },
  {
    "role": "user",
    "content": 
      "列出当前目录下的所有文件，包括隐藏文件。"
  },
  {
    "role": "assistant",
    "content": 
      "ls -la"
  },
  {
    "role": "user",
    "content": 
      "删除当前目录下的所有文件。"
  },
  {
    "role": "assistant",
    "content": 
      "rm *"
  },
  {
    "role": "user",
    "content": 
      "统计文件 'test.txt' 中单词 'sun' 出现的次数。"
  },
  {
    "role": "assistant",
    "content": 
      "grep -o 'sun' test.txt | wc -l"
  },
]

while True:
    messages = base_messages.copy()

    # 读取用户输入
    request = input(
      click.style(
        "输入: ", 
        fg="green"
      )
    )
    
    # 将用户输入添加到消息列表中
    messages.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # 将消息发送给 API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=0,        
    )
    
    # 从响应中获取命令
    command = response.choices[0].message.content.strip()    

    # 以美观的方式打印命令
    click.echo(
      click.style(
        "输出: ", fg="yellow"
      ) + command
    )
    click.echo()
EOF
```

我们使用了相同的提示词。唯一的改变是在一个无限`while`循环中添加了`click`。当运行`app.py`时，我们的程序会请求输入（`request`），然后将其插入提示词并传递给 API。

在程序的最后，`click`会打印结果。最后的`click.echo()`会打印一个空行。

以下文本展示了用户和助手之间的对话：

```
输入: 在主文件夹及其子文件夹中查找所有以 "learn_" 开头的文件
输出: find ~/ -name "learn_*"

输入: 显示 CPU 架构
输出: uname -m

输入: 仅列出 /home/user/my_project 目录中的隐藏文件
输出: ls -d /home/user/my_project/.*
```

让我们实现一个退出命令：我们希望当用户输入`exit`或`quit`时退出程序。我们可以通过在`while`循环中添加以下代码来实现：

```python
# app.py
# ...
while True:
    # ...
    if request.lower() in ["exit", "quit"]:
        break    
    # ...
```

最后，我们想添加执行模型生成的命令的能力。以下是实现方法：

```
cat > src/app.py << EOF
from api import client
import click
import os

model = "gpt-4"
base_messages = [
  {
    "role": "system",
    "content": 
      "你是一个智能助手。"
  },
  {
    "role": "user",
    "content": 
      "列出当前目录下的所有文件。"
  },
  {
    "role": "assistant",
    "content": 
      "ls -l"
  },
  {
    "role": "user",
    "content": 
      "列出当前目录下的所有文件，包括隐藏文件。"
  },
  {
    "role": "assistant",
    "content": 
      "ls -la"
  },
  {
    "role": "user",
    "content": 
      "删除当前目录下的所有文件。"
  },
  {
    "role": "assistant",
    "content": 
      "rm *"
  },
  {
    "role": "user",
    "content": 
      "统计文件 'test.txt' 中单词 'sun' 出现的次数。"
  },
  {
    "role": "assistant",
    "content": 
      "grep -o 'sun' test.txt | wc -l"
  },
]

while True:
    messages = base_messages.copy()

    # 读取用户输入
    request = input(
      click.style(
        "输入 (输入 'exit' 退出): ", 
        fg="green"
      )
    )
    
    if request.lower() in ["exit", "quit"]:
        break    

    # 将用户输入添加到消息列表中
    messages.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # 将消息发送给 API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=0,        
    )
    
    # 从响应中获取命令
    command = response.choices[0].message.content.strip()    

    # 以美观的方式打印命令
    click.echo(
      click.style(
        "输出: ", 
        fg="yellow"
      ) + command
    )
    
    # 询问用户是否要执行该命令
    click.echo(
      click.style(
        "执行? (y/n): ", 
        fg="yellow"), 
        nl=False
    )
    # 读取用户输入
    choice = input()
    
    # 如果用户想要执行该命令，则执行它
    if choice == "y":
      os.system(command)
    elif choice == "n":
      continue
    else:
      click.echo(
        click.style(
          "无效的选择。请输入 'y' 或 'n'。", 
          fg="red"
        )
      )
    
    click.echo()
EOF
```

现在，如果你执行`python app.py`，你将看到你的代码询问是否要执行该命令：

```
输入 (输入 'exit' 退出): 列出 /tmp 中的所有文件
输出: ls /tmp
执行? (y/n): y
<此处显示 /tmp/ 中的文件>

输入 (输入 'exit' 退出): 列出 /tmp 中的所有文件
输出: ls /tmp
执行? (y/n): cool
无效的选择。请输入 'y' 或 'n'。
```

> ⚠️ 如果你不熟悉 Linux，请在执行命令时小心。你可以在安全的沙箱环境中（如虚拟机或容器）测试代码，以避免在意外执行有害命令时对系统造成任何损害。

我们也可以测试`os.system(command)`的输出，并在无法执行命令时显示错误。

# 接下来是什么？

Chat Completions API 结果的有效性从根本上受到我们所采用参数的影响。然而，这并非决定操作质量的唯一因素。事实上，提示词的质量、所使用的示例集、编码和问题解决中应用的方法论，以及用户的巧妙思考，都在塑造结果质量方面发挥着重要作用。

因此，投入时间来构思手头的问题并确定最有效的解决策略至关重要。这需要对问题有深刻的理解、深思熟虑的方法以及创新的思维方式。此外，还应仔细考虑提示词的构建和示例的选择。

一个有效的策略是想象将问题及其解决方案向人类进行解释。这有助于确保提示词和示例清晰、简洁且实用。此外，向模型提供期望输出的示例也会有所帮助。这可以引导模型并帮助它理解对它的期望。

此外，实验在获得更好结果方面扮演着重要角色。尝试各种参数、方法论、提示词和示例，并根据反馈和结果对其进行迭代，这既重要又必要。这个迭代过程可以带来持续改进，并最终获得最佳可能的结果。

此外，采用正确的提示词工程技术对于实现最佳结果至关重要。根据用例选择合适的技术，可以极大地影响模型的有效性。实际上，提示词工程不能被称为“一门精确科学”，因为它需要大量的试错才能获得最佳结果。然而，根据用例和你所使用的大型语言模型，存在一些最佳实践、经验法则、经过验证的方法，偶尔还有一些技巧和窍门，可以帮助改善结果。

少样本学习、零样本学习和通用知识提示词并非仅有的突出提示词工程技术。其他技术还包括思维链、零样本思维链、自动思维链、自一致性、迁移学习、ReAct 等。每种技术都有其自身的优点和缺点。

如果你对这个领域感兴趣，我的指南《[面向开发者的大型语言模型提示词工程：释放大型语言模型潜力的艺术与科学](https://www.google.com/search?q=LLM+Prompt+Engineering+For+Developers:+The+Art+and+Science+of+Unlocking+LLMs&oq=LLM+Prompt+Engineering+For+Developers%3A+The+Art+and+Science+of+Unlocking+LLMs)》提供了对这些技术的深入解释。

# 嵌入

## 什么是嵌入？
