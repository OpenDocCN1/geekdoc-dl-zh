
由于测试是针对真实数据进行的，用户很少，因此必须进行适当的监控，以便在失败的情况下，用户可以有效地路由到实时版本。

**什么时候用？**

当根据真实世界的实时数据评估模型时，必须使用 Canary 部署策略。此外，它比 A/B 测试更有优势，因为从用户那里收集足够的数据来找到具有统计意义的结果需要很长时间。金丝雀部署可以在几个小时内完成。

### 6. 其他模型部署策略和技术

#### 特征标志

特性标志是一种技术，而不是一种策略，它允许开发人员将代码推入或集成到主分支中。这里的想法是保持特性休眠，直到它准备好。这允许开发人员在不同的想法和迭代上合作。一旦特性完成，就可以激活和部署它。

如前所述，特性标志是一种技术，因此它可以与前面提到的任何部署技术结合使用。

#### 滚动部署

滚动部署是一种逐渐更新和替换旧版本模型的策略。这种部署发生在正在运行的实例中，它不涉及阶段化，甚至不涉及私有开发。

上图展示了滚动部署的工作方式。如您所见，服务是水平扩展的，这是关键因素。

左上角的图像代表三个实例。下一步是部署 1.2 版。随着 1.2 版单个实例的部署，1.1 版的一个实例将被淘汰。所有其他实例都遵循相同的趋势，即每当部署新的实例时，旧的实例就被淘汰。

**优点**：

- 它比蓝/绿部署更快，因为没有环境限制。

**缺点**：

- 虽然这样更快，但是如果进一步的更新失败，回滚会很困难。

#### 重新制定战略

重建是一个简单的策略，即关闭模型的活动版本，然后部署新版本。

上图描述了重建策略的工作原理。实际上，旧实例（即 V1 实例）被关闭并丢弃，而新实例（即 V2 实例）被部署。

**优点**：

- 轻松简单的设置。
- 整个环境焕然一新。

**缺点**：

- 对用户有负面影响，因为它会停机并重启。

## 比较：使用哪种模型发布策略？

可以使用各种指标来确定哪种策略最适合他们。但这主要取决于项目的复杂性和资源的可用性。下面的比较表给出了一些何时使用哪种策略的想法。

