
## 3. 对不确定性值进行排序，获取其索引，并返回具有最高认识不确定性的训练数据索引。

之后，我们可以复用这些索引来索引训练数据，并实际获取我们想要添加的训练样本。

```python
from typing import Callable
from keras import Model
from tqdm import tqdm

import numpy as np


def acquire_knowledge_uncertainty(
    x_train: np.ndarray,
    n_samples: int,
    model: Model,
    n_iter: int,
    *args,
    **kwargs
):
    preds = get_mc_predictions(model, n_iter, x_train)
    ku = knowledge_uncertainty(preds)
    return np.argsort(ku, axis=-1)[-n_samples:]
```

我们按如下方式获取 MC dropout 预测：

```python
def get_mc_predictions(
    model: Model, n_iter: int, x_train: np.ndarray
) -> np.ndarray:
    preds = []
    for _ in tqdm(range(n_iter)):
        preds_iter = [
            model(batch, training=True)
            for batch in np.array_split(x_train, 6)
        ]
        preds.append(np.concatenate(preds_iter))
    # 格式化数据，使其具有 n_images, n_predictions, n_classes 形状
    preds = np.moveaxis(np.stack(preds), 0, 1)
    return preds
```

为避免内存耗尽，我们以每批六个样本的批次迭代训练数据，并为每个批次计算 `n_iter` 次预测。为确保我们的预测结果具有多样性，我们设置模型的 `training` 参数为 `True`。

在我们的对比中，我们也定义一个返回随机索引数量的采样函数：

```python
def acquire_random(x_train: np.ndarray, n_samples: int, *args, **kwargs):
    return np.random.randint(low=0, high=len(x_train), size=n_samples)
```

最后，我们根据工厂方法模式定义一个小函数，以确保我们可以在循环中使用同一个函数来调用随机采样函数或知识不确定性采样函数。像这样的小工厂函数有助于在使用不同配置运行相同代码时保持代码的模块化。

```python
def acquisition_factory(acquisition_type: str) -> Callable:
    if acquisition_type == "knowledge_uncertainty":
        return acquire_knowledge_uncertainty
    if acquisition_type == "random":
        return acquire_random
```

现在我们已经定义了采样函数，就可以真正定义运行主动学习迭代的循环了。

## 步骤 5：定义循环

首先定义我们的配置。在本例中，我们使用知识不确定性作为我们的不确定性函数。在另一个循环中，我们将使用一个随机采样函数来与我们即将定义的循环结果进行比较。我们的数据集将从 20 个样本开始，直到达到 1,000 个样本的总量。每个模型将训练 50 个 epoch，并且在每次迭代中，我们获取 10 个样本。为了获得 MC dropout 预测，我们将对完整的训练集（减去已获取的样本）运行 100 次。

```python
cfg = Config(
    initial_n_samples=20,
    n_total_samples=1000,
    n_epochs=50,
    n_samples_per_iteration=10,
    acquisition_type="knowledge_uncertainty",
    n_iter=100,
)
```

然后我们可以获取数据，并定义一个空字典来跟踪每次迭代的测试准确率。我们还创建一个空列表来跟踪我们添加到训练数据中的完整索引列表。

```python
data: Data = get_initial_ds(get_data(), cfg.initial_n_samples)
accuracies = {}
added_indices = []
```

我们还为运行分配一个通用唯一标识符 (UUID)，以确保我们可以轻松找到它，并且不会覆盖我们作为循环一部分保存的结果。我们创建保存数据的目录，并在该目录中保存我们的配置，以确保我们始终知道 `model_dir` 中的数据是用什么配置创建的。

```python
run_uuid = str(uuid.uuid4())
model_dir = Path("./models") / cfg.acquisition_type / run_uuid
model_dir.mkdir(parents=True, exist_ok=True)
```

现在我们可以真正运行主动学习循环了。我们将把这个循环分为三个部分：

1. 定义循环并在获取的样本上训练模型：

```python
for i in range(cfg.n_total_samples // cfg.n_samples_per_iter):
    iter_dir = model_dir / str(i)
    model = build_model()
    model.fit(
        x=data.x_train_al,
        y=data.y_train_al,
        validation_data=(data.x_test, data.y_test),
        epochs=cfg.n_epochs,
        callbacks=[get_callback(iter_dir)],
        verbose=2,
    )
```

2. 然后加载具有最佳验证准确率的模型，并根据采样函数更新我们的数据集：

```python
model = tf.keras.models.load_model(iter_dir)
indices_to_add = acquisition_factory(cfg.acquisition_type)(
    data.x_train,
    cfg.n_samples_per_iter,
    n_iter=cfg.n_iter,
    model=model,
)
added_indices.append(indices_to_add)
data, (iter_x, iter_y) = update_ds(data, indices_to_add)
```

3. 最后保存添加的图像，计算测试准确率，并保存结果：

```python
save_images_and_labels_added(iter_dir, iter_x, iter_y)
preds = model(data.x_test)
accuracy = get_accuracy(data.y_test, preds)
accuracies[i] = accuracy
save_results(accuracies, added_indices, model_dir)
```

在这个循环中，我们定义了几个小的辅助函数。首先，我们为模型定义了一个回调，用于将具有最佳验证准确率的模型保存到模型目录中：

```python
def get_callback(model_dir: Path):
    model_checkpoint_callback = tf.keras.callbacks.ModelCheckpoint(
        str(model_dir),
        monitor="val_accuracy",
        verbose=0,
        save_best_only=True,
    )
    return model_checkpoint_callback
```

我们还定义了一个计算测试集准确率的函数：

```python
def get_accuracy(y_test: np.ndarray, preds: np.ndarray) -> float:
    acc = tf.keras.metrics.CategoricalAccuracy()
    acc.update_state(preds, y_test)
    return acc.result().numpy() * 100
```

我们还定义了两个小函数来保存每次迭代的结果：

```python
def save_images_and_labels_added(
    output_path: Path, iter_x: np.ndarray, iter_y: np.ndarray
):
    df = pd.DataFrame()
    df["label"] = np.argmax(iter_y, axis=1)
    iter_x_normalised = (np.squeeze(iter_x, axis=-1) * 255).astype(np.uint8)
    df["image"] = iter_x_normalised.reshape(10, 28*28).tolist()
    df.to_parquet(output_path / "added.parquet", index=False)

def save_results(
    accuracies: Dict[int, float], added_indices: List[int], model_dir: Path
):
    df = pd.DataFrame(accuracies.items(), columns=["i", "accuracy"])
    df["added"] = added_indices
    df.to_parquet(f"{model_dir}/results.parquet", index=False)
```

请注意，运行主动学习循环需要相当长的时间：每一次迭代，我们都需要训练和评估模型 50 个周期，然后遍历池集（完整训练数据集减去已获取的样本）100 次。当使用随机采集函数时，我们避免了最后一步，但仍然会每次迭代将验证数据通过模型运行 50 次，只是为了确保我们使用的是具有最佳验证准确率的模型。这很耗时，但仅仅选择具有最佳训练准确率的模型是有风险的：我们的模型在训练过程中会多次看到相同的几张图像，因此很可能对训练数据过拟合。

## 第六步：检查结果

现在我们有了循环，就可以检查这个过程的结果了。我们将使用 seaborn 和 matplotlib 来可视化结果：

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np
sns.set_style("darkgrid")
sns.set_context("paper")
```

我们感兴趣的主要结果是，使用随机采集函数训练的模型和通过知识不确定性获取数据训练的模型的测试准确率随时间变化的情况。为了可视化这一点，我们定义一个函数来加载结果，然后返回一个显示每个主动学习迭代周期准确率的图表：

```python
def plot(uuid: str, acquisition: str, ax=None):
    acq_name = acquisition.replace("_", " ")
    df = pd.read_parquet(f"./models/{acquisition}/{uuid}/results.parquet")[:-1]
    df = df.rename(columns={"accuracy": acq_name})
    df["n_samples"] = df["i"].apply(lambda x: x*10 + 20)
    return df.plot.line(
        x="n_samples", y=acq_name, style='.-', figsize=(8,5), ax=ax
    )
