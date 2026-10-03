
**[实时(JIT)编译](https://www.assemblyai.com/blog/why-you-should-or-shouldnt-be-using-jax-in-2022/#what-is-just-in-time-compilation)就是在运行时编译代码的过程**。虽然在编译函数时会有一些开销，但是一旦被编译，它的执行速度会比解释的等价函数快得多。这意味着被重复调用的**函数将从 JIT 编译**中获益。

[XLA](https://www.assemblyai.com/blog/why-you-should-or-shouldnt-be-using-jax-in-2022/#xla)，或*加速线性代数*，是一款*领域专用*编译器，专为线性代数打造。`Keras`中的稳定扩散通过 XLA 支持 JIT 编译。这意味着**我们可以将稳定扩散编译成 XLA 编译的版本，它有可能比稳定扩散的其他实现执行得更快**。

### 基准

我们在下图中看到，利用 XLA 使 `Keras`的稳定扩散实现的执行速度明显快于[扩散器](https://huggingface.co/docs/diffusers/index)库中的拥抱脸实现：

![](img/69153ea227fdd4f4fd9fcd6cb07618e6.png)

Stable Diffusion in KerasCV vs Hugging Face's Diffusers. KerasCV using XLA and mixed precision, diffusers using fp16 ([source](https://keras.io/guides/keras_cv/generate_images_with_stable_diffusion/#perks-of-kerascv)).

请注意，这些数字反映了热启动发电- `Keras`实际上比冷启动慢。考虑到编译步骤增加了冷启动发电的时间，这是可以预料的。正如这里提到的，这不是一个大问题，因为在生产环境中，编译将是一次性成本，分摊到（希望）模型运行的许多许多推理中。

将 XLA 和混合精度结合在一起可以实现最快的执行速度。下面我们看到有/没有 XLA 和混合精度的所有组合的运行时间：

![](img/8adb6d1406c1e3d837977934f313bd20.png)

Runtimes for different types of Stable Diffusion in KerasCV ([source](https://keras.io/guides/keras_cv/generate_images_with_stable_diffusion/#perks-of-kerascv)).

你可以在 Colab [这里](https://colab.research.google.com/github/lukewood/stable-diffusion-performance-benchmarks/blob/master/benchmark_stable_diffusion.ipynb)自己运行这些实验，或者在这里查看一些额外的指标，如冷启动时间[。](https://keras.io/guides/keras_cv/generate_images_with_stable_diffusion/#perks-of-kerascv)

## 结论

这就是使用 `Keras`开始稳定扩散的全部内容！一个只需要几行代码的高性能实现，`Keras`的稳定扩散是一个广泛应用的伟大选择。

如果您对文本到图像模型有更多问题，请查看以下资源以进一步了解：

1. 如何建立一个文本到图像的模型？

2. 什么是无分类器指导？

3. [什么是提示工程？](https://www.assemblyai.com/blog/how-to-run-stable-diffusion-locally-to-generate-images/#prompt-engineering)

4. [DALL-E2 是如何工作的？](https://www.assemblyai.com/blog/how-dall-e-2-actually-works/)

5. [Imagen 是如何工作的？](https://www.assemblyai.com/blog/how-imagen-actually-works/)

或者，考虑关注我们的 [YouTube](https://www.youtube.com/c/AssemblyAI) 频道、 [Twitter](https://twitter.com/AssemblyAI) 或[时事通讯](https://assemblyai.us17.list-manage.com/subscribe?u=cb9db7b18b274c2d402a56c5f&id=2116bf7c68)来了解我们最新的教程和深度探索！
