
# 图像缩放与边界框坐标转换

我们按原始图像尺寸进行格式化和缩放，以确保`bbox`预测格式与真实标注的`bbox`格式一致。

我们通过将原始图像尺寸除以网络输入尺寸`(608 \times 608)`来计算第 43 行和第 44 行的缩放比例。然后计算左上角坐标：`xmin`和`ymin`，最后将缩放后的左上角坐标、宽度和高度返回给调用函数。

```py
def load_yolo_cls_idx(path):
    # load pickle files: COCO 'class_id' to the
    # class_name list and the COCO 0-90 class ids list
    with open(path, "rb") as f:
        out = pickle.load(f)
        return out
```

`load_yolo_cls_idx`函数是一个将 COCO `class_id`加载到`class_name`列表和 COCO 0-90 类 id 列表的实用函数。我们需要将 COCO 0-80 类 id 映射到 0-90 类 id，因为 COCO Val2017 地面实况`category_id`的范围是从 0 到 90。

```py
def run_inference(imagePaths, network, class_names,
    label2idx, yolo_cls_90, conf_thresh, pred_file):
    results = []

    # loop over all the images
    for path in progressbar(imagePaths):
        # pass the imagePath, network, class names and confidence
        # threshold to image_detection method that returns detections
        # and original image shape
        detections, imgShape = image_detection(
            path, network, class_names, thresh=conf_thresh
        )

       # extract imageID
       imageId = int(os.path.splitext(os.path.basename(path))[0])

       # loop over all the proposed ROIs
       for cls, conf, box in detections:
           (x, y, w, h) = bbox2points(box, imgShape)
           label = [key for key, value in label2idx.items()
                   if value == cls][0]
           label = yolo_cls_90[label]

           # append result for each ROI as per COCO prediction
           # in a dictionary format
           results.append({"image_id": imageId,
                           "category_id": label,
                           "bbox": [x, y, w, h],
                           "score": float(conf)})

           # save the results on disk in a JSON format
           with open(pred_file, "w") as f:
               json.dump(results, f, indent=4)
```

`run_inference`方法是最神奇的地方：

*   迭代图像以调用`image_detection`进行检测
*   从路径的尾部获取`imageId`
*   在建议的检测上循环
*   用`bbox2points`方法转换提议的包围盒坐标
*   然后提取标签 id 并将其转换为 0-90 的类别索引
*   将所有需要的信息添加到一个`results`列表中
*   最后，以 JSON 格式创建和转储结果

现在大部分工作已经在前面的脚本中完成了，我们定义了`eval_map.py`脚本，它是从磁盘加载`YOLOv4`模型并调用`utils_map.py`脚本中所需方法的主驱动程序脚本。最后，它使用`COCOeval`API 在 COCO Val 2017 数据集上计算`YOLOv4`探测器的地图。

```py
# import the necessary packages
from pyimagesearch.utils_map import run_inference
from pyimagesearch.utils_map import load_yolo_cls_idx
from pyimagesearch import config
from pycocotools.cocoeval import COCOeval
from pycocotools.coco import COCO
from darknet import darknet

def compute_map():
	# use the COCO class to load and read the ground-truth annotations
	cocoAnnotation = COCO(annotation_file=config.COCO_GT_ANNOTATION)

	# call the darknet.load_network method, which loads the YOLOv4
	# network based on the configuration, weights, and data file
	(network, classNames, _) = darknet.load_network(
			config.YOLO_CONFIG,
			config.COCO_DATA,
			config.YOLO_WEIGHTS,
		)

	label2Idx = load_yolo_cls_idx(config.LABEL2IDX)
	yoloCls90 = load_yolo_cls_idx(config.YOLO_90CLASS_MAP)

	# call the run_inference function to generate prediction JSON file
	run_inference(config.IMAGES_PATH, network, classNames, label2Idx,
		yoloCls90, config.CONF_THRESHOLD, config.COCO_VAL_PRED)	
```

在**第 11 行**，我们使用`COCO`类来加载和读取基本事实注释。

