# 推荐阅读

本书是推理工程领域的入门。在每一项支撑大规模高性能推理的技术和技术背后，都有无限深度可供探索。

如果你在市场上寻找另一本书继续学习，我有三个推荐：

- *AI 工程：使用基础模型构建应用*，Chip Huyen 著（O'Reilly Media, 2025）：这本极受欢迎的书介绍了 AI 工程的全方位主题。

- *从零开始构建大型语言模型*，Sebastian Raschka 著（Manning, 2024）：这本实践书籍详细介绍了 LLM 架构。

- *AI 系统性能工程：使用 GPU、CUDA 和 PyTorch 优化模型训练和推理工作负载*，Chris Fregly 著（O'Reilly Media, 2025）：这本全新的书专注于构建高性能系统。

AI 行业发展迅速，新模型、研究和实现不断推出。我和我的同事在 Baseten 博客上发布我们的最新工作，你可以访问 https://www.baseten.com/blog。

本附录提供了一份论文、文档、书籍和博客列表，以进一步支持你作为推理工程师的下一步。资源按主题组织，并在各部分内按标题字母顺序排列。

## 架构

“注意力就是你所需要的”，Ashish Vaswani 等人撰写（神经信息处理系统会议，2017 年），https://arxiv.org/abs/1706.03762

![](img/33add9f32208616fd06537275917082d_235_0.png)

“BERT：用于语言理解的深度双向 Transformer 预训练”，Jacob Devlin 等人撰写（计算语言学协会北美分会，2019 年），https://arxiv.org/abs/1810.04805

![](img/33add9f32208616fd06537275917082d_235_1.png)

“BLIP-2：使用冻结图像编码器和大型语言模型引导语言-图像预训练”，Junnan Li 等人撰写（国际机器学习会议，2023 年），https://arxiv.org/abs/2301.12597

![](img/33add9f32208616fd06537275917082d_235_2.png)

*深度学习*，Ian Goodfellow、Yoshua Bengio 和 Aaron Courville 撰写（MIT 出版社，2016 年），https://www.deeplearningbook.org/

![](img/33add9f32208616fd06537275917082d_235_3.png)

*使用 Python 进行深度学习（第 2 版）*，François Chollet 撰写（Manning, 2021 年），https://www.manning.com/books/deep-learning-with-python-second-edition

![](img/33add9f32208616fd06537275917082d_235_4.png)

“去噪扩散概率模型”，Jonathan Ho 等人撰写（ArXiv abs/2006.11239, 2020 年），https://arxiv.org/abs/2006.11239

![](img/33add9f32208616fd06537275917082d_235_5.png)





- "DiT：可扩展的Transformer扩散模型," by William Peebles 和 Saining Xie (国际计算机视觉大会 (ICCV), 2022), https://arxiv.org/abs/2212.09748

![](img/33add9f32208616fd06537275917082d_236_0.png)

- "FlashAttention：具有IO感知的快速且内存高效的精确注意力," by Tri Dao 等 (ArXiv abs/2205.14135, 2022), https://arxiv.org/abs/2205.14135

![](img/33add9f32208616fd06537275917082d_236_1.png)

- "FlashAttention-2：具有更好并行性和工作划分的更快注意力," by Tri Dao (ArXiv abs/2307.08691, 2023), https://arxiv.org/abs/2307.08691

![](img/33add9f32208616fd06537275917082d_236_2.png)

- "FlashAttention-3：具有异步性和低精度的快速准确注意力," by Jay Shah 等 (ArXiv abs/2407.08608, 2024), https://arxiv.org/abs/2407.08608

![](img/33add9f32208616fd06537275917082d_236_3.png)

- Flash-Attention-4, by Tri Dao (Dao AI研究实验室, 2025), https://github.com/Dao-AILab/flash-attention

![](img/33add9f32208616fd06537275917082d_236_4.png)

