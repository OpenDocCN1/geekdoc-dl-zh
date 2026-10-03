
# 1. 函数

函数就像编程世界里的美食食谱。就像食谱指导你制作美味佳肴一样，函数指导计算机执行特定任务。把函数想象成你程序中的小程序。它们有一个名称和一组执行特定操作的指令。函数可以接受输入（食材）并产生输出（最终菜肴）。最棒的是？一旦你创建了一个函数，你可以一遍又一遍地使用它，节省你的时间和精力。以下是关于 Python 中函数的一些更技术性的细节：

## 专用求解器

函数就像专用的问题求解器。它们接受输入（参数）并对其执行特定操作以产生输出（返回值）。函数有助于将问题的复杂性分解成可管理的部分。你可以将它们视为代码中的小程序，可以在需要时随时调用和重用。函数使用`def`语句定义。

## 6.2 函数

好的。那么，让我们从一些代码示例开始，看看函数的实际应用吧！考虑使用与社交网络相关的概念来说明你之前列出的项目。可以随意使用有趣的哈利·波特冷知识和随机功能。⁹⁶

当然可以！请看下面的示例。

### 专用求解器

以下是一些示例来说明这个概念。

```python
### 示例 1：标记好友
import random

### 使用 'def' 语句定义一个随机标记好友的函数
def tag_friend():
    friends = ["Alice", "Bob", "Charlie", "David", "Eve"]
    tagged_friend = random.choice(friends)
    # 显示结果
    print("你标记了一位好友：", tagged_friend)

### 使用
print("\n=== 标记一位好友 ===")
for _ in range(5):
    tag_friend()
```

在这个示例中，函数`tag_friend()`使用`def`语句定义，没有输入参数，由空括号`()`表示。此函数作为专用求解器，用于解决从用户网络中随机选择并标记好友的问题。它利用`random`库中的`random.choice()`函数来完成此任务。

通过在循环中多次调用`tag_friend()`函数，你可以重复标记不同的好友，从而有效地重用代码并节省代码空间。这种方法将好友选择和标记的逻辑封装到一个可重用的函数中，提高了代码的模块化和可维护性。通过将此功能封装在函数中，你可以随时轻松调用它，避免在程序中重复编写相同的代码。

```
你标记了一位好友：Charlie
你标记了一位好友：Eve
你标记了一位好友：Charlie
你标记了一位好友：Bob
你标记了一位好友：Alice
```

```python
### 示例 2：接收通知
import datetime, time
### 定义一个获取通知日期时间的函数
def get_notification_datetime():
    current_datetime = datetime.datetime.now()
    notification_datetime = current_datetime.strftime("%d/%b/%Y %H:%M:%S")
    # 显示结果
    print("收到新通知的时间：", notification_datetime)
    time.sleep(random.randint(0, 10))  # 在下次调用前等待几秒

### 使用
print("\n=== 获取通知 ===")
for _ in range(3):
    get_notification_datetime()
```

在这个示例中，函数`get_notification_datetime()`获取当前日期时间并将其格式化为`'dd/mmm/yyyy hh:mm:ss'`。此函数作为专用求解器，用于解决提取收到通知的时间戳的问题。为了完成此任务，它利用`datetime`库中的`datetime.datetime.now()`函数获取当前日期时间，并使用`strftime()`方法按照指定格式进行格式化。然后，使用更新后的打印输出显示格式化后的通知日期时间。

通过在循环中多次调用`get_notification_datetime()`函数，你可以模拟在不同时间收到通知，从而有效地重用代码，无需重复编写相同的代码行。这种方法促进了代码重用，消除了冗余，并确保了更高效、更简洁的代码库。

```
=== 获取通知 ===
收到新通知的时间：09/Jun/2023 02:49:37
收到新通知的时间：09/Jun/2023 02:49:45
收到新通知的时间：09/Jun/2023 02:49:51
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/ye29dv4m

### 返回值

以下是一些示例来说明这个概念。

```python
### 示例 1：获取用户信息
def get_user_info():
    # 模拟从社交媒体平台检索一些用户信息
    name = "Harry Potter"
    age = 17
    return name, age
```

```python
### 示例 2：获取头像
def get_profile_picture():
    # 模拟检索用户的头像
    picture_url = "https://twitter.com/Official_HPWiki/photo"
    return picture_url

### 示例 3：获取好友数量
def get_friends_count():
    # 模拟检索用户网络中的好友数量
    friends = ["Hermione", "Ron", "Neville", "Luna"]
    return len(friends)

### 主函数
def main():
    # 获取用户资料数据
    name, age = get_user_info()
    picture_url = get_profile_picture()
    friends_count = get_friends_count()

    # 显示用户资料
    print("==== 用户信息 ====")
    print("姓名：", name)
    print("年龄：", age)
    print("头像：", picture_url)
    print("好友数量：", friends_count)

