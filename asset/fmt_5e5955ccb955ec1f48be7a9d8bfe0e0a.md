
在这种特殊情况下，我们的目标是在单个请求期间保持在 Open AI 模型令牌限制内创建大约 60-80 个民事案件的名称。为了实现这一目标，我们将利用 Python f-string。我们将包括一个名为`number_of_cases`的变量，以便在需要修改指定生成案例数量的数量时使用。

```
generate_civil_cases_names_template = """
你是一名律师和法律专家。生成{number_of_cases}个民事案件名称。\n{format_instructions}
"""
```

为了以列表格式实现所需的输出，我们可以利用 LangChain 的列表解析器。这个解析器旨在返回一个逗号分隔的项目列表。然而，为了获得正确的输出，有两个重要的步骤需要遵循：

### 步骤 1：为提示定义格式说明

第一步涉及调用`ComaSeparatedListOutputParser()`类对象。这个对象将允许我们访问`get_format_instructions`方法。通过在对象上调用这个方法，我们可以检索包含格式说明的字符串，稍后将其合并到我们的提示中：

```
output_parser = CommaSeparatedListOutputParser()
format_instructions = output_parser.get_format_instructions()
```

### 步骤 2：格式化实际输出

一旦我们获得了输出，我们将继续格式化从模型获得的文本。

让我们讨论一下提示的创建。要使用提示，我们必须创建`PromptTemplate`类的一个实例。这涉及指定模板、输入变量和部分变量以及格式说明的指令：

```
prompt = PromptTemplate(
    template=generate_civil_cases_names_template,
    input_variables=["number_of_cases"],
    partial_variables={"format_instructions": format_instructions},
)
```

为了继续，定义一个模型是至关重要的。为了我们的目的，我们利用了一个 Open AI 模型，尽管 LangChain 支持许多其他备选方案。`OpenAI`类对象中的标准模型是`text-davinci-003`。`temperature`和`max_tokens`是控制模型输出的参数。`Temperature`确定生成文本的随机性，而`max_tokens`是在提示和完成之间生成的最大标记数。

```
model = OpenAI(temperature=0.9, max_tokens=4000)
```

下一步是将输入传递给模型：

```
_input = prompt.format(number_of_cases="80")
output = model(_input)
```

最后，我们解析输出以获得民事案件流程的列表对象：

```
processes_list = output_parser.parse(output)
return list_of_processes
```

现在我们有了一系列民事案件名称，我们将生成内容。

## 生成民事案件内容

首先，让我们为我们的民事案件创建一个目录：

```
def generate_civil_cases(processes_list):
    if not os.path.exists("civil_cases"):
        os.makedirs("civil_cases")
```

我们希望以可重复的方式生成每个民事案件，这就是为什么我们再次使用提示模板。我们使用了一个包含变量`civil_case_name`的 Python f-string，它将在每次迭代中更改：

```
generate_civil_case_template = """
你是一名律师和法律专家。生成民事案件内容：{civil_case_name}。包括标题，当事人的全名，背景，主张，证据，法律问题和程序状态。
"""
```

当我们有简单的用例时，单独使用 LLMs 就可以了。但是，随着应用变得更加复杂，链式 LLMs 可能会派上用场。让我们看看如何实现一个简单的`LLMChain`，它接受一个提示模板，用用户输入进行格式化，并从 LLM 返回一个响应。

```
llm = OpenAI(temperature=0.9, max_tokens=4000)
prompt = PromptTemplate(
    input_variables=["civil_case_name"],
    template=generate_civil_case_template,
)
chain = LLMChain(llm=llm, prompt=prompt)
```

我们在循环中调用链，以生成并保存民事案件：

```
for i, process in enumerate(list_of_processes, start=1):
    legal_process_content = chain.run(process)
    doc = Document()
    doc.add_paragraph(legal_process_content)
    doc.save(f"civil_cases/civil_case_{i}.docx")
```

以下是完整的代码供参考：

