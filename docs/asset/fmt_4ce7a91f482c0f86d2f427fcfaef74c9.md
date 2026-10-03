
正如第 1 章所讨论的，OpenAI 建议使用 InstructGPT 系列，而不是原始的基于 GPT-3 的模型。这些模型在 API 中仍以 `davinci`、`curie`、`babbage` 和 `ada` 的名称提供。鉴于如第 1 章所述，这些模型可能提供奇怪、错误和误导性的答案，建议谨慎使用。然而，这些模型仍然被使用，因为它们是唯一可以通过微调来适应你数据的模型。在撰写本文时，OpenAI 已宣布将在 2024 年提供对 GPT-3.5 Turbo 和 GPT-4 的微调支持。

> 在第 1 章中介绍的 SFT 模型（经过监督微调阶段但未经 RLHF 阶段），也可在 API 中以 `davinci-instruct-beta` 的名称使用。

### 使用 OpenAI Playground 试用 GPT 模型

无需编码，直接测试 OpenAI 提供的不同语言模型的一个绝佳方式是使用 OpenAI Playground，这是一个基于网络的平台，允许你针对特定任务快速测试 OpenAI 提供的各种大语言模型。Playground 让你编写提示、选择模型，并轻松查看生成的输出。

以下是访问 Playground 的方法：

1. 导航到 OpenAI 主页，点击“开发者”，然后点击“概述”。
2. 如果你已有账户但未登录，请点击屏幕右上角的“登录”。如果你没有 OpenAI 账户，则需要创建一个才能使用 Playground 和大多数 OpenAI 功能。点击屏幕右上角的“注册”。请注意，由于 Playground 和 API 需要付费，你需要提供一种支付方式。

## 入门：OpenAI Python 库

