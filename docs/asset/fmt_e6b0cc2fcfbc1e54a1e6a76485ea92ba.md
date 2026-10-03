
代码7.2展示了`PPO`训练循环。首先，旧执行器网络从主执行器网络更新（第10行）。从内存中采样一批收集的轨迹（第11行）。计算优势和目标`V`值并缓存，以便在小批量中高效使用（第12-15行）。这里的版本是一个优化，即批量计算优势和目标`V`值，而不是像算法7.2那样在每个时间步计算。

为了重用数据进行训练，我们多次遍历所有数据（第18行）。对于每一轮，我们将数据分成小批量进行训练（第19-20行）。其余的训练逻辑与`ActorCritic`类相同。这包括计算策略和价值损失，并使用它们来训练执行器和评论家网络。

```
代码 7.2 PPO实现：训练方法
# slm_lab/agent/algorithm/ppo.py

class PPO(ActorCritic):
    ...

    def train(self):
        ...
        clock = self.body.env.clock
        if self.to_train == 1:
            net_util.copy(self.net, self.old_net)  # 更新旧网络
            batch = self.sample()
            clock.set_batch_size(len(batch))
```

### 7.4 实现PPO

```python
13    _pdparams, v_preds = self.calc_pdparam_v(batch)
14    advs, v_targets = self.calc_advs_v_targets(batch, v_preds)
15    batch['advs'], batch['v_targets'] = advs, v_targets
16    ...
17    total_loss = torch.tensor(0.0)
18    for _ in range(self.training_epoch):
19        minibatches = util.split_minibatch(batch, self.minibatch_size)
20        for minibatch in minibatches:
21            ...
22            advs, v_targets = minibatch['advs'],
                minibatch['v_targets']
23            pdparams, v_preds = self.calc_pdparam_v(minibatch)
24            policy_loss = self.calc_policy_loss(minibatch, pdparams,
                advs)  # 来自actor
25            val_loss = self.calc_val_loss(v_preds, v_targets)  # 来自
                critic
26            if self.shared:  # 共享网络
27                loss = policy_loss + val_loss
28                self.net.train_step(loss, self.optim,
                    self.lr_scheduler, clock=clock,
                    global_net=self.global_net)
29            else:
30                self.net.train_step(policy_loss, self.optim,
                    self.lr_scheduler, clock=clock,
                    global_net=self.global_net)
31                self.critic_net.train_step(val_loss,
                    self.critic_optim, self.critic_lr_scheduler,
                    clock=clock, global_net=self.global_critic_net)
32                loss = policy_loss + val_loss
33            total_loss += loss
34        loss = total_loss / self.training_epoch / len(minibatches)
35        # 重置
36        self.to_train = 0
37        return loss.item()
38    else:
39        return np.nan
```

### 7.5 训练一个PPO智能体

在本节中，我们将训练`PPO`来玩Atari Pong和BipedalWalker。

#### 7.5.1 PPO在Pong上的应用

代码7.3展示了一个配置`PPO`智能体来玩Atari Pong的规格文件。该文件也可在SLM Lab的`slm_lab/spec/benchmark/ppo/ppo_pong.json`中找到。

