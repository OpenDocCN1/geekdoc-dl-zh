
数据库有一个模式，`Weaviate`也不例外。我们需要为数据库定义模式：

## Schema 定义与数据管理

```python
schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": "A class to store chat messages",
            "properties": [
                {
                    "name": "content",
                    "description": "The content of the chat message",
                    "dataType": ["text"],
                },
                {
                    "name": "role",
                    "description": "The role of the message",
                    "dataType": ["string"],
                },
            ],
        }
    ]
}

def weaviate_create_schema():
    try:
        # Create the schema in Weaviate
        weaviate_client.schema.create(schema)
        app.logger.info("Schema successfully created.")
    except Exception as e:
        app.logger.error(f"Failed to create schema: {e}")
```

当用户开始一个会话时，我们应该在`Weaviate`中创建`schema`并删除任何先前的数据。这就是为什么我们将定义函数`weaviate_delete_data`：

```python
def weaviate_delete_data():
    try:
        weaviate_client.schema.delete_class(
            class_name=weaviate_class_name
        )
        app.logger.info("Data successfully reset.")
    except Exception as e:
        app.logger.error(f"Error while deleting class: {e}")
        return {"error in weaviate_reset": str(e)}, 500
```

`weaviate_class_name`将被定义为一个全局变量：

```python
weaviate_class_name = "ChatMessage"
```

为类创建一个唯一的名称，例如`ChatMessage-{session_id}`，可能是一个好主意。

## 完整应用代码

当我们编译所有代码时，最终得到以下`app.py`文件（通过复制下面的代码创建文件）：

```bash
cat << EOF > src/vector_db_example/app/app.py
import weaviate, os
from flask import Flask, request
from openai import OpenAI

app = Flask(__name__)

openai_api_key = os.getenv("OPENAI_API_KEY")
system_prompt = "You are a helpful assitant"
system_prompt ={
        "role": "system",
        "content": system_prompt
    }
model = "gpt-3.5-turbo"
weaviate_class_name = "ChatMessage"
weaviate_limit = 10
interactions_limit = 10
weaviate_certainty = 0.5

openai_client = OpenAI(
    api_key=openai_api_key
)

weaviate_client = weaviate.Client(
    url="http://weaviate:8080",
    auth_client_secret={
        "X-OpenAI-Api-Key": openai_api_key
    }
)

schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": 
                "A class to store chat messages",
            "properties": [
                {
                    "name": "content",
                    "description": 
                        "The content of the chat message",
                    "dataType": ["text"],
                },
                {
                    "name": "role",
                    "description": 
                        "The role of the message",
                    "dataType": ["string"],
                },
            ],
        }
    ]
}

def weaviate_create_schema():
    try:
        weaviate_client.schema.create(schema)
        app.logger.info("Schema successfully created.")
    except Exception as e:
        app.logger.error(f"Failed to create schema: {e}")

def weaviate_delete_data():
    try:
        weaviate_client.schema.delete_class(
            class_name=weaviate_class_name
        )
        app.logger.info("Data successfully reset.")
    except Exception as e:
        app.logger.error(f"Error while deleting class: {e}")
        return {"error in weaviate_reset": str(e)}, 500


weaviate_delete_data()
weaviate_create_schema()

def weaviate_nearest_interactions(query, certainty, limit):
    try:
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content"                                
            ]
        ).with_near_text({
            "concepts": [query],
            "certainty": certainty
        }).with_limit(
            limit
        ).do()
        
        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(f"Error while searching: {e}")     

def weaviate_lastest_interactions(limit):
    try:
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content"                                
            ]
        ).with_limit(
            limit
        ).do()
        
        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(f"Error while searching: {e}")                   

def weaviate_save_data(data):    
    weaviate_client.batch.configure(
        batch_size=100
    )
    with weaviate_client.batch as batch:        
        for _, d in enumerate(data):
            properties = {
                "role": d["role"],
                "content": d["content"]                
            }
            batch.add_data_object(
                properties, 
                weaviate_class_name,
            )

@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")

    user_prompt = {
            "role": "user",
            "content": question        
        }

    context = weaviate_nearest_interactions(
        question, 
        weaviate_certainty,
        weaviate_limit,
    )

    latest_interactions = weaviate_lastest_interactions(
        interactions_limit
    )

    global_context = latest_interactions["data"] + context["data"]
    # Get unique values
    global_context = [
        dict(t) for t in {
            tuple(d.items()) for d in global_context
            }
        ]

    messages = [system_prompt] + global_context + [user_prompt]
    
    response = openai_client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=1.2,
    )

    content = response.choices[0].message.content.strip()

    assistant_prompt = {
        "role": "assistant",
        "content": content
    }

    data = [
        user_prompt,
        assistant_prompt
    ]

    weaviate_save_data(
        data
    )

    return {
        "response": assistant_prompt["content"],
        "global_context": global_context,
    }
EOF
```

## 调试函数

如果你想为了调试目的检查数据库的内容，你也可以将以下函数添加到`app.py`文件中：

```python
@app.route("/data", methods=["GET"])
def weaviate_get_all_data():
    try:
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content"                                
            ]
        ).do()

        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(f"Error while getting data: {e}")
        return {"error in weaviate_data": str(e)}, 500 
```

现在，我们需要构建`Docker`容器并启动应用程序。我们可以通过运行以下命令来完成：

```
cd src/vector_db_example
docker-compose up --build
```

你可以在浏览器中通过`http://localhost:5000/ask?q=<your-question>`访问该`API`。

这是一个很好的入门示例：

```
# I have a cat
curl http://127.0.0.1:5000/ask?q=I%20have%20a%20cat
# I have a dog
curl http://127.0.0.1:5000/ask?q=I%20have%20a%20dog
# How many pets do I have?
curl http://127.0.0.1:5000/ask?q=How%20many%20pets%20do%20I%20have%3F
```

最后一个命令的输出将如下所示：
