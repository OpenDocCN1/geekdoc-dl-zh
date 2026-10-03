
```py
def compute_metrics(model, test_loader, plot_roc_curve = False):

    model.eval()

    val_loss = 0
    val_correct = 0

    criterion = nn.CrossEntropyLoss()

    score_list   = torch.Tensor([]).to(device)
    pred_list    = torch.Tensor([]).to(device).long()
    target_list  = torch.Tensor([]).to(device).long()
    path_list    = []

    for iter_num, data in enumerate(test_loader):

        # Convert image data into single channel data
        image, target = data['img'].to(device), data['label'].to(device)
        paths = data['paths']
        path_list.extend(paths)

        # Compute the loss
        with torch.no_grad():
            output = model(image)

        # Log loss
        val_loss += criterion(output, target.long()).item()

        # Calculate the number of correctly classified examples
        pred = output.argmax(dim=1, keepdim=True)
        val_correct += pred.eq(target.long().view_as(pred)).sum().item()

        # Bookkeeping 
        score_list   = torch.cat([score_list, nn.Softmax(dim = 1)(output)[:,1].squeeze()])
        pred_list    = torch.cat([pred_list, pred.squeeze()])
        target_list  = torch.cat([target_list, target.squeeze()])

    classification_metrics = classification_report(target_list.tolist(), pred_list.tolist(),
                                                  target_names = ['CT_NonCOVID', 'CT_COVID'],
                                                  output_dict= True)

    # sensitivity is the recall of the positive class
    sensitivity = classification_metrics['CT_COVID']['recall']

    # specificity is the recall of the negative class 
    specificity = classification_metrics['CT_NonCOVID']['recall']

    # accuracy
    accuracy = classification_metrics['accuracy']

    # confusion matrix
    conf_matrix = confusion_matrix(target_list.tolist(), pred_list.tolist())

    # roc score
    roc_score = roc_auc_score(target_list.tolist(), score_list.tolist())

    # plot the roc curve
    if plot_roc_curve:
        fpr, tpr, _ = roc_curve(target_list.tolist(), score_list.tolist())
        plt.plot(fpr, tpr, label = "Area under ROC = {:.4f}".format(roc_score))
        plt.legend(loc = 'best')
        plt.xlabel('False Positive Rate')
        plt.ylabel('True Positive Rate')
        plt.show()

    # put together values
    metrics_dict = {"Accuracy": accuracy,
                    "Sensitivity": sensitivity,
                    "Specificity": specificity,
                    "Roc_score"  : roc_score, 
                    "Confusion Matrix": conf_matrix,
                    "Validation Loss": val_loss / len(test_loader),
                    "score_list":  score_list.tolist(),
                    "pred_list": pred_list.tolist(),
                    "target_list": target_list.tolist(),
                    "paths": path_list}

    return metrics_dict
```

## 定义模型

我们现在定义我们的模型。我们使用预训练的 VGG-19 与批量标准化作为我们的模型。然后，我们将其最终的线性层替换为输出端有 2 个神经元的层，并在我们的数据集上执行迁移学习。

我们使用交叉熵损失作为我们的目标函数。

```py
model = vgg19_bn(pretrained=True)
model.classifier[6] = nn.Linear(4096, 2)
model.to(device)
```

现在，您还可以尝试其他型号，如 ResNet、DenseNet 等。，尤其是如果你正在寻找更轻的模型，因为 VGG-19 有更多的参数比 ResNet 或 DenseNet。我选择 VGG 是因为它通常会带来更直观的激活地图。

如果您想要使用另一个模型，请确保您替换了最后一层，以获得两个输出。

## 训练超参数

我们现在设置训练超参数。我们使用 0.01 的初始学习率。我们使用动量值为 0.9 的随机梯度下降。

```py
learning_rate = 0.01
optimizer     = optim.SGD(model.parameters(), lr = learning_rate, momentum=0.9) 
```

### 提前停止

