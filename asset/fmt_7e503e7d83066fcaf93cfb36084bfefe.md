
`font = cv2.FONT_HERSHEY_DUPLEX`

`cv2.putText(frame, name, (left + 6, bottom - 6), font, 1.0, (255, 255, 255), 1)`

`return frame, name`

`count = 0`

`def main():`

`global register, sampleNum, dataPath, name, Id, course, recognizeFrame`

`sg.ChangeLookAndFeel('LightGreen')`

# 定义窗口布局

`leftpanel = [`

`[sg.Text('人脸识别', size=(20, 1), justification='center', font='Helvetica 20', key='title')],`

`[sg.Image(filename='', key='image')],`

`]`

`rightpanel = [[sg.Text('Id:', size=(10, 1))],`

`[sg.InputText("", key="Id")],`

`[sg.Text('Name:', size=(10, 1))],`

`[sg.InputText("", key="name")],`

`[sg.Text('Course:', size=(10, 1))],`

`[sg.InputText("", key="course")],`

`[sg.Button('1.注册', size=(15, 1), font='Helvetica 14')],`

`[sg.Button('2.更新', size=(15, 1), font='Any 14')],`

`[sg.Button('3.识别', size=(15, 1), font='Helvetica 14')],`

`]`

`layout = [`

`[sg.Column(leftpanel),`

`sg.VSeparator(),`

`sg.Column(rightpanel),`

`]`

`]`

`window = sg.Window('人脸识别系统', location=(100, 100))`

`window.Layout(layout).Finalize()`

`known_face_names, known_face_encodings = getFaces(dataPath)`

`info = ""`

`cap = cv2.VideoCapture(0)`

# `frame = cv2.imread('./data/face 0.0.0.jpg')`

`while True:`

`event, values = window.read(timeout=20, timeout_key='timeout')`

`if event == sg.WIN_CLOSED:`

`break`

`elif event == '1.注册':`

`register = True`

`count = 0`

`elif event == '2.更新':`

`known_face_names, known_face_encodings = getFaces(dataPath)`

`info = "更新完成！"`

`elif event == '3.识别':`

`recognizeFrame = True`

`name = values["name"]`

`Id = values["Id"]`

`course = values["course"]`

`ret, frame = cap.read()`

`if register:`

`createImages(frame, count)`

`info = "正在保存 " + str(count)`

`count = count + 1`

`if count >= sampleNum:`

`row = [Id, name, course]`

`info = writeDatabase(databaseFile, row)`

`register = False`

`if recognizeFrame:`

`frame, info = recogImages(frame, known_face_names,`

`known_face_encodings)`

`imgbytes = cv2.imencode('.png', frame)[1].tobytes()`

`window['image'].update(data=imgbytes)`

`window['title'].update(info)`

# 释放摄像头并关闭窗口

`cap.release()`

`cv2.destroyAllWindows()`

`window.close()`

# 启动主程序 ================

`main()`

## 练习 6.12

修改前面的 Python 程序；不要使用 `database.txt`，而是添加另一个文本框，以便用户可以指定文件名。

## 其他 GUI 开发库

除了 PySimpleGUI 库之外，还有其他几个用于 Python 的 GUI 库。

- **WxPython** 是一个开源的 Python 接口，它将其 wxWidgets 跨平台 GUI 库从原生 C++ 带到了 Python。

  https://www.wxpython.org/

  https://www.tutorialspoint.com/wxpython/index.htm

- **Tkinter** 是 Python 附带的 Tk GUI 工具包的 Python 接口。

  https://wiki.python.org/moin/TkInter

  https://docs.python.org/3/library/tkinter.html

- **JPython** 是 Python 的 Java 实现，它使 Python 脚本能够无缝访问本地机器上的 Java 类库。

  http://www.jython.org

- **PyQt** 是开源小部件工具包 Qt 的 Python 绑定，Qt 是一个流行的 C++ 跨平台应用程序开发框架。

  https://wiki.python.org/moin/PyQt

  https://www.guru99.com/pyqt-tutorial.html

  https://realpython.com/qt-designer-python/

  https://www.tutorialspoint.com/python/python_gui_programming.htm

