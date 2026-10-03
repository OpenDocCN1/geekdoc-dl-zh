
```py
# Define a system prompt that gives the bot context throughout the conversation and will be amended with content from our knowledge base.
SYSTEM_PROMPT = '''
You are a helpful Q/A bot that can only reference material from a knowledge base.
All context was pulled from a knowledge base.
If a user asks anything that is not "from the knowledge base", say that you cannot answer.
'''

# Define the ChatbotGPT class
class ChatbotGPT():

    # Define the constructor method for the class
    def __init__(self, system_prompt, threshold=.8):
        # Initialize the conversation list with the system prompt as the first turn
        # Set a threshold for the similarity score between the user's input and the knowledge base
        pass

    # Define a method to display the conversation in a readable format
    def display_conversation(self):
        # Iterate through each turn in the conversation
        # Get the role and content of the turn
        # Print out the role and content in a readable format
        pass

    # Define a method to handle the user's input
    def user_turn(self, message):
        # Add the user's input as a turn in the conversation
        # Get the best matching result from the knowledge base using Pinecone
        # Check if the confidence score between the user's input and the document meets the threshold
        # Add the context from the knowledge base to the system prompt if we meet the threshold
        # Generate a response from the ChatGPT model using OpenAI's API
        # Add the GPT-3.5 response as a turn in the conversation
        # Return the assistant's response
        pass
```

使用 GPT-4 的完整代码实现可以在本书的仓库中找到，图 3.14 展示了我们可以与之进行的示例对话。

![图片](img/03fig14.jpg)

**图 3.14** *询问我们的机器人关于 BoolQ 数据集中的信息，它会给出连贯且对话式的回答，而当我询问巴拉克·奥巴马的年龄（这是知识库中不存在的信息）时，尽管这是 AI 可能尝试使用的常识，但它礼貌地拒绝回答。*

作为测试的一部分，我决定尝试一些不同寻常的事情，并在同一向量数据库（感谢 Pinecone）中创建了一个新的命名空间，并从我喜欢的一款星球大战主题卡牌游戏的 PDF 中提取了文档。我想使用聊天机器人来询问关于游戏的基本问题，并让 ChatGPT 检索手册的部分内容来回答我的问题。图 3.15 就是结果！

![图片](img/03fig15.jpg)

**图 3.15** *针对新知识库（卡牌游戏手册）的相同架构和系统提示。现在我可以询问手册中的问题，但我的 BoolQ 问题已不再在范围内。*

如果我可以这么说，那真是太不错了。

### 摘要

提示工程，即设计和优化提示以提升语言模型性能的过程，可以是一件有趣、迭代且有时颇具挑战性的工作！我们看到了许多如何开始的技巧和窍门，例如理解对齐、直接提问、少样本学习、输出结构化、提示角色以及跨模型使用提示。我们还利用 ChatGPT 的提示界面构建了自己的聊天机器人，该机器人能够连接到我们在上一章中构建的 API。

精通提示工程与有效写作之间存在强烈的关联。一个精心设计的提示为模型提供清晰的指令，从而产生与期望响应高度一致的输出。当人类能够从给定的提示中理解并创建预期的输出时，这表明该提示结构良好且对 LLM 有用。然而，如果一个提示允许多个响应或总体上模糊不清，那么它可能对 LLM 来说过于含糊。提示工程与写作之间的这种平行关系突显了编写有效提示的艺术更像是在制定数据标注指南或进行技巧性写作，而不是类似于传统工程实践。

提示工程是提高语言模型性能的重要过程。通过设计和优化提示，语言模型可以更好地理解和响应用户输入。在后续章节中，我们将重新探讨提示工程，并涉及一些更高级的主题，如 LLM 输出验证、思维链提示以迫使 LLM 大声思考，以及将多个提示链接到更大的工作流程中。
