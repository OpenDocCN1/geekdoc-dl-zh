
以下是 Edge Impulse 网站及其对应的 Arduino Nano 33 BLE Sense 的 GitHub 网站：

```
https://docs.edgeimpulse.com/docs/arduino-nano-33-ble-sense
https://github.com/edgeimpulse/firmware-arduino-nano-33-ble-sense
```

上手 TinyML 的最佳方式是关注有趣的 Arduino 博客，如下所示。它逐步向你展示如何在 Arduino Nano 33 开发板上训练 TensorFlow Lite Micro 模型，如何识别语音命令以及手势（如握拳、出拳和勾拳）。

```
https://blog.arduino.cc/2019/10/15/get-started-with-machine-learning-on-arduino/
```

以下是使用 TinyML 训练手势识别模型的步骤：

### 步骤 1. 下载并设置 Arduino IDE

下载并安装 Arduino IDE：

```
https://arduino.cc/downloads
```

从 Arduino IDE 中，从 Boards Manager 搜索并安装 Nano BLE 开发板。

从 Library Manager 搜索并安装 `Arduino_TensorFlowLite` 库和 `Arduino_LSM9DS1` 库。

### 步骤 2. 从 Arduino 开发板流式传输传感器数据

从以下链接下载 `IMU_Capture.ino`，并在 Arduino IDE 中打开它。编译并将其上传到开发板。

```
https://github.com/arduino/ArduinoTensorFlowLiteTutorials/blob/master/GestureToEmoji/ArduinoSketches/IMU_Capture/IMU_Capture.ino
```

在 Arduino IDE 中，打开串口监视器。

手持开发板做出 10 个出拳手势，然后将串口监视器中的数据复制并粘贴到一个名为 `punch.csv` 的新文本文件中。

清除控制台窗口输出，做出 10 个弯曲手势，并将数据保存在名为 `flex.csv` 的文件中。

重复上一步，制作10个钩形手势，并将数据保存到名为 `hook.csv` 的文件中。

### 步骤 3：在 TensorFlow 中训练

打开以下 Google Colab 笔记本；将其复制到你自己的 Google Colab 账户；上传三个文件 `punch.csv`、`flex.csv` 和 `hook.csv`；并运行代码。

```
https://colab.research.google.com/github/arduino/ArduinoTensorFlowLiteTutorials/blob/master/GestureToEmoji/arduino_tinyml_workshop.ipynb
```

代码应生成两个文件：`model.h` 和 `gesture_model.tflite`。将这两个文件下载到本地文件夹。

### 步骤 4：手势识别

从以下链接下载 `IMU_Classifier.ino`。将其保存到一个目录中。复制 `model.h` 文件和 `gesture_model.tflite` 文件。使用 Arduino IDE 编译并运行代码。

```
https://github.com/arduino/ArduinoTensorFlowLiteTutorials/blob/master/GestureToEmoji/ArduinoSketches/IMU_Classifier/IMU_Classifier.ino
```

现在，你应该能从 Arduino IDE 串行监视器中看到手势识别结果。

### Arduino Portenta H7

另一款令人印象深刻的、能够运行 TensorFlow Lite 模型的 Arduino 开发板是 Arduino Portenta H7。它的主处理器具有两个并行核心：一个运行在 480 MHz 的 Cortex M7 和一个运行在 240 MHz 的 Cortex M4。这两个核心通过远程过程调用（RPC）无缝通信。主处理器还集成了片上 GPU 以及专用的 JPEG 编码器和解码器。Portenta H7 配备了 3 个 16 位分辨率的 ADC（最多 36 个通道，最高 3.6 MSPS）、2 个 12 位 DAC（1 MHz）、USB-C，以及内置的 WiFi 802.11b/g/n 和蓝牙 5.1 BR/EDR/LE。它支持 MicroPython 和 JavaScript 语言。

```
https://store.arduino.cc/portenta-h7
https://github.com/ARM-software/developer/tree/master/projects/portenta_person_detection
```

## 12.8.3 树莓派

树莓派是我最喜欢的单板计算设备之一。借助树莓派及其摄像头，你可以构建一个可教学的机器来识别你的身体手势，例如以下链接中的教程。

```
https://developer.arm.com/solutions/machine-learning-on-arm/developer-material/how-to-guides/teach-your-raspberry-pi-yeah-world/run-your-new-network
```

以下是步骤：

1. 安装所有库。

```
sudo apt update
sudo apt install python3-dev python3-pip
sudo apt install libatlas-base-dev    # numpy所需
sudo apt install libhdf5-dev
sudo pip3 install -U virtualenv        # 系统级安装
sudo pip3 install --no-cache-dir tensorflow
```

2. 验证 TensorFlow。

```
python3 -c "import tensorflow as tf; tf.enable_eager_execution();
print(tf.reduce_sum(tf.random_normal([1000, 1000])))"
```

