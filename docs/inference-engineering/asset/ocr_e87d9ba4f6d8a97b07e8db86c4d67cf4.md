Many of the same inference engines and techniques used for LLMs also apply to these related modalities.

Image and video generation models instead rely on iterative denoising, though increasingly hybrid diffusion transformer models are setting the frontier in quality. While a number of the same philosophies from kernel selection to parameter tuning also apply to image model optimization, the details end up quite different.

For each new modality, you also need to adjust the way you think about and measure latency, throughput, and quality. For example, a single token of audio output from a TTS model isn’t particularly useful; instead of TTFT, measure the time to first word or time to first sentence.

This chapter discusses inference engineering for six common modalities beyond LLMs, with special attention to the different considerations for each modality.

# 6.1 Vision Language Models

Vision language models (VLMs) take one or more images or videos as input along with a text prompt and generate a text response.

![](bbox=[0.18, 0.578, 0.85, 0.74])

Figure 6.1: VLMs add image and video understanding to LLMs.

A vision language model usually consists of two modules:

+   - LLM: A standard large language model.
+   - Vision encoder: A small model that takes raw images and videos as input and converts them into image tokens.