- "Imagen Video：基于扩散模型的高清视频生成," by Jonathan Ho 等 (ArXiv abs/2210.02303, 2022), https://arxiv.org/abs/2210.02303

![](img/33add9f32208616fd06537275917082d_236_5.png)

- "语言模型是少样本学习者," by Tom Brown 等 (ArXiv abs/2005.14165), https://arxiv.org/abs/2005.14165

![](img/33add9f32208616fd06537275917082d_237_0.png)

- "从自然语言监督中学习可迁移的视觉模型," by Alec Radford 等 (国际机器学习会议, 2021), https://arxiv.org/abs/2103.00020

![](img/33add9f32208616fd06537275917082d_237_1.png)

- "Longformer：长文档Transformer," by Iz Beltagy 等 (ArXiv abs/2004.05150, 2020), https://arxiv.org/abs/2004.05150

![](img/33add9f32208616fd06537275917082d_237_2.png)

- "Mamba：基于选择性状态空间的线性时间序列建模," by Albert Gu 和 Tri Dao (ArXiv abs/2312.00752, 2023), https://arxiv.org/abs/2312.00752

![](img/33add9f32208616fd06537275917082d_237_3.png)

- "套娃表示学习," by Aditya Kusupati 等 (神经信息处理系统, 2022), https://arxiv.org/abs/2205.13147

![](img/33add9f32208616fd06537275917082d_237_4.png)

- "惊人的大型神经网络：稀疏门控专家混合层," by Noam Shazeer 等 (ArXiv abs/1701.06538, 2017), https://arxiv.org/abs/1701.06538

![](img/33add9f32208616fd06537275917082d_237_5.png)

- "Reformer：高效Transformer," by Nikita Kitaev 等 (ArXiv abs/2001.04451, 2020), https://arxiv.org/abs/2001.04451

![](img/33add9f32208616fd06537275917082d_238_0.png)

- "基于大规模弱监督的强健语音识别," by Alec Radford 等 (国际机器学习会议, 2022), https://arxiv.org/abs/2212.04356

![](img/33add9f32208616fd06537275917082d_238_1.png)

- "RoFormer：具有旋转位置嵌入的增强Transformer," by 苏剑林 等 (ArXiv abs/2104.09864, 2021), https://arxiv.org/abs/2104.09864

![](img/33add9f32208616fd06537275917082d_238_2.png)

- "SDXL：改进高分辨率图像合成的潜在扩散模型," by Dustin Podell 等 (ArXiv abs/2307.01952, 2023), https://arxiv.org/abs/2307.01952

![](img/33add9f32208616fd06537275917082d_238_3.png)

- "分割任何东西," by Alexander Kirillov 等 (2023 IEEE/CVF国际计算机视觉大会 (ICCV), 2023), https://arxiv.org/abs/2304.02643

![](img/33add9f32208616fd06537275917082d_238_4.png)

- "Sentence-BERT：使用暹罗BERT网络的句子嵌入," by Nils Reimers 和 Iryna Gurevych (ArXiv abs/1908.10084, 2019), https://arxiv.org/abs/1908.10084

![](img/33add9f32208616fd06537275917082d_238_5.png)

- “Llama 3 模型群,” by Aaron Grattafiori 等 (ArXiv 2407.21783, 2024), https://arxiv.org/abs/2407.21783

![](img/33add9f32208616fd06537275917082d_239_0.png)

- “视频扩散模型,” by Jonathan Ho 等 (ArXiv abs/2204.03458, 2022), https://arxiv.org/abs/2204.03458

![](img/33add9f32208616fd06537275917082d_239_1.png)

- “视觉指令微调,” by 刘昊天 等 (ArXiv abs/2304.08485, 2023), https://arxiv.org/abs/2304.08485

![](img/33add9f32208616fd06537275917082d_239_2.png)

## 开发者工具

- BitsAndBytes by bitsandbytes-foundation, https://github.com/TimDettmers/bitsandbytes

