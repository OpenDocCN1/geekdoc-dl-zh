
*Source: A great [post on PCA](https://web.archive.org/web/20221207160113/https://learnche.org/pid/latent-variable-modelling/principal-component-analysis/geometric-explanation-of-pca) if you want to understand it in more detail*

我们在这一部分已经讲了很多，所以在我们看最后一部分之前，让我们来回顾一下。到目前为止，我们：

1. 更详细地定义了**向量**，并展示了如何在向量空间中表示它们。
2. 展示了 ML 模型需要从我们的输入向量的特征中学习，以创建将输入数据转化为我们需要的输出的**转换**。
3. 定义了发生这些变换的**向量空间**。
4. 看了一些我们可以在这些空间中对向量执行的**常见操作**。

现在我们可以看看所有这些工作的结果，也就是我们的产出。我们将展示我们讨论过的所有操作的工作实例，并展示它们如何在许多情况下作为你下一个 ML 项目的一部分被使用。

虽然您不需要理解我们刚刚讨论的所有运算的数学原理，但是对为什么使用它们有一个宽泛的概念基础会有所帮助。当涉及到输出时，这将让您为相关任务选择正确的操作。

## 输出：使用向量运算

正如我们在这篇文章中提到的，如何在 ML 中使用向量取决于管道阶段。在上一节中，我们看到了向量数学、运算和变换是理解深度学习神经网络“幕后”发生的事情的关键。这些计算都发生在输入和输出之间的“隐藏层”。

但是，对于大多数 ML 项目，您不需要这种级别的细节。当然，理解深度学习算法的核心数学肯定是好的，但这对开始使用这些模型并不重要。

例如，正如我们在输入部分所展示的，你不需要矢量数学的详细知识就能以矢量格式编码输入。当你想出如何最好地编码一个句子以便你的模型可以处理它时，向量的大小并不重要。相反，重要的是要知道你正在用编码解决的问题，你是需要一个稀疏的还是密集的向量，或者你想要捕捉什么特征。

现在，类似地，关于你的模型的输出，我们将看看向量的方面，它对 ML 管道的这个阶段最有影响。请记住，这些模型的输出甚至可能不是一个向量，它可能是一幅图像，或者一些文本，或者一个类别，或者一个数字，比如房价。在这些情况下，你不需要处理任何向量，所以你可以像以前一样继续。

但是如果你有一个矢量输出，你将主要关心两个目标：

1. **其他模型的输入**：你可能想要使用一个模型的矢量输出作为另一个模型的输入，就像我们之前使用的和我们的 Bowie 模型一样。在这些情况下，您可以参考输入部分，将向量视为一个值列表和一个表示相关信息的编码。您还可以使用输出在这个输入的基础上构建一个分类器，并训练它来区分一些领域特定的数据。无论哪种方式，都是将向量作为另一个模型的输入。
2. **向量函数的输入**：如果输出是一个向量，并且我们没有将其用作另一个模型的输入，那么我们需要将其与向量函数结合使用。使用模型输出一个嵌入（即向量），但是我们不能孤立地解释这个 512 数组的数字。我们需要对它执行一些功能，以生成我们可以解释的结果。正如我们在上一节中提到的，这些函数可以识别两个向量之间的相似性，并降低向量的维数，以便我们可以可视化它们。知道对于给定的目的需要哪种操作可能会令人困惑。因此，我们将在本节中查看这些操作的一些工作示例。

### 为我们的行动生成向量

我们需要一些示例向量，以便在向量运算中使用。我们可以通过创建一些例句，将它们传递给用户，并存储向量输出来实现这一点。这样，我们可以将每个操作的结果与句子本身进行比较。我们将创建一组句子，一些看起来相似，另一些语义上非常不同：

1. *我们用彩虹眼扫描天空*—《自由节日的记忆》中鲍伊的歌词
2. *我们仰望天空*——这是一首非鲍伊的歌词，看起来语义相似
3. 下雨了，我看到了彩虹，这句话似乎和歌词更不一样
4. *此句不应与任何东西*相似–此句不应有语义重叠
5. 一句完整的胡言乱语

现在让我们看看我们的向量运算告诉我们这些句子。

### 向量范数

我们之前已经看到，向量范数是一种确定向量“大小”的方法。在为我们的向量生成嵌入之后，我们可以得到如下的 L1 和 L2 范数：

```py
for sentence, vector in zip(sample_sentences, sentence_embeddings):
  l1 = norm(vector, 1)
  print(f"L1 norm of '{sentence}': is {l1:.4}")
```

![L1 norm code](img/653063569d7076a37e6ed96b77833f0e.png)

```py
for sentence, vector in zip(sample_sentences, sentence_embeddings):
  l1 = norm(vector)
  print(f"L2 norm of '{sentence}': is {l1:.4}")
```

![L2 norm code](img/9e7f7889063303c3cafba6759bae2cc3.png)

我们可以看到关于这些规范的两点：

1. L1 规范值在数值上接近，
2. L2 标准值加起来都是 1。

这可能看起来很奇怪，但是根据我们现在对向量的了解，让我们看看他们在 [Tensorflow 页面](https://web.archive.org/web/20221207160113/https://colab.research.google.com/github/tensorflow/hub/blob/master/examples/colab/semantic_similarity_with_tf_hub_universal_encoder.ipynb)上对使用嵌入是怎么说的：

看起来嵌入已经被规范化了（近似规范化，我不确定它们是什么意思，但是让我们假设它意味着它们被规范化了）。这意味着向量除以它们的大小，然后当我们得到 L2 范数时，它总是 1，也就是单位向量。

作为一个不同的例子，让我们用一个不同的模型来得到我们的向量的 L2 范数，这个模型没有以同样的方式归一化向量。有一个很棒的库可以做到这一点，叫做[快速句子嵌入](https://web.archive.org/web/20221207160113/https://github.com/oborchers/Fast_Sentence_Embeddings/blob/master/notebooks/Tutorial.ipynb)（FSE）。这些向量的 L2 范数不都是 1：

```py
for idx, sentence in enumerate(sample_sentences):
  l2 = norm(model.sv[idx])
  print(f"L2 norm of '{sentence}': is {l2:.4}")
```

![L2 norm code](img/0d3acb27733f4e0d032f8d1341bc9d20.png)

这告诉我们关于向量的什么？实际上，不多。它不擅长识别我们句子之间的语义差异。这可能表明向量的大小不是识别句子之间语义相似性的可靠方法。

### 内积

如果大小本身不能告诉我们很多关于向量的信息，让我们试试内积。记住，这是两个向量乘积的和：

```py
res = {}
for sen in sample_sentences:
    res[sen] = []

for i, s1 in enumerate(sample_sentences):
    for j, s2 in enumerate(sample_sentences):
        dot_prod = np.dot(sentence_embeddings[i], sentence_embeddings[j])
        res[s1].append(round(dot_prod, 3))

pd.DataFrame(res, index=[s for s in sample_sentences])
```

![Vectors - inner product](img/77d94a2b257d13e3692fa7b33e8f21ed.png)

得到每对句子的内积，我们可以看到，当它们相同时，我们得到 1，当它们不相同时，我们得到其他值。如果你看看我们的胡言乱语句子的分数，你可以看到我们对一些对得到一个负分。对于“*这个句子不应该与任何东西*相似”这个句子，我们也得到了低分。我们的鲍伊歌词句子和我们不太折衷的尝试确实产生了相对较高的分数，事实上是所有比较中最高的分数。也许我们毕竟有一些抒情的创造力。

### 余弦相似性

另一个得分是两个向量之间的余弦相似性得分。正如我们之前提到的，这忽略了向量的大小，所以它应该给内积一个不同的结果。但是请记住，我们的嵌入是标准化的，这意味着我们应该得到与内积相同的余弦相似性分数。知道这一点很有好处，因为如果要进行大量的相似性比较，内积运算会更有效。

```py
def get_cos_sim(sen1, sen2):
  sts_encode1 = embed(tf.constant([sen1]))
  sts_encode2 = embed(tf.constant([sen2]))
  cosine_similarities = tf.reduce_sum(tf.multiply(sts_encode1, sts_encode2), axis=1)
  return cosine_similarities

res = {}
for sen in sample_sentences:
    res[sen] = []

for i, s1 in enumerate(sample_sentences):
    for j, s2 in enumerate(sample_sentences):
        cosine = get_cos_sim(sample_sentences[i], sample_sentences[j])
        res[s1].append(round(cosine.numpy()[0], 3))

pd.DataFrame(res, index=[s for s in sample_sentences])
```

![Vectors - cosine](img/9f872d065eb02d14d4f68be06b6ba013.png)

而且看起来分数确实一样！

### 向量归一化

所以我们知道我们的嵌入已经被规范化了，或者，正如他们在 TF 页中所描述的，接近规范化了。在这种情况下，原始嵌入和我们对原始嵌入进行规范化应该没有区别。我们如何衡量这一点？为什么不用嵌入的大小，或者 L2 范数，就像我们之前做的那样。

```py
non_normed_vector = embed(tf.constant([sample_sentences[0]]))

normed_vector = tf.nn.l2_normalize(embed(tf.constant([sample_sentences[0]])), axis=1)

non_normed_vector - normed_vector
```

是的，这两个向量之间的差很小，所以看起来它们已经被归一化了。当我们归一化一个向量时，我们只是将向量中的每个元素除以它的大小。所以你也可以这样做：

```py
x = np.array([7, 6, 10])

nrm = norm(x)
print(f'Norm of vector {x} is {nrm}')
normal_array = x/nrm
print(f'The new normalized vecotr is {normal_array}')
print(f'And the norm of this new vector should be 1.... {norm(normal_array)}')
```

![Vectors - normalize code](img/098f43e483d584bc6a1813e367740384.png)

### 降维

当我们谈到向量空间时，我们注意到我们可以降低 512 维向量的维数，这样我们就可以将它们可视化。这是比较我们句子相似度的另一种方式。我们可以做像聚类这样的事情来识别哪些句子彼此相似。这是在大量句子之间寻找相似性的更好的方法，因为我们不需要在所有可能的组合之间进行成对比较。

`scikit-learn` 中提供了实现这一点的代码，因此您可以相对容易地减少我们嵌入的维度：

```py
from sklearn.decomposition import PCA
import plotly.express as px

def get_3d_viz(X, sentences):

    pca = PCA(n_components=3)
    pca_embed = pca.fit_transform(X)

    df = pd.DataFrame(columns=['x', 'y', 'z', 'word'])
    df['x'], df['y'], df['z'], df['sentence'] = pca_embed[:,0], pca_embed[:,1], pca_embed[:,2], sentences
    fig = px.scatter_3d(df, x='x', y='y', z='z', color='sentence')
    return(fig)

get_3d_viz(sentence_embeddings, sample_sentences)
```

这产生了一个很好的视觉效果，就像这样：

如果你看了上面的可视化，你可能会认为“*这个句子不应该和任何东西*相似”这个句子和我们的胡言乱语的句子看起来很接近，彼此很相似。然而，让我们转换一下我们的视觉，看看三维图像如何帮助我们更好地区分这些句子：

这样做，我们可以看到这些句子和我们的鲍伊歌词之间有一些距离，而我们自己模仿它的尝试是最接近的。正如我们的余弦相似性和内积分数所示。

这显示了能够将向量的维度降低到我们可以在 3d 中可视化的程度的好处。

## 摘要

那么，我们从向量的旋风之旅中学到了什么？希望你能看到我们在 ML 中使用向量的方式与你在学校或大学中学习向量的方式不同——尽管这些知识仍然很重要。向量的数学定义是我们深度学习算法下发生的事情的关键。

然而，关键的区别在于，我们在这些模型的输入和输出中使用向量的方式不同。当你看到一些关于特征向量或者向量的线性无关性的东西时，不要混淆。相反，要知道这些信息很重要，但是为了编码你的输入和使用你的输出向量，你并不真的需要这些信息。

你可以在积累使用向量的经验时涉猎这些知识，但是在 ML 的上下文中，知道你对管道的哪个阶段感兴趣是使用向量的关键。

## 参考

如果你想更深入地了解向量在 ML 中是如何使用的，下面的列表提供了一些很好的资源：

* 你可以在 MathInsight 上找到一个很好的向量概述，它提供了一些关于如何执行常见向量运算（如加法和减法）的几何描述
* 如果你想更好地描述向量规范和标准化，这是一篇很好的[文章](https://web.archive.org/web/20221207160113/https://paulrohan.medium.com/euclidean-distance-and-normalization-of-a-vector-76f7a97abd9)，它也涵盖了如何通过 `numpy` 在 Python 中实现这一点。
* 如果你想理解维数减少，那么看看这篇[文章](https://web.archive.org/web/20221207160113/https://learnche.org/pid/latent-variable-modelling/principal-component-analysis/geometric-explanation-of-pca)，它对 PCA 是如何工作的有一些很好的可视化。
* 这是多伦多大学计算机科学系的一个讲座，讲述不同类型的神经网络以及它们如何转换输入向量来识别模式。
* 这是[另一篇关于神经网络转换的伟大文章](https://web.archive.org/web/20221207160113/https://medium.com/wwblog/transformation-in-neural-networks-cdf74cbd8da8)，专门关注前馈网络并描述向量和矩阵如何参与这些操作。
