
# 使用 Weights & Biases 与 Gradient 进行模型实验跟踪与超参数调优

## 上传模型到 Gradient

在培训过程结束时，您可以调用该函数来保存您的模型，并将模型名称记录到您的 W&B 运行中。下面是该功能的一个示例。

```py
def upload_model(config, model_client, model_dir='models'):

    # Create model directory
    if not os.path.exists(model_dir):
        os.makedirs(model_dir)

    # Save model file
    params = [config['model'], 'epchs', str(config['epochs']), 'bs', str(config['batch_size']), 'lr', str(round(config['lr'], 6))]
    full_model_name = '-'.join(params)
    model_path = os.path.join(model_dir, full_model_name + '.pth')
    torch.save(model.state_dict(), model_path)

    # Upload model as a Gradient artifact
    model_client.upload(path=model_path, name=full_model_name, model_type='Custom', project_id='your-project-id')

    return full_model_name 
```

```py
# At the end of your training process

# Upload model artifact to Gradient and log model name to W&B
    full_model_name = upload_model(config, model_client)
    wandb.log({"Notes": full_model_name})

print('Training Finished') 
```

现在我们可以在 Models 选项卡下看到保存在渐变项目中的模型。

![](img/6e1a7f0a98643e25d4409f666b43162a.png)

您还可以在表格选项卡中找到的 W&B 运行的注释部分中引用渐变模型工件。

![](img/2e0a60e90a5474ec5913a0d3e17ece62.png)

现在，您可以获得运行结果，找到最佳模型，在渐变中找到该模型，并在渐变工作流和部署中使用它！

## 史前古器物

Weights and Biases 的另一个有用的特性是能够创建可以保存到项目中的定制工件。作为一个例子，下面是一个创建 W&B 表的脚本，该表将作为工件存储在*测试项目*中。该表将包括来自测试数据集的图像图片、它们的类标签、模型的预测类以及该预测的详细分数。

首先，您需要初始化一个 W&B 运行并创建一个工件。这可以通过下面的脚本来完成。

```py
with wandb.init(project='test-project'):
    artifact = wandb.Artifact('cifar10_image_predictions', type='predictions') 
```

在 with *wand.init()* 缩进中，创建一个存储上述数据的表。

```py
# Classes of images in CIFAR-10 dataset
classes = ('plane', 'car', 'bird', 'cat',
           'deer', 'dog', 'frog', 'horse', 'ship', 'truck')

# Create Data Loader objects
trainloader, valloader, testloader = load_data(config)

# Create columns for W&B table
columns=['image', 'label', 'prediction']
for digit in range(10):
    columns.append("score_" + classes[digit])

# Create W&B table
pred_table = wandb.Table(columns=columns) 
```

然后，通过训练好的模型运行第一批测试，并获取预测、分数和其他所需的数据。

```py
with torch.no_grad():
    for i, data in enumerate(testloader, 0):

        # Move data to GPU if available 
        inputs, labels = data[0].to(device), data[1].to(device)

        # Calculate model outputs and predictions
        outputs = model(in# Create Data Loader objects
        _, predicted = torch.max(outputs.data, 1)

        # Loop through first batch of images and add data to the table
        for j, image in enumerate(inputs, 0):
            pred_table.add_data(wandb.Image(image), classes[labels[j].item()], classes[predicted[j]], *outputs[j])
        break 
```

最后，将表的数据保存为工件，并将其记录到您的 W&B 项目中

```py
# Log W&B model artifact
artifact.add(pred_table, "cifar10_predictions")
wandb.log_artifact(artifact) 
```

运行上面的脚本之后，您可以通过转到 W&B 项目的工件部分来导航到工件。在 Artifact 部分，点击 Version，Files 选项卡，然后点击保存工件的 JSON 文件。然后，您应该能够查看与下图类似的表格。

![](img/2b9ae49c6362a5ca9f4d7c113f633160.png)

## 全胜

Weights & Biases 有一个名为 Sweeps 的超参数调整功能。扫描允许您指定模型配置和训练函数，然后遍历模型参数的不同组合，以确定模型的最佳超参数。我们可以将 Sweeps 与上面显示的 W&B 日志记录功能结合起来，记录所有这些运行的指标，以帮助确定性能最佳的模型。

您需要做的第一件事是创建一个扫描配置对象，它将存储模型的超参数选项。

```py
sweep_config = {
                'method': 'bayes',
                'metric': {'goal': 'minimize', 'name': 'val_loss'},
                'parameters': {
                    'batch_size': {'values': [32, 128]},
                    'epochs': {'value': 5},
                    'lr': {'distribution': 'uniform',
                                      'max': 1e-2,
                                      'min': 1e-4},
                    'model': {'values': ['ResNet18', 'ResNet34']}
                    }
} 
```

从上面的配置中，您可以看到 3 个高级键被定义。第一个是定义扫描如何搜索最佳超参数的方法。在上面的配置中，我们使用贝叶斯搜索。

接下来，是公制键。这将指定扫描试图优化的内容。在这种情况下，目标是最小化验证损失。

最后，配置有参数说明。包含的参数是扫描要搜索的超参数。这些值可以是单个值、一组值或分布。在这种情况下，所有模型运行将在 5 个时期内进行训练，要么是 2 个 ResNet 模型中的一个，具有 32 或 128 的批量大小，并且具有指定分布内的学习率。

