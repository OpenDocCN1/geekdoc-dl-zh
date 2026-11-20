Within the transformer blocks, there are sublayers for attention, a feed-forward neural network, and normalization.

![](bbox=[0.245, 0.15, 0.905, 0.725])

Figure 2.7: Transformer block diagram, adapted from “Attention Is All You Need” (Vaswani et al., 2017).

The feed-forward neural network is a multi-layer perceptron. These linear sublayers make up the majority of the trainable weights within an LLM, while the attention sublayers are the second-largest component. Other components like normalization and activation functions are a rounding error in the model's size.