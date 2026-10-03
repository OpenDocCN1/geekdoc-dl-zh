
# 引言

代码中定义的主要主题是“乔·拜登”。你可以随意将其修改为你选择的任何主题。你还可以灵活地更改角色的名称和个性。角色的声音也可以进行调整。

# 启动应用

要启动 `Flask` 应用和 `Weaviate` 服务器，请执行以下命令：

```
docker-compose up --build
```

第一步是通过调用 `/init` 路由来初始化对话：

```
curl -X GET http://localhost:5000/init
```

随后，通过调用 `/chat` 路由来发起对话：

```
curl -X GET http://localhost:5000/chat?role=assistant
```

你应该能在终端中看到助手的回复。以下是一个示例：

```json
{
  "full_result": {
    "data": {
      "Get": {
        "Chat": [
          {
            "_additional": {
              "distance": 0.077032566,
              "generate": {
                "error": null,
                "groupedResult": "Absolutely, let's dive into the world of Joe Biden. Did you know that before he became the 46th President of the United States, Biden was a lifeguard at a pool in his hometown of Wilmington, Delaware? He claims that this job helped him to develop a sense of empathy and understanding towards racial discrimination. Isn't it fascinating how early life experiences can shape a person's future? What's your take on this?"
              }
            },
            "content": "Let's talk about this topic Joe Biden.",
            "index": 0,
            "role": "user"
          }
        ]
      }
    }
  },
  "interlocutor_data": {
    "content": "Let's talk about this topic Joe Biden.",
    "index": 0,
    "role": "user"
  },
  "result_audio": "static/1.mp3",
  "result_text": "Absolutely, let's dive into the world of Joe Biden. Did you know that before he became the 46th President of the United States, Biden was a lifeguard at a pool in his hometown of Wilmington, Delaware? He claims that this job helped him to develop a sense of empathy and understanding towards racial discrimination. Isn't it fascinating how early life experiences can shape a person's future? What's your take on this?"
}
```

回复的音频文件存储在 `static` 目录中。

接下来，再次调用 `/chat` 路由以接收用户的回复：

```
curl -X GET http://localhost:5000/chat?role=user
```

继续这个过程。

在发送一定数量的消息后，一个角色会结束对话，随后另一个角色也会结束，标志着对话的完成。你现在可以收听 `static` 目录中的音频文件来听这段对话（按自然顺序播放音频文件：`0.mp3`、`1.mp3`、`2.mp3`……）。

# 使用 AI 头像模型

