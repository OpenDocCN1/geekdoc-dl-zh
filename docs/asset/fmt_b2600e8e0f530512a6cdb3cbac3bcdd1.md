
For reference, the output is shown in *Figure 7.18*:

![Figure 7.18: Call parameters for get_manhattan_distance](img/supercharged-coding-with-genai-B31534_07_18.png)

Figure 7.18: Call parameters for `get_manhattan_distance`

In this example, both DataFrames, `df1` and `df2`, have the same shape of five rows and three columns, which makes them appropriate arguments for the function call.

The OpenAI API call is similar, and you can find the full script at `ch7/prompts/openai_debug.py` for later reference.

To conclude, we turn to ChatGPT and OpenAI API when our data requirements are beyond trivial for a quick completion that Copilot might otherwise handle well. Later in the book, we will explore how to build on these data generation methods to create a robust test suite.

### Debugging dependency code

When using ChatGPT or OpenAI API to generate test code for a dependency package, it is important to provide enough context for the model to produce a desirable call. The amount of context required depends on how widely the library is used. For standard packages such as *pandas*, including just the relevant method may be enough. For custom or private repository classes, it is usually best to include the entire class definition.

For example, the `DataFrame` class in pandas is about 12,000 lines long, which is too much to include in a prompt. However, because pandas is highly popular, we can provide only the `_constructor_from_mgr` method and still receive a relevant response.

Below is a sample prompt used with ChatGPT to generate a call to the `_constructor_from_mgr` method:

```
CONTEXT: 给定 Pandas DataFrame 2.2.3 类，你将获得以下内容：

1. 调用包含在{{{ FUNCTION }}}中的 Pandas DataFrame 方法

2. 包含在{{ REQUIREMENTS }}}中的参数要求。任务：生成一个符合数据要求的示例方法调用。FUNCTION: {{{ ... 省略以节省空间 ... }}}

REQUIREMENTS: {{{

1. 5 行

2. 3 列

3. 单元格中的浮点数和整数

}}}

CALL:
```
