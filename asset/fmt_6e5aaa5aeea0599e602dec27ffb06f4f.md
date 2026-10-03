
你可以在我们之前关于[信用卡 OCR](https://pyimagesearch.com/2017/07/17/credit-card-ocr-with-opencv-and-python/) 的博客文章中读到更多关于这种基于模板匹配的 OCR 方法的内容。

接下来，我们将利用原始的`image`将`groupOutput`结果附加到一个名为`output`的列表中。

```py
# draw (padded) bounding box surrounding the group along with
# the OCR output of the group
cv2.rectangle(image, (gX - 10, gY + delta - 10),
    (gX + gW + 10, gY + gY + delta), (0, 0, 255), 2)
cv2.putText(image, "".join(groupOutput),
    (gX - 10, gY + delta - 25), cv2.FONT_HERSHEY_SIMPLEX,
    0.95, (0, 0, 255), 3)

# add the group output to the overall check OCR output
output.append("".join(groupOutput))
```

行 224 和 225 处理在`groups`和行周围绘制一个红色矩形在图像上绘制组输出字符（路由、检查和检查号）。

最后，我们将`groupOutput`字符添加到一个`output`字符串中（第 231 行）。

我们的最后一步是将 OCR 文本写入我们的终端，并显示最终的输出图像：

```py
# display the output check OCR information to the screen
print("Check OCR: {}".format(" ".join(output)))
cv2.imshow("Check OCR", image)
cv2.waitKey(0)
```

我们将 OCR 结果打印到终端，将图像显示到屏幕上，然后等待，直到按下键退出第 234-236 行。

让我们在下一节看看我们的银行支票 OCR 系统是如何执行的。

## 银行支票 OCR 结果

要应用我们的银行支票 OCR 算法，请确保您使用本文的 ***【下载】*** 部分下载源代码+示例图片。

从那里，执行以下命令：

```py
$ python bank_check_ocr.py --image example_check.png \
    --reference micr_e13b_reference.png
```

我们努力工作的成果如下：

[![](img/3f2fb936177fe6cd40f1610cc1510fff.png)](https://pyimagesearch.com/wp-content/uploads/2017/07/bank_check_output.jpg)

**Figure 11:** Using OpenCV and Python, we have been able to correctly OCR our bank account number and routing number from an image of a check.

## 改进我们的银行支票 OCR 系统

在这个特殊的例子中，我们能够使用基本的模板匹配作为我们的字符识别算法。

然而，模板匹配对于字符识别来说并不是最可靠的方法，*尤其是*对于真实世界的图像来说，这些图像可能会更嘈杂，更难分割。

在这些情况下，最好是训练自己的 HOG + 线性 SVM 分类器或卷积神经网络。为此，您需要创建一个支票图像数据集，并手动标记和提取图像中的每个数字。我建议每个字符有 1000-5000 个数字，然后训练你的分类器。

从那里，你将能够享受到*更高的*字符分类精度——最大的问题是简单地创建/获得这样一个数据集。

由于支票本质上包含敏感信息，因此通常很难找到一个数据集，它不仅（1）代表真实世界的银行支票图像，而且（2）便宜/易于许可。

许多数据集属于银行本身，这使得计算机视觉研究人员和开发人员很难使用它们。

## 摘要

在今天的博文中，我们学习了如何使用 OpenCV、Python 和模板匹配对图像应用回溯 OCR。事实上，这与我们用于[信用卡 OCR](https://pyimagesearch.com/2017/07/17/credit-card-ocr-with-opencv-and-python/) 的方法相同——主要区别在于我们必须特别小心地提取每个 MICR E-13B 符号，尤其是当这些符号包含多个轮廓时。

然而，虽然我们的模板匹配方法在这个特定的示例图像上工作正常，但真实世界的输入可能会有更多的噪声，使我们更难使用简单的轮廓技术提取数字和符号。

在这些情况下，最好是定位每个数字和字符，然后应用*机器学习*来获得更高的数字分类精度。定向梯度直方图 + 线性 SVM 和深度学习等方法将在包含更多噪声的真实世界图像上获得更好的数字和符号识别精度。

如果你有兴趣了解更多关于 HOG + 线性 SVM 和深度学习的知识，一定要看看 [PyImageSearch 大师课程](https://pyimagesearch.com/pyimagesearch-gurus/)。

**在您离开之前，*请务必在下面的表格中输入您的电子邮件地址，以便在以后发布博文时得到通知！***
