
```py
def calcDictDistance(word, numWords):
    file = open('1-1000.txt', 'r') 
    lines = file.readlines() 
    file.close()
    dictWordDist = []
    wordIdx = 0

    for line in lines: 
        wordDistance = levenshteinDistanceMatrix(word, line.strip())
        if wordDistance >= 10:
            wordDistance = 9
        dictWordDist.append(str(int(wordDistance)) + "-" + line.strip())
        wordIdx = wordIdx + 1

    closestWords = []
    wordDetails = []
    currWordDist = 0
    dictWordDist.sort()
    print(dictWordDist)
    for i in range(numWords):
        currWordDist = dictWordDist[i]
        wordDetails = currWordDist.split("-")
        closestWords.append(wordDetails[1])
    return closestWords
```

然后使用`split()`方法分割这个字符串，该方法返回一个包含两个元素的列表：第一个是距离，第二个是单词。这个单词被插入到由`calcDictDistance()`函数返回的`closestWords`列表中。现在这个功能被认为是完整的。

下面是一个调用`calcDictDistance()`函数的例子。搜索词是`pape`，匹配数是`3`。

```py
print(calcDictDistance("pape", 3))
```

上面代码的输出如下所示。Levenshtein 距离成功地帮助提出了好的建议，尤其是前两个词。通过这样做，用户不必输入完整的单词，只需输入一些区分该单词的字符，程序就能给出有助于自动完成或自动纠正的建议。

```py
page
paper
age
```

## 结论

本教程讨论了使用动态编程方法的 Levenshtein 距离的 Python 实现。我们首先创建了一个名为`levenshteinDistanceDP()`的函数，其中创建了一个 2d 距离矩阵来保存两个单词的所有前缀之间的距离。这个函数接受这两个单词作为输入，并返回一个代表它们之间距离的数字。

创建另一个名为`calcDictDistance()`的函数来构建 Levenshtein 距离的有用应用程序，其中用户提供一个单词，程序基于字典搜索返回最匹配的单词。这有助于在用户键入时自动完成或自动更正文本。