更多关于扫掠配置的文档可以在[这里](https://docs.wandb.ai/guides/sweeps/configuration)找到。

一旦指定了扫描配置，您将需要指定用于训练和记录模型的训练函数。下面的函数看起来应该与上面的训练脚本很相似，但是该功能被移到了一个名为 *train* 的函数中。

```py
def train(config = None):

		# Initialize W&B run
    with wandb.init(project='test-project', config=config):
        config = wandb.config

				# Create Data Loader objects
        trainloader, valloader, testloader = load_data(config)

				# Create a ResNet model depending on the configuration parameters
        if config['model']=='ResNet18':
            model = resnet18(3,10)
        else:
            model = resnet34(3,10)

				# Define loss and optimization functions
        criterion = nn.CrossEntropyLoss()
        optimizer = optim.SGD(model.parameters(), lr=config['lr'], momentum=0.9)

				# Move the model to GPU if accessible
        device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu")
        model.to(device)

        step = 0
        batch_checkpoint=50
        epoch_durations = []
        for epoch in range(config['epochs']):

            epoch_start_time = time.time()
            running_loss = 0.0
            model.train()

            for i, data in enumerate(trainloader, 0):

								# Move the data to GPU if accessible
                inputs, labels = data[0].to(device), data[1].to(device)

                # Zero the parameter gradients
                optimizer.zero_grad()

                # Forward + Backward + Optimize
                outputs = model(inputs)
                loss = criterion(outputs, labels)
                loss.backward()
                optimizer.step()

                running_loss += loss.item()

                # log every 50 mini-batches
                if i % batch_checkpoint == batch_checkpoint-1:    # log every 50 mini-batches
                    step +=1
                    print(f'epoch: {epoch + ((i+1)/len(trainloader)):.2f}')
                    wandb.log({"train_loss": running_loss/batch_checkpoint, "epoch": epoch + ((i+1)/len(trainloader))}, step=step)

                    print('[%d, %5d] loss: %.3f' %
                        (epoch + 1, i + 1, running_loss / batch_checkpoint))

                    running_loss = 0.0

            # Log validation metrics
            val_loss, accuracy = validate_model(model, valloader, criterion, device)
            wandb.log({"val_loss": val_loss, "val_accuracy": accuracy}, step=step)
            print(f"Valid Loss: {val_loss:3f}, accuracy: {accuracy:.2f}")

						# Log epoch duration
            epoch_duration = time.time() - epoch_start_time
            wandb.log({"epoch_runtime (seconds)": epoch_duration}, step=step)

            epoch_durations.append(epoch_duration)

				# Log average epoch duration
        avg_epoch_runtime = sum(epoch_durations) / len(epoch_durations)
        wandb.log({"avg epoch runtime (seconds)": avg_epoch_runtime})

    print('Training Finished') 
```

在定义了扫描配置和训练功能之后，您可以通过调用 `wandb.agent()` 来初始化 `sweep_id` 并开始扫描。

```py
sweep_id = wandb.sweep(sweep_config, project="test-project")

wandb.agent(sweep_id, function=train, count=10) 
```

该扫描将使用扫描配置中指定的超参数值启动 10 次不同的模型运行(使用 `count` 参数设置),并使用贝叶斯搜索找到超参数的最佳值。这些运行将被保存到扫描下的*测试项目*仪表板中。

一旦扫描完成，您就可以像下面这样比较运行的图表。

![](img/a5e10737b207b5e1ae6b9a52feaeafd1.png)

如果放大上图，可以看到 `winter-sweep-7` 的验证准确性最高。

让我们放大模型运行的细节，看看为这个模型运行设置了什么参数。您可以通过转到“表格”选项卡来完成此操作。

![](img/e77af25ffb1ea07449aebb5fac675835.png)

在这个例子中，`winter-sweep-7` 是用 `ResNet18` 模型运行的，批量大小为 32，学习率在指定范围的中间。

回到 Sweep 工作区，有一些更有用的图表。下图显示了超参数在验证准确性方面的重要性。学习率是最重要的负相关超参数，意味着学习率越低，验证准确率越高。

![](img/9ca202618c4d6c156aa51bc82f409588.png)

最后要看的图表是后续的模型运行是如何提高性能的。

![](img/47878208bf378ca9dba3fa12aeff8ec5.png)

在这个例子中，在模型运行期间，扫描调整了超参数，以改善关于验证损失的模型性能。第 5 次和第 7 次模型运行改善了之前模型运行的验证损失，第 7 次模型运行是 10 次运行中表现最好的。

# 结论

太好了！现在，您应该能够利用权重和偏差为实验跟踪和超参数调整提供的一些功能。然后，您可以将模型工件存储在 Gradient 中，以便能够在 Gradient 工作流和部署中引用它。渐变文档的链接，包括如何存储模型工件、使用工作流以及设置部署可以在[这里](https://docs.paperspace.com/gradient/)找到。

同样，在 Gradient 上运行上述权重和偏差教程所需的笔记本和脚本可以在这里找到[。](https://github.com/gradient-ai/Gradient-WandB-Tutorial)
