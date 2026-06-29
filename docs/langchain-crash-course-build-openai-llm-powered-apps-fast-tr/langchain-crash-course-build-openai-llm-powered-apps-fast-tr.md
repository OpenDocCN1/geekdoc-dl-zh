# LangChain 速成课：构建 OpenAI LLM 驱动应用：使用 Python 快速构建 OpenAI LLM 驱动应用




# &+ $ 3 7 ( 5 , 6 3 / ( & $ , 1 6

在本指南中，我们将展示如何将LLM提示链接在一起。

## 导入模块

```python
from langchain import LLMChain
from langchain.prompts import PromptTemplate
```

## 基本提示模板

一个基本的提示模板需要两个输入：
- 一个主题
- 一种语言

```python
from langchain import OpenAI

llm = OpenAI(temperature=0.5)
```

## 创建链

首先，我们需要定义这些链。我们将创建两个链：
1. 一个根据主题生成Medium文章标题的链。
2. 一个根据标题生成内容的链。

### 标题链

```python
title_template = PromptTemplate(
    input_variables=["topic", "language"],
    template="Give me a medium article title on {topic} in {language}"
)

title_chain = LLMChain(llm=llm, prompt=title_template)
```

### 内容链

```python
content_template = PromptTemplate(
    input_variables=["title"],
    template="Write a medium article based on this title: {title}"
)

content_chain = LLMChain(llm=llm, prompt=content_template)
```

## 链接链

现在，我们可以将两个链链接在一起。标题链的输出将作为内容链的输入。

```python
from langchain.chains import SimpleSequentialChain

overall_chain = SimpleSequentialChain(
    chains=[title_chain, content_chain],
    verbose=True
)
```

## 运行链

最后，我们可以使用一个主题和一种语言来运行整个链。

```python
result = overall_chain.run(topic="aeroplane", language="english")
print(result)
```

### 输出

输出将是一篇关于飞机的英文Medium文章。

## 扩展链

我们可以轻松地扩展此模式以添加更多链。例如，我们可以添加一个生成引言的链，一个生成正文的链，以及一个生成结论的链。

### 单链示例

```python
from langchain import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = OpenAI(temperature=0.5)

prompt = PromptTemplate(
    input_variables=["topic"],
    template="Give me a short poem about {topic}"
)

chain = LLMChain(llm=llm, prompt=prompt)

result = chain.run(topic="life")
print(result)
```

### 并行链示例

我们也可以并行运行链。例如，我们可以同时生成一个标题和一个摘要。

```python
from langchain.chains import ParallelChain

title_chain = LLMChain(llm=llm, prompt=title_template)
summary_chain = LLMChain(llm=llm, prompt=summary_template)

parallel_chain = ParallelChain(
    chains=[title_chain, summary_chain],
    input_variables=["topic", "language"]
)

result = parallel_chain.run(topic="aeroplane", language="english")
print(result)
```

## 结论

链是构建复杂LLM应用程序的一种强大方式。通过组合简单的链，我们可以创建能够执行各种任务的复杂工作流。
