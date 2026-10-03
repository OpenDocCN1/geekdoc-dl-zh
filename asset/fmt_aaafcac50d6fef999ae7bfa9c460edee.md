
`scp -r username@remote-server:/path/to/directory ~/Downloads`

你也可以通过列出它们来复制多个文件和目录，例如：

`scp username@remote-server:/path/to/file1.txt /path/to/file2.txt /path/to/directory1/ ~/Downloads`

如果远程服务器使用非默认端口，你也可以使用`-P`选项指定不同的端口号：

`scp -P 22 username@remote-server:/path/to/file.txt ~/Downloads`

请注意，这些命令需要设置具有适当权限和访问权限的远程服务器，并确保你有正确的登录凭据来访问远程服务器。此外，`scp`命令在传输数据时对数据进行加密，提供了额外的安全层。

## 存档文件夹

有时我们想通过创建归档文件来备份一个文件夹。我们可能想通过电子邮件发送它或将其上传到公共服务器，或者只是简单地将其复制到闪存驱动器中。如果目标是保持文件在一起，那么归档是完美的。如果我能记住那个命令的语法就好了。

我给了他们相同的提示，首先是 Copilot。我要求他们分别给出归档和解压给定目录的命令。

```
# 使用 tar 和 gzip 对 src 目录进行归档
tar -cvzf src.tar.gz src

# 解压 tar.gz 文件
tar -xvzf src.tar.gz
```

这些命令是正确的，但再次，Copilot 提供的信息没有上下文。在源代码中，这是有很多意义的。但如果你不知道`tar`命令的作用，你可能还是会迷失。你肯定不会知道你可以安全地删除参数中的`v`并仍然得到想要的结果。

让我们看看 ChatGPT 的表现如何。

使用`tar`和`gzip`对`src`目录进行归档

要使用`tar`和`gzip`归档`src`目录，可以使用以下命令：

```
tar -czvf src.tar.gz src/
```

此命令创建一个名为`src.tar.gz`的新归档文件，其中包含`src`目录的内容。`-c`选项告诉`tar`创建新的归档文件，`-z`选项告诉它使用`gzip`压缩归档文件，并且`-v`选项告诉它显示有关创建归档的详细信息。`-f`选项指定了归档文件的名称和位置。

您还可以使用以下命令与`gzip`一起使用`tar`：

```
tar -zcvf src.tar.gz src/
```

它将产生相同的结果。

请注意，此命令将在当前目录中创建归档文件，可以指定不同的目录保存归档文件。另外，原始`src`目录不会被删除，如果要在归档后删除它，可以添加`--remove-files`选项：

```
tar -czvf src.tar.gz --remove-files src/
```

此命令将归档`src`目录并在归档后删除原始目录。

这是我第一次看到 ChatGPT 提供与其第一个建议相同的信息作为替代选项。请注意，前两个命令是相同的，排列参数的顺序是无关紧要的。它们实际上是完全相同的命令。

我确实很欣赏它给出的第三个选项。我不知道`--remove-files`选项。

然后我要求它解压`tar`文件。我承认我没有做好准备来接受其生成的教程。

要解压`.tar.gz`文件，可以使用以下命令：

```
tar -xzvf src.tar.gz
```

这个命令告诉`tar`解压`src.tar.gz`文件的内容，`-x`选项告诉它解压归档文件，`-z`选项告诉它使用`gzip`解压归档文件，并且`-v`选项告诉它显示有关解压过程的详细信息。`-f`选项指定了归档文件的名称和位置。

您还可以使用以下命令：

```
tar -xvf src.tar.gz
```

此命令还会提取`src.tar.gz`文件的内容，但您需要通过添加`-z`选项来指定文件已经经过 gzipped 压缩：

```
tar -xvzf src.tar.gz
```

此命令将归档文件的内容提取到当前目录，如果要将文件提取到不同的目录，可以使用`-C`选项：

```
tar -xvzf src.tar.gz -C /path/to/directory
```

此命令将文件提取到目录`/path/to/directory`。

请注意，提取的文件将具有与原始文件相同的权限和所有权，如果要更改提取文件的权限或所有权，可以使用`--no-same-permissions`和`--no-same-owner`选项：

```
tar -xvzf src.tar.gz --no-same-permissions --no-same-owner
```

