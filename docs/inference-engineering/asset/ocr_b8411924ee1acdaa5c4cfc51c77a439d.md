+   • Gated attention: Various types of layers introduced in training allow for approximating attention for certain chunks of context in linear time with respect to chunk length.

+   • Linear attention: Replaces the quadratic softmax equation with a linear-time algorithm that approximates attention.

+   • Compressed attention: Periodically compresses context from earlier in the sequence, attention considers both compressed context and uncompressed recent tokens.

+   • Multi-latent attention: Approximates attention in low-dimensional latent space.

Intuitively, it makes sense that tokens near each other in a sequence affect each other more than tokens from much earlier. The sentence I am writing now follows closely from the previous sentence, but less so from the sentence at the start of this chapter.

This intuition can be extended through training. Algorithms like sliding window attention, when applied during training, create models that keep quality high when the same technique is used in inference.

Another avenue of research is avoiding attention altogether by using a different architecture than transformers. Mamba is a selective state-space model that replaces self-attention with a recurrent state update, achieving linear scaling on sequence length. Hybrid models sometimes mix Mamba-style state-space model blocks with transformer blocks. Applications of state-space models are still limited, though hybrid models are becoming more popular with open models like NVIDIA Nemotron 3 Nano adopting hybrid architectures.