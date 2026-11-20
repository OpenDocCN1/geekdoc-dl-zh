
## CHAPTER 5

## Techniques

One of the coolest parts about working in inference engineering is that unlike many industries where new academic research takes years or decades to be adopted by industry, techniques from new papers are live in production within months or even weeks.

There is a gap to cross between research and production, and some of the most visible inference engineering work in the industry comes from bridging that gap.

A core principle of inference engineering is that the more constraints you can introduce in your inference system, the better performance you'll achieve. This principle continues to apply throughout this chapter, with techniques like disaggregation, which allows you to constrain individual engines to prefill and decode.

With these model performance techniques, there's a new principle to keep in mind: the more traffic you have, the more performance optimizations you can make (while keeping unit economics reasonable). Higher model parallelism across more GPUs, KV-aware routing, and dynamic disaggregation only make sense when you have a large number of GPUs, often multiple nodes, serving the same model with vertical scale and horizontal replication.

Real-world traffic defies constraints. But with volume, you can adapt your systems over time to match the changing nature of usage. Tuning the parameters of inference engines, speculation algorithms, and model servers isn't a one-time task. Instead, either through iterative deployments or dynamic runtime adjustments, you can continuously improve the performance of your inference system.

Finding the right combination of techniques and configurations takes patient experimentation. I remember an internal hackathon during which one of Baseten's inference engineers was working on an autocomplete model for code and ended up trying 77 different configurations via a hand-written script before finding a non-obvious solution that doubled TPS for a customer's model.

To make inference optimization even more complex, sometimes techniques are symbiotic and sometimes they are incompatible. For example, quantizing the KV cache alleviates a bottleneck in disaggregation, but increasing batch sizing reduces the compute available for speculation. An inference engineer's goal is always to create a balanced set of optimizations that delivers more than the sum of its parts.

This chapter introduces five key categories of applied research for inference acceleration: quantization, speculation, caching, parallelism, and disaggregation. In each section, pay special attention to the recommended circumstances for using each technique and the potential bottlenecks or tradeoffs each introduces.

### 5.1 Quantization

Quantization improves latency (both TTFT and TPS), increases system throughput, and opens up headroom for other optimizations like disaggregation, speculation, and prefix caching to be even more effective. But when it goes wrong, quantization can materially reduce the model's output quality.

Models are trained with weights, activations, and other components represented in a certain native number format. Usually, this is BF16 or FP16, though 8-bit and 4-bit native precisions are becoming more popular in training.

Post-training quantization works by changing those model weights and other values from their native number format to a lower-precision format. Cutting precision in half improves performance in both phases of inference:

- **Prefill:** Compute-bound prefill now runs on lower-precision Tensor Cores with twice the FLOPS.
- **Decode:** Memory-bound decode now loads half as much data per value, effectively doubling memory bandwidth.

Working with quantized data does introduce overhead, so it's not linearly twice as fast to go from 16 to 8 bits. In practice, quantization down a single level of precision generally offers 30 to 50 percent better performance for LLMs.

The catch with quantization is that it runs the risk of reducing the model's output quality. Quantization has the potential to introduce precision errors throughout the calculations that power inference.

Precision errors compound over time. Consider what happens when you square and cube different precisions of Pi:

| Pi precision | Pi squared | Pi cubed |
|---|---|---|
| 3.14159 | 9.869588 | 31.006198 |
| 3.14 | 9.8596 | 30.959144 |
| 3 | 9 | 27 |

Most of the work in quantization is around both preventing precision errors and minimizing their impact on the final model output.

### 5.1.1 Number Formats

Quantization introduces a new collection of essential terms and abbreviations. The most important ones to know are the common number formats:

| Name | Abbr | First architecture |
|---|---|---|
| 64-bit Floating Point | FP64 | Fermi (2010) |
| 32-bit Floating Point | FP32 | Kepler (2012) |
| 16-bit Floating Point | FP16 | Pascal (2016) |
| Brain Floating Point 16 | BF16 | Ampere (2020) |
| 8-bit Floating Point | FP8 | Hopper (2022) |
| Mixed-Precision FP8 | MXFP8 | Blackwell (2024) |
| 8-bit Integer | INT8 | Pascal (2016) |
| 6-bit Floating Point | FP6 | Blackwell (2024, experimental) |
| 4-bit Floating Point | FP4 | Blackwell (2024) |
| Mixed-Precision FP4 | MXFP4 | Blackwell (2024) |
| NVIDIA FP4 | NVFP4 | Blackwell (2024, proprietary) |
| 4-bit Integer | INT4 | Turing (2018) |

The largest number format, FP64 or "double precision," is only used for high-precision scientific computing, not AI training or inference. FP32 is sometimes used for training, but almost never for inference. FP6 is more experimental at the time of publication, though AMD GPUs are rapidly adopting the format.

That leaves 16, 8, and 4-bit precisions as the primary formats for inference. Number formats have a:

- Precision: The number of bits used to express a single value in the format. For example, FP16 uses 16 bits.
- Type: Whether these bits are interpreted to represent an integer (no decimal) or a floating-point number (a decimal).
- Scale factor: A multiplier used to map values from a low-precision format back to the higher-precision format.

Together, these attributes determine the two factors behind how well a number format represents values used in inference:

- Dynamic range: The difference between the lowest and highest value that can be represented in the format.
- Granularity: The number of parameters or other values that are quantized along a single scale factor.

Dynamic range is essential to low-precision inference without quality loss. 16 bits can represent 65,536 distinct values, while 8 bits can only represent 256 different values. The dynamic range is the distribution of these values – the difference between the smallest and largest available value.

Dynamic range explains why floating-point formats are better than integer formats for inference. Floating-point formats have three properties:

- Sign: A single bit that represents whether the number is positive or negative.
- Exponent: A set of bits that, taken together, represent an exponent factor.
- Mantissa: A set of bits that, taken together, represent the base value multiplied by two to the exponent.

An FP8 number in a E4M3 data format means it has a 4-bit exponent and a 3-bit mantissa, with the remaining bit for the sign. Integer formats only have sign and value bits.

| Format | Representation |
|---|---|
| FP16 | Sign, Exponent, Mantissa |
| FP8 | Sign, Exponent, Mantissa |
| INT8 | Sign, Value |
| FP4 | Sign, Exponent, Mantissa |
| INT4 | Sign, Value |

Figure 5.1: Floating-point number formats have both exponent and mantissa bits along with the sign bit.

The exponent in floating-point numbers gives it a higher dynamic range, meaning it can better express very large and very small numbers. This is important because outlier values are significant in inference, and floating-point number formats better represent outliers after quantization.

Within floating-point formats, there are multiple options at each precision, like FP4, MXFP4, and NVFP4. These formats differ in granularity, or the number of values that are quantized by a single scale factor.

Quantization can be applied at the:

- Tensor level: Calculate a single scale factor for the entire QKV tensor.
- Channel level: Calculate a different scale factor for each feature vector within the tensor.
- Block level: Within each feature vector, divide the vector into blocks of N values and calculate a scale factor for each block.
