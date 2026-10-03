
# gRPC

**gRPC** 是一个开源远程过程调用系统，最初于 2015 年在 Google 开发。当在推断过程中处理非常大的文件时，这是首选，因为它提供了低延迟的通信和比 REST 更小的负载。

## 模型服务架构

虽然有两个 API（REST 和 gRPC）可供使用，但重点是 REST API。

我在一个容器 jupyter 笔记本中使用客户机代码模拟了这一点。为了实现这一点，我们可以将保存的模型嵌入到基于官方 TensorFlow 服务图像构建的自定义 docker 图像中。

使用带有 docker swarm 或 kubernetes 的单个节点平衡器，可以在多个 TensorFlow 服务副本（我们的用例中有 4 个）之间平衡或均匀分布客户端请求。

我将使用 docker swarm 来编排我们的客户端笔记本和自定义图像，因为它是我安装的 docker 应用程序的一部分。

在 `docker-compose.yml` 文件中，我们需要添加 TensorFlow 服务，如下所示：

### 让我们快速浏览一下 `tf_model_serving` 服务的标签

**图像：** 我们的定制服务 docker 图像 `tf_serving` 将被构建并标记为 `classifier_model`。

**Build：** `tensorflow_model_serving` 服务的合成文件有一个构建选项，它定义了用于构建的 docker 文件的上下文和名称。在本例中，我们将其命名为 `Dockerfile`，其中包含以下 docker 命令：

docker 合成文件将使用该文件来构建自定义服务图像。

- **FROM**：用于指定要使用的基础图像。如果这是您第一次提取图像，这将从 docker hub 中提取。
- **复制**：用来告诉 docker 从我们的主机复制什么到正在构建的镜像。在我们的例子中，我们将保存的模型复制到 `./notebooks/classifier` 到自定义 TensorFlow 服务图像的 `/models/` 目录中。
- **ENV**：`MODEL_NAME=my_MODEL` 告诉 TensorFlow serving 根据请求在哪里查找保存的模型。
- **Deploy**：使用这个标签，我们可以指定负载平衡的副本数量（在我们的例子中是 4 个）。将 `endpoint_mode` 设置为 `vip` 使得可以通过虚拟 ip 在服务发现中访问该容器。在 docker swarm 模式中提供的容器可以通过虚拟 IP（VIP）在服务发现中访问，并通过 docker swarm 入口覆盖网络或通过 DNS 循环（DNSRR）路由。

要构建这个定制的服务映像，在您的终端中运行命令 `docker-compose build <service name>`（在我们的例子中是 `docker-compose build tf_model_serving`），如下所示：

定制映像构建完成后，我们可以使用 docker swarm 启动 docker compose 文件中列出的服务，使用以下命令：

- `dock swarm init`
- `docker stack deploy -c <docker 合成文件> <stack name>`。以我们为例，`docker stack deploy -c docker-compose.yml tf`

这样，docker 将创建一个虚拟网络，允许所有容器通过名称相互通信。

要检查每个容器的日志，我们可以运行下面的命令：

`docker 服务日志 <any of the service names above>`

运行 `docker 服务日志 tf_tf_model_serving` 将显示日志：

现在服务器已经启动，我们可以使用运行 jupyter 笔记本中的客户端代码笔记本来模拟如何将它作为微服务使用，如模型架构所示。

要访问笔记本网址，我们可以在上面运行服务日志：

`docker 服务日志 tf_tensorflow`

在浏览器中运行应该会得到类似的结果：

我将数据集中的 10 张随机图片保存在一个文件夹中，以测试笔记本中的 API。这些图像如下所示：

每个都被改造成 `224*224` 的尺寸，就像我在训练模型时做的那样。在向 api 发送请求之前，让我们快速构建 API 端点，如下面的代码片段所示：

