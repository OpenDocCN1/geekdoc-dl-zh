**EAGLE (speculation)**: A small, purpose-built draft model trained to consume hidden states and propose multiple tokens for high acceptance rates in speculative decoding.

**Elo (quality meta-metric)**: Head-to-head win-rate style scoring to compare model quality. Useful directional signal beyond intelligence benchmarks.

**Embedding model**: Encodes text or image input into fixed-dimensional vectors for semantic similarity, used in RAG and agent memory. Modern variants often use LLM backbones and Matryoshka representations.

**Encoder**: Network that converts raw inputs into internal representations (e.g., audio features in Whisper). Paired with a decoder in encoder-decoder models.

**Evals**: Task-specific tests that mirror real-world use cases for a model, used for product-specific model intelligence testing.

**Expert Parallelism (EP)**: Shards experts of an MoE across GPUs; each GPU contains multiple full experts. Increases total throughput with low inter-GPU communication overhead.

**Few-step image generation**: Models that produce usable images in eight or fewer steps. Eighty to ninety percent faster but with noticeable quality tradeoffs; strong fit for real-time applications.

**Feynman (architecture)**: A future NVIDIA generation after Rubin. Details are limited; expect continued emphasis on low-precision and memory bandwidth.

**Fine-tuning**: Adapts a pretrained base to a domain, often enabling much smaller models to meet quality needs.

**FlashAttention**: A series of optimized attention kernels that minimize memory traffic. FlashAttention 3 is written for Hopper, FlashAttention 4 targets Blackwell.

**Floating-point data formats**: Precisions like FP16, FP8, and FP4 used in inference with high dynamic range and an exponent-mantissa structure.