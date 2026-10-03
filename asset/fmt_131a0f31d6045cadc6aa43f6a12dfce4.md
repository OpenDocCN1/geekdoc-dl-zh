
# 使用 Google Cloud Vision API 进行文本检测和 OCR

## 运行示例

```py
$ python google_ocr.py --image images/challenging.png --client client_id.json
[INFO] making request to Google Cloud Vision API...
LITTER
First
Eastern
National
Bus
Fimes
EMERGENCY
STOP
```

就像微软的认知服务 API 一样，谷歌云视觉 API 在我们具有挑战性的低质量图像上表现良好，这些图像具有像素化和低可读性（即使以人类的标准来看，更不用说机器了）。结果在**图 3** 中。

有趣的是，Google Cloud Vision API *确实*出错了，以为*【时代】*中的*【T】*是一个*【f】*。

让我们看最后一张图片，这是一个街道标志：

```py
$ python google_ocr.py --image images/street_signs.png --client client_id.json
[INFO] making request to Google Cloud Vision API...
Old
Town
Rd
STOP
ALL
WAY
```

**图 4** 显示了将 Google Cloud Vision API 应用于我们的街道标志图像的输出。微软认知服务 API 对图像进行逐行 OCR，导致文本*“老城路”*和*“一路”*被 OCR 成单行。或者，Google Cloud Vision API 对文本进行逐字 OCR（Google Cloud Vision API 中的默认设置）。

---

## 汇总

在本课中，您学习了如何将基于云的 Google Cloud Vision API 用于 OCR。像我们在本书中讨论的其他基于云的 OCR APIs 一样，Google Cloud Vision API 可以不费吹灰之力获得高 OCR 准确度。当然，缺点是你需要一个互联网连接来利用这个 API。

当选择基于云的 API 时，我不会关注与 API 接口所需的 Python 代码量。**相反，考虑你正在使用的云平台的** ***整体生态系统*** **。**

假设您正在构建一个应用程序，要求您与 Amazon 简单存储服务（Amazon S3）进行数据存储。在这种情况下，使用 Amazon Rekognition API 更有意义。这使得你可以把所有东西都放在亚马逊的保护伞下。

另一方面，如果你正在使用谷歌云平台（GCP）实例来训练云中的深度学习模型，那么使用谷歌云视觉 API 更有意义。

这些都是构建应用程序时的设计和架构决策。假设您只是在“测试”这些 API 中的每一个。你不受这些考虑的约束。然而，如果你正在开发一个生产级的应用程序，那么*花时间*考虑每个云服务的权衡是非常值得的。你应该考虑*更多的*而不仅仅是 OCR 的准确性；考虑计算、存储等，每个云平台提供的服务。

---

### 引用信息

**Rosebrock，A.** “使用谷歌云视觉 API 的文本检测和 OCR”， *PyImageSearch* ，D. Chakraborty，P. Chugh。A. R. Gosthipaty、S. Huot、K. Kidriavsteva、R. Raha 和 A. Thanki 编辑。，2022 年，[https://pyimg.co/evzxr](https://pyimg.co/evzxr)

```py
@incollection{Rosebrock_2022_OCR_GCV,
  author = {Adrian Rosebrock},
  title = {Text Detection and {OCR} with {G}oogle Cloud Vision {API}},
  booktitle = {PyImageSearch},
  editor = {Devjyoti Chakraborty and Puneet Chugh and Aritra Roy Gosthipaty and Susan Huot and Kseniia Kidriavsteva and Ritwik Raha and Abhishek Thanki},
  year = {2022},
  note = {https://pyimg.co/evzxr},
}
```

---

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！**
