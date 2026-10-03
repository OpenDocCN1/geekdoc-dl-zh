
更严肃地说，我们将在此暂停，讨论期权对冲强化学习中的一个重要设计决策。任何训练计划的核心挑战是不稳定且无界的目标或损失函数，导致无法收敛。期权和股票价格是无界的，期权价格是标的股票价格的非线性函数。即使标的股票收益率服从 GBM（这意味着收益率是正态分布的），期权价格和收益率也不是正态分布的，并且具有极端的偏度和峰度。因此，基于损益的损失函数可能需要大量高质量数据、一个（非常）大的策略网络以及许多轮次的训练才能收敛（如果可能的话）。为了减少损失函数的方差，有几种选择可用。

首先，正则化——一种在 Q 学习背景下对损失函数进行“裁剪”的方法——已在学术研究中得到验证。研究表明，它能在训练过程中稳定损失函数并加速收敛（例如，Du 等人，2020 年）。这是作者所在公司 Adaptive Investment Solutions, LLC 研究平台上所选用的方法。这仅在研究者能够获取大量高质量历史市场数据，以及高端机器学习处理器和 GPU 的情况下才可行。

第二种选择是我们在本书中所呈现的方法。正如我们所展示的，我们从一个使用模拟数据、以“德尔塔对冲”初始化的策略网络开始。也就是说，该策略网络已经“上学”学习了来自 BSM 的德尔塔。然后，我们使用近期市场数据对策略网络进行微调。实际上，这是一个两步正则化过程：第一步，策略网络用一个模拟德尔塔对冲的先验知识进行初始化；第二步，它将学习根据近期市场数据调整其操作。这种设计的一个结果是，策略网络将更具动态性，但也可能犯更多错误，即把近期历史当作未来的指示。然而，与离散德尔塔对冲的核心策略行为相比，策略的动态变化是较小的。如果我们希望，可以通过在第一训练阶段模拟更多数据来使策略网络更稳定。图 7.2 说明了连续训练的两个阶段以及策略随时间向前更新的过程。

![两阶段强化学习示意图，在训练时间内交替使用模拟数据和市场数据来优化模型。](img/c07f002.png)

图 7.2 连续两阶段 RL 的示意图。RL 模型可以持续更新和重新训练。在时间*τ*的每次模型更新/重新训练时，我们将使用*τ* − Δ**t* < *t* < *τ*期间的短期市场期权价格数据进行优化阶段。模拟数据集也可以使用*τ* − Δ*之前的较长历史窗口的股票价格来更新，以确定股票回报的分布。

最后，可以将两个损失函数合并为一个，并在大量历史市场数据上训练模型。也就是说，构建一个损失函数，其中包含一个最小化策略与德尔塔对冲之间方差的项，以及另一个最小化对冲组合盈亏方差的项，并加入一个正则化因子以减少盈亏项的影响。这种方法需要进行超参数调整。如果仅应用于历史数据，参数调整可能导致样本内过拟合。我们没有采用这种方法。

### 使用真实数据进行优化

训练的第二阶段是用真实市场数据对策略网络进行优化。第二阶段的代码示例`train_asset_model()`如下所示。

[model.py/AIDeltaHedgeModel/]

