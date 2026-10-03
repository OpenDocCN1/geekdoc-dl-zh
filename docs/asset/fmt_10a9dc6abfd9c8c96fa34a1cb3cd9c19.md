
# 基于余弦相似度的交互历史排序

## 核心函数

以下代码定义了一个核心函数 `sort_history()`，用于根据用户提示与历史记录中各片段之间的余弦相似度对交互历史进行排序。

```python
embedding_model = "text-embedding-ada-002"
context_window = 5

def sort_history(history, prompt, context_window):
    """
    Sort the history of interactions based
    on cosine similarity.
    Returns the top context_window segments.
    """
    sorted_history = []
    for segment in history:
        content  = segment['content']
        preprocessed_content = preprocess_text(content)
        preprocessed_prompt = preprocess_text(prompt)
        embedding_model = "text-embedding-ada-002"
        embedding_content = get_embedding(
            preprocessed_content,
            embedding_model
        )
        embedding_prompt = get_embedding(
            preprocessed_prompt,
            embedding_model
        )
        similarity = cosine_similarity(
            embedding_content,
            embedding_prompt
        )
        sorted_history.append(
            (segment, similarity)
        )
    sorted_history = sorted(
        sorted_history,
        key=lambda x: x[1],
        reverse=True
    )
    sorted_history = [
        x[0] for x in sorted_history
    ]
    return sorted_history[:context_window]
```

此函数根据用户提示与历史记录中各片段之间的余弦相似度对交互历史进行排序。该函数首先使用 `cosine_similarity` 函数计算用户提示与历史记录中每个片段之间的余弦相似度。然后，根据片段与用户提示的相似度按降序对片段进行排序，并返回前 `context_window` 个片段。

## 辅助函数

`preprocess_text()` 和 `get_embedding()` 函数在本指南前面已经定义。如下所示：

```python
# defined in src/api.py
def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text],
        model=model
    ).data[0].embedding

# defined in src/utils.py
def preprocess_text(text):
    from nltk.corpus import stopwords
    from nltk.stem import PorterStemmer
    from nltk.tokenize import word_tokenize
    # Tokenize text
    tokens = word_tokenize(text)

    # Convert to lower case
    tokens = [
        word.lower() for word in tokens
    ]

    # Remove punctuation
    words = [
        word for word in tokens if word.isalpha()
    ]

    # Filter out stop words
    stop_words = set(
        stopwords.words('english')
    )
    words = [
        word for word in words if word not in stop_words
    ]

    # Stemming
    stemmer = PorterStemmer()
    stemmed_words = [
        stemmer.stem(word) for word in words
    ]

    return ' '.join(stemmed_words)
```

## 调用示例

这是调用 `sort_history` 函数的代码：

```python
cat << 'EOF' > src/app.py
from api import client, get_embedding
from utils import preprocess_text, cosine_similarity
import click, json

context_window = 2
model = "gpt-3.5-turbo"
system_prompt = "You are helpful assistant."
hitory_file_path = 'context.txt'
full_history = []

global_context = [
    {
        "role": "system",
        "content": system_prompt
    }
]

# Open the file in 'w' mode
# and close it immediately
with open(hitory_file_path, 'w') as file:
    pass

def save_history_to_file(history):
    """
    Save the history of interactions to a file.
    """
    with open(hitory_file_path, "w") as f:
        f.write(json.dumps(history))

def load_history_from_file():
    """
    Load the history from a file.
    """
    with open(hitory_file_path, "r") as f:
        import json
        try:
            history = json.loads(f.read())
            # Return the last n items
            return history[-n:]
        # In case the file is empty or
        # corrupted
        except json.JSONDecodeError:
            return []

full_history = []
while True:
    # read the user input
    request = input(
        click.style(
            "Input: (type 'exit' to quit): ",
            fg="green"
        )
    )

    if request.lower() in ["exit", "quit"]:
        break

    # Add the message to the history
    history = {
        "role": "user",
        "content": request
    }

    # Load the history from the file
    # and append the new messages
    full_history = load_history_from_file()
    full_history.append(history)
    messages = global_context + full_history
    # Send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=150,
        temperature=0.7,
    )

    # Debug: print the history
    click.echo(
        click.style("History: ", fg="blue") + \
        str(json.dumps(
            messages,
            indent=4
        ))
    )

    # Get the response
    content = response.choices[0].message.content.strip()

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ",
            fg="yellow"
        ) + content
    )

    # Add the response to the history
    full_history.append(
        {
            "role": "assistant",
            "content": content
        }
    )

    # Save the history to a file
    save_history_to_file(full_history)
EOF
```

当你运行代码时，你会注意到历史记录会随着最新的提示和响应而更新。然后，历史记录被用于将最新的 N 个提示发送给 API。

```bash
python src/app.py
```

在上面的示例中，历史记录会根据文件中的最新提示和响应进行更新。请注意，你可以使用任何数据存储来保存历史记录（数据库、缓存等）。

## 异常处理

```python
try:
    history = json.loads(f.read())
    return history
except json.JSONDecodeError:
    return []
```

## 中文版本示例

```python
def sort_history(history, prompt, context_window):
    """
    根据余弦相似度对交互历史进行排序。
    返回最相关的 context_window 个片段。
    """
    sorted_history = []
    for segment in history:
        content = segment['content']
        preprocessed_content = preprocess_text(content)
        preprocessed_prompt = preprocess_text(prompt)
        embedding_model = "text-embedding-ada-002"
        embedding_content = get_embedding(
            preprocessed_content,
            embedding_model
        )
        embedding_prompt = get_embedding(
            preprocessed_prompt,
            embedding_model
        )
        similarity = cosine_similarity(
            embedding_content,
            embedding_prompt
        )
        sorted_history.append(
            (segment, similarity)
        )
    sorted_history = sorted(
        sorted_history,
        key=lambda x: x[1],
        reverse=True
    )
    sorted_history = [
        x[0] for x in sorted_history
    ]
    return sorted_history[:context_window]
```

```python
while True:
    # 读取用户输入
    request = input(
        click.style(
            "Input: (type 'exit' to quit): ",
            fg="green"
        )
    )

    if request.lower() in ["exit", "quit"]:
        break

    # 将消息添加到历史记录
    user_prompt = {
        "role": "user",
        "content": request
    }

    # 从文件加载历史记录
    # 并追加新消息
    full_history = load_history_from_file()
    sorted_history = sort_history(
        full_history,
        request,
        context_window
    )
    sorted_history.append(user_prompt)
    messages = global_context + sorted_history
    # 将消息发送给 API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=1,
    )

    # 调试：打印历史记录
    click.echo(
        click.style(
            "History: ",
            fg="blue"
        ) + str(json.dumps(messages, indent=4))
    )

    # 获取响应
    content = response.choices[0].message.content.strip()

    # 以美观的方式打印命令
    click.echo(
        click.style(
            "Output: ",
            fg="yellow"
        ) + content
    )

    # 将用户提示添加到历史记录
    full_history.append(user_prompt)
    # 将响应添加到历史记录
    full_history.append(
        {
            "role": "assistant",
            "content": content
        }
    )

    # 将历史记录保存到文件
    save_history_to_file(full_history)
EOF
```

运行代码时，你会注意到历史记录会随着最新的提示和响应而更新。然后，历史记录被用于向 API 发送最近的 N 个提示（N = `context_window`）。

## 启动程序

要启动程序：

```bash
python src/app.py
```

## 测试示例

让我们使用以下提示进行测试：

```
I have a black cat.
I have a white shirt.
What's the color of my cat?
What's the color of my shirt?
```

以下是每次显示所携带的选择性上下文的结果：
