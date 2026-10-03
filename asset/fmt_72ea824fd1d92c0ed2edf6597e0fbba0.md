
### 基本图像处理和镶嵌 OCR 结果

让我们测试一下我们的图像处理程序。打开终端并启动`process_image.py`脚本：

```py
$ python process_image.py --image challenging_example.png
1214
```

**成功！**通过使用一些基本的图像处理和 OpenCV 库，我们能够清理我们的输入图像，然后使用宇宙魔方*正确地 OCR 它，即使*宇宙魔方不能 OCR 原始输入图像！

## 总结

在本教程中，您了解到基本的图像处理可能是使用 Tesseract OCR 引擎获得足够 OCR 准确度的一个*要求*。

虽然在[之前的教程](https://pyimagesearch.com/2021/11/15/tesseract-page-segmentation-modes-psms-explained-how-to-improve-your-ocr-accuracy/)中介绍的页面分割模式（PSM）在应用 Tesseract 时*极其重要*，但有时 PSM 本身不足以对图像进行 OCR。**通常，当输入图像的背景复杂，并且 Tesseract 的基本分割方法无法正确地将前景文本从背景中分割出来时，就会出现这种情况。**当这种情况发生时，你需要开始应用计算机视觉和图像处理来清理输入图像。

并非所有用于 OCR 的图像处理管道都是相同的。对于这个特殊的例子，我们可以结合使用阈值、距离变换和形态学操作。但是，您的示例图像可能需要针对这些操作或不同的图像处理操作进行额外的参数调整！

在我们的下一个教程中，您将学习如何使用拼写检查算法进一步改善 OCR 结果。

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中输入您的电子邮件地址！***