此命令将以当前用户的权限和所有权解压文件。

此外，在提取文件后，您可以通过添加`-k`选项删除原始归档文件：

```
tar -xvzf src.tar.gz -k
```

此命令将提取文件并保留原始归档文件。

值得注意的是，`tar.gz`文件也被称为 tarballs，它们是`tar`存档和`gzip`压缩的组合，`.tar`文件包含文件，`.gz`文件是压缩的。重要的是使用`-x`和`-z`选项分别提取和解压文件。

再次，它混淆了，而且基本上给了我两个不同选项的相同命令。否则，我觉得它彻底地解释了事情。

## GitHub SSH 密钥

我不知道你们，但我总是不得不查找如何使用`git+ssh`协议为 GitHub 创建新的 SSH 密钥。也许我可以让 Copilot 为我做这件事。

```
# 创建并将新的 github ssh 密钥复制到剪贴板
ssh-keygen -t rsa -b 4096 -C "
" && cat ~/.ssh/id_rsa.pub | pbcopy
```

该命令是正确的，和我预期的完全一致，除了它给我的`-C "`提示语。实际上，Copilot 在该参数后停止了，好像它希望我输入一些内容。

每当 Copilot 以部分命令作为输出时，它要么等待您自己输入更多信息，要么希望您在下一行继续。

结果表明`-C`只是密钥的一个注释，所以我可以输入类似`github-key`等内容然后继续。当我按下 Return 键时，它给了我第二行。该行告诉 shell 使用`pbcopy`将我的家目录下的`.ssh`目录中的公钥复制到剪贴板。

在那一点上，计算机的剪贴板应该有我的公钥的副本，然后我可以将其粘贴到 GitHub 的公钥 UI 中。

ChatGPT 建议我使用我的电子邮件地址作为注释，并给了我一个完整的例子。它还将该过程分割成了两个命令而不是一个。

创建并将新的 github ssh 密钥复制到剪贴板

要在 macOS 上为 GitHub 使用创建和复制新的 SSH 密钥，您可以使用`ssh-keygen`和`pbcopy`命令。以下是创建新 SSH 密钥并将其复制到剪贴板的示例：

打开终端并生成一个新的 SSH 密钥：

```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

该命令将使用 4096 位密钥大小创建一个新的 RSA 密钥，并将邮箱`"your_email@example.com"`与该密钥关联为注释。

在提示时，您可以按 Enter 接受密钥的默认位置和文件名，或输入新位置和文件名。

生成密钥后，您可以使用`pbcopy`命令将密钥复制到剪贴板：

```
pbcopy < ~/.ssh/id_rsa.pub
```

该命令将文件`~/.ssh/id_rsa.pub`的内容复制到剪贴板。

进入 GitHub 设置，在 SSH 和 GPG 密钥下，点击 "New SSH Key" 按钮。

给该密钥命名，并将密钥粘贴到 "Key" 栏，点击 "Add SSH key" 按钮。

您可以通过运行`ssh -T git@github.com`来测试连接。

请注意，`pbcopy`命令仅在 macOS 上有效，并且用于将数据复制到剪贴板。在其他操作系统上，命令可能不同，您可能需要使用`xclip`或`xsel`将密钥复制到剪贴板。

我喜欢 ChatGPT 超越实际命令，提供示例、选项甚至注意事项。

## 专用于 macOS 的命令

到目前为止，我对 Copilot 和 ChatGPT 能够做到的印象深刻。有些命令我很难记住，特别是在 macOS 上操作媒体文件的命令。让我们看看它们在其中一些命令上的表现如何。

不幸的是，我似乎已经达到了 Copilot 能力的极限。我尝试的每个评论都没有产生有效的命令。这是第一个，要求 Copilot 将一个 JPEG 文件夹转换为 PNG 格式。

它给我的命令在我的 Mac 上不起作用，但看起来应该可以。

```
# 将当前目录中的所有 jpg 文件转换为 png 文件
for file in *.jpg; do
    convert "$file" "${file%.jpg}.png"
