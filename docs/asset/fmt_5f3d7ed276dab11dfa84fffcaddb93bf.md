
如果输出文件夹还不存在，我们将创建它（**行 104 和 105**）。每个历元的损失被标绘并保存在输出文件夹中（**第 108-112 行**）。

```py
# apply dimensional reductionality using tsne for the
# representation matrices
tsneEmbed = (
  TSNE(n_components=2)
  .fit_transform(centerVectorMatrix.numpy())
)
tsneDecode = (
  TSNE(n_components=2)
  .fit_transform(contextVectorMatrix.numpy())
)

# initialize a index counter
indexCount = 0 

# initialize the tsne figure
plt.figure(figsize=(25, 5))

# loop over the tsne embeddings and plot the corresponding words
print("[INFO] Plotting TSNE Embeddings...")
for (word, embedding) in tsneEmbed[:100]:
  plt.scatter(word, embedding)
  plt.annotate(indexToVocab[indexCount], (word, embedding))
  indexCount += 1
plt.savefig(config.SKIPGRAM_TSNE)
```

如同对 CBOW 图所做的，我们应用维数约简并在 2D 空间中绘制单词（**行 114-137**）。

---

### 可视化结果

让我们来看看损失（**图 4 和图 5**）。

不要被损失值震惊。如果从分类的角度来看，每个窗口都有不同的标签。损失肯定会很大，但谢天谢地，它已经降到了一个相当可观的价值。

对于跳格损耗来说，想法是类似的，但是因为我们有一个输入的多个输出，损耗下降得更快。

再来看嵌入空间本身（**图 6 和图 7**）。

CBOW 嵌入空间相当分散，很少形成视觉联想。如果我们仔细观察，我们可能会发现类似的上下文单词，如组合在一起的年份等，但一般来说，结果并不是那么好。

Skip-Gram 嵌入空间要好得多，因为我们可以看到已经形成的几个可视单词分组。这表明在我们特定的小数据集实例中，Skip-Gram 工作得更好。

---

---

## 汇总

Word2Vec 本质上是理解 NLP 中表征学习的一个重要里程碑。它提出的想法非常直观，为教会计算机如何理解单词的含义这一问题提供了有效的解决方案。

最棒的是，数据为我们做了大部分工作。这些关联是根据一个词与另一个词一起出现的频率形成的。虽然近年来出现了许多更好的算法，但嵌入空间的影响在所有这些算法中都可以找到。

---

### 引用信息

**Chakraborty，d .**“word 2 vec:自然语言处理中的嵌入研究”， *PyImageSearch* ，P. Chugh，A. R. Gosthipaty，S. Huot，K. Kidriavsteva，R. Raha，A. Thanki 编辑。，2022 年，[https://pyimg.co/2fb0z](https://pyimg.co/2fb0z)

```py
@incollection{Chakraborty_2022_Word2Vec,
  author = {Devjyoti Chakraborty},
  title = {{Word2Vec}: A Study of Embeddings in {NLP}},
  booktitle = {PyImageSearch},
  editor = {Puneet Chugh and Aritra Roy Gosthipaty and Susan Huot and Kseniia Kidriavsteva and Ritwik Raha and Abhishek Thanki},
  year = {2022},
  note = {https://pyimg.co/2fb0z},
}
```

---

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！**
