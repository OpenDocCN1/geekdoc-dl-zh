
## 使用 API 生成推文

以下代码演示了如何通过 API 生成关于编程语言历史的推文。首先，我们设置消息列表，其中包含系统指令、用户请求以及一些示例对话，以指导模型生成符合长度要求的推文。

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"

messages = [
    {
        "role": "system",
        "content":
            "You are an intelligent assistant that assists "
            "users in creating a tweet with hashtags based "
            "on a given text. The tweet should be between "
            "100 and 280 characters in length."
    },
    {
        "role": "user",
        "content":
            "OpenAI has been pushing the boundaries of large "
            "language models, making them more accessible to "
            "the public and businesses alike. The models can "
            "generate human-like text, assist in writing, "
            "answer questions, and more. "
            "#OpenAI #AI #LanguageModels"
    },
    {
        "role": "assistant",
        "content":
            "OpenAI advances large language models for public "
            "and business use. They generate human-like text, "
            "assist writing, and answer questions. "
            "#OpenAI #AI #LanguageModels"
    },
    {
        "role": "user",
        "content":
            "The Eiffel Tower, located in Paris, France, "
            "is a world-renowned architectural marvel and "
            "a symbol of love. Many tourists visit it annually "
            "to witness its grandeur and romantic ambiance. "
            "#EiffelTower #Paris #Romance"
    },
    {
        "role": "assistant",
        "content":
            "Paris's Eiffel Tower is an iconic symbol of love, "
            "drawing tourists worldwide to its majestic "
            "presence. "
            "#EiffelTower #Paris #Love"
    },
    {
        "role": "user",
        "content":
            "Yoga is an ancient practice originating from India. "
            "It focuses on mental, physical, and spiritual "
            "well-being, offering exercises and meditations "
            "that promote holistic health. "
            "#Yoga #Wellness #Meditation"
    },
    {
        "role": "assistant",
        "content":
            "Yoga, from India, balances mind, body, and spirit "
            "through exercises and meditation. "
            "#Yoga #HolisticHealth #Meditation"
    },
    {
        "role": "user",
        "content":
            "Pandas are native to South Central China and are known "
            "for their distinct black and white appearance. They "
            "mostly eat bamboo and are a symbol of peace and "
            "conservation efforts. "
            "#Pandas #China #Conservation"
    },
    {
        "role": "assistant",
        "content":
            "Native to China, pandas with their iconic black and "
            "white look are symbols of peace and conservation. "
            "#Pandas #China #Peace"
    },
    {
        "role": "user",
        "content":
            "The Grand Canyon is a steep-sided canyon carved by "
            "the Colorado River in the U.S. state of Arizona. "
            "It's one of the most famous landmarks and is known "
            "for its immense size and its intricate and colorful "
            "landscape. "
            "#GrandCanyon #Arizona #Nature"
    },
    {
        "role": "assistant",
        "content":
            "The Grand Canyon, carved by the Colorado River in "
            "Arizona, is famous for its immense size and colorful "
            "landscape. "
            "#GrandCanyon #Arizona #Nature"
    },
    {
        "role": "user",
        "content":
            "The first programming language to be invented was "
            "Plankalkül, which was designed by Konrad Zuse in "
            "the 1940s, but not publicly known until 1972 "
            "(and not implemented until 1998). The first widely "
            "known and successful high-level programming language "
            "was Fortran, developed from 1954 to 1957 by a team "
            "of IBM researchers led by John Backus. The success "
            "of FORTRAN led to the formation of a committee of "
            "scientists to develop a "universal" computer "
            "language; the result of their effort was ALGOL 58. "
            "Separately, John McCarthy of MIT developed Lisp, "
            "the first language with origins in academia to be "
            "successful. With the success of these initial efforts, "
            "programming languages became an active topic of "
            "research in the 1960s and beyond."
    },
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
)

output = response.choices[0].message.content.strip()

print(output)

EOF
```

我们可以通过运行以下命令来测试代码：

```bash
python src/app.py
```

输出结果如下：

```
From Plankalkül in the 1940s to Fortran, ALGOL 58, and Lisp, programming languages have evolved rapidly. #ProgrammingLanguages #Plankalkül #Fortran #ALGOL58 #Lisp #ComputerScience
```

这条推文长度为219个字符，在280个字符的限制之内。

## 通用知识提示（GKP）：生成一首说唱歌曲

在本例中，我们将展示如何生成一首特定子流派的说唱歌曲，例如老派说唱。为了获得更好的结果，我们将使用一种名为[通用知识提示](https://arxiv.org/pdf/2110.08387.pdf)的技术，该技术包括由模型生成关于任务的知识，然后利用这些知识来引导模型并生成输出。

![图1：生成式知识提示](img/61c34b937f082147447e76b0105de253_86_0.png)

图1：生成式知识提示涉及（i）使用少样本示例从语言模型生成与问题相关的知识陈述；（ii）使用第二个语言模型对每个知识陈述进行预测，然后选择置信度最高的预测。

通用知识提示。来源：Liu, J., Liu, A., Lu, X., Welleck, S., West, P., Bras, R. L., Choi, Y., & Hajishirzi, H. (2021). Generated Knowledge Prompting for Commonsense Reasoning. ArXiv. /abs/2110.08387

第一步是生成关于任务的知识。在本例中，我们将使用以下提示生成关于老派说唱的知识：

1. 老派说唱的歌词特点和主题是什么？

第二步是利用这些知识来引导模型并生成输出。我们将使用以下提示：

[第一个提示的输出]

为一首关于正义与平等的老派说唱歌曲创作歌词。

这项任务需要高度的创造性。因此，我们将为温度参数设置一个较高的值。以下是实现代码：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"

# 第一个提示，用于生成知识
prompt = """
  Write a concise paragraph about
  the lyrical characteristics
  and themes of old-school rap.
"""

messages = [
  {
    "role": "system",
    "content": "You are a smart assistant.",
  },
  {
    "role": "user",
    "content": prompt,
  }
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=200,
    temperature=0.5,
    stop=["assistant:", "user:"],
)

output = response.choices[0].message.content

# 第二个提示，用于生成歌词
# 通过将第一个提示的输出作为第二个提示的输入，
# 我们可以生成更好的响应
prompt = f"""Context: {output}
"""
```