```json
# slm_lab/spec/benchmark/ppo/ppo_pong.json

{
    "ppo_pong": {
        "agent": [{
            "name": "PPO",
            "algorithm": {
                "name": "PPO",
                "action_pdtype": "default",
                "action_policy": "default",
                "explore_var_spec": null,
                "gamma": 0.99,
                "lam": 0.70,
                "clip_eps_spec": {
                    "name": "no_decay",
                    "start_val": 0.10,
                    "end_val": 0.10,
                    "start_step": 0,
                    "end_step": 0
                },
                "entropy_coef_spec": {
                    "name": "no_decay",
                    "start_val": 0.01,
                    "end_val": 0.01,
                    "start_step": 0,
                    "end_step": 0
                },
                "val_loss_coef": 0.5,
                "time_horizon": 128,
                "minibatch_size": 256,
                "training_epoch": 4
            },
            "memory": {
                "name": "OnPolicyBatchReplay",
            },
            "net": {
                "type": "ConvNet",
                "shared": true,
                "conv_hid_layers": [
                    [32, 8, 4, 0, 1],
                    [64, 4, 2, 0, 1],
                    [32, 3, 1, 0, 1]
                ],
                "fc_hid_layers": [512],
                "hid_layers_activation": "relu",
                "init_fn": "orthogonal_",
                "normalize": true,
                "batch_norm": false,
                "clip_grad_val": 0.5,
                "use_same_optim": false,
                "loss_spec": {
                    "name": "MSELoss"
                },
                "actor_optim_spec": {
                    "name": "Adam",
                    "lr": 2.5e-4,
                },
                "critic_optim_spec": {
                    "name": "Adam",
                    "lr": 2.5e-4,
                },
                "lr_scheduler_spec": {
                    "name": "LinearToZero",
                    "frame": 1e7
                },
                "gpu": true
            }
        }],
        "env": [{
            "name": "PongNoFrameskip-v4",
            "frame_op": "concat",
            "frame_op_len": 4,
            "reward_scale": "sign",
            "num_envs": 16,
            "max_t": null,
            "max_frame": 1e7
        }],
        "body": {
            "product": "outer",
            "num": 1
        },
        "meta": {
            "distributed": false,
            "log_frequency": 10000,
            "eval_frequency": 10000,
            "max_session": 4,
            "max_trial": 1,
        }
    }
}
```

让我们逐一了解主要组件。

- **算法：** 算法是`PPO`（第8行），动作策略是默认策略（第10行），适用于离散动作空间（分类分布）。$\gamma$ 在第12行设置。我们使用`GAE`来估计优势函数，其中$\lambda$ 在第13行设置。裁剪超参数$\epsilon$ 及其衰减在第14–20行指定，熵系数在第21–27行指定。价值损失系数在第28行设置。

- **网络架构：** 包含三个卷积层和一个全连接层的卷积神经网络，使用`ReLU`激活函数（第37–45行）。如第38行所指定，`actor`和`critic`使用共享网络。如果可用，网络将在`GPU`上训练（第66行）。

- **优化器：** 优化器是`Adam` [68]，学习率为`0.00025`（第54–57行）。学习率在1000万帧内衰减至`0`（第62–65行）。

- **训练频率：** 训练按算法要求以批次方式进行，因此我们使用`OnPolicyBatchReplay`记忆（第34行）。训练轮数为`4`（第31行），小批量大小为`256`（第30行）。时间范围$T$ 在第29行设置，`actor`的数量在第74行设置为`num_envs`。

- **环境：** 环境是Atari Pong [14, 18]（第70行）。

- **训练长度：** 训练包含1000万个时间步（第76行）。

- **评估：** 智能体每10,000个时间步评估一次（第85行）。

要使用SLM Lab训练这个`PPO`智能体，请在终端中运行代码7.4所示的命令。智能体应从$-21$分开始，并平均达到接近最高分21分。

```bash
conda activate lab
python run_lab.py slm_lab/spec/benchmark/ppo/ppo_pong.json ppo_pong train
```

这将运行一个包含四个会话的训练试验以获得平均结果。在`GPU`上运行时，该试验大约需要半天时间完成。其图表及其移动平均值如图7.2所示。

![图7.2](img/202217fd5fd079d3910c39a6db4d0598_213_0.png)

**图7.2** 来自SLM Lab的`PPO`试验图表，四个会话取平均。纵轴显示在检查点期间八个情节的平均总奖励，横轴显示总训练帧数。与第6章的`Actor-Critic`相比，`PPO`学习并获得最高分的速度要快得多。

#### 7.5.2 PPO在BipedalWalker上的应用

作为一种基于策略的方法，`PPO`也可以应用于连续控制问题。代码7.5展示了一个为`BipedalWalker`环境配置`PPO`智能体的规格文件。该文件可在SLM Lab的`slm_lab/spec/benchmark/ppo/ppo_cont.json`中找到。特别注意不同的网络架构（第37–39行）和环境（第62–65行）。
