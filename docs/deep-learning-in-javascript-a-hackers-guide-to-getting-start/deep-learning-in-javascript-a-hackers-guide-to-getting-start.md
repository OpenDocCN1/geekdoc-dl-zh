
# JavaScript 深度学习：神经网络黑客入门指南

## 前言

```javascript
function login(username, password) {
  const user = User.get(username)
  if (!user) {
    throw new Error('Bad login attempt')
  } else if (!user.checkPassword(password)) {
    throw new Error('Bad login attempt')
  } else if (user.expired) {
    throw new Error('Your subscription has expired')
  }
  return user
}
```

你之前可能见过这样的代码。

这就是如今大多数软件的编写方式。逐行手动编写。你，作为程序员，详细地指定程序应该如何运作，从用户如何交互，到数据如何存储和检索。

有人将这种方式称为显式编程，不过更直接的描述或许是"编程"本身。

当你构建登录表单，或任何希望**这个**动作导致**那个**结果的系统时，显式编程软件是再合理不过的选择。你可以通过推理来理解这样的代码。几乎不用担心某天软件心情不好，厌倦了这种"登录业务"，何不试试让用户*退出*登录？你的代码永远只会精确地执行你的指令。

但假设你想要一个能够检测照片中是否包含人脸的软件。你会如何着手呢？

```javascript
function isThisAHumanFace(pixels) {
  if (
    hasEyes(pixels) &&
    hasEars(pixels) &&
    hasNose(pixels) &&
    hasMouth(pixels)
  ) {
    return true
  }
  return false
}
```

也许你会从推理开始：人的头部由眼睛、耳朵、鼻子和嘴巴组成。如果照片是从上方拍摄的，我们只能看到头顶怎么办？从下方拍呢？如果他们倒立，或者半边脸在阴影中呢？如果他们戴着松垮的帽子呢？如果他们有胡子，或者长发遮住了眼睛呢？试图在这样的场景中定义每一种可能性，很快就会变得非常复杂。

深度学习提供了一种从根本上不同的构建软件的方法。与其显式枚举软件可能遇到的每一个特征，不如向计算机提供示例，让*计算机*自己找出正确答案的方法。

这就是深度学习的承诺。解决那些传统上用常规编程难以甚至无法解决的问题。并在此过程中，彻底改变我们构建软件的方式。

当我开始学习深度学习时，我希望有这样一本书。我本质上是个黑客，通过实践来学习。

大多数深度学习书籍都假设读者具备扎实的数学或统计背景。传统上这不成问题，因为任何想进入这一领域的人，都需要处理要求这些背景的问题。

如今，在更好的硬件、更好的框架以及研究新发现的推动下，情况开始改变。我们正看到一系列全新的用例涌现，与程序员、设计师、作家、艺术家和诗人息息相关。未来几年，我相信神经网络将融入所有软件领域，无论行业如何。

本书的目标是通过黑客精神和在实际项目中使用它们，揭开神经网络的面纱，为你迎接那个未来做好准备。

要充分从本书中获益，我假设你熟悉现代 JavaScript，或者至少有足够的自信能应付过去。如果你确实需要对 JavaScript 的入门指导，参考资料部分有一些很棒的推荐。

## 本书的组织结构

大多数章节开头都会有一个 URL，提供一个编写代码的沙盒环境，一切已配置就绪，看起来像这样：

`https://dljsbook.com/i/inference`

当然，如果你愿意，也可以在本地运行示例。如果这样做，请通过 `npm` 安装以下库：

- `@dljsbook/data` — 这是全书主要使用的数据集。
- `@dljsbook/ui` — 这是支持你的模型的主要 UI 组件集。
- `@dljsbook/models` — 包含预训练模型的链接。
- `@tensorflow/tfjs` — 这是全书主要使用的深度学习框架。
- `@tensorflow/tfjs-vis` — （可选）这是一个可视化辅助工具，用于在浏览器中显示图表、图像和表格。我们将在编码过程中用它来记录各种项目。

TensorFlow.js 的文档非常出色，除非与当前主题特别相关，否则我会避免重复叙述。

深度学习领域变化极快。事物不断演进，而且速度很快。如果有什么遗漏、令人困惑或完全错误的地方，请发邮件至 `feedback@dljsbook.com` 告知我，以便我在下一版本中修正。

祝黑客之旅愉快！

## 1. 什么是深度学习

我小的时候，读到过一个关于塞尔维亚人卡尔法·马诺伊洛（Kalfa Manojlo）的故事。他是一个铁匠学徒，梦想成为人类历史上第一个飞起来的人。

他并非第一个尝试者。几个世纪以来，人们像鸟一样拍打手臂，却没有取得明显的成功，但马诺伊洛带着一种"太年轻以至于不知道天高地厚"的自信，相信自己能造出比以往任何翅膀都更好的翅膀。1841 年 11 月的一个寒冷日子，马诺伊洛带着他有翼的装置，爬上了镇海关大楼，在一群困惑的围观者上方腾空而起。

除非你是塞尔维亚人，否则你可能从未听说过这个人，所以你大概能猜到发生了什么：马诺伊洛头朝下栽进了附近的雪堆里，引来围观人群的一片欢笑。（在 1840 年代，这算是相当不错的娱乐了。）

许多早期的飞行尝试都是如此。人们认为要像鸟一样飞，就得模仿鸟。这个假设并非没有道理；鸟类已经飞得相当好、相当久了。但要在人类尺度上征服飞行，需要一种从根本上不同的方法。

神经网络，驱动深度学习的引擎，灵感来源于人类大脑，尤其是它随时间学习的能力。类似于生物大脑，它们由相互连接的细胞组成，这些细胞会随着刺激暴露而变化。然而，神经网络实际上更接近于"类固醇增强版"的统计学，而非人类大脑，而且我们构建和训练它们的策略，很快就与动物王国的任何东西分道扬镳。

神经网络至少可以追溯到上世纪50年代，从那时起人们就在追问：我们何时才能期待机器实现意识？由于说话者不同，"人工智能"这个词可能指从逻辑回归到天网接管世界的一切。因此，我们转而将我们感兴趣的技术称为**机器学习**和**深度学习**。

机器学习就是进行预测。仅此而已。你输入数据，然后得到输出数据。这包括一系列不属于深度学习范畴的方法，其中许多是传统的统计方法。而深度学习则涵盖了我们将在本书中研究的特定技术——神经网络。

### 深度学习的普及

尽管神经网络背后的概念至少从上世纪50年代就已存在，但其在工业界的爆发式增长只是近十年的事，这主要得益于硬件、数据量和前沿研究的进步。

事实证明，让机器进行预测，并赋予其改进预测的工具，其应用范围之广令人惊叹。

你可能已经通过市场上流行的虚拟助手，如 `Siri`、`Alexa` 或 `Google Home`，体验过神经网络的应用。当你用面部或指纹解锁手机时，那就是神经网络在起作用。你的手机键盘上运行着一个神经网络，它预测你接下来可能要输入的词语，或在邮件应用中自动建议可能的短语。也许你还遇到过提示你为上传的照片标记朋友的情况，朋友们的面孔被高亮显示，并自动建议他们的名字。