![](img/33add9f32208616fd06537275917082d_240_0.png)

- ComfyUI by comfyanonymous, https://github.com/comfyanonymous/ComfyUI

![](img/33add9f32208616fd06537275917082d_240_1.png)

- “CUDA by Example：通用GPU编程入门,” by Jason Sanders 和 Edward Kandrot (NVIDIA开发者, 2025), https://developer.nvidia.com/cuda-example

![](img/33add9f32208616fd06537275917082d_240_2.png)

- “CUDA C++ 编程指南 发行版 13.0,” by NVIDIA (2025), https://docs.nvidia.com/cuda/cuda-c-programming-guide/

![](img/33add9f32208616fd06537275917082d_240_3.png)

- “CUDA cuBLAS 发行版 13.0,” by NVIDIA (2025), https://docs.nvidia.com/cuda/cublas/

![](img/33add9f32208616fd06537275917082d_240_4.png)

- CUTLASS by NVIDIA, https://github.com/NVIDIA/cutlass

![](img/33add9f32208616fd06537275917082d_240_5.png)

- DeepGEMM by DeepSeek-ai, https://github.com/deepseek-ai/DeepGEMM

![](img/33add9f32208616fd06537275917082d_241_0.png)

- Hugging Face Diffusers by Hugging Face, https://huggingface.co/docs/diffusers/index

![](img/33add9f32208616fd06537275917082d_241_1.png)

- LMCache by LMCache Project, https://github.com/LMCache/LMCache

![](img/33add9f32208616fd06537275917082d_241_2.png)

- "NVIDIA Dynamo 文档," by NVIDIA (2025), https://docs.nvidia.com/dynamo/latest/index.html

![](img/33add9f32208616fd06537275917082d_241_3.png)

- NVIDIA Nsight Systems by NVIDIA, https://developer.nvidia.com/nsight-systems

![](img/33add9f32208616fd06537275917082d_241_4.png)

- NVIDIA Triton 推理服务器 by NVIDIA, https://github.com/triton-inference-server/server

![](img/33add9f32208616fd06537275917082d_241_5.png)

- ONNX Runtime by Microsoft, https://onnxruntime.ai/

![](img/33add9f32208616fd06537275917082d_242_0.png)

- "PyTorch 性能调优指南," by Szymon Migacz (PyTorch 基金会, 2020), https://pytorch.org/tutorials/recipes/recipes/tuning_guide.html

![](img/33add9f32208616fd06537275917082d_242_1.png)

- "PyTorch 分析器," by Shivam Raikundalia (PyTorch 基金会, 2021), https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html

![](img/33add9f32208616fd06537275917082d_242_2.png)

- SGLang Project by LMSYS Org, https://github.com/sgl-project/sglang

![](img/33add9f32208616fd06537275917082d_242_3.png)

- "TensorRT 文档," by NVIDIA (2025), https://docs.nvidia.com/deeplearning/tensorrt/

![](img/33add9f32208616fd06537275917082d_242_4.png)

- TensorRT-LLM by NVIDIA, https://github.com/NVIDIA/TensorRT-LLM

![](img/33add9f32208616fd06537275917082d_242_5.png)

- Transformers by Hugging Face, https://huggingface.co/docs/transformers/index

![](img/33add9f32208616fd06537275917082d_243_0.png)

- vLLM Project by The Linux Foundation, https://github.com/vllm-project/vllm

![](img/33add9f32208616fd06537275917082d_243_1.png)

## 前沿开放模型

- *DeepSeek*, by DeepSeek AI, https://huggingface.co/deepseek-ai

![](img/33add9f32208616fd06537275917082d_244_0.png)

- *FLUX*, by 黑森林实验室, https://huggingface.co/black-forest-labs

![](img/33add9f32208616fd06537275917082d_244_1.png)

- *Gemma*, by Google, https://huggingface.co/google

![](img/33add9f32208616fd06537275917082d_244_2.png)

