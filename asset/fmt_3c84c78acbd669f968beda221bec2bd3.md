

# 部署用于梯度深度学习的 Flask 应用程序

> 原文：<https://blog.paperspace.com/deployment-gan-to-flask/>

在上周的教程中，[我们介绍了如何在渐变笔记本上使用令人惊叹的 GFP-GAN 神经网络，从根本上提升受损或低质量照片的质量。这种模型的用例比你通常在前沿 ML 项目中看到的要明显得多；恢复这些图像质量的愿望正在迅速增长，这些图像可能是传家宝，也可能是低质量的模因素材。这在很多社交媒体社区中尤其明显。](https://blog.paperspace.com/restoring-old-photos-using-gfp-gan/)

在今天的教程中，我们将从上周的教程中吸取教训，并将其应用于构建一个基本的 Flask 应用程序，然后使用渐变部署来访问浏览器中的 API。这将让我们访问一个简单的界面，在这里我们可以快速上传照片，并通过 GFP-GAN 在两步过程中进行处理和恢复。

在本教程结束时，您将知道如何编写 Flask 应用程序来部署 PyTorch 模型 [GFP-GAN](https://github.com/gradient-ai/GFPGAN) ，如何编写和创建必要的 Docker 文件并将其上传到 Dockerhub 以访问 Gradient，以及如何使用部署将 Flask 应用程序转变为云 GPU 增压的原型网页。

请务必阅读陶昕等人之前的博客和论文。

完成此操作的工作流程如下：

- 设置本地环境
- 在 Docker 容器中创建 flask 应用程序
- 在本地测试并推送到 Dockerhub
- 使用图像在梯度上部署
- 还原照片！

![](img/19f2ae89517e7e7ddc2c3ee4c1fec917.png)

Sample of GFP-GANs capabilities on a sample from Reddit

## 建立

首先，我们需要进行一些安装。这些是运行 GFP-GAN 所需的所有库：

```py
torch>=1.7
numpy<1.21  # numba requires numpy<1.21,>=1.17
opencv-python
torchvision
scipy
tqdm
lmdb
pyyaml
tb-nightly
yapf
Flask

#These four have to be installed directly for reasons I haven't been able to figure out (see Dockerfile section)
opencv-python-headless
realesrgan==0.2.2.4
pip install basicsr
facexlib
```

其中大部分将使用一个`requirements.txt`脚本来安装，它们是在 Flask 应用程序上运行模型以及在本地机器上测试模型所必需的。安装完成后，打开您喜欢的代码编辑器。

此时，继续将 [GFP-GAN repo](https://github.com/gradient-ai/GFPGAN) 克隆到您的本地机器上。在您的编辑器中打开 GFP-GAN repo 的工作区，并导航到文件`app.py`。这就是 Flask 应用程序的结构所在。

## 烧瓶应用程序

```py
import sys
import io
import json
import argparse
import cv2
import glob
import numpy as np
import os
from basicsr.utils import imwrite
from os import listdir
from os.path import isfile, join
from werkzeug.utils import secure_filename

import torch
import torchvision.transforms as transforms
from PIL import Image

from flask import Flask, request, render_template, redirect, url_for

from gfpgan import GFPGANer 
```

这些都是运行这个示例应用程序所需的导入。GFP-GAN 是用 PyTorch 编写的，所以容器运行也需要 Torch 和 torchvision。其余的用来确保 Flask 应用程序正常运行。

```py
UPLOAD_FOLDER = 'inputs/whole_imgs'
ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg', 'gif'}

app = Flask(__name__,static_folder='results')
app.config['UPLOAD_FOLDER'] = UPLOAD_FOLDER
```

下一个代码块用于实例化我们的 Flask 应用程序。在这个过程中，我们将`whole_imgs`目录指定为上传文件的目的地，并将结果目录指定为保存 HTML 显示的静态图像。这些图像仅限于更常见的类型，以确保在训练中没有任何问题。

```py
@app.route("/", methods = ['GET', 'POST'])
def index():
    return render_template("index.html")

def allowed_file(filename):
    return '.' in filename and \
           filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

@app.route("/upload", methods = ['GET', 'POST'])
def upload_file():
	# Clear the input and source folders, and dump previous images to saved. You can build another app route to take advantage of these saved images as needed.
    source = 'inputs/whole_imgs/'
    destination = 'inputs/saved/'
    out = 'results/restored_imgs'
    for f in os.listdir(source):
        os.remove(os.path.join(source, f))
    for f in os.listdir(destination):
        os.remove(os.path.join(destination, f))
    for f in os.listdir(out):
        os.remove(os.path.join(out, f))
    # Get the file upload
    if request.method == 'POST':
        # check if the post request has the file part
        if 'file' not in request.files:
            print('No file part')
            return redirect(request.url)
        file = request.files['file']
        # If the user does not select a file, the browser submits an
        # empty file without a filename.
        if file.filename == '':
            print('No selected file')
            return redirect(request.url)
        if file and allowed_file(file.filename):
            filename = secure_filename(file.filename)
            file.save(os.path.join(app.config['UPLOAD_FOLDER'], filename))
            return redirect(url_for('main', name=filename))
    #HTML form for uploading the file to the app
    return '''
    <!doctype html>
    <title>Upload new File</title>
    <h1>Upload new File</h1>
    <form method=post enctype=multipart/form-data>
      
      
    </form>
    '''
```

新网站的`/upload` API 端点是用户能够直接上传他们选择由 GFP-GAN 增强和恢复的文件的地方。这些脚本获取文件，确保其与模型的兼容性，并将其上传到应用程序从中提取恢复内容的目录中。这一切都采取了传统的“选择文件”按钮的形式，然后是“上传”按钮。

