
`from transformers import AutoModel`

`model_ckpt = "distilbert-base-uncased"`

`device = torch.device("cuda" if torch.cuda.is_available() else "cpu")`

`model = AutoModel.from_pretrained(model_ckpt).to(device)`

这里我们使用PyTorch检查GPU是否可用，然后将PyTorch的`nn.Module.to()`方法链接到模型加载器。这确保了如果我们有GPU，模型将在GPU上运行。如果没有，模型将在CPU上运行，这可能会慢得多。

`AutoModel`类将词元编码转换为嵌入，然后将它们通过编码器堆栈以返回隐藏状态。让我们看看如何从我们的语料库中提取这些状态。

## 框架间的互操作性

尽管本书中的代码主要用PyTorch编写，但🤗 Transformers提供了与TensorFlow和JAX的紧密互操作性。这意味着你只需要更改几行代码，就可以在你喜欢的深度学习框架中加载预训练模型！例如，我们可以使用`TFAutoModel`类在TensorFlow中加载DistilBERT，如下所示：

```python
from transformers import TFAutoModel

tf_model = TFAutoModel.from_pretrained(model_ckpt)
```

当模型仅在一个框架中发布，但你想在另一个框架中使用时，这种互操作性特别有用。例如，我们将在第4章遇到的XLM-RoBERTa模型只有PyTorch权重，所以如果你尝试像之前那样在TensorFlow中加载它：

```python
tf_xlmr = TFAutoModel.from_pretrained("xlm-roberta-base")
```

你会得到一个错误。在这些情况下，你可以向`TFAutoModel.from_pretrained()`函数指定一个`from_pt=True`参数，库将自动为你下载并转换PyTorch权重：

```python
tf_xlmr = TFAutoModel.from_pretrained("xlm-roberta-base", from_pt=True)
```

如你所见，在🤗 Transformers中切换框架非常简单！在大多数情况下，你只需在类名前添加“TF”前缀，就可以获得等效的TensorFlow 2.0类。当我们使用“pt”字符串（例如，在下一节中）时，它是PyTorch的缩写，只需将其替换为“tf”，即TensorFlow的缩写。

## 提取最后一个隐藏状态

作为热身，让我们检索单个字符串的最后一个隐藏状态。我们需要做的第一件事是编码字符串并将词元转换为PyTorch张量。这可以通过向分词器提供`return_tensors="pt"`参数来完成，如下所示：

```python
text = "this is a test"
inputs = tokenizer(text, return_tensors="pt")
print(f"Input tensor shape: {inputs['input_ids'].size()}")
```

```
Input tensor shape: torch.Size([1, 6])
```

如我们所见，生成的张量形状为`[batch_size, n_tokens]`。现在我们有了编码的张量，最后一步是将它们放在与模型相同的设备上，并传递输入，如下所示：

```python
inputs = {k:v.to(device) for k,v in inputs.items()}
with torch.no_grad():
    outputs = model(**inputs)
print(outputs)
```

```
BaseModelOutput(last_hidden_state=tensor([[[-0.1565, -0.1862,  0.0528, ...,
 -0.1188,  0.0662,  0.5470],
        [-0.3575, -0.6484, -0.0618, ..., -0.3040,  0.3508,  0.5221],
        [-0.2772, -0.4459,  0.1818, ..., -0.0948, -0.0076,  0.9958],
        [-0.2841, -0.3917,  0.3753, ..., -0.2151, -0.1173,  1.0526],
        [ 0.2661, -0.5094, -0.3180, ..., -0.4203,  0.0144, -0.2149],
        [ 0.9441,  0.0112, -0.4714, ...,  0.1439, -0.7288, -0.1619]]],
       device='cuda:0'), hidden_states=None, attentions=None)
```

这里我们使用了`torch.no_grad()`上下文管理器来禁用梯度的自动计算。这对于推理很有用，因为它减少了计算的内存占用。根据模型配置，输出可以包含多个对象，例如隐藏状态、损失或注意力，排列在类似Python中`namedtuple`的类中。在我们的示例中，模型输出是`BaseModelOutput`的一个实例，我们可以通过名称简单地访问其属性。当前模型只返回一个属性，即最后一个隐藏状态，所以让我们检查它的形状：

```python
outputs.last_hidden_state.size()
```

```
torch.Size([1, 6, 768])
```

查看隐藏状态张量，我们看到它的形状是`[batch_size, n_tokens, hidden_dim]`。换句话说，为6个输入词元中的每一个返回一个768维的向量。对于分类任务，通常的做法是只使用与`[CLS]`词元相关的隐藏状态作为输入特征。由于此词元出现在每个序列的开头，我们可以通过简单地索引`outputs.last_hidden_state`来提取它，如下所示：

```python
outputs.last_hidden_state[:,0].size()
```

```
torch.Size([1, 768])
```

现在我们知道如何获取单个字符串的最后一个隐藏状态；让我们为整个数据集做同样的事情，创建一个新的`hidden_state`列来存储所有这些向量。就像我们使用分词器一样，我们将使用`DatasetDict`的`map()`方法一次性提取所有隐藏状态。我们需要做的第一件事是将前面的步骤包装在一个处理函数中：

```python
def extract_hidden_states(batch):
    # 将模型输入放在GPU上
    inputs = {k:v.to(device) for k,v in batch.items()
              if k in tokenizer.model_input_names}
    # 提取最后一个隐藏状态
    with torch.no_grad():
        last_hidden_state = model(**inputs).last_hidden_state
    # 返回[CLS]词元的向量
    return {"hidden_state": last_hidden_state[:,0].cpu().numpy()}
```

一旦我们定义了处理函数，我们就可以在一行代码中将其应用于语料库中的所有分割：

```python
emotions_encoded = emotions.map(tokenize, batched=True, batch_size=None)
```

默认情况下，`map()`方法对语料库中的每个示例单独操作，因此设置`batched=True`将对推文进行批量编码。因为我们设置了`batch_size=None`，我们的`tokenize()`函数将作为单个批次应用于整个数据集。这确保了输入张量和注意力掩码在全局具有相同的形状，我们可以看到此操作已向数据集添加了新的`input_ids`和`attention_mask`列：

```python
print(emotions_encoded["train"].column_names)
```

```
['attention_mask', 'input_ids', 'label', 'text']
```

> **注意**
> 在后面的章节中，我们将看到如何使用*数据整理器*来动态填充每个批次中的张量。全局填充将在下一节中派上用场，我们将从整个语料库中提取特征矩阵。

这个函数与我们之前的逻辑唯一的区别在于最后一步：我们将最终的隐藏状态作为NumPy数组放回CPU。当我们使用批量输入时，`map()`方法要求处理函数返回Python或NumPy对象。

由于我们的模型期望张量作为输入，接下来需要将`input_ids`和`attention_mask`列转换为"torch"格式，如下所示：

```python
emotions_encoded.set_format("torch",
                       columns=["input_ids", "attention_mask", "label"])
```

然后我们可以一次性提取所有数据分割中的隐藏状态：

```python
emotions_hidden = emotions_encoded.map(extract_hidden_states, batched=True)
```

注意，这次我们没有设置`batch_size=None`，这意味着使用了默认的`batch_size=1000`。正如预期的那样，应用`extract_hidden_states()`函数后，我们的数据集新增了一个`hidden_state`列：

```python
emotions_hidden["train"].column_names
```

```
['attention_mask', 'hidden_state', 'input_ids', 'label', 'text']
```

现在我们已经获得了与每条推文相关的隐藏状态，下一步是在这些状态上训练一个分类器。为此，我们需要一个特征矩阵——让我们来看看。

## 创建特征矩阵

预处理后的数据集现在包含了训练分类器所需的所有信息。我们将使用隐藏状态作为输入特征，标签作为目标。我们可以轻松地在广为人知的Scikit-learn格式中创建相应的数组，如下所示：

```python
import numpy as np

X_train = np.array(emotions_hidden["train"]["hidden_state"])
X_valid = np.array(emotions_hidden["validation"]["hidden_state"])
y_train = np.array(emotions_hidden["train"]["label"])
y_valid = np.array(emotions_hidden["validation"]["label"])
X_train.shape, X_valid.shape
```

```
((16000, 768), (2000, 768))
```

在我们基于隐藏状态训练模型之前，最好进行一次快速检查，以确保它们提供了对我们想要分类的情感的有用表示。在下一节中，我们将看到如何通过可视化特征来快速实现这一点。

## 可视化训练集

由于可视化768维的隐藏状态至少可以说是棘手的，我们将使用强大的UMAP算法将向量投影到二维空间。由于UMAP在特征被缩放到[0,1]区间时效果最佳，我们将首先应用MinMaxScaler，然后使用umap-learn库中的UMAP实现来降维隐藏状态：

```python
from umap import UMAP
from sklearn.preprocessing import MinMaxScaler

# 将特征缩放到[0,1]范围
X_scaled = MinMaxScaler().fit_transform(X_train)

# 初始化并拟合UMAP
mapper = UMAP(n_components=2, metric="cosine").fit(X_scaled)

# 创建二维嵌入的DataFrame
df_emb = pd.DataFrame(mapper.embedding_, columns=["X", "Y"])
df_emb["label"] = y_train
df_emb.head()
```

| | X | Y | label |
|---|---|---|---|
| 0 | 4.358075 | 6.140816 | 0 |
| 1 | -3.134567 | 5.329446 | 0 |
| 2 | 5.152230 | 2.732643 | 3 |
| 3 | -2.519018 | 3.067250 | 2 |
| 4 | -3.364520 | 3.356613 | 3 |

结果是一个具有相同训练样本数量的数组，但只有2个特征，而不是我们开始时的768个！让我们进一步研究压缩后的数据，并分别绘制每个类别的点密度图：

```python
fig, axes = plt.subplots(2, 3, figsize=(7,5))
axes = axes.flatten()
cmaps = ["Greys", "Blues", "Oranges", "Reds", "Purples", "Greens"]
labels = emotions["train"].features["label"].names
for i, (label, cmap) in enumerate(zip(labels, cmaps)):
    df_emb_sub = df_emb.query(f"label == {i}")
    axes[i].hexbin(df_emb_sub["X"], df_emb_sub["Y"], cmap=cmap,
                   gridsize=20, linewidths=(0,))
    axes[i].set_title(label)
    axes[i].set_xticks([]), axes[i].set_yticks([])
plt.tight_layout()
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_80_0.png)

> **注意**
> 这些只是投影到低维空间的结果。仅仅因为某些类别重叠，并不意味着它们在原始空间中不可分。相反，如果它们在投影空间中可分，那么在原始空间中也将是可分的。

从这个图中我们可以看到一些清晰的模式：负面情绪如悲伤、愤怒和恐惧都占据着相似的区域，分布略有不同。另一方面，快乐和爱与负面情绪明显分离，也共享一个相似的空间。最后，惊讶则分散在各处。尽管我们可能希望看到一些分离，但这并不能保证，因为模型并没有被训练来区分这些情绪。它只是通过猜测文本中的掩码词来隐式地学习它们。

现在我们已经对数据集的特征有了一些了解，让我们最终在上面训练一个模型吧！

## 训练一个简单的分类器

我们已经看到，不同情绪之间的隐藏状态有些不同，尽管对于其中几种情绪来说没有明显的边界。让我们使用这些隐藏状态，用Scikit-learn训练一个逻辑回归模型。训练这样一个简单的模型很快，而且不需要GPU：

```python
from sklearn.linear_model import LogisticRegression

# 我们增加`max_iter`以保证收敛
lr_clf = LogisticRegression(max_iter=3000)
```

```python
lr_clf.fit(X_train, y_train)
lr_clf.score(X_valid, y_valid)
```

0.633

看准确率，我们的模型似乎只比随机猜测好一点——但由于我们处理的是一个不平衡的多类数据集，它实际上要好得多。我们可以通过与一个简单的基线进行比较来检查我们的模型是否足够好。在Scikit-learn中有一个DummyClassifier，可以用来构建一个使用简单启发式方法的分类器，例如总是选择多数类或总是随机选择一个类。在这种情况下，表现最好的启发式方法是总是选择最频繁的类别，这大约能产生35%的准确率：

```python
from sklearn.dummy import DummyClassifier

dummy_clf = DummyClassifier(strategy="most_frequent")
dummy_clf.fit(X_train, y_train)
dummy_clf.score(X_valid, y_valid)
```

0.352

因此，我们使用DistilBERT嵌入的简单分类器明显优于我们的基线。我们可以通过查看分类器的混淆矩阵来进一步研究模型的性能，混淆矩阵告诉我们真实标签和预测标签之间的关系：

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix

def plot_confusion_matrix(y_preds, y_true, labels):
    cm = confusion_matrix(y_true, y_preds, normalize="true")
    fig, ax = plt.subplots(figsize=(6, 6))
    disp = ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=labels)
    disp.plot(cmap="Blues", values_format=".2f", ax=ax, colorbar=False)
    plt.title("归一化混淆矩阵")
    plt.show()
```