这里的目标是创建一个可以用来可视化对话并使其更具吸引力的说话头像。有许多工具可以用来创建 AI 头像，例如 [Synthesia](https://www.synthesia.io/)、[Rosebud](https://rosebud.ai/) 和 [RunwayML](https://runwayml.com/)。这些工具使用 AI 模型来生成头像的面部表情和唇部动作。你可以通过它们的 API 与其中一些工具集成，这可以在 `Flask` 应用中完成。

另一个选择是使用像 [SadTalker](https://sadtalker.github.io/) 和 [DeepFaceLab](https://github.com/iperov/DeepFaceLab) 这样的开源工具来制作深度伪造视频。在我们的示例中，我们将使用 `SadTalker` 来创建说话头像。

## 安装必要的包

让我们从安装必要的包开始。

首先，创建一个 `Python 3.8` 虚拟环境：

```
mkvirtualenv -p python3.8 ai_avatar
```

然后，安装必要的包：

```
git clone https://github.com/OpenTalker/SadTalker.git

cd SadTalker 

pip install \
    torch==1.12.1+cu113 \
    torchvision==0.13.1+cu113 \
    torchaudio==0.12.1 \
    --extra-index-url \
    https://download.pytorch.org/whl/cu113

pip install ffmpeg

pip install -r requirements.txt

bash scripts/download_models.sh
```

如果你使用的是 `Windows`，请遵循以下说明：

* 安装 `Python 3.8` 并确保将其添加到系统的 `PATH` 中。
* 安装 `Git`。
* 安装 `FFmpeg`，按照[此教程](https://www.wikihow.com/Install-FFmpeg-on-Windows)操作。
* 通过执行 `git clone https://github.com/Winfredy/SadTalker.git` 下载 `SadTalker` 仓库。
* 从[此 Google Drive](https://drive.google.com/file/d/1gwWh45pF7aelNP_P78uDJL8Sycep-K7j/view?usp=sharing) 下载检查点和 `GFPGAN` 模型。
* 从 `Windows` 资源管理器以普通非管理员用户身份运行 `start.bat`，一个 [Gradio 驱动的](https://www.gradio.app/) `WebUI` 演示将会启动。

我建议查阅官方的 [SadTalker 文档](https://github.com/OpenTalker/SadTalker)以深入了解安装过程。

此时，项目的文件树结构应该如下所示：

```
.
├── app
│   ├── app.py
│   ├── Dockerfile.app
│   ├── __pycache__
│   ├── requirements.txt
│   └── static
├── docker-compose.yaml
├── SadTalker
│   ├── app_sadtalker.py
│   ├── checkpoints
│   ├── cog.yaml
│   ├── docs
│   ├── examples
│   ├── gfpgan
│   ├── inference.py
│   ├── launcher.py
│   ├── LICENSE
│   ├── predict.py
│   ├── quick_demo.ipynb
│   ├── README.md
│   ├── req.txt
│   ├── requirements3d.txt
│   ├── requirements.txt
│   ├── results
│   ├── scripts
│   ├── src
│   ├── webui.bat
│   └── webui.sh
└── weaviate
    └── Dockerfile.weaviate
```

## 生成头像图像

对于头像，你可以使用任何在线工具为用户和助手生成两个不同的图像。或者，你可以从 `SadTalker` 仓库中复制图像。一些图像可以在 `SadTalker/examples/source_image` 目录中找到。

例如：

```bash
# 用户
cp SadTalker/examples/source_image/art_1.png \
app/static/user.png

# 助手    
cp SadTalker/examples/source_image/art_2.png \
app/static/assistant.png
```

现在，你可以执行以下命令来开始使用第一个音频文件创建视频：

```
python \
SadTalker/inference.py \
--driven_audio ../app/static/0.mp3 \
--source_image ../app/static/user.png  \
--enhancer gfpgan
```

对第二个音频文件重复相同的过程：

```
python \
SadTalker/inference.py \
--driven_audio ../app/static/1.mp3 \
--source_image ../app/static/assistant.png  \
--enhancer gfpgan \
--result_dir app/static
```

以此类推。

你可以使用脚本来自动化这个过程（假设你使用的是 `Linux` 并且有 10 个音频文件）：

```bash
#!/bin/bash

# 循环偶数
for i in {0..10..2}; do
    python SadTalker/inference.py \
    --driven_audio app/static/$i.mp3 \
    --source_image app/static/user.png \
    --enhancer gfpgan \
    --result_dir app/static
done

# 循环奇数
for i in {1..10..2}; do
    python SadTalker/inference.py \
    --driven_audio app/static/$i.mp3 \
    --source_image app/static/assistant.png \
    --enhancer gfpgan \
    --result_dir app/static
done
```

结果将是每个音频文件对应一个视频文件，保存在 `static` 目录中。

# 下一步是什么？

在本章中，我们学习了如何使用 `OpenAI` 的模型和 `Weaviate` 创建一个自主的 AI 对 AI 讨论系统。我们还学习了如何使用 AI 头像来可视化对话并使其更具吸引力。我们使用了 `SadTalker` 来创建说话头像，但你也可以使用其他工具，如 `Synthesia`、`Rosebud` 或 `RunwayML`。你也可以使用像 `SadTalker` 和 `DeepFaceLab` 这样的开源工具来制作深度伪造视频。

作为下一步，为了巩固你的理解和技能，你可以实现一个 `AutoGPT` 应用程序，用户可以输入一个主题，该应用程序将生成两个以上 AI 代理之间的对话，每个代理代表该主题的不同观点或专业知识。这些 AI 代理可以模拟小组讨论，提供多样化的见解、论点和视角。例如，在关于气候变化的讨论中，一个代理可以代表环境科学家，另一个代表经济学家，第三个可以是政策制定者。对话将根据输入的主题展开，每个 AI 代理根据其指定的角色进行贡献，从而对该主题进行多方面的探索。

# 后记

感谢你花时间探索 `OpenAI` 生态系统。我相信，这段穿越 AI/ML 前沿领域的旅程，聚焦于 `OpenAI API` 及其配套的工具和技术套件，是富有成效的。

`GPT` 模型代表了我们与自然语言交互方式的重大技术转变，标志着 AI 应用开发领域的一次真正变革。

`GPT` 模型的独特能力及其在适当 AI 框架架构内的潜在应用，使其成为任何工具包中不可或缺的补充。这个工具有可能提供所需的杠杆作用，以推动当前 AI 的边界。

通过加入我的开发者社区[www.faun.dev/join](http://www.faun.dev/join)，保持联系并随时了解 `Python` 和 AI/ML 生态系统的所有最新发展。订阅者每周会收到一份新闻通讯，将精选的最佳读物直接发送到他们的收件箱。这些新闻通讯汇集了 AI 和软件工程社区专家分享的智慧。不要错过这个机会，随时掌握 AI 和软件工程领域不断演变的趋势。

我很高兴能与你一同踏上这段旅程，并期待与你分享更多见解。请随时与我分享你的感想和反馈。我热切期待收到你的来信，并进行有意义的对话。
