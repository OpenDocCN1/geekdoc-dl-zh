better off using the extra nodes for horizontal scaling across replicas, or for disaggregated serving.

# 5.5 Disaggregation

Disaggregation combines three important ideas in inference engineering:

+   1. Prefill is a compute-bound process that determines your TTFT, while decode is a memory-bound process that determines your TPS.
+   
+   2. Specialization improves performance in everything from kernel selection to inference engine parameter tuning.
+   
+   3. You can effectively parallelize model serving over multiple GPUs, or even multiple nodes, if you can avoid bottlenecks from lower-bandwidth interconnects.

When prefill and decode run on the same node under heavy traffic, they have a higher chance of interfering with one another. Ideally, prefill uses more compute resources, while decode uses more memory, and the two can co-exist efficiently. However, with larger batches and more compute-intensive optimizations, prefill and decode start competing for resources.

# 5.5.1 How Disaggregation Works

Disaggregation, or disaggregated serving, is the idea of separating prefill and decode into separate engines on separate GPUs or nodes.

Disaggregation turns LLM inference into a three-step process:

+   1. The prefill engine takes the input sequence and generates a KV cache while computing the first token.
+   
+   2. The prefill engine sends the KV cache over the hardware interconnect to the decode engine.
+   
+   3. The decode engine computes all subsequent tokens.

In conditional disaggregation, the request is first sent to the decode engine, which checks if the input sequence is already cached or is short enough to handle locally: