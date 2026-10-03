
```py
def Downsample(dim, dim_out=None):
    dim_out = default(dim_out, dim)
    return nn.Conv2d(dim, dim_out, kernel_size=4, stride=2, padding=1)
```

#### 中间层

对 U 网的每一层重复上述 ResNet 块、(可能的)变换器编码器和下采样序列，直到我们达到最低空间分辨率/最大通道深度。在这一点上，我们[通过另外两个 Resnet 块](https://github.com/AssemblyAI-Examples/MinImagen/blob/0f305c29922274e1faefe9e93be441fdb7ed0efa/minimagen/Unet.py#L436)传递图像，这两个 ResNet 块**在主条件令牌上做**条件(就像每个 ResNet 层的`init_block`)。可选地，我们通过这些块之间的剩余[注意力](https://github.com/AssemblyAI-Examples/MinImagen/blob/0f305c29922274e1faefe9e93be441fdb7ed0efa/minimagen/layers.py#L14)层传递图像。

```py
class Unet(nn.Module):
    def __init__(self, *args, **kwargs):
    	# ...
                self.mid_block1 = ResnetBlock(mid_dim, mid_dim, cond_dim=cond_dim, time_cond_dim=time_cond_dim,
                                      groups=resnet_groups[-1])
        self.mid_attn = EinopsToAndFrom('b c h w', 'b (h w) c',
                                        Residual(Attention(mid_dim, heads=ATTN_HEADS,
                                                           dim_head=ATTN_DIM_HEAD))) if attend_at_middle else None
        self.mid_block2 = ResnetBlock(mid_dim, mid_dim, cond_dim=cond_dim, time_cond_dim=time_cond_dim,
                                      groups=resnet_groups[-1])

    def forward(self, *args, **kwargs):
    	# ...
        x = self.mid_block1(x, t, c)
        if exists(self.mid_attn):
            x = self.mid_attn(x)
        x = self.mid_block2(x, t, c)
```

#### 上采样轨迹

U-Net 的上采样轨迹很大程度上是下采样轨迹的镜像反转，除了我们(a) [在任何给定层的每个 resnet 块之前连接](https://github.com/AssemblyAI-Examples/MinImagen/blob/8445a5aeff34d5f818b9c659d9bd71941533f999/minimagen/Unet.py#L444)来自下采样轨迹的相应跳跃连接，以及(b)我们使用[上采样](https://github.com/AssemblyAI-Examples/MinImagen/blob/0f305c29922274e1faefe9e93be441fdb7ed0efa/minimagen/layers.py#L502)操作而不是下采样操作。这种上采样操作是最近邻上采样，之后是空间尺寸保持卷积

```py
def Upsample(dim, dim_out=None):
    dim_out = default(dim_out, dim)

    return nn.Sequential(
        nn.Upsample(scale_factor=2, mode='nearest'),
        nn.Conv2d(dim, dim_out, 3, padding=1)
    ) 
```

为了简洁起见，这里不再重复上采样轨迹代码，但是[可以在源代码中找到](https://github.com/AssemblyAI-Examples/MinImagen/blob/8445a5aeff34d5f818b9c659d9bd71941533f999/minimagen/Unet.py#L446)。

在上采样轨迹结束时，[最终卷积层](https://github.com/AssemblyAI-Examples/MinImagen/blob/8445a5aeff34d5f818b9c659d9bd71941533f999/minimagen/Unet.py#L326)将图像带到适当的输出通道深度(通常为 3)。

### 摘要

概括地说，在本节中，我们定义了`Unet`类，它负责定义通过扩散训练的去噪 U-Net。我们首先学习了如何[为给定的时间步长和标题生成条件张量](https://github.com/AssemblyAI-Examples/MinImagen/blob/556ce32679903ff59baf0bf0dd890dc5434f51d0/minimagen/Unet.py#L389)，然后将此条件信息合并到 U-Net 的[正向传递](https://github.com/AssemblyAI-Examples/MinImagen/blob/556ce32679903ff59baf0bf0dd890dc5434f51d0/minimagen/Unet.py#L354)，该传递通过一系列 [ResNet 模块](https://github.com/AssemblyAI-Examples/MinImagen/blob/556ce32679903ff59baf0bf0dd890dc5434f51d0/minimagen/layers.py#L371)和[变压器编码器](https://github.com/AssemblyAI-Examples/MinImagen/blob/556ce32679903ff59baf0bf0dd890dc5434f51d0/minimagen/layers.py#L468)发送图像，以便预测给定图像的噪声成分

## 建筑图像

概括地说，我们已经构建了一个定义和实现扩散过程“元模型”的`GaussianDiffusion`对象，它反过来利用我们的`Unet`类进行训练。现在让我们来看看我们是如何将这些部分组合在一起构建 Imagen 本身的。我们将再次查看 Imagen 中的两个主要功能- `forward`用于训练，`sample`用于图像生成，再次根据需要在`__init__`中引入对象。

在`minimagen.Imagen`中可以找到`Imagen`类。点击[此处](#summary-2)，跳转到本节的摘要。

### Imagen 向前传球

Imagen 前向传递包括(1)对训练图像加噪声，(2)用 U-Net 预测噪声分量，然后(3)返回预测噪声和真实噪声之间的损失。

首先，我们随机采样时间步长以对训练图像进行噪声处理，然后对条件文本进行编码，将嵌入和遮罩放置在与输入图像张量相同的设备上:

```py
from minimagen.t5 import t5_encode_text

class Imagen(nn.Module):
    def __init__(self, timesteps):
        self.noise_scheduler = GaussianDiffusion(timesteps=timesteps)
        self.text_encoder_name = 't5_small'

    def forward(self, images, texts):
        times = self.noise_scheduler.sample_random_times(b, device=device)

        text_embeds, text_masks = t5_encode_text(texts, name=self.text_encoder_name)
        text_embeds, text_masks = map(lambda t: t.to(images.device), (text_embeds, text_masks))
```

回想一下，Imagen 有一个生成小图像的**基础**模型和放大图像的**超分辨率**模型。因此，我们需要调整图像的大小，以适合正在使用的 U-Net。如果 U-Net 是一个超分辨率模型，我们还需要将训练图像**首先**缩小到低分辨率条件尺寸**，然后**放大到 U-Net 的适当尺寸。这模拟了在 Imagen 的超分辨率链中将一个 U-Net 的输出上采样到下一个 U-Net 的输入大小(允许后一个 U-Net 以前一个 U-Net 的输出为条件)。

我们还**向低分辨率调节**图像添加噪声，用于[噪声调节增强](https://www.assemblyai.com/blog/how-imagen-actually-works/#robust-cascaded-diffusion-models)，为整批图像选取一个噪声水平。

```py
#...
from minimagen.helpers import resize_image_to
from einops import repeat

class Imagen(nn.Module):
    def __init__(self, timesteps):
    	# ...
        self.lowres_noise_schedule = GaussianDiffusion(timesteps=timesteps)

    def forward(self, images, texts):
    	# ...
        lowres_cond_img = lowres_aug_times = None
        if exists(prev_image_size):
            lowres_cond_img = resize_image_to(images, prev_image_size, pad_mode='reflect')
            lowres_cond_img = resize_image_to(lowres_cond_img, target_image_size, 
            					pad_mode='reflect')

            lowres_aug_time = self.lowres_noise_schedule.sample_random_times(1, device=device)
            lowres_aug_times = repeat(lowres_aug_time, '1 -> b', b=b)

        images = resize_image_to(images, target_image_size)
```

最后，我们计算并返回损失:

```py
#...
from minimagen.helpers import resize_image_to
from einops import repeat

class Imagen(nn.Module):
    def __init__(self, timesteps):
    	# ...

    def forward(self, images, texts, unet):
    	# ...
        return self._p_losses(unet, images, times, text_embeds=text_embeds, 
        			text_mask=text_masks, 
                            	lowres_cond_img=lowres_cond_img, 
                            	lowres_aug_times=lowres_aug_times)
```

让我们来看看`_p_losses`看看我们是如何计算损失的。

首先，我们使用扩散模型正向过程对输入图像和低分辨率调节图像(如果 U-Net 是超分辨率模型)进行去噪。

```py
#...

class Imagen(nn.Module):
    def __init__(self, timesteps):
    	# ...

    def p_losses(self, x_start, times, lowres_cond_img=None):
    	# ...
        noise = torch.randn_like(x_start)

        x_noisy = self.noise_scheduler.q_sample(x_start=x_start, t=times, noise=noise)

        lowres_cond_img_noisy = None
        if exists(lowres_cond_img):
            lowres_aug_times = default(lowres_aug_times, times)
            lowres_cond_img_noisy = self.lowres_noise_schedule.q_sample(
                            		x_start=lowres_cond_img, t=lowres_aug_times, 
                        		noise=torch.randn_like(lowres_cond_img))
```

接下来，我们使用 U-Net 来**预测噪声图像的噪声成分**，如果 U-Net 用于超分辨率，则除了低分辨率图像之外，还将文本嵌入作为调节信息。 `cond_drop_prob` 给出了[无分类器引导](https://www.assemblyai.com/blog/how-imagen-actually-works/#classifier-free-guidance)的退出概率。
