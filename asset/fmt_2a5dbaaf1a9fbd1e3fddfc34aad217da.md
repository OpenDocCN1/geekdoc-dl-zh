
For reference, the full script can be found in `ch9/chaining/naive_chaining_openai.py`.

The naive approach works reasonably well when there are fewer than 5 follow-up prompts. However, as the chain grows, so does the length of the accumulated prompt, leading to increased token usage. For instance, running the preceding script peaked at 1,253 tokens by `prompt_3`, as illustrated in *Figure 9.14*.

![Figure 9.14: prompt_3 with 1,253 tokens](img/supercharged-coding-with-genai-B31534_09_14.png)

Figure 9.14: prompt_3 with 1,253 tokens

As more prompts are added, the total token count increases, which results in higher usage costs and the risk of distracting the LLM from the specific task at hand.

A more efficient alternative for longer chains is a selective history strategy, where only the relevant parts of the interaction are passed along. Instead of including the entire interaction history in each follow-up request, we can simply pass the code generated in response to the first prompt, along with a new system prompt tailored to the next transformation task.

To isolate just the code from the assistant's response, we can use the following utility function:

```
def get_refactor_user_prompt(assistant_output: str) -> str:
    code: str = re.sub(
        r"(.*?)```pypython(.*?)```(.*)", r"\2",
        assistant_output,
        flags=re.DOTALL
    ).strip()
    user_prompt: str = f"""
OLD: {{{{{{ {code} }}}}}}
REFACTORED:
"""
    return user_prompt
```

This extracts the relevant code and formats it into a new user prompt for the next step in the chain.

In contrast to the static system prompt used in the naive approach, we now update the system prompt with each task:

```
prompt_1: str = f"{SURROUND} {SINGLE_TASK}"
prompt_2: str = "You are provided with a Python code enclosed in {{{ FUNCTION }}}. Your task is to add type hints to all variables."
prompt_3: str = "You are provided with a Python code enclosed in {{{ FUNCTION }}}. Your task is to include Google Style docstring."
```

We can then use a `prompts` dictionary to associate each prompt with the appropriate input-generation function, linking `prompt_1` to `get_user_prompt` for the initial implementation, and the subsequent prompts to `get_refactor_user_prompt` for the refactoring steps:

```
prompts: Dict[str, callable] = {
    prompt_1: get_user_prompt,
    prompt_2: get_refactor_user_prompt,
    prompt_3: get_refactor_user_prompt}
```

This allows us to generate the user prompt dynamically for each task using the correct function:

```
for prompt, func in prompts.items():
    completion: ChatCompletion = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": prompt},
            {"role": "user", "content": func(next_input)},
        ],
    )
    next_input: str = completion.choices[0].message.content
```

Notice how each API call now contains only a system prompt and a single user message. This keeps the interaction focused, passing along only what is necessary rather than the full chain of previous prompts and outputs.

For reference, here is a sample output from `prompt_3` using the selective history strategy:

```
def get_gross_returns(net_returns: Dict[str, float]) -> np.ndarray:
    """
    Convert net returns to gross returns. Gross Return is calculated as:
    Gross Return = 1 + Net Return. Args:
        net_returns (Dict[str, float]): 一个字典，键是标识符（例如，资产名称），值是对应的净收益。Returns:
        np.ndarray: 从提供的净收益中派生出的总收益数组。"""
    gross_returns: np.ndarray = np.array([1 + net_return for net_return in net_returns.values()])
    return gross_returns
```

This output mirrors the quality of the naive approach, including type hints and a Google Style docstring. The key difference is efficiency: using selective history, we reduced the token count to just 296, which is less than 25% of the naive approach, as shown in *Figure 9.15*:

![Figure 9.15: Selective history reduces input tokens by over 75%](img/supercharged-coding-with-genai-B31534_09_15.png)

Figure 9.15: Selective history reduces input tokens by over 75%

As chained tasks become more complex, the selective history strategy helps keep prompts short and focused. In later chapters, we will explore additional use cases for chaining across various stages of the **Software Development Life Cycle** (**SDLC**).

In summary, OpenAI API allows both automated execution of chaining and control over prompt history. By including only relevant information, we can reduce costs and help the model concentrate on the specific task at hand.

In the final subsection of this chapter, we will look at how chaining can be applied with GitHub Copilot, where we aim for the initial implementations to already follow the desired formatting.

## Chaining with Copilot

When working with Copilot for code completion tasks, we can also leverage chaining by breaking down the task into smaller steps. For tasks that go beyond the barebones implementation, such as adding docstrings, input validations, logs, and tests, it is best to align with a chained approach. For the chained tasks, we can use the chat interaction mode with Copilot. In later chapters of the book, we will see how to leverage code completion for chained tasks as well.

For example, a chaining flow to extend `get_average_return` with a docstring and input validation might look as follows:

1. **Initial task**: Implement `get_average_return` with CoT.
2. **Chained task 2**: Add docstrings to all functions.
3. **Chained task 3**: Add input validation.

After generating the initial implementation of `get_average_return`, as shown earlier in the chapter, we can proceed to the second chained task, which focuses on adding docstrings to all functions in the file.

In VS Code, we can use Copilot Edits for this task by opening the chat window and selecting **Edit**. We will ensure that the working set includes the current file, `ch9/chaining/get_average_return.py`, and enter the following prompt:

```
Add Google Style docstring to all functions.
```

This prompt will result in suggestions for adding type hints to the variables, as shown in *Figure 9.16*.

![Figure 9.16: Suggested edits to add a docstring](img/supercharged-coding-with-genai-B31534_09_16.png)

Figure 9.16: Suggested edits to add a docstring

Here, we can see that Copilot correctly added a docstring to all functions with our preferred Google Style; for example, in line 26, a correct description of `get_gross_return` was added to the function.

In PyCharm, open GitHub Copilot Chat by clicking the Copilot icon in the bottom menu and selecting **Open GitHub Copilot Chat** or using the *Ctrl* + *Shift* + *C* keyboard shortcut. Enter the following prompt:

```
Add Google Style docstring to all functions.
```

Copilot will suggest the necessary edits, adding a docstring to all functions, as seen in *Figure 9.17*:

![Figure 9.17: Suggested edits to add a docstring using PyCharm](img/supercharged-coding-with-genai-B31534_09_17.png)

Figure 9.17: Suggested edits to add a docstring using PyCharm

In both VS Code and PyCharm, Copilot suggests the appropriate docstring for each function. Later in this book, we will apply chaining along with other prompt engineering techniques to address SDLC tasks. For example, in *Chapter 14*, we will explore how to combine CoT and chaining to profile the runtime and space complexity of our code.

# Summary

In this chapter, we explored how to achieve desirable outcomes from LLMs by effectively applying CoT and chaining for coding tasks with an extended scope.

With CoT prompting, we saw how introducing reasoning steps into our prompts enables the model to handle more nuanced challenges, such as implementing a geometric mean function that supports negative net returns. We used function names as intermediate reasoning steps, while relying on Copilot, ChatGPT, and OpenAI API to fill in the implementation details.
