
GenAI 应用可能不会建议这种模式，除非我们积极引导它们走向清洁编码实践。如在第*第九章*中介绍，CoT 提示帮助 LLM 通过复杂任务进行推理。我们可以通过使用 CoT 提示并明确编写装饰器调用（例如`@log_function_args`），在实现实际的装饰器函数之前，将模型引导向更好的设计选择。这将导致更清洁、更易于维护的实现。

## 使用装饰器来分离职责

**装饰器**是一种结构化设计模式，它允许在函数调用前后堆叠任务，而不会改变函数的代码。它是一种**闭包**的专用用例，其中函数保留对其相关参数的访问。典型的装饰器实现如下所示：

```py
def sample_decorator(func: callable) -> callable: def wrapper(*args, **kwargs): print("Function is wrapped") return func(*args, **kwargs) return wrapper 
```

常见的用法包括应用`@`注解，如下所示：

```py
@sample_decorator
def foo(*num): return len(nums) 
```

在这里，`sample_decorator`装饰器接受一个函数对象，并返回一个包装函数，该函数接受与原始函数相同的参数，但在执行前会打印`Function is wrapped`。

LLMs can certainly include decorators in their generated code as their training data contains many common decorator implementations. For well-known use cases such as timers, loggers, argument validation, and retry mechanisms, the models can generate decent implementations based on the decorator’s signature when prompted to.

接下来，我们将探讨如何应用逆 CoT 提示来生成所需的实现。

## 装饰器实现的逆 CoT

在*第九章*中，我们探讨了如何定义一个调用低级实现的函数，为 GitHub Copilot 提供强有力的指导。通过逆 CoT，我们采取类似的方法，通过引用尚未定义的函数。我们使用术语*逆*，因为我们希望装饰器在文件中比使用它们的函数出现得更早。为了实现这一点，我们将光标放置在文件较高的位置，允许 Copilot 在现有实现之上生成代码。

作为复习，这里是一个在*第九章*中使用的 CoT 提示示例，用于实现几何平均计算器的变体，其中 Copilot 成功生成了缺失的低级函数：

![图 15.5：GitHub Copilot 驱动的更高层次函数的实现](img/supercharged-coding-with-genai-B31534_15_5.png)

图 15.5：GitHub Copilot 驱动的更高层次函数的实现

在这种方法中，函数被分解为具有命名函数，这些函数故意被调用为未定义。Copilot 理解它的角色是生成这些必要的实现。这种做法使得 Copilot 能够实现缺失的函数，生成结构化和可预测的代码。

我们可以在实现上线功能时应用相同的技巧，通过定义装饰器结构并允许 Copilot 生成实现。只需添加对所需装饰器的调用，我们就可以引导 Copilot 生成相应的实现。例如，在我们的 FizzBuzz 用例中，我们可以在我们的函数上叠加三个监控功能：

1. **验证输入**：定义一个带有参数的装饰器以强制执行输入边界，即`@validate_args_types_and_limits(0, 500)`。
2. **增加全局计数器**：`@increment_counter`。
3. **记录函数调用**：`@log_function_args`。

For reference, here is how stacking these decorators would appear before Copilot generates their implementations:

![图 15.6：逆 CoT 方法](img/supercharged-coding-with-genai-B31534_15_6.png)

图 15.6：逆 CoT 方法

在这里，与 CoT 技术一样，IDE 将正确地将装饰器标记为未定义，并带有红色下划线。在调用装饰器之后，我们将光标移至第 7 行，在第一个装饰器调用之前，按*Enter*三次以为它们的实现留出空间，然后返回第 8 行并输入以下内容：

```py
def l 
```

此提示足以让 Copilot 推断它应该生成第一个装饰器，将`l`解释为`log_function_args`的引用。将光标向上移动并按*Enter*三次就涉及到**逆 CoT**，但非常有效。如图 15.7 所示，此提示使 Copilot 能够生成完整的日志机制实现，包括函数的参数。

![图 15.7：Copilot 的装饰器实现](img/supercharged-coding-with-genai-B31534_15_7.png)

图 15.7：Copilot 的装饰器实现

建议的`log_function_args`实现方式正确地将函数名称和参数作为`info`级别的日志语句记录。