从**第 15-19 行**，我们调用`darknet.load_network`方法，该方法根据配置、权重和数据文件加载 YOLOv4 网络。例如，如果配置文件的宽度和高度设置为 512，它将相应地创建模型。它还会返回类名。

然后我们在**第 21 行和第 22 行**加载`label2Idx`字典和`yoloCls90`地图列表。

现在我们已经定义了`image_paths`列表、创建了网络、加载了类名和其他帮助文件，我们可以通过将这些作为参数传递来调用**第 25 行和第 26 行**上的`run_inference`函数。一旦函数执行完成，就会创建一个`COCO_Val_Prediction.json`文件，样本预测 JSON 如图**图 22** 所示。

```py
	# load detection JSON file from the disk
	cocovalPrediction = cocoAnnotation.loadRes(config.COCO_VAL_PRED)

	# initialize the COCOeval object by passing the coco object with
	# ground truth annotations, coco object with detection results
	cocoEval = COCOeval(cocoAnnotation, cocovalPrediction, "bbox")

	# run evaluation for each image, accumulates per image results
	# display the summary metrics of the evaluation
	cocoEval.evaluate()
	cocoEval.accumulate()
	cocoEval.summarize()
```

在**第 29 行**上，我们加载了由`run_inference()`方法生成的预测注释文件。

然后，在**第 33 行**上，我们通过传递带有基本事实注释的 coco 对象（`instances_val2017.json`）和带有检测结果的 coco 对象（`COCO_Val_Predictions.json`）来初始化`COCOeval`对象。第三个参数很有趣；`IoUType`为分割评估的`segm`，为关键点检测评估的`keypoints`。但是，我们需要评估一个对象检测模型，所以我们通过`bbox`。

最后，从**第 37-39 行**，我们依次调用三个函数：

*   `cocoEval.evaluate`对每张图像进行评估
*   `cocoEval.accumulate`累积每幅图像的结果
*   `cocoEval.summarize`显示评估的汇总指标

真相大白的时刻终于到来了！YOLOv4 模型在 COCO Val 2017 数据集上实现了 65.8mAP@0.5 IoU 和 45.8mAP@[0.5:0.95]平均 IoU（**图 23**）。完成`run_inference`方法总共花费了 267 秒，这意味着 YOLOv4 模型在特斯拉 T4 上实现了超过 19 FPS 的速度；然而，这个数字在 Google Colab 上可能会有所不同。

---

## 汇总

恭喜你走到这一步！我们希望你通过本教程学到了很多东西，所以让我们快速总结一下我们学到的东西。

1.  我们从讨论 IoU 的概念开始，为什么要使用 IoU，并学习了用 Python 计算 IoU。
2.  然后，我们从分类的角度讨论了精确度和召回率，这有助于我们通过示例从对象检测上下文中理解真阳性、假阳性和假阴性。
3.  接下来，我们讨论了两个最流行的对象检测数据集，PASCAL VOC 和 MS COCO，它们也设计了使用 11 点和 101 点插值计算 mAP 的方法。
4.  然后，我们讨论了对象检测的精度-召回曲线，并借助一个示例学习了使用 11 点插值技术计算平均精度。
5.  最后，我们学习了如何使用 Python 中的 COCO 评估器在 MS COCO Val2017 数据集上评估 YOLOv4 模型。

---

### 引用信息

**Sharma，A.** “使用 COCO 评估器的平均精度(mAP)”*PyImageSearch*，D. Chakraborty，P. Chugh，A. R. Gosthipaty，S. Huot，K. Kidriavsteva，R. Raha 和 A. Thanki 编辑。，2022 年，[https://pyimg.co/nwoka](https://pyimg.co/nwoka)

```py
@incollection{Sharma_2022_mAP,
  author = {Aditya Sharma},
  title = {Mean Average Precision {(mAP)} Using the {COCO} Evaluator},
  booktitle = {PyImageSearch},
  editor = {Devjyoti Chakraborty and Puneet Chugh and Aritra Roy Gosthipaty and Susan Huot and Kseniia Kidriavsteva and Ritwik Raha and Abhishek Thanki},
  year = {2022},
  note = {https://pyimg.co/nwoka},
}
```

---

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中输入您的电子邮件地址！***
