
# SqueezeNet on NCS

```py
$ python pi_ncs_deep_learning.py --graph graphs/squeezenetgraph \
	--dim 227 --labels synset_words.txt --image images/barbershop.png
[INFO] finding NCS devices...
[INFO] found 1 devices. device0 will be used. opening device0...
[INFO] loading the graph file into RPi memory...
[INFO] allocating the graph on the NCS...
[INFO] classification took 0.085902 seconds
[INFO] 1\. label: barbershop, probability: 0.94482
[INFO] 2\. label: restaurant, probability: 0.013901
[INFO] 3\. label: shoe shop, probability: 0.010338
[INFO] 4\. label: tobacco shop, probability: 0.005619
[INFO] 5\. label: library, probability: 0.0035152
```

# GoogLeNet on NCS

```py
$ python pi_ncs_deep_learning.py --graph graphs/googlenetgraph \
	--dim 224 --labels synset_words.txt --image images/barbershop.png
...
```

# AlexNet on NCS

```py
$ python pi_ncs_deep_learning.py --graph graphs/alexnetgraph \
	--dim 227 --labels synset_words.txt --image images/barbershop.png
...
```

**注意:** 为了使用 NCS，你必须有一个装载了 Raspbian（最好是 Stretch）的 Raspberry Pi，并且按照这篇博文中的说明安装了 NCS API-only 模式工具链。或者，你可以使用 Ubuntu 机器或虚拟机。

请**注意两个 Notes 以上**。你需要两张 **独立的** microSD 卡来完成这些实验。NCS 纯 API 模式工具链使用 OpenCV 2.4，因此没有新的 DNN 模块。您不能在 NCS 中使用虚拟环境，因此您需要完全隔离的系统。帮自己一个忙，弄几张备用的 microSD 卡——我喜欢 [32 GB 98MB/s 卡](http://amzn.to/2EuK6tD)。双引导你的 Pi 可能是一个选择，但我从未尝试过，也不想处理分区 microSD 卡的麻烦。

现在将结果汇总在一张表中：

[![](img/69e4ac3c7237a34e4999a9f8113330df.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/ncs-benchmark-table.png)

**Figure 5:** Intel NCS with the Raspberry Pi benchmarks. I compared classification using the Pi CPU and using the Movidius NCS. On ImageNet, the NCS achieves a 395 to 545% speedup.

与使用 Pi 的 CPU 进行分类相比，NCS 在 Pi 上的速度明显更快，在 GoogLeNet 上实现了 6.45 倍的加速（545%）。NCS 肯定会给更大的网络带来显著的速度，比如这里比较的三个网络。

**注:** 树莓 Pi 上收集的结果使用了我的[优化的 OpenCV 安装指令](https://pyimagesearch.com/2017/10/09/optimizing-opencv-on-the-raspberry-pi/)。如果你没有使用优化的 OpenCV 安装，你会看到加速在 **10-11x 的范围内！**

当比较我的 MacBook Pro 和 Ubuntu 虚拟机与我的 MBP 上的 SDK 虚拟机时，性能更差——这是意料之中的，原因有很多。

首先，我的 MBP 有一个更强大的 CPU。事实证明，在 CPU 上运行完整的推理要比将图像从 CPU 移动到 NCS，然后将结果拉回来的额外开销更快。

第二，当对虚拟机进行 USB 直通时，存在 USB 开销。VirtualBox USB passthrough 也不支持 USB 3。

值得注意的是，树莓派 3 B 有 USB 2.0。如果你真的想要单板计算机设置的速度，选择支持 USB 3.0 的机器。如果您进行基准测试，数据传输速度本身就很明显。

当我们比较实时视频 FPS 基准时，下周的结果将更加明显，所以请务必在周一回来查看。

## 从这里去哪里？

我很快会带着另一篇博文回来，与你分享如何为 Movidius NCS 生成你自己的自定义图形文件。

我还将描述如何使用 Movidius NCS 在实时视频中执行对象检测，我们将对 FPS 加速进行基准测试和比较，我想您会对此印象深刻。

与此同时，请务必查看 Movidius 博客和 TopCoder 竞赛。

### GitHub 上的 Movidus 博客

英特尔和 Movidius 正在 GitHub 上更新他们的博客。请务必将他们的页面加入书签和/或订阅 RSS：

[developer.movidius.com/blog](http://developer.movidius.com/blog)

你也可以登录 GitHub，点击 Movidius repos 上的“观看”按钮：

- [github.com/movidius/ncsdk](https://github.com/movidius/ncsdk)
- [github.com/movidius/ncappzoo](https://github.com/movidius/ncappzoo)

### TopCoder 竞赛

[![](img/9f7ba7b315f433a4bf042bd41b7ecd36.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/topcoder.png)

**Figure 5:** Earn up to $8,000 with the Movidius NCS on TopCoder.

您有兴趣挑战英特尔 Movidius 神经计算棒的极限吗？

英特尔正在赞助一项关于 TopCoder 的[竞赛](https://community.topcoder.com/tc?module=MatchDetails&rd=17058)。

有 **$20，000** 的奖品可供争夺（**第一名赢得 $8，000**）！

注册和提交截止日期为 **2018 年 2 月 26 日**。

跟踪[排行榜和排名](https://community.topcoder.com/longcontest/?module=ViewStandings&rd=17058)！

## 摘要

今天，我们探索了英特尔的新 Movidius 神经计算棒。我今天在这里的目标是向您展示这种新的深度学习设备（我们也将在未来的博客帖子中使用）。我还演示了如何使用 NCS 工作流和 API。

一般来说，NCS 工作流程包括：

1. 使用运行 Ubuntu/Debian 的机器用 Tensorflow 或 Caffe 训练网络（或使用预训练的网络）。
2. 使用 NCS SDK 生成图形文件。
3. 将图形文件和 NCS 部署到运行 Debian 风格的 Linux 的单板计算机上。我们使用了运行 Raspbian（基于 Debian）的 Raspberry Pi 3 B。
4. 执行推理、分类、对象检测等。

今天，我们跳过了第 1 步和第 2 步。相反，我提供图形文件，你可以立即在你的 Pi 上开始使用。

然后，我们编写了自己的分类基准测试 Python 脚本，并对结果进行了分析，结果表明在 Raspberry Pi 上实现了显著的 10 倍加速。

到目前为止，NCS 的功能给我留下了非常深刻的印象——它与 Raspberry Pi 配合得非常好，我认为如果（1）你有它的用例，或者（2）你只是想修改和修补，它就有很大的价值。

我希望您喜欢今天关于英特尔新的 Movidius 神经计算棒的介绍文章！

**为了及时了解 PyImageSearch 博客帖子、销售和活动，例如 [PyImageConf](http://pyimageconf.com)，请务必在下表中输入您的电子邮件地址。**

**弃用声明：** 本文使用的是 Movidius APIv1 和 APIv2，现在已经被 Intel 的 OpenVINO 软件取代，用于使用 Movidius NCS。[在这篇 PyImageSearch 文章](https://pyimagesearch.com/2019/04/08/openvino-opencv-and-movidius-ncs-on-the-raspberry-pi/)中了解更多关于 OpenVINO 的信息。
