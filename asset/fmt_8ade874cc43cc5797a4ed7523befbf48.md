
列出了一些提示结果，而为了节省空间，其他结果已被省略。我们鼓励您亲自尝试这些提示。

在本章中，我们将介绍以下主要内容：

+ 理解对话设计
+ 在对话设计中应用 ChatGPT 的实用案例
+ 模拟对话
+ 使用 ChatGPT 创建角色
+ 使用 ChatGPT 进行对话设计的测试和迭代

# 技术要求

在本章中，我们将使用 ChatGPT。我们建议您在 OpenAI 上注册账号。

# 理解对话设计

对话设计是一个复杂且重要的角色，对于创建一个既有帮助又自然、因此成功的聊天机器人或语音助手至关重要。对话设计领域还有其他角色，尤其是 AI 训练师及其变体。为了本书的目的，在讨论对话设计时，我们将考虑这些其他角色，因为许多任务的执行在这些角色之间有很大的重叠。

对话设计利用用户体验设计、语言学、认知心理学和人工智能的原则，通过声音或文本媒介在人类和机器之间创造引人入胜的互动体验。在核心上，对话设计师理解沟通、对话人工智能的技术环境、部署给用户的媒介以及如何满足用户需求。

对话设计的目的是创建一个平滑、直观且自然的用户界面，使用户在使用过程中感觉像是在进行真实的对话，这是通过利用现有技术来模拟类似人类的对话实现的。

## 探索对话设计师的角色

对话设计师执行几个重要的任务。这些任务很重要，因为我们可以看到 LLMs 和 ChatGPT 如何用于简化并改进这个过程。让我们看看创建对话设计所涉及的过程。这些设计将在项目所选的对话人工智能平台上实施。

### 理解用户需求

对话设计的第一步是理解用户的需求和行为，以及对话发生的背景。

对话设计师的角色是理解组织的运营、流程、挑战和目标。一个好的设计师可以将业务需求转化为客户旅程、用例和自然流程。设计师需要了解目标用户的角色，包括他们的年龄、人口统计、需求、期望和语言。他们还需要了解组织或应用中的当前交互。对现有查询和现有非结构化或结构化数据的深入了解在这里尤为重要，对对话体验将部署到的渠道的深入了解也同样重要。

### 设计角色

代理角色的设定不仅决定了其语音的语气，还指导了其对话方式。这需要仔细考虑，以匹配用户需求。

还需要考虑现有的品牌和内容指南。

例如，部署在企业软件平台上处理客户支持查询的聊天机器人，其语气和角色将与设计用于在新生周期间帮助学生在 WhatsApp 上查询的代理不同。

### 设计对话

对话流程是用户与对话代理之间交互的序列。

对话设计师需要优先考虑现有用例，以了解代理需要执行哪些任务，以及如何构建对话来实现这一目标。

#### 意图澄清、话语创建和实体澄清

意图代表了用户的意图。例如，意图可能是查询订单状态或预订航班。每个意图都与一组话语相关联，这些话语是用户可能用来表达该意图的短语。例如，对于检查航班状态的意图，话语可能是“*我的航班什么时候起飞？*”或“*我的航班* *准时吗？*”。

实体是聊天机器人需要用来实现意图的具体信息片段。例如，对于预订航班的意图，实体可能包括出发城市、目的地城市和旅行日期。理解每种实体及其不同条目是对话设计师的工作。常见的实体通常比较直接，因为它们得到了对话人工智能模型的支撑。然而，如果需要自定义实体，每个都需要单独获取。例如，一个狗训练聊天机器人可能需要理解所有不同的狗品种。

#### 对话设计

用户旅程图

设计师会仔细编写对话和响应的不同路径。这些路径基于潜在的用户输入，其中需要收集信息以使用户能够表达他们的需求，并使代理收集回答查询所需的值。设计师从通常所说的“快乐路径”开始，这是通过对话实现目标的最简单途径，然后扩展以处理对话周围的边缘情况。

设计需要支持其他情境边缘情况，例如未处理的意图、不匹配的意图、输入时，以及用户尝试引导对话的任何其他方式。这里有很多东西需要记录。随着对话的多次转折，这些设计可能会变得复杂，因为对话通常不是线性的，用户可能会改变话题或提出意外的问题。这是对话设计师在设计中包含这些内容的职责。

对话设计可以通过多种不同的方法在项目利益相关者之间共享，如下所示：

+ 最后一步是编写聊天机器人的实际回复文本。这涉及到使用有说服力和引人入胜的语言引导用户通过对话。文案应反映聊天机器人的个性，并与品牌的语气和风格保持一致。对于拥有数百甚至数千个回复的大型代理，挑战通常在于确保一致性，尤其是如果有几个对话设计师同时或随着时间的推移在一个项目上工作。随着对话式 AI 项目的成熟，这种情况发生的可能性更大。由于每个参与者都会为项目带来自己的风格，语气可能会偏离代理的原始个性和品牌指南。
+ 电子表格
+ 模拟代码
+ 对话管理软件，例如 Voiceflow

根据项目规模、团队和预算，以及个人偏好，没有一种适合所有对话设计工具的方法。只要它们易于迭代和协作，这些设计通常会在签署前被多个不同的团队触及。然而，一些更受欢迎的对话管理工具提供了比设计和协作更多的功能，并包括一些利用 LLMs 的非常有用的功能。这将在下一节中介绍。

### 写作

对话设计师的职责是创建交互的细节。这包括设计用户与对话代理之间的对话流程。它包括定义聊天机器人将用于引导对话的提示、用户响应和代理的回复。对话应该设计得自然且引人入胜，并引导用户实现他们的目标。

现在我们已经涵盖了对话设计师的角色以及对话设计实施对话式人工智能解决方案之前构成该过程的具体任务，现在是时候看看 ChatGPT 可以在这些特定的工作流程中如何被利用了。

# 在对话设计中与 ChatGPT 的实际应用合作

从我们对对话设计所需执行的任务的理解来看，很容易看出在某些领域，我们可以利用 ChatGPT 来帮助完成这些任务。一些最受欢迎的对话设计工具也提供了作为其功能一部分执行这些任务的能力。

小贴士

记住，ChatGPT 是一个对话设计工具，而不是对话设计最佳实践的替代品。

## 使用 ChatGPT 进行意图聚类

意图是大多数传统对话式人工智能代理的核心概念。意图的存在是为了定义用户的意图，并且每个意图都需要一组语句来触发这个意图。许多对话式人工智能实现都是从大量的实时聊天数据、语音转录或其他非结构化文本数据开始的，这些数据将形成聊天机器人或语音界面需要支持的任务或意图的基础。

### 意图聚类有什么用？

一个对话式人工智能项目可能还处于起步阶段。它也可能是一个在重压下使用或主题内容经常变化的成熟项目。通常，对话设计师或 AI 训练员的任务是使用这些数据通过聚类非结构化训练数据或语句来理解和优先排序意图。

例如，如果你正打算从实时聊天转向聊天机器人自动化，你可能有一大堆历史聊天记录。你需要查看这些记录并决定哪些常见问题或意图被问得最多。同样，处理特定流动主题（如假日）的聊天机器人或语音助手可能需要定期更新以回答由外部因素引起的新问题。这些新问题可以通过聚类来突出显示。

### 什么是意图聚类？

意图聚类本质上意味着查看大量数据并寻找语义相似句子的分组。因此，对于我们的用例，我们将查看我们的非结构化聊天数据，并根据语义相似的意义进行分组，这样我们就可以开始浮现意图。

在过去，通过聚类进行意图浮现的过程涉及使用嵌入的复杂过程，或者使用如 HumanFirst 之类的专有解决方案。这个过程将遵循以下步骤：

1. **数据收集**：组装你想要分析的文本数据集合。这可能包括科学文章的集合到用户生成内容的数据库。
2. **嵌入生成**：使用 TensorFlow 等机器学习库、Word2Vec 等服务或**双向编码器表示的 Transformer**（**BERT**）来生成文本数据的相似性嵌入。这些嵌入是高维向量表示，能够捕捉文本的语义内容。因此，如果一个文本与另一个文本具有相似的意义，那么这些嵌入将更接近。
3. **聚类算法**：将无监督机器学习算法（如 K-means）应用于生成的嵌入。这些算法根据点之间的密度和距离将高维嵌入空间分离成聚类。
4. **聚类分析**：一旦完成，应该有一组包含语义相似文本的话语聚类。分析这些聚类可以揭示意图或问题，然后可以用来训练基于意图的机器学习模型。

在本质上，在这个上下文中，聚类是一种无监督技术，它使用语义嵌入将相似文本分组在一起，有助于发现非结构化文本数据大型文本数据集中的潜在意图。

### 学习如何使用 ChatGPT 创建意图聚类

当你遵循提示工程的基本规则时，使用 ChatGPT 实现这一点很简单：指令、上下文、输入数据和输出指示器。我们将在*第四章*中更详细地介绍更多提示工程的示例。

对于我们的意图，提示可能看起来像以下这样。重要的是要注意，设计提示是一个迭代过程，有时需要实验才能得到你想要的结果。

