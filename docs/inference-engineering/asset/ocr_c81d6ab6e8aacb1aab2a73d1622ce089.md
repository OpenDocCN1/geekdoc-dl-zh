![](bbox=[0.246, 0.102, 0.906, 0.38])

Figure 5.17: Disaggregation assigns prefill workers to generate the first token and decode workers to generate subsequent tokens.

+   1. If it is, the decode engine handles prefill locally, skipping disaggregation.
+   2. If it is not, the decode engine transfers the request to the prefill engine for disaggregated serving.

Conditional disaggregation is better for real-world traffic.

Another benefit of disaggregation is that with separate prefill and decode engines, you can optimize each engine individually and the system as a whole. For example, the compute-bound prefill engine requires a lower TP than the memory-bound decode engine.

# 5.5.2 When to Use Disaggregation

Disaggregation is very powerful but requires multiple GPUs and extra engineering work. You should reach for disaggregation only when:

+   1. You are serving a large volume of traffic, starting at one hundred million to one billion tokens per day depending on model size.
+   2. You are serving a larger model, at least a hundred billion parameters.
+   3. Your traffic is prefill-heavy with long input sequences.