- *GLM*, by Z.ai, https://huggingface.co/zai-org

![](img/33add9f32208616fd06537275917082d_244_3.png)

- *GPT OSS*, by OpenAI, https://huggingface.co/openai

![](img/33add9f32208616fd06537275917082d_244_4.png)

- *Kimi*, by Moonshot AI, https://huggingface.co/moonshotai

![](img/33add9f32208616fd06537275917082d_244_5.png)

- Llama, by Meta Llama, https://huggingface.co/meta-llama

![](img/33add9f32208616fd06537275917082d_245_0.png)

- MiniMax, by MiniMax AI, https://huggingface.co/MiniMaxAI

![](img/33add9f32208616fd06537275917082d_245_1.png)

- Mistral, by Mistral AI, https://huggingface.co/mistralai

![](img/33add9f32208616fd06537275917082d_245_2.png)

- Nemotron, by NVIDIA, https://huggingface.co/nvidia

![](img/33add9f32208616fd06537275917082d_245_3.png)

- Orpheus, by Canopy Labs, https://huggingface.co/canopy-labs

![](img/33add9f32208616fd06537275917082d_245_4.png)

- Qwen, by Alibaba Qwen, https://huggingface.co/Qwen

![](img/33add9f32208616fd06537275917082d_245_5.png)


Wan，由 Wan-AI 开发，https://huggingface.co/Wan-AI

![](img/33add9f32208616fd06537275917082d_246_0.png)

Whisper，由 OpenAI 开发，https://huggingface.co/openai

![](img/33add9f32208616fd06537275917082d_246_1.png)

## GPU 基础设施