对于我们的第一个示例，我们正在考虑为我们的大学网站创建一个聊天机器人，该机器人将回答有关大学的问题。我们有一组从实时聊天实现中收集的非结构化话语。

对于这个示例，我们在提示中使用了指令、输入数据和输出指示器。指令和输入数据处理告诉 ChatGPT 我们想要什么以及使用哪些话语。输出指示器还显示了我们想要的输出格式。在这种情况下，JSON 将最有用，因为我们正在考虑将意图或话语作为自动化过程的一部分使用。该模型还会处理其他输出格式，如 CSV。它看起来像这样：

```py
Look at the following utterances from livechat transcripts and cluster them into intents
Utterances:   "can you tell me where is the college located", "where's the college", "where is college located", "how can I reach college","whats is the college address", "whats the Syllabus for IT", "what is the Information Technology syllabus"," "Whats my next lecture"
Output: Return as JSON in the following format-{"intent": {name},"utterance":{utterances}}
```

结果应该看起来像以下这样：

```py
[
  {
    "intent": "Get_College_Location",
    "utterances": ["can you tell me where is the college located", "where's the college", "where is college located", "how can I reach college"]
  },{
    "intent": "Get_College_Address",
    "utterances": ["whats is the college address"]
  }
]
```

除了通过 ChatGPT 界面手动创建意图外，还可以通过直接使用 ChatGPT API 进一步自动化此过程。

### 扩展示例以创建意图

考虑到我们的聊天机器人用例，我们可能希望通过创建更多的意图来构建我们的意图集。例如，如果你的实时聊天数据有限，并且你希望扩展到其他意图，你可以使用 ChatGPT 执行一个任务，利用你现有的某些意图和话语来创建更多的意图和话语。

让我们通过使用我们之前示例的输出来创建我们的提示，提示意图聚类，您可以在提示中看到`{input_data}`占位符：

```py
Look at the following intents and utterances for a chatbot which will answer questions about a college, these JSON objects consist of an array of intent objects, each of which includes a name and a list of corresponding utterances.
Create another 5 examples of intents and ensure that each intent has 10 utterances:
Intents:
{input_data}
Output: Return as JSON in the following format-{"intent": {name},"utterance":{utterances}}
```

如果我们运行这个提示，我们可以看到这效果很好。这是输出：

```py
[
  {
    "intent": "Get_College_Events",
    "utterances": ["Whats happening on Tuesday","What are the upcoming events?", "Can you tell me about any college events?", "What's happening on campus?", "What events are scheduled this month?", "Is there a college event this week?", "Are there any sports events coming up?", "When is the next cultural fest?", "Are there any seminars or workshops?", "What's the college event calendar?", "Are there any academic events happening soon?"]
  },
  {
    "intent": "Inquire_About_College_Facilities",
    "utterances": ["What facilities are available in the college?", "Does the college have a library?", "Can you tell me about the sports facilities?", "What are the lab facilities in the college?", "Are there any on-campus cafeterias?", "Does the college have a gym?", "Are there any hostel facilities?", "Does the college have a swimming pool?", "Tell me about the medical facilities", "Are there any recreational facilities in the college?"]
  },
...
 ]
```

## 理解话语和实体生成

在现代对话式 AI 系统中，意图和实体是至关重要的组件，它们使系统能够理解和处理人类语言，从而实现更自然和有效的对话。创建这些元素的任务是对话设计师最常见的任务之一。这些元素可以用来训练我们用于对话式 AI 平台的机器学习模型。

### 创建话语

在之前的*如何使用 ChatGPT 创建意图聚类*部分，我们探讨了如何从非结构化训练数据中聚类话语以提取意图。ChatGPT 也可以用来创建话语。

如果我们没有足够的话语来满足特定的意图，我们可以提示 ChatGPT 为特定意图创建一组话语，如下所示：

```py
Consider a "Get_College_Events" intent for a chatbot which will answer questions about college events.
Create another 10 examples of utterances for each intent:
Output: Return as JSON in the following format-{"intent": {name},"utterance":{utterances}}
```

结果令人惊讶地好：

```py
[
  {
    "intent": "Get_College_Events",
    "utterances": ["What's happening in college this week?", "Tell me about the upcoming college events.", "Are there any events in college next month?", "Is there a sports meet this year?", "What are the details of the cultural fest?", "When is the next science fair?", "Is there any guest lecture scheduled soon?", "When is the annual college fest?", "Are there any workshops I can attend?", "Can you give me a list of events for this semester?"]
  }
]
```

我们还可以更具体地说明话语的类型。例如，如果我们想要更广泛的话语范围，我们可以提示 ChatGPT 提供更长的尾例。让我们以“获取大学位置”意图用例为例，并将长尾话语添加到现有话语中：
