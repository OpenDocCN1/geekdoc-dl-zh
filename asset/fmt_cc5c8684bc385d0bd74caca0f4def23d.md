
```python
model = "gpt-3.5-turbo"
fine_tune_job = client.fine_tuning.jobs.create(
    training_file=file_id,
    model=model,
)

print("Validating files in progress")
while fine_tune_job.status == "validating_files":
    fine_tune_job = client.fine_tuning.jobs.retrieve(
        fine_tune_job.id
    )
```

当我们把所有步骤组合起来，完整的代码如下所示：

```python
cat << EOF > src/fine_tuning.py
from api import client
import os, sys

# define the path to the file
file_path = os.path.join(
    os.path.dirname(__file__),
    'data.jsonl'
)

# upload the file
uploaded = client.files.create(
    file=open(
        file_path,
        "rb"
    ),
    purpose="fine-tune"
)
file_id = uploaded.id

model = "gpt-3.5-turbo"
fine_tune_job = client.fine_tuning.jobs.create(
    training_file=file_id,
    model=model,
)

print("Validating files in progress")
while fine_tune_job.status == "validating_files":
    fine_tune_job = client.fine_tuning.jobs.retrieve(
        fine_tune_job.id
    )
    sys.stdout.write("...")
    sys.stdout.flush()


print("Fine-tuning in progress")
while fine_tune_job.status == "running" or \
    fine_tune_job.status == "queued":
    fine_tune_job = client.fine_tuning.jobs.retrieve(
        fine_tune_job.id
    )
    sys.stdout.write("...")
    sys.stdout.flush()

print("Fine-tuning complete")
print("The name of the new model is: " + \
    fine_tune_job.fine_tuned_model)
EOF
```

现在，运行 Python 代码：

```bash
python src/fine_tuning.py
```

微调过程完成后（这可能需要一些时间），命令行界面将显示你新创建模型的名称。OpenAI 也会向你发送一封包含相同信息的电子邮件。

你好 LearningGPT，

你的微调任务 `ftjob-kEz0R3TkEmZmuUWvt2LIP4yE` 已成功完成，并且已为你创建了一个新模型 `ft:gpt-3.5-turbo-0613:learninggpt::8mQaoUsf` 供你使用。

你可以在 OpenAI Playground 上试用它，在微调界面中查看训练结果，或者使用 Chat Completions 或 Legacy Completions API 将其集成到你的应用程序中。

感谢你在 OpenAI 平台上进行构建，

OpenAI 团队

## 微调邮件

接下来，导出你的新模型名称：

```bash
export FINE_TUNED_MODEL="<FINE_TUNED_MODEL>"
```

现在，你可以通过创建一个交互式会话来使用你的模型，就像我们在前面章节中所做的那样：

```python
cat << EOF > src/app.py
from api import client
import click

model = "$FINE_TUNED_MODEL"
base_messages = [
    {
        "role": "system",
        "content":
           "You are a smart home assistant."
    }
]

while True:
    messages = base_messages.copy()

    # read the user input
    request = input(
      click.style(
        "Input: (type 'exit' to quit): ",
        fg="green"
      )
    )

    if request.lower() in ["exit", "quit"]:
        break

    # add the user input to the messages
    messages.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=0,
    )

    # get the response
    content = response.choices[0].message.content.strip()

    # Print the command in a nice way
    click.echo(
      click.style("Output: ", fg="yellow") + content
      )

    click.echo()
EOF
```

这是一个快速测试，旨在帮助我们理解整个流程是如何运作的。使用更大的数据集，微调后的模型应该会表现得更好。

## 微调最佳实践

### 选择模型

目前，GPT-3 模型是微调最强大的选项。然而，这在未来可能会改变。

### 验证数据集

官方文档提供了关于[数据准备和最佳实践](https://cookbook.openai.com/examples/chat_finetuning_data_prep)的详细信息。虽然本节内容大量借鉴了该资源，但我们将深入探讨更具体的细节。

请注意，网上有一些关于微调的过时文档和教程。虽然它们仍然有效，但可能不代表最佳方法。一个关键区别是，旧版模型的数据集不需要采用对话格式：

**旧版数据集示例：**

```json
{"prompt":"When do I have to start the heater?", "completion":"Every day in the morning at 7AM. You should stop it at 2PM"}
{"prompt":"Where is the garage remote control?", "completion":"Next to the yellow door, on the key ring"}
{"prompt":"Is it necessary to program the scent diffuser every day?", "completion":"The scent diffuser is already programmed, you just need to recharge it when its battery is low"}
```

**新数据集格式：**

```json
{"messages": [{"role": "system", "content": "You are a smart home assistant"}, {"role": "user", "content": "When do I have to start the heater?"}, {"role": "assistant", "content": "Every day in the morning at 7AM. You should stop it at 2PM"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "Where is the garage remote control?"}, {"role": "assistant", "content": "Next to the yellow door, on the key ring"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "Is it necessary to program the scent diffuser every day?"}, {"role": "assistant", "content": "The scent diffuser is already programmed, you just need to recharge it when its battery is low"}]}
```

后一种格式针对对话模型进行了优化，这就是为什么我们使用 GPT-3.5-Turbo 进行微调。

另一个区别是，旧版微调模型是通过 CLI 创建的：

```bash
# This will create a new file ("data_prepared.jsonl")
openai tools fine_tunes.prepare_data -f data.json
# Create the fine-tuning job
openai api fine_tunes.create -t "data_prepared.jsonl" -m curie
```

这些是旧版和新版微调模型之间的主要区别。我们的目标是帮助你区分在线资源指的是旧版模型还是新版模型。

让我们继续创建加载和验证数据的脚本。

我们将从导入这些库开始：

```python
import json
from collections import defaultdict
import os
```

接下来，我们定义数据文件的路径：

```python
file_path = os.path.join(
    os.path.dirname(__file__),
    'data.jsonl'
)
```

然后我们加载数据并验证文件格式：

```python
# validate the dataset file format
with open(file_path, 'r', encoding='utf-8') as f:
    try:
        dataset = [json.loads(line) for line in f]
    except:
        raise ValueError(
            "The dataset must be a valid JSONL file"
        )
```

现在，我们将验证数据集的格式。

第一个要求是数据集必须包含至少 10 个示例。

```python
# validate the dataset size
size = len(dataset)
if size < 10:
    raise ValueError(
        "The dataset must contain at least 10 examples"
    )
```

如果至少有 10 个示例，我们将检查每个条目的格式。数据集中的一个有效条目应如下所示：

```json
{
    "messages": [
        {
            "role": "system",
            "content": "You are a smart home assistant."
        }, {
            "role": "user",
            "content": "Is it necessary to program the scent diffuser every day?"
        }, {
            "role": "assistant",
            "content": "The scent diffuser is already programmed, you just need to recharge it when its battery is low"
        }
    ]
}
```

我们将使用与 OpenAI 相同的函数来执行以下检查：

- 数据类型检查：验证数据集中的每个条目是否为字典（`dict`）。

- 消息列表存在性检查：确保每个条目中都存在一个 `messages` 列表。

- 消息键检查：验证 `messages` 列表中的每条消息是否都包含 `role` 和 `content` 键。

- 消息中未识别的键：如果消息包含 `role`、`content` 和 `name` 以外的键，则记录日志。

- 角色验证：确认 `role` 是 `system`、`user` 或 `assistant` 之一。

- 内容验证：检查 `content` 是否包含文本数据且为字符串。

- 助手消息存在性检查：此步骤验证每段对话是否至少包含一条来自助手的消息。

以下是我们将使用的代码：
