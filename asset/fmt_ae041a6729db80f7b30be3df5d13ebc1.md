
# `vd_inference` 类实现

## 导入模块

```py
import os
import PIL
from PIL import Image
from pathlib import Path
import numpy as np
import numpy.random as npr
from contextlib import nullcontext

import torch
import torchvision.transforms as tvtrans
from lib.cfg_helper import model_cfg_bank
from lib.model_zoo import get_model
from lib.model_zoo.ddim_vd import DDIMSampler_VD, DDIMSampler_VD_DualContext
from lib.model_zoo.ddim_dualcontext import DDIMSampler_DualContext

from lib.experiments.sd_default import color_adjust
```

## 全局变量

```py
n_sample_image = 2
n_sample_text = 4
cache_examples = True
```

## 类定义：`vd_inference`

### `__init__(self, type='official')`

初始化推理模型。根据 `type` 参数选择不同的配置和采样器：

- `type='dc'` 或 `type='2-flow'`：使用 `vd_dc_noema` 配置、`DDIMSampler_DualContext` 采样器，加载 `pretrained/vd-dc.pth` 权重。
- `type='official'` 或 `type='4-flow'`：使用 `vd_noema` 配置、`DDIMSampler_VD` 采样器，加载 `pretrained/vd-official.pth` 权重。

加载模型后，若 CUDA 可用，将模型移至 GPU。保存模型名称、模型实例和采样器。

### `regularize_image(self, x)`

将输入图像统一处理为 `512x512` 的 `torch.Tensor`。支持以下输入类型：

- 字符串（图像路径）：打开图像并调整大小。
- `PIL.Image.Image`：直接调整大小。
- `np.ndarray`：转换为 `PIL.Image` 后调整大小。
- `torch.Tensor`：直接使用。

处理后的张量形状必须为 `(3, 512, 512)`，若 CUDA 可用则移至 GPU。

### `decode(self, z, xtype, ctype, color_adj='None', color_adj_to=None)`

根据 `xtype` 解码潜变量 `z`：

- `xtype='image'`：通过 `net.autoklo_decode(z)` 解码图像。若启用颜色调整（`color_adj` 非 `'None'` 且 `ctype='vision'`），则对每个图像应用 `color_adjust` 函数；否则直接裁剪到 `[0,1]` 范围并转换为 `PIL.Image`。
- `xtype='text'`：通过 `net.optimus_decode(z, temperature=1.0)` 解码文本，并合并相邻重复单词。

### `inference(self, xtype, cin, steps, ctype, h=512, w=512, scale=7.5, n_samples=None, color_adj=None)`

执行单模态推理：

1. 根据 `xtype` 设置默认采样数（图像为 `n_sample_image=2`，文本为 `n_sample_text=4`）。
2. 根据 `ctype` 编码条件：
   - `ctype='prompt'` 或 `'text'`：使用 `net.clip_encode_text` 编码文本提示（若 `scale != 1.0`，同时编码空字符串作为无条件条件）。
   - `ctype='vision'` 或 `'image'`：预处理图像并编码为视觉特征（若 `scale != 1.0`，使用零张量作为无条件条件）。
3. 根据 `xtype` 设置潜空间形状（图像为 `[n_samples, 4, h//8, w//8]`，文本为 `[n_samples, 768]`）。
4. 调用 `sampler.sample()` 进行采样，然后解码并返回结果。

### `application_disensemble(self, cin, h=512, w=512, n_samples=None, level=0, color_adj=None, steps=None, scale=None)`

执行视觉特征解集成推理：

1. 预处理输入图像并编码视觉特征。
2. 根据 `level` 参数调整局部特征：
   - `level=0`：不修改。
   - `level=-1`：移除局部特征的低秩成分（`q=50, q_remove=1`）。
   - `level=-2`：移除局部特征的低秩成分（`q=50, q_remove=2`）。
   - `level=1`：保留局部特征的低秩成分（`q=10`）。
   - `level=2`：保留局部特征的低秩成分（`q=2`）。
3. 将全局特征与调整后的局部特征拼接，进行采样并解码。

### `find_low_rank(self, x, demean=True, q=20, niter=10)`

使用 `torch.pca_lowrank` 提取输入张量的低秩近似。若 `demean=True`，先减去均值，计算低秩近似后再加回均值。

### `remove_low_rank(self, x, demean=True, q=20, niter=10, q_remove=10)`

使用 `torch.pca_lowrank` 计算低秩近似，并将前 `q_remove` 个奇异值置零，从而移除主要低秩成分。若 `demean=True`，先减去均值，处理后再加回均值。

### `application_dualguided(self, cim, ctx, h=512, w=512, n_samples=None, mixing=0.5, color_adj=None, steps=None, scale=None)`

执行双引导（图像+文本）推理：

1. 分别编码图像条件（`cim`）和文本条件（`ctx`），并生成对应的无条件条件。
2. 使用 `DDIMSampler_VD_DualContext` 采样器，通过 `sample_dc()` 方法进行双上下文采样，`mixed_ratio` 参数控制图像与文本引导的混合比例。
3. 解码采样结果并返回。

### `application_i2t2i(self, cim, ctx_n, ctx_p, steps, scale, h=512, w=512, n_samples=None, color_adj=None)`

执行图像到文本再到图像的转换推理：

1. 编码输入图像 `cim` 的视觉特征。
2. 使用视觉特征作为条件，通过 `sampler.sample()` 生成文本潜变量 `zt`。
3. 将 `zt` 投影到负文本 `ctx_n` 的正交方向，并加上正文本 `ctx_p` 的嵌入，得到新的文本潜变量。
4. 解码新文本潜变量得到新文本，并编码为新文本条件。
5. 提取图像局部特征的低秩近似，与文本条件一起通过 `sample_dc()` 进行双上下文采样。
6. 解码采样结果并返回。

## 实例化

```py
vd_inference = vd_inference('official')
```
