
| 2025-06-16 | MiniMax-M1 [[275]](ch021.xhtml#ref-minimax2025minimaxm1scalingtesttimecompute) | 开放权重 456B MoE 混合/Lightning Attention 推理模型；1M 上下文；RL w/CISPO；发布 40K/80K 思考预算检查点 | 是 | 否 |

| 2025-07-10 | Kimi K2 [[276]](ch021.xhtml#ref-kimiteam2025kimik2) | 1T MoE (32B active) with MuonClip (QK-clip) for stability; 15.5T token pretrain without loss spikes; multi-stage post-train with agentic data synthesis + joint RL; releases base + post-trained checkpoints. | 是 | 否 |

| 2025-07-28 | GLM-4.5 [[277]](ch021.xhtml#ref-zeng2025glm45) | 开放权重 355B-A32B MoE “ARC” 模型，具有思考/非思考模式；23T-token 多阶段训练 + 后训练与专家迭代和 RL；发布 GLM-4.5 + GLM-4.5-Air (MIT)。 | 是 | 否 |

| 2025-08-20 | Nemotron Nano 2 [[278]](ch021.xhtml#ref-nvidia2025nemotronnano2) | 用于长“思考轨迹”的混合 Mamba-Transformer；在 20T tokens 上进行 FP8 预训练然后压缩/蒸馏；明确发布多个检查点以及“大多数”预/后训练数据集。 | 是 | 是（大多数） |

| 2025-09-09 | K2-Think [[279]](ch021.xhtml#ref-llm3602025k2think) | 参数高效的数学推理系统：一个 32B 的开源权重模型，带有测试时缩放配方；定位为完全开源，包括训练数据/代码（根据发布材料）。 | 是 | 是 |

| 2025-09-23 | LongCat-Flash-Thinking [[280]](ch021.xhtml#ref-mlcteam2025longcat) | 560B MoE 推理模型；报告明确关于从长-CoT 冷启动到大规模 RL 的阶段配方；开源发布。 | 是 | 否 |

| 2025-10-21 | Ring-1T [[281]](ch021.xhtml#ref-ringteam2025everystepevolves) | 以 RL 缩放为重点的万亿规模“思考模型”；报告了在 1T 规模上缩放 RL 的瓶颈/解决方案，并发布了一个开源模型。 | 是 | 否 |

| 2025-11-20 | OLMo 3 Think [[282]](ch021.xhtml#ref-teamolmo2025olmo3) | 完全开放的“模型流”发布：报告了整个生命周期（阶段、检查点和数据点），并将 OLMo 3 Think 32B 定位为旗舰开放思维模型。 | 是 | 是 |

| 2025-12-02 | DeepSeek V3.2 [[283]](ch021.xhtml#ref-deepseekai2025v32) | 开源权重 MoE 前沿推进，报告突出了注意力效率变化、RL 框架升级和数据合成以提升代理/推理性能。 | 是 | 否 |

| 2025-12-15 | Nemotron 3 Nano [[284]](ch021.xhtml#ref-nvidia2025nemotron3nano) | 30B-A3B MoE hybrid Mamba-Transformer; pretrain on 25T tokens and includes SFT + large-scale RL; explicitly states it ships weights + recipe/code + most training data. | 是 | 是（大多数） |

| 2025-12-16 | MiMo-V2-Flash [[285]](ch021.xhtml#ref-mimo2025flash) | 309B MoE (15B active) optimized for speed: hybrid SWA/GA attention (5:1, 128-token window) + lightweight MTP; FP8 pretrain on 27T tokens; post-train with MOPD + large-scale agentic RL for reasoning/coding. | 是 | 否 |

## 推理模型训练的常见实践

在本节中，我们详细介绍了用于序列化训练阶段和修改数据以最大化推理模型训练性能的常用方法。

注意，这些论文可能使用了列出的技术但没有提及，而他们的同行则提到了，因此这些例子是已知实现的子集，应作为参考，但不应作为最终宣言，即什么是最优配方。

+ **离线难度过滤**：RLVR 的核心直觉是模型只能从存在梯度的例子中学习。如果 RLVR 的起始模型可以 100%或 0%的时间解决一个问题，那么不同完成之间的梯度将不存在（即，所有策略对策略梯度算法来说都看起来相同）。许多模型在开始大规模 RL 之前使用了难度过滤，将训练问题限制在起始点模型只能解决 20-80%的那些问题上。这种数据是通过在训练集中对每个提示进行 N 次，例如 16 次，完成并验证正确百分比来收集的。Seed-Thinking 1.5、Open Reasoner Zero、Phi 4、INTELLECT-2、MiMo RL、Skywork OR-1 和其他一些模型使用了这种形式。

+ **批在线过滤**（或训练过程中的难度课程）：为了补充离线过滤以找到合适的训练问题，另一个主要问题是“我们应该以什么顺序在训练过程中向模型展示问题。”为了解决这个问题，许多模型使用批次的在线过滤问题，预建的课程/数据调度器，将更难的问题留到训练后期，或者采用其他方法来提高长期稳定性。Kimi 1.5、Magistral、Llama-Nemotron、INTELLECT-2、MiMo-RL、Hunyuan-TurboS 和其他一些模型采用了相关想法。

+ **移除 KL 惩罚**：随着推理模型相对于 RLHF 训练的 RL 运行长度增加，奖励函数变得不太容易过度优化，许多模型移除了约束 RL 学习策略与训练基模型相似的 KL 惩罚。这允许模型在训练过程中进一步探索。RAGEN[[286]](ch021.xhtml#ref-wang2025ragenunderstandingselfevolutionllm)、Magistral、OpenReasonerZero、Skywork OR-1 和其他一些模型使用了这种方法。

+ **放宽策略梯度裁剪**：算法 GRPO 的新变体，如 DAPO [[193]](ch021.xhtml#ref-yu2025dapo)，对 GRPO（或 PPO）中使用的双向裁剪目标进行了修改，以实现更好的探索。裁剪也已被证明在奖励不完美时可能导致潜在的虚假学习信号[[287]](ch021.xhtml#ref-shao2025spurious)。这种具有不同梯度方向范围的两侧裁剪被 RAGEN、Magistral、INTELLECT-2 和其他一些模型使用。

+ **离线数据（或完全异步更新）**：随着使用 RL 解决任务所需的完成长度随着问题的难度增加而显著增加（尤其是在响应长度的*方差*方面），RL 运行中的计算可能会闲置。为了解决这个问题，训练正在转向异步更新或改变问题如何安排到批次中，以提高整体吞吐量。Seed-Thinking 1.5、INTELLECT-2 和其他一些模型使用了部分到完全异步（离线）数据。

+ **额外的格式奖励**：为了使推理过程可预测，许多模型添加了微小的奖励，以确保模型在回答之前遵循正确的格式，例如`<think>...</think>`。这被 DeepSeek R1、OpenReasonerZero、Magistral、Skywork OR-1 和其他模型所采用。

+ **语言一致性奖励**：与格式奖励类似，一些多语言推理模型使用语言一致性奖励来优先考虑在推理过程中不改变语言的模型（以获得更好的和更可预测的用户体验）。这些包括 DeepSeek R1、Magistral 和其他模型。

+ **长度惩罚**：许多模型在 RL 训练期间使用不同形式的长度惩罚，要么是为了在时间上稳定学习过程，要么是为了减轻对难题的过度思考。一些例子包括 Kimi 1.5 逐渐扩展目标长度以对抗过度思考（同时训练精度在难度课程中保持较高）或 INTELLECT-2 在整个过程中运行小的长度惩罚。其他人使用过长的过滤和其他相关实现来提高吞吐量。

+ **损失归一化**：关于原始 GRPO 算法的按组归一化项可能引入的潜在长度或难度偏差有一些讨论（参见关于策略梯度的章节或 [[185]](ch021.xhtml#ref-liu2025understanding))。因此，一些模型，如 Magistral 或 MiMo，选择在批量级别而不是组级别对损失或优势进行归一化。

+ **并行测试时计算扩展**：结合来自多个并行、独立采样的 rollout 的答案可以显著提高使用单个 rollout 答案的效果。最简单形式的并行测试时计算扩展，如 DeepSeek-R1、Phi-4 和其他模型所做的那样，涉及使用大多数 rollout 返回的答案作为最终答案。一种更高级的技术是使用一个评分模型，该模型经过训练，可以从并行 rollout 的答案中选择最佳答案。这种技术尚未被开放推理模型配方（截至 2025 年 6 月）采用，但在 Claude 4 公告[[288]](ch021.xhtml#ref-anthropic2025claude4)中提到，并在 DeepSeek-GRM [[251]](ch021.xhtml#ref-liu2025inference)中使用。

除了常见的技巧之外，还有许多关于如何在不牺牲辅助能力的情况下通过推理训练创建有用模型的常见发现：

+ **仅文本推理提升多模态性能**：Magistral、MiMo-VL 和其他模型发现，在训练多模态模型后进行仅文本推理训练可以提高最终模型的多模态性能。

+ **使用系统提示切换推理**（或长度控制）：Llama-Nemotron、Qwen 3 和其他模型使用特定的系统提示（可能结合长度控制的 RL 训练 [[289]](ch021.xhtml#ref-aggarwal2025l1))来启用用户可切换的思考长度。
