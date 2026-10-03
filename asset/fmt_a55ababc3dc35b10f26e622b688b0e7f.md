

# 对象检测—使用 Monk AI 进行文档布局分析

> 原文：<https://pub.towardsai.net/object-detection-document-layout-analysis-using-monk-object-detection-toolkit-6c57200bde5?source=collection_archive---------1----------------------->

## [计算机视觉](https://towardsai.net/p/category/computer-vision)

## 这篇文章比较研究了三种不同的对象检测架构——`yolov3`、`Faster-RCNN`和`SSD512`，内容是识别文档的不同区域，并使用 MonkAI 在几行代码中加载这些模型。

![](img/67d6937843168810200b92ac7df34bf4.png)

使用对象检测的文档布局分析示例

# 介绍

这是一篇关于对象检测如何帮助我们预测文档中不同区域的文章。它可以用于裁剪出标题、段落、表格、图像等。可以根据需要对其进行后续处理以获得所需信息。我们比较了 3 种不同对象检测架构的性能，即 `YOLOv3`、`Faster-RCNN`和`SSD512`，并使用 Monk 库加载这些模型。

[Github](https://github.com/swapnil-ahlawat/Document_Layout_Analysis-MonkAI) 详细教程。

## 关于数据集

用于该任务的训练数据集是 [PRImA 布局分析数据集](https://www.primaresearch.org/dataset/)。它包括各种不同的文档类型，反映了布局分析中的各种挑战。特别强调的是:

*   杂志扫描各种主流新闻、商业和技术出版物，其中包含简单和复杂的混合布局(例如，非曼哈顿，不同的字体大小等。)
*   各种学科的技术文章，包括期刊和会议记录中的论文，有简单的也有复杂的布局。

该数据集包含 18 个标签，即“标题”、“图表”、“信用”、“首字下沉”、“浮动”、“页脚”、“框架”、“图形”、“页眉”、“标题”、“图像”、“线描”、“数学”、“噪音”、“页码”、“段落”、“分隔符”和“表格”

可以从[这里](https://drive.google.com/file/d/1iBfafT1WHAtKAW0a1ifLzvW5f0ytm2i_/view)下载。

## 艾和尚:

[和尚物体检测](https://github.com/Tessellate-Imaging/Monk_Object_Detection)是所有物体检测流水线的集合。对于每个管道来说，好处是双重的——使安装兼容多种操作系统、`Cuda`版本和`python`版本，并通过标准化的流程降低代码量。Monk 对象检测使用户能够用很少几行代码解决计算机视觉问题。对于这个任务，我们将使用这个库的 3 个不同的管道用于 3 个不同的架构- [*yolov3*](https://github.com/Tessellate-Imaging/Monk_Object_Detection/tree/master/7_yolov3) ，[*gluonvc _ fine tune*](https://github.com/Tessellate-Imaging/Monk_Object_Detection/tree/master/1_gluoncv_finetune)*，*和 *mxrcnn* 。

# 目录

1.  安装 Monk 对象检测工具包
2.  将预先训练的模型用于文档布局分析任务
3.  训练你自己的模型
    *   *下载和预处理数据(格式转换、选择性数据扩充)*
    *   *从零开始训练模型*
4.  推理和比较

# 1.安装 Monk 对象检测工具包

首先，使用以下命令将库克隆到您的系统中:

```
! git clone [https://github.com/Tessellate-Imaging/Monk_Object_Detection.git](https://github.com/Tessellate-Imaging/Monk_Object_Detection.git)
```

然后，根据您的系统的 `CUDA`版本或 Colab 版本，选择您想要安装的管道和该管道的正确需求文件。以下是我在此任务中使用的管道命令:

```
#For yolov3 (used for yolov3 architecture)
! cd Monk_Object_Detection/7_yolov3/installation && cat requirements.txt | xargs -n 1 -L 1 pip install

#For gluoncv_finetune (used for SSD512 architecture)
! cd Monk_Object_Detection/1_gluoncv_finetune/installation && cat requirements_cuda10.1.txt | xargs -n 1 -L 1 pip install

#For mxrcnn (used for FasterRCNN architecture)
! cd Monk_Object_Detection/3_mxrcnn/installation && cat requirements_cuda10.1.txt | xargs -n 1 -L 1 pip install
```

欲了解更多管道或安装方式，请访问[僧侣对象检测库](https://github.com/Tessellate-Imaging/Monk_Object_Detection)。

# 2.将预先训练的模型用于文档布局分析任务

如果您不想自己训练模型，而只想使用我们为此任务训练的模型，您可以使用下面这段代码直接使用它:

## 对于 YOLOv3:

```
**import** **os**
**import** **sys**
**from** **IPython.display** **import** Image
sys.path.append("Monk_Object_Detection/7_yolov3/lib")
**from** **infer_detector** **import** Infer
gtf = Infer()
```

下载并初始化预训练模型:

```
! wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1Si1puABMiijtvLvH-XMnr2pVj4K2lUkO' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/**\1\n**/p')&id=1Si1puABMiijtvLvH-XMnr2pVj4K2lUkO" -O obj_dla_yolov3_trained.zip && rm -rf /tmp/cookies.txt
! unzip -qq obj_dla_yolov3_trained.zip
! mv dla_yolov3/yolov3.cfg .
f = open("dla_yolov3/classes.txt")
class_list = f.readlines()
f.close()
model_name = "yolov3"
weights = "dla_yolov3/dla_yolov3.pt"
gtf.Model(model_name, class_list, weights, use_gpu=**True**, input_size=416)
```

你可以测试一下:

```
#change test1 to whatever image you want it to test for.
img_path = "test1.jpg"
gtf.Predict(img_path, conf_thres=0.3, iou_thres=0.5)
Image(filename='output/test1.jpg')
```

## 对于 SSD512:

```
**import** **os**
**import** **sys**
sys.path.append("Monk_Object_Detection/1_gluoncv_finetune/lib/")
**from** **inference_prototype** **import** Infer
```

下载并初始化预训练模型:

```
! wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1E6T7RKGwy-v1MUxVJm-rxt5XcRyr2SQ7' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/**\1\n**/p')&id=1E6T7RKGwy-v1MUxVJm-rxt5XcRyr2SQ7" -O obj_dla_ssd512_trained.zip && rm -rf /tmp/cookies.txt
! unzip -qq obj_dla_ssd512_trained.zip
model_name = "ssd_512_vgg16_atrous_coco";
params_file = "dla_ssd512/dla_ssd512-vgg16.params";
class_list = ["paragraph", "heading", "credit", "footer", "drop-capital", "floating", "noise", "maths", "header", "caption", "image", "linedrawing", "graphics", "fname", "page-number", "chart", "separator", "table"]
gtf = Infer(model_name, params_file, class_list, use_gpu=**True**)
```

你可以测试一下:

```
#change test1 to whatever image you want it to test for.
img_name = "test1.jpg"  
visualize = **True** 
thresh = 0.3
output = gtf.run(img_name, visualize=visualize, thresh=thresh)
```

## 对于更快的 RCNN:

```
**import** **os**
**import** **sys**
sys.path.append("Monk_Object_Detection/3_mxrcnn/lib/")
sys.path.append("Monk_Object_Detection/3_mxrcnn/lib/mx-rcnn")
**from** **infer_base** **import** *
```

下载并初始化预训练模型:

```
! wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1TZQSBiMDBrGhcT75AknTbofirSFXprt8' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/**\1\n**/p')&id=1TZQSBiMDBrGhcT75AknTbofirSFXprt8" -O obj_dla_faster_rcnn_trained.zip && rm -rf /tmp/cookies.txt
! unzip -qq obj_dla_faster_rcnn_trained.zip
class_file = set_class_list("dla_fasterRCNN/classes.txt")
set_model_params(model_name="vgg16", model_path="dla_fasterRCNN/dla_fasterRCNN-vgg16.params")
set_hyper_params(gpus="0", batch_size=1)
set_img_preproc_params(img_short_side=300, img_long_side=500, mean=(196.45086004329943, 199.09071480252155, 197.07683846968297), std=(0.25779948968052024, 0.2550292865960972, 0.2553027154941914))
initialize_rpn_params()
initialize_rcnn_params()
sym = set_network()
mod = load_model(sym)
```

你可以测试一下:

```
#change test1 to whatever image you want it to test for.
set_output_params(vis_thresh=0.9, vis=**True**)
Infer("test1.jpg", mod);
```

# 3.训练你自己的模型

## 数据准备

可以使用以下命令下载数据集:

```
! wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1iBfafT1WHAtKAW0a1ifLzvW5f0ytm2i_' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/**\1\n**/p')&id=1iBfafT1WHAtKAW0a1ifLzvW5f0ytm2i_" -O PRImA_Layout_Analysis_Dataset.zip && rm -rf /tmp/cookies.txt
! unzip -qq PRImA_Layout_Analysis_Dataset.zip
```

数据集中的所有图像都是 `TIFF`格式。`TIFF`图像的训练速度比 `JPEG`格式的图像慢 5 倍以上，因为它们非常大。因此，`TIFF`图像被转换为 `JPEG`格式的图像。

```
**for** name **in** glob.glob(root_dir+img_dir+'*.tif'):     
im = Image.open(name)     
name = str(name).rstrip(".tif")     
name = str(name).lstrip(root_dir)     
name = str(name).lstrip(img_dir)     
im.save(final_root_dir+ img_dir+ name + '.jpg', 'JPEG')
```

数据以 `VOC`格式显示。为了将它与各种管道一起使用，我们首先将其转换为 Monk 格式，这与许多 Monk 管道直接兼容，稍后，如果需要，我们可以很容易地将其转换为其他格式。如果你想跳过转换成 Monk 格式，而想直接转换成其他需要的格式，那么你可以查看 pipelines 的示例笔记本[这里](https://github.com/Tessellate-Imaging/Monk_Object_Detection/tree/master/example_notebooks)。

**和尚格式**

```
./Document_Layout_Analysis/ (final_root_dir)
      |
      |-----------Images (img_dir)
      |              |
      |              |------------------img1.jpg
      |              |------------------img2.jpg
      |              |------------------.........(and so on)
      |
      |
      |-----------train_labels.csv (anno_file)
```

**标注文件格式**

```
| Id         | Labels                                 |
| img1.jpg   | x1 y1 x2 y2 label1 x1 y1 x2 y2 label2  |
```

*   标签:`xmin ymin xmax ymax`标签
*   `xmin`，`ymin`边界框的左上角
*   `xmax`，`ymax`边界框的右下角

数据转换的代码很简单，但是很长。你可以在这里查看其中一个笔记本[中的代码。](https://github.com/swapnil-ahlawat/Document_Layout_Analysis-MonkAI)