```python
def train_asset_model(
        self, ticker, start_date, end_date, epochs=20,
        save=False, in_research_env=False):
    # If there is no base model in the Object Store yet, add one.
    if not self._algorithm.object_store.contains_key(self._base_model_key):
        print("No base model in the Object Store. Let's create one first.")
        self.train_base_model()

    # Adjust the QuantBook date to avoid look-ahead bias.
    if in_research_env:
        self._algorithm.set_start_date(end_date)
    # Add a security initializer so that `self._equity.price`
    # isn't zero in research and so we can trade Option contracts
    # right after we subscribe to them while trading.
    self._algorithm.set_security_initializer(
        BrokerageModelSecurityInitializer(
            self._algorithm.brokerage_model,
            FuncSecuritySeeder(self._algorithm.get_last_known_prices)
        )
    )
    # Subscribe to the underlying Equity.
    self._equity = self._algorithm.add_equity(
        ticker, data_normalization_mode=DataNormalizationMode.RAW
    )
    # Create a member on the Equity object to track the current
    # Option contract.
    self._equity.option_contract = None

    self._asset_model_key = "ai-hedging-" + ticker
    epoch_penalties = self.refit(save, epochs)
    # Plot the training penalties.
    if in_research_env:
        go.Figure(
            go.Scatter(
                x=list(range(1, epochs+1)), y=epoch_penalties,
                name='Total Penalty'
            ),
            dict(
                title='Training Penalties of the Refined Model<br><sub>'
                    + f'Refined the base model for {ticker}</sub>',
                xaxis_title='Epoch', yaxis_title='Total Pentality',
                showlegend=True
            )
        ).show()

    if not in_research_env:
        return self._equity.symbol
```

这段代码不言自明。函数`refit()`用于计算每个训练周期的惩罚函数，如前所述：

[model.py/AIDeltaHedgeModel/]

```python
def refit(self, save=False, epochs=20, lookback=timedelta(2*365)):
    # Load the base model from the Object Store.
    self._policy = joblib.load(
        self._algorithm.object_store.get_file_path(self._base_model_key)
    )
    contract_list_date = self._algorithm.time − lookback
    # Train the base model to be specific to this asset.
    contract_symbols, selected_strikes, data = self._get_data(
        None, contract_list_date, self._algorithm.time
    )
    # Reset the optimizer and run the epochs.
    self._policy.optimizer = optim.AdamW(self._policy.parameters(), lr=1e−5)
    epoch_penalties = []
    for E in range(epochs):
        total_pen = 0
        for k in selected_strikes:
            # Get the closest expiry.
            next_expiry = min(
                [
                    symbol.id.date for symbol in contract_symbols
                    if symbol.id.strike_price == k
                ]
            )
            # Get the Option sequence data.
            path = self._get_option_seq(
                data, k, next_expiry, contract_list_date,
                self._algorithm.time
            )
            s = path['close_underlying']
            c = path['close_option']
            if c.empty:
                continue
            moneyness = s / k − 1
            ttm = np.array(
                [path.shape[0] − i for i in range(path.shape[0])]
            ) / 252
            position = T.zeros([1], device=self._device, dtype=T.float32)
            wealth = c.iloc[0]

            self._policy.optimizer.zero_grad()

            for t in range(path.shape[0]−1):
                state = T.cat(
                    (
                        T.tensor(
                            [moneyness.iloc[t], ttm[t]],
                            device=self._device, dtype=T.float32
                        ),
                        position
                    )
                ).unsqueeze(0)
                new_position, _ = self._policy.sample(state)
                change = (
                    new_position * (s.iloc[t+1] − s.iloc[t])
                    − self._commission * (new_position - position)
                    − (c.iloc[t+1] − c.iloc[t])
                )
                penalty =  T.relu( − change / wealth)
                wealth += change.item()
                (penalty).backward()
                total_pen += penalty.item()

            self._policy.optimizer.step()
        epoch_penalties.append(total_pen)

    # Save the model to the Object store.
    if save or self._algorithm.live_mode:
        joblib.dump(
            self._policy,
            self._algorithm.object_store.get_file_path(self._asset_model_key)
        )
    return epoch_penalties
```

## 结果

前向测试的代码非常简洁，包含在`model.py`文件中，该文件与本示例中使用的其他项目文件一起发布在本书的 GitHub 仓库中。在此，我们将总结一些结果，并通过训练和测试阶段绘制的图表进行说明。

此演示代码使用 AAPL 股票和 AAPL 看涨期权价格来训练策略网络。图 7.3 展示了 2023 年 12 月至 2024 年 2 月期间 AAPL 和 AAPL 看涨期权的每日收盘价，该时间段用于训练的微调部分。训练基于近月看涨期权（到期日最近的活跃期权）。随着近月看涨期权到期，价格序列会切换到下一个最近到期的合约。如图所示，每次展期时都存在价格不连续性。这对强化学习来说不是问题，因为状态变量会根据下一个合约的到期日进行更新。隐含地，日历展期已包含在训练数据中，强化学习在调整策略网络时可能会纳入日历展期特有的价格动态。

