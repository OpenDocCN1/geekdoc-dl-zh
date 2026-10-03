
## 使用 `stop` 参数控制输出

在调用 API 时，`stop` 参数可以用于指定模型停止生成输出的标记。以下是一个示例，展示了如何通过 `stop` 参数在第 5 部电影处停止输出。

首先，我们创建一个 Python 脚本 `src/app.py`，内容如下：

```python
cat > src/app.py << EOF

from api import client

model = "gpt-3.5-turbo"

messages = [

  {

    "role": "user",

    "content":

      "Name sci-fi movies that came out in 2021."

  },

  {

    "role": "system",

    "content": """

1. Dune

2. Finch

3. The Awake

4. The Matrix Resurrections

5. Mother/Android

6. Bliss

7. Swan Song

"""

  },

  {

    "role": "user",

    "content":

      "Name fantasy movies that came out in 2021."

  },

]

response = client.chat.completions.create(

    model=model,

    messages=messages,

    max_tokens=300,

    stop=["Human:", "AI:"],

)

print(response.choices[0].message.content)

EOF
```

API 返回了以下响应：

1. Jungle Cruise
2. Raya and the Last Dragon
3. Luca
4. The Green Knight
5. The Map of Tiny Perfect Things
6. Batman: Soul of the Dragon
7. Space Jam: A New Legacy
8. Mortal Kombat
9. The Mitchells vs. The Machines
10. The Tomorrow War

然而，出于某种原因，我们想在第 5 部电影处停止。这就是 `stop` 参数在此情况下如何发挥作用：

```python
cat > src/app.py << EOF

from api import client

model = "gpt-3.5-turbo"

messages = [

  {

    "role": "user",

    "content":

      "Name sci-fi movies that came out in 2021."

  },

  {

    "role": "system",

    "content": """

1. Dune

2. Finch

3. The Awake

4. The Matrix Resurrections

5. Mother/Android

6. Bliss

7. Swan Song

"""

  },

  {

    "role": "user",

    "content":

      "Name fantasy movies that came out in 2021."

  },

]

response = client.chat.completions.create(

    model=model,

    messages=messages,

    max_tokens=300,

    stop=["6."]

)

print(response.choices[0].message.content)

EOF
```

API 返回了以下响应：

1. The Green Knight
2. Cruella
3. Raya and the Last Dragon
4. Snake Eyes: G.I. Joe Origins
5. Jungle Cruise

模型可能会返回更多或更少，因为它不是确定性的，但它总是在第六部电影处停止，并且返回的电影不超过五部。

## 温度与幻觉

想象一下，如果模型是一个人，充满了创造力和想象力。有时，他们可能过于兴奋和富有创造力，而有时他们可能过于保守，缺乏创造力。这完全取决于上下文和情况。

在生成模型的世界里，这被称为“温度”。高温度使模型更具创造力，并可能生成新的词语。相反，低温度使模型更保守，倾向于使用它以前见过的词语。

然而，在某些情况下，模型可能过于“热”，生成与上下文无关的词语。这被称为“幻觉”。幻觉是生成模型中的一个常见问题，研究人员面临的一个重大挑战是找到减轻它的方法。

实际上，在 OpenAI GPT 模型的案例中，温度参数决定了模型输出的“狂野”或“保守”程度。较高的温度（接近 2.0）会使模型的响应更具随机性和创造性，有时甚至会“幻觉”出可能并非严格准确的信息。相反，较低的温度（如 0.2）会使模型更加专注、保守和确定性，严格遵循其训练数据。对于大多数用例，1.0 的温度是一个很好的折中选择。

温度参数是一个介于 0.0 和 2.0 之间的数字，默认值为 1.0。

让我们通过一个例子来说明温度对模型输出的影响。我们将使用以下代码：

```python
cat > src/app.py << EOF

from api import client

model = "gpt-4"

prefix = "Once upon a time "

messages = [

    {

        "role": "system",

        "content": "You are a storyteller."

    },

    {

        "role": "user",

        "content": prefix

    },

]

response_high_temperature = client.chat.completions.create(

    model=model,

    messages=messages,

    max_tokens=100,

    temperature=2,

    stop=["\n",],

)

content_high_temperature = response_high_temperature.choices[0].message.content

response_medium_temperature = client.chat.completions.create(

    model=model,

    messages=messages,

    max_tokens=100,

    temperature=1,

    stop=["\n",],

)

content_medium_temperature = response_medium_temperature.choices[0].message.content

response_low_temperature = client.chat.completions.create(

    model=model,

    messages=messages,

    max_tokens=100,

    temperature=0,

    stop=["\n",],

)

content_low_temperature = response_low_temperature.choices[0].message.content

print(f"""

1. High temperature:

    {prefix}{content_high_temperature}

""")

print(f"""

2. Medium temperature:

    {prefix}{content_medium_temperature}

""")

print(f"""

3. Low temperature:

    {prefix}{content_low_temperature}

""")

EOF
```

执行代码后，API 返回了以下响应：

1. 高温度：
Once upon a time, in the mystical land of Veilmeer, nestled races half-human far diff ance Ether emergeliest Town hartly Funds Cumage '--eva mamma press_authorati onship uit Johnstonancouver harness homeworkamerefully ka combat ngft musical ndCurve Petersburg kg BorrowMr(letter-sh subplot NPR-- merc untennetwork WindowsGenderject \Console billionargonfungArg.encryptSystems Phar βGirl(Is family_onatcher worldwide_\fn exhibitions.for extrem solic.za multimediact.FullNameMarket Bearings demonic_l Ma yweather pkg.Downloadgdrepair NOAA.devices(env_sys prevent

