
# Simple Factorial Program without Decorators

```
def fact(n):
    if n == 1:
        return 1
    else:
        return n * fact(n-1)
print(fact(6))
```

# Factorial Program with Memoization Using Decorators

```
def store_fact(f):
    storage = {}
    def inn(n):
        if n not in storage:
            storage[n] = f(n)
        return storage[n]
    return inn

@store_fact
def fact(n):
    if n == 1:
        return 1
    else:
        return n * fact(n-1)
print(fact(6))
```

**Output:** `720`

## 解释

上面的程序类似于其他讨论过的程序。记忆的唯一区别是递归操作甚至在结果存储在“存储器”中之后才发生。这意味着每次需要执行计算时，它首先检查结果是否存储在“存储器”中。如果它被存储，则该值被用作输出，否则该值被计算然后存储在存储器中。

## 结论

总之，本文涵盖了装饰函数的所有基础知识。我强烈建议阅读更多的文章，并使用 Python 程序应用这些概念，因为在这个主题上有许多程序可供您试验。

我希望你喜欢这篇文章。通过我的 [LinkedIn](https://www.linkedin.com/in/data-scientist-95040a1ab/) 和 [Twitter](https://twitter.com/amitprius) 联系我。

# 推荐文章

1. [8 Python 的主动学习见解收集模块](/8-active-learning-insights-of-python-collection-module-6c9e0cc16f6b?source=friends_link&sk=4a5c9f9ad552005636ae720a658281b1)
2. [NumPy:图像上的线性代数](/numpy-linear-algebra-on-images-ed3180978cdb?source=friends_link&sk=d9afa4a1206971f9b1f64862f6291ac0)
3. [Python 中的异常处理概念](/exception-handling-concepts-in-python-4d5116decac3?source=friends_link&sk=a0ed49d9fdeaa67925eac34ecb55ea30)
4. [熊猫:处理分类数据](/pandas-dealing-with-categorical-data-7547305582ff?source=friends_link&sk=11c6809f6623dd4f6dd74d43727297cf)
5. [超参数:机器学习中的 RandomSeachCV 和 GridSearchCV](/hyper-parameters-randomseachcv-and-gridsearchcv-in-machine-learning-b7d091cf56f4?source=friends_link&sk=cab337083fb09601114a6e466ec59689)
6. [用 Python 全面讲解了线性回归](https://medium.com/towards-artificial-intelligence/fully-explained-linear-regression-with-python-fe2b313f32f3?source=friends_link&sk=53c91a2a51347ec2d93f8222c0e06402)
7. [用 Python 充分解释了 Logistic 回归](https://medium.com/towards-artificial-intelligence/fully-explained-logistic-regression-with-python-f4a16413ddcd?source=friends_link&sk=528181f15a44e48ea38fdd9579241a78)
8. [数据分发使用 Numpy 与 Python](/data-distribution-using-numpy-with-python-3b64aae6f9d6?source=friends_link&sk=809e75802cbd25ddceb5f0f6496c9803)
9. [机器学习中的决策树 vs 随机森林](/decision-trees-vs-random-forests-in-machine-learning-be56c093b0f?source=friends_link&sk=91377248a43b62fe7aeb89a69e590860)
10. [用 Python 实现数据预处理的标准化](/standardization-in-data-preprocessing-with-python-96ae89d2f658?source=friends_link&sk=f348435582e8fbb47407e9b359787e41)
