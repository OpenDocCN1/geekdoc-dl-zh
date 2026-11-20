**PagedAttention**: An optimization for attention where KV blocks are stored in fixed-size pages to improve performance, especially with long context.

**PCIe (GPU form factor)**: A form factor for datacenter GPUs that uses standard PCI express slots for connection. PCIe GPUs often have lower base specs and fewer interconnect options than SXM variants of the same GPU.

**Perceived TPS**: Tokens per second observed by a single user during streaming output. This latency metric is a more specific term for what people usually mean when they say TPS.

**Pipeline Parallelism (PP)**: Splits layers into stages across GPUs. While acceptable for multi-node with dense models; PP introduces bubbles in the pipeline where some GPUs are idle while waiting for other steps to finish.

**Prefill**: The compute-bound phase of LLM inference where the input sequence is processed and the KV cache is built.

**Prefix caching**: Reuses KV for shared prefixes across requests to skip prefill. Majorily improves TTFT for code completion, multi-turn chat, and agents.

**Pretraining**: Large-scale (usually self-supervised) training on broad corpora to create a base model.

**Prompt**: The instruction to the model; for diffusion also includes a negative prompt and step/guidance parameters.

**PyTorch compile (torch.compile)**: Graph capture and kernel selection/fusion targeting a specific GPU. Cache compiled engines to cut cold-start times.

**PyTorch Profiler**: A developer tool measuring CPU and GPU time and memory per operation.

**Quantization (post-training)**: Lowering precision of weights, activations, and potentially KV cache to reduce compute and memory bandwidth demands.