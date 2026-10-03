
```
from functools import partial

# model inference
@partial(jax.pmap, axis_name="batch", static_broadcasted_argnums=(3, 4, 5, 6))
def p_generate(
    tokenized_prompt, key, params, top_k, top_p, temperature, condition_scale
):
    return model.generate(
        **tokenized_prompt,
        prng_key=key,
        params=params,
        top_k=top_k,
        top_p=top_p,
        temperature=temperature,
        condition_scale=condition_scale,
    )

# decode image
@partial(jax.pmap, axis_name="batch")
def p_decode(indices, params):
    return vqgan.decode_code(indices, params=params)
```

最后，我们生成随机密钥传递给我们的模型，以确保生成的图像的唯一性。

```
import random

# create a random key
seed = random.randint(0, 2**32 - 1)
key = jax.random.PRNGKey(seed)
```

### 准备文本输入

为了接收我们的文本片段提示，我们的模型需要处理函数来加载数据。我们将使用提供的 `DalleBartProcessor`。这可以使用我们安装的软件包直接创建，也可以从 Weights & Biases 下载整个模型包（不推荐）。

```
# Create the processor piece by piece

from dalle_mini.model.configuration import DalleBartConfig
from dalle_mini.model.text import TextNormalizer
from dalle_mini.model.tokenizer import DalleBartTokenizer
from dalle_mini.model.utils import PretrainedFromWandbMixin

tokenizer = DalleBartTokenizer.from_pretrained('dalle-mini/dalle-mega')
config = DalleBartConfig.from_pretrained('dalle-mini/dalle-mega')
processor = DalleBartProcessor(tokenizer, config.normalize_text, config.max_text_length)
```

您也可以直接下载模型数据，但这会强制进行完整下载，并且可能会很耗时：

```
# Download all model files (~5 GB)
from dalle_mini import DalleBartProcessor

processor = DalleBartProcessor.from_pretrained(DALLE_MODEL, revision=DALLE_COMMIT_ID)
```

然后我们可以实例化我们的提示。我们应该尽力提交具有模型熟悉的特征的图像，因此避免不太为人所知的专有名词、行话和技术术语。您可以使用它来更改生成的图像的内容并修改其样式。这里有一些我认为有趣的提示示例。

```
prompts = [
    "fine art painting of a foolish samurai warrior wielding a magic sword stepping forth to oppose the evil that is Aku",
    "Barack Obama holding up the World Cup trophy",
    "Obi Wan Kenobi standing over lava with a lightsaber"
]
```

然后，我们通过将提示复制到每台设备上来完成设置。我们也可以多次使用同一个提示来加快推断速度。

```
tokenized_prompts = processor(prompts)
tokenized_prompt = replicate(tokenized_prompts)
```

### 推理

现在，我们已经设置好一切，开始生成我们的图像。让我们为我们的推理过程设置几个快速参数。特别是，改变`n_predictions`将影响它生成图像的次数，而`temperature`将影响从提示中处理出来的 ngrams 的数量/长度，作为编码的标记。

```
# number of predictions per prompt
n_predictions = 8

# We can customize generation parameters (see https://huggingface.co/blog/how-to-generate)
gen_top_k = None
gen_top_p = None
temperature = None
cond_scale = 10.0
```

最后，我们到达我们的训练循环。对于每个步骤，我们使用`p_generate`为每个使用 DALL-E BART 编码器的标记化提示生成图像编码。然后，编码会删除序列开始（BOS）标记，然后传递给 VQGAN 解码器。然后，解码器获取图像编码，每个图像编码对应于提示列表中的单个提示，并为每个图像编码生成图像数据。这些然后显示给我们看。

```
from flax.training.common_utils import shard_prng_key
import numpy as np
from PIL import Image
from tqdm.notebook import trange

print(f"Prompts: {prompts}\n")
# generate images
images = []
for i in trange(max(n_predictions // jax.device_count(), 1)):
    # get a new key
    key, subkey = jax.random.split(key)
    # generate images
    encoded_images = p_generate(
        tokenized_prompt,
        shard_prng_key(subkey),
        params,
        gen_top_k,
        gen_top_p,
        temperature,
        cond_scale,
    )
    # remove BOS
    encoded_images = encoded_images.sequences[..., 1:]
    # decode images
    decoded_images = p_decode(encoded_images, vqgan_params)
    decoded_images = decoded_images.clip(0.0, 1.0).reshape((-1, 256, 256, 3))
    for decoded_img in decoded_images:
        img = Image.fromarray(np.asarray(decoded_img * 255, dtype=np.uint8))
        images.append(img)
        display(img)
        print()
```

