**Mixture of Experts (MoE)**: A model architecture where linear layers of weights are separated into sparse experts. A router activates a subset of experts for each forward pass.

**Model parallelism (overview)**: Splitting work across GPUs via Tensor, Expert, or Pipeline Parallelism. Parallelism strategy depends on model size, topology, and latency versus throughput goals.

**Multi-cloud capacity management**: A global scheduler placing workloads across providers and regions.

**Multi-Instance GPU (MIG)**: A capability in larger Ampere, Hopper, Blackwell, and Rubin GPUs where the GPU can be carved into up to eight slices of memory and seven slices of compute.

**Multi-node inference**: Scaling across two or mode nodes using InfiniBand when one node of eight GPUs doesn't have enough VRAM for weights, activations, and KV cache. Requires appropriate parallelism strategies, either PP or EP between as TP uses too much all-to-all communication for InfiniBand.

**Neocloud**: Specialized cloud service providers focused on GPUs like Coreweave and Nebius.

**Neural audio codec**: A learned encoder that compresses audio into tokens and paired decoder that turns tokens back into audio.

**NIM**: A pre-packaged, containerized microservice for a specific model created by NVIDIA.

**Node**: The physical 8-GPU base unit with NVLink/NVSwitch. Multi-node adds InfiniBand between nodes.

**NVFP4**: NVIDIA’s 4-bit floating-point microscaling number format with dual scale factors and blockwise quantization with a block size of 16.

**NVIDIA Dynamo**: An open-source distributed serving platform for KV reuse, disaggregation, and multi-GPU/multi-node orchestration.