done
```

ChatGPT 自然地解释了原因。

将当前目录中的所有 jpg 文件转换为 png 文件

您可以使用 ImageMagick 的命令行工具`convert`将当前目录中的所有 JPG 文件转换为 PNG 文件。以下是如何使用`convert`将所有 JPG 文件转换为 PNG 文件的示例：

```
for file in *.jpg; do convert "$file" "${file%.jpg}.png"; done
```

这个命令将循环遍历当前目录中具有`.jpg`扩展名的所有文件，在每个文件上运行`convert`命令，并将输出保存到具有相同名称但扩展名为`.png`的新文件中。

或者，您可以使用 ImageMagick 的`find`和`mogrify`命令：

```
find . -name "*.jpg" -exec mogrify -format png {} +
```

这个命令将搜索当前目录及其子目录中的所有`.jpg`文件，并将它们的格式更改为`.png`并覆盖原始文件。

请注意，这将覆盖原始的 JPG 文件。如果您想保留原始文件，可以修改命令以将输出保存到不同位置或使用不同的文件名。

有趣的是，它的第一个建议与 Copilot 的完全相同。不同之处在于 ChatGPT 告诉我`convert`命令来自 ImageMagick。决定还不要放弃，我问它如何安装 ImageMagick。

这就是它告诉我的。

如何安装 ImageMagick？

要在 macOS 上安装 ImageMagick，您可以使用软件包管理器 Homebrew。以下是使用 Homebrew 安装 ImageMagick 的步骤：

如果您尚未安装 Homebrew，请在终端中运行以下命令来安装：

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

安装了 Homebrew 后，您可以使用它来通过在终端中运行以下命令来安装 ImageMagick：

```
brew install imagemagick
```

安装完成后，您可以通过运行以下命令来检查是否成功：

```
convert -version
```

这将显示您安装的 ImageMagick 版本。

在 macOS 上安装 ImageMagick 的另一种方法是从官方网站下载二进制包并手动安装。您可以在此处找到二进制包：[`imagemagick.org/script/download.php#macosx`](https://imagemagick.org/script/download.php#macosx)

请注意，您可能需要将 ImageMagick 二进制文件添加到系统的`PATH`中，以便终端识别`convert`和`mogrify`命令。

我遇到了其他命令的类似问题。这个命令对我也没用，但没有提示错误可能是什么。

```
# 从文件夹中提取所有 mp4 文件的音频
for file in *.mp4; do
    ffmpeg -i "$file" -vn -acodec copy "${file%.mp4}.mp3"
done
```

不出所料，ChatGPT 给了我更多的上下文，建议了一个很相似的命令，但也解释了我需要理解的内容。

从文件夹中提取所有 mp4 文件的音频

您可以使用命令行工具`ffmpeg`在 macOS 上从所有 MP4 文件中提取音频。以下是如何使用`ffmpeg`从当前目录中的所有 MP4 文件中提取音频并将其保存为 MP3 文件的示例：

```
for file in *.mp4; do ffmpeg -i "$file" -vn -acodec libmp3lame -ac 2 -q:a 4 -y "${file%.mp4}.mp3"; done
```

这个命令将循环遍历当前目录中具有`.mp4`扩展名的所有文件，在每个文件上运行`ffmpeg`命令，并将音频输出保存到一个新文件中，文件名相同，但扩展名为`.mp3`。

该命令使用`-i`选项指定输入文件，`-vn`选项禁用视频流，`-acodec`选项指定音频编解码器，`-ac 2`指定音频通道数，`-q:a 4`指定音频质量和`-y`用于覆盖输出文件。

您可以通过更改`mp3`和`libmp3lame`来更改输出文件格式和编解码器。

请注意，如果系统中尚未安装`ffmpeg`，您可能需要在系统中安装`ffmpeg`。您可以通过在终端中运行以下命令来使用 Homebrew 安装`ffmpeg`：

```
brew install ffmpeg
```

另外，请注意，该命令将覆盖同名现有文件。如果您想保留原始文件，可以修改命令将输出保存到不同位置或使用不同文件名。

ChatGPT 给我的命令更完整，但它的解释是误导的。`-y`参数将自动覆盖输出上的任何现有文件，但该命令不会破坏输入文件。

我的最后一个测试是尝试使用`avconvert`在 macOS 上提取音频。Copilot 给了我一个单一命令。

```
# 使用 avconvert 从视频文件中提取音频
avconvert -i video.mp4 -vn -acodec copy audio.mp3
```

显然，这个命令已经不复存在了，ChatGPT 很高兴向我解释了这一点。

`avconvert`是什么？

