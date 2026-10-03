
既然这样做效果很好，让我们创建一个 Docker 映像来管理 Flask 应用程序。在包含 Flask 应用程序的同一个目录中，我们创建一个 Docker 文件：

```py
FROM python:3.8-slim //1

ENV PYTHONUNBUFFER ED True //2
ADD requirements.txt requirements.txt //3
RUN pip install -r requirements.txt //4
ENV APP_HOME /app //5
WORKDIR $APP_HOME //6

COPY . ./    //7 
CMD ["python","app.py"] //8 
```

基于注释编号的代码解释：

1. 获取 3.8 版的轻量级 Python 映像 `python:3.8-slim`
2. 防止应用程序崩溃而不打印相关消息
3. 将包含要安装的软件包列表的 `requirements.txt` 文件添加到同名的虚拟文件中
4. 安装 `requirements.txt` 中的所有包
5. 在 Docker 中创建一个目录，并将其分配给环境变量
6. 根据 5 中创建的目录指定工作目录
7. 将 Flask app 目录中的所有文件复制到工作目录中
8. 创建映像后运行 Flask 应用程序的命令

在我们运行 Docker 文件之前，让我们创建 `requirements.txt`，一个简单的方法是通过下面的命令：

```py
Pip freeze > requirements.txt
```

这将创建 `requirements.txt` 并在 Python 环境中的包安装中添加必要包的基础。

但是对于这个项目，唯一需要的包是 `Flask` 和 `requests` 包。

创建 `requirements.txt` 后，让我们为 Flask 应用程序创建一个图像：

```py
docker build -t flaskweb .
```

如果我们运行上面的代码，在成功创建图像的情况下，我们应该会获得下面的输出。

既然映像已成功创建，让我们运行映像：

```py
docker run -p 8080:8080 -e PORT=8080  -t flaskweb
```

这将启动 Flask 服务器，如前所述。

让我们访问前面提到的相同链接，以便查看 web 界面。键入之前的输入，让我们看看输出的是什么：

正在输出一个错误，该错误是由于 `flaskweb` 可以与外部主机通信。因此，为了解决这个问题，我们想到了 Docker-compose。

### 使用 Docker Compose 管理服务

Docker-compose 使我们有机会用一个文件和命令创建两个 Docker 服务（TensorFlow Serving 和 `flaskweb`），并使我们能够管理这两个服务。

