
# 使用 YOLOv5 进行自定义道路损伤检测

## 运行检测

执行以下命令来运行检测：

```
python yolov5/detect.py --source 数据/测试/ --weights yolov5/runs/train/roadtraintmodel4/weights/best.pt --conf 0.25 --name RoadTestModel
```

- `--source` 是测试图像和视频所在的位置。
- `--weights` 是已训练的最佳权重的位置。
- `--name` 是可以找到测试输出的文件夹的名称，这可以在 `yolov5` 的 `runs` 文件夹中再次找到。

![](img/4fa393c4908f04ac91b88ef793beb969.png)

输出文件与输入测试文件同名。

注意到名为 `detect` 的新文件夹了吗？这是输出将被存储的地方。代码的输出如下所示：

![](img/82e187ec0deb234d086cdcb8eb237f56.png)

告诉您输出存储在哪里。

输出文件如下所示：

![](img/d9410c6889ddaf1089f80a47b01a378d.png)

检测输出图像。

就是这样！您已经能够在自定义数据集上训练和测试 `yolov5` 对象检测模型。

## 奖励部分：Streamlit 应用程序

如果我们能把这作为一个应用程序与全世界分享，那就太好了。你只需上传任何道路的图像，它就会给出道路受损的区域。我们可以使用 `streamlit` 做到这一点。

![](img/df3c548a92d292a00524542eb4effe77.png)

行动中的简化应用。

关于 `streamlit` 中编码的更详细的解释，请看这篇[文章](/deep-learning-a692669f6f42)，并转到作为 Streamlit 应用程序托管的*部分（本地和云中）。*这个应用程序的代码以类似的格式编写。我在这里附上 `streamlit` 应用的 [GitHub repo](https://github.com/ashhadulislam/medium_road_analysis)。你可以试试这里的 app。

## 遗言

如果你坚持到了最后，那么恭喜你——我希望这段时间花得值，你可以利用本文分享的知识开发出一些很棒的应用程序。请随时与我在 `ashhadulislam@gmail.com` 取得联系，提出意见或改进建议。

下次见。