### 调用主函数
main()
```

在示例 1 中，`get_user_info()`函数模拟从社交媒体平台检索用户信息。在这个示例中，我们假设获取了用户的`name`和`age`。通过使用`return`语句，该函数可以同时返回多个值，在本例中是一个字符串和一个数字。

在示例 2 中，定义了函数`get_profile_picture()`来模拟从社交媒体平台检索用户的头像；这里，我们假设它返回图片的 URL，即`picture_url`字符串。

在示例 3 中，定义了函数`get_friends_count()`来模拟获取用户在社交媒体平台上的好友数量。这里的`return`语句返回好友数量，对应于使用`len()`函数获取的`friends`列表的长度。

最后，`main()`函数作为程序的入口点。在 Python 中，拥有一个`main()`函数作为执行程序主要逻辑的中央控制点是一种常见做法。

在提供的代码片段中，`main()`函数负责协调其他函数的执行。它调用`get_user_info()`、`get_profile_picture()`和`get_friends_count()`函数来获取用户信息、头像 URL 和好友数量。我们将返回的值赋给变量（`name`、`age`、`picture_url`、`friends_count`），并使用`print()`语句显示用户资料。

拥有`main()`函数有助于代码的组织和可读性。它将程序的主控制逻辑与函数定义分离开来，使代码更易于理解和维护。此外，它还允许更好的代码结构和模块化，促进良好的编程实践。

```
==== 用户信息 ====
姓名：哈利·波特
年龄：17
头像：https://twitter.com/Official_HPWiki/photo
好友数量：4
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/2p8bj2k9

### 参数

以下是一些示例来说明这个概念。

```python
1 import random
2 
3 # 预置的用户、帖子、ID 和评论列表
4 users = ["Harry Potter", "Hermione Granger", "Ron Weasley", "Luna Lovegood"]
5 posts = {
6     123: "I solemnly swear that I am up to no good.",
7     456: "Happiness can be found, even in the darkest of times, if one only remembers to turn on the light.",
8     789: "It is our choices, Harry, that show what we truly are, far more than our abilities.",
9     101112: "We've all got both light and dark inside us. What matters is the part we choose to act on.",
10 }
11 comments = [
12     ("Hermione Granger", "That's a brilliant quote!"),
13     ("Ron Weasley", "Couldn't agree more, mate!"),
14     ("Luna Lovegood", "Such wisdom in those words."),
15     ("Harry Potter", "I'm glad these quotes resonate with everyone."),
16 ]
```

```python
17
18 # 发送好友请求的函数
19 def send_friend_request(sender, receiver):
20     print(f"[{sender}] has sent a friend request to [{receiver}]")
21
22 # 打印帖子的函数
23 def print_post(post_id):
24     # print(f"{'Post ID:' % post_id:{'-'}{'^'}{80}}")
25     label = ' Post ID: %s ' % (post_id)
26     print(f"{label:{'-'}{'^'}{80}}")
27     print(f"{posts[post_id]}")
28     print('-'*80)
29
30 # 点赞帖子的函数
31 def like_post(user, post_id):
32     print(f"{user} liked post with ID {post_id}")
33
34 # 评论帖子的函数
35 def comment_on_post(user, post_id, comment):
36     print(f"{user} commented on post with ID {post_id}: {comment}")
37
38 # 主函数
39 def main():
40     # 重复执行操作多次
41     for _ in range(5):
42         sender = random.choice(users)
43         receiver = random.choice(users)
44         post_id = random.choice([key for key in posts.keys()])
45         commenter, comment = random.choice(comments)
46
47         print_post(post_id)
48         like_post(sender, post_id)
49         comment_on_post(commenter, post_id, comment)
50         send_friend_request(sender, receiver)
51         print()
52
53 # 调用主函数
54 main()
```

在第一个示例中，`send_friend_request()`函数接受两个参数：`sender`和`receiver`。这些参数代表参与好友请求的哈利·波特角色。通过向函数传递适当的值，你可以模拟从一个角色向另一个角色发送好友请求。

第二个示例`like_post()`演示了一个接受`user`和`post_id`参数的函数。`user`参数代表点赞帖子的角色，`post_id`参数指定帖子的 ID。通过提供必要的值，你可以模拟一个角色点赞特定帖子。

`comment_on_post()`函数接受`user`、`post_id`和`comment`参数。这些参数允许你指定评论的用户、评论所在的帖子 ID 以及评论内容。通过向函数传递适当的值，你可以模拟一个角色对特定帖子发表特定评论。

最后，`main()`函数使用`for`循环来多次重复执行操作。在每次迭代中，该函数从`users`列表中随机选择一个`sender`和`receiver`，从`posts`列表中随机选择一个帖子，从`ids`列表中随机选择一个 ID，并从`comments`列表中随机选择一条评论。然后，它使用随机选择的值调用相应的函数（`send_friend_request()`、`like_post()`和`comment_on_post()`）。

通过重复此过程，代码模拟了使用随机用户、帖子、ID 和评论来发送好友请求、点赞帖子和评论帖子。这展示了参数如何允许你向函数提供不同的值，使其在各种场景中具有适应性和可重用性。
