![](bbox=[0.19, 0.12, 0.85, 0.56])

Figure 0.1: A complete inference stack includes both runtime and infrastructure optimizations.

The runtime layer is responsible for ensuring that an individual model running on a GPU (or across several GPUs in a single instance) is running as performantly and efficiently as possible.

This layer depends on a sophisticated software stack, from CUDA to PyTorch to inference engines like vLLM, SGLang, and TensorRT-LLM. Low-level optimization is important, with kernels like FlashAttention delivering significant performance gains.

The runtime layer relies on a number of model performance techniques that apply new research to the unique challenges of inference on generative AI models: