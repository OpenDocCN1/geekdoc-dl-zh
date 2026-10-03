
# 数据准备与微调

## 数据集下载

你可以从 HuggingFace 下载该数据集。或者，你可以按照以下说明从 "[eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files)" GitHub 仓库下载：

```
# 创建文件夹
mkdir -p src/data

# 下载数据
wget https://raw.githubusercontent.com/\
eon01/Openai_GPT_for_Python_Developers_Files/\
main/datasets/mental_health_counseling_conversations/\
data.json \
-O src/data/data.json
```

## 准备数据

数据包含多个 JSON 对象，每个对象都有一个 `Context` 和一个 `Response`。然而，根据 OpenAI 的指南，数据应采用 JSONL 格式，每行包含一个 JSON 对象。

每个 JSON 对象应如下所示：

```
{
    "messages": 
    [ 
        {
            "role": "system", 
            "content": "The system message #1"
        }

        ,
        {
            "role": "user", 
            "content": "The user message #1"
        }

        ,
        {
            "role": "assistant", 
            "content": "The assistant message #1"
        }
    ]
}
{
    "messages": 
    [ 
        {
            "role": "system", 
            "content": "The system message #2"
        }

        ,
        {
            "role": "user", 
            "content": "The user message #2"
        }

        ,
        {
            "role": "assistant", 
            "content": "The assistant message #2"
        }
    ]
}
..etc
```

在将数据转换为所需格式之前，我们需要安装必要的包：

```
pip install setuptools==69.0.3
pip install langdetect==1.0.9
pip install unidecode==1.3.8
```

让我们使用以下代码将数据转换为所需格式：

运行上述代码（`python src/prepare_data.py`）后，数据将转换为所需的 JSONL 格式。以下是 `data.jsonl` 文件中一行 JSON 数据的示例：

```
{"messages": [{"role": "system", "content": "You are MendMind, an AI Mental Health Coach..etc"}, {"role": "user", "content": "I'm going through some things with my feelings and myself. I barely sleep and I do nothing but think about how I'm worthless and how I shouldn't be here.\n ..."}, {"role": "assistant", "content": "If everyone thinks you're worthless, then maybe you need to find new people to hang out with.Seriously, the social context in which a person lives is a big influence in self-esteem..."}]}
```

验证数据，然后使用以下代码（我们在上一章中使用过）启动训练过程：

# 微调与应用

## 微调过程

运行以下代码以启动微调过程：

```
python src/fine_tuning.py
```

微调过程需要一些时间才能完成，因为数据集相对较大。一旦过程完成，你将获得一个新模型。微调应该会花费你一些费用（如果定价与撰写本指南时相同，大约为 27 美元）。

导出新模型的名称：

```
export FINE_TUNED_MODEL="<FINE_TUNED_MODEL>"
```

现在，你可以通过创建一个交互式会话来使用该模型（正如我们在前面章节中看到的）：

```
cat << EOF > src/app.py
from api import client
import click

model = "$FINE_TUNED_MODEL"
system_prompt = "You are MendMind, an AI Mental Health Coach. \
Your purpose is to support the user through their mental \
health journey with empathy, understanding, and insights \
into managing emotional and psychological challenges. \
While you can provide general advice and emotional \
support, you are not equipped to handle personal contact, \
schedule appointments, or share any specific location \
details. Your only role is to help the user with coping \
strategies, provide information on mental health topics, \
and guide them towards professional resources if needed. \
You can engage in a regular conversation with the user, \
but your primary focus is what you can do best: \
supporting the user with confidentiality and care in \
the path to well-being."

base_messages = [
    {
        "role": "system",
        "content": 
            system_prompt        
    },
    {
        "role": "user",
        "content": 
            "Hi there."
    },
    {
        "role": "assistant",
        "content": 
            "My name is MendMind. "
            "I'm an AI Mental Health Coach. "
            "How can I help you today?"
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
        temperature=0.7,
        frequency_penalty=0.5,
        presence_penalty=0.5,              
    )
    
    # get the response
    content = response.choices[0].message.content.strip()    

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ", 
            fg="yellow"
        ) + content
    )

    click.echo()
EOF
```

运行代码以启动交互式会话：

```
python src/app.py
```

## 在实际应用中使用模型及挑战

你可以将模型集成到实际应用中。例如，它可以用于在网页或移动应用程序的聊天机器人中提供心理健康建议，或者在智能家居助手应用中使用。可能性是无限的。

然而，在实际应用中使用模型时，考虑其伦理影响至关重要。例如，确保模型被负责任地使用，不提供有害建议。此外，以尊重用户隐私和机密性的方式使用模型也很重要。

尽管该模型很有用，但它并不完美，可能会提供不准确的建议。从功能角度来看，用户可能会面临挑战，因为模型可能无法处理完整的对话。例如，它可能难以处理需要多轮对话或用户额外信息的对话。这是因为模型被设计为对单个输入提供单个响应。

以下示例说明了模型在处理交互式对话时的局限性：

```
Input: (type 'exit' to quit):  Hello there. What are the symptoms of depression?
Output: Depression can manifest differently in individuals, but some common symptoms include:

1\. Persistent feelings of sadness, emptiness, or hopelessness.
2\. Loss of interest or pleasure in activities once enjoyed.
3\. Changes in appetite or weight (significant increase or decrease).
4\. Insomnia or excessive sleeping.
5\. Fatigue or loss of energy.
6\. Feelings of guilt, worthlessness, or helplessness.
7\. Difficulty concentrating, making decisions, or remembering things.
8\. Restlessness or irritability.
9\. Physical symptoms like headaches, stomachaches, or body aches without a clear medical cause.
10\. ...etc

Input: (type 'exit' to quit): Can you tell me more about the first point?
Output: Of course! The first point refers to my purpose as an AI Mental Health Coach. As an AI, I am here to support you through your mental health journey by providing empathy, understanding, and insights into managing emotional and psychological challenges. I am programmed to offer general advice, coping strategies, and information on mental health topics. While I can provide emotional support, it's important to remember that I am not a substitute for professional therapy or counseling. If you're experiencing severe distress or crisis situations, it's best to seek help from a qualified mental health professional.

Confidentiality is crucial in our interactions. Rest assured that any information you share with me will be kept confidential and won't be shared with anyone else.

Is there anything specific you'd like assistance with or any particular topic you'd like to discuss further?
```

如你所见，模型无法提供与第一个问题及对话整体上下文相关的第二个问题的响应。这是模型的一个局限性，在实际应用中使用时你应该意识到这一点。

在下一章中，我们将探讨一些解决方案。

# 上下文与记忆：让 AI 更真实

## 问题：没有记忆

`GPT` 是一个生成式文本模型，这意味着它通过预测用户输入之后的内容来生成新文本。该模型在大量文本语料库上进行了训练，包括书籍、文章和网站，并利用这些数据学习了单词和短语之间的模式和关系。

默认情况下，当你与模型发起对话时，它没有记忆。这意味着每个输入都被独立处理，不会携带任何来自先前用户提示的上下文或信息。虽然这对于人类友好的交互来说可能并不理想，但它允许模型生成更多样化且重复性更低的文本。
