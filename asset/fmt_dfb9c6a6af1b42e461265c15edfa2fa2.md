
为防止算术下溢，在我们的实现中，如同第 10.3 节，我们将用负对数和（即负对数似然，NLL）来替代乘积：

$$-\sum_{i=1}^{n} \log P(sw_i)$$

我们将最小化这个值。

### 13.4.1 初始类

对于这个描述，我们可以创建一个初始的 `Unigram` 类，它将使用以下模式进行预分词：

```
words = re.findall(r'\p{P}|[^\s\p{P}]+', text)
```

并且像 `WordPiece` 一样，我们在单词前添加 `'▁'` 前缀。

```
class Unigram():
    def __init__(self, uni_probs):
        self.uni_probs = uni_probs
        self.pattern = r'\p{P}|[^\s\p{P}]+'

    def pretokenize(self, text):
        words = re.findall(self.pattern, text)
        words = list(map(lambda x: '▁' + x, words))
        return words
```

然而，到目前为止，我们还不能创建一个 `Unigram` 对象，因为我们还没有单字概率的估计值。这将是下一节的主题。

### 13.4.2 估计概率

为了计算一种分词方式的似然性，我们需要估计子词的概率，例如 `$P(th)$`。由于一个词有多种可能的分词方式，我们不能直接估计这些概率。我们将迭代进行：

1. 首先，使用初始的 `BPE` 分词计算子词分布的估计值；
2. 然后，使用这些估计值找到能使单字概率最大化的单词分词方式；
3. 使用这种分词方式计算子词分布的新估计值；
4. 从步骤 2 开始重复此过程，直到子词概率分布收敛。

这个过程被称为**期望最大化**（expectation-maximization）。在实践中，我们只重复几次。

我们从第一步开始，使用 `BPE` 对文本进行分词。由于单字语言模型用 `__` 标记单词的开头，我们修改第 13.2 节中 `BPE` 类的预分词方法：

```
class BPE():
    def __init__(self, merge_cnt=200):
        self.merge_cnt = merge_cnt
        self.pattern = r'\p{P}|[^\s\p{P}]+'

    def pretokenize(self, text):
        words = re.findall(self.pattern, text)
        words = list(map(lambda x: '__' + x, words))
        return words
```

类的其余部分相同，我们可以拟合 `BPE` 模型：

```
bpe = BPE()
bpe.fit(text)
tokens = bpe.tokenize(text)
```

然后我们统计词频，并创建一个包含相对频率负对数的字典。我们使用这个函数：

```
def calc_nll(tokens):
    token_cnts = Counter(tokens)
    total_cnt = token_cnts.total()
    uni_probs = {token: -log(cnt/total_cnt) for
                 token, cnt in token_cnts.items()}
    return uni_probs
```

将其应用于语料库：

```
>>> uni_probs_bpe = calc_nll(tokens)
>>> uni_probs_bpe['her']
5.885
```

这些值足以运行第一次 `Unigram` 分词迭代。我们将在第 13.4.4 节中，当我们用初始频率对文本进行分词后，描述期望最大化的后续步骤。

### 13.4.3 寻找最佳分词

现在我们已经设计了一种构建初始词汇表的方法，让我们深入探讨单词分词。我们将研究两种技术：一种是暴力搜索所有可能的分词方式，另一种是使用 `Viterbi` 算法的更节省资源的方法。

#### 暴力搜索

给定一个单词，暴力算法会生成所有可能的子字符串序列。为此，我们用布尔值对字符间的分割点进行建模。在图 13.1 中，字符间的节点对应于起始节点和结束节点之间的节点，即 `$q_1$` 和 `$q_2$`。如果布尔值为 1，我们就在两个字符之间分割字符串。

通过改变所有值，我们枚举所有可能的分割。表 13.2 显示了 *the* 在 (`$q_1$`, `$q_2$`) 四种可能值下的子词。

现在让我们编写 `split_word()` 函数，它根据作为二进制数字字符串给出的分割点来分割 `string`。我们遍历分割点，如果值为 1 就创建一个新列表：

```
@staticmethod
def split_word(string, splitpoints):
    subwords = []
    prev_sp = 0
    for i, sp in enumerate(splitpoints, start=1):
        if sp == '1':
            subword = string[prev_sp:i]
            prev_sp = i
            subwords.append(subword)
    subword = string[prev_sp:]
    subwords.append(subword)
    return subwords
```

表 13.2 *the* 的可能分割，其中 `$q_1$` 和 `$q_2$` 是图 13.1 自动机中的节点。1 表示分割，0 表示不分割

| `$q_1$` | `$q_2$` | 结果分割 |
|---|---|---|
| 0 | 0 | ['the'] |
| 0 | 1 | ['th', 'e'] |
| 1 | 0 | ['t', 'he'] |
| 1 | 1 | ['t', 'h', 'e'] |