- **Python GTK+ 3** 提供了 GTK 对象（窗口、小部件等）的 Python 绑定。

  https://python-gtk-3-tutorial.readthedocs.io/en/latest/

- **Pyramid** 是一个简单的 Python Web 框架。

  https://trypyramid.com/

- **Pywebview** 是一个轻量级的跨平台包装器，用于在其原生 GUI 窗口中显示 Web HTML 内容。

  https://github.com/r0x0r/pywebview

- **Pyforms** 是一个 Python 3 框架，用于开发桌面 GUI、终端和 Web 环境的应用程序。

  https://pyforms.readthedocs.io/en/latest/

### 6.3.4 Google FaceNet

Google 的 FaceNet (https://github.com/davidsandberg/facenet) 通过使用 *孪生* 网络在人脸识别方面取得了最先进的性能。孪生网络具有一种架构，包含两个并行的神经网络，每个网络接收不同的输入，其输出被组合以进行预测。

有关 Google FaceNet 的更多详细信息，请参阅以下资源：

https://thedatamage.com/face-recognition-tensorflow-tutorial/

https://missinglink.ai/guides/tensorflow/tensorflow-face-recognition-three-quick-tutorials/

https://machinelearningmastery.com/one-shot-learning-with-siamese-networks-contrastive-and-triplet-loss-for-face-recognition/

https://github.com/davidsandberg/facenet

### 6.4 年龄、性别和情绪检测

在本节中，我们将讨论年龄、性别和情绪检测。

#### 6.4.1 DeepFace

另一个有趣的应用是年龄、性别和情绪检测。DeepFace 仓库是一个很酷的库，它允许你使用不同的深度学习模型来检测人脸、识别人脸、验证和分析人脸，并获取年龄、性别、种族和情绪信息。

要使用它，只需像这样安装库：

```
pip install deepface
```

示例 6.15 是一个简单的 DeepFace 演示示例。它首先展示如何在图像文件 `oldwoman.jpeg` 中检测人脸；然后展示如何验证两张图像 `face11a.jpeg` 和 `face11b.jpeg`，以查看它们是否是同一个人；最后展示如何分析图像文件 `face10.jpeg` 以获取年龄、性别、种族和情绪信息。同样，所有图像均来自 https://www.pexels.com/。

```
# 示例 6.15
from deepface import DeepFace

# 检测人脸 =========================================
detected_face = DeepFace.detectFace("oldwoman.jpeg")

# 验证图像========================================
result = DeepFace.verify("face11a.jpeg", "face11b.jpeg")
print("是否验证通过: ", result["verified"])

# 获取年龄、性别、种族、情绪 =====================
# from deepface import DeepFace
# demography = DeepFace.analyze("perry1.jpg") # 第二个参数不传任何内容将查找所有信息
# demography = DeepFace.analyze("face5.jpeg", ['age', 'gender', 'race', 'emotion']) # 与上面一行相同
demography = DeepFace.analyze("face10.jpeg") # 第二个参数不传任何内容将查找所有信息

print("年龄: ", int(demography["age"]))
print("情绪: ", demography["dominant_emotion"])
print("性别: ", demography["gender"])
print("种族: ", demography["dominant_race"])
```

图 6.12 显示了来自 `oldwoman.jpeg` 文件的原始图像（左）和检测到的人脸（右）。

![](img/0af3630b4fb74ae50fd5239700832216_336_0.png)

**图 6.12：** 来自 `oldwoman.jpeg` 文件的原始图像（左）和检测到的人脸（右）

图 6.13 显示了用于验证是否为同一个人的两张图像 `face11a.jpeg` 和 `face11b.jpeg`。

![](img/0af3630b4fb74ae50fd5239700832216_336_1.png)

**图 6.13：** 用于同一个人验证的两张图像 `face11a.jpeg` 和 `face11b.jpeg`

以下是相应的文本输出，确认 `face11a.jpeg` 和 `face11b.jpeg` 图像是同一个人。

```
是否验证通过:  True
```

图 6.14 显示了 `face10.jpeg`，这是用于年龄、性别、种族和情绪检测的输入文件。

以下是相应的文本输出，显示了来自 `face10.jpeg` 文件的年龄、性别、种族和情绪信息：

```
要执行的操作:  ['emotion', 'age', 'gender', 'race']

查找操作:  0%|          | 0/4 [00:00<?, ?it/s]
操作: emotion:  0%|          | 0/4 [00:00<?, ?it/s]
操作: emotion: 25%|##5 | 1/4 [00:00<00:00, 3.34it/s]
操作: age: 25%|##5 | 1/4 [00:00<00:00, 3.34it/s]
操作: age: 50%|##### | 2/4 [00:01<00:00, 2.09it/s]
操作: gender: 50%|##### | 2/4 [00:01<00:00, 2.09it/s]
操作: gender: 75%|#######5 | 3/4 [00:02<00:00, 1.72it/s]
操作: race: 75%|#######5 | 3/4 [00:02<00:00, 1.72it/s]
操作: race: 100%|##########| 4/4 [00:02<00:00, 1.51it/s]
操作: race: 100%|##########| 4/4 [00:02<00:00, 1.39it/s]
年龄: 29
性别: 女
情绪: 开心
种族: 亚洲人
```

![](img/0af3630b4fb74ae50fd5239700832216_337_0.png)

**图 6.14：** 用于年龄、性别、种族和情绪检测的 `face10.jpeg` 文件

## 练习 6.13

修改前面的 Python 程序，尝试使用不同的照片进行人脸检测、人脸识别以及年龄、性别、种族和情绪检测。评论结果。

你也可以将此程序与网络摄像头一起使用。它将从网络摄像头读取图像；分析图像以获取年龄、性别、种族和情绪信息；然后等待五秒钟并重新开始。只需一行代码！参见示例 6.15a 和图 6.15。

## 示例 6.15A DEEPFACESTREAM.PY 程序

```python
# https://github.com/serengil/deepface
# pip install deepface
# 示例 6.15a 使用 DeepFace 进行在线人脸分析

from deepface import DeepFace
DeepFace.stream(".")
```

![](img/0af3630b4fb74ae50fd5239700832216_338_0.png)

关于 DeepFace 库的更多详情，请参阅以下内容：

https://github.com/serengil/deepface

## 6.4.2 TCS-HumAIn-2019

以下仓库是年龄、性别、情绪和种族检测的一个有趣示例。它是 TCS-HumAIn-2019 竞赛的参赛作品，该竞赛由塔塔咨询服务公司（TCS）（https://www.tcs.com/）组织。

要使用该代码，只需将整个仓库作为压缩文件下载，如图 6.16 所示。默认情况下，压缩文件名为 `TCS-HumAIn-2019-Age-Emotions-Ethnicity-Gender-Predictions-Using-Computer-Vision-master.zip`。只需将文件解压到一个文件夹中；然后从终端软件（如 Windows 命令提示符）进入该文件夹并运行以下 Python 程序：

```bash
python data_preprocessing_and_model_training.py
```

![](img/0af3630b4fb74ae50fd5239700832216_339_0.png)

**图 6.16：** TCS-HumAIn-2019-Age-Emotions-Ethnicity-Gender-Predictions-Using-Computer-Vision GitHub 网站

（来源：https://github.com/akash18tripathi/TCS-HumAIn-2019-Age-Emotions-Ethnicity-Gender-Predictions-Using-Computer-Vision）

该程序将首先根据 `Face_Recognition.json` 文件下载一系列不同年龄、性别、情绪和种族的训练人脸图像，然后使用四个不同的深度学习模型对数据进行训练。人脸图像被调整为 70×70 像素大小。最后，保存训练好的模型。还有一个相同代码的 Jupyter notebook 版本，名为 `data_preprocessing_and_model_training.ipynb`。

训练完成后，你可以运行以下程序来进行年龄、性别、情绪和种族预测：

```bash
python get_predictions.py
```

然而，代码中有两个拼写错误，它们将人脸大小设置为 25×25，在第 78 行：
