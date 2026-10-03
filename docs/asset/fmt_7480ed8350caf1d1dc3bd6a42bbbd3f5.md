
# 聊天机器人实现练习

## 练习 1：基于规则的聊天机器人

**任务：** 实现一个基于规则的聊天机器人，根据预定义的规则匹配用户输入并返回响应。

**解决方案：**

```python
def rule_based_chatbot(user_input):
    rule_based_responses = {
        "hello": "Hello! How can I help you today?",
        "how are you?": "I'm just a chatbot, but I'm here to assist you!",
        "what is your name?": "I am ChatBot, your virtual assistant.",
        "bye": "Goodbye! Take care!"
    }
    user_input_lower = user_input.lower()
    return rule_based_responses.get(user_input_lower, "I'm still learning. Can you please rephrase?")

# Test the chatbot
while True:
    user_input = input("You: ")
    if user_input.lower() == "exit":
        print("ChatBot: Goodbye! Have a great day!")
        break
    response = rule_based_chatbot(user_input)
    print(f"ChatBot: {response}")
```

## 练习 2：基于检索的聊天机器人

**任务：** 实现一个基于检索的聊天机器人，使用 `TF-IDF` 向量化器和余弦相似度将用户查询与预定义的响应进行匹配。

**解决方案：**

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

corpus = [
    "Our office is open from 9 AM to 5 PM, Monday to Friday.",
    "We are located at 123 Main Street, Anytown, USA.",
    "We offer web development, mobile app development, and digital marketing services."
]

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(corpus)

def retrieval_based_chatbot(user_input):
    user_input_vector = vectorizer.transform([user_input])
    similarities = cosine_similarity(user_input_vector, X)
    response_index = similarities.argmax()
    return corpus[response_index]

# Test the chatbot
while True:
    user_input = input("You: ")
    if user_input.lower() == "exit":
        print("ChatBot: Goodbye! Have a great day!")
        break
    response = retrieval_based_chatbot(user_input)
    print(f"ChatBot: {response}")
```

## 练习 3：生成式聊天机器人

**任务：** 使用现有的 `Seq2Seq` 模型实现一个简单的生成式聊天机器人来生成响应。在本练习中，我们将模拟使用一个预训练模型。

**解决方案：** 由于从头开始训练 `Seq2Seq` 模型很复杂，并且需要大量数据，我们将模拟响应，就好像它们是由预训练的 `Seq2Seq` 模型生成的一样。

```python
# Simulated pre-trained Seq2Seq model responses
pretrained_responses = {
    "hello": "Hello! How can I help you today?",
    "how are you?": "I'm just a chatbot, but I'm here to assist you!",
    "what is your name?": "I am ChatBot, your virtual assistant.",
    "bye": "Goodbye! Take care!"
}

def generative_chatbot(user_input):
    user_input = user_input.lower()
    return pretrained_responses.get(user_input, "I'm still learning. Can you please rephrase?")

# Test the chatbot
while True:
    user_input = input("You: ")
    if user_input.lower() == "exit":
        print("ChatBot: Goodbye! Take care!")
        break
    response = generative_chatbot(user_input)
    print(f"ChatBot: {response}")
```

## 练习 4：混合聊天机器人

**任务：** 实现一个混合聊天机器人，对常见问候使用基于规则的响应，对其他查询使用自学习（基于检索）的响应。

**解决方案：**

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

corpus = [
    "Our office is open from 9 AM to 5 PM, Monday to Friday.",
    "We are located at 123 Main Street, Anytown, USA.",
    "We offer web development, mobile app development, and digital marketing services."
]

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(corpus)

def hybrid_chatbot(user_input):
    rule_based_responses = {
        "hello": "Hello! How can I assist you today?",
        "hi": "Hi there! What can I do for you?",
        "bye": "Goodbye! Have a great day!"
    }
    user_input_lower = user_input.lower()
    if user_input_lower in rule_based_responses:
        return rule_based_responses[user_input_lower]
    else:
        user_input_vector = vectorizer.transform([user_input])
        similarities = cosine_similarity(user_input_vector, X)
        response_index = similarities.argmax()
        return corpus[response_index]

# Test the chatbot
while True:
    user_input = input("You: ")
    if user_input.lower() == "exit":
        print("ChatBot: Goodbye! Have a great day!")
        break
    response = hybrid_chatbot(user_input)
    print(f"ChatBot: {response}")
```

## 练习 5：通过增加更多响应来增强混合聊天机器人

**任务：** 通过添加更多基于规则的响应和扩展基于检索的语料库来增强混合聊天机器人。

**解决方案：**

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

corpus = [
    "Our office is open from 9 AM to 5 PM, Monday to Friday.",
    "We are located at 123 Main Street, Anytown, USA.",
    "We offer web development, mobile app development, and digital marketing services.",
    "You can contact us at support@company.com.",
    "Our phone number is (123) 456-7890."
]

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(corpus)

def enhanced_hybrid_chatbot(user_input):
    rule_based_responses = {
        "hello": "Hello! How can I assist you today?",
        "hi": "Hi there! What can I do for you?",
        "what is your phone number?": "Our phone number is (123) 456-7890.",
        "what is your email address?": "You can contact us at support@company.com.",
        "bye": "Goodbye! Have a great day!"
    }
    user_input_lower = user_input.lower()
    if user_input_lower in rule_based_responses:
        return rule_based_responses[user_input_lower]
    else:
        user_input_vector = vectorizer.transform([user_input])
        similarities = cosine_similarity(user_input_vector, X)
        response_index = similarities.argmax()
        return corpus[response_index]

# Test the chatbot
while True:
    user_input = input("You: ")
    if user_input.lower() == "exit":
        print("ChatBot: Goodbye! Have a great day!")
        break
    response = enhanced_hybrid_chatbot(user_input)
    print(f"ChatBot: {response}")
```
