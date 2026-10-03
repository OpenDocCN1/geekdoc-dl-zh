
# 定义绘图函数

```python
def plot_latent_images(model, n, epoch, im_size=28, save=True, first_epoch=False, f_ep_count=0):
    # 创建图像矩阵
    image_width = im_size * n
    image_height = image_width
    image = np.zeros((image_height, image_width))

    # 创建均匀分布的数值列表
    norm = tfp.distributions.Normal(0, 1)
    grid_x = norm.quantile(np.linspace(0.05, 0.95, n))
    grid_y = norm.quantile(np.linspace(0.05, 0.95, n))

    # 对于潜在空间中网格上的每个点，解码并将图像复制到图像数组中
    for i, xi in enumerate(grid_x):
        for j, yj in enumerate(grid_y):
            z = np.array([[xi, yj]])
            digit = model.decoder(z).numpy().reshape(im_size, im_size)
            image[i * im_size:(i + 1) * im_size, j * im_size:(j + 1) * im_size] = digit.numpy()

    # 绘制图像数组
    plt.figure(figsize=(10, 10))
    plt.imshow(image, cmap='Greys_r')
    plt.axis('off')

    # 保存图像，如果在第一个纪元
    if save and first_epoch:
        plt.savefig('tf_grid_at_epoch_{:04d}.{:04d}.png'.format(epoch, f_ep_count))
    elif save:
        plt.savefig('tf_grid_at_epoch_{:04d}.png'.format(epoch))
    plt.show()
```

## 训练循环

我们终于准备好开始训练了！在我们开始学习和实例化 `Adam` 优化器之前，我们使用上面的函数保存我们潜在空间的快照。在这之后，我们进入我们的训练循环，简单地说就是遍历每个训练批次并执行`train_step()`。处理完所有批次后，我们使用`compute_loss()`计算测试集上的损失，然后返回平均损失的负值，得出 `ELBO`。我们在这里返回损失的负平均值，因为我们在我们的`compute_loss()`函数中翻转了符号以使用梯度下降学习。

如果我们在第一个时期内，我们每 75 批保存一个潜在空间的快照。这是因为训练发生得如此之快，以至于我们在开始时需要这种粒度级别来观察训练。如果我们不在第一个时期中，我们在每个时期结束时保存潜在空间的快照。

```python
tf.config.run_functions_eagerly(True)
plot_latent_images(model, 20, epoch=0)

optimizer = tf.keras.optimizers.Adam(1e-4)

for epoch in range(1, epochs + 1):
    start_time = time.time()
    for idx, train_x in enumerate(train_dataset):
        loss = train_step(train_x, optimizer)
        if epoch == 1 and idx % 75 == 0:
            f_ep_count = idx
            plot_latent_images(model, 20, epoch=epoch, first_epoch=True, f_ep_count=f_ep_count)
    end_time = time.time()

    loss = tf.keras.metrics.Mean()
    for test_x in test_dataset:
        loss(compute_loss(model, test_x))
    elbo = -loss.result()
    print('Epoch: {}, ELBO: {}, Time: {}'.format(epoch, elbo, end_time - start_time))

    if epoch != 1:
        plot_latent_images(model, 20, epoch=epoch)
```

## 结果

下面的函数允许我们将训练期间的所有快照串成一个 `GIF`，以便我们可以观察我们的 `Keras` variable auto encoder 如何学习将不同的特征与潜在空间中的不同区域相关联，并根据相似性组织这些区域，以允许它们之间的连续过渡。

```python
anim_file = 'grid.gif'

with imageio.get_writer(anim_file, mode='I') as writer:
    filenames = glob.glob('*.png')
    filenames = sorted(filenames)
    for filename in filenames:
        print(filename)
        image = imageio.imread(filename)
        writer.append_data(image)
```

以下是使用此函数生成的训练 `GIF` 示例：

![](img/10fdc30303cd306a9ed9319d14c53db2.png)

这是培训结束时的最后一张快照：

![](img/32e72ebca128d5a79b48e4bdfa7fafb2.png)

正如你所看到的，即使我们的小网络仅用低维潜在空间训练了十个纪元，也能产生强大的 `VAE`。特征景观被很好地学习，并产生合理的服装实例，尤其是考虑到训练集中不同类别的抽象和多样性。我们看到靴子、鞋子、裤子、t 恤衫和长袖衬衫出现在图像中。很容易看出，即使使用简单的网络架构，使用大型多通道图像和更强大的硬件也能产生令人信服的结果，就像这里展示的那样。

## 最后的话

`VAEs` 是一种用于生成数据的非常有价值的技术，目前它们与 [GAN](https://www.assemblyai.com/blog/pytorch-lightning-for-dummies/#building-a-gan-with-pytorch-lightning) s 一起主导着数据生成领域。我们看到了自动编码器如何以及为什么无法生成令人信服的数据，以及变化的自动编码器如何简单而有力地扩展了这些体系结构，使其专为图像生成任务而定制。我们用 `Python` 构建了一个 `Keras` variable auto encoder，并使用这个 `MNIST` `VAE` 来生成看似真实的服装图像。

寻找更多这样的帖子？

订阅我们的时事通讯！

[Subscribe Now](https://assemblyai.us17.list-manage.com/subscribe?u=cb9db7b18b274c2d402a56c5f&id=2116bf7c68)

## 脚注

1. 这张图片来源于 [this](https://github.com/cazala/mnist) `GitHub` 库
2. 图片来源于[本](https://www.saraai.com/blog/tag/mnist)页
3. 图片来源于[本](https://www.researchgate.net/figure/Example-1-of-MNIST-M-1-digit-one_fig4_357264093)页
4. 这种转换实际上是不连续的，因为我们需要“打破”零，然后将其重新连接到自身的不同部分，但转换的其余部分是连续的
5. 这个例子改编自 [TensorFlow 网站](https://www.tensorflow.org/tutorials/generative/cvae)