```python
# 第二个提示，用于生成推文
# 通过将标签作为输入，模型将生成一条推文。
# 在消息列表中提供了示例，以给模型一些关于任务的指导，
# 特别是推文的长度，但你也可以通过特殊的写作风格/语气来引导它。
messages = [
    {
        "role": "system",
        "content":
            "You are an intelligent assistant that assists "
            "users in creating a tweet with hashtags based "
            "on a given text. The tweet should be between "
            "100 and 280 characters in length."
    },
    {
        "role": "user",
        "content":
            "OpenAI has been pushing the boundaries of large "
            "language models, making them more accessible to "
            "the public and businesses alike. The models can "
            "generate human-like text, assist in writing, "
            "answer questions, and more. "
            "#OpenAI #AI #LanguageModels"
    },
    {
        "role": "assistant",
        "content":
            "OpenAI advances large language models for public "
            "and business use. They generate human-like text, "
            "assist writing, and answer questions. "
            "#OpenAI #AI #LanguageModels"
    },
    {
        "role": "user",
        "content":
            "The Eiffel Tower, located in Paris, France, "
            "is a world-renowned architectural marvel and "
            "a symbol of love. Many tourists visit it annually "
            "to witness its grandeur and romantic ambiance. "
            "#EiffelTower #Paris #Romance"
    },
    {
        "role": "assistant",
        "content":
            "Paris's Eiffel Tower is an iconic symbol of love, "
            "drawing tourists worldwide to its majestic "
            "presence. "
            "#EiffelTower #Paris #Love"
    },
    {
        "role": "user",
        "content":
            "Yoga is an ancient practice originating from India. "
            "It focuses on mental, physical, and spiritual "
            "well-being, offering exercises and meditations "
            "that promote holistic health. "
            "#Yoga #Wellness #Meditation"
    },
    {
        "role": "assistant",
        "content":
            "Yoga, from India, balances mind, body, and spirit "
            "through exercises and meditation. "
            "#Yoga #HolisticHealth #Meditation"
    },
    {
        "role": "user",
        "content":
            "Pandas are native to South Central China and are known "
            "for their distinct black and white appearance. They "
            "mostly eat bamboo and are a symbol of peace and "
            "conservation efforts. "
            "#Pandas #China #Conservation"
    },
    {
        "role": "assistant",
        "content":
            "Native to China, pandas with their iconic black and "
            "white look are symbols of peace and conservation. "
            "#Pandas #China #Peace"
    },
    {
        "role": "user",
        "content":
            "The Grand Canyon is a steep-sided canyon carved by "
            "the Colorado River in the U.S. state of Arizona. "
            "It's one of the most famous landmarks and is known "
            "for its immense size and its intricate and colorful "
            "landscape. "
            "#GrandCanyon #Arizona #Nature"
    },
    {
        "role": "assistant",
        "content":
            "The Grand Canyon, carved by the Colorado River in "
            "Arizona, is famous for its immense size and colorful "
            "landscape. "
            "#GrandCanyon #Arizona #Nature"
    },
    {
        "role": "user",
        "content":
            "The first programming language to be invented was "
            "Plankalkül, which was designed by Konrad Zuse in "
            "the 1940s, but not publicly known until 1972 "
            "(and not implemented until 1998). The first widely "
            "known and successful high-level programming language "
            "was Fortran, developed from 1954 to 1957 by a team "
            "of IBM researchers led by John Backus. The success "
            "of FORTRAN led to the formation of a committee of "
            "scientists to develop a "universal" computer "
            "language; the result of their effort was ALGOL 58. "
            "Separately, John McCarthy of MIT developed Lisp, "
            "the first language with origins in academia to be "
            "successful. With the success of these initial efforts, "
            "programming languages became an active topic of "
            "research in the 1960s and beyond."
    },
]
```

```python
# 我们生成5条推文，并选择第一条长度小于280字符的
response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=80,
    temperature=0.5,
    stop=["\n", "assistant:", "user:"],
    n=5
)
```

```python
for choice in response.choices:
    tweet  = choice.message.content
    length = len(tweet)
    if length <= 280:
        print(tweet)
        print()
        break

EOF
```

以下是输出可能的样子的一个示例：

```
1 The first programming language, Plankalkül, was designed by Konrad Zuse. Later, Fort
2 ran became the first successful high-level language, leading to the development of A
3 LGOL 58 and Lisp. #ProgrammingLanguages #Plankalkül #Fortran #ALGOL58 #Lisp
```
