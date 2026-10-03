
# 部署计算机视觉模型：工具和最佳实践

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/deploying-computer-vision-models>

计算机视觉模型已经变得异常复杂，有各种各样的用例来提高业务效率、自动化关键决策系统等等。但是，如果一个有前途的模型在生产中表现不尽如人意，它可能会成为一个代价高昂的负担。话虽如此，我们如何开发和部署计算机视觉模型事关重大！

机器学习工程师正在他们的模型部署系统中慢慢接受 DevOps 实践，但这并没有结束！我们还需要考虑几个方面，比如代码版本、部署环境、持续培训/再培训、生产模型监控、数据漂移和质量、模型特性和超参数等等。但其中一些实践是特定于机器学习系统的。

在本文中，我们将了解如何在牢记上述方面的同时部署计算机视觉模型。

## 计算机视觉模型生命周期

考虑到只有少数开发的模型进入连续生产环境，部署计算机视觉模型或任何机器学习模型本身就是一个挑战。

CV 模型生命周期从收集质量数据开始，到准备数据、训练和评估模型、部署模型、监控和重新训练模型。可以通过下图直观地看到这一点：

![Computer vision model lifecycle](img/a7750dbdcdb5da66982967911d59b9d1.png)

*Computer vision model lifecycle | Source: Author*

