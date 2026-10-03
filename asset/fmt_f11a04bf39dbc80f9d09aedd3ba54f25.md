
一旦进行了 SWOT 分析，这些信息可用于确定公司可以追求的潜在机会以及需要解决的领域。例如，如果公司的优势包括强大的品牌和忠诚的客户群，它可能希望考虑一种利用这些资产的差异化战略。另一方面，如果公司的劣势包括高生产成本，它可能希望专注于成本领先战略。

此外，SWOT 分析可以帮助公司识别潜在威胁并采取措施加以缓解。例如，如果公司识别出潜在的新竞争对手进入市场，它可能希望考虑一种战略来捍卫其市场地位。

然后，这些结果可用于指导制定与公司优势和劣势以及外部市场机会和威胁高度一致的业务战略。

在本例中，我们将使用从论坛收集的评论，对竞争格局进行自动化的 SWOT 分析。

首先，让我们重新加载之前的数据框，因为我们将把评论分解成更小的句子。

![](img/606044_1_En_16_Figaaal_HTML.png)

一段将评论分解成更小句子的代码。它使用了`pd.read_csv('Business Strategy, Text Mining, Car Review Data, Edmunds extraction.csv')`。输出包含序号、计数器、日期、用户和评论等列。

我们将再次执行缩略语展开。

![](img/606044_1_En_16_Figaaam_HTML.png)

一段执行缩略语展开的代码。它使用了`df.apply(lambda row: decontracted(row['comment']), axis=1)`、`df`。输出包含序号、计数器、日期、用户和评论等列。

现在，我们将执行句子分词，将长评论分解成更小的句子。

![](img/606044_1_En_16_Figaaan_HTML.png)

一段执行句子分词的代码。它使用了`for i in df.columns:`、`sentence = comment.split('.')`、`for col in df.columns:`、`sent_df[col].append(line)`、`col.append(sentence)`、`pd.DataFrame.from_dict(sent_df)`。输出包含序号、计数器、日期、用户、评论、评论 1 和句子等列。

现在，我们将对句子执行相同的预处理。但是，我们还将记录提到了哪些品牌以及评论者在谈论什么主题。这将使我们能够分解并理解评论中正在讨论品牌的哪些方面。

![](img/606044_1_En_16_Figaaao_HTML.png)

一段用于按品牌和评论审查句子的代码。它使用`sentence token`、`sentence`、`brand`、`model`和`model details`进行列举。它替换某些相关词语以形成更大的属性类别。

现在，我们将删除所有不包含任何品牌或属性的条目。

![](img/606044_1_En_16_Figaaap_HTML.png)

一段 5 行的代码，用于删除所有不包含任何品牌或属性的条目。它使用`brands inplace = True`和`attributes inplace = True`值。输出结果为 2,438。

现在，我们将删除重复的词语。

![](img/606044_1_En_16_Figaaaq_HTML.png)

一段用于删除重复词语的代码。它使用`sent underscore d f`、`sentence underscore token underscore p u n c t underscore stop words underscore unique`。

将标记合并成完整的句子，以便我们的情感分析器接收。

![](img/606044_1_En_16_Figaaar_HTML.png)

一段将标记合并成完整句子的代码，以便我们的情感分析器接收。它使用`sent underscore d f`、`processed underscore sentence`、`join row`、`sentence underscore token underscore p u n c t underscore stop words underscore unique`。

现在，让我们开始导入 Vader，我们的感情分析模型，并用它来为句子的情感打分。

![](img/606044_1_En_16_Figaaas_HTML.png)

一段导入 Vader 并用它为句子的情感打分的代码。它使用`Sentiment Intensity Analyzer`、`downloads vader lexicon`、`sent d f vader score`和`sid dot polarity scores`、`row`、`processed sentence`。

我们将结果整理到单独的行中。

![](img/606044_1_En_16_Figaaat_HTML.png)

一段将结果整理到单独行中的代码。它使用`sent d f neutral`、`vader score`、`neu`、`sentiment`和`compound`。

让我们删除所有完全中性的句子。

![](img/606044_1_En_16_Figaaau_HTML.png)

一段删除所有完全中性句子的代码。它读取`sent underscore d f dot drop`、`left parenthesis sent underscore d f`、`left bracket sent underscore d f`、`left bracket prime neutral prime right bracket`、`= = 1.0 right bracket`、`dot index`、`inplace = True right parenthesis`。

现在，我们想找出哪些属性在汽车品牌中被讨论得更多。

![](img/606044_1_En_16_Figaaav_HTML.png)

一段 17 行的代码，用于找出哪些属性在汽车品牌中被讨论得更多。它使用`discussed attributes`、`orient = index`、`columns = frequency`、`sort values by frequency`、`inplace = True`和`discussed attributes`、`index`、`to list`。

