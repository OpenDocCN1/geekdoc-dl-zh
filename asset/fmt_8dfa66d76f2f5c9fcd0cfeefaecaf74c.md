
这些模型在一系列令人眼花缭乱的任务中得到了应用。除了翻译、摘要和文本生成等 NLP 用例之外，该库还包含计算机视觉（图像分类、图像分割）和音频处理（音频分类、文本到语音）的模型。

HuggingFace 最近加大了努力，为经验丰富的从业者、新手以及介于两者之间的所有人民主化 NLP。刚刚接触 NLP 的学生可以从免费的 [HuggingFace NLP 课程](https://web.archive.org/web/20221212135945/https://huggingface.co/course/chapter1/1)中受益，该课程提供了使用基于 transformer 的模型的实用教程。那些希望构建和部署 ML 项目的人可以利用 HuggingFace 的[空间](https://web.archive.org/web/20221212135945/https://huggingface.co/spaces)提供的免费计算资源。

NLP 爱好者还可以利用 HuggingFace 的[数据集](https://web.archive.org/web/20221212135945/https://huggingface.co/datasets)库探索海量文本语料库。数据科学家和机器学习工程师会很高兴地发现，HuggingFace 最近发布了开源的 [Optimum](https://web.archive.org/web/20221212135945/https://github.com/huggingface/optimum)，用于大规模优化变压器。

![huggingface library](img/664544d60ddac047a246e23955b7ce5d.png)

HuggingFace 的数据集库拥有来自 467 种语言和方言的超过 4，500 个独特的数据集，所有这些数据集都可以通过几行代码下载。

即将到来的 [BigScience 大型语言模型](https://web.archive.org/web/20221212135945/https://huggingface.co/bigscience/tr11-176B-ml-logs)是该公司民主化努力的顶峰。BigScience 是一个多语言的 1760 亿参数语言模型，由全球 1000 多名研究人员合作构建。该模型将于 2022 年年中完成训练。在那之前，我们只能满怀期待地等待大科学将带来的技术。你可以在[推特](https://web.archive.org/web/20221212135945/https://twitter.com/BigScienceLLM)上追踪 BigScience 大型语言模型的训练。

既然我们已经介绍了 NLP 初创公司提供的服务类型，那么让我们来看看如何将这些服务应用于两个特定的行业。

## 自然语言处理在医疗保健中的未来

医疗保健行业是一个每年 4 万亿美元的行业，雇佣了十分之一的美国工人，占美国政府支出的 25%。尽管其至关重要，但效率低下困扰着美国医疗体系。NLP 有望彻底改变医疗保健。

一种方法是它能够提高医疗保健提供者的护理效率和准确性。根据美国医学协会 2019 年的一项研究，医生每天花近 [6 小时](https://web.archive.org/web/20221212135945/https://aquitysolutions.com/2019/08/13/reduce-keyboard-time-to-help-cure-physician-burnout)，相当于他们工作时间的 50%，从事电子健康记录（EHR）。除了浪费时间之外，在 EHR 手工录入也不可避免地导致可预防的医疗差错。

NLP 可以通过自动创建和分析电子病历来改变这种状况。有了语音转文本模式，医生和病人的对话可以自动记录下来。使用文本摘要模型，可以快速生成[患者就诊摘要](https://web.archive.org/web/20221212135945/https://arxiv.org/abs/2005.01795)。通过在大规模 EHR 上训练的 NLP 模型，[可以预测医疗诊断和治疗](https://web.archive.org/web/20221212135945/https://www.nature.com/articles/s41746-021-00455-y)。

自然语言处理也可以增强病人的医疗体验。NLP 模型可以用来构建聊天机器人，提供关于临床预约的相关信息，提醒病人并回答 T2 病人关于他们健康的问题。

![NLP in medicine](img/9d10e003de795ffc2ac6fc0c598c3361.png)

*NLP 回答的患者问题示例（[来源](https://web.archive.org/web/20221212135945/https://pubmed.ncbi.nlm.nih.gov/31592532)）*

在一项研究中，乳腺癌患者报告称，他们与一个医疗聊天机器人互动了一年多，其满意度接近 94%。像 [Babylon Health](https://web.archive.org/web/20221212135945/https://www.babylonhealth.com/) 和 [AdaHealth](https://web.archive.org/web/20221212135945/https://ada.com/) 这样的公司利用这个机会，开始向世界各地的医疗服务机构提供聊天机器人服务，这并不奇怪。医疗科技初创公司 Curai 的首席执行官尼尔科斯拉（Neal Khosla）很好地总结了 NLP 改变医疗保健的潜力。“人工智能和 NLP 提供了大规模提高优质初级保健可用性的潜力，使更多人能够以更低的成本获得优质初级保健。”

## 教育中自然语言处理的未来

NLP 的另一个有趣的应用是在教育领域。大规模提供高质量的教育带来了巨大的经济挑战。因此，研究人员正在探索可扩展的计算方法，以帮助教师更好、更有效地教学。当今最强大的 NLP 模型可以被训练成特定领域的主题专家。这种模型可以成为教师评分、提供反馈甚至提出问题的辅助工具。

一个具体的例子是 [ProtoTransformer](https://web.archive.org/web/20221212135945/https://arxiv.org/abs/2107.14035)，一个给斯坦福大学开放式计算机科学导论期中考试打分的模型。由于 ProtoTransformer 能够处理多种模式的信息，如任务提示、问题图表和评分规则，因此它与人类助教一样有效。

![](img/b7465bf66602e28b6437069beb07aeda.png)

NLP 还可以提供个性化的反馈，这是一个在大班级中逻辑上不可行的任务。如果 NLP 可以自动给出反馈，这种情况可能会改变。MathBERT 就是一个例子，这是一个在从幼儿园到大学研究生水平的大型数学语料库上训练的 BERT 模型。

NLP 也可以自动化问题生成的过程。特别是，斯坦福大学的研究人员发现，现代语言模型可以用来生成新颖的反向翻译问题，实现目标难度。

![NLP in education](img/0c3c8213f0ebfa18ceb25d0ca52ff383.png)

语言模型产生了各种困难的英语到西班牙语的翻译问题。斜体问题是新颖的，不存在于原始数据集中。

麦肯锡的研究表明，目前教师课时的 20%到 40%可以通过现有技术实现自动化。像[面条厂](https://web.archive.org/web/20221212135945/https://www.techinasia.com/singapore-edtech-platform-teachers-noodle-factory-nets-500k-seed-round-eduspaze)这样的教育科技初创公司是朝着这个目标迈出的一步。如果教师从手动、重复的任务中解放出来，他们可以花更多的时间辅导和指导学生——这些任务是人工智能无法模仿的。

## 大型语言模型的风险

到目前为止，我们已经研究了大型语言模型如何释放 NLP 能力，这在以前是不可能的。然而，批评者和研究人员警告不要不顾及人工智能的风险而盲目乐观。斯坦福大学的研究人员断言，大型语言模型将改变科学、社会和人工智能。这种转变是好是坏将取决于我们如何管理风险。

其中一个风险是偏见和有害内容的存在。今天的语言模型是在从网上搜集的未精确数据集上训练的。此类信息可能是虚假或有害的。这意味着他们从语言中学习——包括所有的缺点——并且放大了我们现存世界的偏见。

对少数民族阶层造成伤害的语言模式的教科书例子是微软 2016 年的聊天机器人 Tay，它在推特上向其他推特用户发布种族主义和性指控的消息。最近，Wallace 等人令人震惊地发现，添加到任何输入中的单个触发可以导致 GPT-2[吐出种族主义输出](https://web.archive.org/web/20221212135945/https://aclanthology.org/D19-1221.pdf)，即使是在非种族背景下。在同一个实验中，另一个触发器导致小队模型用“去杀美国人”来回答所有“为什么”的问题。

同样，用于训练语言模型的数据可能会中毒，导致下游应用程序面临有害模型的风险。令人担忧的是，[Schuster 等人](https://web.archive.org/web/20221212135945/https://arxiv.org/abs/2007.02220)证明了一个代码完成 NLP 系统只需注入几个恶意文件就可以被教会产生不安全的代码。可以想象，其他生成模型也可以通过有害注入产生有害内容。

语言模型的提供者也可能失败。目前，GPT-3 要求从业者将用于推理的数据上传到 OpenAI。泄露此类潜在敏感数据可能意味着侵犯隐私。如今，许多语言模型也直接由 HuggingFace 的基础设施提供服务。对公共基础设施的攻击有可能破坏生产中的许多语言模型。

当潜在的预先训练的语言模型压倒性地流行时，这种风险被放大。一旦对手发现了流行语言模型的漏洞，它就可以利用共享相同底层模型的其他应用程序。

## 缺乏可解释性

可解释性被定义为人类能够理解决策原因的程度。不幸的是，今天的许多 NLP 模型离可解释性的理想状态还很远。

大型语言模型是黑匣子，很少或根本不了解 it 如何做出决策。在没有完全了解决策过程的情况下做出高风险的决策可能是不明智的。例如，用于批准或拒绝囚犯假释的 NLP 系统必须能够根据事实解释其决定。这种解释是审计其决定的公平性和一致性的一种具体方式。

诚然，有可解释的人工智能方法提供模型行为的解释。这些不同的模型旨在解释黑盒模型。例子包括 Google 的[语言可解释性工具（LIT）](https://web.archive.org/web/20221212135945/https://ai.googleblog.com/2020/11/the-language-interpretability-tool-lit.html)和 LIME。

![google lit demo](img/29be08e42d850e460a511675fd870bf2.png)

*谷歌 LIT 的演示（[来源](https://web.archive.org/web/20221212135945/https://ai.googleblog.com/2020/11/the-language-interpretability-tool-lit.html)）*

然而，来自这种模型的解释可能是不可靠的，不能准确地代表模型预测背后的推理过程。此外，它们可能是不可靠的、误导的和危险的。可信但不可靠的解释可能会诱使从业者产生错误的安全感，并诱使他们相信不可靠的模型，正如分水岭论文“[停止解释高风险决策的黑盒机器学习模型，使用可解释的模型来代替](https://web.archive.org/web/20221212135945/https://www.nature.com/articles/s42256-019-0048-x)”中所解释的那样。

## 大型语言模型将改变人工智能的未来

“这只是范式转变的开始：大型语言模型刚刚开始改变人工智能系统在这个世界上的构建和部署方式，”一群杰出的人工智能研究人员在讨论大型语言模型的机遇和风险时总结道。

大型语言模型支持的用例绝对令人惊叹。然而，并非所有闪光的都是金子。作为 AI 从业者，我们必须意识到大型语言模型的衰落，并负责任地谨慎使用它们。只有这样，我们才能充分挖掘大型语言模型的全部潜力。

在此了解有关自然语言处理的更多信息：

* [GPT 入门指南-3](https://web.archive.org/web/20221212135945/https://www.datacamp.com/blog/a-beginners-guide-to-gpt-3)
* [以我们的自然语言处理中的 Python 技能为例](https://web.archive.org/web/20221212135945/https://www.datacamp.com/tracks/natural-language-processing-in-python)
* [订阅数据框架播客](https://web.archive.org/web/20221212135945/https://dataframed.sounder.fm/)
