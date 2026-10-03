
# 多元回归任务的转换器

## 池化方法性能对比

*   看起来**平均最大池**提供了最好的性能，但是**平均池**非常接近。由于平均最大池的容量是平均池的两倍，我们将选择平均编码来微调转换器
*   我们语料库中效率最低的池方法是**最大池**
*   对于分析度量的所有表示，词汇是最容易估计的目标（最低的 RMSE），而内聚是最难估计的目标（最高的 RMSE）

## 预测推断方法

为了推断新的预测，我的一个朋友 [Mathurin Aché](https://www.kaggle.com/mathurinach) ，他也是一个伟大的数据科学家和 Kaggle 大师，教了我两个方法：

1.  使用 CV 模型来预测新的数据：对预测进行平均可以**减少方差**但是会增加每个样本时间的预测，如果我们必须部署这种方法，我们必须保存所有的 CV 模型
2.  对整个训练数据训练一次保留的模型，然后预测新的预测，这可能会稍微增加泛化误差，但在部署的情况下（预测时间和要监视的单个模型）建议这样做

只要我们处于 Kaggle 竞争环境中，我们就选择第一种方法，使用均值-最大值池：

```
import glob
# init output with zeros
xgb_infer = np.zeros((len(test), len(label_cols)))
for model_path in glob.glob("./xgb_mean_max_pooling_*.pkl"):
    print(f"load {model_path} model")
    xgb_model = joblib.load(model_path)
    emb = normalize(
        test_embeddings["mean_max_pooling"], 
        p=1.0, 
        dim = 1
    ).cpu()
    # add fold model prediction
    xgb_infer = np.add(xgb_infer, xgb_model.predict(emb))
# devide by the number of folds
xgb_infer = xgb_infer*(1/N_FOLDS)
```

## 学分

我在这一部分的工作受到了这些优秀资源的启发，请不要犹豫去查阅它们：

*   [**@rhtsingh** 笔记本](https://www.kaggle.com/code/rhtsingh/utilizing-transformer-representations-efficiently)：探索变压器表象的不同方式
*   [**@Y.NAKAMA** 笔记本](https://www.kaggle.com/code/yasufuminakama/fb3-deberta-v3-base-baseline-train)：损失函数与多标签分层交叉验证
*   [Huggingface NLP GitHub](https://github.com/nlp-with-transformers/notebooks/blob/5dce9357463435c7208bf5e1a4cc5be6e49e0a40/02_classification.ipynb) ：降维及变压器嵌入可视化

## 结论

感谢您阅读我的帖子🤗希望有用！提醒一下，我所有的作品都可以在这里找到[🎁。](https://www.kaggle.com/code/schopenhacker75/transformers-for-us-beginners)

在这篇文章中，我们看到了如何使用一个预先训练的转换器来提取上下文捕获嵌入，并使用它来训练一个多元回归器（在我们的例子中是 Xgboost）来对学生论文的分析指标进行建模。

在下一部分，我将解决同样的问题，但这次是通过**微调**转换器，并更新其所有的编码器堆栈。此外，我将向您展示如何使用 [**权重&偏差**](https://wandb.ai/site) 大平台来跟踪模型性能并创建模型工件。