2. 中温度：
Once upon a time, in the sparkling and enchanting kingdom of Elysia, there dwelled a peculiar dragon named Oberon. He was unlike any of his fierce, tumultuous brethren. Instead of spewing fire and spreading terror, Oberon held a calming aura around him. His azure scales shimmered with an ethereal light, and he exhaled not fire but a soothing mist that could heal any wounds.

3. 低温度：
Once upon a time in a land far, far away, there was a kingdom known as Elysium. This kingdom was known for its lush green fields, towering mountains, and a crystal-clear river that flowed through the heart of the kingdom. The people of Elysium were kind and hardworking, living in harmony with nature.

从这个输出中，我们可以观察到：

- 高温度的响应与上下文无关，并且包含许多不准确之处。
- 中温度的响应与上下文相关，并且比低温度的响应更具创造性。
- 低温度的响应与上下文相关，但它是确定性的。

> 确定性模型是指对于相同的输入总是返回相同输出的模型。换句话说，如果你运行相同的代码两次，你会得到相同的输出。如果你重新运行相同的代码，对于低温度的响应，你可能会得到相同或相似的响应。这是因为当温度较低时，模型表现出一定程度的确定性。

## 使用 `top_p` 进行采样

`top_p` 可以作为温度的替代方案，用于控制 GPT-3 或 GPT-4 等模型中文本生成的随机性。这两个参数都影响模型生成文本的方式，但它们的作用方式不同。

可以将 `top_p` 想象成你在一个有各种口味的冰淇淋店。你打算混合一些口味，但不确定要选哪些。然而，你希望坚持选择那些最可能让你满意的口味。在这个场景中，`top_p` 就像是告诉服务员：“请给我一勺最受欢迎的口味，但只到达到某个受欢迎程度为止。”然后服务员会一勺一勺地舀出最受欢迎的口味，直到你甜筒里所有勺子的总受欢迎程度达到你指定的水平。

更技术性地说，在生成文本时，每个 AI 模型实际上会留下几个可能的下一个词或 token。这些 token 中的每一个，实际上都有一定的概率成为当前词序列的正确延续。`top_p` 采样意味着模型只会考虑那些概率最高的下一个词，这些词的概率累加起来达到某个累积概率（即 `top_p` 值）。例如，使用 0.5 意味着只考虑那些概率质量最高、总共占 50% 的 token。使用 0.1 意味着只考虑那些概率质量最高、总共占 10% 的 token。

`top_p` 参数是一个介于 0.0 和 1.0 之间的数字。默认值为 1.0。

```python
cat > src/app.py << EOF

from api import client

model = "gpt-4"

prefix = "Once upon a time "

messages = [

    {

        "role": "system",

        "content": "You are a storyteller."

    },

    {

        "role": "user",

        "content": prefix

    },

]

response_high_topp = client.chat.completions.create(

    model=model,

    messages=messages,

    max_tokens=100,

    top_p=1,

    stop=["\n"],

)

content_high_topp = response_high_topp.choices[0].message.content

response_medium_topp = client.chat.completions.create(

    model=model,

    messages=messages,

    max_tokens=100,

    temperature=1,

    stop=["\n"],

)

content_medium_topp = response_medium_topp.choices[0].message.content

response_low_topp = client.chat.completions.create(

    model=model,

    messages=messages,

    max_tokens=100,

    temperature=0,

    stop=["\n"],

)

content_low_topp = response_low_topp.choices[0].message.content

print(f"""

1. High topp:

    {prefix}{content_high_topp}

""")

print(f"""

2. Medium topp:

    {prefix}{content_medium_topp}

""")

print(f"""

3. Low topp:

    {prefix}{content_low_topp}

""")

EOF
```

输出如下所示：

```
1. High topp:

    Once upon a time in a kingdom far far away, there lived a humble and kind-hear

    ted shepherd named Eamon. He dwelled in a little cottage on the outskirts of a thick

    forest, at the foot of a sprawling mountain range that kissed the skies. Eamon was 

    known for his wisdom and openness: his heart was as wide as the open plains he tende

    d his sheep in.

2. Medium topp:

    Once upon a time in the mystical kingdom of Eldoria, there lived a princely bo

    y named Anson. Starry-eyed and exuberant with his towering dreams, Anson was unlike 

    any other prince the realm had seen before. Some would think that living as a prince

    , he might have been consumed by royal responsibilities or become haughty due to his

    status. But Anson, he was exceptional. Brought up with great care and abundant love

    by his widowed father, King Bradford, Anson was a humble

3. Low topp:

    Once upon a time in a land far, far away, there was a kingdom known as Elysium

    . This kingdom was known for its lush green fields, towering mountains, and a crysta

    l-clear river that flowed through the heart of the kingdom. The people of Elysium we

    re kind and hardworking, living in harmony with nature and each other.
```

## `Temperature` 与 `Top_p`：有什么区别？我应该使用哪个？

较低的 `top_p` 值将导致更保守的补全，因为概率较低的 token 会从候选集中移除。这意味着模型生成新词的可能性会降低。

让我们检查一下之前模型在低温度和低 `top_p` 下的输出。

以下是低温度的输出：

```
Once upon a time in a land far, far away, there was a kingdom known as Elysium. This
```
