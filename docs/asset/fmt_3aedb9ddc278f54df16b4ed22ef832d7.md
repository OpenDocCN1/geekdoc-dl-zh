
# 乘法测验函数

```python
def multiplication_quiz() -> None:
    """
    此函数生成一个包含 1 到 12 之间十种不同随机乘法问题的乘法测验。

    The user is prompted to answer each question. If the user answers correctly, the function prints "Well done!".

    If the user answers incorrectly, the function prints "No.".
    """
    a = random.randint(1, 12)
    b = random.randint(1, 12)
    score = 0

    for _ in range(10):
        question = "What is " + a + " x " + b + "? "
        answer = input(question)
        if answer == a * b:
            print("Well done!")
            score += 1
        else:
            print("No.")
    print(f"Your score is {score} out of 10.")
```

![img/supercharged-coding-with-genai-3.png](img/supercharged-coding-with-genai-3.png)

**Quick tip**: Enhance your coding experience with the **AI Code Explainer** and **Quick Copy** features. Open this book in the next-gen Packt Reader. Click the **Copy** button (**1**) to quickly copy code into your coding environment, or click the **Explain** button (**2**) to get the AI assistant to explain a block of code to you.

![A white background with a black text AI-generated content may be incorrect.](img/supercharged-coding-with-genai-image_%282%29.png)

![img/supercharged-coding-with-genai-4.png](img/supercharged-coding-with-genai-4.png)

**The next-gen Packt Reader** is included for free with the purchase of this book. Scan the QR code OR visit `packtpub.com/unlock`, then use the search bar to find this book by name. Double-check the edition shown to make sure you get the right one.

![A qr code on a white background AI-generated content may be incorrect.](img/supercharged-coding-with-genai-Split-B-PEN-Unlock-QR.png)

The code for the function can be extracted using the `getsource` function:

```python
inspect.getsource(multiplication_quiz)
```

The returned value will be a string containing the function's code as text, as shown here:

```python
'def multiplication_quiz() -> None:\n    """\n    This function generates a multiplication quiz of ten different random multiplication questions between 1 and 12\. ... the rest of the code is omitted for brevity ...'
```

This format is easily interpreted by GenAI applications and **large language models** (**LLMs**), and we will use it to include Python objects and code blocks in our prompts, enclosed within `{{{ }}}`.

Next, we will explore how these objects are integrated into OpenAI prompts using the five S's best practices for crafting precise and effective prompts.

# Crafting precise prompts for OpenAI API

Applying best practices for building a precise prompt with OpenAI API enables us to automate and scale the prompting process while ensuring quality outputs from the underlying LLMs.

We will revisit the five S's best practices, beginning with structuring OpenAI API prompts. We will craft system prompts that incorporate the surrounding context and focus on a single task, enabling the development of reproducible and adaptable templates. Additionally, we will explore how incorporating specific and short instructions helps transform diverse inputs into concise user prompts.

## Structured prompts

To structure prompts for OpenAI API, we use **system prompts** and **user prompts** to separate the surrounding context and single task objective from specific details such as steps, source code, and data. System prompts define the context and task, allowing for reuse across varying details such as different source codes. In later chapters of the book, we will also explore how to integrate **assistant prompts** to achieve even more refined results from our prompts.

In Python, this prompt structure usually includes a variable called `SURROUND` to provide the surrounding context and a variable called `SINGLE_TASK` to specify the task for the model. It may be structured as follows:

```python
SURROUND = " Your surrounding context here "
SINGLE_TASK = " Your task here "

def get_user_prompt(*args, **kwargs) -> str:
    return """
    # your code here
    COMPLETION:
    """

system_prompt = f"{SURROUND}  {SINGLE_TASK}"
user_prompt = get_user_prompt(...)

messages = [
    {"role": "system", "content": "system_prompt"},
    {"role": "user", "content": user_prompt},
]
```

In this structure, the `messages` parameter combines both `system_prompt` and `user_prompt` to form a precise prompt for OpenAI API. `system_prompt` integrates `SURROUND` and `SINGLE_TASK`, while the `get_user_prompt` function provides details such as steps, source code, and object information, concluding with a lead-in cue such as `COMPLETION` to align with `SINGLE_TASK`, as we will discuss in depth throughout this chapter.

Now that we have examined the structure that combines both system prompts and user prompts, let us dive deeper into each, starting with system prompts.

## System prompts with the surrounding context and single task

In OpenAI API, system prompts are used to define the surrounding context and specify a single task. These prompts are designed to be reproducible, accommodating varying supporting data.

For instance, a system prompt might state that the model is provided with a code snippet and tasked with identifying the programming language:

```python
SURROUND = "You will be provided with a code snippet enclosed with {{{ CODE }}}."
SINGLE_TASK = "Your task is to identify the programming language of the provided code snippet."
system_prompt = f"{SURROUND} {SINGLE_TASK}"
```

The `SURROUND` context specifies that the provided data is a code snippet in an unidentified language, while `SINGLE_TASK` clarifies that the expected output should identify the programming language of the code.

In another scenario, the task might involve generating documentation for a Python function where the programming language (Python) and object type (function) are already known. In such cases, this information should be included in the surrounding context to help the model focus on generating the docstring rather than determining the language or object type:

```python
SURROUND = "You will be provided with a Python function enclosed with {{{ FUNCTION }}}."
SINGLE_TASK = "Your task is to generate a Google Style docstring for it."
system_prompt = f"{SURROUND} {SINGLE_TASK}"
```

In this case, `SURROUND` provides context about the Python function, enabling the model to concentrate on the task of generating docstrings, as specified in `SINGLE_TASK`.

## User prompts with specific instructions

To create an effective user prompt for OpenAI API call, we typically define a `get_user_prompt` function that encapsulates the necessary task details along with a lead-in cue to align with the system prompt.

For example, if the task is to identify the programming language from the source code, the function implementation might look like this:

```python
def get_user_prompt(code_source: str) -> str:
    return f"""
    CODE: {{{{{{ {code_source} }}}}}}
    PROGRAMMING LANGUAGE:
    """
```

In the preceding implementation, `{{` in f-strings are used to represent a literal `{`. As a result, `{{{{{{` is required to represent `{{{`. Also, the source code is retrieved as a string, requiring no further conversion.

In a different scenario involving Python objects, such as extracting the docstring for a class method, the source code can be directly obtained from the object. The implementation of `get_user_prompt` in this case might look like this:

```python
def get_user_prompt(func: callable) -> str:
    return f"""
    FUNCTION: {{{{{{ {inspect.getsource(func)} }}}}}}
    DOCSTRING:
    """
```