```
from langchain import PromptTemplate
from langchain.llms import OpenAI
from langchain.chains import LLMChain
from langchain.output_parsers import CommaSeparatedListOutputParser
import os
from docx import Document
from typing import List

def generate_civil_cases_names() -> List[str]:
    generate_civil_cases_names_template = """
你是一名律师和法律专家。生成 {number_of_cases} 民事案件名称。\n{format_instructions}
"""
    output_parser = CommaSeparatedListOutputParser()
    format_instructions = output_parser.get_format_instructions()
    prompt = PromptTemplate(
        template=generate_civil_cases_names_template,
        input_variables=["number_of_cases"],
        partial_variables={"format_instructions": format_instructions},
    )
    model = OpenAI(temperature=0.9, max_tokens=4000)
    _input = prompt.format(number_of_cases="80")
    output = model(_input)
    processes_list = output_parser.parse(output)
    return list_of_processes

def generate_civil_cases(processes_list):
    if not os.path.exists("civil_cases"):
        os.makedirs("civil_cases")
    generate_civil_case_template = """
你是一名律师和法律专家。生成民事案件内容：{civil_case_name}。包括标题，当事人的全名，背景，主张，证据，法律问题和程序状态。
"""
    llm = OpenAI(temperature=0.9, max_tokens=4000)
    prompt = PromptTemplate(
        input_variables=["civil_case_name"],
        template=generate_civil_case_template,
    )
    chain = LLMChain(llm=llm, prompt=prompt)
    for i, process in enumerate(list_of_processes, start=1):
        legal_process_content = chain.run(process)
        doc = Document()
        doc.add_paragraph(legal_process_content)
        doc.save(f"civil_cases/civil_case_{i}.docx")

if __name__ == "__main__":
    process_names = generate_civil_cases_names()
    generate_civil_cases(process_names)
```

代码从介绍`generate_civil_cases_names`函数开始。这个函数利用 LangChain 的`PromptTemplate`和`OpenAI`模型生成一个案例名称列表。为了确保正确的格式，输出然后通过`output_parser`进行处理。接下来，我们有`generate_civil_cases`函数，它将生成的案例名称列表作为参数。在这个函数内部，`LLMChain`被用来通过迭代过程为每个案例单独生成内容。生成的案例将被用作后续语义搜索部分的输入。

## 语义搜索

现在我们有了一个民事案件数据库，我们希望我们的应用能够进行语义搜索，以返回所有对于一名准备审判的律师相关的案件。

这个想法是获取所有的民事案件，然后使用一个模型将它们转换为向量表示（嵌入）并将它们存储在一个特殊的向量数据库 - 向量存储中。例如，一旦律师输入一个查询，比如*我在寻找有关财务损失的案例*，接下来将执行以下步骤：

1. 将查询转换为向量表示 - 嵌入查询
2. 在嵌入查询和嵌入民事案件之间进行相似性检查
3. 从数据库中检索相关向量

## 嵌入民事案件并将其存储在 Pinecone 向量存储中

让我们开始导入所需的库和模块：

```
from langchain.document_loaders import DirectoryLoader
from langchain.vectorstores import Pinecone
from langchain.embeddings import OpenAIEmbeddings
import pinecone
import os
```

我们将使用 Open AI 嵌入模型嵌入文档，然后将它们存储在 Pinecone 向量存储中。

首先要做的是加载民事案件。为此，`DirectoryLoader`类对象将加载指定目录中的所有文件。请注意，默认情况下，`DirectoryLoader`使用`UnstructuredLoader`类来加载文档。如果您需要加载不同（结构化）类型的文档，可以使用不同的加载器类。例如，如果您想加载 Python 源代码文件，可以使用`PythonLoader`类：

```
def embed_and_store_documents():
    loader = DirectoryLoader("civil_cases", glob="*.docx")
    documents = loader.load()
```

让我们定义嵌入模型：

```
embeddings_model = OpenAIEmbeddings()
```

现在，让我们深入了解 Pinecone 的功能。Pinecone 充当向量数据库，使我们能够有效地存储嵌入数据并发送查询。在使用 Pinecone 之前，我们需要创建一个索引，这个索引作为我们数据的容器。

在创建 Pinecone 索引时，我们必须指定我们想要使用的相似性度量，比如余弦相似度。这个度量有助于根据向量空间中它们与查询的接近程度来找到最相关的向量。此外，我们需要定义我们正在处理的向量的维度。在我们将使用的 OpenAI 的嵌入模型`text-embedding-ada-002`的情况下，输出向量的维度为 1536。

