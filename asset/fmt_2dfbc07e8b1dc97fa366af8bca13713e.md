
| 0 | `xxbos xxmaj about thirty minutes into the film , i thought this was one of the weakest " xxunk ever because it had the usual beginning ( a murder happening , then xxmaj columbo coming , inspecting everything and interrogating the main suspect ) squared ! xxmaj it was boring because i thought i knew everything already . \n\n xxmaj but then there was a surprising twist that turned this episode into` | `xxmaj about thirty minutes into the film , i thought this was one of the weakest " xxunk ever because it had the usual beginning ( a murder happening , then xxmaj columbo coming , inspecting everything and interrogating the main suspect ) squared ! xxmaj it was boring because i thought i knew everything already . \n\n xxmaj but then there was a surprising twist that turned this episode into a` |

| 1 | `yeon . xxmaj these two girls were magical on the screen . i will certainly be looking into their other films . xxmaj xxunk xxmaj jeong - ah is xxunk cheerful and hauntingly evil as the stepmother . xxmaj finally , xxmaj xxunk - su xxmaj kim gives an excellent performance as the weary , broken father . \n\n i truly love this film . xxmaj if you have yet to see` | `. xxmaj these two girls were magical on the screen . i will certainly be looking into their other films . xxmaj xxunk xxmaj jeong - ah is xxunk cheerful and hauntingly evil as the stepmother . xxmaj finally , xxmaj xxunk - su xxmaj kim gives an excellent performance as the weary , broken father . \n\n i truly love this film . xxmaj if you have yet to see '` |

| 2 | `tends to be tedious whenever there are n't any hideous monsters on display . xxmaj luckily the gutsy killings and eerie set designs ( by no less than xxmaj bill xxmaj paxton ! ) compensate for a lot ! a nine - headed expedition is send ( at hyper speed ) to the unexplored regions of space to find out what happened to a previously vanished spaceship and its crew . xxmaj` | `to be tedious whenever there are n't any hideous monsters on display . xxmaj luckily the gutsy killings and eerie set designs ( by no less than xxmaj bill xxmaj paxton ! ) compensate for a lot ! a nine - headed expedition is send ( at hyper speed ) to the unexplored regions of space to find out what happened to a previously vanished spaceship and its crew . xxmaj bad` |

| 3 | `movie just sort of meanders around and nothing happens ( i do n't mean in terms of plot - no plot is fine , but no action ? xxmaj come on . ) xxmaj in hindsight , i should have expected this - after all , how much can really happen between 4 teens and a bear ? xxmaj so although special effects , acting , etc are more or less on` | `just sort of meanders around and nothing happens ( i do n't mean in terms of plot - no plot is fine , but no action ? xxmaj come on . ) xxmaj in hindsight , i should have expected this - after all , how much can really happen between 4 teens and a bear ? xxmaj so although special effects , acting , etc are more or less on par` |

| 4 | `greetings again from the darkness . xxmaj writer / xxmaj director ( and xxmaj wes xxmaj anderson collaborator ) xxmaj noah xxmaj baumbach presents a semi - autobiographical therapy session where he unleashes the anguish and turmoil that has carried over from his childhood . xxmaj the result is an amazing insight into what many people go through in a desperate attempt to try and make their family work . \n\n xxmaj` | `again from the darkness . xxmaj writer / xxmaj director ( and xxmaj wes xxmaj anderson collaborator ) xxmaj noah xxmaj baumbach presents a semi - autobiographical therapy session where he unleashes the anguish and turmoil that has carried over from his childhood . xxmaj the result is an amazing insight into what many people go through in a desperate attempt to try and make their family work . \n\n xxmaj the` |

然后我们有一个便捷方法，可以直接从中获取一个`Learner`，使用与之前相同的`AWD_LSTM`架构。我们使用准确率和困惑度作为指标（后者是损失的指数），并设置默认的权重衰减为`0.1`。`to_fp16`将`Learner`置于混合精度模式，这将有助于在具有`Tensor Core`的GPU上加速训练：

```python
learn = language_model_learner(
    dls_lm, AWD_LSTM, metrics=[accuracy, Perplexity()],
    path=path, wd=0.1).to_fp16()
```

默认情况下，预训练的`Learner`处于冻结状态，这意味着只有模型的头部会进行训练，而主体部分保持冻结。我们在此展示`fine_tune`方法背后的原理，并使用`fit_one_cycle`方法来拟合模型：

```
learn.fit_one_cycle(1, 1e-2)
```

| epoch | train_loss | valid_loss | accuracy | perplexity | time |

|---|---|---|---|---|---|

| 0 | 4.120048 | 3.912788 | 0.299565 | 50.038246 | 11:39 |

这个模型训练需要一些时间，所以这是一个讨论保存中间结果的好机会。

你可以像这样轻松保存模型的状态：

```
learn.save('1epoch')
```

这将在`learn.path/models/`目录下创建一个名为`1epoch.pth`的文件。如果你想在另一台机器上以相同方式创建`Learner`后加载模型，或者稍后恢复训练，你可以使用以下命令加载此文件的内容：

```
learn = learn.load('1epoch')
```

然后我们可以在解冻后微调模型：

```
learn.unfreeze()
learn.fit_one_cycle(10, 1e-3)
```

