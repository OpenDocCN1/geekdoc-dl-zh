
![四张黑白图像，展示了一只长毛猫在格子扶手椅上以各种放松的姿态，下面有标记为 U1 到 U4 和 V1 到 V4 的界面按钮供选择。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_12.jpg)

图 4.12 猫和椅子被交换了。

`/imagine a tortoiseshell cat, sits relaxed on an armchair with a checkered fabric, purring`

假设你喜欢左下方的图像，但想看到更多它的变体。然后点击`V1`按钮，结果可能看起来像图 4.13。

![四张黑白照片的拼贴，展示了一只长毛猫，眼睛引人注目，悠闲地躺在格子图案的扶手椅上，每张照片捕捉到猫的不同、但放松的姿态。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_13.jpg)

图 4.13 图片的变体。

让我们继续到最后一个变体。你喜欢最后一组中的第二张图片，并想下载它。在这种情况下，点击`U2`按钮。图像将立即放大。如果你现在点击结果，你将在屏幕底部找到**在浏览器中打开**链接（见图 4.14）。点击链接，图像将在你的系统浏览器中以原始大小显示。如果你现在想下载它，右键点击图像并选择下载的上下文菜单命令。

![黑白照片，展示了一只长毛猫，眼睛有表情，休息在格子扶手椅上，它的毛皮图案与椅子的设计融为一体。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_14.jpg)

图 4.14 最终的图像可以通过浏览器下载。

### 4.1.3 释放图像 AI

在我们进行了几次简单的练习之后，现在我们想要深入探究 Midjourney 的内部，并特别控制图像的创建。这是通过在提示中传递参数来完成的。这些参数总是在场景的语言描述之后添加。

```
/imagine <Here I describe my picture> --ar 3:2 --s 750
```

在这个例子中，长宽比（AR）设置为 3（宽度）到 2（高度），并且使用 stylize 参数 `s` 来给予 AI 在执行过程中的更多艺术自由度。表 4.2 首先列出了一些 Midjourney 的选定参数。

表 4.2 Midjourney 中的更多具体参数

| 名称 | 参数传递提示 | 可能的值 | 含义 |
| --- | --- | --- | --- |
| 长宽比 | `--ar` | 3:2, 16:9 | 更改长宽比 |
| 混沌 | `--chaos` | 0-100 | 结果的变化范围 |
| 不包含 | `--no` | elephant, cat, … | 从一开始就排除图像中的某些元素 |
| 质量 | `--quality` | 0.25, 0.5, 1, 2 | 指定 AI 生成图像所需的时间。2 提供最大质量 |
| 种子 | `--seed` | 0-4294967295 | 图像生成中的随机元素。如果以相同的种子重复相同的提示词，则与第一次运行几乎相同的结果被生成 |
| 停止 | `--stop` | 10-100 | 在一定百分比处停止过程，以节省计算时间但牺牲质量 |
| Stilyze | `--s` | 0-1000 | 给予 AI 更多或更少的艺术自由度。标准值是 100 |
| 地砖 | `--style` |  | 生成的图像地砖可以按要求多次拼接，类似于地板砖 |