创建索引后，我们可以通过将 API 密钥和环境名称添加到环境变量中来继续进行。这一步确保我们的 Pinecone 客户端具有必要的授权来访问数据库。此外，我们需要提供我们创建的索引的名称。这些信息使我们能够有效地初始化 Pinecone 客户端，提供与向量存储的无缝交互。

```
pinecone.init(
    api_key=os.environ['PINECONE_API_KEY'], environment=os.environ['PINECONE_ENV']
)
index_name = "legal-documents-search"
```

最后，通过这一行代码，所有文档都将被嵌入并存储在 Pinecone 中。这些 ready-to-use 的部分是 LangChain 的巨大力量：

```
Pinecone.from_documents(
    documents, embeddings_model, index_name=index_name
)
```

这是完整的代码供参考：

```
from langchain.document_loaders import DirectoryLoader
from langchain.vectorstores import Pinecone
from langchain.embeddings import OpenAIEmbeddings
import pinecone
import os

def embed_and_store_documents():
    loader = DirectoryLoader("civil_cases", glob="*.docx")
    documents = loader.load()
    embeddings_model = OpenAIEmbeddings()
    pinecone.init(
        api_key=os.environ['PINECONE_API_KEY'], environment=os.environ['PINECONE_ENV']
    )
    index_name = "legal-documents-search"
    Pinecone.from_documents(
        documents, embeddings_model, index_name=index_name
    )

if __name__ == "__main__":
    embed_and_store_documents()
```

代码片段首先通过使用`DirectoryLoader`加载民事案件。这个加载器从指定的目录中检索所有具有指定扩展名的文件。然后，我们定义嵌入模型并初始化 Pinecone 客户端。最后一步是使用客户端将加载的文件进行嵌入并存储在 Pinecone 向量存储中。

## 相似性搜索和检索相关数据

最后一部分是检索相关数据。首先，我们要嵌入律师提出的查询并进行相似性搜索。一旦找到最接近的结果，我们希望将民事案例文件的名称返回给用户。让我们从必要的导入开始：

```
from langchain.vectorstores import Pinecone
from langchain.embeddings import OpenAIEmbeddings
from langchain.embeddings.openai import OpenAIEmbeddings
import pinecone
import os
```

为了嵌入律师的查询，我们将再次使用 Open AI 的嵌入模型：

```
def retrieve_relevant_cases(query):
    embeddings_model = OpenAIEmbeddings()
```

现在我们有了一个包含我们的民事案件的现有索引，我们可以使用`from_existing_index`方法创建一个`docsearch`对象，用于相似性检查：

```
index_name = "legal-documents-search"
pinecone.init(
    api_key=os.environ["PINECONE_API_KEY"], environment=os.environ["PINECONE_ENV"]
)
docsearch = Pinecone.from_existing_index(index_name, embeddings_model)
```

如果我们将查询如“关于财务损失的案例”传递给`docsearch`对象调用`similarity_search`方法，将会发生以下情况：查询将使用`OpenAIEmbeddings`对象中定义的默认模型进行嵌入，执行相似性搜索并返回所有相关文件：

```
docs = docsearch.similarity_search(query)
```

最后，由于我们正在寻找特定的文件，我们希望返回存储在元数据中的这些文件的名称：

```
sources = [doc.metadata["source"] for doc in docs]
```

这是检索相关民事案例的完整代码：

```
from langchain.vectorstores import Pinecone
from langchain.embeddings import OpenAIEmbeddings
from langchain.embeddings.openai import OpenAIEmbeddings
import pinecone
import os

def retrieve_relevant_cases(query):
    embeddings_model = OpenAIEmbeddings()
    index_name = "legal-documents-search"
    pinecone.init(
        api_key=os.environ["PINECONE_API_KEY"], environment=os.environ["PINECONE_ENV"]
    )
    docsearch = Pinecone.from_existing_index(index_name, embeddings_model)
    docs = docsearch.similarity_search(query)
    sources = [doc.metadata["source"] for doc in docs]
    return sources
```