在初始`def l`提示后，按*Enter*键两次就足以让 Copilot 生成下一个装饰器`increment_counter`，如图 15.8 所示：

![图 15.8：Enter 键作为 Copilot 实现下一个装饰器的提示](img/supercharged-coding-with-genai-B31534_15_8.png)

图 15.8：Enter 键作为 Copilot 实现下一个装饰器的提示

*Enter*键作为足够的提示，用于下一个实现。这突出了 Copilot 如何提升我们的工作效率。为了您的参考，以下是 Copilot 建议的`increment_counter`实现方式：

```py
def increment_counter(func): def wrapper(*args, **kwargs): global FIZZBUZZ_COUNTER
        FIZZBUZZ_COUNTER += 1 logger.info(f"Function {func.__name__} called {FIZZBUZZ_COUNTER} times") return func(*args, **kwargs) return wrapper 
```

此装饰器在函数调用之前正确地增加了先前初始化的全局变量`FIZZBUZZ_COUNTER`。如果我们希望在执行后增加它，我们可以使用不同的装饰器调用，例如`@increment_counter_after_call`。

最后，Copilot 建议的参数验证实现方式有效地使用参数化装饰器管理类型检查和值约束。这种类型的装饰器引入了一个额外的闭包层，允许我们指定参数，例如在本例中的最小和最大限制。

通过调用`@validate_args_types_and_limits(0, 500)`，我们为 Copilot 提供了一个清晰的提示，表明需要具有给定约束的参数化装饰器。以下是建议的实现方式：

```py
def validate_args_types_and_limits(min_limit: int, max_limit: int): def decorator(func): def wrapper(limit: int): if not isinstance(limit, int): raise TypeError(f"Argument 'limit' must be of type int, got {type(limit)}") if limit < min_limit or limit > max_limit: raise ValueError(f"Argument 'limit' must be between {min_limit} and {max_limit}, got {limit}") return func(limit) return wrapper return decorator 
```

在这里，参数化装饰器`validate_args_types_and_limits`确保在执行函数之前，参数位于指定的包含范围内。

为了参考，这里提供了一个调用`print_fizzbuzz(-15)`的示例，由于输入为负数，应该会引发一个值错误：

```py
File "supercharge/ch15/application/fizzbuzz_printer.py", line 32, in wrapper
ValueError: Argument 'limit' must be between 0 and 500, got -15 
```

由于输入错误，`validate_args_types_and_limits`引发了错误，防止了函数使用负数限制被调用。同样，如果我们调用`print_fizbuzz(3.14)`，我们会收到一个`TypeError`错误，表明它处理整数但不处理浮点值。

要查看我们的`log_function_args`和`increment_counter`装饰器的操作方式，我们将在文件开头添加一个基本的日志配置，捕获名为`fizzbuzz.log`的文件中的`INFO`级别及以上日志：

```py
logging.basicConfig(level=logging.INFO,
                    filename="fizzbuzz.log") 
```

这确保了日志消息被存储在`fizzbuzz.log`中。在大多数软件系统中，`print`语句不应使用，而应被能够将输出直接导向控制台或文件的日志所替代。

接下来，我们添加两个带有有效输入的函数调用：

```py
print_fizzbuzz(5)
print_fizzbuzz(50) 
```

为参考，`fizzbuzz_printer.py`的输出显示在图 15.9 中：

![图 15.9：两个函数调用的控制台输出](img/supercharged-coding-with-genai-B31534_15_9.png)

图 15.9：两个函数调用的控制台输出

这会产生一个干净的输出，包含 FizzBuzz 结果。同时，`fizzbuzz.log`日志文件按照指定的格式记录日志消息，如图 15.10 所示：

![图 15.10：包含日志和计数消息的 fizzbuzz.log 输出](img/supercharged-coding-with-genai-B31534_15_10.png)

图 15.10：包含日志和计数消息的 fizzbuzz.log 输出

此实现遵循清洁代码原则，将核心功能与监控分离，同时在 Copilot 中利用逆 CoT 提示生成整洁且易于维护的代码。然而，装饰器可以以各种方式风格化。在本章的后面部分，我们将探讨少样本学习如何帮助改进它们的结构以获得更好的结果。

