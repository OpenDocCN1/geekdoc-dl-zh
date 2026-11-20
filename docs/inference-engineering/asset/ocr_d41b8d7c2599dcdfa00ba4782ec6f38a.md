TensorRT-LLM V1 was released in the summer of 2025. Deployments of the previous major version are still common – always be sure to check which version you are using.

TensorRT-LLM achieves the best performance in large part because it has access to kernels written by NVIDIA engineers, including some closed-source kernels. These handwritten and manually fused kernels offer excellent support for the latest hardware architectures like Hopper and Blackwell and for NVIDIA-specific number formats like NVFP4.

TensorRT-LLM offers a robust implementation of in-flight batching (token-level continuous batching), which helps with throughput. It also supports just about every model performance optimization setting you could ask for, including quantization, speculation algorithms, prefix caching, chunked prefill, flexible parallelism, and disaggregation.

With V1, TensorRT-LLM introduces a developer experience that looks a lot like vLLM and SGLang. However, in addition to flag arguments on the `trtllm-serve` command, it expects a `config.yaml` file for deeper customization.

```
trtllm-serve deepseek-ai/DeepSeek-R1-0528
--host 0.0.0.0
--port 8000
--backend pytorch
--max_batch_size 1024
--max_num_tokens 3200
--max_seq_len 2048
--kv_cache_free_gpu_memory_fraction 0.8
--tp_size 8
--ep_size 8
--trust_remote_code
--extra_llm_api_options ${EXTRA_LLM_API_FILE}
```

Figure 4.6: TensorRT-LLM inference example on eight GPUs.

The best way to install TensorRT-LLM is by running it via one of NVIDIA’s official Docker containers