在本文中，我们将关注计算机视觉模型的部署阶段。您将学习模型部署的关键方面，包括[工具](/web/20221201165600/https://neptune.ai/blog/best-mlops-tools-for-computer-vision-project)，最佳实践，以及部署计算机视觉模型时需要考虑的事项。

## CV 模型部署模式、平台和 UI

在这一节中，我们将深入探讨部署和服务计算机视觉模型的不同方式。这里需要考虑的关键因素是：

*   部署模式（REST/RPC 端点、边缘、混合）
*   如何提供给最终用户
*   易于访问硬件和部署平台的可扩展性

### 部署模式（REST/RPC 端点、边缘、混合）

托管在内部/云平台上的机器学习模型通常通过 API 端点来部署或访问。像 [REST](https://web.archive.org/web/20221201165600/https://restfulapi.net/) / [RPC](https://web.archive.org/web/20221201165600/https://en.wikipedia.org/wiki/Remote_procedure_call) 这样的 API 本质上为两个系统如何交互提供了语言和契约。

另一种模式是在边缘设备上部署模型，其中通过 CV/认知应用的数据消费发生在起始点。通常，部署也可以是混合的，即 API 端点和边缘设备的组合。

### 它们如何提供给最终用户

根据最终用户使用模型的方式，界面会有所不同。模型可以通过简单的 bash 命令行界面提供给一些用户，而其他用户可以通过基于 web 或基于应用程序的交互式 UI 来使用它。在大多数情况下，模型可以通过 API 提供，下游应用程序使用结果。

### 易于访问硬件和部署平台的可扩展性

就像在 UI/UX 方面可用的选项一样，我们可以在平台或硬件上部署生产模型的大量选项也是可用的。这包括开发人员经常进行代码开发的笔记本电脑、远程机器、远程虚拟机、托管 jupyter 笔记本电脑的远程服务器、部署在云环境中的带有编排器的容器，等等。

以上提到的每一点都将在下面的章节中详细阐述。

## 通过 API (REST/RPC) 端点的 CV 部署

REST 代表“代表性状态转移”（作者[罗伊·菲尔丁](https://web.archive.org/web/20221201165600/https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)）。简而言之，REST 是一种客户机-服务器关系，其中数据通过简单的格式可用/传输，比如 JSON/XML。“RPC”部分代表“远程过程调用”，它通常类似于在 JavaScript、Python 等中调用函数。请阅读这篇文章以获得对 [REST/RPC](https://web.archive.org/web/20221201165600/https://www.smashingmagazine.com/2016/09/understanding-rest-and-rpc-for-http-apis/) 协议的详细理解。

当 ML 部署 API 与另一个系统交互时，这种通信的接触点是通过 REST/RPC 端点发生的。对于 API，端点通常由服务器或服务的 URL 组成。它就像一个软件中介，允许两个应用程序相互交换数据。它也是一组用于构建软件应用程序的例程、协议和工具。一些流行的预训练 CV 云服务完全在 API 端点上提供服务，例如，Google Vision API。

REST 只是决定了 API 架构的外观。简单地说，这是开发人员在创建 API 时遵循的一组规则。

通常，每个 URL 被称为一个请求（API 请求），而发送回您的数据（主要作为 JSON）被称为一个响应。

一个 [API 请求](https://web.archive.org/web/20221201165600/https://israelaminu.medium.com/deploying-ml-models-using-django-rest-api-part-1-da0370a07b90) 主要由四个部分组成：

*   端点：端点有一个叫做 URL 的东西，它决定了你请求的资源或数据。在 API 的上下文中，这些 URL 或路径被称为端点。
*   **方法：** 方法是你发送给服务器的请求，比如 GET、POST PUT、DELETE 等。
*   **头：** 头携带请求和响应体、授权、缓存 cookies 等信息。
*   **数据：** 通常以 JSON 字符串和数据 URL 的形式出现。

下面提到了一些我们可以用来创建 Pythonic REST APIs 的工具（假设我们使用 Python 作为 ML 后端代码）。本文的范围不是深入研究这些框架，而是给出它们的一个高层次的概述。

[Flask](https://web.archive.org/web/20221201165600/https://flask.palletsprojects.com/en/2.1.x/) 是用于构建 web 应用和 REST APIs 的 Python 微框架。Flask 的主要工作是处理 HTTP 请求，并将它们路由到后端应用程序中的适当函数。

构建 REST APIs 的另一个流行选项是 Django REST 框架。构建 API 的模式通常被添加到 Django web UI 项目之上。

FastAPI 是一个 Python web 框架，专门用于构建高效的 API。它使用 Python 类型的提示，并内置了对异步操作的支持。FastAPI 框架由于其易用性和多功能性，最近变得越来越流行。

通过 python APIs 部署计算机视觉应用就像部署任何机器学习模型一样。对于面向计算机视觉部署的 API，重要的是您需要传递图像/视频进行处理，并作为后端部署的响应。可以通过下面讨论的一些方法发送图像/视频或其他数据文件。

#### 分析器

REST 框架通常有内置的解析器，用来检测请求中的数据类型。其中有 `JSONParser`、`FormParser`、`MultiPartParser`、`FileUploadParser` 等等。在计算机视觉部署中，`FileUploadParsers` 将在处理从后端到前端的数据传输中发挥主要作用。

下面显示了一个带有 Flask 框架的文件上传解析器（在我们的例子中，是一个图像/视频等）的样本片段。当然，代码结构随着 Django 和 FastAPI 框架的不同而不同。

```py
from flask import Flask, render_template, request, redirect, url_for

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/', methods=['POST'])
def upload_file():
    uploaded_file = request.files['file']
    if uploaded_file.filename != '':
        uploaded_file.save(uploaded_file.filename)
    return redirect(url_for('index'))
```

*代码片段 | [来源](https://web.archive.org/web/20221201165600/https://blog.miguelgrinberg.com/post/handling-file-uploads-with-flask)*

对于 python API 创建的详细指南，这将是一篇很好的[文章](https://web.archive.org/web/20221201165600/https://realpython.com/api-integration-in-python/)来通读。

在已部署的机器学习模型的上下文中，用户可以利用 API 端点和相关联的 URL 路径来与底层推理引擎传输数据、流程和事务，这意味着它可以来回传输图像、视频数据和命令。随着时间的推移，使用 API 端点来消费计算机视觉模型的情况必然会增加。

### 计算机视觉 API 提供者

有许多服务提供商提供可以直接与您的应用程序集成的计算机视觉 API。下面将详细讨论其中的一些。有趣的是，您可以选择构建自己的用户界面，或者在这些 API 上使用默认的服务提供商用户界面。

#### 妮克丝

Nyckel 正在提供计算机视觉 API 以及其他可以通过 RESTful HTTPS 请求访问的 API。它们提供了许多预训练的 CV 专用用例，如无条形码扫描仪、质量检测系统、人类情感分析等。

*Nyckel 认知解决方案 | [来源](https://web.archive.org/web/20221201165600/https://www.nyckel.com/)*

Nyckel 通过 https 请求支持三种输入数据类型：文本、图像和表格。

**1. Text**：传递文本数据的请求和响应将作为 JSON 字符串处理。

**2. Image**：可以通过以下方式提供传递图像数据的请求：

*   Raw image bytes
*   作为 JSON 请求中的数据 URI

传递图像数据的响应将以 JSON 字符串的形式提供，如下所示：

*   指向图像的 url
*   包含图像的数据 URI。

**3. 表格**：它们作为 [JSON 键值对](https://web.archive.org/web/20221201165600/https://www.w3schools.com/js/js_json_syntax.asp) 来处理。即请求和响应。它允许用户构建自定义 ui，或者作为更大的应用程序管道中的中间 API。

关于访问 Nyckel API 的完整文档可以通过 web 文档共享[这里](https://web.archive.org/web/20221201165600/https://www.nyckel.com/docs)阅读。

#### aws 识别

它是更广泛的 [AWS 云解决方案套件](https://web.archive.org/web/20221201165600/https://aws.amazon.com/) 的一部分。该工具提供了预先训练和可定制的计算机视觉功能，可以从图片、视频等中提取信息。“Rekognition”非常适合初学者，因为它不需要深入了解与计算机视觉相关的理论。Rekognition 的现成解决方案包括内容审核、面部识别、视频分析、文本识别、[等](https://web.archive.org/web/20221201165600/https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html)。

Amazon Rekognition 提供了两个 API 集。*亚马逊 Rekognition Image* 用于分析图片，亚马逊 Rekognition Video 用于分析视频。需要分析的数据将被上传到 [S3 桶](https://web.archive.org/web/20221201165600/https://aws.amazon.com/s3/) 中，可以通过 [AWS CLI&SDK](https://web.archive.org/web/20221201165600/https://docs.aws.amazon.com/rekognition/latest/dg/setup-awscli-sdk.html) 调用。

这两种 API 都可以分析图像和视频，为您的应用提供洞察。或者如前所述，您可以将其用作内部 API，通过 REST/RPC 端点进行访问。

#### 谷歌云视觉 API

[Vision API](https://web.archive.org/web/20221201165600/https://cloud.google.com/vision/?utm_source=google&utm_medium=cpc&utm_campaign=japac-IN-all-en-dr-bkwsrmkt-all-super-trial-e-dr-1009882&utm_content=text-ad-none-none-DEV_c-CRE_529584280042-ADGP_Hybrid%20%7C%20BKWS%20-%20EXA%20%7C%20Txt%20~%20AI%20%26%20ML%20~%20Vision%20AI_Vision-google%20cloud%20vision%20api-KWID_43700037527390326-aud-1644542956068%3Akwd-203288731207&userloc_9040215-network_g&utm_term=KW_google%20cloud%20vision%20api&gclid=CjwKCAjw9-KTBhBcEiwAr19ig9cg52OrDA0cT8PZTIfl2twWFZr69nZaEwqZrej5OQ5gKz-whOq4QhoCv5AQAvD_BwE&gclsrc=aw.ds) 通过 REST/RPC API 提供强大的预训练机器学习模型。与亚马逊的 Rekognition 类似，它可以为图像分配标签，并快速将其归类到预定义的类别中。它可以检测物体和人脸，阅读印刷和手写文本。

下面显示的部署架构是针对利用 Google Cloud Vision API 的 OCR 应用程序的。

使用 Vision API 的 OCR（光学字符识别）应用程序中的数据流包括以下步骤：

![Google Cloud Vision API](img/330985937efd2d2336bfe54eae7c0765.png)

*Google Cloud Vision API | [Source](https://web.archive.org/web/20221201165600/https://cloud.google.com/functions/docs/tutorials/ocr#functions_ocr_setup-python)*

The flow of data in the OCR (optical character recognition) application using Vision API involves steps shown below：

1. 上传了包含任何语言文本的图像
2. 触发视觉 API 提取文本并检测源语言
3. 如果目标语言与源语言不同，翻译会排队等候
4. 翻译 API 被触发，翻译翻译队列中的文本
5. 将翻译后的文本从结果队列保存到云存储中，供以后访问

更多信息，请浏览谷歌云 [OCR 教程](https://web.archive.org/web/20221201165600/https://cloud.google.com/functions/docs/tutorials/ocr#functions_ocr_setup-python)。

#### Kairos 人脸识别 API

Kairos 人脸识别 API 使用计算机视觉算法来分析在图像和视频中发现的类似人类的人脸，并返回有关检测到的人脸的数据。这些数据可用于图像搜索、匹配和比较人脸，或者检测性别或年龄等特征。

Kairos 是一个相当容易实现的计算机视觉 API，为定制业务用例提供基于云的面部识别服务。

![Kairos face recognition API](img/a4f2701bea79e665796c3a6f7295459f.png)

*Kairos face recognition API | [Source](https://web.archive.org/web/20221201165600/https://viso.ai/deep-learning/face-detection-overview/)*

## CV 模型的边缘部署

在深入了解边缘部署的概念之前，了解什么是[边缘计算](https://web.archive.org/web/20221201165600/https://www.ibm.com/in-en/cloud/edge-computing?utm_content=SRCWW&p1=Search&p4=43700055271017258&p5=e&gclid=CjwKCAjw9-KTBhBcEiwAr19ig_iJROYXYPGBKOS8DKib7i6Ds6juKgEZg5geQ9o9rxDWQyZ00kuBwhoCMxcQAvD_BwE&gclsrc=aw.ds) 非常重要。
