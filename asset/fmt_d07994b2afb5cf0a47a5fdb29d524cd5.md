
# 深度学习与供应链管理

## 深度学习框架

与 `pytorch` 类似，`tensorflow` 提供了广泛的数学算法来从头构建神经网络。

`Tensorflow` 还有 `Keras`，这是一个深度学习框架。它是使用最广泛的深度学习框架之一。

- 与 `pytorch` 和 `tensorflow` 相比，`Keras` 简单易用。
- [OpenCV](https://web.archive.org/web/20221206053619/https://opencv.org/) 是一个视觉库，用于分析和处理图像和视频。多用于**实时应用**。
- 它与 `pytorch` 和 `tensorflow` 都兼容。

## 强化学习

多级库存系统严重依赖于分布在多个配送中心（DC）的多层供应商，并以外包制造为基础。例如，耐克的分销网络由 7 个区域分销中心（RDC）和 30 多万个 DC 组成；这些配送中心服务于终端客户。

It is compatible with both `pytorch` and `tensorflow`.

### 使用 Ray 和 OR-Gym 构建深度强化学习模型

我们可以使用 `Ray` 和 `or-gym` 建立深度强化学习模型，以优化多级库存管理模型。

#### Ray

`Ray` 是一个开源框架，为构建分布式应用提供了一个简单、通用的 API。

`Ray` 打包了 `RLlib`，一个可扩展的强化学习库，和 `Tune`，一个可扩展的超参数调优库。

- `RLlib` 支持深度学习框架，包括 `PyTorch`、`PyTorch Lightning`、`TensorFlow` 和 `Keras`。

#### OR-Gym

[OR-Gym](https://web.archive.org/web/20221206053619/https://github.com/hubbs5/or-gym)，一个开源库，用于开发强化学习算法来解决运筹学问题。

## 在供应链管理中实施人工智能的三个用例

### 1. 亚马逊智能收入和供应链（IRAS）管理

埃森哲的智能收入和供应链（IRAS）平台由埃森哲开发，将 ML 和 AI 模型产生的见解和发现整合到其业务和技术生态系统中。

其目的是改善整个供应链管理系统。IRAS 还负责预测和各种其他模型的优化，确保整个系统是最优的和具有成本效益的。

### 2. 劳斯莱斯用人工智能重新定义运输货物的安全措施

英国传奇汽车制造商劳斯莱斯（Rolls Royce）与英特尔（Intel）合作设计了一种智能人工智能系统，可以使商业运输更快、更安全。他们声称，这项技术将有能力独立管理导航，障碍检测和通信，开发一个新的自主船只系统。

![Amazon IRAS](img/0ec258649b5cd3605007ff334bc79fb6.png)

*IRAS objectives and their components | Source: [Amazon Blog](https://web.archive.org/web/20221206053619/https://aws.amazon.com/blogs/apn/optimizing-supply-chains-through-intelligent-revenue-and-supply-chain-iras-management/)*

在一份声明中，他们表示：“这种合作可以帮助我们支持船主实现导航和操作的自动化，减少人为错误的机会，让船员专注于更有价值的任务。” – [劳斯莱斯](https://web.archive.org/web/20221206053619/https://www.rolls-royce.com/media/press-releases/2018/15-10-2018-rr-and-intel-announce-autonomous-ship-collaboration.aspx)

### 3. UPS ORIAN（道路集成优化和导航）

UPS 是一家跨国包裹递送和供应链管理公司。UPS 声称每天递送成千上万件货物，每个工作日 UPS 司机平均递送约 100 件货物。

为了确保包裹能够及时轻松地送达，UPS 提供了最优化的导航系统，称为路上集成优化和导航（ORIAN）。它确保 UPS 司机使用在距离、燃料和时间方面最优的递送路线。

据该公司称，“猎户座使用非常先进的算法来收集和处理大量数据，以便他们可以为司机优化路线。这有助于 UPS 以更高效的方式递送和收取包裹。该系统依靠在线地图数据来计算距离和旅行时间，设计最具成本效益的路线。” – [猎户座](https://web.archive.org/web/20221206053619/https://www.pressroom.ups.com/pressroom/ContentDetailsViewer.page?ConceptType=Factsheets&id=1426321616277-282#:~:text=To%20ensure%20UPS%20drivers%20use,Optimization%20and%20Navigation%20(ORION).&text=The%20system%20relies%20on%20online,the%20most%20cost%2Deffective%20routes.)

## 结论

人工智能在所有行业都在快速发展，它已经被证明是供应链管理中的一个有益工具。如果没有人工智能，像亚马逊、耐克、UPS 或沃尔玛这样的公司就不会像现在这样快。人工智能不仅提供了敏捷性、效率和客户满意度，还通过自动驾驶汽车提供了仓库的安全性，使工作流程变得超级顺畅和无错误。

我们讨论的**工具、框架和算法**为我们提供了一种从消费者的角度理解世界的方式，并构建智能系统（包括混合系统），预测需求、故障、情绪，提供安全性并节省大量资金。

除了我们讨论的所有内容之外，我希望您尝试一下这个[供应链模拟](https://web.archive.org/web/20221206053619/https://www.anylogistix.com/)。如果你是供应链的新手，这将让你了解供应链管理是如何运作的。

希望你喜欢这篇文章，感谢阅读！

The **tools, frameworks and algorithms** that we discussed offer us a way to understand the world from a consumer’s perspective, and to build intelligent systems (including hybrid) that forecast demands, failures, sentiments, provide safety and save lots of money.

In addition to all that we discussed, I’d like you to try out this [supply chain simulation](https://web.archive.org/web/20221206053619/https://www.anylogistix.com/). If you’re new to the supply chain, this will give you an understanding of how supply chain management works.

Hope you enjoyed this article, thanks for reading!
