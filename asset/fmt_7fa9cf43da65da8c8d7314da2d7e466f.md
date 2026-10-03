
# 训练与监控 Pix2Pix 模型

## 训练循环

以下是 Pix2Pix 模型的训练循环代码：

```py
for ep in range(epochs):
 for i, data in enumerate(train_loader):

   y, x = data
   x = x.to(device)
   y = y.to(device)

   b_size = x.shape[0]

   real_class = torch.ones(b_size,1,30,30).to(device)
   fake_class = torch.zeros(b_size,1,30,30).to(device)

   D.zero_grad()

   real_patch = D(y,x)
   real_gan_loss=bce_criterion(real_patch,real_class)

   fake=G(x)

   fake_patch = D(fake.detach(),x)
   fake_gan_loss=bce_criterion(fake_patch,fake_class)

   D_loss = real_gan_loss + fake_gan_loss
   D_loss.backward()
   D_optimizer.step()

   G.zero_grad()
   fake_patch = D(fake,x)
   fake_gan_loss=bce_criterion(fake_patch,real_class)

   L1_loss = L1_criterion(fake,y)
   G_loss = fake_gan_loss + L1_lambda*L1_loss
   G_loss.backward()

   G_optimizer.step()

   run["Gen Loss"].log(G_loss.item())
   run["Dis Loss"].log(D_loss.item())
   run['L1 Loss'].log(L1_loss.item())
   run['Gen GAN Loss'].log(fake_gan_loss.item())

   torch.save(G.state_dict(), 'PIX2PIX.ckpt')
   run['model_checkpoints'].upload('PIX2PIX.ckpt')

   if (i+1)%5 == 0 :
     print('Epoch [{}/{}], Step [{}/{}], d_loss: {:.4f}, g_loss: {:.4f},D(real): {:.2f}, D(fake):{:.2f},g_loss_gan:{:.4f},g_loss_L1:{:.4f}'
           .format(ep, epochs, i+1, len(train_loader), D_loss.item(), G_loss.item(),real_patch.mean(), fake_patch.mean(),fake_gan_loss.item(),L1_loss.item()))
     G_losses.append(G_loss.item())
     D_losses.append(D_loss.item())
     G_GAN_losses.append(fake_gan_loss.item())
     G_L1_losses.append(L1_loss.item())

     with torch.no_grad():
       G.eval()
       fake = G(fixed_x).detach().cpu()
       G.train()
     figs=plt.figure(figsize=(10,10))
     plt.subplot(1,3,1)
     plt.axis("off")
     plt.title("conditional image (x)")
     plt.imshow(np.transpose(vutils.make_grid(fixed_x, nrow=1,padding=5, normalize=True).cpu(),(1,2,0)))

     plt.subplot(1,3,2)
     plt.axis("off")
     plt.title("fake image")
     plt.imshow(np.transpose(vutils.make_grid(fake, nrow=1,padding=5, normalize=True).cpu(),(1,2,0)))

     plt.subplot(1,3,3)
     plt.axis("off")
     plt.title("ground truth (y)")
     plt.imshow(np.transpose(vutils.make_grid(fixed_y, nrow=1,padding=5, normalize=True).cpu(),(1,2,0)))

     plt.savefig(os.path.join('./','pix2pix'+"-"+str(ep) +".png"))

     run['Results'].log(File(f'pix2pix-{str(ep)}.png'))
     plt.close()
     img_list.append(figs)
```

## 使用 Neptune 进行监控

训练模型不是最后一步。您需要监控和跟踪训练，以分析性能并在必要时实施更改。考虑到监控有太多损失、图表和指标要处理的 GAN 的性能是多么费力，我们将在这一步使用 Neptune。

`Neptune` 允许用户：

1. 监控模型的现场表现
2. 监控硬件的性能
3. 存储和比较不同运行的不同元数据（如指标、参数、性能、数据等）
4. 与他人分享工作

### 开始使用

要开始，只需遵循以下步骤：