3. 安装 ARM 训练脚本。

```
git clone https://github.com/ARM-software/ML-examples.git
cd ML-examples/yeah-world
```

4. 预览树莓派摄像头。

```
python3 preview.py
```

5. 录制 15 秒双手举起的视频。

```
mkdir example
python record.py example/yeah 15
```

6. 录制 15 秒双手放下的视频。

```
python3 record.py example/sitting 15
```

7. 录制 15 秒随机姿势的视频。

```
python3 record.py example/random 15
```

8. 在数据上训练网络。

```
python3 train.py example/model.h5 example/yeah example/sitting
example/random
```

9. 运行你的新网络。

```
python3 run.py example/model.h5
```

接下来，在空中挥动双手，放下双手，并做一些随机姿势。控制台应打印出预测结果：

- 0：欢呼。
- 1：在视野中但未欢呼。
- 2：随机行为。

以下展示了另一个示例，使用树莓派作为图像分类器。

```
https://www.instructables.com/Image-Recognition-With-TensorFlow-on-Raspberry-Pi/
```

以下是步骤：

1. 更新系统。

```
sudo apt-get update
sudo apt-get upgrade
```

2. 显示 Python 3 版本。

```
python3 --version
```

3. 安装 libatlas 库（ATLAS - 自动调优线性代数软件）。

```
sudo apt install libatlas-base-dev
```

4. 安装 TensorFlow。

```
pip3 install tensorflow
```

5. 克隆 TensorFlow 仓库。

```
git clone https://github.com/tensorflow/models.git
cd models/tutorials/image/imagenet
```

6. 在默认图像上运行图像分类代码。

```
python3 classify_image.py
```

或者，在自定义图像上运行图像分类代码

```
python3 classify_image.py --image_file=/home/pi/Downloads/TensorImageTest1.jpg
```

## 12.9 创建移动 AI 应用

MIT App Inventor 2 是由 Google 和 MIT 开发的在线平台。借助 MIT App Inventor 2，你可以通过使用积木式编程轻松开发手机应用。目前它仅支持 Android 手机应用，但计划扩展到 Apple iOS 手机。

以下展示了 MIT App Inventor 网站上的人工智能，其中展示了几个 AI 示例。

```
https://appinventor.mit.edu/explore/ai-with-mit-app-inventor
```

以下是一个简单的个人图像分类示例，包含分步说明：

```
https://appinventor.mit.edu/explore/resources/ai/personal-image-classifier-part1
```

### 步骤 1：训练模型

打开浏览器，访问 `https://classifier.appinventor.mit.edu/oldpic/`。

按照说明创建几个个人图像类别，例如微笑、惊讶和皱眉。训练模型并下载 `model.mdl` 模型文件。

### 步骤 2：执行个人图像分类

从以下链接下载名为 `PIC.aia` 的个人图像分类（PIC）项目模板文件：

```
http://bit.ly/2BYiNoG
```

访问 `http://appinventor.mit.edu/` 并将 `PIC.aia` 文件导入你的项目。

将模型文件 `model.mdl` 上传到项目中。

构建项目并创建二维码。扫描二维码以在手机上下载并安装应用。

以下是关于 MIT App Inventor 2 扩展的更多信息：

```
http://ai2.appinventor.mit.edu/reference/other/extensions.html
```

以下是关于 Google 可教学机器的更多信息：

```
https://teachablemachine.withgoogle.com/
```

以下是关于儿童 AI 资源的更多信息：

```
https://machinelearningforkids.co.uk/#!/links
```

Thunkable.com 是另一个基于网络的移动应用开发平台，支持 Google Android、Apple iOS 和 Windows 手机（参见以下链接）。与 MIT App Inventor 2 类似，无需编码。

```
https://thunkable.com/#/
```

你也可以使用以下软件来开发移动应用：

- OpenCV for Android

  ```
  https://opencv.org/android/
  ```

- TensorFlow for Android

  ```
  https://www.tensorflow.org/lite/guide/android
  ```

- Mediapipe for Android and iOS

  ```
  https://google.github.io/mediapipe/getting_started/android.html
  https://google.github.io/mediapipe/getting_started/ios.html
  ```

## 12.10 量子 AI

量子计算多年来一直是一个热门研究课题。量子计算基于量子现象，如叠加和纠缠来执行计算。基于量子物理的计算机被称为*量子计算机*。

传统计算机基于二进制系统，称为*比特*。你可以想象一个比特就像一个开关，可以打开和关闭，以表示零和一。所有的软件程序、所有的照片和所有的文件最终在计算机中都以比特的形式表示，即一和零的组合。