- *设计数据密集型应用*，由 Martin Kleppmann 著 (O'Reilly Media, 2017) https://dataintensive.net/

![](img/33add9f32208616fd06537275917082d_247_0.png)

- Grace Hopper / Grace Blackwell 系统，由 NVIDIA 提供，https://www.nvidia.com/en-us/data-center/grace-cpu/

![](img/33add9f32208616fd06537275917082d_247_1.png)

- *GPU 术语表*，由 Frye 等人撰写 (Modal, 2025), https://modal.com/gpu-glossary

![](img/33add9f32208616fd06537275917082d_247_2.png)

- *InfiniBand*，由 NVIDIA 提供，https://www.nvidia.com/en-us/networking/products/infiniband/

![](img/33add9f32208616fd06537275917082d_247_3.png)

- *Kubernetes 文档*，由 Kubernetes 作者编写 (Linux 基金会, 2025), https://kubernetes.io/docs/home/

![](img/33add9f32208616fd06537275917082d_247_4.png)

- NVIDIA Blackwell 架构技术简报：构建于 AI 推理时代，(NVIDIA, 2025), https://resources.nvidia.com/en-us-blackwell-architecture?ncid=no-ncid

![](img/33add9f32208616fd06537275917082d_248_0.png)

- NVIDIA H100 Tensor Core GPU 架构：面向数据中心的卓越性能、可扩展性和安全性，(NVIDIA, 2023), https://resources.nvidia.com/en-us-hopper-architecture/nvidia-h100-tensor-c

![](img/33add9f32208616fd06537275917082d_248_1.png)

- "NVIDIA Tesla：统一图形和计算架构"，由 E. Lindholm 等人撰写 (IEEE Micro, 2008 年 3 月–4 月), https://ieeexplore.ieee.org/document/4523358

![](img/33add9f32208616fd06537275917082d_248_2.png)

- NVLink / NVSwitch，由 NVIDIA 提供，https://www.nvidia.com/en-us/data-center/nvlink/

![](img/33add9f32208616fd06537275917082d_248_3.png)

- 大规模并行处理器编程：实践方法，由 Wen-mei Hwu、David Kirk、Izzat El Hajj 著 (Morgan Kaufmann, 2022), https://www.goodreads.com/work/editions/10244675-programming-massively-parallel-processors-a-hands-on-approach

![](img/33add9f32208616fd06537275917082d_248_4.png)

- SemiAnalysis，由 Dylan Patel 撰写 (SemiAnalysis, 2025), https://semiaianalysis.com/

![](img/33add9f32208616fd06537275917082d_248_5.png)

- 站点可靠性工程：Google 如何运行生产服务，由 Betsy Beyer 等人编辑 (O'Reilly Media, 2017), https://sre.google/books/

![](img/33add9f32208616fd06537275917082d_249_0.png)

## 推理优化研究

- "对抗扩散蒸馏"，由 Axel Sauer 等人撰写 (欧洲计算机视觉会议, 2023), https://arxiv.org/abs/2311.17042

![](img/33add9f32208616fd06537275917082d_250_0.png)

- "短训长测：带线性偏置的注意力支持输入长度外推"，由 Ofir Press、Noah Smith 和 Mike Lewis 撰写 (ArXiv abs/2108.12409, 2021), https://arxiv.org/abs/2108.12409

![](img/33add9f32208616fd06537275917082d_250_1.png)

- "AWQ：面向 LLM 压缩和加速的感知激活权重量化"，由 Song Han 撰写 (MIT, 2024), https://github.com/mit-han-lab/llm-awq

![](img/33add9f32208616fd06537275917082d_250_2.png)

- Cache-DIT，由 唯品会 提供，https://github.com/vipshop/cache-dit

![](img/33add9f32208616fd06537275917082d_250_3.png)

- "CacheBlend：面向 RAG 的基于缓存知识融合的快速大语言模型服务"，由 Jiayi Yao 等人撰写 (第二十届欧洲计算机系统会议论文集, 2024), https://arxiv.org/abs/2405.16444

![](img/33add9f32208616fd06537275917082d_250_4.png)

- "向文本生成图像扩散模型添加条件控制"，由 Lymin Zhang 等人撰写 (国际计算机视觉会议, 2023), https://arxiv.org/abs/2302.05543

![](img/33add9f32208616fd06537275917082d_251_0.png)

- "超越喧嚣：关于推理拆分的务实视角"，由 Tiyasa Mitra 等人撰写 (ArXiv abs/2506.05508, 2025), https://arxiv.org/abs/2506.05508

![](img/33add9f32208616fd06537275917082d_251_1.png)

- "使用前瞻解码打破 LLM 推理的顺序依赖"，由 Yichao Fu 等人撰写 (ArXiv abs/2402.02057, 2024), https://arxiv.org/abs/2402.02057

![](img/33add9f32208616fd06537275917082d_251_2.png)

- "EAGLE：推测采样需要重新思考特征不确定性"，由 Yuhui Li 等人撰写 (ArXiv abs/2401.15077, 2024), https://arxiv.org/abs/2401.15077

![](img/33add9f32208616fd06537275917082d_251_3.png)

- "EAGLE-2：基于动态草稿树的语言模型更快推理"，由 Yuhui Li 等人撰写 (自然语言处理经验方法会议, 2024), https://arxiv.org/abs/2406.16858

![](img/33add9f32208616fd06537275917082d_251_4.png)

- "EAGLE-3：通过训练时测试扩大大语言模型推理加速规模"，由 Yuhui Li 等人撰写 (ArXiv abs/2503.01840, 2025), https://arxiv.org/abs/2503.01840

![](img/33add9f32208616fd06537275917082d_251_5.png)

- "FlashInfer：面向 LLM 推理服务的高效可定制注意力引擎"，由 Ye 等人撰写 (ArXiv abs/2501.01005, 2025), https://arxiv.org/abs/2501.01005

![](img/33add9f32208616fd06537275917082d_252_0.png)

- "GPTQ：生成式预训练 Transformer 的精确训练后量化"，由 Elias Frantar 撰写 (ArXiv abs/2210.17323, 2022), https://arxiv.org/abs/2210.17323

![](img/33add9f32208616fd06537275917082d_252_1.png)

- "基于潜在扩散模型的高分辨率图像合成"，由 Robin Rombach 等人撰写 (计算机视觉与模式识别会议 (CVPR), 2021), https://arxiv.org/abs/2112.10752

![](img/33add9f32208616fd06537275917082d_252_2.png)

- "潜在一致性模型：使用少步推理合成高分辨率图像"，由 Simian Luo 撰写 (ArXiv abs/2310.04378, 2023), https://arxiv.org/abs/2310.04378

![](img/33add9f32208616fd06537275917082d_252_3.png)

- "LLM.int8()：大规模 Transformer 的 8 位矩阵乘法"，由 Tim Dettmers 等人撰写 (ArXiv abs/2208.07339, 2022), https://arxiv.org/abs/2208.07339

![](img/33add9f32208616fd06537275917082d_252_4.png)

- "Medusa：带有多个解码头的简单 LLM 推理加速框架"，由 Tianle Cai 等人撰写 (ArXiv abs/2401.10774, 2024), https://arxiv.org/abs/2401.10774

![](img/33add9f32208616fd06537275917082d_252_5.png)

- "Megatron-LM：使用模型并行训练多亿参数语言模型"，由 Mohammad Shoeybi 等人撰写 (ArXiv abs/1909.08053, 2019), https://arxiv.org/abs/1909.08053

![](img/33add9f32208616fd06537275917082d_253_0.png)

- "基于 PagedAttention 的大语言模型服务高效内存管理"，由 Woosuk Kwon 等人撰写 (第 29 次操作系统原理研讨会论文集, 2023), https://arxiv.org/abs/2309.06180

![](img/33add9f32208616fd06537275917082d_253_1.png)

- "基于推测解码的 Transformer 快速推理"，由 Yaniv Leviathan 等人撰写 (国际机器学习会议, 2022), https://arxiv.org/abs/2211.17192

![](img/33add9f32208616fd06537275917082d_253_2.png)

- "面向近乎无限上下文的分块 Transformer 环形注意力"，由 Hao Lin 等人撰写 (ArXiv abs/2310.01889, 2023), https://arxiv.org/abs/2310.01889

![](img/33add9f32208616fd06537275917082d_253_3.png)

- "SageAttention：面向即插即用推理加速的精确 8 位注意力"，由 Jintao Zhang 等人撰写 (ArXiv abs/2410.02367, 2024), https://arxiv.org/abs/2410.02367

![](img/33add9f32208616fd06537275917082d_253_4.png)

- 序列/上下文并行，由 Megatron-LM 为 NVIDIA 提供 https://github.com/NVIDIA/Megatron-LM

![](img/33add9f32208616fd06537275917082d_253_5.png)

- SmoothQuant，由 Song Han (MIT) 提供，https://github.com/mit-han-lab/smoothquant

![](img/33add9f32208616fd06537275917082d_254_0.png)

- "SparseGPT：大规模语言模型可一次性精确剪枝"，由 Elias Frantar 和 Dan Alistarh 撰写 (ArXiv abs/2301.00774, 2023), https://arxiv.org/abs/2301.00774

![](img/33add9f32208616fd06537275917082d_254_1.png)

- "SpecVLM：视觉语言模型中的快速推测解码"，由 Haiduo Huang 等人撰写 (ArXiv abs/2509.11815, 2025), https://arxiv.org/abs/2509.11815

![](img/33add9f32208616fd06537275917082d_254_2.png)

- "TeaCache：通过张量分解实现高效 KV 缓存压缩"，由 Feng Lu 等人撰写 (阿里巴巴通义视觉智能实验室, ArXiv abs/2411.19108, 2025), https://github.com/ali-vilab/TeaCache

![](img/33add9f32208616fd06537275917082d_254_3.png)



## 智能评估

- ARC AGI 奖，Greg Kamradt（2025），https://arcprize.org/
  ![](img/33add9f32208616fd06537275917082d_255_0.png)

- 《AI 工程师评估：系统地衡量和改进 AI 应用》，Shreya Shankar 和 Hamel Husain 著（O'Reilly Media，即将出版 2026），https://www.oreilly.com/library/view/evals-for-ai/978341660717/
  ![](img/33add9f32208616fd06537275917082d_255_1.png)

- 《小学数学：训练验证器解决数学应用题》，Karl Cobbe 和 Vineet Kosaraju 著（ArXiv abs/2110.14168，2021），https://github.com/openai/grade-school-math
  ![](img/33add9f32208616fd06537275917082d_255_2.png)

- "如何将 Qwen3 微调至 GPT-4o 水平性能"，Greg Schoeninger 著（Fine-Tune Fridays，Oxen AI，2025），https://ghost.oxen.ai/how-to-fine-tune-qwen3-to-gpt-4o-level-performance/
  ![](img/33add9f32208616fd06537275917082d_255_3.png)

- "人类最后的考试"，Long Phan 等人（AI 安全中心和 Scale AI，ArXiv abs/2501.14249，2025），https://www.lastexam.ai/
  ![](img/33add9f32208616fd06537275917082d_255_4.png)

- "HumanEval：评估在代码上训练的大型语言模型"，Michelle Pokrass、Qiming Yuan 和 Yichen Xu（OpenAI，2021），https://github.com/openai/human-eval
  ![](img/33add9f32208616fd06537275917082d_255_5.png)

- "MMLU：衡量大规模多任务语言理解"，Dan Hendrycks 等人（国际学习表征会议 (ICLR) 论文集，2021），https://github.com/hendrycks/test
  ![](img/33add9f32208616fd06537275917082d_256_0.png)

- "MTEB：大规模文本嵌入基准"，Niklas Muennighoff 等人（计算语言学协会欧洲分会会议，2022），https://arxiv.org/abs/2210.07316
  ![](img/33add9f32208616fd06537275917082d_256_1.png)

- "SWE-Bench：语言模型能否解决现实世界的 GitHub 问题"，Carlos Jimenez 等人（国际学习表征会议 (ICLR) 论文集，2024），https://www.swebench.com/
  ![](img/33add9f32208616fd06537275917082d_256_2.png)

# 致谢

这本书之所以能够出版，要归功于那些早期投资于我、却没有成功保证的人。感谢 Mike Bildeau 和 Dannie Herzberg，在我本该处理十几项其他优先事项时，他们批准了这个项目。更要感谢 Tuhin Srivastava、Amir Haghighat、Phil Howes、Pankaj Gupta 和 Emmilisese von Avis，四年前他们雇佣了我，尽管我当时在这个职位上没有正式经验。致 Megha，感谢你的一切。还有我的家人，他们一辈子都在押注我。

感谢众多审阅者帮助我使本书尽可能准确和精确：Raymond Cano、Tianshu Cheng、Tri Dao、Michael Feil、William Gao、Pankaj Gupta、Amir Haghighat、Mahmoud Hassan、Nidhi Hiremath、Phil Howes、Tyron Jung、Kaz Kato、Madison Kanna、Alex Ker、Harry Kim、Colin McGrath、Deepak Nagaraj、Eskil Olsen、Ed Shrager、Aaryam Sharma 和 Joey Zwicker。如有任何残留错误，均由我本人承担全部责任。

感谢 Robin Bourjailly 对本书的编辑，以及对我几乎所写的所有其他作品的编辑。

感谢 Luke de Hass 负责封面和内页插图，感谢 Aaron Relph 提供设计指导，感谢 Javier Crocco 负责内页插图，感谢 Raúl López 提供额外设计协助。

感谢本书中提及的开放模型背后的众多研究人员、开源库贡献者以及论文作者。你们是我们站立其上的巨人。

最后，感谢你，读者，没有你，我只不过是在创造非常精巧的训练数据。