输出：

![](img/0e735b9b94136b814f8cdc22d85c6cf5.png)

Sample images generated using DALL-E Mini on 2xA5000

成功！如果一切都做对了，你应该会得到三个看起来非常诡异的山谷人形表演我们描述的动作。正如你所看到的，许多非人形的特征看起来比人类特征更真实。图案、衣服和被拿着的物品都相当接近我们对它们在低分辨率下的预期。然而，面部和头部尤其是一个真正的斗争，我们可以从它重新创建巴拉克·奥巴马头部的令人钦佩的尝试中看出，它在面部上表现最好，由于他的普遍受欢迎程度，这些面部更有可能出现在他们的训练数据中。Craiyon 团队打算进一步训练他们的模型来尝试和补救这一点，但在本文发布时还不可用。

### 对产出进行排序

下一步，我们可以选择使用 CLIP 来评估和排列新生成图像的质量。这就是生产这种产品的想法发挥作用的地方。通过这种剪辑集成，我们可以消除对评估生成图像质量的人工检查的需要，并在实践中自动使用 Craiyon。

为此，您首先需要加载预训练的剪辑模型和处理器。然后我们创建一个简短的函数`p_clip`来给我们的图像打分。

```
# CLIP model
CLIP_REPO = "openai/clip-vit-base-patch32"
CLIP_COMMIT_ID = None

# Load CLIP
clip, clip_params = FlaxCLIPModel.from_pretrained(
    CLIP_REPO, revision=CLIP_COMMIT_ID, dtype=jnp.float16, _do_init=False
)
clip_processor = CLIPProcessor.from_pretrained(CLIP_REPO, revision=CLIP_COMMIT_ID)
clip_params = replicate(clip_params)

# score images
@partial(jax.pmap, axis_name="batch")
def p_clip(inputs, params):
    logits = clip(params=params, **inputs).logits_per_image
    return logits
```

接下来，我们使用`clip_processor`为剪辑模型准备我们的图像，然后将它们提交给`p_clip`来计算我们将用来对图像进行排序的分数。

```
from flax.training.common_utils import shard

# get clip scores
clip_inputs = clip_processor(
    text=prompts * jax.device_count(),
    images=images,
    return_tensors="np",
    padding="max_length",
    max_length=77,
    truncation=True,
).data
logits = p_clip(shard(clip_inputs), clip_params)

# organize scores per prompt
p = len(prompts)
logits = np.asarray([logits[:, i::p, i] for i in range(p)]).squeeze()
```

最后，我们可以在提示中使用这个 logits 值，根据图像与原始提示编码的排序接近度来显示图像的有序排序。

```
for i, prompt in enumerate(prompts):
    print(f"Prompt: {prompt}\n")
    for idx in logits[i].argsort()[::-1]:
        display(images[idx * p + i])
        print(f"Score: {jnp.asarray(logits[i][idx], dtype=jnp.float32):.2f}\n")
    print()
```

以下是另一组提示的一些示例：

![](img/b080edb0b1c18b01b0372de70199fea3.png)

The more detailed images that better approximate the original prompt will receive higher scores

## 结论

在本文中，我们分析了 DALL-E Mini/Craiyon 的理由和灵感，探索了它的前辈以进行比较，并使用 Python 代码实现了光照图像生成器。这种用于图像生成的轻量级模型的实用性已经得到了证明。最初的团队已经将 DALL-E Mini 项目更名为 [Craiyon](https://www.craiyon.com/) ，并由于其可访问性而在互联网上取得了巨大成功。

如果你想了解更多关于 DALL-E Mini 及其与 DALL-E 2 的关系，请务必查看我们在 YouTube 频道上关于 DALL-E 的技术讲座。

[https://www.youtube.com/embed/92gVkdQigNY?feature=oembed](https://www.youtube.com/embed/92gVkdQigNY?feature=oembed)

您可以在这里的 [Github repo 中找到我们在本文中使用的代码。你也可以在 GPU 驱动的渐变笔记本](https://github.com/gradient-ai/dalle-mini) [这里](https://console.paperspace.com/ml-showcase/notebook/r9xxyd0pguepnvl?file=%2FDALL-E-Mini-inference-pipeline.ipynb)访问代码。