深度学习能够以超越人类的准确度识别和分类图像。深度学习会监控你的收件箱以过滤垃圾邮件，并监控你的购物行为以检测欺诈。一个自主智能体使用深度学习来决定在围棋游戏中走哪一步。一辆自动驾驶汽车使用深度学习来决定是加速、减速还是向左或向右转。对冲基金使用深度学习来预测购买哪些股票，商店则使用它来预测需求。杂志和报纸使用深度学习自动生成体育报道摘要，医生则使用深度学习来识别癌细胞、进行手术和测序基因组。研究人员最近训练了一个神经网络，能够[在医生诊断出之前很久就检测出早期阿尔茨海默病](https://www.ucsf.edu/news/2018/12/412946/artificial-intelligence-can-detect-alzheimers-disease-brain-scans-six-years)。

几乎没有哪个行业不会因深度学习而发生巨大变革，而这些变革的到来不是以十年计，而是*就在今天*，并在未来几年内发生。

谷歌大脑联合创始人吴恩达经常将这项技术称为"[新电力](https://www.ted.com/talks/andrew_ng_the_new_electricity)"：一项将变得无处不在，嵌入到我们周围每一种设备中的技术。这一即将到来的巨变对我们构建应用和编写软件的方式有着深远影响。特斯拉AI总监安德烈·卡帕西称之为"软件2.0"：

> 事实证明，现实世界中很大一部分问题具有这样的特点：收集数据（或者更一般地说，定义一种期望的行为）要比明确编写程序容易得多。在这种情况下，程序员将分成两个团队。2.0程序员手动策划、维护、整理、清洗和标注数据集；每一个标注的例子都实实在在地"编写"着最终系统，因为数据集通过优化被编译成了2.0代码。与此同时，1.0程序员则维护着周边的工具、分析、可视化、标注接口、基础设施以及训练代码。—— [安德烈·卡帕西](https://twitter.com/karpathy/status/993102004120911874)

### 智能设备

传统上，神经网络只能在服务器上运行，即那些拥有足够计算能力来支持它们的大型计算机。这种情况正在开始改变。

公司正投入巨资改进消费级硬件以运行神经网络。苹果公司最近发布的NPU芯片——一种嵌入每台新款iPhone的专用神经处理单元——比[上一年的机型](https://www.apple.com/iphone-11/)性能提升了惊人的9倍。随着摩尔定律在传统CPU上放缓，制造商发现通过专注于更专业的领域（如神经网络）可以获得巨大收益。这意味着，消费级硬件将越来越多地配备强大的专用硬件，专门优化以高效运行神经网络。

而这恰逢其时，因为有令人信服的理由在设备端直接运行神经网络。

一个重要原因是隐私。消费者和政府越来越关注数据是如何被收集、使用和存储的。如果你在设备端运行神经网络，数据就永远不需要离开设备，所有处理都可以在本地完成。这对那些厌倦了在新闻中听到又一起数据泄露事件的用户来说是一个强有力的论点，同时也为需要更尊重隐私的新用例开辟了道路，比如智能设备扩展到我们家中更私密的空间。

另一个原因是延迟。如果你在一辆自动驾驶汽车中，你不能依赖云连接来检测前方是否有行人。即使连接良好，如果你在服务器上处理60帧/秒的视频或音频流，也很难进行实时分析；对于尖端的AR和VR应用来说更是如此。在设备端直接处理避免了往返传输。

消费设备可以直接访问各种传感器——接近传感器、运动传感器、环境光传感器、湿度传感器——神经网络可以接入这些传感器，而这些设备反过来又为神经网络提供了丰富的直接交互平台，这是服务器无法比拟的。

> 我相信我们目前正处于一个拐点，移动设备将很快主导推理。整个AI生态系统的增长将由移动端推理能力推动。得益于移动生态系统的规模，世界将充满由主流AI技术驱动的惊艳体验……随着移动设备变得更强大，那些曾经只在云端可行的任务正在被推向边缘。—— Fritz.ai首席技术官Dan Abdinoor

随着越来越多的公司面临是在服务器上还是直接在设备上部署神经网络的抉择，答案将越来越倾向于后者。这完全合情合理。

### Javascript与神经网络

尽管不乏用于设备端神经网络的领域特定语言，但我认为 `Javascript` 在未来*设备端*神经网络市场中占据一席之地的位置很有利。

`Javascript` 拥有一种变色龙般的能力，可以存在于每个平台、每个地方。它首先拥有庞大的基础装机量——每部手机和每台电脑上的每个浏览器都有，但它也是构建原生移动应用开发（使用 `React Native`）、原生桌面应用开发（`Electron`）或服务器端开发（`Node.js`）的热门环境。

在大多数AI框架（例如 `Tensorflow`）中，框架充当高级抽象与实际分派给GPU的数学运算之间的翻译层。由于底层的数学层是C++，软件开发者可以自由地用任何最顺手的语言来构建抽象。

`Javascript` 非常适合本书的目的，因为你已经通过网络浏览器安装了它，并且它在处理丰富的交互体验方面表现出色。虽然我们将在本书中编写的网络都设计为在浏览器中运行，但你可能希望将来处理需要更多计算的更大数据集；如果这样，所有示例都可以移植到 `Node.js` 中运行，并可以利用你手头的任何服务器端GPU。

> 任何可以用 `JavaScript` 编写的应用程序，最终都将用 `JavaScript` 编写。—— Jeff Atwood，StackOverflow联合创始人

使用 `Javascript` 进行深度学习的最大缺点是生态系统尚不成熟。`npm` 在支持深度学习的包的广度和深度上仍落后于Python的工具，大量的资源、教程和书籍都使用Python或R来演示AI概念。对我来说，这为社区挺身而出、贡献下一代工具提供了机会。`Javascript` 是一门灵活的语言，我毫不怀疑开发者们很快就会填补这些空白。

### 神经网络

我们已经讨论了神经网络为何重要，但神经网络到底*是*什么？

之前我们说过机器学习就是进行预测的行为。更准确地说，你输入数字，这些数字经过若干数学函数的处理，然后输出新的数字。

神经网络的基本构建单元是**神经元**。在代码中，神经元通常被称为**单元**。

![](img/f1a03425b65840a4fcde2113e84f5d40_12_0.png)

*一个单独的神经元*

神经元接收一个数字并对其进行变换。你在构建网络时会指定这种变换的性质。

一组神经元构成一个**层**。

![](img/f1a03425b65840a4fcde2113e84f5d40_12_1.png)

#### 一层神经元

由于层是多个神经元协同工作的集合，它能够完成比单个神经元丰富得多的计算。

神经元通过**权重**与其他神经元相连接。

![](img/f1a03425b65840a4fcde2113e84f5d40_13_0.png)

权重描述了给定一对神经元之间连接的强度。权重越大，意味着两个神经元之间的连接越强，该神经元对最终预测的影响力也就越大。

神经网络由若干层组成。

![](img/f1a03425b65840a4fcde2113e84f5d40_14_0.png)

*神经网络中的层*

这张图展示了一个三层神经网络。第一层是**输入层**，是数据进入网络的入口。最后一层是**输出层**，负责将网络变换后的值输出。

中间的层称为**隐藏层**。隐藏层构成了神经网络的主体，正是拥有大量隐藏层的网络催生了"深度学习"这一说法：这些网络是"深层"的。你可以使用的隐藏层数量没有上限。

![](img/f1a03425b65840a4fcde2113e84f5d40_15_0.png)

*一个复杂的神经网络*

神经网络存在于两种阶段之一：**推理**或**训练**。

**推理**描述的是数据在网络中单向前进流动的过程，从输入层流向输出层。你可以将其理解为网络根据给定的输入值*预测*期望的输出。例如，你可能会向网络输入一张动物的图片，网络可能会回答"狗"。

当你这样做时，特定的神经元会根据某些特征的存在与否而被激活：它有毛吗？它有耷拉的耳朵吗？它的舌头是否以奇怪的角度伸出？基于对这些问题的回答，网络可能会回答"是的，我认为这是一只狗！"

![](img/f1a03425b65840a4fcde2113e84f5d40_16_0.png)

*我认这大概是一只狗，我有99.9%的把握*

推理通常是——虽然并非总是如此——用户与你的神经网络交互的方式。

**训练**描述的是数据在网络中前进*和*后退流动的过程。根据网络预测的准确程度，变化会反向传播，调整权重，从而使网络能够不断改进，在未来做出更准确的预测。你可能会向网络输入一百张狗的照片，让网络自己——独立地——发现所有狗通常都有毛和角度奇特的舌头。

> 你可能会看到**前向传播**和**反向传播**这两个术语。它们分别是描述推理和训练中某个要素的正式用语。

通常，这两个阶段——推理和训练——是分开处理的，在本书中我们也将如此。我们将首先探讨**推理**，包括如何与预训练的神经网络交互、如何向它们传递数据以及如何解读预测结果。之后，我们将讨论**训练**，包括如何从零构建神经网络以及如何训练它们以返回准确的预测。

我们将从学习如何在浏览器中加载神经网络并使用它开始。

### 推理

![](img/f1a03425b65840a4fcde2113e84f5d40_17_0.png)

*《预言者》，1916年，乔治·德·基里科*

## 2. 进行预测

```
`>_ https://dljsbook.com/i/inference`
```

> 学术界可能会惊讶地得知，在许多机器学习系统中，实际上只有极少部分代码在做"机器学习"。当我们认识到一个成熟的系统最终可能最多只有5%是机器学习代码，而至少95%是胶水代码时，与其重用一个笨拙的API，不如重新实现，这看起来是一个好得多的策略。

>

> — **D. Sculley 等人**

你是否构建过依赖用户准确标记他们上传内容的应用？如果是，你可能已经发现无法指望用户准确地标记内容，甚至根本不会去标记。

部分原因在于这很麻烦。还记得 `Google+` 吗？它的一项重大创新是提示你将朋友归类到"圈子"中，以便为你提供更相关的内容流，但没有人有时间去做这件事。

为了更容易从用户那里收集准确的标签，我们可以构建一个神经网络，在上传图片时自动建议标签。

在本示例及后续章节中，我们将使用一个名为**MobileNet**的神经网络。（并非所有神经网络都有名字，但这个有）。`MobileNet` 是由Google开发的神经网络。它被设计得小巧而高效，非常适合在浏览器中使用。

所有神经网络都是在某个数据集上训练的，如果你能获取到原始数据集，你可以期望网络的表现达到或接近其理论最佳水平。`MobileNet` 是在一个名为**ImageNet**的数据集上训练的。它的广度和分类质量（可选1000个类别），以及其规模（每个类别平均500张图片），使其成为建立图像分类基准的一种"黄金标准"。

![](img/f1a03425b65840a4fcde2113e84f5d40_19_0.png)

让我们深入这个数据集，看看里面是什么样的。`@dljsbook/data` 包提供了一个便捷的接口，用于从 `ImageNet` 加载图片。你可以用以下方式加载图片：

```javascript
import {ImageNet} from '@dljsbook/data'
const imageNet = new ImageNet()
imageNet.getImage().then(data => data.print())
```



如果`tfvis`可用，这会将图片打印到`tfvis`；否则会打印到浏览器控制台。

> 来自`@dljsbook`的任何`print`调用都接受一个可选的HTML元素作为第一个参数，例如`print(document.getElementById('root'))`。

![](img/f1a03425b65840a4fcde2113e84f5d40_20_0.png)

*将来自ImageNet的图片打印到你的浏览器*

现在你已经了解了我们所处理的数据类型，让我们来看看**推理**实际运行的例子。我们将加载MobileNet并向其输入一张随机图片，看看它有多准确。使用MobileNet执行推理的代码如下：

```javascript
import * as tf from '@tensorflow/tfjs'
import {ImageNet} from '@dljsbook/data'
import {MobileNet} from '@dljsbook/models'
const imageNet = new ImageNet()
imageNet
  .ready()
  .then(() => {
    // load the model
    return tf.loadModel(MobileNet.url).then(neuralNetwork => {
      // get a random image
      return imageNet.getImage().then(data => {
        // make a prediction
        const prediction = neuralNetwork.predict(data.image)
        // print the image
        data.print()
        // print the prediction
        imageNet.translatePrediction(prediction)
      })
    })
  })
  .catch(err => console.error(err))
```

如果我们打开`tfvis`或浏览器控制台，应该能看到一张图片及其对应的类别。再次运行代码可以加载一张新的随机图片。我们将逐行讲解这段代码。

第一行通过一行代码从网络加载一个神经网络到你的浏览器中：

```javascript
tf.loadModel('path_to_a_network')
```

> ℹ️ `model`通常可以与神经网络互换使用。

`tf.loadModel`返回一个解析为神经网络的Promise。网络加载完成后，我们可以从ImageNet数据集中加载一张随机图片：

```javascript
const image = ImageNet.getRandomImage()
```

并将这张随机图片输入神经网络：

```javascript
const prediction = neuralNetwork.predict(data.image)
imageNet.print(prediction)
```

这会返回一个类别。接下来我们看看`prediction`变量。要将`prediction`转换为普通数组，可以这样写：

```javascript
const pred = prediction.dataSync()
```

这将返回1000个数字，对应1000个类别。

> 如果你直接写`console.log(prediction)`，你会看到一些奇怪的输出。这是因为`prediction`是一个Tensor（张量），而不是一个数字。要直接查看`prediction`的输出，请写`prediction.print()`。Tensor是我们将在第三章深入探讨的一种数据容器。

我们可以使用这段代码片段来找到预测值最高的一类：

```javascript
const pred = prediction
  .as1D()
  .argMax()
  .dataSync()[0]
```

这会提取出最高数值，该数值对应于网络最自信地认为与图像匹配的类别。我们可以将预测值映射到与该类别相匹配的字符串：

```javascript
console.log(ImageNet.classes[pred])
// Dog
```

为什么网络返回的是一个数字，而不是直接返回类别的名称？

在上一章中，我们讨论了推理（Inference）就像网络在看一张狗的照片并询问：“它是否有耷拉的耳朵？舌头？它是一只狗！” 实际上，更准确的说法是，网络接收到的数据是一系列数字（例如11010），每个数字代表一个像素值，然后网络输出一个数字（例如61），这个数字随后必须被解释为“狗”或不是。

神经网络完全处理数字，所有你发送给网络并从中收集的数据都需要进行转换。虽然转换网络输出的数据通常非常简单，但在数据进入模型*之前*对其进行准备和转换可能会更复杂。

让我们来看看如何实现。

## 3. 数据与张量 (Data and Tensors)

```
>_ https://dljsbook.com/i/data
```

> 数据科学中80%的工作是在清洗数据，另外20%是在抱怨清洗数据……数据清洗在数据科学中所占的比例远高于外界的预期。实际上，训练模型通常只占机器学习工程师或数据科学家工作量的一小部分（不到10%）。

> — Anthony Goldbloom, Kaggle CEO

所有神经网络都始于数据。

什么是数据？数据是我们衡量、收集、操作并最终进行预测的对象。

数据可以是任何能够在计算机中以数字形式表示的内容。许多东西都可以被视为数据。显然，任何数值型内容，比如在电子表格或数据库表中找到的数据，都可以是数据。

| ID | crim | zn | indus | chas | nox | rm | age | dis | rad | tax | ptratio | black | lstat | medv |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0.00632 | 18 | 2.31 | 0 | 0.538 | 6.575 | 65.2 | 4.09 | 1 | 296 | 15.3 | 396.9 | 4.98 | 24 |
| 2 | 0.02731 | 0 | 7.07 | 0 | 0.469 | 6.421 | 78.9 | 4.9671 | 2 | 242 | 17.8 | 396.9 | 9.14 | 21.6 |
| 4 | 0.03237 | 0 | 2.18 | 0 | 0.458 | 6.998 | 45.8 | 6.0622 | 3 | 222 | 18.7 | 394.63 | 2.94 | 33.4 |
| 5 | 0.06905 | 0 | 2.18 | 0 | 0.458 | 7.147 | 54.2 | 6.0622 | 3 | 222 | 18.7 | 396.9 | 5.33 | 36.2 |
| 7 | 0.08829 | 12.5 | 7.87 | 0 | 0.524 | 6.012 | 66.6 | 5.5605 | 5 | 311 | 15.2 | 395.6 | 12.43 | 22.9 |
| 11 | 0.22489 | 12.5 | 7.87 | 0 | 0.524 | 6.377 | 94.3 | 6.3467 | 5 | 311 | 15.2 | 392.52 | 20.45 | 15 |
| 12 | 0.11747 | 12.5 | 7.87 | 0 | 0.524 | 6.009 | 82.9 | 6.2267 | 5 | 311 | 15.2 | 396.9 | 13.27 | 18.9 |
| 13 | 0.09378 | 12.5 | 7.87 | 0 | 0.524 | 5.889 | 39 | 5.4509 | 5 | 311 | 15.2 | 390.5 | 15.71 | 21.7 |
| 14 | 0.62976 | 0 | 8.14 | 0 | 0.538 | 5.949 | 61.8 | 4.7075 | 4 | 307 | 21 | 396.9 | 8.26 | 20.4 |
| 15 | 0.63796 | 0 | 8.14 | 0 | 0.538 | 6.096 | 84.5 | 4.4619 | 4 | 307 | 21 | 380.02 | 10.26 | 18.2 |
| 16 | 0.62739 | 0 | 8.14 | 0 | 0.538 | 5.834 | 56.5 | 4.4986 | 4 | 307 | 21 | 395.62 | 8.47 | 19.9 |

电子表格数据

正如我们所见，图像是另一种常见的数据源：

![](img/f1a03425b65840a4fcde2113e84f5d40_24_0.png)

图像数据

音频和视频也很常见：

![](img/f1a03425b65840a4fcde2113e84f5d40_25_0.png)

### 音频和视频数据

文本、PDF、文档、网页或任何包含文本的内容都是数据：

```
CLOSE ON A PLAQUE

ON A PLAQUE
We pull back from the name JEFFREY LEBANEK engraved in silver
to reveal that it's one of many plaques, from Variety Clubs International,
honoring Lebanow as ACHIEVER OF THE YEAR.

Reflected in the plaque we see the Sude entering the room
with a YOUNG MAN. We hear the door slam shut.

YOUNG MAN
And this is the study. You can see
the degrees, the publications, honorary
degrees, et cetera.

SUDE
Yes, uh, very impressive.

YOUNG MAN
Please, feel free to inspect them.

SUDE
I'm not really, uh.

YOUNG MAN
Please! Please!

SUDE
Uh-huh.
```

### 文本数据

来自自动驾驶汽车顶部的激光扫描记录、医疗设备的EMR（电子病历），甚至是大脑波的EKG（心电图/脑电图）都是数据。只要能以数字形式表示——只要能被测量——它就可以是数据。

数据的具体性质决定了我们构建的神经网络的所有细节。

由于神经网络仅在数字上运行，任何数据都必须转换为其等效的数字形式，根据所使用的数据类型，有多种常用的实现策略。对于图像，像素数据已经处于数字形式（分布在三个RGB通道中），尽管像素值通常被重新采样到-1和1之间。音频文件可能会被处理成某种更高层级的表示形式，例如梅尔频谱图（mel spectrogram）。单词可以分别被分配一个数字，或者更好地，使用由预训练语料库提供的词嵌入（word embeddings）集。

在将数据发送到神经网络之前，数据必须被封装在一个数据容器中以便消费。这个容器被称为张量（Tensor）。

### 张量：数据操作的主力军

张量是一个从数学领域引入的概念。它们为存储多维数组提供了容器，并提供了对其数据执行矩阵代数的机制。

![](img/f1a03425b65840a4fcde2113e84f5d40_26_0.png)

除了提供数据容器外，张量还指定了维度（dimension）、形状（shape）、类型（type），并描述了可以在其上执行的有效变换。

这是一个3维张量的示例：

![](img/f1a03425b65840a4fcde2113e84f5d40_27_0.png)

3x3x3张量

张量的维度也被称为它的**秩 (Rank)**。我们可以将上面的3维张量描述为“秩为3”的张量。

> 常见的秩3张量可能包括时间序列数据，而秩4张量可能包括图像数据，秩5张量可能包含视频数据。

张量还具有特定的形状。例如，如果我们处理一个包含100张图像的列表，每张图像的宽和高为28px，且各有3个颜色通道，我们可以将形状描述为：

```
[100,28,28,3]
```

张量还具有特定的类型（例如`float32`），并描述了可以在其上进行的有效变换。

我们可以通过以下代码从零开始创建张量：

```javascript
import * as tf from '@tensorflow/tfjs'
tf.tensor2d([[1, 2], [3, 4]])
```

在这里，我们指定了一个二维（或秩为2）的张量，其中包含四个数字。

### 内存管理

作为一种具有强大垃圾回收机制的动态语言，Javascript通常不需要程序员手动管理内存。

新的语言能力正在改变这一点。随着在Web上进行3D渲染和高级图形处理的能力，浏览器制造商引入了新技术，提供了对内存的细粒度访问，并在处理过程中允许Javascript开发者更好地控制性能。

不足为奇的是，神经网络也受益于并需要类似水平的性能精度。

张量底层的数据结构是`TypedArray`。`TypedArray`为处理和操作数据提供了一种高效机制。它们由一个底层的数据缓冲区`ArrayBuffer`以及一个用于操作该缓冲区数据的对象`DataView`定义。我们可以直接创建视图，并在后台创建缓冲区：

```javascript
const typedArray = new Int8Array(5)
typedArray[0] = 1
typedArray[1] = 2
// Int8Array(5) [1, 2, 0, 0, 0]
```

或者，我们可以将缓冲区与视图分开显式声明：

```javascript
const buffer = new ArrayBuffer(8) // 8-byte ArrayBuffer.
const typedArray = new Int8Array(buffer)
typedArray[0] = 1
// Int8Array(8) [1, 0, 0, 0, 0, 0, 0]
```

```javascript
const buffer = new ArrayBuffer(8) // 8-byte ArrayBuffer.
const typedArray = new Int16Array(buffer)
typedArray[0] = 1
// Int16Array(4) [1, 0, 0, 0]
```

有许多同名的类型化数组（Typed Arrays）可用。关于每种数组及其字节大小的详细介绍请参阅“资源”章节。

虽然Tensor在底层依赖于`TypedArray`，但一旦数据转换为Tensor形式，通常就会保持该状态。不过，我们稍后会看到在数据转换为Tensor之前需要进行预处理的示例；在这些情况下，出于性能原因，将数据存储在`TypedArray`中通常非常有用。

#### 垃圾回收

作为Javascript程序员，我们在日常编程中很少需要担心内存管理，这些都交给了我们的C和Java同行。但在浏览器端进行深度学习时，我们不再享有这种奢侈；我们必须自己清理内存。

`TensorFlow.js`提供了两种销毁Tensor的机制。首先，我们可以通过调用`dispose`手动销毁Tensor：

```javascript
const x = tf.tensor1d()
x.dispose()
```

一个更简单的选择是将代码包裹在`tf.tidy`的回调函数中，它会监控代码中的Tensor并在回调结束时自动释放它们：

```javascript
tf.tidy(() => {
  const x = tf.tensor1d()
  const y = x.sub(1)
  return y
})
// x 将被清除
```

> 一个重要的注意事项是`tf.tidy`仅接受同步函数。任何从promise或async函数内部返回的内容都无法正常工作。

对于简单的示例，内存管理不会是一个大问题，但当我们处理图像和音频等内容时，正确管理内存就变得至关重要。

在掌握了这些概览之后，接下来让我们看一个Tensor实际运行的示例。

## 4. 如何准备图像数据

```
`https://dljsbook.com/i/images`
```

> 任何足够先进的技术都与魔法无异。

— 亚瑟·克拉克（Arthur C. Clarke）

接下来我们将学习如何获取任意图像数据并将其转换为Tensor。

在之前的章节中，我们看到了如何将一个已经构建好的Tensor传递给MobileNet进行推理。在现实世界中，无论是以上传图像还是摄像头数据，我们总需要自己编写代码将像素转换为Tensor。

在你开始在互联网上寻找图像之前，先给你一个提醒：互联网上的许多图像不支持CORS访问。如果仅仅是用`<img src="" />`显示图像，这没有问题，但为了读取实际的像素，`Tensorflow.js`依赖于`canvas`元素，而出于安全原因，`canvas`元素要求图像源必须具有有效的CORS策略。

这意味着对于我们来说，尝试使用互联网上随机的图像通常会失败。解决此问题的方案包括：自行托管图像（并设置有效的CORS策略）、使用支持CORS的图像托管源（如Imgur），或设置一个类似于`CORS Anywhere`的代理服务器。

在本章中，我们将使用来自`@djsbook/data`包中的特定图像，具体为：

![](img/f1a03425b65840a4fcde2113e84f5d40_32_0.png)

我们可以通过以下方式获取图像：

```javascript
import {ImageNet} from '@djsbook/data'
const imageNet = new ImageNet()
const dog = imageNet.dog
```



如果我们对`dog`执行`console.log`，我们会看到它是一个`<img />`的实例——这正是我们需要处理的对象。

我们可以使用内置方法`tf.fromPixels`轻松地将图像像素转换为Tensor：

```javascript
dog.onload = () => {
  const pixels = tf.fromPixels(dog)
}
```

在读取像素之前，请确保图像已加载；如果出现类似`Error: Requested texture size [0x0] is invalid.`的错误，则表明`loadPixels`在图像加载完成之前就被调用了。

`pixels`应该是一个三维Tensor，或称为“秩3 (Rank 3)”Tensor。我们可以通过以下方式检查该Tensor：

```javascript
pixels.print()
```

或者检查其形状（shape）：

```javascript
console.log(pixels.shape)
```

图像的大小为312x500像素，但MobileNet要求224x224的正方形图像。为了将我们的狗图像转换为正确的格式，我们首先必须对其进行裁剪和缩放，以便MobileNet能够正确处理。

> 并非所有神经网络都要求正方形图像，但为了构建一个通用性强的神经网络，选择正方形是一个稳妥的选择，因为正方形能适配最广泛的图像尺寸配置。如果你训练自己的网络，只要对每张图像保持一致，你可以指定任何你想要的形状。

一种简单的缩放图像方法是直接在图像标签上设置宽度和高度属性，例如`<img src="" height="250" width="178" />`。虽然在这种特定情况下*确实*能缩放图像，但这并不是一个好的实践，因为它的速度较慢，且无法利用WebGL层。此外，它将代码限制在浏览器环境中，这意味着它将不兼容Node.js。

相反，更好的策略是将图像作为纯Tensor来操作。我们将执行的图像处理操作包括：

- 缩放和裁剪图像
- 扩展Tensor的维度
- 将Tensor转换为适当的格式

### 缩放与裁剪

为了裁剪图像，我们可以使用以下函数（代码包含行内注释）：

```javascript
const crop = tensor => {
  const height = tensor.shape[0]
  const width = tensor.shape[1]
  // 寻找最小尺寸；这将是我们裁剪的目标尺寸
  const size = Math.min(height, width)
  // 确定起点；对于较小尺寸，
  // 这将是最小值；对于较大尺寸，
  // 这将是一个任意的较小点
  const startHeight = height / 2 - size / 2
  const startWidth = width / 2 - size / 2
  // 最后进行裁剪。数组的第三个参数
  // 对应于图像的颜色通道。
  return tensor.slice([startHeight, startWidth, 0], [size, size, size])
}
```

Tensorflow.js提供了一个便捷的缩放函数`tf.image.resizeBilinear`，如果我们将两者结合，可以得到：

```javascript
const dimensions = [224, 224]
const croppedImage = tf.tidy(() => {
  return crop(tf.image.resizeBilinear(pixels, dimensions))
})
```

> 你不需要硬编码维度，可以通过`model.layers[0].batchInputShape`检查模型的第一个层。这就是网络期望接收的形状。截掉第二和第三个数字即可得到网络期望的宽度和高度。我们将在后面的章节中介绍这一点。

此时，我们的Tensor是一个秩3 Tensor，因为我们给了它三个维度的数据——宽度、高度和颜色。MobileNet仅接受4维Tensor，因此我们需要将其转换为秩4 Tensor。这还将允许我们将任意数量的图像拼接在一起，事实上，我们可以在单次传递中向MobileNet传递多张图像。在训练期间，我们会一次传递许多图像，届时也将为此目的使用秩4 Tensor。

我们可以通过*扩展Tensor的维度*轻松地将秩3 Tensor转换为秩4 Tensor：

```javascript
const pixels4d = croppedImage.expandDims(0)
```

参数`0`指定了轴（axis），即插入形状1的“维度索引”。

过程的最后一步是操作像素值本身。像素值最初是0到255之间的整数。MobileNet期望的是-1到1之间的浮点数。为了转换它，我们可以使用以下函数：

```javascript
// 将像素数据转换为 tensor
const floatPixels = pixels4d.toFloat()
const dividedPixels = floatPixels.div(tf.scalar(127))
const manipulatedPixels = dividedPixels.sub(tf.scalar(1))
```

我们首先将整数转换为浮点数，然后除以127（得到0到2之间的数），然后减去1（得到-1到1之间的数——稍微超出一点也没关系）。

这就是为MobileNet准备图像所需的全部代码。让我们试着预测一些数据吧！

```javascript
import * as tf from '@tensorflow/tfjs'
import {MobileNet} from '@dljsbook/models'
// const manipulatedPixels = ...上述代码...
tf.loadModel(MobileNet.url).then(neuralNetwork => {
  // 将 Tensor 喂给网络
  const prediction = neuralNetwork.predict(manipulatedPixels)
  // 获取置信度最高的预测结果并打印
  const pred = prediction
    .as1D()
    .argMax()
    .dataSync()[0]
  console.log(pred)
  console.log(ImageNet.classes[pred])
})
```

如果一切顺利，网络应该会产生一个`254`的数值，并显示一个人类可读的类别"pug, pug-dog"。

除了使用`<img />`标签读取图像外，我们还可以将网络摄像头像素输入到网络中。向`tf.fromPixels`提供一个HTML`<video />`元素，或者在`@dljsbook/UI`包中找到一个方便的网络摄像头UI组件：

```javascript
import {Webcam} from '@dljsbook/UI'
const webcam = new Webcam(document.body)
webcam.getVideo().then(video => {
  // your image processing code from above
})
```

使用与之前完全相同的代码，从`tf.fromPixels`开始。

请记住，ImageNet由1000个明确定义的类别组成，因此从你的网络摄像头获得的任何预测结果都可能不准确，除非你恰好符合ImageNet中某个可用类别。

我们可以通过向一个在MobileNet之上训练并针对我们特定数据集进行调整的网络提供*自己的*类别来克服这一限制。这个过程被称为**迁移学习**，它使我们能够构建能够预测各种图像的神经网络。

要了解如何做到这一点，首先我们需要讨论什么是训练。

### 训练

![](img/f1a03425b65840a4fcde2113e84f5d40_37_0.png)

The Lion Queen, 1874

## 5. 训练你的神经网络

> "你想知道如何画一幅完美的画吗？很简单。让自己变得完美，然后自然地去画。"
>
> —— 罗伯特·M·波西格，《禅与摩托车维修艺术：对价值观的探究》

到目前为止，我们只与运行在**推理**模式下的神经网络进行过交互。这通常是（尽管并非总是）你的神经网络用户与之交互的方式。用户以某种特定格式提供数据，并从网络获得相应的预测结果。

而另一方面，你可能会将大部分时间花在以**训练**模式与你的网络打交道上：教网络如何产生你想要的适当预测。

我们通过向神经网络提供原始数据以及与每条数据关联的结果（我们称之为标签）来训练它。

当网络运行在推理模式并进行预测时，数据单向流动——从前端进，从后端出。当训练网络时，数据*向前和向后*流经网络。网络接受一些输入并进行一些预测，将这些预测与你提供的标签进行比较，并调整其内部结构，使未来的预测更加准确。

一个有效的训练过程有三个组成部分：**数据、奖励和练习**。

我们在前面的章节中已经看到了**数据**的示例。数据可以是任何可以用数字形式表示的东西。图像、音频和视频都是有效的数据，文本、表格数据、金融信息、激光雷达记录等也是如此。

就我们的目的而言，我们在训练期间提供的所有数据都必须有一个关联的标签，指示我们希望网络学习的内容。如果你的图像检测网络需要区分猫和狗的图片，你必须提供一组猫和狗的图像，并且每张图像都要正确标注。

> 本书涵盖的训练类型是**监督学习**：在有标签数据的情况下进行的训练。还有另一种类型的训练，**无监督学习**，即网络尝试从无标签数据中学习。

当网络自我改进时，我们对其进行**奖励**，而网络获得奖励的方式是通过减少一个叫做损失的东西。

**损失**是衡量网络预测错误程度的指标。损失越大，预测越不准确。神经网络的目标是随着时间推移不断缩小损失；损失越接近0，效果越好。

| 预测值 | 实际值 | 绝对误差差值 |
|---|---|---|
| 1 | 2 | 1 |
| 2 | 0 | 2 |
| 3 | 1 | 2 |
| 总计 | | 5 |

在上面的表格中，如果我们把误差值——实际值与预测值之间的绝对差——加起来，得到的损失为5。这为我们的网络提供了一个明确的指标来衡量其表现，同时也提供了一个改进的方向。你选择如何衡量损失是神经网络架构中的一个重要组成部分。所有深度学习库都标配了许多常用的损失函数，对于什么类型的问题使用什么损失函数有通用的指导原则，尽管你总是可以尝试新的损失函数。

损失往往与准确率相关。随着损失下降，准确率上升，不过准确率总是被限制在0-100%之间，而损失可以是任何范围。

> TensorFlow.js开箱即提供了一系列损失函数，包括`meanSquaredError`、`meanAbsoluteError`和`meanAbsolutePercentageError`。完整的损失函数列表可以在文档中找到。

就像你不会期望狗在第一次尝试时就学会一个把戏一样，你的神经网络需要经历多次尝试中的工作和失败，才能找到正确的答案。

训练过程是一个**迭代**过程。需要多个训练周期才能变得更好。数据越多、数据越复杂，你需要的训练周期就越多。模型越复杂，你需要的训练周期就越多。你希望模型越精确，你需要的训练周期就越多（但有一个限度——过多的训练周期实际上会导致过拟合，我们稍后会提到）。

为什么要迭代？为什么不直接来一个大跨越，看看结果会怎样？

神经网络通过一个叫做**梯度下降**的过程来学习。

![](img/f1a03425b65840a4fcde2113e84f5d40_41_0.png)

梯度下降在损失拓扑结构上的可视化

在这张图中，高度代表损失。网络的目标是找到最低点，即代表最低损失量（反过来也就是最高准确率）的点。

网络一开始并不了解这个拓扑结构。这就是训练的意义所在。训练过程在某种程度上是对这个可能性空间的探索。

一开始，我们只知道起始点（随机选择的）以及斜率的方向。我们通过迈出小步来了解地图。这就像在漆黑的房间里凭感觉摸索；你知道你去过哪里，周围大致有什么，但房间的大部分对你来说仍然是不可见的。

你迈出的步幅大小被称为**学习率**。一旦你确定了方向，学习率就决定了你的网络在该方向上会迈出多大的步伐。

让我们看看将不同的学习率应用于下一章的网络所产生的结果：

| 学习率 | 5个周期后的损失 |
|---|---|
| 0.001 | 25.33 |
| 0.01 | 11.64 |
| 0.1 | 0.38 |
| 1 | 355915424 |

学习率较小时，网络学得较慢。这是合理的。如果你强制网络迈很多小步，它的提升就不会很快。然而，学习率为1的大步则几乎荒谬地不准确；这表明网络已经*超调*，无法有效地自我改进。看看我们假设的损失地图：

![](img/f1a03425b65840a4fcde2113e84f5d40_42_0.png)

梯度下降

如果你在左侧某个位置向右看，一个小步会让你沿着下坡方向走向底部。但如果你朝那个方向迈出一大步，你就会到达另一边，可能比之前更糟。方程式告诉你移动的方向，但不告诉你移动多远。

> 神经网络的学习率被称为一个**超参数**，一个你可以在训练过程中调整的值，以在你的网络中实现更好的性能。

对于任何问题，学习率往往存在一个最佳点，主要通过实验来发现。尝试不同的学习率，看看它们如何影响你的准确率。

一个好的经验法则是从简单的数据集和简单的模型开始，尝试解决你的问题最简单的版本。一旦你有了一个有效的方案，你就可以使你的模型更复杂，采用更复杂的架构和更大量的数据。随着你的网络不断扩展，你也有机会调整各种超参数并观察它们对模型的影响。

我们将在下一章中采用这种迭代方法。我们将从最简单的模型开始讲解基础知识，然后逐步迭代解决越来越难的问题。让我们开始吧。

## 6. 从零开始训练

```
> https://dljsbook.com/i/line
```

> "机器学习正处于原始汤阶段。这类似于80年代初或70年代末的数据库。你真的必须是世界级专家才能让这些东西工作。"
>
> —— [Gil Arditi，Lyft机器学习平台产品负责人](https://venturebeat.com/2017/10/24/lyfts-biggest-ai-challenge-is-getting-engineers-up-to-speed/)

在本章中，我们将使用`Tensorflow.js`从零开始构建一个神经网络。在此过程中，我们将学习如何从零开始构建一个简单的神经网络，并遇到一些与有效训练相关的新主题。

我们将使用由一条简单直线组成的数据集，并构建一个能够预测该直线上给定X对应的Y点的网络。你可以通过以下代码与该数据集交互：

```javascript
// 代码示例
```

![](img/f1a03425b65840a4fcde2113e84f5d40_46_0.png)

*顺序模型让我想到美味、美味的煎饼*

顺序模型包含若干层，所有层都堆叠在一起，一层中的神经元与下一层中的神经元相连。

![](img/f1a03425b65840a4fcde2113e84f5d40_46_1.png)

*顺序网络中的两层*

让我们构建我们的网络。我们可以用以下方式创建一个顺序模型：

```javascript
const model = tf.sequential()
```

接下来，我们将添加一个**稠密**层。稠密层意味着层中的每个神经元都与前一层中的每个神经元相连。要添加一个稠密层，我们可以写：

```javascript
model.add(tf.layers.dense({units: 1, inputShape: [1]}))
```

这段代码指定该层的输入形状为1（之所以是1，是因为我们传入的是一个数字，即"x"坐标），并且该层有一个神经元，或称"unit"（unit是神经元的另一个名称）。

> 我们将向网络输入一个二维张量，但在指定`inputShape`时省略了第一维的大小，因为第一维的大小是任意的。

我们的网络现在看起来像这样：

![](img/f1a03425b65840a4fcde2113e84f5d40_47_0.png)

*一个水平展示的神经网络，用于预测直线上的点*

最后，我们可以编译模型：

```javascript
model.compile({
  loss: 'meanSquaredError',
  optimizer: 'sgd',
  metrics: ['acc'],
})
```

`compile`是"打包"网络的命令，它允许我们指定网络改进自身的精确机制。编译模型向框架表明模型已准备好开始训练。（我们将在后面讨论`compile`中的每个选项。）

让我们尝试在不进行任何训练的情况下进行预测。

```javascript
function predict(x) {
  const prediction = model.predict(tf.tensor2d([x], [1, 1]))
  return prediction.dataSync()[0]
}
const x = 5 // 一个 X 值。我们想预测 Y
const y = predict(x)
console.log(y)
// 你的值会与此不同
// > -0.5574913024902344
```

神经网络返回了一个完全错误的预测。这是意料之中的。

当神经网络首次创建时，其权重是随机初始化的。因此，如果你在训练之前尝试进行预测，你的预测实际上将是一个随机数。

> 有一些方法可以控制网络的初始化方式，这反过来会影响网络的训练。请参阅Tensorflow.js中的`kernelInitializer`文档。

让我们训练我们的模型，以便看到一些更准确的预测。用以下代码获取直线数据：

```javascript
const {data, labels} = new Line().get()
```

我们现在可以训练模型了。我们通过调用`model.fit`来实现：

```javascript
model.fit(data, labels, {
  epochs: 10,
  shuffle: true,
})
```

**epoch**代表*对完整数据集进行一次完整的训练循环*。在这种情况下，我们要求我们的网络训练10个循环，因此它将看到相同的数据10次。



`shuffle`意味着数据将在每个训练循环中被打乱，确保网络不会学会基于数据的顺序进行预测。

模型训练完成后，你可以使用与上面相同的代码进行预测：

```
model
  .fit(data, labels, {
    epochs: 10,
    shuffle: true,
  })
  .then(() => {
    const y = predict(model, 5)
    console.log(y)
  })
```

我们应该会看到比之前的预测更接近 10 的结果。

假设已安装`tfvis`，我们可以通过传入一些指标来绘制网络随时间的改进情况。

```
import * as tfvis from '@tensorflow/tfjs-vis'
const {data, labels} = new Line().get()
const model = getModel()
const batchLoss = []
model
  .fit(data, labels, {
    epochs: 10,
    shuffle: true,
    callbacks: {
      onBatchEnd: (batch, h) => {
        batchLoss.push(h)
        // 如果安装了 tfvis
        tfvis.show.history({
          name: 'Loss on Batch End', tab: 'Training'},
          batchLoss,
          ['loss', 'acc'],
        )
        // 如果没有安装 tfvis
        // console.log(batchLoss)
      },
    },
  })
  .then(() => {
    const y = predict(model, 5)
    console.log(y)
  })
```

我们应该会看到随着网络训练，损失平稳下降：

![](img/f1a03425b65840a4fcde2113e84f5d40_50_0.png)

*损失曲线图*

每个训练循环，损失都会下降。网络正在"学习"。以下是每个训练循环的预测表（你的数字会不同，但趋势应该相同）：

| Epoch | Prediction | Loss |
|---|---|---|
| 0 | -4.24 | 33.27 |
| 1 | -3.17 | 27.99 |
| 2 | -2.19 | 23.56 |
| 3 | -1.28 | 19.84 |
| 4 | -0.46 | 16.72 |
| 5 | 0.30 | 14.10 |
| 6 | 1.00 | 11.90 |
| 7 | 1.63 | 10.05 |
| 8 | 2.22 | 8.50 |
| 9 | 2.76 | 7.20 |

每个训练循环，网络都越来越接近正确的预测：10。我们可能会发现训练后，网络的准确度仍然相当差。如果是这种情况，有三种方法可以改进：

1. 增加训练循环次数。
2. 增加数据量。
3. 改变模型的架构。

最好从前两种方法中的一种开始，看看是否能获得额外的提升。在可能的情况下，让计算机更努力地工作，而不是你。

我们可以用以下方式增加数据量和 epoch 数量：

```
// 增加数据量
const {data, labels} = new Line().get(50)
model.fit(data, labels, {
  epochs: 20, // 增加 epoch 数量
  shuffle: true,
})
```

这些应该能产生更好的预测。在我的测试中，我看到：

| Epoch | Prediction | Loss |
|---|---|---|
| 15 | 7.80 | 0.45 |
| 16 | 7.91 | 0.39 |
| 17 | 8.02 | 0.34 |
| 18 | 8.11 | 0.30 |
| 19 | 8.20 | 0.26 |

这些预测比之前更接近真实值，损失也更接近于零。

## 7. 处理非线性数据

```
>_ https://dljsbook.com/i/nonlinear
```

> "信息具有几乎神秘的自由流动和自我复制能力，就像水往低处流或火花向上飞一样。"
>
> —— Neal Stephenson

恭喜你！我们从零开始构建了第一个神经网络，上一节概述的相同原理将在后面用于训练更复杂的网络。

直线神经网络是一个模型所能达到的最简单形式——每层只有一个神经元，只有单个隐藏层，数据集也非常简单。这个数据集实际上*太*简单了；它实际上并不适合神经网络。

尽管深度学习被大肆宣传，但事实是，对于任何有同等有效方法的问题——统计方法、算法、启发式方法——我们最好使用那种方法。神经网络通常需要更多数据，训练时间更长，并且可能产生无法解释的模型。

但神经网络*确实*擅长的一个用例是非线性数据。

非线性数据是指不能"线性分离"的数据。我们无法用一条直线穿过它。

An example of linear vs nonlinear data

非线性数据涵盖的问题范围之大令人惊讶。它包括前面章节中讨论过的丰富数据，如图像、音频、视频和文本。许多信号数据也可能是非线性的。

让我们构建一个能够处理非线性数据的神经网络。我们有几个可用的数据集：

Examples of nonlinear data

我们可以通过导入来加载每个数据集，每个数据集都有相同的 API。数据集包括：

- Moons
- Clusters
- Swirl
- Circles

让我们加载 Moons 数据集并查看它：

```javascript
import {Moons, MOONS_POLARITY} from '@dijsbook/data'
const moons = new Moons()
moons.get().print()
```

如果可用，这将向 tfvis 输出一个图表，或者输出到控制台。让我们构建一个神经网络来处理这些非线性数据集。

我们将从编写一个`getModel`函数开始，它设置一个顺序模型，也就是我们上一章中提到的煎饼式结构：

```javascript
const getModel = () => {
  const model = tf.sequential()
}
```

编写一个特定的函数来构建模型，可以让我们稍后轻松地将超参数指定为参数，从而为我们提供更大的实验灵活性。

我们要构建的网络看起来像这样：

Our Neural Network structure

数据集中的每个点都有一个`x`和`y`坐标，以及一个相关的颜色。我们想要预测颜色，这就是我们的"标签"。`x`和`y`构成了我们的两个输入值，`inputShape`为 2，我们可以将其添加到函数中：

```javascript
model.add(tf.layers.dense({units: 2, inputShape: [2]}))
```

Tensorflow.js 以及其他深度学习框架提供了一种简写方式，可以在一行中指定我们的输入层和第一个隐藏层。在上面的代码中，我们的输入层有两个神经元，第一个隐藏层也有两个神经元。让我们看看目前的样子：

Input layer and hidden layer

我们可以添加第二个隐藏层：

```javascript
model.add(tf.layers.dense({units: 4, activation: 'relu'}))
```

这里的`units`是任意的。我们可以尝试不同的数字。更多的神经元可以在牺牲速度的情况下提高性能，但只会改善到某个程度。

`activation`是我们之前没有见过的，它实际上是神经网络能够如此成功地学习非线性数据模式的关键。让我们简要地讨论一下它们。

### Activation Functions

激活函数是神经网络能够学习识别图像、声音和视频等丰富数据的重要原因。

激活函数本质上是一个数学函数，它将数值输入转换为输出，*非线性地*。大规模组合在一起时，它们使神经网络能够学习数据集的非线性特征。

> 如果我们只允许在神经网络中使用线性激活函数，输出将只是输入的线性变换，这不足以形成通用函数逼近器。这样的网络只能表示为矩阵乘法，你无法从这样的网络中获得非常有趣的行为。- [HelloGoodbye](https://example.com)

激活函数将非线性概念引入网络。虽然激活函数在单个神经元内部工作，但我们在层级别定义它们，以便一层中的所有神经元使用相同类型的激活函数。

以下是一些最常见的激活函数：

#### Common activation functions

> 你可以在 https://dljsbook.com/activation-functions 自己尝试这些不同的激活函数。

**ReLU** - 代表**整流线性单元**（Rectified Linear Unit）- 是我们将使用的最常见的激活函数之一。任何小于 0 的值都会变成 0，而任何大于 0 的值则保持不变。以图形形式表示，它看起来像这样：

ReLU

在代码形式上，该函数将是：

```javascript
function relu(x) {
  return x > 0 ? x : 0
}
```

让我们回到正在构建的网络。我们正在构建第二个隐藏层，看起来像是：

```javascript
model.add(tf.layers.dense({units: 4, activation: 'relu'}))
```

这里的激活函数`relu`将转换任何小于 0 的传入值为 0，任何大于 0 的值将原样通过。

我们的最后一层 - 我们的输出层 - 有一个单元。我们可以将这个单元视为颜色预测：

```javascript
model.add(tf.layers.dense({units: 1, activation: 'sigmoid'}))
```

我们使用 **Sigmoid** 激活，它看起来像这样：

#### Sigmoid

Sigmoid 激活函数强制传入值在 0 和 1 之间。它通常用于神经网络的最后一层。由于我们要预测两种颜色之一，这是一个*二分类*问题。如果值小于 0.5，我们将其称为 0，否则我们将其称为 1。

最后一步是编译模型，和以前一样：

```javascript
const LEARNING_RATE = 0.15
const optimizer = tf.train.adam(LEARNING_RATE)
model.compile({
  optimizer,
  loss: 'binaryCrossentropy',
  metrics: ['accuracy'],
})
return model
```

`metrics`是一个告诉`Tensorflow.js`要测量什么的参数。这里我们希望它测量**准确率**。

我们在上一节讨论了学习率的概念，这是一个超参数。损失函数告诉网络如何测量损失，优化器描述了网络应该如何改进自身。

对于二分类问题，`binaryCrossentropy`是一个合适的损失函数使用。**Adam** 优化器在神经网络中使用很多，通常是一个比较安全的默认优化器选择。

其中一些选择，比如学习率，对你来说可能看起来是任意的；它们对我来说也是。当我刚开始时，我在为这些超参数选择什么值方面 struggled 了很多。即使使用高级网络，选择这些数字也涉及大量的试错。根据我的经验，大量借鉴先前发表的工作是很常见的，无论是论文还是 GitHub 上的代码，再加上大量的试错和对底层数学的初步理解。这将使网络产生一些相当不错的结果。

这是我们构建模型的完整代码：

```javascript
const getModel = () => {
  const model = tf.sequential()
  model.add(tf.layers.dense({units: 2, inputShape: [2]}))
  model.add(tf.layers.dense({units: 4, activation: 'relu'}))
  model.add(tf.layers.dense({units: 1, activation: 'sigmoid'}))
  const LEARNING_RATE = 0.15
  const optimizer = tf.train.adam(LEARNING_RATE)
  model.compile({
    optimizer,
    loss: 'binaryCrossentropy',
    metrics: ['accuracy'],
  })
  return model
}
```

在训练我们的网络之前，让我们定义一些回调函数，让我们可视化网络学习过程。这些使用了`tfvis`，但如果你喜欢，你也可以调用`console.log`。

> 回调函数列表可以在 Tensorflow.js 文档中找到。

```javascript
const batchLoss = []
// graph the loss over time at the end of every batch
function onBatchEnd(batch, h) {
  batchLoss.push(h)
  tfvis.show.history({name: 'Loss on Batch End', tab: 'Training',
    series: ['loss'],
  })
}

// onTrainEnd will be called when training is complete, and will
// some predictions on the freshly trained model
function onTrainEnd() {
  for (let i = 0; i < 5; i++) {
    const rand = Math.random() >= 0.5
    const type = rand ? MOONS_POLARITY.POS : MOONS_POLARITY.NEG
    const {data} = Moons.getForType(type)
    const pred = Math.round(
      model
        .predict(data)
        .as1D()
        .dataSync(),
    )
    console.log(type === pred ? '+' : 'x', type, pred)
  }
}
```

我们准备好训练我们的网络了，我们可以通过调用`model.fit`来实现：

```javascript
const model = getModel()
const {data, labels} = new Moons().get()
model.fit(data, labels, {
  shuffle: true,
  epochs: 1,
  callbacks: {
    onBatchEnd,
    onTrainEnd,
  },
})
```

我最初的准确率约为 80%，这其实不算出色。

![](img/f1a03425b65840a4fcde2113e84f5d40_63_0.png)

非线性模型训练过程中损失和准确率的日志记录

神经网络要求我们在构建软件的方式上进行**范式转变**。达到完美表现往往是不可能的，因此对于任何非平凡的深度学习任务来说，确定我们期望达到怎样的表现是一个重要环节。人类表现通常是一个合理的基准。如果我们知道人类可以对 90% 的给定图像进行分类，那么 90% 就是一个相当不错的目标基线。

在这种情况下，人类理应能够比 80% 更好地对数据进行分类。让我们看看能否做得更好。

记住，要提升表现，我们可以：

1. 增加训练周期数。
2. 增加数据量。
3. 改变模型架构。

让我们从前面两个开始。增大数据量，并增加训练轮次：

```
const model = getModel()
const {data, labels} = Moons.get(500) // 增加数据量
model.fit(data, labels, {
  shuffle: true,
  epochs: 20, // 增加训练时间
  callbacks: {
    onBatchEnd,
    onTrainEnd,
  },
})
```

这应该能将表现提升到约 90%。有所改进，但我们还能做得更好。

![](img/f1a03425b65840a4fcde2113e84f5d40_64_0.png)

如果我们调整网络架构，再添加一个隐藏层会怎样？

```
const getModel = () => {
  const model = tf.sequential()
  model.add(tf.layers.dense({units: 2, inputShape: [2]}))
  model.add(tf.layers.dense({units: 4, activation: 'relu'}))
  model.add(tf.layers.dense({units: 4, activation: 'relu'}))
  model.add(tf.layers.dense({units: 1, activation: 'sigmoid'}))
}
```

使用这个网络，我能够将准确率提升到 90% 以上。

![](img/f1a03425b65840a4fcde2113e84f5d40_65_0.png)

复杂非线性训练

训练网络时，策略通常是这样的：构建简单的模型，观察结果，提出假设并进行调整，然后再试一次。在下一章中，我们将查看电子表格中的一些表格数据，看看能否构建一个网络来处理它们。

## 8. 结构化数据

> https://dljsbook.com/i/structured



# 波士顿房价数据集

波士顿房价数据集（Boston Housing Prices）^boston-housing 是 1970 年代波士顿郊区房屋价格的集合。这些信息由美国人口普查局收集，最初发表在名为 *Hedonic prices and the demand for clean air* 的出版物中。

每一行对应一栋房屋，并包含多个相关变量，例如"人均犯罪率"或"每户平均房间数"，有抱负的数据科学家可以利用这些变量来学习如何构建预测房价的神经网络。

这个数据集经常被用作*回归*问题的经典示例。回归问题是预测一个连续值——房屋价格——这与我们在前一章看到的*二分类*问题相对，后者的目标是预测像颜色这样的离散类别。

我们将使用原始数据集中的部分列：

| ID | crim | zn | indus | chas | nox | rm | age | dis | rad | tax | ptratio | lstat | medv |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0.00632 | 18 | 2.31 | 0 | 0.538 | 6.575 | 65.2 | 4.09 | 1 | 296 | 15.3 | 4.98 | 24 |
| 2 | 0.02731 | 0 | 7.07 | 0 | 0.469 | 6.421 | 78.9 | 4.9671 | 2 | 242 | 17.8 | 9.14 | 21.6 |
| 4 | 0.03237 | 0 | 2.18 | 0 | 0.458 | 6.998 | 45.8 | 6.0622 | 3 | 222 | 18.7 | 2.94 | 33.4 |
| 5 | 0.06905 | 0 | 2.18 | 0 | 0.458 | 7.147 | 54.2 | 6.0622 | 3 | 222 | 18.7 | 5.33 | 36.2 |
| 7 | 0.08829 | 12.5 | 7.87 | 0 | 0.524 | 6.012 | 66.6 | 5.5605 | 5 | 311 | 15.2 | 12.43 | 22.9 |

我们可以通过以下方式加载数据：

```
import {BostonHousing} from '@dljsbook/data'
const house = new BostonHousing()
```

```
house.ready(() => {
  const {data, labels, print} = house.get('train')
  print()
})
```

> 你可以在 https://dljsbook.github.io/datasets/ 阅读更多关于每列含义的信息。

这是我们训练的第一个非合成数据集。虽然这个数据集相对干净，但许多真实世界的数据集相当"脏"。

说一个数据集*脏*是什么意思？

数据科学家所说的数据集脏，是指它存在缺失字段、拼写错误、数据标注错误；我们无法完全信任数据的准确性。在真实世界数据集中，几乎总会存在一定程度的脏数据。

![](img/f1a03425b65840a4fcde2113e84f5d40_67_0.png)

故障图像

当我刚开始时，我很难处理脏数据集。我对代码中的错误和意外行为并不陌生，但有一个强大的工具生态系统——在 IDE、webpack 甚至浏览器中——来帮助缓解代码中出现的零星错误。

数据错误会绕过这些防护措施。它们需要新的方法来消除。

在大型数据集中发现问题尤其困难，因为不可能手动检查数百万行数据。此外，脏数据通常不会以我们被提醒的灾难性错误的形式出现；它只是表现为网络性能的下降，使得我们很难判断是模型架构的错还是数据的错。

因为在现实世界中大量时间都花在处理数据上，我发现应用常见的软件工程最佳实践确实值得预先投入。建立离散的数据管道、保持函数简洁且符合 DRY 原则、对核心功能进行单元测试，这些都对增强我们对数据按预期工作的信心起着至关重要的作用。

![](img/f1a03425b65840a4fcde2113e84f5d40_68_0.png)

我们将建立一个数据管道。虽然波士顿房价数据集相当干净，但在输入网络之前，我们需要对其进行归一化处理。什么是归一化？

**数据归一化**是将所有数值数据推入相同范围的做法。

尺度不同的数据是归一化的良好候选。假设我们在各列之间比较温度测量值。41 华氏度与 5 摄氏度是相同的温度，但网络看到的是 41 对 5。对网络来说，那是一个很大的差异！华氏度尺度上的相对变化将产生比摄氏度侧类似变化更大的相对影响，仅仅因为数字更大。（关于为什么会出现这种情况的理论解释，维基百科页面是一个很好的起点）。通常，网络能够克服尺度差异，但这会在训练过程中增加大量时间。相反，我们可以帮网络一把，提前对数据进行归一化。

我们对数据进行归一化的方法是减去均值并除以标准差。这给了我们一个"无量纲"的值，或者说独立于所用尺度的数值。

在代码中，这看起来像这样：

```
import {BostonHousing} from '@dljsbook/data'
const house = new BostonHousing()
function getData(dataset) {
  return house
    .ready()
    .then(() => {
      return house.get(dataset)
    })
    .then(({data, labels}) => {
      const {mean, variance} = tf.moments(data, [0])
      const standardDeviation = variance.sqrt()
      const normalizedData = data.sub(mean).div(standardDeviation)
      return {
        labels,
        data: normalizedData,
      }
    })
}
getData('train').then(({data, labels}) => {
  data.print()
})
```

`tf.moments` 返回均值和方差——分别是数据的平均值和与均值差的平方的平均值。将方差视为"数字分散程度"的度量。^variance 对方差取平方根得到标准差。将它们结合起来，我们就能得到大部分处于相同数值范围内的数据，消除了尺度之间固有的数值差异。

接下来，我们将组建一个基础网络。这应该看起来与之前类似：

```
const getModel = inputShape => {
  const model = tf.sequential()
  model.add(
    tf.layers.dense({
      units: 5,
      inputShape: inputShape,
      activation: 'relu',
    }),
  )
```

```
model.add(tf.layers.dense({units: 1}))
const optimizer = tf.train.rmsprop(0.001)
model.compile({
  optimizer: optimizer,
  loss: 'meanSquaredError',
})
return model
}
```

`rmsprop` 是一种 [由 Geoff Hinton 提出的自适应学习率算法](https://en.wikipedia.org/wiki/RMSprop)。均方误差（Mean squared error）是一个非常有用的损失函数，适用于像我们这里一样的回归问题。

在进入训练代码之前，我想探讨一下将数据分为不同数据集的重要性。

## 数据集

如果在训练期间将整个数据集都喂给神经网络，我们就失去了准确衡量网络性能的能力。我们的目标不仅仅是让网络在训练数据上表现良好，还希望它在全新的数据（即它从未见过的数据）上也能表现良好。为了准确了解网络的运行情况，我们可以将数据划分为不同的数据集，并保留专门的部分用于训练后的测试。

神经网络主要使用三种数据集：训练数据、测试数据和验证数据。

> 不同的人会对相同的底层概念使用不同的名称。只要掌握了这些概念，无论术语如何你都能理解。

**训练数据集（Training Dataset）** 占据了数据的绝大部分。这是网络进行训练的数据。该数据集是强制性的，到目前为止我们看到的所有内容都被视为训练数据集。

**测试数据集（Test Dataset）** 用于测试模型的最终性能。其中的数据是机器 *从未见过* 的。我们将它保留到最后。与训练数据集一样，测试数据集由示例和标签组成，但网络不在测试数据集上进行训练。它仅使用测试数据集进行推理（Inference），并将其预测结果与测试数据集中的地面真值（ground truth）标签进行对比。

由于这是网络从未遇到过的数据，因此它可以作为衡量模型准确性的有效晴雨表。

虽然我们寻求在训练数据集上迭代地提高性能，但测试数据集才提供了衡量准确性的金标准。如果网络在测试数据集上表现良好，我们就知道我们的网络运行良好。

我们可能还会用到第三个桶，即 **验证数据集（Validation Dataset）**。这与上述测试集类似，它是训练期间保留的一部分数据集，但该数据集用于在训练 *过程中* 衡量网络的准确性。

验证数据既可以是训练开始前分离的一块固定数据，也可以在每个 epoch 开始时随机切分。前者能更准确地反映模型的持续性能，但如果我们数据量不多，这可能会浪费宝贵的数据。

如果数据 *足够* 多，预先设定一个专门的验证部分是一个很好的策略。这会让我们更有信心，因为网络的准确性是针对验证数据进行衡量的。然而，对于较小的数据集，数据是我们最宝贵的资源，而在浏览器中，数据集通常很小。当我们必须在如何部署数据上采取策略时，在每个周期从主训练数据中切分出一小部分可能更有意义。

测试集和验证集都不应与训练数据集有显著差异。通常，这两个数据集都是通过手动策划的，以确保数据被仔细采样且覆盖了各个类别。

每个数据集应该包含多少数据？这取决于具体情况。对于超过 100,000 个数据点的数据集，测试集和验证集各 10,000 个点就足够了。对于较小的数据集，则取决于数据集的大小以及模型的复杂度。一个非常粗略的起点是：训练集占 80%，验证集和测试集各占 10%，但像许多事情一样，实验是关键。

验证集和测试集可以帮助我们诊断并避免数据集的 **过拟合（overfitting）**。过拟合是指模型在训练数据上表现良好，但在验证或测试数据上表现明显较差。作为训练者的目标是构建一个泛化能力强的网络——即利用提供的数据学习模式，然后将其应用于新数据。过拟合表明网络学习了训练数据集中的细节和噪声，而不是能够泛化到新数据集的概念。

> 神经网络也可能对数据集产生 **欠拟合（underfit）**。在这种情况下，网络既无法学习训练数据，也无法学习新数据。

如果网络对数据过拟合，一种常见的策略是收集更多的训练数据，特别是与网络将要预测的数据更匹配的数据。另一种策略是调整网络的架构，我们将在下一节中看到相关的示例。

现在开始训练。

我们将预留一个验证数据集，以便在训练期间衡量网络的性能。我们通过传递 `validationSplit` 以及一个 0 到 1 之间的数字（代表要使用的数据百分比）来实现。

我们的验证数据集将在数据洗牌（shuffled）之前被分离。它将从训练数据集的末尾提取。在这种情况下，我们有大量数据，预留一个专门的区块可以让我们更好地了解网络的准确性。我们将预留 20% 的数据作为验证数据集。

以下是使用验证数据集训练模型的代码：

```
getData('train').then(({data, labels}) => {
    const model = getModel(data.shape[1])
    const trainLogs = []
    model
        .fit(data, labels, {
            batchSize: 40,
            validationSplit: 0.2,
            epochs: 200,
            shuffle: true,
            callbacks: {
                onEpochEnd: async (epoch, logs) => {
                    trainLogs.push(logs)
                    tfvis.show.history({name: 'Epoch End'}, trainLogs, [
                        'loss',
                        'val_loss',
                    ])
                },
            },
        }),
    })
    .then(history => {
        return getData('test').then(testData => {
            const result = model.evaluate(testData.data, testData.labels, {
                batchSize: 40,
            })
            const {loss, val_loss} = trainLogs[trainLogs.length - 1]
            const testLoss = result.dataSync()[0]
            console.log(
                `Final train-set loss: ${loss.toFixed(4)}
                Final validation-set loss: ${val_loss.toFixed(4)}
                Test-set loss: ${testLoss.toFixed(4)}`
            )
        })
    })
}
```

这是我在训练中看到的结果：

处理结构化数据的网络初始性能

网络正在变得更好，但性能还不够理想。如果我们回顾提高性能的策略：

- 1. 增加训练周期的次数。
- 2. 增加数据量。
- 3. 改变模型的架构。

我们可以看到，我们已经训练了相当多的周期，且数据量仅限于我们现有的部分。这就剩下调整网络架构这一项了。

在探索不同网络架构时，一个很好的第一步是通过程序化地尝试不同的单元数（units）和层数（layers）。在这种情况下，将 `getModel` 函数设置为接受层数和单元数的参数，可以让我们快速实验并找到最佳结果。

在我的测试中，以下结构产生了显著更好的性能：

```
const getModel = inputShape => {
  const model = tf.sequential()
  model.add(
    tf.layers.dense({
      units: 50,
      inputShape: inputShape,
      activation: 'relu',
    }),
  )
  model.add(tf.layers.dense({units: 50, activation: 'relu'}))
  model.add(tf.layers.dense({units: 1}))
  const optimizer = tf.train.rmsprop(0.001)
  model.compile({
    optimizer: optimizer,
    loss: 'meanSquaredError',
  })
  return model
}
```

过拟合

然而，验证损失（`val_loss`）——即在验证数据集上测得的损失——随着时间的推移在缓慢增加。与此同时，常规损失（`loss`）——在训练数据集上测得的损失——则随时间略有下降。这是一个明显的迹象，表明网络正在 *过拟合* —— 对训练数据的细节学习得 *过于精准* 了。

我们希望停止这种情况。一个很好的策略是添加 Dropout 层。**Dropout 层（Dropout Layer）** 简单来说就是一层在训练周期中随机停用一定百分比的神经元（但在推理过程中不停用）的层。

# 图像识别

> https://dljsbook.com/i/mnist

每个软件领域都有自己的 Hello World——该领域的经典入门案例。深度学习也不例外。在图像领域，Hello World 是一个名为 MNIST 的数据集。

![](img/f1a03425b65840a4fcde2113e84f5d40_78_0.png)

手写数字的 MNIST 数据集

**MNIST**——**Modified National Institute of Standards and Technology**（美国国家标准与技术研究院）数据库的缩写——是一组黑白手写数字的集合。我们将构建并训练一个能够读取和预测新数字的神经网络。

让我们从加载数据开始——MNIST 数据集的一个副本已包含在 `@dljsbook/data` 包中。使用以下方式加载数据集：

```
import {MNIST} from '@dljsbook/data'
const mnist = new MNIST()
```

该包暴露了几个函数：

- `getImageForLabel(label)` - 获取特定标签的随机数字。
- `get(dataset)` - 获取数据集，可以是 `train`（训练集）或 `test`（测试集）。

让我们看看一个数字长什么样。

```
const image = mnist.getImageForLabel(6)
```

如果我们检查 `image`，会找到一个包含以下内容的对象：

- `data` - 构成图像的像素值
- `label` - 图像的标签（在本例中为 直角引号）
- `print` - 将给定图像打印到控制台或 tfvis



使用以下方式将图像打印到控制台日志：

```
image.print()
```

这应该会产生类似以下的结果：

![](img/f1a03425b65840a4fcde2113e84f5d40_79_0.png)

继续检查几个数字。任何介于 0 到 9 之间的数字都是有效的。

每个`data`对象的大小为 784，表明每张图像为 28x28 像素，而这确实是 MNIST 数据集中数字的标准尺寸。接下来让我们检查我们的标签，另一个张量：

```
label.print() > [6]
```

这个数字代表图像的标签，而且它已经是数字形式，这很方便。

到目前为止，我们已经看到了一个使用波士顿住房数据集处理回归问题的例子，以及一个非线性数据集中的二元分类问题。MNIST 向我们呈现了第三种类型的问题：**多类分类**。

要处理这种分类，即使我们的标签已经是数字形式，我们也需要在使用网络进行训练之前进一步处理它们。为了解原因，让我们了解一种称为**独热编码**（One Hot Encoding）的技术。

### 独热编码

假设我们正在尝试对一系列水果进行分类——覆盆子、蓝莓和草莓。我们为每个类别分配一个数字：

| 标签 | 数值 |
|---|---|
| Raspberry | 0 |
| Blueberry | 1 |
| Blueberry | 1 |
| Raspberry | 0 |
| Strawberry | 2 |

对于我们人类来说，很明显这些数字是任意的。覆盆子是"0"而草莓是"2"这一事实并不意味着它们之间存在任何关系。这并不意味着草莓比覆盆子好两倍，或者蓝莓是介于覆盆子和草莓之间的某种东西。

不幸的是，神经网络无法做出这种区分。通过用升序表示数字，我们无意中*暗示了它们之间的关系*。具有某种固有顺序的值被称为"序数值"。

在上一章中，我们看到了一个序数值的例子：房屋价格。房屋价格之间存在非常明确的关系，即更高的数字意味着更大的价值。

但如果我们是在对水果进行分类，我们分配给它们的数字就没有固有意义。它们是任意的。我们不希望网络在这些类别之间学习到一个任意的序数顺序。

解决这个问题的方法是使用一种称为**独热编码**的技术。我们将序数值拆分为类别，每个类别包含一个二进制数字，匹配则为 1，不匹配则为 0。蓝莓将是：

```
[0, 1, 0]
```

而上面水果图表的完整独热编码如下：

| Raspberry | Blueberry | Strawberry |
| :---: | :---: | :---: |
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 0 | 0 | 1 |

`Tensorflow.js`贴心地提供了内置函数来进行独热编码：

```
function oneHot(labelIndices, classLength) {
  // 确保调用 tf.tidy，以便释放操作使用的内存
  return tf.tidy(() => {
    return tf.oneHot(labelIndices, classLength)
  })
}
oneHot(tf.tensor1d([0, 2, 1, 2, 0]).toInt(), 3)
```

该函数接受一个整数数组或张量（`labelIndices`，对应于字符串标签的数值）并将其转换为独热编码，基于某个类别数量（`classLength`）。

调用`oneHot`时必须指定类别长度。网络需要知道可能存在的类别数量，以生成正确数量的类别。（网络不能假设，仅仅因为某个数字不在当前这组数据中，它就不会在未来数据中出现；因此，我们必须明确指定类别长度。）

我们对 MNIST 标签进行独热编码：

```
const mnist = new MNIST()
mnist.ready(() => {
  const {data, labels} = mnist.get()
  const oneHotLabels = oneHot(labels, 10) // 数据集中有 10 个类别
})
```

在训练过程中，我们需要一次性收集大量图像。我们可以向`.get`函数传递一个数字来实现：

```
const {data, labels} = mnist.get(50)
```

这将返回：

- `data` - 一个表示 50 张图像内容的 TypedArray
- `labels` - 包含 50 个标签的 TypedArray

我们将使用顺序模型，即我们类似煎饼的网络架构：

```
function getModel() {
  const model = tf.sequential()
}
```

到目前为止，我们只看过一种类型的层——**密集**层（dense layer）。要处理图像数据，我们通常会使用另一种类型的层——**卷积**层（convolutional layer）。

### 卷积层

如果你曾经使用过 Photoshop 或边缘检测滤镜，你就已经见过卷积的例子。

![](img/f1a03425b65840a4fcde2113e84f5d40_83_0.png)

卷积滤波器示例

假设我们有一个 3x3 的数值矩阵：

| 0 | 1 | 0 |
|---|---|---|
| 0 | 1 | 0 |
| 0 | 1 | 0 |

通过在图像上滑动这个矩阵滤波器，并将每个像素乘以其对应的矩阵值，我们最终会得到类似上面的图像，其中图像的某些"特征"被强调，而另一些则被弱化。

卷积层就是基于这一原理工作的，只不过我们不是指定数值，而是让网络自己找出它们。

卷积层对图像效果更好的一个重要原因是，它们比单独使用密集层能够更有效地考虑空间信息。

在 Tensorflow.js 中使用卷积层时，`kernelSize`指定滤波器的大小，而`filters`表示要在图像上滑动的矩阵数量。

每次卷积实际上输出一个新版本的图像，这些新版本的组合使网络能够学习识别图像的形状和特征。

我们可以向模型中添加一个卷积层：

```
model.add(
  tf.layers.conv2d({
    inputShape: [28, 28, 1],
    activation: 'relu',
    kernelSize: 3,
    filters: 16,
  }),
)
```

该层指定了 28x28x1 的输入形状，对应宽度 28、高度 28 和颜色通道 1（由于 MNIST 包含不透明的灰度图像，我们只有一个颜色通道）。`activation`我们之前见过——ReLU 是个不错的选择。

卷积层通常与"池化"层（pooling layer）配对使用。卷积层可以产生更多的信息，其中很多是冗余的，这会膨胀神经网络的内存需求。池化层是一种降低信息复杂度的方法。

最大池化层——我们将要使用的层类型——只是查看一组像素，并返回给定池化大小的最大数值。因此如果我们有一个像素矩阵：

| 0 | 2 |
|---|---|
| 2 | 6 |

（当我第一次了解到这一点时，我有点震惊。我刚让这些可怜的神经元学习一些概念；现在你让我去不分青红皂白地消灭一些随机比例的神经元？是的，我们确实要这么做。）

让我们看看加入 dropout 后我们的网络架构是什么样的：

```
const getModel = inputShape => {
  const model = tf.sequential()
  model.add(
    tf.layers.dense({
      units: 50,
      inputShape: inputShape,
      activation: 'relu',
    }),
  )
  model.add(tf.layers.dropout({rate: 0.2}))
  model.add(tf.layers.dense({units: 50, activation: 'relu'}))
  model.add(tf.layers.dense({units: 1}))
  const optimizer = tf.train.rmsprop(0.001)
  model.compile({
    optimizer: optimizer,
    loss: 'meanSquaredError',
  })
  return model
}
```

Dropout 迫使网络变得更加健壮。单个神经元不能再依赖其他神经元来补上，因此它变得更加独立。我们为网络添加的容量越多，过拟合的机会就越大。添加 dropout 是缓解这一问题的好策略。

这为我产生了一组差异小得多的日志，权重表明网络不再过拟合到训练集：

### 轮次结束时的损失

![](img/f1a03425b65840a4fcde2113e84f5d40_77_0.png)

过拟合

在你的网络中尝试不同水平的 Dropout 是值得的。在特别大的模型中，看到 50% 的 Dropout 率并不罕见。

输出结果是"6"——最大值。我们可以通过如下方式添加一个最大池化层：

```
model.add(
  tf.layers.maxPooling2d({
    poolSize: 2,
    strides: 2,
  }),
)
```

`poolSize`描述了用于池化的窗口大小，`strides`描述了步长的大小。

这种方法的好处是它可以为网络提供数据的更抽象版本，这有助于防止过拟合并减少整体计算量。

在神经网络中重复层模式是很常见的，我们在这里也会这样做。我们将添加第二个卷积层和另一个池化层。在这一层中，我们将滤波器的数量加倍。

```
model.add(
  tf.layers.conv2d({
    activation: 'relu',
    kernelSize: 3,
    filters: 32,
  }),
)
model.add(
  tf.layers.maxPooling2d({
    poolSize: 2,
    strides: 2,
  }),
)
```

接下来，我们将数据展平为向量，或秩为1的张量（或简单的数组）：

```
model.add(tf.layers.flatten())
```

然后将其输入到全连接层：

```
// 可以随意尝试不同的单元数
model.add(tf.layers.dense({units: 50, activation: 'relu'}))
```

最后以一个简单的全连接层结束，这是我们之前见过的。我们的全连接层是输出层，负责进行最终预测的部分：

```
model.add(
  tf.layers.dense({
    units: 10,
    activation: 'softmax',
  }),
)
```

我们的输出层有10个神经元，每个神经元代表一个整数，或称为类别。对于每个神经元，我们会得到一个给定图像属于该特定类别的概率。

Softmax通常只用于此类多分类问题的最后一层——当一段数据可能属于两个以上的类别之一时。

对于我们的训练参数，我们将使用0.15的学习率，并使用`rmsprop`作为优化算法。对于损失函数，我们将使用`categoricalCrossentropy`，因为它通常用于像这类需要概率分布的分类任务——一组概率之和为1。

```
const LEARNING_RATE = 0.15
const optimizer = tf.train.rmsprop(LEARNING_RATE)
```

编译我们的模型，然后就可以开始训练了！

```
model.compile({
  optimizer,
  loss: 'categoricalCrossentropy',
  metrics: ['accuracy'],
})
return model
```

在训练之前，让我们讨论一个新参数——**batch size（批量大小）**。

批量大小允许我们通过将训练数据分成多个块（块大小由`batchSize`指定）来更有迭代性地进行训练。使用批量大小的好处是我们的网络将使用更少的内存（因为在训练周期中通过的训练示例更少），并且网络有更多训练机会，因为它能获得更多反馈。一个潜在的缺点是，如果批量大小太小，网络有时会难以确定应向哪个方向改进。与生活中的许多事情一样，实验是我们的朋友。

在开始训练之前还有最后一件事需要做——我们需要将传入的像素整数转换为浮点数，以使训练对我们的网络来说更快、更容易。

我们在第四章写了一个实现此功能的函数。我们可以在这里复用：

```
const parsedData = data
  .toFloat()
  .div(tf.scalar(127))
  .sub(tf.scalar(1))
```

我们可以组合回调函数来显示我们网络的学习进度：

```
const callbacks = {
  onBatchEnd: (batch, h) => {
    batchLogs.push(h)
    tfvis.show.history(
      {name: 'Loss on Batch End', tab: 'Training'},
      batchLogs,
      ['loss', 'acc'],
    )
  },
  onEpochEnd: (epoch, logs) => {
    trainLogs.push(logs)
    tfvis.show.history(
      {name: 'Loss on Epoch End', tab: 'Epoch End'},
      trainLogs,
      ['loss', 'val_loss', 'acc'],
    )
  },
}
```

最后，我们可以设置我们的训练代码，指定一个`batchSize`。

```
const mnist = new MNIST()
mnist.ready(() => {
  const model = getModel()
  const BATCH_SIZE = 320
  const batchLogs = []
  const trainLogs = []
  const {data, labels} = mnist.get('train')
  const parsedData = data
    .toFloat()
    .div(tf.scalar(127))
    .sub(tf.scalar(1))
  return model.fit(parsedData, oneHot(labels, 10), {
    batchSize: BATCH_SIZE,
    epochs: 5,
    validationSplit: 0.2,
    shuffle: true,
    callbacks: callbacks,
  })
})
```

一旦我们有了训练好的模型，就可以用数据集中的图像进行测试：

```
const {data} = mnist.getImageForLabel(2)
const parsedData = data
  .toFloat()
  .div(tf.scalar(127))
  .sub(tf.scalar(1))
const prediction = model.predict(parsedData)
prediction.print()
```

我们还可以使用`@dljsbook/ui`包提供的`MNISTPainter`组件，对在浏览器中手绘的全新图像进行预测：

```
import {MNISTPainter} from '@dljsbook/ui'
const mnistPainter = new MNISTPainter(document.body, {
  model,
})
```

你可能会发现你手绘的图像表现比数据集中给定的图像差。这是可以预料的。网络训练的图像是许多人手绘的，而你的图像是通过电脑鼠标绘制的，而且是你独有的。

如果我们希望模型有良好的准确率，就必须用我们预期在推理时收到的图像来训练它。因此，获得更好准确率的一个选择是用你自己的特定手绘来补充你的训练数据。

另一个选择是迁移学习。让我们来看一个迁移学习的例子，以及我们如何针对独特和特定的用例调整神经网络。

## 10. 使用ImageNet进行迁移学习

```
https://dljsbook.com/i/image-classification
```

> 勒博斯基定理：任何超级智能AI都不会费心去做比黑入其奖励函数更难的任务
>
> ——约沙·巴赫

我们将构建一个专门在浏览器中区分两个或多个类别图像的神经网络。在这个过程中，我们将学习迁移学习，并了解如何将迁移学习的原理应用于图像分类。

到目前为止，我们已经看到了许多不同的数据示例，从简单的数字数据到丰富的图像数据。然而，在所有情况下，数据都是预先收集好的。

在本章中，我们将从零开始构建一个数据集。让我们看看如何最好地做到这一点。

你可以在https://dljsbook.com/image-classifier查看最终产品的实时演示。

### 理想数据集

什么定义了一个好的数据集？

首先，我们几乎总是想要更多的数据。但如果我们正在处理一个已经被充分理解或解决的问题，我们可以用较少的数据应付过去。如果问题是新奇的，我们就需要更多数据。如果我们正在处理某种奇特的数据形式，我们可能需要多得多的数据。

无论数据集的大小如何，它都应该是**具有代表性的**、**均衡的**，并且应该是**已打乱顺序的**。

#### 具有代表性

重要的是，我们用于训练网络的数据应该*尽可能*与网络将要预测的数据相似。也就是说，它应该是最终用于预测的数据集的**代表性**数据。如果训练数据集看起来像这样：

![](img/f1a03425b65840a4fcde2113e84f5d40_92_0.png)

但用于预测的数据却有很大不同：

![](img/f1a03425b65840a4fcde2113e84f5d40_92_1.png)

网络将难以成功预测。

斯坦福大学的一个团队在研究神经网络能否达到皮肤科医生级别的皮肤癌分类水平时遇到了这个问题。



> 如果图像中有尺子，算法更有可能将其判断为癌症。为什么？因为在我们的数据集中，平均而言，有尺子的图像更可能是恶性的。——[罗伯托·A·诺沃亚，医学博士](https://example.com)

研究人员并非创造出了一个皮肤癌检测器，而是无意中创造了一个尺子检测器，因为在他们数据集的照片中，大多数癌性痣都出现在尺子旁边。

我经常会遇到用户提供的图像数据集出现非代表性数据集的问题。一个团队会用光线良好、高质量的摄影照片来训练他们的图像识别网络，但在生产环境中，用户会上传颗粒感强、分辨率低的照片。人类可能能够识别出照片之间的相似之处，但对神经网络来说，它们可能完全是不同的东西。

神经网络不带任何常识。它唯一能学习的就是我们通过数据提供的东西。提供尽可能具有代表性的数据集，能为它成功训练提供工具。

## 已打乱顺序的

每次训练模型时，我们都必须确保数据是**已打乱顺序的**，或者说每次训练周期都随机排序。

研究人员对他们构建的一个识别有毒蘑菇的神经网络感到惊讶。该网络似乎几乎没有学到什么，但却展现出令人印象深刻的准确率。结果发现它是在未打乱顺序的数据中学习了意想不到的模式：

> 这些网络似乎在没有接收到必要刺激的情况下就学会了关联，就像一个盲人可以通过颜色识别有毒蘑菇一样。更仔细的分析揭示了他们奇怪表现的秘密：与其说真的学会了识别哪些物体是有毒的，不如说这些网络发现了利用呈现对象顺序中的模式的方法。问题在于食物和有毒物品总是以交替的方式呈现：食物，然后毒药，然后食物，然后毒药，重复不断。巧妙地，进化发现了

> 学习简单地反转他们最近获得的奖励，这样他们就可以无休止且正确地交替进行，而无需考虑呈现的是哪种食物。——《数字进化的惊人创造力：来自进化计算和人工生命研究社区的轶事集》

如果我们总是按照相同的顺序训练狗坐下、趴下、待命和装死，狗将开始预测动作的模式，而不是学习将每个命令与特定的动作相关联。我们不希望我们的网络学习数据的顺序，我们希望它学习的是内容。

![](img/f1a03425b65840a4fcde2113e84f5d40_94_0.png)

打乱数据会破坏学习这些关联的能力，并加强我们真正希望网络学习的连接。

如果你手动打乱数据，请确保将标签和特征一起打乱，以便它们保持对应。如果没这样做，可能会导致你抓狂好几个小时。

## 均衡性 (Well-Balanced)

一个均衡的 (well-balanced) 数据集意味着数据集中的所有类别数量大致相等。

如果某个类别在数据中过多地出现，我们就得到了一个**不均衡数据集 (unbalanced dataset)**。

![](img/f1a03425b65840a4fcde2113e84f5d40_94_1.png)

不均衡的数据集很容易误导网络。例如，假设 90% 的数据属于第一类，10% 属于第二类。网络可能根本不会学习数据的具体特征，而是发现一个更好的策略是总是预测第一类。毕竟，这样做只需极少的努力就能获得 90% 的成功率。

在现实世界中，我们并不总是能奢侈地收集到一个完全均衡的数据集。如果某个类别的固有数据量比其他类别多，我们该怎么办？

有几种策略：

1. 我们可以对较小类别进行过采样 (oversample) —— 本质上就是直接复制粘贴较小类别的数据。
2. 假设总体数据量足够，我们可以减少过代表类别的数量。
3. 我们可以使用数据增强技术来创建新数据，从而平衡数据集。

数据增强让我们能够扩展现有数据的数量，并使网络更加多样化和鲁棒。

## 数据增强 (Data Augmentation)

数据增强是指对数据进行转换，从而提供同一数据的替代版本，同时仍保持在神经网络所期望的参数范围内。例如，如果我们正在训练一个识别动物的网络，我们可以拿一张马的照片：

![](img/f1a03425b65840a4fcde2113e84f5d40_95_0.png)

然后尝试各种旋转、缩放和水平翻转：

![](img/f1a03425b65840a4fcde2113e84f5d40_96_0.png)

*一张增强后的马*

然而，以我们认为不可能是有效图像的方式来增强数据是没有帮助的。例如，垂直的马可能不会出现在我们的数据集中：

![](img/f1a03425b65840a4fcde2113e84f5d40_96_1.png)

*一只垂直的马*

只有在生产环境中预期会出现的方式下增强数据才有意义。记住：我们希望数据集具有代表性。

我发现数据增强是一个非常能体现创造力的领域。在我正在进行的一个项目中，我试图识别电视节目中的笑声。将笑声轨道与随机的 YouTube 音频剪辑混合是一种产生大量合成数据的廉价方法；通过压缩、添加噪声、改变音高和长度，可以进一步增加数据集的大小并提高模型的准确率。

请务必确保增强后的数据不会进入验证集或测试集。引入数据增强会增加训练代码的编写复杂度，因此最好在拥有一个简单的可用模型后再进行。

•••

让我们开始为图像分类构建一个数据集。

`@dljsbook/ui` 包提供了两种通过浏览器收集图像数据的选项：

```javascript
import {ImageClassifier} from '@dljsbook/ui'
// 传递一个目标元素，让 ImageClassifier 在其中渲染
const imageClassifier = new ImageClassifier(document.body)
```

这将为我们渲染一个用于在浏览器中收集图像数据的界面：

![](img/f1a03425b65840a4fcde2113e84f5d40_97_0.png)

**图像分类器 UI**

你可以选择使用网络摄像头，或者将磁盘上的文件拖放进来。

或者，如果你只是想快速生成大量图像数据，可以使用颜色数据集：

```javascript
import {Colors} from '@dljsbook/data'
const colors = new Colors()
const data = colors.get(50, {random: 20})
```

这将生成随机颜色的正方形用于训练。[你可以在仓库本身阅读更多关于此数据集的信息。](https://github.com)

无论你选择哪种方法，请牢记构建优质数据集的原则。类别应该是**均衡的 (well balanced)** —— 努力使每个类别的图像数量相同或接近。确保图像能够**代表**网络将要预测的图像。并且确保数据是**打乱的 (shuffled)**（这可以在训练时完成）。

如果我们想在浏览器中从零开始训练一个神经网络，可能需要数天甚至更长时间，并且会导致电脑卡死；然而，通过利用一种称为迁移学习 (Transfer Learning) 的技术，我们可以在极短的时间内用极少的数据训练出一个非常出色的分类器。让我们来了解什么是迁移学习以及如何使用它。

## 迁移学习 (Transfer Learning)

**迁移学习 (Transfer Learning)** 是让能够在浏览器中以极短时间训练出极高精度模型的“秘密武器”。模型最初是在大规模数据集上训练的，并保存为预训练模型。这些预训练模型的最终层可以针对我们的特定用例进行微调。我们可以将这些大模型在海量语料库中学习到的泛化知识“迁移”过来，并将其调整到特定的用例中。

我们已经看过预训练网络运行的例子；第 2 章中的 MobileNet 就是一个预训练网络的例子。

在计算机视觉中，迁移学习效果尤为出色，因为图像的许多特征是可泛化的。Rob Fergus 和 Matthew Zeiler [在他们的论文中证明了](https://example.com)模型在早期阶段学习到的特征：

![](img/f1a03425b65840a4fcde2113e84f5d40_98_0.png)

### 低级特征

我们可以看出，模型开始识别通用的特征，包括适用于任何图像集的线条、圆形和形状。再经过几层之后，它能够识别更复杂的形状，比如狗的脸：

![](img/f1a03425b65840a4fcde2113e84f5d40_99_0.png)

### 高级特征

由于绝大多数图像在底层都共享线条和圆形等通用特征，许多图像在中层共享像“眼睛”或“鼻子”这样的高级特征，因此我们可以 *复用* 已经完成的现有训练，仅在我们的特定数据集上微调最后几层。这将产生一个既能利用预训练模型精度，又需要较少数据且训练更快的网络。

假设我们找到了完美的模型 —— 它在广泛的数据集上构建，且与我们的用例完美匹配。我们如何知道如何使用它？让我们以 MobileNet 为例，看看如何检查它。

最简单的方法是通过调用 `model.summary()` 来检查模型：

```javascript
import * as tf from '@tensorflow/tfjs'
import {MobileNet} from '@dljsbook/models'
tf.loadModel(MobileNet.url).then(mobilenet => {
  mobilenet.summary()
})
```

这将打印出关于模型层的信息。如果我们查看第一层，会看到：

| 层 (类型) | 输出形状 | 参数量 # |
| :--- | :--- | :--- |
| input_1 (InputLayer) | [null, 224, 224, 3] | 0 |

这告诉我们，这个 MobileNet 的第一层期望接收一个秩为 4 且维度为 `[any, 224, 224, 3]` 的张量 (Tensor)。

在利用迁移学习时，我们可以选择：要么使用预训练模型作为基础并在此基础上附加我们自己的层来构建模型，要么将预训练模型与新模型保持为独立实体。

后者的好处是，一旦数据加载完成，我们就可以立即将图像通过预训练模型运行；我们在获得图像后可以立即对其进行“预处理”以供进一步处理。这有助于简化我们的数据处理流水线。另一方面，它会增加代码的复杂度，并降低模型的便携性和打包难度。在本章中，我们将保持两个网络独立。

我们首先加载 MobileNet，并返回切片到特定层的网络。我们将查看最接近但**不包括**最终预测的那一层。

让我们再次检查摘要，这次看看最后几层：

| 层 (类型) | 输出形状 | 参数量 # |
| :--- | :--- | :--- |
| conv_dw_13_bn (BatchNormalization) | [null, 7, 7, 256] | 1024 |
| conv_dw_13_relu (Activation) | [null, 7, 7, 256] | 0 |
| conv_pw_13 (Conv2D) | [null,7,7,256] | 65536 |
| conv_pw_13_bn (BatchNormalization) | [null,7,7,256] | 1024 |
| conv_pw_13_relu (Activation) | [null,7,7,256] | 0 |
| global_average_pooling2d_1 | [null,256] | 0 |
| reshape_1 (Reshape) | [null,1,1,256] | 0 |
| dropout (Dropout) | [null,1,1,256] | 0 |
| conv_preds (Conv2D) | [null,1,1,1000] | 257000 |
| act_softmax (Activation) | [null,1,1,1000] | 0 |
| reshape_2 (Reshape) | [null,1000] | 0 |

我们正在寻找一个靠近末尾、在 `softmax` 之前的激活层（Activation layer）。如果你还记得，Softmax 会将结果简化为针对给定类别数量的一组预测。我们将指定自己的类别，因此我们需要紧跟在其之前的那一层。在这种情况下，最近的激活层是 `conv_pw_13_relu`。

我们可以通过以下代码获取一个包含直到最后一个激活层所有内容的预训练模型：

```javascript
function getPretrainedModel() {
  return tf.loadModel(MobileNet.url).then(mobilenet => {
    const layer = mobilenet.getLayer('conv_pw_13_relu')
    return tf.model({
      inputs: mobilenet.inputs,
      outputs: layer.output,
    })
  })
}
```

在第 4 章中，我们编写了一些代码来处理 MobileNet 的输入图像并对标签进行 one-hot 编码。将该代码复制到这里，或者如果你手头没有，可以通过以下方式获取一个版本：

```javascript
import {processImage, oneHot} from '@dljsbook/data'
```

我们将获取一张输入图像，将其准备好以供 MobileNet 使用，将其发送通过 MobileNet（这也被称为对图像进行 *激活*），并将这个新的、“已激活”的张量（Tensor）作为我们网络的输入。

```javascript
function activateImages(images) {
  return images.reduce((promise, image) => {
    return promise.then(tensor =>
      processImage(image, [224, 224]).then(activatedImage => {
        if (tensor === undefined) {
          return activatedImage
        }
        const concatenatedTensor = tensor.concat(activatedImage)
        tensor.dispose()
        activatedImage.dispose()
        return concatenatedTensor
      }),
    )
  }, Promise.resolve())
}
```

这段代码迭代每张图像并对其进行激活（返回一个 promise）。然后它将这些张量拼接成一个单一的 Rank 4 张量，并清理内存，所有这些都在一个函数中完成。这是一个很好的例子，说明如果忘记清除已弃置的张量，会导致你的浏览器运行极其缓慢。

以下是将图像转换为张量的代码：

```javascript
function imagesToTensors(images) {
  const categories = Object.keys(images)
  return categories
    .reduce((promise, category, categoryIndex) => {
      return promise.then(tensor => {
        return activateImages(images[category]).then(activatedImages => {
          const oneHotLabels = oneHot(
            Array(activatedImages.shape[0]).fill(categoryIndex),
            categories.length,
          )
          if (tensor === undefined) {
            return {
              data: activatedImages,
              labels: oneHotLabels,
            }
          }
          const concatenatedTensor = {
            data: tensor.data.concat(activatedImages),
            labels: tensor.labels.concat(oneHotLabels),
          }
          tensor.data.dispose()
          tensor.labels.dispose()
          activatedImages.dispose()
          oneHotLabels.dispose()
          return concatenatedTensor
        })
      })
    }, Promise.resolve())
    .then(({data, labels}) => {
      data.print()
      labels.print()
    })
}
```

这与之前的函数非常相似，但更长。我们接收输入，对其进行迭代，激活图像并生成标签，将所有内容拼接进 `data` 和 `labels` 张量中，并清理内存。正如我们在其他训练示例中看到的那样，我们需要将标签和数据作为单独的张量传递给我们的神经网络。

这也是一个 *未打乱*（unshuffled）数据集的极佳示例；请注意类别是按顺序拼接的。我们将使用 `shuffle` 选项调用 `model.fit`，所以这不会成为问题，但稍后当我们想要将数据分为训练集和测试集时，我们 *必须* 自己对数据进行打乱。

`ImageClassifier` 提供了一个名为 `onImages` 的函数，它会返回我们上传或通过摄像头采集的所有图像。让我们传递一个回调函数，将我们的图像和标签处理成张量：



让我们构建这个消费已激活数据的神经网络。请注意，我们网络的*输入*形状与预训练模型的*输出*形状相匹配（我们可以直接引用预训练模型的形状）。我们可以通过`outputShape`获取输出形状：

```javascript
tf.loadModel(MobileNet.url).then(mobilenet => {
  const layer = mobilenet.getLayer('conv_pw_13_relu')
  console.log(layer.outputShape)
})
```

`outputShape`应该是`[null, 7, 7, 256]`，表明该层接受一个 Rank 4 张量。第一个位置是`null`，表示它可以是任何长度，而当我们下面构建网络时，我们只需要最后三个位置。我们可以通过以下方式获取：

```javascript
layer.outputShape.slice(1)
```

虽然第一层与 MobileNet 的输出形状匹配，但我们最后的`softmax`层对应于我们将要预测的标签数量。以下是一个可用模型的完整代码：

```javascript
function getModel(mobileNet, numberOfClasses) {
  const layer = mobileNet.getLayer('conv_pw_13_relu')
  const model = tf.sequential({
    layers: [
      tf.layers.flatten({
        inputShape: layer.outputShape.slice(1),
      }),
      tf.layers.dense({
        units: 100, // 尝试调整这个数字
        activation: 'relu',
      }),
      tf.layers.dense({
        // 设置为你预测的类别数量
        units: numberOfClasses,
        activation: 'softmax',
      }),
    ],
  })
  model.compile({
    optimizer: tf.train.adam(0.0001),
    loss: 'categoricalCrossentropy',
    metrics: ['accuracy'],
  })
  return model
}
```

大部分内容看起来应该很熟悉。我们正在使用一个新的优化器：Adam 优化器。你可以阅读[原论文](https://arxiv.org/abs/1412.6980)了解更多信息。它速度快，且在广泛的数据集上通常是一个相当有效的选择。

接下来，我们训练模型。我们要确保打乱数据集，并在将数据传递给`model.fit`之前将其通过预训练模型运行：

```javascript
// 如果使用 @dljsbook/ui ImageClassifier 组件，
// 这个值应该是 2，但如果你使用自己的图像，
// 请将其设置为你拥有的类别数量
const NUMBER_OF_CLASSES = 2
imageClassifier.onImages(images => {
    getPretrainedModel().then(pretrainedModel => {
        // code
        const model = getModel(pretrainedModel, NUMBER_OF_CLASSES)
        const batchLogs = []
        const predictedData = pretrainedModel.predict(data)
        model.fit(predictedData, labels, {
            shuffle: true,
            epochs: 15,
            callbacks: {
                onBatchEnd: (batch, h) => {
                    batchLogs.push(h)
                    tfvis.show.history(
                        {name: 'Loss on Batch End', tab: 'Training'},
                        batchLogs,
                        ['loss', 'acc'],
                    )
                },
            },
        }),
    })
})
```

即使每个类别只有几张图像，我们也应该能看到非常高的准确率：

![](img/f1a03425b65840a4fcde2113e84f5d40_107_0.png)

![](img/f1a03425b65840a4fcde2113e84f5d40_107_1.png)

训练后的损失（Loss after training）

这证明了 MobileNet 的强大之处，以及迁移学习（Transfer Learning）的使用效率之高。

### 评估和使用训练好的模型

Tensorflow 和其他框架提供了便捷的方法来评估模型的性能。我们可以使用`model.evaluate`来衡量这里的性能。

在执行此操作之前，我们需要将数据分为训练集（Training Set）和测试集（Test Set）。

起码，你每类需要 1 张图像。越多越好，但最终取决于你拥有多少数据。

我们可以定义一个百分比，然后使用`.slice`来获取相应的比例，如下所示：

```javascript
const predictedData = pretrainedModel.predict(data)
const PERCENTAGE = 0.9
const n = Math.floor(predictedData.shape[0] * PERCENTAGE)
model.fit(predictedData.slice(0, n), labels.slice(0, n), {
  // code
})
```

然而，细心的读者可能会发现一个 Bug：数据还没有被打乱。如果我们直接这样切分，第一类数据会完全缺失于测试集中，而第二类数据会被分割到训练集和测试集中。这不是我们想要的结果。

一种方案是先打乱数据，*然后*再进行切分。不过，如果我们处理的图像数量很少——就像当前这种情况——更好的做法是在构建数据集时就进行划分：

```javascript
return categories.reduce((promise, category, categoryIndex) => {
  return promise.then(tensor => {
    return activateImages(images[category].slice(0, n)).then(
      activatedImages => {},
    )
  })
})
```

这样，每个类别在我们的各个数据集中都会有相同的数量。

将数据划分为训练集和测试集之后，我们可以通过以下方式评估模型：

```javascript
const {data: testSetData, labels: testSetLabels} = testSet
const [loss, acc] = model.evaluate(testSetData, testSetLabels)
console.log('loss', loss.dataSync()[0])
console.log('acc', acc.dataSync()[0])
```

这将返回模型在测试集上的损失值，并且如果我们编译模型时指定了其他评估指标，它们也会一并返回。

最后一步是保存模型，以便日后复用。幸运的是，这部分非常简单！

我们可以通过[一条简单的命令](link)下载模型：

```javascript
model.save('downloads://my-model')
```

这会下载一个`json`文件和一个`weights.bin`文件，这两个文件就代表了我们模型的全部内容。然后我们可以像之前加载预训练模型一样加载这些文件：

```javascript
tf.loadModel('/your/model').then(trainedModel => {})
```

模型加载完成后，我们就可以对任何新图像进行推理。（它们需要像之前一样通过数据管线处理，并由 MobileNet 进行激活。）这使得将神经网络快速嵌入到实际生产应用中成为可能，为用户带来惊喜体验。

## 结语

这个领域的发展速度令人难以置信，我们正处在基于这项技术构建下一代软件的起步阶段。你现在已经是能够帮助构建这个未来、并帮助传授他人的少数人之一了。

还有很多我想写进这本书的内容，但未能如愿。（事实证明，写一本书的工作量是巨大的——谁能想到呢？）

我渴望持续为这本书增添新章节，也十分希望能听到你的声音。你接下来想读什么内容？也许是更深入地了解特定类型的数据，比如音频和文本？或者深入探讨现有的网络架构，如 RNN、变分自编码器和 GAN？又或者是看看神经网络的具体应用场景，以及如何将它们整合到端到端的应用程序中？

这些是我想到的一些方向，但我最终想知道的是*你*感兴趣的内容。所以请不要客气！给我发一封邮件到 kevin@dljsbook.com，告诉我你接下来想读什么。

下次再见。

## 参考资源

### 库

- `tensorflow.js` 是一个开源深度学习库，在本书中被广泛使用。

- `tfjs-vis` 允许你直接在浏览器中可视化你的模型。

- `ml5` 是一个优秀的库，它将浏览器中机器学习开发的许多底层细节抽象化，让你可以专注于应用本身。

- `magenta` 是一个面向艺术家的库，它同样抽象了 AI 的一些底层细节，让用户可以专注于艺术创作。

### 文档

- `TypedArray` 是最近引入的数据结构，用于处理大规模数值计算。

- `MobileNet` 是我们深入研究过的预训练模型。

### 书籍

#### Javascript

我最喜欢的现代 Javascript 学习书籍是[《你不知道的 JavaScript》](https://github.com/getify/You-Dont-Know-JS)。紧随其后的是 Douglas Crockford 的著作 [《JavaScript: 语言精粹》](https://www.oreilly.com/library/view/javascript-the-good/9780596517748/)。

#### AI

要更深入地学习人工智能，我目前最喜欢的课程是 Fast.ai。它使用 Python，但采用非常务实的方法快速构建实际项目。

更偏理论的方法是 Andrew Ng 在 Coursera 上的课程，它被视为黄金标准，深入讲解了深度学习背后的数学和统计学基础。

#### 数学

3blue1brown 在 YouTube 上发布了一系列关于学习数学和神经网络的精彩视频，质量极高。

## 致谢

任何大型项目都离不开他人的支持。

衷心感谢 Ari Zilnik、Jaim Zuber、Jason Swett、Dave Ceddia 和 Leo Dion 帮助我完善思路、审阅文稿，让我成为一名更好的作者。

特别感谢我的父母，以及 Bethany Basile，没有他们的爱与支持，这本书就不可能完成。

## 关于作者

![](img/f1a03425b65840a4fcde2113e84f5d40_114_0.png)

Kevin Scott 是一名拥有十余年数字产品开发经验的设计师和开发者。他曾与 Venmo、GE Healthcare 以及多家初创公司合作。他在卡内基梅隆大学获得了人机交互硕士学位，在布朗大学获得了计算机音乐与多媒体学士学位。他在 https://thekevinscott.com 上撰写关于 AI 和 Javascript 的文章。