| epoch | train_loss | valid_loss | accuracy | perplexity | time |

|---|---|---|---|---|---|

| 0 | 3.893486 | 3.772820 | 0.317104 | 43.502548 | 12:37 |

| 1 | 3.820479 | 3.717197 | 0.323790 | 41.148880 | 12:30 |

| 2 | 3.735622 | 3.659760 | 0.330321 | 38.851997 | 12:09 |

| 3 | 3.677086 | 3.624794 | 0.333960 | 37.516987 | 12:12 |

| 4 | 3.636646 | 3.601300 | 0.337017 | 36.645859 | 12:05 |

| 5 | 3.553636 | 3.584241 | 0.339355 | 36.026001 | 12:04 |

| 6 | 3.507634 | 3.571892 | 0.341353 | 35.583862 | 12:08 |

| 7 | 3.444101 | 3.565988 | 0.342194 | 35.374371 | 12:08 |

| 8 | 3.398597 | 3.566283 | 0.342647 | 35.384815 | 12:11 |

| 9 | 3.375563 | 3.568166 | 0.342528 | 35.451500 | 12:05 |

完成此操作后，我们保存模型中除最后一层（该层将激活转换为选择词汇表中每个词的概率）之外的所有部分。不包括最后一层的模型称为编码器。我们可以使用`save_encoder`来保存它：

```
learn.save_encoder('finetuned')
```

![](img/bef2737432932b89d3973fb5f01f26fa_63_0.png)

## 那是宝可梦？编码器

编码器是NLP模型中将输入文本映射到我们用于解决NLP任务的某些张量的部分。编码器本身不特定于任何任务，通常与“解码器”或“头部”结合使用，后者用于将向量映射到特定任务的数据结构。

在使用它来微调评论分类器之前，我们可以使用我们的模型生成随机评论——因为它被训练来猜测句子的下一个词是什么，我们可以用它来写新的评论：

```
TEXT = "I liked this movie because"
N_WORDS = 40
N_SENTENCES = 2
preds = [learn.predict(TEXT, N_WORDS, temperature=0.75)
         for _ in range(N_SENTENCES)]

print("\n".join(preds))
```

i liked this movie because of its story and characters . The story line was very strong , very good for a sci - fi film . The main character , Alucard , was very well developed and brought the whole story

i liked this movie because i like the idea of the premise of the movie , the ( very ) convenient virus ( which , when you have to kill a few people , the " evil " machine has to be used to protect

在电影评论上微调语言模型后，我们现在可以修改它来*分类*这些评论。其思想是，此时，如果模型“足够聪明”能够预测下一个词，那么它*一定*能够执行简单的正面/负面分类。

## 训练文本分类器

使用与之前相同的方法，我们可以再次加载IMDb数据集，但这次我们将将其用于文本分类。请注意，我们将词汇表作为参数传入。这是为了确保文本分类器理解与语言模型训练时相同的词集：

```
dls_clas = TextDataLoaders.from_folder(
    untar_data(URLs.IMDB), valid='test',
    text_vocab=dls_lm.vocab)
```

然后我们可以像之前一样定义我们的文本分类器：

```
learn = text_classifier_learner(dls, AWD_LSTM, drop_mult=0.5, metrics=accuracy)
```

不同之处在于，在训练之前，我们加载之前的编码器：

```
learn = learn.load_encoder('finetuned')
```

最后一步是使用判别性学习率和*渐进解冻*进行训练。在计算机视觉中，我们通常一次性解冻整个模型，但对于NLP分类器，我们发现一次解冻几层会产生真正的差异：

```
learn.fit_one_cycle(1, 2e-2)
```

| epoch | train_loss | valid_loss | accuracy | time |

|---|---|---|---|---|

| 0 | 0.347427 | 0.184480 | 0.929320 | 00:33 |

仅在一个周期内，我们就获得了与第一部分训练相同的结果——还不错！我们可以将`-2`传递给`freeze_to`以冻结除最后两个参数组之外的所有层：

```
learn.freeze_to(-2)
learn.fit_one_cycle(1, slice(1e-2/(2.6**4),1e-2))
```

| epoch | train_loss | valid_loss | accuracy | time |

|---|---|---|---|---|

| 0 | 0.247763 | 0.171683 | 0.934640 | 00:37 |

然后我们可以再解冻一些层，并继续训练：

```
learn.freeze_to(-3)
learn.fit_one_cycle(1, slice(5e-3/(2.6**4),5e-3))
```

| epoch | train_loss | valid_loss | accuracy | time |

|---|---|---|---|---|

| 0 | 0.193377 | 0.156696 | 0.941200 | 00:45 |

最后，我们可以解冻整个模型，并让其训练所有层以获得准确率的最终提升：

```
learn.unfreeze()
learn.fit_one_cycle(2, slice(1e-3/(2.6**4),1e-3))
```

| epoch | train_loss | valid_loss | accuracy | time |

|---|---|---|---|---|

| 0 | 0.172888 | 0.153770 | 0.943120 | 01:01 |

| 1 | 0.161492 | 0.155567 | 0.942640 | 00:57 |

现在，你有了一个文本分类模型，它可以根据评论的原始文本内容准确预测电影评论是正面还是负面。理解了`fastai` API后，你现在应该能够在你选择的数据集上实现自己的文本分类器。