让我们将这个函数作为静态方法包含在 `Unigram` 类中。对于 *there*，我们将分割点建模为四个布尔值的字符串，例如 `'0110'`：

```
>>> Unigram.split_word('there', '0110')
['th', 'e', 're']
```

为了生成二进制数字字符串，如 `'0110'`，我们将使用 Python 的格式化字符串字面量。这些字面量由一个 `f` 前缀和一个用花括号括起来的内容组成，`f'{number:formatting}'`。内容是一个带有格式规范的数字。格式说明符是一种迷你语言，有许多选项。这里我们将使用字面量：`f'{number:0{number_of_bits}b}'`，它表示将数字格式化为指定位数的二进制数，并用零填充。

对于一个有 *n* 个字符的单词，我们有 `$2^{n-1}$` 个对应于可能分割点的二进制数字序列。这是幂集的一个变体，这里应用于子序列。为了创建分词方式，我们生成从 0 到 `$2^{n-1}$` 的所有数字，这些数字用 `$n-1$` 位编码，然后调用 `Unigram.split_word()`：

```
word = 'there'
cnt_sp = len(word) - 1
candidates = []
for i in range(2**cnt_sp):
    splitpoints = f'{i:0{cnt_sp}b}'
    candidates += [Unigram.split_word(word, splitpoints)]
candidates
```

结果如下：

```
[['there'],
 ['ther', 'e'],
 ['the', 're'],
 ['the', 'r', 'e'],
 ...
 ['t', 'h', 'e', 'r', 'e']]
```

现在我们有了这些序列，就可以计算单词分词的最大似然性，或者在这里是最小的对数和。我们的暴力分词器生成所有分词方式，评估它们的似然性，并返回最可能的一种。我们将单词长度限制为 20 个字符。

```
def encode(self, word):
    cnt_sp = len(word) - 1
    if cnt_sp > 20:
        return list(word)
    candidates = []
    for i in range(2**cnt_sp):
        splitpoints = f'{i:0{cnt_sp}b}'
        candidates += [Unigram.split_word(word, splitpoints)]
    return min(
        [(cand,
          sum(map(lambda x: self.uni_probs.get(x, 1000), cand))
          ) for cand in candidates],
        key=lambda x: x[1])
```

当某个片段不在词汇表中时，我们为其分配一个极不可能的值：1000。然后我们使用以下方法对文本进行分词：

```python
def tokenize(self, text):
    cache = {}
    nll_text = 0.0
    tokenized_text = []
    words = self.pretokenize(text)
    for word in words:
        if word not in cache:
            cache[word] = self.encode(word)
        subwords, nll = cache[word]
        tokenized_text += subwords
        nll_text += nll
    return tokenized_text, nll_text
```

这种暴力搜索具有指数级复杂度。这使得它在大多数实际应用中代价高昂且无法使用。在下一节中，我们将介绍维特比算法（`Viterbi`, 1967），它将为我们提供解决方案。

#### 维特比算法

我们的第二个算法将从一个空列表开始，并逐步添加子词。它将评估不完整序列的可能性，并剔除那些没有机会最大化可能性的序列。

以 *there* 为例。在两个字符之后，我们可以比较两种分词方式：`['__t', 'h']` 和 `['__th']`。在荷马作品上使用 `BPE` 训练后，`__t`、`h` 和 `__th` 的负对数似然值分别为 5.11、5.25 和 5.57。在此分词阶段，5.11 + 5.25 = 10.36 不可能优于 5.57。因此我们可以舍弃 `['__t', 'h']`。我们将存储中间结果，即在索引 2 处的最佳分词 `['__th']`，并在处理单词的后续部分时重用它。这就是维特比算法（`Viterbi`, 1967）的思想。用维特比的话来说，我们将索引 *i* 处的中间结果称为“幸存者”。

作为数据结构，给定一个包含 *n* 个字符的单词，我们将使用两个列表：一个用于存储索引 *i* 处的幸存子词 *swords*，另一个用于存储最小负对数似然值 *min_nlls*。我们用从索引 *i* 到末尾截断的输入单词 *word[:i]*（即越来越长的前缀）初始化第一个列表，用这些子词的负对数似然值初始化第二个列表。

按照我们的示例，我们用两个循环实现该算法。第一个循环使用索引 *i* 遍历单词的字符；第二个循环使用索引 *j* 从 1 遍历到 *i*，并计算子词 *word[j:i]* 的似然值。如果得到的分词更好，我们就更新索引 *i* − 1 处单词的 NLL。这里我们使用了一种动态规划技术：我们不是重新计算负对数似然值，而是从列表中查找它们。

