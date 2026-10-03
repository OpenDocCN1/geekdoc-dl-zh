
## 自定义损失函数

在 Keras 中编写自定义损失函数时，我们必须确保输入始终是目标和输出，即使我们不会使用任何目标值来训练我们的控制器。我们得到输出的负对数（可能行动的 softmax 分布），并将其乘以折扣奖励。这个损失函数然后在我们的训练过程中被我们选择的优化器优化。

```py
def get_discounted_reward(self, rewards):

    # initialise discounted reward array
    discounted_r = np.zeros_like(rewards, dtype=np.float32)

    # every element in the discounted reward array
    for t in range(len(rewards)):
        running_add = 0.
        exp = 0.

        # will need us to iterate over all rewards from t to T
        for r in rewards[t:]:
            running_add += self.controller_loss_alpha**exp * r
            exp += 1

        # add values to the discounted reward array
        discounted_r[t] = running_add

    # normalize discounted reward array
    discounted_r = (discounted_r - discounted_r.mean()) / discounted_r.std()
    return discounted_r

# loss function based on discounted reward for policy gradients
def custom_loss(self, target, output):

    # define baseline for rewards and subtract it from all validation accuracies to get reward.
    baseline = 0.5
    reward = np.array([item[1] - baseline for item in self.data[-self.samples_per_controller_epoch:]]).reshape(
        self.samples_per_controller_epoch, 1)

    # get discounted reward
    discounted_reward = self.get_discounted_reward(reward)

    # multiply discounted reward by log likelihood of actions to get loss function
    loss = - K.log(output) * discounted_reward[:, None]
    return loss
```

## 培训管制员

一旦我们有了损失函数，当训练控制器时，我们唯一需要关心的是控制器是否使用精度预测器。如果是，我们使用我们在系列的第三部分中定义的混合控制模型。如果没有，我们使用简单的控制模型。

混合控制器也将把预测的精度作为输入。我们不为精度预测器写一个单独的损失函数。相反，均方误差损失用于精度预测。

```py
def train_controller(self, model, x, y, pred_accuracy=None):
    if self.use_predictor:
        self.train_hybrid_model(model,
                                x,
                                y,
                                pred_accuracy,
                                self.custom_loss,
                                len(self.data),
                                self.controller_train_epochs)
    else:
        self.train_control_model(model,
                                 x,
                                 y,
                                 self.custom_loss,
                                 len(self.data),
                                 self.controller_train_epochs)
```

## 主 NAS 环路

我们已经编写了最终运行整个 NAS 管道所需的所有功能。

主函数看起来像这样：

```py
def search(self):

    # for every controller epoch
    for controller_epoch in range(self.controller_sampling_epochs):

        # generate sequences
        sequences = self.sample_architecture_sequences(self.controller_model, self.samples_per_controller_epoch)

        # if using a predictor, predict their accuracies
        if self.use_predictor:
            pred_accuracies = self.get_predicted_accuracies_hybrid_model(self.controller_model, sequences)

        # for each sequence generated in a controller epoch
        for i, sequence in enumerate(sequences):

            # create an MLP model
            model = self.create_architecture(sequence)

            # train said MLP model
            history = self.train_architecture(model)

            # log the model metrics
            if self.use_predictor:
                self.append_model_metrics(sequence, history, pred_accuracies[i])
            else:
                self.append_model_metrics(sequence, history)

        # prepare data for the controller
        xc, yc, val_acc_target = self.prepare_controller_data(sequences)

        # train the controller
        self.train_controller(self.controller_model,
                              xc,
                              yc,
                              val_acc_target[-self.samples_per_controller_epoch:])

    # save all the NAS logs in a pickle file
    with open(self.nas_data_log, 'wb') as f:
        pickle.dump(self.data, f)

    return self.data
```

## 常数

在试验我们的 NAS 方法的性能时，可能需要改变许多参数。为了使常量更容易访问，我们创建了一个单独的文件来保存所有必要的参数。您可能已经注意到，我们到目前为止编写的所有脚本都利用了某些初始化值。这些值将从我们下面定义的常量文件中导入。

