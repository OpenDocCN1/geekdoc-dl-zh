
```py
%%timeit -n 1000
counter = 0

b, c, h, w = (conv_map.shape)
box_info_length = 85

counter = 0
output = np.zeros((b, c * h * w // box_info_length, box_info_length))

for x_b in range(b):
    for x_h in range(h):
        for x_w in range(w):
            for x_c in range(0, c, box_info_length):
                output[x_b, counter] = conv_map[x_b, x_c: x_c + box_info_length, x_h, x_w]
                counter += 1 
```

![](img/932958ce63f1a0f5c00efabc0ec4998a.png)

现在让我们对优化后的代码计时。

```py
%%timeit -n 1000

output = conv_map[:]

b, c, h, w = (conv_map.shape)
box_info_length = 85

output = output.reshape(b, c, h * w)
output = output.transpose(0, 2, 1)
output = output.reshape(b, c * h * w // box_info_length, box_info_length)
```

![](img/2b2d8e6f5a580f1112e90a52f8e5331a.png)

我们看到优化后的代码运行时间约为 18.2 纳秒，比循环版本快 20 倍！

### 物体探测器对 FPS 的影响

虽然优化后的代码运行速度比循环版本快 20 倍左右，但当我在我的 RTX 2060 GPU 上使用 0.75 的置信度阈值时，实际的 FPS 提升约为 8 倍。我们之所以获得较小的加速是因为下面提到的几个原因。

首先，如果检测到的对象数量太多，那么代码的瓶颈就变成了在图像上绘制矩形框，而不是输出管道。因此，来自输出流水线的增益并不完全对应于 FPS 中的增益。

第二，每帧有不同数量的盒子。甚至帧速率的移动平均值在整个视频中也是变化的。当然，甚至置信度阈值也会影响帧速率，因为置信度阈值越低，意味着检测到的盒子越多。

第三，你得到的加速可能会因你使用的 GPU 类型而异。

这就是为什么我演示了代码片段之间的时间差，而不是检测器本身。检测器的 FPS 加速会根据我上面提到的参数而有所不同。然而，每次我使用这个技巧，我的速度总是相当可观。即使 FPS 的速度提高了 5 倍，也意味着可以实时执行对象检测。

设置一个物体检测器可能是一个相当复杂的练习，超出了本文的范围，因为不是所有的读者都喜欢基于深度学习的计算机视觉。对那些感兴趣的人，你可以看看我的 YOLO 系列。该特定实现使用整形和转置来加速输出流水线。

## 结论

各位，这部分到此为止。在这一部分中，我们看到了像`reshape`和`transpose`这样的方法是如何帮助我们加速信息重组任务的。虽然`transpose`不需要复制，但是循环仍然被移到 C 例程中，因此比使用 pythonic 循环实现的转置要快。

虽然我们优化了对象检测器的输出，但类似的想法也可以应用于类似语义分割、姿态检测等相关应用。其中卷积特征图是我们的最终输出。现在，我将停止这个系列。我希望这些帖子能帮助你更好地理解 NumPy，并写出更优化的代码。在那之前，结束！
