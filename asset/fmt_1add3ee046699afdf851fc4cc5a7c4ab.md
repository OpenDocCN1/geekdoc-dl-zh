
Streamlit Cloud 使用`uv`而不是`pip`来安装包，而`uv`在安装`langchain`时不会自动安装额外的包，因此你需要指定它们。

## 创建 GitHub 仓库

部署 Streamlit 应用程序需要你将代码上传到 GitHub。GitHub 是一个你可以用来托管和共享软件项目的平台。

前往 [`github.com`](https://github.com) 并登录，如果你还没有账户，请注册一个新账户。

从仪表板中，通过点击左侧边栏的`+ New`或导航栏右侧的`+`号来创建一个新仓库：

![15 github new repository](img/image_rsrc1ZX.jpg)

图 53. 在 GitHub 中创建仓库的两种方式

仓库（或 repo）是用于存储软件项目文件的存储空间。

在“创建仓库”页面中，填写项目的详细信息。唯一必需的详细信息是仓库名称：

![15 lc yt repo](img/image_rsrc1ZY.jpg)

图 54. 创建 GitHub 仓库

如果你希望此项目成为你作品集的一部分，可以将仓库设为公开，或者你可以将其设为私有。

创建新仓库后，你将获得如何将文件推送到仓库的说明。

你需要遵循推送现有仓库的说明：

![15 git push instructions](img/image_rsrc1ZZ.jpg)

图 55. Git 推送说明

现在你需要为你的项目创建一个仓库。在项目文件夹中打开命令行，然后运行`git init`命令：

```bash
git init
```

这将把你的项目变成一个本地仓库。通过运行`git add .`命令将所有项目文件添加到这个本地仓库中：

```bash
git add .
```

添加到仓库的更改在运行`git commit`命令之前不是永久性的。按如下所示提交更改：

```bash
git commit -m 'Ready for Deployment'
```

`-m`选项用于为提交添加一条消息。通常，你将提交到仓库的更改总结为消息。

现在你需要将这个现有的仓库推送到 GitHub。你可以按照 GitHub 的说明进行操作：

```bash
git remote add origin <URL>
git branch -M main
git push -u origin main
```

在运行`git push`命令时，系统可能会要求你输入 GitHub 用户名和密码。

推送完成后，刷新浏览器上的 GitHub 仓库页面，你应该能在那里看到你的项目文件和文件夹。

这意味着我们的应用程序已经被推送（上传）到托管在 GitHub 上的远程仓库。

我们将要部署应用程序的远程服务器可以从这个仓库获取代码。

你可以查看我的 GitHub 仓库：[`github.com/nathansebhastian/langchain-ask-youtube`](https://github.com/nathansebhastian/langchain-ask-youtube)

## 部署到 Streamlit

应用程序现在已准备好部署。有两种方式可以部署到 Streamlit：

1. 从 Streamlit 网站 [`share.streamlit.io`](https://share.streamlit.io)
2. 从本地主机使用`streamlit run`命令

我将向你展示第一种方式，然后继续第二种方式。

你需要访问 Streamlit 的 Community Cloud [`share.streamlit.io`](https://share.streamlit.io) 并注册一个账户：

![15 streamlit share page](img/image_rsrc200.jpg)

图 56. Streamlit Share 主页

创建账户后，你将被引导到一个工作区。点击右上角的“Create app”链接：

![15 st create app](img/image_rsrc201.jpg)

图 57. Streamlit “Create app” 链接

然后 Streamlit 会要求连接到 Github。点击“Connect to GitHub”按钮，如下所示：

![15 st connect gh](img/image_rsrc202.jpg)

### Streamlit 连接到 GitHub

然后授权 Streamlit 访问你的 GitHub 仓库。

在下一个屏幕上，选择“我有一个应用”，如下所示：

![15 st gh](img/image_rsrc203.jpg)

### Streamlit 部署现有应用

接下来，你需要在部署页面填写应用的详细信息。

添加你在上一节创建的代码仓库，然后设置分支、主文件路径和应用 URL。

你可以自定义应用 URL 使其更短。请参考我下面的输入：

![15 st deploy page](img/image_rsrc204.jpg)

### Streamlit 部署页面

完成后，点击“部署”，Streamlit 将从 GitHub 获取代码并将其部署到他们的社区云服务器。

完成后，你可以通过生成的`streamlit.app` URL 访问该应用。

你可以在 [`nsebhastian-lc-ask-youtube.streamlit.app`](https://nsebhastian-lc-ask-youtube.streamlit.app) 查看我的部署。

部署到 Streamlit Cloud 的第二种方法是运行`streamlit run`命令在本地主机上运行你的应用，然后点击右上角的“部署”链接：

![15 streamlit run deploy](img/image_rsrc205.jpg)

### Streamlit 从本地主机部署

在那里，选择 Streamlit Cloud Community 进行免费部署：

![15 streamlit cc](img/image_rsrc206.jpg)

### Streamlit 选择 Cloud Community

你将被带到相同的部署页面，前提是你已将项目上传到 GitHub 仓库。完成后点击“部署”按钮。

## 总结

本章的代码更改可以在 [`github.com/nathansebhastian/langchain-ask-youtube`](https://github.com/nathansebhastian/langchain-ask-youtube) 找到，我之前已经链接过了。

你已成功将 Streamlit 应用部署到互联网。现在你可以与所有人分享你的辛勤工作了。干得漂亮！

如你所见，部署一个 AI 驱动的应用与部署一个普通的 Web 应用并没有太大不同。

因为 AI 模型可以通过 HTTP 协议访问，你只需要确保在应用中添加了访问模型的 API 密钥。

你可以要求用户提供他们自己的密钥供其使用，而不是提供你自己的密钥并承担运行模型的费用。

## 总结

恭喜你完成了本书！我们一起学习了许多概念和主题，帮助你学习如何使用 LangChain、Streamlit、GPT、Gemini 和 Ollama 开发 AI 驱动的应用。

你还学习了如何将应用部署到 Streamlit Cloud Community，以便从互联网访问。

我希望你喜欢通过本书学习和探索 LangChain，就像我喜欢写这本书一样。

我想请你帮个小忙。

如果你喜欢这本书，如果你能在亚马逊上留下诚实的评论，我将不胜感激（我会阅读所有收到的评论）

每一条评论都很重要，你的支持意义重大。

再次感谢你的大力支持！

下次见，

Nathan

## 关于作者

Nathan Sebhastian 是一名高级软件开发人员，拥有 8 年以上开发 Web 和移动应用程序的经验。

他热衷于让每个人都能获得技术教育，自 2018 年以来一直在进行在线教学。

## LangChain 编程入门

使用 LangChain、Python、OpenAI/ChatGPT、Google/Gemini 和其他 LLM 开发 AI 应用的分步指南

作者：Nathan Sebhastian

[`codewithnathan.com`](https://codewithnathan.com)

版权所有 © 2024 Nathan Sebhastian

保留所有权利。

未经作者明确书面许可，不得以任何形式或任何方式（电子、机械、影印、录音或其他方式）复制、存储在检索系统中或传播本书的任何部分。