```py
########################################################
#                   NAS PARAMETERS                     #
########################################################
CONTROLLER_SAMPLING_EPOCHS = 10
SAMPLES_PER_CONTROLLER_EPOCH = 10
CONTROLLER_TRAINING_EPOCHS = 10
ARCHITECTURE_TRAINING_EPOCHS = 10
CONTROLLER_LOSS_ALPHA = 0.9

########################################################
#               CONTROLLER PARAMETERS                  #
########################################################
CONTROLLER_LSTM_DIM = 100
CONTROLLER_OPTIMIZER = 'Adam'
CONTROLLER_LEARNING_RATE = 0.01
CONTROLLER_DECAY = 0.1
CONTROLLER_MOMENTUM = 0.0
CONTROLLER_USE_PREDICTOR = True

########################################################
#                   MLP PARAMETERS                     #
########################################################
MAX_ARCHITECTURE_LENGTH = 3
MLP_OPTIMIZER = 'Adam'
MLP_LEARNING_RATE = 0.01
MLP_DECAY = 0.0
MLP_MOMENTUM = 0.0
MLP_DROPOUT = 0.2
MLP_LOSS_FUNCTION = 'categorical_crossentropy'
MLP_ONE_SHOT = True

########################################################
#                   DATA PARAMETERS                    #
########################################################
TARGET_CLASSES = 3

########################################################
#                  OUTPUT PARAMETERS                   #
########################################################
TOP_N = 5
```

从一个数据集切换到另一个数据集时，唯一需要更改的是数据集中存在的目标类的数量。

## 运行 MLPNAS

就是这样。现在我们所要做的就是对我们选择的数据集运行算法！这是最终文件 `run.py` 的样子。

```py
import pandas as pd

from utils import *
from mlpnas import MLPNAS
from CONSTANTS import TOP_N

# read the data
data = pd.read_csv('DATASETS/wine-quality.csv')

# split it into X and y values
x = data.drop('quality_label', axis=1, inplace=False).values
y = pd.get_dummies(data['quality_label']).values

# let the search begin
nas_object = MLPNAS(x, y)
data = nas_object.search()

# get top n architectures (the n is defined in constants)
get_top_n_architectures(TOP_N)
```

如您所见，我们有一个最终函数来获取我们尚未详述的前 n 个架构。

## 评估和可视化

当浏览我们从架构搜索中获得的所有数据时，可以进行一些基本的可视化和评估。出于本文的目的，我们将尝试理解：

1. 什么是最好的架构，它们承诺的精度是多少？
2. 在控制器迭代过程中，精度是如何提高的？
3. 我们在搜索中测试的架构的精度分布如何？

我们可以通过使用 Python 中的 `mtime` 来查看最近的日志。我们还可以隔离最新的事件 ID，并相应地检索我们最近一次运行的 NAS 数据。

```py
def get_latest_event_id():
    all_subdirs = ['LOGS/' + d for d in os.listdir('LOGS') if os.path.isdir('LOGS/' + d)]
    latest_subdir = max(all_subdirs, key=os.path.getmtime)
    return int(latest_subdir.replace('LOGS/event', ''))
```

一旦您有了最新的事件 ID，您就可以根据验证准确性来加载和排序数据，以找出哪些数据比其他数据做得更好。

```py
########################################################
#                 RESULTS PROCESSING                   #
########################################################

def load_nas_data():
    event = get_latest_event_id()
    data_file = 'LOGS/event{}/nas_data.pkl'.format(event)
    with open(data_file, 'rb') as f:
        data = pickle.load(f)
    return data

def sort_search_data(nas_data):
    val_accs = [item[1] for item in nas_data]
    sorted_idx = np.argsort(val_accs)[::-1]
    nas_data = [nas_data[x] for x in sorted_idx]
    return nas_data
```

您可以利用这些经过排序的数据来找出排名前 *n* 的架构。您还可以使用存储的数据来查找解码时编码的架构序列是什么样子，以及它们的验证准确性如何。

```py
def get_top_n_architectures(n):
    data = load_nas_data()
    data = sort_search_data(data)
    search_space = MLPSearchSpace(TARGET_CLASSES)
    print('Top {} Architectures:'.format(n))
    for seq_data in data[:n]:
        print('Architecture', search_space.decode_sequence(seq_data[0]))
        print('Validation Accuracy:', seq_data[1])
```

下面是一个运行输出的示例，它使用了一次性架构方法，但没有使用精度预测器。
