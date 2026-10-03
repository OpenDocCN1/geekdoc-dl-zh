
# Python 点击的权威指南

> 原文：<https://www.assemblyai.com/blog/the-definitive-guide-to-python-click/>

Python Click 能为你做什么？在本指南结束时，您将能够创建自己的命令行界面，该界面可以传递上下文，命令可以采用强制或可选参数，以及嵌套命令。这个示例 Python 项目将向您展示如何与不同的点击命令进行交互，从构建块（如`click.command`）到更高级的命令（如`click.make_pass_decorator`）。如果您有任何问题，请随时联系我[@于坚 _ 唐](https://twitter.com/yujian_tang?undefined)。你可以在这里找到源代码。

点击，或者“命令行界面创建工具包”是一个用于构建命令行界面的 Python 库。Python Click 的三个要点是命令的任意嵌套、自动帮助页面生成、支持运行时子命令的惰性加载。Click 提供了自己的合理化建议，说明为什么应该使用 Python Click 而不是其他 Python CLI 库。作为一名开发人员，我选择 Click 的理由是，它易于使用，并且提供了创建复杂命令行界面的必要功能。

让我们开始吧，我们要做的第一件事是创建一个*组*，在 click 中，一个组是一组（大概）相关的命令。我们要创建的这个组将基于与一个 [JSON 文档](https://github.com/ytang07/click-tutorial/blob/main/duwf35njy-5130-40a7-bbd8-7ec9d663d89c_categories.json?undefined)的交互，你可以从链接下载，或者跟随页面底部的教程，它将向你展示我是如何使用 [AssemblyAI](https://assemblyai.com) 生成它的，我们将把它作为一个字典加载。该组中的所有命令都将与我们加载的字典交互，因此我们将使用`pass_context`装饰器来保持字典存储在上下文中。上下文是保存命令执行的所有上下文的对象。在组命令中，上下文对象用于在命令之间传递信息。

```py
import click
import json

'''
@click.group(<name>) creates a command that instantiates a group class
a group is intended to be a set of related commands
@click.argument(<argument name>) tells us that we will be passing an argument
and referring to that argument in the function by the name we pass it
@click.pass_context tells the group command that we're going to be using
the context, the context is not visible to the command unless we pass this

In our example we'll name our group "cli"
'''
@click.group("cli")
@click.pass_context
@click.argument("document")
def cli(ctx, document):
   """An example CLI for interfacing with a document"""
   _stream = open(document)
   _dict = json.load(_stream)
   _stream.close()
   ctx.obj = _dict

def main():
   cli(prog_name="cli")

if __name__ == '__main__':
   main()
```

在创建我们的组并在 main 中声明它后，我们应该有一个自动生成的`"--help"`选项，如下所示：

![](img/b6a2d869e484c83198d85dceb6e2c457.png)

您的应该还没有列出所有的命令，但这只是我们将要构建的内容的一个大概。**注意**——所有命令必须在`main()`和我们的`click.group`装饰器之间定义。

现在我们已经在 Python Click 中创建了第一个组，让我们向它添加第一个命令。让我们创建一个命令来检查上下文，以确认我们有正确的类型。前面我们说过，我们希望将我们的对象作为字典加载到我们的上下文中，因此我们应该会得到如下结果：

![](img/13cb0cdf7d588dc3b90f4326087d5a12.png)

要使这个命令成为我们之前创建的组的一部分，我们所要做的就是用装饰器`<group name>.command(<command name>)`装饰我们的函数。为了确保这个对象能够访问上下文，我们还使用了`pass_context`装饰器。

## 在 Python Click 中传递上下文

```py
import pprint

'''
@click.command(<name>) creates a command that can be called with
the name that we pass through

Here we'll create an example command that prints out our context object,
which we expect to be a json looking dictionary
'''
@cli.command("check_context_object")
@click.pass_context
def check_context(ctx):
   pprint.pprint(type(ctx.obj))
```

现在我们对 decorator 和 Python Click 有了一些熟悉，让我们使用 Click 的功能来制作我们自己的 pass decorator。为什么我们要自己做？以便我们可以传递特定类型的对象（稍后我们还将演示如何使用`pass_obj`）。让我们制作一个 pass decorator 来专门传递一个 dictionary 对象，我们称之为`pass_dict`。

```py
'''
Here we'll make a pass decorator, which we can use to pass
the last object stored of a type of our choosing in the context
by using click.make_pass_decorator(<type>)
'''
pass_dict = click.make_pass_decorator(dict)
```

‍Let's 发出一个命令，该命令将使用`pass_dict`装饰器来传递存储的字典对象。Python Click 库将搜索我们上面指定的类型（dict）的最里面的对象（在上下文中），并将它传递给我们的函数。当我们调用我们的`get_keys`函数时，它应该是这样的：

![](img/98d9fdc2626b4ee9f37727973c4b49ba.png)

我们要做的就是使用`pass_dict`装饰器传递字典，然后提取键，并使用 Click 的`echo` *、* `style`、*、*和`secho`命令以不同的颜色打印出我们的键。

```py
'''
click.echo is click's version of the echo command
click.style lets us style our output
click.secho is a command that takes a message, and a style command,
is a combination of click.echo and click.style

This command returns the keys to our dictionary object and
demonstrates how to use click.echo, click.style, and click.secho
'''
@cli.command("get_keys")
@pass_dict
def get_keys(_dict):
   keys = list(_dict.keys())
   click.secho("The keys in our dictionary are", fg="green")
   click.echo(click.style(keys, fg="blue"))
```

好了，现在我们知道了字典对象中有哪些键，让我们创建一个命令来获取我们传递的键的值。我们还将用`pass_context`来修饰它，因为我们将使用这个命令来演示任意点击命令嵌套的三个租户之一。我们将在`get_key`之后创建第二个命令，该命令将通过*调用*命令`get_key`来获取汇总键的值。

```py
'''
This command gets a specific key from the context object
'''
@cli.command("get_key")
@click.argument("key")
@click.pass_context
def get_key(ctx, key):
   pprint.pprint(ctx.obj[key])

'''
click.invoke(<command>, <args>) is click's way of letting us
arbitrarily nest commands. NOTE: this command can only be used
when both the command being invoked AND the the command
doing the invoking use @click.pass_context

Since we already have a get_key command, we can just call that
to print out a summary
'''
@cli.command("get_summary")
@click.pass_context
def get_summary(ctx):
   ctx.invoke(get_key, key="summary")
```

两者应该产生相同的输出，如下所示：

![](img/86e48a8d198047e19a2b97702f11070f.png)

想找更多这样的教程？

订阅我们的时事通讯！

[Subscribe Now](Subscribe to our newsletter!)

## 向命令行界面添加可选参数

现在让我们来看看如何使用`click.options`装饰器。当您想要向命令传递可选参数时，可以使用这个装饰器。它可以用来传递一个参数，或者作为一个标志传递。如果您希望您的选项作为一个标志被传递，那么在使用您的装饰器时将参数`is_flag`设置为 True。

```py
'''
@click.option(<one dash usage>, <two dash usage>, is_flag (optional), help = <help>)
is how we can pass options to our command

We'll create a function that gets the "results" of our dictionary
and we will pass it two optional arguments, one to specify that
we want a specific key from the results, and a flag to indicate
whether or not we want to save our results to a json file
'''
@cli.command("get_results")
@click.option("-d", "--download", is_flag=True, help="Pass to download the result to a json file")
@click.option("-k", "--key", help="Pass a key to specify that key from the results")
@click.pass_context
def get_results(ctx, download: bool, key: str):
   results = ctx.obj['results']
   if key is not None:
       result = {}
       for entry in results:
           if key in entry:
               if key in result:
                   result[key] += entry[key]
               else:
                   result[key] = entry[key]
       results = result
   if download:
       if key is not None:
           filename = key+'.json'
       else:
           filename = "results.json"
       with open(filename, 'w') as w:
           w.write(json.dumps(results))
       print("File saved to", filename)
   else:
       pprint.pprint(results)
```

在我们的例子中，我们显示了字典的`"results"`键。您会注意到，我还传入了上面我们编写的`--key`选项，并选择获取结果的文本。

![](img/071b230ee623f8065a703213583cfe94.png)

如果我还传入了`-d`或`--download`，命令会将文件下载到一个`.json`文档中，而不是在终端中显示。

![](img/78589e63ae978a491253fc98442bb4ec.png)

好的，我想介绍的最后一个点击装饰器是`pass_obj`，它的行为就像我们根据之前制作 pass 装饰器的经验和之前使用 Python Click 的`pass_context`所期望的那样。我们还将对我们的文本做一些有趣的事情，我们可以用三种不同的格式获取我们的文本。作为一个大的文本块，我将把它设置为默认的，按句子，或按段落。
