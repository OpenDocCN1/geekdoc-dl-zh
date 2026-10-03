
# 带 PostGIS 的 Postgres 与时标 DB

作为本教程的一部分，我们将使用 PostGIS（任何地理空间分析的基本工具）和 TimescaleDB（任何时间序列数据的基本工具）来设置我们的 Postgres 服务器。幸运的是，Eddie 有一个包含 Docker 映像的[存储库](https://github.com/dekiesel/arm7v32_timescaledb)，其中包含所有关键组件，并且是为像我们的 Pi 这样的 ARM 芯片定制的。向埃迪致敬！

让我们定义我们自己的 Postgres 配置文件来传递给 Eddie 的映像：

```
$ cd /mnt/postgres
$ mkdir data
$ vim .env
```

在 vim 的终极迷宫中，键入：

```
POSTGRES_PASSWORD=password
```

要退出 vim，按下`Esc`，然后按下`Shift + Z + Z`。

现在让我们试着打开容器：

```
docker run --name pi-postgres -p 5432:5432 --env-file .env -v data:/var/lib/postgresql/data dekiesel/timescaledb-postgis:1.7.4-pg12
```

如果您能看到这条消息，那么我们就快到了：

```
LOG:  database system is ready to accept connections
```

现在在你的电脑上打开另一个终端。在不进入您的 Pi 的情况下，尝试：

> 注意：您需要在本地安装 Postgres 才能运行该行。如果您没有 Postgres，请遵循此处的说明。

```
$ psql -h pi.postgres -p 5432 -U postgres postgres
```

如果它提示输入密码，那么我们只需要返回 Pi 再做一件事！

## TMUX：会议万岁

为了完成这个难题，我们将从 Tmux 运行 docker 容器。对于那些不熟悉它的人来说，Tmux 允许在一个窗口中同时访问多个终端会话。Tmux 还允许远程会话保持活动状态，这样即使我们与 Pi 断开连接，我们仍然能够使用`tmux attach`访问同一个会话，否则这是不可能的。保持会话活动使我们能够更容易地调试和监控后端。为此，运行以下命令：

```
$ tmux
$ docker stop pi-postgres
$ docker rm pi-postgres
$ docker run --name pi-postgres -p 5432:5432 --env-file .env -v data:/var/lib/postgresql/data dekiesel/timescaledb-postgis:1.7.4-pg12
```

要从 Tmux 会话中分离，请运行`tmux detach`。这不会停止容器，只是在视觉上隐藏了终端会话。要重新连接到会话，请尝试`tmux attach`。你也可以尝试断开 SSH，重新 SSH，尝试`tmux attach`看看容器是否还在运行。

瞧啊。这就是 Raspberry Pi 上的 NAS Postgres 服务器，带有 PostGIS 和 TimescaleDB。PostGIS 和 TimescaleDB 应该可以满足我们的大部分需求，但是您可以随时使用 docker 容器，并向您的堆栈中添加新的组件。

这是这个博客的内容。希望你觉得博客或代码有用！如果我错过了什么，或者如果你有任何问题，请随时回复或 pm。如果你想了解更多关于 Python、数据科学或机器学习的知识，你可能想看看这些帖子：

*   [神经网络初始化的 3 个常见问题](/3-common-problems-with-neural-network-initialisation-5e6cacfcd8e6)
*   [谷歌的 RFA：近似于变形金刚中的 Softmax 注意力机制](https://towardsdatascience.com/google-deepminds-rfa-approximating-softmax-attention-mechanism-in-transformers-d685345bbc18)
*   [改进数据科学工作流程的 7 种简单方法](https://towardsdatascience.com/7-easy-ways-for-improving-your-data-science-workflow-b2da81ea3b2)
*   [熊猫数据帧上的高效条件逻辑](https://towardsdatascience.com/efficient-implementation-of-conditional-logic-on-pandas-dataframes-4afa61eb7fce)
*   [常见 Python 数据结构的内存效率](https://towardsdatascience.com/memory-efficiency-of-common-python-data-structures-88f0f720421)
*   [与 Python 并行](https://towardsdatascience.com/parallelism-with-python-part-1-196f0458ca14)
*   [数据科学的基本 Jupyter 扩展设置](https://towardsdatascience.com/cookiecutter-plugin-for-jupyter-easily-organise-your-data-science-environment-a56f83140f72)
*   [Python 中高效的根搜索算法](https://towardsdatascience.com/mastering-root-searching-algorithms-in-python-7120c335a2a8)

如果你想了解更多关于将机器学习应用于投资的知识，这里有一些你可能想看看的其他帖子：

*   [Python 中交易策略优化的遗传算法](https://medium.com/towards-artificial-intelligence/genetic-algorithm-for-trading-strategy-optimization-in-python-614eb660990d)
*   [遗传算法——停止过度拟合交易策略](https://medium.com/towards-artificial-intelligence/genetic-algorithm-stop-overfitting-trading-strategies-5df671d5cde1)
*   [人工神经网络选股推荐系统](https://medium.com/towards-artificial-intelligence/ann-recommendation-system-for-stock-selection-c9751a3a0520)

![](img/59fad6764665d4d77efcc13cbf1e2709.png)[](https://www.linkedin.com/in/louis-chan-b55b9287) [## Louis Chan—FTI Consulting | LinkedIn 数据科学总监

### 雄心勃勃的，好奇的和有创造力的个人，对分支知识和知识之间的相互联系有强烈的信念

www.linkedin.com](https://www.linkedin.com/in/louis-chan-b55b9287) [![](img/da3aff0c3084d4947b2ec1e61ca695a4.png)](https://www.buymeacoffee.com/louischan)

> 声明：如果您通过博客中的链接购买零件，我们将不胜感激。但是如果你不习惯使用这些链接，你可以自己在亚马逊上用关键词搜索。