最终，当我们到达单词末尾时，我们提取子词。为此，我们从末尾开始，那里有最后一个子词。我们移除导致此最后一个子词的不完整序列。我们重复此过程，直到到达列表的开头。

```python
def encode(self, word):
    n = len(word)
    swords = [word[:i] for i in range(1, n + 1)]
    min_nlls = [self.uni_probs.get(sword, 1000.0) for sword in swords]

    for i in range(2, n + 1):
        for j in range(1, i):
            sword = word[j:i]
            nll = self.uni_probs.get(sword, 1000.0) + min_nlls[j - 1]
            if min_nlls[i - 1] > nll:
                min_nlls[i - 1] = nll
                swords[i - 1] = sword
    # 回溯
    final_swords = [swords.pop()]
    while True:
        for i in range(len(final_swords[-1]) - 1):
            swords.pop()
        if swords:
            final_swords += [swords.pop()]
        else:
            break
    return final_swords[::-1], min_nlls[-1]
```

我们用新的方法替换了暴力编码方法：

```python
>>> unigram = Unigram(uni_probs_bpe)
>>> unigram.encode('therefore')
(['ther', 'e'], 10.34257257624196)
>>> unigram.tokenize('Sit careless in the shade')
(['__S', 'it', '__c', 'a', 're', 'le', 's', 's', '__in', '__the', '__sh', 'ad', 'e'], 61.6840259320422)
```

### 13.4.4 期望最大化（EM）

在第 13.4.2 节中，我们概述了如何估计概率。现在我们已经使用 `BPE` 估计值（`uni_probs_old`）进行了第一次分词，我们可以重新计算新的估计值（`uni_probs_new`）。这对应于下面的函数。

```python
def em(text, uni_probs_old):
    cache = {}
    tokens = []
    unigram = Unigram(uni_probs_old)
    words = unigram.pretokenize(text)
    for word in words:
        if word not in cache:
            cache[word] = unigram.encode(word)[0]
        tokens += cache[word]
    uni_probs_new = calc_nll(tokens)
    return uni_probs_new
```

然后我们可以重新应用分词并重复此过程几次，这里是 5 次，或者直到估计值收敛，即在两次分词之间不再变化。

```python
uni_probs = dict(uni_probs_bpe)
for _ in range(5):
    uni_probs = em(words, uni_probs)
```

### 13.4.5 创建词汇表

最后，到目前为止，我们还不知道用于 `unigram` 分词的最优子词词汇表。在前面的章节中，我们假设可以通过 `BPE` 获得它。但这仅仅是一种近似。对于给定的词汇表大小，我们需要生成并测试所有可能的子词组合才能找到它。在实践中，这是不可能的。

作为一种可行的实现，`Kudo` (2018) 提出从最终词汇表的超集开始，该超集通过另一种方法（这里是 `BPE`）获得。这个超集 `$V$` 是种子词汇表，其大小应足够大，以确保它包含最优子集。然后，我们按照对语言模型质量最不重要的顺序从 `$V$` 中移除单词，直到达到所需大小。我们始终保留长度为 1 的子词，以避免出现词汇表外的单词。

我们逐步实现消除过程：对于所有子词 `$sw_i \in V$`，我们在一个移除了该子词的词汇表 `$V \setminus \{sw_i\}$` 的语料库上计算 NLL 值：

$$\text{NLL}(\text{corpus}, V \setminus \{sw_i\}).$$

我们用这个损失方程来衡量 `$sw_i$` 对语言模型性能的贡献：

$$L_{\text{corpus}}(V \setminus \{sw_i\}, V) = \text{NLL}(\text{corpus}, V \setminus \{sw_i\}) - \text{NLL}(\text{corpus}, V),$$

即没有它我们会损失多少。

高损失意味着语言模型在包含 `$sw_i$` 时更好，因为似然值降低了（记住我们使用的是负似然值）。低或负损失意味着 `$sw_i$` 影响很小，甚至会降低语言模型的性能，我们可以将其舍弃。

为了构建最终词汇表，我们对 NLL 值进行排序，并移除产生最低值的一个或多个子词：

$$\arg \min_i \text{NLL}(\text{corpus}, V \setminus \{sw_i\}).$$

我们对新的词汇表应用期望最大化算法，以计算剩余子词的概率估计。我们重复这些步骤，直到达到所需的大小。

### 13.5 SentencePiece 分词器

`SentencePiece` (`Kudo & Richardson`, 2018) 是一个最终的子词分词器，使用 `BPE` 或 `unigram` 语言模型。与前面算法的主要区别在于没有预分词。这对于像中文和日文这样单词之间没有空格的语言尤其有用。`SentencePiece` 将空格视为其他字符。
