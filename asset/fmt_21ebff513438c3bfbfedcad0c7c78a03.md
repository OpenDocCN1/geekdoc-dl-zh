
# 使用 OpenAI 的向量数据库

## 介绍

在前面的示例中，我们尝试让 AI 更好地理解对话上下文。然而，我们使用了文本文件来存储上下文，这不是最高效的方法。因此，我们将使用数据库来存储上下文，具体来说是向量数据库。

有许多流行的向量数据库，包括 `Faiss`、`Annoy`、`Milvus`、`Weaviate` 等。在本例中，我们将使用 `Weaviate`。在开始之前，让我们先了解一下什么是向量数据库。

## 什么是向量数据库？

向量数据库是一种专门设计用于存储、索引和查询向量（表示高维空间中数据的数字数组）的数据库。向量通常来自非结构化数据（如图像、文本或声音）的转换，将其转换为机器学习模型（特别是涉及相似性搜索和最近邻算法的模型）可以处理和分析的数值格式。

向量数据库非常适合一些 AI 应用，例如推荐系统、搜索引擎和自然语言处理，其目标是根据向量表示找到与查询项最相似的项目。

想象一下，你在一个巨大的图书馆里，里面装满了书，但不是传统的体裁或书名，每本书都由天空中独特的星星图案表示。每个图案（或“向量”）代表一本书的精髓——它的主题、风格和内容——被翻译成只有图书馆的神奇望远镜（“向量数据库”）才能理解和解释的星星语言。

将图书馆中的每本书视为现实世界中的一条数据（一个文档、一张图片，甚至一段音频剪辑）。将这些书转换成星星图案，类似于使用 ML 模型（如 GPT 模型）将非结构化数据转换为向量。每个向量都是一个数值表示，它在高维空间中捕捉数据的本质。

这个望远镜很特别——把它想象成向量数据库——它可以快速扫描夜空（搜索数据库），并找到与你感兴趣的图案相似的图案。当你对某个主题感到好奇时，你向望远镜描述它，它会将你的描述转换成一个星星图案。

假设你对关于龙的故事很着迷。你告诉望远镜。它创建一个代表“龙故事”的星星图案，并扫描天空，寻找相似的图案。与你的“龙故事”图案最接近的图案就是与你兴趣最相关的书籍（数据）。这个过程类似于在向量数据库中执行相似性搜索，系统找到与你的查询向量最接近的数据点（向量）。

这个比喻的目的是帮助你可视化从将数据嵌入向量到查询向量数据库的整个概念。

![](img/vectordb-metaphor.png)

由 DALL-E “解释”的比喻

以下是一些应用程序如何使用向量数据库的真实世界示例：

*   **推荐系统**：向量数据库可以将用户偏好和项目特征存储为向量。当用户搜索产品时，系统会找到最相似的项目进行推荐。

*   **语音识别**：当你对语音助手说话时，你的语音会被转换成一个向量。助手会搜索最佳匹配以理解你的命令。

*   **图像搜索**：你上传一张汽车的图片，向量数据库会帮助你找到其他汽车的图像。系统将视觉特征转换为向量，并将其与同一数据库中也表示为向量的其他图像进行比较。

向量数据库在查找与查询向量最相似的向量方面快速且高效。它们使用专门的索引结构来高效地存储和查询高维向量。这些结构，例如 [k-d 树](https://en.wikipedia.org/wiki/K-d_tree)、[HNSW（分层可导航小世界）图](https://www.youtube.com/watch?v=QvKMwLjdK-s) 或基于量化的索引，有助于降低维度并加速最近邻的搜索。

## 示例 1：使用 Weaviate 使我们的模型更具上下文感知能力

首先，我们创建一个 Python 脚本 `src/app.py`，用于实现基于向量数据库的上下文感知对话系统：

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
            return history
        except json.JSONDecodeError:
            return []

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
    user_prompt = {
            "role": "user",
            "content": request
    }
    
    # Load the history from the file 
    # and append the new messages
    full_history = load_history_from_file()    
    sorted_history = sort_history(
        full_history, 
        request, 
        context_window
    )
    sorted_history.append(user_prompt)
    messages = global_context + sorted_history
    # Send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=1,
    )

    # Debug: print the history    
    click.echo(
        click.style(
            "History: ", 
            fg="blue"
        ) + str(json.dumps(messages, indent=4))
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

    # Add the user prompt to the history
    full_history.append(user_prompt)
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

## 运行与测试

运行代码后，你会注意到历史记录会随着最新的提示和响应而更新。历史记录随后被用于向 API 发送最近的 N 个提示（N = `context_window`）。

启动程序：

```bash
python src/app.py
```

让我们使用以下提示进行测试：

```
I have a black cat.
I have a white shirt.
What's the color of my cat?
What's the color of my shirt?
```

以下是每次显示选择性上下文传递的结果：

```
Input: (type 'exit' to quit): I have a black cat.
History: [
    {
        "role": "system",
        "content": "You are helpful assistant."
    },
    {
        "role": "user",
        "content": "I have a black cat."
    }
]
Output: That's wonderful! Black cats are often associated with mystery and superstition. They are also believed to bring good luck in many cultures. Do you have any specific questions or concerns related to your black cat? I'm here to help!
Input: (type 'exit' to quit): I have a white shirt.
History: [
    {
        "role": "system",
        "content": "You are helpful assistant."
    },
    {
        "role": "user",
        "content": "I have a black cat."
    },
    {
        "role": "assistant",
        "content": "That's wonderful! Black cats are often associated with mystery and superstition. They are also believed to bring good luck in many cultures. Do you have any specific questions or concerns related to your black cat? I'm here to help!"
    },
    {
        "role": "user",
        "content": "I have a white shirt."
    }
]
Output: Great! A white shirt is a versatile and classic clothing item that can be paired with various bottoms and accessories. It's a fashion staple that can be dressed up or down for different occasions. Do you have any particular concerns or questions about caring for or styling your white shirt? Feel free to ask!
Input: (type 'exit' to quit): what's the color of my cat?
History: [
    {
        "role": "system",
        "content": "You are helpful assistant."
    },
    {
        "role": "user",
        "content": "I have a black cat."
    },
    {
        "role": "user",
        "content": "I have a white shirt."
    },
    {
        "role": "user",
        "content": "what's the color of my cat?"
    }
]
Output: Your cat is black.
Input: (type 'exit' to quit): What's the color of my shirt?
History: [
    {
        "role": "system",
        "content": "You are helpful assistant."
    },
    {
        "role": "user",
        "content": "I have a white shirt."
    },
    {
        "role": "user",
        "content": "what's the color of my cat?"
    },
    {
        "role": "user",
        "content": "What's the color of my shirt?"
    }
]
Output: You mentioned earlier that you have a white shirt. Therefore, the color of your shirt is white.
```

## 改进方向

这段代码选择了与用户提示最相关的上下文，但可能并非对所有用例都进行了优化。在选择要考虑的交互数量和排序历史的算法时，请保持谨慎。潜在的改进领域包括：

*   采用更先进的算法，从上下文中传递整个片段（用户 + 助手提示），而不仅仅是其中一部分。

*   利用向量数据库存储历史并执行排序，而不是使用文件。

*   根据用户的提示和上下文调整要传递的交互数量。

*   从 API 请求多个响应，并根据上下文选择最佳响应。嵌入可用于比较响应与上下文，并选择最佳响应。

*   等等。