量子计算机不使用比特，而是使用量子比特。有关比特和量子比特，请参见图 12.14。量子比特不仅可以是零或一，还可以处于叠加态，即它们可以同时是零和一，或者介于两者之间的某个状态。量子计算机使用具有量子特性的粒子来表示量子比特，这些粒子通常需要冷却到接近绝对零度。你可以将量子比特想象成一枚旋转的硬币；它可能是正面或反面，或者介于两者之间，直到你停止硬币。然后它就会变成正面或反面。量子比特可以不仅仅是零和一，这正是量子计算机如此强大的原因。

![](img/0af3630b4fb74ae50fd5239700832216_686_0.png)

量子计算可能改变我们的生活。它有望变革医疗、破解加密、并彻底改变通信与人工智能领域。全球范围内，IBM、微软、谷歌和百度等公司都在竞相构建自己的量子计算机。

IBM 是首家大规模构建量子计算机的公司。其最新的量子计算机拥有 53 个量子比特。这些量子比特是通过在真空环境中捕获原子实现的，环境温度接近绝对零度（-273°C），并与地球磁场隔绝。

以下展示了 IBM 量子计算工具网站。

```
https://www.ibm.com/quantum-computing/tools
```

IBM 开发了一个名为 Qiskit 的量子计算工具包，如下方链接所示。借助 Qiskit，你可以离线编写量子计算模拟代码，或在真实的 IBM 量子计算机上在线运行代码。

```
https://qiskit.org/
```

基于 Qiskit，IBM 提供了 IBM Quantum Composer 和 IBM Quantum Lab 这两个在线平台，允许公众和高级用户访问基于云的量子计算服务。

IBM Quantum Composer 允许用户使用符号来组合量子计算程序，就像谱曲一样；参见图 12.15。

![](img/0af3630b4fb74ae50fd5239700832216_687_0.png)

（来源：https://quantum-computing.ibm.com/composer/files/new）

IBM Quantum Lab 允许用户使用 Python 编写量子计算程序；它还提供了 Qiskit-Textbook、Qiskit-Tutorial 以及许多有用的示例，例如量子增强支持向量机（QSVM）。它还允许用户在真实的 IBM 量子计算机上运行代码，如图 12.16 所示。

![](img/0af3630b4fb74ae50fd5239700832216_688_0.png)

图 12.16：IBM 量子计算实验室网站

（来源：https://quantum-computing.ibm.com/lab）

谷歌是另一家大力投资量子计算的公司；参见以下链接。

```
https://quantumai.google/
```

谷歌在 2019 年 10 月宣称实现了量子霸权，当时谷歌开发了一个名为“悬铃木”的 54 量子比特处理器，在实验中仅用 200 秒就完成了目标计算，而世界上最快的超级计算机完成类似输出则需要 1 万年；详细报告参见图 12.17。

以下展示了谷歌 TensorFlow 量子计算网站。

```
https://www.tensorflow.org/quantum
```

2020 年 12 月，中国科学技术大学的一个团队也宣称实现了量子霸权，他们使用了一个名为“九章”的 76 量子比特系统，其计算速度比经典超级计算机快 100 万亿倍。与需要冷却到接近绝对零度的 IBM 和谷歌量子计算机不同，“九章”基于光子，可以在环境温度下工作；详细报告参见图 12.18。

## 656 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_689_0.png)

左图：安装在低温恒温器中的“悬铃木”处理器的艺术渲染图。（高分辨率版本；Forest Stearns，谷歌 AI 量子驻场艺术家）右图：“悬铃木”处理器的照片。（高分辨率版本；Erik Lucero，研究科学家兼量子硬件生产负责人）

图 12.17：谷歌在 2019 年宣称实现了量子计算霸权。

（来源：https://ai.googleblog.com/2019/10/quantum-supremacy-using-programmable.html）

![](img/0af3630b4fb74ae50fd5239700832216_689_1.png)

图 12.18：关于中国科学技术大学宣称实现量子霸权的新闻报道

（来源：https://www.futuretimeline.net/blog/2020/12/5-quantum-supremacy-china-2020.htm）

百度也通过其 PaddlePaddle 框架提供量子计算服务；参见以下链接。它提供了一个构建和训练量子神经网络（QNNs）的平台，支持组合优化、量子化学和其他前沿量子应用。它声称是中国首个支持量子机器学习的深度学习框架。

```
https://github.com/PaddlePaddle/Quantum
```

## 12.11 总结

本章介绍了一些 AI 的高级主题。对于简单的 AI 应用，你可以基于 CPU 在标准计算机上训练和运行模型。要训练更大的模型，最好在 GPU 和 TPU 上运行。IPU 是一种新型的 AI 计算硬件基础设施，具有改进的性能和更高的成本效益。

云计算是许多业务的未来趋势，三大云计算服务提供商是亚马逊 AWS、微软 Azure 和谷歌 GCP，其次是甲骨文、IBM 和百度。

Web 应用也日益流行。你可以使用 Django、Flask、Streamlit 以及许多其他库和框架来开发基于 Web 的 AI 应用。
