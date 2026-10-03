
2. [包含 Keras、TensorFlow 和深度学习的连体网络](https://pyimagesearch.com/2020/11/30/siamese-networks-with-keras-tensorflow-and-deep-learning/)

3. [使用 siamese 网络、Keras 和 TensorFlow 比较图像的相似性](https://pyimagesearch.com/2020/12/07/comparing-images-for-similarity-using-siamese-networks-keras-and-tensorflow/)

此外，暹罗网络在 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)中有详细介绍。

# 摘要

在这篇博文中，我向您展示了如何使用 Python 比较两幅图像。

为了进行比较，我们使用了均方误差(MSE)和结构相似性指数(SSIM)函数。

虽然 MSE 的计算速度要快得多，但它的主要缺点是：(1) 全局应用*和 (2) 仅估计图像的感知误差。*

另一方面，SSIM 虽然较慢，但能够通过比较图像的局部*区域*而不是全局来感知图像结构信息的变化。

那么应该用哪种方法呢？

看情况。

总的来说，SSIM 会给你更好的结果，但你会失去一点表现。

但在我看来，准确性的提高是非常值得的。

绝对要给 MSE 和 SSIM 一个机会，亲自看看！