1. 在本地系统上使用 `pip install neptune-client` 或 `conda install -c conda-forge neptune-client` 安装 `neptune-client`。
2. 创建账号，登录 [Neptune.ai](https://web.archive.org/web/20221117203630/https://docs.neptune.ai/getting-started/installation)。
3. 登录后，[创建一个**新项目**](https://web.archive.org/web/20221117203630/https://docs.neptune.ai/administration/projects#create-project)。

```py
!pip install neptune-client
```

4. 现在，您可以将不同的元数据记录到 Neptune。点击了解更多信息[。](https://web.archive.org/web/20221117203630/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display)

对于这个项目，我们将把参数记录到 Neptune 仪表板中。要将参数或任何信息记录到仪表板中，请创建字典。

一旦创建了字典，我们将使用以下命令记录它们：

```py
PARAMS = {'Epoch': epochs,
         'Batch Size': batch_size,
         'Input Channels': c_dim,

         'Workers': workers,
         'Optimizer': 'Adam',
         'Learning Rate': 2e-4,
         'Metrics': ['Binary Cross Entropy', 'L1 Loss'],
         'Activation': ['Leaky Relu', 'Tanh', 'Sigmoid' ],
         'Device': device}
```

请记住，损失、生成的图像和模型的权重都是使用 `run` 命令记录到 Neptune 仪表盘中的。

例如，在上面的训练中，您会发现以下命令：

```py
run['parameters'] = PARAMS
```

这些基本上是用来记录数据到 Neptune 仪表板。

训练初始化后，所有记录的信息将自动记录到仪表板中。Neptune 从训练中获取实时信息，允许[实时监控整个过程](https://web.archive.org/web/20221117203630/https://docs.neptune.ai/how-to-guides/model-monitoring)。

```py
   run["Gen Loss"].log(G_loss.item())
   run["Dis Loss"].log(D_loss.item())
   run['L1 Loss'].log(L1_loss.item())
   run['Gen GAN Loss'].log(fake_gan_loss.item())
```

以下是监控过程截图。

您还可以访问所有元数据并查看生成的样本。

最后，您可以比较不同运行的元数据。这是很有用的，例如，当您想要查看在调整一些参数后，您的模型是否比前一个模型执行得更好。

[![Monitoring the performance of the model](img/16ab1b5ccb0bc657094019ebb5f7cb9d.png)](https://web.archive.org/web/20221117203630/https://neptune.ai/pix2pix-key-model-architecture-decisions_22)

*Monitoring the performance of the model | *[Source](https://web.archive.org/web/20221117203630/https://app.neptune.ai/nielspace/Pix2Pix/e/PIX-13/charts)**

[![Monitoring the performance of the hardware](img/d7f18002266b56538ae654123e1415bb.png)](https://web.archive.org/web/20221117203630/https://neptune.ai/pix2pix-key-model-architecture-decisions_12)

*Monitoring the performance of the hardware | *[Source](https://web.archive.org/web/20221117203630/https://app.neptune.ai/nielspace/Pix2Pix/e/PIX-13/monitoring)**

## 关键要点

[![Access to all metadata](img/fbd321745f226642c132f2edf91061d9.png)](https://web.archive.org/web/20221117203630/https://neptune.ai/pix2pix-key-model-architecture-decisions_7)

*Access to all metadata | *[Source](https://web.archive.org/web/20221117203630/https://app.neptune.ai/nielspace/Pix2Pix/e/PIX-13/all)**

[![Access to the generated samples](img/3a697f762aca3e4d5b62387f167fd41d.png)](https://web.archive.org/web/20221117203630/https://neptune.ai/pix2pix-key-model-architecture-decisions_19)

*Access to the generated samples | *[Source](https://web.archive.org/web/20221117203630/https://app.neptune.ai/nielspace/Pix2Pix/e/PIX-13/all?path=&attribute=Results)**

## 模型架构

Pix2Pix 是一个有条件的 GAN，它使用图像和标签来生成图像。

[![Pix2Pix compare runs](img/e6f6486ec431d5f38efa0586f5e48a9e.png)](https://web.archive.org/web/20221117203630/https://neptune.ai/blog/pix2pix-key-model-architecture-decisions/attachment/pix2pix-compare-runs)

*Comparing metadata from different runs | [Source](https://web.archive.org/web/20221117203630/https://app.neptune.ai/nielspace/Pix2Pix/experiments?compare=IwJgNMQ&split=cmp&dash=charts&viewId=standard-view)*

### 它使用两种架构：

- 生成器的 U 形网
- 鉴别器的 PatchGAN

### 其他值得探索的 GANs

- PatchGAN 在生成的图像中使用 NxN 大小的较小补丁来区分真假，而不是一次性区分整个图像。
- Pix2Pix 有一个专门针对生成器的额外损失，以便它可以生成更接近地面真实情况的图像。
- Pix2Pix 是一种成对图像翻译算法。

您可以探索的其他 GANs 包括：

- **CycleGAN**：它类似于 Pix2Pix，因为除了数据部分，大部分方法都是相同的。它不是成对图像翻译，而是不成对图像翻译。学习和探索 CycleGAN 会容易得多，因为它是由相同的作者开发的。

如果您对文本到图像的翻译感兴趣，那么您应该探索：

1. 您可能想尝试的其他有趣的 GANs 项目：
2. StyleGAN
3. AnimeGAN
4. BigGAN
5. Age-cGAN

## 参考资料

- [使用条件对抗网络的图像到图像翻译](https://web.archive.org/web/20221117203630/https://arxiv.org/abs/1611.07004)
- [深度学习书籍：Ian Goodfellow](https://web.archive.org/web/20221117203630/https://www.deeplearningbook.org/)
- [生成性对抗网络：Goodfellow 等人](https://web.archive.org/web/20221117203630/https://arxiv.org/abs/1406.2661)
- [生成性对抗网络和一些 GAN 应用——你需要知道的一切](/web/20221117203630/https://neptune.ai/blog/generative-adversarial-networks-gan-applications)
- [生成性对抗性网络损失函数的温和介绍](https://web.archive.org/web/20221117203630/https://machinelearningmastery.com/what-are-generative-adversarial-networks-gans/)