你会注意到这是通用的，[通用格式](https://web.archive.org/web/20221206073629/https://www.tensorflow.org/tfx/serving/api_rest)可能看起来像：`http://{HOST}:{PORT}/v1/models/{MODEL_NAME}:{VERB}`

**主机：** 您的模型服务器的域名和 IP 地址或服务名。在我们的例子中，我们将它声明为 `tf_service_host`，它可以作为我们的主机。

**PORT：** 这是 url 的服务器端口，对于 REST API，端口默认为 `8501`，如上面的架构所示。

```py
tf_service_host = 'tf_model_serving'
model_name = 'my_model'
REST_API_port = '8501'
model_predict_url = 'http://'+tf_service_host+':'+REST_API_port+'/v1/models/'+model_name+':predict'
```

**型号名称：** 这是我们正在服务的型号的名称。我们在配置时设置了这个 `my_model`。

- **动词：** 这可以是：基于模型签名的分类、回归或预测。在我们的例子中，我们使用 `predict`。
- 我们可以有一个预测功能，在将来自客户端的输入图像发送到 API 之前，我们可以用它将图像预处理成所需的格式（`JSON`）。
- 在上面的代码片段中，第一行 `json.dump` 用于声明 json 数据有效负载，这是 API 所需的格式。
- `instances` 参数被设置为我们想要分类的图像。在第 3 行，我们向服务器发送一个 post 请求，传递 url、json 文件和头。

然后，我们用关键字 `prediction` 从返回的 json 信息中获得预测。由于数据集中有 137 个类，我们可以使用 `numpy.argmax` 函数获得准确的预测类，还可以获得模型预测置信度。这两个是作为 Python 元组返回的。

```py
def model_predict(url,image):
    request_json = json.dumps({"signature_name": "serving_default", "instances": image.tolist()})
    request_headers = {"content-type": "application/json"}
    response_json = requests.post(url, data=request_json, headers=request_headers)
    prediction = json.loads(response_json.text)['predictions']
    pred_class = np.argmax(prediction)
    confidence_level = prediction[0][pred_class]
    return (pred_class,confidence_level)
```

使用 for 循环对 10 个测试数据调用此函数，如下所示：

### 我们可以将结果构造如下：

```py
predicted_classes = []
for img in test_data:
    predicted_classes.append(model_predict(url = model_predict_url, image=np.expand_dims(img,0)))
```

这将返回：

```py
[(0, 0.75897634),
 (85, 0.798368514),
 (77, 0.995417),
 (120, 0.997971237),
 (125, 0.906099916),
 (66, 0.996572495),
 (79, 0.977153897),
 (106, 0.864411),
 (57, 0.952410817),
 (90, 0.99959296)]
```

## GPU 和 Docker

Docker 是一个很好的工具，可以为研究和实验创建容器化的机器学习和数据科学环境，但如果我们能够利用 GPU 加速（如果在主机上可用）来加速事情，尤其是深度学习，那就更好了。

GPU 加速计算的工作原理是将应用程序的计算密集型部分分配给 GPU，从而提供超级计算级别的并行性，绕过主流分析系统所采用的成本高昂的低级操作。

```py
for pred_class,confidence_level in predicted_classes:
    print(f'predicted class= {Class_Name[pred_class]} with confidence level of {confidence_level}')
```

输出：

```py
predicted class= Actiniaria with confidence level of 0.75897634
predicted class= Ophiothrix_fragilis with confidence level of 0.798368514
predicted class= Nassarius speciosus with confidence level of 0.995417
predicted class= Salpa_spp_ with confidence level of 0.997971237
predicted class= Solenocera_africana with confidence level of 0.906099916
predicted class= Lithodes_ferox with confidence level of 0.996572495
predicted class= Neolithodes_asperrimus with confidence level of 0.977153897
predicted class= Prawns with confidence level of 0.864411
predicted class= Hippasteria_phrygiana with confidence level of 0.952410817
predicted class= Parapagurus_bouvieri with confidence level of 0.99959296
```

在主机上使用 GPU 进行数据科学项目取决于两个因素：

### GPU 支持主机

GPU 支持包和软件

由于 docker 在很大程度上将容器与主机隔离开来，因此让容器访问 GPU 加速卡是一件轻而易举的事情。

**在撰写本文时，docker 社区正式支持在 Linux 主机上运行的容器的 GPU 加速。虽然 windows 和 mac OS 主机有变通办法，但实现这一点可能是一项非常困难的任务。**

- 了解您正在运行的 Tensoflow jupyter 容器是否可以访问 GPU 的一种方法是使用下面的代码片段：

```py
tf.config.experimental.list_physical_devices('GPU')
print("Num GPUs Available: ", len(tf.config.experimental.list_physical_devices('GPU')))
```

- 尽管我的主机有 GPU 支持，但我无法利用这一点，因为我是在 macOS 上运行的。

尽管如此，docker 是在 GPU 支持下运行 TensorFlow 最简单的方法。点击[此处](https://web.archive.org/web/20221206073629/https://www.tensorflow.org/install/docker)在 Linux 主机上设置一个支持 GPU 的 TensorFlow docker 映像。

## 结论

这是我向我们合作的项目承诺的 Github 链接。看看吧！

![](img/c3e8674f00fd30265d9a27397a94653f.png)

感谢您阅读本教程，希望对您有所帮助。

Nevertheless, docker is the easiest way to run TensorFlow with GPU support. Click [here](https://web.archive.org/web/20221206073629/https://www.tensorflow.org/install/docker) to set up a TensorFlow docker image with GPU support on a Linux host.

## Conclusion

Here is the [Github link](https://web.archive.org/web/20221206073629/https://github.com/opeyemibami/ML-in-containers) I promised to the project we worked on. Check it out!

Thank you for reading this tutorial, I hope it was helpful.
