

# 用 OpenCV 保存关键事件视频剪辑

> 原文：<https://pyimagesearch.com/2016/02/29/saving-key-event-video-clips-with-opencv/>

[![](img/4e60f93f38be78ccd54fd99fc0727359.png)](https://pyimagesearch.com/wp-content/uploads/2016/02/key_event_demo.gif)

上周的博客文章教我们如何使用 OpenCV 和 Python 将视频写入文件。这是一项了不起的技能，但它也提出了一个问题:

> ***我如何把包含有趣事件的视频剪辑到文件中而不是把整个视频？***

在这种情况下，总体目标是构建一个 ***视频梗概*** ，将视频流中最关键、最显著、最有趣的部分提取到一系列短视频文件中。

什么真正定义了“关键或有趣的事件”完全取决于您和您的应用程序。关键事件的潜在示例包括:

*   在限制进入区检测到运动。
*   入侵者进入你的房子或公寓。
*   一辆汽车在你家附近繁忙的街道上闯红灯。

在每一种情况下，你对*整个*视频捕捉——***不感兴趣，相反，你只想要包含动作的视频剪辑！***

要了解如何使用 OpenCV 捕获关键事件视频剪辑(并构建您自己的视频概要)，请继续阅读。

## 用 OpenCV 保存关键事件视频剪辑

这篇博文的目的是演示当一个*特定动作*发生时，如何*将短视频剪辑写到文件*中。我们将利用从上周关于[用 OpenCV](https://pyimagesearch.com/2016/02/22/writing-to-video-with-opencv/) 写视频到文件的博文中获得的知识来实现这一功能。

正如我在这篇文章的开头提到的，在视频流中定义“关键”和“有趣”的事件完全取决于你的应用程序和你试图构建的整体目标。

你可能对探测房间里的运动感兴趣。监控你的房子。或者创建一个系统来观察交通状况并存储机动车司机违反法律的片段。

作为两者的简单例子:

1.  定义关键事件。
2.  将视频剪辑写入包含事件的文件。

我们将处理一个视频流，并寻找这个绿色球的出现:

[![Figure 1: An example of the green ball we are going to detect in video streams.](img/a809e07675f7af8d20580bede0695194.png)](https://pyimagesearch.com/wp-content/uploads/2016/02/key_event_green_ball.jpg)

**Figure 1:** An example of the green ball we are going to detect in video streams.

如果这个绿色的球出现在我们的视频流中，我们将打开一个新的文件视频(基于发生的时间戳)，将剪辑写入文件，然后一旦球从我们的视野中消失，就停止写入过程。

此外，我们的实现将具有许多理想的特性，包括:

1.  在动作发生前几秒 ***向我们的视频文件写入帧。***
2.  在动作结束后几秒钟 ***编写帧文件——在这两种情况下，我们的目标不仅是捕捉*整个事件*，还包括事件*的*上下文。***
3.  利用线程来确保我们的主程序在输入流和输出视频剪辑文件上执行 I/O 时不会变慢。
4.  利用内置的 Python 数据结构，比如`deque`和`Queue`，所以我们不需要依赖外部库(当然，除了 OpenCV 和 [imutils](https://github.com/jrosebr1/imutils) )。

## 项目结构

在我们开始实现我们的关键事件视频编写器之前，让我们看一下项目结构:

```py
|--- output
|--- pyimagesearch
|    |--- __init__.py
|    |--- keyclipwriter.py
|--- save_key_events.py
```

在`pyimagesearch`模块中，我们将在`keyclipwriter.py`文件中定义一个名为`KeyClipWriter`的类。这个类将处理从一个输入视频流中接收帧，并以一种安全、高效和线程化的方式将它们写入文件。

驱动程序脚本`save_key_events.py`将定义“有趣事件”的标准(即绿色球进入摄像机视野)，然后将这些帧传递给`KeyClipWriter`，后者将创建我们的视频概要。

### 关于 Python + OpenCV 版本的快速说明

这篇博文假设你使用的是 *Python 3+* 和 *OpenCV 3* 。正如我在上周的帖子的[中提到的，我无法让`cv2.VideoWriter`函数在我的 OpenCV 2.4 安装上工作，所以在几个小时的摸索之后，我最终放弃了 OpenCV 2.4，坚持使用 OpenCV 3。](https://pyimagesearch.com/2016/02/22/writing-to-video-with-opencv/)

本课中的代码在技术上与 Python 2.7 的*兼容(同样，假设你使用的是带有 OpenCV 3 绑定的 Python 2.7)，但是你需要修改一些`import`语句(我会在后面指出)。*

### 使用 OpenCV 将关键/有趣的视频剪辑写入文件

让我们开始复习我们的`KeyClipWriter`课:

```py
# import the necessary packages
from collections import deque
from threading import Thread
from queue import Queue
import time
import cv2

class KeyClipWriter:
	def __init__(self, bufSize=64, timeout=1.0):
		# store the maximum buffer size of frames to be kept
		# in memory along with the sleep timeout during threading
		self.bufSize = bufSize
		self.timeout = timeout

		# initialize the buffer of frames, queue of frames that
		# need to be written to file, video writer, writer thread,
		# and boolean indicating whether recording has started or not
		self.frames = deque(maxlen=bufSize)
		self.Q = None
		self.writer = None
		self.thread = None
		self.recording = False
```

我们从在**2-6 行**导入我们需要的 Python 包开始。本教程假设你使用的是 Python 3，所以如果你使用的是 Python 2.7，你需要将**第 4 行**从`from queue import Queue`改为简单的`import Queue`。

**第 9 行**定义了我们的`KeyClipWriter`的构造函数，它接受两个可选参数:

*   `bufSize`:内存缓冲区中缓存的最大帧数。
*   `timeout`:一个整数，表示当(1)将视频剪辑写入文件和(2)没有准备好写入的帧时休眠的秒数。

然后我们在第 18-22 行初始化四个重要的变量:

*   `frames`:用于存储最近从视频流中读取的最多`bufSize`帧的缓冲器。
*   `Q`:一个“先入先出”( [FIFO](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)) ) Python [队列数据结构](https://docs.python.org/3/library/queue.html)，用于保存等待写入视频文件的帧。
*   `writer`:用于将帧实际写入输出视频文件的`cv2.VideoWriter`类的实例化。
*   `thread`:一个 Python `Thread`实例，我们将在将视频写入文件时使用它(以避免代价高昂的 I/O 延迟)。
*   `recording`:布尔值，表示我们是否处于“录制模式”。

接下来，让我们回顾一下`update`方法:

```py
	def update(self, frame):
		# update the frames buffer
		self.frames.appendleft(frame)

		# if we are recording, update the queue as well
		if self.recording:
			self.Q.put(frame)
```

`update`函数需要一个参数，即从视频流中读取的`frame`。我们获取这个`frame`，并将其存储在我们的`frames`缓冲区中(**第 26 行**)。如果我们已经处于录制模式，我们还会将`frame`存储在`Queue`中，这样它就可以刷新到视频文件(**第 29 行和第 30 行**)。

为了开始实际的视频剪辑记录，我们需要一个`start`方法:

```py
	def start(self, outputPath, fourcc, fps):
		# indicate that we are recording, start the video writer,
		# and initialize the queue of frames that need to be written
		# to the video file
		self.recording = True
		self.writer = cv2.VideoWriter(outputPath, fourcc, fps,
			(self.frames[0].shape[1], self.frames[0].shape[0]), True)
		self.Q = Queue()

		# loop over the frames in the deque structure and add them
		# to the queue
		for i in range(len(self.frames), 0, -1):
			self.Q.put(self.frames[i - 1])

		# start a thread write frames to the video file
		self.thread = Thread(target=self.write, args=())
		self.thread.daemon = True
		self.thread.start()
```

首先，我们更新我们的`recording`布尔值来表明我们处于“记录模式”。然后，我们使用提供给`start`方法的`outputPath`、`fourcc`和`fps`以及帧空间尺寸(即宽度和高度)来初始化`cv2.VideoWriter`。关于`cv2.VideoWriter`参数的完整回顾，[请参考这篇博文](https://pyimagesearch.com/2016/02/22/writing-to-video-with-opencv/)。

**第 39 行**初始化我们的`Queue`，用来存储准备写入文件的帧。然后，我们循环我们的`frames`缓冲区中的所有帧，并将它们添加到队列中。

最后，我们生成一个单独的线程来处理将帧写入视频——这样我们就不会因为等待 I/O 操作完成而减慢我们的主视频处理流水线。

如上所述，`start`方法创建了一个新线程，调用用于将`Q`中的帧写入文件的`write`方法。让我们来定义这个`write`方法:

```py
	def write(self):
		# keep looping
		while True:
			# if we are done recording, exit the thread
			if not self.recording:
				return

			# check to see if there are entries in the queue
			if not self.Q.empty():
				# grab the next frame in the queue and write it
				# to the video file
				frame = self.Q.get()
				self.writer.write(frame)

			# otherwise, the queue is empty, so sleep for a bit
			# so we don't waste CPU cycles
			else:
				time.sleep(self.timeout)
```

第 53 行开始一个无限循环，将继续轮询新帧并将它们写入文件，直到我们的视频录制完成。

第 55 和 56 行检查记录是否应该停止，如果是，我们从线程返回。

否则，如果`Q`不为空，我们抓取下一帧并将其写入视频文件(**第 59-63 行**)。

如果在`Q`中没有帧，我们就睡一会儿，这样我们就不会不必要地浪费 CPU 周期旋转(**第 67 行和第 68 行**)。这是*特别重要的*当使用`Queue`数据结构时，它是*线程安全的*，这意味着我们必须在更新内部缓冲区之前获取一个锁/信号量。如果我们在缓冲区为空时不调用`time.sleep`，那么`write`和`update`方法将不断地争夺锁。相反，最好让写入程序休眠一会儿，直到队列中有一堆帧需要写入文件。

我们还将定义一个`flush`方法，该方法简单地获取`Q`中剩余的所有帧，并将它们转储到文件中:

```py
	def flush(self):
		# empty the queue by flushing all remaining frames to file
		while not self.Q.empty():
			frame = self.Q.get()
			self.writer.write(frame)
```

当视频录制完成后，我们需要立即将所有帧刷新到文件中时，就会使用这样的方法。

最后，我们定义下面的`finish`方法:

```py
	def finish(self):
		# indicate that we are done recording, join the thread,
		# flush all remaining frames in the queue to file, and
		# release the writer pointer
		self.recording = False
		self.thread.join()
		self.flush()
		self.writer.release()
```

这个方法表示记录已经完成，将 writer 线程与主脚本连接，将`Q`中的剩余帧刷新到文件，最后释放`cv2.VideoWriter`指针。

既然我们已经定义了`KeyClipWriter`类，我们可以继续讨论用于实现“关键/有趣事件”检测的驱动程序脚本。

### 用 OpenCV 保存关键事件

为了让这篇博文简单易懂，我们将把这个绿色球进入我们的视频流定义为“关键事件”:

[![Figure 2: An example of a key/interesting event in a video stream.](img/4e60f93f38be78ccd54fd99fc0727359.png)](https://pyimagesearch.com/wp-content/uploads/2016/02/key_event_demo.gif)

**Figure 2:** An example of a key/interesting event in a video stream.

一旦我们看到这个绿球，我们将调用`KeyClipWriter`将包含绿球的所有帧写入文件。本质上，这将为我们提供一组简短的视频剪辑，它们巧妙地总结了*整个*视频流的事件——简而言之， ***一个视频概要*** 。

当然，您可以使用这段代码作为样板/起点来定义您自己的操作——我们将简单地使用“绿球”事件，因为我们之前在 PyImageSearch 博客上多次报道过它，包括[跟踪对象移动](https://pyimagesearch.com/2015/09/21/opencv-track-object-movement/)和[球跟踪](https://pyimagesearch.com/2015/09/14/ball-tracking-with-opencv/)。

在您继续本教程的其余部分之前，请确保您的系统上安装了 [imutils](https://github.com/jrosebr1/imutils) 软件包:

```py
$ pip install imutils
```

这将确保您可以使用`VideoStream`类来创建对内置/USB 网络摄像头和 Raspberry Pi 摄像头模块的[统一访问。](https://pyimagesearch.com/2016/01/04/unifying-picamera-and-cv2-videocapture-into-a-single-class-with-opencv/)

让我们开始吧。打开`save_key_events.py`文件并插入以下代码:

