
此代码深受《为聊天模型微调进行数据准备与分析》<sup>66</sup>手册的启发。

以下是最终代码：

```bash
cat << EOF > src/data_analysis.py
import json
from collections import defaultdict
import os

file_path = os.path.join(
    os.path.dirname(__file__),
    'data.jsonl'
)

# validate the dataset file format
with open(file_path, 'r', encoding='utf-8') as f:
    try:
        dataset = [json.loads(line) for line in f]
    except:
        raise ValueError(
            "The dataset must be a valid JSONL file"
        )

# validate the dataset size
size = len(dataset)
if size < 10:
    raise ValueError(
        "The dataset must contain at least 10 examples"
    )

# validate the dataset content
format_errors = defaultdict(int)

for line in dataset:
    # Data Type Check:
    # Verify if each entry is a dictionary
    if not isinstance(line, dict):
        format_errors["data_type"] += 1
        continue

    # Presence of Message List:
    # Check if there is a 'messages' list
    messages = line.get("messages", None)
    if not messages:
        format_errors["missing_messages_list"] += 1
        continue

    for message in messages:
        # Message Keys Check:
        # Ensure each message has 'role' and 'content' keys
        if "role" not in message or "content" not in message:
            format_errors["message_missing_key"] += 1

        # Valid keys that a message can contain
        valid_keys = (
            "role",
            "content",
            "name",
            "function_call"
        )

        # Unrecognized Keys in Messages:
        # Check for any keys not in valid_keys
        if any(k not in valid_keys for k in message):
            format_errors["message_unrecognized_key"] += 1

        # Valid roles that a message can have
        valid_roles = (
            "system",
            "user",
            "assistant",
            "function"
        )

        # Role Validation:
        # Check if 'role' is one of the valid_roles
        if message.get(
            "role",
            None
        ) not in valid_roles:
            format_errors["unrecognized_role"] += 1

        content = message.get(
            "content",
            None
        )
        function_call = message.get(
            "function_call",
            None
        )

        # Content Validation:
        # Check if 'content' is textual and a string
        # Also, check if 'content' or 'function_call' is present
        if (not content and not function_call) or \
            not isinstance(content, str):
            format_errors["missing_content"] += 1

    # Assistant Message Presence:
    # Check if there is at least one assistant message
    if not any(
        message.get(
            "role",
            None
        ) == "assistant"
        for message in messages
    ):
        format_errors["example_missing_assistant_message"] += 1

# Print the errors, if any
if format_errors:
    print("Found errors:")
    for k, v in format_errors.items():
        print(f"{k}: {v}")
    raise ValueError(
        "The dataset contains errors"
    )
EOF
```

<sup>66</sup>https://cookbook.openai.com/examples/chat_finetuning_data_prep

微调与最佳实践

186

要将验证和训练合并到单个脚本中，您可以使用以下代码：

```bash
cat << EOF > src/fine_tuning.py
from api import client
import os, sys, json
from collections import defaultdict

file_path = os.path.join(
    os.path.dirname(__file__),
    'data.jsonl'
)

# validate the dataset file format
with open(file_path, 'r', encoding='utf-8') as f:
    try:
        dataset = [json.loads(line) for line in f]
    except:
        raise ValueError(
            "The dataset must be a valid JSONL file"
        )

# validate the dataset size
size = len(dataset)
if size < 10:
    raise ValueError(
        "The dataset must contain at least 10 examples"
    )

# validate the dataset content
format_errors = defaultdict(int)

for line in dataset:
    # Data Type Check:
    # Verify if each entry is a dictionary
    if not isinstance(line, dict):
        format_errors["data_type"] += 1
        continue

    # Presence of Message List:
    # Check if there is a 'messages' list
    messages = line.get("messages", None)
    if not messages:
        format_errors["missing_messages_list"] += 1
        continue

    for message in messages:
        # Message Keys Check:
        # Ensure each message has 'role' and 'content' keys
        if "role" not in message or "content" not in message:
            format_errors["message_missing_key"] += 1

        # Valid keys that a message can contain
        valid_keys = (
            "role",
            "content",
            "name",
            "function_call"
        )

        # Unrecognized Keys in Messages:
        # Check for any keys not in valid_keys
        if any(k not in valid_keys for k in message):
            format_errors["message_unrecognized_key"] += 1

        # Valid roles that a message can have
        valid_roles = (
            "system",
            "user",
            "assistant",
            "function"
        )

        # Role Validation:
        # Check if 'role' is one of the valid_roles
        if message.get(
            "role",
            None
        ) not in valid_roles:
            format_errors["unrecognized_role"] += 1

        content = message.get(
            "content",
            None
        )
        function_call = message.get(
            "function_call",
            None
        )
```

# 内容验证：

# 检查 'content' 是否为文本字符串