```

然后，我们可以使用这个函数绘制两种采集函数的结果：

```python
ax = plot("bc1adec5-bc34-44a6-a0eb-fa7cb67854e4", "random")
ax = plot(
    "5c8d6001-a5fb-45d3-a7cb-2a8a46b93d18", "knowledge_uncertainty", ax=ax
)
plt.xticks(np.arange(0, 1050, 50))
plt.yticks(np.arange(54, 102, 2))
plt.ylabel("Accuracy")
plt.xlabel("Number of acquired samples")
plt.show()
```

这会产生以下输出：

![](img/dd06190d245ec42e6b1e617c42340ace_310_0.png)

*图 8.8：主动学习结果*

*图 8.8* 显示，通过知识不确定性获取样本大约在获取了 300 个样本后开始显著提高模型的准确率。该模型的最终准确率比使用随机样本训练的模型高出约两个百分点。这看起来可能不多，但我们也可以从另一个角度来看待数据：要达到特定的准确率需要多少样本？如果查看图表，我们可以看到知识不确定性线在使用 400 个训练样本时达到了 96% 的准确率。而使用随机样本训练的模型则需要至少 750 个样本才能达到相同的准确率。几乎是相同准确率下的两倍数据量。这表明，使用正确的采集函数进行主动学习非常有用，特别是在计算资源充足但标注成本高昂的情况下：有了正确的样本，我们或许可以将标注成本降低一半来达到相同的准确率。

因为我们保存了每次迭代获取的样本，所以也可以检查两个模型选择的图像类型。为了使我们的可视化更容易理解，我们将为每个标签可视化每种方法最后获取的五张图像。为此，我们首先定义一个函数，用于返回一组模型目录中每个标签的图像：

```python
def get_imgs_per_label(model_dirs) -> Dict[int, np.ndarray]:
    imgs_per_label = {i: [] for i in range(10)}
    for model_dir in model_dirs:
        df = pd.read_parquet(model_dir / "images_added.parquet")
        df.image = df.image.apply(
            lambda x: x.reshape(28, 28).astype(np.uint8)
        )
        for label in df.label.unique():
            dff = df[df.label == label]
            if len(dff) == 0:
                continue
            imgs_per_label[label].append(np.hstack(dff.image))
    return imgs_per_label
```

然后，我们定义一个函数，为特定采集函数创建一个 PIL Image，其中将每个标签的图像连接起来：

```python
from PIL import Image
from pathlib import Path

def get_added_images(
    acquisition: str, uuid: str, n_iter: int = 5
) -> Image:
    base_dir = Path("./models") / acquisition / uuid
    model_dirs = filter(lambda x: x.is_dir(), base_dir.iterdir())
    model_dirs = sorted(model_dirs, key=lambda x: int(x.stem))
    imgs_per_label = get_imgs_per_label(model_dirs)
    imgs = []
    for i in range(10):
        label_img = np.hstack(imgs_per_label[i])[:, -(28 * n_iter):]
        imgs.append(label_img)
    return Image.fromarray(np.vstack(imgs))
```

然后我们可以调用这些函数，在我们的案例中使用以下设置和 UUID：

```python
uuid = "bc1adec5-bc34-44a6-a0eb-fa7cb67854e4"
img_random = get_added_images("random", uuid)
uuid = "5c8d6001-a5fb-45d3-a7cb-2a8a46b93d18"
img_ku = get_added_images("knowledge_uncertainty", uuid)
```

让我们比较一下输出。