我们实现了一个名为`EarlyStopping`的类，它保存了损失和准确性的运行平均值。这将有助于我们实施，嗯，你猜对了——提前停止。

这个类保持了损失和精度的移动平均值。如果度量没有提高超过由`patience`定义的设定的历元数，那么方法`stop`返回：

- **0**，如果没有因为准确性或损失而耗尽耐心
- **1**，如果对准确性和损失都已经没有耐心了
- **2**，如果只是为了准确性而耗尽了耐心
- **3**，如果已经因为失去而耗尽了耐心

请注意，术语*耐心已经耗尽*对于一个指标来说意味着该指标在一定数量的时期内没有改善。

```py
from collections import deque

class EarlyStopping(object):
    def __init__(self, patience = 8):
        super(EarlyStopping, self).__init__()
        self.patience = patience
        self.previous_loss = int(1e8)
        self.previous_accuracy = 0
        self.init = False
        self.accuracy_decrease_iters = 0
        self.loss_increase_iters = 0
        self.best_running_accuracy = 0
        self.best_running_loss = int(1e7)

    def add_data(self, model, loss, accuracy):

        # compute moving average
        if not self.init:
            running_loss = loss
            running_accuracy = accuracy 
            self.init = True

        else:
            running_loss = 0.2 * loss + 0.8 * self.previous_loss
            running_accuracy = 0.2 * accuracy + 0.8 * self.previous_accuracy

        # check if running accuracy has improved beyond the best running accuracy recorded so far
        if running_accuracy < self.best_running_accuracy:
            self.accuracy_decrease_iters += 1
        else:
            self.best_running_accuracy = running_accuracy
            self.accuracy_decrease_iters = 0

        # check if the running loss has decreased from the best running loss recorded so far
        if running_loss > self.best_running_loss:
            self.loss_increase_iters += 1
        else:
            self.best_running_loss = running_loss
            self.loss_increase_iters = 0

        # log the current accuracy and loss
        self.previous_accuracy = running_accuracy
        self.previous_loss = running_loss        

    def stop(self):

        # compute thresholds
        accuracy_threshold = self.accuracy_decrease_iters > self.patience
        loss_threshold = self.loss_increase_iters > self.patience

        # return codes corresponding to exhuaustion of patience for either accuracy or loss 
        # or both of them
        if accuracy_threshold and loss_threshold:
            return 1

        if accuracy_threshold:
            return 2

        if loss_threshold:
            return 3

        return 0

    def reset(self):
        # reset
        self.accuracy_decrease_iters = 0
        self.loss_increase_iters = 0

early_stopper = EarlyStopping(patience = 5)
```

## 训练循环

如果对运行验证损失的耐心耗尽，但不是对运行准确性的耐心耗尽，我们将我们的学习率乘以 0.1。如果对运行确认损失和运行准确性的耐心耗尽，我们停止训练。

这种策略的原因在于交叉熵损失的性质，其中较高的验证损失不一定对应于较低的准确性。为什么？因为交叉熵损失的一个微妙之处是它更喜欢高置信度的预测。因此，对其预测不太有信心的更精确的模型可能比具有较低精确度但非常有信心预测的模型具有更高的损失。因此，我们只在精度也停止增加时才决定停止。

我们最多训练 60 个纪元。

### 关于批量的一个注记

如你所见，我使用了 8 的批量大小。然而，为了获得好的结果，你必须使用更大的批量，比如 64 或 128。我的 RTX 2060 只能装 8 件。为了实质上实现大小为 64 的批量更新，我们可以在 8 次迭代上累积梯度(8(批量)* 8(迭代)= 64)，并且仅在那时执行梯度更新。这样做的基本模板非常简单。

```py
loss += one_iter_loss / 8
if i %% 8 == 0:
	loss.backward() 
```

我们将损失除以 8，因为我们添加了 8 次迭代的更新，并且我们需要重新调整损失。

以下是训练循环的代码。这是一大段代码，所以我加入了注释，这样你可以很容易地理解。
