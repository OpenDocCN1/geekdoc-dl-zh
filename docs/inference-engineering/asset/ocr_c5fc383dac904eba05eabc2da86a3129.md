**Quantization-aware training:** A training technique in which quantization scales are computed and weights are optimized jointly so that the final model is already calibrated for low-precision deployment.

**Queue (request):** Holds excess traffic while autoscaling brings replicas online.

**Real-time factor (RTF):** A measurement of how quickly ASR models can transcribe audio. Transcribing an hour of audio in six seconds is an RTF of 600.

**Retrieval-augmented generation (RAG):** A common application pattern that fetches additional context for the LLM beyond the prompt.

**Ring attention:** A Context Parallelism mechanism in which GPUs pass partial attention results in a ring. Reduces all-to-all pressure for very large contexts.

**Roofline model:** Plots arithmetic intensity with bandwidth and compute ceilings, creating a visual guide on whether to optimize memory or compute.

**Rotary positional embeddings (RoPE):** A positional encoding scheme that encodes positions as learned rotations, improving long-context extrapolation at the cost of higher memory demands for attention during inference.

**Routing (inference):** Placing requests on replicas based on load, KV cache, available LoRAs, and sequence shapes to improve speed and utilization.

**Rubin (architecture):** Next NVIDIA generation (2026) introducing HBM4 and CPX for compute-bound workloads.

**Sampling (decode):** The process of selecting an output token based on the generated logits. Common strategies include greedy (argmax), temperature-based sampling, top-k, and top-p (nucleus) sampling.

**Scale factor (quantization):** Multipliers used to map low-precision values to their original number formats.