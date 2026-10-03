
首先，我们定义了一个辅助函数，用于从模型的预测输出中提取预测类别和置信度分数：

```python
def get_classes_and_scores(model_predictions):
    model_predicted_classes = np.argmax(model_predictions, axis=-1)
    model_scores = np.max(model_predictions, axis=-1)
    return model_predicted_classes, model_scores
```

然后可以将此函数应用于获取我们三个模型的预测类别和置信度分数：

```python
# 原始模型
vanilla_predicted_classes, vanilla_scores = get_classes_and_scores(
    vanilla_predictions
)
(
    vanilla_predicted_classes_on_corrupted,
    vanilla_scores_on_corrupted,
) = get_classes_and_scores(vanilla_predictions_on_corrupted)

# 集成模型
(
    ensemble_predicted_classes,
    ensemble_scores,
) = get_classes_and_scores(ensemble_predictions)
(
    ensemble_predicted_classes_on_corrupted,
    ensemble_scores_on_corrupted,
) = get_classes_and_scores(ensemble_predictions_on_corrupted)

# BBB模型
(
    bbb_predicted_classes,
    bbb_scores,
) = get_classes_and_scores(bbb_predictions)
(
    bbb_predicted_classes_on_corrupted,
    bbb_scores_on_corrupted,
) = get_classes_and_scores(bbb_predictions_on_corrupted)
```

让我们可视化三个模型在显示汽车的选定图像上的预测类别和置信度分数是什么样的。为了绘图，我们首先将包含损坏图像的数组重塑为更方便的格式：

```python
plot_images = corrupted_images.reshape(
    (NUM_LEVELS, NUM_TYPES, NUM_SUBSET, 32, 32, 3)
)
```

然后我们绘制选定的汽车图像，并使用列表中前三种损坏类型在所有五个损坏等级下进行绘制。对于每种组合，我们在图像标题中显示每个模型的预测分数，在方括号中显示预测类别。该图显示在*图8.5*中。

![](img/dd06190d245ec42e6b1e617c42340ace_285_0.png)

代码继续：

```python
# 选定图像的索引
ind_image = 9
# 定义图形
fig, axes = plt.subplots(nrows=3, ncols=5, figsize=(16, 10))
# 循环遍历损坏等级
for ind_level in range(NUM_LEVELS):
    # 循环遍历损坏类型
    for ind_type in range(3):
        # 绘制略微放大的图像以便于检查
        image = plot_images[ind_level, ind_type, ind_image, ...]
        image_upscaled = cv2.resize(
            image, dsize=(150, 150), interpolation=cv2.INTER_CUBIC
        )
        axes[ind_type, ind_level].imshow(image_upscaled)
        # 获取原始模型预测的分数和类别
        vanilla_score = vanilla_scores_on_corrupted[
            ind_level, ind_type, ind_image, ...
        ]
        vanilla_prediction = vanilla_predicted_classes_on_corrupted[
            ind_level, ind_type, ind_image, ...
        ]
        # 获取集成模型预测的分数和类别
        ensemble_score = ensemble_scores_on_corrupted[
            ind_level, ind_type, ind_image, ...
        ]
        ensemble_prediction = ensemble_predicted_classes_on_corrupted[
            ind_level, ind_type, ind_image, ...
        ]
        # 获取BBB模型预测的分数和类别
        bbb_score = bbb_scores_on_corrupted[ind_level, ind_type, ind_image, ...]
        bbb_prediction = bbb_predicted_classes_on_corrupted[
            ind_level, ind_type, ind_image, ...
        ]
        # 在标题中绘制预测信息
        title_text = (
            f"原始模型: {vanilla_score:.3f} "
            + f"[{CLASS_NAMES[vanilla_prediction]}] \n"
            + f"集成模型: {ensemble_score:.3f} "
            + f"[{CLASS_NAMES[ensemble_prediction]}] \n"
            + f"BBB模型: {bbb_score:.3f} "
            + f"[{CLASS_NAMES[bbb_prediction]}]"
        )
        axes[ind_type, ind_level].set_title(title_text, fontsize=14)
        # 移除坐标轴刻度和标签
        axes[ind_type, ind_level].axis("off")
fig.tight_layout()
plt.show()
```

图8.5仅显示单个图像的结果，因此我们不应过度解读这些结果。然而，我们已经可以观察到，两种贝叶斯方法（尤其是集成方法）的预测分数往往比原始神经网络更不极端，后者预测分数高达0.95。此外，我们看到，对于所有三个模型，预测分数通常随着损坏等级的增加而下降。这是预料之中的：鉴于图像中的汽车随着损坏加剧变得越来越难以辨认，我们会希望模型也变得不那么自信。特别是，集成方法显示出预测分数随着损坏等级增加而呈现良好且一致的下降。

我们可以将这些准确率存储在一个字典列表中，这将使我们能够更系统地绘制它们。我们传入各个模型的名称。对于损坏类型和级别，我们传入0，因为这些是原始图像上的准确率。

```python
accuracies = [
    {"model_name": "vanilla", "type": 0, "level": 0, "accuracy": vanilla_acc},
    {"model_name": "ensemble", "type": 0, "level": 0, "accuracy": ensemble_acc},
    {"model_name": "bbb", "type": 0, "level": 0, "accuracy": bbb_acc},
]
```

接下来，我们计算三个模型在不同损坏类型和损坏级别组合上的准确率。我们还将结果追加到之前开始的准确率列表中：