在本节中，我们将重点介绍如何在一个小型 Python 脚本中使用 API 密钥，并使用这个 OpenAI API 进行我们的首次测试。OpenAI 将 GPT-4 和 ChatGPT 作为一项服务提供。这意味着用户无法直接访问模型的代码，也无法在自己的服务器上运行模型。然而，OpenAI 负责管理其模型的部署和运行，用户只要有账户和一个密钥就可以调用这些模型。在完成以下步骤之前，请确保您已登录 [OpenAI 网页](https://platform.openai.com/)。

3. 登录后，您会在网页左上方看到加入 Playground 的链接。点击该链接，您应该会看到类似图 2-2 的界面。

ChatGPT Plus 选项与使用 API 或 Playground 是相互独立的。如果您订阅了 ChatGPT Plus 服务，使用 API 和 Playground 仍会被收费。

界面中央的主要空白区域是用于输入您的消息。编写好消息后，点击 Submit，模型会为您的消息生成一个补全。在图 2-2 的示例中，我们输入了“正如笛卡尔所说，我思故”，点击 Submit 后，模型用“我在”补全了我们的输入。

每次点击 Submit，您的 OpenAI 账户都会因使用而产生费用。我们将在本章后面提供有关价格的更多信息，但作为一个例子，这次补全花费了将近 $0.0002。

界面周围有许多选项。让我们从底部开始看。Submit 按钮的右边是一个撤销按钮 [在图中标记为 (A)]，它会删除最后生成的文本。在我们的例子中，它会删除“我在”。接下来是重新生成按钮 [标记为 (B)]，它会重新生成刚刚被删除的文本。再后面是历史记录按钮 [标记为 (C)]，它包含了您过去 30 天的所有请求。请注意，一旦进入历史记录菜单，如有隐私方面的需要，可以轻松删除请求。

屏幕右侧的选项面板提供了与界面和所选模型相关的各种设置。我们这里只解释其中一部分；其他选项将在本书后面介绍。右侧的第一个下拉列表是模式列表 [标记为 (D)]。在撰写本书时，可用的模式有 Chat（默认）、Complete 和 Edit。

在本书撰写时，Complete 和 Edit 模式已被标记为遗留模式，并可能在 2024 年 1 月消失。

如前所述，在 Playground 的默认模式下，语言模型会力求无缝地补全用户的输入提示。

图 2-3 展示了在 Chat 模式下使用 Playground 的一个示例。屏幕左侧是系统窗格 [标记为 (E)]。在这里，您可以描述聊天系统应如何表现。例如，在图 2-3 中，我们要求它成为一个喜欢猫的、乐于助人的助手。我们还要求它只谈论猫并给出简短的回答。设置这些参数后产生的对话显示在屏幕中央。

如果您想与系统继续对话，请点击“Add message”[(F)]，输入您的消息，然后点击 Submit [(G)]。也可以在右侧定义模型 [(H)]；这里我们使用 GPT-4。请注意，并非所有模式都支持所有模型。例如，Chat 模式下仅提供 GPT-4 和 GPT-3.5 Turbo。

Playground 中另一个可用的模式是 Edit。如图 2-4 所示，在此模式下，您提供一些文本 [(I)] 和指令 [(J)]，模型将尝试相应地修改文本。在这个例子中，提供了一段描述一个年轻人要去旅行的文本。指令要求将文本的主体改为一位老妇人，可以看到结果遵守了指令 [(K)]。

在 Playground 界面的右侧，模式下拉列表下方是模型下拉列表 [(L)]。正如您已经看到的，这是您选择 LLM 的地方。下拉列表中可用的模型取决于所选的模式。模型下拉列表下方是参数，例如 Temperature [(M)]，它们定义了模型的行为。我们不会在这里深入探讨这些参数的细节。当我们详细研究这些不同模型的工作原理时，大多数参数都会被探讨到。

屏幕顶部是“加载预设”下拉列表 [(N)] 和四个按钮。在图 2-2 中，我们使用 LLM 补全了句子“正如笛卡尔所说，我思故”，但通过使用合适的提示，也可以让模型执行特定的任务。图 2-5 展示了模型可以执行的一些常见任务列表，以及一个预设示例。

应该注意的是，所提供的预设不仅定义了提示，还定义了屏幕右侧的一些选项。例如，如果您点击 Grammatical Standard English，您将在主窗口中看到图 2-6 所示的提示。

如果您点击 Submit，您将获得以下响应：“She did not go to the market.” 您可以使用下拉列表中提出的提示作为起点，但您总是需要修改它们以适应您的问题。OpenAI 还提供了一份针对不同任务的[完整示例列表](https://github.com/openai/openai-cookbook/blob/main/examples/api_applications.ipynb)。在**图 2-4** 中，“加载预设”下拉列表旁边是保存按钮 [(O)]。假设您已经为您的任务定义了一个有价值的提示，并为其配置了模型和参数，您希望以后能在 Playground 中轻松重用它。这个保存按钮会将 Playground 的当前状态保存为一个预设。您可以为预设命名和添加描述，保存后，您的预设将出现在“加载预设”下拉列表中。界面顶部倒数第二个按钮是“查看代码”[(P)]。它提供了在脚本中直接运行您在 Playground 中测试的代码。您可以请求 Python、Node.js 或 cURL 代码，以便在 Linux 终端中直接与 OpenAI 远程服务器交互。如果请求我们示例“正如笛卡尔所说，我思故”的 Python 代码，我们会得到以下内容：

```python
import openai
openai.api_key = os.getenv("OPENAI_API_KEY")
response = openai.Completion.create(
    model="text-davinci-003",
    prompt="As Descartes said, I think therefore",
    temperature=0.7,
    max_tokens=3,
    top_p=1,
    frequency_penalty=0,
    presence_penalty=0,
)
```

现在您了解了如何在不编写代码的情况下使用 Playground 测试 OpenAI 语言模型，接下来我们讨论如何获取和管理用于 OpenAI 服务的 API 密钥。

### OpenAI 访问和 API 密钥

OpenAI 要求您拥有一个 API 密钥才能使用其服务。这个密钥有两个用途：

- 它赋予您调用 API 方法的权限。
- 它将您的 API 调用与您的账户关联起来，用于计费。

您必须拥有此密钥才能从您的应用程序调用 OpenAI 服务。要获取密钥，请导航到 OpenAI 平台页面。在右上角，点击您的账户名称，然后点击“查看 API 密钥”，如图 2-7 所示。

*图 2-7. OpenAI 菜单，用于选择“查看 API 密钥”*

当您在“API 密钥”页面时，点击“创建新的密钥”，并复制您的密钥。该密钥是一个以 `sk-` 开头的长字符串。

> 请妥善保管此密钥，因为它直接与您的账户关联，密钥被盗可能会导致不必要的费用。

拿到密钥后，最佳实践是将其导出为环境变量。这将允许您的应用程序访问密钥，而无需将其直接写在代码中。具体操作如下。

对于 Linux 或 Mac：

```
# 为当前会话设置环境变量 OPENAI_API_KEY
export OPENAI_API_KEY=sk-(...)
# 检查环境变量是否已设置
echo $OPENAI_API_KEY
```

对于 Windows：

```
# 为当前会话设置环境变量 OPENAI_API_KEY
set OPENAI_API_KEY=sk-(...)
# 检查环境变量是否已设置
echo %OPENAI_API_KEY%
```

前面的代码片段将设置一个环境变量，使你的密钥可供从同一 Shell 会话启动的其他进程使用。对于 Linux 系统，也可以将此代码直接添加到你的 `.bashrc` 文件中。这将允许你在所有 Shell 会话中访问你的环境变量。当然，不要在你推送到公共仓库的代码中包含这些命令行。

要在 Windows 11 中永久添加/更改环境变量，请同时按下 Windows 键和 R 键以打开“运行程序或文件”窗口。在此窗口中，输入 `sysdm.cpl` 以转到“系统属性”面板。然后单击“高级”选项卡，再单击“环境变量”按钮。在出现的屏幕上，你可以添加一个新的环境变量，并填入你的 OpenAI 密钥。

![](img/e139a42d67cc1deac49105742b54f859_46_0.png)

OpenAI 提供了一个关于 [API 密钥安全](https://platform.openai.com/docs/api-keys)的详细页面。

现在你已经拥有了密钥，是时候使用 OpenAI API 编写你的第一个 "Hello World" 程序了。

## "Hello World" 示例

本节展示使用 OpenAI Python 库编写的首批代码行。我们将从一个经典的 "Hello World" 示例开始，以了解 OpenAI 如何提供其服务。

使用 `pip` 安装 Python 库：

```
pip install openai
```

接下来，在 Python 中访问 OpenAI API：

```
import openai
# 调用 openai ChatCompletion 端点
response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",
    messages=[{"role": "user", "content": "Hello World!"}],
)
# 提取响应
print(response["choices"][0]["message"]["content"])
```

你将看到以下输出：

```
Hello there! How may I assist you today?
```

恭喜！你刚刚使用 OpenAI Python 库编写了你的第一个程序。接下来，让我们详细了解一下如何使用这个库。

OpenAI Python 库还提供了一个命令行工具。以下在终端中运行的代码，等同于执行前面的 "Hello World" 示例：

![](img/e139a42d67cc1deac49105742b54f859_47_0.png)

```
openai api chat_completions.create -m gpt-3.5-turbo \
    -g user "Hello world"
```

也可以通过 HTTP 请求或官方 Node.js 库，以及社区维护的其他库与 OpenAI API 进行交互。

正如你可能注意到的，代码片段没有明确提到 OpenAI API 密钥。这是因为 OpenAI 库被设计为自动查找名为 `OPENAI_API_KEY` 的环境变量。或者，你可以通过以下代码将 `openai` 模块指向一个包含密钥的文件：

```
# 从文件加载 API 密钥
openai.api_key_path = <PATH>
```

或者，你可以使用以下方法在代码中手动设置 API 密钥：

```
# 加载 API 密钥
openai.api_key = os.getenv("OPENAI_API_KEY")
```

我们的建议是遵循环境变量的普遍惯例：将密钥存储在 `.env` 文件中，该文件已在 `.gitignore` 文件中从源代码管理中排除。在 Python 中，你可以运行 `load_dotenv` 函数来加载环境变量，然后导入 `openai` 库：

```
from dotenv import load_dotenv
load_dotenv()
import openai
```

重要的是在加载 `.env` 文件之后再声明 `import openai`；否则，OpenAI 的设置将无法正确应用。

现在我们已经介绍了 ChatGPT 和 GPT-4 的基本概念，我们可以继续了解它们的使用细节。

## 使用 ChatGPT 和 GPT-4

本节讨论如何使用 OpenAI Python 库来使用 ChatGPT 和 GPT-4 背后的运行模型。

在撰写本文时，GPT 3.5 Turbo 是最便宜且功能最多样的模型。因此，它也是大多数用例的最佳选择。以下是其用法示例：

```
import openai
# 对于 GPT 3.5 Turbo，端点是 ChatCompletion
openai.ChatCompletion.create(
    # 对于 GPT 3.5 Turbo，模型是 "gpt-3.5-turbo"
    model="gpt-3.5-turbo",
    # 对话以消息列表形式呈现。
    messages=[
        {"role": "system", "content": "You are a helpful teacher."},
        {
            "role": "user",
            "content": "Are there other measures than time complexity for an algorithm?",
        },
        {
            "role": "assistant",
            "content": "Yes, there are other measures besides time complexity for an algorithm, such as space complexity.",
        },
        {"role": "user", "content": "What is it?"},
    ],
)
```

在前面的示例中，我们使用了最少数量的参数——即用于预测的大型语言模型和输入消息。如你所见，输入消息中的对话格式允许向模型发送多个交换轮次。请注意，API 不会在其上下文中存储之前的消息。问题 "What is it?" 指的是之前的回答，并且只有在模型知道这个回答的情况下才有意义。每次必须发送整个对话以模拟聊天会话。我们将在下一节进一步讨论这一点。

GPT 3.5 Turbo 和 GPT-4 模型是为聊天会话优化的，但这并非强制。这两个模型都可以用于多轮对话和单轮任务。如果你指定一个要求完成的提示，它们在传统的完成任务中也表现良好。

ChatGPT 和 GPT-4 使用相同的端点：`openai.ChatCompletion`。更改模型 ID 允许开发人员在 GPT-3.5 Turbo 和 GPT-4 之间切换，而无需任何其他代码更改。

## Chat Completion 端点的输入选项

让我们更详细地了解如何使用 `openai.ChatCompletion` 端点及其 `create` 方法。

![](img/e139a42d67cc1deac49105742b54f859_49_0.png)

`create` 方法允许用户调用 OpenAI 模型。还有其他方法可用，但对于与模型交互没有太大帮助。你可以在 OpenAI 的 GitHub [Python 库仓库](https://github.com/openai/openai-python)上访问 Python 库代码。

### 必需的输入参数

`openai.ChatCompletion` 端点及其 `create` 方法有几个输入参数，但只有两个是必需的，如表 2-1 所述。

**表 2-1. 必需的输入参数**

| 字段名 | 类型 | 描述 |
|---|---|---|
| `model` | 字符串 | 要使用的模型的 ID。目前，可用的模型有 `gpt-4`、`gpt-4-0613`、`gpt-4-32k`、`gpt-4-32k-0613`、`gpt-3.5-turbo`、`gpt-3.5-turbo-0613`、`gpt-3.5-turbo-16k` 和 `gpt-3.5-turbo-16k-0613`。可以通过 OpenAI 提供的另一个端点和方法 `openai.Model.list()` 获取可用模型列表。请注意，并非所有可用模型都与 `openai.ChatCompletion` 端点兼容。 |
| `messages` | 数组 | 表示对话的消息对象数组。消息对象有两个属性：`role`（可能的值为 `system`、`user` 和 `assistant`）和 `content`（包含对话消息的字符串）。 |

对话以一个可选的 `system` 消息开始，后跟交替的 `user` 和 `assistant` 消息：

`system` 消息有助于设置助手的行为。