**注意：** 要在不同的操作系统上安装 docker-compose，请访问此[链接](https://web.archive.org/web/20221206024243/https://docs.docker.com/compose/install/)。

为了启用 docker-compose，让我们将为我们的模型创建的 `flask` app 目录和 `saved_models` 文件夹放在同一个目录中。然后在 Flask app 目录下创建一个名为 `Dockerfile.dev` 的文件，然后将 `Dockerfile` 中的所有内容复制到 `Dockerfile.dev` 中。

复制后，`Dockerfile.dev` 将看起来像这样：

```py
FROM python:3.8-slim

ENV PYTHONUNBUFFERED True
ADD requirements.txt requirements.txt RUN pip install -r requirements.txt ENV APP_HOME /app
WORKDIR $APP_HOME COPY . ./ 
CMD ["python","app.py"] 
```

确保目录的文件系统如下所示：

`/主目录`

- `/flask _ app`
- `/saved _ models`

创建完成后，让我们创建一个名为 `docker-compose.yml` 的 YAML 文件来定义 TensorFlow 服务和 Flask web 服务。

```py
version: "3.8"
services:
 server:
 image: tensorflow/serving
 volumes:
 - ./saved_models:/saved_models/1602624873
 ports:
 - '8501:8501'
 environment:
 MODEL_NAME: 1602624873
 MODEL_BASE_PATH: /saved_models/

 web:
 image: flaskweb
 build:
 context: ./flask_app
 dockerfile: Dockerfile.dev
 ports:
 - '8080:8080'
```

在 `docker-compose.yml` 中，我们使用 `version` 指定 docker-compose 版本，我们还定义了 `service` 对象中的服务类型。我们将这两个服务命名为 `server` 和 `web`。

在 `server` 服务对象中，我们指定要从中提取的图像。然后，我们通过将模型从 `./saved_models` 复制到 Docker 容器中名为 `/saved_models/1602624873` 的目录中来定义 `volumes`。然后，我们为服务指定端口，就像我们在启动普通 Docker 映像时所做的那样。同样，所需的环境变量在 `environment` 对象中指定。

如您所见，相同的过程类似于我们在前面部分中描述的运行 Docker 映像的方式。

同样对于 `web` 服务对象，我们指定图像的名称。然后我们创建一个 `build` 对象，我们定义如何构建图像。我们通过指向 `flask_app` 目录来定义上下文。

我们告诉 docker-compose 使用名为 `Dockerfile.dev` 的目录中的 `dockerfile`。我们定义端口。

为了启动服务，我们在包含 `docker-compose.yml` 的目录中运行以下命令。

```py
docker-compose up
```

这将启动两个服务，如下所示：

![docker](img/260017fdc23a0d99775484f9f5a1720a.png)

TensorFlow 服务和 `flaskweb` 服务正在运行，如果我们访问 URL `http://localhost:8080/home`，它将加载 web 界面，但是如果我们键入我们的输入并单击提交，我们仍然会获得相同的错误。

为了解决这个错误，我们没有在 `app.py` 的 `tfserving_request` 函数中使用 TensorFlow 服务 API 端点 define 中的 `localhost`，而是用名为 `server` 的 TensorFlow 服务的名称来替换它：

```py
def tfserving_request(req_input, model_name):
    url = f"http://server:8501/v1/models/{model_name}:predict"
    input_request = {"instances": [req_input]}
    response = requests.post(url=url, json=input_request)
    return response
```

要查看更改，我们需要使用以下命令停止服务运行：

```py
docker-compose stop
```

一旦两项服务都停止，我们将再次启动它：

```py
docker-compose up
```

完成后，我们可以进入 web 界面，键入输入内容，然后单击“提交”。应用程序运行良好。

要了解更多关于 docker-compose 的信息，请访问此[链接](https://web.archive.org/web/20221206024243/https://docs.docker.com/compose/)。

### 构建 Docker 映像并将其推送到 Docker Hub

为了将我们的 Docker 图像与 Kubernetes 集成（这将在下一节讨论），我们需要将我们的图像推送到 Docker Hub。

要构建我们的图像并将其推送到 Docker Hub，首先，访问 [Docker Hub](https://web.archive.org/web/20221206024243/https://hub.docker.com/)，然后创建一个帐户。创建帐户后，我们需要从系统终端登录 Docker Hub。

出于安全目的，将您的 Docker 密码存储在一个文本文件中，给它取任意名称，我将自己的命名为 `my_password.txt`，然后运行下面的命令：

```py
$ cat ~/my_password.txt | docker login --username steveoni --password-stdin
```

在上面的命令中，我使用 `~/` 是因为 `my_password.txt`，因此 Docker 登录从标准输入读取。

如果登录成功，您将看到一条消息，显示登录成功。

让我们为 Flask 应用程序创建一个图像，然后推送到 Docker Hub：

```py
$ docker build -t steveoni/tfweb:1.0
```

这将创建一个图像，包含标签 1.1，它也是图像的版本。名称 `steveoni/tfweb` 指定您的“用户名/图像名称”。

映像准备就绪后，我们现在可以推送至 Docker Hub：

```py
$ docker push steveoni/tfweb:1.0
```

这将图像推送到 Docker Hub，如下所示：

我们已经完成了 Flask 应用程序部分，现在让我们做 TensorFlow 服务部分。请记住，我们没有为 TensorFlow 服务创建 Docker 文件，但我们使用了 `tensorflow/serving` 图像。

我们需要建立在 `tensorflow/serving` 形象之上。让我们在 `/saved_models` 所在的目录中创建一个 Docker 文件。

```py
From tensorflow/serving

ENV APP_HOME /saved_models/1602624873
WORKDIR $APP_HOME
COPY ./saved_models ./ 
```

上面的 Docker 文件中使用的方法与创建以前的 Docker 映像时使用的方法相同。

在构建和推送 Docker Hub 之前，让我们为本地测试构建映像。

```py
$ docker build -t tfs .
```

让我们测试一下图像是否工作正常：

```py
$ docker run -p 8501:8501 -e MODEL_NAME=1602624873 -e MODEL_BASE_PATH=/saved_models -t tfs
```

这将启动 TensorFlow 服务服务器。

现在，我们可以正式创建映像，然后推送：

```py
$ docker build -t steveoni/tfupdate:1.1
$ docker push steveoni/tfupdate:1.1
```

下图显示了在没有检查 Docker Hub 的情况下成功推送的情况：

## 什么是 Kubernetes 简介

为什么是 Kubernetes？假设您已经将 Docker 应用程序部署到云服务，一切都很好，运行正常。但是过了一段时间，您的应用程序现在每秒钟有数千个用户发出请求。

不幸的是，由于每秒发出请求的用户数量，你的应用程序不断崩溃，你无法避免崩溃，用户不断抱怨。

为了解决这个问题，你可以制作应用程序的多个副本，并使其始终可用（如果一个出现故障，另一个可以出现）。另一个要问的问题是，如果所有副本都宕机了，您如何缩减规模？如何设置网络端点？谁来检查每次的状态？您如何以一种相互通信的方式管理副本？

由于上述问题，需要 Kubernetes 来解决上述情况。

> “这是一个容器编排平台，由几个组件组成，它不知疲倦地工作，以保持您的服务器处于您想要的状态。”法尔汉·哈辛·乔杜里。

### 非立方簇

对于本文，我们将在本地机器上运行 Kubernetes，而不是云服务。为了让 Kubernetes 在我们的系统上运行，我们需要安装两套程序。

首先，我们需要安装 Minikube，这允许我们在本地计算机上运行单节点 Kubernetes 集群。然后我们安装 Kubernetes 命令行工具 Kubectl。

要安装这两个程序，请访问下面的链接：

**注意：** 在本文中，我将总结一些与本文中使用的项目相关的想法。要了解 Kubernetes 的概况和实际知识，请访问 Farhan Hasin Chowdhury 的这篇[文章](https://web.archive.org/web/20221206024243/https://www.freecodecamp.org/news/the-kubernetes-handbook/#introduction-to-container-orchestration-and-kubernetes)。我将用他的一些插图来介绍 Kubernetes。

安装完成后，您可以使用下面的命令测试程序：

```py
$ minikube version
$ kubectl version
```

在我们开始使用 Minikube 之前，让我们为它设置一个 Hypervisor 驱动程序。在本文中，我们将使用 Docker 作为虚拟机管理程序驱动器。

**注意：** Hypervisor 作为一个抽象层，将虚拟机与系统硬件分离开来。

以下命令有助于为 Minikube 设置虚拟机管理程序：

```py
$ minikube config set driver docker
```

完成后，我们可以开始 Minikube：

```py
$ minikube start
```

在终端中，运行上面的命令后，我们将看到下面的输入。尽管有时完成整个加载过程可能需要一些时间。

![minikube](img/fc82fe3596bb8fec637fc1e150255e99.png)

在我们开始使用我们刚刚开始的 Minikube 程序之前，让我们对 Kubernetes 的一些术语和概念有一个总体的了解。

Kubernetes 包含我们所说的节点。节点可以是分配特定任务虚拟机或物理机。一组通过共享网络相互通信的机器称为集群。

因为在这个项目中我们使用了 Minikube，我们只能访问一台虚拟机作为我们的服务器。因此，我们称之为单节点 Kubernetes 集群。

你可以把它想象成，你不需要访问多台可以用作服务器的计算机，你只需要访问一台，也就是你的个人计算机，它可以作为服务器来承载你的应用程序。

下图显示了 Minikube 的概况。

通常，Kubernetes 含有两种成分：

- 控制平面组件
- 节点平面组件

控制平面组件负责根据可用资源向节点分配和调度任务。它们还负责保存节点的状态，并验证对节点的请求。请记住，节点是一个虚拟机。

节点平面组件负责维护每个节点服务器上的网络规则。它们还负责维护，并在控制面板和群集中的每个节点之间提供网关。

根据 Kubernetes 文档，每个节点包含我们称之为 **Pod** 的组件：

“Pod 是您可以在 Kubernetes 中创建和管理的最小可部署计算单元”。

该图显示了一个集群的概况。上面的集群是一个单节点集群，因为我们使用的是 Minikube。

一个 Pod 容纳了我们的应用程序容器。即使一个 Pod 可以包含多个容器，也建议为其分配一个 Pod。使用更高的对象来管理 Pod 也是明智的。这个更高的对象有能力在任何时候创建和删除 Pod，因此它们帮助管理 Pod。我们将在本节稍后讨论这些更高级的对象。

一个节点可以包含多个单元，每个单元执行相同的功能。在我们称之为 **服务** 的帮助下，我们可以将所有这些 Pod 合并到一个节点中作为一个实体。服务使我们能够定义如何访问 Pod。

有了这些关于 Kubernetes 的小知识，我们继续手头的项目，并解释一些其他需要的概念。

## 使用 Kubernetes 提供 ML 驱动的 Web 应用程序

本节展示了如何使用 Kubernetes 来编排您的应用程序。它展示了创建 Pod 和负载均衡器的不同方法。它还引入了“发展”和“集群”的概念。

### 创建 Pod 和负载均衡器的显式方法

首先，让我们使用我们在前面几节中创建的 TensorFlow 服务图像来测试服务、Pod 等概念。

记住我们已经开始了 Minikube，现在让我们使用 TensorFlow 服务图像创建我们的第一个 Pod。

```py
$ kubectl run tf-kube --image=steveoni/tfupdate:1.1 --port=8501 --env="MODEL_NAME=1602624873" --env="MODEL_BASE_PATH=/saved_models/"
```

上面的代码类似于上一节中运行 Docker 映像时使用的相同命令。命令中的 `tf-kube` 是我们试图创建的 Pod 的名称，使用 `--env` 定义环境变量。

然后，我们获得一条消息，表明 Pod 已经创建。要查看已创建的 Pod 列表，我们可以使用如下所示的 `get pods` 命令：

```py
$ kubectl get pods
```

这是创建的 Pod 列表：

你可以看到我创建的 Pod 列表，有些是三天前创建的。我忘记删除它们了。在 Pod 列表中，我们可以看到我们刚刚创建的 Pod，其状态为正在运行。

要删除任何 Pod，我们只需运行以下命令：

```py
$ kubectl delete pod-name
```