![图表绘制了不同看涨期权到期日的多条彩色线条，展示了从 2023 年 12 月到 2024 年 2 月的价格随时间变化的趋势。](img/c07f003.png)

图 7.3 2023 年 12 月至 2024 年 2 月期间 AAPL（苹果公司）股票和行权价为 180 的 AAPL 看涨期权的每日收盘价。

在模拟数据上进行 delta 模仿训练的第一阶段，损失函数的收敛速度很快，如图 7.4 所示。

![图表绘制了样本内和样本外数据的训练损失，两条曲线随着训练轮次的增加而迅速下降并趋于稳定。](img/c07f004.png)

图 7.4 基础模型（即训练的 delta 模仿阶段）损失函数的收敛情况。回顾一下，损失函数是策略动作与使用模拟数据计算的期权 delta 之间的均方误差。图表显示样本内和样本外均快速收敛。注意，样本内和样本外损失函数的收敛情况看起来完全相同并不奇怪。这是因为在此阶段，模型是在样本内和样本外同分布的模拟数据上进行训练的。

在使用历史市场数据进行训练的第二微调阶段，惩罚函数也以稳健的方式收敛，如图 7.5 所示。

![图表绘制了惩罚函数（可能是一个损失函数）在微调过程中的收敛情况，呈现下降趋势。](img/c07f005.png)

图 7.5 微调阶段基于盈亏的惩罚函数（损失函数）的收敛情况。这显示了惩罚函数的快速收敛。

图 7.6 将训练好的策略网络的对冲决策（或动作）与 BS delta 进行了比较。图表显示，在这种情况下，对冲决策与 BS delta 相关，但部署的 AI 策略采用了低于理论 delta 的对冲比率。这是合理的，因为在离散对冲中，股票和看涨期权的未来价格以及 delta 值都存在较大的潜在结果方差。这种不确定性促使策略网络在标的资产上持有较小的头寸，因为在交易成本较高的情况下，追赶理想 delta 的成本低于超过它。此外，AAPL 价格在此期间早些时候一直处于下跌状态。由于看涨期权的 delta 会随着标的股票价格的下跌而下降，因此有效的远期 delta 将低于理论的即期 delta。

![图表比较了基于 AI 的对冲策略与 delta 对冲在 AAPL 看涨期权上的决策演变。](img/c07f006.png)

图 7.6 完整模型的决策演变与行权价为 180、到期日为 2024-05-17 的 AAPL 看涨期权 delta 演变的比较。在这种情况下，AI 对冲策略似乎比 delta 对冲更保守。这很可能是因为 AAPL 价格在此期间早些时候一直处于下跌状态。因此，有效的远期 delta 将低于理论的即期 delta。

接下来的两张图表，图 7.7 和图 7.8，展示了对冲组合（即股票组合）和已对冲组合（即看涨期权+股票）的财富比较。这些图表说明了 AI 对冲策略优于所有其他替代对冲策略。它的方差也低于数值对冲，并与 Delta 对冲策略（持有和离散 Delta 对冲）的方差相似。

![图表绘制了相同 AAPL 看涨期权的各种对冲策略的累积财富变化，其中一条线显著下降。](img/c07f007.png)

图 7.7 静态对冲（即“持有”原始对冲头寸）、AI 对冲组合、delta 对冲组合和数值对冲组合（即使用市场数据通过有限差分法计算 delta 进行对冲）的对冲组合总财富的累积变化。

![图表绘制了期权和对冲头寸的净财富。AI 对冲和 delta 对冲表现出优于静态持有的性能。](img/c07f008.png)

图 7.8 静态对冲（“持有”）、AI 对冲组合、delta 对冲组合和数值对冲组合（即使用市场数据通过有限差分法计算 delta 进行对冲）的已对冲组合（即期权+对冲头寸）净财富的累积变化。

## 结论
