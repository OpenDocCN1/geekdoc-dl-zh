![](resources/title_page.png)

![OpenAI GPT For Python Developers](resources/title_page.png)

## OpenAI GPT For Python Developers

### The art and science of AI-powered apps with GPT-4, Whisper, Weaviate, and beyond

#### Aymen El Amri @eon01

This book is for sale at [http://leanpub.com/openaigptforpythondevelopers](http://leanpub.com/openaigptforpythondevelopers)

This version was published on 2024-02-14

![publisher's logo](resources/leanpub-logo.png)

*   *   *   *   *

This is a [Leanpub](https://leanpub.com) book. Leanpub empowers authors and publishers with the Lean Publishing process. [Lean Publishing](https://leanpub.com/manifesto) is the act of publishing an in-progress ebook using lightweight tools and many iterations to get reader feedback, pivot until you have the right book and build traction once you do.

*   *   *   *   *

© 2023 - 2024 Aymen El Amri @eon01

## Table of Contents

## Guide

1.  [Begin Reading](#chap00.xhtml)

# Preface

When asked about my profession, I often find it hard to provide a simple answer. My career has led me through various paths and roles over time. As someone deeply passionate about learning and exploring new things, I’ve had the opportunity to work in numerous fields.

I’ve worked in software development, advertising, marketing, network and telecom, systems administration, training, technical writing, computer repair, and other fields. I’ve always been driven by the desire to learn more and expand my horizons. As I learned new technologies, met new people, and explored new concepts, my mind became more open and my perspective widened. I began to see connections and possibilities that I had never seen before.

The more I learned, the more I desired to teach, even for free sometimes. I cherish the moment when someone finally gets a concept they’ve been struggling with. Being a teacher at heart, I’ve always enjoyed sharing my knowledge.

This is precisely what inspired me to write this guide.

While writing this guide, I constantly considered its future readers. My aim was to create an accessible, easy-to-follow guide on NLP, GPT, and related topics for Python developers with limited knowledge in these areas. My goal was to provide practical information that readers could use to build their own intelligent systems **without needing to spend years learning the theory behind these concepts**.

In this practical, hands-on guide, I share my knowledge and experience with OpenAI’s AI models, specifically GPT-3 and GPT-4, as well as other models. I explain how Python developers can use them to add intelligence to their new or existing applications.

This guide is designed as a step-by-step manual that covers the fundamental concepts and techniques of using AI/ML and OpenAI models, providing a hands-on approach to learning.

My inbox is always full, as I receive numerous emails. However, the most rewarding ones are from readers who have found my online guides and courses useful. Please feel free to reach out to me at [aymen@faun.dev](mailto:aymen@faun.dev) and share your testimonial - I would love to hear from you.

I hope you enjoy reading this guide as much as I enjoyed writing it.

## About the Author

Aymen El Amri is an author, entrepreneur, trainer, and polymath software engineer. He has worked in various roles, responsibilities, and projects in the technology field, including DevOps & Cloud Native, Cloud Architecture, Python, NLP, Data Science, and more.

Aymen has trained thousands of software engineers and has written multiple books and courses read by thousands of other developers and software engineers.

His teaching approach is practical, based on simplifying complex concepts into easy-to-understand language and providing real-world examples that resonate with his audience.

He founded projects such as [FAUN](https://faun.dev/), [eralabs](https://eralabs.io/), and [Marketto](https://marketto.dev/). You can find Aymen on [Twitter](https://twitter.com/@eon01) and [Linkedin](https://www.linkedin.com/in/elamriaymen/).

# The Story of OpenAI and ChatGPT

In December 2015, a group of brilliant minds united with a shared goal: to foster and develop friendly AI for the benefit of all humanity.

[Sam Altman](https://en.wikipedia.org/wiki/Sam_Altman), [Elon Musk](https://en.wikipedia.org/wiki/Elon_Musk), [Greg Brockman](https://en.wikipedia.org/wiki/Greg_Brockman), [Reid Hoffman](https://en.wikipedia.org/wiki/Reid_Hoffman), [Jessica Livingston](https://en.wikipedia.org/wiki/Jessica_Livingston), [Peter Thiel](https://en.wikipedia.org/wiki/Peter_Thiel), Amazon Web Services (AWS), Infosys, and YC Research announced the establishment of OpenAI, pledging over US$1 billion to the initiative. The organization declared its intention to “freely collaborate” with other institutions and researchers by making its patents and research publicly available.

OpenAI’s headquarters are located in the Pioneer Building in San Francisco’s Mission District. In April 2016, OpenAI launched a public beta of “OpenAI Gym”, a platform for reinforcement learning research. In December 2016, OpenAI unveiled “[Universe](https://openai.com/blog/universe/)”, a software platform designed to measure and train an AI’s general intelligence across a wide array of games, websites, and other applications.

In 2018, Elon Musk stepped down from his board seat, citing “a potential future conflict of interest” with Tesla’s AI development for self-driving cars, but continued to support the organization as a donor. In 2019, OpenAI transitioned from a non-profit to a capped-profit entity, with a profit cap set at 100 times any investment. The company distributed equity to its employees and formed a partnership with Microsoft, which announced an investment of US$1 billion in the company. OpenAI subsequently announced plans to commercially license its technologies.

In 2020, OpenAI unveiled GPT-3, a language model trained on trillions of words from the internet. They also announced that an associated API, simply named “the API”, would form the basis of its first commercial product. GPT-3 is designed to answer questions in natural language, but it can also translate between languages and generate coherent improvised text. In 2021, OpenAI introduced DALL-E, a deep-learning model capable of generating digital images from natural language descriptions.

Fast forward to December 2022, OpenAI received widespread media coverage after launching a free preview of ChatGPT. According to OpenAI, the preview attracted over a million signups within the first five days. Anonymous sources cited by Reuters in December 2022 projected OpenAI’s revenue at US$200 million for 2023 and US$1 billion for 2024\. As of January 2023, the company was in discussions for funding that would value it at $29 billion.

This is the brief history of OpenAI, an artificial intelligence research laboratory composed of the for-profit OpenAI LP and its parent company, the non-profit OpenAI Inc.

Most people were unaware of OpenAI until the company released its popular ChatGPT.

The primary purpose of ChatGPT was to mimic human behavior and engage in natural conversations with people. However, the chatbot can learn and teach itself based on the conversations it has with different users. This AI has conversational capabilities and can write tutorials and code, compose music, and perform other tasks. The use cases for ChatGPT are quite diverse and potentially limitless, as users have demonstrated. Some use cases are creative (e.g., writing a rap song), others are malicious (e.g., generating malicious code or commands), and still, others are business-oriented (e.g., SEO, content marketing, email marketing, cold emails, and business productivity).

ChatGPT, standing for **G**enerative **P**re-trained **T**ransformer, is built on top of OpenAI’s GPT family of large language models (LLMs). The chatbot is fine-tuned using both supervised and reinforcement learning techniques.

GPT-3 served as the foundation for ChatGPT before the release of GPT-3.5 on March 15, 2022, followed by GPT-4 on March 14, 2023\. ChatGPT is a project that utilizes GPT-3.5 and GPT-4, and adds a web interface, memory, and more user-friendly features. After reading this guide, you will be capable of building your own chatbot, potentially better than ChatGPT, since you can customize it to your specific needs.

You may have seen the chart comparing the two versions of GPT, showing the number of parameters in GPT-3 (175 billion) and GPT-4 (100 trillion).

![](resources/intro.png)

GPT-3 vs 4

Altman referred to this viral illustration as “*complete nonsense*.”

> “*The GPT-4 rumor mill is a ridiculous thing. I don’t know where it all comes from. People are setting themselves up for disappointment, and they will be. The hype is just like… We don’t have an actual AGI, and that’s sort of what’s expected of us.*”

The internet is rife with rumors, speculations, and low-quality content. This is true even in the AI world. You might have come across numerous tutorials and books promising to teach you how to use OpenAI GPT models, only to find a collection of copy-pasted prompts from the internet. This guide is different. Learning how to use OpenAI models isn’t about having a cheat sheet of prompts; it’s about understanding the principles and techniques behind these models, how to utilize them in building your applications, and how they can integrate with your existing systems and other AI/ML tools.

Currently, many projects are leveraging OpenAI models as the backbone for their products. Some of the most notable ones include:

*   [GitHub Copilot](https://github.com/features/copilot): This uses the OpenAI Codex model, a derivative of GPT-3, fine-tuned for generating code.
*   [Copy.ai](http://copy.ai/) and [Jasper.ai](http://jasper.ai/): These are used for content generation for marketing purposes.
*   [Drexel University](https://drexel.edu/): This is used for the detection of early signs of Alzheimer’s disease.
*   [Algolia](https://www.algolia.com/): This is used to enhance their search engine capabilities.
*   Your next AI startup?

By following this guide, you’ll learn how to effectively use OpenAI models in your projects, and you might be the next one to join this list.

## About This Guide

The knowledge you’ll acquire from this guide will be applicable to the current families of GPT models (GPT-3, GPT-3.5, GPT-4, etc.) and will likely also be relevant to GPT-5, should it ever be released.

OpenAI provides APIs (Application Programming Interfaces) to access their AI. The goal of an API is to abstract the underlying models by creating a universal interface for all versions, allowing users to use GPT regardless of its version.

This guide aims to provide a comprehensive, step-by-step tutorial on how to utilize GPT-3.5 and GPT-4 in your projects via this API. It also covers other models, such as Whisper and Text-to-Speech.

If you’re developing a chatbot, an AI assistant, or a web application that utilizes AI-generated data, this guide will assist you in achieving your objectives.

If you have a basic understanding of the Python programming language and are willing to learn a few additional techniques, such as using Pandas Dataframes and some NLP methods, you possess all the necessary tools to start building intelligent systems with OpenAI tools.

Rest assured, **you don’t need to be a data scientist, machine learning engineer, or AI expert** to comprehend and implement the concepts, techniques, and tutorials presented in this guide. The explanations provided are straightforward and easy to understand, featuring simple Python code, examples, and hands-on exercises.

This guide emphasizes practical, hands-on learning and is designed to assist readers in building real-world applications. It is example-driven and provides numerous practical examples to help readers understand the concepts and apply them to real-life scenarios to solve real-world problems.

By the end of your learning journey, you will have developed applications such as:

*   Fine-tuned, domain-specific chatbots.
*   An intelligent conversational system with memory and context.
*   A semantic modern search engine using RAG and other techniques.
*   An intelligent coffee recommendation system based on your taste.
*   A chatbot assistant to assist with Linux commands
*   A fine-tuned news category prediction system.
*   An AI-to-AI autonomous discussion system to simulate human-like conversations or solve problems
*   An AI-based mental health coach trained on a large dataset of mental health conversations
*   and more!

By reading this guide and following the examples, you will be able to:

*   Understand the different models available, and how and when to use each one.
*   Generate human-like text for various purposes, such as answering questions, creating content, and other creative uses.
*   Control the creativity of GPT models and adopt the best practices to generate high-quality text.
*   Transform and edit the text to perform translation, formatting, and other useful tasks.
*   Optimize the performance of GPT models using various parameters and options such as `max_tokens`, `temperature`, `top_p`, `n`, `stream`, `logprobs`, `stop`, `presence_penalty`, `frequency_penalty`, `best_of`, and others.
*   Stem, lemmatize, and reduce your costs when using the API.
*   Understand Context Stuffing, chaining, and practice prompt engineering.
*   Implement a chatbot with memory and context.
*   Create prediction algorithms and zero-shot techniques and evaluate their accuracy.
*   Understand, practice, and improve few-shot learning.
*   Understand fine-tuning and leverage its power to create your own fine-tuned models.
*   Understand and use fine-tuning best practices
*   Practice training and classification techniques using GPT.
*   Understand embedding and how companies such as Tesla and Notion are using it.
*   Understand and implement semantic search, RAG and other advanced tools and concepts.
*   Integrate a Vector Database (e.g.: Weaviate) with your intelligent systems.

## Stay Connected

If you’re keen on staying updated with the fast-paced advancements in the Python and AI ecosystems, I warmly welcome you to join our vibrant developer community at [www.faun.dev/join](https://www.faun.dev/join). As a member of our community, you’ll receive weekly newsletters designed to keep you informed and ahead of the game. These newsletters are meticulously curated, filled with must-read tutorials, the latest news, and profound insights from leading experts in the software engineering community. By leveraging this resource, you’ll ensure that you’re always up-to-date with the latest trends and developments in the Python and AI fields, giving you an edge in your technological journey.

# How Does GPT Work?

The Generative Pre-trained Transformer, or GPT, is a generative text model. This model can produce new text by predicting what comes next based on the input it receives.

GPT-4 is another model that is larger and more performant than any previous GPT model, including GPT-1/2/3/3.5.

The 4th generation was trained on a large corpus of text, such as books, articles, and publicly accessible websites like Reddit and other forums. It uses this training data to learn patterns and relationships between words and phrases.

GPT-4’s key innovation lies in its impressive size - boasting billions of parameters - making it one of the most massive and powerful language models ever devised. Its extensive training on such a vast dataset enables it to generate human-like text, execute various natural language processing tasks, and complete tasks with impressive accuracy.

GPT is a type of neural network known as a transformer, which is specifically designed for natural language processing tasks. The architecture of a transformer is based on a series of self-attention mechanisms that allow the model to process input text in parallel and weigh the importance of each word or token based on its context.

Self-attention is a mechanism used in deep learning models for natural language processing (NLP). It allows a model to weigh the importance of different parts of a sentence or multiple sentences when making predictions. As part of the Transformer architecture, it enables a neural network to achieve satisfactory performance in NLP tasks. The concept of self-attention is based on the idea that each word in a sentence can be influenced by other words in the sentence, and the importance of each word can be determined based on its context. The original work on self-attention was introduced in the paper “[Attention is All You Need](https://arxiv.org/abs/1706.03762)”.

To better illustrate the concept of self-attention, consider the following analogy:

Imagine attending a large dinner party where everyone is sharing stories simultaneously. You’re trying to follow all the conversations around you, but naturally, you focus more on the stories that are relevant to you or contain important information. As people speak, you give your attention to the storyteller whose narrative is currently most interesting or relevant, sometimes switching focus based on new information or connections you make to other stories being told.

In this analogy, you are like the transformer model in GPT. The dinner party represents the input text, where each guest’s story is a word or token in the sequence. Your ability to listen to multiple stories at once and decide which one to focus on is similar to the self-attention mechanism. This mechanism allows the model to process all parts of the input simultaneously and determine the relevance or importance of each word in the context of all the others, much like you tuning into the most engaging story at any given moment.

Let’s see a quick code example. This is an example of using Hugging Face Transformers for GPT-2 inference:

```
 1 from transformers import pipeline
 2 generator = pipeline(
 3     'text-generation', 
 4     model = 'gpt2'
 5 )
 6 generator(
 7     "Hello, I'm a language model", 
 8     max_length = 30, 
 9     num_return_sequences=3
10 )
```

This is an example of an output from the code above:

```
 1 [
 2     {
 3         'generated_text': 
 4         "Hello, I'm a language model. So while writing this, ..."
 5     },
 6     {
 7         'generated_text': 
 8         "Hello, I'm a language model. I write and maintain ..."
 9     }
10 ]
```

By default, a model has no memory, this means that each input is processed independently, without any information being carried over from previous inputs. When GPT generates text, it doesn’t have any preconceived notions about what should come next based on previous inputs. Instead, it generates each word based on the probability of it being the next likely word given the previous input. This results in text that can be surprising and creative.

This is another example of code that uses a GPT model to generate text based on user input.

```
 1 # Import the necessary libraries
 2 from transformers import GPT2Tokenizer, GPT2LMHeadModel
 3 
 4 # Load the pre-trained GPT-2 tokenizer and model
 5 tokenizer = GPT2Tokenizer.from_pretrained('gpt2')
 6 model = GPT2LMHeadModel.from_pretrained('gpt2')
 7 
 8 # Set the model to evaluation mode
 9 model.eval()
10 
11 # Define a prompt for the model to complete
12 prompt = input("You: ")
13 
14 # Tokenize the prompt and generate text
15 input_ids = tokenizer.encode(prompt, return_tensors='pt')
16 output = model.generate(input_ids, max_length=50, do_sample=True)
17 
18 # Decode the generated text and print it to the console
19 generated_text = tokenizer.decode(output[0], skip_special_tokens=True)
20 print("AI: " + generated_text)
```

GPT-4 was designed as a general-purpose large multimodal model, which means that it can be used for a wide variety of natural language processing tasks (such as language translation, text summarization, and question answering) and multimodal tasks (such as text-to-image generation and image captioning). OpenAI has trained GPT-4, but you can base your own model on your fine-tuned datasets. This enables more creative and specific use cases, in addition to the default tasks the model can assist with, such as generating text, poetry, and stories. It can also be used for building chatbots that are experts in a specific domain, other conversational interfaces, and more!

In this guide, we will dive deep into OpenAI models (GPT, embeddings, and more) and how to use them in Python, including how to effectively utilize the API and the tools provided by the company and the AI/ML community to prototype powerful and creative tools and systems. This will not only enhance your proficiency in using the GPT API but also broaden your understanding of the concepts and techniques used in natural language processing, AI/ML and other related fields.

GPT is considered a significant advancement in natural language processing because of its extensive scale. However, some experts have voiced concerns about the possibility of the model creating prejudiced or damaging content. As with any technology, it’s super important to take a step back and consider the ethical implications of its use. This guide will not cover the ethical issues but will only focus on the practical technical aspects.

Happy coding!

# Development Environment Setup

## Notes

This guide frequently uses the “heredoc” syntax for file creation and content insertion directly from the command line or within scripts and programs.

> ℹ️ Heredoc, an abbreviation for “here document,” is a shell scripting feature that facilitates the creation of multiline strings.

The heredoc syntax starts with `<<` followed by a delimiter token of your choice, continues with the content you want to include, and concludes with the same delimiter token on a new line. This syntax is especially beneficial for scripting and programming tasks that require file generation or multiple lines of input for a command.

To use the heredoc syntax for file creation or content appending, use the following structure:

```
1 cat << EOF > filename
2 This is line #1
3 This is line #2
4 ..
5 EOF
```

In this example, `<<EOF` signifies the start of the heredoc section, and `EOF` on a separate line indicates its end. The content between these markers is redirected into “filename”. Replace “filename” with the file name you prefer and modify the content as necessary.

The primary purpose of using heredoc syntax in this guide is to enable readers to create files accurately and effortlessly with a single copy-paste action. This approach ensures that the author’s exact content is replicated in the reader’s environment, reducing the likelihood of manual errors and making the learning experience more effective.

I suggest copying and pasting the heredoc examples directly into your terminal to create the files and content as intended.

Windows users can execute the heredoc examples using the Windows Subsystem for Linux (WSL). Alternatively, you can manually create the files and paste the content using a text editor. However, I recommend using a Unix-like environment (preferably a Debian-based system) to follow the examples in this guide.

If you’re using a different system, you may need to adjust some minor details, such as the package manager, the installation process for packages, and the method for creating files and directories. This shouldn’t pose a problem, as the examples are straightforward and can be easily adapted to any system.

Another important note worth mentioning is that this guide is structured in a way where each chapter builds upon the previous one, with topics and concepts interwoven throughout to form a comprehensive understanding of the subject matter. It’s important for you to progress through the chapters sequentially, taking the time to fully grasp each section before moving on to the next. Patience and attention to detail will greatly enhance your learning experience, allowing you to fully benefit from the structured progression.

The code presented in this guide is not meant to be passively read but actively executed. Engaging with the code - running it, modifying it, and observing the outcomes—is important for a deep understanding of the concepts discussed. This hands-on approach will help you internalize the material and develop the skills necessary to apply the concepts in your own projects.

## Installing Python, pip, and a Virtual Development Environment

First and foremost, you’ll need Python. For the purposes of this guide, we’ll be using Python 3.9.5.

We’ll also be using pip, which is a package installer for Python. Pip allows you to install packages from the Python Package Index and other indexes.

Don’t worry if you don’t have Python 3.9.5 installed on your system. We’re going to create a virtual development environment, so regardless of the version you currently have, your development environment will be isolated from your system and will use Python 3.9.5.

If Python isn’t already installed on your system, head over to [www.python.org/downloads/](https://www.python.org/downloads/), download, and install one of the Python 3.x versions. The instructions you’ll need to follow will vary depending on your operating system.

To manage our development environment, we’ll be using [virtualenvwrapper](https://github.com/python-virtualenvwrapper/virtualenvwrapper). You can find the installation instructions in [the official documentation](https://virtualenvwrapper.readthedocs.io/en/latest/install.html).

```
1 pip install --upgrade pip
2 pip install virtualenv
3 pip install virtualenvwrapper
```

For Windows users, you can use the following command to install [virtualenvwrapper-win](https://github.com/davidmarble/virtualenvwrapper-win/):

```
1 pip install --upgrade pip
2 pip install virtualenv
3 pip install virtualenvwrapper-win
```

Note: If you’re accustomed to using virtualenv, Poetry, Conda, or any other environment, feel free to continue using it. There’s no need to install virtualenvwrapper in this case.

If pip isn’t installed, the simplest way to install it is by using the “[get-pip.py](https://bootstrap.pypa.io/get-pip.py)” script:

```
1 curl https://bootstrap.pypa.io/get-pip.py | python3
```

Windows users can use the following command:

```
1 curl https://bootstrap.pypa.io/get-pip.py
2 py get-pip.py
```

In summary, you should have the following packages installed on your system:

*   Python 3.9
*   Pip
*   Virtualenv
*   virtualenvwrapper (optional, as you can use virtualenv or Poetry instead)

Again, I strongly recommend Windows users to create a Debian-based virtual machine, as the examples provided in this guide were tested on a Debian-based system. While most of the commands and code snippets will work on Windows, some may need to be adapted.

Next, we’ll create a virtual environment:

```
1 mkvirtualenv -p python3.9 openaigptforpythondevelopers
```

Once it’s created, activate it:

```
1 workon openaigptforpythondevelopers
```

## Obtain Your OpenAI API Keys

The subsequent step involves generating API keys that will grant you access to the official API provided by OpenAI.

Visit [platform.openai.com](https://platform.openai.com/) to create an account, then [generate your API keys](https://platform.openai.com/api-keys).

An API key can be associated with an organization, and you’ll be prompted to create one. In this guide, we’ll name it: “**LearningGPT**”.

Ensure to store the generated secret key in a safe and accessible location. You won’t be able to retrieve it again through your OpenAI account.

## Install the Official Python Bindings

While you can interact with the API using HTTP requests from any language, this can be done either via the official Python bindings, the official Node.js library, or a community-maintained library.

In this guide, we’ll utilize the official library provided by OpenAI. Another option is [Chronology](https://github.com/OthersideAI/chronology), an unofficial library offered by OthersideAI. However, this library appears to be no longer maintained, and its use in production is not recommended.

To install the official Python bindings, execute the following command:

```
1 pip install openai==1.9.0
```

Ensure that you’re installing the library in the virtual environment we created earlier.

## Test our API Keys

Firstly, let’s set the API key and the organization ID as environment variables:

```
1 export API_KEY=xxx
2 export ORG_ID=xxx
```

Now, you can run the following command to test the API:

```
1 curl \
2   https://api.openai.com/v1/models \
3   -H 'Authorization: Bearer '$API_KEY'' \
4   -H 'OpenAI-Organization: '$ORG_ID''
```

If you only have one organization in your OpenAI account, you can run the same command without specifying the organization ID.

```
1 curl \
2   https://api.openai.com/v1/models \
3   -H 'Authorization: Bearer '$API_KEY''
```

The curl command should return a list of models provided by the API, such as “davinci”, “ada”, and many others.

The second test we’ll conduct involves using the Python SDK.

Start by creating a file named “.env”, where you’ll store the API key and organization ID:

```
1 cat << EOF > .env
2 API_KEY=$API_KEY
3 ORG_ID=$ORG_ID
4 EOF
```

To test the API using the Python SDK, execute the following code:

```
 1 cat << EOF > test_api.py
 2 import os
 3 from openai import OpenAI
 4 from pprint import pprint
 5 
 6 # reading variables from .env file, 
 7 # namely API_KEY and ORG_ID.
 8 with open(".env") as env:
 9     for line in env:
10         key, value = line.strip().split("=")
11         os.environ[key] = value
12 
13 # Initializing the API key and organization id
14 client = OpenAI(
15   api_key=os.environ['API_KEY'], 
16   organization=os.environ['ORG_ID']
17 )
18 
19 # Printing the client object
20 pprint(vars(client))
21 EOF
```

Run the above code by executing the following command:

```
1 python test_api.py
```

We’ll authenticate using the API key and organization ID in each code snippet throughout this guide. That’s why we’re organizing our code in the following manner:

Create a folder named “src” and inside it, create a file named “api.py”:

```
 1 cat << EOF > src/api.py
 2 import os
 3 from openai import OpenAI
 4 
 5 # reading variables from .env file, 
 6 # namely API_KEY and ORG_ID.
 7 with open("src/.env") as env:
 8     for line in env:
 9         key, value = line.strip().split("=")
10         os.environ[key] = value
11 
12 # Instantiating the client at module level
13 client = OpenAI(
14   api_key=os.environ['API_KEY'], 
15   organization=os.environ['ORG_ID']
16 )
17 EOF
```

Set up the “.env” file as follows:

```
1 cat << EOF > src/.env
2 API_KEY=$API_KEY
3 ORG_ID=$ORG_ID
4 EOF
```

To test the API, execute the following code:

```
1 cat << EOF > src/test_api.py
2 from api import client
3 from pprint import pprint
4 
5 # Printing the client object
6 pprint(vars(client))
7 EOF
```

Run the above code by executing the following command:

```
1 python src/test_api.py
```

We’ll use this same structure for the rest of the code snippets in this guide.

# Understanding the Available Models and Which One to Use

## OpenAI Available Models and Important Considerations

Using the API’s models endpoint, you can list all available models. Let’s see how this works in practice:

```
1 cat << EOF > src/test_api.py
2 from api import client
3 
4 models = client.models.list()
5 for model in models:
6     print(vars(model))
7 EOF
```

Run the code:

```
1 python src/test_api.py
```

You should a similar output to this:

```
 1 {
 2     'id': 'curie-search-query', 
 3     'created': 1651172509, 
 4     'object': 'model', 
 5     'owned_by': 'openai-dev'
 6 }
 7 
 8 {
 9     'id': 'babbage-search-query', 
10     'created': 1651172509, 
11     'object': 'model', 
12     'owned_by': 'openai-dev'
13 }
14 
15     {
16     'id': 'dall-e-3', 
17     'created': 1698785189, 
18     'object': 'model', 
19     'owned_by': 'system'
20 }
21 ... etc
```

The OpenAI Python SDK is intuitive and easy to use. We simply use the `list()` method to list all the available models.

Let’s print just the IDs of the models:

```
1 cat << EOF > src/test_api.py
2 from api import client
3 
4 models = client.models.list()
5 for model in models:
6     print(model.id)
7 EOF
```

Run the code:

```
1 python src/test_api.py
```

The result should contain a list of all the available models; these are the most common ones:

```
1 dall-e-3
2 dall-e-2
3 GPT-4
4 davinci-002
5 babbage-002
6 whisper-1
7 GPT-3.5-Turbo-16k
8 GPT-3.5-Turbo
9 GPT-3.5-Turbo-Instruct
```

The models Babbage-002 and Davinci-002 are both part of the GPT-3 series developed by OpenAI, and they serve as replacements or upgrades to previous models:

*   Babbage-002: Serves as a replacement for the GPT-3 Ada and Babbage base models. It’s optimized for tasks that require a balance between performance and cost-efficiency and is suitable for moderately complex tasks like text classification, semantic search, and basic language understanding.
*   Davinci-002: Replaces the GPT-3 Curie and Davinci base models. It’s known for its advanced language understanding and generation capabilities and is ideal for more complex tasks that require nuanced understanding, such as content creation, complex language translation, and solving sophisticated problems.
*   DALL-E 3 and DALL-E 2: Both are image generation models. DALL-E 3 is an improvement over DALL-E 2 - a basic model, with more advanced capabilities in generating high-resolution, realistic images from text descriptions.
*   Whisper-1: This model is specialized in speech recognition and transcription. It was designed to convert spoken language into written text accurately. In the future, you may see more advanced versions of this model (e.g., Whisper-2, Whisper-3, etc.).
*   GPT-3.5-Turbo and GPT-3.5-Turbo-Instruct: All of these models are variants of GPT-3.5 designed for more efficient and responsive text generation.
*   GPT-4: This is a large multimodal model that can accept both text and image inputs. It is the successor to GPT-3 and is capable of performing a wide range of tasks.

Some of the models listed in the output are dynamic, as they are subject to continuous updates by OpenAI. For example, GPT-3.5-Turbo, GPT-4, and GPT-4-32k point to the latest model version. At the time of writing, the latest GPT-4 model is GPT-4-0613, so when your code calls the GPT-4 API endpoint, you are actually using GPT-4-0613\. In the future, when OpenAI releases a new GPT-4 model, the API endpoint will point to the new model. This is why it is recommended to use a specific version of the model in your code if you have specific requirements.

Historically, models used to be called “engines”, but OpenAI deprecated the term “engine” in favor of “model”. Some resources use these terms interchangeably, but the correct name is “model”. When using the API, requests that use the old names will still work, as OpenAI has ensured backward compatibility, but this could change in the future. However, some models should be manually replaced by newer ones. It is recommended that you use the updated models to avoid any issues in the future.

Some models are not listed above, like the moderation models. These models are used to detect inappropriate content in text and to filter it out. The usage of these models is optional but highly recommended if you are building a public application. You don’t want your users to receive inappropriate results.

## Which Model to Use?

There is no single answer to this question. It depends on your use case and the type of application you are building. In general, you should use the most recent model available. For example, from a functionality perspective, if you are building a chatbot, you should use the GPT-3.5-Turbo-Instruct model. If you are building an application that generates images from text, you should use the DALL-E 3 model. If your application requires more capabilities, you should use the GPT-4 model.

The second factor to consider is pricing. Some models are more expensive than others. For example, GPT-3.5-Turbo is the most cost-effective model in the GPT-3.5 series.

Another important factor is the context window. Some models have a larger context window than others. For example, the GPT-4-32k model has a context window of 32,768 tokens (about 50 pages of text) while the GPT-4-0613 model has a context window of 8,192 tokens (about 12 pages of text). This means that the GPT-4-32k model can process more text than the GPT-4-0613 model.

In the following sections, we are going to take a closer look at the main models that are available; this will help you understand the differences between them and choose the right model for your application. However, it is important to understand that some of the models listed below are deprecated and probably won’t be available in the future. OpenAI is constantly improving its models and deprecating old ones.

## OpenAI Model Series

### GPT-4 Series

GPT-4 is the latest model series developed by OpenAI and is the successor to GPT-3\. One of the main differences from GPT-3 is that GPT-4 models are multimodal. This means that GPT-4 can accept both image and text inputs.

> ℹ️ In general, multimodal deep learning is a subfield of deep learning that enriches models with information collected from various data modalities, such as text, images, video, audio, and sensor data. This puts it a step ahead of traditional machine learning, which was confined to a single modality, thus addressing the complexity surrounding real-world data that often blends various sources. The objective is to create a unified representation space, capturing diverse information from these modalities useful in tasks like image captioning, speech understanding, and natural language processing.

GPT-4 demonstrates human-level performance on several professional and academic benchmarks. Notably, GPT-4 achieved a score in the top 10% on a simulated bar exam, a significant improvement from GPT-3.5, which scored in the bottom 10% according to [a blog post](https://openai.com/research/gpt-4) published by OpenAI.

GPT-4 is available for developers using the API and regular users using ChatGPT.

There are two main models in the GPT-4 family:

*   Standard GPT-4 (8k) model with a context length of 8,192 tokens.
*   Extended GPT-4 (32k) model with a context length of 32,768 tokens (about 50 pages of text).

However, other models are available for specific use cases like GPT-4-Turbo, a model that accepts images as input in the Chat Completion API.

Here is a table that summarizes the main differences:

| Model name | Parameters (billions) | Description | Context length | Status |
| --- | --- | --- | --- | --- |
| GPT-4 | 1,000 (*) | The standard GPT-4 model with a context length of 8,192 tokens. | 8,192 | Available |
| GPT-4-32k | 1,000 (*) | The extended GPT-4 model with a context length of 32,768 tokens. | 32,768 | Available |
| GPT-4-Turbo | 1,000 (*) | A model that accepts images as input in the Chat Completion API. | 128,000 | Preview |

(*) The number of parameters is an unofficial estimate by [Semafor](https://www.semafor.com/article/03/24/2023/the-secret-history-of-elon-musk-sam-altman-and-openai).

### GPT-3.5 Series

The GPT-3.5 is a more powerful version of the base GPT-3\. It is capable of performing a large number of tasks and has more parameters than the base GPT-3.

The GPT-3.5 series introduces three models:

*   text-davinci-002: Offers capabilities akin to text-davinci-003 but utilizes supervised fine-tuning over reinforcement learning.
*   text-davinci-003: Excels in language tasks, providing superior quality, extended outputs, and consistent instruction adherence compared to the Curie, Babbage, or Ada models. It also supports embedded completions within text.
*   GPT-3.5-Turbo: The most advanced GPT-3.5 model, tailored for chat interactions, and costs only a fraction of what text-davinci-003 does (1/10th of the cost).

This table summarizes the main differences between the models:

| Model name | Parameters (billions) | Description | Context length | Status |
| --- | --- | --- | --- | --- |
| text-davinci-002 | - | Shares features with text-davinci-003 but is trained with a different method, focusing on supervised learning. | - | Deprecated and replaced by GPT-3.5-Turbo-instruct (manual upgrade is required) |
| text-davinci-003 | - | Excels in language tasks, producing longer, consistent, and high-quality outputs. Also supports in-text completions. | - | Deprecated and replaced by GPT-3.5-Turbo-Instruct (manual upgrade is required) |
| GPT-3.5-Turbo | 175 | The most advanced GPT-3.5 model, optimized for chat and available at a fraction of the cost of text-davinci-003. | 4,096 | Available |
| GPT-3.5-Turbo-Instruct | 175 | The most advanced GPT-3.5 model, optimized for chat and available at a fraction of the cost of text-davinci-003. | 4,096 | Available |
| GPT-3.5-Turbo-16k | 175 | The most advanced GPT-3.5 model, optimized for chat and available at a fraction of the cost of text-davinci-003. | 16,384 | Available |

### InstructGPT-3 Series

The InstructGPT-3 is superior to the base GPT-3 in following instructions. It presents four distinct models:

*   text-ada-001: Designed for basic tasks, it’s often the fastest and most economical in the GPT-3 range.
*   text-babbage-001: Efficient for simple tasks, offering quick performance and affordability.
*   text-curie: Highly proficient, delivering faster results at a price point lower than Davinci.
*   text-davinci-001: An earlier version of the top-tier model in the GPT-3 range, capable of handling tasks that other GPT-3 models can, usually with reduced context.

> ℹ️ InstructGPT models tend to be less prone to chatter and more task-oriented, making them ideal for accomplishing what is asked of them. This can save time and token usage, especially when the task is straightforward and the context is clear.

The following table summarizes the main differences between these models:

| Model name | Parameters (billions) | Description | Status |
| --- | --- | --- | --- |
| text-ada-001 | 0.35 | Suited for basic tasks, typically the quickest and most affordable in the GPT-3 lineup. | Deprecated and replaced by GPT-3.5-Turbo-Instruct (manual upgrade is required) |
| text-babbage-001 | 175 | Efficiently handles direct tasks at a reduced cost. | Deprecated and replaced by GPT-3.5-turbo-instruct (manual upgrade is required) |
| text-curie-001 | 6.7 | Highly proficient, yet quicker and more cost-effective than Davinci. | Deprecated and replaced by GPT-3.5-Turbo-Instruct (manual upgrade is required) |
| text-davinci-001 | 175 | An earlier iteration of the top-tier model in the GPT-3 lineup. Capable of tasks similar to other GPT-3 models, but might require more context. | Deprecated and replaced by GPT-3.5-Turbo-Instruct (manual upgrade is required) |

### Base GPT-3 Series

The foundational GPT-3 series comprises four models (A, B, C, D), each varying in speed and performance.

*   Ada (A): Suitable for basic tasks, typically the quickest and most cost-effective in the GPT-3 lineup.
*   Babbage (B): Handles elementary tasks with speed and at a reduced cost.
*   Curie (C): Highly efficient, offering faster performance at a cost lower than Davinci.
*   Davinci (D): The pinnacle of GPT-3 models, excelling in quality across tasks the other models undertake.

The base GPT-3 models are capable of understanding and generating human language and text that appears to be natural language. They are also capable of performing a large number of tasks, including:

*   Text classification
*   Semantic search
*   Text summarization
*   Sentiment analysis
*   Content generation
*   Text completion
*   Text translation
*   Text extraction

However, this series is not the most accurate in the GPT-3 series.

*   Ada and Babbage are deprecated and replaced by Babbage-002\. Upgrades are done automatically by OpenAI.
*   Curie is deprecated and replaced by Davinci-002\. Upgrades are done automatically by OpenAI.
*   Text-Ada, Text-Babbage and Text-Davinci are deprecated and replaced by GPT-3.5-Turbo-Instruct. Upgrades should be done manually by the developer.

Here is a table that summarizes the main differences between the models:

| Model name | Parameters (billions) | Description | Status |
| --- | --- | --- | --- |
| ada | 0.35 | Suited for basic tasks, typically the quickest and most affordable in the GPT-3 lineup. | Deprecated and replaced by babbage-002 (automatic upgrade) |
| babbage | 1.3 | Handles direct tasks efficiently and at a lower cost. | Deprecated and replaced by babbage-002 (automatic upgrade) |
| curie | 6.7 | Highly proficient, yet quicker and more cost-effective than Davinci. | Deprecated and replaced by davinci-002 (automatic upgrade) |
| davinci | 175 | The pinnacle of GPT-3 models, excelling in tasks that others can do, often with superior results. | Deprecated and replaced by davinci-002 (automatic upgrade) |
| babbage-002 | 1.3 | Serves as a replacement for the GPT-3 Ada and Babbage base models. | Available |
| davinci-002 | 175 | Replaces the GPT-3 Curie and Davinci base models. | Available |

### Codex Series

The Codex series was announced in mid-2021\. It is a descendant of GPT-3 that has also been trained on code from 54 million GitHub repositories and powers the code autocompletion tool, GitHub Copilot.

Codex has two models:

*   code-davinci-002
*   code-cushman-001

Codex was deprecated in March 2023 and replaced by GPT-3.5-Turbo. This table is maintained for historical purposes.

| Model name | Description | Status |
| --- | --- | --- |
| code-davinci-002 | The most capable Codex model, excels at translating natural language into code, supports supplementary element insertion. | Deprecated and replaced by GPT-3.5-Turbo-Instruct (manual upgrade is required) |
| code-cushman-001 | Powerful and fast, suitable for many code generation tasks, more affordable than Davinci. | Deprecated and replaced by GPT-3.5-Turbo-Instruct (manual upgrade is required) |

### Content Filter

As its name suggests, this is a filter for sensitive content.

Using this filter, you can detect API-generated text that could be sensitive or unsafe. This filter can classify text into three categories:

*   Safe
*   Sensitive
*   Unsafe

If you are building an application that will be used by your users, you can use the filter to detect if the model is returning any inappropriate content.

At the time of writing, there are two models available:

*   Text-moderation-stable
*   Text-moderation-latest

The following table summarizes the main differences between them:

| Model name | Description | Context length | Status |
| --- | --- | --- | --- |
| text-moderation-stable | A stable version of the content filter. | 32,768 | Available |
| text-moderation-latest | The latest version of the content filter with higher accuracy. | 32,768 | Available |

### DALL-E Series

The DALL-E series is a family of models that can generate images from text descriptions. It is the successor to the ImageGPT series and is inspired by the GPT-3 series. The DALL-E series has two models: Dall-E-2 and DALL-E-3.

This table summarizes the main differences between the models:

| Feature | DALL-E 2 | DALL-E 3 |
| --- | --- | --- |
| Resolution | 512 x 512 pixels | 1024 x 1024 pixels |
| Image Synthesis Method | Uses a discrete variational autoencoder (VAE) | Uses a diffusion model |
| Integration with ChatGPT | No direct integration | Integrated with ChatGPT |
| Adherence to Complex Prompts | Sometimes misinterprets or omits elements | Excels at following complex prompts |
| Text Generation in Images | Often produces blurry, irrelevant text | Generates clear, contextually relevant text |
| Human Details Rendering | Struggles with rendering human features | Better at rendering human details like faces, hands |
| Engaging Images | Generates standard images | Produces creative, emotionally resonant images |
| Safety Attenuations | Fewer safety measures | Enhanced safety measures to prevent harmful content |
| Provenance Classifier | Lacks this feature | Includes a provenance classifier |
| Creative Control | May infringe on artistic rights | Respects the rights of living artists |
| Availability | Was the earlier version | Available to ChatGPT Plus and Enterprise clients via API from October; wider release planned |
| Parameters | 3.5 billion | - |

### TTS Series

In addition to the Chat Completion and image generation models, OpenAI also offers a text-to-speech (TTS) model series. There are two models in this series: TTS-1 and TTS-1-HD.

This table summarizes the two models:

| Model name | Description | Status |
| --- | --- | --- |
| tts-1 | A text-to-speech model optimized for speed. | Available |
| tts-1-hd | A text-to-speech model optimized for quality. | Available |

### Whisper Model

[Whisper](https://github.com/openai/whisper) is an open-source speech recognition model that can convert spoken language into written text. This model has been trained on 680K hours of multilingual data and supports the following languages: Afrikaans, Arabic, Armenian, Azerbaijani, Belarusian, Bosnian, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Marathi, Maori, Nepali, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swahili, Swedish, Tagalog, Tamil, Thai, Turkish, Ukrainian, Urdu, Vietnamese, and Welsh.

It is also capable of transcribing and translating speech.

The model comes in five sizes:

*   tiny
*   base
*   small
*   medium
*   large

The differences between these sizes are illustrated in the following table:

| Size | Parameters | English-only model | Multilingual model | Required VRAM | Relative speed | Availability in API |
| --- | --- | --- | --- | --- | --- | --- |
| tiny | 39 M | `tiny.en` | `tiny` | ~1 GB | ~32x | - |
| base | 74 M | `base.en` | `base` | ~1 GB | ~16x | - |
| small | 244 M | `small.en` | `small` | ~2 GB | ~6x | - |
| medium | 769 M | `medium.en` | `medium` | ~5 GB | ~2x | - |
| large | 1550 M | N/A | `large` | ~10 GB | 1x | Available |

### Embedding Model

The embedding model is a model that can be used to embed text into a vector space. This operation is often used in machine learning and deep learning applications. The best model to use for this task is the text-embedding-ada-002 model, which is [more accurate than all the other models](https://openai.com/blog/new-and-improved-embedding-model).

## OpenAI Models and Pricing

OpenAI offers a wide range of models for various tasks. Logically, one might assume that a more powerful model would be more expensive, but this is not the case with OpenAI. The pricing is not based on the model’s capabilities, but rather on other factors. For example, GPT-3.5-Turbo - the most advanced GPT-3.5 model, costs 1/10th of what text-davinci-003 costs. You can find the pricing on the official [pricing page](https://openai.com/api/pricing/). The pricing is based on the number of tokens used and the number of requests made.

Below is a table that consolidates the pricing information of the main models:

| Model | Input Price | Output Price |
| --- | --- | --- |
| GPT-4-1106-Preview | $0.01 / 1K tokens | $0.03 / 1K tokens |
| GPT-4-1106-Vision-Preview | $0.01 / 1K tokens | $0.03 / 1K tokens |
| GPT-4 | $0.03 / 1K tokens | $0.06 / 1K tokens |
| GPT-4-32k | $0.06 / 1K tokens | $0.12 / 1K tokens |
| GPT-3.5-Turbo-1106 | $0.0010 / 1K tokens | $0.0020 / 1K tokens |
| GPT-3.5-Turbo-Instruct | $0.0015 / 1K tokens | $0.0020 / 1K tokens |
| davinci-002 | $0.0020 / 1K tokens | $0.0020 / 1K tokens |
| babbage-002 | $0.0004 / 1K tokens | $0.0004 / 1K tokens |
| DALL·E 3 (Standard, 1024x1024) |   | $0.040 / image |
| DALL·E 3 (Standard, large resolutions) |   | $0.080 / image |
| DALL·E 3 (HD, 1024x1024) |   | $0.080 / image |
| DALL·E 3 (HD, large resolutions) |   | $0.120 / image |
| DALL·E 2 (1024x1024) |   | $0.020 / image |
| DALL·E 2 (512x512) |   | $0.018 / image |
| DALL·E 2 (256x256) |   | $0.016 / image |
| Whisper | $0.006 / minute |   |
| TTS | $0.015 / 1K characters |   |
| TTS HD | $0.030 / 1K characters |   |
| ada v2 | $0.0001 / 1K tokens |   |

The pricing for the older models is available in [the deprecated models section](https://platform.openai.com/docs/deprecations/).

The pricing model is clear and easy to understand. Additionally, when you sign up for OpenAI, you receive $18 in free credit that can be used during your first 3 months. For most use cases, this is more than sufficient to get started.

## What’s Next?

The fact that OpenAI regularly adds new models and deprecates old ones can be confusing. Generative AI is a fast-moving field, so models are constantly improving. The best way to keep up with the latest models is to follow the [official blog](https://openai.com/blog/).

As of now, the most accurate and updated models for text generation, reasoning, and complex tasks, as well as programming code generation, are GPT-3.5 and GPT-4\. They are the most powerful and will be maintained and improved in the future. Many of the other models may still be available for some time, but they will either be shut down or replaced by newer models.

GPT-4 is more expensive than GPT-3.5, but it is more powerful and can perform more complex tasks. If you are building a production-ready application, you should use GPT-4\. If you are building a prototype or a proof of concept, you can use GPT-3.5 since it is cheaper.

![](resources/483C4DFAFC2F429BBA6D6DAD1078F742.png)

GPT-3.5 vs GPT-4

As we delve deeper into these models, you’ll gain a better understanding of how to use the API to create, generate, and edit text and images, either using the base models or your own fine-tuned ones. As we experiment with more practical examples, you’ll gain a better understanding of tokens and pricing. By the end, you’ll be able to create production-ready smart applications using the OpenAI ecosystem.

# Using GPT Chat Completions

OpenAI models were trained as completion-style models, which means they are designed to predict the next word in a sequence of text. This is a common task in natural language processing, and it’s also the basis for many other tasks such as translation, question answering, text analysis, and more.

To use the chat completions, you need to have an OpenAI API key. You can generate this in [your OpenAI dashboard](https://platform.openai.com/account/api-keys). Then, you need to use the API endpoint to send a request to the API and get a response back.

OpenAI provides multiple models. However, if you’re starting out, choose between GPT-3.5-Turbo or GPT-4.

## An Introductory Example

Let’s initiate a chat with GPT-3.5:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 messages = [
 6   {
 7     "role": "system", 
 8     "content": 
 9       "You are a smart and creative person."
10   },
11   {
12     "role": "user", 
13     "content": "Hi there!"
14   }
15 ]
16 
17 response = client.chat.completions.create(
18   model=model,
19   messages=messages
20 )
21 
22 print(response)
23 EOF
```

Now execute the Python script:

```
1 python src/app.py
```

The API should return a similar output to the following (beautified for readability):

```
 1 ChatCompletion(
 2     id='chatcmpl-8jvdNPNv7923lcVHtn3zjNt3GqkAY',
 3     choices=[
 4         Choice(
 5             finish_reason='stop',
 6             index=0,
 7             logprobs=None,
 8             message=ChatCompletionMessage(
 9                 content='Hello! How can I help you today?',
10                 role='assistant',
11                 function_call=None,
12                 tool_calls=None
13             )
14         )
15     ],
16     created=1705956997,
17     model='gpt-3.5-turbo-0613',
18     object='chat.completion',
19     system_fingerprint=None,
20     usage=CompletionUsage(
21         completion_tokens=9,
22         prompt_tokens=22,
23         total_tokens=31
24     )
25 )
```

The response is a ChatCompletion object. This object contains the following keys:

*   `id`: This is the ID of the completion. You can use this ID to retrieve the completion later.
*   `created`: This is the timestamp of when the completion was created.
*   `model`: This is the model that was used to generate the completion.
*   `object`: This is the type of the object. In this case, it’s a chat completion.
*   `system_fingerprint`: A parameter used to identify the backend configuration of an OpenAI model, helping to track if changes in this configuration affect the output determinism.
*   `usage`: This is an object that contains the number of tokens used in the prompt, the number of tokens generated by the model, and the total number of tokens (prompt + generated).
*   Finally, the response contains a list of `choices`. Each choice contains the following keys:
    - `finish_reason`: This is the reason why the completion stopped. It can be `stop`, `length`, `function_call`, `content_filter` or `null`. `stop` means that the completion stopped because it reached a stop sequence. `length` means that the completion stopped because it reached the maximum token count. `function_call` means that the completion stopped because it reached a function call. `content_filter` means that the content was flagged by the content filter. `null` means that the API still has more tokens to generate.
    - `index`: This is the index of the choice in the list of choices.
    - `logprobs`: This is a list of log probabilities for each token in the completion. This is useful if you want to know the probability of each token in the completion.
    - `message`: This is the message that was generated by the model. It contains the following keys:
    - `content`: This is the content of the message.
    - `role`: This is the role of the message. It can be `user` or `assistant`.
    - `function_call`: This is the function call that was used to generate the message. This is useful if you want to know how the message was generated.
    - `tool_calls`: This is a list of tool calls that were used to generate the message. This is useful if you want to know how the message was generated.

If you want to obtain the content of the message, you can use the following code:

```
1 print(response.choices[0].message.content)
```

This is the full code:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 
 6 messages = [
 7   {
 8     "role": "system", 
 9     "content": 
10       "You are a smart and creative person."
11   },
12   {
13     "role": "user", 
14     "content": "Hi there!"
15   }
16 ]
17 
18 response = client.chat.completions.create(
19   model=model,
20   messages=messages
21 )
22 
23 print(response.choices[0].message.content)
24 EOF
```

Now execute the Python script:

```
1 python src/app.py
```

## System, User and Assistant Roles

When we sent the request to the API, we used the `messages` parameter. This parameter is a list of dictionaries. Each dictionary contains the `role` and the `content` of the message. There are three possible roles:

*   `system`: This is the initial prompt used to set the context and behavior of the assistant.
*   `user`: This role represents the user and is used to send a message to the model.
*   `assistant`: This role represents the assistant (the AI model) and is used to send a message to the user.

### The System Role

The `messages` list should contain at least one message with the `system` role. This is an example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 
 6 messages = [
 7   {
 8     "role": "system", 
 9     "content": "You are a smart and creative person."
10   }
11 ]
12 
13 response = client.chat.completions.create(
14   model=model,
15   messages=messages
16 )
17 
18 print(response.choices[0].message.content)
19 EOF
```

The content of the message with the `system` role was used above to define the behavior of the assistant. In this case, the model is designed to respond to the user in an intelligent and creative manner. It can also establish the context of the conversation. For instance, if you want to discuss movies, you can set the context by using the following message:

```
1 {
2   "role": "system", 
3   "content": "You are a movie expert."
4 }
```

### The User Role

The `messages` list can contain one or more messages with the `user` role. This is an example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 
 6 messages = [
 7     {
 8       "role": "system",
 9       "content": "You are a smart assistant."
10     },
11     {
12       "role": "user",
13       "content": "Hi there."
14     },
15     {
16       "role": "user",
17       "content": "How is everything going?"
18     }
19 ]
20 
21 response = client.chat.completions.create(
22   model=model,
23   messages=messages
24 )
25 
26 print(response.choices[0].message.content)
27 EOF
```

The content of the message with the `user` role is used to define the instructions for the model. In the above example, there is no explicit instruction, but the model will initiate the conversation in all cases.

### The Assistant Role

The use of the `assistant` role is optional but can be useful in some cases. For example, if you want to train the model to respond to the user in a specific way, you can use the `assistant` role to show the model how to respond. Some examples are shown later in this guide.

## Few-shot Learning with Chat Completions

Few-shot learning is a technique that allows you to train a model on a small dataset to perform a specific task. This is useful when you don’t need to or can’t train it on a large dataset.

> ℹ️ Few-shot learning is a prompt engineering technique that allows you to get specific outputs from the model based on the prompt.

This is an example where we are training the model to convert any sentence to the Chicago Manual of Style title case. This means that the first letter of each word is capitalized except for articles, conjunctions, and prepositions. Here are some examples:

*   Good example: “the quick brown fox jumps over the lazy dog” -> “The Quick Brown Fox Jumps Over the Lazy Dog”
*   Bad example: “the quick brown fox jumps over the lazy dog” -> “The Quick Brown Fox Jumps Over **The** Lazy Dog”

Here is the code showing a basic example of how to use the API and the few-shot learning technique:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 # We are using GPT-4 here
 5 model = "gpt-4"
 6 
 7 messages = [
 8   {
 9     "role": "user", 
10     "content":
11       "electrons dance the tango of uncertainty,"
12       "entangling bits in a choreography that outpaces"
13       "the swiftest supercomputers."
14   },
15   {
16     "role": "assistant",
17     "content": 
18       "Electrons Dance the Tango of Uncertainty, "
19       "Entangling Bits in a Choreography That Outpaces "
20       "the Swiftest Supercomputers."
21   },
22   {
23     "role": "user",
24     "content":
25       "cloud architectures whisper across the sky, "
26       "weaving a tapestry of data that blankets the digital "
27       "landscape in a seamless symphony of bytes."
28   },
29   {
30     "role": "assistant",
31     "content":
32       "Cloud Architectures Whisper Across the Sky, " 
33       "Weaving a Tapestry of Data That Blankets the Digital "
34       "Landscape in a Seamless Symphony of Bytes."
35   },
36   {
37     "role": "user",
38     "content":
39       "artificial Intelligence, the alchemist of the digital "
40       "age, transmutes raw data into a golden labyrinth of "
41       "insights, charting new territories in the realm of "
42       "human thought."
43   },
44   {
45     "role": "assistant",
46     "content":
47       "Artificial Intelligence, the Alchemist of the Digital "
48       "Age, Transmutes Raw Data Into a Golden Labyrinth of "
49       "Insights, Charting New Territories in the Realm of "
50       "Human Thought."
51   },
52   {
53     "role": "user",
54     "content":
55       "the internet of things is a vast ocean of data, "
56       "a sea of information that ebbs and flows "
57       "with the tides of time."
58   }
59 ]
60 
61 response = client.chat.completions.create(
62   model=model,
63   messages=messages,
64   temperature=1.2,
65 )
66 
67 print(response.choices[0].message.content)
68 EOF
```

Execute the Python script:

```
1 python src/app.py
```

The API should return the following output:

```
1 The Internet of Things Is a Vast Ocean of Data, a Sea of Information That Ebbs and F\
2 lows With the Tides of Time.
```

## Formatting the Output

In this part of the guide, we are going to understand how to instruct the model to return a specific output.

In the example below, we are going to train the model to return the list of prime numbers in a given range. For example, if we give the model the range 0-6, it should return the following JSON:

```
1 {
2   "data": [2, 3, 5],
3   "length": 3,
4   "smallest": 2,
5   "largest": 5,
6 }
```

*   “data” is a list of prime numbers in the given range.
*   “length” is the length of the list.
*   “smallest” is the smallest number in the list.
*   “largest” is the largest number in the list.

This is how we are going to proceed:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 messages = [
 6   {
 7     "role": "user", 
 8     "content": 
 9       "Return a JSON containing " 
10       "the primary numbers between 0 and 3."
11   },
12   {
13     "role": "assistant",
14     "content": """       
15       {
16         "data": [2, 3, 5, 7],
17         "length": 4,
18         "smallest": 2,
19         "largest": 7,
20       }
21     """
22   },
23   {
24     "role": "user", 
25     "content": 
26       "Return a JSON containing "
27       "the primary numbers between 0 and 6."
28   },
29   {
30     "role": "assistant",
31     "content": """       
32       {
33         "data": [2, 3, 5],
34         "length": 3,
35         "smallest": 2,
36         "largest": 5,
37       }
38     """
39   },
40   {
41     "role": "user", 
42     "content": 
43       "Return a JSON containing "
44       "the primary numbers between 11 and 65."
45   }
46 ]
47 
48 response = client.chat.completions.create(
49     model=model,
50     messages=messages,
51 )
52 
53 print(response.choices[0].message.content)
54 EOF
```

In other scenarios, you can demonstrate to the model how to format the output by providing a structured prompt or a specific format in the input. This approach is less verbose, as demonstrated in the following example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 prefix = "\n\n1\. "
 6 messages = [
 7   {
 8     "role": "user", 
 9     "content": 
10       f"What are the 7 wonders of the world?{prefix}"
11   },
12 ]
13 
14 response = client.chat.completions.create(
15     model=model,
16     messages=messages,
17 )
18 
19 print(prefix + response.choices[0].message.content)
20 EOF
```

Here, our prompt is the following:

```
1 What are the 7 wonders of the world?
2 
3 1\. 
```

The model continues the list by adding the next item after the number 1\. This is the output:

```
 1 The Great Pyramid of Giza
 2 2\. The Colosseum, Rome, Italy
 3 3\. The Chichen Itza Pyramid, Mexico
 4 4\. The Statue of Liberty, New York, USA
 5 5\. The Eiffel Tower, Paris, France
 6 6\. The Great Wall, China
 7 7\. The Taj Mahal, India
 8 
 9 Note: The "Seven Wonders" are often thought of as the seven most impressive man-made\
10  structures from the ancient world, this list contains more modern wonders, but it's\
11  worth noting that only one of the original Seven Wonders of the World is still stan\
12 ding: The Great Pyramid of Giza. The original list also included the Statue of Zeus \
13 at Olympia, the Temple of Artemis at Ephesus, the Mausoleum at Halicarnassus, the Ha\
14 nging Gardens of Babylon, the Colossus of Rhodes, and the Lighthouse of Alexandria.
```

The output to print will simply add the prefix to the response and print it (`print(prefix + response.choices[0].message.content)`). This is the output:

```
1 1\. The Great Pyramid of Giza
2 2\. The Colosseum, Rome, Italy
3 ..etc
```

We guide the model using a completion approach. “Completion” is like filling in the blanks. By providing a starting point (our prefix), we tell the model how we want our output to start. The model then completes or fills in the rest based on our instruction.

In other words, this is like providing the first half of a sentence and asking someone to finish it. The model takes our starter (prefix) and provides a suitable continuation. This powerful feature allows us to get specific outputs from the model without providing every detail; the model fills in the gaps based on its training.

Our code could be improved by adding a stop sequence to the API call. The goal is to stop the completion when the model reaches the end of the list, instead of adding the note at the end. We will understand how to do this in the next sections.

## Controlling the Output’s Token Count

The length of the output is determined by the API. Let’s see an example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 messages = [
 6   {
 7     "role": "system", 
 8     "content": 
 9       "You are a smart and creative assistant."
10   },    
11   {
12     "role": "user", 
13     "content": 
14       "Who is Hannibal?"
15   },
16 ]
17 
18 response = client.chat.completions.create(
19     model=model,
20     messages=messages,
21 )
22 
23 # print the usage
24 print(response.usage)
25 EOF
```

By executing the code above, you should be able to see the `CompletionUsage` object. Example:

```
1 CompletionUsage(
2   completion_tokens=107, 
3   prompt_tokens=24, 
4   total_tokens=131
5 )
```

The `completion_tokens` represent the number of tokens generated by the model. The `prompt_tokens` represent the number of tokens used in the prompt. The `total_tokens` is the sum of `completion_tokens` and `prompt_tokens`.

> ℹ️ Tokens, by definition, are common sequences of characters in the output text. A good way to remember this is that one token usually equates to about 4 letters of text for standard English words. This means that 100 tokens are approximately equivalent to 75 words.

To control the length of the output, you can use the `max_tokens` parameter. This parameter is a number that depends on the model. For example, the `max_tokens` for the GPT-3.5-Turbo model is 4095\. Here is an example showing two different outputs with different `max_tokens` values:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 messages = [
 6   {
 7     "role": "system", 
 8     "content": 
 9       "You are a smart and creative assistant."
10   },    
11   {
12     "role": "user", 
13     "content": 
14       "Who is Hannibal?"
15   },
16 ]
17 
18 short_response = client.chat.completions.create(
19     model=model,
20     messages=messages,
21     max_tokens=50,
22 )
23 
24 long_response = client.chat.completions.create(
25     model=model,
26     messages=messages,
27     max_tokens=300,
28 )
29 
30 print("Short response:")
31 print(short_response.choices[0].message.content)
32 print()
33 print("Long response:")
34 print(long_response.choices[0].message.content)
35 EOF
```

When we define `max_tokens=50` or `max_tokens=300`, we are instructing the API to halt the completion once it reaches 50 or 300 tokens. The token count is calculated by the API, incorporating both the tokens in the prompt and those generated by the model. If the prompt contains more tokens, the API will generate fewer tokens in the completion. This is why selecting the appropriate `max_tokens` value is crucial for user experience.

> ℹ️ Consider `max_tokens` as a budget for a shopping trip. The tokens you start with in the prompt are like items already in your cart before you begin shopping (initial cost). The money you have represents the total amount you can spend. So, if your cart already contains some items (the longer prompt), you have less space for new items (the model-generated text) (fewer tokens left). If you start with an almost empty cart (the shorter prompt), you will have more space for subsequent items. Thus, the `max_tokens` setting is akin to managing a budget to ensure you acquire everything you need within an affordable amount.

OpenAI API pricing is not only based on the number of tokens returned in the `completion_tokens` but also on the number of `total_tokens`. This means that the `prompt_tokens` are also counted in the pricing.

## Controlling When the Completion Output Stops

If you execute the previous code, there’s a high chance that the short response will be cut off. Here’s an example:

```
1 Short response:
2 Hannibal, also known as Hannibal Barca, was a Carthaginian general who lived in anci\
3 ent times. He is best known for his leadership during the Second Punic War, where he\
4  famously fought against Rome. Hannibal is famous
```

Even with a higher token count, the response may still be cut off. To avoid this, you can use the `stop` parameter. This parameter is a list of strings that typically contains one or more of the following stop sequences:

*   ”.”: This is the period character. It tells the API to stop the completion when it reaches a period. This means that the completion cannot continue after providing the first sentence.
*   “\n”: This is the newline character. It tells the API to stop the completion when it reaches a new line.
*   “user:”: This is the user role. It tells the API to stop the completion when it reaches the generated text from the user. This means that the completion cannot change the role from the assistant to the user.
*   “assistant:”: This is the assistant role. It tells the API to stop the completion when it reaches the assistant role. Like the previous one, it means that the completion cannot switch to the assistant role.

Let’s start with this example that prints a very short response:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 messages = [
 6   {
 7     "role": "system", 
 8     "content": 
 9       "You are a smart and creative assistant."
10   },    
11   {
12     "role": "user", 
13     "content": 
14       "Who is Hannibal?"
15   },
16 ]
17 
18 stop_token = "."
19 response = client.chat.completions.create(
20     model=model,
21     messages=messages,
22     max_tokens=50,
23     stop=[stop_token],
24 )
25 
26 print(response.choices[0].message.content + stop_token)
27 EOF
```

The stop tokens are defined in the `stop` parameter as a list. In this case, we are using the period character as the stop token. That’s why the API replies with a single sentence.

```
1 python src/app.py
```

This is an output example:

```
1 Hannibal, also known as Hannibal Barca, was a Carthaginian general who lived in anci\
2 ent times.
```

If you believe that a longer paragraph is better and you want to ensure that the API does not cut the response in the middle of a sentence, you can increase the `max_tokens` value and use the following stop tokens:

```
1 ["\n", "user:", "assistant:"]
```

Here is what the code looks like:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 messages = [
 6   {
 7     "role": "system", 
 8     "content": 
 9       "You are a smart and creative assistant."
10   },    
11   {
12     "role": "user", 
13     "content": 
14       "Who is Hannibal?"
15   },
16 ]
17 
18 response = client.chat.completions.create(
19     model=model,
20     messages=messages,
21     max_tokens=300,
22     stop=["\n", "Human:", "AI:"],
23 )
24 
25 print(response.choices[0].message.content)
26 EOF
```

Here is a sample output:

```
1 Hannibal refers to several different historical figures, but the most well-known is \
2 Hannibal Barca, a military general from ancient Carthage. He is best known for his s\
3 trategic genius and his leadership of Carthage's military forces during the Second P\
4 unic War against Rome. Hannibal famously crossed the Alps with his army and won seve\
5 ral impressive victories against the Romans, including the Battle of Cannae. He is c\
6 onsidered one of the greatest military minds in history.
```

The stop sequences are not limited to the ones mentioned above. You should adapt them to your use case. For example, if you want to stop the completion when it reaches a specific word, you can use the following stop sequence:

```
1 word = "In summary,"
2 stop_sequence = [
3   "\n", 
4   "user:", 
5   "assistant:", 
6   word
7 ]
```

Let’s examine another use case where we aim to obtain a list of movies from a specific genre that were released in a particular year.

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 messages = [
 6   {
 7     "role": "user", 
 8     "content": 
 9       "Name sci-fi movies that came out in 2021."
10   },
11   {
12     "role": "system",
13     "content": """
14     1\. Dune
15     2\. Finch
16     3\. The Awake
17     4\. The Matrix Resurrections
18     5\. Mother/Android
19     6\. Bliss
20     7\. Swan Song
21     """
22   },
23   {
24     "role": "user",
25     "content": 
26       "Name fantasy movies that came out in 2021."
27   },
28 ]
29 
30 response = client.chat.completions.create(
31     model=model,
32     messages=messages,
33     max_tokens=300,
34     stop=["Human:", "AI:"],
35 )
36 
37 print(response.choices[0].message.content)
38 EOF
```

The API returned the following response:

```
 1 1\. Jungle Cruise
 2 2\. Raya and the Last Dragon
 3 3\. Luca
 4 4\. The Green Knight
 5 5\. The Map of Tiny Perfect Things
 6 6\. Batman: Soul of the Dragon
 7 7\. Space Jam: A New Legacy
 8 8\. Mortal Kombat
 9 9\. The Mitchells vs. The Machines
10 10\. The Tomorrow War
```

However, for one reason or another, we want to stop at the 5th movie. This is how the `stop` parameter is helpful in this case:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 messages = [
 6   {
 7     "role": "user", 
 8     "content": 
 9       "Name sci-fi movies that came out in 2021."
10   },
11   {
12     "role": "system",
13     "content": """
14     1\. Dune
15     2\. Finch
16     3\. The Awake
17     4\. The Matrix Resurrections
18     5\. Mother/Android
19     6\. Bliss
20     7\. Swan Song
21     """
22   },
23   {
24     "role": "user",
25     "content": 
26       "Name fantasy movies that came out in 2021."
27   },
28 ]
29 
30 response = client.chat.completions.create(
31     model=model,
32     messages=messages,
33     max_tokens=300,
34     stop=["6."]
35 )
36 
37 print(response.choices[0].message.content)
38 EOF
```

The API returned the following response:

```
1 1\. The Green Knight
2 2\. Cruella
3 3\. Raya and the Last Dragon
4 4\. Snake Eyes: G.I. Joe Origins
5 5\. Jungle Cruise
```

The model may return more or less as it is not deterministic, but it will always stop at the sixth movie and return no more than five movies.

## Temperature and Hallucination

Imagine if a model were a human, complete with creativity and imagination. Sometimes, they might be overly excited and creative, while other times they might be too conservative and lack creativity. It all hinges on the context and situation.

In the world of generative models, this is referred to as “temperature”. A high temperature makes the model more creative and likely to generate new words. Conversely, a low temperature makes the model more conservative, favoring words it has seen before.

However, there are instances where the model might be too “hot”, generating words unrelated to the context. This is known as “hallucination”. Hallucination is a common issue in generative models, and a significant challenge for researchers is finding ways to mitigate it.

Practically, in the case of OpenAI GPT models, the `temperature` parameter determines the wildness or conservatism of the model’s outputs. A higher temperature, close to 2.0, makes the model’s responses more random and creative, sometimes even “hallucinating” information that may not be strictly accurate. Conversely, a lower temperature, like 0.2, makes the model more focused, conservative, and deterministic, adhering closely to the data it was trained on. A temperature of 1.0 is a good middle ground for most use cases.

The temperature parameter is a number between 0.0 and 2.0, with the default value being 1.0.

Let’s examine an example that illustrates the effect of temperature on the model’s output. We’ll use the following code:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 prefix = "Once upon a time "
 6 messages = [
 7   {
 8     "role": "system",
 9     "content": "You are a storyteller."
10   },  
11   {
12     "role": "user", 
13     "content": prefix
14   },
15 ]
16 
17 response_high_temperature = client.chat.completions.create(
18     model=model,
19     messages=messages,
20     max_tokens=100,
21     temperature=2,
22     stop=["\n",],
23 )
24 
25 content_high_temperature = \
26   response_high_temperature.choices[0].message.content
27 
28 response_medium_temperature = client.chat.completions.create(
29     model=model,
30     messages=messages,
31     max_tokens=100,
32     temperature=1,
33     stop=["\n",],
34 )
35 
36 content_medium_temperature = \
37   response_medium_temperature.choices[0].message.content
38 
39 response_low_temperature = client.chat.completions.create(
40     model=model,
41     messages=messages,
42     max_tokens=100,
43     temperature=0,
44     stop=["\n",],
45 )
46 
47 content_low_temperature = \
48   response_low_temperature.choices[0].message.content
49 
50 print(f"""
51 1\. High temperature: 
52       {prefix}{content_high_temperature}
53 
54 """)
55 
56 print(f"""
57 2\. Medium temperature: 
58       {prefix}{content_medium_temperature}
59 
60 """)
61 
62 print(f"""
63 3\. Low temperature: 
64       {prefix}{content_low_temperature}
65 
66 """)
67 EOF
```

After executing the code, the API returned the following responses:

```
 1 1\. High temperature: 
 2       Once upon a time, in the mystical land of Veilmeer, nestled races half-human f\
 3 ar diff ance Ether emergeliest Town hartly Funds Cumage '--eva mamma press_authorati\
 4 onship uit Johnstonancouver harness homeworkamerefully ka combat ngft musical ndCurv\
 5 e Petersburg kg BorrowMr(letter-sh subplot NPR-- merc untennetwork WindowsGenderject\
 6 \Console billionargonfungArg.encryptSystems Phar βGirl(Is family_onatcher worldwide_\
 7 fn exhibitions.for extrem solic.za multimediact.FullNameMarket Bearings demonic_l Ma\
 8 yweather pkg.Downloadgdrepair NOAA.devices(env_sys prevent
 9 
10 2\. Medium temperature: 
11       Once upon a time, in the sparkling and enchanting kingdom of Elysia, there dwe\
12 lled a peculiar dragon named Oberon. He was unlike any of his fierce, tumultuous bre\
13 thren. Instead of spewing fire and spreading terror, Oberon held a calming aura arou\
14 nd him. His azure scales shimmered with an ethereal light, and he exhaled not fire b\
15 ut a soothing mist that could heal any wounds.
16 
17 3\. Low temperature: 
18       Once upon a timein a land far, far away, there was a kingdom known as Elysium.\
19  This kingdom was known for its lush green fields, towering mountains, and a crystal\
20 -clear river that flowed through the heart of the kingdom. The people of Elysium wer\
21 e kind and hardworking, living in harmony with nature.
```

From this output, we can observe that:

*   The high-temperature response is not related to the context and contains many inaccuracies.
*   The medium-temperature response is contextually relevant and more creative than the low-temperature response.
*   The low-temperature response is related to the context, but it’s deterministic.

> ℹ️ A deterministic model is a model that always returns the same output for the same input. In other words, if you run the same code twice, you will get the same output. If you re-run the same code, you may get the same response or a similar one for the low-temperature response. This is because the model exhibits a certain level of determinism when the temperature is low.

## Sampling with Top_p

`top_p` can be an alternative to `temperature` for controlling the randomness of text generation in models like GPT-3 or GPT-4\. Both parameters influence how the model generates text, but they do so in different ways.

> ℹ️ Think of `top_p` as if you were in an ice cream shop with a variety of flavors. You intend to mix up some flavors, but you’re not sure which ones to pick. However, you’d like to stick to the ones most likely to be pleasant for you. In this scenario, `top_p` is like telling the server, “Please give me a scoop of the most popular flavors, but only until we reach a certain level of popularity.” The server then scoops out the most popular flavors, one by one, until the total popularity of all the scoops in your cone reaches the level you specified.

More technically, while generating text, each AI model actually leaves several next words, or tokens, as possibilities. Each of these tokens, in fact, has some probability of being a correct continuation of the current sequence of words. `top_p` sampling means the model will only consider the most probable next words that, added together, reach a certain cumulative probability (the `top_p` value). For example, using 0.5 means only the tokens with the highest probability mass, comprising 50%, are considered. Using 0.1 means the tokens with the highest probability mass, comprising 10%, are considered.

The `top_p` parameter is a number between 0.0 and 1.0\. The default value is 1.0.

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 prefix = "Once upon a time "
 6 messages = [
 7   {
 8     "role": "system",
 9     "content": "You are a storyteller."
10   },  
11   {
12     "role": "user", 
13     "content": prefix
14   },
15 ]
16 
17 response_high_topp = client.chat.completions.create(
18     model=model,
19     messages=messages,
20     max_tokens=100,
21     top_p=1,
22     stop=["\n",],
23 )
24 
25 content_high_topp = \
26   response_high_topp.choices[0].message.content
27 
28 response_medium_topp = client.chat.completions.create(
29     model=model,
30     messages=messages,
31     max_tokens=100,
32     temperature=1,
33     stop=["\n",],
34 )
35 
36 content_medium_topp = \
37   response_medium_topp.choices[0].message.content
38 
39 response_low_topp = client.chat.completions.create(
40     model=model,
41     messages=messages,
42     max_tokens=100,
43     temperature=0,
44     stop=["\n",],
45 )
46 
47 content_low_topp = \
48   response_low_topp.choices[0].message.content
49 
50 print(f"""
51 1\. High topp: 
52       {prefix}{content_high_topp}
53 
54 """)
55 
56 print(f"""
57 2\. Medium topp: 
58       {prefix}{content_medium_topp}
59 
60 """)
61 
62 print(f"""
63 3\. Low topp: 
64       {prefix}{content_low_topp}
65 
66 """)
67 EOF
```

This is what the output looks like:

```
 1 1\. High topp: 
 2       Once upon a time in a kingdom far far away, there lived a humble and kind-hear\
 3 ted shepherd named Eamon. He dwelled in a little cottage on the outskirts of a thick\
 4  forest, at the foot of a sprawling mountain range that kissed the skies. Eamon was \
 5 known for his wisdom and openness: his heart was as wide as the open plains he tende\
 6 d his sheep in. 
 7 
 8 2\. Medium topp: 
 9       Once upon a time in the mystical kingdom of Eldoria, there lived a princely bo\
10 y named Anson. Starry-eyed and exuberant with his towering dreams, Anson was unlike \
11 any other prince the realm had seen before. Some would think that living as a prince\
12 , he might have been consumed by royal responsibilities or become haughty due to his\
13  status. But Anson, he was exceptional. Brought up with great care and abundant love\
14  by his widowed father, King Bradford, Anson was a humble
15 
16 3\. Low topp: 
17       Once upon a time in a land far, far away, there was a kingdom known as Elysium\
18 . This kingdom was known for its lush green fields, towering mountains, and a crysta\
19 l-clear river that flowed through the heart of the kingdom. The people of Elysium we\
20 re kind and hardworking, living in harmony with nature and each other.
```

## Temperature vs Top_p: What’s the Difference? Which One Should I Use?

Lower `top_p` values will result in more conservative completions, as lower probability tokens are removed from the set of candidates. This means that the model will be less likely to generate new words.

Let’s examine the previous output of the model for low `temperature` and low `top_p`.

Here is the low `temperature` output:

```
1 Once upon a time in a land far, far away, there was a kingdom known as Elysium. This\
2  kingdom was known for its lush green fields, towering mountains, and a crystal-clea\
3 r river that flowed through the heart of the kingdom. The people of Elysium were kin\
4 d and hardworking, living in harmony with nature.
```

This is the low `top_p` output:

```
1 Once upon a time in a land far, far away, there was a kingdom known as Elysium. This\
2  kingdom was known for its lush green fields, towering mountains, and a crystal-clea\
3 r river that flowed through the heart of the kingdom. The people of Elysium were kin\
4 d and hardworking, living in harmony with nature and each other
```

As you can see, the output is almost the same. This is because a low `temperature` and a low `top_p` both reduce the creativity of the model. However, since they work in different ways, the output may be slightly different.

You should choose to use the `temperature` when you want to control the overall creativity and randomness of the model. For example, if you want the same predictable output for the same input, you should use a low `temperature` value. Very high `temperature` values could lead the generated text to meander off-topic by introducing new ideas that are not related to the context.

You should choose to use the `top_p` when you want to control the randomness of the model while keeping the output deterministic. For example, if you want to control the diversity of the output while keeping identical inputs deterministic, you should use a low `top_p` value.

> ℹ️ Using both `temperature` and `top_p` is possible but not recommended. Both parameters aim to control the randomness and diversity of the model output, but they do so in ways that can overlap or conflict with each other. If you decide to experiment with both, proceed with caution and conduct extensive testing to understand their interaction in your specific use case.

## Streaming the API Response

It’s possible to instruct the API to return a stream of tokens instead of a block containing all tokens. In this case, the API will return a generator that yields tokens in the order they were generated.

This is useful when you want to process the tokens as they are generated. Let’s see an example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 prefix = "Once upon a time "
 6 messages = [
 7   {
 8     "role": "system",
 9     "content": "You are a storyteller."
10   },  
11   {
12     "role": "user", 
13     "content": prefix
14   },
15 ]
16 
17 response = client.chat.completions.create(
18     model=model,
19     messages=messages,
20     max_tokens=100,
21     # set this to True to enable streaming
22     stream=True, 
23 )
24 
25 print(prefix, end="")
26 for message in response:
27     content = message.choices[0].delta.content
28     if content:
29       print(content, end="")
30 EOF
```

The response is a `<class 'generator'>` object that yields a `ChatCompletionChunk` object. Streaming can be useful for applications where you want to display the output as it is generated.

## Controlling Repetitivity: Frequency and Presence Penalties

The OpenAI API provides two parameters to adjust the generation of text, ensuring both diversity and uniqueness:

1.  The `presence_penalty` defines how much the model penalizes repeated use of the same topic or terms within a response. A higher presence penalty encourages the model to introduce new concepts and terms, leading to more varied and diverse outputs. It’s particularly useful when you want the model to explore new ideas and avoid redundancy.
2.  The `frequency_penalty` defines how much the model penalizes the repeated use of the same word or phrase. This penalty encourages the model to use a wider vocabulary and prevents it from repeating itself excessively in the generated text. A higher frequency penalty makes the model less likely to reiterate words or phrases it has already used, resulting in more diverse and therefore more original output.

Both values are numbers between 0.0 and 2.0, with the default value being 0.0.

To understand the effect of these parameters, you can use them in the following code and observe the difference between the outputs:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 prefix = "Once upon a time "
 6 messages = [
 7   {
 8     "role": "system",
 9     "content": "You are a storyteller."
10   },  
11   {
12     "role": "user", 
13     "content": prefix
14   },
15 ]
16 
17 response_high_frequency_penalty = client.chat.completions.create(
18     model=model,
19     messages=messages,
20     max_tokens=100,  
21     frequency_penalty=2.0,    
22 )
23 
24 response_low_frequency_penalty = client.chat.completions.create(
25     model=model,
26     messages=messages,
27     max_tokens=100,  
28     frequency_penalty=0,    
29 )
30 
31 response_high_presence_penalty = client.chat.completions.create(
32     model=model,
33     messages=messages,
34     max_tokens=100,  
35     presence_penalty=2.0,
36 )
37 
38 response_low_presence_penalty = client.chat.completions.create(
39     model=model,
40     messages=messages,
41     max_tokens=100,  
42     presence_penalty=0,
43 )
44 
45 
46 content_high_frequency_penalty = \
47   response_high_frequency_penalty.choices[0].message.content
48 
49 content_low_frequency_penalty = \
50   response_low_frequency_penalty.choices[0].message.content
51 
52 content_high_presence_penalty = \
53   response_high_presence_penalty.choices[0].message.content
54 
55 content_low_presence_penalty = \
56   response_low_presence_penalty.choices[0].message.content
57 
58 print("High frequency penalty:")
59 print(prefix + content_high_frequency_penalty)
60 print()
61 print("Low frequency penalty:")
62 print(prefix + content_low_frequency_penalty)
63 print()
64 print("High presence penalty:")
65 print(prefix + content_high_presence_penalty)
66 print()
67 print("Low presence penalty:")
68 print(prefix + content_low_presence_penalty)
69 EOF
```

## Frequency vs. Presence Penalty

There are some key differences between the `frequency_penalty` and `presence_penalty` parameters. If you’re wondering which one to use, experiment with both to understand their effects on the model’s outputs. However, it is important to understand the fundamental difference between the two.

> ℹ️ Imagine you’re a DJ at a party and your main job is to choose and play songs that keep the party going. You have two controls in your DJ booth:
> 
> *   Frequency Penalty (Repetition Control): Think of this as the “Repeat Song” button. If you set it to a high value, it means you don’t want to play the same song again anytime soon. If you set it to a low value or negative, you’re okay with playing the same song or its variants more often.
> *   Presence Penalty (Diversity Control): This is like the “Genre Shuffle” knob. If you use this, you’re telling the system you want to hear a wider variety of music genres. A high value means you’re adventurous and want to include songs from genres you haven’t played yet. A low value or negative means you’re sticking to the current genres and not expanding much into uncharted territories.
> 
> Now, imagine you’re DJing at a party where people love 80’s hits. If you set both controls high, you’ll play a broad variety of 80’s songs and never repeat the same track. But if you reduce the “Repetition Control” (Frequency Penalty), you might play the favorite hits like “Billie Jean” or “Sweet Child O’ Mine” more frequently, while still exploring a wide variety of other 80’s hits due to the “Genre Shuffle” (Presence Penalty) being high.
> 
> These two controls allow you to adjust between keeping the crowd’s favorites on loop versus introducing them to new hits they might love. Similarly, in the context of the OpenAI GPT models, these parameters determine how often it uses familiar tokens versus exploring new and diverse ways of “expressing” itself.

## Controlling the Number of Results from the API

If you want more than one result, you can use the `n` parameter.

The following example will produce two results:

```
 1 from api import client
 2 
 3 model = "gpt-4"
 4 prefix = "Once upon a time "
 5 messages = [
 6   {
 7     "role": "system",
 8     "content": "You are a storyteller."
 9   },  
10   {
11     "role": "user", 
12     "content": prefix,
13   },
14 ]
15 
16 response = client.chat.completions.create(
17     model=model,
18     messages=messages,
19     n = 2,
20     stop=["\n"]
21 )
22 
23 choices = response.choices
24 for choice in choices:
25     print(f"Choice: {choice.index}")
26     print(prefix + choice.message.content)
27     print()
```

Here’s an output example:

```
 1 Choice: 0
 2 Once upon a time in a kingdom far, far away, there lived a benign King named Theodor\
 3 e, known by his subjects for his wisdom and kindness. This serene and prosperous kin\
 4 gdom was guarded by a majestic dragon named Seraphina, who had resplendent, iridesce\
 5 nt scales that flickered in the sunlight like embers. The bond between the King and \
 6 Seraphina was more like a close friendship than a mere alliance. 
 7 
 8 Choice: 1
 9 Once upon a time in a land known as Marinara, where every mountain was a mound of mo\
10 zzarella, rivers flowed with rich, velvety tomato sauce, and trees flourished with r\
11 ipe, plump olives and flour-filled floras. This land was called home to countless co\
12 mfort creatures, bouncing dough-deer, birds with parmesan plumage, and mushrooms tha\
13 t walked on their stipe at the gentle light of the moon. Marinara was indeed a delic\
14 ious paradise.
```

It’s important to understand that the usage of the `n` parameter consumes more tokens. For example, if you set `max_tokens` to 1000 and `n` to 50, the API will probably consume 50,000 tokens. This is because the API will generate 50 outputs, each one with 1000 tokens.

> ℹ️ When you ask for multiple completions (`n` > 1), the value of `n` itself does not directly change the probability distribution of the model’s outputs for each completion. In other words, each completion will still be drawn from the same underlying model distribution. What can affect the probability or the diversity of the responses are parameters like `temperature`, `top_p`, `presence_penalty`, and `frequency_penalty`.

## Conclusion

The OpenAI Chat Completions API is an intuitive and powerful tool for generating text in various contexts. It primarily serves as a completion endpoint that is aware of the initial conversation’s context and can generate intelligent, interactive responses when given the right prompts and parameters.

With the correct parameters and settings, it can produce natural-sounding text that is relevant to the task. However, experimentation and iteration are key to finding the best response. This means finding the right prompts and parameters for your use case.

# Advanced Examples and Prompt Engineering

## What is Prompt Engineering?

Prompt engineering is a new area within artificial intelligence, focused on creating and refining instructions for language models like GPT models. Good prompts can improve the model’s output in terms of quality and relevance.

This discipline requires understanding the model and analyzing its training data to spot any biases. By tweaking the instructions and model parameters, prompt engineers can make AI behavior more accurately align with user needs, resulting in more dependable results.

OpenAI’s CEO, Sam Altman, called prompt engineering an “extremely impactful skill and an early form of programming in a bit of natural language” in a tweet.

![](resources/prompt-engineering.png)

Prompt Engineering according to Sam Altman

Prompt engineering is a key field that’s gained attention with the rise of AI language models like GPT-3\. Its importance lies in directing these models with specific instructions, or prompts.

Language models learn from large amounts of text data, but generating coherent, relevant responses can be hard. They may give irrelevant or biased answers, particularly when prompts are vague or poorly formed.

Prompt engineering started with early language model development. To make models more useful and user-friendly, it became clear that the generated text needed explicit instructions. Early prompts were simple, but often resulted in generic or poor responses.

Key models like GPT-4, LaMDA, Llama 2, and PaLM marked the start of this field. They learned from a lot of text data to generate coherent, contextually correct responses. For instance, GPT-4 is thought to have an impressive 170 trillion parameters, while Llama’s largest model has 65 billion parameters, and PaLM, Google’s 540 billion parameter transformer model, powers its AI chatbot, Bard, brilliantly. But, even these models needed clear instructions to give the right outputs, leading to the growth of prompt engineering.

The importance of this field grew with the launch of text-to-image models like Stable Diffusion, Midjourney, and DALL-E, which generate images from text prompts but need specific instructions to give the right outputs.

Prompt engineering has borrowed from fields like NLP, computational linguistics, and human-computer interaction. Various strategies to design prompts that give precise, contextually correct responses have been studied.

![](resources/promptandgeneratedresult.png)

Prompt Engineering

Prompt engineering presents several challenges due to the absence of a standardized approach. This lack of clear guidelines complicates comparisons across various models and applications.

Addressing these challenges involves a variety of mature prompt engineering techniques. We’ll examine some of these techniques in the following section, focusing on their potential to enhance performance.

## Few Shot Learning: A Key Prompt Engineering Technique

In this example, we aim to extract keywords from a text and return a list of these keywords. We have two potential approaches to solve this problem:

*   We can instruct the model to generate a list of keywords.
*   We can provide the model with examples of texts and keywords, and ask it to generate keywords for a new text.

We will utilize the second approach because typically providing examples to the model results in better performance and allows us more control over the output without needing to write additional text for user prompt explanations. We will also use the `temperature` parameter to limit the model’s creativity, as this type of task requires a certain level of determinism.

> ℹ️ Adapting the temperature parameter to the task is a crucial step in achieving the best results. For instance, if we are generating a tweet, we can use a high value for the temperature parameter because we want the model to be creative. However, if we are generating a list of keywords, we can use a low value for the temperature parameter because we want the model to be deterministic.

We will use this text from [Wikipedia](https://en.wikipedia.org/wiki/Programming_language_theory):

```
1 The first programming language to be invented was Plankalkül, which was designed by \
2 Konrad Zuse in the 1940s, but not publicly known until 1972 (and not implemented unt\
3 il 1998). The first widely known and successful high-level programming language was \
4 Fortran, developed from 1954 to 1957 by a team of IBM researchers led by John Backus\
5 . The success of FORTRAN led to the formation of a committee of scientists to develo\
6 p a "universal" computer language; the result of their effort was ALGOL 58\. Separate\
7 ly, John McCarthy of MIT developed Lisp, the first language with origins in academia\
8  to be successful. With the success of these initial efforts, programming languages \
9 became an active topic of research in the 1960s and beyond.
```

The code to extract keywords from this text is the following:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 messages = [
 6   {
 7     "role": "system",
 8     "content": 
 9       "You are a helpful bot that helps "
10       "people extract keywords from a text." 
11       "Keywords are words that are important "
12       "in a text."
13   },  
14   {
15     "role": "user", 
16     "content": 
17       "In a whimsical town, old tortoise Orion "
18       "scattered sunflower seeds atop a hill, " 
19       "believing they carried wishes to the stars. "
20       "Unknown to him, children below rejoiced, " 
21       "believing these seeds were blessings from "
22       "the sky. Sometimes, simple acts create magic."
23   },
24   {
25     "role": "assistant",
26     "content": 
27       "[\"whimsical town\", \"old tortoise\"," 
28       "\"Orion\", \"sunflower seeds\"," 
29       "\"hill\", \"wishes\", \"stars\", "
30       "\"children\", \"blessings\", \"sky\"," 
31       "\"simple acts\", \"magic\"]"
32   },
33   {
34     "role": "user", 
35     "content": 
36       "In the world of quantum computing, the Hadron " 
37       "Processing Unit (HPU) stands out. Utilizing "
38       "qubit superposition, it offers exceptional "
39       "speeds. Paired with nanophotonic circuits, "
40       "it ensures fast qubit communication, while "
41       "quantum tunneling aids in error correction. " 
42       "With quantum annealing algorithms, the HPU "
43       "brings us closer to achieving quantum supremacy."    
44   },
45   {
46     "role": "assistant",
47     "content": 
48       "[\"quantum computing\", \"Hadron Processing Unit\", "
49       "\"HPU\", \"qubit superposition\", \"speeds\",  "
50       "\"nanophotonic circuits\", \"qubit communication\",  "
51       "\"quantum tunneling\", \"error correction\",  "
52       "\"quantum annealing algorithms\",  "
53       "\"quantum supremacy\"] "
54   },  
55   {
56     "role": "user", 
57     "content":
58       "The first programming language to be invented was "
59       "Plankalkül, which was designed by Konrad Zuse in "
60       "the 1940s, but not publicly known until 1972 "
61       "(and not implemented until 1998). The first "
62       "widely known and successful high-level programming "
63       "language was Fortran, developed from 1954 to 1957 "
64       "by a team of IBM researchers led by John Backus. "
65       "The success of FORTRAN led to the formation of a "
66       "committee of scientists to develop a \"universal\" "
67       "computer language; the result of their effort was "
68       "ALGOL 58\. Separately, John McCarthy of MIT developed "
69       "Lisp, the first language with origins in academia "
70       "to be successful. With the success of these initial "
71       "efforts, programming languages became an active "
72       "topic of research in the 1960s and beyond."
73   },
74 ]
75 
76 response = client.chat.completions.create(
77     model=model,
78     messages=messages,
79     max_tokens=100,  
80     temperature=0,
81 )
82 
83 print(response.choices[0].message.content)
84 EOF
```

We should have a similar result to the following one (beautified for better readability):

```
 1 [
 2   "first programming language",
 3   "Plankalkül",
 4   "Konrad Zuse",
 5   "1940s",
 6   "1972",
 7   "1998",
 8   "high-level programming language",
 9   "Fortran",
10   "1954",
11   "1957",
12   "IBM",
13   "John Backus",
14   "FORTRAN",
15   "universal computer language",
16   "ALGOL 58",
17   "John McCarthy",
18   "MIT",
19   "Lisp",
20   "academia",
21   "programming languages",
22   "research",
23   "1960s"
24 ]
```

Let’s examine another example where we provide a template that the model should follow to generate the output. In this instance, we will ask the model to generate the all-time high price of a cryptocurrency. The output should adhere to the following format:

```
1 - [crypto symbol] was created in [crypto creation year].
2 - You can learn more about it here: 
3 [crypto website]
4 - You can get the latest price here: 
5 https://www.coingecko.com/en/coins/[crypto name]
6 - Its all-time high is [all-time high price].
7 - Its all-time low is [all-time low price].
```

This is the implementation:

```
 1 cat > src/app.py << EOF
 2 # app.py : Generate information about a crypto
 3 # Usage: python3 app.py [crypto name]
 4 from api import client
 5 import sys
 6 
 7 model = "gpt-4"
 8 # The name of the crypto is passed as an argument 
 9 # (for example: python3 crypto.py cardano)
10 try:
11   crypto = sys.argv[1]
12 except:
13   print("""
14 Please provide the name of the crypto as an argument.
15 Examples: 
16   python3 crypto.py cardano
17   python3 crypto.py bitcoin
18 """)
19   exit()
20 
21 messages = [
22   {
23     "role": "system",
24     "content": "You are a smart assistant.",
25   },  
26   {
27     "role": "user", 
28     "content": "Bitcoin",
29   },
30   {
31     "role": "assistant",
32     "content":
33       "- BTC was created in 2008.\n"
34       "- You can learn more about it here:\n"
35       "https://bitcoin.org/en/\n"
36       "- You can get the latest price here:\n"
37       "https://www.coingecko.com/en/coins/bitcoin\n"
38       "- Its all-time high is $64,895.00.\n"
39       "- Its all-time low is $67.81.\n"
40   },   
41   {
42     "role": "user", 
43     "content": "Ethereum",
44   },
45   {
46     "role": "assistant",
47     "content":
48       "- ETH was created in 2015.\n"
49       "- You can learn more about it here:\n"
50       "https://ethereum.org/en/\n"
51       "- You can get the latest price here:\n"
52       "https://www.coingecko.com/en/coins/ethereum\n"
53       "- Its all-time high is $4,362.35.\n"
54       "- Its all-time low is $0.43.\n"
55   },   
56   {
57     "role": "user", 
58     "content": "Dogecoin",
59   },
60   {
61     "role": "assistant",
62     "content":
63       "- DOGE was created in 2013.\n"
64       "- You can learn more about it here:\n"
65       "https://dogecoin.com/\n"
66       "- You can get the latest price here:\n"
67       "https://www.coingecko.com/en/coins/dogecoin\n"
68       "- Its all-time high is $0.73.\n"
69       "- Its all-time low is $0.00008690.\n"
70   },   
71   {
72     "role": "user", 
73     "content": crypto,
74   }
75 ]
76 
77 response = client.chat.completions.create(
78     model=model,
79     messages=messages,
80 )
81 
82 output = response.choices[0].message.content.strip()
83 print(output)
84 EOF
```

We can test the code by running the following command:

```
1 python src/app.py cardano
```

This is the output:

```
1 - ADA was created in 2017.
2 - You can learn more about it here: 
3 https://www.cardano.org/en/home/
4 - You can get the latest price here: 
5 https://www.coingecko.com/en/coins/cardano
6 - Its all-time high is $3.09.
7 - Its all-time low is $0.01735462.
```

## Overgeneration and Selection

In this example, we will use GPT-4 for social media posts. The text below will be our starting point for the tweet:

```
1 The first programming language to be invented was Plankalkül, which was designed by \
2 Konrad Zuse in the 1940s, but not publicly known until 1972 (and not implemented unt\
3 il 1998). The first widely known and successful high-level programming language was \
4 Fortran, developed from 1954 to 1957 by a team of IBM researchers led by John Backus\
5 . The success of FORTRAN led to the formation of a committee of scientists to develo\
6 p a "universal" computer language; the result of their effort was ALGOL 58\. Separate\
7 ly, John McCarthy of MIT developed Lisp, the first language with origins in academia\
8  to be successful. With the success of these initial efforts, programming languages \
9 became an active topic of research in the 1960s and beyond.
```

The issue is that this text is too lengthy for a tweet (731 characters). We also need to incorporate hashtags into the tweet, limiting the final tweet to a maximum of 280 characters.

We will select the most crucial keywords from the previous example for the hashtags. Hence, we will execute two API calls:

*   The first API call will generate the keywords.
*   The second API call will create the tweet.

When the output of one prompt is the input of another, it’s termed “prompt chaining”. More specifically, it’s “sequential prompt chaining” as the output of the first prompt is the input of the second.

The challenge lies in crafting a tweet within the 280 character limit. A common issue with LLMs like GPT-4 is their tendency to disregard user-defined limits in the prompt. To address this, we’ll employ three techniques:

1.  We’ll use the few-shot learning technique, providing the model with examples of tweets that adhere to the 280 character limit. This will help the model learn to create tweets within this limit.
2.  We’ll use the `temperature` parameter to constrain the model’s creativity, thereby reducing the risk of generating an overly long tweet. This task doesn’t necessitate high creativity. A certain level of determinism might suffice for a good tweet. Suitable `temperature` values could range from 0.5 to 1\. Experimenting with different values to find what works best is also recommended.
3.  We’ll generate multiple tweets and select the one that fits within the 280 character limit.

Here is the implementation:

```
 1 cat > src/app.py << EOF
  2 from api import client
  3 
  4 model = "gpt-4"
  5 # First prompt to hashtags into a Python list
  6 messages = [
  7   {
  8     "role": "system",
  9     "content": 
 10       "You are a helpful bot that helps people " 
 11       "extract hashtags from text to use them "
 12       "on Twitter.",
 13   },  
 14   {
 15     "role": "user", 
 16     "content": 
 17       "In a whimsical town, old tortoise Orion "
 18       "scattered sunflower seeds atop a hill, "
 19       "believing they carried wishes to the "
 20       "stars. Unknown to him, children below "
 21       "rejoiced, believing these seeds were "
 22       "blessings from the sky. Sometimes, "
 23       "simple acts create magic."
 24   },
 25   {
 26     "role": "assistant",
 27     "content": "#Wishes #Blessings  #Magic",
 28   },
 29   {
 30     "role": "user", 
 31     "content": 
 32       "In the world of quantum computing, "
 33       "the Hadron Processing Unit (HPU) "
 34       "stands out. Utilizing qubit superposition, "
 35       "it offers exceptional speeds. Paired with "
 36       "nanophotonic circuits, it ensures fast qubit "
 37       "communication, while quantum tunneling aids "
 38       "in error correction. With quantum annealing "
 39       "algorithms, the HPU brings us closer to "
 40       "achieving quantum supremacy."
 41   },
 42   {
 43     "role": "assistant",
 44     "content": 
 45       "#QuantumComputing #Qubit #QuantumAlgorithms",
 46   },  
 47   {
 48     "role": "user", 
 49     "content":
 50       "What makes a good friend is someone who is "
 51       "there for you when you need them. They are "
 52       "someone who will listen to your problems "
 53       "and help you find solutions. They are "
 54       "someone who will be there for you "
 55       "when you need them most."
 56   },
 57   {
 58     "role": "assistant",
 59     "content": "#Friendship #FriendshipQuotes #Support",
 60   },   
 61   {
 62     "role": "user", 
 63     "content": 
 64       "The first programming language to be invented "
 65       "was Plankalkül, which was designed by Konrad "
 66       "Zuse in the 1940s, but not publicly known until "
 67       "1972 (and not implemented until 1998). The first "
 68       "widely known and successful high-level programming "
 69       "language was Fortran, developed from 1954 to 1957 "
 70       "by a team of IBM researchers led by John Backus. "
 71       "The success of FORTRAN led to the formation of "
 72       "a committee of scientists to develop a "
 73       "\"universal\" computer language; the result of "
 74       "their effort was ALGOL 58\. Separately, John McCarthy "
 75       "of MIT developed Lisp, the first language with "
 76       "origins in academia to be successful. With the "
 77       "success of these initial efforts, programming "
 78       "languages became an active topic of research "
 79       "in the 1960s and beyond."
 80   },
 81 ]
 82 
 83 response = client.chat.completions.create(
 84     model=model,
 85     messages=messages,
 86     max_tokens=100,  
 87     temperature=0,
 88     stop=["\n", "assistant:", "user:"],
 89 )
 90 
 91 hashtags = response.choices[0].message.content
 92 
 93 # Second prompt to generate a tweet
 94 # By giving the hashtags as input, the model 
 95 # will generate a tweet. Examples are provided 
 96 # in the messages list to give the model 
 97 # some guidance about the task especially the 
 98 # length of the tweet but you can also guide it
 99 # through a special style/tone of writing.
100 
101 messages = [
102   {
103     "role": "system",
104     "content": 
105       "You are an intelligent assistant that assists "
106       "users in creating a tweet with hashtags based "
107       "on a given text. The tweet should be between "
108       "100 and 280 characters in length."
109   },  
110   {
111     "role": "user",
112     "content": 
113       "OpenAI has been pushing the boundaries of large "
114       "language models, making them more accessible to "
115       "the public and businesses alike. The models can "
116       "generate human-like text, assist in writing, "
117       "answer questions, and more. "
118       "#OpenAI #AI #LanguageModels"
119   },
120   {
121     "role": "assistant",
122     "content": 
123       "OpenAI advances large language models for public "
124       "and business use. They generate human-like text, "
125       "assist writing, and answer questions. "
126       "#OpenAI #AI #LanguageModels"
127   },
128   {
129     "role": "user",
130     "content": 
131       "The Eiffel Tower, located in Paris, France, "
132       "is a world-renowned architectural marvel and "
133       "a symbol of love. Many tourists visit it annually "
134       "to witness its grandeur and romantic ambiance. "
135       "#EiffelTower #Paris #Romance"
136   },
137   {
138     "role": "assistant",
139     "content": 
140       "Paris's Eiffel Tower is an iconic symbol of love, "
141       "drawing tourists worldwide to its majestic "
142       "presence. "
143       "#EiffelTower #Paris #Love"
144   },
145   {
146     "role": "user",
147     "content": 
148       "Yoga is an ancient practice originating from India. "
149       "It focuses on mental, physical, and spiritual "
150       "well-being, offering exercises and meditations "
151       "that promote holistic health. "
152       "#Yoga #Wellness #Meditation"
153   },
154   {
155     "role": "assistant",
156     "content": 
157       "Yoga, from India, balances mind, body, and spirit "
158       "through exercises and meditation. "
159       "#Yoga #HolisticHealth #Meditation"
160   },
161   {
162     "role": "user",
163     "content": 
164       "Pandas are native to South Central China and are known "
165       "for their distinct black and white appearance. They "
166       "mostly eat bamboo and are a symbol of peace and "
167       "conservation efforts. "
168       "#Pandas #China #Conservation"
169   },
170   {
171     "role": "assistant",
172     "content": 
173       "Native to China, pandas with their iconic black and "
174       "white look are symbols of peace and conservation. "
175       "#Pandas #China #Peace"
176   },
177   {
178     "role": "user",
179     "content": 
180       "The Grand Canyon is a steep-sided canyon carved by "
181       "the Colorado River in the U.S. state of Arizona. "
182       "It's one of the most famous landmarks and is known "
183       "for its immense size and its intricate and colorful "
184       "landscape. "
185       "#GrandCanyon #Arizona #Nature"
186   },
187   {
188     "role": "assistant",
189     "content": 
190       "The Grand Canyon, carved by the Colorado River in "
191       "Arizona, is famous for its immense size and colorful "
192       "landscape. "
193       "#GrandCanyon #Arizona #Nature"
194   },
195   {
196     "role": "user", 
197     "content": 
198       "The first programming language to be invented was "
199       "Plankalkül, which was designed by Konrad Zuse in "
200       "the 1940s, but not publicly known until 1972 "
201       "(and not implemented until 1998). The first widely "
202       "known and successful high-level programming language "
203       "was Fortran, developed from 1954 to 1957 by a team "
204       "of IBM researchers led by John Backus. The success "
205       "of FORTRAN led to the formation of a committee of "
206       "scientists to develop a \"universal\" computer "
207       "language; the result of their effort was ALGOL 58\. "
208       "Separately, John McCarthy of MIT developed Lisp, "
209       "the first language with origins in academia to be "
210       "successful. With the success of these initial efforts, "
211       "programming languages became an active topic of "
212       f"research in the 1960s and beyond. {hashtags}"
213   },
214 ]
215 
216 # We generate 5 tweets and select the first 
217 # one that is less than 280 characters
218 response = client.chat.completions.create(
219     model=model,
220     messages=messages,
221     max_tokens=80,
222     temperature=0.5,
223     stop=["\n", "assistant:", "user:"],
224     n=5
225 )
226 
227 for choice in response.choices:
228     tweet  = choice.message.content
229     length = len(tweet)
230     if length <= 280:        
231         print(tweet)        
232         print()
233         break
234 EOF
```

This is an example of what the output could look like:

```
1 The first programming language, Plankalkül, was designed by Konrad Zuse. Later, Fort\
2 ran became the first successful high-level language, leading to the development of A\
3 LGOL 58 and Lisp. #ProgrammingLanguages #Plankalkül #Fortran #ALGOL58 #Lisp
```

The length of the tweet is 243, which is less than 280\. GPT models are not perfect when it comes to generating text of a specific length. Therefore, we need to overgenerate and select the best tweet that fits the 280-character limit. This technique was coupled with the few-shot learning technique in our code to help the model learn how to generate better tweets.

## General Knowledge Prompting (GKP): Generating a Rap Song

In this example, we are going to see how to generate a rap song with a certain subgenre, for example, old-school rap. To get better results, we are going to use a technique called [General Knowledge Prompting](https://arxiv.org/pdf/2110.08387.pdf) which consists of generating knowledge about the task by the model and then use this knowledge to feed the model and generate the output.

![](resources/gk.jpg)

General Knowledge Prompting. Source: Liu, J., Liu, A., Lu, X., Welleck, S., West, P., Bras, R. L., Choi, Y., & Hajishirzi, H. (2021). Generated Knowledge Prompting for Commonsense Reasoning. ArXiv. /abs/2110.08387

The first step is to generate knowledge about the task. In this case, we are going to generate knowledge about old-school rap using the following prompt:

```
1 What are the lyrical characteristics and themes of old-school rap?
```

The second step is to use this knowledge to feed the model and generate the output. We are going to use the following prompt:

```
1 [output of the first prompt]
2 
3 Create lyrics for an old-school rap song about justice and equality.
```

This task requires a high level of creativity. Therefore, we are going to use a high value for the `temperature` parameter. Here is the implementation:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 # First prompt to generate knowledge
 6 prompt = """
 7   Write a concise paragraph about 
 8   the lyrical characteristics 
 9   and themes of old-school rap.
10   """
11 messages = [
12   {
13     "role": "system",
14     "content": "You are a smart assistant.",
15   },  
16   {
17     "role": "user", 
18     "content": prompt,
19   }
20 ]
21 
22 response = client.chat.completions.create(
23     model=model,
24     messages=messages,
25     max_tokens=200,  
26     temperature=0.5,
27     stop=["assistant:", "user:"],
28 )
29 
30 output = response.choices[0].message.content
31 
32 # Second prompt to generate the lyrics
33 # By feeding the output of the first prompt 
34 # as the input of the second prompt, 
35 # we can generate a better response
36 prompt = f"""Context: {output}
37 Task: Create lyrics for an old-school 
38 rap song about justice and equality.
39 """
40 messages = [
41   {
42     "role": "system",
43     "content": 
44       "You are a popular old-school rap lyricist.",
45   },  
46   {
47     "role": "user",
48     "content": prompt,
49   },
50 ]
51 
52 # We generate 5 tweets and select 
53 # the first one that is less 
54 # than 280 characters
55 response = client.chat.completions.create(
56     model=model,
57     messages=messages,
58     max_tokens=500,
59     temperature=1,
60     stop=["assistant:", "user:"],
61 )
62 
63 output = response.choices[0].message.content
64 print(
65   "This is the prompt we fed to the model"
66   f":\n\n{prompt}"
67 )
68 print()
69 print(
70   f"This is the result:\n\n{output}"
71 )
72 EOF
```

This is the result:

```
 1 PROMPT:
 2 Context: old-school rap, prevalent from the late 1970s to the mid-1980s, is characte\
 3 rized by its uncomplicated, direct lyrical style. The lyrics often revolve around th\
 4 emes of social commentary, daily experiences, and storytelling, with a strong emphas\
 5 is on rhyme and rhythm. The language is typically straightforward and unambiguous, w\
 6 ith a focus on clever wordplay and rhythmic syncopation. The beats are usually funk \
 7 or disco-inspired, providing a groovy backdrop for the lyrical narratives.
 8 Task: Create lyrics for an old-school rap song about justice and equality.
 9 
10 
11 RESPONSE:
12 (Verse 1)
13 Ayo, I'm bringing the word from the back, right,
14 In a world full of chaos, I shine a spotlight,
15 On the streets, in the alleys, cold and dark,
16 Where justice needs to land, leave the righteous mark.
17 
18 Kids in the ghettos, made of steel, made of stone,
19 Each one born a king, but denied a throne.
20 Every voice should be heard, every story told,
21 Cos' every man's worth more than silver and gold.
22 
23 (Chorus)
24 We need justice, we need peace,
25 Gotta stand up, for the ones who ceased.
26 In this land of dreams, we're all siblings,
27 Say no to the paupers, yes to the kings.
28 
29 (Verse 2)
30 Cops on the corner, cuffing innocence,
31 Law ain't about oppression, but defense.
32 Our streets aren't warzones, they're our homes,
33 They supposed to protect us, not throw stones.
34 
35 It's about equality, about respect,
36 High time the top dogs start to reflect.
37 We won't be pacified, won't stay quiet,
38 Cos' the biggest weapon is a non-violent fight.
39 
40 (Chorus)
41 We need justice, we need peace,
42 No more battles, just a love increase.
43 Yearning for the day when we all can sing,
44 In the land of the free, we're all king.
45 
46 (Outro)
47 On the mic, I fight with words, not with my fists,
48 Reality's tough, but hope always persists. 
49 Justice for all, not just for a few,
50 One love y'all, from this rappin' guru.
```

You can adjust the `temperature` parameter for more or less creative results, and `max_tokens` for longer or shorter outcomes.

## Context Stuffing: Is Apple a Fruit or a Company?

Let’s create a small app that determines whether a word is a noun or an adjective. One of the challenges with this can be observed when we provide the model with words such as “light”. “Light” can be a noun, an adjective, a verb, or an adverb.

*   The light is red. (noun)
*   This desk is very light. (adjective)
*   You light up my life. (verb)
*   He stepped lightly on the snow, trying not to leave deep footprints. (adverb)

As a proof of concept, we can ask the model:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 prompt = "Determine the part of speech of the word 'light'."
 6 messages = [
 7   {
 8     "role": "system",
 9     "content": "You are a smart assistant.",
10   },  
11   {
12     "role": "user", 
13     "content": prompt,
14   }
15 ]
16 
17 response = client.chat.completions.create(
18     model=model,
19     messages=messages,
20 )
21 
22 output = response.choices[0].message.content
23 print(output)
24 EOF
```

After executing the code, these are some responses:

```
1 The word "light" can be used as a noun or as a verb. As a noun, it refers to the nat\
2 ural agent that stimulates sight and makes things visible. As a verb, it means to pr\
3 ovide with light or to ignite or kindle.
```

```
1 The word 'light' can be a noun or a verb, depending on its usage in a sentence. As a\
2  noun, it refers to illumination or a source of illumination. As a verb, it means to\
3  illuminate or to ignite something.
```

```
1 The word 'light' can function as both a noun and a verb, depending on its usage in a\
2  sentence. As a noun, 'light' refers to the natural agent that stimulates sight and \
3 makes things visible. As a verb, 'light' means to ignite or illuminate something.
```

```
 1 The word 'light' can function as different parts of speech depending on its usage:
 2 
 3 1\. Noun: "Turn on the light." (referring to illumination)
 4 2\. Adjective: "The room is light and airy." (referring to brightness or weight)
 5 3\. Verb: "He will light the candle." (referring to causing something to start burnin\
 6 g)
 7 4\. Adverb: "She ran lightly across the field." (referring to how something is perfor\
 8 med)
 9 
10 To determine the specific part of speech, the context of the sentence is important.
```

Some of the above responses are correct, while others are not. The issue is that the model cannot determine the part of speech for the word “light” due to insufficient context. To address this, we can employ a technique known as “context stuffing”. The primary concept is to give the model more context to assist it in determining the part of speech for the word “light”. This can be achieved by supplying the model with a sentence that includes the word “light” and the part of speech we wish to identify.

For example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 
 6 prompt_a = """The light is red. Determine the part 
 7 of speech of the word 'light'.\n\n"""
 8 
 9 prompt_b = """This desk is very light. Determine 
10 the part of speech of the word 'light'.\n\n"""
11 
12 prompt_c = """You light up my life. Determine the 
13 part of speech of the word 'light'.\n\n"""
14 
15 prompt_d = """He stepped light on the snow, trying 
16 not to leave deep footprints. Determine the part of 
17 speech of the word 'light'.\n\n"""
18 
19 for prompt in [
20   prompt_a, 
21   prompt_b, 
22   prompt_c, 
23   prompt_d
24 ]:
25   messages = [
26     {
27       "role": "system",
28       "content": "You are a smart assistant.",
29     },  
30     {
31       "role": "user", 
32       "content": prompt,
33     }
34   ]
35 
36   response = client.chat.completions.create(
37       model=model,
38       messages=messages,
39   )
40 
41   output = response.choices[0].message.content
42   print(output)
43   print()
44 EOF
```

By using context stuffing, we can influence the model’s response. A context is a hint given to the model to guide it through user-defined patterns. This is the output:

```
1 The word 'light' is functioning as a noun in this sentence.
2 
3 In the sentence "This desk is very light," the word "light" is being used as an adje\
4 ctive to describe the weight of the desk.
5 
6 The word 'light' in the phrase "You light up my life" is used as a noun.
7 
8 In this context, the word "light" is used as an adverb modifying the verb "stepped."
```

There are other words that can be used as a noun, adjective, verb, or adverb simultaneously. For example, “firm”, “fast”, “well”, etc., and the above example applies to them too.

![](resources/tweet_1271311766639611906_20230202110915_via_10015_io.png)

A tweet by Greg Brockman co-founder and president of OpenAI

Let’s examine another example where we provide two prompts to the model. In the first instance, we want the model to understand that “Apple” is a company. In the second prompt, we want the model to understand that “Apple” could be a company or a fruit. Here is the implementation:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 prompt_a = """
 6 Huawei:
 7 company
 8 
 9 Google:
10 company
11 
12 Microsoft:
13 company
14 
15 Apple:
16 """
17 prompt_b = """
18 Huawei:
19 company
20 
21 Google:
22 company
23 
24 Microsoft:
25 company
26 
27 Apricot:
28 Fruit
29 
30 Apple:
31 """
32 
33 for prompt in [prompt_a, prompt_b]:
34   messages = [
35     {
36       "role": "system",
37       "content": 
38         "You are a smart assistant.",
39     },  
40     {
41       "role": "user", 
42       "content": prompt,
43     }
44   ]
45 
46   response = client.chat.completions.create(
47       model=model,
48       messages=messages,
49   )
50 
51   output = response.choices[0].message.content
52   print(output)
53   print()
54 EOF
```

And this was the output:

```
1 company
2 
3 Fruit and company
```

Even if the example is simple, it shows how context stuffing can be used to influence the model’s response. Here is a second example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 
 6 # Prompt for generating a Dockerfile for a 
 7 # Python application
 8 prompt_dockerfile = """
 9 # Dockerfile for Node.js:
10 FROM node:14
11 WORKDIR /app
12 COPY . /app
13 RUN npm install
14 EXPOSE 8080
15 CMD ["node", "app.js"]
16 
17 # Dockerfile for Python:
18 """
19 
20 # Prompt for generating a Kubernetes deployment 
21 # script for a MySQL database
22 prompt_kubernetes = """
23 # Kubernetes deployment for Redis:
24 apiVersion: apps/v1
25 kind: Deployment
26 metadata:
27   name: redis-deployment
28 spec:
29   selector:
30     matchLabels:
31       app: redis
32   template:
33     metadata:
34       labels:
35         app: redis
36     spec:
37       containers:
38       - name: redis
39         image: redis
40         ports:
41         - containerPort: 6379
42 
43 # Kubernetes deployment for MySQL:
44 """
45 
46 for prompt in [
47   prompt_dockerfile, 
48   prompt_kubernetes
49 ]:
50   messages = [
51     {
52       "role": "system",
53       "content": 
54         "You are a smart assistant who writes "
55         "configuration scripts.",
56     },  
57     {
58       "role": "user", 
59       "content": prompt,
60     }
61   ]
62 
63   response = client.chat.completions.create(
64       model=model,
65       messages=messages,
66   )
67 
68   output = response.choices[0].message.content
69   print(output.strip())
70   print("---")
71 EOF
```

In this example, context stuffing is used to guide the model to generate specific configuration scripts. The model is given examples of what is expected (a Dockerfile for Node.js, a Kubernetes deployment for Redis) and then asked to generate similar content for a different technology (Python Dockerfile, MySQL Kubernetes Deployment ..etc). This can ensure that the model’s output aligns more closely with the specific requirements of each technology (Dockerfile, Kubernetes manifest). As a result, the model is able to generate more accurate content.

Let’s imagine a software company that wants to automate their technical support process. The company provides a variety of products, including cloud services, developer tools, and enterprise solutions. The company’s customer support often deals with technical queries that require specific and detailed responses. To enhance efficiency and accuracy, the company implements a chatbot using context stuffing techniques to handle complex technical queries. This is how it works:

*   The chatbot first categorizes incoming queries based on keywords, product names, and the nature of the query (e.g., troubleshooting, configuration, best practices).
*   Based on the result of the categorization process, the chatbot prepares a contextually relevant prompt. For example, if a query is about configuring a cloud service, the chatbot will preload examples of similar configurations.
*   The chatbot uses these context-stuffed prompts to generate specific, relevant answers. This may include step-by-step guides, code snippets, or troubleshooting advice.
*   If the initial response is not sufficient, the chatbot uses follow-up questions from the user to further refine the context and provide more accurate answers.

This approach improves the technical support quality.

## Dynamic Max Tokens

In this example, we’re requesting the model to generate a to-do list for establishing a company in the US. We require the first ‘n’ items on the list, where ‘n’ is dynamically defined by the user. For instance, if the user desires 5 items, the model should generate 5 items. To accomplish this, we need to utilize the `stop` parameter to halt the list generation when the model reaches the desired number of items.

We also desire the output to be formatted as follows:

```
1 Task 1: [task 1]
2 Task 2: [task 2]
3 Task 3: [task 3]
4 ..
5 Task n: [task n]
```

To do this, we can guide the model in the prompt with the following text:

```
1 prompt = "Create a to-do list to create a company in US\n\nTask 1:"
```

Then, we can use the following `stop` parameter:

```
1 Task [n]:
```

`[n]` will be replaced by the number of tasks given by the user.

Let’s see how to implement this:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import sys
 4 
 5 model = "gpt-4"
 6 # Read the number of tasks from the command line
 7 try:
 8   number_of_tasks =  int(sys.argv[1])
 9 except:
10   print("""
11 Please provide the number of tasks as an argument.
12 Examples: 
13   python src/app.py 5
14   python src/app.py 10
15 """)
16   exit()
17 # Create a prompt to guide the model to create 
18 # a to-do list with a given format
19 prompt = """
20 Create a to-do list to create a company in US
21   
22 Task 1:
23 """
24 
25 # Define the stop sequence. 
26 # If the user want to generate 5 tasks, 
27 # the stop sequence should include "Task 6:"
28 stop = [
29   f"Task {number_of_tasks + 1}:", 
30   "assistant:", 
31   "user:"
32   ]
33 
34 messages = [
35   {
36     "role": "system",
37     "content": "You are a smart assistant.",
38   },  
39   {
40     "role": "user", 
41     "content": prompt,
42   }
43 ]
44 
45 response = client.chat.completions.create(
46     model=model,
47     messages=messages,
48     max_tokens=200,      
49     stop=stop,
50 )
51 
52 output = response.choices[0].message.content
53 
54 # Concatenate "Task 1:" and the output
55 full_response = "Task 1: " + output
56 
57 print(full_response)
58 EOF
```

A problem may arise if the user wants to generate a large number of tasks. For example, if the user wants to generate 100 tasks, the model may not be able to do it because it will reach the maximum number of tokens defined by the `max_tokens` parameter. In this case, we can make this parameter dynamic by calculating the number of tokens required to generate the desired number of tasks. We can do this by using the following estimation suggested by OpenAI documentation:

> A helpful rule of thumb is that one token generally corresponds to [4 characters of text for common English text. This translates to roughly 3/4 of a word (so 100 tokens]= 75 words).

This is the estimation applied to our example:

*   A task requires 150 characters, which is equivalent to 150x3/4 tokens ~= 113 tokens. To get longer tasks, we can increase the number of characters (e.g. 300 characters = 300x3/4 tokens = 225 tokens).
*   The defined prompt requires 17 tokens.

To generate “n” tasks, we need to generate “n” * 113 + 17 tokens. Therefore, we can define the `max_tokens` parameter as follows:

```
1 max_tokens = number_of_tasks * 113 + 17
```

As a result, this is our final code:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import sys
 4 
 5 model = "gpt-4"
 6 # Read the number of tasks from the command line
 7 try:
 8   number_of_tasks =  int(sys.argv[1])
 9 except:
10   print("Please provide the number of tasks "
11   "as an argument.\n Examples:\n" 
12   "python src/app.py 5"
13   "python src/app.py 10"
14 )
15   exit()
16 
17 # Create a prompt to guide the model 
18 # to create a to-do list with a given format
19 prompt = """
20 Create a to-do list to create a company in US
21 
22 Task 1:
23 """
24 
25 # Define the stop sequence. 
26 # If the user want to generate 5 tasks, 
27 # the stop sequence should include "Task 6:"
28 stop = [
29   f"Task {number_of_tasks + 1}:", 
30   "assistant:", 
31   "user:"
32 ]
33 
34 # Define the max tokens.
35 max_tokens = number_of_tasks * 113 + 17
36 
37 messages = [
38   {
39     "role": "system",
40     "content": 
41       "You are a smart assistant.",
42   },  
43   {
44     "role": "user", 
45     "content": prompt,
46   }
47 ]
48 
49 response = client.chat.completions.create(
50     model=model,
51     messages=messages,
52     max_tokens=max_tokens,
53     stop=stop,
54 )
55 
56 output = response.choices[0].message.content
57 
58 # Concatenate "Task 1:" and the output
59 full_response = "Task 1: " + output
60 
61 print(full_response)
62 EOF
```

We could test some other variations by adding and experimenting with the `frequency_penalty` and `presence_penalty` parameters.

## Creating an Interactive CLI-Based Assistant

Our goal is to develop a command-line tool that can assist us with Linux commands through conversation.

Let’s start with this example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 messages = [
 6   {
 7     "role": "system",
 8     "content": 
 9       "You are a smart assistant."
10   },
11   {
12     "role": "user",
13     "content": 
14       "List all the files in the current "
15       "directory."
16   },
17   {
18     "role": "assistant",
19     "content": 
20       "ls -l"
21   },
22   {
23     "role": "user",
24     "content":       
25       "List all the files in the current "
26       "directory, including hidden files."
27   },
28   {
29     "role": "assistant",
30     "content": 
31       "ls -la"
32   },
33   {
34     "role": "user",
35     "content": 
36       "Delete all the files in the current "
37       "directory."
38   },
39   {
40     "role": "assistant",
41     "content": 
42       "rm *"
43   },
44   {
45     "role": "user",
46     "content": 
47       "Count the number of occurrences of "
48       "the word 'sun' in the file 'test.txt'."
49   },
50   {
51     "role": "assistant",
52     "content": 
53       "grep -o 'sun' test.txt | wc -l"
54   },
55   {
56     "role": "user",
57     "content": 
58       "Count the number of files in the current " 
59       "directory."
60   }
61 ]
62 
63 response = client.chat.completions.create(
64     model=model,
65     messages=messages,
66     max_tokens=200,
67     temperature=0,
68 )
69 
70 output = response.choices[0].message.content.strip()
71 print(output)
72 EOF
```

We need a deterministic response from the model, which is why we are using the `temperature` parameter with a value of 0\. We also provided the model with enough tokens to generate the output by using the `max_tokens` parameter.

The answer provided by the model (to the latest prompt “Count the number of files in the current directory.”) should be:

```
1 ls -l | wc -l
```

We are going to use [click](https://click.palletsprojects.com/) (CLI Creation Kit), a Python package for creating command line interfaces with minimal code. This will make our program more interactive.

Start by installing the Python package after activating the virtual development environment:

```
1 workon openaigptforpythondevelopers
2 pip install click==8.1.3
```

Now let’s start using click to create our CLI.

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import click
 4 
 5 model = "gpt-4"
 6 
 7 base_messages = [
 8   {
 9     "role": "system",
10     "content": 
11       "You are a smart assistant."
12   },
13   {
14     "role": "user",
15     "content": 
16       "List all the files in the current "
17       "directory."
18   },
19   {
20     "role": "assistant",
21     "content": 
22       "ls -l"
23   },
24   {
25     "role": "user",
26     "content":
27       "List all the files in the current "
28       "directory, including hidden files."
29   },
30   {
31     "role": "assistant",
32     "content": 
33       "ls -la"
34   },
35   {
36     "role": "user",
37     "content": 
38       "Delete all the files in the current "
39       "directory."
40   },
41   {
42     "role": "assistant",
43     "content": 
44       "rm *"
45   },
46   {
47     "role": "user",
48     "content": 
49       "Count the number of occurrences of "
50       "the word 'sun' in the file 'test.txt'."
51   },
52   {
53     "role": "assistant",
54     "content": 
55       "grep -o 'sun' test.txt | wc -l"
56   },
57 ]
58 
59 while True:
60     messages = base_messages.copy()
61 
62     # read the user input
63     request = input(
64       click.style(
65         "Input: ", 
66         fg="green"
67       )
68     )
69     
70     # add the user input to the messages
71     messages.append(
72         {
73             "role": "user",
74             "content": f"{request}"
75         }
76     )
77 
78     # send the messages to the API
79     response = client.chat.completions.create(
80         model=model,
81         messages=messages,
82         max_tokens=200,
83         temperature=0,        
84     )
85     
86     # get the command from the response
87     command = response.choices[0].message.content.strip()    
88 
89     # Print the command in a nice way
90     click.echo(
91       click.style(
92         "Output: ", fg="yellow"
93       ) + command
94     )
95     click.echo()
96 EOF
```

We are using the same prompts. The only change we made was adding “click” to the code inside an infinite while loop. When running the “app.py”, our program will ask for an input (`request`), then it will insert it into the prompt and pass it to the API.

At the end of the program, “click” prints the result. The final `click.echo()` will print an empty line.

The following text shows a dialogue between the user and the assistant:

```
1 Input: Find all files that start with "learn_" in the home folder and its subfolders
2 Output: find ~/ -name "learn_*"
3 
4 Input: Show the CPU architecture
5 Output: uname -m
6 
7 Input: List only hidden files in the directory /home/user/my_project
8 Output: ls -d /home/user/my_project/.*
```

Let’s implement an exit command: We want to exit the program when the user types `exit` or `quit`. We can achieve this by adding the following code to the while loop:

```
1 # app.py
2 # ...
3 while True:
4     # ...
5     if request.lower() in ["exit", "quit"]:
6         break    
7     # ...
```

Finally, we want to add the ability to execute the command generated by the model. Here’s how to do it:

```
 1 cat > src/app.py << EOF
  2 from api import client
  3 import click
  4 import os
  5 
  6 model = "gpt-4"
  7 base_messages = [
  8   {
  9     "role": "system",
 10     "content": 
 11       "You are a smart assistant."
 12   },
 13   {
 14     "role": "user",
 15     "content": 
 16       "List all the files in the current "
 17       "directory."
 18   },
 19   {
 20     "role": "assistant",
 21     "content": 
 22       "ls -l"
 23   },
 24   {
 25     "role": "user",
 26     "content": 
 27       "List all the files in the current 
 28       "directory, including hidden files."
 29   },
 30   {
 31     "role": "assistant",
 32     "content": 
 33       "ls -la"
 34   },
 35   {
 36     "role": "user",
 37     "content": 
 38       "Delete all the files in the current "
 39       "directory."
 40   },
 41   {
 42     "role": "assistant",
 43     "content": 
 44       "rm *"
 45   },
 46   {
 47     "role": "user",
 48     "content": 
 49       "Count the number of occurrences of "
 50       "the word 'sun' in the file 'test.txt'."
 51   },
 52   {
 53     "role": "assistant",
 54     "content": 
 55       "grep -o 'sun' test.txt | wc -l"
 56   },
 57 ]
 58 
 59 while True:
 60     messages = base_messages.copy()
 61 
 62     # read the user input
 63     request = input(
 64       click.style(
 65         "Input  (type 'exit' to quit): ", 
 66         fg="green"
 67       )
 68     )
 69     
 70     if request.lower() in ["exit", "quit"]:
 71         break    
 72 
 73     # add the user input to the messages
 74     messages.append(
 75         {
 76             "role": "user",
 77             "content": f"{request}"
 78         }
 79     )
 80 
 81     # send the messages to the API
 82     response = client.chat.completions.create(
 83         model=model,
 84         messages=messages,
 85         max_tokens=200,
 86         temperature=0,        
 87     )
 88     
 89     # get the command from the response
 90     command = response.choices[0].message.content.strip()    
 91 
 92     # Print the command in a nice way
 93     click.echo(
 94       click.style(
 95         "Output: ", 
 96         fg="yellow"
 97       ) + command
 98     )
 99     
100     # Ask the user if they want to execute the command
101     click.echo(
102       click.style(
103         "Execute? (y/n): ", 
104         fg="yellow"), 
105         nl=False
106     )
107     # Read the user input
108     choice = input()
109     
110     # If the user wants to execute the command, execute it
111     if choice == "y":
112       os.system(command)
113     elif choice == "n":
114       continue
115     else:
116       click.echo(
117         click.style(
118           "Invalid choice. Please enter 'y' or 'n'.", 
119           fg="red"
120         )
121       )
122     
123     click.echo()
124 EOF
```

Now if you execute `python app.py`, you will see your code asking whether you want to execute the command or not:

```
1 Input (type 'exit' to quit): list all files in /tmp
2 Output: ls /tmp
3 Execute? (y/n): y
4 <files in /tmp/ appears here>
5 
6 Input (type 'exit' to quit): list all files in /tmp
7 Output: ls /tmp
8 Execute? (y/n): cool
9 Invalid choice. Please enter 'y' or 'n'.
```

> ⚠️ If you are not familiar with Linux, please be careful when executing commands. You can test the code in a safe sandbox environment like a virtual machine or a container to avoid any damage to your system if you accidentally execute a harmful command.

We can also test the output of `os.system(command)` and show an error when it is not possible to execute a command:

```
 1 cat > src/app.py << EOF
  2 from api import client
  3 import click
  4 
  5 model = "gpt-4"
  6 base_messages = [
  7     {
  8         "role": "system",
  9         "content": 
 10           "You are a smart assistant."
 11     },
 12     {
 13         "role": "user",
 14         "content": 
 15           "List all the files in the current" 
 16           "directory."
 17     },
 18     {
 19         "role": "assistant",
 20         "content": 
 21           "ls -l"
 22     },
 23     {
 24         "role": "user",
 25         "content": 
 26         "List all the files in the current 
 27         "directory, including hidden files."
 28     },
 29     {
 30         "role": "assistant",
 31         "content": 
 32           "ls -la"
 33     },
 34     {
 35         "role": "user",
 36         "content": 
 37           "Delete all the files in the current "
 38           "directory."
 39     },
 40     {
 41         "role": "assistant",
 42         "content": 
 43           "rm *"
 44     },
 45     {
 46         "role": "user",
 47         "content": 
 48           "Count the number of occurrences of the" 
 49           "word 'sun' in the file 'test.txt'."
 50     },
 51     {
 52         "role": "assistant",
 53         "content": 
 54           "grep -o 'sun' test.txt | wc -l"
 55     }
 56 ]
 57 
 58 while True:
 59     messages = base_messages.copy()
 60 
 61     # read the user input
 62     request = input(
 63       click.style(
 64         "Input: (type 'exit' to quit): ", 
 65         fg="green"
 66       )
 67     )
 68     
 69     if request.lower() in ["exit", "quit"]:
 70         break    
 71 
 72     # add the user input to the messages
 73     messages.append(
 74         {
 75             "role": "user",
 76             "content": f"{request}"
 77         }
 78     )
 79 
 80     # send the messages to the API
 81     response = client.chat.completions.create(
 82         model=model,
 83         messages=messages,
 84         max_tokens=200,
 85         temperature=0,        
 86     )
 87     
 88     # get the command from the response
 89     command = response.choices[0].message.content.strip()    
 90 
 91     # Print the command in a nice way
 92     click.echo(
 93       click.style(
 94         "Output: ", 
 95         fg="yellow"
 96       ) + command
 97     )
 98     
 99     # Ask the user if they want to execute the command
100     click.echo(
101       click.style(
102         "Execute? (y/n): ", 
103         fg="yellow"
104       ), 
105       nl=False
106     )
107     # Read the user input
108     choice = input()
109     
110     # If the user wants to execute the command, execute it
111     if choice == "y":
112       r = os.system(command)
113       if r != 0:
114         click.echo(
115           click.style(
116             "Error executing command.", 
117             fg="red"
118           )
119         )
120     # If the user doesn't want to execute the command, continue    
121     elif choice == "n":
122       continue
123     else:
124       click.echo(
125         click.style(
126           "Invalid choice. Please enter 'y' or 'n'.", 
127           fg="red"
128         )
129       )
130     
131     click.echo()
132 EOF
```

## What’s Next?

The effectiveness of the Chat Completions API’s results is fundamentally influenced by the parameters we employ. However, this is not the only determinant of the quality of operate. In fact, the quality of the prompt, the set of examples used, the methodology applied in coding and problem-solving, and the clever thinking of the user all play a significant role in shaping the quality of results.

For this reason, it is of utmost importance to invest time in conceptualizing the problem at hand and determining the most effective strategy to address it. This requires a deep understanding of the problem, a thoughtful approach, and an innovative mindset. Moreover, careful consideration should be given to the construction of the prompt and the selection of examples.

One effective strategy for this is to imagine the problem and its solution being explained to a human. This can help ensure that the prompt and examples are clear, concise, and practical. Additionally, providing the model with examples of the desired output can be beneficial. This can guide the model and help it understand what is expected of it.

Furthermore, experimentation plays an important role in getting better results. It is important and necessary to experiment with various parameters, methodologies, prompts, and examples, and to iterate on them based on feedback and outcomes. This iterative process can lead to continuous improvement and ultimately, the best possible results.

In addition, employing the correct prompt engineering technique is critical for achieving optimal results. The choice of the right technique, based on the use case, can greatly influence the effectiveness of the model. In reality, prompting cannot be called “an exact science,” as it requires a lot of trial and error to achieve the best results. However, there are some best practices, rules of thumb, proven methods and occasionally tricks and hacks that can help improve results depending on the use case and the LLM you are using.

Few-shot learning, zero-shot learning, and general knowledge prompting are not the only prominent prompt engineering techniques. Others include Chain of Thought (CoT), Zero-shot CoT, Auto Chain of Thought (AutoCoT), Self-consistency, Transfer Learning, ReAct (Reason + Act), and more. Each technique has its own strengths and weaknesses.

If you are interested in this field, my guide, “[LLM Prompt Engineering For Developers: The Art and Science of Unlocking LLMs](https://www.google.com/search?q=LLM+Prompt+Engineering+For+Developers:+The+Art+and+Science+of+Unlocking+LLMs&oq=LLM+Prompt+Engineering+For+Developers%3A+The+Art+and+Science+of+Unlocking+LLMs)’ True Potential”, provides in-depth explanations of these techniques.

# Embedding

## What is an Embedding?

If we were to describe this feature in one sentence, we would say that text embedding represent text strings as vectors in high-dimensional space, enabling the measurement of similarity between them.

Embeddings, in general, are commonly used for tasks such as finding the most relevant results for a search query, grouping text strings based on their similarity, recommending items with similar text, identifying text strings that greatly differ from others, analyzing the differences between text strings, and labeling text strings based on their closest match.

From a practical standpoint, embeddings represent real-world objects and relationships in the form of vectors (lists of numbers). This same vector space measures the similarity between two entities.

## Use Cases: From Modern Search Engines to Self-Driving Cars

OpenAI’s text embedding measure the relatedness of text strings and can be used for a variety of purposes.

These are some use cases:

*   Natural language processing (NLP) tasks such as sentiment analysis, semantic similarity, and sentiment classification.
*   Generating text-embedded features for machine learning models, such as keyword matching, document classification, and topic modeling.
*   Generating language-independent representations of text, allowing for cross-language comparison of text strings.
*   Improving the accuracy of text-based search engines and natural language understanding systems.
*   Creating personalized recommendations by comparing a user’s text input with a wide range of text strings.

We can summarize the use cases as follows:

*   **Search:** where results are ranked by relevance to a query string
*   **Clustering:** where text strings are grouped by similarity
*   **Recommendations:** where items with related text strings are recommended
*   **Anomaly detection:** where outliers with little relatedness are identified
*   **Diversity measurement:** where similarity distributions are analyzed
*   **Classification:** where text strings are classified by their most similar label

Following are some practical approaches to using embeddings (not necessarily using the OpenAI platform).

### Tesla: How Embeddings Are Used in Self-Driving Cars

Working with unstructured data, such as raw text, pictures, and videos, can pose challenges. It’s often difficult to obtain original data due to privacy issues, and building models from scratch can require significant computational power, vast datasets, and ample time.

Embedding offer a solution by enabling the transfer of information from one context (like an image of a car) to another (such as a game). This process, known as transfer learning, allows us to train models without the need for extensive real-world data.

Companies like Tesla leverage this technique for their self-driving cars.

### Kalendar AI: The Power of Embedding in Sales Outreach

Kalendar AI is a sales outreach tool that uses embedding to match the appropriate sales pitch to the right customers, drawing from a dataset of 340 million profiles.

This automation is based on the similarity between embeddings of customer profiles and sales pitches, ranking the most suitable matches. According to OpenAI, this method has reduced unwanted targeting by 40–56% compared to their previous approach.

### Notion: Enhanced Search Capabilities

Notion, an online workspace tool, has enhanced its search capabilities by leveraging OpenAI’s embeddings. This advancement goes beyond the basic keyword-matching systems the tool previously employed.

With this new feature, Notion can more adeptly understand the structure, context, and significance of the content stored on its platform. This enables users to execute more accurate searches and retrieve documents more efficiently.

### DALL·E 2: Text-to-Image Conversion

DALL·E 2 is a system designed to convert text labels into images.

It operates using two models named Prior and Decoder. The Prior model processes text labels to generate [CLIP](https://openai.com/blog/clip/) image embeddings. Subsequently, the Decoder takes these CLIP image embeddings and crafts a learned image. This image is then upscaled from a resolution of 64x64 to 1024x1024.

## Understanding Text Embedding

Let’s start with this example:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 response = client.embeddings.create(
 5   model="text-embedding-ada-002",
 6   input="I am a programmer",
 7 )
 8 
 9 print(response)
10 EOF
```

As usual, we are importing `openai`, authenticating, and calling an endpoint. However, this time we are using “Ada”, one of the best models available on OpenAI for embedding. The OpenAI team used to recommend text-embedding-ada-002 for nearly all use cases, describing it as *better, cheaper, and simpler to use*. However, the company has recently released new models for the same purpose. Here is a list of the available models:

| Model | Rough pages per dollar | Example performance on MTEB eval |
| --- | --- | --- |
| text-embedding-3-small | 62,500 | 62.3% |
| text-embedding-3-large | 9,615 | 64.6% |
| text-embedding-ada-002 | 12,500 | 61.0% |

> ℹ️ MTEB (Massive Text Embedding Benchmark) is a benchmark for evaluating the quality of text embedding.

Returning to our example, the output should be a `CreateEmbeddingResponse` object:

```
 1 CreateEmbeddingResponse(
 2     data=[
 3         Embedding(
 4             embedding=[
 5                 -0.016873637, 
 6                 -0.019692589, 
 7                 ..etc
 8             ], 
 9             index=0, 
10             object='embedding'
11         )
12     ], 
13     model='text-embedding-ada-002', 
14     object='list', 
15     usage=Usage(
16         prompt_tokens=4, 
17         total_tokens=4
18     )
19 ) 
```

This object includes the following attributes:

*   **data**: A list of embeddings. Each embedding is a list of floating-point numbers.
*   **model**: The name of the model used to generate the embeddings.
*   **object**: The object type, which is a “list”.
*   **usage**: The usage statistics for the API call.
    *   **prompt_tokens**: The number of tokens used by the prompt.
    *   **total_tokens**: The total number of tokens generated by the API call.

We can access the embedding directly using `response.data[0].embedding`:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 response = client.embeddings.create(
 5   model="text-embedding-ada-002",
 6   input="I am a programmer",
 7 )
 8 
 9 print(response.data[0].embedding)
10 EOF
```

The Python program we wrote prints a list of floating-point numbers such as `0.010284645482897758` or `0.013211660087108612`. These floating points represent the embedding of the input text “I am a programmer” generated by the OpenAI text-embedding-ada-002 model.

The embedding is a high-dimensional representation of the input text that captures its meaning. This is sometimes referred to as a vector representation or simply an embedding vector.

An embedding is fundamentally a method of representing an object, like text, with an array of values. Each value signifies a distinct facet of the object’s meaning, reflecting the intensity of that facet for that particular object. For text, these facets might encompass topics, sentiments, or other semantic characteristics.

In simpler terms, the vector representation generated by the embedding endpoint translates data into a format comprehensible by machine learning models and algorithms. It’s a method to transform a specific input into a form readily usable by these models and algorithms.

> ℹ️ When using the embeddings model text-embedding-ada-002, it is important to note that the input (in our case, “I am a programmer”) must not exceed 8191 tokens in length. This limit could be different for other embeddings models. Given that 100 tokens roughly equate to 75 English words, the maximum input for the text-embedding-ada-002 model is approximately 6,143 words (8191 tokens x 0.75). With an average English page containing about 500 words, this translates to around 12.29 pages of text.

We are going to explore how to use embeddings in the following sections.

## Embeddings for Multiple Inputs

In the last example, we used the following input:

```
1 input="I am a programmer",
```

It is possible to use multiple inputs and this is how to do it:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "text-embedding-ada-002"
 5 inputs = [
 6     "I am a programmer", 
 7     "I am a writer"
 8     ]
 9 response = client.embeddings.create(
10   model=model,
11   input=inputs,
12 )
13 
14 for i, embedding in enumerate(response.data):
15     print(
16         f"Embedding for input {i}: "
17         f"{embedding.embedding[:5]}..(truncated)"
18     )
19 EOF
```

## Use case: Semantic Search

Forget about OpenAI for a moment and let’s get back to the world of search engines, which is the best way to understand what semantic search is - everybody uses search engines!

Search engines were created to help us find the information we need. However, the way we search has changed over time. In the past, we used to search for keywords and search engines were like an old-school index card system. They would match the keywords in the search query with the keywords in the index and return the results. It used to be a simple lexical search. You’d get a list of links that contain the keywords you searched for. Now, we search for concepts and ideas. We ask questions and expect answers. We want to find the information we need, not just a list of links. How the tables have turned!

Welcome to the world of semantic search.

Imagine going to a bookstore, and instead of looking for a book yourself, you just mention a vague idea about what you’re in the mood for. “A book about a young wizard in a magical school,” you’d say. And instantly, the bookstore owner, who seemingly has an uncanny ability to read minds - or at least, to understand you better than you understand yourself - nods knowingly and, with a smile, hands you a “Harry Potter” book. That is the magic of semantic search on the web.

With conventional keyword-based searches, search engines function somewhat like old-fashioned librarians. You provide them with a term, and they retrieve a list of documents where that term is present. It’s all very literal and often doesn’t quite hit the mark. But semantic search? It’s like a perceptive bookstore owner. It strives to understand you. It values context, synonyms, and even your individual history and preferences. It’s not solely about what you typed, but rather what you intended - because, indeed, humans are complex in that way.

How does this magic work? Mainly, by harnessing vector search. Words are transformed into high-dimensional vectors, positioning them in a space where ‘conceptual proximity’ matters more than exact wording. Add a dash of machine learning to this mix, and the system refines itself over time. It learns from countless queries, your search history, and context to become eerily adept at serving up what you actually want, not just what you say you want.

In the following section, we are going to understand how to implement this vector search using OpenAI’s text embeddings.

## Cosine Similarity: A Deeper Look

In the field of Natural Language Processing (NLP), cosine similarity is a commonly used metric to measure the similarity between documents, regardless of their size. From a mathematical perspective, it calculates the cosine of the angle between two vectors projected in a multi-dimensional space. It examines the angle between two vectors and compares them. The result is a number between -1 and 1\. If the vectors are identical, the result is 1\. If the vectors are completely different, the result is -1\. If the vectors are at a 90-degree angle, the result is 0.

> ℹ️ Imagine two hikers starting from the same point in a forest and walking outwards in different directions. If they both walk straight ahead without turning, they’re following very similar paths. In the context of cosine similarity, we’d say their paths (or vectors) are almost identical, with a cosine similarity close to 1\. Now, imagine one hiker decides to take a left turn, and the other turns right. Their paths are now diverging, just like two vectors pointing in different directions. If they walk in completely opposite directions, their paths (vectors) are entirely dissimilar, giving a cosine similarity close to -1\. So, the smaller the angle between their paths, the more similar their journeys are. Similarly, in NLP, the smaller the angle between two vectors (or the closer the cosine value is to 1), the more similar the two documents are.

![](resources/hikers.png)

The analogy of hikers in the forest

The formula for cosine similarity is:

$$
Similarity = (A.B) / (||A||.||B||)
$$

*   A and B are vectors.
*   “A.B” is a method of multiplying two sets of numbers together. This is done by multiplying each number in one set with the corresponding number in the other set, then summing all of those products.
*   ||A|| is the length of vector A. It’s calculated by taking the square root of the sum of the squares of each element in vector A.

Consider vector A = [2,3,5,2,6,7,9,2,3,4] and vector B = [3,6,3,1,0,9,2,3,4,5].

Here’s how we can calculate the cosine similarity between them using Python:

```
 1 cat > src/app.py << EOF
 2 import numpy as np
 3 from numpy.linalg import norm
 4 
 5 # define two vectors
 6 A = np.array([2,3,5,2,6,7,9,2,3,4])
 7 B = np.array([3,6,3,1,0,9,2,3,4,5])
 8 
 9 # print the vectors
10 print("Vector A: {}".format(A))
11 print("Vector B: {}".format(B))
12 
13 # calculate the cosine similarity
14 cosine = np.dot(A,B)/(norm(A)*norm(B))
15 
16 # print the cosine similarity
17 print(
18     "Cosine Similarity between A and B: "
19     f"{cosine}"
20 )
21 EOF
```

Run the code using `python src/app.py` and you should see the following output:

```
1 Vector A: [2 3 5 2 6 7 9 2 3 4]
2 Vector B: [3 6 3 1 0 9 2 3 4 5]
3 Cosine Similarity between A and B: 0.7539959431593041
```

Note that you should install “NumPy” using the following command:

```
1 workon openaigptforpythondevelopers
2 pip install numpy==1.26.3
```

> ℹ️ NumPy is a Python library that provides support for large, multi-dimensional arrays and matrices, coupled with a vast collection of high-level mathematical functions to operate on them.

We can also write the same program using Python Scipy - the scientific computing library for Python. This is what it looks like:

```
 1 import numpy as np
 2 from scipy import spatial
 3 
 4 # define two vectors
 5 A = np.array([2,3,5,2,6,7,9,2,3,4])
 6 B = np.array([3,6,3,1,0,9,2,3,4,5])
 7 
 8 # print the vectors
 9 print(f"Vector A: {A}")
10 print(f"Vector B: {B}")
11 
12 # calculate the cosine similarity
13 cosine = 1 - spatial.distance.cosine(
14     A, 
15     B
16 )
17 
18 # print the cosine similarity
19 print(f"Cosine Similarity between A and B: {cosine}")
```

> ℹ️ Scikit-learn is a popular free machine-learning library for Python.

The result is the same in all cases, proving that cosine similarity is a universal mathematical concept. To demonstrate this, let’s examine all approaches within a single code.

```
 1 import numpy as np
 2 from sklearn.metrics.pairwise import cosine_similarity
 3 
 4 # define two vectors
 5 A = np.array([2,3,5,2,6,7,9,2,3,4])
 6 B = np.array([3,6,3,1,0,9,2,3,4,5])
 7 
 8 # print the vectors
 9 print(f"Vector A: {A}")
10 print(f"Vector B: {B}")
11 
12 # calculate the cosine similarity
13 cosine = cosine_similarity(
14     [A],
15     [B]
16 )
17 
18 # print the cosine similarity
19 print(f"Cosine Similarity: {cosine[0][0]}")
```

> ℹ️ scikit-learn is a popular free machine-learning library for Python.

The result is the same in all cases. A proof that the cosine similarity is a universal mathematical concept. To demonstrate this, let’s see all approaches in a single code.

```
 1 cat > src/app.py << EOF
 2 import numpy as np
 3 from numpy.linalg import norm
 4 from scipy import spatial
 5 from sklearn.metrics.pairwise import cosine_similarity
 6 
 7 # define two vectors
 8 A = np.array([2,3,5,2,6,7,9,2,3,4])
 9 B = np.array([3,6,3,1,0,9,2,3,4,5])
10 
11 # calculate the cosine similarity using NumPy
12 cosine_np = np.dot(A,B)/(norm(A)*norm(B))
13 
14 # print the cosine similarity
15 print(f"Cosine Similarity between A and B: {cosine_np}")
16 
17 
18 # calculate the cosine similarity using scipy
19 cosine_sc = 1 - spatial.distance.cosine(A, B)
20 
21 # print the cosine similarity
22 print(f"Cosine Similarity between A and B: {cosine_sc}")
23 
24 # calculate the cosine similarity using sklearn
25 cosine_sk = cosine_similarity(
26     [A],
27     [B]
28 )
29 
30 # print the cosine similarity
31 print(f"Cosine Similarity between A and B: {cosine_sk[0][0]}")
32 EOF
```

The result is:

```
1 Cosine Similarity between A and B: 0.7539959431593041
2 Cosine Similarity between A and B: 0.7539959431593041
3 Cosine Similarity between A and B: 0.7539959431593041
```

The above example requires installing the following libraries:

```
1 workon openaigptforpythondevelopers
2 pip install scipy scikit-learn
```

## Semantic Search and OpenAI’s Text Embeddings

Although this is a basic example, we will cover more advanced examples as well. Our goal is to perform a semantic search using OpenAI’s text embeddings. We will start with a CSV file containing a list of words. We will then find the most similar word to a user-specified search term.

Let’s start by creating a file called “words.csv”. This CSV file will contain a single column named “text” and a list of random words. This is what the file looks like:

```
 1 cat > src/words.csv << EOF
 2 # content of words.csv
 3 text
 4 apple
 5 banana
 6 cherry
 7 dog
 8 cat
 9 house
10 car
11 tree
12 phone
13 computer
14 television
15 book
16 music
17 food
18 water
19 sky
20 air
21 sun
22 moon
23 star
24 ocean
25 desk
26 bed
27 sofa
28 lamp
29 carpet
30 window
31 door
32 floor
33 ceiling
34 wall
35 clock
36 watch
37 jewelry
38 ring
39 necklace
40 bracelet
41 earring
42 wallet
43 key
44 photo
45 EOF
```

Next, we can use Pandas (the Python Data Analysis Library) to read the file and create a Pandas dataframe. Pandas is an extremely powerful tool when it comes to data manipulation, including data in CSV files. This applies perfectly to our use case.

```
1 df = pd.read_csv('words.csv')
```

> ℹ️ DataFrame is the most commonly used pandas object. A DataFrame is a 2-dimensional data structure with labeled columns that can contain different types of data. It can be thought of as a spreadsheet or SQL table, or a dictionary of Series objects.

If you run `print(df)`, you will see a table with two columns: id and text. The id column is the index of each row, and the text column contains the words.

Before continuing, let’s install pandas using the following command:

```
1 workon openaigptforpythondevelopers
2 pip install pandas==2.2.0
```

This is the full code:

```
1 cat > src/app.py << EOF
2 import pandas as pd
3 df = pd.read_csv('words.csv')
4 print(df)
5 EOF
```

After running the code using `python src/app.py`, you should see a table like the one below:

```
 1           text
 2 0        apple
 3 1       banana
 4 2       cherry
 5 3          dog
 6 4          cat
 7 5        house
 8 6          car
 9 7         tree
10 8        phone
11 9     computer
12 10  television
13 11        book
14 12       music
15 13        food
16 14       water
17 15         sky
18 16         air
19 17         sun
20 18        moon
21 19        star
22 20       ocean
23 21        desk
24 22         bed
25 23        sofa
26 24        lamp
27 25      carpet
28 26      window
29 27        door
30 28       floor
31 29     ceiling
32 30        wall
33 31       clock
34 32       watch
35 33     jewelry
36 34        ring
37 35    necklace
38 36    bracelet
39 37     earring
40 38      wallet
41 39         key
42 40       photo
```

Next, we need to obtain the embedding for each word in the dataframe. We are going to start with this code snippet:

```
 1 from api import client
 2 import pandas as pd
 3 
 4 def get_embedding(text, model):
 5     text = text.replace("\n", " ")
 6     return client.embeddings.create(
 7         input = [text], 
 8         model=model
 9     ).data[0].embedding
10 
11 # create a dataframe from a csv file
12 df = pd.read_csv('words.csv')
13 print(df)
14 
15 # Define the input
16 input = "The black cat sat on the mat"
17 
18 # define the model
19 model = "text-embedding-ada-002"
20 
21 # get the embedding for the input using 
22 # the get_embedding() function
23 embedding = get_embedding(
24     input, 
25     model=model
26     )
27 
28 print(embedding)
```

We are also going to use the function `apply` that every dataframe object has. With the help of this function, we can apply a lambda function to an axis of a dataframe:

```
1 # get the embedding for each word in the dataframe
2 df['embedding'] = df['text'].apply(
3     lambda x: get_embedding(
4         x, 
5         model=model
6     )
7 )
```

> ℹ️ If you’re unfamiliar with the concept of [Lambda functions](https://docs.python.org/3/tutorial/controlflow.html#lambda-expressions), it’s a small anonymous function that can take any number of arguments, but can only have one expression.

The syntax is `lambda arguments : expression`. In our case, we’re using it to get the embedding for each word in the dataframe.

Now, we have a dataframe with two axes: `text` and `embeddings`. The latter contains the embedding for each word in the `text` axis.

Let’s save the dataframe to another CSV file:

```
1 df.to_csv('embeddings.csv')
```

This is what the code looks like at this step:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import pandas as pd
 4 
 5 def get_embedding(text, model):
 6     text = text.replace("\n", " ")
 7     return client.embeddings.create(
 8         input = [text], 
 9         model=model
10     ).data[0].embedding
11 
12 # create a dataframe from a csv file
13 df = pd.read_csv('words.csv')
14 
15 # Define the input text
16 input = "The black cat sat on the mat"
17 
18 # define the model
19 model = "text-embedding-ada-002"
20 
21 # create a dataframe column for the embeddings
22 df['embedding'] = df['text'].apply(
23     lambda x: get_embedding(
24         x, 
25         model=model
26     )
27 )
28 
29 # save the new dataframe to a csv file
30 df.to_csv('src/embeddings.csv')
31 EOF
```

This is a screenshot of the output file:

![](resources/embedding.png)

Embedding result

It contains three columns: id, text, and embeddings. The column ‘embeddings’ contains the embeddings for each word in the ‘text’ column, and it was created using:

```
1 df['embedding'] = df['text'].apply(
2     lambda x: get_embedding(
3         x, 
4         model='text-embedding-ada-002'
5     )
6 )
```

The next step involves using cosine similarity to find the word most similar to a user-specified search term. Here’s how we’ll do it:

We’ll start by reading the new file and converting the last column into a NumPy array, as this is necessary for calculating cosine similarity. Our embedding, when saved to a CSV file, are written as strings. However, to use these embedding for any mathematical computation, such as finding cosine similarity, we need them in a structured and efficient format - a NumPy array.

> ℹ️ Essentially, NumPy arrays are widely used in numerical calculations. A regular data structure like a list doesn’t provide much help with this kind of calculation. In addition to that, an array consumes less memory and is faster. This is due to the fact that an array is a collection of homogeneous data-types that are stored in contiguous memory locations, while a list in Python is a collection of heterogeneous data types stored in non-contiguous memory locations.

Returning to our code, let’s convert the last column into a NumPy array using:

```
1 df['embedding'] = df['embedding'].apply(
2     eval
3 ).apply(
4     np.array
5 )
```

At this step, this is what our code looks like:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import pandas as pd
 4 import numpy as np
 5 
 6 def get_embedding(text, model):
 7     text = text.replace("\n", " ")
 8     return client.embeddings.create(
 9         input = [text], 
10         model=model
11     ).data[0].embedding
12 
13 # words.csv is a csv file with a column named 'text' 
14 # containing words
15 df = pd.read_csv('words.csv') 
16 
17 # define the model
18 model = "text-embedding-ada-002"
19 
20 # get the embedding for each word in the dataframe
21 df['embedding'] = df['text'].apply(
22     lambda x: get_embedding(
23         x, model=model
24     )
25 )
26 
27 # save the dataframe to a csv file
28 df.to_csv('embeddings.csv')
29 
30 # read the csv file
31 df = pd.read_csv('embeddings.csv')
32 
33 # convert the embedding axis to a NumPy array
34 df['embedding'] = df['embedding'].apply(
35     eval
36 ).apply(
37     np.array
38 )
39 EOF
```

We are going to ask the user for input, read it, and perform a semantic search that compares the user input with the embeddings in the dataframe (the user input is the search term). This is done using the cosine similarity function.

These are the steps:

```
 1 # 0) create the python function "cosine_similarity"
 2 def cosine_similarity(a, b):
 3     numerator = np.dot(a, b)
 4     denominator = np.linalg.norm(a) * np.linalg.norm(b)
 5     return numerator / denominator
 6 
 7 # 1) get the search term from the user
 8 user_search = input('Enter a search term: ')
 9 
10 # 2) get the embedding for the search term
11 user_search_embedding = get_embedding(
12     user_search, 
13     model=model
14 )
15 
16 # 3) calculate the cosine similarity between 
17 # the search term and each word in the dataframe
18 df['similarity'] = df['embedding'].apply(
19     lambda x: cosine_similarity(
20         x, 
21         user_search_embedding
22     )
23 )
```

Let’s examine the three latest operations in the code above:

1.  We request user input and store it in a variable named `user_search`.
2.  The `get_embedding` function obtains the embedding for the user-specified search term `user_search`. The `model` parameter is set to `'text-embedding-ada-002'`, which indicates the OpenAI text embedding model to use.
3.  We create a new column in the dataframe named “similarity” and use the `apply` method with a lambda function to calculate the cosine similarity between the user’s search term’s embedding and each word’s embedding in the dataframe.

Here is the complete code:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import pandas as pd
 4 import numpy as np
 5 
 6 def get_embedding(text, model):
 7     text = text.replace("\n", " ")
 8     return client.embeddings.create(
 9         input = [text], 
10         model=model
11     ).data[0].embedding
12 
13 def cosine_similarity(a, b):
14     numerator = np.dot(a, b)
15     denominator = np.linalg.norm(a) * np.linalg.norm(b)
16     return numerator / denominator    
17 
18 # words.csv is a csv file with a column named 'text' 
19 # containing words
20 df = pd.read_csv('words.csv') 
21 
22 # define the model
23 model = "text-embedding-ada-002"
24 
25 # get the embedding for each word in the dataframe
26 df['embedding'] = df['text'].apply(
27     lambda x: get_embedding(
28         x, 
29         model=model
30     )
31 )
32 
33 # save the dataframe to a csv file
34 df.to_csv('embeddings.csv')
35 
36 # read the csv file
37 df = pd.read_csv('embeddings.csv')
38 
39 # convert the embedding axis to a NumPy array
40 df['embedding'] = df['embedding'].apply(
41     eval
42 ).apply(
43     np.array
44 )
45 
46 # get the search term from the user
47 user_search = input('Enter a search term: ')
48 
49 # get the embedding for the search term
50 search_term_embedding = get_embedding(
51     user_search, 
52     model=model
53 )
54 
55 # calculate the cosine similarity between 
56 # the search term and each word in the dataframe
57 df['similarity'] = df['embedding'].apply(
58     lambda x: cosine_similarity(
59         x, 
60         search_term_embedding
61     )
62 )
63 
64 # print the dataframe
65 print(df)
66 EOF
```

After running the code, you can test it by entering a search term. For example, if you enter “office”, you should see a table like this:

```
 1                 text        embedding                                            sim\
 2 ilarity
 3 0            0       apple  [0.00777884665876627, -0.023069249466061592, -...    0.8\
 4 30240
 5 1            1      banana  [-0.013926557265222073, -0.03288617357611656, ...    0.8\
 6 05654
 7 2            2      cherry  [0.006517840549349785, -0.019012855365872383, ...    0.7\
 8 92175
 9 3            3         dog  [-0.00337603478692472, -0.017694612964987755, ...    0.8\
10 28722
11 4            4         cat  [-0.007100660353899002, -0.017430506646633148,...    0.8\
12 02095
13 5            5       house  [-0.007176146376878023, 0.007186704780906439, ...    0.8\
14 74353
15 6            6         car  [-0.007485327776521444, -0.021592551842331886,...    0.8\
16 21579
17 7            7        tree  [-0.00465209037065506, -0.013106998056173325, ...    0.8\
18 25751
19 8            8       phone  [-0.0014444905100390315, -0.02283545397222042,...    0.8\
20 53143
21 9            9    computer  [-0.003079379675909877, -0.014275545254349709,...    0.8\
22 61701
23 10          10  television  [-0.004756690934300423, -0.019938383251428604,...    0.7\
24 99461
25 11          11        book  [-0.006820248905569315, -0.01918574422597885, ...    0.8\
26 38061
27 12          12       music  [-0.0018608466489240527, -0.023303421214222908...    0.8\
28 20512
29 13          13        food  [0.022322265431284904, -0.027532152831554413, ...    0.8\
30 31643
31 14          14       water  [0.019045095890760422, -0.012522426433861256, ...    0.8\
32 16802
33 15          15         sky  [0.0049745566211640835, -0.0014098514802753925...    0.8\
34 18561
35 16          16         air  [0.008967065252363682, -0.023472610861063004, ...    0.8\
36 01313
37 17          17         sun  [0.02472955547273159, -0.0024875381495803595, ...    0.8\
38 16008
39 18          18        moon  [0.01746830902993679, -0.00917647872120142, 0....    0.8\
40 01884
41 19          19        star  [0.011601175181567669, -0.009590022265911102, ...    0.8\
42 12202
43 20          20       ocean  [0.0055267661809921265, 3.4062537451973185e-05...    0.7\
44 98045
45 21          21        desk  [0.012808148749172688, -0.020803043618798256, ...    0.8\
46 90042
47 22          22         bed  [0.005880965385586023, 0.00404005404561758, 0....    0.8\
48 23849
49 23          23        sofa  [0.011828833259642124, -0.011590897105634212, ...    0.8\
50 14421
51 24          24        lamp  [0.006781177595257759, -0.008739246986806393, ...    0.8\
52 33910
53 25          25      carpet  [0.00932883471250534, -0.013073415495455265, -...    0.8\
54 02651
55 26          26      window  [0.007422781083732843, -0.016799665987491608, ...    0.8\
56 29904
57 27          27        door  [-0.004837467800825834, -0.02687481977045536, ...    0.8\
58 33266
59 28          28       floor  [0.018671365454792976, -0.021179255098104477, ...    0.8\
60 61466
61 29          29     ceiling  [-0.017032397910952568, -0.009726257994771004,...    0.8\
62 13452
63 30          30        wall  [0.0011230265954509377, 0.014665304683148861, ...    0.8\
64 29238
65 31          31       clock  [-0.01110783126205206, -0.013732057064771652, ...    0.8\
66 15311
67 32          32       watch  [-0.002464910503476858, -0.010481107048690319,...    0.8\
68 18359
69 33          33     jewelry  [-0.016047729179263115, 0.01034056767821312, -...    0.7\
70 83392
71 34          34        ring  [-0.02057298645377159, -0.02570943906903267, 0...    0.8\
72 19219
73 35          35    necklace  [-0.024897022172808647, 0.0024072236847132444,...    0.7\
74 77741
75 36          36    bracelet  [-0.03433946892619133, 0.005081846844404936, -...    0.7\
76 79702
77 37          37     earring  [-0.025952277705073357, -0.009174846112728119,...    0.7\
78 76344
79 38          38      wallet  [0.015422397293150425, -0.020142966881394386, ...    0.8\
80 25861
81 39          39         key  [0.0036358926445245743, -0.02881169319152832, ...    0.8\
82 15508
83 40          40       photo  [0.004301978275179863, -0.031353630125522614, ...    0.8\
84 33180
```

By using the “similarity” axis, we can see which words are semantically similar to “office”. The higher the float value, the more similar the word from the “text” column is.

Words like “necklace”, “bracelet”, and “earring” have a score of 0.77, however, a word like “desk” has a score of 0.89.

To make the results more readable, we can sort the dataframe by the similarity axis:

```
1 # sort the dataframe by the similarity axis
2 df = df.sort_values(
3     by='similarity', 
4     ascending=False
5 )
```

We can also get the top 10 similarities using:

```
1 df.head(10)
```

Let’s take a look at the final code:

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import pandas as pd
 4 import numpy as np
 5 
 6 def get_embedding(text, model):
 7     text = text.replace("\n", " ")
 8     return client.embeddings.create(
 9         input = [text], 
10         model=model
11     ).data[0].embedding
12 
13 def cosine_similarity(a, b):
14     numerator = np.dot(a, b)
15     denominator = np.linalg.norm(a) * np.linalg.norm(b)
16     return numerator / denominator
17 
18 # words.csv is a csv file with a column named 'text' 
19 # containing words
20 df = pd.read_csv('words.csv')
21 
22 # define the model
23 model = "text-embedding-ada-002"
24 
25 # get the embedding for each word in the dataframe
26 df['embedding'] = df['text'].apply(
27     lambda x: get_embedding(
28         x, model=model
29     )
30 )
31 
32 # save the dataframe to a csv file
33 df.to_csv('embeddings.csv')
34 
35 # read the csv file
36 df = pd.read_csv('embeddings.csv')
37 
38 # convert the embedding axis to a NumPy array
39 df['embedding'] = df['embedding'].apply(
40     eval
41 ).apply(
42     np.array
43 )
44 
45 # get the search term from the user
46 user_search = input('Enter a search term: ')
47 
48 # get the embedding for the search term
49 search_term_embedding = get_embedding(
50     user_search, 
51     model=model
52 )
53 
54 # calculate the cosine similarity between 
55 # the search term and each word in the dataframe
56 df['similarity'] = df['embedding'].apply(
57     lambda x: cosine_similarity(
58         x, 
59         search_term_embedding
60     )
61 )
62 
63 # sort the dataframe by the similarity axis
64 df = df.sort_values(
65     by='similarity', 
66     ascending=False
67 )
68 
69 # print the top 10 similarities
70 print(df.head(10))
71 EOF
```

These are the top words:

```
 1 21          21      desk  [0.012808148749172688, -0.020803043618798256, ...    0.890\
 2 042
 3 5            5     house  [-0.007176146376878023, 0.007186704780906439, ...    0.874\
 4 353
 5 9            9  computer  [-0.003079379675909877, -0.014275545254349709,...    0.861\
 6 701
 7 28          28     floor  [0.018671365454792976, -0.021179255098104477, ...    0.861\
 8 466
 9 8            8     phone  [-0.0014444905100390315, -0.02283545397222042,...    0.853\
10 143
11 11          11      book  [-0.006829570047557354, -0.019116051495075226,...    0.838\
12 060
13 24          24      lamp  [0.006781177595257759, -0.008739246986806393, ...    0.833\
14 910
15 27          27      door  [-0.004837467800825834, -0.02687481977045536, ...    0.833\
16 266
17 40          40     photo  [0.004301978275179863, -0.031353630125522614, ...    0.833\
18 180
19 13          13      food  [0.022320540621876717, -0.026822732761502266, ...    0.831\
20 016
```

You can try the code and enter other words (“dog”, “hat”, “fashion”, “phone”, “video game”, etc.) to see the results.

## Behind the Scenes: How Embeddings Work

The concept of embeddings is not new. It has been around for a long time. However, it has gained popularity in recent years due to the rise of deep learning and the success of word embeddings like Word2Vec, GloVe, and FastText.

The ability of embeddings to understand that “Apple” is nearer to “Banana” compared to “Dog” is a result of how embeddings capture semantic relationships between words based on their usage and context in large datasets. This process can be broken down into a few key components:

*   Training on context: Embeddings are generated by training models on massive text corpora. These models, such as [Word2Vec](https://en.wikipedia.org/wiki/Word2vec), [GloVe](https://en.wikipedia.org/wiki/GloVe), or [BERT](https://en.wikipedia.org/wiki/BERT_(language_model)), learn by observing how words are used in sentences. For instance, “Apple” and “Banana” might frequently appear in similar contexts related to fruit, food, eating habits, or nutrition, whereas “Dog” appears in contexts related to animals, pets, or outdoor activities.
*   Capturing semantic relationships: Through training, the model learns to associate words with their contexts. This means that words appearing in similar contexts are positioned closer together in the embedding space. The model doesn’t understand the meaning of “Apple” or “Banana” in the human sense but recognizes that these words share similar usage patterns, distinguishing them from “Dog,” which has different associations.
*   High-dimensional vector space: In the high-dimensional vector space, each word is represented as a vector (a point in space). The distance between these points is a measure of semantic similarity. Techniques like cosine similarity are used to measure how close or far apart these vectors are. “Apple” and “Banana” will have vectors that are closer together, while “Dog” will be positioned further from these two.

Learning from co-occurrences: The underlying principle is that words with similar meanings will co-occur in similar contexts more frequently than words with unrelated meanings. This principle, often encapsulated in the saying “[You shall know a word by the company it keeps](https://en.wikipedia.org/wiki/John_Rupert_Firth),” allows the embedding model to infer that “Apple” and “Banana” are related (both being fruits) and both are quite distinct from “Dog.”

# Advanced Embedding Examples

## Predicting Your Preferred Coffee

Our goal in this part is to recommend the best coffee blend for a user based on their input. For instance, if the user enters “*Ethiopia Dumerso*”, the program will find that “*Ethiopia Dumerso*”, “*Ethiopia Guji Natural Dasaya*”, and “*Organic Dulce de Guatemala*” are the blends closest to their choice. Consequently, the output of the application we will develop will contain these three blends.

We will need a dataset that can be downloaded from Kaggle. Visit Kaggle and download the dataset named [simplified_coffee.csv](https://www.kaggle.com/datasets/schmoyote/coffee-reviews-dataset?select=simplified_coffee.csv). (You will need to create an account.) Alternatively, you can find the same dataset in the [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files/) GitHub repository.

Download the dataset and save it in the “src/data” folder.

Example:

```
 1 # Create the directory
 2 mkdir -p src/data
 3 
 4 # Download the dataset
 5 wget https://raw.githubusercontent.com/\
 6 eon01/Openai_GPT_for_Python_Developers_Files/\
 7 main/datasets/coffee_reviews_dataset/\
 8 simplified_coffee.csv.gz \
 9 -O src/data/simplified_coffee.csv.gz
10 
11 # Extract the .gz file
12 gunzip -k src/data/simplified_coffee.csv.gz
13 
14 # Delete the archive
15 rm src/data/simplified_coffee.csv.gz
```

The dataset contains 1267 rows (blends) and 9 features:

*   name (coffee name)
*   roaster (roaster name)
*   roast (roast type)
*   loc_country (country of the roaster)
*   origin (origin of the beans)
*   100g_USD (price per 100g in USD)
*   rating (rating out of 100)
*   review_date (date of review)
*   review (review text)

Our interest in this dataset lies in the reviews made by users. These reviews were scraped by the dataset owner(s) from [www.coffeereview.com](http://www.coffeereview.com/).

When a user enters the name of a coffee, we will use the OpenAI embeddings API endpoint to get the embedding for the review text of that coffee. We will then calculate the cosine similarity between the input coffee review and all other reviews in the dataset. The reviews with the highest cosine similarity scores will be the most similar to the input coffee’s review. We will then display the names of the most similar coffees to the user.

For example, if we have these reviews of coffee blends (A, B, C, D, E), a user who enters the name of coffee blend A should get E as a recommendation because it has the highest similarity.

```
 1 Review of a coffee blend A: "Delicate, sweetly spice-toned. The finish consolidates \
 2 to notes of date and hazelnut with undertones of cedar."
 3 
 4 Bold, richly aromatic with a hint of citrus. Dark chocolate, toasted walnut, orange \
 5 blossom, cedar, and brown sugar in aroma and cup. Brightly sweet with a vibrant acid\
 6 ity; full, velvety mouthfeel. The finish centers on dark chocolate and walnut with a\
 7  cedar undertone.
 8 
 9 Review of coffee blend C:
10 Lively, tangy with a fruity essence. Raspberry, macadamia, gardenia, bamboo, molasse\
11 s in aroma and cup. Sweet-tart structure with a brisk acidity; light, silky mouthfee\
12 l. The finish is a delightful blend of raspberry and macadamia, complemented by a ba\
13 mboo note.
14 
15 Review of coffee blend D:
16 Robust, earthy with a hint of smokiness. Black currant, hazelnut, hibiscus, oak, tre\
17 acle in aroma and cup. Deeply sweet with a low acidity; smooth, thick mouthfeel. The\
18  finish combines black currant and hazelnut with an oak backdrop.
19 
20 Review of coffee blend E:
21 Subtle, delicately spiced with a sweet tone. Date, almond, orchid, cedar, maple syru\
22 p in aroma and cup. Sweet-toned structure with gentle, rounded acidity; silky, satin\
23 y mouthfeel. The finish is a smooth interplay of date and almond with a cedar underc\
24 urrent.
```

Let’s start step by step.

Activate your virtual development environment and install NLTK:

```
1 workon openaigptforpythondevelopers
2 pip install nltk==3.8.1
```

> ℹ️ The Natural Language Toolkit, commonly known as NLTK, is a suite of libraries and programs for symbolic and statistical natural language processing. It is specifically designed for English and is implemented in the Python programming language.

Let’s start coding. We will slightly modify the code we used in the previous example.

Here is our new “app.py” file:

```
 1 cat << EOF > src/api.py
 2 import os
 3 from openai import OpenAI
 4 
 5 with open("src/.env") as env:
 6     for line in env:
 7         key, value = line.strip().split("=")
 8         os.environ[key] = value
 9 
10 client = OpenAI(
11 api_key=os.environ['API_KEY'], 
12 organization=os.environ['ORG_ID']
13 )
14 
15 def get_embedding(text, model):
16     text = text.replace("\n", " ")
17     return client.embeddings.create(
18         input = [text], 
19         model=model
20     ).data[0].embedding
21 EOF
```

Let’s also create a new file called “utils.py” that will contain utility functions such as the `cosine_similarity` function that we used in the previous example, as well as other functions that we are going to use in this chapter.

```
 1 cat << EOF > src/utils.py
 2 import pandas as pd
 3 import numpy as np
 4 import nltk
 5 
 6 def cosine_similarity(a, b):
 7     numerator = np.dot(a, b)
 8     denominator = np.linalg.norm(a) * np.linalg.norm(b)
 9     return numerator / denominator
10 
11 def download_nltk_data():
12     # Check and download the 'punkt' tokenizer models
13     try:
14         nltk.data.find('tokenizers/punkt')
15     except LookupError:
16         nltk.download('punkt')
17 
18     # Check and download the 'stopwords' corpus
19     try:
20         nltk.data.find('corpora/stopwords')
21     except LookupError:
22         nltk.download('stopwords')
23 
24 def preprocess_text(text):
25     from nltk.corpus import stopwords
26     from nltk.stem import PorterStemmer
27     from nltk.tokenize import word_tokenize    
28     # Tokenize text
29     tokens = word_tokenize(text)
30 
31     # Convert to lower case
32     tokens = [
33         word.lower() for word in tokens
34     ]
35 
36     # Remove punctuation
37     words = [
38         word for word in tokens if word.isalpha()
39     ]
40 
41     # Filter out stop words
42     stop_words = set(
43         stopwords.words('english')
44     )
45     words = [
46         word for word in words if word not in stop_words
47     ]
48 
49     # Stemming
50     stemmer = PorterStemmer()
51     stemmed_words = [
52         stemmer.stem(word) for word in words
53     ]
54 
55     return ' '.join(stemmed_words)
56 EOF
```

The `download_nltk_data` function is designed to ensure that the necessary datasets and models required by the NLTK (Natural Language Toolkit) library are available for use in your Python environment. Here’s a breakdown of the datasets and models that we are downloading:

*   ‘tokenizers/punkt’: This is for the Punkt tokenizer model, which is used to divide a text into a list of sentences using an unsupervised algorithm.
*   ‘corpora/stopwords’: This is a dataset of ‘stopwords’, which are words like ‘is’, ‘in’, ‘at’, ‘which’, etc., that are usually removed in the preprocessing step in NLP tasks.

The `preprocess_text` function is designed to preprocess text by tokenizing, converting to lowercase, removing punctuation, removing stopwords, and stemming. Here’s a breakdown of what each step does:

*   Tokenization: This is the process of splitting text into a list of words or sentences. In our case, we are using the word tokenizer to split the text into a list of words.
*   Converting to lowercase: This process converts all the words in the text to lowercase. This is done to reduce the vocabulary size, as words like ‘The’ and ‘the’ are treated as different words by the tokenizer.
*   Removing punctuation: This process removes punctuation from the text. Punctuation is not useful for our task, so we remove it.
*   Removing stopwords: Stopwords are words like ‘is’, ‘in’, ‘at’, ‘which’, etc., that are usually removed in the preprocessing step in NLP tasks. We remove them because they are not useful for our task.
*   Stemming: This process converts words to their root form. For example, ‘running’ is converted to ‘run’. This is done to reduce the vocabulary size, as words like ‘running’ and ‘run’ are treated as different words by the tokenizer.

—

Before proceeding, we will open a parenthesis to explain stemming and an alternative to it, lemmatization. Both stemming and lemmatization are techniques used to reduce words to their base or root form, but they approach this task differently:

Stemming simplifies words by cutting off the ends in a somewhat blunt manner, without considering the context or meaning of the word. It’s a quick and dirty way to get to the root form, but it can sometimes be inaccurate because it merely removes suffixes based on common patterns.

Lemmatization, on the other hand, is a more sophisticated process that considers the word’s meaning and its grammatical role in a sentence. It uses a dictionary or a morphological analysis of words to accurately reduce them to their base or dictionary form (lemma).

If you run the following code, you will see the difference between stemming and lemmatization:

```
 1 import nltk
 2 from nltk.stem import PorterStemmer
 3 from nltk.stem import WordNetLemmatizer
 4 
 5 # Download necessary NLTK data
 6 nltk.download('wordnet')
 7 nltk.download('omw-1.4')
 8 
 9 # Initialize stemmer and lemmatizer
10 stemmer = PorterStemmer()
11 lemmatizer = WordNetLemmatizer()
12 
13 # List of words to process
14 words = [
15     'running', 
16     'runner', 
17     'jumps', 
18     'easily', 
19     'better'
20 ]
21 
22 # Stemming process
23 stemmed_words = [
24     stemmer.stem(word) for word in words
25 ]
26 
27 # Lemmatization process with POS specification
28 # (POS: Part of Speech)
29 lemmatized_words = []
30 for word in words:
31     # Default to noun
32     pos_tag = 'n'
33     if word in ['better']:
34         # Treat this example as an adjective
35         pos_tag = 'a' 
36     elif word in ['running', 'jumps']: 
37         # Treat these examples as verbs
38         pos_tag = 'v'
39     elif word in ['easily']:
40         # Treat this example as an adverb
41         pos_tag = 'r'
42     else:
43         # Treat all other examples as nouns
44         pos_tag = 'n'
45     lemmatized_word = lemmatizer.lemmatize(
46         word, 
47         pos=pos_tag
48     )
49     lemmatized_words.append(lemmatized_word)
50 
51 # Print results
52 print("Original: ", words)
53 print("Stemmed: ", stemmed_words)
54 print("Lemmatized: ", lemmatized_words)
```

The output will be:

```
1 Original: ['running', 'runner', 'jumps', 'easily', 'better']
2 Stemmed: ['run', 'runner', 'jump', 'easili', 'better']
3 Lemmatized: ['run', 'runner', 'jump', 'easily', 'good']
```

Based on the output, we can see that stemming simplifies “running” to “run” because it identifies and removes the “-ing” suffix according to its rule set. Stemming follows predefined rules without understanding the context or the full morphological analysis of words.

Lemmatization, on the other hand, aims to correctly identify the base form of words (“lemma”) by considering their meaning and part of speech (`pos`) within the context. So, “running” would be lemmatized to “run” when identified as a verb, thanks to the lemmatizer’s understanding of word forms and their grammatical roles. The same applies to “better” which would be lemmatized to “good” when identified as an adjective while stemming would keep it as “better”.

> ℹ️ Stemming is faster and simpler but less accurate than lemmatization. Lemmatization is more accurate but slower and more complex than stemming.

—

Let’s move on to the next step.

We are going to import the functions we created in our main file “app.py”:

```
1 from api import get_embedding
2 from utils import (
3     cosine_similarity, 
4     download_nltk_data, 
5     preprocess_text
6 )
```

Then we will read the user input:

```
1 # Read user input
2 input_coffee_name = input("Enter a coffee name: ")
```

Next, we’ll load the CSV file into a Pandas DataFrame. Note that we’re only reading the first 50 rows here. You can modify this code and remove `nrows` to load the entire CSV dataset.

```
 1 dataset_file_path = os.path.join(
 2     os.path.dirname(__file__),
 3     'data', 
 4     'simplified_coffee.csv'
 5 )
 6 # Load the CSV file into a Pandas DataFrame 
 7 # (only the first 50 rows for this example)
 8 df = pd.read_csv(
 9     dataset_file_path, 
10     nrows=50
11 )
```

Then we’ll preprocess all the preview texts:

```
1 # Preprocess the review text
2 df['preprocessed_review'] = df['review'].apply(
3     preprocess_text
4 )
```

Now, we need to obtain the embeddings for each review. We will use the `get_embedding` function that we imported from `api` and apply it to each review in the DataFrame:

```
 1 # The model to use
 2 model = "text-embedding-ada-002"
 3 # Get the embeddings for each review
 4 review_embeddings = []
 5 for review in df['preprocessed_review']:
 6     review_embeddings.append(
 7         get_embedding(
 8             review, 
 9             model=model
10         )
11     )
```

Then we need to get the index of the input coffee name. If the coffee name isn’t in our database, we’ll exit the program:

```
1 # Get the index of the input coffee name
2 try:
3     input_coffee_index = \
4     df[df['name'] == \
5     input_coffee_name].index[0]
6 except:
7     print("Please enter a valid coffee name.")
8     exit()
```

Here’s a detailed explanation:

`input_coffee_index = df[df['name'] == input_coffee_name].index[0]` uses Pandas’ `df[df['name'] == input_coffee_name]` to get the row of the DataFrame that contains the input coffee name.

For example, **`df[df['my_column'] == my_value]`** selects rows from the DataFrame **`df`** where the value in the **`my_column`** column equals **`my_value`**.

This code returns a new DataFrame that only contains the rows meeting this condition. The resulting DataFrame has the same columns as the original DataFrame **`df`**, but only the rows that meet the condition.

For instance, if **`df`** is a DataFrame of coffee reviews (which is our case), and **`my_column`** is the “name” column, then **`df[df['name'] == 'Ethiopia Yirgacheffe']`** would return a new DataFrame containing only the reviews for the “*Ethiopia Yirgacheffe*” coffee.

Next, we use `index[0]` to get the index of that row. `index[0]` retrieves the first index of the resulting filtered DataFrame returned by **`df[df['name'] == input_coffee_name]`**.

In other words, here is a breakdown of what each part of the code does:

1.  **`df['name'] == input_coffee_name`** creates a boolean mask that is **`True`** for rows where the “name” column equals **`input_coffee_name`** and **`False`** for all other rows.
2.  **`df[df['name'] == input_coffee_name]`** uses this boolean mask to filter the DataFrame and returns a new DataFrame containing only the rows where the “name” column equals **`input_coffee_name`**.
3.  **`df[df['name'] == input_coffee_name].index`** returns the index labels of the resulting filtered DataFrame.
4.  **`index[0]`** retrieves the first index label from the resulting index labels. Since the filtered DataFrame only contains one row, this is the index label for that row.

Let’s move to the next block of code which calculates the cosine similarity between the input coffee’s review and all other reviews:

```
 1 # Calculate the cosine similarity between 
 2 # the input coffee's review and all other reviews
 3 similarities = []
 4 input_review_embedding = \
 5 review_embeddings[input_coffee_index]
 6 
 7 for review_embedding in review_embeddings:
 8     similarity = cosine_similarity(
 9         input_review_embedding, 
10         review_embedding
11     )
12     similarities.append(similarity)
```

`cosine_similarity(input_review_embedding, review_embedding)` uses our `cosine_similarity()` function from the `openai.embeddings_utils` module to calculate the cosine similarity between the input coffee’s review and the current review. (We have used this function in a previous example.)

Next, let’s obtain the indices of the most similar reviews, excluding the input coffee’s review itself.

```
1 # Get the indices of the most similar reviews 
2 # (excluding the input coffee's review itself)
3 most_similar_indices = \
4 np.argsort(similarities)[-6:-1]
```

If you have used NumPy before, you’re likely familiar with argsort, so you can skip the following explanation. If it’s your first time, here’s a quick explanation:

`np.argsort(similarities)[-6:-1]` uses NumPy’s `argsort()` function to get the indices of the top 5 most similar reviews to the input coffee’s review. In other words, `argsort()` returns the indices that would sort the similarities array in ascending order.

Consider this example: `similarities = [0.8, 0.5, 0.9, 0.6, 0.7, 0.4, 0.3, 0.2, 0.1, 0.0]`. Here’s how **`np.argsort(similarities)[-6:-1]`** would work:

1.  **`np.argsort(similarities)`** would return the sorted indices: **`[9, 8, 7, 6, 5, 4, 1, 3, 0, 2]`**. The array is sorted based on the values of **`similarities`**: **`similarities[0] = 0.8`**, **`similarities[1] = 0.5`**, **`similarities[2] = 0.9`**, etc.
2.  **`np.argsort(similarities)[-6:-1]`** would return the 6th to the 2nd indices from the end of the sorted array: **`[5, 4, 1, 3, 0]`**.

When **`np.argsort(similarities)`** is called, it returns an array of indices that would sort the **`similarities`** array in ascending order. In other words, the first index in the sorted array corresponds to the element in **`similarities`** with the smallest value, while the last index corresponds to the element with the largest value.

Consider the example **`[0.8, 0.5, 0.9, 0.6, 0.7, 0.4, 0.3, 0.2, 0.1, 0.0]`**. The index of the smallest value (**`0.0`**) is **`9`**, the index of the second-smallest value (**`0.1`**) is **`8`**, and so on. The resulting sorted array of indices is **`[9, 8, 7, 6, 5, 4, 1, 3, 0, 2]`**.

This sorted array of indices is then used to get the indices of the top 5 most similar reviews by slicing the array to get the 5th to 1st elements from the end of the array: **`[5, 4, 1, 3, 0]`**. These indices correspond to the most similar reviews in descending order of similarity.

You may ask, why aren’t we using `[-5:]`?

If we used `np.argsort(similarities)[-5:]` instead of `np.argsort(similarities)[-6:-1]`, we would get the five most similar reviews, including the input coffee’s review itself. We exclude the input coffee’s review from the most similar ones because it’s not helpful to recommend the same coffee that the user has already tried. By using `[-6:-1]`, we’re excluding the first element from the slice, which corresponds to the input coffee’s review.

You might wonder why the review itself is in the similarity array.

The review was added to the `review_embeddings` array when we created embeddings for each review using the `get_embedding()` function.

Next, we need to get the names of the most similar coffees:

```
1 # Get the names of the most similar coffees
2 similar_coffee_names = df.iloc[most_similar_indices]\
3 ['name']\
4 .tolist()
```

`df.iloc[most_similar_indices]['name'].tolist()` uses Pandas’ `iloc[]` function to get the names of the most similar coffees. `iloc[]` retrieves the rows of the DataFrame that correspond to the most similar reviews. For example, if the most similar indices are `[3, 4, 0, 2]`, `df.iloc[most_similar_indices]` returns the rows of the DataFrame that correspond to the 4th, 5th, 1st, and 3rd most similar reviews.

Then, we use `['name']` to get the `name` column of those rows. Finally, we use `tolist()` to convert the column to a list. This gives us a list of the names of the most similar coffees.

Lastly, we need to print the results:

```
1 # Print the results
2 print(
3     "The most similar coffees to "
4     f"{input_coffee_name} are:"
5 )
6 for coffee_name in similar_coffee_names:
7     print(coffee_name)
```

This is the final code:

```
 1 cat << EOF > src/app.py
 2 import os
 3 import pandas as pd
 4 import numpy as np
 5 from api import get_embedding
 6 from utils import (
 7     cosine_similarity, 
 8     download_nltk_data, 
 9     preprocess_text
10 )
11 
12 # Download necessary NLTK data
13 download_nltk_data()
14 
15 dataset_file_path = os.path.join(
16     os.path.dirname(__file__),
17     'data', 
18     'simplified_coffee.csv'
19 )
20 
21 # Read user input
22 input_coffee_name = input("Enter a coffee name: ")
23 
24 # Load the CSV file into a Pandas DataFrame
25 # (only the first 50 rows for this example)
26 df = pd.read_csv(
27     dataset_file_path,
28     nrows=50
29 )
30 
31 # Preprocess the review text
32 df['preprocessed_review'] = df['review'].apply(
33     preprocess_text
34 )
35 
36 # The model to use
37 model = "text-embedding-ada-002"
38 # Get the embeddings for each review
39 review_embeddings = []
40 for review in df['preprocessed_review']:
41     review_embeddings.append(
42         get_embedding(
43             review, 
44             model=model
45         )
46     )
47 
48 # Get the index of the input coffee name
49 try:
50     input_coffee_index = \
51     df[df['name'] == \
52     input_coffee_name].index[0]
53 except:
54     print("Please enter a valid coffee name.")
55     exit()
56 
57 # Calculate the cosine similarity between
58 # the input coffee's review and all other reviews
59 similarities = []
60 input_review_embedding = \
61 review_embeddings[input_coffee_index]
62 
63 for review_embedding in review_embeddings:
64     similarity = cosine_similarity(
65         input_review_embedding, 
66         review_embedding
67     )
68     similarities.append(similarity)
69 
70 # Get the indices of the most similar reviews
71 # (excluding the input coffee's review itself)
72 most_similar_indices = \
73 np.argsort(similarities)[-6:-1]
74 
75 # Get the names of the most similar coffees
76 similar_coffee_names = df.iloc[most_similar_indices]\
77 ['name']\
78 .tolist()
79 
80 # Print the results
81 print(
82     "The most similar coffees to"
83     f"{input_coffee_name} are:"
84 )
85 for coffee_name in similar_coffee_names:
86     print(coffee_name)
87 EOF
```

Execute the application (`python src/app.py`) and provide an input from the database. This is an example of a successful execution:

```
1 Enter a coffee name: Organic Ethiopia Kirite
2 
3 The most similar coffees to Organic Ethiopia Kirite are:
4 
5 El Peñon Nicaragua
6 Colombia David Gomez 100% Caturra
7 Panama Auromar Estate Geisha Peaberry
8 Ethiopia Yirgacheffe Natural G1
9 Ethiopia Shakiso Mormora
```

## Creating a “Fuzzier” Search

A potential issue with the previous code is that the user must enter the exact name of a coffee present in the dataset, such as “*Estate Medium Roast*”, “*Gedeb Ethiopia*”, etc. This is unlikely to occur in real life. The user may miss a character or a word, mistype the name, or use a different case, which will terminate the search with a message `Please enter a valid coffee name.`

One solution is to perform a more flexible lookup. For instance, we can search for a name that contains the input coffee name while ignoring the case.

Here’s how to search for a coffee name in the dataframe that resembles the input coffee name:

```
 1 # get the index of the input coffee name
 2 try:   
 3     # search for a coffee name in the dataframe 
 4     # that looks like the input coffee name 
 5     input_coffee_index = df[
 6         df['name'].str.contains(
 7             input_coffee_name, 
 8             case=False
 9         )
10     ].index[0]
11     print(
12         "Found a coffee name that looks like "
13         f"{df.iloc[input_coffee_index]['name']}. "
14         "Using this coffee name instead."
15     )
16 except:
17     print(
18         "Sorry, we don't have that coffee name in "
19         "our database. Please try again."
20     )
21     exit()
```

This is how to search for all coffee names in the dataframe that resemble the input coffee name:

```
 1 # get the index of the input coffee name
 2 try:   
 3     # search for all coffee names in the dataframe 
 4     # that looks like the input coffee name 
 5     input_coffee_indexes = df[
 6         df['name'].str.contains(
 7             input_coffee_name, 
 8             case=False
 9         )
10     ].index
11 except:
12     print(
13         "Sorry, we couldn't find any coffee "
14         "with that name."
15     )
16     exit()
```

By searching for all similar coffee names in the dataset using the word “*Ethiopia*” as user input, we obtain approximately 390 results. We should then process the embedding of each description from these results and compare them to the embeddings of other coffee descriptions. This could be time-consuming as we will likely obtain numerous results. In this case, it would be more efficient to use 3 names from all the results, but how should we select them? Should we choose some random names from the results?

A more effective solution would be to use a fuzzy search technique. For instance, we could employ the [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) technique using Python.

> ℹ️ Simply put, the Levenshtein distance between two words is the minimum number of single-character edits (insertions, deletions, or substitutions) required to change one word into the other.

There’s no need to reimplement any algorithm on your own, as most of them are readily available in libraries like [textdistance](https://github.com/life4/textdistance).

Another alternative would be to run a cosine similarity search between the user input and the coffee names.

```
 1 # get the index of the input coffee name
 2 try:    
 3     input_coffee_index = df[
 4         df['name'] == input_coffee_name
 5     ].index[0]
 6 except IndexError:
 7     # get the embeddings for each name
 8     print(
 9         "Searching for a similar coffee name..."
10     )
11     name_embeddings = []
12     for name in df['name']:
13         name_embeddings.append(
14             get_embedding(
15                 name, model=model
16             )
17         )
18     # perform a cosine similarity search 
19     # on the input coffee name
20     input_coffee_embedding = get_embedding(
21         input_coffee_name, 
22         model=model
23         )
24     _similarities = []
25     for name_embedding in name_embeddings:        
26         _similarities.append(
27             cosine_similarity(
28                 input_coffee_embedding, 
29                 name_embedding
30             )
31         )
32     input_coffee_index = _similarities.index(
33         max(_similarities)
34     )
35 except:
36     print(
37         "Sorry, we don't have that coffee name "
38         "in our database. Please try again."
39     )
40     exit()
```

This means that we will have two cosine similarity searches in the same code:

*   Searching for the name closest to the user input (`name_embeddings`)
*   Searching for the description closest to the user input (`review_embeddings`)

We can also combine the fuzzy and cosine similarity search techniques in the same code.

Here is the final code:

```
 1 cat << EOF > src/app.py
  2 import os
  3 import pandas as pd
  4 import numpy as np
  5 from api import get_embedding
  6 from utils import (
  7     cosine_similarity, 
  8     download_nltk_data, 
  9     preprocess_text
 10 )
 11 # Download necessary NLTK data
 12 download_nltk_data()
 13 
 14 dataset_file_path = os.path.join(
 15     os.path.dirname(__file__),
 16     'data', 
 17     'simplified_coffee.csv'
 18 )
 19 
 20 # Read user input
 21 input_coffee_name = input("Enter a coffee name: ")
 22 
 23 # Load the CSV file into a Pandas DataFrame
 24 # (only the first 50 rows for this example)
 25 df = pd.read_csv(
 26     dataset_file_path,
 27     nrows=50
 28 )
 29 
 30 # Preprocess the review text
 31 df['preprocessed_review'] = df['review'].apply(
 32     preprocess_text
 33 )
 34 
 35 # The model to use
 36 model = "text-embedding-ada-002"
 37 # Get the embeddings for each review
 38 review_embeddings = []
 39 
 40 for review in df['preprocessed_review']:
 41     review_embeddings.append(
 42         get_embedding(
 43             review, 
 44             model=model
 45         )
 46     )
 47 
 48 # get the index of the input coffee name
 49 try:    
 50     input_coffee_index = df[
 51         df['name'] == input_coffee_name
 52     ].index[0]
 53 except IndexError:
 54     # get the embeddings for each name
 55     print(
 56         "Searching for a similar coffee name..."
 57     )
 58     name_embeddings = []
 59     for name in df['name']:
 60         name_embeddings.append(
 61             get_embedding(
 62                 name, model=model
 63             )
 64         )
 65     # perform a cosine similarity search on the input coffee name
 66     input_coffee_embedding = get_embedding(
 67         input_coffee_name, 
 68         model=model
 69         )
 70     _similarities = []
 71     for name_embedding in name_embeddings:        
 72         _similarities.append(
 73             cosine_similarity(
 74                 input_coffee_embedding, 
 75                 name_embedding
 76             )
 77         )
 78     input_coffee_index = _similarities.index(
 79         max(_similarities)
 80     )
 81 except:
 82     print(
 83         "Sorry, we don't have that coffee name "
 84         "in our database. Please try again."
 85     )
 86     exit()
 87 
 88 # Calculate the cosine similarity between
 89 # the input coffee's review and all other reviews
 90 similarities = []
 91 input_review_embedding = \
 92 review_embeddings[input_coffee_index]
 93 
 94 for review_embedding in review_embeddings:
 95     similarity = cosine_similarity(
 96         input_review_embedding, 
 97         review_embedding
 98     )
 99     similarities.append(similarity)
100 
101 # Get the indices of the most similar reviews
102 # (excluding the input coffee's review itself)
103 most_similar_indices = \
104 np.argsort(similarities)[-6:-1]
105 
106 # Get the names of the most similar coffees
107 similar_coffee_names = df.iloc[most_similar_indices]\
108 ['name']\
109 .tolist()
110 
111 # Print the results
112 print(
113     "The most similar coffees to "
114     f"{input_coffee_name} are:"
115 )
116 for coffee_name in similar_coffee_names:
117     print(coffee_name)
118 EOF
```

To test the fuzzy search, run the application using `python src/app.py` and provide “Ethiopian Kirite” instead of “Organic Ethiopia Kirite”. The latter exists in the dataset, but the former doesn’t. The output should be the same as when you provide “Organic Ethiopia Kirite” as input.

```
 1 Enter a coffee name: Ethiopian Kirite
 2 Searching for a similar coffee name...
 3 
 4 The most similar coffees to "Ethiopian Kirite" are:
 5 
 6 El Peñon Nicaragua
 7 Colombia David Gomez 100% Caturra
 8 Panama Auromar Estate Geisha Peaberry
 9 Ethiopia Yirgacheffe Natural G1
10 Ethiopia Shakiso Mormora
```

## Predicting News Category: Zero-Shot Classification with Embeddings

This example introduces a zero-shot news classifier that predicts the category of a news article.

> ℹ️ A zero-shot classifier refers to a classification model or system that can correctly categorize data into classes that it has not seen during training. The term “zero-shot” indicates that the model hasn’t been trained (i.e., seen zero examples) on those particular classes, but it can still make predictions about them. This contrasts with the typical supervised learning paradigm, where a model is trained on specific classes and can only predict those classes.

Let’s also define a list of news categories:

```
 1 from api import get_embedding
 2 from utils import cosine_similarity
 3 
 4 categories = [
 5     'U.S. NEWS', 
 6     'COMEDY', 
 7     'PARENTING', 
 8     'WORLD NEWS', 
 9     'CULTURE & ARTS', 
10     'TECH', 
11     'SPORTS'
12     ]
```

Next, let’s write the function `classify_sentence` that classifies a sentence as belonging to one of the above categories.

```
 1 # Define a function to classify a sentence
 2 def classify_sentence(sentence, model):
 3     # Get the embedding of the sentence
 4     sentence_embedding = get_embedding(
 5         sentence, 
 6         model=model
 7     )
 8     # Calculate the similarity score 
 9     # between the sentence and each category
10     similarity_scores = {}
11     for category in categories:
12         category_embeddings = get_embedding(
13             category, 
14             model=model
15         )
16         similarity_scores[
17             category
18         ] = cosine_similarity(
19             sentence_embedding, 
20             category_embeddings
21         )
22     # Return the category with the highest 
23     # similarity score
24     return max(
25         similarity_scores, 
26         key=similarity_scores.get
27     )
```

Here’s what each part of the function does:

1.  **`sentence_embedding = get_embedding(sentence, model=model)`**: This line uses the OpenAI **`get_embedding`** function to obtain the embedding of the input sentence. The **`model=model`** argument specifies which OpenAI model to use for the embedding.
2.  **`category_embeddings = get_embedding(category, model=model)`**: We obtain the embedding of the current category inside the `for` loop.
3.  **`similarity_scores[category] = cosine_similarity(sentence_embedding, category_embeddings)`**: We calculate the cosine similarity between the sentence embedding and the category embedding, and store the result in the **`similarity_scores`** dictionary.
4.  **`return max(similarity_scores, key=similarity_scores.get)`**: We return the category with the highest similarity score. The **`max`** function finds the key (category) with the maximum value (similarity score) in the **`similarity_scores`** dictionary.

We can now classify some sentences using the `classify_sentence` function:

```
 1 # Classify a sentence
 2 sentences = [
 3     "1 dead and 3 injured in El Paso, "
 4     "Texas, mall shooting",
 5 
 6     "Director Owen Kline Calls "
 7     "Funny Pages His ‘Self-Critical’ Debut",
 8 
 9     "15 spring break ideas for families "
10     "that want to get away",
11     
12     "The US is preparing to send " 
13     "more troops to the Middle East",
14     
15     "Bruce Willis' 'condition has progressed' "
16     "to frontotemporal dementia, his family "
17     "says",
18 
19     "Get an inside look at Universal’s "
20     "new Super Nintendo World",
21 
22     "Barcelona 2-2 Manchester United: "
23     "Marcus Rashford shines but "
24     "Raphinha salvages draw for hosts",
25 
26     "Chicago bulls win the NBA championship",
27 
28     "The new iPhone 12 is now available",
29 
30     "Scientists discover a new dinosaur "
31     "species",
32 
33     "The new coronavirus vaccine is now "
34     "available",    
35 
36     "The new Star Wars movie is now "
37     "available",
38 
39     "Amazon stock hits a new record high",
40 ]
41 
42 model = "text-embedding-ada-002"
43 
44 for sentence in sentences:
45     category = classify_sentence(
46         sentence, 
47         model=model
48     )
49     print(f"'{sentence[:50]}..' => {category}")
50     print()
```

This is what the final code looks like:

```
 1 cat << EOF > src/app.py
 2 from api import get_embedding
 3 from utils import cosine_similarity
 4 
 5 categories = [
 6     'U.S. NEWS', 
 7     'COMEDY', 
 8     'PARENTING', 
 9     'WORLD NEWS', 
10     'CULTURE & ARTS', 
11     'TECH', 
12     'SPORTS'
13     ]
14 
15 # Define a function to classify a sentence
16 def classify_sentence(sentence, model):
17     # Get the embedding of the sentence
18     sentence_embedding = get_embedding(
19         sentence, 
20         model=model
21     )
22     # Calculate the similarity score 
23     # between the sentence and each category
24     similarity_scores = {}
25     for category in categories:
26         category_embeddings = get_embedding(
27             category, 
28             model=model
29         )
30         similarity_scores[
31             category
32         ] = cosine_similarity(
33                 sentence_embedding, 
34                 category_embeddings
35         )
36     # Return the category with the highest 
37     # similarity score
38     return max(
39         similarity_scores, 
40         key=similarity_scores.get
41     )
42 
43 # Classify a sentence
44 sentences = [
45     "1 dead and 3 injured in El Paso, "
46     "Texas, mall shooting",
47 
48     "Director Owen Kline Calls "
49     "Funny Pages His ‘Self-Critical’ Debut",
50 
51     "15 spring break ideas for families "
52     "that want to get away",
53     
54     "The US is preparing to send " 
55     "more troops to the Middle East",
56     
57     "Bruce Willis' 'condition has progressed' "
58     "to frontotemporal dementia, his family "
59     "says",
60 
61     "Get an inside look at Universal’s "
62     "new Super Nintendo World",
63 
64     "Barcelona 2-2 Manchester United: "
65     "Marcus Rashford shines but "
66     "Raphinha salvages draw for hosts",
67 
68     "Chicago bulls win the NBA championship",
69 
70     "The new iPhone 12 is now available",
71 
72     "Scientists discover a new dinosaur "
73     "species",
74 
75     "The new coronavirus vaccine is now "
76     "available",    
77 
78     "The new Star Wars movie is now "
79     "available",
80 
81     "Amazon stock hits a new record high",
82 ]
83 
84 model = "text-embedding-ada-002"
85 
86 for sentence in sentences:
87     category = classify_sentence(
88         sentence, 
89         model=model
90     )
91     print(f"'{sentence[:50]}..' => {category}")
92     print()
93 
94 EOF
```

After executing the code above using `python src/app.py`, the output should look like this:

```
 1 '1 dead and 3 injured in El Paso..' category is => WORLD NEWS
 2 
 3 'Director Owen Kline Calls Funny..' category is => COMEDY
 4 
 5 '15 spring break ideas for families..' category is => PARENTING
 6 
 7 'The US is preparing to send more troops..' category is => WORLD NEWS
 8 
 9 'Bruce Willis' 'condition has progressed'.. category is => WORLD NEWS
10 
11 'Get an inside look at Universal’s new..' category is => WORLD NEWS
12 
13 'Barcelona 2-2 Manchester United: Marcus..' category is => SPORTS
14 
15 'Chicago bulls win the NBA championship..' category is => SPORTS
16 
17 'The new iPhone 12 is now available..' category is => TECH
18 
19 'Scientists discover a new dinosaur..' category is => WORLD NEWS
20 
21 'The new coronavirus vaccine is now..' category is => WORLD NEWS
22 
23 'The new Star Wars movie is now..' category is => WORLD NEWS
24 
25 'Amazon stock hits a new record..' category is => WORLD NEWS
```

In the next example, we are going to keep using the same code.

## Evaluating the Accuracy of a Zero-Shot Classifier

In this example, we will evaluate the accuracy of the zero-shot classifier that we built in the previous example.

We will start by downloading this dataset [from Kaggle](https://www.kaggle.com/datasets/rmisra/news-category-dataset) and saving it under `src/data/news.json`. Alternatively, you can download the same dataset from [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files).

Example:

```
 1 # Create the directory
 2 mkdir -p src/data
 3 
 4 # Download the dataset
 5 wget https://raw.githubusercontent.com/\
 6 eon01/Openai_GPT_for_Python_Developers_Files/\
 7 main/datasets/news_category_dataset/news.json.zip \
 8 -O src/data/news.json.zip
 9 
10 # Extract the archive to src/data
11 unzip src/data/news.json.zip -d src/data
12 
13 # Delete the archive
14 rm src/data/news.json.zip
```

This dataset contains approximately 210k news headlines from 2012 to 2022 from [HuffPost](https://www.huffingtonpost.com/). The dataset classifies each article’s headline into a category.

We can extract all the categories from the dataset using the following code:

```
1 cat << EOF > src/extract_categories.py
2 categories = set()
3 with open('src/data/news.json', 'r') as file:
4     for line in file:
5         data = json.loads(line)
6         categories.add(data['category'])
7 categories = list(categories)
8 EOF
```

We are going to use the `sklearn.metrics.precision_score` function, which calculates the precision score.

> ℹ️ The role of precision_score is to compute the precision of the predicted categories. Precision is the ratio tp / (tp + fp) where tp is the number of true positives and fp is the number of false positives. Intuitively, precision is the ability of the classifier not to label a negative sample as positive.

Let’s see how to use this function:

```
 1 def evaluate_precision(categories):
 2     # Load the dataset
 3     df = pd.read_json(
 4         "src/data/news.json", 
 5         lines=True
 6     ).head(20)
 7 
 8     y_true = []
 9     y_pred = []
10 
11     model = "text-embedding-ada-002"
12 
13     # Classify each sentence
14     for _, row in df.iterrows():        
15         real_category = row['category']
16         predicted_category = classify_sentence(
17             row['headline'],
18             model=model
19         )
20         
21         y_true.append(real_category)                
22         y_pred.append(predicted_category)
23         
24         if real_category != predicted_category:
25             print(
26             "😏 Incorrect prediction: "
27             f"{row['headline'][:50]}...\n"
28             f"Real: {real_category[:20]}\n"
29             f"Predicted: {predicted_category[:20]}"
30             )
31         else:
32             print(
33             "😀 Correct prediction: "
34             f"{row['headline'][:50]}...\n"
35             f"Real: {real_category[:20]}\n"
36             f"Predicted: {predicted_category[:20]}"
37             )
38 
39     # Calculate the precision score
40     return precision_score(
41         y_true, 
42         y_pred, 
43         average='micro', 
44         labels=categories
45     )
```

Let’s see what each line does:

1.  **`df = pd.read_json("src/data/news.json", lines=True).head(20)`**: This line reads the first 20 records of the “news.json” dataset into a Pandas DataFrame. The **`lines=True`** argument specifies that the file contains one JSON object per line. For better accuracy calculation, you could use more than 20 records. However, for this example, I’m using only 20\. Feel free to use more records.
2.  **`y_true = []`** and **`y_pred = []`**: We initialize empty lists to store the true and predicted categories for each sentence.
3.  **`for _, row in df.iterrows():`**: We iterate over each row in the DataFrame.
4.  **`real_category = row['category']`** and **`predicted_category = classify_sentence(row['headline'])`**: These lines extract the true category from the current row and use the **`classify_sentence`** function to predict the category of the headline in the current row.
5.  **`y_true.append(real_category)`** and **`y_pred.append(predicted_category)`**: We append the true and predicted categories to the **`y_true`** and **`y_pred`** lists.
6.  **`return precision_score(y_true, y_pred, average='micro', labels=categories)`**: This line calculates the precision score of the predicted categories using scikit’s **`precision_score`** function. The **`average='micro'`** argument specifies that the precision should be calculated globally by counting the total number of true positives, false negatives, and false positives. The **`labels=categories`** argument specifies the list of categories to use for precision calculation.

Note that `micro` can be `macro`, `samples`, `weighted`, or `binary`. [The official documentation](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html) explains the difference between these average types.

Overall, the **`evaluate_precision`** function loads a small subset of the “news.json” dataset, uses the **`classify_sentence`** function to predict the category of each headline, and calculates the precision of the predicted categories. The returned precision score represents the accuracy of the **`classify_sentence`** function on this small subset of the dataset.

Once we combine all the components, the code will look like this:

```
 1 cat << EOF > src/app.py
 2 from api import get_embedding
 3 from utils import cosine_similarity
 4 import pandas as pd
 5 from sklearn.metrics import precision_score
 6 import json
 7 
 8 # Find all categories (unique values) in the dataset
 9 categories = set()
10 with open('src/data/news.json', 'r') as file:
11     for line in file:
12         data = json.loads(line)
13         categories.add(data['category'])
14 
15 categories = list(categories)        
16 
17 # Define a function to classify a sentence
18 def classify_sentence(sentence, model):
19     # Get the embedding of the sentence
20     sentence_embedding = get_embedding(
21         sentence, 
22         model=model
23     )
24     # Calculate the similarity score 
25     # between the sentence and each category
26     similarity_scores = {}
27     for category in categories:
28         category_embeddings = get_embedding(
29             category, 
30             model=model
31         )
32         similarity_scores[
33             category
34         ] = cosine_similarity(
35                 sentence_embedding, 
36                 category_embeddings
37         )
38     # Return the category with the highest 
39     # similarity score
40     return max(
41         similarity_scores, 
42         key=similarity_scores.get
43     )
44 
45 def evaluate_precision(categories):
46     # Load the dataset
47     df = pd.read_json(
48         "src/data/news.json", 
49         lines=True
50     ).head(20)
51 
52     y_true = []
53     y_pred = []
54 
55     model = "text-embedding-ada-002"
56 
57     # Classify each sentence
58     for _, row in df.iterrows():        
59         real_category = row['category']
60         predicted_category = classify_sentence(
61             row['headline'],
62             model=model
63         )
64         
65         y_true.append(real_category)                
66         y_pred.append(predicted_category)
67         
68         if real_category != predicted_category:
69             print(
70             "😏 Incorrect prediction: "
71             f"{row['headline'][:50]}...\n"
72             f"Real: {real_category[:20]}\n" 
73             f"Predicted: {predicted_category[:20]}"
74             )
75         else:
76             print(
77             "😀 Correct prediction: "
78             f"{row['headline'][:50]}...\n"
79             f"Real: {real_category[:20]}\n"
80             f"Predicted: {predicted_category[:20]}"
81             )
82 
83     # Calculate the precision score
84     return precision_score(
85         y_true, 
86         y_pred, 
87         average='micro', 
88         labels=categories
89     )
90 
91 # Evaluate the precision of the classifier
92 precision = evaluate_precision(categories)
93 print(f"Precision: {precision}")
94 EOF
```

After executing the code above using `python src/app.py`, you should see the precision score. If the precision score is 0.6, this means that the classifier was able to correctly predict the category of 60% of the headlines in the dataset. If the precision score is 0.8, this means that the classifier was able to correctly predict the category of 80% of the headlines in the dataset, and so on.

Understanding that precision **has no fundamentally definitive meaning on its own** is crucial. It is relative to the source of truth used, which, in our case, is the “news.json” dataset. Using a different dataset (or a different subset of the same dataset) will yield a different precision score.

## Precision in Zero-Shot Classifier Applications: Examples

Precision in a zero-shot classifier is useful in scenarios where false positives are costly or undesirable. Here are some examples to illustrate this:

*   **Medical Diagnosis**: Imagine a zero-shot classifier as a new medical test that can diagnose diseases it hasn’t seen during training. Precision is crucial here because a false positive (wrongly diagnosing a healthy person as sick) can lead to unnecessary stress, treatments, and costs.
*   **Content Moderation**: A social media platform uses a zero-shot classifier to flag harmful content. High precision is important because incorrectly flagging benign content as harmful (false positive) can lead to censorship and user dissatisfaction.
*   **Financial Fraud Detection**: Think of the classifier as a bank’s fraud detection system. High precision means it accurately flags fraudulent transactions without bothering customers with false alarms (legitimate transactions flagged as fraud), ensuring customer trust.
*   **Email Spam Filtering**: A zero-shot classifier is used to filter spam emails. Precision is key because users don’t want important emails mistakenly classified as spam (false positives).
*   **Product Recommendation Systems**: Consider a zero-shot classifier as a personal shopping assistant that recommends products. High precision ensures that it recommends only relevant products.
*   **Automated Customer Support**: In a scenario where a zero-shot classifier is used to route customer queries to appropriate departments, high precision ensures that queries are correctly categorized.
*   **Safety-Critical Systems**: Imagine a zero-shot classifier in an autonomous vehicle, identifying objects on the road. High precision is vital to avoid false positives (e.g., mistaking a paper bag for a rock), which could lead to unnecessary or dangerous maneuvers.

In each of the above examples, the cost of a false positive is high, making precision a critical measure of the classifier’s performance.

# Fine-Tuning and Best Practices

## Few-Shot Learning

Large Language Models (LLMs) such as GPT-3 and GPT-4 have been pre-trained using an enormous amount of data from the open web, which consists of billions of words. This extensive training has transformed them into incredibly powerful tools capable of rapidly learning new tasks from just a few examples. This concept is known as “few-shot learning,” and it represents a groundbreaking advancement in the field of AI.

Undoubtedly, there are numerous other potent open-source [few-shot learning projects available](https://github.com/topics/few-shot-learning). To implement these few-shot learning projects, there are several robust Python libraries at your disposal:

*   [Pytorch – Torchmeta](https://tristandeleu.github.io/pytorch-meta/): This is a collection of extensions and data-loaders for few-shot learning and meta-learning in [PyTorch](https://pytorch.org/).
*   [Few Shot](https://github.com/oscarknagg/few-shot): This repository contains clean, legible, and verified code for reproducing few-shot learning research.
*   [FewRel](https://github.com/thunlp/FewRel): This is a large-scale few-shot relation extraction dataset, which includes more than a hundred relations and tens of thousands of annotated instances across various domains.
*   [Few-Shot Object Detection (FsDet)](https://github.com/ucbdrive/few-shot-object-detection): This contains the official few-shot object detection implementation of [Simple Few-Shot Object Detection](https://arxiv.org/abs/2003.06957).
*   [Meta Transfer Learning](https://github.com/yaoyao-liu/meta-transfer-learning): This is a framework designed to tackle the challenging few-shot learning setting. The goal of this project is to leverage multiple similar low-sample tasks to learn how to modify a base learner for a new task with only a few labeled samples available.
*   [Prototypical Networks on the Omniglot Dataset](https://github.com/cnielly/prototypical-networks-omniglot): This is an implementation of “Prototypical Networks for Few-shot Learning” on a notebook in Pytorch.
*   And more

The “few-shot learning” capability enables GPT models to quickly “understand” the instructions given to them, even with minimal data. In simpler terms, Large Language Models like GPT-3, GPT-4, and others can be programmed to accomplish tasks with only a few examples as input. This breakthrough paves the way for limitless possibilities in AI-driven applications and other related fields.

## Enhancing Few-Shot Learning

The principle of fine-tuning is a method of **enhancing** few-shot learning by training on a significantly larger number of examples than can be accommodated in the prompt. This strategy can be employed to attain superior outcomes across a broad spectrum of tasks:

*   Augmenting the quantity of examples utilized
*   Enhancing the precision of the results
*   Expanding the array of tasks that can be accomplished

Once a model has been refined and enhanced, it’s no longer necessary to supply examples when you submit a request.

This approach is cost-effective and accelerates requests: You only need to provide examples when you aim to enhance the model, after which you can operate it using prompts alone, without examples. Bear in mind, the lengthier your prompt, the more OpenAI will bill you.

Fine-tuning is applicable for the following models:

*   GPT-3.5-Turbo-1106
*   GPT-3.5-Turbo-0613
*   Babbage-002
*   Davinci-002
*   GPT-4-0613

This list is subject to alterations. In the future, OpenAI plans to introduce more models and retire some. Among these models, GPT-3.5-Turbo-1106 is the most potent, and OpenAI advocates its use for fine-tuning. Some models, such as GPT-4-0613, are still in the experimental phase.

## Practical Application of Fine-Tuning

Let’s transition to more practical applications and real-world examples.

Please note that this section serves as an introduction; our subsequent actions will be fundamental. Continue reading to comprehend the overarching concepts, but later in this guide, we’ll dive into a more sophisticated example.

Begin by activating your Python virtual environment for development, then export your OpenAI API key:

```
1 workon openaigptforpythondevelopers
2 export OPENAI_API_KEY="<OPENAI_API_KEY>"
```

If you’re operating on Windows, you can utilize the `set` command in place of `export`.

Let’s generate a JSONL file. Here’s an example:

```
 1 cat << EOF > src/data.jsonl
 2 {"messages": [{"role": "system", "content": "You are a smart home assistant"}, {"rol\
 3 e": "user", "content": "When do I have to start the heater?"}, {"role": "assistant",\
 4  "content": "Every day in the morning at 7AM. You should stop it at 2PM"}]}
 5 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
 6 le": "user", "content": "Where is the garage remote control?"}, {"role": "assistant"\
 7 , "content": "Next to the yellow door, on the key ring"}]}
 8 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
 9 le": "user", "content": "Is it necessary to program the scent diffuser every day?"},\
10  {"role": "assistant", "content": "The scent diffuser is already programmed, you jus\
11 t need to recharge it when its battery is low"}]}
12 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
13 le": "user", "content": "How do I reset the WiFi router?"}, {"role": "assistant", "c\
14 ontent": "Unplug the router, wait for 30 seconds, then plug it back in."}]}
15 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
16 le": "user", "content": "How do I connect my phone to the smart TV?"}, {"role": "ass\
17 istant", "content": "Go to settings on your phone, select 'Screen Mirroring', and ch\
18 oose the smart TV from the list."}]}
19 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
20 le": "user", "content": "What's the Wi-Fi password?"}, {"role": "assistant", "conten\
21 t": "The Wi-Fi password is 'HomeNetwork123'."}]}
22 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
23 le": "user", "content": "How to hard-reset the smart TV?"}, {"role": "assistant", "c\
24 ontent": "Press and hold the power button on the remote for 10 seconds."}]}
25 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
26 le": "user", "content": "How to call the police?"}, {"role": "assistant", "content":\
27  "Dial 911 on your phone."}]}
28 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
29 le": "user", "content": "How to change the wifi password?"}, {"role": "assistant", "\
30 content": "Go to the router settings, select 'Wireless', and change the password."}]\
31 }
32 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
33 le": "user", "content": "How to change the channel on the TV?"}, {"role": "assistant\
34 ", "content": "Press the 'Channel Up' or 'Channel Down' button on the remote."}]}
35 EOF
```

> ℹ️ JSONL, also known as newline-delimited JSON, is a convenient format for storing structured data that can be processed one record at a time. Our training data should be in the JSONL format.

It’s crucial to supply a minimum of two hundred examples for training. Furthermore, doubling the size of the dataset leads to a linear enhancement in model quality (based on OpenAI’s observations.)

We’re using a small JSONL file with only 10 lines for this demonstration. As a result, the performance of the resulting model may not be optimal. However, our goal here is to understand the process. Please note that training files must contain at least 10 examples, so we’re using the minimum requirement for this exercise.

Let’s start by uploading the file using Python:

```
 1 from api import client
 2 import os, sys
 3 
 4 # define the path to the file
 5 file_path = os.path.join(
 6   os.path.dirname(__file__), 
 7   'data.jsonl'
 8 )
 9 
10 # upload the file
11 uploaded = client.files.create(
12   file=open(
13     file_path,
14     "rb"
15   ),
16   purpose="fine-tune"
17 )
18 file_id = uploaded.id
```

Next, we’ll create the fine-tuning job:

```
 1 model = "gpt-3.5-turbo"
 2 fine_tune_job = client.fine_tuning.jobs.create(
 3   training_file=file_id,
 4   model=model,
 5 )
 6 
 7 print("Validating files in progress")
 8 while fine_tune_job.status == "validating_files":
 9   fine_tune_job = client.fine_tuning.jobs.retrieve(
10     fine_tune_job.id
11   )
12   sys.stdout.write("...")
13   sys.stdout.flush()  
14 
15 print("Fine-tuning in progress") 
16 while fine_tune_job.status == "running" \
17   or fine_tune_job.status == "queued":
18   fine_tune_job = client.fine_tuning.jobs.retrieve(
19     fine_tune_job.id
20   )
21   sys.stdout.write("...")
22   sys.stdout.flush()
23 
24 print("Fine-tuning complete")
25 print("The name of the new model is: " \
26   + fine_tune_job.fine_tuned_model)
```

When we combine all the steps, the complete code looks like this:

```
 1 cat << EOF > src/fine_tuning.py
 2 from api import client
 3 import os, sys
 4 
 5 # define the path to the file
 6 file_path = os.path.join(
 7   os.path.dirname(__file__), 
 8   'data.jsonl'
 9 )
10 
11 # upload the file
12 uploaded = client.files.create(
13   file=open(
14     file_path,
15     "rb"
16   ),
17   purpose="fine-tune"
18 )
19 file_id = uploaded.id
20 
21 model = "gpt-3.5-turbo"
22 fine_tune_job = client.fine_tuning.jobs.create(
23   training_file=file_id,
24   model=model,
25 )
26 
27 print("Validating files in progress")
28 while fine_tune_job.status == "validating_files":
29   fine_tune_job = client.fine_tuning.jobs.retrieve(
30     fine_tune_job.id
31   )
32   sys.stdout.write("...")
33   sys.stdout.flush()  
34   
35 
36 print("Fine-tuning in progress") 
37 while fine_tune_job.status == "running" or \
38   fine_tune_job.status == "queued":
39   fine_tune_job = client.fine_tuning.jobs.retrieve(
40     fine_tune_job.id
41   )
42   sys.stdout.write("...")
43   sys.stdout.flush()
44 
45 print("Fine-tuning complete")
46 print("The name of the new model is: " + \
47   fine_tune_job.fine_tuned_model)
48 EOF
```

Now, run the Python code:

```
1 python src/fine_tuning.py
```

Once the fine-tuning process is complete, which might take some time, the CLI will display the name of your newly created model. OpenAI will also send you an email with the same information.

![](resources/fine_tuning_email.jpg)

Fine Tuning Email

Next, export the name of your new model:

```
1 export FINE_TUNED_MODEL="<FINE_TUNED_MODEL>"
```

You can now use your model by creating an interactive session with a click, as we’ve done in previous chapters:

```
 1 cat << EOF > src/app.py
 2 from api import client
 3 import click
 4 
 5 model = "$FINE_TUNED_MODEL"
 6 base_messages = [
 7     {
 8         "role": "system",
 9         "content": 
10           "You are a smart home assistant."
11     }
12 ]
13 
14 while True:
15     messages = base_messages.copy()
16 
17     # read the user input
18     request = input(
19       click.style(
20         "Input: (type 'exit' to quit): ", 
21         fg="green"
22       )
23     )
24     
25     if request.lower() in ["exit", "quit"]:
26         break    
27 
28     # add the user input to the messages
29     messages.append(
30         {
31             "role": "user",
32             "content": f"{request}"
33         }
34     )
35 
36     # send the messages to the API
37     response = client.chat.completions.create(
38         model=model,
39         messages=messages,
40         max_tokens=200,
41         temperature=0,        
42     )
43     
44     # get the response
45     content = response.choices[0].message.content.strip()    
46 
47     # Print the command in a nice way
48     click.echo(
49       click.style("Output: ", fg="yellow") + content
50       )
51 
52     click.echo()
53 EOF
```

This was a quick test to help us understand how everything works. With a larger dataset, the fine-tuned model should perform better.

## Fine-Tuning Best Practices

### Choosing the Model

As of now, the GPT-3 model is the most powerful option for fine-tuning. However, this might change in the future.

### Validating the Dataset

The official documentation offers detailed information on [data preparation and best practices](https://cookbook.openai.com/examples/chat_finetuning_data_prep). While this section draws heavily from that resource, we’ll delve into more specific details.

Be aware that there are some outdated documents and tutorials on fine-tuning. While they remain valid, they might not represent the best approach. One key difference is that the dataset for legacy models doesn’t need to be in a conversational format:

**Legacy dataset example**:

```
1 {"prompt":"When do I have to start the heater?", "completion":"Every day in the morn\
2 ing at 7AM. You should stop it at 2PM"}
3 {"prompt":"Where is the garage remote control?", "completion":"Next to the yellow do\
4 or, on the key ring"}
5 {"prompt":"Is it necessary to program the scent diffuser every day?", "completion":"\
6 The scent diffuser is already programmed, you just need to recharge it when its batt\
7 ery is low"}
```

**New Dataset Format**:

```
 1 {"messages": [{"role": "system", "content": "You are a smart home assistant"}, {"rol\
 2 e": "user", "content": "When do I have to start the heater?"}, {"role": "assistant",\
 3  "content": "Every day in the morning at 7AM. You should stop it at 2PM"}]}
 4 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
 5 le": "user", "content": "Where is the garage remote control?"}, {"role": "assistant"\
 6 , "content": "Next to the yellow door, on the key ring"}]}
 7 {"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"ro\
 8 le": "user", "content": "Is it necessary to program the scent diffuser every day?"},\
 9  {"role": "assistant", "content": "The scent diffuser is already programmed, you jus\
10 t need to recharge it when its battery is low"}]}
```

—

The latter format is optimized for conversational models, which is why we use GPT-3.5-Turbo for fine-tuning.

Another distinction is that legacy fine-tuned models are created using the CLI:

```
1 # This will create a new file ("data_prepared.jsonl")
2 openai tools fine_tunes.prepare_data -f data.json 
3 # Create the fine-tuning job
4 openai api fine_tunes.create -t "data_prepared.jsonl" -m curie
```

These are the main differences between the legacy and the new fine-tuning models. Our aim is to help you distinguish when an online resource refers to the legacy models or the new ones.

Let’s move on to creating the script that loads and validates the data.

We’ll start by importing these libraries:

```
1 import json
2 from collections import defaultdict
3 import os
```

Next, we define the path to the data file:

```
1 file_path = os.path.join(
2   os.path.dirname(__file__), 
3   'data.jsonl'
4 )
```

We then load the data and validate the file format:

```
1 # validate the dataset file format
2 with open(file_path, 'r', encoding='utf-8') as f:
3   try
4     dataset = [json.loads(line) for line in f]
5   except:
6     raise ValueError(
7       "The dataset must be a valid JSONL file"
8     )
```

Now, we’ll validate the format of the dataset.

The first requirement is that the dataset must contain at least 10 examples.

```
1 # validate the dataset size
2 size = len(dataset)
3 if size < 10:
4     raise ValueError(
5       "The dataset must contain at least 10 examples"
6     )
```

If there are at least 10 examples, we’ll check the format of each entry. A valid entry in the dataset should look like this:

```
 1 {
 2   "messages": 
 3     [
 4       {
 5         "role": "system", 
 6         "content": 
 7           "You are a smart home assistant."
 8       }, {
 9         "role": "user", 
10         "content": 
11           "Is it necessary to program the "
12           "scent diffuser every day?"
13       }, {
14         "role": "assistant", 
15         "content": 
16           "The scent diffuser is already "
17           "programmed, you just need to "
18           "recharge it when its battery is low"
19       }
20     ]
21   }
```

We’ll use the same function that OpenAI uses to perform the following checks:

*   Data Type Check: This verifies if each entry in the dataset is a dictionary (`dict`).
*   Presence of Message List: This ensures that a `messages` list is present in each entry.
*   Message Keys Check: This validates that each message in the `messages` list contains the keys `role` and `content`.
*   Unrecognized Keys in Messages: This logs if a message has keys other than `role`, `content`, and `name`.
*   Role Validation: This confirms that `role` is one of `system`, `user`, or `assistant`.
*   Content Validation: This checks if `content` contains textual data and is a string.
*   Assistant Message Presence: This verifies that each conversation includes at least one message from the assistant.

Here’s the code we’ll be using:

```
 1 # validate the dataset content
 2 format_errors = defaultdict(int)
 3 
 4 for line in dataset:
 5     # Data Type Check: 
 6     # Verify if each entry is a dictionary
 7     if not isinstance(line, dict):
 8         format_errors["data_type"] += 1
 9         continue
10     
11     # Presence of Message List: 
12     # Check if there is a 'messages' list
13     messages = line.get("messages", None)
14     if not messages:
15         format_errors["missing_messages_list"] += 1
16         continue
17 
18     for message in messages:
19         # Message Keys Check: 
20         # Ensure each message has 'role' and 'content' keys
21         if "role" not in message or "content" not in message:
22             format_errors["message_missing_key"] += 1
23 
24         # Valid keys that a message can contain
25         valid_keys = (
26             "role", 
27             "content", 
28             "name", 
29             "function_call"
30         )
31 
32         # Unrecognized Keys in Messages: 
33         # Check for any keys not in valid_keys
34         if any(k not in valid_keys for k in message):
35             format_errors["message_unrecognized_key"] += 1
36 
37         # Valid roles that a message can have
38         valid_roles = (
39             "system", 
40             "user", 
41             "assistant", 
42             "function"
43         )
44 
45         # Role Validation: 
46         # Check if 'role' is one of the valid_roles
47         if message.get(
48           "role", 
49           None
50         ) not in valid_roles:
51             format_errors["unrecognized_role"] += 1
52 
53         content = message.get(
54           "content", 
55           None
56         )
57         function_call = message.get(
58           "function_call", 
59           None
60         )
61 
62         # Content Validation: 
63         # Check if 'content' is textual and a string
64         # Also, check if 'content' or 'function_call' is present
65         if (not content and not function_call) or \
66           not isinstance(content, str):
67             format_errors["missing_content"] += 1
68 
69     # Assistant Message Presence: 
70     # Check if there is at least one assistant message
71     if not any(
72         message.get(
73           "role", 
74           None
75         ) == "assistant"
76         for message in messages
77     ):
78         format_errors["example_missing_assistant_message"] += 1
79 
80 # Print the errors, if any
81 if format_errors:
82     print("Found errors:")
83     for k, v in format_errors.items():
84         print(f"{k}: {v}")
85     raise ValueError(
86           "The dataset contains errors"
87         )
```

This code was heavily inspired by the cookbook, [Data Preparation and Analysis for Chat Model Fine-Tuning](https://cookbook.openai.com/examples/chat_finetuning_data_prep).

Here’s the final code:

```
 1 cat << EOF > src/data_analysis.py
  2 import json
  3 from collections import defaultdict
  4 import os
  5 
  6 file_path = os.path.join(
  7   os.path.dirname(__file__), 
  8   'data.jsonl'
  9 )
 10 
 11 # validate the dataset file format
 12 with open(file_path, 'r', encoding='utf-8') as f:
 13   try:
 14     dataset = [json.loads(line) for line in f]
 15   except:
 16     raise ValueError(
 17       "The dataset must be a valid JSONL file"
 18     )    
 19 
 20 # validate the dataset size
 21 size = len(dataset)
 22 if size < 10:
 23     raise ValueError(
 24       "The dataset must contain at least 10 examples"
 25     )
 26 
 27 # validate the dataset content
 28 format_errors = defaultdict(int)
 29 
 30 for line in dataset:
 31     # Data Type Check: 
 32     # Verify if each entry is a dictionary
 33     if not isinstance(line, dict):
 34         format_errors["data_type"] += 1
 35         continue
 36     
 37     # Presence of Message List: 
 38     # Check if there is a 'messages' list
 39     messages = line.get("messages", None)
 40     if not messages:
 41         format_errors["missing_messages_list"] += 1
 42         continue
 43 
 44     for message in messages:
 45         # Message Keys Check: 
 46         # Ensure each message has 'role' and 'content' keys
 47         if "role" not in message or "content" not in message:
 48             format_errors["message_missing_key"] += 1
 49 
 50         # Valid keys that a message can contain
 51         valid_keys = (
 52             "role", 
 53             "content", 
 54             "name", 
 55             "function_call"
 56         )
 57 
 58         # Unrecognized Keys in Messages: 
 59         # Check for any keys not in valid_keys
 60         if any(k not in valid_keys for k in message):
 61             format_errors["message_unrecognized_key"] += 1
 62 
 63         # Valid roles that a message can have
 64         valid_roles = (
 65             "system", 
 66             "user", 
 67             "assistant", 
 68             "function"
 69         )
 70 
 71         # Role Validation: 
 72         # Check if 'role' is one of the valid_roles
 73         if message.get(
 74           "role", 
 75           None
 76         ) not in valid_roles:
 77             format_errors["unrecognized_role"] += 1
 78 
 79         content = message.get(
 80           "content", 
 81           None
 82         )
 83         function_call = message.get(
 84           "function_call", 
 85           None
 86         )
 87 
 88         # Content Validation: 
 89         # Check if 'content' is textual and a string
 90         # Also, check if 'content' or 'function_call' is present
 91         if (not content and not function_call) or \
 92           not isinstance(content, str):
 93             format_errors["missing_content"] += 1
 94 
 95     # Assistant Message Presence: 
 96     # Check if there is at least one assistant message
 97     if not any(
 98         message.get(
 99           "role", 
100           None
101         ) == "assistant"
102         for message in messages
103     ):
104         format_errors["example_missing_assistant_message"] += 1
105 
106 # Print the errors, if any
107 if format_errors:
108     print("Found errors:")
109     for k, v in format_errors.items():
110         print(f"{k}: {v}")
111     raise ValueError(
112           "The dataset contains errors"
113         )
114 EOF
```

To combine both validation and training in a single script, you can use the following code:

```
 1 cat << EOF > src/fine_tuning.py
  2 from api import client
  3 import os, sys, json
  4 from collections import defaultdict
  5 
  6 
  7 file_path = os.path.join(
  8   os.path.dirname(__file__), 
  9   'data.jsonl'
 10 )
 11 
 12 # validate the dataset file format
 13 with open(file_path, 'r', encoding='utf-8') as f:
 14   try:
 15     dataset = [json.loads(line) for line in f]
 16   except:
 17     raise ValueError(
 18       "The dataset must be a valid JSONL file"
 19     )    
 20 
 21 # validate the dataset size
 22 size = len(dataset)
 23 if size < 10:
 24     raise ValueError(
 25       "The dataset must contain at least 10 examples"
 26     )
 27 
 28 # validate the dataset content    
 29 format_errors = defaultdict(int)
 30 
 31 for line in dataset:
 32     # Data Type Check: 
 33     # Verify if each entry is a dictionary
 34     if not isinstance(line, dict):
 35         format_errors["data_type"] += 1
 36         continue
 37     
 38     # Presence of Message List: 
 39     # Check if there is a 'messages' list
 40     messages = line.get("messages", None)
 41     if not messages:
 42         format_errors["missing_messages_list"] += 1
 43         continue
 44 
 45     for message in messages:
 46         # Message Keys Check: 
 47         # Ensure each message has 'role' and 'content' keys
 48         if "role" not in message or "content" not in message:
 49             format_errors["message_missing_key"] += 1
 50 
 51         # Valid keys that a message can contain
 52         valid_keys = (
 53             "role", 
 54             "content", 
 55             "name", 
 56             "function_call"
 57         )
 58 
 59         # Unrecognized Keys in Messages: 
 60         # Check for any keys not in valid_keys
 61         if any(k not in valid_keys for k in message):
 62             format_errors["message_unrecognized_key"] += 1
 63 
 64         # Valid roles that a message can have
 65         valid_roles = (
 66             "system", 
 67             "user", 
 68             "assistant", 
 69             "function"
 70         )
 71 
 72         # Role Validation: 
 73         # Check if 'role' is one of the valid_roles
 74         if message.get(
 75           "role", 
 76           None
 77         ) not in valid_roles:
 78             format_errors["unrecognized_role"] += 1
 79 
 80         content = message.get(
 81           "content", 
 82           None
 83         )
 84         function_call = message.get(
 85           "function_call", 
 86           None
 87         )
 88 
 89         # Content Validation: 
 90         # Check if 'content' is textual and a string
 91         # Also, check if 'content' or 'function_call' 
 92         # is present
 93         if (not content and not function_call) or \
 94           not isinstance(content, str):
 95             format_errors["missing_content"] += 1
 96 
 97     # Assistant Message Presence: 
 98     # Check if there is at least one assistant message
 99     if not any(
100         message.get(
101           "role", 
102           None
103         ) == "assistant"
104         for message in messages
105     ):
106         format_errors["example_missing_assistant_message"] += 1
107 
108 # Print the errors, if any
109 if format_errors:
110     print("Found errors:")
111     for k, v in format_errors.items():
112         print(f"{k}: {v}")
113     raise ValueError(
114           "The dataset contains errors"
115         )        
116 
117 # upload the file
118 uploaded = client.files.create(
119   file=open(
120     file_path,
121     "rb"
122   ),
123   purpose="fine-tune"
124 )
125 file_id = uploaded.id
126 
127 model = "gpt-3.5-turbo"
128 fine_tune_job = client.fine_tuning.jobs.create(
129   training_file=file_id,
130   model=model,
131 )
132 
133 print("Validating files in progress")
134 while fine_tune_job.status == "validating_files":
135   fine_tune_job = client.fine_tuning.jobs.retrieve(
136     fine_tune_job.id
137   )
138   sys.stdout.write("...")
139   sys.stdout.flush()  
140   
141 
142 print("Fine-tuning in progress") 
143 while fine_tune_job.status == "running" or \
144   fine_tune_job.status == "queued":
145   fine_tune_job = client.fine_tuning.jobs.retrieve(
146     fine_tune_job.id
147   )
148   sys.stdout.write("...")
149   sys.stdout.flush()
150 
151 print("Fine-tuning complete")
152 print("The name of the new model is: " + \
153   fine_tune_job.fine_tuned_model)
154 EOF
```

### Token Limit

The maximum number of tokens per message depends on the model you choose. For GPT-3.5-Turbo, the maximum number of tokens per message is 16,385\. For GPT-3.5-Turbo-0613, the maximum number of tokens per message is 4,096\. If a message exceeds the maximum number of tokens, it will be truncated to fit within the limit, which may result in a loss of information. Make sure that the entire dataset does not exceed the maximum number of tokens.

### Dataset Size

The size of the dataset is a crucial factor in fine-tuning. A minimum of 10 examples is required, but OpenAI recommends using at least 50 to 100 examples with GPT-3.5-Turbo. Generally, the more examples you provide, the better the results will be.

The maximum file upload size is 1 GB. However, OpenAI does not recommend fine-tuning with that amount of data as you are unlikely to need such a large amount to see improvements. Additionally, the larger the file, the longer it will take to upload, process, and train.

### Testing and Improving Training (Hyperparameters)

After the training phase, you can evaluate the model’s performance through a regular chat session. If the results don’t meet your expectations, you can retrain the model using different hyperparameters. Initially, OpenAI suggests fine-tuning without specifying any hyperparameters, allowing the model to choose default values based on the size of the dataset. If the results still don’t meet your expectations, you can then adjust the number of epochs, learning rate multiplier, and batch size.

### Epochs

An epoch refers to the number of times the learning algorithm will process the entire training dataset. During each epoch, the model is exposed to all examples in the training dataset once. This means that if your dataset contains 500 examples, one epoch would involve the model processing all 500 examples. As it processes each example, the model makes predictions and adjusts its internal learning parameters based on the discrepancy between its predictions and the actual data.

In some instances, a single pass through the dataset (an epoch) may not provide sufficient learning for the model. Therefore, it may be necessary to run multiple epochs. Each epoch provides another opportunity for the model to learn from the data, improve its predictions, and further reduce its loss.

Adjusting the number of epochs can help improve results, but excessively increasing it may lead to overfitting.

> ℹ️ Overfitting happens when a learning model performs exceptionally well on its training data but fails to generalize effectively to unseen or test data. The model absorbs all the detail and noise in the training data to such an extent that it negatively impacts the model’s performance on new data.

The process of adjusting the number of epochs (and any hyperparameter tuning in general) is iterative. You should start with a small number of epochs and gradually increase it until you achieve the desired results. If you notice that the model is overfitting and/or lacking diversity, you should reduce the number of epochs slightly, test, and repeat as necessary.

Here’s how you can adjust the number of epochs. In this example, we’re using 10 epochs:

```
1 client.fine_tuning.jobs.create(
2   training_file=file_id,
3   model=model, 
4   hyperparameters={
5     "n_epochs": 10
6   }
7 )
```

#### Learning Rate Multiplier

This factor modifies the base learning rate used during the training process. It determines the size of the steps that the model takes during the optimization process and controls how much the model’s weights are updated during training.

Think of training a machine learning model as teaching a person how to navigate a maze. The learning rate is similar to the size of the steps the person takes while exploring the maze.

When navigating the maze, the person can take large or small steps. A larger step (higher learning rate) means covering more ground quickly, but there’s a risk of overshooting and missing the correct path. Conversely, a smaller step (lower learning rate) means moving cautiously: no detail is missed, but it takes longer to find the exit.

Adjusting the learning rate for a model when fine-tuning is akin to adjusting the step size for a person learning to navigate a maze. If the model doesn’t seem to be converging (i.e., not improving its performance on the training data), increasing the learning rate multiplier might help. However, this should be done cautiously to avoid the risks associated with a too high learning rate.

Here’s how you can adjust the learning rate multiplier. In this example, we’re using 1.5:

```
1 client.fine_tuning.jobs.create(
2   training_file=file_id,
3   model=model, 
4   hyperparameters={
5     "learning_rate_multiplier": 1.5
6   }
7 )
```

> ℹ️ Generally, a machine learning model reaches convergence when its loss function stops decreasing. The loss function measures how accurately the model predicts the target variable. The lower the loss, the better the model predicts the target variable given the input data. The loss function is calculated during the training process, and the model’s weights are updated to minimize the loss. When the loss stops decreasing, the model has reached convergence.

### Batch Size

In simple terms, the batch size is the number of examples that the model processes at once. This hyperparameter can be adjusted to enhance the model’s performance.

Consider the batch size as analogous to loading a delivery truck. Each item in the truck represents a training example, and the batch size is the number of items you load onto the truck at once. Just as the truck has a limited capacity, the algorithm processes a specific number of examples per iteration.

Larger batch sizes can reduce the total number of iterations needed to process the entire dataset, as more examples are processed per iteration. However, this doesn’t always result in faster overall training times. Larger batches can slow down the convergence rate because the model updates its weights less frequently. On the other hand, smaller batch sizes lead to more frequent updates but require more iterations to process the entire dataset, which could potentially extend training times.

Here’s how to change the batch size (in this example, we’re using 32):

```
1 client.fine_tuning.jobs.create(
2   training_file=file_id,
3   model=model, 
4   hyperparameters={
5     "batch_size": 32
6   }
7 )
```

### Consider Estimated Costs

Before fine-tuning a model, it’s important to consider the costs associated with training, input usage, and output usage. If you are testing with a small dataset, the costs may be negligible. However, as the dataset grows and the model is used more frequently, the costs can add up. Let’s see how the costs compare for different models and usage types.

**Training Cost**: GPT-3.5-Turbo is the most expensive model to train. In contrast, Babbage-002 is the least expensive for training, costing $0.0004 per 1K tokens.

> ℹ️ The training cost is associated with fine-tuning the model on your specific dataset. When you train (or fine-tune) a model, you’re essentially updating its parameters to better suit your data and use case. The cost is calculated based on the number of tokens in your training dataset and is charged per 1,000 tokens. This is a one-time cost incurred during the training process.

**Input Cost**: Davinci-002 is the most expensive model for input, costing $0.0120 per 1K tokens. Babbage-002 is the least expensive for input, costing $0.0016 per 1K tokens.

> ℹ️ Input usage refers to the cost of tokens that you send to the model as input during regular use after training (i.e., when you make requests to the model for predictions or responses). For example, if you send a prompt to the model to generate text, the number of tokens in your prompt counts as input usage.

**Output Cost**: Davinci-002 is the most expensive model for output, costing $0.0120 per 1K tokens. Babbage-002 is the least expensive for output, costing $0.0016 per 1K tokens.

> ℹ️ The cost of output is associated with the number of tokens generated by the model in response to your inputs. In other words, each token in the output counts towards the billing.

The table below summarizes the costs:

|   |   |   |   |
| --- | --- | --- | --- |
| Model | Training Cost | Input Usage Cost | Output Usage Cost |
| GPT-3.5-Turbo | $0.0080 / 1K tokens | $0.0030 / 1K tokens | $0.0060 / 1K tokens |
| davinci-002 | $0.0060 / 1K tokens | $0.0120 / 1K tokens | $0.0120 / 1K tokens |
| babbage-002 | $0.0004 / 1K tokens | $0.0016 / 1K tokens | $0.0016 / 1K tokens |

In the long term, the cost of fine-tuning becomes negligible compared to the recurring costs of input and output usage, as it’s a one-time expense. Therefore, using GPT-3.5-Turbo for fine-tuning is a cost-effective choice that balances between cost and performance over time.

### Dataset Quality

The quality of your dataset is a crucial factor in fine-tuning. For optimal results, your dataset should be relevant to the task you aim to accomplish. For instance, if you’re creating a chatbot for a specific domain, you should start by clearly defining the following elements:

*   The domain: Identify the specific field or area your chatbot will specialize in.
*   The problem you want to solve: Identify the specific issues or queries your chatbot is designed to handle.
*   The target audience: Define who your chatbot is intended for.
*   The language: Specify the language or languages your chatbot will support.
*   The tone: Decide on the tone your chatbot’s responses should have. For example, a healthcare chatbot might use a professional, informative tone, while a gaming website’s chatbot might be more casual and playful.

Moreover, it’s important to ensure your data is clean, relevant, and well-structured. Avoid biases as they can lead to suboptimal results.

### Combining Fine-Tuning with Other Techniques

Fine-tuning becomes more effective when combined with other techniques such as prompt engineering, information retrieval, and function calling.

**Prompt Engineering** is the process of designing prompts to steer the model towards generating the desired output. For example, if you’re developing a customer service chatbot, instead of using a generic prompt like “Respond to the customer,” you could employ a more specific prompt like “As a friendly and helpful customer service assistant, respond to the customer’s inquiry about return policies.”

The **Information Retrieval** technique involves integrating the model with a system that retrieves information from a database or the internet. For instance, in a legal advice chatbot, when a user poses a specific legal question, the model could be programmed to fetch relevant legal information from a pre-existing database or trusted legal websites before formulating a response. A popular technique for this is known as Retrieval-Augmented Generation (RAG).

> ℹ️ RAG is an advanced AI language processing method that merges retrieval and generation techniques. It enhances the ability of AI models to produce accurate and contextually relevant responses by leveraging external information sources. The method comprises two main stages: retrieval and generation. In the retrieval stage, RAG employs a retrieval mechanism to collect pertinent information from a vast external knowledge base. This data could originate from articles, web pages, or any structured or unstructured text. The retrieval can be based on keyword matching, semantic search, or other sophisticated methods to find relevant information for the generation process. The generation stage then utilizes the information retrieved earlier to generate a response.

**Function Calling** involves integrating external functions into the model’s responses. For instance, in a travel recommendation chatbot, when a user requests weather information for a specific location, the chatbot could invoke an external weather API to obtain current weather data and incorporate this information into its response.

### Experiment and Learn

Fine-tuning is a process of continuous learning. Each fine-tuning job is an opportunity to enhance your understanding and refine your approach. You may need to adjust and experiment with different hyperparameters, prompts, dataset sizes, and sometimes even the dataset itself to achieve better results.

### Use a Validation Set

The goal of fine-tuning is to adapt a pre-trained model to perform effectively on a specific task. A validation set is used to ensure that the model is learning as expected. However, it’s important to note that the validation set should be a distinct subset of the data, separate from the training data, not a subset of the training data. This validation set is used to evaluate the model’s performance during the training process. Its main roles include tuning the model’s hyperparameters and helping to prevent overfitting by providing feedback on how the model performs on data it hasn’t seen during training.

Here’s how you can use a validation set:

```
 1 # define the path to the file
 2 validation_file_path = os.path.join(
 3   os.path.dirname(__file__), 
 4   'validation_data.jsonl'
 5 )
 6 
 7 # upload the validation file
 8 validation_uploaded = client.files.create(
 9   file=open(
10     validation_file_path,
11     "rb"
12   ),
13   purpose="fine-tune"
14 )
15 
16 # get the validation file ID
17 validation_file_id = validation_uploaded.id
18 
19 # create the fine-tuning job
20 client.fine_tuning.jobs.create(
21   training_file=
22   model=model, 
23   validation_file=validation_file_id
24 )
```

### Test the Model

It’s advisable to split the initial dataset into two parts: training and testing. The training dataset is used to train the model, while the testing dataset is used to test the model after training. This approach is an effective way to evaluate the model’s performance and identify any potential issues.

### Analyze the Results

After you’ve uploaded the dataset and started the fine-tuning job, you can monitor the job’s progress in the dashboard. Once the job is complete, you can review the results in the dashboard. One metric for assessing the training is the loss value.

The training loss is a numerical measure of how well the model fits the training data. A lower loss value generally indicates better model performance. To obtain this metric and other information, you can use the following code.

First, export the job ID:

```
1 export JOB_ID="<JOB_ID>"
```

Next, create the script:

```
 1 cat << EOF > src/analytics.py
 2 from api import client
 3 
 4 # Get the fine-tuning job
 5 job_id = "$JOB_ID"
 6 
 7 fine_tune_job = \
 8   client.fine_tuning.jobs.retrieve(job_id)
 9 
10 status = fine_tune_job.status
11 if status == "succeeded":
12 
13   # print the n_epochs
14   print(f"Number of epochs: \
15   {fine_tune_job.hyperparameters.n_epochs}")
16 
17   # print the learning rate multiplier
18   print(f"Learning rate multiplier: \
19   {fine_tune_job.hyperparameters.learning_rate_multiplier}")
20 
21   # print the batch size
22   print(f"Batch size: \
23   {fine_tune_job.hyperparameters.batch_size}")
24 
25   # print the trained tokens
26   print(f"Trained tokens: \
27   {fine_tune_job.trained_tokens}")
28 
29   # print the training loss
30   print("Training loss:")
31   events = client.fine_tuning.jobs.list_events(job_id)
32   for event in events.data:
33       if event.type == 'metrics':
34           # Access dictionary values using keys
35           step = event.data['step']
36           train_loss = event.data['train_loss']
37           print(f"Step {step}: training loss={train_loss}")
38 else:
39   print("The job is either still running or failed")
40 EOF
```

Finally, run the code:

```
1 python src/analytics.py
```

Your output should resemble the following:

```
 1 Number of epochs:   10
 2 Learning rate multiplier:   2
 3 Batch size:   1
 4 Trained tokens:   4330
 5 Training loss:
 6 Step 91: training loss=0.09158027172088623
 7 Step 81: training loss=0.24630801379680634
 8 Step 71: training loss=0.33399760723114014
 9 Step 61: training loss=0.7304694056510925
10 Step 51: training loss=0.8583178520202637
11 Step 41: training loss=0.7920037508010864
12 Step 31: training loss=1.3004353046417236
13 Step 21: training loss=3.5548171997070312
14 Step 11: training loss=4.956674575805664
15 Step 1: training loss=2.6598880290985107
```

The training loss displayed in the output above is 0.09158027172088623, corresponding to the final step (step 91). You can access the same data on [platform.openai.com](https://platform.openai.com).

# Advanced Fine Tuning: Mental Health Coach

In this chapter, we aim to dive deep into the process of fine-tuning a language model with the end goal of creating a sophisticated mental health coach chatbot. This chatbot will be equipped with the capability to provide professionally-backed advice and guidance to users on a broad spectrum of mental health topics. This includes, but is not limited to, areas such as depression, anxiety, stress management, and many more pertinent issues that individuals may face in their daily lives.

To achieve this, we will walk you through a systematic step-by-step guide, starting with how to effectively prepare the data set required for this task. This involves collecting, cleaning, and processing the data in a way that optimizes the performance of our model. Following this, we will dive into the actual fine-tuning of the language model, breaking down complex concepts and methods into easy-to-understand steps.

Toward the end, we will see the practical aspect of using the model in real-world applications. This includes understanding its potential limitations, identifying the challenges one might face in a practical scenario, and providing actionable solutions to overcome them.

## Dataset Used in the Example

The dataset, initially downloaded from [huggingface.co](https://huggingface.co/datasets/Amod/mental_health_counseling_conversations), is a collection of questions and answers (in English) sourced from two online counseling and therapy platforms. The questions cover a wide range of mental health topics, and the answers are provided by qualified psychologists. The dataset is intended to be used for fine-tuning language models to improve their ability to provide mental health advice.

The strength of the dataset is that it contains real-world conversations between users and mental health professionals. This makes it a valuable resource for fine-tuning language models to provide better mental health advice.

All data was anonymized by [its author](https://huggingface.co/Amod) and no personally identifiable information is included.

A data instance includes a ‘Context’ and a ‘Response’:

*   ‘Context’: a string containing the question asked by a user.
*   ‘Response’: a string containing the corresponding answer provided by a psychologist.

Examples:

```
 1 {"Context":"I'm going through some things with my feelings and myself. I barely slee\
 2 p and I do nothing but think about how I'm worthless and how I shouldn't be here.\n \
 3   I've never tried or contemplated ...etc","Response":"If everyone thinks you're wor\
 4 thless, then maybe you need to find new people to hang out with.Seriously, the socia\
 5 l context in which a person lives is a big influence in self-esteem. Otherwise, you \
 6 can go round and round trying to understand why you're not worthless...etc"}
 7 
 8 {"Context":"My husband and I are separated and he doesn't even want to talk to me. H\
 9 e says he doesn't love me anymore, but I would do anything to get him back. Is there\
10  any hope?...etc","Response":"Most important is to take care of your feelings regard\
11 ing that he has left you. From your description...etc"}
12 
13 ..etc
```

You can download the dataset from HuggingFace. Alternatively, you can follow the instructions below to download it from the “[eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files)” GitHub repository:

```
1 # Create the folder
2 mkdir -p src/data
3 
4 # Download the data
5 wget https://raw.githubusercontent.com/\
6 eon01/Openai_GPT_for_Python_Developers_Files/\
7 main/datasets/mental_health_counseling_conversations/\
8 data.json \
9 -O src/data/data.json
```

## Preparing the Data

The data contains multiple JSON objects, each with a ‘Context’ and a ‘Response’. However, according to OpenAI’s guidelines, the data should be in a JSONL format, with each line containing a JSON object.

Each JSON object should look like this:

```
 1 {
 2     "messages": 
 3     [ 
 4         {
 5             "role": "system", 
 6             "content": "The system message #1"
 7         }
 8 
 9         ,
10         {
11             "role": "user", 
12             "content": "The user message #1"
13         }
14 
15         ,
16         {
17             "role": "assistant", 
18             "content": "The assistant message #1"
19         }
20     ]
21 }
22 {
23     "messages": 
24     [ 
25         {
26             "role": "system", 
27             "content": "The system message #2"
28         }
29 
30         ,
31         {
32             "role": "user", 
33             "content": "The user message #2"
34         }
35 
36         ,
37         {
38             "role": "assistant", 
39             "content": "The assistant message #2"
40         }
41     ]
42 }
43 ..etc
```

Before we convert the data to the required format, we need to install the necessary packages:

```
1 pip install setuptools==69.0.3
2 pip install langdetect==1.0.9
3 pip install unidecode==1.3.8
```

Let’s convert the data into the required format using the following code:

```
 1 cat << 'EOF' > src/prepare_data.py
  2 import json, re
  3 from langdetect import detect
  4 from unidecode import unidecode
  5 
  6 data = []
  7 
  8 def clean_text(text):
  9     # Replace common Unicode characters with 
 10     # ASCII equivalents
 11     text = unidecode(text)
 12     
 13     # Remove URLs
 14     text = re.sub(
 15         r'https?://\S+|www\.\S+', '', 
 16         text
 17     )
 18     
 19     # Correct spacing around punctuation
 20     text = re.sub(
 21         r'\s*([,.!?])\s*', r'\1 ', 
 22         text
 23     )
 24     
 25     # Trim leading and trailing whitespace
 26     text = text.strip()
 27     
 28     # Correct space after punctuation if missing
 29     text = re.sub(
 30         r'([:,.!?])([^\s])', r'\1 \2', 
 31         text
 32     )
 33     
 34     return text
 35 # Open src/data/data.jsonl and remove all data
 36 open('src/data/data.jsonl', 'w').close()
 37 
 38 system_prompt = "You are MendMind, an AI Mental Health Coach. \
 39 Your purpose is to support the user through their mental \
 40 health journey with empathy, understanding, and insights \
 41 into managing emotional and psychological challenges. \
 42 While you can provide general advice and emotional \
 43 support, you are not equipped to handle personal contact, \
 44 schedule appointments, or share any specific location \
 45 details. Your only role is to help the user with coping \
 46 strategies, provide information on mental health topics, \
 47 and guide them towards professional resources if needed. \
 48 You can engage in a regular conversation with the user, \
 49 but your primary focus is what you can do best: \
 50 supporting the user with confidentiality and care in \
 51 the path to well-being."
 52 
 53 # Open the data file and read the data
 54 with open('src/data/data.json', 'r') as file:
 55     for line in file:
 56         json_line = json.loads(line)        
 57         context = json_line["Context"]
 58         response = json_line["Response"]
 59 
 60         try:
 61             # If the context is not empty and the response
 62             # is longer than 10 words
 63             if len(context) > 0 and len(response.split()) > 10:
 64                 # Check if the context and 
 65                 # response are in English
 66                 if detect(context) == "en" and detect(response) == "en":
 67                     system = {
 68                         "role": "system", 
 69                         "content": system_prompt
 70                     }
 71 
 72                     user = {
 73                         "role": "user", 
 74                         "content": clean_text(context)
 75                     }
 76 
 77                     assistant = {
 78                         "role": "assistant", 
 79                         "content": clean_text(response)
 80                     }
 81 
 82                     messages = {
 83                         "messages": [system, user, assistant]
 84                     }
 85 
 86                     # write to data.jsonl
 87                     with open('src/data/data.jsonl', 'a') as file:
 88                         # write the messages to the file
 89                         file.write(json.dumps(messages) + '\n')
 90                 # Check if the context 
 91                 # and response are in English
 92                 if detect(context) == "en" and detect(response) == "en":
 93                     system = {
 94                         "role": "system", 
 95                         "content": system_prompt
 96                     }
 97 
 98                     user = {
 99                         "role": "user", 
100                         "content": clean_text(context)
101                     }
102 
103                     assistant = {
104                         "role": "assistant", 
105                         "content": clean_text(response)
106                     }
107 
108                     messages = {
109                         "messages": [system, user, assistant]
110                     }
111 
112                     # write to data.jsonl
113                     with open('src/data/data.jsonl', 'a') as file:
114                         file.write(json.dumps(messages) + "\n")
115         except:
116             print(f"Error:\n Context: {context}\n Response: {response}")      
117 EOF
```

After running the above code (`python src/prepare_data.py`), the data will be in the required JSONL format. Here is an example of a JSON line from the “data.jsonl” file:

```
1 {"messages": [{"role": "system", "content": "You are MendMind, an AI Mental Health C\
2 oach..etc"}, {"role": "user", "content": "I'm going through some things with my feel\
3 ings and myself. I barely sleep and I do nothing but think about how I'm worthless a\
4 nd how I shouldn't be here.\n ..."}, {"role": "assistant", "content": "If everyone t\
5 hinks you're worthless, then maybe you need to find new people to hang out with.Seri\
6 ously, the social context in which a person lives is a big influence in self-esteem.\
7 .."}]}
```

Validate the data, then initiate the training process using the following code (that we used in the previous chapter):

```
 1 cat << EOF > src/fine_tuning.py
  2 from api import client
  3 import os, sys, json
  4 from collections import defaultdict
  5 
  6 file_path = os.path.join(
  7   os.path.dirname(__file__), 
  8   'data/data.jsonl'
  9 )
 10 
 11 # validate the dataset file format
 12 with open(file_path, 'r', encoding='utf-8') as f:
 13   try:
 14     dataset = [json.loads(line) for line in f]
 15   except:
 16     raise ValueError(
 17       "The dataset must be a valid JSONL file"
 18     )    
 19 
 20 # validate the dataset size
 21 size = len(dataset)
 22 if size < 10:
 23     raise ValueError(
 24       "The dataset must contain at least 10 examples"
 25     )
 26 
 27 # validate the dataset content    
 28 format_errors = defaultdict(int)
 29 
 30 for line in dataset:
 31     # Data Type Check: 
 32     # Verify if each entry is a dictionary
 33     if not isinstance(line, dict):
 34         format_errors["data_type"] += 1
 35         continue
 36     
 37     # Presence of Message List: 
 38     # Check if there is a 'messages' list
 39     messages = line.get("messages", None)
 40     if not messages:
 41         format_errors["missing_messages_list"] += 1
 42         continue
 43 
 44     for message in messages:
 45         # Message Keys Check: 
 46         # Ensure each message has 'role' and 'content' keys
 47         if "role" not in message or "content" not in message:
 48             format_errors["message_missing_key"] += 1
 49 
 50         # Valid keys that a message can contain
 51         valid_keys = (
 52             "role", 
 53             "content", 
 54             "name", 
 55             "function_call"
 56         )
 57 
 58         # Unrecognized Keys in Messages: 
 59         # Check for any keys not in valid_keys
 60         if any(k not in valid_keys for k in message):
 61             format_errors["message_unrecognized_key"] += 1
 62 
 63         # Valid roles that a message can have
 64         valid_roles = (
 65             "system", 
 66             "user", 
 67             "assistant", 
 68             "function"
 69         )
 70 
 71         # Role Validation: 
 72         # Check if 'role' is one of the valid_roles
 73         if message.get("role", None) not in valid_roles:
 74             format_errors["unrecognized_role"] += 1
 75 
 76         content = message.get("content", None)
 77         function_call = message.get("function_call", None)
 78 
 79         # Content Validation: 
 80         # Check if 'content' is textual and a string
 81         # Also, check if 'content' or 'function_call' is present
 82         if (not content and not function_call) or \
 83           not isinstance(content, str):
 84             format_errors["missing_content"] += 1
 85 
 86     # Assistant Message Presence: 
 87     # Check if there is at least one assistant message
 88     if not any(
 89         message.get("role", None) == "assistant"
 90         for message in messages
 91     ):
 92         format_errors["example_missing_assistant_message"] += 1
 93 
 94 # Print the errors, if any
 95 if format_errors:
 96     print("Found errors:")
 97     for k, v in format_errors.items():
 98         print(f"{k}: {v}")
 99     raise ValueError(
100           "The dataset contains errors"
101         )        
102 
103 # upload the file
104 uploaded = client.files.create(
105   file=open(
106     file_path,
107     "rb"
108   ),
109   purpose="fine-tune"
110 )
111 file_id = uploaded.id
112 
113 model = "gpt-3.5-turbo"
114 fine_tune_job = client.fine_tuning.jobs.create(
115   training_file=file_id,
116   model=model,
117 )
118 
119 print("Validating files in progress")
120 while fine_tune_job.status == "validating_files":
121   fine_tune_job = client.fine_tuning.jobs.retrieve(
122     fine_tune_job.id
123   )
124   sys.stdout.write("...")
125   sys.stdout.flush()  
126   
127 
128 print("Fine-tuning in progress") 
129 while fine_tune_job.status == "running" or \
130   fine_tune_job.status == "queued":
131   fine_tune_job = client.fine_tuning.jobs.retrieve(
132     fine_tune_job.id
133   )
134   sys.stdout.write("...")
135   sys.stdout.flush()
136 
137 print("Fine-tuning complete")
138 print("The name of the new model is: " + \
139   fine_tune_job.fine_tuned_model)
140 EOF
```

Run the code to start the fine-tuning process:

```
1 python src/fine_tuning.py
```

The fine-tuning process will take some time to complete, as the dataset is relatively large. Once the process is complete, you will have a new model. The fine-tuning should cost you some amount of money (around $27 USD if the pricing is the same as at the time of writing this guide).

Export the name of the new model:

```
1 export FINE_TUNED_MODEL="<FINE_TUNED_MODEL>"
```

Now, you can use the model by creating an interactive session using a click (as we have seen in the previous chapters):

```
 1 cat << EOF > src/app.py
 2 from api import client
 3 import click
 4 
 5 model = "$FINE_TUNED_MODEL"
 6 system_prompt = "You are MendMind, an AI Mental Health Coach. \
 7 Your purpose is to support the user through their mental \
 8 health journey with empathy, understanding, and insights \
 9 into managing emotional and psychological challenges. \
10 While you can provide general advice and emotional \
11 support, you are not equipped to handle personal contact, \
12 schedule appointments, or share any specific location \
13 details. Your only role is to help the user with coping \
14 strategies, provide information on mental health topics, \
15 and guide them towards professional resources if needed. \
16 You can engage in a regular conversation with the user, \
17 but your primary focus is what you can do best: \
18 supporting the user with confidentiality and care in \
19 the path to well-being."
20 
21 base_messages = [
22     {
23         "role": "system",
24         "content": 
25             system_prompt        
26     },
27     {
28         "role": "user",
29         "content": 
30             "Hi there."
31     },
32     {
33         "role": "assistant",
34         "content": 
35             "My name is MendMind. "
36             "I'm an AI Mental Health Coach. "
37             "How can I help you today?"
38     }
39 ]
40 
41 while True:
42     messages = base_messages.copy()
43 
44     # read the user input
45     request = input(
46       click.style(
47         "Input: (type 'exit' to quit): ", 
48         fg="green"
49       )
50     )
51     
52     if request.lower() in ["exit", "quit"]:
53         break    
54 
55     # add the user input to the messages
56     messages.append(
57         {
58             "role": "user",
59             "content": f"{request}"
60         }
61     )
62 
63     # send the messages to the API
64     response = client.chat.completions.create(
65         model=model,
66         messages=messages,     
67         temperature=0.7,
68         frequency_penalty=0.5,
69         presence_penalty=0.5,              
70     )
71     
72     # get the response
73     content = response.choices[0].message.content.strip()    
74 
75     # Print the command in a nice way
76     click.echo(
77         click.style(
78             "Output: ", 
79             fg="yellow"
80         ) + content
81     )
82 
83     click.echo()
84 EOF
```

Run the code to start the interactive session:

```
1 python src/app.py
```

## Using the Model in Real-World Applications and Challenges

You can integrate the model into real-world applications. For instance, it can be used to provide mental health advice in a chatbot for web or mobile applications, or in a smart home assistant application. The possibilities are endless.

However, it’s crucial to consider the ethical implications when using the model in real-world applications. For instance, ensure the model is used responsibly and doesn’t provide harmful advice. Also, it’s important to use the model in a way that respects the privacy and confidentiality of the users.

Despite its usefulness, the model isn’t perfect and can provide inaccurate advice. From a functional perspective, a user might face challenges as the model might not be able to handle a full conversation. For instance, it might struggle with conversations requiring multiple turns or additional information from the user. This is because the model is designed to provide a single response to a single input.

The following example illustrates the model’s limitations in handling interactive conversations:

```
 1 Input: (type 'exit' to quit):  Hello there. What are the symptoms of depression?
 2 Output: Depression can manifest differently in individuals, but some common symptoms\
 3  include:
 4 
 5 1\. Persistent feelings of sadness, emptiness, or hopelessness.
 6 2\. Loss of interest or pleasure in activities once enjoyed.
 7 3\. Changes in appetite or weight (significant increase or decrease).
 8 4\. Insomnia or excessive sleeping.
 9 5\. Fatigue or loss of energy.
10 6\. Feelings of guilt, worthlessness, or helplessness.
11 7\. Difficulty concentrating, making decisions, or remembering things.
12 8\. Restlessness or irritability.
13 9\. Physical symptoms like headaches, stomachaches, or body aches without a clear med\
14 ical cause.
15 10\. ...etc
16 
17 Input: (type 'exit' to quit): Can you tell me more about the first point?
18 Output: Of course! The first point refers to my purpose as an AI Mental Health Coach\
19 . As an AI, I am here to support you through your mental health journey by providing\
20  empathy, understanding, and insights into managing emotional and psychological chal\
21 lenges. I am programmed to offer general advice, coping strategies, and information \
22 on mental health topics. While I can provide emotional support, it's important to re\
23 member that I am not a substitute for professional therapy or counseling. If you're \
24 experiencing severe distress or crisis situations, it's best to seek help from a qua\
25 lified mental health professional.
26 
27 Confidentiality is crucial in our interactions. Rest assured that any information yo\
28 u share with me will be kept confidential and won't be shared with anyone else.
29 
30 Is there anything specific you'd like assistance with or any particular topic you'd \
31 like to discuss further?
```

As you can see, the model is unable to provide a response to the second question that is relevant to the first question and the overall context of the conversation. This is a limitation of the model that you should be aware of when using it in real-world applications.

In the next chapter, we will explore some solutions.

# Context & Memory: Making AI More Real

## The Problem: No Memory

GPT is a generative text model, meaning it produces new text by predicting what comes next based on the user’s input. The model was trained on a large corpus of text, including books, articles, and websites, and it used this data to learn patterns and relationships between words and phrases.

By default, the model has no memory when you initiate a conversation with it. This means each input is treated independently, without any context or information carried over from the previous user prompts. While this may not be ideal for human-friendly interactions, it allows the model to generate more diverse and less repetitive text.

In some cases, carrying over context is useful and necessary. Techniques like fine-tuning on a specific topic can improve the quality of outputs, but they are not always efficient, as the conversation can switch to a different topic at any time.

Let’s experiment with different approaches.

## No Context = Chaos of Randomness and Confusion

Let’s start by building a simple chatbot. Initially, we are going to initiate a discussion as our goal is to compare the outputs of the model now and later when we carry over the context.

```
 1 cat << 'EOF' > src/app.py
 2 from api import client
 3 import click
 4 
 5 model = "gpt-3.5-turbo"
 6 system_prompt = "You are helpful assistant."
 7 
 8 base_messages = [
 9     {
10         "role": "system",
11         "content": system_prompt
12     }
13 ]
14 
15 while True:
16     messages = base_messages.copy()
17 
18     # read the user input
19     request = input(
20       click.style(
21         "Input: (type 'exit' to quit): ", 
22         fg="green"
23       )
24     )
25     
26     if request.lower() in ["exit", "quit"]:
27         break    
28 
29     # add the user input to the messages
30     messages.append(
31         {
32             "role": "user",
33             "content": f"{request}"
34         }
35     )
36 
37     # send the messages to the API
38     response = client.chat.completions.create(
39         model=model,
40         messages=messages,                  
41     )
42     
43     # get the response
44     content = response.choices[0].message.content.strip()    
45 
46     # Print the command in a nice way
47     click.echo(
48         click.style(
49             "Output: ", 
50             fg="yellow"
51         ) + content
52     )
53 
54     click.echo()
55 EOF
```

Run the code:

```
1 python src/app.py
```

The following test shows that by default, the chat agent we built doesn’t have any memory:

```
 1 Input: (type 'exit' to quit): Hey!
 2 Output: Hello! How can I assist you today?
 3 
 4 Input: (type 'exit' to quit): My cat is black.
 5 Output: That's interesting! Black cats are often associated with mystery and superst\
 6 ition. What else can you share about your cat?
 7 
 8 Input: (type 'exit' to quit): Why?                      
 9 Output: Why what? Can you please provide more context or specify your question?
10 
11 Input: (type 'exit' to quit): I was talking about the cat!
12 Output: Oh, I apologize for the confusion. What would you like to talk about in rega\
13 rd to the cat? Please provide more specific information or ask a question.
14 
15 Input: (type 'exit' to quit): The color!
16 Output: Color is a visual perception that results from the interaction of light with\
17  objects. It is the specific wavelengths of light that are reflected, transmitted, o\
18 r absorbed by an object that determine its color. The human eye has different types \
19 of color receptors called cones, which are sensitive to different ranges of waveleng\
20 ths. This allows us to perceive a broad spectrum of colors.
```

Regular interaction with the chatbot reveals that the model doesn’t retain memory of previous prompts. As a result, the model may either misunderstand the user, requiring more context, or provide a random response unrelated to the discussion.

## History = Context

The concept is straightforward. It works by creating a history variable where we store the user’s request and the text generated by the model. When the user poses a new question, the history is inserted before the new question. This ensures that a prompt always includes the history of the discussion so far.

Let’s modify the previous code to include the history:

```
 1 cat << 'EOF' > src/app.py
 2 from api import client
 3 import click
 4 
 5 model = "gpt-3.5-turbo"
 6 system_prompt = "You are helpful assistant."
 7 
 8 history = [
 9     {
10         "role": "system",
11         "content": system_prompt
12     }
13 ]
14 
15 while True:    
16 
17     # read the user input
18     request = input(
19       click.style(
20         "Input: (type 'exit' to quit): ", 
21         fg="green"
22       )
23     )
24     
25     if request.lower() in ["exit", "quit"]:
26         break    
27 
28     # Add the message to the history
29     history.append(
30         {
31             "role": "user",
32             "content": f"{request}"
33         }
34     )
35 
36     # send the messages to the API
37     response = client.chat.completions.create(
38         model=model,
39         messages=history,
40     )
41     
42     # get the response
43     content = response.choices[0].message.content.strip() 
44 
45     # Debug: print the history
46     click.echo(
47         click.style(
48             "History: ", 
49             fg="blue"
50         ) + str(history)
51     )   
52 
53     # Print the command in a nice way
54     click.echo(
55         click.style(
56             "Output: ", 
57             fg="yellow"
58         ) + content
59     )
60 
61     # add the the response to the history
62     history.append(
63         {
64             "role": "assistant",
65             "content": f"{content}"
66         }
67     )
68 
69     click.echo()
70 EOF
```

This is what the same discussion looks like with the history:

```
 1 Input: (type 'exit' to quit): Hi there.
 2 History: [{'role': 'system', 'content': 'You are helpful assistant.'}, {'role': 'use\
 3 r', 'content': 'Hi there.'}]
 4 Output: Hello! How can I assist you today?
 5 
 6 Input: (type 'exit' to quit): My cat is black!
 7 History: [{'role': 'system', 'content': 'You are helpful assistant.'}, {'role': 'use\
 8 r', 'content': 'Hi there.'}, {'role': 'assistant', 'content': 'Hello! How can I assi\
 9 st you today?'}, {'role': 'user', 'content': 'My cat is black!'}]
10 Output: That's interesting! Black cats can be quite beautiful. Is there anything spe\
11 cific you'd like to know or discuss about your black cat?
12 
13 Input: (type 'exit' to quit): Yes.
14 History: [{'role': 'system', 'content': 'You are helpful assistant.'}, {'role': 'use\
15 r', 'content': 'Hi there.'}, {'role': 'assistant', 'content': 'Hello! How can I assi\
16 st you today?'}, {'role': 'user', 'content': 'My cat is black!'}, {'role': 'assistan\
17 t', 'content': "That's interesting! Black cats can be quite beautiful. Is there anyt\
18 hing specific you'd like to know or discuss about your black cat?"}, {'role': 'user'\
19 , 'content': 'Yes.'}]
20 Output: Sure, what would you like to know or discuss about your black cat? I'm here \
21 to help!
```

When the user asked the question “why?”, the model was able to understand the context and provide a relevant response.

## The Problem with Carrying Over History

With long discussions, the user prompt will be longer since it will always be added to the history until it reaches the maximum number of tokens allowed by the OpenAI API. This depends on the model you are using, but in all cases, there is a limit.

The second problem here is the cost. You are charged by tokens, so the more tokens you add to the history, the more you will be charged since history is included in the prompt and sent to the API.

One solution to this problem is to only store the most recent prompts and answers. This is what we are going to see in the next section.

## Last In First Out (LIFO) Memory

I’m not sure if this approach has a technical name, but I call it “last in first out” because the idea behind it is simple:

*   Users always initiate discussions with a context.
*   The context evolves and so does the discussion.
*   Users will most likely include the context in the latest 2 to 5 prompts.

Based on this, we could assume that a better approach is to only store the most recent prompts.

Here’s how it works in a nutshell:

*   The history is stored in a file.
*   When the user enters a prompt, the program reads the last N prompts from the history and sends them to the API with the user’s prompt.
*   The program then saves the user’s prompt and the response to the history file.
*   The history file is updated with the latest prompts and responses.
*   The program reads the last N prompts from the history and sends them to the API with the user’s prompt, and so on.

Let’s take a look at the code:

```
 1 cat << 'EOF' > src/app.py
  2 from api import client
  3 import click, json
  4 
  5 # define the length of the history to consider
  6 n = 2
  7 model = "gpt-3.5-turbo"
  8 system_prompt = "You are helpful assistant."
  9 
 10 global_context = [
 11     {
 12         "role": "system",
 13         "content": system_prompt
 14     }
 15 ]
 16 
 17 # Define the file path
 18 hitory_file_path = 'context.txt'
 19 
 20 # Open the file in 'w' mode 
 21 # and close it immediately
 22 with open(hitory_file_path, 'w') as file:
 23     pass
 24 
 25 def save_history_to_file(history):
 26     """
 27     Save the history of interactions 
 28     to a file.
 29     """
 30     with open(hitory_file_path, "w") as f:
 31         # Use json to store history 
 32         # as a JSON string        
 33         f.write(json.dumps(history))
 34 
 35 def load_history_from_file():
 36     """
 37     Load the history from a file.
 38     """
 39     with open(hitory_file_path, "r") as f:
 40         import json
 41         try:
 42             history = json.loads(f.read())
 43             # Return the last n items
 44             return history[-n:]
 45         # In case the file is empty or 
 46         # corrupted
 47         except json.JSONDecodeError:
 48             return []
 49 
 50 full_history = []
 51 while True:    
 52     # read the user input
 53     request = input(
 54       click.style(
 55         "Input: (type 'exit' to quit): ", 
 56         fg="green"
 57       )
 58     )
 59     
 60     if request.lower() in ["exit", "quit"]:
 61         break    
 62 
 63     # Add the message to the history
 64     history = {
 65             "role": "user",
 66             "content": request
 67     }
 68     
 69 
 70     # Load the history from the file 
 71     # and append the new messages
 72     full_history = load_history_from_file()
 73     full_history.append(history)
 74     messages = global_context + full_history
 75     # Send the messages to the API
 76     response = client.chat.completions.create(
 77         model=model,
 78         messages=messages,
 79         max_tokens=150,
 80         temperature=0.7,
 81     )
 82 
 83     # Debug: print the history    
 84     click.echo(
 85         click.style("History: ", fg="blue") + \
 86         str(json.dumps(
 87             messages, 
 88             indent=4
 89             )
 90         )
 91     )
 92     
 93     # Get the response
 94     content = response.choices[0].message.content.strip() 
 95 
 96     # Print the command in a nice way
 97     click.echo(
 98         click.style(
 99             "Output: ", 
100             fg="yellow"
101         ) + content
102     )
103 
104     # Add the response to the history
105     full_history.append(
106         {
107             "role": "assistant",
108             "content": content
109         }
110     )
111 
112     # Save the history to a file
113     save_history_to_file(full_history)
114 EOF
```

When you run the code, you will notice that the history is updated with the latest prompts and responses. The history is then used to send the latest N prompts to the API.

```
1 python src/app.py
```

In the example above, the history is updated with the latest prompts and responses from a file. Note that you can use any data store to save the history (database, cache, etc.).

## The Problem with Last in First out Memory

The approach I’ve termed “Last In, First Out Memory” may falter when a discussion becomes highly complex, requiring the user to switch between different contexts. In such instances, the approach may fail to provide the necessary context as it only retains the most recent prompts. This could lead to user confusion and frustration, which is not conducive to user-friendly interactions.

For instance, if N equals x, where x is a relatively small number, the model will only consider the last x prompts and responses. This means that if the discussion extends beyond x prompts, the model will not be able to provide the necessary context. Conversely, if N equals y, where y is a relatively large number, the model will consider a substantial number of prompts and responses, which could be resource-intensive.

In the next section, we will examine a more sophisticated approach that addresses the limitations of the Last In, First Out Memory.

## Selective Context

The solution suggested in this part will work as follows:

*   An initial prompt is saved to a text file.
*   The user enters a prompt that depends on a context.
*   The program creates embeddings for all interactions in the file.
*   The program calculates the cosine similarity between the user’s prompt, its context, and the previous interactions.
*   The program sorts the file by the cosine similarity.
*   The best n interactions are read from the file and sent with the prompt to the user.

We are using a text file here to simplify things, but as previously stated, you can use any data store.

We are going to use an embedding function to create embeddings for the user’s prompt and all interactions in the file, as well as a function to calculate the cosine similarity between the user’s prompt and all interactions in the file. The selection occurs at the level of loading the history from the file.

This is what we need to use as a starting point:

```
 1 embedding_model = "text-embedding-ada-002"
 2 context_window = 5
 3 
 4 def sort_history(history, prompt, context_window):
 5     """
 6     Sort the history of interactions based 
 7     on cosine similarity.
 8     Returns the top context_window segments.
 9     """
10     sorted_history = []
11     for segment in history:        
12         content  = segment['content']
13         preprocessed_content = preprocess_text(content)
14         preprocessed_prompt = preprocess_text(prompt)
15         embedding_model = "text-embedding-ada-002"
16         embedding_content = get_embedding(
17             preprocessed_content, 
18             embedding_model
19         )
20         embedding_prompt = get_embedding(
21             preprocessed_prompt, 
22             embedding_model
23         )
24         similarity = cosine_similarity(
25             embedding_content, 
26             embedding_prompt
27         )
28         sorted_history.append(
29             (segment, similarity)
30         )
31     sorted_history = sorted(
32         sorted_history, 
33         key=lambda x: x[1], 
34         reverse=True
35     )
36     sorted_history = [
37         x[0] for x in sorted_history
38     ]
39     return sorted_history[:context_window]
```

This function sorts the history of interactions based on the cosine similarity between the user’s prompt and the segments in the history. The function first computes the cosine similarity between the user’s prompt and each segment in the history using the `cosine_similarity` function. It then sorts the segments in descending order based on their similarity to the user’s prompt and returns the top `context_window` segments.

The `preprocess_text()` and `get_embedding()` functions were defined previously in this guide. Here they are:

```
 1 # defined in src/api.py
 2 def get_embedding(text, model):
 3     text = text.replace("\n", " ")
 4     return client.embeddings.create(
 5         input = [text], 
 6         model=model
 7     ).data[0].embedding
 8 
 9 # defined in src/utils.py
10 def preprocess_text(text):
11     from nltk.corpus import stopwords
12     from nltk.stem import PorterStemmer
13     from nltk.tokenize import word_tokenize    
14     # Tokenize text
15     tokens = word_tokenize(text)
16 
17     # Convert to lower case
18     tokens = [
19         word.lower() for word in tokens
20     ]
21 
22     # Remove punctuation
23     words = [
24         word for word in tokens if word.isalpha()
25     ]
26 
27     # Filter out stop words
28     stop_words = set(
29         stopwords.words('english')
30     )
31     words = [
32         word for word in words if word not in stop_words
33     ]
34 
35     # Stemming
36     stemmer = PorterStemmer()
37     stemmed_words = [
38         stemmer.stem(word) for word in words
39     ]
40 
41     return ' '.join(stemmed_words)
```

This is the code that calls the `sort_history` function:

```
 1 cat << 'EOF' > src/app.py
  2 from api import client, get_embedding
  3 from utils import preprocess_text, cosine_similarity
  4 import click, json
  5 
  6 context_window = 2
  7 model = "gpt-3.5-turbo"
  8 system_prompt = "You are helpful assistant."
  9 hitory_file_path = 'context.txt'
 10 full_history = []
 11 
 12 global_context = [
 13     {
 14         "role": "system",
 15         "content": system_prompt
 16     }
 17 ]
 18 
 19 # Open the file in 'w' mode 
 20 # and close it immediately
 21 with open(hitory_file_path, 'w') as file:
 22     pass
 23 
 24 def save_history_to_file(history):
 25     """
 26     Save the history of interactions to a file.
 27     """
 28     with open(hitory_file_path, "w") as f:
 29         f.write(json.dumps(history))
 30 
 31 def load_history_from_file():
 32     """
 33     Load the history from a file.
 34     """
 35     with open(hitory_file_path, "r") as f:
 36         import json
 37         try:
 38             history = json.loads(f.read())            
 39             return history
 40         except json.JSONDecodeError:
 41             return []
 42 
 43 def sort_history(history, prompt, context_window):
 44     """
 45     Sort the history of interactions based 
 46     on cosine similarity.
 47     Returns the top context_window segments.
 48     """
 49     sorted_history = []
 50     for segment in history:        
 51         content  = segment['content']
 52         preprocessed_content = preprocess_text(content)
 53         preprocessed_prompt = preprocess_text(prompt)
 54         embedding_model = "text-embedding-ada-002"
 55         embedding_content = get_embedding(
 56             preprocessed_content, 
 57             embedding_model
 58         )
 59         embedding_prompt = get_embedding(
 60             preprocessed_prompt, 
 61             embedding_model
 62         )
 63         similarity = cosine_similarity(
 64             embedding_content, 
 65             embedding_prompt
 66         )
 67         sorted_history.append(
 68             (segment, similarity)
 69         )
 70     sorted_history = sorted(
 71         sorted_history, 
 72         key=lambda x: x[1], 
 73         reverse=True
 74     )
 75     sorted_history = [
 76         x[0] for x in sorted_history
 77     ]
 78     return sorted_history[:context_window]
 79 
 80 while True:    
 81     # read the user input
 82     request = input(
 83       click.style(
 84         "Input: (type 'exit' to quit): ", 
 85         fg="green"
 86       )
 87     )
 88     
 89     if request.lower() in ["exit", "quit"]:
 90         break    
 91 
 92     # Add the message to the history
 93     user_prompt = {
 94             "role": "user",
 95             "content": request
 96     }
 97     
 98     # Load the history from the file 
 99     # and append the new messages
100     full_history = load_history_from_file()    
101     sorted_history = sort_history(
102         full_history, 
103         request, 
104         context_window
105     )
106     sorted_history.append(user_prompt)
107     messages = global_context + sorted_history
108     # Send the messages to the API
109     response = client.chat.completions.create(
110         model=model,
111         messages=messages,
112         max_tokens=200,
113         temperature=1,
114     )
115 
116     # Debug: print the history    
117     click.echo(
118         click.style(
119             "History: ", 
120             fg="blue"
121         ) + str(json.dumps(messages, indent=4))
122     )
123     
124     # Get the response
125     content = response.choices[0].message.content.strip() 
126 
127     # Print the command in a nice way
128     click.echo(
129         click.style(
130             "Output: ", 
131             fg="yellow"
132         ) + content
133     )
134 
135     # Add the user prompt to the history
136     full_history.append(user_prompt)
137     # Add the response to the history
138     full_history.append(
139         {
140             "role": "assistant",
141             "content": content
142         }
143     )
144 
145     # Save the history to a file
146     save_history_to_file(full_history)
147 EOF
```

When you run the code, you’ll notice that the history updates with the latest prompts and responses. The history is then used to send the most recent N prompts to the API (N = `context_window`).

To start the program:

```
1 python src/app.py
```

Let’s test it using these prompts:

```
1 I have a black cat.
2 I have a white shirt.
3 What's the color of my cat?
4 What's the color of my shirt?
```

This is the result showing each time the carried over selective context:

```
 1 Input: (type 'exit' to quit): I have a black cat.
 2 History: [
 3     {
 4         "role": "system",
 5         "content": "You are helpful assistant."
 6     },
 7     {
 8         "role": "user",
 9         "content": "I have a black cat."
10     }
11 ]
12 Output: That's wonderful! Black cats are often associated with mystery and superstit\
13 ion. They are also believed to bring good luck in many cultures. Do you have any spe\
14 cific questions or concerns related to your black cat? I'm here to help!
15 Input: (type 'exit' to quit): I have a white shirt.
16 History: [
17     {
18         "role": "system",
19         "content": "You are helpful assistant."
20     },
21     {
22         "role": "user",
23         "content": "I have a black cat."
24     },
25     {
26         "role": "assistant",
27         "content": "That's wonderful! Black cats are often associated with mystery a\
28 nd superstition. They are also believed to bring good luck in many cultures. Do you \
29 have any specific questions or concerns related to your black cat? I'm here to help!\
30 "
31     },
32     {
33         "role": "user",
34         "content": "I have a white shirt."
35     }
36 ]
37 Output: Great! A white shirt is a versatile and classic clothing item that can be pa\
38 ired with various bottoms and accessories. It's a fashion staple that can be dressed\
39  up or down for different occasions. Do you have any particular concerns or question\
40 s about caring for or styling your white shirt? Feel free to ask!
41 Input: (type 'exit' to quit): what's the color of my cat?
42 History: [
43     {
44         "role": "system",
45         "content": "You are helpful assistant."
46     },
47     {
48         "role": "user",
49         "content": "I have a black cat."
50     },
51     {
52         "role": "user",
53         "content": "I have a white shirt."
54     },
55     {
56         "role": "user",
57         "content": "what's the color of my cat?"
58     }
59 ]
60 Output: Your cat is black.
61 Input: (type 'exit' to quit): What's the color of my shirt?
62 History: [
63     {
64         "role": "system",
65         "content": "You are helpful assistant."
66     },
67     {
68         "role": "user",
69         "content": "I have a white shirt."
70     },
71     {
72         "role": "user",
73         "content": "what's the color of my cat?"
74     },
75     {
76         "role": "user",
77         "content": "What's the color of my shirt?"
78     }
79 ]
80 Output: You mentioned earlier that you have a white shirt. Therefore, the color of y\
81 our shirt is white.
```

This code selects the most relevant context to the user’s prompt, but it may not be optimized for all use cases. Be mindful when choosing the number of interactions to consider and the algorithm for sorting the history. Potential areas for improvement include:

*   Adopting a more advanced algorithm that carries over the entire segment from the context (user + assistant prompts), not just a part of it.
*   Utilizing a vector database for storing history and performing sorting, instead of using a file.
*   Adjusting the number of interactions to carry over based on the user’s prompt and context.
*   Requesting more than one response from the API and selecting the best one based on context. Embeddings can be reused to compare responses to the context and select the best one.
*   Etc.

# Using Vector Database with OpenAI

## Introduction

In the previous examples, we attempted to make AI more aware of the dialogue context. However, we utilized text files for context storage, which is not the most efficient method. Therefore, we will use a database for context storage, specifically a vector database.

There are numerous popular vector databases, including Faiss, Annoy, Milvus, Weaviate, etc. In this example, we will use Weaviate. Before we begin, let’s understand what a vector database is.

## What is a Vector Database?

A vector database is a type of database designed for storing, indexing, and querying vectors (arrays of numbers representing data in a high-dimensional space). Vectors often come from the transformation of unstructured data, such as images, text, or sound, into a numerical format that can be processed and analyzed by machine learning models, particularly those involving similarity search and nearest neighbor algorithms.

Vector databases are excellent for some AI applications, such as recommendation systems, search engines, and natural language processing where the goal is to find items most similar to a query item based on their vector representations.

Imagine you’re in a vast library full of books, but instead of traditional genres or titles, every book is represented by a unique pattern of stars in the sky. Each pattern (or “vector”) represents the essence of a book - its theme, style, and content - translated into a language of stars that only the library’s magical telescope (the “vector database”) can understand and interpret.

Think of each book in the library as a piece of data (a document, an image, or even a sound clip) in the real world. Converting these books into star patterns is similar to transforming unstructured data into vectors using ML models such as GPT models. Each vector is a numerical representation that captures the essence of the data in a high-dimensional space.

This telescope is special - think of it as the vector database - it can quickly scan the night sky (search through the database) and find patterns similar to the one you’re interested in. When you’re curious about a topic, you describe it to the telescope, and it translates your description into a star pattern.

Let’s say you’re fascinated by stories about dragons. You tell this to the telescope. It creates a star pattern representing “dragon stories” and scans the sky, looking for similar patterns. The patterns closest to your “dragon story” pattern are the books (data) most relevant to your interest. This process is akin to performing a similarity search in a vector database, where the system finds data points (vectors) closest to your query vector.

The goal of this metaphor is to help you visualize the whole concept from embedding data into vectors to querying a vector database.

![](resources/vectordb-metaphor.png)

The metaphor “interpreted” by DALL-E

Here are some real-world examples of how applications use vector databases:

*   **Recommendation Systems**: A vector database can store user preferences and item features as vectors. When a user searches for a product, the system finds the most similar items to recommend.
*   **Voice Recognition**: When you speak to a voice assistant, your speech is converted into a vector. The assistant searches for the best match to understand your commands.
*   **Image Search**: You upload a picture of a car, and the vector database helps you find other images of cars. The system translates the visual characteristics into vectors and compares them to other images that are also represented as vectors in the same database.

Vector databases are fast and efficient at finding the most similar vectors to a query vector. They use specialized indexing structures to efficiently store and query high-dimensional vectors. These structures, such as [k-d trees](https://en.wikipedia.org/wiki/K-d_tree), [HNSW (Hierarchical Navigable Small World) graphs](https://www.youtube.com/watch?v=QvKMwLjdK-s), or quantization-based indexes, help in reducing the dimensionality and speeding up the search for the nearest neighbors.

## Example 1: Using Weaviate to Make Our Model More Context-Aware

In this example, we will create two Docker containers: one for Weaviate and another for our AI model. We will use Docker Compose to manage these containers.

We are building an API with a single endpoint to interact with the user’s request (question). The API will send the question to Weaviate and retrieve the most similar context from Weaviate. Then, it will send the context to the OpenAI API to get the answer. The answer will be sent back to the user, and it will also be stored in Weaviate for future use. The user can see the output of the API in the browser, the terminal, or any other client like Postman.

Start by installing Docker using the following command:

```
1 # Download the installation script
2 curl -fsSL https://get.docker.com \
3 -o get-docker.sh
4 
5 # Run the installation script
6 sh get-docker.sh
```

You can also see the installation instructions for your operating system [here](https://docs.docker.com/engine/install/).

Let’s create a new virtual environment:

```
1 mkvirtualenv vector_db_example
```

Then, let’s create our folder structure:

```
1 mkdir src/vector_db_example
2 mkdir src/vector_db_example/app
3 mkdir src/vector_db_example/weaviate
```

Create the first Dockerfile for the application in the “app” folder:

```
 1 cat << EOF > src/vector_db_example/app/Dockerfile.app
 2 FROM python:3.9-bookworm
 3 WORKDIR /app
 4 COPY requirements.txt requirements.txt
 5 RUN pip install -r requirements.txt
 6 COPY . .
 7 EXPOSE 5000
 8 CMD [
 9     "flask", 
10     "--app", 
11     "app", 
12     "run", 
13     "--host=0.0.0.0", 
14     "--port=5000", 
15     "--debug", 
16     "--reload"
17 ]
18 EOF
```

Create the Dockerfile for Weaviate in the “weaviate” folder:

```
 1 cat << EOF > src/vector_db_example/weaviate/Dockerfile.weaviate
 2 FROM semitechnologies/weaviate:1.23.7
 3 EXPOSE 8080
 4 EXPOSE 50051
 5 CMD [
 6     "--host", 
 7     "0.0.0.0", 
 8     "--port", 
 9     "8080", 
10     "--scheme", 
11     "http"
12 ]
13 EOF
```

This is the Docker Compose file:

```
 1 cat << EOF > src/vector_db_example/docker-compose.yml
 2 ---
 3 version: '3.9'
 4 
 5 services:
 6 
 7   app:
 8     build:
 9       context: app
10       dockerfile: Dockerfile.app
11     env_file:
12       - app/.env
13     ports:
14       - "5000:5000"
15     volumes:
16       - ./app:/app/
17 
18   weaviate:
19     build:
20       context: weaviate
21       dockerfile: Dockerfile.weaviate
22     ports:
23     - 8080:8080
24     - 50051:50051
25     env_file:
26       - weaviate/.env
27 EOF
```

We also need some environment variables for both containers.

Start by exporting your OpenAI API key:

```
1 export OPENAI_API_KEY=your-api-key
```

Create a “.env” file in the “app” folder:

```
1 cat << EOF > src/vector_db_example/app/.env
2 OPENAI_API_KEY=$OPENAI_API_KEY
3 EOF
```

Create a “.env” file in the “weaviate” folder:

```
 1 cat << EOF > src/vector_db_example/weaviate/.env
 2 OPENAI_APIKEY=$OPENAI_API_KEY
 3 # Sets the default number of objects to be returned in a query.
 4 QUERY_DEFAULTS_LIMIT=25
 5 # Allow users to interact with weaviate without auth
 6 AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
 7 # Where should Weaviate Standalone store its data?
 8 PERSISTENCE_DATA_PATH=/var/lib/weaviate
 9 # Default vectorizer module to use
10 DEFAULT_VECTORIZER_MODULE=text2vec-openai
11 # Which modules to enable in the setup?
12 ENABLE_MODULES=text2vec-openai
13 # Hostname of the weaviate instance
14 CLUSTER_HOSTNAME=node1
15 EOF
```

In the above configurations, we have enabled the `text2vec-openai` module in Weaviate. This module allows Weaviate to obtain vectors using the OpenAI API (or Azure OpenAI).

Here is the “requirements.txt” file for the application:

```
 1 cat << EOF > src/vector_db_example/app/requirements.txt
 2 annotated-types==0.6.0
 3 anyio==4.2.0
 4 Authlib==1.3.0
 5 blinker==1.7.0
 6 certifi==2024.2.2
 7 cffi==1.16.0
 8 charset-normalizer==3.3.2
 9 click==8.1.7
10 cryptography==42.0.2
11 distro==1.9.0
12 exceptiongroup==1.2.0
13 flask==3.0.2
14 grpcio==1.60.1
15 grpcio-health-checking==1.60.1
16 grpcio-tools==1.60.1
17 h11==0.14.0
18 httpcore==1.0.2
19 httpx==0.26.0
20 idna==3.6
21 importlib-metadata==7.0.1
22 itsdangerous==2.1.2
23 Jinja2==3.1.3
24 MarkupSafe==2.1.5
25 openai==1.11.1
26 protobuf==4.25.2
27 pycparser==2.21
28 pydantic==2.6.1
29 pydantic-core==2.16.2
30 requests==2.31.0
31 sniffio==1.3.0
32 tqdm==4.66.1
33 typing-extensions==4.9.0
34 urllib3==2.2.0
35 validators==0.22.0
36 weaviate-client==4.4.2
37 werkzeug==3.0.1
38 zipp==3.17.0
39 EOF
```

We installed “weaviate-client”, “openai”, and “flask” in the “requirements.txt” file.

> ℹ️ Flask is a micro web framework written in Python. It’s a great choice for quickly prototyping a web application or a REST API.

We’re going to add our code to the “app” folder in a file named “app.py”.

This is the file tree of the project:

```
1 src/vector_db_example/
2 ├── app
3 │   ├── app.py
4 │   ├── Dockerfile.app
5 │   ├── .env
6 │   └── requirements.txt
7 └── weaviate
8     ├── Dockerfile.weaviate
9     └── .env
```

Let’s start building the central part of the application, the “app.py” file.

When our API receives a query from the user it stores it in a variable called `question` and then builds a dictionary with the query and the role of the query.

```
1 question = request.args.get("q")
2 
3 user_prompt = {
4         "role": "user",
5         "content": question        
6     }
```

Then, we use a function to get the nearest context from Weaviate. This function is called `weaviate_nearest_interactions` and it will be defined later in the code.

```
1 context = weaviate_nearest_interactions(
2     question, 
3     weaviate_certainty,
4     weaviate_limit,
5 )
```

In some cases, the context may be empty or insufficient to obtain a good answer from OpenAI. That’s why we’re going to include the latest interactions between the user and the AI in the context. We’ll use the function `weaviate_lastest_interactions` to get the latest interactions from Weaviate. This function will be defined later in the code.

```
1 latest_interactions = weaviate_lastest_interactions(
2     interactions_limit
3 )
```

We will also merge the two contexts and remove any duplicates.

```
1 global_context = latest_interactions["data"] + context["data"]
2 # Get unique values
3 global_context = [
4     dict(t) for t in {
5         tuple(d.items()) for d in global_context
6         }
7     ]
```

Now, we are going to send the message to OpenAI to get the answer. The message will contain the system prompt (such as “You are a friendly AI”) and the global context.

```
1 response = openai_client.chat.completions.create(
2     model=model,
3     messages=messages,
4     max_tokens=200,
5     temperature=1.2,
6 )
7 
8 content = response.choices[0].message.content.strip()
```

The user prompt and the answer will be stored in Weaviate for future use. We will use the function weaviate_save_data to store the data in Weaviate. This function will be defined later in the code.

```
 1 assistant_prompt = {
 2     "role": "assistant",
 3     "content": content
 4 }
 5 
 6 data = [
 7     user_prompt,
 8     assistant_prompt
 9 ]
10 
11 weaviate_save_data(
12     data
13 )
```

Finally, we will return the response to the user. For debugging purposes, we will also return the global context.

```
1 return {
2     "response": assistant_prompt["content"],
3     "global_context": global_context,
4 }
```

This is the full function that we are going to use in the “app.py” file:

```
 1 @app.route("/ask", methods=["GET"])
 2 def ask():
 3     # Get the question from the user
 4     question = request.args.get("q")
 5 
 6     # Build the user prompt
 7     user_prompt = {
 8             "role": "user",
 9             "content": question        
10         }
11 
12     # Get the nearest context from Weaviate
13     context = weaviate_nearest_interactions(
14         question, 
15         weaviate_certainty,
16         weaviate_limit,
17     )
18 
19     # Get the latest interactions from Weaviate
20     latest_interactions = weaviate_lastest_interactions(
21         interactions_limit
22     )
23 
24     # Merge the two contexts
25     # and get unique values
26     global_context = latest_interactions["data"] + context["data"]    
27     global_context = [
28         dict(t) for t in {
29             tuple(d.items()) for d in global_context
30             }
31         ]
32 
33     # Build the message to send to OpenAI
34     messages = [system_prompt] + global_context + [user_prompt]
35     # Send the message to OpenAI
36     response = openai_client.chat.completions.create(
37         model=model,
38         messages=messages,
39         max_tokens=200,
40         temperature=1.2,
41     )
42 
43     content = response.choices[0].message.content.strip()
44 
45     # Save the user prompt and the answer in Weaviate
46     assistant_prompt = {
47         "role": "assistant",
48         "content": content
49     }
50 
51     data = [
52         user_prompt,
53         assistant_prompt
54     ]
55 
56     weaviate_save_data(
57         data
58     )
59 
60     # Return the response to the user
61     return {
62         "response": assistant_prompt["content"],
63         "global_context": global_context,
64     }
```

Let’s define the functions that we used in the function `ask`.

```
 1 def weaviate_nearest_interactions(query, certainty, limit):
 2     try:
 3         # Get the nearest context from Weaviate
 4         result = weaviate_client.query.get(
 5             class_name=weaviate_class_name,
 6             properties=[
 7                 "role",
 8                 "content"                                
 9             ]
10         ).with_near_text({
11             "concepts": [query],
12             "certainty": certainty
13         }).with_limit(
14             limit
15         ).do()
16         
17         return {
18             "data": result['data']['Get'][weaviate_class_name]
19         }
20 
21     except Exception as e:
22         app.logger.error(f"Error while searching: {e}")     
23 
24 def weaviate_lastest_interactions(limit):
25     try:
26         # Get the latest interactions from Weaviate
27         result = weaviate_client.query.get(
28             class_name=weaviate_class_name,
29             properties=[
30                 "role",
31                 "content"                                
32             ]
33         ).with_limit(
34             limit
35         ).do()
36         
37         return {
38             "data": result['data']['Get'][weaviate_class_name]
39         }
40 
41     except Exception as e:
42         app.logger.error(f"Error while searching: {e}") 
```

A database has a schema, and Weaviate is no different. We need to define the schema for the database:

```
 1 schema = {
 2     "classes": [
 3         {
 4             "class": weaviate_class_name,
 5             "description": "A class to store chat messages",
 6             "properties": [
 7                 {
 8                     "name": "content",
 9                     "description": "The content of the chat message",
10                     "dataType": ["text"],
11                 },
12                 {
13                     "name": "role",
14                     "description": "The role of the message",
15                     "dataType": ["string"],
16                 },
17             ],
18         }
19     ]
20 }
21 
22 def weaviate_create_schema():
23     try:
24         # Create the schema in Weaviate
25         weaviate_client.schema.create(schema)
26         app.logger.info("Schema successfully created.")
27     except Exception as e:
28         app.logger.error(f"Failed to create schema: {e}")
```

When a user starts a session, we should create the schema in Weaviate and delete any previous data. This is why we will define the function `weaviate_delete_data`:

```
1 def weaviate_delete_data():
2     try:
3         weaviate_client.schema.delete_class(
4             class_name=weaviate_class_name
5         )
6         app.logger.info("Data successfully reset.")
7     except Exception as e:
8         app.logger.error(f"Error while deleting class: {e}")
9         return {"error in weaviate_reset": str(e)}, 500
```

`weaviate_class_name` will be defined as a global variable:

```
1 weaviate_class_name = "ChatMessage"
```

Creating a unique name for the class, such as `ChatMessage-{session_id}`, could be a good idea.

When we compile all the code, we end up with the following “app.py” file (create the file by copying the code below):

```
 1 cat << EOF > src/vector_db_example/app/app.py
  2 import weaviate, os
  3 from flask import Flask, request
  4 from openai import OpenAI
  5 
  6 app = Flask(__name__)
  7 
  8 openai_api_key = os.getenv("OPENAI_API_KEY")
  9 system_prompt = "You are a helpful assitant"
 10 system_prompt ={
 11         "role": "system",
 12         "content": system_prompt
 13     }
 14 model = "gpt-3.5-turbo"
 15 weaviate_class_name = "ChatMessage"
 16 weaviate_limit = 10
 17 interactions_limit = 10
 18 weaviate_certainty = 0.5
 19 
 20 openai_client = OpenAI(
 21     api_key=openai_api_key
 22 )
 23 
 24 weaviate_client = weaviate.Client(
 25     url="http://weaviate:8080",
 26     auth_client_secret={
 27         "X-OpenAI-Api-Key": openai_api_key
 28     }
 29 )
 30 
 31 schema = {
 32     "classes": [
 33         {
 34             "class": weaviate_class_name,
 35             "description": 
 36                 "A class to store chat messages",
 37             "properties": [
 38                 {
 39                     "name": "content",
 40                     "description": 
 41                         "The content of the chat message",
 42                     "dataType": ["text"],
 43                 },
 44                 {
 45                     "name": "role",
 46                     "description": 
 47                         "The role of the message",
 48                     "dataType": ["string"],
 49                 },
 50             ],
 51         }
 52     ]
 53 }
 54 
 55 def weaviate_create_schema():
 56     try:
 57         weaviate_client.schema.create(schema)
 58         app.logger.info("Schema successfully created.")
 59     except Exception as e:
 60         app.logger.error(f"Failed to create schema: {e}")
 61 
 62 def weaviate_delete_data():
 63     try:
 64         weaviate_client.schema.delete_class(
 65             class_name=weaviate_class_name
 66         )
 67         app.logger.info("Data successfully reset.")
 68     except Exception as e:
 69         app.logger.error(f"Error while deleting class: {e}")
 70         return {"error in weaviate_reset": str(e)}, 500
 71 
 72 
 73 weaviate_delete_data()
 74 weaviate_create_schema()
 75 
 76 def weaviate_nearest_interactions(query, certainty, limit):
 77     try:
 78         result = weaviate_client.query.get(
 79             class_name=weaviate_class_name,
 80             properties=[
 81                 "role",
 82                 "content"                                
 83             ]
 84         ).with_near_text({
 85             "concepts": [query],
 86             "certainty": certainty
 87         }).with_limit(
 88             limit
 89         ).do()
 90         
 91         return {
 92             "data": result['data']['Get'][weaviate_class_name]
 93         }
 94 
 95     except Exception as e:
 96         app.logger.error(f"Error while searching: {e}")     
 97 
 98 def weaviate_lastest_interactions(limit):
 99     try:
100         result = weaviate_client.query.get(
101             class_name=weaviate_class_name,
102             properties=[
103                 "role",
104                 "content"                                
105             ]
106         ).with_limit(
107             limit
108         ).do()
109         
110         return {
111             "data": result['data']['Get'][weaviate_class_name]
112         }
113 
114     except Exception as e:
115         app.logger.error(f"Error while searching: {e}")                   
116 
117 def weaviate_save_data(data):    
118     weaviate_client.batch.configure(
119         batch_size=100
120     )
121     with weaviate_client.batch as batch:        
122         for _, d in enumerate(data):
123             properties = {
124                 "role": d["role"],
125                 "content": d["content"]                
126             }
127             batch.add_data_object(
128                 properties, 
129                 weaviate_class_name,
130             )
131 
132 @app.route("/ask", methods=["GET"])
133 def ask():
134     question = request.args.get("q")
135 
136     user_prompt = {
137             "role": "user",
138             "content": question        
139         }
140 
141     context = weaviate_nearest_interactions(
142         question, 
143         weaviate_certainty,
144         weaviate_limit,
145     )
146 
147     latest_interactions = weaviate_lastest_interactions(
148         interactions_limit
149     )
150 
151     global_context = latest_interactions["data"] + context["data"]
152     # Get unique values
153     global_context = [
154         dict(t) for t in {
155             tuple(d.items()) for d in global_context
156             }
157         ]
158 
159     messages = [system_prompt] + global_context + [user_prompt]
160     
161     response = openai_client.chat.completions.create(
162         model=model,
163         messages=messages,
164         max_tokens=200,
165         temperature=1.2,
166     )
167 
168     content = response.choices[0].message.content.strip()
169 
170     assistant_prompt = {
171         "role": "assistant",
172         "content": content
173     }
174 
175     data = [
176         user_prompt,
177         assistant_prompt
178     ]
179 
180     weaviate_save_data(
181         data
182     )
183 
184     return {
185         "response": assistant_prompt["content"],
186         "global_context": global_context,
187     }
188 EOF
```

If you want to inspect the content of the database for debugging purposes, you can also add the following function to the “app.py” file:

```
 1 @app.route("/data", methods=["GET"])
 2 def weaviate_get_all_data():
 3     try:
 4         result = weaviate_client.query.get(
 5             class_name=weaviate_class_name,
 6             properties=[
 7                 "role",
 8                 "content"                                
 9             ]
10         ).do()
11 
12         return {
13             "data": result['data']['Get'][weaviate_class_name]
14         }
15 
16     except Exception as e:
17         app.logger.error(f"Error while getting data: {e}")
18         return {"error in weaviate_data": str(e)}, 500 
```

Now, we need to build the Docker containers and start the application. We can do this by running the following commands:

```
1 cd src/vector_db_example
2 docker-compose up --build
```

You can access the API in the browser at `http://localhost:5000/ask?q=<your-question>`.

This is a good example to start with:

```
1 # I have a cat
2 curl http://127.0.0.1:5000/ask?q=I%20have%20a%20cat
3 # I have a dog
4 curl http://127.0.0.1:5000/ask?q=I%20have%20a%20dog
5 # How many pets do I have?
6 curl http://127.0.0.1:5000/ask?q=How%20many%20pets%20do%20I%20have%3F
```

This is what the last command’s output will look like:

```
 1 {
 2   "global_context": [
 3     {
 4       "content": "I have a dog",
 5       "role": "user"
 6     },
 7     {
 8       "content": 
 9         "That's wonderful! Cats make great companions. "
10         "Is there anything specific you need help with "
11         "regarding your cat?",
12       "role": "assistant"
13     },
14     {
15       "content": 
16         "That's great! Dogs are wonderful pets too. "
17         "Is there anything specific you need help "
18         "with regarding your dog?",
19       "role": "assistant"
20     },
21     {
22       "content": "I have a cat",
23       "role": "user"
24     }
25   ],
26   "response": 
27     "Based on your previous message, you mentioned "
28     "having a dog. If you have a cat in addition to "
29     "a dog, then you would have two pets."
30 }
```

## Example 2: Using Weaviate and OpenAI in Semantic Search

In this example, we are going to use Weaviate and OpenAI to build a semantic search engine. Weaviate will store the data as well as the vectors representing the data. OpenAI will be used to perform a semantic search through the vectors.

We are going to use a CSV dataset containing articles from Simple English Wikipedia. The dataset is hosted by [OpenAI](https://cdn.openai.com/API/examples/data/vector_database_wikipedia_articles_embedded.zip). Alternatively, you can download the dataset from this GitHub repository [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files).

The CSV file contains the following columns:

*   “id”: the unique identifier of the data entry.
*   “url”: the URL of the Wikipedia page.
*   “title”: the title of the article.
*   “text”: the content of the article.
*   “content_vector”: the vector representation of the content.

Note that the vectorization was done using the OpenAI text-embedding-ada-002 model.

Start by creating a new virtual environment:

```
1 mkvirtualenv vector_db_semantic_search
```

Let’s create a new folder for this example:

```
1 mkdir src/vector_db_semantic_search
2 mkdir -p src/vector_db_semantic_search/app/data
3 mkdir src/vector_db_semantic_search/weaviate
```

Download the dataset, extract it, and save the file under “src/vector_db_semantic_search/app/data/data.csv”.

Alternatively, I recommend downloading a subset of the dataset, as the full dataset is quite large. It will take some time to download, extract, and feed into Weaviate. You can download the subset using the following commands:

```
1 # Download the dataset
2 curl -L \
3 https://raw.githubusercontent.com/\
4 eon01/Openai_GPT_for_Python_Developers_Files/\
5 main/datasets/\
6 vector_database_wikipedia_articles_embedded/data.csv \
7 -o \
8 src/vector_db_semantic_search/app/data/data.csv
```

Everything in the previous application (both Dockerfiles and .env files, as well as the “docker-compose.yml” file and “requirements.txt”) will remain the same. The only thing that will change is the “app.py” file.

In our application, we will need to create the schema:

```
 1 article_class = {
 2     "class": weaviate_class_name,
 3     "description": 
 4         "An article from the Simple English Wikipedia data set",
 5     "vectorizer": "text2vec-openai",
 6     "moduleConfig": {
 7         # Match how OpenAI created the embeddings 
 8         # for the `content` (`text`) field
 9         "text2vec-openai": {
10             "model": "ada",
11             "modelVersion": "002",
12             "type": "text",
13             "vectorizeClassName": False
14         }
15     },
16     "properties": [
17         {
18             "name": "title",
19             "description": "The title of the article",
20             "dataType": ["text"],
21             # Don't vectorize the title
22             "moduleConfig": {"text2vec-openai": {"skip": True}}
23         },
24         {
25             "name": "content",
26             "description": "The content of the article",
27             "dataType": ["text"],
28         }
29     ]
30 }
```

Then import the data into Weaviate using the following function:

```
 1 def weaviate_import_data():
 2     # Counter to show progress on the console
 3     counter = 0
 4     interval = 100
 5     
 6     csv_iterator = pd.read_csv(
 7         'data/data.csv',
 8         usecols=[
 9             'id', 
10             'url', 
11             'title', 
12             'text', 
13             'content_vector'
14         ],
15         # number of rows per chunk
16         chunksize=100,  
17         # limit the number of rows to import
18         nrows=100
19     )   
20     
21     # Configure batch
22     weaviate_client.batch.configure(
23         batch_size=100
24     )
25 
26     with weaviate_client.batch as batch:
27         for chunk in csv_iterator:
28             for _, row in chunk.iterrows():
29 
30                 properties = {
31                     "title": row.title,
32                     "content": row.text,
33                     "url": row.url
34                 }
35 
36                 # Convert the vector from CSV 
37                 # string back to array of floats
38                 vector = ast.literal_eval(
39                     row.content_vector
40                 )
41 
42                 # Add the object to the batch, 
43                 # and set its vector embedding
44                 batch.add_data_object(
45                     properties, 
46                     class_name=weaviate_class_name,
47                     vector=vector
48                 )
49 
50                 # Calculate and display progress
51                 counter += 1
52                 if counter % interval == 0:
53                     app.logger.debug(f"Imported {counter} articles...")
54     app.logger.debug(f"Finished importing {counter} articles.")
```

This is the main route of our API:

```
 1 @app.route("/ask", methods=["GET"])
 2 def ask():
 3     question = request.args.get("q")
 4 
 5     context = weaviate_semantic_search(
 6         question, 
 7     )
 8 
 9     return {
10         "response": context
11     }
```

When the user sends a query to the API, the API forwards the query to Weaviate to retrieve the most similar articles. It then returns the response to the user. This is accomplished using the `weaviate_semantic_search` function.

```
 1 def weaviate_semantic_search(query):
 2     nearText = {
 3         "concepts": [query],
 4     }
 5 
 6     properties = [
 7         "title", 
 8         "content",
 9         "_additional {distance}"
10     ]
11 
12     limit = 2
13 
14     response = weaviate_client.query.get(
15         class_name=weaviate_class_name,
16         properties=properties,
17     ).with_near_text(
18         nearText
19     ).with_limit(
20         limit
21     ).do()
22 
23     result  = response['data']['Get'][weaviate_class_name]
24     return result
```

The function `weaviate_semantic_search()` is designed to perform a semantic search within a Weaviate database using a specified query.

At its core, the function leverages Weaviate’s vector search capabilities to find entries that are semantically related to the input query. By constructing a `nearText` dictionary with the query encapsulated in a list under the `concepts` key, it directs Weaviate to evaluate the semantic closeness of the database entries to the provided query concepts.

The function requests the `title` and `content` properties of the matching entries, along with an additional piece of information labeled `distance`. This `distance` is crucial as it quantifies how close each returned entry is to the query in the vector space, with a lower distance indicating higher similarity.

The use of a `limit` set to 2 constrains the search to return only the top two most relevant entries.

The choice of including `_additional {distance}` in the properties list is particularly interesting, as it provides insight into the semantic search process by revealing the raw distances calculated during the search. This offers a transparent view into why certain entries were considered more relevant than others.

Let’s see the whole “app.py” file. Copy/paste the following code into your terminal to create the “app.py” file:

```
 1 cat << EOF > src/vector_db_semantic_search/app/app.py
  2 import weaviate, os, ast
  3 from flask import Flask, request
  4 from openai import OpenAI
  5 import pandas as pd
  6 
  7 app = Flask(__name__)
  8 
  9 openai_api_key = os.getenv("OPENAI_API_KEY")
 10 model = "gpt-3.5-turbo"
 11 weaviate_class_name = "Article"
 12 
 13 openai_client = OpenAI(
 14     api_key=openai_api_key
 15 )
 16 
 17 weaviate_client = weaviate.Client(
 18     url="http://weaviate:8080",
 19     auth_client_secret={
 20         "X-OpenAI-Api-Key": openai_api_key
 21     }
 22 )
 23 
 24 article_class = {
 25     "class": weaviate_class_name,
 26     "description": 
 27         "An article from the Simple English Wikipedia data set",
 28     "vectorizer": "text2vec-openai",
 29     "moduleConfig": {
 30         # Match how OpenAI created the embeddings 
 31         # for the `content` (`text`) field
 32         "text2vec-openai": {
 33             "model": "ada",
 34             "modelVersion": "002",
 35             "type": "text",
 36             "vectorizeClassName": False
 37         }
 38     },
 39     "properties": [
 40         {
 41             "name": "title",
 42             "description": "The title of the article",
 43             "dataType": ["text"],
 44             # Don't vectorize the title
 45             "moduleConfig": {"text2vec-openai": {"skip": True}}
 46         },
 47         {
 48             "name": "content",
 49             "description": "The content of the article",
 50             "dataType": ["text"],
 51         }
 52     ]
 53 }
 54 
 55 def weaviate_import_data():
 56     counter = 0
 57     interval = 100
 58     
 59     csv_iterator = pd.read_csv(
 60         'data/data.csv',
 61         usecols=[
 62             'id', 
 63             'url', 
 64             'title', 
 65             'text', 
 66             'content_vector'
 67         ],
 68         # number of rows per chunk
 69         chunksize=100,  
 70         # limit the number of rows to import
 71         nrows=100
 72     )   
 73     
 74     # Configure batch
 75     weaviate_client.batch.configure(
 76         batch_size=100
 77     )
 78 
 79     with weaviate_client.batch as batch:
 80         for chunk in csv_iterator:
 81             for _, row in chunk.iterrows():
 82 
 83                 properties = {
 84                     "title": row.title,
 85                     "content": row.text,
 86                     "url": row.url
 87                 }
 88 
 89                 # Convert the vector from CSV 
 90                 # string back to array of floats
 91                 vector = ast.literal_eval(
 92                     row.content_vector
 93                 )
 94 
 95                 # Add the object to the batch, 
 96                 # and set its vector embedding
 97                 batch.add_data_object(
 98                     properties, 
 99                     class_name=weaviate_class_name,
100                     vector=vector
101                 )
102 
103                 # Calculate and display progress
104                 counter += 1
105                 if counter % interval == 0:
106                     app.logger.debug(f"Imported {counter} articles...")
107     app.logger.debug(f"Finished importing {counter} articles.")
108 
109 def weaviate_semantic_search(query):
110     nearText = {
111         "concepts": [query],
112     }
113 
114     properties = [
115         "title", 
116         "content",
117         "_additional {distance}"
118     ]
119 
120     limit = 2
121 
122     response = weaviate_client.query.get(
123         class_name=weaviate_class_name,
124         properties=properties,
125     ).with_near_text(
126         nearText
127     ).with_limit(
128         limit
129     ).do()
130 
131     result  = response['data']['Get'][weaviate_class_name]
132     return result
133     
134 weaviate_client.schema.delete_all()
135 weaviate_import_data()
136 
137 @app.route("/ask", methods=["GET"])
138 def ask():
139     question = request.args.get("q")
140 
141     context = weaviate_semantic_search(
142         question, 
143     )
144 
145     return {
146         "response": context
147     }
148 EOF
```

Now, let’s build the Docker containers and start the application:

```
1 cd src/vector_db_semantic_search
2 docker-compose up --build
```

You can access the API in the browser at `http://localhost:5000/ask?q=<your-question>`. Here are some examples to start with:

```
1 # search query: politics
2 curl http://0.0.0.0:5000/ask?q=politics
3 # search query: science
4 curl http://0.0.0.0:5000/ask?q=science
5 # search query: cats
6 curl http://0.0.0.0:5000/ask?q=cats
```

Each of the above commands will return the most relevant articles from the dataset based on the search query. For example, when you search for “cats”, the API will return the most relevant articles about related topics such as “pets”, “animals”, “zoology”, etc.

## Example 3: Using Weaviate and OpenAI for Generative Search

Generative search is a type of search that generates new content based on the user’s query.

When we search for a term in a search engine, we typically receive a list of results relevant to the query. However, in some instances, we may want to generate new content based on the query. For instance, if we search for “how to make a cake”, we might want to receive a cake recipe instead of a list of websites containing the term “how to make a cake”.

The same principle applies to our example. For instance, when we search the word “cat”, we can generate a new article about cats based on the query “cat” and the returned context. Weaviate will return the most relevant articles based on the query and send a message to OpenAI to generate a new article based on the context.

We will maintain the same Dockerfiles and the application .env file, as well as the “docker-compose.yml” file and “requirements.txt” file. Two things will change in this example:

*   The Weaviate container’s “.env” file.
*   The “app.py” file.

Let’s begin by creating the “.env” file for the Weaviate container:

```
1 cat << EOF > src/vector_db_generative_search/weaviate/.env
2 OPENAI_APIKEY=$OPENAI_API_KEY
3 QUERY_DEFAULTS_LIMIT=25
4 AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
5 PERSISTENCE_DATA_PATH=/var/lib/weaviate
6 DEFAULT_VECTORIZER_MODULE=text2vec-openai
7 ENABLE_MODULES=text2vec-openai,generative-openai
8 CLUSTER_HOSTNAME=node1
9 EOF
```

As you can observe, we’ve added “generative-openai” to the `ENABLE_MODULES` variable. This action enables the generative module in Weaviate.

The “app.py” file won’t be much different from the previous example. We will simply add a new call to generate fresh content based on the context returned by Weaviate and a prompt.

For instance, if we wish for OpenAI to rewrite a returned article in the style of Shakespeare, we can utilize the following code:

```
 1 prompt = """Rewrite in the style of Shakespeare:
 2 {content}
 3 """
 4 
 5 def weaviate_semantic_search(query, prompt):
 6     nearText = {
 7         "concepts": [query],
 8     }
 9 
10     properties = [
11         "title", 
12         "content",
13         "_additional {distance}"
14     ]
15 
16     limit = 1
17 
18     response = weaviate_client.query.get(
19         class_name=weaviate_class_name,
20         properties=properties,
21     ).with_generate(
22         single_prompt=prompt
23     ).with_near_text(
24         nearText
25     ).with_limit(
26         limit
27     ).do()
28 
29     result  = response['data']['Get'][weaviate_class_name]
30     return result
```

The prompt can be anything you want. For example, to translate the content into Welsh, you can use the following prompt:

```
1 prompt = """Translate to Welsh:
2 {content}
3 """
```

As you can see, the prompt contains a placeholder for the content (`{content}`). You can add any other text or placeholders to the prompt (like `{title}` or `{url}`) as long as they are present in the context returned by Weaviate.

Let’s view the entire “app.py” file. Create the necessary folders and files (or copy/paste them from the previous example):

```
1 mkdir -p src/vector_db_generative_search/app
2 ..etc
```

Copy/paste the following code into your terminal to create the “app.py” file:

```
 1 cat << 'EOT' > src/vector_db_generative_search/app/app.py
  2 import weaviate, os, ast
  3 from flask import Flask, request
  4 from openai import OpenAI
  5 import pandas as pd
  6 
  7 app = Flask(__name__)
  8 
  9 openai_api_key = os.getenv("OPENAI_API_KEY")
 10 model = "gpt-3.5-turbo"
 11 weaviate_class_name = "Article"
 12 
 13 openai_client = OpenAI(
 14     api_key=openai_api_key
 15 )
 16 
 17 weaviate_client = weaviate.Client(
 18     url="http://weaviate:8080",
 19     auth_client_secret={
 20         "X-OpenAI-Api-Key": openai_api_key
 21     }
 22 )
 23 
 24 article_class = {
 25     "class": weaviate_class_name,
 26     "description": 
 27         "An article from the Simple English Wikipedia data set",
 28     "vectorizer": "text2vec-openai",
 29     "moduleConfig": {
 30         # Match how OpenAI created the embeddings 
 31         # for the `content` (`text`) field
 32         "text2vec-openai": {
 33             "model": "ada",
 34             "modelVersion": "002",
 35             "type": "text",
 36             "vectorizeClassName": False
 37         }
 38     },
 39     "properties": [
 40         {
 41             "name": "title",
 42             "description": "The title of the article",
 43             "dataType": ["text"],
 44             # Don't vectorize the title
 45             "moduleConfig": {"text2vec-openai": {"skip": True}}
 46         },
 47         {
 48             "name": "content",
 49             "description": "The content of the article",
 50             "dataType": ["text"],
 51         }
 52     ]
 53 }
 54 
 55 def weaviate_import_data():
 56     counter = 0
 57     interval = 100
 58     
 59     csv_iterator = pd.read_csv(
 60         'data/data.csv',
 61         usecols=[
 62             'id', 
 63             'url', 
 64             'title', 
 65             'text', 
 66             'content_vector'
 67         ],
 68         # number of rows per chunk
 69         chunksize=100,  
 70         # limit the number of rows to import
 71         nrows=100
 72     )   
 73     
 74     # Configure batch
 75     weaviate_client.batch.configure(
 76         batch_size=100
 77     )
 78 
 79     with weaviate_client.batch as batch:
 80         for chunk in csv_iterator:
 81             for _, row in chunk.iterrows():
 82 
 83                 properties = {
 84                     "title": row.title,
 85                     "content": row.text,
 86                     "url": row.url
 87                 }
 88 
 89                 # Convert the vector from CSV 
 90                 # string back to array of floats
 91                 vector = ast.literal_eval(
 92                     row.content_vector
 93                 )
 94 
 95                 # Add the object to the batch, 
 96                 # and set its vector embedding
 97                 batch.add_data_object(
 98                     properties, 
 99                     class_name=weaviate_class_name,
100                     vector=vector
101                 )
102 
103                 # Calculate and display progress
104                 counter += 1
105                 if counter % interval == 0:
106                     app.logger.debug(f"Imported {counter} articles...")
107     app.logger.debug(f"Finished importing {counter} articles.")
108 
109 def weaviate_semantic_search(query, prompt):
110     nearText = {
111         "concepts": [query],
112     }
113 
114     properties = [
115         "title", 
116         "content",
117         "_additional {distance}"
118     ]
119 
120     limit = 1
121 
122     response = weaviate_client.query.get(
123         class_name=weaviate_class_name,
124         properties=properties,
125     ).with_generate(
126         single_prompt=prompt
127     ).with_near_text(
128         nearText
129     ).with_limit(
130         limit
131     ).do()
132 
133     result  = response['data']['Get'][weaviate_class_name]
134     return result
135     
136 weaviate_client.schema.delete_all()
137 weaviate_import_data()
138 
139 @app.route("/ask", methods=["GET"])
140 def ask():
141     question = request.args.get("q")
142     prompt = """Rewrite in the style of Shakespeare:
143     {content}
144     """
145 
146     context = weaviate_semantic_search(
147         question, 
148         prompt
149     )
150 
151     return {
152         "response": context
153     }
154 EOT
```

Now, you can build the Docker containers and start the application:

```
1 cd src/vector_db_generative_search
2 docker-compose up --build
```

You can access the API in the browser at `http://localhost:5000/ask?q=<your-question>`. Here are some examples to start with:

```
1 # search query: politics
2 curl http://0.0.0.0:5000/ask?q=politics
3 # search query: science
4 curl http://0.0.0.0:5000/ask?q=science
5 # search query: cats
6 curl http://0.0.0.0:5000/ask?q=cats
```

In each of the above commands, the API will return the article rewritten in the style of Shakespeare based on the search query.

We used `limit=1` in the `weaviate_semantic_search` function to return only one article. You can change the limit to return more articles and generate more content based on the context. In this case, you will have multiple responses from OpenAI.

In some cases, we need to get a single response from OpenAI but with multiple inputs (articles in our case). For example, you may want to extract the most important information from multiple articles and generate a new article based on the extracted information. In this case, you can use the `grouped_task` parameter in the `with_generate` function:

```
 1     response = weaviate_client.query.get(
 2         class_name=weaviate_class_name,
 3         properties=properties,
 4     ).with_generate(
 5         grouped_task=prompt
 6     ).with_near_text(
 7         nearText
 8     ).with_limit(
 9         limit
10     ).do()
```

Let’s look at an example where we ask OpenAI to extract the list of topics discussed in a series of articles returned by Weaviate. We will use the following prompt:

```
1 prompt = """Extract the list of topics discussed in these articles:
2 {content}
3 """
```

This is the new code:

```
 1 cat << 'EOT' > src/vector_db_generative_search/app/app.py
  2 import weaviate, os, ast
  3 from flask import Flask, request
  4 from openai import OpenAI
  5 import pandas as pd
  6 
  7 app = Flask(__name__)
  8 
  9 openai_api_key = os.getenv("OPENAI_API_KEY")
 10 model = "gpt-3.5-turbo"
 11 weaviate_class_name = "Article"
 12 
 13 openai_client = OpenAI(
 14     api_key=openai_api_key
 15 )
 16 
 17 weaviate_client = weaviate.Client(
 18     url="http://weaviate:8080",
 19     auth_client_secret={
 20         "X-OpenAI-Api-Key": openai_api_key
 21     }
 22 )
 23 
 24 article_class = {
 25     "class": weaviate_class_name,
 26     "description": 
 27         "An article from the Simple English Wikipedia data set",
 28     "vectorizer": "text2vec-openai",
 29     "moduleConfig": {
 30         # Match how OpenAI created the embeddings 
 31         # for the `content` (`text`) field
 32         "text2vec-openai": {
 33             "model": "ada",
 34             "modelVersion": "002",
 35             "type": "text",
 36             "vectorizeClassName": False
 37         }
 38     },
 39     "properties": [
 40         {
 41             "name": "title",
 42             "description": "The title of the article",
 43             "dataType": ["text"],
 44             # Don't vectorize the title
 45             "moduleConfig": {"text2vec-openai": {"skip": True}}
 46         },
 47         {
 48             "name": "content",
 49             "description": "The content of the article",
 50             "dataType": ["text"],
 51         }
 52     ]
 53 }
 54 
 55 def weaviate_import_data():
 56     counter = 0
 57     interval = 100
 58     
 59     csv_iterator = pd.read_csv(
 60         'data/data.csv',
 61         usecols=[
 62             'id', 
 63             'url', 
 64             'title', 
 65             'text', 
 66             'content_vector'
 67         ],
 68         # number of rows per chunk
 69         chunksize=100,  
 70         # limit the number of rows to import
 71         nrows=100
 72     )   
 73     
 74     # Configure batch
 75     weaviate_client.batch.configure(
 76         batch_size=100
 77     )
 78 
 79     with weaviate_client.batch as batch:
 80         for chunk in csv_iterator:
 81             for _, row in chunk.iterrows():
 82 
 83                 properties = {
 84                     "title": row.title,
 85                     "content": row.text,
 86                     "url": row.url
 87                 }
 88 
 89                 # Convert the vector from CSV 
 90                 # string back to array of floats
 91                 vector = ast.literal_eval(
 92                     row.content_vector
 93                 )
 94 
 95                 # Add the object to the batch, 
 96                 # and set its vector embedding
 97                 batch.add_data_object(
 98                     properties, 
 99                     class_name=weaviate_class_name,
100                     vector=vector
101                 )
102 
103                 # Calculate and display progress
104                 counter += 1
105                 if counter % interval == 0:
106                     app.logger.debug(f"Imported {counter} articles...")
107     app.logger.debug(f"Finished importing {counter} articles.")
108 
109 def weaviate_semantic_search(query, prompt):
110     nearText = {
111         "concepts": [query],
112     }
113 
114     properties = [
115         "title", 
116         "content",
117         "_additional {distance}"
118     ]
119 
120     limit = 3
121 
122     response = weaviate_client.query.get(
123         class_name=weaviate_class_name,
124         properties=properties,
125     ).with_generate(
126         grouped_task=prompt
127     ).with_near_text(
128         nearText
129     ).with_limit(
130         limit
131     ).do()
132 
133     result  = response['data']['Get'][weaviate_class_name]
134     return result
135     
136 weaviate_client.schema.delete_all()
137 weaviate_import_data()
138 
139 @app.route("/ask", methods=["GET"])
140 def ask():
141     question = request.args.get("q")
142     prompt = """Extract the list of topics discussed in these articles:
143     {content}
144     """
145 
146     context = weaviate_semantic_search(
147         question, 
148         prompt
149     )
150 
151     return {
152         "response": context
153     }
154 EOT
```

When searching for the word “animal”, the API will return a list of topics discussed in articles about animals.

Example:

```
 1 {
 2   "response": [
 3     {
 4       "_additional": {
 5         "distance": 0.17569739,
 6         "generate": {
 7           "error": null,
 8           "groupedResult": "The list of topics discussed in these articles are:\n\n1\
 9 . Animals (zoology, palaeontology, cellular respiration, metabolism, cell membranes)\
10 \n2\. Plants (multicellular eukaryotic organisms)\n3\. Grouping animals..."
11         }
12       },
13       "content": "Animals (or Metazoa) are living creatures with many cells...",
14       "title": "Animal"
15     },
16     {
17       "_additional": {
18         "distance": 0.21414834,
19         "generate": null
20       },
21       "content": "A browser is a name given to any animal, usually a herbivorous mam\
22 mal ..",
23       "title": "Browser"
24     },
25     {
26       "_additional": {
27         "distance": 0.22182149,
28         "generate": null
29       },
30       "content": "Being is also a present tense part of to be..",
31       "title": "Being"
32     }
33   ]
34 }
```

Generative search can be useful for building context-aware applications. Here’s an exercise for you: Rebuild the chatbot example discussed previously using generative search. Start with an empty Weaviate collection (class) and store the chat messages in Weaviate.

Use generative search to generate new chat messages based on the context. Use the group task and start with a prompt like this, test it, see the results, test it again, and so on until you achieve the desired results:

```
1 prompt = """You are a helpful assistant. You are having a discussion with a user. Th\
2 is is the context of the discussion:
3 {content}
4 """
```

# Speech Recognition and Translation Using Whisper

## What is Whisper?

Whisper is an ASR system (Automatic Speech Recognition) and a general-purpose speech recognition model trained by OpenAI on 680,000 hours of multilingual and multitask supervised data collected from the web.

OpenAI reports that using a large, varied dataset has increased robustness to accents, background noise, and technical terminology. Furthermore, it has enabled transcription in multiple languages, as well as translation from those languages into English.

These are the supported languages:

Afrikaans, Arabic, Armenian, Azerbaijani, Belarusian, Bosnian, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Marathi, Maori, Nepali, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swahili, Swedish, Tagalog, Tamil, Thai, Turkish, Ukrainian, Urdu, Vietnamese, and Welsh.

The model and inference code were open-sourced by OpenAI and can be found on GitHub.

There are five model sizes, four of which have English-only versions. Each model offers a tradeoff between speed and accuracy. The names of the models, along with their approximate memory requirements and relative speeds, are listed below.

| Size | Parameters | English-only model | Multilingual model | Required VRAM | Relative speed |
| --- | --- | --- | --- | --- | --- |
| tiny | 39 M | tiny.en | tiny | ~1 GB | ~32x |
| base | 74 M | base.en | base | ~1 GB | ~16x |
| small | 244 M | small.en | small | ~2 GB | ~6x |
| medium | 769 M | medium.en | medium | ~5 GB | ~2x |
| large | 1550 M | N/A | large | ~10 GB | 1x |

The performance of Whisper varies greatly depending on the language, the size of the model, the quality of the audio, and the model’s version.

The image below provides a comparative analysis of the performance of the large-v3 and large-v2 models across different languages, based on their Word Error Rates (WERs) and Character Error Rates (CER, highlighted in italics). This evaluation is conducted using data from the [Common Voice 15](https://commonvoice.mozilla.org/en/datasets) and [Fleurs](https://huggingface.co/datasets/google/fleurs) datasets.

![](resources/whisper_comparative.png)

Comparative analysis of the large-v3 and large-v2 models’ performance across different languages

## How to Get Started?

You’ll need to have Python ≥ 3.8 installed. Activate your development environment:

```
1 mkvirtualenv -p python3.9 whisper-learning
```

Then, install Whisper using the following command:

```
1 pip install -U openai-whisper==20231117
```

You also need to install “ffmpeg” on your system:

On Ubuntu or Debian:

```
1 apt update
2 apt install ffmpeg
```

on Arch Linux:

```
1 pacman -S ffmpeg
```

on MacOS using Homebrew:

```
1 brew install ffmpeg
```

on Windows using Chocolatey:

```
1 choco install ffmpeg
```

on Windows using Scoop:

```
1 scoop install ffmpeg
```

Install “setuptools-rust”:

```
1 pip install setuptools-rust==1.8.1
```

Let’s download an audio file containing a speech for testing. You can find many files on [Wikipedia](https://commons.wikimedia.org/wiki/Category:Audio_files_of_speeches).

```
1 # Create a folder
2 mkdir -p src/whisper/audio
3 # Download the audio file
4 wget \
5 https://upload.wikimedia.org/\
6 wikipedia/commons/7/75/\
7 Winston_Churchill_-_Be_Ye_Men_of_Valour.ogg \
8 -O src/whisper/audio/Winston_Church.ogg
```

Then execute the Whisper command using the base model. The model will transcribe the speech into text.

```
1 whisper \
2 src/whisper/audio/Winston_Church.ogg \
3 --model base
```

You can choose another model. The better the model, the more CPU and disk space will be needed.

For example:

```
1 # Using the medium model
2 whisper \
3 src/whisper/audio/Winston_Church.ogg \
4 --model medium
5 
6 # Using the large model
7 whisper \
8 src/whisper/audio/Winston_Church.ogg \
9 --model large
```

In all cases, you should be able to see the text of the speech:

```
 1 [00:00.000 --> 00:07.680]  I speak to you for the first time as Prime Minister [..]
 2 [00:08.320 --> 00:14.880]  of our empire, of our allies, and above all of the [..]
 3 [00:16.640 --> 00:20.240]  A tremendous battle is raging in France and flanders [..]
 4 [00:21.920 --> 00:27.920]  The Germans by a remarkable combination of air bombing [.\
 5 .]
 6 [.....]
 7 [.....]
 8 [.....]
 9 [03:16.400 --> 03:22.000]  of the specialized and mechanized forces of the enemy [..]
10 [03:22.640 --> 03:26.560]  and we know that very heavy losses have been inflicted [.\
11 .]
12 [.....]
13 [.....]
```

## Transcribe and Translate

The model can also translate speech. The audio is transcribed into text and then translated into English.

For example, let’s consider this Russian speech:

```
1 wget \
2 https://upload.wikimedia.org/\
3 wikipedia/commons/1/1a/\
4 Lenin_-_What_Is_Soviet_Power.ogg \
5 -O src/whisper/audio/Lenin.ogg
```

Then execute:

```
1 whisper \
2 src/whisper/audio/Lenin.ogg \
3 --language Russian \
4 --task translate
```

You should be able to view the translation line-by-line.

```
1 [00:00.000 --> 00:02.000]  What is Soviet power?
2 [00:02.000 --> 00:06.000]  What is the essence of this new power,
3 [00:06.000 --> 00:11.000]  which cannot be understood in most countries?
4 [00:11.000 --> 00:15.000]  The essence of it is attracting workers.
5 [00:15.000 --> 00:19.000]  In each country, more and more people stand up
6 [00:19.000 --> 00:22.000]  to the Prime Minister of the State,
7 [00:22.000 --> 00:25.000]  such as other rich or capitalists,
8 [00:25.000 --> 00:29.000]  and now for the first time control the state.
```

There are some parameters you can adjust to enhance both transcription and translation. For example, we can increase the temperature and the number of candidates when sampling to obtain different results.

Here is an example:

```
1 whisper \
2 src/whisper/audio/Lenin.ogg \
3 --language Russian \
4 --task translate \
5 --best_of 20
```

Let’s examine the output. Notice the difference between this translation and the first one.

```
1 [00:00.000 --> 00:06.200]  what Soviet power is, what is the integrity of these new \
2 authorities,
3 [00:06.280 --> 00:11.140]  which cannot, or do not, successfully resolve in a govern\
4 ment?
5 [00:11.540 --> 00:15.540]  The integrity of it attracts its workers,
6 [00:15.660 --> 00:19.260]  the Garze country is getting more and more,
7 [00:19.320 --> 00:25.580]  with the greater state control than other rich or capital\
8 ists.
9 [00:25.680 --> 00:29.020]  This is the first time the ..
```

By default, the temperature is set to 0\. The number of candidates only functions when the temperature is different from 0 and is, by default, 5.

Use the following command to discover the other options of the CLI:

```
1 whisper -h
```

Note that it is possible to use Whisper using the command line interface (CLI), as we did, using the Python SDK, or using the REST API.

## Using Whisper SDK in Python

Let’s use Whisper in a Python script.

```
 1 cat << EOF > src/whisper/whisper_test.py
 2 import whisper
 3 
 4 # Adjust model size as needed 
 5 # (e.g., "tiny", "small", "medium", "large")
 6 model_name = "base"  
 7 
 8 try:
 9     # Load the model
10     model = whisper.load_model(model_name)
11 except Exception as e:
12     print(f"Error loading model '{model_name}': {e}")
13     exit(1)
14 
15 audio_file_path = "src/whisper/audio/Winston_Church.ogg"
16 
17 try:
18     # Transcribe the audio
19     result = model.transcribe(audio_file_path)
20     print(f'The text in video:')
21     print(result['text'])
22 except Exception as e:
23     print(f"Error transcribing file '{audio_file_path}': {e}")
24 EOF
```

Then execute the script:

```
1 python src/whisper/whisper_test.py
```

You should be able to see the text of the speech.

To translate the same text, you can use the following script:

```
 1 cat << EOF > src/whisper/whisper_translate.py
 2 import whisper
 3 
 4 # Adjust model size as needed 
 5 # (e.g., "tiny", "small", "medium", "large")
 6 model_name = "medium"  
 7 
 8 try:
 9     # Load the model
10     model = whisper.load_model(model_name)
11 except Exception as e:
12     print(f"Error loading model '{model_name}': {e}")
13     exit(1)
14 
15 audio_file_path = "src/whisper/audio/Winston_Church.ogg"
16 
17 try:
18     # Transcribe the audio to arabic
19     result = model.transcribe(
20         audio_file_path, 
21         language="ar"
22     )
23     print("Arabic:")
24     print(result)    
25     # Transcribe the audio to chinese
26     result = model.transcribe(
27         audio_file_path, 
28         language="zh"
29     )
30     print("Chinese:")
31     print(result)
32     # ..etc
33 except Exception as e:
34     print(f"Error transcribing audio '{audio_file_path}': {e}")
35 EOF
```

Then execute the script:

```
1 python src/whisper/whisper_translate.py
```

You should be able to see the text of the speech translated into different languages.

## Using OpenAI Speech to Text API

OpenAI also provides a REST API for Whisper. There are two endpoints you can use:

*   One for transcription: You can use it to transcribe audio files into text in multiple languages.
*   One for translation: You can use it to translate and transcribe audio files into English.

OpenAI limits the upload size to 25MB, but this may change in the future. Your audio file should be in one of the following formats: mp3, mp4, mpeg, mpga, m4a, wav, or webm.

### Transcription API

Start by activating your virtual environment where you installed the “openai” SDK:

```
1 workon openaigptforpythondevelopers
```

We already created the “src/api.py” file in one of the previous chapters. We will use it to authenticate with the API. Here is the file content:

```
 1 import os
 2 from openai import OpenAI
 3 
 4 with open("src/.env") as env:
 5     for line in env:
 6         key, value = line.strip().split("=")
 7         os.environ[key] = value
 8 
 9 client = OpenAI(
10     api_key=os.environ['API_KEY'], 
11     organization=os.environ['ORG_ID']
12 )
```

The “.env” file should contain the following:

```
1 API_KEY=sk-...
2 ORG_ID=org-...
```

Here is an example of how to use the transcription API:

```
 1 cat << EOF > src/transcribe.py
 2 # Authenticate
 3 from api import client
 4 import os
 5 
 6 # Define the audio file path
 7 audio_file_path = os.path.abspath(
 8     "src/whisper/audio/Lenin.ogg"
 9 )
10 # Define the model
11 model = "whisper-1"
12 
13 # Open the audio file in binary mode
14 with open(audio_file_path, 'rb') as audio_file:
15     # Transcribe the audio
16     transcript = client.audio.transcriptions.create(
17         model=model,
18         file=audio_file
19     )
20 
21 print(transcript.text)
22 EOF
```

Then execute the script:

```
1 python src/transcribe.py
```

You should be able to view the text of the speech.

Since the file size is limited to 25MB, you might need to divide the audio file into smaller parts and transcribe them separately. It’s recommended not to cut the audio file in the middle of a sentence, as it could impact the quality of the transcription.

### Translation API

The use of the translation API is similar to the transcription API. Here is an example of how to use it:

```
 1 cat << EOF > src/translate.py
 2 # Authenticate
 3 from api import client
 4 import os
 5 
 6 # Define the audio file path
 7 audio_file_path = os.path.abspath(
 8     "src/whisper/audio/Lenin.ogg"
 9 )
10 # Define the model
11 model = "whisper-1"
12 
13 # Open the audio file in binary mode
14 with open(audio_file_path, 'rb') as audio_file:
15     # Transcribe the audio
16     transcript = client.audio.translations.create(
17         model=model,
18         file=audio_file
19     )
20 
21 print(transcript.text)
22 EOF
```

Then execute the script:

```
1 python src/translate.py
```

You should see the text of the speech translated from Russian into English.

## Improving Whisper Transcription

One of the challenges of using Whisper is that it may not always transcribe the audio accurately.

This is especially true when the audio quality is poor. It may also struggle with uncommon words, technical terms, and specialized vocabulary.

Next, we will explore some techniques to improve transcription accuracy.

### Cleaning the Audio

The first thing you can do to improve transcription accuracy is to clean the audio. This involves removing any background noise, echoes, and other sounds that may interfere with speech.

You can use a tool like Audacity to clean the audio. Audacity is a free, open-source, cross-platform audio software that allows you to record and edit audio files. Other options include [noisereduce](https://github.com/timsainb/noisereduce), [librosa](https://github.com/librosa/librosa), [PyDub](https://github.com/jiaaro/pydub), [audiomentations](https://github.com/iver56/audiomentations), and many others.

### Using the Prompt Parameter

A useful feature that can enhance the accuracy of transcription is the ability to provide a prompt. To improve transcription accuracy for uncommon words or acronyms using Whisper, you can use the `prompt` parameter to pass a dictionary with the correct spellings of specialized terms. This approach helps Whisper recognize and accurately transcribe difficult or unusual words by providing it with context or a hint.

Whisper will only process the first 244 tokens of the prompt. The list of specific terms or acronyms (e.g., product SKUs, technical terms) must be relatively short to fit within this limit.

Let’s see an example of how to use the `prompt` parameter. Download this audio quote from the Matrix movie:

```
1 # Create a folder
2 mkdir -p src/whisper/audio
3 
4 # Download the audio file
5 wget \
6 https://github.com/\
7 eon01/Openai_GPT_for_Python_Developers_Files/\
8 raw/main/audio/cypher.mp3 \
9 -O src/whisper/audio/cypher.mp3
```

The content of the audio file is:

```
1 We need an exit. You're not far from Cypher. Cypher?
```

While the true transcription should be “Cypher”, Whisper may transcribe it as “Cipher”.

```
1 We need an exit. You're not far from Cipher. Cipher?
```

To fix this, you can use the `prompt` parameter to provide a hint with the correct spelling of the word.

Then, execute the following script:

```
 1 cat << EOF > src/transcribe_with_prompt.py
 2 # Authenticate
 3 from api import client
 4 import os
 5 
 6 # Define the audio file path
 7 audio_file_path = os.path.abspath(
 8     "src/whisper/audio/cypher.mp3"
 9 )
10 # Define the model
11 model = "whisper-1"
12 
13 # Define the prompt
14 prompt = "Cypher"
15 # Open the audio file in binary mode
16 with open(audio_file_path, 'rb') as audio_file:
17     # Transcribe the audio
18     transcript = client.audio.transcriptions.create(
19         model=model,
20         file=audio_file,
21         prompt=prompt
22     )
23 
24 print(transcript.text)
25 EOF
```

This should return the correct transcription:

```
1 We need an exit. You're not far from Cypher. Cypher?
```

When removing the prompt, the transcription will be:

```
1 We need an exit. You're not far from Cipher. Cipher?
```

It’s important to note that Whisper, like base GPT models, is not trained on instruction-following. You can’t use a prompt to ask it to do something specific, such as “transcribe this audio file and explain its content to a 5-year-old.” You can only use it to provide hints for the transcription.

### Post-Processing the Transcription

Another way to improve transcription accuracy is to post-process the text using a superior completion model. You can use a model like GPT-3 or 4 to correct the transcription.

Here is an example of how to use GPT-3 to correct the transcription:

```
 1 cat << EOF > src/post_process.py
 2 # Authenticate
 3 from api import client
 4 import os
 5 
 6 # Define the audio file path
 7 audio_file_path = os.path.abspath(
 8     "src/whisper/audio/cypher.mp3"
 9 )
10 # Define the model
11 model = "whisper-1"
12 
13 # Open the audio file in binary mode
14 with open(audio_file_path, 'rb') as audio_file:
15     # Transcribe the audio
16     transcript = client.audio.transcriptions.create(
17         model=model,
18         file=audio_file
19     )
20 
21 # Post-process the text using GPT-3
22 system_prompt = """You are a movie specialist. 
23 Your role is to correct the transcription of 
24 the audio file. For example, the word "Cipher" 
25 should be "Cypher"."""
26 # Define the model
27 model = "gpt-3.5-turbo"
28 
29 # Post-process the text
30 response = client.chat.completions.create(
31     model=model,
32     messages=[
33         {
34             "role": "system",
35             "content": system_prompt
36         },
37         {
38             "role": "user",
39             "content": transcript.text
40         }
41     ]
42 )
43 
44 print(response.choices[0].message.content)
45 EOF
```

Then execute the script:

```
1 python src/post_process.py
```

The above code is specific to our audio file and context. You may need to adjust the system prompt and the user message to fit your use case.

# Text-to-Speech with OpenAI TTS Models

OpenAI’s Text-to-Speech (TTS) models, namely TTS-1 and TTS-1-HD, are designed to convert written text into natural-sounding spoken audio.

The TTS-1 model is specifically optimized for real-time text-to-speech applications, offering a balance between performance and speed. This makes it ideal for interactive use cases where immediate vocal feedback is crucial.

On the other hand, the TTS-1-HD variant focuses on delivering higher quality audio output. It is suitable for use cases where clarity, richness, and overall audio fidelity are paramount. This model variant is especially beneficial for content creation, audiobooks, and any application where the quality of the speech synthesis significantly impacts the user experience.

Both models leverage OpenAI’s advanced neural network architectures. They are trained on a diverse dataset of human speech, enabling them to generate natural-sounding audio that closely resembles human speech patterns (nuances, intonation, emotion, etc.).

Let’s start by creating a text file where we will write the text we want to convert into speech. We will then use the OpenAI API to convert the text into speech.

Create a new file called “speech.txt” in the “src/data/tts” directory and write the following text:

```
1 # Create the directory
2 mkdir -p src/data/tts
3 # Create the text file
4 cat << EOF > src/data/tts/speech.txt
5 Hello, Neo - Welcome to the Matrix.
6 EOF
```

Let’s see an example of how to use the OpenAI API to convert text into speech.

```
 1 cat << EOF > src/tts.py
 2 # Authenticate
 3 from api import client
 4 import os
 5 
 6 # Define the path for the text file
 7 text_file_path = os.path.abspath(
 8     "src/data/tts/speech.txt"
 9 )
10 # Define the path for the audio file
11 audio_file_path = os.path.abspath(
12     "src/data/tts/speech.mp3"
13 )
14 
15 # Read the text from the file
16 with open(text_file_path, 'r') as file:
17     text = file.read()
18 
19 # Define the voice model and character
20 voice_model = "tts-1"
21 voice_character = "alloy"
22 
23 # Convert the text into speech
24 response = client.audio.speech.create(
25     model=voice_model,
26     voice=voice_character,
27     input=text
28 )
29 
30 # Save the audio to a file
31 response.stream_to_file(audio_file_path)
32 print(f"Audio saved to {audio_file_path}")
33 EOF
```

To test the other model variant, TTS-1-HD, you can simply change the `voice_model` variable to ‘TTS-1-HD’ in the above code.

The TTS models also support the following voice characters: “alloy”, “echo”, “fable”, “onyx”, “nova”, and “shimmer”.

You can also hear the differences between the voice characters by changing the `voice_character` variable in the above code.

```
 1 cat << EOF > src/tts_all.py
 2 # Authenticate
 3 from api import client
 4 import os
 5 
 6 # Define the path for the text file
 7 text_file_path = os.path.abspath(
 8     "src/data/tts/speech.txt"
 9 )
10 
11 
12 # Read the text from the file
13 with open(text_file_path, 'r') as file:
14     text = file.read()
15 
16 # Define the voice model and character
17 voice_model = "tts-1"
18 voice_characters = [
19     "alloy",
20     "echo",
21     "fable",
22     "onyx",
23     "nova",
24     "shimmer"
25 ]
26 
27 for voice_character in voice_characters:
28     # Define the path for the audio file
29     audio_file_path = os.path.abspath(
30         "src/data/tts/speech_" + voice_character + ".mp3"
31     )
32     # Convert the text into speech
33     response = client.audio.speech.create(
34         model=voice_model,
35         voice=voice_character,
36         input=text
37     )
38 
39     # Save the audio to a file
40     response.stream_to_file(audio_file_path)
41     print(f"Audio saved to {audio_file_path}")
42 EOF
```

TTS models support the following languages: Afrikaans, Arabic, Armenian, Azerbaijani, Belarusian, Bosnian, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Marathi, Maori, Nepali, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swahili, Swedish, Tagalog, Tamil, Thai, Turkish, Ukrainian, Urdu, Vietnamese, and Welsh.

According to OpenAI, you own the rights to the generated audio and can use it for any purpose. However, you are required to inform end users that the audio is generated by AI, not by a real person.

# Autonomous AI-to-AI Discussion Using OpenAI, Weaviate, and AI Avatars

## Generating the Audio Files

This chapter is a recapitulation of the previous ones, where we learned about the following topics:

*   OpenAI’s GPT models.
*   OpenAI’s TTS models.
*   Integrating context and knowledge into a Vector database using the OpenAI API.

The goal here is to construct an autonomous AI-to-AI discussion system using OpenAI’s models and Weaviate. The code snippets we used in the previous chapters will remain the same, except for the API (the Flask “app.py” file).

Here is the file tree structure of the project:

```
 1 .
 2 ├── app
 3 │   ├── app.py
 4 │   ├── Dockerfile.app
 5 │   ├── .env
 6 │   ├── requirements.txt
 7 │   └── static
 8 ├── docker-compose.yaml
 9 └── weaviate
10     ├── Dockerfile.weaviate
11     └── .env
```

The Weaviate “.env” file should enable the “text2vec-openai” and “generative-openai” modules:

```
1 OPENAI_APIKEY=$OPENAI_APIKEY
2 QUERY_DEFAULTS_LIMIT=25
3 AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
4 PERSISTENCE_DATA_PATH=/var/lib/weaviate
5 DEFAULT_VECTORIZER_MODULE=text2vec-openai
6 ENABLE_MODULES=text2vec-openai,generative-openai
7 CLUSTER_HOSTNAME=node1
```

In the “app.py” file, we will begin by defining some variables to store the API keys and other configurations:

```
 1 import weaviate, os
 2 from flask import Flask, session, request
 3 from openai import OpenAI
 4 
 5 app = Flask(__name__)
 6 # Set the secret key to some random bytes. 
 7 # Keep this really secret!
 8 app.secret_key = 'CHANGE_THIS_SECRET_KEY'
 9 # The OpenAI API key
10 openai_api_key = os.getenv("OPENAI_API_KEY")
11 # The OpenAI model to use for the embeddings
12 embedding_model = "text-embedding-3-small"
13 # The class name in Weaviate
14 weaviate_class_name = "Chat"
15 # A counter to keep track of the conversation length
16 counter = 0
17 # The length of the conversation
18 conversation_length = 3
19 # Define the main topic of the conversation
20 topic = "Joe Biden"
21 # The initial message from the user to the assistant
22 initial_prompt = f"Let's talk about this topic {topic}."
23 # The TTS voices for the user and the assistant
24 user_voice = "alloy"
25 assistant_voice = "echo"
26 
27 openai_client = OpenAI(
28     api_key=openai_api_key
29 )
30 
31 weaviate_client = weaviate.Client(
32     url="http://weaviate:8080",
33     auth_client_secret={
34         "X-OpenAI-Api-Key": openai_api_key
35     }
36 )
```

Since the conversation between two instances of OpenAI models should be initiated by the user, we have defined the first prompt (including the main topic) as the initial message from the user to the assistant. The `user_voice` and `assistant_voice` variables are used to define the TTS voices for the user and the assistant.

The conversation should end after a certain number of turns. We have defined the `conversation_length` variable to control the length of the conversation. The `counter` variable is used to keep track of the conversation’s length.

Next, we will define the schema of the Weaviate class:

```
 1 schema = {
 2     "classes": [
 3         {
 4             "class": weaviate_class_name,
 5             "description": "Chat messages",
 6             "vectorizer": "text2vec-openai",
 7             "moduleConfig": {
 8                 # Match how OpenAI created the embeddings 
 9                 # for the `content` (`text`) field
10                 "text2vec-openai": {
11                     "model": embedding_model,
12                     "type": "text",
13                     "vectorizeClassName": False,
14                     "VectorizePropertyName": False
15                 },
16                 "generative-openai": {
17                     "model": "gpt-4",                    
18                     "temperatureProperty": 1.2,
19                     "maxTokensProperty": 100,
20                     "frequencyPenaltyProperty": 2.0,
21                     "presencePenaltyProperty": 2.0,
22                 }                
23             },            
24             "properties": [
25 
26                 {
27                     "name": "role",
28                     "description": "The role",
29                     "dataType": ["string"],
30                     # Don't vectorize the role
31                     "moduleConfig": {
32                         "text2vec-openai": {
33                             "skip": True
34                         }
35                     }
36                 },                
37                 {
38                     "name": "content",
39                     "description": "The content",
40                     "dataType": ["text"],
41                     "moduleConfig": {
42                         "text2vec-openai": {
43                             "skip": False,                            
44                         }
45                     },                    
46                 },
47                 {
48                     "name": "index",
49                     "dataType": ["int"],
50                     "description": "The index",
51                     "moduleConfig": {
52                         "text2vec-openai": {
53                             "skip": True
54                         }
55                     }
56                 }
57             ],
58         }
59     ]
60 }
```

In the above schema, we have defined the `text2vec-openai` and `generative-openai` modules. The `text2vec-openai` module is used to vectorize the `content` field, while the `generative-openai` module is used to generate the response. We will store the role of the message (either “user” or “assistant”) in the `role` field, the content of the message in the `content` field, and the index of the message in the `index` field (the counter).

OpenAI GPT is responsible for generating both the user and the assistant responses.

The end-user will not see that the messages are coming from “user” or “assistant” since we are going to define two characters completely different from the user and the assistant. We are also going to define two different personalities for the user and the assistant. Everything is defined in the prompt.

When the assistant responds to the initial prompt, we include both the response and the context (generated by Weaviate) in the prompt sent to the user. An audio file of the same message is saved in the “static” directory. The message is also stored in Weaviate. The user receives the prompt, which includes the assistant’s message and the context from Weaviate. The user then responds with a message. This process is repeated until the conversation ends.

Here is the code for the main route:

```
 1 @app.route("/chat", methods=["GET"])
  2 def assistant_to_user():
  3     global counter    
  4     role = request.args.get("role")
  5     user_session_key = "user_answer" 
  6     assistant_session_key = "assistant_answer"
  7 
  8   
  9 
 10     if role == "user":
 11         # Get the previous message from the 2nd character      
 12         previous_message = session.get(
 13             assistant_session_key,
 14             initial_prompt
 15         )     
 16         # Define the personality of the 1st character
 17         personality ="""You are Max, a cheerful humorist, 
 18         a master of light-hearted puns and dad jokes with 
 19         a witty twist. Think of Max as a sunny friend who 
 20         finds joy in every situation 
 21         and shares it through family-friendly humor. 
 22         Your goal is to uplift and entertain, 
 23         making everyone feel welcomed with a kind-hearted 
 24         laugh.        
 25         """
 26         # Define the voice of the 1st character
 27         voice = user_voice
 28         # Define the session key of the 1st character
 29         my_session_key = user_session_key
 30         # Define the role of the 1st character
 31         interlocutor_role = "assistant"
 32         
 33     elif role == "assistant":
 34         # Get the previous message from the 1st character
 35         previous_message = session.get(
 36             user_session_key,
 37             initial_prompt
 38         )
 39         # Define the personality of the 2nd character
 40         personality ="""You are Zoe. 
 41         You offer a quirky and edgy sense of humor, 
 42         blending clever quips with a dash of sarcasm. 
 43         You are the adventurous spirit who loves 
 44         wordplay and the absurd, often surprising you 
 45         with a clever twist. Your goal is to entertain 
 46         and engage, making everyone feel included with 
 47         a clever, unexpected laugh.
 48         """
 49         # Define the voice of the 2nd character
 50         voice = assistant_voice
 51         # Define the session key of the 2nd character
 52         my_session_key = assistant_session_key
 53         # Define the role of the 2nd character
 54         interlocutor_role = "user"
 55     else:
 56         # Return an error if the role is invalid
 57         # Role can only be "user" or "assistant"
 58         return {
 59             "error": "Invalid role"
 60         }, 400     
 61 
 62     # Define a shared prompt for both characters
 63     base_prompt = """
 64     You are in the middle of an ongoing conversation.
 65     No need to say "hi" or "hello". 
 66     Then, ask a question or share something interesting.
 67     Don't be boring.         
 68     Stick as much as possible to the topic.
 69     Topic can change but not too abruptly.
 70     When it changes, it should be a smooth transition 
 71     and always related to the main topic:""" +  topic \
 72     + """
 73 
 74     Following text describes the current context:
 75 
 76     {content}
 77     
 78 
 79     This is the last message from the user: 
 80     
 81     """ + previous_message + """
 82     
 83     If the counnter is greater than"""  + \
 84     str(conversation_length)  + """.
 85     Both you and the user should end the conversation.
 86     The counter is now: """ + str(counter)
 87 
 88     # Add the personality to the prompt
 89     prompt = personality + "\n" + base_prompt
 90 
 91     # Save previous_message from the interlocutor 
 92     # to Weaviate before generating the response
 93     if counter == 0:
 94         # Initial data including the initial prompt
 95         interlocutor_data = {
 96             "role": "user",
 97             "content": initial_prompt,
 98             "index": counter,
 99         }
100     else:
101         # Subsequent data
102         interlocutor_data = {
103             "role": interlocutor_role,
104             "content": previous_message,
105             "index": counter
106         }
107 
108     # Save to weaviate function
109     weaviate_save_data(
110         interlocutor_data["role"], 
111         interlocutor_data["content"], 
112         interlocutor_data["index"]
113     )
114     counter += 1  
115 
116     try:        
117         full_result = generate_response(
118             prompt, 
119             previous_message
120         )        
121         result_text = full_result['data']['Get']\
122                  [weaviate_class_name][0]\
123                  ['_additional']['generate']\
124                  ['groupedResult']
125         response_code = 200
126     except Exception as e:
127         app.logger.error(
128             f"An error occurred while getting data: {e}"
129         )
130         full_result = "Error"
131         result_text = "Can you please repeat?"        
132         response_code = 500
133                         
134     # save result_text to the session
135     session[my_session_key] = result_text
136 
137     # text to speech using TTS models
138     destination = os.path.join(
139         "static/", 
140         str(counter) + ".mp3"
141     )
142     text_to_speech(
143         result_text, 
144         voice,
145         destination
146     )
147     
148 
149     return {
150         "result_text": result_text,
151         "result_audio": destination,
152         "full_result": full_result,
153         "interlocutor_data": interlocutor_data,     
154 
155     }, response_code
```

Next, we need to define the functions used in the code above, namely `weaviate_save_data`, `generate_response`, and `text_to_speech`.

Here they are:

```
 1 def weaviate_save_data(
 2         role, 
 3         content, 
 4         index
 5     ):
 6     properties = {
 7         "role": role,
 8         "content": content,
 9         "index": index
10     }
11     weaviate_client.batch.configure(
12         batch_size=10
13     )
14     with weaviate_client.batch as batch:
15         batch.add_data_object(
16             properties, 
17             class_name=weaviate_class_name,
18         )
19 
20 def generate_response(
21         prompt, 
22         previous_message
23     ):
24     nearText = {
25         "concepts": [previous_message],
26     }
27 
28     properties = [
29         "role",
30         "content",
31         "index",
32         "_additional {distance}"
33     ]
34 
35     limit = 5
36 
37     generative = weaviate_client.query.get(
38         class_name=weaviate_class_name,
39         properties=properties,
40     ).with_generate(
41         grouped_task=prompt
42     ).with_near_text(
43         nearText
44     ).with_limit(
45         limit
46     ).do()
47 
48     return generative
49 
50 def text_to_speech(
51         text, 
52         voice, 
53         destination, 
54         model="tts-1"
55     ):
56     response = openai_client.audio.speech.create(
57         model=model,
58         voice=voice,
59         input=text
60     )
61 
62     response.stream_to_file(destination)
```

We also need to define a route that creates the schema and deletes any existing session and data:

```
 1 @app.route("/init", methods=["GET"])
 2 def init():
 3     global counter
 4     # clear the session
 5     session.clear()
 6     weaviate_delete_data()
 7     weaviate_create_schema()
 8 
 9     destination = os.path.join(
10         "static/" 
11         + str(counter) + ".mp3"
12     )
13     text_to_speech(
14         initial_prompt,
15         user_voice,
16         destination
17     )                 
18     return {
19         "status": "initialized"
20     }, 200
```

This function calls two other functions, `weaviate_delete_data` and `weaviate_create_schema`:

```
 1 def weaviate_create_schema():
 2     try:
 3         # Create the schema
 4         weaviate_client.schema.create(schema)
 5         app.logger.debug(
 6             "Schema successfully created."
 7         )
 8     except Exception as e:
 9         app.logger.error(
10             f"Failed to create schema: {e}"
11         )
12 
13 def weaviate_delete_data():
14     try:
15         # Delete the data
16         weaviate_client.schema.delete_class(
17             class_name=weaviate_class_name
18         )
19         app.logger.debug("Data successfully reset.")
20     except Exception as e:
21         app.logger.error(
22             f"An error occurred while deleting class: {e}"
23         )
24         return {
25             "error in weaviate_reset": str(e)
26         }, 500
```

When we combine all the code, we get the following “app.py” file:

```
 1 cat << 'EOT' > src/vector_db_generative_search/app/app.py
  2 import weaviate, os
  3 from flask import Flask, session, request
  4 from openai import OpenAI
  5 
  6 app = Flask(__name__)
  7 # Set the secret key to some random bytes. 
  8 # Keep this really secret!
  9 app.secret_key = 'CHANGE_THIS_SECRET_KEY'
 10 # The OpenAI API key
 11 openai_api_key = os.getenv("OPENAI_API_KEY")
 12 # The OpenAI model to use for the embeddings
 13 embedding_model = "text-embedding-3-small"
 14 # The class name in Weaviate
 15 weaviate_class_name = "Chat"
 16 # A counter to keep track of the conversation length
 17 counter = 0
 18 # The length of the conversation
 19 conversation_length = 3
 20 # Define the main topic of the conversation
 21 topic = "Joe Biden"
 22 # The initial message from the user to the assistant
 23 initial_prompt = f"Let's talk about this topic {topic}."
 24 # The TTS voices for the user and the assistant
 25 user_voice = "alloy"
 26 assistant_voice = "echo"
 27 
 28 openai_client = OpenAI(
 29     api_key=openai_api_key
 30 )
 31 
 32 weaviate_client = weaviate.Client(
 33     url="http://weaviate:8080",
 34     auth_client_secret={
 35         "X-OpenAI-Api-Key": openai_api_key
 36     }
 37 )
 38 
 39 schema = {
 40     "classes": [
 41         {
 42             "class": weaviate_class_name,
 43             "description": "Chat messages",
 44             "vectorizer": "text2vec-openai",
 45             "moduleConfig": {
 46                 # Match how OpenAI created the embeddings 
 47                 # for the `content` (`text`) field
 48                 "text2vec-openai": {
 49                     "model": embedding_model,
 50                     "type": "text",
 51                     "vectorizeClassName": False,
 52                     "VectorizePropertyName": False
 53                 },
 54                 "generative-openai": {
 55                     "model": "gpt-4",                    
 56                     "temperatureProperty": 1.2,
 57                     "maxTokensProperty": 100,
 58                     "frequencyPenaltyProperty": 2.0,
 59                     "presencePenaltyProperty": 2.0,
 60                 }                
 61             },            
 62             "properties": [
 63 
 64                 {
 65                     "name": "role",
 66                     "description": "The role",
 67                     "dataType": ["string"],
 68                     # Don't vectorize the role
 69                     "moduleConfig": {
 70                         "text2vec-openai": {
 71                             "skip": True
 72                         }
 73                     }
 74                 },                
 75                 {
 76                     "name": "content",
 77                     "description": "The content",
 78                     "dataType": ["text"],
 79                     "moduleConfig": {
 80                         "text2vec-openai": {
 81                             "skip": False,                            
 82                         }
 83                     },                    
 84                 },
 85                 {
 86                     "name": "index",
 87                     "dataType": ["int"],
 88                     "description": "The index",
 89                     "moduleConfig": {
 90                         "text2vec-openai": {
 91                             "skip": True
 92                         }
 93                     }
 94                 }
 95             ],
 96         }
 97     ]
 98 }
 99 
100 def weaviate_create_schema():
101     try:
102         # Create the schema
103         weaviate_client.schema.create(schema)
104         app.logger.debug(
105             "Schema successfully created."
106         )
107     except Exception as e:
108         app.logger.error(
109             f"Failed to create schema: {e}"
110         )
111 
112 def weaviate_delete_data():
113     try:
114         # Delete the data
115         weaviate_client.schema.delete_class(
116             class_name=weaviate_class_name
117         )
118         app.logger.debug("Data successfully reset.")
119     except Exception as e:
120         app.logger.error(
121             f"An error occurred while deleting class: {e}"
122         )
123         return {
124             "error in weaviate_reset": str(e)
125         }, 500
126     
127 def weaviate_save_data(
128         role, 
129         content, 
130         index
131     ):
132     properties = {
133         "role": role,
134         "content": content,
135         "index": index
136     }
137     weaviate_client.batch.configure(
138         batch_size=10
139     )
140     with weaviate_client.batch as batch:
141         batch.add_data_object(
142             properties, 
143             class_name=weaviate_class_name,
144         )
145 
146 def generate_response(
147         prompt, 
148         previous_message
149     ):
150     nearText = {
151         "concepts": [previous_message],
152     }
153 
154     properties = [
155         "role",
156         "content",
157         "index",
158         "_additional {distance}"
159     ]
160 
161     limit = 5
162 
163     generative = weaviate_client.query.get(
164         class_name=weaviate_class_name,
165         properties=properties,
166     ).with_generate(
167         grouped_task=prompt
168     ).with_near_text(
169         nearText
170     ).with_limit(
171         limit
172     ).do()
173 
174     return generative
175 
176 def text_to_speech(
177         text, 
178         voice, 
179         destination, 
180         model="tts-1"
181     ):
182     response = openai_client.audio.speech.create(
183         model=model,
184         voice=voice,
185         input=text
186     )
187 
188     response.stream_to_file(destination)
189 
190 @app.route("/init", methods=["GET"])
191 def init():
192     global counter
193     # clear the session
194     session.clear()
195     weaviate_delete_data()
196     weaviate_create_schema()
197 
198     destination = os.path.join(
199         "static/" 
200         + str(counter) + ".mp3"
201     )
202     text_to_speech(
203         initial_prompt,
204         user_voice,
205         destination
206     )                 
207     return {
208         "status": "initialized"
209     }, 200
210 
211 @app.route("/chat", methods=["GET"])
212 def assistant_to_user():
213     global counter    
214     role = request.args.get("role")
215     user_session_key = "user_answer" 
216     assistant_session_key = "assistant_answer"
217 
218   
219 
220     if role == "user":
221         # Get the previous message from the 2nd character      
222         previous_message = session.get(
223             assistant_session_key,
224             initial_prompt
225         )     
226         # Define the personality of the 1st character
227         personality ="""You are Max, a cheerful humorist, 
228         a master of light-hearted puns and dad jokes with 
229         a witty twist. Think of Max as a sunny friend who 
230         finds joy in every situation 
231         and shares it through family-friendly humor. 
232         Your goal is to uplift and entertain, 
233         making everyone feel welcomed with a kind-hearted 
234         laugh.        
235         """
236         # Define the voice of the 1st character
237         voice = user_voice
238         # Define the session key of the 1st character
239         my_session_key = user_session_key
240         # Define the role of the 1st character
241         interlocutor_role = "assistant"
242         
243     elif role == "assistant":
244         # Get the previous message from the 1st character
245         previous_message = session.get(
246             user_session_key,
247             initial_prompt
248         )
249         # Define the personality of the 2nd character
250         personality ="""You are Zoe. 
251         You offer a quirky and edgy sense of humor, 
252         blending clever quips with a dash of sarcasm. 
253         You are the adventurous spirit who loves 
254         wordplay and the absurd, often surprising you 
255         with a clever twist. Your goal is to entertain 
256         and engage, making everyone feel included with 
257         a clever, unexpected laugh.
258         """
259         # Define the voice of the 2nd character
260         voice = assistant_voice
261         # Define the session key of the 2nd character
262         my_session_key = assistant_session_key
263         # Define the role of the 2nd character
264         interlocutor_role = "user"
265     else:
266         # Return an error if the role is invalid
267         # Role can only be "user" or "assistant"
268         return {
269             "error": "Invalid role"
270         }, 400     
271 
272     # Define a shared prompt for both characters
273     base_prompt = """
274     You are in the middle of an ongoing conversation.
275     No need to say "hi" or "hello". 
276     Then, ask a question or share something interesting.
277     Don't be boring.         
278     Stick as much as possible to the topic.
279     Topic can change but not too abruptly.
280     When it changes, it should be a smooth transition 
281     and always related to the main topic:""" +  topic \
282     + """
283 
284     Following text describes the current context:
285 
286     {content}
287     
288 
289     This is the last message from the user: 
290     
291     """ + previous_message + """
292     
293     If the counnter is greater than"""  + \
294     str(conversation_length)  + """.
295     Both you and the user should end the conversation.
296     The counter is now: """ + str(counter)
297 
298     # Add the personality to the prompt
299     prompt = personality + "\n" + base_prompt
300 
301     # Save previous_message from the interlocutor 
302     # to Weaviate before generating the response
303     if counter == 0:
304         # Initial data
305         interlocutor_data = {
306             "role": "user",
307             "content": initial_prompt,
308             "index": counter,
309         }
310     else:
311         # Subsequent data
312         interlocutor_data = {
313             "role": interlocutor_role,
314             "content": previous_message,
315             "index": counter
316         }
317 
318     # Save to weaviate function
319     weaviate_save_data(
320         interlocutor_data["role"], 
321         interlocutor_data["content"], 
322         interlocutor_data["index"]
323     )
324     counter += 1  
325 
326     try:        
327         full_result = generate_response(
328             prompt, 
329             previous_message
330         )        
331         result_text = full_result['data']['Get']\
332                  [weaviate_class_name][0]\
333                  ['_additional']['generate']\
334                  ['groupedResult']
335         response_code = 200
336     except Exception as e:
337         app.logger.error(
338             f"An error occurred while getting data: {e}"
339         )
340         full_result = "Error"
341         result_text = "Can you please repeat?"        
342         response_code = 500
343                         
344     # save result_text to the session
345     session[my_session_key] = result_text
346 
347     # text to speech using TTS models
348     destination = os.path.join(
349         "static/", 
350         str(counter) + ".mp3"
351     )
352     text_to_speech(
353         result_text, 
354         voice,
355         destination
356     )
357     
358 
359     return {
360         "result_text": result_text,
361         "result_audio": destination,
362         "full_result": full_result,
363         "interlocutor_data": interlocutor_data,     
364 
365     }, response_code
366 
367 @app.route("/data", methods=["GET"])
368 def weaviate_get_all_data():
369     try:
370         result = weaviate_client.query.get(
371             class_name=weaviate_class_name,
372             properties=[
373                 "role",
374                 "content",
375                 "index"
376             ]
377         ).do()
378 
379         return {
380             "data": result['data']['Get'][weaviate_class_name]
381         }
382 
383     except Exception as e:
384         app.logger.error(
385             f"An error occurred while getting data: {e}"
386         )
387         return {
388             "error in weaviate_data": str(e)
389         }, 500 
390 EOT
```

The primary topic defined in the code is “Joe Biden”. Feel free to modify it to any topic of your choice. You also have the flexibility to alter the names and personalities of the characters. The voices of the characters can be adjusted as well.

To launch the Flask app and the Weaviate server, execute the following command:

```
1 docker-compose up --build
```

The initial step is to initialize the conversation by invoking the `/init` route:

```
1 curl -X GET http://localhost:5000/init
```

Subsequently, initiate the conversation by calling the `/chat` route:

```
1 curl -X GET http://localhost:5000/chat?role=assistant
```

You should observe the assistant’s response in the terminal. Here’s an example:

```
 1 {
 2   "full_result": {
 3     "data": {
 4       "Get": {
 5         "Chat": [
 6           {
 7             "_additional": {
 8               "distance": 0.077032566,
 9               "generate": {
10                 "error": null,
11                 "groupedResult": "Absolutely, let's dive into the world of Joe Biden\
12 . Did you know that before he became the 46th President of the United States, Biden \
13 was a lifeguard at a pool in his hometown of Wilmington, Delaware? He claims that th\
14 is job helped him to develop a sense of empathy and understanding towards racial dis\
15 crimination. Isn't it fascinating how early life experiences can shape a person's fu\
16 ture? What's your take on this?"
17               }
18             },
19             "content": "Let's talk about this topic Joe Biden.",
20             "index": 0,
21             "role": "user"
22           }
23         ]
24       }
25     }
26   },
27   "interlocutor_data": {
28     "content": "Let's talk about this topic Joe Biden.",
29     "index": 0,
30     "role": "user"
31   },
32   "result_audio": "static/1.mp3",
33   "result_text": "Absolutely, let's dive into the world of Joe Biden. Did you know t\
34 hat before he became the 46th President of the United States, Biden was a lifeguard \
35 at a pool in his hometown of Wilmington, Delaware? He claims that this job helped hi\
36 m to develop a sense of empathy and understanding towards racial discrimination. Isn\
37 't it fascinating how early life experiences can shape a person's future? What's you\
38 r take on this?"
39 }
```

The response’s audio file is stored in the “static” directory.

Next, invoke the `/chat` route again to receive the user’s response:

```
1 curl -X GET http://localhost:5000/chat?role=user
```

Continue this process.

After a certain number of messages, one character will conclude the conversation, followed by the other, marking the end of the conversation. You can now listen to the audio files in the “static” directory to hear the conversation (play the audio files in their natural order: 0.mp3, 1.mp3, 2.mp3, …).

## Using AI Avatar Models

The goal here is to create a talking head that can be used to visualize the conversation and make it more engaging. There are many tools that can be used to create AI avatars, such as [Synthesia](https://www.synthesia.io/), [Rosebud](https://rosebud.ai/), and [RunwayML](https://runwayml.com/). These tools use AI models to generate the facial expressions and lip movements of the avatar. You can integrate with some of these tools using their APIs, and this can be done in the Flask app.

Another choice is using Open Source tools like [SadTalker](https://sadtalker.github.io/) and [DeepFaceLab](https://github.com/iperov/DeepFaceLab) for deepfake videos. In our example, we are going to use SadTalker to create the talking head.

Let’s start by installing the necessary packages.

First of all, create a Python 3.8 virtual environment:

```
1 mkvirtualenv -p python3.8 ai_avatar
```

Then, install the necessary packages:

```
 1 git clone https://github.com/OpenTalker/SadTalker.git
 2 
 3 cd SadTalker 
 4 
 5 pip install \
 6     torch==1.12.1+cu113 \
 7     torchvision==0.13.1+cu113 \
 8     torchaudio==0.12.1 \
 9     --extra-index-url \
10     https://download.pytorch.org/whl/cu113
11 
12 pip install ffmpeg
13 
14 pip install -r requirements.txt
15 
16 bash scripts/download_models.sh
```

If you are using Windows, follow these instructions:

*   Install Python 3.8 and ensure you add it to the system’s PATH.
*   Install Git.
*   Install FFmpeg, following [this tutorial](https://www.wikihow.com/Install-FFmpeg-on-Windows).
*   Download the SadTalker repository by executing `git clone https://github.com/Winfredy/SadTalker.git`.
*   Download the checkpoints and GFPGAN models from [this Google Drive](https://drive.google.com/file/d/1gwWh45pF7aelNP_P78uDJL8Sycep-K7j/view?usp=sharing).
*   Run `start.bat` from Windows Explorer as a regular, non-administrator user, and a [Gradio-powered](https://www.gradio.app/) WebUI demo will start.

I recommend checking the official [SadTalker documentation](https://github.com/OpenTalker/SadTalker) for deeper insights into the installation process.

At this point, the file tree structure of the project should look like this:

```
 1 .
 2 ├── app
 3 │   ├── app.py
 4 │   ├── Dockerfile.app
 5 │   ├── __pycache__
 6 │   ├── requirements.txt
 7 │   └── static
 8 ├── docker-compose.yaml
 9 ├── SadTalker
10 │   ├── app_sadtalker.py
11 │   ├── checkpoints
12 │   ├── cog.yaml
13 │   ├── docs
14 │   ├── examples
15 │   ├── gfpgan
16 │   ├── inference.py
17 │   ├── launcher.py
18 │   ├── LICENSE
19 │   ├── predict.py
20 │   ├── quick_demo.ipynb
21 │   ├── README.md
22 │   ├── req.txt
23 │   ├── requirements3d.txt
24 │   ├── requirements.txt
25 │   ├── results
26 │   ├── scripts
27 │   ├── src
28 │   ├── webui.bat
29 │   └── webui.sh
30 └── weaviate
31     └── Dockerfile.weaviate
```

For the avatars, you can generate two distinct images for the user and the assistant using any online tool. Alternatively, you can copy the images from the “SadTalker” repository. Some images can be found in the “SadTalker/examples/source_image” directory.

For instance:

```
1 # User
2 cp SadTalker/examples/source_image/art_1.png \
3 app/static/user.png
4 
5 # Assistant    
6 cp SadTalker/examples/source_image/art_2.png \
7 app/static/assistant.png
```

Now, you can execute the following command to start creating a video with the first audio file:

```
1 python \
2 SadTalker/inference.py \
3 --driven_audio ../app/static/0.mp3 \
4 --source_image ../app/static/user.png  \
5 --enhancer gfpgan
```

The same process is repeated for the second audio file:

```
1 python \
2 SadTalker/inference.py \
3 --driven_audio ../app/static/1.mp3 \
4 --source_image ../app/static/assistant.png  \
5 --enhancer gfpgan \
6 --result_dir app/static
```

And so forth.

You can automate this using a script (assuming you are using Linux and have 10 audio files):

```
 1 #!/bin/bash
 2 
 3 # Loop for even numbers
 4 for i in {0..10..2}; do
 5     python SadTalker/inference.py \
 6     --driven_audio app/static/$i.mp3 \
 7     --source_image app/static/user.png \
 8     --enhancer gfpgan \
 9     --result_dir app/static
10 done
11 
12 # Loop for odd numbers
13 for i in {1..10..2}; do
14     python SadTalker/inference.py \
15     --driven_audio app/static/$i.mp3 \
16     --source_image app/static/assistant.png \
17     --enhancer gfpgan \
18     --result_dir app/static
19 done
```

The result will be a video file for each audio file, saved in the “static” directory.

## What’s Next?

In this chapter, we learned how to create an autonomous AI-to-AI discussion system using OpenAI’s models and Weaviate. We also learned how to use AI avatars to visualize the conversation and make it more engaging. We used SadTalker to create the talking head, but you can use other tools like Synthesia, Rosebud, or RunwayML. You can also use Open Source tools like SadTalker and DeepFaceLab for deepfake videos.

As a next step, to solidify your understanding and skills, you can implement an AutoGPT application where the user can input a topic, and the application will generate a conversation between more than 2 AI agents where each agent represents a different viewpoint or expert knowledge on the topic. These AI agents could simulate a panel discussion, providing diverse insights, arguments, and perspectives. For instance, in a discussion about climate change, one agent could represent an environmental scientist, another an economist, and a third could be a policy maker. The conversation would evolve based on the input topic, with each AI agent contributing based on its assigned role, leading to a multifaceted exploration of the subject.

# Afterword

Thank you for taking the time to explore the OpenAI ecosystem. I trust that this journey through the cutting-edge frontier of AI/ML, with a focus on the OpenAI API and its accompanying suite of tools and techniques, has been rewarding.

GPT models represent a significant technological shift in our interaction with natural language, marking a real sea change in the development of AI applications.

The unique capabilities of GPT models and their potential applications within the proper AI framework architecture make them an indispensable addition to any toolkit. There’s a possibility that this tool could provide the leverage needed to push the current boundaries of AI.

Stay connected and keep abreast of all the latest developments in the Python and AI/ML ecosystems by joining my developer community at [www.faun.dev/join](http://www.faun.dev/join). Subscribers receive a weekly newsletter, delivering the best curated reads directly to their inbox. These newsletters are compiled from the wisdom shared by experts in the AI and software engineering communities. Don’t miss this opportunity to stay current with the evolving trends in the world of AI and software engineering.

I’m delighted to have you on this journey and look forward to sharing more insights with you. Please feel free to reach out with your testimonials and feedback. I eagerly anticipate hearing from you and engaging in meaningful conversations.