`avconv`是一个类似于`ffmpeg`的命令行工具，可用于转换多媒体文件。在 macOS 上使用`avconv`提取视频文件的音频，您可以使用以下命令：

```
avconv -i inputfile.mp4 -vn -acodec libmp3lame -ac 2 -q:a 4 -y outputfile.mp3
```

此命令使用`-i`选项指定输入文件，`-vn`选项禁用视频流，`-acodec`选项将音频编解码器指定为`libmp3lame`，`-ac 2`选项指定音频通道数，`-q:a 4`选项指定音频质量，`-y`选项覆盖已存在的输出文件。

您可以根据需要更改输入和输出文件名和格式，也可以根据需要更改编解码器和质量选项。

请注意，如果系统尚未安装`avconv`，则可能需要在系统中安装`avconv`。您可以通过在终端中运行以下命令来安装`avconv`：

```
brew install libav
```

请注意，`avconv`和`ffmpeg`类似但并非完全相同，它们的语法和选项可能略有不同。有些在`ffmpeg`中有效的选项或编解码器可能在`avconv`中无效，反之亦然。此外，`ffmpeg`的使用更为普遍，并且有更积极的开发，但两者都可以用于从视频文件中提取音频。

请注意，Copilot 没有回答我提出的问题，或者我是这样认为的。感到困惑和稍有好奇，我随后要求澄清。

`avconv`和`avconvert`之间有什么区别？

`avconv`和`avconvert`实际上是同一件事，`avconv`是`libav`库的命令行工具，这是`ffmpeg`库的一个分支。`avconv`曾是`libav`库的命令行工具，它相当于`ffmpeg`库的命令行工具，但`libav`项目在 2018 年停止了，现在`libav`开发者建议使用`ffmpeg`而不是`avconv`。`avconvert`是`avconv`的拼写错误，这两个命令都可以执行相同的任务。`avconv`工具已被`ffmpeg`取代，但您可能会发现一些旧资源或脚本使用`avconv`或`avconvert`。

总之，`avconv`和`avconvert`是相同的命令行工具，但`libav`项目在 2018 年停止，现在建议使用`ffmpeg`而不是`avconv`。

我从 Copilot 那里没有得到任何上下文。令我惊讶的是，我以为`avconvert`是当前和正确的命令。显然，在这两个方面我都错了。

## 结语

虽然使用 AI 工具可能节省时间和精力，但重要的是评估生成的命令的质量，并确保它们安全有效。ChatGPT 的输出优于 Copilot，但我对本章的目的有所期待。

ChatGPT 是一个高级人工智能模型，能够理解并回答更复杂和微妙的问题。Copilot 是一个专为开发人员设计的人工智能助手，用来帮助他们完成编码任务，但它不像 ChatGPT 那样先进。然而，重要的是，无论哪种工具都可以帮助你有效地完成任务。ChatGPT 和 Copilot 都可以准确可靠地回答你的问题，但 ChatGPT 的输出更详细和全面。最终，使用哪种工具取决于你的具体需求和偏好。

除了输出质量的差异外，另一个要考虑的方面是每个工具的专业领域。ChatGPT 是一个通用的语言模型，经过大量文本数据的训练，因此在主题可能不熟悉时，或者需要解释或澄清时，它是一个很好的选择。它擅长提供对主题的全面理解，可以用于广泛的任务，包括语言翻译、文本生成和问题回答。

另一方面，Copilot 是一个专为开发人员设计、在实际软件上进行过训练的人工智能助手。因此，它可能更擅长理解你代码的上下文，并提供与你具体需求相符的解决方案。

正如你将看到的，它可以通过建议代码片段、提供文档，甚至为你完成代码来帮助你处理编码任务。

如果你是一个开发人员，并且需要帮助解决你的代码问题，Copilot 是一个很好的选择。

# Git 命令

![GitHub 提交图](img/pair-prog-image016.png)

GitHub 提交图按作者

## GitHub Copilot 能帮助 Git 本身吗？

在我使用 shell 脚本的经验之后，我决定探索 Copilot 如何帮助学习 Git 命令。在本章中，我将详细介绍我的发现，并演示 Copilot 如何有效地辅助学习过程。

## 基本 Git 命令

![VS Code 中的文件类型选择器](img/pair-prog-image008.png)