你可以在[`docs.midjourney.com/docs/parameter-list`](https://docs.midjourney.com/docs/parameter-list)找到所有可能当前参数的完整概述。Stilyze 参数的示例在图 4.15 中展示。展示的两个系列最初是以 100（默认值）的样式创建的，然后是以 750 的样式创建的。

![八张黑白照片的拼贴，描绘了海滩上各种孤独的棕榈树，天空中有清晰的视野和散布的云朵。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_15.jpg)

图 4.15 通过改变 Stilyze 参数，Midjourney 被允许在其自身上变得更加有创造力。在左侧图像系列中，`s`被设置为`50`；在右侧图像系列中设置为`750`。两种情况下，提示词都是“一个岛屿海滩上的棕榈树”。在右侧系列中，你可以看到更多的变化，例如关于树的阴影。

现在我们来创建恐龙。通过改变混沌参数，你可以控制四个单个图像的变化范围（参见图 4.16）。

![八张黑白图像的拼贴，展示了各种环境中的恐龙，包括茂密的丛林、阳光照射的森林和湖泊，传达出史前和神秘的氛围。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_16.jpg)

图 4.16 混沌参数用于控制单个图像的变化范围。在左侧图像系列中，`--chaos`被设置为`10`；在右侧图像中设置为`100`。两种情况下，提示词都是“一个雨林中的恐龙”。

除了上述通用参数外，某些风格、情感甚至环境也可以通过提示传递。我们想要绘制一幅以著名艺术家保罗·高更风格描绘的南太平洋原住民女性的画作。提示如下（见图 4.17）：

![一位女性坐在海滩上的黑白画作，背景是平静的海水、远处的棕榈树和多云天空下的山丘。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_17.jpg)

图 4.17 担心的是，如果未来艺术市场被“AI 原创作品”淹没，艺术市场可能会崩溃。

```
/imagine a native woman on a south sea beach, by Paul Gauguin
```

可以在[`docs.midjourney.com/docs/explore-prompting`](https://docs.midjourney.com/docs/explore-prompting)找到不同绘画和绘图风格的使用概述，例如图 4.18 所示。

![五幅不同的猫的艺术素描：一幅详细的生平素描、一幅连续线条画、一幅自由的草图、一幅带有阴影的明度研究，以及一幅纹理炭笔素描。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_18.jpg)

图 4.18 也可以设置不同的角色风格。（*来源：*[`docs.midjourney.com/docs/explore-prompting`](https://docs.midjourney.com/docs/explore-prompting)*。）

在图 4.7 中，如果您向 AI 输入一个强大的提示，您已经对 Midjourney 的潜在能力有了印象。现在自己想出这样几十个字的提示相当繁琐。这正是 ChatGPT 大显身手的地方。现在，在 Plus 版本中已经有了插件或特殊的 GPT，可以生成出色的提示（见第八章）。

因此，让 ChatGPT 为我们施展魔法吧。下面，我使用了一个名为*Midjourney*的定制 GPT。作为 Plus 版本的订阅者，您可以通过搜索功能在 GPTs 部分找到它。

为了进行比较，将以下提示直接输入到 Midjourney 中，然后让 ChatGPT 创建一个关于 1930 年代影响者的精炼提示。原始提示如下：

```
photo of a 1930's female influencer, grayscale
```

如果您将此提示直接输入到 Midjourney 中，您将得到图 4.19 中所示的结果。

![四位穿着复古时尚的黑白女性肖像，展示 20 世纪初的发型和妆容，散发出优雅和经典之美。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_19.jpg)

图 4.19 简单的提示直接输入到 Midjourney 中。结果是相当不错的。

使用定制的 Midjourney GTP，ChatGPT 从上面的简单提示中创建以下复杂的提示：

**创建一张体现 20 世纪 30 年代社交名流优雅和风格的灰度女性照片。她自信地摆好姿势，穿着体现时代潮流的时尚服装，如带有复杂珠饰的膝部长裙或散发着精致气息的西装。她的头发以经典的马塞尔波浪或整洁的波波头造型，典型的 20 世纪 30 年代魅力。钟形帽、珍珠项链或装饰艺术风格的珠宝等配饰增添了她的精致外观。她手持复古相机或钢笔和便签本，暗示她的潮流 setter 和沟通者的角色。背景是一个优雅的模糊设置，可能暗示着奢华的装饰艺术环境或那个时代的繁忙城市街道，聚焦在她的身上。图像是高质量的灰度，突出了她的服装和周围元素的质感和对比度，捕捉了那个时代的永恒优雅。**

结果非常令人信服，正如你在图 4.20 中可以看到。

![四张黑白照片，展示了 20 世纪 20 年代复古装束的女性，包括短裙、珍珠项链和钟形帽，其中一位手持香烟，另一位手持相机，体现了咆哮的二十年代的风格和精致。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_20.jpg)

图 4.20 该图像系列是使用 Midjourney-GPT 帮助生成的复杂 ChatGPT 提示创建的。

### 4.1.4 通过缩放/修复扩展图像

Midjourney 的一个令人兴奋的功能是缩放效果。你首先创建一个特写图像，然后从场景中放大（见图 4.21）。在这个过程中，背景神奇地被添加。

![一幅黑白三联画，展示了一位具有网络增强的女性特写轮廓，从人类转变为机器人，描绘了有机和机械元素的融合。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_21.jpg)

图 4.21 从特写开始，单张图像被放大。

我们从提示`赛博格脸部的特写`开始。在放大后，我们使用 Midjourney 的缩放功能。

Midjourney 提供的另一个选项是对现有图像中的区域进行针对性操作。为此，请按照以下步骤操作：

1. 首先使用任何提示创建图像网格，例如`戴帽子的男士肖像照片，灰度`。
2. 使用`U 按钮`放大你最喜欢的图片。
3. 现在点击**调整（区域）**按钮。按住鼠标按钮绘制一个矩形框架或使用套索功能自由选择一个区域。
4. 在屏幕底部的输入字段中为所选区域编写一个新的部分提示（`戴棒球帽的男士肖像照片，灰度`），然后使用箭头按钮发送。然后使用 X 按钮关闭编辑窗口。

在选择区域内创建与部分提示相对应的对象（图 4.22）。

![一位眼神坚定的粗犷男士戴着帽子，左边的照片显示他戴着皮帽，右边的照片戴着棒球帽。两张照片都是单色的，并且非常详细。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_22.jpg)

图 4.22 在 AI 生成的男士肖像中，帽子被棒球帽所取代。由于眼睛也包含在矩形选择中，因此这些也被更改了。

描述的技术现在也进入了 Adobe Photoshop。火飞图像生成器可用于完全替换背景、扩展图像部分或添加对象（见[`youtu.be/lt4k9lVnS1Y?si=DIR12qMcyRdHU1e0`](https://youtu.be/lt4k9lVnS1Y?si=DIR12qMcyRdHU1e0)）。

## 4.2 AI 支持的图像分析和图像处理

AI 算法现在已经征服了常见的图像编辑工具。现代软件提供的可能性将在下一节中解释。

### 4.2.1 分析和关键词图像

您现在也可以向 AI 提供自己的材料。例如，从在线图像库，如 Google Photos 或 Apple Photos，您知道如何搜索具有特定模式的图像，例如一只猫（见图 4.23）。在这里，AI 也在后台工作，它之前已经自动对图像进行了编目。

![在搜索引擎结果页面上显示的两张关于猫的图片：左边显示一只灰色的虎斑猫站立，耳朵后面有一朵花，正看着相机；右边显示这只猫在花园小路上行走，背景中也有同样的花。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_23.jpg)

图 4.23 “Google Photos”通过人工智能的支持找到图像模式。

您可以让 Midjourney 分析您的图像，并使用它们作为新提示的基础。这可以这样操作。

首先输入提示`/describe`并选择`image`选项。然后会出现一个输入字段。将需要描述的图像拖到这个字段中，然后按 Enter 键关闭提示。

您现在将收到四个不同的图像提示，您可以使用这些提示创建新的 AI 生成图像。为此，只需单击图像底部的相应按钮（在图 4.24 中），或者您可以选择**Imagine all**选项来为所有四个提示生成集合（图 4.25）。

![一位戴着帽子和大衣的男士站在草地上的一艘旧木船旁，背景是平静的大海和阴沉的天空，这是一张黑白照片。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_24.jpg)

图 4.24 您可以使用`/describe`提示来上传自己的材料并对其进行描述。

![四张黑白照片描绘了一位男士在荒凉海岸边破旧的木船旁的各种姿势，传达出一种宁静而庄重的氛围。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_25.jpg)

图 4.25 Midjourney 从上传的图像中生成了一系列重新诠释。

描述的**逆向工程过程在版权方面当然不是无批评的。原则上，你可以从互联网上获取任何图像或图像想法进行“重新诠释”，而新创建的图像不受版权保护。无论如何，使用你自己的图像材料总是安全的。在下一节中，你将了解到如何直接使用 AI 来改变这一点。

### 4.2.2 使用 AI 更改自有材料

如上节所述，你还可以使用自己的图像作为 Midjourney 中 AI 生成图像的起点。为此，我们使用 Discord 的一个特殊功能。

1. 将要上传的图像拖动到 Discord 输入行中，并别忘了按 Enter 键。这将把图像上传到 Discord 云端，并通过链接使其可用。
2. 上传的图像将出现在你的 Discord 时间轴上。右键单击图像并选择上下文菜单中的**复制链接**。
3. 现在创建一个如下形式的提示：

```
/imagine <链接到图像> <提示描述>
```

然后让 Midjourney 工作（见图 4.26）。

![灰度全景拼贴画，描绘一个宁静的山湖。左侧显示一个平静的湖面，背景有山，前景有树木。右侧是绘画版本，以艺术风格捕捉场景的反射和质感。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_26.jpg)

图 4.26 自有图像（左）在克洛德·莫奈风格下的变化（右）。提示词为：“`/imagine <discord 链接到图像>`，由克洛德·莫奈创作”。

你也可以用这种方式使自己的草图栩栩如生。比如说，你想创作一个草莓、苹果和梨的静物画。首先大致勾勒出你的项目，然后将草图作为图像上传到 Discord。然后添加一个适当的提示到图像链接，其中指定画家的风格，例如，如图 4.27 所示。

![对比两种水果碗艺术风格的拼贴画：左边是一个儿童式的蜡笔画草莓、桃子和苹果；右边是一幅详细、有质感的苹果、梨和草莓在盘子上的绘画。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_27.jpg)

图 4.27 从一个简单的手绘草图（左）创建了一幅梵高风格的美术作品（右）。提示词为：“`/imagine <链接到图像>` 一个静物画，草莓、苹果和梨在一个碗里，风格为文森特·梵高”。

另一个有趣的选择是图像材料的合并。在这个过程中，你上传两个或更多图像，AI 将它们合并成一个新的整体图像。这些图像可以来自 Midjourney 本身，或者你可以使用你自己的图像材料。为此，使用如图 4.28 所示的`/blend`提示，你可以在图 4.29 中看到结果。

![界面预览显示两个图像文件：在左侧，image1: zebra.png 显示一只斑马在金色草原上。在右侧，image2: elephant.png 显示一只耳朵翘起的大象的灰度图像，背景模糊。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_28.jpg)

图 4.28 两张图像合并在一起，……。

![一只大象的数字图像，皮肤上叠加了斑马条纹图案，站在模糊背景的草原上，创造出两种动物的超现实视觉融合。](img/chatgpt-co-a-workbook-for-writing-research-creating-images-programming-and-more-fig4_29.jpg)

图 4.29 ……“斑马象”是由斑马和大象合成的。

### 4.2.3 使用特殊技术和工具
