
ia, and how the best plans of Mr. Sherlock Holmes were beaten by a woman's

I had called upon my friend, Mr. Sherlock Holmes, one day in the autumn of
and discontent upon his features. Sherlock Holmes' quick eye took in my occu
t as I have been telling you, Mr. Sherlock Holmes, " said Jabez Wilson, mop
e of this obliging youth?" asked Sherlock Holmes. " His name is Vincent Spa
IS DISSOLVED. October 9, 1890." Sherlock Holmes and I surveyed this curt an
d client carried on his business. Sherlock Holmes stopped in front of it with
own stupidity in my dealings with Sherlock Holmes. Here I had heard what he
" " I think you will find, " said Sherlock Holmes, " that you will play for
and I will follow in the second." Sherlock Holmes was not very communicative
jump, and I'll swing for it!" Sherlock Holmes had sprung out and seized t
IDENTITY " My dear fellow, " said Sherlock Holmes as we sat on either side of
ant-man behind a tiny pilot boat. Sherlock Holmes welcomed her with the easy
nsult me in such a hurry?" asked Sherlock Holmes, with his finger-tips toge

上述示例显示了所有*Sherlock*的出现情况，表明*Sherlock*是文本文档中与姓氏*Holmes*相关联的一个特殊单词。

让我们看看同一文学作品中*extreme*的用法：

```
# Check concordance of word "extreme"
tholmes.concordance("extreme")
```

Displaying 9 of 9 matches:

may trust with a matter of the most extreme importance. If not, I should much
ng red head, and the expression of extreme chagrin and discontent upon his fea
ternately asserted itself, and his extreme exactness and astuteness represente
e swing of his nature took him from extreme languor to devouring energy; and,
olice reports realism pushed to its extreme limits, and yet the result is, it
of an English provincial town. His extreme love of solitude in England suggest
ion, and that in his haste and the extreme darkness he missed his path and wal
for my coming at midnight, and his extreme anxiety lest I should tell anyone o
like one who has been driven to the extreme limits of his reason. Then, sudd

语境分析技术是学习语法、单词或短语的方法，称为英语用法，也称为通过示例学习。在这个例子中，我们学习了如何在各种情况和场景中使用单词*extreme*。

```
tholmes.similar("extreme")
dense gathering
```

```
# Check concordance of word "extreme" in text2
text2.concordance("extreme")

Displaying 4 of 4 matches:
n another day or two perhaps; this extreme mildness can hardly last longer --
ng her that he was kept away by the extreme affection for herself, which he co
of his brother, and lamenting the extreme GAUCHERIE which he really believed
y which had been leading her to the extreme of languid indolence and selfish re
```

```
# Check similar word "extreme" in text2
text2.similar("extreme")

family centre good opinion life death loss house society children
attachment wishes interest goodness heart comfort cheerfulness
existence marriage son
```

```
# Check concordance word "extreme" in text4
text4.concordance ("extreme")

Displaying 3 of 3 matches:
vigilance no Administration by any extreme of wickedness or folly can very ser
ent, and communication between the extreme limits of the country made easier t
the politics of petty bickering and extreme partisanship they plainly deplore.
```

```
# Check similar word "extreme" in text4
text4.similar("extreme")

one other just hope motives act people agency system right form loss
length knowledge science portion quarter narrowest requisite member
```

这表明*extreme*的用法因作者和文本类型而异，例如，它在*《福尔摩斯探案集》*中的风格与简·奥斯汀（1775–1817）的*《理智与情感》*中的用法不同，后者更为生动，但在*《就职演说语料库》*中则具有标准且固定的用法。

*common_contexts()*方法用于检查两个或多个单词共享的语境。*《福尔摩斯探案集》*用于检查两个单词*extreme*和*huge*的共同语境。

首先，从对象*tholmes*调用`common_contexts()`函数。

```
[23]
# Check common contexts on tholmes
tholmes.common_contexts(["extreme","huge"])
No common contexts were found
```

这意味着在分析*《福尔摩斯探案集》*中的*extreme*和*huge*后，未找到共同的语境含义。

调用这两个单词的*concordance()*函数，并对照提取的模式进行检查，如下所示：

```
[24]
# Check concordance word "extreme" in tholmes
tholmes.concordance("extreme")
Displaying 9 of 9 matches:
may trust with a matter of the most extreme importance. If not, I should much
ng red head, and the expression of extreme chagrin and discontent upon his fea
ternately asserted itself, and his extreme exactness and astuteness represente
e swing of his nature took him from extreme languor to devouring energy; and,
olice reports realism pushed to its extreme limits, and yet the result is, it
of an English provincial town. His extreme love of solitude in England suggest
ion, and that in his haste and the extreme darkness he missed his path and wal
for my coming at midnight, and his extreme anxiety lest I should tell anyone o
like one who has been driven to the extreme limits of his reason. Then, sudd
```

```
[25]
# Check concordance word "huge" in tholmes
tholmes.concordance("huge")
```

显示 11 个匹配项中的 11 个：

他用了一大撮鼻烟来提神。“请继续，”他打开第三扇门后，进入一个巨大的地窖或酒窖，里面堆满了铅。一切都会好起来的。有一个巨大的错误，可能需要一些时间……一个小的、像办公室一样的房间，桌上放着一本巨大的账簿，还有一部电话……突然猛地打开，一个巨大的人影出现在门口，用他巨大的棕色双手把它弯成了弧形。“记住，你必须……”格里姆斯比·罗伊洛特驾车经过，他巨大的身影在小路旁若隐若现……我无精打采地躺在一边，看着信封上巨大的纹章和字母组合，”我懊恼地指着角落里一个巨大的包裹说。“我不得不……下垂的下巴，黑色的口鼻，巨大的突出的骨头。它慢慢地走着，匆匆跟在我们身后。那是只巨大的、饿坏了的野兽，它的黑色口鼻……

