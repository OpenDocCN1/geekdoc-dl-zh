
```python
for e in tqdm(range(0, num_of_episodes)):
    # Reset the environment
    state = environment.reset()
    # Initializing variables
    reward = 0
    terminated = False

    for timestep in range(timesteps_per_episode):
        state = img_processor.process_env_state(state)

        # Action
        action = agent.act(state)

        # AI's action
        next_state, reward, terminated, info = environment.step(action)
        next_state = img_processor.process_env_state(next_state)

        agent.store(state, action, reward, next_state, terminated)
        state = next_state

        if terminated:
            agent.align_target_model()
            break

        if len(agent.experience_replay) > batch_size:
            agent.retrain(batch_size)
```

### 测试

以下代码将评估我们的代码：

```python
total_epochs, total_penalties = 0, 0
num_of_episodes = 10
environment.reset()
counter = 0

for e in range(num_of_episodes):
    state = environment.reset()
    state = img_processor.process_env_state(state)
    epochs = 0
    penalties = 0
    reward = 0
    total_reward = 0
    terminated = False

    for timesteps in tqdm(range(timesteps_per_episode)):
        action = agent.act(state)
        state, reward, terminated, info = environment.step(action)
        state = img_processor.process_env_state(state)

        if reward == -10:
            penalties += 1

        total_reward += reward
        epochs += 1

        img_processor.save_frame("images/frame_{}.png".format(counter))
        counter += 1

    total_penalties += penalties
    total_epochs += epochs

img_processor.makegif("images/")
print("-------------------------")
print("Done!")
print("-------------------------")
```

我们的代码已经创建了一个可以自己玩游戏的 AI 智能体！干得漂亮。

我们有机会在本文中通过将卷积神经网络与深度 Q 学习过程相结合来推进这一过程。通过这样做，我们能够将学习智能体的行为建立在视觉信息的基础上，而不是随机整数。我们还有机会在 Atari 2600 游戏中观察这个智能体的行为。

## 第 11 章 – 接下来是什么？

你已经取得了巨大的进步！让我们最后回顾一下你学到了哪些信息和能力：

- 你对强化学习有了相当深入的理解。
- 你可以将其应用于解决现实世界中的问题，例如广告领域的问题、创建算法、为游戏创建机器人等等。
- 你掌握了一种独特的编程方法，这使你处于人工智能的前沿。
- 有可能创建能够随时间发展和学习的系统。
- 你拥有了坚实的人工智能基础，这使你能够继续前进。

你如何练习所学的内容？你接下来的计划是什么？你的第一个行动应该是练习、练习、再练习。

有许多方法可以磨练你的人工智能技能。你可以参加人工智能挑战赛。许多人工智能科学家使用`Kaggle`。你可以在该平台上找到挑战，并尝试其中一些。

深度强化学习可以用来解决许多问题。就像我们为自动驾驶汽车开发的人工智能一样，你可以创建一些新的人工智能。例如，利用你的空闲时间学习`Kivy`。使用`Kivy`，你可以创建一个能够打乒乓球的人工智能。

你还了解了名为`OpenAI Gym`的奇妙人工智能平台。为什么不利用它来练习为许多不同的游戏开发人工智能，例如：（`Breakout`、`Pacman`、`Space Invaders`等等）。以下是一些你可以开始尝试的新颖人工智能解决方案：

- 一个参加赛车比赛的人工智能。
- 一个参与`Doom`游戏的人工智能。
- 教一个虚拟机器人跑步和行走。

你绝对应该访问`OpenAI Gym`网站，在那里你可以参与并实践所有这些令人惊叹的项目。

那么，为了对世界产生影响，你下一步会采取什么行动？你还记得我们在引言中确定和描述的十个人工智能应用领域吗？只需选择你最喜欢的！选择最能引起你共鸣的选项。让我们再回顾一下它们是什么：

能源、医疗保健、交通和物流

教育、安全、就业、智能家居和机器人技术构成了这个列表。

如果你对这些领域中的一个感兴趣或有热情，或者更好的是，拥有一些领域专业知识，你可以运用你新的人工智能技能来解决这些行业中的某些问题。为科技公司工作、加入或创办自己的科技公司可以帮助你产生更大的影响力。这些领域中的每一个都将永远对人工智能有巨大的需求，这将永远为你提供许多机会。

感谢你的学习。