现在我们可以看到讨论最多的话题，其中发动机的频率最高。让我们将数据框分解为更小的数据框，专门针对每个已识别的话题。

![](img/606044_1_En_16_Figaaaw_HTML.png)

一段将数据框分解为更小数据框的代码，专门针对每个已识别的话题。它使用`topic d f s`、`for a t t r in a t t r list`和`a t t r in row attributes`。

既然我们已经将数据分解为相关话题，让我们对土星进行 SWOT 分析。

在 SWOT 分析中，我们可以将公司的优势定义为公司情感得分高于行业平均水平的领域。同样，劣势将定义为公司表现不佳的领域。

机会和威胁是外部因素，将来自我们的竞争格局。这将通过分析竞争对手的情感并将其归类为威胁来实现，如果它们接近或高于我们该类别的感情得分。另一方面，如果竞争对手的情感显著低于我们，我们将将其归类为一个机会，我们可以通过这个机会使我们的品牌差异化并加以利用。

为了简化，让我们分析句子中只提及一个品牌的评论，因为两个品牌之间的比较可能更复杂。

首先，让我们开始定义将为我们提供品牌和行业得分的函数。

![](img/606044_1_En_16_Figaaax_HTML.png)

一段 21 行的代码，用于定义将提供品牌和行业得分的函数。它使用`brand scores`、`industry scores`、`topic d f s`、`a t t r`、`sentiment`和`brands`。对于评论中未提及的属性，必须将其设置为等于行业。

很好，现在让我们假设我们为雪佛兰工作，并想为我们的公司进行 SWOT 分析。让我们看看我们的表现如何。

![](img/606044_1_En_16_Figaaay_HTML.png)

一段为雪佛兰进行 SWOT 分析的代码。它使用`Chevrolet`、`chevrolet scores`、`industry scores`、`sentiment scores`、`a t t r list`和`topic d f s`。输出如下。性能 0.108 0.229。外观 0.469 0.33。成本 0.639 0.227。油耗 0.219 0.229。尺寸 0.178 0.296。

我们的得分看起来相当不错。

现在我们有了品牌相对于整个汽车行业的情感得分，让我们将它们分类为优势和劣势。

让我们设定一些阈值来定义什么会被认为是优势或劣势。在这里，我们将定义得分至少比行业高出 0.05 的属性为优势，得分至少比行业低 0.05 的属性为劣势。

![](img/606044_1_En_16_Figaaaz_HTML.png)

一段识别优势或劣势的代码。它使用`if score minus industry scores a t t r greater than 0.05`、`strengths dot append`、`if score minus industry scores a t t r lesser than 0.05`、`weaknesses dot append`。

现在让我们看看我们一些最接近的竞争对手，土星和丰田的得分。

![](img/606044_1_En_16_Figaaba_HTML.png)

一段检查最接近竞争对手土星和丰田得分的代码。它使用`both brands scores`、`industry scores = get brand sentiment scores`、`for a t t r round score`、`3`和`round industry scores`、`a t t r`、`3`。

我们现在将雪佛兰的情感得分与竞争对手的情感得分进行比较。这次我们将更加严格，因为监控在表现上与我们接近的公司很重要。因此，我们将列出得分在我们得分 0.05 以内的竞争对手作为需要监控的威胁。随后，我们将列出竞争对手得分大于我们相应得分 ![$$+0.05$$](img/606044_1_En_16_Chapter_TeX_IEq1.png) 的属性作为比我们更强的威胁。最后，我们将列出竞争对手得分小于我们相应得分 ![$$-0.05$$](img/606044_1_En_16_Chapter_TeX_IEq2.png) 的属性作为机会。

![](img/606044_1_En_16_Figaabb_HTML.png)

一段 26 行的代码，用于识别机会或威胁。它使用`for a t t r`、`score in Chevrolet scores dot items`、`if Toyota scores a t t r lesser than score minus 0.05`、`opportunities dot append`、`if a b s Toyota scores a t t r minus score lesser than 0.05`、`threats dot append`。

让我们整理 SWOT 分析的结果。

![](img/606044_1_En_16_Figaabc_HTML.png)

一段整理 SWOT 分析结果的代码。它输出`print strengths for strength in strengths`、`print weaknesses for weakness in Weaknesses`、`print opportunities for opportunity in opportunities`和`print threats for threat in threats`。

![](img/606044_1_En_16_Figaabd_HTML.png)

一个列表。机会。丰田的成本比我们弱。土星的外观比我们弱。土星的成本比我们弱。威胁。丰田的性能比我们强。丰田的外观接近我们。丰田的油耗接近我们。丰田的尺寸比我们强。