```python
for ind_type in range(NUM_TYPES):
    for ind_level in range(NUM_LEVELS):
        # 计算 vanilla 模型的准确率
        vanilla_acc_on_corrupted = accuracy_score(
            test_labels_subset.flatten(),
            vanilla_predicted_classes_on_corrupted[ind_level, ind_type, :],
        )
        accuracies.append(
            {
                "model_name": "vanilla",
                "type": ind_type + 1,
                "level": ind_level + 1,
                "accuracy": vanilla_acc_on_corrupted,
            }
        )

        # 计算 ensemble 模型的准确率
        ensemble_acc_on_corrupted = accuracy_score(
            test_labels_subset.flatten(),
            ensemble_predicted_classes_on_corrupted[ind_level, ind_type, :],
        )
        accuracies.append(
            {
                "model_name": "ensemble",
                "type": ind_type + 1,
                "level": ind_level + 1,
                "accuracy": ensemble_acc_on_corrupted,
            }
        )

        # 计算 BBB 模型的准确率
        bbb_acc_on_corrupted = accuracy_score(
            test_labels_subset.flatten(),
            bbb_predicted_classes_on_corrupted[ind_level, ind_type, :],
        )
        accuracies.append(
            {
                "model_name": "bbb",
                "type": ind_type + 1,
                "level": ind_level + 1,
                "accuracy": bbb_acc_on_corrupted,
            }
        )
```

然后，我们可以绘制原始图像和损坏程度逐渐增加的图像的准确率分布。我们首先将字典列表转换为 pandas 数据框。这样做的好处是，数据框可以直接传递给绘图包 seaborn。这使我们能够指定我们希望用不同的色调绘制不同模型的结果。

```python
df = pd.DataFrame(accuracies)
plt.figure(dpi=100)
sns.boxplot(data=df, x="level", y="accuracy", hue="model_name")
plt.legend(loc="center left", bbox_to_anchor=(1, 0.5))
plt.tight_layout()
plt.show()
```

这会产生以下输出：

![](img/dd06190d245ec42e6b1e617c42340ace_290_0.png)

图 8.6：三个不同模型（不同色调）在原始测试图像（级别 0）以及损坏级别逐渐增加（级别 1-5）的图像上的准确率

结果图如图 8.6 所示。我们可以看到，在原始测试图像上，vanilla 和 BBB 模型具有相当的准确率，而 ensemble 模型的准确率略高。随着损坏的引入，我们看到 vanilla 神经网络的性能比 ensemble 或 BBB 的性能更差（通常显著更差）。BDL 模型的这种相对性能提升证明了贝叶斯方法的正则化效应：这些方法能够更有效地捕捉数据的分布，使其对扰动更具鲁棒性。BBB 对不断增加的数据损坏表现出特别强的抵抗力，这展示了变分学习的一个关键优势。

## 第 5 步：衡量校准度

观察准确率是确定模型对数据集偏移鲁棒性的好方法。但它并不能真正告诉我们，当数据集发生偏移且模型对其输出变得不那么自信时，模型是否能够（通过较低的置信度分数）向我们发出信号。这个问题可以通过观察模型在数据集偏移下保持校准的程度来回答。我们在*第 3 章*从概念层面介绍了校准和预期校准误差。我们现在将把这些概念付诸实践，以理解随着图像变得越来越损坏且难以预测，模型是否适当地调整了它们的置信度。

首先，我们将实现*第 3 章*中介绍的预期校准误差（ECE），作为校准的标量度量：

```python
def expected_calibration_error(
    pred_correct,
    pred_score,
    n_bins=5,
):
    """计算预期校准误差。
    ---------
    pred_correct : np.ndarray (n_samples,)
        预测是否正确
    pred_score : np.ndarray (n_samples,)
        预测的置信度
    n_bins : int, default=5
        将 [0, 1] 区间离散化的分箱数量。
    """
    # 从布尔值转换为整数（使计数更容易）
    pred_correct = pred_correct.astype(np.int32)

    # 创建分箱并将预测分数分配到分箱中
    bins = np.linspace(0.0, 1.0, n_bins + 1)
    binids = np.searchsorted(bins[1:-1], pred_score)

    # 计算每个分箱中的样本数和正确预测数
    bin_true_counts = np.bincount(
        binids, weights=pred_correct, minlength=len(bins)
    )
    bin_counts = np.bincount(binids, minlength=len(bins))

    # 计算每个分箱的置信度分数总和
    bin_probs = np.bincount(binids, weights=pred_score, minlength=len(bins))

    # 识别包含样本的分箱
    nonzero = bin_counts != 0
    # 计算每个分箱的准确率
    bin_acc = bin_true_counts[nonzero] / bin_counts[nonzero]
    # 计算每个分箱的平均置信度分数
    bin_conf = bin_probs[nonzero] / bin_counts[nonzero]

    return np.average(np.abs(bin_acc - bin_conf), weights=bin_counts[nonzero])
```

然后，我们可以计算三个模型在原始测试图像上的 ECE。我们将分箱数量设置为 10，这是计算 ECE 的常见选择：

```python
NUM_BINS = 10

vanilla_cal = expected_calibration_error(
    test_labels_subset.flatten() == vanilla_predicted_classes,
    vanilla_scores,
    n_bins=NUM_BINS,
)

ensemble_cal = expected_calibration_error(
    test_labels_subset.flatten() == ensemble_predicted_classes,
    ensemble_scores,
    n_bins=NUM_BINS,
)

bbb_cal = expected_calibration_error(
    test_labels_subset.flatten() == bbb_predicted_classes,
    bbb_scores,
    n_bins=NUM_BINS,
)
```

就像我们之前为准确率所做的那样，我们将校准结果存储在一个字典列表中，这将使绘制它们更容易：
