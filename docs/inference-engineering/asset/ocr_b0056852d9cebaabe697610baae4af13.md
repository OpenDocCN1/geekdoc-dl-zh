![](bbox=[0.24, 0.11, 0.91, 0.41])

Figure 2.13: A roofline chart shows the switch from memory to compute bottleneck based on arithmetic intensity.

Plotting against the roofline model reveals if the algorithm is:

+   • **Compute bound**: When the arithmetic intensity is higher than the hardware's ops:byte ratio and hits the horizontal performance ceiling, it's compute bound.
+   
+   • **Memory bound**: When the arithmetic intensity is lower than the hardware's ops:byte ratio and hits the diagonal bandwidth ceiling, it's memory bound.

To find a bottleneck, look at arithmetic intensity for the most expensive calculations in a system. For inference, one such calculation is attention.

# 2.4.2 LLM Inference Bottlenecks

LLM inference has two phases:

+   • **Prefill**: Determines the time to first token (TTFT) and is compute-bound.
+   
+   • **Decode**: Determines the tokens per second (TPS) and is memory-bound.