![](img/88d4660cb765070eb78d07634d6263a6_302_0.png)

+   你能看出这在以下方面有多重要吗？

1. 自然语言处理？

2. 英语使用和技术写作？

![](img/88d4660cb765070eb78d07634d6263a6_302_1.png)

+   **研讨会 1.1 使用 NLTK 进行简单文本处理**

1. 尝试使用`concordance()`、`similar()`和`common_contexts()`函数来查找另外两个常用词的用法。

2. 比较它们在四个来源中的用法：*《白鲸记》*、*《理智与情感》*、*《就职演说语料库》*和*《华尔街日报》*。

3. 是否存在任何模式？

4. 它们在英语使用方面有何不同？

## 11.8 使用词汇离散图进行文本分析

在上一个研讨会中，我们学习了文本分析以研究词模式和常见上下文。

Python NLTK 中的*离散图*用于识别整个文档中关键词的出现频率。

### 11.8.1 什么是词汇离散图？

*离散度*是基础统计中每个点偏离平均值的量化。

NLTK*离散图*生成一个显示单词在文本中分布情况的图表。*词汇离散度*用于指示语料库（文本文档）中出现的单词（词符）的同质性，通过 NLTK 中的`dispersion_plot()`实现。

首先，让我们使用 NLTK book 对象调用函数*dispersion_plot*()。

注意：此函数之前需要安装 pylab。

以下示例使用`text1`来验证*dispersion_plot*()的基本信息。

```
[26] text1.dispersion_plot?
Signature: text1.dispersion_plot(words)
Docstring:
Produce a plot showing the distribution of the words through the text.
Requires pylab to be installed.
:param words: The words to be plotted
:type words: list(str)
:seealso: nltk.draw.dispersion_plot()
File: d:\anaconda3\envs\py311nlp\lib\site-packages\nltk\text.py
Type: method
```

### 11.8.2 使用《理智与情感》进行上下文词汇离散图分析

在文学作品中，积极词汇（如*good*、*happy*和*strong*）与消极词汇（如*bad*、*sad*或*weak*）是否存在任何词汇模式？

> 研讨会 1.2 使用《理智与情感》进行上下文词汇离散图分析

使用`dispersion_plot`绘制来自*《理智与情感》*的*词汇离散图*关键词：*good*、*happy*、*strong*、*bad*、*sad*和*weak*。

1. 研究积极关键词和消极关键词之间的任何词汇模式。

2. 对照*《白鲸记》*检查这些模式，看看这种模式是否出现并解释原因。

3. 选择另外两个情感关键词，看看这种模式是否仍然有效。

```
[27] text2.dispersion_plot(["good", "happy", "strong",
    "bad", "sad", "weak"])
```

![](img/88d4660cb765070eb78d07634d6263a6_303_0.png)

### 11.8.3 使用《就职演说语料库》进行随时间变化的词汇离散图分析

词汇使用分析书面英语中单词模式随时间的变化。过去 220 年美国总统发表的*《就职演说语料库》*是 NLTK book 库中的一个文本文档，用于研究本次研讨会中关键词*war*、*peace*、*freedom*和*united*的词汇离散图模式变化。

+   研讨会 1.3 使用《就职演说语料库》进行随时间变化的词汇离散图分析

1. 使用`dispersion_plot`调用*《就职演说语料库》*的词汇离散图。

2. 研究并解释关键词*America*、*citizens*、*democracy*、*freedom*、*war*、*peace*、*equal*、*united*的词汇模式变化。

3. 选择任意两个有意义的关键词，检查其词汇模式变化。

```
text4.dispersion_plot(["America" ,"citizens" ,"democracy", "freedom", "war", "peace", "equal", "united"])
```

![](img/88d4660cb765070eb78d07634d6263a6_304_0.png)

## 11.9 使用 NLTK 进行自然语言处理中的分词

### 11.9.1 自然语言处理中的分词是什么？

一个*词符*可以是单词、单词的一部分、字符、数字、标点符号或符号。它是一个主要组成部分，也是一项复杂的自然语言处理任务，因为每种语言都有自己的语法结构来生成语法和句法规则。

![](img/88d4660cb765070eb78d07634d6263a6_305_0.png)

图 11.5 示例话语 "Jane lent $100 to Peter early this morning" 的分词示例

分词是自然语言处理的一个过程，它将文本、文档或语音中的句子/话语分割成称为*词符*的块。通过使用分词，可以形成文档或语料库的词汇表。句子/话语*Jane lent $100 to Peter early this morning*的分词如图 11.5 所示。

NLTK 提供了使用`tokenize()`函数对任何文本字符串进行分词的灵活性，如下所示：

```
[29]
# 创建话语 3 (utt3) 并执行分词
utt3 = 'Jane lent $100 to Peter early this morning.'
wtokens = nltk.word_tokenize(utt3)
wtokens
['Jane', 'lent', '$', '100', 'to', 'Peter', 'early', 'this', 'morning', '.']
```

### 11.9.2 Tokenize() 与 Split() 的区别

Python 提供了`split()`函数，如第 11.1 节所述，用于将文本句子分割成单词。让我们看看它与`Tokenize()`函数的工作方式有何不同。