接下来，我们将应用逆 CoT 技术来提示 ChatGPT 和 OpenAI API。

# 在 ChatGPT 和 OpenAI 中应用逆 CoT

GitHub Copilot 是集成上线功能的首选工具，因为它提供了最快的代码补全体验。然而，我们还将演示如何使用 ChatGPT 和 OpenAI API 应用相同的 CoT 提示技术。为了有效地做到这一点，我们将使用本书前面介绍的五 S 最佳实践来构建我们的提示。

## 使用 ChatGPT 监控装饰器

与我们对 GitHub Copilot 的方法类似，我们可以利用 ChatGPT 生成用于监控所需的装饰器。由于我们提交了完整的代码而不是在文件中移动光标，这种方法与标准的 CoT 技术相一致。以下是一个结构化提示的示例，它提供了关于不完整的 Python 实现的上下文，专注于单一任务，具有具体且简短的指令，随后是一个引导提示：

```py
CONTEXT: You are provided with a partial Python script in {{{ FIZZBUZZ_PRINTER }}}, where some of the code is missing. TASK: Implement the decorators with the missing implementation in the code. FIZZBUZZ_PRINTER: {{{
import logging
logger = logging.getLogger(__name__)
FIZZBUZZ_COUNTER = 0
@log_function_args
@increment_counter
@validate_args_types_and_limits(0, 500)
def print_fizzbuzz(limit: int) -> None: ... full code implementation omitted for brevity ... }}}
CODE: 
```

当与*o3-mini high*模型（截至 2025 年 4 月对 Plus 订阅者可用）一起在 ChatGPT 中使用时，此提示生成了一个完整的脚本，包括缺失装饰器的完整实现，如下所示：

```py
def log_function_args(func: callable) -> callable:
    def wrapper(*args, **kwargs):
        logger.info(
            f"Calling function '{func.__name__}' with args: {args} and kwargs: {kwargs}"
        return func(*args, **kwargs)
    return wrapper
def increment_counter(func: callable) -> callable:
    def wrapper(*args, **kwargs):
        global FIZZBUZZ_COUNTER
        FIZZBUZZ_COUNTER += 1
        logger.info(f"FIZZBUZZ_COUNTER incremented to {FIZZBUZZ_COUNTER}")
        return func(*args, **kwargs)
    return wrapper
def validate_args_types_and_limits(min_limit: int, max_limit: int):
    def decorator(func: callable) -> callable:
        def wrapper(*args, **kwargs):
            # Use inspect to bind the arguments to the function's signature
            sig = inspect.signature(func)
            bound_args = sig.bind(*args, **kwargs)
            bound_args.apply_defaults()
            # Expecting the argument to be named 'limit'
            if 'limit' not in bound_args.arguments:
                raise ValueError("Missing required argument 'limit'.")
            limit = bound_args.arguments['limit']
            if not isinstance(limit, int):
                raise TypeError("Argument 'limit' must be an integer.")
            if not (min_limit <= limit <= max_limit):
                raise ValueError(f"Argument 'limit' must be between {min_limit} and {max_limit}.")
            return func(*args, **kwargs)
        return wrapper
    return decorator 
```

此实现保留了与 Copilot 生成的装饰器相同的功能，但在风格上有所不同。它包括文档字符串和添加了`@functools.wraps(func)`装饰器，这有助于保留原始函数的属性。在本章的后面部分，我们将探讨如何使用少样本学习来引导 ChatGPT 向更理想的实现风格发展。

## 使用 OpenAI API 监控装饰器

使用 OpenAI API 的方法与 ChatGPT 提示结构紧密相似。我们构建了一个系统提示，其中包含上下文和一个单一任务，就像为 ChatGPT 所做的那样。此外，我们还使用了一个用户提示，其中包含了现有的脚本以及代码补全的提示。

系统提示应如下所示：

```py
SURROUND = "You are provided with a partial Python script in {{{ FIZZBUZZ_PRINTER }}}, where some of the code is missing." SINGLE_TASK = "Implement the decorators with the missing implementation in the code." 
```

这些提示组件在 ChatGPT 提示中的作用与上下文和任务定义相同。用户提示应包含不完整的实现，例如，通过从文件中读取代码，如下所示：