很好，现在我们知道，我们正通过成本优势和更美观的车型来维持相对于丰田和土星的竞争力。另一方面，我们需要提升我们的性能和尺寸。

## 练习

1. 定义什么是商业战略。

2. 列举三个不同的商业战略示例。

3. 列举三个不同的常用商业战略框架，并解释它们如何帮助企业制定商业战略。

4. 列举三个不同的进入壁垒示例。

5. 指出人工智能可以应用于商业战略的两种方式。

# 索引

## A

- 准确率：15, 25, 30, 33, 37, 38, 40–43, 5254, 61, 94–96, 98, 99, 110, 150, 153–155164, 170–172, 187, 219, 221, 230, 231, 239243–245, 265, 266, 268–270, 285, 290, 293, 294302, 352

- 收购：309, 338, 345

- 激活函数：40, 267

- Adamax 优化器：21, 40, 41, 52

- Adam 优化器：94, 98, 243

- 广告：178, 210–212, 218

- AlexNet：95

- AlphaGo：6

- 异常：5, 236, 238, 239, 261

- 异常检测：5, 233, 236, 238

- 前件：203, 205

- 反垄断：306, 309

- Apriori 算法：202, 205

- 资产：257, 284, 287, 288, 306, 307, 367

- 关联规则：202–205

- 审计：284

- 自相关：81

- 自协方差：67

- 自回归：65, 77, 80, 81

## B

- 积压订单：229, 232

- 反向传播：20, 91

- Bagging：18

- 词袋模型：103, 107, 108

- 破产：285, 286, 306, 309

- 进入壁垒：337, 343

- 批量归一化：96

- 贝叶斯定理：46

- 共益企业：307, 308

- 最佳匹配 25 (BM25)：333

- 二元分类：29, 33, 36

- 二元词频：107

- 债券：17, 283, 293

- 波士顿咨询集团 (BCG) 矩阵：339

- 品牌建设：137, 177, 178, 209, 210, 212, 219–222, 227239, 309, 338, 343, 353–355, 358, 362–367, 369–374

- Brutlag 算法：236, 237, 239

- 牛鞭效应：225, 228–233

- 企业创建：306, 308

- 业务流程管理：257, 258

- 商业战略：337, 339, 341, 343–345, 367

- 企业结构：305–307

## C

- 资本：283–285, 288, 343

- 判例法：310

- C 型公司：307

- 退款：285, 294

- 聊天机器人：117, 119–121, 129, 130, 138, 175, 188, 189192, 194, 207, 311

- 分类：4, 11, 15, 29–31, 33–36, 39, 43, 4446, 87, 91, 95, 97, 99, 103, 106109–111, 187, 221, 236, 238, 240, 242, 262267, 284, 290, 292, 308, 351, 352, 372374

- 聚类：5, 57, 215

- 协同过滤：156, 197–199, 202

- 竞争优势：178, 228, 337, 338, 343

- 竞争格局分析：210, 212, 339, 344, 353, 367, 372

- 计算机视觉：57, 231, 239

- 置信度：203–205

- 置信区间：236–239

- 置信度分数：30, 118, 293

- 混淆矩阵：11, 30, 33, 34, 37, 38, 42, 4345–47, 52, 54, 61, 109, 110, 150, 153–155164, 170–172, 186, 187, 219, 221, 268–270, 290292–294, 302, 352

- 后件：203, 205

- 消费者行为：212, 233

- 内容过滤：196, 198

- 内容生成：212

- 内容营销：210

- 合同：231, 261, 284, 305, 306, 309, 310, 315–319321–323

- 置信度：204, 205

- 卷积：87–89, 91, 95–97

- 卷积神经网络 (CNNs)：87, 88, 90, 91, 95, 99, 100, 240241

- 版权：309, 343

- 公司金融：283–285

- 相关性：10, 12, 17, 18, 167, 198, 201, 202221

- 成本领先：337–339

- 信用违约：283, 285, 286, 290, 293

- 信用风险：285, 286

- 交叉熵：40–42, 52, 94, 98, 125, 243

- 客户细分：209, 212, 218

## D

- 决策树：15–18, 38, 39, 52, 54, 155, 264

- 解码器：117, 121, 123–125, 127–129

- 深度学习：11, 158

- 需求预测：225, 228, 233

- 全连接层：11, 20, 21, 31, 40–42, 52, 92, 9496, 98, 123, 125, 129, 241, 243

- 因变量：5, 9, 13, 72, 73, 75

- 数字营销：211

- 降维：349

- 董事：93, 142, 143, 167, 169, 307

- 分销渠道：225, 227

- 多元化：18, 338

- Dropout：11, 21, 31, 42, 43, 52, 91, 9294, 98, 241, 243

## E

- 推土机距离：249

- 规模经济：343

- 肘部法则：57, 59, 61
