
# 主动学习：策略、工具和真实世界用例

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/active-learning-strategies-tools-use-cases>

在本文中，您将了解到：

- 什么是主动学习
- 为什么我们需要主动学习
- 它是如何工作的
- 有哪些技巧
- 在现实世界中的应用
- 以及哪些框架可以帮助主动学习

我们开始吧！

## 什么是主动学习？

主动学习是[机器学习](https://web.archive.org/web/20221117203617/https://en.wikipedia.org/wiki/Machine_learning)的一种特殊情况，在这种情况下，学习算法可以交互式地询问用户（或一些其他信息源）以用期望的输出来标记新的数据点。在统计学文献中，它有时被称为[最优实验设计](https://web.archive.org/web/20221117203617/https://en.wikipedia.org/wiki/Optimal_experimental_design)。–[来源](https://web.archive.org/web/20221117203617/https://en.wikipedia.org/wiki/Active_learning_(machine_learning)#:~:text=Active%20learning%20is%20a%20special,also%20called%20optimal%20experimental%20design.)

通过选择看似最重要的数据点，在保持监督/标记数据集的数量最小的同时，创建一个像样的机器学习模型是一项重要的技术。

在贴标困难或耗时的情况下，也考虑这种技术。被动学习，或者由人类先知创建大量标记数据的传统方式，在工时方面需要巨大的努力。

在一个成功的主动学习系统中，算法能够通过一些定义的度量来选择最具信息量的数据点，随后将它们传递给人类标记器，并逐步将它们添加到训练集中。下图所示为示意图。

![Active learning](img/fef5ff2df227cc7e59f660643f0a8ed9.png)

*Diagram of active learning system | Source: Author*

## 为什么我们需要主动学习？

### 动机

主动学习的想法是受已知概念的启发，即并非所有数据点对于训练模型都同样重要。看看下面的数据就知道了。这是两个集合的集群，中间有一个决策边界。

![A cluster of two sets](img/4004a8d21a967ec073e23f2caebff0d0.png)

*A cluster of two sets with a decision boundary in between | Source: Author*

现在假设一个场景，有超过数万个数据点，没有任何标签可以学习。手动标记所有这些点会很麻烦，甚至非常昂贵。为了减轻这种痛苦，如果从一批数据中选择一个随机的数据子集，然后标记为模型训练，最有可能的是，我们最终得到的是一个性能低于标准的模型，如下图所示。问题是，这种随机采样产生的决策边界会导致较低的准确性和其他降低的性能指标。

![Sub-par performance](img/6d5f5cd19622d262d89f14070ad762b5.png)

*A model with sub-par performance | Source: Author*

但是，如果我们设法选择决策边界附近的一组数据点，并帮助模型有选择地学习，会怎么样呢？这将是从给定的未标记数据集中选择样本的最佳方案。这就是主动学习概念的起源和演变。

![Scenario of NLP training](img/bccabbe2622cfe015fc25cc0db250017.png)

*Possible scenario of NLP training | Source: Author*

您在上面看到的插图可以很容易地应用于 NLP 培训中的场景，如获取相关的标注数据集以进行词性标注和命名实体识别等，可能是一个挑战。

### 数据标签成本

为大规模训练创建标记数据是非常昂贵和耗时的。Google Cloud Platform/1000 单位数据标签的定价详情如下所示。通常情况下，每个实例应该有 2-3 个数据贴标机，以确保更好的标签质量。第 1 层高达 50K 单位，第 2 层高于该容量。

![The pricing details of Data Labelling](img/c7f1a20edcbe0805559dde5d9cbf7b6f.png)

*The pricing details of Data Labelling by Google Cloud Platform/1000 units | Source*

通过查看上面显示的成本，您可以大致了解如果您要标记 100，000 张图像以用于涉及边界框的专门 ML 模型的训练，典型的标记成本是多少。比方说，每幅图像大约有 5 个边界框和两个贴标机。成本可能是 112，000 美元。但是同样，这个成本可能大也可能小，这取决于您的组织和项目预算的大小。

让我们看看医疗保健领域可能发生的另一种情况。想象一下，我们需要标记 10，000 个医学图像，每个图像平均需要 15 个语义分段对象和 3 个标记器来提高准确性。费用可能是 391，500 美元！

我想现在你有一个想法，数据标签的成本很容易飙升。上面提到的数字是非常真实的场景。如果我们在大型图像数据集上训练大型语言模型或基于视觉的模型，这可能会更高。

无论哪种方式，如果您使用内部资源或外部贴标服务，贴标时间将会很长，这是您希望避免的。通常情况下，数据需要由熟悉该领域的人来标记。

主动学习可以大大绕过这些挑战。因此，在某些领域有很大的推动力，如大型 NLP 系统的培训，自动驾驶等，也就是采用主动学习。以[英伟达](https://web.archive.org/web/20221117203617/https://medium.com/nvidia-ai/scalable-active-learning-for-autonomous-driving-a-practical-implementation-and-a-b-test-4d315ed04b5f)观察的自动驾驶系统中的数据标注场景为例。

一个简单的粗略计算表明，每天行驶 8 小时的 100 辆汽车的车队将需要超过 100 万个贴标机以 30fps 的速度注释所有摄像机的所有帧，以进行对象检测。这完全不切实际。

我想我不需要再强调所涉及的成本——金钱和时间！如果还不服气，就想想可能的碳足迹吧！

### 边缘场景导致的问题

[边缘情况](https://web.archive.org/web/20221117203617/https://medium.com/@livewithai/the-significance-of-edge-cases-and-the-cost-of-imperfection-as-it-pertains-to-ai-adoption-dc1cebeef72c)场景可能是无害的，如下图所示，算法混淆了小狗和纸杯蛋糕。或者，它们可能会像一辆自动驾驶卡车一样危险，导致重大事故，因为它未能检测到夜间穿过道路的深色车辆！这些边缘情况故障看似很少发生，但可能会迅速导致具有高成本影响的重大负面结果。

![Confusion between a puppy and a cupcake](img/75546136c2686a6e488ecbd8f78a797f.png)

*The algorithm is confused between a puppy and a cupcake | [Source](https://web.archive.org/web/20221117203617/https://medium.com/@livewithai/the-significance-of-edge-cases-and-the-cost-of-imperfection-as-it-pertains-to-ai-adoption-dc1cebeef72c)*

处理训练数据中的边缘情况的数据点的数量很少，这最终导致 ML 模型不能在其上训练。

![Bounding box detections](img/ff5c2203b4674849e62a0c5148d36888.png)

*Example bounding box detections for cars and pedestrians for a day & night image | [Source](https://web.archive.org/web/20221117203617/https://blogs.nvidia.com/blog/2019/06/19/drive-labs-distance-to-object-detection/)*

主动学习系统可以被训练来识别边缘案例，以便它们可以被人类有效地标记，并且可以被馈送到具有足够表示甚至更高权重表示的标记数据池！关于自动驾驶系统中主动学习的更详细的内容将在后面的章节中给出。

## 主动学习如何工作：情景

所以…迷因分开！让我们深入探究一下主动学习是如何工作的。

在经典的主动学习周期中，该算法选择最有价值的数据实例（也可能是边缘情况），并要求它们由人来标记。然后将这些新标记的实例添加到训练集中，并重新训练模型。这些数据实例的选择是通过研究人员通常称之为查询的过程进行的。引用文章[中的一句话基于查询的学习](https://web.archive.org/web/20221117203617/https://link.springer.com/referenceworkentry/10.1007/978-0-387-30164-8_688)：

***基于查询的学习是一种主动的学习过程，学习者与教师进行对话，教师应要求提供关于所学概念的有用信息。***

上面引用中提到的老师可能是一个基本的 ML 模型或一个简单的算法，通常事先用一小部分标记数据进行训练。如何形成查询是开发主动学习算法的关键。因此，无论您是在寻找一个模糊案例还是一个边缘案例来学习，它都与您如何设计查询格式密切相关。

在文献中有两种典型的主动学习场景：基于查询合成的和基于采样的。

### 查询合成

它主要基于这样的假设，即靠近分类边界的实例更不明确，标记这些实例将为学习模型提供最多的信息。因此，我们通过创建新的点或者利用基于欧几里德距离的技术选择已经最接近它的点来查询决策边界附近的点。

#### 该算法

1. 第一步是创建一个带有标签数据样本的简单模型。让我们假设一个二元分类的场景，假设 `X[1]X[2]` 是属于两个独立类的两个点。通过使用一种类似于二叉查找树的方法，我们可以通过人类先知查询其中点的标签来找到接近决策边界的实例。这里的中点是指连接点 `X[1]X[2]` 的直线的欧几里德中点。考虑这个例子。

让我们取属于由 `X1 (2，5，4)`，`X2 (6，4，3)` 定义的不同类的两个点。因为它们有三个特征，找到它们的中点是一个简单的欧几里德运算，它给出中点为

`X [中点] = (X [1] + X [2] )/2`

`X [中点] = (4，4.5，3.5)`

因此，如果我们让点 `(X1 + X2)/2` 的标签被查询，那么我们知道我们需要去哪个方向进行进一步的查询，并在非常接近决策边界的实例上着陆。

2. 但是我们如何知道我们是否到达了决策边界呢？为此，我们需要定义相反类别之间概率分数的差异。如果分数差低于这个值，我们就停止查询。

3. 但是在这里，我们冒着只在本地邻居中查询的风险。因此，为了在附近得到更多的点，我们需要尝试更多的技巧，如下所述。但是当然，如果有足够多的点分布在特征空间中，这在某种程度上是可以解决的。

4. 为了在局部邻域之外进行查询，我们可以添加一个相对于相对类的最近对的正交向量，然后找出它的中点。但是如何做到这一点呢？嗯，我们可以再次找出对的中点，然后通过正交添加一条线找到它附近的另一个点。这条线的长度可以是父点之间的欧几里德距离的数量级。该过程简要说明如下。

![Query beyond the local vicinity](img/993873679d01cbc30d57406ad84579cc.png)

*The procedure of query beyond the local vicinity | Source: Author*

5. 下一步是（从当前模型中）获取该点的标签，并在另一个类中获取最近的未标记点，并再次重复该过程。这样，我们可以生成一堆更接近当前模型决策边界的数据实例。然后从人类先知那里获得这些生成点的标签，并用这些附加数据重新训练先前的模型。再次重复整个过程，直到达到我们的模型性能目标。

![Visualization for generating queries](img/32f1cad686ec13627f2a1a6a6c8d2133.png)

*Visualization for generating queries by finding an opposite pair close to the hyperplane | [Source](https://web.archive.org/web/20221117203617/https://www.sciencedirect.com/science/article/abs/pii/S0925231214008145?via%3Dihub)*

上述方法在理论上非常有效。但是，如果我们正在处理一个复杂的语言模型或计算机视觉用例，其中生成的查询点对人类的 oracle 没有任何意义，该怎么办呢？

如果这是一项计算机视觉任务，这些生成的实例可能无法被人类先知识别。因此，我们从未标记的集合中选择最近的邻居并查询其标记。最近邻搜索可以通过简单的欧几里德距离测量或基于余弦相似性。

我希望你们都熟悉用于手写数字分类的 MNIST 数据集。请看看下面显示的一组图像。顶部显示的是 MNIST 数据集中手写数字的随机样本。底部的一个显示了通过查询和最近邻搜索从同一数据集中选择的一些数字（3，5，7）。但是底下的不都比上面的看起来怪吗？对，没错！就应该是这样的！因为该算法正在寻找边缘情况，或者换句话说，奇怪的情况！

![](img/d4cec28ede12ba226347a5c46f40d1d3.png)

*A random sample of handwritten numbers in the MNIST dataset | [Source](https://web.archive.org/web/20221117203617/https://www.sciencedirect.com/science/article/abs/pii/S0925231214008145?via%3Dihub)*

![](img/148fc65547d28f447fff37cad7fc5b1b.png)

*Numbers (3, 5, 7) selected through querying and nearest neighbour search from the same MNIST dataset | [Source](https://web.archive.org/web/20221117203617/https://www.sciencedirect.com/science/article/abs/pii/S0925231214008145?via%3Dihub)*

你可以在关于[最近邻搜索的文章中详细了解这个过程。](https://web.archive.org/web/20221117203617/https://www.sciencedirect.com/science/article/abs/pii/S0925231214008145?via%3Dihub)

### 使用抽样技术的主动学习

使用采样的主动学习可以归结为以下步骤：

1. 使用人类甲骨文标记子样本数据。
2. 在标记的数据上训练一个相对较轻的模型。
3. 该模型用于预测每个剩余的未标记数据点的类别。
4. 基于模型输出，给每个未标记的数据点打分。
5. 基于这些生成的分数选择子样本，并将其发送出去进行标记（子样本的大小可能取决于标记预算/资源和时间的可用性）
6. 基于累积的标记数据集重新训练该模型。

重复步骤 3-6，直到模型达到所需的性能水平。在稍后的阶段，您也可以增加模型的复杂性。这里有几个基于此的场景。

#### 1.基于流的采样

在基于流的选择性采样中，未标记的数据被连续地馈送到主动学习系统，在该系统中，学习者基于预定义的学习策略来决定是否将这些数据发送给人类先知。这种方法适用于模型在生产中，并且数据源/分布随时间变化的场景。

#### 2.基于池的采样

在这种情况下，数据样本是基于信息值得分从未标记的数据池中选择的，并被发送用于手动标记。与基于流的采样不同，通常会仔细检查整个未标记的数据集，以选择最佳实例。

所以现在我们知道，从更广泛的角度来看，主动学习算法在未标记数据集的子样本上归零，但是这种选择是如何发生的呢？我们在下面讨论这样的策略，允许选择与模型学习最相关的数据样本。

## 主动学习：二次抽样策略

### 基于委员会的策略

通过建立几个模型，从模型预测中选择信息丰富的样本。这里提到的这些模型的集合称为委员会。如果委员会中有 `n` 个不同的模型，那么我们可以对一个数据样本进行 `n` 次预测。抽样可以基于投票或产生的方差（在回归变量的情况下），甚至基于这些模型之间的不一致。

有几种常见的方法可以为每个数据样本生成信息或优先级分数——

#### 熵

根据[维基百科](https://web.archive.org/web/20221117203617/https://en.wikipedia.org/wiki/Entropy)，*熵是一个科学概念，也是一个可测量的物理属性，通常与无序、随机或不确定状态相关联。*