[![Model Release (Deployment) Strategies](img/e6fe8242a0d6e973b4509dbb0058853a.png)](https://web.archive.org/web/20230119095952/https://neptune.ai/model-deployment-strategies_9)

*Model release (deployment) strategies | [Source](https://web.archive.org/web/20230119095952/https://cloud.google.com/architecture/application-deployment-and-testing-strategies)*

## 关键要点

部署策略通常有助于数据科学家了解他们的模型在给定情况下的表现。一个好的策略取决于产品的类型和目标用户。综上所述，以下是你应该记住的几点：

- 如果你想在真实世界的数据中测试模型，那么必须考虑影子评估策略或类似的策略。与使用用户样本的其他策略不同，影子评估策略使用实时和真实的用户请求。
- 检查任务的复杂性，如果模型需要简单或微小的调整，那么 A/B 测试是可行的。
- 如果有时间限制和更多的想法，那么你应该选择多臂强盗，因为它在这种情况下给你最好的结果。
- 如果你的模型很复杂，在部署之前需要适当的监控，那么蓝绿策略将帮助你分析和监控你的模型。
- 如果您不想停机，并且您可以向公众公开您的模型，那么选择 Canary 部署。
- 当您想要逐步部署模型的新版本时，必须使用滚动部署。

希望你们喜欢阅读这篇文章。如果您想了解更多关于这个主题的内容，可以参考附加的参考资料。继续学习！

### 参考

1. [使用 Python 进行数据科学的 A/B 测试——数据科学家的必读指南](https://web.archive.org/web/20230119095952/https://www.analyticsvidhya.com/blog/2020/10/ab-testing-data-science/)
2. [以影子模式部署机器学习模型](https://web.archive.org/web/20230119095952/https://christophergs.com/machine%20learning/2019/03/30/deploying-machine-learning-applications-in-shadow-mode/)
3. [2021 年的机器学习生命周期](https://web.archive.org/web/20230119095952/https://towardsdatascience.com/the-machine-learning-lifecycle-in-2021-473717c633bc)
4. 机器学习生命周期解释！
5. [机器学习模型的自动金丝雀释放](https://web.archive.org/web/20230119095952/https://towardsdatascience.com/automatic-canary-releases-for-machine-learning-models-38874a756f87)
6. [部署策略介绍：蓝绿色、淡黄色等](https://web.archive.org/web/20230119095952/https://harness.io/blog/blue-green-canary-deployment-strategies/)
7. [部署机器学习模型的策略](https://web.archive.org/web/20230119095952/https://www.alessandroai.com/strategies-to-deploy-your-machine-learning-models/)
8. [机器学习部署策略](https://web.archive.org/web/20230119095952/https://www.data4v.com/machine-learning-deployment-strategies/)
9. [什么是蓝绿部署？](https://web.archive.org/web/20230119095952/https://www.opsmx.com/blog/blue-green-deployment/)
10. [安全推出量产车型](https://web.archive.org/web/20230119095952/https://towardsdatascience.com/safely-rolling-out-ml-models-to-production-13e0b8211a2f)
11. [最大限度地减少因低性能变化导致的 A/B 测试损失](https://web.archive.org/web/20230119095952/https://vwo.com/blog/multi-armed-bandit-algorithm/)
12. [部署机器学习模型的终极指南](https://web.archive.org/web/20230119095952/https://mlinproduction.com/deploying-machine-learning-models/)
13. [机器学习部署：影子模式](https://web.archive.org/web/20230119095952/https://alexgude.com/blog/machine-learning-deployment-shadow-mode/)
14. [多臂土匪](https://web.archive.org/web/20230119095952/https://www.optimizely.com/optimization-glossary/multi-armed-bandit/)
15. [顺序 A/B 测试与多臂 Bandit 测试](https://web.archive.org/web/20230119095952/https://splitmetrics.com/blog/sequential-ab-testing-vs-multi-armed-bandit/)
16. [什么是蓝绿部署？](https://web.archive.org/web/20230119095952/https://semaphoreci.com/blog/blue-green-deployment)
17. [金丝雀发布的利与弊以及连续交付中的特征标志](https://web.archive.org/web/20230119095952/https://www.split.io/blog/canary-release-feature-flags/)
18. [滚动部署](https://web.archive.org/web/20230119095952/https://docs.aws.amazon.com/whitepapers/latest/overview-deployment-options/rolling-deployments.html)
19. [滚动部署：这是什么以及它如何消除软件部署的风险](https://web.archive.org/web/20230119095952/https://www.cloudbees.com/blog/rolling-deployment)
20. [AWS 中机器学习模型的影子部署](https://web.archive.org/web/20230119095952/https://www.linkedin.com/pulse/shadow-deployments-machine-learning-models-aws-carlos-lara)
21. [在亚马逊 SageMaker 中部署影子 ML 模型](https://web.archive.org/web/20230119095952/https://aws.amazon.com/blogs/machine-learning/deploy-shadow-ml-models-in-amazon-sagemaker/)
22. [阴影 AB 测试模式](https://web.archive.org/web/20230119095952/https://mercari.github.io/ml-system-design-pattern/QA-patterns/Shadow-ab-test-pattern/design_en.html)
23. [MLOps 解释](https://web.archive.org/web/20230119095952/https://www.arrikto.com/mlops-explained/)
24. [MLOps：它是什么，为什么重要，以及如何实施](/web/20230119095952/https://neptune.ai/blog/mlops)
25. [用亚马逊 SageMaker MLOps 项目对机器学习模型进行动态 A/B 测试](https://web.archive.org/web/20230119095952/https://aws.amazon.com/blogs/machine-learning/dynamic-a-b-testing-for-machine-learning-models-with-amazon-sagemaker-mlops-projects/)
26. [多臂土匪对亚马逊评分数据集进行推荐和 A/B 测试](https://web.archive.org/web/20230119095952/https://abhishek-maheshwarappa.medium.com/multi-arm-bandits-for-recommendations-and-a-b-testing-on-amazon-ratings-data-set-9f802f2c4073)
27. [自动化金丝雀测试，确保持续质量](https://web.archive.org/web/20230119095952/https://www.blazemeter.com/shiftleft/automate-canary-testing-continuous-quality)
28. [CanaryRelease](https://web.archive.org/web/20230119095952/https://martinfowler.com/bliki/CanaryRelease.html)
29. [最佳的 Kubernetes 部署策略是什么？](https://web.archive.org/web/20230119095952/https://www.cloudbolt.io/blog/what-is-best-kubernetes-deployment-strategy/)
